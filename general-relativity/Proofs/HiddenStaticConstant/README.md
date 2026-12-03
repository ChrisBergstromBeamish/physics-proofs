# HiddenStaticConstant: the physics proofs

The Lean files: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity/Proofs/HiddenStaticConstant)

| Physics proofs | The Lean file | Proofs written |
|---|---|---|
| [AgreementIsNotConfirmation.md](AgreementIsNotConfirmation.md) | [AgreementIsNotConfirmation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.lean) | `schwarzschild_holding_acceleration_carries_function`, `schwarzschild_violates_static_constant` |
| [Basic.md](Basic.md) | [Basic.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean) | `L_pos`, `toA_countRead`, `clockStep_of_logStep`, `count_fixes_clock_ratio`, `eqOn_of_hasDerivAt_of_tendsto`, `hasDerivAt_one_sub_div`, `hasDerivAt_staticClock`, `tendsto_staticClock`, `countCloses_iff_law_holds_countRead`, `countCloses_iff_weighing`, `countCloses_iff_counted_force_newton`, `count_closes_far_away`, `countCloses_not_forced` |
| [CountFromConservation.md](CountFromConservation.md) | [CountFromConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean) | `static_count_closes_only_without_gravity`, `not_updated_count_fails`, `function_keeps_count` |
| [CountPower.md](CountPower.md) | [CountPower.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean) | `powClock_admissible`, `power_law_clock`, `countCloses_power_iff`, `own_readings_iff`, `update_power_forces_one`, `surface_clock_zero`, `surface_clock_one`, `surface_clock_two`, `surface_clock_difference`, `neutron_star_surface`, `surfaceClock_strictAnti`, `redshift_fixes_power` |
| [FunctionPutBack.md](FunctionPutBack.md) | [FunctionPutBack.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean) | `hasDerivAt_fdrClock`, `tendsto_fdrClock`, `function_clock`, `function_counted_force_is_newton` |
| [InverseSquare.md](InverseSquare.md) | [InverseSquare.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean) | `shell_ring_sum`, `affine_of_shell_mean`, `inverse_square_from_premise1`, `inverse_square_law`, `shell_kernel`, `bodyDeficit_split`, `bodyDeficit_bounded`, `bodyDeficit_hasDerivAt`, `bodyForce_bound` |
| [SchwarzschildRulers.md](SchwarzschildRulers.md) | [SchwarzschildRulers.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/SchwarzschildRulers.lean) | `continued_no_ruler_two_bodies_two_places`, `continued_no_ruler_keeps_two_bodies` |
| [StaticConstant.md](StaticConstant.md) | [StaticConstant.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean) | `static_constant_clock`, `static_constant_count_in_A`, `static_constant_missing_share`, `static_constant_clock_differs`, `static_constant_instance` |
| [WorkedFall.md](WorkedFall.md) | [WorkedFall.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean) | `frozen_reading_breaks_count`, `compounded_reading_keeps_count`, `not_frozenReadingKeepsCount`, `fall_integral`, `worked_fall_instance` |

These physics proofs are NOT load bearing. The Lean proofs carry every result.

## Requirements, in this folder

A physics proof is written only for a Lean proof in the smallest set of proofs that carries the documents, and it is as general as its Lean proof. It carries no worked examples. The full requirements, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](../../../REQUIREMENTS.md).
