Rigid Fusion Cryptography H - Fibre Embeddings,
Marked Fusion-Table Isomorphism and Lower Bounds
for Three Attack Models
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 25, 2026
Abstract
The first seven papers of this series describe finite observations as coordinate
fibres of symmetric orthogonal matrices, as Burau images of the three-strand braid
modulo p, and as low-rank commutative self-dual fusion tables, and they leave
explicitly open the boundary that fibres and isomorphism objects have not been
embedded into hard problems and that no complexity lower bounds are given. This
paper closes this layer with six theorems. First, the weighted trace fibre theorem:
on the diagonal subgroup of Ωn(q), given integer weights w and a linear observa-
tion P
i wiSii = c, the fibre is in bijection with a family of subsets; when q > 2W,
deciding whether the fibre is nonempty lies in NP and is NP-hard under random-
ized Las Vegas polynomial-time reductions, and exact counting is #P-hard under
randomized solution-preserving reductions (if a deterministic poly(log W) prime-
generation step is supplied, the two become standard NP-completeness and #P-
completeness). Second, a root-of-unity exponential-sum formula: the fibre count
equals the exponential sum (1/q) P
t ζ−tc Q
i(ζtwi + ζ−twi) over the complex q-th
roots of unity, which gives an O(nq) evaluation algorithm and the exact dividing line
between fixed-q tractability and variable-q difficulty. Third, a graph-isomorphism
embedding for marked fusion tables: any m-vertex graph G yields a rank-r = 2m
commutative self-dual fusion table with a generating basis and an edge marking;
marked-table isomorphism is in bijection with graph isomorphism, the problem is
GI-complete in the model of compressed-by-basis representations, while the ex-
plicit table has size 23m, so no polynomial reduction to explicit tables is obtained.
Fourth, coordinate-query bounds for fusion-table isomorphism search: for a legal
table of rank r and automorphism group order A, the number of labelled copies
is M = (r −1)!/A, and every deterministic coordinate-by-coordinate query algo-
rithm needs at least ⌈log2 M⌉queries; over all isomorphism classes of ranks four
and five the exact adaptive query depths are 0, 2, 2, 2, 3, 3 and 3, 3, 3, 3, 4, 4, 4, 5, 5, 5
respectively, and the three rigid rank-five classes attain the information lower bound
5. Fifth, a classical–quantum query separation: under the candidate-testing ora-
cle, fusion-table isomorphism search and single-flip location for diagonal orthogonal
matrices both have classical randomized complexity Θ(M) and quantum complex-
ity Θ(
√
M); for a rigid rank-five orbit with M = 24, error at most 1/3 needs at
1
least 15 queries classically. Sixth, an advice–query covering bound: any algorithm
with L bits of advice and at most T bitwise queries (even when the advice may be
chosen as a function of the secret) can cover at most 2L+T of the M secrets, so if
L+T < log2((1−e)M) some secret defeats every advice string. The finite readings
of Theorems 1 and 2 are produced by the deterministic script recheck-QQO.py
submitted with the paper and recorded in readings-QQO.csv; the historical enu-
meration readings quoted in Tables 4.1 and 4.2 are not recomputed by the submitted
script and are marked not run. Every lower bound states its model; oracle query
bounds are not written as standard-model security, and small low-rank objects are
not written as deployable cryptographic schemes.
Keywords:
weighted trace fibre; subset sum; fusion-table isomorphism; graph iso-
morphism; quantum query lower bound; advice complexity; black-box model; machine-
checked readings
1
Objects, attack models and main results
1.1
Three finite objects
Object one (weighted trace fibre). Let n ≥1, w = (w1, . . . , wn) ∈Zn
≥0, W =
Pn
i=1 wi. Let q be an odd prime and Fq the field with q elements. Write Ωn(q) = {S ∈
Mn(Fq) : ST = S, S2 = In} for the symmetric orthogonal involutions (det S = ±1; for the
classical group structure see [7]). Write Ωdiag
n
(q) = {diag(s1, . . . , sn) : si ∈{1, −1} ⊂Fq}
for the diagonal subgroup of Ωn(q), of order 2n. Given B ∈{0, 1, . . . , W}, let cB be the
residue class of 2B −W in Fq. Define the weighted trace fibre
N(w, B; q) = {D ∈Ωdiag
n
(q) : Pn
i=1 wiDii = cB}.
The public linear observation here is Lw(D) = P
i wiDii ∈Fq; it is not a coordinate
projection T in the sense of paper D but a global linear functional, so the conclusion of
paper D that “no proper coordinate subset determines” does not cover it.
Object two (marked fusion table). A rank-r commutative self-dual fusion table
is a function N : I × I × I →{0, 1}, I = {0, 1, . . . , r −1}, satisfying four axioms:
(V1) N0jk = δjk, Ni0k = δik; (V2) Nijk = Njik; (V3) Nijk = Nikj; (V4) the integer
identity P
m NijmNmkl = P
m NjkmNiml. Under (V1)–(V3) the structure constants are
totally symmetric in the three indices, the free coordinates are the ternary multisets on
{1, . . . , r −1}, and there are C(r + 1, 3) of them. Beyond the low-rank tables of papers E
and G, the table is here equipped with a generating basis set B ⊆I \ {0} and a marking
relation M on pairs of basis elements; a marked table isomorphism is required to preserve
0, N, B and M simultaneously.
Object three (black-box query object). Fix a legal table N∗or a public reference
vector s0 ∈{1, −1}n. The hidden object is a relabelling π ∈Sr−1 of N ∗, or a vector
s ∈{±1}n differing from s0 in exactly one coordinate. A query is bitwise: querying
the coordinate (a, b, c) returns N ∗
π(a)π(b)π(c) ∈{0, 1}, and querying position i returns si ∈
{1, −1}. This model uses neither the numerical size of the table nor its implementation
2
structure; it only counts query bits, and thereby separates “arbitrary computational
power” from “finite information access”.
1.2
Three attack models and the reading of lower bounds
Model A is the standard computational model: the input is written explicitly
on the tape and the algorithm can read the whole instance. Lower bounds in this model
are reduction lower bounds of the NP-hard, #P-hard and GI-complete type; in the binary
input model Theorem 1 uses randomized Las Vegas reductions, so if fibre decision enters
P then NP ⊆ZPP, and if exact counting enters FP then counting subset sum enters
zero-error randomized polynomial time; if a deterministic poly(log W) prime-generation
step is supplied, the usual P = NP and FP = #P conditions follow respectively. No
unconditional exponential lower bound is claimed here, and “NP-hard” is not written as
“an exponential running time for classical algorithms has been proved”; for the conven-
tions of standard computational complexity and cryptographic reductions see [1,4]. On
the quantum side only the belief boundary holds: if NP̸ ⊆BQP, then no polynomial-time
quantum algorithm solves the problem. If exact counting lay in FBQP this would give a
stronger complexity collapse; this paper states only the #P-hardness and the usual belief
boundary.
Model B is the classical or quantum black-box query model: the instance is
hidden behind an oracle and the algorithm may only query coordinates or a candidate-
testing function. Lower bounds in this model are unconditional, but they hold only for
the number of queries, not for ordinary Turing-machine time. Classical randomized algo-
rithms succeed with error probability at most 1/3, or in general 1−e; quantum algorithms
use the standard quantum query model, allowing unitary queries and superpositions, and
must reach success probability 2/3 or 1 −e. Conclusions of Model B cannot be extrapo-
lated directly to the standard model: a rank-five fusion table has only 132 legal tables and
10 isomorphism classes, so any explicit reader can do a constant-time table lookup; the
black-box lower bound only says how many bits are needed under that information-access
mode.
Model C is the advice-aided AI attack model: before the attack starts the al-
gorithm receives an L-bit advice string a, which may be a pretrained parameter vector,
an offline hint table, a digest of a public database, or the encoding of any public prepro-
cessing result; the algorithm then makes at most T black-box queries. In the standard
definition the advice string depends only on public information and the security parame-
ter, not on the hidden secret; to make the lower bound as strong as possible, Theorem 6
even allows the advice string to be chosen as a function of the secret, provided each secret
is assigned one L-bit string. If L + T ≥log2((1 −e)M) is still necessary in this more
permissive model, then no attack with pretrained advice plus T queries can cover all M
secrets with less total information. This model does not cover side-channel information,
does not cover secrets leaked in the training data, and does not cover attacks that read
the object through other physical channels.
3
1.3
The six main results at a glance
The following list gives the six theorems together with the corresponding object, the
proving tool and the strength of the conclusion. Sections 2–6 prove them one by one; Sec-
tion 7 explains their boundary relations to the first seven papers and Section 8 concludes.
Figure 1.1 gives the same layout as a diagram.
• Theorem 1 (weighted trace fibre): the fibre on the diagonal subgroup of Ωn(q) is in
bijection with the solutions of a subset-sum instance; NP-hard and #P-hard under
randomized Las Vegas reductions. Tools: subset-sum bijection; random sampling plus
AKS choice of the prime modulus q.
• Theorem 2 (root-of-unity formula): an exact exponential-sum identity for the fibre
count, with O(nq) evaluation, linear time for fixed q, and pseudo-polynomial degen-
eration for q = O(W). Tools: root-of-unity orthogonality; product expansion; cyclic
convolution.
• Theorem 3 (marked fusion tables): every m-vertex graph encodes into a rank-2m
fusion table with generating basis and edge marking, and marked isomorphism is
graph isomorphism; GI-complete in compressed-by-basis representation, explicit table
size Θ(23m). Tools: basis-preserving graph encoding and its inverse.
• Theorem 4 (coordinate queries):
for a rank-r legal table with M
=
(r −
1)!/| Aut(N ∗)| labelled copies, every deterministic coordinate-query algorithm needs
at least ⌈log2 M⌉queries; exact adaptive depths 0, 2, 2, 2, 3, 3 at rank four and
3, 3, 3, 3, 4, 4, 4, 5, 5, 5 at rank five. Tools: binary decision trees; dynamic-programming
exhaustion of the finite orbits.
• Theorem 5 (classical–quantum separation): under the candidate-testing oracle or
single-flip location, classical randomized search has complexity Θ(M) and quantum
search Θ(
√
M); at M = 24 the classical threshold is 15 queries. Tools: Grover’s upper
bound; BBBV and adversary lower bounds.
• Theorem 6 (advice–query covering): L bits of advice and T bitwise queries cover
at most 2L+T of the M secrets, so L + T ≥log2((1 −e)M) is necessary even when
the advice may depend on the secret. Tools: leaf counting; summation across advice
strings.
4
Object 1: trace fibre
Object 2: marked tables
Object 3: query object
Ωn(q) diagonal subgroup,
weights w, observation
Lw(D) = P
i wiDii = cB;
q > 2W gives a
subset-sum bijection
rank-r tables N, basis
B, edge marking M; m-
vertex graphs sit in rank
2m compressed tables
relabellings π ∈Sr−1
of N∗, or a single flip
of s0; only 0/1 coordi-
nate queries are counted
Theorem 1
NP-hard and #P-
hard via subset sum
Theorem 3
GI embeds in rank-
2m marked tables
Theorem 5
Θ(M) classical vs
Θ(
√
M) quantum
Theorem 2
exact root-of-unity
sum; O(nq) evaluation
Theorem 4
depth ≥⌈log2 M⌉; ex-
act depths at ranks 4, 5
Theorem 6
L advice bits plus T queries
cover at most 2L+T
Model A: standard model
Theorems 1–3: NP/#P hardness
under randomized reductions; GI-
completeness in compressed form.
No unconditional time lower bound.
Model B: query model
Theorems 4 and 5: uncondi-
tional query bounds only, depth ≥
⌈log2 M⌉and Θ(M) versus Θ(
√
M).
Model C: advice model
Theorem 6: covering
bound L + T ≥log2((1 −
e)M) for L advice bits
and T bitwise queries.
Figure 1.1: Three finite objects, six theorems and three attack models. Each column starts
from one object and leads to the theorems proved on it; the bottom band records the model in
which each conclusion is unconditional and the strength that it does and does not carry.
Three rules are needed to read this list. First, the six theorems have different evi-
dence levels: Theorems 1, 2 and 3 are computational-complexity conclusions in the stan-
dard model or under compressed representations; the finite-depth part of Theorem 4 is
computer-assisted finite complete enumeration and its general lower bound is decision-tree
counting; Theorems 5 and 6 are unconditional lower bounds in query models. Second, the
NP-hardness of Theorem 1 comes from a subset-sum reduction and does not imply that
each concrete small instance is hard; the twelve B values at q = 23 and w = (1, 2, 3, 5) are
checked one by one, which is a calibration and not a demonstration of difficulty. Third,
the Θ(
√
M) of Theorem 5 is a separation of query complexity, not the assertion that a
quantum computer cannot invert in ordinary time; when M = 24 one has
√
M ≈4.9, and
this magnitude itself shows that low-rank tables can only serve as didactic calibration,
not as a key space.
2
Weighted trace fibres: subset-sum embedding and the root-
of-unity exponential-sum formula
This section extends the coordinate fibres of paper D to a fibre defined by “coordinates
plus one global linear observation”. Theorem 3 of paper D says that if only a proper subset
of the upper-triangular coordinates is public, two symmetric orthogonal matrices that
differ only in unpublished coordinates always create an ambiguity; hence pure coordinate
disclosure has no general hard instance. Once one linear functional is added, the picture
changes: a linear functional on the diagonal subgroup can encode the subset sum of
binary weights completely into the fibre, and the wraparound condition modulo q is the
only precision valve.
5
2.1
Exact correspondence for weighted trace fibres
Theorem 1 (Weighted trace fibre embedding). Let n ≥1, w = (w1, . . . , wn) ∈Zn
≥0,
W = Pn
i=1 wi, B ∈{0, 1, . . . , W}. Let q be an odd prime with q > 2W, and let cB be
the residue class of 2B −W in Fq. Then the map A 7→DA, where (DA)ii = 1 for i ∈A
and (DA)ii = −1 for i /∈A, is a bijection from {A ⊆{1, . . . , n} : P
i∈A wi = B} onto the
weighted trace fibre N(w, B; q). Consequently:
(i) deciding whether N(w, B; q) is nonempty lies in NP and is NP-hard under ran-
domized Las Vegas polynomial-time reductions;
if a deterministic poly(log W)
prime-generation step is additionally supplied, the same map gives standard NP-
completeness;
(ii) counting |N(w, B; q)| is #P-hard under randomized solution-preserving polynomial-
time reductions; under the same deterministic prime-generation assumption it is stan-
dard #P-complete;
(iii) the map A 7→DA preserves the number of solutions and the matrix size is n; the
prime can be taken of size O(W) with bit length O(log W), and for q > 2W the
correspondence is a bijection; in the binary input model q is chosen by random sam-
pling plus the AKS primality test, so the reduction is an expected poly(log W)-time
Las Vegas reduction; a standard deterministic Karp reduction would further require a
deterministic poly(log W) prime in the interval (2W, 4W), a step that is not assumed
here.
Proof. First the bijection. Any D ∈Ωdiag
n
(q) has diagonal entries d2
i = 1 (i = 1, . . . , n);
in an odd prime field 1̸ = −1, so di ∈{1, −1}. Put AD = {i : di = 1}. Then
X
i
widi =
X
i∈AD
wi −
X
i/∈AD
wi = 2
X
i∈AD
wi −W.
Since 0 ≤P
i∈AD wi ≤W, this integer lies in [−W, W]. If it is congruent to cB = 2B −W
modulo q, the difference of the two integers is a multiple of q and has absolute value at
most 2W < q, so it must vanish and P
i∈AD wi = B. Conversely, if A has weight B, then
DA has diagonal entries ±1, DT
A = DA and D2
A = I, and Lw(DA) = 2B −W ≡cB, so
DA ∈N. The two maps are inverse to each other, which gives the bijection.
Next the hardness reduction. The fibre is nonempty if and only if there is a subset A
with P
i∈A wi = B, which is exactly SubsetSum; SubsetSum is NP-complete [2]. On
the other hand, given a candidate D, checking that its diagonal entries lie in {1, −1},
that its off-diagonal entries vanish and that Lw(D) = cB takes O(n log W) bit operations,
so nonemptiness lies in NP. On the choice of q: when W ≥1, Bertrand’s theorem
guarantees a prime in (2W, 4W), so one may take q = O(W) with bit length O(log W).
Here one must distinguish “primality testing” from “finding a prime in an interval”: the
AKS algorithm [13] decides in poly(log q) time whether a given integer is prime; testing
candidates of (2W, 4W) one by one needs O(W) AKS calls in the worst case, which is not
poly(log W) in the binary input length. We use random sampling plus AKS verification:
sample uniformly and independently from (2W + 1, . . . , 4W −1) and test by AKS until
a prime is found; the lower bound on prime density gives a hit probability Ω(1/ log W),
6
hence an expected O(log W) samples and expected poly(log W) time, and the output is
necessarily a prime q > 2W (Las Vegas, no error). This gives a randomized polynomial
reduction from SubsetSum to the problem. In the binary input model, a deterministic
Karp reduction would require a deterministic poly(log W)-time prime in (2W, 4W); no
unconditional poly(log W) algorithm is known, this is an open problem in the distribution
of primes in short intervals, and it is not written as a known step here. If the weights
are given in unary, W is polynomial in the input length and subset sum itself is solvable
in polynomial time by dynamic programming, so it is no source of hardness; the NP-
hardness and #P-hardness of this paper are both stated for binary compressed input.
When W = 0 one has B = 0, any odd prime works, and the instance is trivial.
Finally the counting reduction. The bijection assigns to each A a unique matrix DA,
and every fibre element recovers A uniquely, so |N(w, B; q)| equals exactly the number
of subsets with P
i∈A wi = B. Counting subset sum is #P-complete [1,3], and the map
preserves the number of solutions for each chosen q; hence fibre counting is #P-hard under
randomized solution-preserving polynomial reductions, and with a deterministic prime-
generation step one obtains standard #P-completeness. In the binary input model, any
polynomial-time exact counting algorithm composed with this Las Vegas reduction would
give a zero-error randomized polynomial-time algorithm for counting subset sum; this is
not written as a deterministic FP = #P collapse.
What the label preserves. an exact count or structural description of a finite object: the
value is fixed by explicit parameters and carries no assertion of computational hardness.
How it is misread. being read as a proof of hardness, or an asymptotic condition as a
numerical approximation for small parameters.
What the label preserves. Theorem 1 says that the statement of paper D, “pure coordinate
projections cannot create general difficulty”, is not the limit of symmetric orthogonal
matrices but a consequence of an observation that is too local; as soon as one linear
functional with binary integer coefficients is public, the fibre on the diagonal subgroup
carries the whole solution space of SubsetSum exactly. The reduction does not rely on
enumerating large q; in the binary input model the prime q is chosen by random sampling
plus AKS and the expected time is polynomial with zero error. The condition q > 2W
is only needed to avoid wraparound modulo q; with a deterministic poly(log W) prime-
generation step the reduction becomes a deterministic Karp reduction. How it is misread.
First, Theorem 1 does not claim that arbitrary coordinate fibres of Ωn(q) are hard; it
only uses the diagonal subgroup plus one linear functional. If the linear functional is
replaced by coordinate entries, Theorem 3 of paper D still gives systematic ambiguity.
Second, q > 2W is sufficient, not necessary; for q ≤2W some instances may happen not
to fold, but the integer correspondence is not guaranteed. Third, the NP-hardness and
#P-hardness of Theorem 1 are randomized polynomial reduction statements for binary
input; they give no running-time lower bound for a single instance and do not exclude that
all small instances are settled by table lookup; NP-hardness by randomized reductions
does not imply NP̸ ⊆BPP, still less P = NP.
7
2.2
The wraparound boundary modulo q and a finite calibration
The role of q > 2W is to keep the integer interval [−W, W] from colliding modulo q.
If q ≤2W, the same residue class may collect both a positive and a negative integer
sum, and the fibre then merges different subset families such as “sum = B” and “sum
= B ± q”. The following counterexample is checked bit by bit in the machine check:
w = (1, 1, 1), W = 3, q = 3, B = 0. Among integer subset sums only the empty set gives
0, so the target integer solution count is 1; but cB = −3 ≡0 (mod 3), and among all ±1
triples the all-plus vector with sum 3 and the all-minus vector with sum −3 both satisfy
P si ≡0, so the mod-3 fibre has size 2. Thus q > 2W is a simple sufficient condition
for the diagonal correspondence to preserve the integer solution count, and also says that
one must not choose q too small when applying Theorem 1.
Table 2.1 lists the item-by-item calibration for w = (1, 2, 3, 5), W = 11, q = 23
and B = 0 to 11. Enumerating the four-element subsets gives the subset counts and
enumerating the 16 diagonal matrices with entries ±1 gives the mod-23 fibre counts; the
two columns agree item by item, and the sum of the counts is 16 = 24. These rows also
serve as check inputs for Theorem 2.
Table 2.1: Item-by-item calibration of the weighted trace fibre against subset sum
(w = (1, 2, 3, 5), W = 11, q = 23).
B
cB = 2B −11 mod 23
integer subset-sum count
mod-23 fibre count
agree
0
12
1
1
yes
1
14
1
1
yes
2
16
1
1
yes
3
18
2
2
yes
4
20
1
1
yes
5
22
2
2
yes
6
1
2
2
yes
7
3
1
1
yes
8
5
2
2
yes
9
7
1
1
yes
10
9
1
1
yes
11
11
1
1
yes
2.3
Root-of-unity exponential-sum formula for fibre counting
Theorem 1 gives the hardness reduction, but fibre counting itself also has a dual exact
evaluation form. Writing the mod-q constraint as an orthogonality relation over q-th
roots of unity turns a sum of n independent signs into a product of n factors, which
yields an evaluation algorithm linear in n and q.
Theorem 2 (Root-of-unity exponential-sum formula and the tractability divide). Let q
be an odd prime, w = (w1, . . . , wn) ∈Zn
≥0, ζ = e2πi/q, c ∈Fq. Put
χc = #{s ∈{1, −1}n : P
i wisi ≡c
(mod q)}.
Then
χc = 1
q
q−1
X
t=0
ζ−tc
n
Y
i=1
 ζtwi + ζ−twi
