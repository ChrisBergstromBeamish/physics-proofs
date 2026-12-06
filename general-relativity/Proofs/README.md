# Proofs: the physics proofs

The Lean files: [lean-proofs/general-relativity/Proofs/](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity/Proofs/)

| Physics proofs | State | General proofs on the page |
|---|---|---|
| [AnyClock.md](AnyClock.md) | GENERAL | 4 |
| [ConservationGeneral.md](ConservationGeneral.md) | GENERAL | 8 |
| [BianchiGeneral.md](BianchiGeneral.md) | GENERAL | 4 |
| [ConservationDoesNotImplyEinstein.md](ConservationDoesNotImplyEinstein.md) | MOVED: [the general proofs](ConservationDoesNotImplyEinstein.md) | — |
| [EinsteinCorrected.md](EinsteinCorrected.md) | MOVED: [the general proofs](EinsteinCorrected.md) | — |
| [GRConservation.md](GRConservation.md) | MOVED: [the general proofs](GRConservation.md) | — |
| [GRConservationLong.md](GRConservationLong.md) | MOVED: [the general proofs](GRConservationLong.md) | — |
| [GRConservationQuadrupole.md](GRConservationQuadrupole.md) | MOVED: [the general proofs](GRConservationQuadrupole.md) | — |

Each moved page explained Lean results that hold only for a specific case. It keeps its address and holds a table that links every old result to its general proof, or to the general proof to come. The links will be fixed for good in an audit after all the pages are built.

Folders: [General](General) (the general proofs: 132 physics proofs in 20 pages), [Instances](Instances) (the instances: 32 worked examples in 7 pages), [FieldEquations](FieldEquations), [HiddenStaticConstant](HiddenStaticConstant).

These physics proofs are NOT load bearing. The Lean proofs carry every result.

## Requirements, in this folder

A physics proof is written only for a Lean proof in the smallest set of proofs that carries the documents, and it is as general as its Lean proof. It carries no worked examples.

THE NUMBER TEST (the author, 3 December 2026): "We CANNOT use a number. If we are using a number, then the work is not in the general sense." A statement or a step that uses a number is not general: one body, two bodies, one clock, one place, a power n = 1, a value such as r = 12L/7, the measured values of a chosen object. Write N bodies, N places, N clocks, every n, every r. One is allowed where it represents N point masses as one point mass (the author, 3 December 2026); a conversion to one observer's units stays as written. What passes the number test, and what never does (the author, 3 December 2026). It passes: a conversion to one observer's units; one point mass that represents N point masses; a number the mathematics produces (the 2 in L = 2G𝓜/C², an exponent, a factor ½); the number of continuous derivatives a statement needs; one time coordinate and three distance coordinates, a specific case the author allows ("we can have only one time coordinate and three distance coordinates"; Dimensions_Sketch.html shows the results for any number of distance coordinates); a number inside a transitive argument, "if and only iff it is required for the transitive argument", with the transitive argument made explicit and obvious; a specific case "if, and only if it shows that a specific use case that is commonly referenced in textbooks is invalid and names the general case that must be solved instead AND points to the general case"; labels (section numbers, dates, line numbers, names such as O1 and G3). It never passes: an approximation. "First order" and "second order" imply approximations; they are replaced by the general calculation, and flagged as probably an unnecessary argument about a specific case.

The full requirements, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](../../REQUIREMENTS.md).
