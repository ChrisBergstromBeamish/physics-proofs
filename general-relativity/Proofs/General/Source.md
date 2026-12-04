# Physics proofs for `Source.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `complete_amount`

Lean proof: [line 130](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L130)

**What it proves.** For any finite set of entries of every form, each with any value in A's units, and any division of the entries among pieces in which the shares of each entry add up to one: the amounts of the pieces add up to the complete amount 𝓜 = (1/C²) Σₑ E(e); so the total does not depend on the division; and the assignment of each entry to exactly one piece is an instance.

**Symbols.**
- s: a finite set of entries e of any type: the rest energy of each body, the energy of motion of each, every potential energy of every grouping of bodies, every form of energy.
- E(e): the energy of the entry e in A's units, A being the observer at infinite distance. Any real number: a potential energy may be negative.
- C: the speed of light; the statement holds for every real C.
- t: a finite set of pieces j of any type (for the documents, the insides of closed surfaces that divide a region).
- σ(e, j): the share of the entry e in the piece j, any real number. σ′: another sharing.
- 𝓜 = `completeAmount C s E` = (Σₑ E(e))/C² ([line 130](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L130)): the complete amount (axiom A3, item 1: every form of energy entered in A's units, 𝓜 = E/C²).
- 𝓜_j(σ) = `pieceAmount C s E σ j` = (Σₑ σ(e, j) E(e))/C² ([line 130](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L130)): the amount of the piece j.
- π: an assignment of each entry to a piece; its shares are σ_π(e, j) = 1 if π(e) = j, else 0.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | Σ_(j∈t) σ(e, j) = 1 for every e in s: each entry added in once | hypothesis `hσ` |
| G2 | Σ_(j∈t) σ′(e, j) = 1 for every e in s | hypothesis `hσ'` |
| G3 | For the third part: π(e) is in t for every e in s | the hypothesis of the third part |

s, E, C, t, σ, σ′ and π are any.

**Derivation.**

*Part 1: the pieces add up to the complete amount (`pieces_add_up`, [line 130](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L130)).*

1. A sum of quotients by C² is the quotient of the sum, and finite sums can be exchanged: &nbsp; Σⱼ 𝓜_j(σ) = (Σⱼ Σₑ σ(e, j) E(e))/C² = (Σₑ E(e) Σⱼ σ(e, j))/C².
2. G1: &nbsp; Σⱼ 𝓜_j(σ) = (Σₑ E(e))/C² = 𝓜.

*Part 2: the total does not depend on the division.*

3. Steps 1 and 2 with σ′ (G2): Σⱼ 𝓜_j(σ′) = 𝓜. So &nbsp; Σⱼ 𝓜_j(σ) = Σⱼ 𝓜_j(σ′).

*Part 3: each entry in exactly one piece.*

4. For every e in s, the shares σ_π(e, j) over j in t are 1 at j = π(e), which is in t (G3), and 0 elsewhere: &nbsp; Σ_(j∈t) σ_π(e, j) = 1.
5. Steps 1 and 2 with σ_π: &nbsp; Σⱼ 𝓜_j(σ_π) = 𝓜.

**Result.**

- Σ_(j∈t) 𝓜_j(σ) = 𝓜;
- Σ_(j∈t) 𝓜_j(σ) = Σ_(j∈t) 𝓜_j(σ′);
- for every assignment π of the entries to pieces of t: Σ_(j∈t) 𝓜_j(σ_π) = 𝓜. ∎

**What it means.** The complete amount of energy is the sum of every entry, each added in once, and every division of the entries among pieces, such as the insides of closed surfaces, gives the same total. It places no entry: it holds for every sharing, so it holds wherever the rest-energy equivalent of a potential energy sits.

---

## `complete_amount_measure`

Lean proof: [line 164](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L164)

**What it proves.** For an arbitrary distribution of energy, given as a signed measure on any space of entries, and every countable division of the entries into measurable pieces that do not overlap and cover them: the amounts of the pieces add up to the complete amount, and every two such divisions give the same total.

**Symbols.**
- α: any measurable space of entries (it need not be the space of places).
- E: a signed measure on α: E(X) is the energy, in A's units, of the entries in the measurable set X. Point amounts, densities, every potential energy and mixtures of them are signed measures; negative values are allowed. A signed measure adds every part in once (axiom A3, item 1, for a continuum of entries).
- C: the speed of light; the statement holds for every real C.
- A_i, for i in a countable set ι: the pieces of a division. B_j, for j in a countable set κ: the pieces of another division.
- Σᵢ E(A_i)/C² = E(α)/C² (`HasSum`): the series of the pieces' amounts converges, in every order, to the complete amount E(α)/C². ∑′: the sum of such a series.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | ι is countable | `[Countable ι]` |
| G2 | Every A_i is measurable | hypothesis `hA` |
| G3 | A_i and A_k do not overlap for i ≠ k | hypothesis `hd` |
| G4 | ⋃ᵢ A_i = α: the pieces cover the entries | hypothesis `hU` |
| G5 | For the second part: κ is countable, every B_j is measurable, B_j and B_l do not overlap for j ≠ l, and ⋃ⱼ B_j = α | the hypotheses of the second part |

α, E and C are any.

**Derivation.**

1. A signed measure is countably additive over measurable sets that do not overlap (`hasSum_of_disjoint_iUnion`; G1, G2, G3): &nbsp; Σᵢ E(A_i) = E(⋃ᵢ A_i), the series converging in every order.
2. G4: &nbsp; Σᵢ E(A_i) = E(α).
3. Divide every term by C²: &nbsp; Σᵢ E(A_i)/C² = E(α)/C².
4. Steps 1 to 3 for the division B (G5): &nbsp; Σⱼ E(B_j)/C² = E(α)/C².
5. A convergent series has one sum: &nbsp; ∑′ᵢ E(A_i)/C² = E(α)/C² = ∑′ⱼ E(B_j)/C².

**Result.** Σᵢ E(A_i)/C² converges to E(α)/C²; and for every countable division B of the same kind, ∑′ᵢ E(A_i)/C² = ∑′ⱼ E(B_j)/C². ∎

**What it means.** For an arbitrary distribution of energy, point amounts, densities, every potential energy and any mixture of them, every way of cutting the entries into countably many pieces gives the same complete amount. It places nothing: no entry is given a place, and the division is any division.

---

## `law_from_point_amount`

Lean proof: [line 383](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L383)

**What it proves.** From the hint that the curvature total of a region is one function of the complete amount of energy inside it, the additivity of both totals over every division, the bound of that function on an interval, and the observation at infinite distance: the curvature total of every region that divides into pieces of total below ε in size is G times the complete amount inside it, with one constant G (law (T)); the same G holds in the units of every observer on a platform; and only the first power of the clock rate keeps G the same for every observer.

**Symbols.**
- R: any type of regions of places at a moment. It may hold the regions of every arrangement at once.
- Div(V, V₁, V₂): the region V is divided into the disjoint pieces V₁ and V₂.
- K(V): the curvature total of the region V. The documents read it as K(V) = (C/4π) ∫_V (Σₙ Cₙ) √(−det ĝ) d³x: the time–time curvature on M3,1 summed over V, with Σₙ Cₙ the clock curvatures summed over orthogonal directions on the rulers ([`clock_curv_sum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L962)) and √(−det ĝ) d³x the volume of M3,1 per unit of A's time. The curvature is the mathematical definition of curvature on M3,1 (the Riemann curvature of ĝ = −C²f²dT² + h). The theorem takes K as any real function of the regions.
- M(V): the complete amount of energy inside V, in A's units, 𝓜_inside(V): every entry once (axiom A3, item 1).
- φ: the function of the hint.
- G: a real constant. ε > 0: a size of totals. σ: a sign, 1 or −1.
- V₀: a region.
- f_p: the clock rate of an observer on a platform, any f_p > 0.
- k: any real exponent. c₁, c₂: any positive clock rates with c₁ ≠ c₂.
- ψ(y) = φ(σy): φ read along the sign σ.

**Given.**

The definition `DividesSmall` ([line 383](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L383)): the region V divides small when |M(V)| < ε, or when Div(V, V₁, V₂) with V₁ and V₂ each dividing small. In words: V divides, by successive divisions into disjoint pieces, into finitely many pieces whose totals lie between −ε and ε. The number of pieces is not fixed; it enters only the transitive argument of step 8, and the argument needs it.

| | Statement | In the Lean |
|---|---|---|
| G1 | The curvature total adds over every division: Div(V, V₁, V₂) ⟹ K(V) = K(V₁) + K(V₂) | hypothesis `hKadd` |
| G2 | The complete amount adds over every division: Div(V, V₁, V₂) ⟹ M(V) = M(V₁) + M(V₂) | hypothesis `hMadd` |
| G3 | The hint: K(V) = φ(M(V)) for every region V | hypothesis `hHP` |
| G4 | ε > 0 | hypothesis `hε` |
| G5 | σ = 1 or σ = −1 | hypothesis `hσ` |
| G6 | φ is bounded on the totals of the sign σ and of size below ε: there is a B with \|φ(y)\| ≤ B whenever σy ≥ 0 and \|y\| < ε | hypothesis `hφ` |
| G7 | Every pair of totals a, b of the sign σ and of size below ε is reached by the pieces of a division: there are V, V₁, V₂ with Div(V, V₁, V₂), M(V₁) = a and M(V₂) = b | hypothesis `hreach` |
| G8 | Where a total −σb of the other sign occurs (0 < b < ε), the pair σb, −σb is reached by the pieces of a division: there are W, W₁, W₂ with Div(W, W₁, W₂), M(W₁) = σb and M(W₂) = −σb | hypothesis `hopp` |
| G9 | V₀ divides small | hypothesis `hV₀` |
| G10 | M(V₀) ≠ 0 | hypothesis `hM₀` |
| G11 | K(V₀) = G · M(V₀) | hypothesis `hobs` |

The labels.
- G1: mathematics: K is an integral over the region, with the curvature as DEFINITION, the mathematical definition of curvature on M3,1.
- G2: DEFINITION (axiom A3, item 1; [`complete_amount`](#complete_amount) and [`complete_amount_measure`](#complete_amount_measure)).
- G3: the hint, HINT: the curvature total of a region is one function of the complete amount inside it, for every arrangement and every bounded region. With R holding the regions of every arrangement, the region V₀ of G9 to G11 fixes G for every region of every arrangement, zero totals included. It uses the totals only and places nothing.

  The author (24 November 2026): "In our model, we can represent the gravitational curvature in a gausian surface by a point mass."

  The author (25 November 2026): "We can take anything, and represent it with a point mass."

  The author (3 December 2026): "we just know that the curvature is determined by the potential energy's rest-energy equivalent."
- G4, G5, G7, G8: the class: an arbitrary distribution of energy whose density is continuous and not zero at some place, of the sign σ (σ = −1 covers a density that is negative there). Every pair of totals of the sign σ and of size below ε is reached by disjoint pieces: half-balls on the opposite sides of a plane through that place, their radii chosen apart. Where a total of the other sign occurs, the pair σb and −σb is reached by disjoint pieces.
- G6: in the physics this is not a further premise. It is DERIVED from the class: each such total is the total of a half-ball whose volume is at most a multiple of the total, and the curvature total of a region is at most its volume times a bound of √(det h)·h^{ab}∇_a∇_b f, since the clock rate has two continuous derivatives and the rulers one. The function only has to be bounded on an interval: no continuity of φ is assumed.
- G9, G10, G11: OBSERVED, at infinite distance: r²|a| → G𝓜, with a the holding acceleration at the area radius r of a surface around all the energy. On a region V₀ that holds all the energy of its arrangement, divides small and has a total that is not zero, the curvature total is G times the amount; V₀ fixes the constant.

Every type of regions, every division, every K and M that add over it, every φ, G, ε and σ are covered; no space, body, centre, number of bodies, chosen clock, chosen power or special place is in a hypothesis.

**Derivation.**

1. G5: &nbsp; σσ = 1 and |σy| = |y| for every y.
2. ψ is additive on [0, ε): for a, b in [0, ε), G7 at the totals σa and σb gives V, V₁, V₂ with Div(V, V₁, V₂), M(V₁) = σa and M(V₂) = σb; G2 gives M(V) = σ(a + b); G1 with G3 gives φ(σ(a + b)) = φ(σa) + φ(σb), that is &nbsp; ψ(a + b) = ψ(a) + ψ(b).
3. ψ is bounded on [0, ε): G6 with step 1.
4. `additive_near_zero_linear` (Lean line 193), Cauchy's functional equation in a local form: a function additive on [0, ε) and bounded there is linear there, ψ(y) = c·y for every y in [0, ε), with c = ψ(ε/2)/(ε/2). Its steps:
   - ψ(0) = 0 (additivity at 0 and 0), and ψ(n·y) = n·ψ(y) for every whole number n with n·y < ε (induction on n);
   - for each n, with δₙ = (ε/2)/(n + 1): ψ(ε/2) = (n + 1)·ψ(δₙ), so c·δₙ = ψ(δₙ); write y = mₙδₙ + rₙ, with mₙ a whole number and 0 ≤ rₙ < δₙ; then ψ(y) − c·y = ψ(rₙ) − c·rₙ;
   - (n + 1)·rₙ < ε/2 < ε, so (n + 1)·|ψ(rₙ)| = |ψ((n + 1)rₙ)| ≤ B, and |c·rₙ| ≤ |c|·(ε/2)/(n + 1); so &nbsp; |ψ(y) − c·y| ≤ (B + |c|·ε/2)/(n + 1) for every n;
   - the right side goes to zero as n grows, so ψ(y) = c·y. The whole multiples are used only inside this transitive argument, and the argument needs them. Continuity is not assumed.
5. Put λ = c·σ. For every total y with σy ≥ 0 and |y| < ε: &nbsp; φ(y) = ψ(σy) = c·σy = λ·y.
6. φ(0) = 0 (step 5 at y = 0).
7. Every region V with |M(V)| < ε has K(V) = λ·M(V). If σM(V) ≥ 0, this is G3 with step 5. Otherwise put b = −σM(V), so 0 < b < ε and M(V) = −σb; G8 gives W, W₁, W₂ with Div(W, W₁, W₂), M(W₁) = σb and M(W₂) = −σb; G2 gives M(W) = 0; G1 with G3 and step 6 give 0 = φ(σb) + φ(−σb) = λσb + φ(−σb); so &nbsp; K(V) = φ(−σb) = −λσb = λ·M(V).
8. Every region V that divides small has K(V) = λ·M(V), by induction on its division (the transitive argument): a piece with |M(V)| < ε is step 7; for Div(V, V₁, V₂) with V₁ and V₂ dividing small, G1 and G2 give K(V) = K(V₁) + K(V₂) = λM(V₁) + λM(V₂) = λM(V).
9. Step 8 at V₀ (G9) and G11: &nbsp; λ·M(V₀) = K(V₀) = G·M(V₀), and M(V₀) ≠ 0 (G10), so &nbsp; λ = G.
10. Part (ii): for every region V that divides small and every f_p > 0: &nbsp; K(V)/f_p = G·M(V)/f_p = G·(M(V)/f_p).
11. Part (iii): for every k, every c₁ > 0 and c₂ > 0 with c₁ ≠ c₂, and G ≠ 0: c₁^(k−1)·G = c₂^(k−1)·G gives c₁^(k−1) = c₂^(k−1); if k − 1 ≠ 0, the power y ↦ y^(k−1) takes different values at different positive y (`Real.rpow_left_inj`), against c₁ ≠ c₂; so k − 1 = 0. Conversely, k − 1 = 0 makes both sides G.

**Result.**

- K(V) = G·M(V) for every region V that divides small;
- K(V)/f_p = G·(M(V)/f_p) for every region V that divides small and every f_p > 0;
- for every k, every c₁ > 0 and c₂ > 0 with c₁ ≠ c₂, and G ≠ 0: c₁^(k−1)·G = c₂^(k−1)·G ⟺ k − 1 = 0. ∎

**What it means.** The curvature total of every region is G times the complete amount of energy inside it, by one law for every arrangement: this follows from the author's hint that the curvature of a region is determined by the complete amount inside it, with the additivity of both totals and the observation at infinite distance. That the law is linear is derived, not assumed, and it needs only that the function be bounded on an interval. Every observer on a platform writes the same law in its own units, amounts and durations converted by its clock rate, with the same G. Were each place's holding acceleration converted with the power k of the clock rate, the constant would be G·c^(k−1) on the surface of clock rate c: it is the same on every surface of equal clock rate and for every observer only for the first power.
