# Physics proofs for `GRConservationLong.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/GRConservationLong.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationLong.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `powClock_lt_one`

Lean proof: [line 181](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationLong.lean#L181)

**What it proves.** The clock of the law of gravity that holds 𝓜/fⁿ runs slower than A's clock at every place of its region: f(r) < 1 at every r > (n+1)L/2.

**Symbols.**
- r: the distance from the centre. The proof covers every r > (n+1)L/2.
- n: the power, one of 0, 1, 2, …
- f(r): the clock rate at r, compared with the far observer A's clock.
- g(r): the acceleration that an observer on a platform at r feels. It is what it takes to stay in place.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C².

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | n is one of 0, 1, 2, … | `n : ℕ` |
| G3 | The clock: f(r) = (1 − (n+1)L/(2r))^(1/(n+1)) | `powClock` |
| G4 | r > (n+1)L/2 | hypothesis `hr` |

**Derivation.**

1. L > 0 (`L_pos`), so (n+1)L/2 ≥ 0 (`powClock_region_nonneg`), and with G4: &nbsp; r > 0.
2. On r > (n+1)L/2 the clock G3 is positive, has the slope f′ = G(𝓜/fⁿ)/(C²r²), and f(r) → 1 in the limit r → ∞ (`powClock_admissible`).
3. For a clock with those three properties, (fⁿ⁺¹)′ = (n+1) fⁿ f′ = (n+1)L/(2r²), which is the slope of 1 − (n+1)L/(2r); and both tend to 1 in the limit r → ∞. So (`power_law_clock`, used in `powClock_pow_succ`): &nbsp; f(r)ⁿ⁺¹ = 1 − (n+1)L/(2r).
4. (n+1)L/(2r) > 0 (step 1), so &nbsp; f(r)ⁿ⁺¹ < 1.
5. Suppose f(r) ≥ 1. Then f(r)ⁿ⁺¹ ≥ 1, against step 4.
6. So &nbsp; f(r) < 1.

**Result.** f(r) < 1 at every r > (n+1)L/2. ∎

**What it means.** At no place of its region does this clock run at A's rate: at every one of them it runs slower.

---

## `gr_conservation_passes_for_every_power`

Lean proof: [line 393](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationLong.lean#L393)

**What it proves.** For every power n = 0, 1, 2, …, take the one clock of the law of gravity that holds 𝓜/fⁿ, with the ruler 1/f. General relativity's conservation, with the source read from the metric, holds for every n. The amount of energy in A's units is too small for n = 0, constant for n = 1 and too large for n ≥ 2; with the source set to zero, general relativity's conservation holds for n = 1 only.

**Symbols.**
- t, r, θ, φ: the coordinates, in that order.
- n: the power, one of 0, 1, 2, …
- f(r): the clock rate at r, compared with the far observer A's clock. 1/f(r): the radial ruler.
- g(r): the acceleration that an observer on a platform at r feels. m(r): the amount of energy in the law of gravity that the observer at r writes.
- u(r), w(r): any other clock rate and holding acceleration (in the Lean statement, the bound `f` and `g` of the second conjunct).
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C². κ: the constant in Einstein's equations.
- R_μν, R, G_μν, G^μν, ∇_μ: the Ricci tensor, the scalar curvature, Einstein's tensor and the covariant divergence of the metric. R₀₀ is R_tt. T^μν: a source.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | n is one of 0, 1, 2, … | `n : ℕ` |
| G4 | The clock: f(r) = (1 − (n+1)L/(2r))^(1/(n+1)) | `powClock` |
| G5 | The clock step, for a clock f and an acceleration g on r > r₀: f′(r) = g(r)/C² at every r > r₀ | `ClockStep` |
| G6 | The law of gravity that holds m, on r > r₀: g(r) = G m(r)/r² at every r > r₀. Here m(r) = 𝓜/f(r)ⁿ | `LawOfGravity` |
| G7 | f(r) → 1 in the limit r → ∞ | `FarNormalized` |
| G8 | g(r) · r² → G𝓜 in the limit r → ∞ | `NewtonFarAway` |
| G9 | An energy E read at r comes to f(r) · E in A's units. Conserved on r > r₀: f(r) · m(r) = 𝓜 at every r > r₀ | `toA`, `CountCloses` |
| G10 | The ruler 1/f and the metric ds² = −C²f²dt² + dr²/f² + r²dθ² + r² sin²θ dφ² | `rulerOf`, `powMetric` |
| G11 | The region: r > (n+1)L/2 and 0 < θ < π | `region` |
| G12 | R_μν, G_μν, G^μν and ∇_μ from the standard coordinate formulas. The source read from the metric: T^μν = G^μν/κ. General relativity's conservation, for a source T on a region: G_μν = κ T_μν and ∇_μ T^μν = 0 at every place of the region | `ricci`, `einstein`, `einsteinUp`, `covDiv`, `grSource`, `GRConserves` |

**Derivation.**

*Part 1: the clock meets G5 to G8 on r > (n+1)L/2, with g(r) = G(𝓜/f(r)ⁿ)/r² (`powClock_admissible`).*

1. Write b(r) = 1 − (n+1)L/(2r), so that f = b^(1/(n+1)). For r > (n+1)L/2, b(r) > 0 and f(r) > 0.
2. b′ = (n+1)L/(2r²), and b^(1/(n+1) − 1) = 1/fⁿ. So (`powClock_hasDerivAt`): &nbsp; f′ = (1/(n+1)) · b^(1/(n+1) − 1) · b′ = L/(2r²fⁿ) = G(𝓜/fⁿ)/(C²r²) = g/C².
3. g is G m/r² with m = 𝓜/fⁿ, by its definition.
4. b(r) → 1 in the limit r → ∞, so f(r) → 1; and then g(r) · r² = G𝓜/f(r)ⁿ → G𝓜.

*Part 2: it is the only such clock (`power_law_clock_unique`).*

5. Let u > 0 on r > r₀, with r₀ ≥ 0, meet the clock step with a law of gravity that holds 𝓜/uⁿ, and let u(r) → 1 in the limit r → ∞. Then: &nbsp; (uⁿ⁺¹)′ = (n+1) uⁿ u′ = (n+1) G𝓜/(C²r²) = (n+1)L/(2r²).
6. That is the slope of 1 − (n+1)L/(2r), and both tend to 1 in the limit r → ∞. The same slope and the same limit (`power_law_clock`, by `eqOn_of_hasDerivAt_of_tendsto`): &nbsp; u(r)ⁿ⁺¹ = 1 − (n+1)L/(2r) at every r > r₀.
7. u > 0 makes the left side positive, so (n+1)L/(2r) < 1: &nbsp; r > (n+1)L/2.
8. By part 1 the clock f meets the same conditions, so f(r)ⁿ⁺¹ = 1 − (n+1)L/(2r) too (`powClock_pow_succ`). Two positive numbers with the same power n+1 are equal: &nbsp; u(r) = f(r).

*Part 3: general relativity's conservation holds with the source read from the metric (`gr_conservation_power_law`).*

9. By steps 1 and 2, f has the derivative G𝓜/(C²fⁿr²), and that has a derivative too (`roundData_power_law`, `hasDerivAt_powF1`). f > 0, so 1/f is not zero and has two derivatives (`roundData_ruler`).
10. So `gr_conservation_holds_identically` applies with N = f, B = 1/f and r₀ = (n+1)L/2 (its physics proof is the first section of [GRConservation.md](GRConservation.md)): general relativity's conservation holds with T^μν = G^μν/κ at every place of the region.

*Part 4: the amount of energy in A's units, at every r > (n+1)L/2 (`powClock_lt_one`, `powClock_count`).*

11. f(r) > 0 (step 1) and f(r) < 1 (`powClock_lt_one`, the section above).
12. In A's units (G9): &nbsp; f · (𝓜/fⁿ) = 𝓜 f/fⁿ. Times fⁿ it is 𝓜 f. As an integer power of f it is 𝓜 f¹⁻ⁿ.
13. n = 0: 𝓜 f < 𝓜, because f < 1. n = 1: 𝓜 f/f = 𝓜. n ≥ 2: fⁿ < f for 0 < f < 1, so 𝓜 < 𝓜 f/fⁿ.

*Part 5: conserved exactly when n = 1 (`countCloses_power_iff`).*

14. At the place r = (n+1)L/2 + 1 of the region, f ≠ 1 (step 11). If f · (𝓜/fⁿ) = 𝓜 there, then fⁿ = f, and with f > 0 and f ≠ 1 that gives n = 1.
15. If n = 1: &nbsp; f(r) · (𝓜/f(r)) = 𝓜 at every r of the region.

*Part 6: with the source zero, general relativity's conservation holds exactly when n = 1.*

16. Suppose it holds with T = 0. Then G_μν = κ · 0 = 0 at every place of the region, so R_μν = ½ R g_μν. Contract with g^μν: R = 2R, so R = 0, and R_μν = 0 (`ricci_zero_of_vacuum`, `ricci_zero_of_einstein_zero`).
17. For the law of gravity that holds 𝓜/fⁿ, with the ruler 1/f (`ricci00_every_power`): &nbsp; R₀₀ = (1 − n) · C² (G𝓜/C²)² f²/(f²ⁿ r⁴). The factor after (1 − n) is positive, so R₀₀ = 0 exactly when n = 1.
18. The region has a place in it (`region_nonempty`: r = (n+1)L/2 + 1, θ = π/2). Steps 16 and 17 at that place give n = 1.
19. If n = 1: the clock is √(1 − L/r) (`powClock_one`), and R_μν = 0 at every place with r > L (`fdr_ricci_zero`, through `powMetric_one_ricci_zero`: R₀₀ = C²N²(C_r + 2C_θ), R_rr = B²(2K_rθ − C_r), R_θθ = r²(K_rθ + K_θφ − C_θ) and R_φφ = sin²θ · R_θθ, with the four curvatures C_r = −L/r³, C_θ = L/(2r³), K_rθ = −L/(2r³), K_θφ = L/r³ of this clock and ruler). So G_μν = R_μν − ½ R g_μν = 0 = κ · 0 (`einstein_zero_of_ricci_zero`), and ∇_μ 0 = 0 (`covDiv_zero`).

*Part 7: at every place of the region.*

20. R₀₀ = 0 exactly when n = 1: step 17.
21. If T^μν = G^μν/κ = 0 at a place, then G^μν = 0 there (κ ≠ 0), so G_μν = g_μμ g_νν G^μν = 0, and R₀₀ = 0 as in step 16 (`grSource_ne_zero_of_ricci00`). By step 17, n = 1.
22. If n = 1: R_μν = 0 (step 19), so G^μν/κ = 0 (`grSource_zero_of_ricci_zero`).

**Result.** For every κ ≠ 0 and every n = 0, 1, 2, …, with the clock f of G4, g(r) = G(𝓜/f(r)ⁿ)/r² and the region of G11:

1. on r > (n+1)L/2: f′ = g/C²; g is the law of gravity that holds 𝓜/fⁿ; f(r) → 1 in the limit r → ∞; and g(r) · r² → G𝓜 in the limit r → ∞;
2. for every r₀ ≥ 0 and every u, w with u > 0, u′ = w/C² and w = G(𝓜/uⁿ)/r² on r > r₀, and u(r) → 1 in the limit r → ∞: at every r > r₀, r > (n+1)L/2 and u(r) = f(r);
3. general relativity's conservation holds with T^μν = G^μν/κ at every place of the region;
4. at every r > (n+1)L/2: 0 < f < 1; f · (𝓜/fⁿ) · fⁿ = 𝓜 f; f · (𝓜/fⁿ) = 𝓜 f¹⁻ⁿ; and f · (𝓜/fⁿ) is below 𝓜 for n = 0, equal to 𝓜 for n = 1, above 𝓜 for n ≥ 2;
5. conserved on r > (n+1)L/2, that is f · (𝓜/fⁿ) = 𝓜 at every such r, exactly when n = 1;
6. general relativity's conservation holds on the region with T = 0 exactly when n = 1;
7. at every place of the region: R₀₀ = 0 exactly when n = 1, and G^μν/κ = 0 exactly when n = 1. ∎

**What it means.** General relativity's conservation, with the source read from the metric, holds for every power alike: where the amount of energy is too small, where it is constant and where it is too large. The amount of energy is constant for n = 1 only; on general relativity's side it is the vacuum equation, with T = 0 set in empty space, that picks n = 1, and its conservation does not. The premise of general relativity this bears on: that ∇_μ T^μν = 0, for the source that Einstein's equations read from one metric, is the conservation of energy.

---

## `gr_conservation_passes_where_count_is_long`

Lean proof: [line 477](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationLong.lean#L477)

**What it proves.** Take the law of gravity that holds 𝓜/f², with its clock f = (1 − 3L/(2r))^(1/3) and the ruler 1/f, outside 3L/2. General relativity's conservation holds for it at every place, and the amount of energy in A's units is too large at every place: 𝓜/f, which is above 𝓜.

**Symbols.**
- t, r, θ, φ: the coordinates, in that order.
- f(r): the clock rate at r, compared with the far observer A's clock. 1/f(r): the radial ruler.
- g(r): the acceleration that an observer on a platform at r feels. m(r): the amount of energy in the law of gravity that the observer at r writes.
- u(r), w(r): any other clock rate and holding acceleration (in the Lean statement, the bound `f` and `g` of the third conjunct).
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C². κ: the constant in Einstein's equations.
- R₀₀, G_μν, G^μν, ∇_μ: the time-time part of the Ricci tensor, Einstein's tensor and the covariant divergence of the metric. T^μν: a source.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | The clock of the power n = 2: f(r) = (1 − 3L/(2r))^(1/(2+1)) | `powClock` |
| G4 | The clock step, f′(r) = g(r)/C², and the law of gravity that holds m, g(r) = G m(r)/r², each at every r > r₀. Here m(r) = 𝓜/f(r)² | `ClockStep`, `LawOfGravity` |
| G5 | f(r) → 1 in the limit r → ∞; g(r) · r² → G𝓜 in the limit r → ∞ | `FarNormalized`, `NewtonFarAway` |
| G6 | An energy E read at r comes to f(r) · E in A's units. Conserved on r > r₀: f(r) · m(r) = 𝓜 at every r > r₀ | `toA`, `CountCloses` |
| G7 | The ruler 1/f and the metric ds² = −C²f²dt² + dr²/f² + r²dθ² + r² sin²θ dφ² | `rulerOf`, `powMetric` |
| G8 | The region: r > 3L/2 and 0 < θ < π | `region` |
| G9 | R_μν, G_μν, G^μν and ∇_μ from the standard coordinate formulas. The source read from the metric: T^μν = G^μν/κ. General relativity's conservation, for a source T on a region: G_μν = κ T_μν and ∇_μ T^μν = 0 at every place of the region | `ricci`, `einstein`, `einsteinUp`, `covDiv`, `grSource`, `GRConserves` |

**Derivation.**

*Part 1: the clock (`powClock_two`).*

1. With n = 2 the clock G3 reads, at every r (`surface_clock_two`): &nbsp; f(r) = (1 − 3L/(2r))^(1/3).

*Parts 2, 3 and 4: `gr_conservation_passes_for_every_power`, the section above, with n = 2.*

2. (2+1)L/2 = 3L/2, so its region is r > 3L/2, 0 < θ < π.
3. Its part 1: on r > 3L/2 the clock meets the clock step with the law of gravity that holds 𝓜/f², f(r) → 1 and g(r) · r² → G𝓜 in the limit r → ∞.
4. Its part 2: every positive clock u on r > r₀ ≥ 0 that meets the clock step with a law holding 𝓜/u², with u(r) → 1 in the limit r → ∞, has r > 3L/2 and u(r) = f(r) at every r > r₀.
5. Its part 3: general relativity's conservation holds with T^μν = G^μν/κ at every place of the region.

*Part 5: the amount of energy in A's units, at every r > 3L/2.*

6. Part 4 of the section above: &nbsp; 0 < f(r) < 1.
7. In A's units (G6), with f not zero: &nbsp; f · (𝓜/f²) = 𝓜/f.
8. Part 4 of the section above for n = 2, which is ≥ 2: 𝓜 < f · (𝓜/f²). With step 7: &nbsp; 𝓜 < 𝓜/f.
9. For r > 3L/2 the base 1 − 3L/(2r) is positive, so by step 1, 1/f = (1 − 3L/(2r))^(−1/3). So: &nbsp; f · (𝓜/f²) − 𝓜 = 𝓜/f − 𝓜 = 𝓜((1 − 3L/(2r))^(−1/3) − 1).

*Parts 6, 7 and 8: none of the three holds for n = 2.*

10. Conserved on r > 3L/2 would give 2 = 1, by part 5 of the section above.
11. General relativity's conservation with T = 0 on the region would give 2 = 1, by its part 6.
12. R₀₀ = 0 at a place of the region would give 2 = 1, and so would G^μν/κ = 0 there, by its part 7.

**Result.** For every κ ≠ 0, with f the clock of G3, g(r) = G(𝓜/f(r)²)/r² and the region of G8:

1. f(r) = (1 − 3L/(2r))^(1/3) at every r;
2. on r > 3L/2: f′ = g/C²; g is the law of gravity that holds 𝓜/f²; f(r) → 1 in the limit r → ∞; and g(r) · r² → G𝓜 in the limit r → ∞;
3. for every r₀ ≥ 0 and every u, w with u > 0, u′ = w/C² and w = G(𝓜/u²)/r² on r > r₀, and u(r) → 1 in the limit r → ∞: at every r > r₀, r > 3L/2 and u(r) = f(r);
4. general relativity's conservation holds with T^μν = G^μν/κ at every place of the region;
5. at every r > 3L/2: 0 < f < 1; f · (𝓜/f²) = 𝓜/f; 𝓜 < 𝓜/f; and f · (𝓜/f²) − 𝓜 = 𝓜((1 − 3L/(2r))^(−1/3) − 1);
6. not conserved on r > 3L/2: it is false that f · (𝓜/f²) = 𝓜 at every such r;
7. general relativity's conservation does not hold on the region with T = 0;
8. at every place of the region: R₀₀ ≠ 0 and G^μν/κ ≠ 0. ∎

**What it means.** General relativity's conservation holds at every place for a clock and ruler with which the amount of energy in A's units is too large at every place, by 𝓜((1 − 3L/(2r))^(−1/3) − 1). Its holding does not tell an amount of energy that is too large from one that is constant. The premise of general relativity this bears on: that ∇_μ T^μν = 0, for the source that Einstein's equations read from one metric, is the conservation of energy.

---

## `gr_conservation_cannot_tell_short_exact_long`

Lean proof: [line 544](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservationLong.lean#L544)

**What it proves.** General relativity's conservation, with the source read from the metric, holds in each of three arrangements. In the first the amount of energy in A's units is too small at every place, in the second it is 𝓜 at every place, and in the third it is too large at every place.

**Symbols.**
- t, r, θ, φ: the coordinates, in that order.
- f(r): a clock rate, compared with the far observer A's clock. 1/f(r): its radial ruler.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C². κ: the constant in Einstein's equations.
- G_μν, G^μν, ∇_μ: Einstein's tensor and the covariant divergence of a metric. T^μν: a source.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | The clocks of the powers n = 0, 1, 2: f(r) = (1 − (n+1)L/(2r))^(1/(n+1)) | `powClock` |
| G4 | The one fixed number, m(r) = 𝓜, and its clock 1 − L/(2r) | `staticConstant`, `staticClock` |
| G5 | The f · dr clock √(1 − L/r), its ruler 1/√(1 − L/r), and the amount of energy as the observer at r reads it with that clock, 𝓜/f(r) | `fdrClock`, `fdrB`, `countRead` |
| G6 | For each clock f, the ruler 1/f and the metric ds² = −C²f²dt² + dr²/f² + r²dθ² + r² sin²θ dφ² | `staticMetric`, `roundMetric`, `powMetric` |
| G7 | The regions: r > L/2, r > L and r > 3L/2, each with 0 < θ < π | `region` |
| G8 | An energy E read at r comes to f(r) · E in A's units | `toA` |
| G9 | G_μν, G^μν and ∇_μ from the standard coordinate formulas. The source read from the metric: T^μν = G^μν/κ. General relativity's conservation, for a source T on a region: G_μν = κ T_μν and ∇_μ T^μν = 0 at every place of the region | `einstein`, `einsteinUp`, `covDiv`, `grSource`, `GRConserves` |

**Derivation.**

*Too small (n = 0).*

1. With n = 0 the clock G3 reads 1 − L/(2r): the clock of the one fixed number (`powClock_zero`).
2. General relativity's conservation holds for it, with the ruler 1/f and T^μν = G^μν/κ, on r > L/2 (`gr_conservation_passes_where_count_breaks`, part 1; its physics proof is in [GRConservation.md](GRConservation.md)).
3. Part 4 of the same theorem, at every r > 0 and so at every r > L/2: &nbsp; (1 − L/(2r)) · 𝓜 = 𝓜 − 𝓜L/(2r).
4. 𝓜L/(2r) > 0, so that is below 𝓜.

*Constant (n = 1).*

5. With n = 1 the clock G3 reads √(1 − L/r) (`powClock_one`).
6. On r > L this clock and its ruler have two derivatives and are not zero (`fdr_roundData`). So `gr_conservation_holds_identically` gives general relativity's conservation with T^μν = G^μν/κ on r > L.
7. f > 0 on r > L (`fdrClock_pos`), and g = G(𝓜/f)/r² is the law of gravity that holds 𝓜/f. So `function_keeps_count` (its physics proof is in [CountFromConservation.md](HiddenStaticConstant/CountFromConservation.md)) gives: &nbsp; f(r) · (𝓜/f(r)) = 𝓜 at every r > L.

*Too large (n = 2).*

8. `gr_conservation_passes_where_count_is_long`, the section above, parts 1, 4 and 5: the clock is (1 − 3L/(2r))^(1/3) at every r; general relativity's conservation holds with T^μν = G^μν/κ on r > 3L/2; and at every r > 3L/2, f · (𝓜/f²) = 𝓜/f and 𝓜 < 𝓜/f.

**Result.** For every κ ≠ 0:

1. Too small. The clock of n = 0 is 1 − L/(2r). General relativity's conservation holds for it with the ruler 1/f and T^μν = G^μν/κ at every place with r > L/2, 0 < θ < π. At every r > L/2: (1 − L/(2r)) · 𝓜 = 𝓜 − 𝓜L/(2r), and that is below 𝓜.
2. Constant. The clock of n = 1 is √(1 − L/r). General relativity's conservation holds for it with the ruler 1/f and T^μν = G^μν/κ at every place with r > L, 0 < θ < π. At every r > L: f(r) · (𝓜/f(r)) = 𝓜.
3. Too large. The clock of n = 2 is (1 − 3L/(2r))^(1/3) at every r. General relativity's conservation holds for it with the ruler 1/f and T^μν = G^μν/κ at every place with r > 3L/2, 0 < θ < π. At every r > 3L/2: f · (𝓜/f²) = 𝓜/f, and 𝓜 is below f · (𝓜/f²). ∎

**What it means.** General relativity's conservation holds alike where the amount of energy is too small at every place, where it is constant and where it is too large at every place: it does not tell the three apart. The premise of general relativity this bears on: that ∇_μ T^μν = 0, for the source that Einstein's equations read from one metric, is the conservation of energy.
