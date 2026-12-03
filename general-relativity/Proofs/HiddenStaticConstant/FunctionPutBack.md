# Physics proofs for `FunctionPutBack.lean`

This page explained Lean results that hold only for a specific case: the chosen clock √(1 − L/r) and the law of gravity around a centre, on the region r > L named by L (there is no difference between inside and outside L). Every proof here must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."), so the page has moved.

| Old result | Why it is not general | The general proof |
|---|---|---|
| `hasDerivAt_fdrClock` | The chosen clock √(1 − L/r); the region r > L | Every clock along any path out to infinite distance, f = exp(−I) with I the integral of f · dr: [`clock_eq_exp_neg_fdr_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L69); the clock rate at every place for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `tendsto_fdrClock` | The chosen clock √(1 − L/r) | Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `function_clock` | The law of gravity around a centre; the region r > L | [`clock_eq_exp_neg_fdr_integral`](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/AnyClock.lean#L69); the clock rate at every place for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Clock.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Clock.lean) |
| `function_counted_force_is_newton` | The law of gravity around a centre; the region r > L | The holding force in A's units with the law of gravity each observer writes, for N bodies of arbitrary shape: Lean proof to come: [Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean) |

The links on this page will be fixed for good in an audit after all the pages are built.
