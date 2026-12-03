# Physics proofs for `GRConservationQuadrupole.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/GRConservationQuadrupole.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationQuadrupole.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `dipole_is_first_order_move`

Lean proof: [line 589](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationQuadrupole.lean#L589)

**What it proves.** Take the clock of one body, 1 − L/|y − q| with the body at q, and move the body from p along the first axis of the grid. The first-order change of the clock at a place y, for the move v = −(ε/L) e₁, is the dipole term ε (y − p)₁/|y − p|³.

**Symbols.**
- y, p: a place and the place of the body, in a flat grid of three coordinates. |y − p|: the distance between them in the grid. (y − p)₁: the first coordinate of y − p.
- L: the amount of energy of the body, written as a length. In this proof it is any real number that is not zero.
- ε: the strength of the dipole term. Any real number.
- e₁: the unit step along the first axis. v: a move of the body. s: the share of the move that is made; the body is at p + s v.
- v · (y − p) = Σᵢ vᵢ (y − p)ᵢ.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | L ≠ 0 | hypothesis `hL` |
| G2 | y ≠ p | hypothesis `hy` |
| G3 | \|y − p\| = √(Σⱼ (y − p)ⱼ²) | `gridDist` |
| G4 | The dipole term: ε (y − p)₁/\|y − p\|³ | `dipole` |
| G5 | The move: v = −(ε/L) e₁ | `Pi.single 0 (-(ε / L))` |

**Derivation.**

1. For the move G5, v · (y − p) = −(ε/L)(y − p)₁. With G1 (`dipole_eq_first_order_move`): &nbsp; −L (v · (y − p))/|y − p|³ = ε (y − p)₁/|y − p|³, the dipole term.
2. For any move v (`hasDerivAt_moved_body`), write D(s) = |y − p − s v|. Then D(s)² = Σⱼ (yⱼ − pⱼ − s vⱼ)², and at s = 0: &nbsp; d(D²)/ds = −2 v · (y − p).
3. D(0) = |y − p| is not zero (G2), so at s = 0: &nbsp; dD/ds = −v · (y − p)/|y − p|.
4. So at s = 0: &nbsp; d(1 − L/D)/ds = L (dD/ds)/D² = −L (v · (y − p))/|y − p|³.
5. Steps 1 and 4 together: for the move G5 the change of step 4 is the dipole term.

**Result.** With v = −(ε/L) e₁, the derivative in s at s = 0 of 1 − L/|y − (p + s v)| is ε (y − p)₁/|y − p|³. ∎

**What it means.** To first order, a one-body clock with the dipole term added is the clock of the same body moved by −ε/L along the first axis.

---

## `quadrupole_no_first_order_move`

Lean proof: [line 602](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationQuadrupole.lean#L602)

**What it proves.** The quadrupole term ε (3 (y − p)₁² − |y − p|²)/|y − p|⁵ is not of the form k (v · (y − p))/|y − p|³ at every place y ≠ p, for any v and any number k. That form is the first-order change of a one-body clock when the body is moved.

**Symbols.**
- y, p: a place and the place of the body, in a flat grid of three coordinates. |y − p|: the distance between them in the grid. (y − p)₁: the first coordinate of y − p.
- ε: the strength of the quadrupole term.
- e₁: the unit step along the first axis. v: a move of the body, with first coordinate v₁. k: a real number.
- v · (y − p) = Σᵢ vᵢ (y − p)ᵢ.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | ε ≠ 0 | hypothesis `hε` |
| G2 | \|y − p\| = √(Σⱼ (y − p)ⱼ²) | `gridDist` |
| G3 | The quadrupole term: ε (3 (y − p)₁² − \|y − p\|²)/\|y − p\|⁵ | `quadrupole` |

**Derivation.**

1. Suppose there are v and k with &nbsp; ε (3 (y − p)₁² − |y − p|²)/|y − p|⁵ = k (v · (y − p))/|y − p|³ at every y ≠ p.
2. At y = p + e₁: |y − p| = 1 (`gridDist_ray`) and (y − p)₁ = 1, so the left side is ε (3 − 1) = 2ε (`quadrupole_ray_ne`); and v · (y − p) = v₁ (`ray_dot`). So &nbsp; 2ε = k v₁.
3. At y = p − e₁: |y − p| = 1 and (y − p)₁ = −1, so the left side is again 2ε; and v · (y − p) = −v₁. So &nbsp; 2ε = −k v₁.
4. Add steps 2 and 3: 4ε = 0, so ε = 0, against G1.

**Result.** There are no v and no real k with ε (3 (y − p)₁² − |y − p|²)/|y − p|⁵ = k (v · (y − p))/|y − p|³ at every y ≠ p. ∎

**What it means.** The first-order change of a one-body clock when the body is moved by v has the form k (v · (y − p))/|y − p|³, with k = −L (`hasDerivAt_moved_body`). The quadrupole term has that form for no move: no move of the body gives it at first order.

---

## `closed_surface_test_passes_quadrupole_one_body`

Lean proof: [line 933](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationQuadrupole.lean#L933)

**What it proves.** Around one body, add a point quadrupole to the f · dr clock. The local form of general relativity's closed-surface test passes this clock, with the same total at infinite distance. The law of gravity with the amount of energy that each observer reads does not hold for it, and it is not the clock of one body of any amount of energy at any place.

**Symbols.**
- x, y: places in a flat grid of three coordinates. p: the place of the body. |y − p|: the distance in the grid. (y − p)₁: the first coordinate of y − p. e₁: the unit step along the first axis.
- M: the amount of energy of the body (as E/C²). G: Newton's constant. C: the speed of light. L = 2GM/C².
- ε: the strength of the quadrupole term.
- F_q: the clock with the quadrupole term, as a squared clock rate. √F_q: its clock rate. F = 1 − L/|y − p|: the f · dr clock of the body.
- ∇², ∇: the Laplacian and the gradient in the grid. Δ_h: the Laplacian on the rulers of observers on platforms.
- g_hold: a holding acceleration. T: a distance along the ray. t: the distance from the body along the ray.
- v, k: a move of the body and a real number, as in the section above. L′, p′: any other amount, as a length, and any other place.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hc` |
| G2 | ε ≠ 0 | hypothesis `hε` |
| G3 | G and M are any real numbers, and p is any place of the grid; L = 2GM/C² | `G`, `M`, `p` |
| G4 | \|y − p\| = √(Σⱼ (y − p)ⱼ²) | `gridDist` |
| G5 | The clock: F_q(y) = 1 − L/\|y − p\| + ε (3 (y − p)₁² − \|y − p\|²)/\|y − p\|⁵ | `quadrupole`; the statement writes the clock out |
| G6 | ∇²F = Σᵢ ∂ᵢ∂ᵢF in the grid | `lap3` |
| G7 | The limit \|x\| → ∞: x leaves every bounded part of the grid | `cocompact` |
| G8 | The law of gravity with the amount of energy that each observer reads, on the ray beyond T, for a clock rate f and a holding acceleration g_hold. Three conditions: (i) ∇f = g_hold/C² at every place y = p + t e₁ with t > T; (ii) g_hold = (1/f)(GM/\|y − p\|³)(y − p) at every such place; (iii) f(x) → 1 in the limit \|x\| → ∞ | `AmountLawOnRayOne`, `ray` |
| G9 | The rulers of observers on platforms, for a clock F: along the unit direction n of ∇F a grid step dx reads dx/√F, and across it the grid's own length. Their matrix: h = 1 + (1/F − 1) n nᵀ | `heldRulers` |
| G10 | On those rulers: Δ_h φ = (1/√det h) Σᵢ ∂ᵢ(√det h · (h⁻¹∇φ)ᵢ) | `lapBeltrami` |
| G11 | The gradient of F_q: ∂ⱼF_q = L (y − p)ⱼ/\|y − p\|³ + ε (6 δⱼ (y − p)₁/\|y − p\|⁵ − 15 (y − p)₁² (y − p)ⱼ/\|y − p\|⁷ + 3 (y − p)ⱼ/\|y − p\|⁵), with δⱼ = 1 for j = 1 and 0 otherwise. "∇F_q ≠ 0" stands for Σⱼ (∂ⱼF_q)² > 0 | `gradQuad` |

**Derivation.**

The Lean takes parts 1 to 6 from the theorem for any finite arrangement of bodies, `closed_surface_test_passes_quadrupole`, with one body in it (`quadClock_unit`, `quadGrad_unit` and `amountLawOnRayOne_iff` write its statements out for one body).

*Part 1: the test's local form in the grid (`lap3_quadClock`).*

1. Write u = x − p, w = u₁ and I = 1/|u|. For the one-body term, ∂ᵢ∂ᵢ(1/|u|) = −I³ + 3uᵢ²I⁵. Add the three, with Σᵢ uᵢ² = 1/I² (`lap3_pointSum`): &nbsp; −3I³ + 3I³ = 0.
2. The quadrupole term is ε (3w²I⁵ − I³). Along the grid line i, with δᵢ = 1 for i = 1 and 0 otherwise (`quadrupole_line_facts`): &nbsp; ∂ᵢ∂ᵢ = ε (6δᵢI⁵ − 60δᵢ w uᵢ I⁷ − 15w²I⁷ + 105w²uᵢ²I⁹ + 3I⁵ − 15uᵢ²I⁷).
3. Add the three, with Σᵢ uᵢ² = 1/I² and δ₁u₁ = w (`lap3_quadrupole`): &nbsp; ε ((6 + 9 − 15) I⁵ + (−60 − 45 + 105) w²I⁷) = 0.
4. So ∇²F_q = 0 at every place x ≠ p.

*Part 2: the total at infinite distance (`quadClock_far_total`).*

5. |x|/|x − p| → 1 in the limit |x| → ∞, so (`far_total`): &nbsp; |x| · L/|x − p| → L.
6. (y − p)₁² ≤ |y − p|², so the quadrupole term is at most 2|ε|/|y − p|³ in size (`abs_quadrupole_le`), and |x| times it tends to 0 (`far_quadrupole`).
7. |x|(1 − F_q) is the quantity of step 5 minus |x| times the quadrupole term: &nbsp; |x|(1 − F_q) → L.

*Part 3: the law of gravity with the amount each observer reads does not hold (`quadrupole_fails_amount_law_on_ray`).*

8. On the ray, at y = p + t e₁ with t > 0: |y − p| = t and (y − p)₁ = t, so (`quadrupole_ray`): &nbsp; F_q = 1 − L/t + 2ε/t³.
9. Suppose f = √F_q meets G8 for some T and some g_hold. For large t (beyond T, with t > 0 and F_q > 0 on the ray), (i) and then (ii) give: &nbsp; d(f²)/dt = 2f (∇f)₁ = (2f/C²)(g_hold)₁ = (2/C²)(GM/t³) t = L/t².
10. 1 − L/t has the same slope L/t². By (iii), f² → 1 along the ray, and 1 − L/t → 1 too. The same slope and the same limit (`eqOn_of_hasDerivAt_of_tendsto`): &nbsp; f² = 1 − L/t on the ray for large t.
11. But f² = F_q = 1 − L/t + 2ε/t³ (step 8). So 2ε/t³ = 0 and ε = 0, against G2.

*Part 4: no move of the body gives the quadrupole term at first order (`quadrupole_no_first_order_move`).*

12. The section above.

*Part 5: the law holds for the f · dr clock on the same ray (`fdr_passes_count_on_ray`).*

13. For F = 1 − L/|y − p| take T so large that F > 0 on the ray beyond T, and take g_hold = C²∇√F = C²∇F/(2√F).
14. (i): ∇√F = g_hold/C², because C ≠ 0 (G1). (ii): ∇F = L (y − p)/|y − p|³ = (2/C²)(GM/|y − p|³)(y − p), so g_hold = (1/√F)(GM/|y − p|³)(y − p). (iii): F → 1 in the limit |x| → ∞, so √F → 1.

*Part 6: the test's local form on the rulers of observers on platforms (`quad_held_lapBeltrami`).*

15. Take any clock F on an open set where F > 0 and ∇F ≠ 0, with f = √F. For the rulers G9, det h = 1/F and h⁻¹ = 1 + (F − 1) n nᵀ. ∇f = ∇F/(2f) points along n, so (`held_vector`): &nbsp; √det h · h⁻¹∇f = (1/f) · F ∇F/(2f) = ∇F/2.
16. Put that into G10 (`held_lapBeltrami`): &nbsp; Δ_h f = f · Σᵢ ∂ᵢ(∂ᵢF/2) = f · ½∇²F.
17. With part 1: Δ_h √F_q = 0 at every place of every open set off the body on which F_q > 0 and ∇F_q ≠ 0.

*Part 7: such a set exists and is not empty (`quad_one_body_held_region`).*

18. On the ray at t > 0 (`quad_one_body_ray_values`): &nbsp; F_q = (t³ − Lt² + 2ε)/t³ and ∂₁F_q = (Lt² − 6ε)/t⁴.
19. For t ≥ 1 + |L| + 2|ε|: t³ − Lt² + 2ε > 0, so F_q > 0. And Lt² ≠ 6ε for t = 1 + |L| + 2|ε| or for that t plus 1: if both were equal, L (2t + 1) = 0, so L = 0 and then ε = 0, against G2. At such a t, ∂₁F_q ≠ 0, so Σⱼ (∂ⱼF_q)² > 0 (`quad_one_body_held_place`).
20. F_q and Σⱼ (∂ⱼF_q)² are continuous off the body. So the places off the body where both are above zero form an open set, and the place of step 19 is in it (`exists_quad_held_region`).

*Part 8: it is the clock of no one body (`quad_one_body_ne_one_body`).*

21. Suppose F_q(y) = 1 − L′/|y − p′| at every y that is not p and not p′.
22. If p′ = p: at p + e₁, 1 − L + 2ε = 1 − L′; at p + 2e₁, 1 − L/2 + ε/4 = 1 − L′/2. The first gives L′ = L − 2ε and the second L′ = L − ε/2. So ε = 0, against G2.
23. If p′ ≠ p: write m = |p′ − p| > 0, and take the two places p + (p′ − p)/2 and p − (p′ − p)/2. Both are at the distance m/2 from p, and the quadrupole term is the same at both (`quadrupole_reflect`), so F_q is the same at both. The first is at the distance m/2 from p′ and the second at 3m/2. So L′/(m/2) = L′/(3m/2), which gives L′ = 0.
24. Then on the ray, at every t above |p′₁ − p₁| (such a place is not p′): 1 − L/t + 2ε/t³ = 1, that is Lt² = 2ε. Two different such t give L = 0, and then ε = 0, against G2.

**Result.** For C ≠ 0, ε ≠ 0, any G, M and p, with L = 2GM/C² and the clock F_q of G5:

1. ∇²F_q = 0 at every place x ≠ p;
2. |x|(1 − F_q(x)) → L in the limit |x| → ∞;
3. for every T and every g_hold, the three conditions of G8 do not all hold for the clock rate √F_q;
4. there are no v and no real k with ε (3 (y − p)₁² − |y − p|²)/|y − p|⁵ = k (v · (y − p))/|y − p|³ at every y ≠ p;
5. for some T and some g_hold, the three conditions of G8 hold for the clock rate √(1 − L/|y − p|);
6. Δ_h √F_q = 0 at every place of every open set W off the body on which F_q > 0 and ∇F_q ≠ 0;
7. there is an open set, not empty and off the body, on which F_q > 0 and ∇F_q ≠ 0;
8. for every L′ and every place p′: it is false that F_q(y) = 1 − L′/|y − p′| at every y that is not p and not p′. ∎

**What it means.** The local form of general relativity's closed-surface test, in the grid and on the observers' rulers, and the total at infinite distance, all pass a clock that is the clock of no one body, of any amount of energy at any place, and that no move of the body gives at first order. The law of gravity with the amount of energy that each observer reads does not hold for that clock, and it does hold for the f · dr clock. The premise of general relativity this bears on: that its closed-surface test, the total inside every closed surface, is the conservation of energy.
