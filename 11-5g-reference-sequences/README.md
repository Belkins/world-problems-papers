# How good are the short 5G reference sequences? Exact optima for QPSK sequences on 6, 12, 18 and 24 tones

- Version 2, published on Zenodo on 2026-12-22
- DOI of this version: [10.5281/zenodo.25545876](https://doi.org/10.5281/zenodo.25545876)
- DOI of all versions: [10.5281/zenodo.25423702](https://doi.org/10.5281/zenodo.25423702)
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 | Same file as on Zenodo |
|---|---:|---|---|
| `nr_short_sequences.pdf` | 266,752 | `3aec0d7bd1ebca2d87daee85200d31e2737ccc66424131d21baa8fe0812e82d9` | yes |
| `work_package_5g_reference_sequences.zip` | 2,432,631 | `dc6294b3967feaa30c2dcba38294e657869698de7fbb9404a2000a20619cdba3` | no: mentions of a time zone or a zone offset were changed to UTC in 1 of its 3413 files (md5 on Zenodo: 330f5c48edb874ab129bb7bc08952dc0) |

## Description, copied from the Zenodo record

<p>For signals on 6, 12, 18 and 24 tones the 5G standard (3GPP TS 38.211) prints 30 sequences of each length whose entries are the four phases of QPSK. A phone sends them as reference signals and short control messages. How much better could such a table be? A table must be good in several respects at once. We keep each table's own worst values of the cubic metric and of the cross-correlations (inside the set, and with the LTE sequences of the same length) and compute exactly the smallest possible worst peak-to-average power ratio (PAPR) of a set of 30. On 6 tones the 5G table is the only such set up to trivial changes. On 12, 18 and 24 tones the worst PAPR could be 0.1279, 0.3360 and 0.3866 dB lower. If two averages are kept as well (over the pairs of sequences, of the largest correlation over all shifts), the gain is 0.0923, 0.3043 and 0.3697 dB; if partial overlaps with other sequences are limited instead, it is 0.0782 dB on 12 tones and 0.3804 dB on 24 tones. If the worst cubic metric is lowered and the worst PAPR may not grow, the gain is 0.2031, 0.5136 and 0.7137 dB.</p>
<p>We also compute, over all 4^M sequences of each length M, the least possible PAPR of the continuous signal: 2.3873, 2.1494, 2.2127 and 1.9962 dB. For 12, 18 and 24 tones a sequence with only two phases attains it, so the value is the minimum for sequences of signs that Odlyzko's exhaustive search covers. This is not a rule: on 10, 16 and 20 tones a QPSK sequence has a lower PAPR than every sequence of signs. The least cubic metric is 1.1058, 0.0089, 0.0295 and -0.0808 dB. For the second family of short sequences in the standard (type 2, Release 16) we report where the rows of the tables stand among all strings, without a filter and with the spectrum-shaping filter that a design document gives. We make no comparison of sets for that family. We propose no change to the standard.</p>
<p>New in version 2: the gains with averages kept, the least worst cubic metric of a set, the filtered signals of type 2, and certified decisions for one condition on 24 tones. No statement of version 1 was found to be wrong and none is withdrawn. The title is the same.</p>
<p>The proofs, the computations and the text were produced with AI models of Anthropic in working sessions directed by the author: Claude Fable 5.2, Claude Opus 5.5 and Claude Sonnet 5.5 for version 1, Claude Opus 5.5 and Claude Opus 5.6 for the new results of version 2, whose text was written by Claude Opus 5.6. The paper says which model did what. A fresh session of Claude Opus 5.6, the same model as the writer of version 2, repeated the new optima with a search of its own and found the same values; its corrections of the text are entered. No specialist has read the proofs yet. The archive holds the paper, the programs and their saved outputs.</p>
