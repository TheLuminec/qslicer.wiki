A **slice** is a subset of a quantum program containing only the statements relevant to a particular variable or computation at a particular point. Slicing is defined by a **slicing criterion** `(s, V)`, where `s` is a statement and `V` is a set of variables of interest at that statement.

### The Two Types of Static Quantum Slice

| Slice Type | Criterion | Includes |
|---|---|---|
| **Static backward slice** `SS(s, V)` | `V` used at `s` | All statements that could affect `V` at `s` |
| **Static forward slice** `SFS(s, V)` | `V` defined at `s` | All statements that could be affected by `V` at `s` |

Both reduce to **graph reachability** on the dependence graph:
- A **backward slice** finds all nodes that can *reach* `s` via dependency edges.
- A **forward slice** finds all nodes *reachable from* `s` via dependency edges.

---

## What QSlicer computes

The slicer is in `qslicer/slicer.py`. Every kind of slice below follows only the kinds of dependence the user picks (the **Follow** chips on the page, `--deps` on the command line). For a set *T* of kinds, `a ⇝T j` means a path of edges whose kinds are all in *T* leads from `a` to `j`, the empty path included.

| Slice | Definition | How to ask for it |
|---|---|---|
| **Backward** | `B_T(s) = {a : a ⇝T s}` | Click a node. `qslicer slice prog.py --line 35` |
| **Forward** | `F_T(s) = {j : s ⇝T j}` | Forward in the toolbar. `--forward` |
| **Chop** | `F_T(s) ∩ B_T(t)`: the instructions on some path from `s` to `t` | Chop in the toolbar, then two clicks: the operation, then the measurement. `--chop 12` |
| **On a qubit** | The backward slice from the qubit's **last measurement** | Click a wire name. `--qubit 2` |
| **Several at once** | One backward slice per criterion, kept apart | Ctrl- or Shift-click more nodes |

A few details that matter when reading the results:

- **A slice always contains its criterion.** A chop is the exception: when no path leads from `s` to `t` it is empty, and the page says "this gate cannot affect that measurement" instead of drawing an empty graph.
- **Slicing on a qubit needs a measurement.** An unmeasured qubit cannot be sliced this way. An earlier measurement of the same qubit can still be picked directly. `SlicingCriterion.qubits` exists but the slicer does not read it yet.
- **Several slices stay separate.** Each one gets its own colour, and a node in more than one slice shows a stripe per slice instead of a blended colour. That stays readable past two selections and for colour-blind users.
- **The filter changes the answer.** On the bundled teleportation example, the backward slice from line 35 keeps 8 of 13 instructions, and following only measurement and classical control dependence keeps 3.
- **Only slice** on the page hides everything outside the slice and closes the gaps. It is a drawing choice only.

The rules are meant to **over-approximate**: an instruction outside a slice should not be able to affect the criterion. The one known place they can miss a dependence is an OpenQASM loop on a measured value, which stays one node without loop-carried dependences (see [Dependence Graph](Research/Dependence-Graph)).

## Slices as a debugging aid

A slice cannot *detect* a bug. It only narrows where to look once someone has noticed a wrong result. On top of the slice, the page shows what the state tracker could prove about the qubits involved, such as which other measurements may be correlated with the one sliced. Those are on [State Insights](Research/Quantum-Slicing/State-Insights).

The worked example in our tool paper is a real Grover bug from Bugs4Q (Stack Exchange question 5959):

1. **Lint.** The dependence checks report x gates and resets on the ancillas that no classical bit depends on (QD01), and an x that cancels an earlier one (QD08). These point at the ancillas but do not explain the skewed output.
2. **Forward slice** from the oracle's marking gate. In a correct Grover iteration the mark should reach every search qubit through the diffusion step. Here the slice keeps 23 of 88 instructions: the mark stops at the ancillas, because resets cut those wires, and reaches the search register only at one qubit. A chop from the marking gate to the measurement of q0 is empty.
3. **Fix.** The ancillas were reset while they still held the oracle's intermediate results, instead of being uncomputed. After the Bugs4Q fix, the same forward slice reaches all four measurements (72 of 92 instructions) and QD01 no longer fires in the oracle.

## How much slices narrow real programs

From the tool paper's evaluation (commit `4a93bef`):

- On the 100 programs the front ends read into a circuit (25 bundled examples and 75 Bugs4Q programs), a backward slice from each of the 200 measurements keeps a **median of 57%** of the program's instructions, or 54% when following qubit data alone. All but six slices leave out part of the program.
- Six Bugs4Q bugs are fixed by an edit, read by the front end, and have a fault on a non-measurement instruction. For those, the smallest measurement slice that contains a fault line keeps between 42% and 100% of the program, **68% at the median**.

These programs are small and the bugs we could check are few, so the numbers only show that slices narrow real programs, not by how much in general. See [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark).
