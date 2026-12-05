# Physics proofs for `CausalBoundary.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/CausalBoundary.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `length_between_observers`

Lean proof: [line 213](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L213)

**What it proves.** At any moment T, for observers P and Q on platforms at places joined by a path, with W/C² the integral of f · dr along the path from P to Q: f_Q/f_P = exp(W/C²); the length Λ = 2G m/C² of the amount of energy m = 𝓜/f that each observer's law holds is Λ_Q = Λ_P · exp(−W/C²); f_P Λ_P = f_Q Λ_Q = L with L = 2G𝓜/C²; at every moment and place where conservation holds, Λ = L exactly when f = 1, and Λ = L/f; the amounts read are m_Q = m_P · exp(−W/C²); and W/C² = ln f_Q − ln f_P.

**Symbols.**
- E: the places, any real normed space (the three distance coordinates of the documents are one instance; any other number of distance coordinates is another).
- G, C, 𝓜: the constants of the Lean's `Setting S`: G, the speed of light C (`S.c`), and the amount of energy 𝓜 in A's units (`S.M`).
- f(p), m(p): the clock rate and the amount of energy that the observer's law holds, at the moment and place p = (T, x); any functions.
- g(p): the acceleration that holds an observer on a platform, as a linear map on directions.
- D: any set of moments and places.
- T: any moment.
- x(s), s in [a, b]: a path at the moment T from the place x(a) of P to the place x(b) of Q, with the velocity x′(s); [a, b] is every s between a and b, both ends included, in either order (the Lean's `Set.uIcc a b`). f_P = f(T, x(a)), f_Q = f(T, x(b)), m_P = m(T, x(a)), m_Q = m(T, x(b)).
- W/C² = ∫ₐᵇ g(T, x(s))(x′(s))/(C² f(T, x(s))) ds: the integral of f · dr from P to Q, per unit of C² (the Lean file's text calls this integral W).
- Λ(m) = 2G m/C²: the length that goes with an amount of energy m (`lengthOf`); Λ_P = Λ(m_P), Λ_Q = Λ(m_Q). Nothing here says where this length lies or what it bounds.
- L = 2G𝓜/C² (`S.L`): a length, the value of f · Λ. No region is named by L; there is no difference between inside and outside L.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | Conservation: f(p) · m(p) = 𝓜 at every moment and place p of D | hypothesis `hcons` |
| G3 | P's moment and place lies in D: (T, x(a)) ∈ D | hypothesis `hP` |
| G4 | Q's moment and place lies in D: (T, x(b)) ∈ D | hypothesis `hQ` |
| G5 | x has the velocity x′(s) at every s of [a, b] | hypothesis `hx` |
| G6 | The clock step at the moment T at every place of the path: ∇ₓf(T, ·) = g(T, ·)/C² at x(s) | hypothesis `hstep` |
| G7 | f(T, x(s)) > 0 at every s of [a, b] | hypothesis `hpos` |
| G8 | g(T, x(s))(x′(s))/(C² f(T, x(s))) is continuous on [a, b] | hypothesis `hk` |

G6 is derived from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330) (for any space of places, at a moment and a place: [`balance_iff_clockStep_anySpace`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L247)).

**Derivation.**

*Part 1: the clock rates.*

1. Along the path, φ(s) = f(T, x(s)). G5, G6 and the derivative of a composite function: &nbsp; φ′(s) = g(T, x(s))(x′(s))/C².
2. [`clock_ratio_eq_fdr_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L54) with step 1, G7 and G8: &nbsp; ln(f_Q/f_P) = W/C².
3. f_Q/f_P > 0 (G7), so &nbsp; f_Q/f_P = exp(W/C²).

*Part 2: the lengths and the amounts (`lengthOf_between`, Lean line 165).*

4. f_P · m_P = 𝓜 and f_Q · m_Q = 𝓜 (G2 with G3 and G4). Neither f_P nor f_Q is zero, since otherwise 𝓜 = 0, against G1. So &nbsp; m_P = 𝓜/f_P, &nbsp; m_Q = 𝓜/f_Q, &nbsp; and by step 3, exp(−W/C²) = f_P/f_Q.
5. &nbsp; Λ_Q = 2G𝓜/(C² f_Q) = (2G𝓜/(C² f_P)) · (f_P/f_Q) = Λ_P · exp(−W/C²).
6. For every observer whose law holds m with f · m = 𝓜 (`lengthOf_mul_and_eq_L_iff`, Lean line 142): &nbsp; f · Λ(m) = 2G (f m)/C² = 2G𝓜/C² = L. So f_P Λ_P = L and f_Q Λ_Q = L.
7. L ≠ 0 (G1). At every p in D, f(p) Λ(m(p)) = L (step 6 with G2). If Λ(m(p)) = L, then (f(p) − 1) L = 0, so f(p) = 1; if f(p) = 1, then Λ(m(p)) = L. So &nbsp; Λ(m(p)) = L ⟺ f(p) = 1.
8. 2G/C² ≠ 0 (G1), so dividing step 5 by it: &nbsp; m_Q = m_P · exp(−W/C²).

*Part 3: the integral depends only on the ends.*

9. The logarithm of step 3, with f_P > 0 and f_Q > 0 (G7): &nbsp; W/C² = ln f_Q − ln f_P.

*Part 4: the length at every moment and place where conservation holds.*

10. At every p in D, f(p) ≠ 0 (otherwise G2 gives 𝓜 = 0), and f(p) Λ(m(p)) = L (step 7): &nbsp; Λ(m(p)) = L/f(p).

**Result.**

- f_Q/f_P = exp(W/C²);
- Λ_Q = Λ_P · exp(−W/C²);
- f_P Λ_P = L and f_Q Λ_Q = L;
- for every p in D: Λ(m(p)) = L ⟺ f(p) = 1;
- m_Q = m_P · exp(−W/C²);
- W/C² = ln f_Q − ln f_P;
- for every p in D: Λ(m(p)) = L/f(p). ∎

**What it means.** At every moment and for any arrangement of energy, the integral of f · dr between any observers on platforms converts the amount of energy each reads, and the length 2G m/C² of that amount, by exp(−W/C²). The integral depends only on the ends of the path, so every path with the same ends that meets the givens gives the same value. The product f · Λ is L for every observer, and Λ = L exactly where the clock rate is 1. The statement converts a length between observers; it places nothing.

---

## `own_length_surface_of_every_observer`

The author (3 December 2026): "They do. THere was a paper we previously wrote that mentioned this. The general rule is that if a net force is required to move from one frame of reference to another, then they have different event horizons."

The author (3 December 2026): "Also write a proof that shows how far away the causal boundary is. We'll derive it with f dot dr."

Lean proof: [line 678](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678)

**What it proves.** For every observer P on a platform and every surface of equal clock rate, with the amount 𝓜_in inside it and the area radius R: P's own length for the amount inside, Λ_P = 2G(𝓜_in/f_P)/C², is the length Λ_x read on the surface times exp(−W/C²), with W/C² the integral of f · dr from the surface to the observer; on the surface, Λ_x/R = 2āR/C²; R ≤ Λ_P exactly when W/C² ≤ ln(Λ_x/R), one condition on a finite value of the integral of f · dr between the observer and the surface; observers with the same clock rate have the same condition, and observers whose surfaces meet have the same clock rate; the set of a deeper observer holds the set of a higher one; and the condition is R ≤ 2G𝓜_in/C² for the observer at infinite distance, and for every observer whose own unit is laid over the radius too.

**Symbols.**
- E: the places, any real normed space (the three distance coordinates of the documents are one instance; any other number of distance coordinates is another).
- G, C, 𝓜: the constants of the Lean's `Setting S`, as in [`length_between_observers`](#length_between_observers).
- T: any moment. f(T, y): the clock rate at the moment T and the place y, as a share of A's; any function.
- p: the place of the observer P on a platform, f_P = f(T, p); q and Q likewise, f_Q = f(T, q).
- x_A: a place with f(T, x_A) = 1, A's clock rate: the observer at infinite distance, or an observer joined to it by a path along which the integral of f · dr is zero.
- x: a place on the surface of equal clock rate through x (the clock surface); f_x = f(T, x), the clock rate that every observer on a platform on it shares.
- 𝓜_in: the complete amount of energy inside that surface, in A's units (`Min`); any real number, positive where a conjunct says so.
- R > 0: the area radius of that surface (its area is 4πR²), read on the rulers.
- m_P = 𝓜_in/f_P: the amount inside, as P reads it; m_x = 𝓜_in/f_x: as the observers on the surface read it (A3.2).
- Λ(m) = 2G·m/C² (`lengthOf`, [line 678](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678)). Λ_P = Λ(m_P): P's own length for the amount inside; Λ_x = Λ(m_x); Λ_Q likewise.
- W/C² = ln f_P − ln f_x: the integral of f · dr from the surface to the observer, per unit of C², with the sign of [`length_between_observers`](#length_between_observers) (it runs from the first end to the second, f_second/f_first = exp(W/C²)). Conjunct (i) shows that it is that integral along every path at T with the clock step. The Lean text calls it W.
- ā: the mean holding acceleration over the surface (`abar`).
- For (i) along a path: g(T, y), the acceleration that holds an observer on a platform at y, as a linear map on directions; y(s), s in [a, b], a path at T from the surface, y(a), to the observer, y(b), with the velocity y′(s); [a, b] is every s between a and b, both ends included, in either order (`Set.uIcc a b`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | R > 0 | hypothesis `hR` |
| G3 | For (i) and (iii): f_P > 0 and f_x > 0 | the premises of (i) and (iii) |
| G4 | For (i) along a path: y has the velocity y′(s) at every s of [a, b]; the clock step at the moment T at every place of the path, ∇f(T, ·) = g(T, ·)/C² at y(s); f(T, y(s)) > 0 at every s of [a, b]; g(T, y(s))(y′(s))/(C² f(T, y(s))) is continuous on [a, b] | the premises of the second part of (i) |
| G5 | For (ii): f_x > 0 and ā·R² = G·𝓜_in/f_x | the premises of (ii) |
| G6 | For (iii): 𝓜_in > 0 | the first premise of (iii) |
| G7 | For (iv): f_P = f_Q; for its second part: 𝓜_in ≠ 0, R = Λ_P and R = Λ_Q | the premises of (iv) |
| G8 | For (v): 𝓜_in ≥ 0, 0 < f_Q ≤ f_P, and R ≤ Λ_P | the premises of (v) |
| G9 | For (vi): f(T, x_A) = 1; for its second part: f_P > 0 | the premises of (vi) |

The labels.
- G1 and the length Λ: DEFINITION. The amount read, m = 𝓜_in/f: DEFINITION (A3.2; axiom A3, item 3).
- G4's clock step: DERIVED from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330) (for any space of places, at a moment and a place: [`balance_iff_clockStep_anySpace`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L247)).
- G5: the law each observer writes, read on the surface. The observers on its platforms share the clock rate f_x and read the amount inside as m_x = 𝓜_in/f_x, the complete amount, every entry once, placed nowhere; their law, ā·4πR² = 4πG·m_x, is law (T) of [`law_from_point_amount`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L387) on the region inside the surface: DERIVED from the hint that the curvature total of a region is one function of the complete amount inside it (HINT) and the observation at infinite distance (OBSERVED). Here it is a hypothesis.
- The area radius R is read on the rulers.
- The surface where R = Λ_P, and its dependence on the integral of f · dr, are DERIVED (below). That this surface is the observer's causal boundary is a reading, labelled HINT, on the author's words above and these; the theorem does not make that reading:

  The author (25 November 2026), asked whether an observer's causal boundary is the place where its own readings put the escape speed at C: "yes (as long as this is what conservation laws and the math say)"

  The author (3 December 2026): "The definition of the causual boundary is where the math breaks down."

  The author (3 December 2026), asked which surface is where the math breaks down: "The causal boudary of the frame of reference we're doing the calculations in."

Every space of places, every moment, every clock rate, every amount inside, every area radius and every observer are covered; no body, centre, chosen clock, power or value is in a hypothesis (the 2 of Λ = 2G·m/C² and of 2āR/C² is the mathematics' own). No hypothesis or conclusion names L: there is no difference between inside and outside L.

**Derivation.**

1. For every real number c: &nbsp; Λ(𝓜_in/c) = 2G𝓜_in/(C²c).

*Part (i): the lengths of the amount inside.*

2. For f_P > 0 and f_x > 0 (G3): exp(−(ln f_P − ln f_x)) = f_x/f_P, so &nbsp; Λ_x · exp(−W/C²) = (2G𝓜_in/(C²f_x)) · (f_x/f_P) = 2G𝓜_in/(C²f_P) = Λ_P.
3. Along a path with G4: [`length_between_observers`](#length_between_observers), with the amounts 𝓜/f at the two ends of the path (f·(𝓜/f) = 𝓜 there, so its G2 holds) and the path from y(a) to y(b): &nbsp; ln f(T, y(b)) − ln f(T, y(a)) = ∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds. Step 2 at the observer's place y(b) and the surface's place y(a): &nbsp; Λ(𝓜_in/f(T, y(b))) = Λ(𝓜_in/f(T, y(a))) · exp(−∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds).

*Part (ii): the law each observer writes, on the surface.*

4. G5 gives G·𝓜_in = ā R² f_x, so with step 1: &nbsp; Λ_x/R = 2G𝓜_in/(C² f_x R) = 2āR²f_x/(C² f_x R) = 2āR/C².

*Part (iii): one condition on a finite value of the integral.*

5. 𝓜_in > 0 (G6) and f_x > 0, so Λ_x > 0 and Λ_x/R > 0 (G2). By step 2, R ≤ Λ_P = Λ_x exp(−W/C²) ⟺ R exp(W/C²) ≤ Λ_x ⟺ exp(W/C²) ≤ Λ_x/R, and the logarithm is increasing: &nbsp; R ≤ Λ_P ⟺ W/C² ≤ ln(Λ_x/R).

*Part (iv): the same clock rate, the same condition; different clock rates, no shared surface.*

6. f_P = f_Q gives Λ_P = Λ_Q, so &nbsp; R ≤ Λ_P ⟺ R ≤ Λ_Q.
7. Let 𝓜_in ≠ 0, R = Λ_P and R = Λ_Q (G7). f_P ≠ 0: otherwise Λ_P = Λ(𝓜_in/0) = 0 by the Lean's convention for division, and R would be zero, against G2; likewise f_Q ≠ 0. Then Λ_P = Λ_Q is 2G𝓜_in/(C²f_P) = 2G𝓜_in/(C²f_Q), with 2G𝓜_in ≠ 0 (G1): &nbsp; f_P = f_Q.

*Part (v): the deeper observer's set holds the other's.*

8. 𝓜_in ≥ 0 and 0 < f_Q ≤ f_P (G8): &nbsp; Λ_P = 2G𝓜_in/(C²f_P) ≤ 2G𝓜_in/(C²f_Q) = Λ_Q, so R ≤ Λ_P gives R ≤ Λ_Q.

*Part (vi): the observer at infinite distance, and the observer's own unit laid over the radius.*

9. f(T, x_A) = 1 (G9): &nbsp; Λ_A = Λ(𝓜_in) = 2G𝓜_in/C², so R ≤ Λ_A ⟺ R ≤ 2G𝓜_in/C².
10. For f_P > 0: R/f_P ≤ Λ_P = 2G𝓜_in/(C²f_P) ⟺ R ≤ 2G𝓜_in/C² (multiply or divide by f_P > 0).

**Result.**

- (i) for f_P > 0 and f_x > 0: Λ_P = Λ_x · exp(−(ln f_P − ln f_x)); and along every path y on [a, b] with G4: ln f(T, y(b)) − ln f(T, y(a)) = ∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds and Λ(𝓜_in/f(T, y(b))) = Λ(𝓜_in/f(T, y(a))) · exp(−∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds);
- (ii) for f_x > 0 and every ā with ā·R² = G·𝓜_in/f_x: Λ_x/R = 2āR/C²;
- (iii) for 𝓜_in > 0, f_P > 0 and f_x > 0: R ≤ Λ_P ⟺ ln f_P − ln f_x ≤ ln(Λ_x/R);
- (iv) for f_P = f_Q: R ≤ Λ_P ⟺ R ≤ Λ_Q; and for 𝓜_in ≠ 0: R = Λ_P and R = Λ_Q give f_P = f_Q;
- (v) for 𝓜_in ≥ 0 and 0 < f_Q ≤ f_P: R ≤ Λ_P gives R ≤ Λ_Q;
- (vi) for f(T, x_A) = 1: R ≤ Λ_A ⟺ R ≤ 2G𝓜_in/C²; and for every f_P > 0: R/f_P ≤ Λ_P ⟺ R ≤ 2G𝓜_in/C². ∎

**What it means.** Each observer's own length for the amount inside a surface of equal clock rate reaches that surface's area radius at a finite value of the integral of f · dr between the observer and the surface, W/C² = ln(Λ_x/R) = ln(2āR/C²). Observers between whom the integral is not zero, so that a net force is needed to go from one to the other, have no such surface in common; the set of a deeper observer holds the set of a higher one, so its surface lies further out. Every observer gets the same condition, R ≤ 2G𝓜_in/C², only when the unit of the observer P is laid over the radius as well. The surface and its dependence on the integral of f · dr are derived; that it is the observer's causal boundary is the author's hint.

**How to calculate with it.** Given an observer's clock rate and, for each surface of equal clock rate, the amount inside, the area radius on the rulers and the clock rate there, the steps below decide on which side of the observer's own-length surface each surface lies. The lines marked (i) to (vi) are the conjuncts above. The last line is a step checked here, not a conjunct of the theorem: on the surface where R = Λ_P, the observer's own law written with the amount it reads, m_P = 𝓜_in/f_P, gives 2G·m_P/(C²·R) = 1, that is Λ_P = R.

```
INPUT  f_P    the clock rate of the observer P (or the integral of f . dr from A to P: f_P = exp(-W_AP / C^2))
       for each surface of equal clock rate through a place x:
       f_x    the clock rate shared by the observers on that surface
       M_in   the complete amount of energy inside it, in A's units
       R      its area radius, read on the rulers (area 4 pi R^2)
       abar   (or) the mean holding acceleration over it: abar * R^2 = G * M_in / f_x   # (ii)
       G, C   the constants

m_x        := M_in / f_x                       # the amount the observers on the surface read
Lambda_x   := 2 * G * m_x / C^2                # = 2 * abar * R^2 / C^2              (ii)
W_over_C2  := ln(f_P) - ln(f_x)                # the integral of f . dr from the surface to P, along any path (i)
m_P        := M_in / f_P                       # the amount P reads inside
Lambda_P   := Lambda_x * exp(-W_over_C2)       # = 2 * G * m_P / C^2                 (i)

threshold  := ln(Lambda_x / R)                 # = ln(2 * abar * R / C^2), a finite value        (iii)
on_or_inside := (W_over_C2 <= threshold)       # <=> R <= Lambda_P <=> f_P * R <= 2 * G * M_in / C^2   (iii)

# another observer Q: replace f_P by f_Q
#   f_Q == f_P : the same condition                                             (iv)
#   f_Q != f_P : no surface on which R = Lambda_P and R = Lambda_Q together     (iv)
#   f_Q <= f_P : every surface with R <= Lambda_P also has R <= Lambda_Q        (v)
# the observer at infinite distance (f = 1): R <= 2 * G * M_in / C^2           (vi)
# P's unit laid over the radius too (R / f_P): R <= 2 * G * M_in / C^2 for every observer   (vi)

# on P's own-length surface (R == Lambda_P): 2 * G * m_P / (C^2 * R) == 1
```

---

## `registration_edge_of_every_observer`

The author (3 December 2026): "There's a chance it's not defined at the casual boundary. That's fine. The definition of the causual boundary is where the math breaks down. So, this result is expected"

So the registration edge is not required to be defined at the causal boundary. This page states the registration edge here, and the own-length surface in the section above ([`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer)), each with what carries it.

