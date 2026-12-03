# Physics proofs for `Basic.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/Basic.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `L_pos`

Lean proof: [line 105](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L105)

**What it proves.** The length L = 2G𝓜/C² is greater than zero.

**Symbols.**
- 𝓜: the amount of energy, in the units of the far observer A. G: Newton's constant. C: the speed of light.
- L: the amount of energy written as a length.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0 | `Setting` |
| G2 | L = 2G𝓜/C² | `Setting.L` |

**Derivation.**

1. G and 𝓜 are greater than zero (G1): &nbsp; 2G𝓜 > 0.
2. C is greater than zero (G1): &nbsp; C² > 0.
3. A number greater than zero, divided by a number greater than zero (G2): &nbsp; L = 2G𝓜/C² > 0.

**Result.** L > 0. ∎

**What it means.** Every amount of energy greater than zero has a length L greater than zero.

---

## `toA_countRead`

Lean proof: [line 112](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L112)

**What it proves.** The amount of energy as the observer at r reads it, 𝓜/f(r), comes to 𝓜 when it is converted to A's units.

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock.
- 𝓜: the amount of energy in A's units.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 | `Setting` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | The amount of energy as the observer at r reads it: 𝓜/f(r) | `countRead` |
| G4 | f(r) ≠ 0 | hypothesis `hf` |

**Derivation.**

1. Convert the reading G3 to A's units with G2: &nbsp; f(r) · (𝓜/f(r)).
2. f(r) is not zero (G4), so it cancels: &nbsp; f(r) · (𝓜/f(r)) = 𝓜.

**Result.** f(r) · (𝓜/f(r)) = 𝓜. ∎

**What it means.** An observer whose clock runs at the rate f reads the amount of energy as 𝓜/f. Converted to A's units, that reading is 𝓜 exactly.

---

## `clockStep_of_logStep`

Lean proof: [line 118](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L118)

**What it proves.** If ln f changes with r at the rate (g/C²) · (1/f), then f changes with r at the rate g/C².

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- C: the speed of light.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | C > 0 | `Setting` |
| G2 | f(r) > 0 at every r > r₀ | hypothesis `hpos` |
| G3 | The slope of ln f: (ln f)′(r) = (g(r)/C²) · (1/f(r)) at every r > r₀ | hypothesis `hlog` |

**Derivation.**

1. Take any r > r₀. The slope of e^u is e^u times the slope of u. With u = ln f and G3, the slope of e^(ln f(x)) at r is: &nbsp; e^(ln f(r)) · (g(r)/C²) · (1/f(r)).
2. At every x > r₀, f(x) > 0 (G2), so e^(ln f(x)) = f(x). The places x > r₀ surround r, so f has the same slope at r: &nbsp; f′(r) = e^(ln f(r)) · (g(r)/C²) · (1/f(r)).
3. e^(ln f(r)) = f(r) (G2): &nbsp; f′(r) = f(r) · (g(r)/C²) · (1/f(r)).
4. f(r) is not zero (G2), so it cancels: &nbsp; f′(r) = g(r)/C².

**Result.** f′(r) = g(r)/C² at every r > r₀, which is the clock step as the Lean defines it (`ClockStep`). ∎

**What it means.** The clock step can be written per unit of the observer's own ruler, d ln f = g · dℓ/C² with dℓ = dr/f, or per unit of r, f′ = g/C². The two are one statement.

---

## `count_fixes_clock_ratio`

Lean proof: [line 135](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L135)

**What it proves.** If a body's reading times the clock rate is the same at two places, γ₁ · f₁ = γ₂ · f₂, then the two clock rates are in the inverse ratio of the two readings: f₂/f₁ = γ₁/γ₂.

