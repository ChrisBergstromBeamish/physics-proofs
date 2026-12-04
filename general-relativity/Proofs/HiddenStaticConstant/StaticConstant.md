# Physics proofs for `StaticConstant.lean`

This page explained Lean results that hold only for a specific case: the chosen clock 1 − L/(2r) that the fixed number 𝓜 gives around a centre, compared on the region r > L named by L (there is no difference between inside and outside L), and numbers at a chosen distance. Every proof here must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."), so the page has moved.

| Old result | Why it is not general | The general proof |
|---|---|---|
| `static_constant_clock` | The chosen clock 1 − L/(2r) around a centre | The fixed number 𝓜 in every observer's law fails wherever a force acts, for any arrangement at every moment: [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206), [`static_conserved_law_gives_no_acceleration`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L278) |
| `static_constant_count_in_A` | The chosen clock around a centre | f · 𝓜 < 𝓜 wherever f < 1, and f < 1 along any path out to infinite distance on which the holding acceleration is positive: [`clock_lt_one_of_g_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L103); [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206) |
| `static_constant_missing_share` | General (algebra at any place where f ≠ 0); it moved with this page | [`static_constant_missing_share`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean#L79) |
| `static_constant_clock_differs` | Chosen clocks; the region r > L | [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206); the clock rate at every place for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `static_constant_instance` | TOY: numbers at a chosen distance | [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206) |

The links on this page will be fixed for good in an audit after all the pages are built.
