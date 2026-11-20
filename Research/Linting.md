This page describes the linters: what each one reads, how LintQ was brought in (issue "Implement LintQ"), and the dependence checks that come out of the slicer.

> [!note] Summary:
>
> - **Four linters** are registered in `qslicer/lint/registry.py`. You pick their rules on the slicer page, the Lint page and the Benchmark page.
> - **Quick checks** (`QS000`–`QS016`, on by default) report what Python or Qiskit would raise.
> - **Dependence checks** (`QD01`–`QD03`, `QD05`–`QD10`, on by default) report quantum mistakes in the circuit the static parser rebuilds, and in its dependence graph.
> - **LintQ** (`LQ01`–`LQ10`, off by default) is LintQ's ten queries rebuilt on the syntax tree. It gives exactly the original's warnings, line for line.
> - **LintQ (CodeQL)** runs the original queries, where CodeQL is installed.
> - The dependence checks are where the slicer and the linter meet. A gate that no measurement's backward slice contains is reported, not pruned.
> - On Bugs4Q the dependence checks detect 4 of the 62 bugs. LintQ catches none of those four. Results are on [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark).

---

### Contents

1. [The four linters](#the-four-linters)
2. [How a lint run works](#how-a-lint-run-works)
3. [LintQ, ported](#lintq-ported)
4. [LintQ, original](#lintq-original)
5. [Dependence checks](#dependence-checks)
6. [Adding a check](#adding-a-check)

---

## The four linters

| Linter | Id | Codes | Reads | Where | Languages | Default |
|---|---|---|---|---|---|---|
| Quick checks | `quick` | `QS000`–`QS016` | The Python syntax tree, in one `ast.NodeVisitor` pass, with literal arguments only. QS005, QS012 and QS013 also look names up in the installed Qiskit. QS014 reads the static parse failure. | `qslicer/lint/quick_checks.py` | Python | on |
| Dependence checks | `dependence` | `QD01`–`QD03`, `QD05`–`QD10` | The IR the static parser rebuilds (loops unrolled, helpers followed) and its dependence graph | `qslicer/lint/plugins/dependence_checks.py` | Python, OpenQASM | on |
| LintQ | `lintq` | `LQ01`–`LQ10`, plus `LQ00` (program too large) | The syntax tree, through scopes, control-flow graphs, reaching definitions and API paths that mirror LintQ's CodeQL library | `qslicer/lint/lintq/port.py` (plugin `qslicer/lint/plugins/lintq.py`) | Python | off |
| LintQ (original, CodeQL) | `lintq-codeql` | LintQ's ids, mapped to `LQ` codes | The original CodeQL queries, read back from SARIF | `qslicer/lint/lintq/codeql.py` | Python, where configured | off |

QD04 no longer exists. In the 2026-10-29 reorganisation it became QS014, "Qiskit rejects an operation".

## How a lint run works

1. **Selecting rules.** A request selects rules by id: `quick/QS002`, or a bare linter id such as `dependence` for all of that linter's rules. `normalize_selection` drops unknown ids, so a selection saved in a browser survives a rule being removed. No selection means the default one: every rule of every linter that is on by default and available.
2. **One shared context.** `registry.run` calls each selected linter that reads the language with one shared `LintContext`. `program()` returns the IR, `failure()` the parse's exception (which is where QS014 comes from), and `dependence_graph()` the dependence graph under the run's rule profile. Each is worked out at most once, lazily.
   - **On the slicer page** the context is handed the page's own parse and dependence graph (`LintContext(parse=..., dependence_graph=...)`). The linters therefore read exactly the circuit on screen, with the values the user picked and whichever of the file's circuits is selected, so their node numbers match the graph, and the file is interpreted and the dependence graph built only once per analysis.
   - **Anywhere else** (the command line, the benchmark) the context parses the source itself with the static front end, under a 5 s limit (`QSLICER_LINT_PARSE_LIMIT`), and builds its own dependence graph.
3. **Crashes.** A linter that raises reports one `<ID>-CRASH` error finding instead of failing the run.
4. **Common output.** Every finding has one shape: `code`, `severity`, `line`, `column`, `message`, `hint`. Linters may add `nodes`, `lines` or `qubits`. `tag()` keeps only the selected codes and adds `tool` and `rule`, and the list is sorted by line.
5. **Order on the slicer page.** The linters run first and are what triggers the shared parse, so their findings come back even when the parse fails. A QS000 syntax error ends the request there.
6. **Marking nodes.** After the dependence graph is built, `attach_lint_nodes` marks the graph nodes each finding is about:
   - If the finding names node indices and at least one of them comes from the finding's line, those are kept.
   - Otherwise it marks every node whose source span covers the finding's line or lines.

   This is how a finding inside a loop marks every unrolled iteration.

## LintQ, ported

LintQ (Paltenghi and Pradel, FSE 2024, MIT licensed) writes its analyses as CodeQL queries over Python's control and data flow. The port keeps each query's id, precision and report location:

| Code | LintQ id | Precision | Condition | Reports |
|---|---|---|---|---|
| LQ01 | `ql-double-measurement` | high | a measurement directly followed by another measurement of the same qubit | the second |
| LQ02 | `ql-operation-after-measurement` | high | an unconditional unitary gate directly after a measurement of its qubit | the gate |
| LQ03 | `ql-measure-all-abuse` | high | `measure_all()` without `add_bits=False` on a circuit that already has classical bits | the call |
| LQ04 | `ql-conditional-without-measurement` | high | a `c_if` gate with no measurement before it in its circuit | the gate |
| LQ05 | `ql-ghost-composition` | high | `compose()` without `inplace=True` whose result is neither assigned nor returned | the call |
| LQ06 | `ql-op-after-optimization` | high | a gate added to a circuit transpiled at optimization level 3 | the gate |
| LQ07 | `ql-constant-classic-bit` | medium | a constructor circuit measures a qubit that no unitary may precede | the circuit |
| LQ08 | `ql-oversized-circuit` | medium | a constructor circuit uses none of its qubits | the circuit |
| LQ09 | `ql-unmeasurable-qubits` | medium | more qubits than classical bits, and no `measure_all` | the circuit |
| LQ10 | `ql-deprecated-identity` | medium | `iden()` is called | the call |

LintQ's `LintQ.qls` suite runs the six high-precision checks and `LintQ-all.qls` runs all ten. The port runs all ten.

**Parity is the design goal.** The port reproduces the original's results, including its blind spots:

- It keeps the CodeQL library's limits: `from qiskit import *` resolves nothing, `qr[0]` is an unknown index, loops have back edges, and branches on constant conditions are pruned.
- It copies message strings verbatim, typos included.
- It reports columns as `col_offset + 1`, as CodeQL does.
- It merges findings that share a code, line and column.
- A program with more than 3,000 quantum operations gets one `LQ00` note instead of an analysis. The "directly follows" queries grow with the cube of the operations on one qubit.

`tests/lintq/reference.json` records the original's 190 warnings (CodeQL 2.11.2, LintQ `481ca24`) on 239 programs: LintQ's own tests, edge-case probes, the examples and all of Bugs4Q. `tests/lintq/test_lintq_conformance.py` checks the port against it, file by file and line by line. The probes were written after the port matched, so they were not used to tune it. On Bugs4Q the port and the original score identically.

A program added since the last recording is listed in `AWAITING_RECORDING` in that test until `tests/lintq/record_reference.py` is run again with CodeQL; the Shor example (`qslicer/examples/shors_algorithm.py`) is waiting there now. Recording it takes the CodeQL setup below; the test fails if a recorded program is still on the list.

## LintQ, original

`qslicer/lint/lintq/codeql.py` runs LintQ exactly as its authors ship it when these settings are present:

| Setting | What |
|---|---|
| `QSLICER_CODEQL` | The CodeQL CLI. LintQ was built for 2.11.x. |
| `QSLICER_LINTQ` | A checkout of https://github.com/sola-st/LintQ containing `LintQ-all.qls`, after `codeql pack install qlint/codeql/src`. |
| `QSLICER_CODEQL_PYTHON` | Optional. The Python that CodeQL's extractor runs under; it defaults to the current interpreter. CodeQL 2.11's extractor imports `imp`, which Python 3.12 removed. On 3.12 and later the adapter puts the shim in `qslicer/lint/lintq/codeql_support/` on the path. |

The adapter drives the extractor itself rather than using CodeQL's autobuild:

1. `database init`
2. `database trace-command` with `codeql_support/extract.py`
3. `database finalize`
4. `database analyze` with `LintQ-all.qls`, writing SARIF that it reads back into findings

Each step has a 900 s timeout. A run takes tens of seconds, so the linter is off by default and the web app greys it out where it is not configured. Its batch mode lints many programs in one CodeQL pass, and the benchmark uses it. The Benchmark page otherwise reads a recorded run, `benchmarks/bugs4q/external/lintq-codeql.json`, which `python tests/lintq/record_reference.py` re-records. Check the CodeQL CLI's license before using it outside research and open source.

## Dependence checks

The slicer keeps every instruction that could change the output. These checks report the ones that provably cannot, and other quantum-side mistakes in the rebuilt circuit, because a gate written but without effect is a likely mistake. They read the IR, so they run on OpenQASM too and see the circuit as it really runs. A file the static parser cannot read gets none of them.

| Code | Check | Severity | Reported when |
|---|---|---|---|
| QD01 | Dead gate | warning | No measurement's backward slice contains the gate. Barriers, delays, snapshots and measurements are never reported. |
| QD02 | Measurement overwritten | warning | A measurement's bit is overwritten by a later measurement before any condition reads it. |
| QD03 | Constant measurement | warning | A qubit is measured before any gate has acted on it (a reset makes it untouched again). |
| QD05 | Control never set | warning | A controlled gate's control qubit is provably still \|0⟩. |
| QD06 | No measurement | warning | The circuit never measures anything, control-flow bodies included, and its state is not read another way (Statevector, Operator, an Estimator). |
| QD07 | Idle qubit | info | A declared qubit is touched by no instruction (barriers and delays do not count). The graph marks the wire red, and so does the overview strip under it. |
| QD08 | Cancelling pair | info | A self-inverse gate is followed on its wires by the identical gate: same qubits in the same order, same parameters, neither conditioned. A barrier between them keeps them apart. |
| QD09 | Condition never set | warning | A condition reads only bits that no earlier measurement or store wrote, so the branch is decided before the program runs. |
| QD10 | Gate has no effect | warning | A non-diagonal gate acts on a qubit already in one of its eigenstates (`x` after `h`, `y` on \|+i⟩). |

How some of them decide:

- **QD01** uses the slicer directly. With *W* the instructions that write a classical bit (measurements, `store` copies, and `if_test` blocks whose body measures), the live set is the union of BS(*w*) over every *w* in *W*, computed as one backward walk from all of *W* at once (`_live_nodes`) rather than one slice per writer. The block case matters because a block lists only its condition bits, not what its body writes. Because the dependence graph over-approximates dependence, a gate outside the live set has no dependence path to any bit the program writes, so removing it cannot change the program's classical output. QD01 runs only on a circuit that measures at least once.
- **QD05** follows the set of qubits provably still in \|0⟩. Diagonal gates, controlled-phase gates and measurements keep a qubit there, a reset returns it, and anything else, including an unknown or conditioned instruction, takes it out.
- **QD10** follows each qubit's Pauli eigenstate (±X, ±Y, ±Z) through single-qubit Clifford gates.

Three rules guard against generic code meeting one particular input:

- **One line, many instances.** QD05 and QD10 report a line only when none of the gates it produced acts. A loop whose other iterations do act is general code meeting one input.
- **Same call chain.** QD08 and QD10 require both gates to come from the same call chain (the location's `via`). A helper applied twice, or a gate that cancels one the caller placed, is only wrong for that one input.
- **Functions that receive a circuit.** QD03, QD05 and QD08 do not judge gates on a circuit that a function receives as a parameter. An oracle or adder is written for any input, and the rebuilt circuit shows only one.

Findings name the node indices they are about. Findings with the same code and line merge into one, with a count, so a loop is reported once and marks every iteration. A QD05 warning does not remove the gate from a slice, because a fault upstream could change the control.

On Bugs4Q (current run) the dependence checks detect four bugs:

- **QD01:** Stack Exchange 5959, a Grover program with gates on ancillas no measured bit depends on.
- **QD02:** Stack Exchange 6692, where both measurements write one classical bit.
- **QD05:** Stack Exchange 18448, "Initialization". The fix adds the gate that prepares a control the buggy program leaves at \|0⟩.
- **QD07:** Stack Exchange 9871. This fix is a rewrite.

## Adding a check

- **A new linter** is a module in `qslicer/lint/plugins/` that defines `LINTER` or `LINTERS`, or any importable module named in `QSLICER_LINTER_PLUGINS`.
  - Each is a `Linter` with an id, rules, a `run(context)` function, the languages it reads, a default flag, and optionally `available()` and `batch`.
  - It then appears in the Lint menu, the benchmark and the command line with no other change.
  - See `dependence_checks.py` for a complete one, and `lintq.py` for one that wraps an external tool.
- **A dependence check** is a function in `dependence_checks.py`.
  - It reads `program` (and, if it needs one, the dependence graph from `context.dependence_graph()`, which on the slicer page is the graph the page already built) and returns findings built with `_finding(..., nodes=[...])`.
  - Add its `Rule` to `RULES` and call it from `run`.
- **A quick check** is an entry in `RULES` in `qslicer/lint/quick_checks.py` and a checker called from `check_source`.
- **Every rule needs four more things:**
  - an entry in `webapp/rule_docs.py`: what it checks, its limits, an example and its fix. `tests/webapp/test_webapp_rule_docs.py` fails until the entry is there, and whenever the example stops firing;
  - one hit and one miss in `tests/benchmark/test_linters.py` or `tests/webapp/test_webapp_lint.py`;
  - an entry in the `READS` table of `docs/pipeline-note/build.py`, or the pipeline note will not build;
  - a benchmark run (`python benchmarks/run_benchmark.py --rules ...`), which shows what it does to detection and to warnings on fixed programs.
- **A change to the LintQ port** must keep `tests/lintq/test_lintq_conformance.py` passing.

Related pages: [Static Parsing](Research/Static-Parsing), [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark), [Quantum Slicing](Research/Quantum-Slicing).
