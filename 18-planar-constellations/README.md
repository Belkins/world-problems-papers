# The minimum-energy planar signal constellations with 7 to 12 points: cases of a conjecture of Graham and Sloane

- Version 1, dated 26 December 2026
- Published here first. It is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `minimum_energy_planar_constellations.pdf` | 121,585 | `49e7f9bf3afdf1b065fa2bc4c5113b9b4d98c08ba941c064ccd58d1d1c2c8fc0` |
| `work_package_planar_constellations.zip` | 12,019,248 | `05ad5c1372fa7334e26455646b26dc2125e24da652b80f4b3d88c986346422cb` |
| `work_package_planar_constellations_data_1.zip` | 40,231,451 | `5a01256f3623d8c3e2c0263296207148d55067b6cc721cbc9c7c5372134f601e` |
| `work_package_planar_constellations_data_2.zip` | 30,982,929 | `3d50dac25f3d688188e45a0f10fa9afb4cd3dec46256c73bd99f2d969681d863` |
| `work_package_planar_constellations_data_3.zip` | 34,705,421 | `a331d1035daeea9f53d577a613b4e6bfcffb75abdb2ee413d66d4a922fd66689` |
| `work_package_planar_constellations_data_4.zip` | 43,056,000 | `e3685ef04ec75a1babe7e3b793f9c5583af0d1820176fb311abb384327129fc2` |
| `work_package_planar_constellations_data_5.zip` | 42,025,427 | `39b4e6442d2eaff6a559e529612ad6cfd2a16b0c9dd202189242e209a91285ef` |
| `work_package_planar_constellations_data_6.zip` | 43,781,089 | `4500748a062fd095a2e56a5712afb832447fa945422edfd99dadb69894e76b3a` |
| `work_package_planar_constellations_data_7.zip` | 6,512,184 | `afad89b2100c3cb55f1e0d36f162aa9fb7a44e90245e8db1751475b8dc22a87e` |

The 8 archives hold the 123 files of the paper's package; one archive would be too large for this repository. Unpack them into the same place and they give one folder, `planar-constellations/`. The archives with `_data_` in their names hold the files of its folder `results/trees/`.

## Description

<p>Among all sets of n points of the plane with mutual distances at least d, which has the least sum of squared distances to its centroid? In signal design this is the constellation of n equiprobable symbols with the least mean energy for a given minimum distance. This paper gives a computer-assisted proof for n = 7, 8, 9, 10, 11 and 12: the least sums are 6, 69/8, 11, 27/2, 181/11 and 19 times d^2, and each is reached by exactly one set up to congruence, a piece of the triangular lattice. So for these six n the statement of Conjecture 1 of Graham and Sloane (Penny-packing and two-dimensional codes, 1990) holds: for n not equal to 4 every optimal packing is, up to similarity, a subset of that lattice. For eight equiprobable symbols the mean energy is at least 69/64 d^2. The conjecture stays open for every n from 13 on. The values and the conjecture are those of Graham and Sloane, who settled n up to 5; n = 6 was settled by Ayala Hoffmann and Vilaxa in a preprint of November 2026 (arXiv:2611.29844). Searches on 26 December 2026, which found that preprint as their control, found no earlier proof for n from 7 on; such searches can miss things.</p>

<p>The proof has two parts. Lemmas with written proofs reduce each case to a finite tree of linear certificates, and a short program decides every leaf of the tree in integer arithmetic. The largest tree, for n = 11, has 1573869 nodes. For n = 7 there is also a proof by hand from the bound for n = 6. The archive holds all trees, the checker, a second and a third checker with other arithmetic, the search programs, the proofs, the outputs, the report of a cold reading by a second AI model with the answers to it, and a README with every command. There is no formal proof. No specialist has read the proofs.</p>

<p>This work was produced with AI models of Anthropic. The author, Vlad Podoliako, asked on 26 December 2026 for a search for new, checkable results and decides what is published; he is not a specialist in this field and takes responsibility for the content. A session of Claude Fable 5.2 directed the work; the question was found by an AI scout and chosen by an AI judge. The mathematics, the programs and the computations were produced by Claude Opus 5.6. Claude Fable 5.2 then read the work cold, tried to break it and wrote the second checker. The paper and this description were written by a session of Claude Opus 5.6. A fresh session of the same model read the paper claim by claim, ran the programs again and wrote the third checker; another session corrected the seven minor points it found, and nobody has read these last corrections.</p>
