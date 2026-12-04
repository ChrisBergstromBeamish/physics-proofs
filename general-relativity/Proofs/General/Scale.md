# Physics proofs for `Scale.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Scale.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `faller_split`

Lean proof: [line 237](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L237)

**What it proves.** Wherever observers in free motion pass the observer on a platform with a velocity v below C, a step (τ, ξ) of their time and grid splits as −C²τ² + |ξ − τv|² = −C²F (τ + v·ξ/(C²F))² + ξ·hξ, with F = 1 − |v|²/C² > 0 and the rulers h = 1 + v v/(C²F): h v = v/F along the motion and h u = u across it. The time T = t + w(x) is the time of this split exactly when ∇w = v/(C²F), and |v/(C²F)|² = (1 − F)/(C²F²).

**Symbols.**
- E: the places, any real inner-product space; v·ξ is its inner product. The three distance coordinates of the documents are one instance; any other number of distance coordinates is another.
- U: any set of places.
- v(x): the velocity with which the observers in free motion pass the observer on a platform at the place x. It is any function of the place, so every family of observers in free motion is covered.
- C: the speed of light.
- F = 1 − |v|²/C² (`fallerF C v`).
- h: the rulers of the split, h(ξ) = ξ + (v·ξ/(C²F)) v, that is h = 1 + v v/(C²F) (`fallerH C v`).
- τ, ξ: a step of the time and of the grid of the observers in free motion, at a place.
- u: any direction across the motion, v·u = 0.
- w(x): any function of the place; T(t, x) = t + w(x).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hC` |
| G2 | \|v(x)\|² < C² at every place x of U | hypothesis `hv` |

The set U, the velocity v and the function w are any; the statement asks nothing more of them.

**Derivation.**

*Part 1: F is positive.*

1. C² > 0 (G1), so G2 gives |v|²/C² < 1, and &nbsp; F = 1 − |v|²/C² > 0 at every place of U.

*Part 2: the split at a place (`faller_split_place`, Lean line 163).*

2. F ≠ 0 (step 1), so C² − |v|² ≠ 0 and &nbsp; F = (C² − |v|²)/C², C²F = C² − |v|².
3. The left side, expanded: &nbsp; −C²τ² + |ξ − τv|² = −C²τ² + |ξ|² − 2τ v·ξ + τ²|v|².
4. The right side, expanded: &nbsp; −C²F (τ + v·ξ/(C²F))² = −C²Fτ² − 2τ v·ξ − (v·ξ)²/(C²F), &nbsp; and &nbsp; ξ·hξ = |ξ|² + (v·ξ)²/(C²F).
5. The sum of step 4 is −C²Fτ² − 2τ v·ξ + |ξ|², and with C²F = C² − |v|² (step 2) it is &nbsp; −C²τ² + τ²|v|² − 2τ v·ξ + |ξ|², the left side of step 3.
6. Along the motion: &nbsp; h v = v + (|v|²/(C²F)) v = (1 + |v|²/(C² − |v|²)) v = (C²/(C² − |v|²)) v = v/F.
7. Across it: v·u = 0, so &nbsp; h u = u + 0 = u.

*Part 3: the time shared with the observers on platforms.*

8. If T(t, x) = t + w(x) has, at every moment t and every place x of U, the derivative dT = dt + v(x)·dx/(C²F), hold the moment fixed (the Lean takes the moment zero): x ↦ w(x) then has the derivative v(x)·dx/(C²F), that is &nbsp; ∇w = v/(C²F) at every place of U.
9. Conversely, if ∇w = v/(C²F) at every place of U, then at every moment t the function (t, x) ↦ t + w(x) has the derivative &nbsp; dt + v·dx/(C²F).

*Part 4: the size of v/(C²F).*

10. |v|² = C²(1 − F), so &nbsp; |v/(C²F)|² = C²(1 − F)/(C⁴F²) = (1 − F)/(C²F²).

**Result.** At every place of U: F > 0; for every τ and ξ, −C²τ² + |ξ − τv|² = −C²F (τ + v·ξ/(C²F))² + ξ·hξ; h v = v/F; h u = u for every u with v·u = 0. And (dT = dt + v·dx/(C²F) at every moment and every place of U) exactly when (∇w = v/(C²F) at every place of U); and |v/(C²F)|² = (1 − F)/(C²F²) at every place of U. ∎

**What it means.** For every family of observers in free motion, the step they read with their clock and grid, −C²τ² + |ξ − τv|², is at each place the step of the observer on a platform with the clock rate √F of theirs and the rulers h: the factor 1/√F along the motion and none across it. Their time is a time shared with the observers on platforms exactly where ∇w = v/(C²F).

---

## `free_amount_constant`

Lean proof: [line 330](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L330)

**What it proves.** Along the path of an observer in free motion, its energy factor γ times the clock rate f at its place, e = γ f, is the same at every point of the path.

**Symbols.**
- E: the places, any real normed space (the three distance coordinates of the documents are one instance).
- C: the speed of light. The statement puts no condition on it.
- f(x): the clock rate at the place x, compared with the clock of the observer A at infinite distance. It is a function of the place alone: it does not change in time.
- g(x): the acceleration that holds an observer on a platform at x, as a linear map on directions: g(x)(y) is its part along the direction y.
- x(s): the path, with the velocity x′(s). [a, b]: every s between a and b, both ends included, in either order (the Lean's `Set.uIcc a b`). s is any parameter, for instance the time that the observers in free motion share.
- γ(s): the energy factor of the observer in free motion at x(s): the energy that the observer on a platform at its place reads, per unit of its rest energy.
- k(s) = g(x(s))(x′(s))/(C² f(x(s))): the integrand of the integral of f · dr along the path.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | x has the velocity x′(s) at every s of [a, b] | hypothesis `hx` |
| G2 | The clock step at every place of the path: f has at x(s) the derivative g(x(s))/C², that is ∇f = g/C² | hypothesis `hstep` |
| G3 | f(x(s)) ≠ 0 at every s of [a, b] | hypothesis `hf` |
| G4 | The work step: γ′(s) = −γ(s) k(s) at every s of [a, b] | hypothesis `hwork` |

G2 is derived from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323) (for any space of places, at a moment and a place: [`balance_iff_clockStep_anySpace`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L240)). G4 is derived from A3.1 and A3.2 for an arrangement every part of which is still in [`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L175); [`free_amount_constant_derived`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L259) is this theorem with G4 derived that way.

