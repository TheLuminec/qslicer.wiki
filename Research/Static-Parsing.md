This page records how the slicer reads Qiskit and OpenQASM programs **without executing them**, how every instruction in the IR is linked back to the source that produced it (FR-07), and proposes a way to **chunk** large programs using those links so they stay analysable as they grow.

> [!note] Summary:
>
> - **Qiskit (Python)** is parsed with Python's `ast` module and walked by a small interpreter of our own (`qslicer/parsers/staticqiskitparser.py`). It understands enough Python and enough of the Qiskit circuit API to rebuild the circuit, following `main()` and `argparse` the way a run with no arguments would. Nothing is imported or run, and anything only a real run could decide becomes an *unknown* value. Unknowns are harmless until a circuit depends on one; then the parse stops with the line number, and when the value came from a variable it names that variable so the user can pick a value for it.
> - **OpenQASM 2/3** is parsed by the OpenQASM reference parser (`openqasm3`), whose syntax tree carries line/column spans. Our own interpreter (`qslicer/parsers/staticopenqasmparser.py`) then builds the same circuit model as the Qiskit side.
> - Both produce a `SourceLocation` (start/end line and column plus a `via` call path) on every `QuantumInstruction`. The web app uses it to link graph nodes, slices and the instruction table to the editor in both directions.
> - Against the executing parser, the static Qiskit parser gives the same instruction list on the 24 bundled Python examples and two test programs, except the library QFT example, which only reorders commuting gates. The static OpenQASM parser matches the `qiskit.qasm3` route on every `.qasm` example. On Bugs4Q it reads 78 of 124 programs.
> - **Recommendation for scale:** chunk programs along the source structure that the locations already expose (helper calls, loop bodies, `if` blocks). Summarise each chunk at its qubit/clbit boundary, and slice over a graph of summaries, expanding only the chunks a slice actually enters. Because every current dependency rule is a single pass keeping a small state per wire, this chunking should be **exact**, not an approximation.

---

### Contents

