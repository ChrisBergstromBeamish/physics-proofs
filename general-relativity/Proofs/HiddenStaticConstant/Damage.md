# Physics proofs for `Damage.lean`

This page explained Lean results that hold only for a specific case: bodies fixed in number, point amounts at chosen places in a plane, and series cut short, which are not exact. Every proof here must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."), so the page has moved.

| Old result | Why it is not general | The general proof |
|---|---|---|
| `deficits_add_vs_rates_multiply` | Bodies fixed in number | Every potential energy of N bodies once, exactly: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |
| `potential_energy_counted_once` | Bodies fixed in number, with their potential energy | Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |
| `potential_energy_twice` | Bodies fixed in number; a series cut short | Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |
| `place_of_potential_energy` | Point amounts fixed in number; a bound set by a series cut short | Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |
| `fdr_redshift_higher` | Bodies fixed in number | The clock rate from f · dr at every place for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `two_body_instances` | TOY: chosen numbers | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `pairForce_antisymm` | Point amounts in a plane, taken by pairs | Forces at a moment, and momentum, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean) |
| `forces_at_one_moment_add_to_zero` | A chosen arrangement of point amounts in a plane | Lean proof to come: [Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean) |
| `three_point_forces_add_to_zero` | Point amounts fixed in number, in a plane | Lean proof to come: [Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean) |
| `delayed_force_changes_momentum` | A "does not imply" carried by a chosen arrangement of point amounts in a plane | The general counterexample, a whole class: Lean proof to come: [Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean) |
| `delayed_force_with_potential_energy_point` | A chosen arrangement of point amounts in a plane | Lean proof to come: [Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean) |

The links on this page will be fixed for good in an audit after all the pages are built.
