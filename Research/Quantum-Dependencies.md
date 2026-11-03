# Quantum Program Dependencies

## Overview

When analyzing quantum programs, we need to understand how different parts affect each other. These relationships are called **dependencies**. Quantum programs have the same dependencies as classical programs, *plus* several new ones arising from the unique rules of quantum mechanics.

This page defines the quantum-specific dependency types captured in our **Quantum Dependence Graph (QDG)**, and explains how the QDG enables **quantum program slicing** - a technique for isolating only the parts of a program relevant to a particular computation.

> **Source:** https://ieeexplore.ieee.org/document/11029533 (the paper calls the graph the Quantum Program Dependence Graph, QPDG; this project calls it the QDG)

---

## Why Do Quantum Programs Need New Dependency Types?

Classical programs rely on two dependency types:
- **Control dependencies** - whether a statement executes depends on a condition.
- **Data dependencies** - a statement reads a value written by a prior statement.

Quantum programs introduce physical constraints these categories cannot capture. Phenomena like entanglement, qubit decoherence, and probabilistic measurement create relationships between statements with no classical equivalent - ignoring them would make any analysis semantically incorrect.

---

## Types of Dependencies in a Quantum Program

### [Entanglement Dependence](Research/Quantum-Dependencies/Entanglement-Dependence)
Entanglement dependence captures relationships between statements that act on qubits whose states have become linked. Once qubits are entangled, operations on one can affect the meaning of later operations on the other, even without classical data flow. This dependency matters because removing an entangling operation can completely change downstream behavior.

### [Measurement Dependence](Research/Quantum-Dependencies/Measurement-Dependence)
Measurement dependence captures the relationship between a quantum measurement and later statements that rely on its outcome. Because measurement is probabilistic and collapses the qubit state, any control flow or computation based on that result depends on the measurement being present. This makes measurement a distinct dependency that must be preserved during analysis.

### [Qubit Data Dependence](Research/Quantum-Dependencies/Qubit-Data-Dependence)
Qubit data dependence captures how each quantum operation depends on the quantum state produced by earlier operations on the same qubit or entangled system. Unlike classical data, quantum state includes amplitudes and phase, so even a gate that appears harmless in isolation may still be essential to the final result. This dependency helps prevent slices from removing semantically important gates.

### [Classical Dependencies](Research/Classical-Slicing/Classical-Dependencies)
Classical dependencies include **data** and **control** dependencies from classical program analysis. A statement may depend on a previous value assignment, or it may execute only because of an earlier branch condition. These dependencies still matter in quantum programs, especially when classical bits store measurement outcomes and control later operations.

---

## [Quantum Dependence Graph (QDG)](Research/Quantum-Dependencies/Quantum-Program-Dependence-Graph)

The **Quantum Dependence Graph (QDG)** is a representation that combines both classical and quantum dependencies into one directed graph. Its nodes represent program statements, and its edges represent dependency relationships such as control, data, entanglement, measurement, and qubit-state dependence. The QDG extends the classical Program Dependence Graph so that analyses like slicing, debugging, and optimization remain valid for quantum programs.

---

## Why Quantum Dependencies Matter for [Quantum Slicing](Research/Quantum-Slicing)

A slice respecting only classical dependencies might look correct but produce wrong results on a quantum computer. For example, removing a statement that created an entangled state changes measurement outcomes in ways classical data flow cannot capture, and omitting a measurement severs any conditional branches that depend on it. Building slices from the QDG ensures the result is not just syntactically smaller, but **semantically equivalent** to the original program with respect to the variables of interest.

---

## Potential Dependencies Currently Out of Scope

### 1. No-Cloning Dependence

The no-cloning theorem states that it is impossible to create an exact, independent copy of an unknown quantum state. Any attempt to "copy" a qubit instead *entangles* the two qubits.

**No-cloning dependence** would track such attempts to ensure a program doesn't assume true copying has occurred:

```python
qc.x(0)
qc.cx(0, 1)   # Looks like a copy, but actually entangles qubit 0 and qubit 1
qc.measure_all()
```

Qubit 1's state is now conditional on qubit 0 - not an independent duplicate. **Why out of scope:** functionally, this is a subset of entanglement dependence and does not need to be represented separately for slicing purposes.

---

### 2. Temporal Dependence

Qubits can only maintain their quantum state for a limited time before environmental interference causes **decoherence** - the quantum information is lost and the qubit behaves classically.

**Temporal dependence** would capture the constraint that certain operations must execute in a specific order and within a specific timeframe:

```python
qc.h(0)
qc.delay(500, 0)  # Qubit may decohere during this delay
qc.x(0)           # Has the qubit already decohered?
qc.measure_all()
```

**Why out of scope:** coherence time varies across quantum systems, so there is no definitive way to determine whether a qubit will decohere at a given point for any arbitrary system.