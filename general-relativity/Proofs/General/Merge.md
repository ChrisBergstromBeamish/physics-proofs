# Physics proofs for `Merge.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Merge.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean)

One section per Lean proof, under the Lean proof's own name. The general derivation of all three is `doc8\derive\OWN_BOUNDARY.md`, sections G1 and G2, as corrected by its independent check `reviews\CHECK-OWNB.md` (in the working folder of the documents).

---

## `merge_of_own_surfaces`

The author (25 November 2026), of a single boundary for all frames, general relativity's premise: "This is true ONLY if you don't need to accelerate to go from rest from one frame to another frame."

Lean proof: [line 149](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L149)

**What it proves.** For every setting and every index type ι of observers (any number of them, at any places, on platforms or in any motion), each with its clock rate f_i > 0 in the units of A, the observer at infinite distance (for an observer in motion f/γ, [`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L592)), the step that merges the observers' own surfaces into the surface R ≤ 2G·𝓜_in/C² is stated exactly, with what it requires and what it costs:

- (M1) the factors cancel: an observer that reads the amount inside as 𝓜_in/f_i (A3.3) and lays its own unit over the area radius too (R/f_i) has the condition R ≤ 2G·𝓜_in/C², for every amount and every area radius R > 0;
- (M2) for every factor α_i > 0 that an observer puts on the amount and every factor φ_i > 0 that it puts on the length: the observers i and j have the same condition for every amount inside and every area radius exactly when α_i/φ_i = α_j/φ_j; and the observer i has the condition R ≤ 2G·𝓜_in/C² exactly when α_i = φ_i;
- (M3) with the amount as A3.3 converts it (α = 1/f) and the bridge's lengths (φ = 1): the observers i and j have the same condition exactly when their clock rates agree; the observer i has the condition R ≤ 2G·𝓜_in/C² exactly when its clock rate is 1;
- (M4) with law (T) on the surface, the amount brought in by A3.3, the length by φ_i and the holding acceleration brought in as ā·f_x/(f_i·φ_i^j): the law that the observer i writes for that surface holds the constant G_i exactly when G_i = G·φ_i^(2−j), for every real exponent j; and for every j ≠ 2, G·φ_i^(2−j) = G exactly when φ_i = 1;
- (M5) the one fixed number in every member's law, for the region's amount, is conserved among the members of any set D exactly when every clock rate in D is 1.

**What is under test.** The merge of the observers' surfaces into one is none of the objects of Einstein's that these pages test (his test, his one fixed number, a solution of his equations): it is the premise of general relativity that this theorem touches, one causal boundary shared by every observer (no printed line of the exhibits calls R = 2G𝓜/C² every observer's boundary: `reviews\CHECK-OWNB.md`, K1). Of those objects, (M5) tests his one fixed number, the amount of energy of the source written as one number, fixed at infinite distance and the same for every observer (1915, p. 833; 1916, p. 818, (69), and p. 819, (70a)); comparison side. It does not test his test ∇_μT^μν = 0, and it does not test a solution of his equations. The factors α and φ, the exponent j and the constant G_i are quantified in the statement, never assumed.

**Symbols.**
- G, C: the constants of the Lean's `Setting S` (C is `S.c`); 𝓜_in (`Min`): the amount of energy inside the surface of equal clock rate, in A's units.
- ι: any type that indexes observers; f_i (`fO i`): the clock rate of the observer i, in A's units.
- R: the area radius of the surface of equal clock rate, read by the observers on it.
- Λ(m) = 2G·m/C² (definition [`lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L138)): the length of an amount m. The condition of an observer for the surface is R ≤ Λ(the amount it reads), and its own surface is where equality holds.
- α_i, φ_i: the factors with which the observer i brings into its own account the two readings made by the observers on the surface: the amount inside and the area radius. Its condition is φ_i·R ≤ Λ(α_i·𝓜_in).
- k = 2G/C².
- For (M4): f_x, the clock rate of the observers on the surface; ā, their mean holding acceleration over it; j, any real exponent; G_i, the constant in the law that the observer i writes for the surface.
- For (M5): D, any set of observers; "conserved among D" is [`ConservedAmong`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L166): f_i·m_i = 𝓜 for every member i of D, here with m_i = 𝓜_in for every member and the setting's amount 𝓜_in.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
| G2 | f_i > 0 for every observer i | `hpos : ∀ i, 0 < fO i` | the class (a clock rate in A's units; for an observer in motion f/γ, `moving_observer_reads`) |
| G3 | Λ(m) = 2G·m/C² | definition [`lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L138) | DEFINITION |
| G4 | For (M1), (M2), (M3): R > 0, and for (M2), (M3) 𝓜_in > 0, quantified inside each conjunct | `0 < R`, `0 < Min` | the class (the equivalences hold over all reals as well) |
| G5 | For (M2): α_i > 0 and φ_i > 0 for every i | `∀ i, 0 < α i`, `∀ i, 0 < φ i` | the class; α and φ are the object of the statement, quantified |
| G6 | For (M3): α = 1/f | the substitution `fun l => 1 / fO l` | A3.3 (DEFINITION); for an observer in motion, read with f_i = f/γ: P12 (UNTRACED: the area radius of a surface at another place enters its account with no factor) |
| G7 | For (M3): φ = 1 | the substitution `fun _ => 1` | the bridge's B6 (DEFINITION of what A3.2 converts) |
| G8 | For (M4): f_x > 0, 𝓜_in > 0, φ_i > 0 | `0 < fx`, `0 < Min`, `0 < φi` | the class |
| G9 | For (M4): law (T) on the surface, ā·R² = G·𝓜_in/f_x | `abar * R ^ 2 = S.G * Min / fx` | DERIVED in `LAW_DERIVATION.md` D0-S from H-P (HINT) and the law at infinite distance (OBSERVED); a hypothesis here |
| G10 | For (M4): the holding acceleration brought into the observer i's account as ā·f_x/(f_i·φ_i^j) | the left side `(abar * fx / (fO i * φi ^ j)) * (φi * R) ^ 2` | A3.2 for its work per unit rest amount (f_x/f_i); the factor φ_i^(−j) for the lengths it carries is a HYPOTHESIS, quantified over every real j: how an acceleration enters an account whose lengths take a factor is not derived |
| G11 | For (M5): 𝓜_in > 0; D any set of observers | `hMin : 0 < Min`, `D : Set ι` | the class |

The index type, the clock rates, the factors, the amounts, the area radii and the exponent j are any. No hypothesis names a body, a centre, a shape, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used. P11 (HINT: the surface is the observer's causal boundary) is needed only to read these statements as statements about causal boundaries; every equation holds without it.

**Derivation.**

1. [`lengthOf_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L81): Λ(m) = k·m with k = 2G/C²; [`k_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L85): k > 0 (G1).
2. For every p > 0: &nbsp; p·R ≤ Λ(a·𝓜_in) ⟺ R ≤ k·𝓜_in·(a/p) &nbsp; (divide by p).
3. [`same_condition_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L90): for k, a, b > 0, &nbsp; (R ≤ k·𝓜_in·a ⟺ R ≤ k·𝓜_in·b for every 𝓜_in > 0 and every R > 0) ⟺ a = b. &nbsp; One direction: take 𝓜_in = 1 and R = k·a, which gives k·a ≤ k·b, so a ≤ b; then R = k·b gives b ≤ a. The other direction is immediate.
4. (M2), first part: step 2 rewrites the condition of the observer i as R ≤ k·𝓜_in·(α_i/φ_i), and that of j likewise; step 3 with a = α_i/φ_i and b = α_j/φ_j (G5) gives &nbsp; the same condition ⟺ α_i/φ_i = α_j/φ_j.
5. (M2), second part: Λ(𝓜_in) = k·𝓜_in·1; step 3 with b = 1 gives &nbsp; the condition R ≤ 2G·𝓜_in/C² ⟺ α_i/φ_i = 1 ⟺ α_i = φ_i.
6. (M1): conjunct (vi) of [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678), called and not proved again (K11 of the check): &nbsp; R/f_i ≤ Λ(𝓜_in/f_i) ⟺ R ≤ Λ(𝓜_in) &nbsp; for every R > 0: the factor 1/f_i stands on both sides and cancels.
7. (M3): (M2) with α = 1/f (G6) and φ = 1 (G7): &nbsp; 1/f_i = 1/f_j ⟺ f_i = f_j, &nbsp; and &nbsp; 1/f_i = 1 ⟺ f_i = 1 &nbsp; (G2).
8. (M4): law (T) (G9) gives ā·R²·f_x = G·𝓜_in. With φ_i > 0, φ_i^(2−j) = φ_i²/φ_i^j, so &nbsp; (ā·f_x/(f_i·φ_i^j))·(φ_i·R)² = (G·φ_i^(2−j))·(𝓜_in/f_i). &nbsp; Set equal to G_i·(𝓜_in/f_i) and divide by 𝓜_in/f_i ≠ 0 (G2, G8): &nbsp; G_i = G·φ_i^(2−j). &nbsp; For j ≠ 2: G·φ_i^(2−j) = G ⟺ φ_i^(2−j) = 1 (G > 0) ⟺ (2 − j)·ln φ_i = 0 ⟺ ln φ_i = 0 ⟺ φ_i = 1.
9. (M5): the first conjunct of [`conservedAmong_fixed_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L194), called with the region's amount 𝓜_in as the setting's amount (G11): &nbsp; f_i·𝓜_in = 𝓜_in for every i in D ⟺ f_i = 1 for every i in D.

**Result.** For every setting, every index type ι and every clock rate f_i > 0:

- (M1) for every i, every 𝓜_in and every R > 0: &nbsp; R/f_i ≤ Λ(𝓜_in/f_i) ⟺ R ≤ Λ(𝓜_in);
- (M2) for every α, φ > 0 and every i, j: &nbsp; (φ_i·R ≤ Λ(α_i·𝓜_in) ⟺ φ_j·R ≤ Λ(α_j·𝓜_in), for every 𝓜_in > 0 and R > 0) ⟺ α_i/φ_i = α_j/φ_j; &nbsp; and for every i: &nbsp; (φ_i·R ≤ Λ(α_i·𝓜_in) ⟺ R ≤ Λ(𝓜_in), for every 𝓜_in > 0 and R > 0) ⟺ α_i = φ_i;
- (M3) for every i, j: &nbsp; (R ≤ Λ(𝓜_in/f_i) ⟺ R ≤ Λ(𝓜_in/f_j), for every 𝓜_in > 0 and R > 0) ⟺ f_i = f_j; &nbsp; and for every i: &nbsp; (R ≤ Λ(𝓜_in/f_i) ⟺ R ≤ Λ(𝓜_in), for every 𝓜_in > 0 and R > 0) ⟺ f_i = 1;
- (M4) for every i and every f_x, ā, R, 𝓜_in, φ_i, G_i, j with f_x > 0, 𝓜_in > 0, φ_i > 0 and ā·R² = G·𝓜_in/f_x: &nbsp; ((ā·f_x/(f_i·φ_i^j))·(φ_i·R)² = G_i·(𝓜_in/f_i) ⟺ G_i = G·φ_i^(2−j)), &nbsp; and, for j ≠ 2, &nbsp; (G·φ_i^(2−j) = G ⟺ φ_i = 1);
- (M5) for every 𝓜_in > 0 and every set D: &nbsp; (f_i·𝓜_in = 𝓜_in for every i in D) ⟺ (f_i = 1 for every i in D). ∎

**What it means.** The surface R ≤ 2G·𝓜_in/C² for every observer is exactly the statement that every observer brings the length into its account with the same factor as the amount, α_i = φ_i (M2): a statement about how two readings, the amount and the length, enter each observer's account, by which the number of an observer is carried to every other. A3.3 and the bridge fix those factors (α = 1/f, φ = 1), and then each observer has its own surface, the observers i and j have the same surface exactly when their clock rates agree, and the surface R ≤ 2G·𝓜_in/C² is the surface of the observers whose clock rate is 1 (M3). Wherever the clock rates differ, the merge needs one of two things, and (M4), (M5) give the price of each: a constant G·φ_i^(2−j) in the law of the observer i in place of the one G, which for every j ≠ 2 is G only where φ_i = 1 (with j = 1, G_i = G·φ_i; with j = 0, G_i = G·φ_i²; with j = 2, G_i = G for every φ_i, and form (a) of the merge, φ_i = α_i = 1/f_i, then conflicts only with the bridge's B6, a DEFINITION); or the one fixed number in every observer's law, which is not conserved among any set of observers in which a clock rate is not 1.

**The premise of general relativity this touches.** The step by which general relativity merges the observers' different surfaces into one: one causal boundary shared by every observer. Stated as a premise: the surface R = 2G𝓜/C² is the causal boundary of every observer. By (M2), that premise is exactly the hypothesis α_i = φ_i for every observer; by (M3), A3.3 with the bridge's lengths gives it exactly where the clock rates agree; by (M4) and (M5), every other way of making it costs either the one G in the law of an observer whose clock rate is not 1 (for every j ≠ 2) or the conservation of the one fixed number where a clock rate is not 1. The burden is on the premise wherever the observers' clock rates differ. Where the premise and the theorem give the same surface (observers whose clock rate is 1), that agreement is not a result.

**The observation that could decide.** For the merge made with the one fixed number in each observer's law: the holding acceleration of observers on platforms at places of different clock rate, with the area radius of their surface of equal clock rate: law (T) gives ā·R² = G·𝓜_in/f; the one fixed number gives ā·R² = G·𝓜_in (`doc8\derive\OWN_BOUNDARY.md`, G2.5, item 1). For the merge made with the length laid in each observer's own unit: the constant in the law that an observer writes for a surface of equal clock rate away from its own place, with the readings there brought into its account: G under A3.3 with the bridge's lengths, G·φ_i^(2−j) under the merge (G2.5, item 2, there with j = 0; how a laboratory reads G from its own apparatus is not yet derived, Document 6, NU-9, so its computation for a given apparatus is not on file). For which surface is an observer's causal boundary, no observation of what an observer receives is named that separates the surface shared by every observer from each observer's own (G2.5, item 3).

**What it does not show.** As the Lean file states it:
- Reading the surface as the observer's causal boundary: P11 (HINT); every equation holds without it, and no statement here makes that reading.
- How an acceleration enters an account whose lengths take a factor: not derived; (M4) holds for every exponent j, the factor φ_i^(−j) a HYPOTHESIS.
- For observers in motion, (M3) is read with f_i = f/γ under P12 (UNTRACED).
- (M1) is conjunct (vi) of `own_length_surface_of_every_observer`, called here, not proved again.
- Any statement about a solution of Einstein's equations.

**How to calculate with it.**

```
INPUT  f_i          the clock rate of each observer i, in the units of A (f/gamma for an observer in motion)
       alpha_i      the factor observer i puts on the amount inside, M_in, read on the surface
       phi_i        the factor observer i puts on the area radius R, read on the surface
       G, C

k        := 2 G / C^2
zeta_i   := (alpha_i / phi_i) * k * M_in / R     # observer i: on or inside its own surface where zeta_i >= 1
same surface for observers i and j   exactly when alpha_i/phi_i = alpha_j/phi_j          (M2)
the surface R <= 2 G M_in / C^2      exactly when alpha_i = phi_i                         (M2)

# A3.3 and the bridge: alpha_i = 1/f_i, phi_i = 1                                         (M3)
zeta_i   := zeta_A / f_i              # each observer carries its own number
same surface exactly when f_i = f_j;  the surface R <= 2 G M_in / C^2 exactly when f_i = 1

# the price of the merge                                                                  (M4), (M5)
G_i      := G * phi_i^(2 - j)        # the constant in observer i's law, for the exponent j
           # j = 1: G phi_i;   j = 0: G phi_i^2;   j = 2: G for every phi_i
the one fixed number M_in in every member's law: f_i * M_in = M_in for every member exactly when every f_i = 1
```

---

## `own_surfaces_one_iff_fdr_zero`

The author (3 December 2026): "N=1 ONLY in the special case at infinity or where there is a path of f dot dr where the integral is zero"

Lean proof: [line 332](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L332)

**What it proves.** (M6) of the merge, at places, with the path. For every real normed space E of places, every setting, every clock rate f of moments and places, every moment T, every acceleration g that holds an observer on a platform and every path x from x(a) to x(b) at the moment T, with the clock step ∇f = g/C² at the places of the path, a positive clock rate there and a continuous integrand: the observers on platforms at the two ends of the path have the same condition, for every amount inside and every area radius, exactly when the integral of f · dr along the path is zero.

**What is under test.** None of Einstein's objects: not his test, not his one fixed number, not a solution of his equations. The theorem touches the premise of general relativity named below.

**Symbols.**
- E: the places, any real normed space; f(T, p): the clock rate, in A's units, of the observer on a platform at the place p at the moment T (`f : ℝ × E → ℝ`).
- g(T, p): the acceleration that holds an observer on a platform at p, as a linear map on directions (`g : ℝ × E → E →L[ℝ] ℝ`).
- A path x(s), for s between a and b in either order (the Lean's `Set.uIcc a b`), with the velocity x′(s); its ends x(a) and x(b).
- W/C² = ∫ₐᵇ g(T, x(s))(x′(s))/(C² f(T, x(s))) ds: the integral of f · dr along the path.
- Λ, 𝓜_in, R as in the section above.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
| G2 | x has the velocity x′(s) at every s between a and b | `hx` | mathematics |
| G3 | The clock step at the places of the path, at the moment T: p ↦ f(T, p) has at x(s) the derivative g(T, x(s))/C² | `hstep` | DERIVED from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330) |
| G4 | f(T, x(s)) > 0 at every s between a and b | `hpos` | mathematics |
| G5 | s ↦ g(T, x(s))(x′(s))/(C² f(T, x(s))) is continuous between a and b | `hk` | mathematics |

The space of places, the clock rate, the moment, the holding acceleration and the path are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. [`cond_platform_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L293): for f_a, f_b > 0, &nbsp; (R ≤ Λ(𝓜_in/f_a) ⟺ R ≤ Λ(𝓜_in/f_b), for every 𝓜_in > 0 and R > 0) ⟺ f_a = f_b. &nbsp; Λ(𝓜_in/f) = k·𝓜_in·(1/f), and [`same_condition_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L90) with a = 1/f_a, b = 1/f_b gives 1/f_a = 1/f_b, that is f_a = f_b.
2. f_a = f(T, x(a)) > 0 and f_b = f(T, x(b)) > 0 (G4 at the ends).
3. Conjunct (i) with the path of [`own_length_surface_of_every_observer`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L678) (CB-L1), with G2 to G5: &nbsp; ln f_b − ln f_a = W/C².
4. So the same condition ⟺ f_a = f_b ⟺ ln f_b − ln f_a = 0 (ln is one to one on the positive numbers) ⟺ W/C² = 0. ∎

**Result.** For every E, every setting, every f, T, g and every path with G2 to G5: &nbsp; (R ≤ Λ(𝓜_in/f(T, x(a))) ⟺ R ≤ Λ(𝓜_in/f(T, x(b))), for every 𝓜_in > 0 and R > 0) &nbsp; ⟺ &nbsp; ∫ₐᵇ g(T, x(s))(x′(s))/(C² f(T, x(s))) ds = 0. ∎

**What it means.** The observers on platforms at the ends of any path have the same own surface, for every amount and every area radius, exactly where the integral of f · dr between them is zero, and different own surfaces wherever it is not. The Lean file adds two substitutions, each with no proof of its own: with the observer A at infinite distance at one end, by (M3) and [`clock_one_iff_fdr_integral_to_infinity_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L126), an observer has A's surface exactly when the integral of f · dr from its place out to infinite distance is zero; for observers in any motion, with P12 (UNTRACED), (M3) with f_O = f/γ, whose condition f_O = f_O′ is I(O, O′) = 0 of [`fixed_amount_conserved_iff_fdr_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Circumstances.lean#L419).

**The premise of general relativity this touches.** One causal boundary shared by every observer. The mathematics gives the observers the same surface exactly where the integral of f · dr between the observers is zero: that is the first of the two circumstances in which Einstein's definition of conservation holds (`fixed_amount_conserved_iff_fdr_zero`). The burden is on the premise wherever that integral is not zero. Reading the surface as a causal boundary is P11 (HINT).

**The observation that could decide.** The integral of f · dr between the platforms is read through their clock rates: by step 3, f_b/f_a = exp(W/C²), the ratio of the rates of the clocks on the platforms (light sent between them, read on each platform's clock). For which surface is an observer's causal boundary, no observation of what an observer receives is named that separates the surface shared by every observer from each observer's own (`doc8\derive\OWN_BOUNDARY.md`, G2.5, item 3).

**What it does not show.** As the Lean file states it:
- The readings with A at infinite distance and for observers in motion are substitutions stated in its text, each with no Lean statement of its own; the reading for observers in motion rests on P12 (UNTRACED).
- Reading the surface as a causal boundary: P11 (HINT).
- Any statement about a solution of Einstein's equations.

**How to calculate with it.**

```
INPUT  f(T, p)     the clock rate of the observer on a platform at p, at the moment T, in A's units
       g(T, p)     the holding acceleration at p, with the clock step: grad f = g / C^2
       x(s)        any path at the moment T from x(a) to x(b), with f > 0 along it

W/C^2 := integral of g(T, x(s))(x'(s)) / (C^2 f(T, x(s))) ds from a to b    # = ln f(T, x(b)) - ln f(T, x(a))
the observers at x(a) and x(b) have the same own surface for every amount and radius   exactly when   W/C^2 = 0
```

---

## `own_surface_at_own_place`

Lean proof: [line 379](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Merge.lean#L379)

**What it proves.** (M7) of the merge, the condition at an observer's own place. For every setting, every clock rate f_O > 0 of an observer at a place whose surface of equal clock rate has the clock rate f_x > 0, the area radius R > 0 and the amount inside 𝓜_in, with law (T) there: the observer lies on or inside its own surface, R ≤ Λ(𝓜_in/f_O), exactly when f_O/f_x ≤ 2ā·R/C²; and for an observer in motion, f_O = f_x/γ with γ > 0, exactly when 1/γ ≤ 2ā·R/C².

**What is under test.** None of Einstein's objects (his test, his one fixed number, a solution of his equations). The theorem touches the premise of general relativity named below.

**Symbols.** f_O: the clock rate of the observer, in A's units; f_x, R, 𝓜_in, ā: the clock rate, the area radius, the amount inside and the mean holding acceleration of the surface of equal clock rate through the observer's place; γ > 0: for an observer in motion, f_O = f_x/γ ([`moving_observer_reads`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Motion.lean#L592)); Λ as above.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` | DEFINITION |
| G2 | f_O > 0, f_x > 0, R > 0 | `hfO`, `hfx`, `hR` | the class |
| G3 | Law (T) on the surface: ā·R² = G·𝓜_in/f_x | `hlaw` | DERIVED in `LAW_DERIVATION.md` D0-S from H-P (HINT) and the law at infinite distance (OBSERVED); a hypothesis here |
| G4 | For the second conjunct: γ > 0 and f_O = f_x/γ | `0 < γ`, `fO = fx / γ` | A3.3 in motion (`moving_observer_reads`); the area radius enters O's account with no factor: the element of the surface at O's own place lies across O's motion (the bridge's C7, special relativity at a place, IMPORT, reduced), but the area radius is the area of the whole surface, most of it at other places, so its entering O's account with no factor is P12 (UNTRACED) (`reviews\CHECK-OWNB.md`, K4) |

The clock rates, the area radius, the amount, the holding acceleration and γ are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used.

**Derivation.**

1. Λ(𝓜_in/f_O) = 2G·𝓜_in/(f_O·C²) (G3 of the first section).
2. Law (T) (G3): G·𝓜_in = ā·R²·f_x.
3. So R ≤ Λ(𝓜_in/f_O) ⟺ R ≤ 2ā·R²·f_x/(f_O·C²) ⟺ f_O·C²·R ≤ R·(2ā·R·f_x) &nbsp; (f_O·C² > 0) &nbsp; ⟺ f_O·C² ≤ 2ā·R·f_x &nbsp; (R > 0) &nbsp; ⟺ f_O/f_x ≤ 2ā·R/C² &nbsp; (f_x > 0, C² > 0).
4. In motion (G4): f_O/f_x = (f_x/γ)/f_x = 1/γ, and step 3 gives R ≤ Λ(𝓜_in/f_O) ⟺ 1/γ ≤ 2ā·R/C². ∎

**Result.** For every setting and every f_O, f_x, ā, R, 𝓜_in with G2 and G3: &nbsp; (R ≤ Λ(𝓜_in/f_O) ⟺ f_O/f_x ≤ 2ā·R/C²), &nbsp; and for every γ > 0 with f_O = f_x/γ: &nbsp; (R ≤ Λ(𝓜_in/f_O) ⟺ 1/γ ≤ 2ā·R/C²). ∎

**What it means.** Each observer has its own condition at its own place, a finite value: on a platform (f_O = f_x) it is 1 ≤ 2ā·R/C²; in motion it is 1/γ ≤ 2ā·R/C², so that an observer passing a place fast enough (γ ≥ C²/(2ā·R), where ā·R > 0) lies on or inside its own surface there. No clock rate reaching zero enters it.

**The premise of general relativity this touches.** One causal boundary shared by every observer, the same whatever the observer's motion. The mathematics gives each observer its own condition at its own place, and for observers at the same place it depends on their motion through γ. The burden is on the premise. Reading the surface as a causal boundary is P11 (HINT).

**The observation that could decide.** At the observer's own place: the holding acceleration ā and the area radius R of the surface of equal clock rate through it, read there, give 2ā·R/C², to be set beside f_O/f_x (on a platform, 1; in motion, 1/γ). No observation of what an observer receives is named that separates the surface shared by every observer from each observer's own (`doc8\derive\OWN_BOUNDARY.md`, G2.5, item 3).

**What it does not show.** As the Lean file states it:
- The moving conjunct reads the area radius in O's account with no factor: P12 (UNTRACED).
- Reading the surface as a causal boundary: P11 (HINT).
- Any statement about a solution of Einstein's equations.

**How to calculate with it.**

```
INPUT  f_O          the observer's clock rate, in A's units (f_x / gamma for an observer in motion)
       f_x, R, abar the clock rate, area radius and mean holding acceleration of the surface
                    of equal clock rate through the observer's place, with law (T): abar R^2 = G M_in / f_x

on or inside its own surface   exactly when   f_O / f_x <= 2 abar R / C^2
on a platform (f_O = f_x):                    1         <= 2 abar R / C^2
in motion (f_O = f_x / gamma):                1 / gamma <= 2 abar R / C^2
```
