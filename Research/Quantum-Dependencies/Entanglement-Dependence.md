Entanglement is a quantum mechanical phenomenon where two or more qubits become linked such that the state of one cannot be described independently of the other(s). Measuring one qubit instantly determines what measuring the other will yield, even across physical separation.

**Entanglement dependence** captures the relationship between statements that operate on entangled qubits. If statement `u` entangles two qubits, then statement `v` that later operates on either qubit is entanglement-dependent on `u`. 

To create entanglement, the control qubit must be in superposition. The state of the target qubit(s) is inconsequential.

## Example - creating a Bell state:

```python
qc.h(0)       # Put target qubit in superposition
qc.cx(0, 1)   # Entangle qubit 0 and qubit 1
qc.measure_all()
```

Measurements will always yield `00` or `11`, never `01` or `10`. `measure_all()` is entanglement-dependent on both prior statements, which jointly created the shared state being measured.

## Why it matters
Removing a statement that created an entangled state changes downstream measurement behavior entirely - even with no classical data flow connecting them.

---

## Implementation for Quantum Slicing
### Entanglement operations
All gates that include > 1 qubit will entangle the qubits operated on for the purpose of our slicer. This will create an over-approximation that can be addressed later in development.

### Entanglement-affected Operations
All operations performed on entangled qubits are affected by all other qubits in the entangled system for the purpose of our slicer. This will create an over-approximation that can be addressed later in development.

### Disentanglement Operations
All operations which leak quantum information (measurement, resetting, or certain unitary operations) will disentangle all qubits in an entangled system. Identifying disentangling unitary operations will require modeling and tracking the state of the full quantum system, which should be addressed later in development.

### Entanglement tracking
We can keep track of entanglements with a union-find data structure. Each qubit begins in its own set, and when qubits become entangled, their sets merge into one. To handle disentanglement, the sets containing individual qubits must be reconstructed and the entangled set must be removed.