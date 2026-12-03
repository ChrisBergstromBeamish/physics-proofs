# Physics proofs for `Motion.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Motion.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `free_amount_constant_from_conservation`

Lean proof: [line 161](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L161)

**What it proves.** From A3.1 and A3.2, a probe in free motion has the same e = γ f at every point of its path; and with the clock step this gives the work step, dγ/ds = −γ g(x′)/(C² f), that [`free_amount_constant`](Scale.md#free_amount_constant) and the bridge carry as a hypothesis.

**Symbols.**
- E: the places, any real normed space (the three distance coordinates of the documents are one instance).
- C: the speed of light. The statement puts no condition on it.
- f(x): the clock rate at the place x, compared with the clock of the observer A at infinite distance; a function of the place alone.
- g(x): the acceleration that holds an observer on a platform at x, as a linear map on directions.
- x(t): the path of the probe in free motion, t any parameter of the path; x′ its velocity.
- γ(t): the probe's energy factor at x(t): the energy that the observer on a platform at its place reads, per unit of its rest energy.
- μ: the rest amount of the probe.
- M(t, μ): the complete amount of energy of the closed system, in A's units, with the probe of rest amount μ at the point t of its path.
- I: any set of values of the path's parameter that contains a.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | a lies in I | hypothesis `ha` |
| G2 | A3.1: M(t, μ) = M(a, μ) for every t in I and every μ | hypothesis `hcons` |
| G3 | A3.2 with the class: μ ↦ M(t, μ) has at μ = 0 the derivative γ(t) f(x(t)), for every t in I | hypothesis `hentry` |

For the second part, at a value s of the parameter:

| | Statement | In the Lean |
|---|---|---|
| G4 | I is a neighbourhood of s | first premise of the second part |
| G5 | x has the velocity x′(s) at s | second premise |
| G6 | The clock step at x(s): ∇f = g/C² | third premise |
| G7 | f(x(s)) ≠ 0 | fourth premise |

G3 is A3.2 (the probe's entry enters A's amount as f times its reading γμ) with the class: every part of the arrangement is still, so no entry other than the probe's changes while the probe moves, and the derivative of the complete amount in μ at zero is γ f at the probe's place. A clock rate that does not change in time is not enough for G3: an arrangement whose clock rates stay the same while parts of it move (a body that turns, a steady current of energy) is not in the class. G6 is derived from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L246).

**Derivation.**

*Part 1: e = γ f is the same at every point of the path.*

1. Take t in I. G2 says that μ ↦ M(t, μ) and μ ↦ M(a, μ) are the same function.
2. So they have the same derivative at μ = 0. By G3 at t, and at a (which lies in I, G1), and since a derivative is unique: &nbsp; γ(t) f(x(t)) = γ(a) f(x(a)).

*Part 2: with the clock step, the work step.*

