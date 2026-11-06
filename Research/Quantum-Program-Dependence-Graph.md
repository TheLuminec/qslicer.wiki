The **Quantum Dependence Graph (QDG)** is a formal representation of all dependencies - classical and quantum - within a quantum program. It is an **arc-classified directed graph** where:
- **Nodes** represent individual program statements.
- **Edges** represent dependencies, labelled by type (control, data, entanglement, or measurement).

The QDG extends the classical Program Dependence Graph (PDG) with the [quantum-specific dependency types](Research/Quantum-Dependencies) above, enabling rigorous reasoning about relationships a classical PDG would miss. It underpins several software engineering tasks:
- **Program slicing** - isolating parts of a program relevant to a specific computation.
- **Debugging** - tracing unexpected results back to their source.
- **Testing** - verifying that operations produce intended quantum states.
- **Optimization** - identifying operations that can be safely reordered or removed.

![quantum-dependence-graph](uploads/ddc3ea7f63d80afa7a7ea1f331b9f959/quantum-dependence-graph.png){width="50%"}

The source paper (https://ieeexplore.ieee.org/document/11029533) calls this graph the Quantum Program Dependence Graph (QPDG). This project calls it the QDG, as in `qslicer/qdg.py`.
