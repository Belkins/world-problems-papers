# Lean proof: the functions with linearly dependent time-frequency shifts form a subspace closed under conjugation

- A machine-checked proof in Lean 4 for the paper in [`05-hrt-dependent-shifts`](../05-hrt-dependent-shifts/)
- Dated 28 December 2026, checked with Lean 4.36.0
- Published here first. It is not on Zenodo.
- License of this page: CC BY 4.0. The files in the archive are under other terms, as its README.txt says: all files of the archive, under the Apache License 2.0, whose text is in the file LICENSE

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `lean_proof_hrt_dependent_shifts.zip` | 124,328 | `3c1ebd6eb39ddea38b67549a9ef7718ded059da560e7b1ec3e09cb7bd5d1f4bc` |

The archive holds the 21 files of the proof's folder.

## Description

<p>A Lean 4 file, checked by the Lean kernel, proves for the space L^2(R) of complex-valued functions on the real line: the functions that have a finite linearly dependent set of time-frequency shifts at pairwise distinct points, together with 0, are closed under addition and under multiplication by complex numbers; with a function, also its complex conjugate, its real part and its imaginary part belong to this set; and if the set contains a nonzero function, it contains a nonzero real-valued one. The file imports Mathlib only and has no sorry, no native_decide and no new axiom.</p>

<p>It belongs to the paper "Dependent time-frequency shifts: real-valued windows, and four-point examples on a certified square of parameters" (version 3). The three statements are parts (1) and (3) of its Theorem 2.6 and the existence part of its Corollary 2.7. Faulhuber and Oussa (arXiv:2612.35457) reached the same principle independently, as the paper says.</p>

<p>What it does not prove: that a nonzero function with dependent shifts exists. Such functions were found by other authors, and in the Lean statement this is only a hypothesis. Also not proved: the bounds of the paper on the number of shifts, that the set is dense and not closed, its invariance under shifts and metaplectic operators (part (2) of the theorem), and the other parts of the paper. The proof follows the paper, with a simpler finite set in the counting step, whose size is not estimated.</p>

<p>How it was checked: Claude Opus 5.6 wrote the file. A fresh session of the same model ran Lean again, compared the statements with the paper, and made eight altered copies; Lean rejects all eight. Four of them stop on a missing hypothesis, which alone is weak evidence, so that session also proved in Lean that their statements are false; these lemmas are in the archive, together with lemmas showing that the set does not depend on the normalisation of the shift and that the conjugate of the set is the set itself. A session of Claude Fable 5.2 directed the work, read the definitions against the paper and ran the checks on the files of the archive. The check was not repeated with a second proof checker.</p>

<p>This proof was produced with AI models of Anthropic (Claude Opus 5.6 and Claude Fable 5.2). No specialist has read the Lean file.</p>
