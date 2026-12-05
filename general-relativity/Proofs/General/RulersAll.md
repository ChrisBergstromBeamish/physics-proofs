# Physics proofs for `RulersAll.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/RulersAll.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean)

One section per Lean proof, under the Lean proof's own name.

---

## `light_time_coefficient_every_rulers`

Lean proof: [line 268](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L268)

**What it proves.** For every real slope γ₁, every u₀ > 0, every y > 0 and every measurable second coefficient k with Y(u) = 1 − γ₁u + u²k(u) ≥ y at every u in (0, u₀], with Λ(u) = ∫₀ᵘ dt/Y(t): (i) if u·k(u) → 0 as u → 0⁺, then (e^(Λ(u))/Y(u) − 1)/u → 1 + γ₁ as u → 0⁺; (ii) if k is integrable on (0, u₀], then u ↦ (e^(Λ(u))/Y(u) − 1 − (1 + γ₁)u)/u² is integrable on (0, u₀]. Read through the setting below (a reading, not a conjunct): with the clock rate f = e^(−Λ), e^Λ/Y = 1/(f·Y) is the light time's rate C·dT/ds at large area radius s, less the part of the closest approach that converges; by (i) the light time grows as s + (1 + γ₁)·(G𝓜/C²)·ln s, its coefficient (1 + γ₁)·G𝓜/C³ whatever the rest of Y; by (ii), with ds = −(G𝓜/C²)·du/u², the remaining terms have a limit.

**What is under test.** This theorem tests Einstein's one fixed number held in every observer's law (his object (2)): the amount of energy of the source written as one number, fixed at infinite distance and the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)), comparison side. It enters through the setting's clock rate f = e^(−Λ), read with the clock step and the free paths. It does not test his test ∇_μT^μν = 0, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029), [the physics proof](../BianchiGeneral.md#gr_test_passes_every_metric)); it does not test a solution of his equations; and it does not test his calculation of 18 November 1915 (module text).

