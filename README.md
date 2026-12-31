# A four-site purity obstruction for Clifford encodings of Example 73

**Dylan Taylor** · [ORCID 0009-0002-2407-2482](https://orcid.org/0009-0002-2407-2482) · Preprint v1.0.0 · 31 December 2026

[Read the 20-page paper](Example73.pdf) · [Read the Markdown source](Example73.md) · [Download the verification supplement](Example73_Supplement.zip) · [Download Theorem A data](AME84_Theorem_A_records.zip)

## Result

Take the five-qubit phase state Example 73, specified by mask 1478942, and eleven pure stabilizer ancillas. Apply any sixteen-qubit Clifford operation and group the outputs into eight pairs. **At least one four-site marginal has purity at least 9/2048.** The maximally mixed value is 8/2048. The gap rules out absolute maximal entanglement within this encoding family. The unrestricted AME(8,4) question lies outside the result.

The main theorem is Theorem 7.2 on page 18. The proof uses the additive stabilizer exclusion of [Ball, Moreno and Simoens](https://doi.org/10.1109/TIT.2024.3454480) and exact finite searches. Appendix A gives an additional check of that exclusion.

## Reproduce the calculations

Start in the repository root with Python 3.10 or later. The first three commands verify file integrity, extract the supplement and check the input and saved counts. The fourth checks the full data archive. Use a fresh checkout and leave assertions enabled.

~~~sh
shasum -a 256 -c SHA256SUMS
python3 -m zipfile -e Example73_Supplement.zip .
python3 -IB Example73_Supplement/check_release.py
python3 -IB Example73_Supplement/independent_A/src/records.py AME84_Theorem_A_records.zip
~~~

On Linux, sha256sum -c SHA256SUMS also works. The data ZIP uses LZMA compression. The Python verifier reads it directly. For manual extraction, use Python with the standard lzma module.

For the full proof replay, use GNU g++ with C++17 and an installed Lean 4.37.1 toolchain for the separate Lean checks. Adjust the GNU compiler name to match your installation.

~~~sh
cd Example73_Supplement
CXX=g++ JOBS=4 sh run.sh all
sh lean/run.sh
~~~

See the README inside the supplement for the macOS commands, resumable Theorem A search, alternative enumeration, positive controls, limitations and optional NumPy checks. The full proof search regenerates its inputs from the phase mask. The archived data are optional for this replay.

| Check | Result |
| --- | --- |
| Independent enumeration of logical five-spaces | 109,221,651 spaces, 352 admissible halves |
| Theorem A | 6,969,856 form tuples, 1,913,520 projected records, no affine lift survives |
| Theorem B | Nine ordinary cases and both exceptional branches have zero survivors |
| Lemma 3.2 | All 58,368 assignments left by deferring the edge veto fail both singleton conditions |
| Theorem C | Maximum capped score 98, required lower bound at least 102 where applicable |

## Evidence and scope

The supplement contains LaTeX and Markdown sources, C++ and Python programs, Lean files, comparison logs and integrity manifests. Lean verifies selected statements, some using native evaluation. The complete theorem also relies on the written reductions and exhaustive programs. Independent implementations test the same mathematics and can share assumptions.

Dylan Taylor directed the research. OpenAI Codex assisted with analysis, programming, verification and writing. Claude, Gemini and Grok provided AI-assisted reviews. The paper and supplement describe their contributions.

## Citation and reuse

Dylan Taylor (2026). *A four-site purity obstruction for Clifford encodings of Example 73*. Preprint, version 1.0.0. See [CITATION.cff](CITATION.cff).

The paper and original data are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The code uses the [MIT License](LICENSE). See [licensing details](LICENSING.md) for scope.
