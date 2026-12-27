# Largest compatible sets of Golay spreading sequences: the exact value for n = 8 and bounds for n = 7

- Version 1, dated 26 December 2026
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `compatible_golay_spreading_sets.pdf` | 114,895 | `1312c7e0e72877c9e22b1defcaac654a628fa65d807cef7efe392ec1899fdd73` |
| `work_package_golay_spreading_sets.zip` | 302,182 | `2749937e6b269434732519e605222a74955408fb09e689efd8938e1ba1540705` |

The archive holds the 189 files of the paper's package.

## Description

<p>Among the Hamiltonian paths on 8 labels there are at most 16 whose adjacency matrices have pairwise sums of full rank over the field with two elements, and 16 is reached: M(8) = 16, with exactly two such sets up to renaming the labels. For 7 labels, with rank 6 in place of full rank, the largest number M(7) lies between 30 and 38. Such "compatible" sets give binary Golay spreading sequences with peak-to-average power ratio at most 2 and the lowest coherence that the construction allows, for uplink access without a grant (non-orthogonal multiple access). For length 256 the construction therefore has at most 16 x 256 = 4096 sequences, and an explicit codebook reaches this number. Explicit sets of 54, 20, 70, 25, 78, 26 and 84 paths are given for n = 9 to 15, without a claim that they are largest. The upper bounds are proved by a short reduction and exhaustive computer searches in exact integer arithmetic.</p>

<p>Prior work. The question is Main Problem 1 of Li, Riera, Sarkar and Stanica (arXiv:2512.16560; Cryptogr. Commun. 18, 2026). The bounds in arXiv:2611.40762 (Li, Riera, Stanica), with Paterson's bound for even n, give 15 to 28 for n = 8 and 28 to 105 for n = 7. An extended abstract of 2024 gives the maxima 13 for n = 5 and 15 for n = 7; both are wrong, the value for n = 5 is 12. The first source also points to earlier search results that were not seen. It cites partial results for n = 7, 8, 9 through an entry that names Liu, Zhou, Adhikary and Luo (Des. Codes Cryptogr. 91, 2023) but carries the DOI of a letter of Tian, Liu and Li (IEEE Commun. Lett. 26, 2022), and experimental results for n &gt;= 6 in Table III of Liu, Zhou, Adhikary and Tang (IEEE Trans. Inform. Theory 70, 2024). The letter and the paper of 2024 are closed access and were not read; of the paper of 2023 only the preprint arXiv:2305.00408 was read, and it has no such results. So the explicit sets are compared only with arXiv:2611.40762. The proofs do not depend on these papers. The archive holds the paper, all programs, the outputs of all runs used in the paper, the explicit sets with independent checkers, the programs and the report of the second reader, and a README with every command and its measured time.</p>

<p>Use of AI. This work was produced with AI models of Anthropic. The author, Vlad Podoliako, asked on 26 December 2026 for a search for new, checkable results and decided what is published; he is not a specialist in this field and takes responsibility for the content. A session of Claude Fable 5.2 directed the work; the question was found by an AI scout and chosen by an AI judge. Claude Opus 5.6 made the mathematics, the programs and the computations and wrote the paper. Claude Fable 5.2 read the work cold, wrote programs of its own for n = 8 and refuted no claim. The second program for n = 7 and the bound M(7) &lt;= 38 were made after that reading and have not been read by another model. A fresh session of Claude Opus 5.6, the same model as the writer, read the finished paper claim by claim; it found no error in the proofs or the numbers, one major gap in the account of earlier work and five minor points. The corrections made after that were read by nobody. No specialist has read the proofs.</p>
