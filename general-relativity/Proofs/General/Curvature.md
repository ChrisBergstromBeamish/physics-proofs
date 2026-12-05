# Physics proofs for `Curvature.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Curvature.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `still_metric_curvature`

Lean proof: [line 789](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L789)

**What it proves.** For every clock rate f and every rulers h of the class, the curvature of the metric −C²f²dt² + h on M3,1 has, at every point whose place lies in the class's open set: R₀ᵢ₀ⱼ = C² f ∇ᵢ∇ⱼf; R⁰ᵢⱼₖ = 0 and Rᵏᵢⱼ₀ = 0; the components with no time index are those of the rulers h alone; R₀₀ = C² f Δₕf; R₀ᵢ = Rᵢ₀ = 0; Rᵢⱼ = Ric(h)ᵢⱼ − (1/f)∇ᵢ∇ⱼf; and the scalar curvature R = R(h) − (2/f)Δₕf. The inverse metric is −1/(C²f²) for the time and h⁻¹ for the distance coordinates, and the Christoffel symbols with distance indices only are those of h.

**Symbols.**
- x = (x⁰, x¹, x², x³): a point of M3,1; x⁰ = t is the time, and the place of x is (x¹, x², x³) (`placeOf x`). One time coordinate and three distance coordinates: the specific case the author allows. Below, i, j, k, l, m, p run over the three distance coordinates and 0 is the time index, unless a line says otherwise.
- C: the speed of light.
- V: an open set of places.
- f: the clock rate, a function of the place.
- h: the rulers, a symmetric matrix hᵢⱼ at every place; hⁱʲ are the entries of h⁻¹.
- ĝ = −C²f² dt² + Σᵢⱼ hᵢⱼ dxⁱdxʲ (`arrangementMetric C f h`): ĝ₀₀ = −C²f², ĝ₀ᵢ = ĝᵢ₀ = 0, ĝᵢⱼ = hᵢⱼ. ĝᵐⁿ: the inverse metric (`metricInv`).
- ĝ₁ = −C² dt² + Σᵢⱼ hᵢⱼ dxⁱdxʲ: the same rulers with the clock rate 1 (`arrangementMetric C 1 h`).
- The curvature is the mathematical definition of curvature on M3,1, of the metric that the clock rate and the rulers make. In these four definitions every index runs over the four coordinates:
  - Γᵃₘₙ = ½ Σₛ ĝᵃˢ (∂ₘĝₛₙ + ∂ₙĝₛₘ − ∂ₛĝₘₙ) (`christoffel`);
  - Rʳₛₘₙ = ∂ₘΓʳₙₛ − ∂ₙΓʳₘₛ + Σₗ (ΓʳₘₗΓˡₙₛ − ΓʳₙₗΓˡₘₛ) (`riemann`);
  - Rₘₙ = Σₐ Rᵃₘₐₙ (`ricci`); R = Σₘₙ ĝᵐⁿ Rₘₙ (`scalarCurv`);
  - ∇ₘ∇ₙF = ∂ₘ∂ₙF − Σₗ Γˡₘₙ ∂ₗF (`covHess`), a derivative, not a curvature; here F is the clock rate f read as a function on M3,1.
- R₀ᵢ₀ⱼ = ĝ₀₀ R⁰ᵢ₀ⱼ: the component with the first index lowered.
- Δₕf = Σₖₗ hᵏˡ ∇ₖ∇ₗf.
- Ric(h)ᵢⱼ = Rᵢⱼ(ĝ₁) and R(h) = R(ĝ₁): the spatial Ricci components and the scalar curvature of ĝ₁.

The signs are those that the definition of `riemann` gives.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | `D.hC` (the class `StillArrangement C f h V`) |
| G2 | V is open | `D.isOpen` |
| G3 | f has three continuous derivatives on V | `D.f_C3` |
| G4 | f > 0 at every place of V | `D.f_pos` |
| G5 | Every hᵢⱼ has three continuous derivatives on V | `D.h_C3` |
| G6 | h is symmetric and positive definite at every place of V | `D.h_pos` |
| G7 | The place of x lies in V | hypothesis `hx` |

**Derivation.**

*Part 1: the inverse metric and the Christoffel symbols.*

