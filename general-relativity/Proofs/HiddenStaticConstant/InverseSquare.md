# Physics proofs for `InverseSquare.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `shell_ring_sum`

Lean proof: [line 68](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean#L68)

**What it proves.** Add up, at a place at the distance r from the centre of a thin round shell, the terms of the shell's pieces, each piece adding D of its own distance. The sum over the rings of the shell is one integral over the distance: (1/(2ar)) · ∫[s₋ → s₊] D(s) · s ds.

**Symbols.**
- D(s): the term that a point adds at the distance s from it, per unit of its amount of energy. Its dependence on s is left open.
- a: the radius of the shell. r: the distance from the shell's centre to the place where the terms are added up.
- The shell's amount of energy is its whole amount: every energy of its pieces, the energy that binds them included, each once. It is spread evenly over the sphere.
- θ: the angle, at the centre, between the line to that place and the line to a ring of the shell. The ring at θ holds the share ½ · sin θ dθ of the shell.
- s(θ) = √(r² + a² − 2ar · cos θ): the distance from the place to the ring at θ, by the law of cosines on the grid of the calculation.
- s₋ = |r − a| and s₊ = r + a: the distances to the nearest and to the farthest piece of the shell.
- ∫[p → q] … ds: the integral over s from p to q.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | a > 0 | hypothesis `ha` |
| G2 | r > 0 | hypothesis `hr` |
| G3 | a ≠ r: the place is not on the shell | hypothesis `hne` |
| G4 | D is continuous on s₋ ≤ s ≤ s₊ | hypothesis `hD` |
| G5 | s(θ) = √(r² + a² − 2ar · cos θ) | `ringDist` |

**Derivation.**

1. −1 ≤ cos θ ≤ 1 and ar ≥ 0 (G1, G2), so (`ring_sq_lower`, `ring_sq_upper`): &nbsp; (r − a)² ≤ r² + a² − 2ar · cos θ ≤ (r + a)².
2. By G3, (r − a)² > 0. So at every θ: &nbsp; s(θ) > 0, and s₋ ≤ s(θ) ≤ s₊.
3. The slope of r² + a² − 2ar · cos θ in θ is 2ar · sin θ, so the slope of its root is: &nbsp; s′(θ) = ar · sin θ/s(θ).
4. s is continuous (`ringDist_continuous`) and never zero (step 2), so s′ is continuous; and D(s) · s is continuous on the distances that s(θ) takes (G4, step 2). Change the variable from θ to s (`intervalIntegral.integral_comp_mul_deriv'`): &nbsp; ∫[0 → π] D(s(θ)) · s(θ) · s′(θ) dθ = ∫[s(0) → s(π)] D(s) · s ds.
5. The two ends: &nbsp; s(0) = √((r − a)²) = |r − a| = s₋, and s(π) = √((r + a)²) = r + a = s₊.
6. Put step 3 into the left side of step 4; s(θ) cancels: &nbsp; ar · ∫[0 → π] D(s(θ)) · sin θ dθ = ∫[s₋ → s₊] D(s) · s ds.
7. Divide by 2ar, which is not zero (G1, G2).

**Result.** ½ · ∫[0 → π] D(s(θ)) · sin θ dθ = (1/(2ar)) · ∫[s₋ → s₊] D(s) · s ds, with s₋ = |r − a| and s₊ = r + a. ∎

**What it means.** The sum over a round shell is one integral of D(s) · s over the distances from its nearest piece to its farthest piece. That holds whatever the dependence on distance D is.

---

## `affine_of_shell_mean`

Lean proof: [line 131](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean#L131)

**What it proves.** A continuous function ψ on s > 0 whose integral over every interval from r − a to r + a inside s > 0 is 2a · ψ(r) is a straight line there: ψ(s) = α + β · s.

**Symbols.**
- ψ(s): a function of the distance s > 0. In the next section ψ(s) = s · D(s).
- r, a: the middle and the half-width of an interval from r − a to r + a, with 0 < a < r.
- Φ(x) = ∫[1 → x] ψ(s) ds: a short name used in the derivation.
- α, β: two numbers.
- ∫[p → q] … ds: the integral over s from p to q.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | ψ is continuous on s > 0 | hypothesis `hψ` |
| G2 | For every 0 < a < r: ∫[r − a → r + a] ψ(s) ds = 2a · ψ(r) | hypothesis `h` |

**Derivation.**

*Part 1: ψ has a slope.*

1. ψ is continuous on s > 0 (G1), so Φ′(x) = ψ(x) at every x > 0, and for 0 < a < r: &nbsp; ∫[r − a → r + a] ψ(s) ds = Φ(r + a) − Φ(r − a).
2. Fix a > 0. By G2 and step 1, at every x > a: &nbsp; ψ(x) = (Φ(x + a) − Φ(x − a))/(2a).
3. The right side has a slope at every r > a, so ψ has it too: &nbsp; ψ′(r) = (ψ(r + a) − ψ(r − a))/(2a). With a = r/2 this covers every r > 0.

*Part 2: the value in the middle is the mean of the values at the two ends.*

4. Fix r. By G2 and step 1, for every half-width b with 0 < b < r: &nbsp; Φ(r + b) − Φ(r − b) = 2b · ψ(r).
5. Take the slope of both sides in b, at b = a: &nbsp; ψ(r + a) + ψ(r − a) = 2 · ψ(r).

*Part 3: the slope is the same at every place.*

6. Step 5 holds at every half-width b with 0 < b < r, and its right side does not change with b. Take the slope in b at b = a (ψ has a slope, step 3): &nbsp; ψ′(r + a) − ψ′(r − a) = 0.
7. For any 0 < x < y, take r = (x + y)/2 and a = (y − x)/2. Then 0 < a < r, r − a = x and r + a = y: &nbsp; ψ′(x) = ψ′(y).

*Part 4: ψ is a straight line.*

8. Write β = ψ′(1). By step 7: &nbsp; ψ′(s) = β at every s > 0.
9. So ψ(s) − β · s has the slope zero at every s > 0, and it is one number there (`IsOpen.is_const_of_deriv_eq_zero`): &nbsp; ψ(s) − β · s = ψ(1) − β.
10. Write α = ψ(1) − β.

**Result.** There are two numbers α and β with ψ(s) = α + β · s at every s > 0. ∎

**What it means.** A function whose mean over every interval is its value in the middle is a straight line. Applied to ψ(s) = s · D(s), it leaves two numbers open in the dependence on distance, and no more.

---

## `inverse_square_from_premise1`

Lean proof: [line 230](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean#L230)

**What it proves.** Suppose a thin round shell adds, at every place outside it, what a point at its centre adds, whatever the shell's radius, and suppose s · D(s) → 1 in the limit s → ∞, which is Newton's law in that limit. Then D(s) = 1/s at every distance s > 0.

**Symbols.**
- D(s): the term that a point adds at the distance s from it, per unit of its amount of energy. Its dependence on s is left open.
- a: the radius of a thin round shell. r: the distance from the shell's centre to a place outside it, r > a.
- θ: the angle, at the centre, between the line to that place and the line to a ring of the shell. The ring at θ holds the share ½ · sin θ dθ of the shell.
- s(θ) = √(r² + a² − 2ar · cos θ): the distance from the place to the ring at θ, by the law of cosines on the grid of the calculation.
- ψ(s) = s · D(s): a short name used in the derivation. α, β: two numbers.
- ∫[p → q] … ds: the integral over s from p to q.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | D is continuous on s > 0 | hypothesis `hD` |
| G2 | A round shell, at a place outside it, adds what a point at its centre adds, at every radius (the Lean file's premise 1, for a round content): ½ · ∫[0 → π] D(s(θ)) · sin θ dθ = D(r) for every 0 < a < r | hypothesis `hshell` |
| G3 | Newton's law in the limit s → ∞, which fixes Newton's constant: s · D(s) → 1 | hypothesis `hfar` |
| G4 | s(θ) = √(r² + a² − 2ar · cos θ) | `ringDist` |

**Derivation.**

1. By G1, ψ(s) = s · D(s) is continuous on s > 0.
2. Take any 0 < a < r. Then a ≠ r, |r − a| = r − a > 0, and D is continuous from r − a to r + a (G1). By `shell_ring_sum`: &nbsp; ½ · ∫[0 → π] D(s(θ)) · sin θ dθ = (1/(2ar)) · ∫[r − a → r + a] D(s) · s ds.
3. By G2 the left side is D(r). Multiply by 2ar: &nbsp; ∫[r − a → r + a] ψ(s) ds = 2ar · D(r) = 2a · ψ(r).
4. By `affine_of_shell_mean` (steps 1 and 3), there are two numbers α and β with: &nbsp; s · D(s) = α + β · s at every s > 0.
5. By G3, α + β · s → 1 in the limit s → ∞, and so does α + β · (s + 1). Their difference is the number β, and it tends to 1 − 1 = 0: &nbsp; β = 0.
6. Then G3 says that the number α tends to 1: &nbsp; α = 1.
7. So s · D(s) = 1 at every s > 0.

**Result.** D(s) = 1/s at every s > 0. ∎

**What it means.** The dependence on distance is not assumed. A round shell that acts outside itself as a point at its centre, at every radius, together with Newton's law in the limit s → ∞, fixes it at every distance: D(s) = 1/s.

---

## `inverse_square_law`

Lean proof: [line 282](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/HiddenStaticConstant/InverseSquare.lean#L282)

**What it proves.** With the two premises of the section above, and with k(s) the rate at which D falls with the distance, D′(s) = −k(s), each point's term falls as the inverse square: k(s) = 1/s² at every s > 0.

**Symbols.**
- D(s): the term that a point adds at the distance s from it, per unit of its amount of energy.
- k(s): the dependence on distance of a point's gravitational acceleration, left open. D(s) = ∫[s → ∞] k, so that D′ = −k.
- a, r, θ, s(θ): the round shell and the place outside it, as in the section above.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | D is continuous on s > 0 | hypothesis `hD` |
| G2 | D′(s) = −k(s) at every s > 0 | hypothesis `hk` |
| G3 | A round shell, at a place outside it, adds what a point at its centre adds, at every radius (the Lean file's premise 1, for a round content): ½ · ∫[0 → π] D(s(θ)) · sin θ dθ = D(r) for every 0 < a < r | hypothesis `hshell` |
| G4 | Newton's law in the limit s → ∞, which fixes Newton's constant: s · D(s) → 1 | hypothesis `hfar` |
| G5 | s(θ) = √(r² + a² − 2ar · cos θ) | `ringDist` |

**Derivation.**

1. By `inverse_square_from_premise1` (G1, G3, G4): &nbsp; D(s) = 1/s at every s > 0.
2. 1/s has the slope −1/s² at every s > 0, and D is 1/s all around such an s. So: &nbsp; D′(s) = −1/s².
3. A function has one slope at a place, so G2 and step 2 agree: &nbsp; −k(s) = −1/s².

**Result.** k(s) = 1/s² at every s > 0. ∎

**What it means.** The inverse square holds at every distance, not only in the limit s → ∞ where Newton's law is taken from observation.

---

## `shell_kernel`

This result covered a specific case: a round shell around a centre. The clock rate and the acceleration at every place, inside the bodies included, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean).

---

## `bodyDeficit_split`

This result covered a specific case: a round body built of shells around a centre, with a sum that the Lean file takes as a series in Newton's constant cut short, which is not exact. The clock rate at every place, inside the bodies included, for N bodies of arbitrary shape, exactly: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean).

---

## `bodyDeficit_bounded`

This result covered a specific case: a round body built of shells around a centre, with a sum that the Lean file takes as a series in Newton's constant cut short, which is not exact. With a bounded density, the clock rate at every place, inside the bodies included, for N bodies of arbitrary shape, exactly: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean).

---

## `bodyDeficit_hasDerivAt`

This result covered a specific case: a round body built of shells around a centre. The clock rate and the acceleration at every place, inside the bodies included, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean).

---

## `bodyForce_bound`

This result covered a specific case: a round body around a centre, for which m(r)/r² is the acceleration. With a bounded density, the acceleration at every place, inside the bodies included, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean).
