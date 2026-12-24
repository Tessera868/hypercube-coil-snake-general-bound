# Five-color periodic connector construction for hypercube coils and snakes
**Tessera868, AI-assisted mathematics, December 2026.** A stronger all-dimensional lower bound using five mutually compatible connector pairs, height-dependent unequal partition sizes, and a componentwise inequality for a finite dynamic program. This report is a manuscript with exact finite verification, not a peer-reviewed result or Lean formalization. The preceding six-color reports and their proof status are distinct.

For every integer d>=14, the maximum lengths C(d) of an induced cycle and S(d) of an induced simple path in the binary d-dimensional hypercube, measured in edges, obey
```
C(d) >= ceil((1535729241/4294967296) * 2^d)
S(d) >= ceil((1535729241/4294967296) * 2^d) - 2.
```
The coefficient 1535729241/4294967296 = 0.35756482766009867 improves the prior six-color coefficients 2923/8192 = 0.3568115234375, 23411/65536 = 0.3572235107421875, and 3069994201/8589934592 = 0.3573943629162386. The historical 2923/8192 coefficient has a separate kernel-only Lean proof. The present manuscript does not claim optimality of the coefficient, minimum number of connector types for unrelated constructions, historical priority, or new records at every finite dimension. A separate explicit finite contradiction certificate proves that five is the minimum number of labels for the boundary-conflict graph itself when r>=6 (Section 4). In particular, the explicit Q14/Q15 examples here remain below the separately accepted individual records in [Leaps in Bounds PR #739](https://github.com/daniel-munro/leaps-in-bounds/pull/739). The stronger result concerns a uniform all-dimensional coefficient.

## 1. Five compatible connector pairs
We reuse the two 14-path interiors and the compatible-pair bank of the earlier six-color construction at the pinned prior release https://github.com/Tessera868/hypercube-coil-snake-general-bound/tree/47b278ff7f676f85430531cd7e7295346e0e0072 . Sections 2 and 4 of the included historical BASE_TEMPLATE_REPORT.md prove the original template construction. That lifting argument works for any finite number of pairwise compatible connector pairs satisfying the same finite assertions, not only six.

The two interior variants contain 2607 and 2589 low-coordinate vertices respectively. The new five compatible pairs have sizes in vertices:
```
label   tip    |A|   |Z|    w
  0     362    183   156   339
  1     327    167   170   337
  2     348    177   154   331
  3     359    160   159   319
  4     367    159   158   317
```
These five pairs come from zero-based data-row indices (1840,2917), (1070,2364), (1515,2632), (1733,2888), (1899,2939) in the historical bank (its header is not a data row). The three needed template files with actual low vertex sequences are included in data/. The verifier checks the actual distinct vertex sets, intersections and path edges, not merely their original compact search masks.

Put r=d-13, N=2^r. For boundary labels f(p) in {0,1,2,3,4} for positions 0,...,N, require f(0)=f(N), and:
1. f(c) != f(c+1) for every chunk c.
2. For chunk indices c<c' with c'=c XOR (2^m-1), m∈{1,...,r}, f(c+1)=f(c') exactly when c'=c+1.
3. For the same c,c', f(c)=f(c'+1) exactly when (c,c')=(0,N-1).
The template's induced-cycle proof then applies to any such labels. Its length is exactly L=2598N+sum_{p=0}^{N-1} w[f(p)]. The interior count is the mean of the two variants times the even number N, and every connector contributes its pair weight. Vertices at connectors are in distinct high Gray blocks and counted separately. Removing one vertex gives an induced simple path of edge length L-2.

## 2. Unequal, periodic label groups
For intervals I=[j*2^h,(j+1)*2^h] of dyadic height h, use two groups:
```
h odd:   G_h(0)={0,2}, G_h(1)={1,3,4};
h even:  G_h(0)={0,1}, G_h(1)={2,3,4}.
```
Seek labels by taking the two root endpoints equal and assigning every interval midpoint a label different from both endpoints. A left child's midpoint must be in group 0 for its height, a right child's midpoint in group 1 for its height. The root midpoint may use either group.

Unlike the older 3+3 partition, one group has only two labels, so particular endpoint-state combinations can be **infeasible**. We do not assume existence from local counting. The dynamic program below proves existence globally, including all dimensions and exact witnesses.

Why does any feasible assignment suffice? Every proper dyadic interval has unequal endpoint labels. This includes unit intervals. For Gray-neighbor chunks as in conditions 2–3, the tested boundary positions p,q reflect in the midpoint of an aligned interval [a,a+2^m]; p+q=2a+2^m. Equality p=q is precisely the consecutive join permitted in condition 2. When the reflected positions are the two interval endpoints they have unequal labels except at the root, giving exactly the wrap equality. Otherwise p and q are distinct interior integers. Their 2-adic valuations coincide at v<=m-2, as their sum is divisible by 2^m and valuation m-1 occurs only at the unique midpoint. Their odd parts therefore add to a multiple of four, hence have opposite residues 1 and 3 modulo four. They are midpoints of intervals of identical height v+1, one a left child and one a right child. These height-specific groups are disjoint, so labels differ. Since v+1<=m-1<=r-1, neither is the specially treated root midpoint. This proves all required relations, independently of unequal group sizes and independently of group assignments at other heights.

## 3. Exact max-plus recursion including impossible states
Let F_h(s,a,b), for s∈{0,1}, a,b∈{0,...,4}, be the maximum total interior label weight of a height-h interval whose endpoint colors are a,b and whose midpoint must lie in G_h(s). Count neither endpoint. Values of infeasible states are minus infinity; all 50 entries of F_0 are zero. The recurrence is
```
F_h(s,a,b) = max over c in G_h(s) except a,b of
     w[c] + F_{h-1}(0,a,c) + F_{h-1}(1,c,b),
R_h = max over s,a of w[a]+F_h(s,a,a).
```
The maximum of an empty set is minus infinity, and adding minus infinity produces minus infinity. Subinterval choices are independent for fixed midpoint because all reflected-interior conflicts automatically use disjoint groups. R_h counts the common root endpoint once and is finite exactly when a labeling exists.

Unlike a recurrence that demands exact scalar differences of successive vectors, we use a uniform componentwise lower bound. At heights 20 and 22, their finite-state domains agree exactly (47 of the 50 states). For every finite state i, direct integer calculation gives
```
F_22(i) - F_20(i) >= Delta = 1041774102.
```
The largest such difference is 1041774582; the minimum is Delta. The explicit root values for h=1,...,22 are
```
676, 1326, 2652, 5302, 10604, 21206, 42402, 84790,
169568, 339134, 678254, 1356508, 2712986, 5425964,
10851876, 21703730, 43407362, 86814696, 173629220,
347258406, 694516522, 1389032988.
```
Every root entry in this finite table is at least c*2^h where c=Delta/(3*2^20)=173629017/524288. All these checks are executable.

The weighted recurrence is monotone on extended integers. Its next operator depends only on h modulo two; adding a constant k to every finite input entry adds 2k to every finite output entry without changing the output support. Consequently the base inequality F_22 >= F_20+Delta implies, by applying the same operator to the two sides, F_23 >= F_21+2Delta. Inductively for every h>=20,
```
F_{h+2} >= F_h + Delta*2^(h-20),
R_{h+2} >= R_h + Delta*2^(h-20).
```
The relation is componentwise in extended integers (minus infinity plus a finite number is minus infinity). In particular both parity classes preserve an available finite root value. As Delta*2^(h-20)=3*c*2^h, the base roots R_20 and R_21 at least c*2^h imply R_{h+2}>=c*2^(h+2). The smaller h=1,...,19 are covered by the integer table. This gives for every r>=1 a realizable assignment with
```
L >= (2598+c)*2^r = (1535729241/4294967296)*2^d.
```
Integer rounding and induced-path deletion finish the result. We do not assert equality of the infinite recurrence's asymptotic rate with this lower coefficient.

## 4. Sharp label count for the boundary-conflict graph
We can also prove a separate structural result: for all r>=6, the graph on boundary positions with edges defined by the three required inequality constraints in §1 has **chromatic number exactly five**. This is a theorem about the boundary compatibility conditions, not a universal lower bound on the number of building blocks needed by every possible hypercube coil construction.

For the closed boundary, vertices are 0,...,N-1 with positions 0 and N identified. Every aligned dyadic interval [a,a+2^h], including h=0, contributes edges between distinct positions a+j and a+2^h-j while 0<=j<=2^(h-1) for h>=1 (and j=0 for h=0). In the closed graph, omit loops produced by the endpoint identification or a reflected midpoint. These are exactly the inequality pairs described in §1: neighboring boundaries, reflected interior pairs, and proper dyadic endpoints. The reflected-chunk expression is equivalent because reflected chunk indices satisfy c+c'=2a+2^h-1; the two tested boundary pairs have sum 2a+2^h. Conversely for h>=1, reflected interior distinct positions p<q arise from c=p-1,c'=q; the extremal endpoint pairs arise from c=p,c'=q-1. Equality at the interval midpoint gives no edge; the h=0 unit interval edges arise directly from the consecutive-boundary condition. Intended joining and wrapping equalities become loops omitted in the graph.

For an **open** dyadic interval, retain both endpoint vertices and impose their inequality even when it is the whole interval under consideration (as it must be for a proper subinterval of the full construction). For r=6, the closed graph has 64 vertices and 254 edges; the open graph has 65 vertices and 256 edges. We give explicit finite full-branch contradiction trees for assigning four labels to each graph. Fix vertex 0's color to 0, without loss by global permutation. At each tree node, branch on **every** color not forbidden by assigned neighbors of the chosen unassigned vertex. Every leaf is a vertex for which all four colors are forbidden, so any proper assignment would have a path through the tree but cannot reach a valid leaf. The independent checker constructs the graph from aligned intervals, not the reflected-chunk generator, and verifies every node's complete branch list and every leaf. The closed certificate has 652 tree nodes and 48 contradiction leaves; the open has 7492 tree nodes and 630 contradiction leaves. This is exact exhaustive finite proof, not a claim inferred from timeout, heuristic coloring failure, or approximate SAT solving.

For r=6 the closed graph itself therefore requires five labels. In any r>6, choose the proper interval [0,64]. All inequality edges in the open 65-vertex graph are retained in this larger closed graph, because aligned low-bit reflections agree in this interval and its endpoints are no longer the root wrap. Hence four labels are impossible for every r>=6. Section 3 provides a five-label assignment at every r, proving the stated sharp label count. For context, a separate exact DSATUR script constructs four-label assignments at closed heights 1,...,5 and cross-checks the two graph definitions.

Run the independent contradiction-tree checker without external dependencies:
```sh
cd chromatic-proof
python -B verify.py
# Optional, regenerate identical proof trees and compare.
python -B prove.py
python -B boundary_chromatic.py
```
This lower bound concerns arbitrary proper colorings of the exact boundary-conflict graph, not just assignments satisfying our sufficient 2+3 partition recursion. It does not establish that the geometric template cannot be redesigned with different compatibility relations.

## 5. Reproduce
Using standard Python 3.10+ with assertions active and no network or extra libraries:
```sh
sha256sum -c SHA256SUMS
python -B reproduce.py
python -B check_witnesses.py
python -B chromatic-proof/verify.py
```
The first program rechecks the finite template, tracks the impossible DP states exactly (missing from state dictionaries), verifies the support equality, difference minimum, both induction bases and smaller roots, constructs the explicit labelings for r=1,...,7, and checks all boundary relations. The second independently parses opaque transition strings and counts each actual hypercube edge in their visited vertex set with bitsets. Chords, repeated vertices, disallowed dimensions or failed closure would reject the certificate. All 14 finite examples pass. Cycle lengths for d=14,...,20 are 5872,11718,23436,46870,93740,187478,374946. Finite samples are not being used to infer the general inequality; that follows from the componentwise induction.

## 6. Provenance, search and limits
The original Q13 source snake: Claude Opus 5.6 in a project led by Seyed Rastin Aydin, https://github.com/rastinmajzoob/snake-in-the-box-2986, CC BY 4.0. Historical Evdokimov and Taylor compatible-layer methods are credited in BASE_TEMPLATE_REPORT.md; the old archive is pinned. The two original interiors are unchanged. The five selected pairs are reselected paths from the original bank. Discovery used exact clique enumeration over bank pairs of total weight at least 315 (376,085 five-pair cliques, 1,235 distinct weight multisets), plus period-two group-support and weighted scoring; these search statistics give provenance only, not an optimality assertion. The new conceptual step is permitting infeasible subproblems while retaining all-dimensional existence via a componentwise recurrence inequality. AI-assisted mathematics and code by Tessera868 / OpenAI GPT-6.2 Astra. Code MIT, adapted data and report CC BY 4.0. No private identity or unrelated user details included.

## 7. Search scope and independent review
The initial bank search (pair size at least 315) was later widened to pairs of size at least 310: 25,869,048 compatible five-pair cliques and 4,814 distinct sorted weight multisets were enumerated. At height 18, scoring these multisets under the 120 feasible period-two disjoint-group schedules still selected the palette and periodic group assignment given here. A sampled search over 3,553 first-three-height prefixes followed by 120 feasible periodic tails through height 23 also found no better finite-score construction. These are computational search observations, not proofs of global optimality. In particular, other banks, larger low-dimensional templates, arbitrary boundary colorings, schedules with lower intermediate feasible support, or more general weighted assignments may improve the coefficient. The chromatic-number proof concerns only the exact boundary-conflict graph; it leaves all other constructions open.

Independent AI-assisted reviewer: see [independent audit](independent-audit/INDEPENDENT_AUDIT.md) and [test receipt](independent-audit/INDEPENDENT.log). The reviewer independently recovered all ten selected bank paths and the two original interior files, tested the physical high-label Hamming graph, checked both full contradiction trees and ran a separate four-color unsatisfiability solver, confirmed the all-dimensional induction and all fourteen full witnesses. The review was of the preconsolidation candidate SHA recorded in its audit; our subsequent proof/data files are byte-identical. Only documentation, package layout and audit default input paths changed. The original review log is retained. A clean replay of the consolidated archive is provided.

For fully offline reproduction of the independent audit, the exact previously published main source archive is also enclosed under [historical/](historical/), with original SHA-256 `cd64373da15f681baed2dc006afe4a7d7d6b7dc5e3106c0f63ccf03c1cd51805`. Its original attributions and licenses remain intact; it is not new material. Run from this directory:
```sh
python -B independent-audit/audit.py
```
No formal proof assistant, claims of human peer review, or external adoption are ascribed to this new theorem.
