# Physics proofs for `CountPower.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `powClock_admissible`

Lean proof: [line 83](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L83)

**What it proves.** Write the law of gravity with 𝓜/fⁿ in it, for any whole power n. The clock fₙ(r) = (1 − (n+1)L/(2r))^(1/(n+1)) is greater than zero and meets the clock step with that law at every r > (n+1)L/2, it runs at A's rate in the limit r → ∞, and its acceleration is Newton's law in that limit.

**Symbols.**
- r: the distance from the centre. The proof covers every r > (n+1)L/2.
- n: the power of the clock rate in the law of gravity, a whole number, 0 or more. n = 0 is the one fixed number 𝓜; n = 1 is the amount of energy as the observer reads it, 𝓜/f.
- fₙ(r) = (1 − (n+1)L/(2r))^(1/(n+1)): the clock of the power n, compared with the far observer A's clock.
- gₙ(r) = G · (𝓜/fₙ(r)ⁿ)/r²: the acceleration that an observer on a platform at r feels, by the law of gravity with 𝓜/fⁿ in it.
- b(r) = 1 − (n+1)L/(2r): a short name used in the derivation, so that fₙ = b^(1/(n+1)).
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | n is a whole number, 0 or more | `n : ℕ` |
| G3 | The clock of the power n: fₙ(r) = (1 − (n+1)L/(2r))^(1/(n+1)) | `powClock`, `surfaceClock` |
| G4 | The clock step: f′(r) = g(r)/C² at every r > (n+1)L/2 | `ClockStep` |
| G5 | The law of gravity with 𝓜/fⁿ in it: g(r) = G · (𝓜/f(r)ⁿ)/r² at every r > (n+1)L/2 | `LawOfGravity` |
| G6 | A clock at A's rate in the limit: f(r) → 1 as r → ∞ | `FarNormalized` |
| G7 | Newton's law in the limit: g(r) · r² → G𝓜 as r → ∞ | `NewtonFarAway` |

The Lean statement has no hypothesis beyond G1 and G2: rows G3 to G7 are the definitions that it is written with.

**Derivation.**

1. L > 0 (`L_pos`). Take any r > (n+1)L/2. Then r > 0 and (n+1)L/(2r) < 1, so b(r) > 0 and: &nbsp; fₙ(r) = b(r)^(1/(n+1)) > 0.
2. By `hasDerivAt_one_sub_div`, with (n+1)L/2 in the place of L: &nbsp; b′(r) = (n+1)L/(2r²).
3. The slope of a power of b, where b(r) > 0 (`powClock_hasDerivAt`): &nbsp; fₙ′(r) = (1/(n+1)) · b(r)^(1/(n+1) − 1) · b′(r).
4. 1/(n+1) − 1 = −n/(n+1), so b(r)^(1/(n+1) − 1) = 1/fₙ(r)ⁿ. With step 2: &nbsp; fₙ′(r) = L/(2r² · fₙ(r)ⁿ).
5. Put in L = 2G𝓜/C² (G1): &nbsp; fₙ′(r) = G · (𝓜/fₙ(r)ⁿ)/(C² r²) = gₙ(r)/C², which is G4.
6. gₙ is G5 as it stands.
7. As r grows without bound, L/r → 0, so b(r) → 1 and: &nbsp; fₙ(r) → 1^(1/(n+1)) = 1, which is G6.
8. At every r > 0, gₙ(r) · r² = G · 𝓜/fₙ(r)ⁿ. By step 7: &nbsp; gₙ(r) · r² → G𝓜/1ⁿ = G𝓜, which is G7.

**Result.** For every whole n ≥ 0, with fₙ(r) = (1 − (n+1)L/(2r))^(1/(n+1)) and gₙ(r) = G · (𝓜/fₙ(r)ⁿ)/r²: fₙ(r) > 0 at every r > (n+1)L/2; fₙ and gₙ meet the clock step and the law of gravity with 𝓜/fⁿ in it at every r > (n+1)L/2; and fₙ(r) → 1 and gₙ(r) · r² → G𝓜 in the limit r → ∞. ∎

**What it means.** Every power n meets the clock step, a law of gravity, the clock at A's rate in the limit r → ∞ and Newton's law in that limit. Those conditions do not choose between the one fixed number, n = 0, and the variable 𝓜/f, n = 1.

---

## `power_law_clock`

Lean proof: [line 125](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L125)

