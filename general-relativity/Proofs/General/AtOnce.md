# Physics proofs for `AtOnce.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean)

One section per Lean proof, under the Lean proof's own name; a headline that another headline calls stands as a subsection under it. The file proves, in the general case, what the second circumstance of Einstein's definition of conservation comes to: under the conservation laws every change acts at once, and the circumstance itself, held at every moment, leaves nothing moving.

---

## Read first: what is under test, the hypotheses, the symbols

**The premise under test.** It is general relativity's, named in words and never imported as mathematics: a change of a body acts on the other bodies only after the time light takes between them, so that a change has a front at the speed of light. As a class of laws (the delayed class 𝔇): what acts on part a at the moment T is fixed by a's own history up to T and by every other part b's history up to the moment T − τ_ab(T), τ_ab the light-time between them, with any dependence on those histories (the places then, the velocities then, any number of derivatives then, any extrapolation to the moment T, any memory). It is never a premise of ours, and no printed line of Einstein's on file states it. In our own description every change acts at once (axiom A3.4).

The author (22 November 2026): "I think they all change instantanously."

Where a sentence on this page describes a change that acts on the others only after the light-time, it describes the premise under test and says so. The burden is on that premise. The observation it stands against: bodies act on each other (OBSERVED; no primary observation is cited in the derivation). Agreement with general relativity is never a result here. Nothing on this page says that a solution of Einstein's equations breaks the conservation laws.

**Which of Einstein's objects each result tests.** Of his objects (his test of conservation, ∇_μT^μν = 0, which passes for every metric, [`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029); his one fixed number for the amount of energy; a solution of his equations), none is tested here. [`circumstance_implies_no_motion`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L296) and [`energy_rate_eq_mismatch_power`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L216) test nothing of his (mathematics; an identity), and neither do the two lemmas [`coupling_eq_mixed_deriv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L680) and [`no_coupling_no_action`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1126) (mathematics). Theorems A, B, B2 and B′ ([`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484), [`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595), [`delayed_law_leaves_no_potential_coupling`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1303), [`delayed_law_breaks_momentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1623)) test the premise of a front at the speed of light together with H1, the hypothesis that only the bodies and light hold energy (HOLD-P, the same for the momentum, in Theorem B′). His printed law of conservation of 25 November 1915 denies H1: its (8) and (8a) (Sitzungsberichte, p. 846) give the pattern of clocks and rulers an entry t^λ_σ of energy and momentum of its own. Whether his t^λ_σ, evaluated on a solution of his equations through a change the earlier state does not fix, takes up exactly the amount that goes missing is not computed.

**How every hypothesis is stated.** The author (3 December 2026): "We need to simply state what the math and physics say, and why they say it." So every premise is a hypothesis of the theorem that uses it, a labelled row of Given, with what the mathematics gives without it. No statement of general relativity is a hypothesis of any theorem here, and none of its mathematics is used.

