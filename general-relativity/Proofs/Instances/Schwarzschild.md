# Physics proofs for `Schwarzschild.lean`, an instance of the general results of [`DoesNotImply.lean`](../General/DoesNotImply.md), [`ConservationGeneral.lean`](../ConservationGeneral.md), [`StillSolutions.lean`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean), [`Curvature.lean`](../General/Curvature.md) and [`FieldEquations.lean`](../General/FieldEquations.md)

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/Schwarzschild.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean)

One section per Lean proof, under the Lean proof's own name.

---

## `round_fixed_number_not_conserved`

The author (4 December 2026): "The case specific lean proof can ONLY use a generic lean proof and show that this is a valid example of the proof"

Lean proof: [line 360](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L360)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** One round arrangement every part of which is still, at the places outside its content, written on the labels of three distance coordinates (one time coordinate and three distance coordinates, the specific case the author allows). Its functions, each a DEFINITION of the case: the area radius on the case's rulers s = √(Σ_i w_i²) ([`gridRadius`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L81)); the clock rate f = √(1 − L/s) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L84)); the rulers h = 1 + ((1/f(s)² − 1)/s²)·w wᵀ ([`schwRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L103), the round rulers [`roundRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L99) with the factor [`schwClockR`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L94) along the force: own step ds/f along the force, and across it the sphere of area radius s); the places outside the content, s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L91)); the labels with s ≤ L ([`labelsNotCovered`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L108)), named only as the labels at which this clock rate is not positive: there is no difference between inside and outside L. With α = L and R = s, the clock rate and the rulers are Schwarzschild's printed (14) read in our variables (his g₄₄ read as the clock rate squared and his spatial part as our rulers: IMPORT, comparison side; `doc12\derive\SCHWARZSCHILD_COMPARED.md` section 4, check `reviews\CHECK-COMPARE-S.md`), and they are also the round instance of our own clock rate and rulers outside the content (`doc7\derive\ROUND_STAR.md` 4.2, 4.4; that clock rate enters `RoundStar.lean` as the case's datum, its uniqueness for given amounts being LO-14). The docstrings read L as 2G𝓜/C², the length of the amount 𝓜 in A's units; in the statements L is any positive number.
>
> **Instance of** `not_conserved_where_clock_ne_one` (`Proofs/General/DoesNotImply.lean`): Lean [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098), from [`conservedOn_fixed_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1082); the physics proofs [`not_conserved_where_clock_ne_one`](../General/DoesNotImply.md#not_conserved_where_clock_ne_one), [`conservedOn_fixed_iff`](../General/DoesNotImply.md#conservedOn_fixed_iff). General derivation: Document 2; `GR_PROMPT.md` section 2 (the one fixed number in every observer's law is conserved exactly where the clock rate is 1). The case's derivation: `SCHWARZSCHILD_COMPARED.md` 5.2 (a). The general theorem holds for every setting, every clock rate and every set of moments and places; this theorem applies it to the case and proves no physical step.
>
> **What it proves.** The one fixed number 𝓜 laid in the law of every observer on a platform outside the content of the round still body, with the case's clock rate √(1 − L/s), is not conserved on the places outside the content (at every moment): for every setting, every L > 0 and every R > 0.
>
> **What is under test.** Einstein's object (2), the one fixed number: here the reading "die eine Konstante α" of Schwarzschild's (14), laid in every observer's law (IMPORT, comparison side; stated in the statement, never assumed). It does not test his test, the zero covariant divergence, which passes for every metric ([`gr_test_passes_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029), [the physics proof](../BianchiGeneral.md#gr_test_passes_every_metric)); and it does not test object (3), his finished solution, which, read with its own clock, holds the variable 𝓜/f_p ([`schwarzschild_exterior_amount_over_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L627), below). It is no statement that a solution of his equations breaks the conservation laws.
>
> **Symbols.** S, the setting (G > 0, C > 0, 𝓜 > 0), of the type `Setting` the general theorem is stated with; p = (t, w), a moment and a place; f(p) = √(1 − L/s(w)), the clock rate of the still arrangement at every moment ([`stillClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1042)); m(p), the amount the law of the observer at p holds; conserved on a set D: f(p)·m(p) = 𝓜 at every p of D ([`ConservedOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L128)).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0 | `S` | DEFINITION (𝓜 the complete amount, A3.1) |
> | G2 | 0 < L | `hL` | DEFINITION of the case (read as 2G𝓜/C²; in the statement any positive number) |
> | G3 | 0 < R | `hR` | mathematics |
> | G4 | m(p) = 𝓜 at every moment and place: the one fixed number in every observer's law | the statement's `fun _ => S.M` | his object (2), the reading "die eine Konstante α" of (14): IMPORT, comparison side, the object tested |
> | G5 | conservation on a set: f·m = 𝓜 at every moment and place of it | [`ConservedOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L128) | DEFINITION (A3.3 with A3.2) |
> | G6 | the clock rate of the case at every moment, on all moments and the places s > R | `stillClock (roundClock L)`, `Set.univ ×ˢ outsideContent R` | DEFINITION of the case |
>
> The hypothesis of the general theorem discharged here: a moment and place of the set where the clock rate is not 1. No statement of general relativity is a premise; his object (2) is the object tested.
>
> **Derivation.**
>
> 1. *The place:* p = (0, (2R, 0, 0)). Its area radius is √((2R)²) = 2R, and 2R > R, so p is a moment and place of the set (arithmetic).
> 2. *Its clock rate is not 1:* f(p) = √(1 − L/(2R)), and L/(2R) > 0, so 1 − L/(2R) < 1. If 1 − L/(2R) > 0, its square root is below 1; if 1 − L/(2R) ≤ 0, Lean's square root gives 0, which is not 1. So f(p) ≠ 1 (calculus).
> 3. [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098) ([the physics proof](../General/DoesNotImply.md#not_conserved_where_clock_ne_one)), with its hypothesis met by steps 1 and 2: with the one fixed number 𝓜 in every observer's law, the amount is not conserved on any set that holds a moment and place where the clock rate is not 1 (it rests on [`conservedOn_fixed_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1082): conserved exactly where the clock rate is 1, since f·𝓜 = 𝓜 with 𝓜 ≠ 0 forces f = 1).
>
> **Result.** For every setting, every L > 0 and every R > 0: &nbsp; not (f(p)·𝓜 = 𝓜 at every moment and place p with s > R), with f = √(1 − L/s). ∎
>
> **What it means.** Laid in the law of every observer on a platform outside the content, Schwarzschild's constant, read as a fixed amount the same for every observer, is not conserved: every such observer has a clock rate below 1, and f·𝓜 is then not 𝓜. The amount each of them holds under the conservation laws is 𝓜/f ([`round_variable_conserved`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L396), below).
>
> **The premise of general relativity this touches.** One number for the amount of energy, the same for every observer (Document 6, E1). By this theorem, that number laid in the law of every observer on a platform outside the content is not conserved there. Einstein's definition of conservation is incomplete: it holds only where the integral of f · dr, the work that changes the motion included, is zero between all objects of the frame of the calculation, at infinite distance its instance, with nothing moving relative to that frame and nothing changing during the time light takes between the parts. Between any platform at finite distance and infinite distance the first of these does not hold. The burden is on the premise.
>
> **The observation that could decide.** As `SCHWARZSCHILD_COMPARED.md` section 7, row 2, and 9 (a) name it: the holding acceleration g read on a platform at area radius R, against G𝓜 fixed from an orbit in A's time: g·R²/(G𝓜) = 1/f(R) (the conservation laws, and his solution read with its own clock) against 1 (the one number in the observer's law, his (7a)). It decides between the definitions of conservation; it cannot decide between his solution and ours.
>
> **What it does not show.** As the Lean file states it: for R < L the set also holds labels with 1 − L/s ≤ 0, at which Lean's square root gives 0, no clock rate of the case; the statement holds there too, and it is read as the case for L ≤ R (as `round_variable_conserved` asks), where the place used has 0 < f < 1. Nothing about a solution of Einstein's equations: the solution, read with its own clock, is `schwarzschild_exterior_amount_over_clock`.
>
> **How to calculate with it.**
>
> ```
> INPUT  L > 0, R > 0; the one fixed number M laid in every observer's law
> f(w)     := sqrt(1 - L / s(w)),   s(w) = sqrt(sum_i w_i^2)
> at the place (2R, 0, 0):  f = sqrt(1 - L/(2R)) < 1,  so  f * M differs from M
> conserved exactly where f = 1   (conservedOn_fixed_iff): nowhere outside the content
> ```

