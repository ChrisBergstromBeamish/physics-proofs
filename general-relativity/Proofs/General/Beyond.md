# Physics proofs for `Beyond.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Beyond.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean)

One section per Lean proof, under the Lean proof's own name, in the order of the Lean file, except that `family_hz_iff_pair`, the last theorem of the file, stands before `residue_same_along_zero_set`, whose conjunct (i) it completes. The steps of each proof are folded into the section of the proof that uses them, each linked. Each statement is mathematics, for every value, every space and every function; the physics is in its reading, with the hypotheses past Z named below, none derived. The file `Proofs/Math/B10_LevelSet.lean` is pure mathematics (proved by Codex from statements frozen by the controller, and verified by the controller): this page cites it as a library and writes no physics proof of it. The worked examples of these statements are the page [`BeyondExamples.lean`](../Instances/BeyondExamples.md).

The general derivation: `doc10\derive\BEYOND_GENERAL.md`, sections 3 to 8 and 14, as corrected by its independent check `reviews\CHECK-BEYOND.md` (C3: a tree of paths; C5: every body, HP not used; C6: the places at a value of A's time; C11: HB; C13: the energy factor past Z a definition; C17: the residue). The document: *Beyond an Observer's Causal Boundary: the Calculation Through Intermediate Observers* (Document 11, folder `doc10`).

**The setting, for every section.**
- A: the observer at infinite distance. f: the clock rate of the observer on a platform at a place, as a share of A's.
- C's family: observers in free motion, with own time T, own rulers σ (a bilinear form at each place), velocity V relative to the grid and energy factor e_C. C's description: ĝ_C = −C²dT² + σ(dx − V dT, dx − V dT).
- F = 1 − σ(V, V)/C², the family's share; β = σ(V, ·), a linear form at each place.
- ξ_A = e_C·∂_T, A's time translation. f² := −ĝ_C(ξ_A, ξ_A)/C² = e_C²·F: on the side of the platforms the square of A's clock rate share; a real number at every place of C's description, negative past Z.
- Z: the set where f² = 0, that is F = 0. Z is named only as that set. This page does not call Z a causal boundary: a place fixed by a clock rate reaching zero is the same for every observer whose clock rate is finite and not zero (Document 6, 3.6 (a)).
- B: a body (rest amount μ > 0) or a quantum of light; τ_B, its own time; U_B, its velocity; e_B := −ĝ_C(ξ_A, U_B)/C², its energy factor in A's units: γ_B·f on the side of the platforms, a definition past Z (CHECK-BEYOND C13).
- t_A: A's time. On the side of the platforms it is A's clock time, with dt_A = ξ_A♭/ĝ_C(ξ_A, ξ_A); past Z it is the function with the same differential.
- D: a region of places and moments with places on both sides of Z.

**The hypotheses past Z**, as the Lean file names them, each with its label (none derived; each is part of NU-8). No reading on this page carries one silently.

| | Statement | Label |
|---|---|---|
| HC | C's description −C²dT² + σ(dx − V dT, dx − V dT), with σ positive definite, σ and V twice continuously differentiable and independent of T, continues through Z on D | HYPOTHESIS (NU-8); not derived past Z. `residue_same_along_zero_set` needs two derivatives as well, not three; `energy_factor_constant_straightest` asks three, through `IsC3MetricOn` |
| HP | Free bodies and light follow the straightest paths of that description | HYPOTHESIS (NU-8). DERIVED where observers can be on platforms in the class of Document 6, 3.5 (ii); not derived past Z. An arrangement that has a Z is not in that class, and on its side of the platforms HP is a hypothesis too (Document 5's placeholder A5:10) |
| HZ | No term joins A's time and a place on D: ξ_A♭ ∧ dξ_A♭ = 0 | HYPOTHESIS past Z; on the side of the platforms, the class of Document 6, 3.4 (ii) |
| HV | The family moves across Z | HYPOTHESIS |
| HB | The body or quantum is a probe: its own amount does not change the clock rates, the rulers or the family's description | HYPOTHESIS (CHECK-BEYOND C11). For a body whose own amount changes them: Document 5's placeholders A5:10 and A5:12 |
| HM | A3.4 read at the moments of C's account | HYPOTHESIS (Document 5's placeholder A5:1) |
| HX | Where the content of the arrangement moves, the clock rates and the rulers outside it do not change in A's time, so that ξ_A exists there | HYPOTHESIS (Document 5's placeholder A5:3); part of HC's independence of T |
| D1 | A's time continued past Z with a real additive constant, which no reading fixes | DEFINITION, a choice stated. With the analytic continuation A's time is complex past Z, and `two_places_one_value` does not apply (CHECK-BEYOND C6) |
| L2 | Special relativity at a place | IMPORT, reduced |

**Which of Einstein's objects these statements test:** none (his test, his one fixed number, a solution of his equations).