**Symbols.**
- f₁, f₂: the clock rates at two places, compared with the far observer A's clock.
- γ₁, γ₂: the energy of one body as the observer at each place reads it, per unit of the body's rest energy.
- γ · f: the body's energy in A's units, per unit of its rest energy.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | γ₂ ≠ 0 | hypothesis `hγ₂` |
| G2 | f₁ ≠ 0 | hypothesis `hf₁` |
| G3 | The body's energy in A's units is the same at the two places: γ₁ · f₁ = γ₂ · f₂ | hypothesis `hcount` |

**Derivation.**

1. f₁ and γ₂ are not zero (G1, G2), so f₂/f₁ = γ₁/γ₂ says the same as: &nbsp; f₂ · γ₂ = γ₁ · f₁.
2. That is G3.

**Result.** f₂/f₁ = γ₁/γ₂. ∎

**What it means.** Conservation of a body's energy fixes the ratio of the clock rates at two places: it is the inverse ratio of the body's readings there.

---

## `eqOn_of_hasDerivAt_of_tendsto`

Lean proof: [line 142](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L142)

**What it proves.** Two functions that have the same slope at every r > a and the same limit as r → ∞ are equal at every r > a.

**Symbols.**
- r: the distance from the centre. The proof covers every r > a.
- u(r), v(r): two functions of r. In this folder they are two clocks, or the same power of two clocks.
- w(r): the slope that the two have in common. l: the limit that the two have in common.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | u′(r) = w(r) at every r > a | hypothesis `hu` |
| G2 | v′(r) = w(r) at every r > a | hypothesis `hv` |
| G3 | u(r) → l in the limit r → ∞ | hypothesis `hul` |
| G4 | v(r) → l in the limit r → ∞ | hypothesis `hvl` |

**Derivation.**

1. Take the difference. By G1 and G2 its slope at every r > a is: &nbsp; (u − v)′(r) = w(r) − w(r) = 0.
2. The places r > a are one open interval, and a function whose slope is zero on such an interval is one number there (`IsOpen.is_const_of_deriv_eq_zero`): &nbsp; u(x) − v(x) = u(y) − v(y) for all x > a and y > a.
3. By G3 and G4: &nbsp; u(y) − v(y) → l − l = 0 in the limit y → ∞.
4. Fix r > a. By step 2, u(y) − v(y) is the number u(r) − v(r) at every y > a, so: &nbsp; u(y) − v(y) → u(r) − v(r) in the limit y → ∞.
5. A limit is one number, so steps 3 and 4 agree: &nbsp; u(r) − v(r) = 0.

**Result.** u(r) = v(r) at every r > a. ∎

**What it means.** A clock is fixed at every place by its slope at every place and its value in the limit r → ∞. This is the step by which each clock of this folder is shown to be the only one.

---

## `hasDerivAt_one_sub_div`

Lean proof: [line 170](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L170)

**What it proves.** The function 1 − L/r has the slope L/r² at every r that is not zero.

**Symbols.**
- r: the distance from the centre.
- L: any number. In this folder it is the length 2G𝓜/C², or a multiple of it.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | r ≠ 0 | hypothesis `hx` |

**Derivation.**

1. 1/r has the slope −1/r² where r is not zero (G1).
2. Multiply by the number L: &nbsp; (L/r)′ = −L/r².
3. Take it from the number 1: &nbsp; (1 − L/r)′ = L/r².

**Result.** (1 − L/r)′ = L/r² at every r ≠ 0. ∎

**What it means.** 1 − L/r is the squared clock rate that the amount of energy as each observer reads it gives (`function_clock`). Its slope, L/r², is the step that the proofs of the clocks in this folder share.

---

## `hasDerivAt_staticClock`

Lean proof: [line 178](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L178)

**What it proves.** The clock 1 − L/(2r) has the slope (G𝓜/r²)/C² at every r > 0.

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The clock that the one fixed number gives: f(r) = 1 − L/(2r) | `staticClock` |
| G3 | r > 0 | hypothesis `hr` |

**Derivation.**

