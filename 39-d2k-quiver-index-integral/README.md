# The Schur index integrals of the D_2k quivers equal their Weyl sums: proof of an identity observed by Chen, Deb, Rastelli and Jiang

- Version 1, dated 30 December 2026, revised 1 January 2027
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `d2k_quiver_index_integral.pdf` | 231,533 | `5eeaaa0048544da802f99823db71605b371a1feca6b45002b540d4f83ee547fb` |
| `work_package_d2k_quiver_index_integral.zip` | 351,951 | `8c96ea052062afeea029b05ded4558883a8aa06f733f902594dc01c99ef52633` |

The archive holds the 52 files of the paper's package.

## Description

<p>For every k &gt;= 2 we prove that the Schur index integral of the D_2k quiver, a chain of gauge groups SO(4), USp(4), SO(8), USp(8), ..., USp(4k-4) that ends in two groups SO(2k), equals a sum over the weight lattice of D_2k, to all orders in q. The equality was found by others, in series expansions and without a proof: S. Chen, A. Deb and L. Rastelli (arXiv:2607.08813) observed it for D_4 and D_6, H. Jiang (arXiv:2612.41694, (4.22)) printed it for every D_2k with k &gt;= 2 after a check up to q^100 for ten quivers, and S. Chen and A. Deb (arXiv:2612.44830) checked it for D_4 to D_12. We found no earlier proof in searches of 30 December 2026; such searches can miss things. The proof turns the integral into a Pfaffian of size 2k and then into a sum of two determinants of Taylor coefficients of theta functions, and the Weyl sum is the same sum. From the determinants the paper also proves the closed form of the Weyl sum conjectured by Chen and Deb for D_2k, with highest modular weight exactly 2k^2. That closed form was proved before in a companion paper of the same author; the proof here is a second one. Together: the index integral of every D_2k quiver is a finite rational combination of eta quotients. Nothing is proved here for the quivers of type E7 and E8, and nothing is claimed about vertex algebras.</p>

<p>The archive holds the paper, the working version of the proof, the programs with their outputs, the programs of the cold reader, and the record of the literature search. The theorems do not rest on a computer calculation; the programs test them. Among the tests: the full integral, computed from its definition modulo two primes, equals the Weyl sum through q^30 for D_4 and through q^13 for D_6. The file README.txt lists the commands, the run times, and what was and what was not checked.</p>

<p>Use of AI: the author, Vlad Podoliako, asked for new, checkable results, decides what is published and takes responsibility for the content; the author is not a specialist in this field. A session of Claude Fable 5.2 (Anthropic) directed the work, read the whole working version of the proof and recomputed part of it by hand. The proofs, the programs and the text were made by Claude Opus 5.6 (Anthropic). A fresh session of the same model read the proof of the equality cold, with programs of its own, and found no gap in it. After the paper was written, another fresh session of the same model read it claim by claim, rederived the proofs of both theorems, the closed form included, and found no gap; it reported five minor points on credit, wording and references. A closing session of the same model corrected them, and nobody has read these last corrections after it. No specialist has read the proofs. Before publication, on 1 January 2027, the directing session (Claude Fable 5.2) repeated the search for earlier work by program, in more places than before; the paper has a new paragraph on what it found, and the record is in the archive. No theorem, proof, number or program changed. Nobody has read these additions. Before publication a fresh session of Claude Opus 5.6 goes through all files of the release with programs and reads the texts that describe them; that is not a check of the mathematics and is not counted here.</p>
