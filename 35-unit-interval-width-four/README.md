# Unit interval orders of width at most four have real-rooted P-Eulerian polynomials: a computer-assisted proof

- Version 1, dated 30 December 2026
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `unit_interval_width_four.pdf` | 163,423 | `bedba8839aba0e1a816b7c40e0c518903d67b289d71fd705b3c69f67ba6260bf` |
| `work_package_unit_interval_width_four.zip` | 211,217 | `8e7fa132cece2c79be2a7b55ab1b7678e4867e6ce1b73ae24d8a9b12f69df541` |
| `work_package_unit_interval_width_four_data_1.zip` | 41,166,388 | `d02524f9b72b8649dd07602683ba567bf061828277fb79891583ecafc0846eaf` |
| `work_package_unit_interval_width_four_data_2.zip` | 10,700,443 | `5f5ed0c32b2db5e876e0e2397a1216012290d24185ddf7d093227916e0b96cb8` |

The 3 archives hold the 48 files of the paper's package; one archive would be too large for this repository. Unpack them into the same place and they give one folder, `unit-interval-width-four/`. The archives with `_data_` in their names hold the files of its folder `witness/`.

## Description

<p>Unit interval orders of width at most four have real-rooted P-Eulerian polynomials: a computer-assisted proof<br>
Vlad Podoliako, 30 December 2026</p>

<p>For a unit interval order P (a semiorder), labelled by increasing left endpoint, let W_P(t) be the sum of t^(number of descents) over the linear extensions of P. The paper gives a computer-assisted proof that all zeros of W_P are real and negative when P has width at most 4, that is, when no five elements are pairwise incomparable. If the incomparability graph is connected and has at least two vertices, the zeros are also simple, and they are strictly interlaced by the zeros of the polynomials of P without its first and without its last element. This is the case of width 4 of a question from the catalog of real-rootedness problems of P. Alexandersson. Widths 5 and 6 stay open; the paper proves nothing about them.</p>

<p>The conditions. The written part of the proof reduces the statement to a finite computation. The finite part is a certificate in fourteen files that cover the negative axis from 0 to minus infinity. Three programs accept all fourteen files with no error, in exact arithmetic. The text and the programs were written and checked by AI sessions of one model. No person has read the proof, it is not refereed, and there is no formal proof in Lean or another system. All computations ran on one computer.</p>

<p>Prior work. Width at most 2 follows from the matching polynomial theorem of Heilmann and Lieb, as the catalog notes. Width at most 3 was proved in a preprint of E. Badalov (figshare, 2 December 2026) and in pull request 441 of the public repository ProgramComputer/open-math-research (4 December 2026) and again in files of 13 December 2026 in the public repository FlareZ123/sniper; a draft of 14 December 2026 in the public repository farilyaz/MathProofs gives another certificate for the same results. The folder in FlareZ123/sniper also proves real zeros for one family of width 4, the chains of groups of one or two twins; it does not cover general width 4. For orders whose incomparability graph is a chain of complete graphs, of any width, S. Schubr proved real zeros (Zenodo, 9 December 2026), and the folder in FlareZ123/sniper has this theorem with simple zeros and strict interlacing. An earlier paper of the author (version 3 on Zenodo, doi 10.5281/zenodo.25540723; a corrected version 4 was written on 30 December 2026 for the public repository github.com/Belkins/world-problems-papers and was not yet public there on the day of this paper) proves it too, but was not the first; it also admits blocks that are unions of two complete graphs with at least two common vertices (special cases are in Schubr's paper and in FlareZ123/sniper) or have at most 16 vertices (at most 13: already in a finite check of open-math-research). Without a bound on the width the answer is no: another paper of the author (version 3 on Zenodo, doi 10.5281/zenodo.25540727; a corrected version 4 was written on 30 December 2026 for the same repository and was not yet public there on that day) has an order of width 8 on 33 elements and one of width 7 on 35 elements with two non-real zeros each. The clique partition formula, the gluing identity and the induction used in the written part are from these sources and are proved again in the paper; the second exterior power of a transfer matrix was used for such determinants before in open-math-research and in FlareZ123/sniper. Searches on 30 December 2026 in arXiv, Zenodo, figshare, GitHub, one further site and the web found no proof or claim by others for the whole of width 4; that a search finds nothing does not show that nothing exists. These searches missed the folder in FlareZ123/sniper, which was found on the same day by listing the folders of public repositories.</p>

<p>The archive holds the paper with its source, the fourteen files (folder witness), the three programs with one script that runs them all, the outputs of our runs, a test of the clique partition formula for all orders on at most 8 elements, a direct test of the theorem on small orders, and a control with damaged files. README.txt lists every command with its measured run time.</p>

<p>Statement on the use of AI. This work was produced with AI models of Anthropic. A session of Claude Fable 5.2 directed it. The proof, the certificate, two of the three programs, the check with the third program, this text, a reading before publication and the corrections after it were made by six sessions of Claude Opus 5.6; the checking session and the reading session had no part in the proof, but they are the same model. The author, Vlad Podoliako, started and directed the project, decided that the paper be written and takes responsibility for its content; the author did not check the mathematics. No specialist has read the proof.</p>
