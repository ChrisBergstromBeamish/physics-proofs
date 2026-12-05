# Physics proofs for `Instances/Machine.lean`, an instance of the general results of [`AtOnceCycles.lean`](../General/AtOnceCycles.md) (Lean: [`causal_response_cycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1220), [`cycle_amount_eq_mismatch_work`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L203)) and [`CircumstancesCounterexamples.lean`](../General/CircumstancesCounterexamples.md) (Lean: [`constant_runs_a_machine_that_creates_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L476), [`cycle_legs_along_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L340))

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/Machine.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean)

One section per Lean proof, under the Lean proof's own name. The file imports Mathlib and the general files `Proofs/General/CircumstancesCounterexamples.lean` and `Proofs/General/AtOnceCycles.lean`. Each theorem applies general theorems to the case's data and discharges their hypotheses; its definitions are the case's data, and its lemmas are calculus of the case's own functions (the pure placement law's response, its Fourier transform and its A(Ω), and the work form of the cycle of the author's surfaces). No physical step is proved in this file. Each case is a worked example of the author's, in Document 5, *Conservation Requires That Changes Are Instantaneous*, 3.7.

The author (4 December 2026): "The case specific lean proof can ONLY use a generic lean proof and show that this is a valid example of the proof."

---

## `lift_expand_fall_cycle`

Lean proof: [line 118](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L118)