**What it proves.** For every whole power n, a clock that is greater than zero, meets the clock step with 𝓜/fⁿ in the law of gravity and runs at A's rate in the limit r → ∞ has f(r)ⁿ⁺¹ = 1 − (n+1)L/(2r).

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- n: the power of the clock rate in the law of gravity, a whole number, 0 or more.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | n is a whole number, 0 or more | `n : ℕ` |
| G3 | r₀ ≥ 0 | hypothesis `hr₀` |
| G4 | f(r) > 0 at every r > r₀ | hypothesis `hpos` |
| G5 | The clock step: f′(r) = g(r)/C² at every r > r₀ | `ClockStep`, hypothesis `hstep` |
| G6 | The law of gravity with 𝓜/fⁿ in it: g(r) = G · (𝓜/f(r)ⁿ)/r² at every r > r₀ | `LawOfGravity`, hypothesis `hlaw` |
| G7 | The clock runs at A's rate in the limit: f(r) → 1 as r → ∞ | `FarNormalized`, hypothesis `hfar` |

**Derivation.**

1. Take any r > r₀. By G5, the slope of fⁿ⁺¹ is: &nbsp; (fⁿ⁺¹)′(r) = (n+1) · f(r)ⁿ · g(r)/C².
2. Put in G6. f(r) is not zero (G4), so f(r)ⁿ cancels: &nbsp; (fⁿ⁺¹)′(r) = (n+1) · G𝓜/(C² r²) = (n+1)L/(2r²).
3. r is not zero (G3). By `hasDerivAt_one_sub_div`, with (n+1)L/2 in the place of L, the right side of the result has the same slope: &nbsp; (1 − (n+1)L/(2r))′ = (n+1)L/(2r²).
4. By G7, f(r)ⁿ⁺¹ → 1ⁿ⁺¹ = 1; and 1 − (n+1)L/(2r) → 1. The same limit.
5. The same slope at every r > r₀ and the same limit (`eqOn_of_hasDerivAt_of_tendsto`).

**Result.** f(r)ⁿ⁺¹ = 1 − (n+1)L/(2r) at every r > r₀. ∎

**What it means.** Each power has its own clock, and only one: the one fixed number, n = 0, gives f = 1 − L/(2r), and the variable 𝓜/f, n = 1, gives f² = 1 − L/r. Schwarzschild's solution has the second clock outside one body: the solution carries the variable there.

---

## `countCloses_power_iff`

Lean proof: [line 155](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L155)

**What it proves.** Write the law of gravity with 𝓜/fⁿ in it. Where some clock rate differs from A's, energy is conserved exactly when n = 1.

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- n: the power of the clock rate in the law of gravity, a whole number, 0 or more.
- f(r): the clock rate at r, compared with the far observer A's clock.
- m(r) = 𝓜/f(r)ⁿ: the amount of energy in the law of gravity that the observer at r writes.
- 𝓜: the amount of energy in A's units.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 | `Setting` |
| G2 | n is a whole number, 0 or more | `n : ℕ` |
| G3 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G4 | Conserved, for m(r) = 𝓜/f(r)ⁿ: f(r) · (𝓜/f(r)ⁿ) = 𝓜 at every r > r₀ | `CountCloses` |
| G5 | f(r) > 0 at every r > r₀ | hypothesis `hpos` |
| G6 | At some r > r₀ the clock rate is not A's: f(r) ≠ 1 | hypothesis `hne` |

**Derivation.**

*Part 1: conservation gives n = 1.*

1. Suppose G4 and take the r of G6: &nbsp; f(r) · 𝓜/f(r)ⁿ = 𝓜.
2. 𝓜 and f(r)ⁿ are not zero (G1, G5): &nbsp; f(r)ⁿ = f(r) = f(r)¹.
3. f(r) is greater than zero and is not 1 (G5, G6). Two powers of such a number are equal only when the exponents are equal (`pow_right_injective₀`): &nbsp; n = 1.

*Part 2: n = 1 gives conservation.*

4. With n = 1, at every r > r₀, where f(r) is not zero (G5): &nbsp; f(r) · (𝓜/f(r)) = 𝓜.

**Result.** f(r) · (𝓜/f(r)ⁿ) = 𝓜 at every r > r₀ if and only if n = 1. ∎

**What it means.** Of all the powers, conservation of energy picks the power 1, the amount of energy as the observer reads it, 𝓜/f; the one fixed number, the power 0, does not conserve energy. The premise of general relativity this bears on: one number for the amount of energy, the same in every observer's law of gravity.

---

## `own_readings_iff`

Lean proof: [line 177](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L177)

