# Physics proofs for `Circumstances.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Circumstances.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `conservedAmong_fixed_iff`

Lean proof: [line 194](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L194)

**What it proves.** For every set of members, indexed by any type, and every clock rate of the members in A's units: the number fixed at infinite distance, 𝓜, is the amount of energy in every member's law exactly when every member's clock rate is 1. Where every member's clock rate is positive, with I(i, j) = ln f_j − ln f_i: the pair form f_i·(𝓜/f_i₀) − 𝓜 = 𝓜(exp I(i₀, i) − 1) holds exactly, and f_i·(𝓜/f_i₀) = 𝓜 exactly when I(i₀, i) = 0; the number fixed in the units of a member i₀ is the amount in every member's law exactly when I = 0 between every two members; some number X is the amount in every member's law exactly when I = 0 between every two members; and then X = 𝓜/f_i for every member i.

**Symbols.**
- ι: any type that indexes the members: members at any moments, places and velocities, or any other index. D: any set of members (`D : Set ι`).
- G, C, 𝓜: the constants of the Lean's `Setting S`; 𝓜 (`S.M`) is the complete amount of energy, every form of energy added in once, in the units of A, the observer at infinite distance.
- f_i: the clock rate of the member i in A's units (`fO i`). The first conjunct asks nothing of its sign or its form.
- m_i: the amount of energy that the law of the member i holds, in that member's units.
- `ConservedAmong S fO m D` (Lean: [`ConservedAmong`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L166)): f_i · m_i = 𝓜 for every member i of D. This is axiom A3, item 3, for the members of a set: the amount in each member's law, converted into A's units by its clock rate, is the complete amount. ConservedAmong(X) below is short for `ConservedAmong S fO (fun _ => X) D`: m_i = X for every member.
- The numbers tested, each held as one number in every member's law: 𝓜 (`fun _ => S.M`), the number fixed at infinite distance; 𝓜/f_i₀ (`fun _ => S.M / fO i₀`), the number fixed in the units of the member i₀; X (`fun _ => X`), any one number. They appear only inside the statement, never as a hypothesis: they are the object under test.
- I(i, j) = ln f_j − ln f_i (`Real.log (fO j) - Real.log (fO i)`): the integral I between the members i and j, written by its ends.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION (𝓜 > 0 is used) |
| G2 | The amount in each member's law: f_i · m_i = 𝓜 for every member i of D | definition [`ConservedAmong`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L166) | A3.2 and A3.3 as printed name observers on platforms; for an observer in motion, f_O · m_O = 𝓜 with f_O = f/γ is a DEFINITION of the amount in its law |
| G3 | For the conjuncts after the first: f_i > 0 for every member i of D | the premise `∀ i ∈ D, 0 < fO i` | mathematics (a logarithm is taken) |

The index type, the clock rates and the set D are any: the statement fixes no number of members, and D may be empty. No body, centre, number of bodies, chosen clock, power or region named by L is in a hypothesis; there is no difference between inside and outside L. So the statement holds for every line element, with each member's clock rate read from it. [`conservedOn_fixed_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1076) is its first conjunct with the members indexed by moments and places: [`ConservedOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L128) is `ConservedAmong` with the index ℝ × E3, and the two checks ([the first](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L279), [the second](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L283)) that stand in the Lean file directly after this theorem, checked at every build, show it without adding a name.

**Derivation.**

*Part 1: the number fixed at infinite distance (the first conjunct).*

1. With m_i = 𝓜, G2 reads: &nbsp; f_i · 𝓜 = 𝓜 for every i in D.
2. If it holds: (f_i − 1) · 𝓜 = 0, and 𝓜 ≠ 0 (G1), so &nbsp; f_i = 1 for every i in D. No positivity is used.
3. If f_i = 1 for every i in D: &nbsp; 1 · 𝓜 = 𝓜 for every i in D.

*Part 2: two facts for positive clock rates (G3).*

4. The logarithm is one-to-one on the positive numbers: &nbsp; ln f_j − ln f_i = 0 ⟺ f_i = f_j &nbsp; for every i and j in D.
5. For every i₀ and i in D, f_i₀ ≠ 0. If f_i · (𝓜/f_i₀) = 𝓜, then f_i · 𝓜 = f_i₀ · 𝓜, and 𝓜 ≠ 0 (G1) gives f_i = f_i₀; if f_i = f_i₀, then f_i₀ · 𝓜/f_i₀ = 𝓜. So &nbsp; f_i · (𝓜/f_i₀) = 𝓜 ⟺ f_i = f_i₀.

*Part 3: the pair form, exact (the second conjunct).*

6. exp(ln f_i − ln f_i₀) = exp(ln f_i)/exp(ln f_i₀) = f_i/f_i₀ (G3), so &nbsp; 𝓜(exp I(i₀, i) − 1) = 𝓜 f_i/f_i₀ − 𝓜 = f_i · (𝓜/f_i₀) − 𝓜.
7. Steps 5 and 4: &nbsp; f_i · (𝓜/f_i₀) = 𝓜 ⟺ f_i = f_i₀ ⟺ I(i₀, i) = 0.

*Part 4: the number fixed in the units of a member (the third conjunct).*

8. If f_i · (𝓜/f_i₀) = 𝓜 for every i in D, step 5 gives f_i = f_i₀ and f_j = f_i₀, so f_i = f_j, and by step 4 &nbsp; I(i, j) = 0 for every i and j in D.
9. If I(i, j) = 0 for every i and j in D, then I(i₀, i) = 0, so f_i₀ = f_i (step 4), and step 5 gives &nbsp; f_i · (𝓜/f_i₀) = 𝓜 for every i in D.

*Part 5: any one number (the fourth conjunct).*

10. If f_i · X = 𝓜 for every i in D: X ≠ 0, since X = 0 would give 0 = 𝓜, against G1. Then f_i · X = f_j · X gives f_i = f_j, and step 4 gives &nbsp; I(i, j) = 0 for every i and j in D.
11. If I(i, j) = 0 for every i and j in D: when D has a member i₀, X = 𝓜/f_i₀ serves (step 9); when D is empty, every X serves (the Lean takes X = 0), and both sides hold.

