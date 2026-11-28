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
`MeasurementRule` in `qslicer/dependencies/rules.py` adds a `MEASUREMENT` edge from a measurement to every later instruction whose condition reads the bit it wrote, as long as the measurement may still be the last one into that bit. With branches, both sides of an `if_test` can reach past it, so a condition can depend on more than one measurement. It is on by default.

In the example, the `if` becomes a predicate node that reads `creg[0]`, and `qc.x(1)` is a separate node inside it. So the slice from `qc.x(1)` reaches the measurement in two steps: a [control dependence](Research/Classical-Slicing/Classical-Dependencies) edge to the predicate, then the measurement edge.

The dependence checks use the same idea in reverse: QD02 reports a measurement whose bit is overwritten before anything reads it, and QD09 a condition that reads bits nothing measured. See [Linting](Research/Linting).