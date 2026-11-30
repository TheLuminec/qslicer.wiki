> [!note] Purpose:
>
> How QSlicer is tested, how to run the tests, what a new test should look like, and what runs automatically. This is the "Testing" QA gate of the [Working Agreement](Project-Documentation/Working-Agreement) and the verification side of IEEE 1012 in the [Charter](Project-Documentation/Charter).

> [!note] Summary:
>
> - **`pytest` runs everything**, Python and JavaScript, in about a minute and a half: 1,673 tests at version 0.2.0.
> - **A clean run is all passed apart from three expected failures.** Those are the three open requirements (FR-10, FR-16, FR-22), kept as strict `xfail`s, so closing one makes the run fail until the marker comes off.
> - **Tests are tagged with the requirement they verify** (`@pytest.mark.requirement("FR-05")`), which is how the [Requirements](Product-Documentation/Requirements) page traces to tests.
> - **CI is the GitHub Actions release workflow.** It runs the whole suite on Python 3.10, 3.11 and 3.12, builds the package, smoke-tests the wheel, and publishes to TestPyPI or PyPI. There is no GitLab pipeline; run the tests before you open a merge request.

---

### Contents

1. [Running the tests](#running-the-tests)
2. [The suites](#the-suites)
3. [Markers](#markers)
4. [Requirements and expected failures](#requirements-and-expected-failures)
5. [Writing a test](#writing-a-test)
6. [Other checks](#other-checks)
7. [CI/CD](#cicd)
8. [Before a merge request](#before-a-merge-request)

## Running the tests

From the repository root, with the virtualenv from the [Developer Guide](Project-Documentation/Developer-Guide) active:

```bash
pytest                                  # everything
pytest -m "not slow"                    # skip the multi-second tests
pytest tests/core                       # one suite
pytest tests/core/test_slicer.py -k chop    # one area
pytest -m slow                          # only the slow ones
```

A result at version 0.2.0 on Windows without Node.js:

```
1661 passed, 9 skipped, 3 xfailed in 84.00s
```

What skips, and why:

| Tests | Skip when | To run them |
|---|---|---|
| `tests/js/` | Node.js is not on `PATH` | Install Node 18 or later |
| `tests/webapp/test_webapp_sandbox.py` | Not on Unix (the sandbox needs rlimits and a forkserver) | Run on Linux or macOS, as CI does |
| The CodeQL half of `tests/lintq/test_lintq_conformance.py` | `QSLICER_CODEQL` and `QSLICER_LINTQ` are not set | Install the CodeQL CLI, clone LintQ, set both variables |
| `tests/core/test_viz.py` | matplotlib is not installed | `pip install -e ".[viz]"` |

## The suites

| Suite | Tests | Covers |
|---|---|---|
| `tests/core/` | 318 | Both static parsers and how close they come to executing (`test_static_parser.py`, `test_static_openqasm_parser.py`, `test_static_frontend_coverage.py`), resource limits on hostile input (`test_parser_dos.py`), the dependence graph and each rule (`test_dependence_graph.py`, `test_rules.py`), the slicer, the state tracker and mirrors, `qslicer viz`, the public API and the CLI (`test_package.py`), and the Qiskit pin (`test_qiskit_version.py`) |
| `tests/webapp/` | 930 | Every route and API error, the analysis and slice responses, source locations, the examples, gate cards, lint findings on nodes, the rule docs, the console tab, the sandbox, and the requirement gaps |
| `tests/benchmark/` | 170 | The linter registry, every quick and dependence check, the benchmark datasets and grading |
| `tests/lintq/` | 254 | The LintQ port against LintQ's recorded warnings on 239 programs, line for line |
| `tests/js/` | 1 | Runs `node --test` over the JavaScript unit tests (`highlight`, `editkeys`, `mathfmt`, `lintrules`, swatches, graph insights) |

`tests/conftest.py` holds shared fixtures and markers; `tests/webapp/conftest.py` gives a Flask test client and the analysed examples; `tests/webapp/webapp_helpers.py` has helpers for posting to the API.

## Markers

Defined in `pytest.ini`:

| Marker | Meaning |
|---|---|
| `slow` | Multi-second work: every example through the parsers, LintQ through CodeQL. Leave out with `-m "not slow"`. |
| `requirement(id)` | The requirement in [Requirements](Product-Documentation/Requirements) this test verifies |

## Requirements and expected failures

- 34 requirements have at least one tagged test. To see which tests verify one: `pytest --collect-only -q -m requirement` lists them all, and a search for `requirement("FR-15")` finds one.
- `tests/webapp/test_webapp_requirement_gaps.py` states the three requirements that are not met as tests of the behaviour they ask for, each marked `@pytest.mark.xfail(strict=True)`:

| Test | Requirement |
|---|---|
| `test_entanglement_and_phase_rules_can_be_enabled_per_analysis` | FR-10 |
| `test_uncomputed_entangling_gate_is_excluded` | FR-16 |
| `test_slicer_offers_json_export` | FR-22 |

When one of these is implemented, its test passes, the strict `xfail` turns that into a failure, and that is the cue to remove the marker and update the Status table on [Requirements](Product-Documentation/Requirements).

## Writing a test

- **Put it with what it tests.** Parser and graph behaviour in `tests/core/`, anything a user sees through the API in `tests/webapp/`, lint rules in `tests/benchmark/test_linters.py`.
- **Slices are checked against hand-derived answers.** Write the small program, work out the slice by hand, and assert the exact set, which also checks FR-15 (the criterion is always in, nothing unreachable is).
- **Test through the static parser.** It is what the app uses. The executing `QiskitParser` is only for comparison tests.
- **Tag requirements.** `@pytest.mark.requirement("FR-12")` on a test that verifies one.
- **Mark slow work.** Anything that takes seconds gets `@pytest.mark.slow`.
- **A lint rule needs a doc entry and an example** in `webapp/rule_docs.py`. `tests/webapp/test_webapp_rule_docs.py` fails until the entry exists, and whenever its example stops firing.
- **Gaps are strict `xfail`s, not skips**, so they cannot quietly start passing.

## Other checks

These are not part of `pytest` but are worth running for the changes they cover.

| Check | Command | When |
|---|---|---|
| Lint rules against Bugs4Q | `python benchmarks/run_benchmark.py --rules quick,dependence,lintq` | After changing a lint rule. Record the effect on [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark). |
| Performance on Shor | See [How to measure](Product-Documentation/Performance-Optimizations#how-to-measure) | After changing the graph view, the slicer or the response |
| The web app by hand | `python webapp/app.py`, load a few examples, slice, lint, export PNG | After any front-end change |
| The wheel on its own | Build, install into a fresh venv, run `qslicer --version` and `qslicer rules` | Before a release |
| `qslicer lint` as a gate | `qslicer lint my_circuit.py` exits 1 on a warning or worse (`--fail-on`) | For people who use QSlicer in their own CI |

## CI/CD

The only pipeline is `.github/workflows/release.yml`, on the GitHub mirror. It runs when someone starts it from the Actions tab, or when a tag starting with `v` is pushed.

```mermaid
flowchart LR
    T["Trigger<br/>Run workflow (manual)<br/>or push tag v*"] --> TEST["test<br/>pytest on 3.10, 3.11, 3.12"]
    T --> BUILD["build<br/>python -m build<br/>twine check<br/>tag matches __version__<br/>install wheel, run qslicer"]
    TEST --> PUB{"Which trigger?"}
    BUILD --> PUB
    PUB -- manual --> TPYPI["publish-testpypi"]
    PUB -- tag --> PYPI["publish-pypi"]
```

| Job | Does |
|---|---|
| `test` | Installs `requirements.txt` and the package, runs `pytest` on Python 3.10, 3.11 and 3.12 (Ubuntu, so the sandbox tests run) |
| `build` | Builds the sdist and wheel, `twine check --strict`, checks a tag matches `qslicer.__version__`, installs the wheel in a clean venv and runs the command |
| `publish-testpypi` | Manual runs only. Publishes to TestPyPI through trusted publishing. |
| `publish-pypi` | Tag pushes only. Publishes to PyPI. |

Nothing publishes unless both `test` and `build` pass. No API token is stored: PyPI trusts the workflow by its repository, file name and environment. The one-time setup and the release steps are on [Deployment and Release](Project-Documentation/Deployment-and-Release#releasing-the-package).

There is **no CI on GitLab** and **no automatic deployment** to the web hosts. Updating a host is a `git pull` and a service restart, done by hand. Adding a GitLab pipeline that runs `pytest` on every merge request would be a cheap improvement; the `test` job above is the recipe.

## Before a merge request

1. `pytest` passes, apart from the three expected failures.
2. New behaviour has tests, tagged with its requirement where there is one.
3. A new lint rule has its `rule_docs.py` entry and its benchmark effect recorded.
4. The READMEs and this wiki say what changed.
5. The merge request template's checklist is filled in, and two people review it.