1. ĝ is in blocks. f ≠ 0 (G4) and det h ≠ 0 (G6), so (`metricInv_arrangement`, Lean line 304): &nbsp; ĝ⁰⁰ = −1/(C²f²), &nbsp; ĝ⁰ⁱ = ĝⁱ⁰ = 0, &nbsp; ĝⁱʲ = hⁱʲ.
2. No component of ĝ depends on the time, so ∂₀ of each is zero. Along the distance coordinates: &nbsp; ∂ₖĝ₀₀ = −2C² f ∂ₖf, &nbsp; ∂ₖĝᵢⱼ = ∂ₖhᵢⱼ.
3. Steps 1 and 2 in the definition of Γ (`christoffel_blocks`, Lean line 336): &nbsp; Γ⁰₀₀ = 0; &nbsp; Γ⁰₀ⱼ = Γ⁰ⱼ₀ = ∂ⱼf/f; &nbsp; Γ⁰ᵢⱼ = 0; &nbsp; Γᵏ₀₀ = C² f Σₗ hᵏˡ∂ₗf; &nbsp; Γᵏ₀ⱼ = Γᵏⱼ₀ = 0; &nbsp; and Γᵏᵢⱼ = ½ Σₗ hᵏˡ(∂ᵢhₗⱼ + ∂ⱼhₗᵢ − ∂ₗhᵢⱼ), the Christoffel symbols of the rulers h alone. For instance &nbsp; Γ⁰₀ⱼ = ½ ĝ⁰⁰ ∂ⱼĝ₀₀ = ½ (−1/(C²f²)) (−2C² f ∂ⱼf) = ∂ⱼf/f.
4. Step 3 holds at every place of V, and V is open (G2), so the symbols that are zero on V have zero derivatives there, and no symbol depends on the time. The others have, along the distance coordinates (`dchr_00s`, `dchr_s00`): &nbsp; ∂ₖ(∂ᵢf/f) = ∂ₖ∂ᵢf/f − ∂ᵢf ∂ₖf/f², &nbsp; ∂ₘΓᵏ₀₀ = C² (f Σₗ (hᵏˡ ∂ₘ∂ₗf + ∂ₗf ∂ₘhᵏˡ) + (Σₗ hᵏˡ∂ₗf) ∂ₘf).
5. The derivative of the inverse rulers (`pdS_hinv`, from the derivative of the inverse of a metric of the class `IsC3MetricOn`): &nbsp; ∂ₘhᵏˡ = −Σₚ (Γᵏₘₚ hᵖˡ + hᵏᵖ Γˡₘₚ).

*Part 2: the components of the Riemann tensor.*

6. R⁰ᵢ₀ⱼ = ∂₀Γ⁰ⱼᵢ − ∂ⱼΓ⁰₀ᵢ + Σₛ (Γ⁰₀ₛΓˢⱼᵢ − Γ⁰ⱼₛΓˢ₀ᵢ), s over the four coordinates. With steps 3 and 4 the surviving terms are &nbsp; −(∂ⱼ∂ᵢf/f − ∂ᵢf ∂ⱼf/f²) + Σₗ (∂ₗf/f) Γˡⱼᵢ − (∂ⱼf/f)(∂ᵢf/f) = −(1/f)(∂ⱼ∂ᵢf − Σₗ Γˡⱼᵢ ∂ₗf) &nbsp; (`riem_0s0s`).
7. The covariant second derivative of the clock rate with distance indices (`covHess_spatial`): Γ⁰ᵢⱼ = 0 and ∂₀f = 0, so &nbsp; ∇ᵢ∇ⱼf = ∂ᵢ∂ⱼf − Σₘ Γᵐᵢⱼ ∂ₘf, &nbsp; with the connection of h alone. It is symmetric in i and j (`covHess_symm`): second derivatives commute (G3), and Γᵐᵢⱼ = Γᵐⱼᵢ (G6).
8. Steps 1, 6 and 7: &nbsp; ĝ₀₀ R⁰ᵢ₀ⱼ = (−C²f²)(−1/f) ∇ⱼ∇ᵢf = C² f ∇ᵢ∇ⱼf.
9. R⁰ᵢⱼₖ = ∂ⱼΓ⁰ₖᵢ − ∂ₖΓ⁰ⱼᵢ + Σₛ (Γ⁰ⱼₛΓˢₖᵢ − Γ⁰ₖₛΓˢⱼᵢ). Γ⁰ₖᵢ and Γ⁰ⱼᵢ are zero on V, and so are their derivatives; in each product the time term holds Γ⁰ₖᵢ or Γ⁰ⱼᵢ and each distance term holds Γ⁰ⱼₗ or Γ⁰ₖₗ: &nbsp; R⁰ᵢⱼₖ = 0 &nbsp; (`riem_0sss`).
10. Rᵏᵢₗⱼ = ∂ₗΓᵏⱼᵢ − ∂ⱼΓᵏₗᵢ + Σₘ (ΓᵏₗₘΓᵐⱼᵢ − ΓᵏⱼₘΓᵐₗᵢ): the terms through the time index are zero, since Γᵏₗ₀ = Γᵏⱼ₀ = 0 (`riem_ssss`). Every symbol left is a Christoffel symbol of h alone (step 3), the same for ĝ₁: &nbsp; Rᵏᵢₗⱼ(ĝ) = Rᵏᵢₗⱼ(ĝ₁).
11. Rᵏᵢⱼ₀ = ∂ⱼΓᵏ₀ᵢ − ∂₀Γᵏⱼᵢ + Σₛ (ΓᵏⱼₛΓˢ₀ᵢ − Γᵏ₀ₛΓˢⱼᵢ): Γᵏ₀ᵢ is zero on V, nothing depends on the time, Γᵏⱼ₀ = Γˡ₀ᵢ = 0, and Γᵏ₀ₗ = Γ⁰ⱼᵢ = 0: &nbsp; Rᵏᵢⱼ₀ = 0 &nbsp; (`riem_sss0`).

