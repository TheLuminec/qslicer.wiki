> [!note] Purpose:
>
> Close the project and hand it to a new team. This page says what QSlicer is, where everything lives, what state it is in, and what to work on first. The pages it links to have the detail.

This page is the starting point for a team taking over QSlicer after the 2026 capstone. Read it first, then the [Developer Guide](Project-Documentation/Developer-Guide) to get the code running.

> [!note] Summary:
>
> - **Product.** QSlicer reads a Qiskit or OpenQASM 2/3 program without running it, builds a dependence graph of its instructions, slices it and lints it. It ships as a web app, a `qslicer` command and a Python package (version 0.2.0 on PyPI).
> - **State at close (November 2026).** Every requirement in [Requirements](Product-Documentation/Requirements) is met except three, which are kept as strict `xfail` tests: the entanglement and phase rule toggle (FR-10), leaving uncomputed gates out of a slice (FR-16), and JSON export of a slice from the page (FR-22).
> - **Code.** One Python package (`qslicer/`), a Flask app on top of it (`webapp/`), and a test suite of about 1,670 tests that runs in under two minutes. No build step for the front end.
> - **Process.** GitLab issues and merge requests, a branch per piece of work, two reviewers, and a definition of done in the [Working Agreement](Project-Documentation/Working-Agreement).
> - **First things to do.** Get access to the places in [Where everything lives](#where-everything-lives), run the tests, then pick from [Open work](#open-work).

---

### Contents

1. [Product purpose](#product-purpose)
2. [Where everything lives](#where-everything-lives)
3. [Tech stack](#tech-stack)
4. [State of the product](#state-of-the-product)
5. [Constraints](#constraints)
6. [Open work](#open-work)
7. [First week for a new team](#first-week-for-a-new-team)
8. [The rest of the documentation](#the-rest-of-the-documentation)

## Product purpose

Classical programmers can ask a slicer "which lines can affect this value?". Quantum programmers had no such tool. QSlicer answers that question for quantum programs: a **backward slice** from an instruction is everything it depends on, and a **forward slice** is everything it can affect. Every node in the graph links back to the source line that made it, so the slice is shown on the code, not just on a diagram.

On top of the slicer sit linters that catch common quantum and Qiskit mistakes (29 rules on by default, plus an optional port of LintQ), and state insights that prove what they can about each qubit (fixed outcomes, phase kickback, gates with no effect, mirrored pairs).

The vision and success criteria are in the [Charter](Project-Documentation/Charter). The reasoning behind the design is in the Research pages, starting with [Quantum Slicing](Research/Quantum-Slicing) and [Dependence Graph](Research/Dependence-Graph).

## Where everything lives

| What | Where | Notes |
|---|---|---|
| Source (primary) | GitLab: `2026-spring-to-fall-capstone-projects/slicing-for-quantum-programs/slicing-for-quantum-programs` | Issues, boards, merge requests. `main` is the release branch. |
| Source (mirror) | https://github.com/TheLuminec/qslicer | Same `main`. The PyPI release workflow runs here, because it uses GitHub Actions. |
| This wiki | The GitLab project's wiki, a separate git repository | Usually cloned into `wiki/` inside a checkout of the code, where the code repository leaves it untracked. Commit wiki changes in `wiki/`, not in the code repository. |
| Package | https://pypi.org/project/qslicer/ (and TestPyPI) | `pip install qslicer` |
| Campus web app | http://quantum-slicing.capstone.csi.miamioh.edu | The host the files in `deploy/` describe. See [Deployment and Release](Project-Documentation/Deployment-and-Release). |
| Public web app | https://qslicer.calebturner.dev | Kept running by Caleb Turner (turne249@miamioh.edu) on a personal domain. |
| Demo video | https://youtu.be/JzMDUUVenLM | A walk through the web app |
| Course material | Linked from [Home](Home) | Instructional design, agile practices lookup |

Access a new team needs: Developer or Maintainer on the GitLab project (code and wiki), a login on the campus host if it will keep running, and, for releases, collaborator access to the GitHub mirror and to the `qslicer` project on PyPI and TestPyPI. Caleb Turner (turne249@miamioh.edu) is keeping the project alive and is the contact for access and for questions about it.

## Tech stack

| Layer | What we use | Why |
|---|---|---|
| Language | Python 3.10 to 3.12 | Qiskit is a Python library, and the static Qiskit front end reads Python's own `ast` |
| Quantum library | Qiskit **2.6.0**, pinned | The parsers and two lint rules are written against exactly this version; see [Constraints](#constraints) |
| OpenQASM | `openqasm3[parser]` 1.0.2 (the reference parser) | Syntax only; our own interpreter gives it meaning |
| Graph | networkx (`MultiDiGraph`) | Several labelled edges between the same two instructions |
| Web server | Flask 3.1, gunicorn on Linux, waitress on Windows | Small, no database needed |
| Front end | Jinja templates, plain JavaScript, hand-drawn SVG | No build step and no CDN, so the site works offline |
| Desktop viewer | matplotlib (`qslicer viz`) | Optional extra: `pip install "qslicer[viz]"` |
| Tests | pytest, plus Node's built-in test runner for the JavaScript | |
| CI and release | GitHub Actions (`.github/workflows/release.yml`), PyPI trusted publishing | |
| Hosting | Ubuntu, nginx, a hardened systemd unit | |

## State of the product

What works, in one list:

- **Front ends.** Static Qiskit (an interpreter over the syntax tree) and static OpenQASM 2/3. Neither runs the submitted program. See [Static Parsing](Research/Static-Parsing).
- **Dependence graph.** Four rules on by default (qubit data, classical data, measurement, classical control). Entanglement and phase rules exist but ship disabled.
- **Slicing.** Backward, forward, chop between two instructions, from a qubit's last measurement, and several backward slices at once.
- **Linting.** 18 quick checks (`QS`), 11 dependence checks (`QD`), a LintQ port that matches the original line for line, and an adapter for the original LintQ through CodeQL.
- **Insights.** A forward pass over the circuit that marks what it can prove about each qubit. See [State Insights](Research/Quantum-Slicing/State-Insights).
- **Web app.** Slicer, Lint, Quantum Info, Team and (optional) Benchmark pages. Large circuits stay responsive; see [Performance Optimizations](Product-Documentation/Performance-Optimizations).
- **Evaluation.** The linters were graded on the 62 Bugs4Q bugs; see [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark).

Releases so far:

| Version | Date | What changed |
|---|---|---|
| 0.1.0 | 2026-11-12 | First release on PyPI |
| 0.1.1 | 2026-11-19 | Web app and lint fixes from the `video_fixes` branch, and the Console tab showing what the CLI prints |
| 0.2.0 | 2026-11-19 | The dependence graph rework: `qslicer/qdg.py` became `qslicer/dependence_graph.py` and the class `DependenceGraph`. This changes the Python API, hence the minor version. |

Submitted programs stopped being executed on 2026-10-26, before the first release.

## Constraints

These shape what can change and how. Breaking one usually breaks a test on purpose.

| Constraint | Why | Where it is enforced |
|---|---|---|
| **Static analysis only.** Nothing a user submits is executed. | Executing a submitted file runs any code in it on the server. The executing route was removed before the first release, so every version from 0.1.0 on is static only. | The API refuses `language="qiskit"` with `execution_disabled`; `tests/webapp/test_webapp_sandbox.py` |
| **Qiskit is frozen at 2.6.0.** | The static parser models Qiskit's API, QS011 lists the APIs 2.6 removed, and the LintQ port matches LintQ on 2.6. | `requirements.txt`, `tests/core/test_qiskit_version.py`. Moving version means bumping three pins together, running everything, and updating the README. |
| **One gunicorn worker.** | The dependence graph cache that slice tokens point at lives in process memory. | `deploy/quantum-slicer.service`. To scale, move the cache out of process; do not add workers. |
| **Conservative approximations are allowed.** | A slice may include too much, never too little. | FR-15, the slicer tests |
| **Dependency types are plug-ins.** | Adding one must need only a new rule class (NFR-09). | `qslicer/dependencies/` |
| **Parse limits.** | A hostile or huge file must not take the server down. | 2,000,000 steps, 200,000 instructions, `QSLICER_PARSE_TIMEOUT` (20 s), 256 KB source, a sandboxed child process per analysis |
| **Licenses.** | The project is MIT; the LintQ port and its tests are MIT, Bugs4Q is Apache 2.0. | Their `LICENSE` files ship beside the code they cover |

## Open work

In rough order of value. The first three are tracked as strict `xfail` tests in `tests/webapp/test_webapp_requirement_gaps.py`: when one starts passing, the run fails, and that is the cue to remove the marker and update [Requirements](Product-Documentation/Requirements).

| Item | Requirement | Where to start |
|---|---|---|
| Leave out entangling gates that are uncomputed before the criterion | FR-16 | [Uncomputation](Research/Uncomputation), [Entanglement Dependence](Research/Quantum-Dependencies/Entanglement-Dependence). QD08 already finds the simplest case (a self-inverse gate applied twice). |
| Turn the entanglement and phase rules on and let the user toggle them | FR-10 | Add a second rule profile in `qslicer/dependence_graph.py` and expose it on the page |
| JSON export of a slice from the page | FR-22 | The API already returns JSON; it needs a button in `webapp/static/js/slicer.js` |
| Loop-carried dependences for run-time loops | | A run-time `while` stays one node today |
| Chunking large programs | | A proposal in [Static Parsing](Research/Static-Parsing): summarise loop iterations and helper calls at their wire boundary |
| A benchmark of student-style bugs | | Bugs4Q is mostly library misuse; [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark) lists other sources |
| `SlicingCriterion.qubits` | | Qubit slices start from the qubit's last measurement; the slicer does not read this field yet |
| Faster cold parse of very large files | | About 2.2 s for the Shor example; see [Performance Optimizations](Product-Documentation/Performance-Optimizations#what-is-left) |

## First week for a new team

1. Get access to GitLab, the wiki and (if you will release) the GitHub mirror and PyPI.
2. Read the [Charter](Project-Documentation/Charter), this page, and [Product Designs](Product-Documentation/Product-Designs).
3. Set up the code with the [Developer Guide](Project-Documentation/Developer-Guide) and run `pytest`. Everything should pass apart from the three expected failures.
4. Run the web app, load the Teleportation example, and click a measurement. Then read [Quantum Slicing](Research/Quantum-Slicing) to see why the slice is what it is.
5. Read the [Risk Management](Project-Documentation/Risk-Management) page, and ask Caleb Turner for the access you need.
6. Agree your own [Working Agreement](Project-Documentation/Working-Agreement) and move the [Open work](#open-work) you take on to issues on the board.

## The rest of the documentation

| Page | For |
|---|---|
| [Developer Guide](Project-Documentation/Developer-Guide) | Setting up, the repository, building, extending |
| [Testing and CI](Project-Documentation/Testing-and-CI) | Running and writing tests, CI |
| [API Reference](Project-Documentation/API-Reference) | The command line, the Python API and the JSON API |
| [Deployment and Release](Project-Documentation/Deployment-and-Release) | Running the web app on a server, publishing to PyPI |
| [Milestone Plan](Project-Documentation/Milestone-Plan) | What was built when |
| [Risk Management](Project-Documentation/Risk-Management) | Risks a new team inherits |
| [Requirements](Product-Documentation/Requirements) | What it must do, and its status |
| [Product Designs](Product-Documentation/Product-Designs) | How the pieces fit together |
| Repository `README.md`, `webapp/README.md`, `deploy/README.md`, `benchmarks/README.md` | The same facts next to the code; when the two disagree, the code and its READMEs win |
