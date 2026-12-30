# A closed form for the Weyl sums of types D_2k, E_7 and E_8: proof of a conjecture of Chen and Deb

- Version 2, dated 30 December 2026
- Published here first. It is not on Zenodo.
- The paper was changed on 30 December 2026, after it was first public here: version 2 corrects the sentences on who had read the paper, since three fresh sessions went through the release before it became public, the first through all files and the second and the third through what had changed, and changes no theorem, proof or number. The version that was public before is in the history of this repository, at commit `9c98d4e1535f19a238fb9a1e35b61e24272dbe52`.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `weyl_sum_closed_form.pdf` | 171,327 | `8cff7d53c5eac64c305a9060314fb0979bf3f8b9924ab3e351f676bccb44a1b4` |
| `work_package_weyl_sum_closed_form.zip` | 127,519 | `cc67345c71651007f6e1b961e3e77a126aea2ac1a9a0f880cff41619c54b91f6` |

The archive holds the 30 files of the paper's package.

## Description

<p>A closed form for the Weyl sums of types D_2k, E7 and E8: proof of a conjecture of Chen and Deb<br>
Vlad Podoliako, 30 December 2026 (version 2)</p>

<p>For a simple Lie algebra of type D_2k (every k &gt;= 2), E7 or E8, S. Chen and A. Deb (arXiv:2612.44830v1, 28 December 2026, page 43, formulas (7.11) and (7.12)) conjectured that a certain Weyl sum over the weight lattice, times a power of q, is an eta quotient times a polynomial with rational coefficients in two generators A and B of the ring of modular forms of Gamma_0(2), and that the highest modular weight that occurs is the rank of the gauge group of a certain quiver. This paper proves both statements. The highest weight is 2k^2 for D_2k, 35 for E7 and 64 for E8. The paper also proves that the weight two below the highest one never occurs, and it gives a formula for the top coefficient for D_2k. The conjecture, its numerical checks, the idea of the degree bound and the remark that the number of positive roots of odd height is this rank are Chen and Deb's; H. Jiang (arXiv:2612.41694) already used that the Weyl denominator is harmonic for the transform of the whole sum, and printed, with a numerical check, an equivalent formula for D_4. A second paper of H. Jiang (arXiv:2612.47014, 29 December 2026) writes the same sums in a wider family, with an exact expansion in the dual variable and without a closed form of this kind; it was found in a search repeated before publication. A search of arXiv, GitHub and Zenodo on 30 December 2026 found no earlier proof; such a search can miss things. The result is about the q-series defined by the Weyl sum. Nothing is claimed about vertex algebras, the Schur index or rationality. Conjecture (7.9) of the same paper, which is about the Schur index of every theory in its Table 1, is not proved here for any of them.</p>

<p>The archive holds the programs, the explicit polynomials for D4, D6, D8, D10, D12, D14, E7 and E8 as exact fractions, the outputs, a second checking program that shares no code with the first, the working version of the proof, and a README with the commands and run times.</p>

<p>The work was produced with AI models of Anthropic. The author asked for new, checkable results and decides what is published; the author is not a specialist in this field and takes responsibility for the content. A session of Claude Fable 5.2 directed the work and read the proof by hand. The proofs, the programs and the text were made by Claude Opus 5.6. A fresh AI session, by the rules of the project the same model, read the proof cold with a program of its own and found no gap. Some short proofs and a simpler formula were added to the paper after these readings. Another fresh session of Claude Opus 5.6 then read the whole paper claim by claim, found no error in a proof and reported five minor points; the text was corrected, and nobody read it again claim by claim after that. Before publication the searches were repeated, and the directing session added the mention of arXiv:2612.47014. Three fresh sessions of Claude Opus 5.6 then went through the files of the release with programs, one after the other and without access to the network, read the texts that describe them, and compared the paper with its archive (the first went through all files, the second and the third only through what had changed since the session before); they had three minor points on this paper, did not check the mathematics again and could not open the cited texts. Version 2, of the same day, corrects the sentence of the first public version that nobody else had read that addition; nothing else in the paper was changed. No specialist has read the proofs.</p>
