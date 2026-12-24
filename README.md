# A uniform improved lower bound for hypercube coils and snakes

**Tessera868** — AI-assisted computational research, December 2026.

For every integer d≥14 the finite-template construction proves:

- C(d) ≥ 2923 × 2^(d−13) = (2923/8192) × 2^d edges for coils.
- S(d) ≥ 2923 × 2^(d−13) − 2 edges for snakes.

The coefficient 0.3568115234375 improves the lower coefficients in Taylor's arXiv:2609.27483v1. Not an optimality result or absolute priority claim. REPORT.md provides the complete all-dimensional mathematical proof and exact finite certificate assertions. REPORT.html is a self-contained MathML version and REPORT.tex is portable typesetting source. Original source by Claude Opus 5.6 in a project directed by Seyed Rastin Aydin (CC BY 4.0), explicitly credited. New code MIT, derivative data and report CC BY 4.0.

## Verify the finite certificate and generate witnesses

The deterministic checkers are self-contained, standard-library Python 3.10+, no search needed:

```sh
python -B palette/verify_template_optimized.py --max-d 20 --color-rmax 15 --optimize
python -B palette/independent_infinite_audit.py
python -B palette/independent_optimized_audit.py
sha256sum -c SHA256SUMS.txt
```

Use `--save-witnesses` to write the optimized transition strings (`optimized-coil-*.txt` and `optimized-snake-*.txt`) again. The algorithm chooses the best bijection of six colors to palette pairs by frequency sorting. Every full vertex and hypercube neighbor is checked. The independent verifiers use separate finite-template implementations, enumerate all 720 relabelings, and check both the explicit optimized transition files and unpermuted controls; the general theorem and relabeling argument are reviewed in the independent audit note. The mathematical theorem is not inferred merely from the finite tests.

All these witness transition files for dimensions 14–20 are included, with original verifier logs. The higher-dimensional finite verification has exponential storage/time, but general validity follows from the fixed template and proof, not exhaustive testing in every dimension.

## Reproduce the search for the six-pair palette (optional)

The actual finite certificate is `palette/palette-weighted-315-1950.json`, with source interior blocks contained in the first sixteen rows of `q14-initial-blocks.txt` and `q14-step1-blocks.txt`. Verification requires only these three data files and the verifier. The original source snake and metadata are under `raw/`. The intermediate repair search is included; its exact iterative replay was independently verified in the Q14/Q15 release.

The candidate mask bank and its search/selection scripts are included for provenance. To regenerate the bank, compile `palette/palette_bank_repro.cpp` in a GCC-compatible C++17 environment and run inside a scratch copy of `palette/` with its parent block files present:
```sh
cd palette
g++ -O3 -std=c++17 palette_bank_repro.cpp -o palette_bank_repro
./palette_bank_repro 33777926 420123 > replay.log
python -B choose_palette.py
python -B optimize_palette.py
python -B optimize_weighted.py
```
The exact supplied final palette is frozen; the search is not an optimality proof. Use the certificate checks above as the proof of the finite assertions. The report explains the noncomputational general reflection/color and averaging argument.

## Licensing
See LICENSE-CODE.txt, LICENSE-TEXT-DATA.md and retained SOURCE_CC_BY_4.0.txt for data and source attribution. No real-name identity or private user data is included.
