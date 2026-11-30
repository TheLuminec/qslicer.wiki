This wiki holds the research, requirements and design notes for **QSlicer**, our capstone tool for slicing quantum programs.
As this wiki was written for GitLab links and some features are broken in Github Wiki.

> [!note] Summary:
>
> - **What it is.** QSlicer reads a Qiskit (Python) or OpenQASM 2/3 program **without running it**, builds a dependence graph of its instructions, and slices it: backward, forward, on a qubit, from several instructions at once, or as a chop between two instructions. Every node is linked back to the source line that made it.
> - **Linters.** 29 lint rules run by default on Python (18 quick checks, 11 dependence checks; the 11 dependence checks also run on OpenQASM), and a port of LintQ can be turned on. Findings are marked on the graph.
> - **Where it lives.** A web app, a `qslicer` command, and a Python package (`pip install qslicer`, version 0.2.0, pinned to Qiskit 2.6.0).
> - **Where it stands.** We wrote it up as a tool demonstration paper, evaluated on the 62 Bugs4Q bugs. The main open items are leaving uncomputed gates out of slices, an entanglement rule that is on by default, and a benchmark of student-style bugs.

---

### Links

| What | Where |
|---|---|
| Public web app | https://qslicer.calebturner.dev |
| Source (GitHub mirror) | https://github.com/TheLuminec/qslicer |
| Demo video | https://youtu.be/JzMDUUVenLM |
| Package | `pip install qslicer` |

### Where to start

- **Taking over the project:** [Handoff](Project-Documentation/Handoff), then the [Developer Guide](Project-Documentation/Developer-Guide) to get it running.
- **New to the project:** [Charter](Project-Documentation/Charter), then [Product Designs](Product-Documentation/Product-Designs) for how the pieces fit together.
- **New to quantum:** [Entanglement](Research/Entanglement), [Uncomputation](Research/Uncomputation), then [Quantum Dependencies](Research/Quantum-Dependencies).
- **Working on the slicer:** [Dependence Graph](Research/Dependence-Graph), [Quantum Slicing](Research/Quantum-Slicing) and [State Insights](Research/Quantum-Slicing/State-Insights).
- **Working on the front ends:** [Static Parsing](Research/Static-Parsing).
- **Working on lint rules:** [Linting](Research/Linting) and [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark).
- **Working on speed:** [Performance Optimizations](Product-Documentation/Performance-Optimizations).

Setup, testing, the API and deployment are in [Project Documentation](Project-Documentation), and the repository's `README.md`, `webapp/README.md` and `deploy/README.md` say the same next to the code. The Research pages hold the reasoning behind them.

### Course references

- [**Capstone Instructional Design**](https://docs.google.com/spreadsheets/d/183YB8Pbc8Ul39Z4eJ9XBwlSvDCGjMY-R8jl1lXyw6ng/edit?usp=sharing) - recommended work and deliverables during kickoff, early **planning**, **recurring sprints**, and project closing
- [**Agile Practices Lookup**](https://docs.google.com/spreadsheets/d/1WGE3cQlobcOyZG_X56LXS5L02sQf7xnx7w75l54iq7A/edit?usp=sharing) - exercises, disciplines, deliverables, and designs, each tied to the agile principles it pertains to
- [**GitLab Markdown**](https://docs.gitlab.com/ee/user/markdown.html) and [customizing the sidebar](https://docs.gitlab.com/ee/user/project/wiki/#customizing-sidebar) - the sidebar is edited from the gear icon by 'Pages'
