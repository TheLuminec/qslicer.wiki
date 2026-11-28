> [!note] Status (November 2026):
>
> This is the original proposal for tracking entanglement during slicing. It was not built as written. Two of its assumptions turned out to be wrong: a qubit in a basis state can still join an entangled group (qubit 1 of a Bell pair is \|0⟩ when the `cx` runs), and undoing every operation only returns a qubit to a basis state when nothing entangling happened in between. The tool instead follows each qubit's state gate by gate and keeps "may be correlated" groups, shown as hints beside a slice. See [State Insights](Research/Quantum-Slicing/State-Insights).

In order to accurately track [entanglement](Research/Entanglement) relationships, an internal representation of the program's quantum state must be made. This is no simple task, so this prototype will use an approximation to track entanglement during slicing. This requires making naive assumptions that won't always be correct, but should hold for most basic quantum programs.

## Entanglement Object

To approximate entanglement for program slicing, we'll need to model an entanglement with an object. This object must contain an ID, a set of qubit indices, the operation which created the entanglement, a list of operations which have acted on any of the qubits in its set since instantiation, a state variable to label if it's active or not, and a list of the entanglement object IDs which compose it.

```python
qc.h(0, 1, 2, 3, 4)    # Put qubits in superposition
qc.cx(0, 1)            # Entangle qubit 1 with qubit 0
"""
We instantiate a new entanglement object with parameters:
entanglement_id = 0
qubit_indices = {0, 1}
origin = qc.cx(0, 1)
computed_operations = []
active = True
parent_ids = {}
"""

qc.x(0)                # Add qc.x(0) to computed_operations
qc.x(0)                # Remove qc.x(0) from computed_operations
qc.cx(2, 3)
"""
entanglement_id = 1
qubit_indices = {2, 3}
origin = qc.cx(2, 3)
computed_operations = []
active = True
parent_ids = {}
"""

qc.mcx([0, 2], 4]      # Entangle qubit 4 with qubits 0 and 2
"""
entanglement_id = 2
qubit_indices = {0, 1, 2, 3}
origin = qc.mcx([0, 2], 4]
computed_operations = []
active = True
parent_ids = {0, 1}
"""
# We now want to set the "active" state of the parents to false

qc.mcx([0, 2], 4]      # Uncomputes the last entanglement operation
# Since the "computed_operations" list is empty, we can safely
# deactivate entanglement_id 2.
# We then reactivate the parents (entanglement_ids 0 and 1)
```

## Entanglement Rules

If an entanglement operation is called and involves qubits not already in the same set, a new instance of entanglement will be created. This object will add any newly entangled qubits to its list of indices and intake the indices from any parent groups involved. Any parent groups will subsequently be marked as inactive until the child is [uncomputed](Research/Uncomputation), at which time the child will be marked as inactive. Only active groups can create new children.

An entanglement will only be uncomputed when its list of computed operations is empty (meaning any operations performed have been uncomputed in order, as only the most recent operation can ever be removed from a stack) and the origin operation is called. We will need to create an exception for adding operations to the entanglement list specifically when using a cx gate with a qubit in the |-⟩ state as the target. This may be detected by observing a qubit with the operations x followed by h applied.

At the end of the program, if any operations left in stacks which contain the measured qubit (active or inactive) will count as a [quantum data dependency](Research/Quantum-Dependencies/Qubit-Data-Dependence). The specific entanglement should be labeled in the graph, though entanglement itself is not a dependency. Any entanglements that remain active at the end of the program will have their origin operation labeled as an [entanglement dependency](Research/Quantum-Dependencies/Entanglement-Dependence).

Every multi-qubit operation is handled as follows:

- **Cross-group:** A new group is created containing all relevant qubits. The old groups are marked dormant, and the triggering operation is pushed to the new group's stack.
- **Same-group, not matching top:** The operation is pushed to the stack.
- **Same-group, matching top of stack:** The operation is popped. If the stack is now empty, the group dissolves and its component groups are reactivated.

## Limitations

Disentanglement detection is syntactic, not semantic. This approach catches self-inverse gates applied twice (H, X, CX, etc.), but will miss cases where two different gates cancel each other out, such as S followed by S†. Full detection of these cases requires quantum state tracking, which is out of scope for this approximation.

