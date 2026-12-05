# Physics proofs for `FieldEquationsCompared.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/FieldEquationsCompared.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean)

One section per Lean proof, under the Lean proof's own name. The general derivation is `doc11\derive\FIELD_EQUATIONS_COMPARED.md`, section 7, as corrected by its independent check `reviews\CHECK-COMPARE.md`; for F7.5S, `reviews\CHECK-F75S.md` (in the working folder of the documents).

**The class of every section.** A still arrangement of B1's class, [`StillArrangement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L428) `C f h V`: every C ≠ 0; every open set V of places; every clock rate f, positive and with three continuous derivatives on V; every rulers h, symmetric and positive definite at every place of V, with three continuous derivatives on V; the metric on M3,1 is −C²f²dT² + h ([`arrangementMetric`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L970)): nothing changes in time and no term joins the time and a place. No body, number of bodies, shape, clock, power or special place is in a hypothesis; there is no difference between inside and outside L. One time coordinate and three distance coordinates: the specific case the author allows. The curvature is the Riemann curvature of that metric on M3,1, with the library's `ricci` (R_μν = R^a_μaν), `scalarCurv`, `einstein` (G = Ric − ½g·R), `lower` (an index lowered by the metric) and `covDiv` (the covariant divergence), each defined for every metric.

**Which of Einstein's objects.** Einstein's tensor, his equations, his test (zero covariant divergence), the reading of his time–time component as −C²f² and his printed expressions (1), (1a), (1b) of 1915 are IMPORTS on the comparison side, in the conclusions or as hypotheses named as such; nothing of his is a premise of ours. Δ_h ln f = 0 is his one fixed number (his object (2)) put into our derivation: the hypothesis under test. R₀₀ = 0 is his printed time–time equation for empty space (object (3)); only that one of his ten equations is used.

---

## `einstein_still_components`

The author (4 December 2026): "I'd like to show the exact field equations we derived from our definition of conservation. Do these exist somewhere? I'd like to make them explicit and compare them to Einsteins equations."

Lean proof: [line 113](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L113)

**What it proves.** For every still arrangement of B1's class and every place of V, the components of Einstein's tensor of −C²f²dT² + h: G₀₀ = ½C²f²R(h), with R(h) the scalar curvature of the same rulers with the clock rate 1; G₀ᵢ = 0; G_ij = Ric(h)_ij − (1/f)∇_i∇_j f − ½(R(h) − (2/f)Δ_h f)h_ij, with ∇∇f the library's `covHess` of the metric and Δ_h f = h^{ab}∇_a∇_b f.

**What is under test.** None of Einstein's objects is tested here: the statement computes his tensor in the still class and nothing more. Einstein's tensor stands on the comparison side, in the conclusion only (IMPORT).

