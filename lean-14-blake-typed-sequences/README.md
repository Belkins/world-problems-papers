# A later Lean proof of Blake's conjecture on typed sequences over the quaternion group, and a theorem on roots of unity

- A machine-checked proof in Lean 4 for the paper in [`14-blake-typed-sequences`](../14-blake-typed-sequences/); a corrected version of that paper is in [`14-blake-typed-sequences-corrected`](../14-blake-typed-sequences-corrected/)
- Dated 28 December 2026, checked with Lean 4.36.0
- Published here first. It is not on Zenodo.
- The archive was changed on 30 December 2026: README.txt and the description below now say that this is not the first formal proof of Blake's conjecture, name two proofs that were public before it and a paper that extends one of them, and carry the new title of the paper and of this page; in README.txt one sentence on how the proof works was added and three places were reworded; nothing else in the archive changed. No Lean file changed.
- License of this page: CC BY 4.0. The files in the archive are under other terms, as its README.txt says: all files of the archive, under the Apache License 2.0, whose text is in the file LICENSE

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `lean_proof_blake_typed_sequences.zip` | 105,916 | `4d78bb2c134025e67784002130b0ae42b32c1455cb7ec37286d37b3c7d5a4a54` |

The archive holds the 18 files of the proof's folder.

## Description

<p>A Lean 4 file, checked by the Lean kernel, gives a later formal proof of Blake's conjecture on typed sequences. It is not the first: Lean proofs were made public on GitHub on 27 November 2026 (the-omega-institute/trureturing, issue 34685) and on 29 November 2026 (Hemant Kumar, Heman10x-NGU/solved-conjectures-H). The conjecture says that no sequence of length M &gt;= 2 over the quaternion group Q8 = {1, -1, i, -i, j, -j, k, -k} has type i, -i, j, -j, k or -k (Conjecture 5.2 of S. Blake, arXiv:2611.19627). It also proves a theorem on roots of unity that contains the case of fourth roots, and that we did not find in the earlier proofs for K &gt;= 8: for K = 2^k with k &gt;= 2 and w a primitive K-th root of unity, no sequence of length M &gt;= 2 over the K-th roots of unity has type w. The file imports Mathlib only and has no sorry, no native_decide and no new axiom.</p>

<p>It belongs to the paper "Typed sequences over roots of unity, and a later proof of Blake's conjecture over the quaternion group" (first version: "A proof of Blake's conjecture on typed sequences over the quaternion group"); the two statements are its Theorem 1 and Corollary 2.</p>

<p>What it does not prove: Theorem 3 of the paper (the bound for roots of unity of smaller order), its Remark 4 and the counts of its computer searches. For even M the Lean proof does not follow the argument of the paper with prime ideals; it uses polynomials over the field with two elements, as the proof of 27 November 2026 does in another way. So Lean confirms the theorem, not that part of the paper's proof.</p>

<p>How it was checked: Claude Opus 5.6 wrote the file. A fresh session of the same model compared the statements with the paper and with Blake's definition, ran Lean again, listed all short sequences with a program of its own in exact arithmetic, and made altered copies whose statements are false (k &gt;= 1, M &gt;= 1, the type -1 allowed, a weaker type condition, a ninth element in Q8); Lean rejects every one. It also wrote both theorems in the wording of the paper, and these are in the file. A session of Claude Fable 5.2 directed the work, read the definitions against the paper and ran the check on the files of the archive. The check was not repeated with a second proof checker.</p>

<p>This proof was produced with AI models of Anthropic (Claude Opus 5.6 and Claude Fable 5.2). No specialist has read the Lean file.</p>