> **WORKED EXAMPLE · an instance of the general result**
>
> The author (23 November 2026): "(a) put two charged particles together (b) move them away from surface of a heavy object. This will require energy. (c) Let them expand away. Convert the kinetic energy now has a mass. Our system became heavier. (d) Let them dall down to the heavy mass.  This will generate more energy then was required in step (b)"
>
> **The case.** The author's steps (a) to (d) of 23 November 2026, the still half of his machine. A path x at one moment of a still arrangement, from the upper place x(a) (where the contents of the box start moving: his (c)) to the lower place x(b) (where they stop and are put together again: his (d)); the rest amounts μ_w of the walls and μ_c of the contents; the contents' velocity u relative to the holder, below C, with K = (γ(u) − 1)μ_c C². Two readings of where the energy K comes from (CHECK-ATONCE2, C-8): a store at each end of the path, outside the box (the reading of conjunct (iv) of the general theorem); or his own store, the pair's potential energy, carried up in his (b) and held with the box at K/C² (A3.1 with P14), in which the store's own lift is a second application of the holders' leg (definition [`ownStoreCycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L70), the case's account of his cycle).
>
> **Instance of** `constant_runs_a_machine_that_creates_energy`, its conjunct (iv) (the box cycle held on platforms), and `cycle_legs_along_path` (`Proofs/General/CircumstancesCounterexamples.lean`). Lean [`constant_runs_a_machine_that_creates_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L476), [`cycle_legs_along_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L340); [the physics proof](../General/CircumstancesCounterexamples.md#constant_runs_a_machine_that_creates_energy) (its Part 0 for the legs, its Part 7 for conjunct (iv)). General derivation: `doc3\derive\CE_I.md`, M4 and section 4.4 (Document 3, 3.6, and its 7.1); the worked example as an instance of it: `doc5\derive\ATONCE_SUPPLEMENT.md`, section 4, step 4, as corrected by `reviews\CHECK-ATONCE2.md` (C-8, C-9, C-24, C-25).
>
> **What it proves.** For every setting, every clock rate f, every holding acceleration g and every path x from x(a) to x(b) with the clock step, with f_top = f(x(a)) and f_bottom = f(x(b)), every μ_w, μ_c, K and u with |u| < C and K = (γ(u) − 1)μ_c C²:
> - (i) the stores at the upper and the lower place, outside the box (conjunct (iv)): for all held amounts the cycle is (f_bottom − f_top)(K − (m_up − m_down)C²); with P14 (m_up = μ_w + γμ_c, m_down = μ_w + μ_c) it is 0; with P20 (m_up = m_down = μ_w + μ_c) it is μ_c C²(γ − 1)(f_bottom − f_top);
> - (ii) the legs (the holders' leg, `cycle_legs_along_path`): his step (d), the moving contents lowered holding μ_w + γμ_c, delivers more than his step (b), the contents at rest lifted holding μ_w + μ_c, takes, by exactly K(f_top − f_bottom); the stores' entries −f_top K + f_bottom K cancel it (that is (i) with P14);
> - (iii) his own store (C-8): for all held amounts the account `ownStoreCycle` equals the box cycle of (i), so it is 0 with P14 and μ_c C²(γ − 1)(f_bottom − f_top) with P20; and with his own store held at K/C² on the lift, his step (d) delivers exactly what his step (b) takes;
> - (iv) where the contents move (μ_c > 0, u ≠ 0) and the lower place has the smaller clock rate, with P20 the stores lose in his order of steps (the cycle is negative) and gain in the reverse order (the same path run from x(b) to x(a): the cycle is positive).
>
> **What is under test.** Einstein's one fixed number, held as the amount (reading P20, the object tested, comparison side: what the holder holds is quantified in the statement, never assumed). With the amount held as 𝓜/f (P14), the cycle returns nothing. Not his test ∇_μT^μν = 0, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029)), and not a solution of his equations.
>
> **Symbols.** As in [the general section](../General/CircumstancesCounterexamples.md#constant_runs_a_machine_that_creates_energy): S, the constants G, C, 𝓜 (`S : Setting`); f, the clock rate of the observer on a platform at each place; g, the holding acceleration; the path x(s), s between a and b, with the velocity x′(s); γ(u) = 1/√(1 − |u|²/C²) (definition [`energyFactor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L527)); the box cycle (definition [`boxCycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CircumstancesCounterexamples.lean#L319)): −f_top K − ∫ₐᵇ f·(m_up C²·g(x′)/(C² f)) ds + f_bottom K + ∫ₐᵇ f·(m_down C²·g(x′)/(C² f)) ds. The case's account of his own store (definition `ownStoreCycle`): −∫ₐᵇ f·(m_up C²·g(x′)/(C² f)) ds + ∫ₐᵇ f·(m_down C²·g(x′)/(C² f)) ds + ∫ₐᵇ f·(K·g(x′)/(C² f)) ds, every reading converted by the clock rate at its place (A3.2), the pair's potential energy K carried with the box and held at K/C² (A3.1: every potential energy added in once; P14: the holder holds the box's complete own amount); no store stands outside the box.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | x has the velocity x′(s) at every s between a and b | `hx` | mathematics, the case's path |
> | G3 | The clock step along the path: f has at x(s) the derivative g(x(s))/C² | `hstep` | DERIVED ([`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330)) |
> | G4 | f(x(s)) > 0 at every s between a and b | `hpos` | mathematics, the case's path |
> | G5 | s ↦ g(x(s))(x′(s))/(C² f(x(s))) is continuous between a and b | `hk` | mathematics, the case's path |
> | G6 | \|u\|² < C² | `hu` | special relativity at a place (IMPORT CS-P11, reduced) |
> | G7 | K = (γ(u) − 1)μ_c C² | `hK` | special relativity at a place (IMPORT CS-P11, reduced) |
> | G8 | The held amounts: P14, m_up = μ_w + γμ_c and m_down = μ_w + μ_c; P20, m_up = m_down = μ_w + μ_c | the arguments of `boxCycle` in each conjunct | P14 DERIVED (PATHS_DERIVATION Step 3 (i), on its premise P7, IMPORT reduced); P20 the one fixed number, the object tested (comparison side) |
> | G9 | For (iv): μ_c > 0, u ≠ 0 (his (c): the contents move), f_bottom < f_top (the lower place, near the heavy object, has the smaller clock rate) | the antecedents of (iv) | the case's data, HYPOTHESES of (iv) |
>
> The general theorem's index type is `Unit`: no store index is used by conjunct (iv).
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. *Conjunct (iv) of the general theorem* on the path from a to b, with the index type `Unit`: its hypotheses are G2 to G7, met by the case's rows above. It gives (i): the box cycle is (f_bottom − f_top)(K − (m_up − m_down)C²) for all held amounts, 0 with P14 and μ_c C²(γ − 1)(f_bottom − f_top) with P20.
> 2. *The legs* (`cycle_legs_along_path`, with G2 to G5 and C ≠ 0): for every rest energy Λ, ∫ₐᵇ f·(Λ·g(x′)/(C² f)) ds = Λ(f_bottom − f_top). With Λ = (μ_w + γμ_c)C² and Λ = (μ_w + μ_c)C², the difference of the delivered amounts is &nbsp; −(γ − 1)μ_c C²(f_bottom − f_top) = K(f_top − f_bottom) &nbsp; by G7: conjunct (ii).
> 3. *His own store.* The store's own lift is the holders' leg with Λ = K: ∫ₐᵇ f·(K·g(x′)/(C² f)) ds = K(f_bottom − f_top), which is the stores' entries −f_top K + f_bottom K. Term by term, `ownStoreCycle` equals the box cycle, for all held amounts: the first conjunct of (iii). With Λ = (μ_w + γμ_c)C² and Λ = (μ_w + μ_c + K/C²)C²: the difference is −((γ − 1)μ_c C² − K)(f_bottom − f_top) = 0 by G7 (C ≠ 0): the second conjunct of (iii).
> 4. *The signs.* Conjunct (iv) of the general theorem on the same path run from b to a (its hypotheses hold there: the path between b and a is the path between a and b). With P20 the cycle from a to b is μ_c C²(γ − 1)(f_bottom − f_top), and from b to a μ_c C²(γ − 1)(f_top − f_bottom). By [`energyFactor_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L532), γ ≥ 1; with μ_c > 0 and C² > 0 the factor μ_c C²(γ − 1) is not negative, and with f_bottom < f_top (G9) the cycle from a to b is not positive and the cycle from b to a is not negative. Neither is zero: by conjunct (iv), the value with P20 is zero only when μ_c is zero, u = 0 or the clock rates at the ends are the same, and G9 excludes each. So the first is negative and the second positive: conjunct (iv).
>
> **Result.** For every S, f, g, x, x′, a, b with G2 to G5, and every μ_w, μ_c, K, u with G6 and G7: (i) boxCycle = (f_bottom − f_top)(K − (m_up − m_down)C²) for all m_up, m_down; with P14 it is 0; with P20 it is μ_c C²(γ − 1)(f_bottom − f_top); (ii) (d) delivers minus (b) takes = K(f_top − f_bottom); (iii) ownStoreCycle = boxCycle for all m_up, m_down, and with his own store held at K/C² on the lift, (d) delivers minus (b) takes = 0; (iv) with G9, the cycle with P20 from a to b is negative and from b to a positive. ∎
>
> **What it means.** The author's lift, expansion and fall is conjunct (iv) of the general box cycle. Held as one fixed number for the contents (P20), the cycle returns μ_c C²(γ − 1)(f_bottom − f_top), which is not zero exactly where the contents move between places of different clock rates: the stores lose in his order of steps and gain in the reverse order. With the holder holding the box's complete own amount (P14, the amount 𝓜/f), it returns nothing, in either reading of the store; in his own-store reading his step (d) delivers exactly what his step (b) takes (C-9).
>
> **The premise of general relativity this touches.** Stated as a premise: one number for the amount of energy, held in every observer's law (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)). *Bridge, its domain:* one fixed number is the amount in every observer's law exactly when the integral of f · dr between each observer and every other is zero (Document 3's criterion; conjuncts (iii′) and (iii″) of [the general theorem](../General/CircumstancesCounterexamples.md#constant_runs_a_machine_that_creates_energy)). In this cycle the one fixed number (P20) and 𝓜/f (P14) give the same return, zero, exactly when the contents are still (μ_c zero or u = 0) or the clock rates at the ends of the path are the same (conjunct (iv) of the general theorem). *Extension:* with 𝓜/f (P14) the cycle returns nothing, for every path, every motion of the contents and every clock rate; with the one fixed number (P20) it returns μ_c C²(γ − 1)(f_bottom − f_top), which is not zero exactly where the contents move (μ_c ≠ 0, u ≠ 0) between places of different clock rates. There the established form does not apply, because the premise that one number is the amount in every observer's law does not hold there. The burden is on the premise wherever the contents move between places of different clock rates.
>
> **The observation that could decide.** As for [the general theorem](../General/CircumstancesCounterexamples.md#constant_runs_a_machine_that_creates_energy): between platforms at different clock rates, the work the holders read for lowering and raising the box.
>
> **What it does not show.** As the Lean file states it: no physical step is proved here; every conjunct is conjunct (iv) of the general theorem or its holders' leg, read on the case's data. It is the still half of the author's machine: a path at one moment of a still arrangement.
>
> **How to calculate with it.**
>
> ```
> INPUT  f_top, f_bottom   the clock rates at the upper place x(a) and the lower place x(b)
>        mu_w, mu_c        the rest amounts of the walls and of the contents
>        u                 the contents' velocity relative to the holder, |u| < C
>
> gamma := 1 / sqrt(1 - |u|^2 / C^2);   K := (gamma - 1) mu_c C^2
> box   := (f_bottom - f_top)(K - (m_up - m_down) C^2)                # (i), for all held amounts
>          # P14: m_up = mu_w + gamma mu_c, m_down = mu_w + mu_c   ->  0
>          # P20: m_up = m_down = mu_w + mu_c   ->  mu_c C^2 (gamma - 1)(f_bottom - f_top)
> (d) delivers - (b) takes := K (f_top - f_bottom)                     # (ii), stores outside
> own store held at K / C^2 on the lift:  (d) delivers - (b) takes = 0  # (iii)
> f_bottom < f_top, P20:  his order loses, the reverse order gains      # (iv)
> ```

---

## `two_surfaces_cycle`

Lean proof: [line 367](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L367)

> **WORKED EXAMPLE · an instance of the general result**
>
> The author (3 December 2026): "Use the time invariance between two Gaussian surfaces. In the thought experiment, we could make the gravitational force change. Then we could bring the Gaussian surfaces together when the force is strong, and move them away when the force is weak."
>
> The author (3 December 2026): "We need to prove this rigorously with the worked example showing the gaussian field between two surfaces would NOT be time invariant, and we could create a machine that spontaneously creates energy."
>
> **The case.** The parts ι of the contents of the author's two closed surfaces, those with inK a inside S_k and the others inside S_l; the coordinates d of an orthonormal basis of the places; a still arrangement with H = D²𝒰 there, symmetric; the light-times τ_ab between the parts of the still arrangement, the same both ways, zero for a part and itself, and positive between parts (the premise under test); a law of what acts whose linear response at the still arrangement is the pure placement law's: &nbsp; F_α(T) = F₀_α − Σ_β H_αβ δx_β(T − τ_ab) + rem, &nbsp; for α = (a, i) and β = (b, j). The pure placement law's kernels k_ab = −H_ab δ(σ − τ_ab), k_aa = −H_aa δ: their measures δ(σ − τ_ab) (definition [`placementMeasure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L220)) and densities −H_αβ (definition [`placementDensity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L225)). The cycle of the surfaces (definition [`twoSurfaceAmplitude`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L231)): the parts inside S_k move with the amplitudes X_K, the parts inside S_l with X_L and the phase φ, that is e^(iφ)X_L.
>
> **Instance of** `causal_response_cycle` and `cycle_amount_eq_mismatch_work` (`Proofs/General/AtOnceCycles.lean`). Lean [`causal_response_cycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1220), [`cycle_amount_eq_mismatch_work`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L203); [the physics proof of `causal_response_cycle`](../General/AtOnceCycles.md#causal_response_cycle), [the physics proof of `cycle_amount_eq_mismatch_work`](../General/AtOnceCycles.md#cycle_amount_eq_mismatch_work). [`instant_self_response_machine`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L550) is applied inside the general statement, its conjunct (iv) ([the physics proof](../General/AtOnceCycles.md#instant_self_response_machine)). General derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.2 (M1 to M4) and section 4, step 3, as corrected by `reviews\CHECK-ATONCE2.md` (C-4, C-7, C-24); the worked example: its section 4, steps 2 and 3.
>
> **What it proves.**
> - (a) A(Ω)_αβ = H_αβ sin(Ωτ_ab) at every Ω, zero on each part's own block (the pure placement law's: C-4; for another placement law with a linear response, −H_ab λ̂_ab in its place);
> - (b) for the cycle of the surfaces (amplitudes X_K inside S_k, X_L inside S_l, phase φ), for every Ω > 0 and every start T₀: Γ(ε)/ε² → π [Re(X_K^H A_KK X_K) + Re(X_L^H A_LL X_L) + 2 Re(e^(iφ) X_K^H A_KL X_L)] as ε → 0, ε ≠ 0 (conjunct (i′) of `causal_response_cycle`; C-24);
> - (c) at every Ω > 0 at which some H_αβ sin(Ωτ_ab) between coordinates of two different parts is not zero, there is a cycle X with Γ(ε) > 0 for every start T₀ and every ε ≠ 0 in some neighbourhood of zero (∀ T₀, ∀ᶠ ε in 𝓝[≠] 0): the agent gains in every period (conjunct (iv) of `causal_response_cycle`, which applies `instant_self_response_machine`);
> - (d) under the at-once law (what acts on each part is −∇_a𝒰 of the arrangement at the moment), the agent takes up nothing over any cycle, and Γ = 0 (`cycle_amount_eq_mismatch_work`, its first and third conjuncts, with its hypotheses A4, H2 and the two returns passed through).
>
> **What is under test.** None of Einstein's objects; it tests 𝔇, the premise that a change of a body acts on the others only after the light-time, with H1 for the reading.
>
> **Symbols.** As in [the general section](../General/AtOnceCycles.md#causal_response_cycle). A block of the work form (definition [`blockForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L237), mathematics of the case): X_P^H A_PQ Y_Q = Σ over α of group P and β of group Q of conj(X_α) A_αβ Y_β; K the parts with inK, and L, here, the parts without it (the group inside S_l; no place is named by it: there is no difference between inside and outside L).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | H_αβ = H_βα | `hHsymm` | H2 with two continuous derivatives (HYPOTHESIS); the symmetry of second derivatives is mathematics |
> | G2 | τ_ab = τ_ba; τ_aa = 0 | `hτsymm`, `hτself` | the case's light-times between the parts of the still arrangement; each part's own place at T |
> | G3 | τ_ab > 0 for a ≠ b | `hτ` | the class 𝔇, the premise under test, comparison side |
> | G4 | law(δx)_α(T) = F₀_α + Σ_β (−H_αβ) δx_β(T − τ_ab) + rem(δx)_α(T) | `hlaw` | the case's data |
> | G5 | The remainder on the cycles: \|rem\| ≤ \|ε\|η(ε) with η → 0, and integrable over every interval | `hrem`, `hrem_int` | LR's remainder (HYPOTHESIS, UNTRACED); mathematics for the integrability |
>
> For (d), for every n, x, v, F, G, ε, 𝒰, 𝒰′, a, b: G1 to G6 of [`cycle_amount_eq_mismatch_work`](../General/AtOnceCycles.md#cycle_amount_eq_mismatch_work) (H2, A4, the cycle D12, the return of each own energy C-23, and integrability), passed through as hypotheses of (d), and ⟪F_a(T), y⟫ = −𝒰′(T)(Pi.single a y) at every T between a and b (the at-once law, the case's).
>
> **Derivation** (that the case meets the hypotheses of the general theorems).
>
> 1. *G1 of the general theorem* (`hm`): each density −H_αβ is a constant, integrable against the Dirac measure δ(σ − τ_ab), which is finite.
> 2. *G2 of the general theorem* (`hLR`): the lemma [`kernelResponse_placement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L244) (calculus of the case's own functions: a kernel c δ(σ − t) of order 0 sends f to c f(T − t)), with c = −H_αβ and t = τ_ab, turns G4 into the general theorem's linear response with J = 0.
> 3. *G6 of the general theorem* (`hcausal`): δ(σ − τ_ab) gives no weight to the moments before τ_ab. G5 of the general theorem is G3 here; G3 and G4 of the general theorem are G5 here.
> 4. *Conjunct (a).* The lemma [`kernelFT_placement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L250): the Fourier transform of c δ(σ − t) is c e^(−iΩt). The lemma [`responseMatrix_placement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L258), with G1 and G2: A(Ω)_αβ = (2i)⁻¹(−H_αβ e^(−iΩτ_ab) + H_αβ e^(iΩτ_ab)) = H_αβ sin(Ωτ_ab).
> 5. *Conjunct (b).* Conjunct (i′) of `causal_response_cycle` with X the cycle of the surfaces. A(Ω) is real and symmetric by (a) and G1, G2, so conj(A_αβ) = A_βα; the lemma [`two_surface_form`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Machine.lean#L281) (mathematics of the case) splits Re(X^H A X) into the form inside S_k, plus the form inside S_l, plus twice the real part of e^(iφ) times the block that joins them.
> 6. *Conjunct (c).* By (a) and G2, every own block is H sin(Ω·0) = 0: R′ holds, the hypothesis of conjunct (iv) of the general theorem. Some H_αβ sin(Ωτ_ab) ≠ 0 between two different parts gives A(Ω) ≠ 0. Conjunct (iv) of `causal_response_cycle` gives X with Γ(ε) > 0 for every T₀ and every ε ≠ 0 in some neighbourhood of zero.
> 7. *Conjunct (d).* The at-once law, ⟪F_a, y⟫ = −𝒰′(T)(Pi.single a y), is G7 of `cycle_amount_eq_mismatch_work` (every mismatch zero). Its third conjunct gives Γ = 0, and its first two give −∫ Σ_a ⟪G_a, v_a⟫ dT = Γ = 0.
>
> **Result.** For every inK, H, τ, F₀, law and rem with G1 to G5: (a) A(Ω)_αβ = H_αβ sin(Ωτ_ab) for every Ω, α, β; (b) for every X_K, X_L, φ, Ω > 0 and T₀, Γ(ε)/ε² on the cycle of the surfaces tends to π [Re(X_K^H A_KK X_K) + Re(X_L^H A_LL X_L) + 2 Re(e^(iφ) X_K^H A_KL X_L)]; (c) for every Ω > 0 with some H_αβ sin(Ωτ_ab) ≠ 0 between two different parts, there is X with Γ(ε) > 0 for every T₀ and every ε ≠ 0 in some neighbourhood of zero; (d) for every n, x, v, F, G, ε, 𝒰, 𝒰′, a, b with the hypotheses passed through and the at-once law: −∫ Σ_a ⟪G_a, v_a⟫ dT = 0 and ∫ Σ_a ⟪F_a, v_a⟫ dT = 0. ∎
>
> **What it means.** Under the pure placement law (the premise under test), only the last term of (b) joins the author's surfaces and only it depends on φ; choosing the phase at which it is largest is his cycle, the surfaces together when the force is strong and apart when it is weak. Whether that phase makes Γ > 0 for his chosen amplitudes depends on the inside terms, which can outweigh it (C-7). Conjunct (c) does not rest on that choice: at every Ω > 0 at which some part responds to the motion of another (some H_αβ sin(Ωτ_ab) ≠ 0 between two different parts), some amplitude list X has Γ > 0 (the statement does not ask X to be of the form of the cycle of the surfaces), and with H1 (HYPOTHESIS) the total amount grows by Γ every period, the author's machine. Under the at-once law, (d), the agent takes up nothing over any cycle.
>
> **The premise of general relativity this touches.** Stated as a premise: a change of a body acts on the other bodies only after the time light takes between them (𝔇), with an entry for the clocks and rulers that holds energy (his (8) and (8a) of 25 November 1915, p. 846; IMPORT, comparison side). *Bridge, its domain:* as in [the general section](../General/AtOnceCycles.md#causal_response_cycle): within the class, a law gives Γ = 0 on every small cycle only if no part responds through its kernels to the motion of another. *Extension:* the pure placement law has a nonzero cross entry of A(Ω) wherever some H_αβ sin(Ωτ_ab) between two different parts is not zero (a); there, with H1, it creates energy on some cycle (c); without H1 an entry beside the bodies takes up −Γ. The conservation laws extend past that domain: under the at-once law the agent takes up nothing over any cycle (d). The burden is on the premise.
>
> **The observation that could decide.** As for [`instrument_registers_at_once`](../General/AtOnceCycles.md#instrument_registers_at_once): when an instrument registers the change of what acts after a distant change, relative to the light-time. None is on file.
>
> **What it does not show.** As the Lean file states it:
> - (a) is the pure placement law's A(Ω) (C-4); for another placement law with a linear response, −H_ab λ̂_ab stands in its place, not stated here.
> - (b) does not decide whether the author's best phase makes Γ > 0 for his chosen amplitudes: the inside terms can outweigh the joining term (C-7).
> - (d) passes the hypotheses of `cycle_amount_eq_mismatch_work` through (A4, H2, the two returns, integrability); only the at-once law is the case's (LEAN-W5's hand-back, section 4, item 5).
>
> **How to calculate with it.**
>
> ```
> INPUT  H_ab        the second derivatives of the entry at the still arrangement (symmetric)
>        tau_ab      the light-times between the parts, tau_aa = 0
>        X_K, X_L    the amplitudes of the parts inside S_k and inside S_l;  phi the phase
>        Omega > 0   the frequency of the cycle
>
> A_ab(Omega) := H_ab sin(Omega tau_ab)                     # (a): own blocks zero
> work form   := Re(X_K^H A_KK X_K) + Re(X_L^H A_LL X_L) + 2 Re( exp(i phi) X_K^H A_KL X_L )
> Gamma(eps)/eps^2  tends to  pi * work form    as eps -> 0, eps != 0      # (b)
> some H_ab sin(Omega tau_ab) != 0 between different parts:
>     some X with Gamma(eps) > 0 for every start and every eps != 0 near zero   # (c)
> at once (what acts = -grad U at the moment):  Gamma = 0                  # (d)
> ```

---
