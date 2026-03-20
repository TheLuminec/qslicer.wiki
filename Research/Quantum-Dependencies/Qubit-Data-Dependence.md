A qubit's state is a complex probability amplitude encoding both measurement likelihoods and relative phase. Every gate transforms this full state, so a gate's output is always a function of its input - the complete quantum state produced by all prior gates on that qubit. Entanglement extends this: once two qubits are entangled, they form a joint system, making each gate dependent on the full history of both.

## Example

```python
qc.h(0)       # Put qubit 0 in superposition
qc.z(0)       # Flip phase - depends on the state H produced
qc.h(0)       # Interfere based on the phase Z introduced
qc.measure_all()
```

The second H gate produces a different outcome depending on whether Z was applied. Removing Z changes the final measurement probabilities, even though Z causes no visible change in the computational basis alone - because phase is part of the qubit's data.

## Why it matters
Qubit data dependence must be traced to avoid incorrectly removing gates from a slice. A gate that looks irrelevant in isolation may still be essential to the final result.

## Implementation for Quantum Slicing
#TODO