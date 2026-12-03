# General relativity: the physics proofs

The physics proofs for the Lean proofs in [lean-proofs/general-relativity](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity).

**These physics proofs are NOT load bearing.** The Lean proofs carry every result. Where a physics proof and its Lean proof differ, the Lean proof leads.

67 physics proofs are written so far, in 13 files.

| Physics proofs | The Lean file | Proofs written |
|---|---|---|
| [Proofs/FieldEquations/SameClock.md](Proofs/FieldEquations/SameClock.md) | [Proofs/FieldEquations/SameClock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean) | 2 |
| [Proofs/GRConservation.md](Proofs/GRConservation.md) | [Proofs/GRConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean) | 3 |
| [Proofs/GRConservationLong.md](Proofs/GRConservationLong.md) | [Proofs/GRConservationLong.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationLong.lean) | 4 |
| [Proofs/GRConservationQuadrupole.md](Proofs/GRConservationQuadrupole.md) | [Proofs/GRConservationQuadrupole.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationQuadrupole.lean) | 3 |
| [Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.md](Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.md) | [Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.lean) | 2 |
| [Proofs/HiddenStaticConstant/Basic.md](Proofs/HiddenStaticConstant/Basic.md) | [Proofs/HiddenStaticConstant/Basic.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean) | 13 |
| [Proofs/HiddenStaticConstant/CountFromConservation.md](Proofs/HiddenStaticConstant/CountFromConservation.md) | [Proofs/HiddenStaticConstant/CountFromConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean) | 3 |
| [Proofs/HiddenStaticConstant/CountPower.md](Proofs/HiddenStaticConstant/CountPower.md) | [Proofs/HiddenStaticConstant/CountPower.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean) | 12 |
| [Proofs/HiddenStaticConstant/FunctionPutBack.md](Proofs/HiddenStaticConstant/FunctionPutBack.md) | [Proofs/HiddenStaticConstant/FunctionPutBack.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean) | 4 |
| [Proofs/HiddenStaticConstant/InverseSquare.md](Proofs/HiddenStaticConstant/InverseSquare.md) | [Proofs/HiddenStaticConstant/InverseSquare.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean) | 9 |
| [Proofs/HiddenStaticConstant/SchwarzschildRulers.md](Proofs/HiddenStaticConstant/SchwarzschildRulers.md) | [Proofs/HiddenStaticConstant/SchwarzschildRulers.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/SchwarzschildRulers.lean) | 2 |
| [Proofs/HiddenStaticConstant/StaticConstant.md](Proofs/HiddenStaticConstant/StaticConstant.md) | [Proofs/HiddenStaticConstant/StaticConstant.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean) | 5 |
| [Proofs/HiddenStaticConstant/WorkedFall.md](Proofs/HiddenStaticConstant/WorkedFall.md) | [Proofs/HiddenStaticConstant/WorkedFall.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean) | 5 |

The other files are added as their physics proofs are written.

## Requirements, in this folder

A physics proof is written only for a Lean proof in the smallest set of proofs that carries the documents, and it is as general as its Lean proof. It carries no worked examples. The full requirements, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](../REQUIREMENTS.md).