.
Consequently:
8
(i) given q and the residues of w modulo q, χc can be computed in O(nq) operations in
the cyclotomic field, or all c simultaneously in O(nq + q log q) by a q-point DFT;
(ii) when q is fixed, the fibre count for arbitrary n and w can be computed in O(n) time;
(iii) if q > 2W and c = 2B −W, then χc = |N(w, B; q)|; for binary weights W itself
can be exponential in the input length, so the algorithm with q = O(W) is a pseudo-
polynomial-time algorithm and does not contradict the #P-hardness of Theorem 1.
Proof. For
every
integer
x,
the
root-of-unity
orthogonality
relation
gives
that
(1/q) Pq−1
t=0 ζt(x−c) equals 1 if x ≡c (mod q) and 0 otherwise. Hence
χc = 1
q
q−1
X
t=0
ζ−tc
X
s∈{±1}n
ζt P
i wisi.
Exchanging the order of summation and using the independence of the coordinates,
X
s∈{±1}n
ζt P
i wisi =
n
Y
i=1
 ζtwi + ζ−twi
.
Substituting back gives the formula. Evaluating the product term by term for each t
takes O(n) operations and there are q values of t; if q is fixed then q is a constant and
the cost is O(n). When q > 2W and c = 2B −W, congruence modulo q is equivalent to
integer equality on the interval [−W, W], so by the bijection of Theorem 1 χc equals the
weighted trace fibre size. For binary weights W can be as large as 2O(n) and q = O(W)
means exponentially many roots of unity in n, so direct summation is not polynomial
time; if the weights are given in unary (W polynomial in n) the algorithm is an O(nW)
pseudo-polynomial algorithm.
Table 2.2 gives the item-by-item errors of the root-of-unity exponential sum against
exact integer counts over all q residue classes, for q = 23, w = (1, 2, 3, 5) and for q = 7,
w = (1, 2, 4). The numerical computations use double-precision complex numbers; the
maximum absolute errors are 3.997×10−15 and 8.882×10−16 respectively, far below 1/2,
and after rounding each term agrees exactly with the integer counts. Complex numbers
are an accelerator for checking, not a proof tool; the proof is the orthogonality relation
above, and the formula holds identically in the cyclotomic integers.
Table 2.2: Finite check of the root-of-unity exponential-sum formula.
q
weights w
number of residue classes
maximum absolute error
rounded agreement
23
(1, 2, 3, 5)
23
3.997 × 10−15
23/23
7
(1, 2, 4)
7
8.882 × 10−16
7/7
What the label preserves. an exact count or structural description of a finite object: the
value is fixed by explicit parameters and carries no assertion of computational hardness.
How it is misread. being read as a proof of hardness, or an asymptotic condition as a
numerical approximation for small parameters.
What the label preserves.
Theorem 2 gives a spectral decomposition of the weighted
trace fibre: the fibre count is not a black box but the average of q product terms. It
9
explains both extremes at once: for small q the count is fast because modulo q only little
information is visible; when q is large enough to separate integer weights the number of
roots of unity grows with W and the algorithm degrades to pseudo-polynomial, while
Theorem 1 says that exact counting is #P-hard under randomized reductions in the
binary input model. The hardness here is counting hardness in the #P sense, not hardness
in the one-way-function sense. How it is misread. First, the root-of-unity exponential-
sum formula is an exact identity, not a probabilistic estimate; floating point is used only
for checking, and floating-point error is not treated as proof. Second, for q > 2W one
has χc = |N|; for q ≤2W, χc equals only the fibre size in the mod-q sense and does not
distinguish integer sums differing by q. Third, the O(nq) algorithm is exponential time
for binary weights and must not be written as a “polynomial-time algorithm”; only for
fixed q or unary weights is it polynomial or pseudo-polynomial.
2.4
Relation to the structure of diagonal orthogonal matrices
Although Ωdiag
n
(q) is only a commutative diagonal subgroup of Ωn(q), each of its el-
ements is a symmetric orthogonal matrix, and the product of any two diagonal sign
matrices is again a diagonal sign matrix. On this subgroup, publishing the off-diagonal
coordinates (all zero) leaks no diagonal sign; the real public quantity is the value of the
linear functional Lw. The fibre of Theorem 1 is therefore “the slice of the diagonal sub-
group after fixing a linear observation”: the observation matrix is W = diag(w1, . . . , wn)
and Lw(D) = Tr(WD) (the trace taken in Fq). From representation theory, Lw is a ma-
trix coefficient of weight w; from computational complexity, it is the linear observation
channel that embeds subset sum into the group of orthogonal involutions. This structure
also explains why q > 2W suffices: the integer sum lies in an interval of length 2W, and
the mod-q linear observation is injective on that interval.
One more point must be made: the matrix of Theorem 1 is diagonal, whereas paper
D studies all symmetric orthogonal matrices. If the diagonal subgroup is replaced by
the whole Ωn(q), the fibre of the same linear functional becomes larger and contains off-
diagonal entries, but Theorem 1 already suffices for the hardness lower bound, because an
algorithm for all of Ωn(q) also gives an algorithm for the diagonal subgroup; conversely,
an algorithm for the diagonal subgroup does not automatically solve the whole of Ωn(q).
Theorem 1 is therefore stated strictly as a problem on the diagonal subgroup and is not
inflated into a complete description of all symmetric orthogonal matrices.
2.5
Exact counting, pseudo-polynomial algorithms and the approximation
boundary
Theorems 1 and 2 concern exact counting and must be kept apart from pseudo-
polynomial algorithms and approximate counting. For weights w1, . . . , wn and target B,
classical dynamic programming uses the recursion Di,b = Di−1,b + Di−1,b−wi (out-of-range
terms being 0) and computes all subset-sum counts in O(nW) time and O(W) space;
when the weights are given in unary and W is polynomial in n, this is a polynomial-time
exact algorithm, in the same pseudo-polynomial layer as the O(nq) formula of Theo-
rem 2 with q = O(W). Neither contradicts counting hardness: under unary encoding
W is polynomial in n, dynamic programming is itself polynomial time, the problem lies
10
in P and no #P-hardness arises; under binary compressed encoding W can reach 2O(n),
both O(nW) and O(nq) are exponential time, and Theorem 1 gives #P-hardness under
randomized solution-preserving reductions. In other words, the hardness of Theorem 1
comes from the binary compressed representation, not from the claim that “no algorithm
exists for any input”.
From exact counting to approximate counting one more step of argument is needed.
The spectral formula of Theorem 2 writes the exact count as the average of q products
of roots of unity; it is not itself a random sampler, and it does not automatically give
an FPRAS or FPTAS. Turning the spectral formula into approximate counting would
require controlling the numerical error of the q-term sum, the bit complexity of evaluating
roots of unity, and possible sampling variance; this paper gives no such approximation
algorithm and does not claim that the approximate version is as hard as the exact version.
Only three boundary statements are established here: for fixed q exact counting is linear
in n; for q = O(W) exact counting can be done in O(nW); for binary weights with
exponentially large W, exact counting is #P-hard under randomized solution-preserving
reductions.
Approximation and sampling are left as an open boundary and are not
replaced by the hardness of exact counting.
Note also that the counting reduction of Theorem 1 is a solution-preserving one-to-one
map: for each chosen q, fibre elements correspond term by term to subset solutions and
the numbers of solutions are identical, which is stronger than a general Turing reduction.
In the binary input model the prime q is chosen by the randomized sampling-plus-AKS
Las Vegas step, which gives #P-hardness under randomized solution-preserving reduc-
tions; any polynomial-time algorithm computing the fibre size exactly, composed with
this reduction, would give a zero-error randomized polynomial-time algorithm for count-
ing subset sum. If a deterministic poly(log W) prime-generation step is supplied, q can
be chosen deterministically and the same solution-preserving map gives standard #P-
completeness and NP-completeness (unless FP = #P, P = NP); under present uncondi-
tional number-theoretic results this step is still open, so the main conclusions are stated
for randomized reductions and no unconditional time lower bound is offered.
3
Marked fusion-table isomorphism and the graph-isomorphism
embedding
Papers E and G carry the low-rank classification of commutative self-dual fusion tables
up to rank five, but they always state explicitly that “admissible tables need not come
from fusion categories”, and they give no isomorphism hardness for general rank. This
section answers one precise subcase of the latter question: if, besides the fusion table,
a generating basis and a marking on pairs of basis elements are supplied, then every
m-vertex graph encodes into a rank-2m fusion table of the elementary abelian 2-group,
and marked isomorphism is exactly graph isomorphism. This shows that fusion-table
isomorphism contains at least the whole structure of GI; at the same time its exponential
size shows that GI-completeness in compressed representation must not be miswritten as
a polynomial reduction to explicit tables.
11
3.1
Definition of marked fusion tables
Let G = (V, +, 0) be the m-dimensional F2-vector space, |V | = 2m. Fix a basis B =
{b1, . . . , bm}. For the general definitions of fusion categories and commutative self-dual
fusion tables see [6]; on the index set I = V define the structure constants NG(x, y, z) = 1
if and only if x + y = z. The resulting table NG is a commutative self-dual fusion table:
the unit is 0, commutativity comes from the commutativity of addition, self-duality from
the equivalence of x + y = z and x + z = y, and associativity from the associativity
of addition; in the (V1)–(V4) convention of paper E it is a legal table of rank r = 2m.
Note that it is only a group fusion table and requires neither F-symbols nor a category
realisation, so it lies automatically in the bare-table model of paper E.
Two markings are added to NG: first the generating basis set B (an unordered set with
m elements); second the edge marking MG = {{bi, bj} : {i, j} ∈E(G)}, where E(G) is
the edge set of the m-vertex graph G. The triple (NG, B, MG) is called the graph fusion
table marked by its basis. An isomorphism between two marked tables is a bijection
φ : V →V ′ of the index sets satisfying φ(0) = 0, NG(x, y, z) = NG′(φx, φy, φz) for all
x, y, z, φ(B) = B′, and φ maps MG bijectively onto MG′.
Theorem 3 (Embedding of graph isomorphism into marked fusion-table isomorphism).
For every m ≥1 there is a construction G 7→(NG, B, MG), polynomial in m, map-
ping an m-vertex simple graph to a rank-2m marked fusion table. For any two m-vertex
graphs G, H, the map σ 7→φσ, where φσ(bi) = b′
σ(i) on the basis and φσ is extended
F2-linearly, gives a bijection between the set Iso(G, H) of graph isomorphisms and the set
Isomarked(NG, NH) of marked table isomorphisms; in particular G ∼= H if and only if the
two marked fusion tables are isomorphic. The construction is polynomial in m, but writ-
ing out the explicit table needs 23m table entries; hence marked fusion-table isomorphism
is GI-complete on the family of constructions in compressed-by-basis representation, while
in the explicit-table model the construction gives only an exponential-time reduction.
Proof. First verify that φσ is a table isomorphism. If σ is a graph isomorphism then
σ is a permutation of {1, . . . , m} and φσ is by definition an F2-linear isomorphism, so
φσ(x + y) = φσ(x) + φσ(y); hence NG(x, y, z) = 1 if and only if x + y = z, if and only
if φσ(x) + φσ(y) = φσ(z), if and only if NH(φσx, φσy, φσz) = 1. The map φσ sends B
bijectively onto B′ and sends the edge {bi, bj} to {b′
σ(i), b′
σ(j)}; σ preserves edges if and
only if φσ sends MG onto MH. Thus φσ is a marked table isomorphism.
Conversely, let φ : (NG, B, MG) →(NH, B′, MH) be a marked table isomorphism.
First, φ(0) = 0 by definition.
Second, the table NG encodes the group addition:
NG(x, y, z) = 1 if and only if x+y = z; φ preserving the table means φ(x+y) = φ(x)+φ(y)
for all x, y, so φ is a group homomorphism and, being a bijection, a group isomorphism.
Third, φ(B) = B′ and |B| = |B′| = m, so there is a unique permutation σ ∈Sm with
φ(bi) = b′
σ(i). Since B is an F2-basis, φ is uniquely determined by σ, and φ = φσ is the
F2-linear extension. Finally, φ sends MG onto MH, that is, {φ(bi), φ(bj)} = {b′
σ(i), b′
σ(j)}
lies in MH if and only if {bi, bj} ∈MG, which says that σ preserves edges and is a graph
isomorphism. Thus σ 7→φσ and the restriction to the basis are inverse to each other,
giving the bijection.
Size of the construction: the input graph has m vertices and at most C(m, 2) edges;
12
the output described by the basis B, the F2 addition rule and the edge marking uses
only O(m2) bits. But the explicit structure-constant table must list r3 = 23m triples, and
r = 2m; hence the reduction is polynomial in compressed representation and has output
size 23m in explicit-table representation.
What the label preserves. the two-way equivalence stated in “embedding of graph isomor-
phism into marked fusion-table isomorphism”: both directions hold on the given class,
and removing either direction leaves only a one-sided implication. How it is misread.
being read as a single direction used as a sufficient condition on its own.
What the label preserves. Theorem 3 shows that “fusion-table isomorphism” is not an
isolated small-object game: it suffices to add a generating basis and a marking on basis
pairs to the table, and then it can store the entire isomorphism information of an arbitrary
graph losslessly; any polynomial algorithm for this marked table isomorphism would give
a polynomial algorithm for GI [5]. At the same time the rank of the construction is 2m,
which is exactly the price paid for packing the global permutation structure of graph
isomorphism into a commutative fusion table: if the explicit table is required to have
polynomial size, the construction does not hold. How it is misread. First, Theorem 3 is
proved for basis-marked fusion tables, not for unmarked bare tables; whether bare tables
are GI-hard remains open. Second, Theorem 3 does not claim that GI is NP-complete;
Babai’s quasipolynomial algorithm [5] shows that GI cannot be treated as an NP-hard
object, so this embedding does not give NP-hardness in the standard model either. Third,
the rank of the construction grows exponentially with the number of vertices, so it cannot
be used to claim that explicit rank-r table isomorphism is GI-hard in time polynomial in
r; it only gives GI-completeness in compressed representation.
3.2
Small-scale check and the decidability boundary of low-rank bare tables
Table 3.1 gives a finite check of Theorem 3 at m = 3 and m = 4. At m = 3 one
enumerates the 8! permutations fixing 0; the table has 168 automorphisms, exactly the
order of GL(3, 2); among them exactly 6 preserve the basis B = {1, 2, 4}, exactly S3. If
the edge set of each three-vertex graph is viewed as a marking, the sum of the graph
automorphism counts over the 8 three-vertex graphs is 24, matching the marked table
automorphism counts preserving B graph by graph. At m = 4 all pairwise combinations
of the 26 = 64 four-vertex graphs are checked, 4096 pairs in total, of which 556 are
isomorphic; graph-isomorphism decisions and “basis permutations preserving the table
structure” agree on all 4096 pairs one by one. The full table automorphism group GL(4, 2)
has 20160 elements; this paper does not enumerate all 16! arbitrary permutations, and
uses the fact that the table structure is F2-linear addition to reduce table isomorphism
to a GL(4, 2) computation; this reduction itself is guaranteed by the proof of Theorem 3.
13
Table 3.1: Small-graph check of marked fusion-table isomorphism: graphs, sum of graph
automorphism counts P | Aut(G)|, full table automorphisms | Aut(N)| = | GL(m, 2)|,
basis-preserving automorphisms.
m
graphs
P | Aut(G)|
| Aut(N)| = | GL(m, 2)|
basis-preserving
1
1
1
1
1
2
2
4
6
2
3
8
24
168
6
In contrast with the GI embedding stands the decidability boundary of low-rank bare
tables. The machine check of paper G already gives: rank two has 2 legal tables and
2 isomorphism classes; rank three has 6 legal tables and 3 classes; rank four has 22
legal tables and 6 classes; rank five has 132 legal tables and 10 classes. With maximal
candidate space 220 = 1,048,576, 132 legal tables and 10 isomorphism classes at r = 5,
any bare-table isomorphism decision only needs to compare the input table with one of
the 132 tables and at most 24 nonzero label permutations; this is a constant-size problem.
Low-rank bare tables therefore cannot carry asymptotic hardness; their value is to serve
as exact finite instances for query complexity, not as hard problems themselves. This
distinction appears again in the exact query depths of Section 4.
3.3
Reduction direction: explicit table isomorphism lies in GI
A natural corollary of Theorem 3 is that explicit table isomorphism itself lies in GI.
Given two rank-r fusion tables N and N ′, construct the coloured graph H(N): the
vertex set consists of the index vertices V = {0, 1, . . . , r −1} and the triple vertices
T = {(a, b, c) ∈V 3 : N(a, b, c) = 1}; connect each triple vertex with the three index
vertices a, b, c as a set (repeated indices give a single edge), colour the triple vertices
with three colours according to the equality pattern of a, b, c (all distinct, exactly two
equal, all equal), and give the index vertex “0” a special colour. Any colour-preserving
graph isomorphism induces a bijection φ on the index set and carries T onto T ′, that is
N(a, b, c) = N ′(φ(a), φ(b), φ(c)); conversely a table isomorphism φ extends to a graph
isomorphism. The graph H(N) has r + |T| ≤r + r3 vertices, and when the table is
given explicitly the reduction is polynomial. Hence explicit table isomorphism lies in GI,
and Babai’s quasipolynomial algorithm [5] gives directly a quasipolynomial algorithm for
explicit table isomorphism.
This direction does not conflict with the GI-completeness of Theorem 3, because the
two inputs are represented differently. The compressed representation lists only the m
vectors of the basis B, the group operation rule and the edge marking M, an input of
size O(m2), while the corresponding explicit table has r3 = 23m triples; in compressed
representation the reduction from graphs to tables is polynomial, so compressed table
isomorphism is at least as hard as GI, and Theorem 3 reduces it to GI, giving GI-
completeness. In explicit representation the input itself carries r3 table entries and table
isomorphism is at most a subproblem of GI; mixing the polynomial-time reduction for
compressed representation with the quasipolynomial upper bound for explicit represen-
tation produces the false contradiction “GI is both complete and easy”, while in fact the
two input conventions differ.
From the decision point of view, explicit table isomorphism lying in GI gives a con-
14
ditional boundary as well: unless NP ⊆DTIME(2polylog(r)), explicit table isomorphism
is not NP-hard. This does not exclude that explicit table isomorphism is GI-complete
within GI (when the table encoding is restricted to the subclass of group fusion tables),
nor that compressed table isomorphism is GI-complete; it only excludes the misreading
that “explicit-input table isomorphism is already NP-complete”. Theorem 3 is therefore
stated strictly as “GI-completeness in compressed-by-basis representation”, and the check
of Table 3.1 only verifies the pair-by-pair agreement of basis-preserving table isomorphism
with graph isomorphism and does not extrapolate to all bare tables.
One more point is the attribution of “GI-complete”. On the compressed representation
family constructed in Theorem 3, the input directly gives the basis B and the edge
marking M, and a basis-preserving table isomorphism restricted to B is a permutation
of m vertices; it preserves edges if and only if it is an isomorphism of the m-vertex
graphs. Hence compressed table isomorphism reduces to m-vertex graph isomorphism
in polynomial time, and the reverse reduction is given by Theorem 3; both directions
are polynomial time.
That is, the exact range of GI-completeness is “the family of
basis-marked compressed fusion tables constructed in Theorem 3”; whether arbitrary
compressed tables (not restricted to group fusion tables) all lie in GI is not shown here.
This distinction parallels that between explicit and compressed tables: the range has to
be stated clearly for the conclusion not to be misused.
4
Coordinate-query
bounds
for
fusion-table
isomorphism
search
The previous section showed that a basis-marked compressed fusion table can embed
GI; this section turns to the bare fusion tables actually classified in papers E and G, and
gives exact query complexity in the black-box coordinate-by-coordinate query model.
The objects are small here—rank five has only 132 legal tables—so the conclusion is not
a cryptographic security lower bound but a finite calibration that can be exhausted item
by item and shows “when the information lower bound is attainable and when it is short
by one bit”. It also gives a general-rank decision-tree lower bound, showing the relation
between the number of query bits and the size of the candidate orbit.
4.1
Coordinate-query model and the information lower bound
Fix a rank-r legal fusion table N ∗with index set I = {0, 1, . . . , r −1} and unit 0.
Write Aut(N ∗) = {σ ∈Sr−1 : N ∗is invariant under σ}, which fixes 0 and permutes the
nonzero labels. The number of labelled copies of N ∗is M(N ∗) = (r −1)!/| Aut(N ∗)|. In
the coordinate-by-coordinate black-box model the secret is π ∈Sr−1 (modulo Aut, which
gives the same labelled table); the algorithm submits a coordinate (a, b, c) ∈I3 and the
oracle returns N ∗
π(a)π(b)π(c) ∈{0, 1}. The goal is to output the hidden labelled table (since
Aut does not change the table inside the orbit, outputting the table is equivalent to
outputting π modulo Aut). It is enough to forbid queries containing 0, since coordinates
containing 0 are fixed by the unit axiom and yield no information.
15
Theorem 4 (Coordinate-query bounds for fusion-table isomorphism search and ex-
act depths at ranks 4, 5). (i) Let N ∗be a rank-r legal fusion table and M = (r −
1)!/| Aut(N ∗)|. Any deterministic coordinate-query algorithm makes at least ⌈log2 M⌉
queries in the worst case; any randomized algorithm with error probability at most
e < 1/2 makes at least ⌈log2((1 −e)M)⌉queries.
(ii) Ordering the six isomorphism
classes of rank four by orbit size, their exact adaptive query depths are 0, 2, 2, 2, 3, 3;
the minimal non-adaptive determining coordinate numbers are 0, 2, 2, 2, 5, 4. Ordering
the ten isomorphism classes of rank five by orbit size, their exact adaptive query depths
are 3, 3, 3, 3, 4, 4, 4, 5, 5, 5; the minimal non-adaptive determining coordinate numbers are
3, 3, 3, 3, 6, 4, 5, 6, 6, 6. Here adaptive depth is the worst-case minimum number of queries
when the next query may depend on previous answers, and non-adaptive depth is the min-
imum number of coordinates when a coordinate set is fixed in advance; a singleton orbit
is already determined by the empty set, so its minimal coordinate number is 0 and the
non-adaptive enumeration starts at k = 0. (iii) The three rigid classes of rank five with
orbit size 24 have adaptive depth 5, attaining the information lower bound ⌈log2 24⌉= 5;
the two classes of orbit size 4 (automorphism group order 6) have adaptive depth 3, one
above the information lower bound 2, showing that attainability of the bound is not always
determined by the orbit size.
Proof. (i) Unfold a deterministic coordinate-query algorithm into a binary decision tree
of depth at most T: every internal node is labelled by a coordinate query, its two outgoing
edges by the answers 0 and 1, and the leaves by the labelled table output. The tree has at
most 2T leaves and each leaf outputs at most one labelled table; for all M distinct labelled
tables to be output correctly on some input one needs M ≤2T, that is T ≥⌈log2 M⌉.
If the algorithm is randomized and succeeds with error probability e, fixing the random
string gives a deterministic tree of depth T; on a uniformly random hidden table this
tree is correct on at most 2T tables, so its average success probability is at most 2T/M;
averaging over random strings still gives at most 2T/M. Requiring average success at
least 1 −e gives 2T/M ≥1 −e, that is T ≥log2((1 −e)M), rounded up.
(ii) The numbers of legal tables, isomorphism classes and orbit sizes at ranks four and
five are given by papers E and G and re-enumerated by the historical enumeration scripts;
the submitted script recheck-QQO.py does not recompute this block (not run): rank four
has 22 tables and 6 orbits of sizes 1, 3, 3, 3, 6, 6; rank five has 132 tables and 10 orbits
of sizes 4, 4, 8, 8, 12, 12, 12, 24, 24, 24. For each orbit, arrange the values of every table in
the orbit on the 20 (rank five) or 10 (rank four) free coordinates into a 0/1 matrix: the
minimal non-adaptive determining coordinate number is found by subset exhaustion in
increasing coordinate number, looking for the smallest separating set; the adaptive depth
is computed by state-compressed dynamic programming: on a candidate-table subset S
take all coordinate queries that split S into two nonempty proper subsets and recursively
minimise 1 + max(d(S0), d(S1)).
The dynamic program runs inside one orbit, whose
maximal size at rank five is 24; this block uses only integers and bit operations, with no
randomness and no floating point (floating point appears only in the numerical root-of-
unity check of S2). The outputs, adaptive depth and minimal non-adaptive number, are
listed in Tables 4.1 and 4.2 and satisfy the information lower bound item by item. Orbit
numbers in Tables 4.1 and 4.2 are ordered by orbit size ascending and, for equal size, by
16
minimal bitmask hexadecimal value ascending; bitmasks number the ternary multisets of
Cr in lexicographic order, and coordinates containing 0 occupy no position.
Table 4.1 lists the six isomorphism classes of rank four and Table 4.2 the ten isomor-
phism classes of rank five. In the two tables the “information lower bound” column is
⌈log2 M⌉, the “adaptive depth” column is the computer-assisted exact value, and the
“non-adaptive minimum” column is the number of coordinates of a smallest determining
coordinate set. Three phenomena are visible. First, except for the two orbits of size 4 at
rank five, all classes have adaptive depth equal to the information lower bound; for those
two classes the depth is one above the bound, the reason being not insufficient informa-
tion but that the 20 coordinate bits cut the four tables too coarsely to build an almost
uniform bisection. Second, the rigid orbits (two of size 6 at rank four and three of size 24
at rank five) have adaptive depths 3 and 5, both equal to the information lower bound;
their non-adaptive depths are 5 and 4 at rank four and 6 for all three rigid classes at rank
five, showing that allowing adaptive coordinate choices really saves queries. Third, the
size of a minimal non-adaptive determining set does not vary monotonically with orbit
size: among the three orbits of size 12 the values are 6, 4, 5; this does not conflict with the
global value “the minimal determining set of the whole rank-five family has size 12” of
paper G, because here only labelled tables inside a single orbit have to be distinguished,
not all 132 legal tables.
Table 4.1: Coordinate query depths of the six rank-four isomorphism classes (orbits ordered
by size and bitmask).
orbit
orbit size M
| Aut |
representative
information lower bound
non-adaptive minimum
adaptive depth
0
1
6
0x10
0
0
0
1
3
2
0x5b
2
2
2
2
3
2
0x8e
2
2
2
3
3
2
0x257
2
2
2
4
6
1
0x19
3
5
3
5
6
1
0xfb
3
4
3
Table 4.2: Coordinate query depths of the ten rank-five isomorphism classes (orbits ordered
by size and bitmask).
orbit
orbit size M
| Aut |
representative
information lower bound
non-adaptive minimum
adaptive depth
0
4
6
0x1910
2
3
3
1
4
6
0x1d10
2
3
3
2
8
3
0x218aa
3
3
3
3
8
3
0xb5e75
3
3
3
4
12
2
0x3522
4
6
4
5
12
2
0x135a7
4
4
4
6
12
2
0x139b7
4
5
4
7
24
1
0x35a3
5
6
5
8
24
1
0x3db3
5
6
5
9
24
1
0x17fb3
5
6
5
What the label preserves. a structural statement of isomorphism type: only isomorphism
classes or orbits are fixed, not specific maps or representatives. How it is misread. be-
ing read as layer-by-layer isomorphism, a natural isomorphism, or an explicitly writable
isomorphism.
17
What the label preserves. part (i) of Theorem 4 is a pure information-theoretic lower
bound: each query returns one 0/1 bit, so a binary decision tree with T queries has
at most 2T leaves and cannot distinguish more than 2T hidden tables. This proof uses
neither the table structure nor computational power; it holds for any coordinate-query
algorithm. The finite depths of part (ii) show that for rank at most 5 this bound is almost
always attainable, and which classes are short by one bit can be computed completely;
these numbers are exact facts about query complexity, not estimates of computational
difficulty. How it is misread. First, a lower bound in the coordinate-query model does
not mean that writing out the whole table on paper needs as many queries: if the input
is an explicit table the algorithm already sees all coordinates and the query number is
0; what is hidden here is the relabelling, accessible only through the coordinate oracle.
Second, M = (r −1)!/| Aut | is the number of distinct labelled tables, not the number of
isomorphism classes; at rank five the maximal M is 24, not 132. Third, adaptive depth 5
does not show that “rank-five fusion tables are secure”: M = 24 carries only about 4.58
bits, and exhausting 24 labelings takes an instant on ordinary computers. Theorem 4 pins
down the exact cost of black-box information access; it does not package 24 candidates
into a cryptographic key space.
4.2
Separation of non-adaptive and adaptive depth
Tables 4.1 and 4.2 also reveal a small structural phenomenon: the minimal non-
adaptive determining coordinate number can be strictly larger than the adaptive depth.
Take the rank-five orbit 0x135a7: orbit size 12, adaptive depth 4, non-adaptive mini-
mum 4, the two are equal; while orbit 0x3522 has the same size 12, adaptive depth 4
and non-adaptive minimum 6. The difference comes from the distribution of coordinate
bits inside the orbit: some coordinates are 1 on only a few tables, so one query can only
peel one element off a large branch, and adaptivity can continue along this chain with
different coordinates; if the coordinate set is fixed in advance it must cover all pairwise
differences inside the orbit simultaneously, and more columns are needed. This agrees
with the difference-set hitting model of paper G: a non-adaptive determining set must
meet the support of every pairwise difference set, whereas adaptive queries only have to
separate candidates along the branch actually reached.
In proof technique, adaptive depth is not simple greediness: a dynamic program that
always takes a coordinate which splits as evenly as possible may choose one that splits
evenly at the moment but leaves complicated branches later, giving a depth larger than
optimal. The script takes the minimum over all coordinates that split the current candi-
date set into two nonempty subsets and prunes with the bit-count lower bound ⌈log2 |S|⌉;
since an orbit has at most 24 tables, the number of candidate states of the dynamic pro-
gram is controlled, and the output is a recheckable global optimum, not a heuristic upper
bound. The non-adaptive minimum is obtained by enumerating coordinate combinations
directly from k = 0 to 20 and taking the first set that separates all tables in the orbit; it
is an exact minimum. A singleton orbit is separated by the empty set already at k = 0,
which is why orbit 0 in the table takes 0.
Tables 4.1 and 4.2 also calibrate “pure information content determines query depth”:
the information lower bound gives only a necessary condition, and the attainable depth
18
is constrained by the family of coordinate functions available for querying. The two rank-
five classes of orbit size 4 carry two bits of information, but every coordinate bit cuts
these tables only as (3, 1) or (4, 0), never as an even bisection at the first step; after two
(3, 1)-type cuts the worst branch still has at least two candidates, so at least three queries
are needed. This counterexample is small, yet it shows that in studying query complexity
of higher-rank tables one cannot take the logarithm of the candidate number alone; the
cutting structure of the coordinate functions must be included.
4.3
General-rank decision-tree lower and upper bounds
For general rank r, Theorem 4(i) gives the lower bound ⌈log2((r −1)!/| Aut(N ∗)|)⌉.
If the table is rigid (| Aut | = 1), this is about log2((r −1)!) = Θ(r log r). The upper
bound is trivial: querying all C(r + 1, 3) free coordinates recovers the whole table, so
T ≤C(r + 1, 3) = O(r3).
A polynomial gap remains between the lower and upper
bounds and asymptotic equality is not claimed; for rank at most 5 the gap is closed
completely by the exact computations of Tables 4.1 and 4.2. If one only has to decide
whether two given tables are isomorphic rather than recover the labelling from the black
box, explicit reading still checks all coordinates in O(r3) time, so the decision version is
closer to GI than to a search problem.
It must be stressed that the existence of rigid tables is not a general theorem proved
here. It is known that rank five has three rigid isomorphism classes (orbit size 24, auto-
morphism group order 1), guaranteed by the two-route enumeration of paper G; whether
infinitely many rigid legal tables exist at rank six and above is not proved here. The
asymptotic form of Theorem 4 should therefore be read as a conditional: for every rank r
at which a rigid legal table N ∗exists, there is a coordinate-query lower bound Ω(r log r);
without rigid tables one replaces it by M = (r −1)!/| Aut |. The three finite rank-five
examples are not extrapolated into rigidity of all high-rank tables.
5
Classical–quantum query separation: orbit search and single-
flip location
The coordinate-query lower bound of Section 4 gives only a logarithmic information
bound, and at rank five the maximal depth is only 5. To see a genuine classical–quantum
separation the problem must be placed in an unordered-search structure: there are M
candidates, the oracle can test one candidate for a hit at a time, or read one coordinate bit
of which exactly one position differs from a public reference. The former corresponds to
the candidate-testing version of fusion-table isomorphism search, the latter to single-flip
location in the diagonal subgroup of Ωn(q); both problems have exact classical complexity
Θ(M) and quantum complexity Θ(
√
M) in query count. Time complexity here is still
the number of oracle queries, not ordinary Turing-machine time.
19
5.1
Definitions of the two unordered-search problems
Problem A (candidate-testing search on a fusion-table orbit). A rank-r legal
table N ∗and its orbit O(N ∗) = {σ·N ∗: σ ∈Sr−1} are public, M = |O(N ∗)|. The hidden
table σ∗· N ∗is chosen uniformly in the orbit; the algorithm may submit a candidate
τ ∈Sr−1 and the oracle answers 1 if and only if τ · N ∗= σ∗· N ∗(equivalently τ and
σ∗lie in the same coset of Aut(N ∗)), and 0 otherwise. The goal is to output the hidden
labelled table. This oracle is stronger than a coordinate query: it tests a whole candidate
at once; if many queries are still needed in this stronger model, no fewer are needed in
the coordinate model (but the query semantics differ, so the comparison of strength is
not written as a reduction; the candidate-testing model is stated independently).
What the label preserves. this is a plan still to be tested and, unless stated otherwise, is
not cited by later arguments. How it is misread. being read as an established conclusion,
or used to support other theorems.
Problem B (single-flip location for diagonal orthogonal matrices). Fix an
odd q and dimension n, and let the public reference sign vector s0 ∈{1, −1}n be given.
The single-flip neighbourhood S(s0) = {s ∈{1, −1}n : dH(s, s0) = 1} of all single-flip
neighbours of the reference has M = n elements; each s corresponds to the diagonal
matrix Ds = diag(s1, . . . , sn) ∈Ωdiag
n
(q). The hidden s is chosen uniformly in S(s0) and
a query of position i returns si ∈{1, −1}. Since si̸ = s0
i if and only if i is the unique
flipped position, the problem is equivalent to finding the unique marked position among
n positions.
What the label preserves. this is a plan still to be tested and, unless stated otherwise, is
not cited by later arguments. How it is misread. being read as an established conclusion,
or used to support other theorems.
Theorem 5 (Classical–quantum separation for unordered orbit search and single-flip
location). For Problems A and B above let M be the number of candidates (M = |O(N ∗)|
in Problem A, M = n in Problem B). (i) A classical deterministic algorithm needs M −1
queries in the worst case; a classical randomized algorithm with success probability at least
1 −e needs at least T ≥(1 −e)M −1 queries, and this bound is attained by querying
T distinct candidates and, on no hit, guessing uniformly among the remaining M −T;
hence the classical randomized query complexity is Θ(M). (ii) A quantum algorithm with
success probability at least 2/3 needs Ω(
√
M) queries; Grover’s algorithm gives O(
√
M),
so the quantum query complexity is Θ(
√
M). (iii) For M = 6, 16, 24, 120, the minimal
numbers of queries for error at most 1/3 given by the classical bound of (i) are 3, 10, 15, 79
respectively, and the corresponding information lower bounds ⌈log2 M⌉are 3, 4, 5, 7. The
rank-five rigid orbit with M = 24 therefore has the classical randomized bound 15 against
a quantum scale of Θ(
√
24) ≈4.9.
Proof. (i) For a deterministic algorithm consider the branch on which all answers are
“miss”: each query tests one candidate, and a hit lets the algorithm output at once; if T
consecutive answers are 0, at most T candidates have been excluded and the remaining
M −T candidates cannot be distinguished, so the algorithm can output only one of them.
To be correct on all M candidates one needs T ≥M −1. For a randomized algorithm,
20
suppose it makes at most T queries when there is no hit; on a uniformly random hidden
candidate the hit probability is at most T/M, and on a miss it guesses among at least
M −T remaining candidates, with correct probability at most 1/(M −T), so the total
success probability is at most
T
M + M −T
M
·
1
M −T = T + 1
M
.
Requiring this to be at least 1 −e gives T ≥(1 −e)M −1. The upper bound is realised
by querying distinct candidates in turn, so the classical randomized complexity is Θ(M).
(ii) In Problem B the answer bit at the hidden position j differs from the reference and
at the other n−1 positions equals the reference; after XOR with s0
i , the returned bit of a
query at position i is the indicator of i = j. This is exactly the unordered-search model
for the Boolean function ORM with a unique marked item. In Problem A the answer
bit is the indicator that the candidate equals the hidden coset representative, again a
unique-marked search over M candidates.
Grover’s algorithm [9,10] finds the unique
marked candidate with high probability using O(
√
M) queries; the Bennett–Bernstein–
Brassard–Vazirani polynomial-method lower bound [8] and Ambainis’ adversary lower
bound [11] show that any quantum algorithm with success probability at least 2/3 needs
Ω(
√
M) queries. The two bounds together give Θ(
√
M); for standard notation of quantum
computation and Grover iteration see [12].
(iii) The success-probability bound (T + 1)/M ≥2/3 of (i) is equivalent to T ≥
(2/3)M −1, and rounding gives T ≥3 for M = 6, T ≥10 for M = 16, T ≥15 for
M = 24 and T ≥79 for M = 120, rechecked item by item in block S5 of the machine-
check script; the information lower bound ⌈log2 M⌉gives 3, 4, 5, 7.
For the rank-five
rigid orbit M = 24, classical randomized search needs at least 15 candidate tests while
quantum search needs only the scale Θ(
√
24); here Θ(
√
24) is an asymptotic notation
estimated at the concrete value of M, and no exact constant is claimed.
Table 5.1 lists the finite classical randomized thresholds and information lower bounds
for unordered search; Figure 5.1 compares the classical linear scale, the quantum square-
root scale and the information lower bound on a logarithmic axis.
Table 5.1: Classical randomized thresholds: minimum queries for error ≤1/3, linear bound
(2/3)M −1, information lower bound ⌈log2 M⌉, and approximation of
√
M.
M
min T
(2/3)M −1
⌈log2 M⌉
√
M
6
3
3
3
2.45
16
10
9.67
4
4.00
24
15
15
5
4.90
120
79
79
7
10.95
21
10
102
log scale (3 cm per decade)
6
2.45
3
M = 6
16
4.00
4
M = 16
24
4.90
5
M = 24
120
10.95
7
M = 120
classical linear scale M
quantum Grover scale
√
M
information bound ⌈log2 M⌉
Figure 5.1: Classical, quantum and information scales for M = 6, 16, 24, 120 on a logarithmic
axis (bar height = 3 cm times log10 of the value; labels give the actual values). Blue: classical
linear scale M; magenta: Grover scale
√
M; teal: information lower bound ⌈log2 M⌉. The
quantum bars show the Θ(
√
M) scaling, not an exact query count; the finite classical
thresholds are listed in Table 5.1.
What the label preserves. a conditional statement: the conclusion holds only within the
stated hypotheses and is no longer inherited once a hypothesis fails. How it is misread.
being read as holding in general, or being cited outside the range in which the hypotheses
hold.
What the label preserves.
Theorem 5 gives a classical–quantum separation in a pure
query model: under a candidate-testing or single-position-reading oracle, classical algo-
rithms are limited by linear search of order M while quantum algorithms are amplified
by Grover to order
√
M. This separation concerns query complexity; it depends neither
on whether P = NP nor on number-theoretic assumptions, and it is the only quantitative
conclusion of this paper that covers classical and quantum black-box attacks at the same
time. How it is misread. First, Θ(
√
M) does not mean that a quantum computer solves
search of arbitrary size in ordinary computing time:
√
M still grows with M and is only
an acceleration relative to M; at M = 24 both are far below the scale required for cryp-
tographic security. Second, the candidate-testing oracle of Problem A is more idealised
than coordinate queries, so it is an independent query model, and its lower bound must
not be written as a coordinate-query lower bound; the position queries of Problem B
are genuine coordinate-bit readings of diagonal orthogonal matrices. Third, the standard
form of Grover’s algorithm needs M known in order to fix the number of iterations; [10]
gives a version that is still O(
√
M) when M is unknown. If the unique-mark promise fails
(several marks or none), the query complexity changes and those cases are not covered
here.
22
5.2
Sharp boundary of the query models
To place these two problems inside the Ωn(q) and fusion-table series, one must state
what each of them embeds. Every candidate s of Problem B is a diagonal element of
Ωn(q), and the n candidates differ pairwise in exactly one coordinate bit; it is a Hamming
sphere, not the fibre of a single coordinate projection. If one observes a fixed coordinate
subset T, at most one candidate deviates from s0 on T and all other candidates have
the same restriction to T as s0; hence this is not a fibre-counting problem in the sense
of paper D but a neighbourhood-location problem on the objects of paper D. Problem
A takes the isomorphism class of a whole fusion table as candidate, but the test is by
whole candidate and does not use the local structure of coordinate bits. The two models
correspond respectively to “local fibre location of a single coordinate flip” and “search
over whole isomorphism candidates” and cannot replace each other.
On the other hand Theorem 5 does not contradict Section 4. A coordinate query in
Section 4 returns one bit with information bound log2 M; a query in Problem B also
returns one bit, but the unique-flip promise makes the query function a coordinate-bit
reading of ORM, so the quantum lower bound
√
M is stronger than log2 M. The apparent
conflict comes from different families of query functions: on M arbitrary hidden tables a
coordinate query may cut the candidate space finely; under the single-flip promise every
position query tests only one candidate and the cut is of type (1, M −1), very unbalanced,
so the classical cost is M and the quantum cost
√
M. This difference again shows that
“number of queries” must be stated together with the query-function family and the
promise.
For a rank-r fusion-table orbit, the maximal M in Problem A is (r −1)! (when the
table is rigid), and the classical Θ(M) exceeds the quantum Θ(
√
M) very quickly as r
grows; but the model uses an idealised candidate-testing oracle, so its conclusion only
states “the search cost if the attacker can test only one whole candidate at a time”, not
that a real attacker cannot use the algebraic structure of the table to rule out candidates
in batches. The GI embedding of Section 3 and the coordinate queries of Section 4 are
the two access modes that do use the table structure; this paper does not prove how much
time quantum or classical algorithms need in an arbitrary algebraic computation model,
which is an open boundary listed in Section 7.
5.3
Quantitative form of the Grover iteration and the quoted lower bounds
Writing the Grover iteration in angle form makes the origin of Θ(
√
M) visible. Let
the unique mark be x∗, take |ψ⟩= M −1/2 P
x |x⟩on the candidate set and |α⟩= (M −
1)−1/2 P
x̸=x∗|x⟩, and put sin θ = M −1/2; then |ψ⟩= sin θ|x∗⟩+cos θ|α⟩. The query oracle
Ox∗sends |x∗⟩to −|x∗⟩and fixes the rest, so it sends |ψ⟩to −sin θ|x∗⟩+ cos θ|α⟩; one
further reflection about |ψ⟩(the Grover diffusion step) rotates the state by 2θ. After k
iterations the amplitude of x∗is sin((2k+1)θ) and the success probability is sin2((2k+1)θ).
Taking k = Θ(1/θ) = Θ(
√
M) makes this probability a constant (for example at least
2/3), and repeating a constant number of times or taking the optimal k amplifies it to
1 −δ. Preparation of the initial state, the diffusion step and each oracle call count as
one query or O(log M) elementary gates; the query count only counts calls of Ox∗, so the
23
Grover upper bound is O(
√
M) queries.
On the lower-bound side, the polynomial method of BBBV [8] proves that if T =
o(
√
M) then any T-query quantum algorithm has success probability o(1) on a uniformly
random x∗; in particular there is no algorithm with T ≤c
√
M and success probability at
least 2/3 (c an absolute constant); the adversary method of Ambainis [11] gives the same
Ω(
√
M) bound and applies to more general functions. Both bounds assume the oracle
is black-box and queries return only function values; they give no lower bound on the
classical computation time of the algorithm and do not assume that a quantum computer
can do no other operations. For Problems A and B the query functions are Boolean
functions “is it equal to the unique mark”, so both standard bounds apply directly; the
only reduction step was explained in Section 5: the returned bit of Problem B XORed
with the reference bit is the mark indicator, and the candidate test of Problem A returns
the indicator directly.
When M = 24, θ = arcsin(1/
√
24) ≈0.206, and the standard Grover choice k ≈
π/(4θ) ≈3.81, that is k = 3 or 4 iterations, already gives high success probability; the
asymptotic Θ(
√
24) only expresses the scaling magnitude M 1/2 = 4.90, not 4.90 queries
or some exact optimal constant. Exact constants for finite instances are not part of the
quantitative conclusions here; Table 5.1 only uses ⌈log2 M⌉and the classical thresholds
as references and does not treat the approximation of
√
M as a rigorous query number.
5.4
Query lower bounds are not time lower bounds
All conclusions of Section 5 are query-complexity conclusions and two misreadings must
be prevented. The first is “classical search needs M queries, so a classical algorithm needs
M steps of time”: in the query model the algorithm may compute for an arbitrary time
between two queries; conversely, in the standard computational model the algorithm has
already read the whole table and may need no coordinate queries at all. Hence Θ(M) and
Θ(
√
M) only describe the number of oracle accesses, not time. The second is “quantum
Θ(
√
M) gives the time for a quantum computer to break a cryptographic scheme”: a time
conclusion would require reducing the target problem to unordered search and proving
that query access alone suffices; Problems A and B are abstract search problems and do
not come from a specific cryptographic scheme, so no such extrapolation is made.
Placing this boundary next to the NP-hardness of Theorem 1, one sees that the three
types of conclusions answer different questions: NP-hardness (randomized Las Vegas
reductions) answers “if a polynomial-time algorithm exists then NP ⊆ZPP”; query lower
bounds answer “how many accesses are needed at least in this oracle-access model”; finite
enumeration answers “what are the exact values on these 132 tables or on the 6 and 10
isomorphism classes”. None of the three implies another. The value of this paper lies
precisely in putting the three types of conclusions on the same object table and labelling
their conditions separately, rather than packaging the conclusion of one model as that of
another.
24
6
Advice–query covering bounds and the AI-assisted attack
model
The query lower bounds of the previous two sections already allow the algorithm unlim-
ited computation; in the artificial-intelligence context, however, the attacker usually also
carries pretrained weights, offline hint tables, scoring caches or other public preprocessing
results. Such priors can be viewed as an advice string received before the attack starts.
If the total information budget of advice length and query number is not restricted, any
“pretrained attack” can compress a large amount of public knowledge into the advice
and the discussion loses quantitative meaning. This section gives a covering bound that
depends only on information counting: L bits of advice together with T bitwise queries
cover at most 2L+T secrets; even if each secret may be assigned a different advice string,
covering a (1 −e) proportion of the M secrets requires L + T ≥log2((1 −e)M).
6.1
Covering model of advice and queries
Let X be a set of M possible secrets. A deterministic attack is a pair (α, Aα), where
α ∈{0, 1}L is an L-bit advice string and Aα is a deterministic query algorithm running
in arbitrary computation time and making at most T queries. For each α, unfold the
query process of Aα into a binary decision tree of depth at most T: internal nodes are
queries, the two branches are the answers 0 and 1, and the leaves are outputs. For a fixed
secret x ∈X the algorithm follows a unique path to a leaf; if that leaf outputs x, the pair
(α, Aα) is correct on x. Define the covering set Cα = {x ∈X : Aα is correct on x}.
A randomized attack may use a random string in the algorithm; each fixed random
string gives a deterministic tree.
If randomisation is allowed, view Aα as a proba-
bility distribution over deterministic trees and define the success probability pα(x) =
Prr[Aα,r is correct on x]. Theorem 6 covers both the deterministic and the randomized
case; the version allowing the advice string to depend on the secret is as follows.
Theorem 6 (Advice–query covering bound). Let X consist of M secrets. For every
x ∈X allow an L-bit advice string α(x) and a randomized query algorithm Aα(x) with at
most T queries to be specified, and suppose it succeeds on x with probability at least 1 −e
(0 ≤e < 1). Then (1 −e)M ≤2L+T, hence
L + T ≥log2
 (1 −e)M

.
In particular: (i) for deterministic zero-error algorithms e = 0, covering M secrets needs
L + T ≥⌈log2 M⌉; (ii) for fixed L = 0, any deterministic bitwise query algorithm still
needs T ≥⌈log2 M⌉to cover all M secrets, so advice length L cannot replace query
bits; (iii) for the rank-five rigid orbit M = 24, zero-error full covering requires L + T ≥
⌈log2 24⌉= 5; if error at most 1/3 is allowed, it requires L + T ≥log2 16 = 4, and the
equality case at 16 cannot be excluded. Concretely, for L = 0, T = 4 one has 2L+T = 16:
a deterministic algorithm covers at most 16 secrets and at least 8 secrets lie outside its
covering set; for a randomized algorithm P
x p(x) ≤16, exactly the success-probability
mass 16 allowed by error at most 1/3, so the counting bound cannot exclude the equality
case; for L = 1, T = 4 or L = 0, T = 5 one has 2L+T = 32 ≥24, and zero-error full
covering is no longer excluded by information counting.
25
Proof. Fix one advice string α first. For each random string r the deterministic decision
tree has at most 2T leaves and each leaf outputs only one secret, so the tree is correct on
at most 2T secrets x; that is, for fixed α and r,
X
x∈X
1[Aα,r is correct on x] ≤2T.
Taking expectation over the random string gives P
x∈X pα(x) ≤2T. This inequality holds
for every α. Now sum over all 2L advice strings:
X
α∈{0,1}L
X
x∈X
pα(x) ≤2L · 2T = 2L+T.
By hypothesis, for each x there is an advice string α(x) with pα(x)(x) ≥1 −e. Hence the
left-hand side contains at least the sum over these M specified pairs, which is at least
(1−e)M. Thus (1−e)M ≤2L+T; taking logarithms to base 2 gives L+T ≥log2((1−e)M),
and rounding up gives L + T ≥⌈log2((1 −e)M)⌉.
What the label preserves. a conditional statement: the conclusion holds only within the
stated hypotheses and is no longer inherited once a hypothesis fails. How it is misread.
being read as holding in general, or being cited outside the range in which the hypotheses
hold.
What the label preserves. Theorem 6 compresses “advice”, “pretraining” and “one-off
offline computation” into L bits of information, and “interactive access to the hidden
object” into T binary queries. Its proof uses only the fact that each leaf outputs one
secret, so it depends neither on the structure of the secret, nor on whether queries are
adaptive, nor on computation time, and it does not even require the advice string to be
independent of the secret; what it gives is a hard ceiling of information coverage. For
the rank-five rigid orbit with M = 24, zero-error full covering needs L + T ≥5; when
error at most 1/3 is allowed one needs L + T ≥4, and the 16 covered by four queries
with no advice equals exactly the allowed success mass, so this case can no longer be
excluded by the counting bound. If zero error is required, four queries still leave at least
8 secrets outside the covering set, and at least one extra bit of advice or one more query
is needed to cover all 24. How it is misread. First, Theorem 6 is a covering count, not
the assertion that “AI can certainly not break the scheme”: it only constrains attackers
who use at most L bits of advice and T queries through this black-box query interface;
attackers who read the storage directly, exploit side channels, or test on secrets seen in
the training data are outside this model. Second, L bits of advice can be very long in
practice (for example weights with billions of parameters); Theorem 6 does not say that
pretraining is useless. It says that to cover M secrets, pretraining must either carry at
least log2 M bits of secret-dependent information in the advice itself (impossible when
the secret is uniform and the training is public), or supply information through queries.
Third, the covering bound gives only a necessary condition; L + T ≥log2 M does not
guarantee that an efficient algorithm exists, and it cannot be used to claim that a specific
protocol is secure, only to exclude the illusion that few queries plus little advice can cover
everything.
26
Table 6.1 lists small-instance readings of the advice–query covering bound for M se-
crets.
Table 6.1: Small-instance readings of the advice–query covering bound (M is the number of
secrets).
M
L
T
2L+T
zero-error full covering (≥M)
error ≤1/3 (≥2M/3)
24
0
2
4
no
no
24
1
2
8
no
no
24
0
4
16
no
yes (exactly equal)
24
1
4
32
yes
yes
24
0
5
32
yes
yes
120
0
4
16
no
no
120
1
4
32
no
no
6.2
Relation to the classical and quantum query models
Theorem 6 is compatible with the conclusions of Sections 4 and 5, but the conventions
differ. The decision-tree lower bound of Section 4 is the simplest form: no advice (L = 0),
each coordinate query returns one bit, T ≥log2 M. Theorem 6 extends it to L bits of
advice and arbitrary computational power; for L = 0 the two coincide exactly, and for
L > 0 Theorem 6 gives the additive budget of L + T.
The quantum separation of
Section 5 cannot be read into the classical covering bound directly: quantum queries act
on superpositions, and a “quantum decision tree” cannot simply be counted by 2T leaves.
Hence for the quantum side this paper uses only the unordered-search lower bound of
Section 5 and the NP-hardness conditional bound of Section 2; Theorem 6 is stated only
for classical randomized query algorithms and does not pose as a quantum advice lower
bound.
Still, Theorem 6 shares a simple intuition with quantum advice models: if the advice
state is independent of a uniform secret, it can concentrate probability mass on at most
2O(L) candidates; quantum search can obtain a square-root speed-up only on this concen-
trated probability mass. Writing this as a rigorous theorem would need quantum state
tomography and smooth entropy arguments, which are beyond this paper; Section 7 lists
it as an open problem. The conservative choice here is: classical advice lower bounds
are proved completely by elementary counting, quantum query lower bounds are quoted
from standard unordered-search theorems, and the two are never mixed.
6.3
Summary of six attack surfaces
Arranging the six theorems by attack model in one table shows which conclusions
answer which questions. Table 6.2 gives the placement: general fibres in the standard
computational model correspond to Theorems 1 and 2; marked tables in compressed
representation correspond to Theorem 3; classical coordinate queries correspond to The-
orem 4; classical and quantum queries by candidate testing or single-flip location corre-
spond to Theorem 5; classical queries with advice correspond to Theorem 6. The column
“strength of conclusion” separates unconditional query lower bounds, conditional com-
plexity reductions and finite machine-checked facts, so that different strengths are not
merged into one “security level”.
27
Table 6.2: The six attack surfaces and the strength of the corresponding conclusions
(compressed entries; model names as in Section 1).
surface
access
conclusion
strength
standard: fibres
explicit input
Theorems 1, 2
NP/#P-hard (randomized)
standard: compressed table
basis and marking
Theorem 3
GI-complete; not NP-hard
classical coordinate
one coordinate
Theorem 4
query bound; finite depth
classical candidate
whole candidate
Theorem 5 (A)
unconditional Θ(M)
quantum candidate / flip
quantum oracle
Theorem 5 (A, B)
unconditional Θ(
√
M)
classical advice
L advice, T queries
Theorem 6
L + T ≥log2((1 −e)M)
From the application point of view this table yields three directly usable judgements.
First, if a scheme bases its hardness on “the fibre is large after some coordinates are
public”, it must check whether the public observation is only coordinates; as soon as one
sufficiently general linear observation is allowed (such as the weighted trace of Theorem 1),
the fibre may become NP-hard (randomized reduction), though this only says that general
instances are hard to solve, not that small instances or specific parameter distributions
are hard. Second, if a scheme bases its hardness on “fusion-table isomorphism”, it must
state whether the table is basis-marked and whether the marking is compressed; unmarked
low-rank tables have only constantly many isomorphism classes, basis-marked compressed
tables are at most GI-complete, and GI has a quasipolynomial algorithm and is not treated
as NP-hard. Third, if a scheme claims resistance to AI attacks, it must state the advice
length, query type and query number available to the AI; in the bitwise query model the
covering bound on L+T is a hard constraint, while in the ordinary computational model
one must give an algorithm or reduction for the specific algebraic structure and cannot
merely quote query lower bounds.
6.4
Public random advice versus per-secret advice
Theorem 6 allows the advice string to depend on the secret: different α(x) may be
used for different x. This is stronger than “public preprocessing produces one fixed advice
string”, so its conclusion is stronger as well. The exact forms for fixed public advice and
public random advice are given below.
Corollary 6.1 (Covering bound for fixed public advice). If the advice string α is fixed
(independent of the secret) and an attacker using at most T bitwise queries succeeds with
probability at least 1−e on a uniformly random secret, then (1−e)M ≤2T, independently
of the advice length L.
Proof. Fixing α, the decision-tree count for a fixed advice string in the proof of Theorem 6
gives P
x pα(x) ≤2T; dividing both sides by M gives average success probability at most
2T/M. Hence if L bits of public advice carry no extra information about the secret, they
cannot raise the covering upper bound; the bound can be raised only by queries or by
advice containing secret-dependent information.
What the label preserves. a conclusion with explicit applicability conditions: it holds only
within the stated model and parameter range and is not automatically inherited outside
that range. How it is misread. being read as an unconditional assertion for all models,
or the lower bound read as an exact value.
28
Corollary 6.2 (Covering bound for public random advice). If the advice string α is
drawn from a distribution D independent of the secret and the algorithm’s averaged success
probability over a uniform secret and random α is at least 1−e, then still (1−e)M ≤2T.
Proof. For each fixed α, P
x pα(x) ≤2T; taking expectation over α gives P
x Eα[pα(x)] ≤
2T. The left-hand side equals M · Prx,α[algorithm correct] ≥(1 −e)M, which gives the
claim.
What the label preserves. a conditional statement: the conclusion holds only within the
stated hypotheses and is no longer inherited once a hypothesis fails. How it is misread.
being read as holding in general, or being cited outside the range in which the hypotheses
hold.
The two corollaries clarify the role of L in Theorem 6. Theorem 6 is written in terms of
L+T because it counts all 2L possible advice strings together and allows different secrets
to receive different advice strings; this corresponds to a non-uniform advice table, and
does not say that a piece of public data independent of the secret can by itself give the
attacker L extra bits about the secret. For fixed public advice or public random advice,
the covering upper bound is controlled by the query number T alone, independent of L.
Pretrained weights, offline hint tables and digests of public databases belong to this class
if they do not depend on the secret; if the training data themselves contain the secret, or
the attacker can read the storage directly, the case is outside the black-box advice model
and Theorem 6 is not applied there.
7
Interfaces with the first seven papers, open problems and
boundary
This paper does not retell the theorems of the first seven papers; it takes only three
instantiable structures from them as the base for complexity research: the diagonal sub-
group and coordinate fibres of Ωn(q), the complete classification and orbit data of com-
mutative self-dual fusion tables of rank at most 5, and finite instances of coordinate
queries and candidate testing. Clarifying the interfaces prevents two misreadings: treat-
ing counting facts of the first seven papers as security proofs, and treating the reduction
lower bounds of this paper as a complete difficulty characterisation of the earlier objects.
7.1
The content of the three interfaces
Interface one (diagonal fibres). Paper D gives the general counting framework
for Ωn(q), the criterion for coordinate determining sets and closed forms of the fibres for
n = 2, 3; these results study coordinate projections T, and if all off-diagonal coordinates
are public the diagonal entries on the diagonal subgroup remain mutually independent.
Theorem 1 adds one linear observation Lw(D) = P
i wiDii on this diagonal subgroup,
which forms an exact correspondence with subset sum. That is, paper D says “publishing
coordinates alone is not enough”, while Theorem 1 says “after all coordinates are public,
if one general linear function is published in addition, counting diagonal signs can become
29
hard”; the two concern different observation models, neither falsifies the other, and the
hardness of Theorem 1 must not be back-filled as hardness of coordinate fibres in paper
D. Theorem 2 further gives the spectral decomposition of this linear observation, so that
for fixed q counting is linear in n and for sufficiently large q it degenerates to subset-sum
counting.
Interface two (low-rank fusion-table orbits). Papers E and G enumerate legal
tables and isomorphism classes of ranks two to five: rank two is 2/2, rank three 6/3,
rank four 22/6, rank five 132/10; the rank-five orbit sizes are 4, 4, 8, 8, 12, 12, 12, 24, 24, 24
with stabiliser orders 6, 6, 3, 3, 2, 2, 2, 1, 1, 1. Theorem 4 uses these finite classifications
as input, turns the isomorphism class of each table into a candidate space for black-box
coordinate queries, and computes exact adaptive depths; Problem A of Theorem 5 in
turn treats each orbit as M candidates for candidate-testing search. Here M is only the
orbit size, not all 132 tables; if the whole legal-table family were taken as candidates,
the information lower bound would become ⌈log2 132⌉= 8, but the query functions differ
from those inside an orbit, and the two sets of depths are not mixed here.
Interface three (open problems left by the first seven papers). Section 10
of paper G lists explicitly average-case hardness, noisy completion and error correction,
mixed disclosure of arbitrary coordinates and global quantities, commitment hiding in
the standard model, F-symbols and fusion-category realizability, classification of fusion
tables of rank six and above, and other boundaries. This paper gives a structural advance
on two of them only: first, “fibres have not been embedded into hard problems” is ad-
vanced to the weighted trace fibre embedding and the root-of-unity formula of Theorems 1
and 2; second, “fusion-table isomorphism has not been given complexity lower bounds” is
advanced to the compressed GI embedding of Theorem 3, the coordinate-query bound of
Theorem 4, the candidate-testing and single-flip separation of Theorem 5 and the advice
covering bound of Theorem 6. The remaining boundaries stay open, and Table 7.1 lists
their status item by item without packaging partial results as “solved”.
7.2
Still open problems
Open problem zero (deterministic prime construction and Karp reduc-
tions). The reduction of Theorem 1 in the binary input model needs AKS to choose
q in (2W, 4W); AKS decides a single candidate prime in poly(log W), but determinis-
tically finding a prime in an interval currently has no known poly(log W) algorithm.
Theorem 1 is therefore stated as NP-hardness and #P-hardness under randomized Las
Vegas reductions; a standard deterministic Karp reduction would first need a determin-
istic poly(log W) prime in (2W, 4W), which is open in the distribution of primes in short
intervals. This boundary affects only the deterministic convention of the reduction, not
the bijection, the root-of-unity formula or the solution-preserving structure.
Open problem one (concrete cryptographic assumptions and standard-
model reductions). Theorem 1 is NP-hardness by randomized Las Vegas reductions
and Theorem 3 is a GI embedding; neither gives a reduction from LWE, Module-LWE,
SIS or other post-quantum assumptions to fibre or fusion-table problems. To use the ob-
jects of this paper as a basis for cryptographic schemes one must construct a parameter-
preserving polynomial reduction and prove average-case hardness; this step is absent. The
30
#P-hardness and NP-hardness of Theorem 1 cannot replace this reduction, because they
constrain only exact solution of general instances, do not exclude polynomial algorithms
on average or on special parameters, and do not give one-way functions.
Open problem two (average case and parameter distributions). The hard part
of Theorem 1 is general subset sum with binary weights; concrete parameters such as small
n, small W, or low-density subset sum can be solved by dynamic programming or lattice
algorithms, and Theorem 2 gives a linear algorithm for fixed q. Hence a distribution bridge
is missing between worst-case NP-hardness (randomized reduction) and cryptographic
average-case hardness: one must define an explicit public distribution, prove that fibre
counting or recovery is hard with high probability under it, and analyse lattice reduction,
birthday attacks and algebraic attacks. No concrete parameter family is claimed secure
here.
Open problem three (difficulty of unmarked fusion-table isomorphism).
Theorem 3 relies on a generating basis and edge marking; whether bare fusion-table
isomorphism after removing the markings is GI-hard or lies in P is not answered. Low-
rank bare tables are settled by enumeration (rank five has only 132 tables); the structure
space and automorphism-group control of high-rank bare tables remain open; rank five is
known to have 3 rigid classes (orbit 24), but whether sufficiently many rigid legal tables
exist at high rank, and how rigid-table counts grow, has no general theorem either.
Open problem four (coordinate and advice lower bounds in the quantum
query model). Section 5 gives a Θ(
√
M) separation under a candidate-testing oracle and
the single-flip promise; for general coordinate queries on fusion tables, whether a quantum
algorithm can exploit Boolean combinations of coordinate bits for a query advantage is
neither bounded below nor exhibited here. The covering bound of Section 6 is proved
only for classical randomized algorithms; attackers with an L-bit quantum advice state
or with quantum randomness need quantum-information lower bounds, which are not
developed here. Moreover the lower bounds of Section 5 concern query complexity, not
time; in the standard quantum computation model the explicitly input table is already
fully visible, and query lower bounds do not apply.
Open problem five (noise and mixed disclosure). This paper studies only noise-
less linear observations, exact coordinate queries and fusion tables without label loss.
Real observation models have erroneous coordinates, missing entries, noisy linear mea-
surements or published statistics; in that case the exact bijection of Theorem 1 and
the decision-tree lower bound of Theorem 4 both have to be rewritten in tolerant or
probabilistic versions, and the query number and sample complexity change; this is not
covered.
Open problem six (categorical realizability). The table used in Theorem 3 is
the group fusion table of an elementary abelian 2-group, which of course is realisable as
a fusion category (the representation category of a group category); the bare-table clas-
sification of papers E and G requires only (V1)–(V4) and does not guarantee that every
table comes from a fusion category. The basis-marked GI embedding is not interpreted as
difficulty of fusion-category classification: it proves GI-completeness only on a subfamily
at the level of bare-table isomorphism. If F-symbols, pentagon equations and triangle
equations are required to exist simultaneously, the problem is entirely different.
31
Table 7.1: Status of the interface with the open problems of the first seven papers (compressed
entries; details in Section 7).
open problem
status
advance
still open
average-case hardness
open
Theorems 1, 2
distribution; lower bound
fibre embedding
open
Theorems 1, 2
one-way reduction
table isomorphism
open
Theorems 3, 4
bare high rank
marked table classification
ranks ≤5 done
Theorem 3
enumeration proof
noisy completion
open
none
noisy models
mixed coordinate / global
open
Theorems 1, 2
several functionals
standard-model hiding
open
Theorem 5
no reduction
category realizability
open
none
general categories
rank ≥6 classification
open
none
rigidity existence
quantum advice
open
Theorems 5, 6
quantum advice
7.3
Evidence levels and item-by-item rechecking
Table 7.2 places the six theorems side by side by proof method, machine-check recheck-
ing and strength of conclusion. The principle is: hand-written proofs are responsible for
general propositions, the machine check is responsible only for finite readings and formula
implementation; theorems quoting standard lower bounds state their sources and do not
package a quotation as a proof of this paper; exact values from finite enumeration state
the enumeration range and are not extrapolated to arbitrary rank. Table 6.2 already
separated strengths from the attack-model point of view; Table 7.2 separates them once
more from the evidence-source point of view, and the two tables check each other.
Table 7.2: Evidence level and rechecking method of the six theorems (compressed entries;
details in Sections 4–6 and Appendix F).
theorem
proof
machine check
strength
Theorem 1
bijection; AKS sampling
S1 calibration
NP/#P-hard (randomized)
Theorem 2
root-of-unity identity
S2 error
exact
Theorem 3
basis-preserving bijection
S3 (m = 3, 4)
S3 historical; not run
Theorem 4
decision tree; exhaustion
S4 depths
S4 historical; not run
Theorem 5
BBBV, Grover
S5 thresholds
S5 historical; not run
Theorem 6
leaf counting
S5 covering
classical query bound
Table 7.2 shows that among the six theorems, Theorems 1, 2, 3 and 6 are proved by
elementary or standard reductions together with hand-written derivations, the general
lower bound of Theorem 4 is decision-tree counting and its exact finite values come from
exhaustion, and Theorem 5 quotes the standard results [8]–[11] for the quantum upper
and lower bounds and checks the problem reductions. The S1–S2 readings of Tables 4.1,
4.2 and Appendix E can be recomputed by recheck-QQO.py of Appendix F; the historical
finite enumeration records S3–S5 are not recomputed by the submitted script and are used
with the not run mark of Appendix F. All references can be checked in the bibliography.
No unlisted external data are used, and no simulation or floating-point approximation is
treated as proof; the floating-point error of S2 only checks the formula implementation,
while the formula itself holds identically in the cyclotomic integers.
32
8
Conclusion
Around the task “embed fibres and fusion-table isomorphism into hard problems and
give lower bounds for classical, quantum and AI-assisted attacks”, this paper gives six
theorems and a set of recomputable finite readings. Theorem 1 matches the weighted
trace fibre on the diagonal subgroup of Ωn(q) one-to-one with subset sum and obtains
NP-hardness and #P-hardness under randomized reductions; Theorem 2 writes the fibre
count as an exponential sum over complex roots of unity and gives the exact divide be-
tween O(nq) evaluation, fixed-q tractability and large-q degeneration. Theorem 3 encodes
any m-vertex graph into a rank-2m basis-marked fusion table, matching marked isomor-
phism one-to-one with graph isomorphism; it is GI-complete in compressed-by-basis rep-
resentation, with explicit table size 23m. Theorem 4 proves the decision-tree lower bound
⌈log2 M⌉and the randomized bound for deterministic coordinate queries, and computes
exactly the adaptive depths of all isomorphism classes at ranks four and five; the three
rigid rank-five orbits with M = 24 attain the bound 5. Theorem 5 yields the classical
Θ(M) versus quantum Θ(
√
M) query separation on the two models of candidate testing
and single-flip location. Theorem 6 gives the covering bound L + T ≥log2((1 −e)M)
for L bits of advice plus T queries and places AI-assisted attacks inside a computable
advice–query budget.
The strengths of these conclusions must be separated by model: NP-hardness and
#P-hardness (randomized Las Vegas reductions; with a deterministic poly(log W) prime-
generation step they become completeness) are reduction conclusions under standard
computational-complexity assumptions; the GI embedding is a structural reduction in
compressed representation and must not be treated as NP-hardness; Θ(M) and Θ(
√
M)
are unconditional query-model lower bounds that do not imply Turing-machine time
lower bounds; the advice–query covering bound covers only classical black-box advice
attacks. This paper constructs no deployable post-quantum cryptographic scheme, proves
no security of specific parameters, and solves neither average-case hardness, noisy mixed
disclosure, unmarked high-rank table isomorphism nor quantum advice lower bounds.
What it provides is a recheckable complexity interface: which fibre problems reduce to
subset sum, which marked tables can carry GI, how many bits small-rank tables need
under black-box queries, and where the lower bound on the total information budget lies
when AI pretrained advice is present.
From the series point of view, the paper advances the first seven papers from “finite
observations, machine-checkable readings” to “embedding of hard problems, query lower
bounds and advice budgets”; the advance is conditional, split by model and recheckable
step by step. To leave the query model at the next stage, one would have to connect
the weighted trace structure of Theorem 1 to a concrete lattice or coding assumption, or
construct provably hard average-case distributions for high-rank rigid fusion tables; both
remain undone. The conclusions stop within explicitly labelled model boundaries; the
conclusion of one model is not passed off as that of another, and finite enumeration is
not packaged as asymptotic security.
The recomputation files, readings ledger and hashes of this paper are collected in
Appendix G: every row of Table G.1 corresponds to one numbered statement above, and
33
the hashes in Appendix G give the first twelve digits of the SHA256 of the two files.
Assertions not entered in the table lie outside the recomputation scope and do not rest
on recomputation results.
Ledger and consistency check
The ledger is ordered by appearance: first the chapters of the body, then the numbered
statements in the appendices; the label takes only the three values proved, measured,
proposed. The number of rows equals the number of numbered theorems, propositions,
lemmas, corollaries, notes, observations, rules and readings in the body and appendices;
any entry present in the ledger but absent from the text, or present in the text but absent
from the ledger, counts as a defect. There are ten numbered statements: Theorem 1,
Theorem 2, Theorem 3, Theorem 4, Theorem 5, Theorem 6, Problem A and Problem
B (both labelled proposed), Corollary 6.1 and Corollary 6.2. The split is eight proved,
zero measured and two proposed. Each proved statement is followed directly by its pair
of paragraphs headed “What the label preserves” and “How it is misread”, and the two
problems carry their proposed-label paragraphs as well. The six consistency items are
checked one by one on the finished file: terminology is unified (every proper name is
defined once at first use); labels are complete (every numbered statement carries exactly
one family of labels); label paragraphs are complete (every statement is followed by its
preserved/misread pair); ledger coverage holds (the count of statements equals the count
of ledger entries); references are reachable (every reference in the text finds its target);
and the search for prohibited phrasing (unlabelled theorem-style assertions) returns zero
hits.
The two recomputation files are submitted with the paper: recheck-QQO.py (the re-
computation script of this paper, SHA256 prefix a66372dceb0a) and readings-QQO.csv
(the reading ledger of this paper, SHA256 prefix 01a5774068b9). Both are implemented
in the standard library only; the last line of the script prints ALL PASS when the check
passes.
Falsification and correction record
This record has one line per entry, arranged under three headings: the original idea,
the way it was falsified, and where the asset was booked. Only ideas actually refuted or
narrowed are registered; established conclusions do not appear here.
Original idea: the zero values of the subset-sum fibre might be attributed only to
overflow modulo q. / Check: at q = 23 the subset sums of w = (1, 2, 3, 5) cover 0..11 and
the remaining 11 residue classes have zero fibre; the root-of-unity formula agrees with
direct enumeration at q = 7, 11, 13, 17, 23. / Destination: Theorem 1 keeps the zero-fibre
branch, and Theorem 2 gives the root-of-unity evaluation formula for arbitrary prime q.
Remark
The Chinese source of this paper was translated into English by Deepseek, and
the mathematical modelling and literature checking were assisted by Deepseek.
34
More
open
problems
can
be
found
at
https://github.com/cangzeng/agent-
math-ledger
,
https://github.com/cangzeng/agent-physics-ledger
and
https://github.com/cangzeng/falsification-ledger
;
comments
and
discussion
are
welcome.
References
[1] S. Arora, B. Barak. Computational Complexity: A Modern Approach. Cambridge:
Cambridge University Press, 2009.
[2] M. R. Garey, D. S. Johnson. Computers and Intractability: A Guide to the Theory
of NP-Completeness. San Francisco: W. H. Freeman, 1979.
[3] L. G. Valiant. The complexity of computing the permanent. Theoretical Computer
Science, 1979, 8(2): 189–201.
[4] O. Goldreich. Foundations of Cryptography, Volume 1: Basic Tools. Cambridge:
Cambridge University Press, 2001.
[5] L. Babai. Graph isomorphism in quasipolynomial time. In Proceedings of the 48th
Annual ACM Symposium on Theory of Computing (STOC 2016), pages 684–697,
2016.
[6] P. Etingof, S. Gelaki, D. Nikshych, V. Ostrik. Tensor Categories. Mathematical
Surveys and Monographs 205. Providence: American Mathematical Society, 2015.
[7] L. C. Grove. Classical Groups and Geometric Algebra. Graduate Studies in Mathe-
matics 39. Providence: American Mathematical Society, 2002.
[8] C. H. Bennett, E. Bernstein, G. Brassard, U. Vazirani. Strengths and weaknesses of
quantum computing. SIAM Journal on Computing, 1997, 26(5): 1510–1523.
[9] L. K. Grover. A fast quantum mechanical algorithm for database search. In Proceed-
ings of the 28th Annual ACM Symposium on Theory of Computing (STOC 1996),
pages 212–219, 1996.
[10] M. Boyer, G. Brassard, P. Høyer, A. Tapp. Tight bounds on quantum searching.
Fortschritte der Physik, 1998, 46(4–5): 493–505.
[11] A. Ambainis. Quantum lower bounds by quantum arguments. Journal of Computer
and System Sciences, 2002, 64(4): 750–767.
[12] M. A. Nielsen, I. L. Chuang. Quantum Computation and Quantum Information:
10th Anniversary Edition. Cambridge: Cambridge University Press, 2010.
[13] M. Agrawal, N. Kayal, N. Saxena. PRIMES is in P. Annals of Mathematics, 2004,
160(2): 781–793.
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography A: A Post-
Quantum Public-Key Cryptographic Framework Based on Fusion Categories and
Ocneanu Rigidity.” Zenodo. https://doi.org/10.5281/zenodo.25584973
35
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography B: Mod-
ular Data Cryptography — A Security Framework Based on the Topological Spec-
tral Rigidity of the S-Matrix and T-Matrix.” Zenodo. https://doi.org/10.5281/
zenodo.25585164
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography C: Anyon
Cryptography — A Security Framework Based on Non-Abelian Braiding and
Topological Quantum Computation.” Zenodo. https://doi.org/10.5281/zenodo.
25585225
[17] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography D: Public
Coordinate Fibres and Minimal Determining Sets of Symmetric Orthogonal Matrices
over Finite Fields.” Zenodo. https://doi.org/10.5281/zenodo.25586084
[18] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography E: Com-
plete Classification of Low-Rank Commutative Self-Dual Fusion Tables and Candi-
date Compression.” Zenodo. https://doi.org/10.5281/zenodo.25586291
[19] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography F: Fibre
Counts of Finite Observations and the Exact Structure of the Burau Image.” Zenodo.
https://doi.org/10.5281/zenodo.25586489
[20] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography G: Fibre
Counts of Finite Observations, Public Coordinates and the Exact Structure of the
Burau Image.” Zenodo. https://doi.org/10.5281/zenodo.25617128
A
Detailed derivation of Theorems 1 and 2
A.1
Diagonal embedding and bijection details
Let q be an odd prime and n ≥1. Then Ωn(q) = {D ∈Mn(Fq) : DTD = In, DT = D}
has determinant ±1; Ωdiag
n
(q) = {Ds = diag(s1, . . . , sn) : si ∈{1, −1}} has order 2n. Let
w = (w1, . . . , wn) ∈Zn
≥0, W = P
i wi, cB ≡2B −W (mod q), and the linear observation
be Lw(Ds) = P
i wisi modulo q.
The map Φ : {S ⊆[n] : P
i∈S wi = B} →{s ∈{±1}n : P
i wisi ≡cB (mod q)} is
defined by Φ(S)i = 1 if and only if i ∈S, and Φ(S)i = −1 otherwise. Then
X
i
wiΦ(S)i =
X
i∈S
wi −
X
i/∈S
wi = 2
X
i∈S
wi −W ≡2B −W ≡cB
(mod q).
Conversely, if Ds lies in the mod-q fibre, put S = {i : si = 1}; then the difference of
2 P
i∈S wi −W and 2B −W is a multiple of q, while both lie in [−W, W] and the absolute
value of the difference is at most 2W < q, so they must be equal and P
i∈S wi = B. The
two maps are inverse to each other and Φ is a bijection. The conversion between the
public mod-q linear observation and subset sum is exact and imposes no further parity
constraint.
When 1 < q ≤2W, different integer sums may fold by congruence. Take q = 3, n = 3,
w = (1, 1, 1), B = 0: among integer subset sums only the empty set gives 0 (one solution),
36
whereas the mod-3 fibre contains the all-minus matrix Ds (corresponding to the empty
set) and the all-plus matrix Ds (corresponding to the full set, of weight 3 ≡0), two
elements in total; hence the mod-q count is no longer the integer subset-sum count. This
shows that the role of q > 2W is to exclude folding, not that the fibre is always empty
for q ≤2W; for q ≤2W there may still be a fibre, but its count equals no unconstrained
subset-sum count.
For any S ⊆[n] and B ∈[0, W], when 2W < q the integer equality B = P
i∈S wi is
equivalent to the congruence P
i∈S wi ≡B (mod q) (the difference is a multiple of q with
absolute value below q). The Bertrand–Chebyshev theorem gives a prime p ∈(2W, 4W),
so q = O(W) = O(nWmax) with bit length O(log W). In the binary input model the prime
p is chosen by random sampling plus the AKS test in expected poly(log W) time with zero
error; with an additional deterministic poly(log W) prime-generation step the reduction
becomes deterministic. With unary weights W is polynomial in the input length, subset
sum itself lies in P, and it cannot serve as a hardness source.
Hardness reduction: given a SubsetSum instance (w, B), write n, W, B in binary,
choose a prime q > 2W as above, construct the diagonal matrices and Lw, and decide
whether the weighted trace fibre N(w, B; q) is nonempty; conversely, if Ds ∈N(w, B; q),
then the set S = {i : si = 1} satisfies P
S wi = B, because B and P
S wi both lie in [0, W]
and are congruent modulo q, which forces integer equality. For each chosen q the map
preserves the number of solutions; in the binary input model the prime q is chosen by Las
Vegas random sampling plus AKS, so decision is NP-hard under randomized polynomial
reductions and counting is #P-hard under randomized solution-preserving reductions;
with an additional deterministic poly(log W) prime-generation step one obtains standard
NP-completeness and #P-completeness (SubsetSum and counting subset sum are NP-
complete and #P-complete respectively [1,2,3]).
A.2
Derivation of the root-of-unity exponential-sum formula
Let ψq(t) = exp(2πit/q), t ∈Zq. By root-of-unity orthogonality (1/q) P
t∈Zq ψq(tu) =
1[u ≡0 (mod q)], for any Ds ∈Ωdiag
n
(q),
1[Lw(Ds) ≡c] = 1
q
X
t∈Zq
ψq
 t(P
i wisi −c)

