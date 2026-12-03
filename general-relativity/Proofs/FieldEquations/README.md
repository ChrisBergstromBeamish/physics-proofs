# FieldEquations: the physics proofs

The Lean files: [lean-proofs/general-relativity/Proofs/FieldEquations](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity/Proofs/FieldEquations)

| Physics proofs | State | The Lean file | General proofs on the page |
|---|---|---|---|
| [SameClock.md](SameClock.md) | GENERAL | [SameClock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean) | `clock_ratio_eq_fdr_integral`, `same_clock_iff_fdr_integral_zero` |
| [TwoBodyCount.md](TwoBodyCount.md) | MOVED: [the general proofs](TwoBodyCount.md) | — | — |

A moved page explained Lean results that hold only for a specific case. It keeps its address and holds a table that links every old result to its general proof, or to the general proof to come. The links will be fixed for good in an audit after all the pages are built.

These physics proofs are NOT load bearing. The Lean proofs carry every result.

## Requirements, in this folder

A physics proof is written only for a Lean proof in the smallest set of proofs that carries the documents, and it is as general as its Lean proof. It carries no worked examples.

THE NUMBER TEST (the author, 3 December 2026): "We CANNOT use a number. If we are using a number, then the work is not in the general sense." A statement or a step that uses a number is not general: one body, two bodies, one clock, one place, a power n = 1, a value such as r = 12L/7, the measured values of a chosen object. Write N bodies, N places, N clocks, every n, every r. One is allowed where it represents N point masses as one point mass (the author, 3 December 2026); a conversion to one observer's units stays as written. What passes the number test, and what never does (the author, 3 December 2026). It passes: a conversion to one observer's units; one point mass that represents N point masses; a number the mathematics produces (the 2 in L = 2G𝓜/C², an exponent, a factor ½); the number of continuous derivatives a statement needs; one time coordinate and three distance coordinates, a specific case the author allows ("we can have only one time coordinate and three distance coordinates"; Dimensions_Sketch.html shows the results for any number of distance coordinates); a number inside a transitive argument, "if and only iff it is required for the transitive argument", with the transitive argument made explicit and obvious; a specific case "if, and only if it shows that a specific use case that is commonly referenced in textbooks is invalid and names the general case that must be solved instead AND points to the general case"; labels (section numbers, dates, line numbers, names such as O1 and G3). It never passes: an approximation. "First order" and "second order" imply approximations; they are replaced by the general calculation, and flagged as probably an unnecessary argument about a specific case.

The full requirements, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](../../../REQUIREMENTS.md).
