# Lean proof: generalized Barker sequences exist at the lengths 71, 73, 74, 75, 78, 79 and 80

- A machine-checked proof in Lean 4 for the paper in [`06-polyphase-barker`](../06-polyphase-barker/)
- Dated 28 December 2026, checked with Lean 4.36.0
- Published here first. It is not on Zenodo.
- License of this page: CC BY 4.0. The files in the archive are under other terms, as its README.txt says: all files of the archive, under the Apache License 2.0, whose text is in the file LICENSE; the seven files in codes/ are copies from the archive of the paper and may also be used under CC BY 4.0

## Files

| File | Bytes | SHA-256 |
|---|---:|---|
| `lean_proof_polyphase_barker.zip` | 91,298 | `f55a212d69c61ce8f04b33a7e394cfd0dd47e2d28748941f6bab40bccd120584` |

The archive holds the 24 files of the proof's folder.

## Description

<p>A Lean 4 file, checked by the Lean kernel, proves that a generalized Barker sequence exists at each of the lengths 71, 73, 74, 75, 78, 79 and 80: a sequence of complex numbers of modulus 1 whose aperiodic autocorrelation has modulus at most 1 at every lag from 1 to N-1. The file imports Mathlib only and has no sorry, no native_decide and no new axiom.</p>

<p>It belongs to the paper "Polyphase Barker sequences of lengths 71, 73, 74, 75, 78, 79 and 80" (version 4), which prints one code for each of these lengths.</p>

<p>What it does not prove: anything about the printed codes themselves. The seven theorems state existence only. Each proof uses a sequence of rational points of the unit circle near the printed code; how near is computed in Python and is not a Lean statement. Theorem 2.2 of the paper, with its bounds below 1 for the printed phases, is not formalized and still rests on the interval arithmetic programs of the paper. Nothing is proved about other lengths or about whether these lengths are new.</p>

<p>How it was checked: Claude Opus 5.6 wrote the file. A fresh session of the same model read it against the paper, ran Lean again, recomputed the witnesses with a program of its own and made altered copies. The archive holds four altered copies with one change each; Lean rejects all four. A session of Claude Fable 5.2 directed the work, compared the definitions with the paper and ran the check on the files of the archive. The check was not repeated with a second proof checker.</p>

<p>This proof was produced with AI models of Anthropic (Claude Opus 5.6 and Claude Fable 5.2). No specialist has read the Lean file.</p>
