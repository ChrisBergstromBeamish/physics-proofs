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