**Symbols.**
- u = G𝓜/(C²s), s the area radius of a sphere about the arrangement; u → 0 at infinite distance. G, C, 𝓜: the constants; 𝓜 is the complete amount of energy (A3.1) in the units of A, the observer at infinite distance.
- Y(u): the rulers as a function of u (the own step along the force is dℓ = ds/Y); the class writes Y(u) = 1 − γ₁u + u²k(u) (definition [`rulersY`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L84)), γ₁ its slope at infinite distance (`g` in the Lean), k its second coefficient.
- Λ(u) = ∫₀ᵘ dt/Y(t) (definition [`lam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L87)).
- y: a positive lower bound of Y on (0, u₀].
- o(u): a function whose ratio to u tends to 0 as u → 0⁺.

**The setting through which every statement of this file is read** (module text). These lines are not hypotheses of any Lean statement here: the statements are mathematics of real functions on an interval, in the variable u.

| | Statement | Label |
|---|---|---|
| S1 | A round still arrangement, its content inside a sphere; outside it every sphere of area radius s holds the totals 𝓜 | the class of the setting: SPECIFIC in the arrangement, flagged to the author (`doc9\derive\RULERS_ALL.md` section 12 item 3; `reviews\CHECK-RALL.md` section 9 item 4) |
| S2 | The metric of the clock rate and the rulers: −C²f²dT² + ds²/Y² + s²dΩ² | DEFINITION of the rulers Y |
| S3 | The clock step along the force: C²·d ln f/dℓ = g, g the acceleration that holds an observer on a platform | DERIVED from A3.1 and A3.2 ([`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330), [the physics proof](./Clock.md#clockstep_from_conservation)) |
| S4 | g·s² = G𝓜 on every sphere: the one fixed number held in the law of every observer on a platform, in the place of A3.3 | IMPORT, comparison side: Einstein's object (2), the premise under test |
| S5 | f → 1 at infinite distance | DEFINITION (A's units) |
| S6 | From S3 to S5: Y·(ln f)′ = G𝓜/(C²s²), so d ln f/du = −1/Y, f = e^(−Λ) and E = 1/f² = e^(2Λ) | mathematics (needs 1/Y integrable on (0, u]) |
| S7 | P-paths: the light time, the turn of a ray and the turn of a bound orbit are integrals of the paths of a round still arrangement: dψ/ds = b·f/(s²·Y·√Q), C·dT/ds = 1/(f·Y·√Q), Q = 1 − b²f²/s², b = C·J/E, and for a body (du/dψ)² = Y²·P(u) | DERIVED on [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) and [`light_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1111) (with the HINT R; [the physics proofs](./FieldEquations.md#free_path)), [`path_constant_of_symmetry`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L131) ([the physics proof](./PathConstant.md#path_constant_of_symmetry)) and [`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L180) ([the physics proof](./Motion.md#free_amount_constant_from_conservation)); a physics proof with no Lean of its own (the document's 7.1, pp-paths) |

Uses of conservation in the setting: A3.1 and A3.2 (S3, and the path's energy in S7); in the place of A3.3, Einstein's object (2) (S4). One time coordinate and three distance coordinates: the specific case the author allows.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | γ₁, u₀, y real; k a function of u | `g u0 y : ℝ`, `k : ℝ → ℝ` | the class: any |
| G2 | u₀ > 0 | `hu0` | the class (mathematics) |
| G3 | y > 0 | `hy` | the class (mathematics) |
| G4 | k is measurable | `hk` | the class (mathematics): of k nothing else is asked here; no continuity |
| G5 | y ≤ Y(u) at every u in (0, u₀] | `hY` | the class 𝒴 of the derivation, the rulers bounded below by a positive number, as the independent check's verdict on R1 asks (`reviews\CHECK-RALL.md` section 0: the lower bound is asked there for the limit of the remaining terms); the Lean asks it for both conjuncts |
| G6 | For (i): u·k(u) → 0 as u → 0⁺, that is Y(u) = 1 − γ₁u + o(u): the rulers tend to 1 at infinite distance with the slope −γ₁ there | the antecedent of (i) | HYPOTHESIS of (i) |
| G7 | For (ii): k is integrable on (0, u₀] (a bounded k is) | the antecedent of (ii) | HYPOTHESIS of (ii) |
| G8 | Y(u) = 1 − γ₁u + u²k(u); Λ(u) = ∫₀ᵘ dt/Y | definitions [`rulersY`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L84), [`lam`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L87) | DEFINITION |

The slope γ₁, u₀, y and the measurable second coefficient k are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis; Einstein's object (2) enters only the reading of the setting (S4), on the comparison side. GENERAL in the rulers; the setting is SPECIFIC in the arrangement (S1).

**Derivation.**

1. Y is measurable when k is ([`l1_measurable_rulersY`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L156)), and Y(0) = 1 ([`l1_rulersY_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L162)).
2. With G5 and G3: 1/Y is integrable on [0, u] for every 0 ≤ u ≤ u₀, being measurable and at most 1/y ([`l1_inv_intervalIntegrable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L167)); 0 ≤ Λ(u) ≤ u/y ([`l1_lam_bounds`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L182)); Λ(u) − u = ∫₀ᵘ (1/Y − 1) ([`l1_lam_sub`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L222)); and at every t > 0, &nbsp; \|1/Y(t) − 1\| = \|γ₁t − t²k(t)\|/Y(t) &nbsp; ([`l1_inv_sub_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L232)).
3. For x ≥ 0: &nbsp; 0 ≤ eˣ − 1 − x ≤ x²·eˣ &nbsp; ([`l1_exp_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L207), from 1 − x ≤ e^(−x)).

*Conjunct (i).* Assume G6.

4. Near u = 0, \|t·k(t)\| < 1; so for u below a δ > 0 and below u₀, every t in (0, u] has \|γ₁t − t²k(t)\| ≤ (\|γ₁\| + 1)·u, and step 2 gives &nbsp; \|Λ(u) − u\| ≤ (\|γ₁\| + 1)·u²/y.
5. Step 3 at x = Λ(u), with 0 ≤ Λ ≤ u/y and Λ ≤ u₀/y: &nbsp; \|e^Λ − 1 − u\| ≤ (e^(u₀/y)/y² + (\|γ₁\| + 1)/y)·u², &nbsp; so (e^Λ − 1 − u)/u → 0.
6. Y(u) = 1 − γ₁u + u·(u·k(u)) → 1, and 1 + γ₁ − u·k(u) → 1 + γ₁ (G6).
7. The exact identity, for u in (0, u₀] (Y > 0 there): &nbsp; (e^Λ/Y − 1)/u = [(e^Λ − 1 − u)/u + (1 + γ₁ − u·k(u))]/Y(u), &nbsp; since the bracket times u is e^Λ − 1 + γ₁u − u²k(u) = e^Λ − Y(u). By steps 5 and 6 the right side tends to (0 + 1 + γ₁)/1 = 1 + γ₁.

*Conjunct (ii).* Assume G7; let K_int = ∫\_{(0,u₀]} \|k\|.

8. For t in (0, u] ⊆ (0, u₀]: &nbsp; \|1/Y(t) − 1\| ≤ (\|γ₁\|·u + u²·\|k(t)\|)/y &nbsp; (step 2, G5); integrated over [0, u]: &nbsp; \|Λ(u) − u\| ≤ ((\|γ₁\| + K_int)/y)·u².
9. Step 3 with Λ ≤ u/y: &nbsp; \|e^Λ − 1 − u\|/u² ≤ e^(u₀/y)/y² + (\|γ₁\| + K_int)/y.
10. The exact form: with r(u) = e^Λ/Y − 1 − (1 + γ₁)u, &nbsp; r(u)/u² = [(e^Λ − 1 − u)/u² − k(u) + (1 + γ₁)γ₁ − (1 + γ₁)u·k(u)]/Y(u) &nbsp; (the numerator times u² is e^Λ − Y − (1 + γ₁)u·Y).
11. With steps 9 and 10, G5 and u ≤ u₀: &nbsp; \|r(u)/u²\| ≤ (A₀ + B₀·\|k(u)\|)/y, &nbsp; A₀ = e^(u₀/y)/y² + (\|γ₁\| + K_int)/y + \|1 + γ₁\|·\|γ₁\|, B₀ = 1 + \|1 + γ₁\|·u₀. The bound is integrable on (0, u₀] (G7); r/u² is measurable (Λ is continuous, as the primitive of an integrable function, and Y is measurable, step 1). So r/u² is integrable on (0, u₀]. ∎

**Result.** For every γ₁, u₀, y and k with G2 to G5: &nbsp; (u·k(u) → 0 as u → 0⁺) ⟹ ((e^(Λ(u))/Y(u) − 1)/u → 1 + γ₁ as u → 0⁺); &nbsp; and (k integrable on (0, u₀]) ⟹ (u ↦ (e^(Λ(u))/Y(u) − 1 − (1 + γ₁)u)/u² is integrable on (0, u₀]). ∎

**What it means.** Held in every observer's law, Einstein's one fixed number with the clock step fixes the clock rate by the rulers alone, f = e^(−Λ). Then the light time's coefficient is set by the rulers' slope at infinite distance and by nothing else of them: (1 + γ₁)·G𝓜/C³, for every rulers that tends to 1 at infinite distance with a slope there, whatever its second coefficient. By substitution (gate G6 of the docstring): the family Y = 1 − γ₁u gives 1 + γ₁; Y = f (the bridge's rulers, slope 1) and the rulers √(1 + u²) − u of the derivation's R4 give 2; flat rulers, Y = 1, give 1.

**The premise of general relativity this touches.** One number, fixed at infinite distance, as the amount of energy in every observer's law (Einstein's object (2); 1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)). Held with the clock step and the free paths, that premise makes light measure the rulers' slope at infinite distance and nothing else of them, for every rulers of the class. With the same premise the orbit's turn is fixed by the same slope within the bound of [`orbit_turn_remainder_bound`](#orbit_turn_remainder_bound); the instance [`mercury_cassini_every_bounded_rulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1208) ([the physics proof](../Instances/RealSystems.md#mercury_cassini_every_bounded_rulers)) reads Mercury's turn and Cassini's light through them. The burden is on the premise. Agreement with general relativity is never a result.

**The observation that could decide.** The light time of radio signals passing the Sun (Cassini), read as the light time's coefficient (the reading R-a of `doc9\derive\RULERS_ALL.md` section 4; the reading itself is an IMPORT of the comparison side's parametrization), together with Mercury's turn: the instance named above. For rulers beyond that instance's bounds the derivation names light or orbits nearer the Sun, where u is larger, read with the same paths, and an analysis of the ranging and Doppler data with the fixed number's paths (`doc9\derive\RULERS_ALL.md` section 7): not computed by anyone here.

**What it does not show.** As the Lean file states it:
- The light time itself: the step from these integrands to the light time is P-paths (S7), a physics proof with no Lean of its own; the reading above is not a conjunct.
- An arrangement that is not round or not still: the setting is SPECIFIC in the arrangement (S1); the statement is GENERAL in the rulers.
- His test, a solution of his equations, his calculation of 18 November 1915.
- The derivation adds (its R1, step 6; no Lean statement): without G6 the coefficient is not defined by this statement; without G7, (i) still gives the coefficient, but the remaining terms need not have a limit.

**How to calculate with it.** For any rulers given as a function of u:

```
INPUT  Y(u)        the rulers, u = G𝓜/(C^2 s), with Y >= y > 0 on (0, u0]
       gamma1      its slope at infinite distance: Y(u) = 1 - gamma1 u + u^2 k(u)

k(u)      := (Y(u) - 1 + gamma1 u) / u^2           # the second coefficient
Lambda(u) := integral of dt / Y(t) from 0 to u
f(u)      := exp(-Lambda(u))                       # the setting's clock rate (object (2), the clock step)
rate(u)   := (exp(Lambda(u)) / Y(u) - 1) / u       # tends to 1 + gamma1 when u k(u) -> 0            (i)
r(u)/u^2  := (exp(Lambda(u))/Y(u) - 1 - (1 + gamma1) u) / u^2   # integrable when k is integrable  (ii)

light time (P-paths):  C T(s) = s + (1 + gamma1) (G𝓜/C^2) ln s + tau(s),  tau with a limit under (ii)
coefficient of ln s in T:  (1 + gamma1) G𝓜 / C^3
```

---

## `light_time_coefficient_every_rulers_member`

Lean proof: [line 491](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L491)

**What it proves.** There are γ₁, u₀, y and k with u₀ > 0, y > 0, k measurable, y ≤ Y(u) on (0, u₀], u·k(u) → 0 as u → 0⁺ and k integrable on (0, u₀]: one member of the class meets every hypothesis of both conjuncts.

**Which theorem it extends, and how.** It states, for a member of the class of [`light_time_coefficient_every_rulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L268), that all of that theorem's hypotheses hold together, so that the statement is not empty. It states the hypotheses only; the headline's conclusions for the member follow by applying the headline. Nothing of the headline is weakened.

**What is under test.** None of Einstein's objects: the statement is about the class.

**Given.** No hypothesis: the statement is closed.

**Derivation.** The flat rulers: slope zero, the second coefficient the zero function, u₀ = 1, y = 1. Then Y ≡ 1 ≥ y on (0, u₀], u·k(u) is zero everywhere, and the zero function is measurable and integrable. ∎

**Result.** ∃ γ₁ u₀ y k: u₀ > 0, y > 0, k measurable, y ≤ Y on (0, u₀], u·k(u) → 0, k integrable on (0, u₀]. ∎

**What it means.** The hypotheses of the light-time theorem can all hold at once; the flat rulers are one member.

**The premise of general relativity this touches.** As in the section above; this theorem adds none.

**The observation that could decide.** None is named: the statement is about the class, not about an observation.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `light_turn_representation`

Lean proof: [line 664](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L664)

**What it proves.** For every u₀ > 0 and every rulers Y continuous on (0, u₀], with Y(u) > u there and 1/Y integrable on [0, u₀], and with f = e^(−Λ): w = u·f(u) maps (0, u₀) one to one onto (0, β), β = u₀·f(u₀); and for every U with U(w) in (0, u₀) and U(w)·f(U(w)) = w at every w in (0, β): &nbsp; ∫\_(0,u₀) f du/(Y·√(β² − u²f²)) = ∫\_(0,π/2) dθ/(Y(U) − U), U = U(β sin θ). Its step [`light_turn_representation_every_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L579) gives the same two substitutions for every clock rate. Read through the setting (S7): the left side is the half sweep of the ray from its closest approach at u₀ to infinite distance, so the ray's total turn is &nbsp; δ = 2∫₀^(π/2) [1/(Y(U) − U) − 1] dθ.

**What is under test.** Einstein's one fixed number held in every observer's law (object (2)), through f = e^(−Λ) (S4, S6), comparison side; as in the section [`light_time_coefficient_every_rulers`](#light_time_coefficient_every_rulers), not his test, not a solution of his equations, not his calculation of 18 November 1915. Its step for every clock rate tests none of his objects: it is an identity.

**Symbols.** u, Y, Λ, f as in the first section. β = u₀·f(u₀): the ray's G𝓜/(C²b), with b = C·J/E the ray's constant in A's units. w = u·f(u); U: an inverse of w on (0, β); θ: the angle with w = β sin θ. ∫\_(0,u₀) and ∫\_(0,π/2) are integrals over the open intervals (Lean's set integrals); ∫₀^(π/2) is the interval integral. For the step: any clock rate f with a derivative f′.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | u₀ > 0 | `hu0` | the class (mathematics) |
| G2 | Y is continuous on (0, u₀] | `hYc` | HYPOTHESIS, asked only for the derivative f′ = −f/Y at every point (module text: the derivation asks no continuity here; the class of the paths, `free_path`, asks three continuous derivatives in any case) |
| G3 | Y(u) > u at every u in (0, u₀] | `hYu` | the class: the ray exists, as the independent check's verdict on R1′ asks |
| G4 | 1/Y is integrable on [0, u₀] | `hint` | mathematics (Λ is defined) |
| G5 | f = e^(−Λ) | `let f := fun u => exp (-lam Y u)` | the setting's clock rate (S6): mathematics on S3 (DERIVED), S4 (IMPORT, comparison side) and S5 (DEFINITION) |
| G6 | For the integral: U(w) ∈ (0, u₀) and U(w)·f(U(w)) = w at every w in (0, β) | the hypothesis on `U` | DEFINITION of the inverse (by the first conjunct it exists and is unique) |

For the step `light_turn_representation_every_clock`, for every Y, every f and every f′:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G7 | u₀ > 0; f > 0 on (0, u₀] | `hu0`, `hf` | mathematics |
| G8 | f is continuous on (0, u₀] | `hfc` | mathematics |
| G9 | f has the derivative f′(u) at every u in (0, u₀) | `hfd` | mathematics |
| G10 | f + u·f′ > 0 on (0, u₀): w = u·f increases | `hW` | the class of the step |
| G11 | u·f(u) → 0 as u → 0⁺ | `hinf` | the class of the step (infinite distance is u = 0) |
| G12 | U as in G6, with this f | the hypothesis on `U` | DEFINITION |

The rulers, the clock rate of the step, u₀ and the inverse are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis; Einstein's object (2) enters only through G5. No integrability of the integrands is asked: both substitutions hold for the integrals as they stand.

**Derivation.**

*The step for every clock rate ([`light_turn_representation_every_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L579)).* Take f with G7 to G11.

1. w(u) = u·f(u) has the derivative f + u·f′ on (0, u₀) (G9) and is continuous on (0, u₀] (G8); by G10 it strictly increases on (0, u₀].
2. Every w(u), u in (0, u₀), lies in (0, β): it is positive (G7) and below w(u₀) = β (step 1). Every w in (0, β) is reached: by G11 some ε in (0, u₀) has w(ε) < w, and the intermediate value theorem on [ε, u₀] gives a u with w(u) = w. With step 1, w maps (0, u₀) one to one onto (0, β): the first conjunct.
3. For U as in G12: U(w(u)) = u at every u in (0, u₀), since w is one to one.
4. The substitution w = u·f(u) (Mathlib's `integral_image_eq_integral_abs_deriv_smul`, with \|dw/du\| = f + u·f′ by G10, and [`l2r_cancel`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L557): c·(a/(Y·c)/S) = a/(Y·S) for c ≠ 0): &nbsp; ∫\_(0,u₀) f du/(Y·√(β² − u²f²)) = ∫\_(0,β) [f(U)/(Y(U)·(f(U) + U·f′(U)))] dw/√(β² − w²).
5. The substitution w = β sin θ ([`l2r_integral_sin_subst`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L542); θ ↦ β sin θ maps (0, π/2) onto (0, β), [`l2r_image_mul_sin`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L517), one to one, [`l2r_injOn_mul_sin`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L532), [`l2r_mul_sin_mem`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L507)): √(β² − β²sin²θ) = β cos θ, the derivative of β sin θ, so &nbsp; ∫\_(0,β) F(w)/√(β² − w²) dw = ∫\_(0,π/2) F(β sin θ) dθ &nbsp; for every F. With step 4 this is the step's identity.

*The headline.*

6. Y > u > 0 on (0, u₀] (G3, G1). Λ is continuous on [0, u₀] (G4), and at every u in (0, u₀) it has the derivative 1/Y(u), 1/Y being continuous there (G2: the fundamental theorem of calculus). So f = e^(−Λ) is continuous on (0, u₀] and &nbsp; f′ = −f/Y &nbsp; on (0, u₀): G8 and G9 hold.
7. f + u·f′ = f·(Y − u)/Y > 0 by G3: G10 holds.
8. Λ ≥ 0 on (0, u₀] (1/Y > 0), so 0 < f ≤ 1 and 0 < u·f ≤ u → 0: G7 and G11 hold.
9. The step, with f′ = −f/Y: &nbsp; f(U)/(Y(U)·(f(U) − U·f(U)/Y(U))) = f(U)/(f(U)·(Y(U) − U)) = 1/(Y(U) − U). ∎

**Result.** With f := e^(−Λ): &nbsp; (for every w in (0, u₀f(u₀)) there is exactly one u in (0, u₀) with u·f(u) = w) and, for every U with G6, &nbsp; ∫\_(0,u₀) f(u)/(Y(u)·√((u₀f(u₀))² − (u·f(u))²)) du = ∫\_(0,π/2) 1/(Y(U(u₀f(u₀) sin θ)) − U(u₀f(u₀) sin θ)) dθ. The step: for every Y and every f, f′ with G7 to G11, the same first conjunct, and for every U with G12, &nbsp; the same left side = ∫\_(0,π/2) f(U)/(Y(U)·(f(U) + U·f′(U))) dθ, U = U(u₀f(u₀) sin θ). ∎

**What it means.** With the one fixed number, the sweep of every ray is an integral of the rulers alone, taken along the ray's own inverse, and its total turn is 2∫₀^(π/2)[1/(Y(U) − U) − 1]dθ. The enclosures of the sections that follow are stated on this right side. With the variable (f = Y = √(1 − 2u), f′ = −f/(1 − 2u)) the step gives the integrand √(1 − 2U)/(1 − 3U), the integral of [`light_turn_enclosure_variable`](#light_turn_enclosure_variable) (by substitution; not stated in the Lean). By substitution it gives the turns of the family Y = 1 − γ₁u, of Y = f, of Y = 1 and of the derivation's R4 rulers (gate G6 of the docstring).

**The premise of general relativity this touches.** One number, fixed at infinite distance, as the amount of energy in every observer's law (object (2)). Held with the clock step, that premise makes the turn of a ray depend on the rulers through Y(U) − U alone. The burden is on the premise; agreement with general relativity is never a result.

**The observation that could decide.** The turn of rays passing the Sun, read at their rays (Cassini, the reading R-b), through the enclosures of the next sections and the instance [`mercury_cassini_every_bounded_rulers`](../Instances/RealSystems.md#mercury_cassini_every_bounded_rulers).

**What it does not show.** As the Lean file states it:
- The ray's sweep and its total turn δ: the left side is the half sweep by P-paths (S7), a physics proof; δ is not a Lean statement.
- The statement asks Y continuous (G2), which the derivation's R1′ does not ask (module text); the class of the paths asks three continuous derivatives in any case.
- The variable's integral is reached by substitution in the step; it is not stated.
- An arrangement that is not round or not still (S1).

**How to calculate with it.**

```
INPUT  Y(u)     the rulers, Y(u) > u on (0, u0];  u0 = G𝓜/(C^2 s0), s0 the ray's closest approach

Lambda(u) := integral of dt / Y(t) from 0 to u;   f(u) := exp(-Lambda(u))
beta      := u0 f(u0)                             # = G𝓜/(C^2 b), b the ray's constant
U(w)      := the u in (0, u0) with u f(u) = w     # exists and is unique (first conjunct)
delta     := 2 * integral over theta in (0, pi/2) of [ 1/(Y(U(beta sin theta)) - U(beta sin theta)) - 1 ]
```

---

## `light_turn_representation_every_clock_member`

Lean proof: [line 751](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L751)

**What it proves.** There are u₀, Y, f and f′ with u₀ > 0, f > 0 on (0, u₀], f continuous on (0, u₀], f with the derivative f′ on (0, u₀), f + u·f′ > 0 on (0, u₀), u·f(u) → 0 as u → 0⁺, and Y ≡ 1.

**Which theorem it extends, and how.** It states, for a member of the class of the step [`light_turn_representation_every_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L579) of [`light_turn_representation`](#light_turn_representation), that all of the step's hypotheses on the clock rate hold together: the step is not empty. Its conclusion for the member follows by applying the step.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** u₀ = 1/2, Y ≡ 1, f(u) = e^(−u), f′(u) = −e^(−u). Then f > 0, f is continuous with the derivative f′, f + u·f′ = e^(−u)·(1 − u) > 0 for u < 1/2, and u·e^(−u) → 0 as u → 0⁺ (a continuous function that is zero at 0). ∎

**Result.** ∃ u₀ Y f f′ with the hypotheses G7 to G11 of the step and Y ≡ 1. ∎

**What it means.** The step's class of clock rates is not empty.

**The premise of general relativity this touches.** None: an identity's class.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `light_turn_representation_member`

Lean proof: [line 770](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L770)

**What it proves.** There are u₀ and Y with u₀ > 0, Y continuous on (0, u₀], Y(u) > u on (0, u₀] and 1/Y integrable on [0, u₀].

**Which theorem it extends, and how.** It states, for a member of the class of [`light_turn_representation`](#light_turn_representation), that G1 to G4 there hold together: the headline is not empty. Its conclusion for the member follows by applying the headline.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** u₀ = 1/2 and the flat rulers Y ≡ 1: continuous, above every u < 1, and 1/Y ≡ 1 is integrable. ∎

**Result.** ∃ u₀ Y: u₀ > 0, Y continuous on (0, u₀], u < Y(u) on (0, u₀], 1/Y integrable on [0, u₀]. ∎

**What it means.** The ray's representation has a member: the flat rulers.

**The premise of general relativity this touches.** As in the section [`light_turn_representation`](#light_turn_representation); this theorem adds none.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `light_turn_enclosure`

Lean proof: [line 1128](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1128)

**What it proves.** For every slope γ₁, every bound K and every u\* ≥ u₀ > 0 with 1 + γ₁ > K·u\* and 1 − (1 + γ₁)u\* − K·u\*² > 0, every measurable k with \|k\| ≤ K on (0, u\*], and every U with U(w) in (0, u₀] and U(w)·e^(−Λ(U(w))) = w at every w in (0, β), β = u₀·e^(−Λ(u₀)): &nbsp; 2β·min(1 + γ₁, q₋(u\*)) ≤ 2∫₀^(π/2) [1/(Y(U) − U) − 1] dθ ≤ 2β·q₊(u\*)·e^(Λ₊(u\*)), U = U(β sin θ). The middle term is the ray's total turn δ ([`light_turn_representation`](#light_turn_representation)). So the ray's local coefficient c = δ/(2β) lies in [min(1 + γ₁, q₋(u\*)), q₊(u\*)·e^(Λ₊(u\*))], and the part k adds grows as K·u\*. Such a U exists (the steps [`light_turn_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1051) and [`light_turn_enclosure_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1080)), so the statement is not empty. Every bound is an inequality that holds, not a truncated series; of k nothing but its measurability and its bound is used.

**What is under test.** Einstein's one fixed number held in every observer's law (object (2)), through f = e^(−Λ), comparison side; not his test, not a solution of his equations, not his calculation of 18 November 1915.

**Symbols.** As in the sections above; u\* = G𝓜/(C²s\*), s\* the smallest area radius the statement uses (`us` in the Lean); K the bound of the second coefficient on (0, u\*]; the ray's closest approach at u₀ ≤ u\*; the local coefficient c = δ/(2β) (on the comparison side's parametrization a turn 2(1 + γ_P)·G𝓜/(C²b) is c = 1 + γ_P).
- q₋(t) = ((1 + γ₁) − K·t)/(1 − (1 + γ₁)t + K·t²) (definition [`qMinus`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L90)).
- q₊(t) = ((1 + γ₁) + K·t)/(1 − (1 + γ₁)t − K·t²) (definition [`qPlus`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L93)).
- Λ₊(t) = ∫₀ᵗ dx/(1 − γ₁x − K·x²) (definition [`lamPlus`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L96)).
- G(u) = 1/(Y(u) − u) − 1, the integrand of the turn.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | γ₁, K, u\*, u₀ real; k and U functions | `g K us u0 : ℝ`, `k U : ℝ → ℝ` | the class: any |
| G2 | u₀ > 0 and u₀ ≤ u\* | `hu0`, `hus` | the class: every ray with its closest approach at u₀ ≤ u\* |
| G3 | k is measurable | `hk` | the class (mathematics) |
| G4 | \|k(u)\| ≤ K at every u in (0, u\*] | `hkK` | the class 𝒴(γ₁, K, u\*): the second coefficient bounded from infinite distance to u\* |
| G5 | K·u\* < 1 + γ₁ | `h1` | the class (the derivation's R3) |
| G6 | 1 − (1 + γ₁)u\* − K·u\*² > 0 | `h2` | the class (the derivation's R3) |
| G7 | U(w) ∈ (0, u₀] and U(w)·e^(−Λ(U(w))) = w at every w in (0, β), β = u₀·e^(−Λ(u₀)) | `hU` | DEFINITION: the inverse for the ray whose closest approach is at u₀; it exists ([`light_turn_enclosure_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1080)) |
| G8 | q₋, q₊, Λ₊; Y, Λ | definitions `qMinus`, `qPlus`, `lamPlus`, `rulersY`, `lam` | DEFINITION |

The slope, the bound, u\*, every ray with its closest approach at u₀ ≤ u\* and every measurable k of the bound are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis; Einstein's object (2) enters only the setting's reading f = e^(−Λ).

**Derivation.**

*The inverse exists.* [`light_turn_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1051): for every γ₁, K, 0 < u₀ ≤ u\* and measurable k with \|k\| ≤ K and Y(u) − u > 0 on (0, u\*], Y is bounded below there by a positive number ([`l2e_Y_lower`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L798)), so 1/Y is integrable ([`l2e_intervalIntegrable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L830)) and Λ continuous on [0, u\*]; W(u) = u·e^(−Λ(u)) is continuous on [0, u₀] with W(0) = 0, and the intermediate value theorem gives, for every w in (0, β), a U(w) in (0, u₀) with W(U(w)) = w. [`light_turn_enclosure_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1080): under G4 to G6, Y(u) − u ≥ 1 − (1 + γ₁)u\* − K·u\*² > 0 on (0, u\*] (step 2 below), so such a U exists.

*The enclosure.* Take G1 to G7.

1. K ≥ 0 (G4 at u\*), and 1 + γ₁ > K·u\* ≥ 0 (G5).
2. [`l2e_margin_enclosure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L981): at every u in (0, u\*], with −K ≤ k(u) (G4): &nbsp; 1 − (1 + γ₁)u\* − K·u\*² ≤ 1 − (1 + γ₁)u − K·u² ≤ Y(u) − u &nbsp; and &nbsp; 1 − γ₁u − K·u² ≤ Y(u). With G6: Y > u and Y is at least a positive number on (0, u\*].
3. P(x) = 1 − γ₁x − K·x² is positive on [0, u\*] (step 1 and G6). Λ ≥ 0 on [0, u\*] ([`l2e_lam_nonneg`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L845)); and Λ(u) ≤ Λ₊(u\*), since 1/Y ≤ 1/P (step 2) and the positive integrand's interval grows to [0, u\*] ([`l2e_intervalIntegrable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L830)).
4. The constants: D₀(u\*) = 1 − (1 + γ₁)u\* + K·u\*² > 0, q₋(u\*) > 0; m := min(1 + γ₁, q₋(u\*)) satisfies 0 ≤ m ≤ 1 + γ₁ and m·D₀(u\*) ≤ (1 + γ₁) − K·u\*; q₊(u\*) ≥ 0.
5. β > 0. W(u) = u·e^(−Λ(u)) does not decrease on (0, u\*] ([`l2e_W_mono`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L858): for u ≤ v, Λ(v) − Λ(u) = ∫ᵤᵛ 1/Y ≤ ∫ᵤᵛ 1/t = ln(v/u), because Y > t), so its inverse U does not decrease on (0, β) ([`l2e_U_mono`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L910)).
6. Take θ in (0, π/2), w = β sin θ in (0, β) ([`l2e_sin_mem`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L922)), u = U(w) in (0, u\*]. Then &nbsp; w ≤ u &nbsp; ([`l2e_w_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L904), Λ ≥ 0) and &nbsp; u = w·e^(Λ(u)) ≤ w·e^(Λ₊(u\*)) &nbsp; ([`l2e_inv_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L900), step 3).
7. The upper bound. G(u) = (1 − (Y − u))/(Y − u); 1 − (Y − u) = (1 + γ₁)u − u²k(u) ≤ ((1 + γ₁) + K·u\*)·u, and Y − u ≥ 1 − (1 + γ₁)u\* − K·u\*² (step 2). So &nbsp; G(u) ≤ q₊(u\*)·u ≤ q₊(u\*)·e^(Λ₊(u\*))·w.
8. The lower bound. [`l2e_qMinus_floor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1003): the concave quadratic N₀(t) − m·D₀(t), N₀(t) = (1 + γ₁) − K·t, D₀(t) = 1 − (1 + γ₁)t + K·t², is at least zero at both ends of [0, u\*] (step 4), so on all of it. With Y − u ≤ D₀(u) and u·N₀(u) ≤ 1 − (Y − u) (from k ≤ K and k ≥ −K): m·u·(Y − u) ≤ m·u·D₀(u) ≤ u·N₀(u) ≤ 1 − (Y − u), that is &nbsp; m·u ≤ G(u); and m·w ≤ m·u (step 6).
9. The integrand θ ↦ G(U(β sin θ)) is measurable almost everywhere (U monotone: [`l2e_aemeasurable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L932)) and lies between 0 and q₊(u\*)·e^(Λ₊(u\*))·β (steps 7, 8), so it is integrable on [0, π/2] ([`l2e_intervalIntegrable_of_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L948)).
10. ∫₀^(π/2) c·β sin θ dθ = c·β ([`l2e_sin_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L959)); integrating the bounds of steps 7 and 8 ([`l2e_le_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L964), [`l2e_integral_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L972)) and doubling: &nbsp; 2β·m ≤ 2∫₀^(π/2) G(U(β sin θ)) dθ ≤ 2β·q₊(u\*)·e^(Λ₊(u\*)). ∎

**Result.** For every γ₁, K, u\*, u₀, k and U with G2 to G7: &nbsp; 2·(u₀e^(−Λ(u₀)))·min(1 + γ₁, q₋(u\*)) ≤ 2∫₀^(π/2) [1/(Y(U(u₀e^(−Λ(u₀)) sin θ)) − U(u₀e^(−Λ(u₀)) sin θ)) − 1] dθ ≤ 2·(u₀e^(−Λ(u₀)))·q₊(u\*)·e^(Λ₊(u\*)). And under G2 to G6 an inverse U with G7 exists. ∎

**What it means.** With the one fixed number, every ray whose closest approach lies at u₀ ≤ u\* turns by an amount whose local coefficient is fenced in exactly, for every rulers whose second coefficient is at most K between infinite distance and u\*. At K = 0 the fence is the family's own width beyond the first power of u; the part k adds grows as K·u\*. As u\* → 0 both ends tend to 1 + γ₁, the coefficient of [`light_time_coefficient_every_rulers`](#light_time_coefficient_every_rulers).

**The premise of general relativity this touches.** One number, fixed at infinite distance, as the amount of energy in every observer's law (object (2)). With it, the light a ray carries past a body reads the rulers' slope at infinite distance to within K·u\* at its closest approach, whatever else the rulers do within the bound. The burden is on the premise. Agreement with general relativity is never a result.

**The observation that could decide.** The turn of rays passing the Sun, read at their rays (Cassini, the reading R-b of `doc9\derive\RULERS_ALL.md` section 4, a HYPOTHESIS, IMPORT of the source's analysis), with Mercury's turn: the instance [`mercury_cassini_every_bounded_rulers`](../Instances/RealSystems.md#mercury_cassini_every_bounded_rulers). The docstring's gate names this use (Cassini read at its rays, R-b; the thresholds of the instance).

**What it does not show.** As the Lean file states it:
- Rulers whose second coefficient exceeds K anywhere in (0, u\*], or that are not of the form 1 − γ₁u + u²k(u) with k bounded; slopes with 1 + γ₁ ≤ K·u\* (for γ₁ ≤ −1: [`light_turn_bound_slope_le_minus_one`](#light_turn_bound_slope_le_minus_one)).
- The ray's turn itself is the reading of [`light_turn_representation`](#light_turn_representation) (P-paths); an arrangement that is not round or not still (S1).
- The enclosure is not claimed sharp.

**How to calculate with it.**

```
INPUT  gamma1, K, us    the slope, the bound of |k| on (0, us], with K us < 1 + gamma1
                        and 1 - (1 + gamma1) us - K us^2 > 0
       u0 <= us         the ray's closest approach;  beta := u0 exp(-Lambda(u0))

q_minus(t)   := ((1 + gamma1) - K t) / (1 - (1 + gamma1) t + K t^2)
q_plus(t)    := ((1 + gamma1) + K t) / (1 - (1 + gamma1) t - K t^2)
Lambda_plus  := integral of dx / (1 - gamma1 x - K x^2) from 0 to us
c := delta / (2 beta)  lies in  [ min(1 + gamma1, q_minus(us)),  q_plus(us) exp(Lambda_plus) ]
```

---

## `light_turn_enclosure_member`

Lean proof: [line 1435](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1435)

**What it proves.** There are γ₁, K, u\*, u₀, k and U with 0 < u₀ ≤ u\*, k measurable, \|k\| ≤ K on (0, u\*], K·u\* < 1 + γ₁, 1 − (1 + γ₁)u\* − K·u\*² > 0, and U an inverse as in G7 of [`light_turn_enclosure`](#light_turn_enclosure).

**Which theorem it extends, and how.** It states, for a member of the class of [`light_turn_enclosure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1128), that all of that theorem's hypotheses hold together: the enclosure is not empty. Its conclusion for the member follows by applying the headline.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** Slope zero, K = 0, the second coefficient the zero function, u₀ = u\* = 1/10; U from [`light_turn_enclosure_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1080), whose conditions hold there (0 < 1 and 1 − 1/10 > 0). ∎

**Result.** ∃ γ₁ K u\* u₀ k U with G2 to G7 of the headline. ∎

**What it means.** The enclosure has a member: the flat rulers, with an inverse that exists.

**The premise of general relativity this touches.** As in the section [`light_turn_enclosure`](#light_turn_enclosure); this theorem adds none.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `light_turn_enclosure_variable`

Lean proof: [line 1711](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1711)

**What it proves.** For every u₀ > 0 and every u\* ≥ u₀ with u\* < 1/3, with β = u₀·√(1 − 2u₀), and every U with U(w) in (0, u₀] and U(w)·√(1 − 2U(w)) = w at every w in (0, β): &nbsp; 2β·2 ≤ 2∫₀^(π/2) [√(1 − 2U)/(1 − 3U) − 1] dθ ≤ 2β·(2 + Δ_var(u\*)), &nbsp; U = U(β sin θ), Δ_var(u) = (√(1 − 2u)/(1 − 3u) − 1)/(u·√(1 − 2u)) − 2. Read through the setting: the integral is the variable's turn (f = Y = √(1 − 2u)), by the steps of R1′ ([`light_turn_representation_every_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L579) with f′ = −f/(1 − 2u), by substitution; not stated here). So the variable's local coefficient lies in [2, 2 + Δ_var(u\*)].

**What is under test.** None of Einstein's objects. It bounds the comparison side's own part beyond the first power of u (the reading R-b, P10 of the derivation): under R-b that part lies between 0 and the variable's c_var − 2.

**Symbols.** β = u₀·√(1 − 2u₀); U: an inverse of u ↦ u·√(1 − 2u) on (0, β); G_var(u) = √(1 − 2u)/(1 − 3u) − 1; Δ_var (definition [`deltaVar`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L99)); c_var = δ_var/(2β). The variable, as the docstring reads it: A3.3 with the clock step gives Y = f, f² = 1 − 2u (`doc9\derive\RULERS_ALL.md` 2.1); that reading is not a hypothesis of the Lean statement.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | u\*, u₀ real; U a function | `us u0 : ℝ`, `U : ℝ → ℝ` | the class: any |
| G2 | u₀ > 0 and u₀ ≤ u\* | `hu0`, `hus` | the class: every ray with its closest approach at u₀ ≤ u\* |
| G3 | u\* < 1/3 | `hus3` | the class: the number the variable's form produces (1 − 3u > 0) |
| G4 | U(w) ∈ (0, u₀] and U(w)·√(1 − 2U(w)) = w at every w in (0, β) | `hU` | DEFINITION of the inverse for the variable's ray |

Every u\* < 1/3 and every ray with its closest approach at u₀ ≤ u\* are covered. No number but those the variable's form produces; no hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. β > 0. With R := G_var(u\*)/u\* and σ\* := √(1 − 2u\*): R ≥ 0, since G_var(u\*) ≥ 2u\* ([`l2v_G_ge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1680)); and 2 + Δ_var(u\*) = R/σ\* ≥ 0.
2. u ↦ u·√(1 − 2u) does not decrease on [0, 1/3] ([`l2v_phi_mono`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1624)), so U does not decrease on (0, β).
3. Take θ in (0, π/2), w = β sin θ in (0, β), u = U(w) in (0, u₀], so u < 1/3. Lower: G_var(u) ≥ 2u ([`l2v_G_ge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1680)) and w = u·√(1 − 2u) ≤ u, so &nbsp; G_var(u) ≥ 2w.
4. Upper: with t = √(1 − 2u), G_var(u)/u = 2(1 + 3t)/((3t² − 1)(1 + t)) ([`l2v_ratio`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1641)), which does not decrease on (0, 1/3) ([`l2v_ratio_mono`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1655)); so G_var(u) ≤ R·u. And u·σ\* ≤ u·√(1 − 2u) = w (u ≤ u\*). So &nbsp; G_var(u) ≤ R·u ≤ (R/σ\*)·w = (2 + Δ_var(u\*))·w.
5. The integrand is measurable (U monotone, step 2) and lies between 0 and (2 + Δ_var(u\*))·β, so it is integrable on (0, π/2); ∫ r·β sin θ dθ over (0, π/2) is r·β. Integrating steps 3 and 4 and doubling: &nbsp; 2β·2 ≤ 2∫₀^(π/2) G_var(U(β sin θ)) dθ ≤ 2β·(2 + Δ_var(u\*)). ∎

**Result.** For every u\*, u₀ and U with G2 to G4: &nbsp; 2·(u₀√(1 − 2u₀))·2 ≤ 2∫₀^(π/2) [√(1 − 2U(u₀√(1 − 2u₀) sin θ))/(1 − 3U(u₀√(1 − 2u₀) sin θ)) − 1] dθ ≤ 2·(u₀√(1 − 2u₀))·(2 + Δ_var(u\*)). ∎

**What it means.** The variable's local coefficient for every ray with its closest approach at u₀ ≤ u\* lies between 2 and 2 + Δ_var(u\*): its own part beyond the first power of u is at most Δ_var(u\*). Under the reading R-b this bounds the comparison side's own part, which the reading takes between 0 and the variable's.

**The premise of general relativity this touches.** None directly: it bounds the comparison side's own part used by the reading R-b. Agreement of the variable's numbers with any observation is not a result.

**The observation that could decide.** None is named for this statement by itself; it enters the reading R-b of Cassini in the instance [`mercury_cassini_every_bounded_rulers`](../Instances/RealSystems.md#mercury_cassini_every_bounded_rulers).

**What it does not show.** As the Lean file states it: that the integral is the variable's turn is reached by substitution in the step of [`light_turn_representation`](#light_turn_representation), and is not stated here; the setting is SPECIFIC in the arrangement (S1).

**How to calculate with it.**

```
INPUT  u0 <= us < 1/3     the ray's closest approach and the bound of the rays used

beta      := u0 sqrt(1 - 2 u0)
Delta_var := (sqrt(1 - 2 us)/(1 - 3 us) - 1) / (us sqrt(1 - 2 us)) - 2
c_var := delta_var / (2 beta)   lies in   [ 2,  2 + Delta_var ]
```

---

## `light_turn_enclosure_variable_member`

Lean proof: [line 1843](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1843)

**What it proves.** There are u\*, u₀ and U with 0 < u₀ ≤ u\* < 1/3 and U an inverse as in G4 of [`light_turn_enclosure_variable`](#light_turn_enclosure_variable).

**Which theorem it extends, and how.** It states, for a member of the class of [`light_turn_enclosure_variable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1711), that all of its hypotheses hold together: the statement is not empty. Its conclusion for the member follows by applying it.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** u\* = u₀ = 1/10. The function u ↦ u·√(1 − 2u) is continuous on [0, 1/10] and zero at 0, so for every w in (0, β) the intermediate value theorem gives a u in (0, 1/10) with u·√(1 − 2u) = w; U chooses one for each w. ∎

**Result.** ∃ u\* u₀ U with G2 to G4 of the headline. ∎

**What it means.** The variable's enclosure has a member.

**The premise of general relativity this touches.** None.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `light_turn_bound_slope_le_minus_one`

Lean proof: [line 1325](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1325)

**What it proves.** For every slope γ₁ ≤ −1, every K and every u\* ≥ u₀ > 0 with K·u\*² < 1, every measurable k with \|k\| ≤ K on (0, u\*] and every U as in [`light_turn_enclosure`](#light_turn_enclosure): &nbsp; 2∫₀^(π/2) [1/(Y(U) − U) − 1] dθ ≤ 2β·(K·u\*/(1 − K·u\*²))·e^(u\*/(1 − K·u\*²)), β = u₀·e^(−Λ(u₀)). So for these slopes the ray's local coefficient is at most (K·u\*/(1 − K·u\*²))·e^(u\*/(1 − K·u\*²)). Such a U exists ([`light_turn_bound_slope_le_minus_one_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1093)). This covers the slopes where neither [`orbit_turn_remainder_bound`](#orbit_turn_remainder_bound) (γ₁ > −1) nor [`light_turn_enclosure`](#light_turn_enclosure) (1 + γ₁ > K·u\*) applies (the independent check's correction C-3).

**What is under test.** As in [`light_turn_enclosure`](#light_turn_enclosure): Einstein's one fixed number held in every observer's law (object (2)), through f = e^(−Λ), comparison side.

**Symbols.** As in [`light_turn_enclosure`](#light_turn_enclosure); M := (K·u\*/(1 − K·u\*²))·e^(u\*/(1 − K·u\*²)).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | γ₁, K, u\*, u₀ real; k and U functions | `g K us u0 : ℝ`, `k U : ℝ → ℝ` | the class: any |
| G2 | u₀ > 0 and u₀ ≤ u\* | `hu0`, `hus` | the class |
| G3 | k is measurable; \|k(u)\| ≤ K at every u in (0, u\*] | `hk`, `hkK` | the class 𝒴(γ₁, K, u\*) |
| G4 | γ₁ ≤ −1 | `hg` | the class: the slopes of this statement |
| G5 | K·u\*² < 1 | `hK` | the class |
| G6 | U(w) ∈ (0, u₀] and U(w)·e^(−Λ(U(w))) = w at every w in (0, β) | `hU` | DEFINITION of the inverse (it exists: [`light_turn_bound_slope_le_minus_one_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1093)) |

Every slope γ₁ ≤ −1, every K, u\*, every ray with its closest approach at u₀ ≤ u\* and every measurable k of the bound are covered. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

*The inverse exists* ([`light_turn_bound_slope_le_minus_one_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1093)): Y(u) − u ≥ 1 − K·u\*² > 0 on (0, u\*] (step 2), so [`light_turn_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1051) applies.

1. K ≥ 0 (G3 at u\*); 0 < 1 − K·u\*² ≤ 1 (G5).
2. [`l2e_margin_slope`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1025): at every u in (0, u\*], since −(1 + γ₁)u ≥ 0 (G4) and −K ≤ k(u) ≤ K: &nbsp; 1 − K·u\*² ≤ Y(u) − u, &nbsp; 1 − K·u\*² ≤ Y(u), &nbsp; 1 − (Y(u) − u) ≤ K·u².
3. Λ ≥ 0, and Λ(u) ≤ u/(1 − K·u\*²) ≤ u\*/(1 − K·u\*²) (1/Y ≤ 1/(1 − K·u\*²) on [0, u], Y(0) = 1 included).
4. β > 0; U does not decrease on (0, β) ([`l2e_W_mono`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L858), [`l2e_U_mono`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L910)); M ≥ 0.
5. At w = β sin θ, u = U(w): u = w·e^(Λ(u)) ≤ w·e^(u\*/(1 − K·u\*²)) (step 3); &nbsp; G(u) = (1 − (Y − u))/(Y − u) ≤ K·u²/(Y − u) ≤ K·u\*·u/(1 − K·u\*²) ≤ M·w; &nbsp; and G(u) ≥ −1, since 1/(Y − u) > 0.
6. So \|G\| ≤ 1 + M·β: the integrand is integrable (measurable as in [`light_turn_enclosure`](#light_turn_enclosure), step 9). Integrating step 5 and doubling: &nbsp; 2∫₀^(π/2) G dθ ≤ 2β·M. ∎

**Result.** For every γ₁, K, u\*, u₀, k and U with G2 to G6: &nbsp; 2∫₀^(π/2) [1/(Y(U(u₀e^(−Λ(u₀)) sin θ)) − U(u₀e^(−Λ(u₀)) sin θ)) − 1] dθ ≤ 2·(u₀e^(−Λ(u₀)))·(K·u\*/(1 − K·u\*²))·e^(u\*/(1 − K·u\*²)). ∎

**What it means.** For slopes at or below −1 a ray's local coefficient is at most M, which tends to 0 as K·u\* does: such rulers turn light by almost nothing, whatever their second coefficient within the bound. With the enclosure of [`light_turn_enclosure`](#light_turn_enclosure) for the other slopes, every slope γ₁ is covered.

**The premise of general relativity this touches.** As in [`light_turn_enclosure`](#light_turn_enclosure): one number, fixed at infinite distance, as the amount of energy in every observer's law. The burden is on the premise; agreement with general relativity is never a result.

**The observation that could decide.** As in [`light_turn_enclosure`](#light_turn_enclosure): the turn of rays passing the Sun, read at their rays; the instance [`mercury_cassini_every_bounded_rulers`](../Instances/RealSystems.md#mercury_cassini_every_bounded_rulers) uses this bound for the slopes γ₁ ≤ −1.

**What it does not show.** A lower bound for these slopes (only the upper bound is stated); an arrangement that is not round or not still (S1).

**How to calculate with it.**

```
INPUT  gamma1 <= -1, K, us with K us^2 < 1;  u0 <= us

M := (K us / (1 - K us^2)) * exp(us / (1 - K us^2))
c := delta / (2 beta)  is at most  M
```

---

## `light_turn_bound_slope_le_minus_one_member`

Lean proof: [line 1447](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1447)

**What it proves.** There are γ₁, K, u\*, u₀, k and U with 0 < u₀ ≤ u\*, k measurable, \|k\| ≤ K on (0, u\*], γ₁ ≤ −1, K·u\*² < 1, and U an inverse as in G6 of [`light_turn_bound_slope_le_minus_one`](#light_turn_bound_slope_le_minus_one).

**Which theorem it extends, and how.** It states, for a member of the class of [`light_turn_bound_slope_le_minus_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1325), that all of its hypotheses hold together: the bound is not empty. Its conclusion for the member follows by applying it.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** γ₁ = −1, K = 0, the second coefficient the zero function, u₀ = u\* = 1/10; U from [`light_turn_bound_slope_le_minus_one_inverse_exists`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1093). ∎

**Result.** ∃ γ₁ K u\* u₀ k U with G2 to G6 of the headline. ∎

**What it means.** The bound for slopes at or below −1 has a member: the rulers 1 + u.

**The premise of general relativity this touches.** As in the section [`light_turn_bound_slope_le_minus_one`](#light_turn_bound_slope_le_minus_one); this theorem adds none.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `orbit_turn_divided_difference`

Lean proof: [line 1525](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1525)

**What it proves.** For every function E and all reals A, B, a < p with a + p ≠ 0: if A·E(a) − B − a² = 0 and A·E(p) − B − p² = 0, then &nbsp; A·E[a, p] = a + p &nbsp; and, at every u, &nbsp; A·E(u) − B − u² = (p − u)(u − a)·Π(u), &nbsp; Π(u) = 1 − (a + p)·E[a, p, u]/E[a, p]. Read through the setting (S7; not stated in the Lean): a and p are the turning points of a bound path, P(u) = A·E(u) − B − u² with (du/dψ)² = Y²·P, E = 1/f², A = ε²/λ², B = 1/λ²; with du/√((p − u)(u − a)) = dχ the turn per revolution is &nbsp; Θ = 2∫₀^π [1/(Y(u)·√Π(u)) − 1] dχ, &nbsp; u = (a + p)/2 − ((p − a)/2)·cos χ.

**What is under test.** None of Einstein's objects: it is an identity for every clock rate.

**Symbols.** E: any function of u (in the setting E = 1/f²); E[x, y] = (E(y) − E(x))/(y − x), the first divided difference (definition [`dd1`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L103)); E[a, p, u] = (E[u, p] − E[a, u])/(p − a), the second (definition [`dd2`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L106)); Π (definition [`orbitPi`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L109)); u(χ) (definition [`orbitU`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L112)); Θ (definition [`orbitTurn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L115)); ε, λ: the path's energy E_path = C²ε and λ = J·C/(G𝓜), J the path's constant of the turn.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | E a function; A, B, a, p, u real | `E : ℝ → ℝ`, `A B a p u : ℝ` | the class: any |
| G2 | a < p | `hap` | the class: the turning points in order |
| G3 | a + p ≠ 0 | `hsum` | mathematics: E[a, p] ≠ 0 follows from it (for turning points at positive u it holds) |
| G4 | A·E(a) − B − a² = 0 | `ha` | HYPOTHESIS: a is a zero of P, a turning point |
| G5 | A·E(p) − B − p² = 0 | `hp` | HYPOTHESIS: p is a zero of P, a turning point |

Every E, all zeros a < p of P and every u are covered; no number but those Newton's form produces. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. p − a ≠ 0 (G2). By G4 and G5: A·E[a, p] = (A·E(p) − A·E(a))/(p − a) = ((B + p²) − (B + a²))/(p − a) = a + p.
2. E[a, p] ≠ 0, since A·E[a, p] = a + p ≠ 0 (G3). So Π(u) = 1 − A·E[a, p, u] (A = (a + p)/E[a, p]).
3. At u = a and at u = p both sides are zero (G4, G5).
4. Otherwise, writing out the divided differences: &nbsp; (p − u)(u − a)·(1 − A·E[a, p, u]) = [(p − u)(u − a)(p − a) − A·((E(p) − E(u))(u − a) − (E(u) − E(a))(p − u))]/(p − a), &nbsp; and G4 times (p − u) plus G5 times (u − a) turns the numerator into (A·E(u) − B − u²)·(p − a). ∎

The deriver's scratch theorems `orbit_constant_from_turning_points` and `orbit_newton_form` (`doc9\derive\scripts\rall\RulersAll_scratch.lean`, for u ≠ a, p) are widened here to every u.

**Result.** For every E, A, B, a, p, u with G2 to G5: &nbsp; A·E[a, p] = a + p &nbsp; and &nbsp; A·E(u) − B − u² = (p − u)(u − a)·Π(u). ∎

**What it means.** Once the turning points are known, the orbit's equation is fixed in Newton's form by the clock rate's E through its divided differences, and the path's constants drop out: A is (a + p)/E[a, p]. The turn per revolution is then an integral over χ of the rulers and of Π.

**The premise of general relativity this touches.** None directly: an identity for every clock rate, with or without the one fixed number. With the one fixed number it is the form in which [`orbit_turn_rulers_on_orbit`](#orbit_turn_rulers_on_orbit) and [`orbit_turn_remainder_bound`](#orbit_turn_remainder_bound) read the orbit.

**The observation that could decide.** None is named for this identity by itself; Mercury's turn enters through [`orbit_turn_remainder_bound`](#orbit_turn_remainder_bound).

**What it does not show.** As the Lean file states it: the steps from P-paths to the orbit's equation and from Newton's form to Θ (du/√((p − u)(u − a)) = dχ) are physics proof (S7); Θ is a definition here, not derived in the Lean.

**How to calculate with it.**

```
INPUT  E(u)        the clock rate's E = 1/f^2 as a function of u
       a < p       the turning points (u at aphelion and perihelion)

E1[x,y]    := (E(y) - E(x)) / (y - x)
E2[a,p,u]  := (E1[u,p] - E1[a,u]) / (p - a)
Pi(u)      := 1 - (a + p) * E2[a,p,u] / E1[a,p]
u(chi)     := (a + p)/2 - ((p - a)/2) cos chi
Theta      := 2 * integral over chi in (0, pi) of [ 1/(Y(u(chi)) sqrt(Pi(u(chi)))) - 1 ]
```

---

## `orbit_turn_divided_difference_member`

Lean proof: [line 1867](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1867)

**What it proves.** There are E, A, B, a, p with a < p, a + p ≠ 0, A·E(a) − B − a² = 0 and A·E(p) − B − p² = 0.

**Which theorem it extends, and how.** It states, for a member of the class of [`orbit_turn_divided_difference`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1525), that all of its hypotheses hold together: the identity is not empty. Its conclusion for the member follows by applying it.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** E(u) = u², A = 1, B = 0, a = 1, p = 2: 1 < 2, 1 + 2 ≠ 0, and A·E(u) − B − u² is zero at every u. ∎

**Result.** ∃ E A B a p with G2 to G5 of the headline. ∎

**What it means.** The identity's hypotheses can hold together.

**The premise of general relativity this touches.** None.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `orbit_turn_rulers_on_orbit`

Lean proof: [line 1571](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1571)

**What it proves.** For every Y, Y′, E, every c ≠ 0 and every a ≤ p with 1/Y integrable on [0, a] and on [a, p]: (a) the turn is unchanged when E is multiplied by c: Θ(Y, c·E) = Θ(Y, E); (b) with E = e^(2Λ) (the one fixed number: f = e^(−Λ), E = 1/f²) the turn is the one with Ẽ(u) = e^(2∫ₐᵘ dt/Y), normalized at a; (c) if Y = Y′ on [a, p], their turns with Ẽ agree. So the turn per revolution depends on the rulers only across the orbit, [a, p], not between the orbit and infinite distance.

**What is under test.** Einstein's one fixed number held in every observer's law (object (2)), through E = e^(2Λ) in (b), comparison side; (a) and (c) are identities.

**Symbols.** Θ(Y, E) = 2∫₀^π [1/(Y(u(χ))·√Π(u(χ))) − 1] dχ (definition [`orbitTurn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L115), with a, p); Ẽ(u) = exp(2∫ₐᵘ dt/Y) (definition [`orbitE`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L121)), 1/f² normalized at a; the rest as in [`orbit_turn_divided_difference`](#orbit_turn_divided_difference).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | Y, Y′, E functions; c, a, p real | `Y Y' E : ℝ → ℝ`, `c a p : ℝ` | the class: any |
| G2 | c ≠ 0 | `hc` | mathematics (the derivation asks a positive constant; the Lean asks only c ≠ 0) |
| G3 | a ≤ p | `hap` | the class |
| G4 | 1/Y integrable on [0, a] | `hint0` | mathematics (Λ(a) is defined); used in (b) |
| G5 | 1/Y integrable on [a, p] | `hint` | mathematics; used in (b) |
| G6 | For (c): Y(u) = Y′(u) at every u in [a, p] | the antecedent of (c) | HYPOTHESIS of (c) |

Every rulers, every E, every interval are covered. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis; Einstein's object (2) enters only in (b), through E = e^(2Λ).

**Derivation.**

1. (a) The divided differences are linear in E: (c·E)[x, y] = c·E[x, y] ([`l3a_dd1_smul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1466)), (c·E)[a, p, u] = c·E[a, p, u] ([`l3a_dd2_smul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1470)); so for c ≠ 0, c cancels in Π ([`l3a_orbitPi_smul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1475)), the integrands agree at every χ, and so do the turns.
2. (b) For u in [a, p], the integrals over [0, a] and [a, u] add (G4, G5): &nbsp; e^(2Λ(u)) = e^(2Λ(a))·Ẽ(u). Π uses E only at a, p and u ([`l3a_orbitPi_congr`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1484), [`l3a_orbitPi_congr_on`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1490)), and u(χ) lies in [a, p] for every χ ([`l3a_orbitU_mem`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1495)). So at every χ, Π with e^(2Λ) is Π with e^(2Λ(a))·Ẽ, which is Π with Ẽ by step 1 (e^(2Λ(a)) > 0).
3. (c) With G6, Ẽ for Y and Ẽ for Y′ agree on [a, p] (the integrals of 1/Y and 1/Y′ over [a, u] agree), and Y(u(χ)) = Y′(u(χ)); so the integrands agree at every χ. ∎

**Result.** For every Y, Y′, E, c, a, p with G2 to G5: &nbsp; Θ(Y, c·E) = Θ(Y, E); &nbsp; Θ(Y, e^(2Λ)) = Θ(Y, Ẽ_Y); &nbsp; and (Y = Y′ on [a, p]) ⟹ Θ(Y, Ẽ_Y) = Θ(Y′, Ẽ_Y′); each with the turning points a, p. ∎

**What it means.** With the one fixed number, the turn of an orbit given by its turning points is fixed by the rulers across the orbit alone: what the rulers do between the orbit and infinite distance does not enter it. So an observation of the orbit's turn bounds the rulers only across the orbit, and that is all the instance asks of them there.

**The premise of general relativity this touches.** One number, fixed at infinite distance, as the amount of energy in every observer's law (object (2), in (b)). Held with the clock step, that premise makes the orbit's turn depend on the rulers across the orbit alone. The burden is on the premise; agreement with general relativity is never a result.

**The observation that could decide.** Mercury's turn per century, through [`orbit_turn_remainder_bound`](#orbit_turn_remainder_bound) and the instance [`mercury_cassini_every_bounded_rulers`](../Instances/RealSystems.md#mercury_cassini_every_bounded_rulers) (the reading R-a asks the bound on k across Mercury's orbit only).

**What it does not show.** As the Lean file states it: the turn Θ is a definition, its reading as the orbit's turn is P-paths (S7); (b) is stated for E = e^(2Λ) only; the setting is SPECIFIC in the arrangement (S1). It depends on the orbit being given by its turning points (the independent check's remark on R2 (ii)).

**How to calculate with it.**

```
INPUT  Y on [a, p]     the rulers across the orbit only;  a < p the turning points

E_tilde(u) := exp(2 * integral of dt / Y(t) from a to u)      # 1/f^2 normalized at a
Theta      := orbitTurn(Y, E_tilde)                            # as in orbit_turn_divided_difference
             (the same with E = exp(2 Lambda), Lambda from infinite distance: (b))
```

---

## `orbit_turn_rulers_on_orbit_member`

Lean proof: [line 1875](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1875)

**What it proves.** There are Y, c, a, p with c ≠ 0, a ≤ p, 1/Y integrable on [0, a] and on [a, p].

**Which theorem it extends, and how.** It states, for a member of the class of [`orbit_turn_rulers_on_orbit`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1571), that its hypotheses hold together (they ask nothing of Y′ and E): the statement is not empty. Its conclusion for the member follows by applying it.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** Y ≡ 1, c = 1, a = 1/100, p = 1/50: 1 ≠ 0, a ≤ p, and 1/Y ≡ 1 is integrable on every interval. ∎

**Result.** ∃ Y c a p with G2 to G5 of the headline. ∎

**What it means.** The statement has a member: the flat rulers.

**The premise of general relativity this touches.** None.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.

---

## `orbit_turn_remainder_bound`

Lean proof: [line 2673](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2673)

**What it proves.** For every slope γ₁ > −1, every K ≥ 0, every 0 < a < p (the turning points) and every measurable k with \|k\| ≤ K on [a, p], under the four positivity conditions y_m > 0, y₀m > 0, E₁ > D̄ and Π_lo > 0: &nbsp; \|Θ(Y) − Θ(Y₀)\| ≤ R_M(K, γ₁, a, p), &nbsp; with Θ the turn per revolution with Ẽ normalized at a (which by [`orbit_turn_rulers_on_orbit`](#orbit_turn_rulers_on_orbit) is the turn with E = 1/f² = e^(2Λ), the one fixed number), Y = 1 − γ₁u + u²k(u), Y₀ = 1 − γ₁u the family member with the same slope, and R_M as defined below (the derivation's formula; every quantity in it is a definition of the file). It is an inequality that holds for every such k, not a truncated series, and it uses nothing of k but its measurability and its bound on [a, p].

**What is under test.** Einstein's one fixed number held in every observer's law (object (2)), through Ẽ = e^(2∫ₐᵘ dt/Y), comparison side; not his test, not a solution of his equations, not his calculation of 18 November 1915.

**Symbols.** Θ(Y) = Θ(Y, Ẽ_Y), Θ(Y₀) = Θ(Y₀, Ẽ₀), each with the turning points a, p (definitions [`orbitTurn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L115), [`orbitE`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L121)); Ẽ₀ = Ẽ for Y₀. The quantities of R_M, each a definition:
- y_m = min(1 − γ₁a − K·a², 1 − γ₁p − K·p²) ([`rmYm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L129)); y₀m = min(1 − γ₁a, 1 − γ₁p) ([`rmY0m`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L130));
- Ẽ₀(p) = exp(2∫ₐᵖ dt/(1 − γ₁t)) ([`rmE0p`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L131)); ℓ = K·(p³ − a³)/(3·y_m·y₀m) ([`rmEll`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L132));
- D̄ = 2Ẽ₀(p)·e^(2ℓ)·K·p²/(y_m·y₀m) + 2Ẽ₀(p)·(e^(2ℓ) − 1)/y₀m ([`rmDbar`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L133));
- E₁ = (Ẽ₀(p) − 1)/(p − a) ([`rmE1`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L136)); E₂ = (2 + γ₁)·Ẽ₀(p)/(1 − γ₁p)² ([`rmE2`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L137));
- η = 2D̄/((p − a)(E₁ − D̄)) + E₂·D̄/((E₁ − D̄)·E₁) ([`rmEta`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L138)); ΔΠ = (a + p)·η ([`rmDPi`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L141));
- Π₀,lo = 1 − (a + p)·E₂/E₁ ([`rmPi0lo`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L142)); Π_lo = Π₀,lo − ΔΠ ([`rmPilo`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L143));
- R_M = 2π·[K·p²/(y_m·y₀m·√Π_lo) + ΔΠ/(y₀m·√Π_lo·√Π₀,lo·(√Π_lo + √Π₀,lo))] ([`remainderRM`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L146)).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | γ₁, K, a, p real; k a function | `g K a p : ℝ`, `k : ℝ → ℝ` | the class: any |
| G2 | 0 < a and a < p | `ha`, `hap` | the class: the turning points u_a < u_p of a bound orbit |
| G3 | γ₁ > −1 | `hg` | the class (for γ₁ ≤ −1: [`light_turn_bound_slope_le_minus_one`](#light_turn_bound_slope_le_minus_one) in the instance) |
| G4 | K ≥ 0 | `hK` | the class |
| G5 | k is measurable; \|k(u)\| ≤ K at every u in [a, p] | `hk`, `hkK` | the class: the second coefficient bounded across the orbit |
| G6 | y_m > 0 | `hym` | positivity condition |
| G7 | y₀m > 0 | `hy0m` | positivity condition |
| G8 | D̄ < E₁ | `hE1` | positivity condition |
| G9 | Π_lo > 0 | `hPi` | positivity condition |
| G10 | the quantities of R_M | definitions `rmYm` to `remainderRM` | DEFINITION |

Every slope γ₁ > −1, every K, all turning points 0 < a < p and every measurable k of the bound are covered; no number but those the formula produces. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis; Einstein's object (2) enters only through Ẽ.

**Derivation.**

*The step [`orbitE_divided_difference_bounds`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2369)* (the derivation's R2 (iii), steps 2 to 4). Under G2 to G7: &nbsp; Ẽ₀[a, p] = E₁; &nbsp; \|Ẽ[a, p] − E₁\| ≤ D̄; &nbsp; and for every u in (a, p): &nbsp; \|Ẽ[a, p, u] − Ẽ₀[a, p, u]\| ≤ 2D̄/(p − a) &nbsp; and &nbsp; 0 < Ẽ₀[a, p, u] ≤ E₂. Its own steps:

1. On [a, p], Y ≥ y_m: k ≥ −K and the concave 1 − γ₁u − K·u² lies above its chord ([`rmA_Y_ge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1892)); Y₀ ≥ y₀m ([`rmA_Y0_ge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1920)). Y is measurable ([`rmA_measurable_Y`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1934)), so 1/Y and 1/Y₀ are integrable on [a, p] ([`rmA_intervalIntegrable_inv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1941)).
2. \|1/Y − 1/Y₀\| = u²\|k\|/(Y·Y₀) ≤ K·u²/(y_m·y₀m) ([`rmA_inv_sub_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1993)); integrated, \|∫ₐᵘ 1/Y − ∫ₐᵘ 1/Y₀\| ≤ ℓ ([`rmA_lam_diff_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2020)); 1 ≤ Ẽ₀ ≤ Ẽ₀(p) on [a, p] ([`rmA_E0_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2058)).
3. With \|eˣ − 1\| ≤ e^\|x\| − 1 ([`rmA_abs_exp_sub_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1983)): at every place of [a, p], &nbsp; \|Ẽ·2/Y − Ẽ₀·2/Y₀\| ≤ 2Ẽ·\|1/Y − 1/Y₀\| + 2\|Ẽ − Ẽ₀\|/Y₀ ≤ D̄ &nbsp; ([`rmA_D_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2080)), since Ẽ ≤ Ẽ₀(p)·e^(2ℓ) and \|Ẽ − Ẽ₀\| ≤ Ẽ₀(p)·(e^(2ℓ) − 1).
4. Ẽ is absolutely continuous on [a, p] ([`rmA_orbitE_ac`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1956)), with the derivative Ẽ·2/Y at almost every place ([`rmA_orbitE_ae_hasDerivAt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1975): Lebesgue's differentiation theorem). So Ẽ − Ẽ₀ is D̄-Lipschitz on [a, p] ([`rmA_delta_lip`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2153): the fundamental theorem of calculus for absolutely continuous functions, with step 3). No derivative of k is used.
5. Hence the first divided differences of Ẽ and Ẽ₀ over any sub-interval differ by at most D̄; Ẽ₀[a, p] = (Ẽ₀(p) − 1)/(p − a) = E₁ (Ẽ₀(a) = 1); and the second divided differences, (E[u, p] − E[a, u])/(p − a), differ by at most 2D̄/(p − a).
6. Ẽ₀ has the derivative Ẽ₀·2/Y₀ at every place of [a, p] ([`rmA_E0_hasDerivAt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2256)); Ẽ₀″ = 2(2 + γ₁)Ẽ₀/Y₀², and Ẽ₀/Y₀² increases on [a, p] (its derivative 2(1 + γ₁)Ẽ₀/Y₀³ ≥ 0, G3). A function whose second derivative lies between 2m and 2M has its second divided differences between m and M ([`rmA_dd2_of_deriv2`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2191): F − m·t² is convex, F − M·t² concave). So 0 < Ẽ₀[a, p, u] ≤ E₂ ([`rmA_dd2_E0`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2279)).

*The bound.*

7. ℓ ≥ 0, D̄ ≥ 0, E₁ > 0 (G8), E₂ ≥ 0, η ≥ 0, ΔΠ ≥ 0 and Π_lo ≤ Π₀,lo.
8. For u in (a, p): Π − Π₀ = −(a + p)·(Ẽ[a, p, u]/Ẽ[a, p] − Ẽ₀[a, p, u]/E₁) (Ẽ₀[a, p] = E₁). [`rmB_quotient_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2493): from \|y − E₁\| ≤ D̄ < E₁, \|x − x₀\| ≤ 2D̄/(p − a) and 0 < x₀ ≤ E₂, &nbsp; \|x/y − x₀/E₁\| ≤ η. So \|Π − Π₀\| ≤ ΔΠ; Π₀ ≥ Π₀,lo (Ẽ₀[a, p, u] ≤ E₂); and Π ≥ Π_lo > 0 (G9).
9. [`rmB_rulers_bounds`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2455) (with [`rmB_concave_min`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2430)): on [a, p], Y ≥ y_m, Y₀ ≥ y₀m and \|1/Y − 1/Y₀\| ≤ K·p²/(y_m·y₀m).
10. [`rmB_step5`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2530) (with the identity [`rmB_inv_sqrt_split`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2519)): at every u in (a, p), &nbsp; \|1/(Y√Π) − 1/(Y₀√Π₀)\| ≤ K·p²/(y_m·y₀m·√Π_lo) + ΔΠ/(y₀m·√Π_lo·√Π₀,lo·(√Π_lo + √Π₀,lo)), &nbsp; the bracket of R_M.
11. Both integrands are integrable on [0, π] ([`rmB_integrand_intervalIntegrable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2586), with u(χ) in (a, p) for χ in (0, π), [`rmB_orbitU_mem`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2566), and u(χ) continuous, [`rmB_orbitU_continuous`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2580)). The bound of step 10 holds at every χ of (0, π); the integral of the difference over [0, π] is at most π times the bracket, and the factor 2 of Θ gives R_M. ∎

**Result.** For every γ₁, K, a, p, k with G2 to G9: &nbsp; \|Θ(Y, Ẽ_Y) − Θ(Y₀, Ẽ₀)\| ≤ R_M(K, γ₁, a, p), &nbsp; Y = 1 − γ₁u + u²k(u), Y₀ = 1 − γ₁u, with the turning points a, p. ∎

**What it means.** With the one fixed number, a bound orbit's turn per revolution is the turn of the family member with the same slope, to within R_M, for every rulers whose second coefficient is at most K across the orbit. As K·p² → 0, R_M divided by 2π·K·p²·(1 + (a + p)/(p − a)) tends to 1, and (a + p)/(p − a) is 1/e for the orbit's own eccentricity e (the derivation's R2 (iii); no Lean statement). So the orbit asks the same slope the family asks, whatever the second coefficient within the bound.

**The premise of general relativity this touches.** One number, fixed at infinite distance, as the amount of energy in every observer's law (object (2)). With it, the orbit's turn and the light's coefficient are both fixed by the rulers' slope (this theorem and [`light_time_coefficient_every_rulers`](#light_time_coefficient_every_rulers)), and the instance [`mercury_cassini_every_bounded_rulers`](../Instances/RealSystems.md#mercury_cassini_every_bounded_rulers) shows that no slope meets Mercury and Cassini together for the rulers of its bounds. The burden is on the premise. Agreement with general relativity is never a result.

**The observation that could decide.** Mercury's turn per century (the source's value with its standard uncertainty, an IMPORT of the comparison side's analysis, OBSERVED through it), with Cassini's light: the instance named above, which carries the numbers. The docstring's gate names this use (Mercury's side of every threshold).

**What it does not show.** As the Lean file states it:
- Rulers whose second coefficient exceeds K anywhere on [a, p]; slopes γ₁ ≤ −1; orbits where a positivity condition fails.
- That Θ is the orbit's turn: P-paths (S7) and [`orbit_turn_divided_difference`](#orbit_turn_divided_difference); an arrangement that is not round or not still (S1).
- The bound is not claimed sharp (the derivation's R2 (iii) and the independent check's section 0 give how much of R_M their test rulers reach).

**How to calculate with it.**

```
INPUT  gamma1 > -1, K >= 0, 0 < a < p     the slope, the bound of |k| on [a, p], the turning points

ym    := min(1 - gamma1 a - K a^2, 1 - gamma1 p - K p^2);   y0m := min(1 - gamma1 a, 1 - gamma1 p)
E0p   := exp(2 * integral of dt/(1 - gamma1 t) from a to p);  ell := K (p^3 - a^3) / (3 ym y0m)
Dbar  := 2 E0p exp(2 ell) K p^2 / (ym y0m) + 2 E0p (exp(2 ell) - 1) / y0m
E1    := (E0p - 1)/(p - a);     E2 := (2 + gamma1) E0p / (1 - gamma1 p)^2
eta   := 2 Dbar / ((p - a)(E1 - Dbar)) + E2 Dbar / ((E1 - Dbar) E1);   dPi := (a + p) eta
Pi0lo := 1 - (a + p) E2 / E1;    Pilo := Pi0lo - dPi
check: ym > 0, y0m > 0, Dbar < E1, Pilo > 0
R_M   := 2 pi ( K p^2 / (ym y0m sqrt(Pilo)) + dPi / (y0m sqrt(Pilo) sqrt(Pi0lo) (sqrt(Pilo) + sqrt(Pi0lo))) )
|Theta(Y) - Theta(1 - gamma1 u)| <= R_M
```

---

## `orbit_turn_remainder_bound_member`

Lean proof: [line 2791](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2791)

**What it proves.** There are γ₁, K, a, p and k with 0 < a < p, γ₁ > −1, K ≥ 0, k measurable, \|k\| ≤ K on [a, p], and the four positivity conditions y_m > 0, y₀m > 0, D̄ < E₁, Π_lo > 0.

**Which theorem it extends, and how.** It states, for a member of the class of [`orbit_turn_remainder_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2673), that all of its hypotheses hold together: the bound is not empty. Its conclusion for the member follows by applying it.

**What is under test.** None of Einstein's objects.

**Given.** No hypothesis: the statement is closed.

**Derivation.** Slope zero, K = 0, the second coefficient the zero function, a = 1/100, p = 1/50. Then Ẽ₀(p) = e^(2(p − a)) = e^(1/50); y_m = y₀m = 1; ℓ = 0, D̄ = 0, η = 0, ΔΠ = 0; E₁ = 100·(e^(1/50) − 1) > 0 = D̄; E₂ = 2e^(1/50); and with 1/50 + 1 ≤ e^(1/50) ≤ 3: Π_lo = Π₀,lo = 1 − (3/100)·2e^(1/50)/(100·(e^(1/50) − 1)) ≥ 1 − 9/100 > 0. ∎

**Result.** ∃ γ₁ K a p k with G2 to G9 of the headline. ∎

**What it means.** The four positivity conditions can hold together: the remainder bound has a member.

**The premise of general relativity this touches.** None.

**The observation that could decide.** None is named.

**How to calculate with it.** Not needed: it exhibits one member.
