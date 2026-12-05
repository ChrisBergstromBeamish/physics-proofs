# Physics proofs for `AnyClock.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/AnyClock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `clock_eq_exp_neg_fdr_integral`

Lean proof: [line 69](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L69)

**What it proves.** The integral of f · dr from a place a out to infinite distance has a limit I, and the clock rate at a is exactly f(a) = e^(−I).

**Symbols.**
- s: a real number that marks the places of a path, from the place a (s = a) out to infinite distance (s → ∞).
- f(s): the clock rate at s, compared with the clock of the observer A at infinite distance.
- g(s): the acceleration that an observer on a platform at s feels along the path. It is what it takes to stay in place.
- C: the speed of light (`c` in the Lean). The Lean statement puts no condition on it.
- ∫ₐᵇ g(s)/(C² f(s)) ds: the integral of f · dr along the path from a to b. On the observers' own rulers, dℓ = ds/f(s), it reads ∫ g dℓ/C².
- I: any real number.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The clock step: f′(s) = g(s)/C² at every s ≥ a | hypothesis `hstep` |
| G2 | f(s) > 0 at every s ≥ a | hypothesis `hpos` |
| G3 | g(s)/(C² f(s)) is continuous on [a, ∞) | hypothesis `hk` |
| G4 | f(s) → 1 as s → ∞ (A's units at infinite distance) | hypothesis `hfar` |

**Derivation.**

*Part 1: the limit exists, and it is −ln f(a).*

1. For every b ≥ a the path from a to b lies in [a, ∞), so G1 to G3 hold on it, and [`clock_ratio_eq_fdr_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L54) gives &nbsp; ∫ₐᵇ g(s)/(C² f(s)) ds = ln(f(b)/f(a)).
2. f(a) > 0 (G2) and f(b) → 1 as b → ∞ (G4), so f(b)/f(a) → 1/f(a) > 0; ln is continuous there: &nbsp; ln(f(b)/f(a)) → ln(1/f(a)) = −ln f(a).
3. Steps 1 and 2 ([`tendsto_fdr_integral_atTop`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L103)): &nbsp; ∫ₐᵇ g(s)/(C² f(s)) ds → −ln f(a) as b → ∞.

*Part 2: a number is that limit exactly when f(a) = e^(−I).*

4. If the integral tends to I, then I = −ln f(a), since a limit is unique (step 3); f(a) > 0 (G2), so &nbsp; f(a) = e^(ln f(a)) = e^(−I).
5. If f(a) = e^(−I), then &nbsp; −ln f(a) = −ln e^(−I) = I, and step 3 says the integral tends to I.

**Result.** There is an I₀ with ∫ₐᵇ g(s)/(C² f(s)) ds → I₀ as b → ∞; and for every real I: ∫ₐᵇ g(s)/(C² f(s)) ds → I as b → ∞ exactly when f(a) = e^(−I). ∎

**What it means.** The clock rate at any place, compared with the clock at infinite distance, is e^(−I), where I is the integral of f · dr from that place out to infinite distance.

---

## `clock_compare_one_iff_fdr_integral`

Lean proof: [line 89](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L89)

**What it proves.** The clock at a runs slower than A's exactly when the integral of f · dr from a out to infinite distance is positive, at A's rate exactly when it is zero, and faster exactly when it is negative.

**Symbols.**
- s, a, f(s), g(s), C: as in the section above.
- I: the limit of the integral of f · dr from a out to infinite distance.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The clock step: f′(s) = g(s)/C² at every s ≥ a | hypothesis `hstep` |
| G2 | f(s) > 0 at every s ≥ a | hypothesis `hpos` |
| G3 | g(s)/(C² f(s)) is continuous on [a, ∞) | hypothesis `hk` |
| G4 | f(s) → 1 as s → ∞ | hypothesis `hfar` |
| G5 | ∫ₐᵇ g(s)/(C² f(s)) ds → I as b → ∞ | hypothesis `hI` |

**Derivation.**

1. G1 to G5 and [`clock_eq_exp_neg_fdr_integral`](#clock_eq_exp_neg_fdr_integral), the section above: &nbsp; f(a) = e^(−I).
2. e^x < 1 exactly when x < 0: &nbsp; f(a) < 1 ⟺ −I < 0 ⟺ I > 0.
3. e^x = 1 exactly when x = 0: &nbsp; f(a) = 1 ⟺ −I = 0 ⟺ I = 0.
4. e^x > 1 exactly when x > 0: &nbsp; f(a) > 1 ⟺ −I > 0 ⟺ I < 0.

**Result.** (f(a) < 1 ⟺ I > 0) and (f(a) = 1 ⟺ I = 0) and (f(a) > 1 ⟺ I < 0). ∎

**What it means.** A clock runs slower than the clock at infinite distance exactly where the integral of f · dr from it out to infinite distance is positive, at the same rate exactly where that integral is zero, and faster exactly where it is negative.

---

## `clock_lt_one_of_g_pos`

Lean proof: [line 103](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L103)

**What it proves.** If the acceleration that holds an observer on a platform is positive at every place of the path from a out to infinite distance, the clock runs slower than A's at every place of that path.

**Symbols.**
- s, a, f(s), g(s), C: as in the first section.
- r: any place of the path, r ≥ a.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C ≠ 0 | hypothesis `hc` |
| G2 | The clock step: f′(s) = g(s)/C² at every s ≥ a | hypothesis `hstep` |
| G3 | g(s) > 0 at every s ≥ a | hypothesis `hg` |
| G4 | f(s) → 1 as s → ∞ | hypothesis `hfar` |

Neither f > 0 nor the continuity of g/(C² f) is asked.

**Derivation.**

1. f has a derivative at every s ≥ a (G2), so it is continuous on [a, ∞); at every s > a its derivative is g(s)/C² > 0 (G3, and C² > 0 by G1). So f is strictly increasing on [a, ∞) (Mathlib's `strictMonoOn_of_deriv_pos`, the mean value theorem).
2. Take any r ≥ a and any place r′ > r of the path (the Lean takes r′ = r + 1). By step 1: &nbsp; f(r) < f(r′).
3. For every b ≥ r′, f(r′) ≤ f(b) (step 1), and f(b) → 1 as b → ∞ (G4). A limit of values that are all at least f(r′) is at least f(r′) (`ge_of_tendsto`): &nbsp; f(r′) ≤ 1.
4. Steps 2 and 3: &nbsp; f(r) < f(r′) ≤ 1.

**Result.** f(r) < 1 at every r ≥ a. ∎

**What it means.** Wherever the acceleration that holds an observer on a platform is positive all along a path out to infinite distance, every clock on that path runs slower than the clock at infinite distance.

---

## `clock_eq_exp_neg_fdr_integral_path`

Lean proof: [line 138](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L138)

**What it proves.** In any arrangement of energy, along any path from a place out to infinite distance, the integral of f · dr along the path has a limit I, and the clock rate at the place is exactly e^(−I).

**Symbols.**
- E: the places, any real normed space. The three distance coordinates of the documents are one instance; any other number of distance coordinates is another.
- f(x): the clock rate at the place x, compared with the clock of the observer A at infinite distance.
- g(x): the acceleration that holds an observer on a platform at x, as a linear map on directions: g(x)(v) is its part along the direction v.
- γ(s): the place of the path at the parameter s; γ′(s): its velocity; the path starts at γ(a).
- C: the speed of light (`c` in the Lean). The Lean statement puts no condition on it.
- ∫ₐᵇ g(γ(s))(γ′(s))/(C² f(γ(s))) ds: the integral of f · dr along the path from γ(a) to γ(b).
- I: any real number.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | γ has the velocity γ′(s) at every s ≥ a | hypothesis `hγ` |
| G2 | The clock step at every place of the path: at γ(s), s ≥ a, f has the derivative g(γ(s))/C², that is ∇f = g/C² | hypothesis `hstep` |
| G3 | f(γ(s)) > 0 at every s ≥ a | hypothesis `hpos` |
| G4 | g(γ(s))(γ′(s))/(C² f(γ(s))) is continuous on [a, ∞) | hypothesis `hk` |
| G5 | f → 1 at infinite distance: f(x) → 1 as x leaves every compact set of places | hypothesis `hfar` (`cocompact E`) |
| G6 | The path goes out to infinite distance: γ(s) leaves every compact set as s → ∞ | hypothesis `hγfar` |

**Derivation.**

1. The clock rate along the path, s ↦ f(γ(s)), is a composition. Its derivative at every s ≥ a (G1, G2; `HasFDerivAt.comp_hasDerivAt`): &nbsp; (f∘γ)′(s) = g(γ(s))(γ′(s))/C².
2. G5 and G6 together: &nbsp; f(γ(s)) → 1 as s → ∞.
3. So the clock rate f∘γ and the acceleration along the path, s ↦ g(γ(s))(γ′(s)), meet the hypotheses of [`clock_eq_exp_neg_fdr_integral`](#clock_eq_exp_neg_fdr_integral): the clock step (step 1), f∘γ > 0 (G3), the continuity (G4) and the limit 1 (step 2). That result gives the statement.

**Result.** There is an I₀ with ∫ₐᵇ g(γ(s))(γ′(s))/(C² f(γ(s))) ds → I₀ as b → ∞; and for every real I: ∫ₐᵇ g(γ(s))(γ′(s))/(C² f(γ(s))) ds → I as b → ∞ exactly when f(γ(a)) = e^(−I). ∎

**What it means.** For any arrangement of energy and any number of distance coordinates, the clock rate at any place from which a path goes out to infinite distance is e^(−I), where I is the integral of f · dr along that path. No body, centre, shape, number of bodies or region enters the statement.
