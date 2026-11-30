> [!note] Purpose:
>
> Get a new developer from a fresh machine to a running web app, a passing test suite and a first change. Read the [Handoff](Project-Documentation/Handoff) first for what the project is and where things live.

This page covers setting up a machine and an IDE, what is in the repository, how to build the package, and how to add the things people most often add: a lint rule, a linter, an example circuit and a dependency type.

> [!note] Summary:
>
> - **Python 3.10 to 3.12, a virtualenv, two `pip install`s.** `pip install -r requirements.txt` pins Qiskit 2.6.0 and the rest; `pip install -e .` adds `qslicer` itself.
> - **Run the app with `python webapp/app.py`** and open http://127.0.0.1:5000/. No front-end build step.
> - **Build the package with `python -m build`.** The version lives only in `qslicer/__init__.py`.
> - **Node.js is optional** and only needed for the JavaScript tests, which are skipped without it.
> - **Everything after the IR is shared**, so a change to the graph, slicer or linters shows up in the web app, the CLI and `qslicer viz` at once.

---

### Contents

1. [Prerequisites](#prerequisites)
2. [Set up a checkout](#set-up-a-checkout)
3. [IDE setup](#ide-setup)
4. [Run it](#run-it)
5. [Repository layout](#repository-layout)
6. [Configuration](#configuration)
7. [Build the package](#build-the-package)
8. [Common changes](#common-changes)
9. [Conventions](#conventions)
10. [Troubleshooting](#troubleshooting)

## Prerequisites

| Tool | Version | Needed for |
|---|---|---|
| Python | 3.10, 3.11 or 3.12 (CI tests all three; we developed on 3.12) | Everything |
| git | any recent | Cloning the code and the wiki |
| Node.js | 18 or later | Only the JavaScript unit tests in `tests/js/` |
| CodeQL CLI and a LintQ checkout | | Only the `lintq-codeql` linter and the slow LintQ conformance tests. Optional. |

Windows, macOS and Linux all work for development. The production host is Ubuntu.

## Set up a checkout

```bash
git clone https://gitlab.csi.miamioh.edu/2026-spring-to-fall-capstone-projects/slicing-for-quantum-programs/slicing-for-quantum-programs.git
cd slicing-for-quantum-programs
git clone https://gitlab.csi.miamioh.edu/2026-spring-to-fall-capstone-projects/slicing-for-quantum-programs/slicing-for-quantum-programs.wiki.git wiki

python -m venv .venv
# Windows:        .venv\Scripts\activate
# macOS / Linux:  source .venv/bin/activate

pip install -r requirements.txt    # Qiskit 2.6.0 and the exact versions the tests run on, plus Flask
pip install -e .                   # qslicer itself, editable, and the `qslicer` command
pip install pytest                 # if it is not already there
```

Check it:

```bash
qslicer --version          # 0.2.0
qslicer rules              # every linter and rule id
pytest -m "not slow"       # the quick part of the suite
```

`pip install -e ".[viz]"` adds matplotlib for `qslicer viz` (`requirements.txt` already has it). `pip install -e ".[qasm3]"` adds `qiskit-qasm3-import` for the API-only `qiskit.qasm3` route (`requirements.txt` has that too).

## IDE setup

We used **VS Code** with the Python extension. The repository's `.vscode/settings.json` already turns on pytest discovery over `tests/`:

1. Open the repository folder.
2. **Python: Select Interpreter** and pick `.venv`.
3. The Testing panel lists every test; run or debug one from there.
4. To debug the web app, add a launch configuration that runs `webapp/app.py` with the `.venv` interpreter. `app.py` starts Flask in debug mode, whose reloader runs the app in a child process; pass `"subProcess": true` in the VS Code configuration so breakpoints are hit.

PyCharm works the same way: set `.venv` as the project interpreter and pytest as the test runner. `pytest.ini` sets `pythonpath = .`, so tests import `qslicer` from the checkout even without the editable install.

Some of us also used Claude Code. `.claude/launch.json` (git-ignored) holds a local launch entry for the web app on port 5000; make your own if you use it.

## Run it

**The web app:**

```bash
python webapp/app.py                 # http://127.0.0.1:5000/
python webapp/app.py --benchmark     # also serve the Benchmark page
```

Go to **Slicer**, pick an example, press **Analyze**, and click a node. Templates, CSS and JavaScript are served straight from `webapp/templates/` and `webapp/static/`, so a refresh picks up a front-end change. `python webapp/app.py` runs Flask in debug mode on 127.0.0.1 only, and reloads itself after a Python change. Never expose it to a network; [Deployment and Release](Project-Documentation/Deployment-and-Release) covers serving it properly.

**The command line** (see [API Reference](Project-Documentation/API-Reference#command-line) for every option):

```bash
qslicer lint qslicer/examples/linter_showcase.py
qslicer slice qslicer/examples/quantum_teleportation.py --qubit 2
qslicer viz qslicer/examples/shors_algorithm.py
```

**From Python:**

```python
import qslicer
program = qslicer.parse_file(qslicer.example_path("bell_pair.py"))
print(sorted(qslicer.backward_slice(program, len(program) - 1)))
```

## Repository layout

```
.
├── qslicer/                 The package (pip install .)
│   ├── __init__.py          Public API and __version__
│   ├── cli.py               The `qslicer` command
│   ├── ir/                  QuantumInstruction, SourceLocation, QuantumProgram
│   ├── parsers/             Static Qiskit and OpenQASM front ends (plus two older ones kept for tests)
│   ├── dependencies/        DependencyType and one rule class per kind of dependence
│   ├── dependence_graph.py  DependenceGraph and the rule profiles
│   ├── slicer.py            QuantumSlicer and SlicingCriterion
│   ├── insights/            State tracker, mirrored pairs, the summary the views draw
│   ├── lint/                Registry, quick checks, plugins/ (dependence checks, LintQ), lintq/ (the port)
│   ├── viz/                 `qslicer viz`
│   ├── gates.py             Gate reference cards and gate flag sets
│   └── examples/            Bundled circuits and manifest.json
├── webapp/                  Flask app: app.py (routes), analysis.py (bridge to qslicer), sandbox.py,
│                            benchmark.py, rule_docs.py, templates/, static/
├── benchmarks/              run_benchmark.py and the vendored Bugs4Q dataset
├── tests/                   core/, webapp/, benchmark/, lintq/, js/
├── deploy/                  nginx config, systemd unit, deployment README
├── .github/workflows/       release.yml (test, build, publish to PyPI)
├── .gitlab/                 Issue and merge request templates
├── Attachments/             Images for the READMEs, and early sample circuits
└── wiki/                    This wiki (its own repository)
```

How the pieces call each other is on [Product Designs](Product-Documentation/Product-Designs#components). The key idea: the front ends turn source into a `QuantumProgram`, and everything after that (graph, slicer, insights, dependence checks) does not know which language it came from.

## Configuration

Everything is set with environment variables. None is needed for development.

| Variable | Default | Effect |
|---|---|---|
| `QSLICER_PARSE_TIMEOUT` | `20` | Seconds a static parse may take |
| `QSLICER_BENCHMARK` | off | `1` serves the Benchmark page and `/api/benchmark` (same as `--benchmark`) |
| `QSLICER_SANDBOX` | on where supported | `0` runs analyses in the server process instead of a limited child process. The sandbox needs Unix resource limits, so on Windows analyses always run in the server process. |
| `QSLICER_SANDBOX_MEM_MB` | `768` | Memory a sandboxed analysis may use above its starting size |
| `QSLICER_SANDBOX_TIMEOUT` | parse timeout + 15 s | Wall-clock deadline of a sandboxed analysis |
| `QSLICER_SANDBOX_JOBS` | `2` | Sandboxed analyses at once |
| `QSLICER_QASM_IMPORT` | off | `1` allows `language="qasm"` (the `qiskit.qasm3` route) on the web app |
| `QSLICER_LINTER_PLUGINS` | none | Extra linter modules to load, comma-separated |
| `QSLICER_CODEQL`, `QSLICER_LINTQ` | none | Paths to the CodeQL CLI and a LintQ checkout, for the `lintq-codeql` linter |
| `QSLICER_CODEQL_PYTHON` | | The Python CodeQL uses to extract the program, when it differs from the current one |

## Build the package

```bash
pip install build twine
python -m build                  # dist/qslicer-<version>.tar.gz and dist/qslicer-<version>-py3-none-any.whl
twine check --strict dist/*      # the metadata PyPI will show
```

- The version is read from `__version__` in `qslicer/__init__.py`. It is the only copy; change it there.
- The PyPI page is `qslicer/README.md`, not the root README. Keep it in step when the CLI or the Python API changes.
- Package data (the examples, the LintQ `LICENSE` and README, the CodeQL helper) is listed in `pyproject.toml` under `[tool.setuptools.package-data]`. A new kind of file in the package has to be added there or it will be missing from the wheel.
- To try a built wheel the way CI does: make a fresh venv, `pip install dist/*.whl`, then run `qslicer --version` and `qslicer rules` from outside the checkout.

Publishing is done by CI; see [Deployment and Release](Project-Documentation/Deployment-and-Release#releasing-the-package).

## Common changes

### A lint rule

1. Quick checks (`QS` codes, read the Python source) live in `qslicer/lint/quick_checks.py`. Dependence checks (`QD` codes, read the IR and the graph) live in `qslicer/lint/plugins/dependence_checks.py`. Follow a neighbouring rule.
2. Add an entry to `webapp/rule_docs.py`: what it checks, its limits, a buggy example and its fix. `tests/webapp/test_webapp_rule_docs.py` fails until it is there, and fails again if the example stops firing.
3. Add tests in `tests/benchmark/test_linters.py`.
4. Run the benchmark (`python benchmarks/run_benchmark.py --rules quick,dependence`) and record the effect on [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark).

### A linter

A module in `qslicer/lint/plugins/` that defines `LINTER` or `LINTERS` (see `dependence_checks.py`, or `lintq.py` for one that wraps an outside tool). It can also come from an installed package under the `qslicer.linters` entry point group, or a module named in `QSLICER_LINTER_PLUGINS`. It then shows in the Lint menu, the benchmark and the CLI with no other change. Each rule still needs its `rule_docs.py` entry.

### An example circuit

Drop a `.py` (or OpenQASM 3 `.qasm`) file in `qslicer/examples/` and add it to `manifest.json` (`key`, `file`, `category`, `title`, `blurb`, `highlight`). A Python example needs a module-level `QuantumCircuit`, because the tests compare it against the executing parser. If its docstring or blurb makes a claim about the slice or the lint findings, check it against what the app returns.

### A dependency type

1. Add the type to `DependencyType` in `qslicer/dependencies/dependency_rules.py`, and a `DependencyRule` subclass in `qslicer/dependencies/rules.py`. A rule scans the program in order and adds labelled edges; the slicer needs no change (NFR-09).
2. Register it in a rule profile in `qslicer/dependence_graph.py`. Only `baseline` exists; a new kind that should not be on by default is the moment to add a second profile (FR-10).
3. Give it a colour in `webapp/static/js/swatches.js` and a description where the Quantum Info page lists the kinds.
4. Add tests in `tests/core/test_rules.py`, and hand-derived expected slices in `tests/core/test_slicer.py`.

### The static parsers

`qslicer/parsers/staticqiskitparser.py` and `staticopenqasmparser.py` say in their docstrings what they model. A new Qiskit method or Python built-in is usually a few lines in the interpreter plus a case in `tests/core/test_static_parser.py` or `test_static_frontend_coverage.py`. Keep the safety rules: no `import`, `eval`, `exec` or `compile`, no attribute starting with `_`, and every loop counted against the step limit. `tests/core/test_parser_dos.py` checks the limits.

## Conventions

- **Branch per issue**, merged into `main` through a GitLab merge request with the template's checklist filled in. Two reviewers. See the [Working Agreement](Project-Documentation/Working-Agreement).
- **Tests with the change.** A test that verifies a requirement carries `@pytest.mark.requirement("FR-xx")`. See [Testing and CI](Project-Documentation/Testing-and-CI).
- **Docs with the change.** The repository READMEs for commands and behaviour, this wiki for the reasoning. The rule docs for every lint rule.
- **Qiskit stays at 2.6.0** unless the move is the change. Bump `qiskit`, `qiskit-aer` and `qiskit-qasm3-import` together, run the whole suite, and update the README's "Supported Qiskit version".
- **No front-end dependencies.** No CDN, no bundler; plain JavaScript files loaded by the templates.
## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `test_qiskit_version.py` fails | Another Qiskit is installed. `pip install -r requirements.txt` again. |
| Some tests skipped | Expected. The JavaScript tests skip without Node.js on `PATH`, the sandbox tests skip on Windows, and the CodeQL conformance test skips unless CodeQL and LintQ are configured. On a Windows machine without Node that is nine skips. |
| A slice says "no longer cached, press Analyze again" | The server restarted, or the analysis fell out of the 24-entry cache. Expected. |
| `ModuleNotFoundError: qslicer` when running `webapp/app.py` | Run from the repository root, or `pip install -e .`. |
| `qslicer viz` does nothing | matplotlib has no interactive backend. Use `--save out.png`, or install Tk. |
| `needs_value` error on a Qiskit file | The circuit depends on something only a run decides (an unseeded random draw, `input()`). Give it a value: the page asks for one under the error, and `qslicer viz` takes `--set NAME=VALUE`. |
