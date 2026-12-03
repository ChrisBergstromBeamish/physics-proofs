# Physics proofs for `CausalBoundary.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/CausalBoundary.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `length_between_observers`

Lean proof: [line 176](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/CausalBoundary.lean#L176)

**What it proves.** At any moment T, for observers P and Q on platforms at places joined by a path, with W/C² the integral of f · dr along the path from P to Q: f_Q/f_P = exp(W/C²); the length Λ = 2G m/C² of the amount of energy m = 𝓜/f that each observer's law holds is Λ_Q = Λ_P · exp(−W/C²); f_P Λ_P = f_Q Λ_Q = L with L = 2G𝓜/C²; at every moment and place where conservation holds, Λ = L exactly when f = 1, and Λ = L/f; the amounts read are m_Q = m_P · exp(−W/C²); and W/C² = ln f_Q − ln f_P.

**Symbols.**
- E: the places, any real normed space (the three distance coordinates of the documents are one instance; any other number of distance coordinates is another).
- G, C, 𝓜: the constants of the Lean's `Setting S`: G, the speed of light C (`S.c`), and the amount of energy 𝓜 in A's units (`S.M`).
- f(p), m(p): the clock rate and the amount of energy that the observer's law holds, at the moment and place p = (T, x); any functions.
- g(p): the acceleration that holds an observer on a platform, as a linear map on directions.
- D: any set of moments and places.
- T: any moment.
- x(s), s in [a, b]: a path at the moment T from the place x(a) of P to the place x(b) of Q, with the velocity x′(s); [a, b] is every s between a and b, both ends included, in either order (the Lean's `Set.uIcc a b`). f_P = f(T, x(a)), f_Q = f(T, x(b)), m_P = m(T, x(a)), m_Q = m(T, x(b)).
- W/C² = ∫ₐᵇ g(T, x(s))(x′(s))/(C² f(T, x(s))) ds: the integral of f · dr from P to Q, per unit of C² (the Lean file's text calls this integral W).
- Λ(m) = 2G m/C²: the length that goes with an amount of energy m (`lengthOf`); Λ_P = Λ(m_P), Λ_Q = Λ(m_Q). Nothing here says where this length lies or what it bounds.
- L = 2G𝓜/C² (`S.L`): a length, the value of f · Λ. No region is named by L; there is no difference between inside and outside L.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | G > 0, C > 0, 𝓜 > 0 | `S : Setting` |
| G2 | Conservation: f(p) · m(p) = 𝓜 at every moment and place p of D | hypothesis `hcons` |
| G3 | P's moment and place lies in D: (T, x(a)) ∈ D | hypothesis `hP` |
| G4 | Q's moment and place lies in D: (T, x(b)) ∈ D | hypothesis `hQ` |
| G5 | x has the velocity x′(s) at every s of [a, b] | hypothesis `hx` |
| G6 | The clock step at the moment T at every place of the path: ∇ₓf(T, ·) = g(T, ·)/C² at x(s) | hypothesis `hstep` |
| G7 | f(T, x(s)) > 0 at every s of [a, b] | hypothesis `hpos` |
| G8 | g(T, x(s))(x′(s))/(C² f(T, x(s))) is continuous on [a, b] | hypothesis `hk` |

G6 is derived from A3.1 and A3.2 in [`clockStep_from_conservation`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L246) (for any space of places, at a moment and a place: [`balance_iff_clockStep_anySpace`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean#L163)).

**Derivation.**

*Part 1: the clock rates.*

1. Along the path, φ(s) = f(T, x(s)). G5, G6 and the derivative of a composite function: &nbsp; φ′(s) = g(T, x(s))(x′(s))/C².
2. [`clock_ratio_eq_fdr_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/FieldEquations/SameClock.lean#L47) with step 1, G7 and G8: &nbsp; ln(f_Q/f_P) = W/C².
3. f_Q/f_P > 0 (G7), so &nbsp; f_Q/f_P = exp(W/C²).

*Part 2: the lengths and the amounts (`lengthOf_between`, Lean line 128).*

4. f_P · m_P = 𝓜 and f_Q · m_Q = 𝓜 (G2 with G3 and G4). Neither f_P nor f_Q is zero, since otherwise 𝓜 = 0, against G1. So &nbsp; m_P = 𝓜/f_P, &nbsp; m_Q = 𝓜/f_Q, &nbsp; and by step 3, exp(−W/C²) = f_P/f_Q.
5. &nbsp; Λ_Q = 2G𝓜/(C² f_Q) = (2G𝓜/(C² f_P)) · (f_P/f_Q) = Λ_P · exp(−W/C²).
6. For every observer whose law holds m with f · m = 𝓜 (`lengthOf_mul_and_eq_L_iff`, Lean line 105): &nbsp; f · Λ(m) = 2G (f m)/C² = 2G𝓜/C² = L. So f_P Λ_P = L and f_Q Λ_Q = L.
7. L ≠ 0 (G1). At every p in D, f(p) Λ(m(p)) = L (step 6 with G2). If Λ(m(p)) = L, then (f(p) − 1) L = 0, so f(p) = 1; if f(p) = 1, then Λ(m(p)) = L. So &nbsp; Λ(m(p)) = L ⟺ f(p) = 1.
8. 2G/C² ≠ 0 (G1), so dividing step 5 by it: &nbsp; m_Q = m_P · exp(−W/C²).

*Part 3: the integral depends only on the ends.*

9. The logarithm of step 3, with f_P > 0 and f_Q > 0 (G7): &nbsp; W/C² = ln f_Q − ln f_P.

*Part 4: the length at every moment and place where conservation holds.*

10. At every p in D, f(p) ≠ 0 (otherwise G2 gives 𝓜 = 0), and f(p) Λ(m(p)) = L (step 7): &nbsp; Λ(m(p)) = L/f(p).

**Result.**

- f_Q/f_P = exp(W/C²);
- Λ_Q = Λ_P · exp(−W/C²);
- f_P Λ_P = L and f_Q Λ_Q = L;
- for every p in D: Λ(m(p)) = L ⟺ f(p) = 1;
- m_Q = m_P · exp(−W/C²);
- W/C² = ln f_Q − ln f_P;
- for every p in D: Λ(m(p)) = L/f(p). ∎

**What it means.** At every moment and for any arrangement of energy, the integral of f · dr between any observers on platforms converts the amount of energy each reads, and the length 2G m/C² of that amount, by exp(−W/C²). The integral depends only on the ends of the path, so every path with the same ends that meets the givens gives the same value. The product f · Λ is L for every observer, and Λ = L exactly where the clock rate is 1. The statement converts a length between observers; it places nothing.
