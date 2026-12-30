# Six unit balls in space: the octahedron has the least second moment. With the exact minimum for d+3 and 2d balls in dimension d >= 3

- Version 1, dated 30 December 2026
- Published here first. It is not on Zenodo.
- License: CC BY 4.0
- In the archive, from other authors and under their own terms: data/agrell_database_rows.csv holds four columns of E. Agrell's Database of sphere packings (https://codes.se/packings/), read on 30 December 2026, under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `six_balls_second_moment.pdf` | 148,743 | `711e83388c1a29463b9974b6a7eb3acf01f4df11d5ee96d636214620c58981eb` |
| `work_package_six_balls_second_moment.zip` | 216,372 | `7c264390a0fc561e14676ae27184b79070947e26fc4aae53ac1c00d59e21918f` |

The archive holds the 31 files of the paper's package.

## Description

<p>Six unit balls in space: the octahedron has the least second moment. With the exact minimum for d+3 and 2d balls in dimension d &gt;= 3<br>
Vlad Podoliako, 30 December 2026</p>

<p>Let M be half the sum of the squared distances of the centres of n unit balls with disjoint interiors in d-dimensional space from their centroid. This paper proves that six unit balls in space have M at least 6, and that only the regular octahedron attains it. The proof is short and by hand, and it gives more: M is at least n-1+2(n-1-d)/(n-2) for all n &gt;= 3, n &gt;= d+1, with the complete list of equality cases. So the minimum is d+1+2/d for d+2 balls and 2d for 2d balls in every dimension d &gt;= 2; for d = 2, four disks, this was known, and the value for d+2 balls in every dimension is not new either: B. Stone posted it with a proof on GitHub on 29 December 2026, one day before this paper (repository blakestone-x/math, commit 8d42794636fc), and it was found here only in a search repeated before publication. A second theorem gives the exact minimum for n = d+3 balls, d &gt;= 3: it is n-1+6/n for n = 6 to 11 and n-1+4(n^2-2n-1)/(n(n-3)^2) from n = 12 on. Prior work: Sloane, Hardin, Duff and Conway (Discrete Comput. Geom. 14, 1995) printed the value for six balls as conjectured and had no optimality proof above four balls; Ayala Hoffmann and Vilaxa (arXiv:2612.45060) proved five balls, which also follows here without a computer search. In the plane, Graham and Sloane (Discrete Comput. Geom. 5, 1990) settled four and five disks; the four-disk case, with all its optimal rhombi, is theirs. For the largest distance from the centre of a containing ball in place of the mean square, the corresponding results are due to Rankin, Davenport and Hajos, and W. Kuperberg (arXiv:math/0112290). Searches on 30 December 2026 found no earlier proof for six balls in space, for 2d balls with d &gt;= 4, or for d+3 balls with d &gt;= 3; such a search can miss things: the first round missed the paper of Graham and Sloane and the manuscript of Stone. Seven balls in space stay open: the method gives only 7.2, far below the best known value of about 8.342.</p>

<p>The archive holds the paper with full proofs, a Lean 4 file, the programs and their stored outputs, and a README with commands and run times. Checked in Lean (Mathlib, standard axioms only): the general bound, the bound 6 for six balls, that the octahedron attains it, and that equality forces each pair to be at distance 2 or antipodal about the centroid. On paper only: the last step to the uniqueness of the octahedron, attainment in general dimension, and the theorem on d+3 balls, whose polynomial identities are proved by a program in exact algebra.</p>

<p>The work was produced with AI models of Anthropic. The author asked for new, checkable results and decides what is published; the author is not a specialist in this field and takes responsibility for the content. A session of Claude Fable 5.2 directed the work and read the working text of the proofs by hand. The proofs, the Lean file, the programs and the text were made by Claude Opus 5.6, and a fresh session read the work cold, with programs of its own, and tried to break it; it refuted no claim. On 30 December 2026 another fresh session of Claude Opus 5.6, again not a different model, read the finished paper claim by claim; it confirmed the mathematics and found that Graham and Sloane had not been cited, with four minor points. All were corrected by a further session of Claude Opus 5.6, and one more session of Claude Opus 5.6 read the correction of the major point again and found that it holds; the minor corrections were read by nobody else. Before publication further sessions of Claude Opus 5.6 repeated the searches, and one found the manuscript of Stone; the directing session read its theorem, not its proof, took d+2 balls out of the subtitle and added the credit, and nobody else has read these last changes. No specialist has read the proofs.</p>
