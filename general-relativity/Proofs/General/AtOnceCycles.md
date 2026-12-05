# Physics proofs for `AtOnceCycles.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/AtOnceCycles.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean)

One section per Lean proof, under the Lean proof's own name, in the order of the file. The steps inside them (the definitions and lemmas of mathematics the file names as steps) stand as steps of the section that uses them. The file is the general case of the time, the cycle and the instrument of Document 5, *Conservation Requires That Changes Are Instantaneous*: what an agent takes up over a cycle, how the total momentum changes, what an instrument registers at the moment of a distant change, which time the words *at every moment* name, and what a cycle does under every delayed law with a linear response. The pure mathematics it calls is in four files of `Proofs/Math/` (`GL1_Fourier`, `GL2_Curves`, `GL3_Periodic`, `GL5_Kernels`); this page cites their results by name and link, as library results, and writes no physics proof of them.

---

## Read first: what is under test, the hypotheses, the symbols

**The premise under test.** It is general relativity's, named in words and never imported as mathematics: a change of a body acts on the other bodies only after the time light takes between them (the delayed class 𝔇 of the derivation), with an entry for the pattern of clocks and rulers that holds energy and momentum of its own, Einstein's t^λ_σ of his (8) and (8a) of 25 November 1915 (Sitzungsberichte, p. 846; IMPORT, comparison side, never a hypothesis here). It is never a premise of ours. In our own description every change acts at once (axiom A3.4). The premise is stated as a class of laws in [the read-first section of `AtOnce.md`](../General/AtOnce.md#read-first-what-is-under-test-the-hypotheses-the-symbols).

The author (22 November 2026): "I think they all change instantanously."

Where a sentence on this page describes a change that acts on the others only after the light-time, it describes the premise under test and says so. Where a result meets the premise, each section writes it as a bridge, then an extension: first the premise's domain, where it holds and exactly what agrees there, with the carrier; then what the conservation laws give past that domain, at full strength, with the carrier. The burden is on that premise. Agreement with general relativity is never a result here. Nothing on this page says that a solution of Einstein's equations breaks the conservation laws.

**Which of Einstein's objects each result tests.** Of his objects (his test of conservation, ∇_μT^μν = 0, which passes for every metric, [`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029); his one fixed number for the amount of energy; a solution of his equations), none is tested by any theorem of this file. The premise they touch is 𝔇 with his entry. [`cycle_amount_eq_mismatch_work`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L203), [`instant_self_response_machine`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L550), [`own_loss_small_cycles_lose`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L618) and [`causal_response_cycle`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1220) test it with H1, the hypothesis that only the bodies and light hold energy; [`momentum_rate_eq_mismatch_sum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L321) and [`momentum_same_on_interval`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L365) with HOLD-P, the same for the momentum; the three theorems of the time ([`momentum_every_time_local_balance`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L783), [`local_balance_no_exchange`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L855), [`periodic_every_time_no_exchange`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L983), with its momentum half) touch his entry as the denial of HOLD-P, and that no time is singled out; [`instrument_registers_at_once`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L449) names what an instrument registers under the at-once law, the observation that could decide.

**How every hypothesis is stated.** The author (3 December 2026): "We need to simply state what the math and physics say, and why they say it." So every premise is a hypothesis of the theorem that uses it, a labelled row of Given; where the mathematics is false without it, the row says so. No statement of general relativity is a hypothesis of any theorem here, and none of its mathematics is used.

**The hypotheses, with their labels** (each section's rows of Given name the ones it uses).

| ID | The hypothesis | Label | Where it enters |
|---|---|---|---|
| A3.1 | The amount of energy is the same at every moment | DEFINITION (axiom A3.1) | the reading of the cycles: what A3.1 asks of Γ |
| A3.4 | Its clause *the total momentum is the same at every moment* | DEFINITION (axiom A3.4) | (E_w), applied in each linear time |
| H1 | Only the bodies, the agent among them, and light hold energy | HYPOTHESIS | the reading of `cycle_amount_eq_mismatch_work`, `instant_self_response_machine`, `own_loss_small_cycles_lose`, `causal_response_cycle`; never a hypothesis of their statements. Without it an entry beside the bodies takes up −Γ (section 5 of the supplement); his (8) and (8a) give the clocks and rulers such an entry |
| HOLD-P | Only bodies and light hold momentum | HYPOTHESIS | the reading of the momentum line, and of (E_w) as the parts' own momenta being the whole. Without it (Corollary T2) an entry that takes up what the parts lose keeps the total in every time |
| H2 | 𝒰 is one function of the places of all the parts at the moment, with the derivatives each statement names | HYPOTHESIS | `hU`, `hU2` |
| A4 | dp_a/dT = F_a and dε_a/dT = F_a·v_a | IMPORT (axioms page, A4) | `hwork` (with the agent's force), `hp` |
| H5 | No light is sent or taken up over the cycle | UNTRACED | the reading of the cycles |
| TI | The output of the law is periodic on a periodic history | UNTRACED | read, never a hypothesis of a statement: it is what *the same Γ every period* rests on |
| LR | A linear response at a still arrangement, with a remainder that vanishes faster than the size of the cycle (D13) | HYPOTHESIS, UNTRACED (a restriction of the class 𝔇 examined) | `hLR`, `hrem`, `hrem_int` |
| R′ | Each part's own response is at once, doing no work over a cycle | HYPOTHESIS, UNTRACED | `hdiag` of `instant_self_response_machine`; the antecedent of (iv) of `causal_response_cycle` |
| SA-5 | Special relativity at a place | IMPORT, reduced | `hpv`; with a fixed rest amount, `hrest` and the return of the own energies in `hεper`; D10 |
| The at-once law | What acts on part a is −∇_a𝒰 of the arrangement at the moment: every mismatch is zero | DERIVED in [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) (AG Theorem A with Corollary A1, on H1 and H2, HYPOTHESES, H5 and V0, UNTRACED, H4, HYPOTHESIS, and COL, the Collapse's changes), or taken as the law | the antecedents of the third conjuncts of `cycle_amount_eq_mismatch_work` and `momentum_rate_eq_mismatch_sum`; `hm` of `momentum_same_on_interval`; the form of what acts in `instrument_registers_at_once` |
| 𝔇 | What part b does acts on part a ≠ b only after τ_ab > 0 | the premise under test, comparison side, never a premise of ours | `hτ`, `hcausal` of `causal_response_cycle` |
| D1 | Distinct parts are at distinct places | DEFINITION | `hothers`, `hdist`; the return of the own energies |
| D2 | A closed system: 𝒰 is unchanged by a common shift of every place | DEFINITION | `hshift` |
| D7 | The places are continuous and do not jump at a change; the outcome of a change is a jump of the velocities | DEFINITION | `hplace`, `hxα`, `hxβ` |
| D9 | The linear time t_w = t − ⟪w, x⟫ of the observer in uniform motion with velocity C²w, for ‖w‖ < 1/C | DEFINITION | (E_w) |
| D10 | The sum Σ_a (p_a − wε_a) at a moment of t_w is what the observer of t_w reads as its own momentum of the parts, up to a factor along w | IMPORT, reduced (SA-5) | the reading of (E_w) |
| D11 | K_a = dp_a/dt and ė_a = dε_a/dt in A's description; (E_w) and the local balance LB | DEFINITION | `hp`, `hε`; `RidgeBalance`, `LocalBalance` |
| D12 | The cycle: the arrangement at the end of the interval is the arrangement at its start | DEFINITION | `hxper`; `cycleMotion` |
| (E_w) | A3.4's momentum clause applied in the time t_w, read with D10 and HOLD-P | the antecedent examined, never assumed of the world | `hridge`, and the statements of `momentum_every_time_local_balance` |

**Symbols used in every section.**
- Parts a, b, c: n of them, any n (the Lean's `Fin n`), in the sections of the cycle, the momentum line and the instrument; any finite set ι of parts in the others. No hypothesis names a body, a centre, a number of bodies, a chosen clock or a region named by L; there is no difference between inside and outside L.
- E: the places, any real inner-product space (finite-dimensional in the sections of the time; the amplitudes of `instant_self_response_machine` and `own_loss_small_cycles_lose` lie in any complex inner-product space). The three distance coordinates of the documents, with one time coordinate, are one instance, the specific case the author allows.
- T, t: a moment, in A's description. C: the speed of light, named.
- x_a(T), v_a(T), ε_a(T), p_a(T): the place, the velocity, the own energy and the own momentum of part a; x(T) the arrangement, the list of the places. F_a(T): what acts on part a, under any law. G_a(T): what an agent supplies to part a.
- 𝒰(y): the potential-energy entry, a function of the arrangement y. 𝒰′(T): its derivative at x(T), a linear map on lists. Pi.single a w: the list that is w at part a and zero at every other part. ∇_a𝒰: the vector with ∇_a𝒰·w = 𝒰′(Pi.single a w). D²𝒰(h, h′): the change of 𝒰′(·)(h′) along the list h. H_ab: the block of second derivatives between parts a and b.
- w_a = F_a + ∇_a𝒰: the mismatch, what acts on part a minus what the present arrangement gives it.
- Γ = ∫ Σ_a F_a·v_a dT over the interval of a cycle: the work of what acts.

**What the file says less than its derivation** (the module text and the docstrings; each is said again in its section): `causal_response_cycle` covers the kernels that are finite sums of derivatives of finite measures with integrable densities, not D13's wider *tempered distributions of finite order with continuous Fourier transforms*, and states the cross half of M3 (ii) only: not the form of the own kernels where A ≡ 0 (the converse, R′'s form gives zero own blocks, is [`responseMatrix_own_zero_of_instant`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1425)); in its conjunct (iv), R′ enters through its consequence on A(Ω), the zero own blocks, and the step from R′ on the kernels to that consequence is that separate theorem; `momentum_every_time_local_balance` states T (a) for exchanges of bounded duration (its first sentence, for exchanges that never end, is not stated) of N parts with worldlines (T (a)'s continuous distribution of energy is not stated); the energy half of T (c) needs the hypothesis of a fixed rest amount for each part (`hrest`: D1 with SA-5, as `reviews\CHECK-ATONCE2.md` C-2 corrects T's step 5); `instrument_registers_at_once` says less than R2: the step from what acts to the relative motion of the parts is not stated.

---

## `cycle_amount_eq_mismatch_work`

Lean proof: [line 203](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L203)

**What it proves.** For every number n of parts, every real inner-product space E of places, every interval of moments between a and b (one period of a cycle, or any interval at whose ends the hypotheses hold), every motion x with velocities v, every list F of what acts on the parts (any law), every list G of what the agent supplies, every own energy ε of the parts and every potential-energy entry 𝒰 with its derivative 𝒰′(T) at the arrangement x(T): (1) the agent takes up −∫ Σ_a ⟪G_a, v_a⟫ dT = ∫ Σ_a (⟪F_a, v_a⟫ + 𝒰′(T)(Pi.single a v_a)) dT, the work of the mismatch w_a = F_a + ∇_a𝒰 (Theorem M1: L2 integrated); (2) that work equals Γ = ∫ Σ_a ⟪F_a, v_a⟫ dT, since the entry returns; (3) where every mismatch is zero at every moment of the interval (the at-once law), Γ = 0 (Theorem M2). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.2, M1 and M2, with `reviews\CHECK-ATONCE2.md`, C-23.

**What is under test.** None of Einstein's objects. The premise it touches, as a premise: a change of a body acts on the others only after the time light takes (𝔇), with an entry for the clocks and rulers that holds energy (his (8) and (8a), p. 846; IMPORT, comparison side, never a hypothesis here). This statement gives Γ = 0 on every cycle under the at-once law, for every law of what acts.

**Symbols.** As in the read-first section; a and b are the ends of the interval, in either order (the Lean's `Set.uIcc a b`).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | At every T between a and b, 𝒰 has at the arrangement x(T) the derivative 𝒰′(T) | `hU` | H2 (HYPOTHESIS: 𝒰 one function of the places at the moment, with its derivative there) |
| G2 | For every part a and every T between a and b: dε_a/dT = ⟪F_a + G_a, v_a⟫ | `hwork` | A4 (IMPORT), with the agent's force |
| G3 | For every part a and every T between a and b, x_a has the velocity v_a(T) | `hx` | mathematics |
| G4 | x_a(b) = x_a(a) for every part a: the arrangement at the end is the arrangement at the start | `hxper` | the cycle (D12, DEFINITION) |
| G5 | ε_a(b) = ε_a(a) for every part a: each part's own energy at the end is its energy at the start | `hεper` | HYPOTHESIS (C-23). It holds over a period of a periodic motion, where the velocities return as well, for each part's own energy fixed by its velocity: special relativity at a place with a fixed rest amount (SA-5, IMPORT reduced) and D1. Over any other interval it is met only where the own energies return. Without it the statement is false: one part, x = sin T, F = 0, G = cos T, ε = T/2 + sin(2T)/4, 𝒰 = 0 gives −∫G·v = −π and ∫F·v = 0 |
| G6 | ⟪F_a, v_a⟫, ⟪G_a, v_a⟫ and 𝒰′(T)(Pi.single a v_a) are integrable between a and b, for every part a | `hFi`, `hGi`, `hUi` | mathematics |

For conjunct (3):

| | Statement | In the Lean | Label |
|---|---|---|---|
| G7 | ⟪F_a(T), y⟫ + 𝒰′(T)(Pi.single a y) = 0 for every T between a and b, every part a and every direction y: every mismatch is zero | the antecedent of conjunct (3) | the at-once law (AG Corollary A1); examined, not assumed |

The number of parts, E, the law, the motion and 𝒰 are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. *Each part's own energy returns.* For each part a, ⟪F_a + G_a, v_a⟫ is integrable (G6, the sum of two integrable functions). The fundamental theorem of calculus (Mathlib's `intervalIntegral.integral_eq_sub_of_hasDerivAt`) with G2 gives &nbsp; ∫ₐᵇ ⟪F_a + G_a, v_a⟫ dT = ε_a(b) − ε_a(a) = 0 &nbsp; by G5.
2. *The entry returns.* The list of velocities is the derivative of the arrangement (G3), and by G1 and the derivative of the composite function, T ↦ 𝒰(x(T)) has the derivative 𝒰′(T)(v(T)) = Σ_a 𝒰′(T)(Pi.single a v_a(T)), since v(T) = Σ_a Pi.single a v_a(T) and 𝒰′(T) is linear. The fundamental theorem of calculus, with G6 for the integrability, gives &nbsp; ∫ₐᵇ Σ_a 𝒰′(T)(Pi.single a v_a) dT = 𝒰(x(b)) − 𝒰(x(a)) = 0 &nbsp; by G4: ∮ d𝒰 = 0.
3. *Conjunct (2).* The integral of a sum is the sum of the integrals (G6): &nbsp; ∫ₐᵇ Σ_a (⟪F_a, v_a⟫ + 𝒰′(T)(Pi.single a v_a)) dT = ∫ₐᵇ Σ_a ⟪F_a, v_a⟫ dT + 0 = Γ, by step 2.
4. *Conjunct (1).* Summing step 1 over the parts: &nbsp; Γ + ∫ₐᵇ Σ_a ⟪G_a, v_a⟫ dT = 0, so −∫ₐᵇ Σ_a ⟪G_a, v_a⟫ dT = Γ, which is the work of the mismatch by step 3.
5. *Conjunct (3).* With G7 at y = v_a(T), every term of the integrand on the left of step 3 is zero at every moment of the interval, so its integral is zero, and Γ = 0 by step 3.

The rate form of conjuncts (1) and (2) is L2, [`energy_rate_eq_mismatch_power`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L216) ([the physics proof](../General/AtOnce.md#energy_rate_eq_mismatch_power)): the amount held by the bodies with the entry changes at the power of the mismatch. This theorem is its cycle form; its proof integrates directly and does not call L2.

**Result.** For every n, E, a, b, x, v, F, G, ε, 𝒰 and 𝒰′ with G1 to G6: &nbsp; −∫ₐᵇ Σ_a ⟪G_a, v_a⟫ dT = ∫ₐᵇ Σ_a (⟪F_a, v_a⟫ + 𝒰′(T)(Pi.single a v_a)) dT; &nbsp; ∫ₐᵇ Σ_a (⟪F_a, v_a⟫ + 𝒰′(T)(Pi.single a v_a)) dT = ∫ₐᵇ Σ_a ⟪F_a, v_a⟫ dT; &nbsp; and with G7, ∫ₐᵇ Σ_a ⟪F_a, v_a⟫ dT = 0. ∎

**What it means.** Over any cycle at whose ends the arrangement and each part's own energy are as they were, the agent takes up exactly Γ, the work of what acts, which is the work of the mismatch; under the at-once law it takes up nothing, for every law of what acts. With the hypotheses that only the bodies, the agent among them, and light hold energy (H1, HYPOTHESIS) and that no light is sent or taken up over the cycle (H5, UNTRACED), Γ is the change of the total amount over the cycle, so A3.1 holds over cycles only where Γ = 0 for every cycle.

**The premise of general relativity this touches.** Stated as a premise: a change of a body acts on the others only after the time light takes between them, and the clocks and rulers hold an entry of energy (his (8) and (8a) of 25 November 1915, p. 846). *Bridge, its domain:* with H1 and H5, the total amount after a cycle is what it was before exactly when Γ = 0 on that cycle (conjuncts (1) and (2)); on every cycle with Γ = 0 a law of the premise and A3.1 agree. *Extension:* the conservation laws give Γ = 0 on every cycle, for every law of what acts, under the at-once law (conjunct (3)). With H1 and H5, a law with Γ ≠ 0 on a cycle changes the total amount by Γ in every period; without H1 such an entry takes up −Γ. The burden is on the premise wherever Γ ≠ 0.

**The observation that could decide.** None is named in this theorem's docstring; the file names one under [`instrument_registers_at_once`](#instrument_registers_at_once).

**What it does not show.** As the Lean file states it:
- That the output of the law is periodic on a periodic history (TI) is read, not a hypothesis of the identity: *the same Γ every period* is a reading.
- Over an interval that is not a period of a periodic motion, G5 is met only where the own energies return.
- Which laws have Γ ≠ 0: that is [`causal_response_cycle`](#causal_response_cycle) and [`instant_self_response_machine`](#instant_self_response_machine).

**How to calculate with it.**

```
INPUT  x_a(T), v_a(T)   the places and velocities of the parts over an interval [a, b] with x(b) = x(a)
       eps_a(T)         their own energies, with eps_a(b) = eps_a(a)
       F_a(T)           what acts on part a under the law examined
       G_a(T)           what the agent supplies to part a
       U(y), U'(y)      the potential-energy entry and its derivative

Gamma      := integral over [a, b] of  sum_a F_a . v_a                    # the work of what acts
mismatch_a := F_a + grad_a U(x(T))
taken      := - integral over [a, b] of  sum_a G_a . v_a                  # what the agent takes up
# (1), (2): taken = integral of sum_a mismatch_a . v_a = Gamma
# (3): at once (every mismatch zero at every moment): Gamma = 0
# reading, with H1 and H5: the total amount after the cycle minus before = Gamma
```

---

## `momentum_rate_eq_mismatch_sum`

Lean proof: [line 321](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L321)

**What it proves.** For every number n of parts, every real inner-product space E of places, every motion x, every list of momenta p and of what acts F, and every potential-energy entry 𝒰 with its derivative 𝒰′(T) at the arrangement x(T): (i) the total momentum P = Σ_a p_a has the derivative Σ_a F_a at every moment; (ii) along every direction u, ⟪Σ_a F_a, u⟫ = Σ_a (⟪F_a, u⟫ + 𝒰′(T)(Pi.single a u)): the sum of what acts is the sum of the mismatches, since Σ_a ∇_a𝒰 = 0; (iii) where every mismatch is zero at every moment (the at-once law), P is the same at every moment. The derivation: `doc5\derive\ATONCE_GENERAL.md`, L2, its momentum line (Document 5, 3.2).

**What is under test.** None of Einstein's objects: it is the momentum line of an identity. The premise it touches, as a premise: an entry for the clocks and rulers holds momentum (his t^λ_σ of (8) and (8a), 25 November 1915, p. 846; IMPORT, comparison side, never a hypothesis here), so that the parts' momentum may change while a total is kept.

**Symbols.** As in the read-first section. (u, …, u): the list that is u at every part.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | At every T, 𝒰 has at the arrangement x(T) the derivative 𝒰′(T) | `hU` | H2 (HYPOTHESIS) |
| G2 | At every T, for every direction u and every number t: 𝒰(x(T) + t·(u, …, u)) = 𝒰(x(T)): the entry is unchanged by a common shift of every place | `hshift` | D2 (DEFINITION of a closed system; the form of the entry: it depends on the places relative to each other) |
| G3 | dp_a/dT = F_a at every T, for every part a | `hp` | A4 (IMPORT) |

For conjunct (iii):

| | Statement | In the Lean | Label |
|---|---|---|---|
| G4 | ⟪F_a(T), y⟫ + 𝒰′(T)(Pi.single a y) = 0 at every T, for every part a and every direction y | the antecedent of (iii) | the at-once law; examined, not assumed |

The number of parts, E, the law and the motion are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. *Conjunct (i).* The derivative of a finite sum is the sum of the derivatives: by G3, T ↦ Σ_a p_a(T) has the derivative Σ_a F_a(T) at every T.
2. *The shift identity* ([`shift_identity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L783), Proofs/General/AtOnce.lean; it is step 1 of the lemma [`no_coupling_no_action`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1126), [its physics proof](../General/AtOnce.md#no_coupling_no_action)). At x(T), with G1 and G2: the function t ↦ 𝒰(x(T) + t·(u, …, u)) is the same for every t, so its derivative in t at zero, 𝒰′(T)(u, …, u), is zero; and (u, …, u) = Σ_a Pi.single a u, so &nbsp; Σ_a 𝒰′(T)(Pi.single a u) = 0 &nbsp; for every direction u. In the local root this lemma is proved in every real inner-product space of places and calls no file that is not general.
3. *Conjunct (ii).* ⟪Σ_a F_a, u⟫ = Σ_a ⟪F_a, u⟫, and adding the zero of step 2: &nbsp; ⟪Σ_a F_a, u⟫ = Σ_a (⟪F_a, u⟫ + 𝒰′(T)(Pi.single a u)).
4. *Conjunct (iii).* With G4 at y = u, every term on the right of step 3 is zero: ⟪Σ_a F_a(T), u⟫ = 0 for every u. With u = Σ_a F_a(T), the vector Σ_a F_a(T) is zero, at every T. By step 1 the derivative of P is zero at every moment, so P is the same at every moment (Mathlib's `is_const_of_deriv_eq_zero`).

**Result.** For every n, E, x, p, F, 𝒰 and 𝒰′ with G1 to G3: &nbsp; dP/dT = Σ_a F_a at every T; &nbsp; ⟪Σ_a F_a(T), u⟫ = Σ_a (⟪F_a(T), u⟫ + 𝒰′(T)(Pi.single a u)) for every T and u; &nbsp; and with G4, P(T₁) = P(T₂) for every T₁ and T₂. ∎

**What it means.** The parts' total momentum changes at exactly the sum of the mismatches: the present arrangement gives the parts no total push. With the hypothesis that only bodies and light hold momentum (HOLD-P), the momentum is kept at every moment where that sum is zero, and so under the at-once law.

**The premise of general relativity this touches.** Stated as a premise: the clocks and rulers hold momentum of their own (his t^λ_σ of (8) and (8a), p. 846), so that the parts' momentum may change while a total is kept. *Bridge, its domain:* the parts' total momentum is the same at every moment exactly when the mismatches add to zero at every moment ((i) and (ii)). *Extension:* with HOLD-P the parts' momentum is the whole, and it is kept under the at-once law, for every law whose mismatches are all zero (iii). With HOLD-P, a law whose mismatches do not add to zero changes the total momentum; the burden is on the premise wherever they do not.

**The observation that could decide.** As in the file, under [`instrument_registers_at_once`](#instrument_registers_at_once).

**What it does not show.** As the Lean file states it:
- The hypotheses are asked at every moment. Between two changes, on an interval, the same is [`momentum_same_on_interval`](#momentum_same_on_interval).

**How to calculate with it.**

```
INPUT  p_a(T), F_a(T)   the momenta of the parts and what acts on them
       U, U'(T)         the entry, unchanged by a common shift, and its derivative at x(T)

dP/dT        := sum_a F_a                                     # (i)
sum of what acts, along u:  sum_a (F_a . u + U'(T)(single a u))  # (ii): the sum of the mismatches
at once (every mismatch zero):  sum_a F_a = 0,  P the same at every moment   # (iii)
```

---

## `momentum_same_on_interval`

Lean proof: [line 365](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L365)

**What it proves.** For every number n of parts, every real inner-product space E, every interval of moments [T₁, T₂], every motion x, momenta p, what acts F and entry 𝒰 with its derivative 𝒰′(T) at x(T) for T in the interval: with the hypotheses below on the interval and every mismatch zero there, P(T) = P(T₁) at every moment T of [T₁, T₂]. No hypothesis is asked at a moment outside the interval, so a change at either end is allowed. The derivation: `doc5\derive\ATONCE_GENERAL.md`, L2, its momentum line, *between changes* (Document 5, 3.2 (ii) and (v)).

**What is under test.** None of Einstein's objects. The premise it touches: as [`momentum_rate_eq_mismatch_sum`](#momentum_rate_eq_mismatch_sum).

**Symbols.** As in the section above.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | At every T of [T₁, T₂], 𝒰 has at x(T) the derivative 𝒰′(T) | `hU` | H2 (HYPOTHESIS) |
| G2 | At every T of [T₁, T₂], for every u and t: 𝒰(x(T) + t·(u, …, u)) = 𝒰(x(T)) | `hshift` | D2 (DEFINITION of a closed system) |
| G3 | For every part a and every T of [T₁, T₂]: p_a has the derivative F_a(T) within the interval | `hp` | A4 (IMPORT) |
| G4 | At every T of [T₁, T₂], ⟪F_a(T), y⟫ + 𝒰′(T)(Pi.single a y) = 0 for every part a and every direction y | `hm` | the at-once law |

No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. Steps 2 to 4 of the section above, at each moment of the interval (G1, G2, G4, with [`shift_identity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L783)): &nbsp; Σ_a F_a(T) = 0 &nbsp; at every T of [T₁, T₂].
2. By G3, P has within the interval the derivative Σ_a F_a = 0 at every T of it; so P is continuous on [T₁, T₂] and has the derivative zero from the right at every T of [T₁, T₂). A function with these two properties is the same at every moment of the interval (Mathlib's `constant_of_has_deriv_right_zero`): P(T) = P(T₁).

**Result.** For every n, E, T₁, T₂, x, p, F, 𝒰 and 𝒰′ with G1 to G4: P(T) = P(T₁) for every T in [T₁, T₂]. ∎

**What it means.** Between two changes, on any interval on which every mismatch is zero, the total momentum of the parts is the same at every moment; the moments of the changes themselves may be the ends.

**The premise of general relativity this touches.** As in the section above: with HOLD-P, the parts' momentum is the whole, and it is kept between changes under the at-once law.

**What it does not show.** As the Lean file states it: nothing about a moment outside [T₁, T₂].

**How to calculate with it.**

```
INPUT  [T1, T2]  an interval between changes on which every mismatch is zero
P(T) := sum_a p_a(T) = P(T1)   for every T in [T1, T2]
```

---

## `instrument_registers_at_once`

Lean proof: [line 449](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L449)

**What it proves.** For every number n of parts, every real inner-product space E, every 𝒰 with a second derivative at the arrangement x^α(T₀), every two histories x^α (without the change) and x^β (with it) that are at the same places at T₀ and whose velocities just after T₀ are v₀ and v₀ + u, every two parts a and c (of the instrument), every two numbers ε_a, ε_c (their energies at T₀) and every direction e, with what acts on each part given by the at-once law, −∇_a𝒰 of the arrangement at the moment: (1) what acts on a along e, in β minus in α, has at T₀ the one-sided derivative −D²𝒰(x(T₀))(u, Pi.single a e), which is −Σ_b H_ab u_b·e (R1); (2) the force of a holder that keeps a on a platform changes at the opposite rate (C-12); (3) if D²𝒰(u, Pi.single a e)/ε_a ≠ D²𝒰(u, Pi.single c e)/ε_c (the two parts acted on unequally per unit of each part's energy), then at every moment of an interval just after T₀ the changes of what acts on a and on c, per unit of energy, differ (C-11: *if*). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.3, R1 and R2, with `reviews\CHECK-ATONCE2.md`, C-11 and C-12.

**What is under test.** None of Einstein's objects. The premise it touches, as a premise: a change of a body acts on the others only after the time light takes (𝔇; IMPORT, comparison side, never a hypothesis here). Under every delayed law with the premise U, what acts on a part outside the changing body is the same in β and α until the light-time has passed (Lemma W): that is the premise's claim, not ours, and not a conjunct here.

**Symbols.** As in the read-first section. T₀: the moment of the change; u: its outcome, the list by which the velocities just after T₀ differ, on the parts of the changing body. Δ_a(T) = 𝒰′(x^β(T))(Pi.single a e) − 𝒰′(x^α(T))(Pi.single a e): the change, β minus α, of the force a holder exerts on a along e; what acts on a, under the at-once law, changes by −Δ_a(T).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | 𝒰′ is differentiable at x^α(T₀) | `hU2` | H2 with two continuous derivatives (HYPOTHESIS) |
| G2 | x^β(T₀) = x^α(T₀) | `hplace` | D7 (DEFINITION: the places do not jump at a change) |
| G3 | x^α has at T₀ the derivative v₀ from the right, and x^β the derivative v₀ + u | `hxα`, `hxβ` | D7 with the outcome u of the change |
| G4 | What acts on part a along e is −𝒰′(x(T))(Pi.single a e) | not a hypothesis of the statement: the statement is written with this expression in the place of what acts | the at-once law: AG Theorem A with Corollary A1 on its hypotheses (H1 and H2, HYPOTHESES; H5 and V0, UNTRACED; H4, HYPOTHESIS; COL, the Collapse's changes), or the at-once law taken as the law |
| G5 | For conjunct (3): D²𝒰(x^α(T₀))(u, Pi.single a e)/ε_a ≠ D²𝒰(x^α(T₀))(u, Pi.single c e)/ε_c | the antecedent of (3) | the case examined (C-11: *if*) |

The parts a and c, the numbers ε_a, ε_c and the direction e are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. *The coupling* ([`coupling_eq_mixed_deriv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L680), [its physics proof](../General/AtOnce.md#coupling_eq_mixed_deriv)), with G1 to G3 and the list Pi.single a e: &nbsp; Δ_a has at T₀ the derivative from the right D²𝒰(x^α(T₀))(u, Pi.single a e). This is conjunct (2): the holder's force changes at this rate.
2. *Conjunct (1).* What acts on a changes by −Δ_a (G4), so at the opposite rate, −D²𝒰(x^α(T₀))(u, Pi.single a e). Writing u = Σ_b Pi.single b u_b and the blocks H_ab, this is −Σ_b H_ab u_b·e.
3. *Conjunct (3).* Let φ(T) = Δ_a(T)/ε_a − Δ_c(T)/ε_c. By G2, φ(T₀) = 0; by step 1 for a and for c, φ has at T₀ the derivative from the right D²𝒰(u, Pi.single a e)/ε_a − D²𝒰(u, Pi.single c e)/ε_c, which is not zero by G5. A step of mathematics, [`ne_zero_after_of_deriv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L401): a function that is zero at T₀ with a nonzero derivative from the right is not zero at every moment of some interval just after T₀ (its difference quotient tends to the derivative). So Δ_a(T)/ε_a ≠ Δ_c(T)/ε_c at every moment of an interval just after T₀.

**Result.** For every n, E, 𝒰, x^α, x^β, T₀, v₀, u, a, c, ε_a, ε_c and e with G1 to G3: &nbsp; −Δ_a has at T₀ the derivative from the right −D²𝒰(x^α(T₀))(u, Pi.single a e); &nbsp; Δ_a has the derivative from the right D²𝒰(x^α(T₀))(u, Pi.single a e); &nbsp; and with G5, Δ_a(T)/ε_a ≠ Δ_c(T)/ε_c at every moment T of an interval just after T₀. ∎

**What it means.** Under the at-once law, what acts on each part of an instrument changes from the moment of a distant change, at the rate −Σ_b H_ab u_b, and the holder's force at the opposite rate. Where two parts are acted on unequally per unit of each part's energy, they are acted on unequally, per unit of energy, at every moment just after it: there is something for an instrument to register from that moment.

**The premise of general relativity this touches.** *The premise, in its own terms:* what acts on a part outside the changing body is the same with and without the change until the light-time has passed (Lemma W, the premise under test with U; not a conjunct here). *What this statement adds:* the change of what acts from the moment of the change under the at-once law, at the rate −Σ_b H_ab u_b·e (conjuncts (1) and (2)). No reduction of the one to the other is stated here; the observation below decides between them, and the burden is on the premise.

**The observation that could decide.** When an instrument registers such a change, relative to the light-time: from the moment of the change (the at-once law) or only after the light-time (the premise under test). None is on file.

**What it does not show.** As the Lean file states it:
- It says less than R2: the step from what acts to the relative motion of the parts (their accelerations under special relativity at a place, SA-5, IMPORT reduced, and the third derivative of their relative places, C-11) is not stated here.
- Under every delayed law, what acts on a part in β minus α is zero on the window (T₀, T₀ + τ) (Lemma W): not a conjunct here.

**How to calculate with it.**

```
INPUT  U, its second derivatives H_ab at the arrangement at T0
       u_b              the outcome of the change: the jump of the velocities of the changing body's parts
       a, c, e          two parts of the instrument and a direction; eps_a, eps_c their energies at T0

rate of what acts on a along e, at T0:     - sum_b (H_ab u_b) . e         # (1)
rate of the holder's force on a along e:   + sum_b (H_ab u_b) . e         # (2)
if  (sum_b H_ab u_b . e)/eps_a  differs from  (sum_b H_cb u_b . e)/eps_c:
    the changes per unit of energy differ at every moment just after T0  # (3)
```

---

## `instant_self_response_machine`

Lean proof: [line 550](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L550)

**What it proves.** For every finite set ι of parts, every complex inner-product space E of amplitudes and every matrix of blocks A (the Hermitian part A(Ω) of the response at one frequency) with ⟪A_ab x, y⟫ = ⟪x, A_ba y⟫, every part's own block zero and some block not zero: there is an amplitude list X with Re(X^H A X) > 0 and one with Re(X^H A X) < 0 (Theorem M4 (a)). With M3 (i), [`causal_response_cycle`](#causal_response_cycle), its conjunct (iv), the cycle δx = ε Re(X e^(iΩT)) then has, for every small enough size ε, Γ > 0: the agent gains in every period, and with H1 the total amount grows (the author's machine). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.2, M4 (a).

**What is under test.** None of Einstein's objects; mathematics on the matrix. The premise it touches, as a premise: a change of a body acts on the others only after the time light takes (𝔇), here in the form of a linear response (LR, TI: UNTRACED restrictions of the class examined), with an entry for the clocks and rulers that holds energy (his (8) and (8a), IMPORT, comparison side).

**Symbols.** X: a list of complex amplitudes, X_a in E for each part (ℂ³ for three distance coordinates). X^H A X = Σ_a Σ_b ⟪X_a, A_ab X_b⟫, the work form (definition [`workForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L504)).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | ⟪A_ab x, y⟫ = ⟪x, A_ba y⟫ for every a, b, x, y | `hH` | A(Ω) is Hermitian by its definition, (K̂ − K̂^H)/(2i) (mathematics) |
| G2 | A_aa = 0 for every part a | `hdiag` | R′ (UNTRACED): each part's own response at once, doing no work over a cycle |
| G3 | A_ab ≠ 0 for some a and b | `hne` | some part responds to the motion of another |

The set of parts, E and the matrix are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. Take a, b with A_ab ≠ 0 (G3). Then a ≠ b, since A_aa = 0 (G2).
2. A_ab is not the zero map, so there is y with z = A_ab y ≠ 0.
3. For a real number s, take X = Pi.single a (s z) + Pi.single b y. By the steps [`workForm_two`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L520) and [`sum_single_single`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L508) (the work form on a list with two nonzero entries): &nbsp; X^H A X = ⟪sz, A_aa sz⟫ + ⟪sz, A_ab y⟫ + ⟪y, A_ba sz⟫ + ⟪y, A_bb y⟫.
4. The first and last terms are zero (G2). The second is s⟪z, z⟫. By G1, the third is ⟪A_ab y, sz⟫ = s⟪z, z⟫. With [`re_inner_self_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L497) (Re⟪z, z⟫ = ‖z‖²): &nbsp; Re(X^H A X) = 2s‖z‖².
5. ‖z‖² > 0. With s = 1 the real part is positive; with s = −1 it is negative.

**Result.** For every finite ι, every complex inner-product space E and every A with G1 to G3: there is X with Re(X^H A X) > 0, and there is X with Re(X^H A X) < 0. ∎

**What it means.** Where each part's own response is at once and some part responds to the motion of another, the Hermitian part of the response takes both signs: some cycle's amplitudes make the agent gain and others make it lose.

**The premise of general relativity this touches.** Stated as a premise: a change of a body acts on the others only after the light-time, with an entry for the clocks and rulers that holds energy. *Bridge, its domain:* as in [`causal_response_cycle`](#causal_response_cycle): within that class a law gives Γ = 0 on every small cycle only if no part responds through its kernels to the motion of another. *Extension:* with M3 (i) and H1, every such law with each part's own response at once and some cross response has a cycle that creates energy; without H1 the entry falls by Γ every period. The burden is on the premise.

**The observation that could decide.** As in the file, under [`instrument_registers_at_once`](#instrument_registers_at_once).

**What it does not show.** As the Lean file states it: it is mathematics on the matrix; the step from a kernel to its A(Ω) and to the work per period, π X^H A(Ω) X, is M3 (i), in [`causal_response_cycle`](#causal_response_cycle), conjuncts (i) and (i′).

**How to calculate with it.**

```
INPUT  A    the Hermitian part of the response at one frequency, own blocks zero
find a, b, y with z := A_ab y not zero
X_plus  := single a ( z) + single b y      # Re(X^H A X) = +2 |z|^2
X_minus := single a (-z) + single b y      # Re(X^H A X) = -2 |z|^2
```

---

## `own_loss_small_cycles_lose`

Lean proof: [line 618](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L618)

**What it proves.** For every finite set ι of parts, every complex inner-product space E and every Hermitian matrix of blocks A whose own blocks are −γ_a times the identity with γ_a larger than the sum of the norms of the other blocks of its row: Re(X^H A X) < 0 for every X ≠ 0 (Theorem M4 (c), a class of countermodels, small cycles only). For the pure placement law with own friction (k_aa gains −g_a δ′; UNTRACED model choices), γ_a = g_aΩ and ‖A_ab‖ ≤ ‖H_ab‖Ωτ_ab, so g_a > Σ_{b≠a} ‖H_ab‖τ_ab gives the dominance at every Ω > 0 (here g_a is the friction coefficient; the Lean's `g a` is γ_a). With M3 (i) ([`causal_response_cycle`](#causal_response_cycle) (i′): a negative limit of Γ(ε)/ε²), every small cycle then has Γ < 0. The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.2, M4 (c), with `reviews\CHECK-ATONCE2.md`, C-5 and C-6.

**What is under test.** None of Einstein's objects; mathematics on the matrix. The premise it touches is that of [`instant_self_response_machine`](#instant_self_response_machine): 𝔇 with his entry, comparison side.

**Symbols.** As in the section above; γ_a: the Lean's `g a`.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | ⟪A_ab x, y⟫ = ⟪x, A_ba y⟫ for every a, b, x, y | `hH` | Hermitian (mathematics) |
| G2 | A_aa x = −γ_a x for every part a and every x | `hdiag` | the class of countermodels (own loss) |
| G3 | Σ_{b≠a} ‖A_ab‖ < γ_a for every part a | `hdom` | the class of countermodels (the own loss dominates its row) |

The set of parts, E and the matrix are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. By G2: &nbsp; Re(X^H A X) = −Σ_a γ_a‖X_a‖² + Σ_{a≠b} Re⟪X_a, A_ab X_b⟫.
2. Each cross term: Re⟪X_a, A_ab X_b⟫ ≤ ‖A_ab‖‖X_a‖‖X_b‖ ≤ ‖A_ab‖(‖X_a‖² + ‖X_b‖²)/2 (the bound of the inner product, and 2pq ≤ p² + q²).
3. A step, [`norm_block_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L581): for blocks with G1, ‖A_ba‖ ≤ ‖A_ab‖. Exchanging the names in the second half of step 2: &nbsp; Σ_{a≠b} ‖A_ab‖‖X_b‖²/2 = Σ_{a≠b} ‖A_ba‖‖X_a‖²/2 ≤ Σ_{a≠b} ‖A_ab‖‖X_a‖²/2. So the cross terms add to at most Σ_a (Σ_{b≠a} ‖A_ab‖)‖X_a‖².
4. Re(X^H A X) ≤ Σ_a (Σ_{b≠a} ‖A_ab‖ − γ_a)‖X_a‖². Every coefficient is negative (G3), and some X_a ≠ 0 (X ≠ 0), so the sum is negative.

**Result.** For every finite ι, every E, every A with G1 and G2 and every γ with G3: Re(X^H A X) < 0 for every X ≠ 0. ∎

**What it means.** Where each part's own response loses enough, the response matrix is negative definite: every small cycle loses, and no small cycle creates energy. The amount is still not the same after each small cycle: it falls, and with H1 nothing holds the difference.

**The premise of general relativity this touches.** As in the section above: under these delayed laws (the premise under test, with own friction) the amount is still not the same after each small cycle (it falls, and with H1 nothing holds the difference), and no small cycle creates energy. These are the *delayed laws that lose* of a hostile reader.

**What it does not show.** As the Lean file states it:
- Small cycles only (C-6): whether a cycle of finite amplitude creates energy under such a law is not computed.
- The pure placement law with own friction is an UNTRACED model choice.

**How to calculate with it.**

```
INPUT  A    a Hermitian matrix of blocks, own blocks -gamma_a times the identity
check, for every part a:   sum over b != a of ||A_ab||  <  gamma_a
then  Re(X^H A X) <= sum_a ( sum_{b != a} ||A_ab|| - gamma_a ) |X_a|^2  < 0   for every X != 0
pure placement law with own friction:   gamma_a = g_a Omega,  ||A_ab|| <= ||H_ab|| Omega tau_ab
   so  g_a > sum_{b != a} ||H_ab|| tau_ab  gives the check at every Omega > 0
```

---

## `momentum_every_time_local_balance`

Lean proof: [line 783](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L783)

**What it proves.** For every finite set ι of parts, every finite-dimensional real inner-product space E of places (any number of distance coordinates), every continuous worldline x_a (no derivative and no bound on the speed is used) and every continuous K_a, ė_a of compact support (an exchange of bounded duration): (a) if (E_w) holds for every w of a nonempty open set W, the local balance holds; (b) if the local balance holds, (E_w) holds for every w of E; (c) for every C > 0, (E_w) for every w with ‖w‖ < 1/C (the linear times of the observers in uniform motion with velocity C²w below C, D9) holds exactly when the local balance does. So, for an exchange of bounded duration: (E_w) on an open set of w ⟺ LB ⟺ (E_w) for every w (Theorem T (a)). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.1, Theorem T (a), steps 1 to 3; `reviews\MATH_FOR_CODEX_1.md`, section 9, item 4.

**What is under test.** None of Einstein's objects. The premise it touches, as a premise: an entry beside the bodies that holds momentum (his t^λ_σ of (8) and (8a), 25 November 1915, p. 846: the denial of HOLD-P; IMPORT, comparison side, never a hypothesis here), and that no time is singled out (every observer in uniform motion writes the same law; CHECK-ATONCE2, C-16).

**Symbols.**
- K_a(t) = dp_a/dt and ė_a(t) = dε_a/dt: the rates of part a's own momentum and own energy in A's description (the Lean's `k a`, `e a`; D11).
- w: a vector of E; t_w = t − ⟪w, x⟫, the linear time of D9.
- (E_w) (definition [`RidgeBalance`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L723)): for every smooth φ of compact support, Σ_a ∫ φ(t − ⟪w, x_a(t)⟫)(K_a(t) − ė_a(t) w) dt = 0. By the change of variable σ = t − ⟪w, x_a(t)⟫ (D11, along worldlines with speed below C) it says that Π_w(σ) = Σ_a (p_a − wε_a) at the moment σ of t_w is the same at every moment of t_w; by D10 that is the sum the observer of t_w reads as its own momentum of the parts, up to a factor along w.
- LB, the local balance (definition [`LocalBalance`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L731)): ∂_tν_p + ∇ν_ε = 0 for ν_p = Σ_a K_a δ(x − x_a(t)) dt and ν_ε = Σ_a ė_a δ(x − x_a(t)) dt; that is, for every continuously differentiable Ψ of compact support on (moments) × (places) and every direction u: Σ_a ∫ (∂_tΨ(t, x_a(t))⟪K_a(t), u⟫ + ė_a(t) ∂_uΨ(t, x_a(t))) dt = 0.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | E is finite-dimensional | `[FiniteDimensional ℝ E]` | the class (mathematics) |
| G2 | Each worldline x_a is continuous | `hx` | DEFINITION of the class |
| G3 | Each K_a and each ė_a is continuous and of compact support | `hk`, `hks`, `he`, `hes` | DEFINITION of the class: an exchange of bounded duration |
| G4 | (E_w), for the w the conjunct names | `RidgeBalance` in each conjunct | the antecedent examined, never assumed of the world: A3.4's momentum clause (DEFINITION, axiom A3.4) applied in each time t_w, read with D10 (SA-5, IMPORT reduced) and HOLD-P (HYPOTHESIS), so that the parts' own momenta are the whole |

No law of what acts, no conservation law of energy and no H1 is used. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. *Conjunct (a)* is GL1.A, [`integral_fderiv_eq_zero_of_ridge_integrals_on_open`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL1_Fourier.lean#L544) (`Proofs/Math/GL1_Fourier.lean`, a library result of pure mathematics), applied to the worldlines and rates with G1 to G3.
2. *Conjunct (b)* is GL1.B, [`ridge_integrals_eq_zero_of_integral_fderiv_eq_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL1_Fourier.lean#L655), the converse for every w.
3. *Conjunct (c).* If (E_w) holds for every w with ‖w‖ < 1/C, it holds on the open ball of radius 1/C about 0, which is not empty (it holds 0, C > 0); step 1 gives LB. Conversely, LB gives (E_w) for every w by step 2, so for every w of the ball.

**Result.** For every finite ι, every finite-dimensional E and every x, K, ė with G2 and G3: (a) for every nonempty open W, ((E_w) for every w in W) ⟹ LB; (b) LB ⟹ (E_w) for every w in E; (c) for every C > 0, ((E_w) for every w with ‖w‖ < 1/C) ⟺ LB. ∎

**What it means.** For an exchange of bounded duration, the parts' own momenta are the same at every moment of every linear time of an open set exactly when the local balance holds, and then in every linear time. The words *at every moment* do not single out a time: either they hold in the times of an open set of observers and then in all, or they reduce to the local balance. With [`local_balance_no_exchange`](#local_balance_no_exchange) and [`periodic_every_time_no_exchange`](#periodic_every_time_no_exchange) it gives Corollary T1: where parts at distinct places exchange momentum, the set of linear times that keep their own momenta at every moment contains no open set, so *at every moment* must name its time.

**The premise of general relativity this touches.** Stated as a premise: an entry beside the bodies holds momentum (his t^λ_σ of (8) and (8a), p. 846), the denial of HOLD-P; and no time is singled out (every observer in uniform motion writes the same law; C-16). *Bridge, its domain:* for an exchange of bounded duration, the parts' own momenta are the same at every moment of the times of an open set of observers exactly when the local balance holds, and then in every linear time ((a) to (c)): there no time is singled out, as the premise says. Without HOLD-P (Corollary T2), an entry that takes up what the parts lose keeps the total in every time. *Extension:* with HOLD-P, where parts at distinct places exchange momentum, the set of linear times that keep their own momenta at every moment contains no open set (Corollary T1, with [`local_balance_no_exchange`](#local_balance_no_exchange) and [`periodic_every_time_no_exchange`](#periodic_every_time_no_exchange)), so *at every moment* must name its time.

**The observation that could decide.** As in the file, under [`instrument_registers_at_once`](#instrument_registers_at_once).

**What it does not show.** As the Lean file states it:
- The first sentence of T (a) (the identities with polynomials for an exchange that never ends) is not stated here; for exchanges that never end and are not periodic, what is not yet written is the supplement's section 9, item 2.
- T (a) is for every distribution of energy, N parts or a continuous one; this statement is for N parts with worldlines (the stub's case, and the case of T (b), T (c) and T1). A continuous distribution (measures ν_p, ν_ε that no finite set of worldlines carries) is not stated here: GL1.A and GL1.B are for finitely many curves.

It is wider than the stub: the worldlines need only be continuous, and (b) gives (E_w) for every w.

**How to calculate with it.**

```
INPUT  x_a(t)            the worldlines of the parts, continuous
       K_a(t), edot_a(t) the rates of their own momenta and own energies, zero outside a bounded time

for each w:  (E_w)  :=  for every smooth phi of compact support,
             sum_a integral of phi(t - <w, x_a(t)>) (K_a(t) - edot_a(t) w) dt = 0
LB           :=  for every Psi of compact support and every u,
             sum_a integral of ( d_t Psi(t, x_a(t)) <K_a(t), u> + edot_a(t) d_u Psi(t, x_a(t)) ) dt = 0
(E_w) on an open set of w   <=>   LB   <=>   (E_w) for every w
```

A member of the class: parts still at distinct places with K_a = 0 and ė_a = 0; every (E_w) and LB hold.

---

## `local_balance_no_exchange`

Lean proof: [line 855](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L855)

**What it proves.** For every finite set ι of parts, every finite-dimensional real inner-product space E of places with two or more distance coordinates, every part a whose worldline is continuously differentiable, with continuous K_a and ė_a, and every open set N of (moments) × (places) that holds part a's worldline and no point of another part's: if the local balance of all the parts holds for every Ψ carried by N, then K_a and ė_a are zero at every moment: part a's own momentum and own energy do not change (Theorem T (b)). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.1, Theorem T (b), step 4; `reviews\MATH_FOR_CODEX_1.md`, section 9, item 5.

**What is under test.** None of Einstein's objects. The premise it touches is that of [`momentum_every_time_local_balance`](#momentum_every_time_local_balance): HOLD-P denied by his entry; no time singled out.

**Symbols.** As in the section above; p_a, part a's own momentum; v_a = dx_a/dt.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | E is finite-dimensional, of dimension two or more | `[FiniteDimensional ℝ E]`, `hE` | DEFINITION of the class: with one distance coordinate the identity K v = ė is the work law itself and gives nothing |
| G2 | x_a is continuously differentiable; K_a and ė_a are continuous | `hxa`, `hka`, `hea` | the class (mathematics) |
| G3 | N is open, holds (t, x_a(t)) for every t, and holds no (t, x_b(t)) for b ≠ a | `hN`, `hxN`, `hothers` | the parts are at distinct places (D1, DEFINITION) and the others stay at a positive distance; no regularity of the other worldlines is used |
| G4 | LB of all the parts for every continuously differentiable Ψ of compact support carried by N, and every u | `hbal` | LB near the worldline of a: the conclusion of [`momentum_every_time_local_balance`](#momentum_every_time_local_balance) read near one part |
| G5 | K_a = dp_a/dt at every t | `hp` | D11 (DEFINITION of K_a) |
| G6 | Where a's velocity is zero, its own momentum is zero | `hpv` | special relativity at a place, p = μγv with μ > 0 (SA-5, IMPORT reduced; only this consequence is used) |

No law of what acts, no conservation law of energy and no H1 is used. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. *Near one part.* A step, [`balance_near_one_part`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L806): for Ψ carried by N, the derivative of Ψ is zero off its closed support, so at every point of another part's worldline (G3); the sum over the parts in G4 is part a's term alone. So, for every such Ψ and every u: &nbsp; ∫ (∂_tΨ(t, x_a(t))⟪K_a(t), u⟫ + ė_a(t) ∂_uΨ(t, x_a(t))) dt = 0.
2. GL2.2, [`curve_identities_of_integral_fderiv_eq_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL2_Curves.lean#L167) (`Proofs/Math/GL2_Curves.lean`, a library result), with G2, G3 and step 1: &nbsp; ⟪K_a(t), u⟫⟪v_a(t), v⟫ = ė_a(t)⟪u, v⟫ &nbsp; at every moment and for all u, v, and K_a is the same at every moment.
3. GL2.4, [`eq_zero_of_inner_mul_inner_eq_smul_inner`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL2_Curves.lean#L282), with E of dimension two or more (G1): at each moment, ė_a(t) = 0, and K_a(t) = 0 or v_a(t) = 0.
4. *The physical step.* If the constant K_a were not zero, step 3 would give v_a = 0 at every moment, so p_a = 0 at every moment (G6), so K_a = dp_a/dt = 0 (G5), against the supposition. So K_a = 0 at every moment, and ė_a = 0 at every moment by step 3.

**Result.** For every finite ι, every E with G1, and every x, K, p, ė, a and N with G2 to G6: K_a = 0 and ė_a = 0 at every moment. ∎

**What it means.** Wherever the local balance holds near the worldline of a part that stands apart from the others, that part neither gains nor loses own momentum or own energy at any moment. With [`momentum_every_time_local_balance`](#momentum_every_time_local_balance): parts at distinct places that exchange momentum cannot keep their own momenta at every moment of the times of an open set of observers.

**The premise of general relativity this touches.** As in the section above: with HOLD-P denied, an entry beside the bodies holds the momentum the parts exchange.

**What it does not show.** As the Lean file states it: as the stub, the conclusion of GL-1 near one part; nothing weaker than its derivation (LEAN-W5's hand-back, section 4, item 4).

**How to calculate with it.**

```
INPUT  a part a apart from the others, its worldline continuously differentiable
if LB holds near a's worldline (two or more distance coordinates):
    K_a = 0 and edot_a = 0 at every moment
```

A member of the class: parts still at distinct places with K = ė = 0, p = 0, and N the places at which no other part stands.

---

## `periodic_every_time_no_momentum_exchange`

Lean proof: [line 918](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L918)

**What it proves.** For every finite set ι of parts, every finite-dimensional real inner-product space E of places with two or more distance coordinates, every period P > 0, continuously differentiable worldlines with period P at distinct places at every moment, continuous K_a, ė_a with period P, and every nonempty open set W of w with (E_w) for every w of W: K_a is zero at every moment for every part, given K_a = dp_a/dt and that a part whose velocity is zero has zero own momentum (the momentum half of Theorem T (c), SA-5 alone). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.1, Theorem T (c), step 5, with `reviews\CHECK-ATONCE2.md`, C-1; `reviews\MATH_FOR_CODEX_1.md`, section 9, item 1.

**What is under test.** None of Einstein's objects. The premise it touches is that of [`momentum_every_time_local_balance`](#momentum_every_time_local_balance).

**Symbols.** As in the sections above.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | E is finite-dimensional, of dimension two or more | `[FiniteDimensional ℝ E]`, `hE` | C-1: with one, an orbit is an interval of nonzero length |
| G2 | P > 0; each x_a is continuously differentiable with period P | `hP`, `hx`, `hxP` | DEFINITION of the periodic class |
| G3 | x_a(t) ≠ x_b(t) for a ≠ b, at every t | `hdist` | D1 (DEFINITION) |
| G4 | K_a, ė_a continuous with period P | `hk`, `hkP`, `he`, `heP` | DEFINITION of the periodic class |
| G5 | W open and not empty; (E_w) for every w of W | `hW`, `hWne`, `hridge` | the antecedent examined, as in [`momentum_every_time_local_balance`](#momentum_every_time_local_balance) |
| G6 | K_a = dp_a/dt at every t | `hp` | D11 (DEFINITION) |
| G7 | Where a part's velocity is zero its own momentum is zero | `hpv` | SA-5 (IMPORT reduced) |

No law of what acts, no conservation law of energy and no H1 is used. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. Suppose K_a(t₁) ≠ 0 for some part a and moment t₁; take u = K_a(t₁), so ⟪K_a(t₁), u⟫ ≠ 0.
2. GL3.F, [`periodic_ridge_integrals_stationary`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL3_Periodic.lean#L824) (`Proofs/Math/GL3_Periodic.lean`, a library result), with G1 to G5: some part b stands at the place x_a(t₁) on an open interval of moments (r, s), with ⟪K_b(t), u⟫ = ⟪K_a(t₁), u⟫ ≠ 0 there.
3. *The physical step.* On (r, s) part b's velocity is zero, so its own momentum is zero there (G7), so K_b = dp_b/dt = 0 there (G6); at the middle of (r, s), ⟪K_b, u⟫ = 0, against step 2. So K_a = 0 at every moment, for every part.

**Result.** For every finite ι, every E with G1, and every P, x, K, p, ė and W with G2 to G7: K_a = 0 at every moment, for every part a. ∎

**What it means.** For parts in periodic motion at distinct places, if the parts' own momenta are the same at every moment of the times of an open set of observers, no part's own momentum changes at any moment: bodies that turn about each other exchange no momentum in those times. So, where they do exchange it, *at every moment* must name its time (Corollary T1 for periodic motions).

**The premise of general relativity this touches.** As in [`momentum_every_time_local_balance`](#momentum_every_time_local_balance).

**What it does not show.** As the Lean file states it: the energy half of T (c) is [`periodic_every_time_no_exchange`](#periodic_every_time_no_exchange), with a hypothesis this half does not use.

**How to calculate with it.**

```
INPUT  periodic worldlines at distinct places, two or more distance coordinates
if (E_w) holds for every w of a nonempty open set:   K_a = 0 at every moment, for every part
```

A member of the class: parts still at distinct places with K = ė = 0 and p = 0, any period, W any nonempty open set.

---

## `periodic_every_time_no_exchange`

Lean proof: [line 983](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L983)

**What it proves.** Everything of [`periodic_every_time_no_momentum_exchange`](#periodic_every_time_no_momentum_exchange), and in addition, for the own energies ε_a in A's description with ė_a = dε_a/dt and each part's own energy fixed by its own momentum: K_a and ė_a are zero at every moment for every part (Theorem T (c), whole, with the energy half on the hypothesis of a fixed rest amount for each part). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.1, Theorem T (c), step 5, as corrected by `reviews\CHECK-ATONCE2.md`, C-1 and C-2; `reviews\MATH_FOR_CODEX_1.md`, section 9, item 1.

**What is under test.** None of Einstein's objects. The premise it touches: as [`momentum_every_time_local_balance`](#momentum_every_time_local_balance).

**Symbols.** As in the sections above; ε_a, part a's own energy.

**Given.** G1 to G7 of the section above, and:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G8 | ė_a = dε_a/dt at every t | `hε` | D11 (DEFINITION of ė_a) |
| G9 | For each part a there is a function Φ_a with ε_a(t) = Φ_a(p_a(t)) at every t: each part's own energy is fixed by its own momentum | `hrest` | a fixed rest amount for each part (DEFINITION, as Document 5's page names it for exactly this step, `doc5\parts\p05c_s3.html`, the premise table), with special relativity at a place (SA-5, IMPORT reduced: ε_a² = ‖p_a‖²C² + μ_a²C⁴ with μ_a fixed is one such Φ_a). T's list names D1 (each part with its rest amount μ_a) and SA-5, but its step 5 did not use them for this half (`reviews\MATH_FOR_CODEX_1.md`, section 9, item 1); `reviews\CHECK-ATONCE2.md` C-2 corrects the step with exactly these, and `hrest` is their consequence, stated on ε_a; no conservation law of energy is used, as T says. Without it the energy half is false: two parts still at distinct places with K = 0 and ė₁ = −ė₂ ≠ 0 meet (E_w) for every w |

No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. [`periodic_every_time_no_momentum_exchange`](#periodic_every_time_no_momentum_exchange) with G1 to G7: K_a = 0 at every moment, for every part.
2. *The step.* With K_a ≡ 0, p_a has the derivative zero everywhere (G6), so p_a is the same at every moment (Mathlib's `is_const_of_deriv_eq_zero`). By G9, ε_a = Φ_a(p_a) is then the same at every moment, and by G8 ė_a = 0.

**Result.** For every finite ι, every E with G1, and every P, x, K, p, ė, ε and W with G2 to G9: K_a = 0 and ė_a = 0 at every moment, for every part a. ∎

**What it means.** For parts in periodic motion at distinct places, if the parts' own momenta are the same at every moment of the times of an open set of observers, then, with a fixed rest amount for each part, no part's own momentum or own energy changes at any moment.

**The premise of general relativity this touches.** As in [`momentum_every_time_local_balance`](#momentum_every_time_local_balance).

**What it does not show.** As the Lean file states it:
- The energy half needs the hypothesis of a fixed rest amount for each part (G9, `hrest`: D1 with SA-5, as C-2 corrects T's step 5). The momentum half does not use it.
- A4 (dε/dT = F·v, IMPORT) in its place would give the energy half too, through the part standing still of GL3.F; it is not used here.

**How to calculate with it.**

```
INPUT  as the momentum half, and eps_a = Phi_a(p_a) for each part (a fixed rest amount)
K_a = 0  =>  p_a the same at every moment  =>  eps_a the same at every moment  =>  edot_a = 0
```

A member of the class: as the momentum half, with ε_a and Φ_a constant.

---

## `causal_response_cycle`

Lean proof: [line 1220](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1220)

The author (3 December 2026): "We need to prove this rigorously with the worked example showing the gaussian field between two surfaces would NOT be time invariant, and we could create a machine that spontaneously creates energy."

**What it proves.** For every finite set ι of parts and every finite set d of coordinates (an orthonormal basis of the places; three distance coordinates are one instance), every law of what acts on the cycles about a still arrangement, with a linear response whose kernels are finite sums of derivatives of finite measures with integrable densities, a remainder small against the size of the cycle, and what part b does acting on part a ≠ b only after τ_ab > 0 (the premise under test): (o) the velocity of the cycle is the derivative of its displacement; (i) the work per period of the linear part on the cycle of size one is exactly π Re(X^H A(Ω) X), A(Ω) = (K̂(Ω) − K̂(Ω)^H)/(2i); (i′) for every cycle, Γ(ε)/ε² → π Re(X^H A(Ω) X) as ε → 0, ε ≠ 0; (ii) if A(Ω) has a zero entry between coordinates of two different parts at every Ω, their cross kernel is zero: its Fourier transform is zero at every frequency and it pairs to zero with every smooth function of compact support; (iii) if some cross kernel of two different parts is not zero, there are Ω > 0 and X with Re(X^H A(Ω) X) ≠ 0 and, for every start T₀ and every ε ≠ 0 in some neighbourhood of zero (∀ T₀, ∀ᶠ ε in 𝓝[≠] 0), the work Γ(ε) of the law over the period is not zero and has the sign of Re(X^H A(Ω) X); (iv) at every Ω > 0 at which every part's own block of A(Ω) is zero and A(Ω) ≠ 0, there is X with Re(X^H A(Ω) X) > 0 and, in the same order of quantifiers, Γ(ε) > 0 (Theorem M3 (i) to (iii), with M4 (a)). The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, 3.2, M3 (i) to (iii) and M4 (a); `reviews\MATH_FOR_CODEX_1.md`, sections 3, 8 and 9, item 2.

**What is under test.** None of Einstein's objects (not his test, not his one fixed number, not a solution). The premise it touches, as a premise: a change of a body acts on the others only after the time light takes (𝔇), with an entry for the clocks and rulers that holds energy (his (8) and (8a), 25 November 1915, p. 846: IMPORT, comparison side, never a hypothesis here). Its rows `hτ` and `hcausal` are that premise, the class examined.

**Symbols.**
- The index of the response is flattened: α = (a, i), a part and a coordinate of an orthonormal basis of the places (the Lean's `ι × d`).
- The cycle (definition [`cycleMotion`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1031)): δx_α(T) = ε Re(X_α e^(iΩT)), the displacement of coordinate α from the still arrangement, for a complex amplitude list X, a frequency Ω and a size ε; its velocity (definition [`cycleVelocity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1036)), ε Re(iΩ X_α e^(iΩT)).
- law(δx)_α(T): what acts on coordinate α at T for the displacement history δx. Γ(ε) (definition [`cycleWork`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1043)) = ∫ from T₀ to T₀ + 2π/Ω of Σ_α law(δx)_α(T)·v_α(T) dT: the work of the law over one period of the cycle; by [`cycle_amount_eq_mismatch_work`](#cycle_amount_eq_mismatch_work) (M1), what the agent takes up over the period.
- The kernels k_αβ = Σ_{j≤J} ∂^j(m_αβj ρ_αβj): ρ finite measures, m integrable densities, J any finite order. Their response (definition [`kernelResponse`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L31)): Σ_{j≤J} ∫ m_j(σ) f^(j)(T − σ) dρ_j(σ); their Fourier transform (definition [`kernelFT`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L36)) K̂(Ω) = Σ_j (iΩ)^j ∫ m_j(σ) e^(−iΩσ) dρ_j(σ); their pairing with a test function φ (definition [`kernelPairing`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L42)): Σ_j (−1)^j ∫ m_j φ^(j) dρ_j.
- A(Ω) (definition [`responseMatrix`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1051)): the Hermitian part (definition [`hermPart`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L46)) (K̂ − K̂^H)/(2i) of the matrix of the kernels' Fourier transforms. X^H A X = Σ_α Σ_β conj(X_α) A_αβ X_β.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | Each ρ_αβj is a finite measure; each m_αβj is integrable against it; J is any finite order | `[IsFiniteMeasure (ρ α β j)]`, `hm`, `J` | THE CLASS: every finite sum of derivatives of finite measures with integrable densities, at every finite order J (velocity terms are inside it, as derivatives). D13's wider wording, *tempered distributions of finite order with continuous Fourier transforms*, is NOT covered: a kernel that is no finite sum of derivatives of finite measures, for one a density that is not absolutely integrable but has a continuous Fourier transform, is outside it; for such a kernel the response to a sinusoid is not an absolutely convergent integral. This statement says less than D13 there |
| G2 | law(δx)_α(T) = F₀_α + Σ_β (k_αβ ∗ δx_β)(T) + rem(δx)_α(T) for every δx, α, T | `hLR` | LR, D13 (HYPOTHESIS, UNTRACED, a restriction of the class 𝔇 examined): what acts is the constant output F₀, plus the kernels' response, plus a remainder |
| G3 | For every X and every Ω > 0 there is η with η(ε) → 0 as ε → 0, ε ≠ 0, and \|rem(δx)_α(T)\| ≤ \|ε\| η(ε) on the cycle of size ε ≠ 0, for every α and T | `hrem` | LR (HYPOTHESIS, UNTRACED): D13's sup\|r\| / (sup\|δx\| + sup\|δẋ\|) → 0, read on the cycles of each X, Ω |
| G4 | rem on every cycle is integrable over every interval | `hrem_int` | mathematics |
| G5 | τ_ab > 0 for a ≠ b | `hτ` | 𝔇: the premise under test, comparison side, never a premise of ours |
| G6 | ρ_(a,i)(b,j)k gives no weight to the moments before τ_ab, for a ≠ b, every i, j, k | `hcausal` | 𝔇 for the derivative of the law: what part b does acts on part a only after τ_ab; the premise under test |

For (ii), (iii), (iv): the antecedents of each conjunct, as stated in the Result; in (iv), every part's own block of A(Ω) zero is R′ (D13: HYPOTHESIS, UNTRACED, each part's own response at once, doing no work over a cycle). The statement asks R′'s consequence on A(Ω), the zero own blocks; R′ on the kernels gives it, by the theorem of the next section, [`responseMatrix_own_zero_of_instant`](#responsematrix_own_zero_of_instant). For the pure placement law the instance shows it directly ([`two_surfaces_cycle`](../Instances/Machine.md#two_surfaces_cycle): sin(Ω·0) = 0).

The numbers of parts and of coordinates, the law, the kernels, the light-times, the cycle and Ω > 0 are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

*Part 0: conjunct (o).* A step, [`hasDerivAt_cycleMotion`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1057): the derivative of ε Re(X_α e^(iΩT)) is ε Re(iΩ X_α e^(iΩT)).

*Part 1: conjunct (i), the linear part exactly.*

1. GL5.3, [`period_integral_kernelResponse`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L180) (`Proofs/Math/GL5_Kernels.lean`, a library result), with G1, for Ω > 0: the integral over one period of Σ_α (Σ_β k_αβ ∗ δx_β)·v_α on the cycle of size one is π Re(X^H A(Ω) X). It rests on GL5.1, [`kernelResponse_re_mul_cexp`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L75) (the response of a kernel to a sinusoid is Re(K̂(Ω) X e^(iΩT))), and GL5.2, [`integral_re_mul_cexp_mul_re_mul_cexp`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L125) (the integral over a period of a product of two sinusoids of the same frequency).

*Part 2: conjunct (i′), the limit for every cycle.*

2. For X and Ω > 0, G3 gives η. GL5.7, [`period_integral_div_sq_tendsto`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L543), with G2 and G4: the constant output F₀ does no work over a period (the velocity integrates to zero over a period); the kernels' part on the cycle of size ε is ε² times its part on the cycle of size one (Part 1); the remainder does at most a period times |ε|η(ε) times a velocity of size |ε|, which over ε² tends to zero. So &nbsp; Γ(ε)/ε² → π Re(X^H A(Ω) X) &nbsp; as ε → 0, ε ≠ 0, for every start T₀. The limit is exact.

*Part 3: conjunct (ii), the cross half of M3 (ii).*

3. By the step [`hermPart_apply`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1111), A(Ω)_(a,i)(b,j) = (2i)⁻¹(K̂_(a,i)(b,j)(Ω) − conj K̂_(b,j)(a,i)(Ω)). Zero at every Ω gives &nbsp; K̂_(a,i)(b,j)(Ω) = conj K̂_(b,j)(a,i)(Ω) &nbsp; at every Ω.
4. The kernel k_(a,i)(b,j) gives no weight before τ_ab, and k_(b,j)(a,i) none before τ_ba (G6), with τ_ab + τ_ba > 0 (G5). GL5.5, [`kernelFT_eq_zero_of_eq_conj`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L504): a kernel carried by [τ_ab, ∞) whose transform equals the conjugate of the transform of a kernel carried by [τ_ba, ∞), with τ_ab + τ_ba > 0, has the transform zero at every frequency.
5. The step [`kernel_zero_of_FT_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1129), through GL5.4, [`kernelPairing_eq_of_kernelFT_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L309) (two kernels of the class with the same transform pair alike with every smooth function of compact support), compared with the zero kernel: the cross kernel pairs to zero with every such function.

*Part 4: conjunct (iii).*

6. If the cross kernel k_(a,i)(b,j) of two different parts pairs to a nonzero number with some φ, Part 3 read backwards gives some Ω₁ at which A(Ω₁)_(a,i)(b,j) ≠ 0.
7. *To a positive frequency.* By the step [`kernelFT_neg`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1070) (for a real kernel, K̂(−Ω) is the conjugate of K̂(Ω)), A(−Ω)_(a,i)(b,j) = −conj A(Ω)_(a,i)(b,j); so if Ω₁ < 0, the frequency −Ω₁ > 0 serves. If Ω₁ = 0: by the step [`continuous_kernelFT`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1095) (the transform is continuous in the frequency, by dominated convergence), the entry is nonzero at some Ω > 0 near zero. If Ω₁ > 0, it serves. So there is Ω > 0 with A(Ω) ≠ 0.
8. GL5.6, [`exists_re_hermPart_form_ne_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/GL5_Kernels.lean#L518): a nonzero Hermitian part has some X with Re(X^H A(Ω) X) ≠ 0.
9. *The sign.* By Part 2, for every T₀, Γ(ε)/ε² tends to π Re(X^H A(Ω) X) ≠ 0, so every ε ≠ 0 in some neighbourhood of zero has Γ(ε)/ε² of that sign; ε² > 0, so Γ(ε) ≠ 0 and has the sign of Re(X^H A(Ω) X).

*Part 5: conjunct (iv), M4 (a) with M3.*

10. A(Ω) is Hermitian (the step [`conj_hermPart_apply`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1118)). Read as a matrix of blocks with ι := ι × d and E := ℂ, its blocks satisfy G1 of [`instant_self_response_machine`](#instant_self_response_machine); its diagonal entries are zero (every own block zero), and A(Ω) ≠ 0 gives a nonzero entry. That theorem gives X with Re(X^H A(Ω) X) > 0.
11. Step 9 with this X: for every T₀ and every ε ≠ 0 in some neighbourhood of zero, Γ(ε) > 0.

**Result.** For every finite ι and d, every ρ, m, J with G1, every F₀, law and rem with G2 to G4, and every τ with G5 and G6:
- (o) for every X, Ω, ε, α and T, cycleMotion has the derivative cycleVelocity;
- (i) for every X, Ω > 0 and T₀: ∫ from T₀ to T₀ + 2π/Ω of Σ_α (Σ_β k_αβ ∗ δx_β)·v_α dT on the cycle of size one = π Re(X^H A(Ω) X);
- (i′) for every X, Ω > 0 and T₀: Γ(ε)/ε² → π Re(X^H A(Ω) X) as ε → 0, ε ≠ 0;
- (ii) for every a ≠ b and i, j: (A(Ω)_(a,i)(b,j) = 0 for every Ω) ⟹ (K̂_(a,i)(b,j)(Ω) = 0 for every Ω, and the kernel pairs to zero with every smooth φ of compact support);
- (iii) (some cross kernel of two different parts pairs to a nonzero number with some smooth φ of compact support) ⟹ there are Ω > 0 and X with Re(X^H A(Ω) X) ≠ 0 and, for every T₀ and every ε ≠ 0 in some neighbourhood of zero, Γ(ε) ≠ 0 with the sign of Re(X^H A(Ω) X);
- (iv) for every Ω > 0: (every own block of A(Ω) zero, and A(Ω) ≠ 0) ⟹ there is X with Re(X^H A(Ω) X) > 0 and, for every T₀ and every ε ≠ 0 in some neighbourhood of zero, Γ(ε) > 0. ∎

**What it means.** By [`cycle_amount_eq_mismatch_work`](#cycle_amount_eq_mismatch_work) (M1: A4, IMPORT; H2, HYPOTHESIS; H5, UNTRACED; TI, UNTRACED, for *the same every period*) the agent takes up Γ in each period while the parts' own amount returns. With H1 (only bodies, the agent among them, and light hold energy: HYPOTHESIS) the total amount after each period differs from before by Γ: so in (iii) A3.1 does not hold over the cycles, and in (iv) the total amount grows by Γ > 0 every period, the author's machine. Without H1, an entry beside the bodies takes up −Γ (section 5 of the supplement). Under the at-once law every Γ is zero ([`cycle_amount_eq_mismatch_work`](#cycle_amount_eq_mismatch_work), its third conjunct; M2).

**The premise of general relativity this touches.** Stated as a premise: a change of a body acts on the others only after the time light takes between them (𝔇), with an entry for the clocks and rulers that holds energy (his (8) and (8a) of 25 November 1915, p. 846). *Bridge, its domain:* within the class (a linear response with kernels of G1, under the premise's G5 and G6), a law gives Γ = 0 on every small cycle only if every cross kernel is zero, that is, only if no part responds through its kernels to the motion of another (conjunct (iii), read from its conclusion back; and (ii): a cross entry of A(Ω) zero at every Ω gives a zero cross kernel); with H1 and H5, Γ is the change of the total amount. Without H1, an entry beside the bodies takes up −Γ (section 5 of the supplement). *Extension:* with H1, every such law with a linear response in which some part responds to another changes the amount over some small cycle, by a nonzero Γ of one sign, the same amount every period (with TI); where each part's own response is at once, some small cycle creates energy (iv). The conservation laws extend past that domain: under the at-once law every Γ is zero, for every law of what acts ([`cycle_amount_eq_mismatch_work`](#cycle_amount_eq_mismatch_work), its third conjunct). The burden stays on the premise wherever some part responds to another.

**The observation that could decide.** As in the file, under [`instrument_registers_at_once`](#instrument_registers_at_once).

**What it does not show.** As the Lean file states it:
- The kernels outside the class: D13's wider *tempered distributions of finite order with continuous Fourier transforms* are not covered (G1). It says less than D13 there.
- The other half of M3 (ii), that an own kernel k_aa with A ≡ 0 is a finite sum Σ_j c_j δ^(j) with c_j = (−1)^j c_j^T, is NOT stated here: the stub asks the cross half only, and the library has no statement on kernels carried by a point. Its converse (R′'s form gives zero own blocks) is [`responseMatrix_own_zero_of_instant`](#responsematrix_own_zero_of_instant).
- In (iv), R′ enters through its consequence on A(Ω), the zero own blocks; R′ on the kernels gives it by [`responseMatrix_own_zero_of_instant`](#responsematrix_own_zero_of_instant), a theorem of its own beside this one.
- *The same Γ every period* is the reading with TI (UNTRACED); TI is not a hypothesis of the statement.

**How to calculate with it.**

```
INPUT  rho_ab_j, m_ab_j, J   the kernels of the linear response about a still arrangement:
                             k_ab = sum_{j <= J} d^j (m_ab_j rho_ab_j), carried by [tau_ab, infinity) for a != b
       Omega > 0, X          a frequency and a complex amplitude list (part, coordinate)

Khat_ab(Omega) := sum_j (i Omega)^j  integral of m_ab_j(s) exp(-i Omega s) d rho_ab_j(s)
A(Omega)       := (Khat - Khat^H) / (2i)
work form      := Re( X^H A(Omega) X )
Gamma(eps)/eps^2  tends to  pi * Re( X^H A(Omega) X )   as eps -> 0, eps != 0     # (i')
# with H1: the total amount after each period minus before = Gamma(eps)
# some cross kernel not zero: some Omega > 0 and X with Re(X^H A X) != 0           # (iii)
# own blocks of A(Omega) zero and A(Omega) != 0: some X with Gamma(eps) > 0         # (iv)
```

A member of the class: one part, one coordinate, J = 0, ρ the Dirac measure at zero, the density zero, F₀ = 0, law = 0, rem = 0, η = 0 (every hypothesis holds; `hcausal` is empty). The pure placement law of [`two_surfaces_cycle`](../Instances/Machine.md#two_surfaces_cycle) is a member with every part.

---

## `responseMatrix_own_zero_of_instant`

Lean proof: [line 1425](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1425)

**What it proves.** For every finite set ι of parts, every finite set d of coordinates, every family of kernels (measures ρ, densities m, order J) and every frequency Ω: if every own kernel k_aa is at once, Σ_{j≤J} c_{a,j} δ^(j) (its measures are δ at 0), with the coefficients c_{a,j} symmetric for even j and antisymmetric for odd j (R′), then each part's own block of A(Ω) is zero: A(Ω)_(a,i)(a,i′) = 0 for every part a and every coordinates i, i′. So R′ on the kernels gives the hypothesis of conjunct (iv) of [`causal_response_cycle`](#causal_response_cycle). It is Theorem M3 (ii)'s converse for the own kernels (*each such form gives a Hermitian K̂*) and M4 (a)'s *with R′ in addition, A(Ω) has zero diagonal blocks*. The derivation: `doc5\derive\ATONCE_SUPPLEMENT.md`, D13 (R′), 3.2, M3 (ii) and M4 (a).

**What is under test.** None of Einstein's objects: mathematics on the kernels (the Fourier transform of δ^(j) is (iΩ)^j). It serves conjunct (iv) of [`causal_response_cycle`](#causal_response_cycle), whose premise is 𝔇 with his entry (comparison side).

**Symbols.** As in the section above; c_{a,j} with entries m_(a,i)(a,i′)j(0), the value at 0 of the density of the own kernel's term of order j.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | ρ_(a,i)(a,i′)j is the Dirac measure at 0, for every part a, every i, i′ and every j | `hρ` | R′ (HYPOTHESIS, UNTRACED), its form: each own kernel is at once, carried by the moment 0 |
| G2 | m_(a,i)(a,i′)j(0) = (−1)^j m_(a,i′)(a,i)j(0), for every part a, every i, i′ and every j | `hR` | R′ (HYPOTHESIS, UNTRACED): c_{a,j} symmetric for even j and antisymmetric for odd j |

The numbers of parts, of coordinates and the order J are any (the class: GENERAL). No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. By G1, the Fourier transform of an own kernel is &nbsp; K̂_(a,i₁)(a,i₂)(Ω) = Σ_{j≤J} (iΩ)^j m_(a,i₁)(a,i₂)j(0) &nbsp; (the integral against the Dirac measure at 0 is the value at 0: Mathlib's `integral_dirac`).
2. By the step [`hermPart_apply`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnceCycles.lean#L1111): A(Ω)_(a,i)(a,i′) = (2i)⁻¹(K̂_(a,i)(a,i′)(Ω) − conj K̂_(a,i′)(a,i)(Ω)).
3. Term by term, with c = m_(a,i′)(a,i)j(0), G2, and conj(iΩ) = −iΩ for real Ω: &nbsp; (iΩ)^j (−1)^j c − (−iΩ)^j c = 0. Every term of the difference is zero, so the entry is zero.

**Result.** For every finite ι and d, every ρ, m, J with G1 and G2, and every Ω: A(Ω)_(a,i)(a,i′) = 0 for every a, i, i′. ∎

**What it means.** A part whose own response is at once, in R′'s form, does no work on itself over a cycle at any frequency: its block of A(Ω) is zero. With it, conjunct (iv) of [`causal_response_cycle`](#causal_response_cycle) applies to every law of its class whose own kernels have R′'s form and whose A(Ω) is not zero: some small cycle gains.

**The premise of general relativity this touches.** As in [`causal_response_cycle`](#causal_response_cycle), through its conjunct (iv).

**What it does not show.** As the Lean file states it: the direct half of M3 (ii) for the own kernels (A ≡ 0 gives R′'s form) is not stated; the library has no statement on kernels carried by a point.

**How to calculate with it.**

```
INPUT  the own kernels of part a:  k_aa = sum_{j <= J} c_{a,j} delta^(j),
       with c_{a,j} symmetric for even j and antisymmetric for odd j
Khat_aa(Omega) := sum_j (i Omega)^j c_{a,j}
own block of A(Omega) := (Khat_aa - Khat_aa^H) / (2i) = 0     at every Omega
```

---
