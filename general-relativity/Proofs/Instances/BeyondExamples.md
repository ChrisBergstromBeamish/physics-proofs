# Physics proofs for `Instances/BeyondExamples.lean`, an instance of the general results of [`Beyond.lean`](../General/Beyond.md) (Lean: [`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129), [`time_without_bound_at_simple_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L379), [`two_places_one_value`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L212), [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142), [`residue_same_every_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L442)) and [`CausalBoundary.lean`](../General/CausalBoundary.md) (Lean: [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678), [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823))

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/BeyondExamples.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean)

One section per Lean theorem, under the theorem's own name, in the order of the Lean file. The file imports Mathlib and the general files `Proofs/General/CausalBoundary.lean` and `Proofs/General/Beyond.lean` only. Each theorem applies a general theorem to the case's data and discharges its hypotheses; its definitions are the case's functions, and its lemmas are calculus of the case's own functions (the clock rate of each example, A's time along B's path of Example II), each linked as a step of the section that uses it. No physical step is proved in this file. The general derivation: `doc10\derive\BEYOND_GENERAL.md`, sections 3 to 8, as corrected by its independent check `reviews\CHECK-BEYOND.md`; the examples are its section 10, the worked examples I and II of Document 11, *Beyond an Observer's Causal Boundary: the Calculation Through Intermediate Observers*.

Lengths are in units of the length L = 2G𝓜/C² (𝓜 the complete amount, in A's units), times in units of L/C; C is named and never given a value. There is no difference between inside and outside L: L is a unit of length here, and in Example II the sphere of area radius L is named only because it is where f² = 0 there.

**The two examples.**
- Example I, the still shell: a round arrangement every part of which is still. It has no Z, so no hypothesis past Z is used.
- Example II (PROPOSED in the derivation, outside its brief's class, for the author): all the amount inside an area radius r_c, with B followed in the empty part, through Z and past it. Every hypothesis past Z is a NAMED HYPOTHESIS of the theorem that uses it, never a proved step: HC, HP, HZ, HV, HB and HX, as in [the general page](../General/Beyond.md) (its table of hypotheses past Z), each block saying which of them its hypotheses carry. HM (A3.4 read at the moments of C's account) is used by none of the theorems here.

The data of each case stand inside its block.

**Which of Einstein's objects they test:** none of his equations (the Lean file's own statement).

