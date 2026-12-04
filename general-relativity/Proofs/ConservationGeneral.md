# Physics proofs for `ConservationGeneral.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/ConservationGeneral.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `conservedOn_iff_law_holds_amountRead`

Lean proof: [line 172](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L172)

**What it proves.** For any arrangement, at every moment, on any set of moments and places: energy is conserved exactly when the law of gravity of every observer there holds the amount of energy 𝓜/f, the amount as that observer reads it.

**Symbols.**
- p = (T, x): a moment T and a place x of the grid of places.
- D: any set of moments and places.
- f(p): the clock rate at p, compared with the clock of the observer A at infinite distance.
- m(p): the amount of energy that the law of gravity of the observer at p holds, in that observer's units.
- 𝓜: the amount of energy in A's units (`S.M`).
- f(p) · m(p): the amount m(p) converted into A's units.
- `ConservedOn S f m D`: f(p) · m(p) = 𝓜 at every p in D. This is axiom A3, item 3: the definition of conservation.
- `amountRead S f p` = 𝓜/f(p): the amount of energy as the observer at p reads it.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | f(p) ≠ 0 at every p in D | hypothesis `hf` |

**Derivation.**

*Conserved, so every law holds 𝓜/f.*

1. Conservation on D: &nbsp; f(p) · m(p) = 𝓜 at every p in D.
2. f(p) ≠ 0 (G2), so divide by it: &nbsp; m(p) = 𝓜/f(p).

*Every law holds 𝓜/f, so conserved.*

3. Suppose m(p) = 𝓜/f(p) at every p in D.
4. f(p) ≠ 0 (G2): &nbsp; f(p) · (𝓜/f(p)) = 𝓜.

**Result.** `ConservedOn S f m D` ⟺ m(p) = 𝓜/f(p) at every p in D. ∎

**What it means.** Energy is conserved on any set of moments and places, in any arrangement, exactly when the law of gravity of every observer there holds the amount of energy as that observer reads it, 𝓜/f.

---

## `eventually_slice_mem`

Lean proof: [line 189](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L189)

