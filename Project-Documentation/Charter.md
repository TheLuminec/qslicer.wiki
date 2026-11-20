> [!note] Purpose:
>
> "It outlines a project’s scope, objectives, and deliverables, ensuring that everyone is working toward a common purpose." \[[link](https://www.smartsheet.com/content/agile-project-charter)\]
>
> [What to Include.](https://www.smartsheet.com/content/agile-project-charter#:~:text=projects%20%E2%80%94%20win%2Dwin.%22-,What%20to%20Include%20in%20an%20Agile%20Project%20Charter,-An%20Agile%20project) - Please note, the Responsibilities, Stakeholders and stakeholder management (i.e. communication management) content should to be included in the Working Agreement.

## VISION:

A future where quantum software engineers can reason about relevance, causality, and debugging with the same clarity and rigor available in classical software engineering.

## MISSION:

To provide a foundation for understanding relevance in deterministic systems, by defining quantum-specific dependency rules, implementing a graph-based dependency model, and building a slicing engine.

## SUCCESS CRITERIA:

#### Quantitative

* A working slicer capable of processing at least 5 OpenQASM or Qiskit benchmark programs.
* Successful extraction of dependence graph with typed dependency edges.
* Demonstrated slice size reduction.

#### Qualitative

* Clear documentation of quantum dependency assumptions.
* Visual explanation of dependency graph.
* Demonstrated impact of entanglement on slice size.

#### Sustainability

* Full documentation in the GitLab wiki.
* Architecture diagrams.
* Dependency model specification.
* Quantum slicer available for use as a web app

## CONSTRAINTS, RISKS, ISSUES:

* One semester timeline.
* Static analysis only.
* Conservative dependency approximations allowed.
* Familiarization of quantum computing.
* Varied coding language experience.

## Technical Standards:

To ensure professional rigor and structured delivery, the project will align with:

[P29148/CD, Feb 2026 - ISO/IEC/IEEE International Draft--Systems and software engineering -- Life cycle processes -- Requirements engineering | IEEE Standard | IEEE Xplore](https://ieeexplore.ieee.org/document/11417483)

* **IEEE 29148 – Requirements Engineering**
  * Used to formalize slicing specification and success criteria.
  * (Application Phase: Design & Development)

https://ieeexplore.ieee.org/document/11134780 

* **IEEE 1012 – Verification and Validation**
  * Used to structure evaluation plans and define validation procedures. (Application Phase: Testing)
  * These standards directly support the success criteria of correctness, reproducibility, and professional documentation