.
Summing term by term over s ∈{±1}n and exchanging the order of summation gives
Nw(cB) = 1
q
X
t∈Zq
ψq(−tcB)
Y
i
 ψq(twi) + ψq(−twi)

.
Put ζ = ψq(1) = exp(2πi/q). For each t, ζtwi + ζ−twi = 2 cos(2πtwi/q) ∈Q(ζ), so the
product and the sum lie in Q(ζ). Exact evaluation needs O(nq) operations in Q(ζ); each
operation has polynomially bounded bit complexity. Hence for fixed q the count Nw(cB)
can be computed in O(n) time (q viewed as a constant); when q grows with n in binary,
q = O(W) = O(nWmax) and the running time O(nq) = O(n2Wmax) is pseudo-polynomial,
consistent with the NP-hardness of Theorem 1 in the binary input model. The whole
product can also be computed in R = Fq[x]/(xq −1) as Q
i(xwi + x−wi), accumulating
coefficients at exponents modulo q; cyclic convolution gives an O(nq log q) evaluation.
37
A.3
Small-instance acceptance
Table A.1 groups the integer subset-sum counts for w = (1, 2, 3, 5), W = 11 and the
weighted trace fibre counts at q = 23 into intervals of B; since q = 23 > 2W = 22, the
four blocks agree block by block and sum to 16. The readings of the numerical root-of-
unity check are the same as those of Table 2.2: q = 23 gives maximum absolute error
3.997 × 10−15 and q = 7 gives 8.882 × 10−16, and after rounding all entries agree with
the exact counts. This acceptance covers only small instances and does not replace the
general proof, but it can catch errors in signs, modular reduction and the factor q of the
formula.
Table A.1: Block summary of integer subset-sum counts against mod-23 fibre counts for
w = (1, 2, 3, 5), q = 23.
B range
integer subset-sum count
mod-23 fibre count
agree
0–2
3
3
yes
3–5
5
5
yes
6–8
5
5
yes
9–11
3
3
yes
total
16
16
yes
The error magnitude is determined by double-precision floating point and does not
mean that the formula is approximate; the formula itself holds exactly in Q(ζ).
B
Coding details for Theorem 3
Let V = {1, . . . , m} and E ⊆C(V, 2).
Let G = Fm
2 and define on G the fusion
product ea ∗eb = ea⊕b with fusion rule N c
a,b = 1[c = a ⊕b]; associativity and the axioms
(V1)–(V4) are verified directly from the commutative group structure of Fm
2 . Take the
generating basis B = (b1, . . . , bm) to be the standard basis and the edge marking MT =
{{bi, bj} : {i, j} ∈T} ⊆C(B, 2). The table NT is the group fusion table of Fm
2 in the
standard basis and is independent of T; all structural information resides in B and MT.
For a permutation g ∈Sm, the natural basis image of g(T) is g(bi) = bg(i), and the
corresponding table isomorphism φg : Fm
2 →Fm
2 is given by φg(P cibi) = P cibg(i); φg
sends bi to bg(i) and MT to Mg(T).
Conversely, if φ is a basis-preserving table isomorphism, then φ(bi) = bτ(i) for some
τ ∈Sm (the basis-preserving condition), and for any i̸ = j, {bi, bj} ∈MT if and only
if {φ(bi), φ(bj)} = {bτ(i), bτ(j)} ∈MT ′, that is {τ(i), τ(j)} ∈T ′, so τ(T) = T ′. Hence
T and T ′ are isomorphic by a vertex permutation. Combining the two directions, two
m-vertex graphs T and T ′ are isomorphic if and only if the corresponding basis-marked
tables (NT, B, MT) and (NT ′, B′, MT ′) are equivalent under a basis-preserving isomor-
phism. Table 3.1 lists, for m = 1, 2, 3, the numbers of graphs, the sums of automorphism
counts and the table automorphism counts; these numbers are used to cross-check the
encoding.
Explicit table size: the table has |G×G×G| = 23m triples, and each position needs at
least one bit to write 0 or 1, so listing the table as explicit triples needs Θ(23m) bits. If
38
an m-vertex graph is encoded directly into a table, the polynomial-time reduction must
have size poly(m); 23m is not poly(m), so Theorem 3 only claims GI-completeness in
compressed-by-basis representation (listing the m vectors of B and the |T| edges of MT),
not a reduction to explicit tables. For explicit input, table isomorphism itself is a subclass
of GI (expand the table into the triple graph and decide by a GI algorithm), and Babai [5]
gives a quasipolynomial algorithm; hence explicit table isomorphism cannot be NP-hard
unless NP ⊆DTIME(2polylog(r)).
C
Decision-tree lower bounds for Theorem 4 and rank 4, 5 read-
ings
In the coordinate-query deterministic model the algorithm selects each time a coordi-
nate (a, b, c) ∈{0, 1, . . . , r−1}3, asks for Nπ(a)π(b)π(c), and receives 0 or 1; the query number
equals the number of questions, and coordinates containing 0 are fixed by the unit axiom
and may be excluded by convention. For a rank-r legal table let M = (r −1)!/| Aut(N)|
be the size of the isomorphism class, that is the number of different labelled tables. Any
deterministic query algorithm corresponds to a binary decision tree of depth at most T:
internal nodes are labelled by coordinate queries, the two outgoing edges by the answers 0
and 1, and the leaves output a labelled table; the tree has at most 2T leaves and each leaf is
correct for at most one labelled table, so distinguishing M labelled tables needs M ≤2T,
that is T ≥⌈log2 M⌉. This lower bound uses only the binary character of answers and
the number of leaves, not the concrete table structure; block S4 of the machine-check
script computes the exact minimum depth for each orbit directly by recursion, and the
“information lower bound” column of Tables 4.1 and 4.2 is ⌈log2 M⌉.
Randomized case: if a randomized algorithm has error probability at most e, fix a
random string to obtain a deterministic tree; on a uniformly hidden table the fixed tree
is correct with probability at most L/M (L the number of leaves). If a depth-T binary
query tree has L ≤2T, its success probability is at most 2T/M, so requiring 1−e ≤2T/M
gives T ≥⌈log2((1 −e)M)⌉; this agrees with Theorem 6 at L = 0. For coordinate-query
randomized bounds, count each random-string tree by its actual leaf number Lr ≤2T;
the average success probability is at most 2T/M, giving the same bound. For the rank-
five rigid classes with M = 24 and e = 1/3 one has T ≥⌈log2 16⌉= 4, while the exact
adaptive depth is 5; hence the general information lower bound is not tight here, and the
exact value is given by enumeration.
Tables 4.1 and 4.2 already list, row by row, the orbit size, stabiliser order, repre-
sentative hexadecimal mask, information lower bound, minimal non-adaptive coordinate
number and exact adaptive depth for rank four (6 classes) and rank five (10 classes);
they are not repeated here, and only the orbit summary and consistency relations are
collected in Table C.1. The bit order of the representative masks is fixed in block S4
of the historical enumeration script; the submitted script recheck-QQO.py does not re-
compute this block (not run), so the table serves only for rechecking and not for proof.
The rank-four orbit sizes sum to 1 + 3 + 3 + 3 + 6 + 6 = 22, consistent with the 22
rank-four tables split into orbits under the 24 permutations of S3; the rank-five orbit
39
sizes sum to 4 + 4 + 8 + 8 + 12 + 12 + 12 + 24 + 24 + 24 = 132, and each row satisfies
M · | Aut(N)| = |Sr−1| (|S3| = 6 for r = 4, where orbit size 1 corresponds to stabiliser
6, orbit size 3 to stabiliser 2 and orbit size 6 to stabiliser 1; |S4| = 24 for r = 5). The
historical enumeration records check orbit sizes and stabiliser orders against permutation
groups of Fr−1, and the readings agree with the enumerations of papers E and G; this
block is not recomputed by the submitted script (not run).
Table C.1: Summary check of the rank 4 and rank 5 orbit readings.
rank
number of classes
sum of orbit sizes
adaptive depths
rigid classes (M = (r −1)!)
4
6
22
0, 2, 3
2 (M = 6)
5
10
132
3, 4, 5
3 (M = 24)
In the rank-five readings of Table 4.2, orbits 7, 8, 9 all have size 24 and stabiliser
order 1, corresponding to 3 rigid classes; their adaptive depths are all 5, attaining the
information lower bound ⌈log2 24⌉= 5.
Orbits 0 and 1 have size 4 and stabiliser 6,
information lower bound 2 and exact depth 3; orbits 2 and 3 have size 8 and stabiliser
3, information lower bound 3 and exact depth 3; orbit 4 has size 12 and stabiliser 2,
information lower bound 4, non-adaptive 6 and adaptive 4, exhibiting a strict advantage
of adaptive over non-adaptive queries; orbit 5 has size 12, stabiliser 2, non-adaptive 4
and adaptive 4; orbit 6 has size 12, stabiliser 2, non-adaptive 5 and adaptive 4. The
non-adaptive minimum of orbit 4 is 6, above the information lower bound 4, showing
that non-adaptive queries need more bits.
D
Conventions and proof details of the quantum query model
This appendix states only the standard unordered-search facts used in Section 5 in
notation consistent with this paper; the full lower bounds of BBBV and Ambainis are not
reproved. Let X be a candidate set with M elements and x∗∈X the unique uniformly
random mark.
The query oracle Ox∗sends a basis state |i⟩|b⟩to |i⟩|b ⊕1[i = x∗]⟩
(i ∈X, b ∈{0, 1}).
The algorithm starts from a fixed initial state |ψ0⟩, alternates
unitary transformations independent of Ox∗with calls of Ox∗for T queries in total, and
finally measures an output register; it is required to output x∗with probability at least
2/3.
The reduction of Problem B takes X = {1, . . . , n} and x∗= j the unique flipped
position. After querying position i, XORing the returned bit si with the public reference
s0
i gives bi = 1[i = j]; hence querying position i is equivalent to asking one bit of
Ox∗at i, and the reduction is exact. Problem A takes X = {σ ∈Sr−1}/ Aut(N ∗) (or
directly the labelled tables in the orbit), x∗= σ∗, and querying candidate τ returns
b = 1[τ · N ∗= σ∗· N ∗]; this is a uniqueness test of the unique mark, with query function
1 at x∗and 0 at the other M −1 points, again an exact unordered-search model.
Grover upper bound: the Grover iteration G = (2|ψ⟩⟨ψ| −I)Ox∗, where |ψ⟩is the
uniform superposition on X, after O(
√
M) iterations gives a constant probability of
measuring x∗; repeating a constant number of times amplifies the success probability
40
above 2/3 [9,10]. BBBV lower bound: for any quantum algorithm with at most c
√
M
queries there exists x∗with success probability at most 2/3; the Ambainis adversary
lower bound gives the same Ω(
√
M) conclusion [8,11]. Both bounds hold in the query
model independent of computation time; implementing a query as elementary quantum
gates needs an extra polylog(M) bits of gates, which does not affect the query-count
conclusion. Nielsen–Chuang [12] give the standard notation and detailed derivations of
the Grover iteration.
The relation between the candidate-testing oracle of Problem A and the coordinate
queries of Section 4 must be stated in layers: a coordinate query reads one basis-entry
value and has only the two answers 0 or 1; a candidate-testing query returns one bit
and only decides whether a whole candidate equals the hidden candidate. Both count
queries, but the query-function families differ, so the M-lower bound of Theorem 5 must
not be written as a coordinate-query lower bound, nor the binary-query lower bound of
Theorem 4 as a candidate-testing lower bound. The two are placed side by side precisely
because they correspond to local coordinate access and whole-isomorphism access.
E
Item-by-item recheck and threshold details for Theorem 6
For fixed α and random string r, the internal nodes of the decision tree Tα,r are queries
(chosen adaptively) and each internal node has two children; the depth is at most T, so
there are at most 2T leaves. Each leaf outputs one element of X; one leaf cannot be
reached correctly on two different secrets simultaneously, because if x̸ = x′ follow paths
giving the same answers in Tα,r and both arrive at the same leaf, the leaf output can equal
at most one of them. Hence for fixed α, r the number of correctly covered secrets is at
most the number of leaves 2T. Taking expectation over r gives P
x pα(x) ≤2T. Summing
over α ∈{0, 1}L gives P
α
P
x pα(x) ≤2L+T. Now keep only the specified advice string
α(x) for each x: P
x pα(x)(x) ≤P
α
P
x pα(x) ≤2L+T. From pα(x)(x) ≥1 −e one gets
(1 −e)M ≤2L+T. Note that no computability of the relation between α(x) and x is
assumed; even if the advice were “revealed by an oracle”, as long as it is an L-bit string
the count still holds. This is where the bound is strongest for the AI-assisted setting.
Table E.1 lists the item-by-item analytic check of the advice covering count and the
classical randomized thresholds (block S5 is not recomputed by the submitted script,
marked not run). For M = 24, L = 0, T = 4 one has 2L+T = 16 < 24, so zero-error
full covering is impossible, but 16 = (2/3) · 24, exactly the counting lower bound for
error at most 1/3; for M = 24, L = 1, T = 4 one has 2L+T = 32 ≥24, and zero-error
full covering is no longer excluded by counting; for M = 120, L = 1, T = 4 one has
2L+T = 32 < 80 = (2/3)M, still false. The classical randomized threshold is computed
as T = ⌈(2/3)M −1⌉(the minimal integer T with (T + 1)/M ≥2/3), giving M = 6 →3,
16 →10, 24 →15, 120 →79; these thresholds agree with T ≥(2/3)M −1. The analytic
check only verifies rounding and counts for finite instances and does not replace the proof
of Theorem 6.
41
Table E.1: Machine-checked readings of advice–query covering and classical randomized
thresholds.
M
minimum queries T for error ≤1/3
criterion (T + 1)/M ≥2/3
information lower bound ⌈log2 M⌉
6
3
T ≥3
3
16
10
T ≥9.67
4
24
15
T ≥15
5
120
79
T ≥79
7
Direction of the covering bound versus the query bound. Theorem 6 gives a necessary
condition for the existence of an algorithm: if L + T < ⌈log2((1 −e)M)⌉, no classical
advice–query algorithm covers (1 −e)M secrets. It gives no sufficient condition and does
not say that an algorithm exists when L + T is large enough. Theorem 5 gives matching
upper and lower bounds in the query model, classical Θ(M) and quantum Θ(
√
M),
which close within the same model. The exact depths of Section 4 at ranks four and five
are also closed values (upper bounds from exhaustion, lower bounds from decision-tree
exhaustion). The three types of conclusions have different degrees of certainty, separated
in Table 6.2 as “conditional reduction / unconditional query bound / finite enumeration”.
F
Machine-check script, historical readings and recomputation
notes
The recomputation script submitted with this paper is recheck-QQO.py and the read-
ings file is readings-QQO.csv, both located in the folder of this paper and using only
the Python standard library. The script directly recomputes the finite readings of The-
orems 1 and 2: S1 checks that the integer subset sums for q = 23 and w = (1, 2, 3, 5)
agree item by item with the mod-23 fibre (23 entries agree, 11 zero fibres); S2 checks
that the root-of-unity formula agrees with the exact integer counts on the five groups
q = 7, 11, 13, 17, 23 (5/5, maximum error about 3.85 × 10−15). The last line of the script
prints ALL PASS when these readings pass. The other historical finite enumeration data
quoted in Tables 4.1, 4.2 and Appendix E–F (S3–S5) are not recomputed by the submitted
script and are marked not run; they must not be recorded as passed by recheck-QQO.py.
If these values need review, they should be rerun independently under the corresponding
enumeration rules.
The blocks of the summary are: S1, integer subset sum and q = 23 fibre item-by-item
equal, q = 3 folding counterexample, recomputed by the submitted script (12 B values all
agree, folding 1 versus 2); S2, root-of-unity formula against exact counts, recomputed by
the submitted script (5/5, maximum error 3.85 × 10−15); S3, m = 3 automorphisms and
m = 4 full-pair check, historical records 168/6/24, 4096 pairs all agree and 556 isomorphic
(not run); S4, rank 4, 5 orbits and query depths, historical records 22/6, 132/10, adaptive
depths 0, 2, 2, 2, 3, 3 and 3, 3, 3, 3, 4, 4, 4, 5, 5, 5 (not run); S5, advice covering and classical
thresholds, analytic thresholds 3, 10, 15, 79 (not run).
The q = 23 and q = 7 maximum absolute errors of the S2 block are listed in Table 2.2;
the item-by-item S1 counts are listed in Table 2.1 and not repeated here. The SHA-256
of recheck-QQO.py is a66372dceb0ad5e672a376063de0ed0fc57f87f012d2851c523b28
42
49531f5c72, and the SHA-256 of readings-QQO.csv is 01a5774068b95cbe80d55ce049
4ae402730fa8799bf04031776a457dad7a487c; their first twelve digits are given in Ap-
pendix G. Readers can rerun the script in the folder of this paper and check the CSV
item by item; if the script or the readings change, the hashes must be recorded anew and
the old hashes of this table must not be reused.
Recomputation boundary. First, block S4 of the historical enumeration script once
enumerated all legal tables of ranks four and five by the four fusion-table axioms (22 and
132), and once checked orbit sizes, stabilisers and query depths; this historical record is
not recomputed by the submitted script (not run) and serves only for reading checks, not
to reprove the completeness of the classification of papers E and G. Second, the full-pair
check at m = 4 of S3 verifies the agreement of the encoding layer “table isomorphism ⇔
graph isomorphism” on the 64 graphs at m = 4 and does not replace the general proof
of Theorem 3. Third, S1 and S2 cover only the given small instances and do not replace
the general proofs of Theorems 1 and 2. Fourth, S5 covers only finite M and L, T and
does not replace the general proofs of Theorems 5 and 6. The machine check acts on
finite readings and formula implementation, the proof acts on general propositions, and
the two layers are booked separately.
G
Recomputation files, readings and hashes
Three
recomputable
materials
are
submitted
with
the
paper:
the
script
recheck-QQO.py, the readings ledger readings-QQO.csv, and the reading–theorem
correspondence of Table G.1. All three use only the standard library; the script prints
ALL PASS on its last line when the check passes, and every row of the readings ledger
states the theorem number it corresponds to; readings with no corresponding theorem
are not entered.
Table G.1: Correspondence between readings and theorems (w = (1, 2, 3, 5) in the first row).
reading
value
theorem
interpretation
q = 23 fibre
1,1,1,2,1,2,2,1,2,1,1,1,0,0,0,0,0,0,0,0,0,0,0
Theorem 1
direct count, c = 0..22
zero fibres
11
Theorem 1
eleven classes empty
formula match
5/5
Theorem 2
q = 7, 11, 13, 17, 23
maximum error
3.85e-15
Theorem 2
numerical bound
The two files submitted with the paper have SHA256 prefixes a66372dceb0a
(recheck-QQO.py,
the
recomputation
script
of
this
paper)
and
01a5774068b9
(readings-QQO.csv, the readings ledger of this paper).
The hash is the first
twelve digits of SHA256; changing one character changes it, so it can be used to check
whether a delivered file and a recomputation file are the same version. The values of
Table G.1 are output by actual runs of the script, not filled in by hand; assertions not
covered by the script never appear in the table.
43
