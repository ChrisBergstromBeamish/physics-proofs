# Physics proofs for `PathConstant.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/PathConstant.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean)

One section per Lean proof, under the Lean proof's own name.

---

## `path_constant_of_symmetry`

Lean proof: [line 131](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L131)

**What it proves.** For every clock rate f and every rulers h of the class of a still arrangement on an open set V of places, every vector field ξ of the places differentiable at the carrier's place, every path x with the velocity v on A's time, every moment T and every carrier energy E in A's units: if the flow of ξ leaves the clock rate unchanged at the carrier's place, ξ(f) = Σ_l ξ_l ∂_l f = 0, and leaves the rulers unchanged there, (£_ξ h)_jk = 0 for every j and k, and the carrier's momentum p = (E/(C²f²))·h·v changes at T as law (F) gives, then the momentum along ξ, ξ·p = Σ_i ξ_i(x(s)) p_i(s), has derivative zero at T. This is GO-1 of the derivation, its Step 4: the constant of a free path that a symmetry of the clock rate and the rulers gives, for a body of any rest amount and for light alike.

**What is under test.** None of Einstein's objects: not his test, the zero covariant divergence; not his one fixed number; not a solution of his equations. The module text says so: this is the general result of which the paths of the round star are instances. What it bears on is a premise of general relativity, named below: that the straightest paths of the metric, and the constants of a path that a symmetry of the metric gives, are postulated. Here law (F) is a hypothesis with its labels, and the constant is mathematics on it.

