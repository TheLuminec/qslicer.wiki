**Entanglement** is a quantum phenomenon where two or more qubits share a joint state, meaning they cannot be described independently of each other. Measurement of an entangled qubit gives information about other qubits in the entangled system, possibly even determining their state. This is not something that can be said of independent qubits.

## Entanglement Operations

Many multi-qubit gates have the capacity to cause entanglement. In practice, whether the operation actually entangles qubits or not depends on the state of the qubits prior to the operation. In the case of the cx gate, the control qubit must be in superposition.

```python
qc.cx(0, 1)
```

As seen above, qubits 0 and 1 are not entangled. This is because the cx gate requires the control qubit (0) to be in superposition to entangle qubit 1. Adding "qc.h(0)" before the cx gate would cause entanglement.

Some common examples of entanglement operations include cx, mcx, cz, mcz, cy, and mcy.


## Entanglement-affected Operations

In an entangled quantum system, the state of a qubit cannot be defined independently. Rather, all involved qubits are described by a joint quantum state.

This means that a gate applied to a qubit in an entangled system will not only affect the probability distribution of the individual qubit. Instead, it directly interacts with the probability distribution of the joint-quantum state as a whole.

```python
qc.h(0)       # Put qubit 0 in superposition
qc.cx(0, 1)   # Entangle qubit 1 with qubit 0
qc.h(0)
```

The occurrence of two h gates on the same qubit would typically return the qubit to a determinate state. In the example above however, the simple act of entangling the qubit with another qubit causes the h gate to behave differently. The gate operates on the joint quantum state of the entangled qubits.
