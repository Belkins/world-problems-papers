# The minimum-energy planar signal constellations with 13 and 14 points: two more cases of a conjecture of Graham and Sloane

- Version 1, dated 30 December 2026
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `points_13_14.pdf` | 140,549 | `e93ec3aeb9f8a56e604f13a7743ef172d15a99634e8f59b139770c0cd0900997` |
| `work_package_points_13_14.zip` | 13,835,736 | `5f5480210a7bb48512363f38d376f6434bc2328a966ba729a72364c852c0105d` |

The archive holds the 270 files of the paper's package.

## Description

<p>The minimum-energy planar signal constellations with 13 and 14 points: two more cases of a conjecture of Graham and Sloane<br>
Vlad Podoliako, 30 December 2026</p>

<p>Among all sets of n points of the plane with mutual distances at least d, which has the least sum of squared distances to its centroid? This paper gives computer-assisted proofs for two cases: the least sum is 23 d^2 for 13 points and 53/2 d^2 for 14 points, and each is reached by exactly one set up to congruence, a piece of the triangular lattice. The conjecture that for n other than 4 every optimal set is, up to similarity, a subset of the triangular lattice, and the two values themselves, are those of R. L. Graham and N. J. A. Sloane (Discrete Comput. Geom. 5, 1990). Proofs were known for n up to 5 (Graham and Sloane), for n = 6 (J. Ayala Hoffmann and F. Henry Vilaxa, the preprint arXiv:2611.29844) and for n = 7 to 12 (the author's paper of 26 December 2026, in the repository github.com/Belkins/world-problems-papers; like this one it is computer-assisted and has been read by no specialist). Searches on 30 December 2026, repeated before publication and widened to the names of the folders of ten GitHub repositories that hold many problems, and the site lefttosolve.com, found no earlier proof for 13 or more points; such searches can miss things. The proofs use Oler's inequality (1961) from the literature, whose proof was not checked. The case of 15 points is open.</p>

<p>Written lemmas reduce each case to a finite tree of linear certificates. For 13 points four programs accept the whole stored tree of 100 parts. For 14 points the tree has 1000 parts; it was made twice and not stored, three programs accept all parts, and the 1000 text hashes of the two runs agree. One of the checkers had a fault, an untested overflow of large integers; it was found in the cold reading, repaired, and is described in the paper. The archive holds the search program, all checkers, the records of the runs, the trees for 5 to 10 points, the notes and reports of all rounds, and a README with commands and run times. It does not hold the larger trees (2.3 GB for 13 points), which its programs make again.</p>

<p>The work was produced with AI models of Anthropic. The author asked for new, checkable results, decides what is published, is not a specialist in this field, and takes responsibility for the content. A session of Claude Fable 5.2 directed the work, read the lemmas by hand and checked the record of the second run for 14 points; it checked no tree and no search or checker program. The mathematics, the programs, the computations and the text were made by Claude Opus 5.6. In each of two rounds a fresh session of the same model read the work cold, with a program of its own, and tried to break it. A further fresh session of the same model read the finished paper claim by claim, made 63 of the 1000 parts for 14 points again, and found no error in the mathematics or the numbers, but one file in the archive that had to go and seven smaller points. These were corrected. A last fresh session of the same model checked the removal of that file and found that it holds; nobody has read the other corrections. Before publication a further session of Claude Opus 5.6 repeated the searches for earlier work, and the directing session ran its own search programs and wrote the sentences on a new preprint of the authors of the six-point paper and on the repeated search; no session has checked these additions claim by claim. Before this paper becomes public, a fresh session of Claude Opus 5.6 goes through all files of the release that contains it with programs, reads the texts that describe them, and compares the paper with its archive and its description; that is not a check of the mathematics, and it is not counted where this text says that nobody has read a late change. No specialist has read the proofs.</p>
