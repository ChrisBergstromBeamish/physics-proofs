# Physics proofs for `GRConservationQuadrupole.lean`

This page explained Lean results that hold only for a specific case: point amounts rather than N bodies of arbitrary shape, a lone body, a chosen clock, the law tested along a chosen ray, and a body's move taken in a series cut short, which is not exact. Every proof here must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."), so the page has moved.

| Old result | Why it is not general | The general proof |
|---|---|---|
| `dipole_is_first_order_move` | A lone body taken as a point amount; its move in a series cut short | General relativity's test by closed surfaces does not give conservation, for N bodies of arbitrary shape, exactly: Lean proof to come: [Proofs/General/DoesNotImply.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean) |
| `quadrupole_no_first_order_move` | A lone body's term; a series cut short | Lean proof to come: [Proofs/General/DoesNotImply.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean) |
| `closed_surface_test_passes_quadrupole_one_body` | A lone body; a chosen clock; the law tested along a chosen ray | Lean proof to come: [Proofs/General/DoesNotImply.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean) |

The links on this page will be fixed for good in an audit after all the pages are built.