1. r > 0 (G3), so 2r is not zero, and the slope of 1/(2r) is: &nbsp; −2/(2r)² = −1/(2r²).
2. Multiply by L and take it from 1: &nbsp; (1 − L/(2r))′ = L/(2r²).
3. Put in L = 2G𝓜/C² (G1; C is not zero): &nbsp; L/(2r²) = (G𝓜/r²)/C².

**Result.** f′(r) = (G𝓜/r²)/C² at every r > 0. ∎

**What it means.** The clock 1 − L/(2r) meets the clock step with the acceleration G𝓜/r²: Newton's law with the one fixed number 𝓜 in it at every place.

---

## `tendsto_staticClock`

Lean proof: [line 188](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L188)

**What it proves.** The clock 1 − L/(2r) tends to 1 in the limit r → ∞.

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | The clock that the one fixed number gives: f(r) = 1 − L/(2r) | `staticClock` |
| G3 | A clock runs at A's rate in the limit when f(r) → 1 as r → ∞ | `FarNormalized` |

**Derivation.**

1. As r grows without bound, so does 2r: &nbsp; L/(2r) → 0.
2. Take it from 1: &nbsp; 1 − L/(2r) → 1 − 0 = 1.

**Result.** 1 − L/(2r) → 1 in the limit r → ∞ (`FarNormalized`). ∎

**What it means.** The clock that the one fixed number gives runs at A's rate in the limit r → ∞.

---

## `countCloses_iff_law_holds_countRead`

Lean proof: [line 198](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L198)

**What it proves.** Energy is conserved exactly when the amount of energy in each observer's law of gravity is the amount as that observer reads it: m(r) = 𝓜/f(r).

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- f(r): the clock rate at r, compared with the far observer A's clock.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- 𝓜: the amount of energy in A's units.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 | `Setting` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | Conserved: f(r) · m(r) = 𝓜 at every r > r₀ | `CountCloses` |
| G4 | The amount of energy as the observer at r reads it: 𝓜/f(r) | `countRead` |
| G5 | f(r) ≠ 0 at every r > r₀ | hypothesis `hf` |

**Derivation.**

*Part 1: from conservation to the reading.*

1. Suppose G3 and take any r > r₀: &nbsp; f(r) · m(r) = 𝓜.
2. Divide by f(r), which is not zero (G5): &nbsp; m(r) = 𝓜/f(r).

*Part 2: from the reading to conservation.*

3. Suppose m(r) = 𝓜/f(r) at every r > r₀. Then: &nbsp; f(r) · m(r) = f(r) · (𝓜/f(r)).
4. By `toA_countRead` (it needs G5): &nbsp; f(r) · (𝓜/f(r)) = 𝓜.

**Result.** f(r) · m(r) = 𝓜 at every r > r₀ if and only if m(r) = 𝓜/f(r) at every r > r₀. ∎

**What it means.** Conservation of energy and the reading 𝓜/f in every observer's law of gravity are one statement. What conservation puts into an observer's law is a variable, the amount of energy as that observer reads it.

---

## `countCloses_iff_weighing`

Lean proof: [line 214](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L214)

**What it proves.** Take each observer's law of gravity as given. Then energy is conserved exactly when the observer's own acceleration, times r² and divided by G, is the amount of energy as that observer reads it: g(r) · r²/G = 𝓜/f(r).

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- g(r) · r²/G: the amount of energy that the observer at r gets from the acceleration at that observer's own place.
- 𝓜: the amount of energy in A's units. G: Newton's constant.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 and G > 0 | `Setting` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | Conserved: f(r) · m(r) = 𝓜 at every r > r₀ | `CountCloses` |
| G4 | The amount of energy as the observer at r reads it: 𝓜/f(r) | `countRead` |
| G5 | r₀ ≥ 0 | hypothesis `hr₀` |
| G6 | f(r) ≠ 0 at every r > r₀ | hypothesis `hf` |
| G7 | The observer's law of gravity: g(r) = G · m(r)/r² at every r > r₀ | `LawOfGravity`, hypothesis `hlaw` |

