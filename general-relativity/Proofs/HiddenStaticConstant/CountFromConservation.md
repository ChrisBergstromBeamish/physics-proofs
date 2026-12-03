# Physics proofs for `CountFromConservation.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `static_count_closes_only_without_gravity`

Lean proof: [line 201](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean#L201)

**What it proves.** Write the amount of energy as one fixed number, 𝓜, in every observer's law of gravity. If energy is conserved, then every clock runs at the same rate and no force acts, at every place.

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- 𝓜: the amount of energy in A's units. C: the speed of light.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 and C > 0 | `Setting` |
| G2 | The one fixed number: m(r) = 𝓜 at every r | `staticConstant` |
| G3 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G4 | Conserved: f(r) · m(r) = 𝓜 at every r > r₀ | `CountCloses`, hypothesis `hcount` |
| G5 | The clock changes with height as the force sets it: f′(r) = g(r)/C² at every r > r₀ | `ClockStep`, hypothesis `hstep` |

**Derivation.**

1. Put G2 into G4: &nbsp; f(r) · 𝓜 = 𝓜.
2. Move everything to one side: &nbsp; (f(r) − 1) · 𝓜 = 0.
3. 𝓜 is not zero (G1), so &nbsp; f(r) = 1, at every r > r₀.
4. f is the same number at every r > r₀, so its slope is zero there: &nbsp; f′(r) = 0.
5. Put that into G5: &nbsp; g(r)/C² = 0.
6. C is not zero (G1), so &nbsp; g(r) = 0, at every r > r₀.

**Result.** f(r) = 1 and g(r) = 0 at every r > r₀. ∎

**What it means.** One fixed number for every observer keeps the amount of energy constant only where no observer needs a force to stay in place. Wherever gravity acts, the fixed number and conservation cannot both hold.

---

## `not_updated_count_fails`

Lean proof: [line 85](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean#L85)

**What it proves.** Hold the amount of energy at the reading of the observer whose clock runs at f₁, 𝓜/f₁, and do not update it. Read where the clock runs at f₂, it comes to f₂ · 𝓜/f₁ in A's units, which misses 𝓜 by exactly 𝓜(1 − e^(−I)) with I = ln(f₁/f₂); the miss is zero only if f₁ = f₂. The updated reading, 𝓜/f₂, comes to 𝓜 exactly.

**Symbols.**
- 𝓜: the amount of energy in A's units.
- f₁, f₂: the clock rates at two places, compared with the far observer A's clock.
- 𝓜/f₁, 𝓜/f₂: the amount of energy as the observer at each place reads it. An energy E read where the clock runs at f comes to f · E in A's units.
- I = ln(f₁/f₂). The Lean file names it the integral of f · dr between the two places.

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

*Part 2: zero only where the two clock rates are equal.*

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

**What it means.** A reading of the amount of energy that is carried from one observer to another without an update does not keep the amount of energy, wherever the two clocks run at different rates. The reading that is updated to each observer keeps it exactly.

---

## `function_keeps_count`

Lean proof: [line 254](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean#L254)

**What it proves.** Write the amount of energy in each observer's law of gravity as that observer reads it, 𝓜/f(r). Then energy is conserved at every place outside L, and the force that holds a test body in place, in A's units, is Newton's law with the whole amount 𝓜.

**Symbols.**
- r: the distance from the centre. The proof covers every r > L.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- f(r) · g(r): the force that holds a test body in place at r, per unit of the body's rest energy over C², in A's units.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | The amount of energy as the observer at r reads it: 𝓜/f(r) | `countRead` |
| G4 | f(r) > 0 at every r > L | hypothesis `hpos` |
| G5 | The observer's law of gravity holds that reading: g(r) = G · (𝓜/f(r))/r² at every r > L | `LawOfGravity`, hypothesis `hlaw` |

**Derivation.**

1. Take any r > L. By G4, f(r) is not zero.
2. Convert the reading G3 to A's units with G2 (`toA_countRead`): &nbsp; f(r) · (𝓜/f(r)) = 𝓜.
3. Multiply G5 by f(r) (`function_counted_force_is_newton`): &nbsp; f(r) · g(r) = f(r) · G · (𝓜/f(r))/r².
4. Cancel f(r) (step 1): &nbsp; f(r) · g(r) = G𝓜/r².

**Result.** At every r > L: f(r) · (𝓜/f(r)) = 𝓜, which is conservation as the Lean defines it (`CountCloses`); and f(r) · g(r) = G𝓜/r². ∎

**What it means.** With the amount of energy as each observer reads it in that observer's law of gravity, the amount of energy is the same at every place outside L, and the holding force in A's units is Newton's law with the whole amount 𝓜. The function of the observer keeps what the one fixed number of the first section cannot.
