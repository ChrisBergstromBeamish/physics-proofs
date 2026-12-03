# Physics proofs for `AgreementIsNotConfirmation.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `schwarzschild_holding_acceleration_carries_function`

Lean proof: [line 77](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.lean#L77)

**What it proves.** In Schwarzschild's solution, written with its one constant 𝓜, the acceleration that holds an observer on a platform at r is G · (𝓜/N(r))/r². That is Newton's law with the amount of energy as that observer reads it.

**Symbols.**
- r: the distance from the centre. The proof covers every r > L.
- F(r), N(r), B(r): Schwarzschild's solution outside one body: the squared clock rate, the clock rate and the radial ruler.
- g_hold(r): the acceleration that holds an observer on a platform at r, as general relativity gives it.
- 𝓜: the amount of energy in A's units; in the solution it is the one constant. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | Schwarzschild's solution (general relativity's, the comparison side): F(r) = 1 − L/r | `schwF` |
| G3 | N(r) = √F(r) | `schwN` |
| G4 | B(r) = 1/N(r) | `schwB` |
| G5 | g_hold(r) = C² · N′(r)/(N(r) · B(r)) | `schwGHold` |
| G6 | The amount of energy as the observer at r reads it, with the clock N: 𝓜/N(r) | `countRead` |
| G7 | r > L | hypothesis `hr` |

**Derivation.**

1. L > 0 (G1, `L_pos`) and r > L (G7) give 0 < 1 − L/r, so &nbsp; N(r) = √(1 − L/r) > 0 (`schwN_pos`).
2. The slope of 1 − L/r is L/r², so the slope of its root is (`hasDerivAt_fdrClock`; N is the same function as `fdrClock`, by `schwN_eq`): &nbsp; N′(r) = (L/r²)/(2√(1 − L/r)) = L/(2r² N(r)).
3. By G4 (`schwN_mul_schwB`): &nbsp; N(r) · B(r) = 1.
4. Put steps 2 and 3 into G5: &nbsp; g_hold(r) = C² L/(2r² N(r)).
5. Put in L = 2G𝓜/C² (G1): &nbsp; g_hold(r) = G𝓜/(N(r) r²) = G · (𝓜/N(r))/r².

**Result.** g_hold(r) = G · (𝓜/N(r))/r² at every r > L. ∎

**What it means.** Schwarzschild's solution is written with one constant, and the acceleration its own observers need is Newton's law with 𝓜/N(r), a function of the observer. The premise of general relativity this bears on: one number for the amount of energy, the same in every observer's law of gravity.

---

## `schwarzschild_violates_static_constant`

Lean proof: [line 92](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/AgreementIsNotConfirmation.lean#L92)

**What it proves.** At every place outside L, the acceleration that holds an observer on a platform in Schwarzschild's solution is larger than the law of gravity with the one fixed number 𝓜 gives: G𝓜/r² < g_hold(r).

**Symbols.**
- r: the distance from the centre. The proof covers every r > L.
- F(r), N(r), B(r): Schwarzschild's solution outside one body: the squared clock rate, the clock rate and the radial ruler.
- g_hold(r): the acceleration that holds an observer on a platform at r, as general relativity gives it.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | Schwarzschild's solution (general relativity's, the comparison side): F(r) = 1 − L/r, N(r) = √F(r), B(r) = 1/N(r) | `schwF`, `schwN`, `schwB` |
| G3 | g_hold(r) = C² · N′(r)/(N(r) · B(r)) | `schwGHold` |
| G4 | The one fixed number: the amount of energy in the law of gravity is 𝓜 at every r | `staticConstant` |
| G5 | r > L | hypothesis `hr` |

**Derivation.**

1. L > 0 (`L_pos`) and r > L (G5), so r > 0 and N(r) > 0 (`schwN_pos`).
2. L/r > 0, so 1 − L/r < 1, and its root is below 1: &nbsp; N(r) < 1.
3. By `schwarzschild_holding_acceleration_carries_function`, the section above: &nbsp; g_hold(r) = G · (𝓜/N(r))/r².
4. 0 < N(r) < 1 and 𝓜 > 0 (G1): &nbsp; 𝓜 < 𝓜/N(r).
5. Multiply by G > 0 and divide by r² > 0: &nbsp; G𝓜/r² < G · (𝓜/N(r))/r² = g_hold(r).

**Result.** G𝓜/r² < g_hold(r) at every r > L. ∎

**What it means.** The observers of Schwarzschild's solution do not hold the one fixed number in their law of gravity, at any place outside L: they need more acceleration to stay in place than that number gives. The premise of general relativity this bears on: one number for the amount of energy, the same in every observer's law of gravity.
