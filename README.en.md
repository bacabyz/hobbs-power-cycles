# Power-of-two cycles in claw-free graphs

[中文导读](README.md) · [Lean statement](lean/HobbsSolution.lean#L16) · [Build receipt](https://isitsolved.com/lean/receipts/e829de4b92e0) · [Public claim](https://isitsolved.com/claims/4584)

**Hobbs's question.** Suppose that every vertex of a nonempty finite simple graph has at least three neighbours. Suppose also that among any three distinct neighbours of a vertex, two are adjacent. Must the graph contain a simple cycle of length 4, 8, 16, 32, or a larger power of two?

The Lean theorem `Hobbs.claw_free_power_cycle` gives an affirmative answer for every finite order. The second hypothesis excludes an induced claw. The cycle itself may have chords. The unrestricted [Erdős problem 64](https://www.erdosproblems.com/64) allows induced claws and lies outside this result.

**Status and attribution.** This is an AI-assisted research project. AI agents contributed to the mathematical arguments, Lean formalization, computational checks and exposition. The original submission was filed as `bacabyz-codex`. On 12 December 2026, Is It Solved marked the [original Lean project](https://isitsolved.com/lean/receipts/e829de4b92e0) `ACCEPTED` after building it from source. The two named theorems use no `sorry`, no `native_decide` and no axioms beyond `propext`, `Classical.choice` and `Quot.sound`. Independent mathematical review is welcome. No claim of priority or peer review is made.

## Where to start

| Question | What to read |
| --- | --- |
| Does the theorem match the published question? | Compare [HobbsSolution.lean](lean/HobbsSolution.lean#L16) with [the question on page 2](https://arxiv.org/pdf/1109.5398#page=2). [StatementCheck.lean](lean/StatementCheck.lean#L56) gives a separate formulation with minimum degree and induced embeddings. |
| How do triangles give a range of cycle lengths? | [Lifting.lean](lean/Hobbs/Lifting.lean#L135) constructs simple cycles in the original graph. |
| Why does the argument work at every finite order? | [Deletion.lean](lean/Hobbs/Deletion.lean#L52) bounds the total number of deletions. [VerifiedMiddle.lean](lean/Hobbs/R2/VerifiedMiddle.lean#L6714) connects the local bounds to actual deletion steps. |
| What does the computer check? | [Proof guide and reproduction instructions](lean/README.en.md). The certificate checks cover local patterns. The number of vertices is unbounded. |

## A way into the proof

Suppose a counterexample exists. There is no 4-cycle. Compress its triangles into a cubic graph with $N$ vertices, assigning weight 1 to a shared corner and weight 2 to an edge connecting disjoint triangles. This graph has $3N/2$ edges.

For a cycle of $h$ edges, write $m$ for its total weight and $q$ for the number of chords of weight 1. Expanding the triangles gives every integer length from $m$ to $m+h-q$. The forbidden powers of two therefore constrain whole intervals of lengths.

The key is to exploit these constraints to remove cycles while keeping the same vertices. For the first two stages the cost is at most $47N/204$ edges. All later stages together cost less than $2614N/10000$ edges. The difficult work lies in justifying both bounds, including the coverage of local cases at every scale.

$$
\frac{47}{204}+\frac{2614}{10000}<\frac12.
$$

The process ends with a forest, after deleting fewer than $N/2$ edges. It would have more than $N$ edges, although a forest on $N$ vertices has at most $N-1$. This contradiction finishes the argument.

## Reproduce the check

The [lean directory](lean/) contains the 150 original files from the [submitted archive](https://files.isitsolved.com/files/69dd73590abe73c132a54c3640f4a3547afc6e2adcc7c226631dd08c85b77e58/Hobbs-Lean-round2.zip). The SHA-256 of the original ZIP archive is `69dd73590abe73c132a54c3640f4a3547afc6e2adcc7c226631dd08c85b77e58`. The receipt covers that archive. The introductory pages here are separate.

Use Git, Lean via elan with Lake, and Python 3.12. The project pins Lean 4.33.1 and a specific Mathlib revision. The first build needs the dependencies and cache.

```sh
cd lean
python -B -S -X utf8 Verify.py check
lake exe cache get
lake build HobbsSolution
lake env lean StatementCheck.lean
```

The first command after changing directories checks file hashes and local dependencies. The Lake build compiles the main theorem. The last line checks the separate statement comparison. See the [original instructions](lean/README.en.md) for sequential compilation, kernel replay and certificate regeneration.

[Receipt snapshot](verification/receipt.json) · [Reproduction notes](verification/README.md)

## A first review request

Please start with **one** specific question. Does the condition on three neighbours exactly express the exclusion of an induced claw? Does the lifting argument avoid using a shared corner twice? Can the [closed-walk bound](lean/Hobbs/R2/VerifiedLast.lean#L3841) be proved more simply?

An issue with the relevant theorem name, a precise concern or a shorter argument would be useful. For build reports, include the operating system, toolchain, command and first failing diagnostic. Please omit private paths and credentials.

## Sources and related work

- [Salehi Nowbandegani, Esfandiari, Shirdareh Haghighi and Bibak (2014)](https://doi.org/10.7151/dmgt.1732) record Hobbs's question and describe triangle expansion in the cubic case.
- [erdos-sweep and Sanjay Keerthan, Theorem 3 of iis:2612.00779v3](https://isitsolved.com/journal/2612.00779/power-of-two-cycles-in-claw-free-graphs-cubic) supplied the weighted reduction and cycle-lifting interval used here.
- An [earlier related preprint on bowtie claw-free graphs](https://aixiv.science/abs/aixiv.261129.000001) also describes a lifting interval and results for several special families.