A helper lemma, written as step 3 of [`static_conserved_only_without_gravity`](#static_conserved_only_without_gravity). For an open set D of moments and places and any p = (T, x) in D, the places y with (T, y) in D form a neighbourhood of x: the map y ↦ (T, y) is continuous, and D is a neighbourhood of p.

---

## `eventually_time_slice_mem`

Lean proof: [line 196](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L196)

A helper lemma, written as step 3 of [`static_conserved_spaceTime`](#static_conserved_spacetime). For an open set D of moments and places and any p = (T, x) in D, the moments t with (t, x) in D form a neighbourhood of T: the map t ↦ (t, x) is continuous, and D is a neighbourhood of p.

---

## `static_conserved_only_without_gravity`

Lean proof: [line 206](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206)

**What it proves.** With one fixed number 𝓜 in the law of every observer, the clock step and conservation together, on an open set of moments and places, every clock runs at A's rate and no force acts there.

**Symbols.**
- p = (T, x): a moment T and a place x of the grid of places.
- D: an open set of moments and places.
- f(p): the clock rate at p, compared with the clock of the observer A at infinite distance. No sign of f is assumed.
- g(p): the acceleration that holds an observer on a platform at p, as a linear map on directions: g(p)(v) is its part along the direction v.
- 𝓜: the amount of energy in A's units (`S.M`); here it is also the fixed number in every observer's law (`fun _ => S.M`).
- C: the speed of light (`S.c`).
- `ClockStepOn S f g D`: at every p = (T, x) in D, the clock rate at the moment T, as a function of the place, has the gradient g(p)/C² at x: ∇ₓf = g/C².
- `ConservedOn S f m D`: f(p) · m(p) = 𝓜 at every p in D (axiom A3, item 3).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | D is open | hypothesis `hD` |
| G3 | The clock step on D: ∇ₓf(T, ·) = g(p)/C² at every p = (T, x) in D | hypothesis `hstep` (`ClockStepOn S f g D`) |
| G4 | Conservation on D with the fixed number 𝓜 in every law: f(p) · 𝓜 = 𝓜 at every p in D | hypothesis `hcons` (`ConservedOn S f (fun _ => S.M) D`) |

**Derivation.**

*Part 1: the clock rate is 1.*

1. G4: &nbsp; f(p) · 𝓜 = 𝓜, so (f(p) − 1) · 𝓜 = 0.
2. 𝓜 > 0 (G1), so 𝓜 ≠ 0 and &nbsp; f(p) = 1 at every p in D.

*Part 2: no force acts.*

3. D is open (G2), so for p = (T, x) in D the places y with (T, y) in D form a neighbourhood of x (`eventually_slice_mem`).
4. Step 2 at each such (T, y): the function y ↦ f(T, y) equals 1 on a neighbourhood of x.
5. A function equal to a constant near x has the derivative zero at x, and a derivative is unique; with G3: &nbsp; g(p)/C² = 0.
6. C > 0 (G1), so 1/C² ≠ 0 and &nbsp; g(p) = 0.

**Result.** f(p) = 1 and g(p) = 0 at every p in D. ∎

**What it means.** A law of gravity that holds one fixed number 𝓜 for every observer conserves energy, with the clock step, on an open set of moments and places only where every clock runs at A's rate and no force acts. Wherever a force acts, one fixed number in every observer's law and conservation cannot both hold, in any arrangement and at every moment.

---

## `clockStepOn_of_spaceTime`

Lean proof: [line 229](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L229)

A helper lemma, written as step 1 of [`static_conserved_spaceTime`](#static_conserved_spacetime). If f has, at every p in D, a derivative in the moment and the place together, with the part τ(p) along the moment and the part g(p)/C² along the places, then the clock step ∇ₓf = g/C² holds on D (restrict the derivative to y ↦ (T, y)), and the derivative of t ↦ f(t, x) at T is τ(p) (restrict it to t ↦ (t, x)).

---

## `static_conserved_spaceTime`

Lean proof: [line 259](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L259)

**What it proves.** With one fixed number 𝓜 in the law of every observer, the clock step written in the moment and the place together, and conservation, on an open set of moments and places: every clock runs at A's rate, no force acts, and the clock rate does not change in time there.

**Symbols.**
- p = (T, x), D, f(p), g(p), 𝓜, C: as in [`static_conserved_only_without_gravity`](#static_conserved_only_without_gravity).
- τ(p): the derivative of the clock rate in time at p. No premise fixes it: it is any function.
- `ClockStepSpaceTime S f g τ D`: at every p in D, f has a derivative in the moment and the place together, with the part τ(p) along the moment and the gradient g(p)/C² along the places.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | D is open | hypothesis `hD` |
| G3 | The clock step in the moment and the place: at every p in D, df = τ(p) dT + (g(p)/C²) dx | hypothesis `hstep` (`ClockStepSpaceTime S f g τ D`) |
| G4 | Conservation on D with the fixed number 𝓜 in every law: f(p) · 𝓜 = 𝓜 at every p in D | hypothesis `hcons` |

**Derivation.**

1. Restrict the derivative of G3 to the places and to the moment (`clockStepOn_of_spaceTime`): &nbsp; ∇ₓf(T, ·) = g(p)/C² on D, and d/dt f(t, x) at t = T is τ(p).
2. Step 1, G2 and G4, by [`static_conserved_only_without_gravity`](#static_conserved_only_without_gravity): &nbsp; f(p) = 1 and g(p) = 0 at every p in D.
3. D is open (G2), so for p = (T, x) in D the moments t with (t, x) in D form a neighbourhood of T (`eventually_time_slice_mem`).
4. Step 2 at each such (t, x): t ↦ f(t, x) equals 1 near T, so its derivative at T is zero; by step 1 and the uniqueness of a derivative: &nbsp; τ(p) = 0.

**Result.** f(p) = 1, g(p) = 0 and τ(p) = 0 at every p in D. ∎

**What it means.** With one fixed number in every observer's law, conservation and the clock step hold together on an open set of moments and places only where every clock runs at A's rate, no force acts, and no clock rate changes in time.

---

## `static_conserved_law_gives_no_acceleration`

Lean proof: [line 278](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L278)

**What it proves.** Whatever law of gravity the observers write, if it holds one fixed number 𝓜 for every observer, then with the clock step and conservation on an open set it gives no acceleration with the amount 𝓜 at any moment and place of that set.

**Symbols.**
- p = (T, x), D, f(p), g(p), 𝓜, C, `ClockStepOn`, `ConservedOn`: as in [`static_conserved_only_without_gravity`](#static_conserved_only_without_gravity).
- Λ(p)(m): the law of gravity of the observer at p: the acceleration it gives with the amount of energy m. Λ is any function of the moment, the place and the amount: not the inverse square, not a sum over bodies, no form at all.
- `LawOfGravityOn Λ m g D`: g(p) = Λ(p)(m(p)) at every p in D.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | D is open | hypothesis `hD` |
| G3 | The clock step on D: ∇ₓf(T, ·) = g(p)/C² at every p in D | hypothesis `hstep` (`ClockStepOn S f g D`) |
| G4 | Every observer's law holds the fixed number 𝓜: g(p) = Λ(p)(𝓜) at every p in D | hypothesis `hlaw` (`LawOfGravityOn Λ (fun _ => S.M) g D`) |
| G5 | Conservation on D with the fixed number 𝓜 in every law: f(p) · 𝓜 = 𝓜 at every p in D | hypothesis `hcons` |

**Derivation.**

1. G4: &nbsp; Λ(p)(𝓜) = g(p).
2. G1, G2, G3 and G5, by [`static_conserved_only_without_gravity`](#static_conserved_only_without_gravity): &nbsp; g(p) = 0.
3. Steps 1 and 2: &nbsp; Λ(p)(𝓜) = 0.

**Result.** Λ(p)(𝓜) = 0 at every p in D. ∎

**What it means.** For every law of gravity, holding one fixed number 𝓜 for every observer, the clock step and conservation together leave the law with no acceleration to give. So wherever such a law gives an acceleration, the clock step, one fixed number in every law and conservation cannot all hold.

---

## `force_far_units_eq_grad_sq`

Lean proof: [line 297](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L297)

**What it proves.** With the clock step, for any arrangement and at every moment, the acceleration that holds an observer on a platform, in A's units, is f · g = (C²/2) ∇ₓ(f²).

**Symbols.**
- p = (T, x), f(p), g(p), C, `ClockStepOn`: as in [`static_conserved_only_without_gravity`](#static_conserved_only_without_gravity). No sign of f is assumed.
- D: any set of moments and places.
- f(p) · g(p): the acceleration g(p) in A's units.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | The clock step on D: ∇ₓf(T, ·) = g(p)/C² at every p = (T, x) in D | hypothesis `hstep` (`ClockStepOn S f g D`) |

**Derivation.**

1. G2 at p = (T, x): &nbsp; ∇ₓf(T, ·) at x is g(p)/C².
2. The derivative of a square (`HasFDerivAt.pow`): &nbsp; ∇ₓ(f(T, ·)²) at x is 2 f(p) · g(p)/C² = (2/C²) f(p) g(p).

**Result.** At every p = (T, x) in D, the function y ↦ f(T, y)² has at x the derivative (2/C²) f(p) g(p); that is, f(p) g(p) = (C²/2) ∇ₓ(f²). ∎

**What it means.** For any arrangement and at every moment, the acceleration that holds an observer on a platform, converted into A's units, is fixed by the clock rates alone: it is (C²/2) times the gradient of the square of the clock rate. No body, centre, law of gravity or sign of f enters.

---

## `gridDist_ray`

Lean proof: [line 314](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L314)

A helper lemma, written as step 7 of [`several_bodies_clock_premises_unmet`](#several_bodies_clock_premises_unmet). Along the ray X₀ + t e from any place X₀, with e the unit direction `rayDir`, the distance in the grid from X₀ is |t|.

---

## `gridDist_self`

Lean proof: [line 319](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L319)

A helper lemma, written as step 10 of [`several_bodies_clock_premises_unmet`](#several_bodies_clock_premises_unmet). The distance in the grid from a place to itself is zero.

---

## `continuous_gridDist`

Lean proof: [line 323](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L323)

A helper lemma, written as step 9 of [`several_bodies_clock_premises_unmet`](#several_bodies_clock_premises_unmet). The distance in the grid from a fixed place is a continuous function of the place.

---

## `pointSum_neg_somewhere`

Lean proof: [line 332](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L332)

A helper lemma, written as steps 7 to 11 of [`several_bodies_clock_premises_unmet`](#several_bodies_clock_premises_unmet). For any finite set of bodies, any coefficients kₐ and any places X(a): if the kₐ of the bodies at the place of the body b add up to a positive number, then 1 − Σₐ kₐ/|x − X(a)| < 0 at some place x that is off the bodies.

---

## `several_bodies_clock_premises_unmet`

Lean proof: [line 406](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L406)

**What it proves.** For every power n, any number of bodies and any place of each: when the bodies at the place of some body hold a positive total amount of energy, no clock rate and no acceleration meet all of the premises of [`several_bodies_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SeveralBodies.lean#L206).

**Symbols.**
- The bodies: any finite set (N bodies, for any N). X(a): the place of the body a in the grid of places; 𝓜ₐ: its amount of energy (`Mₐ a`); b: a body of the set.
- |x − y|: the distance in the grid (`gridDist`). A place x is off the bodies when x ≠ X(a) for every a.
- G: the constant of gravitation in the law; C: the speed of light (`c`); n: any natural number, the power.
- f(x): a clock rate; gHold(x): an acceleration that holds an observer on a platform at x, as a linear map on directions.
- The premises of `several_bodies_clock`, at every place x off the bodies:
  - P1: f(x) ≠ 0;
  - P2: the clock step, ∇f(x) = gHold(x)/C²;
  - P3: the law holding 𝓜ₐ/fⁿ, gHold(x)(v) = (1/f(x)ⁿ) Σₐ G𝓜ₐ (x − X(a)) · v/|x − X(a)|³;
  - and P4: f → 1 at infinite distance.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hc` |
| G2 | The bodies at the place of b hold a positive total: Σ over a with X(a) = X(b) of G𝓜ₐ > 0 | hypothesis `hb` |

**Derivation.**

*Part 1: suppose a clock rate and an acceleration meet P1 to P4.*

1. Then [`several_bodies_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SeveralBodies.lean#L206) gives, at every place x off the bodies: &nbsp; f(x)^(n+1) = 1 − Σₐ kₐ/|x − X(a)|, with kₐ = (n + 1)G𝓜ₐ/C².

*Part 2: the premises keep f positive off the bodies.*

2. The places off the bodies, U, are the grid with finitely many places taken out. The grid has more than one distance coordinate, so U is connected (`Set.Countable.isPathConnected_compl_of_one_lt_rank`).
3. f has a derivative at every place of U (P2), so it is continuous on U.
4. The places X(a) form a compact set, so U holds every place outside it; f → 1 at infinite distance (P4), so &nbsp; f(y) > 0 at some y in U.
5. If f(z) ≤ 0 at some z in U, then f(z) < 0 (P1), and f, continuous on the connected U, takes the value 0 at some w in U (intermediate values), against P1. So f > 0 on U, and &nbsp; f(x)^(n+1) > 0 at every x in U.

*Part 3: the sum of step 1 is negative at some place off the bodies (`pointSum_neg_somewhere`).*

6. The kₐ of the bodies at the place of b add up to &nbsp; K = ((n + 1)/C²) Σ over a with X(a) = X(b) of G𝓜ₐ > 0 (G2, and C² > 0 by G1).
7. Go out from X(b) along the ray x(t) = X(b) + t e, e the unit direction `rayDir`. Its distance from X(b) is |t| (`gridDist_ray`), which is t for t > 0.
8. The bodies at X(b) give &nbsp; Σ kₐ/|x(t) − X(a)| = K/t → +∞ as t → 0 from above.
9. Every other body is at a distance > 0 from X(b) (`gridDist_pos`), and the distance is continuous (`continuous_gridDist`), so their part R(t) = Σ over a with X(a) ≠ X(b) of kₐ/|x(t) − X(a)| tends to R(0) as t → 0.
10. So K/t + R(t) → +∞. For every small enough t > 0: K/t + R(t) > 1, and x(t) is off the bodies. It is at the distance t > 0 from the bodies at X(b), while a place is at the distance zero from itself (`gridDist_self`); and, by continuity, it is apart from every other body.
11. At such a place x = x(t): &nbsp; 1 − Σₐ kₐ/|x − X(a)| = 1 − (K/t + R(t)) < 0.

*Part 4: the contradiction.*

12. At the place x of step 11, step 1 gives f(x)^(n+1) < 0, and step 5 gives f(x)^(n+1) > 0. So P1, P2, P3 and P4 cannot all hold.

**Result.** There is no clock rate f and no acceleration gHold that meet P1, P2, P3 and P4 together. ∎

**What it means.** For every power n, any number of bodies and any place of each, the premises of `several_bodies_clock` can never all hold when the bodies at the place of some body hold a positive total amount of energy; at the power 1 they are the premises of [`several_bodies_F`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SeveralBodies.lean#L222). The conclusion of `several_bodies_clock` makes f^(n+1) negative near that body, while its premises keep f positive.

---

## `sum_every_moment_premises_unmet`

Lean proof: [line 461](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L461)

**What it proves.** When, at some moment, the bodies at the place of some body hold a positive total amount of energy, no clock rate and no acceleration meet all of the premises of [`sum_every_moment`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/Moving.lean#L60).

**Symbols.**
- The bodies: any finite set. X(T, a): the place of the body a at the moment T; 𝓜(T, a): its amount of energy at T (`M T a`); b: a body of the set; T₀: a moment.
- G, C, |x − y|, off the bodies: as in the section above, at each moment.
- f(T, x): a clock rate; gHold(T, x): an acceleration that holds an observer on a platform at x at the moment T.
- The premises of `sum_every_moment`, at every moment T and every place x off the bodies at T:
  - Q1: f(T, x) ≠ 0;
  - Q2 (`Premise6Law`): ∇f(T, ·)(x) = gHold(T, x)/C², and gHold(T, x)(v) = (1/f(T, x)) Σₐ G𝓜(T, a) (x − X(T, a)) · v/|x − X(T, a)|³;
  - and Q3: f(T, ·) → 1 at infinite distance, at every moment T.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hc` |
| G2 | At the moment T₀ the bodies at the place of b hold a positive total: Σ over a with X(T₀, a) = X(T₀, b) of G𝓜(T₀, a) > 0 | hypothesis `hb` |

**Derivation.**

1. Suppose f and gHold meet Q1, Q2 and Q3.
2. At the moment T₀, the clock rate f(T₀, ·) and the acceleration gHold(T₀, ·) meet P1 to P4 of [`several_bodies_clock_premises_unmet`](#several_bodies_clock_premises_unmet) with the bodies' places X(T₀, a), their amounts 𝓜(T₀, a) and the power 1, the power that `Premise6Law` writes: P1 is Q1 at T₀, P2 and P3 are the two parts of Q2 at T₀, and P4 is Q3 at T₀.
3. With G1 and G2, [`several_bodies_clock_premises_unmet`](#several_bodies_clock_premises_unmet) says no such pair exists. This contradicts step 2.

**Result.** There is no clock rate f and no acceleration gHold that meet Q1, Q2 and Q3 together. ∎

**What it means.** The premises of `sum_every_moment` can never all hold when, at some moment, the bodies at the place of some body hold a positive total amount of energy: at that moment they are the premises of `several_bodies_F`.

---

## `total_pos_of_body_pos`

Lean proof: [line 473](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L473)

**What it proves.** A body with a positive amount of energy, at a place where no body holds a negative amount, gives the bodies at its place a positive total: the condition G2 of the results above.

**Symbols.**
- The bodies: any finite set. X(a): the place of the body a; 𝓜ₐ: its amount of energy (`Mₐ a`); b: a body of the set.
- G: the constant of gravitation in the law.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0 | hypothesis `hG` |
| G2 | 𝓜_b > 0 | hypothesis `hb` |
| G3 | 𝓜ₐ ≥ 0 for every body a with X(a) = X(b) | hypothesis `hothers` |

**Derivation.**

1. X(b) = X(b), so the body b is among the bodies at the place of b.
2. Every term of the sum is ≥ 0: &nbsp; G𝓜ₐ ≥ 0 for X(a) = X(b) (G1, G3).
3. A sum of terms that are all ≥ 0 is at least any of its terms (`Finset.single_le_sum`): &nbsp; Σ over a with X(a) = X(b) of G𝓜ₐ ≥ G𝓜_b.
4. G𝓜_b > 0 (G1, G2).

**Result.** Σ over a with X(a) = X(b) of G𝓜ₐ > 0. ∎

**What it means.** Every arrangement with a body of positive amount of energy, at a place where no body holds a negative amount, meets the condition under which [`several_bodies_clock_premises_unmet`](#several_bodies_clock_premises_unmet) shows that the premises of `several_bodies_clock` cannot all hold.
