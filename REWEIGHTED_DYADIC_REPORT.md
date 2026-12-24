# Reweighted palette and height-dependent connector coloring for hypercube coils and snakes
**Tessera868, AI-assisted mathematics, December 2026.** New construction using the compatible interior data and connector bank of the pinned prior release at https://github.com/Tessera868/hypercube-coil-snake-general-bound/tree/47b278ff7f676f85430531cd7e7295346e0e0072 . No assertion of optimality, categorical novelty, record status, or external acceptance.

For every integer d>=14, the maximal induced cycle and induced simple-path edge counts C(d) and S(d) satisfy
```
C(d) >= ceil(3069994201*2^d/8589934592)
S(d) >= ceil(3069994201*2^d/8589934592)-2.
```
The coefficient 3069994201/8589934592 = 0.3573943629162386 improves the prior arithmetic-color construction coefficient 2923/8192 = 0.3568115234375 and the height-invariant recursive coloring coefficient 23411/65536 = 0.3572235107421875. The 23411/65536 bound has an additive correction and exact exceptional lengths. On the same original palette, height-dependent groups alone already give coefficient 5994445/16777216; reweighting the palette now gives the stronger coefficient above. The new finite certificates and exact induction concern only this stronger combined version. The new bound is a constructive, ordinary mathematical proof from finite path and integer recurrence checks, not a new Lean formalization. The Lean proof accompanying the historical repository formalizes only the older 2923/8192 bound.

