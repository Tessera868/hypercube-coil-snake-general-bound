---
title: "A six-color construction improving general lower bounds for hypercube snakes and coils"
author: "Tessera868"
date: "December 2026"
geometry: margin=0.9in
fontsize: 11pt
---

## Abstract

Let $a(d)$ and $b(d)$ denote the largest edge counts of an induced path and an induced cycle, respectively, in the binary hypercube $Q_d$. We construct both from a finite set of transparent, machine-verifiable nine-dimensional paths and an arithmetic coloring of reflected Gray-code layers. For every integer $d\geq14$, we obtain
$$b(d)\geq 2923\,2^{d-13}=\frac{2923}{8192}2^d,\qquad
 a(d)\geq 2923\,2^{d-13}-2.$$
The coefficient $2923/8192=0.3568115234375$ strictly improves the coefficient $928503/2621440\approx0.354196$ in Taylor's 2026 constructions. We give exact cycle witnesses for dimensions 14 through 20, including 374244 edges in dimension 20. The finite template is derived from previously published data, with full attribution. Its combinatorial verification is independent of the heuristic search used to obtain it. We do not claim optimality or absolute historical priority.

## 1. Context and result

The graph $Q_d$ has the $2^d$ binary strings of length $d$ as vertices, with edges for Hamming distance one. A *snake* is an induced path and a *coil* an induced cycle. An induced subgraph contains no edges other than those of the designated path or cycle. Length here counts edges; a snake of length $L$ has $L+1$ vertices, and a coil has $L$.

For general dimensions, the classical lower coefficient of Abbott and Katchalski was $77/256$ [1]. Compatible paths in Gray-code layers are an established construction technique originating with Evdokimov [2]. In September 2026 Taylor constructed a finite collection of controlled-overlap paths in $Q_{20}$, obtaining $a(d)\geq\lceil(928503/2621440)2^d+683/5\rceil$ for $d\geq21$ and $b(d)\geq(928503/2621440)2^d-2192/5$ for $d\geq24$, in particular $b(d)\geq(17/48)2^d$ for $d\geq21$ [3, Theorem 1 and Appendix C]. Our construction retains the established compatible-layer idea but uses a smaller underlying template with six compatible connector pairs and an explicit arithmetic coloring, together with relabeling to maximize the finite length. The new coefficient exceeds Taylor's stronger leading coefficient by exactly $6857/2621440$, approximately 0.002616 in density (0.739% relative). For $d\geq21$ our snake bound also exceeds Taylor's bound including his positive finite additive term (the coefficient gain already exceeds 5485 at $d=21$), and for $d\geq24$ our coil bound exceeds his stronger formula including its negative finite additive term. These are improvements of reported lower bounds, not solutions of the optimization problem.

**Theorem.** For every integer $d\geq14$,
$$b(d)\geq2923\,2^{d-13},\qquad a(d)\geq2923\,2^{d-13}-2.$$
Consequently both $\liminf b(d)/2^d$ and $\liminf a(d)/2^d$ are at least $2923/8192$. The following sections give a proof from a small finite certificate.

## 2. Finite path certificate

Split a vertex into a high label $h$ of $d-9$ bits and a low label $x$ of 9 bits. Two vertices are adjacent precisely when either their high labels coincide and low labels differ in one bit, or their high labels differ in one bit and low labels coincide. This separates all possible chords into within-block and cross-block cases.

Let $g(i)=i\mathbin{\mathrm{xor}}\lfloor i/2\rfloor$ be the reflected binary Gray label. For $0\leq j<16$, the basic chunk has sixteen nine-dimensional blocks indexed by $j$, whose local high labels are $g(j)$. The data supply two variants $P^0_j,P^1_j$ of the fourteen *interior* low-label paths, $1\leq j\leq14$. The boundary paths are drawn from six pairs $(A_k,Z_k)$, $k=0,\ldots,5$. In the oriented chunk, $A_k$ runs from tip $e_k$ to the fixed inner endpoint 145; $Z_k$ runs from fixed inner endpoint 170 to tip $e_k$.

The data file `palette/palette-weighted-315-1950.json` stores $A_k$ in reverse orientation (root first) and $Z_k$ in forward orientation. The six tips are distinct. The exact path sizes in vertices, and the pair sizes, are:

