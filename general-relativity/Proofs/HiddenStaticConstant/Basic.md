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

This result covered a specific case: the places r > r₀ along a radius from a centre (or along a path out to infinite distance), a set that reaches out to infinite distance and cannot be bounded. The clock step at every moment and place of any set of moments and places, in any arrangement: [`ClockStepOn`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L145). Its form per unit of the observer's own ruler, d ln f = g · dℓ/C², as the same statement at every place, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean).

---

## `count_fixes_clock_ratio`

Lean proof: [line 135](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L135)

**What it proves.** If a body's reading times the clock rate is the same at any places P₁ and P₂, γ₁ · f₁ = γ₂ · f₂, then the clock rates f₁ and f₂ are in the inverse ratio of the readings γ₁ and γ₂: f₂/f₁ = γ₁/γ₂.

**Symbols.**
- f₁, f₂: the clock rates at P₁ and P₂, compared with the far observer A's clock.
- γ₁, γ₂: the energy of a body as the observer at each place reads it, per unit of the body's rest energy.
- γ · f: the body's energy in A's units, per unit of its rest energy.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | γ₂ ≠ 0 | hypothesis `hγ₂` |
| G2 | f₁ ≠ 0 | hypothesis `hf₁` |
| G3 | The body's energy in A's units is the same at P₁ and P₂: γ₁ · f₁ = γ₂ · f₂ | hypothesis `hcount` |

**Derivation.**

1. f₁ and γ₂ are not zero (G1, G2), so f₂/f₁ = γ₁/γ₂ says the same as: &nbsp; f₂ · γ₂ = γ₁ · f₁.
2. That is G3.

**Result.** f₂/f₁ = γ₁/γ₂. ∎

**What it means.** Conservation of a body's energy fixes the ratio of the clock rates at any places P₁ and P₂: it is the inverse ratio of the body's readings there.

---

## `eqOn_of_hasDerivAt_of_tendsto`

Lean proof: [line 142](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/Basic.lean#L142)

**What it proves.** Two functions that have the same slope at every r > a and the same limit as r → ∞ are equal at every r > a.

**Symbols.**
- r: the distance from the centre. The proof covers every r > a.
- u(r), v(r): functions of r. In this folder they are clocks, or the same power of clocks.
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

**What it means.** 1 − L/r was the squared clock rate that the amount of energy as each observer reads it gave around a centre (`function_clock`, whose page has moved). Its slope, L/r², is the step that the proofs of the clocks in this folder shared. The clock rate at every place for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean).

---

## `hasDerivAt_staticClock`

This result covered a specific case: the chosen clock 1 − L/(2r) that the fixed number 𝓜 gives around a centre. What it served holds for every clock rate, any open set of moments and places and any arrangement: with the fixed number 𝓜 in every observer's law, the clock step and conservation, every clock on the set runs at A's rate and no force acts there ([`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206)), and the law with the fixed number then gives no acceleration ([`static_conserved_law_gives_no_acceleration`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L278)).

---

## `tendsto_staticClock`

This result covered a specific case: the chosen clock 1 − L/(2r) that the fixed number 𝓜 gives around a centre. What it served holds for every clock rate, any open set of moments and places and any arrangement: [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206) and [`static_conserved_law_gives_no_acceleration`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L278).

---

## `countCloses_iff_law_holds_countRead`

This result covered a specific case: the places r > r₀ along a radius from a centre (or along a path out to infinite distance), a set that reaches out to infinite distance and cannot be bounded. Its general form, for every clock rate, every amount and any set of moments and places, in any arrangement: [`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L172). Wherever f ≠ 0 on the set, f · m = 𝓜 at every moment and place of the set exactly when every observer's law there holds 𝓜/f.

---

## `countCloses_iff_weighing`

This result covered a specific case: the law of gravity G · m/r² around a centre, on the places r > r₀. Conservation with every observer's law holding 𝓜/f, in any arrangement: [`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L172). The law of gravity each observer writes, and the amount each observer gets from the acceleration at that observer's own place, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean).

---

## `countCloses_iff_counted_force_newton`

This result covered a specific case: the law of gravity G · m/r² around a centre, on the places r > r₀. Conservation with every observer's law holding 𝓜/f, in any arrangement: [`conservedOn_iff_law_holds_amountRead`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L172). The holding force in A's units with the law of gravity each observer writes, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean).

---

## `count_closes_far_away`

This result covered a specific case: the law of gravity G · m/r² around a centre, asked at every r > r₀. The amount of energy in each observer's law at infinite distance, from the clock at A's rate there and Newton's law there, with the law of gravity each observer writes, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean).

---

## `countCloses_not_forced`

This result covered a specific case: its "does not imply" was carried by a chosen case, the fixed number 𝓜 with the clock 1 − L/(2r) around a centre, on the region r > L named by L (there is no difference between inside and outside L). For every clock rate, any open set of moments and places and any arrangement, the fixed number with the clock step conserves only where no force acts: [`static_conserved_only_without_gravity`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/ConservationGeneral.lean#L206). The general counterexample, a whole class on which these premises hold and conservation fails: Lean proof to come: [Proofs/General/DoesNotImply.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/DoesNotImply.lean).
