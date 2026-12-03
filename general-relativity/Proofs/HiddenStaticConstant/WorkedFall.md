# Physics proofs for `WorkedFall.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `frozen_reading_breaks_count`

Lean proof: [line 35](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean#L35)

**What it proves.** A body is let go where the clock rate is f₁ and is read lower down, where the clock rate is f₂. With its reading frozen at the value of the start, the body's energy in A's units comes out below f₁, by exactly f₂ · (e^I − 1 − I) with I = ln(f₁/f₂).

**Symbols.**
- f₁, f₂: the clock rates where the body is let go and where it is read, compared with the far observer A's clock.
- I = ln(f₁/f₂): the integral of f · dr of the fall, per unit of the body's energy (`fall_integral`).
- A reading γ of the body's energy, per unit of its rest energy, taken where the clock runs at f, comes to γ · f in A's units. The body is let go at rest: its reading is 1 and its energy in A's units is f₁.
- 1 + I: the body's reading at the lower place when the reading is frozen at the value of the start. The reading that is updated at every step is e^I (`compounded_reading_keeps_count`).

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | f₂ > 0 | hypothesis `h₂` |
| G2 | f₂ < f₁ | hypothesis `h₁₂` |

**Derivation.**

1. By G1 and G2, f₁ > 0, so f₁/f₂ > 0 and: &nbsp; e^I = e^(ln(f₁/f₂)) = f₁/f₂.
2. By G2, f₁/f₂ > 1, so: &nbsp; I = ln(f₁/f₂) > 0. In particular I is not zero.
3. For every x that is not zero, x + 1 < e^x (`Real.add_one_lt_exp`). With x = I and step 1: &nbsp; I + 1 < f₁/f₂.
4. Multiply by f₂ > 0 (G1): &nbsp; (1 + I) · f₂ < f₁.
5. By step 1, f₂ · e^I = f₁. So: &nbsp; f₁ − (1 + I) · f₂ = f₂ · e^I − f₂ − f₂ · I = f₂ · (e^I − 1 − I).

**Result.** With I = ln(f₁/f₂): (1 + I) · f₂ < f₁, and f₁ − (1 + I) · f₂ = f₂ · (e^I − 1 − I). ∎

**What it means.** A reading that is frozen at one observer's value while the body falls leaves the body's energy too small at the lower place, in every fall between two different clock rates. The amount that is missing is exactly f₂ · (e^I − 1 − I), per unit of the body's rest energy.

---

## `compounded_reading_keeps_count`

Lean proof: [line 54](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean#L54)

**What it proves.** With the reading updated at every step of the fall, the body's reading at the lower place is e^I with I = ln(f₁/f₂), and its energy in A's units is f₁ exactly, as at the start.

**Symbols.**
- f₁, f₂: the clock rates where the body is let go and where it is read, compared with the far observer A's clock.
- I = ln(f₁/f₂): the integral of f · dr of the fall, per unit of the body's energy (`fall_integral`).
- e^I: the body's reading at the lower place, per unit of its rest energy, when the reading is updated at every step. It comes to e^I · f₂ in A's units.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | f₁ > 0 | hypothesis `h₁` |
| G2 | f₂ > 0 | hypothesis `h₂` |

**Derivation.**

1. f₁/f₂ > 0 (G1, G2), so: &nbsp; e^I = e^(ln(f₁/f₂)) = f₁/f₂.
2. f₂ is not zero (G2), so it cancels: &nbsp; e^I · f₂ = (f₁/f₂) · f₂ = f₁.

**Result.** e^(ln(f₁/f₂)) · f₂ = f₁. ∎

**What it means.** The reading that is updated at every step keeps the body's energy in A's units exactly, in every fall.

---

## `not_frozenReadingKeepsCount`

Lean proof: [line 60](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean#L60)

**What it proves.** The statement "there is a fall between two different clock rates in which the reading frozen at the start keeps the body's energy" is false.

**Symbols.**
- f₁, f₂: the clock rates where the body is let go and where it is read, compared with the far observer A's clock.
- (1 + ln(f₁/f₂)) · f₂: the body's energy in A's units at the lower place, per unit of its rest energy, with the reading frozen at the value of the start. At the start it is f₁.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | The statement that is examined, never assumed: there are f₁ and f₂ with 0 < f₂ < f₁ and (1 + ln(f₁/f₂)) · f₂ = f₁ | `FrozenReadingKeepsCount` |

**Derivation.**

1. Suppose G1 holds for some f₁ and f₂ with 0 < f₂ < f₁.
2. For those two, `frozen_reading_breaks_count`, the first section, gives: &nbsp; (1 + ln(f₁/f₂)) · f₂ < f₁.
3. A number is not below itself, so step 2 and the equality in G1 cannot both hold.

**Result.** There are no f₁ and f₂ with 0 < f₂ < f₁ and (1 + ln(f₁/f₂)) · f₂ = f₁. ∎

**What it means.** A reading frozen at one observer's value never keeps the amount of energy constant, in any fall between two different clock rates.

---

## `fall_integral`

Lean proof: [line 68](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean#L68)

**What it proves.** For 0 < L < r₂ ≤ r₁, the integral of (L/2)/(r(r − L)) from r₂ to r₁ is ln(f(r₁)/f(r₂)), with f(r) = √(1 − L/r).

**Symbols.**
- r: the distance from the centre. r₁ and r₂: the upper and the lower end of the fall.
- L: a length greater than zero. In this folder L = 2G𝓜/C².
- f(r) = √(1 − L/r): the clock rate at r, compared with the far observer A's clock.
- (L/2)/(r(r − L)) dr: one step of the integral of f · dr of the fall, per unit of the body's energy. It is g · dℓ/C², with the acceleration g = G𝓜/(f · r²) and the ruler dℓ = dr/f.
- ∫[r₂ → r₁] … dr: the integral over r from r₂ to r₁.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | L > 0 | hypothesis `hL` |
| G2 | L < r₂ | hypothesis `h₂` |
| G3 | r₂ ≤ r₁ | hypothesis `h₁₂` |

**Derivation.**

1. Every r from r₂ to r₁ is above L (G2, G3), so r > 0 (G1), L/r < 1 and: &nbsp; 1 − L/r > 0.
2. The slope of 1 − L/r is L/r² (`hasDerivAt_one_sub_div`). So the slope of its root is: &nbsp; (√(1 − L/r))′ = (L/r²)/(2√(1 − L/r)).
3. The slope of the logarithm of the root is that, divided by the root: &nbsp; (ln √(1 − L/r))′ = (L/r²)/(2(1 − L/r)) = (L/2)/(r(r − L)).
4. r(r − L) is not zero from r₂ to r₁ (step 1), so (L/2)/(r(r − L)) is continuous there. The integral of a slope is the change: &nbsp; ∫[r₂ → r₁] (L/2)/(r(r − L)) dr = ln √(1 − L/r₁) − ln √(1 − L/r₂).
5. Both roots are greater than zero (step 1), so the difference of the two logarithms is the logarithm of the ratio.

**Result.** ∫[r₂ → r₁] (L/2)/(r(r − L)) dr = ln(√(1 − L/r₁)/√(1 − L/r₂)), for 0 < L < r₂ ≤ r₁. ∎

**What it means.** The integral of f · dr of a fall is the logarithm of the ratio of the clock rates at its two ends: I = ln(f(r₁)/f(r₂)). This is the I of the three sections above.

---

## `worked_fall_instance`

Lean proof: [line 117](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/WorkedFall.lean#L117)

**What it proves.** Take L = 1000 and a body that is let go at rest at r = 2000, where its energy in A's units is f(2000) = √(1/2), and read at r = 1100. With the reading frozen at the start its energy comes to (1 + I) · f(1100), between 0.5585 and 0.5586; with the reading updated at every step it is f(2000) exactly.

**Symbols.**
- f(r) = √(1 − 1000/r): the clock rate at r, compared with the far observer A's clock, with L = 1000.
- I = ln(f(2000)/f(1100)): the integral of f · dr of the fall, per unit of the body's energy (`fall_integral`).
- (1 + I) · f(1100): the body's energy in A's units at r = 1100, per unit of its rest energy, with the reading frozen at the value of the start.
- e^I · f(1100): the same, with the reading updated at every step.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | f(r) = √(1 − 1000/r) | `let f` in the statement |
| G2 | I = ln(f(2000)/f(1100)) | `let I` in the statement |

The Lean statement has no hypothesis: G1 and G2 are the two names that it sets.

**Derivation.**

*Part 1: the two clock rates.*

1. By G1: &nbsp; f(2000) = √(1 − 1000/2000) = √(1/2), and f(1100) = √(1 − 1000/1100) = √(1/11). Both are greater than zero.
2. 0.70710² = 0.49999041 < 1/2 < 0.5000186944 = 0.70712², so: &nbsp; 0.70710 < f(2000) < 0.70712.
3. 0.30151² = 0.0909082801 < 1/11 < 0.0909143104 = 0.30152², so: &nbsp; 0.30151 < f(1100) < 0.30152.

*Part 2: the integral.*

4. By G2 and step 1: &nbsp; I = ln √(1/2) − ln √(1/11) = (ln 11 − ln 2)/2.
5. ln 11 = ln(11/8) + 3 · ln 2, so: &nbsp; I = ln 2 + ln(11/8)/2.
6. From Mathlib (`Real.log_two_gt_d9`, `Real.log_two_lt_d9`): &nbsp; 0.6931471803 < ln 2 < 0.6931471808.
7. ln(11/8) = −ln(1 − 3/11), and −ln(1 − x) = x + x²/2 + x³/3 + … . The first 14 terms at x = 3/11, with what is left out being at most (3/11)¹⁵/(1 − 3/11), give (`log_eleven_eighths_bounds`): &nbsp; 0.3184537 < ln(11/8) < 0.3184538.
8. Put steps 6 and 7 into step 5: &nbsp; 0.85237 < 0.8523740303 < I < 0.8523740808 < 0.85238.

*Part 3: the reading frozen at the start.*

9. By the lower ends of steps 3 and 8: &nbsp; (1 + I) · f(1100) > 1.85237 · 0.30151 = 0.5585080787 > 0.5585.
10. By the upper ends of steps 3 and 8: &nbsp; (1 + I) · f(1100) < 1.85238 · 0.30152 = 0.5585296176 < 0.5586.

*Part 4: the reading updated at every step.*

11. Both clock rates are greater than zero (step 1), so `compounded_reading_keeps_count` gives: &nbsp; e^I · f(1100) = f(2000).

**Result.** With f(r) = √(1 − 1000/r) and I = ln(f(2000)/f(1100)):

- 0.85237 < I < 0.85238;
- 0.70710 < f(2000) < 0.70712;
- 0.5585 < (1 + I) · f(1100) < 0.5586;
- e^I · f(1100) = f(2000). ∎

**What it means.** In this fall the body starts with √(1/2) of its rest energy in A's units, a number between 0.70710 and 0.70712. The reading frozen at the start leaves it between 0.5585 and 0.5586 at r = 1100; the reading updated at every step keeps √(1/2) exactly.