**Derivation.**

1. Along the path, φ(s) = f(x(s)). G1, G2 and the derivative of a composite function: &nbsp; φ′(s) = g(x(s))(x′(s))/C².
2. f(x(s)) ≠ 0 (G3), so g(x(s))(x′(s))/C² = φ(s) k(s): &nbsp; φ′ = φ k. (For C = 0 the Lean's convention for division makes both sides zero.)
3. G4: &nbsp; γ′ = −γ k.
4. `product_constant` (Lean line 289): for every s of [a, b], at every point of [a, s] the product γφ has the derivative &nbsp; γ′φ + γφ′ = −γkφ + γφk = 0.
5. The fundamental theorem of calculus on [a, s]: &nbsp; γ(s)φ(s) − γ(a)φ(a) = ∫ₐˢ 0 = 0.

**Result.** γ(s) f(x(s)) = γ(a) f(x(a)) at every s of [a, b]. ∎

**What it means.** An observer in free motion has the same energy in A's units, e = γ f, at every point of its path: its energy factor rises exactly as the clock rate at its place falls.

---

## `bridge_between_two_places`

The author (3 December 2026): "I feel like we need to make the proof that shows how the curvature of two points derived from f dot dr lets us calculate the change in rulers, mass and scale. This was intuitive to me, but maybe not to the agents."

The author (26 November 2026): "The bridge is f dot dr and the energy required to go from one frame of reference to another."

Lean proof: [line 430](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L430)

**What it proves.** Between any places P and Q joined by a path, the integral of f · dr gives one factor, Γ = f_P/f_Q = exp(−W/C²). The clock rates are in the ratio f_Q/f_P = 1/Γ; the amounts of energy read are in the ratio m_Q/m_P = Γ; the factors multiply, Γ(P, R) = Γ(P, Q)·Γ(Q, R); clocks and amounts are unchanged exactly when W = 0. An observer in free motion with the energy factor γ_P at P reaches Q with γ_Q = γ_P Γ, so the rulers at Q have the factor γ_P Γ along the relative motion and none across it, and they are unchanged exactly when the observer is at rest at Q.

**Symbols.**
- E: the places, any real inner-product space (the three distance coordinates of the documents are one instance).
- G, C, 𝓜: the constants of the Lean's `Setting S`: G, the speed of light C (`S.c`), and the amount of energy 𝓜 in A's units (`S.M`).
- f(x): the clock rate at the place x, compared with the clock of the observer A at infinite distance; a function of the place alone.
- m(x): the amount of energy that the observer on a platform at x reads.
- g(x): the acceleration that holds an observer on a platform at x, as a linear map on directions.
- x(s), s in [a, b]: the path from P = x(a) to Q = x(b), with the velocity x′(s); [a, b] as in the section above. f_P = f(P), f_Q = f(Q), m_P = m(P), m_Q = m(Q).
- W/C² = ∫ₐᵇ g(x(s))(x′(s))/(C² f(x(s))) ds: the integral of f · dr from P to Q, per unit of C² (`fdrIntegral`). W is the work per unit rest amount that carries a body from P to Q on platforms, as the observers on the platforms read it. C > 0, so W and W/C² have the same sign and are zero together.
- Γ = Γ(P, Q) = f_P/f_Q: the bridge's factor (`bridgeFactor`); Γ(P, R) and Γ(Q, R) likewise for any place R.
- γ(s): the energy factor of an observer in free motion along the path, as in the section above; γ_P = γ(a), γ_Q = γ(b).
- v_Q: its velocity as it passes the observer on a platform at Q; F_Q = 1 − |v_Q|²/C².
- h: the rulers of the split at Q, h(ξ) = ξ + (v_Q·ξ/(C²F_Q)) v_Q ([`faller_split`](#faller_split) at v_Q).
- u: any direction across the motion, v_Q·u = 0 (the Lean's `w`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | x has the velocity x′(s) at every s of [a, b] | hypothesis `hx` |
| G3 | The clock step at every place of the path: ∇f = g/C² at x(s) | hypothesis `hstep` |
| G4 | f(x(s)) > 0 at every s of [a, b] | hypothesis `hpos` |
| G5 | g(x(s))(x′(s))/(C² f(x(s))) is continuous on [a, b] | hypothesis `hk` |
| G6 | Conservation at P: f_P · m_P = 𝓜 | hypothesis `hmP` |
| G7 | Conservation at Q: f_Q · m_Q = 𝓜 | hypothesis `hmQ` |

For part (iii), for every γ and every v_Q:

| | Statement | In the Lean |
|---|---|---|
| G8 | The work step along the path: γ′(s) = −γ(s) g(x(s))(x′(s))/(C² f(x(s))) at every s of [a, b] | first premise of part (iii) (`hwork` in the proof) |
| G9 | The energy factor at Q is that of the speed there: γ_Q² (1 − \|v_Q\|²/C²) = 1 | second premise of part (iii) (`hγv` in the proof) |

G3 is derived from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323). G8 is derived from A3.1 and A3.2 for an arrangement every part of which is still in [`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L175); [`bridge_between_two_places_derived`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L294) is the bridge with G8 derived that way. G9 is the energy factor of a speed, from special relativity at the place (derived from its anchors in [`ob4_hypotheses_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L750)).

**Derivation.**

*Part 1: the factor from the integral of f · dr (conjunct (0)).*

1. Along the path, φ(s) = f(x(s)). G2, G3 and the derivative of a composite function: &nbsp; φ′(s) = g(x(s))(x′(s))/C².
2. [`clock_ratio_eq_fdr_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L47) with step 1, G4 and G5: &nbsp; ln(f_Q/f_P) = ∫ₐᵇ g(x(s))(x′(s))/(C² f(x(s))) ds = W/C².
3. f_Q/f_P > 0 (G4), so &nbsp; f_Q/f_P = exp(W/C²).
4. &nbsp; Γ = f_P/f_Q = (f_Q/f_P)⁻¹ = exp(−W/C²).

*Part 2: the clock rates (i).*

5. Steps 3 and 4: &nbsp; f_Q/f_P = exp(W/C²) = (exp(−W/C²))⁻¹ = Γ⁻¹.

*Part 3: the amounts read (ii).*

6. m_P ≠ 0: otherwise G6 gives 𝓜 = 0, against G1.
7. [`lengthOf_between`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L165) with G6, G7 and step 3: there f_P ≠ 0, f_Q ≠ 0, m_P = 𝓜/f_P, m_Q = 𝓜/f_Q and exp(−W/C²) = f_P/f_Q, so the lengths Λ = 2G m/C² of the amounts read satisfy &nbsp; Λ_Q = Λ_P · exp(−W/C²).
8. 2G/C² ≠ 0 (G1), so m_Q = m_P · exp(−W/C²), and with steps 4 and 6: &nbsp; m_Q/m_P = exp(−W/C²) = Γ.

*Part 4: the factors multiply (iv).*

9. For every place R, with f_Q ≠ 0 (G4): &nbsp; Γ(P, Q) · Γ(Q, R) = (f_P/f_Q)(f_Q/f_R) = f_P/f_R = Γ(P, R).

*Part 5: unchanged exactly when W = 0 (v).*

10. [`same_clock_iff_fdr_integral_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L65) with step 1, G4 and G5: &nbsp; W = 0 ⟺ f_Q = f_P.
11. Step 8, with m_P ≠ 0 (step 6): &nbsp; m_Q = m_P ⟺ exp(−W/C²) = 1 ⟺ W = 0.

*Part 6: the observer in free motion, and the rulers at Q (iii).* Take any γ and v_Q with G8 and G9.

12. [`free_amount_constant`](#free_amount_constant) with G2, G3, G4 (so f ≠ 0 on the path) and G8: γ_Q f_Q = γ_P f_P, so &nbsp; γ_Q = γ_P · f_P/f_Q = γ_P Γ.
13. G9 reads γ_Q² F_Q = 1, so F_Q ≠ 0 and &nbsp; 1/F_Q = γ_Q² = (γ_P Γ)².
14. |v_Q|² = C²(1 − F_Q) and F_Q = γ_Q⁻² (step 13): &nbsp; |v_Q|² = C²(1 − (γ_P Γ)⁻²).
15. `faller_split_place` (Part 2 of [`faller_split`](#faller_split), the split at a place) at v_Q, with F_Q ≠ 0: &nbsp; h v_Q = v_Q/F_Q = (γ_P Γ)² v_Q, &nbsp; and h u = u for every u with v_Q·u = 0.
16. If v_Q = 0, G9 gives γ_Q² = 1, that is (γ_P Γ)² = 1. If (γ_P Γ)² = 1, step 14 gives |v_Q|² = 0, so v_Q = 0. So &nbsp; v_Q = 0 ⟺ (γ_P Γ)² = 1.
17. If h ξ = ξ for every ξ, then at ξ = v_Q step 15 gives ((γ_P Γ)² − 1) v_Q = 0; were v_Q ≠ 0, this would give (γ_P Γ)² = 1 and step 16 would give v_Q = 0; so v_Q = 0. If v_Q = 0, then h ξ = ξ + 0 = ξ for every ξ. So &nbsp; (h ξ = ξ for every ξ) ⟺ v_Q = 0.

**Result.**

- Γ = exp(−W/C²);
- f_Q/f_P = Γ⁻¹;
- m_Q/m_P = Γ;
- Γ(P, R) = Γ(P, Q) · Γ(Q, R) for every place R;
- W = 0 ⟺ f_Q = f_P, and W = 0 ⟺ m_Q = m_P;
- for every γ and v_Q with G8 and G9: γ_Q = γ_P Γ; |v_Q|² = C²(1 − (γ_P Γ)⁻²); h v_Q = (γ_P Γ)² v_Q; h u = u for every u with v_Q·u = 0; v_Q = 0 ⟺ (γ_P Γ)² = 1; and (h ξ = ξ for every ξ) ⟺ v_Q = 0. ∎

**What it means.** The integral of f · dr between any places is the one number that fixes the change from P to Q of the scale of time (the clock rates), of the amount of energy each observer reads, and, through the motion it gives an observer in free motion, of the rulers along that motion. Clocks and amounts are unchanged exactly where that integral is zero.

**How to calculate with it.** Given the integral of f · dr from P to Q along any path, the steps below give the change of the clocks, of the amounts, of every reading and of the rulers. The lines marked (0) to (v) are the conjuncts above. The conversions of readings follow from A3.2 and the clock rate: an energy read where the clock rate is f enters A's units as f times the reading, and a duration read on a clock of rate f is that duration divided by f in A's time. The rulers are [`bridge_between_two_places_at_rest`](#bridge_between_two_places_at_rest) and, at every moment, [`carrier_at_place`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L738). The curvature is [`clock_curv_from_factor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CurvatureAlongPaths.lean#L307).

```
INPUT  W      the integral of f . dr from P to Q along any path: the work per unit rest amount
              that carries a body from P to Q on platforms, as the observers there read it
       C      the speed of light
       n      (for the rulers) a direction of relative motion at the place of the lower clock rate

Gamma := exp(-W / C^2)                              # (0): Gamma(P, Q) = f_P / f_Q

# the scale of time
clock_rate_Q_over_P  := 1 / Gamma                   # (i)
duration_on_P_clock  := Gamma * duration_on_Q_clock

# the amount of energy each observer reads, and every reading carried from Q's units to P's
amount_read_Q        := Gamma * amount_read_P       # (ii)
energy_in_P_units    := energy_read_by_Q / Gamma    # also amounts and frequencies
length_in_P_units    := length_read_by_Q            # no factor in this change of units

# the rulers, from the observer in free motion that carries the higher clock rate's energy factor
if Gamma >= 1:  place := Q;  k := Gamma             # it passes Q carrying P's energy factor
else:           place := P;  k := 1 / Gamma         # it passes P carrying Q's energy factor
speed_of_carrier     := C * sqrt(1 - 1 / k^2)       # along n, on the platform's instruments
ruler_along_n        := k     # a step of the platform along n: the platform reads k per 1 on the carrier's rods
ruler_across_n       := 1     # the same reading
platform_clock_in_carrier_account := 1 / k

# a chain P0, P1, ..., PN (the transitive argument)                          # (iv)
Gamma_total := product over the links of Gamma(P_{j-1}, P_j)   # = exp(-(sum of W over the links) / C^2)

# clocks and amounts are unchanged exactly when W == 0 (Gamma == 1)          # (v)

# the curvature at a place p, in a direction n (a straightest path x(s) of the rulers, x(0) = p, x'(0) = n)
C_n(p) := second derivative in s of exp(W(p -> x(s)) / C^2), at s = 0
```

---

## `bridge_between_two_places_at_rest`

Lean proof: [line 582](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L582)

**What it proves.** The bridge for the observer let go at rest at P: it reaches Q with the energy factor γ_Q = Γ and |v_Q|² = C²(1 − Γ⁻²), the rulers at Q have the factor Γ along the relative motion and none across it, the observer is at rest at Q exactly when W = 0, the rulers are unchanged exactly when W = 0, and W ≤ 0.

**Symbols.** As in [`bridge_between_two_places`](#bridge_between_two_places).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | x has the velocity x′(s) at every s of [a, b] | hypothesis `hx` |
| G3 | The clock step at every place of the path: ∇f = g/C² at x(s) | hypothesis `hstep` |
| G4 | f(x(s)) > 0 at every s of [a, b] | hypothesis `hpos` |
| G5 | g(x(s))(x′(s))/(C² f(x(s))) is continuous on [a, b] | hypothesis `hk` |
| G6 | Conservation at P: f_P · m_P = 𝓜 | hypothesis `hmP` |
| G7 | Conservation at Q: f_Q · m_Q = 𝓜 | hypothesis `hmQ` |

For part (iii), for every γ and every v_Q:

| | Statement | In the Lean |
|---|---|---|
| G8 | Let go at rest at P: γ_P = 1 (P's own units) | first premise of part (iii) (`hγ0` in the proof) |
| G9 | The work step along the path: γ′(s) = −γ(s) g(x(s))(x′(s))/(C² f(x(s))) at every s of [a, b] | second premise of part (iii) (`hwork` in the proof) |
| G10 | The energy factor at Q is that of the speed there: γ_Q² (1 − \|v_Q\|²/C²) = 1 | third premise of part (iii) (`hγv` in the proof) |

Where G3, G9 and G10 come from: as G3, G8 and G9 of the bridge.

**Derivation.**

1. [`bridge_between_two_places`](#bridge_between_two_places) with G1 to G7 gives its conjuncts (0), (i), (ii), (iv) and (v), and with G9 and G10 its part (iii): γ_Q = γ_P Γ; |v_Q|² = C²(1 − (γ_P Γ)⁻²); h v_Q = (γ_P Γ)² v_Q; h u = u across; v_Q = 0 ⟺ (γ_P Γ)² = 1; (h ξ = ξ for every ξ) ⟺ v_Q = 0.
2. Put γ_P = 1 (G8): &nbsp; γ_Q = Γ, &nbsp; |v_Q|² = C²(1 − Γ⁻²), &nbsp; h v_Q = Γ² v_Q, &nbsp; v_Q = 0 ⟺ Γ² = 1.
3. Γ = exp(−W/C²) > 0 (conjunct (0)).
4. If W = 0, then Γ = e⁰ = 1, Γ² = 1, and v_Q = 0 (step 2). If v_Q = 0, then Γ² = 1, so (Γ − 1)(Γ + 1) = 0; Γ + 1 > 0 (step 3), so Γ = 1, exp(−W/C²) = 1 and W = 0. So &nbsp; W = 0 ⟺ v_Q = 0.
5. Step 1's last equivalence and step 4: &nbsp; (h ξ = ξ for every ξ) ⟺ W = 0.
6. |v_Q|² ≥ 0, so C²(1 − Γ⁻²) ≥ 0 (step 2), and C² > 0 gives Γ⁻² ≤ 1. Γ⁻¹ > 0 (step 3), so Γ⁻¹ ≤ 1 and Γ ≥ 1. Then exp(−W/C²) ≥ 1 = e⁰, and exp is increasing: −W/C² ≥ 0, &nbsp; W ≤ 0.

**Result.** Conjuncts (0), (i), (ii), (iv) and (v) of the bridge; and for every γ and v_Q with G8, G9 and G10: γ_Q = Γ; |v_Q|² = C²(1 − Γ⁻²); h v_Q = Γ² v_Q; h u = u for every u with v_Q·u = 0; W = 0 ⟺ v_Q = 0; (h ξ = ξ for every ξ) ⟺ W = 0; and W ≤ 0. ∎

**What it means.** An observer let go at rest at P reaches every place Q of its free path with the energy factor Γ that the integral of f · dr gives, so the rulers at Q carry the factor Γ along its motion and none across it, and they are unchanged exactly where that integral is zero. Let go at rest, it reaches only places whose clock rate is not higher than P's.

---

## `joined_rods_from_bridge`

Lean proof: [line 714](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L714)

**What it proves.** For a family of observers in free motion that moves with the bridge's speed and shares a time with the observers on platforms, the rods of the observers on platforms are h = 1 + (Γ² − 1) n n, with Γ = f_P/f and n the direction of the motion: the factor Γ along the motion and none across it. The clock share of the observer on a platform in the family's time is F = Γ⁻².

**Symbols.**
- E: the places, any real inner-product space; its inner product is read as the flat grid of the rods that the observers in free motion carry.
- C, U, F, h, w, T: as in [`faller_split`](#faller_split).
- f(y): the clock rate at the place y.
- f_P: a reference value of the clock rate, any observer's; none is chosen.
- Γ = f_P/f(y), at each place y of U.
- v(y): the velocity of the observers in free motion passing the observer on a platform at y, in any direction (not only along the force).
- n: a unit direction with v = |v| n, the direction of the motion. Where v = 0, every unit n serves.
- u: any direction across the motion, v·u = 0.
- The joined rods: h_Γ(ξ) = ξ + (Γ² − 1)(n·ξ) n, that is h_Γ = 1 + (Γ² − 1) n n (`joinedRods Γ n`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hC` |
| G2 | f(y) > 0 at every place y of U | hypothesis `hf` |
| G3 | f_P > 0 | hypothesis `hfP` |
| G4 | The bridge's speed: \|v(y)\|² = C²(1 − Γ⁻²) at every place y of U | hypothesis `hv` |
| G5 | The time the family shares with the observers on platforms: ∇w = v/(C²F) at every place of U | hypothesis `hw` |

G4 is the speed that [`bridge_between_two_places_at_rest`](#bridge_between_two_places_at_rest) gives an observer let go at rest where the clock rate is f_P.

**Derivation.**

1. Γ = f_P/f(y) > 0 (G2, G3), so Γ⁻² > 0, and G4 with C² > 0 (G1) gives &nbsp; |v|² = C² − C²Γ⁻² < C² at every place of U.
2. [`faller_split`](#faller_split) with G1 and step 1, and the function w: at every place of U, F > 0; the split −C²τ² + |ξ − τv|² = −C²F (τ + v·ξ/(C²F))² + ξ·hξ; h v = v/F; h u = u across; (dT = dt + v·dx/(C²F) at every moment and place of U) ⟺ (∇w = v/(C²F) on U); and |v/(C²F)|² = (1 − F)/(C²F²).
3. G5 and the equivalence of step 2: &nbsp; dT = dt + v·dx/(C²F) at every moment and every place of U.
4. G4: &nbsp; F = 1 − |v|²/C² = 1 − (1 − Γ⁻²) = Γ⁻², so 1/F = Γ².
5. Step 2 and step 4: &nbsp; h v = v/F = Γ² v.
6. For a unit n with v = |v| n: v·ξ = |v| (n·ξ), and by G4 and step 4, |v|²/(C²F) = (1 − Γ⁻²) Γ² = Γ² − 1. So &nbsp; h ξ = ξ + (v·ξ/(C²F)) v = ξ + (|v|²/(C²F)) (n·ξ) n = ξ + (Γ² − 1)(n·ξ) n.

**Result.** At every place y of U, with Γ = f_P/f(y): F > 0; F = Γ⁻²; for every τ and ξ, −C²τ² + |ξ − τv|² = −C²F (τ + v·ξ/(C²F))² + ξ·hξ; at every moment t, (t, x) ↦ t + w(x) has at (t, y) the derivative dt + v·dx/(C²F); |v/(C²F)|² = (1 − F)/(C²F²); h v = Γ² v; h u = u for every u with v·u = 0; and for every unit n with v = |v| n, h ξ = ξ + (Γ² − 1)(n·ξ) n for every ξ. ∎

**What it means.** The rods of the observers on platforms, joined through the bridge into the flat grid of a family of observers in free motion with a shared time, are h = 1 + (Γ² − 1) n n: they depend only on the clock ratio f/f_P and on the direction of the motion.

---

## `joined_rods_scale_free`

Lean proof: [line 972](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L972)

**What it proves.** Multiplying every clock rate and the reference value by any factor λ > 0 leaves the joined rods as they were; and, with a direction u ≠ 0 across n, the map β²Γ² n n + β(1 − n n) of the joined rods equals the joined rods of some factor Γ′ exactly when β = 1.

**Symbols.**
- E: any real inner-product space.
- f, f_P: any real numbers (the clock rate and the reference value; the positive ones are the clock rates, and the statement asks nothing of their sign); Γ = f_P/f.
- n: any vector of E, the direction of the joined rods.
- h_Γ(ξ) = ξ + (Γ² − 1)(n·ξ) n: the joined rods (`joinedRods Γ n`).
- B_β(ξ) = β²Γ²(n·ξ) n + β (ξ − (n·ξ) n), that is β²Γ² n n + β(1 − n n): the β-map of the joined rods (`betaRods β Γ n`).
- λ: a factor on every clock rate and on the reference value (the Lean's `N`).
- β: any real number.
- u: a direction across n.

**Given.** The statement has two parts, each with its own premises.

| | Statement | In the Lean |
|---|---|---|
| G1 | λ > 0 | premise of the first part |
| G2 | u ≠ 0 | premise of the second part |
| G3 | n·u = 0 | premise of the second part |

A u with G2 and G3 exists in every space of two or more distance coordinates ([`exists_across`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L942)).

**Derivation.**

*Part 1: free of the scale.*

1. λ ≠ 0 (G1), so &nbsp; λ f_P/(λ f) = f_P/f &nbsp; (when f = 0 both sides are zero by the Lean's convention for division). So the joined rods of (λ f, λ f_P) are those of (f, f_P), for every ξ.

*Part 2: the bridge removes the β-family.*

2. Suppose there is a Γ′ with B_β(ξ) = h_Γ′(ξ) for every ξ. At ξ = u, n·u = 0 (G3): B_β(u) = β u and h_Γ′(u) = u. So (β − 1) u = 0, and u ≠ 0 (G2) gives &nbsp; β = 1.
3. If β = 1, take Γ′ = Γ: &nbsp; B₁(ξ) = Γ²(n·ξ) n + ξ − (n·ξ) n = ξ + (Γ² − 1)(n·ξ) n = h_Γ(ξ) &nbsp; for every ξ.

**Result.** For every λ > 0 and every ξ, h_(λ f_P/(λ f))(ξ) = h_(f_P/f)(ξ); and for every β and every u with u ≠ 0 and n·u = 0: (there is a Γ′ with B_β(ξ) = h_Γ′(ξ) for every ξ) ⟺ β = 1. ∎

**What it means.** The joined rods do not change when every clock rate and the reference value are multiplied by the same factor. Of the β-family of rods, only β = 1 has the joined form: where the bridge joins the rods, no β freedom is left.
