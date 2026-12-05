# Physics proofs for `SameClock.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/FieldEquations/SameClock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `clock_ratio_eq_fdr_integral`

Lean proof: [line 54](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L54)

**What it proves.** Between two places a and b, the logarithm of the ratio of the two clock rates is the integral of f · dr along the path: ln(f(b)/f(a)) = ∫ₐᵇ g(s)/(C² f(s)) ds.

**Symbols.**
- a, b: two places. The path: every place s between a and b, both ends included, in either order (the Lean's `Set.uIcc a b`).
- f(s): the clock rate at s.
- g(s): the acceleration that an observer on a platform at s feels. It is what it takes to stay in place.
- C: the speed of light. The Lean statement puts no condition on it.
- ∫ₐᵇ g(s)/(C² f(s)) ds: what the Lean file calls the integral of f · dr along the path. On the observers' own rulers, dℓ = ds/f(s), it reads ∫ g dℓ/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The clock changes along the path as the force sets it: f′(s) = g(s)/C² at every s of the path | hypothesis `hstep` |
| G2 | f(s) > 0 at every s of the path | hypothesis `hpos` |
| G3 | g(s)/(C² f(s)) is continuous on the path | hypothesis `hk` |

**Derivation.**

1. Write k(s) = g(s)/(C² f(s)). f(s) is not zero (G2), so &nbsp; f(s) · k(s) = g(s)/C². (For C = 0 the Lean's convention for division makes both sides zero.)
2. So G1 reads: &nbsp; f′(s) = f(s) · k(s) at every s of the path.
3. f(s) > 0 (G2), so ln f has the slope (`log_ratio_eq_integral`): &nbsp; (ln f)′(s) = f′(s)/f(s) = k(s).
4. k is continuous on the path (G3), so the integral of the slope is the change: &nbsp; ∫ₐᵇ k(s) ds = ln f(b) − ln f(a).
5. f(a) and f(b) are not zero (G2): &nbsp; ln f(b) − ln f(a) = ln(f(b)/f(a)).

**Result.** ln(f(b)/f(a)) = ∫ₐᵇ g(s)/(C² f(s)) ds. ∎

**What it means.** The ratio of two clock rates is fixed by the integral of f · dr along the path between the two clocks.

---

## `same_clock_iff_fdr_integral_zero`

Lean proof: [line 72](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L72)

**What it proves.** The clocks at two places a and b run at the same rate exactly when the integral of f · dr along the path between them is zero.

**Symbols.**
- a, b: two places. The path: every place s between a and b, both ends included, in either order (the Lean's `Set.uIcc a b`).
- f(s): the clock rate at s.
- g(s): the acceleration that an observer on a platform at s feels. It is what it takes to stay in place.
- C: the speed of light. The Lean statement puts no condition on it.
- ∫ₐᵇ g(s)/(C² f(s)) ds: what the Lean file calls the integral of f · dr along the path.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The clock changes along the path as the force sets it: f′(s) = g(s)/C² at every s of the path | hypothesis `hstep` |
| G2 | f(s) > 0 at every s of the path | hypothesis `hpos` |
| G3 | g(s)/(C² f(s)) is continuous on the path | hypothesis `hk` |

**Derivation.**

1. By `clock_ratio_eq_fdr_integral`, the section above: &nbsp; ∫ₐᵇ g(s)/(C² f(s)) ds = ln(f(b)/f(a)).
2. a and b are places of the path, so f(a) > 0 and f(b) > 0 (G2).
3. If f(a) = f(b): &nbsp; ln(f(b)/f(a)) = ln 1 = 0, so the integral is zero.
4. If the integral is zero: ln(f(b)/f(a)) = 0, and f(b)/f(a) > 0 (step 2), so &nbsp; f(b)/f(a) = e⁰ = 1.
5. f(a) is not zero, so &nbsp; f(a) = f(b).

**Result.** f(a) = f(b) exactly when ∫ₐᵇ g(s)/(C² f(s)) ds = 0. ∎

**What it means.** Two clocks run at the same rate only where the integral of f · dr along the path between them is zero. Wherever that integral is not zero, the two clocks run at different rates.
