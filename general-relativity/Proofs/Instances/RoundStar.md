# Physics proofs for `RoundStar.lean`, an instance of the general results of [`FieldEquations.lean`](../General/FieldEquations.md), [`PathConstant.lean`](../General/PathConstant.md), [`CausalBoundary.lean`](../General/CausalBoundary.md) and [`Scale.lean`](../General/Scale.md)

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/Instances/RoundStar.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean)

One section per Lean proof, under the Lean proof's own name.

---

## `roundStar_free_path`

The author (3 December 2026): "They just are. Time symmetry I suppose. My gut feeling is that our definition of conservation laws it too narrow and needs to include this case."

Lean proof: [line 734](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L734)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** One round arrangement every part of which is still and nothing turns, at the places outside its content (`doc7\derive\ROUND_STAR.md`, sections 1 and 4; checked in `reviews\CHECK-ROUND.md`). Its data, each a DEFINITION of the case: the clock rate f = √(1 − L/s) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L65)), with s = √(Σ_j x_j²) the area radius ([`gridRadius`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L61)) and L = 2G𝓜/C², 𝓜 the complete amount (A3.1); the rulers h = 1 + (1/f² − 1)·n nᵀ, n = x/s ([`roundRods`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L70)); the places outside the content, s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L76)), with 0 < L ≤ R so that the clock rate is positive at every place of that open set. L ≤ R is a condition on the clock rate of the case, not a region: there is no difference between inside and outside L. That f = √(1 − L/s) is the clock rate of the case is `ROUND_STAR.md` 4.2 (the clock step and law (T) on every ball, a physics proof); its uniqueness for the given amounts inside the spheres has no general Lean statement yet (LO-14), so it enters as the case's datum. That h are the rulers outside the content is DERIVED, not a datum: [`roundStar_joined_rods`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L992) (ii), below.
>
> **Instance of** `free_path` (`Proofs/General/FieldEquations.lean`): Lean [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007); [the physics proof](../General/FieldEquations.md#free_path). General derivation: Document 6, 3.5 (ii) (`doc6\derive\PATHS_DERIVATION.md`). The case's derivation: `ROUND_STAR.md` 4.6 (a). The general theorem is GENERAL (its docstring, G3); this theorem applies it to the case and proves no physical step.
>
> **What it proves.** Outside the content of the round still star, for every C ≠ 0, every path x with the velocity v on A's time, every moment T, every acceleration acc = v′(T) and every carrier energy E ≠ 0 in A's units, with x(T) outside the content: (i) the carrier's momentum p = (E/(C²f²))·h·v changes at T as law (F) gives exactly when acc is the straightest-path acceleration of −C²(1 − L/s)dT² + h at (x(T), v(T)); (ii) on a straightest path, h(v, v) − C²f² has at T the derivative 4·(Σ_l v_l ∂_l f/f)·(h(v, v) − C²f²), and where h(v, v) < C²f², the energy factor f²/√(f² − h(v, v)/C²) has derivative zero at T.
>
> **What is under test.** None of Einstein's objects (the module text: "Which of Einstein's objects it tests: none."): not his test, not his one fixed number, not a solution of his equations. It bears on the premise named below.
>
> **Symbols.** x, v, T, acc, E as above; f = √(1 − L/s), h, s as in the case; p ([`carrierMomentum`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L791)), the right side of law (F) ([`lawForce`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L798)), the straightest-path acceleration ([`straightestAcc`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L806)) and h(v, v) ([`rulerForm`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L814)) as the general file defines them.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0 | `hC` | mathematics |
> | G2 | 0 < L, with L = 2G𝓜/C² | `hL` | DEFINITION of the case |
> | G3 | L ≤ R: the case's clock rate positive at every place outside the content | `hLR` | DEFINITION of the case, a condition on the clock rate; there is no difference between inside and outside L |
> | G4 | E ≠ 0 | `hE` | mathematics (every carrier: a body of any rest amount, or light) |
> | G5 | x(T) lies outside the content; x has the velocity v(T) at T; v has the derivative acc at T | `hxV`, `hx`, `hv` | mathematics (the path) |
> | G6 | The case's functions f, h, s and the open set s > R | `roundClock`, `roundRods`, `gridRadius`, `outsideContent` | DEFINITION of the case |
> | — | Law (F) | one side of the equivalence (i), not a hypothesis | its labels, those of `free_path`: R (HINT; the author's words above), special relativity at a place (IMPORT, reduced), the force on a body the same whatever else acts on it (UNTRACED); its part even in the velocity DERIVED from A3.1, A3.2 and A3.4 (PATHS_DERIVATION Steps 1 to 3) |
>
> The hypothesis of `free_path` discharged here: `D`, the class `StillArrangement` with the case's clock rate, rulers and open set. The path, the moment and the carrier energy are any. No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The class.* [`StillArrangement`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Curvature.lean#L428) asks C ≠ 0, an open set V, f > 0 and h symmetric positive definite on V, both with three continuous derivatives there. Met by the case because (calculus on the case's own functions, [`roundStar_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L163)): the set s > R is open, s being continuous ([`outsideContent_isOpen`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L86)); at its places s > R ≥ L > 0, so 1 − L/s > 0 ([`one_sub_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L111)) and f > 0 ([`roundClock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L117)), with every derivative continuous ([`roundClock_contDiffOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L127)); each h_jk = δ_jk + (1/f² − 1)·x_j x_k/s² has every derivative continuous ([`roundRods_contDiffOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L133)); and h is 1 plus the non-negative number 1/f² − 1 times n nᵀ, so symmetric positive definite ([`roundRods_posDef`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L154)).
> 2. *The paths.* [`free_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1007) ([the physics proof](../General/FieldEquations.md#free_path)), with its hypotheses met by the case because of step 1 and G4, G5, gives its conjuncts (i) and (ii) with f = √(1 − L/s) and h the case's rulers. Nothing else is used.
>
> **Result.** Under G1 to G6, at the moment T: &nbsp; (law (F) at T ⟺ acc = the straightest-path acceleration of −C²(1 − L/s)dT² + h at (x(T), v(T))), and, if acc is that acceleration: h(v, v) − C²f² has at T the derivative 4·(Σ_l v_l(T) ∂_l f(x(T))/f(x(T)))·(h(v, v) − C²f²), and, where h(v, v) < C²f² at T, f²/√(f² − h(v, v)/C²) has derivative zero at T. ∎
>
> **What it means.** Outside the content of the round still star, the paths on which law (F) holds are exactly the straightest paths of −C²(1 − L/s)dT² + h, for bodies and light. Integrated along a straightest path (the general theorem's reading, not a statement here), a ray stays a ray, a body stays below C, and its energy factor γf is kept.
>
> **The premise of general relativity this touches.** The paths of free bodies and light as a postulate (Document 6, E6; `ROUND_STAR.md` section 8 (b)). Here the paths follow from law (F), with its labels, through the general theorem; no straightest path is postulated. Outside the content the clock rate and the rulers of the case are the functions of Schwarzschild's line element (14), so these paths are the textbook's paths (`ROUND_STAR.md` 7.3): that agreement is not a result. The burden is on the premise that the motion of free bodies and light needs a law of its own.
>
> **The observation that could decide.** As `ROUND_STAR.md` section 8 (b) names it (from PATHS_DERIVATION section 9): the holding force on a container whose contents move or hold light, (μ_w + H/C²)·a; and the turning of carriers of every speed across the holding acceleration, with curvature (e²/(e² − f²))·|∇⊥ ln f| on the rulers, set against their energy factor. For the light of the NICER calculation the paths agree: the pulse profile cannot decide.
>
> **What it does not show.** As the Lean file states it: the case inside its content (the rulers there wait on GO-2, the Lean of the step's point amount and of the rulers in a grid, not written); the statement along a whole path (it is at the moment T; integrated along the path, not a statement here); that f = √(1 − L/s) is the only clock rate for the given amounts (LO-14).
>
> **How to calculate with it.**
>
> ```
> INPUT  L = 2 G M / C^2   (A's own length for the complete amount, A's units)
>        R                 the content's outer area radius, with L <= R
>        a path x(T) outside the content, its velocity v and acceleration acc at T; E not zero
> s(x)  := sqrt(sum_j x_j^2)                          # the area radius
> f(x)  := sqrt(1 - L / s)                            # the clock rate
> h(x)  := 1 + (1/f^2 - 1) n n^T,   n = x / s         # the rulers
> law (F) at T   exactly when   acc = straightestAcc of  -C^2 (1 - L/s) dT^2 + h  at (x(T), v(T))
> ```

---

## `roundStar_light_path`

The author (3 December 2026): "They just are. Time symmetry I suppose. My gut feeling is that our definition of conservation laws it too narrow and needs to include this case."

Lean proof: [line 762](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L762)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement that does not turn, outside its content; f = √(1 − L/s) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L65)), h = 1 + (1/f² − 1)·n nᵀ ([`roundRods`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L70)), the places s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L76)), 0 < L ≤ R (a condition on the clock rate; there is no difference between inside and outside L).
>
> **Instance of** `light_path` (`Proofs/General/FieldEquations.lean`): Lean [`light_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1111); [the physics proof](../General/FieldEquations.md#light_path). General derivation: Document 6, 3.5 (ii), (iii) (`doc6\derive\PATHS_DERIVATION.md`). The case's derivation: `ROUND_STAR.md` 4.6 (a).
>
> **What it proves.** Outside the content, for every path of light (h(v, v) = C²f² at T) with the conditions of the first section: law (F) at T holds exactly when the ray is a straightest path of −C²(1 − L/s)dT² + h, and on such a path h(v, v) − C²f² has derivative zero at T: a null straightest path.
>
> **What is under test.** None of Einstein's objects (the module text).
>
> **Symbols.** As in the first section.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0; 0 < L; L ≤ R | `hC`, `hL`, `hLR` | mathematics; DEFINITION of the case; DEFINITION of the case, a condition on the clock rate (there is no difference between inside and outside L) |
> | G2 | E ≠ 0; x(T) outside the content; the velocity v(T); the acceleration acc | `hE`, `hxV`, `hx`, `hv` | mathematics |
> | G3 | h(v(T), v(T)) = C²f(x(T))²: light at C on the clock and rulers of the observer on a platform at its place | `hnull` | SA-6 (DEFINITION) |
> | — | Law (F) | one side of the equivalence | the labels of `free_path` (as in the first section) |
>
> The hypothesis of `light_path` discharged here: `D`, the class. The ray, the moment and E are any. No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The class:* met by the case as in step 1 of the first section ([`roundStar_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L163), calculus).
> 2. [`light_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L1111) ([the physics proof](../General/FieldEquations.md#light_path)), with the class, G2 and G3, gives its two conjuncts for the case.
>
> **Result.** Under G1 to G3: &nbsp; (law (F) at T ⟺ acc = the straightest-path acceleration of −C²(1 − L/s)dT² + h at (x(T), v(T))), and, if it is: h(v, v) − C²f² has derivative zero at T. ∎
>
> **What it means.** Outside the content, the rays with law (F) are the null straightest paths of −C²(1 − L/s)dT² + h. Integrated along the ray (not a statement here), the ray stays at the speed C of each observer on a platform.
>
> **The premise of general relativity this touches.** As in the first section: the paths of light as a postulate (Document 6, E6). The burden is on the premise that free motion needs a law of its own.
>
> **The observation that could decide.** As in the first section (`ROUND_STAR.md` section 8 (b)); for the light of the NICER calculation the paths agree, and the pulse profile cannot decide.
>
> **What it does not show.** The ray along its whole path (the statement is at T); the inside of the content; the constant of a light path read as b = s·sin α/f (the module text: the substitution h(ξ, P) = s·|P|·sin α at a place, mathematics on the case, not stated here).
>
> **How to calculate with it.**
>
> ```
> INPUT  as in roundStar_free_path, and a ray: h(v, v) = C^2 f^2 at T
> law (F) at T   exactly when   the ray is a null straightest path of  -C^2 (1 - L/s) dT^2 + h
> on it:  d/dT [ h(v, v) - C^2 f^2 ] = 0  at T
> ```

---

## `roundStar_turn_constant`

The author (3 December 2026): "They just are. Time symmetry I suppose. My gut feeling is that our definition of conservation laws it too narrow and needs to include this case."

Lean proof: [line 794](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L794)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement that does not turn, outside its content; f = √(1 − L/s), h = 1 + (1/f² − 1)·n nᵀ, the places s > R, 0 < L ≤ R (a condition on the clock rate; there is no difference between inside and outside L). The vector field: for every axis ω, ξ(y) = ω × y, the turn about the axis ω through the centre; the three turns e_a × y of the derivation are the instances ω = e_a.
>
> **Instance of** `path_constant_of_symmetry` and `path_constant_on_interval` (`Proofs/General/PathConstant.lean`): Lean [`path_constant_of_symmetry`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L131), [`path_constant_on_interval`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L192); the physics proofs [`path_constant_of_symmetry`](../General/PathConstant.md#path_constant_of_symmetry), [`path_constant_on_interval`](../General/PathConstant.md#path_constant_on_interval). General derivation: `doc7\derive\ROUND_STAR.md` section 3 (GO-1), as corrected by `reviews\CHECK-ROUND.md`. The case's derivation: `ROUND_STAR.md` 4.6 (b), (c).
>
> **What it proves.** For every axis ω, with ξ(y) = ω × y: (i) along every path outside the content with law (F) at the moment T, of a body or of light, ξ·p has derivative zero at T; (ii) on every interval of moments [a, b] on which the path stays outside the content with its velocity and law (F) at every moment, ξ·p has the same value at every moment as at a.
>
> **What is under test.** None of Einstein's objects (the module text).
>
> **Symbols.** As in the first section; ω, any vector of the labels (the axis); ξ·p(s) = Σ_i (ω × x(s))_i p_i(s).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0; 0 < L; L ≤ R | `hC`, `hL`, `hLR` | mathematics; DEFINITION of the case; DEFINITION of the case, a condition on the clock rate (there is no difference between inside and outside L) |
> | G2 | ω: any axis | `ω` | the case's vector field ξ(y) = ω × y |
> | G3 | for (i): x(T) outside the content; the velocity v(T) at T; law (F) at T | `hxV`, `hx`, `hF` | mathematics; law (F) with the labels of `path_constant_of_symmetry` (R, HINT; special relativity at a place, IMPORT, reduced; the force on a body the same whatever else acts on it, UNTRACED) |
> | G4 | for (ii): at every s in [a, b], x(s) outside the content, the velocity v(s), law (F) at s | `hxV`, `hx`, `hF` | as G3 |
>
> The hypotheses of the general theorems discharged here: `D`, the class; `hξd`, ξ differentiable; `hξf`, ξ(f) = 0; `hξh`, the nine components of the Lie derivative of the rulers along ξ zero. The axis, the path, the interval and E are any. No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The class:* met by the case as in step 1 of the first section ([`roundStar_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L163), calculus).
> 2. *ξ differentiable* (`hξd`): each component of ω × y is a continuous linear function of y ([`crossCLM`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L223), [`turn_diff`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L228); calculus).
> 3. *ξ(f) = 0* (`hξf`): f is a function of Σ_j y_j² ([`roundClock_eq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L248)); the derivative of Σ_j y_j² along ω × z is 2·Σ_j z_j (ω × z)_j = 0, since ω × z is at right angles to z ([`turn_perp`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L212), [`radial_turn_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L217), [`turn_clock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L290); calculus, `rs2` (a1)).
> 4. *£_ξ h = 0* (`hξh`): h_jk = δ_jk + Ψ(Σ_i y_i²)·y_j y_k, with Ψ = (1/f² − 1)/s² ([`roundRods_radial`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L250)). Ψ does not change along ω × z (as in step 3), and the remaining terms of the nine components cancel, component by component, because ω × e_j and ω × z are linear in their second argument and at right angles to it ([`turn_rods`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L298); calculus, `rs2` (a2)).
> 5. *(i):* [`path_constant_of_symmetry`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L131) ([the physics proof](../General/PathConstant.md#path_constant_of_symmetry)), with its hypotheses met by steps 1 to 4 at x(T) and G3, gives d(ξ·p)/ds = 0 at T.
> 6. *(ii):* [`path_constant_on_interval`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/PathConstant.lean#L192) ([the physics proof](../General/PathConstant.md#path_constant_on_interval)), with steps 2 to 4 at every place x(s) outside the content and G4, gives ξ·p(s) = ξ·p(a) for every s in [a, b].
>
> **Result.** For every axis ω, under G1: (i) for every path with G3: &nbsp; d/ds [Σ_i (ω × x(s))_i p_i(s)] = 0 at s = T; (ii) for every path and interval with G4: &nbsp; Σ_i (ω × x(s))_i p_i(s) = Σ_i (ω × x(a))_i p_i(a) &nbsp; for every s in [a, b]. ∎
>
> **What it means.** Outside the content of the round still star, every turn about an axis through the centre gives every free path, of a body or of light, a constant: the carrier's momentum along the turn. With E the energy in A's units and ξ·p = h(ξ, P) (`path_constant_of_symmetry`'s reading), and with h(ω × x, P) = (ω × x)·P = ω·(x × P) on the case's rulers (n is at right angles to ω × x: mathematics on the case, not stated here), the grid vector x × P is the same along the path: a reading, not a conjunct.
>
> **The premise of general relativity this touches.** The straightest paths, and the constants of a path, taken as a postulate (Document 6, E6; `ROUND_STAR.md` section 8 (b)). Here the constant follows from the general theorem, mathematics on law (F), with its hypotheses met by the turns of the case. The burden is on the premise that free motion needs a law of its own. Schwarzschild's (16), R²dφ/ds = const., is the same constant on his line element (`doc12\derive\SCHWARZSCHILD_COMPARED.md` 5.1): agreement, not a result.
>
> **The observation that could decide.** As in the first section (`ROUND_STAR.md` section 8 (b)); for the light of the NICER calculation the paths agree, and the pulse profile cannot decide.
>
> **What it does not show.** As the Lean file states it: the reading of the constant of a light path as b = s·sin α/f (the substitution h(ξ, P) = s·|P|·sin α at a place, mathematics on the case, not stated here); the reading x × P the same along the path (not a conjunct); the inside of the content.
>
> **How to calculate with it.**
>
> ```
> INPUT  the case (f, h outside the content); an axis omega; a path with law (F) outside the content
> xi(y)   := omega x y
> J(s)    := sum_i (omega x x(s))_i p_i(s),   p_i = E / (C^2 f^2) * sum_j h_ij v_j
> J(s) = J(a) for every s of an interval of moments on which the path stays outside the content
> ```

---

## `roundStar_conserved_outside`

Lean proof: [line 830](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L830)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section: one round still arrangement that does not turn, outside its content; f = √(1 − L/s), h = 1 + (1/f² − 1)·n nᵀ, the places s > R, 0 < L ≤ R (a condition on the clock rate; there is no difference between inside and outside L). The totals: every finite signed measure M on the places that gives every set of places outside the content nothing (every amount is inside the content: 𝓜_in(s) = 𝓜 for s > R).
>
> **Instance of** `conserved_iff_clock_curvature_totals` (`Proofs/General/FieldEquations.lean`), its conjunct (iv): Lean [`conserved_iff_clock_curvature_totals`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L654); [the physics proof](../General/FieldEquations.md#conserved_iff_clock_curvature_totals). General derivation: Document 6, 3.5 (i) (`doc6\derive\LAW_DERIVATION.md`, section 7). The case's derivation: `ROUND_STAR.md` 4.5.
>
> **What it proves.** For every C ≠ 0, 0 < L ≤ R, G ≠ 0 and every such M: conservation holds through every box of labels [a, b] (a ≤ b) that lies outside the content: for every observer on a platform, with clock rate f_p > 0, f_p·m_B(p) = M([a, b]), with m_B(p) the amount that observer reads inside the box through the readings on its boundary.
>
> **What is under test.** None of Einstein's objects (the module text).
>
> **Symbols.** As in the first section; G; M, the totals of the amounts (A's units); a box B = [a, b] of labels; m_B(p) = boxReadings/(4πG·f_p) ([`amountReadBox`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L384), with [`boxReadings`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L373)); conservation through B: [`ConservedThroughBox`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L392); Δ_h f = h^{ab}∇_a∇_b f ([`lapRulers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L196)).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0; 0 < L; L ≤ R | `hC`, `hL`, `hLR` | mathematics; DEFINITION of the case; DEFINITION of the case, a condition on the clock rate (there is no difference between inside and outside L) |
> | G2 | G ≠ 0 | `hG` | mathematics |
> | G3 | M, a finite signed measure of the totals on the places | `M` | DEFINITION (A3.1 for a continuum; every distribution of the totals) |
> | G4 | M(S) = 0 for every set S of places outside the content | `hM` | DEFINITION of the case: every amount is inside the content, 𝓜_in(s) = 𝓜 for s > R (A3.1) |
> | G5 | a ≤ b, and the box [a, b] lies outside the content | the statement's `a ≤ b`, `Set.Icc a b ⊆ outsideContent R` | mathematics |
>
> The hypotheses of the general theorem discharged here: `D`, the class; and the equality of its (iv), (C²/4πG)∫_B √(det h)·Δ_h f = M(B), on every box B outside the content. No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *The class:* met by the case as in step 1 of the first section ([`roundStar_class`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L163)).
> 2. *The general theorem:* [`conserved_iff_clock_curvature_totals`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L654) (iv) ([the physics proof](../General/FieldEquations.md#conserved_iff_clock_curvature_totals)), with the class and G2, G3: conservation through every box in the open set holds exactly when, on every such box, (C²/4πG)∫_B √(det h)·Δ_h f = M(B).
> 3. *Δ_h f = 0 outside the content* ([`roundStar_lap_zero`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L507); calculus on the case's functions). The divergence of the readings vector C²·√(det h)·h⁻¹df ([`readingField`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L364)) is C²·√(det h)·Δ_h f ([`divergence_readingField`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/FieldEquations.lean#L414), general, taken with the class at C = 1). On the case, det h = 1/f² ([`roundRods_det`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L406)), h⁻¹x = f²·x ([`roundRods_inv_mulVec`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L422)) and ∂_j f = L·x_j/(2f·s³) ([`pdS_roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L359)), so the readings vector is (C²L/2)·x/s³ ([`readingField_round`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L447)), whose divergence is zero away from the centre ([`div_inverse_square`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L473)). √(det h) > 0, so Δ_h f = 0 at every place outside the content.
> 4. *The equality of (iv):* on every box B outside the content the integrand is zero (step 3), so the integral is zero, and M(B) = 0 (G4). So the right side of (iv) holds on every such box, and step 2 gives conservation through every box outside the content.
>
> **Result.** Under G1 to G4: for every a ≤ b with [a, b] outside the content and every f_p > 0: &nbsp; f_p·m_B(p) = M([a, b]). ∎
>
> **What it means.** For every observer on a platform and every box outside the content, the amount it reads inside, converted into A's units, is the complete amount inside, zero: A3.3 through every such box. The clock rate and the rulers of the case meet the conservation condition of the general theorem wherever the case holds no amount.
>
> **The premise of general relativity this touches.** The Lean names none for this theorem. The derivation names, for the case as a whole (`ROUND_STAR.md` section 8 (a)): one constant, fixed at infinite distance, as the amount of energy for every observer (Document 6, E1). This statement is conservation through every box with each observer's reading converted by its own clock rate (A3.2, A3.3); it does not use that premise. Where the case's functions agree with Schwarzschild's (14) outside the content, that agreement is not a result.
>
> **The observation that could decide.** None is named for a round still star (`ROUND_STAR.md` section 8 (a)): every still solution of his equation, read with its own clock, already gives each observer 𝓜/f, and the decision lies where something moves or changes in time.
>
> **What it does not show.** The case inside its content (the amounts 𝓜_in(s) for s < R and the rulers there: GO-2, not written); boxes that reach into the content.
>
> **How to calculate with it.**
>
> ```
> INPUT  the case; G; a box B = [a, b] of labels outside the content
> readings vector at x := (C^2 L / 2) * x / s^3          # divergence zero away from the centre
> Lap_h f := 0 at every place outside the content
> (C^2 / 4 pi G) * integral over B of sqrt(det h) Lap_h f = 0 = M(B)
> for every observer on a platform, f_p > 0:   f_p * m_B(p) = M(B)
> ```

---

## `roundStar_own_lengths`

Lean proof: [line 868](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L868)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section, with L = 2G𝓜/C² the length of the setting S (its G > 0, C > 0 and complete amount 𝓜 > 0); the clock rate f = √(1 − L/s) ([`roundClock`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L65)); the places outside the content s > R ([`outsideContent`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L76)) with L ≤ R (a condition on the clock rate; there is no difference between inside and outside L). The observers P and Q on platforms at any places x_P, x_Q outside the content, f_P = f(x_P), f_Q = f(x_Q).
>
> **Instance of** `lengthOf_between` (`Proofs/General/CausalBoundary.lean`): Lean [`lengthOf_between`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L165), a step of the headline [`length_between_observers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L213) (CB-L1); [the physics proof](../General/CausalBoundary.md#length_between_observers) (its Part 2). General derivation: Document 6, 3.6 (S). The case's derivation: `ROUND_STAR.md` 4.3.
>
> **What it proves.** For every setting S and all places x_P and x_Q outside the content, with Λ = 2G·m/C² the length of the amount m ([`lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L138)) and m = 𝓜/f the amount each observer's law holds: Λ_Q = Λ_P·exp(−ln(f_Q/f_P)), f_P·Λ_P = L and f_Q·Λ_Q = L.
>
> **What is under test.** None of Einstein's objects (the module text).
>
> **Symbols.** S, the setting (G, C, 𝓜; S.L = L = 2G𝓜/C²), of the type `Setting` that `lengthOf_between` is stated with; f_P, f_Q; m_P = 𝓜/f_P, m_Q = 𝓜/f_Q; Λ_P = 2G·m_P/C², Λ_Q = 2G·m_Q/C²; W = ln(f_Q/f_P).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (𝓜 the complete amount, A3.1) |
> | G2 | L ≤ R | `hLR` | DEFINITION of the case, a condition on the clock rate; there is no difference between inside and outside L |
> | G3 | x_P and x_Q lie outside the content | `hP`, `hQ` | mathematics |
>
> The hypotheses of the general theorem discharged here: f_P·m_P = 𝓜 and f_Q·m_Q = 𝓜, with m = 𝓜/f (A3.3, DEFINITION: each observer on a platform holds the amount as it reads it); f_Q/f_P = exp(W) with W = ln(f_Q/f_P). No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. L > 0 from G1 (arithmetic), so the case's clock rate is positive at x_P and x_Q: f_P > 0 and f_Q > 0 ([`roundClock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L117), calculus).
> 2. *The amounts:* with m_P = 𝓜/f_P and m_Q = 𝓜/f_Q, f_P·m_P = 𝓜 and f_Q·m_Q = 𝓜 (arithmetic with f > 0): the hypotheses `hP`, `hQ` of the general theorem (A3.3).
> 3. *The ratio:* f_Q/f_P > 0, so f_Q/f_P = exp(ln(f_Q/f_P)): the hypothesis `hW` with W = ln(f_Q/f_P) (mathematics).
> 4. [`lengthOf_between`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L165) ([the physics proof](../General/CausalBoundary.md#length_between_observers), Part 2), with steps 2 and 3, gives Λ_Q = Λ_P·exp(−W), f_P·Λ_P = L and f_Q·Λ_Q = L for the case.
>
> **Result.** Under G1 to G3: &nbsp; Λ(𝓜/f_Q) = Λ(𝓜/f_P)·exp(−ln(f_Q/f_P)), &nbsp; f_P·Λ(𝓜/f_P) = L, &nbsp; f_Q·Λ(𝓜/f_Q) = L. ∎
>
> **What it means.** Each observer on a platform outside the content has its own length L/f for the complete amount, and only the product f·Λ = L is the same for every observer. So (arithmetic on f·Λ = L, not a conjunct) L is the own length of A, whose clock rate is 1, and of no observer whose clock rate is not 1.
>
> **The premise of general relativity this touches.** One constant, fixed at infinite distance, as the amount of energy for every observer (Document 6, E1; `ROUND_STAR.md` section 8 (a)); with it, one length α for every observer (`ROUND_STAR.md` 7.4). Here each observer on a platform reads 𝓜/f and has its own length L/f; L is the value of f·Λ for every observer, not an amount any observer but A, or one joined to A by a zero integral of f · dr, reads. The burden is on the premise.
>
> **The observation that could decide.** None is named for a round still star (`ROUND_STAR.md` section 8 (a)): every still solution of his equation, read with its own clock, already gives each observer 𝓜/f; the decision lies where something moves or changes in time.
>
> **What it does not show.** As the Lean file states it: W = ln(f_Q/f_P) is set by mathematics here; its reading as the integral of f · dr along a path from P to Q, the amounts read m_Q = m_P·exp(−W), and Λ = L exactly where f = 1 are conjuncts of the headline `length_between_observers`, stated for the case in [`roundStar_own_lengths_along_path`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L907), below.
>
> **How to calculate with it.**
>
> ```
> INPUT  the setting (G, C, M), L = 2 G M / C^2, R >= L; places x_P, x_Q outside the content
> f_P := sqrt(1 - L / s(x_P));   f_Q := sqrt(1 - L / s(x_Q))
> Lambda_P := L / f_P;   Lambda_Q := L / f_Q            # 2 G (M / f) / C^2
> Lambda_Q = Lambda_P * exp(-ln(f_Q / f_P));   f_P Lambda_P = f_Q Lambda_Q = L
> ```

---

## `roundStar_own_lengths_along_path`

Lean proof: [line 907](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L907)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the section above: the setting S, L = 2G𝓜/C², the clock rate f = √(1 − L/s) at every moment T (the arrangement is still), the places outside the content s > R with L ≤ R (a condition on the clock rate; there is no difference between inside and outside L). The amount each observer's law holds, m = 𝓜/f; the holding acceleration g = C²·∇f, written from the case's clock rate; D, the moments and places outside the content.
>
> **Instance of** `length_between_observers` (`Proofs/General/CausalBoundary.lean`): Lean [`length_between_observers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L213); [the physics proof](../General/CausalBoundary.md#length_between_observers). General derivation: Document 6, 3.6 (S); the clock step, `doc6\derive\CLOCKSTEP_DERIVATION.md`. The case's derivation: `ROUND_STAR.md` 4.3.
>
> **What it proves.** For every setting S, every moment T and every path x with the velocity x′ on the interval of labels between a and b that stays outside the content, from the place x(a) of the observer P to the place x(b) of the observer Q, with x′ continuous, and with W/C² = ∫ₐᵇ g(x′)/(C²f) ds: the eight conjuncts of `length_between_observers` for the case.
>
> **What is under test.** None of Einstein's objects (the module text).
>
> **Symbols.** f(T, y) = √(1 − L/s(y)); m(T, y) = 𝓜/f(T, y); g(T, y) = C²·∇f(y); D = {(T, y): y outside the content}; W/C² = ∫ₐᵇ g(T, x(s))(x′(s))/(C²f(T, x(s))) ds, the integral of f · dr from P to Q over C²; Λ(m) = 2G·m/C² ([`lengthOf`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L138)).
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | G > 0, C > 0, 𝓜 > 0; L = 2G𝓜/C² | `S` | DEFINITION (A3.1) |
> | G2 | L ≤ R | `hLR` | DEFINITION of the case, a condition on the clock rate; there is no difference between inside and outside L |
> | G3 | x(s) lies outside the content for every s between a and b | `hxV` | mathematics (the path) |
> | G4 | x has the velocity x′(s) at every s between a and b; x′ is continuous there | `hx`, `hx'` | mathematics |
> | G5 | f, m, g, D as in the symbols | the statement's `let`s | DEFINITION of the case; m = 𝓜/f is A3.3; g = C²∇f is written from the case's clock rate |
>
> The hypotheses of the general theorem discharged here: `hcons`, f·m = 𝓜 on D (A3.3, DEFINITION), by arithmetic with f > 0; `hP`, `hQ`, the ends in D, by G3; `hstep`, the clock step ∇f = g/C² along the path (DERIVED in general from A3.1 and A3.2, [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L330); here g is written from the case's clock rate, so it holds by the derivative of that clock rate); `hpos`; `hk`, the integrand continuous. No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. L > 0 (G1, arithmetic).
> 2. *`hcons`:* at every point of D, f·(𝓜/f) = 𝓜, since f > 0 there ([`roundClock_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L117)); arithmetic.
> 3. *`hstep`:* f has every derivative continuous on the open set outside the content ([`roundClock_contDiffOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L127), [`outsideContent_isOpen`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L86)), so at every place of the path it has the derivative ∇f, and (1/C²)·g = (1/C²)·C²·∇f = ∇f; calculus.
> 4. *`hpos`:* f > 0 along the path (G3, `roundClock_pos`).
> 5. *`hk`:* ∇f is continuous on the open set, x and x′ are continuous along the path, and C²f ≠ 0 there; so g(x′)/(C²f) is continuous between a and b (calculus).
> 6. [`length_between_observers`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L213) ([the physics proof](../General/CausalBoundary.md#length_between_observers)), with steps 2 to 5 and the ends of the path in D (G3), gives its eight conjuncts for the case.
>
> **Result.** Under G1 to G5, with f_P = f(T, x(a)), f_Q = f(T, x(b)), m_P, m_Q, Λ_P = Λ(m_P), Λ_Q = Λ(m_Q):
> (1) f_Q/f_P = exp(W/C²); (2) Λ_Q = Λ_P·exp(−W/C²); (3) f_P·Λ_P = L; (4) f_Q·Λ_Q = L; (5) at every point p of D, Λ(m(p)) = L ⟺ f(p) = 1; (6) m_Q = m_P·exp(−W/C²); (7) W/C² = ln f_Q − ln f_P; (8) at every point p of D, Λ(m(p)) = L/f(p). ∎
>
> **What it means.** Outside the content of the round still star, the ratio of the clock rates of any observers on platforms, the ratio of the amounts they read and the ratio of their own lengths are all set by the integral of f · dr between them, and that integral depends only on the ends of the path (conjunct (7)): every path with the same ends that meets the hypotheses gives the same W. Each observer's own length is L/f; L is its value exactly where f = 1.
>
> **The premise of general relativity this touches.** As in the section above: one constant, fixed at infinite distance, as the amount for every observer (Document 6, E1), and with it one length for every observer. Here the amount and the own length are carried between observers by the factor exp(−W/C²), never unchanged; an amount is the same for P and Q exactly when the integral of f · dr between them is zero. The burden is on the premise.
>
> **The observation that could decide.** None is named for a round still star (`ROUND_STAR.md` section 8 (a)); the decision lies where something moves or changes in time.
>
> **What it does not show.** The case inside its content; paths that leave the open set outside the content (G3 keeps every place of the path there); that g is the holding acceleration the observers read, beyond the clock step: here g is written from the case's clock rate.
>
> **How to calculate with it.**
>
> ```
> INPUT  the setting, L, R >= L; a moment T; a path x(s), s from a to b, outside the content
> f(y)   := sqrt(1 - L / s(y));   g(y) := C^2 grad f(y)
> W/C^2  := integral from a to b of g(x(s))(x'(s)) / (C^2 f(x(s))) ds      # = ln f_Q - ln f_P
> f_Q / f_P = exp(W/C^2);   m_Q = m_P exp(-W/C^2);   Lambda_Q = Lambda_P exp(-W/C^2)
> Lambda = L / f at every place outside the content
> ```

---

## `roundStar_joined_rods`

Lean proof: [line 992](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L992)

> **WORKED EXAMPLE · an instance of the general result**
>
> **The case.** As in the first section, on the Euclidean space of three distance coordinates ([`P3`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L538), the inner-product space of places on which the general theorem is stated): the clock rate √(1 − L/|y|) ([`clockE`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L541)); the places outside the content |y| > R ([`outsideE`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L554)), 0 < L ≤ R (a condition on the clock rate; there is no difference between inside and outside L). The reference is A (f_P = 1), and its family let go at rest at infinite distance, moving towards the centre with the bridge's speed: v(y) = −(C·√(L/|y|)/|y|)·y ([`familyA`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L545)); the time it shares with the observers on platforms, w(y) = −(1/C)·(2√(L·|y|) + L·ln((√|y| − √L)/(√|y| + √L))) ([`sharedTime`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L549); `ROUND_STAR.md` 4.4, script `rs2` (k)).
>
> **Instance of** `joined_rods_from_bridge` (`Proofs/General/Scale.lean`): Lean [`joined_rods_from_bridge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L716); [the physics proof](../General/Scale.md#joined_rods_from_bridge). General derivation: `doc6\derive\RULERS_FROM_CYCLES.md` section 2; `doc6\derive\BRIDGE_PROOF.md`; Document 6, 3.3 (i) to (iii) and (viii). The case's derivation: `ROUND_STAR.md` 4.4.
>
> **What it proves.** For every C ≠ 0 and 0 < L ≤ R: (i) at every place y outside the content, F = 1 − |v|²/C² ([`fallerF`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L158)) is positive and equals f², the family's line element splits into a clock rate and the rulers h_v ([`fallerH`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L162)), −C²τ² + |ξ − τv|² = −C²F·(τ + v·ξ/(C²F))² + ξ·h_vξ for every τ and ξ, and for every unit n with v = |v|·n, h_v = joinedRods(1/f, n): ξ ↦ ξ + (1/f² − 1)(n·ξ)n ([`joinedRods`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L660)); (ii) at every place x outside the content and for every step ξ, h_v(x)ξ = h(x)ξ, with h the case's rulers ([`roundRods`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L70)).
>
> **What is under test.** None of Einstein's objects (the module text).
>
> **Symbols.** y, a place of the Euclidean space of three distance coordinates; |y| its length, the area radius; f(y) = √(1 − L/|y|); v(y), the family's velocity; F(v) = 1 − |v|²/C²; h_v ξ = ξ + ((v·ξ)/(C²F))·v; Γ = 1/f, the bridge's factor between A and the observer on a platform at y; n, the direction of the family's motion.
>
> **Given.**
>
> | | Statement | In the Lean | Label |
> |---|---|---|---|
> | G1 | C ≠ 0 | `hC` | mathematics |
> | G2 | 0 < L; L ≤ R | `hL`, `hLR` | DEFINITION of the case; a condition on the clock rate (there is no difference between inside and outside L) |
> | G3 | the case's functions `clockE`, `familyA`, `sharedTime`, `outsideE`, and the rulers `roundRods` | definitions | DEFINITION of the case |
> | — | The reading of h_v as the platforms' own rulers | not a hypothesis | the labels of `joined_rods_from_bridge`: premise 4 (HINT); special relativity at a place (IMPORT, reduced) |
>
> The hypotheses of the general theorem discharged here: `hf`, the clock rate positive outside the content; `hfP`, f_P = 1 > 0 (A's units, DEFINITION); `hv`, the family's speed is the bridge's, |v|² = C²(1 − f²); `hw`, the family shares a time with the observers on platforms, ∇w = v/(C²F). No statement of general relativity is a hypothesis.
>
> **Derivation.**
>
> 1. *`hf`:* at every place |y| > R ≥ L > 0, 1 − L/|y| > 0, so f > 0 ([`clockE_pos`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L575); arithmetic).
> 2. *`hfP`:* the reference A has f_P = 1 > 0 (A's units, DEFINITION).
> 3. *`hv`, the bridge's speed:* |v|² = C²·(L/|y|) ([`familyA_normsq`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L583)), and with f² = 1 − L/|y| this is C²(1 − (f_P/f)⁻²) = C²(1 − f²), the speed the general theorem asks with f_P = 1 ([`roundFamily_speed`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L594); calculus).
> 4. *`hw`, the shared time:* F(v) = 1 − L/|y| = f², and the derivative of w at y is v/(C²F) applied to the step ([`roundFamily_time`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L621); calculus on √|y| and the logarithm).
> 5. *(i):* [`joined_rods_from_bridge`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Scale.lean#L716) ([the physics proof](../General/Scale.md#joined_rods_from_bridge)), with U the places outside the content, f_P = 1 and steps 1 to 4, gives at every place: F > 0; F = (f_P/f)⁻² = f²; the split; and h_v = joinedRods(f_P/f, n) = joinedRods(1/f, n) for the direction n of the motion. These are its first, second, third and last conjuncts.
> 6. *(ii):* [`roundRods_eq_fallerH`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/Instances/RoundStar.lean#L677) (calculus on the case's functions, CHECK-ROUND C13): for every place x outside the content and every step ξ, h_v(x)ξ = h(x)ξ, with v = v(x) and the case's rulers h = 1 + (1/f² − 1)·n nᵀ.
>
> **Result.** Under G1 to G3: (i) at every place y outside the content: F(v(y)) > 0; F(v(y)) = f(y)²; for every τ and ξ, −C²τ² + |ξ − τv|² = −C²F·(τ + v·ξ/(C²F))² + ξ·h_vξ; and for every unit n with v = |v|·n and every ξ, h_vξ = ξ + (1/f² − 1)(n·ξ)n; (ii) at every place x outside the content and every ξ, h_v(x)ξ = h(x)ξ. ∎
>
> **What it means.** Outside the content, the rulers of the observers on platforms that the bridge gives, with A's family as the carrier of the one flat grid, are 1 + (1/f² − 1)·n nᵀ: an own step along the force ds/f and across it s·dψ, with s the area radius (the repository's P2). By (ii) these are the rulers of `roundStar_free_path`, `roundStar_light_path` and `roundStar_turn_constant`, so the rulers of the first three sections are DERIVED, not data. Their reading as the platforms' own rulers carries the labels of the general theorem (premise 4, HINT; special relativity at a place, IMPORT, reduced).
>
> **The premise of general relativity this touches.** The Lean names none for this theorem. The derivation names, for the case as a whole, one constant, fixed at infinite distance, as the amount of energy for every observer (Document 6, E1; `ROUND_STAR.md` section 8 (a)), and sets beside these rulers what each derivation carries between observers (`ROUND_STAR.md` 7.4): in his, the one constant α, unchanged, to every R; here, the bridge's factor on amounts, energies, frequencies and durations, and none on lengths. Outside the content these rulers are the functions of Schwarzschild's (14) (`ROUND_STAR.md` 7.3): agreement, not a result. The burden is on the premise.
>
> **The observation that could decide.** None is named for a round still star (`ROUND_STAR.md` section 8 (a)); for the light of the NICER calculation, which uses only the clock rate and the rulers outside, the two agree.
>
> **What it does not show.** The rulers inside the content (they wait on GO-2, not written; `ROUND_STAR.md` 4.4 carries them as a physics proof); which family carries one flat grid at a place for an arrangement that is not round. The statement carries four of the eight conjuncts of `joined_rods_from_bridge`: the shared time T = t + w, |∇w|² = (1 − F)/(C²F²), h_v v = Γ²v and h_v u = u across v are given by the general theorem, whose hypotheses the proof discharges, but are not conjuncts of this statement.
>
> **How to calculate with it.**
>
> ```
> INPUT  L, R >= L; a place y outside the content, |y| > R
> f      := sqrt(1 - L / |y|)
> v(y)   := -(C sqrt(L/|y|) / |y|) y                  # |v|^2 = C^2 (1 - f^2)
> F      := 1 - |v|^2 / C^2                            # = f^2
> h      := 1 + (1/f^2 - 1) n n^T,   n = y / |y|        # along the force ds/f, across s dpsi
> ```