Lean proof: [line 386](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L386)

**What it proves.** The edge of what an observer registers, on the registration statement, is one condition on a finite value of the integral of f · dr between the observer and the place: for a quantum of own energy E₀ it lies at W_T(P, x) = ln(E₀/ε), with no largest energy needed; for every quantum together, with the largest own energy E_cap attained, it lies at W_T(P, x) = κ = ln(E_cap/ε). Each edge moves one-for-one with the integral of f · dr between observers; observers with the same clock rate have the same edge, and observers with different clock rates share no place of their edges; no observer is on or beyond its own edge; every condition fixed by a clock rate that reaches zero gives every observer joined by a finite integral the same set; along every path whose clock rate runs across the edge's value some place lies on the edge; and observers in any motion add the f · dr of their motions.

**Symbols.**
- E: the places, any real normed space. G, C, 𝓜: the constants of the Lean's `Setting S`.
- T: any moment. f(T, y): the clock rate at the moment T and the place y, as a share of A's; any function.
- p, q, x: places; f_P = f(T, p), f_Q = f(T, q), f_x = f(T, x). P and Q: the observers on platforms at p and q. x_A: a place with f(T, x_A) = 1, as in the section above.
- ε > 0: the smallest transition, an energy in own units, the same number in every observer's own units. The smallest transition is held by Granularity and the Collapse, two of the theory's objects; a manuscript about them is to be released in the near future. Its value is anchored by Planck's constant.

  The author (3 December 2026): "This is held by granularity and collapse. You can reference these object and say that we will be releasing a manuscript abou them in the near future"
