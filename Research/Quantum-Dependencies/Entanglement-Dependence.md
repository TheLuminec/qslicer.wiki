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