**Where these statements meet established physics: the bridge, then the extension.** The premises of general relativity they touch, as premises (IMPORT, comparison side; the document's E2 and E3; the derivation, section 9). E2: one causal boundary for every observer, which general relativity places where the clock rate of its solution reaches zero (here Z, which is not called a causal boundary). E3: one description laid over both sides of it, the momentum of a body passing it described in that one description.

- *The bridge.* Z, where the calculation of every observer on a platform stops, is one set for all of them (Document 6, 3.6 (a)): the surface where the clock rate in A's units reaches zero, where general relativity places E2's boundary. From the side of the platforms, with no hypothesis past Z, A's time for a body's arrival there has no bound ([`time_without_bound_before`](#time_without_bound_before)); with HC, HP and HV, nothing sent from past Z reaches Z or the side of the platforms ([`nothing_moves_against_body`](#nothing_moves_against_body)). Every statement here holds for every description of C's form, and general relativity's own description of the inside in Example II of [the worked examples](../Instances/BeyondExamples.md) is one of them (IMPORT, comparison side). Noether's statement for the time translation, along every straightest path of a description whose components do not depend on the time coordinate, is [`energy_factor_constant_straightest`](#energy_factor_constant_straightest).
- *The extension.* E3's one description laid over both sides is here the named pair HC and HP: the description of a family of observers in free motion, which has a value at Z ([`family_description_det`](#family_description_det)), continued past Z and carrying the paths there. On that pair these statements extend A's own time past Z, the continuation of a change of variables in which A's clock rate share is imaginary: it runs the other way along a body's path ([`rate_sign`](#rate_sign)), has a body at a place on each side of Z at every large value ([`two_places_one_value`](#two_places_one_value)), has one residue at Z for every path through a piece of simple zeros ([`residue_same_along_zero_set`](#residue_same_along_zero_set)), and keeps the totals of a quantity kept along each path only with the sign of dt/dτ at each place ([`signed_crossings`](#signed_crossings)); its additive constant is fixed by no reading (D1). E2's premise that Z is the causal boundary of every observer is used by no statement here: the observers' own surfaces, each where the observer's own law with the amount it reads gives 2G·m_P/(C²R) = 1, are not shared by observers whose clock rates differ ([`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer), (iv); for each observer, [`own_length_surface_equality`](../General/CausalBoundary.md#own_length_surface_equality)). Every reading past Z carries HC and HP, and the burden is on them (the derivation, section 9 (b); CHECK-BEYOND, section 8).

No statement on this page names a body, a place, a shape or L; there is no difference between inside and outside L.

---

## `platform_time_rate`

The author (3 December 2026): "We should be able to use a temporary frame of reference where it is defined at that point. Then, we can use the frame of reference as a scale factor to infer the math."

Lean proof: [line 121](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121)

**What it proves.** For every C ≠ 0, every value F ≠ 0 of the family's share, every rate Ṫ of the family's time and every value s: &nbsp; Ṫ + s/(C²F) = ẽ/F, &nbsp; with &nbsp; ẽ = F·Ṫ + s/C². Read at a place of C's description where F ≠ 0, along any path with velocity U = (Ṫ, ẋ) and s = σ(V, ẋ): the platforms' time of the split, dt_s = dT + σ(V, dx)/(C²F), runs at ẽ/F per unit of the path's own time; and with e = e_C·ẽ and f² = e_C²F, A's time runs at dt_A/dτ = e/f² (B1, the derivation's T4.1).

**What is under test.** None of Einstein's objects (his test, his one fixed number, a solution of his equations); the Lean names none. It bears on the premise named below.

**Symbols.** As in the setting above. Ṫ is the Lean's `Td`; s = β(ẋ) = σ(V, ẋ); ẽ, the path's energy factor in the family's units.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C ≠ 0 | `hC` | mathematics |
| G2 | F ≠ 0: a place that is not on Z | `hF` | mathematics |

C, F, Ṫ and s are any real numbers. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. C ≠ 0 and F ≠ 0 (G1, G2), so C²F ≠ 0, and &nbsp; (F·Ṫ + s/C²)/F = Ṫ + s/(C²F) &nbsp; (arithmetic).
2. *The reading* (the derivation's T4.1; not in the Lean statement). In C's description, &nbsp; ĝ_C(∂_T, U) = −C²Ṫ + σ(−V, ẋ − ṪV) = −C²(F·Ṫ + σ(V, ẋ)/C²) = −C²ẽ, &nbsp; and &nbsp; ĝ_C(∂_T, ∂_T) = −C² + σ(V, V) = −C²F. With ξ_A = e_C∂_T: &nbsp; e = −ĝ_C(ξ_A, U)/C² = e_C·ẽ &nbsp; and &nbsp; f² = −ĝ_C(ξ_A, ξ_A)/C² = e_C²F.
3. With HZ, ξ_A♭/ĝ_C(ξ_A, ξ_A) is the differential of a function t_A on each side of Z, so &nbsp; dt_A/dτ = ĝ_C(ξ_A, U)/ĝ_C(ξ_A, ξ_A) = e/f² = ẽ/(e_C F), &nbsp; and by step 1 &nbsp; dt_s/dτ = Ṫ + s/(C²F) = ẽ/F = e_C·dt_A/dτ.
4. This is the split of the step, [`faller_split`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L239), read at a place. On the side of the platforms the split turns the platforms' description into C's, and there e = γf (the derivation's T1.3).

**Result.** For every C ≠ 0, F ≠ 0, Ṫ and s: &nbsp; Ṫ + s/(C²F) = (F·Ṫ + s/C²)/F. ∎

**What it means.** Where an observer on a platform has no calculation, an observer in free motion has one, and A's time is recovered from it: along every path, at every place where F ≠ 0, A's time runs at e/f², with f² = e_C²F, A's clock rate share squared, as the scale factor. On the side of the platforms this is the conversion of durations (A3.2); past Z it is the rate in C's description.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* On the side of the platforms the rate is the conversion of durations: special relativity at a place (L2, IMPORT, reduced) gives an interval dτ of the path's own time as γ·dτ on the clock of the platform at its place, and A3.2 gives γ·dτ/f of A's time, so dt_A/dτ = γf/f² = e/f² (the derivation's T1.3).
- *The extension.* The same rate, e/f², holds at every place of C's description where F ≠ 0, the places past Z included. Past Z the rate is read in C's description (HC, HZ), not derived there. The burden is on HC and HZ.

**What it does not show.** As the docstring says it: past Z the rate is read in C's description (HC, HZ), not derived there. On Z itself (F = 0) the statement says nothing: F ≠ 0 is its hypothesis.

**How to calculate with it.**

```
INPUT  C, sigma(x), V(x)    C's description: -C^2 dT^2 + sigma(dx - V dT, dx - V dT)
       e_C                  the family's energy factor (xi_A = e_C d/dT)
       a path with rates (Tdot, xdot) per unit of its own time, at a place where F is not zero

F          := 1 - sigma(V, V) / C^2       # the family's share; f^2 = e_C^2 F
s          := sigma(V, xdot)              # beta applied to xdot
e~         := F Tdot + s / C^2
dt_s/dtau  := Tdot + s / (C^2 F)          # = e~ / F: the platforms' time of the split
e          := e_C e~                      # the path's energy factor in A's units
dt_A/dtau  := e / f^2                     # = e~ / (e_C F); HZ for t_A to be a function
```

---

## `rate_sign`

The author (4 December 2026): "We used frame C to infer what happens at frame A after it crosses (time moves backwards and we have two solutions."

Lean proof: [line 129](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129)

**What it proves.** For every e > 0 and every F: &nbsp; F > 0 gives e/F > 0, &nbsp; and F < 0 gives e/F < 0. Read with e = e_B, B's energy factor, and F = f² along B's path: dt_A/dτ_B = e_B/f² ([`platform_time_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121)) is positive where observers can be on platforms (f² > 0) and negative past Z (f² < 0): A's time continued past Z runs backward along B's path (B2, the derivation's T4.2).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** e, any positive number, read as e_B. F, any real number (the Lean's `F`), read as f² = e_C²F along B's path.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | e > 0 | `he` | mathematics. Its reading, e = e_B > 0 and the same along B's path, rests on HC, HP and HB: B comes from the side of the platforms, where e_B = γ_B·f > 0 |

e and F are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. If F > 0: e/F is a positive number over a positive one, so it is positive.
2. If F < 0: e/F is a positive number over a negative one, so it is negative.
3. *The reading.* By [`platform_time_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121), dt_A/dτ_B = e_B/f². On the side of the platforms e_B = γ_B·f > 0 (the derivation's T1.3). With HC, HP and HB, e_B is the same along B's straightest path through Z ([`energy_factor_constant_straightest`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L724); with two derivatives, [`energy_factor_constant_of_differentiable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L819)). Past Z, f² = e_C²F < 0. So dt_A/dτ_B > 0 before Z and dt_A/dτ_B < 0 past it.

**Result.** For every e > 0 and every F: &nbsp; (0 < F ⟹ 0 < e/F) &nbsp; and &nbsp; (F < 0 ⟹ e/F < 0). ∎

**What it means.** Past Z, B's own time runs forward while A's continued time runs backward along B's path. This is the sentence quoted above, "time moves backwards", in the form the mathematics carries: derived on HC, HP and HB.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* Where observers can be on platforms (f² > 0), the first conjunct gives dt_A/dτ_B = e_B/f² > 0: A's time runs forward along B's path, as the conversion of durations gives it (A3.2, with special relativity at a place, L2).
- *The extension.* E3's one description laid over both sides is here the pair HC and HP. A's time continued past Z in that one description: on HC, HP and HB it runs the other way there, the second conjunct, while B's own time runs forward. The burden is on HC and HP.

**What it does not show.** As the docstring says it: its reading (e = e_B > 0, the same along B's path) rests on HC, HP and HB. Without HC and HP nothing past Z is derived, and A's time along B's path is defined only up to Z (the derivation's T4.2). The additive constant of A's time past Z is fixed by no reading (D1); the sign does not depend on it.

**How to calculate with it.**

```
INPUT  e_B > 0         B's energy factor, the same along its path (HC, HP, HB)
       f^2             along B's path (f^2 = e_C^2 F in C's description)

dt_A/dtau_B := e_B / f^2
   f^2 > 0  (observers can be on platforms):   A's time runs forward
   f^2 < 0  (past Z, on HC, HP, HB):           A's time runs backward
```

---

## `nothing_moves_against_body`

Lean proof: [line 142](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142)

**The premises of this *cannot*, listed first.** HC (C's description continued past Z: HYPOTHESIS, NU-8, not derived past Z); HV (the family moves across Z: HYPOTHESIS); L2 (special relativity at a place, IMPORT reduced: every body and quantum moves with ‖w‖ ≤ C relative to the family's member at its place). HP is not used: the inequality holds for every body, whatever acts on it (CHECK-BEYOND C5). Without HC nothing past Z is derived, and no *cannot*.

**What it proves.** For every real inner-product space of places, every C > 0, every V with ‖V‖ > C and every w with ‖w‖ ≤ C: &nbsp; ‖V‖(‖V‖ − C) ≤ ⟪V, V + w⟫ &nbsp; and &nbsp; 0 < ⟪V, V + w⟫. Read past Z with the inner product of σ: there f² < 0, that is σ(V, V) > C², so the family moves faster than C relative to where a platform would be; a body or quantum with velocity V + w relative to the grid, w its velocity relative to the family's member at its place, has a positive component along V. Nothing moves against the family, a body included (B3, the derivation's T4.6 (b) with CHECK-BEYOND C5).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** E, any real inner-product space of places (past Z: the places with σ's inner product at the place). V, the family's velocity. w, the velocity of a body or quantum relative to the family's member at its place. ⟪·, ·⟫ and ‖·‖, the inner product and its norm.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C > 0 | `hC` | mathematics |
| G2 | ‖V‖ > C | `hV` | read past Z: f² = e_C²F < 0, that is σ(V, V) > C², on HC and HV (HYPOTHESES, not derived past Z) |
| G3 | ‖w‖ ≤ C | `hw` | L2, special relativity at a place (IMPORT, reduced) |

The space, V and w are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis; HC is the premise of that kind, named.

**Derivation.**

1. ⟪V, V + w⟫ = ‖V‖² + ⟪V, w⟫ &nbsp; (the inner product is linear, and ⟪V, V⟫ = ‖V‖²).
2. |⟪V, w⟫| ≤ ‖V‖·‖w‖ (Cauchy–Schwarz), so &nbsp; ⟪V, w⟫ ≥ −‖V‖·‖w‖.
3. ‖V‖ > C > 0 (G1, G2) and ‖w‖ ≤ C (G3), so &nbsp; ‖V‖·‖w‖ ≤ ‖V‖·C.
4. Steps 1 to 3: &nbsp; ⟪V, V + w⟫ ≥ ‖V‖² − ‖V‖·C = ‖V‖(‖V‖ − C).
5. ‖V‖ > 0 and ‖V‖ − C > 0, so ‖V‖(‖V‖ − C) > 0, and with step 4, ⟪V, V + w⟫ > 0.
6. *The reading* (the derivation's T4.6 (b)). By HV, Z is a level set of a function φ, larger on the side of the platforms, and past Z the family's velocity points along −∇_σφ, so ∇_σφ = −(|∇φ|/‖V‖)·V. Along every path of a body or quantum there: &nbsp; dφ/dT = σ(∇φ, V + w) = −(|∇φ|/‖V‖)·⟪V, V + w⟫ ≤ −|∇φ|·(‖V‖ − C) < 0. φ falls along every such path, and none reaches Z or the side of the platforms.

**Result.** For every real inner-product space, every C > 0, every V with ‖V‖ > C and every w with ‖w‖ ≤ C: &nbsp; ‖V‖(‖V‖ − C) ≤ ⟪V, V + w⟫ &nbsp; and &nbsp; 0 < ⟪V, V + w⟫. ∎

**What it means.** On HC, HV and L2, nothing sent from past Z reaches Z or the side of the platforms, and energy obtained on the way does not change it: the inequality holds for every ‖w‖ ≤ C, whatever acts on the body. So an observer on a platform registers nothing sent from past Z, and nothing of the passage itself; what it holds of a body past Z is C's account converted, never a reading.

**Where it meets established physics: the bridge, then the extension.** The premises it touches: E2 and E3.
- *The bridge.* Special relativity at a place (L2) is used as it is stated: every body and quantum moves with ‖w‖ ≤ C relative to the family's member at its place. With HC and HV the statement gives, at Z, what a causal boundary separates (the derivation, section 9: which surface separates what an observer registers from what it does not): nothing sent from past Z reaches Z or the side of the platforms, so no observer on a platform registers it.
- *The extension.* The inequality holds for every body, whatever acts on it, energy obtained on the way included (HP not used, CHECK-BEYOND C5); and what an observer on a platform holds of a body past Z is C's account converted, never a reading (the derivation's T4.6 (b)). HC is the description of the region past Z continued there, the kind of premise general relativity supplies, E3's form here; without HC nothing past Z is derived, and no *cannot*. The burden is on HC.

**The observation that could decide.** A registration, by an observer on a platform, of a quantum or a body whose origin past Z is established independently would show HC or HV false as used here (not HP). None is named (CHECK-BEYOND, section 8).

**What it does not show.** As the docstring says it: HC and HV are not derived past Z; without HC nothing past Z is derived, and no *cannot*. It says nothing of the side of the platforms: before Z, what an observer on a platform receives from a body is Document 6, 3.6 (the derivation's T4.6 (a)).

**How to calculate with it.**

```
INPUT  C; at a place past Z: the family's velocity V, with |V|_sigma > C        (HC, HV)
       any body or quantum: w, its velocity relative to the family's member, |w|_sigma <= C   (L2)

sigma(V, V + w) >= |V| (|V| - C) > 0                      # it moves with the family
with V along -grad phi (HV):   d phi/dT <= -|grad phi| (|V| - C) < 0      # phi falls: nothing reaches Z
```

---

## `nothing_moves_against`

Lean proof: [line 160](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L160)

**The premises of this *cannot*, listed first.** Those of [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142): HC and HV (not derived past Z) and L2. HP is not used.

**What it proves.** For every real inner-product space of places, every C > 0, every V with ‖V‖ > C and every m with ‖m‖ = 1: &nbsp; ‖V‖(‖V‖ − C) ≤ ⟪V, V + C·m⟫ &nbsp; and &nbsp; 0 < ⟪V, V + C·m⟫. Read past Z: light moving in any direction m relative to the family's member at its place has a positive component along V (B3 for light).

**Which theorem it applies.** [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142), with w = C·m.

**What is under test.** None of Einstein's objects; the Lean names none.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C > 0 | `hC` | mathematics |
| G2 | ‖V‖ > C | `hV` | as G2 of `nothing_moves_against_body` (HC, HV) |
| G3 | ‖m‖ = 1: light moves at C relative to the family's member at its place | `hm` | L2, special relativity at a place (IMPORT, reduced) |

The space, V and m are any. There is no difference between inside and outside L.

**Derivation.**

1. ‖C·m‖ = |C|·‖m‖ = C, since C > 0 and ‖m‖ = 1. So w = C·m has ‖w‖ ≤ C.
2. [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142) with w = C·m gives both inequalities. ∎

**Result.** ‖V‖(‖V‖ − C) ≤ ⟪V, V + C·m⟫ &nbsp; and &nbsp; 0 < ⟪V, V + C·m⟫. ∎

**What it means.** On HC, HV and L2, no light sent past Z reaches Z or the side of the platforms.

**Where it meets established physics: the bridge, then the extension.** As in the section above, for light: E2 and E3. The bridge is special relativity at a place (L2): light moves at C relative to the family's member at its place. The extension is past Z, on HC and HV, with the burden on HC.

**What it does not show.** As in the section above.

**How to calculate with it.**

```
INPUT  C; V past Z with |V|_sigma > C (HC, HV); light in the direction m, |m| = 1, relative to the family (L2)
sigma(V, V + C m) >= |V| (|V| - C) > 0
```

---

## `two_places_one_value`

The author (4 December 2026): "We used frame C to infer what happens at frame A after it crosses (time moves backwards and we have two solutions."

Lean proof: [line 212](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L212)

**What it proves.** For every a < c < b and every function t that is continuous and strictly increasing on [a, c) with no upper bound as x → c from below, and continuous and strictly decreasing on (c, b] with no upper bound as x → c from above:
- every y ≥ max(t(a), t(b)) is taken at a unique place of [a, c) and at a unique place of (c, b];
- every y with min(t(a), t(b)) ≤ y < max(t(a), t(b)) is taken at a unique place of [a, c) ∪ (c, b];
- no y < min(t(a), t(b)) is taken.

Read with t as A's time along B's path, continued past Z with a real additive constant (D1), x the parameter along the path, a its start, c its passage of Z and b its end: at every value of A's time at least max(t_A(start), t_A(end)), A's description has B at a place on each side of Z; between the smaller and the larger of the two, at a unique place; below both, at no place of the followed part (B4, the derivation's T4.4 as corrected by CHECK-BEYOND C6).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** t, any function of the reals; a < c < b; [a, c) and (c, b], the parts of the path before and past c.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | a < c < b | `hac`, `hcb` | mathematics. Read: a, the start of B's followed path; c, its passage of Z; b, its end past Z |
| G2 | t is continuous on [a, c) | `hc1` | mathematics. Read: A's time along B's path before Z (HZ for it to be a function) |
| G3 | t is strictly increasing on [a, c) | `hm1` | mathematics. Read: dt_A/dτ_B > 0 before Z ([`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129), its first conjunct) |
| G4 | t → +∞ as x → c from below | `hl1` | mathematics. Read: [`time_without_bound_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L274) |
| G5 | t is continuous on (c, b] | `hc2` | mathematics. Read: A's time continued past Z with a real constant (D1; HC, HZ) |
| G6 | t is strictly decreasing on (c, b] | `hm2` | mathematics. Read: dt_A/dτ_B < 0 past Z (`rate_sign`, its second conjunct, on HC, HP, HB), with B staying past Z (HV; [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142)) |
| G7 | t → +∞ as x → c from above | `hl2` | mathematics. Read: [`time_without_bound_at_simple_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L379), its second half: A's continued time comes down from no bound past Z |

The function and the numbers a, c, b are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

*Part 1: a value is taken on each side.*

1. [`value_taken_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L169): if x₁ < c, t is continuous on [x₁, c), t(x₁) < y, and t → +∞ as x → c from below, then y is taken on [x₁, c). Near c, t > y, so there is an x₂ in (x₁, c) with t(x₂) > y; the intermediate value theorem on [x₁, x₂] gives a place where t = y.
2. [`value_taken_after`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L183): the same on (c, x₁], with t → +∞ as x → c from above.

*Part 2: the three conjuncts.*

3. On [a, c), t ≥ t(a), since t increases there (G3); on (c, b], t ≥ t(b), since t decreases toward b (G6).
4. Every y ≥ t(a) is taken at a unique place of [a, c): at a if y = t(a), and by step 1 with x₁ = a if y > t(a); the place is unique because t is strictly increasing there. In the same way, every y ≥ t(b) is taken at a unique place of (c, b] (step 2, G6).
5. For y ≥ max(t(a), t(b)), step 4 holds on each side: the first conjunct.
6. For min ≤ y < max: if t(a) ≤ t(b), y is taken at a unique place of [a, c) (step 4) and nowhere on (c, b], where t ≥ t(b) > y (step 3); if t(b) ≤ t(a), the same with the sides exchanged. The second conjunct.
7. For y < min: t ≥ t(a) ≥ min > y on [a, c), and t ≥ t(b) ≥ min > y on (c, b] (step 3). The third conjunct.

*Part 3: the reading* (the derivation's T4.4, as corrected by CHECK-BEYOND C6).

8. With t = t_A along B's path, continued past Z with a real constant (D1), G2 to G7 are carried by [`platform_time_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121), `rate_sign`, `time_without_bound_at_simple_zero` and `nothing_moves_against_body`, on HC, HP, HZ, HV and HB. As the value y grows, the place before Z moves toward Z, and the place past Z moves toward Z backward along B's path; they become one only at Z (x = c), at no finite value of A's time.

**Result.** For every a < c < b and every t with G2 to G7: every y ≥ max(t(a), t(b)) is taken at a unique place on each side of c; every y with min(t(a), t(b)) ≤ y < max(t(a), t(b)) at a unique place of [a, c) ∪ (c, b]; and no y < min(t(a), t(b)) at any place of it. ∎

**What it means.** Continued past Z with a real constant, A's description has B at a place on each side of Z at every large value of A's time: the inner place is B running backward in A's continued time. That is the "we have two solutions" of the sentence quoted above, on HC, HP, HZ, HV, HB and D1. The two become one only at Z, at no finite value of A's time.

**Where it differs from its stub.** The stub's text reads "every y with min < y ≤ max at exactly one place". At y = max the value is taken on each side (on its own side, at the end whose value is the maximum), and y = min is taken once; the statement here is exact at both ends (as its docstring says; LEAN-W2's hand-back, section 4).

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* Before Z, with no hypothesis past Z, A's time along B's path rises to no bound ([`time_without_bound_before`](#time_without_bound_before)), and every value from t_A(start) up is taken at a unique place of the path before Z (step 4), where A's time is A's clock time (the setting above).
- *The extension.* E3's one description laid over both sides is here HC and HP. The places on each side are in A's description continued past Z, on HC and HP, with HZ, HV, HB and D1: at every large value of A's time B is also at a place past Z, running backward in A's continued time. The burden is on HC and HP.

**What it does not show.** As the docstring says it: with the analytic continuation A's time past Z is complex and this statement does not apply: the places share every large value of its real part, and their values of A's time differ by ±iπ times the residue (CHECK-BEYOND C6). Which inner place goes with which outer place at a value of A's time, and the value from which there is a place on each side, depend on the additive constant (D1), which no reading fixes (the derivation's T4.5).

**How to calculate with it.**

```
INPUT  t_A along B's path: rising to no bound before Z, falling from no bound past Z (D1: a real constant)

t_hi := max(t_A(start), t_A(end));   t_lo := min(t_A(start), t_A(end))
y >= t_hi           : a unique place of B before Z, and a unique place of B past Z
t_lo <= y < t_hi    : a unique place of B on the followed part
y < t_lo            : no place on the followed part
```

---

## `time_without_bound_before`

Lean proof: [line 274](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L274)

**What it proves.** For every e > 0, every K > 0, every τ₀ < τ* and every φ continuous on [τ₀, τ*) with &nbsp; 0 < φ(τ) ≤ K(τ* − τ) &nbsp; there: &nbsp; ∫_{τ₀}^{τ} e/φ(s) ds &nbsp; has no upper bound as τ → τ* from below. Read with φ = f² along B's path as a function of B's own time and e = e_B: A's time for B's arrival at a place of Z has no bound, from the side of the platforms, at every zero at which f² is at most linear: every simple zero, and every zero of order more than one approached from the side where φ > 0. This half alone carries the arrival at Z from the side of the platforms, for every value of d(f²)/dτ at τ*, zero included (B5, the derivation's T1.3 (ii)).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** τ, B's own time; τ*, the moment of B's own time at which φ reaches zero; φ, any function, read as f² along B's path; e, read as e_B; K, a bound on the rate at which φ falls to zero.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | e > 0 | `he` | mathematics. Read: e_B = γ_B·f > 0 on the side of the platforms (the derivation's T1.3); that it is the same along the path rests, in an arrangement that has a Z, on HP (A5:10) |
| G2 | K > 0 | `hK` | mathematics |
| G3 | τ₀ < τ* | `h0` | mathematics |
| G4 | φ is continuous on [τ₀, τ*) | `hφc` | mathematics |
| G5 | 0 < φ(τ) ≤ K(τ* − τ) for every τ in [τ₀, τ*) | `hφ` | mathematics. Read: f² > 0 before the arrival (observers can be on platforms there), and at most linear at its zero |

e, K, τ₀, τ* and φ are any. No hypothesis past Z enters. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L.

**Derivation.**

1. For s in [τ₀, τ] with τ < τ*: 0 < φ(s) ≤ K(τ* − s) (G5), so &nbsp; e/φ(s) ≥ e/(K(τ* − s)) > 0 &nbsp; (G1, G2).
2. φ is continuous and positive on [τ₀, τ] (G4, G5), so e/φ is integrable there, and so is the comparison function.
3. &nbsp; ∫_{τ₀}^{τ} e/(K(τ* − s)) ds = (e/K)·ln((τ* − τ₀)/(τ* − τ)).
4. By steps 1 to 3 and the monotonicity of the integral: &nbsp; ∫_{τ₀}^{τ} e/φ(s) ds ≥ (e/K)·ln((τ* − τ₀)/(τ* − τ)).
5. As τ → τ* from below, (τ* − τ₀)/(τ* − τ) has no upper bound, nor has its logarithm, and e/K > 0. So the integral has no upper bound.
6. *The reading.* On the side of the platforms, an interval dτ_B of B's own time is γ_B·dτ_B on the clock of the platform at B's place (L2) and γ_B·dτ_B/f of A's time (A3.2, durations), so dt_A/dτ_B = e_B/f² (the derivation's T1.3; [`platform_time_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121)). The integral is A's time from τ₀ to τ.

**Result.** For every e > 0, K > 0, τ₀ < τ* and every φ with G4 and G5: ∫_{τ₀}^{τ} e/φ(s) ds → +∞ as τ → τ* from below. ∎

**What it means.** A's time for B's arrival at Z has no bound, whatever the slope of f² there, zero included. At every place where f stays above a positive number, A's time is finite (the derivation's T1.3 (i)). What has no bound is an interval of A's time; B's own time τ* is finite.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: that the surface where a clock rate reaches zero is a causal boundary for every observer (E2).
- *The bridge.* With no hypothesis past Z, A's time for a body's arrival at the surface where A's clock rate share reaches zero has no bound: the arrival is at no finite value of A's time, at the surface where general relativity places E2's boundary.
- *The extension.* Here what has no bound is A's time, the integral of e/f² along the path; B's own time τ* is finite (C's account, on HC and HP). It holds at every zero at which f² is at most linear, whatever the slope of f² there, zero included. Z is not called a causal boundary: it is the same set for every observer whose clock rate is finite and not zero (Document 6, 3.6 (a)).

**What it does not show.** That B reaches Z at a finite own time: τ* enters as a hypothesis; that B reaches Z at a finite own time is C's account, on HC and HP (the derivation's T1.3 (ii), T2.3). Nothing past Z.

**How to calculate with it.**

```
INPUT  e_B > 0;  f^2(tau) along B's path, positive before tau*, with f^2(tau) <= K (tau* - tau)

t_A(tau) - t_A(tau_0) = integral from tau_0 to tau of e_B / f^2(s) ds
                     >= (e_B / K) ln((tau* - tau_0) / (tau* - tau))      # no bound as tau -> tau*
```

---

## `time_without_bound_at_simple_zero`

The author (4 December 2026): "This happens when T=infinite at frame A."

Lean proof: [line 379](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L379)

**What it proves.** For every e > 0 (the energy factor), K > 0 and τ₀ < τ* < τ₁, and every φ (the share f² along the path, as a function of the body's own time) continuous on [τ₀, τ*) with 0 < φ ≤ K(τ* − τ) there and continuous on (τ*, τ₁] with 0 < −φ ≤ K(τ − τ*) there: &nbsp; ∫_{τ₀}^{τ} e/φ &nbsp; has no upper bound as τ → τ* from below, and &nbsp; ∫_{τ}^{τ₁} e/φ &nbsp; has no lower bound as τ → τ* from above. Read with dt_A/dτ = e/f²: at a zero of f² at which f² changes sign and is at most linear (every simple zero), A's time has no bound as B arrives at Z, and A's continued time comes down from no bound past it (B5, the derivation's T1.3 (ii) and T4.3).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** As in the section above; τ₁ > τ*, a moment of B's own time past Z.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | e > 0 | `he` | mathematics. Read: e = e_B, the same along the path through Z on HC, HP and HB |
| G2 | K > 0 | `hK` | mathematics |
| G3 | τ₀ < τ* < τ₁ | `h0`, `h1` | mathematics |
| G4 | φ is continuous on [τ₀, τ*) | `hc0` | mathematics |
| G5 | 0 < φ(τ) ≤ K(τ* − τ) for every τ in [τ₀, τ*) | `hb0` | mathematics. Read: f² > 0 before Z, at most linear at its zero |
| G6 | φ is continuous on (τ*, τ₁] | `hc1` | mathematics. Read past Z: on HC and HP |
| G7 | 0 < −φ(τ) ≤ K(τ − τ*) for every τ in (τ*, τ₁] | `hb1` | mathematics. Read: f² < 0 past Z, at most linear at its zero (HC, HP) |

e, K, the moments and φ are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. The first limit is [`time_without_bound_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L274), with G1 to G5.
2. The second is [`time_without_bound_after`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L332), the first half reflected. Let ψ(u) = −φ(−u) on [−τ₁, −τ*). By G6 and G7, ψ is continuous there with 0 < ψ(u) ≤ K(−τ* − u). The substitution s = −u gives &nbsp; ∫_{τ}^{τ₁} e/φ(s) ds = −∫_{−τ₁}^{−τ} e/ψ(u) du. As τ → τ* from above, −τ → −τ* from below, and by `time_without_bound_before` for ψ the integral on the right has no upper bound. So the left side has no lower bound.
3. Steps 1 and 2 together are the statement.
4. *The reading* (the derivation's T4.3). Along B's path, dt_A/dτ_B = e_B/f² ([`platform_time_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121)). If B crosses Z at τ* with k := d(f²)/dτ_B < 0 there, then f² = k(τ_B − τ*)(1 + ρ) with ρ → 0 at τ*, and on a neighbourhood where |ρ| ≤ 1/2 both linear bounds hold with K = 2|k|. So t_A(τ) − t_A(τ₀) has no upper bound as τ → τ* from below, and t_A(τ₁) − t_A(τ) has no lower bound as τ → τ* from above: A's continued time has no upper bound there either.

**Result.** For every e > 0, K > 0, τ₀ < τ* < τ₁ and every φ with G4 to G7: &nbsp; ∫_{τ₀}^{τ} e/φ → +∞ as τ → τ* from below, &nbsp; and &nbsp; ∫_{τ}^{τ₁} e/φ → −∞ as τ → τ* from above. ∎

**What it means.** The passage of Z is at no finite value of A's time: A's time has no bound as B arrives, and A's continued time comes down from no bound past it. This is the sentence quoted above, "T=infinite at frame A", in the form the mathematics carries: what has no bound is A's time, the integral of e/f² along the path; B's own time is finite there, and C's description has a value there ([`family_description_det`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L397)).

**Where it meets established physics: the bridge, then the extension.** The premise it touches: that the surface where a clock rate reaches zero is a causal boundary for every observer (E2).
- *The bridge.* Its first half is [`time_without_bound_before`](#time_without_bound_before): with no hypothesis past Z, A's time for B's arrival at Z has no bound, at the surface where general relativity places E2's boundary.
- *The extension.* Its second half continues A's time past Z: on HC, HP, HZ and HB, A's continued time comes down from no bound past it. Z is not a causal boundary here: a zero of A's clock rate share, at which B's own time has a value, and so has C's description ([`family_description_det`](#family_description_det)). The burden is on HC and HP.

**What it does not show.** As the docstring says it: the reading of e/φ as A's time along the path rests on HC, HP, HZ and HB past Z (HZ for A's time to be a function there; on the side of the platforms of an arrangement that has a Z, e the same along the path rests on HP, A5:10). What has no bound here is A's time; B's own time is finite there and C's description has a value there; Z is not a causal boundary. The statement does not compute φ for an arrangement: its bounds are hypotheses.

**How to calculate with it.**

```
INPUT  e_B > 0; f^2 along B's path with a simple zero at tau*: k = d(f^2)/dtau_B < 0 there

near tau*:   0 < f^2 <= K (tau* - tau) before,   0 < -f^2 <= K (tau - tau*) after      (K = 2|k| near tau*)
t_A(tau)   - t_A(tau_0)  ->  +infinity   as tau -> tau* from below
t_A(tau_1) - t_A(tau)    ->  -infinity   as tau -> tau* from above   (A's continued time comes down from no bound)
B's own time tau* is finite; C's description has a value at Z
```

---

## `family_description_det`

The author (25 November 2026): "There's a diference between 0 and a singularity."

Lean proof: [line 397](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L397)

**What it proves.** For every finite index of distance coordinates, every symmetric σ, every V and every C: &nbsp; det [[−C² + σ(V, V), −(σV)ᵀ], [−σV, σ]] = −C²·det σ. The matrix is C's description −C²dT² + σ(dx − V dT, dx − V dT) in the coordinates (T, x). So the description is not degenerate wherever σ is not, the places where the clock rate in A's units is zero included (B7, the derivation's T2.2).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** ι, any finite index of the distance coordinates; σ, a symmetric matrix on ι (the rulers at a place); V, a vector on ι (the family's velocity at the place); σ(V, V) = V·σV.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | σ is symmetric | `hσ` | mathematics (rulers are symmetric) |

The index, σ, V and C are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. Expanding −C²dT² + σ(dx − V dT, dx − V dT): the time–time entry is −C² + σ(V, V), the time–place entries are −(σV), and the place–place block is σ.
2. That matrix M is the product U·N with U = [[1, −Vᵀ], [0, 1]] and N = [[−C², 0], [−σV, σ]]: the time–place block of U·N is −Vᵀσ, which is −(σV)ᵀ because σ is symmetric (G1).
3. det U = 1 (a block triangular matrix with unit diagonal blocks); det N = −C²·det σ (block triangular).
4. det M = det U · det N = −C²·det σ.

**Result.** For every finite index, every symmetric σ, every V and every C: &nbsp; det [[−C² + σ(V, V), −(σV)ᵀ], [−σV, σ]] = −C²·det σ. ∎

**What it means.** Where σ is positive definite (HC) and C ≠ 0, det ĝ_C = −C²·det σ < 0 at every place, for every V: the description of the family in free motion has a value at Z, where every description of observers on platforms stops. There f² = e_C²F = 0 is a zero of one entry, not a place where the description has no value: a zero, not a singularity, in the words quoted above.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* The statement holds for every σ and every V, so for general relativity's own description of the inside in Example II of [the worked examples](../Instances/BeyondExamples.md) (IMPORT, comparison side): its determinant is −C²·det σ at every place, Z included.
- *The extension.* At Z every description of observers on platforms stops; the description that has a value at Z is that of observers in free motion; that it continues past Z is HC, E3's form here, and the burden is on HC.

**What it does not show.** As the docstring says it: that the description continues past Z is HC. Where σ itself is degenerate, the statement gives det = 0 and nothing more.

**How to calculate with it.**

```
INPUT  C; sigma (symmetric, n by n for n distance coordinates); V

g_C     = [[ -C^2 + V.sigma.V ,  -(sigma V)^T ],
           [ -sigma V         ,   sigma       ]]
det g_C = -C^2 det sigma        # for every V: F = 1 - V.sigma.V / C^2 may be zero, positive or negative
```

---

## `residue_same_every_path`

Lean proof: [line 442](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L442)

**What it proves.** For every C ≠ 0, e_C ≠ 0, λ ≠ 0 and every b ≠ 0 (the value σ(V, ẋ) of the path): &nbsp; (e_C·b/C²)/(e_C²·λ·b) = 1/(C²e_Cλ), &nbsp; which does not depend on b. Read at a place of Z where dF = λ·σ(V, ·), along a path crossing Z there: the path's energy factor is e = e_C·b/C² and d(f²)/dτ = e_C²·λ·b, so the residue of A's time at Z, e/(d(f²)/dτ), is 1/(C²e_Cλ), the same for every path through that place (B9, CHECK-BEYOND 4.4).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** λ, the number with dF = λ·σ(V, ·) at a place of Z; b = σ(V, ẋ) = β(ẋ), for a path with velocity ẋ through that place.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C ≠ 0 | `hC` | mathematics |
| G2 | e_C ≠ 0 | `he` | mathematics (the family's one number, ξ_A = e_C∂_T) |
| G3 | λ ≠ 0 | `hl` | mathematics. Read: dF ≠ 0 at the place (a simple zero) |
| G4 | b ≠ 0 | `hb` | mathematics. Read: the path crosses Z there |

C, e_C, λ and b are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L.

**Derivation.**

1. (e_C·b/C²)/(e_C²·λ·b) = 1/(C²e_Cλ): b ≠ 0 and e_C ≠ 0 cancel, and C ≠ 0, λ ≠ 0 keep the denominators away from zero (arithmetic).
2. *The reading* (CHECK-BEYOND 4.4; carried in Lean by [`residue_same_along_zero_set`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L916)). At a place of Z, F = 0, so e = e_C(F·Ṫ + b/C²) = e_C·b/C² ([`platform_time_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121), its ẽ at F = 0), and d(f²)/dτ = e_C²·dF(ẋ) = e_C²·λ·b.
3. Near the crossing, dt_A/dτ = e/f² with f² = k(τ − τ*)(1 + ρ), k = d(f²)/dτ, ρ → 0: the logarithmic part of t_A is (e/k)·ln|τ − τ*|, and its coefficient e/k is the residue.

**Result.** For every C ≠ 0, e_C ≠ 0, λ ≠ 0 and b ≠ 0: &nbsp; (e_C·b/C²)/(e_C²·λ·b) = 1/(C²e_Cλ). ∎

**What it means.** The logarithmic part of A's time at Z has the same coefficient for every path through a place of Z, so the continuation of A's time with ln|·| (the derivation's T4.5) is the same whichever path carries it there.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* The statement is arithmetic, for every C, e_C, λ and b: read with general relativity's own description of the inside in Example II of the worked examples (IMPORT, comparison side), it gives one residue for every path through Z there ([`inside_residue`](../Instances/BeyondExamples.md#inside_residue)).
- *The extension.* The residue is a property of A's time continued past Z in C's description: one number for every path through a place of Z, so the continuation of A's time with ln|·| is the same whichever path carries it there. Its reading rests on HC and HZ, E3's form here, and the burden is on that pair.

**What it does not show.** As the docstring says it: its reading rests on HC and HZ. That dF = λ·σ(V, ·) at a place of Z (from ξ_A♭ ∧ dξ_A♭ = 0), and that along a path crossing Z there e = e_C·b/C² and d(f²)/dτ = e_C²·λ·b, are steps of CHECK-BEYOND 4.4, not in this statement; that λ is the same along each connected piece of Z where dF ≠ 0 is `residue_same_along_zero_set`, which carries those steps too.

**How to calculate with it.**

```
INPUT  C, e_C; at a place of Z: lambda, with dF = lambda sigma(V, .)
       a path through that place with velocity xdot:  b = sigma(V, xdot), not zero

e            = e_C b / C^2
d(f^2)/dtau  = e_C^2 lambda b
residue      = e / (d(f^2)/dtau) = 1 / (C^2 e_C lambda)       # the same for every path (every b)
```

---

## `signed_crossings`

Lean proof: [line 582](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L582)

**What it proves.** For every finite set P of paths, with quantities Q_p (each the same along its path), start levels a_p and end levels b_p (values of A's continued time), a parent map with a root r (the path with no parent, and every path with no parent is r), each path starting at the level where its parent ends, and at each event the quantity of the incoming path equal to the sum of the quantities of the outgoing paths; and for every level y and every N with N_p = 1[y > a_p] − 1[y > b_p]:

&nbsp; Σ_p Q_p·N_p = Q_r·1[y > a_r] − Σ_j Q_j·1[y > b_j], &nbsp; the sum over the ends of the followed paths (the paths with no outgoing path).

With N_p the signed number of places of the path p on the level y, each place taken with the sign of dt/dτ there (given by the per-path steps below at every level that is no end's): the totals are kept across every event and change only at the levels where a followed path ends (B6, the derivation's T3.4 as corrected by CHECK-BEYOND C3).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** P, a finite set of paths. Q_p, a quantity the same along the path p (e_B·μC² is one, [`energy_factor_constant_straightest`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L724)). a_p and b_p, the values of A's continued time at the start and at the end of p (the Lean's `s` and `e`). par, the parent map: par(p) is the path whose end is p's start. 1[·], 1 where the condition holds and 0 where it does not. A level: a value y of A's continued time.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | P is a finite set; Q, a, b and N are any real numbers on P | `P`, `Q`, `s`, `e`, `N` | mathematics. Read: Q a quantity the same along each path; a_p, b_p values of A's continued time (D1, with a real constant) |
| G2 | par(r) is none, and every path whose parent is none is r | `hr`, `hroot` | mathematics: a tree of paths joined at events |
| G3 | a_p = b_q whenever q is p's parent | `hstart` | the event: each path starts at the level where its parent ends |
| G4 | for every path q with outgoing paths, the sum of Q_p over the paths p with parent q is Q_q | `hkir` | A3.1 and A3.4 at the event in C's account, with L2: the four-momentum of the incoming entry is the sum of the outgoing entries' |
| G5 | N_p = 1[y > a_p] − 1[y > b_p] for every p | `hN` | mathematics: for each path, given by `signed_count_rising`, `signed_count_falling` or `signed_count_crossing` at every level that is no end's |

The set of paths, the tree, the quantities and the level are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

*Part 1: the signed number of places of a path on a level.*

1. [`ncard_one_of_unique`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L449) and [`ncard_zero_of_none`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L460): a level met at a unique place of a set gives that set of places one element; a level met nowhere gives none.
2. [`signed_count_rising`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L472) (dt/dτ > 0 on the whole path): for t continuous and strictly increasing on [a, b] and a level y that is no end's, the places on the level, each with the sign +1, number 1[y > t(a)] − 1[y > t(b)]. Below the start and above the end there is no place; between them there is a unique place (the intermediate value theorem, and strict increase).
3. [`signed_count_falling`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L501) (dt/dτ < 0 on the whole path: an entry past Z with e > 0 runs backward in A's continued time): for t strictly decreasing, the places each with the sign −1 number 1[y > t(a)] − 1[y > t(b)].
4. [`signed_count_crossing`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L527) (the path of B through Z, rising to no bound on [a, c) and falling from no bound on (c, b], as [`time_without_bound_at_simple_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L379) gives it): the places on the rising side (sign +1) less those on the falling side (sign −1) number 1[y > t(a)] − 1[y > t(b)], by [`value_taken_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L169) and [`value_taken_after`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L183).

In each case N_p = 1[y > a_p] − 1[y > b_p]: that is G5.

*Part 2: the telescoping at the events.*

5. Σ_p Q_p·N_p = Σ_p Q_p·1[y > a_p] − Σ_p Q_p·1[y > b_p] &nbsp; (G5).
6. Every path p other than r has a parent q, with a_p = b_q (G2, G3). So &nbsp; Σ_p Q_p·1[y > a_p] = Q_r·1[y > a_r] + Σ_q 1[y > b_q]·(the sum of Q_p over the paths p with parent q).
7. For every q with outgoing paths that inner sum is Q_q (G4). So the second term is Σ_q Q_q·1[y > b_q] over the paths q with outgoing paths.
8. Subtracting step 5's second sum, the paths with outgoing paths cancel, and what remains is &nbsp; Q_r·1[y > a_r] − Σ_j Q_j·1[y > b_j] &nbsp; over the paths j with no outgoing path.

*Part 3: the reading* (the derivation's T3.4 as corrected by CHECK-BEYOND C3).

9. Take each place on the level with its path's quantity times the sign of dt/dτ there. By Part 1 the total over the level is Σ_p Q_p·N_p, and by Part 2 it is the same just above and just below every event's level, and changes only at the level where a followed path ends, by minus that path's quantity.
10. Taken with one sign for every place (CHECK-BEYOND 4.3; mathematics, not a conjunct here), the total changes across an event's level by twice the total quantity of the outgoing paths whose sign of dt/dτ is opposite to the incoming path's (past Z, for an incoming entry with e > 0, those that run forward in A's continued time), and is kept across an event where none is (every event on the side of the platforms).

**Result.** For every finite tree of paths with G1 to G4 and every level y with G5: &nbsp; Σ_p Q_p·N_p = Q_r·1[y > a_r] − Σ_j Q_j·1[y > b_j] &nbsp; over the ends of the followed paths. ∎

**What it means.** In A's continued description past Z, the totals of a quantity kept along each path are kept across every event where an entry passes to others when each place is taken with the sign of dt/dτ there: the reversed sign for an entry past Z with e > 0. Taken with one sign for every place, they are not. With either sign, an entry whose path ends past Z leaves the totals at the level where it ends, a finite value of A's continued time.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: that the conservation laws hold in one description laid over both sides of Z (E3).
- *The bridge.* Across every event on the side of the platforms, where no outgoing path runs against the incoming path's sign of dt/dτ, the totals taken with one sign for every place are kept (step 10, CHECK-BEYOND 4.3): the conservation laws at the event (A3.1, A3.4, with L2) carried to the levels of A's time. Through Z, in C's description, a free body's energy factor is the same ([`energy_factor_constant_straightest`](#energy_factor_constant_straightest), on HC, HP and HB).
- *The extension.* In A's continued description past Z these totals are kept only with the signs of dt/dτ, and its levels there are moments of no observer. The reading rests on HC, HP, HZ, HB and D1; the burden is on HC and HP.

**What it does not show.** As the docstring says it: the total with one sign for every place is not a conjunct (CHECK-BEYOND 4.3, mathematics); the reading of Q and of the events rests on HC, HP, HZ, HB and D1 with a real constant. The signed numbers N enter as the hypothesis `hN`, given for each path by the per-path steps; the theorem does not compute them from a path (LEAN-W2's hand-back, section 4). Past Z the levels of A's continued time are not moments of any observer (CHECK-BEYOND 4.3). What A3.1 says of A's continued description at a level where an entry's path ends past Z is not yet understood (CHECK-BEYOND, section 11, item 5).

**How to calculate with it.**

```
INPUT  a tree of paths p joined at events; for each p: Q_p (the same along p),
       its start level a_p and end level b_p (values of A's continued time, D1 with a real constant);
       at each event: Q of the incoming path = the sum of Q of the outgoing paths     (A3.1, A3.4, L2)

N_p(y)   := 1[y > a_p] - 1[y > b_p]          # p's places on the level y, each with the sign of dt/dtau
total(y) := sum over p of Q_p N_p(y)
          = Q_root 1[y > a_root] - (sum over the followed ends j of Q_j 1[y > b_j])
with one sign for every place, across an event's level the total changes by
          2 x (the total Q of the outgoing paths whose sign of dt/dtau is opposite to the incoming path's)
```

---

## `energy_factor_constant_straightest`

The author (4 December 2026): "We can also show how momentum is conserved while object B moves thru the causal boundary of frame of reference A."

Lean proof: [line 724](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L724)

**What it proves.** For every metric g of the class `IsC3MetricOn U g` on the four coordinates whose components do not depend on the time coordinate on U, and every curve γ on [s₀, s₁] in U, with velocity u and acceleration a, that meets the straightest-path equation at every point: &nbsp; g(∂_T, u) = Σ_ν g_0ν(γ)u^ν &nbsp; is the same at every point of [s₀, s₁] (Noether's statement for the time translation). Read with g = ĝ_C (HC) and γ the path of a free body or light (HP): with HB, −ĝ_C(ξ_A, U)/C², with ξ_A = e_C∂_T, is the body's energy factor in A's continued units, the same before, at and after the passage of Z (B8, the derivation's T3.2 (i)). The place B passes is Z, where A's clock rate share is zero; this page does not call Z a causal boundary.

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** The four coordinates (`X4`), the index 0 the time coordinate T; g, a matrix at each point; `pd`, Mathlib's derivative along a coordinate; `christoffel`, the Christoffel symbols Γ^k_αβ of g; γ, u, a, the curve, its velocity and its acceleration.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | g is of the class on U: U open; each component three times continuously differentiable on U; g symmetric; det g ≠ 0 on U | `H`, of the class [`IsC3MetricOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L288) | mathematics (the class). Read: C's description, with σ and V of three continuous derivatives; HC asks two (see `energy_factor_constant_of_differentiable`) |
| G2 | ∂_0 g_αβ = 0 at every point of U | `hstat` | read: C's description does not depend on T (HC; HX where the content moves) |
| G3 | γ(s) lies in U for every s in [s₀, s₁] | `hγU` | mathematics |
| G4 | γ has velocity u(s), and u has derivative a(s), at every s in [s₀, s₁] | `hγ`, `hu` | mathematics |
| G5 | a^k(s) = −Σ_αβ Γ^k_αβ(γ(s))·u^α(s)·u^β(s) at every s in [s₀, s₁] | `hgeo` | HP for free bodies and light (HYPOTHESIS, NU-8: DERIVED where observers can be on platforms in the class of Document 6, 3.5 (ii); not derived past Z) |

The metric of the class, the curve and the interval are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

*Part 1: the rate ([`energy_factor_rate_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L675)).*

1. [`fderiv_eq_sum_pd`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L635): on the four coordinates, dF(w) = Σ_λ w^λ·∂_λF for every function F.
2. [`lowered_chr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L648): for the class, &nbsp; Σ_ν g_0ν·Γ^ν_αβ = ½(∂_α g_0β + ∂_β g_0α − ∂_0 g_αβ) &nbsp; (g·g⁻¹ = 1, since det g ≠ 0).
3. Along γ, by the derivative of a product and of the composite function with step 1: &nbsp; d/ds Σ_ν g_0ν(γ)u^ν = Σ_ν (Σ_l u^l·∂_l g_0ν)·u^ν + Σ_ν g_0ν·a^ν.
4. With G5 and step 2: &nbsp; Σ_ν g_0ν·a^ν = −Σ_αβ ½(∂_α g_0β + ∂_β g_0α − ∂_0 g_αβ)·u^α u^β. The two terms with ∂_α g_0β and ∂_β g_0α are equal (exchange α and β), and together cancel the first sum of step 3. What remains is &nbsp; ½Σ_αβ ∂_0 g_αβ·u^α u^β, &nbsp; which is zero by G2. So Σ_ν g_0ν(γ)u^ν has derivative zero at every s.

*Part 2: the same at every point.*

5. A function continuous on [s₀, s₁] with derivative zero at every point is the same at every point (Mathlib's `constant_of_has_deriv_right_zero`).

*Part 3: the reading.*

6. With ξ_A = e_C∂_T and HB, e = −ĝ_C(ξ_A, U)/C² = −e_C·g(∂_T, U)/C² is the body's energy factor in A's continued units (past Z a definition: no reading is converted there, CHECK-BEYOND C13). On the side of the platforms it is Document 6, 3.3 (iv), derived from A3.1 and A3.2 where every part is still ([`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L180) for still arrangements); past Z it rests on HC and HP.

**Result.** For every metric of the class with G2 and every curve with G3 to G5: &nbsp; Σ_ν g_0ν(γ(s))·u^ν(s) = Σ_ν g_0ν(γ(s₀))·u^ν(s₀) &nbsp; for every s in [s₀, s₁]. ∎

**What it means.** In C's account, a free body's or light's energy factor in A's continued units is one real number before, at and after the passage of Z: B's energy in A's units, e_B·μC², does not change through it. That the total momentum is the same at every moment of C's account through the passage is A3.4 read at C's moments (HM), which this statement agrees with and does not derive (the derivation's T3.2 (iii); CHECK-BEYOND C4).

**Which statement is wider.** The statement holds for every metric of the class whose components do not depend on the time coordinate: C's description is an instance (LEAN-W2's hand-back, section 4: wider than the stub).

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* The statement is Noether's statement for the time translation, the established result, for every metric of the class whose components do not depend on the time coordinate: g(∂_T, u) is the same at every point of every straightest path. On the side of the platforms the energy factor it carries is e = γf, derived from A3.1 and A3.2 where every part is still ([`free_amount_constant_from_conservation`](../General/Motion.md#free_amount_constant_from_conservation)).
- *The extension.* Read with C's description (HC) and the paths of free bodies and light (HP), it carries the energy factor in A's continued units through Z: the same before, at and after the passage. Past Z this statement is read in C's description, on HC and HP, E3's form here, which are not derived there. The burden is on HC and HP.

**What it does not show.** As the docstring says it: past Z it is read in C's description, on HC and HP, which are not derived there. The class asks three derivatives and HC two; for HC with two the statement is [`energy_factor_constant_of_differentiable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L819). Past Z the energy factor is a definition, not a converted reading (CHECK-BEYOND C13). The momentum through the passage is A3.4 at C's moments (HM), not derived here.

**How to calculate with it.**

```
INPUT  a description g on the four coordinates (T, x) whose components do not depend on T
       a free path (a straightest path of g) with velocity u

E_T := g(d/dT, u) = sum over nu of g_{0 nu} u^nu       # the same at every point of the path
e   := -e_C E_T / C^2                                  # with xi_A = e_C d/dT: the energy factor in A's units
energy in A's units: e mu C^2, the same before, at and after Z         (on HC, HP, HB)
```

---

## `energy_factor_constant_of_differentiable`

Lean proof: [line 819](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L819)

**What it proves.** For every g on the four coordinates (no symmetry, no signature) and every curve γ on [s₀, s₁] at whose points the components g_0ν are differentiable, g is invertible and ∂_0 g_αβ = 0, and which meets the straightest-path equation at every point: &nbsp; Σ_ν g_0ν(γ)u^ν &nbsp; is the same at every point of [s₀, s₁]. C's description with σ and V once differentiable and independent of T meets the first and the third hypothesis (HC); the second is [`family_description_det`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L397) with σ positive definite. So HC with two derivatives, as the derivation states it, is carried (REV-14, R14-44).

**Which theorem it extends, and how.** [`energy_factor_constant_straightest`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L724) is its instance in the class [`IsC3MetricOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L288): the class gives the differentiability and the invertibility. This statement asks the derivative only of g_0ν, at the points of the path. Nothing of `energy_factor_constant_straightest` is weakened.

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** As in the section above.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | g_0ν is differentiable at γ(s), for every ν and every s in [s₀, s₁] | `hdiff` | read: C's description with σ and V once differentiable (HC) |
| G2 | det g(γ(s)) ≠ 0 for every s in [s₀, s₁] | `hdet` | read: `family_description_det`: det ĝ_C = −C²·det σ ≠ 0 with σ positive definite (HC) |
| G3 | ∂_0 g_αβ(γ(s)) = 0 for every s in [s₀, s₁] | `hstat` | read: C's description does not depend on T (HC) |
| G4 | γ has velocity u(s), and u has derivative a(s), at every s in [s₀, s₁] | `hγ`, `hu` | mathematics |
| G5 | a^k(s) = −Σ_αβ Γ^k_αβ(γ(s))·u^α(s)·u^β(s) at every s in [s₀, s₁] | `hgeo` | HP (HYPOTHESIS, NU-8; not derived past Z) |

g, the curve and the interval are any. The derivatives in G3 and in the Christoffel symbols of G5 are `pd`, Mathlib's derivative, which is 0 where a component of g is not differentiable; where every component is differentiable at the points of the path (C's description with σ and V once differentiable, HC), G3 and G5 are ∂_0 g_αβ = 0 and the straightest-path equation as written. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L.

**Derivation.**

1. [`lowered_chr_zero_of_det`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L742): at every point where g is invertible (G2), Σ_ν g_0ν·Γ^ν_αβ = ½(∂_α g_0β + ∂_β g_0α − ∂_0 g_αβ).
2. [`energy_factor_rate_zero_of_differentiable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L766): steps 1, 3 and 4 of the section above, with G1 for the derivative of g_0ν along γ ([`fderiv_eq_sum_pd`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L635)) and step 1 here in place of the class: Σ_ν g_0ν(γ)u^ν has derivative zero at every s.
3. Derivative zero at every point of [s₀, s₁]: the same at every point (as step 5 of the section above).

**Result.** For every g and every curve with G1 to G5: &nbsp; Σ_ν g_0ν(γ(s))·u^ν(s) = Σ_ν g_0ν(γ(s₀))·u^ν(s₀) &nbsp; for every s in [s₀, s₁]. ∎

**What it means.** The energy factor of a free body or light in A's continued units is the same along its straightest path with the hypotheses HC states, two continuous derivatives, not three. The statement is GENERAL (its docstring's gate, G3), and carries the page's F11.8 (Document 11, 3.5 (ii)).

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* As in the section above, Noether's statement for the time translation; [`energy_factor_constant_straightest`](#energy_factor_constant_straightest) is this statement's instance in the class.
- *The extension.* It asks the derivative of g_0ν only at the points of the path, and no symmetry or signature of g, so it holds for C's description with the two derivatives HC states. Past Z this statement is read in C's description, on HC and HP, E3's form here, which are not derived there.

**What it does not show.** As the docstring says it: the statement holds for every g and asks the derivative only of g_0ν; `pd` is 0 where a component of g is not differentiable, and there G3 and G5 are read with that 0. Past Z it is read in C's description, on HC and HP, not derived there. It is not `free_amount_constant_from_conservation`, which is for still arrangements.

**How to calculate with it.**

```
INPUT  g on the four coordinates (T, x); a curve with velocity u on [s0, s1]
       at its points: g_{0 nu} differentiable, det g not zero, d_0 g_{ab} = 0; the straightest-path equation

E_T := sum over nu of g_{0 nu}(gamma) u^nu       # the same at every point of [s0, s1]
```

---

## `family_hz_iff_pair`

Lean proof: [line 1006](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L1006)

**What it proves.** For every real normed space E of places (no finite dimension is used), every C ≠ 0 and e_C ≠ 0, every σ and V once continuously differentiable on an open set U and every nonempty set I of moments: HZ on I × U holds if and only if &nbsp; F dβ + β ∧ dF = 0 &nbsp; and &nbsp; β ∧ dβ = 0 &nbsp; on U, with F the family's share and β = σ(V, ·). Read: HZ, that no term joins A's time and a place, is exactly a pair of identities on the places, with no time in them (the derivation's section 11, item 4; CHECK-BEYOND 4.4).

**Which theorem it extends, and how.** Conjunct (i) of [`residue_same_along_zero_set`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L916) is its direction from HZ to the pair. This theorem states both directions, as the derivation has them, with one continuous derivative of σ and V instead of two, and in every real normed space of places (REV-17, R17-03). Nothing of `residue_same_along_zero_set` is weakened.

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** As in the section below: E, C, e_C, σ, V, U, I, F, β, and ξ_A♭ = −e_C(C²F dT + β).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | F = 1 − σ(V, V)/C² and β = σ(V, ·); the library's wedge products, exterior derivative and lifted form | definitions [`familyShare`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L859), [`familyForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L863); library [`wedge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L28), [`wedge12`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L34), [`extDerivOne`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L40), [`liftForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L328) | DEFINITION; mathematics (library) |
| G2 | C ≠ 0, e_C ≠ 0 | `hC`, `heC` | mathematics |
| G3 | U is open; I is nonempty | `hU`, `hI` | mathematics |
| G4 | σ and V are once continuously differentiable on U | `hσ`, `hV` | mathematics. Read: less than HC, which asks two derivatives |

No hypothesis past Z enters: HZ is one side of the equivalence, not a hypothesis. The space of places, σ, V, U and I are any. No hypothesis names a body, a place, a shape or L; there is no difference between inside and outside L.

**Derivation.**

1. F and β are once continuously differentiable on U: they are built from σ and V (G4) by evaluation, a constant and division by C² ≠ 0. So both are differentiable on U.
2. The library's B10.5, [`wedge12_liftForm_eq_zero_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L336), with a = −e_C ≠ 0 and c = C² ≠ 0 (G2), G3 and step 1: θ ∧ dθ = 0 on I × U, for θ = a(cF dT + β) = ξ_A♭, exactly when F dβ + β ∧ dF = 0 and β ∧ dβ = 0 on U. The identity behind it (CHECK-BEYOND 4.4): &nbsp; ξ_A♭ ∧ dξ_A♭ = e_C²[C² dT ∧ (F dβ + β ∧ dF) + β ∧ dβ]; &nbsp; the part with dT and the part without it vanish exactly when the whole does.

**Result.** For every E, C ≠ 0, e_C ≠ 0, σ and V with G4, U open and I nonempty: &nbsp; (ξ_A♭ ∧ dξ_A♭ = 0 at every point of I × U) ⟺ (F dβ + β ∧ dF = 0 and β ∧ dβ = 0 at every place of U). ∎

**What it means.** Whether HZ holds can be read off σ and V alone, at the places. Where F = 0 the first identity leaves β ∧ dF = 0: on Z, dF is a multiple of β, the start of conjunct (ii) of `residue_same_along_zero_set`.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* On the side of the platforms HZ is the class of Document 6, 3.4 (ii): no term joins A's time and a place.
- *The extension.* Past Z, HZ is a hypothesis of that premise's form (UNTRACED); this statement says what it is equivalent to, in both directions, on the places alone, and does not derive it.

**What it does not show.** That HZ holds past Z: it is a HYPOTHESIS past Z (UNTRACED, as `residue_same_along_zero_set` labels it). The statement is mathematics on C's description, as its docstring says.

**How to calculate with it.**

```
INPUT  C, e_C; sigma(x), V(x) once continuously differentiable on an open set U of places

F := 1 - sigma(V, V) / C^2;    beta := sigma(V, .);    xi_A_flat := -e_C (C^2 F dT + beta)
xi_A_flat ^ d(xi_A_flat) = 0 on I x U    exactly when    F d(beta) + beta ^ dF = 0   and   beta ^ d(beta) = 0   on U
```

---

## `residue_same_along_zero_set`

Lean proof: [line 916](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L916)

**What it proves.** For every finite-dimensional real normed space E of places (any number of distance coordinates), every C ≠ 0 and e_C ≠ 0 (the family's one number, ξ_A = e_C∂_T), every σ (a bilinear form at each place) and every V (the family's velocity at each place), every open set U of places and every nonempty set I of moments (D = I × U), with σ and V twice continuously differentiable on U (HC), HZ on I × U, and S a preconnected set of places of U where F = 0 and dF ≠ 0 (a piece of Z of simple zeros):
- (o) e_C·ĝ_C(∂_T, ·) = −e_C(C²F dT + β): the lowered form of ξ_A is the form of HZ; and f² := −ĝ_C(ξ_A, ξ_A)/C² = e_C²F;
- (i) the pair &nbsp; F dβ + β ∧ dF = 0 &nbsp; and &nbsp; β ∧ dβ = 0 &nbsp; holds at every place of U: this conjunct states the direction from HZ to the pair; both directions, with one continuous derivative of σ and V, in every real normed space, are [`family_hz_iff_pair`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L1006);
- (ii) there is a number λ, not zero where S has a place, with dF = λβ at every place of S;
- (iii) at every place x of S, along every path γ through x with velocity v (and any rate Ṫ of T): its energy factor e := −ĝ_C(ξ_A, (Ṫ, v))/C² is e_C·β(v)/C² there; d(f²)/dτ = e_C²·λ·β(v) there; and where β(v) ≠ 0 (the path crosses Z there), the residue e/(d(f²)/dτ) = 1/(C²e_Cλ): one number for every path and every place of the piece.

So the residue of A's time at Z is the same along each piece of simple zeros, for an arbitrary distribution of energy on HC and HZ (B10, CHECK-BEYOND 4.4).

**What is under test.** None of Einstein's objects; the Lean names none.

**Symbols.** E, any finite-dimensional real normed space of places. σ(x), a bilinear form on the places at x; V(x), the family's velocity at x. U, an open set of places; I, a nonempty set of moments; D = I × U. F, β and ĝ_C as in the setting above (the definitions below). ξ_A♭ = −e_C(C²F dT + β), the lowered form of ξ_A (conjunct (o)). S, a preconnected set of simple zeros of F. λ, the number of conjunct (ii).

**Given.** The definitions:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C's description on (moments) × (places): ĝ_C(Y₁, Y₂) = −C²·Y₁_T·Y₂_T + σ(Y₁_x − Y₁_T·V, Y₂_x − Y₂_T·V) at the place of the point; it does not depend on the time coordinate | definition [`familyMetric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L853) | DEFINITION (C's description, HC) |
| G2 | The family's share F = 1 − σ(V, V)/C²; its zero set is Z | definition [`familyShare`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L859) | DEFINITION |
| G3 | The form β = σ(V, ·) at each place | definition [`familyForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L863) | DEFINITION |
| G4 | The wedge products (α ∧ β)(X, Y) = α(X)β(Y) − α(Y)β(X) and (θ ∧ ω)(X, Y, Z) = θ(X)ω(Y, Z) − θ(Y)ω(X, Z) + θ(Z)ω(X, Y); the exterior derivative (dβ)(X, Y) = (D_Xβ)(Y) − (D_Yβ)(X); the form a(cF dT + β) on (moments) × (places) | library definitions [`wedge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L28), [`wedge12`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L34), [`extDerivOne`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L40), [`liftForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L328) | mathematics (library) |

The hypotheses:

| | Statement | In the Lean | Label |
|---|---|---|---|
| G5 | E is finite-dimensional | `[FiniteDimensional ℝ E]` | mathematics (any number of distance coordinates) |
| G6 | C ≠ 0, e_C ≠ 0 | `hC`, `heC` | mathematics (e_C, the family's one number) |
| G7 | U is open; I is nonempty | `hU`, `hI` | mathematics |
| G8 | σ and V are twice continuously differentiable on U | `hσ`, `hV` | HC (HYPOTHESIS past Z, UNTRACED, NU-8). Two derivatives, not the three CHECK-BEYOND C17 and REV-14 write (`MATH_FOR_CODEX_1.md`, section 9, item 3); no symmetry and no positivity of σ is used |
| G9 | ξ_A♭ ∧ dξ_A♭ = 0 at every point of I × U, with ξ_A♭ = −e_C(C²F dT + β): no term joins A's time and a place on D | `hZ` | HZ (HYPOTHESIS past Z, UNTRACED; on the side of the platforms, the class of Document 6, 3.4 (ii)) |
| G10 | S is preconnected | `hS` | mathematics |
| G11 | Every place x of S lies in U, with F(x) = 0 and dF(x) ≠ 0 | `hSZ` | mathematics: a piece of Z of simple zeros. Places of Z where dF = 0: not yet understood (CHECK-BEYOND 4.4) |

The space of places, σ, V, U, I and S are any of the class. No hypothesis names a body, a shape or a place; Z is named only as the set where f² = 0, and there is no difference between inside and outside L. No statement of general relativity is a hypothesis; HC and HZ are the premise of that kind, named.

**Derivation.**

*Part 1: conjunct (o), C's description.*

1. With Y₁ = (1, 0), G1 gives &nbsp; ĝ_C((1, 0), Y) = −C²·Y_T + σ(−V, Y_x − Y_T·V) = −C²F·Y_T − β(Y_x) &nbsp; (G2, G3). Times e_C: &nbsp; e_C·ĝ_C(∂_T, Y) = −e_C(C²F dT + β)(Y), the library's lifted form with a = −e_C and c = C².
2. ĝ_C((1, 0), (1, 0)) = −C² + σ(V, V) = −C²F, so &nbsp; −e_C²·ĝ_C(∂_T, ∂_T)/C² = e_C²F.

*Part 2: conjunct (i), HZ gives the pair.*

3. F and β are twice continuously differentiable on U: they are built from σ and V (G8) by evaluation, a constant and division by C² ≠ 0. So both are differentiable on U.
4. The library's B10.5, [`wedge12_liftForm_eq_zero_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L336): for a ≠ 0, c ≠ 0 and θ = a(cF dT + β), with F and β differentiable on the open set U and I nonempty, θ ∧ dθ = 0 at every point of I × U exactly when F dβ + β ∧ dF = 0 and β ∧ dβ = 0 on U. Here a = −e_C ≠ 0 and c = C² ≠ 0 (G6), with G7 and step 3. The identity behind it (CHECK-BEYOND 4.4): &nbsp; ξ_A♭ ∧ dξ_A♭ = e_C²[C² dT ∧ (F dβ + β ∧ dF) + β ∧ dβ]. From G9, the pair.

*Part 3: conjunct (ii), one λ along the piece.*

5. β ≠ 0 at every place of U where F = 0: there σ(V, V) = C², so β(V) = σ(V, V) = C² ≠ 0.
6. The library's B10.4, [`fderiv_eq_const_smul_on_regular_zero_set`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L275): for F twice and β once continuously differentiable on an open set U, with F dβ + β ∧ dF = 0 on U and β ≠ 0 at every place of U where F = 0 and dF ≠ 0, on every preconnected set of such places dF = λβ with one number λ. Behind it: at a place of Z, F = 0 in the first identity of the pair leaves β ∧ dF = 0, so dF is a multiple of β there (B10.1, [`wedge_eq_zero_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L45)); the multiple has zero derivative along Z (B10.2, [`fderiv_apply_eq_zero_of_eventually_eq_zero_on_levelSet`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L105)); and a function whose derivative is zero along the regular part of a zero set is constant on every preconnected set of it (B10.3, [`eq_const_on_regular_zero_set`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Math/B10_LevelSet.lean#L179)). With steps 3 to 5, G10 and G11: one λ with dF = λβ on S.
7. Where S has a place x: if λ were zero, dF(x) = 0·β(x) = 0, against G11. So λ ≠ 0.

*Part 4: conjunct (iii), along every path.*

8. The energy factor: by step 1, −e_C·ĝ_C((1, 0), (Ṫ, v))/C² = e_C(F·Ṫ + β(v)/C²), which is e_C·β(v)/C² at x, where F(x) = 0 (the ẽ of [`platform_time_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L121) at F = 0).
9. f² along γ: τ ↦ e_C²F(γ(τ)) has, at the moment where γ passes x, the derivative e_C²·dF(x)(v) (derivative of the composite function; F is differentiable at x, a place of the open set U) = e_C²·λ·β(v), by step 6.
10. Where β(v) ≠ 0: [`residue_same_every_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L442) with b = β(v) gives the residue 1/(C²e_Cλ).

**Result.** For every E, C, e_C, σ, V, U, I and S with G5 to G11: conjunct (o), e_C·ĝ_C(∂_T, ·) = −e_C(C²F dT + β) and −e_C²·ĝ_C(∂_T, ∂_T)/C² = e_C²F; conjunct (i), F dβ + β ∧ dF = 0 and β ∧ dβ = 0 on U; conjunct (ii), a number λ, not zero where S has a place, with dF = λβ on S; conjunct (iii), along every path through every place of S, e = e_C·β(v)/C², d(f²)/dτ = e_C²·λ·β(v), and, where β(v) ≠ 0, e/(d(f²)/dτ) = 1/(C²e_Cλ). ∎

**What it means.** For an arbitrary distribution of energy, on HC and HZ, the residue of A's time at Z is one number along each connected piece of Z where dF ≠ 0, the same for every path crossing it. So the continuation of A's time past Z with ln|·| (the derivation's T4.5) is the same along each piece of simple zeros. CHECK-BEYOND 4.4 draws the consequence (not a conjunct here): on each side, t_A = T/e_C + ln|F|/(C²e_Cλ_Z) + a function that is smooth across Z, the same function on both sides.

**Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
- *The bridge.* Conjunct (o) holds for every description of C's form, general relativity's own description of the inside in Example II of the worked examples included (IMPORT, comparison side), where the residue is one number for every path ([`inside_residue`](../Instances/BeyondExamples.md#inside_residue)).
- *The extension.* For an arbitrary distribution of energy the residue of A's time at Z is one number along each connected piece of Z where dF ≠ 0. E3's form here is the description of a family of observers in free motion, continued past Z with HC and HZ. The burden is on that pair, which no reading past Z carries silently.

**Where the statement says more, and where less.**
- More: two derivatives, not the three CHECK-BEYOND 4.4, C17 and REV-14 write; any number of distance coordinates; no symmetry and no positivity of σ is used (LEAN-W5's hand-back, section 4: wider than its stub).
- Less: places of Z where dF = 0 are outside it (G11); they are not yet understood (CHECK-BEYOND 4.4).
- Conjunct (i) states the direction from HZ to the pair. The derivation (CHECK-BEYOND 4.4) has both directions: HZ holds exactly when F dβ + β ∧ dF = 0 and β ∧ dβ = 0. Both directions are in the Lean: [`family_hz_iff_pair`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L1006), with one continuous derivative of σ and V and in every real normed space (the library's B10.5 used in step 4).

**What it does not show.** As the docstring says it: places of Z where dF = 0 (not yet understood, CHECK-BEYOND 4.4). HC and HZ are hypotheses past Z (UNTRACED), not derived there. The continuation of A's time across Z with a smooth remainder is CHECK-BEYOND 4.4's consequence, not a conjunct.

**How to calculate with it.**

```
INPUT  C, e_C; on an open set U of places: sigma(x), V(x), twice continuously differentiable (HC)

F(x)    := 1 - sigma(V, V) / C^2       # the family's share; f^2 = e_C^2 F; Z = {F = 0}
beta(x) := sigma(V, .)                 # the form
HZ  holds exactly when   F d(beta) + beta ^ dF = 0   and   beta ^ d(beta) = 0   on U     (library B10.5)
on a connected piece S of Z where dF is not zero:
lambda  := dF(V) / C^2                 # = dF(V) / sigma(V, V); the same at every place of S        (ii)
along every path through S with velocity v, beta(v) not zero:
e = e_C beta(v) / C^2;   d(f^2)/dtau = e_C^2 lambda beta(v);   residue = 1 / (C^2 e_C lambda)   (iii)
```

> **TOY CALCULATION (not load bearing)**
>
> This is a toy calculation to help explain the general result above. It is not load bearing and is not required for the proof. It is the member of the class the Lean file's docstring names, with Z not empty.
>
> On a line of places with coordinate x: σ(u, w) = u·w and V(x) = C·x, with U and I all the reals. Then β = σ(V, ·) = C·x dx and F = 1 − x², so Z = {−1, 1}, and dF = −2x dx. On a line every form of degree two is zero, so the pair holds and HZ holds. Take S = {1}: there dF = −2 dx and β = C dx, so dF = λβ with λ = −2/C ≠ 0. The residue is 1/(C²e_Cλ) = −1/(2C·e_C).
