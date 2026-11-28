**Entanglement dependence** can be described as the measurement outcome of a qubit being dependent on [entanglement](Research/Entanglement) which has not been [uncomputed](Research/Uncomputation).

## Example - measuring after creating a Bell state

```python
qc.h(0)       # Put qubit 0 in superposition
qc.cx(0, 1)   # Entangle qubit 1 with the control qubit
qc.h(1)
# qc.cx(0, 1) Uncomputing would reverse entanglement dependence
qc.measure(0)
# Qubits 0 and 1 are still entangled
# The result of 0 is dependent on the state of 1
```

Upon measurement, the qubits are still entangled, sharing a joint state. The simple act of uncomputing the entanglement would affect the measurement results of qubit 0.

## Why it matters

If an entangled state is uncomputed before measurement, the initial operation and its reversal should be excluded from a given slice. If the entangled state is not uncomputed before measurement, then we need to include the entanglement operation itself and any operations which previously affected the entangled qubit(s) in our slice.

## Implementation status

- **The rule exists but is off.** `EntanglementRule` in `qslicer/dependencies/rules.py` links an entangling gate to every later operation on its qubits until a measurement. It is not in the `baseline` profile, so it does not run by default.
- **Uncomputed gates still stay in the slice.** Qubit data dependence already keeps every gate that touched the qubits, so nothing is lost, but an entangling gate that is undone before the measurement is not left out yet (FR-16). This is imprecise but safe, and it is the first item of future work.
- **What we can prove is shown as hints instead.** The state tracker keeps "may be correlated" groups of qubits and measurements, and a slice from a measurement lists the other measurements it may be correlated with and any unmeasured qubits it may still be entangled with. See [State Insights](Research/Quantum-Slicing/State-Insights).
- **Detecting an uncomputation is harder than the stack in [Approximate Representation](Research/Dependence-Graph/Approximate-Representation) assumes.** Undoing every operation only returns a qubit to a basis state when nothing entangling happened in between (`h x cz x h` does not). The dependence checks flag only the simplest case, a self-inverse gate applied twice in a row (QD08), and mirror links show longer compute/uncompute pairs without claiming they cancel.
