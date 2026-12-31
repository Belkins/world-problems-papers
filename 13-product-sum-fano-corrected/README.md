# The product-sum inequality for Fano polytopes, and the least variance of a reflexive polytope

- Version 2, dated 30 December 2026
- A corrected version of the paper in [`13-product-sum-fano`](../13-product-sum-fano/), which is the copy of the upload on Zenodo. What was corrected: version 2 credits J. Nistal with Codex (2 December 2026) with the first proof we know of the least variance in every dimension from 4 on and of the sequence of the minima, leaves of that theorem only the uniqueness to Ma Yicen, and changes no statement, proof, number or program; of the archive only the paper, its source and README.txt differ from the archive of the upload in this copy. This version is published here first and is not on Zenodo.
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `product_sum_fano.pdf` | 188,436 | `5e562d5ee7bf12a8cb5541725cff70d8fa8755998b080adbb9d7ce605eb66f65` |
| `work_package_product_sum_fano_corrected.zip` | 244,557 | `5cb53010d952dc9f71ddac4d059010af7e2430634a228803f1be1f2c1179c92c` |

The archive holds the 34 files of the paper's package.

## Description

<p>The product-sum inequality for Fano polytopes, and the least variance of a reflexive polytope<br>
Vlad Podoliako, version 2, corrected 30 December 2026 (version 1: 22 December 2026)</p>

<p>Let Q be a lattice polytope whose only interior lattice point is the origin, let P be its dual polytope, and for each facet of P let x_i be the fraction of the volume of P that lies in the cone over this facet. We prove that for every set S of at most n facets (n is the dimension) the product of the x_i, i in S, is at most 1 minus their sum. For simplices this is Averkov's product-sum inequality; here Q may have any number of vertices. It follows that the j largest of the x_i add up to at most 1/2 + 1/3 + 1/7 + 1/43 + ... (j terms, the reciprocals of the Sylvester sequence) for j up to n. In toric terms this bounds the anticanonical degrees of the torus-invariant prime divisors on a toric Fano variety with canonical singularities. The product inequality has a version for 1/q-log canonical singularities.</p>

<p>As an application we give another proof of the precise part of a conjecture of A. Douai: among the reflexive polytopes of dimension n &gt;= 4 the variance of the h*-vector is least for the polytope of largest volume, and only for it. The first proof we know of that this polytope attains the least variance is by J. Nistal with Codex (GitHub, n1stal/conjecture-lab, commit dd17aad1b48ea738b5b00fbd76f9c58afc5205c2, folder PalomarPackages/DouaiMinimizer, 2 December 2026); Ma Yicen proved it with the uniqueness (5 December 2026). Nistal also proved that the minima do not increase with the dimension (commit d6e50f978cb0fa3b13c3ac3a3fdfda6604856ec2, folder PalomarPackages/DouaiMonotone) and that in every dimension n the variance exceeds n/12 by more than 0.0514949..., the best possible constant (commit 8f5a97af8f0d45deba66533918b7a94e7db08cb1, folder PalomarPackages/DouaiSharpVariance). For n = 4 we also computed the variance for all 473,800,776 reflexive polytopes of the list of Kreuzer and Skarke. The least value of the variance minus n/12 is 13/252.</p>

<p>Prior work: Averkov (arXiv:1103.0629) proved the product-sum inequality for simplices, Zou (arXiv:2407.19870) the version with q for simplices, and Averkov, Kruempelmann and Nill (arXiv:1309.7967) the step from products to partial sums. The main lemma of our proof is due to Ma (Zenodo 24858968) for reflexive polytopes, and Ma proved the variance theorem with the uniqueness (Zenodo 24862767, 5 December 2026), three days after Nistal's proof of the minimum. For a single facet (x_i at most 1/2) the product inequality is a step in a proof of Nistal. Apart from this we found no earlier statement of it for polytopes that are not simplices; the searches (arXiv, Zenodo and the web on 22 December 2026; also issues on GitHub on 30 December 2026) can miss things.</p>

<p>This paper was produced with AI models of Anthropic. Claude Opus 5.6 found the proofs, wrote the programs and the text. Sessions of Claude Fable 5.2 and Claude Sonnet 5.6 checked the proofs, the computations and the sources; the paper says what they found. No specialist in the field has read it. The archive contains the programs and their outputs, not the 15.8 GB data set.</p>

<p>Correction of 30 December 2026: version 1 of this paper did not name the work of J. Nistal with Codex, which is earlier than the paper of Ma. Version 2 names it, credits the minimum in every dimension from 4 on and the sequence of the minima to Nistal and the uniqueness to Ma, and says what remains ours. No statement of a theorem, proof, number or program was changed. The correction was made by Claude Opus 5.6.</p>