**The hypotheses, with their labels** (each section's rows of Given name them; the last column is what the mathematics gives without each).

| ID | The hypothesis | Label | Without it |
|---|---|---|---|
| A3.1 | The amount of energy is the same at every moment | DEFINITION (axiom A3.1) | — |
| A3.4 | Its clause *the total momentum is the same at every moment* only | DEFINITION (axiom A3.4; its clause that what acts is set at the same moment is what is proved, and is never used) | — |
| H1 (HOLD-E); HOLD-P | Only the bodies and light hold energy: E(T) = Σ_a ε_a(T) + 𝒰(x(T)) + E_light(T), each entry as it is at T, and nothing else holds any (the clocks and the rulers hold none). HOLD-P: the same for the momentum, P(T) = Σ_a p_a(T) + P_light(T) | HYPOTHESIS. Its words and its mathematical form are ours; it is never written as settled. The hints it is built on: the author's words (7 November 2026) that what the word *field* names is not a thing and cannot have energy, for the energy; his conditional yes (25 November 2026) to our point that the bodies hold all the momentum and the clocks and rulers hold none, for the momentum. Neither says that the potential energy is a function of the places at the moment | The theorems that use it are false without it: an entry given to the clocks and rulers, E_cr(T) = −∫ Σ_a w_a·v_a dT, can take up the missing amount and keeps the amount of energy under every law. Einstein's printed law of 25 November 1915 has such an entry, his (8) and (8a), p. 846; whether it takes up exactly that amount on a solution of his equations is not computed. What survives without H1 is L2, an identity, which fixes exactly the rate that any other holder must take up |
| H2 | 𝒰 is one function of the places of all the parts at the moment, with the derivatives each statement names; unchanged by a common shift and a common turn where a statement asks it | HYPOTHESIS for *a function of the places at the moment* (the energy side of *the bodies hold the energy as they are at the moment*; its form is ours); DEFINITION for the common shift and the common turn (a closed system: nothing outside acts) | If the entry is 𝒰(x(T), η(T)), η any quantity fixed by the history, the same steps add the term ∂_η𝒰 · η̇ to the rate of L2 |
| A4 | dp_a/dT = F_a and dε_a/dT = F_a · v_a, between changes | IMPORT (axioms page, A4) | — |
| V0 (H3) | What acts at a moment does not depend on the present velocities, given the places and the earlier history | HYPOTHESIS, UNTRACED | The mismatch is shown only to do no work along every outcome a change can produce; a part on which it does no work is not fixed by the energy. The delayed law F_a = v_a × B_a, with B_a built from the earlier states of the parts of other bodies, does no work, keeps the amount of energy, and lets bodies act on each other |
| H4 | The outcomes of a change span every direction of the parts' velocities | HYPOTHESIS; supplied by special relativity at a place (SA-5) for a body whose momentum in the named time is not zero, in exact instances of the derivation's independent check; its general proof for every body in motion is not written. Where it is asked of the outcomes of a body's change that can occur in both histories compared, it holds when the outcome set of a change is fixed by the changing body's own state: a HYPOTHESIS on COL | What acts is fixed only up to the directions the outcomes do not reach (Corollary A2 of the derivation: one common acceleration per body for the confined span); the coupling between bodies vanishes only on the span of the outcomes (Corollary B1's edge, H_ab = ρ_aα_b + β_aρ_b, between bodies at rest in the named time; physics proof only) |
| H5 (NL) | The change sends out no light, or the light it sends out holds its amount while in flight on the window | HYPOTHESIS, UNTRACED (its second form is not derived) | Not computed: the amount of light in flight through an arrangement that changes in time is not on file |
| COL | A change that the earlier state does not fix can occur in any body at any moment, and keeps the amount of energy and the momentum (the Collapse) | An object of the theory; its occurrence OBSERVED in kind, no primary observation cited | Without such changes the conservation laws cannot tell a delayed law from the at-once law (the derivation's (B3) (c): the delayed law that places each other part at the analytic continuation of its motion keeps the momentum, the amount of energy and the angular momentum on every motion of every analytic 𝒰; physics proof only, no Lean statement) |
| U | A law fixes the motion from its inputs | DEFINITION (it enters through Lemma W) | — |
| R | F_a(T) = Φ_a(T, x_a(T)): a part responds where it is, at that moment, with no memory of its own history after the change | HYPOTHESIS, UNTRACED | A law in which each part keeps a memory of its own history keeps the momentum on the window, while the amount of energy still fails ([`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595)). In Theorem B2: no body acts on another through the potential energy still stands; what acts among the parts of a body is not constrained |
| I | The forces among the parts of l add to zero at every moment | UNTRACED (the premise I of the earlier at-once document) | Conjunct (a) of Theorem B′ asks R for everything that acts on the parts of l instead |
| The time | *At every moment* is every moment of the time that the observers with no force between them share | HINT (the author's conditional yes of 25 November 2026); a hypothesis of every statement | — |
| D1, D5, D7 | Distinct parts are at distinct places; the light-time τ_ab(T) > 0 with C τ_ab(T) = \|x_a(T) − x_b(T − τ_ab(T))\|; the places are continuous and do not jump at a change | DEFINITION | — |

**Symbols used in every section.**
- Parts a, b, c: n of them, any n (the Lean's `Fin n`); the sections of `circumstance_implies_no_motion` and `circumstance_one_partner_no_motion` take any type ι of parts. A body is any set of parts; K and L are the sets of the parts of bodies k and l (`K L : Finset (Fin n)`). L is never the length 2G𝓜/C², and no statement singles out a place: there is no difference between inside and outside L.
- E: the places, any real inner-product space (the sections of `circumstance_implies_no_motion` and `circumstance_one_partner_no_motion`: any metric space; those of `delayed_law_breaks_momentum` and `momentum_b_diffY`: any real normed space). The three distance coordinates of the documents, with one time coordinate, are one instance, the specific case the author allows. Where a step needs a number of distance coordinates the statement names it: two or more for the total push on a group of parts, three or more for its total turning; three distance coordinates are covered by both.
- T: a moment, read in the time of the row *The time* above. C: the speed of light, named; its value is not printed.
- x_a(T), v_a(T), ε_a(T): the place, the velocity and the own energy (rest energy and energy of motion) of part a; x(T) the arrangement, the list of the places. A list is a function from the parts to E (`Fin n → E`). F_a: what acts on part a, under any law.
- 𝒰(y): the potential-energy entry, a function of the arrangement y (`𝒰 : (Fin n → E) → ℝ`). 𝒰′(y): its derivative at y, a linear map on lists (`fderiv ℝ 𝒰 y`, or a given `𝒰'`). Pi.single a w: the list that is w at part a and zero at every other part. ∇_a𝒰(y): the vector with ∇_a𝒰(y)·w = 𝒰′(y)(Pi.single a w); −∇_a𝒰(y) is what the present arrangement gives part a. D²𝒰(y)(h)(h′) (`fderiv ℝ (fderiv ℝ 𝒰) y h h'`): the change of 𝒰′(·)(h′) along the list h. H_ab(y): the block of second derivatives between parts a and b, q·H_ab(y) p = D²𝒰(y)(Pi.single b p)(Pi.single a q).
- w_a = F_a + ∇_a𝒰(x(T)): the mismatch, what acts on part a minus what the present arrangement gives it.
- A window after a change at T₀: W = (T₀, T₀ + τ) (`Set.Ioo T₀ (T₀ + τ)`). Histories: α, any history; β, the same with a change of body l at T₀; α_k(T) and β_k(T), each with, in addition, a change of body k at the moment T. An outcome difference: the list by which the velocities just after a change differ from those without it, zero outside the changing body's parts. In the Lean the histories enter only through the lists they give at a moment (places, velocities, what acts, 𝒰′); reading each list as a history's list is the setting of the theorem's docstring.

**Given for every section that uses it.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| M | The power of the mismatch: mismatchPower(F, 𝒰′, v) = Σ_a (F_a·v_a + 𝒰′(Pi.single a v_a)) = Σ_a w_a·v_a | definition [`mismatchPower`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L375) | DEFINITION; by L2 it is the rate of the amount of energy held by the bodies with the potential-energy entry |

---

## `circumstance_implies_no_motion`

Asked whether the circumstance he means is that nothing changes during the time light takes between the parts, the author answered:

The author (3 December 2026): "Yes, which implies nothing can change (their can be no motion). But, let's prove it."

Lean proof: [line 296](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L296)

**What it proves (Theorem S).** His implication, proved as he wrote it, with no hypothesis of physics. For every type of parts in which every part has another part, every metric space of places (every real normed space is one), every C > 0, every motion and every light-time: if the places are continuous, distinct parts are at distinct places, and at every moment T every two distinct parts a and b are at their places of T at every moment s with T − τ_ab(T) ≤ s ≤ T (the circumstance, CL), then no part moves: x_a(T₁) = x_a(T₂) for every part a and all moments T₁, T₂. No law of what acts and no conservation law is used.

**What is under test.** None of Einstein's objects: it is mathematics about the circumstance itself.

**Symbols.**
- ι: any type that indexes the parts; P: the places, any metric space, with its distance dist (`[MetricSpace P]`).
- x_a(T) (`x a T`): the place of part a at the moment T. τ_ab(T) (`τ a b T`): the light-time between a and b at T.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C > 0 | `hC : 0 < C` | the constant C named; its value is not printed |
| G2 | For every part a, T ↦ x_a(T) is continuous | `hcont` | D7, the places do not jump: DEFINITION |
| G3 | Distinct parts are at distinct places at every moment | `hdist` | D1: DEFINITION |
| G4 | Every part has another part | `hother` | DEFINITION of *between the parts* |
| G5 | For distinct a, b and every T: τ_ab(T) > 0 and C τ_ab(T) = dist(x_a(T), x_b(T − τ_ab(T))) | `hτ` | D5's light-time: DEFINITION |
| G6 | (CL) For distinct a, b, every T and every s with T − τ_ab(T) ≤ s ≤ T: x_a(s) = x_a(T) and x_b(s) = x_b(T) | `hcirc` | the antecedent of the implication: the words of the circumstance are ours, with the author's yes; this mathematical form of them is ours |

The type of parts, the space of places, the motion and the light-time are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L.

**Derivation.**

1. Take a part a; G4 gives a part b ≠ a. Only this one other part is used.
2. G6 at T with s = T − τ_ab(T) (in the range, since τ_ab(T) > 0 by G5) gives x_b(T − τ_ab(T)) = x_b(T); with G5: &nbsp; C τ_ab(T) = dist(x_a(T), x_b(T)) &nbsp; at every moment T. On (CL) the light-time is the distance at that moment divided by C.
3. Fix a moment T and let d = dist(x_a(T), x_b(T)) > 0 (G3). The function s ↦ dist(x_a(s), x_b(s)) is continuous (G2), so near T it stays above d/2; take, besides, |s − T| < d/(2C). Then, by step 2 and C > 0: &nbsp; τ_ab(s) > d/(2C) &nbsp; and &nbsp; τ_ab(T) > d/(2C).
4. For such s: if T ≤ s, then s − τ_ab(s) < s − d/(2C) < T, so T lies between s − τ_ab(s) and s, and G6 at the moment s gives x_a(T) = x_a(s). If s ≤ T, then T − τ_ab(T) < T − d/(2C) < s, and G6 at the moment T gives x_a(s) = x_a(T).
5. So x_a is constant on a neighbourhood of every moment: it is locally constant on ℝ. ℝ is connected, so x_a is constant (Mathlib's `IsLocallyConstant.apply_eq_of_preconnectedSpace`). No compact interval and no chain of steps are needed.

**Result.** For every part a and all moments T₁ and T₂: x_a(T₁) = x_a(T₂). ∎

**What it means.** The circumstance, held at every moment, is a world in which nothing moves. That is the author's implication as he wrote it: an implication from the circumstance, proved with no hypothesis of physics.

**Where the absence of motion comes from.** From the circumstance itself, this theorem. Not from the conservation laws under a delay: what they exclude under a delay is coupling through the potential energy ([`delayed_law_leaves_no_potential_coupling`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1303)), not motion. The derivation shows the second by two counterexamples (physics proof only, no Lean statement): where nothing acts (𝒰 constant), free motion keeps every conservation law under every placement law (each gives part a the −∇_a𝒰 of an arrangement in which the other parts are placed from their earlier histories, and that is zero); and on histories with no change the earlier state does not fix, the delayed law that places each other part at the analytic continuation of its motion equals the at-once law, and keeps the momentum, the amount of energy and the angular momentum on every motion of every analytic 𝒰.

**The premise of general relativity this touches.** None directly: the theorem is about the circumstance, not about a law.

**What it does not show.** As the Lean file states it:
- That the conservation laws under a delay exclude motion: they do not (the derivation's (B3) (c), the analytic-continuation law, which needs analytic solutions of the equations of motion and is not written in Lean; no claim needs it beyond saying where the absence of motion does not come from).
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given the motion, the lines below check the circumstance and show why it pins every place.

```
INPUT  x_a(T)     the place of each part at each moment: continuous, distinct parts at distinct places
       C          the speed of light

tau_ab(T) :  a positive tau with  C tau = dist(x_a(T), x_b(T - tau))      # D5's light-time
(CL) at T :  for all distinct a, b:  x_a(s) = x_a(T) and x_b(s) = x_b(T)  for T - tau_ab(T) <= s <= T

on (CL):     tau_ab(T) = dist(x_a(T), x_b(T)) / C
near T:      x_a(s) = x_a(T)  whenever  |s - T| < dist(x_a(T), x_b(T)) / (2 C)  and the distance stays above half its value at T
result:      (CL) at every moment  =>  every x_a is constant
read back:   if some part moves, (CL) fails at some moment for some parts a, b
```

---

## `circumstance_one_partner_no_motion`

Lean proof: [line 1820](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1820)

**What it proves (Theorem S with a partner for each part).** The author's implication quoted in the section of [`circumstance_implies_no_motion`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L296), at the strength its proof gives, with no hypothesis of physics. For every type of parts, every metric space of places (every real normed space is one), every C > 0, every motion and every light-time: if the places are continuous and every part a has a partner b, a part at a place distinct from that of a at every moment, such that τ_ab is the light-time of D5 between them at every moment and (CL) holds for a and b at every moment, then no part moves: x_a(T₁) = x_a(T₂) for every part a and all moments T₁, T₂. The partner may differ from part to part, and need not be mutual. No law of what acts and no conservation law is used.

**Which theorem it extends, and how.** [`circumstance_implies_no_motion`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L296) asks that every part have another part, and asks distinct places, the light-time and (CL) of every two distinct parts. This theorem asks them of each part and its partner only, and nothing of any other pair. That theorem is its instance in which any other part serves as the partner: G4 of that section gives a part b ≠ a, and G3, G5 and G6 there, for the parts a and b, give G3a, G3b and G3c below. The Lean file checks this substitution, word for word, by an `example` that stands directly after the theorem and is elaborated at every build.

**What is under test.** None of Einstein's objects: it is mathematics about the circumstance itself.

**Symbols.** As in the section of `circumstance_implies_no_motion`: ι, any type that indexes the parts; P, the places, any metric space with its distance dist (`[MetricSpace P]`); x_a(T) (`x a T`), the place of part a at the moment T; τ_ab(T) (`τ a b T`), the light-time between a and b at T.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C > 0 | `hC : 0 < C` | the constant C named; its value is not printed |
| G2 | For every part a, T ↦ x_a(T) is continuous | `hcont` | D7, the places do not jump: DEFINITION |
| G3 | For every part a there is a part b, its partner, with G3a, G3b and G3c | `hpartner : ∀ a : ι, ∃ b : ι, …` | the three conjuncts below |
| G3a | x_a(T) ≠ x_b(T) at every moment T | the first conjunct of `hpartner` | D1: DEFINITION (it makes b another part) |
| G3b | At every moment T: τ_ab(T) > 0 and C τ_ab(T) = dist(x_a(T), x_b(T − τ_ab(T))) | the second conjunct of `hpartner` | D5's light-time: DEFINITION |
| G3c | (CL) for a and b: at every moment T and every s with T − τ_ab(T) ≤ s ≤ T, x_a(s) = x_a(T) and x_b(s) = x_b(T) | the third conjunct of `hpartner` | the antecedent of the implication: the words of the circumstance are ours, with the author's yes; this mathematical form of them is ours |

The type of parts, the space of places, the motion, the light-time and the choice of partners are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L.

**Derivation.** The route of the section of `circumstance_implies_no_motion`, with the partner in the place of the other part.

1. Take a part a and its partner b (G3). Only this part b is used.
2. G3c at T with s = T − τ_ab(T) (in the range, since τ_ab(T) > 0 by G3b) gives x_b(T − τ_ab(T)) = x_b(T); with G3b: &nbsp; C τ_ab(T) = dist(x_a(T), x_b(T)) &nbsp; at every moment T. On (CL) the light-time is the distance at that moment divided by C.
3. Fix a moment T and let d = dist(x_a(T), x_b(T)) > 0 (G3a). The function s ↦ dist(x_a(s), x_b(s)) is continuous (G2), so near T it stays above d/2; take, besides, |s − T| < d/(2C). Then, by step 2 and C > 0: &nbsp; τ_ab(s) > d/(2C) &nbsp; and &nbsp; τ_ab(T) > d/(2C).
4. For such s: if T ≤ s, then s − τ_ab(s) < s − d/(2C) < T, so T lies between s − τ_ab(s) and s, and G3c at the moment s gives x_a(T) = x_a(s). If s ≤ T, then T − τ_ab(T) < T − d/(2C) < s, and G3c at the moment T gives x_a(s) = x_a(T).
5. So x_a is constant on a neighbourhood of every moment: it is locally constant on ℝ. ℝ is connected, so x_a is constant (Mathlib's `IsLocallyConstant.apply_eq_of_preconnectedSpace`).

**Result.** For every part a and all moments T₁ and T₂: x_a(T₁) = x_a(T₂). ∎

**What it means.** If every part has a partner with which nothing changes during the time light takes between them, at every moment, nothing moves. The circumstance has to hold only between each part and its partner, not between every two parts, for the world to be one in which nothing moves.

**The premise of general relativity this touches.** None directly: the theorem is about the circumstance, not about a law.

**What it does not show.** As the Lean file states it:
- That the conservation laws under a delay exclude motion: they do not (the derivation's (B3) (c); see the section of `circumstance_implies_no_motion`). The absence of motion comes from the circumstance itself.
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given the motion and a partner for each part, the lines below check the circumstance and show why it pins every place.

```
INPUT  x_a(T)     the place of each part at each moment, continuous
       C          the speed of light
       b(a)       a partner for each part a, at a place distinct from that of a at every moment

tau_ab(T) :  a positive tau with  C tau = dist(x_a(T), x_b(T - tau))           # D5's light-time, b = b(a)
(CL) at T :  x_a(s) = x_a(T) and x_b(s) = x_b(T)  for T - tau_ab(T) <= s <= T,  for each part a and b = b(a)

on (CL):     tau_ab(T) = dist(x_a(T), x_b(T)) / C
result:      (CL) at every moment, between each part and its partner  =>  every x_a is constant
read back:   if some part moves, some part has no partner with which G3a, G3b and (CL) hold at every moment
```

---

## `energy_rate_eq_mismatch_power`

Lean proof: [line 216](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L216)

**What it proves (L2, the energy line).** For every number n of parts, every real inner-product space E of places, every motion x with velocities v, every list F of what acts on the parts (any law), every own energy ε of the parts, every potential-energy entry 𝒰 with the derivative 𝒰′_T at the arrangement x(T), and every set s of moments: &nbsp; T ↦ Σ_a ε_a(T) + 𝒰(x(T)) &nbsp; has, at T within s, the derivative &nbsp; Σ_a (F_a(T)·v_a(T) + 𝒰′_T(Pi.single a v_a(T))) = Σ_a w_a·v_a. &nbsp; With s every moment it is the two-sided rate; with s the moments from T on, the rate just after T. Under every law, the rate of the amount of energy held by the bodies with the potential-energy entry is the power of the mismatch.

**What is under test.** Nothing of Einstein's: it is an identity.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | For every part a, ε_a has at T within s the derivative F_a(T)·v_a(T) | `hwork` | A4 (IMPORT) |
| G2 | For every part a, x_a has at T within s the derivative v_a(T) | `hx` | mathematics |
| G3 | 𝒰 has the derivative 𝒰′_T at the arrangement x(T) | `hU : HasFDerivAt 𝒰 (𝒰' T) (fun a => x a T)` | H2 (HYPOTHESIS; the form of the statement). Without it: if the entry is 𝒰(x(T), η(T)), η any quantity fixed by the history, the same steps add the term ∂_η𝒰 · η̇ |

The number of parts, the space of places, the motion, the law, the own energies, the entry and the set of moments are any.

**Derivation.**

1. G1, added over the parts: &nbsp; T ↦ Σ_a ε_a(T) &nbsp; has the derivative &nbsp; Σ_a F_a(T)·v_a(T) &nbsp; within s.
2. G2 for every part: T ↦ x(T) has the derivative v(T), the list of the velocities, within s; with G3 and the derivative of a composition, &nbsp; T ↦ 𝒰(x(T)) &nbsp; has the derivative &nbsp; 𝒰′_T(v(T)).
3. 𝒰′_T is linear and v(T) = Σ_a Pi.single a v_a(T), so &nbsp; 𝒰′_T(v(T)) = Σ_a 𝒰′_T(Pi.single a v_a(T)).
4. Add steps 1 and 3. ∎

The two-sided statement of the derivation, word for word, is the instance with s every moment; the `example` that stands directly after the theorem in the Lean file checks it at every build.

**Result.** T ↦ Σ_a ε_a(T) + 𝒰(x(T)) has, at T within s, the derivative Σ_a (F_a(T)·v_a(T) + 𝒰′_T(Pi.single a v_a(T))). ∎

**What it means.** Under the at-once law, F_a = −∇_a𝒰(x(T)), every mismatch is zero, and the amount held by the bodies with the entry is the same at every moment. Under any other law it changes at exactly the power of the mismatch. The momentum line and the turning line of L2 (dP/dT = Σ_a w_a, dJ/dT = Σ_a x_a × w_a) are [`forces_sum_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/Moving.lean#L165) and [`torques_sum_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L911), on file: the present arrangement gives the parts no total push and no total turning. They are called in the lemma of Theorem B2, not rewritten.

**Without H1.** This identity is what survives: if anything besides the bodies and light (the clocks and rulers, say) held an entry of energy, that entry would have to change at exactly −Σ_a w_a·v_a for the amount to be the same at every moment.

**The premise of general relativity this touches.** None: an identity.

**How to calculate with it.**

```
INPUT  x_a, v_a, F_a     places, velocities and what acts on each part at the moment T, under any law
       U                 the potential-energy entry, a function of the arrangement

grad_a U  :=  the derivative of U in the place of part a, at x(T)
w_a       :=  F_a + grad_a U                              # what acts minus what the present arrangement gives
rate      :=  sum over the parts of  w_a . v_a            # d/dT [ sum_a eps_a + U(x(T)) ]
at once:      F_a = -grad_a U  =>  rate = 0
any other holder of energy must change at  -rate
```

---

## `at_once_from_energy`

Lean proof: [line 484](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484)

**What it proves (Theorem A and Corollary A1).** The setting: a history H and its extension H′ by a change of body k (parts K) at the moment T that the earlier state does not fix. Just after T the places are those of T in both, 𝒰′ is the derivative of 𝒰 there, v is the velocity list in H and v + z in H′, z an outcome difference of the change; F is what acts in H and F′(z) in H′; the rate of the amount of energy just after T is the mismatch power (L2 with the moments from T on). For every number n of parts, every real inner-product space E, every set K of parts and every set Z of outcome differences:
- (1) the power of the mismatch on the outcome vanishes on the span of Z: &nbsp; Σ_{a∈K} (F_a·z_a + 𝒰′(Pi.single a z_a)) = Σ_{a∈K} w_a·z_a = 0 &nbsp; for every z in span Z;
- (2) if that span holds every list on K (full span), then &nbsp; F_a·u = −𝒰′(Pi.single a u) &nbsp; for every part a of K and every direction u, that is &nbsp; F_a = −∇_a𝒰(x(T)); and F_a = −g_a for every list g of vectors with g_a·w = 𝒰′(Pi.single a w).

If the amount of energy is the same at every moment, what acts on the parts of a body just after a change of that body that its earlier state does not fix does no work along every possible outcome; where the outcomes span every direction, what acts on each of its parts is fixed by the arrangement at that moment.

**What is under test.** The premise of a front at the speed of light, on H1: under that premise what acts on a part is set by earlier states of the other parts, and this theorem says what the conservation of the amount of energy leaves of it. It does not test his test, his one fixed number, any solution of his equations, or his t^λ_σ (with t^λ_σ as an entry, H1 is not the hypothesis).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | Every z of Z is zero at every part outside K | `hvel` | the change is a change of k's parts: D7 with COL |
| G2 | F′(z) = F for every z of Z: what acts just after T is the same in H and in H′ | `hsame` | V0 (H3): HYPOTHESIS, UNTRACED. Without it: the mismatch is shown only to do no work at every velocity list a change can produce; a part on which it does no work is not fixed by the energy |
| G3 | mismatchPower(F, 𝒰′, v) = 0, and mismatchPower(F′(z), 𝒰′, v + z) = 0 for every z of Z: the rate of the amount of energy is zero just after T in H and in every H′ | `hE` | A3.1 (DEFINITION) with H1, HOLD-E (HYPOTHESIS; words and form ours), H2 (HYPOTHESIS) and H5, NL (HYPOTHESIS, UNTRACED): by L2 the mismatch power is the rate of the amount only when the bodies, the entry 𝒰 and light that holds its amount hold all of it. Without H1 the conclusion is false: an entry given to the clocks and rulers can take up the rate |
| G4 | For the second conjunct: every list that is zero outside K is in span Z | `hspan`, the antecedent of the second conjunct | H4, full span (HYPOTHESIS; supplied by special relativity at a place, SA-5, in exact instances). Without it the first conjunct is what stands: what acts is fixed up to the directions the outcomes do not reach |

Also used, as definitions: the mismatch power (row M above), and the lists that are zero outside the parts of K, [`supportedOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L380), and the mismatch power as a linear map of the velocity list, [`mismatchPowerL`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L411); both enter the derivation, not the statement. The number of parts, the set K, the outcome set Z and the law (with G2) are any.

**Derivation.**

1. The mismatch power adds and scales over velocity lists ([`mismatchPower_add`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L393), [`mismatchPower_smul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L402)): for fixed F and 𝒰′ it is a linear map of the velocity list.
2. For z in Z, G2 turns the second half of G3 into mismatchPower(F, 𝒰′, v + z) = 0. By step 1 this is mismatchPower(F, 𝒰′, v) + mismatchPower(F, 𝒰′, z), and the first term is zero (G3). So &nbsp; mismatchPower(F, 𝒰′, z) = 0 &nbsp; for every z of Z.
3. A linear map that vanishes on Z vanishes on its span: mismatchPower(F, 𝒰′, z) = 0 for every z in span Z.
4. Every list of span Z is zero outside K (G1: the lists zero outside K form a subspace), and for such a list ([`mismatchPower_supported`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L419)) &nbsp; mismatchPower(F, 𝒰′, z) = Σ_{a∈K} (F_a·z_a + 𝒰′(Pi.single a z_a)). &nbsp; This is the first conjunct.
5. With G4: for a part a of K and a direction u, Pi.single a u is zero outside K, so it is in span Z, and the sum over K keeps only the term of a: &nbsp; F_a·u + 𝒰′(Pi.single a u) = 0.
6. For a list g with g_a·w = 𝒰′(Pi.single a w) for every w: by step 5, (F_a + g_a)·w = 0 for every w; with w = F_a + g_a, |F_a + g_a|² = 0, so F_a = −g_a. ∎

**Result.** (1) For every z in span Z: Σ_{a∈K} (F_a·z_a + 𝒰′(Pi.single a z_a)) = 0. (2) With G4: F_a·u = −𝒰′(Pi.single a u) for every part a of K and every u; and F_a = −g_a for every part a of K and every list g with g_a·w = 𝒰′(Pi.single a w) for every part a and every w. ∎

**What it means.** If the amount of energy is the same at every moment, with only the bodies and light holding it (H1), and what acts does not depend on the present velocities (V0), then what acts on the parts of a body at a moment at which that body can undergo a change its earlier state does not fix, minus what the present arrangement gives them, does no work along any possible outcome; with outcomes in every direction, what acts on each part is exactly −∇_a𝒰 of the arrangement at that moment. If every body can undergo such a change at every moment, what acts on each part at each moment is fixed by the arrangement at that moment. On these hypotheses that is axiom A3.4's clause that what acts is set at the same moment: proved, not assumed.

**The premise of general relativity this touches.** That a change of a body acts on the others only after the time light takes (the premise under test). Under its hypotheses this theorem leaves what acts fixed by the present arrangement; within the light-time after a change of another body, a delayed law does not give that wherever the change alters what the present arrangement gives ([`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595)). The burden is on the premise.

**The observation that could decide.** Whether a body's motion responds to a change of another body at a distance (a decay, the Collapse) before light could cross between them, at the level of what acts on it. The moment an instrument registers such a change is the moment light from it is taken in, not the moment what acts changed. No such observation is on file.

**What it does not show.** As the Lean file states it:
- The general proof that every body whose momentum in the named time is not zero has the full span (H4): exact instances only. This theorem takes H4 as a hypothesis.
- Corollary A2 of the derivation (confined spans) and what acts while a body's momentum in the named time stays zero: not yet understood.
- Any statement about a solution of Einstein's equations.

**How to calculate with it.**

```
INPUT  F_a          what acts on each part just after T, the same with and without the change (V0)
       grad_a U     the derivative of U in the place of part a, at x(T)
       Z            the outcome differences of a change of body k at T (zero outside the parts of k)

for every z in Z:   sum over a in K of (F_a + grad_a U) . z_a   is zero    # the energy the same in H and in every H'
with the span of Z every list on K:   F_a = -grad_a U  for every part a of k
```

---

## `delayed_law_breaks_energy`

Lean proof: [line 595](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595)

**What it proves (Theorem B, its contrapositive, the general counterexample, and Corollary B1).** The setting, at a moment T of the window W = (T₀, T₀ + τ) after a change of body l at T₀ (τ the least light-time between a part of l and a part outside l): the history α; the history β, α with the change of l at T₀; and α_k(T), β_k(T), each with in addition a change of body k (parts K) at T with outcome difference z in Z. Just after T: vα and vβ are the velocity lists, vα + z and vβ + z in α_k and β_k; Fα, Fβ, Fαk(z), Fβk(z) are what acts; 𝒰′α and 𝒰′β are the derivatives of 𝒰 at the arrangements of α and β at T. The four rates of the amount of energy are mismatch powers (L2 with the moments from T on). For every number n of parts, every real inner-product space E, every set K and every set Z:
- (1) the identity, with no conservation hypothesis: for every z in Z,
  &nbsp; [rate(β_k) − rate(β)] − [rate(α_k) − rate(α)] = Σ_{a∈K} (𝒰′β − 𝒰′α)(Pi.single a z_a) = Σ_{a∈K} δ_a·z_a, &nbsp; δ_a = ∇_a𝒰(x^β(T)) − ∇_a𝒰(x^α(T)),
  whatever the dependence of what acts on k's parts on their present velocities;
- (2) if the four rates are zero, 𝒰′β − 𝒰′α vanishes on the span of Z;
- (3) the contrapositive, the general counterexample: if (𝒰′β − 𝒰′α)(z) ≠ 0 for some z in Z, the four rates are not all zero: in at least one history of the comparison the amount of energy is not the same at every moment.

**What is under test.** The premise of a front at the speed of light, together with H1, which Einstein's printed (8) and (8a) of p. 846 deny by giving the pattern of clocks and rulers an entry t^λ_σ. Not his test, not his one fixed number, not a solution of his equations: whether his t^λ_σ takes up exactly this amount on a solution is not computed. The burden is on the premise.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | Every z of Z is zero at every part outside K | `hZ` | D7 with COL. One Z serves α and β: the outcome set of a change of k is fixed by k's own state, which is the same in both (a HYPOTHESIS on COL: the change keeps the energy and the momentum of k's parts, with SA-5 for the velocities, and that the outcomes that can occur depend on nothing else is the hypothesis) |
| G2 | For every part a of K: vα_a = vβ_a, Fα_a = Fβ_a, and Fαk(z)_a = Fβk(z)_a for every z of Z | `hdelay` | Lemma W as a hypothesis on the law: D5 with U. This is the premise under test, general relativity's, in words: a change of l acts on the parts of k only after the light-time (U: DEFINITION). What acts on k's parts after k's change is the same function of k's own present state in α and in β. Under the at-once law it does not hold: what acts on k's parts changes at T₀ by exactly δ_K |
| G3 | For every z of Z and every part a outside K: Fαk(z)_a = Fα_a and Fβk(z)_a = Fβ_a | `hothers` | the class 𝔇 (the premise under test): what acts on the parts outside k just after T is not changed by k's change at T (Lemma W for that change) |
| G4 | For the second and third conjuncts, the four rates zero: mismatchPower(Fα, 𝒰′α, vα) = 0, mismatchPower(Fβ, 𝒰′β, vβ) = 0, and for every z of Z, mismatchPower(Fαk(z), 𝒰′α, vα + z) = 0 and mismatchPower(Fβk(z), 𝒰′β, vβ + z) = 0 | the antecedent of the second conjunct; the third concludes its negation | A3.1 (DEFINITION) with H1, H2 and H5 (HYPOTHESES) in the four histories |

Not used: V0; [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) is not called. The number of parts, the sets K and Z, every law of 𝔇 (any dependence on the present velocities), every history and every arrangement are any. The extrapolating laws of a hostile reader are instances: an extrapolation from earlier states cannot contain a change those states do not fix.

**Derivation.**

1. Part by part, for a part a of K: G2 makes the velocity and what acts the same in α and β, and what acts after k's change the same in α_k and β_k. Write v = vα_a = vβ_a, F = Fα_a = Fβ_a, F′ = Fαk(z)_a = Fβk(z)_a. The term of part a in [rate(β_k) − rate(β)] − [rate(α_k) − rate(α)] is
   &nbsp; [F′·(v + z_a) + 𝒰′β(Pi.single a (v + z_a)) − F·v − 𝒰′β(Pi.single a v)] − [F′·(v + z_a) + 𝒰′α(Pi.single a (v + z_a)) − F·v − 𝒰′α(Pi.single a v)] = 𝒰′β(Pi.single a z_a) − 𝒰′α(Pi.single a z_a),
   &nbsp; by the linearity of 𝒰′α and 𝒰′β. F′ cancels whatever it is, so whatever its dependence on the present velocities.
2. For a part a outside K: z_a = 0 (G1), and what acts is not changed by k's change (G3), so its term is zero.
3. Added over the parts: the identity, the first conjunct.
4. With G4 the left side is zero for every z of Z. For a list z zero outside K, &nbsp; 𝒰′β(z) = Σ_{a∈K} 𝒰′β(Pi.single a z_a) &nbsp; and likewise for 𝒰′α ([`clm_apply_supported`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L430)); so (𝒰′β − 𝒰′α)(z) = 0 for every z of Z, and, the map being linear, for every z in span Z. This is the second conjunct.
5. The third conjunct is the second read backwards. ∎

**Result.** For every z of Z: [rate(β_k) − rate(β)] − [rate(α_k) − rate(α)] = Σ_{a∈K} (𝒰′β(Pi.single a z_a) − 𝒰′α(Pi.single a z_a)); with G4, 𝒰′β(z) = 𝒰′α(z) for every z in span Z; and if 𝒰′β(z) ≠ 𝒰′α(z) for some z of Z, the four rates are not all zero. ∎

**What it means.** For every law of the delayed class (the premise under test), whatever it does with the earlier states and whatever its dependence on the present velocities: within the window after a change of l that the earlier state does not fix, the law cannot take part in that change at the parts of k. Wherever the change of l has altered what the present arrangement gives the parts of k (δ_K) in a direction that the outcomes of a change of k reach, the four rates are not all zero, and the amount of energy is not the same at every moment in at least one of α, β, α_k(T), β_k(T). Under the at-once law nothing fails: what acts on k's parts changes at T₀ by exactly δ_K, and every mismatch stays zero. Corollary B1 is this theorem at every arrangement reached: with COL and the hypotheses above (H1, H2, A4, H5), under every law of 𝔇, the amount of energy is the same at every moment of every history only if, at every arrangement reached, no change of a body alters what the present arrangement gives the parts of another in any direction the outcomes reach.

**Where the class of the counterexample ends** (physics proof only; no Lean statement, and no claim beyond this description needs one). With full spans, the derivative form below gives a failure wherever H_ab ≠ 0 for some part a of k and some part b of l. With confined spans, S_k = {z : Σ_{a∈K} ρ_a z_a = 0} and the same for l, the coupling vanishes on S_k × S_l exactly when H_ab = ρ_aα_b + β_aρ_b for some maps α_b, β_a: every entry that joins k and l only through their weighted centres Σ_{a∈K} ρ_a x_a and Σ_{b∈L} ρ_b x_b. With special relativity at a place the confined span belongs to a body at rest in the named time; for bodies in motion only H_ab = 0 escapes.

**The premise of general relativity this touches.** That a change has a front at the speed of light (in words). Together with H1, this theorem shows it breaking the conservation of the amount of energy after every change the earlier state does not fix, at every arrangement where such a change alters what the present arrangement gives another body. Without H1 the conclusion does not follow: the premise then keeps the amount only by giving the pattern of clocks and rulers energy of its own, which is what Einstein's printed (8) and (8a) do. The burden is on the premise: nothing on file shows a pattern of clocks and rulers taking up energy.

**The observation that could decide.** A calibrated absorber's gain or recoil as a change of a body at a distance is registered, with every other transfer accounted for (it decides between H1 and its denial). And whether a body's motion responds to a change of another body before light could cross between them, at the level of what acts on it. No such observation is on file.

**What it does not show.** As the Lean file states it:
- The edge of the class for confined spans, H_ab = ρ_aα_b + β_aρ_b: it stays in this physics proof.
- Whether Einstein's t^λ_σ, evaluated on a solution of his equations through a change the earlier state does not fix, takes up exactly the missing amount: not computed. Nothing here says that a solution of his equations breaks the conservation laws.

**How to calculate with it.** Given the arrangements of α and β at a moment T of the window, and the outcomes of a change of k:

```
INPUT  x_alpha(T), x_beta(T)   the arrangements at T without and with the change of l at T0
       U                       the potential-energy entry
       Z                       the outcome differences of a change of body k at T (zero outside the parts of k)

delta_a(T) := grad_a U(x_beta(T)) - grad_a U(x_alpha(T))             for every part a of k
D(z)       := sum over a in K of delta_a(T) . z_a
           =  [rate(beta_k) - rate(beta)] - [rate(alpha_k) - rate(alpha)]   (1), for every delayed law
if D(z) is not zero for some z in Z:  the four rates are not all zero   (3)

the derivative form, at T0 (coupling_eq_mixed_deriv):
B_kl(z, u) := sum over parts a of k, b of l: z_a . H_ab u_b     at x(T0)
D is zero at T0, and its rate just after T0 is B_kl(z, u):  B_kl(z, u) not zero  =>  D not zero just after T0
```

> **TOY CALCULATION (not load bearing)**
>
> This is a toy calculation to help explain the general counterexample above. It is not load bearing and is not required for the proof.
>
> Four parts on a line (one distance coordinate, for the toy only), at the places 0, 1, 3, 4, with the entry 𝒰 = −c Σ_{pairs} 1/|x_a − x_b|, c > 0 chosen for the illustration. Parts 1 and 2 form body k, parts 3 and 4 form body l. At T₀ body l comes apart, its parts taking the velocity differences −u and +u; in the window body k comes apart, its parts taking −z and +z (u, z > 0).
>
> Between parts at distance d the second derivative is H_ab = 2c/d³. So
>
> B_kl(z, u) = 2c·z·u·(1/27 − 1/64 − 1/8 + 1/27) = −115·c·z·u/864,
>
> computed exactly (and again as the mixed derivative of 𝒰 along the two outcomes). It is not zero, so D, zero at T₀, is not zero at the moments of the window just after T₀: whatever the delayed law, the four energy rates there are not all zero. Under the at-once law what acts on k's parts changes with l's parts at T₀, and every rate is zero.

### `coupling_eq_mixed_deriv`

Lean proof: [line 680](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L680)

**What it proves (Theorem B, the derivative form).** At the change, the condition of the integral form is the coupling. For every number n of parts, every real inner-product space E, every 𝒰 whose derivative has a derivative at the arrangement x^α(T₀), every two motions x^α and x^β that are at the same places at T₀ and whose one-sided derivatives just after T₀ are v₀ and v₀ + u, and every list z:
- (1) &nbsp; T ↦ 𝒰′(x^β(T))(z) − 𝒰′(x^α(T))(z) &nbsp; has, just after T₀, the one-sided derivative &nbsp; D²𝒰(x^α(T₀))(u)(z). &nbsp; For z on the parts of K and u on the parts of L this is the coupling &nbsp; B_kl(z, u) = Σ_{a∈K} Σ_{b∈L} z_a·H_ab u_b &nbsp; (L: the set of the parts of l, not the length L; there is no difference between inside and outside L);
- (2) if that function is zero at every moment of a window (T₀, T₀ + τ) with τ > 0 (the second conjunct of [`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595) at every moment of the window), then D²𝒰(x^α(T₀))(u)(z) = 0.

**What is under test.** Nothing of Einstein's: mathematics.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The derivative of 𝒰, as a function of the arrangement, has a derivative at x^α(T₀) | `hU2 : DifferentiableAt ℝ (fderiv ℝ 𝒰) (xα T₀)` | D2 (H2): two continuous derivatives give it |
| G2 | x^β(T₀) = x^α(T₀) | `hplace` | D7: the places do not jump at the change (DEFINITION) |
| G3 | Just after T₀ (within the moments from T₀ on), x^α has the derivative v₀ and x^β has the derivative v₀ + u | `hxα`, `hxβ` | D7 with COL: the velocities just after the change differ by the outcome u of the change of l |

**Derivation.**

1. G1 with G3 and the derivative of a composition along the one-sided motion: T ↦ 𝒰′(x^α(T)) has, just after T₀, the derivative D²𝒰(x^α(T₀))(v₀). With G2 the same holds at x^β(T₀), so T ↦ 𝒰′(x^β(T)) has D²𝒰(x^α(T₀))(v₀ + u).
2. Applied to the fixed list z and subtracted, by linearity: D²𝒰(x^α(T₀))(v₀ + u)(z) − D²𝒰(x^α(T₀))(v₀)(z) = D²𝒰(x^α(T₀))(u)(z). The first conjunct.
3. [`rightDeriv_eq_zero_of_vanish`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L355): a function with a one-sided derivative just after T₀ that is zero at T₀ and on (T₀, T₀ + τ), τ > 0, has that derivative zero (it agrees with the zero function on [T₀, T₀ + τ), and a derivative within the moments from T₀ on is unique). The function of step 2 is zero at T₀ by G2. The second conjunct. ∎

**Result.** The one-sided derivative of T ↦ 𝒰′(x^β(T))(z) − 𝒰′(x^α(T))(z) just after T₀ is D²𝒰(x^α(T₀))(u)(z); and for every τ > 0 with that function zero on (T₀, T₀ + τ), D²𝒰(x^α(T₀))(u)(z) = 0. ∎

**What it means.** If the amount of energy is the same at every moment of the four histories throughout the window, the coupling B_kl(z, u) is zero for every outcome u of l's change and every z that the outcomes of k's change reach. With every list on the parts of k and every list on the parts of l (full spans, H4) that is H_ab = 0 for every part a of k and every part b of l: Theorem B2 (i), [`delayed_law_leaves_no_potential_coupling`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1303).

**How to calculate with it.**

```
INPUT  U       the potential-energy entry; its derivative has a derivative at x(T0)
       u       the outcome of l's change at T0 (velocity differences, zero outside the parts of l)
       z       any list (in Theorem B: an outcome of k's change, zero outside the parts of k)

B(u, z)  :=  the second derivative of U at x(T0), along u, applied to z
          =  sum over parts a of k, b of l:  z_a . H_ab u_b          # the coupling B_kl(z, u)
the rate just after T0 of  U'(x_beta(T)) z - U'(x_alpha(T)) z  is  B(u, z)        (1)
that function zero on a window after T0  =>  B(u, z) = 0                          (2)
```

---

## `delayed_law_leaves_no_potential_coupling`

Lean proof: [line 1303](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1303)

**What it proves (Theorem B2 (i) and (ii); its (iii) is the lemma below).** For every number n of parts, every real inner-product space E of places and every potential-energy entry 𝒰:
- **(i)** For all sets K and L of parts (the parts of bodies k ≠ l; L is the set of the parts of l, not the length L, and there is no difference between inside and outside L), every change of l at T₀ with an outcome set S_l whose span holds every list on L (each outcome u with its history β_u), every window W = (T₀, T₀ + τ) with τ > 0, and, at every moment T of W, the outcome set Z_k(u, T) of a change of k that can occur both in α and in β_u, whose span holds every list on K: if the hypotheses of [`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595) hold at every moment of W and the four rates are zero there, then &nbsp; H_ab(x^α(T₀)) = 0 &nbsp; for every part a of K, every part b of L: q·H_ab p = 0 for all directions p and q. What the present arrangement gives a part of k does not change when a part of l moves.
- **(ii)** With R in addition (what acts on a part a of l is Φ_a(T, x_a(T)) in α and in every β_u, the same Φ_a, with a derivative DΦ_a of (T, y) ↦ Φ_a(T, y) at (T₀, x^α_a(T₀))): for every part a of L, every list u in the span of S_l and every direction q, &nbsp; q·DΦ_a(0, u_a) + D²𝒰(x^α(T₀))(u)(Pi.single a q) = 0, &nbsp; DΦ_a(0, u_a) being ∂_yΦ_a u_a; and so &nbsp; H_ab(x^α(T₀)) = 0 &nbsp; for every two distinct parts a and b of l.

With COL a change of l can occur at every moment of every history, so x^α(T₀) is every arrangement reached. The Lean asks no condition on K and L; their reading as the parts of bodies k ≠ l is the docstring's.

**What is under test.** The premise of a front at the speed of light, together with H1 (his printed (8) and (8a) of p. 846 deny H1 by giving the pattern of clocks and rulers an entry t^λ_σ). It tests no solution of his equations, not his test and not his one fixed number. The burden is on the premise; the observation it stands against is that bodies act on each other.

**Symbols.**
- x^α(T) (`xα T`): the arrangement of α at T; v₀: its one-sided velocity list just after T₀. S_l (`Sl`): the outcome set of l's change at T₀; for u in S_l, x^β_u(T) (`xβ u T`) the arrangement of β_u.
- For (i): Z_k(u, T) (`Zk u T`), the outcomes of k's change at T that can occur both in α and in β_u; vα(T), vβ_u(T), the velocity lists just after T; Fα(T), Fβ_u(T), what acts just after T; Fαk(T, z), Fβk_u(T, z), what acts just after T with, in addition, k's change with outcome z.
- For (ii): Z_α(T) and Z_β(u, T) (`Zα T`, `Zβ u T`), the outcomes of a second change of l at T in α and in β_u; Fα′(T, z), Fβ′_u(T, z), what acts just after T with that second change; Φ_a (`Φ a`), what acts on part a of l as a function of the moment and of a's place; DΦ_a (`DΦ a`), its derivative at (T₀, x^α_a(T₀)).
- 𝒰′(y) = `fderiv ℝ 𝒰 y` and D²𝒰(y) = `fderiv ℝ (fderiv ℝ 𝒰) y`, as in the symbols at the top.

**Given for (i).**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | τ > 0 | `0 < τ` | mathematics: a window |
| G2 | The derivative of 𝒰 has a derivative at x^α(T₀) | `DifferentiableAt ℝ (fderiv ℝ 𝒰) (xα T₀)` | D2 (H2) |
| G3 | x^α has, just after T₀, the derivative v₀ | `HasDerivWithinAt xα v₀ (Set.Ici T₀) T₀` | D7 |
| G4 | For every u of S_l: u is zero outside the parts of l; x^β_u(T₀) = x^α(T₀); and x^β_u has, just after T₀, the derivative v₀ + u | the hypothesis on `Sl` and `xβ` | D7 with COL: the places do not jump, and the outcome u changes the velocities |
| G5 | Every list zero outside the parts of l is in span S_l | the span hypothesis on `Sl` | H4 for l's change at T₀ (full span) |
| G6 | For every u of S_l, every T of W and every z of Z_k(u, T): z is zero outside K | the hypothesis on `Zk` | D7 with COL: a change of k at T |
| G7 | For every u of S_l and every T of W: every list zero outside K is in span Z_k(u, T) | the span hypothesis on `Zk` | H4 asked of the outcomes of k's change that can occur both in α and in β_u: a named hypothesis; it holds when the outcome set of a change is fixed by the changing body's own state (a HYPOTHESIS on COL) |
| G8 | For every u of S_l, every T of W and every part a of K: vα(T)_a = vβ_u(T)_a, Fα(T)_a = Fβ_u(T)_a, and Fαk(T, z)_a = Fβk_u(T, z)_a for every z of Z_k(u, T) | the `hdelay` of Theorem B at every moment of the window | Lemma W, D5 with U: the premise under test, general relativity's, in words: a change of l acts on the other parts only after the light-time (U: DEFINITION) |
| G9 | For every u, every T of W, every z of Z_k(u, T) and every part a outside K: Fαk(T, z)_a = Fα(T)_a and Fβk_u(T, z)_a = Fβ_u(T)_a | the `hothers` of Theorem B at every moment | the class 𝔇 (the premise under test) |
| G10 | For every u of S_l and every T of W, the four rates zero: mismatchPower(Fα(T), 𝒰′(x^α(T)), vα(T)) = 0, mismatchPower(Fβ_u(T), 𝒰′(x^β_u(T)), vβ_u(T)) = 0, and for every z of Z_k(u, T), mismatchPower(Fαk(T, z), 𝒰′(x^α(T)), vα(T) + z) = 0 and mismatchPower(Fβk_u(T, z), 𝒰′(x^β_u(T)), vβ_u(T) + z) = 0 | the rates hypothesis | A3.1 (DEFINITION) with H1, HOLD-E (HYPOTHESIS; words and form ours), H2 (HYPOTHESIS) and H5, NL (HYPOTHESIS, UNTRACED) |

**Given for (ii).**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G11 | G1 to G5, for l's change at T₀ | as in (i) | as in (i) |
| G12 | For every part a of L, (T, y) ↦ Φ_a(T, y) has the derivative DΦ_a at (T₀, x^α_a(T₀)) | `HasFDerivAt (fun r : ℝ × E => Φ a r.1 r.2) (DΦ a) (T₀, xα T₀ a)` | R's first derivatives (R: HYPOTHESIS, UNTRACED); only a derivative at (T₀, x_a(T₀)) is used, no continuity in T |
| G13 | For every T of W and every part a of L: Fα(T)_a = Φ_a(T, x^α_a(T)), and Fβ_u(T)_a = Φ_a(T, x^β_{u,a}(T)) for every u of S_l: the same Φ_a in α and in every β_u | the hypothesis `hR` | R (HYPOTHESIS, UNTRACED) with 𝔇: the inputs of Φ_a are histories before T₀ |
| G14 | For every T of W: every z of Z_α(T), and every z of Z_β(u, T) for every u, is zero outside the parts of l | the hypothesis on `Zα`, `Zβ` | D7 with COL: a second change of l at T, in α and in β_u |
| G15 | For every T of W: every list zero outside the parts of l is in span Z_α(T) and in span Z_β(u, T) for every u | the span hypothesis on `Zα`, `Zβ` | H4 for l's second change |
| G16 | For every T of W: Fα′(T, z) = Fα(T) for every z of Z_α(T), and Fβ′_u(T, z) = Fβ_u(T) for every u and every z of Z_β(u, T) | `hsame` | what acts just after T is not changed by the second change: for l's parts R gives V0; for the other parts 𝔇 gives it |
| G17 | For every T of W: mismatchPower(Fα(T), 𝒰′(x^α(T)), vα(T)) = 0, mismatchPower(Fα′(T, z), 𝒰′(x^α(T)), vα(T) + z) = 0 for every z of Z_α(T), and the same in every β_u with Z_β(u, T) | the rates hypothesis | A3.1 with H1, H2 and H5, as in (i) |

The number of parts, all sets K and L, every delayed law with any dependence on the present velocities in (i), every history, every window and every outcome set with the stated spans are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L.

**Derivation of (i).**

1. Fix a part a of K, a part b of L and directions p, q. The list Pi.single a q is zero outside K, and Pi.single b p is zero outside the parts of l.
2. For an outcome u of S_l and a moment T of W: [`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595), with K, the outcome set Z_k(u, T), the lists of α and β_u at T and 𝒰′α = 𝒰′(x^α(T)), 𝒰′β = 𝒰′(x^β_u(T)); its hypotheses are G6, G8 and G9, and G10 makes its four rates zero. Its second conjunct gives 𝒰′(x^β_u(T)) = 𝒰′(x^α(T)) on span Z_k(u, T), which holds Pi.single a q (G7). So &nbsp; T ↦ 𝒰′(x^β_u(T))(Pi.single a q) − 𝒰′(x^α(T))(Pi.single a q) &nbsp; is zero at every moment of W.
3. [`coupling_eq_mixed_deriv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L680), its second conjunct, with z = Pi.single a q and the outcome u (G1 to G4): &nbsp; D²𝒰(x^α(T₀))(u)(Pi.single a q) = 0 &nbsp; for every u of S_l.
4. u ↦ D²𝒰(x^α(T₀))(u)(Pi.single a q) is linear and continuous; it vanishes on S_l, so on span S_l ([`clm_zero_on_span`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1206)), which holds Pi.single b p (G5): &nbsp; q·H_ab(x^α(T₀)) p = 0. ∎

**Derivation of (ii).**

5. Fix a part a of L, an outcome u of S_l and a direction q. At every moment T of W, [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) for body l, in α (the lists Fα(T), Fα′(T, ·), vα(T), 𝒰′(x^α(T)), the outcome set Z_α(T)) and, separately, in β_u: its hypotheses are G14, G16 and G17, and its full span is G15. Its second conjunct with G13: &nbsp; q·Φ_a(T, x^α_a(T)) = −𝒰′(x^α(T))(Pi.single a q) &nbsp; and &nbsp; q·Φ_a(T, x^β_{u,a}(T)) = −𝒰′(x^β_u(T))(Pi.single a q). No outcome common to α and β_u is needed: each history is compared with itself plus a second change of l.
6. So the function &nbsp; T ↦ q·(Φ_a(T, x^β_{u,a}(T)) − Φ_a(T, x^α_a(T))) + 𝒰′(x^β_u(T))(Pi.single a q) − 𝒰′(x^α(T))(Pi.single a q) &nbsp; is zero at every moment of W, and zero at T₀, where the places agree (G4).
7. Its one-sided derivative just after T₀: by G12 and the derivative of a composition, T ↦ Φ_a(T, x^α_a(T)) has DΦ_a(1, v₀_a), and (G4) T ↦ Φ_a(T, x^β_{u,a}(T)) has DΦ_a(1, v₀_a + u_a); their difference is DΦ_a(0, u_a). The first conjunct of [`coupling_eq_mixed_deriv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L680) gives the rest. Altogether: &nbsp; q·DΦ_a(0, u_a) + D²𝒰(x^α(T₀))(u)(Pi.single a q).
8. [`rightDeriv_eq_zero_of_vanish`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L355) with steps 6 and 7: that derivative is zero, for every u of S_l. It is linear and continuous in u, so it is zero on span S_l ([`clm_zero_on_span`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1206)): the first conjunct of (ii).
9. For a part b of L with b ≠ a, the list u = Pi.single b p is in span S_l (G5) and its entry at a is zero, so DΦ_a(0, 0) = 0 and what is left is &nbsp; D²𝒰(x^α(T₀))(Pi.single b p)(Pi.single a q) = q·H_ab(x^α(T₀)) p = 0. ∎

**Result.** (i) For every part a of K, every part b of L and all directions p, q: D²𝒰(x^α(T₀))(Pi.single b p)(Pi.single a q) = 0. (ii) For every part a of L, every u in span S_l and every q: q·DΦ_a(0, u_a) + D²𝒰(x^α(T₀))(u)(Pi.single a q) = 0; and for every two distinct parts a and b of L and all p, q: D²𝒰(x^α(T₀))(Pi.single b p)(Pi.single a q) = 0. ∎

**(iii), arrangement by arrangement: the lemma [`no_coupling_no_action`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1126) below.** At every arrangement reached at which (i) holds between body k and every other body (with COL, every arrangement reached), the lemma, with the bodies as the groups, gives: the present arrangement gives k no total push, Σ_{a∈K} ∇_a𝒰 = 0 (two or more distance coordinates), and no total turning about every point, Σ_{a∈K} (x_a − o) ∧ ∇_a𝒰 = 0 (three or more); and (i) itself says that what the present arrangement gives a part of k does not change as a part of another body moves. Both hold at each arrangement by itself. Where (i) and (ii) hold for every two distinct parts, the lemma, with each part its own group, gives 𝒰′ = 0 there, and on a connected open set of such arrangements 𝒰 is constant. These are statements about 𝒰, that is, about what the present arrangement gives (−∇𝒰).

**What it means, at exactly its strength.** The hypotheses, named before the sentence: only the bodies and light hold energy, with the potential energy a function of the places at that moment (H1, H2: HYPOTHESES); A4 (IMPORT); a change that the earlier state does not fix can occur in any body at any moment, sends out no light or light that holds its amount in flight, and has outcomes, fixed by that body's own state, in every direction (COL; H5, UNTRACED; H4, HYPOTHESIS, supplied by special relativity at a place for every body whose momentum in the named time is not zero, in exact instances); V0 for the second clause and R for the third, both UNTRACED. Then:

Under a law in which a change of a body acts on the other bodies only after the time light takes (the premise under test), the amount of energy is the same at every moment only if, at every arrangement reached, what the present arrangement gives the parts of each body does not change as any other body moves and gives that body no total push and no total turning: **no body acts on another through the potential energy**; where what acts does not depend on the present velocities, **no body acts on another at all**; and where each part responds where it is, **nothing acts on anything**.

- *No body acts on another at all* needs V0 (H3, UNTRACED). With V0 and full spans for every body at every moment, [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) makes what acts on the parts of a body equal to −∇_a𝒰 of the arrangement at that moment, and the lemma gives that body no total push and no total turning: then no body acts on another, and (with A4) no body changes the momentum or the angular momentum of another. This is the transitive argument through those two Lean statements, made explicit; it has no Lean statement of its own. Without V0 it does not follow: a delayed coupling F_a = v_a × B_a, with B_a built from the earlier states of the parts of other bodies, does no work, meets every hypothesis here, keeps the amount of energy, and lets bodies act on each other.
- *Nothing acts on anything* needs R (HYPOTHESIS, UNTRACED), which supplies V0 for the parts it covers, and (ii) for every body: then 𝒰′ = 0 at every arrangement reached (the lemma's (3)), and [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) gives F_a = −∇_a𝒰 = 0.
- The push needs two or more distance coordinates, the turning three or more; both hold at each arrangement by itself, with nothing asked between two other groups.

Under the premise, then, the conservation of the amount of energy excludes coupling, not motion: where the absence of motion comes from is the circumstance itself ([`circumstance_implies_no_motion`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L296)).

**The premise of general relativity this touches.** That a change has a front at the speed of light, named in words (a change between separated bodies carried at the speed of light). Under the hypotheses above, it leaves no body acting on another through the potential energy, at every arrangement reached; with V0, nothing acting between bodies; with R, nothing acting on anything; against the observation that bodies act on each other (OBSERVED; no primary observation cited in the derivation). The burden is on the premise. Without H1 none of this follows: the premise keeps the balances only by giving the pattern of clocks and rulers energy and momentum of its own, which is what Einstein's printed (8) and (8a) of p. 846 do.

**The observation that could decide.** Whether a body's motion responds to a change of another body at a distance before light could cross between them, at the level of what acts on it; and a calibrated absorber's gain or recoil as such a change is registered, with every other transfer accounted for. No such observation is on file.

**What it does not show.** As the Lean file states it:
- *No body acts on another at all* as one Lean statement: it is the transitive argument above, through [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) and [`no_coupling_no_action`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1126). Without V0 it does not follow.
- Whether the conservation of the energy, the momentum and the angular momentum together excludes every coupling that depends on the present velocities: not computed.
- The general proof of H4 for every body whose momentum in the named time is not zero: exact instances only; this theorem takes H4 as a hypothesis. Without H4: Corollary B1's edge, H_ab = ρ_aα_b + β_aρ_b between bodies at rest in the named time (in this physics proof only).
- Each body's own term (near each arrangement of a connected open set on which (i) holds, 𝒰 is a sum of a term for each body plus a constant): not written in Lean; no target asks for it.
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given the entry 𝒰 and an arrangement reached:

```
INPUT  U          the potential-energy entry, two continuous derivatives
       x          an arrangement reached; the parts grouped into bodies

H_ab(x)  := the second derivative of U in the places of part a and part b, at x
(i)      under the premise, with H1, H2, A4, H5, COL and H4:
         the amount of energy is the same at every moment only if H_ab(x) = 0 for every two parts of different bodies
lemma    then, for every body k:  sum over a in K of grad_a U(x) = 0                         (two or more distance coordinates)
                                  sum over a in K of (x_a - o) ^ grad_a U(x) = 0, every o    (three or more)
(ii)     with R:  H_ab(x) = 0 for every two distinct parts; then grad U(x) = 0
read back: an entry with H_ab(x) not zero between parts of different bodies, at an arrangement reached,
           breaks the conservation of the amount of energy under the premise
```

### `no_coupling_no_action`

Lean proof: [line 1126](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1126)

**What it proves (the lemma of Theorem B2: no coupling, no push and no turning from the potential energy).** Pure mathematics. For every number n of parts, every grouping g of the parts (any groups: the bodies, or each part on its own), every real inner-product space E of finitely many distance coordinates, and every 𝒰 with two continuous derivatives on an open set 𝒪 of arrangements and unchanged there by a common shift and by a common turn about every point:
- (1) with two or more distance coordinates: at every arrangement y of 𝒪 and for every group G such that the second derivative of 𝒰 at y between every part of G and every part outside G is zero (H_ab(y) = 0), the total of what the present arrangement gives the parts of G is zero: Σ_{a in G} ∇_a𝒰(y) = 0, in components Σ_{a in G} 𝒰′(y)(Pi.single a w) = 0 for every w;
- (2) with three or more distance coordinates (three: the case the author allows): at every such arrangement and group, the total turning about every point o is zero: Σ_{a in G} momentAB(e, e′, y_a − o, ∇_a𝒰(y)) = 0 for all directions e, e′ (with three distance coordinates, the components of Σ_{a in G} (y_a − o) × ∇_a𝒰(y) = 0);
- (3) with two or more: at every arrangement of 𝒪 at which every two distinct parts are uncoupled (H_ab(y) = 0 for a ≠ b), the derivative of 𝒰 is zero; and if that holds at every arrangement of a connected 𝒪, 𝒰 is constant on 𝒪.

So, at every arrangement at which a body is uncoupled from the other parts, the present arrangement gives that body no total push and no total turning: no body acts on another through the potential energy. That what the present arrangement gives a part of G does not change as a part outside G moves is the hypothesis H_ab = 0 itself. These are statements about 𝒰; they become statements about what acts only where what acts is −∇𝒰: with V0 (UNTRACED) and full spans, by [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484). Without V0 they say nothing about what acts.

**What is under test.** Nothing of Einstein's: pure mathematics.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | E has finitely many distance coordinates | `[FiniteDimensional ℝ E]` | the class |
| G2 | 𝒰 has two continuous derivatives on 𝒪, and 𝒪 is open | `hU : ContDiffOn ℝ 2 𝒰 𝒪`, `h𝒪 : IsOpen 𝒪` | D2 (H2); 𝒪 open: DEFINITION of the domain (it carries only the regularity and the invariances near each arrangement) |
| G3 | For every arrangement y of 𝒪, every direction u and every t: 𝒰(y + t·(u, …, u)) = 𝒰(y) | `hshift` | D2: DEFINITION of a closed system (a common shift), as in [`forces_sum_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/Moving.lean#L165) |
| G4 | For every arrangement y of 𝒪, every skew map A (A p·q = −p·A q), every point o and every t: 𝒰 of the arrangement turned, every place y_i taken to o + exp(tA)(y_i − o), is 𝒰(y) | `hrot` | D2: DEFINITION of a closed system (a common turn about every point), as in [`torques_sum_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L911) |
| G5 | The common turn: y ↦ o + exp(tA)(y − o) | definition [`rotAbout`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L857) | DEFINITION |
| G6 | The (e, e′) component of the moment of the vector F at the arm y: momentAB(e, e′, y, F) = (e·y)(e′·F) − (e′·y)(e·F) | definition [`momentAB`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L851) | DEFINITION; with three distance coordinates and an orthonormal pair e, e′, the component of y × F along e × e′ |
| G7 | For (1) and (2), at the arrangement y and the group G: D²𝒰(y)(Pi.single b p)(Pi.single a q) = 0 for every part a of G, every part b outside G and all p, q | the antecedent of (1) and (2) | in Theorem B2: (i), between a body and every other body |
| G8 | For (2): Grad_c, vectors with Grad_c·w = 𝒰′(y)(Pi.single c w) for every part c and every w (Grad_c = ∇_c𝒰(y)) | the antecedent `Grad` of (2) | DEFINITION of ∇_c𝒰 |
| G9 | For (3): at y, D²𝒰(y)(Pi.single b p)(Pi.single a q) = 0 for every two distinct parts a, b and all p, q; for its last claim, at every arrangement of 𝒪, and 𝒪 connected | the antecedents of (3); `IsPreconnected 𝒪` | in Theorem B2: (i) with (ii); 𝒪 connected: DEFINITION of the domain, for the last claim of (3) only |
| G10 | For (1) and (3): two or more distance coordinates; for (2): three or more | `2 ≤ Module.finrank ℝ E`, `3 ≤ Module.finrank ℝ E` | what each step needs |

The turn generator on the pair of directions e, e′ enters the step [`no_coupling_at`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L912): A_{e,e′}y = (e·y) e′ − (e′·y) e (definition [`turnGen`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L719), written out by [`turnGen_apply`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L723)). The number of parts, the grouping, the entry of the class and the open set are any.

**Derivation.** Steps 1 to 7 are the pointwise core, [`no_coupling_at`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L912): at an arrangement x of 𝒪 taken by itself, with the second derivatives between a group G and the parts outside G zero at x (G7) and nothing asked between two other groups, (2 or more coordinates) 𝒰′(x)(w on the parts of G, zero elsewhere) = 0 for every w, and (3 or more) 𝒰′(x)(A_{p,q}x_c on the parts c of G, zero elsewhere) = 0 for all p, q. Write D1 = 𝒰′(x) and D2 = D²𝒰(x).

1. *The shift identity* ([`shift_identity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L783)): Σ_c 𝒰′(y)(Pi.single c w) = 0 for every direction w and every arrangement y of 𝒪, from G3. It calls [`forces_sum_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/Moving.lean#L165), which is stated on the coordinate space of three distance coordinates, on the slice of the arrangement along w: a transitive argument, in which that coordinate space is used only because that theorem is stated on it; the identity holds in every real inner-product space of places.
2. *The turn identity* ([`turn_identity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L807)): Σ_c 𝒰′(y)(Pi.single c (A_{e,e′}y_c)) = 0 for all e, e′, from G4. It calls [`torques_sum_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L911) with the vectors −∇_c𝒰 (each exists: a space of finitely many distance coordinates is complete).
3. *Their derivatives at x.* Two continuous derivatives make D2 symmetric. The shift identity holds on a neighbourhood of x, so its derivative at x is zero: D2(h)(w, …, w) = 0 for every list h and every w. The turn identity likewise: D1(A_{e,e′}h) + D2(h)(A_{e,e′}x) = 0 for every list h, A applied to every entry.
4. *Across the group's edge* ([`cross_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L831), [`cross_in_out`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L866)): with G7 and the symmetry, D2(h₁)(h₂) = 0 whenever h₁ is zero outside G and h₂ zero on G, or the reverse.
5. *The turning of G alone* (the Lean proof's step 2): splitting h and A_{e,e′}x into their parts on G and off G, step 4 leaves D1(A_{e,e′}h on G) + D2(h)(A_{e,e′}x on G) = 0 for every list h.
6. *The shift of G alone* (the Lean proof's step 3): take h = δ on the parts of G, zero elsewhere. Then D2(h)(A_{e,e′}x on G) = D2((δ, …, δ))(A_{e,e′}x on G) − D2(δ off G)(A_{e,e′}x on G) = 0 − 0 (step 3 with the symmetry; step 4). So D1(A_{e,e′}δ on G) = 0 for all e, e′, δ.
7. *(1), the push.* With two or more distance coordinates every direction w has a nonzero δ with δ·w = 0 ([`exists_ne_zero_perp`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L743)). Then A_{δ,w}δ = (δ·δ)w − (w·δ)δ = |δ|²w, and step 6 gives |δ|²·D1(w on G) = 0, so D1(w on G) = 0. *(2), the turning.* With three or more, for every p and q there is a unit r perpendicular to both ([`exists_unit_perp_two`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L759)), and A_{p,q} = A_{r,q}A_{p,r} − A_{p,r}A_{r,q} ([`turnGen_bracket`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L729)). Step 5 with (e, e′, h) = (r, q, A_{p,r}x on G) and with (p, r, A_{r,q}x on G), the symmetry of D2, and subtraction: D1(A_{p,q}x_c on the parts c of G) = 0.

Then the lemma:

8. (1): a sum over the parts of a group is the derivative applied to the list restricted to that group ([`sum_group_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L853)): Σ_{c in G} 𝒰′(y)(Pi.single c w) = 𝒰′(y)(w on G) = 0 by step 7.
9. (2): with G8, momentAB(e, e′, y_c − o, Grad_c) = Grad_c·A_{e,e′}(y_c − o) = 𝒰′(y)(Pi.single c (A_{e,e′}y_c)) − 𝒰′(y)(Pi.single c (A_{e,e′}o)). Added over G (step 8's regrouping): the turning of G about the origin, zero by step 7, minus the push of G along A_{e,e′}o, zero by step 8.
10. (3): with each part its own group, step 8 gives 𝒰′(y)(Pi.single a w) = 0 for every part a and every w, so 𝒰′(y) = 0. If that holds at every arrangement of a connected open 𝒪, 𝒰 is constant there (Mathlib's `IsOpen.is_const_of_fderiv_eq_zero`). ∎

The push (step 7, and the single parts of step 10) needs two or more distance coordinates; with fewer it fails: for parts a and b of different groups, 𝒰 = c(x_a − x_b) on a line has H = 0 and a push that is not zero. The turning of step 7 needs three or more and the symmetry of the second derivative; with two distance coordinates the turns commute.

**Result.** (1) With two or more distance coordinates, for every y of 𝒪 and every group G with G7: Σ_{c in G} 𝒰′(y)(Pi.single c w) = 0 for every w. (2) With three or more, for every y of 𝒪, every G with G7 and every list Grad with G8: Σ_{c in G} momentAB(e, e′, y_c − o, Grad_c) = 0 for all o, e, e′. (3) With two or more: for every y of 𝒪 at which G9 holds, 𝒰′(y) = 0; and if 𝒪 is connected and G9 holds at every arrangement of 𝒪, 𝒰(y) = 𝒰(y′) for all y, y′ of 𝒪. ∎

**What it means.** The second derivatives across a group's edge are what let the rest of the arrangement push or turn that group. Where they are zero at an arrangement, the closed system's shift and turn leave the group no total push (two or more distance coordinates) and no total turning (three or more), at that arrangement by itself: no open set, no connected set and no path are needed for (1) and (2). The open set serves only the regularity and the invariances near the arrangement, and connectedness only the claim that 𝒰 is constant.

**How to calculate with it.**

```
INPUT  U       an entry with two continuous derivatives near the arrangement y,
               unchanged by a common shift and by a common turn about every point
       G       a group of parts (a body; or each part its own group)

check:  H_ab(y) = 0  for every part a of G and every part b outside G
then:   sum over a in G of grad_a U(y) = 0                             (1)  two or more distance coordinates
        sum over a in G of (y_a - o) ^ grad_a U(y) = 0, for every o     (2)  three or more
with every part its own group, and the check for every two distinct parts:  U'(y) = 0      (3)
```

---

## `noPotentialCoupling_ii_diffY`

Lean proof: [line 2139](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L2139)

**What it proves (Theorem B2 (ii), with no derivative in the moment asked).** The statement of (ii) of [`delayed_law_leaves_no_potential_coupling`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1303), word for word, but for the regularity of R: in the place of a derivative DΦ_a of (T, y) ↦ Φ_a(T, y) at (T₀, x^α_a(T₀)), jointly in the moment and the place, it asks DiffY(Φ_a, D_a, T₀, x^α_a(T₀)) for every part a of L, and DΦ_a(0, u_a) becomes D_a(u_a). For every number n of parts, every real inner-product space E of places and every potential-energy entry 𝒰: for every part a of L, every list u in the span of S_l and every direction q, &nbsp; q·D_a(u_a) + D²𝒰(x^α(T₀))(u)(Pi.single a q) = 0, &nbsp; and so &nbsp; H_ab(x^α(T₀)) = 0 &nbsp; for every two distinct parts a and b of L. L is the set of the parts of l, not the length L; there is no difference between inside and outside L.

**Which theorem it extends, and how.** (ii) of `delayed_law_leaves_no_potential_coupling` asks a derivative of (T, y) ↦ Φ_a(T, y) at (T₀, x^α_a(T₀)) jointly in the moment and the place (its G12), and so a derivative of Φ_a in the moment at T₀. DiffY asks none. That joint derivative gives DiffY, with D_a h = DΦ_a(0, h) ([`diffY_of_joint`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1912)), so (ii) is this theorem's instance; the Lean file checks it, word for word, by an `example` that stands directly after the theorem and is elaborated at every build. The regularity that the derivation asks after its independent check (Φ_a and its derivative in the place continuous in the moment and the place, and no derivative in the moment) gives DiffY too ([`diffY_of_cont_partial`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1940)), with less asked than it writes. Neither of those two regularities contains the other (the Lean file's words), and each gives DiffY: this theorem is stronger than (ii), and at least as strong as the derivation in its regularity.

**What is under test.** As in (ii): the premise of a front at the speed of light, together with H1 (his printed (8) and (8a) of p. 846 deny H1 by giving the pattern of clocks and rulers an entry t^λ_σ). It tests no solution of his equations, not his test and not his one fixed number. Under the premise under test a change of another body at T₀ − τ enters what the delayed law gives a part at T₀, so what acts on that part can have a kink in the moment at T₀ (the Lean file's reading): the joint derivative of (ii) leaves such laws out, and DiffY does not.

**Symbols.** As for (ii) in the section of `delayed_law_leaves_no_potential_coupling`: x^α(T), v₀, S_l, x^β_u(T), Z_α(T), Z_β(u, T), vα(T), vβ_u(T), Fα(T), Fβ_u(T), Fα′(T, z), Fβ′_u(T, z), Φ_a, W = (T₀, T₀ + τ), 𝒰′ and D²𝒰. Besides:
- D_a (`D a`): a continuous linear map on E, for every part a.
- DiffY(Φ, D, T₀, x₀) (definition [`DiffY`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1904)): the map (T, y, y′) ↦ Φ(T, y′) − Φ(T, y), what acts at the place y′ minus what acts at the place y at the same moment T, has at (T₀, x₀, x₀) the derivative (t, h, h′) ↦ D(h′ − h). In words: for moments T near T₀ and places y, y′ near x₀, &nbsp; Φ(T, y′) − Φ(T, y) = D(y′ − y) + a remainder &nbsp; whose ratio to the largest of |T − T₀|, |y − x₀| and |y′ − x₀| tends to zero (the definition of a derivative; exact). Adding to Φ any function of the moment alone changes nothing in it: it asks no derivative of Φ in the moment, and Φ may have a kink in T at T₀.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | τ > 0 | `0 < τ` | mathematics: a window |
| G2 | The derivative of 𝒰 has a derivative at x^α(T₀) | `DifferentiableAt ℝ (fderiv ℝ 𝒰) (xα T₀)` | D2 (H2) |
| G3 | x^α has, just after T₀, the derivative v₀ | `HasDerivWithinAt xα v₀ (Set.Ici T₀) T₀` | D7 |
| G4 | For every u of S_l: u is zero outside the parts of l; x^β_u(T₀) = x^α(T₀); and x^β_u has, just after T₀, the derivative v₀ + u | the hypothesis on `Sl` and `xβ` | D7 with COL: the places do not jump, and the outcome u changes the velocities |
| G5 | Every list zero outside the parts of l is in span S_l | the span hypothesis on `Sl` | H4 for l's change at T₀ (full span) |
| G6 | For every part a of L: DiffY(Φ_a, D_a, T₀, x^α_a(T₀)) | `∀ a ∈ L, DiffY (Φ a) (D a) T₀ (xα T₀ a)` | R's regularity, with no derivative in the moment: HYPOTHESIS, UNTRACED with R |
| G7 | For every T of W and every part a of L: Fα(T)_a = Φ_a(T, x^α_a(T)), and Fβ_u(T)_a = Φ_a(T, x^β_{u,a}(T)) for every u of S_l: the same Φ_a in α and in every β_u | the hypothesis `hR` | R (HYPOTHESIS, UNTRACED) with 𝔇: the inputs of Φ_a are histories before T₀ |
| G8 | For every T of W: every z of Z_α(T), and every z of Z_β(u, T) for every u of S_l, is zero outside the parts of l | the hypothesis on `Zα`, `Zβ` | D7 with COL: a second change of l at T, in α and in β_u |
| G9 | For every T of W: every list zero outside the parts of l is in span Z_α(T) and in span Z_β(u, T) for every u of S_l | the span hypothesis on `Zα`, `Zβ` | H4 for l's second change |
| G10 | For every T of W: Fα′(T, z) = Fα(T) for every z of Z_α(T), and Fβ′_u(T, z) = Fβ_u(T) for every u of S_l and every z of Z_β(u, T) | `hsame` | what acts just after T is not changed by the second change: for l's parts R gives V0; for the other parts 𝔇 gives it |
| G11 | For every T of W: mismatchPower(Fα(T), 𝒰′(x^α(T)), vα(T)) = 0, mismatchPower(Fα′(T, z), 𝒰′(x^α(T)), vα(T) + z) = 0 for every z of Z_α(T), and the same in every β_u, u of S_l, with Z_β(u, T) | the rates hypothesis | A3.1 (DEFINITION) with H1, HOLD-E (HYPOTHESIS; words and form ours), H2 (HYPOTHESIS) and H5, NL (HYPOTHESIS, UNTRACED) |

The number of parts, every set L, every delayed law with R and G6, every history, every window and every outcome set with the stated spans are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L.

**Derivation.** Steps 5 to 9 of the derivation of (ii) in the section of `delayed_law_leaves_no_potential_coupling`, with step 7 taken through DiffY.

1. Fix a part a of L, an outcome u of S_l and a direction q. At every moment T of W, [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) for body l, in α and, separately, in β_u: its hypotheses are G8, G10 and G11, and its full span is G9. Its second conjunct with G7: &nbsp; q·Φ_a(T, x^α_a(T)) = −𝒰′(x^α(T))(Pi.single a q) &nbsp; and &nbsp; q·Φ_a(T, x^β_{u,a}(T)) = −𝒰′(x^β_u(T))(Pi.single a q).
2. So the function &nbsp; T ↦ q·(Φ_a(T, x^β_{u,a}(T)) − Φ_a(T, x^α_a(T))) + 𝒰′(x^β_u(T))(Pi.single a q) − 𝒰′(x^α(T))(Pi.single a q) &nbsp; is zero at every moment of W, and zero at T₀, where the places agree (G4).
3. Its one-sided derivative just after T₀. The step [`diffY_along`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1991): along two motions at the same place at T₀, with one-sided velocities vα and vβ just after T₀, DiffY gives T ↦ Φ(T, x^β(T)) − Φ(T, x^α(T)) the one-sided derivative D(vβ − vα), by the derivative of a composition: the curve T ↦ (T, x^α(T), x^β(T)) has, just after T₀, the derivative (1, vα, vβ), and the derivative of DiffY takes it to D of the difference of its last two entries; its first entry enters nothing. Here, with G6 and the places and velocities of G3 and G4, the first difference has the one-sided derivative D_a((v₀_a + u_a) − v₀_a) = D_a(u_a), and q·D_a(u_a) after the product with q. The first conjunct of [`coupling_eq_mixed_deriv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L680) (G2, G3, G4) gives the rest. Altogether: &nbsp; q·D_a(u_a) + D²𝒰(x^α(T₀))(u)(Pi.single a q).
4. [`rightDeriv_eq_zero_of_vanish`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L355) with G1 and step 2: that derivative is zero, for every u of S_l. It is linear and continuous in u, so it is zero on span S_l ([`clm_zero_on_span`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1206)): the first conjunct.
5. For a part b of L with b ≠ a, the list u = Pi.single b p is in span S_l (G5) and its entry at a is zero, so D_a(0) = 0, and what is left is &nbsp; D²𝒰(x^α(T₀))(Pi.single b p)(Pi.single a q) = q·H_ab(x^α(T₀)) p = 0. ∎

The two steps that give DiffY, each for every real normed space, every Φ and every x₀:
- [`diffY_of_joint`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1912): if (T, y) ↦ Φ(T, y) has the derivative DΦ at (T₀, x₀), then DiffY(Φ, D, T₀, x₀) with D h = DΦ(0, h). The map (T, y, y′) ↦ Φ(T, y′) − Φ(T, y) is Φ after (T, y, y′) ↦ (T, y′) minus Φ after (T, y, y′) ↦ (T, y); by the derivative of a composition its derivative at (T₀, x₀, x₀) is (t, h, h′) ↦ DΦ(t, h′) − DΦ(t, h) = DΦ(0, h′ − h).
- [`diffY_of_cont_partial`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1940): if, at every moment and place (T, y) near (T₀, x₀), Φ(T, ·) has at y a derivative D′(T, y) in the place, and (T, y) ↦ D′(T, y) is continuous at (T₀, x₀), then DiffY(Φ, D′(T₀, x₀), T₀, x₀). For ε > 0, take a ball about (T₀, x₀) on which D′ stays within ε/2 of D′(T₀, x₀); at each moment T of it, the mean-value inequality in the place gives |Φ(T, y′) − Φ(T, y) − D′(T₀, x₀)(y′ − y)| ≤ (ε/2)|y′ − y| ≤ ε times the largest of |T − T₀|, |y − x₀| and |y′ − x₀|. No derivative in T, and no continuity of Φ itself, is asked.

**Result.** For every part a of L, every u in span S_l and every direction q: q·D_a(u_a) + D²𝒰(x^α(T₀))(u)(Pi.single a q) = 0; and for every two distinct parts a and b of L and all p, q: D²𝒰(x^α(T₀))(Pi.single b p)(Pi.single a q) = 0. ∎

**What it means.** Under a law in which a change of a body acts on the other bodies only after the time light takes (the premise under test), with each part of l responding where it is (R) and no derivative of what acts in the moment of the change asked, the amount of energy is the same at every moment (with H1 and the other hypotheses of G11) only if, at the arrangement of the change, no two distinct parts of l are coupled through the potential energy: H_ab = 0. With COL that arrangement is every arrangement reached. What the section of `delayed_law_leaves_no_potential_coupling` draws from (ii) holds with this theorem in the place of (ii), under the hypotheses named there: with (i) between each body and every other body, and this theorem for every body, the lemma [`no_coupling_no_action`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1126), its (3) (two or more distance coordinates), gives 𝒰′ = 0 at every arrangement reached, and [`at_once_from_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L484) gives F_a = −∇_a𝒰 = 0: where each part responds where it is, with the regularity DiffY, **nothing acts on anything**. That is the transitive argument through those Lean statements, made explicit; it has no Lean statement of its own.

**The premise of general relativity this touches.** That a change has a front at the speed of light, named in words. With H1, COL with full spans and R with DiffY, it leaves no coupling through the potential energy among the parts of a body, at every arrangement reached, now with no derivative of what acts in the moment of the change asked: a kink in the moment at T₀, which a change of another body can put into what acts on a part under the premise, is not excluded. Against the observation that bodies act on each other (OBSERVED; no primary observation cited in the derivation), the burden is on the premise. Without H1 none of this follows: the premise keeps the balances only by giving the pattern of clocks and rulers energy of its own, which is what Einstein's printed (8) and (8a) of p. 846 do.

**The observation that could decide.** As for (ii): whether a body's motion responds to a change of another body at a distance before light could cross between them, at the level of what acts on it; and a calibrated absorber's gain or recoil as such a change is registered, with every other transfer accounted for. No such observation is on file.

**What it does not show.**
- That a given delayed law meets G6: DiffY is a hypothesis, R's regularity (UNTRACED with R).
- What the section of `delayed_law_leaves_no_potential_coupling` lists for (ii): the general proof of H4, and whether the conservation of the energy, the momentum and the angular momentum together excludes every coupling that depends on the present velocities (not computed).
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given what acts on the parts of l as a function of the moment and the place, and the arrangement of the change:

```
INPUT  Phi_a(T, y)    what acts on part a of l at the place y and the moment T (under R), for the parts a of l
       x(T0), u       the arrangement at the change of l at T0, and an outcome u of that change (zero outside the parts of l)
       U              the potential-energy entry

DiffY at (T0, x_a(T0)):  Phi_a(T, y') - Phi_a(T, y) = D_a (y' - y) + a remainder small against
                         the largest of |T - T0|, |y - x_a(T0)|, |y' - x_a(T0)|
                         (no derivative in T asked: Phi_a may have a kink in T at T0)
identity:  q . D_a u_a + D2U(x(T0))(u)(Pi.single a q) = 0     for every part a of l, every u in span S_l, every q
so:        H_ab(x(T0)) = 0     for every two distinct parts a, b of l
read back: if the identity fails for some a, u, q, then with G1 to G10 the rates of G11 are not all zero:
           the amount of energy is not the same at every moment in some history of the comparison
```

---

## `delayed_law_breaks_momentum`

Lean proof: [line 1623](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1623)

**What it proves (Theorem B′).** Every delayed law in which a part responds where it is breaks the conservation of momentum after a change the earlier state does not fix. The setting: the history α and the history β, the same up to T₀, with a change of body l (parts L; L is the set of the parts of l, not the length L, and there is no difference between inside and outside L) at T₀; places x, momenta p and what acts F, per part and moment; a window (T₀, T₀ + τ). For every number n of parts and every real normed space E of places:
- **(a)** On the window W_l (τ the least light-time between a part of l and any other part, l's own parts included), with R for everything that acts on the parts of l: if the total momentum is the same at every moment in α and in β, the two agree before the change, and the parts outside l have the same momenta in both on the window, then &nbsp; Σ_{a∈L} [Φ_a(T, x^β_a(T)) − Φ_a(T, x^α_a(T))] = 0 &nbsp; at every moment of the window.
- **(b)** With the derivatives DΦ_a of Φ_a at (T₀, x_a(T₀)) and the outcome u of the change (velocities v₀ just after T₀ in α and v₀ + u in β): &nbsp; Σ_{a∈L} DΦ_a(0, u_a) = 0, &nbsp; that is Σ_{a∈L} ∂_yΦ_a(T₀, x_a(T₀)) u_a = 0, for every outcome u, each with its history β.
- **(c)** For every set L, all factors ρ_a ≠ 0 and all continuous linear maps D_a on E: (Σ_{a∈L} D_a u_a = 0 for every list u zero outside the set L with Σ_{a∈L} ρ_a u_a = 0) exactly when D_a = ρ_aΓ for one map Γ and every part a of L. With the outcomes confined to S_l = {u : Σ_{a∈L} ρ_a u_a = 0} (for a body at rest coming apart into its parts in one way, ρ_a the parts' energies after the change), (b) holds for every u of S_l exactly when ∂_yΦ_a = ρ_aΓ; a larger span asks more.
- **(d)** The same argument on the window W of Theorem B (τ the least light-time between a part of l and a part outside l), with R only for what the parts outside l give the parts of l (Φ_a), and what the parts of l give each other (I_a) adding to zero at every moment: the same conclusion as (a). (a) is the instance of (d) with I = 0.

**What is under test.** The premise of a front at the speed of light, together with HOLD-P (his printed (8) and (8a) give the pattern of clocks and rulers a momentum t^λ_σ of its own); not his test, not his one fixed number, not a solution of his equations. The burden is on the premise.

**Symbols.**
- x^α_a(T), x^β_a(T) (`xα a T`, `xβ a T`), p^α_a(T), p^β_a(T), F^α_a(T), F^β_a(T): places, momenta and what acts in α and in β, per part and moment (here the part comes first).
- Φ_a(T, y) (`Φ a T y`): what acts on part a of l from what R allows (in (d), from the parts outside l), as a function of the moment and of a's place. I^α_a(T), I^β_a(T): in (d), what the parts of l give part a.
- DΦ_a (`DΦ a`): the derivative of (T, y) ↦ Φ_a(T, y) at (T₀, x^α_a(T₀)); DΦ_a(0, u_a) is its derivative in the place alone along u_a.
- ρ_a, D_a, Γ: for (c), factors and continuous linear maps on E.

**Given for (a).**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | For every T of the window and every part a of L: F^α_a(T) = Φ_a(T, x^α_a(T)) and F^β_a(T) = Φ_a(T, x^β_a(T)) | `hR` | R: HYPOTHESIS, UNTRACED. A part responds where it is, at that moment, with no memory of its own history after the change; its inputs, the other parts' histories up to the light-times, are histories before T₀ on the window (the class 𝔇, the premise under test). R's exclusion of a part's memory of its own history is needed: with that memory the momentum can be kept on the window, while the amount of energy still fails ([`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595)) |
| G2 | For every part a and every T of the window: p^α_a has at T the derivative F^α_a(T), and p^β_a has F^β_a(T) | `hp` | A4 (IMPORT) |
| G3 | Σ_a p^α_a(T) = Σ_a p^α_a(T′) and Σ_a p^β_a(T) = Σ_a p^β_a(T′) for all moments T, T′ | `hPα`, `hPβ` | A3.4's conservation clause (DEFINITION) with HOLD-P (HYPOTHESIS; words and form ours: the bodies and light hold all the momentum), H5 and COL (the change keeps the momentum) |
| G4 | There is a moment T₁ with p^β_a(T₁) = p^α_a(T₁) for every part a | `hbefore` | D7: the histories are the same before the change (DEFINITION) |
| G5 | For every part a not in the set L and every T of the window: p^β_a(T) = p^α_a(T) | `hout` | Lemma W (D5 with U): the premise under test |

**Given for (b), in addition.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G6 | τ > 0 | `0 < τ` | mathematics: a window |
| G7 | For every part a of L, (T, y) ↦ Φ_a(T, y) has the derivative DΦ_a at (T₀, x^α_a(T₀)) | `HasFDerivAt (fun r : ℝ × E => Φ a r.1 r.2) (DΦ a) (T₀, xα a T₀)` | R's first derivatives |
| G8 | x^β_a(T₀) = x^α_a(T₀) for every part a; just after T₀, x^α_a has the derivative v₀_a and x^β_a has v₀_a + u_a | the hypotheses on `xα`, `xβ` | D7 with COL: the places do not jump, and the outcome u changes the velocities |

**Given for (c).**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G9 | ρ_a ≠ 0 for every part a of L | `∀ a ∈ L, ρ a ≠ 0` | mathematics |

**Given for (d)**, in place of G1, with G2 to G5:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G10 | For every T of the window and every part a of L: F^α_a(T) = Φ_a(T, x^α_a(T)) + I^α_a(T) and F^β_a(T) = Φ_a(T, x^β_a(T)) + I^β_a(T) | `hR` of (d) | R for what the parts outside l give the parts of l (HYPOTHESIS, UNTRACED) |
| G11 | For every T of the window: Σ_{a∈L} I^α_a(T) = 0 and Σ_{a∈L} I^β_a(T) = 0 | `hI` | I: the forces among the parts of l add to zero at every moment (UNTRACED) |

The number of parts, every set L, every Φ, every history, every window and every set of nonzero factors are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L.

**Derivation.** Steps 1 to 4 are [`momentum_window_step`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1490), the argument of (a) and (d).

1. G3 and G4: for every moment T, Σ_a p^β_a(T) = Σ_a p^β_a(T₁) = Σ_a p^α_a(T₁) = Σ_a p^α_a(T).
2. With G5, the parts not in the set L drop out: Σ_{a∈L} (p^β_a(T) − p^α_a(T)) = 0 at every moment T of the window.
3. By G2 that function has, at T of the window, the derivative Σ_{a∈L} (F^β_a(T) − F^α_a(T)); it is zero on the open window around T, so that derivative is zero.
4. G10: Σ_{a∈L} (F^β_a − F^α_a) = Σ_{a∈L} (Φ_a(T, x^β_a(T)) − Φ_a(T, x^α_a(T))) + (Σ_{a∈L} I^β_a − Σ_{a∈L} I^α_a), and the last bracket is zero by G11. This is (d). (a) is (d) with I = 0, G10 then being G1.
5. (b): for a part a of L, by G7 and the derivative of a composition, T ↦ Φ_a(T, x^α_a(T)) has, just after T₀, the derivative DΦ_a(1, v₀_a); with G8, T ↦ Φ_a(T, x^β_a(T)) has DΦ_a(1, v₀_a + u_a); their difference is DΦ_a(0, u_a). Added over L: the one-sided derivative of Σ_{a∈L} [Φ_a(T, x^β_a(T)) − Φ_a(T, x^α_a(T))], a function zero at T₀ (G8) and on the window ((a)). [`rightDeriv_eq_zero_of_vanish`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L355): Σ_{a∈L} DΦ_a(0, u_a) = 0.
6. (c), one way: if D_a = ρ_aΓ for every part a of L, then Σ_{a∈L} D_a u_a = Γ(Σ_{a∈L} ρ_a u_a) = 0 on the hyperplane. The other way: if L is empty, any Γ serves (the Lean takes zero). Otherwise fix a part a₀ of L and Γ = D_{a₀}/ρ_{a₀}. For another part a of L and a direction w, the list u = Pi.single a (w/ρ_a) − Pi.single a₀ (w/ρ_{a₀}) is zero outside the set L and has Σ ρ u = w − w = 0, so D_a(w/ρ_a) = D_{a₀}(w/ρ_{a₀}), that is D_a w = ρ_aΓw (G9). ∎

**Result.** (a) For every T of the window: Σ_{a∈L} (Φ_a(T, x^β_a(T)) − Φ_a(T, x^α_a(T))) = 0. (b) Σ_{a∈L} DΦ_a(0, u_a) = 0. (c) (Σ_{a∈L} D_a u_a = 0 for every list u zero outside the set L with Σ_{a∈L} ρ_a u_a = 0) ⟺ (there is a continuous linear map Γ with D_a = ρ_aΓ for every part a of L). (d) For every T of the window: Σ_{a∈L} (Φ_a(T, x^β_a(T)) − Φ_a(T, x^α_a(T))) = 0. ∎

**What it means.** Within the light-time after the change, the momentum of the changing body's parts must stay what it would have been without the change. A delayed law in which each part responds where it is (the premise under test, with R) gives them what acts at their new places, from the old arrangement. The sum (b) is zero for every outcome only if, with the outcomes confined to Σ_{a∈L} ρ_a u_a = 0, ∂_yΦ_a = ρ_aΓ for one map Γ (c): what acts changes from place to place in the same way, per factor ρ_a, at every part of l; a larger span asks more. Wherever the sum of (a) is not zero at a moment of the window, or the sum of (b) is not zero, the hypotheses cannot all hold: with R, A4, D7 and Lemma W, the total momentum is not the same at every moment in α or in β. The converse, at once: under the at-once law the forces add to zero at every moment and the total momentum is the same at every moment ([`forces_sum_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/Moving.lean#L165), [`momentum_conserved`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/Moving.lean#L190), on file; not restated).

**The specific arrangement that (d) contains.** [`delayed_force_changes_momentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Damage.lean#L238) is a chosen arrangement and is never cited as general. Its case is an instance of the contrapositive of (d): with E the plane, L the halves of the body that comes apart, Φ_a the pair force on the half at its place from the other body, I the forces between the halves, and a moment of the window at which the halves are apart in β and together in α (the places taken as given at that moment, as there), (d) asks the two totals to agree, and that theorem, with its companion [`forces_at_one_moment_add_to_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Damage.lean#L187), computes that they differ, by (K(1 − q), 0) in its own symbols, with q < 1 wherever the halves are apart. So there the hypotheses of (d) cannot all hold: with R, I, A4 and Lemma W, the total momentum is not the same at every moment. The case is not an instance of (a) to (c): with the halves at a common place the window W_l is empty.

**The premise of general relativity this touches.** That a change has a front at the speed of light, here for the momentum. With R and HOLD-P, it breaks the conservation of momentum within the light-time after a change the earlier state does not fix, wherever Σ_{a∈L} ∂_yΦ_a u_a ≠ 0 for an outcome u of the change (with the outcomes confined to Σ_{a∈L} ρ_a u_a = 0: wherever ∂_yΦ_a is not ρ_aΓ for one map Γ), and wherever the sum of (a) or (d) is not zero at a moment of the window. The burden is on the premise; without HOLD-P it keeps the momentum only by giving the pattern of clocks and rulers a momentum of its own.

**The observation that could decide.** A calibrated absorber's recoil as a change of a body at a distance is registered, with every other transfer accounted for. No such observation is on file.

**What it does not show.** As the Lean file states it:
- That the momentum fails without R's exclusion of a part's memory of its own history: with that memory it can be kept on the window (the amount of energy still fails: [`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595)).
- A Lean check of the substitution that gives the case of [`delayed_force_changes_momentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Damage.lean#L238) from (d): it would be a worked example, and is not written.
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given what acts on the parts of l as a function of their places, and the outcome of the change:

```
INPUT  Phi_a(T, y)      what acts on part a of l at the place y, set (under R) by histories before T0
       x_a(T0), u_a     the places at the change and the outcome (velocity differences) on the parts of l

d_y Phi_a  :=  the derivative of Phi_a in the place, at (T0, x_a(T0))
defect     :=  sum over the parts a of l of  d_y Phi_a u_a               (b)
defect not zero  =>  the total momentum is not the same at every moment, in alpha or in beta
confined outcomes, sum over the parts of l of rho_a u_a = 0:  defect zero for all of them  <=>  d_y Phi_a = rho_a Gamma   (c)
on the window (a), (d):  sum over the parts a of l of [Phi_a(T, x_beta_a(T)) - Phi_a(T, x_alpha_a(T))]  must be zero
```

---

## `momentum_b_diffY`

Lean proof: [line 2049](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L2049)

**What it proves (Theorem B′ (b), with no derivative in the moment asked).** For every number n of parts, every real normed space E of places, every set L of parts (L is the set of the parts of l, not the length L; there is no difference between inside and outside L), every Φ and every list D of continuous linear maps on E: with the hypotheses of conjunct (b) of [`delayed_law_breaks_momentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1623) (R on the window, A4, the total momentum the same at every moment in α and in β, the histories the same at a moment before the change, the parts outside l with the same momenta in both on the window, the places equal at T₀, and the one-sided velocities v₀ in α and v₀ + u in β just after T₀), and with DiffY(Φ_a, D_a, T₀, x^α_a(T₀)) for every part a of L in the place of the joint derivative: &nbsp; Σ_{a∈L} D_a(u_a) = 0.

**Which theorem it extends, and how.** Conjunct (b) of `delayed_law_breaks_momentum` asks a derivative DΦ_a of (T, y) ↦ Φ_a(T, y) at (T₀, x^α_a(T₀)) jointly in the moment and the place (its G7), and so a derivative of Φ_a in the moment at T₀; DiffY, defined in the section of `noPotentialCoupling_ii_diffY` (definition [`DiffY`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1904)), asks none. Through [`diffY_of_joint`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1912), with D_a h = DΦ_a(0, h), conjunct (b) is this theorem's instance; the Lean file checks it, word for word, by an `example` that stands directly after the theorem and is elaborated at every build. Through [`diffY_of_cont_partial`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1940), the regularity that the derivation asks after its independent check gives DiffY as well. So this theorem is stronger than (b), and it covers the derivation's regularity.

**What is under test.** As in (b): the premise of a front at the speed of light, together with HOLD-P (his printed (8) and (8a) give the pattern of clocks and rulers a momentum t^λ_σ of its own); not his test, not his one fixed number, not a solution of his equations. The burden is on the premise.

**Symbols.** As in the section of `delayed_law_breaks_momentum`: x^α_a(T), x^β_a(T), p^α_a(T), p^β_a(T), F^α_a(T), F^β_a(T) (`xα a T`, …: the part comes first), and Φ_a(T, y) (`Φ a T y`). Besides: D_a (`D a`), a continuous linear map on E, for every part a; DiffY as in the section of `noPotentialCoupling_ii_diffY`.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | τ > 0 | `hτ : 0 < τ` | mathematics: a window |
| G2 | For every T of the window and every part a of L: F^α_a(T) = Φ_a(T, x^α_a(T)) and F^β_a(T) = Φ_a(T, x^β_a(T)) | `hR` | R: HYPOTHESIS, UNTRACED. Its inputs, the other parts' histories up to the light-times, are histories before T₀ on the window (the class 𝔇, the premise under test) |
| G3 | For every part a and every T of the window: p^α_a has at T the derivative F^α_a(T), and p^β_a has F^β_a(T) | `hp` | A4 (IMPORT) |
| G4 | Σ_a p^α_a(T) = Σ_a p^α_a(T′) and Σ_a p^β_a(T) = Σ_a p^β_a(T′) for all moments T, T′ | `hPα`, `hPβ` | A3.4's conservation clause (DEFINITION) with HOLD-P (HYPOTHESIS; words and form ours), H5 and COL |
| G5 | There is a moment T₁ with p^β_a(T₁) = p^α_a(T₁) for every part a | `hbefore` | D7: the histories are the same before the change (DEFINITION) |
| G6 | For every part a not in the set L and every T of the window: p^β_a(T) = p^α_a(T) | `hout` | Lemma W (D5 with U): the premise under test |
| G7 | For every part a of L: DiffY(Φ_a, D_a, T₀, x^α_a(T₀)) | `hΦ : ∀ a ∈ L, DiffY (Φ a) (D a) T₀ (xα a T₀)` | R's regularity, with no derivative in the moment: HYPOTHESIS, UNTRACED with R |
| G8 | x^β_a(T₀) = x^α_a(T₀) for every part a; just after T₀, x^α_a has the derivative v₀_a and x^β_a has v₀_a + u_a | `hplace`, `hxα`, `hxβ` | D7 with COL: the places do not jump, and the outcome u changes the velocities |

The number of parts, every set L, every Φ, every D, every history and every window are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L.

**Derivation.**

1. Conjunct (a) of [`delayed_law_breaks_momentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1623), with G2 to G6 (steps 1 to 4 of that section, [`momentum_window_step`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1490)): &nbsp; Σ_{a∈L} [Φ_a(T, x^β_a(T)) − Φ_a(T, x^α_a(T))] = 0 &nbsp; at every moment T of the window.
2. For a part a of L, the step [`diffY_along`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L1991) (see the section of `noPotentialCoupling_ii_diffY`) with G7 and G8: T ↦ Φ_a(T, x^β_a(T)) − Φ_a(T, x^α_a(T)) has, just after T₀, the one-sided derivative D_a((v₀_a + u_a) − v₀_a) = D_a(u_a).
3. Added over L: the function of step 1 has, just after T₀, the one-sided derivative Σ_{a∈L} D_a(u_a). It is zero at T₀, where the places agree (G8), and at every moment of the window (step 1).
4. [`rightDeriv_eq_zero_of_vanish`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L355) with G1: &nbsp; Σ_{a∈L} D_a(u_a) = 0. ∎

**Result.** Σ_{a∈L} D_a(u_a) = 0. ∎

**What it means.** Within the light-time after the change, under a delayed law in which each part of l responds where it is (R), the total momentum is the same at every moment in α and in β only if Σ_{a∈L} D_a(u_a) = 0 for the outcome u, with no derivative of what acts in the moment of the change asked. With conjunct (c) of `delayed_law_breaks_momentum`, applied to these D_a: with the outcomes confined to the lists zero outside the set L with Σ_{a∈L} ρ_a u_a = 0, each with its history β, the sum is zero for all of them exactly when D_a = ρ_aΓ for one map Γ and every part a of L; a larger span asks more. Wherever Σ_{a∈L} D_a(u_a) ≠ 0 for an outcome u, the hypotheses cannot all hold: with R and DiffY, A4, D7 and Lemma W, the total momentum is not the same at every moment in α or in β. That is the transitive argument through (c), made explicit.

**The premise of general relativity this touches.** That a change has a front at the speed of light, here for the momentum. With R, its regularity DiffY and HOLD-P, it breaks the conservation of momentum within the light-time after a change the earlier state does not fix, wherever Σ_{a∈L} D_a(u_a) ≠ 0 for an outcome u of the change, now with no derivative of what acts in the moment of the change asked. The burden is on the premise; without HOLD-P it keeps the momentum only by giving the pattern of clocks and rulers a momentum of its own.

**The observation that could decide.** A calibrated absorber's recoil as a change of a body at a distance is registered, with every other transfer accounted for. No such observation is on file.

**What it does not show.**
- That a given delayed law meets G7: DiffY is a hypothesis, R's regularity (UNTRACED with R).
- That the momentum fails without R's exclusion of a part's memory of its own history: with that memory it can be kept on the window (the amount of energy still fails: [`delayed_law_breaks_energy`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean#L595)).
- Any statement about a solution of Einstein's equations.

**How to calculate with it.** Given what acts on the parts of l as a function of the moment and the place, and the outcome of the change:

```
INPUT  Phi_a(T, y)      what acts on part a of l at the place y and the moment T, set (under R) by histories before T0
       x_a(T0), u_a     the places at the change and the outcome (velocity differences) on the parts of l

D_a     :=  the map with  Phi_a(T, y') - Phi_a(T, y) = D_a (y' - y) + a remainder small against
            the largest of |T - T0|, |y - x_a(T0)|, |y' - x_a(T0)|          # DiffY; no derivative in T asked
defect  :=  sum over the parts a of l of  D_a u_a
defect not zero  =>  the total momentum is not the same at every moment, in alpha or in beta
confined outcomes, sum over the parts of l of rho_a u_a = 0:  defect zero for all of them  <=>  D_a = rho_a Gamma   (with (c))
```
