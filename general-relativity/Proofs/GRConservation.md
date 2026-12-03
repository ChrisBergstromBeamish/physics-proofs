# Physics proofs for `GRConservation.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/GRConservation.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `gr_conservation_holds_identically`

Lean proof: [line 629](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean#L629)

**What it proves.** For every round, still clock N and radial ruler B, general relativity's conservation holds at every place: the source that Einstein's equations read from the metric has zero covariant divergence. So has every source that satisfies Einstein's equations with that metric.

**Symbols.**
- t, r, θ, φ: the coordinates, in that order. Round: the same in every direction from the centre. Still: not changing in time.
- N(r): the clock rate at r. B(r): the radial ruler, dℓ = B dr. N′, N″, B′, B″: their derivatives in r.
- C: the speed of light in the metric. κ: the constant in Einstein's equations.
- g_μν: the metric. Γ, R_μν, R, G_μν, G^μν: its Christoffel symbols, Ricci tensor, scalar curvature and Einstein tensor. G^t_t, G^r_r, G^θ_θ, G^φ_φ: Einstein's tensor with one index raised.
- T^μν: a source, with T_μν = g_μα g_νβ T^αβ. ∇_μ T^μν: its covariant divergence.
- a = N² and b = B². The Lean computes with these.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | κ ≠ 0 | hypothesis `hκ` |
| G2 | C ≠ 0 | hypothesis `hc` |
| G3 | r₀ ≥ 0. At every r > r₀: N′ is the derivative of N, N″ of N′, B′ of B and B″ of B′; N(r) ≠ 0 and B(r) ≠ 0 | `RoundData`, hypothesis `hD` |
| G4 | The metric: ds² = −C²N²dt² + B²dr² + r²dθ² + r² sin²θ dφ² | `roundMetric` |
| G5 | The region: r > r₀ and 0 < θ < π | `region` |
| G6 | The standard coordinate formulas: Γ^α_μν = ½ g^αβ(∂_μ g_βν + ∂_ν g_βμ − ∂_β g_μν); R_μν from Γ and its derivatives; R = g^μν R_μν; G_μν = R_μν − ½ R g_μν; G^μν = g^μα g^νβ G_αβ | `christoffel`, `riemann`, `ricci`, `scalarCurv`, `einstein`, `einsteinUp` |
| G7 | The covariant divergence of S^μν: ∂_μ S^μν + Γ^μ_μλ S^λν + Γ^ν_μλ S^μλ | `covDiv` |
| G8 | The source that Einstein's equations read from the metric: T^μν = G^μν/κ | `grSource` |
| G9 | General relativity's conservation, for a metric and a source T on a region: G_μν = κ T_μν and ∇_μ T^μν = 0 at every place of the region | `GRConserves` |

**Derivation.**

*The quantities, from G6 for the metric G4, written with a = N² and b = B² (`stillData_of_roundData` carries G3 over to a and b).*

1. The Christoffel symbols that are not zero (`christoffel_still`): &nbsp; Γ^t_tr = a′/(2a), Γ^r_tt = C²a′/(2b), Γ^r_rr = b′/(2b), Γ^r_θθ = −r/b, Γ^r_φφ = −r sin²θ/b, Γ^θ_rθ = Γ^φ_rφ = 1/r, Γ^θ_φφ = −sin θ cos θ, Γ^φ_θφ = cos θ/sin θ.
2. The Ricci tensor has no entries off the diagonal (`ricci_still`): &nbsp; R_tt = C²(a″/(2b) − a′b′/(4b²) − a′²/(4ab) + a′/(rb)), R_rr = −a″/(2a) + a′b′/(4ab) + a′²/(4a²) + b′/(rb), R_θθ = rb′/(2b²) − ra′/(2ab) + 1 − 1/b, R_φφ = sin²θ · R_θθ.
3. Einstein's tensor has none either, and on the diagonal G_μμ = g_μμ G^μ_μ (`einstein_still`), with: &nbsp; G^t_t = −1/r² + (1/b)(1/r² − b′/(rb)), G^r_r = −1/r² + (1/b)(1/r² + a′/(ra)), G^θ_θ = G^φ_φ = (1/b)(a″/(2a) − a′²/(4a²) − a′b′/(4ab) + (a′/(2a) − b′/(2b))/r).
4. Raised (`einsteinUp_still`): &nbsp; G^tt = G^t_t/(−C²a), G^rr = G^r_r/b, G^θθ = G^θ_θ/r², G^φφ = G^θ_θ/(r² sin²θ), and zero off the diagonal.

*The divergence of G^μν is zero (`covDiv_einsteinUp_still`).*

5. Nothing depends on t or φ, and G^θθ does not depend on θ. So the only derivative ∂_μ G^μν that is not zero is (`pd_einsteinUp_still`): &nbsp; ∂_r G^rr = (G^r_r/b)′.
6. ν = t and ν = φ: every term of G7 has a factor that is zero (steps 1, 4 and 5).
7. ν = θ: &nbsp; Γ^φ_φθ G^θθ + Γ^θ_φφ G^φφ = (cos θ/sin θ) G^θ_θ/r² − sin θ cos θ · G^θ_θ/(r² sin²θ) = 0.
8. ν = r: &nbsp; (G^r_r/b)′ + (a′/(2a) + b′/(2b) + 2/r) G^rr + Γ^r_tt G^tt + Γ^r_rr G^rr + Γ^r_θθ G^θθ + Γ^r_φφ G^φφ = (1/b)[(G^r_r)′ + (a′/(2a))(G^r_r − G^t_t) + (2/r)(G^r_r − G^θ_θ)].
9. Put the three expressions of step 3 into the bracket: it is zero, for every a and b. The Lean closes it by algebra. Written with N and B, where a′/(2a) = N′/N, the same identity is the Lean's `radial_divergence_identity`: &nbsp; (G^r_r)′ + (N′/N)(G^r_r − G^t_t) + (2/r)(G^r_r − G^θ_θ) = 0.
10. So ∇_μ G^μν = 0 at every place of the region, for every N and B of G3.

*The source read from the metric meets general relativity's conservation (`gr_conservation_holds_identically_still`, first half).*

11. The metric has no entries off the diagonal, so T_μν = g_μμ g_νν T^μν (`lower_still`) and G^μν = G_μν/(g_μμ g_νν) (`einsteinUp_still_div`). No g_μμ is zero in the region, because C, N, B, r and sin θ are not zero there (`stillMetric_diag_ne`).
12. For T^μν = G^μν/κ, with κ ≠ 0 (`einstein_eq_kappa_lower_grSource`): &nbsp; κ T_μν = κ g_μμ g_νν G^μν/κ = G_μν.
13. By step 10 (`covDiv_grSource`): &nbsp; ∇_μ(G^μν/κ) = (∇_μ G^μν)/κ = 0.

*Every source that Einstein's equations allow meets it (second half).*

14. Let T have G_μν = κ T_μν at every place of the region. By step 11 (`source_read_still`): &nbsp; T^μν = G_μν/(κ g_μμ g_νν) = G^μν/κ there.
15. The region is open, so near each of its places T is the source of G8, and the two have the same divergence there (`covDiv_congr`). By step 13: &nbsp; ∇_μ T^μν = 0.

**Result.** At every place of the region r > r₀, 0 < θ < π:

- with T^μν = G^μν/κ: G_μν = κ T_μν and ∇_μ T^μν = 0;
- for every source T with G_μν = κ T_μν at every place of the region: ∇_μ T^μν = 0. ∎

**What it means.** General relativity's conservation holds for every round, still clock and ruler, whatever they are: it puts no condition on the clock and none on the ruler. The premise of general relativity this bears on: that ∇_μ T^μν = 0, for the source that Einstein's equations read from one metric, is the conservation of energy.

---

## `gr_conservation_passes_where_count_breaks`

Lean proof: [line 877](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean#L877)

**What it proves.** Take the clock of the one fixed number 𝓜, N = 1 − L/(2r), with the ruler 1/N. Outside L/2 general relativity's conservation holds for it, the source that general relativity reads there in empty space is not zero, and the amount of energy in A's units is too small at every place, by 𝓜L/(2r). So general relativity's conservation does not make the amount of energy constant.

**Symbols.**
- t, r, θ, φ: the coordinates, in that order.
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C². κ: the constant in Einstein's equations.
- N(r) = 1 − L/(2r): the clock rate. B(r) = 1/N(r): the radial ruler.
- f(r), g(r), m(r): any clock rate, any holding acceleration, and the amount of energy that a law of gravity holds at r.
- R_μν, G_μν, G^μν, ∇_μ: the Ricci tensor, Einstein's tensor and the covariant divergence of the metric. G^μ_ν: Einstein's tensor with one index raised. R₀₀ is R_tt.
- T^μν: a source.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | The one fixed number: the amount of energy in the law of gravity is m(r) = 𝓜 at every r | `staticConstant` |
| G4 | Its clock: N(r) = 1 − L/(2r) | `staticClock` |
| G5 | The ruler B(r) = 1/N(r), and the metric ds² = −C²N²dt² + dr²/N² + r²dθ² + r² sin²θ dφ² | `rulerOf`, `staticMetric` |
| G6 | The region: r > L/2 and 0 < θ < π | `region` |
| G7 | An energy E read at r comes to f(r) · E in A's units. Conserved, for a clock f and a law's amount m on r > r₀: f(r) · m(r) = 𝓜 at every r > r₀ | `toA`, `CountCloses` |
| G8 | The clock step, f′(r) = g(r)/C², and the law of gravity, g(r) = G m(r)/r², each at every r > r₀ | `ClockStep`, `LawOfGravity` |
| G9 | R_μν, G_μν, G^μν and ∇_μ from the standard coordinate formulas; G^μ_ν = g^μα G_αν | `ricci`, `einstein`, `einsteinUp`, `covDiv`, `mixedEinstein` |
| G10 | The source read from the metric: T^μν = G^μν/κ. General relativity's conservation, for a metric and a source T on a region: G_μν = κ T_μν and ∇_μ T^μν = 0 at every place of the region | `grSource`, `GRConserves` |
| G11 | A statement, not assumed: "the one fixed number keeps the amount of energy". There are r₀, f and g with the clock step, the law of gravity with m = 𝓜, and f(r) · 𝓜 = 𝓜 at every r > r₀ | `StaticConstantKeepsCount` |
| G12 | A statement, not assumed: "general relativity's conservation makes the amount of energy constant". For every round, still clock N and ruler B (each with two derivatives and neither zero on r > r₀ ≥ 0), every g and m with the clock step and the law of gravity on r > r₀: if some source T meets general relativity's conservation with the metric of N and B on the region r > r₀, 0 < θ < π, then N(r) · m(r) = 𝓜 at every r > r₀ | `GRConservationClosesCount` |

**Derivation.**

*Part 1: general relativity's conservation holds (`gr_conservation_holds_identically` with `roundData_static`).*

1. The derivatives of the clock (`hasDerivAt_staticN`, `hasDerivAt_staticN'`): &nbsp; N′ = L/(2r²), N″ = −L/r³.
2. For r > L/2, L/(2r) < 1, so N(r) > 0 (`staticClock_pos`). Then B = 1/N is not zero and has two derivatives (`roundData_ruler`).
3. So N and B meet the conditions of `gr_conservation_holds_identically`, the section above, with r₀ = L/2: general relativity's conservation holds with T^μν = G^μν/κ at every place of the region.

*Part 2: Einstein's tensor (`static_mixedEinstein`).*

4. For every round, still N and B, G^μ_ν has no entries off the diagonal (`mixedEinstein_round`), and: &nbsp; G^t_t = −1/r² + (1/B²)(1/r² − 2B′/(rB)), G^r_r = −1/r² + (1/B²)(1/r² + 2N′/(rN)), G^θ_θ = G^φ_φ = (1/B²)(N″/N − N′B′/(NB) + (N′/N − B′/B)/r).
5. With B = 1/N: 1/B² = N² and B′/B = −N′/N. So &nbsp; G^t_t = G^r_r = (N² − 1)/r² + 2NN′/r, and G^θ_θ = G^φ_φ = NN″ + N′² + 2NN′/r.
6. Put in G4 and step 1 (`static_grc`): N² − 1 = −L/r + L²/(4r²), 2NN′/r = L/r³ − L²/(2r⁴), NN″ = −L/r³ + L²/(2r⁴), N′² = L²/(4r⁴). So &nbsp; G^t_t = G^r_r = −L²/(4r⁴), and G^θ_θ = G^φ_φ = L²/(4r⁴).

*Part 3: the source it reads is not zero (`static_source_nonzero`).*

7. G_tt = C²N²(2K_rθ + K_θφ), with K_rθ = B′/(rB³) and K_θφ = (1 − 1/B²)/r² (`einstein00_round`). For this clock and ruler: &nbsp; 2K_rθ + K_θφ = −2NN′/r + (1 − N²)/r² = L²/(4r⁴).
8. G^tt = G_tt/(g_tt)² (`einsteinUp_still_div`), with g_tt = −C²N². So &nbsp; T^tt = G^tt/κ = L²/(4κC²N²r⁴).
9. L > 0, and κ, C, N and r are not zero: &nbsp; T^tt ≠ 0 at every place of the region.

*Part 4: the amount of energy in A's units (`static_count_short`).*

10. For r > 0: &nbsp; N(r) · 𝓜 = (1 − L/(2r)) · 𝓜 = 𝓜 − 𝓜L/(2r).
11. 𝓜L/(2r) > 0 (G1), so &nbsp; N(r) · 𝓜 ≠ 𝓜.

*Part 5: the statement G11 is false (`not_staticConstantKeepsCount`).*

12. Suppose G11 holds for some r₀, f and g. By `static_count_closes_only_without_gravity` (its physics proof is the first section of [CountFromConservation.md](HiddenStaticConstant/CountFromConservation.md)), g(r) = 0 at every r > r₀.
13. But the law of gravity with m = 𝓜 gives, at r = max(r₀, 0) + 1: &nbsp; g(r) = G𝓜/r² > 0. Contradiction.

*Part 6: not conserved, and R₀₀ ≠ 0 (`static_constant_fails_both`, with f = N, g = G𝓜/r² and r₀ = L/2).*

14. N′ = L/(2r²) = G𝓜/(C²r²) = g/C²: the clock step holds (`hasDerivAt_staticClock`). The law of gravity holds with m = 𝓜, which is 𝓜/N⁰.
15. Some clock rate on r > r₀ is not 1 (`exists_clock_ne_one`): a clock rate equal to 1 at every r > r₀ has the slope 0, and the clock step gives the slope G𝓜/(C²r²) > 0.
16. For the law of gravity that holds 𝓜/fⁿ, with f > 0, conserved on r > r₀ holds exactly when n = 1 (`countCloses_power_iff`): at a place where f ≠ 1, f · 𝓜/fⁿ = 𝓜 gives fⁿ = f, so n = 1. Here N > 0 (step 2) and n = 0: not conserved on r > L/2.
17. For that law with the ruler 1/f (`ricci00_every_power`): &nbsp; R₀₀ = (1 − n) C² (G𝓜/C²)² f²/(f²ⁿ r⁴), which is zero exactly when n = 1. Here n = 0: R₀₀ = C² (G𝓜/C²)² N²/r⁴ ≠ 0 at every place of the region.

*Part 7: the statement G12 is false (`gr_conservation_does_not_close_count`).*

18. Suppose G12 holds. Apply it to N and B = 1/N on r > L/2, with g = G𝓜/r² and m = 𝓜. Steps 2 and 14 give its conditions, and step 3 gives a source that meets general relativity's conservation. It concludes: &nbsp; N(r) · 𝓜 = 𝓜 at every r > L/2.
19. At r = L, which is above L/2, step 10 gives N(L) · 𝓜 = 𝓜/2, and that is not 𝓜 (step 11). Contradiction.

**Result.** For the clock N = 1 − L/(2r) with the ruler 1/N:

1. general relativity's conservation holds with T^μν = G^μν/κ at every place of the region r > L/2, 0 < θ < π;
2. at every place of the region, G^μ_ν has no entries off the diagonal, G^t_t = G^r_r = −L²/(4r⁴) and G^θ_θ = G^φ_φ = L²/(4r⁴);
3. at every place of the region, T^tt = G^tt/κ ≠ 0;
4. at every r > 0: N(r) · 𝓜 = 𝓜 − 𝓜L/(2r), and N(r) · 𝓜 ≠ 𝓜;
5. the statement G11 is false;
6. for every place of the region: it is false that N(r) · 𝓜 = 𝓜 at every r > L/2 (`CountCloses` fails), and R₀₀ ≠ 0 at that place;
7. the statement G12 is false. ∎

**What it means.** General relativity's conservation holds for the clock and ruler of the one fixed number, at every place where the amount of energy in A's units is too small by 𝓜L/(2r). Its holding does not make the amount of energy constant. The premise of general relativity this bears on: that ∇_μ T^μν = 0, for the source that Einstein's equations read from one metric, is the conservation of energy.

---

## `gr_definition_of_conservation_incorrect`

Lean proof: [line 1506](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/GRConservation.lean#L1506)

**What it proves.** The theorem joins eight results about general relativity's definition of conservation: zero covariant divergence of the source that Einstein's equations read from one metric. The definition holds for every round, still clock and ruler, does not give Einstein's equations, and holds in arrangements where the amount of energy is not constant. Newton's forces at one moment add up to zero, and with a force that waited for light they do not; and the local form of general relativity's closed-surface test passes a clock for which the law of gravity with the amounts of energy each observer reads does not hold.

**Symbols.**
- 𝓜: the amount of energy in A's units. G: Newton's constant. C: the speed of light. L = 2G𝓜/C². κ: the constant in Einstein's equations.
- t, r, θ, φ: the coordinates of the round, still metrics. N(r), B(r): a clock rate and a radial ruler. F(r) = 1 − L/r.
- R_μν, G_μν, G^μν, ∇_μ, T^μν: as in the first section. R₀₀ is R_tt.
- Parts 6 and 7: a plane with two coordinates. m₁, m₂: the amounts of energy of two bodies (each as E/C²). d, s: two lengths. K = G m₁ m₂/d². q = (1 + s²/d²)^(−3/2). In these two parts G is any real number that the part names.
- Part 8: a flat grid of three coordinates. x: a place. xₐ, 𝓜ₐ: the place and the amount of energy of body a; Lₐ = 2G𝓜ₐ/C². p: the place of one of the bodies (the Lean's `X bb`). e₁: the unit step along the first axis; (x − p)₁: the first coordinate of x − p. ε: the strength of the dipole term. F, F_d: the f · dr clock and the dipole clock. g_hold: a holding acceleration.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | 𝓜 > 0, G > 0 and C > 0; L = 2G𝓜/C² | `Setting`, `Setting.L` |
| G2 | κ ≠ 0 | hypothesis `hκ` |
| G3 | A round, still clock N and ruler B on r > r₀: r₀ ≥ 0, each has a first and a second derivative there and neither is zero there. Their metric: ds² = −C²N²dt² + B²dr² + r²dθ² + r² sin²θ dφ². The region: r > r₀, 0 < θ < π | `RoundData`, `roundMetric`, `region` |
| G4 | R_μν, G_μν, G^μν and ∇_μ from the standard coordinate formulas. The source read from the metric: T^μν = G^μν/κ. General relativity's conservation, for a metric and a source T on a region: G_μν = κ T_μν and ∇_μ T^μν = 0 at every place of the region | `ricci`, `einstein`, `einsteinUp`, `covDiv`, `grSource`, `GRConserves` |
| G5 | A statement, not assumed: "conservation and the Bianchi identity give Einstein's equations". For every smooth, symmetric metric with a determinant that is not zero on the places with t > 0, and every smooth, symmetric source T there: if ∇_μ T^μν = 0 and ∇_μ G^μν = 0 there, then G_μν = κ T_μν there | `ConservationAndBianchiImplyEinstein` |
| G6 | The one fixed number 𝓜, its clock N = 1 − L/(2r), the ruler 1/N and their metric | `staticConstant`, `staticClock`, `rulerOf`, `staticMetric` |
| G7 | A statement, not assumed: "general relativity's conservation makes the amount of energy constant". For every clock N and ruler B of G3, every g and m with N′ = g/C² and g = G m/r² on r > r₀: if some source T meets general relativity's conservation with their metric on the region, then N(r) · m(r) = 𝓜 at every r > r₀ | `GRConservationClosesCount`, with `ClockStep`, `LawOfGravity`, `CountCloses` |
| G8 | Schwarzschild's form carried on inside L (general relativity's, the comparison side): ds² = −C²F dt² + dr²/F + r²dθ² + r² sin²θ dφ², F = 1 − L/r, at the places with 0 < r < L and 0 < θ < π | `schwF`, `continuedMetric`, `shellOn` |
| G9 | A statement, not assumed: "the continued form keeps an amount of energy inside L", for a free body of energy e. Either there are r and α with 0 < r < L and α² F(r) = 1. Or there are a ruler scale λ(r) > 0 on 0 < r < L and a number Q such that, at every 0 < r < L and for all γ ≥ 0 and v with v² = C²(e² − 1 + L/r) and γ² = 1 + (λ(r)/k)² v²/C², where k = √(L/r − 1): γ k = Q | `ContinuedFormKeepsCount` |
| G10 | Newton's law in a plane for the force on a first body toward a second body: (G m m′/D³)(x′ − x), with m and m′ their amounts of energy at one moment, x and x′ their places and D the distance between them | `pairForce` |
| G11 | In the grid: Lₐ = 2G𝓜ₐ/C²; the f · dr clock F(x) = 1 − Σₐ Lₐ/\|x − xₐ\|; the dipole clock F_d(x) = F(x) + ε (x − p)₁/\|x − p\|³; their clock rates √F and √F_d | `countLength`, `gridDist`, `pointSum`, `dipole`, `dipoleClock`, `fdrRoot`, `dipoleRoot` |
| G12 | ∇²F = Σᵢ ∂ᵢ∂ᵢF in the grid. The rulers of observers on platforms, for a clock F: along the direction of ∇F a grid step dx reads dx/√F, and across it the grid's own length. On those rulers, with h their matrix: Δ_h φ = (1/√det h) Σᵢ ∂ᵢ(√det h · (h⁻¹∇φ)ᵢ) | `lap3`, `heldRulers`, `lapBeltrami` |
| G13 | The gradient of the dipole clock: ∂ⱼF_d = Σₐ Lₐ (x − xₐ)ⱼ/\|x − xₐ\|³ + ε (δⱼ/\|x − p\|³ − 3 (x − p)₁ (x − p)ⱼ/\|x − p\|⁵), with δⱼ = 1 for j = 1 and 0 otherwise. "∇F_d ≠ 0" stands for Σⱼ (∂ⱼF_d)² > 0 | `dipoleGrad` |
| G14 | The law of gravity with the amounts of energy that each observer reads, for a clock rate f and a holding acceleration g_hold. Three conditions: (i) ∇f = g_hold/C²; (ii) g_hold = (1/f) Σₐ (G𝓜ₐ/\|x − xₐ\|³)(x − xₐ); (iii) f(x) → 1 in the limit \|x\| → ∞. On the ray beyond T: (i) and (ii) at every place p + t e₁ with t > T, and (iii). Everywhere: (i) and (ii) at every place off the bodies, and (iii) | `CountLawOnRay`, `CountLawEverywhere`, `ray`, `lawSum` |

**Derivation.**

*Part 1: it holds for every round, still clock and ruler (`gr_conservation_holds_identically`).*

1. C > 0 (G1), so C ≠ 0, and κ ≠ 0 (G2). For every N and B of G3, the first section of this file gives both halves of its Result.

*Part 2: the statement G5 is false (`conservation_and_bianchi_do_not_imply_einstein`).*

2. Take the metric with g_tt = −1 and g_xx = g_yy = g_zz = t⁴ on t > 0 (in that Lean file the speed of light is 1), and the source T = 0. The metric is smooth and symmetric, and its determinant −t¹² is not zero.
3. ∇_μ 0 = 0 (`covDiv_zero`). From the formulas of G4, with i for each of x, y, z: Γ^t_ii = 2t³, Γ^i_ti = 2/t; G_tt = 12/t², G_ii = −8t²; G^tt = 12/t², G^ii = −8/t⁶.
4. The divergence of G^μν (`covDiv_einsteinUp_flrwT2`): for ν = t, &nbsp; −24/t³ + 3 · (2/t)(12/t²) + 3 · (2t³)(−8/t⁶) = 0; for ν = i every term is zero.
5. So both divergences are zero on t > 0. If G5 were true, it would give G_tt = κ · 0 = 0 at t = 1. But G_tt = 12 there (`einstein_flrwT2_00`). Contradiction.

*Part 3: the statement G7 is false (`gr_conservation_does_not_close_count`).*

6. Part 7 of the section above: G7 applied to the clock N = 1 − L/(2r) with the ruler 1/N would give N(L) · 𝓜 = 𝓜, and N(L) · 𝓜 = 𝓜/2.

*Part 4: the source read from that clock and ruler is not zero (`static_source_nonzero`).*

7. Part 3 of the section above: &nbsp; T^tt = G^tt/κ = L²/(4κC²N²r⁴) ≠ 0 at every place with r > L/2, 0 < θ < π.

*Part 5: the continued form inside L (`continued_source_zero`, `schwarzschild_continuation_keeps_no_count`).*

8. Use step 3 of the first section with a = F and b = 1/F. Inside L, F < 0 (`schwF_neg`), so neither is zero (`stillData_continued`). They give: &nbsp; G^t_t = G^r_r = (F − 1 + rF′)/r², and G^θ_θ = G^φ_φ = F″/2 + F′/r.
9. F = 1 − L/r, F′ = L/r², F″ = −2L/r³: all of them are zero. So G_μν = 0 at every place with 0 < r < L, 0 < θ < π (`continued_einstein_zero`).
10. With the source T = 0: G_μν = 0 = κ · 0, and ∇_μ 0 = 0 (`lower_zero`, `covDiv_zero`). General relativity's conservation holds there.
11. The first alternative of G9: inside L, F(r) < 0, so α² F(r) ≤ 0 is never 1 (`continued_no_frame_at_rest`).
12. The second alternative of G9: at each 0 < r < L take v = √(C²(e² − 1 + L/r)) and γ = √(1 + (λ(r)/k)² v²/C²). Then γ k = Q, and `continued_law_count` gives: &nbsp; λ(r)² e² + (1 + λ(r)²)(L/r − 1) = Q² at every 0 < r < L.
13. At r = L/(Q² + 2), which is inside L, L/r − 1 = Q² + 1, so the left side is at least Q² + 1, which is above Q² (`continued_count_not_constant_any_ruler`). Contradiction. So G9 is false for every e.

*Part 6: Newton's forces at one moment add up to zero (`forces_at_one_moment_add_to_zero`). No equation of general relativity enters.*

14. Take any G, m₁, m₂, s and any d > 0. Body 1, with m₁, is at (0, 0). The other body, with m₂, has come apart into two halves with m₂/2 each, at (d, s) and (d, −s). Each half is at the distance D = √(d² + s²) from body 1, and q = d³/D³ (`q_eq`).
15. The forces on the two halves toward body 1 (G10): &nbsp; (G(m₂/2)m₁/D³)(−d, −s) + (G(m₂/2)m₁/D³)(−d, s) = (−G m₁ m₂ d/D³, 0) = (−Kq, 0).
16. The forces on body 1 toward the two halves: &nbsp; (G m₁(m₂/2)/D³)(d, s) + (G m₁(m₂/2)/D³)(d, −s) = (Kq, 0).
17. All four: &nbsp; (−Kq, 0) + (Kq, 0) = (0, 0).

*Part 7: with a force that waited for light they do not (`delayed_force_changes_momentum`). No equation of general relativity enters.*

18. Take G > 0, m₁ > 0, m₂ > 0, d > 0 and s ≠ 0. Then 1 + s²/d² > 1, and the power −3/2 of a number above 1 is below 1: &nbsp; q < 1.
19. The force on body 1 toward the other body where it was before it came apart, at (d, 0): &nbsp; (G m₁ m₂/d³)(d, 0) = (K, 0).
20. The forces on the halves at one moment (step 15) and the force of step 19: &nbsp; (−Kq, 0) + (K, 0) = (K(1 − q), 0).
21. K > 0 and 1 − q > 0, so &nbsp; K(1 − q) ≠ 0.

*Part 8: the closed-surface test and the dipole clock (`closed_surface_test_passes_without_count`), for every finite arrangement of bodies, each of its bodies as the one at p, and every ε ≠ 0.*

22. ∇²(1/|x − xₐ|) = 0 off xₐ, so ∇²F = 0 off the bodies (`lap3_pointSum`); and ∇²(ε (x − p)₁/|x − p|³) = 0 off p (`lap3_dipole`). So (`lap3_dipoleClock`): &nbsp; ∇²F_d = 0 at every place off the bodies.
23. For any clock F, on an open set where F > 0 and ∇F ≠ 0 (`held_lapBeltrami`): &nbsp; Δ_h √F = √F · ½∇²F. With step 22 (`dipole_held_lapBeltrami`): Δ_h √F_d = 0 on every such set off the bodies.
24. |x|(1 − F) → Σₐ Lₐ in the limit |x| → ∞ (`far_total`). The dipole term is at most |ε|/|x − p|² in size, so |x| times it tends to 0 (`far_dipole`). So (`dipoleClock_far_total`): &nbsp; |x|(1 − F_d) → Σₐ Lₐ.
25. Suppose f = √F_d meets G14 on the ray beyond some T, with some g_hold. Along the ray x(t) = p + t e₁, for large t, (i) and (ii) give (`gradSum_eq_lawSum`, `hasFDerivAt_pointSum`): &nbsp; d(f²)/dt = 2f (∇f)₁ = (2/C²) Σₐ (G𝓜ₐ/|x − xₐ|³)(x − xₐ)₁ = dF/dt.
26. By (iii), f² → 1 along the ray, and F → 1 too. The same slope and the same limit: f² = F on the ray for large t (`eqOn_of_hasDerivAt_of_tendsto`).
27. But on the ray f² = F_d = F + ε/t² (`dipole_ray`). So ε/t² = 0 and ε = 0. Contradiction (`dipole_fails_count_on_ray`).
28. The conditions of G14 everywhere hold in particular on the ray beyond some T, so they fail too (`dipole_fails_count`).
29. For the f · dr clock f = √F take g_hold = C²∇√F = C²∇F/(2√F), and T so large that the ray beyond T is off the bodies and has F > 0. Then (i) holds; (ii) holds because ∇F = Σₐ Lₐ(x − xₐ)/|x − xₐ|³ and Lₐ = 2G𝓜ₐ/C²; and (iii) holds because F → 1 in the limit |x| → ∞ (`fdr_passes_count_on_ray`).

**Result.**

1. For every round, still clock N and ruler B of G3: general relativity's conservation holds on the region r > r₀, 0 < θ < π with T^μν = G^μν/κ, and with every source T that has G_μν = κ T_μν at every place of the region.
2. The statement G5 is false.
3. The statement G7 is false.
4. For the clock N = 1 − L/(2r) with the ruler 1/N: T^tt = G^tt/κ ≠ 0 at every place with r > L/2, 0 < θ < π.
5. For the continued form G8: G_μν = 0 at every place with 0 < r < L, 0 < θ < π; general relativity's conservation holds there with T = 0; and for every e the statement G9 is false.
6. For every G, m₁, m₂, s and every d > 0: the forces on the two halves add up to (−Kq, 0); the forces on body 1 add up to (Kq, 0); and all four add up to (0, 0).
7. For every G > 0, m₁ > 0, m₂ > 0, d > 0 and s ≠ 0: q < 1; the forces on the two halves, with the force on body 1 toward (d, 0), add up to (K(1 − q), 0); and K(1 − q) ≠ 0.
8. For every finite arrangement of bodies, each of its bodies as the one at p, and every ε ≠ 0:
   - ∇²F_d = 0 at every place off the bodies;
   - Δ_h √F_d = 0 at every place of every open set off the bodies on which F_d > 0 and ∇F_d ≠ 0;
   - |x|(1 − F_d) → Σₐ Lₐ in the limit |x| → ∞;
   - for every T and every g_hold, the conditions of G14 on the ray beyond T do not all hold for √F_d;
   - for every g_hold, the conditions of G14 everywhere do not all hold for √F_d;
   - for some T and some g_hold, the conditions of G14 on the ray beyond T hold for √F. ∎

**What it means.** General relativity's definition of conservation is incomplete, and it holds where the conservation laws are violated. Incomplete: it puts no condition on a round, still clock or ruler, and it does not give Einstein's equations. Violated: it holds for the one fixed number, where the amount of energy is too small at every place; it holds inside L for the continued form, where no ruler keeps the amount of energy; a force that waits for light changes the momentum, where the forces at one moment add up to zero; and the local form of its closed-surface test passes a clock for which the law of gravity with the amounts of energy each observer reads does not hold.
