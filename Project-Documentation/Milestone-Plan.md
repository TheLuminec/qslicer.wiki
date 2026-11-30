> [!note] Purpose:
>
> A **milestone plan** is a high-level project management tool that outlines key events or achievements (called milestones) that mark significant progress points within a project. It does **NOT** go into day-to-day tasks, but instead focuses on major deliverables or decisions that must be reached to keep the project on track.

### Key features of a milestone plan:

- **Milestones**: Clearly defined goals or events (e.g., "Design completed", "Prototype tested", "Client approval received").
- **Timeline**: Dates or timeframes by which each milestone is expected to be reached.
- **Dependencies**: Highlights which milestones depend on the completion of others.
- **Responsibility**: Sometimes includes who is responsible for achieving each milestone.

**Purpose**:

- To track progress at a strategic level.
- To communicate important project goals to stakeholders.
- To provide checkpoints for assessing whether the project is on schedule.

Tools: Many diagraming and slideshow apps provide templates or SmartArt to prepare the Chevron and Gantt diagrams.

---

## QSlicer milestones

The plan below is what actually happened over the two semesters, reconstructed from the code and wiki history at the close of the project. The sprint-level work is in the GitLab milestones and issues. Dates are when the work landed on `main`.

> [!note] Summary:
>
> - **Spring 2026 built the model:** a parser into a flat IR, the first dependence graph, dependence rules as plug-in classes, and the approximate entanglement analysis.
> - **Fall 2026 built the product:** the web app and its deployment, the static front ends, the linters and the Bugs4Q evaluation, the package on PyPI, and the dependence graph rework.
> - **Every charter success criterion was met.** The open items are listed on the [Handoff](Project-Documentation/Handoff#open-work) page.

```mermaid
gantt
    title QSlicer, 2026
    dateFormat YYYY-MM-DD
    axisFormat %b
    section Spring
    Charter and working agreement      :done, 2026-01-30, 2026-03-02
    Parser and IR                      :done, 2026-03-02, 2026-03-17
    First dependence graph             :done, 2026-03-17, 2026-04-10
    Approximate entanglement           :done, 2026-04-10, 2026-05-01
    section Fall
    Web app and campus host            :done, 2026-09-03, 2026-10-01
    Static Qiskit parser, source lines :done, 2026-10-01, 2026-10-15
    Linters, LintQ, Bugs4Q             :done, 2026-10-15, 2026-11-03
    Slicing modes and insights         :done, 2026-11-03, 2026-11-11
    Package release                    :done, 2026-11-10, 2026-11-19
    Close and hand off                 :done, 2026-11-19, 2026-11-30
```

| Milestone | Description | Reached | Depends on |
|---|---|---|---|
| **M1: Charter and working agreement** | Vision, mission, success criteria, roles, definition of done, IEEE 29148 and 1012 as standards | 2026-03-02 | |
| **M2: Parser and IR** | A Qiskit program becomes a list of instruction nodes (sprint 2, `sprint-2-parser-ir`) | 2026-03-06 | M1 |
| **M3: OpenQASM 3 input** | OpenQASM 3 read through `qiskit.qasm3` into the same IR | 2026-03-17 | M2 |
| **M4: First dependence graph** | A networkx graph of the IR with typed edges, and a first visualizer | 2026-03-18 | M2 |
| **M5: Dependence rules as classes** | Each kind of dependence its own rule object, so adding one needs no slicer change (issue 12) | 2026-04-10 | M4 |
| **M6: Approximate entanglement** | Entanglement groups, uncomputation, and a viewer for them (`approx`) | 2026-05-01 | M5 |
| **M7: Web app** | Flask app over the package: source and graph side by side, click to slice | 2026-09-24 | M5 |
| **M8: Campus deployment** | nginx, gunicorn and a hardened systemd unit on the capstone host | 2026-10-01 | M7 |
| **M9: Static Qiskit front end and source locations** | Read Python without running it; every node linked to its line | 2026-10-05 | M2 |
| **M10: Web app on `main`** | The `webapp` branch merged, team page, README | 2026-10-15 | M7, M9 |
| **M11: Linters and evaluation** | Quick checks, a LintQ port that matches the original, Bugs4Q benchmark, Qiskit frozen at 2.6.0 | 2026-10-21 to 2026-11-03 | M9 |
| **M12: Nothing executed** | Static OpenQASM 2/3 front end; the route that ran submitted code removed | 2026-10-26 | M9 |
| **M13: Slicing modes and insights** | Chop, slicing from a qubit, several criteria, control dependence on `if`/`switch`, state insights, mirrored pairs | 2026-11-09 | M5 |
| **M14: Package refactor** | `qslicer` as an installable package with a CLI and `qslicer viz`; performance work on large circuits | 2026-11-11 | M11, M13 |
| **M15: First release** | `qslicer` 0.1.0 on PyPI through GitHub Actions | 2026-11-12 | M14 |
| **M16: Public hardening** | Sandboxed analyses, real-IP rate limiting, light and grey themes, paper updates | 2026-11-17 | M12 |
| **M17: Dependence graph rework** | `DependenceGraph` replaces the old module and class names; 0.1.1 and 0.2.0 released | 2026-11-19 | M15 |
| **M18: Project close** | Wiki brought up to date for a new team: [Handoff](Project-Documentation/Handoff), developer, testing, API and deployment pages | 2026-11-30 | all |

### Against the charter's success criteria

| Criterion | Result |
|---|---|
| A working slicer on at least 5 OpenQASM or Qiskit benchmark programs | Met. All 62 Bugs4Q programs, and the 26 bundled examples. |
| A dependence graph with typed dependency edges | Met. Six kinds, four on by default. |
| Demonstrated slice size reduction | Met. Measured on Bugs4Q; see [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark). |
| Clear documentation of quantum dependency assumptions | Met. [Quantum Dependencies](Research/Quantum-Dependencies) and its subpages. |
| Visual explanation of the dependency graph | Met. The web app, `qslicer viz`, and the Quantum Info page. |
| Demonstrated impact of entanglement on slice size | Partly met. The entanglement rule exists but ships disabled, and the evaluation compared the default rules with qubit data alone. See [Requirements](Product-Documentation/Requirements#status-november-2026). |
| Full documentation in the wiki, architecture diagrams, a dependency model specification | Met. [Product Designs](Product-Documentation/Product-Designs), [Dependence Graph](Research/Dependence-Graph), and the Project Documentation pages. |
| The slicer available as a web app | Met. Two hosts; see [Deployment and Release](Project-Documentation/Deployment-and-Release). |
