# Physics proofs for `Schwarzschild.lean`

This page explained Lean results that hold only for a specific case: Schwarzschild's form continued inside L, a TEXTBOOK CASE confined to a region named by L, and numbers at a chosen place; the page did not name the general case or point to it (there is no difference between inside and outside L). Every proof here must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."), so the page has moved.

| Old result | Why it is not general | The general proof |
|---|---|---|
| `continued_no_frame_at_rest` | TEXTBOOK CASE: Schwarzschild's form continued inside L; the page named no general case | The general case, the clock rate at every place for N bodies of arbitrary shape, with no difference between inside and outside L: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `continued_conserved_e_is_momentum` | TEXTBOOK CASE: the same | The general case, the free motion of a body at every place: Lean proof to come: [Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean) |
| `continued_law_count` | TEXTBOOK CASE: the same | Lean proof to come: [Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean) |
| `continued_law_count_unit_ruler` | TEXTBOOK CASE: the same | Lean proof to come: [Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean) |
| `continued_count_not_constant_any_ruler` | TEXTBOOK CASE: the same | Lean proof to come: [Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean) |
| `one_scale_loophole` | General (algebra on readings, for any scale); it moved with this page | [`one_scale_loophole`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Schwarzschild.lean#L169) |
| `continued_instance` | TOY: numbers at a chosen place inside L | Lean proof to come: [Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean) |
| `schwarzschild_continuation_keeps_no_count` | TEXTBOOK CASE: the same | The general case, the free motion that keeps the amount of energy of every free body at every place: Lean proof to come: [Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean) |

The links on this page will be fixed for good in an audit after all the pages are built.
