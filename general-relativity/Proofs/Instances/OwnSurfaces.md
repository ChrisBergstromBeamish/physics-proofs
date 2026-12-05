# Physics proofs for `OwnSurfaces.lean`, an instance of the general results of [`CausalBoundary.lean`](../General/CausalBoundary.md) and [`Merge.lean`](../General/Merge.md)

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/OwnSurfaces.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean)

One section per Lean proof, under the Lean proof's own name.

---

## `round_own_surface_D_inside`

The author (3 December 2026), on the lines "A condition on a finite value of the f · dr integral between the observer and the place does give your cases": "This statement is true."

Lean proof: [line 228](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L228)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** One round arrangement in which every part is still, with all its energy inside the sphere of area radius R_s, for every R_s with L < R_s ≤ 5L/4, L = 2G𝓜/C² (the setting's length); every statement is made at places outside the content (r ≥ R_s), where the amount inside each surface of equal clock rate is the whole amount 𝓜 (`doc8\derive\OWN_BOUNDARY.md`, its section "WORKED EXAMPLE · an instance of the general results above", E0 to E7). That such an arrangement exists with a positive clock rate at every place inside is not yet understood (Document 6, NU-7; CHECK-OWNB K9): every statement uses the exterior only. Places: the area radius r, a real number; the area radius of the surface of equal clock rate through r is R = r. Its data, each a DEFINITION of the case: the clock rate f(r) = √(1 − L/r) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L97)) and the holding acceleration read on the platform at r, ā = C²·f′(r) ([`roundAbar`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L102)); law (T) on the sphere, ā·r² = G·𝓜/f, holds for them ([`round_law_T`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L154), calculus). The Lean does not state that this f is the only solution with f → 1 at infinite distance (LO-14). There is no difference between inside and outside L: here L is the unit of length, f > 0 exactly where r > L is a value of the formula, and nothing is confined to a region named by L. The named places (E1): D at 4L/3 (f = 1/2); the observer at φL, φ = (1 + √5)/2 (f = (√5 − 1)/2 = 1/φ); B at 2L (f = √2/2); the sender x₀ at 5L/4 (f = √5/5). A, the observer at infinite distance, is no place of the case's places: it enters through A3.2 with f_A = 1 (DEFINITION of A's units).
>
> **Instance of** `own_length_surface_of_every_observer` (`Proofs/General/CausalBoundary.lean`), its conjuncts (ii) and (iii), with the observer and the surface at the same place, D at 4L/3: Lean [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678); [the physics proof](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: `doc8\derive\OWN_BOUNDARY.md`, G1; Document 6, 3.6 (b). The case's derivation: `OWN_BOUNDARY.md`, E3. The general theorem is GENERAL (its docstring, G3); this theorem applies it to the case and proves no physical step.
>
> **What it proves.** For every setting and every moment T: D lies inside its own surface, R = 4L/3 ≤ Λ_D, with Λ_D = 2G·(𝓜/f_D)/C² the length of the amount D reads inside; and 2ā·R/C² = 3/2 there.
>
> **What is under test.** None of Einstein's objects (his test, his one fixed number, a solution of his equations); the Lean names none. It bears on the premise named below.
>
> **Symbols.** S, the setting (G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C²), of the type `Setting` the general theorem is stated with; T, a moment; f(r), ā(r) as in the case; Λ(m) = 2G·m/C² ([`lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L138)); f_D = f(4L/3), Λ_D = Λ(𝓜/f_D).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (𝓜 the complete amount, A3.1) |
> | G2 | T, any moment | `T` | mathematics |
> | G3 | f(r) = √(1 − L/r), ā(r) = C²·(L/r²)/(2√(1 − L/r)) | `roundClock`, `roundAbar` | DEFINITION of the case |
>
> The hypotheses of the general theorem discharged here: R = 4L/3 > 0 (mathematics); f(4L/3) = 1/2 > 0 (an observer can be on a platform at that place); 𝓜_inside = 𝓜 > 0 (the setting); law (T) on the sphere, ā·R² = G·𝓜/f (DERIVED in `LAW_DERIVATION.md` D0-S from H-P, HINT, and the law at infinite distance, OBSERVED; met by the case). The amount D reads, 𝓜/f_D, is A3.2 with A3.3 (DEFINITION). No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The places:* L > 0 ([`round_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L108)), L < 4L/3 ([`round_places`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L208)), so f(4L/3) > 0 ([`round_clock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L122)); and f(4L/3) = √(1 − 3/4) = 1/2 ([`round_clock_D`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L167)); arithmetic.
> 2. *The length:* Λ(𝓜/y) = L/y ([`round_lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L113)), so Λ_x/R = (L/(1/2))/(4L/3) = 3/2 at x = 4L/3; arithmetic.
> 3. *Conjunct (ii):* [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678) (ii) ([the physics proof](../General/CausalBoundary.md#own_length_surface_of_every_observer)), with x = 4L/3, ā = ā(4L/3), f_x > 0 (step 1) and law (T) met by the case ([`round_law_T`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L154), calculus), gives Λ_x/R = 2ā·R/C². With step 2: 2ā·R/C² = 3/2.
> 4. *Conjunct (iii):* the same theorem's (iii), with 𝓜 > 0 and p = x = 4L/3 (the observer and the surface at the same place, so the integral of f · dr between them is zero): R ≤ Λ_P ⟺ ln f_P − ln f_x ≤ ln(Λ_x/R). The left side is 0 and the right side ln(3/2) ≥ 0, so R ≤ Λ_D.
>
> **Result.** For every setting and every moment T: &nbsp; 4L/3 ≤ Λ(𝓜/f(4L/3)) &nbsp; and &nbsp; 2·ā(4L/3)·(4L/3)/C² = 3/2. ∎
>
> **What it means.** The observer on the platform at 4L/3 lies inside its own surface: the length of the amount it reads inside reaches beyond its own area radius. Its own surface lies at 2L (`round_surfaces_D_B_disjoint`, below), while A's surface, R = L, has no place outside the content.
>
> **The premise of general relativity this touches.** The same surface for every observer on a platform, and the step by which general relativity merges the observers' different surfaces into one (`OWN_BOUNDARY.md`, G1 and G2). Here each observer has its own, at a finite value of the integral of f · dr between the observer and the surface. Reading the surface as the observer's causal boundary is the author's HINT; the general theorem does not make that reading, and neither does this instance. The burden is on the premise.
>
> **The observation that could decide.** As `OWN_BOUNDARY.md`, G2.5, item 3 names it: no observation of what an observer receives separates the same surface for all from each observer's own, since everything an observer receives from a place is the sender's own reading times a power of the share f_x/f_P, and nothing in it has a feature on the observer's own surface. Under the author's definition of 19 and 20 November (the edge of what the observer observes), the observation on file is the registration edge (`doc6\derive\BOUNDARY_DERIVATION.md`, Q6). Under the definition of 3 December, what would have to be computed is a quantity of the calculation done in the observer's own units that has a value at every place except on its own surface; none on file lacks a value there.
>
> **What it does not show.** The reading of the surface as a causal boundary (HINT, not made); the inside of the content; that f = √(1 − L/r) is the only solution with f → 1 at infinite distance (LO-14).
>
> **How to calculate with it.**
>
> ```
> INPUT  L = 2 G M / C^2; the place of the observer r_P > L, with the surface through the same place
> f(r)        := sqrt(1 - L/r)
> Lambda_P    := L / f(r_P)                    # the length of the amount M / f(r_P), 2 G (M/f)/C^2
> 2 abar R/C^2 := L / (r_P f(r_P))              # with law (T) on the sphere, R = r_P
> the observer lies inside its own surface   exactly when   r_P <= Lambda_P   (2 abar R / C^2 >= 1)
> ```

---

## `round_own_surface_B_outside`

Lean proof: [line 253](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L253)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement, its energy inside R_s with L < R_s ≤ 5L/4, at places outside the content; f(r) = √(1 − L/r) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L97)), ā = C²·f′(r) ([`roundAbar`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L102)); the observer B at 2L, f = √2/2. There is no difference between inside and outside L.
>
> **Instance of** `own_length_surface_of_every_observer` (`Proofs/General/CausalBoundary.lean`), its conjuncts (ii) and (iii), with the observer and the surface at the same place, B at 2L: Lean [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678); [the physics proof](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: `OWN_BOUNDARY.md`, G1; Document 6, 3.6 (b). The case's derivation: `OWN_BOUNDARY.md`, E3.
>
> **What it proves.** For every setting and every moment T: B lies outside its own surface, R = 2L is not ≤ Λ_B; and 2ā·R/C² = √2/2 there.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** As in the first section; f_B = f(2L), Λ_B = Λ(𝓜/f_B).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (A3.1) |
> | G2 | T, any moment | `T` | mathematics |
> | G3 | f and ā of the case | `roundClock`, `roundAbar` | DEFINITION of the case |
>
> The hypotheses of the general theorem discharged here: R = 2L > 0; f(2L) = √2/2 > 0; 𝓜_inside = 𝓜 > 0; law (T) on the sphere (DERIVED in `LAW_DERIVATION.md` D0-S from H-P, HINT, and the law at infinite distance, OBSERVED; met by the case). No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The place:* L < 2L ([`round_places`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L208)), f(2L) > 0 ([`round_clock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L122)) and f(2L) = √(1 − 1/2) = √2/2 ([`round_clock_B`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L174)); arithmetic.
> 2. *The length:* Λ(𝓜/y) = L/y ([`round_lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L113)), so Λ_x/R = (L/(√2/2))/(2L) = √2/2 at x = 2L (arithmetic, with √2² = 2).
> 3. *Conjunct (ii):* [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678) (ii) ([the physics proof](../General/CausalBoundary.md#own_length_surface_of_every_observer)), with x = 2L, ā(2L), f > 0 and law (T) met by the case ([`round_law_T`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L154)): Λ_x/R = 2ā·R/C² = √2/2.
> 4. *Conjunct (iii):* with 𝓜 > 0 and p = x = 2L: R ≤ Λ_P ⟺ 0 ≤ ln(Λ_x/R) = ln(√2/2). Since √2/2 < 1, ln(√2/2) < 0, so R ≤ Λ_B does not hold.
>
> **Result.** For every setting and every moment T: &nbsp; not (2L ≤ Λ(𝓜/f(2L))) &nbsp; and &nbsp; 2·ā(2L)·(2L)/C² = √2/2. ∎
>
> **What it means.** The observer on the platform at 2L lies outside its own surface, which lies at √2·L (`round_surfaces_D_B_disjoint`, below). Beside the section above: D, deeper, lies inside its own surface; B, higher, lies outside its own.
>
> **The premise of general relativity this touches.** As in the first section: the same surface for every observer on a platform, and the step that merges the observers' surfaces into one. Here B's own surface and D's differ. The burden is on the premise.
>
> **The observation that could decide.** As in the first section (`OWN_BOUNDARY.md`, G2.5, item 3).
>
> **What it does not show.** As in the first section.
>
> **How to calculate with it.**
>
> ```
> INPUT  as in round_own_surface_D_inside, at r_P = 2L
> f(2L) = sqrt(2)/2;   Lambda_B = L / f(2L) = sqrt(2) L;   2 abar R / C^2 = sqrt(2)/2 < 1
> 2L <= Lambda_B  does not hold: B lies outside its own surface
> ```

---

## `round_own_surface_on`

Lean proof: [line 285](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L285)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement, at places outside the content; f(r) = √(1 − L/r) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L97)), ā = C²·f′(r) ([`roundAbar`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L102)); the observer at φL, φ = (1 + √5)/2, with f = (√5 − 1)/2 = 1/φ. There is no difference between inside and outside L.
>
> **Instance of** `own_length_surface_equality` (`Proofs/General/CausalBoundary.lean`), its first and second conjuncts, with the observer and the surface at the same place: Lean [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823). Its physics proof: the page of `CausalBoundary.lean` has no section of its own for this step; it is the equality case of conjunct (iii) of [`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: `OWN_BOUNDARY.md`, G1 (item 4); Document 6, 3.6 (b). The case's derivation: `OWN_BOUNDARY.md`, E3.
>
> **What it proves.** For every setting and every moment T: the observer at φL lies on its own surface, R = φL = Λ; and 2ā·R/C² = 1 there.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** As in the first section; φ = (1 + √5)/2; f_φ = f(φL).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (A3.1) |
> | G2 | T, any moment | `T` | mathematics |
> | G3 | f and ā of the case | `roundClock`, `roundAbar` | DEFINITION of the case |
>
> The hypotheses of the general theorem discharged here: R = φL > 0 (mathematics); f(φL) = (√5 − 1)/2 > 0 (mathematics); law (T) on the sphere in the observer's own reading, ā·R² = G·(𝓜/f) (DERIVED in `LAW_DERIVATION.md` D0-S from H-P, HINT, and D12, OBSERVED; met by the case). The amount the observer reads, 𝓜/f, is A3.2 with A3.3 (DEFINITION). No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The place:* L < φL ([`round_places`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L208)), so f(φL) > 0 ([`round_clock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L122)); and 1 − 1/φ = ((√5 − 1)/2)², so f(φL) = (√5 − 1)/2 ([`round_clock_phi`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L183)); arithmetic.
> 2. *The first conjunct:* [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823), with R = φL and p at φL: R = Λ_P ⟺ 2G·(𝓜/f_P)/(C²R) = 1. With L = 2G𝓜/C², the left side of the second equation is L/(f_φ·φL) = 1/(f_φ·φ), and f_φ·φ = ((√5 − 1)/2)·((√5 + 1)/2) = 1: so φL = Λ (arithmetic).
> 3. *The second conjunct:* law (T) on the sphere, ā·R² = G·𝓜/f ([`round_law_T`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L154)), is ā·R² = G·(𝓜/f_P) in the observer's own reading; the theorem's second conjunct gives R = Λ_P ⟺ 2ā·R/C² = 1, and step 2 gives 2ā·R/C² = 1.
>
> **Result.** For every setting and every moment T: &nbsp; φL = Λ(𝓜/f(φL)) &nbsp; and &nbsp; 2·ā(φL)·(φL)/C² = 1. ∎
>
> **What it means.** The observer on the platform at φL lies on its own surface: there the observer's own law, written with the amount it reads, gives 2G·m_P/(C²R) = 2ā_P·R/C² = 1. Deeper observers outside the content lie inside their own surfaces, higher ones outside (with the two sections above: 2ā·R/C² = L/(r·f) ≥ 1 exactly when r ≤ φL, `OWN_BOUNDARY.md`, E3). The number φ is produced by the mathematics.
>
> **The premise of general relativity this touches.** As in the first section: the same surface for every observer on a platform. The burden is on the premise.
>
> **The observation that could decide.** As in the first section (`OWN_BOUNDARY.md`, G2.5, item 3).
>
> **What it does not show.** As in the first section; and the general theorem places nothing where a clock rate reaches zero.
>
> **How to calculate with it.**
>
> ```
> INPUT  L; phi = (1 + sqrt 5)/2
> f(phi L)  = (sqrt 5 - 1)/2 = 1/phi
> Lambda    = L / f(phi L) = phi L          # the observer lies on its own surface
> 2 abar R / C^2 = L / (phi L f(phi L)) = 1
> ```

---

## `round_B_on_D_surface`

Lean proof: [line 321](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L321)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement, at places outside the content; f(r) = √(1 − L/r) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L97)); the observer D at p = 4L/3 (f = 1/2) and the surface through B at x = 2L, R = 2L (f = √2/2). There is no difference between inside and outside L.
>
> **Instance of** `own_length_surface_equality` (`Proofs/General/CausalBoundary.lean`), its first and third conjuncts: Lean [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823); its physics proof: the equality case of conjunct (iii) of [`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer) (no section of its own on that page). General derivation: `OWN_BOUNDARY.md`, G1; Document 6, 3.6 (b). The case's derivation: `OWN_BOUNDARY.md`, E4.
>
> **What it proves.** For every setting and every moment T: B lies on D's own surface, 2L = Λ_D; in the log form, ln f_D − ln f_B = ln(Λ_B/R); and ln f_B − ln f_D = ½·ln 2.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** As in the first section; f_D = f(4L/3), f_B = f(2L); Λ_D = Λ(𝓜/f_D), Λ_B = Λ(𝓜/f_B).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (A3.1) |
> | G2 | T, any moment | `T` | mathematics |
> | G3 | f of the case | `roundClock` | DEFINITION of the case |
>
> The hypotheses of the general theorem discharged here: R = 2L > 0; f(4L/3) = 1/2 > 0 and f(2L) = √2/2 > 0; 𝓜_inside = 𝓜 > 0. The amounts read are A3.2 with A3.3 (DEFINITION). No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The places:* f(4L/3) = 1/2 and f(2L) = √2/2, both positive ([`round_clock_D`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L167), [`round_clock_B`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L174), [`round_clock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L122)).
> 2. *The first conjunct:* [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823), with R = 2L and p = 4L/3: R = Λ_P ⟺ 2G·(𝓜/f_D)/(C²·2L) = 1. With L = 2G𝓜/C², that is L/((1/2)·2L) = 1: so 2L = Λ_D (arithmetic).
> 3. *The log form:* the theorem's third conjunct, with 𝓜 > 0 and x = 2L (f_x > 0): R = Λ_P ⟺ ln f_P − ln f_x = ln(Λ_x/R). Step 2 gives the left side, so ln f_D − ln f_B = ln(Λ_B/(2L)).
> 4. *The difference of the logarithms:* ln(√2/2) − ln(1/2) = ln((√2/2)/(1/2)) = ln √2 = ½·ln 2 (arithmetic).
>
> **Result.** For every setting and every moment T: &nbsp; 2L = Λ(𝓜/f(4L/3)); &nbsp; ln f(4L/3) − ln f(2L) = ln(Λ(𝓜/f(2L))/(2L)); &nbsp; ln f(2L) − ln f(4L/3) = (ln 2)/2. ∎
>
> **What it means.** The surface through B is D's own surface. The docstring reads ln f_B − ln f_D as the integral of f · dr from D to B over C² (E4); that reading is conjunct (7) of [`length_between_observers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L213) for every path from D to B with the clock step ([the physics proof](../General/CausalBoundary.md#length_between_observers)), not a conjunct here. In the log form, B lies on D's surface because the integral between D and B, ½·ln 2 over C², is exactly the shift that carries D's condition to B's place.
>
> **The premise of general relativity this touches.** As in the first section: the same surface for every observer on a platform. Here the surface through B belongs to D and not to B. The burden is on the premise.
>
> **The observation that could decide.** As in the first section (`OWN_BOUNDARY.md`, G2.5, item 3).
>
> **What it does not show.** The reading of ln f_B − ln f_D as the integral of f · dr along a path (not a conjunct here); as in the first section.
>
> **How to calculate with it.**
>
> ```
> INPUT  the observer D at 4L/3 and the surface through B at R = 2L
> Lambda_D = L / f(4L/3) = 2L = R                  # B lies on D's own surface
> ln f_D - ln f_B = ln(Lambda_B / R) = ln(sqrt(2)/2)
> ln f_B - ln f_D = (ln 2)/2
> ```