*Part 3: the Ricci tensor and the scalar curvature.*

12. R₀₀ = R⁰₀₀₀ + Σₖ Rᵏ₀ₖ₀, and R⁰₀₀₀ = 0 by the definition. With steps 3 and 4, &nbsp; Σₖ Rᵏ₀ₖ₀ = C² f Σₖ (∂ₖ(Σₗ hᵏˡ∂ₗf) + Σₗₘ Γᵏₖₗ hˡᵐ ∂ₘf), &nbsp; and step 5 cancels the terms in ∂h against the second sum: &nbsp; R₀₀ = C² f Σₖₗ hᵏˡ (∂ₖ∂ₗf − Σₘ Γᵐₖₗ ∂ₘf) = C² f Σₖₗ ĝᵏˡ ∇ₖ∇ₗf &nbsp; (`ricci_00`, with steps 1 and 7).
13. R₀ᵢ = R⁰₀₀ᵢ + Σₖ Rᵏ₀ₖᵢ, and every term is zero by steps 3 and 4: &nbsp; R₀ᵢ = 0 &nbsp; (`ricci_0s`). ĝ is a metric of the class `IsC3MetricOn` on the points whose place lies in V ([`arrangementMetric_mem_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L1008)), and the Ricci tensor of every metric of that class is symmetric ([`ricci_symm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L416)): &nbsp; Rᵢ₀ = R₀ᵢ = 0.
14. Rᵢⱼ = R⁰ᵢ₀ⱼ + Σₖ Rᵏᵢₖⱼ (`ricci_ss`). For ĝ₁ the clock rate 1 has no derivative, so its R⁰ᵢ₀ⱼ is zero (step 6), and its Σₖ Rᵏᵢₖⱼ is that of ĝ (step 10). With steps 6 and 7: &nbsp; Rᵢⱼ(ĝ) = Rᵢⱼ(ĝ₁) − (1/f)∇ᵢ∇ⱼf.
15. The Christoffel symbols with distance indices only are, for ĝ and for ĝ₁ alike, those of h (step 3): &nbsp; Γᵏᵢⱼ(ĝ) = Γᵏᵢⱼ(ĝ₁).
16. ĝ⁰ⁱ = ĝⁱ⁰ = 0 (step 1), so &nbsp; R = ĝ⁰⁰R₀₀ + Σᵢⱼ ĝⁱʲRᵢⱼ = (−1/(C²f²)) C² f Δₕf + Σᵢⱼ hⁱʲ (Rᵢⱼ(ĝ₁) − (1/f)∇ᵢ∇ⱼf) = Σᵢⱼ hⁱʲRᵢⱼ(ĝ₁) − (2/f)Δₕf. For ĝ₁, R₀₀(ĝ₁) = 0 (step 12 with the clock rate 1) and its blocks are those of step 1 with f replaced by 1, so R(ĝ₁) = Σᵢⱼ hⁱʲRᵢⱼ(ĝ₁): &nbsp; R = R(ĝ₁) − (2/f)Δₕf.

