---
title: Classical Slicing
---
# Program Slicing in Classical and Quantum Computing

sources: https://en.wikipedia.org/wiki/Program_slicing? https://www.citedrive.com/en/discovery/interprocedural-slicing-using-dependence-graphs/?

## Overview

In classical computing, **program slicing** is a technique used to isolate the parts of a program that affect a particular value or behavior. It helps developers understand, debug, test, or optimize code.

A **slice** is the subset of program statements that influence a specific variable at a specific point in the program.

---

# Types of Program Slicing

## Backward Slicing

- Looks **backward** from a variable or output
- Finds all statements that influence it

## Forward Slicing

- Starts from a statement
- Finds everything that could be affected by it later

---

# Core Idea Behind Program Slicing

A program slice is computed by **tracing dependencies in a graph representation of the program**.

The algorithm answers:

> “Which instructions can influence this value at this point?”

This point is called the **slicing criterion**.

Example criterion:

```
(variable, program location)
```

Example:

```
(x, line 20)
```

Meaning:

> Find every statement that could influence `x` at line 20.

To do this, slicing tools build several program models.

---

# Step 1: Build a Control Flow Graph (CFG)

The **Control Flow Graph (CFG)** represents the order in which instructions execute.

- Each node = a program statement
- Edges = possible flow of execution

### Example Program

```java
1 int a = 5;
2 int b = 10;
3 if(a > 3){
4     b = b + a;
5 }
6 int c = b * 2;
7 print(c);
```

### CFG Structure (Simplified)

```
1 → 2 → 3
        ↙   ↘
       4     5
        ↘   ↙
          6 → 7
```

This shows how execution moves through the program.

However, slicing also requires **data relationships**.

---

# Step 2: Build Data Dependencies

A **data dependency** exists when one statement produces a value that another statement uses.

### Example

```java
1 int a = 5;
2 int b = a + 2;
3 int c = b * 3;
```

Dependencies:

```
a → b → c
```

More formally, a statement `S1` has a data dependency with `S2` if:

- `S1` defines a variable
- `S2` later uses that variable

### Example Dependency Graph

```
S1 (a=5)
   ↓
S2 (b=a+2)
   ↓
S3 (c=b*3)
```

---

# Step 3: Build Control Dependencies

A **control dependency** exists when execution depends on a condition.

### Example

```java
if(a > 3){
    b = 5;
}
```

Here:

```
b = 5
```

depends on:

```
a > 3
```

### Graph Representation

```
(a > 3)
   ↓
b = 5
```

Without the condition, the assignment might not execute.

---

# Step 4: Build a Program Dependence Graph (PDG)

The **Program Dependence Graph (PDG)** combines:

- Control dependencies
- Data dependencies

Nodes represent **program statements**.\
Edges represent **dependency relationships**.

### Example PDG

```
a = 5
  ↓
b = a + 2
  ↓
c = b * 3

(a > 3)
  ↓
b = 5
```

This provides a **complete dependency map of the program**.

---

# Step 5: Apply the Slicing Algorithm

To compute a slice:

1. Identify the slicing criterion
2. Start at that node in the graph
3. Traverse **backwards along dependency edges**
4. Collect all reachable nodes

This process is essentially **graph reachability**.

---

# Backward Slicing Example

### Program

```java
1 int a = 5;
2 int b = 3;
3 int c = a + b;
4 int d = c * 2;
5 int e = b + 1;
6 print(d);
```

### Criterion

```
(d, line 6)
```

### Algorithm Steps

```
start at print(d)
↓
find definition of d
↓
d = c * 2
↓
find definition of c
↓
c = a + b
↓
find definitions of a and b
```

### Resulting Slice

```
a = 5
b = 3
c = a + b
d = c * 2
print(d)
```

Statement `e = b + 1` is removed because it does not affect `d`.

---

# Forward Slicing

Forward slicing works in the opposite direction.

### Criterion

```
(statement S)
```

### Question

> What future computations could be affected by S?

### Algorithm

```
start at node S
follow outgoing edges
collect reachable nodes
```

### Example

```java
1 int a = 5;
2 int b = a + 1;
3 int c = b * 2;
4 int d = 10;
```

Forward slice from line 1:

```
a = 5
b = a + 1
c = b * 2
```

But not:

```
d = 10
```

---

# Why This Gets More Complex in Quantum Programs

Quantum programs behave differently from classical programs.

Instead of variables storing values:

```
qubit = quantum state vector
```

Operations transform **probability amplitudes** rather than fixed values.

Two major quantum phenomena change slicing behavior.

---

# Superposition

A qubit can represent:

```
|ψ⟩ = α|0⟩ + β|1⟩
```

Operations affect **probability amplitudes**, not discrete values.

---

# Entanglement

Two qubits can share a state:

```
|ψ⟩ = (|00⟩ + |11⟩)/√2
```

Now:

```
measuring q0 affects q1
```

Even if no later operations act on `q1`.

This creates **non-local dependencies**.

---

# Quantum Program Representation

Quantum programs are typically represented as **circuits**.

### Example Circuit

```
q0 ──H────●────────
          │
q1 ───────X───H──M
```

### Operations

```
H(q0)
CNOT(q0, q1)
H(q1)
Measure(q1)
```

---

# Dependence Graph for Quantum Programs

For slicing, a tool builds a **dependence graph** of the quantum program.

### Nodes Represent

- Quantum gates
- Measurements
- Classical control

### Edges Represent

- Qubit usage
- Entanglement
- Classical feedback

### Example

```
H(q0)
   ↓
CNOT(q0,q1)
   ↓
H(q1)
   ↓
M(q1)
```

Because of entanglement, there is also an indirect dependency:

```
H(q0)
   ↓
M(q1)
```

---

# Quantum Slicing Algorithm

Quantum slicing typically follows these steps.

## Step 1 — Parse the Circuit

Convert the program into a gate sequence.

```
H(q0)
CNOT(q0,q1)
H(q1)
M(q1)
```

---

## Step 2 — Track Qubit Usage

Maintain dependency lists.

```
q0 used in: H, CNOT
q1 used in: CNOT, H, M
```

---

## Step 3 — Track Entanglement

When a multi-qubit gate appears:

```
CNOT(q0,q1)
```

Mark the qubits as entangled:

```
q0 ↔ q1
```

Dependencies propagate between them.

---

## Step 4 — Start From Measurement

Example slicing criterion:

```
(measure q1)
```

---

## Step 5 — Trace Backwards

Trace operations affecting `q1`.

```
H(q1)
CNOT(q0,q1)
```

Since `CNOT` involves `q0`, include operations affecting `q0`.

```
H(q0)
```

### Final Slice

```
H(q0)
CNOT(q0,q1)
H(q1)
M(q1)
```