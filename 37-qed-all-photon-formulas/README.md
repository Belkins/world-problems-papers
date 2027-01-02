# Two conjectured formulas of Christensen and Majestic for a massive electron pair and any number of positive-helicity photons: a proof from the Feynman rules

- Version 1, dated 30 December 2026, revised 1 January 2027
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `qed_all_photon_formulas.pdf` | 137,981 | `c9106e86142c4f00aedec8f54ca7f9ba631cb60894f5a31f3d7851ccc3c2becf` |
| `work_package_qed_all_photon_formulas.zip` | 83,728 | `8df919a18a4881514732d64238b6dec678f5b7c348cbf2cd4975888d6a1dfd27` |

The archive holds the 46 files of the paper's package.

## Description

<p>This paper proves two formulas for the tree amplitude of QED with one massive electron pair and any number N &gt;= 2 of positive-helicity photons. N. Christensen and N. Majestic (arXiv:2612.19256v1, December 2026) print them as conjectures and say that an analytic proof is still open: formula (2.7) with the recursion (2.8), which has physical poles only, and formula (2.11), a sum over permutations with spurious poles. We prove that both equal the sum of all tree Feynman diagrams for every N &gt;= 2, where no denominator vanishes and the mass is not zero. The amplitude itself is not new: closed formulas for every N are in work of A. Ochirov (arXiv:1802.06730), of A. Ochirov and E. Skvortsov (arXiv:2207.14597) and of R. Das (arXiv:2612.16933), and the reduction to a scalar line is in work of C. Schwinn and S. Weinzierl for gluons (arXiv:hep-th/0602012) and of N. Ahmadiniaz and others (arXiv:2107.00199), which also has the gauge used for the first formula and the sum over photon pairs for a scalar line. What the paper adds, as far as our searches of 30 December 2026 show, is only the proof that the two printed representations are correct. We found no earlier proof; such searches can miss things. Negative and mixed helicities, several electron pairs and the massless case are not treated.</p>

<p>The archive holds programs that compare both formulas with the Feynman diagrams in exact arithmetic for N = 2 to 10 and test the single steps of the proof, a separate program of the session that read the proof cold and one of the session that read the paper, a Lean proof of one step (an identity for two photons), the stored outputs, the records of the searches, and a README with the commands and run times. The tests are not part of the proof: for general N the result rests on the written proof, of which only that one identity is formally checked.</p>

<p>Use of AI: the proof, the programs and the text were made with AI models of Anthropic, in work directed by a session of Claude Fable 5.2. By the records of the workflow that ran them, the session that made the proof, the fresh session that read it cold and the session that made the corrections each ran as Claude Opus 5.6. The cold reading derived every step again, found no error in the proof and asked for four corrections, mainly on credit to earlier work. The paper was written by a further session of Claude Opus 5.6. A fresh session of the same model then read it claim by claim, derived every step of the proof again, found no error in it and asked for four corrections of wording and credit. A last session of Claude Opus 5.6 made them; nobody has read these corrections since. One more reading is planned before the paper becomes public and had not taken place when this text was written: a fresh session of Claude Opus 5.6 is to go through all files of the release that contains the paper with programs, without access to the network, to read the texts that describe them, and to compare the paper with the archive and this description; it is not meant to check the mathematics again. No specialist has read the proof. The author, Vlad Podoliako, is not a specialist in this field and takes responsibility for the content. Before publication, on 1 January 2027, the directing session (Claude Fable 5.2) repeated the search for earlier work by program, in more places than before; the paper has a new paragraph on what it found, and the record is in the archive. No theorem, proof, number or program changed. Nobody has read these additions. The reading before publication that is named above is not counted here.</p>
