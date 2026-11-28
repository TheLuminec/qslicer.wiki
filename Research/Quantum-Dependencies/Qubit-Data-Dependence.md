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
`DataQubitRule` in `qslicer/dependencies/rules.py` adds a `DATA_QUBIT` edge from the instruction that may last have acted on a qubit to the next instruction that acts on it. It does not look at what a gate does, so the `z` in the example is kept no matter what follows it. That is the safe choice, since a gate that changes only phase still matters after interference.

- **Every qubit of a gate is used and written,** controls included, because a controlled gate can change its controls through entanglement or kickback.
- **Through entanglement,** the rule follows gates rather than qubits: once a `cx` joins two wires, everything after it on either wire depends on it, so the full history of both qubits ends up in the slice.
- **Barriers and delays** are skipped, and an unconditional **reset** cuts the wire.
- **Inside branches,** both sides of an `if_test` may be the last writer, so both reach what comes after.

It is on by default, and following it alone gives most of a slice: on the programs in our evaluation, a measurement's backward slice keeps a median of 54% of the program with qubit data alone, against 57% with all four default kinds.