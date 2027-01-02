# At most 35 pairwise compatible Hamiltonian paths on seven labels: a cycle model with 8! symmetries and two complete searches

- Version 1, dated 30 December 2026, revised 1 January 2027
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `compatible_paths_m7.pdf` | 128,214 | `e87bde773228ecc7045383d2aba4bd9d56028ee1a617b41df490296baac7cddf` |
| `work_package_compatible_paths_m7.zip` | 843,997 | `74e3c2a3d2bde97697834ed651c8bada9d63bb0b10180dda50e26cff1c97967f` |

The archive holds the 1135 files of the paper's package.

## Description

<p>At most 35 pairwise compatible Hamiltonian paths on seven labels: a cycle model with 8! symmetries and two complete searches<br>
Vlad Podoliako, 30 December 2026, revised 1 January 2027</p>

<p>Two Hamiltonian paths on n labels are compatible if the sum of their adjacency matrices over the field of two elements has the largest possible rank, and M(n) is the largest number of pairwise compatible paths. This paper shows with computer assistance that M(7) is at most 35, so 30 &lt;= M(7) &lt;= 35; the exact value stays open. The question for better upper bounds is Main Problem 1 of C. Li, C. Riera, P. Sarkar and P. Stanica (Cryptogr. Commun. 18, 2026), where such sets give spreading sequences with low coherence. Known before were 28 &lt;= M(7) &lt;= 105 (Li, Riera and Stanica, arXiv:2611.40762) and 30 &lt;= M(7) &lt;= 38 (the author's paper of 26 December 2026, in the repository github.com/Belkins/world-problems-papers). The proof starts from an elementary remark: a new label joined to both ends of every path turns the paths on n labels into the Hamiltonian cycles on n+1 labels and keeps the rank of every sum, so the compatibility graph for n = 7 has 8! = 40320 symmetries, and by computation no others. Searches on 30 December 2026 found neither this remark nor a smaller upper bound in the literature; such searches can miss things. The paper also shows that a compatible set for n = 7 with a symmetry has at most 30 members, that the largest set for n = 8 is unique up to renaming 9 labels (given the exhaustive list of the earlier paper), and that M(12) &gt;= 26.</p>

<p>The bound 35 rests on two complete searches by two programs that share only the lemmas proved in the paper; each ran in 447 pieces and found no compatible set of 36. There is no short certificate and no formal proof: whoever wants to check the bound has to repeat a search. The archive holds the programs, the stored outputs of all pieces, the explicit sets with a checker, the lemmas, the programs and reports of the readers, and a README with commands and run times. The two long runs were not made again for the paper; a fresh copy of the archive repeated the short checks and a few pieces of each program. A search for a set of 32 was still running when the paper was written and is not used.</p>

<p>The work was produced with AI models of Anthropic. The author asked for new, checkable results, decides what is published, is not a specialist in this field, and takes responsibility for the content. A session of Claude Fable 5.2 posed the question and directed the work; it read the cycle model and the main lemmas (the file proofs/M7.md of the archive) by hand, and no program and no run. The mathematics, the programs, the computations and the text were made by Claude Opus 5.6. A fresh session of the same model read the work cold, with programs of its own, and refuted no claim. A further session of the same model read the two finished runs; its verdict is "stands with caveats", and the paper lists the caveats. One more fresh session of the same model read the finished paper with its archive, repeated the short checks and six more pieces, and had eight minor findings on wording and records; it did not repeat the two complete searches. These findings were answered, and nobody has read the last corrections. No specialist has read the proofs. Before publication, on 1 January 2027, the directing session (Claude Fable 5.2) repeated the search for earlier work by program, in more places than before; the paper has a new paragraph on what it found, and the record is in the archive. No theorem, proof, number or program changed. Nobody has read these additions. Before publication a fresh session of Claude Opus 5.6 goes through all files of the release with programs and reads the texts that describe them; that is not a check of the mathematics and is not counted here.</p>
