> [!note] Purpose:
>
> Reference for the three ways to use QSlicer from outside: the `qslicer` command, the Python package, and the web app's JSON API. For what the results mean, see [Quantum Slicing](Research/Quantum-Slicing) and [Linting](Research/Linting).

> [!note] Summary:
>
> - **Command line:** `qslicer lint | list | slice | rules | viz`. `lint` exits 1 on a finding at `--fail-on` or above, so it can gate CI.
> - **Python:** `qslicer.parse_file()` gives a `QuantumProgram`, and `backward_slice`, `forward_slice` and `chop` give sets of instruction indices. `lint_file()` gives a list of findings.
> - **JSON API:** `POST /api/analyze` parses, builds the graph, lints and returns a `token`; `POST /api/slice` slices against that token without parsing again.
> - **Instructions are numbered from 0 in program order.** The same index means the same instruction in the CLI, the Python API, the JSON API and the graph's `#12` labels.
> - All three read programs statically. Nothing submitted is executed.

---

### Contents

1. [Command line](#command-line)
2. [Python API](#python-api)
3. [JSON API](#json-api)
4. [Errors](#errors)
5. [Dependency type names](#dependency-type-names)

## Command line

Installed with the package (`pip install qslicer`). `python -m qslicer` does the same. `.qasm` files go to the OpenQASM front end, everything else to the Qiskit one; `--language python|qasm` overrides that. Every command but `viz` takes `--format text|json`.

| Command | Does | Main options |
|---|---|---|
| `qslicer lint FILE...` | Runs the linters | `--select RULE...` (`quick/QS002`, or a whole linter such as `lintq`), `--fail-on info|warning|error|never` (default `warning`), `--hints`, `--profile` |
| `qslicer list FILE` | Lists the instructions found, with their source lines and indices | |
| `qslicer slice FILE [INDEX]` | Slices from an instruction | `--line N` (slice from the instruction on that line), `--qubit Q` (from qubit Q's last measurement), `--backward` (default) or `--forward`, `--chop INDEX`, `--chop-qubit Q`, `--deps TYPE...`, `--profile` |
| `qslicer rules` | Lists every linter and rule id | |
| `qslicer viz FILE` | Opens the dependence graph in a matplotlib window | `--circuit N`, `--set NAME=VALUE` (repeatable), `--criterion INDEX` or `--line N`, `--forward`, `--no-lint`, `--select`, `--save PNG` |

```bash
qslicer lint circuit.py other.py
qslicer lint circuit.py --select quick lintq --hints
qslicer lint circuit.py --format json             # for scripts and CI
qslicer list circuit.py
qslicer slice circuit.py 12                       # backward slice from instruction 12
qslicer slice circuit.py --forward --line 8 --deps DATA_QUBIT MEASUREMENT
qslicer slice circuit.py --qubit 2                # backward from qubit 2's last measurement
qslicer slice circuit.py 5 --chop-qubit 2         # only how instruction 5 reaches it
qslicer viz shor.py --circuit 3 --line 75         # another circuit the file builds, sliced from line 75
qslicer viz asks.py --set n=5 --save v.png        # a value only a run decides; an image, no window
```

In the `viz` window, click a node to slice from it; `[` and `]` step through the lint findings, `l` hides them, and `?` lists every key.

`qslicer --version` prints the version.

## Python API

```python
import qslicer

program = qslicer.parse_file("my_circuit.py")          # .qasm goes to the OpenQASM front end
for i, ins in enumerate(program.instructions):
    print(i, ins.name, ins.qubits, "line", ins.location.line if ins.location else None)

last = len(program) - 1
print(sorted(qslicer.backward_slice(program, last)))
print(sorted(qslicer.forward_slice(program, 0, dep_types=[qslicer.DependencyType.DATA_QUBIT])))

for finding in qslicer.lint_file("my_circuit.py"):
    print(finding["line"], finding["code"], finding["message"])
```

### Functions

| Function | Returns |
|---|---|
| `parse(source, filename="", language=None, time_limit=None)` | `QuantumProgram`. Raises `StaticParseError` (with `.line`) when the circuit cannot be worked out without running it. |
| `parse_file(path, language=None, time_limit=None)` | The same, from a file |
| `backward_slice(target, node_idx, dep_types=None, profile="baseline")` | `set[int]`: the instructions `node_idx` depends on, itself included |
| `forward_slice(target, node_idx, dep_types=None, profile="baseline")` | `set[int]`: the instructions `node_idx` can affect, itself included |
| `chop(target, source_idx, target_idx, dep_types=None, profile="baseline")` | `set[int]`: the instructions on a path from `source_idx` to `target_idx` |
| `lint_file(path, language=None, select=None, profile="baseline")` | `list[dict]` of findings |
| `lint_source(source, filename="", language=None, select=None, profile="baseline")` | The same, from text |
| `language_of(filename)` | `"python"` or `"qasm"`, from the extension |
| `get_rule_profile(name)`, `list_rule_profiles()` | The dependency rules of a profile; `baseline` is the only one |
| `example_path(name)` | The path of a bundled example, such as `"bell_pair.py"` |

`target` is a `QuantumProgram` or a `DependenceGraph`. Pass a graph you built once when you slice many times, so it is not rebuilt each call. `dep_types` limits the traversal to those `DependencyType`s; `None` follows every kind the graph has. `select` takes rule ids the way the CLI's `--select` does.

A finding is a dict with `rule` (`quick/QS002`), `code` (`QS002`), `tool`, `severity` (`error`, `warning`, `info`), `line`, `column`, `message` and `hint`.

### Classes

| Class | Use |
|---|---|
| `QuantumProgram` | `.instructions`, `len()`, `num_qubits`, `num_clbits` |
| `QuantumInstruction` | `name`, `qubits`, `clbits`, `params`, `location` (a `SourceLocation` or `None`), `metadata` (`guards` for instructions inside an `if`/`switch` branch) |
| `SourceLocation` | `line`, `column`, `end_line`, `end_column`, and `via`: the lines of the calls that led there, outermost first |
| `DependenceGraph(program, rules=None)` | Builds the graph (a networkx `MultiDiGraph`, one node per instruction, edges labelled with their `DependencyType`). `rules=None` means the baseline rules. |
| `QuantumSlicer()` | Static methods that take the graph: `backward_slice(dg, criterion)` and `forward_slice(dg, criterion)` with a `SlicingCriterion`, `chop(dg, source_idx, target_idx)`, `backward_slices(dg, node_indices)` (one slice per criterion, as a dict), and `qubit_criterion(program, qubit)` and `measurements_of(program)` for slicing from a qubit |
| `SlicingCriterion(node_idx, qubits=[], dep_types=None)` | A criterion for `QuantumSlicer`. `qubits` is not read by the slicer yet. |
| `DependencyType`, `DependencyRule` | The kinds of dependence and the base class for a rule. See [Dependency type names](#dependency-type-names). |
| `StaticQiskitParser`, `StaticOpenQASMParser` | The front ends. After a parse, `.warnings` lists what was skipped or approximated. |
| `StaticParseError` | Raised when a program cannot be read statically; carries the line |

## JSON API

Served by the web app (`webapp/app.py`). Requests and responses are JSON. Responses of 4 KB or more are gzipped for a client that accepts it. There is no authentication; the deployed sites rate-limit `/api/analyze` to 30 requests a minute per address and bodies to 2 MB.

| Endpoint | Method | Body or parameters | Returns |
|---|---|---|---|
| `/api/examples` | GET | | `{examples, groups}`: every bundled example with `key`, `title`, `blurb`, `category`, `file`, `interpreter` |
| `/api/examples/<key>` | GET | | One example, with its `source` and `filename` |
| `/api/analyze` | POST | `{source, filename, language, profile, lint_rules, bindings, circuit}` | The analysis (below) |
| `/api/slice` | POST | `{token, node_idx, direction, dep_types, target_idx, node_indices}` | The slice (below) |
| `/api/linters` | GET | | `{linters, default, plugin_errors}`: each linter with its rules, and the default selection |
| `/api/linters/rules/<id>` | GET | | One rule explained: what it checks, its limits, an example and its fix, and what the rule reports on each |
| `/api/benchmark` | GET | `?dataset=<id>` | The dataset's bugs. Only when the benchmark is enabled. |
| `/api/benchmark/bugs/<key>` | GET | `?dataset=<id>` | One bug's buggy and fixed source. Only when enabled. |
| `/api/benchmark` | POST | `{lint_rules, profile, dataset}` | The grading. Only when enabled. |

The benchmark routes answer 404 unless the app was started with `--benchmark` or `QSLICER_BENCHMARK=1`.

### `POST /api/analyze`

| Field | Required | Meaning |
|---|---|---|
| `source` | yes | The program text, at most 256 KB |
| `filename` | no | Used for messages, and to choose the front end when `language` is missing |
| `language` | no | `qiskit-static` or `qasm-static`. `qasm` (through `qiskit.qasm3`) only where `QSLICER_QASM_IMPORT=1`. `qiskit` is refused with `execution_disabled`. |
| `profile` | no | Dependency rule profile; `baseline` (default) is the only one |
| `lint_rules` | no | A list of rule ids (`quick/QS002`) or linter ids (`lintq`). Missing means the default selection; `[]` means no linting. |
| `bindings` | no | Values for what only a run decides: up to 50 `{name, line, value}`, `value` as a Python literal. Qiskit only. |
| `circuit` | no | Which of the file's circuits to analyse, an index into `circuits`. Default 0, the main one. Qiskit only. |

A successful response has `ok: true` and:

| Field | Contents |
|---|---|
| `token` | Names the dependence graph cached on the server. Pass it to `/api/slice`. |
| `nodes` | One per instruction: `id` (the index), `name`, `label`, `qubits`, `clbits`, `params`, `category`, `is_measurement`, `condition_clbits`, `line`, and `source` (`line`, `column`, `end_line`, `end_column`, `via`) |
| `edges` | `{source, target, dependency, rule, key}` |
| `gates` | A reference card per gate name the nodes use (`gates[node.name]`) |
| `diagnostics` | Lint findings and parser warnings, each with `rule`, `code`, `severity`, `line`, `column`, `message`, `hint` |
| `dependency_types` | Each kind that ran, its description and edge count |
| `insights` | The state insights for the circuit |
| `circuits` | Every circuit the file builds, so another can be picked with `circuit` |
| `stats`, `program`, `rules`, `route`, `console` | Counts, sizes, the rules that ran, the front end used, and what the CLI would print |

The same request again is answered from a cache (`X-Analysis-Cache: hit`). The server keeps the 24 most recent analyses.

### `POST /api/slice`

| Field | Meaning |
|---|---|
| `token` | From `/api/analyze` |
| `node_idx` | The criterion |
| `direction` | `backward` (default), `forward` or `chop` |
| `target_idx` | For a chop: the instruction to stop at |
| `node_indices` | Instead of `node_idx`: 1 to 16 criteria for one backward slice from all of them |
| `dep_types` | Kinds to follow, by name (`["DATA_QUBIT", "MEASUREMENT"]`). Missing means all. |

Returns `{ok, slice, size, total, direction, node_idx, dep_types, console}`, where `slice` is the sorted list of instruction indices.

```bash
curl -s -X POST http://127.0.0.1:5000/api/analyze -H 'Content-Type: application/json' \
     -d '{"filename": "bell.py", "source": "from qiskit import QuantumCircuit\nqc = QuantumCircuit(2, 2)\nqc.h(0)\nqc.cx(0, 1)\nqc.measure([0, 1], [0, 1])\n"}'
# ... "token": "…", "nodes": [ … 4 nodes … ] ...

curl -s -X POST http://127.0.0.1:5000/api/slice -H 'Content-Type: application/json' \
     -d '{"token": "<token>", "node_idx": 3}'
# {"ok": true, "slice": [0, 1, 3], "size": 3, "total": 4, ...}
```

## Errors

Every failure has `ok: false` and an `error` object:

```json
{"ok": false, "diagnostics": [],
 "error": {"kind": "execution_disabled", "stage": "validation",
           "message": "Executing submitted Python is disabled on this server.",
           "detail": "...", "hint": "Use language \"qiskit-static\", ...", "line": 0}}
```

`stage` says where it failed (validation, parsing, slicing), and `line` is the source line when there is one. A program that cannot be analysed still comes back as HTTP 200 with `ok: false`, with any lint findings in `diagnostics`, so the page can show both. A malformed request is a 4xx.

| `kind` | Status | Meaning |
|---|---|---|
| `invalid_request` | 400 | A field has the wrong type or is out of range |
| `empty_input` | 400 | No source |
| `too_large` | 413 | Source over 256 KB |
| `execution_disabled` | 400 | `language="qiskit"`, `python` or `py`: the executing route was removed |
| `unsupported_language` | 400 | A `language` the server does not offer |
| `syntax_error` | 200 | The Python does not parse |
| `qasm_error` | 200 | The OpenQASM does not parse or uses something unsupported |
| `static_error` | 200 | The static parser could not work out the circuit; `line` says where |
| `needs_value` | 200 | The circuit depends on something only a run decides. `error.needs` gives `name`, `line`, `kind`, `expression`; resend with a matching entry in `bindings`. |
| `invalid_binding` | 200 | A `bindings` value is not a literal, or does not match a variable |
| `no_circuit` | 200 | The file builds no circuit |
| `empty_program` | 200 | The circuit has no instructions |
| `too_expensive`, `too_deep` | 200 | A parse limit was hit: steps, instructions, time, or nesting |
| `stale_token` | 409 | `/api/slice` with a token no longer cached (server restart or eviction). Analyse again. |
| `internal_error` | 500 | A bug. The server log has the traceback. |

## Dependency type names

The same names are used in `--deps`, `dep_types`, `DependencyType` and `edges[].dependency`.

| Name | Default | An edge from A to B means |
|---|---|---|
| `DATA_QUBIT` | on | A writes a qubit that B later uses |
| `DATA_CLASSICAL` | on | A writes a classical bit that B reads (reaching definitions) |
| `MEASUREMENT` | on | B is conditioned on A's measurement |
| `CONTROL_CLASSICAL` | on | B sits inside the `if`/`switch` branch that A decides |
| `ENTANGLEMENT` | off | B acts on a qubit that A entangled |
| `PHASE` | off | B depends on A through a phase-changing gate |

Why each exists is on [Quantum Dependencies](Research/Quantum-Dependencies).