- E_cap: the largest own energy of a quantum (`Ecap`), with ε ≤ E_cap.
- κ = ln(E_cap/ε).
- W_T(P, x) = ln(f_P/f_x): the integral of f · dr from x up to P, per unit of C² (conjunct (path) shows it is minus the integral from p to x along every path with the clock step).
- The registration statement: a quantum registers at an observer exactly when its energy in that observer's units is at least ε.
- onOrBeyond(ε, E_cap, f_P, f_x): E_cap·f_x ≤ ε·f_P (`onOrBeyond`, [line 386](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L386)). The most energetic quantum the observer at x can send, E_cap in its own units, reaches P with the energy E_cap·f_x/f_P, at most ε: x lies on or beyond the edge of what P registers from every quantum.
- E₀ > 0: the own energy of a quantum; it reaches P from x with E₀·f_x/f_P.
- A: a set of admissible own energies of quanta.
- m_P, m_x: the amounts that the laws of the observers at p and x hold, f_P·m_P = 𝓜 and f_x·m_x = 𝓜 (A3, item 3).
- For (X): y(s), s in [a, b], a path at T along which the clock rate is continuous.
- For (path): g(T, y), the acceleration that holds an observer on a platform, as a linear map on directions; y(s), s in [a, b] (`Set.uIcc a b`), a path at T from p = y(a) to x = y(b) with the velocity y′(s).
- For (M), observers in any motion: f_xP = f(T, x_P) and f_xO = f(T, x_O), the clock rates of the platforms at the places of P and O; γ_P, γ_O: their energy factors relative to those platforms; c_P = 1 − u_P·n_P/C and c_O = 1 − u_O·n_O/C: the direction factors, with u the observer's velocity and n the direction of the quantum; D = γ·c.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | ε > 0 | hypothesis `hε` |
| G3 | ε ≤ E_cap | hypothesis `hcap` |
| G4 | For (R): f_P > 0 and f_x > 0; for its form in the law each observer writes, also f_P·m_P = 𝓜 and f_x·m_x = 𝓜 | the premises of (R) |
| G5 | For (reg): every E₀ in A has 0 < E₀ ≤ E_cap; E_cap is in A (attained); f_P > 0 | the premises of (reg) |
| G6 | For (E₀): E₀ > 0, f_P > 0, f_Q > 0, f_x > 0 | the premises of (E₀) |
| G7 | For (I1): f_P = f_Q. For (I2): f_P ≠ f_Q; for its second part, f_P > 0, f_Q > 0, f_x > 0 | the premises of (I1) and (I2) |
| G8 | For (I3): f(T, x_A) = 1 | the premise of (I3) |
| G9 | For (own): ε < E_cap and f_P > 0 | the premises of (own) |
| G10 | For (Z): f_P ≠ 0 and f_Q ≠ 0; for its instance, f_P > 0 (and f_Q > 0) | the premises of (Z) |
| G11 | For (X): a ≤ b; s ↦ f(T, y(s)) continuous on [a, b]; f(T, y(a)) ≤ (ε/E_cap)·f_P ≤ f(T, y(b)) | the premises of (X) |
| G12 | For (path): y has the velocity y′(s) at every s of [a, b]; the clock step ∇f(T, ·) = g(T, ·)/C² at y(s); f(T, y(s)) > 0; g(T, y(s))(y′(s))/(C² f(T, y(s))) continuous on [a, b] | the premises of (path) |
| G13 | For (M): f_xP, f_xO, γ_P, γ_O, c_P, c_O all positive | the premises of (M) |

