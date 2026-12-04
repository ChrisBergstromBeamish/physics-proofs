# Physics proofs for `Members.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Members.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `member_einstein`

Lean proof: [line 184](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L184)

**What it proves.** For every constant C ≠ 0 and every continuous linear function ℓ on the places, the still arrangement with the clock rate f = exp ∘ ℓ and flat rulers has, at every point, with a_i = ℓ(e_i) and |a|² = Σ_k a_k²: G_00 = 0, G_0i = G_i0 = 0 and G_ij = |a|² δ_ij − a_i a_j.

**Symbols.**
- x = (t, y): a point of the coordinates, with the time coordinate t (index 0) and the place y, a point of the grid ℝ³ of three distance coordinates (indices i, j, k, a, b). `placeOf x` = y.
- e_i: the unit step along the distance coordinate i (`Pi.single i 1`). ℓ: a continuous linear function on the places; a_i = ℓ(e_i), the components of its gradient; |a|² = Σ_k a_k². δ_ij: 1 if i = j, else 0.
- f = `expClock ℓ` ([line 184](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L184)): the clock rate f(y) = exp(ℓ(y)). `flatRulers` (line 85): h = 1, the identity at every place.
- g = `arrangementMetric C f 1`: g_00 = −C² f(y)², g_0i = g_i0 = 0, g_ij = δ_ij; the metric −C²f² dt² + h of a still arrangement.
- ∂_a: the derivative along the distance coordinate a (`pdS`). ∇_a∇_b f = ∂_a∂_b f − Γ^m_ab ∂_m f: the covariant second derivative of f on the rulers (`covHess`), with Γ^m_ab the connection of the rulers h alone (`rulerChr`).
- R_μν, R, G_μν, g^μν: the curvature of the metric on M3,1, as in the physics proof of [`conservation_and_bianchi_do_not_give_einstein`](DoesNotImply.md#conservation_and_bianchi_do_not_give_einstein).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hC` |

ℓ is any continuous linear function on the places (zero included), and the statement holds at every point x.

**Derivation.**

1. The family lies in the class of [`still_metric_curvature`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L788) on all the places (`stillArrangement_member`): C ≠ 0 (G1); ℝ³ is open; f = exp ∘ ℓ is smooth and positive; h = 1 has constant components and is symmetric and positive definite.
2. ℓ is its own derivative, so by the derivative of a composite function: &nbsp; ∂_b f = a_b f (`pdS_expClock`), and ∂_a∂_b f = f a_a a_b (`pdS_pdS_expClock`).
3. The connection of flat rulers is zero, since the derivatives of constant components are zero (`rulerChr_flat`). So, by `covHess_spatial`: &nbsp; ∇_a∇_b f = ∂_a∂_b f = f a_a a_b (`covHess_member`).
4. [`still_metric_curvature`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L788), for every clock rate and rulers of its class: R_00 = C² f h^ab ∇_a∇_b f; R_0i = R_i0 = 0; R_ij = Ric(ĝ₁)_ij − (1/f) ∇_i∇_j f, with ĝ₁ the metric with the same rulers and the clock rate 1; and the spatial block of g⁻¹ is h⁻¹.
5. Here h⁻¹ = 1, so with step 3: &nbsp; R_00 = C² f · f Σ_k a_k² = C² f² |a|² (`ricci_member`).
6. ĝ₁ = diag(−C², 1, 1, 1) is the same at every point, so its Ricci tensor is zero: every derivative of a constant metric is zero, so Γ = 0 and the curvature is zero (`ricci_const`). With step 3: &nbsp; R_ij = −(1/f) f a_i a_j = −a_i a_j (`ricci_member`).
7. g⁻¹ = diag(−1/(C²f²), 1, 1, 1) (`metricInv_arrangement`; f > 0, C ≠ 0). The scalar curvature: &nbsp; R = g^00 R_00 + Σ_i R_ii = −|a|² − |a|² = −2|a|².
8. The Einstein tensor, G_μν = R_μν − ½ R g_μν: &nbsp; G_00 = C²f²|a|² − ½ (−2|a|²)(−C²f²) = 0; &nbsp; G_0i = G_i0 = 0 − ½ R · 0 = 0; &nbsp; G_ij = −a_i a_j − ½ (−2|a|²) δ_ij = |a|² δ_ij − a_i a_j.

**Result.** At every point x: G_00 = 0; G_0i = G_i0 = 0 for every i; G_ij = |a|² δ_ij − a_i a_j for every i and j. ∎

**What it means.** For every member of the family, the Einstein tensor at every point is fixed by the gradient of ℓ alone: its time part is zero, and its spatial part is |a|² δ_ij − a_i a_j, the same at every point. The general curvature of every still arrangement is [`still_metric_curvature`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L788); this family is its instance.

---

## `member_einstein_not_multiple`

Lean proof: [line 223](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L223)

**What it proves.** For every constant C ≠ 0 and every nonzero continuous linear function ℓ on the places, at every point the Einstein tensor of the member is not a multiple of the metric.

**Symbols.**
- x, e_i, ℓ, a_i, |a|², f, g, G_μν: as in [`member_einstein`](#member_einstein).
- l: any real number.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hC` |
| G2 | ℓ ≠ 0 | hypothesis `hℓ` |

x is any point and l any real number.

**Derivation.**

1. Suppose G_μν(x) = l g_μν(x) for every μ and ν.
2. The time component: G_00 = 0 ([`member_einstein`](#member_einstein)) and g_00 = −C²f² with C²f² > 0 (G1, and f = exp ∘ ℓ > 0). So 0 = −l C²f², and &nbsp; l = 0.
3. The diagonal spatial components, with l = 0: G_ii = |a|² − a_i² = 0, for every distance coordinate i ([`member_einstein`](#member_einstein)).
4. |a|² − a_i² is the sum of the squares a_k² over k ≠ i. A sum of squares is zero only if each square is zero. Taking i over the three distance coordinates: &nbsp; a_k = ℓ(e_k) = 0 for every k.
5. A linear function is fixed by its values on a basis: ℓ = 0, against G2.

**Result.** For every point x and every real l, some μ and ν have G_μν(x) ≠ l g_μν(x). ∎

**What it means.** Every member of the family with ℓ ≠ 0 has, at every point, an Einstein tensor that is not a multiple of the metric: it meets the hypothesis of [`fails_every_kappa_lambda`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L640) at every point.

---

## `members_fail_every_kappa_lambda`

Lean proof: [line 264](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L264)

**What it proves.** For every constant C ≠ 0, every nonzero continuous linear function ℓ on the places and every c (zero included): for the member with the clock rate exp ∘ ℓ and flat rulers, the source c·g⁻¹ has zero covariant divergence at every point, and at every point it fails Einstein's equations for every κ and every Λ at once.

**Symbols.**
- x, ℓ, f, g, G_μν: as in [`member_einstein`](#member_einstein).
- c·g⁻¹: the source T^μν = c g^μν, both indices upper. Its covariant divergence ∇_μT^μν and the lowered T_μν: as in the physics proof of [`conservation_and_bianchi_do_not_give_einstein`](DoesNotImply.md#conservation_and_bianchi_do_not_give_einstein).
- κ, Λ: the constants of Einstein's equations, G_μν = κT_μν − Λg_μν. They are on the comparison side: they appear only in the conclusion, where they fail.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hC` |
| G2 | ℓ ≠ 0 | hypothesis `hℓ` |

c is any real number.

**Derivation.**

1. The family is in the class of every metric with three continuous derivatives, symmetric and invertible, on all the coordinates (`stillArrangement_member`, then `metricClass` of [`Curvature.lean`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L507)).
2. [`covDiv_c_metricInv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L624), for every metric of that class and every c: the source c·g⁻¹ is the source G/κ + c·g⁻¹ with κ = 0, where the term G/κ is zero in the Lean's arithmetic (`shiftedSource_kappa_zero`); that source has zero divergence for every κ, by metric compatibility (∇_μ g^μν = 0) and the contracted Bianchi identity (∇_μG^μν = 0) (`covDiv_shiftedSource`). So &nbsp; ∇_μ(c g^μν) = 0 at every point.
3. At every point x the Einstein tensor is not a multiple of the metric ([`member_einstein_not_multiple`](#member_einstein_not_multiple), G1, G2).
4. [`fails_every_kappa_lambda`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L640) at every point x, with steps 1 and 3: &nbsp; for every κ and every Λ, some μ and ν have G_μν(x) ≠ κ (c g⁻¹)_μν(x) − Λg_μν(x).

**Result.** ∇_μ(c g^μν) = 0 at every point x and for every ν; and at every point x, for every κ and every Λ, some μ and ν have G_μν(x) ≠ κ (c g⁻¹)_μν(x) − Λg_μν(x). ∎

**What it means.** The family has a force at every place (the gradient of exp ∘ ℓ is exp(ℓ) ℓ, never zero), and at every point a source of zero covariant divergence fails Einstein's equations for every κ and every Λ at once. The general statement is [`fails_every_kappa_lambda`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L640); this family is in its class at every point.

---

## `members_refute_kappa_zero`

Lean proof: [line 320](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L320)

**What it proves.** For every constant C ≠ 0, every nonzero continuous linear function ℓ on the places and every Λ (zero included): the member with the clock rate exp ∘ ℓ and flat rulers has G + Λg ≠ 0 at every point, and it refutes the statements under test with κ = 0, with a cosmological term and in their form for metrics of signature (−, +, +, +).

**Symbols.**
- x, ℓ, f, g, G_μν: as in [`member_einstein`](#member_einstein).
- U = {x : x⁰ > 0}, `IsLorentzianOn`, η = diag(−1, 1, 1, 1), and the statements under test `ConservationAndBianchiImplyEinsteinLambda 0 Λ` and `ConservationAndBianchiImplyEinsteinLorentzian 0 Λ`: as in the physics proof of [`every_smooth_metric_refutes`](DoesNotImply.md#every_smooth_metric_refutes). With κ = 0 they say that every metric of their class has G = −Λg on U. They are on the comparison side: stated, never assumed.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hC` |
| G2 | ℓ ≠ 0 | hypothesis `hℓ` |

Λ is any real number.

**Derivation.**

1. [`member_einstein_not_multiple`](#member_einstein_not_multiple) with l = −Λ, at every point x: some μ and ν have G_μν(x) ≠ −Λ g_μν(x), that is &nbsp; G_μν(x) + Λg_μν(x) ≠ 0.
2. Every member is a smooth metric of signature (−, +, +, +) on every set, U included (`member_isLorentzianOn`): its components −C² exp(ℓ(y))², 0 and δ_ij are smooth, and with P = diag(1/(Cf), 1, 1, 1), which is invertible, Pᵀ g P = diag(−1, 1, 1, 1) = η, since (1/(Cf))² · (−C²f²) = −1.
3. The point whose every coordinate is 1 lies in U (`one_mem_U`), and step 1 holds there.
4. [`kappa_zero_refutes_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L852) and [`kappa_zero_refutes_class_lorentzian`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L866), with steps 2 and 3: &nbsp; both statements with κ = 0 are false.

**Result.** At every point x some μ and ν have G_μν(x) + Λg_μν(x) ≠ 0; `ConservationAndBianchiImplyEinsteinLambda 0 Λ` is false; `ConservationAndBianchiImplyEinsteinLorentzian 0 Λ` is false. ∎

**What it means.** For every Λ, Λ = 0 included, every member of this family, which has a force at every place, refutes the statements under test with κ = 0. The general statement is [`kappa_zero_refutes_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L852); this family is in its class for every Λ.
