# Physics proofs for `BianchiGeneral.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/BianchiGeneral.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `covDiv_einsteinUp_eq_zero`

Lean proof: [line 897](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L897)

**What it proves.** For every metric whose components have three continuous derivatives on an open set, symmetric and invertible at every point of it, the covariant divergence of the Einstein tensor is zero at every point of the set: ∇_μG^μν = 0, the contracted Bianchi identity.

**Symbols.**
- x: a point of the coordinate space ℝ⁴ of the documents, one time coordinate and three distance coordinates (`X4`). U: a set of points.
- Indices run over the coordinates; an index after ^ is upper, after _ lower; an index that appears twice in a term is summed.
- ∂_μ: the partial derivative along the coordinate μ (`pd`).
- g_ab(x): the components of the metric, the matrix g(x); g^ab(x): the components of the inverse matrix g(x)⁻¹ (`metricInv`); ᵀ: the transpose.
- Γ^a_mn = ½ g^ab (∂_m g_bn + ∂_n g_bm − ∂_b g_mn): the Christoffel symbols (`christoffel`).
- R^ρ_σμν = ∂_μΓ^ρ_νσ − ∂_νΓ^ρ_μσ + Γ^ρ_μλ Γ^λ_νσ − Γ^ρ_νλ Γ^λ_μσ: the Riemann tensor (`riemann`).
- R_μν = R^a_μaν (`ricci`); R = g^μν R_μν (`scalarCurv`); G_μν = R_μν − ½ R g_μν (`einstein`); G^μν = g^μα g^νβ G_αβ (`einsteinUp`).
- (∇·S)^ν = ∂_μS^μν + Γ^μ_μλ S^λν + Γ^ν_μλ S^μλ: the covariant divergence of a tensor S^μν (`covDiv`). ∇_μG^μν is (∇·S)^ν with S = G^μν.
- The matrices of the route: A_c with (A_c)^a_m = Γ^a_cm (`conn`); F_μν with (F_μν)^ρ_σ = R^ρ_σμν (`curv`); Ric with entries R_ab (`ricM`); G with entries G_ab (`einM`). [A, B] = AB − BA.
- ∇_λF_μν = ∂_λF_μν + [A_λ, F_μν] − Γ^k_λμ F_kν − Γ^k_λν F_μk: the covariant derivative of the Riemann tensor, (∇_λR)^ρ_σμν (`nablaCurv`).
- ∇_kT = ∂_kT − A_kᵀ T − T A_k for a tensor with two lower indices, (∇_kT)_ab = ∂_kT_ab − Γ^c_ka T_cb − Γ^c_kb T_ac (`nabla02`); ∇_kS = ∂_kS + A_k S + S A_kᵀ for a tensor with two upper indices (`nabla20`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | U is open | `H : IsC3MetricOn U g`, field `isOpen` |
| G2 | Every component g_ij has three continuous derivatives on U | `H`, field `contDiffOn` |
| G3 | g(y)ᵀ = g(y) at every point y of U | `H`, field `symm` |
| G4 | det g(y) ≠ 0 at every point y of U | `H`, field `det_ne` |
| G5 | x is in U | hypothesis `hx` |

No signature is assumed, and no symmetry of the arrangement: the components may depend on every coordinate. ν is any index.

**Derivation.**

*Part A: the derivatives exist and commute.*

1. g⁻¹ = (det g)⁻¹ adj g, where det g and the adjugate are sums of products of the g_ab, and det g ≠ 0 on U (G4). So every g^ab has three continuous derivatives on U (`contDiffOn_metricInv`, `inv_C3`).
2. Then, on U: ∂_k g_ab and Γ^a_mn have two continuous derivatives (`dg_C2`, `chr_C2`); ∂_kΓ^a_mn, R^ρ_σμν, R_μν, R and G_μν have one (`dchr_C1`, `riem_C1`, `ric_C1`, `scal_C1`, `ein_C1`). U is open (G1), so each of them is differentiable at every point of U (`differentiableAt_of_contDiffOn`).
3. Second partial derivatives of a function with two continuous derivatives commute (Mathlib's `ContDiffAt.isSymmSndFDerivAt`, `pd_pd_comm`). So, on U: &nbsp; ∂_μ∂_ν g = ∂_ν∂_μ g (`ddg_comm`) and ∂_j∂_k A_c = ∂_k∂_j A_c (`ddconn_comm`).

*Part B: the matrix form, and the metric's own derivatives.*

4. The definition of Γ, as matrices (`conn_eq`): &nbsp; A_c = ½ g⁻¹ N_c, with (N_c)_bm = ∂_c g_bm + ∂_m g_bc − ∂_b g_cm.
5. The definition of R, as matrices (`curv_eq`): &nbsp; F_μν = ∂_μA_ν − ∂_νA_μ + A_μA_ν − A_νA_μ; so F_μν = −F_νμ (`curv_antisymm`).
6. g_ab = g_ba near every point of U (G1, G3), so ∂_k g_ab = ∂_k g_ba (`pd_g_symm`), and &nbsp; Γ^a_mn = Γ^a_nm on U (`christoffel_symm`).
7. Metric compatibility on U (`compat`): g A_c = ½ N_c (step 4, g g⁻¹ = 1 by G4), A_cᵀ g = (g A_c)ᵀ (G3), and N_c + N_cᵀ = 2 ∂_c g (step 6). So &nbsp; ∂_c g = A_cᵀ g + g A_c.
8. g⁻¹ g = 1 near x, so ∂_c(g⁻¹) g + g⁻¹ ∂_c g = 0 and ∂_c g⁻¹ = −g⁻¹ (∂_c g) g⁻¹; with step 7 (`dinv`): &nbsp; ∂_c g⁻¹ = −(A_c g⁻¹ + g⁻¹ A_cᵀ).

*Part C: the second Bianchi identity.*

9. The derivative of a product of matrices (`mpd_mul`) in step 5 (`dcurv`): &nbsp; ∂_λF_μν = ∂_λ∂_μA_ν − ∂_λ∂_νA_μ + (∂_λA_μ)A_ν + A_μ(∂_λA_ν) − (∂_λA_ν)A_μ − A_ν(∂_λA_μ).
10. Sum ∂_λF_μν + [A_λ, F_μν] over the cyclic orders (λμν), (μνλ), (νλμ), with steps 9 and 5 (`bianchi_matrix`). The second derivatives cancel in pairs by step 3; the products of A and ∂A cancel identically (an identity for matrices that need not commute): &nbsp; Σ_cyc (∂_λF_μν + [A_λ, F_μν]) = 0.
11. The Christoffel terms over the same cyclic orders: Γ^k_μλ = Γ^k_λμ (step 6) and F_νk = −F_kν (step 5), so for each k the terms cancel in pairs: &nbsp; Σ_cyc (Γ^k_λμ F_kν + Γ^k_λν F_μk) = 0.
12. Steps 10 and 11, by the definition of ∇_λF_μν (`bianchi`): &nbsp; ∇_λF_μν + ∇_μF_νλ + ∇_νF_λμ = 0, that is ∇_λR^ρ_σμν + ∇_μR^ρ_σνλ + ∇_νR^ρ_σλμ = 0, at every point of U.
13. From step 5 (`nablaCurv_antisymm`): &nbsp; ∇_λF_μν = −∇_λF_νμ.

*Part D: antisymmetry in the first pair of indices.*

14. Write P_ν = g A_ν; step 7 reads ∂_ν g = P_ν + P_νᵀ. Then g F_μν = ∂_μP_ν − ∂_νP_μ − A_μᵀ g A_ν + A_νᵀ g A_μ, and adding its transpose leaves ∂_μ∂_ν g − ∂_ν∂_μ g = 0 (step 3). With G3 (`lowered_curv`): &nbsp; g F_μν + F_μνᵀ g = 0, that is R_κσμν = −R_σκμν, on U.
15. Multiply step 14 by g⁻¹ on both sides (`curv_inv_antisymm`): &nbsp; (F_μν g⁻¹)ᵀ = −F_μν g⁻¹, that is R^ρσ_μν = −R^σρ_μν, on U.
16. With K = F_nl g⁻¹ and step 8: ∇_mF_nl g⁻¹ = ∂_m K + K A_mᵀ + A_m K − Γ^k_mn F_kl g⁻¹ − Γ^k_ml F_nk g⁻¹. Each F g⁻¹ is antisymmetric (step 15); so is ∂_m K, the derivative of a matrix that is antisymmetric near x; and K A_mᵀ + A_m K is antisymmetric when K is (`transpose_form`, `sum_smul_antisymm`). So (`nablaCurv_inv_antisymm`): &nbsp; (∇_mF_nl g⁻¹)ᵀ = −∇_mF_nl g⁻¹ on U.

*Part E: the contractions.*

17. R_σν = R^μ_σμν; the derivative of a sum is the sum of the derivatives, and the Christoffel terms on the contracted pair of indices cancel (`contract`): &nbsp; Σ_μ ∇_λR^μ_σμν = ∇_λR_σν.
18. R = g^σν R_σν. The derivative of a product, with step 8 for ∂_λg^σν, whose terms are exactly the Christoffel terms of ∇_λR_σν (`pd_scal`): &nbsp; ∂_λR = g^σν ∇_λR_σν.
19. g^σν Σ_μ ∇_μR^μ_σνλ is Σ_μ Σ_ν of the (μ, ν) entry of ∇_μF_νλ g⁻¹. Step 16 turns that entry into minus the (ν, μ) entry, and step 17 contracts the pair of indices that is left (`contract_inv`): &nbsp; g^σν Σ_μ ∇_μR^μ_σνλ = −g^σμ ∇_μR_σλ.
20. The twice-contracted identity (`twice`):
    - the (μ, σ) entry of step 12, summed over μ: Σ_μ (∇_λR^μ_σμν + ∇_μR^μ_σνλ + ∇_νR^μ_σλμ) = 0;
    - the first sum is ∇_λR_σν (step 17), the third is −∇_νR_σλ (steps 13 and 17), so ∇_λR_σν = ∇_νR_σλ − Σ_μ ∇_μR^μ_σνλ;
    - contract with g^σν and use steps 18 and 19: &nbsp; ∂_λR = g^σμ ∇_μR_σλ + g^σμ ∇_μR_σλ = 2 g^σμ ∇_μR_σλ.

*Part F: the Einstein tensor.*

21. G = Ric − ½ R g as matrices (`einM_eq`). The derivative of a product, and ∂_μg − A_μᵀ g − g A_μ = 0 (step 7), give (`nabla_ein`): &nbsp; ∇_μG = ∇_μRic − ½ (∂_μR) g.
22. G^μν is the (μ, ν) entry of g⁻¹ G g⁻¹ᵀ (`einsteinUp_eq`). Raising both indices commutes with ∇ for every T differentiable at x, by step 8 (`raise`): &nbsp; ∇_μ(g⁻¹ T g⁻¹ᵀ) = g⁻¹ (∇_μT) g⁻¹ᵀ. G is differentiable at x (step 2).
23. The covariant divergence is a trace (`covDiv_eq`, the definition rewritten): &nbsp; (∇·S)^ν = Σ_μ (∇_μS)^μν.
24. Steps 21 to 23, and g⁻¹ g = 1 at x (`inv_mul`): &nbsp; ∇_μG^μν = Σ_β g^νβ (Σ_μ Σ_α g^μα ∇_μR_αβ) − ½ Σ_μ g^νμ ∂_μR.
25. g^μα = g^αμ (`inv_apply_symm`, from G3) and step 20 at the index β: &nbsp; Σ_μ Σ_α g^μα ∇_μR_αβ = ½ ∂_βR.
26. Put step 25 into step 24: &nbsp; ∇_μG^μν = ½ Σ_β g^νβ ∂_βR − ½ Σ_β g^νβ ∂_βR = 0.

**Result.** ∇_μG^μν = 0 at x, for every ν (`covDiv g (einsteinUp g) x ν = 0`). ∎

**What it means.** For every metric of the class, of any signature and with components that may depend on every coordinate, the covariant divergence of the Einstein tensor is zero at every point: the curvature satisfies ∇_μG^μν = 0 by itself, whatever the metric is.

---

## `source_read`

Lean proof: [line 980](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L980)

**What it proves.** Wherever Einstein's equations G_μν = κT_μν hold for a metric of the class, the source is T = G^μν/κ: the source is fixed by the metric, whatever supplied it.

**Symbols.**
- x, U, g, g⁻¹, ᵀ, G_μν, G^μν, the matrix G: as in [`covDiv_einsteinUp_eq_zero`](#covdiv_einsteinup_eq_zero).
- κ: the constant in Einstein's equations.
- T(x): any tensor with two upper indices, T^αβ(x), as a matrix.
- T_μν = g_μα g_νβ T^αβ, the same tensor with both indices lowered (`lower`); as matrices, g T gᵀ (`lower_eq`).
- `grSource κ g`: the source that Einstein's equations read from the metric, G^μν/κ; as matrices, (1/κ) g⁻¹ G g⁻¹ᵀ (`grSource_eq`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | U is open | `H : IsC3MetricOn U g`, field `isOpen` |
| G2 | Every component g_ij has three continuous derivatives on U | `H`, field `contDiffOn` |
| G3 | g(y)ᵀ = g(y) at every point y of U | `H`, field `symm` |
| G4 | det g(y) ≠ 0 at every point y of U | `H`, field `det_ne` |
| G5 | κ ≠ 0 | hypothesis `hκ` |
| G6 | x is in U | hypothesis `hx` |
| G7 | Einstein's equations at x: G_μν(x) = κ T_μν(x) for every μ and ν | hypothesis `hT` |

**Derivation.**

1. T_μν = (g T gᵀ)_μν (`lower_eq`), so G7 reads, as matrices: &nbsp; G(x) = κ g T(x) gᵀ.
2. g⁻¹ g = 1 at x (G4, G6; `inv_mul`), and so gᵀ g⁻¹ᵀ = (g⁻¹ g)ᵀ = 1: &nbsp; g⁻¹ (g T gᵀ) g⁻¹ᵀ = T(x).
3. `grSource_eq`, then steps 1 and 2, then κ ≠ 0 (G5): &nbsp; `grSource κ g x` = (1/κ) g⁻¹ G g⁻¹ᵀ = (1/κ) κ T(x) = T(x).

**Result.** T(x) = `grSource κ g x`, that is T^μν(x) = G^μν(x)/κ. ∎

**What it means.** Einstein's equations leave no freedom in the source: wherever they hold for a metric of the class, the source is G/κ, read from the metric, whatever supplied it.

---

## `gr_conserves_every_metric`

Lean proof: [line 999](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L999)

**What it proves.** For every metric of the class and every κ ≠ 0, general relativity's test of conservation passes on the whole open set: with the source G/κ that Einstein's equations read from the metric, and with every source read from the metric by G_μν = κT_μν.

**Symbols.**
- x, U, g, G_μν, G^μν, (∇·S)^ν: as in [`covDiv_einsteinUp_eq_zero`](#covdiv_einsteinup_eq_zero).
- κ, T, T_μν, `grSource κ g`: as in [`source_read`](#source_read).
- `GRConserves κ g T U`: (i) G_μν = κT_μν at every point of U, for every μ and ν; and (ii) (∇·T)^ν = 0 at every point of U, for every ν. This is general relativity's definition of conservation, on the comparison side: the Lean states it and never assumes it. It uses the same metric g for every observer, and gravity's own energy has no entry in T.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | U is open | `H : IsC3MetricOn U g`, field `isOpen` |
| G2 | Every component g_ij has three continuous derivatives on U | `H`, field `contDiffOn` |
| G3 | g(y)ᵀ = g(y) at every point y of U | `H`, field `symm` |
| G4 | det g(y) ≠ 0 at every point y of U | `H`, field `det_ne` |
| G5 | κ ≠ 0 | hypothesis `hκ` |

**Derivation.**

*Part 1: the source G/κ passes the test.*

1. At every x in U, g g⁻¹ = 1 (G4) and κ ≠ 0 (G5): &nbsp; κ · g ((1/κ) g⁻¹ G g⁻¹ᵀ) gᵀ = G. So G_μν = κ (`grSource κ g`)_μν at every point of U (`einstein_eq_kappa_lower_grSource`): part (i).
2. Every term of the divergence of G^μν/κ is the term of the divergence of G^μν divided by the constant κ (`covDiv_grSource`), and [`covDiv_einsteinUp_eq_zero`](#covdiv_einsteinup_eq_zero) gives zero at every point of U: &nbsp; (∇·`grSource κ g`)^ν = (∇_μG^μν)/κ = 0/κ = 0. Part (ii).

*Part 2: every source read from the metric passes the test.*

3. Take T with G_μν = κT_μν at every point of U. Part (i) is that hypothesis.
4. Take x in U. U is open (G1), so a neighbourhood of x lies in U, and at every point y of it, [`source_read`](#source_read) gives &nbsp; T(y) = `grSource κ g y`.
5. The divergence at x uses only the values near x (`covDiv_congr`), so by steps 4 and 2: &nbsp; (∇·T)^ν(x) = (∇·`grSource κ g`)^ν(x) = 0. Part (ii).

**Result.** `GRConserves κ g (grSource κ g) U`, and, for every T with G_μν(x) = κT_μν(x) at every x in U and every μ and ν, `GRConserves κ g T U`. ∎

**What it means.** General relativity's test of conservation passes for every metric of the class, with every source that Einstein's equations read from it. The premise of general relativity this bears on is that the test, ∇_μT^μν = 0 with T read from the metric by G_μν = κT_μν, is a statement that energy is conserved: it holds for every metric of the class, so it puts no condition on the metric.

---

## `gr_test_passes_every_metric`

Lean proof: [line 1029](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L1029)

**What it proves.** For every metric whose components have three continuous derivatives on an open set, symmetric and invertible at every point of it, and for every κ ≠ 0: ∇_μG^μν = 0 at every point of the set, and general relativity's test of conservation passes there, with the source G/κ and with every source read from the metric by G_μν = κT_μν.

**Symbols.**
- x, U, g, G_μν, G^μν, (∇·S)^ν: as in [`covDiv_einsteinUp_eq_zero`](#covdiv_einsteinup_eq_zero).
- κ, T, T_μν, `grSource κ g`: as in [`source_read`](#source_read).
- `GRConserves κ g T U`: as in [`gr_conserves_every_metric`](#gr_conserves_every_metric).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | U is open | hypothesis `hU` |
| G2 | Every component g_ij has three continuous derivatives on U | hypothesis `hg` |
| G3 | g(x)ᵀ = g(x) at every point x of U | hypothesis `hsymm` |
| G4 | det g(x) ≠ 0 at every point x of U | hypothesis `hdet` |
| G5 | κ ≠ 0 | hypothesis `hκ` |

**Derivation.**

1. G1 to G4 put g in the class on U: `IsC3MetricOn U g` (the structure built from them, `H`).
2. [`covDiv_einsteinUp_eq_zero`](#covdiv_einsteinup_eq_zero) at every x in U and every ν: &nbsp; ∇_μG^μν = 0 on U.
3. [`gr_conserves_every_metric`](#gr_conserves_every_metric) with G5: &nbsp; `GRConserves κ g (grSource κ g) U`, and `GRConserves κ g T U` for every T with G_μν = κT_μν on U.

**Result.** ∇_μG^μν = 0 at every x in U for every ν; `GRConserves κ g (grSource κ g) U`; and, for every T with G_μν(x) = κT_μν(x) at every x in U and every μ and ν, `GRConserves κ g T U`. ∎

**What it means.** General relativity's test of conservation, with the source read from the metric, puts no condition on the metric: every metric of the class passes it, because the curvature satisfies ∇_μG^μν = 0 by itself. The premise of general relativity this bears on is that the test is a statement that energy is conserved; it holds for every metric of the class, whatever the metric is.
