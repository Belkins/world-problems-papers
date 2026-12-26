# An outside reading of OpenAI's Erdős–Mollin–Walsh manuscripts

- Version 2, published on Zenodo on 2026-12-22
- DOI of this version: [10.5281/zenodo.25527871](https://doi.org/10.5281/zenodo.25527871)
- DOI of all versions: [10.5281/zenodo.25523173](https://doi.org/10.5281/zenodo.25523173)
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 | Same file as on Zenodo |
|---|---:|---|---|
| `outside_reading_openai_erdos_mollin_walsh.pdf` | 454,368 | `c55baaa52878433fb228f5064f13f5b9f5f24efb60ec1895d818bad97f349066` | yes |
| `outside_reading_385_archive.zip` | 234,891 | `b3cc7254c30a6a131dd5a79ea68f14c4017cbbc618d733ef74118c927b38e631` | yes |

## Description, copied from the Zenodo record

<p>An outside reading of three paper-only manuscripts in OpenAI's openai/math repository (commit 25d68c071), family 385: "The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions" (EMW, 187 pages), "Simultaneous adelic comparison and arithmetic tensor geometry" (ADELIC, 162 pages) and "Absolute spectral height inequalities on the projective line" (SPECTRAL, 207 pages), all of 14 December 2026. OpenAI's Lean statement files for this family cover only Beal's conjecture and Fermat's Last Theorem; the repository holds a Lean proof, which we read only by search and did not build. We read line by line the deduction of EMW's main theorems from its spectral inequality, its product formula (Theorem 6.6), its Section 9 and the final assembly in Section 14; the proof of ADELIC Theorem 1.3 and most of the outside Theorem A.1 it rests on; and Section 3 of SPECTRAL line by line (Sections 1 and 2 read in full, with spot checks). Large parts were not read, and a coverage table says exactly which.</p>
<p>In what was read we found no gap that would break a main theorem. All 170 checks of the explicit constants pass. Step one of OpenAI's finite search reproduces byte for byte, as do 254 of the 2,198 step-two jobs, and our own sieve finds no powerful triple of step one or two up to 2<sup>66</sup>. Several places are fragile: thin margins in the constants, a step-two search that clears the height bound by 0.24 bits, and a zero-slack assembly that rests on unread equalities. Theorem 1.2 and the non-Wieferich corollary say nothing beyond Theorem 1.1 in any searchable range: new content starts at n &gt; 2<sup>141.97</sup> (part i), N &gt; 2<sup>130.90</sup> (part ii) and X &gt; a<sup>92.44</sup> (corollary). Our agents argue, and two refuter agents could not break the argument, that SPECTRAL's equation (3.10) for all nonnegative integer-valued step profiles is equivalent to the Riemann Hypothesis, so a correct proof of SPECTRAL Theorem 2.1 would contain a proof of it; the paper does not say so. This is a lead for experts, not an error found, and no specialist has checked it. One finding of medium severity concerns the family headline, which states the Erdős–Mollin–Walsh result next to the family's only Lean link.</p>
<p>How this report was made. The readings, computations and text were produced by AI agents (Claude, Anthropic) under the direction of the author: seven reader agents, two refuter agents, a writer, two referees and an editor. The author is not a specialist, and no specialist has reviewed this work.</p>
<p>Files. The report as a PDF, and outside_reading_385_archive.zip: the agents' first-pass notes, scripts and outputs as written; the report supersedes them where they differ. The archive contains no copy of OpenAI's files.</p>
<p>Version 2 (22 December 2026) corrects four statements of version 1 that an AI review of the report against the agents' code and printed outputs found could mislead: the agreement between W_Q and the zero sums in the Riemann Hypothesis section rests on an estimate of the tail beyond the last zero, and two of its bounds were slightly too tight; finding 8's note on sanitizers refers to OpenAI's full step-two run, not to our reruns; E2's archived script lacks the code for two of the twelve identities credited to it; and the closed prize submission was followed by a new pull request, 5883, still open. The report lists the changes at its end. The archive is unchanged.</p>
