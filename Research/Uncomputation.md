Quantum gates are reversible by nature, meaning for every operation, there exists an equal and opposite operation. The process of reversing quantum gates is known as *uncomputation*. We can use uncomputation to disentangle qubits from an [entangled](Research/Entanglement) state.

The majority of standard gates are their own inverse, meaning the gate will cancel itself out if used twice. If an entanglement operation is uncomputed prior measurement, it has no net effect on the measurement qubit.

Note: A multi-qubit gate different from the one which initially entangled the qubits is capable of disentangling qubits under the right conditions.

## Unitary Operations

Disentanglement can be disrupted by post-entanglement unitary operations not being uncomputed. These operations may be single or multi-qubit.

```python
qc.h(0)       # Put qubit 0 in superposition
qc.cx(0, 1)   # Entangle qubit 1 with qubit 0
qc.ry(0, π/4) # Basis of qubit 0 shifts
qc.cx(0, 1)   # Qubit 1 is not uncomputed
```

In the example above, the uncomputation fails, leaving qubits 0 and 1 entangled. This is due to the behavior of the cx gate depending on the state of qubit 0. Its rotation about the y-axis alters its behavior when the second cx is applied. To properly uncompute, "qc.ry(0, -π/4)" should be added prior to the second cx.

## Measurement

Measuring a qubit removes it from the entangled system. Depending on the joint quantum state prior to measurement, the act of measurement may also collapse the entanglement of other qubits in the system.

```python
qc.h(0)       # Put qubit 0 in superposition
qc.cx(0, 1)   # Entangle qubit 1 with qubit 0
qc.cx(0, 2)   # Entangle qubit 2 with qubit 0
# Now qubits 0, 1, and 2 are all entangled
qc.h(2)       # This affects the overall entangled state
qc.measure(2) # Qubits 0 and 1 are still entangled
# The measurement of qubit 0 would determine the state of the other qubits
```

In the above case, the subtle h gate applied to qubit 2 affects the entangled system in such a way that the measurement of qubit 2 cannot determine the states of qubits 0 or 1, despite entanglement. This allows us to keep working with the entangled qubits.