*Part 6: the value of that number (the fifth conjunct).*

12. If f_i · X = 𝓜 for every i in D, then, with f_i ≠ 0 (G3), &nbsp; X = 𝓜/f_i for every i in D.

**Result.**

- ConservedAmong(𝓜) ⟺ f_i = 1 for every i in D;

and, if f_i > 0 for every i in D:

- for every i₀ and i in D: f_i · (𝓜/f_i₀) − 𝓜 = 𝓜(exp I(i₀, i) − 1), and f_i · (𝓜/f_i₀) = 𝓜 ⟺ I(i₀, i) = 0;
- for every i₀ in D: ConservedAmong(𝓜/f_i₀) ⟺ I(i, j) = 0 for every i and j in D;
- (there is an X with ConservedAmong(X)) ⟺ I(i, j) = 0 for every i and j in D;
- for every X: ConservedAmong(X) ⟹ X = 𝓜/f_i for every i in D. ∎

**What it means.** One number is the amount of energy in the laws of a set of observers exactly when their clock rates in A's units agree; it is then 𝓜/f for each of them, and it is the number fixed at infinite distance exactly when each of those clock rates is 1. Read in the law of an observer whose clock rate differs from the clock rate at which the number was fixed, the number gives A an amount that is off by exactly 𝓜(e^I − 1).

---

## `fixed_amount_conserved_iff_fdr_zero`

The author (3 December 2026): "Einstein's definition of conservation only holds true in this narrow set of circumstances. List the circumstances. ____,____, ____. Be VERY explicit here. Write is in prose, and also math. The math will be load bearing."

Asked whether observers in relative motion are a separate circumstance, the author answered:

The author (3 December 2026): "This would violate the f dot dr requirement of all frames of all objects in the frame of reference that we're calculating."

Lean proof: [line 416](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L416)

**What it proves.** For observers in any motion, in every arrangement of energy, one fixed number is the amount of energy in every observer's law exactly when the integral of f · dr between every two of them, the work that changes the motion included, is zero. That integral, I, follows the clock rates f/γ; for members at one moment it is the integral of f · dr between the places minus the net force's f · dr per unit energy, and the integral of f · dr of the energy required, J, is their sum. The pair form is exact: f_O·(𝓜/f_O₀) − 𝓜 = 𝓜(e^I − 1), with I = I(O₀, O). The number fixed at infinite distance is the amount in every member's law exactly when every member's clock rate in A's units is 1, and a member's clock rate is 1 exactly when the integral of f · dr from its place out to infinite distance, with ln γ added, is zero. With the frame's own observers on platforms at the members' places among the members, I = 0 and J = 0 hold together, exactly when no member moves relative to the frame and the clock rates at all their places agree; without them, I = 0 and J = 0 hold together exactly when the clock rates at all the members' places agree and all the members' speeds agree.

**What is under test.** Of the objects of Einstein's that a result can test (his test of conservation, his one fixed number for the amount of energy, a solution of his equations), this theorem tests his one fixed number, the amount of energy of the source written as one number, fixed at infinite distance and the same for every observer; it does not test his test ∇_μT^μν = 0, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029)), and it does not test a solution of his equations. The one fixed number is on the comparison side: it appears only inside the statement, never as a hypothesis.

**Symbols.**
- E: the places, any real inner-product space. The three distance coordinates of the documents, with one time coordinate, are one instance, the specific case the author allows; nothing below uses how many distance coordinates there are.
- G, C, 𝓜: the constants of the Lean's `Setting S` (C is `S.c`; 𝓜 is `S.M`, the complete amount of energy in A's units).
- A: the observer at infinite distance, at rest there, with clock rate 1. An amount in A's units is an amount converted into A's units by the clock rate.
- f(t, y): the clock rate, in A's units, of the observer on a platform at the place y at the moment t. It is any function of the moment and the place: every arrangement of energy, N bodies of arbitrary shape, still or changing in time. The bodies enter only through f, and none is named.
- K, the frame of the calculation: A's time and, at every place, the observer on the platform there.
- An observer O = (t_O, p_O, u_O) (`O : ℝ × E × E`, with `O.1`, `O.2.1`, `O.2.2`): a moment t_O, a place p_O, and a velocity u_O relative to the observer on the platform at p_O at t_O, read on that observer's rods and clock. D: any set of observers, the members. The frame's own observer on the platform at O's place at O's moment is (t_O, p_O, 0).
- γ(u) = 1/√(1 − |u|²/C²): the energy factor of the speed |u| (`energyFactor S.c u`, Lean: [`energyFactor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L522), the function `gam` of special relativity at a place with κ = 1/C²). It depends on u only through |u|.
- f_O = f(t_O, p_O)/γ(u_O) (`obsClock S f O`, Lean: [`obsClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L302)): O's clock rate in A's units.
- I(O, O′) = ln f_O′ − ln f_O (`fdrBetween S f O O'`, Lean: [`fdrBetween`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L309)): the integral of f · dr between O and O′, the work that changes the motion included, written by its ends.
- J(O, O′) = ln(γ(u_O′) f(t_O′, p_O′)) − ln(γ(u_O) f(t_O, p_O)) (`fdrRequired S f O O'`, Lean: [`fdrRequired`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L318)): the integral of f · dr of the energy required between O and O′, written by its ends: the logarithm of the ratio of the energy factors γf.

  The author (26 November 2026): "The bridge is f dot dr and the energy required to go from one frame of reference to another."
