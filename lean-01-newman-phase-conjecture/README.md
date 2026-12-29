# Lean proof for the Newman phase conjecture: the limit holds exactly when the end values agree, and the printed form fails

- A machine-checked proof in Lean 4 for the paper in [`01-newman-phase-conjecture`](../01-newman-phase-conjecture/)
- Dated 28 December 2026, checked with Lean 4.36.0
- Published here first. It is not on Zenodo.
- The archive was changed on 29 December 2026: in README.md the table row of the theorem printed_factor now says that the profile is continuous on the interval, a hypothesis that it left out, and that the value of the profile it speaks of is a value on the interval; README.txt records the correction, the reader who found the gap and the run of the check on the corrected files; nothing else in the archive changed. No Lean file changed.
- License of this page: CC BY 4.0. The files in the archive are under other terms, as its README.txt says: all files of the archive, under the Apache License 2.0, whose text is in the file LICENSE

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `lean_proof_newman_phase_conjecture.zip` | 27,837 | `d16a48724dcd7db6e2949c160db991fab8a8ba943bc2fa3a5b687d09148729b3` |

The archive holds the 9 files of the proof's folder.

## Description

<p>A Lean 4 file, checked by the Lean kernel, proves the main part of the paper on the Newman phase conjecture of S. Mohan (arXiv:2509.11278). With the factor 1/sqrt(N) and a non-negative, twice continuously differentiable profile, the error tends to 0 along even N if and only if the two end values of the profile agree. With the factor 1/N, as the conjecture is printed, the limit fails for every continuous non-negative profile that is not zero. With the factor 1/sqrt(N), for non-negative, twice continuously differentiable profiles whose two end values agree, the file also proves that the error tends to 0 with a second phase along even N and with another phase along odd N. It also proves the bound behind the limit. It imports Mathlib only and has no sorry, no native_decide and no axiom of its own. It declares 16 theorems; the check prints the axioms of 14 of them, which are only the three standard ones, and the other two are used in the proofs of listed theorems.</p>

<p>It belongs to the paper "The Newman phase conjecture: what is true, how fast, and where it fails" (version 3).</p>

<p>What it does not prove: the rates, the exact limit of the error when the end values differ, the description of all phases that work, the uniqueness under a faster rate, density in L^p, and the results of Section 8 of version 3. The "a.e." of the printed conjecture is dropped; a version for almost every point is not treated in Lean. For two statements the Lean file takes a shorter way than the paper.</p>

<p>How it was checked: Claude Opus 5.6 wrote the file on 23 December 2026. A fresh session of the same model compared the definitions and the statements with the text of the conjecture and found no error in them. The check script makes three broken copies (a false statement, a proof replaced by sorry, an own axiom), and the check refuses all three: Lean rejects the false statement, and the search of the script stops the other two before Lean runs. A session of Claude Fable 5.2 ran that check again on the files of the archive on 28 December 2026. A fresh reader of the release on Claude Opus 5.6 then compared this text with the Lean file and found a wrong count of theorems and a condition missing in one sentence; both are corrected here. Another fresh reader found that one row of the table in README.md left out a hypothesis of its theorem, that the profile is continuous on the interval. The first archive of this folder went out with that row on 29 December 2026; the row is corrected in the archive here, and a session of Claude Fable 5.2 ran the check once more on the corrected files on 29 December 2026. The check was not repeated with a second proof checker.</p>

<p>This proof was produced with AI models of Anthropic (Claude Opus 5.6 and Claude Fable 5.2). No specialist has read the Lean file.</p>