**What it proves.** The acceleration of the law of gravity with 𝓜/fⁿ in it, G𝓜/(fⁿ · r²), is one function Φ of the observer's own reading 𝓜/f and of r, the same function for every amount of energy and every observer, exactly when n = 1.

**Symbols.**
- 𝓜, f, r: here any amount of energy greater than zero, any clock rate with 0 < f ≤ 1, and any distance greater than zero.
- 𝓜/f: the amount of energy as the observer whose clock runs at f reads it.
- n: the power of the clock rate in the law of gravity, a whole number, 0 or more.
- Φ(x, r): a function of two numbers, a reading x of the amount of energy and a distance r.
- G: Newton's constant.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0 | hypothesis `hG` |
| G2 | n is a whole number, 0 or more | `n : ℕ` |
| G3 | A law written with the observer's own readings alone: there is one function Φ with G𝓜/(fⁿ · r²) = Φ(𝓜/f, r) for every 𝓜 > 0, every f with 0 < f ≤ 1 and every r > 0 | the left side of the statement |

**Derivation.**

*Part 1: such a Φ gives n = 1.*

1. Put 𝓜 = 2, f = 1 and r = 1 into G3: &nbsp; 2G = Φ(2, 1).
2. Put 𝓜 = 1, f = 1/2 and r = 1 into G3. The reading is 1/(1/2) = 2 again: &nbsp; G/(1/2)ⁿ = Φ(2, 1).
3. The two right sides are the same number: &nbsp; G/(1/2)ⁿ = 2G.
4. G is not zero (G1): &nbsp; (1/2)ⁿ · 2 = 1, so (1/2)ⁿ = 1/2 = (1/2)¹.
5. 1/2 is greater than zero and is not 1, so the exponents are equal (`pow_right_injective₀`): &nbsp; n = 1.

*Part 2: n = 1 has such a Φ.*

6. Take Φ(x, r) = G · x/r². For every f > 0: &nbsp; G𝓜/(f¹ · r²) = G · (𝓜/f)/r² = Φ(𝓜/f, r).

**Result.** There is one function Φ with G𝓜/(fⁿ · r²) = Φ(𝓜/f, r) for every 𝓜 > 0, every 0 < f ≤ 1 and every r > 0, if and only if n = 1. ∎

**What it means.** Two observers who read the same amount of energy at the same distance write the same acceleration only for the power 1. A law of gravity that each observer can write with that observer's own readings alone has the variable 𝓜/f in it, and no other power.

---

## `update_power_forces_one`

Lean proof: [line 203](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L203)

**What it proves.** Write the law of gravity with 𝓜/fⁿ in it, and let that amount be updated at every step as every reading of the observer is. If some observer needs a force to stay in place, then n = 1.

**Symbols.**
- r: the distance from the centre. The proof covers every r > r₀.
- n: the power of the clock rate in the law of gravity, a whole number, 0 or more.
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- m(r) = 𝓜/f(r)ⁿ: the amount of energy in the law of gravity that the observer at r writes.
- The update at every step: along the motion of a body, the amount in the law of the observer where the body is changes as every reading of that observer does, d ln m = −d ln f. With the clock step f′ = g/C², this is m′ = −m · (g/C²)/f.
- 𝓜: the amount of energy in A's units. C: the speed of light.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0 and C > 0 | `Setting` |
| G2 | n is a whole number, 0 or more | `n : ℕ` |
| G3 | f(r) > 0 at every r > r₀ | hypothesis `hpos` |
| G4 | The clock step: f′(r) = g(r)/C² at every r > r₀ | `ClockStep`, hypothesis `hstep` |
| G5 | The update at every step, for m(r) = 𝓜/f(r)ⁿ: m′(r) = −m(r) · (g(r)/C²)/f(r) at every r > r₀ | `UpdatedEveryStep`, hypothesis `hupd` |
| G6 | At some r > r₀ an observer needs a force to stay in place: g(r) ≠ 0 | hypothesis `hg` |

**Derivation.**

