### Entanglement Dependence

Entanglement is a quantum mechanical phenomenon where two or more qubits become linked such that the state of one cannot be described independently of the other(s). Measuring one qubit instantly determines what measuring the other will yield, even across physical separation.

**Entanglement dependence** captures the relationship between statements that operate on entangled qubits. If statement `u` entangles two qubits, then statement `v` that later operates on either qubit is entanglement-dependent on `u`.

## Example - creating a Bell state:

```python
qc.h(0)       # Put qubit 0 in superposition
qc.cx(0, 1)   # Entangle qubit 0 and qubit 1
qc.measure_all()
```

Measurements will always yield `00` or `11`, never `01` or `10`. `measure_all()` is entanglement-dependent on both prior statements, which jointly created the shared state being measured.

## Why it matters
Removing a statement that created an entangled state changes downstream measurement behavior entirely - even with no classical data flow connecting them.

## Implementation for Quantum Slicing
#TODO