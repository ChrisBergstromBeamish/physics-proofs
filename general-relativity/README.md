# General relativity: the physics proofs

The physics proofs for the Lean proofs in [lean-proofs/general-relativity](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity).

**These physics proofs are NOT load bearing.** The Lean proofs carry every result. Where a physics proof and its Lean proof differ, the Lean proof leads.

99 general physics proofs stand, in 21 pages. 13 pages explained Lean results that hold only for a specific case: they have moved. Each moved page keeps its address and holds a table that links every old result to its general proof, or to the general proof to come. Every Lean proof must be general (the author, 3 December 2026: "Every lean proof must prove that it is general.").

| Physics proofs | State | The Lean file |
|---|---|---|
| [Proofs/General/DoesNotImply.md](Proofs/General/DoesNotImply.md) | GENERAL | [Proofs/General/DoesNotImply.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean) |
| [Proofs/General/Members.md](Proofs/General/Members.md) | GENERAL | [Proofs/General/Members.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean) |
| [Proofs/General/Clock.md](Proofs/General/Clock.md) | GENERAL | [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| [Proofs/General/Source.md](Proofs/General/Source.md) | GENERAL | [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |
| [Proofs/General/Scale.md](Proofs/General/Scale.md) | GENERAL | [Proofs/General/Scale.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean) |
| [Proofs/General/Motion.md](Proofs/General/Motion.md) | GENERAL | [Proofs/General/Motion.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean) |
| [Proofs/General/Curvature.md](Proofs/General/Curvature.md) | GENERAL | [Proofs/General/Curvature.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean) |
| [Proofs/General/CurvatureAlongPaths.md](Proofs/General/CurvatureAlongPaths.md) | GENERAL | [Proofs/General/CurvatureAlongPaths.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CurvatureAlongPaths.lean) |
| [Proofs/General/FieldEquations.md](Proofs/General/FieldEquations.md) | GENERAL | [Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean) |
| [Proofs/General/Circumstances.md](Proofs/General/Circumstances.md) | GENERAL | [Proofs/General/Circumstances.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean) |
| [Proofs/General/CircumstancesCounterexamples.md](Proofs/General/CircumstancesCounterexamples.md) | GENERAL | [Proofs/General/CircumstancesCounterexamples.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean) |
| [Proofs/General/AtOnce.md](Proofs/General/AtOnce.md) | GENERAL | [Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean) |
| [Proofs/General/CausalBoundary.md](Proofs/General/CausalBoundary.md) | GENERAL | [Proofs/General/CausalBoundary.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean) |
| [Proofs/AnyClock.md](Proofs/AnyClock.md) | GENERAL | [Proofs/AnyClock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean) |
| [Proofs/ConservationGeneral.md](Proofs/ConservationGeneral.md) | GENERAL | [Proofs/ConservationGeneral.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean) |
| [Proofs/BianchiGeneral.md](Proofs/BianchiGeneral.md) | GENERAL | [Proofs/BianchiGeneral.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean) |
| [Proofs/FieldEquations/SameClock.md](Proofs/FieldEquations/SameClock.md) | GENERAL | [Proofs/FieldEquations/SameClock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean) |
| [Proofs/HiddenStaticConstant/Basic.md](Proofs/HiddenStaticConstant/Basic.md) | GENERAL; its sections on results for a specific case link the general proofs | [Proofs/HiddenStaticConstant/Basic.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean) |
| [Proofs/HiddenStaticConstant/CountFromConservation.md](Proofs/HiddenStaticConstant/CountFromConservation.md) | GENERAL; its sections on results for a specific case link the general proofs | [Proofs/HiddenStaticConstant/CountFromConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean) |
| [Proofs/HiddenStaticConstant/InverseSquare.md](Proofs/HiddenStaticConstant/InverseSquare.md) | GENERAL; its sections on results for a specific case link the general proofs | [Proofs/HiddenStaticConstant/InverseSquare.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean) |
| [Proofs/HiddenStaticConstant/WorkedFall.md](Proofs/HiddenStaticConstant/WorkedFall.md) | GENERAL; its section on a result for a specific case links the general proof; its worked fall stands in a box marked as a toy calculation, not load bearing | [Proofs/HiddenStaticConstant/WorkedFall.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean) |
| [Proofs/ConservationDoesNotImplyEinstein.md](Proofs/ConservationDoesNotImplyEinstein.md) | MOVED: [the general proofs](Proofs/ConservationDoesNotImplyEinstein.md) | — |
| [Proofs/EinsteinCorrected.md](Proofs/EinsteinCorrected.md) | MOVED: [the general proofs](Proofs/EinsteinCorrected.md) | — |
| [Proofs/FieldEquations/TwoBodyCount.md](Proofs/FieldEquations/TwoBodyCount.md) | MOVED: [the general proofs](Proofs/FieldEquations/TwoBodyCount.md) | — |
| [Proofs/GRConservation.md](Proofs/GRConservation.md) | MOVED: [the general proofs](Proofs/GRConservation.md) | — |
| [Proofs/GRConservationLong.md](Proofs/GRConservationLong.md) | MOVED: [the general proofs](Proofs/GRConservationLong.md) | — |
| [Proofs/GRConservationQuadrupole.md](Proofs/GRConservationQuadrupole.md) | MOVED: [the general proofs](Proofs/GRConservationQuadrupole.md) | — |
| [Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.md](Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.md) | MOVED: [the general proofs](Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.md) | — |
| [Proofs/HiddenStaticConstant/CountPower.md](Proofs/HiddenStaticConstant/CountPower.md) | MOVED: [the general proofs](Proofs/HiddenStaticConstant/CountPower.md) | — |
| [Proofs/HiddenStaticConstant/Damage.md](Proofs/HiddenStaticConstant/Damage.md) | MOVED: [the general proofs](Proofs/HiddenStaticConstant/Damage.md) | — |
| [Proofs/HiddenStaticConstant/FunctionPutBack.md](Proofs/HiddenStaticConstant/FunctionPutBack.md) | MOVED: [the general proofs](Proofs/HiddenStaticConstant/FunctionPutBack.md) | — |
| [Proofs/HiddenStaticConstant/Schwarzschild.md](Proofs/HiddenStaticConstant/Schwarzschild.md) | MOVED: [the general proofs](Proofs/HiddenStaticConstant/Schwarzschild.md) | — |
| [Proofs/HiddenStaticConstant/SchwarzschildRulers.md](Proofs/HiddenStaticConstant/SchwarzschildRulers.md) | MOVED: [the general proofs](Proofs/HiddenStaticConstant/SchwarzschildRulers.md) | — |
| [Proofs/HiddenStaticConstant/StaticConstant.md](Proofs/HiddenStaticConstant/StaticConstant.md) | MOVED: [the general proofs](Proofs/HiddenStaticConstant/StaticConstant.md) | — |

The links on the moved pages will be fixed for good in an audit after all the pages are built.

## Requirements, in this folder

A physics proof is written only for a Lean proof in the smallest set of proofs that carries the documents, and it is as general as its Lean proof. It carries no worked examples.

THE NUMBER TEST (the author, 3 December 2026): "We CANNOT use a number. If we are using a number, then the work is not in the general sense." A statement or a step that uses a number is not general: one body, two bodies, one clock, one place, a power n = 1, a value such as r = 12L/7, the measured values of a chosen object. Write N bodies, N places, N clocks, every n, every r. One is allowed where it represents N point masses as one point mass (the author, 3 December 2026); a conversion to one observer's units stays as written. What passes the number test, and what never does (the author, 3 December 2026). It passes: a conversion to one observer's units; one point mass that represents N point masses; a number the mathematics produces (the 2 in L = 2G𝓜/C², an exponent, a factor ½); the number of continuous derivatives a statement needs; one time coordinate and three distance coordinates, a specific case the author allows ("we can have only one time coordinate and three distance coordinates"; Dimensions_Sketch.html shows the results for any number of distance coordinates); a number inside a transitive argument, "if and only iff it is required for the transitive argument", with the transitive argument made explicit and obvious; a specific case "if, and only if it shows that a specific use case that is commonly referenced in textbooks is invalid and names the general case that must be solved instead AND points to the general case"; labels (section numbers, dates, line numbers, names such as O1 and G3). It never passes: an approximation. "First order" and "second order" imply approximations; they are replaced by the general calculation, and flagged as probably an unnecessary argument about a specific case.

The full requirements, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](../REQUIREMENTS.md).
