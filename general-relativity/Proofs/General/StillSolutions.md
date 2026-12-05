# Physics proofs for `StillSolutions.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/StillSolutions.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean)

One section per Lean proof, under the Lean proof's own name. The file imports Mathlib and `Proofs/General/FieldEquations.lean`. Its claim is `still_solution_amount_over_clock` (Document 3, result 3.5 (iv); derivation `doc3\derive\CE_I.md`, section 3.6, the bullet "What the totals can and cannot test in a still solution", independently checked in `reviews\CHECK-CE-I.md`, section 3.4). Every other theorem of the file is a step inside it. The step `readings_same_around_source` has a section of its own as well, because the instance `Proofs/Instances/Schwarzschild.lean` applies it by name; the face-sum steps are folded into that section.

---

## `still_solution_amount_over_clock`

Lean proof: [line 373](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L373)

**What it proves.** For every arrangement in which every part is still, with its clock rate and rulers of the class at every place outside a set K of places (the source), and with the time–time Ricci component of −C²f²dT² + h zero at a moment t₀ at every place outside K: (i) the sum of the converted readings over the faces of a box is the same for every box that holds K inside it; (ii) with the law of gravity at infinite distance, in the form of totals over boxes, every observer on a platform, with clock rate f_p > 0, reads inside every such box the amount m_V(p) = 𝓜/f_p, so f_p·m_V(p) = 𝓜. So a still solution of Einstein's equation for empty space, read with its own clock, gives each observer on a platform, around the whole source, the amount that A3.3 puts in that observer's law.

**What is under test.** Einstein's object (3), a solution of his equations, and only its totals inside closed surfaces (here, boxes). His equation for empty space outside the source, and the reading of his time–time component as −C²f² (the metric −C²f²dT² + h of [`arrangementMetric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L970)), are IMPORTS on the comparison side: hypotheses of the statement and nothing else. It does not test his test, the zero covariant divergence, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029); [its physics proof](../BianchiGeneral.md#gr_test_passes_every_metric)). The statement is not a result for or against his equations.

