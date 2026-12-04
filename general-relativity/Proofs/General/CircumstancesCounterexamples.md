# Physics proofs for `CircumstancesCounterexamples.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/CircumstancesCounterexamples.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `constant_runs_a_machine_that_creates_energy`

The author (3 December 2026): "Then, provide a worked example of a counter example for each situation above that shows how Einstiens field equations would break conservation laws."

The author (3 December 2026): "The counter example has to be a general case. But, you can add an none load bearing illustrative, toy examples and toy calculation of a simple counter example that illustrated the generatic counter-example."

Lean proof: [line 476](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L476)

**What it proves.** For every space of places and every clock rate f of an arrangement every part of which is still, with y the integral of f · dr from the place x(a) to the place x(b) along any path with the clock step: (0) with every reading converted by the clock rate at its place, the probe-and-light cycle between x(a) and x(b) returns nothing, for every probe and every light, and the light's own step f_b·E_b = f_a·ε is derived inside the theorem from the light's A3.1 and A3.2; (ii) with every reading converted at one scale σ, the same cycle returns σε(y − 1 + e^(−y)), which for σ > 0 and ε > 0 is more than it took exactly when y ≠ 0, that is, exactly when f_a ≠ f_b; (i) one number N held as the amount in every observer's law forces every reading to be converted at the one scale 𝓜/N, and for N ≠ 0 the two are equivalent; (iii) for every finite set of stores, every energy factor e that is zero at none of them and every conversion c, every pattern of energies left with Σ e·ℰ = 0 has Σ c·ℰ = 0 exactly when c/e is the same at every store, and light sent between stores realizes the failure; with e = f and one scale, exactly when f is the same at all the places, exactly when the integral of f · dr is zero between any of them; joined with Lemma 0, a conversion closes every such cycle and holds one number as the amount exactly when f is the same at all the places; (iv) the box cycle returns (f_b − f_a)(K − (m_up − m_down)C²) for all held amounts: nothing when the holder holds the box's complete own amount, and μ_cC²(γ − 1)(f_b − f_a) when it holds one fixed number for the contents.

**What is under test.** This theorem tests Einstein's one fixed number, the amount of energy of the source written as one number, fixed at infinite distance and the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)); it does not test his test ∇_μT^μν = 0, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029)), and it does not test a solution of his equations, since in an arrangement every part of which is still a solution read with its own clock closes every cycle of this kind. The last clause rests on conjunct (0), which closes every leg of every such cycle for every clock rate f, together with reading a solution's time–time component as the clock rate and its holders' and its light's readings as those of the clock step and of the light's step for that f (IMPORT, comparison side). It tests the fixed number in either reading of Lemma 0: held as the amount, every reading is converted at one scale and a closed cycle creates energy ((i), (ii)); a conversion that depends on the place closes every cycle only as a constant times f, the variable ((iii)); kept with each reading converted by its clock rate, the number fixed at infinite distance is the amount exactly where the clock rate is 1 ([`conservedOn_fixed_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1076)), and where it sets the holder's force a closed cycle creates energy too ((iv)). The one fixed number is on the comparison side: the scale σ, the conversion c, the number N and what the holder holds are quantified in the statement, never assumed.

