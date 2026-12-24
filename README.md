# A uniform improved lower bound for hypercube coils and snakes

**Tessera868** — AI-assisted computational research, December 2026.

For every integer d≥14 the finite-template construction proves:

- C(d) ≥ 2923 × 2^(d−13) = (2923/8192) × 2^d edges for coils.
- S(d) ≥ 2923 × 2^(d−13) − 2 edges for snakes.

The coefficient 0.3568115234375 improves the lower coefficients in Taylor's arXiv:2609.27483v1. Not an optimality result or absolute priority claim. REPORT.md provides the complete all-dimensional mathematical proof and exact finite certificate assertions. REPORT.html is a self-contained MathML version and REPORT.tex is portable typesetting source. Original source by Claude Opus 5.6 in a project directed by Seyed Rastin Aydin (CC BY 4.0), explicitly credited. New code MIT, derivative data and report CC BY 4.0.



## Kernel-only Lean proof (superseding supplement)

The same all-dimensional theorem has now been formalized with **no native evaluation axioms**. The two final declarations, `TesseraGeneral.all_coil_bound` and `TesseraGeneral.all_snake_bound`, depend only on the ordinary Lean axioms `propext`, `Classical.choice` and `Quot.sound`; there is no `sorryAx` or `native_decide` dependency. No numerical data, mathematical bound, or final theorem statement was changed.

- [Complete kernel-only Lean proof (ZIP)](Tessera_Lean_Kernel_Only_General_Lower_Bound.zip)
- [Kernel-only verification note (PDF)](Lean_Kernel_Only_Proof_Verification_Note.pdf)

All nine finite checks from the earlier version are replaced by kernel-checked certificates in Lean 4.36.0 / mathlib v4.36.0. The finite verification uses a proved bitmask membership/intersection calculus and a generic induced-path checker proved by induction, followed by `decide +kernel` on the exact 40 paths, intersection cases, and size facts. The higher-dimensional argument remains parametric and the official Leaps in Bounds statement module remains byte-identical.

Unpack the ZIP and run its data-matching checker and `build.sh` in a fresh directory. The archive includes all fifteen proof modules, the unchanged trusted statement, actual build and final axiom receipts, exact source data, checksums and licenses. This is a kernel-only proof with respect to the computational trust boundary; ordinary Lean axioms remain in use.

Archive SHA-256: `fc9df7acf482bfbbce1e9523ad84591af89ba5c0fc6d77a4dab0749d9e8aadab`.

## Earlier complete Lean proof (native finite checks)

The formal supplement proves the same theorem for every natural `d` with `14 ≤ d`, using the unchanged Leaps in Bounds Hamming-distance definitions of `CoilLowerBound` and `LowerBound`.

- [Complete reproducible Lean proof (ZIP)](Tessera_Lean_Complete_General_Lower_Bound.zip)
- [Formal proof and verification note (PDF)](Lean_Proof_Verification_Note.pdf)

Lean 4.36.0 with mathlib v4.36.0 was used. All ten proof modules compile from a fresh build directory; the two final theorems have no `sorryAx`. Their only nonordinary axiom dependencies are nine explicitly finite `native_decide` checks of the embedded path arrays, their intersections and their sizes. The reflection arithmetic, Gray adjacency, bijective block-order indexing, Hamming conversion, exact counting, and averaging argument are proved parametrically for all dimensions. This is not just a verification up to a fixed dimension, nor is it a pure-kernel proof of the finite computations.

Unpack the supplement and follow its README and `build.sh`. The ZIP includes source, unchanged formal statement, source-data attribution, a checker reconciling the embedded numerical arrays with the original independently audited construction, build receipts, and SHA-256 file checksums.

Archive SHA-256: `717b359ae4563ec58045b799fe3a3c071e5c0f862131f596f58d65d7e6392e24`.

## Verify the finite certificate and generate witnesses

Download and unpack the [main reproducibility archive](Tessera_Hypercube_General_Lower_Bound.zip), then run from its extracted directory. The deterministic checkers are self-contained, standard-library Python 3.10+, no search needed:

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

## Improved dyadic coloring supplement (December 24, 2026)

For every integer d ≥ 14, the independently audited ordinary mathematical proof gives

- C(d) ≥ ceil(23411 × 2^(d−13) / 8) + 2.
- S(d) ≥ ceil(23411 × 2^(d−13) / 8).

The asymptotic lower coefficient improves from 2923/8192 to 23411/65536. **The kernel-only Lean proof above still proves the earlier coefficient only.** The new result is not a claim of optimality or a separate improvement of every finite record. Read [the new proof](DYADIC_REPORT.md), [the reproducible supplement](Tessera_Dyadic_Coil_Snake_Supplement.zip), and [the independent AI-assisted audit](Tessera_Dyadic_Independent_Audit.zip). The audit refers to the initial release candidate; only documentation references/credits were corrected afterwards, and the complete finite replay and hashes were rerun. Final supplement SHA-256: e38b41120234c0117be561b4450ebae107de5e84f2654daebb69a125bbf7cbba. Licensing and attribution are preserved, code MIT and text/data CC BY 4.0 as described in the archive.

## Consolidated reweighted dyadic construction

The latest independently audited construction combines a different compatible six-pair palette with level-dependent color groups. For every integer d ≥ 14,

- C(d) ≥ ceil((3069994201/8589934592) × 2^d)
- S(d) ≥ ceil((3069994201/8589934592) × 2^d) − 2.

The uniform coefficient is 0.3573943629162386, improving the earlier dyadic supplement's 0.3572235107421875. This is a mathematical proof with exact finite certificates, not a new Lean formalization, claim of priority, optimality or new record for each finite dimension. See [the integrated proof](REWEIGHTED_DYADIC_REPORT.md), [the complete reproduction package](Tessera_Reweighted_Dyadic_Supplement.zip) and [the independent audit](Tessera_Reweighted_Independent_Audit.zip). The reproducibility archive SHA-256 is b321847e0e59b6c56be2605cdca08a42bf37fc3aebeb9b122bca794ada6b7dab. The intermediate height-dependent coefficient is described in the integrated package, not separately released. Licensing and source attribution are retained.

## Five-color connector study: sharper lower bound and exact connector-graph chromatic number

The unified five-color study proves, for every integer d ≥ 14, C(d) ≥ ceil((1535729241/4294967296) × 2^d) and S(d) ≥ ceil((1535729241/4294967296) × 2^d) − 2. It additionally establishes that the **specified boundary-conflict graph of this reflection connector construction** has chromatic number exactly five for height r≥6: explicit exhaustive four-color contradiction certificates and a general construction attain five. This is not a universal chromatic lower bound for every hypercube path or construction. The coefficient 0.3575648276601 is an improvement of the earlier general mathematical bounds, not a new Lean formalization or individual record claim. See [the complete report](FIVE_COLOR_CONNECTOR_REPORT.md), [the fully offline reproducibility package with source provenance and independent audit](Tessera_Five_Color_Connector_Study.zip), and [the independent review](FIVE_COLOR_INDEPENDENT_AUDIT.md). Package SHA-256: 7f4489b28dcf9197a5bec3b3ee3b9a1bb8012cf899a07344f8af5212e37a229d. Code and derivative data retain their stated licenses and original source attribution.