3. Along the path, φ(σ) = f(x(σ)). G5, G6 and the derivative of a composite function: &nbsp; φ′(s) = g(x(s))(x′(s))/C².
4. φ is continuous at s and φ(s) ≠ 0 (G7), so φ ≠ 0 near s; I is a neighbourhood of s (G4), so by Part 1, near s: &nbsp; γ(σ) = e_a/φ(σ), with e_a = γ(a) f(x(a)).
5. So γ has at s the derivative of e_a/φ: &nbsp; γ′(s) = −e_a φ′(s)/φ(s)².
6. e_a = γ(s) φ(s) (Part 1 at s), and step 3: &nbsp; γ′(s) = −γ(s) φ′(s)/φ(s) = −γ(s) g(x(s))(x′(s))/(C² f(x(s))). (For C = 0 the Lean's convention for division makes both sides zero.)

**Result.** γ(t) f(x(t)) = γ(a) f(x(a)) for every t in I; and at every s with G4 to G7, γ has the derivative −γ(s) g(x(s))(x′(s))/(C² f(x(s))) at s. ∎

**What it means.** Conservation of the complete amount (A3.1), with the way each entry enters it (A3.2), keeps the energy of a probe in free motion in A's units, γ f, the same along its whole path; with the clock step this is the work step, so the work step is derived and is not an assumption.

---

## `bridge_between_two_places_derived`

Lean proof: [line 236](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L236)

**What it proves.** The bridge for the observer let go at rest at P ([`bridge_between_two_places_at_rest`](Scale.md#bridge_between_two_places_at_rest)), with its work step replaced by A3.1 and A3.2: Γ = exp(−W/C²), the clock rates in the ratio 1/Γ, the amounts read in the ratio Γ, the factors multiply, clocks and amounts unchanged exactly when W = 0; the observer reaches Q with γ_Q = Γ and |v_Q|² = C²(1 − Γ⁻²), the rulers at Q have the factor Γ along the relative motion and none across it, the observer is at rest at Q exactly when W = 0, and then the rulers are unchanged.

**Symbols.** As in [`bridge_between_two_places`](Scale.md#bridge_between_two_places), and M(t, μ), μ, I as in the section above (with the observer in free motion as the probe).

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
| G8 | I is a neighbourhood of every s of [a, b] | hypothesis `hI` |

For part (iii), for every γ, every v_Q and every M:

| | Statement | In the Lean |
|---|---|---|
| G9 | Let go at rest at P: γ_P = 1 | first premise of part (iii) |
| G10 | A3.1: M(t, μ) = M(a, μ) for every t in I and every μ | second premise |
| G11 | A3.2 with the class: μ ↦ M(t, μ) has at μ = 0 the derivative γ(t) f(x(t)), for every t in I | third premise |
| G12 | The energy factor at Q is that of the speed there: γ_Q² (1 − \|v_Q\|²/C²) = 1 | fourth premise |

G11 carries the class of [`free_amount_constant_from_conservation`](#free_amount_constant_from_conservation): every part of the arrangement is still.

**Derivation.**

1. [`bridge_between_two_places_at_rest`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L576) with G1 to G7 gives its conjuncts (0), (i), (ii), (iv) and (v), and its part (iii) for every γ and v_Q with γ_P = 1, the work step along the path and G12.
2. a lies in I: I is a neighbourhood of a (G8 at s = a).
3. For every s of [a, b], [`free_amount_constant_from_conservation`](#free_amount_constant_from_conservation) with step 2, G10 and G11, and at s with G8, G2, G3 and f(x(s)) ≠ 0 (G4), gives the work step at s: &nbsp; γ′(s) = −γ(s) g(x(s))(x′(s))/(C² f(x(s))).
4. So part (iii) of step 1 applies, with G9, step 3 and G12: &nbsp; γ_Q = Γ; |v_Q|² = C²(1 − Γ⁻²); h v_Q = Γ² v_Q; h u = u for every u with v_Q·u = 0; W = 0 ⟺ v_Q = 0; and (h ξ = ξ for every ξ) ⟺ W = 0.
5. If v_Q = 0, then W = 0 (step 4), and so h ξ = ξ for every ξ (step 4).

**Result.** Γ = exp(−W/C²); f_Q/f_P = Γ⁻¹; m_Q/m_P = Γ; Γ(P, R) = Γ(P, Q) · Γ(Q, R) for every place R; W = 0 ⟺ f_Q = f_P; W = 0 ⟺ m_Q = m_P; and for every γ, v_Q and M with G9 to G12: γ_Q = Γ; |v_Q|² = C²(1 − Γ⁻²); h v_Q = Γ² v_Q; h u = u for every u with v_Q·u = 0; W = 0 ⟺ v_Q = 0; and if v_Q = 0, then h ξ = ξ for every ξ. ∎

**What it means.** The bridge stands on A3.1, A3.2, the clock step, conservation f · m = 𝓜 and special relativity at a place only: its work step is no longer a hypothesis.

---

## `free_amount_rate`

Lean proof: [line 312](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L312)

**What it proves.** Along the path of an observer in free motion on which the work step in its moving form holds, d/dT (γ f) = γ ∂_T f, and d/dT ln(γ f) = ∂_T f / f wherever γ ≠ 0.

**Symbols.**
- E: the places, any real normed space.
- C: the speed of light. The statement puts no condition on it.
- f(T, x): the clock rate at the moment T and the place x; ∂_T f: its derivative in the moment (the Lean's `fT`).
- g(T, x): the acceleration that holds an observer on a platform at x at the moment T, as a linear map on directions.
- I: any set of moments.
- x(T): the path of the observer in free motion, with the velocity x′(T).
- γ(T): its energy factor.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | x has the velocity x′(T) at every T in I | hypothesis `hx` |
| G2 | f has at (T, x(T)) the derivative ∂_T f · dT + g(T, x(T))(dx)/C²: its part in the moment is ∂_T f, and its part in the place is the clock step ∇ₓf = g/C² at that moment | hypothesis `hstep` |
| G3 | f(T, x(T)) ≠ 0 at every T in I | hypothesis `hf` |
| G4 | The work step in its moving form: γ′(T) = −γ(T) g(T, x(T))(x′(T))/(C² f(T, x(T))) at every T in I | hypothesis `hwork` |

The clock step in G2 is stated at each moment in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L246). For an arrangement every part of which is still, G4 is derived ([`free_amount_constant_from_conservation`](#free_amount_constant_from_conservation)); for an arrangement that changes in time it waits on the probe's exchange with the entries that change (the document "Conservation Requires That Changes Are Instantaneous"), and the Lean carries it as a hypothesis.

**Derivation.**

1. The path in moments and places, T ↦ (T, x(T)), has the velocity (1, x′(T)) (G1).
2. φ(T) = f(T, x(T)). G2 and the derivative of a composite function: &nbsp; φ′(T) = ∂_T f + g(T, x(T))(x′(T))/C².
3. The derivative of the product, with G4 and f ≠ 0 (G3): &nbsp; (γφ)′ = γ′φ + γφ′ = −γ g(T, x(T))(x′(T))/C² + γ ∂_T f + γ g(T, x(T))(x′(T))/C² = γ ∂_T f. (For C = 0 the Lean's convention for division makes the terms in g zero.)
4. If γ(T) ≠ 0, then γφ ≠ 0 (G3), and &nbsp; (ln(γφ))′ = (γφ)′/(γφ) = γ ∂_T f/(γ f) = ∂_T f/f.

**Result.** At every T in I: d/dT [γ(T) f(T, x(T))] = γ(T) ∂_T f(T, x(T)); and if γ(T) ≠ 0, d/dT ln(γ(T) f(T, x(T))) = ∂_T f(T, x(T))/f(T, x(T)). ∎

**What it means.** The energy of an observer in free motion in A's units, γ f, changes along its path only as the clock rate at its place changes in time. Where the clock rate does not change in time it is the same at every point of the path: that instance, ∂_T f = 0, is `free_amount_rate_still` (Lean line 346), the statement of [`free_amount_constant`](Scale.md#free_amount_constant).

---

## `moving_observer_reads`

Lean proof: [line 443](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L443)

**What it proves.** An observer P in any motion at a place, with the velocity u relative to the observer on a platform there and γ the energy factor of its speed: its clock rate in A's units is f_x/γ; every amount its law holds is γ m_x, and its length is γ times the platform's; its rulers have the factor γ along its motion and none across it; its clock rate equals the platform's exactly when u = 0. When its motion was produced by the f · dr of a free path from rest, γ is the bridge's Γ = exp(−W/C²).

**Symbols.**
- E: the places, any real inner-product space.
- G, C, 𝓜: the constants of the Lean's `Setting S` (C is `S.c`, 𝓜 is `S.M`).
- f_x: the clock rate, in A's units, of the observer on a platform at the place at that moment (the Lean's `fx`); m_x: the amount its law holds (`mx`).
- u: the velocity of P relative to the observer on the platform; P is in free motion or pushed, in any motion.
- γ = 1/√(1 − |u|²/C²): the energy factor of the speed |u| (`energyFactor S.c u`, the function `gam` of SR-1 with κ = 1/C²).
- F = 1 − |u|²/C²; h: the rulers of the split at u, h(ξ) = ξ + (u·ξ/(C²F)) u; h₋ᵤ: the same at −u ([`faller_split`](Scale.md#faller_split)).
- τ: a duration on the platform's clock; ξ: a step of the grid.
- m_P: an amount with (f_x/γ) · m_P = 𝓜; Λ(m) = 2G m/C²: the length of the amount m (`lengthOf`).
- For the last part: f₀ and g, the clock rate of an arrangement (a function of the place alone) and its holding acceleration; y(s), s in [a, b], a path from y(a) to P's place y(b), with the velocity y′(s); γ₀(s), the energy factor of P along that path; M(t, μ) and I as in [`free_amount_constant_from_conservation`](#free_amount_constant_from_conservation); W/C² = ∫ₐᵇ g(y(s))(y′(s))/(C² f₀(y(s))) ds; Γ(y(a), y(b)) = f₀(y(a))/f₀(y(b)).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | f_x > 0 | hypothesis `hfx` |
| G3 | Conservation at the place: f_x · m_x = 𝓜 | hypothesis `hmx` |
| G4 | \|u\|² < C² | hypothesis `hu` |

For the last part, for every f₀, g, y, y′, a, b, I, γ₀ and M:

| | Statement | In the Lean |
|---|---|---|
| G5 | y has the velocity y′(s) at every s of [a, b] | premise 1 |
| G6 | The clock step of f₀ at every place of the path: ∇f₀ = g/C² at y(s) | premise 2 |
| G7 | f₀(y(s)) > 0 at every s of [a, b] | premise 3 |
| G8 | g(y(s))(y′(s))/(C² f₀(y(s))) is continuous on [a, b] | premise 4 |
| G9 | I is a neighbourhood of every s of [a, b] | premise 5 |
| G10 | f₀(y(b)) = f_x: the arrangement's clock rate at P's place is the platform's | premise 6 |
| G11 | P was let go at rest at y(a): γ₀(a) = 1 | premise 7 |
| G12 | A3.1: M(t, μ) = M(a, μ) for every t in I and every μ | premise 8 |
| G13 | A3.2 with the class: μ ↦ M(t, μ) has at μ = 0 the derivative γ₀(t) f₀(y(t)), for every t in I | premise 9 |
| G14 | The energy factor at the end is that of the speed \|u\|: γ₀(b)² (1 − \|u\|²/C²) = 1 | premise 10 |

**Derivation.**

*Part 1: the energy factor (`energyFactor_facts`, Lean line 388).*

1. C² > 0 (G1), so G4 gives |u|²/C² < 1 and 1 − |u|²/C² > 0. Then γ = 1/√(1 − |u|²/C²) > 0, and &nbsp; γ² F = 1 &nbsp; (`gam_sq`). √(1 − |u|²/C²) ≤ 1, so &nbsp; γ ≥ 1.

*Part 2: the clock.*

2. [`moving_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L378) (SR-L8): while the platform's clock reads τ, P's clock reads &nbsp; γ(τ − (1/C²)|u|(|u|τ)) = γτ(1 − |u|²/C²) = γτ/γ² = τ/γ &nbsp; (step 1).
3. f_x/γ > 0 (G2, step 1), and f_x/γ ≤ f_x (γ ≥ 1).

*Part 3: the amount P's law holds.*

4. Take any m_P with (f_x/γ) · m_P = 𝓜. (f_x/γ)/f_x = 1/γ = exp(−ln γ), so [`lengthOf_between`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L128) with G3 gives &nbsp; Λ(m_P) = Λ(m_x) · exp(ln γ) = γ Λ(m_x).
5. (f_x/γ) · m_P = 𝓜 = f_x m_x = (f_x/γ)(γ m_x) (G3), and f_x/γ ≠ 0: &nbsp; m_P = γ m_x.

*Part 4: the rulers.*

6. |−u| = |u|, so F is the same at u and −u, and &nbsp; h₋ᵤ(ξ) = ξ + ((−u)·ξ/(C²F))(−u) = h(ξ).
7. `faller_split_place` at −u (F ≠ 0 by step 1): −C²τ² + |ξ − τ(−u)|² = −C²F(τ + (−u)·ξ/(C²F))² + ξ·h₋ᵤξ; with step 6: &nbsp; −C²τ² + |ξ + τu|² = −C²F(τ − u·ξ/(C²F))² + ξ·hξ.
8. `faller_split_place` at u: &nbsp; h u = u/F = γ² u &nbsp; (step 1), and h w = w for every w with u·w = 0.

*Part 5: the same clock rate exactly when u = 0.*

9. If u = 0, then γ = 1/√1 = 1 and f_x/γ = f_x. If f_x/γ = f_x, then γ = 1 (f_x ≠ 0), and γ²F = 1 (step 1) gives |u|²/C² = 0, so u = 0.

*Part 6: the motion produced by the f · dr of a free path from rest.*

10. The amounts 𝓜/f₀ meet f₀ · (𝓜/f₀) = 𝓜 wherever f₀ > 0 (G7). [`bridge_between_two_places_derived`](#bridge_between_two_places_derived) for f₀, g, the path y and these amounts, with G1, G5 to G9, and for its part (iii) G11, G12, G13 and G14 (v_Q = u): &nbsp; γ₀(b) = Γ(y(a), y(b)) &nbsp; and &nbsp; Γ(y(a), y(b)) = exp(−W/C²).
11. γ²(1 − |u|²/C²) = 1 (step 1) and Γ(y(a), y(b))² (1 − |u|²/C²) = 1 (G14 and step 10); 1 − |u|²/C² ≠ 0, so γ² = Γ(y(a), y(b))². γ > 0 and Γ(y(a), y(b)) = f₀(y(a))/f₀(y(b)) > 0 (G7), so &nbsp; γ = Γ(y(a), y(b)) = exp(−W/C²).
12. With G10: &nbsp; f_x/γ = f_x · f₀(y(b))/f₀(y(a)) = f_x²/f₀(y(a)).

**Result.**

- γ ≥ 1 and γ² F = 1;
- for every τ: γ(τ − (1/C²)|u|(|u|τ)) = τ/γ;
- 0 < f_x/γ ≤ f_x;
- for every m_P with (f_x/γ) · m_P = 𝓜: m_P = γ m_x and Λ(m_P) = γ Λ(m_x);
- for every τ and ξ: −C²τ² + |ξ + τu|² = −C²F(τ − u·ξ/(C²F))² + ξ·hξ;
- F is the same at −u as at u, and h₋ᵤ(ξ) = h(ξ) for every ξ;
- h u = γ² u, and h w = w for every w with u·w = 0;
- u = 0 ⟺ f_x/γ = f_x;
- for every f₀, g, y, y′, a, b, I, γ₀, M with G5 to G14: γ = Γ(y(a), y(b)), γ = exp(−W/C²), and f_x/γ = f_x²/f₀(y(a)). ∎

**What it means.** An observer in any motion at a place, moving at u relative to the observer on the platform there, has the clock rate f/γ in A's units, holds the amount γ m in its law, and has rulers with the factor γ along its motion and none across it. When its motion was produced by the f · dr of a free path from rest, its γ is the bridge's Γ = exp(−W/C²): the f · dr between the places is the f · dr that produced the motion.

---

## `carrier_at_place`

Lean proof: [line 595](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L595)

**What it proves.** At every moment, for places p and q with 0 < f_q ≤ f_p, every observer that passes q with |v|² = C²(1 − (f_q/f_p)²), in any direction, has F = (f_q/f_p)² = Γ⁻², carries p's energy factor ((√F)⁻¹ f_q = f_p), sees the observer on the platform at q run at √F = 1/Γ of its own clock, and finds the rulers at q with the factor Γ along the relative motion and none across it; with a path at that moment, √F = exp(W/C²).

**Symbols.**
- E: the places, any real inner-product space; its inner product at q is read as the carrier's own rods.
- G, C, 𝓜: the constants of the Lean's `Setting S`.
- f(T, x): the clock rate at the moment T and the place x; any function.
- T: any moment; p, q: places; f_p = f(T, p), f_q = f(T, q); Γ = f_p/f_q.
- v: the velocity of the carrier as it passes the observer on a platform at q, in any direction.
- F = 1 − |v|²/C²; h: the rulers of the split at v ([`faller_split`](Scale.md#faller_split)).
- τ, ξ: a step of the time and of the grid.
- u: any direction across v, v·u = 0 (the Lean's `w`).
- For the last part: g(T, x), the acceleration that holds an observer on a platform; x(s), s in [a, b], a path at the moment T from p to q with the velocity x′(s); W/C² = ∫ₐᵇ g(T, x(s))(x′(s))/(C² f(T, x(s))) ds, the integral of f · dr from p to q at that moment.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | f_q > 0 | hypothesis `hq` |
| G3 | f_q ≤ f_p | hypothesis `hqp` |
| G4 | \|v\|² = C²(1 − (f_q/f_p)²) | hypothesis `hv` |

For the last part, for every g, x, x′, a and b:

| | Statement | In the Lean |
|---|---|---|
| G5 | x(a) = p | premise 1 |
| G6 | x(b) = q | premise 2 |
| G7 | x has the velocity x′(s) at every s of [a, b] | premise 3 |
| G8 | The clock step at the moment T at every place of the path: ∇ₓf(T, ·) = g(T, ·)/C² at x(s) | premise 4 |
| G9 | f(T, x(s)) > 0 at every s of [a, b] | premise 5 |
| G10 | g(T, x(s))(x′(s))/(C² f(T, x(s))) is continuous on [a, b] | premise 6 |

**Derivation.**

1. f_p ≥ f_q > 0 (G2, G3), so f_p > 0 and r = f_q/f_p > 0.
2. G4: &nbsp; F = 1 − |v|²/C² = 1 − (1 − r²) = r².
3. F = r² > 0, so F ≠ 0, and √F = √(r²) = r: &nbsp; √F = f_q/f_p.
4. &nbsp; (√F)⁻¹ f_q = f_q/r = f_p.
5. `faller_split_place` at v (F ≠ 0): the split −C²τ² + |ξ − τv|² = −C²F (τ + v·ξ/(C²F))² + ξ·hξ; &nbsp; h v = v/F = r⁻² v = (f_p/f_q)² v; &nbsp; h u = u for every u with v·u = 0.
6. With a path as in G5 to G10: [`length_between_observers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L176) at the moment T, with the amounts 𝓜/f on the set where f > 0 (there f · (𝓜/f) = 𝓜), gives f_q/f_p = exp(W/C²); with step 3: &nbsp; √F = exp(W/C²).

**Result.** F = (f_q/f_p)²; (√F)⁻¹ f_q = f_p; for every τ and ξ, −C²τ² + |ξ − τv|² = −C²F (τ + v·ξ/(C²F))² + ξ·hξ; h v = (f_p/f_q)² v; h u = u for every u with v·u = 0; √F = f_q/f_p; and for every path with G5 to G10, √F = exp(W/C²). ∎

**What it means.** The bridge holds at a place, at every moment: an observer passing q with the speed that the clock ratio gives carries p's energy factor, in its time the observer on the platform at q runs at 1/Γ of its own clock, and the rulers at q have the factor Γ along the relative motion and none across it. No free path, no work step and no arrangement that stays the same in time enter.

---

## `torques_sum_zero`

Lean proof: [line 714](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L714)

**What it proves.** For every number of bodies, if the amount B of their places is unchanged by every common rotation about every point and the force on each body is −C² times the derivative of B at its place, the moments of the forces about every point add to zero.

**Symbols.**
- E: the places, any complete real inner-product space (the three distance coordinates of the documents are one instance).
- n: the number of bodies, any; i runs over the bodies.
- P_i: the place of body i at the moment considered.
- B: an amount of the places of the bodies, one function of where they are (`B`); B′: its derivative at P; B′(eᵢ w): its derivative when body i alone moves by w (the Lean's `Pi.single i w`).
- F_i: the force on body i; C: the speed of light.
- A: a skew linear map, ⟨A y, z⟩ = −⟨y, A z⟩; exp(tA): the rotation it generates; the common rotation about the point o: y ↦ o + exp(tA)(y − o) (`rotAbout A t o`).
- o: any point; a, b: any directions.
- The moment of F at the arm y on the pair a, b: ⟨a, y⟩⟨b, F⟩ − ⟨b, y⟩⟨a, F⟩ (`momentAB a b y F`). With three distance coordinates and an orthonormal pair a, b it is the component of y × F along a × b.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | B has the derivative B′ at P | hypothesis `hB` |
| G2 | B is unchanged by every common rotation of the places about every point: B(o + exp(tA)(P_i − o) for each i) = B(P) for every skew A, every t and every o | hypothesis `hrot` |
| G3 | The force on each body is −C² times the derivative of B at its place: ⟨F_i, w⟩ = −C² B′(eᵢ w) for every body i and every w | hypothesis `hF` |

G2 is the class (nothing outside the closed surface turns the system). G3, the forces as the derivative of an amount, is taken in as a hypothesis; the Lean labels it an import.

**Derivation.**

1. Fix o, a, b, and let A(y) = ⟨a, y⟩ b − ⟨b, y⟩ a. Then &nbsp; ⟨A y, z⟩ = ⟨a, y⟩⟨b, z⟩ − ⟨b, y⟩⟨a, z⟩ = −⟨y, A z⟩: A is skew.
2. The curve t ↦ (o + exp(tA)(P_i − o)) for each i passes through P at the parameter zero, with the velocity (A(P_i − o)) for each i (the derivative of exp(tA) at zero is A).
3. By G2, B is the same at every point of that curve, so its derivative along the curve at zero is zero. G1 and the derivative of a composite function: &nbsp; B′((A(P_i − o)) for each i) = 0.
4. The vector (A(P_i − o)) for each i is the sum over i of eᵢ A(P_i − o), and B′ is linear: &nbsp; Σᵢ B′(eᵢ A(P_i − o)) = 0.
5. For each body: &nbsp; ⟨a, P_i − o⟩⟨b, F_i⟩ − ⟨b, P_i − o⟩⟨a, F_i⟩ = ⟨F_i, A(P_i − o)⟩.
6. G3 with w = A(P_i − o): &nbsp; ⟨F_i, A(P_i − o)⟩ = −C² B′(eᵢ A(P_i − o)).
7. Sum over the bodies, with steps 5, 6 and 4: &nbsp; Σᵢ (⟨a, P_i − o⟩⟨b, F_i⟩ − ⟨b, P_i − o⟩⟨a, F_i⟩) = −C² Σᵢ B′(eᵢ A(P_i − o)) = 0.

**Result.** For every point o and every directions a, b: Σᵢ (⟨a, P_i − o⟩⟨b, F_i⟩ − ⟨b, P_i − o⟩⟨a, F_i⟩) = 0. With three distance coordinates: Σᵢ (P_i − o) × F_i = 0. ∎

**What it means.** For every number of bodies, at every strength, the moments of the forces about every point add to zero: forces that are the derivative of an amount of the places, which turning the whole system leaves unchanged, exert no net moment on the system.

---

## `angular_momentum_conserved`

Lean proof: [line 785](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L785)

**What it proves.** For every number of bodies, with the forces and the amount as in [`torques_sum_zero`](#torques_sum_zero) at every moment, dp/dT = F, and each momentum along its body's velocity, the total angular momentum about every point is the same at every moment.

**Symbols.**
- E, n, i, C, A, o, a, b, eᵢ: as in the section above.
- x_i(T), v_i(T), p_i(T), F_i(T): the place, the velocity, the momentum and the force of body i at the moment T.
- B(T, ·): the amount of the places at the moment T; B′(T): its derivative at the places (x_i(T)).
- J(T) = Σᵢ (⟨a, x_i(T) − o⟩⟨b, p_i(T)⟩ − ⟨b, x_i(T) − o⟩⟨a, p_i(T)⟩): the (a, b) component of the total angular momentum about o (with three distance coordinates, of Σᵢ (x_i − o) × p_i).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | At every moment T, B(T, ·) has the derivative B′(T) at the places (x_i(T)) | hypothesis `hB` |
| G2 | At every moment, B(T, ·) is unchanged by every common rotation of the places about every point | hypothesis `hrot` |
| G3 | At every moment, ⟨F_i(T), w⟩ = −C² B′(T)(eᵢ w) for every body i and every w | hypothesis `hF` |
| G4 | x_i has the velocity v_i(T) at every T | hypothesis `hx` |
| G5 | dp_i/dT = F_i(T) at every T | hypothesis `hp` |
| G6 | Each momentum is along its body's velocity: p_i(T) = μ v_i(T) for some number μ, at each moment | hypothesis `hpv` |

In the Lean, G3 and G5 are labelled imports and G6 untraced; they are hypotheses of the statement.

**Derivation.**

1. For each body, the derivative of a product, with G4 and G5: &nbsp; d/dT (⟨a, x_i − o⟩⟨b, p_i⟩ − ⟨b, x_i − o⟩⟨a, p_i⟩) = (⟨a, v_i⟩⟨b, p_i⟩ − ⟨b, v_i⟩⟨a, p_i⟩) + (⟨a, x_i − o⟩⟨b, F_i⟩ − ⟨b, x_i − o⟩⟨a, F_i⟩).
2. G6: p_i = μ v_i, so &nbsp; ⟨a, v_i⟩⟨b, μ v_i⟩ − ⟨b, v_i⟩⟨a, μ v_i⟩ = μ(⟨a, v_i⟩⟨b, v_i⟩ − ⟨b, v_i⟩⟨a, v_i⟩) = 0.
3. [`torques_sum_zero`](#torques_sum_zero) at the moment T, with G1, G2 and G3 at T: &nbsp; Σᵢ (⟨a, x_i − o⟩⟨b, F_i⟩ − ⟨b, x_i − o⟩⟨a, F_i⟩) = 0.
4. Sum step 1 over the bodies, with steps 2 and 3: &nbsp; J′(T) = 0 at every moment T.
5. J has a derivative at every moment and it is zero, so J is the same at every moment (Mathlib's `is_const_of_deriv_eq_zero`): &nbsp; J(T₁) = J(T₂).

**Result.** For every point o, every directions a, b and every moments T₁, T₂: J(T₁) = J(T₂). ∎

**What it means.** For every number of bodies and every motion, the total angular momentum about every point is the same at every moment.
