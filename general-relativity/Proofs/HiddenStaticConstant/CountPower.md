# Physics proofs for `CountPower.lean`

This page explained Lean results that hold only for a specific case: a chosen family of laws (each holding 𝓜/fⁿ) and chosen powers, around a centre, at the surface of a round body, with the measured values of a chosen object, and on regions named by L (there is no difference between inside and outside L). Every proof here must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."), so the page has moved.

| Old result | Why it is not general | The general proof |
|---|---|---|
| `powClock_admissible` | A "does not imply" carried by a round, still arrangement around a centre; a region named by L | The general counterexample, a whole class: Lean proof to come: [Proofs/General/DoesNotImply.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean) |
| `power_law_clock` | A chosen family of laws around a centre | The clock rate at every place for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `countCloses_power_iff` | A chosen family of laws; the places r > r₀ along a radius | [`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L158) with m = 𝓜/fⁿ: conserved exactly where fⁿ = f, for any arrangement at every moment |
| `own_readings_iff` | A chosen family of laws; the law around a centre | The law of gravity each observer writes with that observer's own readings, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |
| `update_power_forces_one` | A chosen family of laws; the places r > r₀ along a radius | The update at every step of any motion, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |
| `surface_clock_zero` | A chosen power | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `surface_clock_one` | A chosen power | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `surface_clock_two` | A chosen power | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `surface_clock_difference` | Chosen powers | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `neutron_star_surface` | TOY: the measured values of a chosen object, with chosen powers | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `surfaceClock_strictAnti` | A chosen family of laws | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `redshift_fixes_power` | A chosen family of laws; the surface of a round body | How an observation, such as a line from a surface, tells which amount a law holds, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |

The links on this page will be fixed for good in an audit after all the pages are built.