**Symbols.** C, f, h, V as in the class; x a point of M3,1 whose place `placeOf x` lies in V ([`placeOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L962)); the index 0 is the time, the indices i, j (the Lean's `i.succ`, `j.succ`) the three distance coordinates; Ric(h) and R(h): the Ricci tensor and the scalar curvature of −C²dT² + h (the metric with the clock rate 1); ∇_i∇_j f: the second covariant derivative of f, as a function on M3,1, in the metric of the arrangement ([`covHess`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L591)); Δ_h f = Σ_ab (h⁻¹)^{ab}∇_a∇_b f.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The arrangement is still, of B1's class | `D : StillArrangement C f h V` | the class (DEFINITION); f the clock rate, A3.2; h the rulers |
| G2 | The place of x lies in V | `hx : placeOf x ∈ V` | the class |

**Derivation.**

1. [`still_metric_curvature`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L789) (the curvature of every still metric of the class): R₀₀ = C²f·Δ_h f; R_ij = Ric(h)_ij − (1/f)∇_i∇_j f; the scalar curvature R = R(h) − (2/f)Δ_h f; and [`ricci_0s`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L711): R₀ᵢ = 0.
2. g₀₀ = −C²f², g₀ᵢ = 0, g_ij = h_ij.
3. G₀₀ = R₀₀ − ½g₀₀R = C²f·Δ_h f + ½C²f²(R(h) − (2/f)Δ_h f) = ½C²f²R(h).
4. G₀ᵢ = R₀ᵢ − ½g₀ᵢR = 0.
5. G_ij = R_ij − ½h_ijR = Ric(h)_ij − (1/f)∇_i∇_j f − ½(R(h) − (2/f)Δ_h f)h_ij. These are the steps that [`einstein_multiple_iff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L358) takes inside its proof, stated here.

**Result.** At every point x with its place in V, and for all i, j: G₀₀ = ½C²f²R(h); G₀ᵢ = 0; G_ij = Ric(h)_ij − (1/f)∇_i∇_j f − ½(R(h) − (2/f)Δ_h f)h_ij. ∎

**What it means.** In every still arrangement, Einstein's time–time component is the scalar curvature of the rulers alone, times ½C²f²; his time–place components are zero; his space–space components join the curvature of the rulers and the second derivatives of the clock rate. Every comparison of the document with his equations in the still class rests on these components.

**The premise of general relativity this touches.** E7: that a tensor of the geometry is set equal to the source. This statement gives that tensor in the still class and nothing more; agreement or disagreement with any equation is not a result of it.

**The observation that could decide.** None is named for this statement: it computes his tensor and decides nothing between the two sides by itself.

**What it does not show.** As the Lean file states it: the tensor in the still class and nothing more; arrangements that change in time, or have a term joining the time and a place, are outside the class.

**How to calculate with it.**

```
INPUT  f(z), h(z) on V     the clock rate and the rulers of a still arrangement

R_h      := scalar curvature of -C^2 dT^2 + h        Ric_h := its Ricci tensor (space-space part)
Hess f   := second covariant derivative of f in -C^2 f^2 dT^2 + h  (space-space part)
Lap_h f  := sum_ab (h^-1)^ab (Hess f)_ab

G_00 = (1/2) C^2 f^2 R_h
G_0i = 0
G_ij = Ric_h,ij - (1/f) (Hess f)_ij - (1/2) (R_h - (2/f) Lap_h f) h_ij
```

---

## `einstein_along_direction`

Lean proof: [line 202](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L202)

**What it proves.** LO-1, the trace-reversed form along a direction. For every still arrangement of B1's class, every place of V and every h-orthonormal triple u, a, b there: G(u, u) = C_a + C_b − R(a, b, a, b), with C_n = R(e₀, n, e₀, n) the clock curvature along n ((1/f)∇_n∇_n f) and R(a, b, a, b) the curvature of the plane across u (−G_h(u, u)): every term a component of the one curvature of −C²f²dT² + h on M3,1.

**What is under test.** None of Einstein's objects is tested here. Einstein's tensor stands on the comparison side, in the conclusion only (IMPORT).

**Symbols.** u, a, b: directions at the place of x, orthonormal in h; e₀ = (1/(Cf))∂_T, the unit time direction (the Lean's `Pi.single 0 (C * f (placeOf x))⁻¹`); R(X, Y, X, Y): the curvature of the plane of X and Y ([`curvPlane`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L907)); G(u, u) = Σ_ij u^i u^j G_ij; G_h: Einstein's tensor of the rulers alone.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The arrangement is still, of B1's class | `D : StillArrangement C f h V` | the class |
| G2 | The place of x lies in V | `hx` | the class |
| G3 | h(u, u) = h(a, a) = h(b, b) = 1 and h(u, a) = h(u, b) = h(a, b) = 0 at the place of x | `huu`, `haa`, `hbb`, `hua`, `hub`, `hab` | mathematics (an orthonormal triple) |

**Derivation.**

1. [`frame_of_three`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L170): with h symmetric ([`h_symm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L489)), G3 makes u, a, b an orthonormal frame; [`frame_sum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L912) then gives (h⁻¹)^{ij} = u^i u^j + a^i a^j + b^i b^j.
2. The third conjunct of [`einstein_still_components`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L113) gives every G_ij.
3. [`along_direction_algebra`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L151), with step 1 and h(u, u) = 1: &nbsp; Σ u^i u^j G_ij = (1/f)∇_a∇_a f + (1/f)∇_b∇_b f − (−(Ric(h)(u, u) − ½R(h)h(u, u))).
4. [`clock_curv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L940): R(e₀, n, e₀, n) = (1/f)∇_n∇_n f, for n = a and n = b; [`space_curv_across`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L1090): R(a, b, a, b) = −G_h(u, u). Together: G(u, u) = C_a + C_b − R(a, b, a, b).

**Result.** For every point x with its place in V and every h-orthonormal triple u, a, b there: &nbsp; Σ_ij u^i u^j G_ij = R(e₀, a, e₀, a) + R(e₀, b, e₀, b) − R(a, b, a, b). ∎

**What it means.** Along any direction u, Einstein's space–space component is the clock curvature along the two directions across u, less the curvature of the plane across u: three components of the one curvature on M3,1.

**The premise of general relativity this touches.** E7 with his source's stresses: his space–space equation along u reads C_a + C_b − R(a, b, a, b) = κS(u, u), where the rulers of the conservation laws come from the bridge (Document 6, 3.3), not from an equation set equal to the source.

**The observation that could decide.** For the rulers, the derivation names one (`FIELD_EQUATIONS_COMPARED.md`, 4.0, row 4, and 5.4): inside a body under pressure, the own distance between neighbouring surfaces of equal clock rate along the force, against their area radius and the holding acceleration read there.

**What it does not show.** As the Lean file states it: the form of his tensor along a direction in the still class; no equation is asserted, and nothing outside the class.

**How to calculate with it.**

```
INPUT  at a place z of V: f, h, and directions u, a, b orthonormal in h(z)

C_a   := (1/f) (Hess f)(a, a)          # the clock curvature along a
C_b   := (1/f) (Hess f)(b, b)
K_ab  := R(a, b, a, b) = -G_h(u, u)    # the curvature of the plane across u
G(u, u) = C_a + C_b - K_ab
```

---

## `einstein_convention_minus_ricci`

Lean proof: [line 263](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L263)

**What it proves.** LO-2, Einstein's convention. For every metric g of the class `IsC3MetricOn U g` and every point of U: Einstein's G_im of 1915, his (1) with (1a) and (1b), is minus the library's Ricci tensor (R_μν = R^a_μaν). So his G_im = −κ(T_im − ½g_imT) (2a) is Ric = κ(T − ½gT) in the library's convention, for the same metric.

**What is under test.** None of Einstein's objects is tested; the statement translates his printed expression into the library's convention. His printed expression stands on the comparison side (IMPORT), as mathematics.

**Symbols.** g: any metric on M3,1 of the class [`IsC3MetricOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/BianchiGeneral.lean#L288) on an open set U (symmetric, invertible, with three continuous derivatives); {ab, c} = Γᶜ_ab, the Christoffel symbols of the second kind; his G_im = R_im + S_im with R_im = −Σ_l ∂_l{im, l} + Σ_{lρ}{il, ρ}{mρ, l} and S_im = Σ_l ∂_m{il, l} − Σ_{lρ}{im, ρ}{ρl, l} (definition [`einsteinG1915`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L244)).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | g is of the class `IsC3MetricOn U g` | `H` | the class (every metric of it) |
| G2 | x lies in U | `hx` | the class |
| G3 | Einstein's G_im of 1915 (1), (1a), (1b) | definition [`einsteinG1915`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L244) | his printed expression, comparison side (IMPORT), as mathematics |

**Derivation.**

1. The Christoffel symbols are symmetric in their lower indices, and the second derivatives of g are symmetric, on U (G1).
2. The library's Ricci tensor, written with the Christoffel symbols: R_im = Σ_a ∂_a Γᵃ_mi − Σ_a ∂_m Γᵃ_ai + Σ_{a,l} Γᵃ_al Γˡ_mi − Σ_{a,l} Γᵃ_ml Γˡ_ai.
3. With step 1, each of the four sums of his R_im and S_im is minus one of the four sums of step 2, term by term; so G_im(1915) = −R_im. ∎

**Result.** For every metric of the class `IsC3MetricOn U g`, every x in U and all i, m: &nbsp; G_im(1915) = −R_im. ∎

**What it means.** Every comparison of the document with Einstein's printed equations is made in the library's convention, and this sign carries it: his printed (2a) is Ric = κ(T − ½gT).

**The premise of general relativity this touches.** None: it translates his printed expression into the library's convention.

**The observation that could decide.** None: a statement of convention.

**What it does not show.** As the Lean file states it: his metric of 1915 has the opposite signature to −C²f²dT² + h; that (2a) reads the same there (the Christoffel symbols and the Ricci tensor do not change under g → −g, nor does T_μν − ½g_μνT with T_μν held) is the derivation's s1 (b) and CHECK-COMPARE c1 (b), algebra, and not this statement.

**How to calculate with it.**

```
His G_im (1915, (1), (1a), (1b))  =  - Ric_im  (library convention: R_mn = R^a_man)
His (2a):  G_im = -kappa (T_im - (1/2) g_im T)    reads    Ric = kappa (T - (1/2) g T)
```

---

## `still_source_fails_only_space_space`

Lean proof: [line 428](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L428)

**What it proves.** C2: for every still metric, a source that passes Einstein's test and meets his time–time and his three time–place equations differs from his six space–space equations by exactly κ(c/f)h_ij. For every still arrangement of B1's class, every κ ≠ 0 and every c, with the source S whose components with upper indices are S⁰⁰ = 0, S⁰ⁱ = 0, Sⁱʲ = (c/f)(h⁻¹)ⁱʲ:

- S has zero covariant divergence at every point whose place lies in V;
- the source G/κ + S has zero covariant divergence there: it passes his test;
- at every such point, his time–time equation G₀₀ = κT₀₀ and his three time–place equations G₀ᵢ = κT₀ᵢ hold for that source, and his six space–space equations fail by exactly κT_ij − G_ij = κ(c/f)h_ij.

His ten equations are written here with Einstein's tensor, G_μν = κT_μν (IMPORT, comparison side), without Λ as in 1915 and 1916: the trace-reversed form of his printed (2a).

**What is under test.** His test, the zero covariant divergence (his object (1)), and the step from it, with the contracted Bianchi identity, to his ten equations. Einstein's tensor, his test and his equations stand on the comparison side (IMPORT), in the conclusions. His test still passes, so it cannot tell.

**Symbols.** κ ≠ 0, any; c, any real number; S = [`stillSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L309) f h c, a function of the place alone; G/κ + S = [`sourceWith`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L526) κ g S, the source of Einstein's tensor plus S (upper indices); T_μν: that source with its indices lowered by −C²f²dT² + h.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The arrangement is still, of B1's class | `D : StillArrangement C f h V` | the class |
| G2 | κ ≠ 0 | `hκ` | mathematics (G/κ is taken) |
| G3 | S⁰⁰ = 0, S⁰ⁱ = Sⁱ⁰ = 0, Sⁱʲ = (c/f)(h⁻¹)ⁱʲ, for every c | definition [`stillSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L309) | DEFINITION (the object of the statement, quantified over c) |
| G4 | His ten equations written G_μν = κT_μν | the conclusions | IMPORT, comparison side |

**Derivation.**

1. [`stillSource_covDiv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L316): S has zero covariant divergence at every point whose place lies in V (the Christoffel symbols of a still metric in blocks, and the derivative of h⁻¹; CHECK-COMPARE c2 (10)).
2. [`every_divergence_free_source`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L553), with its hypotheses discharged here: the metric is of the class `IsC3MetricOn` ([`metricClass`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L507)); S is symmetric and differentiable; its divergence is zero (step 1). So G/κ + S has zero covariant divergence: it passes his test.
3. [`lower_stillSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L360): S with its indices lowered is 0 in the time row and column and (c/f)h_ij across.
4. With T = G/κ + S lowered: κT₀₀ = G₀₀ + κS₀₀ = G₀₀; κT₀ᵢ = G₀ᵢ + 0 = G₀ᵢ; κT_ij − G_ij = κS_ij = κ(c/f)h_ij. ∎

**Result.** For every still arrangement of B1's class, every κ ≠ 0 and every c: (i) covDiv S = 0 at every point whose place lies in V; (ii) covDiv(G/κ + S) = 0 there; (iii) at every such point, G₀₀ = κT₀₀, G₀ᵢ = κT₀ᵢ for every i, and κT_ij − G_ij = κ(c/f)h_ij for all i, j. ∎

**What it means.** For every still metric, Einstein's test with the contracted Bianchi identity leaves his six space–space equations open, with his time–time and time–place equations met. Those six come from neither definition of conservation on file (his: this statement and [`conservation_and_bianchi_do_not_give_einstein`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L504); ours: Document 6 fixes one scalar condition per region), but from setting a tensor of the geometry equal to the source. The two forms of his ten equations are the same ten equations, not component by component: in the printed form the trace 3c/f of this S enters, and this source fails his printed time–time equation by (3/2)κC²fc and his printed space–space equations by −½κ(c/f)h_ij ([`c_source_in_printed_form`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L821): from [`printed_gap`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L576), S₀₀ − ½g₀₀·(3c/f) = (3/2)C²fc and S_ij − ½h_ij·(3c/f) = −½(c/f)h_ij). In the printed form, `printed_source_fails_only_space_space` (the next section) does what this statement does here.

**The premise of general relativity this touches.** That his test (zero covariant divergence), with the contracted Bianchi identity, gives his equations. For every still metric it leaves his six space–space equations open, with his time–time and time–place equations met. The burden is on the premise.

**The observation that could decide.** For his test against ours, none is named: the difference is in the mathematics of the two statements (`FIELD_EQUATIONS_COMPARED.md`, 4.0, row 6). For the six space–space equations and the rulers, the derivation names one (4.0, row 4, and 5.4): inside a body under pressure, the own distance between neighbouring surfaces of equal clock rate along the force, against their area radius and the holding acceleration read there.

**What it does not show.** As the Lean file states it: the comparison is in the still class only; nothing about a source or a metric that changes in time. It does not state that any solution of his equations is not conserved.

**How to calculate with it.**

```
INPUT  a still arrangement (f, h on V), any kappa != 0, any c

S^00 = 0;  S^0i = 0;  S^ij = (c/f) (h^-1)^ij           # zero covariant divergence
T    := G/kappa + S                                     # passes his test
kappa T_00 - G_00 = 0
kappa T_0i - G_0i = 0
kappa T_ij - G_ij = kappa (c/f) h_ij                    # his six space-space equations fail by this
in his printed form (2a): time-time by (3/2) kappa C^2 f c;  space-space by -(1/2) kappa (c/f) h_ij
```

---

## `printed_source_fails_only_space_space`

Lean proof: [line 738](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L738)

**What it proves.** C2 in Einstein's printed form (2a). For every still arrangement of B1's class, every κ ≠ 0 and every α, with the source S whose components with upper indices are S⁰⁰ = α (so ε = C²f²α), S⁰ⁱ = 0, Sⁱʲ = −⅓C²αf²(h⁻¹)ⁱʲ (so S_ij = −⅓C²f²α·h_ij and ε + tr_h S = 0): S has zero covariant divergence at every point whose place lies in V; G/κ + S passes his test; with his G_im of (1), (1a), (1b) and his scalar T = Σ g^{ρσ}T_ρσ (5), his printed time–time equation and his three printed time–place equations G_im = −κ(T_im − ½g_imT) hold at every such point, and his six printed space–space equations differ by exactly G_ij + κ(T_ij − ½g_ijT) = κ·⅔C²f²α·h_ij.

**What is under test.** As in the section above: his test (object (1)) and the step from it, with the contracted Bianchi identity, to his ten equations, here in his printed form. Einstein's tensor, his test and his printed equations: IMPORT, comparison side, in the conclusions.

**Symbols.** α, any real number; S = [`printedSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L492) C f h α; his scalar T = Σ g^{ρσ}T_ρσ of a source given with upper indices ([`traceOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L498)); his G_im ([`einsteinG1915`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L244)); the rest as above.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The arrangement is still, of B1's class | `D : StillArrangement C f h V` | the class |
| G2 | κ ≠ 0 | `hκ` | mathematics |
| G3 | S⁰⁰ = α, S⁰ⁱ = Sⁱ⁰ = 0, Sⁱʲ = −⅓C²αf²(h⁻¹)ⁱʲ, for every α | definition [`printedSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L492) | DEFINITION (the object of the statement, quantified over α) |
| G4 | His printed equations G_im = −κ(T_im − ½g_imT), with his G_im of 1915 and his scalar T (5) | the conclusions | IMPORT, comparison side |

**Derivation.**

1. [`printedSource_covDiv`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L503): S has zero covariant divergence at every point whose place lies in V.
2. [`every_divergence_free_source`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean#L553), its hypotheses discharged as in the section above: G/κ + S passes his test.
3. [`lower_printedSource`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L630): S₀₀ = C⁴f⁴α, S₀ᵢ = 0, S_ij = −⅓C²f²α·h_ij, and Σ g^{μν}S_μν = −2C²f²α.
4. [`printed_gap`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L576): for every metric of the class, every κ ≠ 0 and every S, with T = G/κ + S: &nbsp; G_im(1915) + κ(T_im − ½g_imT) = κ(S_im − ½g_imS). &nbsp; It rests on [`einstein_convention_minus_ricci`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L263) and on Σ g^{μν}g_μν = 4 ([`trace_inv_mul_self`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L560)), the trace reversal of four coordinates.
5. With step 3, g₀₀ = −C²f², g₀ᵢ = 0, g_ij = h_ij: &nbsp; S₀₀ − ½g₀₀S = C⁴f⁴α − ½(−C²f²)(−2C²f²α) = 0; &nbsp; S₀ᵢ − ½g₀ᵢS = 0; &nbsp; S_ij − ½h_ijS = −⅓C²f²α·h_ij + C²f²α·h_ij = ⅔C²f²α·h_ij. ∎

**Result.** For every still arrangement of B1's class, every κ ≠ 0 and every α: (i) covDiv S = 0 at every point whose place lies in V; (ii) covDiv(G/κ + S) = 0 there; (iii) at every such point, G₀₀(1915) = −κ(T₀₀ − ½g₀₀T), G₀ᵢ(1915) = −κ(T₀ᵢ − ½g₀ᵢT) for every i, and G_ij(1915) + κ(T_ij − ½g_ijT) = κ·⅔C²f²α·h_ij for all i, j. ∎

**What it means.** In his printed form too, for every still metric, his test with the contracted Bianchi identity leaves his six space–space equations open, with his time–time and time–place equations met: "in either form of his ten equations".

**The premise of general relativity this touches.** As in the section above: that his test, with the contracted Bianchi identity, gives his equations. The burden is on the premise.

**The observation that could decide.** As in the section above.

**What it does not show.** As the Lean file states it: his metric of 1915 has the opposite signature; that (2a) does not change under g → −g with T_μν held is the derivation's s1 (b) and CHECK-COMPARE c1 (b), not this statement. The comparison is in the still class only.

**How to calculate with it.**

```
INPUT  a still arrangement (f, h on V), any kappa != 0, any alpha

S^00 = alpha;  S^0i = 0;  S^ij = -(1/3) C^2 alpha f^2 (h^-1)^ij     # eps + tr_h S = 0; zero divergence
lowered: S_00 = C^4 f^4 alpha;  S_ij = -(1/3) C^2 f^2 alpha h_ij;  trace = -2 C^2 f^2 alpha
T    := G/kappa + S
G_im(1915) + kappa (T_im - (1/2) g_im T) = kappa (S_im - (1/2) g_im S)      # printed_gap
time-time: 0;   time-place: 0;   space-space: kappa (2/3) C^2 f^2 alpha h_ij
```

---

## `fixed_number_excludes_empty_time_time`

Lean proof: [line 942](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L942)

**What it proves.** G-FN: with the one fixed number in every observer's law, not even Einstein's time–time equation for empty space has a solution around a nonzero amount, for any shape and any rulers. For every still arrangement of B1's class and every open, preconnected set U of places in V free of content, with (i) Δ_h ln f = 0 on U and (ii) R₀₀ = 0 at every point whose place lies in U: the gradient of the clock rate is zero on U (so the holding acceleration C²d ln f is zero there), the reading field of every box in U is zero, and the clock rate is the same at every place of U.

**What is under test.** His one fixed number (object (2)), put into our derivation: hypothesis (i). His printed time–time equation for empty space (object (3)) stands as hypothesis (ii), on the comparison side (IMPORT); it is the only one of his ten equations used.

**Symbols.** U ⊆ V, open and preconnected; Δ_h F = [`lapRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L196) h F, the Laplacian of the rulers; ∂_k f = [`pdS`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L128) k f, the derivative along the label k; the reading field of a box, [`readingField`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L364) C f h: the readings vector C²√(det h)·h⁻¹df, the holding acceleration of each observer on a platform converted into A's units, times the area on the rulers per unit of label area; |df|²_h = Σ_ab (h⁻¹)^{ab}∂_a f ∂_b f.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The arrangement is still, of B1's class | `D : StillArrangement C f h V` | the class |
| G2 | U ⊆ V, U open, U preconnected | `hUV`, `hUo`, `hUc` | the class (a connected open set; free of content is the reading of G3 and G4, each stated with no amount; no further hypothesis) |
| G3 | Δ_h ln f = 0 at every place of U | `hfix` | his one fixed number (object (2)) put into our derivation, the hypothesis under test: the one fixed number in each observer's law for every region, each observer on the boundary with its own reading, in its local form with no amount (C²Δ_h ln f = 4πGρ_A with ρ_A = 0) |
| G4 | R₀₀ = 0 at every point whose place lies in U | `hR00` | his printed time–time equation for empty space (object (3)); comparison side, IMPORT |

**Derivation.**

1. [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694): R₀₀ = C²f·Δ_h f at every place of V. With G4, C ≠ 0 and f > 0: Δ_h f = 0 on U.
2. [`lap_log`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L886): Δ_h ln f = Δ_h f/f − |df|²_h/f² at every place of V. With step 1 and G3: |df|²_h = 0 on U.
3. h⁻¹ is positive definite (G1), so |df|²_h = 0 gives ∂_k f = 0 for every k: the gradient of the clock rate is zero on U, and so is the holding acceleration C²d ln f.
4. The reading field C²√(det h)·h⁻¹df is zero wherever df = 0.
5. U is open and preconnected and f is differentiable with zero derivative on U: f is the same at every place of U. ∎

**Result.** For every still arrangement of B1's class and every U with G2 to G4: ∂_k f = 0 at every place of U for every k; the reading field is zero at every place of U; and f(z) = f(w) for every z and w in U. ∎

**What it means.** With his one fixed number in every observer's law, for every region, and his own time–time equation for empty space, the clock rate is the same at every place of a connected region free of content, for any shape and any rulers: no holding acceleration, no reading. With the fixed-number law on a closed surface, ∮a·ν dA_h = 4πG𝓜_inside, every closed surface in U then encloses no amount (a substitution of a = 0 into that law). So, with the one fixed number in every observer's law, his time–time equation for empty space has no solution around a nonzero amount.

**The premise of general relativity this touches.** E1, that the amount of energy of the source is one number for every observer (his object (2)). With it in every observer's law, not even his own time–time equation for empty space holds around a nonzero amount, for any shape and any rulers. The burden is on the premise.

**The observation that could decide.** The holding acceleration that holds an observer on a platform, at places of different clock rate, set beside what that observer's law gives with 𝓜/f and with the one fixed number; and the redshift 1/f − 1 of light from any place, against the clock rate that the distribution gives (`FIELD_EQUATIONS_COMPARED.md`, 4.0, row 5, and 5.4).

**What it does not show.** As the Lean file states it:
- The passage from the fixed-number law for every region to its local form Δ_h ln f = 0 is the reading of hypothesis G3, stated with no amount; the Lean statement takes the local form as its hypothesis.
- That every closed surface in U encloses no amount is a substitution of a = 0 into the fixed-number law on a closed surface, not a conclusion of the Lean statement.
- The class is still: nothing about arrangements that change in time.

**How to calculate with it.**

```
INPUT  a still arrangement (f, h on V); a connected open set U in V

with   Lap_h ln f = 0 on U     (the one fixed number in every observer's law, local form, no amount)
and    R_00 = C^2 f Lap_h f = 0 on U     (his time-time equation for empty space)
then   Lap_h f = 0,   |df|_h^2 = f Lap_h f - f^2 Lap_h ln f = 0,   df = 0 on U
       the holding acceleration C^2 d ln f = 0; every reading is zero; f is the same at every place of U
```

---

## `fixed_number_on_clock_surfaces_excludes_empty_time_time`

Lean proof: [line 1071](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1071)

**What it proves.** F7.5S: with the one fixed number in the law of the observers on the closed surfaces S₁ and S₂ of equal clock rate, and Einstein's time–time equation for empty space on the shell between them, the clock rate is the same across the closed shell and there is no amount; surfaces of different clock rates never both hold that law. For every still arrangement of B1's class (every clock rate and every rulers of the class, any shape), every G ≠ 0 and every M; every open, preconnected, bounded set Ω of places (the shell) with its closure in V; every nonempty S₁, S₂ inside the closure of Ω with f = θ₁ at every place of S₁ and f = θ₂ at every place of S₂; every measures μ₁, μ₂ concentrated on S₁, S₂ and every label normals n₁, n₂; with the divergence theorem on Ω (hypothesis), R₀₀ = 0 on Ω, and the one fixed number M as the amount read by the observers on S₁ and by those on S₂: every partial derivative of f is zero on the closure of Ω, f is the same at all places of it, θ₁ = θ₂, and the fixed number M is zero.

**What is under test.** His object (2), the one fixed number, in the law of the observers on the surfaces S₁ and S₂ of equal clock rate, with his time–time equation for empty space (object (3)) as a hypothesis on the comparison side.

**Symbols.** Ω, the shell; S₁, S₂, two sets of equal clock rate θ₁, θ₂ in its closure; μ₁, μ₂, their area measures (concentrated on them); n₁, n₂, the label normals; the total of the readings over a surface, K = ∫ Σ_k n_k·R_k dμ, with R the readings vector (definition [`surfaceReadings`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L997)); the amount an observer on a platform with clock rate θ reads inside the surface, in its own units, K/(4πGθ) (definition [`amountReadSurface`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1006); its reading as the amount inside is law (T) on the boundary, [`law_from_point_amount`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L387), H-P, HINT).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | The arrangement is still, of B1's class | `D : StillArrangement C f h V` | the class |
| G2 | Ω open, preconnected, bounded, its closure in V | `hΩo`, `hΩc`, `hΩb`, `hΩV` | the class |
| G3 | S₁, S₂ in the closure of Ω, nonempty; f = θ₁ on S₁ and f = θ₂ on S₂ | `hS₁`, `hS₂`, `hne₁`, `hne₂`, `hθ₁`, `hθ₂` | the class (sets of equal clock rate); they are not asked to be disjoint, closed, nested or the whole boundary of Ω |
| G4 | μ₁(S₁ᶜ) = 0 and μ₂(S₂ᶜ) = 0 | `hμ₁`, `hμ₂` | the class (each measure concentrated on its set) |
| G5 | The divergence theorem on Ω: for every vector of functions F with one continuous derivative on V, ∫_Ω Σ_i ∂_i F_i = (total of F over S₂ with μ₂, n₂) − (total of F over S₁ with μ₁, n₁) | `hdiv` | HYPOTHESIS, named as such: mathematics that the Lean library does not have (Mathlib carries the divergence theorem on boxes, [`box_readings_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L432), and not yet on a region bounded by curved surfaces) |
| G6 | R₀₀ = 0 at every point whose place lies in Ω | `hR00` | his printed time–time equation for empty space (object (3)); IMPORT, comparison side; the only one of his ten equations used |
| G7 | G ≠ 0 | `hG` | mathematics |
| G8 | K₁/(4πGθ₁) = M and K₂/(4πGθ₂) = M: the one fixed number M in the law of the observers on S₁ and on S₂ | `hfix₁`, `hfix₂` | his object (2), E1, put into our derivation: the hypothesis under test (IMPORT, comparison side); the form of the law, law (T) read on the boundary: H-P (HINT); on each surface every observer has the same clock rate, so each law is read in one set of units; the same M on both: his object (2) itself (on our side, A3.1, [`complete_amount`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L130), for the same content) |

Every still arrangement, every rulers, every shell and every pair of sets of equal clock rate in its closure, any shape. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. GENERAL, with the named hypothesis G5.

**Derivation.**

1. θ₁ ≠ 0 and θ₂ ≠ 0: each is f at a place of V (G3, G2), and f > 0 there.
2. [`ricci_00`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L694) with G6, C ≠ 0, f > 0: Δ_h f = 0 on Ω.
3. The readings vector R has two continuous derivatives on V ([`readingField_contDiffOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L403)), and its divergence is C²√(det h)·Δ_h f ([`divergence_readingField`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L414)), zero on Ω by step 2. G5 for R: &nbsp; K₂ − K₁ = 0.
4. G5 for f·R: on each S_i, f = θ_i μ_i-almost everywhere (G3, G4), so the total of f·R over S_i is θ_i·K_i; and Σ_i ∂_i(f·R_i) = f·div R + Σ_i R_i∂_i f = q on Ω (step 2), with q = Σ_i R_i ∂_i f = C²√(det h)·|df|²_h. So &nbsp; ∫_Ω q = θ₂K₂ − θ₁K₁.
5. G8, with G7 and step 1: K₁ = 4πG·M·θ₁ and K₂ = 4πG·M·θ₂. With step 3, K₁ = 4πG·M·θ₂ as well, and &nbsp; θ₂K₂ − θ₁K₁ = θ₂·4πGMθ₁ − θ₁·4πGMθ₂ = 0. &nbsp; So ∫_Ω q = 0.
6. q ≥ 0 at every place of V (h⁻¹ positive definite), q is continuous on V, and integrable on Ω (the closure of Ω is compact, G2). With ∫_Ω q = 0, q is zero almost everywhere on Ω, and, Ω open and q continuous, at every place of Ω. So |df|²_h = 0 and ∂_k f = 0 on Ω (C ≠ 0, det h > 0, h⁻¹ positive definite), and, by continuity, on the closure of Ω.
7. Ω is open and preconnected (and not empty: S₁ is nonempty and lies in its closure), and f has zero derivative on Ω: f is the same at every place of Ω, and, by continuity, of its closure. So θ₁ = f(z₁) = f(z₂) = θ₂ for places z₁ of S₁ and z₂ of S₂.
8. The readings vector is zero where df = 0, so K₁ = 0 (μ₁ concentrated on S₁, inside the closure), and M = K₁/(4πGθ₁) = 0. ∎

**Result.** For every still arrangement of B1's class and every Ω, S₁, S₂, θ₁, θ₂, μ₁, μ₂, n₁, n₂, G, M with G2 to G8: ∂_k f = 0 at every place of the closure of Ω, for every k; f(z) = f(w) for every z and w in the closure of Ω; θ₁ = θ₂; and M is zero. ∎

**What it means.** Put into the law of the observers on the closed surfaces S₁ and S₂ of equal clock rate around a content, where no reading of different units is added, Einstein's one number and his own time–time equation for empty space between the surfaces leave only a constant clock rate across the shell and no amount. Surfaces of different clock rates never both hold that law.

**The premise of general relativity this touches.** E1, that the amount of energy of the source is one number for every observer. The burden is on the premise.

**The observation that could decide.** As in the section above: the holding acceleration that holds an observer on a platform at places of different clock rate, set beside that observer's law with 𝓜/f and with the one fixed number (`FIELD_EQUATIONS_COMPARED.md`, 4.0, row 5, and 5.4).

**What it does not show.** As the Lean file states it:
- This statement is weaker than its derivation by exactly the hypothesis G5: the derivation uses the theorem of analysis (`reviews\CHECK-F75S.md`, section 10); Mathlib carries the divergence theorem on boxes only.
- S₁ and S₂ are not asked to be disjoint, closed, nested or the whole boundary of Ω (the derivation's H1): what the shell's geometry gives enters through G5 alone, so in that respect the class is wider than the derivation's.
- The derivation's a = 0 on the closed shell, and the totals of the readings over S₁ and S₂ both zero, follow from the first conclusion by substitution (a = C²d ln f; the readings vector is zero where df = 0); they are not stated.
- With 𝓜/θ_i (A3.3) in the place of M, hypothesis G6 and the laws on S₁ and S₂ are one condition, for every θ₁ and θ₂ (`reviews\CHECK-F75S.md`, section 2, step 6): mathematics, not a conclusion of this statement, and not a result (agreement of ours with his time–time equation is never one).
- Stronger than `fixed_number_excludes_empty_time_time` in its use of his object (2) (asked only on S₁ and S₂), narrower in its class (it needs the shell); neither is a corollary of the other (`reviews\CHECK-F75S.md`, section 4).

**How to calculate with it.**

```
INPUT  a still arrangement (f, h on V); a bounded connected open shell Omega, closure in V;
       sets S1, S2 in its closure with f = theta1 on S1 and f = theta2 on S2; their area measures and normals

K_i     := total of the readings vector over S_i          # surfaceReadings
M_i     := K_i / (4 pi G theta_i)                         # the amount read on S_i, in its own units
with R_00 = 0 on Omega:   K2 = K1,   integral over Omega of C^2 sqrt(det h) |df|_h^2 = theta2 K2 - theta1 K1
with M1 = M2 = M (the one fixed number):   theta2 K2 - theta1 K1 = 0
then   df = 0 on the closed shell,  theta1 = theta2,  the fixed number M is zero
```

---

## `fixed_number_on_clock_surfaces_member`

Lean proof: [line 1395](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1395)

**What it proves.** A member of the class of [`fixed_number_on_clock_surfaces_excludes_empty_time_time`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1071), with its hypotheses all met. For every C ≠ 0 and every G ≠ 0: the still arrangement of [`stillArrangement_member`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L109) with ℓ = 0 (the clock rate [`expClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L103) 0, which is 1 at every place; flat rulers; every place in V); the shell Ω the open unit box of labels; S₁ and S₂ the places of the closed box with some label at its lower end, and with some label at its upper end (each of clock rate 1); μ₁, μ₂ the areas of those faces; n₁, n₂ their label normals; and the fixed number zero. The Lean statement is the theorem's conclusions for this member: every partial derivative of the clock rate is zero on the closed box, and the clock rate is the same at all places of it, θ₁ = θ₂ (each 1), and M (zero) is zero.

**Which theorem it extends, and how.** Its proof applies `fixed_number_on_clock_surfaces_excludes_empty_time_time` to the member, every hypothesis discharged: G5 (the divergence theorem) by Mathlib's divergence theorem on boxes ([`unitBox_divergence`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1321)); G6 by [`ricci_member`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L155); G8 because the fixed number zero is the amount read through each family of faces. It shows that the class of the theorem is not empty. Nothing of the theorem is weakened.

**What is under test.** As in the section above; here only that the class is not empty.

**Symbols.** The open unit box of labels (0, 1)³ ([`unitBoxOpen`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1254)); the faces of the box on which the label i takes the value c, in the other labels ([`boxFace`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1257)); the area measure of the faces on which one label is c ([`faceMeasure`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1263)); the label normal there, 1 along the label that is c and 0 along the others ([`faceNormal`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1268)).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C ≠ 0, G ≠ 0 | `hC`, `hG` | mathematics |

**Derivation.**

1. [`stillArrangement_member`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L109) with ℓ = 0: a still arrangement of B1's class, clock rate 1, flat rulers.
2. The shell: the open unit box is open, preconnected and bounded; its closure is the closed box ([`closure_unitBoxOpen`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1350), [`unitBoxOpen_sub`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1358)).
3. The face measures are concentrated on the places of the closed box with some label equal to the face's value ([`faceMeasure_compl`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1364)); each face is carried into the labels by a continuous measurable embedding ([`insertNth_embedding`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1271), [`insertNth_continuous`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1282)), and the total over the faces is the sum of the face integrals ([`faceMeasure_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1289)).
4. [`unitBox_divergence`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquationsCompared.lean#L1321) (Mathlib's divergence theorem on boxes) discharges G5; [`ricci_member`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Members.lean#L155) gives R₀₀ = 0 (G6); with clock rate 1 the readings are zero and the fixed number zero is the amount read on each family of faces (G8).
5. The theorem gives its conclusions for this member. ∎

**Result.** For every C ≠ 0 and G ≠ 0: every partial derivative of the clock rate 1 is zero on the closed unit box; the clock rate 1 is the same at all places of it; θ₁ = θ₂ (each 1); and the fixed number (zero) is zero. ∎

**What it means.** The class of the theorem is not empty. Every member has a constant clock rate on the closed shell and the fixed number zero: that is the theorem.

**What it does not show.** As the Lean file states it: the member is not a shell between nested closed surfaces, and the theorem asks none (the Lean statement takes the sets, their measures and normals, and the divergence theorem as hypotheses). The statement as written is the theorem's conclusions at the member; that every hypothesis is met is carried by its proof, which applies the theorem with each hypothesis discharged, and is not a conjunct of the statement.

**How to calculate with it.**

```
member:  f = 1, h flat, Omega = (0,1)^3,  S1 = {some label 0},  S2 = {some label 1},  the fixed number M zero
check:   the divergence theorem on Omega (Mathlib, boxes);  R_00 = 0;  K1 = K2 = 0, so M1 = M2 = 0
gives:   df = 0 on the closed box;  f the same everywhere on it;  theta1 = theta2 = 1;  M is zero
```
