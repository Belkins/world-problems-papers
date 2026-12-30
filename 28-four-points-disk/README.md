# The square is optimal for four points in the disk: a computer-assisted proof that lambda_2(4) = 1/sqrt(10 + 4 sqrt 2)

- Version 1, dated 30 December 2026
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `four_points_disk.pdf` | 135,418 | `f8cdc4e26c7c5ab37d9e484d923bd68a3fdd0d43e34ef2bad22a514879541732` |
| `work_package_four_points_disk.zip` | 405,118 | `6bec604949a0909967cc12a602e6edf172e5c171accd157c4486f2e6eb9ba904` |

The archive holds the 38 files of the paper's package.

## Description

<p>The square is optimal for four points in the disk: a computer-assisted proof that lambda_2(4) = 1/sqrt(10 + 4 sqrt 2)<br>
Vlad Podoliako, 30 December 2026</p>

<p>Put four points in the closed unit disk and draw the lines through all pairs. How small can the largest distance from a point of the disk to the nearest line be? This paper gives a computer-assisted proof that the answer is a = 1/sqrt(10 + 4 sqrt 2) = 0.2527..., and that only the centred square with vertices at distance sqrt(2) a from the centre attains it, up to rotation. For every other set of four points some point of the unit circle is farther than a from all the lines. This answers the first half of item 3 in the list of open problems of M. Werman, "Planks through points" (arXiv:2612.32629, December 2026), who defined the quantity, showed that the square has the value a, and asked whether it is optimal; the lower bound there was 37/216. For three points the value 1/2 is proved in the same paper of Werman. The version of the question for sets of four points that shrink to the centre was settled by P. Frankl and H. Maehara in 1995 (Ryukyu Math. J. 8, 27-35, known to us from its zbMATH review and from Werman's paper): the value there is sin(pi/12) = 0.2588..., and the square is better. A search on 30 December 2026 found no earlier answer to the question; such a search can miss things. Nothing is proved here for five or more points or in higher dimension, and there is no stability estimate.</p>

<p>The proof has a part on paper and two finite computations. On paper are the reduction to a normal form, the scheme of a second order argument near the square, and the criteria that exclude a box of configurations. Computed are the constants of the argument near the square, in ball arithmetic, and a tree of 29,779,705 boxes for all other configurations, each closed by a test in integers. The archive holds the paper, the search program, the integer checker, a second checker and a second certificate near the square by the AI session that read the work cold, controls with damaged certificates that both checkers refuse, the tables, the logs, and a README with commands and run times. The certificate itself (315,566,946 bytes) is not included: the search writes it again in a few minutes, and its SHA-256 is given. There is no formal proof; what has to be trusted is listed in the paper.</p>

<p>The work was produced with AI models of Anthropic. The author asked for new, checkable results and decides what is published; the author is not a specialist in this field and takes responsibility for the content. A session of Claude Fable 5.2 directed the work, read the working text of the proof by hand and ran a search for a counterexample of its own, which found none and proves nothing. The proofs, the programs and the text were made by Claude Opus 5.6, and a fresh session of the same model read the work cold, with programs of its own, and tried to break it; it found no error in the mathematics. Another fresh session of that model read the finished paper claim by claim; it found no error in the mathematics, but a missing credit to Frankl and Maehara and four minor points. These were corrected. One more session of that model read the correction of the credit again and found that it holds; the minor corrections were read by nobody else. No specialist has read the proofs.</p>