1. [Why parse statically](#why-parse-statically)
2. [Architecture](#architecture)
3. [Static parsing of Qiskit](#static-parsing-of-qiskit)
4. [Static parsing of OpenQASM](#static-parsing-of-openqasm)
5. [Source locations: parse, store, use](#source-locations-parse-store-use)
6. [Validation](#validation)
7. [Proposal: chunking large programs](#proposal-chunking-large-programs)
8. [References](#references)

---

## Why parse statically

The original front ends both lose information or carry risk:

| Front end | How it gets the circuit | Problem |
|---|---|---|
| `QiskitParser` | Runs the file with `runpy` and keeps the largest `QuantumCircuit` left in the namespace. | The submitted file executes with the server's privileges. The web app has to isolate it in a time-limited worker process (NFR-05, NFR-06), and that bounds accidents, not attacks. The circuit object carries no record of which line built each gate. |
| `OpenQASMParser` | `qiskit.qasm3.load` builds a `QuantumCircuit`, which then goes through `QiskitParser`. | Nothing executes, but source positions are dropped during conversion. The converter also rejects valid programs it cannot build: OpenQASM 2, and a register indexed by a loop variable (`for int i in [0:2] { h q[i]; }`). |

FR-07 requires the IR to record each instruction's *source location*, which neither route can provide. A static reader can do both jobs, safety and locations, at once. The static front ends started out **alongside** the originals so the two could be compared on the same input. They are now the only ones in the web app (Interpreter options "Qiskit (Python)" and "OpenQASM 2/3"). The API refuses the executing route (`language="qiskit"`) with `execution_disabled`, and accepts `language="qasm"` (the `qiskit.qasm3` route, which runs nothing) only from the API, not from the page.

## Architecture

```mermaid
flowchart LR
    PY[".py source"] -->|ast.parse| PI["Python interpreter<br/>(_Interpreter)"]
    QS[".qasm source"] -->|openqasm3.parse| QI["OpenQASM interpreter<br/>(_QasmInterpreter)"]
    PI --> M["Circuit model<br/>StaticCircuit / StaticGate /<br/>StaticInstruction (+ location)"]
    QI --> M
    M -->|circuit_to_program| IR["QuantumProgram IR<br/>QuantumInstruction.location"]
    IR --> G["Dependence graph + slicer<br/>(unchanged)"]
    IR --> W["Web payload<br/>node.line / node.source"]
```

The circuit model is shared: both interpreters place `StaticInstruction`s onto a `StaticCircuit` through the same broadcasting helper. One function, `circuit_to_program`, turns the model into the IR. Nothing downstream of the IR changed: the dependence graph, the dependency rules and the slicer see the same `QuantumProgram` they always did, now with a `location` on each instruction.

## Static parsing of Qiskit

### The idea: interpret a safe subset, model the rest

The parser does not pattern-match "`qc.h(0)`-shaped lines". That would break on the first loop or helper function. Instead it **interprets** the module's syntax tree, much as CPython would, but over a value domain it controls completely:

| Value | What it stands for | Example |
|---|---|---|
| Plain Python data | ints, floats, strings, lists, dicts, ranges, numpy arrays | `n = 3`, `EDGES = [(0, 1), ...]` |
| `StaticCircuit`, `StaticRegister`, `StaticBit`, `StaticGate` | The parser's own model of Qiskit objects | `QuantumCircuit(n, n)`, `QuantumRegister(2)` |
| `Symbol` | A `Parameter`, or arithmetic over parameters | `2*theta`, `gamma[0]` |
| `_UserFunction` | A function or lambda defined in the file, run by the interpreter | `def oracle(): ...` |
| `_Native` | A function the parser implements itself | `range`, `len`, `np.sqrt`, `QuantumCircuit` |
| `_ModuleRef` | An imported module that is **never imported** | `import numpy as np` |
| `Unknown` | Anything only a real run could produce | `AerSimulator().run(qc)`, `open(...)`, an unseeded `random()` |

**Python coverage.** Arithmetic, comparisons, containers, comprehensions, `for`/`while`/`if`, functions (closures, defaults, `*args`/`**kwargs`), lambdas, `try`/`except`/`finally`, and a whitelist of pure built-ins (`range`, `len`, `enumerate`, `zip`, `sorted`, `min`/`max`, `getattr` on modelled objects, ...). Also `math`, `itertools`, the scalar/array basics of `numpy`, and **seeded** randomness: `np.random.default_rng(7)`, `np.random.seed(1)` and `random.seed(1)` call the real generators with the same seed, so a static parse yields exactly the angles a real run would.

**Scripts.** The file is read as a script: `if __name__ == "__main__":` blocks are followed, so a program that builds its circuit from `main()` parses like any other. `argparse` is modelled: arguments take their defaults, as in a run with no command-line arguments (a string default goes through `type=`, as argparse does), and a required argument is an unknown the user can be asked for. `functools.lru_cache` and `functools.cache` on a function in the file really cache, so a retry loop that calls a cached circuit builder twenty times builds it once; other decorators are not applied.

**Qiskit coverage.** `QuantumCircuit` and registers, every standard gate method with Qiskit's argument broadcasting (`qc.h(range(n))`, `qc.cx(0, [1, 2])`), `measure`/`measure_all`, `barrier`, `reset`, `delay`, `mcx`/`mcp`, `append`, `compose` (inline, wrapped, `front=`), `to_gate`/`to_instruction`, `inverse`, `decompose`, `control()` on a whole circuit, `if_test` (including `else`), `for_loop` over a known index set (as `with qc.for_loop(...)`), `Parameter`/`ParameterVector`/`assign_parameters`, the standard gate classes of `qiskit.circuit.library`, and `QFT`/`QFTGate`. Instruction names match what Qiskit itself produces (`mcx` with two controls becomes `ccx`, a custom gate's inverse is `name_dg`). That keeps the IR comparable with the executing route. `while_loop` is not read yet.

**Control flow in the IR.** An `if_test` becomes a **predicate** instruction, `if_else` on no qubit, that reads the condition bits, followed by the instructions of its branches as ordinary instructions. Each of those carries `metadata["guards"]`: the `(predicate index, branch)` pairs it sits under, outermost first. This is what gives every body instruction its own node and a control dependence edge (see [Dependence Graph](Research/Dependence-Graph)). The executing route flattens Qiskit's `if_else` and `switch_case` the same way, so the two still compare.

### Unknown values, and when they matter

`Unknown` propagates: arithmetic on it, attribute access, and calls into unmodelled code all yield another `Unknown`. A program that builds its circuit and then simulates, transpiles and plots it parses fine, because the simulation half just turns into unknowns. An unknown only becomes a problem where the **circuit** needs a concrete value:

| Where an unknown lands | Outcome |
|---|---|
| A gate parameter (`qc.rx(rng.uniform(), 0)` with an unseeded generator) | Kept as a `Symbol` named after the expression, plus a warning. Parameters do not affect dependencies. |
| A qubit/clbit index, register size or circuit size | `StaticParseError` naming the line. |
| A loop or `if` whose body **does not** touch a circuit | Skipped. Names it would have assigned become unknown, and a `QS200` warning is shown. |
| A loop or `if` whose body **does** touch a circuit | `StaticParseError` naming the line. |

"Touches a circuit" is decided statically by walking the skipped block. It looks for names bound to circuit objects, Qiskit constructors, or functions defined in the file that (recursively) do the same. Some uses are recognised as harmless, so ordinary post-processing is not refused:
- read-only attributes (`qc.draw()`, `qc.num_qubits`, `qc.depth()`);
- passing a circuit to unmodelled code (`sim.run(qc)`).

This is what lets a sample script with a results loop over `counts` from a simulator still parse.

### Asking the user for a value

Every unknown remembers where it first came from: the variable it was assigned to (or the command-line argument it stands for) and the line. Values computed from it keep the same origin, so an error points at the root cause, not at whatever was derived from it. When an unknown stops the parse, `StaticParseError.needs` says which variable that was:

```python
needs = {"name": "a", "line": 265, "kind": "variable", "expression": "rng.randrange(2, N)"}
```

The web app turns this into a `needs_value` error with a field to type a value into. The value comes back as a **binding**, `{(line, name): value}`, read with `ast.literal_eval` (never run), and the parser uses it where that variable is assigned, as if a run had produced it. In the original Shor program (before the bundled example fixed `--a` to 2), `a = fixed_a if fixed_a is not None else rng.randrange(2, N)` on an unseeded generator stops the parse until the user picks a base; `a = 7` then takes the program's classical gcd shortcut, and the error says no circuit was built with that value.

### Safety

The interpreter never calls `import`, `getattr` with a user-supplied name, `eval` or `exec`:
- **Imports** only record a `_ModuleRef`.
- **Attribute access** is dispatched through explicit tables per value type, and any name starting with `_` is refused.
- **`eval`, `exec` and `compile`** are refused outright, because they could add gates the parser cannot see.

Resource use is bounded so a hostile file cannot hang or exhaust the server:

| Limit | Value |
|---|---|
| Statements executed + loop iterations | 2,000,000 |
| Instructions placed | 200,000 |
| Nested calls of file-defined functions | 40 |
| Elements in any list/string/array built (checked *before* `"x" * 10**9` or `9 ** 9 ** 9` is evaluated) | 1,000,000 |
| Bits in one register | 100,000 |
| Format specs with huge widths (`f"{x:>99999999}"`) | refused |
| Wall-clock time in the web app (`QSLICER_PARSE_TIMEOUT`) | 20 s. From Python, pass `time_limit=` to `parse` or `parse_file` |

### Choosing the circuit

Every circuit the program gets hold of is recorded, including ones built inside functions that are gone by the end of the run. The **main** circuit is chosen as `QiskitParser` chooses it, the module-level `QuantumCircuit` with the most instructions. A file that keeps no circuit at module level (everything built in `main()`, say) gets the largest circuit that was not used inside another one instead.

The others are listed in `parser.circuits`, main first, then the other module-level circuits, then the rest. A circuit counts as **used inside** another when it was composed or appended into it, or replaced by something derived from it (`to_gate`, `inverse`, `copy`, `decompose`, ...). Empty circuits and exact repeats (a helper called twice with the same arguments) are left out. `parser.select(index)` builds the IR of any of them; the web app's Circuit picker switches between them.

`if __name__ == "__main__":` blocks are followed by default; pass `run_name="<run_path>"` to skip them, as `runpy.run_path` does. The "no circuit" error keeps `QiskitParser`'s exact wording, which the web app matches on.

### Known differences from executing

- Calls into unmodelled code (`transpile`, pass managers, classes the file defines) are not followed. When a script keeps a transpiled copy at module level, the executing parser picks *that* (it is usually largest); the static parser keeps the circuit as written.
- `decompose()` expands composite gates (`to_gate` blocks, QFT) but leaves standard gates as they are. Commuting gates in an expanded QFT can come out in a different, equally valid order (`library_qft.py`).
- `mcrx`/`mcry`/`mcrz` are recorded as one instruction each, not Qiskit's synthesized sequence.
- `QiskitParser` runs the file with `runpy`, which skips `if __name__ == "__main__":`. A program that builds its circuit only from `main()` therefore has no circuit for the executing parser, but does for the static one.

## Static parsing of OpenQASM

### Syntax: the reference parser

The `openqasm3` package (installed with `qiskit-qasm3-import`) contains the OpenQASM project's ANTLR-based reference parser. Its syntax tree records a `Span(start_line, start_column, end_line, end_column)` on every statement. Spans on nested identifiers are unreliable, so the parser always locates by **statement**. Using the reference grammar means we write no tokenizer or grammar of our own, and syntax coverage tracks the language specification.

One gap: with its bail-out error strategy the reference parser raises an empty `QASM3ParsingError`. The real position sits on the chained ANTLR exception's `offendingToken`, so `_parse_syntax` walks the exception chain to report `line 4: OpenQASM syntax error: unexpected 'baz' at column 9`.

### Semantics: our own interpreter

`_QasmInterpreter` walks the tree with nested scopes (`_Env`):
- **Declarations:** `qubit`/`bit` and OpenQASM 2's `qreg`/`creg` add registers in declaration order (the same bit order `qiskit.qasm3` uses). Physical qubits (`$0`) get a register of their own. `const`, classical variables and arrays, and `input` parameters (kept symbolic) hold compile-time values. `extern` functions are declared, and their results are run-time values that remember the bits they read.
- **Gates:** `U`/`CX` plus the union of `stdgates.inc` and `qelib1.inc`, named as Qiskit's importer names them (`phase` becomes `p`, `c3x` becomes `mcx`). Gates need the standard include, as the language requires. A user `gate` definition is one instruction per call, as in Qiskit.
- **Modifiers** apply innermost first: `inv @` inverts, `ctrl(n) @` / `negctrl @` add controls (`negctrl @ x` becomes `cx_o0`, Qiskit's naming), and `pow(k) @` is kept as one instruction with a warning.
- **Measurement** in both syntaxes (`c = measure q;` and `measure q -> c;`), and without a target. A measurement can go into bits, or into a `bool`/`int` variable, which gets a classical register of its own. Also `reset`, `barrier` (empty means all qubits), `delay`, and `box`, whose contents are placed as ordinary instructions.
- **Classical bits** written with a constant are tracked at compile time. A copy of a measured bit becomes a `store` instruction that reads the source bits and writes the target, so the dependency survives the copy.
- **`if`/`else`, `switch` and `while`:** a condition computable at compile time (`if (n > 1)` with `const int n`) is simply taken, or the loop unrolled.
  - On a measured value, an `if` or `switch` becomes an `if_else` or `switch_case` predicate that reads the bits its condition uses, followed by the instructions of its branches, each marked with the block it sits under (`guards`), the same as on the Qiskit side. That covers any condition shape: `c[0] && c[1]`, `c > 2`, or a variable computed from bits.
  - A `while` loop runs unrolled while its condition is known; the rest becomes one `while_loop`.
  - A variable set differently on two run-time paths becomes a run-time value that remembers those bits.
- **`for` loops are unrolled** over ranges (inclusive, per the spec) and sets. Each iteration's gates are separate IR nodes, which is better for slicing than an opaque loop. A loop that a `break` or `continue` under a run-time condition may leave early becomes one `for_loop` instruction over everything any iteration does.
- **Subroutines** (`def`) are inlined, including `return measure q;`. Qubit arguments become aliases, and the call line is pushed onto the `via` path.

Refused with a line number:

- includes other than the two standard ones;
- a run-time value used as a qubit index or a gate parameter;
- a `return` or `end` under a run-time condition;
- a loop over a run-time range;
- slicing a classical value;
- a `const` that is not known at compile time.

Calibration blocks are ignored with a warning. A bare `gphase` is ignored, matching Qiskit, since a global phase changes no dependency. A controlled `gphase` becomes a phase gate on its controls.

## Source locations: parse, store, use

### Parse: where a location comes from

| Situation | Location recorded | `via` |
|---|---|---|
| `qc.h(0)` at module level | The span of the **call expression**, not the whole statement | `()` |
| `qc.h(range(3))` | One location, shared by the three broadcast instructions | `()` |
| A gate placed inside a helper `entangle(qc, 0, 1)` | The span inside the helper | `(line of the entangle(...) call,)`, outermost first, one entry per nested call |
| `with qc.if_test(...): ...` | The predicate node spans the whole `with` block, to the end of its `else`. Body instructions keep their own lines | `()` |
| `qc.compose(sub)` (inlined) | Where each gate was originally written in `sub` | as recorded then |
| Library gates (`QFT(3).decompose()`) | No line of their own; they inherit the `compose`/`decompose` call site | |
| OpenQASM statement | The statement's span (end column converted from inclusive to exclusive) | Lines of the subroutine calls |
| OpenQASM loop body | The body statement; every iteration shares it | |

On the Python side the interpreter tracks the statement being run and the call being made (`_call_node`). It also keeps a `_via` stack, pushed and popped around every call into a function defined in the file. `here()` turns those into a `SourceLocation` at the moment an instruction is placed.

### Store: the IR

```python
class SourceLocation:                       # qslicer/ir/qinstruction.py
    line: int          # 1-based, like ast and the OpenQASM reference parser
    column: int        # 0-based
    end_line: int
    end_column: int    # exclusive
    via: tuple[int, ...]   # lines of the calls that led here, outermost first

QuantumInstruction(..., location: Optional[SourceLocation] = None)
```

- `location` is a first-class field, not metadata, because FR-07 puts it in the IR's contract. It is **excluded from instruction equality**, so comparisons between front ends still compare what an instruction *does*.
- Front ends that cannot know a location (the executing `QiskitParser`, no longer reachable from the web app, and the API-only `qiskit.qasm3` route) leave it `None`, and everything downstream treats `None` as "no link".
- Inside the parsers, `StaticInstruction.location` is carried through `compose`, `decompose`, `inverse` and `copy` by `_remap`. A copied instruction keeps its own location and only falls back to the call site when it has none.

### Use: the web app

The analysis payload gives every node `line` (start line, or `null`) and `source` (the full span with `via`, or `null`). The slicer page uses them in both directions:

| Interaction | Effect |
|---|---|
| Graph node | Small `L17` badge under the node, and a "source: line 9 (via 11)" row in the tooltip |
| Hover a node or an Instructions row | Its line(s) highlighted in the editor |
| Compute a slice | All source lines in the slice highlighted in the editor and gutter, the criterion's line marked separately, the editor scrolled to it, and the status bar listing them ("source lines 20–21, 24–25, 28–31, 34–37, 39") |
| Click a gutter line number | The nodes that line produced are marked in the graph and the table ("Line 12 produced 1 instruction: #4") |
| Instructions tab | A Line column; clicking it jumps to the line |
| Edit the source | All links cleared until the next Analyze, so they never point at moved lines |

Parse errors and warnings use the same locations. `StaticParseError.lineno` becomes the error's `line`, which marks the gutter red. Parser warnings become `QS200` diagnostics on their line, and clicking one jumps there. This also serves NFR-12 (every error states the source line where applicable).

## Validation

| Check | Result |
|---|---|
| Static vs executing Qiskit parser, tool paper (24 bundled Python examples and two test programs) | All identical except `library_qft.py`, which differs only in the order of commuting gates. Shor now rebuilds to 12,821 instructions, since `if_test` bodies became their own nodes |
| Static vs executing Qiskit parser, earlier run, 36 programs (the 23 Qiskit examples then in `qslicer/examples` and the 13 in `Attachments/Sample Code`) | 33 identical, instruction for instruction, and so are their dependence graph edges. `library_qft.py` has the same gates with commuting ones reordered; `grovers_algorithm_exception.py` differs because the executing parser picks the transpiled copy; `test.py` has no circuit, so both parsers report none. The largest, `shors_algorithm.py` (12,776 instructions), is identical |
| Bugs4Q, 124 programs | 78 read, 75 into a non-empty circuit. Of the other 46, 19 build no circuit the parser can find, 14 would fail when run or are not Python 3, and 13 use features it does not model yet |
| Static OpenQASM vs `qiskit.qasm3` route | Identical on both `.qasm` examples, a mixed program covering modifiers, `if`/`else`, broadcasting and `gate` definitions, and run-time `while` and `for` loops. It also reads what `qiskit.qasm3` refuses (classical variables, subroutines, `switch`, OpenQASM 2). Three deliberate differences: `box` is placed as its contents, a controlled `gphase` is named `p`/`cp` rather than `ccircuit-N`, and `pow(k) @ g` is named `g_pow` rather than `unitary` |
| Hostile inputs (dunder access, `eval`, runaway recursion, `9 ** 9 ** 9`, huge format widths, list doubling) | Every one refused cleanly with a line number |
| Test suite | `tests/core/test_static_parser.py` (including following `main()`, argparse, bindings and the list of circuits), `test_static_openqasm_parser.py`, `tests/webapp/test_webapp_static_route.py`, `test_webapp_source_locations.py`, and in `tests/webapp/test_webapp_api.py` the `needs_value` error, bindings and circuit switching |

---

## Proposal: chunking large programs

### The problem

Static parsing makes programs *bigger*, by design. A loop or a helper called in a loop is unrolled into one IR node per gate per iteration, because that is what slicing needs to be exact. A 20-qubit layered ansatz written in 11 lines shows the effect:

| Layers | IR instructions | Graph edges | Distinct source sites | Parse | Build graph | One slice |
|---|---|---|---|---|---|---|
| 100 | 3,920 | 5,800 | 3 | 0.09 s | 0.02 s | 0.01 s |
| 1,000 | 39,020 | 58,000 | 3 | 1.0 s | 0.24 s | 0.11 s |
| 4,000 | 156,020 | 232,000 | 3 | 4.3 s | 1.1 s | 0.48 s |

Computation scales linearly and stays tolerable. **Analysis does not.** A graph of 156,000 nodes cannot be drawn usefully: the web app now stays responsive at that size by drawing only what is on screen ([Performance Optimizations](Product-Documentation/Performance-Optimizations)), but responsive is not the same as readable. The slice from the last measurement contains 99.99% of it, so it answers no question. Every edit re-parses and rebuilds everything. Yet the whole program came from **3 source sites**, and that structure is exactly what the source locations record.

### Key observation: the current rules can be summarised exactly

Every rule in `qslicer/dependencies/rules.py` has the same shape: one pass in program order, keeping a small **state per wire** (qubit or clbit):

| Rule | State per wire | Edges added |
|---|---|---|
| `DataQubitRule` | the instructions that may have touched the qubit last (reaching definitions) | each of them to the next user; an unconditional reset clears the set |
| `MeasurementRule` | the measurements that may have written the clbit last | each of them to a condition reading it |
| `DataClassicalRule` | the writers that may have written the clbit last | each of them to a condition reading it |
| `EntanglementRule` | last entangling gate on the qubit (cleared by measurement) | entangler to every later user until replaced |
| `PhaseRule` | last phase gate on the qubit (cleared by measurement or reset) | phase gate to every later user until replaced |
| `ControlClassicalRule` | none: it reads each instruction's `guards` | innermost predicate to each instruction in its branches |

When this proposal was written each rule kept one last writer per wire. Since `if_test` bodies became nodes, the first three keep a *set* of reaching definitions, merged after a block. A set is still a per-wire state, and `ControlClassicalRule` is local to a block, so the argument below should carry over, with a branch block kept inside one chunk. The property test in milestone 2 is what would confirm it.

A contiguous run of instructions (a **chunk**) therefore interacts with the rest of the program **only through these per-wire states**. For each rule and wire, everything a chunk can do to the outside world is described by two things:

- **consumers:** the chunk's instructions that read the *incoming* state (the first user for last-writer rules; possibly several for the entanglement/phase rules);
- **exit state:** what the state is when the chunk ends (one of its own instructions, unchanged, or cleared).

The flat dependence graph is exactly the union of each chunk's internal edges and the boundary edges obtained by feeding one chunk's exit state to the next chunk's consumers. So chunking under the current rule set is **lossless**, not a heuristic. Any new rule should be checked against this property before adoption.

### Step 1: choose chunks from the source structure

Source locations give a natural, hierarchical chunking:

```mermaid
flowchart TD
    P["program"] --> L["for k in range(4000)  (line 10)"]
    L --> I1["iteration k=0: call layer() (via 10)"]
    L --> I2["iteration k=1 ..."]
    I1 --> R["rx block (line 6)"]
    I1 --> C["cx block (line 8)"]
    P --> M["measure (line 11)"]
```

| Chunk kind | Recognised by |
|---|---|
| Helper/subroutine call | Consecutive instructions with the same `via` prefix |
| Loop iteration | The interpreter knows when an iteration starts. Record an iteration counter beside `via` (a small extension: `via` currently records call sites only) |
| Control-flow block | An `if_else` node already contains its bodies |
| Composite gate | A `to_gate` block or OpenQASM `gate` is already one instruction with a definition |

Two other strategies are worth keeping as fallbacks:

| Strategy | Idea | Fit |
|---|---|---|
| **Source structure** (recommended) | Chunks follow calls, loop iterations and blocks | Matches how the author thinks; chunk labels are source lines; repeated structure is detectable |
| Wire partition | Connected components of the qubit-interaction graph are fully independent subprograms | Exact and trivial to compute, but rare in real algorithms, which entangle everything eventually |
| Fixed windows | Every *k* instructions | Always applicable; boundaries are meaningless to the user |
| Depth layers | Cut by circuit depth | Natural for hardware views; spans many source sites per chunk |

**Decision criteria** (weights sum to 1):

| Criterion | Weight | Source structure | Wire partition | Fixed windows | Depth layers |
|---|---|---|---|---|---|
| Meaningful to the user (labels map to code) | 0.30 | 5 | 3 | 1 | 2 |
| Enables reuse of repeated chunks | 0.25 | 5 | 2 | 1 | 2 |
| Always applicable | 0.20 | 4 | 1 | 5 | 5 |
| Bounded chunk size | 0.15 | 3 | 1 | 5 | 4 |
| Implementation cost (5 = cheapest) | 0.10 | 3 | 5 | 5 | 4 |
| **Weighted score** | | **4.30** | **2.25** | **2.80** | **3.10** |

Source structure wins. Fixed windows serve as a cap on any source chunk that is still too large, such as a single straight-line function of 50,000 gates.

### Step 2: summarise each chunk

For chunk *C* and each rule *R*, compute once:

- `consumers[R][w]`: instructions in *C* that read the incoming state of wire *w*;
- `exit[R][w]`: the state of *w* after *C* (an instruction of *C*, *pass-through*, or *cleared*);
- `transfer[w_out] ⊆ wires_in`: which incoming wire states can reach each exit state through *C*'s internal edges. This is a reachability summary, computed once per chunk and per dependency-type filter.

`transfer` is the quantum analogue of the **summary edges** in Horwitz, Reps and Binkley's interprocedural slicing on the System Dependence Graph. It lets a slice cross a chunk without opening it. Its size is bounded by (wires touched)², which is small even when the chunk has thousands of instructions.

### Step 3: slice over summaries, expand lazily

A backward slice from criterion *n* in chunk *C₀* runs in two phases:

1. **Inside *C₀*:** ordinary BFS, collecting the incoming wire states it reaches (via `consumers`).
2. **Across chunks:** walk the chunk sequence backwards, carrying only a **set of live wires**. At each chunk, if no live wire is in its exit state, skip it entirely. Otherwise mark it as entered and replace the live set using `transfer`.

Only the chunks marked in phase 2 are expanded into instruction-level nodes, and only when the user asks. Forward slicing is symmetric. Per chunk the cost is O(live wires) instead of O(instructions), so the 4,000-layer example costs 4,000 small set operations rather than a 156,000-node BFS, while giving the same answer.

### Step 4: reuse repeated chunks

Two chunks have identical summaries when they place the same gate names on the same *relative* wires in the same order. Angles do not matter to any current rule. Key a summary by that shape (for example, a hash of `(name, wire positions)` sequences relative to the chunk's wire list) and compute it once. In the example, all 4,000 iterations of `layer()` share **one** summary, so parsing remains linear but graph construction and slicing become proportional to the number of *distinct* chunk shapes.

The same key supports **incremental re-analysis**: an edit that touches lines 6–8 invalidates only the chunks whose locations overlap those lines, so the rest of the summaries are reused. This needs line-shift bookkeeping for edits that add or remove lines.

### Step 5: show it

- **Graph:** collapsed chunks draw as a single box labelled with their source ("`layer()` ×4000, line 10"). Expanding one box reveals its instructions or sub-chunks. A slice colours whole boxes it passes through and leaves untouched chunks visibly out of the slice.
- **Editor:** the gutter can fold a chunk's lines, using the same line-linking the page already has, and a slice highlights chunk headers instead of thousands of identical lines.

### Caveats and open questions

- **The state tracker** (`qslicer/insights/state.py`, see [State Insights](Research/Quantum-Slicing/State-Insights)) carries richer state than one value per wire: each qubit's Pauli state and "may be correlated" groups. It does not add edges, so it does not affect slicing, but a chunked page would need its summary at each chunk boundary too: the per-qubit states and the group structure, which is finite but harder to make exact. The old group/uncompute stack (`scripts/entanglement.py`) was removed in the move to the `qslicer` package.
- **Dependency-type filters** (FR-14) change reachability, so `transfer` must be computed per filter. Computing lazily and caching per filter keeps this cheap, since few filters are used in practice.
- **Range limits:** today's Range control (first/last instruction) would become chunk-aware ("show chunks 10–20").
- **Correctness test:** for every example and for randomly generated circuits, a chunked slice must equal the flat slice. That property check should land with the first implementation.

### Suggested plan

| Milestone | Deliverable |
|---|---|
| 1 | Record loop-iteration boundaries in the interpreters, beside `via`. Add `chunks(program)` returning the chunk tree from locations |
| 2 | Per-rule chunk summaries (`consumers`, `exit`, `transfer`), plus a property test that stitched summaries rebuild the flat dependence graph exactly |
| 3 | Summary-level slicer with lazy expansion; property test that chunked slices equal flat slices |
| 4 | Shape-keyed summary cache; measure on the 4,000-layer program |
| 5 | Collapsed-chunk rendering and gutter folding in the web app |

---

## References

- S. Horwitz, T. Reps, D. Binkley, "Interprocedural slicing using dependence graphs," *ACM TOPLAS* 12(1), 1990: summary edges and the System Dependence Graph, the model for Step 2.
- OpenQASM 3 language specification and reference parser (`openqasm3` package): source of the syntax tree and spans.
- Related pages: [Dependence Graph](Research/Dependence-Graph), [Quantum Slicing](Research/Quantum-Slicing), [Quantum Dependencies](Research/Quantum-Dependencies), [Quantum Syntax](Research/Quantum-Syntax).
- Related pages: [Performance Optimizations](Product-Documentation/Performance-Optimizations) (large circuits in the web app).
- Code: `qslicer/parsers/staticqiskitparser.py`, `qslicer/parsers/staticopenqasmparser.py`, `qslicer/ir/qinstruction.py` (`SourceLocation`), `webapp/analysis.py` (`_describe_location`, `_static_error_payload`, `parse_bindings`), `webapp/static/js/slicer.js` (source links, the value form and the Circuit picker).