1. Take the r of G6. By G3, f(r) is not zero.
2. By G4, the slope of fⁿ at r is n · f(r)ⁿ⁻¹ · g(r)/C², which is zero when n = 0. So the slope of m = 𝓜/fⁿ is: &nbsp; m′(r) = −𝓜 · n · f(r)ⁿ⁻¹ · (g(r)/C²)/(f(r)ⁿ)².
3. A function has one slope at a place, so step 2 and G5 agree: &nbsp; −𝓜 · n · f(r)ⁿ⁻¹ · (g(r)/C²)/(f(r)ⁿ)² = −(𝓜/f(r)ⁿ) · (g(r)/C²)/f(r).
4. If n = 0, the left side is zero, so 𝓜 · (g(r)/C²)/f(r) = 0. But 𝓜 is not zero (G1) and g(r) is not zero (G6), and C and f(r) are not zero. So n is not 0.
5. If n = k + 1, the left side is −(k+1) · 𝓜 · (g(r)/C²)/f(r)ⁿ⁺¹ and the right side is −𝓜 · (g(r)/C²)/f(r)ⁿ⁺¹. Cancel the factor 𝓜 · (g(r)/C²)/f(r)ⁿ⁺¹, which is not zero: &nbsp; k + 1 = 1, so k = 0.

**Result.** n = 1. ∎

**What it means.** Where the amount of energy in an observer's law of gravity is updated at every step, as every other reading of that observer is, the law has the variable 𝓜/f in it, the power 1 and no other, wherever a force is needed to stay in place; the one fixed number is the power 0, which is never updated. The premise of general relativity this bears on: one number for the amount of energy, the same in every observer's law of gravity.

---

## `surface_clock_zero`

Lean proof: [line 238](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L238)

**What it proves.** For the power 0, the one fixed number, the clock rate at the surface is 1 − x/2.

**Symbols.**
- x = L/R: the length L over the radius R of the body's surface.
- fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)): the clock rate at the surface for the power n, compared with the far observer A's clock. It is the clock of `powClock_admissible` at r = R.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)) | `surfaceClock` |

**Derivation.**

1. Put n = 0 into G1: &nbsp; f₀(x) = (1 − x/2)^(1/1) = 1 − x/2.

**Result.** f₀(x) = 1 − x/2, for every x. ∎

**What it means.** This is the clock 1 − L/(2r) of the one fixed number, read at the surface r = R.

---

## `surface_clock_one`

Lean proof: [line 241](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L241)

**What it proves.** For the power 1, the amount of energy as the observer reads it, the clock rate at the surface is √(1 − x).

**Symbols.**
- x = L/R: the length L over the radius R of the body's surface.
- fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)): the clock rate at the surface for the power n, compared with the far observer A's clock.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)) | `surfaceClock` |

**Derivation.**

1. Put n = 1 into G1: &nbsp; f₁(x) = (1 − 2x/2)^(1/2) = (1 − x)^(1/2).
2. The power 1/2 is the square root (`Real.sqrt_eq_rpow`): &nbsp; f₁(x) = √(1 − x).

**Result.** f₁(x) = √(1 − x), for every x. ∎

**What it means.** This is the clock √(1 − L/r) of the variable 𝓜/f, read at the surface r = R.

---

## `surface_clock_two`

Lean proof: [line 245](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L245)

**What it proves.** For the power 2 the clock rate at the surface is (1 − 3x/2)^(1/3).

**Symbols.**
- x = L/R: the length L over the radius R of the body's surface.
- fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)): the clock rate at the surface for the power n, compared with the far observer A's clock.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)) | `surfaceClock` |

**Derivation.**

1. Put n = 2 into G1: &nbsp; f₂(x) = (1 − 3x/2)^(1/3).

**Result.** f₂(x) = (1 − 3x/2)^(1/3), for every x. ∎

**What it means.** The power 2 has its own surface clock: the cube root of 1 − 3x/2.

---

## `surface_clock_difference`

Lean proof: [line 251](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L251)

**What it proves.** For 0 < x < 1 the surface clock of the one fixed number runs faster than the surface clock of the variable 𝓜/f, by exactly (x²/4)/(f₀(x) + f₁(x)).

**Symbols.**
- x = L/R: the length L over the radius R of the body's surface.
- f₀(x) = 1 − x/2: the clock rate at the surface for the power 0, the one fixed number.
- f₁(x) = √(1 − x): the clock rate at the surface for the power 1, the variable 𝓜/f.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)), for n = 0 and n = 1 | `surfaceClock` |
| G2 | x > 0 | hypothesis `hx0` |
| G3 | x < 1 | hypothesis `hx1` |

**Derivation.**

