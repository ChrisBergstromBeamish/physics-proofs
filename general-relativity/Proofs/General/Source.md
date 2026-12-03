# Physics proofs for `Source.lean`

> **These physics proofs are NOT load bearing.** The Lean proofs carry every result. A physics proof is the same derivation written the way a physicist would write it, so that people and AI assistants can follow the logic and the physics. Where a physics proof and its Lean proof differ, the Lean proof leads.

The Lean file: [lean-proofs/general-relativity/Proofs/General/Source.lean](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean)

One section per Lean proof, under the Lean proof's own name. Some proof names use an older word for the amount of energy.

---

## `complete_amount`

Lean proof: [line 112](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L112)

**What it proves.** For any finite set of entries of every form, each with any value in A's units, and any division of the entries among pieces in which the shares of each entry add up to one: the amounts of the pieces add up to the complete amount 𝓜 = (1/C²) Σₑ E(e); so the total does not depend on the division; and the assignment of each entry to exactly one piece is an instance.

**Symbols.**
- s: a finite set of entries e of any type: the rest energy of each body, the energy of motion of each, every potential energy of every grouping of bodies, every form of energy.
- E(e): the energy of the entry e in A's units, A being the observer at infinite distance. Any real number: a potential energy may be negative.
- C: the speed of light; the statement holds for every real C.
- t: a finite set of pieces j of any type (for the documents, the insides of closed surfaces that divide a region).
- σ(e, j): the share of the entry e in the piece j, any real number. σ′: another sharing.
- 𝓜 = `completeAmount C s E` = (Σₑ E(e))/C² ([line 112](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L112)): the complete amount (axiom A3, item 1: every form of energy entered in A's units, 𝓜 = E/C²).
- 𝓜_j(σ) = `pieceAmount C s E σ j` = (Σₑ σ(e, j) E(e))/C² ([line 112](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L112)): the amount of the piece j.
- π: an assignment of each entry to a piece; its shares are σ_π(e, j) = 1 if π(e) = j, else 0.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | Σ_(j∈t) σ(e, j) = 1 for every e in s: each entry added in once | hypothesis `hσ` |
| G2 | Σ_(j∈t) σ′(e, j) = 1 for every e in s | hypothesis `hσ'` |
| G3 | For the third part: π(e) is in t for every e in s | the hypothesis of the third part |

s, E, C, t, σ, σ′ and π are any.

**Derivation.**

*Part 1: the pieces add up to the complete amount (`pieces_add_up`, [line 112](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L112)).*

1. A sum of quotients by C² is the quotient of the sum, and finite sums can be exchanged: &nbsp; Σⱼ 𝓜_j(σ) = (Σⱼ Σₑ σ(e, j) E(e))/C² = (Σₑ E(e) Σⱼ σ(e, j))/C².
2. G1: &nbsp; Σⱼ 𝓜_j(σ) = (Σₑ E(e))/C² = 𝓜.

*Part 2: the total does not depend on the division.*

3. Steps 1 and 2 with σ′ (G2): Σⱼ 𝓜_j(σ′) = 𝓜. So &nbsp; Σⱼ 𝓜_j(σ) = Σⱼ 𝓜_j(σ′).

*Part 3: each entry in exactly one piece.*

4. For every e in s, the shares σ_π(e, j) over j in t are 1 at j = π(e), which is in t (G3), and 0 elsewhere: &nbsp; Σ_(j∈t) σ_π(e, j) = 1.
5. Steps 1 and 2 with σ_π: &nbsp; Σⱼ 𝓜_j(σ_π) = 𝓜.

**Result.**

- Σ_(j∈t) 𝓜_j(σ) = 𝓜;
- Σ_(j∈t) 𝓜_j(σ) = Σ_(j∈t) 𝓜_j(σ′);
- for every assignment π of the entries to pieces of t: Σ_(j∈t) 𝓜_j(σ_π) = 𝓜. ∎

**What it means.** The complete amount of energy is the sum of every entry, each added in once, and every division of the entries among pieces, such as the insides of closed surfaces, gives the same total. It places no entry: it holds for every sharing, so it holds wherever the rest-energy equivalent of a potential energy sits.

---

## `complete_amount_measure`

Lean proof: [line 146](https://github.com/ChrisBergstromBeamish/lean-proofs/blob/main/general-relativity/Proofs/General/Source.lean#L146)

**What it proves.** For an arbitrary distribution of energy, given as a signed measure on any space of entries, and every countable division of the entries into measurable pieces that do not overlap and cover them: the amounts of the pieces add up to the complete amount, and every two such divisions give the same total.

**Symbols.**
- α: any measurable space of entries (it need not be the space of places).
- E: a signed measure on α: E(X) is the energy, in A's units, of the entries in the measurable set X. Point amounts, densities, every potential energy and mixtures of them are signed measures; negative values are allowed. A signed measure adds every part in once (axiom A3, item 1, for a continuum of entries).
- C: the speed of light; the statement holds for every real C.
- A_i, for i in a countable set ι: the pieces of a division. B_j, for j in a countable set κ: the pieces of another division.
- Σᵢ E(A_i)/C² = E(α)/C² (`HasSum`): the series of the pieces' amounts converges, in every order, to the complete amount E(α)/C². ∑′: the sum of such a series.

**Given.**

| | Statement | In the Lean |
|---|---|---|
| G1 | ι is countable | `[Countable ι]` |
| G2 | Every A_i is measurable | hypothesis `hA` |
| G3 | A_i and A_k do not overlap for i ≠ k | hypothesis `hd` |
| G4 | ⋃ᵢ A_i = α: the pieces cover the entries | hypothesis `hU` |
| G5 | For the second part: κ is countable, every B_j is measurable, B_j and B_l do not overlap for j ≠ l, and ⋃ⱼ B_j = α | the hypotheses of the second part |

α, E and C are any.

**Derivation.**

1. A signed measure is countably additive over measurable sets that do not overlap (`hasSum_of_disjoint_iUnion`; G1, G2, G3): &nbsp; Σᵢ E(A_i) = E(⋃ᵢ A_i), the series converging in every order.
2. G4: &nbsp; Σᵢ E(A_i) = E(α).
3. Divide every term by C²: &nbsp; Σᵢ E(A_i)/C² = E(α)/C².
4. Steps 1 to 3 for the division B (G5): &nbsp; Σⱼ E(B_j)/C² = E(α)/C².
5. A convergent series has one sum: &nbsp; ∑′ᵢ E(A_i)/C² = E(α)/C² = ∑′ⱼ E(B_j)/C².

**Result.** Σᵢ E(A_i)/C² converges to E(α)/C²; and for every countable division B of the same kind, ∑′ᵢ E(A_i)/C² = ∑′ⱼ E(B_j)/C². ∎

**What it means.** For an arbitrary distribution of energy, point amounts, densities, every potential energy and any mixture of them, every way of cutting the entries into countably many pieces gives the same complete amount. It places nothing: no entry is given a place, and the division is any division.
