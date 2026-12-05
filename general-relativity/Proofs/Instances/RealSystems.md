# Physics proofs for `RealSystems.lean`, an instance of the general results of [`Circumstances.lean`](../General/Circumstances.md), [`Motion.lean`](../General/Motion.md) and [`RulersAll.lean`](../General/RulersAll.md)

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/RealSystems.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean)

One section per Lean proof, under the Lean proof's own name.

---

## `surface_number_fixed_at_infinity_not_amount`

The author (4 December 2026): "The limitations of the definition of conservaton used in the formulas are hard to spot and make it easy to use the field equation in situations where the definition does not apply."

The author (4 December 2026): "All physics must be CLEARLY shown to be a specific worked examples of a general phyics derivation. It must link to the derivation"

Lean proof: [line 97](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L97)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** The observer on a platform (velocity zero relative to the platform) at a place p of the surface of a round body every part of which is still, at a moment T, with the round instance's clock rate f(T, p) = √(1 − L/R) (`doc7\derive\ROUND_STAR.md` 4.2; there is no difference between inside and outside L). The case's data are L and R with 0 < L < R. In the document's worked examples they are the values of the surfaces of its section 4 (`doc9\derive\REAL_SYSTEMS.md`), evaluated by the derivation's scripts; those numbers are not Lean statements.
>
> **Instance of** [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419) (`Proofs/General/Circumstances.lean`), conjunct (iv): [the physics proof](../General/Circumstances.md#fixed_amount_conserved_iff_fdr_zero); the general derivation `doc3\derive\CIRC_I_GENERAL.md` (section 5, C1; its section 7). The case's derivation: `doc9\derive\REAL_SYSTEMS.md` sections 4 and 8 (item 1), checked in `reviews\CHECK-REAL.md` (section 8).
>
> **A SPECIFIC case** (the docstring's label): the round instance's clock rate at the surface is the worked example's data; the general theorem is applied to it with the set of members D = {(T, p, 0)}, and its hypotheses are discharged by the arithmetic of the case.
>
> **What it proves.** For every real inner-product space of places, every setting S, every clock rate f of the moment and the place in A's units, every moment T, every place p and all reals L, R with 0 < L < R and f(T, p) = √(1 − L/R): the number fixed at infinite distance, 𝓜, is not the amount in the law of the observer on a platform at p at T; and in A's units that observer's law, read with it, is off by 𝓜·(√(1 − L/R) − 1).
>
> **What is under test.** Einstein's object (2), his one number for the amount of energy, fixed at infinite distance (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)), comparison side. Not his test ∇_μT^μν = 0, which passes for every metric, and not a solution of his equations.
>
> **Symbols.**
> - S: the setting, with the constants G > 0, C > 0 and 𝓜 > 0, 𝓜 the complete amount of energy (A3.1) in the units of A, the observer at infinite distance.
> - f(T, y): the clock rate of the observer on a platform at the place y at the moment T, in A's units.
> - An observer O: a moment, a place and a velocity u_O relative to the observer on the platform at that place at that moment. Its clock rate in A's units is f_O = f(O's moment, O's place)/γ(u_O) (definition [`obsClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L302)), with γ(u) = 1/√(1 − \|u\|²/C²) (definition [`energyFactor`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L527)).
> - ConservedAmong S f_O m D: for every member O of D, f_O·m(O) = 𝓜 (definition [`ConservedAmong`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L166): A3.3 for the members of D).
> - L, R: the case's data, read in the round instance as L = 2G𝓜/C² and R the area radius of the surface (there is no difference between inside and outside L).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION (𝓜 the complete amount, A3.1) |
> | G2 | f a clock rate of the moment and the place; T a moment; p a place; L, R real | `f : ℝ × E → ℝ`, `T`, `p`, `L R : ℝ` | the case's data; the space of places any |
> | G3 | 0 < L | `hL` | the case's data: with G4 it says only that the case's clock rate at its surface is positive and below 1, and singles out no region: there is no difference between inside and outside L |
> | G4 | L < R | `hLR` | the case's data, as G3 |
> | G5 | f(T, p) = √(1 − L/R) | `hf` | the round instance's clock rate at the surface, DERIVED in `ROUND_STAR.md` 4.2 for the round class (law (T) on every ball, from H-P, HINT, and the law at infinite distance, OBSERVED; the clock step, DERIVED from A3.1 and A3.2; the rulers ds/f): a SPECIFIC case, labelled as the worked example's data |
>
> The member set D = {(T, p, 0)} is the case's: the observer on a platform at p at T. Uses of conservation: A3.1 (G1), A3.2 and A3.3 (through G5 and `ConservedAmong`). No hypothesis singles out a region: there is no difference between inside and outside L. No statement of general relativity is a hypothesis; Einstein's one number is the object tested, on the comparison side.
>
> **Derivation** (each step: the general result, its hypotheses met by the case, what it gives for the case).
>
> 1. Arithmetic of the case's data (G3, G4): R > 0 and 1 − L/R > 0.
> 2. **General result:** [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419) ([the physics proof](../General/Circumstances.md#fixed_amount_conserved_iff_fdr_zero); general derivation `doc3\derive\CIRC_I_GENERAL.md`), applied with D = {(T, p, 0)}. **Its hypotheses, met by the case:** `hpos`, a positive clock rate at the member's place: f(T, p) = √(1 − L/R) > 0 (G5 and step 1: the square root of a positive number); `hu`, the member's speed below C: \|0\|² = 0 < C² (G1). **It gives for the case** (conjunct (iv), its first part): the number 𝓜 is the amount in the member's law exactly when the member's clock rate in A's units is 1.
> 3. **Helper (mathematics):** [`energyFactor_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L52): γ(0) = 1, from [`energyFactor_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L532) (γ²·F = 1 and γ ≥ 1, with F = 1 at the velocity zero). So the member's clock rate in A's units is f(T, p)/γ(0) = √(1 − L/R).
> 4. Arithmetic of the case: √(1 − L/R) < 1, since L/R > 0.
> 5. By step 2 with steps 3 and 4, the number 𝓜 is not the amount in that observer's law; and f_O·𝓜 − 𝓜 = 𝓜·(√(1 − L/R) − 1) (arithmetic). ∎
>
> **Result.** ¬ ConservedAmong S f_O (O ↦ 𝓜) {(T, p, 0)} &nbsp; and &nbsp; f_(T,p,0)·𝓜 − 𝓜 = 𝓜·(√(1 − L/R) − 1), for every S, f, T, p, L, R with G3 to G5. ∎ An instance of conjunct (iv) of [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419) ([the physics proof](../General/Circumstances.md#fixed_amount_conserved_iff_fdr_zero); general derivation `doc3\derive\CIRC_I_GENERAL.md`).
>
> **What it means.** At the surface of a round body every part of which is still, the observer on a platform has the clock rate √(1 − L/R), below 1 in A's units. Held in that observer's law, the one number 𝓜 fixed at infinite distance comes to 𝓜·√(1 − L/R) in A's units: it is not the amount in that law, and it falls short of 𝓜 by 𝓜·(1 − √(1 − L/R)).
>
> **The premise of general relativity this touches.** That one number is the amount of energy in every observer's law (Einstein's amount). For the observer on a platform at this place it is not (the first conjunct). The burden is on the premise. Agreement with general relativity is never a result.
>
> **The observation that could decide.** The docstring names none. The case's derivation (`doc9\derive\REAL_SYSTEMS.md` 4.1) finds that no measured redshift of the Sun can decide, and that the paths decide instead: Mercury's orbit and the light that grazes the Sun, the section [`mercury_cassini_every_bounded_rulers`](#mercury_cassini_every_bounded_rulers) below.
>
> **What it does not show.** As the Lean file states it:
> - The pair form (iii) of the general theorem needs a second member and is not used here.
> - The numbers of the real systems are evaluations of this statement by the derivation's scripts; they are not Lean statements.
> - L and R are any reals with 0 < L < R; their reading, and the clock rate √(1 − L/R), are the round instance's (a SPECIFIC case): a body that turns is not covered (the Sun turns: `doc9\derive\REAL_SYSTEMS.md` 4.1).
>
> **How to calculate with it.**
>
> ```
> INPUT  L, R      the case's data, 0 < L < R (the round instance; there is no difference between inside and outside L)
>
> f_O   := sqrt(1 - L/R) / gamma(0) = sqrt(1 - L/R)       # the observer on a platform at the surface
> A reads from that observer's law held with the one number 𝓜:   f_O 𝓜
> off by:                                                        𝓜 (sqrt(1 - L/R) - 1), not zero since L/R > 0
> ```

---

## `turning_points_I_twice_W`

The author (4 December 2026): "The limitations of the definition of conservaton used in the formulas are hard to spot and make it easy to use the field equation in situations where the definition does not apply."

The author (4 December 2026): "All physics must be CLEARLY shown to be a specific worked examples of a general phyics derivation. It must link to the derivation"

Lean proof: [line 176](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L176)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** A body in free motion (a probe) along a path x in an arrangement every part of which is still, its energy factor γ along the path, and the observers O_p and O_q that move with it at the points t_p and t_q of the path. In the document's worked examples they are read at the turning points of an orbit (Mercury about the Sun, S2 about the centre of the Galaxy, each as a probe of a round still arrangement); the statement holds at every t_p and t_q of the path.
>
> **Instance of** [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419) (`Proofs/General/Circumstances.lean`), conjunct (i), e^I = f_O′/f_O with I the integral of f · dr between the observers, the work that changes the motion included ([the physics proof](../General/Circumstances.md#fixed_amount_conserved_iff_fdr_zero); general derivation `doc3\derive\CIRC_I_GENERAL.md`, Part H4 for free motion); and of [`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L180) (`Proofs/General/Motion.lean`), conjunct (i), γ·f the same along the free path ([the physics proof](../General/Motion.md#free_amount_constant_from_conservation); general derivation `doc6\derive\BRIDGE_PROOF.md` steps D1 and D2). The case's derivation: `doc9\derive\REAL_SYSTEMS.md` sections 2.1, 4.2 and 8 (item 2), checked in `reviews\CHECK-REAL.md` (section 8).
>
> **A SPECIFIC case:** the clock rate does not change in A's time (G3), as the round instance has it; the class of the general theorem of the path, every part of the arrangement still and the body a probe, is carried by the form of G6.
>
> **What it proves.** For every real inner-product space of places, every setting S, every clock rate f of the moment and the place that equals a clock rate f_s of the place alone at every moment, every path x with energy factor γ, every complete amount M(t, μ) with A3.1 and A3.2 along the path, and all observers O_p, O_q that move with the body at points t_p, t_q of the path, with positive clock rates at their places and speeds below C: &nbsp; I(O_p, O_q) = 2·(ln f(O_q) − ln f(O_p)), &nbsp; I the integral of f · dr between the observers (`fdrBetween`), f(O) the clock rate at O's moment and place.
>
> **What is under test.** Einstein's object (2), his one number fixed at infinite distance, comparison side: by (v′) of the general theorem some number is the amount in the laws of O_p and O_q exactly when I(O_p, O_q) = 0. Not his test, not a solution of his equations.
>
> **Symbols.** As in the section above; in addition:
> - f_s(y): the clock rate of the place alone.
> - x(t): the body's path, t in a set I of the path's parameter with a in I; γ(t): its energy factor relative to the platform at x(t).
> - M(t, μ): the complete amount of the closed system at the point t of the path, with the probe of rest amount μ.
> - I(O, O′) = ln f_O′ − ln f_O (definition [`fdrBetween`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L309)): the integral of f · dr between the observers, the work that changes the motion included.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
> | G2 | f(T, y) = f_s(y) for every moment T and place y | `hstill` | the clock rate does not change in A's time: a SPECIFIC case's data, as the round instance has it. That every part of the arrangement is still, the class of `free_amount_constant_from_conservation`, is carried by the form of G5, as in that theorem: a clock rate that does not change in time is not enough for it |
> | G3 | a ∈ I | `ha` | mathematics |
> | G4 | M(t, μ) = M(a, μ) for every t in I and every μ | `hcons` | A3.1: the complete amount the same at every point of the path (DEFINITION, axiom A3, item 1) |
> | G5 | For every t in I, μ ↦ M(t, μ) has at μ = 0 the derivative γ(t)·f_s(x(t)) | `hentry` | A3.2 with the class and with the body a probe (DEFINITION, axiom A3, item 2, with the class, as in `free_amount_constant_from_conservation`) |
> | G6 | t_p, t_q in I | `htp`, `htq` | the case |
> | G7 | x(t_p) is O_p's place, x(t_q) is O_q's place | `hxp`, `hxq` | DEFINITION: the observers move with the body at those points |
> | G8 | γ(t_p) = γ(u_Op), γ(t_q) = γ(u_Oq) | `hγp`, `hγq` | DEFINITION: γ the energy factor of their velocity relative to the platform there |
> | G9 | f(O_p) > 0, f(O_q) > 0 | `hfp`, `hfq` | mathematics: the places where observers can be |
> | G10 | \|u_Op\|² < C², \|u_Oq\|² < C² | `hup`, `huq` | mathematics: the places where observers can be |
>
> The member set D = {O_p, O_q} is the case's. Uses of conservation: A3.1 (G4), A3.2 (G5). No hypothesis singles out a region; no body, centre or number of bodies is named: there is no difference between inside and outside L. No statement of general relativity is a hypothesis.
>
> **Derivation** (each step: the general result, its hypotheses met by the case, what it gives for the case).
>
> 1. **General result:** [`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L180) ([the physics proof](../General/Motion.md#free_amount_constant_from_conservation)), applied with the clock rate f_s of the place, the path x, γ, M, I and a (its acceleration and velocity enter only its conjunct (ii), and are given as zero). **Its hypotheses, met by the case:** `ha`, `hcons`, `hentry` are this instance's own G3, G4, G5. **It gives for the case** (conjunct (i)): γ(t)·f_s(x(t)) = γ(a)·f_s(x(a)) for every t in I.
> 2. At t_p and t_q, with G2, G6, G7, G8: &nbsp; γ(u_Op)·f(O_p) = γ(u_Oq)·f(O_q).
> 3. **General result:** [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419) ([the physics proof](../General/Circumstances.md#fixed_amount_conserved_iff_fdr_zero)), applied with D = {O_p, O_q}. **Its hypotheses, met by the case:** `hpos` by G9, `hu` by G10. **It gives for the case** (conjunct (i)): e^(I(O_p, O_q)) = f_Oq/f_Op, so I(O_p, O_q) = ln(f_Oq/f_Op).
> 4. **Helper (arithmetic of the case):** γ > 0 for O_p and for O_q ([`energyFactor_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L532), with G10); with f_O = f(O)/γ(u_O) and step 2: &nbsp; f_Oq/f_Op = (f(O_q)/f(O_p))·(γ(u_Op)/γ(u_Oq)) = (f(O_q)/f(O_p))².
> 5. The logarithm of a square: &nbsp; I(O_p, O_q) = 2·(ln f(O_q) − ln f(O_p)). ∎
>
> **Result.** I(O_p, O_q) = 2·(ln f(O_q) − ln f(O_p)), for every S, f, f_s, x, γ, M, I, a, t_p, t_q, O_p, O_q with G2 to G10. ∎ An instance of conjunct (i) of [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419) and of conjunct (i) of [`free_amount_constant_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L180) (physics proofs: [Circumstances](../General/Circumstances.md#fixed_amount_conserved_iff_fdr_zero), [Motion](../General/Motion.md#free_amount_constant_from_conservation); general derivations `doc3\derive\CIRC_I_GENERAL.md` Part H4, `doc6\derive\BRIDGE_PROOF.md` D1 and D2).
>
> **What it means.** Between the observers that move with a free body, the integral of f · dr, the work that changes the motion included, is twice the logarithm of the ratio of the clock rates at their places. Along every path between the places with the clock step, a positive clock rate and a continuous integrand, ln f(O_q) − ln f(O_p) is the integral of f · dr between the places divided by C² ([`fdr_integral_eq_log_ratio`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L293), a step this statement does not apply), so I is twice it (`doc3\derive\CIRC_I_GENERAL.md` H4). It is not zero wherever the clock rates at the places of O_p and O_q differ (the logarithm is one to one on positive numbers).
>
> **The premise of general relativity this touches.** That one number is the amount of energy in the laws of the observers O_p and O_q that move with the body. By (v′) of [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419) some number is the amount in their laws exactly when I(O_p, O_q) = 0, which here holds exactly when the clock rates at their places agree. The burden is on the premise. Agreement with general relativity is never a result.
>
> **The observation that could decide.** The docstring names none for this statement. In the case's derivation the observers are read at Mercury's turning points and at S2's (`doc9\derive\REAL_SYSTEMS.md` 4.2 and its section on S2), where the clock rates at the places differ; what decides there for the one fixed number is Mercury's turn and the light that grazes the Sun: the section [`mercury_cassini_every_bounded_rulers`](#mercury_cassini_every_bounded_rulers) below.
>
> **What it does not show.** As the Lean file states it:
> - That ln f(O_q) − ln f(O_p) is the integral of f · dr between the places divided by C²: CS-2, `fdr_integral_eq_log_ratio`, a step this statement does not apply; the statement says less than its derivation there (I = 2W/C² in `CIRC_I_GENERAL.md` H4).
> - Arrangements whose parts move, or a body that is not a probe: the Sun turns, the other planets move, and Mercury is not a probe (`doc9\derive\REAL_SYSTEMS.md` 4.2: the numbers there are the instance's values for Mercury as a probe in the still round arrangement of the Sun alone).
> - The numbers of the real systems: evaluations by the derivation's scripts, not Lean statements.
>
> **How to calculate with it.**
>
> ```
> INPUT  f(O_p), f(O_q)    the clock rates (A's units) at the places of the observers moving with the body
>
> I(O_p, O_q) := 2 (ln f(O_q) - ln f(O_p))
>             = 2 W/C^2 along every path with the clock step (fdr_integral_eq_log_ratio; not applied here)
> some number is the amount in both laws  exactly when  I(O_p, O_q) = 0  exactly when  f(O_p) = f(O_q)
> ```

---

## `mercury_cassini_every_bounded_rulers`

Lean proof: [line 1208](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1208)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** Mercury's turn and Cassini's light, against Einstein's one fixed number held in the law of every observer on a platform about the Sun, for every rulers whose second coefficient is bounded (`doc9\derive\RULERS_ALL.md` section 5 and I1 of its section 8; `reviews\CHECK-RALL.md` section 8, I12.3; Document 12, 3.5 (iv′)). A SPECIFIC case: a round still arrangement, Mercury a probe about the Sun alone; the derivation's worked example "Mercury's orbit and the grazing light", on the author's list by name.
>
> **Instance of**, each in `Proofs/General/RulersAll.lean`, with its physics proof; the general derivation `doc9\derive\RULERS_ALL.md` sections 2 and 3, checked in `reviews\CHECK-RALL.md`:
> - [`orbit_turn_remainder_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2673) ([the physics proof](../General/RulersAll.md#orbit_turn_remainder_bound)): Mercury's side;
> - [`light_turn_enclosure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1128) ([the physics proof](../General/RulersAll.md#light_turn_enclosure)) and [`light_turn_enclosure_variable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1711) ([the physics proof](../General/RulersAll.md#light_turn_enclosure_variable)): Cassini read at its rays, the slopes above the split;
> - [`light_turn_bound_slope_le_minus_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1325) ([the physics proof](../General/RulersAll.md#light_turn_bound_slope_le_minus_one)): Cassini read at its rays, the slopes γ₁ ≤ −1;
> - [`light_time_coefficient_every_rulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L268) ([the physics proof](../General/RulersAll.md#light_time_coefficient_every_rulers)): Cassini read as the light time's coefficient.
>
> They are read through the setting S1 to S7 of [the physics proof of `light_time_coefficient_every_rulers`](../General/RulersAll.md#light_time_coefficient_every_rulers): the clock step (DERIVED from A3.1 and A3.2), Einstein's object (2) in the place of A3.3 (IMPORT, comparison side, the premise under test), and the paths (P-paths, DERIVED with the HINT R).
>
> **The case's data**, every printed digit as an exact rational, as the Lean's definitions write them (the nominal data only, as the docstring says):
>
> | Lean | As the Lean writes it | In decimals | Source | Label |
> |---|---|---|---|---|
> | [`rallGM`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L233) | 1327124400418·10⁸ m³ s⁻² | 1.327124400418 × 10²⁰ m³ s⁻², exactly | V4: the Sun's G𝓜 [TDB]; the source prints its uncertainty 1.0 × 10⁸ m³ s⁻², which the Lean does not carry | OBSERVED, through an ephemeris (IMPORT of its dynamics) |
> | [`rallA`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L236) | 38709927/10⁸ · 149597870700 m | 57909226541.524389 m, exactly | V9: Mercury's a = 0.38709927 au, no uncertainty printed; V5: the au, 149 597 870 700 m exactly | OBSERVED (ephemeris: IMPORT of its dynamics); the au DEFINITION |
> | [`rallE`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L239) | 20563593/10⁸ | 0.20563593, exactly | V9: Mercury's eccentricity, no uncertainty printed | OBSERVED (ephemeris: IMPORT of its dynamics) |
> | [`rallBmin`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L243) | 16/10 · 695658000 m | 1113052800 m, exactly | V12: b_min = 1.6 R_S, the closest approach of the conjunction as the source prints it (Figure 1 caption), which bounds every ray of the analysis (`reviews\BMIN-2.md`); V3: R_S the photospheric radius 695 658 km (its source prints ± 140 km, which the Lean does not carry) | OBSERVED, read at its source; its reading as the area radius of the closest approach, HYPOTHESIS |
> | [`rallCentury`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L259) | Θ·(36525/(87969/1000))·(648000/π) | 36525/(87969/1000) = 12175000/29323 = 415.20308290420489036 revolutions per Julian century (20 significant digits shown, rounded; the Lean keeps the fraction); 648000/π arcseconds per radian | V10: the sidereal period 87.969 d, five digits, no uncertainty printed; P14: the Julian century of 36525 days | OBSERVED; DEFINITION |
> | [`rallMercuryMiss`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L271) | \|Θ − 429799/10000\|/(15/10000) | Mercury's 42.9799″ per Julian century, standard uncertainty 0.0015″ (exact) | V11 | P13: IMPORT, comparison side, OBSERVED through it |
> | [`rallCassiniMiss`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L274) | \|γ_P − (1 + 21/10⁶)\|/(23/10⁶) | γ_P − 1 = 2.1 × 10⁻⁵, standard uncertainty 2.3 × 10⁻⁵ (exact) | V12 | OBSERVED through the comparison side's parametrization (IMPORT) |
>
> C is named and its value is not printed: it enters only through the hypothesis `hm`, 1476625/1000 m ≤ G𝓜/C² ≤ 14766251/10000 m, which the value fixed by the definition of the metre meets (G𝓜/C² = 1476.6250385152124531 m, 20 significant digits, as the docstring prints it). G enters only inside G𝓜.
>
> **The case's numbers in the setting's terms** (computed exactly for this page from the data and the value of C fixed by the definition of the metre; 20 significant digits shown, rounded; not Lean statements: the Lean bounds them through `hm`): u_p = m/(a(1 − e)) = 3.2099840292027327490 × 10⁻⁸, Mercury's perihelion ([`rallUp`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L249)); u_a = m/(a(1 + e)) = 2.1149800819825282095 × 10⁻⁸, its aphelion ([`rallUa`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L252)); u\* = m/b_min = 1.3266441973958579980 × 10⁻⁶, the bound of u over every ray of the Cassini analysis ([`rallUs`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L255)); m = G𝓜/C² ([`rallM`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L246)).
>
> **The thresholds of K, as the Lean states them, and the derivation's.** Each K of the statement is the derivation's threshold rounded DOWN to three significant digits, as the page displays it; the derivation's digits are those the docstring prints (from `reviews\CHECK-RALL.md` section 3). Between the two the statement says less than its derivation.
>
> | Reading of Cassini | Level (standard uncertainties) | K in the Lean | The derivation's threshold |
> |---|---|---|---|
> | R-b, at its rays | 3591 | 204/10 | 20.474659… |
> | R-b, at its rays | 5 | 225000 | 2.2518679 × 10⁵ |
> | R-a, the light time's coefficient | 3591 | 227 | 227.779… |
> | R-a, the light time's coefficient | 5 | 2200000 | 2.2001504 × 10⁶ |
>
> **The four NUMERICAL hypotheses.** Each says: the family member's turn per Julian century (the second coefficient zero, Y₀ = 1 − γ₁u) is at most T for every slope γ₁ in (−1, g_c].
>
> | Hypothesis | g_c as the Lean writes it, and in decimals (exact) | T in ″ per century as the Lean writes it, and in decimals (exact, all 30 significant digits) | Used for |
> |---|---|---|---|
> | `hΘb1` | 108264528669595650491/10²⁰ = 1.08264528669595650491 | 375933319003860761908436051301/10²⁸ = 37.5933319003860761908436051301 | R-b, level 3591, K ≤ 204/10 |
> | `hΘb2` | 1298704007814641556544/10²¹ = 1.298704007814641556544 | 422365105268348649335303518259/10²⁸ = 42.2365105268348649335303518259 | R-b, level 5, K ≤ 225000 |
> | `hΘa1` | 1082614029213489069415/10²¹ = 1.082614029213489069415 | 375926601659963507082174664307/10²⁸ = 37.5926601659963507082174664307 | R-a, level 3591, K ≤ 227 |
> | `hΘa2` | 1000141642311355994727/10²¹ = 1.000141642311355994727 | 358202993129357043507522682328/10²⁸ = 35.8202993129357043507522682328 | R-a, level 5, K ≤ 2200000 |
>
> How they were computed, as the docstring says: each T is the family's turn at g_c evaluated by `scratch_w4\rall\inst_numbers.py` (the definitions of the independent check's `cra1_numbers.py`, mpmath at 60 digits, the midpoint sum of a periodic analytic integrand), rounded UP at 30 significant digits; that the turn increases with γ₁ below g_c is a grid check (the independent check's C-3, `cra4_range.py`; and a 41-point grid in `inst_numbers.py`). A certified enclosure of this integral (a quadrature with a proved bound on its error, or interval arithmetic) is not in Mathlib or in this project: **the statement is weaker than its derivation by exactly these four hypotheses.**
>
> **What it proves.** For every C > 0 with 1476625/1000 ≤ G𝓜/C² ≤ 14766251/10000 (in metres), and with the four NUMERICAL hypotheses:
> - **(R-b, Cassini read at its rays)** for every K ≥ 0, every slope γ₁, every γ_P and every measurable k with \|k\| ≤ K on (0, u\*] and \|γ₁\|·u\* + K·u\*² + u\* < 1: if the reading R-b holds, the larger of Mercury's miss and Cassini's miss is at least 3591 standard uncertainties when K ≤ 204/10, and at least 5 when K ≤ 225000;
> - **(R-a, Cassini read as the light time's coefficient)** for every K ≥ 0, every γ₁, γ_P, y, u₀ and every measurable k with \|k\| ≤ K on [u_a, u_p], u₀ > 0, y > 0, y ≤ Y(u) on (0, u₀] and u·k(u) → 0 as u → 0⁺: if the reading R-a holds, the larger of the misses is at least 3591 when K ≤ 227, and at least 5 when K ≤ 2200000.
>
> Here Y = 1 − γ₁u + u²k(u); Mercury's turn per century is that of Y with the one fixed number; Mercury's miss is \|Θ − 429799/10000″\|/(15/10000″) and Cassini's \|γ_P − (1 + 21/10⁶)\|/(23/10⁶).
>
> **What is under test.** Einstein's object (2): his one number for the amount of energy, fixed at infinite distance (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)), held in the law of every observer on a platform about the Sun, with the clock step and the free paths; comparison side. Not his test, not a solution of his equations, not his calculation of 18 November 1915.
>
> **Symbols.** u, Y, Λ, the slope γ₁, the second coefficient k and its bound K as in [the general page](../General/RulersAll.md#light_time_coefficient_every_rulers); m, u_p, u_a, u\* as above.
> - Θ(Y): Mercury's turn per revolution with the one fixed number, the turn of [`orbit_turn_remainder_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2673) at a = u_a, p = u_p, with Ẽ normalized at u_a; by (b) of [`orbit_turn_rulers_on_orbit`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1571) it is the turn with E = e^(2Λ) wherever 1/Y is integrable on [0, u_a] and on [u_a, u_p]. Per Julian century in arcseconds: [`rallMercury`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L262); the family member's, Y₀ = 1 − γ₁u: [`rallFamily`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L266).
> - A ray of the Cassini analysis ([`RallRay`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L293)): its closest approach at u₀ in (0, u\*], with its inverse U for the rulers and V for the variable; its local coefficient c = δ/(2β) ([`rallRayCoeff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L278)) and the variable's c_var ([`rallRayCoeffVar`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L285)).
> - The reading R-b ([`RallReadingB`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L301)): there are a ray of the analysis and a number own in [0, c_var − 2] with c − 1 − own ≤ γ_P, and a ray and a number own′ in [0, c′_var − 2] with γ_P ≤ c′ − 1 − own′: γ_P lies between the least and the greatest, over the rays used, of c − 1 less the comparison side's own part.
> - The reading R-a ([`RallReadingA`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L308)): (e^(Λ(u))/Y(u) − 1)/u → 1 + γ_P as u → 0⁺.
> - γ_P: Cassini's value in the comparison side's parametrization; the levels 3591 and 5: standard uncertainties.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C > 0 | `hC` | the case's data: C is named; its value is not printed |
> | G2 | 1476625/1000 ≤ G𝓜/C² ≤ 14766251/10000 (in metres) | `hm` | the case's data: C enters only through it; the value fixed by the definition of the metre meets it, and the statement holds for every C that meets it |
> | G3 | For every γ₁ in (−1, 108264528669595650491/10²⁰]: the family's turn per century ≤ 375933319003860761908436051301/10²⁸ | `hΘb1` | NUMERICAL (above) |
> | G4 | For every γ₁ in (−1, 1298704007814641556544/10²¹]: the family's turn per century ≤ 422365105268348649335303518259/10²⁸ | `hΘb2` | NUMERICAL (above) |
> | G5 | For every γ₁ in (−1, 1082614029213489069415/10²¹]: the family's turn per century ≤ 375926601659963507082174664307/10²⁸ | `hΘa1` | NUMERICAL (above) |
> | G6 | For every γ₁ in (−1, 1000141642311355994727/10²¹]: the family's turn per century ≤ 358202993129357043507522682328/10²⁸ | `hΘa2` | NUMERICAL (above) |
>
> For the first conjunct (R-b), for every K, γ₁, γ_P and k:
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G7 | K ≥ 0; k measurable | `0 ≤ K`, `Measurable k` | the class |
> | G8 | \|k(u)\| ≤ K at every u in (0, u\*] | `∀ u ∈ Ioc 0 (rallUs C), \|k u\| ≤ K` | the class 𝒴(γ₁, K, u\*) of R-b: the second coefficient bounded from infinite distance to the rays' bound |
> | G9 | \|γ₁\|·u\* + K·u\*² + u\* < 1 | the class condition | the class 𝒴(γ₁, K, u\*), u\* = G𝓜/(C²·b_min) |
> | G10 | the reading R-b | `RallReadingB g k (rallUs C) γP` | HYPOTHESIS, IMPORT of the source's analysis (P10): γ_P is a positive-weight average, over the rays used, of each ray's c − 1 less the comparison side's own part, which lies between 0 and the variable's c_var − 2; such an average lies between its least and its greatest term, which is what the reading asks. The two ends of the link are treated as the source treats them (P11, HYPOTHESIS) |
>
> For the second conjunct (R-a), for every K, γ₁, γ_P, y, u₀ and k:
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G11 | K ≥ 0; k measurable | `0 ≤ K`, `Measurable k` | the class |
> | G12 | \|k(u)\| ≤ K at every u in [u_a, u_p] | `∀ u ∈ Icc (rallUa C) (rallUp C), \|k u\| ≤ K` | the class of R-a: the second coefficient bounded across Mercury's orbit only |
> | G13 | u₀ > 0, y > 0, y ≤ Y(u) at every u in (0, u₀] | `0 < u0`, `0 < y`, the bound | the class of R-a: Y ≥ y > 0 near infinite distance |
> | G14 | u·k(u) → 0 as u → 0⁺ | the limit | the class of R-a |
> | G15 | the reading R-a | `RallReadingA g k γP` | IMPORT (P9), the comparison side's parametrization: 1 + γ_P is the light time's coefficient |
>
> And the definitions the statement is written in:
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G16 | m = G𝓜/C²; u_p = m/(a(1 − e)), u_a = m/(a(1 + e)): Mercury's turning points read as the area radii a(1 ∓ e); u\* = m/b_min | `rallM`, `rallUp`, `rallUa`, `rallUs` | DEFINITION; the reading of the turning points P12, HYPOTHESIS (Mercury a probe about the Sun alone, round and still) |
> | G17 | Mercury's turn per century and the family's | `rallMercury`, `rallFamily`, `rallCentury` | DEFINITION (P14: the Julian century; V10: the period) |
> | G18 | the misses | `rallMercuryMiss`, `rallCassiniMiss` | DEFINITION, with V11 (P13) and V12 |
> | G19 | c, c_var, a ray of the analysis | `rallRayCoeff`, `rallRayCoeffVar`, `RallRay` | DEFINITION |
>
> Within the case every C that meets G2, every slope γ₁, every measurable k of each class and every γ_P are covered. Uses of conservation: A3.1 and A3.2 (the clock step and the paths, through the setting); in the place of A3.3, Einstein's object (2), the premise under test; A3.4 is not used. No hypothesis singles out a region: there is no difference between inside and outside L. No statement of general relativity is a hypothesis.
>
> **Derivation** (each step: the general result, its hypotheses met by the case, what it gives for the case; the helpers are arithmetic and calculus of the case's own functions, and no physical step is proved in this file).
>
> 1. **Helpers (arithmetic of the case's data):** [`rall_rays_facts`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L360): with G2, 0 < u\*, u_p < u\*, u\* < 1/1000, and (1476625/1000)/b_min ≤ u\* ≤ (14766251/10000)/b_min, b_min = 1113052800 m; [`rall_mercury_remainder`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L901) at the slope zero and K = 0: 0 < u_a < u_p. So u\* < 1/3.
> 2. **Helper (arithmetic of the case's data, decided exactly in the Lean):** for each entry, &nbsp; T + R̄(K_L) + level·(15/10000) ≤ 429799/10000, &nbsp; with [`rallR_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L982) R̄(K) = 1296000·(36525/(87969/1000))·K·((14766251/10000)/(a(1 − e)))²·(1 + 1/e)·(1 + 1/10⁵), the bound of R_M per century at Mercury (step 3). Computed exactly for this page (12 significant digits shown, rounded): R̄(1) = 3.25081964840 × 10⁻⁶″ per century; the room left in each entry, 429799/10000 − (T + R̄(K_L) + level·15/10000): 1.78289309644 × 10⁻⁶″ (`hΘb1`, K_L = 204/10, level 3591), 4.45505227506 × 10⁻³″ (`hΘb2`, K_L = 225000, level 5), 1.89794346242 × 10⁻⁶″ (`hΘa1`, K_L = 227, level 3591), 2.97460583574 × 10⁻⁴″ (`hΘa2`, K_L = 2200000, level 5).
> 3. **Mercury, for −1 < γ₁ ≤ g_c, at each entry.** **General result:** [`orbit_turn_remainder_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2673) ([the physics proof](../General/RulersAll.md#orbit_turn_remainder_bound)), at a = u_a, p = u_p. **Its hypotheses, met by the case:** γ₁ > −1 and K ≥ 0 (the case's slopes and bounds); 0 < u_a < u_p (step 1); k measurable with \|k\| ≤ K on [u_a, u_p] (R-a: G12; R-b: from G8, since 0 < u_a and u_p < u\*, step 1); the four positivity conditions at Mercury's u_a, u_p for every γ₁ in (−1, 13/10] and every K ≤ 2.2 × 10⁶: [`rall_mercury_remainder`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L901), through [`rallP_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L861) and [`rallP_core`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L642), with [`rallP_ym`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L561), [`rallP_E0p_bounds`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L527), [`rallP_ell`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L581), [`rallP_E2`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L615), [`rallP_integral_bounds`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L494), [`rallP_lin_bounds`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L484), [`rallP_le_sqrt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L633) (calculus and arithmetic of the case's own functions, with u_p ≤ 33/10⁹ and (u_a + u_p)/(u_p − u_a) = 1/e ≤ 5). **It gives for the case:** \|Θ(Y) − Θ(Y₀)\| ≤ R_M(K, γ₁, u_a, u_p), and with [`rall_mercury_remainder`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L901), R_M per century ≤ R̄(K). With [`rallR_mercury`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L999) and [`rallR_bound_mono`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L987) (arithmetic): Mercury's turn per century ≤ the family's + R̄(K_L) for K ≤ K_L. With the entry's NUMERICAL hypothesis (the family's ≤ T on (−1, g_c], g_c ≤ 13/10), step 2 and [`rallR_mercury_miss`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1025): Mercury's miss is at least the entry's level.
> 4. **R-b, the slopes γ₁ ≤ −1 (K ≤ 225000).** **General result:** [`light_turn_bound_slope_le_minus_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1325) ([the physics proof](../General/RulersAll.md#light_turn_bound_slope_le_minus_one)). **Its hypotheses, met by the case:** the ray's u₀ in (0, u\*] and its inverse U, from the second part of R-b (G10); k measurable with \|k\| ≤ K on (0, u\*] (G7, G8); γ₁ ≤ −1; K·u\*² < 1 ([`rall_slope_number`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L446), arithmetic of the case: u\* ≤ 1/700000). **It gives for the case:** that ray's c ≤ (K·u\*/(1 − K·u\*²))·e^(u\*/(1 − K·u\*²)) ([`rallR_coeff_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1059), with [`rallR_beta_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1053)), which is at most 1/2 ([`rall_slope_number`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L446)). With own ≥ 0 and γ_P ≤ c − 1 − own: γ_P ≤ −1/2, and Cassini's miss is at least 65000 ([`rallR_cassini_miss_high`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1045)), above both levels.
> 5. **R-b, the slopes γ₁ ≥ 1 (K ≤ 225000).** **General results:** [`light_turn_enclosure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1128) and [`light_turn_enclosure_variable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1711) ([the physics proofs](../General/RulersAll.md#light_turn_enclosure)). **Their hypotheses, met by the case:** K·u\* < 1 ([`rallR_Kus_lt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1099), arithmetic of the case) < 1 + γ₁; 1 − (1 + γ₁)u\* − K·u\*² > 0, from G9; the ray's u₀, U and V, from the first part of R-b (G10); k as in step 4; 0 < u₀ ≤ u\* < 1/3 (step 1). **They give for the case:** min(1 + γ₁, q₋(u\*)) ≤ c ([`rallR_coeff_ge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1073)) and c_var ≤ 2 + Δ_var(u\*) ([`rallR_coeffVar_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1086)). With 0 ≤ own ≤ c_var − 2 and c − 1 − own ≤ γ_P: &nbsp; min(1 + γ₁, q₋(u\*)) − 1 − Δ_var(u\*) ≤ γ_P.
> 6. **Helpers (arithmetic and calculus of the case's own functions):** [`rall_cassini_lower`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L420), through [`rallQ_lower`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L383) and [`rall_deltaVar_le`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L334) (Δ_var(u) ≤ 15u/2 + 50u² for 0 < u ≤ 1/1000; the exact coefficient of u² is 24.5; with [`rallQ_sqrt_upper`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L315), √(1 − 2u) ≤ 1 − u − u²/2, and [`rallQ_one_sub_c`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L323)): for K ≤ 204/10 and γ₁ ≥ 108264528669595650491/10²⁰, &nbsp; 1 + 21/10⁶ + 3591·(23/10⁶) ≤ min(1 + γ₁, q₋(u\*)) − 1 − Δ_var(u\*); &nbsp; for K ≤ 225000 and γ₁ ≥ 1298704007814641556544/10²¹, the same with the level 5. With step 5 and [`rallR_cassini_miss_low`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1036): Cassini's miss is at least the level for γ₁ above g_c.
> 7. **R-b, every slope.** γ₁ ≤ −1: step 4. −1 < γ₁ ≤ g_c: step 3 with `hΘb1` (K_L = 204/10) or `hΘb2` (K_L = 225000). γ₁ > g_c (so γ₁ > 1): steps 5 and 6. So the larger miss is at least 3591 for K ≤ 204/10 and at least 5 for K ≤ 225000.
> 8. **R-a.** **General result:** [`light_time_coefficient_every_rulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L268) ([the physics proof](../General/RulersAll.md#light_time_coefficient_every_rulers)), conjunct (i). **Its hypotheses, met by the case:** u₀ > 0, y > 0, k measurable, y ≤ Y on (0, u₀] and u·k(u) → 0 (G11, G13, G14). **It gives for the case:** (e^Λ/Y − 1)/u → 1 + γ₁; the reading R-a (G15) says the same function tends to 1 + γ_P; a limit is unique, so γ_P = γ₁. Then: γ₁ ≤ −1: Cassini's miss is at least the level ([`rallR_cassini_miss_high`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1045): γ₁ + level·(23/10⁶) ≤ 1 + 21/10⁶); −1 < γ₁ ≤ g_c: step 3 with `hΘa1` (K_L = 227) or `hΘa2` (K_L = 2200000); γ₁ > g_c: Cassini's miss is at least the level ([`rallR_cassini_miss_low`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RealSystems.lean#L1036): 1 + 21/10⁶ + level·(23/10⁶) ≤ g_c < γ₁; the left side is exactly 1.082614 at the level 3591 and 1.000136 at the level 5). ∎
>
> **Result.** For every C with G1 and G2, and with G3 to G6:
> - for every K, γ₁, γ_P and k with G7 to G10: &nbsp; (K ≤ 204/10 ⟹ 3591 ≤ max(Mercury's miss, Cassini's miss)) and (K ≤ 225000 ⟹ 5 ≤ max(Mercury's miss, Cassini's miss));
> - for every K, γ₁, γ_P, y, u₀ and k with G11 to G15: &nbsp; (K ≤ 227 ⟹ 3591 ≤ max(Mercury's miss, Cassini's miss)) and (K ≤ 2200000 ⟹ 5 ≤ max(Mercury's miss, Cassini's miss));
>
> with Mercury's miss \|Θ(Y) per century − 429799/10000\|/(15/10000) and Cassini's \|γ_P − (1 + 21/10⁶)\|/(23/10⁶). ∎ An instance of [`orbit_turn_remainder_bound`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L2673), [`light_turn_enclosure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1128), [`light_turn_enclosure_variable`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1711), [`light_turn_bound_slope_le_minus_one`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L1325) and [`light_time_coefficient_every_rulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/RulersAll.lean#L268) ([their physics proofs](../General/RulersAll.md#orbit_turn_remainder_bound); general derivation `doc9\derive\RULERS_ALL.md` sections 2 and 3).
>
> **What it means.** Take Einstein's one fixed number into the law of every observer on a platform about the Sun, with the clock step and the free paths, and allow every rulers that tends to 1 at infinite distance with any slope γ₁ and a second coefficient bounded by K. Then for every slope, Mercury's turn or Cassini's light misses by at least 3591 standard uncertainties when K ≤ 204/10 (Cassini read at its rays, the second coefficient bounded from infinite distance to the rays' bound) or K ≤ 227 (Cassini read as the light time's coefficient, the second coefficient bounded across Mercury's orbit), and by at least 5 when K ≤ 225000 or K ≤ 2200000, under the four NUMERICAL hypotheses. The family's bound (K = 0) and that of the derivation's R4 rulers (K = 1/2) lie below every threshold of K above.
>
> **The premise of general relativity this touches.** That one number, fixed at infinite distance, is the amount of energy in every observer's law. With it, with the clock step and the free paths, the light asks one slope of the rulers and Mercury's orbit another, and for every rulers of the class above no slope meets both observations (by the levels and bounds stated). The burden is on the premise: for a rulers to meet both, its second coefficient must exceed the K of the statement somewhere between infinite distance and the rays' bound (R-b) or across Mercury's orbit (R-a) (`doc9\derive\RULERS_ALL.md` section 7). Agreement with general relativity is never a result; the variable's agreement with both observations is stated in the derivation and is not a result.
>
> **The observation that could decide.** Mercury's turn per century (V11) and Cassini's light (V12), read as stated (R-a or R-b): for K up to the thresholds above, they decide. For a larger second coefficient: light or orbits nearer the Sun, where u is larger, read with the same paths, and an analysis of the ranging and Doppler data with the fixed number's paths (`doc9\derive\RULERS_ALL.md` section 7): not computed by anyone here.
>
> **What it does not show.** As the Lean file states it (where this says less than its derivation, `reviews\CHECK-RALL.md` section 3):
> - Each K is the derivation's threshold rounded down to three significant digits, as the page displays it (20.474659…, 2.2518679 × 10⁵, 227.779…, 2.2001504 × 10⁶).
> - The nominal data only: the entries at the printed uncertainties and half-units, 13.2, 2.18 × 10⁵, 161 and 2.20 × 10⁶, and the photosphere's 12.2 and 1.46 × 10⁵, are not stated here.
> - The four NUMERICAL hypotheses: the statement is weaker than its derivation by exactly these four.
> - Rulers whose second coefficient exceeds K somewhere between infinite distance and the rays' bound (R-b) or across Mercury's orbit (R-a); arrangements that are not round or not still: the Sun turns, the planets move, Mercury is not a probe (a SPECIFIC case: a round still arrangement).
> - That Θ and c are the turns of the orbit and of the rays: the paths (P-paths) of the general setting, a physics proof with no Lean of its own.
> - His test, a solution of his equations, his calculation of 18 November 1915.
>
> **How to calculate with it.**
>
> ```
> INPUT  GM, a, e, b_min, the period, the century     the case's data (rallGM, rallA, rallE, rallBmin, rallCentury)
>        Theta_obs, sigma_M                          Mercury's turn per century and its standard uncertainty (V11)
>        gammaP_obs, sigma_C                         Cassini's gamma_P and its standard uncertainty (V12)
>        K                                           the bound of the second coefficient
>
> m := GM / C^2;   u_p := m/(a(1 - e));   u_a := m/(a(1 + e));   us := m / b_min
> Mercury's miss  := |century(Theta(Y; u_a, u_p)) - Theta_obs| / sigma_M
> Cassini's miss  := |gammaP - gammaP_obs| / sigma_C
>
> gamma1 <= -1          : Cassini at its rays, c <= (K us/(1 - K us^2)) exp(us/(1 - K us^2))     (R-b)
> -1 < gamma1 <= g_c    : Mercury: century(Theta(Y)) <= century(Theta(Y0)) + century(R_M)          (both readings)
> gamma1 >  g_c         : Cassini: gammaP >= min(1 + gamma1, q_minus(us)) - 1 - Delta_var(us)     (R-b)
>                                  gammaP  = gamma1                                                (R-a)
> least of the larger miss over every gamma1  >=  the level of the entry, for K up to its threshold
> ```