**Symbols.**
- The places: labels x = (x₀, x₁, x₂), one time coordinate T (A's time) and three distance coordinates, the specific case the author allows; nothing in the derivation uses how many distance coordinates there are. ∂_l is the derivative along the label l ([`pdS`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L128)).
- C: the constant of the class (C ≠ 0). A: the observer at infinite distance, whose clock rate is 1.
- f(y): the clock rate, in A's units, of the observer on a platform at the place y; h(y): the rulers there, a symmetric positive definite matrix h_jk(y).
- V: an open set of places on which f and h are of the class.
- ξ: a vector field of the places, with components ξ_i(y). ξ(f) = Σ_l ξ_l ∂_l f, the rate of the clock rate along the flow of ξ. (£_ξ h)_jk = Σ_l ξ_l ∂_l h_jk + Σ_i h_ik ∂_j ξ_i + Σ_i h_ji ∂_k ξ_i, the Lie derivative of the rulers along ξ.
- x(s), v(s): the path and its velocity dx/dT on A's time; T: a moment; z = x(T), w = v(T).
- E: the carrier's energy in A's units (E = f·H, with H the energy the observer on a platform at the carrier's place reads).
- p_i(s) = (E/(C²f(x(s))²))·Σ_j h_ij(x(s)) v_j(s): the carrier's momentum, lowered on the rulers.
- F_i(z, w) = −(E/f(z))·∂_i f(z) + (E/(2C²f(z)²))·Σ_jk ∂_i h_jk(z) w_j w_k: the right side of law (F) in a grid.
- ξ·p(s) = Σ_i ξ_i(x(s)) p_i(s): the carrier's momentum along ξ.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C ≠ 0; V is open; f has three continuous derivatives on V and f > 0 there; each h_jk has three continuous derivatives on V, and h is symmetric and positive definite at every place of V | `D : StillArrangement C f h V` ([`StillArrangement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L428)) | the class (mathematics): B1's class, every clock rate and every rulers |
| G2 | p_i(s) = (E/(C²f(x(s))²))·Σ_j h_ij(x(s)) v_j(s) | definition [`carrierMomentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L791) | DEFINITION |
| G3 | F_i(z, w) = −(E/f(z))·∂_i f(z) + (E/(2C²f(z)²))·Σ_jk ∂_i h_jk(z) w_j w_k | definition [`lawForce`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L798) | DEFINITION |
| G4 | ξ(f)(z) = Σ_l ξ_l(z) ∂_l f(z) | definition [`symClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L89) (written out in the statement) | DEFINITION |
| G5 | (£_ξ h)_jk(z) = Σ_l ξ_l ∂_l h_jk + Σ_i h_ik ∂_j ξ_i + Σ_i h_ji ∂_k ξ_i, at z | definition [`lieRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L94) (written out in the statement) | DEFINITION |
| G6 | The rate of ξ·p at the place z with the velocity w: −(E/f(z))·ξ(f)(z) + (E/(2C²f(z)²))·Σ_jk (£_ξ h)_jk(z) w_j w_k | definition [`pathRate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L102) | DEFINITION (used in the steps) |
| G7 | x(T) lies in V | `hxV` | mathematics |
| G8 | x has the velocity v(T) at T | `hx` | mathematics |
| G9 | each component ξ_i is differentiable at x(T) | `hξd` | the class of ξ (mathematics) |
| G10 | ξ(f) = 0 at x(T): the flow of ξ leaves the clock rate unchanged at the carrier's place | `hξf` | the class of ξ (HYPOTHESIS of the statement; a turn about an axis is one ξ, a slide along a direction another; none is named) |
| G11 | (£_ξ h)_jk = 0 at x(T) for every j and k: the flow of ξ leaves the rulers unchanged at the carrier's place | `hξh` | the class of ξ (HYPOTHESIS of the statement) |
| G12 | Law (F) at T: p has at T the derivative F(x(T), v(T)) | `hF` | DERIVED in Document 6, 3.5 (ii), for every arrangement on which law (F) holds in its grid form (L) with the carrier's energy in A's units the same along the path: the reversible class, with R (HINT); where entries of the arrangement move, with 3.5 (ii)'s condition that the carrier exchanges no energy with the moving entries; every arrangement every part of which is still meets it (CHECK-ROUND C2). E the same along the path: DERIVED from A3.1 and A3.2 for arrangements that do not change in time (PATHS_DERIVATION Step 1, class (i)); the held box of law (F): A3.4 (PATHS_DERIVATION Step 3); with special relativity at a place (IMPORT, reduced) and the force on a body the same whatever else acts on it (UNTRACED). [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) (i) makes law (F) the same as the straightest paths of −C²f²dT² + h |

The clock rate, the rulers, the open set, the vector field ξ, the path, the moment and the carrier energy are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis, and none is used: the straightest paths enter only through [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) (i), a theorem about law (F).

**Derivation.** (`doc7\derive\ROUND_STAR.md`, section 3.3, Steps 1 to 4, as corrected by `reviews\CHECK-ROUND.md`, C1 to C3.)

1. *The law of the path* (Step 1): by G12, each p_i has at T the derivative F_i(z, w), z = x(T), w = v(T).
2. *The vector field along the path:* by G9 and G8, the derivative of a composite function gives, for each i, &nbsp; d ξ_i(x(s))/ds at T = Σ_l w_l ∂_l ξ_i(z) &nbsp; ([`fderiv_eq_sum_pdS`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CurvatureAlongPaths.lean#L111)).
3. *The rate of ξ·p* (Step 2): by the derivative of a product and of a sum, &nbsp; d(ξ·p)/ds at T = Σ_i ξ_i(z) F_i(z, w) + Σ_i (Σ_l w_l ∂_l ξ_i(z)) p_i(T).
4. *The identity* (Step 3): h is symmetric at every place of V (G1), so its derivatives are symmetric in j and k too. Then
   &nbsp; Σ_i ξ_i F_i = −(E/f)·ξ(f) + (E/(2C²f²))·Σ_jk (Σ_l ξ_l ∂_l h_jk) w_j w_k,
   &nbsp; Σ_i (Σ_l w_l ∂_l ξ_i) p_i = (E/(C²f²))·Σ_i Σ_l w_l ∂_l ξ_i Σ_m h_im w_m = (E/(2C²f²))·Σ_jk (Σ_i h_ik ∂_j ξ_i + Σ_i h_ji ∂_k ξ_i) w_j w_k,
   &nbsp; the last step because the two sums in the bracket give the same total over j and k when h is symmetric. Added: &nbsp; d(ξ·p)/ds at T = −(E/f)·ξ(f) + (E/(2C²f²))·Σ_jk (£_ξ h)_jk w_j w_k, &nbsp; the rate G6 for every ξ (stated alone in [`path_constant_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L226); here the Lean takes the same sum directly, as a combination of G10 with the factor −E/f and of the nine components of G11 with the factors (E/(2C²f²)) w_j w_k).
5. *Step 4:* f(z) ≠ 0 (G1) and C ≠ 0, so both factors are finite; G10 makes the first term zero and G11 every term of the second. So &nbsp; d(ξ·p)/ds = 0 at T.

**Result.** Under G1 and G7 to G12: &nbsp; d/ds [Σ_i ξ_i(x(s)) p_i(s)] = 0 at s = T, with p_i(s) = (E/(C²f(x(s))²))·Σ_j h_ij(x(s)) v_j(s). ∎

**What it means.** Wherever the flow of a vector field leaves the clock rate and the rulers unchanged at the carrier's place, the carrier's momentum along that field does not change at that moment, on every path on which law (F) holds: for every arrangement of the class, every carrier, body or light. With E = f·H (A3.2) and v = f·v_own (v_own the velocity on the clock of the observer on a platform at the carrier's place), ξ·p = h(ξ, P) with P = H·v_own/C², the momentum that observer reads (`ROUND_STAR.md` 3.3, Step 5: A3.2, and P from special relativity at a place, IMPORT, reduced). That reading is not a conjunct of the statement.

**The premise of general relativity this touches.** That free bodies and light follow the straightest paths of the metric as a postulate, and with it that a constant of a free path comes from a symmetry of that metric (Document 6, E6). Here no straightest path and no constant of a path is postulated: law (F) is a hypothesis with the labels of G12, [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) (i) makes its paths the straightest paths of −C²f²dT² + h ([the physics proof](./FieldEquations.md#free_path)), and the constant is mathematics on law (F). The burden is on the premise that free motion needs a law of its own (`ROUND_STAR.md` section 8 (b)). Where the straightest paths of a metric and the paths of law (F) are the same functions, that agreement is not a result.

**The observation that could decide.** The Lean file names none for the constant itself. For the premise the burden is on, the derivation names (`ROUND_STAR.md` section 8 (b), from `doc6\derive\PATHS_DERIVATION.md` section 9): the holding force on a container whose contents move or hold light, (μ_w + H/C²)·a; and the turning of carriers of every speed across the holding acceleration, with curvature (e²/(e² − f²))·|∇⊥ ln f| on the rulers, set against their energy factor.

**What it does not show.** As the Lean file states it:
- The value of ξ·p the same at every moment of the path: this statement gives the derivative at the moment T, with the hypotheses at the place x(T) only. The statement "the same at every point" of `ROUND_STAR.md` 3.2 is [`path_constant_on_interval`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L192), below.
- The reading ξ·p = h(ξ, P), with P the momentum the observer on a platform reads: a reading, not a conjunct.
- Law (F) itself: it is the hypothesis G12, with its labels, and is not proved here.

**How to calculate with it.**

```
INPUT  f, h        the clock rate and the rulers on an open set V (three continuous derivatives,
                   f > 0, h symmetric positive definite)
       xi          a vector field of the places
       x(s), v(s)  a path with law (F), its velocity on A's time; E the carrier's energy in A's units

at the carrier's place z = x(T), with w = v(T):
xi(f)          := sum_l xi_l d_l f
(Lie_xi h)_jk  := sum_l xi_l d_l h_jk + sum_i h_ik d_j xi_i + sum_i h_ji d_k xi_i
p_i            := E / (C^2 f(z)^2) * sum_j h_ij(z) w_j
rate of xi.p   := -(E/f) xi(f) + E / (2 C^2 f^2) * sum_jk (Lie_xi h)_jk w_j w_k
if xi(f) = 0 and every (Lie_xi h)_jk = 0 at z:   rate of xi.p = 0 at T
```

---

## `path_constant_on_interval`

Lean proof: [line 192](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L192)

**What it proves.** For every clock rate and every rulers of the class on V, every vector field ξ, every path x with the velocity v on an interval of moments [a, b] every place of which lies in V, and every carrier energy E: if at every moment s of [a, b] the path has its velocity, ξ is differentiable at x(s), ξ(f) = 0 and (£_ξ h)_jk = 0 for every j and k at x(s), and law (F) holds at s, then ξ·p has the same value at every moment of [a, b] as at a.

**Which theorem it extends, and how.** [`path_constant_of_symmetry`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L131) gives the derivative zero at one moment, with the hypotheses at the carrier's place at that moment. This theorem asks those hypotheses at every moment of [a, b] and gives the statement of `ROUND_STAR.md` 3.2, "the same at every point of every free path", which the pointwise form does not carry (`CHECK-ROUND.md`, C1; the checker's draft, kept verbatim). The rest is mathematics: a function with derivative zero on an interval is constant there. Nothing of the pointwise theorem is weakened.

**What is under test.** As in the section above: none of Einstein's objects.

**Symbols.** As in the section above; [a, b], an interval of moments on A's time, with every place x(s) of it in V.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | C ≠ 0; V open; f > 0 and h symmetric positive definite on V, each with three continuous derivatives | `D` | the class (mathematics) |
| G2 | x(s) lies in V for every s in [a, b] | `hxV` | mathematics |
| G3 | x has the velocity v(s) at every s in [a, b] | `hx` | mathematics |
| G4 | each ξ_i is differentiable at x(s), for every s in [a, b] | `hξd` | the class of ξ (mathematics) |
| G5 | ξ(f) = 0 at x(s), for every s in [a, b] | `hξf` | the class of ξ (HYPOTHESIS) |
| G6 | (£_ξ h)_jk = 0 at x(s) for every j, k and every s in [a, b] | `hξh` | the class of ξ (HYPOTHESIS) |
| G7 | Law (F) at every s in [a, b] | `hF` | DERIVED, with the labels of G12 of the section above |

The derivatives at a and at b are two-sided: a path given on a wider interval of moments meets them, and a path that begins at a or ends at b meets them on every closed interval inside (a, b). The clock rate, the rulers, ξ, the path, the interval and E are any. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. At every s in [a, b], [`path_constant_of_symmetry`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L131) with G1 to G7 at s: ξ·p has derivative zero at s.
2. A function with a derivative at every point of [a, b] is continuous on [a, b].
3. Continuous on [a, b] with right derivative zero at every point of [a, b): constant (Mathlib's `constant_of_has_deriv_right_zero`). So ξ·p(s) = ξ·p(a) for every s in [a, b].

**Result.** Under G1 to G7: &nbsp; Σ_i ξ_i(x(s)) p_i(s) = Σ_i ξ_i(x(a)) p_i(a) &nbsp; for every s in [a, b]. ∎

**What it means.** Along every path that stays in V on an interval of moments with law (F), and on which the flow of ξ leaves the clock rate and the rulers unchanged at every place it passes, the carrier's momentum along ξ is the same at every moment: a constant of the path, for bodies and light alike.

**The premise of general relativity this touches.** As in the section above: the straightest paths, and the constants of a path, taken as a postulate (Document 6, E6); here the constant is mathematics on law (F). The burden is on the premise that free motion needs a law of its own.

**The observation that could decide.** As in the section above (`ROUND_STAR.md` section 8 (b)).

**How to calculate with it.**

```
INPUT  as for path_constant_of_symmetry, at every moment s of [a, b]
J := sum_i xi_i(x(a)) p_i(a)          # the value at the start
for every s in [a, b]:  sum_i xi_i(x(s)) p_i(s) = J
```

---

## `path_constant_rate`

Lean proof: [line 226](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L226)

**What it proves.** For every clock rate and every rulers of the class on V, every vector field ξ differentiable at the carrier's place, every path, every moment T and every carrier energy E, with law (F) at T: ξ·p has at T the derivative &nbsp; −(E/f)·ξ(f) + (E/(2C²f²))·Σ_jk (£_ξ h)_jk v_j v_k, &nbsp; everything taken at the place x(T) with the velocity v(T). No hypothesis on ξ beyond its derivative at the place. It is GO-1's Steps 2 and 3, the identity on which the converse and the form for light rest (`CHECK-ROUND.md` cr1 (a), C3).

**What is under test.** As in the first section: none of Einstein's objects.

**Symbols.** As in the first section; the rate is the definition [`pathRate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L102) at the place x(T) with the velocity v(T).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | the class of a still arrangement on V | `D` | the class (mathematics) |
| G2 | p, F, ξ(f), £_ξ h and the rate, as G2 to G6 of the first section | [`carrierMomentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L791), [`lawForce`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L798), [`symClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L89), [`lieRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L94), [`pathRate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L102) | DEFINITION |
| G3 | x(T) lies in V | `hxV` | mathematics |
| G4 | x has the velocity v(T) at T | `hx` | mathematics |
| G5 | each ξ_i is differentiable at x(T) | `hξd` | mathematics |
| G6 | Law (F) at T | `hF` | DERIVED, with the labels of G12 of the first section |

Every clock rate and rulers of the class, every ξ with a derivative at the place, every path, every moment, every E. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.** Steps 1 to 4 of the first section, which use no hypothesis on ξ beyond G5:

1. By G6, p_i has at T the derivative F_i(z, w).
2. By G5 and G4, ξ_i(x(s)) has at T the derivative Σ_l w_l ∂_l ξ_i(z) ([`fderiv_eq_sum_pdS`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CurvatureAlongPaths.lean#L111)).
3. The derivative of the product, summed over i: Σ_i ξ_i F_i + Σ_i (Σ_l w_l ∂_l ξ_i) p_i.
4. With h and its derivatives symmetric (G1), this sum is −(E/f)·ξ(f) + (E/(2C²f²))·Σ_jk (£_ξ h)_jk w_j w_k (the identity of step 4 of the first section; f ≠ 0 on V and C ≠ 0 let the fractions be cleared).

**Result.** Under G1 and G3 to G6: &nbsp; d/ds [Σ_i ξ_i(x(s)) p_i(s)] at s = T equals &nbsp; −(E/f(x(T)))·ξ(f)(x(T)) + (E/(2C²f(x(T))²))·Σ_jk (£_ξ h)_jk(x(T)) v_j(T) v_k(T). ∎

**What it means.** The rate of the carrier's momentum along any vector field, on any path with law (F), has two parts: one from the change of the clock rate along the field, the same for every velocity, and one from the change of the rulers along it, a quadratic form in the velocity. So the rate depends only on the place and the velocity, never on the rest of the path: that is what lets the converse below be read along free paths.

**The premise of general relativity this touches.** As in the first section (Document 6, E6). The burden is on the premise that free motion needs a law of its own.

**The observation that could decide.** As in the first section (`ROUND_STAR.md` section 8 (b)).

**What it does not show.** Anything about a path on an interval of moments: the statement is at the moment T.

**How to calculate with it.**

```
INPUT  f, h on V; xi with a derivative at z = x(T); the velocity w = v(T); E
rate := -(E / f(z)) * xi(f)(z) + E / (2 C^2 f(z)^2) * sum_jk (Lie_xi h)_jk(z) w_j w_k
# the derivative of xi.p at T, for every path with law (F) through z with the velocity w
```

---

## `path_constant_light`

Lean proof: [line 271](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L271)

**What it proves.** For light alone, the two hypotheses on ξ can be replaced by one. For every clock rate and every rulers of the class, every vector field ξ differentiable at the place whose flow leaves h/f² unchanged there, (£_ξ h)_jk = (2ξ(f)/f)·h_jk for every j and k (ξ(f) itself need not be zero), every path whose velocity is that of light on the rulers there, h(v, v) = C²f², and law (F) at T: ξ·p has derivative zero at T. This is the symmetry of the rulers scaled by 1/f², of which Document 6, 3.5 (iii) says that a ray is a straightest path (`CHECK-ROUND.md` cr1 (d), (f), C3).

**What is under test.** As in the first section: none of Einstein's objects.

**Symbols.** As in the first section; h(v, v) = Σ_ij v_i h_ij v_j ([`rulerForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L814)).

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | the class of a still arrangement on V | `D` | the class (mathematics) |
| G2 | x(T) in V; x has the velocity v(T) at T; each ξ_i differentiable at x(T) | `hxV`, `hx`, `hξd` | mathematics |
| G3 | (£_ξ h)_jk = (2ξ(f)/f)·h_jk at x(T), for every j and k: the flow of ξ leaves h/f² unchanged there | `hξh` | the class of ξ (HYPOTHESIS) |
| G4 | h(v(T), v(T)) = C²f(x(T))²: light at C on the clock and rulers of the observer on a platform at its place | `hnull` | SA-6 (DEFINITION) |
| G5 | Law (F) at T | `hF` | DERIVED, with the labels of G12 of the first section |

Every clock rate and rulers of the class, every such ξ, every ray. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. [`path_constant_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L226) with G1, G2 and G5: the derivative of ξ·p at T is −(E/f)·ξ(f) + (E/(2C²f²))·Σ_jk (£_ξ h)_jk v_j v_k.
2. G3: Σ_jk (£_ξ h)_jk v_j v_k = (2ξ(f)/f)·Σ_jk h_jk v_j v_k = (2ξ(f)/f)·h(v, v).
3. G4: h(v, v) = C²f², so the second term is (E/(2C²f²))·(2ξ(f)/f)·C²f² = (E/f)·ξ(f).
4. The two terms cancel: −(E/f)·ξ(f) + (E/f)·ξ(f) = 0.

**Result.** Under G1 to G5: &nbsp; d/ds [Σ_i ξ_i(x(s)) p_i(s)] = 0 at s = T. ∎

**What it means.** For light the constant of a path needs less: only that the flow of ξ leave the rulers scaled by 1/f² unchanged. A flow that changes the clock rate and the rulers together, in that proportion, still gives every ray a constant along ξ.

**The premise of general relativity this touches.** As in the first section: the straightest paths, and the constants of a path, taken as a postulate (Document 6, E6); here they are mathematics on law (F). The burden is on the premise that free motion needs a law of its own.

**The observation that could decide.** As in the first section (`ROUND_STAR.md` section 8 (b)).

**What it does not show.** A body (h(v, v) < C²f²) does not keep ξ·p under this hypothesis alone (the check's cr1 (f), case 4): step 3 needs the velocity of light. The statement is at the moment T; the form on an interval is the next section.

**How to calculate with it.**

```
INPUT  f, h on V; xi with (Lie_xi h)_jk = (2 xi(f)/f) h_jk at z; a ray, h(w, w) = C^2 f(z)^2
second term := E / (2 C^2 f^2) * (2 xi(f)/f) * h(w, w) = (E/f) xi(f)
rate        := -(E/f) xi(f) + (E/f) xi(f) = 0
```

---

## `path_constant_light_on_interval`

Lean proof: [line 302](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L302)

**What it proves.** Along a path on [a, b], every place of which lies in V, with the velocity of light on the rulers (h(v, v) = C²f²), law (F) and the symmetry of h/f² ((£_ξ h)_jk = (2ξ(f)/f)·h_jk) at every moment: ξ·p has the same value at every moment of [a, b] as at a.

**Which theorem it extends, and how.** [`path_constant_light`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L271) gives the derivative zero at one moment; this theorem asks its hypotheses at every moment of [a, b] and gives the value at every moment (`CHECK-ROUND.md`, C1 with C3). The step is mathematics on `path_constant_light`, as [`path_constant_on_interval`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L192) is on the first section. Nothing is weakened.

**What is under test.** As in the first section: none of Einstein's objects.

**Symbols.** As in the sections above.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | the class of a still arrangement on V | `D` | the class (mathematics) |
| G2 | for every s in [a, b]: x(s) in V; the velocity v(s); each ξ_i differentiable at x(s) | `hxV`, `hx`, `hξd` | mathematics |
| G3 | (£_ξ h)_jk = (2ξ(f)/f)·h_jk at x(s), for every j, k and every s in [a, b] | `hξh` | the class of ξ (HYPOTHESIS) |
| G4 | h(v(s), v(s)) = C²f(x(s))² for every s in [a, b] | `hnull` | SA-6 (DEFINITION) |
| G5 | Law (F) at every s in [a, b] | `hF` | DERIVED, with the labels of G12 of the first section |

The derivatives at a and b are two-sided, as in `path_constant_on_interval`. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. At every s in [a, b], [`path_constant_light`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L271) with G1 to G5 at s: derivative zero at s.
2. So ξ·p is continuous on [a, b] with right derivative zero on [a, b): constant (Mathlib's `constant_of_has_deriv_right_zero`).

**Result.** Under G1 to G5: &nbsp; Σ_i ξ_i(x(s)) p_i(s) = Σ_i ξ_i(x(a)) p_i(a) &nbsp; for every s in [a, b]. ∎

**What it means.** Every ray with law (F) on which the flow of ξ leaves h/f² unchanged keeps its momentum along ξ at every moment.

**The premise of general relativity this touches.** As in the first section (Document 6, E6).

**The observation that could decide.** As in the first section (`ROUND_STAR.md` section 8 (b)).

**How to calculate with it.**

```
INPUT  as for path_constant_light, at every moment s of [a, b]
J := sum_i xi_i(x(a)) p_i(a);    for every s in [a, b]:  sum_i xi_i(x(s)) p_i(s) = J
```

---

## `path_constant_converse`

Lean proof: [line 444](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L444)

**What it proves.** The two hypotheses of [`path_constant_of_symmetry`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L131) are not only enough but needed, wherever ξ·p is kept by the paths of an open set of velocities. For every clock rate and every rulers of the class, every place z of V, every moment T, every carrier energy E ≠ 0, every vector field ξ differentiable at z and every nonempty open set W of velocities: if ξ·p has derivative zero at T along every path through z at T with its velocity in W, a derivative of the velocity, and law (F) at T, then ξ(f) = 0 and (£_ξ h)_jk = 0 for every j and k at z (`CHECK-ROUND.md` cr1 (c), C3).

**What is under test.** As in the first section: none of Einstein's objects.

**Symbols.** As in the first section; W, a set of velocities (vectors of the labels), open and not empty.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | the class of a still arrangement on V | `D` | the class (mathematics) |
| G2 | E ≠ 0 | `hE` | the class (every carrier: [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) (i) asks it) |
| G3 | z lies in V; each ξ_i is differentiable at z | `hz`, `hξd` | mathematics |
| G4 | W is open and not empty | `hW`, `hWne` | mathematics |
| G5 | for every path x, v with x(T) = z, v(T) in W, the velocity v(T) at T, a derivative of v at T and law (F) at T: ξ·p has derivative zero at T | `hzero` | HYPOTHESIS (the constant kept by those paths); law (F) as G12 of the first section; the paths it ranges over are built by [`law_path_through`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L389) from [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) (i) |

Every clock rate and rulers of the class, every place, every ξ, every nonempty open set of velocities. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. *A path with law (F) through z with every velocity* ([`law_path_through`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L389)): for every w, take acc = the straightest-path acceleration at (z, w) ([`straightestAcc`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L806)) and x(s) = z + (s − T)w + ((s − T)²/2)·acc, v(s) = w + (s − T)·acc. Then x(T) = z, v(T) = w, x has the velocity v(T) at T, v has the derivative acc at T, and by [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) (i) (E ≠ 0, G2) law (F) holds at T.
2. *The rate is zero on W:* for w in W, [`path_constant_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L226) on that path gives the derivative of ξ·p at T as the rate at (z, w); G5 gives zero; a derivative is unique. So, for every w in W, &nbsp; a + Σ_jk M_jk w_j w_k = 0, &nbsp; with a = −(E/f(z))·ξ(f)(z) and M_jk = (E/(2C²f(z)²))·(£_ξ h)_jk(z).
3. *A quadratic function zero on an open set* ([`quadratic_zero_of_zero_on_open`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L338)): take w₀ in W (G4) and, for any vector u, a t > 0 so small that w₀ + t·u and w₀ − t·u lie in W. Half the sum of the values there, less the value at w₀, is t²·Σ_jk M_jk u_j u_k = 0. So Σ_jk M_jk u_j u_k = 0 for every u; with u the label direction e_j, M_jj = 0; with u = e_j + e_k, M_jk + M_kj = 0; and then the value at w₀ gives a = 0.
4. *The clock rate:* E ≠ 0 and f(z) ≠ 0, so −E/f(z) ≠ 0, and a = 0 gives ξ(f)(z) = 0.
5. *The rulers:* (£_ξ h)_jk = (£_ξ h)_kj at every place of V, from the symmetry of h and of its derivatives ([`lieRulers_symm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L327)), so M_jk + M_kj = 2·(E/(2C²f²))·(£_ξ h)_jk = 0, and E/(2C²f²) ≠ 0 gives (£_ξ h)_jk(z) = 0, for every j and k.

**Result.** Under G1 to G5: &nbsp; ξ(f)(z) = 0 &nbsp; and &nbsp; (£_ξ h)_jk(z) = 0 for every j and k. ∎

**What it means.** A vector field along which the carrier's momentum is kept, at a place, by every carrier whose velocity runs over an open set, leaves the clock rate and the rulers unchanged there. With the first section: the constant of a free path along ξ, for all velocities near a given one, is exactly the symmetry of the clock rate and the rulers along ξ.

**The premise of general relativity this touches.** As in the first section: the straightest paths, and the constants of a path, taken as a postulate (Document 6, E6); here both directions are mathematics on law (F). The burden is on the premise that free motion needs a law of its own.

**The observation that could decide.** As in the first section (`ROUND_STAR.md` section 8 (b)).

**What it does not show.** As the Lean file states it: the paths that G5 ranges over have law (F) at the moment T, not necessarily on an interval of moments. Since the rate of ξ·p at T depends only on the place and the velocity (`path_constant_rate`), asking it of them is the same as asking it of one such path for each velocity. To read G5 as "ξ·p keeps its value along every free path through z with its velocity in W" needs a free path through z with each velocity of W; that reading is [`path_constant_converse_free`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L608), below.

**How to calculate with it.**

```
INPUT  f, h on V; a place z; xi with a derivative at z; E not zero; an open set W of velocities
for w in W:  rate(z, w) = -(E/f) xi(f) + E / (2 C^2 f^2) * sum_jk (Lie_xi h)_jk w_j w_k
if rate(z, w) = 0 for every w in W:
    xi(f)(z) = 0  and  (Lie_xi h)_jk(z) = 0 for every j, k
```

---

## `path_constant_converse_free`

Lean proof: [line 608](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L608)

**What it proves.** The converse, with its hypothesis asked of free paths only. For every clock rate and every rulers of the class, every place z of V, every moment T, every carrier energy E ≠ 0, every vector field ξ differentiable at z and every nonempty open set W of velocities: if ξ·p has derivative zero at T along every free path through z at T with its velocity in W (a path with law (F) at every moment of an open interval of moments around T, every place of it in V), then ξ(f) = 0 and (£_ξ h)_jk = 0 for every j and k at z (`CHECK-ROUND.md` cr1 (c), C3; REV-14, R14-25).

**Which theorem it extends, and how.** [`path_constant_converse`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L444) asks its hypothesis of every path with law (F) at the one moment T. This theorem asks it of fewer paths, the free paths only, and gives the same conclusion: so it is the converse read along every free path. Nothing of the converse is weakened.

**What is under test.** As in the first section: none of Einstein's objects.

**Symbols.** As in the section above; a free path through z at T: x, v and ε > 0 with x(T) = z, and, at every s in (T − ε, T + ε), x(s) in V, the velocity v(s), a derivative of v, and law (F) at s.

**Given.**

| | Statement | In the Lean | Label |
|---|---|---|---|
| G1 | the class of a still arrangement on V | `D` | the class (mathematics) |
| G2 | E ≠ 0 | `hE` | the class (`free_path` (i) asks it) |
| G3 | z lies in V; each ξ_i is differentiable at z | `hz`, `hξd` | mathematics |
| G4 | W is open and not empty | `hW`, `hWne` | mathematics |
| G5 | for every free path through z at T with v(T) in W: ξ·p has derivative zero at T | `hzero` | HYPOTHESIS (the constant kept by the free paths); law (F) as G12 of the first section |

Every clock rate and rulers of the class, every place, every ξ, every nonempty open set of velocities. No hypothesis names a body, a centre, a number of bodies, a chosen clock, a power or a region named by L; there is no difference between inside and outside L. No statement of general relativity is a hypothesis.

**Derivation.**

1. It is enough to give the hypothesis of [`path_constant_converse`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L444): take any path x, v with x(T) = z, v(T) in W, its velocity, a derivative of v at T, and law (F) at T. By [`path_constant_rate`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L226) its ξ·p has at T the derivative rate(z, v(T)).
2. *A free path through z with the same velocity* ([`free_path_through`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L549)): the straightest-path equation, x′ = v, v′ = the straightest-path acceleration of −C²f²dT² + h, has a right side with continuous derivatives at every (z, w) with z in V ([`straightestAcc_contDiffAt`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L510): the Christoffel symbols of a metric of the class have continuous derivatives, `IsC3MetricOn.chr_C1` with `StillArrangement.metricClass`; [`contDiff_vecCons`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L499)), and that acceleration does not depend on the moment ([`straightestAcc_moment`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L492), from [`christoffel_static`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L380)). The Picard–Lindelöf theorem (Mathlib's `ContDiffAt.exists_forall_mem_closedBall_exists_eq_forall_mem_Ioo_hasDerivAt₀`) gives a solution x′, v′ on an open interval of moments around T with x′(T) = z and v′(T) = v(T); shrunk so that its places stay in the open set V, it has law (F) at every moment by [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) (i) (E ≠ 0). So it is a free path through z.
3. On that free path, `path_constant_rate` gives the derivative rate(z, v(T)) at T, and G5 gives zero: rate(z, v(T)) = 0.
4. So the path of step 1 has derivative rate(z, v(T)) = 0 at T: the hypothesis of `path_constant_converse` holds, and it gives ξ(f)(z) = 0 and (£_ξ h)_jk(z) = 0.

**Result.** Under G1 to G5: &nbsp; ξ(f)(z) = 0 &nbsp; and &nbsp; (£_ξ h)_jk(z) = 0 for every j and k. ∎

**What it means.** If the carrier's momentum along ξ is kept by every free carrier through a place, for all velocities near a given one, then the flow of ξ leaves the clock rate and the rulers unchanged there. Together with `path_constant_on_interval`: along free paths, the constants of a path and the symmetries of the clock rate and the rulers are the same thing.

**The premise of general relativity this touches.** As in the first section: the straightest paths, and the constants of a path, taken as a postulate (Document 6, E6); here they are mathematics on law (F). The burden is on the premise that free motion needs a law of its own.

**The observation that could decide.** As in the first section (`ROUND_STAR.md` section 8 (b)).

**How to calculate with it.**

```
INPUT  f, h on V; a place z; xi with a derivative at z; E not zero; an open set W of velocities
if xi.p is kept at T by every free path through z with velocity in W:
    xi(f)(z) = 0  and  (Lie_xi h)_jk(z) = 0 for every j, k
```
