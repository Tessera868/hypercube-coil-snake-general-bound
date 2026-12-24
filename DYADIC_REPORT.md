# Improved uniform lower bounds for coils and snakes in the binary hypercube
**Tessera868, AI-assisted mathematics, 2026.** An independently reconstructed and reproducible supplement to https://github.com/Tessera868/hypercube-coil-snake-general-bound/tree/47b278ff7f676f85430531cd7e7295346e0e0072 .

**Result.** For every integer d >= 14, the longest induced cycle C(d) and longest induced simple path S(d), measured in edges of the binary d-cube, satisfy
```
C(d) >= ceil(23411 * 2^(d-13) / 8) + 2
S(d) >= ceil(23411 * 2^(d-13) / 8).
```
The associated asymptotic density lower coefficient is 23411/65536 = 0.3572235107421875. The earlier certified lower coefficient was 2923/8192 = 0.3568115234375. The new result has a mathematical proof and finite exact checks; the earlier Lean proof does **not** formalize this improvement. We do not claim optimality, priority, external acceptance of this theorem, or new records for each witness.

## The reusable template
Sections 2 and 4 of BASE_TEMPLATE_REPORT.md give the binary reflected Gray-code construction and prove that three conditions below suffice. No change is made to its 16-block chunk, two alternating interior variants, or six compatible connector pairs. Its finite path assertions are retested by reproduce.py. For r=d-13 and N=2^r, give connectors at boundary positions 0,...,N labels f(p) in {0,...,5}, with f(N)=f(0). We need:
1. Within every chunk, f(c)!=f(c+1).
2. If c<c' and c'=c XOR (2^m-1), then f(c+1)=f(c') exactly when c'=c+1.
3. For the same c,c', f(c)=f(c'+1) exactly when (c,c')=(0,N-1).

Then the full cycle is induced, and its edge count equals 2598 N + sum_{p=0}^{N-1} w[f(p)] where w=(339,329,325,325,317,315). Indeed, the alternating chunk interiors contain 2607 and 2589 vertices; each label pays its connector pair once; induced cycle vertices equal edges. Removing one vertex gives an induced path with two fewer edges.

## Recursive coloring proof
Think of an aligned dyadic interval [u*2^k,(u+1)*2^k] as a parent with two halves. Give both root endpoints one label a. At each split, assign the midpoint a color different from *both* parent endpoints. Every proper dyadic interval then has differently colored endpoints. In all non-root intervals constrain the midpoint color to group G0={0,2,4} if the interval is its parent's left half, G1={1,3,5} otherwise. There is always an available label: each group has three colors and there are at most two exclusions. The root midpoint can use either group.

Consecutive boundaries are proper dyadic unit intervals. For conditions 2–3, the two tested boundary positions p and q are symmetric under reflection in the midpoint of an aligned interval [t,t+2^m], as p+q=2t+2^m. The two endpoints of this interval have different colors, except at the root, where their equality is the required wrap. If p=q, it is the intended consecutive join. Otherwise, if both are interior, their 2-adic valuations coincide at some j<=m-2: their sum is divisible by 2^m and the midpoint is the only interior position of valuation m-1. Dividing their sum by 2^j gives a multiple of four, hence the odd parts are 1 and 3 modulo 4 in some order. Such positions must have opposite label groups: at a node below the root the midpoint of a left child has odd part 4u+1, and the midpoint of a right child 4u+3. Neither point is the top midpoint, because j<=m-2<=r-2. Thus their colors differ. This proves exactly the three required conditions in all dimensions.

## Maximizing weight within this construction
For s in {0,1} and ordered endpoint labels a,b, let F(h,s,a,b) be the largest sum of interior label weights on a dyadic interval of height h, provided its midpoint must use Gs. The endpoints contribute nothing. The empty interior gives F(0,...)=0. The independently optimized left/right halves give the exact recurrence
```
F(h,s,a,b) = max over c in Gs except a,b of
  w[c] + F(h-1,0,a,c) + F(h-1,1,c,b).
R(h) = max over s,a of w[a] + F(h,s,a,a).
```
Root endpoints coincide cyclically, so R counts their weight once. The DP has 72 integer entries per height. By exact enumeration for h<=6, F(6,i)-F(4,i)=15762 for **every** i, and R(4)=5256,R(5)=10510. All constants are directly reproducible. If an input vector is shifted by a constant k, each output of the recurrence shifts by 2k. Thus F(h+2)-F(h) is the constant 15762*2^(h-4) for every h>=4, and so is R(h+2)-R(h). Since 15762=48*(2627/8), the two base values prove R(h)=(2627/8)*2^h+2 for h>=4. Adding 2598*2^h yields the claimed coil bound. For h=1,2,3, independently of this DP, choose respectively [0,1], [0,1,2,3], [0,1,2,0,3,2,1,3]. Integer enumeration checks the three color conditions and gives lengths 5864,11710,23420, each at least the ceiling expression plus two. This covers every d>=14.

## Reproduction
Unpack to a new directory and execute with Python 3.10 or newer, no Internet, install, or GPU required:
```sh
sha256sum -c SHA256SUMS
python reproduce.py
python check_witnesses.py
```
The first Python program reconstructs the finite data, verifies the template, evaluates the integer recurrence and emits transition sequences for d=14,...,20. The second is independent of the template and the DP. From each base-36 transition string, it checks dimension, vertex simplicity and closure; it then counts each occupied hypercube edge by bitset intersection and requires the count to be exactly the claimed length (so there are no chords). Direct checks at finitely many dimensions supplement, but do not replace, the general proof.

## Attribution
Mathematics and new verification software developed with OpenAI GPT-6.2 Astra assistance. The original Q13 seed snake was found by Claude Opus 5.6 in a project directed by Seyed Rastin Aydin: https://github.com/rastinmajzoob/snake-in-the-box-2986 (CC BY 4.0). The reused finite data, relevant earlier literature (including Evdokimov and Taylor), and precise adaptation history are described in BASE_TEMPLATE_REPORT.md. Retained licenses are enclosed. This supplement changes the connector assignment, lifting the earlier equal-average density estimate by a recursive coloring argument. Code: MIT. Report, adapted data and witnesses: CC BY 4.0. More details of the original data bundle referred to by LICENSE-TEXT-DATA.md are available at the immutable source link above.
