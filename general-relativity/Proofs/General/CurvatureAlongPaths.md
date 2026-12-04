# Physics proofs for `CurvatureAlongPaths.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/CurvatureAlongPaths.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CurvatureAlongPaths.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `clock_along_straightest_path`

Lean proof: [line 208](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CurvatureAlongPaths.lean#L208)

**What it proves.** Along every straightest path γ of the rulers, the clock rate obeys (f∘γ)″ = C_γ′ · (f∘γ), with C_γ′ the curvature component R(e₀, γ′, e₀, γ′); integrated, the clock rate at the end of the path is f(γ(b)) = f(γ(a)) + (b − a)·(f∘γ)′(a) + ∫ₐᵇ (b − s)·C_γ′(s)·f(γ(s)) ds: the clock rate and its slope at the start and the curvature along the path give the clock rate at the end.

**Symbols.**
- C, f, h, V, ĝ = −C²f²dt² + h, ĝ₁ = −C²dt² + h, ∇ᵢ∇ⱼf, e₀ = (1/(C f), 0, 0, 0), R(X, Y, X, Y): as in [`Curvature.md`](Curvature.md) (the class `StillArrangement C f h V`, the curvature `riemann` of ĝ, the mathematical definition of curvature on M3,1).
- t: any moment. The arrangement does not change in time, and the statement holds at every moment. One time coordinate and three distance coordinates: the specific case the author allows.
- Γᵏᵢⱼ: the Christoffel symbols of the rulers alone, that is of ĝ₁ (`christoffel`), with distance indices.
- γ(s), s in [a, b]: the path in V, with the velocity γ′(s) and the acceleration γ″(s); [a, b] is every s between a and b, both ends included, in either order (the Lean's `Set.uIcc a b`).
- C_u(z) = R(e₀, u, e₀, u) at the moment t and the place z, for the distance vector u (`clockCurvAt C f h t z u`): the component that [`clock_curv`](Curvature.md#clock_curv) names, the project's C_n for an h-unit u.
- df_z(u) = Σᵢ uⁱ ∂ᵢf(z): the derivative of the clock rate at z along u (`fderiv_eq_sum_pdS`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V`: C ≠ 0; V open; f > 0 on V with three continuous derivatives there; h symmetric and positive definite at every place of V, with three continuous derivatives there | `D` |
| G2 | γ(s) lies in V at every s of [a, b] | hypothesis `hV` |
| G3 | γ has the velocity γ′(s) at every s of [a, b] | hypothesis `hγ` |
| G4 | γ′ has the derivative γ″(s) at every s of [a, b] | hypothesis `hγ'` |
| G5 | γ is a straightest path of the rulers: γ″ᵏ(s) = −Σᵢⱼ Γᵏᵢⱼ(γ(s)) γ′ⁱ(s) γ′ʲ(s) at every s of [a, b] | hypothesis `hgeo` |

The moment t is any. The path is chosen; nothing physical is assumed of it.

**Derivation.**

*Part 1: at every point of the path.*

1. The Christoffel symbols of ĝ₁ with distance indices are those of h alone, at every place of V (`christoffel_blocks` for ĝ₁, which is in the class with the clock rate 1).
2. f has a derivative on V (G1), so with G2 and G3 and the derivative of a composite function: &nbsp; (f∘γ)′(s) = df_γ(s)(γ′(s)) = Σᵢ γ′ⁱ(s) ∂ᵢf(γ(s)).
3. The derivative of that sum (G4, and ∂ᵢf has a derivative on V by G1): &nbsp; d/ds Σᵢ γ′ⁱ ∂ᵢf(γ) = Σᵢ (γ″ⁱ ∂ᵢf + γ′ⁱ Σⱼ γ′ʲ ∂ⱼ∂ᵢf).
4. Put in G5 and step 1: &nbsp; = Σᵢⱼ γ′ⁱγ′ʲ (∂ᵢ∂ⱼf − Σₘ Γᵐᵢⱼ ∂ₘf).
5. `clockCurvAt_mul` (Lean line 162), from [`clock_curv`](Curvature.md#clock_curv) and `covHess_spatial`: at every moment and every place z of V, &nbsp; C_u(z) · f(z) = Σᵢⱼ uⁱuʲ (∂ᵢ∂ⱼf − Σₘ Γᵐᵢⱼ ∂ₘf)(z).
6. Steps 4 and 5 with u = γ′(s) and z = γ(s): &nbsp; (f∘γ)″(s) = C_γ′(s)(γ(s)) · f(γ(s)).

*Part 2: the integrated form.*

7. Let K(s) = C_γ′(s)(γ(s)) · f(γ(s)) and ψ(s) = f(γ(s)) + (b − s) · (f∘γ)′(s). By steps 2 and 6: &nbsp; ψ′(s) = (f∘γ)′(s) − (f∘γ)′(s) + (b − s) K(s) = (b − s) K(s).
8. K is continuous on [a, b]: by step 5 it is a sum of products of γ′, the second derivatives of f, the Christoffel symbols of h and the first derivatives of f along γ, all continuous there (G1 to G4).
9. The fundamental theorem of calculus: &nbsp; ψ(b) − ψ(a) = ∫ₐᵇ (b − s) K(s) ds, with ψ(b) = f(γ(b)) and ψ(a) = f(γ(a)) + (b − a) · (f∘γ)′(a).

**Result.** At every s of [a, b]: (f∘γ)′(s) = df_γ(s)(γ′(s)), and the derivative of s ↦ df_γ(s)(γ′(s)) is C_γ′(s)(γ(s)) · f(γ(s)). And &nbsp; f(γ(b)) = f(γ(a)) + (b − a) · df_γ(a)(γ′(a)) + ∫ₐᵇ (b − s) · C_γ′(s)(γ(s)) · f(γ(s)) ds. ∎

**What it means.** Integrating the curvature on M3,1 along a straightest path of the rulers gives the clock rate at the end of the path from the clock rate and its slope at the start. For a path run at unit speed, b − a is its length on the rulers and C_γ′ is the project's C_n in the direction of the path; the statement holds at every constant speed. Dividing by f(γ(a)) gives the ratio of the clock rates at the ends, 1/Γ(γ(a), γ(b)), from the curvature along the path.

---

## `clock_curv_from_factor`

Lean proof: [line 307](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CurvatureAlongPaths.lean#L307)

**What it proves.** At every point γ(s₀) of a straightest path of the rulers, the curvature component C_γ′(s₀) is the second derivative, along the path, of the bridge's factor 1/Γ(γ(s₀), γ(s)) = f(γ(s))/f(γ(s₀)) between the place and its neighbours, at s = s₀.

**Symbols.**
- As in the section above.
- s₀: a point of [a, b].
- Γ(γ(s₀), γ(s)) = f(γ(s₀))/f(γ(s)): the bridge's factor between the places γ(s₀) and γ(s) (`bridgeFactor`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The class `StillArrangement C f h V` | `D` |
| G2 | γ(s) lies in V at every s of [a, b] | hypothesis `hV` |
| G3 | γ has the velocity γ′(s) at every s of [a, b] | hypothesis `hγ` |
| G4 | γ′ has the derivative γ″(s) at every s of [a, b] | hypothesis `hγ'` |
| G5 | γ is a straightest path of the rulers, as G5 of the section above | hypothesis `hgeo` |
| G6 | s₀ lies in [a, b] | hypothesis `hs₀` |

**Derivation.**

1. By the definition of the factor: &nbsp; 1/Γ(γ(s₀), γ(σ)) = f(γ(σ))/f(γ(s₀)) for every σ.
2. [`clock_along_straightest_path`](#clock_along_straightest_path), Part 1, with G1 to G5: at every s of [a, b], (f∘γ)′(s) = df_γ(s)(γ′(s)); dividing by the constant f(γ(s₀)): &nbsp; d/dσ [1/Γ(γ(s₀), γ(σ))] at σ = s is df_γ(s)(γ′(s))/f(γ(s₀)).
3. The same theorem at s₀ (G6): the derivative of σ ↦ df_γ(σ)(γ′(σ)) at s₀ is C_γ′(s₀)(γ(s₀)) · f(γ(s₀)). Divided by f(γ(s₀)) ≠ 0 (G1, G2): &nbsp; the derivative of σ ↦ df_γ(σ)(γ′(σ))/f(γ(s₀)) at s₀ is C_γ′(s₀)(γ(s₀)).

**Result.** At every s of [a, b], the derivative of σ ↦ 1/Γ(γ(s₀), γ(σ)) at s is df_γ(s)(γ′(s))/f(γ(s₀)); and the derivative of σ ↦ df_γ(σ)(γ′(σ))/f(γ(s₀)) at s₀ is C_γ′(s₀)(γ(s₀)). ∎

**What it means.** The curvature component at a place is the second derivative of the bridge's factor 1/Γ between the place and its neighbours along the path. With the bridge's conjunct (0) ([`bridge_between_two_places`](Scale.md#bridge_between_two_places), with the clock step), 1/Γ(γ(s₀), γ(s)) = exp(W/C²), W/C² the integral of f · dr from γ(s₀) to γ(s): the curvature at a place is the second derivative of exp(W/C²) between the place and its neighbours.
