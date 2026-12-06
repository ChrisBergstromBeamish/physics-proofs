# Physics proofs for `Instances/BeyondExamples.lean`, an instance of the general results of [`Beyond.lean`](../General/Beyond.md) (Lean: [`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129), [`time_without_bound_at_simple_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L379), [`two_places_one_value`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L212), [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142), [`residue_same_every_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L442)) and [`CausalBoundary.lean`](../General/CausalBoundary.md) (Lean: [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678), [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823))

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/BeyondExamples.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean)

One section per Lean theorem, under the theorem's own name, in the order of the Lean file. The file imports Mathlib and the general files `Proofs/General/CausalBoundary.lean` and `Proofs/General/Beyond.lean` only. Each theorem applies a general theorem to the case's data and discharges its hypotheses; its definitions are the case's functions, and its lemmas are calculus of the case's own functions (the clock rate of the example), each linked as a step of the section that uses it. No physical step is proved in this file. The general derivation: `doc10\derive\BEYOND_GENERAL.md`, sections 3 to 8, as corrected by its independent check `reviews\CHECK-BEYOND.md`; the examples are its section 10, the worked examples I and II of Document 11, *Beyond an Observer's Causal Boundary: the Calculation Through Intermediate Observers*.

Lengths are in units of the length L = 2G𝓜/C² (𝓜 the complete amount, in A's units), times in units of L/C; C is named and never given a value. There is no difference between inside and outside L: L is a unit of length here.

**The two examples.**
- Example I, the still shell: a round arrangement every part of which is still. It has no Z, so no hypothesis past Z is used.
- Example II (PROPOSED in the derivation, outside its brief's class): it waits for the author, and its sections are not on this page in this release.

The data of each case stand inside its block.

**Which of Einstein's objects they test:** none of his equations (the Lean file's own statement).

**Where these examples meet established physics: the bridge, then the extension.** The premise of general relativity the derivation names, as a premise (IMPORT, comparison side): that a body passing the surface general relativity takes as the same for every observer (here Z) is described in one description laid over both sides.
- *The bridge.* In Example I, which has no Z, A's time runs forward along B's whole path ([`shell_forward_time`](#shell_forward_time)).
- *The extension.* The observers' own surfaces of Example I stand where each observer's own law, written with the amount it reads, gives 2G·m_P/(C²R) = 1 ([`own_length_surface_equality`](../General/CausalBoundary.md#own_length_surface_equality)): observers whose clock rates differ do not share them (conjunct (iv) of [`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer)). The burden is on the premise of the same surface for every observer.

---

## `shell_A_no_own_surface`

Lean proof: [line 109](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L109)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example I, item I.2: a round arrangement every part of which is still, all the amount in a thin shell of area radius 3L/2. The amount inside the sphere of area radius R is 𝓜_in(R) = 0 for R < 3L/2 and 𝓜_in(R) = 𝓜 for R ≥ 3L/2 (the case's data, DEFINITION of the example; 𝓜 the complete amount, A3.1). There is no difference between inside and outside L.
>
> **Instance of** `own_length_surface_of_every_observer`, its conjunct (vi) (`Proofs/General/CausalBoundary.lean`). Lean [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678); [the physics proof](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: Document 6, 3.6 (b); the worked example as an instance of it: `doc10\derive\BEYOND_GENERAL.md`, section 10, Example I, item 2 (the derivation's T1.4 (ii)).
>
> **What it proves.** For every area radius R > 0: (a) R ≤ 2G𝓜_in(R)/C² does not hold; (b) R ≤ 2G(𝓜_in(R)/1)/C² does not hold: A, with clock rate 1 in A's units, has no own surface (I.2); (c) for every place p of an observer with f_P > 0, R/f_P ≤ 2G(𝓜_in(R)/f_P)/C² does not hold: with every observer's unit laid over the radius too, no observer's condition holds either.
>
> **What is under test.** None of Einstein's equations; the Lean names none. For A, with clock rate 1, the condition is R ≤ 2G𝓜_in/C².
>
> **Symbols.** S, the constants G, C and 𝓜 (`S : Setting`); L = 2G𝓜/C². 𝓜_in(R), the amount inside the sphere of area radius R (`Min`). lengthOf(m) = 2G·m/C² (definition [`lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L138)). f, the clock rate of the observer on a platform at each place, at the moment T; E, the space of places.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | 𝓜_in(R) = 0 for every R < 3L/2 | `hin` | the case's data (DEFINITION of the example) |
> | G3 | 𝓜_in(R) = 𝓜 for every R ≥ 3L/2 | `hout` | the case's data (DEFINITION of the example; 𝓜 the complete amount, A3.1) |
>
> f, T and E are any. There is no difference between inside and outside L.
>
> **The general theorem's hypotheses, discharged.** `hR` (every area radius R > 0); conjunct (vi)'s place with clock rate 1, applied with A's clock rate in A's units: the constant 1 on a space of its own, since A is no place of the case's space (CHECK-OWNB K8), entering through A3.2 (DEFINITION of A's units); and f_P > 0 for the observer p (`hp`, mathematics).
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L62): L = 2G𝓜/C² > 0 (the case's arithmetic, from G1).
> 2. Outside the shell (R ≥ 3L/2): 2G𝓜_in/C² = 2G𝓜/C² = L < 3L/2 ≤ R (G3). Inside it (R < 3L/2): 2G𝓜_in/C² = 0 < R (G2). So R ≤ 2G𝓜_in(R)/C² holds at no R > 0: (a). There is no difference between inside and outside L.
> 3. Conjunct (vi) of the general theorem, for the observer with clock rate 1: R ≤ lengthOf(𝓜_in/1) exactly when R ≤ 2G𝓜_in/C². With step 2: (b).
> 4. Conjunct (vi) for the observer at p with f_P > 0: R/f_P ≤ lengthOf(𝓜_in/f_P) exactly when R ≤ 2G𝓜_in/C². With step 2: (c).
>
> **Result.** For every R > 0: ¬(R ≤ 2G𝓜_in(R)/C²), ¬(R ≤ lengthOf(𝓜_in(R)/1)), and, for every p with f_P > 0, ¬(R/f_P ≤ lengthOf(𝓜_in(R)/f_P)). ∎
>
> **What it means.** In the still shell, 2G𝓜_in/C² stays below the area radius at every sphere: A has no own surface (I.2), and with every observer's unit laid over the radius too, no observer's condition holds.
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one causal boundary shared by every observer, stated as a premise at the surface R = 2G𝓜/C² (as [the general section](../General/CausalBoundary.md#own_length_surface_equality) names it).
> - *The bridge.* For A, with clock rate 1, the condition is R ≤ 2G𝓜_in/C², that premise's surface for the amount inside (conjunct (vi)). In the still shell it holds at no area radius, and the case has no Z: f² ≥ 1/3 at every place ([`shell_forward_time`](#shell_forward_time)).
> - *The extension.* With every observer's own unit laid over the radius too, the condition is the same for every observer with a positive clock rate, and it holds for none. The own surface of an observer whose area radius is read without that factor is the next section's.
>
> **What it does not show.** As the docstring says it: A is no place of the case's space; it enters as the constant 1 on a space of its own (CHECK-OWNB K8), through A3.2. The case's amounts are its data, a definition of the example. As the general statement says it: it places nothing where a clock rate reaches zero, and the reading of an own surface as the observer's causal boundary is the author's HINT, not made here.
>
> **How to calculate with it.**
>
> ```
> INPUT  the amount inside each sphere: M_in(R) = 0 for R < 3L/2, M_in(R) = M for R >= 3L/2   (the case's data)
>
> 2 G M_in(R) / C^2 = 0 < R             for R < 3L/2
> 2 G M_in(R) / C^2 = L < 3L/2 <= R     for R >= 3L/2
> R <= 2 G M_in(R) / C^2 at no R:  A has no own surface; with R/f_P against 2 G (M_in/f_P)/C^2, no observer's condition holds
> # there is no difference between inside and outside L: L is the unit of length
> ```

---

## `shell_P_own_surface`

Lean proof: [line 153](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L153)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example I, item I.3: P on a platform at the area radius 8L/5, outside the shell, with the case's clock rate f_P = √6/4; the surface of area radius R₁ = 2√6L/3, outside the shell, with the amount inside 𝓜_in = 𝓜, and an observer x on a platform on it with the case's clock rate f_x = √(1 − L/R₁). The clock rates are the case's: f² = 1 − L/r outside the shell (I.1: the clock step, DERIVED from A3.1 and A3.2; law (T) on each surface of equal clock rate, DERIVED from H-P, HINT, and the law at infinite distance, OBSERVED; the joined rulers, with the flat grid premise 4, HINT, L6, their hypotheses met by roundness; the equation in f² solved for this case, calculus of the case's own function: CHECK-BEYOND C14, not the SPECIFIC T1.4). There is no difference between inside and outside L.
>
> **Instance of** `own_length_surface_equality` and `own_length_surface_of_every_observer` (`Proofs/General/CausalBoundary.lean`), the equality case and conjunct (iii). Lean [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823), [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678); the physics proofs: [`own_length_surface_equality`](../General/CausalBoundary.md#own_length_surface_equality), [`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: Document 6, 3.6 (b); the worked example as an instance of it: `doc10\derive\BEYOND_GENERAL.md`, section 10, Example I, item 3.
>
> **What it proves.** (a) R₁ = Λ_P = 2G(𝓜/f_P)/C²: P's own surface is the sphere of area radius 2√6L/3; (b) there, by the equality case, ln f_P − ln f_x = ln(Λ_x/R₁), the finite value of the integral of f · dr between P and the surface; (c) by conjunct (iii) at the surface through P itself, 8L/5 ≤ Λ_P: P lies inside its own surface.
>
> **What is under test.** None of Einstein's equations; the Lean names none.
>
> **Symbols.** As in the section above; Λ_P = lengthOf(𝓜/f_P), P's own length for the amount inside; Λ_x = lengthOf(𝓜/f_x); p and x, the places of P and of the observer on the surface.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | f_P = √6/4 | `hfp` | the case's clock rate at the area radius 8L/5 (I.1, as above) |
> | G3 | f_x = √(1 − L/(2√6L/3)) | `hfx` | the case's clock rate on the surface of area radius R₁ (I.1, as above) |
>
> There is no difference between inside and outside L: the places of P and of x lie outside the shell, where f² = 1 − L/r.
>
> **The general theorems' hypotheses, discharged.** `hR` (R₁ > 0, and 8L/5 > 0); `hp` (f_P > 0); 0 < 𝓜_in (`S.hM`); and 0 < f_x (1 − L/R₁ > 0 because 2√6 > 3): calculus of the case's numbers.
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L62) (L > 0) and [`setting_L_mul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L70) (2G𝓜 = L·C²): the case's arithmetic. With √6·√6 = 6 and 12/5 < √6: R₁ > 0, f_P > 0, and 1 − L/R₁ = 1 − 3/(2√6) > 0, so f_x > 0.
> 2. Λ_P = 2G(𝓜/f_P)/C² = L/f_P = 4L/√6 = 2√6L/3 = R₁ (step 1, G2): (a).
> 3. The equality case of [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823) at R₁ for P, with 𝓜_in = 𝓜 > 0 and f_x > 0: R₁ = Λ_P exactly when ln f_P − ln f_x = ln(Λ_x/R₁). With (a): (b).
> 4. Conjunct (iii) of [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678) on the surface through P itself (area radius 8L/5, with P as the observer and as the place): 8L/5 ≤ Λ_P exactly when the integral of f · dr from P to P, which is zero, is at most ln(Λ_P/(8L/5)); that is, Λ_P/(8L/5) ≥ 1, which holds since 2√6/3 > 8/5: (c).
>
> **Result.** 2√6L/3 = lengthOf(𝓜/f_P); ln f_P − ln f_x = ln(lengthOf(𝓜/f_x)/(2√6L/3)); 8L/5 ≤ lengthOf(𝓜/f_P). ∎
>
> **What it means.** P, deeper than A (f_P < 1), has its own surface at the area radius L/f_P, outside the shell, where every clock rate is positive; the integral of f · dr between P and that surface has a finite value; and P lies inside its own surface.
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one causal boundary shared by every observer, stated as a premise at R = 2G𝓜/C².
> - *The bridge.* On its own-length surface, P's own law written with the amount it reads, m_P = 𝓜/f_P, gives 2G·m_P/(C²R) = 1 ([`own_length_surface_equality`](../General/CausalBoundary.md#own_length_surface_equality)); for an observer with clock rate 1 the same equivalence gives R = 2G𝓜/C², that premise's surface.
> - *The extension.* For P, with f_P = √6/4, the surface stands at R₁ = L/f_P = 2√6L/3, where f² > 0, and P lies inside it. Between P and A the integral of f · dr is not zero (f_P ≠ 1), so the premise of the same surface for every observer does not apply between them ([its bridge](../General/CausalBoundary.md#own_length_surface_equality)). The burden is on that premise.
>
> **What it does not show.** As the docstring says it: the clock rates enter as `hfp` and `hfx`, the case's values (I.1, with CHECK-BEYOND C14, not the SPECIFIC T1.4); the Lean does not compute them from the clock step. As the general statement says it: it places nothing where a clock rate reaches zero, and the reading of an own surface as the observer's causal boundary is the author's HINT, not made here.
>
> **How to calculate with it.**
>
> ```
> INPUT  f_P = sqrt(6)/4 at the area radius 8L/5;  the surface of area radius R1 = 2 sqrt(6) L/3 with M inside;
>        f_x = sqrt(1 - L/R1) on it                      (the case's clock rates, I.1)
>
> Lambda_P = 2 G (M / f_P) / C^2 = L / f_P = 2 sqrt(6) L/3 = R1          # (a) P's own surface
> ln f_P - ln f_x = ln(Lambda_x / R1)                                    # (b) the equality case
> 8L/5 <= Lambda_P                                                       # (c) P lies inside its own surface
> # there is no difference between inside and outside L
> ```

---

## `shell_forward_time`

Lean proof: [line 204](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L204)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example I, items I.1 and I.8: the case's f² as a function of the area radius, f² = 1 − L/r outside the shell and 1/3 inside it (I.1: the clock step, law (T) and the joined rulers, their hypotheses met by roundness, with the equation in f² solved for this case, calculus of the case's own function: CHECK-BEYOND C14, not the SPECIFIC T1.4); B let go at rest on the platform at the area radius 4L, so its energy factor is e_B = f(4L) (Document 6, 3.3 (iv): γf the same along a free path, DERIVED from A3.1 and A3.2 for an arrangement every part of which is still, with B a probe, HB; γ = 1 at rest). There is no difference between inside and outside L.
>
> **Instance of** `rate_sign`, its first conjunct (`Proofs/General/Beyond.lean`). Lean [`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129); [the physics proof](../General/Beyond.md#rate_sign). General derivation: `doc10\derive\BEYOND_GENERAL.md`, T4.2 (with f² > 0) and T1.3; the worked example as an instance of it: section 10, Example I, items 1 and 8.
>
> **What it proves.** e_B = √3/2; and at every area radius r > 0, f² ≥ 1/3 and dt_A/dτ_B = e_B/f² > 0: A's time runs forward along the whole path (I.8).
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** Fsq(r), the case's f² at the area radius r; e, B's energy factor e_B.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | Fsq(r) = 1 − L/r where r ≥ 3L/2, and 1/3 where r < 3L/2, for every r > 0 | `hFsq` | the case's clock rate (I.1, as above) |
> | G3 | e = √(Fsq(4L)) | `he` | Document 6, 3.3 (iv), with HB; γ = 1 at rest |
>
> There is no difference between inside and outside L.
>
> **The general theorem's hypotheses, discharged.** `he` (e = √3/2 > 0) and its 0 < F (f² ≥ 1/3 at every area radius): calculus of the case's function.
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L62): L > 0. Since 4L ≥ 3L/2, Fsq(4L) = 1 − L/(4L) (G2).
> 2. [`sqrt_three_quarters`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L81): √(1 − L/(4L)) = √3/2, through [`sqrt3_sq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L75) (√3² = 3). So e = √3/2 (G3), and e > 0 by [`sqrt3_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L77).
> 3. Where r ≥ 3L/2: L/r ≤ 2/3, so Fsq(r) = 1 − L/r ≥ 1/3; where r < 3L/2: Fsq(r) = 1/3 (G2). So f² ≥ 1/3 > 0 at every r > 0. There is no difference between inside and outside L.
> 4. The first conjunct of [`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129), with e > 0 (step 2) and F = Fsq(r) > 0 (step 3): e/Fsq(r) > 0.
>
> **Result.** e = √3/2, and for every r > 0: 1/3 ≤ Fsq(r) and 0 < e/Fsq(r). ∎
>
> **What it means.** In the still shell, f² is at least 1/3 at every place, so Z is empty, and A's time runs forward along B's whole path: B has a unique place at every value of A's time along it (I.8).
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3); here there is no Z.
> - *The bridge.* Where observers can be on platforms (f² > 0), A's time runs forward along every path with e > 0, as the conversion of durations gives it (A3.2, with special relativity at a place, L2): here at every place of the case, with no hypothesis past Z.
> - *The extension.* None in this case: the backward run of A's continued time needs a Z, and is Example II's (not on this page in this release).
>
> **What it does not show.** As the docstring says it: the case's f² enters as `hFsq` (I.1, with CHECK-BEYOND C14, not the SPECIFIC T1.4), and B's energy factor as `he` (Document 6, 3.3 (iv), with HB); the Lean computes neither.
>
> **How to calculate with it.**
>
> ```
> INPUT  f^2(r) = 1 - L/r for r >= 3L/2,  f^2 = 1/3 for r < 3L/2      (the case, I.1)
>        B let go at rest at the area radius 4L: e_B = f(4L)           (Document 6, 3.3 (iv), HB)
>
> e_B = sqrt(1 - L/(4L)) = sqrt(3)/2
> f^2 >= 1/3 at every r:   dt_A/dtau_B = e_B / f^2 > 0                 # A's time runs forward along the whole path
> # there is no difference between inside and outside L
> ```

