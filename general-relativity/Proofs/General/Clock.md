# Physics proofs for `Clock.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `clockStep_from_conservation`

Lean proof: [line 323](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323)

**What it proves.** For every distribution of energy, at every moment and every place where the balance of energy for a probe on a platform holds (axioms A3.1 and A3.2), the clock step ∇ₓf = g/C² holds with g = f·w, where w is the work per unit rest amount that the observer there reads; and along every path at a moment, the integral of f · dr, ∫ w(x′)/C² ds, is ln(f(end)/f(start)).

**Symbols.**
- p = (T, x): a moment T and a place x of the grid of places (`E3`, three distance coordinates). D: any set of moments and places.
- f(p): the clock rate of the observer on a platform at p, as a share of the rate of A, the observer at infinite distance. By axiom A3.2 it is the factor that converts that observer's readings of energy into A's units.
- C: the speed of light (`S.c`).
- μ: the rest amount of the probe, as the observer at its place reads it.
- w(p): the work reading, a linear map on the steps of the grid. w(p)(v) is the energy that the holder delivers to the probe when it is moved from x by the step v, per unit rest amount, as the observer on a platform at p reads it on his own instruments. It is a reading of energy, so it does not depend on a ruler.
- `probeEntry S f μ p` = μ C² f(p) ([line 323](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323)): the probe's rest energy μC², read at p, entered in A's amount (A3.2). It is the derivative of the complete amount with respect to a rest amount added at the place, so the probe is not a body of the arrangement.
- `BalanceOn S f w μ D` ([line 323](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323)): at every p = (T, x) in D, the function y ↦ μ C² f(T, y) has at x the derivative f(p) μ w(p). In words: the complete amount does not change (A3.1), so when the probe is moved at the moment T by a step of the grid, its entry in A's amount changes by exactly the work the holder delivers, μ w(p)(v) read at p, converted into A's units by f(p) (A3.2). The holder's store may sit anywhere: what it gives, converted into A's units, is what the probe receives. The comparison at the moment T rests on the document "Conservation Requires That Changes Are Instantaneous" (Lean proof to come: [Proofs/General/AtOnce.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/AtOnce.lean)).
- `ClockStepOn S f g D` ([line 131 of `ConservationGeneral.lean`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L131)): at every p = (T, x) in D, the function y ↦ f(T, y) has at x the derivative g(p)/C².
- A path: x(s) for s between a and b (in either order), with the velocity x′(s).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | μ ≠ 0 | hypothesis `hμ` |
| G3 | The balance holds on D (A3.1 with A3.2, at the moment) | hypothesis `hbal : BalanceOn S f w μ D` |
| G4 | For part (ii), at a moment T: (T, x(s)) is in D for every s of the path | the first hypothesis of part (ii) |
| G5 | For part (ii): x has the velocity x′(s) at every s of the path | the second hypothesis of part (ii) |
| G6 | For part (ii): f(T, x(s)) > 0 at every s of the path | the third hypothesis of part (ii) |
| G7 | For part (ii): s ↦ w(T, x(s))(x′(s))/C² is continuous on the path | the fourth hypothesis of part (ii) |

f, w, D, the moment T and the path are any. No body, centre, shape, number of bodies, power, chosen clock or region named by L is in a hypothesis (there is no difference between inside and outside L): the distribution of energy enters only through f and w. No ruler, no law of gravity and no special relativity are used. Nothing below uses the number of distance coordinates: `balance_iff_clockStep_anySpace` and `fdr_integral_eq_log_ratio` hold for every real normed space of places.

**Derivation.**

*Part (i): the clock step (`balanceOn_iff_clockStepOn`, [line 323](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L323)).*

1. G3 at p = (T, x) in D: &nbsp; ∇ₓ(μ C² f(T, ·))(x) = f(p) μ w(p).
2. μ C² ≠ 0 (G1, G2). Divide by it: &nbsp; ∇ₓf(T, ·)(x) = (1/C²) · f(p) w(p).
3. Step 2 at every p in D is `ClockStepOn S f g D` with &nbsp; g = f·w. (Multiplying back by μ C² gives the balance from the clock step: the two are equivalent.)

