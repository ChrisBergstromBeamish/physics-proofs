# Physics proofs for `CountFromConservation.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `static_count_closes_only_without_gravity`

This result covered a specific case: the places r > r₀ along a radius from a centre (or along a path out to infinite distance), a set that reaches out to infinite distance and cannot be bounded. Its general form, for every clock rate, every acceleration and any open set of moments and places, in any arrangement: [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L192). With the fixed number 𝓜 in every observer's law, the clock step and conservation, every clock on the set runs at A's rate and no force acts there.

---

## `not_updated_count_fails`

Lean proof: [line 85](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean#L85)

**What it proves.** Hold the amount of energy at the reading of the observer whose clock runs at f₁, 𝓜/f₁, and do not update it. Read where the clock runs at f₂, it comes to f₂ · 𝓜/f₁ in A's units, which misses 𝓜 by exactly 𝓜(1 − e^(−I)) with I = ln(f₁/f₂); the miss is zero only if f₁ = f₂. The updated reading, 𝓜/f₂, comes to 𝓜 exactly.

**Symbols.**
- 𝓜: the amount of energy in A's units.
- f₁, f₂: the clock rates at any places P₁ and P₂, compared with the far observer A's clock.
- 𝓜/f₁, 𝓜/f₂: the amount of energy as the observer at each place reads it. An energy E read where the clock runs at f comes to f · E in A's units.
- I = ln(f₁/f₂). The Lean file names it the integral of f · dr between P₁ and P₂.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 | `Setting` |
| G2 | f₁ > 0 | hypothesis `h₁` |
| G3 | f₂ > 0 | hypothesis `h₂` |

**Derivation.**

*Part 1: the exact miss.*

1. f₁/f₂ > 0 (G2, G3), so e^(ln(f₁/f₂)) = f₁/f₂, and &nbsp; e^(−I) = f₂/f₁.
2. Take 𝓜 out (f₁ is not zero): &nbsp; 𝓜 − f₂ · (𝓜/f₁) = 𝓜(1 − f₂/f₁).
3. Put step 1 into step 2: &nbsp; 𝓜 − f₂ · (𝓜/f₁) = 𝓜(1 − e^(−I)).

*Part 2: zero only where the clock rates f₁ and f₂ are equal.*

4. If 𝓜(1 − f₂/f₁) = 0, then, 𝓜 not being zero (G1), f₂/f₁ = 1, so &nbsp; f₁ = f₂.
5. If f₁ = f₂, then f₂/f₁ = 1 and &nbsp; 𝓜(1 − 1) = 0.

*Part 3: its size where f₂ ≤ f₁.*

6. f₂ ≤ f₁ gives f₁/f₂ ≥ 1, so &nbsp; I ≥ 0.
7. For every x, e^(−x) ≥ 1 − x. With x = I and step 1: &nbsp; 1 − f₂/f₁ ≤ I.
8. For every x ≥ 0, e^(−x) ≤ 1 − x + x²/2 (`exp_neg_le_quadratic`: the difference 1 − x + x²/2 − e^(−x) is zero at x = 0, and its slope −1 + x + e^(−x) is never below zero, by the inequality of step 7). With x = I and step 1: &nbsp; 1 − f₂/f₁ ≥ I − I²/2.
9. Multiply steps 7 and 8 by 𝓜 > 0 and use step 2: &nbsp; 𝓜 I − 𝓜 I²/2 ≤ 𝓜 − f₂ · (𝓜/f₁) ≤ 𝓜 I.

*Part 4: with the update.*

10. f₂ is not zero (G3): &nbsp; f₂ · (𝓜/f₂) = 𝓜.

**Result.** With I = ln(f₁/f₂):

- 𝓜 − f₂ · (𝓜/f₁) = 𝓜(1 − e^(−I));
- 𝓜 − f₂ · (𝓜/f₁) = 0 exactly when f₁ = f₂;
- if f₂ ≤ f₁, then 𝓜 I − 𝓜 I²/2 ≤ 𝓜 − f₂ · (𝓜/f₁) ≤ 𝓜 I;
- f₂ · (𝓜/f₂) = 𝓜. ∎

**What it means.** A reading of the amount of energy that is carried from an observer to another without an update does not keep the amount of energy, wherever the clocks at P₁ and P₂ run at different rates. The reading that is updated to each observer keeps it exactly.

---

## `function_keeps_count`

This result covered a specific case: the law of gravity around a centre, on the region r > L named by L (there is no difference between inside and outside L). Its first part, for every clock rate, any set of moments and places and any arrangement: every observer's law holding 𝓜/f conserves the amount of energy ([`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L158)). Its second part, the holding force in A's units with the law of gravity each observer writes, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean).
