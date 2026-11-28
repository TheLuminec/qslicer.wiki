This page covers what QSlicer shows beside a slice to help with debugging: what it can prove about each qubit, which measurements may be correlated, and which gates mirror each other. It also records where the build differs from our original debugging-centric slicing proposal.

> [!note] Summary:
>
> - **One forward pass, no simulation.** `qslicer/insights/state.py` follows each qubit's state while it is a known Pauli eigenstate (|0⟩, |1⟩, |+⟩, |−⟩, |+i⟩, |−i⟩), and keeps "may be correlated" groups of qubits and measurements.
> - **What it reports:** phase kickback, gates that provably do nothing, measurements whose outcome is fixed before running, and the measurements (and unmeasured qubits) a measurement may be correlated with.
> - **Mirror links** connect a gate to a later inverse of it on the same qubits (`h`/`h`, `s`/`sdg`, `rz(a)`/`rz(-a)`). They are a visual aid only and prove nothing.
> - **None of this changes a slice.** These are display-only hints, shared by the web page and `qslicer viz` through `qslicer/insights/summary.py`.

---

## The state tracker

Each qubit has two things as the pass walks the program:

- **Its state**, while that is a known single-qubit Pauli eigenstate (`+Z` is |0⟩, `-Z` is |1⟩, `+X` is |+⟩, and so on). Single-qubit Clifford gates map one to another. Anything the pass does not follow, or anything that may entangle the qubit, makes the state unknown.
- **Its group**: the qubits and recorded measurements whose outcomes may be correlated with it. Groups only ever say "may". They over-approximate and are never a proof of entanglement.

How a multi-qubit gate is handled decides who joins a group:

| Gate situation | What happens |
|---|---|
| A control known to be \|0⟩ | The gate does nothing |
| All controls known to be \|1⟩ | It is the bare gate on the target (so `ch` can put the target in superposition). No grouping |
| `cx`/`ccx`/`mcx` with the target known to be \|+⟩ or \|−⟩ | The target is left alone and out of the group (\|−⟩ is kickback) |
| A diagonal gate (`cz`, `cp`, `ccz`, ...) | Operands known to be \|0⟩ or \|1⟩ are ignored |
| `swap` | The two wires exchange state and group |
| Anything else | All its qubits are grouped |

## What it reports

| Report | Meaning | Shown as |
|---|---|---|
| **Kickback** | A controlled gate whose target is an eigenstate of the gate it applies, so the phase lands on the controls. Because the target stays \|−⟩, every oracle call in a Grover loop is labelled, not just the first | A label on the node |
| **No effect** | A controlled gate that provably does nothing: a control known to be \|0⟩, or a target the gate leaves as it is | A label on the node |
| **Predetermined** | A measurement whose outcome is known before running ("always 0" / "always 1") | A mark on the node, not a lint warning |
| **Correlation** | For a measurement: the other measurements it may be correlated with, and the unmeasured qubits it may still be entangled with (the leftover-ancilla case) | Listed when the measurement is sliced |
| **Phase only** | A diagonal gate. On a multi-qubit diagonal gate the label reads "phase only, can still entangle" | The gate's card |

**Predetermined is a mark, not a warning,** because a warning would fire on every output of Bernstein-Vazirani and Deutsch-Jozsa, whose outcomes are deterministic by design (the tracker proves BV's secret string). QD03 (measured before any gate, always 0) stays as the lint warning. QD05 and QD10 are the lint rules built on the same kind of reasoning; see [Linting](Research/Linting).

**Correlation is between measurement outcomes, not qubits.** The pass keeps groups whose members are live qubits and recorded measurements:

- a gate that can correlate (see the table above) merges its qubits' groups;
- a measurement of a qubit not known to be \|0⟩ or \|1⟩ joins the group and stays in it, even if the qubit is reset afterwards;
- a reset removes the qubit from the group but not its earlier measurements;
- a gate under a classical condition joins the group of the measurement that wrote the condition (teleportation-style feed-forward).

## Mirror links

`qslicer/insights/mirrors.py` finds the compute/uncompute shape `U ... V ... U†` so the page can draw an arc between the two ends.

- Matching is bracket matching per wire: a gate links to the nearest earlier unmatched gate on exactly its qubits that is its inverse, so arcs never cross on a wire.
- A link never crosses a measurement, a reset or a conditional block.
- The link says "mirrors", never "cancels". Whatever sits between the two ends is not examined, so it proves nothing. QD08 is the lint rule for the case that does cancel (the two gates are adjacent).
- Arcs are drawn on hover or selection only, so large circuits stay responsive. `m` in `qslicer viz` shows every arc in view.

## Changes from the original proposal

The original debugging-centric slicing proposal was built as written except for these points.

**Corrections** (the original rule was physically wrong):

1. **Which gates correlate qubits.** The proposal left a qubit in a basis state out of a group during a multi-qubit gate. That leaves qubit 1 out of a Bell pair (`h(0); cx(0,1)`: qubit 1 is \|0⟩ at the `cx`). The per-gate table above replaces it.
2. **Resetting a partner.** Resetting one half of a Bell pair does not put the other half back in a basis state. It is left mixed. The reset qubit leaves the group and becomes \|0⟩, and the other stays unknown.
3. **Uncomputed does not mean basis state.** That is only true with nothing entangling in between (`h x cz x h` does not return to a basis state). The tracker follows the actual state gate by gate instead, and mirror links prove nothing. This is also why the original [entanglement object](Research/Dependence-Graph/Approximate-Representation) was not built as written.

**Clarifications** (the original was underspecified):

- **Barriers** stay in the program and on screen but carry no dependence, and neither does `delay`.
- **Resets.** An unconditional `reset` (and `initialize`) cuts its wire. A reset inside an `if_test` body does not, since it only may run. Side effect: QD01 now reports gates that only feed a reset.
- **`if_test` bodies** are their own nodes under a predicate node, with control dependence. `switch` later got the same treatment. `while_loop` and `for_loop` stay single nodes.
- **Slicing on a qubit** means slicing from its last measurement, and **an empty chop** gets a message instead of an empty graph.
- **The phase-gate set** comes from one place, `qslicer.gates.PHASE`. The old set in the dependency rules wrongly listed `rx`, `ry`, `u2`, `u3` and `u`.

The work was done in that order: barriers, resets, chop and per-qubit slices first, then `if_test` bodies, then the state tracker, then the visuals for both the web page and `qslicer viz`.

Tests: `tests/core/test_state.py`, `tests/core/test_mirrors.py`, `tests/js/graph_insights.test.js`.

Related pages: [Quantum Slicing](Research/Quantum-Slicing), [Entanglement](Research/Entanglement), [Uncomputation](Research/Uncomputation), [Dependence Graph](Research/Dependence-Graph).
