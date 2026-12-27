Rigid Fusion Cryptography I - Mixed Observations,
Parametric Burau Images and Rigid Table Boundaries
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 27, 2026
Abstract
This paper studies the interface between finite observations and rigid algebraic
structures in four settings: symmetric orthogonal matrices over finite fields, the
reduced Burau representation of the three-strand braid, commutative self-dual fu-
sion tables, and their coordinate subsets and linear functionals. Twelve numbered
theorems are established. For symmetric orthogonal matrices, the paper shows that
omitting even one off-diagonal coordinate makes every diagonal linear observation
non-injective, proves a sharp signed-subset-sum criterion when at most two diago-
nal coordinates are omitted, classifies trace observations and counts their minimal
determining sets, and constructs a multi-component amplitude-cancellation fam-
ily showing that the signed-sum criterion fails once three diagonal coordinates are
omitted. For the reduced Burau representation at arbitrary parameter t over a
prime field, the paper proves that for r = ordp(−t) ≥7 the projective image is
PSL2(Fp) or PGL2(Fp) according to the Legendre symbol of -t, determines the full
image as a determinant fibre with closed-form order, identifies the scalar kernel
dichotomy, and classifies the six small-order exceptions r ≤6. For fusion tables, it
proves that SU(2)k is rigid for every odd k, yielding infinitely many rigid labeled
tables in every even rank; it also completes the mixed-coordinate threshold census
for ranks four and five and counts isomorphism classes, automorphism groups, and
rigid tables through rank five. The paper separates proved structural theorems from
measured enumerations, records a labelled implication frontier, and leaves explicit
boundaries for noisy observations and higher-rank classification.
Keywords: symmetric orthogonal matrix; linear observation; Burau representation; fi-
nite field; fusion table; rigidity; finite group
1
Introduction
There is an often-overlooked interface between finite structures and cryptographic ar-
guments: what is publicly visible are finite entries, finite coordinates, or finite generators,
1
while complete objects are finite sets, finite groups, or finite tensor-type fusion tables.
Whether the observation mapping is injective, how big the fiber is when it is not injective,
what invariants characterize the group image, and how many isomorphic classes there are
for low-rank objects, these four questions determine how far the subsequent complexity
argument can go. This article takes the four most basic objects on this interface: sym-
metric orthogonal matrices on finite fields, reduced Burau representations of three-strand
braids, commutative self-dual fusion tables, and their coordinate subsets and linear func-
tionals. The twelve theorems fall into four positions: observation criterion, group image
structure, rigid family existence, and finite census. They not only give positive structures
but also retain negative boundaries.
The existing articles in this series have established the following baselines: the entire
row of fiber and trace distributions of symmetric orthogonal matrices has a closed form;
if only the upper triangular coordinate subset is disclosed, any coordinate subset except
the complete set is not a definite set; the three-strand braid reduction Burau means that
the image is divided into χp(−2) when the fixed parameter t = 2 modulo the prime
number p PSL2 or PGL2, the image order has a closed formula with the central core; the
commutative self-dual fusion table with rank no more than 5 has completed candidate
enumeration and isomorphic class merging.
At the same time, three boundaries are
clearly left: first, when the global variables such as coordinates and traces are mixed
and disclosed, what is the minimum sufficient set and whether there are still criteria for
any combination of coordinates; second, whether the general parameter t represented
by Burau can also give a unified image group classification and order closure; third,
whether there is an infinite family of high-rank rigid fusion tables, whether the rigid
label table and automorphism distribution with rank no more than 5 are complete, and
whether the mixing weight W reduces the determination threshold. This article deals
with these three boundaries head-on, and explicitly makes no out-of-bounds statement on
the fourth, further boundary −−noisy observations, average cases and standard model
reduction −−.
Mixed coordinate
observation
Admissible
block split
Signed ampli-
tude vector
Injectivity
or failure
Figure I.1. The mixed observation pipeline: coordinates and diagonal functionals are split into
admissible blocks, each block contributes a signed amplitude, and injectivity fails exactly
when a nonempty block sum cancels.
This article owes readers four accounts, one by one. The first is the necessary and
sufficient criteria and the boundary of counterexamples for mixed observations. A series of
existing results allows only a single subset of upper triangular coordinates to be disclosed,
and proves that only the complete set can determine the matrix. If another diagonal
linear functional is allowed to be disclosed in addition to the coordinates, the situation
will be immediately stratified: omitting non-diagonal coordinates will still lead to failure;
after all non-diagonal coordinates are disclosed, one non-zero weight can be uniquely
determined when the number of omitted diagonal coordinates is one; when the omission
2
number is two, the weight must avoid zero and equal and opposite collisions; when the
omission number is three, even if the weight is injective on the signed sum, it may still
be hit by two symmetric orthogonal matrices with the same non-diagonal coordinates
and the same trace value at the same time. This article writes the first two situations as
necessary and sufficient theorems, and the third failure as a counterexample theorem on
the infinite family of prime numbers, and gives the open boundary under general missing
numbers.
The second stroke is the unified structure of the parametric Burau image.
The
quadratic characteristic criterion has been given for the fixed parameter case; the dif-
ficulty with the general parameter t is that the order r of −t can take any factor from 1
to p −1, and the image may fall in the Borel subgroup, the dihedral group or the three
small alternating groups. This paper uses Dickson’s PGL2(Fp) subgroup classification
to exclude all intermediate types and prove that when r ≥7 only PSL2 and PGL2 are
left Two kinds; then use the fact that the commutator group is in SL2 and SL2 has no
index binary subgroup to prove that the hologram commutator is the entire SL2, thus
writing the hologram as a matrix set whose determinant falls in ⟨−t⟩, and obtain the
exact closed form of the image order and determinant fiber. The six exceptions to r ≤6
all give explicit structure, leaving no arguments undetermined.
The third item is the infinite family and finite threshold of the rigid fusion table.
Legitimacy only requires the four axioms of exchange, multiplicity freedom, self-duality
and integer combination, and does not require the table to come from the fusion category.
This paper proves that the SU(2)k fusion table automorphism group of odd k is trivial:
the Perron dimension is used to limit the automorphism to at most exchanges j and k−j,
and then the trace difference of the fusion matrix N1 and Nk−1 is used to exclude this
pair of exchanges, and finally each label is nailed along the distance of the path graph.
Because the rank of k takes any odd number is k + 1, so there is an infinite family of
rigid legal tables of any even number of ranks. On the finite side, this paper counts all
the definite coordinate subsets of rank 4 and rank 5, and obtains the minimum sizes of
6 and 12 respectively under simple coordinates, and the minimum sizes of 5 and 8 after
combining the total weight W; there are exactly six coordinate subsets of rank 5 that
reach the minimum size of 8, listed one by one. Automorphic distributions of rank 5 or
less are given together with rigid label table counts.
The fourth item is evidence boundaries and open interfaces. The theorems in this
article are divided into two categories: one is a handwritten proof, applicable to any odd
prime power or any odd prime number; the other is a complete enumeration of fixed
finite objects, and the readings are checked by the copy of the standard library attached
to the manuscript and registered in the reading ledger. The two types of conclusions have
different strengths and cannot be assumed to be mutually exclusive. Noisy observations,
average case difficulty, standard model security, classification of arbitrary nonlinear global
quantities and fusion tables of rank 6 and above are explicitly kept as open problems in
this article, and partial results are not packaged into full conclusions.
3
1.1
Main results and reading paths
Table 1.1 lists the locations, types, and dependencies of the twelve numbered theorems.
Section 2 fixes four types of objects and symbols; Section 3 proves four boundary theorems
and finite readings of mixed observations; Section 4 proves four theorems of parameterized
Burau images; Section 5 proves four theorems of fused table rigid families and finite
thresholds; Section 6 connects the results to a series of open problems one by one and
delimits them; Section 7 concludes. Appendix A explains the caliber and boundary of
the recalculation, Appendix B gives the theorem dependency table, Appendix C gives
the contribution status, Appendix D lists six minimal eight-coordinate sets of rank 5,
and Appendix I gives the accompanying copy, reading account book and hash.
Table 1.1. Twelve main theorems and evidence types
No.
Content summary
Scope of appli-
cation
Evidence type
3.1
Missing non-diagonal coordinates −trace obstacle
Any odd q, n ≥2
handwritten certifi-
cate
3.2
Omission of necessary and sufficient criteria for at most two diag-
onal coordinates
Any odd q, n ≥2
handwritten certifi-
cate
3.3
Complete classification of trace observations and minimal set
counting
Any odd q, n ≥2
handwritten certifi-
cate
3.4
Multi-component amplitude cancellation counterexample family
p ≡1 mod 3,
p > 11
Handwritten cer-
tificate + machine
inspection
4.1
General parameter projection image is divided into two parts
Odd prime num-
bers p, r ≥7
handwritten certifi-
cate
4.2
Holographic determinant fiber and order closure
Odd prime num-
bers p, r ≥7
handwritten certifi-
cate
4.3
Scalar kernel size bisection
Odd prime num-
bers p, r ≥7
handwritten certifi-
cate
4.4
Six minor-order exception categories
Odd prime num-
bers p, 1 ≤r ≤6
Handwritten cer-
tificate + machine
inspection
5.1
Rigid family of SU(2)k for odd k
Any odd number
k ≥1
handwritten certifi-
cate
5.2
Rank 4 Mixed Threshold Census
22 legal tables
Full enumeration
5.3
Rank 5 Mixed Threshold Census
132 legal forms
Full enumeration
5.4
Rank 5 or less Automorphism and rigid counting
162 legal forms
Full enumeration
Just remember three common structures as you read. First, the observation is always
”partial coordinates plus a global linear quantity”, and the fiber size is controlled by
the orthogonal relationship and the diagonal sign constraint. Second, the group image
is always ”determinant image plus commutator”, and the Dickson classification of two-
dimensional linear groups in finite fields compresses all intermediate subgroups into finite
lists. Third, the automorphism of the fusion table always takes the Perron dimension and
the spectrum of the multiplication matrix as invariants. The finite-rank deterministic set
directly treats the set of legal tables as a finite code, and counts whether any two tables
are separated by the coordinate subset.
4
2
Objects, symbols and basic facts
2.1
Symmetric orthogonal matrices and mixed observations
Fixed odd prime powers q and integers n ≥2. Let V = Fqn, with standard symmetric
bilinear form ⟨x, y⟩= Pn
i=1 xi yi. Let Ωn(q) be the set of all n × n matrices S that
satisfy ST = S and S2 = In; the row and column coordinates are numbered from 1 to
n. The upper triangular coordinate set is recorded as En = {(i, j) : 1 ≤i ≤j ≤n},
and its base is Mn = n(n + 1)/ 2. For T ⊆En, let S|T be the coordinate limit of S on
T. For the weight vector w = (w1, . . . , wn) ∈Fqn, define the diagonal linear functional
Lw(S) = Pn
i=1 wi Sii. The observation map is S 7→(S|T, Lw(S)). If the map is injective
on Ωn(q), then (T, w) is called a deterministic pair, or T and Lw jointly determine S.
If T contains all non-diagonal coordinates and only misses the diagonal coordinate set
K ⊆{1, . . . , n}, then K is said to be the missing diagonal set of the observation.
The elements of Ωn(q) do not have to be the sign choice of a diagonal matrix. The
second-order case has shown two types: diagonal type diag(±1, ±1) and reflective type
[[a, b], [b, −a]], where a2 +b2 = 1; the diagonal element of the reflective type can take any
value that satisfies the equation, and does not have to be ±1. This basic fact determines
that the following criteria cannot only count diagonal element symbols, but must also
consider the constraints of non-diagonal coupling on diagonal elements. On the other
hand, if two matrices share all off-diagonal coordinates, then the absolute value of each of
their diagonal elements is determined by the sum of off-diagonal squares in that row, and
only sign flips may occur; but sign flips are not independent, and non-diagonal equations
of orthogonal relationships will bind multiple flips together. The binding method is the
source of signed subset sum criteria and multi-component cancellation counterexamples.
For any S ∈Ωn(q), the eigenvalue of S can only be ±1, so V is decomposed into
V = V+ ⊥V−, where V+ and V−are +1 and −1 respectively. Both are non-degenerate
and orthogonal. In turn, given such an orthogonal decomposition, a symmetric orthogonal
matrix S can be uniquely determined. Therefore Ωn(q) can also be understood as the set
of symmetric orthogonal decompositions of V . This article only uses matrix coordinates
and equations and does not rely on further classification of feature space decomposition.
The classic basis for the classification of linear groups and subgroups in finite fields can
be found in [1][2]; when Dickson’s classification of PGL2(Fp) subgroups is used later, the
classification itself will not be proved separately.
2.2
Reduced Burau representation of three-strand braid
The three-strand braid group is shown B3 = ⟨σ1, σ2 | σ1σ2σ1 = σ2σ1σ2⟩. Fix the odd
prime number p and the parameter t ∈Fp×, reduce the Burau representation module
p and send σ1, σ2 to two second-order matrices A = [[−t, 1], [0, 1]] and B = [[1, 0], [t,
−t]]. Note Gt = ⟨A, B⟩≤GL2(Fp), note π : GL2(Fp) →PGL2(Fp) Be the mapping of
quotient to scalar matrix, and write Pt = π(Gt). Let r = ordp(−t) be the order of −t
in the multiplicative group Fp×, let χp be the quadratic characteristic on Fp, and it is
agreed that χp(0) = 0, χp(non-zero square) = 1, χp(non-zero non-square) = −1.
5
Two basic matrix relationships run through Section 4. First of all, the determinants of
A and B are det A = −t and det B = −t, so the determinant of any word only depends on
the word length: if the word consists of m letters, then det = (−t)m. Secondly, AB = [[0,
−t], [t, −t]] is calculated directly, which satisfies the quadratic equation M 2+tM+t2I = 0,
so (AB)3 = t3I; therefore, the image order of AB is always 3 (p ≥5 when t̸ = 0 and M
non-scalar). We also get that the commutator is non-trivial: AB is not proportional to
BA because AB’s upper left corner is 0 and BA’s upper left corner is −t̸ = 0. These two
facts are used to determine that Pt contains elements of order r and order 3, and to rule
out commutative and dihedral cases, respectively.
When r = 1 −t = 1, that is t = −1, then A = [[1, 1], [0, 1]] and B = [[1, 0], [−1, 1]]
are two standard elementary shear matrices, which generate the entire SL2(Fp). When
r ≥7 −t̸ = 1, the eigenvalues of A are 1 and −t, and the eigenvalues of B are also 1
and −t, so the orders of both in PGL2 are equal to the order r of the eigenvalue ratio of
−t. A systematic discussion of the three-strand braid group, Burau representation and
its non-fidelity and linearity can be found in [3][4][5][6][7][8][11]; this article only studies
the image group structure of the three-strand braid reduced Burau representation on a
finite prime field, and does not involve high strand number representation.
2.3
Exchange self-dual fusion table
Fixed integer rank r ≥2, label set I = {0, 1, . . . , r −1}, where 0 is a unitary element.
A label fusion table is a function N : I × I × I →{0, 1}, which satisfies four axioms:
unitary axioms N k
0j = δjk and N k
i0 = δik and N 0
ij = δij; commutativity N k
ij = N k
ji; Self-dual
symmetry N k
ij = N i
jk = N j
ki; Integer associativity Pr−1
m=0 N m
ij N l
mk = Pr−1
m=0 N m
jk N l
im holds
for all i,j,k,l. A label table that satisfies the four axioms is called a legal table. The free
coordinate set is Cr = {{i, j, k} : 1 ≤i ≤j ≤k ≤r −1}, and the base is C(r + 1, 3); the
value of each free coordinate is 0 or 1. Two legal tables N and N ′ are called isomorphisms,
if there is a 0-preserving permutation σ ∈Sr−1 such that N k
ij = N ′σ(k)
σ(i)σ(j) is true for all
i,j,k. The automorphism group Aut(N) of the table N is the group composed of all σ
that satisfy the above formula; when | Aut(N)| = 1, N is called a rigid label table.
For the legal table N, define the total weight W(N) = P
1≤i≤j≤k≤r−1 N k
ij, which is the
number of non-zero free coordinates. For the coordinate subset D ⊆Cr, if the mapping
N 7→N|D is injective on all legal tables, then D is called a determinate set; if the mapping
N 7→(N|D, W(N)) is injective on all legal tables, then D is called W−a determinate set.
Note that ”confirm” here means to separate any two tables at the same time from the
entire set of legal tables, rather than restoring coordinates to only a certain table. The
number of free coordinates for rank 4 is C(5, 3) = 10, and the number of free coordinates
for rank 5 is C(6, 3) = 20; all thresholds below are counted within this finite coordinate
universe.
SU(2)k The fusion table is a special type of legal table. The label set is {0, 1, . . . , k},
the rank is k + 1, and the structural constant N m
jl = 1 if and only if |j −l| ≤m ≤
min(j + l, 2k −j −l) and j + l + m is an even number. Its legality can be directly
checked by the Clebsch −Gordan rule. For the background of fusion rules, modular
tensor categories and conformal field theory, see [9][10][12]; the structural notations of
6
finite small groups A4, S4, A5 are used according to the general convention of [13]. Note
that the multiplicative matrix (Nj)l,m = N m
jl , then Nj is an irreducible non-negative
integer matrix, and its Perron−Frobenius eigenvalue is dj = sin((j +1)θ)/ sinθ, where
θ = π/ (k + 2). This is the source of the spectral invariants of the rigid family proof of
Section 5.
2.4
Two basic observations
The first observation concerns the diagonal element magnitude. Fixed S ∈Ωn(q) and
a certain row i, from (S2)ii = 1 we get S2
ii + P
j̸=i S2
ij = 1. Therefore once all non-
diagonal coordinates are fixed, the square of each diagonal element Sii is determined,
and when non-zero it can only take on two values ±ci, where ci is the fixed square root.
Furthermore, for any i̸ = j, from (S2)ij = 0 we get Sij(Sii + Sjj) + P
k̸=i,j SikSkj = 0.
This equation couples the sign choices of different diagonal elements and is the algebraic
starting point for the criterion in Section 3.
The second observation concerns the spectral rigidity of fusion tables.
If σ is an
automorphism of the legal table N, then σ conjugates the multiplicative matrix Nj to
Nσ(j), thus preserving all eigenvalues of each Nj, especially the Perron eigenvalues dj.
Therefore σ can only move between labels with the same Perron dimension. For SU(2)k,
dj = dk−j and these values are all repeating classes of Perron dimensions: d0 = dk = 1
is the only multiplicity binary value, and every other dj (1 ≤j ≤k −1) is the same as
dk−j Pairs are equal, and the middle label is individually fixed for even k. This spectral
constraint compresses the automorphism of SU(2)k to at most 2⌊(k−1)/2⌋candidates, and
then the trace of the fusion matrix can be used to exclude all non-trivial candidates.
3
Mixed observations of symmetric orthogonal matrices
This section fixes the odd prime power q and the dimension n ≥2, and studies the
observation (T, w), where T is the upper triangular coordinate subset, Lw(S) = P wi Sii
is the diagonal linear functional. The core question is: when certain diagonal coordinates
are omitted, can a linear functional supplement the coordinate information; under which
weights does it supplement, and under which weights does it inevitably fail. Section 3.1
proves the general obstacle of missing non-diagonal coordinates; Section 3.2 gives neces-
sary and sufficient criteria for missing at most two diagonal coordinates; Section 3.3 closes
the complete classification of traces (all weights are one) with the minimum definite set
count; Section 3.4 gives a family of multi-component amplitude cancellation counterex-
amples, showing that the general sign criterion fails when three diagonal coordinates are
missed; Section 3.5 summarizes the finite enumeration readings.
7
Off-diagonal co-
ordinate omitted
Diagonal set of size ≤2
Trace functional
Never injective
Signed subset-
sum criterion
n+1 minimal sets
Theorem 3.1
Theorem 3.2
Theorem 3.3
Figure I.2. Three boundary regimes for symmetric orthogonal matrices, with the theorem that
controls each regime.
3.1
Missing non-diagonal coordinates −trace obstacle
Theorem 3.1 (Omitting non-diagonal coordinate obstacles) Let q be an odd prime
power, n ≥2. If T ⊂En misses at least one off-diagonal coordinate (i, j) (i < j), then for
any weight w ∈Fqn, the observation (T, Lw) cannot be injective on Ωn(q). Therefore any
definite pair with both arbitrary diagonal linear functionals must contain all off-diagonal
coordinates.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. Fixed missing off-diagonal coordinates (i, j), i < j. Take two 2×2 blocks R+ = [[0,
1], [1, 0]] and R−= [[0, −1], [−1, 0]] on the (i, j) coordinate plane, and take the unit blocks
for the remaining coordinates. Let S be the block diagonal matrix diag(Ii−1, R+, In−i−1)
obtained after exchanging coordinates, and S′ be the corresponding matrix that replaces
R+ with R−. Because q is an odd prime power, 1̸ = −1, so R+̸ = R−; directly calculate
R2
+ = R2
−= I2, and both are symmetrical. So S, S′ ∈Ωn(q). The two only differ in the
coordinates (i, j) and (j, i), while the diagonal coordinates are exactly the same (block
diagonal elements all 0 or 1), and the rest of the off-diagonal coordinates are exactly
the same. Since T omits (i, j), there is S|T = S′|T; the same diagonal coordinates also
give Lw(S) = Lw(S′). Therefore, the observation mapping is not injective. Certification
completed.
The strength of this barrier needs to be stated. It does not depend on the size of
q, nor on whether the weight w is zero; even if one is allowed to expose any number
of other diagonal linear functionals, as long as one off-diagonal coordinate is missing,
the flip will still pass through all observations simultaneously. Therefore, all positive
results after Section 3.2 are based on the premise that ”all non-diagonal coordinates are
disclosed”; without this premise, any scheme relying only on diagonal linear functionals
cannot uniquely determine Ωn(q). At the same time, the flipping block construction relies
8
on 1̸ = −1. When feature 2 is R+ = R−, the construction fails. Therefore, the entire
article limits q to odd prime powers.
3.2
Omission of necessary and sufficient criteria for at most two diagonal
coordinates
Theorem 3.2 (Mixture criterion within two diagonal coordinates) Let q be an
odd prime power, n ≥2.
Let T contain all off-diagonal coordinates, leaving out the
diagonal set K ⊆{1, . . . , n}, and |K| ≤2. For weights w ∈Fqn, an observation (T, Lw)
is injective on Ωn(q) if and only if signed subsets and maps ε 7→P
i∈K wi εi(ε ∈{±1}K)
takes 2|K| different values in Fq. Explicitly: |K| = 0 is always true; |K| = 1, K = {i}
if and only if wi̸ = 0; |K| = 2, K = {i, j} if and only if wi, wj are both non-zero and
wi̸ = wj, wi̸ = −wj.
[Proved]
What the label preserves. The two-way equivalence described in ”Mixed Criterion Within
Two Diagonal Coordinates”: both directions are established on the given class, and
removing either direction only leaves one-sided implication. How it is misread. Use one
of the directions alone as a sufficient condition.
Proof. Note that T has given all non-diagonal coordinates, and suppose S, S′ ∈Ωn(q)
satisfies S|T = S′|T and Lw(S) = Lw(S′). Let D = S′ −S. Because T contains all non-
diagonal coordinates, D can only have non-zero diagonal elements on K; note dr = Drr,
and the rest are 0. From S′2 = I and S2 = I, we get SD + DS + D2 = 0. Taking (i, j)
and i̸ = j, we get the equation Sij(di + dj) = 0; taking the diagonal position i, we get the
equation 2Siidi + d2
i = 0. The following is discussed in |K|.
Case |K| = 0. At this time D = 0, it is natural injective.
Case |K| = 1, K = {i}. If di = 0 then D = 0. Let di̸ = 0. For every j̸ = i, the equation
Sijdi + Sij · 0 = Sijdi = 0 gives Sij = 0; that is, the ith row of S is all zero except for the
diagonal element. So from (S2)ii = S2
ii = 1 we get Sii ∈{±1}. The diagonal equation
gives di(2Sii + di) = 0, since di̸ = 0, so di = −2Sii, and thus S′ii = Sii + di = −Sii. So
Lw(S′) −Lw(S) = wi di = −2wiSii. As long as wi̸ = 0, the difference is non-zero, which
is a contradiction; therefore, it is injective. On the contrary, if wi = 0, take the diagonal
matrix S = diag(1, . . . , 1) and the diagonal matrix S′ with the ith diagonal element
changed to −1, both of which are in Ωn(q), in T The same as above (non-diagonal angles
are all zeros, and the other diagonal angles are all ones), and Lw is the same, so it is not
injective.
Case |K| = 2, K = {i, j}. If di = dj = 0 then complete. If there is only one non-zero,
such as dj = 0, di̸ = 0, then the previous situation is completely repeated (in this case
dj = 0, S′jj = Sjj), as long as wi̸ = 0 is eliminated. Let di̸ = 0 and dj̸ = 0 below. From
the non-diagonal equation pair (i, k) (k /∈K), we get Sikdi = 0, so Sik = 0; similarly
Sjk = 0 versus k /∈K. From the diagonal equation, we get Sii = −di/ 2, Sjj = −dj/
2, and S′ii = −Sii, S′jj = −Sjj. In addition, from (S2)ii = 1 and (S2)jj = 1, we have
S2
ii + S2
ij = 1 and S2
jj + S2
ij = 1 respectively, so S2
ii = S2
jj.
9
Second situation. If Sij̸ = 0, then the equation Sij(di + dj) = 0 gives dj = −di. And
from (S2)ij = 0, we get Sij(Sii + Sjj) = 0, so Sjj = −Sii. At this time, the difference
of Lw is wi di + wj dj = di(wi −wj). When wi̸ = wj, the difference is non-zero, which
is a contradiction; if wi = wj, there is a diagonal collision (see the necessity in the next
paragraph), and the criterion fails. If Sij = 0, then S2
ii = S2
jj = 1, denoted as Sii = εi,
Sjj = εj, εi, εj ∈{±1}. At this time, the difference between di = −2εi, dj = −2εj, and
Lw is −2(wiεi + wjεj). In order for the difference to be non-zero for any two different
symbol pairs (εi, εj), exactly four sums wiεi+wjεj must be different; and four values that
are different is equivalent to wi, wj being non-zero and wi̸ = wj, wi̸ = −wj. Therefore
injectivity holds under these conditions.
Necessity is given by the diagonal matrix. If wi = 0, flip the sign of the ith diagonal
element to obtain a collision of two diagonal matrices; if wj = 0 the same applies. If
wi = wj, take the diagonal matrix symbol pair (1, −1) and (−1, 1), the other diagonal
coordinates are uniformly 1, the non-diagonal coordinates of the two are all zero, the other
observed diagonal coordinates are the same, and wi ·1+wj ·(−1) = 0 = wi ·(−1)+wj ·1,
Lw are the same, so they are not injective. If wi = −wj, take the symbol pair (1, 1) and
(−1, −1), and similarly wi + wj = 0 = −wi −wj, which is not injective. This proves the
necessary and sufficient condition. Certification completed.
The ”signed subset and mapping” in the theorem has only four values when |K| = 2,
which can be intuitively viewed as two vertex paths: single-coordinate flipping corre-
sponds to the difference di or dj, and double-coordinate flipping corresponds to the dif-
ference di +dj; the three types of collisions are represented by wi = 0, wi = wj, wi = −wj
trigger. By the time |K| = 3, the signed subset sum may have eight distinct values, but
the orthogonal coupling produces an ”effective amplitude” ci, and ci is no longer equal to
1; this is where the counterexample from Section 3.4 comes in. Theorem 3.2 did 74,536
pairs of exhaustive checks on the overall weights of n = 3, q = 11 and seven coordinate
sets missing at most two diagonal coordinates, with 7,601 truth pairs and 0 mismatches.
3.3
Complete classification of trace observations and minimal definite set
Theorem 3.3 (Trace Observation Classification and Minimum Set Counting)
Let q be an odd prime power, n ≥2. Let T include all off-diagonal coordinates, leave out
the diagonal set K ⊆{1, . . . , n}, and take the trace functional Lw(S) = Pn
i=1 Sii (i.e.
w = (1, . . . , 1)). Then (T, Lw) is injective on Ωn(q) if and only if |K| ≤1. Therefore:
first, the maximum number of diagonal omissions that the trace can complement is 1;
second, in the global upper triangular coordinates En, the minimal definite set of the trace
is exactly n coordinate sets obtained by deleting one diagonal coordinate; third, the size
of each minimal definite set is Mn −1 = n(n + 1)/ 2 −1, and there is no smaller trace
definite set.
[Proved]
What the label preserves.
The two-way equivalence described in ”Trace Observation
Classification and Minimum Set Counting”: both directions are established on a given
class, and removing either direction only leaves one-sided implication. How it is misread.
10
Use one of the directions alone as a sufficient condition.
Proof. Obviously when |K| = 0.
When |K| = 1, we get injective by Theorem 3.2
(wi = 1̸ = 0). Now suppose |K| ≥2. If |K| = 2, take two diagonal matrices that only
have non-zero elements on the diagonal coordinates and all other diagonal coordinates
are 1, so that they take 1 and −1 respectively at the ith missing diagonal corner, and −1
and 1 respectively at the jth missing diagonal corner. The non-diagonal coordinates of
the two are all zero, the rest of the observed diagonal coordinates are identical, and the
trace values are all 1 −1 plus the remaining terms, which are exactly the same, so they
are not injective. If |K| ≥3, take any three different coordinates a, b, c in K, let the
first matrix take the sign (1, 1, −1) at these three positions, the second take (1, −1, 1),
and the coordinates in the remaining K take 1; the other diagonal coordinates of the two
are the same, non-diagonal all zeros, and the sum of the signs of the three positions are
all 1, so the total trace is the same. They are all in Ωn(q) and only differ within K, so
the observation is not injective.
Then the trace is deterministic if and only if |K| ≤1. The determined set T must
contain all non-diagonal coordinates (Theorem 3.1), so the minimum possible size is
|En| −1 = n(n + 1)/ 2 −1, which is reached when and only if K is a single point set;
such K has n, corresponding to n coordinate sets. Each such set of coordinates contains
minima: deleting any one of them raises the number of diagonal omissions to 2 or makes
non-diagonal omissions appear, both cases being proven not to be injective. Certification
completed.
Theorem 3.3 explains the phenomenon that the ”trace good number” in a finite enu-
meration is equal to n + 1. For n = 2, 3, 4, q = 3, the number of trace-determined
coordinate sets obtained by machine enumeration are 3, 4, and 5 respectively, which are
exactly 1 + n: one is a trivial set containing all coordinates, and n is a minimal set with
one diagonal coordinate deleted. The cardinalities of the minimal sets are 2, 5, and 9 re-
spectively, which are exactly equal to Mn −1. This consistency is only a check for limited
small examples, and the theorem itself holds for any odd q.
3.4
Multi-component amplitude cancellation counterexample family
The natural extension of Theorem 3.2 is: if all non-diagonal coordinates are public and
K diagonal coordinates are missing, whether it can be uniquely determined by just signing
and mapping ε 7→P
i∈K wi εi on {±1}K. The answer is yes for |K| = 1, 2, but no for
|K| ≥3. The following family of infinite prime numbers gives explicit counterexamples.
Theorem 3.4 (Family of multi-component amplitude cancellation counterex-
amples)
Let p be a prime number such that p ≡1 mod 3 and p > 11. Take n = 3,
q = p, weight w = (1, 4, 6), T are all three non-diagonal coordinates, and K = {1, 2, 3}
are all diagonal coordinates. Take b ∈Fp to satisfy b2 = −3, define S = [[2, b, 0], [b, −2,
0], [0, 0, 1]] and S′ = [[−2, b, 0], [b, 2, 0], [0, 0, −1]] (modulo p understanding). Then
S, S′ ∈Ω3(p), both share all off-diagonal coordinates, Lw(S) = Lw(S′) = 0, and signed
11
and mapped ε 7→ε1 + 4ε2 + 6ε3 in Take 8 different values on {±1}3. Therefore ”symbol
injectivity is sufficient” fails when |K| = 3.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. First, b exists. p ≡1 mod 3 and p is an odd prime number, so p ≡1 mod 6, the
multiplicative group Fp× contains order 3 elements ω, satisfying ω2 + ω + 1 = 0. Taking
b = 2ω + 1, then b2 = 4ω2 + 4ω + 1 = −3 (because ω2 + ω + 1 = 0 gives 4ω2 + 4ω + 4 = 0,
so 4ω2 + 4ω + 1 = −3).
Also p̸ = 3, b are non-zero.
Direct calculation: [[2, b], [b,
−2]]2 = [[4 + b2, 2b −2b], [2b −2b, b2 + 4]] = [[1, 0], [0, 1]];[[−2, b], [b, 2]]2 = [[4 + b2,
−2b + 2b], [−2b + 2b, b2 + 4]] = [[1, 0], [0, 1]]. Adding the third coordinate of 1 and the
square of −1 are both 1, so S2 = S′2 = I3. Both are symmetric, so both are in Ω3(p).
The two off-diagonal coordinates are identical item by item: the upper right corner b
is the same, and the remaining two off-diagonal positions are 0. The diagonal coordinates
are (2, −2, 1) and (−2, 2, −1) respectively. Calculate Lw: Lw(S) = 1·2+4·(−2)+6·1 =
2 −8 + 6 = 0; Lw(S′) = 1 · (−2) + 4 · 2 + 6 · (−1) = −2 + 8 −6 = 0. Therefore, the
observed values are exactly the same.
Finally check the signed sum. The eight values are ±1 ± 4 ± 6, which is expanded to
obtain the set {11, 9, 3, −1, 1, −3, −9, −11} = {±1, ±3, ±9, ±11}. The difference between
any two values belongs to the set {2, 4, 6, 8, 10, 12, 14, 18, 20, 22}. None of these differences
are divisible by any prime number greater than 11: their prime factors can only come
from 2, 3, 5, 7, 11, and 13, 17, and 19, although less than 22, do not divide any of them
(one by one, we can see that 22 is only divisible by 11, 20 is only divisible by 2, 5, 18 is
only divisible by 2, 3, 14 is only divisible by 2, 7, and 12 is only divisible by 2, 3 divisible).
Therefore, the eight values are different in Fp. The counterexample is established and
the proof is complete.
The mechanism of this counterexample deserves its own explanation. In the proof of
Theorem 3.2, when |K| = 2 and the two diagonal coordinates are flipped simultaneously
and Sij̸ = 0, the orthogonal equation forces the amplitudes of the two diagonal elements
to be equal, so the effective amplitude is decomposed into a common scalar multiplied
by the weight; when |K| = 3, the orthogonal coupling on different rows can give different
amplitudes 2, 2, 1, weight (1, 4, 6) recombines with these magnitudes so that the weighted
sum of both symbol vectors is zero at the same time. In other words, the symbols and
mappings only see the weights, not the amplitudes induced by the off-diagonal parts;
when the three diagonal coordinates are omitted, the amplitudes themselves become
variable ”hidden weights”, creating offsets. This mechanism is structural and does not
rely on accidental congruence for large q; it directly illustrates that the precise criterion
for general |K| ≥3 must also record feasible amplitude profiles, and cannot only check
the injectivity of the weights on {±1}K.
12
The machine inspection verified the construction one by one for 14 prime numbers
with p ≡1 mod 3 and 13 ≤p ≤139: there is b2 = −3 on each prime number, the
two matrices are orthogonal and share non-diagonal coordinates, Lw is both 0, and the
sign and mapping are injective. The readings are listed in Table 3.4. This family does
not cover all prime numbers of p ≡2 mod 3; whether there are counterexamples of the
same type on those prime numbers, or there is a unified criterion that depends on |K|,
it belongs to the still open boundary. This article only states the universal proposition
of the family of 14 prime numbers that have been proved.
3.5
Limited enumeration readings
To avoid exaggerating the persuasiveness of a limited small example beyond its actual
scope, Table 3.1 lists the enumeration readings for the determination of all coordinate
subsets T and all weights w on Ωn(q). The total number of (T, w) pairs is 115,288, the
number of true deterministic pairs is 2,903, and the number of termwise mismatches
for the two independent implementations is 0. Table 3.2 gives the minimal definite set
of trace observations. Table 3.3 gives the results of the prime number family check of
Theorem 3.4. All readings are from integer enumerations, no random numbers or floating
point approximations are used.
Table 3.1. Complete enumeration of all (T, w) deterministic pairs on Ωn(q)
n
q
Ωn(q)
En
(T, w) total
Determine the logarithm
mismatch
2
3
6
3
72
21
0
2
5
6
3
200
73
0
2
7
10
3
392
157
0
3
3
20
6
1,728
81
0
3
5
52
6
8,000
545
0
3
7
100
6
21,952
1,729
0
4
3
140
10
82,944
297
0
total
−
−
−
115,288
2,903
0
Note: The sizes of ω of n = 2, 3, and 4 in Table 3.1 are consistent with the second-
order, third-order, and fourth-order symmetric orthogonal matrix counting formulas re-
spectively; En is the total number of upper triangular coordinates Mn. The mismatch
column counts the number of inconsistencies between the ”predicted value of the old cri-
terion” and the ”true value of the current set enumeration”, all of which are 0. It should
be emphasized that the old criterion is consistent with the truth value in the range of
small prime numbers of q ≤7, and it cannot be deduced that it is true in any q; the
p ≥13 counterexample of Theorem 3.4 is the negation of ”extrapolation of general q from
small q enumerations”.
13
Table 3.2. The definite coordinate set and the minimum definite set of trace observation
(q = 3)
n
En
Trace determines the number of coordinate
sets
Minimum number of
sets
minimal set
size
2
3
3
2
2
3
6
4
3
5
4
10
5
4
9
Table 3.3. Exhaustive check of Theorem 3.2 in n = 3, q = 11
Check items
Reading
Ω3(11)
244
The number of coordinate sets of the missing set |K| ≤2
7
Total weight
113 = 1, 331
(T, w) total logarithm
74,536
The logarithm of the criterion prediction being true
7,601
Mismatch between predictions and true certainty
0
Table 3.4. Summary of machine inspection of the family of counterexamples
on 14 prime numbers
The following is a one-by-one comparison: ”Check items, readings, instructions.”
Prime number range; 13 ≤p ≤139, p ≡1 mod 3; a total of 14 prime numbers
b2 = −3 has solution; 14/14; explicit b = 2ω + 1
The two matrices are orthogonal; 14/14; S2 = S′2 = I3
Off-diagonal coordinates are the same; 14/14; coordinate-by-coordinate equal
Lw are both 0; 14/14; w = (1, 4, 6)
Sign and injectivity; 14/14; 8 values differ from each other
3.6
Collision mechanism, matrix witness and weighted trace interface
The necessity part of Theorem 3.2 gives three types of collisions using diagonal matrices,
but these collisions only illustrate ”non-injective” and do not show how non-diagonal
coupling participates in collisions. Writing out the off-diagonal coupling gives a clearer
picture of the |K| = 2 criterion. Assume K = {i, j}, and the other coordinates have
been observed by T. If you only care about the two missing diagonal coordinates, you can
localize the problem to a second-order block spanned by two coordinates i and j; the non-
diagonal coupling of the external coordinates enters through the row equations S2
ii+S2
ij = 1
and S2
jj + S2
ij = 1, forcing the amplitudes of the two diagonal elements to be equal to the
square relationship. Table 3.5 lists the four types of collision mechanisms side by side.
14
Table 3.5. Collision mechanism when two diagonal coordinates are missing
Weight con-
dition
Collision
matrix type
Diagonal −non-diagonal relationship
Observation
difference
wi = 0
Diagonal
Flip εi, Sij = 0
Lw unchanged
wi = wj
Diagonal or
reflective
The diagonal type takes (1, −1)/ (−1, 1); the reflective type takes
dj = −di
Lw unchanged
wi = −wj
Diagonal
Take (1, 1)/ (−1, −1)
Lw unchanged
wi, wj is non-
zero and wi̸ =
±wj
No collision
The four diagonal symbols are different from each other; the
reflection type difference di(wi −wj)̸ = 0
Cannot be 0
Reflective witnesses can be written as explicit second-order blocks. Take any a, b ∈Fq
that satisfies a2 + b2 = 1 and b̸ = 0, let the (i, j) block of S be [[a, b], [b, −a]], and the
remaining coordinates are unit blocks; let S′ The (i, j) block is [[−a, b], [b, a]] and the
rest is the same. Both blocks are symmetrical, and the square is I2, so S, S′ ∈Ωn(q);
they share all non-diagonal coordinates, and the diagonal elements are (a, −a) and (−a, a)
respectively. The observation difference is wi(−a)+wj(a)−(wi a+wj(−a)) = 2a(wj−wi).
When wi = wj and a̸ = 0 the time difference is 0, this gives a diagonal-independent
collision. This testimony shows that the failure of wi = wj is not an accident of the
diagonal subgroup, but a real symmetry of the reflective block. In turn, the observed
difference of the reflective type is non-zero when wi̸ = wj, consistent with the sufficiency
of Theorem 3.2.
The interface with the weighted trace fiber can be expressed as follows. A series of
existing works correspond to the weighted trace fiber P wi Sii = c on the diagonal sub-
group to the subset sum: if S is restricted to a diagonal matrix diag(ε1, . . . , εn), then
each ε ∈{±1}n gives a matrix, and the equation is P wi εi = c. The ”symbols and
mappings are injective on K” in Theorem 3.2 of this article requires that this subset
and equation have at most one solution within K; but Ωn(q) also contains non-diagonal
blocks. Non-diagonal blocks can make the diagonal amplitude no longer 1, so the same
weight w induces different effective amplitudes ci on different blocks, resulting in addi-
tional collisions. The amplitude of (2, 2, 1) of Theorem 3.4 is the smallest instance. This
interface also explains why the criterion only relies on weights when |K| ≤2: when two
non-zero amplitudes appear at the same time, the second-order orthogonal equation forces
the squares of the two amplitudes to be equal, so the effective amplitudes only differ by
one public scalar; starting from |K| = 3, different coordinates can have different public
scalars, and the weight criterion must be upgraded to an amplitude-weighted criterion.
Finally, a small example that can be checked manually is given. Take n = 3, q = 11,
K = {2, 3} (numbered with a base), and the weight w = (0, 1, 2). At this time, w2 = 1,
w3 = 2 are non-zero and neither equal nor opposite (1̸ = ±2 mod 11). Theorem 3.2
predicts that (T, Lw) is injective.
If you only look at the diagonal matrix, the four
symbols and ±1 ± 2 give four different values of {3, 10, 1, 8}; if you take the reflective
block, the difference is 2a(wj −wi) = 2a̸ = 0; if you take another reflective witness, the
difference is 2a(wj + wi) = 6a̸ = 0, because a̸ = 0 is still non-zero. On the contrary,
if the weight is changed to w = (0, 1, 1), then the diagonal type (1, −1) and (−1, 1)
give the same sum 0 at coordinates 2 and 3, and the reflective type also gives the same
observation, and the injector fails. This example illustrates that the boundaries of the
15
criteria are verifiable item by item and do not rely on computer enumeration.
3.7
Boundaries and misunderstandings
First, the necessity and sufficiency of Theorem 3.2 only holds true when |K| ≤2; it
cannot be expanded to ”symbol injectivity is sufficient for any omitted number”. Theorem
3.4 gives an explicit negation, and the counterexample occurs in the smallest dimension
n = 3 and the smallest missing number |K| = 3. Second, the minimum set count of
Theorem 3.3 is relative to the fixed observation form of ”coordinate subset plus trace”;
if the trace is allowed to be replaced by other global quantities, or two linear functionals
are allowed to be disclosed at the same time, the minimum set size will decrease. Third,
Theorem 3.1 only shows that any single diagonal linear functional is invalid when off-
diagonal coordinates are omitted, but does not mean that any multiple linear functionals
are invalid; if all diagonal coordinates are disclosed, of course the diagonal part can still be
recovered, but the non-diagonal part may still have multiple solutions. Fourth, the finite
reading only covers the complete enumeration of q ≤7 and n ≤4 and the counterexample
check of p ≤139, and does not constitute a computational proof for larger parameters.
These boundaries continue to unfold in Section 6.
4
General parameters of three-strand braid Burau image
This section fixes the odd prime number p and the parameter t ∈Fp×, denoted as
r = ordp(−t). The reduction of three-strand braid Burau means sending two standard
generators to A = [[−t, 1], [0, 1]] and B = [[1, 0], [t, −t]], denoted by Gt = ⟨A,
B⟩≤GL2(Fp), Pt = π(Gt) ≤PGL2(Fp). Section 4.1 proves that r ≥7 time-cast images
have only two types: PSL2 and PGL2; Section 4.2 gives the determinant description,
image order and determinant fiber of the holoimage; Section 4.3 gives the scalar kernel
size; Section 4.4 completes r ≤Sixminor −orderexceptionsto6.
Let us first note three algebraic facts that hold for all r and do not rely on large group
classification. Fact 1: det A = det B = −t, so the determinant of any word is equal to
(−t)m, m is the word length; then det(Gt) = ⟨−t⟩, its order is r. Fact 2: Let C = AB,
then C = [[0, −t], [t, −t]], satisfying C2 + tC + t2I = 0; then C3 = t3I, so the order of
π(C) is 3 (p ≥5 and C is non-scalar). Fact 3: From the braid relations ABA = BAB
and C = AB, there are C A = A−1 C2 in PGL2, so A C A = C2 = C−1 (because
the projective order of C is 3), that is, (π(A)π(C))2 = 1. Equivalently, the projective
image Pt is a quotient of the triangular group ∆(2, 3, r) = ⟨s, u | s2 = u3 = (su)r = 1⟩:
take u = π(C)−1 (order 3), s = π(AC) (by A C A = C−1 gets (AC)2 = 1); then s
u = π(AC)π(C)−1 = π(A), and the order of π(A) = s u is r. In fact, consider Pt as
generated by a = π(A) and c = π(AB), with the relation ar = c3 = (ac)2 = 1. This
observation uniformly explains all the finite small exceptions of r ≤5, and also shows
that when r ≥7 the triangular group becomes a hyperbolic infinite group and must be
classified with the help of finite field subgroups.
16
4.1
Two classifications of radiographic images
Theorem 4.1 (General parametric image bisection) Let p be an odd prime number,
t ∈Fp×, r = ordp(−t) ≥7. Then Pt = π(Gt) must be PSL2(Fp) or PGL2(Fp), and: if
χp(−t) = 1, then Pt = PSL2(Fp); if χp(−t) = −1, then Pt = PGL2(Fp).
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. From facts two and three, Pt contains elements of order r π(A) (because when
r ≥7 −t̸ = 1, the two eigenvalues of A are 1 and −t, the projective order is eigenvalue
than the order r of −t), and contains elements of order 3 π(AB), and π(A) and π(AB)
are not commutated (equivalent to A and B are not commutated: AB and BA are not
proportional, the upper left corner of the former is 0, and the upper left corner of the
latter is −t̸ = 0). Therefore Pt is non-commutative, non-cyclic, contains elements of order
r and order 3.
Quoting Dickson’s classification of subgroups of PGL2(Fp): Any subgroup of PGL2(Fp)
must belong to one of the following types: Elementary Abelian of order p p−group
and its conjugate; Borel subgroup (order p(p −1)); Dihedral group; A4, S4, A5;
PSL2(Fp);PGL2(Fp); or from a true subdomain Subgroups of type PSL2(p0), PGL2(p0).
Because p is a prime number, Fp has no proper subfield, and the last one does not exist.
The first six categories are eliminated one by one below.
First, Pt is not a p−group. Pt contains elements of order r, and r divides p −1,
so gcd(r, p) = 1; if Pt is a p−group, then all its element orders are powers of p, which
is inconsistent with elements containing order r ≥7. Second, Pt does not fall into the
Borel subgroup. If it falls on Borel, then A and B have a common fixed point on the
projective straight line, that is, the two matrices have a common characteristic line. The
two characteristic lines of A are L1 = span(1, 0) (eigenvalue −t) and L2 = span(1, t + 1)
(eigenvalue 1); the two characteristic lines of B are M1 = span(0, 1) (eigenvalue −t) and
M2 = span(t + 1, t) (eigenvalue 1). Pair-by-pair inspection: L1 and M1, M2 cannot be
equal (one is the coordinate axis, and the other is the line where x is non-zero or y is
non-zero); L2 and M1 cannot be equal (x coordinate is non-zero versus zero); the only
possibility is L2 = M2, that is, (1, t+1) is proportional to (t+1, t), which is equivalent to
(t + 1)2 = t, that is, t2 + t + 1 = 0. This equation gives t3 = 1 and t̸ = 1, so (−t)3 = −1,
so (−t)6 = 1, r divides 6, which is inconsistent with r ≥7.
Third, Pt is not a dihedral group. The dihedral group is generated by a cyclic normal
subgroup ⟨ρ⟩and a reflection of order 2. All elements not in ⟨ρ⟩are elements of order
2. If r is an odd number, the element of order r must fall in ⟨ρ⟩; if r is an even number
and greater than 2, the element of order r cannot be an order 2 reflection, so it still
falls in ⟨ρ⟩.
In short π(A) ∈⟨ρ⟩.
In the same way, the order of π(AB) is 3 (odd
number) and also falls in ⟨ρ⟩. So π(A) and π(AB) are both in the commutative group
17
⟨ρ⟩, and they are commutative; but the equality of π(A)π(AB) = π(A)π(A)π(B) and
π(AB)π(A) = π(A)π(B)π(A) will lead to π(A)π(B) = π(B)π(A), a non-commutative
contradiction with fact three. Fourth, Pt cannot be isomorphic to A4, S4, A5: the element
orders of these three groups do not exceed 3, 4, and 5 respectively, while Pt contains
elements of order r ≥7. The first six categories are all excluded.
So only Pt = PSL2(Fp) or PGL2(Fp) are left.
The two are distinguished by the
quadratic characteristic of the determinant. If χp(−t) = 1, then −t is a square, so the en-
tire cyclic group ⟨−t⟩is a square; each word determinant is (−t)m which is still a square,
so the projection image of any matrix falls in PSL2(Fp), that is Pt ⊂PSL2. Combining the
two options, we get Pt = PSL2(Fp). If χp(−t) = −1, then the determinant −t of A is non-
square, and the projection of A is not in PSL2 (PGL2/ PSL2 ∼= ThehomomorphismofC2
is exactly the quadratic characteristic of the second-order determinant), so Pt is not
included in PSL2; choosing one of the two gives Pt = PGL2(Fp). Certification completed.
Theorem 4.1
compresses the judgment of infinitely many parameters (p, t) into one
Legendre symbol calculation. It needs to be emphasized that r ≥7 is the essential lower
bound: when r = 3, 4, and 5, the same triangular group quotient gives A4, S4, A5
respectively, and they do not fall within PSL2/ PGL2 Outside the binary classification, it
is an independent type outside the small-order infinite family; r = 6 When the triangle
group is the Euclidean group, the image falls in Borel; r = 2 gives S3; r = 1 gives SL2.
Section 4.4 will deal with each of these.
4.2
Determinant characterization, image order and fiber of hologram
Theorem 4.2 (Holographic determinant fiber and order closure)
Let p be an
odd prime number, t ∈Fp×, r = ordp(−t) ≥7. Note D = ⟨−t⟩≤Fp×. Then: first,
Gt = {M ∈GL2(Fp) : det M ∈D}; second, exchange subgroup Gt′ = SL2(Fp); Third,
|Gt| = p(p2 −1)r; Fourth, for each d ∈D, the cardinality of the determinant fiber
{M ∈Gt : det M = d} is equal to |SL2(Fp)| = p(p2 −1).
[Proved]
What the label preserves. An exact count or structural description of a finite object: the
numerical value is determined by explicit parameters and does not carry an assertion of
computational difficulty. How it is misread. Read counting formulas as proofs of difficulty,
or asymptotic conditions as numerical approximations for small parameters.
Proof. According to Theorem 4.1, π(Gt) = Pt is PSL2 or PGL2, and the commutative
subgroup of both is PSL2(Fp). Therefore π(Gt′) = Pt′ = PSL2(Fp). Since Gt′ ≤Gt and
the determinant of each commutator is 1, therefore Gt′ ≤SL2(Fp). Let K = Gt′ ∩Z(Gt′),
where Z is denoted as the overall scalar matrix. When the scalar λI belongs to Gt′, its
determinant is λ2 = 1, so λ = ±1; therefore K ⊆{I, −I}, |K| ≤2.
If K is trivial, then Gt′ ∼= PSL2(Fp), with order p(p2 −1)/ 2, is an exponential 2
subgroup of SL2(Fp). The index 2 subgroup is normal in SL2 and the quotient group is
C2, so SL2 has a non-trivial Abelian quotient; but when p ≥11 SL2(Fp) is a perfect group
18
(by the elementary shear matrix commutator generated and available), a contradiction.
Therefore K = {I, −I}, |K| = 2, thus |Gt′| = 2 · |PSL2(Fp)| = p(p2 −1) = |SL2(Fp)|.
And Gt′ ≤SL2, so Gt′ = SL2(Fp).
Determine Gt below. det(Gt) = ⟨−t⟩= D, because the determinants of A and B are
both −t. So |Gt| = |ker(det |Gt)| · |D| = |SL2(Fp)| · r = p(p2 −1)r: Here ker(det |Gt) =
Gt ∩SL2 contains Gt′ = SL2, and itself is included in SL2, so it is exactly SL2. It can be
seen that Gt contains SL2, and the det image is exactly D. Any M ∈GL2(Fp) satisfies
det M ∈D; because det is like D, there exists g ∈Gt such that det g = det M; then
M g−1 ∈SL2 = Gt′ ⊂Gt, so M ∈Gt. In turn the determinant of every element in Gt
is obviously in D, so Gt = {M : det M ∈D}. Finally, for any d ∈D, take any g ∈Gt
such that det g = d, then the fiber det−1(d) ∩Gt = g · SL2, its cardinality is equal to
|SL2| = p(p2 −1). Certification completed.
This theorem completes the membership determination of Gt into the membership
determination of the multiplicative subgroup: M ∈Gt if and only if det M ∈⟨−t⟩. It
also shows that the size of Gt only depends on r and p, and does not depend on the
specific position of −t in the cyclic group; as long as the order of different parameters
is the same, the holographic order and determinant fiber are the same.
What really
differentiates the two categories is the size of the scalar core, see the next section.
4.3
Scalar core size
Theorem 4.3 (Scalar kernel size bisection) Let p be an odd prime number, t ∈Fp×,
r = ordp(−t) ≥7. Note Zt = {λI : λ ∈Fp×, λI ∈Gt}. Then: if χp(−t) = 1, |Zt| = 2r;
if χp(−t) = −1, |Zt| = r.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. By Theorem 4.2, λI ∈Gt if and only if det(λI) = λ2 ∈D = ⟨−t⟩. Therefore Zt
corresponds one-to-one with the set {λ ∈Fp× : λ2 ∈D}. The square map Fp× →(Fp×)2
is a two-to-one complete homomorphism with core {±1}, like an exponential 2 subgroup
composed of all squares.
If χp(−t) = 1, then the generator −t itself is a square, so the entire D is included in
the square subgroup; D has r elements, and each d ∈D has exactly two square roots,
so |Zt| = 2r. If χp(−t) = −1, then D is not included in the square subgroup, and the
order r of −t must be even (the order of non-square elements in the cyclic group contains
a factor of 2). When the square map is restricted to D, D∩square is an exponential 2
subgroup of D with r/2 elements; only these elements have square roots, each of which
still has two square roots, while non-square elements in D have no square roots. Therefore
|Zt| = 2 · (r/2) = r. Certification completed.
19
Combining Theorem 4.2 with Theorem 4.3, we get |Gt|/ |Zt| = |Pt|: in χ = 1 Case,
|Gt|/ |Zt| = p(p2 −1)r/ (2r) = p(p2 −1)/ 2 = |PSL2|; in χ = −1 Situation, |Gt|/
|Zt| = p(p2 −1)r/ r = p(p2 −1) = |PGL2|. This is fully consistent with Theorem 4.1 and
also gives the reason why the core size cannot shrink further. In particular, the scalar
kernel differs by a factor of two in the two types of parameters, and any construction that
treats the scalar center as a secret period must first compute χp(−t).
4.4
A complete classification of the six small-order exceptions
Theorem 4.4 (Classification of small-order exceptions)
Let p be an odd prime
number, t ∈Fp×, r = ordp(−t) ∈{1, 2, 3, 4, 5, 6}.
Then Gt, Pt and the scalar core
are as shown in Table 4.1 below: when r = 1 Gt = SL2(Fp),|Gt| = p(p2 −1),Pt =
mathrmPSL2(Fp),|Pt| = p(p2 −1)/ 2, scalar kernel {±I}; r = 2 When |Gt| = |Pt| = 6,
Pt ∼= S3, the scalar core is trivial; r = 3 When |Gt| = 24, |Pt| = 12, Pt ∼= A4, the scalar
core {±I}; r = 4 when |Gt| = 96, |Pt| = 24, Pt ∼= S4, scalar core size 4; r = 5 when
|Gt| = 600, |Pt| = 60, Pt ∼= A5, the scalar kernel size is 10; when r = 6 |Gt| = |Pt| = 6p,
Pt ∼= Cp ⋊C6, the scalar kernel is trivial.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Table 4.1. Group order, projective type and scalar kernel for six small-order exceptions
r
|Gt|
|Pt|
Pt
scalar core
1
p(p2 −1)
p(p2 −1)/ 2
PSL2(Fp)
2
2
6
6
S3
1
3
24
12
A4
2
4
96
24
S4
4
5
600
60
A5
10
6
6p
6p
Cp ⋊C6
1
Proof. Case r = 1: −t = 1, that is t = −1.
At this time, A = [[1, 1], [0, 1]] and
B = [[1, 0], [−1, 1]] are two standard elementary shear matrices, generating SL2(Fp). So
|Gt| = p(p2 −1), the projection image is PSL2(Fp), and the scalar kernel {±I}.
Case r = 2: The order of −t is 2, so −t = −1, t = 1. At this time A = [[−1, 1], [0,
1]], B = [[1, 0], [1, −1]], directly calculate A2 = B2 = I, and the order of AB = [[0, −1],
[1, −1]] is 3. What is generated by A and B is the dihedral quotient, and A and B are
different, and the product order is 3, so the group is S3, order 6. The image order is still
6 and the scalar kernel is trivial.
Case r = 3: According to fact three, Pt is the quotient of the triangular group
∆(2, 3, 3) ∼= A4.
Pt contains order 3 elements and is non-commutative.
The normal
20
subgroups of A4 are only 1, V4, A4, and the corresponding quotients are A4, C3, and 1;
non-commutative excludes the latter two, so Pt ∼= A4,|Pt| = 12. Calculate |Gt| below.
Let H = Gt ∩SL2(Fp). Because det A = −t has order 3, any determinant is (−t)m,
det = 1 if and only if m ≡0 mod3. In Pt = A4, take the quotient A4/ V4 ∼= C3. The
projective images of A and B are both of order 3, so they are non-trivial in the quotient
C3; and the image of AB is of order 3, which is non-trivial. If the classes of A and B in
C3 are opposite elements of each other, then the class of AB is 0, which is inconsistent
with the AB projective order 3; therefore, they have the same class c in C3. The class of
any word with length m in C3 is mc; det = 1 gives m ≡0 mod3, so its class is 0, and the
image falls in V4. Therefore the image of H is contained in V4. On the other hand, the
image of Gt′ is Pt′ = V4, and Gt′ ≤H, so the image of H contains V4. Then the image of
H is exactly V4. Kernel H ∩{scalar} = H ∩{±I} = {±I} (because the scalar of det1 is
only ±I), so |H| = 2 · 4 = 8. And det(Gt) = ⟨−t⟩is of order 3, so |Gt| = |H| · 3 = 24.
Scalar core size 24/12 = 2.
Case r = 4: Also by fact three, Pt is the quotient of the triangular group ∆(2, 3, 4) ∼=
S4. Specifically, let a = π(A), c = π(AB); a has order 4 (−t has order 4), c has order 3,
and (ac)2 = 1. The order of the triangular group (2, 3, 4) is 24, so |Pt| ≤24. Pt contains
elements of order 4 and order 3, while the true quotients of S4 are only S3, C2, and 1,
which cannot contain elements of order 4 and order 3 at the same time, so Pt ∼= S4,
|Pt| = 24. Look again at H = Gt ∩SL2. The projection images of A and B are all
order 4 elements in S4, and the order 4 elements of S4 are all 4−cycles, so they are odd
permutations. For any word of length m, the symbol of its projective permutation is
(−1)m. If the determinant is 1, then (−t)m = 1, because −t is of order 4, we get m ≡0
mod4, especially m is an even number, and the sign is +1. Therefore, the image of H
falls in A4. And the image of Gt′ is S′
4 = A4, and Gt′ ≤H, so the image of H includes
A4; then it is exactly A4. The core is still {±I}, |H| = 2 · 12 = 24. Since the det image
is of order 4, |Gt| = 24 · 4 = 96, the scalar kernel size 96/24 = 4.
Case r = 5: According to fact three, Pt is the quotient of the triangular group
∆(2, 3, 5) ∼= A5. ∆(2, 3, 5) is a simple group A5, of order 60; its quotient is only A5
and 1. Pt is non-trivial, so Pt ∼= A5, |Pt| = 60. Because the order of −t is 5 (odd),
the cyclic group ⟨−t⟩is included in the square subgroup, so Pt ⊂PSL2. Let Gt′ be a
commutative subgroup, then π(Gt′) = Pt′ = A5, and Gt′ ≤SL2. The kernel Gt′ ∩{scalar
} is contained in {±I}. If the kernel is trivial, then Gt′ ∼= A5 is a subgroup of SL2(Fp);
but SL2(Fp) (p odd) has only one order 2 element −I, and A5 contains 15 order 2 ele-
ments, which is a contradiction. Therefore the kernel is {±I}, |Gt′| = 2 · 60 = 120. Let
H = Gt ∩SL2, then H contains Gt′, and its image contains A5 = π(Gt), so the image of
H is exactly A5, the kernel {±I}, |H| = 120. And det image order 5, |Gt| = 120·5 = 600,
scalar core size 600/ 60 = 10.
Case r = 6: −t is an element of order 6, denoted as s = −t, then s3 = −1, s satisfies
s2 −s + 1 = 0. Let t = −s, then t2 + t + 1 = 0. Directly verify that A and B both fix the
straight line L = span(1, t+1) and the eigenvalues are 1:A(1, t+1) = (−t+t+1, t+1) =
(1, t + 1);B(1, t + 1) = (1, t −t(t + 1)) = (1, −t2) = (1, t + 1) (by t2 = −t −1). Under
the basis containing L, A and B are both in the shape of [[1, ∗], [0, −t]]; their two
diagonal elements on the diagonal are the same (1 and −t), so A B−1 = [[1, c], [0, 1]] is
21
a unitary matrix. Because A̸ = B, c̸ = 0, therefore ⟨AB−1⟩generates the entire p order
unitary subgroup U ∼= Cp. On the other hand, the det image is ⟨−t⟩of order 6, and the
diagonal images of A, B in the quotient Gt/U give an order 6 element, so Gt/ U ∼= C6.
So |Gt| = p · 6 = 6p, the order of the projective image Pt is also 6p: because U is trivial
with the scalar, and the scalar has been eliminated in the diagonal ratio; the structure is
Cp ⋊C6 (Frobenius type), and the scalar kernel is trivial. Certification completed.
Table 4.2 gives the machine-checked readings of the fixed parameter t = 2 on ten
prime numbers, and the verification results of a total of 148 parameter pairs of p ≤31
t ∈Fp×. For each parameter pair, the script enumerates the finite closure generated
by A, B, checking the image order formula, projective order, determinant fiber size, and
membership criterion det(M) ∈⟨−t⟩; 148 For all matches, there are 0 mismatches and 0
member cardinality check errors. It should be noted that p = 3, 5, 7, and 11 in the table
fall in the exception rows of r = 1, 4, 6, and 5 respectively, so the image orders are 24,
96, 42, and 600, which are completely consistent with Theorem 4.4; starting from p = 13
r = 12 ≥7, the formula p(p2 −1)r takes effect, and we get 26,208.
Table 4.2. Image order and order parameters of ten prime numbers when parameter t = 2
p
r = ordp(−2)
|Gt|
Machine inspection value
Applicable branch
3
1
24
24
r = 1, SL2(3)
5
4
96
96
r = 4 Exception
7
6
42
42
r = 6, 6p
11
5
600
600
r = 5 Exception
13
12
26,208
26,208
r ≥7 formula
17
8
39,168
39,168
r ≥7 formula
19
9
61,560
61,560
r ≥7 formula
23
22
267,168
267,168
r ≥7 formula
29
28
682,080
682,080
r ≥7 formula
31
10
297,600
297,600
r ≥7 formula
For general parameters t, the machine inspection covers all t ∈Fp× of p ∈
{3, 5, 7, 11, 13, 17, 19, 23, 29, 31}, a total of 148 pairs. Three things are checked for each
parameter pair: the closure order of Gt is equal to the formula given in Table 4.1 or The-
orem 4.2; the determinant of each element falls in ⟨−t⟩and the fiber size of each d ∈⟨−t⟩
is consistent; the membership criterion ”det M ∈⟨−t⟩” completely coincides with the
set obtained by element-wise enumeration. The mismatch count for all three inspections
was 0. For the exceptions of r = 3, 4, and 5, spot checks on p = 37, 41, 43, 61, and 71
still yield 24, 96, and 600 respectively, which is consistent with the handwritten proof.
4.5
Boundaries and misunderstandings
First, the binary classification of Theorem 4.1 holds only for r ≥7. When r = 1 −t = 1,
A and B are not two projective elements of different orders. The projective image is PSL2;
r = 3, 4 and 5 respectively give A4, S4, A5, which is not PSL2/ PGL2; r = 2 gives S3;
r = 6 gives the Borel-type Frobenius group. Second, the holographic characterization of
Theorem 4.2 assumes r ≥7; in small-order exceptions, Gt can be strictly smaller than
22
det−1(D). For example, when r = 2, det is like C2, but in GL2, det ∈{±1} has far
more matrices than 6, so the small-order situation cannot be reversely characterized by
determinant conditions. Third, the scalar kernel size of Theorem 4.3 only depends on
χp(−t) and r, and does not depend on the specific position of t; however, the kernel sizes
of small-order exceptions are 2, 1, 2, 4, 10, and 1 respectively. They have no simple linear
relationship with r and must be listed class by class. Fourth, this article deals with the
image of the three-strand braid reduced Burau representation on a finite field, not the
high-strand Burau representation, nor the fidelity issue on integer rings; the non-fidelity
and linearity of high-strand numbers belong to another literature clue[5][6][7].
Fifth,
the determination of image group membership is transformed into the determination of
multiplicative subgroup membership by Theorem 4.2, which only shows that the structure
is transparent and does not constitute any difficult assumption.
4.6
Examples of explicit parameters, matrix conversion and branch checking
In order to concretize the branches of theorem 4.1 −4.4, four sets of parameters that
can be directly calculated by hand are listed below. All matrices are understood modulo
p, and weights and orders are calculated as multiplications of Fp×.
Example 1: p = 13, t = 2. At this time −t = 11, 11 ≡−2; calculate 112 = 121 ≡4,
113 ≡4 · 11 = 44 ≡5, 114 ≡5 · 11 = 55 ≡3, 116 = 114 · 112 ≡3 · 4 = 12 ≡−1,
so ord13(11) = 12. A = [[11, 1], [0, 1]], B = [[1, 0], [2, 11]]. The square set of F13
is {1, 3, 4, 9, 10, 12}, 11 is not among them, so χ13(11) = −1. According to Theorem
4.1, Pt = PGL2(13), the order is 13 · (169 −1) = 13 · 168 = 2, 184; according to
Theorem 4.2, Gt has the order 2, 184 · 12 = 26, 208, the determinant fiber is equal to
|SL2(13)| = 13 · 168 = 2, 184; according to Theorem 4.3, the scalar kernel size is r = 12.
Check: 2, 184 · 12 = 26, 208.
Example 2:
p
=
17, t
=
2.
At this time −t
=
15, the square set is
{1, 2, 4, 8, 9, 13, 15, 16}, 15 is the square, so χ17(15) = 1.
Calculate 152 = 225 ≡4,
154 ≡16, 158 ≡1, 154̸ = 1, so r = 8 ≥7. According to Theorem 4.1, Pt = PSL2(17),
the order is 17 · (289 −1)/ 2 = 17 · 144 = 2, 448; from Theorem 4.2, Gt has the order
17·288·8 = 39, 168, which is equal to 2, 448·16; therefore, the scalar kernel size is 16 = 2r,
consistent with Theorem 4.3. The determinant fibers are |SL2(17)| = 17 · 288 = 4, 896,
4, 896 · 8 = 39, 168.
Example 3: p = 11, t = 2. At this time −t = 9, 92 = 4, 93 = 3, 94 = 5, 95 = 1, so
r = 5. A = [[9, 1], [0, 1]], B = [[1, 0], [2, 9]]. From Theorem 4.4, Pt ∼= A5 has order 60; Gt
has order 600 and scalar kernel size 10. Here det is like D = ⟨9⟩of order 5, but Gt is just
a proper subset of det−1(D): GL2(11) The total number of matrices with determinants
in D is |SL2(11)| · 5 = 1, 320 · 5 = 6, 600, which is much larger than 600. This shows
that ”the hologram is equal to the determinant preimage” of Theorem 4.2 is only true
in r ≥7, and this equation cannot be used for small-order exceptions. The determinant
fiber size of Gt is 600/ 5 = 120, which is exactly the order of the double cover SL2(5) of
A5; this is consistent with the argument in Section 4.4 about the double cover of type
Gt′ = SL2(5).
Example 4: p = 7, t = 2. At this time −t = 5, 52 = 4, 53 = 6, 56 = 1, so r = 6. A = [[5,
23
1], [0, 1]], B = [[1, 0], [2, 5]]. t2 + t + 1 = 4 + 2 + 1 = 0 mod7, the common characteristic
line is L = span(1, 3): A(1, 3) = (5 + 3, 3) = (1, 3), B(1, 3) = (1, 2 + 15) = (1, 3) mod7.
Under the base (1, 3), (0, 1), both are upper triangles and the diagonal element is (1, 5),
so AB−1 is a unitary matrix and non-unit; the unitary group order is 7, and the diagonal
ratio order is 6, so |Gt| = 6 · 7 = 42, which is the same as 6p of Theorem 4.4 consistent.
Table 4.3 summarizes the values for these four examples.
Table 4.3. Branches and values of four explicit parameter examples
p,t
r
χp(−t)
Pt
|Pt|
|Gt|
scalar core
Determinant fiber
13, 2
12
−1
PGL2(13)
2,184
26,208
12
2,184
17, 2
8
+1
PSL2(17)
2,448
39,168
16
4,896
11, 2
5
+1
A5
60
600
10
120
7, 2
6
−1
C7 ⋊C6
42
42
1
7
These four examples also show that branch verification must look at four quantities at
the same time: r determines which category it falls into, χ determines whether to take
PSL or PGL when r ≥7, |Gt| formula determines the total order, and the scalar core
size and determinant fiber determine the internal structure. Just looking at the value
of |Gt| may confuse different branches. For example, 42 and 24 are not much different
but have completely different structures; looking only at the type of P may also ignore
the difference in scalar cores. For example, in the case of PSL2, the core size is 2r when
r ≥7, but when r = 3 the core size is only 2.
5
Rigid family, hybrid threshold and limited census of fusion
table
This section studies finite fusion tables under the four axioms of commutation, multi-
plicity freedom, self-duality, and integer combination. Section 5.1 proves that the SU(2)k
fusion table of odd k is trivial to the automorphism group, thereby giving an infinite rigid
family of legal tables of any even rank; Sections 5.2 and 5.3 calculate the deterministic
set distribution and minimum threshold of the simple coordinate definite set and the
combined total weight W for all legal tables of rank 4 and rank 5 respectively; Section
5.4 Section gives the number of legal label tables with rank no more than 5, the number
of isomorphic classes, automorphic distributions and rigid counts. All finite readings are
fully enumerated by a non-random integer script and registered in the accompanying
reading ledger.
5.1
Rigid family of SU(2)k for odd k
SU(2)k The label set of the fusion table is I = {0, 1, . . . , k}, rank r = k + 1, structural
constant N m
jl = 1 if and only if j+l+m is an even number and |j−l| ≤m ≤min(j+l, 2k−
j −l). Its Perron dimension is dj = sin((j + 1)θ)/ sinθ, θ = π/ (k + 2). These formulas
also appear in the classic literature integrating rules and conformal field theory[9][10][12].
24
Theorem 5.1 (rigid family of SU(2) k for odd k)
For every odd k ¿= 1, the
automorphism group of the SU(2) k fusion table is trivial. Therefore, for every even rank
r = k+1 with k odd, there exists at least one rigid legal labeled table; as k ranges over odd
integers, this yields an infinite family of rigid legal tables in every even rank.
[Proved]
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proof. k = 1 When the rank is 2 and the label set {0, 1}, the unitary 0 is fixed by any
automorphism, and the only non-unitary 1 is also fixed, so the automorphism group is
trivial. Let k ≥3 be an odd number below. Let σ be an automorphism of the table
SU(2)k. First σ(0) = 0, because 0 is the only label that satisfies N j
0j = 1 for all j. For
each j, let Nj be the multiplication matrix (Nj)lm = N m
jl . The automorphism condition
gives Pσ Nj P −1
σ
= Nσ(j), so Nj has the same eigenvalues as Nσ(j), in particular the same
Perron eigenvalue dj.
The following determines the equality relationship of dj. From θ = π/ (k + 2), for
0 ≤j ≤k, the angle (j + 1)θ falls within the interval (0, π); in this interval, the sine
function strictly increases first and then decreases, and sin A = sin B if and only if A = B
or A + B = π. Therefore sin((j + 1)θ) = sin((l + 1)θ) if and only if (j + 1) = (l + 1)
or (j + 1) + (l + 1) = k + 2, that is, l = j or l = k −j. After dividing by the common
denominator sinθ, dj = dl if and only if l ∈{j, k −j}. Then σ(j) ∈{j, k −j} holds
for every j. In particular, d0 = dk = 1 is the only multiplicity two Perron value, and
σ(0) = 0, so σ(k) = k. For j = 1, we have σ(1) ∈{1, k −1}.
Now exclude σ(1) = k −1 using the trace of the fusion matrix. Calculate tr N1 first:
its diagonal element (N1)jj = N j
1j. The fusion rule requires j + 1 + j = 2j + 1 to be an
even number to allow the value 1, but 2j + 1 is always an odd number, so Nj
1j = 0 for all
j, we get tr N1 = 0. Calculate tr Nk−1 again: The diagonal element (Nk−1)jj = N j
k−1,j
requires k −1 to fall within the fusion interval [0, min(2j, 2k −2j)] of j × j and have
the same parity as 2j. Because k is an odd number and k −1 is an even number, the
same odd and even numbers as 2j are automatically satisfied; the interval condition is
equivalent to k −1 ≤2j and k −1 ≤2k −2j, that is, (k −1)/ 2 ≤j ≤(k + 1)/ 2. Write
k = 2m+1, k ≥3, then m ≥1, and the integer j that satisfies the condition is exactly m
and m + 1, both of which are between 1 and k, so tr Nk−1 = 2. If σ(1) = k −1, then N1
is similar to Nk−1, and the traces should be equal; but 0̸ = 2 is contradictory. Therefore
σ(1) = 1.
Finally, N1 is the adjacency matrix of the path graph: N m
1,j = 1 if and only if |j−m| = 1,
where 0 ≤j, m ≤k. Indeed, the fusion rule gives m = 1 when j = 0, m = 0, 2 when
j = 1, and generally |j −m| = 1, subject to an upper bound m ≤k; which is exactly
a path on the vertex 0, 1, . . ., k. Because σ maintains the fusion rule and σ(1) = 1, if
(j, m) is an edge of the path, then (σ(j), σ(m)) is also an edge of the path; that is, σ is an
25
automorphism of the path graph. The path graph automorphism is uniquely determined
by the distance from the vertex 0, and the distance of the vertex is its label j, so σ(j) = j
holds for all j. The automorphism group is trivial, the proof is complete.
It is necessary to distinguish between ”legitimate tables” and ”tables from the fusion
category”. The SU(2)k table does come from the fusion category, so the infinite family
given in Theorem 5.1 is not only legal, but also achievable; however, the enumerations of
rank 4 and rank 5 in Sections 5.2 to 5.4 are only filtered according to four axioms, and the
F−symbol, pentagonal equations and triangle equations are not checked. This boundary
is continued in Section 6 without passing off categorical realizability as legitimacy. Table
5.1 gives the machine-checked automorphism numbers from k = 1 to 9; the odd numbers
k are all 1, consistent with the theorem; the even numbers k = 4, 6, 8 show an order 2
automorphism, and k = 2 is 1, indicating that the general behavior of even numbers k is
different from that of odd numbers k.
Table 5.1. SU(2)k Automorphism number of fusion table (k = 1, . . ., 9)
k
1
2
3
4
5
6
7
8
9
Rank k + 1
2
3
4
5
6
7
8
9
10
Aut
1
1
1
2
1
2
1
2
1
5.2
Deterministic set distribution and mixing threshold of rank 4
The legal table of rank 4 is characterized by 10 free coordinates, which are the ternary
multiset of coefficients on {1, 2, 3}, denoted as 111, 112, 113, 122, 123, 133, 222, 223, 233,
333 in sequence. There are 22 legal label tables. For each coordinate subset D ⊆C4,
D is called a deterministic set. If the limits of 22 tables on D are different in pairs; D
is called W−a deterministic set. If after adding the total weight W(N) (the number of
non-zero coordinates), the values of 22 tables on (D, W) are different in pairs. Table 5.2
gives counts stratified by |D|.
Theorem 5.2 (rank 4 mixed threshold census) in the 22 legal tables of rank 4: First,
there are 88 simple coordinate determination sets, and the size distribution is |D| = 6,
7, 8, 9, 10 corresponding to 13, 34, 30, 10, 1; the minimum determination set size is
6. Second, after combining the total weight W, there are 308 W−determined sets, and
the size distribution is |D| = 5, 6, 7, 8, 9, 10 corresponding to 48, 111, 96, 42, 10,
1; the minimum W−determined set size is 5, and there are exactly 48 five-coordinate
W−determined sets. The total weight W therefore reduces the minimum deterministic
threshold for rank 4 from 6 to 5.
[Measured]
What the label preserves. Which branch is established under the set of pre-assumptions
”5.2 Deterministic set distribution and mixing threshold of rank 4” How it is misread.
Remove the pre-assumptions and treat it as an unconditional conclusion.
26
Table 5.2. Rank 4 determinate set and W−determinate set distribution by size
D
4
5
6
7
8
9
10
total
simple coordinates
0
0
13
34
30
10
1
88
Merge W
0
48
111
96
42
10
1
308
Proof. This is a complete enumeration proposition over fixed finite objects. The algorithm
is divided into four steps. In the first step, a total of 210 = 1, 024 candidates for the
10-bit 0/1 string are enumerated in lexicographic order; for each candidate, all 44 = 256
associative equations are substituted one by one, and 22 legal tables in which all equations
are established are retained. In the second step, perform coordinate-by-coordinate XOR
on each of the 22 tables to obtain a different set of coordinates ∆(N, N ′) for each pair
of tables. The third step is to determine for each coordinate subset D whether there
is a pair of tables with the same values on D and W; in the mask language, this is
equivalent to D ∪{W −coordinate} and ∆(N, N ′) being disjoint, that is, D ∪{W} ⊆C4
\ ∆(N, N ′). After marking the ”bad set” corresponding to each pair of tables, perform
closure propagation on the subset of 10 coordinates to obtain all bad masks; the unmarked
mask is the W−definite set. The fourth step is to remove W coordinates and repeat
once to obtain a simple set of coordinates. Two independent implementations yielded
distributions of 88 and 308, respectively, consistent on a case-by-case basis. Since the
list has exhausted all 22 tables and all 1,024 coordinate subsets, the proposition holds.
Certification completed.
The information of this finite proposition lies in the magnitude of the threshold drop
and the number of minimal sets. The minimum definite set of simple coordinates requires
6 coordinates, but only 5 coordinates are needed after combining a scalar W; the 48 five-
coordinate sets indicate that the decline is not an individual accident, but a considerable
number of coordinate combinations that become separators with the help of W. On the
other hand, a count of 1 at the maximum value of 10 indicates that the complete set is
certainly W−deterministic; a count of 10 at a size of 9 and a count of 1 at a size of 10
add up to 11, which is exactly equal to the 10 subset of ”delete one coordinate” plus the
complete set, which is consistent with the intuition that ”one less coordinate may still
fail”. W takes the value of an integer from 0 to 10. The amount of information it carries
is less than the discriminating power of a binary coordinate in the general case, but it
just makes up for it on key collision pairs.
5.3
Deterministic set distribution of rank 5 and six minimal eight-coordinate
sets
A legal table of rank 5 is characterized by 20 free coordinates, which are ternary
multisets of coefficients on {1, 2, 3, 4}. The total number of candidates is 220 = 1, 048,
576; the complete enumeration results in 132 legal label tables.
Repeat the rank 4
”closure under pairwise exclusive or −bad set” algorithm for all 132 tables, and obtain
the distribution in Table 5.3. There are a total of 3,724 simple coordinate determination
sets, with a minimum size of 12; after combining the total weight W, W−there are
27
a total of 219,260 determination sets, with a minimum size of 8. There are exactly 6
coordinate subsets that reach the minimum size 8, listed in Appendix D.
Theorem 5.3 (Rank 5 Mixed Threshold Census)
Among the 132 legal tables of
rank 5: First, the total number of pure coordinate deterministic sets is 3,724, and the
counts in sizes 12 to 20 are 21, 264, 852, 1,176, 886, 400, 108, 16, 1, with a minimum
deterministic set size of 12. Second, after combining the total weights W, W−determines
that the total number of sets is 219,260, and the counts in order of size 8 to 20 are 6,
1,004, 11,598, 39,352, 59,580, 53,792, 33,098, 14,688, 4,791, 1,140, 190, 20, 1; the
minimum W−determined set size is 8, and there are exactly 6 such eight-coordinate
sets.
[Measured]
What the label preserves. Which branch is established under the set of pre-assumptions
”5.3 Rank 5 deterministic set distribution and six minimal eight-coordinate sets” How it
is misread. Remove the pre-assumptions and treat it as an unconditional conclusion.
Table 5.3. Distribution of rank 5 deterministic set and W−deterministic set by size
Size s
8
9
10
11
12
13
14
15
16
17
18
19
20
simple coordinates
0
0
0
0
21
264
852
1,176
886
400
108
16
1
Merge W
6
1,004
11,598
39,352
59,580
53,792
33,098
14,688
4,791
1,140
190
20
1
Proof. In the first step, a total of 1,048,576 candidates for the 20-bit 0/1 string are
enumerated; for each candidate the system of integer equations obtained by the multi-
plicative associative expansion is checked. After the system is simplified, the independent
equations that still need to be checked one by one are judged by bitwise AND and linear
counting in the power set language; there are 132 surviving candidates in total. In the
second step, all these 132 candidates were reviewed one by one by the original associa-
tivity equations of the 625 quadruples (i, j, k, l) ∈{0, 1, 2, 3, 4}4, and no one was left out
by mistake. The third step is to XOR the 132 tables to obtain the coordinate difference
set ∆(N, N ′), and add the table pairs with the same fixed W value (i.e. |N| = |N ′|) into
the bad set; perform 20-bit lower closure propagation on all bad sets; the fourth step
is to count the unmarked coordinate masks in bitwise counts, and obtain the two-row
distribution of Table 5.3. The sixth eight-coordinate minimal set was verified by separate
back substitution: after adding W, 132 tables separated in pairs, but after deleting any
one of the coordinates, collisions occurred. All readings were identical in two independent
scripts. Certification completed.
The rank 5 threshold drops from 12 to 8, a drop of four coordinates; this is much larger
than the one-step drop for rank 4. The reason is that W takes an integer from 0 to 20 in
the rank 5 table, and can stratify 132 tables according to the ”total number of non-zero
coordinates”; tables in the same layer originally need more coordinates to distinguish, but
cross-layer tables only need different projections of D. The coordinate distribution of the
six eight-coordinate minimal sets is uneven: they all contain several diagonal triples (such
as 112, 113, 122, 144, etc.), as well as mixed triples (such as 234, 334, etc.), indicating
28
that the optimal coordinate set is not just one type of triples. Appendix D lists the
specific coordinates of these six sets for recalculation and subsequent research.
5.4
Automorphic distributions and rigid counting with rank not exceeding
5
For all legal label tables of ranks r = 2, 3, 4, and 5, orbits are merged according to the
unitary permutation group Sr−1; each orbit is an isomorphism class, and the reciprocal
of the orbit size multiplied by (r −1)! gives the automorphism group order. Let ar be the
number of label tables, cr be the number of isomorphic classes, Rr be the number of rigid
label tables (that is, the label table of | Aut | = 1), Kr be the number of rigid isomorphic
classes. Table 5.4 gives complete readings.
Theorem 5.4 (automorphisms and rigid counting of ranks not exceeding 5)
The number of legal label tables of ranks 2, 3, 4, and 5 is 2, 6, 22, 132, and the number of
isomorphism classes is 2, 3, 6, and 10. The order distribution of the automorphic group
is: rank 2, all 2 classes are of order 1; rank 3, all 3 classes are of order 1; rank 4 is 2
classes of order 1, 3 classes of order 2, and 1 class of order 6; rank 5 is 3 classes of order
1, 3 classes of order 2, 2 classes of order 3, 2 of order 6 category. The number of rigid
label tables is 2, 6, 12, and 72, totaling 92; the number of rigid isomorphism classes is 2,
3, 2, and 3, totaling 10.
[Measured]
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Table 5.4. Legal tables, isomorphic classes, automorphic distributions, and rigid counts for
ranks 2 to 5
Rank r
Legal label
table
Isomorphic
class
Automorphic order distribution
Rigid label-
ing table
Rigid
class
2
2
2
1:2
2
2
3
6
3
1:3
6
3
4
22
6
1:2, 2:3, 6:1
12
2
5
132
10
1:3, 2:3, 3:2, 6:2
72
3
total
162
21
−
92
10
Proof. This is a finite enumeration proposition. After enumerating all legal tables accord-
ing to free coordinates, enumerate (r −1)! unit-preserving permutations for each rank r,
which are applied to all triples in the table; calculate the orbital size o of each unclassified
table, then add one to the number of isomorphism classes, the order of the automorphism
group is (r −1)!/ o, and the number of rigid label tables is added when the order of the
automorphism is 1 o. The two tables of rank 2 and the six tables of rank 3 are all freely
acted upon by Sr−1, so they are all rigid; the 22 tables of rank 4 are divided into 2, 3,
and 1 categories, corresponding to automorphism orders 1, 2, and 6; the 132 tables of
rank 5 are divided into 3, 3, 2, and 2 categories, corresponding to orders 1, 2, 3, and
29
6. Summing up the orbital sizes with automorphism order 1, we get the rigidity label
table numbers 2, 6, 12, 72, totaling 92; the rigidity class number is 2 + 3 + 2 + 3 = 10.
Orbital−stabilizer formula (r −1)!/ o = | Aut | Check each orbit item by item, and the
total is consistent with the table-by-table statistics. Certification completed.
These counts complement Theorem 5.1. Theorem 5.1 shows that there are infinitely
many rigid tables in high rank, and Theorem 5.4 shows that the proportion of rigidity in
low rank is not low: there are 72 rigid tables among the 132 tables of rank 5, accounting
for 54.5%; there are 3 rigid classes among the 10 isomorphic classes. Among the 22 tables
of rank 4, there are 12 rigid tables and 2 rigid classes. Non-trivial automorphism orders
of rank 5 only occur as 2, 3, and 6, but not as 4, 8, 12, and 24, which limits the types
of low-rank symmetries. The above readings only refer to the legal tables under the four
axioms, and do not claim that the isomorphism class can be realized at the F−symbol
level.
5.5
Reviewable details of limited enumerations
The counting in Sections 5.2 and 5.3 both rely on the same set of finite code methods:
think of the legal table as the codewords in {0, 1}m, and think of the coordinate subset
determination set as the coordinate set that separates all codewords on the codeword
set. Let the codeword set be F and the coordinate set be C. For two different tables
N, N ′, define the difference set ∆(N, N ′) = {e ∈C : Ne̸ = N ′e}. The coordinate subset
D is a definite set if and only if for every pair of N̸ = N ′, D ∩∆(N, N ′) is non-empty,
that is, D is not included in the complement set C \ ∆(N, N ′).
Therefore, all ”bad
coordinate sets” are exactly subsets of each complement set C \ ∆(N, N ′); after marking
all such maximum bad sets, a lower closure propagation is performed on the complete set
of coordinates from large to small, and all bad sets can be marked in O(m·2m) time, and
the remaining mask is all the determined sets. m = 10, 2m = 1, 024 for rank 4; m = 20,
2m = 1, 048, 576 for rank 5. This scale enables complete enumeration to be completed
under integer operations.
When merging the total weights W, the definition of the bad set needs to further
restrict ”W to be the same”: if N, N ′ has different W values, then (D, W) has separated
them, without the need for D to hit on ∆(N, N ′). Therefore, only the table pairs that
satisfy |N| = |N ′| mark the complement set C \ ∆(N, N ′) as a bad set. This detail is
the reason why the mixing threshold drops significantly: W first stratifies the 132 tables
by weight. Cross-layer table pairs are automatically separated by W. Only table pairs
in the same layer need coordinates to distinguish them. For rank 4, the value of W from
0 to 10 divides the 22 tables into several layers, and the maximum layer size becomes
smaller; for rank 5, the weight level of the 20 coordinates is finer, so the threshold drop
brought by W expands from 1 (rank 4 from 6 to 5) to 4 (rank 5 from 12 to 8).
The legality check of the enumeration is also divided into two levels. The first level
is candidate screening: enumerate all 2m 0/1 strings, convert commutativity, self-duality
and unitary axioms into coordinate identities for each candidate (these have been ab-
sorbed when constructing free coordinates), and then check the associativity equations
one by one P
m N m
ij N l
mk = P
m N m
jk N l
im. There are 44 = 256 four-tuple equations at
30
rank 4; there are 54 = 625 at rank 5. The second level is survival candidate review:
for the 22 or 132 filtered tables, each quadruple equation is rechecked according to the
explicit triplet sum to ensure that no boundary terms are missed due to bit mask simplifi-
cation. The accompanying copy of the manuscript and the complete enumeration record
complete the screening, review, track merging and set counting, and all summary fields
are written into the reading ledger.
Orbital merging uses the standard algorithm of group action: fixed rank r, enumerate
(r −1)! permutations σ that keep 0, calculate orbit {σ · N} for each table N that has not
been visited yet, the orbit size o is the number of allowed label permutations; the access
set marks the entire orbit; the automorphism group order of this class is (r −1)!/ o. S4
of rank 5 has 24 elements, and up to 24 permutation checks can merge all 132 tables; S3
of rank 4 has 6 elements. This enumeration is small so that automorphic distributions
and rigid counts can be reviewed class by class rather than just given as a total.
It should be emphasized again that these enumerations only verify legal table counts
in the sense of the four axioms. The set of legal tables is a superset of the realizable tables
of F−symbols; some legal tables may not have corresponding fusion categories, but this
does not affect the limited propositions of this article about definite sets, automorphism
groups and rigid labeled tables, because the domain of these propositions has been clearly
limited to legal tables. It is a misunderstanding to equate legitimacy with achievability.
This article does not make this equivalence in the main text or appendix.
6
Interfaces with a series of open problems and still open
boundaries
To connect the results of this article back to the open questions left by the existing
articles in the series, we must distinguish solved, partially solved, and still open one by
one. The limited census or parametric promotion of this article cannot be written as a
full answer to all open questions. Table 6.1 gives the interface status.
31
Table 6.1. Series open issue interface status
question
Results of this article
Status
The minimum sufficient set disclosed by
the mixture of global variables such as
coordinates and traces
Theorem 3.1 −3.3: Omitting non-diagonal corners will result in failure; miss-
ing 1 diagonal corner is sufficient and necessary; missing 2 diagonal corners
gives a weighted sufficient and necessary criterion; complete classification of
traces
Partial solution
General criteria for missing 3 or more
diagonal coordinates
Theorem 3.4 gives the counterexample family of p ≡1 mod 3, p > 11; the
general exact criterion is not given
Partial solution
Mixed minimum sets of arbitrary
coordinates and general nonlinear
global variables
This article only deals with diagonal linear functionals Lw; the mixture of
nonlinear quantities and arbitrary non-diagonal coordinates is not involved
still open
Burau represents the image group and
image order of the general parameter t
Theorem 4.1 −4.4: r ≥7 binary classification, image order and fiber closed
form, scalar kernel bisection, r ≤6 six exceptions
Resolved
Burau represents the image order of
fixed parameters t = 2
Covered by Theorems 4.2 and 4.4 as special cases: all branches and excep-
tions of r = ordp(−2) are given
Resolved
Fixed parameter case existing PSL/
PGL judgment
From Theorem 4.1, we get χp(−2) at t = 2; do not count it as a new result
in this article
Covered
Existence of high-rank rigid legal fusion
table
Theorem 5.1: SU(2)k represents rigidity for odd k, giving any even-rank
infinite family
Resolved
The coordinates of rank 4 and rank 5
are mixed with W to determine the
threshold
Theorem 5.2, 5.3: pure coordinate threshold 6, 12; 5, 8 after merging W ; six
minimal eight-coordinate sets are listed
Resolved (lim-
ited census)
Automorphisms and rigid table counts
of rank 5 or less
Theorem 5.4: 162 legal tables, 21 classes, 92 rigid tables, 10 rigid classes
Resolved (lim-
ited census)
Classification and thresholds for fusion
tables of rank 6 and above
Not covered; candidate space 235, this article does not give an enumeration
still open
Asymptotic difficulty of unlabeled bare
table isomorphism
This article gives the existence of low-rank rigidity and rigid families, but
does not give a lower bound for the general isomorphic complexity.
Partial solution
Noisy observations, average case,
standard model reduction
Theorem 3.2 −3.4 and all group image conclusions are noise-free accurate
models; no noise and average situations are involved.
still open
F −symbol and fusion category realiz-
ability
The SU(2)k table of Theorem 5.1 can be realized; the census of ranks 4 and
5 only follows four axioms and does not check the F −symbol
Partial solution
Explain three points one by one. First, regarding hybrid disclosure. A series of exist-
ing results prove that: when only a subset of upper triangular coordinates is disclosed,
only the complete set can determine Ωn(q). Theorem 3.1 of this article further illustrates
that even if an arbitrary diagonal linear functional is added, omitting non-diagonal co-
ordinates will still lead to failure; Theorem 3.2 shows that under the premise that all
non-diagonal coordinates are disclosed, a linear functional can complement at most two
diagonal coordinates, and the complement condition is completely determined by the
weight; Theorem 3.3 completely classifies the trace situation; Theorem 3.4 shows that
when three diagonal coordinates are omitted, the weight sign injectivity is no longer a
sufficient condition. The four theorems together give the complete boundary of ”a linear
functional plus coordinates”, but do not solve the general minimum sufficient set prob-
lem of ”multiple linear functionals plus any combination of coordinates”; if two or more
diagonal linear functionals are allowed to be disclosed, or nonlinear quantities such as
fixed space dimensions are allowed to be disclosed, the criterion will become a matrix
rank and subspace lifting problem, which is not given in this article.
Second, regarding the image of Burau.
The results of the series of existing fixed
parameters t = 2 have been given χp(−2) bisection, image order p(p2 −1) ordp(−2) and
central core; this article uses them as special case coverage of the theorem 4.1 −4.3 at
t = 2, and at the same time extends the conclusion to all t ∈Fp×, supplemented by a
unified list of six small-order exceptions to r ≤6. It should be noted that the binary
classification of r ≥7 in Theorem 4.1 and the member characterization of Theorem 4.2
solve the problem of ”general parameter-like group structure” and do not answer the
non-fidelity, linearity or cryptographic difficulty represented by the Burau group of high
32
strand numbers; the problem of high strand numbers belongs to another literature clue
[5][6][7][8] and is outside the scope of this article.
Third, about the fusion table. The series of existing classifications have covered legal
tables and isomorphic classes of ranks 2 to 5; Theorem 5.1 of this article gives a high-
rank infinite rigid family, and Theorem 5.2 −5.4 supplements the mixed W threshold
and automorphic distribution. The number of candidate free coordinates for rank 6 is
C(7, 3) = 35, and the total number of candidates is 235 ≈3.44×1010, which is beyond the
complete enumeration scope of this article; therefore ”the number of legal tables for rank
6, the number of isomorphic classes, the determinate set threshold, and whether there is
an infinite rigid family that has appeared at rank 6” are all still open. On the other hand,
this article does not give a lower bound on whether unlabeled bare table isomorphism is
asymptotically difficult; Theorem 5.1 only shows that there are many rigid tables, but
does not indicate that many queries are needed to recover labels from coordinate queries.
Noisy observations and averaging are not covered at all.
There is also a methodological boundary that needs to be written. The finite enumer-
ations of Section 3 and the finite enumerations of Section 5 are both ”finitely complete
propositions”: they give a definite answer to a fixed range (q ≤7, n ≤4; rank r ≤5),
but do not constitute a computational proof for larger parameters. The counterexam-
ple to the prime number family in Section 3.4 is a handwritten proof plus limited spot
checks; the group theory theorem in Section 4 is a handwritten proof, and the machine
check is only used to check 148 parameter pairs and exception examples; Section 5.1 is
a handwritten proof, and the machine check is used to check the automorphism number
of k ≤9. By separating these evidence types, we can avoid reading ”zero mismatch in
a small range” as ”all parameters have been proven”, and avoid reading ”handwritten
proof” as ”machine-checked all instances”.
6.1
Quantifiable follow-up questions
In order to prevent ”openness” from remaining at the slogan level, the following four
follow-up questions are written in a limited and quantifiable form for direct reference in
subsequent work. They are not within the proven scope of this article, so they are marked
as Proposed and do not borrow the proven tone of the theorems in this article.
Problem A (magnitude criterion under general missing numbers). Fixed odd prime
powers q, dimensions n and missing diagonal sets K. For each S ∈Ωn(q), define its
diagonal magnitude vector c(S) = (ci)i∈K, where ci is the square root of Sii (recorded
as 0 if Sii = 0).
Between two matrices S, S′ sharing all non-diagonal coordinates, if
S′ii̸ = Sii, then there must be S′ii = −Sii and the amplitude satisfies the same square;
therefore the local difference can be written as ci(S′) = ci(S) with the sign flip εi ∈{±1}.
Problem A requires characterizing the set of all possible amplitude profiles CK such that
the observation Lw is injective on the universe Ωn(q) if and only if for every c ∈CK,
the map ε 7→P wi ci εi Injection on a subset of feasible symbols. Theorem 3.2 solves
|K| ≤2 when CK only contains the simple profile of ”the squares of the two amplitudes
are equal”; Theorem 3.4 shows that when |K| = 3 CK already contains the (2, 2, 1) type
non-uniform profile. Which combination of orthogonal blocks generates CK of general K
33
has not yet been answered.
[Proposed]
What the label preserves.
”Amplitude criterion under general missing numbers” is a
plan to be tested here, and will not be cited in downstream arguments unless otherwise
indicated. How it is misread. Cite it as a established conclusion or use it to support other
theorems.
Problem B (Legal tables of rank 6 with thresholds). The number of free coordinates
for rank 6 is C(7, 3) = 35, and the total number of candidates is 235 ≈3.44 × 1010.
Define the same set of legal tables, isomorphic classes, automorphic distributions, simple
coordinate definite sets and W−definite sets as those of ranks 4 and 5. No precise count
is currently known; any direct extrapolation of the 132 tables at rank 5 to rank 6 has no
basis. Problem B also contains a structural subproblem: whether new orders of nontrivial
automorphisms of rank 6 have arisen (e.g. 4, 8, 12, 24), and whether there are ”purely
new” rigid families without any SU(2)k rigid table isomorphism classes.
[Proposed]
What the label preserves. ”Legal Table and Threshold of Rank 6” is a plan to be tested
here and will not be cited in downstream arguments unless otherwise indicated. How it
is misread. Cite it as a established conclusion or use it to support other theorems.
Problem C (minimum number of multiple linear functionals). For a given n and an
omitted set K, suppose that ℓdiagonal linear functionals Lw(1), . . ., Lw(ℓ) are allowed
to be exposed at the same time. Define m(n, K) to be the minimum ℓrequired to be
injective on Ωn(q). Theorem 3.2 gives m(n, K) ≤1 when |K| ≤2, but ℓ= 0 fails;
Theorem 3.4 shows that a single functional is not necessarily enough when |K| = 3, even
if the weight is injective on {±1}3 it may fail due to amplitude cancellation. For general
q and K, whether m(n, K) is equal to ceil(logq |CK|) or needs to be larger, this article
does not have an answer. Even if Lw is restricted to different multiples of the same w,
the problem is equivalent to distinguishing a finite number of magnitude plus sign vectors
on Fq, and there is still a gap between the information theoretic lower bound and the
algebraic construction.
[Proposed]
What the label preserves. ”The minimum number of multiple linear functionals” is a
plan to be tested here and will not be cited in downstream arguments unless otherwise
indicated. How it is misread. Cite it as a established conclusion or use it to support other
theorems.
Problem D (minimum distance for noisy observations). Think of the output of the
observation (T, Lw) as a codeword, and the observation values of different matrices in
Ωn(q) constitute a finite code. If at most t coordinates or a linear quantity is perturbed,
unique recovery requires that the code have a minimum Hamming distance of at least
2t + 1. This article only studies zero-noise injections (distance at least 1), and does not
calculate the minimum distance distribution; the minimum distance can also be defined
for the fusion table determination set of ranks 4 and 5, but this article only counts the
size and number, and does not count the distance spectrum. Noisy models and mean-case
34
difficulties both fall into this category, but require additional probabilistic models and
algorithm definitions.
[Proposed]
What the label preserves. ”Minimum distance for noisy observations” is a plan to be
tested here and will not be cited in downstream arguments unless otherwise indicated.
How it is misread. Cite it as a established conclusion or use it to support other theorems.
7
Conclusion
This article focuses on the limited observation interface in rigid fusion cryptography
and gives twelve theorems to form convergence in three directions. First, on the side of the
symmetric orthogonal matrix, the decidable boundary of the mixed observation (T, Lw)
is compressed into three levels: omission of off-diagonal coordinates will lead to failure;
when at most two diagonal coordinates are omitted, it is sufficient and necessary for the
weight to avoid collisions of zero, equal and opposite; when three diagonal coordinates
are omitted, even if the weight is injective on the signed subset sum, there are still
multi-component cancellation counterexamples produced by coupling of different diagonal
amplitudes. The complete classification of traces and the minimal set count are closed
as inferences. There are exactly n minimal trace determination sets with size Mn −1.
Second, on the braid group image side, the general parameter three-strand braid re-
duction Burau represents that the image group on the odd prime number domain is
completely classified: r = ordp(−t) ≥7 The time-reflective image is taken as χp(−t)
PSL2 or PGL2, the hologram is a matrix set of det ∈⟨−t⟩, the commutator is SL2, the
image order is p(p2−1)r, the determinant fibers are of equal size, and the scalar kernel size
is divided into 2r and r according to the quadratic characteristics; r ≤Sixexceptionsto6
give the exact order of S3, A4, S4, A5, Cp ⋊C6 and SL2 respectively. The structure of the
triangular group quotient explains the unified source of the first five small exceptions, and
Dickson’s classification and large group perfection bear the exclusion and commutation
subcomputations of r ≥7.
Third, on the fusion table side, SU(2)k with odd k represents the triviality of the auto-
morphism group, giving an infinite rigid legal table family of any even rank; the complete
enumeration of rank 4 and rank 5 gives the pure coordinate minimum definite set 6 and
12 respectively, and the combined total weight W 5 and 8, and the six minimal eight-
coordinate sets of rank 5 are explicitly listed; the rank does not exceed 5’s count of 162
legal tables, 21 isomorphic classes, 92 rigid tables and 10 rigid classes is closed simultane-
ously. These results do not pass off low-rank law tables as fusion-category classifications,
nor do they pass off limited readings as asymptotic difficulties; noisy observations, mean
cases, standard model reductions, arbitrary nonlinear mixing quantities, and rank 6 and
above classifications are left open-bounded.
The duplicates, reading ledgers and hashes of this article are concentrated in Appendix
I: Each row of Table I.1 corresponds to a numbered statement above, and Table I.2 gives
35
the first twelve digits of SHA256 of the two documents. Any assertions not included in
the table are not within the scope of the recalculation and are not based on the results
of the recalculation.
Ledger and consistency check
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendices; the labels only take the three values
of certification, measurement, and program. The number of rows in Table 1 is equal to the
number of numbered theorems, propositions, lemmas, inferences, systems, observations,
rules, and readings in the main text and appendices; any ledger that is present but not
in the main text, or that is present in the main text but not in the ledger is considered
a defect.
Table 1 Ledger (part 1)
No.
statement
label
section
Caliber
Theorem
3.1
Let q be an odd
prime power, n ≥2.
Certified
Missing non-
diagonal coor-
dinates −trace
obstacle
Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the
stated premise. Once the premise is invalid,
it will no longer be inherited/easily misread
as: treating the premise as generally valid, or
continuing to quote in the interval where the
premise is invalid.
Theorem
3.2
Let q be an odd
prime power, n ≥2.
Certified
Omission of neces-
sary and sufficient
criteria for at most
two diagonal coor-
dinates
The meaning of preservation: the two-way equiv-
alence described in ”Mixed criteria within two
diagonal coordinates”: both directions are es-
tablished on the given class, and removing either
direction only leaves one-sided implication/easily
misread as: using one of the directions as a suffi-
cient condition alone.
Theorem
3.3
Let q be an odd
prime power, n ≥2.
Certified
Complete classi-
fication of trace
observations and
minimal determinis-
tic set
The meaning of preservation: the two-way equiv-
alence described in ”Trace Observation Clas-
sification and Minimum Set Counting”: both
directions are established on a given class, and
removing either direction only leaves one-sided
implication/easily misread as: using one of the
directions as a sufficient condition alone.
Theorem
3.4
Let p be a prime
number satisfying
p ≡1 mod 3 and
p > 11.
Certified
Multi-component
amplitude cancella-
tion counterexam-
ple family
Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the
stated premise. Once the premise is invalid,
it will no longer be inherited/easily misread
as: treating the premise as generally valid, or
continuing to quote in the interval where the
premise is invalid.
Theorem
4.1
Let p be an odd
prime num-
ber, t ∈Fp×,
r = ordp(−t) ≥7.
Certified
Two classifications
of radiographic
images
Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the
stated premise. Once the premise is invalid,
it will no longer be inherited/easily misread
as: treating the premise as generally valid, or
continuing to quote in the interval where the
premise is invalid.
36
Table 1 Ledger (part 2)
No.
statement
label
section
Caliber
Theorem
4.2
Let p be an odd prime
number, t ∈Fp×,
r = ordp(−t) ≥7.
Certified
Determinant char-
acterization, image
order and fiber of
hologram
Preserved meaning: precise count-
ing or structural description of
finite objects: numerical values
are determined by clear param-
eters, without assertions of com-
putational difficulty/easily mis-
interpreted as: reading counting
formulas as proofs of difficulty, or
reading asymptotic conditions as
numerical approximations of small
parameters
Theorem
4.3
Let p be an odd prime
number, t ∈Fp×,
r = ordp(−t) ≥7.
Certified
Scalar core size
Preserved meaning: Conditional
sentence: The conclusion is only
valid within the scope of the stated
premise. Once the premise is in-
valid, it will no longer be inher-
ited/easily misread as: treating
the premise as generally valid, or
continuing to quote in the interval
where the premise is invalid.
Theorem
4.4
Let p be an odd prime
number, t ∈Fp×, r =
ordp(−t) ∈{1, 2, 3, 4, 5 . . .
Certified
A complete classi-
fication of the six
minor-order excep-
tions
Preserved meaning: Conditional
sentence: The conclusion is only
valid within the scope of the stated
premise. Once the premise is in-
valid, it will no longer be inher-
ited/easily misread as: treating
the premise as generally valid, or
continuing to quote in the interval
where the premise is invalid.
Theorem
5.1
For any odd k ≥1, the
automorphism group of
SU(2)k fusion tables is
trivial.
Certified
Rigid family of
SU(2)k for odd k
Preserved meaning: Isomorphism
at the structural level: only fixes
the isomorphism class or orbit,
not the specific mapping or rep-
resentative element/Easy to be
misread: read as layer-by-layer iso-
morphism, natural isomorphism or
isomorphism that can be written
explicitly.
Theorem
5.2
Among the 22 legal tables
of rank 4: first, there are
88 simple coordinate deter-
mination sets, and the size
distribution is . . .
Measurement
Deterministic set
distribution and
mixture threshold for
rank 4
The meaning of preservation: The
branch established under the set
of pre-assumptions of ”5.2 Rank
4 Deterministic Set Distribution
and Mixing Threshold” can easily
be misinterpreted as: removing the
pre-assumptions and treating it as
an unconditional conclusion.
37
Table 1 Ledger (part 3)
No.
statement
label
section
Caliber
Theorem
5.3
Among the 132
legal tables of
rank 5: first, the
total number of
simple coordinate
determination sets
is 3,724, according
to . . .
Measurement
Deterministic
set distribution
of rank 5 with
six minimal
eight coordi-
nates
Meaning of preservation: The branch established under the set of
pre-assumptions of ”5.3 Rank 5 deterministic set distribution and
six minimal eight-coordinate sets” can easily be misinterpreted as:
removing the pre-assumptions and treating it as an unconditional
conclusion.
Theorem
5.4
The number of
legal label tables
of ranks 2, 3,
4, and 5 is 2, 6,
22, and 132, and
the number of
isomorphic classes
is in order . . .
Measurement
Automorphic
distributions
with rank 5 or
less and rigid
counting
The meaning of preservation: a conclusion with clear applicable
conditions: it is only valid within the range of the model and pa-
rameters. It is not automatically inherited beyond this range/can be
easily misread as: read as an unconditional assertion that is true for
all models, or read the lower bound as an exact value.
Question
A
Problem A (mag-
nitude criterion
under general
missing numbers).
Program
Quantifiable
follow-up
questions
The meaning of preservation: ”The amplitude criterion under general
omitted numbers” is a plan to be tested here. It will not be quoted
by downstream arguments unless otherwise indicated. It can easily
be misinterpreted as: citing it as a established conclusion, or using it
to support other theorems.
Question
B
Problem B (Legal
tables of rank 6
with thresholds).
Program
Quantifiable
follow-up
questions
The meaning of preservation: ”Legal table and threshold of rank 6”
is a plan to be tested here. It will not be referenced by downstream
arguments unless otherwise indicated. It can be easily misinterpreted
as: citing it as a established conclusion, or using it to support other
theorems.
Question
C
Problem C (min-
imum number of
multiple linear
functionals).
Program
Quantifiable
follow-up
questions
The meaning of preservation: ”The minimum number of multiple
linear functionals” is a plan to be tested here. It will not be quoted
by downstream arguments unless otherwise indicated. It can be
easily misread as: citing it as a established conclusion, or using it to
support other theorems.
Question
D
Problem D (min-
imum distance
for noisy observa-
tions).
Program
Quantifiable
follow-up
questions
The meaning of preservation: ”The minimum distance of noisy
observations” is a plan to be tested here. It will not be quoted by
downstream arguments unless otherwise indicated. It can easily be
misinterpreted as: citing it as a established conclusion, or using it to
support other theorems.
Table 2 Consistency Check
Check items
Check method
pass criterion
result
Terminology
unification
Full text search for
proper names in this
article
Each proper name is defined only when it is first defined or as-
signed in the appendix’s symbol table.
Pass
label complete
Extract numbers one
by one and state the
last label
Each item has exactly one set of tags
Pass
Caliber row
complete
Compare the state-
ments one by one
with the following
lines of caliber
After each statement there is a line of preservation and misreading.
Pass
Ledger coverage
Comparison of text
statement count and
table 1 row count
Two numbers are equal
Pass
References are
reachable
Extract text refer-
ences to numbered
entries
Corresponding entries are found for each citation
Pass
Disable expres-
sion
Retrieve untagged
theorem statements
Zero hits
Pass
File: recheck −QRQ.py; content: This recalculation script; SHA256 first twelve digits:
ef90062a967c. File: readings−QRQ.csv; content: This article reads the ledger; SHA256
first twelve digits: 6ef51b8e13d1.
Table 1 has 16 rows in total: certified 9, measurement 3, program 4. The six items
in Table 2 are checked one by one on the final document, and the result column only
38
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
[1] Dickson L E. Linear Groups: With an Exposition of the Galois Field Theory. Leipzig:
Teubner, 1901; New York: Dover, 1958.
[2] Grove L C. Classical Groups and Geometric Algebra. Graduate Studies in Mathemat-
ics 39. Providence: American Mathematical Society, 2002. DOI: 10.1090/gsm/039.
[3] Artin E. Theory of braids. Annals of Mathematics, 1947, 48(1): 101–126.
[4] Garside F A. The braid group and other groups. Quarterly Journal of Mathematics,
1969, 20(1): 235–254.
[5] Birman J S. Braids, Links, and Mapping Class Groups. Annals of Mathematics
Studies 82. Princeton: Princeton University Press, 1974.
[6] Bigelow S. The Burau representation is not faithful for n=5. Geometry and Topology,
1999, 3: 397–404.
[7] Moody J A. The Burau representation of the braid group B n is unfaithful for large
n. Bulletin of the American Mathematical Society, 1991, 25(2): 379–384.
[8] Krammer D. Braid groups are linear. Annals of Mathematics, 2002, 155(1): 131–156.
[9] Verlinde E. Fusion rules and modular transformations in 2D conformal field theory.
Nuclear Physics B, 1988, 300: 360–376.
39
[10] Bakalov B, Kirillov A Jr. Lectures on Tensor Categories and Modular Functors.
University Lecture Series 21. Providence: American Mathematical Society, 2001.
[11] Kassel C, Turaev V. Braid Groups. Graduate Texts in Mathematics 247. New York:
Springer, 2008.
[12] Di Francesco P, Mathieu P, Snchal D. Conformal Field Theory. Graduate Texts in
Contemporary Physics. New York: Springer, 1997.
[13] Conway J H, Curtis R T, Norton S P, Parker R A, Wilson R A. ATLAS of Finite
Groups. Oxford: Clarendon Press, 1985.
[14] Zhou C, Zhou Z. Rigid Fusion Cryptography A: A Post-Quantum Public-Key Cryp-
tographic Framework Based on Fusion Categories and Ocneanu Rigidity. Zenodo,
2026. https://doi.org/10.5281/zenodo.25584973.
[15] Zhou C, Zhou Z. Rigid Fusion Cryptography B: Modular Data Cryptography—A
Security Framework Based on the Topological Spectral Rigidity of the S-Matrix and
T-Matrix. Zenodo, 2026. https://doi.org/10.5281/zenodo.25585164.
[16] Zhou C, Zhou Z. Rigid Fusion Cryptography C: Anyon Cryptography—A Security
Framework Based on Non-Abelian Braiding and Topological Quantum Computation.
Zenodo, 2026. https://doi.org/10.5281/zenodo.25585225.
[17] Zhou C, Zhou Z. Rigid Fusion Cryptography D: Public Coordinate Fibres and Mini-
mal Determining Sets of Symmetric Orthogonal Matrices over Finite Fields. Zenodo,
2026. https://doi.org/10.5281/zenodo.25586084.
[18] Zhou C, Zhou Z. Rigid Fusion Cryptography E: Complete Classification of Low-Rank
Commutative Self-Dual Fusion Tables and Candidate Compression. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25586291.
[19] Zhou C, Zhou Z. Rigid Fusion Cryptography F: Fibre Counts of Finite Observations
and the Exact Structure of the Burau Image. Zenodo, 2026. https://doi.org/10.
5281/zenodo.25586489.
[20] Zhou C, Zhou Z. Rigid Fusion Cryptography G: Fibre Counts of Finite Observations,
Public Coordinates and the Exact Structure of the Burau Image. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25617128.
[21] Zhou C, Zhou Z. Rigid Fusion Cryptography H: Fibre Embeddings, Marked Fusion-
Table Isomorphism and Lower Bounds for Three Attack Models. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25617304.
40
Appendix A Recalculation caliber, coverage and boundaries
The limited readings in this article are reviewed by the copy of the standard library
recheck −QRQ.py and written into readings −QRQ.csv; Table I.1 shows the corre-
spondence between the item-by-item readings and the theorem, and Table I.2 shows the
first twelve digits of the hashes of the two copied materials. The complex calculation
covers seven groups of (n, q) full enumerations, |K| ≤2 exhaustion of n = 3, q = 11,
14 counterexample prime numbers, four Burau parameter examples, SU(2)k (k = 1 to 9)
automorphisms, and ranks 2 to 5 legal tables, orbitals and W−determines the set count.
The full-parameter Burau scan and rank 5 minimum set list are registered according to
the text table and appendix D, and are not recalculated by the accompanying script; the
finite numbers not covered by the script are not written as review readings.
Appendix B Theorem dependence and self-test
Table B.1 gives the lemmas and prerequisite theorems that each main theorem directly
depends on, as well as the corresponding checking methods. The dependencies are not
cyclic: Section 3 only relies on the algebraic equations of symmetric orthogonal matrices
and diagonal matrix construction; Section 4 relies on braid relations, triangular group
quotients and Dickson classification; Section 5 relies on the definition of fusion tables,
Perron dimensions and finite enumerations.
The counterexample in Section 3.4 does
not rely on the sufficiency of Theorem 3.2, but only relies on the direct calculation of
the second-order matrix; therefore, it overturns the stronger proposition that ”symbolic
injectivity is sufficient for any |K|” and does not conflict with Theorem 3.2.
Table B.1. Main theorem dependencies and verification methods
The following is a one-by-one comparison: ”Theorems, key dependencies, and verifi-
cation methods.”
3.1; Block-turning structure, odd features 1̸ = −1; Handwritten proof; small q enu-
meration of circumstantial evidence
3.2; SD + DS + D2 = 0, diagonal row equation; handwritten proof; n = 3, q = 11
exhaustive mismatch 0
3.3; Theorem 3.1, 3.2, diagonal matrix collision; handwritten proof; q = 3 enumeration
is consistent
3.4; b2 = −3 existence, second-order matrix square; handwritten proof; spot check of
14 prime numbers
4.1; Dickson classification, order and non-commutativity; handwritten proof; 148 zero
mismatch for parameters
4.2; 4.1, SL2 Perfection, index 2 exclusion; handwritten certificate; spot check of fiber
size
4.3; 4.2, square mapping two to one; handwritten proof; scalar core enumeration spot
check
41
4.4; Triangular group quotient, common characteristic line, unitary subgroup; hand-
written proof; r ≤6 All t Check
5.1; Traces of Perron dimensions, N1 and Nk−1; handwritten proof; k ≤9 machine
inspection
5.2; 22 legal tables and coordinate subset separation; complete enumeration, item-by-
item review for consistency
5.3; 132 legal tables, closure under bad set; complete enumeration, item by item review
for consistency
5.4; Orbital −stabilizer, Sr−1 role; complete enumeration, item by item review for
consistency
Appendix C Symbol table and contribution status
Table C.1 gives the main symbols and their meanings in this article. Table C.2 gives
the contribution status according to three categories: Proved (handwritten proof), Mea-
sured (limited enumeration measurement), and Proposed (open problem statement). All
conclusions marked as Measured are limited to the limited parameter range listed; all
conclusions marked as Proved are provided with proofs applicable to all parameters,
and machine inspection is only used as circumstantial evidence. This article does not
contain unproven predictive assertions, nor does it formulate open questions as proven
conclusions.
Table C.1. Main symbols
The following is a point-by-point comparison: ”Symbols and Meanings”.
Ωn(q): Fq n order symmetric orthogonal matrix set ST = S, S2 = I
En: Upper triangular coordinate set {(i, j) : 1 ≤i ≤j ≤n}
Lw(S): Diagonal linear functional P wi Sii
K: The set of missing diagonal coordinates
A, B, Gt, Pt: Burau generator, hologram, image
r = ordp(−t): multiplicative order of parameter −t
χp: Fp upper quadratic feature
N k
ij: fusion table structure constant
Cr: Fusion table free coordinate set, base C(r + 1, 3)
W(N): Total weight P
i≤j≤k N k
ij
Aut(N): Fusion table automorphism group
Table C.2. Contribution status
The following is a one-by-one comparison: ”Status, coverage content”.
Proved (handwritten proof): Theorem 3.1 −3.4, 4.1 −4.4, 5.1
Measured (finite complete enumeration): exact count of theorem 5.2 −5.4; machine
42
inspection readings of Tables 3.1, 3.2, 3.4; 148 pairs of checks of Table 4.2
Proved and Measured are used together: Prime-by-prime verification and general con-
struction proof of Theorem 3.4; Exceptional instance verification of Theorem 4.4
Proposed: The remainder of Section 6, Table 6.1 marked ”Still Open” or ”Partially
Resolved”
Appendix D Six minimal eight-coordinate sets of rank 5
Listed below are the six coordinate subsets of all 132 legal tables of rank 5 that
reach the minimum definite set size of 8 after combining the total weight W.
Each
coordinate (i, j, k) represents the free coordinate of the structural constant N k
ij, arranged
in 1 ≤i ≤j ≤k ≤4. After adding W to each of the six sets, all 132 tables can be
separated; if any one of the coordinates is deleted, there will be a pair of legal tables with
exactly the same values at the seven coordinates and W. Readers can directly recalculate
according to the recalculation attached to the manuscript in Appendix I.
Table D.1. Six minimal eight-coordinate W−determinate sets of rank 5
No.
Coordinate
1
Coordinate
2
Coordinate
3
Coordinate
4
Coordinate
5
Coordinate
6
Coordinate
7
Coordinate 8
1
112
113
133
144
223
224
244
334
2
113
114
122
144
223
233
244
334
3
112
114
133
144
223
224
233
344
4
113
114
122
133
224
233
244
344
5
112
113
122
144
224
233
334
344
6
112
114
122
133
223
244
334
344
At this point, the proofs of the twelve theorems, the caliber of recalculation of limited
readings, and the open boundary have all been explained. The six minimal sets of rank 5
also provide a direction for further questioning: whether there is a rank 5 analogue of W
and a diagonal linear functional that can continue to lower the minimum determination
threshold by relying only on a few global quantities (for example, W and a rank 5 analog
of a diagonal linear functional). This type of question involves the joint information of
global quantities and coordinates, which is not answered in this article and is left for
subsequent research.
Appendix E Supplementary proof and explicit verification exam-
ples
E.1 Reference standards for Dickson’s list and SL2 perfection
The Dickson classification used in Theorem 4.1 can be expressed as: for odd primes p,
any subgroup H of PGL2(Fp) must be one of the following or its subgroup: an elementary
Abelian group of order p; a Borel subgroup (of order p(p−1)); dihedral group; A4, S4, A5;
PSL2(Fp);PGL2(Fp); or when When Fp0 is a proper subdomain of Fp, there are subgroups
43
of type PSL2(p0) and PGL2(p0). Since p in this article is a prime number, Fp only has
itself as a subfield, so the proper subfield type subgroup does not exist. After excluding
the p−group, Borel, dihedron and three small alternating groups, only PSL2 and PGL2
remain. When distinguishing the two by quadratic features, the fact that the quotient
mapping of PGL2/ PSL2 ∼= C2 is induced by the square class of det is used; if χ(−t) = 1,
the determinants of all generators are in the square subgroup, so the projection is included
in PSL2; if χ(−t) = −1, the image of A is not in PSL2, so the image is not included
in PSL2. This step does not require computing the complete multiplication table of the
group.
Theorem 4.2
Use the perfection of SL2(Fp). The standard proof path is: SL2(Fp) is
generated by the elementary matrices E12(a) = [[1, a], [0, 1]] and E21(b) = [[1, 0], [b,
1]] (Gaussian elimination for any determinant is 1 are true); through the commutator
identity of elementary matrices, the diagonal matrix and each elementary matrix can be
written as the product of commutators; then the commutator subgroup of SL2 is itself.
From this, SL2 has no index 2 subgroup, since the index 2 subgroup is normal and the
quotient group C2 gives a nontrivial homomorphism of SL2 →C2, contradicting perfec-
tion. See [2] for strict details.
It is also necessary to state the counter-proof that ”the kernel triviality of Gt′ gives
PSL2 embedding SL2”. Suppose Gt′ ∩{ scalar } is trivial, then Gt′ is isomorphic to PSL2
and has order p(p2 −1)/ 2, which is the index 2 subgroup of SL2; index 2 The subgroup
must be normal, and the quotient is C2, so SL2 has a non-trivial Abelian quotient, which
is inconsistent with perfection. Therefore, the core must be {±I}, and the order of Gt′
rises to p(p2 −1), which is equal to the order of SL2, so Gt′ = SL2. The entire argument
does not depend on the specific value of r, only on the fact that r ≥7 guarantees that
Pt is PSL2 or PGL2.
E.2 One-by-one verification of the counterexample family in p = 13
Take p = 13. From 62 = 36 ≡10 ≡−3 mod 13, take b = 6. Construct S = [[2,
6, 0], [6, 11, 0], [0, 0, 1]], S′ = [[11, 6, 0], [6, 2, 0], [0, 0, 12]].
Direct calculation:
the first square:22 + 62 = 4 + 36 = 40 ≡1,6 · 2 + 11 · 6 = 12 + 66 = 78 ≡0,62 +
112 = 36 + 121 = 157 ≡1(157 = 13 · 12 + 1); The same applies to the second block
112 + 62 = 121 + 36 = 157 ≡1, 6 · 11 + 2 · 6 = 66 + 12 = 78 ≡0, 62 + 22 = 40 ≡1; The
third coordinate 12 = 122 = 1. Therefore, both are symmetric orthogonal matrices. They
share three off-diagonal coordinates: S12 = S′12 = 6, S13 = S′13 = 0, S23 = S′23 = 0.
The diagonal coordinates are (2, 11, 1) and (11, 2, 12) respectively. Weight w = (1, 4, 6):
Lw(S) = 2 + 44 + 6 = 52 ≡0; Lw(S′) = 11 + 8 + 72 = 91 ≡0 (91 = 13 · 7). The eight
symbols and ±1 ± 4 ± 6 modulo 13 are {11, 9, 3, 12, 1, 10, 4, 2} = {1, 2, 3, 4, 9, 10, 11, 12},
which are different. This hand calculation example is consistent point by point with the
general proof of Theorem 3.4.
E.3 Fusion table and automorphism exclusion of SU(2)3
Take k = 3, label {0, 1, 2, 3}. The non-zero fusion rules are: 1 × 1 = {0, 2}; 1 × 2 =
{1, 3}; 1 × 3 = {2}; 2 × 2 = {0, 2}; 2 × 3 = {1}; 3 × 3 = {0}; and commutative symmetry
and unitary rules.
Any automorphism fixes 0; the Perron dimension d0 = d3 = 1,
44
d1 = d2 = sin(2θ)/ sinθ = 2cosθ (θ = π/ 5), so it fixes 3 and exchanges at most 1 and
2. If 1 and 2 are exchanged, then the image {0, 1} of 1 × 1 = {0, 2} should be equal to
2 × 2 = {0, 2}, which is a contradiction; equivalently, the image {2, 3} of 1 × 2 = {1, 3}
should be equal to 2 × 1 = {1, 3}, also contradictory.
Therefore, all labels can only
be fixed, and the automorphism group is trivial. This example compresses the ”Perron
dimension addition and multiplication matrix trace” argument of Theorem 5.1 to the
smallest non-trivial odd number k, which facilitates manual review.
The trace of the multiplication matrix can also be checked directly: the diagonal
element of N1 is N j
1j, and 2j + 1 is always an odd number, so all are 0, tr N1 = 0; the
diagonal element of N2 is 1 at j = 1 and j = 2 (2 ∈1 × 1 and 2 ∈2 × 2), at j = 3
2 /∈3 × 3, so tr N2 = 2. If you swap 1 and 2, N1 and N2 must be similar, and the traces
should be equal, but 0̸ = 2. This is exactly the same type as the trace argument that
excludes σ(1) = k −1 in general proofs.
E.4 Minimum review set for limited readings
If you are reviewing only the three most critical limited readings, proceed in the follow-
ing order. First, run recheck −QRQ.py to check seven groups of (n, q) total enumeration
pairs 115,288, confirmed 2,903, mismatch 0, and n = 3, q = 11 |K| ≤2 total pairs 74,536,
true pairs 7,601, mismatch 0; second, check 14 counterexample prime numbers, four Bu-
rau parameter examples and SU(2)k (k = 1 to 9) automorphism number 1,1,1,2,1,2,1,2,1;
thirdly, check the number of legal tables of ranks 2 to 5 2,6,22,132, the number of isomor-
phism classes 2,3,6,10, rank 4 W−definite set 308 (minimum 5), rank 5 W−determines
the set 219,260 (minimum 8). The six minimal sets of rank 5 and p ≤31 full-parameter
Burau scan are checked according to Appendix D with the complete enumeration record
of Table 5.2, without pretending to be recalculated with the manuscript script.
Appendix F Review Checklist and Symbol Index
This appendix provides a one-page review checklist to facilitate readers to review
according to the data flow without relying on the main text description. There are eight
items in the list, each corresponding to a theorem or a reading table in the text.
The first item, read the definition in Section 2, confirm that Ωn(q) is a set of matrices
that satisfies ST = S and S2 = I, En is an upper triangular coordinate set, and Lw is a
diagonal linear functional. The second item, read the block-turning structure of Theorem
3.1, take q as an odd number, verify that R+ = [[0, 1], [1, 0]] and R−= [[0, −1], [−1, 0]]
are both in the second-order orthogonal group and only differ in the missed non-diagonal
coordinates; then confirm Lw It only relies on diagonal coordinates, so turning blocks
does not change the trace. For the third item, read the equation SD + DS + D2 = 0
of Theorem 3.2, check the row equation and the diagonal equation according to |K| = 1
and |K| = 2 respectively, and confirm that the necessary and sufficient conditions are
wi̸ = 0 and wi, wj̸ = 0, wi̸ = ±wj respectively; use The 7 coordinate sets of n = 3, q = 11
and 1,331 weights check the total number of pairs 74,536, the true pairs 7,601, and the
mismatch 0.
45
The fourth item, read Theorem 3.3, confirm that the trace observation is established
when |K| ≤1, and the collision is given by the diagonal matrix when |K| ≥2; check that
the number of minimal sets is n and the size is Mn −1. The fifth item, read Theorem
3.4, substitute b = 6 for p = 13 into two 3 × 3 matrices, check that they are symmetric,
squared to I, share non-diagonal coordinates and both Lw are 0; then check that the
eight symbols and modules p are different from each other. The sixth item, read Section
4, first check that the determinants of A and B are all −t, then check that AB satisfies
M 2 + tM + t2I = 0 and thus (AB)3 = t3I; then exclude r ≥7 item by item according to
Dickson classification, and check Gt′ = SL2, |Gt| = p(p2 −1)r, scalar kernel size 2r or r;
finally check the six exceptions of Table 4.1 with the ten primes of Table 4.2.
The seventh item, read Section 5.1, confirm that the equality class of Perron dimension
dj of SU(2)k is only j and k −j, tr N1 = 0, tr Nk−1 = 2, so σ(1) = 1, and then fix all
labels along the path graph distance; compare the k = 1, . . ., 9 automorphism numbers
in Table 5.1. The eighth item, read Sections 5.2 to 5.4, review all counts of rank 4 and
rank 5 in the order of ”Legal table enumeration −difference set −bad set lower closure
−orbital merging”, especially check Table 5.2, Table 5.3, Table 5.4 and the six minimal
eight-coordinate sets in Appendix D. After all eight items are passed, read the open issue
status in Table 6.1 and confirm that there is no mixing of resolved, partially resolved,
and still open categories.
In addition to the list, there is a general principle: if any value in this article is
inconsistent between the main text and the reading account book, the recalculation script
and complete enumeration record attached to the manuscript should prevail, and the
inconsistency should be regarded as an error to be investigated rather than as room
for explanation. The boundary between handwritten proofs and finite enumerations is
marked in Table C.2, and readers should not read the ”mismatch 0” of finite enumerations
as a replacement for handwritten proofs, nor should they read handwritten proofs as
automatic coverage of a larger finite range.
Appendix G Frequently asked questions and item-by-item in-
structions
The following ten paragraphs are written in the order of ”question −answer” for the
questions that readers are most likely to have, but they are always in declarative sentences
and do not use question marks. Explain only one logical point in each paragraph to avoid
mixing different evidence types together.
1. Whether Theorem 3.1 conflicts with Theorem 3.2. There is no conflict between
the two: Theorem 3.1 shows that as long as one off-diagonal coordinate is missing, any
diagonal linear functional is not enough to uniquely determine it; The premise of Theorem
3.2 is that all off-diagonal coordinates have been disclosed, and only at most two diagonal
coordinates are missing. The former gives necessary conditions (non-diagonal coordinates
must be fully open), and the latter gives sufficient and necessary weight conditions after
the necessary conditions are met. The two together form the complete boundary of ”a
46
linear functional plus coordinates”. If someone reads Theorem 3.2 as ”any omission can
be compensated by weighting”, that is missing the premise of Theorem 3.1.
Second, the sufficiency of Theorem 3.2 proves why covering reflection-type blocks.
Show that starting from SD + DS + D2 = 0, there is no assumption that S is a diagonal
matrix. When |K| = 2 and both pairs of corner elements change, there are two situations:
Sij̸ = 0 and Sij = 0: when Sij̸ = 0 the orthogonal equation forces dj = −di and
Sjj = −Sii, the observation difference is di(wi −wj), it is non-zero as long as the weights
are unequal; Sij = 0 When the squares of the two pairs of corner elements are both 1, it
becomes a comparison of four signed sums. The reflective block belongs to the Sij̸ = 0
case, and the diagonal type belongs to the Sij = 0 case; both categories are covered and
there is no omission.
Third, Theorem 3.4 Why restrict p ≡1 mod 3 and p > 11. p ≡1 mod 3 guarantees
that there is a meaningless cubic unit root ω in Fp, so b = 2ω + 1 explicitly satisfies
b2 = −3; if p ≡2 mod 3, this method cannot be used to directly obtain b. p > 11
guarantees that any difference between eight symbols and ±1 ± 4 ± 6 is not divisible by
p: the maximum absolute value of these differences is 22, and the prime factors are only
2, 3, 5, 7, 11; when p > 11 p does not divide any difference. This restriction is not an
absolute obstacle to the nature of the proposition, but a condition for the applicability
of this explicit construction; whether there are homotypic families for smaller primes or
other congruence classes falls within the scope of question A.
4. Whether the use of Dickson’s classification exceeds the scope of citation. This
article refers to Dickson’s classification as a proven classical conclusion [1][2], and only
uses its list form: If the subgroup of PGL2(Fp) contains non-commutative pairs of order
r ≥7 and order 3, and is not in Borel or a dihedron, it can only be PSL2, PGL2 or
three small alternating groups; the element orders of the three small alternating groups
do not exceed 5, so they are excluded by r ≥7; p is a prime number so that the proper
subdomain type subgroup does not exist. No proof details of classification are used, nor
is it applied to the case where p is composite or where p is 2.
Five, why r ≤6 is exactly six exceptions. When r = 1 −t = 1, the Burau generator
degenerates into an elementary shear matrix, generating SL2; when r = 2 t = 1, the two
generators are involution and the product order is 3, generating S3; r = 3, 4, and 5 time-
images are the triangular group ∆(2, 3, 3) = A4, ∆(2, 3, 4) = S4, ∆(2, 3, 5) = A5, and
they are exactly these three groups because they contain corresponding order elements;
when r = 6 t2 + t + 1 = 0, the two generators share the characteristic line (1, t + 1), falls
in Borel and generates the Frobenius group Cp ⋊C6. r ≥7 After ∆(2, 3, r) becomes a
hyperbolic infinite group, finite field subgroup classification becomes a necessary tool, so
r = 6 and r = 7 is the real dividing line between methods.
Sixth, why the order calculation of r = 3 and r = 4 requires length congruence. When
r = 3, det = 1 requires the word length m ≡0 mod 3; in A4/ V4 ∼= C3, the two generators
have the same class, so the word projection of m ≡0 falls on V4, giving |H| = 8, and
then obtained by det image order 3 |G| = 24. When r = 4, det = 1 requires m ≡0
mod 4, especially m is an even number; A, B are all odd-permuted 4−cycles in S4, and
the even word length falls in A4, so |H| = 24, and then we get from det image order 4
47
|G| = 96. Both places use the fact that ”word length determines the determinant” rather
than relying on enumeration group elements.
7. Why the proof of r = 5 cannot directly use the length arguments of r = 3 and
4. When r = 5, the images of A and B in A5 are 5−cycles, and 5−cycles are even
permutations; A5 is a simple group, without non-trivial Abelian quotient, and length
congruence cannot suppress the projection image of H to a proper subgroup. This article
uses the projection image of ”Gt′ as A5, and the kernel can only be ±I. If the kernel is
trivial, then A5 is embedded in SL2, but SL2 has only one second-order element −I and
A5 has 15 This contradiction of ”a second-order element” leads to the kernel non-trivial,
Gt′ order 120, and then |G| = 600. This is an independent path of proof that does not
rely on the length argument.
8. Theorem 5.1 Why can’t we just rely on Perron dimension. The Perron dimension
only limits the automorphism to at most exchanges j and k −j, and cannot exclude
exchanges 1 and k −1; if this pair of exchanges is not excluded, a large number of false
candidates will be left.
To exclude it, use the trace of the multiplication matrix: tr
N1 = 0 and tr Nk−1 = 2. Similar matrices must have the same trace, so 1 cannot map to
k −1. After fixing 1, N1 is the path graph adjacency matrix. The path automorphism
is uniquely determined by the distance to 0, and all labels are fixed. Each of the three
invariants takes one step and is indispensable.
9. Why can the total weight W reduce the threshold and whether it is universal.
W is the integer sum of all free coordinates, which stratifies legal tables according to
weight; cross-layer table pairs are automatically separated by W, and only table pairs
in the same layer need to be distinguished by coordinates, so the determinate set condi-
tion after merging W becomes weaker and the threshold decreases. The discriminating
power of W comes from its simultaneous summary of all 20 coordinates, rather than the
local information of a single coordinate. Whether it continues to reduce the threshold at
higher ranks, and whether the decline increases with rank, this article only gives accurate
readings for ranks 4 and 5, and cannot be extrapolated to rank 6. The joint thresh-
old of general global quantities (such as traces, fixed spatial dimensions, several linear
functionals) belongs to the problem C.
10.
How to distinguish between ”limited enumeration proof” and ”inference to a
larger range”. This article limits the finite enumeration conclusion to its domain: all
legal tables of ranks 2 to 5, the Ωenumeration of q ≤7 and n ≤4, 14 counterexample
primes of p ≤139, four Burau parameter examples, and k ≤9 of SU(2)k Automorphism
number. These conclusions are complete proofs in finite fields, because the candidate
and coordinate subsets are exhausted one by one, and are consistent with the replicas
accompanying the manuscript. However, they cannot automatically deduce counts of rank
6, nor can they automatically deduce criteria for arbitrarily large q. The handwritten
proofs in Sections 3.1 −3.4 and Section 4 are valid for all parameters, and the machine
inspection is only circumstantial evidence. Separating the two types of evidence is the
premise for the strength of all conclusions in this article.
48
Appendix H Term Index
Symmetric orthogonal matrix: a finite field matrix that satisfies ST = S and S2 = I,
denoted as Ωn(q). The upper triangular coordinate set En contains n(n + 1)/ 2 coordi-
nates. The diagonal linear functional Lw(S) = P wi Sii only reads diagonal coordinates;
when T contains all non-diagonal coordinates and the missing diagonal set is K, (T, Lw)
is called a mixed observation. Signed subsets and mappings refer to ε ∈{±1}K 7→P
wi εi; Theorem 3.2 shows that when |K| ≤2 it is injective, which is a necessary and
sufficient condition for mixed observations to be injective.
Reduced Burau representation: the two-dimensional representation of the three-strand
braid group B3 on Fp, sending σ1 and σ2 to A = [[−t, 1], [0, 1]] and B = [[1, 0], [t, −t]]
respectively. Gt is a full image, Pt is a projected image, r = ordp(−t). The Dickson
classification is a subgroup classification of PGL2(Fp). The determinant fiber refers to
the set of elements in Gt after fixing the det value; the scalar core Zt refers to the set of
scalar matrices in Gt.
Legal fusion table: 0/1 ternary function N k
ij on the label set {0, . . . , r−1} that satisfies
the four axioms of unitary, commutative, self-dual and integer combination. The set of
free coordinates Cr is a ternary multiset on {1, . . . , r −1} with cardinality C(r + 1, 3).
The total weight W(N) is the number of non-zero free coordinates; the determined set
D makes N 7→N|D injective on the legal table set; W−determines the set such that
N 7→(N|D, W(N)) is injective. The automorphism group Aut(N) is a zero-preserving
permutation group that preserves the fusion rule; the rigid label table refers to the table
of | Aut | = 1. The SU(2)k table is a special kind of legal table whose Perron dimension
dj and multiplicative matrix Nj are the spectral tools of Theorem 5.1.
Appendix I Recalculations, Readings and Hashes
Three recalculable materials for this article are submitted with the manuscript: the
recalculation script recheck −QRQ.py, the reading account book readings −QRQ.csv,
and the readings−theorem correspondence of Table I.1. All three are pure standard
library implementations. The output of ALL PASS on the last line of the script means
passing; each line of the reading ledger is marked with its corresponding theorem number,
and readings without corresponding theorem are not recorded.
49
Table I.1. Correspondence between readings and theorem
Reading
value
Correspondence
theorem
pronunciation
Seven groups of
(n, q) full enumer-
ation to determine
the pair
Total pairs 115,288;
identified 2,903; item-
ized mismatch 0
Theorem 3.2
Theorem 3.3
For (2, 3), (2, 5), (2, 7), (3, 3), (3, 5), (3, 7),
(4, 3)exhaustivelyΩand all(T, w), determine the
injectivity pair by pair and compare it with the crite-
ria one by one
Exhaustive list
missing no more
than two diagonal
coordinates
—Ω3(11)—= 244;
Total pairs 74,536;
True 7,601; Prediction
7,601; Mismatch 0
Theorem 3.2
Theorem 3.3
n = 3, q = 11 Exhaustively enumerate all 56 coordi-
nate sets and 1,331 weights of —K—≤2, and check
the injectivity and prediction pair by pair
Multi-component
amplitude cancella-
tion counterexam-
ple family
p ≡1 mod 3 and
13 ≤p ≤139: 14/14
holds; mismatch 0
Theorem 3.4
Find b2 = −3 for the 14 prime numbers one by one,
verify that the two matrices are symmetrical, the
squares are unit matrices, the same but not diagonal,
Lw = 0 and the eight sign sums are different from
each other
Four Explicit Bu-
rau Parameter
Examples
—G2—:26, 208/ 39,
168/ 600/ 42; Scalar
core: 12/ 16/ 10/ 1;
Determinant fiber: 2,
184/ 4, 896/ 120/ 7
Theorem 4.1
Theorem 4.2
Theorem 4.3
Theorem 4.4
Synthesis of closure groups in BFS based on reduced
Burau generators, statistical group order, scalar
matrix number and determinant like fibers
SU(2)k Automor-
phism number
k = 1..9
1,1,1,2,1,2,1,2,1; odd
numbers are all 1
Theorem 5.1
For k = 1..9, enumerate label substitutions one
by one and verify that the full fusion coefficient is
maintained. The odd orders are all rigid
Rank 2 to 5 legal
tables, orbits and
W−deterministic
sets
Table 2/ 6/ 22/ 132;
Class 2/ 3/ 6/ 10;
Rank 4 W−deter-
minate set 308 (min-
imum 5); Rank 5
W−determinate set
219,260 (minimum 8)
Theorem 5.2
Theorem 5.3
Theorem 5.4
Enumerate the legal masks of related equations and
merge them according to the Sr orbit; mark the W−
determined set on the 2M subset grid and do the
closure count
File: recheck −QRQ.py; content: This recalculation script; SHA256 first twelve digits:
ef90062a967c. File: readings−QRQ.csv; content: This article reads the ledger; SHA256
first twelve digits: 6ef51b8e13d1.
The hash takes the first twelve digits of SHA256 and can be changed by changing one
word, so it can be used to check whether the delivery and the replica are the same version.
The values in Table I.1 are output by the actual running of the script and are not filled
in by hand; any assertions not covered by the script will not appear in this table.
The following items are arranged in the order of first appearance in the text, and the
serial numbers are consistent with the square brackets in the text; each item is a publicly
available publication.
50