1. By `surface_clock_zero` and `surface_clock_one`: &nbsp; f₀(x) = 1 − x/2 and f₁(x) = √(1 − x).
2. 1 − x > 0 (G3), so (√(1 − x))² = 1 − x, and √(1 − x) ≥ 0. Also 1 − x/2 > 0. So: &nbsp; f₀(x) + f₁(x) > 0.
3. The difference of the two squares: &nbsp; (1 − x/2)² − (1 − x) = x²/4.
4. A difference of two squares is the difference times the sum: &nbsp; (f₀(x) − f₁(x)) · (f₀(x) + f₁(x)) = x²/4. Divide by the sum, which is not zero (step 2).
5. By step 3 and G2, 1 − x < (1 − x/2)², and 1 − x/2 > 0. So √(1 − x) < 1 − x/2 (`Real.sqrt_lt'`): &nbsp; f₀(x) − f₁(x) > 0.

**Result.** For 0 < x < 1: f₀(x) − f₁(x) = (x²/4)/(f₀(x) + f₁(x)), and f₀(x) − f₁(x) > 0. ∎

**What it means.** The one fixed number and the variable 𝓜/f give different clock rates at every surface with 0 < L/R < 1, and the difference is known exactly.

---

## `neutron_star_surface`

Lean proof: [line 270](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L270)

**What it proves.** At the surface value x = L/R = 0.3445 the powers 0, 1 and 2 give three different surface clock rates and three different redshifts: a redshift between 0.2080 and 0.2081 for the power 0, between 0.2350 and 0.2352 for the power 1, and between 0.2742 and 0.2744 for the power 2.

**Symbols.**
- x = L/R = 0.3445: the value that the Lean file takes for the surface of a neutron star.
- f₀, f₁, f₂: the clock rates at that surface for the powers 0, 1 and 2, compared with the far observer A's clock.
- 1/fₙ − 1: the redshift of light that climbs from the surface to the far observer A.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | fₙ(x) = (1 − (n+1)x/2)^(1/(n+1)), for n = 0, 1 and 2 | `surfaceClock` |
| G2 | x = 0.3445 | the number in the statement |

The Lean statement has no hypothesis.

**Derivation.**

*Part 1: the power 0.*

1. By `surface_clock_zero`: &nbsp; f₀ = 1 − 0.3445/2 = 0.82775, exactly.

*Part 2: the power 1.*

2. By `surface_clock_one`: &nbsp; f₁ = √(1 − 0.3445) = √0.6555.
3. 0.80962² = 0.6554845444 < 0.6555 < 0.6555169296 = 0.80964², so: &nbsp; 0.80962 < f₁ < 0.80964.

*Part 3: the power 2.*

4. By `surface_clock_two`: &nbsp; f₂ = (1 − 3 · 0.3445/2)^(1/3) = 0.48325^(1/3). So f₂ ≥ 0 and f₂³ = 0.48325.
5. 0.7847³ = 0.483182234423 < 0.48325 < 0.483366984192 = 0.7848³, and the cube of a number that is zero or more grows with the number, so: &nbsp; 0.7847 < f₂ < 0.7848.

*Part 4: the difference of the powers 0 and 1.*

6. By steps 1 and 3: &nbsp; 0.82775 − 0.80964 = 0.01811 < f₀ − f₁ < 0.01813 = 0.82775 − 0.80962. So 0.0181 < f₀ − f₁ < 0.0182.

*Part 5: the redshifts.*

7. The power 0, by step 1: &nbsp; 1/f₀ − 1 = 1/0.82775 − 1 = 689/3311, and 0.2080 < 689/3311 < 0.2081.
8. The power 1, by step 3: 1/0.80964 < 1/f₁ < 1/0.80962. And 1.2350 · 0.80964 < 1 < 1.2352 · 0.80962. So: &nbsp; 0.2350 < 1/f₁ − 1 < 0.2352.
9. The power 2, by step 5: 1/0.7848 < 1/f₂ < 1/0.7847. And 1.2742 · 0.7848 < 1 < 1.2744 · 0.7847. So: &nbsp; 0.2742 < 1/f₂ − 1 < 0.2744.

**Result.** At x = 0.3445:

- f₀ = 0.82775;
- 0.80962 < f₁ < 0.80964;
- 0.7847 < f₂ < 0.7848;
- 0.0181 < f₀ − f₁ < 0.0182;
- 0.2080 < 1/f₀ − 1 < 0.2081;
- 0.2350 < 1/f₁ − 1 < 0.2352;
- 0.2742 < 1/f₂ − 1 < 0.2744. ∎

**What it means.** At this surface the one fixed number gives a redshift between 20.80 and 20.81 percent, the variable 𝓜/f gives one between 23.50 and 23.52 percent, and the power 2 gives one between 27.42 and 27.44 percent. The three ranges do not overlap, so one measured line from such a surface tells the powers apart.

