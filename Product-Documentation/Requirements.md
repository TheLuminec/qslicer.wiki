> [!note] Purpose:
>
> Articulate requirements, user stories, personas, etc. Refer back to CSE201 if necessary. It's usually best to list them on a spreadsheet, prioritize and group them. From these you can establish dependencies and develop your milestone plan.

Add requirements (functional and technical), user stories, etc. Types of Requirements

### **Input and validation**

| ID | Requirement |
|----|-------------|
| FR-01 | The web interface shall let the user provide a quantum program by uploading a file from their computer, pasting source text, or loading a bundled example. |
| FR-02 | The system shall accept Qiskit Python and OpenQASM 3 programs. |
| FR-03 | Before analysis, the system shall check that a submission is a supported program type and reject unsupported or malformed input with an error stating the reason. |
| FR-04 | When the selected interpreter does not match the submitted text, the system shall report an error that names the mismatch instead of guessing. |

### **Parsing and IR**

| ID | Requirement |
|----|-------------|
| FR-05 | The system shall parse a Qiskit Python program into the frontend-agnostic IR without the user modifying the file. |
| FR-06 | The system shall parse OpenQASM 3 text into the same IR without executing any code. |
| FR-07 | The IR shall record, for each instruction, the gate name, qubit operands, classical bit operands, parameters, and source location. |

### **Dependency graph**

| ID | Requirement |
|----|-------------|
| FR-08 | The system shall build a dependence graph in which every instruction is a node and every edge carries a dependency type label. |
| FR-09 | The system shall support at least the qubit data, classical data, and measurement edge types. |
| FR-10 | The user shall be able to enable or disable the entanglement and phase rules per analysis. |
| FR-11 | The system shall implement classical control dependence. |

### **Slicing**

| ID | Requirement |
|----|-------------|
| FR-12 | The system shall compute a backward slice from any instruction index. |
| FR-13 | The system shall compute a forward slice from any instruction index. |
| FR-14 | The user shall be able to restrict a slice to a subset of dependency types. |
| FR-15 | A slice shall always contain the criterion instruction and shall never contain an instruction with no path to the criterion in the chosen edge types. |
| FR-16 | An entangling gate that is uncomputed before the criterion's measurement shall be excluded from the backward slice. |

### **Entanglement analysis**

| ID | Requirement |
|----|-------------|
| FR-17 | The system shall approximate entanglement groups and mark each group active, uncomputed, or measured. |
| FR-18 | Entanglement groups shall merge when a multi-qubit entangling gate spans two existing groups. |

### **Web application**

| ID | Requirement |
|----|-------------|
| FR-19 | After a successful analysis, the system shall return the results to the web interface and display the source alongside the dependence graph. |
| FR-20 | The user shall be able to click a node and see its backward or forward slice highlighted in both the source and the graph. |
| FR-21 | The slicer page shall display lint diagnostics, each with a line number and a hint. |
| FR-22 | The user shall be able to export the slice or graph as an image or as JSON. |
| FR-23 | If parsing, execution, or slicing fails, the system shall report the failure to the user and shall not present partial or stale results as a success. |
| FR-24 | The system shall provide navigation between the About page and the slicer page. |
| FR-25 | The system shall provide an About page describing the purpose of quantum slicing and the functionality the system provides. |

## **Non-functional requirements**

NFR-04 replaces draft A's blanket ban on executing uploaded code, which contradicted Qiskit support; see Open decisions.

| ID | Requirement |
|----|-------------|
| NFR-01 | Usability: a user shall be able to submit a program and view its slices entirely in the browser, with no command-line access to the server. A new user shall be able to load an example and produce a slice without reading documentation. |
| NFR-02 | Responsiveness: after a submission, the interface shall show a processing indicator until results or an error are returned. |
| NFR-03 | Performance: analysis of a circuit with 100 instructions shall complete in under 10 seconds, including the worker's Qiskit import. |
| NFR-04 | Execution isolation: submitted content shall never be executed in the server process. Qiskit Python shall run only in a separate worker process with a timeout and a scratch working directory. OpenQASM input shall never be executed. |
| NFR-05 | Public deployment: the public deployment shall not execute submitted Python unless the worker runs as a low-privilege user without network access. |
| NFR-06 | Fault isolation: a parse or execution failure in one request shall not crash the server or affect other requests. |
| NFR-07 | Integrity: submitted source shall reach the analysis unchanged. |
| NFR-08 | Reproducibility: the same program and rule configuration shall always produce the same dependence graph and slices. |
| NFR-09 | Maintainability: the web interface, server-side processing, and static resources shall be separate components. Adding a new dependency type shall require only a new rule class, with no changes to the slicer. |
| NFR-10 | Browser compatibility: the web interface shall work in current desktop browsers using standard HTML, CSS, and JavaScript. |
| NFR-11 | Portability: the core analysis shall depend only on Python 3.10+, networkx, and qiskit. |
| NFR-12 | Error messages: every error shall state which stage failed (upload, validation, parsing, execution, or slicing) and, where applicable, the source line. |
| NFR-13 | Documentation: the wiki shall contain the requirements, an architecture diagram, the dependency model specification, and verification results. |

