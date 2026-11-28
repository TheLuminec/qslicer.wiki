> [!note] Purpose:
>
> Provide product designs the the various attributes of a product.  Designs are a quick and easy way to present a great deal of information about a product.  The process of creating the diagram is most helpful to a team because the team worked together to develop it.

This page shows how QSlicer is put together: the pipeline a program goes through, the components in the repository, the pages of the web app, and how it is deployed.

> [!note] Summary:
>
> - **One pipeline, three ways in.** Source code goes through a static front end into a flat IR, then into the dependence graph, the slicer, the linters and the state insights. The web app, the `qslicer` command and the Python API all sit on top of that same pipeline.
> - **Nothing is executed.** Both front ends rebuild the circuit by reading the code. The route that ran submitted Python was removed from the web app.
> - **Everything after the IR is language-independent.** Qiskit and OpenQASM end up in the same `QuantumProgram`, so the graph, slicer, dependence checks and insights do not care which one came in.

---

## Pipeline

```mermaid
flowchart LR
    SRC["Quantum program<br/>.py or .qasm"] --> FE["Static front end<br/>Qiskit: our interpreter over the ast<br/>OpenQASM: reference parser + our interpreter"]
    FE --> IR["Flat IR (QuantumProgram)<br/>one instruction per gate as it runs<br/>if / switch: a predicate and its guarded branches<br/>source span on every instruction"]
    IR --> DG["Dependence graph<br/>4 rules on by default"]
    DG --> SL["Slicer<br/>backward, forward, chop,<br/>per qubit, several at once"]
    IR --> IN["State insights<br/>kickback, no effect, fixed outcomes,<br/>correlations, mirrored pairs"]
    SRC --> LQ["Quick checks + LintQ port<br/>(read the Python source)"]
    IR --> DC["Dependence checks<br/>(read the IR, QD01 reads the graph)"]
    SL --> OUT["Web app, CLI, Python API, qslicer viz"]
    IN --> OUT
    LQ --> OUT
    DC --> OUT
```

| Step | What happens | Wiki page |
|---|---|---|
| Parse | A static front end rebuilds the circuit and records where each instruction came from. Values only a run could decide are asked from the user. | [Static Parsing](Research/Static-Parsing) |
| Build the graph | One rule per kind of dependence adds labelled edges | [Dependence Graph](Research/Dependence-Graph) |
| Slice | Reachability on the graph, over the kinds the user picks | [Quantum Slicing](Research/Quantum-Slicing) |
| Insights | One forward pass that proves what it can about each qubit | [State Insights](Research/Quantum-Slicing/State-Insights) |
| Lint | Four registered linters, findings tied to lines and nodes | [Linting](Research/Linting) |

## Components

| Component | Where | Notes |
|---|---|---|
| IR | `qslicer/ir/` | `QuantumInstruction` (name, qubits, clbits, params, `SourceLocation`, metadata such as `guards`) and `QuantumProgram` |
| Front ends | `qslicer/parsers/` | `staticqiskitparser.py` and `staticopenqasmparser.py` are what the app uses. The executing `qiskitparser.py` stays for comparison tests, and `openqasmparser.py` (`qiskit.qasm3`) is API-only |
| Dependence rules | `qslicer/dependencies/` | One class per kind. Adding a kind needs only a new rule class (NFR-09) |
| Dependence graph | `qslicer/dependence_graph.py` | A networkx `MultiDiGraph` and the rule profiles (`baseline` is the only one) |
| Slicer | `qslicer/slicer.py` | `QuantumSlicer` and `SlicingCriterion` |
| Insights | `qslicer/insights/` | `state.py` (state tracker), `mirrors.py`, `summary.py` (what the page and the viewer draw) |
| Linters | `qslicer/lint/` | The registry, quick checks, dependence checks, the LintQ port and the CodeQL adapter |
| Desktop viewer | `qslicer/viz/` | `qslicer viz`, a matplotlib window drawn like the web page's graph |
| CLI | `qslicer/cli.py` | `lint`, `list`, `slice`, `rules`, `viz` |
| Web app | `webapp/` | Flask routes (`app.py`), the bridge to `qslicer` (`analysis.py`), rule docs, benchmark, templates and plain JavaScript with no build step |
| Benchmark | `benchmarks/` | `run_benchmark.py` and the vendored Bugs4Q programs |
| Deployment | `deploy/` | nginx config and the systemd unit |

## Web app pages

| Page | What it is for |
|---|---|
| `/` | Landing page |
| `/slicer` | The tool: the editor on the left, and the Graph, Instructions and Console tabs on the right |
| `/lint` | Picks the lint rules and explains each one with a worked example and its fix |
| `/quantum` | Quantum Info: background on quantum programs and the dependence graph for readers without a physics background |
| `/team` | Who built it |
| `/benchmark` | Grades the selected lint rules on Bugs4Q. Off unless the app is started with `--benchmark` or `QSLICER_BENCHMARK=1` |

The page is dark by default, with a light theme (header toggle or `?theme=light`) and a grey, classic desktop look (`?theme=grey`).

## Deployment

- **nginx in front of gunicorn**, under a hardened systemd unit (`DynamicUser`, `IPAddressDeny=any`, memory and task caps, a read-only filesystem). nginx limits `/api/analyze` to 30 requests a minute per address and bodies to 2 MB. Windows uses `waitress` instead.
- **One worker with several threads, on purpose.** The dependence graph cache lives in process memory, so a second worker would not recognise another's slice tokens.
- **Nothing a visitor submits is executed**, since both front ends on the site are static.
- Details are in the repository's `deploy/README.md`.

## Release

The package is built and published to TestPyPI and PyPI from `.github/workflows/release.yml` with trusted publishing, so no token is stored. The version lives only in `qslicer/__init__.py` (currently `0.2.0`). The steps are in the repository README under "Releasing".
