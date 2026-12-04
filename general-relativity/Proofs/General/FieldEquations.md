# Physics proofs for `FieldEquations.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/FieldEquations.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `conserved_iff_clock_curvature_totals`

Lean proof: [line 654](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L654)

**What it proves.** For every clock rate and every rulers of the class, every distribution of the amount of energy and every box of labels in the open set: the holding accelerations read by the observers on platforms on the boundary of the box, each converted into A's units and added over the boundary, equal C² ∫_B √(det h)·h^{ab}∇_a∇_b f d³x, and at every moment they equal the time–time curvature total ∫_B (R₀₀/f)·√(det h) d³x; the amount that every observer reads inside the box, converted into A's units, minus the amount inside, is that total over 4πG minus the amount inside; and conservation through every box holds exactly when the curvature totals (C²/4πG) ∫ √(det h)·h^{ab}∇_a∇_b f d³x equal the amount totals on every box, and exactly when they are equal on every bounded region whose closure lies in the open set.

**Symbols.**
- x = (x¹, x², x³): the labels of a place (`E3`); d³x: the volume of the labels. With A's time T, one time coordinate and three distance coordinates, the specific case the author allows.
- C: the speed of light. V: an open set of places.
- f(x): the clock rate of the observer on a platform at x, as a share of the rate of A, the observer at infinite distance.
- h(x): the rulers at x, a symmetric matrix h_ab on the three labels; hᵃᵇ: its inverse; det h: its determinant.
- ∂ᵢ: the partial derivative along the label i (`pdS`).
- Γᵐ_ab = ½ Σ_l hᵐˡ (∂_a h_lb + ∂_b h_la − ∂_l h_ab): the Christoffel symbols of the rulers alone (`rulerChr`).
- h^{ab}∇_a∇_b f = Σ_ab hᵃᵇ (∂_a∂_b f − Σₘ Γᵐ_ab ∂ₘf) (`lapRulers`, Lean line 196): the trace, on the rulers, of the covariant second derivative of the clock rate (a derivative, not a curvature).
- ĝ = −C²f²dT² + h (`arrangementMetric C f h`): the metric on M3,1 that the clock rate and the rulers make. Its curvature is the mathematical definition of curvature on M3,1: the Riemann curvature of ĝ (`riemann`, with `christoffel` and `ricci`); no other definition of curvature is used. R₀₀(t, x): the time–time component of its Ricci curvature at the moment t and the place x.

  The author (3 December 2026): "It's just the mathematical definition of curvature on m3,1."