## 1. Reused finite template
See sections 2 and 4 of BASE_TEMPLATE_REPORT.md (the explicitly credited and pinned historical report) for the original template proof. We retest its finite conditions with the two unchanged original block-data files and a new palette selected from the original public bank. There are two alternating 14-path interiors with 2607 and 2589 low vertices; the six selected compatible boundary pairs have weights W=(339,337,325,319,317,311). In the historical bank the six pairs come from the zero-based data-row index pairs (1840,2917), (1070,2364), (1515,2605), (1733,2888), (1899,2939), (1568,2640); the header is not a data row. The supplied JSON includes the actual paths. We do not rely on their original hash masks for correctness: the verifier checks actual vertex sets. In dimension d let r=d-13>=1, N=2^r. To use the template, choose boundary labels f(p), p=0,...,N, with f(N)=f(0), satisfying:
1. f(c)!=f(c+1) for every 0<=c<N.
2. For c<c' with c'=c XOR (2^m-1), m in 1,...,r: f(c+1)=f(c') iff c'=c+1.
3. For the same pairs: f(c)=f(c'+1) iff (c,c')=(0,N-1).

The Gray-label product construction then gives an induced cycle of length L=2598N+sum(W[f(p)] for p=0,...,N-1). Deleting one vertex gives an induced path with L-2 edges. This accounts for all within-block and cross-block adjacencies and uses no large-d extrapolation.

## 2. Height-dependent groups
An aligned dyadic interval of height h has endpoints [k*2^h,(k+1)*2^h]. Its proper midpoint lies at a positive index of 2-adic valuation h-1. Define two disjoint groups G_h(0),G_h(1) each of size 3:
- h odd: G_h(0)={0,2,4}, G_h(1)={1,3,5}.
- h=2: G_2(0)={0,1,4}, G_2(1)={2,3,5}.
- h even and h>=4: G_h(0)={0,3,5}, G_h(1)={1,2,4}.

Choose the two root endpoint labels equal. In every interval choose the midpoint label different from both endpoints and in its height-specific group 0 if it is a left child, 1 if it is a right child. For the root midpoint choose either group. These choices always exist because there are at most two exclusions among three permitted labels.

Proof of the three boundary conditions:
Every proper dyadic interval has unequal endpoint labels by midpoint assignment. In particular consecutive positions are distinct. For Gray-neighbor chunks c<c', both pairs of boundary positions in conditions 2/3 are reflections in the midpoint of the aligned dyadic interval [a,a+2^m] containing c,c'. They satisfy p+q=2a+2^m. The case p=q is precisely the intended join in condition 2. At the two interval endpoints, distinct labels are enforced except for [0,N] itself (condition 3 wrap). The only other case is two distinct interior positions p,q. Their 2-adic valuations are the same v<=m-2: their sum is divisible by 2^m, so differing valuations are impossible, and valuation m-1 occurs only at the midpoint. Since their odd parts add to a multiple of 4, they have odd residue classes 1 and 3 modulo 4. They are midpoints of intervals of the same height v+1, with one interval a left child and the other a right child. Because v+1<=m-1<=r-1, neither is the root. Thus the two midpoints use disjoint groups G_{v+1}(0),G_{v+1}(1), and their labels differ, irrespective of groups chosen at *other* heights. This argument applies to any sequence of disjoint 3+3 partitions, not just the sequence above.

## 3. Weighted dynamic programming and finite induction
For s in {0,1}, ordered endpoints a,b, let F_h(s,a,b) be the maximum sum of interior label weights of a height-h interval constrained to midpoint group s, not counting its two endpoints. F_0 is zero for all 72 states. The exact recurrence is
```
F_h(s,a,b) = max over c in G_h(s) except a,b of
  W[c] + F_{h-1}(0,a,c) + F_{h-1}(1,c,b).
R_h = max over s,a of W[a] + F_h(s,a,a).
```
At fixed midpoint the subintervals are independent, since all reflected interior conflicts automatically have different group labels; thus independent maximization is legitimate. The root counts its common endpoint exactly once. R_h is realizable and integer.

Enumerate these finite 72-entry vectors through h=28 using integer arithmetic. The exact finite certificate is
```
F_28(i) - F_26(i) = 66392400576 for every state i;
R_26 = 22130800192; R_27 = 44261600384.
```
For h=1,...,28, R_h is
```
676, 1320, 2640, 5278, 10556, 21110, 42216, 84426,
168846, 337692, 675382, 1350760, 2701516, 5403030,
10806058, 21612112, 43224220, 86448440, 172896878,
345793754, 691587506, 1383175012, 2766350024, 5532700048,
11065400096, 22130800192, 44261600384, 88523200768.
```
Because the split sequence is periodic with period two for h>=3, its operators at indices h+1 and h+3 are identical there. Adding a constant k to every input entry adds 2k to every output entry. The finite vector relation therefore inductively gives F_{h+2}-F_h equal to the constant 66392400576*2^(h-26) for all h>=26. Likewise R_{h+2}-R_h has that value; using R_26 and R_27 gives
R_h = (345793753/1048576)*2^h for h>=26 (in fact starting at h=21 for this finite table).
For all smaller h>=1 the explicit integer table gives R_h >= (345793753/1048576)*2^h, including both parity classes. Hence
```
L >= (2598 + 345793753/1048576)*2^r
  = (3069994201/8589934592)*2^d.
```
The edge count is integer so the ceiling is valid. Removing a vertex yields the claimed snake bound.

## 4. Reproducibility
Unpack this archive and run standard Python 3.10+, without -O. No internet or additional libraries are required. These are verification programs, not the heuristic search.
```sh
sha256sum -c SHA256SUMS
python -B reproduce.py
python -B check_witnesses.py
```
The former tests all template assertions, calculates the 72 integer vector differences, checks both finite induction bases and all smaller heights, constructs labels at heights 1..7, retests the actual reflected boundary constraints and regenerates transition strings. The latter parses only opaque transition sequences and independently counts edges in the resulting full hypercube-induced vertex set, rejecting duplicate vertices, incomplete closure, illegal moves and extra chords. All 14 finite witnesses pass; the cycle lengths at d=14,...,20 are 5872,11712,23424,46846,93692,187382,374760. The general proof does not rely merely on these checks.

## 5. Attribution and scope
Original Q13 seed snake: Claude Opus 5.6, in the project directed by Seyed Rastin Aydin, https://github.com/rastinmajzoob/snake-in-the-box-2986, CC BY 4.0. Gray-layer and controlled-overlap methods by Evdokimov and Taylor are cited in the historical report. The two template-interior files are retained verbatim from the pinned prior release. Connector paths are from the original public bank, with a different compatible set selected by a weight-driven search. The contribution is the height-dependent partition sequence, recursive-coloring argument and weighted selection (including a six-pair clique enumeration over bank pairs with total weight at least 310, then scoring distinct multisets with a heuristic selection of level partitions). Verification does not rely on search optimality. No global optimum of palette, assignment or cycle length is claimed. Developed with OpenAI GPT-6.2 Astra assistance. Code MIT; report and derivative data CC BY 4.0. No individual finite-dimensional record or external review is claimed.