**Derivation.**

1. By `countCloses_iff_law_holds_countRead`, the section above (it needs G6): &nbsp; G3 holds exactly when m(r) = 𝓜/f(r) at every r > r₀.
2. Take any r > r₀. By G5, r > 0, so r is not zero; and G is not zero (G1). Solve G7 for m(r): &nbsp; g(r) · r²/G = m(r).
3. Put step 2 into step 1: &nbsp; G3 holds exactly when g(r) · r²/G = 𝓜/f(r) at every r > r₀.

**Result.** f(r) · m(r) = 𝓜 at every r > r₀ if and only if g(r) · r²/G = 𝓜/f(r) at every r > r₀. ∎

**What it means.** Conservation of energy and this measurement are one statement: an observer who gets the amount of energy from the acceleration at that observer's own place gets 𝓜/f(r), the amount as that observer reads it.

---

## `countCloses_iff_counted_force_newton`

Lean proof: [line 231](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L231)

**What it proves.** Take each observer's law of gravity as given. Then energy is conserved exactly when the holding force, in A's units, is Newton's law with 𝓜 at every place: f(r) · g(r) = G𝓜/r².

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- f(r) · g(r): the force that holds a test body in place at r, per unit of the body's rest energy over C², in A's units.
- 𝓜: the amount of energy in A's units. G: Newton's constant.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 and G > 0 | `Setting` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | Conserved: f(r) · m(r) = 𝓜 at every r > r₀ | `CountCloses` |
| G4 | r₀ ≥ 0 | hypothesis `hr₀` |
| G5 | The observer's law of gravity: g(r) = G · m(r)/r² at every r > r₀ | `LawOfGravity`, hypothesis `hlaw` |

**Derivation.**

*Part 1: from conservation to Newton's law.*

1. Suppose G3 and take any r > r₀. By G4, r > 0, so r is not zero.
2. Multiply G5 by f(r): &nbsp; f(r) · g(r) = G · (f(r) · m(r))/r².
3. By G3, f(r) · m(r) = 𝓜: &nbsp; f(r) · g(r) = G𝓜/r².

*Part 2: from Newton's law to conservation.*

4. Suppose f(r) · g(r) = G𝓜/r² at every r > r₀, and take any such r. Put in G5: &nbsp; f(r) · (G · m(r)/r²) = G𝓜/r².
5. G and r are not zero (G1, G4). Multiply by r² and divide by G: &nbsp; f(r) · m(r) = (f(r) · (G · m(r)/r²)) · r²/G = (G𝓜/r²) · r²/G = 𝓜.

**Result.** f(r) · m(r) = 𝓜 at every r > r₀ if and only if f(r) · g(r) = G𝓜/r² at every r > r₀. ∎

**What it means.** Conservation of energy and Newton's law for the holding force in A's units, with the one amount 𝓜 at every place, are one statement.

---

## `count_closes_far_away`

Lean proof: [line 253](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L253)

**What it proves.** Take an observer's law of gravity, Newton's law in the limit r → ∞ and a clock that runs at A's rate in that limit. Then the amount of energy in the observer's law, converted to A's units, tends to 𝓜 as r → ∞.

**Symbols.**
- r: the distance from the centre.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- 𝓜: the amount of energy in A's units. G: Newton's constant.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 and G > 0 | `Setting` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | r₀ ≥ 0 | hypothesis `hr₀` |
| G4 | The observer's law of gravity: g(r) = G · m(r)/r² at every r > r₀ | `LawOfGravity`, hypothesis `hlaw` |
| G5 | The clock runs at A's rate in the limit: f(r) → 1 as r → ∞ | `FarNormalized`, hypothesis `hfar` |
| G6 | Newton's law in the limit: g(r) · r² → G𝓜 as r → ∞ | `NewtonFarAway`, hypothesis `hN` |

