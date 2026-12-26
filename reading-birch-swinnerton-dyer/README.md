# An outside reading of the statement files of OpenAI's Birch and Swinnerton-Dyer family

- Published on Zenodo on 2026-12-21
- DOI of this version: [10.5281/zenodo.25467972](https://doi.org/10.5281/zenodo.25467972)
- DOI of all versions: [10.5281/zenodo.25467971](https://doi.org/10.5281/zenodo.25467971)
- License: CC BY 4.0

## Files

| File | Bytes | SHA-256 | Same file as on Zenodo |
|---|---:|---|---|
| `outside_reading_openai_bsd_statement_files.pdf` | 493,132 | `3cf6fa3d4d3c2f462223886e0b03bb3aae4e8fa4ce764e3c90aea8951e8431f8` | yes |
| `notes_and_probes.zip` | 232,622 | `c14b35ab271ea98df1e9a0dc03c6e160e3e05aafa58408d1db7dae0ab2ead0b3` | yes |

## Description, copied from the Zenodo record

<p>OpenAI&rsquo;s repository openai/math pairs each formalized result with a Lean statement file. A Lean check confirms that a proof proves the sentence in such a file; it does not confirm that the sentence says what the headline says. This report reads the statement files of OpenAI&rsquo;s family 386 at commit 25d68c071, against Mathlib at tag v4.34.1, with the main attention on the two long ones: FunctionFieldBSD.lean (753 lines, the full Birch and Swinnerton-Dyer formula over global function fields) and TateDivisorsSurface.lean (351 lines, the Tate conjecture for divisors in dimension at most two over finite fields). Both build their own Picard groups and ℓ-adic cohomology as Lean structures, the function-field file also N&eacute;ron models, heights and L-functions, and the theorems of both files begin with &ldquo;there exist&rdquo;. For every structure we asked whether its fields pin the intended object down, and tried to fill it with a degenerate object. No concern of high or medium severity was found, and on this reading the files state what their headlines say. Three low-severity points and one informational point are recorded as leads for experts. Eleven Lean probes were compiled, ten on exact copies of the first 94 to 393 lines of the long file and one against Mathlib alone. They check specific uniqueness facts and conventions there (Picard groups, the base curve, degrees, completions, the dual variety, the height pairing, inverse images of sheaves and the conventions of the final clause); everything else, including the Tate file&rsquo;s own lines, rests on reading. The other fifteen probes need lines that Lean did not get past in our workspace, and were not run.</p>
<p>How this report was made. The reading reported here, the Lean runs and the text of this report were produced by AI models under the direction of the author, in a Claude chat session and its sub-agents, on Claude Mythos 5.2 and, after a usage limit was reached during the work, on Claude Opus 5.5 (Anthropic): eight reader agents, each with one slice of a file, one adversary agent, and a lead agent that read the three short files, ran Lean and drafted this report. Before publication a referee agent read the draft and its notes, and the referee&rsquo;s findings were applied. The author is not a specialist. No specialist has reviewed this report or the notes behind it. Its findings are leads for experts, not verdicts.</p>
<p>Files. The report as a PDF, and notes_and_probes.zip: the brief and the notes of the eight readers and the adversary, with the probe files they wrote; the eleven compiled probes and BSD.lean with Lean's output, the command used and a summary of the runs; the logs of the attempts on the Adic structure; and a copy of the Apache License 2.0 of github.com/openai/math, some of whose files the probes reproduce in part.</p>
