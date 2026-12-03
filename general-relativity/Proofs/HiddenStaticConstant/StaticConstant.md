# Physics proofs for `StaticConstant.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `static_constant_clock`

Lean proof: [line 37](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean#L37)

**What it proves.** Put the one fixed number 𝓜 into every observer's law of gravity, so that g(r) = G𝓜/r². Then the clock step has a solution that runs at A's rate in the limit r → ∞, and only one: f(r) = 1 − L/(2r).

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The one fixed number: the amount of energy in the law of gravity is 𝓜 at every r | `staticConstant` |
| G3 | The clock step: f′(r) = g(r)/C² at every r > r₀ | `ClockStep` |
| G4 | The law of gravity with G2 in it: g(r) = G𝓜/r² at every r > r₀ | `LawOfGravity` |
| G5 | The clock runs at A's rate in the limit: f(r) → 1 as r → ∞ | `FarNormalized` |
| G6 | The clock that the result names: 1 − L/(2r) | `staticClock` |
| G7 | In part 2: r₀ ≥ 0, and f and g are any two functions that meet G3, G4 and G5 | the hypotheses of the statement's second half |

**Derivation.**

*Part 1: the clock 1 − L/(2r) is a solution, with r₀ = 0.*

1. By `hasDerivAt_staticClock`, at every r > 0: &nbsp; (1 − L/(2r))′ = (G𝓜/r²)/C². With g(r) = G𝓜/r² this is G3.
2. g(r) = G𝓜/r² is G4 as it stands.
3. By `tendsto_staticClock`: &nbsp; 1 − L/(2r) → 1 in the limit r → ∞, which is G5.

*Part 2: it is the only one.*

4. Take r₀, f and g as in G7. Put G4 into G3: &nbsp; f′(r) = (G𝓜/r²)/C² at every r > r₀.
5. Every r > r₀ is above zero (G7), so by step 1 the clock 1 − L/(2r) has the same slope there.
6. Both tend to 1 in the limit r → ∞ (G5 and step 3).
7. The same slope at every r > r₀ and the same limit (`eqOn_of_hasDerivAt_of_tendsto`): &nbsp; f(r) = 1 − L/(2r) at every r > r₀.

**Result.** The clock 1 − L/(2r), with g(r) = G𝓜/r², meets the clock step and the law of gravity with 𝓜 in it at every r > 0, and it tends to 1 in the limit r → ∞. And for every r₀ ≥ 0, every f and g that meet the clock step and that law at every r > r₀, with f(r) → 1 in the limit r → ∞, have f(r) = 1 − L/(2r) at every r > r₀. ∎

**What it means.** One fixed number in every observer's law of gravity gives one clock and no other: 1 − L/(2r). The premise of general relativity this bears on: one number for the amount of energy, the same in every observer's law of gravity.

---

## `static_constant_count_in_A`

Lean proof: [line 58](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean#L58)

**What it proves.** The one fixed number 𝓜, converted to A's units with the clock that it gives, is 𝓜 · (1 − L/(2r)). That is below 𝓜 at every r > 0, and it is a different amount at every distance.

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | The one fixed number: m(r) = 𝓜 at every r | `staticConstant` |
| G4 | The clock that the one fixed number gives: f(r) = 1 − L/(2r) | `staticClock` |
| G5 | r > 0 | hypothesis `hr` |

**Derivation.**

1. Convert G3 to A's units with G2 and G4: &nbsp; f(r) · m(r) = (1 − L/(2r)) · 𝓜 = 𝓜 · (1 − L/(2r)).
2. L > 0 (`L_pos`) and r > 0 (G5), so L/(2r) > 0; and 𝓜 > 0 (G1). So: &nbsp; 𝓜 · (1 − L/(2r)) = 𝓜 − 𝓜 · L/(2r) < 𝓜.
3. Take two distances 0 < x < y. Then L/(2y) < L/(2x), so: &nbsp; 𝓜 · (1 − L/(2x)) < 𝓜 · (1 − L/(2y)).

**Result.** At every r > 0: f(r) · m(r) = 𝓜 · (1 − L/(2r)), and f(r) · m(r) < 𝓜. And f(r) · m(r) grows strictly with r on r > 0, so it is a different amount at every distance. ∎

**What it means.** With the one fixed number in every observer's law of gravity, the amount of energy in A's units is too small at every distance and a different amount at every distance: it is not constant. The premise of general relativity this bears on: one number for the amount of energy, the same in every observer's law of gravity.

---

## `static_constant_missing_share`

Lean proof: [line 79](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean#L79)

**What it proves.** The one fixed number 𝓜 is the share f(r) of the amount of energy as the observer at r reads it, 𝓜/f(r). The rest of that reading, the share 1 − f(r), is not in it.

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock. Here it is any clock.
- 𝓜: the amount of energy in A's units.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 | `Setting` |
| G2 | The amount of energy as the observer at r reads it: 𝓜/f(r) | `countRead` |
| G3 | f(r) ≠ 0 | hypothesis `hf` |

**Derivation.**

1. f(r) is not zero (G3), so it cancels: &nbsp; f(r) · (𝓜/f(r)) = 𝓜.
2. Take 𝓜 from the reading and use step 1: &nbsp; 𝓜/f(r) − 𝓜 = 𝓜/f(r) − f(r) · (𝓜/f(r)) = (1 − f(r)) · (𝓜/f(r)).

**Result.** 𝓜 = f(r) · (𝓜/f(r)), and 𝓜/f(r) − 𝓜 = (1 − f(r)) · (𝓜/f(r)). ∎

**What it means.** An observer who writes 𝓜 in the law of gravity, where conservation requires the reading 𝓜/f(r) (`countCloses_iff_law_holds_countRead`), leaves out the share 1 − f(r) of the amount of energy as that observer reads it.

---

## `static_constant_clock_differs`

Lean proof: [line 87](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean#L87)

**What it proves.** At every place outside L, the clock that the reading 𝓜/f gives, √(1 − L/r), runs slower than the clock that the one fixed number gives, 1 − L/(2r).

**Symbols.**
- r: the distance from the centre. The proof covers every r > L.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².
- t = L/(2r): a short name used in the derivation.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The clock that the amount of energy as each observer reads it gives: √(1 − L/r) | `fdrClock` |
| G3 | The clock that the one fixed number gives: 1 − L/(2r) | `staticClock` |
| G4 | r > L | hypothesis `hr` |

**Derivation.**

1. L > 0 (`L_pos`) and r > L (G4), so r > 0. With t = L/(2r): &nbsp; 0 < t < 1/2, and L/r = 2t.
2. The claim is now: &nbsp; √(1 − 2t) < 1 − t.
3. 1 − t > 0 (step 1). A root is below a number greater than zero exactly when what is under the root is below that number's square (`Real.sqrt_lt'`). So the claim is: &nbsp; 1 − 2t < (1 − t)².
4. (1 − t)² = 1 − 2t + t², and t² > 0 (step 1).

**Result.** √(1 − L/r) < 1 − L/(2r) at every r > L. ∎

**What it means.** The one fixed number and the reading 𝓜/f give different clocks at every place outside L, so one measured clock rate, with L known, tells them apart. Schwarzschild's solution has the slower clock, √(1 − L/r), outside one body: the solution carries the variable 𝓜/f there, not the fixed number.

---

## `static_constant_instance`

Lean proof: [line 102](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/StaticConstant.lean#L102)

**What it proves.** At r = 2L the one fixed number gives the clock rate 3/4, the amount of energy as each observer reads it gives the clock rate √(1/2), and the fixed number comes to (3/4) · 𝓜 in A's units.

**Symbols.**
- r: the distance from the centre. Here r = 2L.
- f(r): the clock rate at r, compared with the far observer A's clock.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The clock that the one fixed number gives: 1 − L/(2r) | `staticClock` |
| G3 | The clock that the amount of energy as each observer reads it gives: √(1 − L/r) | `fdrClock` |
| G4 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G5 | The one fixed number: m(r) = 𝓜 at every r | `staticConstant` |

**Derivation.**

1. L is not zero (`L_pos`). Put r = 2L into G2: &nbsp; 1 − L/(2 · 2L) = 1 − 1/4 = 3/4.
2. Put r = 2L into G3: &nbsp; √(1 − L/(2L)) = √(1 − 1/2) = √(1/2).
3. Convert G5 to A's units with G4 and the clock of step 1: &nbsp; f(2L) · m(2L) = (3/4) · 𝓜.

**Result.** At r = 2L: 1 − L/(2r) = 3/4; √(1 − L/r) = √(1/2); and, for the one fixed number with its clock, f(r) · m(r) = (3/4) · 𝓜. ∎

**What it means.** At twice L the fixed number's clock runs at 3/4 where the other clock runs at √(1/2), and one quarter of the amount of energy is missing in A's units.
