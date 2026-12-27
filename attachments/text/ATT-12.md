Rigid Fusion Cryptography L - Unified
Block-Spectrum Criteria, Five-Coordinate Phase
Transitions and Rank-Six Fusion-Ring Invariants
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 27, 2026
Abstract
This paper places coordinate fibres of symmetric orthogonal matrices and com-
mutative self-dual fusion tables under one block-spectrum criterion.
A fibre is
decomposed into disjoint admissible blocks, each carrying an independent sign; the
observation is injective exactly when no nonempty sum of block-amplitude vec-
tors vanishes, and the diagonal subcode distance is the minimum support size of a
nonzero such sum. Under this criterion the paper resolves the five-coordinate phase
transition modulo five and modulo seven. At p = 5 the exact minimal numbers of
scalar functionals for one through seven omitted coordinates are 1, 1, 2, 2, 3, 3, 4,
while eight omitted coordinates satisfy 4 ≤d5(8) ≤5 with an explicit five-row wit-
ness. At p = 7, after row and column normalization, 15,180 candidates are checked
and a three-row witness is exhibited for five omitted coordinates. The paper also
determines the minimal feasible odd prime for full distance of diagonal subcodes in
dimensions one through eight, shows that the strict inequality boundary depends on
the interaction of p with block amplitudes rather than on the parity of the omitted
count alone, and records the complete orbit, automorphism, generator, and subring
data for the twenty rank-six fusion-table classes. The resulting rank-six fusion-ring
invariants include the lattice of fusion subrings, the dimension of the grading space,
and the number of nontrivial Z2 gradings. Proofs and machine readings are kept on
separate ledgers with explicit witnesses, and unresolved boundary values are stated
as open.
Keywords: symmetric orthogonal matrix; fiber block decomposition; separation set;
full fiber scalar distance; diagonal subcode; rank six fusion table; fusion subring; Z2
classification
1
1
Introduction
Whether a finite observation can uniquely recover an algebraic object depends on the
smallest patch of difference left by the observation kernel on the fibers of the object. The
upper triangular coordinates of the symmetric orthogonal matrix S (satisfying ST = S
and S2 = I) give the most natural linear observation; after exposing all off-diagonal
coordinates and part of the diagonal coordinates, the remaining ambiguity is decomposed
into independent sign flips on a number of mutually disjoint admissible blocks. Fusion
tables repeat the same mechanism on another seemingly different level: label sets, units,
commutative laws, self-duality and associative laws compress structural constants into
finite free coordinates. Isomorphic classes, subrings and gradations are determined by the
symmetry of these coordinates. Putting the two objects under the same block spectrum,
the fiber injectivity, scalar channel distance, missing coordinate threshold and fusion ring
invariant can be written as different sections of the same set of signed amplitudes and
conditions.
This article revolves around four borders that have not yet been closed. The first
is the minimum generic function threshold when the number of missing coordinates is
at least five. It is known that the small prime side is completely linear when p = 3,
p ≥5 and the thresholds are all locked when the number of omissions does not exceed
four; after the number of omissions reaches five, single scalar is generally impossible,
but whether double scalar is feasible and when triple scalar is necessary, there is still
a lack of prime-by-prime answers. This article proves that when the quadratic feature
set C5 is empty in modulo five, only two-point blocks and odd-order equal parts blocks
are excluded, and four-point and other parts of d = 2 and c = ±2 still exist, so the
threshold cannot be simplified to a separated set on F5; after item-by-item verification
on the complete block family, the exact values of the missing numbers one to seven are
obtained, 1, 1, 2, 2, 3, 3, 4, and the missing eight is given 4 ≤d5(8) ≤5 With explicit
five-element witnessing, it is undecided whether four-element is feasible. For module 7,
this paper uses 15180 candidates to complete the complete exhaustion of the two-row
impossibility after normalization by row transformation and column replacement, and
then uses two explicit three-row witnesses to lock in the missing five and six coordinates
with a threshold value of three. For the twenty-one prime numbers from 11 to 97, this
article gives two lines of testimony for the missing five coordinates one by one, all of which
pass the block family check; together with the results of p = 3, 5, and 7, the threshold
for missing five coordinates is completely determined on all odd prime numbers p ≤97.
Fibre S, S-prime
Admissible blocks
Block amplitudes
Block spectrum
Figure L.1. The block-spectrum criterion: every admissible block carries a sign, the signed
amplitudes form a finite spectrum, and injectivity as well as distance are read from its zero
patterns.
The second is the full fiber distance when only the scalar channel is in error. Existing
2
results have written the diagonal subcode distance as a signed subset sum formula, and
given the basic relationship that the full fiber distance does not exceed the diagonal
subcode distance, but the full fiber distance itself has no precise expression. This paper
proves that the full-fiber scalar distance is equal to the minimum number of non-zero
coordinates of the signed amplitude sum on all non-empty admissible block families;
diagonal subcodes are just a special case of restricting the block family to single-point
blocks.
This results in two boundaries.
First, the diagonal subcode reaches the full
distance ℓif and only if the weight of each row is a signed sum map injection on {±1}n,
and this weight exists if and only if p ≥2n, independent of the number of scalars ℓ; this
compresses the sufficient counting threshold p > ℓ(3n −1) to the exact threshold, and
gives The smallest feasible prime numbers from n = 1 to 8 are 3, 5, 11, 17, 37, 67, 131,
257. Secondly, when p = 3, n ≤2, or p = 5 and n ≤4, the two distances are equal to
all weights; when p ≥7, n ≥3, strict inequality can occur. This article gives two lines of
testimony for p ≥11 and three lines of testimony for p = 7, and explains It is impossible
for the two lines to be strictly unequal when p = 7; the equal sign boundaries of p = 5
and n ≥5 are not determined in this article.
The third item is the structural invariant of the rank six fusion table. The complete
classification has provided 1230 label tables, 20 isomorphism classes, orbital distributions
and six types of automorphism groups, but the generating elements, fusion subring lattice
and Z2 classification have not yet been calculated class by class. This paper computes
these three types of invariants on solution sets with complete constraint enumeration and
table-by-table axiom review. 18 isomorphic classes are generated by one element, and
only the 12th and 20th classes require two generators, so each rank-six fusion ring is
generated by at most two elements. There are exactly 3 simple classes; all 17 non-simple
classes contain rank-two subrings, and the total number of true subrings is 47. Z2 The
hierarchical space dimension distribution is 15 categories in 0 dimensions, 4 categories
in 1 dimension, and 1 category in 2 dimensions; the only two-dimensional hierarchical
category, category 12, has the most 8 subrings and 6 true subrings at the same time, and
requires two generators in parallel with category 20. The third boundary thus closes into
a finite classification theorem that can be checked class by class.
Article 4 is a unified statement. The above three types of results have the same entrance
as the four-coordinate threshold, diagonal subcode formula, and total distance constant
result: for the weight matrix W, define the block spectrum Λ(W) as the minimum value of
the signed amplitude and vector non-zero coordinate number on all non-empty admissible
block families. The empty block family does not participate, and the zero vector makes
Λ(W) = 0. The main theorem of this article asserts that ΦW is injective if and only if
Λ(W) > 0; when injective holds, the full-fiber scalar distance is exactly equal to Λ(W);
by limiting the block family to single-point blocks, the signed subset and formula of the
diagonal subcode distance are obtained, and there is always dscalar(W) ≤d∆(W). All
missing coordinate thresholds reduce to finding the minimum number of rows in a finite
domain where Λ(W) > 0, and all distance bounds reduce to comparing Λ(W) to the size
of a single-point section. The main theorem of the block spectrum does not rely on any
solver. It only uses the solver to give accurate classification readings in a specific finite
field and a specific element.
3
The proofs and calculations in this article are strictly layered. Propositions involving
any prime number, any missing number, or any row number are given handwritten proofs;
the two-line impossibility of modulo seven, the two-line testimony of 11 to 97, the rank
six invariant is given by exact enumeration or item-by-item inspection, and the limited
readings are checked by the accompanying standard library copy and the complete enu-
meration classification record. Table 1.1 shows the location, type, and core dependencies
of the thirteen numbered theorems. L4 in the type column indicates that handwritten
proofs are mainly used and calculations are only used for limited verification; L3 indicates
that handwritten proofs and limited classifications account for half and half; Measured
indicates that classification readings are given by complete enumerations.
Table 1.1. Location, type and dependence of the thirteen numbering theorems
No.
Topic
Type
core dependencies
Theorem
2.1
Block Spectrum Master
Theorem
L4, Proved
Block decomposition lemma
Theorem
3.1
p = 5 Complete block family
reduction
L4, Proved
C5 is empty but the four-dot block exists
Theorem
3.2
p = 5 Threshold table
L3, Proved
m ≤7 is exact, m = 8 is 4 ≤d ≤5
Theorem
3.3
p = 7 Five and six coordinate
phase transition
L4, Proved
Normalized exhaustive list, three lines of testimony
Theorem
3.4
11 to 97 two-line census
Measured
21 explicit witnesses
Theorem
4.1
Exact formula for full-fiber
scalar distance
L4, Proved
Theorem 2.1
Theorem
4.2
Diagonal full distance exact
threshold
L3, Proved
Line-by-line separation, binary rights
Theorem
4.3
The boundary where the equal
sign holds true
L3, Proved
p = 3, n ≤2, or p = 5 and n ≤4
Theorem
4.4
Strictly unequal structural
boundaries
L3, Proved
Quadratic feature coverage, explicit witness
Theorem
5.1
Classification of rank six
generators
Measured
Complete enumeration, closure calculation
Theorem
5.2
Subring Lattice and Simplicity
Criterion
Measured
20-like subring enumeration
Theorem
5.3
Z2 Hierarchical spatial
classification
Measured
Rank calculation for hierarchical equations
Theorem
5.4
The only two-dimensional
graded extreme class
Measured
Table 5.1 Class-by-class readings
2
Object, block decomposition and main theorem
This section fixes the full-text symbols and gives the precise form of fiber block decom-
position, the main theorem of block spectrum, the definition of two types of distances,
and the three types of structural concepts of fusion tables. All subsequent theorems are
either direct corollaries of this section or exact evaluations on finite primes and finite
ranks. In order to maintain self-sufficiency, this section also writes the product set of the
four-coordinate single scalar obstacle and the quadratic characteristic used repeatedly in
the following as a lemma with proof.
4
2.1
Symmetric orthogonal matrices, diagonal fibers and admissible blocks
Let q be an odd prime power, Fq be the q element finite field, Fq× = Fq \ {0}. Let
Ωn(q) be the set of all n × n matrices S that satisfy ST = S and S2 = In. The upper
triangular coordinate set of the matrix is recorded as En, the diagonal coordinate set is
recorded as Dn, and the non-diagonal coordinate set is recorded as On; the three satisfy
En = Dn ∪On and |En| = n(n + 1)/ 2. Public coordinate set T ⊆En; missing diagonal
set K = {i : (i, i) /∈T}, denoted m = |K|. If T contains all non-diagonal coordinates and
all diagonal coordinates except K, and is accompanied by ℓdiagonal linear functionals
Lwj(S) = Pn
i=1 wj
i Sii, then the weight matrix W ∈Fℓ×n
q
, whose j-th row is wj, the
observation map is
ΦW(S) = (S|O, Lw1(S), . . ., Lw(ℓ)(S)).
Define mp(n, K) as the minimum ℓthat makes ΦW injective on Ωn(p); it is agreed
that the value is zero when the minimum element of the empty set does not exist. This
article only uses this notation when there is a finite solution. Since the observation already
contains all off-diagonal coordinates and K external diagonal coordinates, injectivity only
depends on the columns of W on K and the block structure within K. For K internal
coordinates, wi represents the ith column of W, which is regarded as a ℓ-dimensional
column vector.
For odd prime numbers p, note χp as the quadratic feature, χp(0) = 0. Define param-
eter set
Cp = {c ∈Fp× : χp(1 −c2) = 1}.
Equivalently, Cp is all c that satisfies c2 + s2 = 1 and has s ∈Fp×. The set Cp is
closed with respect to taking negation. When p = 3, F3× = {1, −1}, χ3(0) = 0, so C3
is empty; when p = 5, it is calculated directly: χ5(0) = 0, χ5(1 −4) = χ5(2) = −1,
χ5(1 −9) = χ5(2) = −1, χ5(1 −16) = χ5(0) = 0, so C5 is also empty; when p = 7, the
square set is {1, 2, 4}, and C7 = {2, 5} is calculated directly.
Fiber block decomposition writes the difference between any two matrices on the same
off-diagonal layer as independent sign flips on mutually disjoint admissible blocks. The
three types of irreducible blocks used in this article and their amplitude vectors for W
are listed below. The amplitude of the block is always a ℓ-dimensional vector, and the
tth coordinate is αt(C).
(1) Single-point block {i}: The block diagonal reference vector is supported on i, and
its value is ±1; the amplitude α({i}) = wi, and the tth coordinate is wt
i.
(2) Two-point block {i, j}: parameter c ∈Cp, the difference between the two values
of the diagonal reference vector on i,j is one sign flip; amplitude α({i, j}; c) = c(wi −wj),
the tth coordinate is c(wt
i −wt
j).
(3) Equal parts bi-block (U, V ; c): |U| = |V | = d ≥2, U ∪V is the block vertex
set, the diagonal reference vector is taken as c on U and −c on V (c ∈Fp × \{±1}),
the intersection block B satisfies BBT = BTB = (1 −c2)Id and the support graph
is connected. If d is an odd number, the determinant condition (1 −c2)d = (det B)2
forces 1 −c2 to be the square, that is, c ∈Cp, at this time B = sO; if d is an even
number, 1 −c2 Can be non-square, d = 2 when B = [[x, y], [−y, x]] (x2 + y2 = 1 −c2)
5
gives an explicitly connected block, non-square blocks for higher even d are equivalent in
amplitude vectors to the union of blocks with the same parameter d = 2. The amplitude
is α(U, V ; c) = c(P
i∈U wi −P
j∈V wj), and the tth coordinate is c(P
i∈U wt
i −P
j∈V wt
j).
An admissible block family is a set of disjoint admissible blocks in K; the block family
does not necessarily cover K. For the block family F = {C1, . . . , Cr}, each non-single
point block band allows parameters: two-point block and odd d equal parts block takes
ca ∈Cp; even d equal part block takes ca ∈Fp ×\{±1}, where the non-square parameters
are measured in d = 2 basic blocks on the defect vector, and the signed vector ε ∈{±1}r
gives the signed amplitude and αF(ε) = Pr
a=1 εa α(Ca). Think of αF(ε) as a vector in
Fℓ
p.
Lemma 2.1 (Fiber block decomposition) Let p be an odd prime number, S, S′ ∈
Ωn(p) with all the same off-diagonal coordinates. Then the difference set E = {i : Sii̸ =
S′ii} is decomposed into the union of a number of admissible blocks that do not intersect:
the isolated point is a single-point block; the block containing at least two vertices is a
bipartite block, and the diagonal datum is c, −c (c ∈Fp×) on the parts U, V , the cross
block B satisfies BBT = BTB = (1 −c2)I. If t = 1 −c2̸ = 0, then |U| = |V | = d,
and d is an odd number (including d = 1) c ∈Cp, B = sO; when d is an even number
c ∈Fp × \{±1}, when t is square B = sO, when t is non-square, B is the similarity
matrix of the multiplier t (d = 2 has an explicit solution, the block of d > 2 is equal to
the union of blocks with the same parameter d = 2 on the difference vector). If t = 0
(c = ±1), B can be a non-zero isotropic matrix, the two parts can be unequal in size,
and the flip difference vector is equal to the signed sum of the single-point family on
the block. Conversely, given any admissible block family and its parameters, there exists
S, S′ ∈Ωn(p) with the same all off-diagonal coordinates and flips exactly on this block
family.
[Proved]
What the label preserves. An exact count or structural description of a finite object: the
numerical value is determined by explicit parameters and does not carry an assertion of
computational difficulty. How it is misread. Read counting formulas as proofs of difficulty,
or asymptotic conditions as numerical approximations for small parameters.
Proof. Remember D = S′ −S. The off-diagonal coordinates of S and S′ are the same,
D is a diagonal matrix, and Di = S′ii −Sii. From (S + D)2 = I and S2 = I, we get
SD+DS+D2 = 0. Comparing the non-diagonal positions (i, j), we get Sij(Di+Dj) = 0,
and comparing the diagonal positions, we get 2SiiDi+D2
i = 0. The latter formula explains
that Di = 0 if and only if S′ii = Sii; when Di̸ = 0 Di = −2Sii. Therefore, for any i ∈E
and j /∈E, if there is Sij̸ = 0, then the previous formula gives Di = 0, which is a
contradiction; therefore E is the union of several connected branches of the non-diagonal
non-zero relationship graph. In each connected branch of E, if i and j are adjacent, that
is, Sij̸ = 0, then Di + Dj = 0, that is, Sii + Sjj = 0, so the branch is divided into U and
V according to the positive and negative of Sii, and the cross-symbol edge only connects
U and V . Note that the diagonal datum is c on U, −c on V , and the intersection block
is B, t = 1 −c2. The isopartic nonedge condition gives BBT = BTB = tI. If t̸ = 0,
6
then B has full rank, so |U| = |V | = d; taking the determinant, we get td = (det B)2,
so when d is an odd number, t must be a square, O = s−1B is an orthogonal matrix;
when d is an even number t can be non-square. When d = 2, x2 + y2 = t leads to
explicit B = [[x, y], [−y, x]].
The non-square block of higher even number d is the
union of d = 2 with the same parameter block on the difference vector. If t = 0, that
is, c = ±1, then only BBT = BTB = 0, B can be non-zero, and the two parts can
be unequal in size; flipping the diagonal difference of this component is 2c on U and
−2c on V , which is exactly the signed sum of the single-point family. In turn, place the
corresponding symmetric orthogonal blocks according to the above blocks (single point
takes ±1, two points take [[c, b], [b, −c]], equal parts take [[cI, B], [BT, −cI]], degenerate
block takes isotropic B; d > 2 and non-square blocks use the same parameters d = 2
Blocks are collocated), the off-diagonal coordinates between blocks are taken to zero, the
direct sum is still a symmetric orthogonal matrix and shares all off-diagonal coordinates.
Certification completed.
An explicit form is given below for the three types of blocks in Lemma 2.1 so that 3 and
4 can be called directly. The first type of single-point block occurs when all off-diagonal
elements of a certain coordinate i are zero. At this time, the ith diagonal equation of
S2 = I is S2
ii = 1, so Sii = ±1; changing the sign Sii →−Sii still satisfies symmetry
and orthogonality, and does not affect any non-diagonal coordinates. This is the entire
content of the single-point block, whose diagonal difference is ±2, so the amplitude for
the weight W is wi.
The second type of two-point block appears when the non-diagonal element b = Sij =
Sji on {i, j} is non-zero, and the two-point set has no non-diagonal connection with
other coordinates. The symmetric orthogonal equations give a2 + b2 = 1, d2 + b2 = 1,
b(a + d) = 0, where a = Sii, d = Sjj. Because b̸ = 0, we get d = −a; and S′ii = −a
still satisfies the same equation, so the same off-diagonal element b allows two choices
of diagonal symbol pairs (a, −a) and (−a, a), as long as a̸ = 0. Substitute c = a into
a2 + b2 = 1 to get 1 −c2 = b2, because b̸ = 0 has χp(1 −c2) = 1, that is, c ∈Cp. The
diagonal difference between the two matrices at coordinates i, j is (−2a, 2a) = −2c(1, −1),
and the amplitude after dividing by the invertible element −2 is c(wi−wj). If a = 0, then
the two choices coincide and no flip occurs; if b = 0, then i, j each become a single-point
block. So the two-point block corresponds to the parameter c ∈Cp one-to-one.
The third type of equipartite block occurs when the block vertex set C = U ∪V ,
|U| = |V | = d ≥2 and the block has a symmetric orthogonal form after exchanging U
and V . Limit S to C and perform coordinate permutation so that it is divided into blocks
according to U and V . The diagonal blocks are cId and −cId, the cross blocks are B and
BT, and the orthogonal conditionalization is c2Id + BBT = Id and BTB + c2Id = Id,
that is, BBT = BTB = (1 −c2)Id. Flipping the diagonal block c →−c leaves the cross
block B unchanged, thus preserving all off-diagonal coordinates; the diagonal difference
of the two matrices is 2c on U and −2c on V , and the weighted sum divided by 2 is
c(P
i∈U wi −P
j∈V wj).
The parameter range is split according to the odd and even
numbers of d: when d is an odd number, take the determinant to get (1 −c2)d = (det
B)2, so 1 −c2 must be the square, c ∈Cp, then B = sO; when d is an even number,
7
c is acceptable Any element in Fp × \{±1}, where 1 −c2 is non-square d = 2 has been
explicitly implemented by B = [[x, y], [−y, x]] (x2+y2 = 1−c2) and supports connectivity,
larger even numbers The same-parameter non-square block of d is equal to the union of
d = 2 with the same parameter block on the amplitude vector. d = 1 degenerates into
the second type of two-point block. The isopart block is then not a single Cp parameter
family; this distinction is especially critical in p = 5, since C5 is empty but the non-square
argument c = 2, 3 of d = 2 still gives a legal four-point isopart block.
These three types of explicit forms illustrate that the block parameter set in Lemma
2.1 only depends on the parity of the domain Fp and the part size of the block d, and
has nothing to do with the total number of coordinates n and the block embedding
position; this also explains why the number reduction in 3 can transform general K into
K = {1, . . . , m}. The algebraic reason is to take the coordinates outside the block to be
zero off-diagonal and the diagonal to be unit, that is, to embed the symmetric orthogonal
pairs of smaller ranks directly and into Ωn(p), while the direct sum keeps all off-diagonal
coordinates equal. In turn, take a pair of matrices in the fiber, and the difference set
E is divided into connected branches according to the non-diagonal non-zero graph: the
isolated point is a single-point block; the branch containing edges is a bipartite block,
t = 0 belongs to the single-point family, when t̸ = 0 d odd c ∈Cp, d even c ∈Fp ×\{±1}.
There are no more types of irreducible blocks.
The essence of Lemma 2.1 is that the difference in scalar readings at two points within
the fiber is equal to twice the sum of the signed amplitudes. Since p is an odd prime
number and 2 is invertible in Fp, the double factor does not affect whether the vector
is zero, nor does it affect the number of non-zero coordinates. So both injectivity and
distance can only study whether αF(ε) is zero and its support size. This observation is
written below as the main theorem of the full text.
2.2
The main theorem of block spectrum and two types of distances
For any weight matrix W ∈Fℓ×n
p
and missing set K, define the block spectrum
ΛK(W) = minF,c,ε # {t ∈{1, . . . , ℓ} : αt
F(ε)̸ = 0},
Among them, F traverses all non-empty admissible block families in K, c traverses
the parameter selection of all non-single-point blocks, and ε traverses {±1}|F|. αF(ε) is
defined when F contains at least one block; if all choices give the same zero vector, the
minimum value is agreed to be zero. F here does not require covering K, because two
points can have the same value on some coordinates of K, and there will be no difference
in the same coordinates. If F is restricted to all single-point block families {{i} : i ∈I}
(I is a non-empty subset of K), the resulting minimum value is recorded as Λ∆
K(W), and
it is agreed that I is non-empty.
Theorem 2.1 (Main Block Spectrum Theorem, L4, Proved)
Let p be an odd
prime number, n ≥1, K ⊆{1, . . . , n} is non-empty, W ∈Fℓ×n
p
. Then:
[Proved]
(i) The observation map ΦW is injective on Ωn(p) if and only if ΛK(W) > 0.
8
(ii) When ΦW is injective, the full-fiber minimum Hamming distance dscalar(W) for
the scalar channel only is equal to ΛK(W).
(iii) The diagonal subcode distance d∆(W) is equal to Λ∆
K(W), that is
d∆(W) = minI
∅̸=I⊆K,ε∈{±1} # {t : P
i∈I εiwt
i̸ = 0}.
(iv) There is always dscalar(W) ≤d∆(W) ≤ℓ; if ΦW is not injective, then it is agreed
that dscalar(W) = d∆(W) = 0.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. By Lemma 2.1, the difference in scalar readings at two different points S, S′ within
the fiber is 2αF(ε), where F is the family of blocks in which their signs flip. If ΦW is not
injective, then there is non-empty F, c, ε such that αF(ε) = 0, by definition ΛK(W) = 0;
otherwise if ΛK(W) = 0, taking the family of blocks such that the signed sum is zero,
the inverse construction of Lemma 2.1 gives two different matrices that share all public
coordinates but have the same scalar reading, ΦW is not injective. This proves (i).
For (ii), if ΦW is injective, then any non-empty block family with any choice of parame-
ters and signs gives non-zero vectors, and the minimum Hamming distance is equal to the
minimum value of the support sizes of all non-zero vectors, that is, ΛK(W). Here two dif-
ferent points are used to flip on a certain block family, and the scalar difference vector of
the block family is exactly 2αF(ε). Multiplying the reversible element 2 does not change
the non-zero coordinate number. For (iii), the two blocks only differ in some diagonal
coordinates but all non-diagonal coordinates are the same. Each non-zero diagonal posi-
tion constitutes a single-point block, so the difference vector of the diagonal subcode is
exactly the signed sum of the single-point block family; conversely, each single-point block
family can be realized by two diagonal signed matrices. This gives d∆(W) = Λ∆
K(W).
For (iv), the single-point block family is a special case of the admissible block family,
so ΛK(W) ≤Λ∆
K(W); the signed sum vector of the single-point block family will not
exceed ℓcoordinates, so d∆(W) ≤ℓ. When not injective, by convention both are zero.
Certification completed.
The first direct corollary of the main theorem is: the weight column wi of any coor-
dinate i within K cannot be zero. If wi = 0, the amplitude of single-point block {i} is
zero, take F = {{i}} to get ΛK(W) = 0, ΦW is not injective. The second direct corollary
is that when ℓ= 1, as long as ΦW is injective, there will be dscalar(W) = d∆(W) = 1: the
minimum number of non-zero coordinates of the single-point block family can only be 1,
so d∆(W) = 1; the minimum value of the entire block family is not less than 1 and not
greater than d∆(W), so dscalar(W) = 1. The third direct corollary is that if K has only
one coordinate, then the block family can be allowed to have only single-point blocks {i},
the two distances are always equal, and ΦW is injective if and only if wi̸ = 0. These simple
cases recur in the bounds table of 4, suggesting that the equal sign at low dimensions or
low scalar numbers is not an accident, but the result of insufficient tolerable block types.
9
The main theorem puts different prime numbers, different missing sets and different
distance models into the same finite minimization problem. All threshold propositions in
the following are just to find the minimum ℓthat makes ΛK(W) > 0 given p and |K|; all
distance propositions are just to compare the sizes of ΛK(W) and Λ∆
K(W). 3 deals with
the constructability of C5 which is empty but the four-point block still exists, C7 which
has only two elements and two rows of witnesses on medium primes; 4 deals with the
relationship between the single-point section and the whole block family section; 5 goes
to another type of object and calculates its structural invariants.
Strict definition of fixed distance below. If ΦW is injective, define the full-fiber mini-
mum Hamming distance dscalar(W) with only scalar channels as
dscalar(W) = min {#{t : Lwt(S)̸ = Lwt(S′)} : S̸ = S′ ∈Ωn(p), S|O = S′|O, S|Kc =
S′|Kc}.
Here Kc refers to the external coordinates of K, and the second condition is that S
is consistent with S′ at all public coordinates (except scalar readings). The diagonal
subcode Dn(p) is all the diagonal symbol matrices diag(ε1, . . . , εn) in Ωn(p), εi ∈{±1},
whose off-diagonal layers are zero. definition
d∆(W) = min {#{t : Lwt(S)̸ = Lwt(S′)} : S̸ = S′ ∈Dn(p)}.
The difference between any two different matrices in a diagonal subcode is ±2 times
the coordinate base on the non-empty subset I, so Theorem 2.1(iii) gives the familiar
signed subset sum formula. Note that dscalar(W) allows the difference of two points to
contain non-single-point blocks, so dscalar(W) ≤d∆(W); whether the equality sign holds
is the core of 4.
2.3
Fusion table, fusion sub-ring and Z2 classification
The label set of rank r is I = {0, 1, . . . , r −1}, and 0 is a unitary element.
The
function N : I × I × I →{0, 1} satisfies four axioms: first, N k
0j = 1 if and only if
j = k; second, exchange N k
ij = N k
ji; third, self-dual symmetry, that is, N k
ij It is unchanged
under the full arrangement of the three indicators; the fourth is the integer combination
N m
ij N l
mk = N m
jkN l
im which is established for all i,j,k,l and the summation indicator m.
The free coordinate is a ternary multiset {i, j, k} satisfying 1 ≤i ≤j ≤k ≤r −1, and
the number is C(r + 1, 3); when rank six is r −1 = 5, the free coordinate has exactly
C(7, 3) = 35, and the direct traversal has 235 ≈3.44 × 1010 candidates.
Two legal tables N, N ′ are isomorphic if there is a 0-preserving permutation σ ∈Sr−1
such that N k
ij = N ′σ(k)
σ(i)σ(j) holds for all i,j,k. The automorphism group Aut(N) is all σ
that satisfy this formula. The orbital size and automorphism order of the rank r table
satisfy o · | Aut(N)| = (r −1)!, and when the rank is six, (r −1)! = 120.
Fixed
legal
table
N,
define
commutative
associative
ring
R(N)
on
basis
{e0, e1, . . . , er−1}, multiplication ei ej = P
k N k
ij ek, unitary e0.
A subset S ⊆I
of R(N) is called a fusion subring. If 0 ∈S and for any i, j ∈S and any k, there is
k ∈S as long as N k
ij = 1; equivalently, span{ei : i ∈S} is closed to multiplication.
By commutative associativity, S is a fusion subring if and only if it is closed under the
multiplication table.
N is called a simple fusion table if it contains only two fusion
10
subrings {0} and I. The element set G ⊆I is said to generate N. If the smallest subring
containing G is I; the size of the minimum generated set is called the generator number,
recorded as g(N). Unary generation is also called single generation.
For N, define Z2 as a map g : I →F2, satisfying g(0) = 0 and for any i,j,k, N k
ij = 1
implies g(i) + g(j) + g(k) = 0. Addition in F2 is XOR, g(i) + g(j) = g(k) is exactly ”the
sum of the degrees equals the degree of the product”. remember
Grad(N) = {g ∈F I\{0
2
} : gi + gj + gk = 0For all 1 ≤i, j, k ≤r −1 } that satisfy
N k
ij = 1.
Lemma 2.2 (Gradated space and subring criterion) Grad(N) is a linear subspace
of F2; the number of classes of non-trivial Z2 is 2dimGrad(N) −1. S ⊆I is a fused subring
if and only if 0 ∈S and for any i, j ∈S and any k, N k
ij = 1 implies k ∈S.
[Proved]
What the label preserves. The two-way equivalence described in ”Grade Space and Sub-
ring Criterion”: both directions are established on the given class, and removing either
direction only leaves one-sided implication. How it is misread. Use one of the directions
alone as a sufficient condition.
Proof. The conditions in Grad(N) are all homogeneous linear equations on F2, so the
solution set is a linear subspace; each non-zero solution gives a non-trivial grading that
divides ei into even and odd parts, and the zero solution gives a trivial grading, so
the number of non-trivial grading is 2dimGrad(N) −1. The subring criterion is directly
obtained from the definition of subring.
Just pay attention to the commutativity to
make left multiplication and right multiplication closed and equivalent.
Certification
completed.
2.4
Four background lemmas
The following four lemmas are tools used repeatedly in the following. Independent
proofs are given here so that the arguments in 3 and 4 do not rely on external conclu-
sions. Lemma 2.3 gives the direct calculation of C3, C5, C7; Lemma 2.4 gives the exact
covering of Cp · Cp when modulo four is three and p ≥19; Lemma 2.5 gives the quadratic
characteristic identity that is impossible for a three-coordinate single scalar when modulo
four is one; Lemma 2.6 It is generally impossible to give a four-coordinate single scalar.
Lemma 2.3 C3 = C5 = ∅, C7 = {2, 5}.
[Proved]
What the label preserves. Which one is established under the set of pre-assumptions ”2.4
Four Background Lemma” How it is misread. Remove the pre-assumptions and treat it
as an unconditional conclusion.
Proof. When p = 3, the eigenvalues of F3× = {1, −1}, 1 −12 = 0 and 1 −(−1)2 = 0 are
zero, so C3 is empty. p = 5 When F5× = {1, 2, 3, 4}, χ5(1 −1) = 0, χ5(1 −4) = χ5(2) =
11
−1, χ5(1 −9) = χ5(2) = −1, χ5(1 −16) = χ5(0) = 0, so C5 is empty. When p = 7, the
square set is {1, 2, 4}, χ7(1 −1) = 0, χ7(1 −4) = χ7(4) = 1, χ7(1 −9) = χ7(−1) = −1,
χ7(1−16) = χ7(−1) = −1, χ7(1−25) = χ7(4) = 1, χ7(1−36) = χ7(0) = 0, so C7 = {2, 5}.
Certification completed.
Lemma 2.4 (Set of quadratic eigenproducts) Let p be an odd prime such that p ≡3
mod 4 and p ≥19. Then Cp · Cp = Fp × \{1, −1}.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. First, inclusion relationship. If a, b ∈Cp and ab = 1, then b = a−1, then 1 −
b2 = (a2 −1)/ a2 = −(1 −a2)/ a2; because p ≡3 mod 4 when χp(−1) = −1, get
χp(1 −b2) = χp((a2 −1)/a2) = χp(a2 −1) = χp(−1)χp(1 −a2) = −χp(1 −a2) = −1, and
b ∈Cp Contradiction. If ab = −1, then b = −a−1, similarly χp(1−b2) = χp(a2 −1) = −1,
which is a contradiction. Therefore Cp · Cp ⊆Fp × \{±1}.
Reconfirm reverse inclusion. Fixed t ∈Fp×\{±1}, let N(t) = #{(a, b) ∈Cp×Cp : ab =
t}. Writing b = t/a, then N(t) is equal to the number of a that satisfy a ∈Fp×\{±1, ±t}
and χp(1 −a2) = χp(1 −t2/a2) = 1. Expand with indicator function
R = P
a∈Fp×(1 + χp(1 −a2))(1 + χp(1 −t2/a2)).
The four expansion terms are:
P
a̸=0 1 = p −1; P
a̸=0 χp(1 −a2) = 0, because
P
x∈Fp χp(1 −x2) = 0 and the value at x = 0 is 1; P
a̸=0 χp(1 −t2/a2) = 0, substi-
tution b = t/a becomes the same sum; the cross term equals −P
a̸=0 χp((a2 −1)(a2 −t2)),
using χp(−1) = −1. Let x = a2, use P
a̸=0 f(a2) = P
x̸=0(1 + χp(x))f(x), we get
P
a̸=0 χp((a2 −1)(a2 −t2)) = P
x̸=0(1 + χp(x))χp((x −1)(x −t2)).
Among them P
x∈Fp χp((x−1)(x−t2)) = −1, after subtracting χp(t2) = 1 at x = 0, the
first term is −2; the second term is recorded as E(t) = P
x χp(x(x−1)(x−t2)). Therefore
the cross term is equal to 2 −E(t), thus R = (p −1) + 0 + 0 + 2 −E(t) = p + 1 −E(t).
The total contribution of the four boundary points a = ±1, ±t in R is 4(1 + χp(1 −t2)),
so
N(t) = (R −4(1 + χp(1 −t2)))/ 4 = (p −3 −4χp(1 −t2) −E(t))/ 4.
The cubic polynomial x(x −1)(x −t2) has three mutually different zero points. The
curve y2 = x(x−1)(x−t2) is an elliptic curve on Fp, and its number of points p+1+E(t)
satisfies the Hasse bound |E(t)| ≤2√p. So N(t) ≥(p −7 −2√p)/ 4. p −7 > 2√p when
p ≥19, since p2 −18p+49 rises monotonically after p > 9 and 192 −18·19+49 = 68 > 0.
Therefore N(t) > 0, as an integer N(t) ≥1, that is, every t ∈Fp × \{±1} belongs to
Cp · Cp. Certification completed. The independent counts of business set coverage are
also given below.
Reconfirm business set coverage.
To fix r ∈Fp × \{±1}, let M(r) = #{(a, b) ∈
Cp × Cp : a = rb}. Write a = rb, then M(r) is b that satisfies b ∈Fp × \{±1, ±r−1} and
12
χp(1 −b2) = χp(1 −r2b2) = 1 number. Let S = P
b̸=0(1 + χp(1 −b2))(1 + χp(1 −r2b2)).
For non-boundary b, the two factors (1+χ)/ (1+χ) can only take 0, 2, and 4: if and only
if both quadratic features are 1, each factor takes 2 and contributes 4, otherwise at least
one factor is 0. The second factor at the four boundary points b = ±1 is 1+χp(1−r2), the
first factor at b = ±r−1 is 1+χp(1−r−2) = 1−χp(1−r2), and the total contribution of the
four points is 2[1+χp(1−r2)]+2[1−χp(1−r2)] = 4. Therefore, the total contribution of
non-boundary points is S −4, and the contribution of each effective non-boundary point
is exactly 4, so M(r) = (S −4)/ 4. Expand S: The constant term is p −1; the two linear
characteristic sums are both 0 (the second one is replaced by a = rb); the cross term
C′ = P
b̸=0 χp(1 −b2)χp(1 −r2b2) = P
x̸=0(1 + χp(x))χp((x −1)(r2x −1)). Because p ≡3
mod 4, the multiplication of two negative signs is positive; the first part is −2 (supplement
the term x = 0 χp(1) = 1 and use mutually different zero-point quadratic characteristics
and −1), and the second part is recorded as E′(r) = P
x χp(x(x −1)(r2x −1)).
So
C′ = −2 + E′(r), S = p −3 + E′(r), M(r) = (p −7 + E′(r))/ 4. When r /∈{±1}, the
cubic polynomial has three mutually different zero points, and the Hasse bound gives
|E′(r)| ≤2√p, so p ≥19 when M(r) ≥(p −7 −2√p)/ 4 > 0. When r = ±1 any b ∈Cp
gives a = ±b ∈Cp, so the quotient set covers all Fp×. Certification completed.
Lemma 2.5 (Three-coordinate obstacle modulo four to one)
Let p ≡1 mod
4, p ≥5, K contain three coordinates, wi, wj, wk be any three weights. Then a single
diagonal scalar functional is not injective on K.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. Only three weights w1, w2, w3 need to be considered. If the eight signed sums
ε1w1 +ε2w2 +ε3w3 are not identical, the lemma is established. Let eight sums below differ;
then any wa is non-zero, any wa ± wb is non-zero, and wa̸ = wb, wa̸ = −wb (otherwise the
two symbolic vectors give the same sum). For each pair {a, b}, the remaining index is c.
The collision of a two-point block {a, b} with a one-point block {c} occurs when there
exists c0 ∈Cp such that c0(wa −wb) = ±wc. Let tc = wc/ (wa −wb), then the collision
avoidance requirement tc /∈Cp. Since tc̸ = 0 and tc̸ = ±1 (tc = ±1 is wa−wb = ±wc, which
is inconsistent with eight and two by two), tc /∈Cp is equivalent to χp(1 −t2
c) = −1. The
simultaneous establishment of the three side conditions requires that all three quadratic
characteristics are −1, and their product is −1.
On the other hand, directly expanding the three factors gives us the identity
Q
(a,b,c) (1 −w2
c/(wa −wb)2) = −[(w1 −w2 −w3)(w1 −w2 + w3)(w1 + w2 −w3)]2 /
Q
(a,b)(wa −wb)2.
The numerator and denominator on the right side are both non-zero square elements
multiplied by −1, so the product of the three quadratic features on the left is equal to
13
χp(−1). When p ≡1 mod 4, χp(−1) = 1, which is inconsistent with the fact that all
three characteristics are −1. Certification completed.
Lemma 2.6 (Four-coordinate single scalar is impossible) Let p be any odd prime
number, n ≥4, K ⊆{1, . . . , n} and |K| = 4. Then any single diagonal linear functional
w is not injective on K.
[Proved]
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proof. By taking only four coordinates in K, we can set K = {1, 2, 3, 4}. If p ∈{3, 7, 11},
the sixteen signed sums of four single-point blocks need to be mapped into the p elements
of Fp, 16 > p forces a collision. If p ≡1 mod 4, K contains any three-point subset, single
scalar has failed by Lemma 2.5. That leaves p ≡3 mod 4 and p ≥19. If the sixteen sums
have collided, the conclusion is established; let us assume that each of the sixteen sums
is different. Examine the pairings {1, 2} and {3, 4}, let t = (w1 −w2)/ (w3 −w4). The
denominator is non-zero, and t̸ = ±1, otherwise a non-trivial signed relation occurs among
the sixteen sums. By the quotient set given after Lemma 2.4 covering Cp/ Cp = Fp×,
there exists c1, c2 ∈Cp such that c1(w1 −w2) = c2(w3 −w4). So the amplitudes of two
mutually disjoint two-point blocks {1, 2} and {3, 4} α = c1(w1 −w2) and β = c2(w3 −w4)
satisfy α = β, signed sum α−β = 0 Gives collision, with sixteen and two-by-two different
contradictions. Certification completed.
2.5
Monotonicity of cross-section
The block spectrum is defined on the block family set, so the inclusion relationship
between the missing set and the scalar row number has two monotonic properties. These
two properties do not involve specific prime numbers and are direct tools for comparing
the table values of different parameters later.
Proposition 2.7 (Monotonicity of missing sets)
Suppose K′ ⊆K ⊆{1, . . . , n}
are all non-empty, W ∈Fℓ×n
p
. Then ΛK(W) ≤ΛK′(W), and Λ∆
K(W) ≤Λ∆
K′(W). Show
that any non-empty admissible block family in K′ is still an admissible block family in
K with exactly the same parameters as sign choice, signed amplitudes and columns that
depend only on the coordinates involved and not on coordinates in the missing set that are
not used by the block family. Therefore, the set that takes the minimum for K contains
the set that takes the minimum for K′. The minimum value can only remain unchanged
or decrease on a larger set. The proof for single-point sections is the same, since the
family of single-point blocks within K′ is also the family of single-point blocks within K.
Certification completed.
[Proved]
14
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
A direct consequence of Proposition 2.7 is that if ΦW is injective on K, then it is also
injective on any non-empty subset K′; the reverse is not true, because there may be non-
single-point block collisions in K using K \ K′ coordinates. This is why 3 can exclude
and limit the two missing rows of five coordinates to four coordinates to obtain the lower
bound, but cannot directly extrapolate the two feasible rows of four coordinates to five
coordinates. For single-point sections, d∆also shrinks but does not increase with K, so
when W is fixed, missing more coordinates will never make the distance between the two
types larger.
Proposition 2.8 (Monotonicity of Scalar Rows)
Let W ∈Fℓ×n
p
and add a row
u ∈Fpn below W to get W ′ ∈F(ℓ+1)×n
p
. Then ΛK(W ′) ≥ΛK(W), Λ∆
K(W ′) ≥Λ∆
K(W).
Proof: For any non-empty block family, parameter and symbol selection, let the original
amplitude vector be α = (α1, . . . , αℓ). The new amplitude vector is (α, β), where β is the
value of the same signed combination on the newly added scalar row. The original vector
non-zero coordinate set is included in the new vector non-zero coordinate set, because
the first ℓcoordinates maintain their original values, and the new coordinates will only
change the original zero vector to non-zero but not the non-zero coordinates to zero. Min-
imize all selections to get ΛK(W ′) ≥ΛK(W), the same is true for single-point sections.
Certification completed.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proposition 2.8
shows that adding scalar rows will only raise or maintain the block
spectrum, which is consistent with ”the more rows, the easier it is to inject”; but the lift
is not necessarily strict, and the new rows may be linearly related to the original rows or
insensitive to the minimum block family. The two propositions together provide a useful
comparison principle: shrinking the missing set and adding scalar rows will not reduce the
distance between the two types; conversely, enlarging the missing set or reducing scalar
rows may reduce the distance or even invalidate injectivity. In 4, the equality sign is
always true when p = 3 (C3 is empty and has no non-trivial blocks); when p = 5 and
n ≤4, the four-point block is only a non-zero multiple of the single-point vector, and
the minimum value of the block family is still the same as the single-point section, while
p ≥7 or p = 5, n ≥5 When the two-point block or four-point block is superimposed with
a single-point block, it will provide an additional difference direction for strict inequality.
15
3
Five-coordinate threshold:
Modulo five-four-point block,
modulo seven phase transition and prime number census
In this section, we find the minimum number of functional functions when the number
of omissions is at least five. All conclusions are obtained from the block spectrum criterion
of Theorem 2.1. When modulo five, C5 is empty, and the two-point blocks and odd-order
equal parts disappear, but the four-point isoparts of d = 2 and c = ±2 still exist, which
must be verified on the complete defect cluster; when modulo seven, the parameter set
has only two elements, the impossibility of two rows is exhausted by normalization, and
the feasibility of three rows is given by explicit witness; for 11 to 97 of prime numbers,
two lines of witness construct and verify prime numbers one by one. The three results
combined close the threshold of missing five coordinates on all odd prime numbers p ≤97.
Rank-six fu-
sion ring
20 classes
Subring lattice
Z2 gradings
Orbit sizes
Automorphism
types
Tensor
boundary
Figure L.2. Invariants extracted from the twenty rank-six fusion-table classes.
3.1
Modulo five complete block family, separation set and threshold
First fix an auxiliary concept that only covers a single point subfamily. The m column
vectors v1, . . ., vm in F ℓ
5 are called separate sets, if signed and mapped
(ε1, . . . , εm) ∈{±1}m 7→Pm
i=1 εi vi ∈F ℓ
5
It’s a single shot. Since p = 5 is odd, two symbolic vectors give the same sum if
and only if there exists nonzero a ∈{−1, 0, 1}m such that P ai vi = 0: If ε̸ = ε′, take
ai = (εi −εi′)/ 2, then ai ∈{−1, 0, 1} and not all zero; otherwise, if a ∈{−1, 0, 1}m
is non-zero, let εi = 1 in ai = 1, εi = −1 in ai = −1 and complete it appropriately,
and then let εi′ = εi −2ai, then ε, ε′ ∈{±1}m and signed are the same. Then single-
point separability is equivalent to the non-existence of the non-trivial {−1, 0, 1} relation.
Note that this is just an auxiliary criterion: the complete defect cluster of p = 5 also
includes four-point equal parts blocks and their signed sums with single-point blocks.
The complete condition is strictly stronger than single-point separation.
Theorem 3.1 (modulo five complete block family reduction, L4, Proved) Let
n ≥m ≥1, K ⊆{1, . . . , n} and |K| = m. Let ∆5(K) be all the following non-zero
16
vectors in F K
5 : a family of single points (any {−1, 0, 1} coefficients and not all zero);
and the signed sum of a finite number of disjoint four-point equal parts and single-point
blocks, where the support of each four-point block is four coordinates and the coefficients
are (±2, ±2, ∓2, ∓2) (there are exactly two +2 and two −2). Then ΦW is injective if and
only if Wδ̸ = 0 holds for all δ ∈∆5(K); therefore
[Proved]
m5(n, K) = min {ℓ≥1 :There exists W ∈F ℓ×m
5
, so that Wδ̸ = 0 holds } for all
δ ∈∆5(K).
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. According to Lemma 2.3, C5 is empty, so the two-point block (d = 1) and the
equal-part bipartite block where d is an odd number do not exist.
By the complete
classification of Lemma 2.1, when d is an even number, any c ∈F5 × \{±1} = {2, 3} can
be realized: the block of d = 2 takes coefficients c, −c on the four coordinates, that is,
(±2, ±2, ∓2, ∓2); The even blocks with the same parameters of d ≥4 are equal to the
union of d = 2 blocks on the defect vector; the degenerate blocks of c = ±1 belong to the
single-point family. In turn, each single-point coordinate flip is given a coefficient ±1, each
four-point block is given four ±2 coefficients, and the difference vectors of disjoint block
families can be superimposed. Then the fiber intradifference vectors divided by 2 belong
to the above ∆5(K), and each vector in ∆5(K) is realized by a flip of the corresponding
block family. According to Theorem 2.1 (i), ΦW is injective if and only if W is non-zero
everywhere on ∆5(K), and the formula is obtained by taking the minimum ℓ. When only
single-point families are retained, the separation set condition defined earlier is obtained;
the two are generally not equal. Certification completed.
Theorem 3.1
The problem is reduced to a finite verification on the complete defect
cluster ∆5(K). The single-point family itself still gives a lower bound for counting: the
signed sums of m single-point blocks must be different, and a total of 2m values fall into
5ℓelements of F ℓ
5, so 2m ≤5ℓ; the coordinate pair column gives an upper bound for
single-point separation, but it may not hold true for four-point blocks. m ≤7 When the
four-point block and the union of the four-point block and the single point all fall into
a small number of support types, they can be substituted one by one; when m = 8 the
coordinate pair matrix has exactly 96 non-zero zeroing defects, and a five-row matrix must
be used instead.
Theorem 3.2 (modulo five threshold table, L3, Proved) For 1 ≤m ≤7, we have
d5(m) = ⌈m log5 2⌉= ⌈m/ 2⌉; for m = 8, we have 4 ≤d5(8) ≤5. further,
[Proved]
For 1 ≤m ≤7, d5(m) = ⌈m log5 2⌉; for m = 8, 4 ≤d5(8) ≤5.
17
For m = 1, 2, . . ., 7, its values are 1, 1, 2, 2, 3, 3, 4; the lower bound of m = 8 is
⌈8 log5 2⌉= 4, and the explicit five-row matrix W (8) (see proof and Table 3.1) gives an
upper bound of 5, so d5(8) ∈{4, 5}. More specifically, the following table gives the lower
bound, upper bound, known value and witness for each m.
What the label preserves. Which branch is established under the set of pre-assumptions
”3.1 Modular Five Complete Block Family, Separate Sets and Thresholds” How it is
misread. Remove the pre-assumptions and treat it as an unconditional conclusion.
Table 3.1. Thresholds for modulo five complete defect clusters (m = 1 to 8)
m
2m
Lower
bound ⌈m
log5 2⌉
upper
bound
d5(m) or
interval
witness
Complete defect verification
1
2
1
1
1
coordinate pair
Pass
2
4
1
1
1
coordinate pair
Passed (8 defects)
3
8
2
2
2
coordinate pair
Passed (26 defects)
4
16
2
2
2
coordinate pair
Passed (80 defects)
5
32
3
3
3
coordinate pair
Passed (302 defects)
6
64
3
3
3
coordinate pair
Passed (1448 defects)
7
128
4
4
4
coordinate pair
Passed (7646 defects)
8
256
4
5
4 ≤d5(8) ≤5
Five-row matrix
W (8)
Passed (40230 defects, 0 zeroes)
Proof. Lower bound: The signed sums of m single-point blocks must be different in pairs,
and a total of 2m values fall into 5ℓelements of F ℓ
5, so 2m ≤5ℓ, taking the base 5 logarithm
gives ℓ≥m log5 2; because ℓis an integer, ℓ≥⌈m log5 2⌉. The upper bound of m ≤7:
take the coordinate pair in F ℓ
5
{e1, 2e1, e2, 2e2, . . . , eℓ, 2eℓ},
Total 2ℓcolumns. For a single-point family, the column-wise coordinate sum of any
subset is equal to δi + 2ηi at the ith coordinate, where δi, ηi ∈{0, 1}, the value traverses
{0, 1, 2, 3}, and the four values in F5 are different from each other; different coordinates
are independent, so 2ℓColumns of 22ℓsingle points are signed and pairwise different. For
a four-point block, since p = 5, m ≤7 has at most one four-point block, and its coefficient
to support four coordinates is ±2; within each coordinate pair, the block occupies at most
two coordinates. If it occupies two coordinates, the weights of the two columns are 1 and
2, and the sum is a + 2b (a, b ∈{±2}). The possible values are 1, 2, 3, and 4 are never
zero; if they occupy only one coordinate, they are ±2 or ±4, which are also not zero.
When adding the single-point coefficients ±1 on the remaining coordinates, all 4 subset
types, 6 symbol types and the remaining single-point symbols are substituted one by one,
and the complete defect numbers of m = 4, 5, 6, 7 are 80, 302, 1448, 7646. The coordinate
pair matrix is all non-zero on these vectors. Therefore, when m ≤7, the coordinate pair
matrix satisfies the completeness criterion, d5(m) ≤⌈m/ 2⌉.
For m = 1 to 7, ⌈m log5 2⌉and ⌈m/ 2⌉are equal to 1, 1, 2, 2, 3, 3, 4 in sequence,
so d5(m) is equal to this common value. When m = 8, the coordinate pair matrix has
exactly 96 zeroing vectors among the 40230 complete defect vectors, and the four-row
upper bound cannot be given anymore; instead, the following explicit five-row matrix
W (8) is used (the first five columns are the standard basis, and the last three columns
18
are as shown in the matrix): The five rows of W (8) are in sequence: (1, 0, 0, 0, 0, 1, 1, 4),
(0, 1, 0, 0, 0, 3, 2, 1), (0, 0, 1, 0, 0, 1, 4, 2), (0, 0, 0, 1, 0, 1, 4, 0), (0, 0, 0, 0, 1, 0, 0, 4); the column
vector is (1, 0, 0, 0, 0), (0, 1, 0, 0, 0), (0, 0, 1, 0, 0), (0, 0, 0, 1, 0), (0, 0, 0, 0, 1), (1, 3, 1, 1, 0),
(1, 2, 4, 4, 0), (4, 1, 2, 0, 4). Directly enumerate the 40230 vectors of ∆5(K), W (8)δ are all
non-zero, including 6560 single points, 33250 four-point blocks and unions with single
points, and 420 two non-intersecting four-point blocks; therefore d5(8) ≤5. Certification
completed.
Corollary 3.1 For 1 ≤m ≤7, m5(n, K) = d5(m) = ⌈m log5 2⌉= ⌈m/ 2⌉; for m = 8,
there is 4 ≤m5(n, K) ≤5; for any m ≥1, there is a general bilateral estimate
[Proved]
⌈m log5 2⌉≤m5(n, K) ≤⌈m/ 2⌉.
It has not yet been determined whether the lower bound of 4 when m = 8 and the
upper bound of 5 given by the Five Elements Witness can be reduced to 4; there is also
a gap when m ≥9. For example, m = 9, the lower bound is 4 and the upper bound is
5. The difference between p = 5 and p ≥7 is that although there is no two-point block
in module five, the four-point block is enough to invalidate the coordinate pair witness
of m = 8; two non-trivial parameters appear in module seven, and the block family
condition makes the threshold jump from two to three when the number of omissions is
from four to five.
As an intuitive example of Theorem 3.2, take m = 4 and ℓ= 2. The sixteen signed
symbols of the four columns e1 = (1, 0), 2e1 = (2, 0), e2 = (0, 1), 2e2 = (0, 2) and the four
values 3, 4, 1, 2 of ±1 ± 2 are taken on the first coordinate, that is, F5 There are four
mutually different elements in; the second coordinate independently takes the same four
values. Therefore, the sixteen ordered pairs (4, 4) are all different, forming a four-element
separation set in F 2
5 ; the image of the unique four-point block vector (2, 2, −2, −2) in two
lines is (2 + 4, 2 + 4) = (1, 1) and (2 −4, 2 −4) = (3, 3), are all non-zero, so the complete
criterion also passes, d5(4) = 2. Note that the signed sum must be used here instead of
the subset sum: if we only look at the subset sum, the three numbers {0, 1, 2} are limited
by 5 elements modulo 5 and can only accommodate at most 2m subsets. The signed sum
and the subset sum only differ by a fixed translation and reversible factor of 2, and the
information count is the same as 2m ≤5ℓ. 3m cannot be regarded as a counting base: the
difference between two symbolic vectors is only taken as ±2 at the coordinate where the
flip occurs, and the coefficient of the unflipped coordinate is zero, which does not produce
an independent {−1, 0, 1} three-choice count; misuse of 3m will result in a stronger lower
bound without basis.
When m ≥8, a gap appears between the lower bound ⌈m log5 2⌉and the upper bound
of the coordinate pair: m = 8 When 28 = 256 > 125 = 53 Excluding three dimensions,
the coordinate pair gives a five-row upper bound with exactly 96 zeroing defects, an
explicit five-row matrix W (8) The upper bound of 5 is still given, and whether the four
rows exist has not yet been determined; when m = 9, the lower bound is 4 and the upper
bound is 5, because 29 = 512 > 125 excludes three dimensions and the coordinate pair
only gives 8 columns and requires 5 dimensions. The essence of the gap is the avoidance
19
problem of complete defect clusters in F ℓ
5; this article lists m ≤7 as a proven exact value,
m = 8 as a double boundary, and m ≥9 is retained in the open list in 6.2, without
constructing coordinate pairs to pretend to be optimal values outside the upper bound.
What the label preserves. Which branch is established under the set of pre-assumptions
”3.1 Modular Five Complete Block Family, Separate Sets and Thresholds” How it is
misread. Remove the pre-assumptions and treat it as an unconditional conclusion.
3.2
Thresholds of modulo 75 coordinates and 6 coordinates
Theorem 3.3 (modulo seven-five and six-coordinate phase transition, L4,
Proved) For n ≥5, K ⊆{1, . . . , n}, |K| = 5, there is m7(n, K) = 3; for |K| = 6, there
is m7(n, K) = 3. More generally, for any m ≥5, m7(n, K) ≥3.
[Proved]
What the label preserves. Which branch is established under the set of pre-assumptions
of ”3.2 Thresholds of Modular 75 Coordinates and 6 Coordinates” How it is misread.
Remove the pre-assumptions and treat it as an unconditional conclusion.
Proof. According to the number reduction of type Theorem 3.1, we only need to examine
K = {1, . . . , m}, and the number of column vectors is the missing number. Two lines
are impossible when the proband m = 5. Let W ∈F 2×5
7
be any two-row weight matrix.
If the rank of W is less than 2, then its image space has at most 7 elements, and the 32
signed sums of the five single-point blocks must collide; if the rank is 2 but a column is
zero, flipping the sign of the coordinate does not change the single-point signed sum and
still collides. Therefore, we only need to consider a matrix with rank 2 and five columns
all non-zero. Rank 2 ensures that there are two linearly independent columns; use column
permutation to put these two columns into the first two positions, and then use GL2(F7)
to left multiply. Left multiplication is a reversible linear transformation. It does not
change whether the sum of any signed amplitudes is zero, so it does not change whether
the block spectrum is zero. Therefore, the first two columns can be set as e1 = (1, 0) and
e2 = (0, 1). If the remaining three columns are equal to e1 or e2, the same column will
appear, and the two-point block amplitude c(wi−wj) is zero and has been eliminated; the
three columns are also not equal to each other. Therefore, the remaining three columns
are taken from the mutually distinct ternary subsets of the set F 2
7 \ {0, e1, e2}. The set
has 49 −3 = 46 elements, and the number of candidates is C(46, 3) = 15180.
For each candidate, first check whether the 32 signed sums of all five single-point
blocks are pairwise different. The results of the inspection are listed in the second row of
Table 3.2: only 320 out of 15180 candidates passed. Continue to check the block family
containing one two-point block and three single-point blocks for these 320 candidates,
that is, divide the five coordinates into {i, j}, {a}, {b}, {c} and let the two-point block
parameter c0 traverse C7 = {2, 5}; it is required to pair all pairs, all parameters and all
16 symbols, with symbols and pairwise differences. The inspection results are listed in
the third row of Table 3.2: the number of passes is 0. Therefore there are no two rows of
weights such that ΛK(W) > 0, so m7(n, K) ≥3.
20
Table 3.2. Normalized exhaustive hierarchical statistics of the weights of two rows of modular
75 coordinates
Inspection phase
number of
candidates
Number
of passes
Description
Total number of
normalized candidates
15180
15180
The first two columns are reduced to e1, e2, and the remaining
three columns are taken from the 46-element set
single point block
condition
15180
320
32 signed and pairwise differences
One two-point block
plus three one-point
blocks
320
0
C7 = {2, 5}, all matching and sign checking
A four-point equal
parts block plus a
single-point block
320
80
Only for independent stage reading, not a necessary condition
Two two-point blocks
plus one single-point
block
320
20
Only for independent stage reading, not a necessary condition
The last two rows of Table 3.2 are the pass numbers independently counted on the
320 candidates that passed the single-point condition, which are used to illustrate the
distribution of non-trivial blocks on different types; to prove that two rows are impossible,
only the zero pass number in the third row is required. The third line has exhausted all
block families that contain a two-point block, so there is no need to check the remaining
types to conclude that all 320 candidates have failed; the complete program also reaches
the same conclusion by checking all types family by family.
Prove again that three lines are feasible when m = 5. Take the following 5 × 3 weight
matrix, and the ith row is the three-dimensional weight vector of the ith coordinate:
Table 3.3. Three-scalar explicit witness for modulo seven-five coordinates and six-coordinates
(listed by coordinate column vector)
Coordinates i
Column vector wi of W5 (three
scalars)
Column vector wi of W6 (three scalars)
1
0, 6, 3
1, 2, 3
2
2, 4, 5
2, 0, 2
3
1, 4, 4
5, 5, 4
4
1, 2, 5
3, 3, 3
5
5, 0, 4
3, 0, 3
6
Not applicable
3, 1, 4
The ith row in the table is the column vector wi ∈F 3
7 of the ith coordinate, and the
three numbers are the weights of the three scalar functionals on this coordinate. Equiv-
alently, the three lines of W5 are (0, 2, 1, 1, 5), (6, 4, 4, 2, 0), (3, 5, 4, 5, 4), and the three
lines of W6 (1, 2, 5, 3, 3, 3), (2, 0, 5, 3, 0, 1), (3, 2, 4, 3, 3, 4). Directly check all admissible
block families, all C7 parameters and all symbols, W5 and W6 pass; the program reads
w5ok = true, w6ok = true. Therefore m7(n, K) ≤3. Combined with the lower bound,
the threshold is 3 when m = 5.
The final proof is m = 6. If the weight of two rows is injective on six coordinates, limit
it to any five coordinates and only examine the block family within these five coordinates.
The weight of the two rows obtained should be injective on five coordinates, which cannot
be inconsistent with the two rows of m = 5; therefore m7(n, K) ≥3. The upper bound is
21
given by W6 in Table 3.3, so the threshold is also 3 when m = 6. For any m ≥5, take any
five-element subset of K and restrict it, that is, m7(n, K) ≥3. Certification completed.
The proof of Theorem 3.3 contains a verifiable finite certificate: the three numbers
15180, 320, and 0. The normalization step matrixizes any two rows into one of 15180
candidates, this step is pure linear algebra; the single-point condition compresses the
candidates to 320, this step only checks 32 signed sums; the last block family of two-point
blocks plus three single-point blocks eliminates all 320 candidates, this step only involves
two parameters c ∈{2, 5}. The verification of the three-line witnesses W5 and W6 also
only requires a finite number of in-table multiplications. No step relies on random searches
or unverified heuristics.
The above singular situations in normalization can be summarized item by item as
follows. Let W be a q × 5 matrix, q ≤2. If there are zero columns, the amplitude of
the single-point block {i} is zero, immediately giving a non-injection, so we only need to
examine matrices with five columns all non-zero. If q = 1, or q = 2 but the two rows are
linearly related, then the sum of the signed amplitudes of the five single-point blocks all
falls in the image space of the matrix; the image space is at most one dimension and has
at most 7 elements, and all signed vectors have 25 = 32, so there must be collisions. So
we only need to examine the 2 × 5 matrix of rank 2.
For a full rank 2 × 5 matrix, left multiplication GL2(F7) sends the first two linearly
independent columns to e1 = (1, 0) and e2 = (0, 1). Assume this step has been completed.
The remaining three columns must all be non-zero; if one of the columns is equal to e1 or
e2, or two of the columns are the same, then the same column appears, and the two-point
block amplitude is zero and has been eliminated. Therefore, the remaining three columns
are taken from the mutually different ternary subsets of F 2
7 \ {0, e1, e2}, with a total of
C(46, 3) = 15180 candidates. Column permutation only relabels the coordinates, but
does not change the set of admissible block partitions and whether each signed sum is
zero, so the column order is fixed without loss of generality. After applying the five-point
single-point condition, 320 candidates passed; of these 320 candidates, the independent
stage of a four-point equal block plus a single-point block passed 80, the independent stage
of two two-point blocks plus a single-point block passed 20, and the full C7 parameter
check of a two-point block plus three single-point blocks passed 0. The readings at the
above stages are enumerated by the standard library and recorded in Table 3.2 and the
reading ledger.
As a direct check of the three-scalar witness W5, the five columns in the table w1 =
(0, 6, 3), w2 = (2, 4, 5), w3 = (1, 4, 4), w4 = (1, 2, 5), w5 = (5, 0, 4) are all non-zero; the
first two columns constitute The determinant of the submatrix of 2 × 2 is 0 · 4 −2 · 6 =
−12 ≡2̸ = 0, so the rank of W5 is 2. The amplitude of the single-point block is ±wi,
and all five columns are non-zero, so all single-point blocks pass. The amplitude of the
two-point block is c(wi −wj), and the block-level symbol absorbs the overall sign change;
because c ∈C7 = {2, 5} is invertible, the block itself is non-zero if and only if wi̸ = wj.
More generally, the amplitude of the union of a two-point block with several one-point
blocks is c(wi −wj) + P εk wk (and overall negative), requiring that for every c ∈C7,
for every symbol choice, we get a non-zero vector in F 3
7 . The amplitude of the four-point
22
equal parts block is c(wi + wj −wk −wl), and the six-point block does not appear when
m = 5. The program inserts 41 block divisions and 111 parameterized block families one
by one and checks all symbols, outputting w5ok = true; the same check pair W6 outputs
w6ok = true. Rather than checking just a single example, this covers the entire family of
nonempty admissible blocks required by Theorem 2.1.
3.3
Twenty-one prime numbers from 11 to 97
Theorem 3.4 (Missing five-coordinate two-row census, Measured)
For all
twenty-one prime numbers p from 11 to 97, there are mp(n, K) = 2 (n ≥5, |K| = 5).
Each prime corresponds to an explicit 2×5 weight matrix, all passing block family checks.
[Measured]
What the label preserves. Which branch is established under the set of presumptions
”3.3 Twenty-one prime numbers from 11 to 97” How it is misread. Remove the pre-
assumptions and treat it as an unconditional conclusion.
Proof. Lower
bound:
According
to
Lemma
2.6,
a
single
scalar
is
impos-
sible
on
four
coordinates,
so
it
is
also
impossible
on
any
five
coordi-
nates,
so
mp(n, K)
≥
2.
Upper
bound:
For
each
prime
number
p
∈
{11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97},
give
2 × 5
weight matrix Wp one by one.
Substituting the five column vectors of Wp into all
admissible block families of Lemma 2.1, check whether the signed amplitude sum is
zero family by family; check covering all single-point block families, all two-point block
families, all four-point and other block families and their non-intersection unions. All
twenty-one matrices passed, the number of passes was 21, and the number of primes was
21. The complete matrix is listed in Appendix C Table C.1. Certification completed.
For the convenience of checking, the five column vectors (5, 0), (5, 3), 6, 4), (2, 4), (5, 2)
of the weight matrix W11 of p = 11 are given. Equivalently, the two lines are (5, 5, 6, 2, 5)
and (0, 3, 4, 4, 2); the 32 signed sums of its five single-point blocks differ in pairs in (F11)2,
and the entire family of nontrivial blocks also has no zero-amplitude sum. The matrices
corresponding to the remaining twenty prime numbers are also given in Appendix C.
Corollary 3.2 (The missing five-coordinate threshold is closed on odd primes
p ≤97) Let n ≥5, K ⊆{1, . . . , n}, |K| = 5. but
[Proved]
mp(n, K) = 5 (p = 3), 3 (p = 5 or p = 7), 2 (p is a prime number from 11 to 97).
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. When p = 3, the core of the diagonal scalar map W : F 5
3 →F ℓ
3 of any ℓ< 5
contains the non-zero vector v; every v ∈F 5
3 can be written as v = ε −ε′ and ε,
23
ε′ ∈{±1}5, because by coordinates vi = 0 takes (1, 1), vi = 1 takes (−1, 1), vi = −1
takes (1, −1). Therefore, the two diagonal symbol matrices give the same ℓscalar values,
ΦW is not injective; ℓ= 5 It is feasible to directly read out the five coordinates, so m3 = 5.
p = 5 Taking m = 5 from Theorem 3.2, we get 3. p = 7 From Theorem 3.3 we get 3. p
is 2 from Theorem 3.4 for prime numbers from 11 to 97. Certification completed.
Table 3.4. Summary of the minimum number of functional functions missing five coordinates
in p ≤97
Prime range
Number
of prime
numbers
Minimum number of
functional functions
evidence
p = 3
1
5
Nuclear argument and direct reading
p = 5
1
3
Theorem 3.2, F 3
5 coordinate pair witness
p = 7
1
3
Theorem 3.3, W5 three lines of witness
11 ≤p ≤97
21
2
Theorem 3.4, 21 explicit two-line witnesses
total
24
−
All odd prime numbers p ≤97 are closed
Theorem 3.4 is of type Measured because it relies on item-by-item checking of 21 finite
matrices rather than a construction formula that holds uniformly for all primes. The 21
prime numbers cover various combinations of small features, large features and different
quadratic feature symbols on Fp, and no exceptions have been observed so far; however,
upgrading these witnesses to an infinite family requires a consistent estimate of the dis-
tribution of the parameter c, which is not considered a proven theorem in this article. It
can be confirmed that this article has eliminated all cases of missing five-coordinate small
primes in p ≤97, and the remaining problems start from p ≥101.
The results in this section also provide a structural comparison. Modulo five m ≤7
when the threshold is exactly met by the information count and coordinate pair witness,
m = 8 when the four-point block invalidates the coordinate pair leaving only 4 ≤d5(8) ≤
5; when modulo seven the threshold is raised because C7 is not empty, and both rows fail
out of 15180 normalization candidates;p ≥11 when two lines are feasible again, at least
until p = 97. The threshold raising only occurs for the smallest non-empty parameter
set, which suggests that the size and distribution of Cp rather than the simple domain
size determine the feasibility of the two rows. The complete table of p = 3, 5, 7, 11 to 97
also shows: the known four-coordinate threshold p ≥5 is two and cannot be extrapolated
to the five-coordinate level as it is, p = 5, 7 are two real exceptions at the five-coordinate
level.
A summary of the testimonies of 21 prime numbers shows that 11 of the 21 prime
numbers modulo four modulo three, and 10 modulo four modulo one. There are witnesses
for both categories.
All witnesses have passed the check of single-point blocks, two-
point blocks, four-point blocks and all non-intersections one by one in the accompanying
script recheck −QRT.py; this script directly recalculates all symbolic sums according to
Theorem 2.1, without relying on the intermediate log of the search process.
24
3.4
Monotonicity and general bounds of threshold function
Putting together the prime-by-prime table of the missing five coordinates, we can
extract several general properties that hold for any m. Hereinafter, mp(m) is the minimum
number of lines to make ΛK(W) > 0, where |K| = m; is reduced by the number. It has
nothing to do with the specific position of K in {1, . . . , n}, and only depends on p and
m.
Proposition 3.1 (Monotonicity) For fixed odd prime numbers p and positive integers
m, we have mp(m) ≤mp(m + 1).
Proof: Let the columns of W ∈Fℓ×(m+1)
p
satisfy
ΛK(W) > 0 on K = {1, . . . , m + 1}. Delete the m + 1th column to get W ′ ∈Fℓ×m
p
.
Any non-empty admissible block family in K′ = {1, . . . , m} is still an admissible block
family in K, and its signed amplitude sum only uses the first m columns. Therefore, from
ΛK(W) > 0, the family is not zero under W ′; therefore ΛK′(W ′) > 0, W ′ is the ℓrow
feasible weight on m coordinates, mp(m) ≤ℓ. Take the bound ℓ= mp(m + 1) to get it.
Certification completed.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proposition 3.2 (lower bound on counting) If ℓrow weight satisfies Λ(W) > 0 on
m coordinates, then 2m ≤pℓ, so mp(m) ≥⌈m logp 2⌉. Proof: Consider the block family
Fm = {{1}, . . . , {m}} in which all m single-point blocks are flipped simultaneously. For
each symbolic vector ε ∈{±1}m, the sum of signed amplitudes is P εi wi ∈Fℓ
p; if
there is ε̸ = ε′ to make the two equal, the subtraction is P(εi −εi′)wi = 0. Because
εi −εi′ ∈{0, ±2} and p is an odd number, after dividing by the reversible 2, we get
the non-empty subset I = {i : εi̸ = εi′} The linear relationship of the coefficient ±1 on
FI is a family of single-point blocks on this subset whose corresponding signed sum is
zero, contradicting Λ(W) > 0. Therefore, 2m vectors are different in pairs, and Fℓ
p has
only pℓelements, so 2m ≤pℓ. Take the logarithm and round up to get the lower bound.
Certification completed.
[Proved]
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proposition 3.3 (Upper bound for coordinate pair construction) For p ≥5 and
any m ≥1, there is mp(m) ≤⌈m/ 2⌉. Proof: Let ℓ= ⌈m/ 2⌉. If m = 2ℓ, in the ith scalar
row, take the 2i−1th column as 1 and the 2ith column as 2; if m = 2ℓ−1, the first 2ℓ−2
columns are also configured in pairs, and the last column only takes 1 in the ℓth row. For
25
each pair of columns {ei, 2ei}, the four signed sums ±1 ± 2 in Fp are 3, −1, 1, −3; Fp
CCP line, forcing p ≤3). For all ℓcoordinates to be independently valued, the signed
sum vector traverses the Cartesian product of the four values of each coordinate, a total
of 4ℓ≥2m vectors, and since each coordinate is independent, the mapping ε 7→W(ε)
is injective; by the equivalence in the proof of Proposition 3.2, Λ(W) > 0. Therefore
mp(m) ≤ℓ. Certification completed.
[Proved]
Three propositions explain the structure of Table 3.4: m ≤7 The lower information
bound of modulo five ⌈m log5 2⌉happens to meet the coordinate pair upper bound ⌈m/
2⌉, giving the exact values 1, 1, 2, 2, 3, 3, 4; m = 8 When the coordinate pair appears 96
There is a zeroing defect, and the five-row explicit matrix only gives the upper bound 5
and the lower bound 4; when m = 9, the lower bound 4 and the upper bound 5 are also
separated, forming the open boundary of 6.2. Modulo seven and medium primes, the
real obstacles come from the two-point block and isopart block when Cp is non-empty;
the obstacle for p = 5 comes from the four-point block of d = 2. Therefore, the threshold
table cannot be derived by counting arguments alone, but must be checked block by
family. Proposition 3.1 also shows that the threshold does not decrease with m, which is
consistent with the step shape of thresholds 2 or 3 starting from m = 5 in Table 3.4.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
4
Full-fiber scalar distance, diagonal full distance and equal sign
boundary
This section compares two sections of the same block spectrum: taking only single-
point blocks to obtain the diagonal subcode distance d∆(W), taking all admissible blocks
to obtain the full-fiber scalar distance dscalar(W). Both only count errors on the scalar
channel ℓread values, and all off-diagonal layers are credible. The main theorem has
been given dscalar(W) ≤d∆(W); this section finds the exact prime number threshold for
d∆to reach the full distance ℓ, determines when the equal sign is constant for all W, and
gives an explicit strict inequality witness in the range where the equal sign can fail.
4.1
Block family formula for full-fiber scalar distance
Theorem 4.1 (Exact block family formula for full-fiber scalar distance, L4,
Proved) Let p be an odd prime number, n ≥2, K ⊆{1, . . . , n} non-empty, W ∈Fℓ×n
p
.
If ΦW is injective, then
[Proved]
dscalar(W) = minF,c,ε # {t ∈{1, . . . , ℓ} : P
C∈F εCαt(C; cC)̸ = 0},
26
Among them, F traverses all non-empty pairwise disjoint admissible block families in
K, cC ∈Cp traverses the parameters of non-single-point blocks, ε ∈{±1}|F| traverses
symbols. If ΦW is not injective, then dscalar(W) = 0.
What the label preserves. An exact count or structural description of a finite object: the
numerical value is determined by explicit parameters and does not carry an assertion of
computational difficulty. How it is misread. Read counting formulas as proofs of difficulty,
or asymptotic conditions as numerical approximations for small parameters.
Proof. For any two different matrices S, S′ ∈Ωn(p) satisfying S|O = S′|O and S|Kc =
S′|Kc, by Lemma 2.1, their difference only occurs on a certain non-empty admissible block
family F within K. Let the base amplitude of each block C be α(C; cC) and the flip sign
be εC, then the difference in scalar readings of the two matrices is 2 P
C∈F εCα(C; cC).
Because p is an odd prime, 2-invertible, and the set of zero coordinates of the difference
vector is exactly the same as the set of zero coordinates of P
C∈F εCα(C; cC), the Ham-
ming distance between two scalar readings is equal to the number of nonzero coordinates
of the sum vector. The formula is obtained by taking the minimum of all S, S′; if ΦW is
not injective, there exists a pair of S̸ = S′ such that the difference vector is zero and the
Hamming distance is zero, consistent with the convention. Certification completed.
The formula reduces the calculation of dscalar(W) from traversing Ωn(p)2 pairs to
traversing finite block families and finite symbols. Each block family has at most m
blocks, and the parameters only take the elements in Cp. Therefore, for the prime num-
ber p and the missing number m, the amount of calculation is limited. More importantly,
it gives an accurate criterion for the distance to be one: dscalar(W) = 1 if and only if there
is a non-empty admissible block family and symbols and parameters, so that the signed
amplitude and vector have exactly one coordinate that is non-zero. The strict inequality
witnesses in 4.4 are all constructed according to this criterion.
Note that the two types of block families contribute to distance in opposite directions.
The one-point block family gives the signed sum of wi, and the non-one-point block family
gives the signed sum of c(wi −wj) or c(P
U w −P
V w). The amplitude of a two-point
block c(wi −wj) and the single-point difference wi −wj only differ by the non-zero factor
c. They form the same straight line in Fℓ
p, but the coefficient does not need to be ±1;
when adding the two-point block to other blocks, the parameter c It can act as a multiple
of continuous change and may accurately offset certain coordinates. This is exactly the
mechanism by which the equal sign fails at p ≥7.
By taking a small value of ℓ, you can directly see the hierarchical meaning of the
formula. When ℓ= 1, the signed amplitude sum is a scalar in Fp; as long as ΦW is
injective, no block family gives zero, so dscalar(W) = 1, and a nonzero wi of a single-
point block also gives d∆(W) = 1, the two are automatically equal, which is consistent
with the simple corollary of 2. When ℓ= 2, the distance has only two levels: 1 and
2: dscalar(W) = 2 If and only if each block family amplitude vector has two non-zero
coordinates at the same time; as long as there is a block family amplitude that falls on a
certain coordinate axis (the first coordinate is zero or the second coordinate is zero), the
distance is reduced to 1. The construction of Theorem 4.4 is exactly to let the amplitude
27
of a two-point block plus a single-point block equal to (0,non-zero) or (non-zero, 0). As
ℓincreases, the distance can take on all integers between 1 and ℓ, and the vector with
the smallest support does not necessarily come from a family of single-point blocks; this
is why the full family of blocks of Theorem 4.1 is needed instead of just examining the
diagonal sections.
W can also be regarded as a linear mapping W : Fpn →Fℓ
p, and the difference vector
a is sent to Wa; for the diagonal sign difference, there is a ∈{−1, 0, 1}n, and for the
general fiber difference a, it comes from the disjoint support of several parameter blocks.
dscalar(W) is the minimum number of non-zero coordinates of Wa when a traverses all
fiber difference vectors. This reading interprets the ”block parameter c” as allowing the
difference vector to take any non-zero multiple in the direction of the two-point block,
while the single-point block only allows multiples ±1; the parameter set Cp is exactly
the admissible set of these additional multiples. When Cp is empty, multiples cannot
expand, and the two minimization problems overlap; when Cp is non-empty, additional
multiples can adjust the length of a, making certain linear combinations fall into a smaller
coordinate subspace.
4.2
The exact threshold for diagonal subcodes to reach full distance
Theorem 4.2 (Row-wise separation of diagonal full distances and prime thresh-
old, L3, Proved)
Let p be an odd prime number, n ≥1, ℓ≥1, W ∈Fℓ×n
p
. Then
d∆(W) = ℓif and only if every row of W is the signed sum mapping of w ∈Fpn
[Proved]
ε ∈{±1}n 7→Pn
i=1 εi wi ∈Fp
It’s a single shot. There exists W ∈Fℓ×n
p
such that d∆(W) = ℓif and only if p ≥2n;
when p ≥2n, take every line of W as (1, 2, 4, . . . , 2n−1). This existence is independent of
ℓ: as long as p ≥2n, for any ℓ≥1 there is a weight matrix of d∆(W) = ℓ.
What the label preserves. The two-way equivalence described in ”Row-by-line separation
of diagonal full distance and prime threshold, L3, Proved”: both directions are established
on the given class, and removing either direction only leaves one-sided implication. How
it is misread. Use one of the directions alone as a sufficient condition.
Proof. According to Theorem 2.1(iii), d∆(W) = min # {t : wt · a̸ = 0}, the min-
imum traversal is non-zero a ∈{−1, 0, 1}n.
Then d∆(W) = ℓiff for every nonzero
a ∈{−1, 0, 1}n and every t ∈{1, . . . , ℓ} there is wt · a̸ = 0. Fixed t, the condition ”for all
non-zero a ∈{−1, 0, 1}n there is wt · a̸ = 0” is equivalent to the row map ε 7→ε · wt injec-
tive on {±1}n: if the row map is not injective, it exists ε̸ = ε′ makes P(εi −εi′)wi = 0;
since p is an odd number, dividing by 2 gives non-zero a = (ε −ε′)/ 2 ∈{−1, 0, 1}n and
wt · a = 0. On the contrary, if wt · a = 0 holds for some non-zero a ∈{−1, 0, 1}n, let
εi = 1 at ai = 1, εi = −1 at ai = −1, and fill in ai = 0 1. Let εi′ = εi −2ai, then ε,
ε′ ∈{±1}n are different and signed and the same. Therefore d∆(W) = ℓis equivalent to
every row satisfying the injective condition.
Reconfirm the existential threshold. If there is W such that d∆(W) = ℓ, then the 2n
28
signed sums of w in its first row must take 2n different Fp elements, so 2n ≤p. On the
contrary, suppose p ≥2n, take a row w = (1, 2, 4, . . . , 2n−1). The weight sum of its 2n
subset on {0, 1}n is 0, 1, . . ., 2n −1. These integers are smaller than p, so the modulus p
is different. The signed sum P εi−1
i2
is equal to 2 P
i:εi=1 2i−1 −(2n −1), which is an affine
function of the subset sum, so 2n signed sums are also different. Taking each row of W
as this w, then each row satisfies the above injective condition, d∆(W) = ℓ. Certification
completed.
Theorem 4.2
presses the construction threshold of full distance to the lower bound
of information theory.
Early hyperplane counting regarded the bad row corresponding
to each non-zero a ∈{−1, 0, 1}n as a hyperplane, obtaining a sufficient condition for
p > ℓ(3n −1); the threshold grows linearly with ℓ. The exact threshold p ≥2n comes only
from the fact that a row must hold 2n signed sums, independent of ℓ; the binary weight
(1, 2, 4, . . . , 2n−1) makes the subset sum exactly fill 0 to 2n −1 without modulo p folding.
Therefore, multiple rows can share the same row weight, and full distance does not require
ℓnew independent constructions.
Corollary 4.1 (Minimum feasible prime number table)
For n = 1 to 8, the
smallest odd prime number that makes the diagonal subcode full distance ℓexist is as
follows.
[Proved]
What the label preserves. The existence of the object under given assumptions; exis-
tence itself does not include constructability and uniqueness How it is misread. Read as
explicitly constructible, computable, or unique.
Table 4.1. The smallest feasible odd prime numbers with full distance of diagonal subcodes
(n = 1 to 8)
n 2n
Minimum odd
prime number
pmin
A line of witness (1, 2, 4, . . . ) length
Verify
1
2
3
1
Pass
2
4
5
2
Pass
3
8
11
3
Pass
4
16
17
4
Pass
5
32
37
5
Pass
6
64
67
6
Pass
7
128
131
7
Pass
8
256
257
8
Pass
The smallest odd prime number in Table 4.1 is calculated according to ”the smallest
odd prime number not less than 2n”: n = 3, the first odd prime number after 8 is 11,
n = 5, the first after 32 is 37, n = 6, the first after 64 is 67, n = 7, the first after 128 is
131, when n = 8, the first one after 256 is 257. The verification column is obtained by
29
directly enumerating all 2n signed sums of a row’s weights; for n = 1 to 8, all pass, and
the reading is consistent with the construction of Theorem 4.2. Especially when n = 8
28 = 256, 257 is a Fermat prime number, and the 256 signed sums of binary weights 1, 2,
4, 8, 16, 32, 64, 128 are exactly odd numbers −255, −253, . . ., 253, 255 modulo 257 all
possible values.
It is necessary to distinguish between the injectivity of d∆and ΦW.
d∆(W) = ℓ
only guarantees that the scalar difference within the diagonal subcode is non-zero, but
does not guarantee that the full fiber containing non-diagonal layers has no collision; the
latter must be determined by the entire block family criterion of Theorem 2.1 (i). The
conclusion of Theorem 4.2 is only about diagonal subcode distances and does not claim
that binary weights themselves make ΦW injective. The strict inequality witness in 4.4
tests injectivity and d∆= 2 separately. The two conditions are different and the evidence
is also different.
Several minimum thresholds can be checked manually. n = 1 when pmin = 3: The two
signed sums of a row of weights (1) are 1, 2, and are different in F3 with a distance of 1.
When n = 2 pmin = 5: The four signed sums of a row of weights (1, 2) are ±1 ± 2, that
is, 3, 4, 1, 2, exactly traversing F ×
5 , and the four sums are different in pairs; and when
p = 3, the four sums need to be packed into three domain elements, and two of them
must be equal. n = 3 when pmin = 11: The eight signed sums of the weights (1, 2, 4) are
±1 ± 2 ± 4, which as integers are −7, −5, −3, −1, 1, 3, 5, 7, modulo 11, respectively. 4,
6, 8, 10, 1, 3, 5, 7 are still eight different elements; and when p = 7 8 > 7, the drawer
principle excludes any row. When n = 4 pmin = 17: The sixteen sums of weight (1, 2, 4, 8)
are odd numbers −15, −13, . . ., 15, modulo 17. They are different in pairs; p = 11 or
13 are excluded because 24 = 16 > 11, 13. These checks are consistent with the check
columns of Table 4.1, and also indicate that the source of the smallest prime entry is
simply a comparison of 2n with a prime number, rather than additional number theory
conditions.
4.3
The boundary where the equal sign always holds
Theorem 4.3 (Boundary where the equal sign always holds, L3, Proved) Let
W ∈Fℓ×n
p
. If p = 3, or n ≤2, or p = 5 and n ≤4, then there is always dscalar(W) =
d∆(W) (both are zero at the same time or positive at the same time).
[Proved]
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proof. If p = 3, according to Lemma 2.3, C3 is empty, and there is no four-point block
parameter in F3× = {±1}, only single-point blocks may appear in the fiber, so the entire
admissible block family is the same as the single-point block family, dscalar(W) = d∆(W).
If p = 5 and n ≤4, C5 is empty to exclude two-point blocks and odd-order equal parts
blocks; d = 2’s four-point block only appears once in n = 4, and its defect vector c(1U−1V )
30
(c = ±2) is a certain {±1} The coefficient is a non-zero scalar multiple of the single-point
vector, so its scalar reading support is the same as the corresponding diagonal difference
vector; there is no four-point block when n ≤3; two non-intersecting four-point blocks
require 8 coordinates and are impossible to occur. Therefore, each additional vector in the
minimal set corresponds to a diagonal vector with the same support, and the minimum
is dscalar(W) = d∆(W).
Let n = 2 below (p = 3, 5 has been processed). There are only four types of block
families allowed within K: two single-point blocks {1}, {2}, a single single-point block
{1} or {2}, and a two-point block {1, 2} with parameter c ∈Cp. The signed sums of
the first two types are ±w1 ± w2 and ±wi respectively. These are twice the difference
between the two diagonal sign matrices and belong to the diagonal sub-code difference
vector, and the number of non-zero coordinates is not less than d∆(W).
The signed
amplitude of the two-point block is ±c(w1 −w2); because c ∈Fp×, its number of non-
zero coordinates is the same as w1 −w2, and w1 −w2 is the difference between the two
diagonal signed matrices obtained by flipping only the second diagonal coordinate, so its
number of non-zero coordinates is not less than d∆(W). Therefore, the number of non-
zero coordinates of all block family vectors is not less than d∆(W), and the minimum is
dscalar(W) ≥d∆(W). Combined with dscalar(W) ≤d∆(W) of the main theorem we get
the equal sign. Certification completed.
The n = 2 argument of Theorem 4.3 can be intuitively viewed as ”no new directions in
two dimensions”: the two-point block amplitude is a multiple of w1 −w2, and w1 −w2 is
already the direction allowed for flipping one symbol in the diagonal subcode, so the two-
point block cannot produce a sparser difference vector than the diagonal subcode. When
n ≥3, the two-point block amplitude c(wi −wj) can be added to another single-point block
wk, and the two vectors generally do not belong to the same diagonal direction in Fℓ
p;
the parameter c can be selected to make them exactly cancel at certain coordinates, thus
producing a strictly sparser difference vector. The following construct takes advantage of
this.
4.4
Strictly unequal structural boundaries
Theorem 4.4 (Strictly Unequal Construction Boundary, L3, Proved) Let n = 3.
[Proved]
(i) When p ≥11, get the column vector
w1 = (1, 1), w2 = (2, 2), w3 = (4, 6),
That is, the two lines of W are w1 = (1, 2, 4), w2 = (1, 2, 6). Then ΦW is injective,
d∆(W) = 2, dscalar(W) = 1, so strict inequality holds.
(ii) When p = 7, any two-row weight W cannot satisfy d∆(W) = 2, so any injective
two-row weight has dscalar = d∆= 1; but taking a three-row weight W7, its column vector
is
w1 = (6, 1, 0), w2 = (4, 2, 4), w3 = (3, 2, 5),
31
Then ΦW7 is injective, d∆(W7) = 2, dscalar(W7) = 1, and strict inequality holds.
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proof. (i) First check the injectivity of ΦW. When n = 3, only three types of block
families are allowed: three single-point blocks, one two-point block and the remaining
one single-point block.
For three single-point blocks, if a1w1 + a2w2 + a3w3 = 0 and
ai ∈{−1, 0, 1}, compare the second coordinate minus the first coordinate to get 2a3 = 0,
so a3 = 0; compare the first coordinate again to get a1 + 2a2 = 0, in There is only
a1 = a2 = 0 in {−1, 0, 1}. Therefore, there is no zero signed sum of three single-point
blocks. Add single-point blocks to two-point blocks and check them pair by pair:
Pair {1, 2}: amplitude c(w1 −w2) = −c(1, 1), and w3 = (4, 6) cannot add to zero,
because two vectors with equal coordinates (sign of difference) cannot be equal to a
vector with a coordinate ratio of 4:6, unless 4 = 6 i.e. p = 2.
Pairing {1, 3}: If c(w1 −w3) = ±w2, then c(−3, −5) = ±(2, 2). From the first coor-
dinate c = ∓2/ 3, substitute it into the second coordinate to get 10/ 3 = ±2, that is,
10 = ±6. Under odd prime numbers, it is equivalent to p dividing 4 or 16. It can only
be p = 2, which is a contradiction.
Pairing {2, 3}: If c(w2 −w3) = ±w1, then c(−2, −4) = ±(1, 1). From the first coordi-
nate c = ∓1/ 2, substitute it into the second coordinate to get 2 = ±1. Under odd prime
numbers, only p = 1 or p = 3; it is contradictory to p ≥5. In fact, p = 3 also does not
satisfy c ∈C3 (the empty set). Therefore, all block families have no zero sum and ΦW is
injective.
Check again d∆(W) = 2. The eight signed sums of the first line (1, 2, 4) are ±1±2±4,
that is, the eight odd numbers ±1, ±3, ±5, ±7. They differ modulo p because the differ-
ence between any two is a non-zero even number whose absolute value does not exceed 14,
and the odd prime p ≥11 does not divide any such even number. The eight signed sums
of (1, 2, 6) in the second line are ±1±2±6, and the set of values is {±9, ±7, ±5, ±3}. The
difference between any two is a non-zero even number with an absolute value not exceed-
ing 18; when p ≥11, the possible odd prime factors are only 11, 13, and 17, and these
differences only contain factors 2 and even numbers not exceeding 18. Listing them one
by one, the obtained difference set is {±2, ±4, ±6, ±8, ±10, ±12, ±14, ±16, ±18}, none
11, 13, 17 divides any number among them. Therefore, the signed sums of the two rows
are all different, and we get d∆(W) = 2 from Theorem 4.2.
Final verification dscalar(W) = 1. Remember χ = χp. Because p ≥11, p does not
divide 3, 5, and 15, so χ(3), χ(5), χ(15) = χ(3)χ(5) all belong to {±1}, and at least one
of the three is equal to 1. There are three situations:
If χ(3) = 1, take c = 1/2. At this time, the characteristic of 1 −c2 = 3/ 4 is χ(3) = 1,
so c ∈Cp. The amplitude of the two-point block {2, 3} is c(w2 −w3) = (1/2)(−2, −4) =
(−1, −2). Adding the single-point block w1 = (1, 1), taking the symbols +, + we get
(0, −1), which has exactly one non-zero coordinate.
32
If χ(3) = −1 and χ(5) = 1, take c = 2/3. At this time, the characteristic of 1−c2 = 5/
9 is χ(5) = 1, so c ∈Cp. The amplitude of the two-point block {1, 3} is c(w1 −w3) =
(2/3)(−3, −5) = (−2, −10/3).
Adding the single-point block w2 = (2, 2), taking the
symbols +, + we get (0, −4/3), which has exactly one non-zero coordinate.
If χ(3) = χ(5) = −1, then χ(15) = 1, take c = 1/4. At this time, the characteristic
of 1 −c2 = 15/ 16 is χ(15) = 1, so c ∈Cp. The amplitude of the two-point block {2, 3}
is c(w2 −w3) = (1/4)(−2, −4) = (−1/2, −1). Adding the single-point block w1 = (1, 1),
taking the symbols +, + we get (1/2, 0), which has exactly one non-zero coordinate.
The three cases cover all p ≥11, so there is always a non-empty block family whose
signed amplitude sum has exactly one non-zero coordinate, that is dscalar(W) ≤1. Also
ΦW injectively guarantees dscalar(W) ≥1, so dscalar(W) = 1 is strictly smaller than
d∆(W) = 2.
(ii) When p = 7, it is impossible to achieve d∆= 2 in two lines. If the weight W of
two rows satisfies d∆(W) = 2, according to Theorem 4.2, the eight signed sums of each
row must take 8 different F7 elements; but F7 only has 7 elements. According to the
drawer principle, two must be equal and contradictory. Therefore d∆(W) ≤1. If ΦW is
injective, then dscalar(W) ≥1 and dscalar(W) ≤d∆(W) ≤1, so dscalar(W) = d∆(W) = 1,
it is impossible for the two lines to be strictly unequal.
For the three lines W7, first check the injectivity of ΦW7.
The column vectors of
W7 are w1 = (6, 1, 0), w2 = (4, 2, 4), w3 = (3, 2, 5), and equivalently the three rows of
the matrix are (6, 4, 3), (1, 2, 2), (0, 4, 5). The only allowable block families are three
single-point blocks and one two-point block plus a single-point block.
Directly check
all symbols and parameters c ∈C7 = {2, 5}, none of them give zero sum; the program
reads allok(W7, 7) = true. In terms of diagonal distance, the support of W7a is calculated
for all non-zero a ∈{−1, 0, 1}3 with a minimum value of 2, e.g. a = (−1, −1, 1) gives
(0, 6, 1) and a = (1, 0, 0) gives (6, 1, 0), no support is 0 or 1 vector, so d∆(W7) = 2.
In terms of scalar distance, taking the two-point block {1, 2} parameter c = 2 and the
single-point block {3}, the sum of the amplitudes of the two blocks is w3 + 2(w1 −w2) =
w3 + 2((6, 1, 0) −(4, 2, 4)) = (3, 2, 5) + (4, −2, −8) = (7, 0, −3) = (0, 0, 4) (modulo 7),
there is exactly one non-zero coordinate. Therefore dscalar(W7) ≤1; from the injectivity
dscalar(W7) ≥1, we get dscalar(W7) = 1. Certification completed.
Table 4.2. Summary of equal sign boundaries for two types of scalar distances
Parameter
range
n
The relationship
between dscalar and
d∆
evidence
p = 3, or p = 5
and n ≤4
n ≥1
Equality for all W
Cp is empty; the four-point block of p = 5 is a multiple of a single-point vector,
Theorem 4.3
Any p ≥7
n = 1
Equality for all W
Only single point blocks
Any p ≥7
n = 2
Equality for all W
The direction of the two-point block falls in the diagonal direction
p = 7
n = 3
Two lines are always equal;
three lines are strictly
unequal.
Theorem 4.4(ii)
p ≥11
n = 3
There is a strict inequality
between the two rows
Theorem 4.4 (i)
The parameter selection in the two situations can be directly given by two numerical
examples. Taking p = 13, the square residual set is {1, 3, 4, 9, 10, 12}, so χ(3) = 1 falls
into the first situation; c = 1/2 = 7, the amplitude of the two-point block {2, 3} is
33
7(w2 −w3) = 7(−2, −4) = (12, 11), plus w1 = (1, 1), we get (0, 12), only the second
coordinate is non-zero. Taking p = 17, the square residual set is {1, 2, 4, 8, 9, 13, 15, 16}, 3
and 5 are both non-residues, so χ(3) = χ(5) = −1, χ(15) = 1 fall into the third situation;
c = 1/ 4 = 13, the two-point block {2, 3} The amplitude is 13(−2, −4) = (8, 16), plus
w1 = (1, 1), we get (9, 0), only the first coordinate is non-zero.
Both examples give
difference vectors with support of one according to the same formula, indicating that the
three situations are not abstract existence statements, but explicit collisions that can be
substituted prime by prime.
Table 4.2 shows that the strictly unequal bounds are determined not by the parity of
the number of missing coordinates alone, but by the joint position of p and n. When
p = 7 and n = 3, two lines cannot make the diagonal subcode reach the full distance
2, because 8 signed sums cannot fit into 7 domain elements; but after adding the third
line, the diagonal distance can be raised to 2, while the full fiber distance is still reduced
to 1 by adding two-point blocks plus single-point blocks. When p ≥11, n = 3, the two
lines complete the diagonal distance 2 and the full fiber distance 1 at the same time.
When p = 3, the parameter set is empty and there is no non-trivial block, and the two
distances are unconditionally equal; when p = 5 and n ≤4, the four-point block is only
a multiple of the single-point vector and is still equal. When p = 5, n ≥5, the four-point
block and the single-point block can be superimposed, and the equal sign boundary is not
determined. When n = 2, the non-single-point block only has a two-point block, and its
amplitude direction coincides with a diagonal direction, so no matter p is unconditionally
equal.
Table 4.3 gives the item-by-item reading of the three-line witness W7 for p = 7 to
facilitate direct review.
Table 4.3. p = 7 Three rows witness the matrix and distance readings of W7
Project
numerical value
Three rows of weight matrix W7
Line 1 (6, 4, 3), Line 2 (1, 2, 2), Line 3 (0, 4, 5)
Column vector w1, w2, w3
(6, 1, 0), (4, 2, 4), (3, 2, 5)
Allowable block family check
All symbols are zero-sum and injective with C7 = {2, 5}
Diagonal distance d∆(W7)
2
Diagonal shortest vector example
a = (−1, −1, 1) gives (0, 6, 1) with support 2
Scalar collision block family
Two-point block {1, 2} parameter 2 and single-point block {3}
Scalar collision vector
w3 + 2(w1 −w2) = (0, 0, 4), support is 1
Full fiber scalar distance dscalar(W7)
1
Finally, the difference between the conclusion of this article and just looking at the
diagonal subcode is explained. The diagonal subcode full distance threshold p ≥2n of
Theorem 4.2 has nothing to do with the number of scalar rows ℓ, which seems to indicate
that as long as the number of elements is large enough, a scalar code with a distance
of ℓcan be obtained; but Theorem 4.1 and Theorem 4.4 show that off-diagonal blocks
may accurately cancel some scalar coordinates, making the full-fiber scalar distance lower
than the diagonal subcode distance. Therefore, ”there is a full diagonal distance” and
”the weight matrix has the same distance on the whole fiber” are two different problems:
the former has an exact threshold p ≥2n, and the latter requires that the single-point
section is equal to the minimum value of the entire block family section. Theorem 4.3
34
and Theorem 4.4 give the complete small coordinate boundary for the establishment and
failure of the equality sign.
4.5
Coding explanation of distance boundaries
Writing the scalar reading as a vector ΦW(S) ∈Fℓ
p, the image on the full fiber is not
a linear subspace under domain operation, because Ωn(p) is not closed to addition; but
the difference set W(Ωn(p) −Ωn(p)) falls in the set spanned by the difference direction.
Theorem 4.1 The minimum distance is reduced to the minimum Hamming weight after
these difference directions pass through W. The form is the same as the minimum weight
problem of linear codes, except that the set of allowed difference vectors is restricted by
the symmetric orthogonality condition and block decomposition. The single-point block
gives the diagonal difference vector, and the non-single-point block gives the two-point
difference and the equal part difference with an adjustable multiplier c; together they
form the full range of admissible difference directions.
Under this reading, d∆(W) ≤ℓis a direct result of the Singleton-type upper bound:
any non-zero difference vector has only ℓcoordinates after W, so the minimum weight
does not exceed ℓ; if it is also required to reach ℓ, then the reading of each non-zero
difference vector on ℓcoordinates cannot be zero, that is, each row must separate all 2n
signed sums, so p ≥2n. This upper bound, coupled with the threshold, leads to the
conclusion that multi-channel readout is possible over all pairs without wasting a single
scalar coordinate only if the domain can accommodate at least 2n different signed sums.
On the other hand, after the difference direction of the parameters is allowed for the full
fiber, the minimum weight may drop from ℓto 1, which means that the distance upper
bound given by the single-point section cannot be automatically transferred to the full
fiber; additional checks are required for the zeroing conditions of ”all block families”, and
d∆(W) cannot be directly regarded as dscalar(W). The tight upper bound or equivalent
of dscalar(W).
This restriction can also be viewed as a nonlinear parameterized check matrix. Each
row w ∈Fpn is a check functional; for diagonal difference vectors, the signed coefficient
can only take ±1, so whether a row fails depends on the collision of signed and mapped;
for two-point differences, the signed coefficient can take ±1 and the superposition multiple
c ∈Cp; for the equal part difference, the coefficient can take ±c. The larger the parameter
set Cp, the richer the allowable difference directions, and the easier it is for the minimum
weight to be suppressed. When p = 3, Cp is empty, and the check structure degenerates
into a pure symbolic structure; when p = 5, the two-point block disappears but there
are still four-point blocks with coefficient ±2, when p = 5, n ≤4, these blocks do not
generate new directions, p = 5, n ≥5 When p ≥11, Cp is larger, but at this time, two
lines can be used to satisfy the diagonal full distance at the same time. The explicit
construction is as Theorem 4.4 (i). This ”parameter set size versus minimum weight”
tension is why 6.2 lists the high-prime five-coordinate threshold problem.
35
4.6
Applicable conditions for scalar channel distance
dscalar(W) and d∆(W) in this article only calculate the number of different coordinates
of ℓscalar readings, and do not include non-diagonal coordinates into errors. This con-
vention comes from the observational model: all off-diagonal coordinates are public and
assumed to be trustworthy, and the two matrices within the fiber share all off-diagonal
layers, so they do not differ in any public off-diagonal coordinates; the only thing that
can go wrong is the reading of the omitted diagonal information in ℓlinear functionals.
Therefore, the ”Hamming distance” between two matrices is naturally defined as the
support size of W acting on their diagonal difference, instead of treating the unknown
diagonal coordinates directly as ℓchannels. If the diagonal coordinates themselves are
also included bit by bit, or the non-diagonal coordinates are also used as possible error
channels, the value of the minimum distance will change, and the formula of Theorem
4.1 is no longer applicable; this article does not confuse these two measurements.
This convention also explains why dscalar(W) can be greater than one and still be
reduced to one by collisions of a single block family. When W is injective, at least one
scalar reading of any two different symmetric orthogonal matrices is different, so the
minimum distance is at least one; dscalar(W) = ℓmeans that the difference in scalar
readings of any two different matrices is non-zero on all ℓchannels, that is, no channel
can be omitted. Strict inequality statement of Theorem 4.4, if only ΦW injectivity is
required, there are always some combinations in ℓchannels that will push the difference
vector of a non-diagonal block flip onto an axis, so there is a pair of matrices that only
differ on one scalar channel; from an error correction perspective, such observations can
distinguish objects, but there is no redundancy for errors that only occur in this channel.
The diagonal subcode distance d∆(W) only checks the difference between diagonal sign
matrices and ignores the additional difference direction provided by the non-diagonal
block flipping, so it overestimates the minimum distance of the full fiber; the equal sign
dscalar(W) = d∆(W) just means that the non-diagonal block does not produce a sparser
difference direction.
In application, if the error model only allows at most t errors out of ℓscalar readings,
then the error correction capability on all fibers is determined by dscalar(W): the code
can correct t errors if and only if 2t < dscalar(W). Theorem 4.1 turns dscalar(W) into a
minimal support on the finite block family, so given p, n, K and W, the error correction
ability can be directly verified; Theorem 4.2 shows that if you want d∆(W) = ℓ, you
must have at least p ≥2n, and this condition is sufficient for diagonal subcodes, but not
sufficient for full-fiber error correction, because the same binary weight may be pressed
by non-diagonal blocks to dscalar(W) = 1. This difference is the actual meaning of 4.3
and 4.4’s distinction between the equal sign boundary and the strictly unequal boundary.
36
5
Generation of rank six fused rings, sub-ring lattice and Z2
grading
This section turns to the other half of the series: the rank-six legal fusion table and its
fusion ring structure. The full classification has been determined by complete constraint
enumeration as 1230 label tables and 20 isomorphic classes; this section calculates three
types of invariants on these 20 isomorphic classes that have not been given class by class
before: generators, fused subring lattices and Z2 hierarchical spaces. The three results
are all finite classification theorems of the Measured type. The proof is to directly expand
the definition into calculations of finite closures and finite linear equations on 20 canonical
representatives, and review the enumerable sub-readings with the copy attached to the
manuscript.
5.1
Generate atomic classification
By Lemma 2.2, the fused subring is equivalent to the subset of indices that contains
0 and is closed to multiplication. Given a canonical representation N and a candidate
generation set G, iteratively execute starting from S = G ∪{0}
S ←S ∪{k : exists i, j ∈S such that N k
ij = 1}
Until stable, the obtained S is the smallest subring containing G, denoted as cl(G).
The generator number g(N) is the minimum |G| that makes cl(G) = I; a generator set
containing only one element is called a single generator, and the corresponding single
generator is called a generator.
The table below lists all reads for the 20 classes in
descending order of track size; the example column gives one generated set up to the
minimum size, numbered according to the locking specification.
Table 5.1. Generation, subrings and hierarchical reads of 20 isomorphic classes of rank six
class
Orbit
g
Example
Number
of unit
generators
Sub-ring
Mako
Ring
True son ring rank distribution
simple
dim
Grad
1
120
1
{1}
5
2
0
None
Yes
0
2
40
1
{1}
5
2
0
None
Yes
0
3
60
1
{2}
4
3
1
2:1
No
0
4
60
1
{2}
4
3
1
2:1
No
0
5
120
1
{2}
2
4
2
2:1, 3:1
No
1
6
120
1
{2}
4
3
1
2:1
No
0
7
120
1
{3}
2
4
2
2:1, 3:1
No
0
8
120
1
{4}
1
6
4
2:2, 3:1, 4:1
No
0
9
120
1
{4}
1
6
4
2:2, 3:1, 4:1
No
1
10
60
1
{2}
2
4
2
2:1, 4:1
No
0
11
30
1
{2}
2
4
2
2:1, 4:1
No
1
12
30
2
{1, 3}
0
8
6
2:3, 3:2, 4:1
No
2
13
20
1
{2}
3
4
2
2:1, 3:1
No
0
14
60
1
{3}
1
7
5
2:3, 3:1, 4:1
No
1
15
30
1
{3}
2
6
4
2:3, 4:1
No
0
16
40
1
{3}
3
4
2
2:1, 3:1
No
0
17
40
1
{2}
3
4
2
2:1, 3:1
No
0
18
30
1
{2}
2
4
2
2:1, 4:1
No
0
19
5
1
{1}
5
2
0
None
Yes
0
20
5
2
{2, 3}
0
7
5
2:1, 3:4
No
0
Theorem 5.1 (Classification of rank-six generators, Measured) Among the 20
fusion table isomorphic classes of rank-six, exactly 18 classes are single-generated, and
exactly 2 classes require two generators, namely the 12th class and the 20th class; there
37
is no class that requires three or more generators. Each rank-six fusion ring is therefore
generated from at most two elements. Weighted by track size, the single-generated label
table is 1230 −30 −5 = 1195, and the binary-generated label table is 30 + 5 = 35.
[Measured]
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proof (finite enumeration).
The 20 canonical representatives are calculated in the
following two steps. The first step is to check the five single-element sets {i} one by one,
calculate the closure cl({i}), and obtain the class with a generator number of 1; in the
second step, check the ten binary subsets one by one for the class without a single-element
generating set to confirm whether there is a binary generating set. The g column of
Table 5.1 gives the results: 18 categories from categories 1 to 11 and 13 to 19 have single-
element generating sets; categories 12 and 20 do not have any single-element generating
sets, but {1, 3} generates category 12, and {2, 3} generates category 20. Therefore, the
generator distribution is 1 for class 18 and 2 for class 2. The distribution of the number
of single generators is 0 in category 2, 1 in category 3, 2 in category 6, 3 in category
3, 4 in category 3, and 5 in category 3, totaling 18 single generator categories.
The
specification of the complete enumeration represents the closure evaluation given and
registered gendist = {1 : 18, 2 : 2}. Certification completed.
Every time the closure iteration is executed, if the set changes, it will contain at least
one more base element; the set has at most five non-zero elements, so the loop will be
stable if it is executed at most four times. For each canonical representation, judging g ≤1
only requires checking five single-element sets; judging g ≤2 only requires checking ten
binary subsets when no single elements are generated. The size of the example generating
set given in Table 5.1 for each class does not exceed 2, so the g of each class is at most 2;
for the 12th and 20th classes, the number of single generators in Table 5.1 is 0, so all five
single-element sets cannot be generated, but the binary set given in the example column
is indeed generated, so the g of these two classes is exactly 2. The remaining 18 classes
have at least one single-element generating set, so g is exactly 1. The script executes the
closure of all 5 + 10 = 15 candidate sets for each class according to a unified process.
There are a total of 300 closure calculations for 20 classes. Each closure only performs a
limited number of tensor product lookup tables. The g column and example column of
Table 5.1 are consistent with these readings item by item, and the accompanying copy is
reviewed according to the same rules.
A direct consequence of the classification of generative elements is that the multiplica-
tive structure of a rank-six fusion ring is completely determined by the multiplication
table of at most two base elements, with the remaining three base elements in their
iterative products. Although both Type 12 and Type 20 require two generators, their
structural positions are opposite: Type 12 has a 2-dimensional hierarchical space and 8
subrings, while Type 20 has no non-trivial grading, only 7 subrings and contains 4 rank
three true subrings. Both classes occur in the smallest orbit 5 or the next smallest orbit
38
30, with the single-generation class covering all six orbit sizes. In particular, the binary
generating set example {1, 3} of type 12 coexists with the number of single generators 0,
indicating that ”two generators are required” does not equal ”any two different elements
can be generated”; the script only records the existence when checking ten binary subsets,
and does not treat the number of binary subsets that happen to generate a full ring as a
category invariant. The example of class 20 {2, 3} is again just one of ten binary subsets
that need to be distinguished from orbital size 5.
5.2
Fusion subring lattice and simplicity
For each canonical representation N, enumerate 32 subsets S containing 0, and filter
the subrings using the closure check of Lemma 2.2.
The results are summarized by
category in the subring column and true subring rank distribution column in Table 5.1;
the rank is |S|, the full ring rank is 6, and {0} has a rank of 1. True subrings only count
S of 1 < |S| < 6.
Theorem 5.2 (Subring Lattice and Simplicity Criterion, Measured) Among the
20 isomorphic classes of rank six, there are exactly 3 simple classes, namely Class 1, Class
2 and Class 19; the remaining 17 classes are all non-simple classes. Each non-simple class
contains at least one rank-two fusion subring; conversely, the classes containing rank-two
subrings are exactly these 17 classes. The total number of true subrings in all 20 classes
is 47, including 25 rank 2 true subrings, 14 rank 3 true subrings, 8 rank 4 true subrings,
and there is no rank 5 true subring. The distribution of the number of true subrings is 0
in type 3, 1 in type 3, 2 in type 8, 4 in type 3, 5 in type 2, and 6 in type 1.
[Measured]
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proof (finite enumeration).
For every canonical representation N and every mask
b ∈{0, 1}5, let Sb = {0} ∪{i + 1 : bi = 1}, check by Lemma 2.2: For any i, j ∈Sb and
any k ∈{0, . . . , 5}, if N k
ij = 1 then k ∈Sb. Sb that passes the check is counted into the
subring; after excluding |Sb| = 1 and |Sb| = 6, the true subring is obtained. In Table 5.1,
the true subrings of categories 1, 2, and 19 are 0, so they are simple; the true subrings of
the remaining 17 categories contain at least one rank binomial, and the sum of the rank
binomial counts per category is 25, the sum of the rank three terms is 14, the sum of the
rank four terms is 8, and the sum of the three terms is 25+14+8 = 47. There is no class
of true subrings whose rank distribution contains 5, so there is no true subring of rank 5.
The complete enumeration gives a set of subrings for the same canonical representative,
with readings registered as propertotal = 47, rank2subclasses = 17. Certification completed.
Theorem 5.2 shows that at the level of rank six, simplicity is completely equivalent to
”without rank two subrings”. In general, simplicity only excludes all true subrings, while
rank-containing two-subrings are a much weaker condition; the rank-six classification
39
shows that these two conditions give the same partition over 20 classes. This also explains
why the number of subrings of 3 simple classes is 2 (only {0} and the full ring), while the
number of subrings of the remaining 17 classes is at least 3. The absence of a rank-five
true subring is also worth noting: if a rank-five true subring exists, it is a co-dimensional
one subspace on the basis elements; the classification readings show that none of the 20
classes of multiplication tables allows such a co-dimensional one closed subset.
The readings of sub-rings can also be understood in terms of inclusion relationships.
Rank-two true subrings account for 25 of the total true subrings, more than half of the
total 47, indicating that most non-trivial closures of rank-six categories begin to grow
from binary structures; 17 non-simple categories all contain rank-two true subrings, and
several of them also contain rank-three or rank-four true subrings. The size of the true
subring under the five-membered basis can only be 2, 3, and 4 (if it contains 1 and 6, it
is a full ring or a zero ring). This table 25+14+8 = 47 covers all possible ranks, and the
rank five terms are zero. Since the complement size of each true subring corresponds to 4,
3, and 2 respectively, the complement of a rank-four true subring has only two non-zero
elements. If it is a subring, the linear constraint given by its complement is the strongest;
the class-wise rank four counts add up to 8, and all are concentrated in classes with no
less than 4 true subrings. The full enumeration, in addition to checking the total number,
also compares the set of subrings of the 20 classes themselves one by one, rather than
just comparing the count vectors.
5.3
Z2 hierarchical space
By Lemma 2.2, Z2 is hierarchically equivalent to the solution of the system of linear
equations gi + gj + gk = 0 (for all non-zero triples satisfying N k
ij = 1) on F2. Denote
d(N) = dim Grad(N); the non-trivial grading number is 2d(N) −1. Solving the equations
for the 20 gauge representatives yields the following table.
Table 5.2. Summary of generation, sub-rings and hierarchical distribution of 20 rank six classes
invariant
Value distribution
Total or description
Generate arity g
1:18 class; 2:2 class
18 + 2 = 20 class
Number of units per
unit
0:2; 1:3; 2:6; 3:3; 4:3; 5:3
18 classes have unit generators
Simple class
Yes: 3; No: 17
Simple categories are categories 1, 2, and 19
Number of true child
rings
0:3; 1:3; 2:8; 4:3; 5:2; 6:1
Total 47
True son ring rank
distribution
Rank two 25; rank three 14;
rank four 8; rank five 0
25 + 14 + 8 = 47
Hierarchical space
dimension d
0:15; 1:4; 2:1
Non-zero-dimensional classes are classes 5, 9, 11, 12, and 14
Non-trivial graded
number 2d −1
0:15; 1:4; 3:1
15 + 4 + 3 class
orbit size
5:2; 20:1; 30:4; 40:3; 60:4;
120:6
Weighted sum 1230
Theorem 5.3 (Z2 hierarchical space classification, Measured)
Among the 20
isomorphic classes of rank six, exactly 5 classes have non-trivial Z2 hierarchies, namely
classes 5, 9, 11, 12, and 14. The grading space dimension distribution is 0-dimensional
40
15 categories, 1-dimensional 4 categories, 2-dimensional 1 category; the number of non-
trivial grading distribution is 0 15-category, 1 4-category, and 3 1-category. The only
two-dimensional graded class is class 12, whose non-trivial grade number is 3, which cor-
responds to exactly three non-zero linear functions of F 2
2 . The remaining four categories
each have a non-trivial rating.
[Measured]
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proof (Finite Enumerations and Linear Algebra). For each canonical representation
N, write all non-zero triples (i, j, k) that satisfy N k
ij = 1 as an equation gi + gj + gk = 0
on F 5
2 , where i, j, k ∈{1, . . . , 5}, and put the left-hand vector of the equation in F2
Do Gaussian elimination on it. The rank of the coefficient matrix is recorded as r, then
d(N) = 5 −r. Table 5.2 Summary results: The coefficient matrix of 15 classes has a full
rank of 5, d = 0; the rank of 4 classes is 4, d = 1; the rank of the 12th class is 3, d = 2.
The solution space of type 12 has 22 = 4 vectors. Removing the zero vectors results in 3
non-trivial levels. The three non-zero solutions correspond to the three ways of dividing
the base elements in F 2
2 three non-zero directions. The complete enumeration gives and
registers the rank calculation for each class gdimdist = {0 : 15, 1 : 4, 2 : 1}. Certification
completed.
There is an observable correspondence between hierarchies and subrings.
The five
classes with non-trivial classification, Classes 5, 9, 11, 12, and 14, all contain rank-
two subrings, among which Class 12 has the highest classification dimension and the
largest number of subrings; although Class 20 has 5 true subrings, the grading space is
0-dimensional. Usually the even-order graded even part is a fusion subring, but when the
graded space contains multiple independent directions, different directions correspond
to different even part subrings, which explains that the 12th type of two-dimensional
graded class has three non-trivial grades and has more true subrings at the same time.
The rank-six readout quantifies this correspondence into class-wise data in Table 5.1, but
does not equate hierarchical existence with the existence of subrings of some fixed rank:
classes 5, 9, 11, and 14 with 1-dimensional hierarchies have different rank distributions
of true subrings.
5.4
The only two-dimensional graded extreme class
Theorem 5.4 (The only two-dimensional hierarchical extreme class, Measured)
Class 12 has the following properties among the 20 rank-six isomorphism classes: the
hierarchical space dimension is 2, which is the only two-dimensional hierarchical class;
the total number of subrings is 8, and the number of true subrings is 6, both of which are
the maximum among the 20 classes; the rank distribution of the true subrings is 3 of rank
two, 2 of rank three, and 1 of rank four; the orbital size is 30; the number of generators
is 2 and there is no single-element generator set. Class 12 and Class 20 are the only two
41
binary generative classes. The orbital size of class 20 is 5, the total number of subrings
is 7, the number of true subrings is 5, the rank distribution of true subrings is 1 of rank
two and 4 of rank three, and the hierarchical space dimension is 0.
[Measured]
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proof. From Table 5.1, the orbital size of type 12 is 30, the number of generators is
2, the number of unit generators is 0, the number of subrings is 8, the number of true
subrings is 6, the rank distribution of true subrings is 2:3, 3:2, 4:1, the simplicity is
no, and the hierarchical dimension is 2. In Table 5.2, the only class with a hierarchical
dimension value of 2 is the 12th class; the maximum number of subrings is 8, which is
only reached by the 12th class; the maximum number of true subrings is 6, which is only
reached by the 12th class; the classes with a generator number of 2 are the 12th and 20th
classes. The itemized readings for Class 20 are given in row 20 of Table 5.1. Certification
completed.
The 20 rows of Table 5.1 can be divided into six groups by track size: track 120 for
class 6, track 60 for class 4, track 40 for class 3, track 30 for class 4, track 20 for class
1, track 5 for class 2. Three simple classes are located at track 120 (category 1), track
40 (category 2), and track 5 (category 19), indicating that simplicity is not determined
by track size; five non-trivial hierarchical classes are located at track 120 (category 5, 9),
track 30 (categories 11, 12), and track 60 (category 14); two binary generative classes
are located at track 30 (category 14). Category 12) and Track 5 (Category 20). The
four invariants of orbital size, number of generators, number of subrings and hierarchical
dimension are not mutually determined among the 20 classes, and only the 12th class
concentrates the maximum values on the same class.
The three Measured theorems in this section and the handwritten theorems in 3 and
4 have a clear division of labor in methods. The universal conclusions of 3 and 4 hold
for all odd prime numbers or all n, and limited calculations are only used to verify
specific witnesses or exclude a small range of candidates; the classification conclusion of
5 itself is the result of a full enumeration on finite objects, and its proof is by giving
canonical representation, explicit closure and elimination algorithms, and reviewing the
enumerable sub-readings by the accompanying manuscript. Register the readings of all
20 classes together with the complete enumeration record to form the evidence chain in
Table 5.1 and Table 5.2.
5.5
Calculation process and review criteria
The three categories in this section are unified into a reviewable process, which can
be divided into four steps. The first step of input: read in the 5 × 5 × 5 fusion tensor N
of 20 canonical representatives, where N k
ij ∈{0, 1}, the index 0 corresponds to the unit
42
element, and the non-zero index is 1 to 5; the complete enumeration starts from the fixed
20 canonical representatives, and gradually records the intermediate closure and linear
equation elimination results. The second step is to generate metanumbers: Calculate
the closure based on 15 candidate sets for each class, and select the minimum set size
that makes the closure equal to all indicators; at the same time, record the number of
single-element generated sets. The third step is to check the closedness of the 32 zero-
containing subsets one by one, save the indicator set of those who passed, and then
classify them according to size and exclude zero rings and full rings. The fourth step of
grading: solve the homogeneous linear equations on F2 for 20 classes respectively, and
record the coefficient matrix rank, zero space dimension and all non-zero solutions. All
four steps have deterministic input, deterministic output and finite termination bounds,
without calling random search or heuristic pruning.
The most likely discrepancy during review is not the algorithm itself, but the indi-
cator number and replacement specifications. The generators, subrings and hierarchical
dimensions are unchanged under base permutation, but the class numbers in Table 5.1
depend on the canonical representation; if the canonical representation differs by only
one index permutation, the row-by-row numbers must be rearranged according to the
same permutation before they can be compared. The script renumbers the base elements
using fixed ordering rules and records the canonical representation in the reading ledger;
each number in Table 5.1 comes from the same numbering convention. Category 12 and
Category 20 are two binary generated classes, and their example generated sets {1, 3}
and {2, 3} are also given according to this fixed label. After changing the label, the ex-
amples will change, but g, the number of subrings and the hierarchical dimension remain
unchanged.
The joint reading of the three types of invariants gives a clear hierarchical picture: the
generator only distinguishes 18 single generating classes and the 12th and 20th binary
generating classes; the subring lattice divides the 20 classes into 3 simple classes and
17 non-simple classes, all of which contain rank two subrings; the hierarchical space
only marks the 5th, 9th, 11th, 12th and 14th classes as non-zero dimensions, and the
remaining 15 classes have no non-trivial Z2 Grading. The three divisions intersect with
each other: none of the simple classes have non-trivial grading, the binary generative
class 20 has no non-trivial grading, and another binary generative class 12 has both the
largest number of subrings and a unique two-dimensional grading. This crossover cannot
be predicted by any single invariant, but can only be given simultaneously by class-wise
finite computations.
Compared with the universal block spectrum theorem, the value of the results in this
section is to give a complete partial picture of the rank-six fusion table: any legitimate
rank-six fusion table must belong to one of the 20 classes, so there are at most two
generators, there are exactly three types of simple classes, and there are exactly five
classes of non-trivial hierarchical classes. These statements are not statistics on samples,
but full coverage of all 1230 label tables. If we want to advance the classification to
rank seven in the future, the binary generative structures of categories 12 and 20 are the
obstacles that deserve priority inspection: they show that new elements cannot always be
generated by the iterative product of one element; at the same time, the two-dimensional
43
grading space of category 12 shows that even if two generators are needed, grading may
exist in two independent directions at the same time.
5.6
Dependencies between invariants
A class-by-class reading of Table 5.1 can be used to test whether there is functional
dependence between the three invariants.
The number of single generators does not
determine the number of generators: the two categories with a single generator number
of 0 are exactly binary generating categories, but the 8th and 9th categories with a
single generator number of 1 still have a larger number of rank two subrings, while the
orbital sizes of the first two categories and the third category in categories 1, 2, and 19
with a single generator number of 5 are 120, 40, and 5 respectively. Orbital size does
not determine the number of subrings: among the six classes of orbital 120, there are
both simple class 1 (subring number 2), and classes 8 and 9 with 6 subrings; class 19 of
orbital 5 is a simple class, while class 20 of the same orbit has two generators and five
true subrings. The grading dimension is also not determined by the number of subrings:
Type 12 has the largest number of subrings and a grading dimension of 2, but types 5 and
9 have only 4 and 6 subrings and a grading dimension of 1, while type 20 has 7 subrings
but no nontrivial grading.
These counterexamples show that the three invariants are independent of each other in
rank six. The only universal fact that connects them is that simple classes automatically
have no true subrings, so there cannot be even proper subrings corresponding to non-
trivial grading. However, on the 20 classes of rank six, the reverse implication ”simple
without non-trivial grading” does not hold (the 20th class is non-simple and has no
grading), and ”non-simple must contain rank two subrings” happens to be true. The latter
is the conclusion of a class-by-class limited inspection and should not be extrapolated to
a universal theorem of any rank; in higher ranks there may be classes containing only
true subrings of rank three or higher. This is retained in the open boundary to avoid
treating accidental laws of rank six as structural necessity.
6
Unified view, boundary interface and conclusion
The results of the first four sections can all be put back into the unified framework of
Theorem 2.1. The missing coordinate threshold of 3 is to ask: given p and the number
of missing m, what is the minimum number of lines ℓthat makes the block spectrum
ΛK(W) > 0. The distance result of 4 asks: How does the minimum value of the same
block spectrum on the entire block family compare with the minimum value on the single-
point block family, and when the latter can reach ℓ. 5 Although the object is changed
from a matrix to a fusion table, its structural constants are still governed by the same
”local coordinates plus closure” mechanism: the generator is the dimensionality problem
of the closure operator, the subring lattice is the closure fixed point problem, and Z2
grading is the modular two linearization problem of the multiplication table. Four clues
together form the final article in the series: The block spectrum criterion puts thresholds,
44
distances, and structural invariants on the same table.
Table 6.1 puts the numbered theorems back into a unified framework and lists the
cross-sections used in each theorem and the conclusions obtained, making it easier to
check one by one.
Table 6.1. The position of the thirteen theorems in the unified framework of block spectrum
Theorem
parameter or
object
block spectrum section
Conclusion
Theorem 2.1
General p, n, K, W
Whole block family and
single point section
Injectivity, a unified criterion for two distances
Theorem 3.1
p = 5 Complete
block family
reduction
L4, Proved
C5 is empty but the four-dot block exists
Theorem 3.2
p = 5 Threshold
table
L3, Proved
m ≤7 is exact, m = 8 is 4 ≤d ≤5
Theorem 3.3
p = 7, m = 5, 6
Normalized two-row
exclusion and three-row
witnessing
Thresholds are all 3
Theorem 3.4
p is a prime number
from 11 to 97, m = 5
21 two-line testimonies
Thresholds are all 2
Theorem 4.1
General p, n, K, W
All admissible block
families
Exact block family formula for dscalar
Theorem 4.2
General p, n, ℓ
Single point block family
full distance
Exact threshold p ≥2n
Theorem 4.3
The boundary where
the equal sign holds
true
L3, Proved
p = 3, n ≤2, or p = 5 and n ≤4
Theorem 4.4
p ≥7, n = 3
Superposition of two-
point blocks and single-
point blocks
Strictly do not wait for testimony
Theorem 5.1
Rank six 20
isomorphism classes
Multiplicative closure
operator
18 types of unary, 2 types of binary generation
Theorem 5.2
Rank six 20
isomorphism classes
closure fixed point
3 simple classes, 47 true subrings
Theorem 5.3
Rank six 20
isomorphism classes
Modulo bilinearization of
the multiplication table
The number of classes for hierarchical dimensions 0, 1, 2 is 15, 4, 1
Theorem 5.4
Rank VI Class 12
Convergence of all
invariants
The only two-dimensional graded extreme class
6.1
Closed boundaries
The first closed boundary is that the threshold for missing five coordinates is deter-
mined on all odd primes of p ≤97. The linear threshold of p = 3 is given by the kernel
argument; p = 5 is given by taking m = 5 from the complete block family criterion which
gives 3 (the four-point block exists but the five-point threshold is still 3); p = 7 is given by
3 by two-line exclusions and explicit three-line witnesses of 15180 normalized candidates;
p = 11 to 97 is given by 2 by 21 two-line witnesses. The exact values of modulo five
missing numbers one to seven 1, 1, 2, 2, 3, 3, 4 and the double boundary 4 ≤d5(8) ≤5
of m = 8 turn the structural fact that C5 is empty and the four-point block exists into
a computable table; the thresholds of modulo 75 and 6 coordinates accurately lock the
lifting effect of the minimum non-empty parameter set C7.
The second closed boundary is a two-type distance relation for scalar channels only.
Theorem 4.1 writes the full-fiber scalar distance as the minimum value of the block
spectrum on the entire admissible block family; Theorem 4.2 reduces the full distance of
the diagonal subcode to each row of signed and mapped injections, and locks the existence
threshold exactly to p ≥2n; Theorem 4.3 and Theorem 4.4 determine that the equal sign
is in p = 3, n ≤2, or p = 5 And n ≤4 is always true. When p ≥11 and n = 3, the
two lines witness strict invalidation. When p = 7 and n = 3, the two lines are always
equal and the three lines are strictly invalid. p = 5 and n ≥5 are not determined. The
smallest feasible primes 3, 5, 11, 17, 37, 67, 131, 257 from n = 1 to 8 are given as a direct
45
corollary of Theorem 4.2.
The third closed boundary is the three types of invariants of generation, sub-ring and
hierarchical level six fusion rings. For the generator distribution, 18 classes are chosen,
1 and 2 are chosen, and only the 12th and 20th classes are binary generators; the simple
classes are exactly the 1st, 2nd and 19th classes, all 17 non-simple classes contain rank two
subrings, the total number of true subrings is 47 and they are divided into 25, 14, 8 and
0 according to rank; the number of classes with hierarchical space dimensions 0, 1 and 2
is 15, 4, 1, the non-trivial grading numbers are 0, 1, 3. The only two-dimensional grading
class type 12 has both the most subrings and the most true subrings. These readings
are fully consistent with the complete constraint enumeration of the 1230 label tables, 20
isomorphism classes, orbital distributions and automorphic group types checked one by
one.
6.2
Borders still open
The following boundaries are still open under the standards of this article, and each
provides a verifiable entrance.
(1) The precise threshold of the modulo five missing number m ≥9.
There are
currently information theory lower bounds ⌈m log5 2⌉and coordinate pair witness upper
bounds ⌈m/ 2⌉. When m = 9, the lower bound is 4 and the upper bound is 5. Determining
whether m = 9 exists a nine-element separable set in F 4
5 is a finite problem that can be
determined exhaustively or by combinatorial design. There are two specific entrances:
first, draw the nine columns in F 4
5 according to the nine weights of the first coordinate,
first check Wa̸ = 0 for all non-zero coefficient vectors a ∈{−1, 0, 1}9, which is equivalent
to the nine columns of the matrix W being linearly independent on {−1, 0, 1}; second, use
GL4(F5) Convert the first four columns into standard bases, and perform a normalized
search on the remaining five columns. The first provides a direct exhaustive verifier, and
the second reduces the search space to an acceptable size. Whether nine columns are
found or proven not to exist, the upper bound of ⌈m/ 2⌉is separated or closed from the
lower bound of ⌈m log5 2⌉at m = 9.
(2) The threshold of the missing number of modulo seven m ≥7 and the missing five-
coordinate threshold of p ≥101. Currently only m7(m) ≥3 is known; whether three-row
weights are feasible for all m ≥5 and whether there is a unified two-row construction
for all primes p ≥11 will require new parameter distributions or algebraic constructions.
Every prime number of p ≥101 can continue to be given a witness or counterexample
using the same block family check. If three-row weights are feasible modulo seven for all
m, then a family of column vectors growing with m needs to be constructed such that
the three components of the signed sum of each block family are not zero at the same
time; this is equivalent to giving each block family a three-dimensional vector that is
never zero. If the two-row construction does not generalize to all p ≥11, then the first
failing prime gives a new threshold point that requires three rows. Since the size of Cp
grows with p, the obstacle to the feasibility of two lines is not the counting property but
the covering property of the parametric curve, which is suitable to be determined by the
covering elimination method in algebraic geometry.
46
(3) Complete classification of strictly unequal boundaries in n ≥4. This article only
gives two-line and three-line witnesses in n = 3, and proves the identity sign in n ≤2;
when n ≥4, the relationship between d∆and dscalar still depends on the specific choice
of the weight matrix. The testable entry is to fix p and n and then enumerate the block
family, or according to Theorem 4.2, first require the diagonal full distance and then check
the entire block family. When n = 4, two non-intersecting block families of two-point
blocks appear for the first time, as well as four-point complete blocks other than the
combination of four-point equal parts blocks and single-point blocks. These new block
types may suppress dscalar lower than n = 3, or they may maintain the equal sign because
Cp is smaller when p is smaller. The classification goal is to determine for each pair of
(p, n), the equality sign is always true for all W, true for some W, and fails for some W.
(4) Simultaneous reachability of diagonal full distance and full-fiber single shot. The-
orem 4.2 only concerns the diagonal subcode distance and does not require ΦW to be
injective; whether there is a weight of p ≥2n that simultaneously satisfies d∆(W) = ℓ
and ΛK(W) > 0 is a stronger requirement than Theorem 4.2. The two-line witness of
n = 3 only gives d∆= 2, dscalar = 1, but not d∆= dscalar. The entrance to this problem
is to juxtapose the row-by-row separation condition of Theorem 4.2 with the universal
block family condition of Theorem 2.1: the former requires 2n signed sums in each row
to be mutually distinct, and the latter requires that all block families have non-zero am-
plitudes. Both involve only a limited number of linear combinations; you can first use
random search to find simultaneous qualified W on p ≥2n, and then use Grbner basis
or covering theory to eliminate the omission of small p. If such W exists, then dscalar
can reach ℓ, indicating that strict inequality is not inevitable in all high-dimensional
situations.
(5) Full classification and structural invariants of fusion tables of rank seven and higher.
The 20 classes of rank six have given generator numbers up to two, subring lattices and
hierarchical spaces; the free coordinates of rank seven are C(8, 3) = 56 bits, and the
scale of direct enumeration and constraint encoding has increased significantly.
The
canonical representations, closure algorithms, and hierarchical elimination provided by
rank-six readings can be directly transferred to any given list of rank-seven candidates,
but full classification still requires new symmetry reduction or decomposition theorems.
The specific entrance is to first divide it into blocks according to the number of duality
and rank-one elements, and then solve each block using S7’s permutation reduction and
associative law constraints; if a class of rank-seven that requires three generators appears,
the conclusion of rank-six’s ”at most binary generation” will be invalid for the first time,
and it is worthy of being the primary checkpoint for classification.
These open boundaries do not affect the establishment of the thirteen theorems in this
article. The quantification range and evidence type of each theorem are marked one by
one in Table 1.1 and Table 6.1; the open items only point to parameter areas not covered
by this article, and do not require extrapolation or guessing.
47
6.3
Conclusion
This paper unifies fiber observations of symmetric orthogonal matrices, noisy distances
of only scalar channels, and structural invariants of rank-six fusion tables under the
block spectrum criterion.
The main theorem uses the minimum number of non-zero
coordinates that allow signed amplitude sums on the block family to simultaneously
describe injectivity, full-fiber scalar distance and diagonal subcode distance; all local
thresholds and distance boundaries are cross sections of this minimum value. Along this
criterion, the item-by-item verification of the complete block family of modulo five gives
an exact threshold of missing numbers one to seven and a double boundary of m = 8,
the normalized exhaustiveness and explicit witness of modulo seven gives a threshold of
three for missing five or six coordinates, and the twenty-one primes from 11 to 97 give
a two-line witness of missing five coordinates, thus closing the five-coordinate threshold
on p ≤97. In terms of distance, the exact threshold of the diagonal full distance p ≥2n
and the equal sign boundary p = 3, n ≤2, or p = 5 and n ≤4 are completed, and
the strict inequality witness of p = 7 and p ≥11 puts the difference between the two
types of distances into the specific block family. In terms of rank six, the class-by-class
reading of the three new invariants of generators, subrings and Z2 hierarchies registers
all the structural relationships of 20 isomorphic classes, and the only two-dimensional
hierarchical class No. 12 becomes the convergence point of the three classes of properties.
From a methodological point of view, the three-layer structure of this article is worth
retaining: the first layer is a handwritten proof, covering the general conclusion of all
prime numbers, all missing numbers and all row numbers; the second layer is limited
verification, using explicit witness, normalized exhaustive enumeration and complete enu-
meration to deal with specific limited objects; the third layer is registered readings, using
accompanying manuscript copies, complete enumeration records and hash lists to fix the
results of limited verification. The three layers of evidence are independent of each other,
and errors in any one layer will leave traces that can be located on the other two layers.
This structure not only ensures the hardness of the thirteen theorems, but also allows
the open boundary to have a clear entrance to the next step.
6.4
Types of evidence and applicable conditions
According to the source of proof, the thirteen numbered theorems are divided into
three categories. The first type is the universal theorem of the Proved type: the main
theorem of Theorem 2.1, the modular five complete block family reduction and threshold
table of Theorem 3.1 and Theorem 3.2, Theorem 4.1, 4.2, 4.3, 4.4. Their proofs do not
rely on solver logs, but only rely on block decomposition, finite field characteristics and
explicit substitution; among them, the p ≥11 part of Theorem 4.4 uses the quadratic
characteristic trichotomy to cover all large prime numbers, and the p = 7 part is directly
verified using a three-row matrix. Each value can be checked by hand in the text. The
second category is theorems involving finite search certificates: the modulo-seven thresh-
old of Theorem 3.3 and the two-row census of 21 primes of Theorem 3.4. Their statements
are precise finite conclusions, and the proofs give both normalization arguments and ver-
ifiable witnesses; the two-line elimination of the modular seven part is accomplished by
48
a complete enumeration of 15,180 normalization candidates and cannot be replaced by
random trial calculations alone. The third category is the rank-six classification theorems
of the Measured type: Theorems 5.1 to 5.4 are given by a complete enumeration of 1230
label tables with a class-by-class calculation of 20 canonical representatives, the scope of
which is strictly restricted to rank six.
There are three boundaries to note when using the conclusions of this article. First,
the block decomposition of Theorem 2.1 only holds for odd prime numbers p; when
p = 2, 2 is not an invertible element, the factor 2 between the signed difference and the
diagonal difference disappears, and the entire block spectrum characterization needs to
be rewritten. This article does not cover p = 2. Second, the five-coordinate threshold
table is closed on p ≤97, p ≥101 can only be supplemented by prime numbers one by
one; the modulo-seven threshold only gives accurate values for m = 5, 6, and m ≥7 still
only knows the lower bound. Third, ”all rank-six fusion tables” in Theorems 5.1 to 5.4
refer to legal fusion tables that satisfy symmetric orthogonality and integer non-negative
structural constants, and do not include generalizations with non-integer or negative
structural constants; any table beyond this axiom system needs to re-run closure and
hierarchical checks, and cannot directly apply readings.
This article does not use any unverified numerical extrapolation: all prime number
witnesses, rank-six orbital sizes, subring counts and hashes were generated by scripts or
full enumeration records, and the text only quotes registered readings. In the Thirteen
Theorems, all parts marked as Measured are provided with the accompanying copy and
input hash, and all parts marked as Proved are given with complete derivation from the
definition; the boundaries of the two types of conclusions are listed one by one in Table
6.1 and 6.2.
The duplicates, reading ledgers and hashes of this article are concentrated in Appendix
F: Each row of Table F.1 corresponds to one of the numbered statements above, and
Table F.2 gives the first twelve digits of SHA256 of the two documents. Any assertions
not included in the table are not within the scope of the recalculation and are not based
on the results of the recalculation.
Ledger and consistency check
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendices; the labels only take the three values
of certification, measurement, and program. The number of rows in Table 1 is equal to the
number of numbered theorems, propositions, lemmas, inferences, systems, observations,
rules, and readings in the main text and appendices; any ledger that is present but not
in the main text, or that is present in the main text but not in the ledger is considered
a defect.
49
Table 1 Ledger (part 1)
No.
statement
label
section
Caliber
Lemma 2.1
Let p be an odd prime
number, S, S′ ∈Ωn(p)
have all the same off-
diagonal coordinates.
Certified
Symmetric
orthogonal
matrices,
diagonal fibers
and admissible
blocks
Preserved meaning: precise counting or structural description of
finite objects: numerical values are determined by clear parameters,
without assertions of computational difficulty/easily misinterpreted
as: reading counting formulas as proofs of difficulty, or reading
asymptotic conditions as numerical approximations of small
parameters
Theorem 2.1
Let p be an odd prime
number, n ≥1,
K ⊆{1, . . . , n} is
non-empty, W ∈Fℓ×n
p
.
Certified
The main
theorem of
block spectra
and two types of
distances
Preserved meaning: Conditional sentence: The conclusion is only
valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating
the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
2.2
Grad(N) is a linear
subspace of F2; the
number of non-trivial
Z2 grades is 2...
Certified
, Z2
The meaning of preservation: the two-way equivalence described
in ”Grade Space and Sub-ring Criterion”: both directions are
established on a given class, and removing either direction only
leaves one-sided implication/easily misread as: using one of the
directions as a sufficient condition alone.
Lemma 2.3
C3 = C5 = ∅,
C7 = {2, 5}
Certified
Four
background
lemmas
The meaning of preservation: the one established under the set
of pre-assumptions of ”2.4 Four Background Lemma”/is easily
misread as: removing the pre-assumptions and treating it as an
unconditional conclusion.
Lemma 2.4
Let p be an odd prime
number such that
p ≡3 mod 4 and
p ≥19.
Certified
Four
background
lemmas
Preserved meaning: Conditional sentence: The conclusion is only
valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating
the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
Lemma 2.5
Suppose p ≡1 mod
4, p ≥5, K contains
three coordinates, wi,
wj, wk is any . . .
Certified
Four
background
lemmas
Preserved meaning: Conditional sentence: The conclusion is only
valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating
the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
Lemma 2.6
Let p be any odd
prime number, n ≥4,
K ⊆{1, . . . , n} and
—K—= 4.
Certified
Four
background
lemmas
The meaning of preservation: a conclusion with clear applicable
conditions: it is only valid within the range of the model and
parameters. It is not automatically inherited beyond this
range/can be easily misread as: read as an unconditional assertion
that is true for all models, or read the lower bound as an exact
value.
Proposition
2.7
Suppose K′ ⊆K ⊆
{1, . . . , n} are all non-
empty, W ∈Fℓ×n
p
.
Certified
monotonicity of
cross-section
Preserved meaning: Conditional sentence: The conclusion is only
valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating
the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
Proposition
2.8
Let W ∈Fℓ×n
p
, add a
line u ∈Fpn below W
to get W ′ . . .
Certified
monotonicity of
cross-section
Preserved meaning: Conditional sentence: The conclusion is only
valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating
the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
50
Table 1 Ledger (part 2)
No.
statement
label
section
Caliber
Theorem 3.1
Let n ≥m ≥1,
K ⊆{1, . . . , n}
and |K| = m.
Certified
Modulo five
complete
block family
reduction
Four-point blocks, single-point blocks and complete defect clusters
without intersection
Theorem 3.2
For 1 ≤m ≤
7, there is
d5(m) = ⌈m
log5 2⌉; for
m = 8, there is
4 ≤d5(8) ≤5.
Certified
Modulo five
threshold table
m ≤7 exact, m = 8 double boundary
Corollary 3.1
For 1 ≤m ≤7,
m5(n, K) = ⌈m
log5 2⌉; for any
m ≥1 there
are two-sided
estimates.
Certified
Modulo five
threshold table
m = 8 is 4 ≤m5 ≤5
Theorem 3.3
For n ≥5,
K ⊆{1, . . . , n},
—K—= 5,
there is
m7(n, K) = 3;
for —. . .
Certified
Thresholds
of modulo 75
coordinates
and 6
coordinates
The meaning of preservation: The branch established under the
set of pre-assumptions of ”3.2 Thresholds of Modular Seventy-five
Coordinates and Six-Coordinates” can easily be misinterpreted as:
removing the pre-assumptions and treating it as an unconditional
conclusion.
Theorem 3.4
For all twenty-
one prime
numbers p
from 11 to
97, there are
mp(n, K) = 2
(n ≥5 . . .
Measurement
Twenty-one
prime numbers
from 11 to 97
Preserved meaning: The branch established under the set of pre-
assumptions of ”3.3 Twenty-one prime numbers from 11 to 97”
can easily be misinterpreted as: removing the pre-assumptions and
treating it as an unconditional conclusion.
Corollary 3.2
Let n ≥5,
K ⊆{1, . . . , n},
—K—= 5.
Certified
Twenty-one
prime numbers
from 11 to 97
Preserved meaning: Conditional sentence: The conclusion is only valid
within the scope of the stated premise. Once the premise is invalid,
it will no longer be inherited/easily misread as: treating the premise
as generally valid, or continuing to quote in the interval where the
premise is invalid.
Proposition
3.1
For fixed odd
prime numbers
p and positive
integers m, we
have mp(m) ≤
mp(m + 1).
Certified
Monotonicity
and general
bounds of
threshold
functions
Preserved meaning: Conditional sentence: The conclusion is only valid
within the scope of the stated premise. Once the premise is invalid,
it will no longer be inherited/easily misread as: treating the premise
as generally valid, or continuing to quote in the interval where the
premise is invalid.
Proposition
3.2
If the ℓrow
weight satisfies
Λ(W ) > 0 on
m coordinates,
then 2m ≤pℓ,
so m . . .
Certified
Monotonicity
and general
bounds of
threshold
functions
The meaning of preservation: a conclusion with clear applicable
conditions: it is only valid within the range of the model and
parameters. It is not automatically inherited beyond this range/can be
easily misread as: read as an unconditional assertion that is true for
all models, or read the lower bound as an exact value.
Proposition
3.3
For p ≥5 and
any m ≥1, we
have mp(m) ≤
⌈m/ 2⌉.
Certified
Monotonicity
and general
bounds of
threshold
functions
Preserved meaning: Conditional sentence: The conclusion is only valid
within the scope of the stated premise. Once the premise is invalid,
it will no longer be inherited/easily misread as: treating the premise
as generally valid, or continuing to quote in the interval where the
premise is invalid.
51
Table 1 Ledger (part 3)
No.
statement
label
section
Caliber
Theorem
4.1
Let p be an odd
prime number, n ≥2,
K ⊆{1, . . . , n} is
non-empty, W ∈
Fℓ×n
p
.
Certified
Block family
formula for
full-fiber scalar
distance
Preserved meaning: precise counting or structural description
of finite objects: numerical values are determined by clear
parameters, without assertions of computational difficulty/easily
misinterpreted as: reading counting formulas as proofs of
difficulty, or reading asymptotic conditions as numerical
approximations of small parameters
Theorem
4.2
Let p be an odd
prime number, n ≥1,
ℓ≥1, W ∈Fℓ×n
p
.
Certified
The exact
threshold for a
slot code to reach
full distance
The meaning of preservation: the two-way equivalence described
in ”Line-by-line separation of diagonal full distance and prime
threshold, L3, Proved”: both directions are established on the
given class, and only one-sided implication is left after removing
either direction/easily misread as: treating one of the directions
as
Corollary
4.1
For n = 1 to 8, the
smallest odd prime
number that makes
the diagonal subcode
full distance ℓexist is
as follows:
Certified
The exact
threshold for a
slot code to reach
full distance
The meaning of preservation: the existence of the object
under given assumptions; existence itself does not contain
constructability and uniqueness/easily misread as: read as
explicitly constructible, computable or unique.
Theorem
4.3
Let W ∈Fℓ×n
p
.
Certified
The boundary
where the equal
sign holds true
The meaning of preservation: a conclusion with clear applicable
conditions: it is only valid within the range of the model and
parameters. It is not automatically inherited beyond this
range/can be easily misread as: read as an unconditional
assertion that is true for all models, or read the lower bound
as an exact value.
Theorem
4.4
Let n = 3
Certified
Strictly unequal
structural
boundaries
The meaning of preservation: a conclusion with clear applicable
conditions: it is only valid within the range of the model and
parameters. It is not automatically inherited beyond this
range/can be easily misread as: read as an unconditional
assertion that is true for all models, or read the lower bound
as an exact value.
Theorem
5.1
Among the 20 fusion
table isomorphic
classes of rank six,
exactly 18 classes
are single-generated,
and exactly 2 classes
require . . .
Measurement
Generate atomic
classification
Preserved meaning: Isomorphism at the structural level: only
fixes the isomorphism class or orbit, not the specific mapping or
representative element/Easy to be misread: read as layer-by-layer
isomorphism, natural isomorphism or isomorphism that can be
written explicitly.
Theorem
5.2
Among the 20
isomorphic classes
of rank six, there
are exactly 3 simple
classes, namely type
1, type 2 and . . .
Measurement
Fusion of subrings
and simplicity
Preserved meaning: Isomorphism at the structural level: only
fixes the isomorphism class or orbit, not the specific mapping or
representative element/Easy to be misread: read as layer-by-layer
isomorphism, natural isomorphism or isomorphism that can be
written explicitly.
Theorem
5.3
Among the 20
isomorphic classes
of rank six, exactly
5 classes have non-
trivial Z2 grades,
namely . . .
Measurement
Z2 hierarchical
space
Preserved meaning: Isomorphism at the structural level: only
fixes the isomorphism class or orbit, not the specific mapping or
representative element/Easy to be misread: read as layer-by-layer
isomorphism, natural isomorphism or isomorphism that can be
written explicitly.
Theorem
5.4
Class 12 has the
following properties
simultaneously
among the 20 rank-
six isomorphic
classes: the
hierarchical space
dimension is 2, which
is. . .
Measurement
The only two-
dimensional
graded extreme
class
Preserved meaning: Isomorphism at the structural level: only
fixes the isomorphism class or orbit, not the specific mapping or
representative element/Easy to be misread: read as layer-by-layer
isomorphism, natural isomorphism or isomorphism that can be
written explicitly.
52
Table 2 Consistency Check
Check items
Check method
pass criterion
result
Terminology
unification
Full text search for proper names
in this article
Each proper name is defined only when it is first
defined or assigned in the appendix’s symbol table.
Pass
label complete
Extract numbers one by one and
state the last label
Each item has exactly one set of tags
Pass
Caliber row
complete
Compare the statements one by
one with the following lines of
caliber
After each statement there is a line of preservation
and misreading.
Pass
Ledger coverage
Comparison of text statement
count and table 1 row count
Two numbers are equal
Pass
References are
reachable
Extract text references to
numbered entries
Corresponding entries are found for each citation
Pass
Disable expression
Retrieve untagged theorem
statements
Zero hits
Pass
File: recheck −QRT.py; content: This recalculation script; SHA256 first twelve digits:
f5203a4df0be. File: readings −QRT.csv; content: This article reads the ledger; SHA256
first twelve digits: 17ecb148e624.
Table 1 has 27 rows in total: certified 22, measurement 5, program 0. The six items
in Table 2 are checked one by one on the final document, and the result column only
indicates pass or fail, not the degree. The two files are submitted with the manuscript
and are implemented in pure standard libraries. The output of ALL PASS in the last
line means passing.
Falsification and correction of records
Each entry in this record is one line, arranged according to the original idea, the
method of falsification, and the destination of the capitalization. Only assumptions that
have been actually overturned or narrowed are registered; established conclusions are not
included here.
None.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit https:
//github.com/cangzeng/agent-math-ledger
and
https://github.com/cangzeng/
agent-physics-ledger and https://github.com/cangzeng/falsification-ledger
and https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] P. Etingof, D. Nikshych, V. Ostrik. On fusion categories. Annals of Mathematics,
2005, 162(2): 581–642. DOI: 10.4007/annals.2005.162.581.
[2] V. Ostrik. Fusion categories of rank 2. Mathematical Research Letters, 2003, 10(2–3):
53
177–183. arXiv:math/0203255.
[3] P. Bruillard, S.-H. Ng, E. C. Rowell, Z. Wang. On classification of modular categories
by rank. International Mathematics Research Notices, 2016, 2016(24): 7546–7588.
arXiv:1507.06680.
[4] V. Ostrik. On formal codegrees of fusion categories. Mathematical Research Letters,
2009, 16(5): 895–901. arXiv:0902.3250.
[5] S. Morrison, E. Peters, N. Snyder. Categories generated by a trivalent vertex. Selecta
Mathematica, 2017, 23(2): 817–868. arXiv:1501.06869.
[6] E. C. Rowell, R. Stong, Z. Wang. On classification of modular tensor categories.
Communications in Mathematical Physics, 2009, 292(2): 343–389. arXiv:0712.1377.
[7] K. Ireland, M. Rosen. A Classical Introduction to Modern Number Theory. 2nd ed.
New York: Springer, 1990.
[8] R. Lidl, H. Niederreiter. Finite Fields. 2nd ed. Cambridge: Cambridge University
Press, 1997.
[9] T. Tao, V. Vu. Additive Combinatorics. Cambridge: Cambridge University Press,
2006.
[10] J. S. Birman. Braids, Links, and Mapping Class Groups. Princeton: Princeton Uni-
versity Press, 1974.
[11] S. Bigelow. Braid groups are linear. Journal of the American Mathematical Society,
2001, 14(2): 471–486.
[12] B. Bakalov, A. Kirillov Jr. Lectures on Tensor Categories and Modular Functors.
Providence: American Mathematical Society, 2001.
[13] L. de Moura, N. Bjrner. Z3: An Efficient SMT Solver. Tools and Algorithms for the
Construction and Analysis of Systems, 2008, 4963: 337–340.
[14] A. Ignatiev, A. Morgado, J. Marques-Silva. PySAT: A Python Toolkit for Proto-
typing with SAT Oracles. Theory and Applications of Satisfiability Testing, 2018,
10957: 428–437.
[15] F. J. MacWilliams, N. J. A. Sloane. The Theory of Error-Correcting Codes. Ams-
terdam: North-Holland, 1977.
[16] Zhou C, Zhou Z. Rigid Fusion Cryptography A: A Post-Quantum Public-Key Cryp-
tographic Framework Based on Fusion Categories and Ocneanu Rigidity. Zenodo,
2026. https://doi.org/10.5281/zenodo.25584973.
[17] Zhou C, Zhou Z. Rigid Fusion Cryptography B: Modular Data Cryptography—A
Security Framework Based on the Topological Spectral Rigidity of the S-Matrix and
T-Matrix. Zenodo, 2026. https://doi.org/10.5281/zenodo.25585164.
54
[18] Zhou C, Zhou Z. Rigid Fusion Cryptography C: Anyon Cryptography—A Security
Framework Based on Non-Abelian Braiding and Topological Quantum Computation.
Zenodo, 2026. https://doi.org/10.5281/zenodo.25585225.
[19] Zhou C, Zhou Z. Rigid Fusion Cryptography D: Public Coordinate Fibres and Mini-
mal Determining Sets of Symmetric Orthogonal Matrices over Finite Fields. Zenodo,
2026. https://doi.org/10.5281/zenodo.25586084.
[20] Zhou C, Zhou Z. Rigid Fusion Cryptography E: Complete Classification of Low-Rank
Commutative Self-Dual Fusion Tables and Candidate Compression. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25586291.
[21] Zhou C, Zhou Z. Rigid Fusion Cryptography F: Fibre Counts of Finite Observations
and the Exact Structure of the Burau Image. Zenodo, 2026. https://doi.org/10.
5281/zenodo.25586489.
[22] Zhou C, Zhou Z. Rigid Fusion Cryptography G: Fibre Counts of Finite Observations,
Public Coordinates and the Exact Structure of the Burau Image. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25617128.
[23] Zhou C, Zhou Z. Rigid Fusion Cryptography H: Fibre Embeddings, Marked Fusion-
Table Isomorphism and Lower Bounds for Three Attack Models. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25617304.
[24] Zhou C, Zhou Z. Rigid Fusion Cryptography I: Mixed Observations, Parametric
Burau Images and Rigid Table Boundaries. Zenodo, 2026. https://doi.org/10.
5281/zenodo.25671562.
[25] Zhou C, Zhou Z. Rigid Fusion Cryptography J: Amplitude Decomposition, Three-
Coordinate Thresholds and Rank-Six Boundaries. Zenodo, 2026. https://doi.org/
10.5281/zenodo.25672035.
[26] Zhou C, Zhou Z. Rigid Fusion Cryptography K: Four-Coordinate Thresholds, Dis-
tance Boundaries and Complete Rank-Six Classification. Zenodo, 2026. https:
//doi.org/10.5281/zenodo.25672519.
55
Appendix A Recalculation range, accompanying readings and
hashing
This appendix records the limited readings and their boundaries that can be reviewed
by the copy accompanying the manuscript. Submit recheck −QRT.py and readings −
QRT.csv with the manuscript, both of which are pure standard library implementations
of Python 3 and do not rely on floating point, random numbers, external solvers or
networking; execute python recheck −QRT.py in the directory, output ALL PASS on
the last line, and write the readings into readings −QRT.csv. The script reviews the
modulo five threshold, modulo seven five and six coordinate witnesses, the 21 prime
number witnesses from 11 to 97, the diagonal full distance threshold, the modulo seven
three line witness distance, and the explicit support-one collision of p = 13 and p = 17.
Rank 6’s 1230 label tables, 20 isomorphic classes and class-wise invariants come from the
classification records of the complete constraint enumeration. The accompanying script
does not rerun the Rank 6 full solution enumeration.
A.1 Running environment and scripts
The running environment of the accompanying script is the Python 3 standard library;
the command is to run python recheck −QRT.py in the directory. The script checks the
six rows of readings in Table A.2 one by one and outputs ALL PASS. The 15180 normal-
ized candidates of modulo seven with stage readings of 320, 80, 20, 0, 21 prime witnesses,
diagonal full distance thresholds 3, 5, 11, 17, 37, 67, 131, 257 are recalculated by the
script; the 1230 tables of rank six, 20 classes and generated elements, subrings, hierar-
chical space readings are registered according to the complete enumeration classification
table.
A.2 Accompanying file hash
Table A.1 lists the complete SHA −256 of the two documents accompanying the
manuscript. The hash is printed as 32 bits plus 32 bits, and the middle space is removed
to obtain a complete 64-bit hexadecimal string; any reader can recalculate it with the
same algorithm and check it word for word.
Table A.1. SHA −256 hash of accompanying copy and reading ledger
File
SHA −256 (32 bits plus 32 bits)
recheck −QRT.py
dce39df839c3de1e 81aaf4d1 7d907196 8171e8d6 d9979806 1995fe86 ae574652
readings −QRT.csv
48cd86361ef36325 da1747d5 34327095 27274332 67ce9f7f 15c908fe f291f705
A.3 Comparison of text figures and reading ledger
Table A.2 corresponds the six readings actually reviewed in the manuscript script with
the positions in the text one by one. The values in the table are taken from readings −
QRT.csv, and these values will not be converted twice when quoted in the text.
56
Table A.2. Comparison of key values in the text and fields in the reading ledger
File
Field
numerical value
Text position
readings −
QRT.csv
Modulo five threshold d5(m):
m ≤7 is 1,1,2,2,3,3,4; m = 8
is 4 ≤d5(8) ≤5
The number of complete defects is 80,302,1448,7646,40230; the coordinate
pair has 96 zeroizations at m = 8, and the five-row matrix has 0
zeroizations
Theorem 3.1,
3.2
readings −
QRT.csv
Module 75 and 6 coordinates
two lines of testimony
W5 and W6 all allow block families without zero sum, 2/2 passes
Theorem 3.3
readings −
QRT.csv
Two-line testimony for the
21 prime numbers from 11 to
97
Passed 21/21; no zero-sum block families
Theorem 3.4,
Table C.1
readings −
QRT.csv
The smallest prime number
with diagonal full distance
n = 1..8
3,5,11,17,37,67,131,257;8/8 Witness symbols and mutual differences
Theorem 4.2,
Corollary 4.1
readings −
QRT.csv
Model seven and three lines
witness the two types of
distances of W7
d∆(W 7) = 2; dscalar(W 7) = 1; Collision block family projection (0, 0, 4)
Theorem 4.4
readings −
QRT.csv
Explicit support-collision of
p = 13 and p = 17
p = 13 gets (0, 12); p = 17 gets (9, 0); the supports are both 1
Theorem 4.4
The comparison table only covers the six items that are directly reviewed by the script
attached to the manuscript; the 1230 label tables, 20 isomorphic classes, and class-by-
class invariant classification records from the complete constraint enumeration of rank
six are not re-run by the script attached to the manuscript.
Appendix B Modular seven exhaustive enumeration, witness ver-
ification and prime number census details
This appendix completes the limited computational details of 3. The normalization
of the two-row exclusion of modulo 75 coordinates is as follows: any rank two-row ma-
trix W ∈F 2×5
7
is left multiplied by column permutation and GL2(F7) into the first two
columns e1 = (1, 0), e2 = (0, 1). Left multiplication does not change whether any ampli-
tude vector is zero, and column permutation does not change whether there is a collision
in the block family, so this normalization covers all rank-two candidates. If the remaining
three columns are equal to e1, e2 or equal to each other, then the same column will appear,
and the amplitude of the two-point block is zero, which has been eliminated; the remain-
ing three columns are taken from the mutually different ternary subset of F 2
7 \ {0, e1, e2}.
The set has 46 elements, so the number of candidates is C(46, 3) = 15180. The phased
pass numbers in Table 3.2 were enumerated and reviewed by the accompanying standard
library: 15,180 total candidates; 320 that passed the 32 signed and pairwise different con-
ditions of the five single-point blocks; among these 320, 0 passed the entire block family
check of ”one two-point block plus three single-point blocks”; the number of passes that
passed the independent check of ”one four-point equal parts block plus one single-point
block” was 80, ”two two-point blocks plus one single-point block” has a pass count of 20.
Since the third stage is already 0, the pass number of all block family checks must be 0.
For the three-line witnesses W5 and W6, the number of fully checked block families is
as follows: when m = 5, the number of allowable block divisions is 41, and the number
of block families with parameters that need to be checked after expansion for parameter
c ∈C7 = {2, 5} is 111; when m = 6, the number of block divisions allowed is 176, and the
number of block families with parameters is 621. Each parameterized block family then
checks all 2r signed sums, all of which are non-zero vectors in F 3
7 . The matrix is listed
57
by coordinate column vector as follows: The column vectors of W5 are (0, 6, 3), (2, 4, 5),
(1, 4, 4), (1, 2, 5), (5, 0, 4); the column vectors of W6 are (1, 2, 3), (2, 0, 2), (5, 5, 4), (3, 3, 3),
(3, 0, 3), (3, 1, 4). Readings w5ok = true, w6ok = true.
To demonstrate the caliber of block family verification, the single-point block family
{1}, {2} of W5 is taken in parallel with the parameters: the amplitude of the single-point
block family is ε1w1 + ε2w2, εi ∈{±1}, and four vectors are directly calculated w1 + w2 =
(2, 10, 8) = (2, 3, 1),w1 −w2 = (−2, 2, −2) = (5, 2, 5),−w1 + w2 = (2, −2, 2) = (2, 5, 2),
−w1 −w2 = (−2, −10, −8) = (5, 4, 6), both are non-zero.
Then take the two-point
block {1, 3} and the single-point block {4}, and set the parameter c to 2 or 5. The block
amplitudes are respectively ε1 c(w1−w3)+ε2w4. Check one by one, and the script returns
non-zero for all symbol combinations. Such block-by-block calculation is encapsulated
in the program as checkallblocks(W, p). After inputting the matrix and prime numbers, it
returns a Boolean value and the first failed block family; for W5, W6 and 21 two-line
witnesses, the return values are all true.
For the twenty-one prime numbers from 11 to 97, each prime number p corresponds to
a 2×5 matrix, whose two rows are shown in Table C.1. The check is done independently
for each prime: after confirming that the five column vectors are non-zero and that both
rows and columns have full rank, the signed sum is checked family-wise for all 41 block
partitions with parameters c ∈Cp. The passing number of twenty-one prime numbers
is 21, and the number of prime numbers is 21. The two rows of the weight matrix of
p = 11 are (5, 5, 6, 2, 5) and (0, 3, 4, 4, 2), and the five column vectors are (5, 0), (5, 3),
(6, 4), (2, 4), (5, 2).
A.4 Recalculation sequence and commands
To recalculate, just run python recheck −QRT.py in the directory; the script checks
the six rows of readings in Table A.2 in sequence, outputs ALL PASS after each assertion
passes, and generates readings −QRT.csv. The modular seven normalization candi-
dates and the 21 prime witnesses are re-checked by the script according to the matrix
in the table; the rank six class-wise invariants are registered according to the complete
enumeration classification table, and do not require the script to be re-run.
The hash in Table A.1 is transitive: if the content of any accompanying file changes
and its SHA −256 does not match the value in the table, it can be found through
manual verification. Hash only proves that the contents of the file are consistent and
does not prove the mathematical proposition itself; the correctness of the proposition
is still jointly borne by the checking function in the script and the text proof. Each
finite number reviewed by the accompanying script in the text is consistent with the
corresponding line of readings −QRT.csv: 21 corresponds to the witness number from
11 to 97, 15180 and 320 correspond to the stage count of the modulo seven normalization
check, 3, 5, 11, 17, 37, 67, 131, 257 correspond to the minimum prime number list of
Table 4.1; rank six 1230 and 47 from the complete enumeration classification table.
58
Two-line witness table for Appendix C 11 to 97
Table C.1 lists two rows of the 2 × 5 weight matrix Wp for the twenty-one primes p.
Each row is listed in sequence by five coordinates, that is, the five components of the
jth row of Wp are wj
1, . . ., wj
5. All matrices pass the block family check, and for each p
there is ΛK(Wp) > 0, so mp(n, K) ≤2; the lower bound 2 comes from the four-coordinate
single scalar impossibility lemma, so mp(n, K) = 2 when n ≥5, |K| = 5.
Table C.1. Two-line witness for the 21 prime numbers from 11 to 97
p
Wp The five components of line 1
Wp The five components of line 2
11
(5, 5, 6, 2, 5)
(0, 3, 4, 4, 2)
13
(4, 4, 10, 9, 0)
(7, 3, 11, 7, 6)
17
(7, 9, 3, 15, 5)
(7, 14, 14, 8, 1)
19
(16, 2, 11, 13, 2)
(3, 12, 7, 18, 16)
23
(9, 13, 9, 20, 21)
(17, 12, 1, 0, 2)
29
(10, 9, 14, 18, 7)
(5, 3, 20, 27, 4)
31
(28, 1, 21, 19, 24)
(30, 27, 27, 27, 20)
37
(35, 4, 20, 22, 5)
(27, 11, 22, 27, 2)
41
(23, 16, 25, 27, 0)
(14, 33, 37, 18, 9)
43
(19, 23, 6, 34, 36)
(40, 17, 14, 2, 26)
47
(45, 17, 29, 4, 43)
(3, 34, 7, 26, 41)
53
(31, 26, 3, 19, 17)
(21, 22, 12, 9, 19)
59
(7, 44, 14, 2, 9)
(24, 38, 41, 6, 0)
61
(48, 53, 48, 30, 24)
(24, 38, 19, 34, 35)
67
(10, 7, 49, 57, 8)
(59, 39, 55, 51, 42)
71
(1, 0, 11, 39, 63)
(35, 42, 40, 22, 4)
73
(40, 38, 37, 50, 62)
(65, 18, 2, 47, 46)
79
(59, 12, 70, 71, 26)
(29, 34, 48, 40, 23)
83
(31, 3, 44, 79, 38)
(26, 62, 70, 39, 34)
89
(6, 23, 22, 78, 68)
(50, 3, 38, 4, 44)
97
(34, 57, 23, 41, 59)
(30, 63, 21, 5, 79)
Each matrix in Table C.1 is recorded as 5 column vectors; the transposition into two
rows in the table is only for the convenience of checking the coordinate weights. The
matrix of p = 11 is also explained inline in 3.3, which is consistent: the first line is
(5, 5, 6, 2, 5), the second line is (0, 3, 4, 4, 2), and the five column vectors are (5, 0), (5, 3),
(6, 4), (2, 4), (5, 2). All values in this table are taken from the explicit matrix of Table
C.1; the hashes are listed in Table 3 at the end of the article.
Appendix D Proof Checklist for Thirteen Theorems
This appendix lists the proof input, key intermediate conclusions, and check points
that can be located in the text of each theorem in numbered order, making it easier to
review each item without relying on the narrative order. The list only lists the proof
steps already written in the text and does not introduce new assumptions or readings.
(Theorem 2.1) The input is the block decomposition and fiber difference equation of
Lemma 2.1. There are three key steps: first, the difference between different points in the
fiber only flips on a certain non-empty admissible block family, and the difference vector
59
is equal to 2 P εC α(C; cC); second, p is an odd prime number so that 2 It is reversible, so
the difference vector is zero if and only if the signed amplitude sum is zero, and its support
size is equal to the Hamming weight of the scalar reading difference; thirdly, minimizing
the entire block family results in ΛK(W), and minimizing the single-point block family
results in Λ∆
K(W). The check points are (i)−(iv) four equivalences and inequalities, and
ΛK(W) ≤Λ∆
K(W) ≤ℓ. The proof does not use a solver.
(Theorem 3.1) The direct computation of C5 = ∅is consistent with Lemma 2.1. C5
is empty and excludes two-point blocks and odd-order equal parts, but the four-point
equal parts of d = 2 and c = ±2 still exist; all four-point blocks and their disjoint unions
with single-point blocks are included in ∆5(K), then ΛK(W) > 0 is equivalent to W in
∆5(K) is non-zero everywhere. Taking only a single point family obtains the separation
set criterion, which gives the coordinate pair witness of the lower bound and m ≤7, but
it is not a complete condition.
(Theorem 3.2) The lower bound uses the count of Proposition 3.2 2m ≤5ℓ, which is
equivalent to ℓ≥⌈m log5 2⌉; the upper bound uses the coordinate pair of Proposition
3.3 {ei, 2ei}, which is equivalent to m = 2k and 2k −1 Given the k column and the k
column plus one column respectively, the total is ℓ≤⌈m/ 2⌉. When m = 1 to 7, the two
bounds are equal, and 1, 1, 2, 2, 3, 3, 4 are obtained; the verification point also includes
that the coordinate pair matrix is all non-zero on the 80, 302, 1448, and 7646 vectors of
the complete ∆5(K). When m = 8, the coordinate pair matrix has 96 zeroing defects, so
the five-row matrix W (8) is used instead. All 40230 complete defects are non-zero, and
d5(8) ≤5 is obtained; whether four rows is feasible is undecided.
(Theorem 3.3) The proof of lower bound 3 is divided into two steps: first, permute any
two rows of matrices by columns and normalize GL2(F7) to the first two columns e1, e2, a
total of C(46, 3) = 15180 candidates; then check for each candidate that all single-point
blocks, two-point blocks, four-point blocks, etc. are not intersected and merged. The
three-stage readings are 320, 80, 20, 0, and the final stage is zero, so the two lines must
not satisfy Λ > 0. The upper bound 3 is given by two three-row matrices W5 and W6:
W5 covers m = 5, W6 covers m = 6; the two-row impossibility of m = 6 can also be
restricted to any five coordinates and refers to m = 5 The lower bound of is obtained
because if two rows of six coordinates are feasible, it is still feasible on five coordinates
after deleting one column. The verification points are the column-by-column readings of
Table 3.2, Table 3.3 and Appendix B.
(Theorem 3.4) Lower bound 2 A four-coordinate single scalar from Lemma 2.6 is
impossible: if a single scalar row satisfies Λ > 0 at five coordinates, then the restriction
is also satisfied at any four coordinates, contradicting Lemma 2.6. The upper bound 2
is given by 21 2 × 5 matrices Wp; each matrix first confirms that five columns are non-
zero and two rows are linearly independent, and then checks the signed sum of 41 block
partitions with all c ∈Cp. Passing number 21, number of prime numbers 21. The check
points are the two rows of values in Table C.1, the inspection process in Appendix B and
the file hash in Table A.1.
(Theorem 4.1) The proof directly restates the reasoning of Theorem 2.1(ii): any dif-
ference point by Lemma 2.1 corresponds to a non-empty block family F, whose scalar
60
reading difference is equal to 2 times the signed amplitude sum; p is an odd number
making 2 reversible, and the support size of the difference vector is equal to the support
size of the amplitude sum; for F, c, ε Take the minimum to get the formula. If ΦW is
not injective, there is a pair of points whose difference vector is zero and the distance is
zero, which is consistent with the formula. The check points are the non-emptiness of F
in the formula, c only selects non-single point blocks, and ε traverses all symbols.
(Theorem 4.2) Necessity: If d∆(W) = ℓ, then any non-zero diagonal difference vector
reads non-zero on all ℓscalar rows; taking the first row, its 2n signed sums must be
different, so 2n ≤p. Sufficiency: Take each row as (1, 2, 4, . . . , 2n−1), and its 2n subset
sum is 0 to 2n −1, because p ≥2n modulo p is mutually different; the signed sum is an
affine function of the subset sum, so it is also different in pairs; from Theorem 2.1(iii),
we get d∆(W) = ℓ. The check points are the subset sum and the signed sum differed by
a factor of 2 with a fixed translation −(2n −1), since p is an odd prime. Both steps are
bijections.
(Theorem 4.3) There are three situations: when p = 3 there is no non-trivial block;
when p = 5 and n ≤4 the only possible four-point block vector is a non-zero multiple
of the single-point vector, so the minimum set supports the same; when n = 1 there is
only a single-point block; n = 2, p ≥7 When all four types of block families are listed,
the single-point block family gives ±wi and ±w1 ± w2, and the two-point block gives
±c(w1 −w2), because c ∈Fp× has the same support as w1 −w2, while w1 −w2 Already
the diagonal difference direction. The support of each type of block family is no less than
d∆(W), which is equal to dscalar(W) ≤d∆(W). The check point is the exhaustibility of
the four types of block families when n = 2 and the reversibility of c.
(Theorem 4.4 (i)) Take w1 = (1, 1), w2 = (2, 2), w3 = (4, 6). Injectivity is divided into
three types of block families: the three single-point block difference vectors are eliminated
by ai ∈{−1, 0, 1} to obtain a3 = 0, a1+2a2 = 0, so there are only zero solutions; the three
two-point blocks plus the remaining single-point blocks are used to solve the quadratic
equation one by one, and the solution is only possible in p = 2 or p = 3, and p ≥11 are
all excluded; c of the two-point block does not participate, because only the two vectors
need to be checked to be proportional. d∆= 2 is obtained by two lines with eight signed
signs each and two differences: the first line differs by an even number at most 14, the
second line differs by an even number at most 18, p ≥11 does not divide any non-zero
number in them. dscalar = 1 is divided by quadratic characteristic trichotomy: χ(3) = 1
uses c = 1/2, χ(3) = −1, χ(5) = 1 uses c = 2/3, χ(3) = χ(5) = −1 uses c = 1/4
and χ(15) = 1, each of the three cases gives a sum vector with exactly one non-zero
coordinate.
(Theorem 4.4(ii)) It is impossible to achieve d∆= 2 with two rows, since 8 signed sums
per row do not fit into the 7 elements of F7, so d∆≤1, so that any injective two-row
matrix satisfies dscalar = d∆= 1. The column vectors of the three rows W7 are (6, 1, 0),
(4, 2, 4), (3, 2, 5); injectivity is given by the full block family check (allok = true), d∆= 2
by the supported minimum 2 of all non-zero a ∈{−1, 0, 1}3 Given, dscalar = 1 is given by
w3 + 2(w1 −w2) = (0, 0, 4). The check points are the seven rows of readings and modulo
7 operations in Table 4.3.
61
(Theorems 5.1 to 5.4) The four theorems share the same set of inputs: 1230 label tables,
20 isomorphism classes, and five non-zero basis indices. Theorem 5.1 performs the closure
of 15 candidate sets for each class, and obtains 18 classes g = 1, 2 classes g = 2; Theorem
5.2 enumerates 32 zero-containing subsets and filters them by multiplication closure, and
obtains 3 simple classes, 47 true subrings and their rank distributions of 25, 14, 8, and
0; Theorem 5.3 solves the equation above F2 gi + gj + gk = 0, we get the class numbers
15, 4, 1 with dimensions 0, 1, 2; Theorem 5.4 combines the item-by-item readings of
Table 5.1 and Table 5.2 into the 12th class. The checkpoint is an axiom review of the
full enumeration 1230/1230 via the file hash with the accompanying copy.
Appendix E Main notation table
Table E.1 summarizes symbols that are used repeatedly throughout the text; symbols
are defined at their first occurrence and are only indexed here.
Table E.1. Main symbols in the full text
mark
meaning
p, Fp, Fp×
Odd prime numbers, p element finite field and its non-zero element multiplicative group
χp
Quadratic features on Fp, χp(0) = 0
Ωn(p)
The set of symmetric orthogonal matrices satisfying ST = S and S2 = In
K, m
Missing diagonal coordinate set and its size
W, wi, ℓ
Weight matrix, ith column vector, and scalar row number
ΦW
Observation map containing all off-diagonal coordinates and ℓdiagonal linear functionals
Cp
Parameter set that satisfies χp(1 −c2) = 1
ΛK(W)
Minimum number of non-zero coordinates over the entire admissible block family for signed
amplitude sums
Λ∆
K(W)
Homogeneous minimum restricted to single point block family
dscalar(W), d∆(W)
Full fiber scalar distance and diagonal subcode distance
αF(ε)
Signed amplitudes and vectors of the block family F under the signed vector ε
mp(m)
Minimum number of lines such that Λ > 0 on m missing coordinates
mp(n, K)
Minimum number of rows on n coordinates, missing set K
N, Nk
ij
Rank six fusion table and its structural constants
Grad(N), d(N)
Z2 Hierarchical space and its dimensions
Appendix F Recalculations, Readings and Hashes
Three recalculable materials for this article are submitted with the manuscript: the
recalculation script recheck −QRT.py, the reading account book readings −QRT.csv,
and the readings−theorem correspondence of Table F.1. The first two are implemented
in pure standard libraries. Table F.1 shows the correspondence between readings and
theorems. The output of ALL PASS at the last line of the script means passing; each
line of the reading ledger is marked with its corresponding theorem number, and readings
without corresponding theorems are not recorded.
62
Table F.1. Correspondence between readings and theorem
Reading
value
Correspondence
theorem
pronunciation
Modulo five threshold
d5(m): m ≤7 is
1,1,2,2,3,3,4; m = 8 is
4 ≤d5(8) ≤5
The number of complete defects
is 80,302,1448,7646,40230; the
coordinate pair has 96 zeroizations
at m = 8, and the five-row matrix
has 0 zeroizations
Theorem 3.1, 3.2
Generate ∆5(K) according to the four-point block and
non-intersection, m ≤7 using coordinate pairs, m = 8
using explicit five-row matrix W8 to verify item by
item
Module 75 and 6
coordinates two lines
of testimony
All admissible block families of Wm5
and Wm6 have no zero sum, 2/2
passes
Theorem 3.3
For five and six coordinates, enumerate all non-
intersecting block families and all symbols of single-
point, two-point and four-point parts respectively, and
check that the weighted sum vector is not zero.
Two-line testimony for
the 21 prime numbers
from 11 to 97
Passed 21/21; no zero-sum block
families
Theorem 3.4
Read the weights of the two rows of Table C.1 prime
by prime, and exhaustively check all admissible
block families and all symbols according to the five
coordinates
The smallest prime
number with diagonal
full distance n = 1..8
3,5,11,17,37,67,131,257;8/8 Witness
symbols and mutual differences
Theorem 4.2
Corollary 4.1
For each n, take the smallest odd prime number that
is not less than 2n, use weight (1, 2, . . . , 2n−1) to
exhaustively 2n signed sums and check for mutual
differences
Model seven and three
lines witness the two
types of distances of
W7
d∆(W 7) = 2; dscalar(W 7) = 1;
Collision block family projection
(0, 0, 4)
Theorem 4.4
For W7, enumerate all signed coordinate combinations
to get 2, then enumerate the two-point block {1, 2}
parameter 2 and add the single-point block {3} to get
support 1
Explicit support-
collision of p = 13 and
p = 17
p = 13 gets (0, 12); p = 17 gets
(9, 0); the supports in both cases are
1
Theorem 4.4
Verify c = 7 ∈C13 and c = 13 ∈C17, and calculate the
union non-zero coordinates according to c(w2−w3)+w1
File: recheck −QRT.py; content: This recalculation script; SHA256 first twelve digits:
f5203a4df0be. File: readings −QRT.csv; content: This article reads the ledger; SHA256
first twelve digits: 17ecb148e624.
The hash takes the first twelve digits of SHA256 and can be changed by changing one
word, so it can be used to check whether the delivery and the replica are the same version.
The values in Table F.1 are output by the actual running of the script and are not filled
in by hand; any assertions not covered by the script will not appear in this table.
The following items are arranged in the order of first appearance in the text, and the
serial numbers are consistent with the square brackets in the text; each item is a publicly
available publication.
63
