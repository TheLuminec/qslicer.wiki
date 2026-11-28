This page records what the Bugs4Q benchmark is, how we run our linters against it, what the results were, and why we concluded that it is not the benchmark we need for a tool meant to help students debug their own code (issues "Bugs4Q Benchmarking", "Setup Benchmarking with Bugs4Q").

> [!note] Summary:
>
> - Bugs4Q's 62 Qiskit bugs (each a buggy program and the program that fixed it) are in the repository and run from the web app's **Benchmark** page or `python benchmarks/run_benchmark.py`. The benchmark grades whichever lint rules are selected, across every linter at once, and compares them with recorded runs of other tools. Nothing is executed.
> - Current result (tool paper, commit `4a93bef`): **20 of 62 bugs detected** by the default rules, 12 of the 51 that are not rewrites. The quick checks account for 12 and the dependence checks for 8. The dependence checks are the most precise (45% of their warnings on a fault line). The original LintQ detects 1, and our port gives identical results.
> - The static Qiskit front end now reads **78 of the 124** programs, 75 of them into a non-empty circuit.
> - **Bugs4Q is not what we need.** Most of its bugs are bugs *in Qiskit* or advanced misuse, not the mistakes students make; 9 of our 15 detections come from removed- or unknown-API checks; the beginner-like Stack Overflow bugs score 0 of 7.
> - **Decision:** keep Bugs4Q as a regression check and as the way to compare against LintQ, but do not optimize for it. Build a benchmark of student-style bugs instead (see [Next steps](#next-steps)); the team is choosing the bug classes.

---

### Contents

1. [The dataset](#the-dataset)
2. [How the benchmark works](#how-the-benchmark-works)
3. [Results](#results)
4. [Why Bugs4Q is not what we need](#why-bugs4q-is-not-what-we-need)
5. [What we changed because of it](#what-we-changed-because-of-it)
6. [Next steps](#next-steps)
7. [Reproducing](#reproducing)
8. [Limitations](#limitations)

---

## The dataset

[Bugs4Q](https://github.com/Z-928/Bugs4Q-NA) (Zhao, Zhao, Miao and Lan, "Bugs4Q: A Benchmark of Real Bugs for Quantum Programs", ASE 2021, [arXiv:2108.09744](https://arxiv.org/abs/2108.09744); Apache-2.0) collects real Qiskit bugs. Its README lists 62 Qiskit bugs in three tables, plus a few Cirq and Q# bugs we leave out because nothing here reads those languages.

| Source | Bugs | What they are |
|---|---|---|
| GitHub issues (Qiskit Terra, Qiskit, Aer) | 37 | Issues filed against Qiskit itself; many are bugs in the library or its transpiler, where the "fix" is a workaround |
| Stack Overflow | 7 | User questions |
| Quantum Computing Stack Exchange | 18 | User questions |

The programs are copied from commit `bb853b8` into `benchmarks/bugs4q/programs/` at their upstream paths, listed in `benchmarks/bugs4q/manifest.json`. `benchmarks/bugs4q/sync_upstream.py` rebuilds both from a Bugs4Q checkout; it corrects one upstream link (Terra #7032's "Fixed" link points at the buggy file).

## How the benchmark works

**Ground truth comes from the fix.** A bug's *fault lines* are the buggy program's code lines that the fix deletes or rewrites; comments, blank lines and re-indentation do not count. Of the 62 fixes, 47 are edits, 11 rewrite more than half the program (*rewrites*, reported apart because any warning lands on a changed line) and 4 only add code (*omissions*: the lines around the insertion stand in).

**Grading, per bug:**

| Term | Meaning |
|---|---|
| Warned | the selected rules report anything on the buggy program |
| Hit | a warning lands on a fault line |
| Detected | a hit whose rule fires less often on the fixed program, so the fix is what silenced it |
| Warnings on fixed programs | the fix resolved the bug, so most of these are false alarms |

**What gets graded** is whatever is selected under **Lint** on the slicer page; the Benchmark page uses the same selection. Linters are registered in `qslicer/lint/registry.py`, so a new linter or add-on is benchmarked with no other change. Each selected linter gets its own row, the selection gets a combined row, and every recorded external run gets a row (the original LintQ's is in `benchmarks/bugs4q/external/lintq-codeql.json`; others can be imported from SARIF).

**The linters:**

| Linter | Reads |
|---|---|
| Quick checks (`QS000`-`QS016`) | errors Python or Qiskit would raise: the Python syntax tree, Qiskit's own names and signatures, and what Qiskit rejects while the circuit is rebuilt |
| Dependence checks (`QD01`-`QD03`, `QD05`-`QD10`) | quantum mistakes in the circuit the static parser rebuilds, and its dependence graph |
| LintQ (`LQ01`-`LQ10`) | our reimplementation of LintQ's ten queries on the syntax tree |
| LintQ (original, CodeQL) | LintQ's own CodeQL queries, where CodeQL is installed |

The LintQ port gives exactly the original's 190 warnings on 239 test programs (LintQ's own tests, edge-case probes, our examples and all of Bugs4Q); `qslicer/lint/lintq/README.md` explains how.

## Results

### Current results (tool paper)

From the evaluation in our tool demonstration paper: QSlicer at commit `4a93bef` (2026-11-17), Bugs4Q at `bb853b8`, Qiskit 2.6.0, the **default rules** (quick checks and dependence checks; LintQ off), and nothing executed. 51 of the 62 bugs are not rewrites.

| Tool | Detected (of 62) | Not rewrites (of 51) | Warnings on buggy programs | On a fault line |
|---|---|---|---|---|
| Default rules combined | **20** | 12 | – | – |
| Quick checks | 12 | 6 | 145 | 32% |
| Dependence checks | 8 | 6 | 55 | 45% (36% outside rewrites) |
| LintQ (original, CodeQL, recorded) | 1 | 0 | 21 | 19% |

Half of the quick checks' detections are on rewrites, since many Bugs4Q programs use APIs that Qiskit has since removed. Most of the gain since the 2026-11-05 run below came from QS017, QD11 and QD12 and the front end reading more programs.

**Front-end coverage.** The Qiskit front end reads 78 of the 124 programs, 75 into a non-empty circuit. Of the other 46, 19 build no circuit the parser can find, 14 would fail when run or are not Python 3, and 13 use features it does not model yet.

**Slices.** On the 100 programs the front ends read into a circuit (the 25 examples bundled at that commit and 75 Bugs4Q programs), a backward slice from each of the 200 measurements keeps a median of 57% of the program (54% following qubit data alone), and all but six leave out part of the program. Eleven bugs are fixed by an edit, read by the front end, and have both a measurement and an instruction on a fault line. In five the fault is a measurement, which its own slice keeps trivially. In the other six, the smallest measurement slice containing a fault line keeps 42% to 100% of the program, 68% at the median. See [Quantum Slicing](Research/Quantum-Slicing).

### Earlier run: 2026-11-05, all three linters

Qiskit 2.6.0, all rules of the three built-in linters selected (`python benchmarks/run_benchmark.py --rules quick,dependence,lintq`), at commit `93320e3` on 2026-11-05. The static parser reads 50 of the 124 programs (48 before it followed `if __name__ == "__main__":` blocks; see below). Earlier results, under the rule codes in use at the time, are in [What we changed because of it](#what-we-changed-because-of-it).

| Tool | Detected (of 62) | Excluding rewrites | Hit | Programs warned | Warnings buggy / fixed | Warnings on a fault line |
|---|---|---|---|---|---|---|
| All rules combined | 15 | 9 | 29 | 54 | 192 / 168 | 30% |
| Quick checks | 11 | 6 | 21 | 48 | 140 / 126 | 30% |
| Dependence checks | 4 | 3 | 7 | 16 | 31 / 22 | 39% |
| LintQ (port) | 1 | 0 | 3 | 18 | 21 / 20 | 19% |
| LintQ (original) | 1 | 0 | 3 | 18 | 21 / 20 | 19% |

By source:

| Source | Bugs | Detected (combined) |
|---|---|---|
| GitHub issues | 37 | 5 |
| Stack Overflow | 7 | 0 |
| Stack Exchange | 18 | 10 |

What detected them. A bug can be detected by several rules, so the counts add up to more than 15.

| Rule | Bugs detected | Kind of bug |
|---|---|---|
| QS011 removed Qiskit API | 6 | the fix moved to a newer API (`iden` to `id`, `compile` to `transpile`, ...) |
| QS012 unknown Qiskit name | 3 | an import of a name Qiskit does not have |
| QS009 `execute()` removed | 2 | the same kind of migration |
| QS013 unknown Qiskit method or argument | 2 | a method or keyword the installed Qiskit lacks |
| QS000 syntax error | 2 | both are rewrites |
| QS001 no circuit | 1 | a rewrite |
| QD01 dead gate | 1 | Stack Exchange 5959 (Grover): gates on ancillas no measured bit depends on |
| QD02 measurement overwritten | 1 | Stack Exchange 6692: both measurements write one classical bit |
| QD05 control never set | 1 | Stack Exchange 18448 ("Initialization"): the fix adds the gate that prepares a control left at \|0⟩ |
| QD07 idle qubit | 1 | Stack Exchange 9871, a rewrite |
| LQ08 / LQ09 (LintQ) | 1 | Stack Exchange 9943, a rewrite |

The dependence checks have the highest warning precision of the three linters (39% of their warnings on a fault line). They are the only rules that found logic bugs.

## Why Bugs4Q is not what we need

Our goal is a tool that helps students debug the circuits they write. Bugs4Q measures something else:

1. **Most of its bugs are not student bugs.** 37 of the 62 are GitHub issues filed against Qiskit, many of them bugs in Qiskit or its transpiler, where the user's code was reasonable. Many of the rest are advanced usage: simulator options, noise models, plotting, pulse schedules. A linter for student circuits should not be expected to catch these.
2. **What it rewards is version migration.** 8 of our 13 detections come from "this API was removed" checks: the fix simply updated the program to newer Qiskit. That matters for students copying old tutorials, and we added a rule for it (QS011), but it says little about whether we help with wrong circuits.
3. **The bugs that look like student bugs are wrong-output bugs a pattern linter rarely sees.** A QFT with the wrong angles, reversed bit order, a missing initialization: legal programs that compute the wrong thing. The Stack Overflow bugs, the closest to beginners' questions, score 0 of 7.
4. **Old code is hard to read statically.** Bugs4Q targets Qiskit versions from 0.5 onwards. Our static parser models current Qiskit (2.6.0) and now reads 78 of the 124 programs (it read 47 when this page was first written); the rest build no circuit it can find, would fail when run, or use features it does not model yet.
5. **Ground truth is a diff.** The changed lines are not always the fault, and 11 fixes rewrite most of the program.

So the Bugs4Q numbers mostly tell us how much old-API code there is, not how good our checks are for students.

## What we changed because of it

* **QS011, removed Qiskit API:** one quick-check rule for methods, names and modules that Qiskit 2.6.0 no longer has (`u1`/`u2`/`u3`, `cu1`, `cnot`, `toffoli`, `iden`, `bind_parameters`, `Aer`, `BasicAer`, `IBMQ`, `qiskit.extensions`, `qiskit.tools`, ...), each with its replacement. `c_if` and `execute` keep QS008 and QS009.
* **QS012, unknown Qiskit name:** added later, from the LLM-generated QuantumKatas bugs (the `qiskit-llm-bugs` harness), where models import names Qiskit never had (`CNOT`, `X` or `MCX` from `qiskit.circuit.library`, `AerSimulator` from `qiskit`). It looks every `from qiskit... import` up in the installed Qiskit and suggests the real name (`CXGate`, `XGate`, `from qiskit_aer import AerSimulator`). On that dataset it detects 21 of 104 bugs, never firing on a fixed program; on Bugs4Q it detects 3, all already caught by other rules, so the total stays 13 of 62.
* **QD04, Qiskit rejects an operation:** the static parser raises Qiskit's `CircuitError` where Qiskit would (a qubit index out of range, the same qubit twice, a gate given the wrong number of qubits), at the line inside a helper where it happens; this dependence check reports it. Only Qiskit's own errors count: the parser's `NameError`s and `TypeError`s also appear on fixed programs, where they come from what it cannot model.
* **QS013, unknown Qiskit method or argument:** `qc.clbit(0)` (`clbits`), `qc.mcx(..., control_state=1)` (`ctrl_state`), `IntegerComparator(ge=True)` (`geq`), looked up in the installed Qiskit on known circuits and imported Qiskit classes.
* **Fewer false alarms:** QS001 counts circuits a file loads or generates and functions that take one; QS005 accepts circuits whose state is read (Statevector, Operator, an Estimator, `get_statevector()`) or that go into a helper, unless they are also sampled; QS006 does not judge a circuit handed to a helper.
* **Scaffolding is not graded:** a dataset can mark lines it appended (`ignore_from_line`); the harness marks the test call it adds to each kata.

* **Rules reorganised (2026-10-29):** quick checks are now the errors Python or Qiskit would raise, and dependence checks the quantum-side mistakes, both on by default. QD04 became QS014; QS005, QS006 and QS010 moved to the rebuilt circuit as QD06 (no measurement), QD07 (idle qubit) and QD08 (cancelling pair); QS007 folded into QD02. The codes above and in the earlier results are the ones in use at the time. The freed codes were reused for newer quick checks: QS005 deprecated API, QS006 result discarded, QS007 unpacked list in a fixed-size gate, QS010 simulator result never saved. Afterwards, all rules: Bugs4Q 15 of 62, QuantumKatas LLM bugs 37 of 104.
* **More rules from the kata misses (2026-10-29):** quick checks QS005 (deprecated Qiskit API), QS006 (a returned circuit thrown away), QS007 (an unpacked list in a fixed-size gate), QS010 (`get_statevector()` with nothing saved) QS015 (a classical bit assumed on a circuit a function is given) and QS016 (counts read from a circuit that never measures); dependence checks QD09 (a condition no measurement sets) and QD10 (a gate with no effect on the state just prepared); QS004 and QS013 extended. Each was checked against the fixed programs and the 652 reference solutions before it went in. A second batch of LLM bugs (llama3.1:8b on the katas, qwen2.5-coder:7b on Qiskit HumanEval), graded as data the rules were not built from: 49 of 127 and 6 of 17 detected.

Their effect, all rules of the three linters selected:

| Dataset | Detected | Warnings buggy / fixed | Warnings on a fault line |
|---|---|---|---|
| QuantumKatas LLM bugs, before QS012 | 9 of 104 | 240 / 234 | 5% |
| QuantumKatas LLM bugs, with QS011-QS013 and QD04 | 37 of 104 | 66 / 6 | 97% |
| QuantumKatas LLM bugs, now | **47 of 104** | 81 / **4** | **96%** |
| Bugs4Q, before QS012 | 13 of 62 | 154 / 144 | 28% |
| Bugs4Q, with QS011-QS013 and QD04 | 13 of 62 | 182 / 156 | 30% |
| Bugs4Q, now | 15 of 62 | 192 / 168 | 30% |

The 57 kata bugs still missed are mostly wrong-logic bugs (`AssertionError`: the wrong gate, a wrong control, a missing step) that no rule can see without knowing what the circuit is for. Bugs4Q's count does not move because its remaining bugs are in Qiskit itself or need execution, as described above; its extra warnings are the new rules reporting old APIs that many Bugs4Q fixes still use.
* **`from qiskit import *`:** the static parser now treats a star-imported name it does not model (such as `transpile`) as an opaque value, as it already did for an explicit import, instead of failing. That took Bugs4Q coverage from 26 to 47 of 124 programs.
* **Following `main()` (2026-11-05):** the static parser now reads `if __name__ == "__main__":` blocks and takes `argparse` defaults, as a run with no arguments would. That took coverage from 48 to 50 of 124 programs. The two new programs add dependence warnings (29 / 18 to 31 / 22) but no detections, so precision moved from 41% to 39% for the dependence checks and from 31% to 30% overall.
* **QS017, QD11 and QD12 (2026-11-10):** a circuit changed after it was run, a quantum state read from a circuit that measures, and classical bits nothing writes. QD06 moved to the line where counts are read. Bugs4Q detections went from 15 to 19 with these.
* **`if_test` bodies and resets (2026-11-09):** the bodies of `if_test` and `switch` became their own nodes with control dependence, and an unconditional reset now cuts its wire, so QD01 also reports gates that only feed a reset. This is what lets QD01 point at the ancillas in the Grover bug (Stack Exchange 5959) walked through on [Quantum Slicing](Research/Quantum-Slicing).
* **Qiskit is frozen at 2.6.0**, pinned in `requirements.txt` with the Aer and QASM3-import versions it was tested with; a test fails if a different version is installed. Moving versions is a deliberate change (see the README's "Supported Qiskit version").

## Next steps

No published dataset of novice Qiskit mistakes was found. The closest work catalogues Qiskit bug patterns in general ([Zhao, Zhao and Ma, Q-SE 2021](https://arxiv.org/abs/2103.09069)). The recommendation, in order:

1. **A seeded-bug benchmark of student-style mistakes.** Take correct teaching programs (our 22 examples, course material whose license allows it, and the Qiskit HumanEval reference solutions from step 2), insert one mistake per copy, and record the line. Candidate classes: wrong qubit index, control and target swapped, missing Hadamard, two measurements into one bit, no measurement, a gate after measurement, degrees instead of radians, a register one qubit short, measuring into the wrong classical bit. The mutated line is the ground truth, so the existing grading and Benchmark page work unchanged, and the original programs give a false-alarm rate. Existing mutation tools ([Muskit](https://github.com/EnautMendi/Muskit), [QMutPy](https://conf.researchr.org/details/issta-2022/issta-2022-tool-demonstrations/9/QMutPy-A-Mutation-Testing-Tool-for-Quantum-Algorithms-Applications-in-Qiskit)) mutate gates generically, and Muskit cannot handle programs with functions; our own generator would let us choose the classes. **Check each mutant by running it:** simulate the mutant and its original on Aer and compare the output distributions. That drops mutants that change nothing (control and target swapped on a symmetric gate such as `cz`, an edit to a gate no measurement depends on) and labels each bug as changing the output or not, which also settles whether the benchmark counts bugs a linter cannot see. Nine classes, about 50 seeds and a few insertion points each give hundreds of bugs. The weakness is that the bugs are synthetic.
2. **LLM-written bugs from Qiskit HumanEval.** [Qiskit HumanEval](https://github.com/qiskit-community/qiskit-human-eval) ([arXiv:2406.14712](https://arxiv.org/abs/2406.14712)) has 151 Qiskit tasks (Apache-2.0, Qiskit 2.4.2 as of commit `555f329`), each with a reference solution and a `check(candidate)` test that runs locally on Aer except for 8 tasks that need IBM Quantum credentials. Have a few LLMs solve the tasks, keep the attempts that fail the tests, and pair each with a minimal fix. Students write much of their code with LLMs, so these mistakes are realistic (invented methods, removed APIs, reversed bit order), and the tests prove the program is wrong, which a Bugs4Q diff cannot. What we found looking into it:
   * **Yield:** recent general models pass 50-70% ([arXiv:2603.22184](https://arxiv.org/abs/2603.22184)), so each model gives roughly 45-75 failing attempts. No model outputs are published, so we must generate them.
   * **Fit:** about half the tasks build circuits (Bell, GHZ, W, QFT, Deutsch-Jozsa, teleportation, ...); the rest are API questions (transpiler passes, `quantum_info`, serialization, runtime) that a student-circuit linter should not be graded on.
   * **Format:** every solution is a function that is never called, so our static parser reads none of them as they are. Appending a call reads 25 of the 151 (the circuit tasks whose function takes no arguments); the others need arguments, which could be taken from the calls in each task's test.
   * **Fixes:** many failures are import or API errors, or a different algorithm altogether, so the diff against the reference solution is often a rewrite. A minimal fix (by hand, or by an LLM told to change as little as possible, accepted only if the tests pass) gives usable fault lines.
   * **False alarms:** on the 151 correct reference solutions, all rules combined warn on 132, mostly QS001 "No circuit" and QS005 "No measurement" on functions that return an unmeasured circuit. That is a false-alarm check on its own, and shows the quick checks assume script-style code.
   * **Related:** [Qiskit QuantumKatas](https://github.com/qiskit-community/Qiskit-QuantumKatas) ([arXiv:2605.27210](https://arxiv.org/abs/2605.27210)) has 350 tasks with tests, adapted from Microsoft's teaching katas, so closer to course exercises, but it is CC BY-NC-SA.
3. **More Stack Exchange bugs.** Bugs4Q's 18 Quantum Computing Stack Exchange bugs were our best source (8 detected), and the site has thousands of `qiskit` questions. Query the [Stack Exchange Data Explorer](https://data.stackexchange.com/quantumcomputing) or the data dump for questions with code, an accepted answer with code, and wording such as "wrong result" or "expected ... but got"; the asker's code is the buggy program and the answer's is the fix. Each needs reading to keep the circuit-logic bugs and to make the snippets runnable. Posts are CC BY-SA, so each manifest entry needs attribution.
4. **Real student bugs from the course**, with the instructor's agreement and students' consent (we are considering working with the instructors of QTM 161, Miami's introductory quantum computing course): an opt-in "save as bug report" button on the slicer that stores a student's buggy and later fixed versions, in the format the benchmark already takes. If the course uses an autograder (Gradescope, GitHub Classroom), each student's failing submissions followed by a passing one are already buggy and fixed pairs judged by tests, which would give far more bugs than the button; that needs anonymisation and probably ethics approval as well.
5. **Keep the useful part of Bugs4Q:** report the Stack Overflow and Stack Exchange bugs (25) apart from the GitHub issues.
6. **Public notebooks and coursework repositories.** Qiskit notebooks on GitHub (summer schools, the IBM Quantum Challenge, course homework) saved with a traceback in a cell's output give crash bugs; small repositories where a commit such as "fix measurement" changes the circuit give wrong-output bugs. The data is noisy, and only permissively licensed repositories can be used.
7. **A false-alarm check on real code:** LintQ's authors published their evaluation dataset of real Qiskit programs; without bug labels it cannot score detection, but it shows how noisy each rule is.
8. **Rule ideas:** the bug patterns above and the detectors of [QChecker](https://arxiv.org/abs/2304.04387) (a static checker from the Bugs4Q group).

Every source above produces buggy and fixed programs, so the grading applies unchanged: each new source is a folder beside `benchmarks/bugs4q/` with its own `manifest.json`, and appears on the Benchmark page and in `benchmarks/run_benchmark.py --manifest` (see `benchmarks/README.md`).

Open questions for the team: which mistakes students actually make in our course (asking the TAs for the 5-10 mistakes they see most in office hours and grading would answer this and fix the classes for step 1); whether the benchmark should include bugs we know a linter cannot catch (to keep scores honest); how many examples per class; and whether the course can collect real bug reports.

## Reproducing

```bash
python benchmarks/run_benchmark.py                                # the default rules
python benchmarks/run_benchmark.py --rules quick,dependence,lintq # the table above
python benchmarks/run_benchmark.py --list-rules
python benchmarks/run_benchmark.py --json report.json             # the full report
python benchmarks/run_benchmark.py --import-sarif results.sarif --tool mytool  # another tool
```

The same runs from the **Benchmark** page of the web app, where each bug opens to show both programs with the fault lines highlighted and every warning inline, and links open either program in the slicer. Re-recording the original LintQ needs CodeQL: `python tests/lintq/record_reference.py` (see `qslicer/lint/lintq/README.md`).

## Limitations

* **Detection is automatic.** "A warning on a fault line that the fix silences" stands in for reading each warning; the per-bug table on the Benchmark page shows every warning so it can be checked by hand.
* **One snapshot:** Bugs4Q at `bb853b8`, Qiskit 2.6.0, LintQ at `481ca24` with CodeQL 2.11.2. The current results are at QSlicer commit `4a93bef`; later commits have not been re-run.
* **Static reading of old code:** programs written for removed APIs are read as far as the static parser can; a real run on Qiskit 2.6.0 would fail on many of them.

Related: the repository's `README.md` ("Linters and the Bugs4Q benchmark"), `benchmarks/bugs4q/README.md`, `qslicer/lint/lintq/README.md`.
