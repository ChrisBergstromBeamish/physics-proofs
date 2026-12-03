# Physics proofs

**DOI (all versions):** [10.5281/zenodo.24789760](https://doi.org/10.5281/zenodo.24789760) · **v1.0.0:** [10.5281/zenodo.24789761](https://doi.org/10.5281/zenodo.24789761)

One physics proof for each Lean proof, one folder for each project.

A physics proof is the derivation behind a Lean proof, written the way a physicist would write it: what is given, the steps, the result. It is bare bones on purpose.

**A physics proof is NOT load bearing.** The Lean proof carries the result, because a computer has checked it. The physics proof is there so that people and AI assistants can follow the logic and the physics. Where the two differ, the Lean proof leads.

| Project | Folder | The Lean proofs |
|---|---|---|
| General relativity | [general-relativity](general-relativity) | [lean-proofs/general-relativity](https://github.com/ChrisBergstromBeamish/lean-proofs/tree/main/general-relativity) |

Every Lean proof must be general (the author, 3 December 2026: "Every lean proof must prove that it is general."). A page that explained Lean results holding only for a specific case has moved: it keeps its address and holds a table that links every old result to its general proof, or to the general proof to come. The state of every page, GENERAL or MOVED, is in the table of [general-relativity](general-relativity).


## The requirements of the proofs

Every result here is carried by mathematics in the general sense, and so is every step that leads to it: it holds for every clock, every metric, N bodies in any arrangement, any places, not for a chosen case. A particular case is never proved on its own; it is an instance of a general result. Worked examples carry nothing, are reported to the author first, and are expected only once the theory is complete. A statement that X does not imply Y is proved by a general counterexample, a whole class on which X holds and Y fails; one toy calculation may illustrate it, marked in so many words as not load bearing and not required for the proof. There is no difference between inside and outside L. THE NUMBER TEST (the author, 3 December 2026): "We CANNOT use a number. If we are using a number, then the work is not in the general sense." A statement or a step that uses a number is not general: one body, two bodies, one clock, one place, a power n = 1, a value such as r = 12L/7, the measured values of a chosen object. Write N bodies, N places, N clocks, every n, every r. One is allowed where it represents N point masses as one point mass (the author, 3 December 2026); a conversion to one observer's units stays as written. What passes the number test, and what never does (the author, 3 December 2026). It passes: a conversion to one observer's units; one point mass that represents N point masses; a number the mathematics produces (the 2 in L = 2G𝓜/C², an exponent, a factor ½); the number of continuous derivatives a statement needs; one time coordinate and three distance coordinates, a specific case the author allows ("we can have only one time coordinate and three distance coordinates"; Dimensions_Sketch.html shows the results for any number of distance coordinates); a number inside a transitive argument, "if and only iff it is required for the transitive argument", with the transitive argument made explicit and obvious; a specific case "if, and only if it shows that a specific use case that is commonly referenced in textbooks is invalid and names the general case that must be solved instead AND points to the general case"; labels (section numbers, dates, line numbers, names such as O1 and G3). It never passes: an approximation. "First order" and "second order" imply approximations; they are replaced by the general calculation, and flagged as probably an unnecessary argument about a specific case. The full text, with the ten questions every proof and every step has to pass: [REQUIREMENTS.md](REQUIREMENTS.md).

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
