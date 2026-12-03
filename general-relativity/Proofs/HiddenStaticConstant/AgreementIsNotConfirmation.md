# Physics proofs for `AgreementIsNotConfirmation.lean`

This page explained Lean results that hold only for a specific case: Schwarzschild's solution around a centre, on the region r > L named by L (there is no difference between inside and outside L). It is a TEXTBOOK CASE, and the page did not name the general case or point to it. Every proof here must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."), so the page has moved.

| Old result | Why it is not general | The general proof |
|---|---|---|
| `schwarzschild_holding_acceleration_carries_function` | TEXTBOOK CASE: Schwarzschild's solution on the region r > L; the page named no general case | The general case: every observer's law holding 𝓜/f conserves the amount of energy, for any arrangement at every moment: [`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L158) |
| `schwarzschild_violates_static_constant` | TEXTBOOK CASE: Schwarzschild's solution on the region r > L; the page named no general case | The general case: the fixed number 𝓜 in every observer's law fails wherever a force acts, for any arrangement at every moment: [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L192), [`static_conserved_law_gives_no_acceleration`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L264) |

The links on this page will be fixed for good in an audit after all the pages are built.
