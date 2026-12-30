# The h\*-polynomials of parking function polytopes have only real zeros in every dimension

- Version 1, dated 30 December 2026
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `parking_real_zeros.pdf` | 218,190 | `6d119678b59d57089d4cd73ef448a749171d5e19c5fbfca211c964f26ea4c4c9` |
| `work_package_parking_real_zeros.zip` | 779,244 | `1f70c78c8de03e930d40f98f52bb2330abff98c7c3542156fb9618b84ec277ad` |

The archive holds the 71 files of the paper's package.

## Description

<p>The h*-polynomials of parking function polytopes have only real zeros in every dimension<br>
Vlad Podoliako, 30 December 2026</p>

<p>For a vector b of n positive integers, the parking function polytope X_n(b) is the convex hull of all b-parking functions. This paper proves that its h*-polynomial has only real zeros, for every n and every b, as the author conjectured in a paper of 7 December 2026 (doi:10.5281/zenodo.24944967). For n &gt;= 4 the zeros are simple and strictly interlaced by the zeros of the Eulerian polynomial A_n, also for all dilates. The proof is computer-assisted. Known before were: dimensions 3 to 13 (from a theorem of Schubr on magic positivity), 14 to 17 (a note of the author, doi:10.5281/zenodo.25540745, which also reduced the question to one inequality), all but finitely many b in each dimension (a theorem of Nill), and, in every dimension, two special families of vectors: (a,b,...,b,c) (Hill, Luo, Trinh and Vindas-Melendez; Schubr; Correia), and a family with first entry at least 2 for which the polytope is a unit cube plus a sum of simplices, a case of a theorem of Thawinrak (arXiv:2612.13314, Theorem 1; the paper says which vectors these are). Searches of arXiv, Zenodo and aiXiv on 30 December 2026, repeated before publication and widened to GitHub and to the index of the site worldresearchstate.com, found no proof for all b in dimensions n &gt;= 18; such searches can miss things. The repeated search added four texts, which the paper now cites: an issue of 10 October 2026 in a public collection of open problems, which records the question of real zeros; a draft of 20 September 2026 and a text of 25 November 2026 on magic positivity in dimensions 3 to 10; and a counterexample to magic positivity in dimension 64. The preprint arXiv:2612.20745, which the first search had returned too, is now cited as well. Whether the polynomials of two different vectors interlace each other is another question, which this paper does not touch.</p>

<p>On paper the Ehrhart coefficients are written with the Todd class of a toric variety as a sum over chains of sets and bounded uniformly in b. What remains are finite computations in integers with upward rounding, rationals and ball arithmetic: dimensions 4 to 9 coefficient by coefficient, a table for 10 &lt;= n &lt;= 100, and one bound for all n &gt;= 101. The inequality needs a bound below 1; the largest value found is 0.998470, at n = 10. The archive holds the paper, the programs, their outputs, the programs of a second session that checked the proof, and a README with commands and run times.</p>

<p>The work was produced with AI models of Anthropic. The author asked for new, checkable results and decides what is published; the author is not a specialist in this field and takes responsibility for the content. A session of Claude Fable 5.2 directed the work, read the working text of the proof by hand and tested it with programs of its own. The proof, the programs and the text were made by Claude Opus 5.6. A fresh session of an AI model of the same family read the proof cold and tried to break it with its own programs; it had six minor findings, which were answered after that reading. Then a fresh session of Claude Opus 5.6, the same model that wrote the proof and the text, read the finished paper claim by claim and ran all programs again; it found no gap and had six minor findings, which were answered. No other session has read the corrections made after that reading, or the sentences on earlier work that the directing session added later, the last of them before publication after the repeated search. No specialist has read the proofs.</p>