- m_O: the amount of energy that O's law holds, in O's units. `ConservedAmong S (obsClock S f) m D` (Lean: [`ConservedAmong`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L166)): f_O · m_O = 𝓜 for every member O. ConservedAmong(X) is short for it with m_O = X for every member.
- For (ii) and (vi′), at the members' moment t: g(t, y), the acceleration that holds an observer on a platform at y, as a linear map on directions; a path x(s) from p_O to p_O′, for s between a and b in either order ([a, b], the Lean's `Set.uIcc a b`), with the velocity x′(s); W/C² = ∫ₐᵇ g(t, x(s))(x′(s))/(C² f(t, x(s))) ds, the integral of f · dr between the places.
- For (ii), a history of the forces: v(s), for s in [a′, b′], the velocity of a body of rest amount μ relative to the observers on platforms at its places; En(s) = μC²γ(v(s)), the energy that those observers read; P(s), the rate of En, the net force's f · dr per step; 𝒦 = ∫ P(s)/En(s) ds over [a′, b′], the net force's f · dr per unit energy: the work that changes the motion.
- For (iv), at the member's moment t_O: g(y), the holding acceleration as a function of the place; a path x(s), s ≥ a, from p_O out to infinite distance, with the velocity x′(s); I∞, the limit as b → ∞ of ∫ₐᵇ g(x(s))(x′(s))/(C² f(t_O, x(s))) ds, the integral of f · dr from p_O out to infinite distance.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION (𝓜 > 0 is used) |
| G2 | f(t_O, p_O) > 0 for every member O | hypothesis `hpos` | mathematics (the places where an observer can be on a platform) |
| G3 | \|u_O\|² < C² for every member O | hypothesis `hu` | the class |
| G4 | The amount in each member's law: f_O · m_O = 𝓜 | definition [`ConservedAmong`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L166) | A3.2 and A3.3 as printed name observers on platforms; for an observer in motion, f_O · m_O = 𝓜 with f_O = f/γ is a DEFINITION of the amount in its law. With special relativity at a place (IMPORT, reduced) it is O's reading of an amount at rest in the frame of the calculation; an energy at rest with O enters A's units by the energy factor γf instead, the factor of J |
| G5 | O's clock rate in A's units: f_O = f(t_O, p_O)/γ(u_O) | definition [`obsClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L302) | DEFINITION in the Lean; its reading as that clock rate is [`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L583), from [`moving_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L380): special relativity at a place, IMPORT, reduced to its anchors; where f changes from place to place it also needs BRIDGE (HINT) and LOCAL (UNTRACED). It is read on a frame of the calculation whose line element has no term joining the time and a place |
| G6 | I(O, O′) = ln f_O′ − ln f_O | definition [`fdrBetween`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L309) | DEFINITION; its integral form is conjunct (ii) |
| G7 | J(O, O′) = ln(γ(u_O′) f(t_O′, p_O′)) − ln(γ(u_O) f(t_O, p_O)) | definition [`fdrRequired`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L318) | DEFINITION (the ratio of the energy factors γf); its integral form is conjunct (ii) |

For (ii), for every two members O and O′, every g, x, x′, a, b and every v, En, P, μ, a′, b′:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G8 | t_O′ = t_O: the members at one moment t | `O'.1 = O.1` | the class of the integral form |
| G9 | x(a) = p_O and x(b) = p_O′ | `x a = O.2.1`, `x b = O'.2.1` | mathematics (the path's ends) |
| G10 | x has the velocity x′(s) at every s of [a, b] | `HasDerivAt x (x' s) s` | mathematics |
| G11 | The clock step at the places of the path at the moment t: y ↦ f(t, y) has at x(s) the derivative g(t, x(s))/C², that is ∇f = g/C² | `HasFDerivAt (fun y => f (O.1, y)) ((1 / S.c ^ 2) • g (O.1, x s)) (x s)` | DERIVED from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323), with g = f·w; its words *at the moment* rest on the document *Conservation Requires That Changes Are Instantaneous* (its proof is still to come; the file AtOnce.lean does not state it) |
| G12 | f(t, x(s)) > 0 at every s of [a, b] | `0 < f (O.1, x s)` | mathematics |
| G13 | s ↦ g(t, x(s))(x′(s))/(C² f(t, x(s))) is continuous on [a, b] | `ContinuousOn … (Set.uIcc a b)` | mathematics |
| G14 | μ > 0 | `0 < μ` | mathematics |
| G15 | v(a′) = u_O and v(b′) = u_O′ | `v a' = O.2.2`, `v b' = O'.2.2` | mathematics (the history's ends) |
| G16 | \|v(s)\|² < C² at every s of [a′, b′] | `‖v s‖ ^ 2 < S.c ^ 2` | the class, as G3 |
| G17 | En(s) = μC²γ(v(s)) at every s of [a′, b′]: the energy that the observers on platforms read | `En s = μ * S.c ^ 2 * energyFactor S.c (v s)` | DERIVED in special relativity at a place from its anchors ([`energy_function`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L488)), IMPORT, reduced; its flags: speeds on one line, and a chosen meeting in its route |
| G18 | En has the derivative P(s) at every s of [a′, b′] | `HasDerivAt En (P s) s` | DEFINITION of the net force's work: P is the net force's f · dr per step, the change of the energy read on the platforms (the push's alone where it acts at places of the same clock rate) |
| G19 | s ↦ P(s)/En(s) is continuous on [a′, b′] | `ContinuousOn (fun s => P s / En s) …` | mathematics |

For (iv), for every member O and every g, x, x′, a:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G20 | x(a) = p_O | `x a = O.2.1` | mathematics |
| G21 | x has the velocity x′(s) at every s ≥ a | `HasDerivAt x (x' s) s` | mathematics |
| G22 | The clock step at the moment t_O along the path: y ↦ f(t_O, y) has at x(s) the derivative g(x(s))/C², for every s ≥ a | `HasFDerivAt (fun y => f (O.1, y)) ((1 / S.c ^ 2) • g (x s)) (x s)` | DERIVED, as G11 |
| G23 | f(t_O, x(s)) > 0 for every s ≥ a | `0 < f (O.1, x s)` | mathematics |
| G24 | s ↦ g(x(s))(x′(s))/(C² f(t_O, x(s))) is continuous on [a, ∞) | `ContinuousOn … (Set.Ici a)` | mathematics |
| G25 | f(t_O, y) → 1 as y goes to infinite distance | `Tendsto (fun y => f (O.1, y)) (cocompact E) (𝓝 1)` | DEFINITION of A's units |
| G26 | The path goes out to infinite distance | `Tendsto x atTop (cocompact E)` | mathematics |
| G27 | For the last clause: I∞ is the limit of ∫ₐᵇ g(x(s))(x′(s))/(C² f(t_O, x(s))) ds as b → ∞ | `Tendsto (fun b => …) atTop (𝓝 Iinf)` | mathematics (a name for the limit; that the limit exists is the first clause of the result) |

For (vi):

| | Statement | In the Lean | Label |
|---|---|---|---|
| G28 | For every member O, the frame's own observer on the platform at O's place at O's moment, (t_O, p_O, 0), is a member | `∀ O ∈ D, (O.1, O.2.1, (0 : E)) ∈ D` | a HYPOTHESIS of (vi) only: our reading of the author's sentence quoted above, labelled so. It reads "the frame of reference that we're calculating" as the frame K in which the calculation is done, with K's observers on platforms at the objects' places among "all frames of all objects" (HINT for his sentence; the reading is ours). Conjunct (vii) states what the mathematics gives without it |

For (vi′), for every two members O and O′ and every g, x, x′, a, b: G8 to G13.

The clock rate f, the set D, the moments, the places, the velocities below C, the paths and the histories of the forces are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

*Part 0: facts used throughout.*

1. C ≠ 0 (G1). For every u with |u|² < C²: γ(u) > 0 and γ(u)² (1 − |u|²/C²) = 1 ([`energyFactor_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L527)).
2. [`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L583), taken with f_x > 0 and m_x = 𝓜/f_x (so that f_x · m_x = 𝓜): its conjunct &nbsp; u = 0 ⟺ f_x/γ(u) = f_x, &nbsp; for every f_x > 0 and every u with |u|² < C².
3. Step 2 with f_x = 1: u = 0 ⟺ 1/γ(u) = 1, and γ(u) > 0 (step 1), so &nbsp; γ(u) = 1 ⟺ u = 0.
4. For every member: &nbsp; f_O = f(t_O, p_O)/γ(u_O) > 0 &nbsp; (G2, G3, step 1).
5. The lemma [`conservedAmong_fixed_iff`](#conservedamong_fixed_iff), with the index ℝ × E × E and the clock rates f_O, which are positive on D (step 4): its five conjuncts hold for the members, and its I is I(O, O′) = ln f_O′ − ln f_O (G6).
6. For every member (G2, step 1): &nbsp; ln f_O = ln f(t_O, p_O) − ln γ(u_O) &nbsp; and &nbsp; ln(γ(u_O) f(t_O, p_O)) = ln γ(u_O) + ln f(t_O, p_O).
7. The logarithm is one-to-one on the positive numbers, so for members O and O′ (step 4): &nbsp; I(O, O′) = 0 ⟺ f_O = f_O′.
8. Likewise, γ(u_O) f(t_O, p_O) > 0 for every member, so &nbsp; J(O, O′) = 0 ⟺ γ(u_O) f(t_O, p_O) = γ(u_O′) f(t_O′, p_O′).
9. Step 2 with f_x = f(t_O, p_O): &nbsp; u_O = 0 ⟺ f_O = f(t_O, p_O): a member at rest relative to the frame has the clock rate of the platform at its place.

*Part 1: conjunct (i).*

10. For members O and O′ (step 4): &nbsp; exp I(O, O′) = exp(ln f_O′)/exp(ln f_O) = f_O′/f_O.
11. For all observers O, O′ and O″, by G6 alone: &nbsp; I(O′, O) = ln f_O − ln f_O′ = −I(O, O′), &nbsp; and &nbsp; I(O, O″) = ln f_O″ − ln f_O = (ln f_O′ − ln f_O) + (ln f_O″ − ln f_O′) = I(O, O′) + I(O′, O″). This is the transitive argument, made explicit: each I is a difference of the logarithms of the clock rates, so along a chain of observers the links add and every observer in between drops out; the indices only label the chain.

*Part 2: conjunct (ii), the integral form.* Take members O and O′ with G8 to G19, and t = t_O = t_O′ (G8).

12. [`fdr_integral_eq_log_ratio`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L286) with G10 to G13, and the ends G9: &nbsp; W/C² = ∫ₐᵇ g(t, x(s))(x′(s))/(C² f(t, x(s))) ds = ln(f(t, p_O′)/f(t, p_O)) = ln f(t, p_O′) − ln f(t, p_O).
13. En(s) = μC²γ(v(s)) > 0 at every s of [a′, b′] (G17): μ > 0 (G14), C² > 0 (G1), and γ(v(s)) > 0 (G16, step 1).
14. So s ↦ ln En(s) has the derivative P(s)/En(s) at every s of [a′, b′] (G18), and P/En is continuous there (G19). The fundamental theorem of calculus (Mathlib's `intervalIntegral.integral_eq_sub_of_hasDerivAt`): &nbsp; 𝒦 = ∫ P(s)/En(s) ds over [a′, b′] = ln En(b′) − ln En(a′).
15. G17 and the ends G15: &nbsp; ln En(b′) − ln En(a′) = [ln(μC²) + ln γ(u_O′)] − [ln(μC²) + ln γ(u_O)] = ln γ(u_O′) − ln γ(u_O).
16. Step 6, with steps 12 and 15: &nbsp; I(O, O′) = [ln f(t, p_O′) − ln γ(u_O′)] − [ln f(t, p_O) − ln γ(u_O)] = W/C² − 𝒦, &nbsp; and &nbsp; J(O, O′) = [ln γ(u_O′) + ln f(t, p_O′)] − [ln γ(u_O) + ln f(t, p_O)] = W/C² + 𝒦.

*Part 3: conjunct (iii), the pair form.*

17. The lemma's second conjunct with the clock rates f_O (step 5): &nbsp; f_O · (𝓜/f_O₀) − 𝓜 = 𝓜(exp I(O₀, O) − 1), &nbsp; and &nbsp; f_O · (𝓜/f_O₀) = 𝓜 ⟺ I(O₀, O) = 0.

*Part 4: conjunct (iv), the number fixed at infinite distance.*

18. The lemma's first conjunct with the clock rates f_O: &nbsp; ConservedAmong(𝓜) ⟺ f_O = 1 for every member O.
19. Take a member O and a path with G20 to G26. [`clock_eq_exp_neg_fdr_integral_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L138), applied to y ↦ f(t_O, y): the integral ∫ₐᵇ g(x(s))(x′(s))/(C² f(t_O, x(s))) ds has a limit as b → ∞, and a real number I∞ is that limit exactly when f(t_O, x(a)) = exp(−I∞).
20. For I∞ the limit (G27), with G20: f(t_O, p_O) = exp(−I∞), so by step 6 &nbsp; ln f_O = −I∞ − ln γ(u_O), &nbsp; that is &nbsp; I∞ + ln γ(u_O) = −ln f_O.
21. If f_O = 1, then ln f_O = 0 and I∞ + ln γ(u_O) = 0. If I∞ + ln γ(u_O) = 0, then ln f_O = 0, and f_O > 0 (step 4) gives f_O = 1.

With A, at rest at infinite distance with clock rate 1, in the place of the member O₀, the integral between O and A is ln 1 − ln f_O = −ln f_O = I∞ + ln γ(u_O): the number fixed at infinite distance is the number fixed in A's units, the instance of (v) in which A is the member O₀ (the Lean file's own reading; A is not an observer of the type ℝ × E × E, so the statement carries the form of step 20).

*Part 5: conjuncts (v) and (v′).*

22. The lemma's third conjunct with the clock rates f_O: &nbsp; ConservedAmong(𝓜/f_O₀) ⟺ I(O, O′) = 0 between every two members.
23. The lemma's fourth conjunct: &nbsp; (there is an X with ConservedAmong(X)) ⟺ I(O, O′) = 0 between every two members. Its fifth conjunct gives the value of that number: X = 𝓜/f_O for every member.

*Part 6: conjunct (vi), with G28.*

24. γ(0) = 1 (step 3), so the frame's own observer at O's place has the clock rate &nbsp; f(t_O, p_O)/γ(0) = f(t_O, p_O).
25. Suppose I = 0 between every two members. For a member O, the observer (t_O, p_O, 0) is a member (G28), so I between them is zero: f_O = f(t_O, p_O) (steps 7 and 24), and step 9 gives u_O = 0. So no member moves relative to the frame. Then f_O = f(t_O, p_O) for every member (step 9), and step 7 gives f(t_O, p_O) = f(t_O′, p_O′) between every two members. Conversely, if u_O = 0 for every member and the clock rates at all the members' places agree, then f_O = f(t_O, p_O) for every member (step 9), these agree, and step 7 gives I = 0 between every two members. So &nbsp; (I = 0 between every two members) ⟺ (no member moves relative to the frame, and the clock rates at all the members' places agree).
26. Suppose J = 0 between every two members. For a member O, against the member (t_O, p_O, 0) (G28), step 8 gives γ(u_O) f(t_O, p_O) = γ(0) f(t_O, p_O) = 1 · f(t_O, p_O); f(t_O, p_O) > 0 (G2), so γ(u_O) = 1 and u_O = 0 (step 3). Then γ(u_O) = 1 for every member, and step 8 gives f(t_O, p_O) = f(t_O′, p_O′) between every two members. Conversely, with u_O = 0 and so γ(u_O) = 1 for every member, equal clock rates at the places give J = 0 between every two members (step 8). So &nbsp; (J = 0 between every two members) ⟺ (no member moves relative to the frame, and the clock rates at all the members' places agree).
27. Steps 25 and 26: &nbsp; (J = 0 between every two members) ⟺ (I = 0 between every two members); and with step 22, for every member O₀: &nbsp; ConservedAmong(𝓜/f_O₀) ⟺ (no member moves relative to the frame, and the clock rates at all the members' places agree).

*Part 7: conjunct (vi′).* Take members O and O′ with G8 to G13, and t = t_O = t_O′.

28. Step 12: the integral of f · dr between the places is ln(f(t, p_O′)/f(t, p_O)). If f(t, p_O) = f(t, p_O′), it is ln 1 = 0. If it is zero, the positive number f(t, p_O′)/f(t, p_O) (G12 at the ends) has the logarithm 0, so it is 1, and f(t, p_O) = f(t, p_O′). With G8: &nbsp; f(t_O, p_O) = f(t_O′, p_O′) ⟺ W/C² = 0. This is the statement of [`same_clock_iff_fdr_integral_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L65) along a path at that moment.

*Part 8: conjunct (vii), without G28, for every set.*

29. For members O and O′: &nbsp; γ(u_O) = γ(u_O′) ⟺ |u_O| = |u_O′|. If the energy factors agree, step 1 gives γ² (1 − |u_O|²/C²) = 1 = γ² (1 − |u_O′|²/C²) with the same γ² ≠ 0, so |u_O|²/C² = |u_O′|²/C², |u_O|² = |u_O′|², and, since a norm is not negative, |u_O| = |u_O′|. Conversely, γ depends on u only through |u|.
30. Suppose I = 0 and J = 0 between every two members. For members O and O′ write f = f(t_O, p_O), f′ = f(t_O′, p_O′), γ = γ(u_O), γ′ = γ(u_O′). Step 7: f/γ = f′/γ′, that is f γ′ = f′ γ. Step 8: γ f = γ′ f′. Then &nbsp; γf · (fγ′ − f′γ) + f′γ · (γf − γ′f′) = γγ′ (f² − f′²) = 0. γγ′ > 0 (step 1), so f² = f′², and f, f′ > 0 (G2) give f = f′. With f′ = f, γf = γ′f gives γ = γ′, and step 29 gives |u_O| = |u_O′|.
31. Conversely, if f(t_O, p_O) = f(t_O′, p_O′) and |u_O| = |u_O′| between every two members, then γ(u_O) = γ(u_O′) (step 29), so f_O = f_O′ and the energy factors γf agree: I = 0 and J = 0 between every two members (steps 7 and 8).

**Result.** For every space of places E, every setting, every clock rate f and every set D of observers with G2 and G3, and with the definitions G4 to G7:

- (i) exp I(O, O′) = f_O′/f_O for every two members; I(O′, O) = −I(O, O′) and I(O, O″) = I(O, O′) + I(O′, O″) for all observers O, O′, O″;
- (ii) for every two members and every path and history with G8 to G19: &nbsp; I(O, O′) = W/C² − 𝒦 &nbsp; and &nbsp; J(O, O′) = W/C² + 𝒦, &nbsp; with W/C² = ∫ₐᵇ g(t, x(s))(x′(s))/(C² f(t, x(s))) ds and 𝒦 = ∫ P(s)/En(s) ds over [a′, b′];
- (iii) for every two members O₀ and O: f_O · (𝓜/f_O₀) − 𝓜 = 𝓜(exp I(O₀, O) − 1), and f_O · (𝓜/f_O₀) = 𝓜 ⟺ I(O₀, O) = 0;
- (iv) ConservedAmong(𝓜) ⟺ f_O = 1 for every member; and for every member and every path with G20 to G26, the integral of f · dr along the path has a limit as b → ∞, and for every I∞ with G27: I∞ + ln γ(u_O) = −ln f_O, and f_O = 1 ⟺ I∞ + ln γ(u_O) = 0;
- (v) for every member O₀: ConservedAmong(𝓜/f_O₀) ⟺ I(O, O′) = 0 between every two members;
- (v′) (there is an X with ConservedAmong(X)) ⟺ I(O, O′) = 0 between every two members;
- (vi) if G28 holds: for every member O₀, ConservedAmong(𝓜/f_O₀) ⟺ (u_O = 0 for every member, and f(t_O, p_O) = f(t_O′, p_O′) between every two members); (J = 0 between every two members) ⟺ (I = 0 between every two members); and (I = 0 between every two members) ⟺ (u_O = 0 for every member, and f(t_O, p_O) = f(t_O′, p_O′) between every two members);
- (vi′) for every two members and every path with G8 to G13: f(t_O, p_O) = f(t_O′, p_O′) ⟺ ∫ₐᵇ g(t, x(s))(x′(s))/(C² f(t, x(s))) ds = 0;
- (vii) (I = 0 and J = 0 between every two members) ⟺ (f(t_O, p_O) = f(t_O′, p_O′) and |u_O| = |u_O′| between every two members). ∎

**What it means.** For observers in any motion, in every arrangement of energy, one fixed number is the amount of energy in every observer's law exactly when the integral of f · dr between every two of them, the work that changes the motion included, is zero; wherever it is not zero, the amount A reads from an observer's law is off by exactly 𝓜(e^I − 1). The clock rates follow the integral of f · dr between the places minus the work that changes the motion; the energy required follows their sum.

**The premise of general relativity this touches.** Einstein's derivation writes the amount of energy of the source as one number, fixed at infinite distance and the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)). Stated as a premise: the amount of energy of a source is one number, the same for every observer, whatever its place and its motion. By this theorem one number is the amount in the laws of a set of observers exactly when I = 0 between every two of them (v′), and the number fixed at infinite distance is that number exactly when, besides, each of their clock rates in A's units is 1 (iv); read in the law of an observer O, the number fixed in the units of O₀ is off by exactly 𝓜(e^I − 1), with I = I(O₀, O) (iii). The burden is on the premise wherever I ≠ 0. Where the premise and the theorem give the same amount, that agreement is not a result.

**The observation that could decide.** None of these observations is on file.
- The clock part, on which f_O = f/γ rests (special relativity at a place, IMPORT, reduced): the accumulated readings of a clock carried at a steady speed |u| relative to the observers on platforms at a place y₁, and of the clock of the observer on a platform at a place y₂, compared by signals over many returns. By conjunct (i) their rates, y₂'s against the carried clock's, are in the ratio exp I = f(y₂)γ(u)/f(y₁) exactly, and it is 1 exactly when I = 0 between them.
- A clock let go at rest at y₁ and the clock of y₁'s platform, each compared by signals with A's clock while the falling clock passes y₂: the falling clock has there the energy factor f(y₁)/f(y₂) ([`bridge_between_two_places_at_rest`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L582)), so by conjunct (i) their rates are in the ratio (f(y₂)/f(y₁))².
- The amount of energy in the law that an observer in motion writes, as it reads the source, set against the one fixed number: by conjunct (iii) they agree exactly when I = 0 between that observer and the observer in whose units the number was fixed.

**The author's sentence, with the hypothesis of (vi) and without it.** His sentence above names "the frame of reference that we're calculating" and "all frames of all objects". The mathematics gives:

- **With the hypothesis** (conjunct (vi)): for every member, the frame's own observer on the platform at its place, at its moment, is a member. This is our reading of his sentence, labelled so: "the frame of reference that we're calculating" is the frame K in which the calculation is done, and K's observers on platforms at the objects' places are among "all frames of all objects". With it, the number fixed in a member's units is the amount in every member's law exactly when no member moves relative to the frame and the clock rates at all their places agree; I = 0 between every two members exactly when J = 0 between every two members, so I = 0 and J = 0 hold together, and the result does not depend on which of the two integrals the requirement names. For members at one moment, with (vi′), the condition reads: no member moves relative to the frame, and the integral of f · dr along every path between their places with G9 to G13 is zero.
- **Without it** (conjunct (vii), for every set): I = 0 and J = 0 between every two members hold together exactly when the clock rates at all the members' places agree and all the members' speeds agree. Members at places of equal clock rate moving at equal speeds in different directions meet both.
- **Why.** I follows the clock rate f/γ, and J follows the energy factor γf; between two members both are zero exactly when f and γ agree, and γ depends only on the speed. Against the frame's own observer on the platform at its place, a member has I = −ln γ(u_O) and J = +ln γ(u_O), each zero exactly when γ(u_O) = 1, that is, exactly when the member does not move relative to the frame: that is how the hypothesis brings the motion relative to the frame into both integrals. Without it, a net force that only turns a motion and keeps its speed does no work, and it enters neither integral.

**What it does not show.** As the Lean file states it:
- The integral form, conjuncts (ii), (iv) and (vi′), is taken at one moment, on a frame of the calculation whose line element has no term joining the time and a place. For a frame whose line element joins the time and a place, I carries a third term besides W/C² and −𝒦, the change of ln(1 − β/(C²f²)), with β set by that joining term and the direction of the motion; whether that term is an integral of f · dr is not yet understood, and on our side such a line element is not derived. The lemma [`conservedAmong_fixed_iff`](#conservedamong_fixed_iff) holds there, with each observer's clock rate read from that line element: what is missing for that class is the integral form, not the algebra.
- The push's f · dr along a carried path, for an arrangement that changes in time, is not in this file, and no conjunct uses it.
- Nothing about a solution of Einstein's equations: the object here is the one fixed number, not a solution.

**How to calculate with it.** Given the members (each a moment, a place and a velocity) and the clock rate, the lines below give I and J between any two of them, and what one fixed number misses in each member's law, in A's units. The marks (i) to (vii) are the conjuncts above.

```
INPUT  f(t, y)    the clock rate of the observer on a platform at the place y at the moment t,
                  in the units of A, the observer at infinite distance
       C          the speed of light
       𝓜          the complete amount of energy, in A's units
       members    O = (t_O, p_O, u_O): a moment, a place, and a velocity relative to the
                  observer on the platform there, read on its rods and clock; |u_O| < C

gamma(u)  := 1 / sqrt(1 - |u|^2 / C^2)        # the energy factor; it depends only on |u|
f_O       := f(t_O, p_O) / gamma(u_O)         # O's clock rate in A's units (obsClock)

# between any two members O and Q
I(O, Q)   := ln f_Q - ln f_O                                         # fdrBetween; exp(I) = f_Q / f_O   (i)
J(O, Q)   := ln(gamma(u_Q) * f(t_Q, p_Q)) - ln(gamma(u_O) * f(t_O, p_O))   # fdrRequired

# the same two, as integrals, for members at one moment t                                  (ii)
W_C2      := integral of g(t, x(s))(x'(s)) / (C^2 f(t, x(s))) ds   along any path x from p_O to p_Q
           = ln f(t, p_Q) - ln f(t, p_O)
K         := integral of P(s) / En(s) ds   over any history of the forces from u_O to u_Q,
             with En = mu C^2 gamma(v) read on the platforms and P its rate (the net force's f . dr per step)
           = ln gamma(u_Q) - ln gamma(u_O)
I(O, Q)   = W_C2 - K
J(O, Q)   = W_C2 + K

# what one fixed number misses in the law of each member O                                 (iii)
X         := 𝓜 / f_O0                         # the number fixed in the units of the member O0
A_reads   := f_O * X                          # = 𝓜 * exp(I(O0, O))
miss      := f_O * X - 𝓜                      # = 𝓜 * (exp(I(O0, O)) - 1); zero exactly when I(O0, O) is zero

# the number fixed at infinite distance, X := 𝓜                                            (iv)
miss      := 𝓜 * (f_O - 1)                    # zero exactly when f_O is 1
I_inf     := integral of f . dr from p_O out to infinite distance, at the moment t_O
f_O        = exp(-(I_inf + ln gamma(u_O)))   # f_O is 1 exactly when I_inf + ln gamma(u_O) is zero

# one number in every member's law                                                         (v), (v')
it exists exactly when I(O, Q) is zero between every two members; it is then 𝓜 / f_O for every member

# I and J zero together between every two members                                          (vi), (vii)
for every set: exactly when f(t_O, p_O) and |u_O| agree between every two members
with the frame's own observers among the members: exactly when every u_O is zero and f(t_O, p_O) agrees
```

---

## `fixed_at_infinity_with_platforms`

Lean proof: [line 754](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L754)

**What it proves.** Conjunct (vi) of [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L416), extended to the number fixed at infinite distance. For every real inner-product space E of places, every setting, every clock rate f of the moment and the place, and every set D of observers with f > 0 at every member's place and every member's speed below C: if the frame's own observer on the platform at every member's place, at that member's moment, is a member (the hypothesis of (vi)), then 𝓜, the number fixed at infinite distance, is the amount of energy in every member's law exactly when no member moves relative to the frame and the clock rate at every member's place is 1.

**Which theorem it extends, and how.** Conjunct (vi) of `fixed_amount_conserved_iff_fdr_zero` says, with the same hypothesis, that the number fixed in a member's units, 𝓜/f_O₀, is the amount in every member's law exactly when no member moves relative to the frame and the clock rates at all the members' places agree. This theorem says it of the number fixed at infinite distance, 𝓜, with the clock rate at every member's place equal to 1 where (vi) has the clock rates at all the members' places agreeing. Neither (vi) (it speaks of the number fixed in a member's units) nor (iv) (it does not carry the hypothesis of (vi)) gives it; it is proved from (iv) and from [`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L583). Nothing of (vi) is weakened.

**What is under test.** Of the objects of Einstein's that a result can test (his test of conservation, his one fixed number for the amount of energy, a solution of his equations), this theorem tests his one fixed number, the amount of energy of the source written as one number, fixed at infinite distance and the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)). It does not test his test ∇_μT^μν = 0, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029)), and it does not test a solution of his equations. The number 𝓜 is on the comparison side: it appears only inside the statement, never as a hypothesis.

**Symbols.** As in the section of `fixed_amount_conserved_iff_fdr_zero`: E, the places, any real inner-product space; G, C and 𝓜, the constants of the Lean's `Setting S`; A, the observer at infinite distance, at rest there, with clock rate 1; f(t, y), the clock rate in A's units of the observer on a platform at the place y at the moment t; an observer O = (t_O, p_O, u_O), a moment, a place and a velocity relative to the observer on the platform at p_O at t_O; D, any set of observers, the members; γ(u) = 1/√(1 − |u|²/C²) (definition [`energyFactor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L522)); f_O = f(t_O, p_O)/γ(u_O), O's clock rate in A's units; ConservedAmong(X), short for f_O · X = 𝓜 for every member O.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION (𝓜 > 0 is used, through (iv)) |
| G2 | f(t_O, p_O) > 0 for every member O | hypothesis `hpos` | mathematics (the places where an observer can be on a platform) |
| G3 | \|u_O\|² < C² for every member O | hypothesis `hu` | the class |
| G4 | For every member O, the frame's own observer on the platform at O's place at O's moment, (t_O, p_O, 0), is a member | `hK : ∀ O ∈ D, (O.1, O.2.1, (0 : E)) ∈ D` | a HYPOTHESIS of this statement only: our reading of the author's sentence quoted in the section of `fixed_amount_conserved_iff_fdr_zero`, labelled so, as G28 there (HINT for his sentence; the reading is ours). Without it the mathematics gives (iv) of that section: 𝓜 is the amount in every member's law exactly when f_O = 1, that is f(t_O, p_O) = γ(u_O), for every member |
| G5 | The amount in each member's law: f_O · m_O = 𝓜 | definition [`ConservedAmong`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L166) | as G4 of the section of `fixed_amount_conserved_iff_fdr_zero` |
| G6 | O's clock rate in A's units: f_O = f(t_O, p_O)/γ(u_O) | definition [`obsClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L302) | as G5 of that section: special relativity at a place (IMPORT, reduced) for its reading as that clock rate |

The clock rate f, the set D, the moments, the places and the velocities below C are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. The 1 is the clock rate of A: the conversion to A's units. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. Conjunct (iv) of [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L416), its first clause, with G1 to G3: &nbsp; ConservedAmong(𝓜) ⟺ f_O = 1 for every member O.
2. γ(0) = 1 ([`gam_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/SR/FromConservation.lean#L128)), so the frame's own observer (t_O, p_O, 0) has the clock rate &nbsp; f(t_O, p_O)/γ(0) = f(t_O, p_O).
3. [`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L583), taken with the clock rate 1 and the amount 𝓜 (so that 1 · 𝓜 = 𝓜): its conjunct &nbsp; u = 0 ⟺ 1/γ(u) = 1, &nbsp; for every u with |u|² < C².
4. Suppose f_O = 1 for every member. For a member O, the observer (t_O, p_O, 0) is a member (G4), so its clock rate is 1, and by step 2 &nbsp; f(t_O, p_O) = 1. &nbsp; Then f_O = 1/γ(u_O) = 1, and step 3 (G3) gives u_O = 0.
5. Conversely, if u_O = 0 and f(t_O, p_O) = 1 for every member, then f_O = 1/γ(u_O), and step 3 gives 1/γ(u_O) = 1: f_O = 1 for every member.
6. Steps 1, 4 and 5: &nbsp; ConservedAmong(𝓜) ⟺ (u_O = 0 for every member O, and f(t_O, p_O) = 1 for every member O). ∎

**Result.** For every space of places E, every setting, every clock rate f and every set D of observers with G2, G3 and G4: ConservedAmong(𝓜) ⟺ (u_O = 0 for every member O, and f(t_O, p_O) = 1 for every member O). ∎

**With (iv): the integral of f · dr out to infinite distance.** For a member O, apply the integral clause of (iv) of `fixed_amount_conserved_iff_fdr_zero` to the member (t_O, p_O, 0) (a member by G4), along a path from p_O out to infinite distance with G20 to G26 of that section: since γ(0) = 1 and ln 1 = 0, &nbsp; I∞ = −ln f(t_O, p_O), &nbsp; so f(t_O, p_O) = 1 exactly when I∞, the integral of f · dr from p_O out to infinite distance at the moment t_O, is zero. So, with G4: 𝓜 is the amount in every member's law exactly when no member moves relative to the frame and the integral of f · dr from every member's place out to infinite distance is zero, along every path out to infinite distance that meets the hypotheses of (iv). Where no such path leaves a member's place, the statement speaks of the clock rate there only. This is the transitive argument through (iv) and this theorem, made explicit; it has no Lean statement of its own.

**What it means.** With the frame's own observers on platforms at the members' places among the members, the number fixed at infinite distance is the amount of energy in every member's law exactly when nothing moves relative to the frame and every member's clock rate is A's. Wherever a member moves relative to the frame, or the clock rate at a member's place is not 1 (wherever the integral of f · dr from that place out to infinite distance is not zero), 𝓜 is not the amount in every member's law.

**The premise of general relativity this touches.** Einstein's derivation writes the amount of energy of the source as one number, fixed at infinite distance and the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)). Stated as a premise: that number is the amount of energy in the law of every observer, whatever its place and its motion. By this theorem, with the frame's own observers among the members, it is the amount in every member's law exactly when no member moves relative to the frame and the clock rate at every member's place is 1, exactly when the integral of f · dr from every member's place out to infinite distance is zero. The burden is on the premise wherever a member moves relative to the frame or that integral is not zero. Where the premise and the theorem give the same amount, that agreement is not a result.

**The observation that could decide.** None is on file. The clock of the platform at a member's place against A's clock, compared by signals (its rate is f(t_O, p_O)); and the amount of energy in the law that each member writes, set against the number fixed at infinite distance (by step 1 they agree exactly when f_O = 1).

**What it does not show.**
- The integral form with it is (iv)'s, taken at the member's moment on a frame of the calculation whose line element has no term joining the time and a place, as the section of `fixed_amount_conserved_iff_fdr_zero` says.
- Nothing about a solution of Einstein's equations: the object here is the one fixed number, not a solution.

**How to calculate with it.**

```
INPUT  f(t, y)    the clock rate of the observer on a platform at the place y at the moment t, in A's units
       members    O = (t_O, p_O, u_O), |u_O| < C, with the frame's own observer (t_O, p_O, 0) among them

X := 𝓜                                    # the number fixed at infinite distance
f_O := f(t_O, p_O) / gamma(u_O)           # O's clock rate in A's units
miss := 𝓜 * (f_O - 1)                     # what X misses in O's law, in A's units                     (iv)
X is the amount in every member's law  <=>  every u_O is zero  and  every f(t_O, p_O) is 1
with (iv):  f(t_O, p_O) is 1  <=>  I_inf, the integral of f . dr from p_O out to infinite distance at t_O, is zero
```
