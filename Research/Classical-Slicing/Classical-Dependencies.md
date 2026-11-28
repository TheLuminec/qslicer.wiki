Quantum programs keep the two classical kinds of dependence from [Classical Slicing](Research/Classical-Slicing): **data** dependence (a statement reads a value an earlier one wrote) and **control** dependence (a statement runs only because of an earlier branch). In a quantum program the classical values are mostly measured bits, and the branches are conditions on them.

## Classical data dependence

A statement is data dependent on an earlier one when it reads a classical bit that the earlier one may have written last.

```python
qc.measure(0, 0)          # writes bit 0
with qc.if_test((qc.clbits[0], 1)):   # reads bit 0
    qc.x(1)
```

`DataClassicalRule` (`DATA_CLASSICAL`) adds an edge from the last write of a bit (a measurement, or a `store` that copies one bit into another) to every condition that reads it. When the write is a measurement, `MeasurementRule` adds a [measurement dependence](Research/Quantum-Dependencies/Measurement-Dependence) edge as well. The two overlap on purpose: the classical one follows any write, including copies, and the measurement one marks the quantum source of the value.

## Classical control dependence

A statement is control dependent on a branch when whether it runs depends on which way the branch goes.

In the example above, `qc.x(1)` is control dependent on the `if_test`. The front ends turn an `if_test` (or an OpenQASM `if`, or a `switch`) into a **predicate node** that reads the condition bits, followed by the instructions of its branches as their own nodes. Each body instruction records the predicates it sits under (`guards`). `ControlClassicalRule` (`CONTROL_CLASSICAL`) adds an edge from the innermost predicate to each instruction in its branches. A nested block's predicate is itself control dependent on the outer one, so the chain is followed by the slicer.

## Reaching definitions

Both rules, and the qubit data rule, work out "may have written last" with reaching definitions, as in a classical PDG:

- after an `if_test`, what either branch wrote reaches what comes after;
- what came before the block also reaches past it, unless the branches cover every case and each one wrote;
- loops that only a run could bound (`while_loop`, a `for_loop` that a measured value can end early) stay one node, without loop-carried dependences.

All three are on by default. See [Dependence Graph](Research/Dependence-Graph) for the full list of kinds.