**Symbols.**
- E: the places, any real inner-product space. The three distance coordinates of the documents, with one time coordinate, are one instance, the specific case the author allows; nothing below uses how many distance coordinates there are.
- G, C, 𝓜: the constants of the Lean's `Setting S` (C is `S.c`; 𝓜 is `S.M`, the complete amount of energy in the units of A, the observer at infinite distance).
- f(p): the clock rate, in A's units, of the observer on a platform at the place p (`f : E → ℝ`). It is any function of the place: every arrangement of energy that does not change in time, N bodies of arbitrary shape; the bodies enter only through f, and none is named. The statement asks nothing of its sign; positivity is a hypothesis where it is used.
- g(p): the acceleration that holds an observer on a platform at p, as a linear map on directions (`g : E → E →L[ℝ] ℝ`).
- A path x(s), for s between a and b in either order (the Lean's `Set.uIcc a b`), with the velocity x′(s); its ends x(a) and x(b); f_a = f(x(a)), f_b = f(x(b)).
- y = ∫ₐᵇ g(x(s))(x′(s))/(C² f(x(s))) ds (`fdrIntegral S.c f g x x' a b`, Lean: [`fdrIntegral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L364)): the integral of f · dr from x(a) to x(b), W/C² in the Lean's docstrings.
- The probe, of rest energy μC²; ε, the own energy of the light the probe sends at x(a); E_b, the own energy with which the probe takes the light in at x(b).
- The light: its path z(t) for t in a set I of reals, with t₀ and t₁ in I; Eℓ(t), its own energy at the point t of its path; Mℓ(t, q), the complete amount as a function of the light's share q at that point.
- c: a conversion of the readings into A's units. c = f is the variable's account (A3.2); c = σ, a constant, is the account of one scale.
- ι: any type that indexes stores or observers. For (i): N, a number held as the amount in every observer's law; D, any set of observers; c(o), the conversion of the readings of the observer o.
- For (iii): s, a finite set of stores; e_i, the energy factor of the store i (f for a store on a platform, γf for a store at rest with an observer in motion); ℰ_i, the energy left in the store i, in its own reading (the Lean's `En`); a pattern with Σ e·ℰ = 0 is one that A3.1 with A3.2 allows: the energies a closed cycle leaves, converted into A's units, add to zero.
- For (iii′) and (iii″): s, a finite set of places; for every p and q of s a path x_pq from p to q, for s between a_pq and b_pq (the Lean's `γ p q`, `γ' p q`, `a₀ p q`, `b₀ p q`).
- For (iv): μ_w and μ_c, the rest amounts of the box's walls and of its contents; u, the velocity of the contents relative to the holder; γ = γ(u) = 1/√(1 − |u|²/C²) (`energyFactor S.c u`); K, the work a store gives to start the contents; m_up and m_down, the amounts the holder holds while it raises and while it lowers the box.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION (𝓜 the complete amount, A3.1; C ≠ 0 and 𝓜 ≠ 0 are used) |
| G2 | The probe-and-light cycle, each reading converted by c at the place where it is read: L1 + L2 + L3 + L4 + L5 = ∫ₐᵇ c(x(s))·(μC²·g(x(s))(x′(s))/(C² f(x(s)))) ds + 0 − ∫ₐᵇ c(x(s))·((μC² − ε)·g(x(s))(x′(s))/(C² f(x(s)))) ds + 0 − c(x(b))·(ε − E_b). L1: the probe lowered from x(b) to x(a), each holder reading the work μC²·g(x′)/(C² f) per step (the clock step); L2: at x(a) the probe sends the light, nothing delivered; L3: the probe, rest energy μC² − ε, raised from x(a) to x(b), each holder giving (μC² − ε)·g(x′)/(C² f) per step; L4: the light climbs to x(b) and the probe takes it in, nothing delivered; L5: a store at x(b) tops the probe up to its rest energy, giving ε − E_b | definition [`probeLightCycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L306) | DEFINITION. With c = f it is the variable's account (A3.2); with c a constant σ it is the account of the one fixed number (Lemma 0); every other c is the object tested in (iii) |
| G3 | The box cycle held on platforms, in A's units: −f_a K − ∫ₐᵇ f(x(s))·(m_up C²·g(x(s))(x′(s))/(C² f(x(s)))) ds + f_b K + ∫ₐᵇ f(x(s))·(m_down C²·g(x(s))(x′(s))/(C² f(x(s)))) ds. A store at x(a) starts the contents and gives K; the holders raise the box holding m_up; a store at x(b) stops the contents and takes K; the holders lower the box, contents at rest, holding m_down | definition [`boxCycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L319) | DEFINITION; every reading converted by the clock rate at its place (reading (A) of Lemma 0); what the holder holds is the object tested |
| G4 | y = ∫ₐᵇ g(x(s))(x′(s))/(C² f(x(s))) ds | definition [`fdrIntegral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L364) | DEFINITION |
| G5 | γ(u) = 1/√(1 − \|u\|²/C²) | definition [`energyFactor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L522) | DEFINITION (the function [`gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L110) at 1/C² and the speed \|u\|) |

For (0) and (ii), for every g, x, x′, a, b:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G6 | x has the velocity x′(s) at every s between a and b | `HasDerivAt x (x' s) s` | mathematics |
| G7 | The clock step at the places of the path: f has at x(s) the derivative g(x(s))/C², that is ∇f = g/C² | `HasFDerivAt f ((1 / S.c ^ 2) • g (x s)) (x s)` | DERIVED from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323) and [`clockStep_from_closed_total`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L225) |
| G8 | f(x(s)) > 0 at every s between a and b | `0 < f (x s)` | mathematics |
| G9 | s ↦ g(x(s))(x′(s))/(C² f(x(s))) is continuous between a and b | `ContinuousOn … (Set.uIcc a b)` | mathematics |

and for every μ, ε, E_b and every light z, Eℓ, Mℓ, I, t₀, t₁:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G10 | t₀ and t₁ are in I, z(t₀) = x(a) and z(t₁) = x(b): the light leaves x(a) and arrives at x(b) along its path z | `t₀ ∈ I`, `t₁ ∈ I`, `z t₀ = x a`, `z t₁ = x b` | mathematics (the light's path) |
| G11 | Eℓ(t₀) = ε and Eℓ(t₁) = E_b | `Eℓ t₀ = ε`, `Eℓ t₁ = Eb` | DEFINITION of ε and E_b |
| G12 | Mℓ(t, q) = Mℓ(t₀, q) for every t in I and every q: the complete amount is the same at every point of the light's path | `∀ t ∈ I, ∀ q : ℝ, Mℓ t q = Mℓ t₀ q` | A3.1 (DEFINITION) |
| G13 | For every t in I, q ↦ Mℓ(t, q) has at q = 0 the derivative Eℓ(t)·f(z(t)): the light's own energy times the clock rate at its place | `HasDerivAt (Mℓ t) (Eℓ t * f (z t)) 0` | A3.2 with the class (DEFINITION): every part of the arrangement is still; its words *at every moment* rest on the document *Conservation Requires That Changes Are Instantaneous* (its proof is still to come; the file AtOnce.lean does not state it) |
| G14 | For the sign: σ > 0 and ε > 0 | `0 < σ`, `0 < ε` | the class: a positive scale, light of positive own energy |
| G15 | For the zero: σ ≠ 0 and ε ≠ 0 | `σ ≠ 0`, `ε ≠ 0` | mathematics |

For (i), for every c, N and D:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G16 | For the equivalence: N ≠ 0 | `N ≠ 0` | mathematics (the converse divides by N) |
| G17 | For the number fixed in the units of the observer at p: f_p > 0 | `0 < fp` | mathematics |

For (iii), for every finite set s of stores and every e and c:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G18 | e_i ≠ 0 for every store i of s | `∀ i ∈ s, e i ≠ 0` | A3.2 (DEFINITION) for stores on platforms, e = f; for stores at rest with observers in motion, e = γf (special relativity at a place, IMPORT, reduced) |
| G19 | For the light pattern: stores k ≠ l of s, and ℰ_k, ℰ_l with e_k ℰ_k = e_l ℰ_l | `a ≠ b`, `e a * Ea = e b * Eb` | the light's step (DERIVED: the light's entry e·ℰ is the same along its path, as L4 in conjunct (0)) |

For (iii′), for every finite set s of places and every σ:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G20 | f(p) > 0 for every place p of s, and σ ≠ 0 | `∀ p ∈ s, 0 < f p`, `σ ≠ 0` | the class; mathematics |
| G21 | For the integral form, for every g and every family of paths: for every p and q of s, x_pq(a_pq) = p, x_pq(b_pq) = q, and x_pq has G6 to G9 between a_pq and b_pq | the hypothesis on `γ p q`, `γ' p q`, `a₀ p q`, `b₀ p q` | the class (places joined by paths); the clock step DERIVED as G7; the rest mathematics |

For (iii″), for every finite set s of places, every c and every N:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G22 | f(p) > 0 for every place p of s, and N ≠ 0 | `∀ p ∈ s, 0 < f p`, `N ≠ 0` | the class; mathematics |

For (iv), for every path with G6 to G9 and every μ_w, μ_c, K, m_up, m_down and u:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G23 | \|u\|² < C² | `‖u‖ ^ 2 < S.c ^ 2` | the class |
| G24 | K = (γ(u) − 1) μ_c C²: the work a store gives to start the contents | `K = (energyFactor S.c u - 1) * μc * S.c ^ 2` | special relativity at a place (IMPORT, reduced) |
| G25 | P14: m_up = μ_w + γ(u) μ_c and m_down = μ_w + μ_c | `mUp = μw + energyFactor S.c u * μc`, `mDown = μw + μc` | DERIVED in the derivation of the paths (the holder holds the box's complete own amount); a hypothesis of the variable's conjunct only |
| G26 | P20: m_up = μ_w + μ_c and m_down = μ_w + μ_c | `mUp = μw + μc`, `mDown = μw + μc` | the object tested, in reading (A): the holder holds one fixed number for the contents, and the held number sets the holder's force through the clock step; comparison side; stated, not assumed; a hypothesis of the fixed number's conjunct only |

The space of places, the clock rate f, the index type, the paths, the probes, the lights, the finite sets of places and of stores, the energy factors, the conversions, the scales and the numbers N are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

*Part 0: the legs along a path ([`cycle_legs_along_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L340)).* Take a path with G6 to G9; C ≠ 0 (G1).

1. G7 and G6, by the derivative of the composite function: &nbsp; s ↦ f(x(s)) has the derivative g(x(s))(x′(s))/C².
2. The probe's own balance: for a rest energy Λ ≠ 0, [`balance_iff_clockStep_anySpace`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L240) (the clock step for every space of places), with the probe Λ/C² and w = g/f (so that g = f·w), turns G7 into: the entry Λ·f has at x(s) the derivative (Λ/C²)·g(x(s)). Along the path, &nbsp; s ↦ Λ f(x(s)) has the derivative (Λ/C²)·g(x(s))(x′(s)).
3. Where f(x(s)) ≠ 0 (G8): f(x(s))·(Λ·g(x(s))(x′(s))/(C² f(x(s)))) = (Λ/C²)·g(x(s))(x′(s)). The integrand is continuous (step 1 and G9), and the fundamental theorem of calculus (Mathlib's `intervalIntegral.integral_eq_sub_of_hasDerivAt`) gives, with Λ = 0 trivially, for every Λ:
   &nbsp; (P0-a) &nbsp; ∫ₐᵇ f(x(s))·(Λ·g(x(s))(x′(s))/(C² f(x(s)))) ds = Λ f_b − Λ f_a.
4. A constant leaves the integral (G4): for every σ and Λ, &nbsp; (P0-b) &nbsp; ∫ₐᵇ σ·(Λ·g(x(s))(x′(s))/(C² f(x(s)))) ds = σΛ·y.
5. [`fdr_integral_eq_log_ratio`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L286), with G6 to G9, for a clock rate that does not depend on the moment: &nbsp; (P0-c) &nbsp; y = ln(f_b/f_a).

*Part 1: conjunct (0), the variable.*

6. L4, derived. [`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L175), applied to the light (its path z, its own energy Eℓ, its complete amount Mℓ, the point t₀): by G12 the functions q ↦ Mℓ(t, q) and q ↦ Mℓ(t₀, q) are the same, so their derivatives at q = 0 are the same, and G13 gives &nbsp; Eℓ(t)·f(z(t)) = Eℓ(t₀)·f(z(t₀)) &nbsp; for every t in I. At t₁, with G10 and G11: &nbsp; f_b·E_b = f_a·ε.
7. L1: (P0-a) with Λ = μC²: &nbsp; ∫ₐᵇ f(x(s))·(μC²·g(x(s))(x′(s))/(C² f(x(s)))) ds = μC² f_b − μC² f_a.
8. L3: (P0-a) with Λ = μC² − ε: &nbsp; −∫ₐᵇ f(x(s))·((μC² − ε)·g(x(s))(x′(s))/(C² f(x(s)))) ds = −(μC² − ε)(f_b − f_a).
9. L5, with step 6: &nbsp; −f_b(ε − E_b) = −(f_b ε − f_a ε) = −ε(f_b − f_a).
10. L2 and L4 deliver nothing (G2). The cycle with c = f: &nbsp; μC²(f_b − f_a) − (μC² − ε)(f_b − f_a) − ε(f_b − f_a) = 0.

*Part 2: conjunct (ii), one scale.*

11. f_a > 0 and f_b > 0 (G8 at the ends). By (P0-c): &nbsp; e^(−y) = f_a/f_b, &nbsp; and step 6 gives &nbsp; E_b = ε f_a/f_b = ε e^(−y).
12. At one scale σ: L1 is σμC² y and L3 is −σ(μC² − ε) y (P0-b, with Λ = μC² and Λ = μC² − ε); L5 is −σ(ε − E_b) = −σε(1 − e^(−y)) (step 11).
13. The cycle with c = σ: &nbsp; σμC² y − σ(μC² − ε) y − σε(1 − e^(−y)) = σε(y − 1 + e^(−y)). The probe's rest energy drops out.
14. y = 0 exactly when f_a = f_b: ln(f_b/f_a) = 0 exactly when the positive number f_b/f_a is 1.
15. The sign ([`cycle_return_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L282)): for every real y, &nbsp; y − 1 + e^(−y) > 0 if y ≠ 0 &nbsp; (Mathlib's `Real.add_one_lt_exp` at −y: −y + 1 < e^(−y)), &nbsp; and y − 1 + e^(−y) = 0 at y = 0.
16. With G14: if y = 0 the cycle is 0; if y ≠ 0 it is σ·ε·(y − 1 + e^(−y)) > 0. So &nbsp; cycle > 0 ⟺ y ≠ 0 ⟺ f_a ≠ f_b &nbsp; (step 14).
17. With G15: σε(y − 1 + e^(−y)) = 0 forces y − 1 + e^(−y) = 0, so y = 0 (step 15); and y = 0 gives 0. So &nbsp; cycle = 0 ⟺ y = 0.

The value of step 13 holds for every σ and every ε; with σ > 0 and ε < 0 (the cycle run backwards) it is negative wherever y ≠ 0, by step 15: either way the account of one scale does not close.

*Part 3: conjunct (i), Lemma 0.*

18. Suppose c(o)·N = 𝓜 for every o in D. If D has a member o, then N ≠ 0, since N = 0 would give 0 = 𝓜, against 𝓜 > 0 (G1); so c(o) = 𝓜/N. If D is empty, there is nothing to show. So, for every N, &nbsp; c = 𝓜/N on D: one scale for every member, and c(o) = c(o′) for every o and o′ in D.
19. With N ≠ 0 (G16), conversely, c(o) = 𝓜/N gives c(o)·N = 𝓜. So &nbsp; (c·N = 𝓜 on D) ⟺ (c = 𝓜/N on D).
20. N = 𝓜 is not zero (G1), and 𝓜/𝓜 = 1. N = 𝓜/f_p with f_p > 0 (G17) is not zero, and 𝓜/(𝓜/f_p) = f_p.

*Part 4: conjunct (iii), every conversion ([`cycles_close_iff_ratio_const`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L209)).* Take a finite set s of stores and e, c with G18.

21. The light pattern. For stores k ≠ l of s and ℰ_k, ℰ_l with e_k ℰ_k = e_l ℰ_l (G19), let ℰ be ℰ_k at k, −ℰ_l at l and zero at every other store: light sent from l to k. Then &nbsp; Σ e·ℰ = e_k ℰ_k − e_l ℰ_l = 0, &nbsp; and with ℰ_k = e_l ℰ_l/e_k, &nbsp; Σ c·ℰ = c_k e_l ℰ_l/e_k − c_l ℰ_l = ℰ_l e_l (c_k/e_k − c_l/e_l).
22. If every pattern with Σ e·ℰ = 0 has Σ c·ℰ = 0: for stores k ≠ l of s, the light pattern with ℰ_l = 1 and ℰ_k = e_l/e_k gives 0 = e_l (c_k/e_k − c_l/e_l), and e_l ≠ 0, so &nbsp; c_k/e_k = c_l/e_l. Every pair of stores of s is taken this way; where c/e is not the same on s, a pair at which it differs is all the light pattern of step 21 needs (the transitive argument: the indices only label the stores).
23. If c/e is the same number λ at every store of s (λ = c_k₀/e_k₀ for a store k₀ of s), then c_k = λ e_k on s and Σ c·ℰ = λ Σ e·ℰ = 0 for every pattern with Σ e·ℰ = 0. If s is empty, every sum is zero.

With e = γf for stores at rest with observers in motion, this is the cycle of observers in relative motion: the statement holds for every energy factor.

*Part 5: conjunct (iii′), the places.* Take a finite set s of places and σ with G20.

24. Part 4 with e = f and c = σ: every pattern with Σ f·ℰ = 0 has Σ σ·ℰ = 0 &nbsp; ⟺ &nbsp; σ/f(p) = σ/f(q) for every p and q of s &nbsp; ⟺ &nbsp; f(p) = f(q) for every p and q of s &nbsp; (σ ≠ 0, f > 0 on s).
25. With G21: (P0-c) along x_pq gives the integral of f · dr along it, ln(f(q)/f(p)). If f is the same at all the places of s, each is ln 1 = 0; if each is zero, f(q)/f(p) = 1 for every p and q of s. So &nbsp; (f the same on s) ⟺ (the integral of f · dr along x_pq is zero for every p and q of s).

*Part 6: conjunct (iii″), joined with Lemma 0.* Take s, c and N with G22.

26. Part 4 with e = f: every pattern with Σ f·ℰ = 0 has Σ c·ℰ = 0 &nbsp; ⟺ &nbsp; c/f is the same on s. With N ≠ 0: &nbsp; c(p)·N = 𝓜 on s ⟺ c(p) = 𝓜/N on s.
27. If both hold, (𝓜/N)/f(p) = (𝓜/N)/f(q) with 𝓜/N ≠ 0 (G1, G22), so f(p) = f(q). Conversely, with f the same on s and c = 𝓜/N on s, c/f is the same on s. So &nbsp; (the cycles close and c·N = 𝓜 on s) ⟺ (f is the same on s and c = 𝓜/N on s).

*Part 7: conjunct (iv), the box.* Take a path with G6 to G9, and G23, G24.

28. (P0-a) with Λ = m_up C² and Λ = m_down C²: &nbsp; boxCycle = −f_a K − m_up C²(f_b − f_a) + f_b K + m_down C²(f_b − f_a) = (f_b − f_a)(K − (m_up − m_down)C²).
29. With P14 (G25): (m_up − m_down)C² = (γ − 1)μ_cC² = K (G24): the cycle is 0.
30. With P20 (G26): m_up − m_down = 0, and the cycle is &nbsp; (f_b − f_a)K = μ_cC²(γ − 1)(f_b − f_a).
31. γ > 0 ([`energyFactor_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L527), with G1 and G23), so e^(ln γ) = γ; and e^y = f_b/f_a (P0-c, step 11). So &nbsp; μ_cC² f_a (e^(ln γ) − 1)(e^y − 1) = μ_cC² f_a (γ − 1)(f_b/f_a − 1) = μ_cC²(γ − 1)(f_b − f_a).
32. γ = 1 exactly when u = 0: the conjunct u = 0 ⟺ f_x/γ = f_x of [`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L583), taken with f_x = 1 and the amount 𝓜, and γ > 0. The product μ_c·C²·(γ − 1)·(f_b − f_a) is zero exactly when a factor is, and C² ≠ 0 (G1). So the cycle with P20 is zero &nbsp; ⟺ &nbsp; μ_c is zero, or u = 0, or f_a = f_b.

**Result.** For every real inner-product space E of places, every setting, every clock rate f of the place and every index type ι:

- (0) for every path with G6 to G9, every μ, ε, E_b and every light with G10 to G13: &nbsp; f_b·E_b = f_a·ε; &nbsp; ∫ₐᵇ f(x(s))·(μC²·g(x(s))(x′(s))/(C² f(x(s)))) ds = μC² f_b − μC² f_a; &nbsp; −∫ₐᵇ f(x(s))·((μC² − ε)·g(x(s))(x′(s))/(C² f(x(s)))) ds = −(μC² − ε)(f_b − f_a); &nbsp; −f_b(ε − E_b) = −ε(f_b − f_a); &nbsp; and the cycle with c = f is 0;
- (ii) for the same: y = ln(f_b/f_a); e^(−y) = f_a/f_b; for every σ, ∫ₐᵇ σ·(μC²·g(x(s))(x′(s))/(C² f(x(s)))) ds = σμC² y, −∫ₐᵇ σ·((μC² − ε)·g(x(s))(x′(s))/(C² f(x(s)))) ds = −σ(μC² − ε) y, −σ(ε − E_b) = −σε(1 − e^(−y)), and the cycle with c = σ is σε(y − 1 + e^(−y)); for every σ with G14: (cycle > 0 ⟺ y ≠ 0) and (cycle > 0 ⟺ f_a ≠ f_b); for every σ with G15: cycle = 0 ⟺ y = 0;
- (i) for every c, N and D: (c(o)·N = 𝓜 for every o in D) ⟹ c(o) = 𝓜/N for every o in D; with G16, the two are equivalent; (c·N = 𝓜 on D) ⟹ c(o) = c(o′) for every o and o′ in D; (c·𝓜 = 𝓜 on D) ⟺ (c = 1 on D); for every f_p with G17: (c·(𝓜/f_p) = 𝓜 on D) ⟺ (c = f_p on D);
- (iii) for every finite set s of stores and every e, c with G18: (every ℰ with Σ_{i in s} e_i ℰ_i = 0 has Σ_{i in s} c_i ℰ_i = 0) ⟺ (c_i/e_i = c_l/e_l for every i and l of s); and for every stores k ≠ l of s and every ℰ_k, ℰ_l with e_k ℰ_k = e_l ℰ_l there is a pattern ℰ that is ℰ_k at k, −ℰ_l at l and zero at every other store, with Σ e·ℰ = 0 and Σ c·ℰ = ℰ_l e_l (c_k/e_k − c_l/e_l);
- (iii′) for every finite set s of places and every σ with G20: (every ℰ with Σ_{p in s} f(p) ℰ(p) = 0 has Σ_{p in s} σ ℰ(p) = 0) ⟺ (f(p) = f(q) for every p and q of s); and for every g and every family of paths with G21: (f(p) = f(q) for every p and q of s) ⟺ (the integral of f · dr along x_pq is zero for every p and q of s);
- (iii″) for every finite set s of places, every c and every N with G22: (every ℰ with Σ f ℰ = 0 has Σ c ℰ = 0, and c(p)·N = 𝓜 for every p of s) ⟺ (f(p) = f(q) for every p and q of s, and c(p) = 𝓜/N for every p of s);
- (iv) for every path with G6 to G9 and every μ_w, μ_c, K, m_up, m_down, u with G23 and G24: boxCycle = (f_b − f_a)(K − (m_up − m_down)C²); with G25 it is 0; with G26 it is μ_cC²(γ(u) − 1)(f_b − f_a) = μ_cC² f_a (e^(ln γ(u)) − 1)(e^y − 1), and it is zero ⟺ (μ_c is zero, or u = 0, or f_a = f_b). ∎

**What it means.** Held as the amount of energy in every observer's law, one fixed number converts every reading at one scale, and then a probe-and-light cycle between any places whose clock rates differ returns σε(y − 1 + e^(−y)), more than it took, every cycle; with each reading converted by its clock rate, every such cycle returns exactly what it took, for every clock rate. A conversion of the place closes every cycle exactly when it is a constant times the energy factor, the variable, and it then holds one number as the amount only where the clock rate is the same at all the places, that is, only where the integral of f · dr between them is zero. Where the number held for a box's moving contents sets the holder's force, the box cycle creates μ_cC²(γ − 1)(f_b − f_a).

**The premise of general relativity this touches.** Einstein's derivation writes the amount of energy of the source as one number, fixed at infinite distance and the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)). Stated as a premise: the amount of energy of a source is one number, the same for every observer. By this theorem, held as the amount in every observer's law, that number converts every reading at one scale (i), and a closed cycle between places where the integral of f · dr is not zero then returns σε(y − 1 + e^(−y)) more than it took (ii); an entry added beside the number, a potential energy or any other entry that depends only on where energy is left, closes every cycle only by making the total conversion a constant times f, the variable (iii), and then the number is the amount only where f is the same at all the places (iii″); kept with each reading converted by its clock rate instead, wherever it sets the holder's force the box cycle creates energy (iv). The burden is on the premise wherever the integral of f · dr between the places is not zero. Where the premise and the theorem give the same amount, that agreement is not a result.

**The observation that could decide.** Between platforms at different clock rates: the work the holders read for lowering and raising a probe, and the energy with which light sent between them is read at each end (its frequency on each platform's clock). The observations fix the readings; given them, the mathematics decides: converted each by its own clock rate, the cycle closes (0); converted at one scale, it fails by σε(y − 1 + e^(−y)) (ii); converted by any function of the place that is not a constant times f, it does not close either (iii).

**What it does not show.** As the Lean file states it:
- Arrangements that change in time: the cycles here are in an arrangement every part of which is still (f is a function of the place alone). That circumstance is the document *Conservation Requires That Changes Are Instantaneous*.
- Leg by leg along a path, the energy that a conversion c creates on a lowering (μC² times the integral of −f·d(c/f) along the path): a physics proof only, with no Lean statement here.
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given the clock rates at the places, the lines below give the cycle's return in each account, and the box cycle's, for any arrangement every part of which is still. The marks (0) to (iv) are the conjuncts above.

```
INPUT  f(p)        the clock rate of the observer on a platform at the place p, in the units of A,
                   the observer at infinite distance
       g(p)        the holding acceleration at p, with the clock step: grad f = g / C^2
       C, 𝓜        the speed of light; the complete amount of energy, in A's units
       x(s)        any path from the place x(a) to the place x(b), with f > 0 along it
       mu, eps     the probe's rest energy is mu C^2; the light's own energy where it is sent, at x(a)

f_a := f(x(a));   f_b := f(x(b))
y   := integral of g(x(s))(x'(s)) / (C^2 f(x(s))) ds from a to b   # fdrIntegral; equals ln(f_b / f_a)
E_b := eps * f_a / f_b                     # the light's own energy at x(b): L4, derived      (0)

# the variable: every reading converted by the clock rate at its place                     (0)
L1  :=  mu C^2 (f_b - f_a)
L3  := -(mu C^2 - eps)(f_b - f_a)
L5  := -f_b (eps - E_b)                    # equals -eps (f_b - f_a)
cycle := L1 + L3 + L5                      # zero, for every f, every path, every mu and eps

# one number N held as the amount in every observer's law: one scale                       (i), (ii)
sigma := 𝓜 / N                             # 1 for N = 𝓜; f_p for N = 𝓜 / f_p
L1  :=  sigma mu C^2 y
L3  := -sigma (mu C^2 - eps) y
L5  := -sigma eps (1 - exp(-y))
cycle := sigma eps (y - 1 + exp(-y))       # more than zero exactly when y is not zero (sigma, eps > 0)

# any conversion c, any energy factors e of the stores                                     (iii)
every pattern with sum(e E) zero has sum(c E) zero exactly when c/e is the same at every store;
light sent from store l to store k (E_k = e_l E_l / e_k) returns E_l e_l (c_k/e_k - c_l/e_l)

# the box held on platforms, its contents moving at u relative to the holder               (iv)
gamma := 1 / sqrt(1 - |u|^2 / C^2);   K := (gamma - 1) mu_c C^2
box   := (f_b - f_a)(K - (m_up - m_down) C^2)   # for all held amounts
         # m_up = mu_w + gamma mu_c, m_down = mu_w + mu_c (P14): zero
         # m_up = m_down = mu_w + mu_c (P20): mu_c C^2 (gamma - 1)(f_b - f_a)
```

> **TOY CALCULATION (not load bearing)**
>
> This is a toy calculation to help explain the general counterexample above. It is not load bearing and is not required for the proof.
>
> The place x(a) has the clock rate f_a = 1/4 and the place x(b) has f_b = 1/2; the number is fixed at infinite distance, so σ = 1. Then y = ln 2, e^(−y) = 1/2, and the light reaches x(b) with own energy ε/2.
>
> | Leg | Variable delivers, A's units | Fixed number delivers, σ = 1 |
> |---|---|---|
> | L1, lower the probe | μC²/4 | μC² ln 2 |
> | L3, raise it | −(μC² − ε)/4 | −(μC² − ε) ln 2 |
> | L5, the store tops it up by ε/2 | −ε/4 | −ε/2 |
> | Cycle | 0 | ε(ln 2 − 1/2) |
>
> ε(ln 2 − 1/2) = 0.193147180559945309417232121458·ε (30 significant digits shown; the value is exactly ε(ln 2 − 1/2)). Each cycle the fixed number's account gains that energy from nothing; the variable's gains nothing.

---

## `cycle_sign_every`

Lean proof: [line 2034](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2034)

**What it proves.** For every real inner-product space E of places, every setting, every clock rate f of the place, every path with the clock step, every probe and every light as in (0) and (ii) of [`constant_runs_a_machine_that_creates_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L476), and every scale σ: if σε > 0, the return of the probe-and-light cycle, every reading converted at the one scale σ, is positive exactly when y, the integral of f · dr from x(a) to x(b), is not zero; if σε < 0, it is negative exactly when y ≠ 0.

**Which theorem it extends, and how.** The sign clause of conjunct (ii) of `constant_runs_a_machine_that_creates_energy` asks σ > 0 and ε > 0 (G14 there). This theorem gives the sign for every σ and every ε whose product is not zero. It is proved from that conjunct's value of the return, σε(y − 1 + e^(−y)), and [`cycle_return_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L282). Nothing of (ii) is weakened.

**What is under test.** As in the section above: Einstein's one fixed number, here held at one scale σ. Not his test, which passes for every metric, and not a solution of his equations. The scale σ is on the comparison side: quantified in the statement, never assumed.

**Symbols.** As in the section above: f, g, the path x(s) with its ends x(a), x(b) and f_a, f_b; y = ∫ₐᵇ g(x(s))(x′(s))/(C² f(x(s))) ds (definition [`fdrIntegral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L364)); the probe μC²; the light z, Eℓ, Mℓ, I, t₀, t₁, with ε and E_b; the cycle converted at the scale σ (definition [`probeLightCycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L306) with c = σ).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
| G2 | x has the velocity x′(s) at every s between a and b | `hx` | mathematics |
| G3 | The clock step at the places of the path: f has at x(s) the derivative g(x(s))/C², that is ∇f = g/C² | `hstep` | DERIVED from A3.1 and A3.2 (as G7 of the section above) |
| G4 | f(x(s)) > 0 at every s between a and b | `hpos` | mathematics |
| G5 | s ↦ g(x(s))(x′(s))/(C² f(x(s))) is continuous between a and b | `hk` | mathematics |
| G6 | t₀ and t₁ are in I, z(t₀) = x(a) and z(t₁) = x(b): the light leaves x(a) and is taken in at x(b), along its path z | `ht₀`, `ht₁`, `hz₀`, `hz₁` | mathematics (the light's path) |
| G7 | Eℓ(t₀) = ε and Eℓ(t₁) = E_b | `hε`, `hEb` | DEFINITION of ε and E_b |
| G8 | Mℓ(t, q) = Mℓ(t₀, q) for every t in I and every q: the complete amount is the same at every point of the light's path | `hcons` | A3.1 (DEFINITION) |
| G9 | For every t in I, q ↦ Mℓ(t, q) has at q = 0 the derivative Eℓ(t)·f(z(t)) | `hentry` | A3.2 with the class (DEFINITION): every part of the arrangement is still (as G13 of the section above) |

The space of places, the clock rate, the path, the probe, the light and the scale σ are any, and so is the sign of σε in each clause. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. Conjunct (ii) of [`constant_runs_a_machine_that_creates_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L476), with G1 to G9 (steps 11 to 13 of the section above; the index type of stores of that theorem enters only its (i) and (iii)): the cycle converted at the scale σ returns &nbsp; σε(y − 1 + e^(−y)).
2. [`cycle_return_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L282): y − 1 + e^(−y) > 0 for y ≠ 0, and it is zero at y = 0.
3. If σε > 0: where y = 0 the return is σε · 0 = 0, which is not positive; where y ≠ 0 it is the product of two positive numbers. So &nbsp; return > 0 ⟺ y ≠ 0.
4. If σε < 0: where y = 0 the return is 0, which is not negative; where y ≠ 0 it is a negative number times a positive one. So &nbsp; return < 0 ⟺ y ≠ 0. ∎

**Result.** For every σ: if σε > 0, then (σε(y − 1 + e^(−y)) > 0 ⟺ y ≠ 0); if σε < 0, then (σε(y − 1 + e^(−y)) < 0 ⟺ y ≠ 0); the return being the cycle converted at the scale σ. ∎

**What it means.** Held at any scale, for light of either sign of own energy, the account of one scale does not close wherever the integral of f · dr between the places is not zero: there the return has the sign of σε. With σ > 0 and ε < 0, the light's own energy taken negative, the return is negative exactly when y ≠ 0. The Lean file's text reads the cycle run backwards (every leg reversed, the light sent from x(b) down to x(a)) as returning the negative of the forward account, which is the value at −ε; that reading is the derivation's, leg by leg, and has no Lean statement of its own. With it, the cycle run backwards with σ > 0 and ε > 0 destroys energy in the account of one scale exactly when y ≠ 0. Either way the account of one scale does not close.

**The premise of general relativity this touches.** As in the section above: the amount of energy of a source written as one number, the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)). Held as the amount in every observer's law, that number converts every reading at one scale (Lemma 0), and by this theorem the closed cycle between places where the integral of f · dr is not zero then creates or destroys energy, with the sign of σε, for every scale and every light. The burden is on the premise wherever that integral is not zero.

**The observation that could decide.** As in the section above: between platforms at different clock rates, the work the holders read for lowering and raising a probe, and the energy with which light sent between them is read at each end. No such observation is on file.

**How to calculate with it.**

```
INPUT  f_a, f_b      the clock rates at the ends x(a), x(b) of the path, in A's units
       sigma, eps    the one scale, and the light's own energy where it is sent

y      := integral of f . dr from x(a) to x(b)        # = ln(f_b / f_a)
return := sigma eps (y - 1 + exp(-y))                 # (ii)
for sigma eps > 0:  return > 0  exactly when y is not zero
for sigma eps < 0:  return < 0  exactly when y is not zero
```

---

## `light_cycles_suffice`

Lean proof: [line 2085](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2085)

**What it proves.** For every index type of stores, every finite set s of stores, every energy factor e that is zero at no store of s and every conversion c: c closes every light cycle between distinct stores of s (for the light sent from the store b to the store a, read with own energy E_b at b and E_a at a, with e_a E_a = e_b E_b, the account c_a E_a − c_b E_b is zero) exactly when it closes every pattern with Σ e·ℰ = 0 (every ℰ with Σ_{i in s} e_i ℰ_i = 0 has Σ_{i in s} c_i ℰ_i = 0), and exactly when c/e is the same at every store of s.

**Which theorem it extends, and how.** The first conjunct of (iii) of [`constant_runs_a_machine_that_creates_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L476), [`cycles_close_iff_ratio_const`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L209), says that c closes every pattern with Σ e·ℰ = 0 exactly when c/e is the same on s; its second conjunct gives the light pattern, which realizes the failure. This theorem, which calls the first, adds that closing the light cycles between distinct stores alone is equivalent to both: no other pattern is needed to decide (iii). Nothing of (iii) is weakened.

**What is under test.** Einstein's one fixed number, through every conversion of the readings that an entry added beside it could make: the conversion c is the object tested, on the comparison side, quantified and never assumed.

**Symbols.** As for (iii) in the section above: ι, any type that indexes stores; s, a finite set of stores; e_i, the energy factor of the store i (f for a store on a platform, γf for a store at rest with an observer in motion); c_i, the conversion of the readings at the store i into A's units; ℰ_i, the energy left in the store i, in its own reading. Besides: E_a and E_b, the own energy of the light sent from the store b to the store a, as read at a and at b.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | e_i ≠ 0 for every store i of s | `he : ∀ i ∈ s, e i ≠ 0` | mathematics (c/e is taken); e: A3.2 (DEFINITION) for stores on platforms, e = f; for stores at rest with observers in motion, e = γf (special relativity at a place, IMPORT, reduced) |
| G2 | In the light-cycle condition: stores a ≠ b of s, and E_a, E_b with e_a E_a = e_b E_b | `a ≠ b`, `e a * Ea = e b * Eb` | the light's step (DERIVED: the light's entry e·E is the same along its path, as L4 in conjunct (0) of the section above) |

The index type, the finite set, the energy factors and the conversion are any. No store is named: the stores a and b are every distinct stores of s. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. If c closes every light cycle: for stores i ≠ l of s, take a = i, b = l, E_a = e_l and E_b = e_i. Then e_a E_a = e_i e_l = e_b E_b (G2), so c_i e_l − c_l e_i = 0, and with e_i ≠ 0 and e_l ≠ 0 (G1): c_i/e_i = c_l/e_l. For i = l there is nothing to show. So c/e is the same on s.
2. If c/e is the same on s: c_a E_a = (c_a/e_a)(e_a E_a) and c_b E_b = (c_b/e_b)(e_b E_b) (G1); the two ratios agree and e_a E_a = e_b E_b (G2), so c_a E_a − c_b E_b = 0 for every light cycle.
3. Steps 1 and 2 are the second conjunct. The first conjunct of (iii), [`cycles_close_iff_ratio_const`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L209), gives: every pattern with Σ e·ℰ = 0 has Σ c·ℰ = 0 exactly when c/e is the same on s. Joined, the first conjunct. ∎

**Result.** (c closes every light cycle between distinct stores of s) ⟺ (every ℰ with Σ_{i in s} e_i ℰ_i = 0 has Σ_{i in s} c_i ℰ_i = 0); and (c closes every light cycle between distinct stores of s) ⟺ (c_i/e_i = c_l/e_l for every i and l of s). ∎

**What it means.** A closed cycle leaves a pattern with Σ e·ℰ = 0 (A3.1 with A3.2), and the light sent between two stores is a closed cycle that leaves the light pattern. So a conversion closes every closed cycle exactly when c/e is the same at every store, and the light cycles alone are needed for the converse: a conversion that closes the light sent between every two stores is already a constant times the energy factor, the variable.

**The premise of general relativity this touches.** As in the section above: the amount of energy of a source written as one number, the same for every observer. An entry added beside the number, a potential energy or any other entry that depends only on where energy is left, changes only the total conversion c; by this theorem the light cycles between stores alone decide whether that conversion closes every cycle, and they close only when it is a constant times e, the variable. The burden is on the premise wherever the energy factors of the stores differ (for stores on platforms, their clock rates).

**How to calculate with it.**

```
INPUT  s            a finite set of stores
       e_i, c_i     the energy factor (not zero) and the conversion of the store i

light sent from store b to store a, with e_a E_a = e_b E_b:
account(a, b) := c_a E_a - c_b E_b  =  E_b e_b (c_a/e_a - c_b/e_b)
every account(a, b) zero  <=>  c/e the same at every store of s  <=>  every pattern with sum(e E) zero has sum(c E) zero
```

---

## `fixed_number_balance_kept_iff_nothing_exchanged`

The author (3 December 2026): "This would violate the f dot dr requirement of all frames of all objects in the frame of reference that we're calculating."

Lean proof: [line 1649](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1649)

**What it proves.** For any finite number of bodies before and after an exchange of any form, all fixed numbers h, h′ whose energy balance is kept on a platform S, and every real inner-product space of velocities, with each body's momentum held as its fixed number times its velocity (A3-M, a named hypothesis, UNTRACED): the momentum balance kept by the observers on S is kept by the observers moving relative to them at every relative velocity below C exactly when nothing is exchanged, velocity by velocity; on a line, and along every direction that separates the velocities (one exists whenever velocities differ), it is kept on an open interval of speeds exactly when nothing is exchanged; otherwise, along such a direction, it holds at no more than K − 3 nonzero speeds below C, K the number of distinct velocities, and K is at least 3. Its defect is given exactly, on a line and in every direction; the energies the moving observers read differ from the fixed numbers by (γ_V − 1)H − γ_V κV·(Σ_i h_i w_i), before and after alike; and with the energy factor, the variable, both balances are kept at every relative velocity in every direction. Without A3-M, with each body's momentum one vector for every observer, the balance kept on S is kept for every relative velocity: no failure follows.

**What is under test.** This theorem tests Einstein's one fixed number used as the energy of each of any number of bodies by observers in relative motion; it does not test his test ∇_μT^μν = 0, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029)), and it does not test a solution of his equations, since with the energy factor, the variable, observers in relative motion keep every balance (the variable's conjuncts). The fixed numbers h and h′ are on the comparison side: the statement holds for every value of them, and they are never assumed.

**Symbols.**
- ι and ι′: any finite types that index the bodies before and after an exchange of any form (meeting, merging, splitting, scattering); either may hold any number of bodies.
- κ = 1/C² (`κ`), with C the unit of speed; χ, the unit of momentum (χ = κ, momentum = energy × velocity/C², is one instance). A velocity v is below C when κ|v|² < 1.
- S: the observers on a platform; the observers moving at V relative to them read at V (V = 0 is S itself).
- h_i and h′_j: the fixed numbers, each body's energy held as one number in every observer's law, before and after. H = Σ_i h_i.
- w_i and w′_j: the velocities of the bodies as S reads them; reals on a line, vectors of a real inner-product space E in every direction.
- p(V)_i and p′(V)_j: the momenta of the bodies as the observers moving at V read them. D(V) = Σ_i p(V)_i − Σ_j p′(V)_j: the momentum balance read at V, before minus after.
- γ = gam(κ, ·): gam(κ, v) = 1/√(1 − κv²) (Lean: [`gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L110)). γ_V = gam(κ, V) on a line and gam(κ, |V|) in every direction.
- velIn(V, w) = (w − V)/(1 − κwV) (`velIn κ V w`): the velocity the observers moving at V along a line read for a body moving at w.
- N(w) = w + (κγ_V²/(1 + γ_V))(V·w)V − γ_V V (`boostNum κ V w`), and boostVel(V, w) = N(w)/(γ_V(1 − κV·w)) (`boostVel κ V w`): the velocity read at V in every direction. q = κV·w.
- (NX), nothing is exchanged, velocity by velocity: for every velocity u, Σ_{i: w_i = u} h_i = Σ_{j: w′_j = u} h′_j. Nothing passes between bodies of different velocity.
- K: the number of distinct velocities among the w_i and the w′_j together (the Lean's `(Finset.univ.image w ∪ Finset.univ.image w').card`).
- E₀_i and E₀′_j: rest energies, for (c) and the variable.
- n: a unit direction (|n| = 1). It separates the velocities when distinct velocities among the w_i and w′_j have distinct components n·u.
- Q: the numerator polynomial of the derivation.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | κ > 0 | `hκ : 0 < κ` | κ = 1/C², C the unit of speed (DEFINITION) |
| G2 | χ ≠ 0 | `hχ : χ ≠ 0` | a unit of momentum |
| G3 | Σ_i h_i = Σ_j h′_j | `hE` | A3.1 kept on the platform S, for the fixed numbers |
| G4 | velIn(V, w) = (w − V)/(1 − κwV) | definition [`velIn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L757) | DEFINITION; its reading as the velocity the observers moving at V read: special relativity at a place (IMPORT, reduced) |
| G5 | N(w) = w + (κγ_V²/(1 + γ_V))(V·w)V − γ_V V | definition [`boostNum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1219) | DEFINITION |
| G6 | boostVel(V, w) = N(w)/(γ_V(1 − κV·w)) | definition [`boostVel`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1227) | DEFINITION; its reading as the velocity read at V in every direction: special relativity at a place (IMPORT, reduced on a line; its component along the motion is velIn, [`boostVel_along`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1324)) |
| G7 | Q(X) = Σ_{c in U} a_c Π_{c′ in U, c′ ≠ c} (1 − κc′X), for a finite set U of velocities and coefficients a_c | definition [`numPoly`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L907) | DEFINITION (mathematics); it enters the derivation, not the statement |

On a line, for every w, w′, p, p′:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G8 | κw_i² < 1 and κw′_j² < 1 for every body | `∀ i, κ * w i ^ 2 < 1`, `∀ j, κ * w' j ^ 2 < 1` | the class: velocities below C |
| G9 | **A3-M on a line:** for every V with κV² < 1, p(V)_i = χ h_i velIn(V, w_i) and p′(V)_j = χ h′_j velIn(V, w′_j) | the hypothesis on `p`, `p'` | **A3-M with the fixed numbers: UNTRACED, gap D-2**, a named hypothesis; the velocity read at V: G4 |
| G10 | Σ_i p(0)_i = Σ_j p′(0)_j | `∑ i, p 0 i = ∑ j, p' 0 j` | A3.4 kept on S |
| G11 | For (b): V₁ < V₂ with κV₁² < 1 and κV₂² < 1 | `V₁ < V₂`, `κ * V₁ ^ 2 < 1`, `κ * V₂ ^ 2 < 1` | mathematics: an open interval of speeds below C |
| G12 | For (c) and the variable: h_i = E₀_i γ(w_i), h′_j = E₀′_j γ(w′_j), and κV² < 1 | `∀ i, h i = E₀ i * gam κ (w i)`, … | the fixed numbers fixed in S's units; a hypothesis of (c) and of the variable's conjunct only (the energy E₀γ: DERIVED in special relativity at a place, [`energy_function`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L488)) |
| G13 | For the last clause of (c): Σ_i h_i w_i = 0; for its sign, besides, H > 0 and V ≠ 0 | `∑ i, h i * w i = 0`, `0 < ∑ i, h i`, `V ≠ 0` | the condition of that clause: S reads zero total momentum of the fixed numbers; mathematics |
| G14 | For (e): (NX) fails; and Z, a finite set of speeds, each with κV² < 1, V ≠ 0 and D(V) = 0 | `¬ (∀ u, …)`, the hypothesis on `Z` | mathematics: something is exchanged |

In every direction, for every w, w′, p, p′ with values in E:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G15 | κ\|w_i\|² < 1 and κ\|w′_j\|² < 1 for every body | `∀ i, κ * ‖w i‖ ^ 2 < 1`, … | the class |
| G16 | **A3-M in every direction:** for every V with κ\|V\|² < 1, p(V)_i = (χ h_i) boostVel(V, w_i) and p′(V)_j = (χ h′_j) boostVel(V, w′_j) | the hypothesis on `p`, `p'` | **A3-M with the fixed numbers: UNTRACED, gap D-2**, a named hypothesis; the velocity read at V: G6 |
| G17 | Σ_i p(0)_i = Σ_j p′(0)_j | `∑ i, p 0 i = ∑ j, p' 0 j` | A3.4 kept on S |
| G18 | \|n\| = 1, and κv² < 1 for the speed v along n | `‖n‖ = 1`, `κ * v ^ 2 < 1` | mathematics |
| G19 | n separates the velocities: n·u = n·u′ forces u = u′ for velocities u, u′ among the w_i and w′_j | `Set.InjOn (fun u => inner ℝ n u) (Set.range w ∪ Set.range w')` | mathematics |
| G20 | For the existence of such a direction: some velocities among the w_i and w′_j differ | `∃ u ∈ …, ∃ u' ∈ …, u ≠ u'` | mathematics |
| G21 | For (b) along n: v₁ < v₂ with κv₁² < 1 and κv₂² < 1; for (e) along n: (NX) fails, and Z is a finite set of speeds v, each with κv² < 1, v ≠ 0 and D(vn) = 0 | as G11 and G14 | mathematics |
| G22 | For (c) and the variable: h_i = E₀_i γ(\|w_i\|), h′_j = E₀′_j γ(\|w′_j\|), and κ\|V\|² < 1; for the last clause of (c), Σ_i h_i w_i = 0, and for its sign H > 0 and V ≠ 0 | `∀ i, h i = E₀ i * gam κ ‖w i‖`, … | as G12 and G13 |

Without A3-M, for every p, p′ with values in E:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G23 | p(V)_i = p(0)_i and p′(V)_j = p′(0)_j for every V: each body's momentum one vector for every observer | `∀ V i, p V i = p 0 i`, `∀ V j, p' V j = p' 0 j` | the reading that takes the place of A3-M |
| G24 | Σ_i p(0)_i = Σ_j p′(0)_j | `∑ i, p 0 i = ∑ j, p' 0 j` | A3.4 kept on S |

As stated in the Lean, every conjunct of the line part has G8, G9 and G10 among its hypotheses, and every conjunct of the part in every direction has G15, G16 and G17; (c) and the variable's conjuncts use G9 and G10 (G16 and G17) only at V = 0, where they give S's momentum balance of the fixed numbers, Σ_i h_i w_i = Σ_j h′_j w′_j (steps 5 and 24). The numbers of bodies, the fixed numbers, the velocities and the relative velocities below C, the directions, the space of velocities and the unit of momentum are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. The 3 of K − 3 is a number the mathematics produces: the energy balance and the momentum balance on S make V = 0 a double zero of a polynomial of degree at most K − 1. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

*Part 0: facts used throughout.*

1. [`compose_denom_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L761): for w and V below C, &nbsp; 1 − κwV > 0 &nbsp; ([`compose_inside`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L323) with −V).
2. [`velIn_split`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L770): where 1 − κwV ≠ 0, &nbsp; velIn(V, w) = −V + (1 − κV²)w + κV(1 − κV²)·w²/(1 − κwV). The first terms are affine in w.
3. [`velIn_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L779): &nbsp; velIn(0, w) = w: S reads the velocity itself.

*Part 1: on a line, the momenta.* Take w, w′, p, p′ with G8 to G10.

4. G9: for every V below C, &nbsp; D(V) = Σ_i χh_i velIn(V, w_i) − Σ_j χh′_j velIn(V, w′_j).
5. At V = 0, step 3 turns G10 into χΣ_i h_i w_i = χΣ_j h′_j w′_j, and χ ≠ 0 (G2): &nbsp; Σ_i h_i w_i = Σ_j h′_j w′_j, the fixed numbers' momentum balance on S.

*Part 2: (a), the defect ([`defect_line`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L882)).*

6. Step 2 for every body (step 1, G8): D(V) = χ[−V(Σh − Σh′) + (1 − κV²)(Σhw − Σh′w′) + κV(1 − κV²)(Σ_i h_i w_i²/(1 − κw_iV) − Σ_j h′_j w′_j²/(1 − κw′_jV))]. By G3 and step 5 the first two brackets are zero:
   &nbsp; D(V) = χκV(1 − κV²)[Σ_i h_i w_i²/(1 − κw_iV) − Σ_j h′_j w′_j²/(1 − κw′_jV)].

*Part 3: regrouped by velocity.*

7. [`sum_regroup_by_velocity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L825): for every function F of the velocity, &nbsp; Σ_i h_i F(w_i) − Σ_j h′_j F(w′_j) = Σ_{c in U} Δ_c F(c), &nbsp; with U the set of the K distinct velocities before and after, and Δ_c = Σ_{i: w_i = c} h_i − Σ_{j: w′_j = c} h′_j.
8. With F = 1 and G3: Σ_c Δ_c = 0. With F(c) = c and step 5: Σ_c cΔ_c = 0. With F(c) = c²/(1 − κcV), step 6: &nbsp; D(V) = χκV(1 − κV²) Σ_{c in U} c²Δ_c/(1 − κcV).
9. [`agree_iff_every_test`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L855): (NX) ⟺ Σ_i h_i F(w_i) = Σ_j h′_j F(w′_j) for every F: one way by step 7; the other with F the function that is 1 at u and 0 elsewhere.
10. (NX) ⟹ D(V) = 0 for every V below C: step 9 with F = velIn(V, ·), and step 4.

*Part 4: the polynomial.*

11. Q(X) = Σ_{c in U} c²Δ_c Π_{c′ ≠ c}(1 − κc′X) (G7). [`numPoly_eval`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L911), [`numPoly_eval_good`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L922): where no 1 − κcV is zero, &nbsp; Q(V) = (Σ_c c²Δ_c/(1 − κcV))·Π_c (1 − κcV). Every c of U is below C (G8), so for V below C no 1 − κcV is zero (step 1).
12. For V ≠ 0 below C with D(V) = 0: χκV(1 − κV²) ≠ 0 (G1, G2), so Σ_c c²Δ_c/(1 − κcV) = 0 (step 8) and &nbsp; Q(V) = 0.
13. If Q = 0, then Δ_c = 0 for every c of U. At X = 1/(κm), m ≠ 0 in U, Q keeps only the term of m, m²Δ_m Π_{c′ ≠ m}(1 − c′/m), whose product is not zero because the velocities of U are distinct ([`numPoly_eval_pole`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L937)); so m²Δ_m = 0 and Δ_m = 0 ([`numPoly_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L957)). If the velocity 0 is in U, its Δ is −Σ_{c ≠ 0} Δ_c = 0 (step 8).
14. If Δ_c = 0 for every c of U, (NX) holds: for a velocity outside U both sums of (NX) are empty.

*Part 5: (b) ([`line_kept_iff_and_speeds`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1058)).*

15. Take V₁ < V₂ with G11; every V of the open interval (V₁, V₂) is below C. If D = 0 on (V₁, V₂), Q(V) = 0 at every V ≠ 0 of it (step 12), infinitely many speeds; a polynomial with infinitely many roots is zero (Mathlib's `Polynomial.eq_zero_of_infinite_isRoot`), so Δ = 0 on U (step 13) and (NX) holds (step 14). Conversely, (NX) gives D = 0 there (step 10).
16. If D(V) = 0 for every V below C, it is zero on the open interval from −1/(κ + 1) to 1/(κ + 1), which lies below C (κ/(κ + 1)² < 1), and step 15 gives (NX). Conversely, step 10.

*Part 6: (e).*

17. [`not_poles_infinite`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L986), [`numPoly_balances`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1004): at every speed V with no pole, Δ_c/(1 − κcV) = Δ_c + κV·cΔ_c + κ²V²·c²Δ_c/(1 − κcV); summed over U, the first sums are zero (step 8). So the numerator of Σ_c Δ_c/(1 − κcV) and κ²X²·Q agree at infinitely many speeds, and they are the same polynomial (Mathlib's `Polynomial.eq_of_infinite_eval_eq`): the energy balance and the momentum balance on S make V = 0 a double zero.
18. [`numPoly_natDegree`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L968): the numerator of Σ_c Δ_c/(1 − κcV) has degree at most K − 1. [`numPoly_degree_three`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1029): if Q ≠ 0, then deg Q + 2 ≤ K − 1, that is, &nbsp; deg Q + 3 ≤ K.
19. If (NX) fails, Q ≠ 0 (steps 13 and 14), so K ≥ 3; and every finite set Z of nonzero speeds below C with D = 0 lies among the roots of Q (step 12), so &nbsp; |Z| ≤ deg Q ≤ K − 3 &nbsp; (Mathlib's `Polynomial.card_roots'`).

*Part 7: (c), the energies ([`energies_line`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L805)).* With G12.

20. Per body, [`energy_momentum_change_of_frame`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L614) with the unit 1: &nbsp; E₀_i γ(velIn(V, w_i)) = γ_V h_i − γ_V V κ h_i w_i. Summed, minus Σ_i h_i: &nbsp; Σ_i E₀_i γ(velIn(V, w_i)) − H = (γ_V − 1)H − γ_V V(κΣ_i h_i w_i). After the exchange the same, with Σ_j h′_j = H (G3) and Σ_j h′_j w′_j = Σ_i h_i w_i (step 5): the same right side.
21. With G13: (γ_V − 1)H = H(e^(ln γ_V) − 1), since γ_V > 0 ([`gam_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L115)); and γ_V > 1 for V ≠ 0 below C ([`one_lt_gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L785): √(1 − κV²) < 1), so with H > 0 it is positive.

*Part 8: the variable on a line.* With G12.

22. By G3 and step 5: Σ_i E₀_i γ(w_i) = Σ_j E₀′_j γ(w′_j) and Σ_i χE₀_i γ(w_i) w_i = Σ_j χE₀′_j γ(w′_j) w′_j. [`balance_kept_in_every_frame`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L638) gives both balances at every V below C, with each body's energy E₀γ and momentum χE₀γ·velIn read at V.

*Part 9: in every direction, the facts.*

23. [`boost_denom_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1231): for V and w below C, 1 − κV·w > 0 (Cauchy–Schwarz). [`gamma_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1252): γ_V > 0, γ_V²(1 − κ|V|²) = 1 and |V|²·κγ_V²/(1 + γ_V) = γ_V − 1.
24. [`boostVel_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1316): boostVel(0, w) = w. So G17 with G16 at V = 0 reads χΣ_i h_i w_i = χΣ_j h′_j w′_j, and χ ≠ 0 gives &nbsp; Σ_i h_i w_i = Σ_j h′_j w′_j (vectors).

*Part 10: (d), the defect in every direction.*

25. [`sum_boostNum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1355): N is affine in w, so &nbsp; Σ_i h_i N(w_i) = Σ_i h_i w_i + (κγ_V²/(1 + γ_V))(V·Σ_i h_i w_i)V − γ_V(Σ_i h_i)V &nbsp; depends only on the totals, the same before and after (G3, step 24). [`defect_every_direction`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1375): per body, with 1/(1 − q) = 1 + q/(1 − q) (step 23), (χk)·boostVel(V, u) = (χ/γ_V)(k N(u) + k(q/(1 − q))N(u)); summed before minus after, the first parts cancel:
   &nbsp; D(V) = (χ/γ_V)[Σ_i h_i (q_i/(1 − q_i)) N(w_i) − Σ_j h′_j (q′_j/(1 − q′_j)) N(w′_j)], &nbsp; q_i = κV·w_i, q′_j = κV·w′_j.
26. Along a unit direction n with V = vn ([`boostVel_along`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1324)): n·boostVel(vn, w) = velIn(v, n·w), the composition on a line. So ([`component_defect`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1476)) n·D(vn) = Σ_i χh_i velIn(v, n·w_i) − Σ_j χh′_j velIn(v, n·w′_j). The components lie below C ([`component_in_range`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1489): κ(n·w)² ≤ κ|w|² < 1), and n·Σ_i h_i w_i = n·Σ_j h′_j w′_j (step 24), so step 6 for the components gives
   &nbsp; n·D(vn) = χκv(1 − κv²)[Σ_i h_i (n·w_i)²/(1 − κ(n·w_i)v) − Σ_j h′_j (n·w′_j)²/(1 − κ(n·w′_j)v)].
27. (NX) ⟹ D(V) = 0 for every V below C: for every vector x, x·D(V) = Σ_i h_i F(w_i) − Σ_j h′_j F(w′_j) with F(u) = χ x·boostVel(V, u), which is zero by step 9; a vector whose inner product with every vector is zero is zero.
28. Along a separating n (G19), [`agree_map`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1502): (NX) for the components n·w ⟺ (NX) for the velocities, because n· is one to one on them. With step 26, step 15 for the components gives: D(vn) = 0 for every v in (v₁, v₂) ⟹ (NX); conversely, step 27.
29. A separating direction exists whenever velocities differ (G20). [`exists_not_orthogonal`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1530): for every finite set of nonzero vectors there is a vector m orthogonal to none of them; by induction on the set, if m′ is orthogonal to the new vector d₀, then m′ + t d₀ serves for every t ≠ 0 outside a finite set of values: finitely many planes do not cover the space. [`exists_separating`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1565): take the differences u − u′ of distinct velocities, all nonzero; n = m/|m| is a unit direction, and n·u = n·u′ forces m·(u − u′) = 0, so u = u′.
30. Every relative velocity in every direction: if D(V) = 0 for every V below C and some velocities differ, step 29 gives a separating n, and step 28 on the open interval from −1/(κ + 1) to 1/(κ + 1) along n gives (NX). If no velocities differ (all are one velocity u₀, or there are none), Σ_i h_i F(w_i) = HF(u₀) = (Σ_j h′_j)F(u₀) (G3), and step 9 gives (NX). Conversely, step 27.
31. (e) along a separating n: if (NX) fails, it fails for the components (step 28), and step 19 for the components gives at least 3 distinct components and |Z| at most their number less 3; that number is K, because n· is one to one on the velocities.

*Part 11: (c) and the variable in every direction.* With G22.

32. [`boostNum_norm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1264): κ|N(w)|² = κ|w|² + γ_V²(1 − κV·w)² − 1. [`boostVel_gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1286): then (γ_V(1 − q)γ(|w|))²·(1 − κ|boostVel(V, w)|²) = 1 with a positive coefficient, and [`coeff_eq_gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L273) gives: the velocity read is below C, and &nbsp; γ(|boostVel(V, w)|) = γ_V γ(|w|)(1 − κV·w).
33. [`energies_every_direction`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1461): with h_i = E₀_i γ(|w_i|), per body E₀_i γ(|boostVel(V, w_i)|) = γ_V h_i − γ_V κV·(h_i w_i); summed, minus H: &nbsp; (γ_V − 1)H − γ_V κV·(Σ_i h_i w_i); after the exchange the same right side (G3, step 24). Where Σ_i h_i w_i = 0 it is H(e^(ln γ_V) − 1), positive for H > 0 and V ≠ 0 (step 21, with |V| ≠ 0).
34. [`variable_every_direction`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1420): per body, the energy read at V is γ_V E₀γ(|w|) − γ_V κV·(E₀γ(|w|)w) (step 32), and the momentum read at V is χE₀γ(|w|)N(w): the factor γ_V(1 − q) cancels the denominator of boostVel. Both depend only on the totals Σ E₀γ(|w|) and Σ E₀γ(|w|)w (step 25), which are the same before and after (G22, G3, step 24).

*Part 12: without A3-M.*

35. With G23 and G24, for every V: &nbsp; Σ_i p(V)_i = Σ_i p(0)_i = Σ_j p′(0)_j = Σ_j p′(V)_j.

**Result.** For any finite ι and ι′, every κ and χ with G1 and G2, every fixed numbers h, h′ with G3, and every real inner-product space E of velocities:

- on a line, for every w, w′, p, p′ with G8, G9 and G10:
  - (a) for every V with κV² < 1: &nbsp; D(V) = χκV(1 − κV²)[Σ_i h_i w_i²/(1 − κw_iV) − Σ_j h′_j w′_j²/(1 − κw′_jV)];
  - (b) for every V₁, V₂ with G11: (D(V) = 0 for every V in (V₁, V₂)) ⟺ (NX); and (D(V) = 0 for every V with κV² < 1) ⟺ (NX);
  - (c) for every E₀, E₀′ and V with G12: Σ_i E₀_i γ(velIn(V, w_i)) − H = (γ_V − 1)H − γ_V V(κΣ_i h_i w_i), and Σ_j E₀′_j γ(velIn(V, w′_j)) − Σ_j h′_j is the same; and if Σ_i h_i w_i = 0, then Σ_i E₀_i γ(velIn(V, w_i)) − H = H(e^(ln γ_V) − 1), which is positive when H > 0 and V ≠ 0;
  - (e) if (NX) fails: K ≥ 3, and every finite set Z of speeds with κV² < 1, V ≠ 0 and D(V) = 0 has |Z| ≤ K − 3;
  - the variable: for every E₀, E₀′ and V with G12, Σ_i E₀_i γ(velIn(V, w_i)) = Σ_j E₀′_j γ(velIn(V, w′_j)) and Σ_i χE₀_i γ(velIn(V, w_i))·velIn(V, w_i) = Σ_j χE₀′_j γ(velIn(V, w′_j))·velIn(V, w′_j);
- in every direction, for every w, w′, p, p′ with G15, G16 and G17:
  - (d) for every V with κ|V|² < 1: &nbsp; D(V) = (χ/γ_V)[Σ_i h_i (q_i/(1 − q_i)) N(w_i) − Σ_j h′_j (q′_j/(1 − q′_j)) N(w′_j)];
  - for every unit n and every v with κv² < 1: n·D(vn) = χκv(1 − κv²)[Σ_i h_i (n·w_i)²/(1 − κ(n·w_i)v) − Σ_j h′_j (n·w′_j)²/(1 − κ(n·w′_j)v)];
  - for every unit n with G19 and every v₁, v₂ with G21: (D(vn) = 0 for every v in (v₁, v₂)) ⟺ (NX);
  - with G20, there is a unit n with G19;
  - (D(V) = 0 for every V with κ|V|² < 1) ⟺ (NX);
  - (e) for every unit n with G19, if (NX) fails: K ≥ 3, and every finite set Z of speeds v with κv² < 1, v ≠ 0 and D(vn) = 0 has |Z| ≤ K − 3;
  - (c) for every E₀, E₀′ and V with G22: Σ_i E₀_i γ(|boostVel(V, w_i)|) − H = (γ_V − 1)H − γ_V κV·(Σ_i h_i w_i), and Σ_j E₀′_j γ(|boostVel(V, w′_j)|) − Σ_j h′_j is the same; and if Σ_i h_i w_i = 0, then Σ_i E₀_i γ(|boostVel(V, w_i)|) − H = H(e^(ln γ_V) − 1), which is positive when H > 0 and V ≠ 0;
  - the variable: for every E₀, E₀′ and V with G22, Σ_i E₀_i γ(|boostVel(V, w_i)|) = Σ_j E₀′_j γ(|boostVel(V, w′_j)|) and Σ_i χE₀_i γ(|boostVel(V, w_i)|)·boostVel(V, w_i) = Σ_j χE₀′_j γ(|boostVel(V, w′_j)|)·boostVel(V, w′_j);
- without A3-M, for every p, p′ with G23 and G24: D(V) = 0 for every V. ∎

**What it means.** With each body's energy held as one fixed number and its momentum as that number times its velocity (A3-M), a momentum balance kept on a platform is kept at every relative velocity only when nothing passes between bodies of different velocity; when something does, along every direction that separates the velocities it holds at no more than K − 3 nonzero speeds. With the energy factor, the variable, both balances are kept at every relative velocity in every direction. Without A3-M the mathematics gives no failure.

**The premise of general relativity this touches.** Stated as a premise: each body's energy is one number, the same for every observer, with its momentum that number times its velocity over C². Einstein's printed number is fixed for a source at rest (1915, p. 834), and his printed lines write none for moving bodies; the premise is the use of one fixed number as each body's energy by observers in relative motion. By this theorem, with that premise and A3-M, a momentum balance kept on a platform is kept at every relative velocity exactly when nothing is exchanged, velocity by velocity, and along every direction that separates the velocities an exchange leaves it kept at no more than K − 3 nonzero speeds; the energies those numbers hold differ from what the moving observers read by (γ_V − 1)H − γ_V κV·(Σ_i h_i w_i), and where S reads zero total momentum by H(e^(ln γ_V) − 1). The burden is on the premise wherever bodies in relative motion exchange energy. The momentum clause is A3-M, UNTRACED (gap D-2): without it, with each body's momentum one vector for every observer, the balance is kept for every relative velocity (the last conjunct). Where the premise and the theorem give the same balance, that agreement is not a result.

**The observation that could decide.** A meeting of bodies whose energies and momenta are read by the observers on a platform and by observers moving relative to them along a direction that separates the bodies' velocities: with each body's energy as one fixed number and its momentum by A3-M, the momentum balance misses D(V) as in (a) and (d); with the energy factor it is kept.

**What it does not show.** As the Lean file states it:
- Exchanges between bodies at places of different clock rate and in relative motion together; the box of conjunct (iv) of [`constant_runs_a_machine_that_creates_energy`](#constant_runs_a_machine_that_creates_energy) is the combination carried here.
- Arrangements that change in time.
- Any statement about a solution of Einstein's equations.
- Without A3-M no failure follows: the momentum conjuncts rest on it.

**How to calculate with it.** Given the fixed numbers and the velocities of the bodies before and after an exchange, as S reads them, with both balances kept on S, the lines below give the momentum the moving observers miss, the energies they read, and whether the balance can hold. The marks (a) to (e) are the conjuncts above.

```
INPUT  kappa      1 / C^2
       chi        the unit of momentum (chi = kappa for momentum = energy * velocity / C^2)
       before     bodies i: fixed numbers h_i, velocities w_i read by S, |w_i| < C
       after      bodies j: fixed numbers h'_j, velocities w'_j read by S, |w'_j| < C
                  with sum h = sum h' and sum h w = sum h' w' (both balances kept on S)
       V          the velocity of the moving observers relative to S, |V| < C

gamma(v)  := 1 / sqrt(1 - kappa |v|^2)
velIn(V, w) := (w - V) / (1 - kappa w V)                      # on a line
D(V)      := chi kappa V (1 - kappa V^2) * ( sum_i h_i w_i^2 / (1 - kappa w_i V)
                                            - sum_j h'_j w'_j^2 / (1 - kappa w'_j V) )   (a)

# every direction
q         := kappa V . w
N(w)      := w + (kappa gamma(V)^2 / (1 + gamma(V))) (V . w) V - gamma(V) V
D(V)      := (chi / gamma(V)) * ( sum_i h_i q_i/(1 - q_i) N(w_i) - sum_j h'_j q'_j/(1 - q'_j) N(w'_j) )   (d)
along a unit n with V = v n: the component n . D(v n) is (a) with the components n . w

# can the balance hold?                                                                    (b), (e)
Delta(c)  := sum of h_i with w_i = c  minus  sum of h'_j with w'_j = c, for each distinct velocity c
if Delta(c) is zero for every c: D(V) is zero for every V
otherwise: K := the number of distinct velocities (at least 3); along every separating direction
           D is zero at no more than K - 3 nonzero speeds below C

# the energies, with h fixed in S's units (h_i = E0_i gamma(w_i))                          (c)
read_minus_fixed := (gamma(V) - 1) * sum h - gamma(V) * kappa V . (sum h w)   # before and after alike
                    # where sum h w is zero: (sum h) * (exp(ln gamma(V)) - 1), positive for V not zero

# the variable: energy E0 gamma, momentum chi E0 gamma w, read at V                          
both balances hold at every V, in every direction
```

> **TOY CALCULATION (not load bearing)**
>
> This is a toy calculation to help explain the general counterexample above. It is not load bearing and is not required for the proof.
>
> On a line, with χ = κ = 1/C²: two bodies of rest energy E move at +3C/5 and −3C/5 in S and merge into a body at rest in S. Then γ(3C/5) = 5/4, and the merged body's rest energy is 5E/2. The fixed numbers are fixed in S's units: 5E/4 and 5E/4 before, 5E/2 after. The observers move at V = 3C/5, γ_V = 5/4. The velocities are 3 distinct ones, so K − 3 is zero: the balance can hold at no nonzero speed.
>
> | Read at V | Before | After | Kept? |
> |---|---|---|---|
> | velocities | 0 and −15C/17 | −3C/5 | |
> | variable energy | E + 17E/8 = 25E/8 | 25E/8 | yes |
> | variable momentum | 0 − 15E/(8C) | −15E/(8C) | yes |
> | fixed-number energy | 5E/2 | 5E/2 | yes, but the moving observers read 25E/8: (γ_V − 1)·5E/2 = 5E/8 more |
> | fixed-number momentum | −75E/(68C) | −102E/(68C) | no: before minus after is 27E/(68C) |
>
> The formula (a) gives D = 27E/(68C). On S both accounts agree (energy 5E/2, momentum 0); the fixed numbers fail only for the observers who move relative to S.

---

## `ce_l3_without_A3M`

Lean proof: [line 2314](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2314)

**What it proves.** For any finite numbers of bodies before and after an exchange of any form, every κ > 0, every unit χ ≠ 0 and all fixed numbers h, h′ whose energy balance Σ_i h_i = Σ_j h′_j is kept on S, with no A3-M with the fixed numbers:
- on a line, for every velocities w, w′ below C, every rest energies E₀, E₀′ with each fixed number fixed in S's units (h_i = E₀_i γ(w_i), h′_j = E₀′_j γ(w′_j)) and every relative velocity V below C:
  - each side's energies read at V minus its fixed numbers: &nbsp; Σ_i E₀_i γ(velIn(V, w_i)) − Σ_i h_i = (γ_V − 1)Σ_i h_i − γ_V V(κΣ_i h_i w_i), &nbsp; and &nbsp; Σ_j E₀′_j γ(velIn(V, w′_j)) − Σ_j h′_j = (γ_V − 1)Σ_j h′_j − γ_V V(κΣ_j h′_j w′_j);
  - where Σ_i h_i w_i = 0, the first is H(e^(ln γ_V) − 1), and it is positive when H > 0 and V ≠ 0;
  - for V ≠ 0: the second equals the first exactly when Σ_i h_i w_i = Σ_j h′_j w′_j;
  - where Σ_i h_i w_i = Σ_j h′_j w′_j, the variable keeps both balances at V: Σ_i E₀_i γ(velIn(V, w_i)) = Σ_j E₀′_j γ(velIn(V, w′_j)) and Σ_i χE₀_i γ(velIn(V, w_i))·velIn(V, w_i) = Σ_j χE₀′_j γ(velIn(V, w′_j))·velIn(V, w′_j);
- in every real inner-product space E of velocities, for every w, w′ below C and every E₀, E₀′ with h_i = E₀_i γ(|w_i|) and h′_j = E₀′_j γ(|w′_j|):
  - for every V below C, each side's energies read at V minus its fixed numbers are (γ_V − 1)Σ_i h_i − γ_V κV·(Σ_i h_i w_i), and (γ_V − 1)Σ_j h′_j − γ_V κV·(Σ_j h′_j w′_j); where Σ_i h_i w_i = 0, the first is H(e^(ln γ_V) − 1), positive when H > 0 and V ≠ 0;
  - (the second equals the first at every V below C) exactly when Σ_i h_i w_i = Σ_j h′_j w′_j;
  - where Σ_i h_i w_i = Σ_j h′_j w′_j, the variable keeps both balances at every V below C, with the velocities read at V by boostVel.

**Which theorem it extends, and how.** In [`fixed_number_balance_kept_iff_nothing_exchanged`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1649), (c) and the variable's conjuncts stand under A3-M with the fixed numbers (G9 and G16 there) and the momentum balance on S (G10 and G17), which they use only at V = 0, where these give Σ_i h_i w_i = Σ_j h′_j w′_j (steps 5 and 24 there). Here they stand with no A3-M: each side's energies need no momentum hypothesis at all; before and after alike, and the variable's two balances, need only Σ_i h_i w_i = Σ_j h′_j w′_j; and the equivalence of before and after alike with that balance is added. The conjuncts there are its instances: A3-M with the balance on S gives Σ_i h_i w_i = Σ_j h′_j w′_j (steps 5 and 24 there), and this theorem then gives them. Nothing there is weakened; the momentum conjuncts there are not touched.

**What is under test.** As in the section above: Einstein's one fixed number used as the energy of each body by observers in relative motion. Not his test, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029)), and not a solution of his equations. The fixed numbers h and h′ are on the comparison side: the statement holds for every value of them, and they are never assumed.

**Symbols.** As in the section above: ι and ι′, any finite types that index the bodies before and after; κ = 1/C²; χ, the unit of momentum; S, the observers on a platform; h_i, h′_j, the fixed numbers, H = Σ_i h_i; w_i, w′_j, the velocities as S reads them; E₀_i, E₀′_j, rest energies; γ = gam(κ, ·) (Lean: [`gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L110)), γ_V = gam(κ, V) on a line and gam(κ, |V|) in every direction; velIn(V, w) (definition [`velIn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L757)) and boostVel(V, w) (definition [`boostVel`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1227)), the velocities read at V on a line and in every direction. A3-M with the fixed numbers (each body's momentum its fixed number times its velocity as read at V) is no hypothesis here.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | κ > 0 | `hκ : 0 < κ` | κ = 1/C², C the unit of speed (DEFINITION) |
| G2 | χ ≠ 0 | `hχ : χ ≠ 0` | a unit of momentum |
| G3 | Σ_i h_i = Σ_j h′_j | `hE` | A3.1 kept on the platform S, for the fixed numbers |

On a line, for every w, w′, E₀, E₀′:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G4 | κw_i² < 1 and κw′_j² < 1 for every body | `∀ i, κ * w i ^ 2 < 1`, `∀ j, κ * w' j ^ 2 < 1` | the class: velocities below C |
| G5 | h_i = E₀_i γ(w_i) and h′_j = E₀′_j γ(w′_j) | `∀ i, h i = E₀ i * gam κ (w i)`, `∀ j, h' j = E₀' j * gam κ (w' j)` | the fixed numbers fixed in S's units: a hypothesis (the energy E₀γ: DERIVED in special relativity at a place, [`energy_function`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L488)) |
| G6 | κV² < 1 | `κ * V ^ 2 < 1` | the class: a relative velocity below C. The energies E₀γ and the velocities (velIn) read at V: special relativity at a place (IMPORT, reduced) |
| G7 | For the second clause: Σ_i h_i w_i = 0; for its sign, besides, H > 0 and V ≠ 0 | `∑ i, h i * w i = 0`, `0 < ∑ i, h i`, `V ≠ 0` | the condition of that clause: S reads zero total momentum of the fixed numbers; mathematics |
| G8 | For the third clause: V ≠ 0 | `V ≠ 0` | mathematics |
| G9 | For the fourth clause: Σ_i h_i w_i = Σ_j h′_j w′_j | `∑ i, h i * w i = ∑ j, h' j * w' j` | the bodies' momentum balance on S (A3.4 kept on S): with h fixed in S's units (G5), the balance of the momenta χE₀γ(w)w, the momentum of special relativity at a place, A3-M as it carries it, at V = 0 only (UNTRACED, gap D-2). The variable's momentum χE₀γ·velIn read at V, in the conclusion: special relativity at a place with A3-M as it carries it (IMPORT, reduced; A3-M UNTRACED, gap D-2) |

In every direction, for every w, w′, E₀, E₀′ with values of w, w′ in E:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G10 | κ\|w_i\|² < 1 and κ\|w′_j\|² < 1 for every body | `∀ i, κ * ‖w i‖ ^ 2 < 1`, … | the class |
| G11 | h_i = E₀_i γ(\|w_i\|) and h′_j = E₀′_j γ(\|w′_j\|) | `∀ i, h i = E₀ i * gam κ ‖w i‖`, … | as G5 |
| G12 | For the first clause: κ\|V\|² < 1; for its last part Σ_i h_i w_i = 0, and for its sign H > 0 and V ≠ 0 | `κ * ‖V‖ ^ 2 < 1`, `∑ i, h i • w i = 0`, … | as G6 and G7, with boostVel |
| G13 | For the third clause: Σ_i h_i w_i = Σ_j h′_j w′_j (vectors) | `∑ i, h i • w i = ∑ j, h' j • w' j` | as G9 |

The numbers of bodies, the fixed numbers, the velocities and the relative velocities below C, the directions, the space of velocities and the unit of momentum are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

*On a line* ([`energies_and_variable_line`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2112) and [`energies_alike_iff_balance_line`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2193), steps).

1. [`energies_line`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L805) for each side by itself, with G4, G5 and G6 (step 20 of the section above, per side): &nbsp; Σ_i E₀_i γ(velIn(V, w_i)) − Σ_i h_i = (γ_V − 1)Σ_i h_i − γ_V V(κΣ_i h_i w_i), &nbsp; and the same after with h′ and w′. No momentum hypothesis is used.
2. With G7: (γ_V − 1)H = H(e^(ln γ_V) − 1), since γ_V > 0 ([`gam_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L115)); and γ_V > 1 for V ≠ 0 ([`one_lt_gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L785)), so with H > 0 it is positive.
3. With G3, step 1 for both sides: &nbsp; (after) − (before) = γ_V V κ(Σ_i h_i w_i − Σ_j h′_j w′_j). &nbsp; With G8, γ_V > 0 and κ > 0 (G1), it is zero exactly when Σ_i h_i w_i = Σ_j h′_j w′_j.
4. With G9: G3 and G5 give Σ_i E₀_i γ(w_i) = Σ_j E₀′_j γ(w′_j) and Σ_i χE₀_i γ(w_i)w_i = Σ_j χE₀′_j γ(w′_j)w′_j, and [`balance_kept_in_every_frame`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L638) gives both balances at V (step 22 of the section above, with G9 in the place of step 5).

*In every direction* ([`energies_and_variable_every_direction`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2151) and [`energies_alike_iff_balance_every_direction`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2224), steps).

5. [`energies_every_direction`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1461) for each side by itself, with G10, G11 and G12 (step 33 of the section above, per side): (γ_V − 1)Σ_i h_i − γ_V κV·(Σ_i h_i w_i), and the same after. Where Σ_i h_i w_i = 0 it is H(e^(ln γ_V) − 1) (γ_V > 0, [`gamma_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1252)), positive for H > 0 and V ≠ 0 (|V| ≠ 0, [`one_lt_gam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L785)).
6. With G3: &nbsp; (after) − (before) = γ_V κV·Δ, &nbsp; Δ = Σ_i h_i w_i − Σ_j h′_j w′_j. If Δ = 0, it is zero at every V. Conversely, suppose it is zero at every V below C. Take V = sΔ with s = 1/(1 + κ|Δ|²) > 0: κ|V|² = s²·κ|Δ|² < 1 ([`small_factor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L2214), a step: x/(1 + x)² < 1 for every x ≥ 0), so V is below C, and then γ_V κ s|Δ|² = 0 with γ_V > 0 ([`gamma_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1252)), κ > 0 and s > 0: |Δ|² = 0, so Δ = 0.
7. With G13: G3 and G11 give the totals Σ E₀γ(|w|) and Σ E₀γ(|w|)w the same before and after, and [`variable_every_direction`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L1420) gives both balances at every V below C (step 34 of the section above). ∎

**Result.** For any finite ι and ι′, every κ and χ with G1 and G2, and every h, h′ with G3:
- on a line, for every w, w′, E₀, E₀′ with G4 and G5 and every V with G6: the two formulas of step 1; with G7, Σ_i E₀_i γ(velIn(V, w_i)) − H = H(e^(ln γ_V) − 1), positive when H > 0 and V ≠ 0; with G8, (Σ_j E₀′_j γ(velIn(V, w′_j)) − Σ_j h′_j = Σ_i E₀_i γ(velIn(V, w_i)) − Σ_i h_i) ⟺ Σ_i h_i w_i = Σ_j h′_j w′_j; with G9, the variable's two balances at V;
- in every real inner-product space E, for every w, w′, E₀, E₀′ with G10 and G11: for every V with κ|V|² < 1 the two formulas of step 5, and with G12 their value and sign where Σ_i h_i w_i = 0; (the two sides equal at every V with κ|V|² < 1) ⟺ Σ_i h_i w_i = Σ_j h′_j w′_j; with G13, the variable's two balances at every V with κ|V|² < 1. ∎

**What it means.** Fixed in S's units, the fixed numbers are not what observers moving relative to S read, and that needs no A3-M: each side's energies read at V exceed its fixed numbers by (γ_V − 1)H − γ_V κV·(Σ h w), and, where S reads zero total momentum of the fixed numbers, by H(e^(ln γ_V) − 1) > 0 for every V ≠ 0 (H > 0). With the energy balance kept on S, those differences agree before and after (at a nonzero relative velocity on a line; at every relative velocity in every direction) exactly when the bodies' momentum balance on S holds, and with that balance the energy factor, the variable, keeps both balances at every relative velocity. Of the imports and untraced premises, the energy part rests on special relativity at a place (IMPORT, reduced) alone; A3-M does not enter it.

**The premise of general relativity this touches.** Stated as a premise: each body's energy is one number, the same for every observer. Einstein's printed number is fixed for a source at rest (1915, p. 834), and his printed lines write none for moving bodies; the premise is the use of one fixed number as each body's energy by observers in relative motion. By this theorem, with no A3-M, the numbers fixed in S's units differ from what the moving observers read by (γ_V − 1)H − γ_V κV·(Σ h w), and by H(e^(ln γ_V) − 1) > 0 for every V ≠ 0 where S reads zero total momentum. The burden is on the premise wherever bodies are read by observers in relative motion. Where the premise and the theorem give the same energies, that agreement is not a result.

**The observation that could decide.** A meeting of bodies whose energies are read by the observers on a platform and by observers moving relative to them: with each body's energy as one fixed number, fixed in S's units, the moving observers read more by (γ_V − 1)H − γ_V κV·(Σ h w). No such observation is on file.

**What it does not show.**
- The momentum conjuncts (a), (b), (d) and (e) of the section above: they rest on A3-M with the fixed numbers (UNTRACED, gap D-2), and this theorem does not touch them.
- Exchanges between bodies at places of different clock rate and in relative motion together; arrangements that change in time.
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given the fixed numbers, fixed in S's units, and the velocities before and after, as S reads them, with the energy balance kept on S:

```
INPUT  kappa      1 / C^2
       before     bodies i: rest energies E0_i, velocities w_i read by S, |w_i| < C;  h_i := E0_i gamma(w_i)
       after      bodies j: rest energies E0'_j, velocities w'_j read by S, |w'_j| < C;  h'_j := E0'_j gamma(w'_j)
                  with sum h = sum h'  (no momentum hypothesis, no A3-M)
       V          the velocity of the moving observers relative to S, |V| < C

read_minus_fixed(before) := (gamma(V) - 1) sum h  - gamma(V) kappa V . (sum h w)
read_minus_fixed(after)  := (gamma(V) - 1) sum h' - gamma(V) kappa V . (sum h' w')
after - before           =  gamma(V) kappa V . (sum h w - sum h' w')
where sum h w is zero:   read_minus_fixed(before) = (sum h)(exp(ln gamma(V)) - 1), positive for V not zero
alike  <=>  sum h w = sum h' w'     (on a line: at any nonzero V; in every direction: at every V)
with sum h w = sum h' w':  the variable (energy E0 gamma, momentum chi E0 gamma w, read at V) keeps both balances
```