**Where these examples meet established physics: the bridge, then the extension.** The premise of general relativity the derivation names, as a premise (IMPORT, comparison side): that a body passing the surface general relativity takes as the same for every observer (here Z) is described in one description laid over both sides.
- *The bridge.* In Example II the description past Z, HC, is general relativity's own description of the inside (IMPORT, comparison side, as the Lean file labels it): the statements of Example II past Z are read in that description. A's time for B's arrival at Z has no bound from the side of the platforms ([`inside_time_without_bound`](#inside_time_without_bound)), and in Example I, which has no Z, A's time runs forward along B's whole path ([`shell_forward_time`](#shell_forward_time)).
- *The extension.* On HC and HP, the form here of one description laid over both sides, Example II continues A's own time past Z: A's continued time comes down from no bound ([`inside_time_without_bound`](#inside_time_without_bound)), runs backward along B's path ([`inside_backward_time`](#inside_backward_time)), has B at a place on each side of Z at every large value ([`inside_two_places`](#inside_two_places)), and has one residue at Z for every path ([`inside_residue`](#inside_residue)). The observers' own surfaces of Examples I and II stand where each observer's own law, written with the amount it reads, gives 2G·m_P/(C²R) = 1 ([`own_length_surface_equality`](../General/CausalBoundary.md#own_length_surface_equality)): observers whose clock rates differ do not share them (conjunct (iv) of [`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer)). The burden is on HC and HP, and on the premise of the same surface for every observer.

---

## `shell_A_no_own_surface`

Lean proof: [line 110](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L110)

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
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63): L = 2G𝓜/C² > 0 (the case's arithmetic, from G1).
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

Lean proof: [line 154](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L154)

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
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63) (L > 0) and [`setting_L_mul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L71) (2G𝓜 = L·C²): the case's arithmetic. With √6·√6 = 6 and 12/5 < √6: R₁ > 0, f_P > 0, and 1 − L/R₁ = 1 − 3/(2√6) > 0, so f_x > 0.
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

Lean proof: [line 205](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L205)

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
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63): L > 0. Since 4L ≥ 3L/2, Fsq(4L) = 1 − L/(4L) (G2).
> 2. [`sqrt_three_quarters`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L82): √(1 − L/(4L)) = √3/2, through [`sqrt3_sq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L76) (√3² = 3). So e = √3/2 (G3), and e > 0 by [`sqrt3_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L78).
> 3. Where r ≥ 3L/2: L/r ≤ 2/3, so Fsq(r) = 1 − L/r ≥ 1/3; where r < 3L/2: Fsq(r) = 1/3 (G2). So f² ≥ 1/3 > 0 at every r > 0. There is no difference between inside and outside L.
> 4. The first conjunct of [`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129), with e > 0 (step 2) and F = Fsq(r) > 0 (step 3): e/Fsq(r) > 0.
>
> **Result.** e = √3/2, and for every r > 0: 1/3 ≤ Fsq(r) and 0 < e/Fsq(r). ∎
>
> **What it means.** In the still shell, f² is at least 1/3 at every place, so Z is empty, and A's time runs forward along B's whole path: B has a unique place at every value of A's time along it (I.8).
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3); here there is no Z.
> - *The bridge.* Where observers can be on platforms (f² > 0), A's time runs forward along every path with e > 0, as the conversion of durations gives it (A3.2, with special relativity at a place, L2): here at every place of the case, with no hypothesis past Z.
> - *The extension.* None in this case: the backward run of A's continued time needs a Z, and is Example II's ([`inside_backward_time`](#inside_backward_time)).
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

---

## `inside_A_own_surface`

Lean proof: [line 254](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L254)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example II, item II.1: all the amount inside an area radius r_c < L/4, so the amount inside the sphere of area radius L is 𝓜; the case's f² = 1 − L/r outside the content (the clock step, DERIVED from A3.1 and A3.2; law (T), DERIVED from H-P, HINT, and the law at infinite distance, OBSERVED; the joined rulers, premise 4, HINT, L6; with HX, Document 5's stub A5:3: outside the content the arrangement does not change in A's time while its content moves). These carry f² where r > L; where r_c < r < L, f² carries HC, C's description continued below r = L, which is general relativity's own description of the inside (IMPORT, comparison side): a named hypothesis past Z, which this statement uses only at r = L. There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **Instance of** `own_length_surface_equality` and `own_length_surface_of_every_observer` (`Proofs/General/CausalBoundary.lean`): the equality case at R = L and conjunct (vi), each for the observer at infinite distance (A's clock rate in A's units, 1). Lean [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823), [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678); the physics proofs: [`own_length_surface_equality`](../General/CausalBoundary.md#own_length_surface_equality), [`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: Document 6, 3.6 (b), and the derivation's T1.4 (iii) (SPECIFIC, the round class); the worked example as an instance of it: `doc10\derive\BEYOND_GENERAL.md`, section 10, Example II, item 1.
>
> **What it proves.** (a) L = Λ_A = 2G𝓜/C²: A's own surface is the sphere of area radius L; (b) on it, A's own law with the holding acceleration ā_A (ā_A·L² = G𝓜) gives 2ā_A·L/C² = 1; (c) for every R > 0, R ≤ Λ_A exactly when R ≤ L; (d) f² = 0 there: A's own surface is Z (II.1). There is no difference between inside and outside L.
>
> **What is under test.** None of Einstein's equations; the Lean names none. For A, with clock rate 1, Λ_A = 2G𝓜/C².
>
> **Symbols.** As in the sections above; r_c, the area radius inside which all the amount lies (`rc`); Fsq(r), the case's f² at the area radius r; ā_A, A's holding acceleration on the surface, in its own law.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | r_c < L/4 | `hrc` | the case's data |
> | G3 | Fsq(r) = 1 − L/r for every r > r_c | `hFsq` | where r > L: the clock step (DERIVED), law (T) (DERIVED from H-P, HINT, and the law at infinite distance, OBSERVED), the joined rulers (premise 4, HINT, L6), HX (A5:3); where r_c < r < L: HC (HYPOTHESIS past Z, NU-8; general relativity's own description of the inside, IMPORT, comparison side), used only at r = L |
>
> There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **The general theorems' hypotheses, discharged.** `hR` of both theorems (L > 0); `hp` of the equality case (A's clock rate 1 > 0); conjunct (vi)'s place with clock rate 1: A's units (A3.2, DEFINITION), the constant 1 on a space of its own (A is no place of the case's space, CHECK-OWNB K8); 𝓜 > 0 (`S.hM`); r_c < L, for G3 at r = L (from G2).
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63) (L > 0) and [`setting_L_mul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L71) (2G𝓜 = L·C²): lengthOf(𝓜/1) = 2G𝓜/C² = L, so L = Λ_A: (a).
> 2. The equality case of [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823) at R = L for the observer with clock rate 1: for every ā_A with ā_A·L² = G𝓜, R = Λ_A exactly when 2ā_A·L/C² = 1. With (a): (b).
> 3. Conjunct (vi) of [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678) for the observer with clock rate 1, at every R > 0: R ≤ lengthOf(𝓜/1) exactly when R ≤ 2G𝓜/C² = L: (c).
> 4. r_c < L/4 < L (G2), so G3 holds at r = L: Fsq(L) = 1 − 1 = 0: (d). There is no difference between inside and outside L.
>
> **Result.** L = lengthOf(𝓜/1); for every ā_A with ā_A·L² = G𝓜, 2ā_A·L/C² = 1; for every R > 0, R ≤ lengthOf(𝓜/1) ⟺ R ≤ L; Fsq(L) = 0. ∎
>
> **What it means.** A's own surface is fixed by conjunct (vi), a condition on the amount inside and the area radius (there is no difference between inside and outside L), and not by a test where a clock rate reaches zero; it coincides with Z in this case because no amount lies outside it (the page's II.1 and 7.2; the derivation's T1.4 (iii), SPECIFIC, the round class). Z is not called a causal boundary here.
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one causal boundary shared by every observer, stated as a premise at R = 2G𝓜/C².
> - *The bridge.* For A, with clock rate 1, its own surface is the sphere R = 2G𝓜/C², that premise's surface for the complete amount, and f² = 0 there: in this case A's own surface, the premise's surface and Z are the same sphere.
> - *The extension.* What fixes A's own surface is A's own law with the amount it reads (conjunct (vi)), for which no clock rate reaching zero is needed; it coincides with Z here because no amount lies outside it (T1.4 (iii), SPECIFIC). The same four conclusions hold with no hypothesis past Z at all ([`inside_A_own_surface_no_past_Z`](#inside_a_own_surface_no_past_z)).
>
> **What it does not show.** As the docstring says it: G3 below r = L carries HC, general relativity's own description of the inside (IMPORT, comparison side), a named hypothesis past Z, which this statement uses only at r = L. The same four conclusions with G3 asked only where r ≥ L, so with no r_c and no hypothesis past Z, are [`inside_A_own_surface_no_past_Z`](#inside_a_own_surface_no_past_z), a stronger statement from which this one follows. That A's own surface coincides with Z rests on the case (no amount outside it), SPECIFIC to the round class. Z is not called a causal boundary. There is no difference between inside and outside L.
>
> **How to calculate with it.**
>
> ```
> INPUT  all the amount M inside the area radius r_c < L/4;  f^2(r) = 1 - L/r for r > r_c      (the case, II.1; HC below r = L)
>
> Lambda_A = 2 G (M / 1) / C^2 = L                  # (a) A's own surface: the sphere of area radius L
> a_A L^2 = G M   ->   2 a_A L / C^2 = 1             # (b)
> R <= Lambda_A   exactly when   R <= L              # (c)
> f^2(L) = 1 - 1 = 0                                 # (d) A's own surface is Z here (no amount outside it)
> # there is no difference between inside and outside L: r = L is named only because f^2 = 0 there
> ```

---

## `inside_A_own_surface_no_past_Z`

Lean proof: [line 305](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L305)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example II, item II.1: all the amount inside an area radius r_c < L/4, so the amount inside the sphere of area radius L is 𝓜 (the statement uses 𝓜 there); the case's f² = 1 − L/r where r ≥ L, at r = L the limit of its values where r > L (the clock step, DERIVED from A3.1 and A3.2; law (T), DERIVED from H-P, HINT, and the law at infinite distance, OBSERVED; the joined rulers, premise 4, HINT, L6; with HX, Document 5's stub A5:3: outside the content the arrangement does not change in A's time while its content moves). f² is asked only where r ≥ L, so no hypothesis past Z enters this statement. There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **Instance of** `own_length_surface_equality` and `own_length_surface_of_every_observer` (`Proofs/General/CausalBoundary.lean`): the equality case at R = L and conjunct (vi), each for the observer at infinite distance (A's clock rate in A's units, 1, the constant 1 on a space of its own: A is no place of the case's space, CHECK-OWNB K8). Lean [`own_length_surface_equality`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L823), [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678); the physics proofs: [`own_length_surface_equality`](../General/CausalBoundary.md#own_length_surface_equality), [`own_length_surface_of_every_observer`](../General/CausalBoundary.md#own_length_surface_of_every_observer). General derivation: Document 6, 3.6 (b), and the derivation's T1.4 (iii) (SPECIFIC, the round class); the worked example as an instance of it: `doc10\derive\BEYOND_GENERAL.md`, section 10, Example II, item 1.
>
> **What it proves.** The four conclusions of [`inside_A_own_surface`](#inside_a_own_surface): (a) L = Λ_A = 2G𝓜/C²; (b) for every ā_A with ā_A·L² = G𝓜, 2ā_A·L/C² = 1; (c) for every R > 0, R ≤ Λ_A exactly when R ≤ L; (d) f² = 0 at r = L: A's own surface is Z (II.1); with f² asked only where r ≥ L. There is no difference between inside and outside L.
>
> **Which statement is stronger.** It is `inside_A_own_surface` with f² asked on fewer area radii (REV-15, R15-35), added beside it, whose name and statement are kept: a stronger statement, from which `inside_A_own_surface` follows (its G3, asked at every area radius above r_c, gives this one's, since r_c < L/4 < L). f² is asked here only where r ≥ L because the statement uses it only at r = L; there is no difference between inside and outside L.
>
> **What is under test.** None of Einstein's equations; the Lean names none. For A, with clock rate 1, Λ_A = 2G𝓜/C².
>
> **Symbols.** As in the section above.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | Fsq(r) = 1 − L/r for every r ≥ L | `hFsq` | the clock step (DERIVED), law (T) (DERIVED from H-P, HINT, and the law at infinite distance, OBSERVED), the joined rulers (premise 4, HINT, L6), HX (A5:3); at r = L the limit of its values where r > L. No hypothesis past Z |
>
> There is no r_c among the hypotheses. There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **The general theorems' hypotheses, discharged.** `hR` of both theorems (L > 0); `hp` of the equality case (A's clock rate 1 > 0); conjunct (vi)'s place with clock rate 1: A's units (A3.2, DEFINITION); 𝓜 > 0 (`S.hM`).
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. Steps 1 to 3 of [`inside_A_own_surface`](#inside_a_own_surface), with [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63) and [`setting_L_mul`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L71): (a), (b) and (c); none of them uses f².
> 2. G2 at r = L (L ≥ L): Fsq(L) = 1 − 1 = 0: (d). There is no difference between inside and outside L.
>
> **Result.** As in [`inside_A_own_surface`](#inside_a_own_surface), with G2 in place of its G2 and G3. ∎
>
> **What it means.** A's own surface, and its coinciding with Z in this case, need no hypothesis past Z: A's own surface is fixed by conjunct (vi), a condition on the amount inside and the area radius (there is no difference between inside and outside L), and not by a test where a clock rate reaches zero; it coincides with Z because no amount lies outside it (the page's II.1 and 7.2; the derivation's T1.4 (iii), SPECIFIC, the round class). Z is not called a causal boundary here.
>
> **Where it meets established physics: the bridge, then the extension.** As in [`inside_A_own_surface`](#inside_a_own_surface): for A, with clock rate 1, its own surface is the premise's surface R = 2G𝓜/C² and Z, in this case; what fixes it is A's own law with the amount it reads. Here with no hypothesis past Z.
>
> **What it does not show.** As the docstring says it: that A's own surface coincides with Z rests on the case (no amount outside it), SPECIFIC to the round class. Z is not called a causal boundary. Nothing past Z.
>
> **How to calculate with it.**
>
> ```
> INPUT  the amount inside the sphere of area radius L is M;  f^2(r) = 1 - L/r for r >= L      (the case, II.1; no HC)
>
> Lambda_A = L;   2 a_A L / C^2 = 1;   R <= Lambda_A exactly when R <= L;   f^2(L) = 0
> # there is no difference between inside and outside L: r = L is named only because f^2 = 0 there
> ```

---

## `inside_time_without_bound`

Lean proof: [line 408](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L408)

> **WORKED EXAMPLE · an instance of the general result**
>
> The author (4 December 2026): "This happens when T=infinite at frame A."
>
> **The case.** Worked Example II, item II.3: B let go at rest at the area radius 4L, its energy factor e_B = f(4L) = √(1 − L/(4L)); f² along B's path as a function of B's own time, φ, with its derivative φ′ on [τ₀, τ₁], decreasing at a rate at most K there, zero at τ*, equal to 1 − L/r where B is in the empty part (B stays at r ≥ L/4, and the content lies inside r_c < L/4), with B's radial motion dr/dτ_B = −C√(e_B² − f²) at τ* and r(τ*) = L. There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **Instance of** `time_without_bound_at_simple_zero` (`Proofs/General/Beyond.lean`). Lean [`time_without_bound_at_simple_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L379); [the physics proof](../General/Beyond.md#time_without_bound_at_simple_zero). General derivation: `doc10\derive\BEYOND_GENERAL.md`, T1.3 (ii) and T4.3; the worked example as an instance of it: section 10, Example II, items 2 and 3.
>
> **What it proves.** d(f²)/dτ_B = −C·e_B/L at Z (II.3's slope); and A's time along the path, ∫ e_B/f² dτ_B, has no upper bound as B's own time approaches τ* from below and no lower bound as it approaches from above: A's time has no bound at Z, from both sides.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** τ, B's own time; τ₀ < τ* < τ₁; φ, f² along B's path; φ′, its derivative; r(τ), B's area radius; K, a bound on the rate at which φ falls; r_c, as above.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | r_c < L/4 | `hrc` | r_c < L/4 (the case's data) |
> | G3 | e = √(1 − L/(4L)) | `he` | Document 6, 3.3 (iv) at the start, γ = 1 at rest (DERIVED from A3.1 and A3.2 where every part is still; here, with content that is not still, through HP and HB) |
> | G4 | K > 0; τ₀ < τ* < τ₁ | `hK`, `h0`, `h1` | mathematics |
> | G5 | φ has the derivative φ′(τ) at every τ in [τ₀, τ₁] | `hd` | HC, HP, HZ, HB, HX (named hypotheses past Z, none derived; NU-8) |
> | G6 | φ′(τ) < 0 and −φ′(τ) ≤ K at every τ in [τ₀, τ₁] | `hs` | HC, HP, HZ, HB, HX |
> | G7 | φ(τ*) = 0 | `hz` | item II.2 (B reaches Z at the finite own time τ*), on HC and HP |
> | G8 | L/4 ≤ r(τ) for every τ in (τ₀, τ₁) | `hfollow` | r_c < L/4: B followed in the empty part |
> | G9 | φ(τ) = 1 − L/r(τ) wherever r(τ) > r_c, for τ in (τ₀, τ₁) | `hφr` | HC, HP, HZ, HB, HX |
> | G10 | r has the derivative −C√(e² − φ(τ*)) at τ* | `hr` | HC, HP, HZ, HB, HX |
> | G11 | r(τ*) = L | `hrZ` | item II.2, on HC and HP |
>
> There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **The general theorem's hypotheses, discharged.** e > 0 (e_B = √3/2); K > 0 (G4); τ₀ < τ* < τ₁ (G4); the continuity of φ, and the linear bounds 0 < φ ≤ K(τ* − τ) before τ* and 0 < −φ ≤ K(τ − τ*) after it (the mean value theorem on G5, G6, G7: a helper).
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`sqrt_three_quarters`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L82): e = √3/2 (G3), and e > 0 ([`sqrt3_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L78)).
> 2. [`linear_bounds_of_decreasing`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L328) (the mean value theorem): from G5, G6 and G7, φ is continuous on [τ₀, τ*) with 0 < φ(τ) ≤ K(τ* − τ) there, and continuous on (τ*, τ₁] with 0 < −φ(τ) ≤ K(τ − τ*) there. For τ < τ*: φ(τ) = φ(τ) − φ(τ*) = −φ′(ξ)(τ* − τ) for some ξ between them, and 0 < −φ′(ξ) ≤ K; the same after τ*.
> 3. [`slope_at_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L369): with dr/dτ_B = −C√(e² − 0) = −Ce at τ* (G10, G7) and r(τ*) = L (G11), the function 1 − L/r has the derivative (L/r²)·dr/dτ_B = (L/L²)(−Ce) = −Ce/L at τ*. There is no difference between inside and outside L.
> 4. On (τ₀, τ₁), a neighbourhood of τ*, B's area radius is at least L/4 > r_c (G8, G2), so φ = 1 − L/r there (G9): the two functions agree near τ*, and so do their derivatives. By uniqueness of the derivative with G5: φ′(τ*) = −Ce/L.
> 5. [`time_without_bound_at_simple_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L379), with e > 0 (step 1), G4 and the bounds of step 2: ∫_{τ₀}^{τ} e/φ → +∞ as τ → τ* from below, and ∫_{τ}^{τ₁} e/φ → −∞ as τ → τ* from above.
>
> **Result.** φ′(τ*) = −C·e/L; ∫_{τ₀}^{τ} e/φ(s) ds → +∞ as τ → τ* from below; ∫_{τ}^{τ₁} e/φ(s) ds → −∞ as τ → τ* from above. ∎
>
> **What it means.** In Example II, A's time for B's arrival at Z has no bound, and A's continued time comes down from no bound past it: the sentence quoted above, in the form the mathematics carries for this case. B's own time τ* is finite there (II.2, on HC and HP), and f² falls through zero at the rate C·e_B/L in B's own time.
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: that the surface where a clock rate reaches zero is a causal boundary for every observer (E2).
> - *The bridge.* Read in general relativity's own description of the inside (HC, IMPORT, comparison side), the first limit is A's time for B's arrival at Z with no bound, from the side of the platforms ([`time_without_bound_before`](../General/Beyond.md#time_without_bound_before)): the arrival at the surface where general relativity places E2's boundary is at no finite value of A's time.
> - *The extension.* The second limit continues A's time past Z: on HC, HP, HZ, HB and HX, A's continued time comes down from no bound. B's own time has a value at Z, and so has C's description ([`family_description_det`](../General/Beyond.md#family_description_det)); Z is not called a causal boundary. The burden is on HC and HP.
>
> **What it does not show.** As the docstring says it: the Lean does not compute φ from B's path r(χ) = 4L·cos²χ (items I.5 and II.2): φ's derivative, its decrease at a rate at most K and its zero at τ* enter as the hypotheses `hd`, `hs`, `hz`; that the case's φ meets them is the page's calculus (II.2, II.3), not shown here. G5, G6, G9 and G10 carry HC, HP, HZ, HB and HX; G7 and G11 carry item II.2, on HC and HP. There is no difference between inside and outside L.
>
> **How to calculate with it.**
>
> ```
> INPUT  e_B = sqrt(1 - L/(4L)) = sqrt(3)/2;  B's path through Z at its own time tau*, with r(tau*) = L,
>        dr/dtau_B = -C sqrt(e_B^2 - f^2), and f^2 = 1 - L/r along it              (HC, HP, HZ, HB, HX)
>
> d(f^2)/dtau_B at tau* = (L / r^2) dr/dtau_B = -C e_B / L                         # the slope at Z
> near tau*:  0 < f^2 <= K (tau* - tau) before,  0 < -f^2 <= K (tau - tau*) after    (the mean value theorem)
> t_A(tau)   - t_A(tau_0)  ->  +infinity  as tau -> tau* from below
> t_A(tau_1) - t_A(tau)    ->  -infinity  as tau -> tau* from above
> # there is no difference between inside and outside L: r = L is named only because f^2 = 0 there
> ```

---

## `inside_backward_time`

Lean proof: [line 448](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L448)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example II, item II.4: f² = 1 − L/r continued below r = L, where the content does not reach (r > r_c), and B's energy factor e_B = f(4L). At the area radius L/4, f² = −3. There is no difference between inside and outside L.
>
> **Instance of** `rate_sign`, its second conjunct (`Proofs/General/Beyond.lean`). Lean [`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129); [the physics proof](../General/Beyond.md#rate_sign). General derivation: `doc10\derive\BEYOND_GENERAL.md`, T4.2; the worked example as an instance of it: section 10, Example II, item 4.
>
> **What it proves.** f²(L/4) = −3; dt_A/dτ_B = e_B/f² < 0 there: A's time runs the other way past Z; and dτ_B/dt_A = f²/e_B = −2√3.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** As in the sections above.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | r_c < L/4 | `hrc` | r_c < L/4: the area radius L/4 lies in the empty part |
> | G3 | Fsq(r) = 1 − L/r for every r > r_c | `hFsq` | below r = L: HC (C's description continued below r = L, whose time–time part gives f² = 1 − L/r there), HP and HB (B followed there), HX (A5:3); named hypotheses past Z, none derived |
> | G4 | e = √(Fsq(4L)) | `he` | as in [`inside_time_without_bound`](#inside_time_without_bound) |
>
> There is no difference between inside and outside L.
>
> **The general theorem's hypotheses, discharged.** `he` (e_B = √3/2 > 0) and F < 0 (F = −3): the case's arithmetic.
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63): L > 0. Since 4L > r_c (G2), Fsq(4L) = 1 − L/(4L), and by [`sqrt_three_quarters`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L82), e = √3/2 > 0 ([`sqrt3_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L78)).
> 2. Since L/4 > r_c (G2), Fsq(L/4) = 1 − L/(L/4) = 1 − 4 = −3 (G3).
> 3. The second conjunct of [`rate_sign`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L129), with e > 0 and F = −3 < 0: e/Fsq(L/4) < 0.
> 4. Fsq(L/4)/e_B = −3/(√3/2) = −6/√3 = −2√3 (e = e_B), by [`sqrt3_sq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L76).
>
> **Result.** Fsq(L/4) = −3, e/Fsq(L/4) < 0, and Fsq(L/4)/e_B = −2√3, with e = e_B. ∎
>
> **What it means.** Where B is followed past Z, A's continued time runs backward along B's path while B's own time runs forward: at the area radius L/4, dτ_B/dt_A = f²/e_B = −2√3.
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
> - *The bridge.* Below r = L the case's f² is the time–time part of general relativity's own description of the inside (HC, IMPORT, comparison side), f² = 1 − L/r, and at the area radius L/4 it is −3. There is no difference between inside and outside L.
> - *The extension.* On HC, HP and HB, A's time continued past Z in that one description runs backward along B's path: dt_A/dτ_B = e_B/f² < 0 there, the second conjunct. The burden is on HC and HP.
>
> **What it does not show.** As the docstring says it: G3 below r = L carries HC, HP, HB and HX, and G2 carries r_c < L/4; none is derived. The additive constant of A's continued time is fixed by no reading (D1); the sign does not depend on it.
>
> **How to calculate with it.**
>
> ```
> INPUT  f^2(r) = 1 - L/r for r > r_c, continued below r = L     (HC, HP, HB, HX);  e_B = sqrt(3)/2
>
> f^2 at the area radius L/4:  1 - 4 = -3
> dt_A/dtau_B = e_B / f^2 < 0          # A's continued time runs backward along B's path
> dtau_B/dt_A = f^2 / e_B = -2 sqrt(3)
> # there is no difference between inside and outside L
> ```

---

## `inside_two_places`

Lean proof: [line 700](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L700)

> **WORKED EXAMPLE · an instance of the general result**
>
> The author (4 December 2026): "We used frame C to infer what happens at frame A after it crosses (time moves backwards and we have two solutions."
>
> **The case.** Worked Example II, item II.5: B's path r(χ) = 4L·cos²χ from the area radius 4L (χ = 0) through Z (χ = π/3, where r = L) to the area radius L/4 (χ = arccos(1/4)); A's time along it, continued past Z with ln|·| (D1, the derivation's T4.5), is the case's function t_A(χ) = (L/C)·[6√3·χ + 2√3·sin 2χ + ln|(√3 + tan χ)/(√3 − tan χ)|] (definitions [`tanRatio`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L469) and [`exampleTwoTime`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L474); Worked Example I, item I.5, continued). There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **Instance of** `two_places_one_value` (`Proofs/General/Beyond.lean`). Lean [`two_places_one_value`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L212); [the physics proof](../General/Beyond.md#two_places_one_value). General derivation: `doc10\derive\BEYOND_GENERAL.md`, T4.4, as corrected by CHECK-BEYOND C6; the worked example as an instance of it: section 10, Example II, item 5.
>
> **What it proves.** t_A at χ = 0 (the area radius 4L) is 0; and for B's path: at every value of A's time at least max(t(0), t(b)), B has a unique place on each side of Z; at every value from min(t(0), t(b)) up to below the max, a unique place on the followed part; below the min, no place on it. With t_A(L/4) > 0 (the derivation's II.4), the max is t_A(L/4) and the min is 0, as the docstring reads them: at every value of A's time at least t_A(L/4), a place of B on each side of Z; between 0 and t_A(L/4), a unique place; below 0, none.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** χ, the parameter of B's path; t, A's time along it as a function of χ (`t`); b = arccos(1/4), the end of the followed part; π/3, the passage of Z.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | r_c < L/4 | `hrc` | r_c < L/4 |
> | G3 | t(χ) = t_A(χ), the case's function, at every χ in [0, arccos(1/4)] with χ ≠ π/3 where 4L·cos²χ > r_c | `ht` | HC (C's description continued below r = L), HP (B's path, its straightest path, on both sides of Z), HZ (A's time a function of the place on each side), HV (the family moves inward across Z), HB (B a probe), HX (A5:3), and the continuation of A's time past Z with ln|·| (T4.5: its additive constant is fixed by no reading); named hypotheses past Z, none derived (NU-8) |
>
> There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **The general theorem's hypotheses, discharged.** a < c < b (0 < π/3 < arccos(1/4)); continuity, strict increase and no upper bound at π/3 from below; continuity, strict decrease and no upper bound at π/3 from above: calculus of the case's function, carried to t by G3 (B beyond the content on the followed part, from G2).
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. The followed part lies beyond the content: [`followed_part_beyond_content`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L662). On [0, arccos(1/4)], cos χ ≥ 1/4, so 4L·cos²χ ≥ L/4 > r_c (G2). So by G3, t = t_A on [0, π/3) and on (π/3, arccos(1/4)].
> 2. The ends: [`pi_div_three_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L527) (π/3 > 0) and [`arccos_quarter_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L557) (π/3 < arccos(1/4) < π/2, since arccos is decreasing and arccos(1/2) = π/3): a < c < b with a = 0, c = π/3, b = arccos(1/4).
> 3. The rate: [`log_tanRatio_hasDerivAt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L477) (d/dχ ln|(√3 + tan χ)/(√3 − tan χ)| = 2√3(1 + tan²χ)/(3 − tan²χ), wherever cos χ ≠ 0 and tan²χ ≠ 3) and [`exampleTwoTime_hasDerivAt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L511): dt_A/dχ = (L/C)·32√3/((1 + tan²χ)(3 − tan²χ)), with [`sqrt3_sq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L76).
> 4. The sign of 3 − tan²χ: [`tan_facts_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L529) (on [0, π/3): cos χ > 0 and 0 ≤ tan χ < √3) with [`sq_lt_three`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L547) (tan²χ < 3); [`tan_facts_after`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L539) (on (π/3, π/2): cos χ > 0 and tan χ > √3) with [`three_lt_sq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L551) (tan²χ > 3). With [`sqrt3_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L78) and L/C > 0: dt_A/dχ > 0 before π/3 and < 0 past it.
> 5. Continuity and monotonicity: [`exampleTwoTime_cont_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L564) and [`exampleTwoTime_cont_after`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L570) (t_A has a derivative, so it is continuous, on each side); [`exampleTwoTime_mono_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L576) (strictly increasing on [0, π/3)) and [`exampleTwoTime_anti_after`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L588) (strictly decreasing on (π/3, arccos(1/4)]), from the signs of step 4.
> 6. No upper bound at π/3 from either side: [`tan_tendsto_pi_div_three`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L604) (tan χ → √3) and [`smooth_part_tendsto`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L609) (6√3·χ + 2√3·sin 2χ has a finite limit at π/3); so |√3 − tan χ| → 0 while √3 + tan χ → 2√3, the ratio's absolute value has no upper bound, nor has its logarithm: [`exampleTwoTime_tendsto_before`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L615) and [`exampleTwoTime_tendsto_after`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L636), with L/C > 0.
> 7. At χ = 0: tan 0 = 0 and sin 0 = 0, so t_A(0) = (L/C)·(0 + 0 + ln 1) = 0.
> 8. [`two_places_one_value`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L212), with a = 0, c = π/3, b = arccos(1/4) and steps 2, 5 and 6 carried to t by step 1: its three conjuncts for t on [0, π/3) ∪ (π/3, b], stated with max(t(0), t(b)) and min(t(0), t(b)); with step 7, t(0) = 0. The docstring reads max as t_A(L/4) and min as 0, with the value t_A(L/4) > 0 of the derivation's II.4; the Lean states the conjuncts with max and min.
>
> **Result.** t(0) = 0; every y ≥ max(t(0), t(b)) is taken at a unique place of [0, π/3) and at a unique place of (π/3, b]; every y with min(t(0), t(b)) ≤ y < max(t(0), t(b)) at a unique place of [0, π/3) ∪ (π/3, b]; no y < min(t(0), t(b)) at any place of it; b = arccos(1/4). ∎
>
> **What it means.** Continued past Z with ln|·|, A's description has B at a place on each side of Z at every large value of A's time: the inner place is B running backward in A's continued time. That is the "we have two solutions" of the sentence quoted above, on HC, HP, HZ, HV, HB, HX and D1. The places become one only at Z, at no finite value of A's time.
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
> - *The bridge.* Before Z, A's time along B's path rises from 0 to no bound, each value at a unique place of the path: on the side of the platforms A's time is A's clock time, and A's description has B where A's clock time puts it.
> - *The extension.* On HC, HP, HZ, HV, HB and HX, the one description continued past Z, with A's time continued with ln|·|, A's continued time falls from no bound to t_A(L/4), and at every value of A's time from max(t(0), t(b)) up B is also at a unique place past Z. The burden is on HC and HP. There is no difference between inside and outside L.
>
> **What it does not show.** As the docstring says it: G3 carries HC, HP, HZ, HV, HB, HX and the continuation of A's time past Z with ln|·| (T4.5: its additive constant is fixed by no reading); G2 carries r_c < L/4. With the analytic continuation A's time is complex past Z, and the general statement does not apply (CHECK-BEYOND C6; the derivation's II.5: it adds ±iπ·L/C past Z). The Lean takes t_A's form as G3; it does not derive t_A from dt_A/dτ_B = e_B/f² along the path (the derivation's item I.5 checks that rate).
>
> **How to calculate with it.**
>
> ```
> INPUT  B's path r(chi) = 4L cos^2(chi), chi from 0 (area radius 4L) through pi/3 (Z) to arccos(1/4) (area radius L/4)
>        t_A(chi) = (L/C) [6 sqrt(3) chi + 2 sqrt(3) sin(2 chi) + ln|(sqrt(3) + tan chi)/(sqrt(3) - tan chi)|]   (ln|.|, D1)
>
> dt_A/dchi = (L/C) 32 sqrt(3) / ((1 + tan^2 chi)(3 - tan^2 chi))      # > 0 before pi/3, < 0 past it
> t_A(0) = 0;   t_A -> +infinity as chi -> pi/3 from either side
> y >= max(t_A(0), t_A(b))           : a unique place before Z and a unique place past Z
> min <= y < max                     : a unique place on the followed part
> y < min                            : no place on the followed part
> # there is no difference between inside and outside L: r = L is named only because f^2 = 0 there
> ```

---

## `inside_nothing_leaves`

Lean proof: [line 753](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L753)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example II, item II.9: the family's velocity at the area radius L/4, ‖V‖ = C√(L/r) there; a body or quantum w with ‖w‖ ≤ C relative to the family's member at its place. There is no difference between inside and outside L.
>
> **The premises of this *cannot*, listed first.** HC (C's description continued below r = L, with V = −C√(L/r): HYPOTHESIS, NU-8, not derived past Z); HV (the family moves inward across Z: HYPOTHESIS); L2 (special relativity at a place, IMPORT, reduced). HP is not used (CHECK-BEYOND C5). There is no difference between inside and outside L.
>
> **Instance of** `nothing_moves_against_body` (`Proofs/General/Beyond.lean`). Lean [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142); [the physics proof](../General/Beyond.md#nothing_moves_against_body). General derivation: `doc10\derive\BEYOND_GENERAL.md`, T4.6 (b), with CHECK-BEYOND C5; the worked example as an instance of it: section 10, Example II.
>
> **What it proves.** ‖V‖ = 2C at the area radius L/4, and ⟪V, V + w⟫ ≥ 2C² > 0: nothing moves against the family there.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** E, a real inner-product space of places (σ's inner product at the place); V, the family's velocity; w, the velocity of a body or quantum relative to the family's member at its place.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | ‖V‖ = C√(L/(L/4)) | `hV` | HC (V = −C√(L/r), continued below r = L) and HV; named hypotheses past Z, none derived (NU-8) |
> | G3 | ‖w‖ ≤ C | `hw` | L2, special relativity at a place (IMPORT, reduced) |
>
> There is no difference between inside and outside L.
>
> **The general theorem's hypotheses, discharged.** C > 0 (`S.hc`) and ‖V‖ > C (‖V‖ = 2C at the area radius L/4): the case's arithmetic.
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63): L > 0, so L/(L/4) = 4 = 2², and ‖V‖ = C·2 = 2C (G2).
> 2. 2C > C since C > 0. [`nothing_moves_against_body`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L142) with C > 0, ‖V‖ > C and G3: ‖V‖(‖V‖ − C) ≤ ⟪V, V + w⟫ and 0 < ⟪V, V + w⟫.
> 3. ‖V‖(‖V‖ − C) = 2C·C = 2C².
>
> **Result.** ‖V‖ = 2C, 2C² ≤ ⟪V, V + w⟫, and 0 < ⟪V, V + w⟫. ∎
>
> **What it means.** At the area radius L/4 the family moves at 2C relative to where a platform would be, and every body and quantum there has a component along V of at least 2C²/‖V‖ = C: on HC, HV and L2, nothing sent from there reaches Z or the side of the platforms, whatever acts on it.
>
> **Where it meets established physics: the bridge, then the extension.** The premises it touches: E2 and E3.
> - *The bridge.* Special relativity at a place (L2) is used as it is stated. With general relativity's own description of the inside (HC, IMPORT, comparison side), the statement gives what a causal boundary separates (the derivation, section 9): nothing sent from the area radius L/4 reaches Z or the side of the platforms. There is no difference between inside and outside L.
> - *The extension.* It holds for every body, whatever acts on it, energy obtained on the way included (HP not used, CHECK-BEYOND C5); what an observer on a platform holds of a body there is C's account converted, never a reading. Without HC nothing past Z is derived, and no *cannot*. The burden is on HC.
>
> **What it does not show.** As the docstring says it: G2 carries HC and HV, none derived; HP is not used. The statement is at the area radius L/4 only, the case's data; at every place past Z it is [the general theorem](../General/Beyond.md#nothing_moves_against_body).
>
> **How to calculate with it.**
>
> ```
> INPUT  V = -C sqrt(L/r) at the area radius L/4     (HC, HV);   |w| <= C relative to the family   (L2)
>
> |V| = C sqrt(L/(L/4)) = 2C
> <V, V + w> >= |V| (|V| - C) = 2C^2 > 0              # nothing moves against the family there
> # there is no difference between inside and outside L
> ```

---

## `inside_residue`

Lean proof: [line 785](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L785)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Worked Example II, item II.6: the family let go at rest at infinite distance, e_C = 1 (DEFINITION of the family); at Z (r = L), F = 1 − L/r has dF = (L/r²)dr and σ(V, ·) = −C√(L/r)·dr, so dF = λ·σ(V, ·) with λ = (L/L²)/(−C√(L/L)). There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **Instance of** `residue_same_every_path` (`Proofs/General/Beyond.lean`). Lean [`residue_same_every_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L442); [the physics proof](../General/Beyond.md#residue_same_every_path). General derivation: CHECK-BEYOND 4.4 (with the derivation's T4.5); the worked example as an instance of it: `doc10\derive\BEYOND_GENERAL.md`, section 10, Example II.
>
> **What it proves.** λ = −1/(CL); and for every path through Z (every b ≠ 0), the residue of A's time, (e_C·b/C²)/(e_C²·λ·b) with e_C = 1, is −L/C, the same for every path.
>
> **What is under test.** None of Einstein's objects; the Lean names none.
>
> **Symbols.** λ, the number with dF = λ·σ(V, ·) at Z (`lam`); b = σ(V, ẋ), for a path with velocity ẋ through Z; e_C = 1.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | The setting: G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | λ = (L/L²)/(−C√(L/L)) | `hlam` | HC (C's description, its σ and V, at and below r = L) and HZ; named hypotheses past Z, none derived (NU-8) |
> | G3 | e_C = 1 | the argument `1` | DEFINITION of the family (let go at rest at infinite distance) |
>
> There is no difference between inside and outside L: r = L is named only because it is where f² = 0 here.
>
> **The general theorem's hypotheses, discharged.** C ≠ 0 (`S.hc`), e_C = 1 ≠ 0, λ ≠ 0 (λ = −1/(CL)), b ≠ 0 (`hb`): the case's arithmetic.
>
> **Derivation** (that the case meets the hypotheses).
>
> 1. [`setting_L_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/BeyondExamples.lean#L63): L > 0, so L/L² = 1/L and √(L/L) = 1: λ = (1/L)/(−C) = −1/(CL) (G2). So λ ≠ 0.
> 2. [`residue_same_every_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Beyond.lean#L442) with C ≠ 0, e_C = 1 ≠ 0 (G3), λ ≠ 0 and b ≠ 0: (1·b/C²)/(1²·λ·b) = 1/(C²·1·λ).
> 3. With step 1: 1/(C²·(−1/(CL))) = −L/C.
>
> **Result.** λ = −1/(CL), and for every b ≠ 0: (1·b/C²)/(1²·λ·b) = −L/C. ∎
>
> **What it means.** In Example II the logarithmic part of A's time at Z has the coefficient −L/C for every path that crosses Z, so the continuation of A's time with ln|·| is the same whichever path carries it there.
>
> **Where it meets established physics: the bridge, then the extension.** The premise it touches: one description laid over both sides of Z (E3).
> - *The bridge.* In general relativity's own description of the inside (HC, IMPORT, comparison side), at r = L, dF = λ·σ(V, ·) with λ = −1/(CL): the case's σ and V give the number of the general statement. There is no difference between inside and outside L.
> - *The extension.* The residue of A's time continued past Z is −L/C for every path through Z: one number, on HC and HZ, E3's form here. The burden is on that pair.
>
> **What it does not show.** As the docstring says it: G2 carries HC and HZ, none derived; the Lean takes λ as G2, the case's value, and does not compute it from σ and V. That λ is the same along each connected piece of Z where dF ≠ 0, for an arbitrary distribution, is [`residue_same_along_zero_set`](../General/Beyond.md#residue_same_along_zero_set).
>
> **How to calculate with it.**
>
> ```
> INPUT  e_C = 1;  at Z (r = L): dF = (L/r^2) dr,  sigma(V, .) = -C sqrt(L/r) dr      (HC, HZ)
>
> lambda  = (L/L^2) / (-C sqrt(L/L)) = -1/(C L)
> residue = 1 / (C^2 e_C lambda) = -L/C          # the same for every path through Z (every b not zero)
> # there is no difference between inside and outside L: r = L is named only because f^2 = 0 there
> ```
