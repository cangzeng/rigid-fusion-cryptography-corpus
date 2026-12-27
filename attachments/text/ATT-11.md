Rigid Fusion Cryptography K - Four-Coordinate
Thresholds, Distance Boundaries and Complete
Rank-Six Classification
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 27, 2026
Abstract
This paper determines sharp four-coordinate thresholds, distance boundaries,
and a complete classification of rank-six commutative self-dual fusion tables. On
the matrix side, the minimal number of diagonal linear functionals needed to dis-
tinguish symmetric orthogonal matrices is shown to depend only on the size of the
omitted diagonal set, not on the ambient dimension. For two omitted coordinates
the threshold is 2 at p = 3 and 1 for p ≥5. For four omitted coordinates it is 4
at p = 3 and 2 for every prime p ≥5; the lower bound at p = 3 is a linear-algebra
kernel argument, while the p ≥5 lower bound combines a quadratic-character
product-set theorem with an explicit two-point-block obstruction. For three omit-
ted coordinates and p ≡1 (mod 4) every single functional fails, and at p = 3 the
full threshold is the number of omitted coordinates. On the distance side, every
injective mixed coordinate-and-scalar observation code still has minimum Ham-
ming distance one, because a single flip of one off-diagonal coordinate is invisible to
all diagonal functionals; the diagonal subcode distance is given exactly by signed
subset sums, and a counting argument over hyperplanes shows that full diagonal
distance is attainable once p ¿ ℓ(3n −1). The rank-six classification is complete:
there are exactly 1,230 labeled legal fusion tables, forming 20 isomorphism classes
under S5. Their automorphism groups fall into exactly six isomorphism types, and
the tensor-product subfamily contains six classes and 570 labeled tables, leaving
fourteen new classes and 660 labeled tables. All enumeration claims are separated
from hand proofs and accompanied by explicit masks, orbit sizes, and checks.
Keywords: symmetric orthogonal matrix; missing coordinates; minimum linear func-
tional function; quadratic characteristics; fusion table; rank six complete classification;
automorphism group; Hamming distance
1
1
Introduction
Whether limited visible information can uniquely restore a complete object is the
most direct interface between cryptographic arguments and finite structure theory. The
upper triangular coordinates of the symmetric orthogonal matrix S (satisfying ST = S
and S2 = I) constitute a set of natural observations; after the partial coordinates are
disclosed, the fiber size, minimum definite set and noisy error correction capability are
all determined by the selection of the missing coordinate set K and the public linear
functional function.
The fusion table moves the same rigid problem to the algebraic
object: the label set and the structural constant N k
ij ∈{0, 1} form a finite table under
the four axioms of unitary, commutative, self-dual and associative laws, and the count
of observations or isomorphisms corresponds to its symmetry. The two types of objects
share the same decomposition mechanism: decompose differences into disjoint standard
blocks, turn uniqueness into independence of block amplitudes, and turn obstacles into
quadratic characteristic identities or finite orbit stabilizer calculations on finite fields.
Several infrastructures have been established in this series. There are two coordinate
criteria on the symmetric orthogonal matrix side, a single scalar classification missing
three diagonal coordinates, and an amplitude block criterion for any missing set; the
minimum distance of known coordinate codes on the noisy side is always one, and the
distance between mixed scalar codes is at most the number of scalars; the fusion of
known low-rank table counts on the side, the rank-six tensor product subfamily including
twelve label tables and six isomorphism classes, and the SU(2)k automorphism group
classification of all k. At the same time, the four boundaries are still clear: the precise
number of minimum functional functions when four diagonal coordinates are omitted has
not yet been determined; when the size of the omitted coordinate set is larger than four,
it has not been clearly stated whether the minimum functional function only depends
on the omitted number; whether the total distance of noisy observations and the scalar
channel distance can be accurately characterized has not yet been completed; the total
set count, the total number of isomorphism classes and the automorphism group types
of the rank six table have not yet been closed.
Omitted set K
Two-point
block pairs
Quadratic char-
acter product set
Threshold mp
Figure K.1. Four-coordinate lower bound: two-point blocks generate a product-set
obstruction, which forces a second scalar functional for every prime p ¿= 5.
This article owes readers four debts. The first step is the dimensionality reduction
of the missing set and the four-coordinate exact threshold. This article proves that the
minimum number of generic functions only depends on the number of missing coordinates;
gives a complete threshold for missing two coordinates; proves that when modulo four is
one, any three or more missing coordinates require at least two scalars; proves through
the quadratic characteristic product set theorem that when modulo four is three and
p ≥19, Cp · Cp is exactly Fp× without ±1, so that any single scalar functional fails when
2
four coordinates are missing; then an explicit two-row weight matrix is used to avoid all
four types of block family collisions for all odd primes except p = 7, and p = 7 is directly
verified with another set of explicit weights. This gives the complete threshold for missing
four coordinates: four when p = 3 and two when p ≥5.
The second stroke is the exact negative boundary of noisy observations. If the error
can occur at any public coordinate, this paper proves that as long as all non-diagonal
coordinates are public and the observation is injective, the minimum Hamming distance
of the code is always one: the distance between the identity matrix and a matrix that only
changes the first diagonal element to negative one is one, and two symmetric orthogonal
matrices that only differ by one non-diagonal coordinate give the same distance of one
neighbor. In particular, no multiple diagonal scalar functionals can lift the total distance
above two, and coordinate observations are completely incapable of correcting or detecting
an error under the noisy model. If the error only occurs in the scalar channel, this article
gives the exact signed subset and formula of the diagonal subcode distance, and proves
that when p > ℓ· 3n there are ℓscalar functionals whose diagonal subcode distance is
exactly ℓ.
The third stroke is the complete classification of the rank six fusion table.
There
are a total of C(7, 3) = 35 free coordinates, and direct traversal needs to check about
3.44 × 1010 candidates. This article uses complete constraint enumeration to complete
the full solution count: the number of legal tables from rank two to rank six is 2, 6, 22,
132, 1230; direct axiom review of 1230 tables one by one, and then merged according to
S5 orbits, obtained exactly 20 isomorphic classes; the orbit size distribution is 120 six
categories, 60 four categories, 40 three categories, 30 four categories, 20 one category, 5
two categories. There are exactly six types of automorphic groups: trivial group, second-
order group, third-order group, Klein quaternary group, S3 and S4.
The maximum
automorphism order is 24, and all 12 element-order distributions correspond to the group
types one-to-one.
The fourth stroke is the precise location of the tensor product boundary. The tensor
product of rank two and rank three tables gives 6 isomorphic classes, whose S5 orbital
union contains exactly 570 tables; among the 20 classes fully enumerated, the remaining
14 classes and 660 tables do not belong to the tensor product subfamily. There are a total
of 6 rigid classes in the rank six complete set, one of which is SU(2)5, and the remaining
5 are not SU(2) tables; the tensor product subfamily contributes 4 of the rigid classes,
and the other 2 rigid classes are outside the subfamily. Automorphisms of order three,
six and twenty-four, as well as third-order groups and automorphism groups of type S3
and S4, appear only in these 14 new classes. Rank six counting and group types are thus
completely closed.
The proofs of this article continue to be strictly layered with limited readings. Propo-
sitions involving any prime number or any missing number are given a complete hand-
written proof; all block family checks of four-coordinate weights are written as a finite
classification table and expanded in Appendix B; the full count of rank six is given by
a complete constraint enumeration.
Each output table is reviewed by direct symme-
try, unitary and associative laws, and the final readings are checked item by item with
the duplicates attached to the manuscript. Table 1.1 gives the location, type and core
3
dependencies of the twelve theorems for easy checking one by one.
Table 1.1. Position, type and dependence of twelve numbered theorems
The following is a one-by-one comparison: ”Number, theme, type, core dependencies”.
Theorem 3.1 ; The missing criterion only depends on the number of missing coordi-
nates; Proved; Block decomposition and coordinate restrictions
Theorem 3.2 ; Complete threshold missing two coordinates; Proved; Signed sum and
two-point block
Theorem 3.3 ; Arbitrarily many missing obstacles when modulo four is one; Proved;
Three-coordinate obstacles and subset restrictions
Theorem 3.4 ; Set of quadratic characteristic products modulo four to three; Proved;
Characteristic sums and elliptic curve Hasse bounds
Theorem 3.5 ; Single scalar universal obstacle with missing four coordinates; Proved;
Theorem 3.3, 3.4 and symbolic relations
Theorem 3.6 ; Exact threshold for missing four coordinates; Proved; Explicit two-row
weights with p = 7 Witness
Theorem 4.1 ; The total distance of mixed observations is always one; Proved; Non-
diagonal coordinate flip pair
Theorem 4.2 ; scalar channel diagonal subcode distance formula; Proved; signed subset
sum
Theorem 4.3 ; Existence threshold of diagonal distance ℓ; Proved; Hyperplane union
count
Theorem 5.1 ; Rank six total counting and 20 isomorphism classes; Measured; Complete
constraint enumeration and orbital merging
Theorem 5.2 ; Classification of six types of automorphic groups of rank six; Measured;
Element order distribution and group theory determination
Theorem 5.3 ; bounds of six and fourteen new classes of tensor products; Measured;
orbital union and decomposability screening
2
Objects, symbols and basic criteria
This section has fixed full-text symbols.
Unless otherwise specified, q is an odd
prime power, p is an odd prime number, Fq is a q element finite field, and Fq× is
its multiplicative group. Ωn(q) represents the set of all n × n matrices S that satisfy
ST = S and S2 = In. The upper triangular coordinate set of the matrix is denoted
4
as En, which contains n(n + 1)/ 2 coordinates; the diagonal coordinate set is denoted
as Dn, and the non-diagonal coordinate set is denoted as On. The public coordinate
set T is a subset of En; the missing diagonal set K = {i : T does not contain (i, i)},
denoted as m = |K|.
If ℓdiagonal linear functionals are additionally disclosed, the
weight matrix is recorded as W = (w1, . . . , w(ℓ)) ∈Fℓ×n
q
, and the observation mapping is
ΦW(S) = (S|O, Lw1(S), . . . , Lw(ℓ)(S)), where Lw(S) = P
i wi Sii.
Define mp(n, K) as: the minimum number of diagonal scalar functionals ℓrequired to
make ΦW injective on Ωn(p); here T includes all non-diagonal coordinates and includes
all diagonal coordinates except K. If T also misses some non-diagonal coordinates, then
the situation is separately recorded as having non-diagonal missing. Theorems 4.1 and
3.5 do not mix the two calibers. Alignment subclass problem, denoted Cp = {c ∈Fp× :
χp(1 −c2) = 1}, where χp is a quadratic feature, χp(0) = 0; equivalently, there exists
s ∈Fp× so that c2 + s2 = 1. The set Cp is closed with respect to taking negation.
The established amplitude block criteria of this series are the starting point of this
article and are restated below. Fixing the off-diagonal layer A, the decomposition of
the type Theorem 3.1 reduces the differentiation within the fiber to independent sign
flips on a number of mutually disjoint admissible blocks; there are exactly four types of
admissible blocks: single-point blocks, two-point blocks of parameters c ∈Cp, non-trivial
equal parts bipartite blocks of parameters c ∈Cp and orthogonal matrices O, and their
disjoint unions. If the missing diagonal set is K, then ΦW is injective if and only if for
each family of pairwise disjoint admissible blocks C1, . . ., Cm in K, and for each set
of fixed block parameters, signed amplitudes and maps (ε1, . . . , εm) 7→P εr αr(Cr) is
injective on {±1}m, where αr(Cr) = P
i∈Cr wi uCr,i is the weighted sum of the block
datum diagonal vectors. The amplitude of a single-point block is wi; the amplitude of a
two-point block is c(wi −wj); the amplitude of a bipartite block with d vertices on both
sides is c(P
U w −P
V w). All threshold theorems in this article use this criterion as the
only entrance.
One side of the fusion table is defined by four axioms. The label set of rank r is
I = {0, 1, . . . , r −1}, 0 is unitary; the function N : I × I × I →{0, 1} satisfies: (i)
N k
0j = 1 if and only if j = k; (ii) exchange N k
ij = N k
ji; (iii) Self-dual symmetry, that
is, N k
ij is invariant to all permutations of the three indicators; (iv) Integer combination
N m
ij N l
mk = N m
jkN l
im is true for all summed indicators. The free coordinates are a ternary
multiset {i, j, k} satisfying 1 ≤i ≤j ≤k ≤r −1, and the number is C(r + 1, 3); the free
coordinates of rank six have exactly 35 bits. Two legal tables are isomorphic if there is
a 0-preserving permutation σ ∈Sr−1 such that N k
ij = N ′σ(k)
σ(i)σ(j); the automorphism group
Aut(N) is all such σ. For the rank r table, the orbital size and automorphism order
satisfy |Sr−1|/ o = | Aut(N)|, so rank six has o = 120/ | Aut(N)|.
Finally, fix the finite field lemma. For odd prime numbers p and t ∈Fp, the quadratic
characteristic sum satisfies P
x∈Fp χ(x2 −a2) = −1 (a̸ = 0). This article also uses the
cubic characteristics defined when t2̸ = 1 and E(t) = P
x∈Fp χ(x(x −1)(x −t2)) in
Theorem 3.4. Since x(x −1)(x −t2) has three mutually different zero points 0, 1, t2,
the curve y2 = x(x −1)(x −t2) is an elliptic curve defined on Fp; by Hasse Bound,
#E(Fp) = p + 1 + E(t) satisfies |E(t)| ≤2√p. The elementary statement of this world
can be found in the literature [13].
5
2.1
Counting of free coordinates and associative law equations
The free coordinate counts of the rank r table are as follows. The non-trivial index is
from 1 to r −1, and the self-dual symmetry makes N k
ij only rely on the ternary multiset
{i, j, k}; the number of multisets that can repeatedly take 3 from r −1 indicators is
C((r −1) + 3 −1, 3) = C(r + 1, 3). The free coordinate used in this article is exactly the
triple 1 ≤i ≤j ≤k ≤r −1, and the count is C(r + 1, 3). The column and row of unit
0 are fixed by axiom 1 and do not enter free variables. The associative law expands the
quadruples i, j, k, l ∈{1, . . . , r −1} and the intermediate index m ∈{1, . . . , r −1} one
by one. The equation to be checked is calculated as a group of (r −1)4 according to the
quadruple; the two sides of each quadruple are related to the intermediate index m The
products and sums of are written as integer expressions and checked for equality. Table
2.1 gives the number of free coordinates, the number of quadruples and the number of
expansion terms from rank two to rank six.
Table 2.1. The number of free coordinates, the number of associative quadruples and the
number of expansion terms of rank r
Rank r
Number of free
coordinates
C(r + 1, 3)
Associative
quadruple
number (r−1)4
Number of
equation
groups
Number of expansion items of intermediate
indicators
2
1
1
1
1
3
4
16
16
16
4
10
81
81
81
5
20
256
256
256
6
35
625
625
625
Taking rank six as an example, the 35-bit free coordinates give 235 ≈3.44 × 1010
candidates; each group of 625 combination law equations includes the sum of intermediate
indicators. Complete constraint enumeration writes the condition that each sum is equal
to the same integer as the product count of both sides with respect to the intermediate
index m and checks them one by one; the enumerator does not prune the table a priori and
only relies on axioms and blocking clauses, so the completeness of the count is confirmed
after all candidates have been checked and eliminated.
3
Dimensionality reduction of the number of missing coordi-
nates and accurate threshold of four coordinates
This section proves that: the minimum number of functional functions only depends
on the number of missing coordinates; the known conclusions of missing one, two, and
three coordinates and the new threshold of missing four coordinates together constitute
the complete table of m ≤4. The core difficulty lies in the single-scalar impossibility and
double-scalar explicit construction of m = 4.
6
Coordinate code: d = 1
Diagonal sub-
code: signed sums
Full diagonal distance
Off-diagonal
flip is invisible
Exact support formula
Attainable when
p > ℓ(3n −1)
Theorem 4.1
Theorem 4.2
Theorem 4.3
Figure K.2. Distance boundaries split into three layers: coordinate code, diagonal subcode,
and full diagonal-distance existence.
3.1
Missing number reduction
Theorem 3.1 (Number reduction of omission criterion, L3, Proved) Let n ≥
m ≥1, K ⊆{1, . . . , n} and |K| = m. Then for any odd prime power q, mq(n, K) =
mq(m, {1, . . . , m}). In other words, when all off-diagonal coordinates and K external
diagonal coordinates are disclosed, the minimum number of diagonal scalar functionals
only depends on the size of K and has nothing to do with the positions of n and K.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. Take the bijection φ : K →{1, . . . , m}, and complement all vertices outside K
into unit blocks. For any two matrices S, S′ ∈Ωn(q) that share all public coordinates,
the diagonal support of their difference S −S′ completely falls within K, and the off-
diagonal coordinates are all zero; the reason is that the off-diagonal coordinates are
public, and S, S′ takes the same off-diagonal layer A.
According to the basic block
criterion, the nonhomogeneity within the fiber consists of the sign flips on a number of
disjoint admissible blocks within K. The reference vector of each block is only supported
on the coordinates of the block; the parameter c in the block definition only takes c ∈Cq
and has nothing to do with n. If the observed values of the two matrices are the same,
the difference is only reflected in the diagonal sign flip on K, so limiting S, S′ to the
coordinates of K and filling in the appropriate unit blocks, we get two matrices with the
same observations in Ωm(q), which is equivalent to ΦW not being injective on Ωm(q). In
turn, any admissible block family within K can be realized by direct sum on n coordinates:
put the block family on K and the unit block outside K, and the resulting matrix still
belongs to Ωn(q). Both sides are necessary and sufficient conditions for each other, so
mq(n, K) is equal to mq(m, {1, . . . , m}). Certification completed.
The practical value of Theorem 3.1 is that to study the omission threshold of any n,
we can only study the case of m × m, and only need to examine the family of admissible
blocks that do not intersect in K. In the following, all thresholds for m = 2, 3, and 4 are
7
fixed to K = {1, . . . , m}; for m ≥5, only general upper and lower bounds are given, and
no longer depend on the size of n.
3.2
Complete threshold for missing two coordinates
Theorem 3.2 (Two-coordinate minimum generic function, L2, Proved)
Let
n ≥2, |K| = 2. Then mp(n, K) = 2 when p = 3; mp(n, K) = 1 when p ≥5.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. From Theorem 3.1 we only need to consider m = 2. When p = 3, the four diagonal
symbol vectors need to be mapped to F ℓ
3 by ℓscalar functionals; ℓ= 1 has only 3 image
values and the domain has 4 points, so it is impossible to be injective; ℓ= 2 It is obviously
feasible to directly read out the two missing coordinates, so m3 = 2. Take w = (1, 2)
when p ≥5. The four signed sums of two single-point blocks are ±1 ± 2, that is, 3, 1,
−1, −3; they are different under p ≥5 (the difference between any two is one of 2, 4, or
6, and when p = 5, 5 is not divisible by 2, 4, 6). The amplitude of the two-point block
is c(1 −2) = −c, c ∈Cp is a non-zero element, so it is non-zero. The admissible block
family in K has only two single-point blocks and one two-point block. Both types of
conditions are satisfied, and the basic criterion Φw is injective; then mp ≤1, and mp ≥1,
so mp = 1. Certification completed.
3.3
The common obstacle of missing any number of arbitrarily many things
in Module 4 is one
Theorem 3.3 (Universal two lower bounds modulo four to one, L2, Proved)
Let p ≡1 mod 4, n ≥3, K ⊆{1, . . . , n} and |K| ≥3. Then for any single diagonal
linear functional w, Φw is not injective on Ωn(p); therefore mp(n, K) ≥2.
[Proved]
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proof. Pick any three points K0 = {i, j, k} in K, and the remaining missing coordinates
are fixed to the public.
If a single scalar functional w is injective on all K, then it
must also be injective on sub-fibers that flip only three coordinates within K0 and keep
the remaining coordinates unchanged; these flips correspond to exactly three single-point
patches on K0. The amplitudes of the three single-point blocks are wi, wj, wk; by the basic
criterion, they must satisfy: the eight signed sums εiwi +εjwj +εkwk are pairwise different,
8
and for all pairwise different indicators, they have with all c ∈Cp c(wa−wb)̸ = ±wc. These
are exactly the two conditions for missing the three-coordinate single scalar criterion.
The existing three-coordinate classification shows that when p ≡1 mod 4, for any three
weights, the product of the three quadratic features corresponding to the amplitudes of
the three edges is always equal to χp(−1) = 1, and for three edges to be feasible at
the same time, all three features must be −1, which is a contradiction. Therefore, the
restriction to K0 has failed, and w cannot be injective on all K. Therefore, any single
scalar is impossible,mp(n, K) ≥2. Certification completed.
Theorem 3.3
shows that the obstacle modulo four to one does not disappear as the
number of omissions increases; it is independent of the four-coordinate universal lower
bound given by Theorem 3.5 later: Theorem 3.3 only covers p ≡1 mod 4, and Theorem
3.5 is true for all odd prime numbers.
3.4
Quadratic characteristic product set modulo four to three
The core number theory fact of the four-coordinate obstacle is: when modulo four is
three and p ≥19, the product of any two elements in Cp can take all non-zero elements
except ±1. This fact makes the collision of the amplitudes of the two sides inevitable.
Theorem 3.4 (Quadratic Characteristic Product Set Theorem, L3, Proved)
Let p be an odd prime such that p ≡3 mod 4 and p ≥19. Remember Cp = {c ∈Fp× :
χp(1−c2) = 1}. Then the multiplication set Cp ·Cp is exactly equal to Fp ×\{1, −1}, and
the quotient set Cp/Cp is equal to Fp×.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. The proband ±1 is not in the product set. If a, b ∈Cp and ab = 1, then b = a−1,
then 1 −b2 = (a2 −1)/ a2 = −(1 −a2)/ a2; because p ≡3 mod 4 when χp(−1) = −1, we
get χp(1 −b2) = −χp(1 −a2) = −1, which is contradictory to b ∈Cp. In the same way,
if ab = −1, then b = −a−1, χp(1 −b2) = χp(1 −a−2) = χp(a2 −1) = −χp(1 −a2) = −1,
which is a contradiction. Therefore Cp · Cp ⊆Fp × \{±1}.
Reconfirmation discontains. Fixed t ∈Fp × \{±1}, let N(t) = #{(a, b) ∈Cp × Cp :
ab = t}. Write b = t/a, then N(t) is the number of a that satisfies a ∈Fp × \{±1, ±t}
and χp(1 −a2) = χp(1 −t2/a2) = 1. Expand using indicator function, first calculate the
global sum
R = P
a∈Fp×(1 + χp(1 −a2))(1 + χp(1 −t2/a2)).
The four expansion terms are: P
a̸=0 1 = p −1; P
a̸=0 χp(1 −a2) = 0 (because the
global sum is 1 and a = 0 is 1); P
a̸=0 χp(1 −t2/a2) = 0 (substitute b = t/a into the same
sum); the cross term is P
a̸=0 χp(1−a2)χp(1−t2/a2). Using χp(−1) = −1, the cross term
9
is equal to −P
a̸=0 χp((a2 −1)(a2 −t2)). Let x = a2, note that for x ∈Fp× we have
P
a̸=0 f(a2) = P
x∈Fp×(1 + χp(x))f(x). then
P
a̸=0 χp((a2 −1)(a2 −t2)) = P
x̸=0(1 + χp(x))χp((x −1)(x −t2)).
The first term is P
x∈Fp χp((x −1)(x −t2)) −χp(t2) = −1 −1 = −2, and the second
term is E(t) = P
x χp(x(x −1)(x −t2)).
Therefore, the cross term is 2 −E(t).
So
R = (p −1) + 0 + 0 + 2 −E(t) = p + 1 −E(t).
Boundary deduction: When a = ±1, the first factor is 1, and the second factor is
1 + χp(1 −t2); when a = ±t, the second factor is 1, and the first factor is 1 + χp(1 −t2).
The total contribution of the four boundary points in R is 4(1 + χp(1 −t2))). Therefore
N(t) = (R −4(1 + χp(1 −t2)))/ 4 = (p −3 −4χp(1 −t2) −E(t))/ 4.
Since t2̸ = 0, 1, the cubic polynomial x(x −1)(x −t2) has three mutually different
zero points; the corresponding elliptic curve satisfies the Hasse bound |E(t)| ≤2√p.
So N(t) ≥(p −3 −4 −2√p)/ 4 = (p −7 −2√p)/ 4. When p ≥19, p −7 > 2√p
(equivalent to p2 −18p + 49 > 0, and 192 −18 · 19 + 49 = 68 > 0, and the quadratic
increases monotonically after p > 9), so N(t) > 0. Since N(t) is an integer, we get
N(t) ≥1. Then every t ∈Fp × \{±1} belongs to Cp · Cp. Combined with the first step,
Cp · Cp = Fp × \{±1}. Certification completed.
Reconfirm business set coverage.
To fix r ∈Fp × \{±1}, let M(r) = #{(a, b) ∈
Cp × Cp : a = rb}. Write a = rb, then M(r) is b that satisfies b ∈Fp × \{±1, ±r−1} and
χp(1 −b2) = χp(1 −r2b2) = 1 number. Let S = P
b̸=0(1 + χp(1 −b2))(1 + χp(1 −r2b2)).
The contribution of each point outside the boundary is one-quarter; the second factor at
b = ±1 is 1 + χp(1 −r2), the first factor at b = ±r−1 is 1 + χp(1 −r−2) = 1 −χp(1 −r2),
and the total contribution of the four points is 4, so M(r) = (S −4)/ 4. Expand S:
The constant term is p −1; the two linear characteristic sums are both 0 (the second one
is replaced by a = rb); the cross term C′ = P
b̸=0 χp(1 −b2)χp(1 −r2b2) = P
x̸=0(1 +
χp(x))χp((x −1)(r2x −1)). Because p ≡3 mod 4, the multiplication of two negative
signs is positive; the first part is −2 (supplement the term x = 0 χp(1) = 1 and use
mutually different zero-point quadratic characteristics and −1), and the second part is
recorded as E′(r) = P
x χp(x(x −1)(r2x −1)). So C′ = −2 + E′(r), S = p −3 + E′(r),
M(r) = (p −7 + E′(r))/ 4. When r /∈{±1}, the cubic polynomial has three mutually
different zero points, and the Hasse bound gives |E′(r)| ≤2√p, so p ≥19 when M(r) ≥
(p −7 −2√p)/ 4 > 0. When r = ±1 any b ∈Cp gives a = ±b ∈Cp, so the quotient set
covers all Fp×. Certification completed.
Table 3.1. Readings of Cp and the product set Cp · Cp on small prime numbers
p
p mod
4
|Cp|
|Cp · Cp|
Missing non-zero
element
Is it equal to Fp × \{±1}
7
3
2
2
1, 2, 5, 6
No
11
3
6
4
1, 5, 6, 10
No
19
3
8
16
1, 18
Yes
23
3
10
20
1, 22
Yes
31
3
14
28
1, 30
Yes
43
3
20
40
1, 42
Yes
Table 3.1 gives the direct reading of Theorem 3.4 starting from p = 19; p = 7 and
10
11 are exceptions, where the product set of p = 11 is missing 1, 5, 6, and 10 (complete
missing set), indicating that the threshold p ≥19 of Theorem 3.4 cannot be lowered
arbitrarily. Each column in the table is recalculated prime number by prime number by
the standard library recalculator accompanying the manuscript.
3.5
Single-scalar universal barrier missing four coordinates
Theorem 3.5 (Four-coordinate single scalar is impossible, L2, Proved) Let p
be any odd prime number, n ≥4, K ⊆{1, . . . , n} and |K| = 4. Then any single diagonal
linear functional w is not injective on Ωn(p); thus mp(n, K) ≥2.
[Proved]
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proof. Fixed K = {1, 2, 3, 4} by Theorem 3.1, and the four weights are abbreviated as
w1, w2, w3, w4. There are three situations.
Scenario 1: p ∈{3, 5, 7, 11}. The sixteen signed sums of four single-point blocks need
to map into the p elements of Fp; since 16 > p, there must be two signed vectors giving
the same sum, the condition has failed.
Case 2: p ≡1 mod 4. K contains any three-point subset. From Theorem 3.3, we know
that a single scalar is impossible.
Case 3: p ≡3 mod 4 and p ≥19. If the sixteen and two-by-two differences of the
four single-point blocks are not established, the conclusion has been established. Let
the sixteen sums below be different; then every difference wi −wj is non-zero, and any
equation of the form wi −wj = ±(wk −wl) will give a non-trivial signed relation, causing
the sixteen sums to collide. Consider the pairs {1, 2} and {3, 4}: if the ratio (w1 −w2)/
(w3 −w4) /∈{±1}, the quotient set given in the proof of Theorem 3.4 covers Cp/ Cp =
Fp×(p ≡3 mod 4, p ≥19), there exists c1, c2 ∈Cp such that c1(w1 −w2) = c2(w3 −w4).
So the amplitudes α = c1(w1 −w2) and β = c2(w3 −w4) of two disjoint two-point blocks
{1, 2} and {3, 4} satisfy α = β, and the signed sum α −β = 0 gives a collision. If the
ratio belongs to {±1}, then w1 −w2 = ±(w3 −w4), which itself is a non-trivial signed
relationship, is inconsistent with sixteen and pairwise. Both subcases lead to collisions
of certain family block amplitudes, so Φw is not injective.
Three cases cover all odd prime numbers. Certification completed.
The difference between Theorem 3.5 and Theorem 3.3 is worth noting: when modulo
four is three and p ≥19, three coordinates allow a single functional to exist, but all
four coordinates are suddenly prohibited; the obstacle comes from two mutually disjoint
two-point blocks, whose amplitude collisions are forced by the product set coverage of
Theorem 3.4. This mechanism persists at higher omission numbers, since any five-element
omission set contains a four-element subset.
11
3.6
Exact threshold for missing four coordinates
Theorem 3.6 (Four-coordinate complete threshold, L3, Proved)
Let n ≥4,
K ⊆{1, . . . , n} and |K| = 4. Then mp(n, K) = 4 when p = 3; mp(n, K) = 2 when p ≥5.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. By Theorem 3.5, mp(n, K) ≥2 on any odd prime number. Process p = 3 first.
Taking any ℓ≤3 diagonal scalar functionals, its coefficient matrix W is a linear mapping
from F 4
3 to F ℓ
3; due to 4 > ℓ, there is a non-zero vector v ∈F 4
3 in the kernel. Any v can
be written as the difference between two symbols coordinate by coordinate: if vi = 0,
take εi = ε′
i = 1; if vi = 1, take εi = −1, ε′
i = 1, because −1 −1 = −2 = 1; if vi = −1,
take εi = 1, ε′
i = −1, because 1 −(−1) = 2 = −1. Then there exists ε, ε′ ∈{±1}4
such that v = ε −ε′. Let S = diag(ε1, . . . , ε4), S′ = diag(ε′
1, . . . , ε′
4), and complement
the unit block embedding Ωn(3). The two share all non-diagonal zero coordinates, and
W(ε −ε′) = Wv = 0, so all diagonal scalar values are the same, and ΦW is not injective.
Therefore ℓ≥4; directly reading the four missing diagonal coordinates gives ℓ≤4, so
m3(n, K) = 4.
Process p ≥5 again. Define a two-row weight matrix W0, whose two rows are w1 =
(1, 2, 0, 0), w2 = (0, 0, 1, 3). For p ≥5 and p̸ = 7, W0 is injective for all four types of
maximal block families: the two coordinates of the sixteen sums of the four single-point
blocks are ε1 + 2ε2 and ε3 + 3ε4 respectively, in p ≥5 There are four mutually different
values below; the collision condition of a two-point block plus two remaining single-point
blocks boils down to c ∈Cp and several linear equations. The only possible exception
calculated pairwise is p = 5 or p = 7; when p = 5, the two-point block does not exist
because C5 is empty, but the four-point and other parts still exist, and their amplitude
vectors (3, −4), (−1, −2), (−1, 2) multiplied by c ∈F5 × \{±1} = {2, 3} are all non-zero;
the collision condition for pairing two two-point blocks is only possible in p = 5, because
C5 disappears when it is empty; the three amplitude vectors of the four vertex bisection
blocks are all non-zero under p ≥5. The complete family-by-family calculations are listed
in Appendix B Table B.1. When p = 7, take W1, and its two lines are (4, 5, 0, 1) and
(5, 5, 6, 2); for C7 = {2, 5}, it is directly verified that there is no collision with all four
types of block families. The check list is shown in Appendix B Table B.2. Therefore,
for all p ≥5, we have mp(n, K) ≤2; combined with Theorem 3.5, we get mp(n, K) = 2.
Certification completed.
The kernel argument for p = 3 shows that the information theoretic count 16 ≤27 is
not sufficient: the kernel of a linear map such that three scalars must still collide, the
true threshold is four. The two-line construction of p ≥5 shows that the four-coordinate
is stable to two on both sides of modulo four as three and modulo four as one, with no
remaining gap between single-scalar obstacles and dual-scalar feasibility.
12
3.7
Total list of thresholds with no more than four omissions
Merge Theorem 3.1, 3.2, 3.3, 3.5, 3.6 with the existing three-coordinate classification
to obtain the complete threshold table of m ≤4.
The m = 3 row in the table is
the established three-coordinate classification of the series, listed for comparison and
boundary; what is newly proved in this paper are the reduction row, the m = 2 row, all
three rows of the four-coordinate and m = 3’s modular four universal obstacles.
Table 3.2. Minimum number of generic functions mp(n, K) with missing number m ≤4
Missing
number m
p = 3
p = 5, 7 or
p ≡1 mod 4
p ≡3 mod 4
and p ≥11
Basis
1
1
1
1
Single point block non-zero weight
2
2
1(p ≥5)
1(p ≥5)
Theorem 3.2
3
3
2
1
Already have three-coordinate classification
4
4
2
2
Theorem 3.5, 3.6
The values of p = 3 and m = 4 in Table 3.2 are four; the remaining cells in the table
are given by explicit weights or nuclear arguments. The table shows that the dividing line
between missing four coordinates and missing three coordinates is completely different:
missing three coordinates require only one scalar when p ≡3 mod 4 and p ≥11, while
missing four coordinates require at least two scalars on any odd prime number; modulo
four to one, missing three coordinates already require two, and missing four coordinates
still only require two (p ≥5). Therefore, the four-coordinate threshold jumps on the
three side of modulo four and remains two on the side of modulo four.
Corollary 3.1 (the total omission threshold of p = 3)
For any n ≥1 and any
omission set K ⊆{1, . . . , n}, we have m3(n, K) = |K|.
[Proved]
What the label preserves. Which branch holds true under the set of pre-assumptions ”3.7
A total list of thresholds with no more than four omissions” How it is misread. Remove
the pre-assumptions and treat it as an unconditional conclusion.
Proof. The upper bound is given by directly reading out all |K| diagonal coordinates
within K. Lower bound: Suppose ℓ< |K|, restrict ℓscalar functionals to K, and obtain
a linear mapping F m
3 →F ℓ
3, where m = |K|; since m > ℓ, the kernel contains non-zero
vector v. Write vi as εi −ε′
i coordinate by coordinate: vi = 0 takes εi = ε′
i = 1; vi = 1
takes εi = −1, ε′
i = 1; vi = −1 takes εi = 1, ε′
i = −1. Complementing the unit block
and embedding Ωn(3), we get two matrices diag(ε) and diag(ε′). They share all diagonal
coordinates and all non-diagonal coordinates outside K, and ℓscalar values are the same,
so ΦW is not injective. So ℓ≥|K|. Certification completed.
Corollary 3.1 completely closes the threshold on the p = 3 side to all missing numbers;
it also shows that the p = 3 column of Table 3.2 is strictly linear: 1, 2, 3, 4 until |K|.
One side of p ≥5 is closed at |K| = 1, 2, and 4, and is closed at |K| = 3 by the existing
classification. The remaining unknowns are only concentrated in the cases of p ≥5 and
|K| ≥5.
13
3.8
Coordinate-by-coordinate verification of small prime single scalar search
The proof of Theorem 3.5 is structural and does not rely on exhaustive search; in order
to avoid mixing the exceptions of p = 7 and 11 with the situation of p ≡1, a single scalar
exhaustive search of small prime numbers is also included in the copy accompanying the
manuscript as an independent comparison.
Exhaustive search traverses all p4 weight
vectors w = (w1, w2, w3, w4) for each p, and it is judged to be feasible according to the
following criteria: the sixteen sum values of the four single-point blocks are different in
pairs; the six two-point blocks are different in pairs from the eight two-point blocks plus two
single points of all c ∈Cp; the three sets of two-point block pairs are all in The four sum
values under c1, c2 ∈Cp are different in pairs; the amplitude difference wa +wb −wc −wd
of the three groups of four-vertex bisection blocks is non-zero and the ratio of the two side
differences wa −wb and wc −wd is not in Cp · Cp. The criterion is consistent item by
item with the single scalar block condition in Theorem 3.5.
Table 3.3. Exhaustive search of small prime single scalar feasible weights
p
p mod
4
Number of
candidate
weights p4
number
of feasible
weights
Relation to Theorem 3.5
5
1
625
0
The sum of four single points is no longer enough
7
3
2401
0
Message count 16 > 7
11
3
14641
0
Message count 16 > 11
13
1
28561
0
Theorem 3.3 Restrictions
17
1
83521
0
Theorem 3.3 Restrictions
19
3
130321
0
Theorem 3.4, 3.5
23
3
279841
0
Theorem 3.4, 3.5
The seven prime numbers in Table 3.3 are all zero. The direct exhaustive search of
p = 5, 7, 11, and 13 is reviewed by the copy of the manuscript. The p4 weights of these
four prime numbers have been fully covered; the zero points of p = 17, 19, and 23 are
given by the structural proofs of Theorem 3.3 and Theorem 3.5, and are not rerun by
the script. The exhaustive search covers p = 7 and 11, two small prime numbers with
incomplete product sets, indicating that their exclusion by Theorem 3.5 comes from the
more direct information world.
4
Total distance and scalar channel boundaries of noisy obser-
vations
This section answers two questions that are not equivalent to each other. If the error
can fall on any public coordinates, including off-diagonal coordinates, what is the code
distance of any injective hybrid observation? If the error only falls on the readout value of
the diagonal scalar functional function, and the off-diagonal layer is completely credible,
then how can the achievable scalar distance be characterized. The former gives precise
negative bounds, and the latter gives computable formulas and existential thresholds.
The distances throughout the text refer to the Hamming distance; if the observation is
14
not injective, the minimum distance is agreed to be 0.
4.1
When all non-diagonal coordinates are disclosed, the total distance is
always one.
Theorem 4.1 (The total distance of mixed observations is constant, L3,
Proved) Let n ≥2, p be odd prime numbers, and the public coordinate set T contains all
non-diagonal coordinates, and is accompanied by ℓ≥0 diagonal scalar functionals. If the
observation mapping ΦW is injective on Ωn(p), then the minimum Hamming distance of
the observation code is exactly 1; therefore, the code cannot detect any coordinate error,
let alone correct any coordinate error.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. The Hamming distance is at least 1 for injective codes, and only two different
codewords with a distance of 1 need to be constructed. Take 2 × 2 matrix
S = [[0, 1], [1, 0]], S′ = [[0, −1], [−1, 0]], and the remaining n −2 coordinates
are identity blocks, that is, S and S′ take the diagonal element 1 and the off-diagonal
element 0 on the vertex 3, . . ., n. Both matrices are symmetric; S2 = I2, S′2 = I2, so
S, S′ ∈Ωn(p). All diagonal elements of the two are 0, so the value of any diagonal
scalar functional function is the same; the off-diagonal coordinates of the two are only
different at the position (1, 2), and the other off-diagonal coordinates are all 0 and equal.
Therefore, the observation vectors of the two codewords only differ in one coordinate,
and the Hamming distance is 1. Therefore, the minimum distance does not exceed 1, and
the combination is at least 1 to get exactly 1. Certification completed.
Theorem 4.1 has no limit on the number of diagonal scalars ℓ: even if an infinite num-
ber of linear functionals are exposed, a flip in off-diagonal coordinates remains invisible.
This theorem also shows that the minimum number of functional functions discussed in
the previous section only answers the question of noiseless injectivity and cannot auto-
matically deduce the error correction capability; injectivity and the minimum distance of
at least 2 are two completely different things. If errors are restricted to occur only at
any one of the public coordinates, then a code distance of 1 means that there is a single
coordinate difference between any two codewords, and any non-zero error symptoms can
be explained by legitimate observations of another codeword, and detection and correction
are lost at the same time.
4.2
Diagonal subcode distance formula when only scalar channel error occurs
Off-diagonal coordinates are now considered credible, and errors are only allowed to fall
on ℓscalar readings. All diagonal signed matrices Dn(p) = {diag(ε1, . . . , εn) : εi ∈{±1}}
15
share zero non-diagonal layers and constitute the most important subcode in the same
non-diagonal fiber. For weight W = (w1, . . . , w(ℓ)), define its diagonal scalar code as
cW(ε) = (P
i w1
i εi, . . ., P
i w(ℓ)
i εi).
Theorem 4.2 (Signed subset sum formula of diagonal subcode distance, L2,
Proved) Let p be an odd prime, W ∈Fℓ×n
p
. The minimum Hamming distance of the
diagonal subcode {cW(ε) : ε ∈{±1}n} is
[Proved]
d∆(W) = min∅̸=I⊆{1,...,n, ε ∈{±1}I} # {j ∈{1, . . . , ℓ} : P
i∈I εiwj
i̸ = 0}.
Furthermore, in a model in which only scalar channels are miscounted and any two
points within the same off-diagonal fiber are allowed, the minimum scalar channel distance
dscalar(W) satisfies dscalar(W) ≤d∆(W) ≤ℓ; the equal sign dscalar(W) = d∆(W) If and
only if the scalar difference vector of any two points in each fiber containing non-zero
non-diagonal layers, the number of non-zero coordinates is not less than d∆(W).
What the label preserves. An exact count or structural description of a finite object: the
numerical value is determined by explicit parameters and does not carry an assertion of
computational difficulty. How it is misread. Read counting formulas as proofs of difficulty,
or asymptotic conditions as numerical approximations for small parameters.
Proof. Take any two different sign vectors ε, ε′ ∈{±1}n, let I = {i : εi̸ = ε′
i} non-empty,
and let δ = ε −ε′ ∈{0, ±2}n. The difference between diagonal subcode readings is
Wδ; the jth scalar coordinate is zero if and only if P
i∈I δi wj
i = 0. On I δi = 2εi,
and p is an odd prime number, 2 is reversible, so this condition is equivalent to P
i∈I
εi wj
i = 0. Therefore, the distance between two diagonal codewords is exactly the size
of the set {j : P
i∈I εj
iwi̸ = 0}; taking the exact bound for all non-empty I and ε is the
formula. When I is a single point set and εi = 1, the distance is the number of non-zero
coordinates of wi, so d∆(W) ≤ℓ. If the diagonal subcode mapping cW is injective, the
distance between different codewords is at least 1; if there is a collision, the distance is
0, so there is always 0 ≤d∆(W) ≤ℓ, and the lower bound in the degenerate case is
0. General fibers include diagonal fibers Dn(p) as a special case. The distance function
takes the minimum value on the entire fiber and cannot be greater than the minimum
value on the subset, so dscalar(W) ≤d∆(W). The equal sign condition can be expanded
by definition. Certification completed.
The formula calculates the distance as the sum of 3n −1 signed subsets. It also gives
an engineering checkable criterion: d∆(W) = ℓif and only if for every non-empty I and
every ε ∈{±1}I, ℓsum values P
i∈I εj
iwi are all non-zero, that is, W Each column group
of does not fall on the corresponding coordinate hyperplane.
4.3
Existence threshold of high scalar distance
Theorem 4.3 (Prime threshold for diagonal distance ℓ, L2, Proved) Let n ≥1,
ℓ≥1, p be odd primes. If p > ℓ(3n −1), then there is a weight matrix W ∈Fℓ×n
p
such
that the minimum distance of the diagonal subcode d∆(W) = ℓ.
16
[Proved]
What the label preserves. The existence of the object under given assumptions; exis-
tence itself does not include constructability and uniqueness How it is misread. Read as
explicitly constructible, computable, or unique.
Proof. W is called a bad matrix if there are non-empty I ⊆{1, . . . , n}, ε ∈{±1}I and
j ∈{1, . . . , ℓ} such that P
i∈I εj
iwi = 0. For fixed I, ε and j, this equation is a non-
zero linear homogeneous equation in the matrix space Fℓ×n
p
, and its solution space is a
hyperplane containing pℓn−1 matrices. The total number of pairs of non-empty I and
symbols ε is Pn
k=1 C(n, k)2k = 3n −1; there are ℓscalar coordinates j. Therefore, the
total number of bad matrices does not exceed ℓ(3n −1)pℓn−1. When p > ℓ(3n −1), this
number is strictly smaller than pℓn, so there is at least one matrix W that is not a bad
matrix. For this W, the sum of every non-empty I, every ε, and every j is non-zero.
From the formula of Theorem 4.2, we get d∆(W) = ℓ. Certification completed.
Theorem 4.3
is a counting existence without explicit construction; it shows that the
diagonal subcode of a scalar channel can achieve the full distance ℓat the cost of a prime
p that at least grows exponentially with 3n. If p is small, as shown in the three sets of
checks in Table 4.1, the same formula continues to give precise values: the minimum
distance is 1 when p = 5 and ℓ= 2, 1 when p = 7 and ℓ= 2, and 2 when p = 7 and
ℓ= 3. None of the three groups can reach the full distance.
Table 4.1. Three sets of limited checks on the diagonal subcode formula
p
ℓ
n
Minimum distance enumerated by formula
Measured
minimum
distance
Whether it
reaches ℓ
5
2
3
1
1
No
7
2
3
1
1
No
7
3
3
2
2
No
The last column of Table 4.1 is labeled No is relative to the full distance ℓ; the three
sets of data are only used to check that the signed subset and formula of Theorem 4.2 are
consistent with the direct enumeration results. The threshold of Theorem 4.3 requires
p > 2 · 8 = 16 when n = 2 and ℓ= 2, so it is guaranteed starting from p = 17 and does
not conflict with the cases of p = 5 and 7 in the table.
4.4
Merged picture of two types of observation boundaries
Putting Theorem 4.1 side by side with Theorem 4.2 and 4.3, two clear noise models
can be obtained. If the error can occur at any public coordinate, then as long as the non-
diagonal coordinates are all public and the observation is injective, the total distance is
always unity and cannot be repaired by any diagonal scalar; if the error can only occur in
the diagonal scalar channel, then the distance is precisely controlled by the signed subset
of the diagonal subcode and the formula, and high distances exist equivalently to the
prime threshold p > ℓ(3n −1). The difference between the two models is not technical:
17
the off-diagonal coordinate flipping pair is identical on both diagonal matrices, it only
changes one off-diagonal coordinate, thus giving a lower bound witness for distance one in
the full-coordinate model; whereas in the scalar-channel-only model, this flip is excluded
and the distance can rise with ℓ.
It is also necessary to point out a bound: dscalar(W) ≤d∆(W) of Theorem 4.2 may
strictly become smaller on non-zero non-diagonal layers. If S, S′ share a non-zero non-
diagonal layer A and only flip on several diagonal coordinates, their scalar difference
vectors are also shaped like Wδ, but the support of δ is limited by the row support
of A; in this case, sparse difference vectors that do not exist in the diagonal subcode
may appear. Therefore, the formula gives a sub-code distance that can be accurately
calculated, and the upper bound dscalar(W) ≤d∆(W) is strictly established; to judge
whether the equal sign is established, it is necessary to check fiber by fiber according to
the equal sign condition of Theorem 4.2. This article does not take the equal sign as a
general conclusion.
4.5
Comparison of two distance models
Table 4.2 places the five conclusions of this article on distance side by side to avoid
conflating different error models. The ”Full Coordinate Mix” in the table allows errors
to fall on any public coordinates, including all off-diagonal coordinates and all diagonal
scalar readings; ”Scalar Channel Only” specifies that there are no errors in off-diagonal
coordinates, and only ℓscalar readings are allowed to be in error.
The difference in
distance under the two models is not the estimation accuracy, but the opposite direction
given by Theorem 4.1 and Theorem 4.3.
Table 4.2. Comparison of two models of distance boundary
model
Allow wrong
location
minimum distance
conclusion
Basis
actual meaning
Full coordinate
blending
Any public
coordinates
exactly 1
Theorem
4.1
Unable to detect or correct a coordinate error
Scalar, diagonal
subcodes only
Only ℓscalar
readings
Formula d∆(W)
Theorem
4.2
Distance can be calculated accurately
Scalar only, full
fiber
Only ℓscalar
readings
dscalar ≤d∆≤ℓ
Theorem
4.2
The equation needs to be checked fiber by fiber
Scalar only,
high distance
Only ℓscalar
readings
Reachable ℓ
Theorem
4.3
exists when p > ℓ(3n −1)
Noiseless single
shot
No errors
Only single shot
required
Theorem
3.1 −3.6
Distance and distance are two different things
These five conclusions are consistent with each other. The flipped pair contributing
distance one in Theorem 4.1 only changes the off-diagonal coordinates (1, 2), and all
diagonal scalar readings are exactly the same, so it falls squarely within the error set of
the full-coordinate model, but not in the error set of the scalar-only model. The upper
bound of the distance between Theorem 4.2 and 4.3 is only for the latter model; applying
the distance result of the scalar channel to the full coordinate model will directly conflict
with the accuracy of Theorem 4.1. The cryptographic meaning also changes with the
model: if the adversary can tamper with any public coordinates, increasing the number
of diagonal scalars does not provide detection power; if the adversary can only tamper
18
with scalar readings and the non-diagonal layers are credible, then signed subsets and
formulas can be used to design weights and achieve full distances with sufficiently large
prime numbers.
5
Full enumeration, isomorphism classes and automorphism
groups of rank six fusion tables
This section completely categorizes the rank six legal fusion tables. Different from
the previous section, the type of conclusion here is Measured: all counts, orbits, auto-
morphism groups and automorphisms are given by complete constraint enumeration and
table-by-table axiom review; the pure standard library copy accompanying the manuscript
reviews the finite subreadings that can be directly enumerated (12, 6, 570 of the tensor
product subfamily, etc.), and the complete enumeration classification table is registered
according to this section and Appendix D.
5.1
Complete constraint enumeration and complex calculation caliber
According to the axioms of Section 2, the free coordinates of the rank r table are
ternary multisets satisfying 1 ≤i ≤j ≤k ≤r −1, with a total of C(r + 1, 3) bits.
When rank six, the number of free digits is C(7, 3) = 35, and the original search space
is 235 ≈3.44 × 1010, which cannot be manually expanded table by table. The complete
constraint enumeration regards 35 free coordinates as a 35-bit mask, first absorbs unitary,
commutative and self-dual into coordinate representation, and then performs candidate
screening and table-by-table review for each integer associative law equation; the output
end re-expands the complete 6 × 6 × 6 table to directly verify the four axioms. Rank two
to rank six are run sequentially to obtain 2, 6, 22, 132, and 1230 legal label tables.
In order to avoid mixing classification readings with the internal state of the solver,
this paper divides the evidence into two layers: the first layer is the solution set counting
and table-by-table axiom review of the complete constraint enumeration, and the sec-
ond layer is the verification of small-scale readings (Ω3(q), Cp coverage, four-coordinate
small prime numbers, diagonal subcodes, tensor product subfamily) that can be directly
enumerated by the accompanying standard library calculations. Rank six 1230 tables
and 20 isomorphic classes are the classification results of the complete enumeration. The
accompanying script does not re-run the rank six full solution enumeration, so 1230 is
not falsely called the output of the script.
Table 5.1. Rank two to rank six legal fusion table counting and axiom review
Rank r
number of free coordinates
enum
count
axiom
review
count
Both are
consistent
direct axiomatic review
2
1
2
2
Yes
All passed
3
4
6
6
Yes
All passed
4
10
22
22
Yes
All passed
5
20
132
132
Yes
All passed
6
35
1230
1230
Yes
All passed
19
The complete constraint enumeration has a total of 1230 tables numbered in rank six;
each table is operated by the zero-preserving permutation group S5, and is represented by
a standard form merge in normalized order. Orbital merging and direct pairwise isomor-
phism determination are mutually checked: there is no duplication between normalized
representatives, and the automorphism order and orbital size of each table in each orbit
satisfy 120/ | Aut | = orbital size. The orbital decomposition of all 1230 tables is exactly
consistent with the Burnside identity Porbital size·| Aut | = 120 · 20 = 2400.
5.2
Rank six total counting and twenty isomorphism classes
Theorem 5.1 (Rank-6 complete enumeration and orbital counting, Measured)
There are exactly 1230 rank-6 legal label fusion tables; there are exactly 20 isomorphism
classes under the action of zero-preserving permutation group S5. The track size distri-
bution is: 120 for Category 6, 60 for Category 4, 40 for Category 3, 30 for Category 4,
20 for Category 1, 5 for Category 2. The sum of the products of the orbital size and the
automorphism order is 2400 = 20 × 120.
[Measured]
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proven caliber. The proof of the theorem is accomplished by a complete constrained
enumeration and a reviewable procedure, and does not rely on hand-calculated classifi-
cation. The specific evidence chain is: the rank six complete enumeration outputs 1230
35-bit masks; each mask is directly verified according to the axioms; the 120 permuta-
tions of S5 are grouped according to the smallest representative group in lexicographic
order, the number of groups is exactly 20, and the size of each group from top to bottom
is 120, 120, 120, 120, 120, 120, 60, 60, 60, 60, 40, 40, 40, 30, 30, 30, 30, 20, 5, 5; the
automorphism order of all tables in each group is stable and equal to 120/ group size; the
Burnside weighted sum is equal to 2400. Please see Appendix D and Appendix J for the
complete enumeration classification records and copies accompanying the manuscript.
Table 5.2 summarizes the distribution of orbital sizes and automorphism orders. In the
table, ”automorphism order distribution” is counted according to isomorphism classes,
and ”label table automorphism order distribution” is counted according to 1230 label
tables; the two columns satisfy 6+4+3+4+1+2 = 20 and 720+240+120+120+20+10 =
1230 respectively.
20
Table 5.2. Orbital and automorphism distributions of 20 isomorphism classes of rank six
automorphic
order
number of isomorphic
classes
Each type of
track size
Label table
number
Label table
proportion
1
6
120
720
58.5%
2
4
60
240
19.5%
3
3
40
120
9.8%
4
4
30
120
9.8%
6
1
20
20
1.6%
24
2
5
10
0.8%
Table 5.2 shows that the vast majority of labeled tables have trivial automorphism:
720 tables, accounting for 58.5%; but high-order symmetry does not disappear, and the
maximum automorphism order reaches 24, corresponding to two classes of S4 type, each
class has only one five-point orbit, and the orbit size is 5. Automorphism orders 3, 6, and
24 do not appear in the existing tensor product family, which is refined in Theorem 5.3.
5.3
Six types of classification of automorphism groups
Theorem 5.2 (Classification of automorphic groups of rank six, Measured)
The automorphism groups of 20 isomorphism classes of rank six are exactly six types:
trivial group C1 has six types, second-order group C2 has four types, third-order group C3
has three types, Klein quaternary group V4 has four types, symmetry group S3 has one
type, and symmetry group S4 has two types. The group type can be uniquely identified
according to the element order distribution: C1 is (1 : 1); C2 is (1 : 1, 2 : 1); C3 is
(1 : 1, 3 : 2); V4 is (1 : 1, 2 : 3); S3 is (1 : 1, 2 : 3, 3 : 2); S4 is (1 : 1, 2 : 9, 3 : 8, 4 : 6).
Based on 1230 labeled tables, the number of tables with automorphism orders 1, 2, 3, 4,
6, and 24 are 720, 240, 120, 120, 20, and 10; the maximum automorphism order is 24.
[Measured]
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proven caliber. Calculate the stabilizers in S5 for each of the 20 orbital representatives.
The stabilizer order is consistent with the size of the orbit. Then calculate the order of
each element in the stabilizer to obtain the group type column in Table 5.3. In group
theory, the six order distributions with order no more than 24 and embedded by S5
each uniquely determine the group type: order 1 has only C1; order 2 has only C2;
order 3 has only C3; order 4 and three second-order elements have only V4; order 6 and
contains second-order and third-order elements is S3; order 24 and contains 6 fourth-order
elements, 8 third-order elements, and 9 second-order elements is S4. The above element-
order counts are obtained by enumerating the stabilizers element by element through
the program, and the counts of the six distributions are aligned with 6, 4, 3, 4, 1, and
2 classes respectively; the Burnside identity Porbital size·| Aut | = 2400 has also been
verified.
It should be emphasized that the four categories of ”automorphism order 4” in Table
21
5.2 happen to be all of V4 type, rather than the cyclic fourth-order group C4: element-
wise enumeration shows that the non-trivial stable subelements of each category are all
second-order elements, and there are no fourth-order elements. On the contrary, the two
types of stabilizers of S4 each contain 6 fourth-order elements, so order 24 is not equal
to the direct product of V4, but a complete four-point permutation symmetry.
5.4
Exact bounds on the tensor product subfamily
The tensor product of all tables of rank two and three gives a natural subfamily of
tables of rank six. Twelve rank-six tables were directly constructed from all 12 ordered
pairs of 2 rank-2 tables and 6 rank-3 tables, and then merged according to the S5 orbit.
The result fell exactly on 6 isomorphism classes, and the orbital union size was 570. The
copy of the manuscript reviewed 12, 6, 570 and the automorphism order distribution
{1 : 8, 2 : 2, 4 : 2}. From this we can get the exact difference between the tensor product
subfamily and the complete set.
Theorem 5.3 (Tensor product boundary and new class, Measured) Among the
20 isomorphic classes of rank six, exactly 6 classes belong to the tensor product subfamily
of rank two and rank three tables, covering 570 label tables; the remaining 14 classes and
660 label tables do not belong to the tensor product subfamily. There are 6 rigid classes
(automorphism group trivial) in the complete set, 1 of which is a SU(2)5 class (class 3),
and the remaining 5 are not SU(2) tables; the tensor product subfamily contributes 4 of
these rigid classes, and the other 2 rigid classes are outside the subfamily. Automorphism
orders 3, 6, and 24 and automorphism group types C3, S3, and S4 only appear outside
the tensor product subfamily; type V4 appears both inside and outside the subfamily.
[Measured]
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proven caliber. The tensor product subfamily is first constructed from rank two and
rank three table structures, and then S5 orbitals are taken from each table and compared
with the 20 orbital representatives of the complete set; the hit orbital representatives are
categories 1, 2, 3, 5, 7, and 14, and the orbital sizes are 120, 120, 120, 120, 60, and 30 in
total, totaling 570. The complete set 1230 −570 = 660 falls on the remaining 14 orbits;
since each orbit either belongs entirely to the subfamily or does not belong at all (the
subfamily is closed to S5), there is no cross-class partial hit. The identification method
of SU(2)5 is to directly generate a fusion table according to the fifth-order Verlinde
rule.
After taking the standardized representative and comparing it with 20 orbital
representatives, it just hits the 3rd category; the dimension vector of the 3rd category
is [6, 10, 10, 12, 12], and the automorphism group is trivial. The degree vectors of the
remaining five rigid classes are different from class 3. The four rigid classes contributed
by the tensor subfamily are classes 1, 2, 3, and 5, of which class 3 is SU(2)5, and classes
1, 2, and 5 are three non-SU(2) rigid classes; the two rigid classes outside the subfamily
22
are classes 4 and 6. The distribution of automorphism orders comes directly from 20
class representatives. Classes of order 3 are classes 11, 12, and 13, classes of class 6 are
class 18, classes 24 are classes 19 and 20, and all six classes are outside the subfamily;
class 14 of the V4 type is within the subfamily, and classes 15, 16, and 17 are outside the
subfamily. Certification completed.
5.5
Class-by-class data for twenty classes
Table 5.3 gives the class-by-class locking data of 20 isomorphic classes: class number,
orbital size, automorphism order, labeled orbital division, five non-trivial degrees, number
of non-zero triples, whether tensor class, whether SU(2)5. The label orbit division is
written as a list of indicator sets, for example [[1], [2], [3], [4, 5]] indicates that the 4th and
5th non-trivial indicators fall on the same orbit; the degree vector dj = #{(a, b) : N j
ab = 1}
statistically makes the ordered pair (a, b) of N j
ab = 1 number, not the rounded value of
the quantum dimension. The non-zero triple number statistics satisfies the triple value
where i, j, k are all non-zero and N k
ij = 1; it is only used as a structural fingerprint and
does not participate in classification determination.
Table 5.3. Locking data of twenty isomorphic classes of rank six
class Orbit
automorphic
order
Numbered track
divisions
degree vector
Number
of triples
Tensor
SU(2)5
1
120
1
[[1], [2], [3], [4], [5]]
[6, 8, 9, 9, 12]
34
Yes
No
2
120
1
[[1], [2], [3], [4], [5]]
[6, 9, 9, 10, 15]
39
Yes
No
3
120
1
[[1], [2], [3], [4], [5]]
[6, 10, 10, 12, 12]
40
Yes
Yes
4
120
1
[[1], [2], [3], [4], [5]]
[6, 14, 14, 18, 18]
60
No
No
5
120
1
[[1], [2], [3], [4], [5]]
[9, 10, 12, 15, 18]
54
Yes
No
6
120
1
[[1], [2], [3], [4], [5]]
[11, 15, 18, 20, 21]
75
No
No
7
60
2
[[1], [2], [3], [4, 5]]
[6, 6, 6, 10, 10]
28
Yes
No
8
60
2
[[1], [2, 3], [4], [5]]
[6, 11, 11, 14, 14]
46
No
No
9
60
2
[[1], [2, 3], [4], [5]]
[6, 14, 14, 16, 16]
56
No
No
10
60
2
[[1, 4], [2], [3], [5]]
[6, 15, 18, 19, 19]
67
No
No
11
40
3
[[1, 3, 5], [2], [4]]
[6, 11, 11, 11, 11]
40
No
No
12
40
3
[[1, 2, 3], [4], [5]]
[6, 11, 14, 14, 14]
49
No
No
13
40
3
[[1, 2, 3], [4], [5]]
[18, 18, 18, 18, 23]
85
No
No
14
30
4
[[1], [2, 3], [4, 5]]
[6, 6, 6, 8, 8]
24
Yes
No
15
30
4
[[1], [2, 3], [4, 5]]
[6, 6, 6, 12, 12]
32
No
No
16
30
4
[[1, 4], [2, 3], [5]]
[6, 11, 11, 12, 12]
42
No
No
17
30
4
[[1, 4], [2, 3], [5]]
[6, 11, 11, 16, 16]
50
No
No
18
20
6
[[1, 2, 5], [3], [4]]
[6, 11, 14, 14, 14]
49
No
No
19
5
24
[[1, 2, 3, 4], [5]]
[6, 11, 11, 11, 11]
40
No
No
20
5
24
[[1, 2, 3, 5], [4]]
[18, 18, 18, 18, 23]
85
No
No
Two phenomena are worth recording in Table 5.3. First, degree vectors are not com-
pletely isomorphic invariants: Class 12 and Class 18 both have [6, 11, 14, 14, 14], but the
automorphism orders are 3 and 6 respectively; Class 11 and Class 19 both have [6, 11,
11, 11, 11], but the automorphism orders are 3 and 24 respectively; Class 13 and Class
19 have All 20 classes have [18, 18, 18, 18, 23], and the automorphism orders are also 3
and 24. Second, the number of non-zero triples is not a complete classification quantity:
the 11th and 19th categories are both 40, the 12th and 18th categories are both 49, and
the 13th and 20th categories are both 85. Full classification must use the complete mask
23
of the combined law table or the equivalent structural invariant. Simply relying on the
degree vector and the number of triples will confuse different classes.
The counts in Table 5.3 and Table 5.2 are cross-checked: the total orbital column is
1230, and the automorphic order column is counted by class as 6 classes of 1, 4 classes
of 2, 3 classes of 3, 4 classes of 4, 1 class of 6, and 2 classes of 24; the tensor column is
yes, there are 6 classes, a total orbit of 570, and no, there are 14 classes, a total orbit.
660;SU(2)5 column has only one ”yes” for category 3. The rigid classes are the six classes
with automorphism order 1, which are exactly classes 1 to 6.
5.6
Rank six classification confirms low rank and tensor construction
The counts 2, 6, 22, 132, 1230 from rank two to rank six are consistent with the known
structure at the low rank end: rank two has only one non-trivial coordinate, and the
legal tables are exactly two trivial tables and Ising-type tables; rank three has exactly
six; rank four 22 and rank five 132 constitute an accurate benchmark. The tensor product
of rank six is made by performing the tensor product of all rank two tables and all rank
three tables to obtain 12 labeled tables, which are still 12 after deduplication; its S5 orbit
closure is 570 tables and 6 isomorphic classes. The remaining 558 tables in the closure are
relabeled of these 12 tensor product tables, and no new isomorphic classes are generated.
The remaining 14 categories, 660 pictures, do not belong to this closure.
Another check for counting is Burnside’s weighted identity. Each rank-six isomorphism
class satisfies the orbital size multiplied by the automorphism order equal to 120, so the
total of the 20 classes 20 × 120 = 2400; the direct statistics of the automorphism order
distribution according to the label table are 720·1+240·2+120·3+120·4+20·6+10·24 =
720 + 480 + 360 + 480 + 120 + 240 = 2400, the two statistics are consistent item by item.
5.7
Internal Consistency Checklist for Rank Six Reads
After checking the internal consistency of all the readings of Rank 6, the following ten
items can be listed. First, the counts of the complete constraint enumeration from rank
two to rank six are 2, 6, 22, 132, and 1230, and each output is passed by direct axiom
review; the number of free coordinates in rank six is 35, which is equal to C(7, 3). Second,
all 1230 masked direct axiom checks of rank six are true, indicating that the enumeration
output does not disagree with the axiom checks. Third, the sum of the track sizes of the 20
classes is 6×120+4×60+3×40+4×30+1×20+2×5 = 720+240+120+120+20+10 = 1230.
Fourth, according to the statistics of the automorphism order, the number of isomor-
phic categories is 1st order 6 categories, 2nd order 4 categories, 3rd order 3 categories, 4th
order 4 categories, 6th order 1 category, 24th order 2 categories, a total of 20 categories;
according to the label table statistics, they are 720, 240, 120, 120, 20, 10, a total of 1230
pictures. Fifth, the class-by-class product orbit × automorphism order is 120; the sum
of 20 classes is 2400, and the Burnside weighted check is true. Sixth, the tensor product
subfamily hits 6 categories, and the orbital sum is 570; there are 14 categories outside
the subfamily, and the orbital sum is 660; the sum of 570 and 660 is 1230.
Seventh, the rigid classes are six classes of automorphism order 1, namely classes 1
24
to 6; among them, class 3 is equal to the normalized representative of SU(2)5 generated
according to Verlinde’s rule. The remaining five rigid classes are not SU(2)5, so rigid
class 6 and SU(2)5 are 1. Non SU(2)5 rigid class 5. Eighth, there are four rigid classes
in the tensor product subfamily, namely classes 1, 2, 3, and 5, and there are two rigid
classes outside the subfamily, namely classes 4 and 6. Ninth, the maximum automorphism
order is 24, which only appears in classes 19 and 20; classes of orders 3, 6, and 24 are all
outside the tensor product subfamily, while class 14 of the V4 type is within the subfamily.
Tenth, the 20 rows of class-by-class fields in Table 5.3 are consistent with the distribution
in Table 5.2, the tensor hit list in Section 5.4, and the dimensionality counterexamples in
Section 5.6. There are no duplicate class numbers and no missing numbers. The above
ten items were checked item by item from the complete enumeration and classification
table and the copy accompanying the manuscript, and no inconsistency was found.
6
Interfaces with Series Open Boundaries
This section examines the open questions left by the series of twelve theorems one
by one, and clarifies which boundaries have been closed and which are still open. The
interface table uses two-state records: the closed item gives the theorem number and
proof position; the open item gives the currently provable upper and lower bounds or
invariants, without guessing and filling.
6.1
Four closed boundaries
The first one is the reduction of the number of missing coordinate thresholds and the
precise value of the four coordinates. Theorem 3.1 eliminates the position dependence of
n and K. Theorem 3.2, 3.5, 3.6 and Corollary 3.1 together determine the values of all odd
prime numbers of |K| ≤4: p = 3 side is always |K| for all |K|; p ≥5 side |K| = 1 is 1,
|K| = 2 is 1, |K| = 3 is both one and two categories, and |K| = 4 is 2. The second article
is the separation of the mechanisms of modulo four as one and modulo four as three:
Theorem 3.3 gives a second lower bound for any three or more omissions when modulo
four is one. The quadratic characteristic product set theorem of Theorem 3.4 shows that
two two-point blocks must collide when modulo four is three and p ≥19, so Theorem 3.5
extends the single scalar barrier of four coordinates to all odd prime numbers.
The third item is the precise boundary of noisy observations. Theorem 4.1 proves that
as long as all non-diagonal coordinates are public and the observation is injective, the
total distance of mixed observations with any number of diagonal scalars is always one;
this closes the question of ”can increasing the number of diagonal scalars raise the total
distance above one”. The answer is that any finite or even infinite number of diagonal
scalars cannot. Theorem 4.2 gives an exact signed subset and formula for the diagonal
subcode distance when only the scalar channel is in error, and Theorem 4.3 gives a
sufficient condition p > ℓ(3n −1) for the distance to reach full value ℓ. The fourth article
is a complete classification of the rank six fusion table: the 1230 label tables and 20
isomorphism classes of Theorem 5.1, the six types of automorphism groups of Theorem
25
5.2, the six classes of tensor products and fourteen new classes of Theorem 5.3, and the
count, symmetry and tensor product position of rank six are all registered on the complete
enumeration classification reading.
Table 6.1. The interface between the theorem of this article and the series of open boundaries
border issues
Article
status
Basis
Remnants or remarks
|K| ≤4 Minimum
generic function
closed
Theorem 3.1,
3.2, 3.5, 3.6,
Corollary 3.1
p = 3 full; p ≥5 four-coordinate closed
Four-coordinate single
scalar obstacle
closed
Theorem 3.4,
3.5
p = 7, 11 Covered by information community or direct
verification
Full coordinate noisy
distance
closed
Theorem 4.1
No diagonal scalar can detect an error
Scalar channel
distance only
partially
closed
Theorem 4.2,
4.3
The diagonal code formula is accurate; the full-fiber equal
sign condition is still open
Rank six counting
and isomorphic
classes
closed
Theorem 5.1
1230 pictures, 20 categories, reviewed and consistent item by
item
Rank six
automorphism group
closed
Theorem 5.2
Type six, maximum level 24
Rank six tensor
product bounds
closed
Theorem 5.3
Category 6: 570 photos; Category 14: 660 photos
Full classification of
rank seven and above
open
None
56 bits of free coordinates, search space 256
p ≥5, |K| ≥5 precise
threshold
open
Theorem 3.1,
3.5 and the
information
world
The lower bound is at least 2 and varies with p; the upper
bound is undetermined
The complete
spectrum of general
|K|
open
Corollary 3.1
and the above
p = 3 is completely closed; p ≥5 remains
6.2
Hard borders that remain open
The first is the exact minimum number of functional functions for p ≥5 and |K| ≥
5.
According to Theorem 3.5, any set of |K| ≥4 contains a quaternary subset, so
mp(n, K) ≥2; based on information counting, ℓscalars give pℓvalues, which need to cover
2|K| symbolic vectors, so mp(n, K) ≥ceil(|K| · log 2/log p); the upper bound is given
by reading out |K| missing diagonal elements coordinate-by-coordinate mp(n, K) ≤|K|.
For p = 3, Corollary 3.1 has made the upper bound equal to the lower bound; for p ≥5,
there is still a gap in this interval. For example, when p = 5 and |K| = 5, the lower
bound of information is 3. The four-coordinate only gives a lower bound of 2 and an
upper bound of 5. The real value has not yet been determined. This boundary is not a
simple repetition of the four-coordinate barrier: where the four-coordinate only forces two
two-point blocks to collide, the five-coordinate allows for more complex block divisions,
either raising the lower bound or being avoided by more elaborate two-row weights.
The second is the precise distance of the scalar channel only across the full fiber. Theo-
rem 4.2 gives an exact formula for a diagonal subcode and gives dscalar(W) ≤d∆(W) ≤ℓ.
When the fiber contains non-zero non-diagonal layers, the support of diagonal flipping
is limited by the non-diagonal layer row support, and difference vectors that are sparser
than the diagonal subcode may appear; the necessary and sufficient conditions for the
26
establishment of the equal sign have been written, but which weights and which p must
be established have not yet been classified. The threshold p > ℓ(3n −1) of Theorem 4.3
is a sufficient condition for counting, not necessarily a necessary threshold; determining
the minimum feasible prime number given n, ℓis still an open problem.
The third is the full classification of fusion tables of rank seven and above. The number
of free coordinates of rank seven is C(8, 3) = 56, and the original space is 256 ≈7.2×1016.
A complete enumeration requires stronger symmetry pruning even if constraint pruning is
used. The currently known 1230 tables, 20 isomorphism classes, six-type automorphism
groups and fourteen new classes of rank six constitute the input of rank seven. However,
the total number of isomorphism classes, automorphism group types and tensor prod-
uct boundaries of rank seven have not been measured, so the rank six model cannot be
extrapolated. The fourth is the realizability of equivalence between fusion tables and
F symbols and weaving. The four axioms in this article are necessary conditions for
finite fusion tables and do not automatically guarantee the existence of modular cate-
gories, F matrix solutions or braided structures; which of the 20 categories of rank six
can be promoted to fusion rings of specific tensor categories, and which correspond to
braid group representations or realizable observations in rigid fusion cryptography, still
require independent algebraic construction and cannot be directly derived from counting
enumeration.
6.3
Verifiable entry points for follow-up work
For the first boundary, the program entry that can be directly reused is the goodtwo
series of checks included in the manuscript: after fixing |K| = 5, the maximum block fam-
ily consists of 1, 2, 4-element blocks and possibly 5-element blocks. You can first search
for small prime numbers on the weights of the two rows, and then determine whether
there is a unified avoidance pattern for all prime numbers; the low-rank classification of
complete constraint enumeration can continue to provide a base example for the search.
For the second boundary, we should first enumerate the candidate matrices of M for
fibers containing a non-zero non-diagonal layer, check the equality condition of Theorem
4.2, and then guess when the difference between dscalar and d∆becomes zero. For the
third boundary, the rank-seven count can be divided into blocks using S6 orbital repre-
sentatives, and then constraints are solved for each representative; the burnside identity
and stabilizer enumeration scripts of rank-six can be directly moved to S6, just replace
120 with 720 and the number of free coordinates with 56. For the fourth boundary, it
is necessary to select the class with a smaller degree vector from the 20 rank-six classes
and try to solve the F matrix of the polynomial fusion equation. Success or failure is
recorded according to the specific class.
None of these entrances rely on an undefined state: each open boundary gives a com-
putable criterion or an enumerable finite object, and any subsequent advancement can
be reconciled with the readings of this article under the same caliber.
27
7
Conclusion
This article gives twelve numbering theorems. On the observation side of the matrix,
Theorem 3.1 reduces the minimum number of functional functions to the number of
missing coordinates; Theorem 3.2 determines the threshold of missing two coordinates;
Theorem 3.3 gives the universal obstacle that modulo four is one; Theorem 3.4 uses
quadratic eigensum and elliptic curve Hasse bound to prove that p ≡3 mod 4, p ≥19
when Cp · Cp is exactly Fp × \{±1}; Theorem 3.5 thus proves that four-coordinate single
scalar is impossible for all odd prime numbers; Theorem 3.6 gives two lines of explicit
weights and p = 7 to prove that the definite four-coordinate threshold is p = 3 when four,
p ≥5 when two; Corollary 3.1 All missing numbers of p = 3 are closed to |K|. On the
noisy side, Theorem 4.1 proves that the total distance of any injective mixed observation
is always one when all non-diagonal coordinates are disclosed; Theorem 4.2 gives the
exact confirmation formula of the diagonal subcode of only the scalar channel; Theorem
4.3 gives the prime threshold of the full distance ℓ. On the fusion table side, Theorems
5.1, 5.2, and 5.3 are given by complete constraint enumeration and axiom review, with
1230 label tables of rank six, 20 isomorphism classes, six types of automorphism groups,
a maximum automorphism order of 24, tensor products of six classes, 570 tables, and
fourteen classes outside the subfamily, 660 tables.
Among the twelve theorems, the first nine are handwritten proofs, and the last three are
complete constraint enumerations plus direct axiom review and orbital merging; the proof
caliber and easy-to-misread points are listed in appendices A, B, and C respectively. The
common point between the four-coordinate threshold and the rank-six full classification
is that they both turn ”local block collision” into a finite, checkable, and recalculable
condition: the former is turned into a symbolic relationship of Cp and a finite block
family of two rows of weights, and the latter is turned into an associative law constraint
of a 35-bit mask and an S5 stabilizer. Both types of conditions have been closed in this
article, and the remaining open boundaries and testable entrances are listed in Section 6.
The duplicates, reading ledgers and hashes of this article are concentrated in Appendix
J: Each row of Table J.1 corresponds to one of the numbered statements above, and
Table J.2 gives the first twelve digits of SHA256 of the two documents. Any assertions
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
28
Table 1 Ledger (part 1)
No.
statement
label
section
Caliber
Theorem
3.1
Let n ≥m ≥1,
K ⊆{1, . . . , n} and
—K—= m.
Certified
Missing number
reduction
Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the
stated premise. Once the premise is invalid, it will
no longer be inherited/easily misread as: treating the
premise as generally valid, or continuing to quote in
the interval where the premise is invalid.
Theorem
3.2
Let n ≥2, —K—= 2.
Certified
Complete
threshold for
missing two
coordinates
Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the
stated premise. Once the premise is invalid, it will
no longer be inherited/easily misread as: treating the
premise as generally valid, or continuing to quote in
the interval where the premise is invalid.
Theorem
3.3
Let p ≡1 mod 4,
n ≥3, K ⊆{1, . . . , n}
and —K—≥3.
Certified
Module 4 is
a common
obstacle to
omitting any
number of
arbitrarily many
things in one
moment.
The meaning of preservation: a conclusion with
clear applicable conditions: it is only valid within
the range of the model and parameters. It is not
automatically inherited beyond this range/can be
easily misread as: read as an unconditional assertion
that is true for all models, or read the lower bound as
an exact value.
Theorem
3.4
Let p be an odd prime
number such that
p ≡3 mod 4 and
p ≥19.
Certified
quadratic
eigenproduct
set modulo four
to three
Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the
stated premise. Once the premise is invalid, it will
no longer be inherited/easily misread as: treating the
premise as generally valid, or continuing to quote in
the interval where the premise is invalid.
Theorem
3.5
Let p be any odd
prime number, n ≥4,
K ⊆{1, . . . , n} and
—K—= 4.
Certified
Single scalar
universal barrier
missing four
coordinates
The meaning of preservation: a conclusion with
clear applicable conditions: it is only valid within
the range of the model and parameters. It is not
automatically inherited beyond this range/can be
easily misread as: read as an unconditional assertion
that is true for all models, or read the lower bound as
an exact value.
Theorem
3.6
Let n ≥4,
K ⊆{1, . . . , n} and
—K—= 4.
Certified
Exact threshold
for missing four
coordinates
Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the
stated premise. Once the premise is invalid, it will
no longer be inherited/easily misread as: treating the
premise as generally valid, or continuing to quote in
the interval where the premise is invalid.
29
Table 1 Ledger (part 2)
No.
statement
label
section
Caliber
Corollary
3.1
For any n ≥1 and
any missing set K ⊆
{1, . . . , n}, we have
m3(n, K) =—K . . .
Certified
Total list of
thresholds with
no more than
four missing
items
The meaning of preservation: The branch that is established
under the set of pre-assumptions of ”3.7 The total list of
thresholds with no more than four omissions” can easily be
misinterpreted as: removing the pre-assumptions and treating it
as an unconditional conclusion.
Theorem
4.1
Assume n ≥2, p are
odd prime numbers,
the public coordinate
set T contains all non-
diagonal coordinates,
and is accompanied by
ℓ≥0 . . .
Certified
The total
distance when
all non-diagonal
coordinates
are exposed is
always one
Preserved meaning: Conditional sentence: The conclusion is
only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
Theorem
4.2
Let p be an odd prime
number, W ∈Fℓ×n
p
.
Certified
Diagonal
subcode
distance
formula when
only scalar
channel is in
error
Preserved meaning: precise counting or structural description
of finite objects: numerical values are determined by clear
parameters, without assertions of computational difficulty/easily
misinterpreted as: reading counting formulas as proofs of
difficulty, or reading asymptotic conditions as numerical
approximations of small parameters
Theorem
4.3
Let n ≥1, ℓ≥1, p be
odd prime numbers.
Certified
Existence
threshold for
high scalar
distances
The meaning of preservation: the existence of the object
under given assumptions; existence itself does not contain
constructability and uniqueness/easily misread as: read as
explicitly constructible, computable or unique.
Theorem
5.1
There are exactly 1230
rank-six legal label
fusion tables; under the
action of zero-preserving
permutation group S5,
there are exactly 20 . . .
Measurement
Rank six total
counting
and twenty
isomorphic
classes
Preserved meaning: Isomorphism at the structural level: only
fixes the isomorphism class or orbit, not the specific mapping
or representative element/Easy to be misread: read as layer-by-
layer isomorphism, natural isomorphism or isomorphism that
can be written explicitly.
Theorem
5.2
The automorphism group
of 20 isomorphic classes
of rank six is exactly six
types: the trivial group
C1 has six classes, the
second-order group C2
has four. . .
Measurement
Six types of
classification of
automorphism
groups
Preserved meaning: Isomorphism at the structural level: only
fixes the isomorphism class or orbit, not the specific mapping
or representative element/Easy to be misread: read as layer-by-
layer isomorphism, natural isomorphism or isomorphism that
can be written explicitly.
Theorem
5.3
Among the 20
isomorphism classes
of rank six, exactly 6
belong to the tensor
product subfamily of
rank two and rank three
tables, covering 57 . . .
Measurement
Exact bounds
on tensor
product
subfamily
The meaning of preservation: a conclusion with clear applicable
conditions: it is only valid within the range of the model and
parameters. It is not automatically inherited beyond this
range/can be easily misread as: read as an unconditional
assertion that is true for all models, or read the lower bound
as an exact value.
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
File: recheck −QRS.py; content: This recalculation script; SHA256 first twelve digits:
091323e60569. File: readings−QRS.csv; content: This article reads the ledger; SHA256
30
first twelve digits: cd2ba00341c3.
Table 1 has 13 rows in total: certified 10, measurement 3, program 0. The six items
in Table 2 are checked one by one on the final document, and the result column only
indicates pass or fail, not the degree. The two files are submitted with the manuscript
and are implemented in pure standard libraries. The output of ALL PASS in the last
line means passing.
Falsification and correction of records
Each entry in this record is one line, arranged according to the original idea, the
method of falsification, and the destination of the capitalization. Only assumptions that
have been actually overturned or narrowed are registered; established conclusions are not
included here.
Assumption: The independent variables of the three sets of limited checks in Table
4.1 are n = 2; falsification method: when recalculating according to n = 2, the three
sets of diagonal subcodes can all reach the full distance ℓ(p = 5, ℓ= 2. When the
two rows are the same as (1, 2), the distance between each of the four codewords is 2),
which is consistent with the reading in the table 1/1/2 does not match, but recalculates
item by item according to n = 3 to obtain 1/1/2, which is consistent with the reading
column of Appendix A; assetization destination: n column in Table 4.1 is set to 3, which
is consistent with the enumeration caliber of Theorem 4.2.
Imagine: The missing non-zero elements of Cp · Cp of p = 7 in Table 3.1 are 1, 3, 4, 5,
6; falsification method: the product set of C7 = {2, 5} is {3, 4}, which should be deducted
from F7× {1, 2, 5, 6}; Assetization destination: The missing elements of p = 7 in Table
3.1 are set as 1, 2, 5, 6.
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
[1] L. E. Dickson. Algebraic Theories. New York: Dover Publications, 1959.
[2] L. C. Grove. Classical Groups and Geometric Algebra. Providence: American Math-
ematical Society, 2002.
[3] E. Artin. Geometric Algebra. New York: Interscience Publishers, 1957.
31
[4] J. S. Birman. Braids, Links, and Mapping Class Groups. Princeton: Princeton Uni-
versity Press, 1974.
[5] C. Kassel, V. Turaev. Braid Groups. New York: Springer, 2008.
[6] S. Bigelow. Braid groups are linear. Journal of the American Mathematical Society,
2001, 14(2): 471–486.
[7] E. Verlinde. Fusion rules and modular transformations in 2D conformal field theory.
Nuclear Physics B, 1988, 300: 360–376.
[8] B. Bakalov, A. Kirillov Jr. Lectures on Tensor Categories and Modular Functors.
Providence: American Mathematical Society, 2001.
[9] P. Di Francesco, P. Mathieu, D. Snchal. Conformal Field Theory. New York:
Springer, 1997.
[10] P. Etingof, S. Gelaki, D. Nikshych, V. Ostrik. Tensor Categories. Providence: Amer-
ican Mathematical Society, 2015.
[11] J. H. Conway, R. T. Curtis, S. P. Norton, R. A. Parker, R. A. Wilson. ATLAS of
Finite Groups. Oxford: Oxford University Press, 1985.
[12] R. Lidl, H. Niederreiter. Finite Fields. Cambridge: Cambridge University Press,
1997.
[13] K. Ireland, M. Rosen. A Classical Introduction to Modern Number Theory. New
York: Springer, 1990.
[14] L. de Moura, N. Bjrner. Z3: An Efficient SMT Solver. Tools and Algorithms for the
Construction and Analysis of Systems, 2008, 4963: 337–340.
[15] A. Ignatiev, A. Morgado, J. Marques-Silva. PySAT: A Python Toolkit for Proto-
typing with SAT Oracles. Theory and Applications of Satisfiability Testing, 2018,
10957: 428–437.
[16] Zhou C, Zhou Z. Rigid Fusion Cryptography A: A Post-Quantum Public-Key Cryp-
tographic Framework Based on Fusion Categories and Ocneanu Rigidity. Zenodo,
2026. https://doi.org/10.5281/zenodo.25584973.
[17] Zhou C, Zhou Z. Rigid Fusion Cryptography B: Modular Data Cryptography—A
Security Framework Based on the Topological Spectral Rigidity of the S-Matrix and
T-Matrix. Zenodo, 2026. https://doi.org/10.5281/zenodo.25585164.
[18] Zhou C, Zhou Z. Rigid Fusion Cryptography C: Anyon Cryptography—A Security
Framework Based on Non-Abelian Braiding and Topological Quantum Computation.
Zenodo, 2026. https://doi.org/10.5281/zenodo.25585225.
[19] Zhou C, Zhou Z. Rigid Fusion Cryptography D: Public Coordinate Fibres and Mini-
mal Determining Sets of Symmetric Orthogonal Matrices over Finite Fields. Zenodo,
2026. https://doi.org/10.5281/zenodo.25586084.
32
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
33
Appendix A Recalculation caliber, coverage and boundaries
This appendix records the recalculation aperture and coverage boundaries of limited
readings. The copies accompanying the manuscript are recheck−QRS.py and readings−
QRS.csv, both of which are Python 3 pure standard library programs and do not rely on
floating point, random numbers, external solvers or networking; after the script is checked
item by item, ALL PASS is output in the last line, and the readings are written to CSV
line by line. Copy coverage Cp · Cp coverage scan of 7 ≤p ≤499, four-coordinate single
scalar sixteenth sum necessary conditions (p = 5, 7, 11, 13), Ω3(q) The coordinate code
minimum distance (q = 3, 5, 7), the three sets of checks of the diagonal subcode distance
(n = 3), and the 12-sheet, 6-category, 570-sheet closure of the rank two-dimensional
number product× rank three tensor product. The 1230 label tables, 20 isomorphic classes
and class-wise invariants of Rank 6 come from the classification records of the complete
constraint enumeration. The accompanying script does not rerun the Rank 6 full solution
enumeration; the last three prime zeros in Table 3.3 are derived from Theorem 3.3 and
3.5 and are not rerun by the script.
Appendix B Family-by-family verification of four-coordinate
weights
This appendix expands on the block family check of W0 and W1 in Theorem 3.6. Fixed
K = {1, 2, 3, 4}. Write the two row weights as column vectors vi = (w1
i , w2
i ) ∈F2
p. The
amplitudes of the four types of maximum block families are: the ith amplitude vi of the
four single-point blocks; the amplitudes c(vi−vj), c ∈Cp of the two-point block {i, j}; the
amplitudes of the two disjoint two-point blocks {i, j} and {k, l} c1(vi−vj) and c2(vk −vl);
the amplitude of the four-vertex equal-part bipartite block U|V c(P
i∈U vi −P
j∈V vj).
The injective conditions are: sixteen signed single points are different in pairs; when
two remaining single points are added to each two-point block, eight are different and
pairs are different; when there are two two-point blocks, four are different and pairs are
different; the amplitude vector of the four-vertex block is zero when the two coordinates
are different. There are no ternary blocks because admissible blocks contain only three
categories: one, two and equal parts.
B.1 Family-by-family results of universal weight W0
For W0 = [[1, 2, 0, 0], [0, 0, 1, 3]], the column vectors are v1 = (1, 0), v2 = (2, 0),
v3 = (0, 1), v4 = (0, 3). The first coordinate of the sixteen sums of four single-point blocks
is ±1±2, that is, {±1, ±3}, and the second coordinate is ±1±3, that is, {±2, ±4}; under
p ≥5, each of these two groups has four mutually distinct elements, so each of the sixteen
binary groups is different. Perform symbolic elimination on the remaining three types
of block families one by one to obtain the set of bad prime numbers in Table B.1. The
”prime number range” column in the table lists all 60 prime numbers of 5 ≤p ≤300; for
each block family, possible exceptions and congruences after elimination are also given,
which are consistent.
34
Table B.1. Bad prime numbers for each block family of W0
block family
Number of
blocks or pairs
to check
Bad prime
number
(5 ≤p ≤
300)
elimination
exception
Conclusion
Four single point blocks
1 family 16 and
None
None
All p ≥5 passed
Two-point block {1, 2}+single point 3,4
|Cp| c
None
None
Pass
Two-point block {1, 3}+single point 2,4
|Cp| c
None
None
Pass
Two-point block {1, 4}+single point 2,3
|Cp| c
7
p = 5 or 7; C5
is empty when
p = 5
Only p = 7 fails
Two-point block {2, 3}+single point 1,4
|Cp| c
None
None
by (p = 7 excluded
by c non-square)
Two-point block {2, 4}+single point 1,3
|Cp| c
None
None
Pass
Two-point block {3, 4}+single point 1,2
|Cp| c
None
None
Pass
Two-point block pairing 12|34
|Cp|2 Right
None
None
Pass
Two-point block pairing 13|24
|Cp|2 Right
None
None
Pass
Two-point block pairing 14|23
|Cp|2 Right
None
None
Passed (p = 5
when C5 is empty)
Four-vertex block 12|34
c ∈Fp × \{±1}
(p = 5 including
±2)
None
None
Amplitude (3, −4)
non-zero
Four-vertex block 13|24
c ∈Fp × \{±1}
(p = 5 including
±2)
None
None
Amplitude
(−1, −2) non-zero
Four-vertex block 14|23
c ∈Fp × \{±1}
(p = 5 including
±2)
None
None
Amplitude (−1, 2)
non-zero
The only failed row in Table B.1 is the two-point block {1, 4} plus single points 2 and 3,
which causes a collision when p = 7; when p = 5 C5 is empty, and the check line containing
c of the two-point block is passed empty; but the four-point blocks of d = 2, c = ±2
still exist, and their amplitude vectors (3, −4), (−1, −2), (−1, 2) multiplied by non-zero
c are all non-zero, so the four-vertex block also passes at p = 5. The amplitude vectors
of the four-vertex block are: 12|34 is c((1, 0) + (2, 0) −(0, 1) −(0, 3)) = c(3, −4); 13|24 is
c((1, 0) + (0, 1) −(2, 0) −(0, 3)) = c(−1, −2); 14|23 is c((1, 0) + (0, 3) −(2, 0) −(0, 1)) =
c(−1, 2). For p ≥5, the two coordinates of the three vectors will not be zero at the same
time, so the four-vertex block will never fail.
B.2 p = 7 Witness the family-by-family results of W1
When p = 7, use W1 = [[4, 5, 0, 1], [5, 5, 6, 2]] instead, and the column vectors are
v1 = (4, 5), v2 = (5, 5), v3 = (0, 6), v4 = (1, 2), C7 = {2, 5}. Table B.2 lists the number of
inspection cases and collisions according to the four types of block families.
Table B.2. Block family verification of W1 in p = 7
The following is a one-by-one comparison: ”Block family, number of inspection cases,
comparison object for each case, number of collisions, status”.
Four single point blocks; 1; 16 sums; 0; passed
Two-point block+two single points;6 × 2 = 12; 8 sum values per case; 0; passed
Two two-point blocks; 3 × 2 × 2 = 12; 4 sums per case; 0; Pass
Four vertices divided into two blocks;3 × 2 = 6; the amplitude of the two coordinates
is non-zero; 0; passed
35
The sixteen single-point sums of W1 are different in pairs in F 2
7 ; the twelve two-point
blocks plus two single-point cases each have eight mutually different sums; the twelve
double two-point block cases each have four mutually different sums; the two coordinates
of the amplitude vectors of the six four-vertex blocks are zero at the same time. Therefore,
W1 satisfies all four types of conditions at p = 7. Combined with the results of W0 at
p ≥5 and p̸ = 7, the double-scalar upper bound of Theorem 3.6 holds for all p ≥5.
Appendix C Contribution status, level and misunderstanding
points
This appendix lists the contribution status, proof level, proof location and machine
support of the twelve theorems in a table, and focuses on six points that are easy to
misunderstand. Among the twelve numbered theorems, nine are Proved and three are
Measured; Corollary 3.1 is a Proved corollary and is not included in the twelve num-
bered theorems.
Level L2 means that a complete proof relies on established criteria
and standard lemmas, and L3 means that it relies on quadratic features and or explicit
construction of new proofs.
Table C.1. Status, level and verification methods of the twelve theorems
No.
Status
Hierarchy
Prove
location
Verification method
Theorem 3.1
Proved
L3
3.1
Handwriting block decomposition
Theorem 3.2
Proved
L2
3.2
Handwritten symbols and
Theorem 3.3
Proved
L2
3.3
Three coordinate obstacle restrictions
Theorem 3.4
Proved
L3
3.4
Characteristic sums and Hasse bounds
Theorem 3.5
Proved
L2
3.5
Theorem 3.3, 3.4 and the information world
Theorem 3.6
Proved
L3
3.6
Nuclear argument, W0 and W1
Theorem 4.1
Proved
L3
4.1
Explicit 2 × 2 flips the pair
Theorem 4.2
Proved
L2
4.2
signed subset sum
Theorem 4.3
Proved
L2
4.3
hyperplane union counting
Theorem 5.1
Measured
data
5.2
Complete constraint enumeration and track merging
Theorem 5.2
Measured
data
5.3
Stable subelement order enumeration
Theorem 5.3
Measured
data
5.4
Tensor product and orbital union
Easy to misunderstand point 1: p = 3, the threshold for missing four coordinates
is four, not three.
The information count is only given to 16 ≤27, but the linear
mapping kernel from F 4
3 to F 3
3 is non-zero, and any kernel vector can be written as the
difference of two symbols coordinate by coordinate, so three functionals must collide;
four coordinate functionals are feasible. Easy misunderstanding point 2: The threshold
p ≥19 of Theorem 3.4 cannot be reduced to 11; when p = 11 C11 · C11 is missing 1, 5, 6,
10, and when p = 7 is missing four non-zero elements {1, 2, 5, 6}, both are determined by
Theorem 3.5 The information community is covered separately. Point 3 that is easy to
misunderstand: the only bad prime number of W0 is 7, not 5; C5 of p = 5 is empty, and
the empty line containing c of the two-point block is passed; but the four-point blocks
of d = 2, c = 2, 3 still exist, and their amplitude vectors (3, −4), (−1, −2), (−1, 2) are
non-zero for any c̸ = 0, so the four-point block check still passes.
36
Easy to misunderstand point 4: The total distance one in Theorem 4.1 is an exact
value, not an upper bound; any number of diagonal scalars cannot raise the distance to
two. The formula of Theorem 4.2 is the exact distance of the diagonal subcode in the
scalar channel only. Generally, the fiber distance is only guaranteed not to exceed it, and
the two cannot be confused. Easy to misunderstand point 5: V4 type automorphism not
only appears outside the tensor product subfamily, the 14th type is within the subfamily;
the only ones that appear outside the subfamily are order 3, 6, 24 automorphisms and C3,
S3, and S4 types. Easy to misunderstand point 6: The rank six count 1230 is the number
of label tables, not the number of isomorphic classes; 20 is the number of isomorphic
classes, and neither the degree vector nor the number of non-zero triples are completely
isomorphic invariants. The 11th and 19th classes, the 12th and 18th classes, and the 13th
and 20th classes are three pairs of counterexamples respectively.
Appendix D Recalculation caliber and supplementary data for
rank six classification
This appendix supplements the coordinate order of rank six enumerations, tensor
product subfamily and SU(2)5 identification caliber. The rank-six non-trivial index is 1
to 5, and the free coordinate traverses all triples satisfying 1 ≤i ≤j ≤k ≤5, arranged in
lexicographic order at 35 positions; the bth bit is 1, which means N k
ij = 1. The associative
law traverses i, j, k, l ∈{1, 2, 3, 4, 5} and the intermediate index m ∈{1, 2, 3, 4, 5};
exchange and self-duality have been represented by triples in the free coordinate layer,
and the unitary axiom is fixed by the single column value of the index 0. Direct axiom
review expands 35 bits into a complete 6 × 6 × 6 table, then verifies the four axioms one
by one, and verifies that the integer counts on both sides of each associative law equation
are equal.
D.1 Counting, orbital and group complex calculation chains
Masks for complete enumerations are recorded in a uniform 35-bit format, and set
comparisons do not depend on output order. Rank six has a total of 1230 masks; direct
axiomatic checking returns true table-by-table for all outputs. When merging the orbits,
120 permutations of S5 are taken, and the simultaneous permutation index is used for
each mask and the 35-bit dictionary-ordered one with the smallest value is taken as the
representative; the fiber size and stabilizer of each representative are counted to obtain
the orbital size distribution and automorphism order distribution. The stable sub-element
orders are obtained by checking whether the table remains unchanged element by element
in S5; the correspondence between the distribution of the six element orders and the group
type is Table D.1.
37
Table D.1. Correspondence between the element order distribution and group type of
automorphism groups
group type
Element order
distribution
number of isomorphic
classes
Label table
number
Each type of
track size
C1
(1 : 1)
6
720
120
C2
(1 : 1, 2 : 1)
4
240
60
C3
(1 : 1, 3 : 2)
3
120
40
V4
(1 : 1, 2 : 3)
4
120
30
S3
(1 : 1, 2 : 3, 3 : 2)
1
20
20
S4
(1 : 1, 2 : 9, 3 : 8, 4 : 6)
2
10
5
D.2 Identification of tensor product subfamily and SU(2)5
The construction of the tensor product subfamily directly uses complete enumeration
to output all rank two tables (2 tables) and rank three tables (6 tables). For each pair
of tables, generate a rank six table according to (N2 ⊗N3)k,k(′)
(i,i′),(j,j′) = N k
ijN k′
i′j′; 12 pairs
are generated 12 different number tables. Taking S5 orbits for each generation table, the
union of orbits is exactly 570, falling into the six isomorphism classes 1, 2, 3, 5, 7, and 14.
The SU(2)5 table is generated according to the fifth-order Verlinde rule: the non-trivial
index i, j, k ∈{1, . . . , 5}, when |i −j| ≤k ≤min(i + j, 10 −i −j) and i + j + k is an
even number, it takes 1, otherwise it takes 0; the additional indicator is 0 The unitary
value of . The generated table takes the normalized representative and compares it with
the 20 orbital representatives, and it hits the 3rd category.
The number of tensor product generation tables is 12, while the number of orbit closure
tables is 570; the difference of 558 comes from the S5 relabeling of these 12 tables. The
570 cards are broken down by category into Category 1 120, Category 2 120, Category
3 120, Category 5 120, Category 7 60, Category 14 30. The 14 categories outside the
subfamily are broken down according to track size: 120 in two categories (categories 4
and 6) with a total of 240 photos; 60 in three categories (categories 8, 9, and 10) with a
total of 180 photos; 40 in three categories (categories 11, 12, and 13) with a total of 120
photos; 30 in three categories (categories 15, 16, and 17) in a total of 90 photos 20 sheets
in one category of 20 (category 18); 10 sheets in two categories of 5 (categories 19 and
20); a total of 240 + 180 + 120 + 90 + 20 + 10 = 660 sheets.
D.3 Program Boundaries and Undone Extrapolation
The rank-six output of the complete constraint enumeration is an exact total solution
count: all 35 candidates are screened by associative constraints, and then the output
1230 tables are reviewed one by one for axioms; there is no sampling or search truncation.
Direct axiom review is redone independently after the enumeration, without relying on
the enumeration internal state. The program does not extrapolate rank seven, nor does
it solve the F matrix or braiding equations for each of the 20 classes; these gaps are
registered as open bounds in Section 6.
38
Appendix E Expansion calculation of key formulas
This appendix writes out all the algebraic steps omitted in Theorem 3.4 and Theorem
4.3 to facilitate line-by-line review.
E.1 Expansion of quadratic eigensum
Let p ≡3 mod 4, t ∈Fp×\{±1}. Calculate P
a∈Fp χp(1−a2) first. Since χp(−1) = −1,
the sum is equal to −P
a∈Fp χp(a2 −1).
For any non-zero c ∈Fp, there is a stan-
dard identity P
a∈Fp χp(a2 −c) = −1; taking c = 1 we get P
a∈Fp χp(a2 −1) = −1,
so P
a∈Fp χp(1 −a2) = 1.
Then subtract the term χp(1) = 1 of a = 0, and we get
P
a∈Fp× χp(1 −a2) = 0.
Similarly, the substitution b = t/a is a bijection of Fp× onto itself, so P
a∈Fp× χp(1 −
t2/a2) = P
b∈Fp× χp(1 −b2) = 0. Expanding the indicator function sum R of N(t), the
principal sum of the three terms is (p −1) + 0 + 0 = p −1. The cross term is
C = P
a̸=0 χp(1 −a2)χp(1 −t2/a2).
For a̸ = 0, since 1−a2 = −(a2−1) and χp(−1) = −1, there is χp(1−a2) = −χp(a2−1);
and because 1−t2/ a2 = (a2 −t2)/ a2 and χp(a2) = 1, there is χp(1−t2/a2) = χp(a2 −t2).
Multiply the two factors to get
C = −P
a̸=0 χp((a2 −1)(a2 −t2)).
Let x = a2. For each x ∈Fp×, the number of solutions to the equation a2 = x is equal
to 1 + χp(x), so
C = −P
x∈Fp×(1 + χp(x))χp((x −1)(x −t2)).
The brackets are divided into two parts. The first part is P
x∈Fp× χp((x−1)(x−t2)); fill
in the term x = 0 χp(t2) = 1, and use the characteristics of mutually different zero-point
quadratic polynomials and P
x∈Fp χp((x−1)(x−t2)) = −1, the first part is −1−1 = −2.
The second part is P
x∈Fp χp(x(x −1)(x −t2)), which is exactly E(t) (the integrand at
x = 0 is 0, and supplementation does not change the value). The total in parentheses
is −2 + E(t), multiplied by the preceding negative sign, we get C = 2 −E(t).
So
R = (p −1) + 0 + 0 + C = p + 1 −E(t).
Finally, the boundary points are deducted. When a = ±1 1 −a2 = 0, the first factor
1 + 0 = 1; the second factor 1 + χp(1 −t2), the total contribution of the two points is
2(1 + χp(1 −t2)). When a = ±t, the second factor is 1, the first factor is 1 + χp(1 −t2),
and the contribution of the two points is also 2(1 + χp(1 −t2)). The total contribution
of the four points on the boundary is 4(1 + χp(1 −t2))). Therefore
N(t) = (R −4(1 + χp(1 −t2)))/ 4 = (p + 1 −E(t) −4 −4χp(1 −t2))/ 4 = (p −3 −
4χp(1 −t2) −E(t))/ 4.
From the Hasse bound |E(t)| ≤2√p, we get N(t) ≥(p−3−4−2√p)/ 4 = (p−7−2√p)/
4. When p ≥19 p −7 > 2√p, so N(t) > 0; N(t) is an integer, so N(t) ≥1. This is
completely consistent with the formula of Theorem 3.4 of the text.
E.2 Expansion of hyperplane counting
In Theorem 4.3, a bad matrix is a W such that some non-empty I matches ε ∈{±1}I and
some j satisfies P
i∈I εj
iwi = 0. Fixing I, ε, j, this equation involves only |I| components
39
in row j, with at least one non-zero coefficient, and is therefore a homogeneous hyperplane
of codimensionality one in Fℓ×n
p
with the number of elements pℓn−1. Different (I, ε) may
give the same hyperplane. For example, I takes a single point and ε takes the opposite
sign. There is only one negative sign. Therefore, the total number of bad matrices is at
most ℓ(3n −1)pℓn−1. The repeated counting here will only make the upper bound larger
and does not affect the existence conclusion. The total logarithm of non-empty I with the
symbol ε is Pn
k=1 C(n, k)2k = (1 + 2)n −1 = 3n −1. When ℓ(3n −1) < p, the number of
bad matrices is strictly less than pℓn, so there is a good matrix.
E.3 p = 3 Expansion of kernel dimension
The lower bound of Corollary 3.1 can be written as a linear algebraic proposition: for
any m > ℓ, the kernel dimension of the linear map W : F m
3 →F ℓ
3 is at least m −ℓ≥1.
Take nonzero v ∈ker W. Write vi as εi −ε′
i coordinate by coordinate: F3 = {0, 1, −1};
0 = 1 −1, 1 = (−1) −1 (because −1 −1 = −2 = 1), −1 = 1 −(−1) (because 1 + 1 =
2 = −1). Then ε, ε′ ∈{±1}m and ε −ε′ = v. Complement ε, ε′ to n coordinates and
embed Ωn(3), the two matrices share all public coordinates, the difference vector is only
supported within K and Wv = 0, a contradiction. This argument only uses p = 3 when
{±1} = {1, −1} is exactly all the non-zero elements of F3 and can make sign differences
for any vector; for p ≥5, Fp has more non-zero elements than {±1}, the kernel vector is
no longer necessarily written as a sign difference, so the lower bound cannot be moved to
p ≥5, which is why the general boundary of p ≥5 is still open.
E.4 Coordinate witness of total distance one
The matrix pairs of Theorem 4.1 are in direct and complement unit blocks when n > 2:
S = [[0, 1], [1, 0]] ⊕In−2, S′ = [[0, −1], [−1, 0]] ⊕In−2. The symmetry is obvious;
S2 = [[1, 0], [0, 1]] ⊕I = I, S′2 = [[1, 0], [0, 1]] ⊕I = I. The diagonal elements are
all the same (the first two are 0 and the rest are 1), and the off-diagonal coordinates are
all the same except (1, 2) which are 1 and −1 respectively. This witness is valid for all
odd prime numbers p, because 1̸ = −1 mod p; the attached copy directly calculates matrix
multiplication verification on p = 3, 5, 7, 11, and 13.
Appendix F A step-by-step review of the twelve theorems
This appendix reviews the proof chain of the twelve theorems one by one by number,
recording the dependencies, key equations, possible gaps and final judgments cited by
each theorem. The review criteria are: the handwritten proof must be gradually trace-
able to the previous definition or established lemma; the machine measurement must
give complete enumeration readings and direct axiom review; any link that relies on the
correctness of the external solver must have a trust boundary written down.
F.1 Review of the nine handwritten theorems
The proof of Theorem 3.1 goes in two directions. Forward: If ΦW is injective on Ωn(q),
40
then it is limited to only flipping the sub-fibers of the inner diagonal coordinates of K and
is still injective; take the outer vertices of K as unit blocks, relabel K as bijection as 1,
. . ., m, and get Ωm(q) The same weight mapping on, so mq(n, K) ≥mq(m, {1, . . . , m}).
Reverse: If the observations of two different matrices on Ωm(q) are the same, embed
them into n coordinates according to K and complement the unit blocks at the remaining
vertices to obtain a pair of different matrices in Ωn(q) with the same observations, so
mq(n, K) ≤mq(m, {1, . . . , m}). In both directions, only the basic criterion that the block
support completely falls within K is used, and no additional conditions of n are introduced.
The review is judged as passed and the gap is zero.
The proof of Theorem 3.2 is divided into p = 3 and p ≥5. When p = 3 ℓ= 1 has only
3 scalar values, and the four diagonal symbol vectors cannot be injective; ℓ= 2 directly
reads out two coordinates, so the value is 2. When p ≥5, the four single-point sums of
the weight (1, 2) are 3, 1, −1, −3, and any two differences belong to {2, 4, 6}; when p = 5,
5 is not divisible by 2, 4, 6, and when p > 5, it is even less divisible, so the four sums
are different. The two-point block amplitude c(1 −2) = −c, c ∈Cp is non-zero, so the
two-point block condition passes. The review judgment is passed; the non-zero amplitude
of the two-point block of p = 5 is directly derived from c ∈F5× without degradation.
The proof of Theorem 3.3 restricts the observations of any |K| ≥3 to any subset of
three points K0. If a single scalar is injective on the entire set, it will also be injective on
the sub-fiber that only flips the three coordinates within K0 and the other coordinates are
fixed; the three single-point blocks and three two-point block conditions of this sub-fiber are
exactly the input of the three-coordinate single scalar classification. When the modulus
four is one, the three-coordinate classification gives that the product of the quadratic
features of the three edges is equal to χp(−1) = 1, but the feasibility of three edges at the
same time requires that the features of the three edges are all −1 and the product is −1,
which is a contradiction. The review is passed; this theorem explicitly relies on a series
of established three-coordinate classifications, labeled L2 in Table C.1.
The core of the proof of Theorem 3.4 is N(t) = (p −3 −4χp(1 −t2) −E(t))/ 4.
Review item by item: The four indicator function expansion terms are p −1, 0, 0 and
C; C = −P
a̸=0 χ((a2 −1)(a2 −t2)) = 2 −E(t), in which χp(−1) = −1 and χp(a2) = 1.
Each of the four points on the boundary contributes 1+χp(1−t2), and the total deduction
is 4(1 + χp(1 −t2)). Sort out N(t) = (p −3 −4χ −E)/ 4. From |E| ≤2√p, N(t) ≥
(p −7 −2√p)/ 4; p ≥19 when the formula is positive, test p = 19 to (12 −2√19)/
4 ≈0.82 > 0. Therefore, each t ∈Fp × \{±1} belongs to the product set; ±1 does not
belong to the product set, which is given by the sign change of the quadratic characteristic
after inversion. The review judgment is passed; the external reference of the Hasse bound
is a standard theorem in the literature [13].
The proof of Theorem 3.5 is divided into three situations. When p ∈{3, 7, 11}, the
sum of sixteen single points needs to embed p values, 16 > p, a collision must occur. By
Theorem 3.3, any three-point subset has failed when p ≡1 mod 4. When p ≡3 mod 4 and
p ≥19, if the sixteen single-point sums are not completely different, it has failed; if they
are completely different, then the difference between the four weights is non-zero and there
41
is no non-trivial signed zero sum. Examine the pairings {1, 2} and {3, 4}: If (w1 −w2)/
(w3 −w4) ∈{±1}, then the two side differences are equal or opposite, giving a non-trivial
signed relationship, which is inconsistent with the sixteen sums; otherwise, the ratio is
not {±1}, which exists by Theorem 3.4 c1, c2 ∈Cp makes c1(w1 −w2) = ±c2(w3 −w4),
the amplitudes of two disjoint two-point blocks are equal, signed and ±α ± β collide. The
review judgment is passed; c1, c2 non-zero is guaranteed by Cp ⊆Fp×.
The proof of Theorem 3.6 is divided into p = 3 and p ≥5. When p = 3, the coefficient
mapping F 4
3 →F ℓ
3 of any ℓ≤3 is non-zero, take the kernel vector v, and write vi
coordinate by coordinate as εi −ε′
i (0 = 1 −1, 1 = (−1) −1, −1 = 1 −(−1)), get a
diagonal matrix pair that shares all public coordinates, so the injection fails; ℓ= 4 It is
feasible to directly read out the four coordinates, and the value is 4. When p ≥5, W0
checks four types of block families: four single points and sixteen tuples are different from
each other; six two-point blocks plus two single points all pass except the {1, 4} line of
p = 7; three groups of double two-point blocks and three groups of four-vertex blocks all
pass; p = 7 is switched to W1, and all four types of block families pass. The review is
judged to be passed; p = 7 Witness and family-by-family verification of W0 are shown in
appendix B and appendix H.
The proof of Theorem 4.1 gives S = [[0, 1], [1, 0]] ⊕In−2 and S′ = [[0, −1], [−1,
0]] ⊕In−2. The symmetry is directly visible; the first two rows of blocks of S2 and S′2
are equal to the unit matrix, and the rest are unit blocks, so they belong to Ωn(p). The
diagonal coordinates are all the same: the first two points are 0, and the rest are 1; the
off-diagonal coordinates only take 1 and −1 respectively at (1, 2), and the rest are all 0.
The value of any diagonal scalar functional is a linear combination of diagonal elements,
so all scalar values of the two are the same. The observation vectors differ by only one
coordinate, a distance of 1. The review judgment is passed; p is any odd prime number,
1̸ = −1.
The proof of Theorem 4.2 takes two diagonal matrices diag(ε) and diag(ε′), let I be a
coordinate set with different signs, δ = ε −ε′ on I is equal to 2ε, on I Outside is 0. The
jth scalar difference is P
i∈I 2εi wj
i , since p is odd prime, 2 reversible, which is zero if
and only if P
i∈I εi wj
i = 0. Therefore, the distance between two codewords is exactly the
number of non-zero coordinates; the formula is obtained by taking the minimum value of
all non-empty I and ε. General fibers contain diagonal subcodes, so dscalar ≤d∆. The
review is judged as passed; I and −ε may give the same difference vector, but repetition
in the minimization does not affect the result.
The proof of Theorem 4.3 is hyperplane union counting. For each non-empty I, ε ∈
{±1}I, j, the equation P
i∈I εi wj
i = 0 is a non-zero homogeneous linear equation in
Fℓ×n
p
, and the solution space is pℓn−1. The total number of bad matrices does not exceed
ℓ(3n −1)pℓn−1; when p > ℓ(3n −1) it is strictly less than pℓn, so there is a good matrix.
The sum of a good matrix to all non-empty I, ε, j is non-zero, and according to the
formula of Theorem 4.2, we get d∆= ℓ. The review judgment is passed; repeating the
hyperplane only makes the upper bound of the union larger, and the direction is safe.
42
The review conclusion of the handwritten nine theorems is consistent: the dependence
graph is acyclic, the constants and symbols are consistent in the text and appendix E, and
the direction and strictness of all inequalities have been checked item by item. The only
thing that requires external standard results is the Hasse bound of Theorem 3.4, which
has been marked in the text [13]; the three-coordinate classification is an established
input of the series, which has been marked in Theorem 3.3 and Table C.1.
F.2 Review of the three measurement theorems
The proof chain of Theorem 5.1 is: the complete constraint enumeration obtains the rank
two to rank six counts 2, 6, 22, 132, 1230; all 1230 masks of rank six pass the direct axiom
review; the 120 permutations of S5 are merged into orbits to obtain 20 representatives; the
orbit size distribution and the automorphism order distribution satisfy the product 120;
the Burnside weight sum is 2400. The review judgment is passed; the trust boundary is the
complete constraint enumeration and table-by-table axiom review, and the accompanying
copy of the manuscript covers 12, 6, and 570 readings of the tensor product subfamily.
The proof chain of Theorem 5.2 is: calculate the S5 stabilizer one by one for 20 repre-
sentatives and enumerate the order of each element, and obtain six element order distri-
butions; each distribution uniquely corresponds to C1, C2, C3, V4, S3, S4 according to
group theory; the six types of distribution counts are 6, 4, 3, 4, 1, 2 respectively; accord-
ing to the label table, the number of automorphism orders 1, 2, 3, 4, 6, 24 is calculated
as 720, 240, 120, 120, 20, 10; maximum order 24. The review judgment is passed; the
distinction between V4 and C4 is confirmed by the fact that the stabilizer does not contain
fourth-order elements, and the distinction between S3 and C6 is confirmed by the fact that
the stabilizer contains three second-order elements and two third-order elements.
The proof chain of Theorem 5.3 is: the product of 2 tables of rank 2 and 6 tables of rank
3 generates 12 tables with different labels; taking the S5 orbital closure, we get 570 tables,
hitting categories 1, 2, 3, 5, 7, and 14; subtracting 570 from the total set of 1230, we get
660 tables, 14 categories;SU(2)5 After being generated and normalized according to the
Verlinde rule, it hits the 3rd category; there are six rigid categories, including four within
the tensor product subfamily (categories 1, 2, 3, and 5) and two outside the subfamily
(categories 4 and 6); orders 3, 6, 24 and group types C3, S3, and S4 are outside the
subfamily, and type V4 appears both inside and outside the subfamily. The review was
judged to be passed; the tensor product subfamily is defined by orbital closure, and the
difference between the 12 generation tables and the 570 closure tables has been noted in
the text.
Table F.1. Summary of review of twelve theorems
The following is a one-by-one comparison: ”numbering, dependencies, review points,
and judgment.”
Theorem 3.1 ; basic block criterion; restriction and embedding directions; passed
Theorem 3.2 ; signed sum; p = 3 and p ≥5 divide and conquer; by
43
Theorem 3.3 ; Three-coordinate classification; Three-point subset restriction; Pass
Theorem 3.4 ; Hasse bound; characteristic sum and boundary deduction; via
Theorem 3.5 ; Theorem 3.3, 3.4; the three cases cover all odd prime numbers; by
Theorem 3.6 ; nuclear argument and W0, W1; p = 3 and p ≥5 divide and conquer;
passed
Theorem 4.1
; explicit flipping of pairs; symmetric orthogonal and single coordinate
differences; via
Theorem 4.2 ; factor 2 reversible; signed subset sum; via
Theorem 4.3 ; hyperplane count; union is strictly smaller than the entire space; by
Theorem 5.1 ; complete constrained enumeration; axiom review with Burnside; passed
Theorem 5.2 ; Stabilizer enumeration; element-order distribution identification group
type; by
Theorem 5.3 ; tensor products and orbits; 12 generators, 570 closures; via
Appendix G Complete list of group types and element orders of
rank six and twenty
This appendix expands the automorphism information in Table 5.3 into group types,
element-order distributions and orbital products by category. The ”product” column in
the table is the order of the orbital multiplication automorphism, and all 20 rows are equal
to 120; the total is 20 × 120 = 2400, which is consistent with the Burnside fixed point
sum. The group type column is uniquely determined by the element order distribution.
The element order notation a:b means that there are b elements with order a.
44
Table G.1. Group type, element order distribution and orbital product of 20 classes of rank six
class
group
type
Element order distribution
Orbit
automorphic
order
product
Tensor
SU(2)5
1
C1
1:1
120
1
120
Yes
No
2
C1
1:1
120
1
120
Yes
No
3
C1
1:1
120
1
120
Yes
Yes
4
C1
1:1
120
1
120
No
No
5
C1
1:1
120
1
120
Yes
No
6
C1
1:1
120
1
120
No
No
7
C2
1:1,2:1
60
2
120
Yes
No
8
C2
1:1,2:1
60
2
120
No
No
9
C2
1:1,2:1
60
2
120
No
No
10
C2
1:1,2:1
60
2
120
No
No
11
C3
1:1,3:2
40
3
120
No
No
12
C3
1:1,3:2
40
3
120
No
No
13
C3
1:1,3:2
40
3
120
No
No
14
V4
1:1,2:3
30
4
120
Yes
No
15
V4
1:1,2:3
30
4
120
No
No
16
V4
1:1,2:3
30
4
120
No
No
17
V4
1:1,2:3
30
4
120
No
No
18
S3
1:1,2:3,3:2
20
6
120
No
No
19
S4
1:1,2:9,3:8,4:6
5
24
120
No
No
20
S4
1:1,2:9,3:8,4:6
5
24
120
No
No
The columns of Table G.1 are checked below. The number of categories according to
group type: C1 has six categories, C2 has four categories, C3 has three categories, V4 has
four categories, S3 has one category, and S4 has two categories, totaling 20. Statistics by
track size: 120 Category 6, 60 Category 4, 40 Category 3, 30 Category 4, 20 Category
1, 5 Category 5, totaling 6 × 120 + 4 × 60 + 3 × 40 + 4 × 30 + 1 × 20 + 2 × 5 = 1230.
Statistical label table according to automorphism order: 1st order 6 × 120 = 720, 2nd
order 4×60 = 240, 3rd order 3×40 = 120, 4th order 4×30 = 120, 6th order 1×20 = 20,
24th order 2 × 5 = 10, totaling 1230. The tensor column is yes, there are 1, 2, 3, 5, 7, 14
categories, orbits and 120 + 120 + 120 + 120 + 60 + 30 = 570; the tensor column is no,
there are 14 categories of orbits and 660.
Table G.1 also shows that the distinction between different groups of the same order
only occurs at order 4: the stable sub-orders of categories 14 to 17 are all 4, but the
element order distributions are all three second-order elements plus the identity element
among the four elements, that is, V4, excluding the fourth-order element; therefore, there
is no C4-type automorphism. Class 18 of order 6 contains three second-order elements
and two third-order elements, so it is S3, not cyclic group C6 (the order distribution
of C6 should be 1:1, 2:1, 3:2, 6:2). Classes 19 and 20 of order 24 contain six fourth-
order elements, eight third-order elements, and nine second-order elements, which are
consistent with the element order distribution of S4.
45
Appendix H The connection between finite verification and all-
prime elimination
This appendix explains why the check of W0 in Theorem 3.6 is not a limited spot
check only on 5 ≤p ≤300.
The copy accompanying the manuscript checks the 60
prime numbers of 5 ≤p ≤300 one by one, and confirms that the set of bad prime
numbers is {7}; the proof of Theorem 3.6 needs to be true for all p ≥5, p̸ = 7, so it is
necessary to eliminate the elements family by family, and transform the collision condition
of each block family into a finite number of integer coefficient divisibility conditions. The
following takes the only failed row two-point block {1, 4} plus single points 2 and 3 as
an example to write the complete elimination, and give the zero structure arguments for
the remaining families.
H.1 Two-point block {1, 4} plus elimination of single points 2 and 3
The column vectors of W0 are v1 = (1, 0), v2 = (2, 0), v3 = (0, 1), v4 = (0, 3). Fixed
c ∈Cp, the amplitude of the two-point block {1, 4} is α = c(v1 −v4) = (c, −3c). The
signed sum after adding single points 2 and 3 is (s1c + 2s2, −3s1c + s3), where s1, s2,
s3 ∈{±1}. Assume that two sets of symbols (s1, s2, s3) and (s′
1, s′
2, s′
3) give the same
sum, then there exists A = s1c −s′
1c that satisfies
A = s1c −s′
1c = 2(s′
2 −s2), and −3A = s′
3 −s3.
If A̸ = 0, then s′
1 = −s1, A = 2s1c, and then from the first formula A ∈{±4}, from the
second formula −3A ∈{±2}. The four combinations respectively give −3A −(s′
3 −s3)
which belongs to {−14, −10, 10, 14}, so p is evenly divided by 10 or 14, that is, p = 5 or
7; when p = 5, C5 is empty, c does not exist, and only p = 7 remains. If A = 0, then
s′
1 = s1, c = c, and s′
2 = s2, s′
3 = s3, the two groups are the same and there will be no
collision. This line therefore fails only at p = 7 over all p ≥5, consistent with the limited
checking of the accompanying copy.
The remaining two-point block rows can be eliminated in the same way. For example,
the amplitude of the two-point block {1, 2} is c(v1 −v2) = (−c, 0), the vectors of the
remaining single points 3 and 4 are (0, 1), (0, 3), and the signed sum is (−s1c, s2 + 3s3);
the first coordinate only takes ±c Two non-zero values, so s1 is uniquely determined by
the first coordinate. The four values of the second coordinate ±1 ± 3 are {4, −2, 2, −4},
and they are different under p ≥5 (any two differences belong to {±2, ±4, ±6, ±8}, odd
prime numbers p ≥5 does not divide any of the non-zero numbers). Therefore, all p ≥5
in this line pass. The amplitude of the two-point block {1, 3} is c(v1 −v3) = (c, −c), the
remaining single points are v2 = (2, 0), v4 = (0, 3), and the sum is (s1c + 2s2, −s1c + 3s3);
the two coordinates are eliminated simultaneously c and the sign, we get A = s1c −s′
1c
simultaneously equal to 2(s′
2 −s2) and 3(s3 −s′
3), if A̸ = 0 then A ∈{±4} and A ∈{±6}
are simultaneously true, requiring p to be divisible 4 ± 6 is 2 or 10, and the odd prime
number p ≥5 is only p = 5; while C5 is empty; if A = 0, the two groups are the
same. Therefore, this line passes p ≥5. The amplitude of the two-point block {2, 3} is
c(v2 −v3) = (2c, −c), the remaining single points are v1 = (1, 0), v4 = (0, 3), and the sum
is (2s1c+s2, −s1c+3s3); let A = s1c−s′
1c, the two coordinates give 2A = s′
2−s2 ∈{0, ±2}
and A = 3(s3 −s′
3) ∈{0, ±6}, if A̸ = 0 then A ∈{±1} ∩{±6}, forcing p = 5 or 7; C5 is
46
null when p = 5, A = ±1 when p = 7 gives c = ±1/ 2 ≡±4, and 1 −c2 ≡1 −2 = −1 is
non-square, c /∈C7, so there is no collision. The amplitude of the two-point block {2, 4}
is c(v2 −v4) = (2c, −3c), the remaining single points are v1 = (1, 0), v3 = (0, 1), and
the sum is (2s1c + s2, −3s1c + s3); the same law A = s1c −s′
1c, the two coordinates give
2A ∈{0, ±2} and 3A ∈{0, ±2}, if A̸ = 0 then A ∈{±1} ∩{±2/3}, forcing p|1 or p|5,
the odd prime number p ≥5 is only p = 5, and C5 is empty, so there is no collision. The
amplitude of the two-point block {3, 4} is c(v3 −v4) = (0, −2c), and the remaining single
points are v1 = (1, 0), v2 = (2, 0). The second coordinate uniquely determines the sign.
The four values of the first coordinate ±1 ± 2 = {±1, ±3} are in p ≥5 The following two
are different, so there is no collision.
H.2 Full prime number verification of double two-point blocks and four-vertex
blocks
There are three pairs in the Double Two Point Block section. Taking 12|34 as an
example, the two amplitudes are α = c1(v1 −v2) = (−c1, 0) and β = c2(v3 −v4) =
(0, −2c2).
With signed sum (s1α + s2β) = (−s1c1, −2s2c2), the first coordinate only
depends on s1 and c1, and the second coordinate only depends on s2 and c2; because c1,
c2 ∈Fp× is non-zero, and p is an odd prime number, s1 is uniquely determined by the first
coordinate, s2 is uniquely determined by the second coordinate, four and two are different.
For 13|24, α = c1(v1 −v3) = (c1, −c1), β = c2(v2 −v4) = (2c2, −3c2); if (s1, s2) and (s′
1, s′
2)
give the same sum, let X = s1c1 −s′
1c1, Y = s′
2c2 −s2c2, from the two coordinates, we can
get X = 2Y and X = 3Y respectively, so Y = 0, X = 0, and then s1 = s′
1, s2 = s′
2, no
collision. For 14|23, α = c1(v1 −v4) = (c1, −3c1), β = c2(v2 −v3) = (2c2, −c2); the same
law X = s1c1 −s′
1c1, Y = s′
2c2 −s2c2, the two coordinates give X = 2Y and 3X = Y , and
together we get X = 6X, that is, 5X = 0; because p = 5 when C5 is empty, when p̸ = 5
X = Y = 0, there is still no collision. Therefore, all odd prime numbers p ≥5 are passed
by the three sets of double two-point blocks.
The three groups of two-part splitting of the four-vertex block give the amplitude
vectors c(3, −4), c(−1, −2), c(−1, 2), where d = 2 The parameter range of the partial
block is c ∈Fp × \{±1} (p ≥7 Cp, {2, 3} when p = 5). Since c is non-zero, whether
the amplitude vector is zero depends only on the two coordinates of the vector in the
brackets. For p ≥5, the four integers 3, −4, −1, −2, and 2 are all non-zero modulus p;
the two coordinates in each set of brackets are (3, −4), (−1, −2), (−1, 2). There is no set
of two coordinates that are zero at the same time, so the three amplitude vectors are all
non-zero. This part passes for all odd prime numbers p.
H.3 Four single-point blocks and the boundaries of p = 5, 7
The first coordinate of the sixteen sums of four single-point blocks is ±1 ± 2, that is,
{±1, ±3}; the second coordinate is ±1 ± 3, that is, {±2, ±4}. Under p ≥5, the four
values ±1 and ±3 are different (if 1 = −1 then p = 2; 1 = 3 is impossible; 1 = −3 then
p = 4; −1 = 3 then p = 4; −1 = −3 Impossible; 3 = −3 then p = 3, all excluded), ±2
and ±4 four values are different in the same way (use p = 3 to exclude 3). Therefore, the
sixteen dyads are all different from each other. In particular, when p = 5, ±1 = {1, 4},
±3 = {3, 2} are exactly all non-zero elements, ±2 = {2, 3}, ±4 = {4, 1} are also exactly
all non-zero elements, sixteen combinations traverse F 2
5 The middle points are mutually
47
distinct; this explains that W0 still satisfies the single-point condition when p = 5 even
if C5 is empty.
Combine the above three sections: the four single-point block pairs p ≥5 all pass;
the double two-point block pair all odd prime numbers p ≥5 Also included); among the
six two-point blocks plus two single-point lines, the {1, 4} line only failed at p = 7, and
the remaining five lines all passed for p ≥5; three groups of double two-point blocks all
passed. Therefore, all the bad prime numbers of W0 are exactly {7}. p = 7 All four types
of block families passed after replacing W1 (Appendix B Table B.2); p = 3 The value 4
is given by the nuclear argument and the four coordinate functionals. At this point, the
all-prime proof of Theorem 3.6 is closed. The 60 prime number checks of 5 ≤p ≤300 in
the accompanying manuscript are consistent with the above elimination conclusion item
by item.
Appendix I Symbol Index and Reading Path
This appendix provides an index of the main symbols of the full text and three reading
paths. The ”first occurrence” in Table I.1 refers to the chapter in which it is defined or
first used, and the ”association theorem” refers to the numbered theorem or conclusion
that the symbol mainly serves. The table does not include symbols not used in the text,
nor variable names that appear only within the calculation script.
48
Table I.1. Main symbols, objects and association theorems
symbol or
object
meaning
first
appearance
correlation
theorem
Ωn(q)
Set of symmetric orthogonal matrices on Fq
Section 2
Theorem 3.1 −
3.6, 4.1
En, Dn, On
Upper triangular, diagonal, non-diagonal coordinate sets
Section 2
Theorem 3.1,
4.1
K, m, |K|
Missing diagonal sets, sizes, missing numbers
Section 2
Theorem 3.1,
3.6, Corollary
3.1
Lw, W
Diagonal scalar functionals and weight matrices
Section 2
Theorem 3.2,
3.6, 4.2, 4.3
mp(n, K)
Minimum number of diagonal functionals
Section 2
Theorem 3.1,
3.2, 3.6
χp, Cp
Quadratic Characteristics and Unit Circle Square Sets
Section 2
Theorem 3.3,
3.4, 3.5
E(t)
Cubic characteristic sum
Section 2
Theorem 3.4,
Appendix E
W0, W1
Universal weights and p = 7 witness
Theorem 3.6
Theorem 3.6,
Appendix B, H
d∆(W)
Diagonal minimum distance
Theorem 4.2
Theorem 4.2,
4.3
dscalar(W)
Scalar channel full fiber distance only
Theorem 4.2
Theorem
Sections 4.2
and 4.5
Nk
ij
Fusion table structure constants
Section 2
Section 5 All
r, C(r + 1, 3)
Rank and number of free coordinates
Section 2.1
Theorem 5.1
Sr−1, S5
Zero-preserving indicator replacement group
Section 2
Theorem 5.1,
5.3
Aut(N)
Fusion table automorphism group
Section 2
Theorem 5.1,
5.2
C1, C2, C3
Trivial group, second-order group, third-order group
Theorem 5.2
Theorem 5.2,
Table G.1
V4, S3, S4
Klein’s quaternary group and symmetry group
Theorem 5.2
Theorem 5.2,
Table G.1
1230, 20
Rank six labeled table numbers and isomorphic class numbers
Theorem 5.1
Theorem 5.1,
5.3
570, 660
Internal and external numbers of tensor subfamily
Theorem 5.3
Theorem 5.3
SU(2)5
Fifth order Verlinde fusion table
Theorem 5.3
Theorem 5.3,
Appendix D
orbital closure
S5 orbital union of tensor product generation tables
Section 5.4
Theorem 5.3
Complete
constraint
enumeration
Rank six classification and review caliber
Section 5.1,
Appendix D
Theorem 5.1
The first reading path is the main line of proof: Section 2 reads the definition and
four axioms, Section 3 reads the four-coordinate threshold, Section 4 reads the distance
boundary, and Section 6 reads the open interface. The second reading path is the main
line of data: Sections 5.2 to 5.5 read the complete classification of rank six.
Table
5.3 shows the class-by-class data. Appendix D and G are tensor product, SU(2)5 and
group expansion respectively. The third reading path is the main line of recalculation:
appendix A reads the caliber and boundary of the recalculation, appendix B and H reads
the family-by-family verification of four-coordinate weights and all-prime elimination,
appendix F reads the step-by-step proof review of the twelve theorems, and appendix
J reads the accompanying manuscript recalculation, reading account book and hash.
Three paths share the same set of readings: rank count 2, 6, 22, 132, 1230; rank six 20
classes; automorphism group six types; tensor product 6 classes 570 sheets with 14 classes
49
outside the subfamily 660 sheets; Cp product bad primes {7, 11}; W0 bad primes {7};
W1 in p = 7 is valid.
I.1 Terminology consistency statement
In order to avoid homonyms and different meanings, the following usage is unified
throughout the text. ”Omitted coordinates” specifically refer to diagonal coordinates.
Non-diagonal omissions are marked separately in Section 2 and are not mixed into the
definition of mp(n, K). ”Single scalar” refers to the diagonal linear functional of ℓ= 1;
”two scalar” refers to ℓ= 2; ”coordinate functional” refers to the direct reading of the
weight vector of a certain diagonal coordinate, which is a special case of scalar functional.
The ”tensor product subfamily” is defined by orbital closure, that is, 12 labeled tables are
generated from the two-to-two products of all rank-2 tables and rank-3 tables, and then
6 categories and 570 tables are obtained by taking the union of S5 orbitals; when talking
about ”tensor product generation table” alone, it specifically refers to the 12 original
tables.
”Rigid class” refers to the trivial class of the automorphism group; ”SU(2)5
unique” means that exactly one of the 20 classes of rank six is the same as the normalized
representative of the fifth-order Verlinde table.
Finally, the readings of the attached copy of the manuscript in Appendix J are run by
recheck −QRS.py and written into the reading ledger. The fully enumerated classified
readings are registered in Appendix D and the text table; unregistered exploratory values
are not written into any table. The number, status, and level of the nine handwritten
theorems in the text and the three measurement theorems are consistent with those in
Table 1.1, Table C.1, and Table F.1. No new symbols are introduced in the symbol index
Table I.1. The full text ends here.
Appendix J Recalculations, Readings and Hashes
Three recalculable materials for this article are submitted with the manuscript: the
recalculation script recheck −QRS.py, the reading account book readings −QRS.csv,
and the readings−theorem correspondence of Table J.1. The first two are implemented
in a pure standard library. Table J.1 shows the correspondence between readings and
theorems. The output of ALL PASS at the last line of the script means passing; each
line of the reading ledger is marked with its corresponding theorem number, and readings
without corresponding theorems are not recorded.
50
Table J.1. Correspondence between readings and theorem
Reading
value
Correspondence
theorem
pronunciation
Cp · Cp coverage
scan of p ≡3 mod4
7 ≤p ≤499: The bad prime
numbers are only {7, 11};
p = 11 The missing elements
are 1, 5, 6, 10
Theorem 3.4
For all p ≡3 mod4 primes of 7 ≤p ≤
499 Cp and product set, element-wise
comparison Fp × \{±1}
Necessary
conditions for the
sixteenth sum of
a four-coordinate
single scalar
p = 5, 7, 11, 13: The
number of weights that satisfy
sixteen symbols and mutual
differences are all 0, so the
number of feasible weights is 0
Theorem 3.5
Traverse all w ∈F4
p, first check the
necessary conditions (16 symbols and
mutual differences); when the necessary
conditions have no solution, the feasible
weight must be 0
Ω3(q) Minimum
distance of
coordinate code
q = 3, 5, 7: The minimum
distance is 1
Theorem 4.1
Compare the six coordinates pairwise for
all Ω3(q) matrices and give a distance-one
witness by diagonally flipping the pairs
Three sets of
checks on diagonal
subcode distances
(n = 3)
p = 5, ℓ= 2 →1;p = 7,
ℓ= 2 →1;p = 7, ℓ= 3 →2;
None of the three groups
reached ℓ
Theorem 4.2
Theorem 4.3
For the first two groups, all weight matrices
are traversed; the third group verifies that
all 342 non-zero rows contain zero signed
sums, and gives an explicit three-row matrix
of d∆= 2
Rank two-
dimensional
number
product×rank three
tensor product
12 sheets, 6 categories,
S5 closure 570 sheets;
automorphism order table
count {1 : 8, 2 : 2, 4 : 2}; three
non SU(2) rigid classes
Theorem 5.3
Construct all 12 tensor product tables and
merge them according to S5; locate SU(2)5
and then subtract, and get three non-SU(2)
rigid classes
File: recheck −QRS.py; content: This recalculation script; SHA256 first twelve digits:
091323e60569. File: readings−QRS.csv; content: This article reads the ledger; SHA256
first twelve digits: cd2ba00341c3.
The hash takes the first twelve digits of SHA256 and can be changed by changing one
word, so it can be used to check whether the delivery and the replica are the same version.
The values in Table J.1 are output by the actual running of the script and are not filled
in by hand; any assertions not covered by the script will not appear in this table.
The following items are arranged in the order of first appearance in the text, and the
serial numbers are consistent with the square brackets in the text; each item is a publicly
available publication.
51
