# Lean proof: the descent polynomial of the skew shape (15,8)/(6), from the tableaux to a non-real zero

- A machine-checked proof in Lean 4 for the paper in [`07-skew-descent`](../07-skew-descent/); a corrected version of that paper is in [`07-skew-descent-corrected`](../07-skew-descent-corrected/)
- Dated 28 December 2026, checked with Lean 4.36.0
- Published here first. It is not on Zenodo.
- The description on this page was changed on 30 December 2026: the description now says that the shape, the polynomial and a Lean file for the coefficients and the negative value were public in the GitHub repository FlareZ123/sniper on 15 December 2026, one day before version 1 of the paper. The archive is unchanged.
- License of this page: CC BY 4.0. The files in the archive are under other terms, as its README.txt says: all files of the archive, under the Apache License 2.0, whose text is in the file LICENSE

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `lean_proof_skew_descent.zip` | 131,006 | `d7b43f9080dce7c5cda13e6dda795448c95c34cce9a9363d0fcf07bfdceeb5c9` |

The archive holds the 20 files of the proof's folder.

## Description

<p>A Lean 4 file, checked by the Lean kernel, proves from the definition on that the descent polynomial of the skew shape (15,8)/(6) is 56t + 1008t^2 + 4704t^3 + 8820t^4 + 7056t^5 + 2352t^6 + 288t^7 + 9t^8, that the shape has 24293 standard tableaux, and that this polynomial has a zero that is not real. The file imports Mathlib only and has no sorry, no native_decide and no new axiom.</p>

<p>It belongs to the paper "A 17-cell skew shape with a non-real-rooted descent polynomial, and exact tests of eight real-rootedness conjectures and questions" (version 3). The archive of the paper holds an older Lean file which proves that the polynomial does not split over the real numbers and takes from the paper that it is the descent polynomial of the shape. The new file closes that gap: the polynomial is defined from the standard tableaux inside Lean. It also proves a general recursion for the sum of x^des over the linear extensions of any finite labelled poset. The shape, the polynomial and a Lean file for the coefficients and the negative value were public in the GitHub repository FlareZ123/sniper on 15 December 2026, one day before version 1 of the paper; we found this on 30 December 2026.</p>

<p>What it does not prove: that 17 cells is the smallest size and that the shape is unique at that size; that there are exactly five real zeros (Lean has: at least one zero is not real); the form with binomials that the paper prints; the other results and tests of the paper.</p>

<p>How it was checked: Claude Opus 5.6 wrote the file. A fresh session of the same model compared the definitions with the paper, ran Lean again, counted the tableaux with a program of its own that uses no recursion, and made seven altered copies (a wrong coefficient, a wrong count, the column conditions left out, the mirror convention for descents, a dropped hypothesis, a changed table entry); Lean rejects all seven. A session of Claude Fable 5.2 directed the work, read the definitions against the paper and ran the check on the files of the archive. The check was not repeated with a second proof checker.</p>

<p>This proof was produced with AI models of Anthropic (Claude Opus 5.6 and Claude Fable 5.2; one section is copied from the older Lean file, written by Claude Opus 5.5). No specialist has read the Lean file.</p>