**Result.** At the point x, for all distance indices i, j, k, l:

- ĝ₀₀ R⁰ᵢ₀ⱼ = C² f ∇ᵢ∇ⱼf;
- R⁰ᵢⱼₖ = 0;
- Rᵏᵢₗⱼ(ĝ) = Rᵏᵢₗⱼ(ĝ₁);
- R₀₀ = C² f Σₖₗ ĝᵏˡ ∇ₖ∇ₗf;
- R₀ᵢ = 0 and Rᵢ₀ = 0;
- Rᵢⱼ = Rᵢⱼ(ĝ₁) − (1/f)∇ᵢ∇ⱼf;
- ĝⁱʲ = hⁱʲ;
- Γᵏᵢⱼ(ĝ) = Γᵏᵢⱼ(ĝ₁);
- Rᵏᵢⱼ₀ = 0;
- ĝ⁰⁰ = −1/(C²f²), ĝ⁰ⁱ = 0 and ĝⁱ⁰ = 0;
- R = R(ĝ₁) − (2/f) Σₖₗ hᵏˡ ∇ₖ∇ₗf. ∎

With the two antisymmetries [`riemannLow_anti1`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L1000) and [`riemannLow_anti2`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L1011), every component of the Riemann tensor follows from these.

**What it means.** For every clock rate and every rulers of the class, the curvature on M3,1 of the metric they make is known completely: the components with the time direction twice are C² f times the second covariant derivative of the clock rate on the rulers, the components with the time direction once are zero, and the components with no time direction are the curvature of the rulers alone. The Ricci tensor and the scalar curvature follow.

---

## `clock_curv`

Lean proof: [line 940](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L940)

**What it proves.** With e₀ the time direction of unit length and n any distance vector, the component R(e₀, n, e₀, n) of the curvature is (1/f) ∇ₙ∇ₙf, the second covariant derivative of the clock rate along n divided by the clock rate.

**Symbols.**
- C, f, h, V, x, ĝ, ∇ᵢ∇ⱼf, R₀ᵢ₀ⱼ: as in the section above.
- e₀ = (1/(C f), 0, 0, 0): the time direction of unit length, ĝ(e₀, e₀) = −1.
- n: any distance vector; (0, n) is the vector of M3,1 with no time part. ∇ₙ∇ₙf = Σᵢⱼ nⁱnʲ ∇ᵢ∇ⱼf.
- R(X, Y, X, Y) = Σ Rₐₛₘₙ Xᵃ Yˢ Xᵐ Yⁿ over the four coordinates, with Rₐₛₘₙ = Σᵣ ĝₐᵣ Rʳₛₘₙ (`riemannLow`, `curvPlane`): a component of the one curvature, not another curvature.
- Cₙ = R(e₀, n, e₀, n): the project's name for this component, for an h-unit n. Since ĝ(e₀, e₀) = −1, the curvature of the plane of e₀ and n, normalised by ĝ(X, X)ĝ(Y, Y) − ĝ(X, Y)², is −Cₙ.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V`: C ≠ 0; V open; f > 0 on V with three continuous derivatives there; h symmetric and positive definite at every place of V, with three continuous derivatives there (G1 to G6 of [`still_metric_curvature`](#still_metric_curvature)) | `D` |
| G2 | The place of x lies in V | hypothesis `hx` |

The vector n is any.

**Derivation.**