## **Verification and validation requirements**

Every requirement above gets a verification method and a recorded result before delivery (IEEE 1012). The repository has a test suite (`tests/`: at version 0.2.0, 1,669 pytest tests pass, one is skipped and three are expected failures, with the JavaScript unit tests run under Node), including unit tests for every dependency rule and the slicer (VV-03). Tests that verify a requirement are tagged with it (`@pytest.mark.requirement("FR-05")`), which is the start of the traceability matrix (VV-02). The three expected failures are the open requirements below, kept as strict `xfail`s in `tests/webapp/test_webapp_requirement_gaps.py`, so one that starts passing fails the run.

| ID | Requirement |
|----|-------------|
| VV-01 | Each FR and NFR shall have an assigned verification method: inspection, analysis, demonstration, or test. |
| VV-02 | The project shall maintain a traceability matrix linking each requirement to its implementation component and its verification activity. |
| VV-03 | Each dependency rule and the slicer shall have unit tests. |
| VV-04 | Tests shall show that each input method (FR-01) accepts a valid program, and that unsupported, malformed, and mismatched inputs are rejected with the correct message. |
| VV-05 | For a set of test programs with hand-derived expected slices, tests shall show that the computed slices match and satisfy FR-15. |
| VV-06 | A test program in which an entangling gate is uncomputed before the criterion's measurement shall show that the gate is excluded from the backward slice (FR-16). |
| VV-07 | Tests shall inject parse errors, Python exceptions, and timeouts, and show that each is reported as a failure and that the server keeps serving other requests. |
| VV-08 | Tests shall run the same program under the same rule configuration multiple times and show identical output (NFR-08). |
| VV-09 | Each verification activity shall be recorded with the requirement, the test or inspection performed, the expected result, the actual result, and pass or fail. |
| VV-10 | The system shall be evaluated against every requirement in this document before it is considered ready for delivery. |

## **Evaluation requirements**

These come from the charter's success criteria and back the claim that the entanglement rule reduces slice size.

| ID | Requirement |
|----|-------------|
| EV-01 | The slicer shall run on at least 5 benchmark programs from QASMBench or MQT Bench. |
| EV-02 | For each benchmark, the report shall record slice size with and without the entanglement rule. |

## **Status (November 2026)**

Most requirements are met. These are the ones that are open or that changed from what is written above:

| ID | Status | Notes |
|----|--------|-------|
| FR-02, FR-06 | Met, wider | The static OpenQASM front end reads OpenQASM 2 as well as 3, and more of OpenQASM 3 than `qiskit.qasm3` does. |
| FR-10 | Open | Only the `baseline` rule profile exists, and the entanglement and phase rules ship disabled, so there is nothing to toggle yet. Strict `xfail`. |
| FR-11 | Met | `ControlClassicalRule` links an `if_test` or `switch` predicate to every instruction in its branches. It is on by default. |
| FR-12, FR-13 | Met, wider | Besides backward and forward slices, the slicer does chops, slices on a qubit (from its last measurement), and several backward slices at once. See [Quantum Slicing](Research/Quantum-Slicing). |
| FR-16 | Open | An entangling gate that is undone before the criterion stays in the slice. That is imprecise but safe. This is the first thing on the list of future work. Strict `xfail`. |
| FR-17, FR-18 | Changed | Entanglement groups are not a slicing input. The state tracker keeps "may be correlated" groups and shows them as hints on a slice. See [State Insights](Research/Quantum-Slicing/State-Insights). |
| FR-22 | Partly met | PNG export of the graph works. JSON export of a slice does not exist on the page, though the API returns JSON. Strict `xfail`. |
| NFR-03 | Met | The Shor example (12,821 instructions) rebuilds and builds its graph in about 2 s, and a slice takes about 8 ms. |
| NFR-04, NFR-05 | Met, stricter | Submitted Python is never executed. The executing route was removed from the web app, and the API refuses it with `execution_disabled`. |
| NFR-11 | Changed | The core also needs `openqasm3` for the OpenQASM front end. The package asks for `qiskit>=2.6,<2.7`, and `requirements.txt` pins the exact 2.6.0 versions the tests run on. |
| EV-01, EV-02 | Changed | The evaluation used the 62 Bugs4Q bugs instead of QASMBench or MQT Bench, and measured slice size with the default rules and with qubit data alone, not with the entanglement rule. See [Bugs4Q Benchmark](Research/Bugs4Q-Benchmark). |

![image](uploads/4c91f974e5a307ac176ceeb6f410530d/image.png)