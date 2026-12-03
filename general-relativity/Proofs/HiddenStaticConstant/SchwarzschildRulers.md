# Physics proofs for `SchwarzschildRulers.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/SchwarzschildRulers.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/SchwarzschildRulers.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `continued_no_ruler_two_bodies_two_places`

Lean proof: [line 44](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/SchwarzschildRulers.lean#L44)

**What it proves.** The continued law of free fall gives a free body of energy e, read at r with a ruler of scale λ(r), the squared amount of energy λ(r)² e² + (1 + λ(r)²)(L/r − 1). No ruler scale makes that the same at two different places for two bodies whose energies have different squares.

**Symbols.**
- r₁, r₂: two distances from the centre.
- λ(r): the scale of the ruler at r. Any real number at each place.
- e₁, e₂: the energies of two free bodies, each per unit of the body's rest energy.
- L = 2G𝓜/C², with 𝓜 the amount of energy of the central body in A's units, G Newton's constant and C the speed of light.
- Q(e, r) = λ(r)² e² + (1 + λ(r)²)(L/r − 1). At 0 < r < L, `continued_law_count` in `Schwarzschild.lean` shows that it is the squared amount of energy read for a free body of energy e.
- Q₁, Q₂: two real numbers (in the Lean, `C₁` and `C₂`).
- a1: Q(e₁, r₁) = Q₁. a2: Q(e₁, r₂) = Q₁. Together they say that the first body has the same squared amount at both places.
- b1: Q(e₂, r₁) = Q₂. b2: Q(e₂, r₂) = Q₂. Together they say the same of the second body.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | e₁² ≠ e₂² | hypothesis `he` |
| G3 | r₁ > 0 and r₂ > 0 | hypotheses `h₁`, `h₂` |
| G4 | r₁ ≠ r₂ | hypothesis `hne` |

**Derivation.**

1. Suppose a1, a2, b1 and b2 all hold.
2. Take a1 − b1 − a2 + b2. The terms with L/r cancel in pairs, and so do Q₁ and Q₂: &nbsp; (λ(r₁)² − λ(r₂)²)(e₁² − e₂²) = 0.
3. e₁² − e₂² is not zero (G2), so &nbsp; λ(r₁)² = λ(r₂)².
4. Put that into a2: &nbsp; λ(r₁)² e₁² + (1 + λ(r₁)²)(L/r₂ − 1) = Q₁.
5. Take a1 minus step 4: &nbsp; (1 + λ(r₁)²)(L/r₁ − L/r₂) = 0.
6. 1 + λ(r₁)² > 0, so &nbsp; L/r₁ = L/r₂.
7. r₁ and r₂ are not zero (G3), so L r₂ = L r₁; and L is not zero (G1, `L_pos`), so &nbsp; r₁ = r₂.
8. That contradicts G4.

**Result.** For every ruler scale λ and all numbers Q₁, Q₂: the four equalities a1, a2, b1, b2 do not all hold. ∎

**What it means.** No ruler, whatever its scale at each place, keeps the continued law's amount of energy the same between two different places for two bodies of different energy. This is the algebra of the next section.

---

## `continued_no_ruler_keeps_two_bodies`

Lean proof: [line 75](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/SchwarzschildRulers.lean#L75)

**What it proves.** Two free bodies of different energy move inside L along Schwarzschild's continued law of free fall. Read at two different places with one ruler, of any scale at each place, and special relativity at one place, their amounts of energy cannot be the same at the two places for both bodies.

**Symbols.**
- r₁, r₂: two distances from the centre, both inside L.
- L = 2G𝓜/C², with 𝓜 the amount of energy of the central body in A's units, G Newton's constant and C the speed of light.
- e₁, e₂: the energies of the two free bodies, each per unit of the body's rest energy.
- λ(r): the scale of the ruler at r.
- kⱼ = √(L/rⱼ − 1), for the place j = 1, 2.
- vᵢⱼ: the value of dr/dτ of body i at place j, with τ the body's own time. γᵢⱼ: the factor of special relativity for body i at place j. In the Lean, body 1 is `a` and body 2 is `b`: v₁₁ = `va₁`, v₁₂ = `va₂`, v₂₁ = `vb₁`, v₂₂ = `vb₂`, and the same for γ.
- γᵢⱼ · kⱼ: the amount of energy of body i, per unit of its rest energy, read at place j with that ruler.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | e₁² ≠ e₂² | hypothesis `he` |
| G3 | 0 < r₁ < L and 0 < r₂ < L | hypotheses `h₁`, `hL₁`, `h₂`, `hL₂` |
| G4 | r₁ ≠ r₂ | hypothesis `hne` |
| G5 | λ(r₁) > 0 and λ(r₂) > 0 | hypotheses `hlam₁`, `hlam₂` |
| G6 | The continued law of free motion (general relativity's, the comparison side), for body i at place j: vᵢⱼ² = C²(eᵢ² − 1 + L/rⱼ) | hypotheses `hva₁`, `hva₂`, `hvb₁`, `hvb₂` |
| G7 | Special relativity at one place, with the ruler of scale λ(rⱼ): γᵢⱼ² = 1 + (λ(rⱼ)/kⱼ)² vᵢⱼ²/C² | hypotheses `hγa₁`, `hγa₂`, `hγb₁`, `hγb₂` |

**Derivation.**

1. 0 < rⱼ < L gives L/rⱼ > 1, so &nbsp; kⱼ² = L/rⱼ − 1 > 0 (`inside_pos`).
2. Square the amount and put in G7 (`continued_law_count`, for each body i and each place j): &nbsp; (γᵢⱼ kⱼ)² = γᵢⱼ² kⱼ² = kⱼ² + λ(rⱼ)² vᵢⱼ²/C².
3. Put in G6, with eᵢ² − 1 + L/rⱼ = eᵢ² + kⱼ²: &nbsp; (γᵢⱼ kⱼ)² = λ(rⱼ)² eᵢ² + (1 + λ(rⱼ)²)(L/rⱼ − 1).
4. Suppose both bodies have the same amount at the two places: &nbsp; γ₁₁ k₁ = γ₁₂ k₂ and γ₂₁ k₁ = γ₂₂ k₂.
5. Put Q₁ = (γ₁₂ k₂)² and Q₂ = (γ₂₂ k₂)². With steps 3 and 4, the four equalities a1, a2, b1, b2 of `continued_no_ruler_two_bodies_two_places` hold for these Q₁, Q₂.
6. By that theorem, with G2, G3 and G4, they cannot all hold. Contradiction.

**Result.** γ₁₁ k₁ = γ₁₂ k₂ and γ₂₁ k₁ = γ₂₂ k₂ do not both hold. ∎

**What it means.** Inside L, along general relativity's continued law of free fall, no ruler of any kind keeps the amount of energy of two bodies of different energy between two different places. The premise of general relativity this bears on: that Schwarzschild's form, with its one constant, carries on to r < L.
