# Physics proofs

**DOI (all versions):** [10.5281/zenodo.24789760](https://doi.org/10.5281/zenodo.24789760) · **v1.0.0:** [10.5281/zenodo.24789761](https://doi.org/10.5281/zenodo.24789761)

One physics proof for each Lean proof, one folder for each project.

A physics proof is the derivation behind a Lean proof, written the way a physicist would write it: what is given, the steps, the result. It is bare bones on purpose.

**A physics proof is NOT load bearing.** The Lean proof carries the result, because a computer has checked it. The physics proof is there so that people and AI assistants can follow the logic and the physics. Where the two differ, the Lean proof leads.

| Project | Folder | The Lean proofs |
|---|---|---|
| General relativity | [general-relativity](general-relativity) | [lean-proofs/general-relativity](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity) |


## The requirements of the proofs

Every result here is carried by mathematics in the general sense, and so is every step that leads to it: it holds for every clock, every metric, every arrangement of bodies, every two places, not for one chosen case. A particular case is never proved on its own; it is an instance of a general result. Worked examples carry nothing, are reported to the author first, and are expected only once the theory is complete. There is no difference between inside and outside L. The full text, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](REQUIREMENTS.md).

## How the folders match

The folders here are the folders of the repository [lean-proofs](https://github.com/ChrisBergstromBeamish/lean-proofs). A Lean file and its physics proofs have the same path. Only the repository and the ending differ:

```
lean-proofs/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.lean
physics-proofs/general-relativity/Proofs/HiddenStaticConstant/CountFromConservation.md
```

Inside a file there is one section for each Lean proof, under the Lean proof's own name, with a link to its line.

## The form of a physics proof

1. What it proves, in one or two sentences.
2. The symbols.
3. What is given, each line with its name in the Lean.
4. The derivation, in numbered steps.
5. The result.
6. What it means.

Licence: CC BY 4.0. Author: Chris Bergstrom.