---

## `round_surfaces_D_B_disjoint`

The author (3 December 2026), asked whether observers on platforms at different depths have different causal boundaries: "They do." And: "The general rule is that if a net force is required to move from one frame of reference to another, then they have different event horizons."

Lean proof: [line 353](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L353)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement, at places outside the content; f(r) = √(1 − L/r) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L97)); the observers D at 4L/3 (f = 1/2) and B at 2L (f = √2/2), whose clock rates differ, so the integral of f · dr between them is not zero. There is no difference between inside and outside L.
>
> **Instance of** `own_length_surface_of_every_observer` (`Proofs/General/CausalBoundary.lean`), its conjunct (iv), the second part, read the other way: Lean [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678); [the physics proof](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: `OWN_BOUNDARY.md`, G1 (item 4); Document 6, 3.6 (b). The case's derivation: `OWN_BOUNDARY.md`, E4.
>
> **What it proves.** For every setting and every moment T: Λ_D = 2L; Λ_B = √2·L; and for every area radius R > 0, R is not both Λ_D and Λ_B: the own surfaces of D and B share no place.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** As in the first section.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (A3.1) |
> | G2 | T, any moment; R > 0, every area radius | `T`, `R`, the statement's `0 < R` | mathematics |
> | G3 | f of the case | `roundClock` | DEFINITION of the case |
>
> The hypotheses of the general theorem discharged here: R > 0 (every one); 𝓜_inside = 𝓜 ≠ 0 (the setting); the values of the clock rate. No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The two lengths:* Λ(𝓜/y) = L/y ([`round_lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L113)) with f(4L/3) = 1/2 ([`round_clock_D`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L167)) and f(2L) = √2/2 ([`round_clock_B`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L174)): Λ_D = 2L, Λ_B = L/(√2/2) = √2·L (arithmetic).
> 2. *No shared place:* [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678) (iv), second part ([the physics proof](../General/CausalBoundary.md#own_length_surface_of_every_observer)), with 𝓜 ≠ 0: if R = Λ_D and R = Λ_B, then f(4L/3) = f(2L). That would be 1/2 = √2/2, which is false (√2² = 2). So no R > 0 is both.
>
> **Result.** For every setting and every moment T: &nbsp; Λ(𝓜/f(4L/3)) = 2L; &nbsp; Λ(𝓜/f(2L)) = √2·L; &nbsp; for every R > 0, not (R = Λ(𝓜/f(4L/3)) and R = Λ(𝓜/f(2L))). ∎
>
> **What it means.** D and B, between whom a net force is needed (their clock rates differ), have own surfaces with no place in common: 2L and √2·L. That is the general statement, observers between whom the integral of f · dr is not zero share no surface, met in this case.
>
> **The premise of general relativity this touches.** One causal boundary shared by every observer on a platform: the step that merges the observers' surfaces into one (`OWN_BOUNDARY.md`, G1 and G2; the module text). Here D's and B's own surfaces are different spheres. Reading them as causal boundaries is the author's HINT, not made in the theorem. The burden is on the premise.
>
> **The observation that could decide.** As in the first section (`OWN_BOUNDARY.md`, G2.5, item 3).
>
> **What it does not show.** As in the first section.
>
> **How to calculate with it.**
>
> ```
> INPUT  observers on platforms at r_1 and r_2 outside the content
> Lambda_1 := L / f(r_1);   Lambda_2 := L / f(r_2)
> f(r_1) differs from f(r_2)   gives   Lambda_1 differs from Lambda_2: no shared surface
> here: Lambda_D = 2L, Lambda_B = sqrt(2) L
> ```

---

## `round_merge`

The author (25 November 2026), on the line "a single boundary for all frames, which is general relativity's premise,": "This is true ONLY if you don't need to accelerate to go from rest from one frame to another frame."

The author (3 December 2026): "N=1 ONLY in the special case at infinity or where there is a path of f dot dr where the integral is zero"

Lean proof: [line 404](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L404)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement, at places outside the content; f(r) = √(1 − L/r) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L97)). The observers: those on the platforms at every place r > L ([`RoundObserver`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L373)), each with the clock rate f(r) ([`roundObsClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L376)); named among them D at 4L/3 (f = 1/2) and B at 2L (f = √2/2). There is no difference between inside and outside L: r > L is where the formula is positive, and L is a value here, not a region.
>
> **Instance of** `merge_of_own_surfaces` (`Proofs/General/Merge.lean`), its (M1), (M3) and (M4): Lean [`merge_of_own_surfaces`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L149); [the physics proof](../General/Merge.md#merge_of_own_surfaces). General derivation: `doc8\derive\OWN_BOUNDARY.md`, G2 (MERGE), as corrected by `reviews\CHECK-OWNB.md` (K2: every exponent j). The case's derivation: `OWN_BOUNDARY.md`, E5, as corrected by CHECK-OWNB K2.
>
> **What it proves.** For every setting and every moment T:
> - the length factors of form (a) of the merge, φ = 1/f: 1/f_D = 2 and 1/f_B = √2;
> - (M1), the merge's form (a): with one observer's unit laid over the radius (R/f), the condition of D and the condition of B are each R ≤ L, A's surface, for every R > 0;
> - (M3), with A3.3's amount and the bridge's lengths: D and B do not have the same condition for every amount inside and every area radius; and neither D nor B has A's condition R ≤ 2G·𝓜_in/C² for every amount inside and every area radius;
> - (M4), the price of form (a): for every exponent j of the holding acceleration, with law (T) on the surface (ā·R² = G·𝓜_in/f_x, f_x > 0, 𝓜_in > 0), the law D writes holds G_D exactly when G_D = G·2^(2−j), the law B writes holds G_B exactly when G_B = G·(√2)^(2−j), and for every j ≠ 2 neither is G.
>
> **What is under test.** None of Einstein's objects is tested by this statement: the general theorem tests his one fixed number only through its (M5), which this instance does not state. The merge of the observers' surfaces into one is not among his objects, and no printed line of the exhibits calls R = 2G·𝓜/C² every observer's boundary (CHECK-OWNB K1): it is the premise touched, below.
>
> **Symbols.** As in the first section; 𝓜_in (`Min`), an amount inside a surface, in A's units; R, an area radius; f_x, the clock rate of the observers on that surface; ā, their holding acceleration; j, the exponent with which the holding acceleration takes the length factor φ (φ^(−j)); G_D, G_B, the constants in the laws D and B write under form (a).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (A3.1) |
> | G2 | T, any moment | `T` | mathematics |
> | G3 | the observers on platforms at every r > L, with clock rates f(r) | `RoundObserver`, `roundObsClock` | DEFINITION of the case |
> | G4 | in (M1): R > 0 | the statement's `0 < R` | mathematics |
> | G5 | in (M4): f_x > 0, 𝓜_in > 0, and law (T) on the surface, ā·R² = G·𝓜_in/f_x | `0 < fx`, `0 < Min`, `abar * R ^ 2 = S.G * Min / fx` | law (T): DERIVED in `LAW_DERIVATION.md` D0-S from H-P (HINT) and the law at infinite distance (OBSERVED); a hypothesis of the statement for every surface, as in the general theorem |
> | G6 | in (M4): the holding acceleration brought into the observer's account as ā·f_x/(f_i·φ^j) | the left side of the (M4) equivalence | A3.2 for its work per unit rest amount; the factor φ^(−j), a HYPOTHESIS quantified over every real j (how an acceleration enters an account whose lengths take a factor is not derived) |
> | — | A3.3's amount (α = 1/f, DEFINITION) and the bridge's lengths (φ = 1: the bridge's B6, DEFINITION) in (M3) | the general theorem's (M3) | DEFINITION |
>
> The hypotheses of the general theorem discharged here: 0 < f at every observer of the index set; the factors φ > 0 (2 and √2). No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The index set:* every r > L, with f(r) > 0 ([`round_clock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L122)): the hypothesis `hpos` of [`merge_of_own_surfaces`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L149) ([the physics proof](../General/Merge.md#merge_of_own_surfaces)). D and B are members (L < 4L/3 and L < 2L, [`round_places`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L208)).
> 2. *The factors:* 1/f_D = 1/(1/2) = 2 and 1/f_B = 1/(√2/2) = √2 ([`round_clock_D`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L167), [`round_clock_B`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L174); arithmetic).
> 3. *(M1) at D and at B:* the general theorem's (M1) with the amount 𝓜: R/f ≤ Λ(𝓜/f) ⟺ R ≤ Λ(𝓜), and Λ(𝓜) = L ([`round_lengthOf_M`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L117)): so the condition is R ≤ L for each.
> 4. *(M3):* the general theorem's (M3) gives "the same condition for every amount and radius ⟺ f_D = f_B" and "A's condition ⟺ f = 1". The clock rates of the case: f_D = 1/2 differs from f_B = √2/2, f_D ≠ 1 and f_B ≠ 1 (arithmetic, with √2² = 2). So none of the three conditions holds.
> 5. *(M4):* the general theorem's (M4) with φ = 2 at D and φ = √2 at B, and G5, G6: the law holds G_i exactly when G_i = G·φ^(2−j); and for j ≠ 2, G·φ^(2−j) = G exactly when φ = 1. Since 2 ≠ 1 and √2 ≠ 1, for every j ≠ 2, G·2^(2−j) ≠ G and G·(√2)^(2−j) ≠ G.
>
> **Result.** For every setting and every moment T: &nbsp; 1/f(4L/3) = 2; 1/f(2L) = √2; for every R > 0, (R/f(4L/3) ≤ Λ(𝓜/f(4L/3)) ⟺ R ≤ L) and (R/f(2L) ≤ Λ(𝓜/f(2L)) ⟺ R ≤ L); not (for every 𝓜_in > 0 and R > 0, R ≤ Λ(𝓜_in/f(4L/3)) ⟺ R ≤ Λ(𝓜_in/f(2L))); not (for every 𝓜_in > 0 and R > 0, R ≤ Λ(𝓜_in/f(4L/3)) ⟺ R ≤ Λ(𝓜_in)); not (for every 𝓜_in > 0 and R > 0, R ≤ Λ(𝓜_in/f(2L)) ⟺ R ≤ Λ(𝓜_in)); and for every f_x, ā, R, 𝓜_in, G_D, j with G5: ((ā·f_x/(f(4L/3)·2^j))·(2R)² = G_D·(𝓜_in/f(4L/3)) ⟺ G_D = G·2^(2−j)) and (j ≠ 2 ⟹ G·2^(2−j) ≠ G); and the same at B with √2 in the place of 2. ∎
>
> **What it means.** Under the merge (one observer's unit laid over the radius) every observer of the case gets r = L, A's surface, which no place outside the content meets (R_s > L): (M1)'s R ≤ L is a condition on the area radius, and no condition here is placed where a clock rate reaches zero. With A3.3's amount and the bridge's lengths, D and B, between whom a net force is needed, do not have one condition, and neither has A's (M3). Form (a) of the merge costs the one G: in the laws D and B write, G·2^(2−j) and G·(√2)^(2−j), for every j ≠ 2 (M4).
>
> **The premise of general relativity this touches.** One causal boundary shared by every observer: the step that merges the observers' own surfaces into one (the module text; `OWN_BOUNDARY.md`, G2.3). By the general theorem's (M2) the merge is exactly the statement that every observer brings the amount and the length into its account with the same factor; here (M3) shows that D and B, with A3.3 and the bridge, do not share a condition, and (M4) what form (a) costs in the law each writes. The burden is on the premise.
>
> **The observation that could decide.** As `OWN_BOUNDARY.md`, G2.5 names it. (1) For form (b) of the step (the one fixed number in each observer's law): the holding acceleration of observers on platforms at places of different clock rate, with the area radius of their surface of equal clock rate; law (T) gives ā·R² = G·𝓜_inside/f, the one fixed number ā·R² = G·𝓜_inside; in the worked example ā·R²/(G𝓜) = 2 at D and √2 at B. This tests the one fixed number of the printed derivation, not the textbook solution, whose observers on platforms hold 𝓜/f. (2) For form (a): the constant in the law an observer writes for a surface of equal clock rate away from its own place, with the readings there brought into its account: G under A3.3 with the bridge's lengths, G·φ^(2−j) under form (a). How a laboratory reads G from its own apparatus is not yet derived (Document 6, NU-9), so this observation is named but its computation for a given apparatus is not on file.
>
> **What it does not show.** The general theorem's (M2) and (M5) for the case (not stated here); the reading of the surfaces as causal boundaries (the author's HINT, P11); observers in motion (P12, UNTRACED, is not used: every observer here is on a platform).
>
> **How to calculate with it.**
>
> ```
> INPUT  observers on platforms at r > L; f(r) = sqrt(1 - L/r); an exponent j
> phi_i      := 1 / f(r_i)                          # form (a): one observer's unit over the radius
> (M1)  R / f(r_i) <= Lambda(M / f(r_i))   exactly when   R <= L      # A's surface, for every i
> (M3)  same condition for i and k   exactly when   f(r_i) = f(r_k)
>       A's condition for i          exactly when   f(r_i) = 1
> (M4)  G_i = G * phi_i^(2 - j);   for j not 2:  G_i = G exactly when phi_i = 1
> here: phi_D = 2, phi_B = sqrt(2)
> ```

---

## `round_chain`

Lean proof: [line 474](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L474)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement, at places outside the content; f(r) = √(1 − L/r) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L97)); the sender x₀ at 5L/4 (f = √5/5); the observers on platforms at D (4L/3, f = 1/2), at φL (f = (√5 − 1)/2) and at B (2L, f = √2/2); A, the observer at infinite distance, with f_A = 1 (A3.2, DEFINITION of A's units), no place of the case's places. That a ray joins the named places is a hypothesis of the case (CHECK-OWNB K9); the readings need no path. There is no difference between inside and outside L.
>
> **Instance of** `registration_edge_of_every_observer` (`Proofs/General/CausalBoundary.lean`), its conjunct (E₀): Lean [`registration_edge_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L386); [the physics proof](../General/CausalBoundary.md#registration_edge_of_every_observer). General derivation: `OWN_BOUNDARY.md`, G5 (a), with CHECK-OWNB K8 and REV-DOC8 F5. The case's derivation: `OWN_BOUNDARY.md`, E7.
>
> **What it proves.** For every setting, every moment T, every ε and E_cap with 0 < ε ≤ E_cap, and every own energy E₀ > 0 of a quantum sent from x₀:
> - the shares f_x/f_P: 2/√5 at D, (5 + √5)/10 at φL, √10/5 at B; and f_x/1 = √5/5 (the case's arithmetic only, with A's f_A = 1);
> - registration: the quantum registers at D exactly when ln(√5/2) ≤ ln(E₀/ε); at φL exactly when ln((5 − √5)/2) ≤ ln(E₀/ε); at B exactly when ln(√10/2) ≤ ln(E₀/ε);
> - B's edge is D's moved by the integral of f · dr between them: the quantum registers at B exactly when ln(√5/2) ≤ ln(E₀/ε) + ln(√2/2).
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** ε, Granularity's smallest transition; E_cap, the energy of the largest own amount of energy of a quantum (𝓜_max·C², a defined symbol); E₀, the quantum's own energy where it is sent; f_x = f(5L/4); the reading of the quantum at P, E₀·f_x/f_P, and its share f_x/f_P.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (A3.1) |
> | G2 | T, any moment | `T` | mathematics |
> | G3 | 0 < ε ≤ E_cap | `hε`, `hcap` | ε: Granularity's smallest transition, OBSERVED as the anchor (Planck's constant); E_cap = 𝓜_max·C², 𝓜_max a defined symbol (DEFINITION); they stay hypotheses of the statement, as in the general theorem |
> | G4 | E₀ > 0 | `hE₀` | mathematics |
> | — | The registration statement: a quantum registers at an observer exactly when its energy in that observer's units is at least ε | the general theorem's `ε ≤ E₀ * f_x / f_P` | HINT (on the law list), as the general theorem labels it |
> | — | The share f_x/f_P of what the observer receives from x | the general theorem's (E₀) | DERIVED: f·H the same along the ray (A3.1, A3.2; Document 6, 3.5 (iii)) |
>
> The hypotheses of the general theorem discharged here: the clock rates positive at x₀, D, φL and B. No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The places:* x₀, D, φL and B lie where r > L ([`round_places`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L208)), so their clock rates are positive ([`round_clock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L122)); their values are √5/5, 1/2, (√5 − 1)/2, √2/2 ([`round_clock_x0`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L198), [`round_clock_D`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L167), [`round_clock_phi`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L183), [`round_clock_B`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/OwnSurfaces.lean#L174)).
> 2. *Registration at each observer:* [`registration_edge_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L386) (E₀), first part ([the physics proof](../General/CausalBoundary.md#registration_edge_of_every_observer)), with G3, G4 and step 1, at p = q = the observer and x = x₀: ε ≤ E₀·f_x/f_P ⟺ ln(f_P/f_x) ≤ ln(E₀/ε).
> 3. *The ratios f_P/f_x* (arithmetic): at D, (1/2)/(√5/5) = √5/2; at φL, ((√5 − 1)/2)/(√5/5) = (5 − √5)/2; at B, (√2/2)/(√5/5) = √10/2 (√10 = √2·√5).
> 4. *B's edge from D's:* the same conjunct's second part, with p = D, q = B, x = x₀: ε ≤ E₀·f_x/f_B ⟺ ln(f_D/f_x) ≤ ln(E₀/ε) + ln(f_D/f_B), and f_D/f_B = (1/2)/(√2/2) = √2/2.
> 5. *The shares* (arithmetic): f_x/f_D = 2/√5, f_x/f_φ = (5 + √5)/10, f_x/f_B = √10/5, and f_x/1 = √5/5.
>
> **Result.** For every setting, every moment T, every ε, E_cap with G3 and every E₀ > 0: &nbsp; f(5L/4)/f(4L/3) = 2/√5; f(5L/4)/f(φL) = (5 + √5)/10; f(5L/4)/f(2L) = √10/5; f(5L/4)/1 = √5/5; (ε ≤ E₀·f(5L/4)/f(4L/3) ⟺ ln(√5/2) ≤ ln(E₀/ε)); (ε ≤ E₀·f(5L/4)/f(φL) ⟺ ln((5 − √5)/2) ≤ ln(E₀/ε)); (ε ≤ E₀·f(5L/4)/f(2L) ⟺ ln(√10/2) ≤ ln(E₀/ε)); (ε ≤ E₀·f(5L/4)/f(2L) ⟺ ln(√5/2) ≤ ln(E₀/ε) + ln(√2/2)). ∎
>
> **What it means.** A quantum of own energy E₀ sent from 5L/4 is read at D, at φL and at B at E₀ times the share f_x/f_P, and registers there exactly when E₀/ε is at least √5/2, (5 − √5)/2 and √10/2. The edge of one energy moves between observers by the integral of f · dr between them: B's condition is D's shifted by ln(f_D/f_B). Every reading on the way is finite and not zero.
>
> **The premise of general relativity this touches.** That the causal boundary is a surface that does not move with the observer, and that what lies beyond it sends nothing that passes it (`OWN_BOUNDARY.md`, G5). Here every edge is an observer's own, moved one for one by the integral of f · dr between observers, and the quantum passes each observer with a finite reading. The burden is on the premise.
>
> **The observation that could decide.** As `OWN_BOUNDARY.md`, G2.5, item 3 names it: under the author's definition of 19 and 20 November (the edge of what the observer observes), the observation on file is the registration edge (`doc6\derive\BOUNDARY_DERIVATION.md`, Q6): the deepest place from which each observer registers anything lies the same integral of f · dr, ln(E_cap/ε), below each.
>
> **What it does not show.** As the Lean file states it: at A, which is no place of the case's places, the share f_x/f_A = √5/5 with f_A = 1 is the case's arithmetic only, not an instance of (E₀) at a place (CHECK-OWNB K8); A's registration threshold (E₀/ε ≥ √5, E7) is not stated here. That a ray passes the named places is a hypothesis of the case; the readings need no path, and `free_path` is not applied here.
>
> **How to calculate with it.**
>
> ```
> INPUT  the sender at x (f_x); an observer on a platform at P (f_P); eps, E_cap with 0 < eps <= E_cap; E0 > 0
> reading at P      := E0 * f_x / f_P
> registers at P    exactly when   ln(f_P / f_x) <= ln(E0 / eps)
> at Q, from P's    exactly when   ln(f_P / f_x) <= ln(E0 / eps) + ln(f_P / f_Q)
> here: f_D/f_x = sqrt(5)/2,  f_phi/f_x = (5 - sqrt(5))/2,  f_B/f_x = sqrt(10)/2,  f_D/f_B = sqrt(2)/2
> ```