*Part (ii): the integral of f · dr along a path at the moment T.*

4. Along the path, by G4 and step 2 at (T, x(s)), and by the derivative of a composite function (G5): &nbsp; d/ds f(T, x(s)) = f(T, x(s)) w(T, x(s))(x′(s))/C².
5. [`clock_ratio_eq_fdr_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L47), with step 4 and f > 0 on the path (G6) (`fdr_integral_eq_log_ratio`): &nbsp; ln(f(T, x(b))/f(T, x(a))) = ∫ₐᵇ g(T, x(s))(x′(s))/(C² f(T, x(s))) ds, with g = f·w.
6. The integrand, where f ≠ 0 (G6) (`fdr_integrand_eq_work`): &nbsp; (f·w)(x′)/(C² f) = w(x′)/C². So its continuity is G7, and &nbsp; ∫ₐᵇ w(T, x(s))(x′(s))/C² ds = ln(f(T, x(b))/f(T, x(a))).

**Result.**

- (i) `ClockStepOn S f (f·w) D`: ∇ₓf = f·w/C² at every moment and place of D;
- (ii) for every moment T and every path x on [a, b] with G4 to G7: ∫ₐᵇ w(T, x(s))(x′(s))/C² ds = ln(f(T, x(b))/f(T, x(a))). ∎

**What it means.** The clock step is not a separate premise: axioms A3.1 and A3.2 give it, for every distribution of energy, at every moment and at every place where an observer is on a platform, with no ruler. The integral of f · dr along a path at a moment is the work per unit rest energy that the observers on platforms read along it, and it is the logarithm of the ratio of the clock rates at its ends, so it depends only on the ends.

---

## `clock_paths_from_conservation`

Lean proof: [line 368](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L368)

**What it proves.** With the balance on a set of moments and places, at every moment: the integral of f · dr between places is the same along every path; it is zero around every closed path; and along every chain of observers on platforms the clock rates multiply, link by link.

**Symbols.**
- p = (T, x), D, f, C, μ, w, `BalanceOn`, a path x(s) with velocity x′(s): as in [`clockStep_from_conservation`](#clockstep_from_conservation).
- An admissible path at T: a path whose places at T lie in D, with a velocity, f > 0 along it and s ↦ w(T, x(s))(x′(s))/C² continuous (G4 to G7 of that section).
- I(x) = ∫ₐᵇ w(T, x(s))(x′(s))/C² ds: the integral of f · dr along the path x.
- A chain: places P_0, P_1, …, P_N of observers on platforms, and for each k < N a link γ_k, an admissible path at T from P_k to P_(k+1) on [a_k, b_k]; the indices label the places of the chain and are used only as the transitive argument requires.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` (fields `hG`, `hc`, `hM`) |
| G2 | μ ≠ 0 | hypothesis `hμ` |
| G3 | The balance holds on D | hypothesis `hbal : BalanceOn S f w μ D` |
| G4 | For part (a): paths x on [a, b] and y on [a₂, b₂], each admissible at T, with x(a) = y(a₂) and x(b) = y(b₂) | the hypotheses of part (a) |
| G5 | For part (b): a path x on [a, b], admissible at T, with x(a) = x(b) | the hypotheses of part (b) |
| G6 | For part (c): a chain with N links, each link γ_k admissible at T, γ_k(a_k) = P_k and γ_k(b_k) = P_(k+1) for every k < N | the hypotheses of part (c) |

The moment T, every number N of observers, every chain and every path are any.

**Derivation.**

*Part (a): the same along every path.*

1. Part (ii) of [`clockStep_from_conservation`](#clockstep_from_conservation) (G1 to G3) on each path: &nbsp; I(x) = ln(f(T, x(b))/f(T, x(a))) and I(y) = ln(f(T, y(b₂))/f(T, y(a₂))).
2. The ends are the same (G4): &nbsp; I(x) = I(y).

*Part (b): zero around every closed path.*

3. Part (ii) with x(a) = x(b) (G5): &nbsp; I(x) = ln(f(T, x(b))/f(T, x(b))) = ln 1 = 0, since f(T, x(b)) > 0.

*Part (c): the chain, by the transitive argument written out (induction on the number of links).*

4. With no link, the product is empty and f(T, P_0) = f(T, P_0).
5. The link n, by part (ii), with f > 0 at both of its ends: ln(f(T, P_(n+1))/f(T, P_n)) = I(γ_n), so &nbsp; f(T, P_(n+1)) = f(T, P_n) exp(I(γ_n)).
6. With the chain up to P_n, f(T, P_n) = f(T, P_0) ∏_(k<n) exp(I(γ_k)); step 5 gives &nbsp; f(T, P_(n+1)) = f(T, P_0) ∏_(k<n+1) exp(I(γ_k)).

**Result.** At every moment T:

- (a) I(x) = I(y) for every two admissible paths with the same ends;
- (b) I(x) = 0 for every admissible closed path;
- (c) f(T, P_N) = f(T, P_0) ∏_(k<N) exp(I(γ_k)) along every chain, by the transitive argument. ∎

**What it means.** At every moment, the integral of f · dr between places does not depend on the path, it is zero around every closed path, and the clock rates of a chain of observers on platforms multiply link by link: each link contributes the exponential of its own integral of f · dr.

---

## `clock_response_symmetric`

Lean proof: [line 449](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L449)

**What it proves.** Where the clock is the derivative of the complete amount with respect to the arrangement, its responses are symmetric: the response of the clock at x to a rest amount added at y is the response of the clock at y to a rest amount added at x, for every arrangement.

**Symbols.**
- V: a real normed space of arrangements: rest amounts at places, any number of them, any distribution. A vector u of V is a change of the arrangement, such as a rest amount added at a place.
- 𝓜(b): the complete amount of the closed system (A3.1) as a function of the arrangement b. a: an arrangement.
- f(b): the clock, a linear map on the changes: f(b)(u) is the change of 𝓜 per change u at the arrangement b. With u a unit rest amount added at x, f(b)(u) is the clock rate at x, f(x) = ∂𝓜/∂m_x: by A3.2, a rest amount added at x enters the complete amount at f(x) times its rest amount.
- Df(a)(u)(w): the derivative of f at a along the change u, applied to the change w. With u a rest amount added at y and w one added at x, it is ∂f(x)/∂m_y, the response of the clock at x to a rest amount added at y.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 has a continuous second derivative at a | hypothesis `hM` |
| G2 | f = D𝓜 on a neighbourhood of a: the clock is the derivative of the complete amount (A3.2) | hypothesis `hf` |

V, 𝓜, a and f are any; u and w are any changes. G1 is mathematics. G2 is A3.2 written as the statement that f is the clock; the Lean file records it as derived for every arrangement from A3.1 and A3.2 by a closed cycle: lower a probe, bring an element from infinite distance, raise the probe, take the element back; everything is as it was, so the net work taken out is zero.

**Derivation.**

1. 𝓜 has a continuous second derivative at a (G1), so its second derivative there is symmetric (the symmetry of second derivatives, Mathlib's `ContDiffAt.isSymmSndFDerivAt`): &nbsp; D²𝓜(a)(u)(w) = D²𝓜(a)(w)(u) for all changes u and w.
2. Functions that are equal near a have the same derivative at a. By G2: &nbsp; Df(a) = D(D𝓜)(a) = D²𝓜(a).
3. Steps 1 and 2: &nbsp; Df(a)(u)(w) = Df(a)(w)(u).

**Result.** Df(a)(u)(w) = Df(a)(w)(u) for all changes u and w; with u a rest amount added at y and w one added at x, ∂f(x)/∂m_y = ∂f(y)/∂m_x. ∎

**What it means.** For every arrangement, the response of the clocks to added rest amounts is the second derivative of the complete amount, and it is symmetric: an element added at y changes the clock at x exactly as an element added at x changes the clock at y. No rod is used.
