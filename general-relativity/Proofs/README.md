# Proofs: the physics proofs

The Lean files: [lean-proofs/general-relativity/Proofs/](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity/Proofs/)

| Physics proofs | The Lean file | Proofs written |
|---|---|---|
| [GRConservation.md](GRConservation.md) | [GRConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean) | `gr_conservation_holds_identically`, `gr_conservation_passes_where_count_breaks`, `gr_definition_of_conservation_incorrect` |
| [GRConservationLong.md](GRConservationLong.md) | [GRConservationLong.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationLong.lean) | `powClock_lt_one`, `gr_conservation_passes_for_every_power`, `gr_conservation_passes_where_count_is_long`, `gr_conservation_cannot_tell_short_exact_long` |
| [GRConservationQuadrupole.md](GRConservationQuadrupole.md) | [GRConservationQuadrupole.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationQuadrupole.lean) | `dipole_is_first_order_move`, `quadrupole_no_first_order_move`, `closed_surface_test_passes_quadrupole_one_body` |

Folders: [FieldEquations](FieldEquations), [HiddenStaticConstant](HiddenStaticConstant).

These physics proofs are NOT load bearing. The Lean proofs carry every result.

## Requirements, in this folder

A physics proof is written only for a Lean proof in the smallest set of proofs that carries the documents, and it is as general as its Lean proof. It carries no worked examples. The full requirements, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](../../REQUIREMENTS.md).
