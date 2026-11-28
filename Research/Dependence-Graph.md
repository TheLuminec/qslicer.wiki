The **dependence graph** is a formal representation of all dependencies - classical and quantum - within a quantum program. It is an **arc-classified directed graph** where:
- **Nodes** represent individual program statements.
- **Edges** represent dependencies, labelled by type (control, data, entanglement, or measurement).

It extends the classical Program Dependence Graph (PDG) with the [quantum-specific dependency types](Research/Quantum-Dependencies) above, enabling rigorous reasoning about relationships a classical PDG would miss. It underpins several software engineering tasks:
- **Program slicing** - isolating parts of a program relevant to a specific computation.
- **Debugging** - tracing unexpected results back to their source.
- **Testing** - verifying that operations produce intended quantum states.
- **Optimization** - identifying operations that can be safely reordered or removed.

![dependence-graph](uploads/ddc3ea7f63d80afa7a7ea1f331b9f959/dependence-graph.png){width="50%"}

The source paper (https://ieeexplore.ieee.org/document/11029533) calls its graph the QPDG. This project's graph is simply the dependence graph, built in `qslicer/dependence_graph.py`.

---

## What QSlicer builds

The graph is a networkx `MultiDiGraph` with **one node per instruction** of the rebuilt program, in circuit order. Loops with a known count are unrolled and calls are inlined, so one source line can make many nodes. Each edge `(a, j, kind)` with `a < j` means instruction `j` may depend on instruction `a` through that kind of dependence. Each kind comes from one rule class in `qslicer/dependencies/rules.py`.

| Kind | Rule | Edge from `a` to `j` when | Default |
|---|---|---|---|
| Qubit data (`DATA_QUBIT`) | `DataQubitRule` | `a` may be the last instruction on a qubit before `j` acts on it, controls included | on |
| Measurement (`MEASUREMENT`) | `MeasurementRule` | `a` may be the last measurement into a bit that `j`'s condition reads | on |
| Classical data (`DATA_CLASSICAL`) | `DataClassicalRule` | `a` may be the last write of a bit that `j`'s condition reads (a measurement or a `store`) | on |
| Classical control (`CONTROL_CLASSICAL`) | `ControlClassicalRule` | `a` is the predicate of the innermost `if_test` or `switch` branch that `j` sits in | on |
| Entanglement (`ENTANGLEMENT`) | `EntanglementRule` | `a` is the last entangling gate on a qubit `j` uses, until a measurement | off |
| Phase (`PHASE`) | `PhaseRule` | `a` is the last phase gate on a qubit `j` uses | off |

The four rules that are on make up the `baseline` profile, the only one that exists today. "May be the last" is worked out with **reaching definitions** per wire (`ReachingDefs`), so control flow is handled the way it is in a classical PDG:

- **Branches.** An `if_test` or `switch` becomes a **predicate node** on no qubit that reads the condition bits, followed by the instructions of its branches, each marked with the predicates it sits under (`metadata["guards"]`). After the block, a wire's reaching definitions are the union of the branches. What came before the block also reaches past it, unless the branches cover every case (an `else`, or a `switch` with a default) and each one wrote the wire.
- **Controls count as used and written.** A controlled gate can change its controls through entanglement or phase kickback, as in Grover's oracle, so the qubit data rule treats every qubit of a gate the same.
- **Barriers and delays carry no dependence.** They stay in the program and on screen, but the rules skip them, so a barrier does not tie its wires together.
- **A reset cuts its wire.** An unconditional `reset` or `initialize` gets no incoming qubit edge, since nothing before it can affect the qubit after it. A reset inside a branch only may run, so it does not cut.
- **Run-time loops stay one node.** `while_loop`, and a `for_loop` that a measured value can end early, are single nodes without loop-carried dependences. This is the one place the graph can miss a dependence.

### Where it differs from the paper

- **Entanglement and phase are off by default.** The entanglement rule exists but stays disabled until it can leave out gates that are uncomputed before the criterion (FR-16). Until then, qubit data dependence already keeps every gate that touched the qubits, which is imprecise but safe.
- **No-cloning and temporal dependence are left out.** See [Quantum Dependencies](Research/Quantum-Dependencies#potential-dependencies-currently-out-of-scope).
- **Entanglement is shown, not sliced on.** What the tool can prove about entanglement is shown as "may be correlated" hints beside a slice, on [State Insights](Research/Quantum-Slicing/State-Insights).

On the Shor example that ships with the tool, the graph has 12,821 instructions and 22,444 edges, built in about 2 s including the parse.