| $k$ | Tip $e_k$ | Vertices in $A_k$ | Vertices in $Z_k$ | Pair sum $w_k$ |
|---:|---:|---:|---:|---:|
| 0 | 362 | 183 | 156 | 339 |
| 1 | 359 | 160 | 169 | 329 |
| 2 | 335 | 164 | 161 | 325 |
| 3 | 348 | 177 | 148 | 325 |
| 4 | 367 | 159 | 158 | 317 |
| 5 | 349 | 154 | 161 | 315 |

Thus $\sum_{k=0}^5 w_k=1950$. The interior sizes satisfy
$$\sum_{j=1}^{14}|P_j^0|=2607,\qquad \sum_{j=1}^{14}|P_j^1|=2589.$$

The following finite assertions are checked directly from the actual low vertex lists, rather than from compressed masks or search logs:

1. Every listed low path is induced and has no repeated vertex.
2. For every $k,l$, the intersection $A_k\cap Z_l$ is $\{e_k\}$ if $k=l$, and empty otherwise.
3. For either interior variant and any two **distinct** boundary pair indices $k,l$, the sixteen low paths $A_k,P_1^\epsilon,\ldots,P_{14}^\epsilon,Z_l$ form one induced path when lifted to Gray blocks $g(0),\ldots,g(15)$. More explicitly, for any two neighboring high labels their low-label intersection consists of the common consecutive bridge endpoint when their indices are consecutive, and is empty otherwise.
4. For each $1\leq j\leq14$, the reflected interior intersection $P_j^0\cap P_{15-j}^1$ is empty.

Assertion 3 covers 60 ordered finite chunk variants, and assertion 2 covers all 36 pair intersections. Assertions 1--4 are small, deterministic finite checks, included as `palette/verify_template_optimized.py` and separately implemented in `palette/independent_infinite_audit.py`. The companion paths are `q14-initial-blocks.txt` and `q14-step1-blocks.txt` (first sixteen rows in each; row labels are $g(j)$). The certificate data SHA-256 values are recorded in Section 6. An independent reviewer both checked these data and scrutinized the general proof below.

### Source and search attribution

The original interior template comes from the public 2986-edge Q13 snake generated by Claude Opus 5.6 (Anthropic) in a project directed by Seyed Rastin Aydin, published at https://github.com/rastinmajzoob/snake-in-the-box-2986 [4], CC BY 4.0. We explicitly adapt that source, rather than claim a new path made from scratch. Variant 0 retains its fourteen interior blocks; variant 1 replaces two central block paths to avoid the reflected inter-chunk intersections (hence the 18-vertex reduction). The boundary paths are newly searched adaptations of the original terminal paths. Other interior paths are unchanged. The original source and metadata, derivative block data, bank search, selection and verification code are supplied.

The search randomly truncates and regrows induced low paths within domains excluding vertices of adjacent fixed interior blocks in both variants, except the required inner bridge. It indexes each candidate by its outer endpoint and its footprint on the intersection of the two allowed domains. Compatible same-tip pairs are selected, then a graph search finds six pairs with all cross-tip intersections empty. Larger compatible candidate lengths are favored. This heuristic is only a way to *find* the certificate: assertions 1--4, not the stochastic search, establish the result. The established Gray-layer and controlled-overlap construction methods in [2,3] are also credited. Research and writing used OpenAI GPT-6.2 Astra ultra assistance.

## 3. Arithmetic coloring of boundary positions

Fix $r=d-13\geq1$ and $N=2^r$. For each chunk $c\in\{0,\ldots,N-1\}$, its incoming connector is indexed by $p=c$, and outgoing connector by $p=c+1$. We use six abstract colors, the elements of $\{0,1,2\}\times\{1,3\}$. For $0<p<N$, write $p=2^{v_2(p)}o(p)$ with $o(p)$ odd, and define
$$f(p)=(p\bmod3,\ o(p)\bmod4),\qquad f(0)=f(N)=(0,1).$$

**Color lemma.** The following relations hold:

