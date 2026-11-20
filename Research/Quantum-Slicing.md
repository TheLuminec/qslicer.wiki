A **slice** is a subset of a quantum program containing only the statements relevant to a particular variable or computation at a particular point. Slicing is defined by a **slicing criterion** `(s, V)`, where `s` is a statement and `V` is a set of variables of interest at that statement.

### The Two Types of Static Quantum Slice

| Slice Type | Criterion | Includes |
|---|---|---|
| **Static backward slice** `SS(s, V)` | `V` used at `s` | All statements that could affect `V` at `s` |
| **Static forward slice** `SFS(s, V)` | `V` defined at `s` | All statements that could be affected by `V` at `s` |

Both reduce to **graph reachability** on the dependence graph:
- A **backward slice** finds all nodes that can *reach* `s` via dependency edges.
- A **forward slice** finds all nodes *reachable from* `s` via dependency edges.