**Symbols.**
- The places: the labels x = (x₁, x₂, x₃) of three distance coordinates (`E3`); one time coordinate and three distance coordinates, the specific case the author allows.
- C ≠ 0: the constant of the documents (its value is not printed). U: an open set of places.
- f(x) > 0: the clock rate at x, as a share of A's; h(x): the rulers at x, a symmetric positive definite matrix.
- K: any set of places, the source. Inside K the clock rate and the rulers need not be of the class, or defined.
- t₀: a moment.
- R₀₀(t₀, x): the time–time component of the library's Ricci curvature (`ricci`) of the metric −C²f²dT² + h at the moment t₀ and the place x.
- Δ_h f = h^{ab}∇_a∇_b f: the Laplacian of the clock rate on the rulers ([`lapRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L196)).
- The readings vector C²·√(det h)·h⁻¹df ([`readingField`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L364)): on the face of a box across a label, the holding acceleration read by the observer on a platform there, converted into A's units by the clock step, times the area on the rulers per unit of label area.
- A box [a, b]: the places x with aᵢ ≤ xᵢ ≤ bᵢ for each label i. It holds K inside it when aᵢ < xᵢ < bᵢ for every place x of K and every label i.
- boxReadings(a, b) ([`boxReadings`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L373)): the sum of the readings over the faces of [a, b], outward on each face, that is C²∮⟨∇_h f, ν⟩_h dA_h, the total of the converted readings over the boundary; it is 4π times the curvature total of the box.
- G, 𝓜: any real numbers (the constant of the law of gravity; the complete amount of energy, in A's units).
- (A_n, B_n), for every natural number n: a sequence of boxes [A_n, B_n].
- f_p > 0: the clock rate of an observer on a platform, at any place; m_V(p): the amount it reads inside the box V = [a, b], in its own units (below).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C ≠ 0; U is open; f > 0 and h symmetric positive definite at every place of U, each with three continuous derivatives on U | `D : StillArrangement C f h U` ([`StillArrangement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L428)) | the class (mathematics) |
| G2 | Every place outside K lies in U | hypothesis `hKU` | the class (mathematics) |
| G3 | (E) R₀₀(t₀, x) = 0 at every place x outside K | hypothesis `hE` | his equation for empty space outside the source, with his time–time component read as −C²f²: IMPORT, comparison side |
| G4 | Every place lies in the box [A_n, B_n] from some step n on | hypothesis `hexh` | mathematics (the boxes reach infinite distance) |
| G5 | (N) boxReadings(A_n, B_n)/(4πG) → 𝓜 as n grows | hypothesis `hN` | the law of gravity at infinite distance, in the form of totals over boxes: OBSERVED |
| G6 | m_V(p) = boxReadings(a, b)/(4πG·f_p) | the definition [`amountReadBox`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L384) | DEFINITION (A3.2); its reading as the amount inside is law (T) on the boundary ([`law_from_point_amount`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L387); [its physics proof](Source.md#law_from_point_amount); HINT through H-P), as in [`conserved_iff_clock_curvature_totals`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L654) |

On G3: only the time–time component of his equation is used, so every metric of the class whose R₀₀ is zero outside the source is covered, every still solution of his equation among them.

On G5: the derivation's premise is the law of gravity at infinite distance at each place, r²g → G𝓜 with g = C²∇f and the rulers tending to flat as f → 1 (`CE_I.md` 3.6, P23, OBSERVED). It gives G5 through the divergence theorem between a large sphere and a large box around it, a closed surface that is not a box, which is outside this statement. G5 asks only for the totals: neither the law at each place nor flat rulers at infinite distance. With conclusion (i), G5 is the same as boxReadings(a, b)/(4πG) = 𝓜 for any box around K.

Every clock rate and every rulers of the class outside the source, every set of places as the source, every box of labels around it, every moment, every G, every 𝓜 and every observer on a platform are covered. No body, centre, number of bodies, chosen clock, power or special place is in a hypothesis; the 4π is produced by the mathematics of the reading (`amountReadBox`). No hypothesis or conclusion names L: there is no difference between inside and outside L.

**Derivation.**

*Part (i): the same total over every box around the source (G1 to G3; G4 and G5 are not used).*

1. Let [a, b] and [a′, b′] be boxes that each hold K inside them. The box [a ⊓ a′, b ⊔ b′], with the smaller of the lower corners and the larger of the upper corners label by label, holds both.
2. [`readings_same_around_source`](#readings_same_around_source), with its hypotheses met by G1 to G3, for [a, b] inside the large box: &nbsp; boxReadings(a ⊓ a′, b ⊔ b′) = boxReadings(a, b); and the same for [a′, b′]. So &nbsp; boxReadings(a, b) = boxReadings(a′, b′).

*Part (ii): the amount each observer on a platform reads (with G4 and G5).*

3. Let [a, b] hold K inside it. By G4 at the corners a and b, from some step on both lie in [A_n, B_n], so A_n ≤ a and b ≤ B_n; then [`readings_same_around_source`](#readings_same_around_source) gives &nbsp; boxReadings(A_n, B_n) = boxReadings(a, b) from that step on.
4. So the sequence boxReadings(A_n, B_n)/(4πG) is, from some step on, the constant boxReadings(a, b)/(4πG). A sequence has at most one limit, so with G5: &nbsp; 𝓜 = boxReadings(a, b)/(4πG).
5. For every f_p > 0, with G6: &nbsp; f_p·m_V(p) = f_p·boxReadings(a, b)/(4πG·f_p) = boxReadings(a, b)/(4πG) = 𝓜, &nbsp; and so &nbsp; m_V(p) = 𝓜/f_p.

**Result.** For every C, f, h, U, K, t₀, G, 𝓜 and sequence of boxes with G1 to G5:

- (i) for every box [a, b] and every box [a′, b′] that hold K inside them: boxReadings(a, b) = boxReadings(a′, b′);
- (ii) for every box V = [a, b] that holds K inside it and every f_p > 0: f_p·m_V(p) = 𝓜 and m_V(p) = 𝓜/f_p. ∎

**What it means.** In every arrangement in which every part is still, with its clock rate and rulers of the class outside the source, wherever the time–time component of Einstein's equation for empty space holds outside the source (his time–time component read as −C²f²), the total of the converted readings around the whole source is the same on every box; and with the law of gravity at infinite distance, each observer on a platform reads 𝓜/f_p inside every box around the source. That is the amount the conservation laws put in each observer's law (A3.3); converted into A's units, it is the complete amount 𝓜 for every observer (A3.2). So the totals over boxes around the whole source cannot separate a still solution from the conservation laws. With the derivation's Q5, first bullet (regions that cut the source), and its bullet on the cycles, neither of them in this statement, a solution of his equations can be tested against the conservation laws only where something moves or changes in time, or for observers in motion in it (`CE_I.md` 3.6).

**Where it meets established physics: the bridge, then the extension.**

- *The established result, in its own terms.* Einstein's equations for empty space, as he printed them: "Die allgemein kovarianten zehn Gleichungen des Gravitationsfeldes in Räumen, in denen »Materie« fehlt, erhalten wir, indem wir ansetzen" G_im = 0 (1915, p. 845, his (2); the printed lines: `doc11\derive\FIELD_EQUATIONS_COMPARED.md`, 3.1). His amount of energy of the source: one number, fixed at infinite distance and the same for every observer (1915, p. 833: "α eine durch die Sonnenmasse bestimmte Konstante"). Its domain, by Document 3's criterion: one fixed number is the amount in every observer's law exactly when the integral of f · dr between every two observers is zero ([`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419); [its physics proof](Circumstances.md#fixed_amount_conserved_iff_fdr_zero)).
- *The bridge.* This theorem takes the time–time equation of his set, R₀₀ = 0 outside the source, with his time–time component read as −C²f² (IMPORT, comparison side), in every still arrangement of the class. Under it, the totals around the whole source give each observer on a platform 𝓜/f_p, the amount A3.3 puts in its law: in these totals, with the clock read as the solution's own, the still solutions of his time–time equation for empty space and the conservation laws give the same amount, for every observer on a platform and every box around the source. For an observer with f_p = 1 (the observer at infinite distance, or an observer joined to it by a path along which the integral of f · dr is zero), 𝓜/f_p is his one number 𝓜.
- *The extension.* For every observer on a platform with f_p ≠ 1, the amount that the solution's own totals give its law is 𝓜/f_p, and not the one number 𝓜. There the premise that one fixed number is the amount in every observer's law does not apply: the one fixed number is conserved exactly where the clock rate is 1 ([`conservedOn_fixed_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1082); [its physics proof](DoesNotImply.md#conservedon_fixed_iff)). The conservation laws extend the reading of a still solution to every observer on a platform, each with its own amount 𝓜/f_p. The burden is on the premise of one number for every observer.

**The premise of general relativity this touches.** That the amount of energy of the source is one number, fixed at infinite distance and the same for every observer, in every observer's law. The totals of a still solution, read with its own clock, give each observer on a platform 𝓜/f_p, and not one number for every observer.

**The observation that could decide.** None through the totals over boxes around the whole source: there the still solution and the conservation laws give the same amount. A solution of his equations can be tested against the conservation laws only where something moves or changes in time, or for observers in motion in it (`CE_I.md` 3.6). For the premise of one fixed number for every observer, as for [`fixed_number_excludes_empty_time_time`](FieldEquationsCompared.md#fixed_number_excludes_empty_time_time): the holding acceleration that holds observers on platforms at places of different clock rate, set beside each observer's law with 𝓜/f_p and with the one fixed number 𝓜.

**What it does not show.** As the Lean file states it:
- every closed surface around the source: the derivation states the result for every closed surface; the Lean carries boxes of labels, for the surfaces around the source and for the sequence at infinite distance (the class that `conserved_iff_clock_curvature_totals` carries). The Lean statement is narrower than its derivation in this one respect;
- regions that cut the source, arrangements that change in time, observers in motion, metrics with a term joining the time and a place: outside this statement;
- only the time–time component of his equation is used; the law of gravity at infinite distance at each place is not asked, and the passage from it to G5 (through a closed surface that is not a box) is outside this statement.

**How to calculate with it.**

```
INPUT  f(x) > 0, h(x)   the clock rate and the rulers at every place outside the source K, of the class
       C, G             the constants
       a, b             the corners of any box that holds K inside it
       f_p > 0          the clock rate of an observer on a platform, at any place

(E)       R_00 = C^2 f Lap_h f = 0 at every place outside K      # his time-time equation for empty space (IMPORT)
readings  := sum over the faces of [a, b], outward, of C^2 sqrt(det h) (h^-1 df)_i dA_label   # boxReadings
                                                                  # the same for every box around K     (i)
M         := readings / (4 pi G)                                  # with (N), the law at infinite distance (ii)
m_V(p)    := readings / (4 pi G f_p)  = M / f_p                   # the amount p reads, its own units    (ii)
f_p * m_V(p) = M                                                  # for every observer on a platform
```

---

## `readings_same_around_source`

Lean proof: [line 272](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L272)

A step of [`still_solution_amount_over_clock`](#still_solution_amount_over_clock), with this section of its own because the instance `Proofs/Instances/Schwarzschild.lean` applies it by name.

**What it proves.** For every still arrangement of the class whose open set holds every place outside a set K, and whose time–time Ricci component is zero at a moment t₀ at every place outside K: for every box [a, b] that holds K inside it, every box [A, B] that holds [a, b] has the same sum of the readings over its faces, boxReadings(A, B) = boxReadings(a, b).

**Symbols.** As in the section above. W: the places outside the open box, those x with xᵢ ≤ aᵢ or bᵢ ≤ xᵢ for some label i. For any vector F of three functions on the places, faceSum(F; lo, hi): the sum over the faces of the box [lo, hi], outward on each face, of the component of F across that face ([`faceSum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L79), a definition); boxReadings is faceSum of the readings vector ([`boxReadings_eq_faceSum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L86)).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The class, as G1 above | `D : StillArrangement C f h U` | mathematics |
| G2 | Every place outside K lies in U | `hKU` | mathematics |
| G3 | R₀₀(t₀, x) = 0 at every place x outside K | `hE` | IMPORT, comparison side, as G3 above |
| G4 | a ≤ b, label by label | `hab` | mathematics |
| G5 | aᵢ < xᵢ < bᵢ for every place x of K and every label i | `hK` | mathematics |
| G6 | A ≤ a and b ≤ B, label by label | `hAa`, `hbB` | mathematics |

**Derivation.**

1. No place of W is in K (G5), so W lies in U (G2).
2. *The Laplacian is zero outside the source.* [`laplacian_divergence_form`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L320) ([its physics proof](FieldEquations.md#conserved_iff_clock_curvature_totals), its Part 1), its last conjunct, at every place of U: &nbsp; R₀₀ = C²f·Δ_h f (the form of [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694); [its physics proof](Curvature.md#still_metric_curvature), its step 12). With G3, C²f·Δ_h f = 0 at every place outside K, and C²f ≠ 0 there (C ≠ 0, f > 0 on U), so &nbsp; Δ_h f = 0 at every place outside K.
3. The readings vector has two continuous derivatives on U ([`readingField_contDiffOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L403)), so it is continuous on W.
4. *Every box in W has face sum zero.* For every box [lo, hi] that lies in W: the divergence theorem on a box inside U ([`box_readings_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L432); the physics proof of [`conserved_iff_clock_curvature_totals`](FieldEquations.md#conserved_iff_clock_curvature_totals), its Part 2) gives &nbsp; boxReadings(lo, hi) = C²∫_{[lo, hi]} √(det h)·Δ_h f d³x = 0, by step 2.
5. *Cutting a box across a label* (mathematics, for every vector F continuous where the faces lie): [`faceSum_split`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L155): for a cut at c across the label k, with a_k ≤ c ≤ b_k, the face sum of [a, b] is the sum of the face sums of the two pieces; the cut face enters once outward from each piece, and the two entries cancel. Its steps: [`setIntegral_Icc_split`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L92) (the integral over a face splits at the cut into the integrals over the two parts, which meet on a set of zero area) and [`face_integrable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L144) (a vector continuous on a set of places is integrable on every compact face in that set).
6. *Peeling across one label* (mathematics): [`faceSum_peel`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L191): for lo ≤ a ≤ b ≤ hi, two cuts across the label k, at a_k and at b_k, leave three pieces. The two outer pieces lie in W, so by step 4 their face sums are zero, and &nbsp; faceSum(lo, hi) = faceSum of the box cut down to [a_k, b_k] across the label k.
7. *Every box around the open box* (mathematics): [`faceSum_annulus`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L240): step 6 for each of the three labels in turn takes [A, B] to [a, b]; the part between them is cut into six boxes, each outside the open box. So &nbsp; faceSum(A, B) = faceSum(a, b), and with [`boxReadings_eq_faceSum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L86): &nbsp; boxReadings(A, B) = boxReadings(a, b).

**Result.** For every C, f, h, U, K, t₀ with G1 to G3, every box [a, b] with G4 and G5, and every box [A, B] with G6: boxReadings(A, B) = boxReadings(a, b). ∎

**What it means.** Outside the source, where the time–time component of his equation for empty space holds with his time–time component read as −C²f², the converted readings have no divergence on the rulers (Δ_h f = 0), so the total over the faces of a box is the same for every box around the source. Steps 5 to 7 are mathematics of boxes, for every vector of continuous functions.

**What it does not show.** It gives no value of the total: that needs the law of gravity at infinite distance (G5 of the section above). It carries boxes of labels, not every closed surface. Which of Einstein's objects it tests, and the premise it touches: as in the section above.

**How to calculate with it.**

```
INPUT  K, and boxes [a, b] (K inside it) and [A, B] (holding [a, b])
       f, h of the class outside K, with R_00 = 0 there (his time-time equation for empty space, IMPORT)

Lap_h f = R_00 / (C^2 f) = 0 outside K
every box outside the open box (a, b):  face sum = C^2 * integral of sqrt(det h) Lap_h f = 0
[A, B] minus [a, b] = six such boxes, so:  boxReadings(A, B) = boxReadings(a, b)
```
