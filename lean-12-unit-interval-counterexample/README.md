# Lean proof: a unit interval order on 33 elements whose P-Eulerian polynomial has a non-real zero

- A machine-checked proof in Lean 4 for the paper in [`12-unit-interval-counterexample`](../12-unit-interval-counterexample/); a corrected version of that paper is in [`12-unit-interval-counterexample-corrected`](../12-unit-interval-counterexample-corrected/)
- Dated 28 December 2026, checked with Lean 4.36.0
- Published here first. It is not on Zenodo.
- The archive was changed on 29 December 2026: README.txt has a new note, NAMES OF OTHER FOLDERS IN THE FILES, which says where the two folders that comments of the Lean files name are found in this repository, and a line under its heading that names the day; nothing else in the archive changed. No Lean file changed.
- License of this page: CC BY 4.0. The files in the archive are under other terms, as its README.txt says: all files of the archive, under the Apache License 2.0, whose text is in the file LICENSE

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `lean_proof_unit_interval_counterexample.zip` | 245,729 | `cc667a99de54a1d67f6a0a85b161dc94fa4efe06fefb6b3704d56fb7e491d7d4` |

The archive holds the 25 files of the proof's folder.

## Description

<p>A Lean 4 file, checked by the Lean kernel, proves the whole chain behind the counterexample of the paper. The order P on 33 elements given by the vector of Theorem 1 is a unit interval order labelled by left end points. The sum of t^des(w) over its linear extensions is the printed polynomial of degree 27, with all 28 coefficients. P has 9,360,036,490,729,881,600 linear extensions. And the polynomial has a complex zero that is not real. So the first question of the problem on unit interval orders in P. Alexandersson's catalog of open real-rootedness problems, whether this polynomial has only real zeros for every unit interval order, has a negative answer inside Lean. The file imports Mathlib only and has no sorry, no native_decide and no new axiom.</p>

<p>It belongs to the paper "A unit interval order whose P-Eulerian polynomial has non-real zeros" (version 3). The Lean file in the archive of that paper proves only that the printed polynomial has a non-real zero; that it is the polynomial of the order rested on programs. This file proves that step too.</p>

<p>What it does not prove: that the polynomial has exactly 25 real zeros and exactly two non-real ones (Lean has only: at least one zero is not real); the second question of the catalog, on combinations with an order that has one comparability less; any statement on orders with fewer than 33 elements; the width of the order; and the other parts of the paper.</p>

<p>How the proof works: a recursion for the sum over the linear extensions is evaluated at the single number 2^128, which determines the polynomial because every coefficient is at most 33!. The values come from a table of 5583 entries that a small program inside the file writes while Lean reads it. The program is not trusted: the kernel checks every entry.</p>

<p>How it was checked: Claude Opus 5.6 wrote the file. A fresh session of the same model ran Lean again, compared the definitions and all numbers with the paper, computed the polynomial again by two methods of its own, stated the final claim again in Lean without the definitions of the file, and made five altered copies; the writing session had made six. Lean rejects all eleven, and for seven of them the first error is a statement that Lean proves false. A session of Claude Fable 5.2 directed the work, compared the numbers with the source of the paper by a script of its own, read the definitions against the paper and ran the checks on the files of the archive. The check was not repeated with a second proof checker.</p>

<p>This proof was produced with AI models of Anthropic (Claude Opus 5.6 and Claude Fable 5.2; two copied parts come from earlier Lean files of the same project, written by Claude Opus 5.6 and Claude Opus 5.5). No specialist has read the Lean file.</p>