1. The lowered component, with ĝ₀ₖ = 0: &nbsp; R₀ᵢ₀ⱼ = Σᵣ ĝ₀ᵣ Rʳᵢ₀ⱼ = ĝ₀₀ R⁰ᵢ₀ⱼ = C² f ∇ᵢ∇ⱼf &nbsp; ([`still_metric_curvature`](#still_metric_curvature) with G1 and G2, first conjunct).
2. e₀ has only its time part 1/(C f), and (0, n) only its distance parts nⁱ. So in R(e₀, n, e₀, n) only the terms with the time index in the first and third places remain: &nbsp; R(e₀, n, e₀, n) = Σᵢⱼ R₀ᵢ₀ⱼ (1/(C f))² nⁱnʲ.
3. Step 1, with C ≠ 0 and f ≠ 0 (G1, G2): &nbsp; R(e₀, n, e₀, n) = Σᵢⱼ C² f ∇ᵢ∇ⱼf nⁱnʲ/(C²f²) = (1/f) Σᵢⱼ nⁱnʲ ∇ᵢ∇ⱼf.

**Result.** R(e₀, n, e₀, n) = (1/f) Σᵢⱼ nⁱnʲ ∇ᵢ∇ⱼf. ∎

**What it means.** The project's Cₙ is a component of the one curvature on M3,1: the second covariant derivative of the clock rate along n, divided by the clock rate.

---

## `clock_curv_sum`

Lean proof: [line 963](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L963)

**What it proves.** For every h-orthonormal triple n₁, n₂, n₃ at the place of x, C_n₁ + C_n₂ + C_n₃ = Δₕf/f = R₀₀/(C²f²), each Cₙ = R(e₀, n, e₀, n) a component of the curvature.

**Symbols.**
- C, f, h, V, x, ĝ, ∇ᵢ∇ⱼf, R₀₀, e₀, R(X, Y, X, Y), Cₙ: as in the sections above.
- n₁, n₂, n₃: distance vectors at the place of x; p and s below label them.
- h(nₚ, nₛ) = Σᵢⱼ nₚⁱ hᵢⱼ nₛʲ.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V`, as G1 of [`clock_curv`](#clock_curv) | `D` |
| G2 | The place of x lies in V | hypothesis `hx` |
| G3 | The triple is h-orthonormal: h(nₚ, nₛ) = 1 if p = s and 0 otherwise | hypothesis `hon` |

**Derivation.**

1. [`clock_curv`](#clock_curv) (G1, G2) for each nₚ, summed: &nbsp; Σₚ Cₙₚ = (1/f) Σᵢⱼ (Σₚ nₚⁱ nₚʲ) ∇ᵢ∇ⱼf.
2. `frame_sum` (Lean line 912): let N be the matrix whose columns are n₁, n₂, n₃. G3 reads Nᵀ h N = 1; for square matrices this gives N Nᵀ h = 1, so h⁻¹ = N Nᵀ: &nbsp; Σₚ nₚⁱ nₚʲ = hⁱʲ.
3. hⁱʲ = ĝⁱʲ ([`still_metric_curvature`](#still_metric_curvature)): &nbsp; Σₚ Cₙₚ = (1/f) Σᵢⱼ ĝⁱʲ ∇ᵢ∇ⱼf.
4. [`still_metric_curvature`](#still_metric_curvature) gives R₀₀ = C² f Σᵢⱼ ĝⁱʲ ∇ᵢ∇ⱼf, so with C ≠ 0 and f ≠ 0: &nbsp; (1/f) Σᵢⱼ ĝⁱʲ ∇ᵢ∇ⱼf = R₀₀/(C²f²).

**Result.** Σₚ R(e₀, nₚ, e₀, nₚ) = (1/f) Σᵢⱼ ĝⁱʲ ∇ᵢ∇ⱼf, and Σₚ R(e₀, nₚ, e₀, nₚ) = R₀₀/(C²f²). ∎

**What it means.** For every h-orthonormal triple, the sum of the clock components of the curvature, C_n₁ + C_n₂ + C_n₃, is Δₕf/f, which is R₀₀/(C²f²).

---

## `space_curv_across`

Lean proof: [line 1090](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L1090)

**What it proves.** For every h-orthonormal triple u, a, b at the place of x, the curvature R(a, b, a, b) of the plane of a and b, across u, is minus the (u, u) component of Gₕ = Ric(h) − ½ R(h) h, the trace-reversed Ricci form of the rulers.

**Symbols.**
- C, f, h, V, x, ĝ, ĝ₁, R(X, Y, X, Y), Ric(h) = Rᵢⱼ(ĝ₁), R(h) = R(ĝ₁): as in the sections above.
- u, a, b: distance vectors at the place of x; R(a, b, a, b) is short for R((0, a), (0, b), (0, a), (0, b)), the curvature of the plane of a and b.
- h(X, Y) = Σᵢⱼ Xⁱ hᵢⱼ Yʲ.
- Gₕ(u, u) = Σᵢⱼ uⁱuʲ (Rᵢⱼ(ĝ₁) − ½ R(ĝ₁) hᵢⱼ): a form of the rulers, used as mathematics.
- Rₚᵢₖⱼ: the components of ĝ with the first index lowered and distance indices only; T(X, Y, Z, W) = Σ Rₚᵢₖⱼ Xᵖ Yⁱ Zᵏ Wʲ (`formT`); K(X, Y) = T(X, Y, X, Y).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V`, as G1 of [`clock_curv`](#clock_curv) | `D` |
| G2 | The place of x lies in V | hypothesis `hx` |
| G3 | h(u, u) = 1 | hypothesis `huu` |
| G4 | h(a, a) = 1 | hypothesis `haa` |
| G5 | h(b, b) = 1 | hypothesis `hbb` |
| G6 | h(u, a) = 0 | hypothesis `hua` |
| G7 | h(u, b) = 0 | hypothesis `hub` |
| G8 | h(a, b) = 0 | hypothesis `hab` |

**Derivation.**

*Part 1: the symmetries of T.*

1. Rₚᵢₖⱼ = −Rᵢₚₖⱼ ([`riemannLow_anti1`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L1000): for every metric of the class `IsC3MetricOn`, from its lemma `lowered_curv`; ĝ is in that class), and Rₚᵢₖⱼ = −Rₚᵢⱼₖ ([`riemannLow_anti2`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L1011), from the definition).
2. So &nbsp; T(Y, X, Z, W) = −T(X, Y, Z, W), &nbsp; T(X, Y, W, Z) = −T(X, Y, Z, W), &nbsp; T(X, X, Z, W) = 0, &nbsp; and K(Y, X) = T(Y, X, Y, X) = T(X, Y, X, Y) = K(X, Y).

*Part 2: the curvature of the plane.*

3. (0, a) and (0, b) have no time part: &nbsp; R(a, b, a, b) = T(a, b, a, b) = K(a, b).

*Part 3: the Ricci form of the rulers, through the frame.*

4. h is symmetric (G1), so G3 to G8 say that e = (u, a, b) is an h-orthonormal frame, and (`frame_sum`) &nbsp; hᵏᵖ = Σₘ eₘᵏ eₘᵖ, &nbsp; the sum over the members u, a, b of the frame.
5. Rᵢⱼ(ĝ₁) = R⁰ᵢ₀ⱼ(ĝ₁) + Σₖ Rᵏᵢₖⱼ(ĝ₁) (`ricci_ss`), and R⁰ᵢ₀ⱼ(ĝ₁) = 0 (the clock rate 1 has no derivative). Σₖ Rᵏᵢₖⱼ(ĝ₁) = Σₖ Rᵏᵢₖⱼ(ĝ) ([`still_metric_curvature`](#still_metric_curvature), third conjunct) = Σₖₚ hᵏᵖ Rₚᵢₖⱼ (`riemann_raise`: the first index raised with h) = Σₖₚ (Σₘ eₘᵏ eₘᵖ) Rₚᵢₖⱼ.
6. So (`formT_contract`): &nbsp; Σᵢⱼ uⁱuʲ Rᵢⱼ(ĝ₁) = Σₘ T(eₘ, u, eₘ, u).
7. R₀₀(ĝ₁) = 0 and ĝ₁ is in blocks, so R(ĝ₁) = Σᵢⱼ hⁱʲ Rᵢⱼ(ĝ₁); with step 4, and step 6 for each member of the frame: &nbsp; R(ĝ₁) = Σₘ′ Σₘ T(eₘ, eₘ′, eₘ, eₘ′).
8. h(u, u) = 1 (G3), so &nbsp; Gₕ(u, u) = Σₘ T(eₘ, u, eₘ, u) − ½ Σₘ′ Σₘ T(eₘ, eₘ′, eₘ, eₘ′).

*Part 4: the sums written out.*

9. By step 2, K(X, X) = 0 and K(Y, X) = K(X, Y). The first sum of step 8 is K(u, u) + K(a, u) + K(b, u) = K(u, a) + K(u, b). The double sum runs over all ordered pairs of members of the frame and is &nbsp; 2 (K(u, a) + K(u, b) + K(a, b)).
10. So &nbsp; Gₕ(u, u) = K(u, a) + K(u, b) − (K(u, a) + K(u, b) + K(a, b)) = −K(a, b).
11. Step 3: &nbsp; R(a, b, a, b) = K(a, b) = −Gₕ(u, u).

**Result.** R((0, a), (0, b), (0, a), (0, b)) = −Σᵢⱼ uⁱuʲ (Rᵢⱼ(ĝ₁) − ½ R(ĝ₁) hᵢⱼ). ∎

**What it means.** The curvature on M3,1 of the plane across any direction u is minus the (u, u) component of Gₕ = Ric(h) − ½ R(h) h, a form of the rulers alone.