---

## `round_variable_conserved`

Lean proof: [line 396](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L396)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement at the places outside its content, the clock rate f = √(1 − L/s) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L84)), the places s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L91)), now with 0 < L ≤ R. With α = L and R = s, this clock rate is that of Schwarzschild's (14) read with its own clock (IMPORT, comparison side, for that reading only). L ≤ R is the case's: his (14) read in our variables gives a positive clock rate only at area radius above L, and there is no difference between inside and outside L.
>
> **Instance of** `conservedOn_iff_law_holds_amountRead` (`Proofs/ConservationGeneral.lean`): Lean [`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L172); [the physics proof](../ConservationGeneral.md#conservedOn_iff_law_holds_amountRead). General derivation: A3.3 (`GR_PROMPT.md` section 4: each observer's law holds 𝓜/f). The case's derivation: `SCHWARZSCHILD_COMPARED.md` 5.2 (a).
>
> **What it proves.** For every setting and every 0 < L ≤ R: every observer on a platform outside the content holding 𝓜/f (A3.3) is conservation there: f·(𝓜/f) = 𝓜 at every moment and every place with s > R.
>
> **What is under test.** None of Einstein's objects as such: it is the variable 𝓜/f of A3.3 with the case's clock rate. The docstring says it in so many words: it holds for every clock rate with f ≠ 0, and it does not itself state that the observers of his solution hold 𝓜/f; that they do, through the totals over every box around the whole source, is [`schwarzschild_exterior_amount_over_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L627), below.
>
> **Symbols.** As in the first section; the amount each observer reads, 𝓜/f(p) ([`amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L133)).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0 | `S` | DEFINITION (A3.1) |
> | G2 | 0 < L; L ≤ R | `hL`, `hLR` | DEFINITION of the case; L ≤ R a condition on the clock rate (there is no difference between inside and outside L) |
> | G3 | m(p) = 𝓜/f(p): each observer on a platform holds the amount as it reads it | `amountRead S (stillClock (roundClock L))` | A3.3 (DEFINITION) |
> | G4 | the clock rate of the case, and the set: all moments, the places s > R | `stillClock (roundClock L)`, `Set.univ ×ˢ outsideContent R` | DEFINITION of the case; the clock rate of (14) read with its own clock: IMPORT, comparison side, for that reading only |
>
> The hypothesis of the general theorem discharged here: f(p) ≠ 0 on the places outside the content. No statement of general relativity is a premise.
>
> **Derivation.**
>
> 1. *f ≠ 0 outside the content:* at every place with s > R, s > R ≥ L > 0, so L/s < 1 and 1 − L/s > 0; its square root is positive (calculus).
> 2. [`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L172) ([the physics proof](../ConservationGeneral.md#conservedOn_iff_law_holds_amountRead)), with step 1: conservation on the set holds exactly when every observer's law there holds 𝓜/f. The law of G3 holds 𝓜/f by its definition, so conservation holds.
>
> **Result.** For every setting and every 0 < L ≤ R: &nbsp; f(p)·(𝓜/f(p)) = 𝓜 at every moment and place p with s > R. ∎
>
> **What it means.** Outside the content, with each observer's law holding the amount as that observer reads it, the amount is conserved at every place: the variable 𝓜/f, not the one fixed number of the first section.
>
> **The premise of general relativity this touches.** One number for the amount of energy, the same for every observer (Document 6, E1). Here each observer's law holds a different number, 𝓜/f, and that is conservation. The burden is on the premise.
>
> **The observation that could decide.** As in the first section (`SCHWARZSCHILD_COMPARED.md` section 7, row 2): g·R²/(G𝓜) = 1/f(R) against 1; it separates the definitions of conservation, not his solution from ours.
>
> **What it does not show.** That the observers of his solution hold 𝓜/f: that is `schwarzschild_exterior_amount_over_clock`. The statement holds for every clock rate with f ≠ 0 on the set.
>
> **How to calculate with it.**
>
> ```
> INPUT  0 < L <= R; a place w with s(w) > R
> f(w) := sqrt(1 - L / s(w))  > 0
> m(w) := M / f(w)                   # the amount the observer on the platform at w reads
> f(w) * m(w) = M                    # conserved at every place outside the content
> ```

---

## `direction2_fixed_number_not_conserved`

Lean proof: [line 422](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L422)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement at the places outside its content, s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L91)), 0 < L, 0 < R (there is no difference between inside and outside L). The clock rate here is 1 − L/(2s) ([`fixedClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L88)): what our derivation gives with his one fixed number 𝓜 in every observer's law and the bridge's rulers (`SCHWARZSCHILD_COMPARED.md` 6.2, reading (A)). It is the case's datum here: the step that gives it (his number in the law of the observers on each sphere, g·s² = G𝓜, with the clock step and the bridge's rulers Y = f) is 6.2's, not a statement of this file.
>
> **Instance of** `not_conserved_where_clock_ne_one` (`Proofs/General/DoesNotImply.lean`): Lean [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098); [the physics proof](../General/DoesNotImply.md#not_conserved_where_clock_ne_one). General derivation: Document 2; `SCHWARZSCHILD_COMPARED.md` 6.1, GD-2 (i). The case's derivation: `SCHWARZSCHILD_COMPARED.md` 6.2.
>
> **What it proves.** Direction 2: with his one fixed number 𝓜 in every observer's law (his object (2), put into our derivation: the hypothesis under test) and the clock rate 1 − L/(2s) it gives, the amount in every observer's law, 𝓜, is not conserved on the places outside the content: for every setting, every L > 0 and every R > 0.
>
> **What is under test.** Einstein's object (2), the one fixed number, put into our derivation in the place of A3.3 (IMPORT, comparison side, as the hypothesis under test). Not his test; not a solution of his equations. The same law with every rulers, against his time–time equation for empty space, is [`round_fixed_number_not_empty`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/FieldEquationsCompared.lean#L438) ([the physics proof](./FieldEquationsCompared.md#round_fixed_number_not_empty); `Proofs/Instances/FieldEquationsCompared.lean`, with m = L/2).
>
> **Symbols.** As in the first section, with the clock rate 1 − L/(2s) at every moment.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0 | `S` | DEFINITION (A3.1) |
> | G2 | 0 < L; 0 < R | `hL`, `hR` | DEFINITION of the case; mathematics |
> | G3 | m(p) = 𝓜 at every moment and place | the statement's `fun _ => S.M` | his object (2) put into our derivation: IMPORT, comparison side, the hypothesis under test |
> | G4 | the clock rate 1 − L/(2s) at every moment, on all moments and the places s > R | `stillClock (fixedClock L)`, `Set.univ ×ˢ outsideContent R` | DEFINITION of the case (the outcome of `SCHWARZSCHILD_COMPARED.md` 6.2, reading (A); not derived in this file) |
>
> The hypothesis of the general theorem discharged here: a moment and place of the set where the clock rate is not 1.
>
> **Derivation.**
>
> 1. *The place:* p = (0, (2R, 0, 0)), with area radius 2R > R (arithmetic).
> 2. *Its clock rate is not 1:* 1 − L/(2·2R) = 1 − L/(4R), and L/(4R) > 0, so it is not 1 (arithmetic).
> 3. [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098) ([the physics proof](../General/DoesNotImply.md#not_conserved_where_clock_ne_one)), with steps 1 and 2: not conserved on the set.
>
> **Result.** For every setting, every L > 0 and every R > 0: &nbsp; not (f(p)·𝓜 = 𝓜 at every moment and place p with s > R), with f = 1 − L/(2s). ∎
>
> **What it means.** His definition of conservation put into our derivation does not give back his solution: it gives the clock rate 1 − L/(2s), and with it the amount the definition puts in every observer's law is not conserved outside the content. The statement holds for every clock rate that is not 1 at a place outside the content.
>
> **The premise of general relativity this touches.** That the one number Einstein's derivation fixes "für eine erste Näherung" (1915, p. 833; `GR_PROMPT.md` section 1) and Schwarzschild's finished solution's α describe the same amount for every observer (`SCHWARZSCHILD_COMPARED.md` 6.3; Document 6, E1). Put into the law that fixes the clock rate, the one number gives a clock rate whose amount is not conserved at any finite area radius. The burden is on the premise.
>
> **The observation that could decide.** As in the first section (`SCHWARZSCHILD_COMPARED.md` section 7, row 2; 9 (a)).
>
> **What it does not show.** The step that gives the clock rate 1 − L/(2s) (`SCHWARZSCHILD_COMPARED.md` 6.2; not a statement of this file); that this clock rate is not a solution of his equation for empty space (that is `round_fixed_number_not_empty`, for every rulers).
>
> **How to calculate with it.**
>
> ```
> INPUT  L > 0, R > 0; his one fixed number M in every observer's law
> f(w) := 1 - L / (2 s(w))           # our derivation with his amount and the bridge's rulers (6.2 (A))
> at s = 2R:  f = 1 - L/(4R), not 1,  so  f * M differs from M: not conserved
> ```

---

## `round_fixed_number_not_conserved_at_every_place`

Lean proof: [line 455](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L455)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: the clock rate f = √(1 − L/s) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L84)), the places s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L91)), now with 0 < L and 0 ≤ R (there is no difference between inside and outside L).
>
> **Instance of** `not_conserved_where_clock_ne_one` (`Proofs/General/DoesNotImply.lean`): Lean [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098); [the physics proof](../General/DoesNotImply.md#not_conserved_where_clock_ne_one). The case's derivation: `SCHWARZSCHILD_COMPARED.md` 6.2 ("at no finite area radius").
>
> **What it proves.** With the one fixed number 𝓜 in the law of every observer on a platform and the case's clock rate, the amount is not conserved on any set of moments and places that holds a place outside the content, at whatever area radius.
>
> **Which theorem it extends, and how.** [`round_fixed_number_not_conserved`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L360) states it on the whole set of places outside the content, using the place at area radius 2R. This theorem states it for every set D that holds a moment and place outside the content, at the place D holds: the form at every place. It asks R ≥ 0 in place of R > 0. Nothing of the first section is weakened.
>
> **What is under test.** As in the first section: Einstein's object (2), the one fixed number (IMPORT, comparison side, the object tested).
>
> **Symbols.** As in the first section; D, any set of moments and places.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0 | `S` | DEFINITION (A3.1) |
> | G2 | 0 < L; 0 ≤ R | `hL`, `hR` | DEFINITION of the case; mathematics |
> | G3 | D holds a moment and place p whose place has s > R | `hD` | mathematics |
> | G4 | m = 𝓜 at every moment and place | the statement's `fun _ => S.M` | his object (2): IMPORT, comparison side, the object tested |
>
> **Derivation.**
>
> 1. *The place p of G3:* s(p) > R ≥ 0, so s(p) > 0 and L/s(p) > 0; 1 − L/s(p) < 1, so f(p) = √(1 − L/s(p)) is below 1 (or 0, where 1 − L/s(p) ≤ 0): f(p) ≠ 1 (calculus).
> 2. [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098) ([the physics proof](../General/DoesNotImply.md#not_conserved_where_clock_ne_one)) with step 1: not conserved on D.
>
> **Result.** For every setting, every L > 0, every R ≥ 0 and every set D with G3: &nbsp; not (f·𝓜 = 𝓜 at every moment and place of D), with f = √(1 − L/s). ∎
>
> **What it means.** At no place outside the content, at whatever area radius, is the one fixed number the amount the conservation laws put in the law of the observer on a platform there.
>
> **The premise of general relativity this touches.** As in the first section: one number for the amount of energy, the same for every observer (Document 6, E1). The burden is on the premise.
>
> **The observation that could decide.** As in the first section.
>
> **How to calculate with it.**
>
> ```
> INPUT  L > 0; any place w outside the content (s(w) > R >= 0)
> f(w) = sqrt(1 - L / s(w)) differs from 1,  so  f(w) * M differs from M at w
> ```

---

## `direction2_fixed_number_not_conserved_at_every_place`

Lean proof: [line 483](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L483)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the section `direction2_fixed_number_not_conserved`: the clock rate 1 − L/(2s) ([`fixedClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L88); `SCHWARZSCHILD_COMPARED.md` 6.2, reading (A)), the places s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L91)), with 0 < L and 0 ≤ R (there is no difference between inside and outside L).
>
> **Instance of** `not_conserved_where_clock_ne_one` (`Proofs/General/DoesNotImply.lean`): Lean [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098); [the physics proof](../General/DoesNotImply.md#not_conserved_where_clock_ne_one). The case's derivation: `SCHWARZSCHILD_COMPARED.md` 6.2 ("at no finite area radius").
>
> **What it proves.** With his one fixed number 𝓜 in every observer's law and the clock rate 1 − L/(2s), the amount is not conserved on any set of moments and places that holds a place outside the content, at whatever area radius.
>
> **Which theorem it extends, and how.** [`direction2_fixed_number_not_conserved`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L422) states it on the whole set of places outside the content, at the place of area radius 2R; this theorem states it for every set D that holds a moment and place outside the content, with R ≥ 0. Nothing is weakened.
>
> **What is under test.** As in `direction2_fixed_number_not_conserved`: Einstein's object (2) put into our derivation (IMPORT, comparison side, the hypothesis under test).
>
> **Symbols.** As in the first section; D, any set of moments and places.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0 | `S` | DEFINITION (A3.1) |
> | G2 | 0 < L; 0 ≤ R | `hL`, `hR` | DEFINITION of the case; mathematics |
> | G3 | D holds a moment and place whose place has s > R | `hD` | mathematics |
> | G4 | m = 𝓜 at every moment and place, with the clock rate 1 − L/(2s) | `fun _ => S.M`, `stillClock (fixedClock L)` | his object (2) put into our derivation (IMPORT, comparison side); the clock rate a DEFINITION of the case |
>
> **Derivation.**
>
> 1. *The place of G3:* s > R ≥ 0, so L/(2s) > 0 and 1 − L/(2s) ≠ 1 (arithmetic).
> 2. [`not_conserved_where_clock_ne_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098) ([the physics proof](../General/DoesNotImply.md#not_conserved_where_clock_ne_one)) with step 1: not conserved on D.
>
> **Result.** For every setting, every L > 0, every R ≥ 0 and every set D with G3: &nbsp; not (f·𝓜 = 𝓜 at every moment and place of D), with f = 1 − L/(2s). ∎
>
> **What it means.** With his definition put into our derivation, the amount is not conserved at any finite area radius outside the content.
>
> **The premise of general relativity this touches.** As in `direction2_fixed_number_not_conserved`. The burden is on the premise.
>
> **The observation that could decide.** As in the first section.
>
> **How to calculate with it.**
>
> ```
> INPUT  L > 0; any place w outside the content (s(w) > R >= 0)
> f(w) = 1 - L / (2 s(w)) differs from 1,  so  f(w) * M differs from M at w
> ```

---

## `schwarzschild_exterior_empty`

Lean proof: [line 512](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L512)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: the clock rate f = √(1 − L/s) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L84)) and the rulers h = 1 + ((1/f² − 1)/s²)·w wᵀ ([`schwRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L103)), Schwarzschild's (14) in our variables (IMPORT, comparison side), on the places with area radius above L ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L91) at L); the labels with s ≤ L ([`labelsNotCovered`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L108)) are named only as the labels at which this clock rate is not positive: there is no difference between inside and outside L.
>
> **Instance of** `ricci_00` (`Proofs/General/Curvature.lean`), with `laplacian_divergence_form` (`Proofs/General/FieldEquations.lean`): Lean [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694), [`laplacian_divergence_form`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L320); their physics proofs: `ricci_00` is a step of [`still_metric_curvature`](../General/Curvature.md#still_metric_curvature) and of [`conserved_iff_clock_curvature_totals`](../General/FieldEquations.md#conserved_iff_clock_curvature_totals) (its step 7), and `laplacian_divergence_form` is Part 1 of the latter. General derivation: Document 6, 3.1 (R₀₀ = C²f·Δ_h f for every clock rate and every rulers of the class). The case's derivation: `SCHWARZSCHILD_COMPARED.md` 5.1 (his c) is Δ_h f = 0).
>
> **What it proves.** For every C ≠ 0 and L > 0: the case's clock rate √(1 − L/s) and rulers are of the class `StillArrangement` on the places with area radius above L, and the time–time Ricci component of −C²f²dT² + h is zero at every moment and every such place: his equation for empty space holds there in its time–time component, with his time–time component read as −C²f² (IMPORT, comparison side).
>
> **What is under test.** Einstein's object (3), his finished solution, read with its own clock, in the time–time component of his equation for empty space. It is not a result for or against his equations, and it says nothing of his test or of his one fixed number.
>
> **Symbols.** As in the first section; [`StillArrangement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L428); the metric −C²f²dT² + h ([`arrangementMetric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L970)); R₀₀ at the moment t₀ and the label x, its time–time Ricci component (`ricci`); Δ_h f = h^{ab}∇_a∇_b f ([`lapRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L196)).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0 | `hC` | mathematics |
> | G2 | 0 < L | `hL` | DEFINITION of the case |
> | G3 | the case's clock rate and rulers | `roundClock L`, `schwRulers L` | DEFINITION of the case; as his (14) in our variables, IMPORT, comparison side |
> | G4 | R₀₀ of −C²f²dT² + h read as his time–time component | the conclusion's `ricci (arrangementMetric …) … 0 0` | the reading of his time–time component as −C²f²: IMPORT, comparison side |
>
> The hypotheses of the general theorems discharged here: the class (calculus); Δ_h f = 0 at every place with s > L (calculus). No step of ours rests on a line of his.
>
> **Derivation.**
>
> 1. *The class* ([`StillArrangement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L428)), met by the case because (calculus on its functions): the set s > L is open ([`isOpen_outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L118)); r ↦ √(1 − L/r) has three continuous derivatives on r > L ([`schwClockR_contDiffOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L277)) and s is smooth where it is positive ([`contDiffAt_gridRadius`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L124)), so f and each h_ij have three continuous derivatives there; f > 0 ([`schwClockR_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L270)); h is symmetric positive definite: v·hv = (|v|² − (w·v)²/s²) + (w·v)²/(f²s²), the first part ≥ 0 by the Cauchy–Schwarz inequality and the whole > 0 for v ≠ 0 ([`roundRulers_posDef`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L193)).
> 2. *The readings vector of the case:* √(det h)·h⁻¹df = (Y·F′/s)·w for round rulers with the factor Y and a clock rate F(s) ([`field_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L303): det h = 1/Y² ([`roundRulers_det`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L171)), h⁻¹ = 1 + ((Y² − 1)/s²)·w wᵀ ([`roundRulers_inv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L182))). With Y = f and f′ = L/(2s²f) ([`schwClockR_hasDerivAt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L287)), Y·f′/s = (L/2)/s³: the readings vector is (L/2)·w/s³ at every place with s > L (calculus).
> 3. *Its divergence:* for a radial field G(s)·w the divergence is s·G′(s) + 3G(s) ([`div_radial`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L245)); with G = (L/2)/s³, G′ = −3(L/2)/s⁴ ([`hasDerivAt_inv_cube`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L322)), so s·G′ + 3G = 0 (calculus).
> 4. [`laplacian_divergence_form`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L320), first conjunct ([the physics proof](../General/FieldEquations.md#conserved_iff_clock_curvature_totals), Part 1), with the class of step 1: Δ_h f = (1/√(det h))·Σ_i ∂_i(√(det h)·Σ_j h^{ij}∂_j f). By steps 2 and 3, Δ_h f = 0 at every place with s > L.
> 5. [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694) with the class: R₀₀ = C²f·Δ_h f at every moment and every place of the open set. A label not in the set s ≤ L is a place of that set ([`outside_of_not_covered`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L331)), so R₀₀ = C²f·0 = 0 there.
>
> **Result.** For every C ≠ 0 and L > 0: &nbsp; the case's clock rate and rulers are of the class `StillArrangement` on the places with s > L; and for every moment t₀ and every label x with s(x) > L, &nbsp; R₀₀(t₀, x) = 0 &nbsp; for −C²f²dT² + h. ∎
>
> **What it means.** Read with its own clock, Schwarzschild's finished solution meets his equation for empty space in its time–time component at every place where its clock rate is positive; in our terms, Δ_h f = 0 there, the conservation condition for a region that holds no energy (`SCHWARZSCHILD_COMPARED.md` 5.1: his c) is Δ_h f = 0). It is the hypothesis (E) of the two theorems below, met by the case.
>
> **The premise of general relativity this touches.** One number for the amount of energy, the same for every observer (Document 6, E1), as the module text names it for the theorems on object (3). This theorem carries no amount: it states his equation for empty space, time–time component, on the case. That the case's functions and his (14) agree outside the content is not a result.
>
> **The observation that could decide.** None is named for this statement: outside the content the clock rate and the rulers of the round instance and of his (14) are the same functions (`SCHWARZSCHILD_COMPARED.md` section 7, row 1: "none: the same functions").
>
> **What it does not show.** The other components of his equation for empty space (only R₀₀ is stated); anything at the labels with s ≤ L, where this clock rate is not positive.
>
> **How to calculate with it.**
>
> ```
> INPUT  C not 0, L > 0; a place w with s = |w| > L
> f       := sqrt(1 - L/s);   f' = L / (2 s^2 f)
> readings vector  sqrt(det h) h^-1 df = (f f' / s) w = (L/2) w / s^3
> divergence of G(s) w = s G' + 3 G = 0   for G = (L/2)/s^3
> Lap_h f = 0;   R_00 = C^2 f Lap_h f = 0
> ```

---

## `schwarzschild_exterior_totals_converge`

Lean proof: [line 589](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L589)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the section above: the clock rate √(1 − L/s) and the rulers of his (14) in our variables (IMPORT, comparison side), the labels with s ≤ L named only as the labels at which this clock rate is not positive ([`labelsNotCovered`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L108)); there is no difference between inside and outside L. The box [−2L, 2L]³ is any box around those labels.
>
> **Instance of** `readings_same_around_source` (`Proofs/General/StillSolutions.lean`): Lean [`readings_same_around_source`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L272), a step of [`still_solution_amount_over_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L373); no physics-proof page of `StillSolutions.lean` is on file yet. General derivation: Document 3, 3.5 (iv); `doc3\derive\CE_I.md` 3.6, check `reviews\CHECK-CE-I.md` 3.4.
>
> **What it proves.** For every C ≠ 0, L > 0, every G and every sequence of boxes [A_n, B_n] that holds every label from some step on: the totals of the converted readings over the faces, divided by 4πG, converge, to the total over the box [−2L, 2L]³ divided by 4πG. So hypothesis (N) of `still_solution_amount_over_clock` is met by this case with that number as 𝓜: (N) is not empty here.
>
> **What is under test.** Einstein's object (3), his finished solution, read with its own clock, and only its totals. Not a result for or against his equations.
>
> **Symbols.** As in the section above; the total of the converted readings over the faces of a box ([`boxReadings`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L373)).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0; 0 < L; G any | `hC`, `hL`, `G` | mathematics; DEFINITION of the case; mathematics |
> | G2 | every label lies in [A_n, B_n] from some step n on | `hexh` | mathematics (the boxes reach infinite distance) |
>
> The hypotheses of the general theorem discharged here: the class and (E) (R₀₀ = 0 outside the labels with s ≤ L, at a moment), by `schwarzschild_exterior_empty`; every label not in that set is a place of the open set; that set lies inside the open box (−2L, 2L)³. His equation for empty space and the reading of his time–time component are IMPORTS on the comparison side, through (E).
>
> **Derivation.**
>
> 1. [`schwarzschild_exterior_empty`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L512), above: the class on s > L, and (E) at the moment 0.
> 2. A label not in the set s ≤ L is a place of the open set ([`outside_of_not_covered`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L331)).
> 3. Every label with s ≤ L has |x_i| ≤ s ≤ L < 2L for each i, so it lies inside the open box (−2L, 2L)³ ([`labelsNotCovered_in_box`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L338); calculus).
> 4. By G2 at the corners, from some step on [A_n, B_n] holds [−2L, 2L]³; [`readings_same_around_source`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L272), with steps 1 to 3, gives the same total of readings over its faces as over the faces of [−2L, 2L]³.
> 5. So the sequence of totals, divided by 4πG, is constant from some step on, and converges to that value.
>
> **Result.** For every C ≠ 0, L > 0, G and every sequence of boxes with G2: &nbsp; boxReadings(A_n, B_n)/(4πG) → boxReadings([−2L, 2L]³)/(4πG). ∎
>
> **What it means.** For his finished solution read with its own clock, the total of the converted readings over a box that holds every place where the clock rate is not positive is the same for every such box, and the totals over boxes that grow to infinite distance converge to it. Hypothesis (N) of the general theorem is met with that number as the amount.
>
> **The premise of general relativity this touches.** One fixed number for the amount of energy, the same for every observer (Document 6, E1), as the module text names it. This theorem gives the number (N) holds, in A's units; the next theorem shows what each observer then holds. The burden is on the premise.
>
> **The observation that could decide.** None separates a still solution from the conservation laws through the totals over boxes around the whole source: a solution of his equations can be tested against them only where something moves or changes in time, or for observers in motion in it (`StillSolutions.lean`, its module text; `CE_I.md` 3.6).
>
> **What it does not show.** As the Lean file states it: the value of that total, 2πLC², is not computed in this file (the face integrals of the field (L/2)·w/s³).
>
> **How to calculate with it.**
>
> ```
> INPUT  C not 0, L > 0, G; boxes [A_n, B_n] growing to hold every label
> K := { labels with s <= L }       # inside the open box (-2L, 2L)^3
> for n large:  boxReadings(A_n, B_n) = boxReadings([-2L, 2L]^3)
> boxReadings(A_n, B_n) / (4 pi G)  ->  boxReadings([-2L, 2L]^3) / (4 pi G)
> ```

---

## `schwarzschild_exterior_amount_over_clock`

Lean proof: [line 627](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L627)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in `schwarzschild_exterior_empty`: Schwarzschild's finished solution read with its own clock, the clock rate √(1 − L/s) and the rulers of his (14) in our variables (IMPORT, comparison side); K, the set of labels with s ≤ L ([`labelsNotCovered`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L108)), named only as the labels at which this clock rate is not positive: there is no difference between inside and outside L.
>
> **Instance of** `still_solution_amount_over_clock` (`Proofs/General/StillSolutions.lean`): Lean [`still_solution_amount_over_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L373); no physics-proof page of `StillSolutions.lean` is on file yet. General derivation: Document 3, 3.5 (iv); `doc3\derive\CE_I.md` 3.6, check `reviews\CHECK-CE-I.md` 3.4. I-1 of `reviews\LEAN-OPEN.md`. The case's derivation: `SCHWARZSCHILD_COMPARED.md` 5.2 (a).
>
> **What it proves.** For every C ≠ 0, L > 0, every moment t₀, every G and 𝓜, and every sequence of boxes that holds every label from some step on: if (N) the totals over the boxes, divided by 4πG, tend to 𝓜, then (i) every box and every other box whose interiors hold K have the same total; and (ii) for every such box and every observer on a platform with clock rate f_p > 0, f_p·m_V(p) = 𝓜 and m_V(p) = 𝓜/f_p, with m_V(p) the amount p reads inside the box.
>
> **What is under test.** Einstein's object (3), his finished solution, and only its totals; it is not a result for or against his equations. It shows that his solution, read with its own clock, holds the variable 𝓜/f_p through its totals, not the one fixed number. It does not test his test or his one fixed number, and it says nothing of a solution where something moves or changes in time.
>
> **Symbols.** As in the sections above; 𝓜 (`M`), the limit of the totals; m_V(p) = boxReadings/(4πG·f_p) ([`amountReadBox`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L384)).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0; 0 < L; t₀, G, 𝓜 any | `hC`, `hL`, `t₀`, `G`, `M` | mathematics; DEFINITION of the case |
> | G2 | every label lies in [A_n, B_n] from some step on | `hexh` | mathematics |
> | G3 | (N): boxReadings(A_n, B_n)/(4πG) → 𝓜 | `hN` | OBSERVED: the law of gravity at infinite distance in the form of totals over boxes; met, with the number of `schwarzschild_exterior_totals_converge` |
> | G4 | m_V(p), the amount p reads inside V through the readings on its boundary | [`amountReadBox`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L384) | DEFINITION (A3.2); its reading as the amount inside is law (T) on the boundary (H-P, HINT), as in the general theorem |
>
> The hypotheses of the general theorem discharged here: the class and `hKU` (the places outside K are the places with area radius above L); (E), the time–time Ricci component zero outside K at t₀, by `schwarzschild_exterior_empty` (calculus, `ricci_00`). Kept as a hypothesis: (N), OBSERVED. His equation for empty space and the reading of his time–time component are IMPORTS on the comparison side, through (E).
>
> **Derivation.**
>
> 1. [`schwarzschild_exterior_empty`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L512), above: the class on the places with s > L, and (E) at t₀.
> 2. *`hKU`:* a label not in K is a place of the open set ([`outside_of_not_covered`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/Schwarzschild.lean#L331)).
> 3. [`still_solution_amount_over_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/StillSolutions.lean#L373), with steps 1 and 2, G2 and G3, gives (i) and (ii) for the case.
>
> **Result.** For every C ≠ 0, L > 0, t₀, G, 𝓜 and every sequence of boxes with G2 and G3: (i) for all boxes [a, b] and [a′, b′] (a ≤ b, a′ ≤ b′) whose interiors hold K, boxReadings(a, b) = boxReadings(a′, b′); (ii) for every box [a, b] whose interior holds K and every f_p > 0: f_p·m_V(p) = 𝓜 and m_V(p) = 𝓜/f_p. ∎
>
> **What it means.** Schwarzschild's finished solution, read with its own clock, gives every observer on a platform the amount 𝓜/f_p around the whole source: the amount the conservation laws put in each observer's law (A3.3), not the one fixed number for every observer. So the totals around the whole source cannot separate his still solution from the conservation laws.
>
> **The premise of general relativity this touches.** One fixed number 𝓜 for every observer (Document 6, E1). The totals of his own solution give each observer 𝓜/f_p. Where his solution and the conservation laws give the same amount, that agreement is not a result; the burden is on the premise that the amount is one number for every observer.
>
> **The observation that could decide.** For his still solution, none through the totals around the whole source (this theorem). A solution of his equations can be tested against the conservation laws only where something moves or changes in time, or for observers in motion in it (`StillSolutions.lean`, its module text; `CE_I.md` 3.6). Between the two definitions, as in the first section: g·R²/(G𝓜) = 1/f(R) against 1.
>
> **What it does not show.** As the Lean file states it: the value of the total over a box, 2πLC² (so 𝓜 = LC²/(2G), his α = 2G𝓜/C² read through the law at infinite distance): the face integrals of the field (L/2)·w/s³ are not computed in this file. The general theorem carries boxes of labels; its derivation states the result for every closed surface around the source (`StillSolutions.lean`, its module text: narrower than the derivation in that one respect).
>
> **How to calculate with it.**
>
> ```
> INPUT  his solution read with its own clock: f = sqrt(1 - L/s), the rulers of (14) in our variables
>        (N): the totals over boxes growing to infinite distance, divided by 4 pi G, tend to M
> for every box V around K = { s <= L } and every observer on a platform, f_p > 0:
>     m_V(p) = boxReadings(V) / (4 pi G f_p) = M / f_p,    f_p * m_V(p) = M
> ```
