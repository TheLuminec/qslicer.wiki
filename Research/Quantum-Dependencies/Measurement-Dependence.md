Measuring a qubit is not a passive read. It **collapses** the qubit from superposition into a definite classical value (0 or 1) - irreversibly and probabilistically. The same qubit in the same state can yield different results on different runs.

**Measurement dependence** captures the relationship between a measurement and any subsequent operations conditioned on its result. Because outcomes are probabilistic, a quantum program's control flow can branch in ways determined only at runtime.

## Example

```python
qc.h(0)
qc.cx(0, 1)
qc.measure(0, creg[0])
if (creg[0] is 1):
    qc.x(1)       # Only executes if qubit 0 measured as 1
```

The X gate is measurement-dependent on the `measure` statement. Slicing out the measurement breaks the conditional entirely.

## Why it matters
Post-measurement operations must include the measurement in their slice - otherwise control flow is severed.

## Implementation for Quantum Slicing
#TODO