**Derivation.**

1. Divide G6 by G, which is not zero (G1): &nbsp; g(r) · r²/G → G𝓜/G = 𝓜.
2. At every r > r₀, r is not zero (G3). Solve G4 for m(r): &nbsp; m(r) = g(r) · r²/G.
3. Every large enough r is above r₀, so steps 1 and 2 give: &nbsp; m(r) → 𝓜 in the limit r → ∞.
4. Multiply by G5: &nbsp; f(r) · m(r) → 1 · 𝓜 = 𝓜.

**Result.** f(r) · m(r) → 𝓜 in the limit r → ∞. ∎

**What it means.** Newton's law in the limit r → ∞ fixes the amount of energy in an observer's law of gravity in that limit, and only there. At every finite distance these conditions leave it open (`countCloses_not_forced`, the next section).

---

## `countCloses_not_forced`

Lean proof: [line 272](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L272)

**What it proves.** The clock step, a law of gravity, a clock at A's rate in the limit r → ∞ and Newton's law in that limit do not make energy conserved. The one fixed number 𝓜, with the clock 1 − L/(2r), meets all four, and its amount of energy in A's units is not 𝓜 at any r > L.

**Symbols.**
- r: the distance from the centre. The proof covers every r > L.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- m(r): the amount of energy in the law of gravity that the observer at r writes.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G3 | The clock step: f′(r) = g(r)/C² at every r > L | `ClockStep` |
| G4 | A law of gravity: g(r) = G · m(r)/r² at every r > L | `LawOfGravity` |
| G5 | A clock at A's rate in the limit: f(r) → 1 as r → ∞ | `FarNormalized` |
| G6 | Newton's law in the limit: g(r) · r² → G𝓜 as r → ∞ | `NewtonFarAway` |

The Lean statement has no hypothesis beyond G1: rows G2 to G6 are the definitions that it is written with.

**Derivation.**

The Lean proof takes the clock f(r) = 1 − L/(2r) (`staticClock`), the acceleration g(r) = G𝓜/r² and the one fixed number m(r) = 𝓜 (`staticConstant`).

1. L > 0 (`L_pos`). Take any r > L. Then r > 0 and L < 2r, so L/(2r) < 1: &nbsp; f(r) = 1 − L/(2r) > 0.
2. By `hasDerivAt_staticClock` (r > 0): &nbsp; f′(r) = (G𝓜/r²)/C² = g(r)/C², which is G3.
3. By the choice of g and m: &nbsp; g(r) = G𝓜/r² = G · m(r)/r², which is G4.
4. By `tendsto_staticClock`: &nbsp; f(r) → 1 in the limit r → ∞, which is G5.
5. At every r > 0, g(r) · r² is the same number, G𝓜. So: &nbsp; g(r) · r² → G𝓜, which is G6.
6. Suppose f(r) · m(r) = 𝓜 at some r > L. Then (1 − L/(2r)) · 𝓜 = 𝓜, so: &nbsp; (L/(2r)) · 𝓜 = 0.
7. But L/(2r) > 0 and 𝓜 > 0 (G1), so neither factor is zero. So: &nbsp; f(r) · m(r) ≠ 𝓜.

**Result.** There are a clock f, an acceleration g and an amount m with: f(r) > 0 at every r > L; the clock step and the law of gravity at every r > L; f(r) → 1 and g(r) · r² → G𝓜 in the limit r → ∞; and f(r) · m(r) ≠ 𝓜 at every r > L. ∎

**What it means.** The one fixed number meets the clock step, a law of gravity and Newton's law in the limit r → ∞, and its amount of energy is still not 𝓜 at any place outside L: meeting those conditions does not show that energy is conserved. The premise of general relativity this bears on: one number for the amount of energy, the same in every observer's law of gravity.
