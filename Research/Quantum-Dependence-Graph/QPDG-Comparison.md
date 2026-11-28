This page compares our [Quantum Dependence Graph (QDG)](Research/Quantum-Dependence-Graph) with the Quantum Program Dependence Graph (QPDG) it is adapted from. It feeds the related-work and novelty section of the paper draft.

Read from the full text (`quantum_slicing/qpdg.pdf`) on 2026-10-16. Section and listing numbers below refer to the paper. **[measured]** marks something we computed ourselves: a state-vector calculation, or the 2026-10-14 review.

---

## Citation

H. Yu and J. Zhao, "The Quantum Program Dependence Graph and Its Uses in Quantum Software Development," in *Proc. 2025 IEEE/ACM International Workshop on Quantum Software Engineering (Q-SE 2025)*, co-located with ICSE 2025, Ottawa, Canada, 2025, pp. 48–55. DOI: [10.1109/Q-SE66736.2025.00014](https://doi.org/10.1109/Q-SE66736.2025.00014). IEEE Xplore: https://ieeexplore.ieee.org/document/11029533

- **Haibo Yu**, Kyushu Sangyo University.
- **Jianjun Zhao**, Kyushu University. Long record in classical dependence analysis; also co-author of QChecker and of static entanglement analysis for Q# (Xia & Zhao, 2023).
- Funded by JSPS KAKENHI JP23H03372 and JP24K14908. Yu is PI of JP24K14908, "Building an Integrated Development Support Environment for Quantum Programs Based on Program Dependency Theory" (2024–2026).

**Watch this group.** Their stated future work (§VI) is "a prototype quantum dependence analyzer for the Qiskit quantum programming language" with slicing and debugging support, followed by experimental studies. That is the same target as ours, and their grant runs through 2026.

---

## What the paper actually contains

It is an 8-page **position/vision paper**. It defines concepts informally, gives Qiskit snippets and one hand-drawn graph, and argues for applications. In detail:

| Item | In the paper? | Where / how |
|---|---|---|
| Definition of the QPDG | Yes, informal | §III-C: an "arc-classified digraph where nodes represent program statements and edges denote dependencies" |
| Classical control and data dependence | Yes, textbook definitions | §III-A, citing Ferrante et al. and Horwitz–Reps–Binkley |
| Four quantum dependence types | Yes, informal prose plus one Qiskit listing each | §III-B, Listings 2–5 |
| A same-qubit (wire) data dependence | **No.** Never defined, never drawn | — |
| Formal definitions or semantics | **No** | — |
| Construction algorithm | **No.** "Efficient algorithms … for classical programming languages [14], [15] can be adapted" | §III-C |
| Slicing | Static backward and forward slicing as reachability, criterion `(s, V)` with "V a set of variables used in s" | §IV-A |
| Soundness argument for slices | **No** | — |
| Implementation or tool | **No.** Listed as future work | §VI |
| Evaluation, benchmark or case study | **No.** "Experimental studies are planned" | §VI |
| Other applications | Discussed in a paragraph each: understanding/maintenance, debugging, testing (dependence coverage), reuse, metrics (count of dependences) | §IV-B to IV-F |
| Related work on quantum analysis | **None.** Only the classical PDG/SDG lineage (procedural, concurrent, object-oriented) | §V |

The paper claims "to the best of our knowledge, this is the first approach to systematically represent program dependencies in quantum software" (§V). It doesn't cite the Code Property Graph for Qiskit/OpenQASM (Kaul et al., QCE 2023, https://arxiv.org/abs/2308.06113), Qiskit's own `DAGCircuit`/`DAGDependency`, or Zhao's own static entanglement analysis (Xia & Zhao, 2023).

---

## The four quantum dependences, and what is wrong with each

### Entanglement dependence (§III-B, Listing 2)
- **Definition:** "two qubits in statements u and v, respectively, are entangled within a quantum program."
- **Example:** `h(0); cx(0,1); measure_all()`. The paper says h and cx are "interdependent with" the measurement.
- **Problem:** the definition is about a pair of qubits, not about how one statement affects another, so it doesn't say which edge to draw. In the example, h and cx already reach the measurement through ordinary qubit data flow, so the entanglement edge adds nothing to a slice. Entanglement is neither necessary nor sufficient for one statement to affect another measurement (see "No-cloning" below for a case with influence and no entanglement). This matches our measured result that entanglement edges change 0 of 58 slices **[measured]**.

### No-cloning dependence (§III-B, Listing 3)
- **Definition:** "arises when there is an attempt to reuse or share a quantum state across different statements"; "if a programmer attempts to use a multi-qubit gate involving the same qubit across different statements, this dependence ensures that no illegal copying of quantum states occurs."
- **Example:** `x(0); cx(0,1); measure_all()`. The paper says: "this operation entangles the two qubits."
- **Problem: that claim is false.** `x(0)` puts q0 in |1⟩ and `cx(0,1)` then gives |11⟩, a product state with no entanglement **[measured: state vector = |11⟩]**. CNOT copies computational-basis states perfectly; no-cloning only forbids copying *unknown* states. Read literally, the rule fires on any two multi-qubit gates that share a qubit, which is just wire dependence under another name.
- **Our wiki inherits this error.** The "No-Cloning Dependence" example on [Quantum-Dependencies](Research/Quantum-Dependencies) uses the same `x(0); cx(0,1)` and says it "actually entangles qubit 0 and qubit 1". It doesn't. Fix it or swap in `h(0); cx(0,1)`.

### Temporal dependence (§III-B, Listing 4)
- **Definition:** the order and timing of operations matter because of limited coherence.
- **Example:** `h(0)`, then **`time.sleep(0.1)`**, then `x(0)`.
- **Problem: the example doesn't do what it says.** `time.sleep` pauses the Python script while the circuit is being *built*. It puts no delay in the circuit, so it has no effect on decoherence. The circuit-level instruction is `qc.delay`, which Listing 1 does use. The surrounding text also discusses `qc.h(0)` and `qc.cx(0,1)` before `measure_all()`, but Listing 4 has no `cx`. The "order matters" half of the definition is ordinary data dependence, and the "timing" half is device-specific. Our wiki was right to put this out of scope.

### Measurement dependence (§III-B, Listing 5)
- **Definition:** "the measurement of one qubit directly influences subsequent program behavior, particularly in control flow."
- **Example:** `h(q0); measure(q0, c0); x(q0).c_if(creg, 1)`.
- **Assessment:** this is the one sound and useful type. But it is classical control dependence on a clbit that a measurement wrote, so it isn't really new. Our code already has it (measure → `if_test` condition).
- **Inconsistent with Fig. 1**, which draws `measure(0,0) → measure(1,1)` in a program with no branching at all.

---

## The paper's Fig. 1 (the figure on our QDG page)

![quantum-dependence-graph](uploads/ddc3ea7f63d80afa7a7ea1f331b9f959/quantum-dependence-graph.png){width="40%"}

It is "the QPDG of the Qiskit program in Listing 1":

```python
qc.h(0)
qc.cx(0, 1)
qc.delay(100)
qc.x(1)          # drawn as "qc.cx(1)" in the figure: a typo
qc.cx(0, 1)      # "Attempt to reuse the entangled state with another CNOT operation"
qc.measure(0, 0)
qc.measure(1, 1)
```

Problems:

1. **The `h(0) → cx(0,1)` edge is labelled control dependence, but under the paper's own definition (§III-A, branching on a predicate) it isn't one.** It is a data dependence on qubit 0, a type the paper never defines for qubits.
2. **No qubit data-flow edges are drawn.** Nothing connects `x(1)` or the second `cx` to either measurement, yet those two gates decide what `measure(1,1)` returns. A backward slice from `measure(1,1)` over the drawn edges gives `{h(0), cx #1, measure(0,0)}` and drops `x(1)` and `cx #2`. **That slice is wrong.** Because the paper never defines a same-qubit data dependence, this is a hole in the model, not just a drawing shortcut.
3. **The entanglement and measurement edges describe correlations the program doesn't have.** After the gates the state is |+⟩ on q0 and |1⟩ on q1, a product state **[measured]**. q1 reads 1 every time, q0 is 50/50, and the two outcomes are independent. The second cx *undoes* the entanglement. So `measure(0,0)` cannot influence `measure(1,1)`, and the measurement edge is false. The listing's comment calls this cx an attempt to "reuse the entangled state", so the authors apparently didn't notice it disentangles the pair.
4. `delay(100)` without a qubit argument applies to every qubit, but the temporal edge goes only to `x(1)`.

**What this means:** the QPDG's quantum edges are decided by syntax ("a two-qubit gate entangles", "a delay matters") and checked by nobody. Its own running example contains a missing dependence, a false dependence and a mislabelled one.

Smaller issues: every listing uses `from qiskit import Aer, execute`, which was removed in Qiskit 1.0, and Listing 5 uses `c_if`, which was removed in Qiskit 2.0.

---

## QPDG vs QDG wiki vs QDG code today

| Aspect | QPDG (paper) | QDG (this wiki) | QDG (code today) |
|---|---|---|---|
| Nodes | Statements | Statements | One node per unrolled gate instruction, with source spans |
| Input | Qiskit snippets; claims language independence | Qiskit and OpenQASM | Static interpreter for Qiskit and OpenQASM (loops, helpers, broadcasting, `compose`, `if_test`) |
| Classical control dependence | Textbook definition | Described | Empty placeholder (`ControlClassicalRule`); `if_test` bodies collapsed into one node |
| Classical data dependence | Textbook definition | Described | Clbit write → read edges |
| Qubit data (same-wire) dependence | **Absent** | Its own page, [Qubit Data Dependence](Research/Quantum-Dependencies/Qubit-Data-Dependence) | Implemented. Equals the circuit DAG and carries every slice (58/58) **[measured]** |
| Entanglement dependence | Core, defined on qubit pairs | Core, but the wiki contradicts itself on whether it is a dependence | Implemented, off by default, changes 0 of 58 slices **[measured]** |
| No-cloning dependence | Yes, with a false example | Out of scope, same false example | None |
| Temporal dependence | Yes, with a `time.sleep` example | Out of scope (hardware-specific) | None; `delay` and barriers are treated as wire dependences on every qubit |
| Measurement dependence | Measure → conditioned op (Listing 5); measure → measure (Fig. 1) | Measure → conditioned op | Measure → `if_test` condition; no measure → measure |
| Slicing criterion | `(s, V)`, V = variables used at s | `(s, V)`, copied from the paper | One instruction node |
| Soundness | None | "Semantically equivalent with respect to V", not defined | None |
| Construction algorithm | "Classical algorithms can be adapted" | — | Implemented |
| Implementation | Future work | — | Yes, in the web app |
| Evaluation | Future work | — | None yet on Bugs4Q |

**Note on our own wiki:** the QDG page says "the dependency model and the figure below come from that paper". The QDG has since dropped two of the paper's four types and added the qubit data dependence the paper lacks, so that sentence is no longer accurate. The [Quantum Slicing](Research/Quantum-Slicing) page's `(s, V)` definitions and table are taken almost word for word from §IV-A. Mark them as the paper's.

---

## What the QDG reuses, drops and adds

### Reused (cite, don't claim)
- The idea of a dependence graph for quantum programs: statement nodes, typed edges, classical plus quantum dependences, slicing as reachability.
- The `(s, V)` backward and forward slicing criteria (§IV-A).
- Entanglement and measurement dependence as named categories.
- Fig. 1. Replace it with a graph our tool generates before the paper goes out: reusing an IEEE figure needs permission, and this one is wrong in three places.

### Dropped or replaced (each one is a defensible contribution)
- **No-cloning:** a cx onto another qubit is already a same-wire dependence. The paper's example is physically wrong.
- **Temporal:** decoherence depends on the device, so it isn't a static property of the program. The paper's example has no effect on the circuit.
- **Entanglement as a slicing edge:** it changed 0 of 58 slices **[measured]**, and the no-signalling principle says why. Operations on q0 after its last interaction with q1 cannot change q1's outcome distribution, however entangled the two are. Entanglement matters only for the *joint* distribution of several measured bits. Fig. 1 is a ready-made counterexample to the QPDG's entanglement and measurement edges.
- **Added: same-qubit data dependence.** The QPDG lacks it, and without it QPDG slices are unsound (Fig. 1, problem 2).

### What we can claim as novel (all confirmed absent from the paper)
1. **A working static construction over real Qiskit source**, with loop unrolling, interprocedural helpers and per-gate source spans. This exists today; the QPDG has no implementation.
2. **A precise criterion and soundness definition:** the criterion is a set of observed classical bits, and a slice is sound if it preserves their joint distribution. The QPDG's `(s, V)` never says what a "quantum variable" is or what a slice must preserve. Planned.
3. **Entanglement reframed** as a property of multi-bit criteria, with a proof that it is redundant for single-bit criteria. Planned.
4. **Whole-program edges:** Python lines that define a gate's index, angle, register size, loop bound or condition, plus result-side edges (`get_counts`, bit-string indexing, bit reversal). The QPDG treats the program as gate statements only. Planned.
5. **An evaluation on Bugs4Q.** The QPDG has none. Planned.

### Don't claim
- "The first dependence graph for quantum programs": the QPDG claims that, and the Code Property Graph (Kaul et al., QCE 2023) predates both.
- "Dependence-based slicing of quantum programs" as an idea: the QPDG proposes it, and MQT Debugger implements cone-of-influence slicing for OpenQASM.
- Today's slicer as a contribution by itself: it equals Qiskit's `DAGCircuit.ancestors()` on 58 of 58 criteria **[measured]**.

**Bottom line:** the QPDG is a vision paper with informal definitions, no implementation, no evaluation, and worked examples that contain physics errors. That makes it easy to improve on, but it doesn't make our current slicer novel, because that slicer is the circuit DAG. Our real advantages are the static front end (already built) and items 2–5 (not built yet). Build them before Yu and Zhao ship their promised Qiskit prototype.

---

## Suggested related-work framing for the draft

> Yu and Zhao [QPDG] propose the quantum program dependence graph, extending the classical PDG with entanglement, no-cloning, temporal and measurement dependences, and sketch slicing as reachability over it. The proposal is informal and unimplemented. Its quantum edges are decided syntactically, and it defines no data dependence along a qubit, so slices over it can omit gates that determine a measured value. We adopt its graph structure, replace its quantum edge types with a single wire dependence plus classical-bit dependences, and give a criterion over observed classical bits with an explicit soundness condition. Under that condition entanglement matters only for correlations between several bits, which we show is where it belongs.
