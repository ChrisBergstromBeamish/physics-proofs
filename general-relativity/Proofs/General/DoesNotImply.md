# Physics proofs for `DoesNotImply.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/DoesNotImply.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `conservation_and_bianchi_do_not_give_einstein`

Lean proof: [line 504](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L504)

**What it proves.** For every metric whose components have three continuous derivatives on an open set U, symmetric and invertible at every point of U, and for every κ ≠ 0, every Λ and every c with κc ≠ Λ: the source T = G/κ + c·g⁻¹ has zero covariant divergence at every point of U, and so has the curvature; T is symmetric and has one continuous derivative; and Einstein's equations with κ and Λ fail at every point of U, where κT_μν − Λg_μν − G_μν is exactly (κc − Λ)g_μν.

**Symbols.**
- x: a point of the coordinate space ℝ⁴, one time coordinate and three distance coordinates (`X4`). U: a set of points.
- Indices run over the coordinates; an index after ^ is upper, after _ lower; an index that appears twice in a term is summed.
- g_ab(x): the components of the metric, the matrix g(x); g^ab(x): the components of the inverse matrix g(x)⁻¹ (`metricInv`); ᵀ: the transpose; ∂_k: the partial derivative along the coordinate k (`pd`).
- Γ^a_mn = ½ g^ab (∂_m g_bn + ∂_n g_bm − ∂_b g_mn) (`christoffel`); A_k: the matrix with entries (A_k)^a_m = Γ^a_km (`conn`).
- R_μν (`ricci`), R = g^μν R_μν (`scalarCurv`), G_μν = R_μν − ½ R g_μν (`einstein`), G^μν = g^μα g^νβ G_αβ (`einsteinUp`): the mathematical definition of curvature on M3,1, written out in full with the physics proof of [`covDiv_einsteinUp_eq_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L897).
- For a tensor S with two upper indices: (∇_k S)^ab = ∂_k S^ab + Γ^a_kc S^cb + Γ^b_kc S^ac (`nabla20`), and its covariant divergence ∇_μS^μν = ∂_μS^μν + Γ^μ_μλ S^λν + Γ^ν_μλ S^μλ (`covDiv`), the trace of ∇_μS (`covDiv_eq`).
- S_μν = g_μα g_νβ S^αβ: the same tensor with both indices lowered (`lower`); as matrices, g S gᵀ.
- κ, Λ: the constants of Einstein's equations. c: any real number.
- T = `shiftedSource κ c g` ([line 504](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L504)): T^μν = G^μν/κ + c g^μν, both indices upper. G^μν/κ is `grSource κ g`, the source that Einstein's equations read from the metric.
- Einstein's equations with κ and Λ at x: G_μν(x) = κT_μν(x) − Λg_μν(x) for every μ and ν. They are on the comparison side: they appear only in the conclusion, where they fail.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | U is open | `H : IsC3MetricOn U g`, field `isOpen` |
| G2 | Every component g_ij has three continuous derivatives on U | `H`, field `contDiffOn` |
| G3 | g(y)ᵀ = g(y) at every point y of U | `H`, field `symm` |
| G4 | det g(y) ≠ 0 at every point y of U | `H`, field `det_ne` |
| G5 | κ ≠ 0 | hypothesis `hκ` |
| G6 | κc ≠ Λ | hypothesis `hc` |

No signature is assumed, and no symmetry of the arrangement: the components may depend on every coordinate, and every arrangement of bodies whose metric is in the class is covered. No region is named.

**Derivation.**

*Part 1: the divergence of the source is zero (`covDiv_shiftedSource`).*

1. Metric compatibility on U, from G1 to G4 ([`dinv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L454)): ∂_k g⁻¹ = −(A_k g⁻¹ + g⁻¹ A_kᵀ). So ∇_k g⁻¹ = ∂_k g⁻¹ + A_k g⁻¹ + g⁻¹ A_kᵀ = 0 (`nabla20_metricInv`), and its trace over k is &nbsp; ∇_μ g^μν = 0 at every point of U ([`covDiv_metricInv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L225)).
2. The covariant divergence is linear in its tensor where the components are differentiable at x (the derivative of a sum, and of a constant times a function; `covDiv_add_smul`): &nbsp; ∇·(S + cS′) = ∇·S + c ∇·S′.
3. The g^ab and the G_αβ are differentiable at every point of U (G1 to G4; `mdiff_inv`, `diff_ein` of BianchiGeneral). So the components of g⁻¹, of G^μν and of G^μν/κ are differentiable at every point of U (`diff_einsteinUp`, `diff_grSource`).
4. Steps 2 and 3, and each term of the divergence of G^μν/κ is the term of the divergence of G^μν divided by κ ([`covDiv_grSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean#L533)): &nbsp; ∇_μT^μν = (∇_μG^μν)/κ + c ∇_μg^μν.
5. The contracted Bianchi identity holds for every metric of the class ([`covDiv_einsteinUp_eq_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L897)): ∇_μG^μν = 0 at every point of U. With step 1: &nbsp; ∇_μT^μν = 0/κ + c · 0 = 0 at every point of U.

*Part 2: the source is symmetric and has one continuous derivative.*

6. The Ricci tensor is symmetric on U ([`ricci_symm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L416)). By the definitions, R_σν = ∂_aΓ^a_νσ − ∂_ν(Γ^a_aσ) + Γ^a_al Γ^l_νσ − Γ^a_νl Γ^l_aσ. The contracted connection is Γ^a_aσ = ½ tr(g⁻¹ ∂_σ g) (`trace_conn`, from metric compatibility and Γ^a_mn = Γ^a_nm). With ∂_ν g⁻¹ = −g⁻¹ (∂_ν g) g⁻¹ (`mpd_metricInv`), and the derivative of a trace being the trace of the derivative (`pd_trace`): ∂_ν(Γ^a_aσ) = ½ [−tr(g⁻¹ ∂_ν g g⁻¹ ∂_σ g) + tr(g⁻¹ ∂_ν∂_σ g)], which is symmetric in σ and ν, because tr(AB) = tr(BA) and the second derivatives of g commute (G2) (`pd_trace_conn_symm`). The other three terms are symmetric in σ and ν by Γ^a_mn = Γ^a_nm and an exchange of the summed indices. So &nbsp; R_σν = R_νσ.
7. G_μν = R_μν − ½ R g_μν is then symmetric (G3; `einstein_symm`); so are G^μν (exchange the summed indices; `einsteinUp_symm`), G^μν/κ (`grSource_symm`) and g^μν (G3). So &nbsp; Tᵀ = T at every point of U (`shiftedSource_symm`).
8. G^μν = g^μα g^νβ G_αβ is a sum of products of functions that have at least one continuous derivative on U (the g^ab three, the G_αβ one; `einsteinUp_C1`); dividing by κ and adding c g^μν keeps that: &nbsp; every component of T has one continuous derivative on U (`shiftedSource_C1`).

*Part 3: Einstein's equations fail at every point.*

9. With κ ≠ 0 (G5) and g g⁻¹ = 1 (G4) ([`einstein_eq_kappa_lower_grSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L964)): &nbsp; G_μν = κ (G/κ)_μν at every point of U.
10. Lowering both indices of g⁻¹ gives g: g g⁻¹ gᵀ = g (G3, G4). So (`kappa_lower_shiftedSource`) &nbsp; κT_μν = G_μν + κc g_μν.
11. Subtract ([`einstein_gap`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L318)): &nbsp; κT_μν − Λg_μν − G_μν = (κc − Λ) g_μν, at every point of U and for every μ and ν.
12. Suppose that at some x in U every component had G_μν = κT_μν − Λg_μν. Step 11 gives (κc − Λ) g_μν(x) = 0 for every μ and ν; κc − Λ ≠ 0 (G6), so g(x) = 0 and det g(x) = 0, against G4. So (`einstein_fails`) &nbsp; at every x in U some component has G_μν ≠ κT_μν − Λg_μν.

**Result.** At every point x of U and for every ν:

- ∇_μT^μν = 0;
- ∇_μG^μν = 0;
- Tᵀ = T, and every component of T has one continuous derivative on U;
- κT_μν − Λg_μν − G_μν = (κc − Λ) g_μν for every μ and ν;
- G_μν ≠ κT_μν − Λg_μν for some μ and ν. ∎

**What it means.** For every metric of the class, general relativity's law of conservation, ∇_μT^μν = 0, and the contracted Bianchi identity hold, and Einstein's equations with κ and Λ fail at every point: the two divergence statements do not give Einstein's equations. The premise of general relativity this bears on is that ∇_μT^μν = 0, with ∇_μG^μν = 0, leads to G_μν = κT_μν − Λg_μν.

---

## `every_divergence_free_source`

Lean proof: [line 553](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L553)

**What it proves.** For every metric of the class on an open set U, every κ ≠ 0, every Λ and every symmetric source term S of zero covariant divergence: the source T = G/κ + S has zero covariant divergence and is symmetric; κT_μν − Λg_μν − G_μν is exactly κS_μν − Λg_μν; and Einstein's equations with κ and Λ hold at a point of U exactly where κS = Λg⁻¹, and fail at every other point of U.

**Symbols.**
- x, U, g, g⁻¹, ᵀ, G_μν, G^μν, ∇_μ, the lowered S_μν, κ, Λ, Einstein's equations: as in [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein).
- S(x): any tensor with two upper indices, S^ab(x), as a matrix.
- T = `sourceWith κ g S` ([line 553](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L553)): T^μν = G^μν/κ + S^μν.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | U is open | `H : IsC3MetricOn U g`, field `isOpen` |
| G2 | Every component g_ij has three continuous derivatives on U | `H`, field `contDiffOn` |
| G3 | g(y)ᵀ = g(y) at every point y of U | `H`, field `symm` |
| G4 | det g(y) ≠ 0 at every point y of U | `H`, field `det_ne` |
| G5 | κ ≠ 0 | hypothesis `hκ` |
| G6 | Every component S^ab is differentiable at every point of U | hypothesis `hSd` |
| G7 | S(x)ᵀ = S(x) at every point x of U | hypothesis `hSsym` |
| G8 | ∇_μS^μν = 0 at every point of U, for every ν | hypothesis `hSdiv` |

Λ is any real number.

**Derivation.**

*Part 1: the divergence is zero.*

1. T = G/κ + 1·S. The linearity of the covariant divergence (`covDiv_add_smul`, with `diff_grSource` and G6) and `covDiv_grSource`: &nbsp; ∇_μT^μν = (∇_μG^μν)/κ + ∇_μS^μν.
2. [`covDiv_einsteinUp_eq_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L897) and G8: &nbsp; ∇_μT^μν = 0 at every point of U.

*Part 2: the source is symmetric.*

3. (G/κ)ᵀ = G/κ (`grSource_symm`, from `ricci_symm`: steps 6 and 7 of [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein)) and G7: &nbsp; Tᵀ = T at every point of U.

*Part 3: the difference, exactly.*

4. Lowering is linear: &nbsp; T_μν = (G/κ)_μν + S_μν.
5. With G_μν = κ (G/κ)_μν (G5; `einstein_eq_kappa_lower_grSource`): &nbsp; κT_μν − Λg_μν − G_μν = κS_μν − Λg_μν, at every point of U and for every μ and ν.

*Part 4: where Einstein's equations hold.*

6. By step 5, Einstein's equations hold at x for every μ and ν exactly when κS_μν = Λg_μν for every μ and ν. As matrices, with S_μν = (g S gᵀ)_μν (`lower_eq`) and gᵀ = g (G3): &nbsp; κ g S g = Λ g.
7. g⁻¹ (g S g) g⁻¹ = S and g⁻¹ g g⁻¹ = g⁻¹ (G4). Multiplying κ g S g = Λ g by g⁻¹ on both sides gives κS = Λg⁻¹; multiplying κS = Λg⁻¹ by g on both sides gives κ g S g = Λ g. So &nbsp; Einstein's equations hold at x exactly when κS(x) = Λg⁻¹(x).
8. At every x of U with κS(x) ≠ Λg⁻¹(x), step 7 says that not every component holds: &nbsp; G_μν ≠ κT_μν − Λg_μν for some μ and ν.

**Result.**

- ∇_μT^μν = 0 at every point of U, for every ν;
- Tᵀ = T at every point of U;
- κT_μν − Λg_μν − G_μν = κS_μν − Λg_μν at every point of U, for every μ and ν;
- at every point x of U: G_μν(x) = κT_μν(x) − Λg_μν(x) for every μ and ν ⟺ κS(x) = Λg⁻¹(x);
- at every point x of U with κS(x) ≠ Λg⁻¹(x): G_μν(x) ≠ κT_μν(x) − Λg_μν(x) for some μ and ν. ∎

**What it means.** For every metric of the class, general relativity's law of conservation and the contracted Bianchi identity hold for G/κ plus every symmetric source term of zero divergence, and Einstein's equations with κ and Λ hold exactly where κS = Λg⁻¹: the two divergence statements leave the source term free. The source of [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein) is the instance S = c·g⁻¹ (`shiftedSource_eq_sourceWith`). The premise of general relativity this bears on is that ∇_μT^μν = 0, with ∇_μG^μν = 0, leads to G_μν = κT_μν − Λg_μν.

---

## `fails_every_kappa_lambda`

Lean proof: [line 646](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L646)

**What it proves.** For every metric of the class on an open set V, every c (zero included) and every point x of V at which the Einstein tensor is not a multiple of the metric: the source c·g⁻¹ fails Einstein's equations at x for every κ and every Λ at once.

**Symbols.**
- x, g, g⁻¹, ᵀ, G_μν, lowering, κ, Λ, Einstein's equations: as in [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein), with V in place of U.
- The source c·g⁻¹: T^μν = c g^μν, both indices upper. Its covariant divergence is zero at every point of V, for every metric of the class and every c ([`covDiv_c_metricInv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L630)): it is the source of `conservation_and_bianchi_do_not_give_einstein` with κ = 0, where the term G/κ is zero in the Lean's arithmetic (`shiftedSource_kappa_zero`), and Part 1 of that section holds for every κ (`covDiv_shiftedSource`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | V is open | `H : IsC3MetricOn V g`, field `isOpen` |
| G2 | Every component g_ij has three continuous derivatives on V | `H`, field `contDiffOn` |
| G3 | g(y)ᵀ = g(y) at every point y of V | `H`, field `symm` |
| G4 | det g(y) ≠ 0 at every point y of V | `H`, field `det_ne` |
| G5 | x is in V | hypothesis `hx` |
| G6 | For every real l, some μ and ν have G_μν(x) ≠ l g_μν(x): the Einstein tensor at x is not a multiple of the metric | hypothesis `hnp` |

c, κ and Λ are any real numbers.

**Derivation.**

1. Take any κ and Λ. G6 with l = κc − Λ: &nbsp; some μ and ν have G_μν(x) ≠ (κc − Λ) g_μν(x).
2. Lowering both indices of g⁻¹ gives g (G3, G4, g g⁻¹ = 1; `lower_eq`): &nbsp; (c g⁻¹)_μν = c g_μν.
3. If G_μν(x) = κ (c g⁻¹)_μν(x) − Λg_μν(x), then by step 2 G_μν(x) = (κc − Λ) g_μν(x), against step 1.

**Result.** For every κ and every Λ, some μ and ν have G_μν(x) ≠ κ (c g⁻¹)_μν(x) − Λg_μν(x). ∎

**What it means.** At every point where the Einstein tensor is not a multiple of the metric, no κ and no Λ make Einstein's equations hold for the source c·g⁻¹, whose covariant divergence is zero. A family with a force at every place lies in its class at every point ([`members_fail_every_kappa_lambda`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L269)). The premise of general relativity this bears on is that ∇_μT^μν = 0, with ∇_μG^μν = 0, fixes the equations up to the choice of the constants κ and Λ.

---

## `every_smooth_metric_refutes`

Lean proof: [line 827](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L827)

**What it proves.** For every κ ≠ 0, every Λ and every c with κc ≠ Λ, every smooth metric on the set of the statements under test, with the source G/κ + c·g⁻¹, meets every hypothesis of those statements and fails their conclusion at every point of the set.

**Symbols.**
- x, g, g⁻¹, ᵀ, G_μν, G^μν, ∇_μ, lowering, κ, Λ: as in [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein).
- U = {x : x⁰ > 0}: the points with a positive time coordinate ([`U`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationDoesNotImplyEinstein.lean#L130)), the set that the statements under test name.
- `IsMetricOn U g`: every component of g is smooth on U (it has continuous derivatives of every order), g(x)ᵀ = g(x) and det g(x) ≠ 0 at every point of U. `SmoothOn U T`: every component of T is smooth on U.
- The statement under test with a cosmological term, `ConservationAndBianchiImplyEinsteinLambda κ Λ` ([line 146 of `ConservationDoesNotImplyEinstein.lean`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationDoesNotImplyEinstein.lean#L146)): for every g with `IsMetricOn U g` and every T smooth and symmetric on U, if ∇_μT^μν = 0 and ∇_μG^μν = 0 at every point of U, then G_μν = κT_μν − Λg_μν at every point of U. Its form for metrics of signature (−, +, +, +), `ConservationAndBianchiImplyEinsteinLorentzian κ Λ` ([line 157](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationDoesNotImplyEinstein.lean#L157)), asks in addition that g be congruent to η = diag(−1, 1, 1, 1) at every point of U (`IsLorentzianOn`: Pᵀ g P = η for an invertible P). Both are on the comparison side: stated, never assumed.
- T = G/κ + c·g⁻¹: the source of [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | κ ≠ 0 | hypothesis `hκ` |
| G2 | κc ≠ Λ | hypothesis `hc` |
| G3 | g is smooth on U, symmetric and invertible at every point of U | hypothesis `hg : IsMetricOn U g` |

**Derivation.**

1. U is open (`isOpen_U`), and a smooth function has three continuous derivatives: g is in the class of [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein) on U ([`IsC3MetricOn.of_isMetricOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1020)).
2. That theorem on U, with G1 and G2: &nbsp; ∇_μT^μν = 0, ∇_μG^μν = 0 and Tᵀ = T at every point of U, and at every point of U some component has G_μν ≠ κT_μν − Λg_μν.
3. The source is smooth on U (`sm_source`). The g^ab are smooth where g is, since det g ≠ 0 (`sm_inv`); a derivative of a smooth function on an open set is smooth (`sm_dg`, `withTop_top_add_one_le`); so Γ^a_mn (`sm_chr`), its derivatives (`sm_dchr`), and R^ρ_σμν, R_μν, R and G_μν (`sm_ein`) are smooth on U. G^μν/κ + c g^μν is built from them by products, sums and a division by the constant κ.

**Result.** `SmoothOn U T`; Tᵀ = T, ∇_μT^μν = 0 and ∇_μG^μν = 0 at every point of U; and at every point of U some μ and ν have G_μν ≠ κT_μν − Λg_μν. ∎

**What it means.** Every smooth metric on the set of the statements under test, that is every arrangement whose metric is smooth there, gives with this source a metric and a source that meet every hypothesis of those statements and fail their conclusion at every point of the set. The premise of general relativity this bears on is that ∇_μT^μν = 0, with ∇_μG^μν = 0, leads to G_μν = κT_μν − Λg_μν.

---

## `kappa_zero_refutes_class`

Lean proof: [line 858](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L858)

**What it proves.** For every Λ, every smooth metric on the set of the statements under test with G + Λg ≠ 0 somewhere in that set refutes the statement with κ = 0: with the source zero, every hypothesis holds and the conclusion fails there.

**Symbols.**
- x, g, G_μν, G^μν, ∇_μ, lowering, Λ: as in [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein).
- U, `IsMetricOn`, `SmoothOn`, `ConservationAndBianchiImplyEinsteinLambda`: as in [`every_smooth_metric_refutes`](#every_smooth_metric_refutes).
- With κ = 0, Einstein's equations read G_μν = −Λg_μν: they do not contain the source.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | g is smooth on U, symmetric and invertible at every point of U | hypothesis `hg : IsMetricOn U g` |
| G2 | At some x in U, some μ and ν have G_μν(x) + Λg_μν(x) ≠ 0 | hypothesis `hne` |

Λ is any real number.

**Derivation.**

1. Suppose the statement with κ = 0 held. Apply it to g and to the source T = 0.
2. The source zero is smooth on U (`zero_smoothOn`) and symmetric, and its covariant divergence is zero at every point, for every metric ([`covDiv_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationDoesNotImplyEinstein.lean#L431)).
3. U is open, so g is in the class on U (`IsC3MetricOn.of_isMetricOn`), and ∇_μG^μν = 0 at every point of U ([`covDiv_einsteinUp_eq_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L897)).
4. Every hypothesis holds, so the statement gives at the x of G2, with T_μν = 0 (`lower_zero`): &nbsp; G_μν(x) = 0 · 0 − Λg_μν(x).
5. So G_μν(x) + Λg_μν(x) = 0, against G2.

The same steps, word for word, prove `kappa_zero_refutes_class_lorentzian` ([line 858](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L858)): for every metric of signature (−, +, +, +) on U with G + Λg ≠ 0 somewhere in U, the statement for those metrics with κ = 0 is false.

**Result.** The statement under test with κ = 0 and the given Λ, `ConservationAndBianchiImplyEinsteinLambda 0 Λ`, is false. ∎

**What it means.** With κ = 0 the statement under test says that every metric of its class has G = −Λg on U; every metric of the class with G + Λg ≠ 0 somewhere in U refutes it. The premise of general relativity this bears on is that ∇_μT^μν = 0, with ∇_μG^μν = 0, leads to G_μν = κT_μν − Λg_μν.

---

## `kappa_zero_refutes`

Lean proof: [line 905](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L905)

**What it proves.** For every Λ, the statements under test with κ = 0 are false: the statement with a cosmological term, and its form for metrics of signature (−, +, +, +).

**Symbols.**
- U, `IsMetricOn`, `IsLorentzianOn`, the statements under test: as in [`every_smooth_metric_refutes`](#every_smooth_metric_refutes).
- η = diag(−1, 1, 1, 1), the same at every point (`eta`).
- `flrwT2`: the metric g = diag(−1, t⁴, t⁴, t⁴), t = x⁰, computed in [`ConservationDoesNotImplyEinstein.lean`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationDoesNotImplyEinstein.lean#L168). Used here as a member only.

**Given.** No hypothesis: Λ is any real number.

**Derivation.**

*Where Λ ≠ 0 (`eta_kappa_zero`).*

1. η has constant components, so it is smooth; ηᵀ = η and det η = −1 ≠ 0; and Pᵀ η P = η with P = 1 (`eta_isMetricOn`, `eta_isLorentzianOn`).
2. Every derivative of a constant metric is zero, so Γ = 0 and the curvature is zero: G(η) = 0 at every point ([`einstein_minkowski`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationDoesNotImplyEinstein.lean#L443)).
3. At the point whose every coordinate is 1, which lies in U (`one_mem_U`): &nbsp; G_00 + Λη_00 = 0 + Λ · (−1) = −Λ ≠ 0.
4. [`kappa_zero_refutes_class`](#kappa_zero_refutes_class) and its twin for signature (−, +, +, +), with g = η: &nbsp; both statements with κ = 0 are false.

*Where Λ = 0.*

5. The statement with κ = 0 and Λ = 0 says that every metric of its class has G = 0 on U, so a member with G ≠ 0 is needed. `flrwT2` is smooth, symmetric, invertible and of signature (−, +, +, +) on U (`flrwT2_isMetricOn`, `flrwT2_isLorentzianOn`), and its G_00 = 12/t² at every point of U ([`einstein_flrwT2_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationDoesNotImplyEinstein.lean#L359)). At the point whose every coordinate is 1: &nbsp; G_00 + 0 · g_00 = 12 ≠ 0.
6. [`kappa_zero_refutes_class`](#kappa_zero_refutes_class) and its twin, with g = `flrwT2`: &nbsp; both statements with κ = 0 are false.

Each member, η and `flrwT2`, carries only that the class of [`kappa_zero_refutes_class`](#kappa_zero_refutes_class) is not empty.

**Result.** For every Λ: `ConservationAndBianchiImplyEinsteinLambda 0 Λ` is false, and `ConservationAndBianchiImplyEinsteinLorentzian 0 Λ` is false. ∎

**What it means.** With κ = 0, the statements under test are false for every Λ. The family of [`members_refute_kappa_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L325), with a force at every place, refutes them too, for every Λ. The premise of general relativity this bears on is that ∇_μT^μν = 0, with ∇_μG^μν = 0, leads to G_μν = κT_μν − Λg_μν.

---

## `not_implyOnEveryOpenSet`

Lean proof: [line 932](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L932)

**What it proves.** For every κ and every Λ, the statement under test written on every open set is false.

**Symbols.**
- g, T, G_μν, G^μν, ∇_μ, lowering, κ, Λ: as in [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein); U, `IsMetricOn`, `SmoothOn`, η and the statement on U: as in [`every_smooth_metric_refutes`](#every_smooth_metric_refutes).
- `ImplyOnEveryOpenSet κ Λ` ([line 932](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L932)): for every open set s, every g smooth, symmetric and invertible on s, and every T smooth and symmetric on s, if ∇_μT^μν = 0 and ∇_μG^μν = 0 at every point of s, then G_μν = κT_μν − Λg_μν at every point of s. On the comparison side: stated, never assumed.

**Given.** No hypothesis: κ and Λ are any real numbers.

**Derivation.**

1. Suppose `ImplyOnEveryOpenSet κ Λ` held. U is open (`isOpen_U`); with s = U it gives the statement under test on U, `ConservationAndBianchiImplyEinsteinLambda κ Λ`.
2. Where κ = 0: [`kappa_zero_refutes`](#kappa_zero_refutes) says that statement is false.
3. Where κ ≠ 0: some c has c ≠ Λ/κ (`exists_ne`), and then κc ≠ Λ, since κc = Λ would give c = Λ/κ (`kappa_mul_ne_of_ne_div`). η is a smooth metric on U (`eta_isMetricOn`). [`every_smooth_metric_refutes`](#every_smooth_metric_refutes) with g = η gives a source that meets every hypothesis of the statement on U and fails its conclusion at every point of U; at the point whose every coordinate is 1, which lies in U (`one_mem_U`), this contradicts the statement (`refutes_of_pair`, `refutes_by_every_member`, which holds for every member of the class; η carries only that the class is not empty).
4. The supposition fails in either case.

**Result.** `ImplyOnEveryOpenSet κ Λ` is false, for every κ and every Λ. ∎

**What it means.** The statement that ∇_μT^μν = 0 and ∇_μG^μν = 0 give Einstein's equations on every open set is false for every κ and every Λ: the result names no special set. The premise of general relativity this bears on is that ∇_μT^μν = 0, with ∇_μG^μν = 0, leads to G_μν = κT_μν − Λg_μν.

---

## `not_conservationAndBianchiImplyEinsteinLambda`

Lean proof: [line 943](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L943)

**What it proves.** For every κ and every Λ, the statement under test with a cosmological term is false.

**Symbols.**
- U, `IsMetricOn`, η, `ConservationAndBianchiImplyEinsteinLambda κ Λ`: as in [`every_smooth_metric_refutes`](#every_smooth_metric_refutes).

**Given.** No hypothesis: κ and Λ are any real numbers.

**Derivation.**

1. Where κ = 0: [`kappa_zero_refutes`](#kappa_zero_refutes), its first part.
2. Where κ ≠ 0 (`refutes_by_every_member`, with the member η): some c has κc ≠ Λ (step 3 of [`not_implyOnEveryOpenSet`](#not_implyoneveryopenset)); η is a smooth metric on U (`eta_isMetricOn`); [`every_smooth_metric_refutes`](#every_smooth_metric_refutes) with g = η gives a source that meets every hypothesis of the statement and fails its conclusion at every point of U, in particular at the point whose every coordinate is 1 (`one_mem_U`, `refutes_of_pair`). η carries only that the class is not empty: `refutes_by_every_member` holds for every member.

**Result.** `ConservationAndBianchiImplyEinsteinLambda κ Λ` is false, for every κ and every Λ. ∎

**What it means.** The statement that ∇_μT^μν = 0 and ∇_μG^μν = 0, for every smooth metric and every smooth symmetric source on the set, give G_μν = κT_μν − Λg_μν, is false for every κ and every Λ. The premise of general relativity this bears on is exactly that statement.

---

## `not_conservationAndBianchiImplyEinsteinLorentzian`

Lean proof: [line 952](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L952)

**What it proves.** For every κ and every Λ, the statement under test with a cosmological term, for metrics of signature (−, +, +, +), is false.

**Symbols.**
- U, `IsLorentzianOn`, η, `ConservationAndBianchiImplyEinsteinLorentzian κ Λ`: as in [`every_smooth_metric_refutes`](#every_smooth_metric_refutes).

**Given.** No hypothesis: κ and Λ are any real numbers.

**Derivation.**

1. Where κ = 0: [`kappa_zero_refutes`](#kappa_zero_refutes), its second part.
2. Where κ ≠ 0: as step 2 of [`not_conservationAndBianchiImplyEinsteinLambda`](#not_conservationandbianchiimplyeinsteinlambda), with the member η, which is of signature (−, +, +, +): Pᵀ η P = η with P = 1 (`eta_isLorentzianOn`). The metric and source of [`every_smooth_metric_refutes`](#every_smooth_metric_refutes) with g = η meet every hypothesis of the statement for those metrics and fail its conclusion at every point of U (`refutes_by_every_member`, `refutes_of_pair`).

**Result.** `ConservationAndBianchiImplyEinsteinLorentzian κ Λ` is false, for every κ and every Λ. ∎

**What it means.** Restricted to metrics of signature (−, +, +, +), the statement that ∇_μT^μν = 0 and ∇_μG^μν = 0 give G_μν = κT_μν − Λg_μν is false for every κ and every Λ. The premise of general relativity this bears on is exactly that statement.

---

## `conservedOn_fixed_iff`

Lean proof: [line 1082](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1082)

**What it proves.** For every clock rate of the moment and the place and every set of moments and places: the amount of energy held as the one fixed number 𝓜 in every observer's law is conserved on the set exactly when the clock rate is 1, A's rate, at every moment and place of the set.

**Symbols.**
- p = (T, y): a moment T and a place y of the grid of places. D: any set of moments and places.
- f(p): the clock rate at p, compared with the clock of A, the observer at infinite distance. No sign and no form of f is assumed.
- 𝓜: the amount of energy in A's units (`S.M`).
- `ConservedOn S f m D` (Lean: [`ConservedOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L128), in `ConservationGeneral.lean`): f(p) · m(p) = 𝓜 at every p in D, where m(p) is the amount of energy that the law of the observer at p holds, in that observer's units. This is axiom A3, item 3: the definition of conservation.
- `fun _ => S.M`: m(p) = 𝓜 at every p, one fixed number in every observer's law. It is the object tested.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |

f and D are any clock rate and any set: no openness and no clock step.

**Derivation.**

1. Conservation on D with m = 𝓜 reads: &nbsp; f(p) · 𝓜 = 𝓜 at every p in D.
2. If it holds: (f(p) − 1) · 𝓜 = 0, and 𝓜 ≠ 0 (G1), so &nbsp; f(p) = 1 at every p in D.
3. If f(p) = 1 at every p in D: &nbsp; 1 · 𝓜 = 𝓜 at every p in D.

**Result.** `ConservedOn S f (fun _ => S.M) D` ⟺ f(p) = 1 at every p in D. ∎

**What it means.** One fixed number in every observer's law conserves the amount of energy exactly on the sets where every clock runs at A's rate. The premise of general relativity this bears on is that the amount of energy of a body is one fixed number for every observer.

---

## `not_conserved_where_clock_ne_one`

Lean proof: [line 1098](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1098)

**What it proves.** With one fixed number 𝓜 in every observer's law, the amount of energy is not conserved on any set of moments and places that holds a moment and place where the clock rate is not 1.

**Symbols.**
- p, D, f(p), 𝓜, `ConservedOn`, `fun _ => S.M`: as in [`conservedOn_fixed_iff`](#conservedon_fixed_iff).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | Some p in D has f(p) ≠ 1 | hypothesis `hne` |

**Derivation.**

1. Suppose the amount were conserved on D. [`conservedOn_fixed_iff`](#conservedon_fixed_iff) (G1) gives f(p) = 1 at every p in D.
2. That contradicts G2.

**Result.** `ConservedOn S f (fun _ => S.M) D` is false. ∎

**What it means.** Wherever, in a set of moments and places, a clock runs at a rate other than A's, one fixed number in every observer's law does not conserve the amount of energy on that set.

---

## `not_conserved_where_force`

Lean proof: [line 1121](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1121)

**What it proves.** For every clock rate of the place and every open set of moments and places on which its gradient is not zero somewhere: the amount of energy held as the one fixed number 𝓜 in every observer's law is not conserved on that set.

**Symbols.**
- p = (T, y), 𝓜, `ConservedOn`, `fun _ => S.M`: as in [`conservedOn_fixed_iff`](#conservedon_fixed_iff).
- f(y): a clock rate of the place only; `stillClock f`: the clock rate (T, y) ↦ f(y) at every moment.
- ∇f(y): the derivative of f at y (`fderiv`). Where ∇f ≠ 0 a force acts: by the clock step, C²∇f = f·w, with w the work per unit rest amount that the observer on a platform reads, derived from axioms A3.1 and A3.2 ([`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330)). The proof below does not use the clock step.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | D is open | hypothesis `hD` |
| G3 | Some p = (T, x) in D has ∇f(x) ≠ 0 | hypothesis `hforce` |

**Derivation.**

1. Suppose the clock rate were 1 at every point of D (`exists_ne_one_of_fderiv_ne_zero`). D is open (G2), so the places y with (T, y) in D form a neighbourhood of x ([`eventually_slice_mem`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L189)); f = 1 on it.
2. A function equal to a constant near x has the derivative zero at x: ∇f(x) = 0, against G3. So &nbsp; some q in D has f ≠ 1 at q.
3. [`not_conserved_where_clock_ne_one`](#not_conserved_where_clock_ne_one) with step 2 and G1.

**Result.** `ConservedOn S (stillClock f) (fun _ => S.M) D` is false. ∎

**What it means.** On every open set of moments and places that holds a place where a force acts, one fixed number in every observer's law does not conserve the amount of energy.

---

## `gr_test_passes_and_amount_not_conserved`

Lean proof: [line 1157](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1157)

**What it proves.** For every still arrangement of any number of bodies of any form, whose clock rate and rulers have three continuous derivatives on an open set of places: general relativity's test of conservation passes there, while the amount of energy held as one fixed number in every observer's law is conserved exactly where every clock rate is 1, is not conserved on any open set where a force acts, and is not conserved on the moments and places of the set if a clock rate there is not 1.

**Symbols.**
- y: a place, a point of the grid ℝ³ of three distance coordinates (`E3`). x = (t, y): a point of the coordinates, with the time coordinate t; `placeOf x` = y.
- V: a set of places; placeOf⁻¹(V): the points of the coordinates whose place lies in V.
- f(y): the clock rate at y, compared with the clock of A, the observer at infinite distance. h(y): the rulers at y, a symmetric 3 × 3 matrix; h_ij its entries.
- `arrangementMetric C f h` ([line 1157](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1157)): g_00 = −C² f(y)², g_0i = g_i0 = 0, g_ij = h_ij(y); the metric −C²f² dt² + h of a still arrangement. Its g_00 = −C²f² holding axiom A3's clock rate is general relativity's reading of its metric for an observer on a platform, on the comparison side.
- G_μν, G^μν, ∇_μ, lowering: as in [`conservation_and_bianchi_do_not_give_einstein`](#conservation_and_bianchi_do_not_give_einstein).
- `GRConserves κ g T W` ([line 529 of `GRConservation.lean`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean#L529)): (i) G_μν = κT_μν at every point of W, for every μ and ν; (ii) ∇_μT^μν = 0 at every point of W. General relativity's test of conservation, on the comparison side; it is in the conclusion only.
- p = (T, y): a moment and a place. `stillClock f`: the clock rate (T, y) ↦ f(y) at every moment.
- `ClockStepOn S f g D` ([line 131 of `ConservationGeneral.lean`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L131)): at every p = (T, y) in D, the clock rate at the moment T, as a function of the place, has the gradient g(p)/C² at y.
- `holdingAcc S f` = C²∇f ([line 1157](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1157)): a definition. Every g with the clock step on a set of moments and places of V is this one (`clockStep_unique`); and the clock step holds with g = f·w, f times the work per unit rest amount that the observer on a platform reads, by axioms A3.1 and A3.2 ([`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330)).
- 𝓜, `ConservedOn`, `fun _ => S.M`: as in [`conservedOn_fixed_iff`](#conservedon_fixed_iff).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | V is open | hypothesis `hV` |
| G4 | f has three continuous derivatives on V | hypothesis `hf` |
| G5 | f(y) > 0 at every y in V | hypothesis `hfpos` |
| G6 | Every h_ij has three continuous derivatives on V | hypothesis `hh` |
| G7 | h(y) is symmetric and positive definite at every y in V | hypothesis `hpos` |

No body, centre, number of bodies, symmetry of the arrangement or region named by L is in a hypothesis (there is no difference between inside and outside L): the bodies enter only through f and h.

**Derivation.**

*Part 1: the metric is in the class (`arrangementMetric_mem_class`, [line 1157](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1157)).*

1. placeOf⁻¹(V) is open: the map x ↦ y is continuous and V is open (G3).
2. Every component has three continuous derivatives on placeOf⁻¹(V): −C²f(y)² by G4 (a product, composed with the linear map x ↦ y), the zeros because they are constant, and h_ij(y) by G6.
3. gᵀ = g: g_0i = g_i0 = 0, and h is symmetric (G7).
4. Expanding the determinant along the time row (`arrangementMetric_det`): det g = −C² f² det h. C > 0 (G1), f > 0 (G5) and det h > 0 (G7, the determinant of a positive definite matrix): &nbsp; det g ≠ 0.

*Part 2: general relativity's test passes.*

5. By steps 1 to 4, g is in the class on placeOf⁻¹(V); the contracted Bianchi identity holds there ([`covDiv_einsteinUp_eq_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L897)): &nbsp; ∇_μG^μν = 0 at every point of placeOf⁻¹(V).
6. With κ ≠ 0 (G2), [`gr_conserves_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L999): &nbsp; `GRConserves` holds on placeOf⁻¹(V) for the source G/κ, and for every T with G_μν = κT_μν at every point of placeOf⁻¹(V).

*Part 3: the clock step with g = C²∇f (`clockStep_holdingAcc`).*

7. f is differentiable at every place of V (G3, G4), and (1/C²) · C²∇f = ∇f (C ≠ 0): &nbsp; `ClockStepOn` holds at every moment and every place of V with g = C²∇f.

*Part 4: the amount held as one fixed number.*

8. [`conservedOn_fixed_iff`](#conservedon_fixed_iff) with the clock rate `stillClock f`: &nbsp; for every set D of moments and places, the amount is conserved on D exactly when f(y) = 1 at every (T, y) in D.
9. [`not_conserved_where_force`](#not_conserved_where_force): &nbsp; on every open set D of moments and places with ∇f ≠ 0 at some point of D, the amount is not conserved.
10. If f(y) ≠ 1 at some y in V, then at any moment T the point (T, y) lies in the moments and places of V and has the clock rate f(y) ≠ 1; [`not_conserved_where_clock_ne_one`](#not_conserved_where_clock_ne_one): &nbsp; the amount is not conserved on the moments and places of V.

**Result.**

- g = −C²f² dt² + h is in the class on placeOf⁻¹(V);
- ∇_μG^μν = 0 at every point of placeOf⁻¹(V), for every ν;
- `GRConserves κ g (G/κ) (placeOf⁻¹(V))`;
- for every T with G_μν = κT_μν at every point of placeOf⁻¹(V): `GRConserves κ g T (placeOf⁻¹(V))`;
- `ClockStepOn` with g = C²∇f at every moment and every place of V;
- for every set D of moments and places: `ConservedOn S (stillClock f) (fun _ => S.M) D` ⟺ f(y) = 1 at every (T, y) in D;
- for every open D inside the moments and places of V with ∇f ≠ 0 at some point of D: not conserved on D;
- if f(y) ≠ 1 at some y in V: not conserved on the moments and places of V. ∎

**What it means.** For every still arrangement of the class, general relativity's test of conservation passes, while one fixed number in every observer's law does not conserve the amount of energy on any set that holds a place where a clock runs at a rate other than A's, in particular wherever a force acts; the f of g_00 = −C²f² and the f of the conservation law are one function of one statement. The premise of general relativity this bears on is that its test, ∇_μT^μν = 0 with T read from the metric by G_μν = κT_μν, is a statement that energy is conserved, with the amount of energy held as one fixed number for every observer.

---

## `moving_gr_test_passes_and_amount`

Lean proof: [line 1273](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1273)

**What it proves.** For every arrangement that changes in time, whose clock rate and rulers are functions of the moment and the place with three continuous derivatives on an open set of the coordinates: the metric −C²f² dt² + h is in the class there, general relativity's test of conservation passes there, and the amount of energy held as one fixed number in every observer's law is conserved on a set of moments and places exactly when the clock rate is 1 at every moment and place of the set.

**Symbols.**
- x: a point of the coordinates; W: a set of points of the coordinates.
- f(x) > 0: the clock rate; h(x): the rulers, a symmetric 3 × 3 matrix; both functions of the moment and the place.
- `movingMetric C f h` ([line 1273](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1273)): g_00 = −C² f(x)², g_0i = g_i0 = 0, g_ij = h_ij(x). The still metric of [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved) is its instance with f and h functions of the place (`arrangement_is_moving_instance`).
- `toX4 (T, y)`: the point of the coordinates with the time coordinate T and the place y.
- `GRConserves`, G_μν, lowering: as in [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved); 𝓜, `ConservedOn`, `fun _ => S.M`: as in [`conservedOn_fixed_iff`](#conservedon_fixed_iff).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | W is open | hypothesis `hW` |
| G4 | f has three continuous derivatives on W | hypothesis `hf` |
| G5 | f(x) > 0 at every x in W | hypothesis `hfpos` |
| G6 | Every h_ij has three continuous derivatives on W | hypothesis `hh` |
| G7 | h(x) is symmetric and positive definite at every x in W | hypothesis `hpos` |

**Derivation.**

1. The metric is in the class on W ([`movingMetric_mem_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1231)): W is open (G3); every component has three continuous derivatives (G4, G6); gᵀ = g (G7); and det g = −C² f² det h (`movingMetric_det`, along the time row) is not zero (G1, G5, G7).
2. With κ ≠ 0 (G2), [`gr_conserves_every_metric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L999): &nbsp; `GRConserves` holds on W for the source G/κ, and for every T with G_μν = κT_μν at every point of W.
3. [`conservedOn_fixed_iff`](#conservedon_fixed_iff) with the clock rate p ↦ f(toX4 p): &nbsp; the amount is conserved on D exactly when f(toX4 p) = 1 at every p in D.

**Result.**

- g = −C²f² dt² + h is in the class on W;
- `GRConserves κ g (G/κ) W`;
- for every T with G_μν = κT_μν at every point of W: `GRConserves κ g T W`;
- for every set D of moments and places: `ConservedOn S (fun p => f (toX4 p)) (fun _ => S.M) D` ⟺ f(toX4 p) = 1 at every p in D. ∎

**What it means.** For arrangements that change in time too, general relativity's test of conservation passes, while one fixed number in every observer's law conserves the amount of energy only on the sets where every clock runs at A's rate. The premise of general relativity this bears on is that its test is a statement that energy is conserved, with the amount of energy held as one fixed number for every observer.

---

## `t2_members_with_force`

Lean proof: [line 1323](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1323)

**What it proves.** For every open set of places, every φ with three continuous derivatives there whose gradient is not zero somewhere in the set, and every rulers of the class: the clock rate exp ∘ φ meets every hypothesis of [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved), its gradient is not zero somewhere in the set, general relativity's test passes, and the amount of energy held as one fixed number in every observer's law is not conserved on the moments and places of the set.

**Symbols.**
- y, V, h, `arrangementMetric`, `GRConserves`, `stillClock`, 𝓜, `ConservedOn`, `fun _ => S.M`: as in [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved).
- φ: any real function of the place. f = exp ∘ φ: the clock rate y ↦ exp(φ(y)).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | V is open | hypothesis `hV` |
| G4 | φ has three continuous derivatives on V | hypothesis `hφ` |
| G5 | Every h_ij has three continuous derivatives on V | hypothesis `hh` |
| G6 | h(y) is symmetric and positive definite at every y in V | hypothesis `hpos` |
| G7 | Some y in V has ∇φ(y) ≠ 0 | hypothesis `hforce` |

**Derivation.**

1. `expClock_mem`: exp ∘ φ has three continuous derivatives on V (exp is smooth, G4); it is positive everywhere; and, by the derivative of a composite function, ∇(exp ∘ φ)(y) = exp(φ(y)) ∇φ(y) at every y in V. exp(φ(y)) > 0, so ∇f(y) ≠ 0 exactly where ∇φ(y) ≠ 0.
2. Step 1 and G7: &nbsp; ∇f(y) ≠ 0 at the y of G7.
3. Step 1 gives G4 and G5 of [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved) for f; G1, G2, G3, G5 and G6 give the rest. That theorem: &nbsp; `GRConserves κ g (G/κ) (placeOf⁻¹(V))`.
4. The moments and places of V form an open set (a product of open sets) that holds (T, y) for every moment T, with ∇f(y) ≠ 0 (step 2). [`not_conserved_where_force`](#not_conserved_where_force): &nbsp; the amount is not conserved on the moments and places of V.

**Result.**

- exp ∘ φ has three continuous derivatives on V, and exp(φ(y)) > 0 at every y in V;
- ∇(exp ∘ φ)(y) ≠ 0 at some y in V;
- `GRConserves κ g (G/κ) (placeOf⁻¹(V))` for g = `arrangementMetric C (exp ∘ φ) h`;
- `ConservedOn S (stillClock (exp ∘ φ)) (fun _ => S.M)` on the moments and places of V is false. ∎

**What it means.** Every clock rate exp ∘ φ with a force somewhere in the set, with any rulers of the class, is a still arrangement for which general relativity's test passes and one fixed number in every observer's law does not conserve the amount of energy. These are members of the class of [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved), which is the general statement.

---

## `t2_member_linear`

Lean proof: [line 1353](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1353)

**What it proves.** For every nonempty open set of places and every nonzero continuous linear function ℓ on the places, the clock rate exp ∘ ℓ with flat rulers has a nonzero gradient at every place; general relativity's test passes; and the amount of energy held as one fixed number in every observer's law is not conserved on the moments and places of the set.

**Symbols.**
- y, V, `arrangementMetric`, `GRConserves`, `stillClock`, 𝓜, `ConservedOn`, `fun _ => S.M`: as in [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved).
- ℓ: a continuous linear function on the places. Flat rulers: h = 1, the identity at every place.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | V is open | hypothesis `hV` |
| G4 | V is not empty | hypothesis `hVne` |
| G5 | ℓ ≠ 0 | hypothesis `hℓ` |

**Derivation.**

1. ℓ is its own derivative at every place, so ∇(exp ∘ ℓ)(y) = exp(ℓ(y)) ℓ. exp(ℓ(y)) > 0 and ℓ ≠ 0 (G5): &nbsp; ∇(exp ∘ ℓ)(y) ≠ 0 at every place y.
2. ℓ is smooth; the flat rulers have constant components and are symmetric and positive definite.
3. Take y in V (G4); ∇ℓ(y) = ℓ ≠ 0. [`t2_members_with_force`](#t2_members_with_force) with φ = ℓ and h = 1: &nbsp; general relativity's test passes, and the amount is not conserved on the moments and places of V.

Nonzero continuous linear functions on the places exist (`exists_clm_ne_zero`: a nonzero vector of the places exists, and some continuous linear function is not zero on it).

**Result.**

- ∇(exp ∘ ℓ)(y) ≠ 0 at every place y;
- `GRConserves κ g (G/κ) (placeOf⁻¹(V))` for g = `arrangementMetric C (exp ∘ ℓ) 1`;
- `ConservedOn S (stillClock (exp ∘ ℓ)) (fun _ => S.M)` on the moments and places of V is false. ∎

**What it means.** On every nonempty open set of places there are still arrangements, with a force at every place, for which general relativity's test passes and one fixed number in every observer's law does not conserve the amount of energy. They are members of the class of [`gr_test_passes_and_amount_not_conserved`](#gr_test_passes_and_amount_not_conserved), which is the general statement.