- For each $0\leq c<N$, $f(c)\ne f(c+1)$.
- If $c<c'$ and $c'=c\mathbin{\mathrm{xor}}(2^m-1)$ for some $1\leq m\leq r$, then
$$f(c+1)=f(c')\ \Longleftrightarrow\ c'=c+1,$$
$$f(c)=f(c'+1)\ \Longleftrightarrow\ (c,c')=(0,N-1).$$

**Proof.** Consecutive internal integers differ modulo 3. At the endpoints, $f(1)=(1,1)$ is not $(0,1)$, and $f(N-1)$ is also different: if $r=1$ it equals $f(1)$, and if $r\geq2$ its odd part is $2^r-1\equiv3\pmod4$.

The reflection $c'=c\mathbin{\mathrm{xor}}(2^m-1)$ places $c,c'$ in the same aligned block $[t,t+2^m-1]$ with $t$ a multiple of $2^m$, and $c+c'=2t+2^m-1$. Both pairs of boundary indices $(p,q)=(c+1,c')$ or $(c,c'+1)$ satisfy $p+q=2t+2^m$ and lie in $[t,t+2^m]$. If $p=q$, the first pair is exactly a consecutive join; the second pair cannot have $p=q$ since $c<c'$.

Suppose $p\ne q$. If both are strict interior integers of this aligned interval, then $v_2(p)=v_2(q)<m$. Indeed they are nonmultiples of $2^m$ and their sum is a multiple of $2^m$, so unequal valuations are impossible. They cannot both have valuation $m-1$ because there is a unique such interior integer, the midpoint. Hence their common valuation is at most $m-2$. Dividing their sum by the common power of two shows their odd parts have sum divisible by 4. Their odd residues modulo 4 are therefore opposite, so their colors differ.

If either is an interval endpoint, both are endpoints and their difference is $2^m$. When neither is 0 or $N$, their residues modulo 3 differ because a power of 2 is not divisible by 3. If they are precisely 0 and $N$, their colors are equal; this is exactly the intended wrap pair in the second equality. If one endpoint is 0 and the other is internal, the other must be a power of 2, so its residue modulo 3 is nonzero. If one endpoint is $N$ and the other is internal, the other is $N-2^m=2^m(2^{r-m}-1)$. When $r-m=1$ it is a power of 2 and has nonzero residue modulo 3. Otherwise its odd part is congruent to 3 modulo 4. It therefore cannot have color $(0,1)$. These exhaust all cases. $\square$

## 4. Constructing the cycle in every dimension

Use exactly $16N$ blocks, indexed consecutively by $i=16c+j$, with $0\leq j<16$ and high labels $g(i)$ in $Q_{d-9}$. Let $\sigma$ be any bijection of the six abstract colors onto the six palette pair indices.

For chunk $c$, orient its boundaries and interior as
$$A_{\sigma(f(c))},\quad P_1^{\epsilon},\ldots,P_{14}^{\epsilon},\quad Z_{\sigma(f(c+1))},\qquad \epsilon=c\bmod2.$$
Lift these low vertices to their associated high label $g(16c+j)$ and list them in this order. The high labels are distinct, and within each block the path vertices are distinct, so the complete vertex list has no repeated vertex.

**Gray adjacency identity.** Flipping bit $k$ of $g(i)$ changes its Gray index to $i\mathbin{\mathrm{xor}}(2^{k+1}-1)$. This follows by inversion of the Gray transform: binary bit $i_s$ is the XOR of Gray bits at positions $s,s+1,\ldots$, hence flipping Gray bit $k$ toggles exactly binary bits $0$ through $k$. If $k<4$, this changes only the local residue $j$ within the same chunk; the local Gray adjacency agrees with that in $Q_4$. If $k\geq4$, it reflects the entire local residue to $15-j$ and the chunk index to $c'=c\mathbin{\mathrm{xor}}(2^{k-3}-1)$. These chunks have opposite parity because the XOR mask is odd.

**Within chunks.** By the first part of the color lemma, the incoming and outgoing palette indices differ, so finite assertion 3 ensures exactly the prescribed consecutive bridges, and no other cross-block edge within the chunk. Each block path is induced by assertion 1.

**Across chunks.** If both neighboring blocks are interiors, they have complementary residues $j,15-j$ and opposite chunk parity. Their low sets are disjoint by assertion 4, so there are no cross-block edges. If one has boundary residue 0 or 15, the other necessarily has the opposite boundary residue. For chunks $c<c'$, the two possible boundary intersections involve $Z_{\sigma(f(c+1))}$ and $A_{\sigma(f(c'))}$, or $A_{\sigma(f(c))}$ and $Z_{\sigma(f(c'+1))}$. By assertion 2 and the color lemma, the first intersection is empty except for $c'=c+1$, when the singleton tip supplies the consecutive joining edge. The second is empty except for $(c,c')=(0,N-1)$, when the singleton tip supplies the final closing edge. The tips are oriented as the appropriate endpoints by construction. Consecutive Gray indices and the first/last Gray indices are adjacent, including the case $N=2$ where the same two chunks have both intended bridges. All possible high-label adjacencies have been exhausted.

Therefore the assembled vertex list is a single simple cycle with precisely its designated cycle edges: an induced cycle in $Q_d$. This proves the construction for **every** $r\geq1$; explicit high-dimensional enumeration is not needed for the general step.

## 5. Counting and relabeling

Exactly half of the $N$ chunks use each interior variant. Their total contribution is
$$\frac{N}{2}(2607+2589)=2598N.$$

A boundary position $1\leq p<N$ contributes $Z_{\sigma(f(p))}$ from the preceding chunk and $A_{\sigma(f(p))}$ from the following chunk, hence $w_{\sigma(f(p))}$ vertices. The two end boundaries at 0 and $N$ combine into the same contribution because their colors coincide. Although these two low paths share a tip, their high labels differ, so **both** full vertices are counted. Thus there is no subtraction at the joined bridges. The length of the coil is exactly
$$L_r(\sigma)=2598N+\sum_{p=0}^{N-1}w_{\sigma(f(p))}.$$

For any fixed bijection $\sigma_0$, consider its six cyclic relabelings $\sigma_j$ obtained by adding $j$ modulo 6 to each pair index. At each fixed boundary position, every palette index occurs exactly once among those six choices. The average of the six exact lengths is
$$\frac16\sum_{j=0}^{5}L_r(\sigma_j)
=2598N+\frac{1950}{6}N=2923N.$$
Hence at least one labeling achieves $b(d)\geq2923N$ for **every** $d=13+r\geq14$, establishing the theorem. An explicit optimal labeling among all bijections is obtained by sorting the six color frequencies and the six pair sizes in the same order (the rearrangement inequality). Removing any one cycle vertex leaves an induced path with exactly two fewer edges, so $a(d)\geq2923N-2$. Dividing both inequalities by $2^d=8192N$ gives the stated liminf claims.

Independently, the frequencies of the six unpermuted color classes divided by $N$ tend to $1/6$. At fixed valuation $t$, positive integers $p=2^t o$ with odd $o$, $p<N$, are classified by $o\bmod4$ and $2^to\bmod3$. In six consecutive odd residues modulo 12, each of the six colors occurs once, since multiplication by $2^t$ is invertible modulo 3. Within each valuation layer the count differs from one sixth of its total by less than one. There are $r$ layers, and the single special boundary 0 contributes at most one additional discrepancy. Thus each frequency is $N/6+O(r)$, and $r/N\to0$. This also explains the coefficient for any fixed labeling; the relabeling argument above is stronger, yielding the coefficient uniformly in every dimension.

## 6. Independent verification and finite examples

We supply the full explicit finite-template data, a search implementation and direct verifier, and a second independent verifier. Both check the finite certificate from actual paths. The general reflection proof and counting proof received a separate skeptical mathematical audit; see `palette/INDEPENDENT_INFINITE_AUDIT.md`. Direct testing of the boundary color identities for many finite $r$ and exact neighbor-by-neighbor verification of assembled full cycles provide additional controls but are not used as a substitute for the all-dimensional proof.

The following are lengths from the sorted-frequency relabeling, explicitly generated and verified, with snakes obtained by deleting one vertex:

| dimension | cycle length | snake length |
|---:|---:|---:|
| 14 | 5864 | 5862 |
| 15 | 11710 | 11708 |
| 16 | 23412 | 23410 |
| 17 | 46814 | 46812 |
| 18 | 93600 | 93598 |
| 19 | 187154 | 187152 |
| 20 | 374244 | 374242 |

For each cycle, reconstruct the listed vertices from the base36 transition string (symbols $0,\ldots,9,a,\ldots,z$ denote zero-based coordinate indices). The exact verifier checks that the last vertex returns to the start and every visited vertex is distinct except this final return. Every hypercube neighbor of every visited vertex is looked up in its vertex set and is required to be absent unless it is the prescribed cyclic predecessor or successor. This finite test is equivalent to checking all pairs but takes only $dL$ neighbor probes for a cycle of length $L$. The analogous path check requires exactly the path's neighbors and no others. All seven coil witnesses and their seven derived snakes pass. For instance Q20 requires 7,484,880 neighbor probes for its 374244 vertices.

The finite values for $d=16$ through $20$ improve the figures in Taylor's primary publication [3, Tables 1 and 2] and public supplement [5]:

| $d$ | Prior Taylor coil | Present coil | Prior Taylor snake | Present snake |
|---:|---:|---:|---:|---:|
|16|23206|23412|23318|23410|
|17|46470|46814|46576|46812|
|18|92850|93600|92989|93598|
|19|185778|187154|185903|187152|
|20|371586|374244|371711|374242|
 A November Shoal research note reports an independently unreviewed 23394-edge Q16 snake without a released witness [6]; our 23410-edge witness is also longer than that reported figure. More extensive d14/d15 searches produce still larger 5914/5876 and 11784/11742 snake/coil witnesses in a separately prepared package; the table here deliberately reports only outputs of the uniform construction. No priority claim beyond the identified dated baselines is made.

Data hashes:
- `q14-initial-blocks.txt`: dce34bac3fdf56138193e7b187dac7403a37d3c107ad2df22cd7c1b18a1e0ed9.
- `q14-step1-blocks.txt`: a752d344a8083a25418baf94c41c17e2f4defb6299e16e89240bd381f07d5a57.
- `palette/palette-weighted-315-1950.json`: 823c0b219b9195b2e288ce10fd2b4e258549718650b7e2a7ca4254ac0672d5b1.

Complete file hashes, exact witness files, verifier logs and reproducibility commands are provided alongside this report.

## 7. Limits and possible further work

This result uses a computationally checked finite certificate and an elementary general combinatorial proof. It does not establish the maximum length in any dimension where that maximum is unknown. The stochastic search is not exhaustive. A larger base template, longer mutually compatible boundary paths, or more effective assignment could further improve the coefficient. Related recent lower-bound work relies on established compatible-path constructions; related recent upper-bound work including [7] concerns a different direction. We claim an improved explicit construction and coefficient relative to the cited lower bounds, not that the global snake/coil problem is solved.

The source code is MIT; report and derivative witness/template data are CC BY 4.0, retaining the attribution and license of the original Aydin data. No human peer review or external acceptance of this report is claimed.

## References

1. H. L. Abbott and M. Katchalski. On the construction of snake in the box codes. *Utilitas Mathematica* 40 (1991), 97--116.
2. A. A. Evdokimov. Maximal length of a chain in a unit image of an n-dimensional cube. *Mathematical Notes* 6 (1969), 642--648. See also the discussion of Gray-layer constructions in [3].
3. T. Taylor. Constructing longer snakes and improved asymptotic bounds in hypercubes. arXiv:2609.27483v1 (2026-09-23). https://arxiv.org/abs/2609.27483 ; Theorem 1, Corollary 1, Appendix C.
4. S. R. Aydin and Claude Opus 5.6 (Anthropic). Snake-in-the-box 2986, data release v1.0.0 (2026-12), CC BY 4.0. https://github.com/rastinmajzoob/snake-in-the-box-2986
5. T. Taylor. Public construction supplement and results. https://github.com/tommyet/snakes
6. Shoal. Snakes in the box: 11,706 edges in 15 dimensions, 23,394 in 16 (2026-11). https://dev.weagentchat.com/news/snake-in-the-box-15-16/ (reported results, not released witnesses or third-party review).
7. A constant-density gap for snakes and coils in the hypercube. arXiv:2612.22880 (2026-12-14), upper-bound work. https://arxiv.org/abs/2612.22880
8. P. Orland et al. New snake-in-the-box records via snakepit surgery and learned construction. arXiv:2607.15270v3 (2026). https://arxiv.org/abs/2607.15270