- B = [a, b] (`Set.Icc a b`), with aⁱ ≤ bⁱ for every label i: a box of labels.
- Rᵢ(x) = C²·√(det h)·Σⱼ hⁱʲ ∂ⱼf (`readingField`, Lean line 364): on a face of a box across the label i, the holding acceleration read by the observer on a platform there, converted into A's units by the clock step f·a = C²∇_h f, times the area on the rulers per unit of label area.
- Σ(B) (`boxReadings`, Lean line 373) = Σᵢ [∫ Rᵢ over the face xⁱ = bⁱ − ∫ Rᵢ over the face xⁱ = aⁱ], each face integral taken over the other labels: the readings added over the boundary of B, outward.
- f_p: the clock rate of an observer on a platform, any f_p > 0.
- m_B(p) = Σ(B)/(4πG f_p) (`amountReadBox`, Lean line 384): the amount that this observer reads inside B through the readings on its boundary, in its own units.
- 𝓜(S): the complete amount of energy inside the set S of places, in A's units: a finite signed measure on the places, so every distribution of energy of every form, negative totals allowed ([`complete_amount_measure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L164)).
- ConservedThroughBox(B) (`ConservedThroughBox`, Lean line 392): f_p·m_B(p) = 𝓜(B) for every f_p > 0, that is A3.3 for the closed surface of B, for every observer on a platform.
- G: a real constant.
- ρ(x) = (C²/4πG)·√(det h)·h^{ab}∇_a∇_b f: the density whose totals the statement sets equal to the amount totals.
- S: a Borel set of places (a region), bounded, whose closure lies in V.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V`: C ≠ 0; V open; f > 0 on V, with three continuous derivatives there; h symmetric and positive definite at every place of V, with three continuous derivatives there | `D` |
| G2 | 𝓜 is a finite signed measure on the places | `M : MeasureTheory.SignedMeasure E3` |
| G3 | G ≠ 0 | hypothesis `hG` |
| G4 | For (i) to (iii): a box B = [a, b] with a ≤ b and B ⊆ V | the premises of the first conjunct |
| G5 | For (ii) and (iii): any moment t; for (iii): any f_p > 0 | the premises inside the first conjunct |

The labels. G1 and G2 are the class: hypotheses of mathematics on f, h and 𝓜. The readings: the observer on a platform at each place of the boundary reads the holding acceleration a; the clock step f·a = C²∇_h f, DERIVED from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323), converts it into A's units; the sum over the boundary, with the areas on the rulers of its places, is Σ(B). Nothing is said to pass through the boundary. `amountReadBox` and `ConservedThroughBox`: DEFINITION (A3.2 for the conversion into the observer's units; A3.3, axiom A3 item 3, for every closed surface). 𝓜: DEFINITION (axiom A3, item 1, for a continuum of entries). No amount is placed at a place by assumption: 𝓜 enters only through its totals on boxes and regions. f, h, 𝓜, G, the box, the moment and the observer are any; no body, centre, number of bodies, chosen clock, power, symmetry of the arrangement or special place is in a hypothesis, and there is no difference between inside and outside L.

**Derivation.**

*Part 1: the divergence form of the Laplacian on the rulers ([`laplacian_divergence_form`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L320), with its step `div_form_eq_lapRulers`, Lean line 248).* At every place of V:

1. Jacobi's formula for the derivative of a determinant (`hasDerivAt_det3`, `pdS_det3`, Lean lines 132 and 160), with adj(h) = det h · h⁻¹: &nbsp; ∂ᵢ det h = Σ_ab adj(h)_ba ∂ᵢh_ab = det h · Σ_ab hᵇᵃ ∂ᵢh_ab.
2. det h > 0 (G1), so ∂ᵢ√(det h) = ∂ᵢ det h/(2√(det h)) (`pdS_sqrt`). With step 1, the symmetry of h⁻¹ (`hinv_symm`) and the contracted Christoffel symbols Σₘ Γᵐ_mi = ½ Σ_ab hᵇᵃ ∂ᵢh_ab (`rulerChr_contracted`): &nbsp; ∂ᵢ√(det h) = √(det h) · Σₘ Γᵐ_mi &nbsp; (`pdS_sqrt_det`, Lean line 230).
3. The derivative of the inverse rulers ([`pdS_hinv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L602)): &nbsp; ∂ᵢhⁱʲ = −Σₐ (Γⁱ_ia hᵃʲ + hⁱᵃ Γʲ_ia).
4. The derivative of a product, with steps 2 and 3: &nbsp; ∂ᵢ(√(det h) Σⱼ hⁱʲ∂ⱼf) = √(det h) [Σⱼ (hⁱʲ ∂ᵢ∂ⱼf − Σₐ (Γⁱ_ia hᵃʲ + hⁱᵃ Γʲ_ia) ∂ⱼf) + (Σⱼ hⁱʲ∂ⱼf) Σₘ Γᵐ_mi].
5. Sum over i and divide by √(det h) ≠ 0. The sums Σ_ija Γⁱ_ia hᵃʲ ∂ⱼf and Σ_ijm hⁱʲ ∂ⱼf Γᵐ_mi are the same sum with the indices renamed, and cancel: &nbsp; (1/√(det h)) Σᵢ ∂ᵢ(√(det h) Σⱼ hⁱʲ∂ⱼf) = Σ_ab hᵃᵇ (∂_a∂_b f − Σₘ Γᵐ_ab ∂ₘf) = h^{ab}∇_a∇_b f.
6. The divergence form `lapBeltrami` ([CurvatureForm.lean, line 511](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/CurvatureForm.lean#L511)) is the left side of step 5 written with derivatives along coordinate lines (`pd3`). Where a function has a derivative these are its partial derivatives (`pd3_eq_pdS`, Lean line 281), and they see only a neighbourhood of the place, which lies in the open set V (`pd3_congr`, Lean line 289): &nbsp; lapBeltrami(h, f) = h^{ab}∇_a∇_b f.
7. The time–time Ricci component of ĝ at every moment t ([`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694)): &nbsp; R₀₀(t, x) = C² f(x) · h^{ab}∇_a∇_b f(x). (The same theorem also gives, from [`still_metric_curvature`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L788) and `covHess_spatial`, that the trace of the covariant second derivative of f on ĝ over the distance coordinates is h^{ab}∇_a∇_b f.)

*Part 2: the readings on the faces of a box, conjunct (i) (`box_readings_eq`, Lean line 432).*

8. R has two continuous derivatives on V: √(det h) and h⁻¹ have three, and ∂ⱼf has two (`readingField_contDiffOn`, Lean line 403).
9. Its divergence, by step 5 (`divergence_readingField`, Lean line 414): &nbsp; Σᵢ ∂ᵢRᵢ = C² Σᵢ ∂ᵢ(√(det h) Σⱼ hⁱʲ∂ⱼf) = C² √(det h) · h^{ab}∇_a∇_b f.
10. The divergence theorem on a box (Mathlib's `integral_divergence_of_hasFDerivAt_off_countable'`) for B of G4: R is continuous on B and has a derivative inside it, and its divergence is continuous on the compact box B, so integrable there: &nbsp; Σ(B) = ∫_B Σᵢ∂ᵢRᵢ d³x = C² ∫_B √(det h) · h^{ab}∇_a∇_b f d³x.

*Part 3: the time–time curvature total, conjunct (ii).*

11. At every place x of B and every moment t, f(x) ≠ 0 (G1), and step 7 gives &nbsp; C² √(det h) · h^{ab}∇_a∇_b f = (R₀₀(t, x)/f(x)) · √(det h). With step 10: &nbsp; Σ(B) = ∫_B (R₀₀(t, x)/f(x)) √(det h(x)) d³x.

*Part 4: the amount every observer reads, conjunct (iii).*

12. For every f_p > 0, with G ≠ 0 (G3) and step 10: &nbsp; f_p · m_B(p) = f_p · Σ(B)/(4πG f_p) = Σ(B)/(4πG) = ∫_B ρ d³x: the same number for every observer.
13. With step 11: &nbsp; f_p · m_B(p) − 𝓜(B) = (1/4πG) ∫_B (R₀₀(t, x)/f(x)) √(det h(x)) d³x − 𝓜(B).

*Part 5: conservation through every box, conjunct (iv) on boxes.*

14. For a box B of G4: if f_p · m_B(p) = 𝓜(B) for every f_p > 0, step 12 (the Lean takes A's clock rate) gives ∫_B ρ d³x = 𝓜(B); conversely, if ∫_B ρ d³x = 𝓜(B), step 12 gives f_p · m_B(p) = 𝓜(B) for every f_p > 0. So &nbsp; ConservedThroughBox(B) ⟺ ∫_B ρ d³x = 𝓜(B).
15. Step 14 at every box of G4: &nbsp; (ConservedThroughBox(B) for every box B in V) ⟺ (∫_B ρ d³x = 𝓜(B) for every box B in V).

*Part 6: every bounded region, conjunct (iv) on regions.*

16. ρ is continuous on V: it is 1/(4πG) times the divergence of R (step 9), which is continuous there (`continuousOn_curvature_density`, Lean line 455).
17. If ∫_S ρ d³x = 𝓜(S) on every bounded Borel set S whose closure lies in V, it holds on every box B in V: a box is a bounded Borel set, and it is closed, so its closure is B ⊆ V.
18. Conversely, let ∫_B ρ d³x = 𝓜(B) on every box B in V, and let S be a bounded Borel set whose closure lies in V. The closure is compact and ρ is continuous on it (step 16), so ρ is integrable on S. Then (`totals_on_open_of_boxes`, Lean line 549):
    - every place of V has a ball around it whose closure, a box in the norm of the largest label difference, lies in V; so the open sets that lie inside a box in V cover V, and countably many of them already cover it (Lindelöf);
    - S is divided into disjoint Borel pieces, each inside one of those boxes;
    - inside a box B₀ in V (`totals_on_regions_of_boxes`, Lean line 496): the boxes form a π-system that generates the Borel sets (`measurableSpace_E3_eq_boxes`, Lean line 479); the Borel sets S′ with ∫_{S′∩B₀} ρ d³x = 𝓜(S′∩B₀) include the empty set and every box (a box meets B₀ in a box or in nothing), and they are closed under complements (subtraction from B₀) and under countable unions of disjoint sets (the countable additivity of the integral and of the signed measure); so they are all the Borel sets (the uniqueness of measures on a generating π-system, in Dynkin's form);
    - the countable additivity of the integral and of 𝓜 over the pieces of S: &nbsp; ∫_S ρ d³x = 𝓜(S).

**Result.** For every box B = [a, b] with a ≤ b and B ⊆ V:

- (i) Σ(B) = C² ∫_B √(det h) · h^{ab}∇_a∇_b f d³x;
- (ii) for every moment t: Σ(B) = ∫_B (R₀₀(t, x)/f(x)) √(det h(x)) d³x;
- (iii) for every moment t and every f_p > 0: f_p · m_B(p) − 𝓜(B) = (1/4πG) ∫_B (R₀₀(t, x)/f(x)) √(det h(x)) d³x − 𝓜(B);

and

- (iv) (ConservedThroughBox(B) for every box B in V) ⟺ (∫_B (C²/4πG) √(det h) · h^{ab}∇_a∇_b f d³x = 𝓜(B) for every box B in V) ⟺ (∫_S (C²/4πG) √(det h) · h^{ab}∇_a∇_b f d³x = 𝓜(S) for every bounded Borel set S whose closure lies in V). ∎

**What it means.** For every clock rate and every rulers of the class and every distribution of energy, conservation through the closed surface of every box in the open set (the amount that every observer on a platform reads inside, converted into A's units, is the amount inside) holds exactly when the totals of the time–time curvature on M3,1 equal the totals of the amount of energy on every box, and exactly when they are equal on every bounded region whose closure lies in the open set. The amount of energy enters only through its totals over regions: no amount is placed at a place by assumption.

---

## `free_path`

Lean proof: [line 1007](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007)

**What it proves.** For every clock rate and every rulers of the class, every path, every moment at which the path lies in the open set and every carrier energy E ≠ 0: the carrier's momentum changes at that moment as law (F) gives exactly when the path's acceleration there is that of a straightest path of the metric −C²f²dT² + h on M3,1, with A's time as the variable along the path; and on such a path h(v, v) − C²f² changes at the rate 4(Σ_l v^l ∂_l f/f)(h(v, v) − C²f²), and where h(v, v) < C²f² the energy factor γf does not change.

**Symbols.**
- x = (x¹, x², x³), C, V, f, h, hⁱʲ, ∂ᵢ, Γᵐ_ab (the Christoffel symbols of the rulers) and ĝ = −C²f²dT² + h: as in [`conserved_iff_clock_curvature_totals`](#conserved_iff_clock_curvature_totals).
- T: A's time, used as the variable along the path, and the moment at which the statement is made.
- x(s): the path in the labels; v(s): its velocity on A's time, with x′(T) = v(T); acc: the derivative of v at T, the path's acceleration on A's time. v/f is the velocity on the own clock of the observer on a platform at the carrier's place.
- E: the carrier's energy in A's units, E = f·H, with H the energy that the observer on a platform at its place reads. Any real number but zero: a body of any rest amount, or light.
- p(s) = (E/(C² f(x(s))²)) · h(x(s)) v(s) (`carrierMomentum`, Lean line 791): the carrier's momentum lowered on the rulers, pᵢ = (H/C²) Σⱼ h_ij (v/f)ʲ, in the readings of the observers on platforms along the path.
- Φ(x, v) (`lawForce`, Lean line 798), with components Φᵢ = −(E/f) ∂ᵢf + (E/(2C²f²)) Σⱼₖ ∂ᵢh_jk vʲvᵏ: the rate of p that law (F) gives. Law (F): DP/dτ = −(H/C²)·a, the rate of the carrier's momentum, read by the observer on a platform at its place on its own time τ, is minus the carrier's energy that this observer reads, over C², times that observer's holding acceleration a = C²∇ln f (the clock step); the momenta at neighbouring places are compared with the rulers' own connection.
- Γ̂^μ_νλ: the Christoffel symbols of ĝ (`christoffel` of `arrangementMetric C f h`), the indices running over the time coordinate 0 and the three labels. u = (1, v): the velocity on M3,1 with A's time as the variable along the path (its first component is dT/dT).
- A(T, x, v) (`straightestAcc`, Lean line 806), with components Aᵏ = −Σ_μν Γ̂ᵏ_μν u^μ u^ν + vᵏ Σ_μν Γ̂⁰_μν u^μ u^ν: the acceleration of a straightest path of ĝ, with A's time as the variable along the path.
- h(v, v) = Σᵢⱼ vⁱ h_ij vʲ (`rulerForm`, Lean line 814). h(v, v) = C²f²: the carrier moves at C on the clock and rulers of the observer on a platform at its place (light); h(v, v) < C²f²: below C (a body).
- f′ = Σ_l v^l ∂_l f: the rate of the clock rate along the path at T.
- γ = (1 − h(v/f, v/f)/C²)^(−1/2): the energy factor that the observer on a platform at the carrier's place reads.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V` (G1 of the section above) | `D` (the variable of the Lean section) |
| G2 | E ≠ 0 | hypothesis `hE` |
| G3 | x(T) lies in V | hypothesis `hxV` |
| G4 | x has at T the derivative v(T) | hypothesis `hx` |
| G5 | v has at T the derivative acc | hypothesis `hv` |
| G6 | For part (ii): acc = A(T, x(T), v(T)), the path is a straightest path at T | the premise of part (ii) |
| G7 | For the last clause of part (ii): h(v, v) < C²f² at x(T) | its premise |

The clock rate, the rulers, the path, the moment and the carrier are any; no body, centre, number of bodies, chosen clock, power or special place is in a hypothesis, and there is no difference between inside and outside L.

**Where law (F) comes from.** In this theorem law (F) is not assumed: it is one side of the equivalence, and the theorem is mathematics about the metric for every clock rate and every rulers of the class. Read as the law of free motion, law (F) is the premise, with these labels.
- Its part even in the velocity: DERIVED from A3.1, A3.2 and A3.4, with special relativity at a place (IMPORT, reduced to its anchors), for an arrangement every part of which is still. The energy law of a free body, γf the same at every point of its path ([`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L175)), fixes the part along the motion; the holding force of a box whose contents move (the holder holds the energy of motion as it holds every other energy, and the forces inside the box add to zero) fixes the part even in the velocity.
- That it has no part odd in the velocity: the premise R, in an arrangement that is the same with every velocity of its entries reversed, the reversal of a free path is a free path. HINT, in the author's words:

  The author (3 December 2026): "They just are. Time symmetry I suppose. My gut feeling is that our definition of conservation laws it too narrow and needs to include this case."
- What the mathematics gives: the conservation laws as used here fix the part of the force even in the velocity, and they do not exclude a part odd in it (for every k, the force k(H/C³)(a × v) across the motion, which does no work, meets them). How the definition of the conservation laws includes this case is not yet understood; the author's words above point there: the definition is too narrow and needs to include this case.
- What needs no R, at full strength: a free body keeps γf at every point of its path (the energy law above), and the force of the arrangement on a body of rest amount μ at rest at the place of an observer on a platform is −μa, the holder supplying μa; so a body let go at rest starts along −a.

**Derivation.**

*Part (i): law (F) exactly on the straightest paths.*

1. The rates along the path at T, by G3, G4, G5 and the derivative of a composite function (`fderiv_eq_sum_pdS`): &nbsp; d/ds f(x(s)) = f′ = Σ_l v^l ∂_l f; &nbsp; d/ds h_ij(x(s)) = Σ_l v^l ∂_l h_ij; &nbsp; d/ds vʲ = accʲ.
2. The rate of p at T, by the derivatives of a quotient and of a product (C ≠ 0 and f > 0, G1): &nbsp; p′ᵢ = −(2E f′/(C²f³)) Σⱼ h_ij vʲ + (E/(C²f²)) Σⱼ [(Σ_l v^l ∂_l h_ij) vʲ + h_ij accʲ].
3. The straightest-path acceleration in blocks (`straightestAcc_blocks`, Lean line 857), from [`christoffel_blocks`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L336): Γ̂⁰₀ⱼ = Γ̂⁰ⱼ₀ = ∂ⱼf/f, Γ̂ᵏ₀₀ = C²f Σ_l hᵏˡ ∂_l f, Γ̂ᵏᵢⱼ = Γᵏ_ij, and the others zero, so &nbsp; Aᵏ = −(C²f Σ_l hᵏˡ ∂_l f + Σᵢⱼ Γᵏ_ij vⁱvʲ) + 2vᵏ f′/f.
4. The rulers applied to it (`h_straightestAcc`, Lean line 886, with Σₖ h_ik hᵏˡ = δᵢˡ, `hmul_hinv_sum`, and the symmetry of h and of its derivatives): &nbsp; Σₖ h_ik Aᵏ = −C²f ∂ᵢf + ½ Σⱼₖ ∂ᵢh_jk vʲvᵏ − Σ_lj ∂_l h_ij v^l vʲ + 2(f′/f) Σⱼ h_ij vʲ.
5. Steps 2 and 4 (`momentum_identity`, Lean line 918): &nbsp; p′ᵢ − Φᵢ = (E/(C²f²)) Σₖ h_ik (accᵏ − Aᵏ).
6. E/(C²f²) ≠ 0 (G1, G2), and h is invertible at x(T) (det h > 0), so Σₖ h_ik wᵏ = 0 for every i only when w = 0: &nbsp; p′ = Φ ⟺ acc = A.
7. p has at T the derivative p′ (step 2), and a derivative is unique: p has at T the derivative Φ exactly when p′ = Φ, that is (step 6) exactly when acc = A.

*Part (ii): on a straightest path.* Take acc = A (G6).

8. The rate of h(v, v) at T (step 1): d/ds h(v, v) = 2 Σᵢⱼ vⁱ h_ij accʲ + Σ_lij v^l ∂_l h_ij vⁱvʲ. With step 4 at acc = A (`rulerForm_rate`, Lean line 940) the terms in the derivatives of h cancel: &nbsp; d/ds h(v, v) = −2C²f f′ + 4(f′/f) h(v, v).
9. The rate of C²f² is 2C²f f′, so &nbsp; d/ds [h(v, v) − C²f²] = 4(f′/f) h(v, v) − 4C²f f′ = 4(f′/f)(h(v, v) − C²f²).
10. Where h(v, v) < C²f² (G7), write F = f(x(s)), Q = h(v, v) and Y = F² − Q/C² > 0. Step 9 gives Y′ = 4(F′/F) Y, so (`energy_factor_const`, Lean line 819) &nbsp; d/ds [F²/√Y] = 2FF′/√Y − F²Y′/(2Y√Y) = 2FF′/√Y − 2FF′/√Y = 0. And F²/√(F² − Q/C²) = f/√(1 − h(v/f, v/f)/C²) = γf.

**Result.**

- (i) p has at T the derivative Φ(x(T), v(T)) ⟺ acc = A(T, x(T), v(T));
- (ii) if acc = A(T, x(T), v(T)): s ↦ h(v(s), v(s)) − C² f(x(s))² has at T the derivative 4(Σ_l v^l ∂_l f/f)(h(v, v) − C²f²), at x(T) and v(T); and if moreover h(v, v) < C²f² at x(T), s ↦ f(x(s))²/√(f(x(s))² − h(v(s), v(s))/C²) has at T the derivative zero. ∎

**What it means.** For every clock rate and every rulers of the class, a carrier of energy, a body of any rest amount or light, has its momentum change as law (F) gives exactly when its path is a straightest path of −C²f²dT² + h on M3,1. At every moment at which the path is a straightest path, the rate of h(v, v) − C²f² is a multiple of h(v, v) − C²f² itself, so a ray stays a ray and a body stays below C, and γf stays the same: the energy law of a free body is the time part of the straightest-path equation. Wherever law (F) holds, the paths of free bodies and of light are the straightest paths of the metric that the clock rate and the rulers make.

---

## `light_path`

Lean proof: [line 1111](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1111)

**What it proves.** For light, a carrier that moves at C on the clock and rulers of the observer on a platform at its place: law (F) holds on its path exactly when the path is a straightest path of −C²f²dT² + h on M3,1, and on such a path h(v, v) − C²f² does not change: a null straightest path.

**Symbols.** As in [`free_path`](#free_path).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V` | `D` |
| G2 | E ≠ 0 | hypothesis `hE` |
| G3 | x(T) lies in V | hypothesis `hxV` |
| G4 | x has at T the derivative v(T) | hypothesis `hx` |
| G5 | v has at T the derivative acc | hypothesis `hv` |
| G6 | h(v, v) = C²f² at x(T): light at C on the clock and rulers of the observer on a platform at its place | hypothesis `hnull` |
| G7 | For part (ii): acc = A(T, x(T), v(T)) | the premise of part (ii) |

G6 is SA-6 (DEFINITION): each observer, at its own place, on its own clock and rulers, reads light at C. Law (F) and its labels, the premise R with the author's words, and what the mathematics gives, are as in [`free_path`](#free_path):

The author (3 December 2026): "They just are. Time symmetry I suppose. My gut feeling is that our definition of conservation laws it too narrow and needs to include this case."

**Derivation.**

1. [`free_path`](#free_path) with G1 to G5: its part (i), and, under G7, the rate 4(f′/f)(h(v, v) − C²f²) of h(v, v) − C²f² at T.
2. G6: &nbsp; 4(f′/f)(h(v, v) − C²f²) = 4(f′/f)(C²f² − C²f²) = 0.

**Result.**

- (i) p has at T the derivative Φ(x(T), v(T)) ⟺ acc = A(T, x(T), v(T));
- (ii) if acc = A(T, x(T), v(T)): s ↦ h(v(s), v(s)) − C² f(x(s))² has at T the derivative zero. ∎

**What it means.** For every clock rate and every rulers of the class, light has its momentum change as law (F) gives exactly when its path is a straightest path of −C²f²dT² + h, and on such a path it stays at C on the clock and rulers of every observer on a platform it passes: its path is a null straightest path of the metric that the clock rate and the rulers make.
