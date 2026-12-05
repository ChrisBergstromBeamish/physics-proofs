# Physics proofs for `Instances/FieldEquationsCompared.lean`, an instance of the general results of [`FieldEquationsCompared.lean`](../General/FieldEquationsCompared.md) and [`Curvature.lean`](../General/Curvature.md)

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/FieldEquationsCompared.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean)

One section per Lean proof, under the Lean proof's own name. The file imports Mathlib and one general file, `Proofs/General/FieldEquationsCompared.lean`. Each theorem applies a general theorem to the case's functions and discharges its hypotheses; its lemmas are calculus of the case's own functions (the derivatives of the round clock rate and rulers on the labels, their determinant and inverse, the divergence of a radial field). No physical step is proved in this file.

The author (4 December 2026): "The case specific lean proof can ONLY use a generic lean proof and show that this is a valid example of the proof."

**The case, for both sections (the worked example W6 of the document's 5.2, `doc11\derive\FIELD_EQUATIONS_COMPARED.md`; a SPECIFIC case: a round arrangement every part of which is still).** The places outside all the content: the labels w of three distance coordinates (one time coordinate and three distance coordinates, the specific case the author allows), with s = √(Σ wᵢ²) > r₀ ≥ 0 ([`gridRadius`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L80), [`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L92)), the content lying at s ≤ r₀. The rulers h = 1 + (1/Y(s)² − 1)·w⊗w/s² ([`roundRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L85)): along the force the own step ds/Y, across it the sphere of area radius s with the own area 4πs²; Y is EVERY positive function with three continuous derivatives (every rulers). The clock rate f = F(s) ([`radialClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L89)), with F positive and three times continuously differentiable, F′ = Fd. The amount inside every ball outside the content is the whole amount 𝓜, and m = G𝓜/C². The two laws on the balls, in the case's readings:

- ours (A3.3): law (T) on the balls with the clock step, f·g·s² = G𝓜 with g = C²Y·F′/F, that is s²·Y·F′ = m;
- the one fixed number (Einstein's object (2) put into our derivation, the hypothesis under test): g·s² = G𝓜, that is s²·Y·F′ = m·F.

The step from each law on the balls to its form in the case's readings is the case's reading, not a statement of the Lean file: the holding acceleration that the observer on a platform on the sphere of area radius s reads is g = C²·Y·F′/F (the clock step, [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330)), the same at every place of the sphere (the case is round); the sphere's own area is 4πs² (the case's rulers); and every ball outside the content holds the whole amount. The two laws enter as hypotheses with these readings; no theorem of the file derives them, and no general theorem on law (T) on regions ([`conserved_iff_clock_curvature_totals`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L654), [`law_from_point_amount`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L387)) is applied to them.

---

## `round_variable_empty`

Lean proof: [line 388](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L388)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** The round exterior above, with our law (T) on the balls: s²·Y·F′ = m at every s > r₀.
>
> **Instance of** `ricci_00` (`Proofs/General/Curvature.lean`): R₀₀ = C²f·Δ_h f for every clock rate and every rulers of the class of a still arrangement. Lean [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694); [the physics proof](../General/Curvature.md#still_metric_curvature) (its step 12). With [`laplacian_divergence_form`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L320) ([the physics proof](../General/FieldEquations.md#conserved_iff_clock_curvature_totals), its Part 1), the identity of mathematics that writes Δ_h f as the divergence of the readings field. General derivation: Document 6, 3.1; `doc11\derive\FIELD_EQUATIONS_COMPARED.md`, 5.2.
>
> **What it proves.** For every C ≠ 0, every r₀ ≥ 0, every rulers factor Y > 0 and every clock rate F > 0 (each with three continuous derivatives on s > r₀) with s²·Y·F′ = m at every s > r₀: the case is of the class of a still arrangement on the places outside the content; Δ_h f = 0 there; and the time–time Ricci component of −C²f²dT² + h is zero at every moment and every such place, for every rulers Y. So his equation for empty space, in its time–time component, holds with ours (the document's W6: "With ours ... R₀₀ = 0 for every Y").
>
> **What is under test.** Our law (T) on the balls, set beside his time–time equation for empty space. His equation, and the reading of his time–time component as −C²f²: IMPORT, comparison side. This is neither a result for nor against his equations, and it does not say that a solution of his equations is not conserved.
>
> **Symbols.** C; m = G𝓜/C²; r₀ ≥ 0, the area radius of the content; F, Y, Fd: functions of the area radius s; Δ_h f = [`lapRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L196); R₀₀: the time–time component of the library's `ricci` of [`arrangementMetric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L970) C f h.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0, r₀ ≥ 0 | `hC`, `hr₀` | the class (mathematics) |
> | G2 | F and Y have three continuous derivatives on s > r₀; F > 0 and Y > 0 there; F has the derivative Fd(s) at every s > r₀ | `hF3`, `hY3`, `hFpos`, `hYpos`, `hFd` | the class (mathematics) |
> | G3 | s²·Y(s)·Fd(s) = m at every s > r₀ | `hlaw` | law (T) on the balls about the centre, in the case's readings (A3.3; law (T) DERIVED by `law_from_point_amount` from H-P, HINT, and the law at infinite distance, OBSERVED) |
>
> The hypotheses of the general theorem discharged here: the class of a still arrangement on the places outside the content (calculus: [`round_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L252), with the determinant, the inverse and the positivity of the rulers: [`roundRulers_det`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L155), [`roundRulers_inv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L166), [`roundRulers_posDef`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L177)); the place of each point in that set.
>
> **Derivation.**
>
> 1. The class (calculus of the case, [`round_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L252)): C ≠ 0; the set s > r₀ is open; f = F(s) is positive with three continuous derivatives there; h is symmetric, positive definite, with three continuous derivatives there.
> 2. The readings field of the case (calculus, [`field_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L284), with [`sqrt_det_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L278) and [`pdS_radialClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L221)): √(det h)·h⁻¹df = (Y·F′/s)·w. With G3, Y·F′/s = m/s³.
> 3. The Laplacian of the case (calculus through `laplacian_divergence_form`, [`lap_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L303), with the divergence of a radial field, [`div_radial`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L229)): where the readings field is G(s)·w, Δ_h f = Y·(s·G′ + 3G). With G(s) = m/s³ and G′(s) = −3m/s⁴ ([`hasDerivAt_inv_cube`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L346)): s·G′ + 3G = −3m/s³ + 3m/s³ = 0, so Δ_h f = 0 at every place outside the content.
> 4. The general result: [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694), with its hypotheses met by step 1, gives R₀₀ = C²f·Δ_h f at every point whose place is outside the content; with step 3, R₀₀ = 0 there.
>
> **Result.** For every C, m, r₀, F, Y, Fd with G1 to G3: the case is a still arrangement of B1's class on the places outside the content; Δ_h f = 0 at every such place; and R₀₀ = 0 at every point whose place is outside the content. ∎
>
> **What it means.** Outside a round content, with our law (T) on the balls, the time–time component of his equation for empty space holds, for every rulers Y. A member of the hypotheses (calculus, [`member_variable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L522)): Y the constant 1 and F = 1 − m/s, with 0 < r₀ and m ≤ r₀.
>
> **The premise of general relativity this touches.** That his one fixed number can stand in every observer's law (E1): this section is the side of that comparison with 𝓜/f, the variable, in each observer's law; the next section is the side with the one fixed number. Where his time–time equation and ours agree, that agreement is not a result.
>
> **The observation that could decide.** As for [`fixed_number_excludes_empty_time_time`](../General/FieldEquationsCompared.md#fixed_number_excludes_empty_time_time): the holding acceleration that holds an observer on a platform at places of different clock rate, set beside that observer's law with 𝓜/f and with the one fixed number.
>
> **What it does not show.** As the Lean file states it: the step from law (T) on the balls to G3 is the case's reading, not a statement of the file, and no general theorem on law (T) on regions is applied to it; only the time–time component of his equation is used; nothing inside the content (s ≤ r₀); the instance of `einstein_along_direction` for this case (`round_radial_identity`, LO-3, a specific class, flagged) is not written: no general statement is missing, and what it needs is calculus of the case not done in the file (the Christoffel symbols of the round rulers and their first derivatives).
>
> **How to calculate with it.**
>
> ```
> INPUT  r0 >= 0; any Y(s) > 0 and F(s) > 0 on s > r0; m = G M / C^2
> ours:  s^2 Y F' = m                         # law (T) on the balls, in the case's readings
> readings field   = (Y F'/s) w = (m/s^3) w
> Lap_h f          = Y (s G' + 3 G)  with G = m/s^3:  0
> R_00             = C^2 f Lap_h f = 0          # for every Y
> ```

---

## `round_fixed_number_not_empty`

Lean proof: [line 438](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L438)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** The round exterior above, with the one fixed number in the law of every observer on the balls: s²·Y·F′ = m·F at every s > r₀, with m ≠ 0 (𝓜 ≠ 0).
>
> **Instance of** `fixed_number_excludes_empty_time_time` (`Proofs/General/FieldEquationsCompared.lean`). Lean [`fixed_number_excludes_empty_time_time`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L942); [the physics proof](../General/FieldEquationsCompared.md#fixed_number_excludes_empty_time_time). With [`lap_log`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L886) (the same file) and [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694) ([the physics proof](../General/Curvature.md#still_metric_curvature), its step 12). General derivation: `doc11\derive\FIELD_EQUATIONS_COMPARED.md`, 5.2, with `reviews\CHECK-COMPARE.md`, 7.3; the document's 3.5 (iv), F7.5.
>
> **What it proves.** For every C ≠ 0, every r₀ ≥ 0, every m ≠ 0, every rulers factor Y > 0 and every clock rate F > 0 (each with three continuous derivatives on s > r₀) with s²·Y·F′ = m·F at every s > r₀:
> - (i) the case is of the class of a still arrangement on the places outside the content;
> - (ii) Δ_h ln f = 0 at every place outside the content: the hypothesis G3 of `fixed_number_excludes_empty_time_time` (its `hfix`) is met;
> - (iii) on every connected open set of places outside the content that holds places z and w of different area radius, his time–time equation for empty space, R₀₀ = 0 (IMPORT, comparison side), fails at some point;
> - (iv) its value: R₀₀ = C²·m²·f²/s⁴ at every moment and every place outside the content, not zero (the document's W6, R₀₀ = C²(G𝓜/C²)²f²/r⁴), for every rulers Y.
>
> **What is under test.** His object (2), the one fixed number, put into our derivation (the hypothesis under test), set beside his object (3) through one of his ten equations, R₀₀ = 0. This is neither a result for nor against his equations, and it does not say that a solution of his equations is not conserved.
>
> **Symbols.** As in the section above; Δ_h ln f, the Laplacian of the rulers of ln f; U, a set of places outside the content; z, w, places of U.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0, r₀ ≥ 0 | `hC`, `hr₀` | the class (mathematics) |
> | G2 | F and Y have three continuous derivatives on s > r₀; F > 0 and Y > 0 there; F has the derivative Fd(s) at every s > r₀ | `hF3`, `hY3`, `hFpos`, `hYpos`, `hFd` | the class (mathematics) |
> | G3 | s²·Y(s)·Fd(s) = m·F(s) at every s > r₀ | `hfix` | the one fixed number in the law of the observers on each ball, in the case's readings: HYPOTHESIS under test, his object (2) |
> | G4 | m ≠ 0 | `hm` | the class (𝓜 ≠ 0) |
> | G5 | For (iii): U is in the places outside the content, open, preconnected, and holds places z and w with different area radius | the hypotheses of the third conjunct | the class |
>
> The hypotheses of the general theorem discharged here: the class (calculus, [`round_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L252)); its `hfix`, Δ_h ln f = 0 (calculus with `lap_log`, step 4 below); its U ⊆ V, open, preconnected: those of the set in (iii) (G5).
>
> **Derivation.**
>
> 1. The class (calculus, as step 1 of the section above): (i).
> 2. With G3, Y·F′ = m·F/s². The readings field is G(s)·w with G(s) = Y·F′/s = m·F(s)/s³ ([`field_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L284)), and G′(s) = (m·F′·s³ − 3m·F·s²)/s⁶.
> 3. [`lap_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L303) (calculus): Δ_h f = Y·(s·G′ + 3G) = Y·m·F′/s² = m²·F/s⁴; [`grad_sq_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L326) (calculus): |df|²_h = Y²·F′² = (m·F/s²)².
> 4. [`lap_log`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L886): Δ_h ln f = Δ_h f/f − |df|²_h/f² = m²/s⁴ − m²/s⁴ = 0 at every place outside the content: (ii).
> 5. (iii): take U with G5, and suppose R₀₀ = 0 at every point whose place lies in U. The general result [`fixed_number_excludes_empty_time_time`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L942), with its hypotheses met (step 1; step 4 on U; G5; the supposition as its R₀₀ = 0), gives f(z) = f(w). But F′ ≠ 0 at every s > r₀ (from G3: s²·Y·F′ = m·F with m ≠ 0 and F > 0), so F takes different values at different area radii above r₀ (calculus: the mean value theorem, [`injOn_of_deriv_ne`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L353)), and f(z) ≠ f(w). So R₀₀ ≠ 0 at some point whose place lies in U.
> 6. (iv): [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694): R₀₀ = C²f·Δ_h f = C²·F·m²·F/s⁴ = C²·m²·f²/s⁴ at every point whose place is outside the content.
>
> **Result.** For every C, m, r₀, F, Y, Fd with G1 to G4: (i) the case is a still arrangement of B1's class on the places outside the content; (ii) Δ_h ln f = 0 at every such place; (iii) for every U with G5 there is a point x with its place in U and R₀₀(x) ≠ 0; (iv) R₀₀ = C²·m²·F(s)²/s⁴ at every point whose place is outside the content. ∎
>
> **What it means.** With the one fixed number in every observer's law on the balls, not even his time–time equation for empty space holds outside a round content with an amount, whatever the rulers. A member of the hypotheses (calculus, [`member_fixed_number`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L543)): Y the constant 1 and F = exp(−m/s), with r₀ > 0 (the document's "nothing updated" reading).
>
> **The premise of general relativity this touches.** That his one fixed number can stand in every observer's law (E1). With it, not even his time–time equation for empty space holds outside the round content, whatever the rulers. The burden is on the premise.
>
> **The observation that could decide.** As for [`fixed_number_excludes_empty_time_time`](../General/FieldEquationsCompared.md#fixed_number_excludes_empty_time_time): the holding acceleration that holds an observer on a platform at places of different clock rate, set beside that observer's law with 𝓜/f and with the one fixed number; and the redshift 1/f − 1 of light from any place, against the clock rate that the distribution gives.
>
> **What it does not show.** As the Lean file states it: the step from the fixed-number law on the balls to G3 is the case's reading, not a statement of the file; only the time–time component of his equation is used; nothing inside the content (s ≤ r₀); `round_radial_identity` (LO-3) is not written.
>
> **How to calculate with it.**
>
> ```
> INPUT  r0 >= 0; any Y(s) > 0 and F(s) > 0 on s > r0; m = G M / C^2, m != 0
> the one fixed number:  s^2 Y F' = m F         # in the case's readings
> Lap_h f     = m^2 F / s^4
> |df|_h^2    = (m F / s^2)^2
> Lap_h ln f  = Lap_h f / f - |df|_h^2 / f^2 = 0        # the hypothesis of the general theorem, met
> R_00        = C^2 f Lap_h f = C^2 m^2 f^2 / s^4       # not zero, for every Y
> ```