---

## `surfaceClock_strictAnti`

Lean proof: [line 360](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L360)

**What it proves.** At one surface value x > 0, a higher power gives a slower surface clock: for two powers n < m with (m+1)x/2 < 1, fₘ(x) < fₙ(x).

**Symbols.**
- x = L/R: the length L over the radius R of the body's surface.
- fₖ(x) = (1 − (k+1)x/2)^(1/(k+1)): the clock rate at the surface for the power k, compared with the far observer A's clock. n and m are two powers, whole numbers, 0 or more.
- y = x/2, t = k + 1 and h(t) = ln(1 − t · y)/t: short names used in the derivation.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | fₖ(x) = (1 − (k+1)x/2)^(1/(k+1)) | `surfaceClock` |
| G2 | x > 0 | hypothesis `hx` |
| G3 | n < m | hypothesis `hnm` |
| G4 | (m+1)x/2 < 1 | hypothesis `hm` |

**Derivation.**

1. y = x/2 > 0 (G2). For a power k ≤ m and t = k + 1: t > 0 and t · y ≤ (m+1)x/2 < 1 (G4). So: &nbsp; 0 < t < 1/y, and 1 − t · y > 0.
2. A power of a number greater than zero is an exponential (`Real.rpow_def_of_pos`): &nbsp; fₖ(x) = (1 − t · y)^(1/t) = e^(h(t)).
3. The slope of h at every t with 0 < t < 1/y (`log_ratio_strictAnti`): &nbsp; h′(t) = (−t · y/(1 − t · y) − ln(1 − t · y))/t².
4. For every u > 0 that is not 1, ln u < u − 1 (`Real.log_lt_sub_one_of_pos`). With u = 1/(1 − t · y): &nbsp; −ln(1 − t · y) < 1/(1 − t · y) − 1 = t · y/(1 − t · y).
5. So the top of the fraction in step 3 is below zero, and t² > 0: &nbsp; h′(t) < 0. A function whose slope is below zero on an interval falls strictly there (`strictAntiOn_of_deriv_neg`).
6. n < m (G3) gives n + 1 < m + 1, and both lie in the interval of step 1: &nbsp; h(m + 1) < h(n + 1).
7. The exponential grows strictly: &nbsp; fₘ(x) = e^(h(m + 1)) < e^(h(n + 1)) = fₙ(x).

**Result.** fₘ(x) < fₙ(x), for x > 0, n < m and (m+1)x/2 < 1. ∎

**What it means.** Each power gives its own clock rate at the surface. A higher power gives a slower clock and a larger redshift 1/f − 1.

---

## `redshift_fixes_power`

Lean proof: [line 386](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/CountPower.lean#L386)

**What it proves.** At one known surface value x > 0, two powers that give the same surface redshift are the same power.

**Symbols.**
- x = L/R: the length L over the radius R of the body's surface.
- fₖ(x) = (1 − (k+1)x/2)^(1/(k+1)): the clock rate at the surface for the power k, compared with the far observer A's clock. n and m are two powers, whole numbers, 0 or more.
- 1/fₖ(x) − 1: the redshift of light that climbs from the surface to the far observer A.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | fₖ(x) = (1 − (k+1)x/2)^(1/(k+1)) | `surfaceClock` |
| G2 | x > 0 | hypothesis `hx` |
| G3 | (n+1)x/2 < 1 | hypothesis `hn` |
| G4 | (m+1)x/2 < 1 | hypothesis `hm` |
| G5 | The same redshift: 1/fₙ(x) − 1 = 1/fₘ(x) − 1 | hypothesis `h` |

**Derivation.**

1. For a power k with (k+1)x/2 < 1, the number 1 − (k+1)x/2 is greater than zero, and so is its power. By G3 and G4: &nbsp; fₙ(x) > 0 and fₘ(x) > 0.
2. By G5, 1/fₙ(x) = 1/fₘ(x). Neither clock rate is zero (step 1): &nbsp; fₙ(x) = fₘ(x).
3. Either n < m, or n = m, or m < n.
4. If n < m, `surfaceClock_strictAnti` (with G2 and G4) gives fₘ(x) < fₙ(x), against step 2.
5. If m < n, `surfaceClock_strictAnti` (with G2 and G3) gives fₙ(x) < fₘ(x), against step 2.

**Result.** n = m. ∎

**What it means.** One measured redshift of a line from the surface of a body whose L/R is known fixes the power. That observation decides between the one fixed number, the power 0, and the variable 𝓜/f, the power 1.