The labels.
- The registration statement: HINT (the author's words on registration), on the law list. It is what makes onOrBeyond the edge of what P registers; the algebra below does not use it.
- ε: the smallest transition, held by Granularity and the Collapse (the author's words above), anchored by Planck's constant (OBSERVED, used as the anchor). It is an own reading, the same number in every observer's own units (DEFINITION, SA-4).
- E_cap: the largest own energy of a quantum, DEFINITION of the symbol, attained (E_cap in A in (reg)). The statement takes it as a real number with ε ≤ E_cap, so κ is a finite value. It is the energy of the largest own amount of a quantum, E_cap = 𝓜_max·C², a defined symbol. The author (3 December 2026): "I think we can just define Mmax (maximum mass) and show that the formulas work as long as Mmax is not infinite." The theorem shows exactly that: its statements hold for every E_cap that is a real number with ε ≤ E_cap, so for every 𝓜_max that is not infinite; (E₀) needs no largest energy.
- The share f_x/f_P of what P receives from x: DERIVED, the bridge's factor Γ(P, x) = f_P/f_x = exp(W_T(P, x)) from A3.1 and A3.2, in an arrangement every part of which is still ([`bridge_between_two_places`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L432)). onOrBeyond: DEFINITION.
- The clock step in (path): DERIVED ([`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330)).
- In (M): the own clock rate f(T, x_P)/γ_P of an observer in motion is DERIVED ([`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L592)); the direction factors and the share of a quantum in motion: special relativity at a place, IMPORT, reduced to its anchors. In the statement they are positive real numbers.
- f may have any sign at x in (I3) and (Z), as algebra; where f_x ≤ 0 no observer is on a platform at x to read the edge there.

Every space of places, every moment, every clock rate, every ε and E_cap with 0 < ε ≤ E_cap, all places, every path and every observer in any motion are covered; no body, centre, number of bodies, power, value or region is in a hypothesis. L enters no hypothesis and no conclusion: there is no difference between inside and outside L.

**Derivation.**

*(R): the condition, as a finite value of the integral.*

1. For f_P > 0 and f_x > 0 (G4): E_cap/ε > 0 (G2, G3) and f_P/f_x > 0, and the logarithm is increasing: &nbsp; κ ≤ ln(f_P/f_x) ⟺ E_cap/ε ≤ f_P/f_x ⟺ E_cap·f_x ≤ ε·f_P (multiplying by ε·f_x > 0) ⟺ onOrBeyond(ε, E_cap, f_P, f_x).
2. In the law each observer writes (G4): m_P = 𝓜/f_P and m_x = 𝓜/f_x, and 𝓜 > 0 (G1): &nbsp; (E_cap/ε)·m_P ≤ m_x ⟺ E_cap·𝓜·f_x ≤ ε·𝓜·f_P ⟺ E_cap·f_x ≤ ε·f_P.

*(reg): registration, with the largest own energy attained.*

3. If some E₀ in A has ε ≤ E₀·f_x/f_P, then ε·f_P ≤ E₀·f_x (f_P > 0); f_x > 0, since otherwise E₀·f_x ≤ 0 < ε·f_P; and E₀ ≤ E_cap (G5) gives &nbsp; ε·f_P ≤ E₀·f_x ≤ E_cap·f_x.
4. Conversely, if ε·f_P ≤ E_cap·f_x, the quantum of own energy E_cap, which is in A (G5), arrives with E_cap·f_x/f_P ≥ ε.

*(E₀): the edge of a quantum of one own energy, and its shift.*

5. For an observer at r = p or r = q with f(T, r) > 0 (G6): &nbsp; ε ≤ E₀·f_x/f(T, r) ⟺ ε·f(T, r) ≤ E₀·f_x ⟺ f(T, r)/f_x ≤ E₀/ε ⟺ ln(f(T, r)/f_x) ≤ ln(E₀/ε).
6. The logarithm of a product: &nbsp; ln(f_P/f_x) = ln(f_P/f_Q) + ln(f_Q/f_x). So step 5 at q reads &nbsp; ε ≤ E₀·f_x/f_Q ⟺ ln(f_P/f_x) ≤ ln(E₀/ε) + ln(f_P/f_Q).

*(I1) and (I2): observers with the same and with different clock rates.*

7. f_P = f_Q (G7): onOrBeyond at p and at q are the same statement.
8. If E_cap·f_x = ε·f_P and E_cap·f_x = ε·f_Q, then ε·f_P = ε·f_Q and, with ε ≠ 0, f_P = f_Q; so f_P ≠ f_Q leaves no place on both edges.
9. Step 1 at q with step 6's sum: &nbsp; onOrBeyond(ε, E_cap, f_Q, f_x) ⟺ κ ≤ ln(f_Q/f_x) ⟺ κ + ln(f_P/f_Q) ≤ ln(f_P/f_x).

*(I3): the observer at infinite distance.*

10. f(T, x_A) = 1 (G8): onOrBeyond reads &nbsp; E_cap·f_x ≤ ε.

*(own): no observer is on or beyond its own edge.*

11. Were E_cap·f_P ≤ ε·f_P with f_P > 0, then E_cap ≤ ε, against ε < E_cap (G9).

*(Z): every condition fixed by a clock rate that reaches zero.*

12. With f_P ≠ 0 and f_Q ≠ 0 (G10): &nbsp; f_x/f_P = 0 ⟺ f_x = 0 ⟺ f_x/f_Q = 0.
13. Its instance for this edge, with the cap without bound: for f_P > 0, (E_c·f_x ≤ ε·f_P for every E_c ≥ ε) ⟺ f_x ≤ 0. If f_x > 0, the cap E_c = ε + ε·f_P/f_x ≥ ε gives E_c·f_x = ε·f_x + ε·f_P > ε·f_P; if f_x ≤ 0, every E_c ≥ ε > 0 gives E_c·f_x ≤ 0 < ε·f_P. So for every observers with positive clock rates the set is the same, {f_x ≤ 0}.

*(X): the crossing.*

14. The intermediate value theorem for the continuous s ↦ f(T, y(s)) on [a, b] (G11): some σ in [a, b] has f(T, y(σ)) = (ε/E_cap)·f_P, that is &nbsp; E_cap·f(T, y(σ)) = ε·f_P.

*(path): the condition along a path.*

15. [`length_between_observers`](#length_between_observers), with the amounts 𝓜/f at the two ends of the path and G12: ln f(T, y(b)) − ln f(T, y(a)) = ∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds, so &nbsp; ln(f(T, y(a))/f(T, y(b))) = −∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds, and with step 1: &nbsp; onOrBeyond ⟺ κ ≤ −∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds.

*(M): observers in any motion.*

16. With all six factors positive (G13), the share of a quantum is &nbsp; s = ((f_xO/γ_O)/(f_xP/γ_P))·(c_P/c_O) = (f_xO/f_xP)·(γ_P c_P)/(γ_O c_O).
17. E_cap·s > 0 and ε > 0, so E_cap·s ≤ ε ⟺ ln(E_cap) + ln s ≤ ln ε; writing ln s = ln f_xO − ln f_xP + ln(γ_P c_P) − ln(γ_O c_O): &nbsp; E_cap·s ≤ ε ⟺ κ ≤ ln(f_xP/f_xO) + ln(γ_O c_O) − ln(γ_P c_P).

**Result.** For every moment T and every ε, E_cap with 0 < ε ≤ E_cap:

- (R) for f_P > 0 and f_x > 0: onOrBeyond(ε, E_cap, f_P, f_x) ⟺ κ ≤ ln(f_P/f_x); and, with f_P·m_P = 𝓜 and f_x·m_x = 𝓜, onOrBeyond ⟺ (E_cap/ε)·m_P ≤ m_x;
- (reg) for every set A with 0 < E₀ ≤ E_cap for every E₀ in A, E_cap in A, and f_P > 0: (some E₀ in A has ε ≤ E₀·f_x/f_P) ⟺ ε·f_P ≤ E_cap·f_x;
- (E₀) for E₀ > 0 and f_P, f_Q, f_x > 0: ε ≤ E₀·f_x/f_P ⟺ ln(f_P/f_x) ≤ ln(E₀/ε); and ε ≤ E₀·f_x/f_Q ⟺ ln(f_P/f_x) ≤ ln(E₀/ε) + ln(f_P/f_Q);
- (I1) for f_P = f_Q and every x: onOrBeyond at p ⟺ onOrBeyond at q;
- (I2) for f_P ≠ f_Q: no x has E_cap·f_x = ε·f_P and E_cap·f_x = ε·f_Q; and for f_P, f_Q, f_x > 0: onOrBeyond(ε, E_cap, f_Q, f_x) ⟺ κ + ln(f_P/f_Q) ≤ ln(f_P/f_x);
- (I3) for f(T, x_A) = 1: onOrBeyond(ε, E_cap, 1, f_x) ⟺ E_cap·f_x ≤ ε;
- (own) for ε < E_cap and f_P > 0: not onOrBeyond(ε, E_cap, f_P, f_P);
- (Z) for f_P ≠ 0 and f_Q ≠ 0: f_x/f_P = 0 ⟺ f_x/f_Q = 0; for f_P > 0: (onOrBeyond(ε, E_c, f_P, f_x) for every E_c ≥ ε) ⟺ f_x ≤ 0; and for f_P > 0 and f_Q > 0 these sets at p and at q are the same;
- (X) along every path with G11: some σ in [a, b] has E_cap·f(T, y(σ)) = ε·f_P;
- (path) along every path with G12: ln(f(T, y(a))/f(T, y(b))) = −∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds, and onOrBeyond(ε, E_cap, f(T, y(a)), f(T, y(b))) ⟺ κ ≤ −∫ₐᵇ g(T, y(s))(y′(s))/(C² f(T, y(s))) ds;
- (M) for positive f_xP, f_xO, γ_P, γ_O, c_P, c_O: ((f_xO/γ_O)/(f_xP/γ_P))·(c_P/c_O) = (f_xO/f_xP)·(γ_P c_P)/(γ_O c_O), and E_cap times this share is at most ε ⟺ κ ≤ ln(f_xP/f_xO) + ln(γ_O c_O) − ln(γ_P c_P). ∎

**What it means.** The edge of what an observer registers is one condition on a finite value of the integral of f · dr between the observer and the place: for a quantum of own energy E₀ at W_T(P, x) = ln(E₀/ε), with no largest energy needed, and for every quantum together at κ = ln(E_cap/ε), with the largest own energy attained. Each edge moves one-for-one with the integral of f · dr between observers, and observers between whom a net force is needed share no place of their edges. The registration edge lies deeper than its observer, while the own-length surface of [`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer) lies further out for a deeper observer; this page states each with what carries it, and the registration edge is not required to be defined at the causal boundary. Every condition fixed by a clock rate that reaches zero gives every observer joined by a finite integral of f · dr the same set, so it cannot separate observers between whom a net force is needed.

---

## `own_length_surface_equality`

Lean proof: [line 823](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823)

**What it proves.** For every observer P on a platform with a positive clock rate and every surface of equal clock rate, with the amount 𝓜_in inside it and the area radius R > 0: the surface is P's own-length surface, R = Λ_P, exactly when P's own law, written with the amount it reads, m_P = 𝓜_in/f_P, gives 2G·m_P/(C²·R) = 1; for every ā_P with ā_P·R² = G·m_P (P's own law on the surface, in its own units), exactly when 2ā_P·R/C² = 1; and, for 𝓜_in > 0 and every place x with f_x > 0, exactly when ln f_P − ln f_x = ln(Λ_x/R): the equality case of conjunct (iii) of [`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer), one equation on a finite value of the integral of f · dr between the observer and the surface.

**Symbols.**
- E, G, C, 𝓜, T, f, 𝓜_in, R: as in [`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer).
- p: the place of the observer P on a platform, f_P = f(T, p). x: a place, f_x = f(T, x); read as a place on the surface of equal clock rate, f_x is the clock rate that every observer on a platform on it shares. The third conjunct holds for every place x with f_x > 0.
- m_P = 𝓜_in/f_P: the amount inside, as P reads it (A3.2); m_x = 𝓜_in/f_x.
- Λ(m) = 2G·m/C² ([`lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L138)); Λ_P = Λ(m_P), P's own length for the amount inside; Λ_x = Λ(m_x).
- ā_P: an acceleration with ā_P·R² = G·m_P, the mean holding acceleration over the surface that P's own law gives with the amount P reads (the Lean's `aP`).
- ln f_P − ln f_x: with x on the surface, the integral of f · dr from the surface to the observer, per unit of C² (W/C² in the section above, whose conjunct (i) shows that it is that integral along every path at T with the clock step).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | R > 0 | hypothesis `hR` |
| G3 | f_P > 0 | hypothesis `hp` |
| G4 | For the second conjunct: ā_P·R² = G·m_P | the premise of the second conjunct |
| G5 | For the third conjunct: 𝓜_in > 0, and f_x > 0 | the premises of the third conjunct |

The labels.
- G1 and the length Λ: DEFINITION. The amount read, m_P = 𝓜_in/f_P: DEFINITION (A3.2; axiom A3, item 3). G2 and G3: mathematics. 𝓜_in is any real number in the first two conjuncts and positive in the third.
- G4: P's own law on the surface, in its own units, is law (T) of [`law_from_point_amount`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L387) on the region inside the surface: DERIVED from the hint that the curvature total of a region is one function of the complete amount inside it (HINT) and the observation at infinite distance (OBSERVED). Here it is a hypothesis.
- That the surface R = Λ_P is P's causal boundary is a reading, labelled HINT, on the author's words quoted in the section [`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer). This theorem does not make that reading.

Every space of places, every moment, every clock rate, every amount inside, every area radius and every observer with a positive clock rate are covered; no body, centre, chosen clock, power or value is in a hypothesis (the 2 of Λ = 2G·m/C², and the 1 of the equality itself, are the mathematics' own). No hypothesis or conclusion names L: there is no difference between inside and outside L.

**Derivation.**

*The first conjunct: P's own law, written with the amount it reads.*

1. Λ_P = 2G·m_P/C² (the definition). C² > 0 and R > 0 (G1, G2), so C²·R ≠ 0, and &nbsp; 2G·m_P/(C²·R) = 1 ⟺ 2G·m_P = C²·R ⟺ R = 2G·m_P/C² = Λ_P.

*The second conjunct: with the holding acceleration that P's law gives.*

2. With G4, G·m_P = ā_P·R², so &nbsp; 2G·m_P/(C²·R) = 2ā_P·R²/(C²·R) = 2ā_P·R/C². With step 1: &nbsp; R = Λ_P ⟺ 2ā_P·R/C² = 1.

*The third conjunct: the equality case of the condition on the integral.*

3. With G3 and G5: Λ_x = 2G𝓜_in/(C²f_x) > 0, and conjunct (i) of [`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer), with exp(−(ln f_P − ln f_x)) = f_x/f_P, gives &nbsp; Λ_P = Λ_x·f_x/f_P.
4. If R = Λ_P, then Λ_x/R = Λ_x/Λ_P = f_P/f_x, so &nbsp; ln(Λ_x/R) = ln(f_P/f_x) = ln f_P − ln f_x.
5. Conversely, if ln f_P − ln f_x = ln(Λ_x/R), then ln(f_P/f_x) = ln(Λ_x/R) with f_P/f_x > 0 and Λ_x/R > 0, and the logarithm is one to one on the positive numbers: f_P/f_x = Λ_x/R, so by step 3 &nbsp; R = Λ_x·f_x/f_P = Λ_P.

**Result.** For every moment T, every 𝓜_in, every R > 0 and every observer at p with f_P > 0:

- R = Λ_P ⟺ 2G·m_P/(C²·R) = 1;
- for every ā_P with ā_P·R² = G·m_P: R = Λ_P ⟺ 2ā_P·R/C² = 1;
- for 𝓜_in > 0 and every place x with f_x > 0: R = Λ_P ⟺ ln f_P − ln f_x = ln(Λ_x/R). ∎

**What it means.** On an observer's own-length surface, the observer's own law, written with the amount it reads inside, m_P = 𝓜_in/f_P, gives 2G·m_P/(C²·R) = 1, and with the holding acceleration that law gives, 2ā_P·R/C² = 1; and the surface is exactly where the integral of f · dr from the surface to the observer takes the finite value ln(Λ_x/R). Each of the three is an equivalence, so each of them finds the surface. The statement places nothing where a clock rate reaches zero, and it holds for every observer with a positive clock rate, each at its own clock rate.

**Where it meets established physics: the bridge, then the extension.** The premise of general relativity this touches is the merge: one causal boundary shared by every observer; stated as a premise, the surface R = 2G𝓜/C² is the causal boundary of every observer (as the physics proof of [`merge_of_own_surfaces`](Merge.md#merge_of_own_surfaces) names it; no printed line of the exhibits calls R = 2G𝓜/C² every observer's boundary, `reviews\CHECK-OWNB.md`, K1).

- *The bridge.* For an observer with f_P = 1 (the observer at infinite distance, or an observer joined to it by a path along which the integral of f · dr is zero), m_P = 𝓜_in, and the first conjunct reads R = Λ_P ⟺ R = 2G𝓜_in/C²: its own-length surface is that premise's surface for the amount inside (conjunct (vi) of [`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer)). Observers on platforms have the same condition, for every amount inside and every area radius, exactly when the integral of f · dr between them is zero ([`own_surfaces_one_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L332); [its physics proof](Merge.md#own_surfaces_one_iff_fdr_zero)). Within that domain the premise holds.
- *The extension.* For every observer with f_P ≠ 1, the same equivalence puts its own-length surface at R = 2G𝓜_in/(C²·f_P), the surface on which its own law, with the amount it reads, gives 2G·m_P/(C²·R) = 1 and 2ā_P·R/C² = 1; and observers whose clock rates differ, so that the integral of f · dr between them is not zero, share no such surface (conjunct (iv) of [`own_length_surface_of_every_observer`](#own_length_surface_of_every_observer)). The conservation laws extend the description to every observer, each with its own surface; there the premise of the same surface for every observer does not apply, because the integral of f · dr between the observers is not zero. The burden is on that premise.

**The observation that could decide.** The integral of f · dr between the observer and the surface is read through the clock rates, f_P/f_x (light sent between the platforms, read on each platform's clock), and the amount inside through the holding acceleration on the surface: law (T) gives ā·R² = G·𝓜_in/f_x where the one fixed number gives ā·R² = G·𝓜_in (`doc8\derive\OWN_BOUNDARY.md`, G2.5, item 1). For which surface is an observer's causal boundary, no observation of what an observer receives is yet named that separates the surface shared by every observer from each observer's own (`doc8\derive\OWN_BOUNDARY.md`, G2.5, item 3).

**What it does not show.** As the Lean docstring states it: it places nothing where a clock rate reaches zero, and its reading as the observer's causal boundary is the author's HINT, not made here. The area radius R is read on the rulers; which family of observers in free motion carries one flat grid at a place, for an arbitrary distribution, is not yet understood (the docstring of `own_length_surface_of_every_observer`: RULERS_FROM_CYCLES section 7, item 1; CHECK-DERIV section 5).

**How to calculate with it.** Given an observer's clock rate and, for a surface of equal clock rate, the amount inside and its area radius on the rulers, each of the three tests below decides whether that surface is the observer's own-length surface; the three agree, since each is an equivalence with R = Λ_P.

```
INPUT  f_P > 0    the clock rate of the observer P
       M_in       the complete amount of energy inside the surface of equal clock rate, in A's units
       R > 0      its area radius, read on the rulers (area 4 pi R^2)
       G, C       the constants
       aP         (for the second test) with aP * R^2 = G * m_P     # P's own law on the surface, its own units
       f_x > 0    (for the third test, with M_in > 0) the clock rate on the surface

m_P        := M_in / f_P                       # the amount P reads inside
Lambda_P   := 2 * G * m_P / C^2                # P's own length for it
Lambda_x   := 2 * G * (M_in / f_x) / C^2       # the length read on the surface

test_1 := (2 * G * m_P / (C^2 * R) == 1)                   # <=> R == Lambda_P   (first conjunct)
test_2 := (2 * aP * R / C^2 == 1)                          # <=> R == Lambda_P   (second conjunct)
test_3 := (ln(f_P) - ln(f_x) == ln(Lambda_x / R))          # <=> R == Lambda_P   (third conjunct)

# the observer's own surface:  R = 2 * G * M_in / (C^2 * f_P)
# where f_P is A's clock rate: R = 2 * G * M_in / C^2, the premise's surface
```
