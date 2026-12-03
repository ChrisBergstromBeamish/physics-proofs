# Physics proofs for `FunctionPutBack.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `hasDerivAt_fdrClock`

Lean proof: [line 32](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean#L32)

**What it proves.** The clock √(1 − L/r) has the slope (L/r²)/(2√(1 − L/r)) at every r > L.

**Symbols.**
- r: the distance from the centre. The proof covers every r > L.
- f(r): the clock rate at r, compared with the far observer A's clock.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The clock: f(r) = √(1 − L/r) | `fdrClock` |
| G3 | r > L | hypothesis `hr` |

**Derivation.**

1. L > 0 (`L_pos`) and r > L (G3), so r > 0 and L/r < 1: &nbsp; 1 − L/r > 0.
2. By `hasDerivAt_one_sub_div` (r is not zero): &nbsp; (1 − L/r)′ = L/r².
3. The slope of a root is the slope of what is under it, divided by twice the root, where the root is not zero (step 1): &nbsp; (√(1 − L/r))′ = (L/r²)/(2√(1 − L/r)).

**Result.** f′(r) = (L/r²)/(2√(1 − L/r)) at every r > L. ∎

**What it means.** With L = 2G𝓜/C² this slope is G · (𝓜/f(r))/(C² r²). It is the clock step with the amount of energy as the observer at r reads it, 𝓜/f(r), in the law of gravity.

---

## `tendsto_fdrClock`

Lean proof: [line 40](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean#L40)

**What it proves.** The clock √(1 − L/r) tends to 1 in the limit r → ∞.

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The clock: f(r) = √(1 − L/r) | `fdrClock` |
| G3 | A clock runs at A's rate in the limit when f(r) → 1 as r → ∞ | `FarNormalized` |

**Derivation.**

1. As r grows without bound, L/r → 0, so: &nbsp; 1 − L/r → 1 − 0 = 1.
2. The root is continuous at 1: &nbsp; √(1 − L/r) → √1 = 1.

**Result.** √(1 − L/r) → 1 in the limit r → ∞ (`FarNormalized`). ∎

**What it means.** The clock that the amount of energy as each observer reads it gives runs at A's rate in the limit r → ∞.

---

## `function_clock`

Lean proof: [line 50](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean#L50)

**What it proves.** Put the amount of energy as each observer reads it, 𝓜/f(r), into that observer's law of gravity. Then the clock √(1 − L/r) meets the clock step outside L and runs at A's rate in the limit r → ∞, and every clock that does so and is greater than zero outside L has f(r)² = 1 − L/r.

**Symbols.**
- r: the distance from the centre. The proof covers every r > L.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The amount of energy as the observer at r reads it: 𝓜/f(r) | `countRead` |
| G3 | The clock step: f′(r) = g(r)/C² at every r > L | `ClockStep` |
| G4 | The law of gravity with G2 in it: g(r) = G · (𝓜/f(r))/r² at every r > L | `LawOfGravity` |
| G5 | The clock runs at A's rate in the limit: f(r) → 1 as r → ∞ | `FarNormalized` |
| G6 | The clock that the result names: √(1 − L/r) | `fdrClock` |
| G7 | In part 2: f and g are any two functions that meet G3, G4 and G5, with f(r) > 0 at every r > L | the hypotheses of the statement's second half |

**Derivation.**

*Part 1: the clock √(1 − L/r) is a solution.*

1. Write f(r) = √(1 − L/r) and g(r) = G · (𝓜/f(r))/r². That is G4 as it stands.
2. By `hasDerivAt_fdrClock`, at every r > L: &nbsp; f′(r) = (L/r²)/(2√(1 − L/r)) = L/(2r² · f(r)).
3. Put in L = 2G𝓜/C² (G1): &nbsp; f′(r) = G𝓜/(C² r² · f(r)) = g(r)/C², which is G3.
4. By `tendsto_fdrClock`: &nbsp; f(r) → 1 in the limit r → ∞, which is G5.

*Part 2: every solution has f² = 1 − L/r.*

5. Take f and g as in G7, and any r > L. By G3, the slope of f² is: &nbsp; (f²)′(r) = 2 · f(r) · g(r)/C².
6. Put in G4. f(r) is not zero (G7), so it cancels: &nbsp; (f²)′(r) = 2G𝓜/(C² r²) = L/r².
7. By `hasDerivAt_one_sub_div` (r is not zero), 1 − L/r has the same slope: &nbsp; (1 − L/r)′ = L/r².
8. By G5, f(r)² → 1² = 1; and 1 − L/r → 1. The same limit.
9. The same slope at every r > L and the same limit (`eqOn_of_hasDerivAt_of_tendsto`): &nbsp; f(r)² = 1 − L/r.

**Result.** The clock √(1 − L/r), with g(r) = G · (𝓜/√(1 − L/r))/r², meets the clock step and the law of gravity with 𝓜/f in it at every r > L, and it tends to 1 in the limit r → ∞. And every f and g that meet the clock step and that law at every r > L, with f(r) > 0 there and f(r) → 1 in the limit r → ∞, have f(r)² = 1 − L/r at every r > L. ∎

**What it means.** With the amount of energy as each observer reads it in that observer's law of gravity, the clock outside L is fixed: f² = 1 − L/r. Schwarzschild's solution has this clock outside one body, so the solution carries the variable 𝓜/f there, and the agreement belongs to the variable.

---

## `function_counted_force_is_newton`

Lean proof: [line 90](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/FunctionPutBack.lean#L90)

**What it proves.** With the amount of energy as each observer reads it, 𝓜/f(r), in that observer's law of gravity, the holding force in A's units is Newton's law with 𝓜 at every place outside L: f(r) · g(r) = G𝓜/r².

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
| G2 | The amount of energy as the observer at r reads it: 𝓜/f(r) | `countRead` |
| G3 | f(r) > 0 at every r > L | hypothesis `hpos` |
| G4 | The observer's law of gravity has that reading in it: g(r) = G · (𝓜/f(r))/r² at every r > L | `LawOfGravity`, hypothesis `hlaw` |

**Derivation.**

1. Take any r > L. By G3, f(r) is not zero.
2. Multiply G4 by f(r): &nbsp; f(r) · g(r) = f(r) · G · (𝓜/f(r))/r².
3. Cancel f(r) (step 1): &nbsp; f(r) · g(r) = G𝓜/r².

**Result.** f(r) · g(r) = G𝓜/r² at every r > L. ∎

**What it means.** With the variable 𝓜/f in every observer's law of gravity, the holding force in A's units is Newton's law with the one amount 𝓜, at every place outside L.
