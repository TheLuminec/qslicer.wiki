
> [!note] Purpose:
>
> Optional but recommended. Remove all unnecessary or unused wiki pages.  Identify risk, assess them for probability and impact.  Any items of high impact and high probability should have a mitigation strategy in place.  

# Complete the steps for risk management:

1. Risk Identification
2. Risk Analysis
3. Risk Mitigation
4. Risk Monitoring

![image](uploads/e354b6ca57f9e31de4386ad02a42165b/image.png)

---

## QSlicer risk register at handoff

These are the risks a team taking over QSlicer inherits, scored at the close of the project (November 2026). Probability and impact are Low, Medium or High. The ones that are High on both have a mitigation that should be on the board as an issue in the first sprint.

> [!note] Summary:
>
> - **Access and hosting depend on one person.** The hosts and the PyPI project are held by individual team members. Caleb Turner (turne249@miamioh.edu) is keeping the project alive and is available for information and access, which keeps those risks low. The campus host is still updated by hand.
> - **The code is well guarded.** About 1,670 tests, strict `xfail`s for the open requirements, a Qiskit version check, and parse limits on hostile input.
> - **The main technical risk is the Qiskit pin.** Qiskit moves fast, and the static parser models its API.

### 1. Identification and 2. Analysis

| ID | Risk | Probability | Impact | Notes |
|---|---|---|---|---|
| R1 | The new team cannot get access to the GitHub mirror, PyPI or the hosts | Low | High | Each is held by a member of the 2026 team. Without them, no release and no deploy. Caleb Turner (turne249@miamioh.edu) is keeping the project alive and is available for information and access. |
| R2 | The public host (`qslicer.calebturner.dev`) goes away | Low | Medium | It runs on a personal domain. Links in the paper, the video and this wiki point at it. Caleb Turner (turne249@miamioh.edu) is keeping it running and is available for information and access. |
| R3 | The campus host is not kept up to date | Medium | Medium | Updates are a manual `git pull` and restart, and the host has no stored GitLab credentials. |
| R4 | Qiskit 3 breaks the static parser and the lint rules | High | Medium | Qiskit is pinned at 2.6.0, so nothing breaks today, but users will move. The parser models Qiskit's API; QS011 and the LintQ port are tied to 2.6. |
| R5 | GitLab `main` and the GitHub mirror drift apart | Medium | Medium | Releases run on GitHub, issues and reviews on GitLab. A release from a stale mirror ships old code. |
| R6 | A hostile submission takes the web app down | Low | High | Nothing is executed, parses are bounded, analyses run in a sandboxed child process, and the unit caps memory and tasks. |
| R7 | Scaling the web app by adding workers breaks slicing | Medium | Medium | The graph cache is per process. Looks like a quick fix, silently is not. |
| R8 | A slice leaves out something it should include | Low | High | Would make the tool wrong rather than imprecise. Slicing is plain reachability, with hand-derived tests for every rule. |
| R9 | Quantum background slows a new team down | High | Medium | It slowed the 2026 team too (a charter constraint). |
| R10 | Documentation drifts from the code | Medium | Medium | Facts live in the repository READMEs and this wiki. |

No risk is High on both. R1 would be if no one from the 2026 team stayed with the project, so it is rescored if that changes.

### 3. Mitigation

| ID | Mitigation | Owner |
|---|---|---|
| R1 | Ask Caleb Turner (turne249@miamioh.edu) to add the new team as Maintainers on GitLab, collaborators on the GitHub mirror, maintainers of `qslicer` on PyPI and TestPyPI, and users on the campus host. If that cannot happen, fork, add a trusted publisher for the fork, and ask for the PyPI project to be transferred. | Caleb Turner, then incoming team lead |
| R2 | Caleb Turner keeps the public host running. If it goes away, treat the campus host as the reference deployment and update links to point at it, or stand up a host the new team controls from [Deployment and Release](Project-Documentation/Deployment-and-Release). | Caleb Turner, then incoming team |
| R3 | Give the host a read-only deploy token, and add a short checklist to each release: pull, restart, check `/api/examples`. | Incoming team |
| R4 | Keep the pin. Move only as a deliberate change: bump the three pins together, run the full suite (`test_qiskit_version.py` fails on drift), and update the README. | Developer who takes it on |
| R5 | Push `main` to both remotes after each merge, and check `git rev-list --left-right --count origin/main...github/main` is `0 0` before releasing. Or set up GitLab push mirroring. | Release owner |
| R6 | Keep the sandbox on for any public host, keep `IPAddressDeny` and `MemoryMax`, and keep `tests/core/test_parser_dos.py` passing. | Release owner |
| R7 | Documented in the service file, `deploy/README.md` and [Deployment and Release](Project-Documentation/Deployment-and-Release). Move the cache out of process before adding workers. | Developer who takes it on |
| R8 | Every new rule gets hand-derived slice tests. A slice may be too big, never too small (FR-15). | Every developer, checked by the QA lead |
| R9 | Read [Entanglement](Research/Entanglement), [Uncomputation](Research/Uncomputation) and [Quantum Dependencies](Research/Quantum-Dependencies) first, and use the web app's Quantum Info page and examples. | Incoming team |
| R10 | Documentation is part of the definition of done in the [Working Agreement](Project-Documentation/Working-Agreement). When the wiki and the code disagree, the code wins; fix the wiki. | QA lead |

### 4. Monitoring

- Review this table at each sprint planning, and rescore any risk whose situation changed.
- R1 and R2 stay Low while Caleb Turner keeps the project running. Rescore them if that changes. R1 is closed once the new team can release and deploy on its own.
- R4 is watched by `tests/core/test_qiskit_version.py`, R6 by `tests/core/test_parser_dos.py` and the sandbox tests, and R8 by the slicer and rule tests.
- A new risk found during a sprint gets an issue on the board and a row here.
