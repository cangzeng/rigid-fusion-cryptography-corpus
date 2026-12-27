Rigid Fusion Cryptography M - Defect Spectra,
Orthogonal Fibres, Dickson Images and Orbit Queries
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 27, 2026
Abstract
This paper is a synthesis of the Rigid Fusion Cryptography series A through
L. It organizes the results of the series into five main theorems and fifteen num-
bered theorems with explicit dependencies, and separates four strengths of mathe-
matical statement: structural theorems for arbitrary parameters, exact thresholds
over fixed finite fields, complete classifications in bounded rank, and qualitative or
quantitative lower bounds within a stated model. The first main theorem gives the
defect-spectrum description of orthogonal fibres, including the block decomposition
of the diagonal defect, the signed amplitude vector, and the criterion for injectiv-
ity of a diagonal observation. The second treats orthogonal fibres over arbitrary
omitted sets and records the sharp thresholds obtained for one through five omit-
ted coordinates. The third consolidates the Burau image classification: for r =
ordp(−t) ≥7 the projective image is PSL2 or PGL2 according to a quadratic char-
acter, with closed-form orders and scalar kernels, together with the six small-order
exceptions. The fourth unifies the rank-six classification: 1,230 labeled tables, 20
isomorphism classes, six automorphism group types, the tensor-product boundary,
fusion subrings, and Z2 gradings. The fifth states orbit-query bounds and lower
bounds within the candidate testing and recommendation-query models, together
with the limitations imposed by single-label invariant predicates. A coverage ta-
ble maps every A-to-L result to its precise location in the present framework, and
a dependency table records which statements are proved, measured, or proposed.
The paper closes with an explicit list of statements that remain outside the present
scope.
Keywords: symmetric orthogonal matrix; defect spectrum; orthogonal fiber; Burau
representation; Dickson classification; fusion table; orbit−query; limited observation
1
1
Unified object, main theorem and covering picture
1.1
Why five main theorems are needed instead of one
Observing chapters A to L, we can find that the ”non-trivial” in the series appears
at four different intensities.
The first category is the structural theorem of arbitrary
parameters, such as the general rank count of Ωn(q), the Burau image classification of
any t ∈Fp×, the rigidity of SU(2)k for any odd number k; the second category is the
exact threshold of fixed finite fields, such as missing m when p = 5 The minimum number
of general functions of coordinates, the three-line threshold of p = 7, and the two-line
witness when p is 11 to 97; the third category is a complete classification of fixed finite
ranks, such as legal fusion table counting of ranks two to six, automorphic distribution,
subring lattice and Z2 classification; the fourth category is qualitative and quantitative
lower bounds within the model, such as NP and #P of weighted traces Difficulty, classical
−quantum separation under candidate test models, proposed −query coverage bounds
with single-label invariant predicate triviality. Forcing four types of conclusions with
different strengths into a ”grand unified formula” will either only be written as a tautology
at the set level, or the mechanism on which each type of conclusion is based will be lost.
Therefore, this article adopts the hierarchical unification of five main theorems rather
than a formal slogan. The first main theorem is responsible for ”observation and dis-
tance”, unifying the matrix coordinate problem into a defect cluster and a transversal
problem of linear mapping; the second main theorem is responsible for ”fiber counting”,
unifying the distribution of orthogonal matrices into orthogonal decomposition and stable
suborbital counting; the third main theorem is responsible for ”group image structure”,
unifying the three-strand braid representation into a two-dimensional projective linear
group The subgroup classification of The five main theorems cover all structural theo-
rems of arbitrary parameters in the series; the finite enumeration readings are unified in
Theorem 6.3, and are located item by item by Covering Theorem 8.1.
Defect
spectrum
∆K, ΛK(W)
Orthogonal
fibres
Burau
images
Rank-six
tables
Five main theorems
Main Theorem 1
Main Theorem 2
Main Theorem 3
Main Theorem 4
Main Theorem 5
Figure M.1. The synthesis architecture: orthogonal fibres, Burau images, and rank-six fusion
tables are read through a common defect spectrum and projected onto five main theorems.
2
1.2
Fifteen numbered theorems and evidence status
Table 1.1 lists the subject, status and parent main theorem of the fifteen numbered
theorems in the full text. Proved in the status bar means that the handwritten proof
covers all the parameters mentioned; Measured means the readings given by limited
complete enumeration or item-by-item verification; Proved plus Measured means that the
same theorem contains both general criteria and limited witnesses. The two are marked
in sections in the text and do not impersonate each other. The five main theorems are
Theorem 3.2, Theorem 4.1, Theorem 5.1, Theorem 6.1 and Theorem 7.1; Theorem 8.1
connects the conclusions of the series A to L to these five main theorems one by one.
Table 1.1. Fifteen numbered theorems, states and parent main theorems
No.
Topic
Status
parent or location
Theorem 3.1
Fixed block decomposition of off-diagonal layers
Proved
Decomposition Lemma
of the First Principal
Theorem
Theorem 3.2
Defect Spectrum−Projection Dual Main Theorem
Proved
Main Theorem 1
Theorem 3.3
Dimension barriers and projective union upper bounds
Proved
The dual boundary of the
main theorem 1
Theorem 3.4
Mixed Observations and Missing Threshold Inference
Proved and
Measured
Main Theorem 1,
Theorem 3.3
Theorem 3.5
Scalar distance and diagonal distance corollary
Proved
Main Theorem 1
Theorem 4.1
Orthogonal Fiber Decomposition and Counting Theorem
Proved
Main Theorem 2
Theorem 4.2
The first row of thirds and trace distribution
Proved
Cross section of the main
theorem 2
Theorem 4.3
Fourier−convolution identity of weighted trace
Proved
Fourier cross section of
the main theorem 2
Theorem 5.1
Burau −Dickson Master Theorem of Classification
Proved
Main theorem three
Theorem 5.2
Small order exception r ≤6
Proved
Boundary table of main
theorem 3
Theorem 6.1
Fusion table orbit−coordinate−query main theorem
Proved
Main theorem four
Theorem 6.2
Query lower bounds, quantum separation and single-label invariant
predicate triviality
Proved
Decision tree cross section
of main theorem 4
Theorem 6.3
Low rank and rank six finite spectra
Measured
Finite reading of main
theorem 4
Theorem 7.1
Master theorem of computational phase transitions and graph isomorphism
embedding for finite observations
Proved
Main theorem five
Theorem 8.1
Series covering theorem
Proved
Substitution table for the
five main theorems
1.3
Coverage picture of series A to L
Table 1.2 first gives the compressed version of the coverage picture; see Theorem 8.1
and Table 8.1 for item-by-item positioning and parameter values. The coverage relation-
ship is not to ”cite a series of conclusions as a black box”, but to write each conclusion
as a parameter, section or subgroup special case in the main theorem: the completion
search and single-label invariant predicate triviality in A enter the main theorem five
and theorem 6.2, and the rank two and rank three classification enter theorem 6.3; the
second-order matrix counting, first row completion and modular data verification in B en-
ter theorem 4.1, 4.2 and finite fusion table framework; C’s B3 quotient, Garside structure
and t = 2 image order enter the main theorem three and proposition 5.1; D’s coordinate
definite set and n = 2, 3 fibers enter theorem 3.1, 3.4, 4.1, 4.2; E The free coordinates,
rank-four classifications and definite sets of the chapter enter the main theorem four and
theorem 6.3; the general rank count, first row, trace distribution, t = 2 image and rank
five census of the F and G chapters enter the main theorem two, three and theorem
6.3; the weighted trace difficulty, unit root algorithm, graph isomorphism embedding and
three-category query lower bound of the H chapter enter the main theorem five, theorem
4.3 and 6.2; The mixed observations, parameter Burau, fusion table threshold, rank six
3
classification, block spectrum, distance and threshold census of I, J, K, L are entered
into the main theorem one, three, four and theorem 6.3.
Table 1.2. Unified attribution of core results from A to L
The following is a one-by-one comparison: ”Series titles, core structural results, and
unified attribution.”
A; completion judgment −search self-reduction; finite rigid search bound; single-label
invariant predicate trivial; rank two and three classification; Theorem 7.1; Theorem 6.2;
Theorem 6.3
B; Ω2 counting and first line completion; Fibonacci and Ising modular data verification;
Verlinde reconstruction; Theorem 4.1, 4.2; Finite table section of Theorem 6.1
C; Garside structure and central quotient of B3; Burau image order of t = 2; Propo-
sition 5.1; Theorem 5.1, 5.2
D; Ω2, Ω3 counting; coordinate definite set; first row fiber and trace distribution;
Theorem 3.1, 3.4; Theorem 4.1, 4.2
E; Free coordinate C(r + 1, 3); Rank two to four classification; Rank four definite set;
Theorem 6.1, 6.3
F; general rank counting; first row third rule; fixed space and trace distribution; t = 2
image order; Theorem 4.1, 4.2; Theorem 5.1, 5.2
G; general rank counting; first row; t = 2 image; rank five enumeration; Theorem 4.1,
4.2; Theorem 5.1, 5.2; Theorem 6.3
H; weighted traces NP and #P; unit root formula; graph isomorphic embedding; query,
quantum and suggestion bounds; Theorem 7.1; Theorem 4.3; Theorem 6.2
I; mixed observations; parameter Burau; SU(2) odd rigidity; rank four and five thresh-
olds; Theorems 3.4, 5.1, 6.3
J; Amplitude decomposition; Any omission criterion; Three-coordinate classification;
Distance boundary; SU(2) full parameters; Theorem 3.1, 3.2, 3.4, 3.5; Theorem 6.3
K; four-coordinate threshold; distance; rank six complete enumeration and invariants;
Theorem 3.4, 3.5; Theorem 6.3
L; Main block spectrum theorem; Modulo five, seven and 11 to 97 thresholds; Distance;
Rank six invariant; Theorem 3.2 −3.5; Theorem 6.3
1.4
Evidence classification and usage boundaries
The proof of the full text is divided into three levels. The first level is handwritten
proofs of finite field linear algebra and finite group theory, covering the main theorem
1, 2, 3, 4, 5 and all arbitrary parameter inferences; the second level is finite complete
enumeration, covering the impossibility of modulo seven and two lines, the twenty-one
two-line witnesses from 11 to 97, the classification and query depth of fusion tables of
ranks four to six; the third level is the complex calculation of orthogonal matrices and
small primes in the standard library attached to the manuscript. Review and hash regis-
tration of limited readings such as Burau, modulo five thresholds, witness and diagonal
4
thresholds. The first layer does not rely on solvers, the second layer gives the complete
candidate space and witnesses, and the third layer lists limited readings and hashes.
Any ”zero mismatch in a small range” will not be written as ”all parameters have been
proven”; any ”handwritten general proof” will not be written as ”all parameters have
been machine checked”.
Three boundaries need to be fixed at the beginning. First, all block decomposition
and defect spectrum conclusions are only true for odd prime numbers p, p = 2 The
factor 2 in the time difference vector is irreversible, and the block structure must be
established separately. Second, the Burau image classification only deals with the image
of the reduced representation of the three-strand braid in the finite field, and does not
involve the fidelity of the high number of strands Burau representation on the integer
ring, nor does it write the group image structure into the cryptographic difficulty of the
standard model. Third, the fusion table only processes legal tables that satisfy the four
axioms of commutation, multiplicity freedom, self-duality, and integer combination. It
does not count candidate tables that only satisfy some of the axioms, nor does it check
the category realizability of the F−symbol. All conclusions in the following sections are
subject to the respective stated premises.
2
Unify objects and symbols
This section fixes three types of objects and a set of unified notations used throughout
the text. The three types of objects are symmetric orthogonal matrices on odd prime
fields, three-braid reduced Burau images on finite fields, and finite-rank commutative
self-dual fusion tables that satisfy four axioms. The purpose of the unifying notation is
to allow the same symbol to maintain the same meaning in the five main theorems and
avoid the common confusion of ”the same letter representing different objects in different
chapters”.
2.1
Symmetric orthogonal matrix and observation mapping
Let q be an odd prime power, Fq be a finite field of q elements, Fq× = Fq remove
the zero element. Let Ωn(q) be the set of all n × n matrices S that satisfy ST = S and
S2 = In. The upper triangular coordinate set of the matrix is recorded as En, and its
base is n(n + 1)/ 2; the non-diagonal coordinate set is recorded as On, and the diagonal
coordinate set is recorded as Dn. When exposing the coordinate subset T ⊆En, let S|T
be the coordinate limit of S on T. Let W ∈Fℓ×n
q
be the ℓ×n weight matrix, whose tth row
is wt, and define the diagonal linear observation LW(S) = (Lw1(S), . . . , Lw(ℓ)(S)), where
Lw(S) = Pn
i=1 wi Sii. If T contains all off-diagonal coordinates and misses the diagonal
set K ⊆{1, . . . , n}, then the observation map ΦW(S) = (S|On, LW(S)) is defined; when
ℓ= 1 a single functional Φw is returned. If ΦW is injective on Ωn(q), then W is called a
definite weight matrix on K.
When T also misses some off-diagonal coordinates, the coordinate projection of the ma-
trix in Ωn(q) cannot be injective; this is generally proved by Theorem 3.4 (i). Therefore,
5
when studying diagonal omissions, it is always assumed that all off-diagonal coordinates
have been disclosed, and all ambiguities in observations only come from the omitted
diagonal coordinates. For a fixed off-diagonal layer, the component structure in which
the diagonal vectors of the two matrices flip each other is accurately characterized by
Theorem 3.1.
2.2
Three-strand braid and reduced Burau representation
Let B3 = ⟨σ1, σ2 | σ1σ2σ1 = σ2σ1σ2⟩be a three-strand braid group, with the central
element z = (σ1σ2)3. Let p be an odd prime number, t ∈Fp×. The reduced Burau
representation of the three-strand braid is to send two Artin generators to
A(t) = [[−t, 1], [0, 1]], B(t) = [[1, 0], [t, −t]] ∈GL2(Fp).
Note Gt = ⟨A(t), B(t)⟩≤GL2(Fp), π : GL2(Fp) →PGL2(Fp) For the projective
quotient mapping, Pt = π(Gt).
Let r = ordp(−t) be the multiplicative order of −t
in Fp×, D = ⟨−t⟩≤Fp×. Let χp be the quadratic feature on Fp. If r ≥7, this paper
completely classifies the structures of Pt and Gt into two quantities r and χp(−t); if r ≤6,
then the six-line table of Theorem 5.2 is given by category. Proposition 5.1 summarizes
the Garside normal form of B3, the pure braid group P3 and the central quotient at the
same time. These facts are the basis of the group theory of the series C and are also the
defining premise of the main theorem three.
2.3
Legal fusion table, free coordinates and orbit
Suppose r ≥1, the label set I = {0, 1, . . . , r −1}, and 0 is a unitary element. The
legal fusion table of rank r is a function N : I × I × I →{0, 1}, which satisfies four
axioms: unitary axiom N k
0j = 1 if and only if j = k; commutative axiom N k
ij = N k
ji;
self-dual axiom N k
ij = N j
ik = N i
jk; Integer combination axiom P
l N l
ij N m
lk = P
l N m
il N l
jk,
where summation and equality are performed in integers. Commutation and self-duality
make N k
ij completely symmetrical on three indicators, and the unitary axiom fixes any
coordinate containing 0, so the free coordinate is exactly the ternary multiset {i, j, k}
satisfying 1 ≤i ≤j ≤k ≤r −1, and its number is C(r + 1, 3). Therefore, the total
number of candidate lists is 2C(r+1,3), and the legal list is the subset that passes the four
axioms. Let Lr be the set of legal label tables of rank r.
The unitary-preserving permutation group Gr = Sr−1 acts on Lr via (σN)k
ij = N σ(k)
σ(i)σ(j),
where σ(0) = 0. Two tables are isomorphic if and only if they are in the same orbit. Note
Aut(N) = {σ ∈Gr : σN = N}. According to the orbital −stabilizer formula, the orbital
size is equal to |Gr|/ | Aut(N)| = (r −1)!/ | Aut(N)|. If | Aut(N)| = 1, then N is called a
rigid table. For N ∈Lr, if the coordinate subset Σ makes the restriction map N ′ 7→N ′|Σ
injective on Lr, then Σ is called a label-determined set; if it only requires the separation
of different orbits, it is called an orbit-determined set. Let τr be the minimum size of
the label determination set. The total weight of the fusion table W(N) = P
i,j,k N k
ij is
another global coordinate. After merging W and Σ, the W−determination set can be
defined.
6
2.4
Defect clusters, defect spectra and unified parameters
In the following, all observation problems on the matrix side are compressed into a
finite set. Suppose p is an odd prime number, n ≥2, K ⊆{1, . . . , n} is non-empty,
V = FK
p , and its standard basis is e1, . . ., en (only the index in K is retained). Define
three basic vector families: the amplitude vector of the single-point block {i} is ei; the
amplitude vector of the parameter c ∈Cp of the two-point block {i, j} is c(ei −ej);
the equal-part bipartite block U ∪V (|U| = |V | = d ≥2), the cross block B satisfies
BBT = BTB = (1 −c2)Id. When d is an odd number, take the determinant to get
(1 −c2)d = (det B)2, so it must be c ∈Cp and B = sO; when d is an even number, c can
be arbitrary Fp ×\{±1}, where 1−c2 is non-square in d = 2 is implemented explicitly by
B = [[x, y], [−y, x]] (x2 + y2 = 1 −c2), and non-square blocks of higher even d are equal
to the same parameter d = 2 on the defect vector The union of blocks; the degenerate
block of c = ±1 belongs to the single-point family. Its amplitude vector is c(1U −1V ),
where 1U is the eigenvector of U. Here Cp = {c ∈Fp× : 1 −c2 is non-zero square }. An
admissible block family is a non-empty set of disjoint admissible blocks. For the block
family F and the symbol εC ∈{±1}, let
δ(F, ε) = P
C∈F εC α(C) ∈V .
Define the defect cluster ∆K = {δ(F, ε) : F of K as the non-empty admissible block
family in K, and ε as the symbol }. Since the block supports are pairwise disjoint and
each block vector is non-zero, ∆K does not contain a zero vector. For W ∈Fℓ×n
p
, limiting
W to the coordinates of K is still recorded as W : V →Fℓ
p. Define defect spectrum
ΛK(W) = minδ∈∆K wt(Wδ),
where wt is the number of non-zero coordinates of the ℓ-dimensional vector. If some
δ in ∆K makes Wδ = 0, then ΛK(W) = 0; otherwise ΛK(W) ≥1. Equations (2.1) and
(2.2) are all the inputs of the main theorem one. All subsequent threshold and distance
conclusions are just different values of ∆K and W.
2.5
Evidence labeling and notation conventions
The following labels are used uniformly throughout the text: Proved means a hand-
written proof starting from a definition; Measured means a complete enumeration or
item-by-item verification on a limited candidate space; Proved plus Measured means
that the same theorem contains general criteria and limited witnesses, marked in sec-
tions; Proposed only lists open issues that are not yet closed in Section 9. See appendix
A for all limited read filenames with SHA −256. To save symbols, uT represents the
transpose of u, diag(a1, . . . , an) represents a diagonal matrix, F(q, m, δ) and Nr(q, m, δ)
are only used in Section 4, and their definitions are given in Section 4.1.
7
3
Main Theorem 1: Defect Spectrum, Dual Obstacles and Ob-
servation Section
This chapter unifies the coordinate observation of symmetric orthogonal matrices into
a non-zero linear mapping problem on finite defect clusters. Section 3.1 first proves the
block decomposition of diagonal completion when the non-diagonal layer is fixed, and
deals with an easily overlooked degenerate branch: when the two-denominator block
parameter c satisfies c2 = 1, the non-diagonal block can be an isotropic matrix of non-full
rank, and the two parts can also be unequal in size; but the flip difference vector of
this degenerate branch is exactly the signed sum of several single-point blocks, so it will
not exceed the defect cluster. Section 3.2 states and proves the first principal theorem,
Section 3.3 proves two dual boundaries, and Sections 3.4 and 3.5 give a series of inferences
about mixed observations, missing thresholds and two types of distances respectively.
Orthogonal
fibres
Burau
images
Rank-six
tables
Defect
spectrum
Dickson
classification
Fusion-ring
invariants
Theorems
1–3
Theorems
4–6
Theorems
7–15
Figure M.2. Coverage of the A-to-L series by the three structural layers and the corresponding
theorem blocks.
3.1
Exact block decomposition of fixed off-diagonal layers
Let q be an odd prime power, n ≥2, S ∈Ωn(q). Write S = D + A, where D =
diag(x1, . . . , xn) is the diagonal part and A = (aij) is the symmetric zero diagonal part.
From S2 = In, we get D2 + DA + AD + A2 = In. Take the diagonal position to get
x2
i + P
j̸=i a2
ij = 1, i = 1, . . ., n, (3.1)
Taking the off-diagonal position (i, j) we get
aij(xi + xj) + (A2)ij = 0, i̸ = j. (3.2)
Let GA be a simple undirected graph with {1, . . . , n} as the vertex and aij̸ = 0 as the
edge ij. Equation (3.1) shows that x2
i = c2
i = 1 −P
j̸=i a2
ij; Equation (3.2) shows that
xi + xj on each edge ij is uniquely determined by A as bij = −(A2)ij/ aij, there must be
(A2)ij = 0 on each non-edge ij and this condition is independent of x. This results in the
following block decomposition.
Theorem 3.1 (Block decomposition of fixed off-diagonal layers, Proved) Let q
be an odd prime power, n ≥2, A be a symmetric zero-diagonal matrix, and there exists
a diagonal vector x such that D + A ∈Ωn(q). Then all diagonal completions of fixed A
8
are exactly 2a(A), where a(A) is the number of ambiguous connected components in GA.
Each ambiguous component is either an isolated vertex, or a bipartite graph component
C = U ∪V (c ∈Fq×) whose diagonal datum takes c on U and −c on V . Let B = (auv) be
the non-diagonal block on U × V , t = 1 −c2. Then B satisfies BBT = tIU, BTB = tIV .
If t̸ = 0, then |U| = |V | = d, and det B2 = td: When d is an odd number (including
d = 1), t must be square, B = sO; when d is an even number, t can be non-square, and
in this case, B is a multiplier t The similarity matrix cannot be written as Fq internal
scalar multiplied by an orthogonal matrix. If t = 0, then c = ±1, B can be a non-zero
isotropic matrix, the two parts can be unequal in size, and the flip difference vector is
equal to the signed sum of the single-point family on C. Diagonal vectors are unique on
non-ambiguous components.
[Proved]
BBT = s2IU, BTB = s2IV . (3.3)
If t̸ = 0, then B has full rank, so |U| = |V | = d and BBT = BTB = tId. When t is
square, write t = s2, O = s−1B satisfies OOT = OTO = Id, that is, B = sO; when t is
non-square, d must be an even number, B is a multiplier t The similarity matrix cannot
be written as Fq When the internal scalar is multiplied by the orthogonal matrix, d = 2,
take B = [[x, y], [−y, x]] (x2 + y2 = t) to give an explicitly connected block, d > 2’s
same-parameter block is equal to the union of d = 2 blocks on the defect vector. If
t = 0, then c = ±1, the two parts of B can be of different sizes, and the difference vector
obtained by flipping C at this time is a signed single-point block vector on C. Diagonal
vectors are unique on non-ambiguous components.
What the label preserves. The existence of the object under given assumptions; exis-
tence itself does not include constructability and uniqueness How it is misread. Read as
explicitly constructible, computable, or unique.
Proof. Let x and x′ be two feasible diagonal vectors fixing A, δ = x −x′. From equation
(3.1), we get (xi−x′i)(xi+x′i) = 0; from the equation (3.2) on the side, we get δi+δj = 0.
Therefore, on each connected component of GA, δ satisfies the homogeneous equation: if
the component contains an odd cycle, alternating subtraction along the odd cycle yields
2δi = 0. Because q is an odd number, δ is always zero, and the component is unique.
If the components do not contain odd cycles and are not isolated vertices, then it is a
bipartite graph. Let the bipartite be U, V , and the connectivity forces δ to be equal
to the same value t on U and equal to −t on V . If t = 0, the component is unique; if
t̸ = 0, then x′i = −xi, x′j = −xj on each edge ij, and the edge equation xi + xj = bij and
−(xi + xj) = bij are established at the same time, so 2bij = 0, that is, bij = 0, xi = −xj
are true for each edge. The connectivity then makes x take the same value c on U and
−c on V ; from t = 2c̸ = 0 we get c̸ = 0. Conversely, replacing c on this component with
−c still satisfies all diagonal equations and side equations, so exactly two complements
are given; the sign selections between different ambiguous components are independent
of each other. The total number of completions is therefore 2a(A).
Now let C = U ∪V be a non-trivial ambiguous component, that is |C| ≥2. From x is c
on U and −c on V , we get 1 −c2 = t. For u̸ = u′ ∈U, u, u′ is a non-edge, so (A2)u,u′ = 0;
9
and (A2)u,u′ = P
v∈V auv au′v, so B The two rows of are orthogonal with respect to the
standard inner product and the square norm of each row is t.
So BBT = tIU, and
similarly BTB = tIV . If t̸ = 0, then B has full rank, so the number of rows of B is equal
to the number of columns, denoted as d = |U| = |V |, BBT = BTB = tId. Taking the
determinant, we get td = (det B)2; if t is a square, write t = s2, then O = s−1B satisfies
OOT = OTO = Id, that is, B = sO; if t is non-square, then d must be an even number, B
is the similarity matrix of the multiplier t, and cannot be written as Fq When the internal
scalar is multiplied by an orthogonal matrix, d = 2 B = [[x, y], [−y, x]](x2 +y2 = t) gives
four connected blocks whose elements are all non-zero. If t = 0, then c2 = 1, c = ±1;
Equation (3.3) only gives BBT = BTB = 0, and does not force |U| = |V | or B to be
full rank. At this time, flip C so that the diagonal on U changes from c to −c, and the
diagonal on V changes from −c to c. The difference vector is 2c on U and −2c on V ;
because c = ±1 and p is an odd number, this difference vector is equal to The signed
single-point block vectors on C only differ by a non-zero multiple, so no new zeroing
conditions are generated. Certification completed.
There are two types of nondegenerate branches of Theorem 3.1, which must be preserved
simultaneously. The first type s = 0 (c = ±1) is a degenerate branch: B can be non-
zero and the two parts can be unequal in size, but the flipping difference vector has been
represented by the signed sum of a single-point block and no new defect vector is generated.
The second category is the branch where s2 is non-square and d is even: at this time B
is not Fq an internal scalar multiplied by an orthogonal matrix, d = 2 already has an
explicit four-point block [[cI2, B], [BT, −cI2]], B = [[x, y], [−y, x]], x2 + y2 = 1 −c2.
The block with the same parameter of a higher even number d is equal to the union of
d = 2 blocks on the amplitude vector, so the defect cluster only needs to explicitly list
the single-point block, the two-point block and the four-point isopart block (d = 2); the
isopart block with an odd number of d (including d = 1) is still given by c ∈Cp and the
orthogonal matrix B = sO. Next, non-degenerate basic blocks and single-point blocks are
merged into a unified allowable block table.
Table 3.1. Admissible blocks, parameter ranges and amplitude vectors
block type
support
parameters
amplitude vector
single point block
{i}
Symbol ε = ±1
ε ei
two point block
{i, j}
c ∈Cp
ε c(ei −ej)
Equal parts
divided into two
blocks
U ∪V , U, V
are all d ≥2
d Odd: c ∈Cp; d Even: c ∈Fp × \{±1} (non-square calculation is based on
d = 2 basic blocks)
ε c(1U −1V )
No merger
several
disjoint blocks
Parameters of each block are independent
Signed sum of
amplitudes of each
block
degenerate
bipartite
U ∪V , the size
can vary
c = ±1
Signed sum classified
into single-point
blocks
3.2
First principal theorem: Projection duality of defect spectrum−
Use the notation from Section 2.4. For W ∈Fℓ×n
p
, the observation map ΦW is injective
on Ωn(p) if and only if there is no case where any two different matrices are distinguished
neither by the public off-diagonal coordinates nor by the diagonal readings of W. By
Theorem 3.1, this is equivalent to W being non-zero on all defect vectors. The following
10
main theorem writes this fact in spectral form and dual form.
Theorem 3.2 (Main Theorem 1:
Projection duality of defect spectrum −,
Proved) Let p be an odd prime number, n ≥2, K ⊆{1, . . . , n} non-empty, W ∈Fℓ×n
p
.
Let ΦW be the observation map that exposes all off-diagonal coordinates and exposes ℓ
diagonal linear functionals. Then the following four are equivalent:
[Proved]
(i)ΦW is injective on Ωn(p);
(ii) For every δ ∈∆K there is Wδ̸ = 0;
(iii) ΛK(W) > 0, where ΛK(W) = minδ∈∆Kwt(Wδ);
(iv) ker W ∩∆K = empty set, where ker W ≤FK
p is the null space of W on the missing
coordinates.
Furthermore, when the above conditions hold, only the full-fiber minimum Hamming
distance of the scalar channel satisfies
dscalar(W) = ΛK(W). (3.4)
Define the minimum number of functional functions mp(K) = min{ℓ≥1 : exists
W ∈Fℓ×n
p
such that ΛK(W) > 0}. but
mp(K) = min{codimH : H ≤FK
p , H ∩∆K =empty set}. (3.5)
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. First, equivalence.
If ΦW(S) = ΦW(S′), then S and S′ share all off-diagonal
coordinates. According to Theorem 3.1, S′ is obtained by simultaneously flipping the
diagonal signs of S on several ambiguous components; the ambiguous components not
within K will change a certain disclosed diagonal coordinate, so the flipped components
all fall within K and belong to non-degenerate blocks or single-point blocks. Combining
the symbols on these blocks with the corner parameters, the difference vector is 2δ, where
δ ∈∆K; then the diagonal reading difference of W is 2Wδ. Since p is an odd number
and 2 is invertible, ΦW is injective if and only if Wδ̸ = 0 holds for all δ ∈∆K. This also
gives that (i) is equivalent to (ii); ΛK(W) > 0 and Wδ̸ = 0 are directly equivalent to all
δ; ker W ∩∆K = The empty set just writes Wδ̸ = 0 as δ /∈ker W, so (ii) to (iv) are
equivalent.
Prove the distance formula again.
Any two different matrices S, S′ share all non-
diagonal coordinates, and their diagonal difference is 2δ, δ ∈∆K. The difference vector of
only scalar channel readings is LW(S)−LW(S′) = 2Wδ; 2 is a reversible scalar, which does
not change the number of non-zero coordinates, so the Hamming weight of the difference
in scalar readings of the two matrices is equal to wt(Wδ). Taking the minimum value of all
unordered pairs of different matrices, δ traverses ∆K, so dscalar(W) = minδ∈∆Kwt(Wδ) =
ΛK(W). If ΦW is not injective, then there exists δ such that Wδ = 0, and both sides are
11
0. Certification completed.
Finally prove the dual formula. For any surjection W : FK
p →Fℓ
p, the codimension of
H = ker W is ℓ, and ΛK(W) > 0 if and only if H ∩∆K = is the empty set. Then any
feasible W gives a subspace H of codimensionality ℓand ∆K does not intersect. In turn,
given that the subspace H of codimension ℓdoes not intersect with ∆K, select the linear
isomorphism FK
p / H ∼= Fℓ
p and let W be its composition, then ker W = H, and Wδ̸ = 0
It holds for all δ ∈∆K, so ΛK(W) > 0. Take off the exact bounds on both sides to get
equation (3.5). Certification completed.
The function of the main theorem 1 is to put three seemingly different types of quan-
tities into the same equation system: observation injectivity corresponds to ΛK > 0, only
scalar channel distance corresponds to the value of ΛK, and the minimum number of
functional functions corresponds to the minimum subspace codimension to avoid ∆K. As
long as the geometry of ∆K is known again, the threshold, distance and counterexample
all become readings of the same defect cluster.
3.3
Two dual boundaries of defect clusters
The dual formula (3.5) turns finding the minimum number of functional functions into
finding the minimum subspace codimension to avoid defect clusters. This section gives
two boundaries that hold for any ∆K: one from the linear subspace contained in ∆K,
which gives a lower bound; one from the projected size of ∆K, which gives an upper
bound. The two boundaries bring the linear threshold of p = 3 and the general counting
barrier into the same framework respectively.
Theorem 3.3 (Dimension barrier and projective union upper bound, Proved)
Let p be an odd prime number, K ⊆{1, . . . , n} non-empty, V = FK
p . Let P(∆K) =
{⟨δ⟩: δ ∈∆K} be the set of projective straight lines formed by vectors in ∆K in V ,
N = |P(∆K)|. but:
[Proved]
(i) If there is a d-dimensional linear subspace U ≤V such that U is included in ∆K
after removing the zero element, then mp(K) ≥d;
(ii) There is always mp(K) ≤⌈logp(N + 1)⌉.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. (i) Let H ≤V and H ∩∆K =the empty set. If codim H < d, then dim(H ∩U) ≥
dim H + dim U −dim V = d −codim H > 0, so H ∩U contains the non-zero vector u.
By removing the zero element from U and including it in ∆K, we get u ∈∆K, which is
inconsistent with the empty set of H ∩∆K =. So any H that avoids ∆K has co-dimension
at least d, and from equation (3.5) we get mp(K) ≥d.
(ii) Take ℓ= ⌈logp(N + 1)⌉, then pℓ> N. Consider a uniformly random linear map
12
W : V →Fℓ
p. For each projective line L ∈P(∆K), the probability that W maps L to
zero is p−ℓ, because the probability that ℓrow vectors simultaneously take zero on L is
p−ℓ. From the union boundary,
Pr[ exists L ∈P(∆K) such that W(L) = 0] ≤N p−ℓ< 1. (3.6)
Therefore, there exists W such that all W(L) are non-zero, that is, Wδ̸ = 0 is true for
all δ ∈∆K, so ΛK(W) > 0, mp(K) ≤ℓ. Certification completed.
When p = 3, C3 is empty, and the allowable blocks are only single-point blocks, and
each non-zero element in F3 is ±1, so ∆K = F K
3 removes the zero element. Taking U = V
we get m3(K) ≥|K|, taking the coordinate projection W = I|K| we get m3(K) ≤|K|,
so m3(K) = |K|. This conclusion elevates modular three’s ”at least one independent
scalar for each missing coordinate” from a block enumeration to a direct corollary of the
dimensionality barrier.
The projective upper bound (ii) is usually not tight for general p. Taking p = 5 as an
example, ∆K in addition to the single-point family {0, ±1}K removes the zero element,
also contains four-point block vectors of d = 2 and c = 2, 3 (for example, c = 2 takes
2, 2, −2, −2 on the four-point support), so the number of projective straight lines is
strictly greater than (3m −1)/ 2, the following rough upper bound only counts single-
point families and cannot be used for the precise threshold of p = 5. The exact value of
p = 5 is shown in Theorem 3.4 and Appendix G.1: m ≤7 is 1, 1, 2, 2, 3, 3, 4, m = 8
satisfies 4 ≤m5(K) ≤5, and the exact value is undetermined. The upper bound gives a
sublinear bound m5(m) = O(m) that is consistent for any m, independent of the specific
block classification.
3.4
Mixed observations, missing thresholds and mode five phase transitions
Next, the main theorem 1 and theorem 3.3 are substituted into the specific parameters
of the series A to L, and the mixed observation criteria, four-coordinate and three-
coordinate thresholds, modulo five accurate tables, modulo seven and limited readings
from 11 to 97 are obtained. All these conclusions share the same input ∆K; the only
differences lie in the size of K, the remainder class of p, and whether finite witnesses are
used.
Theorem 3.4 (Mixed Observations and Missing Threshold Inference, Proved
and Measured) Let p be an odd prime number, n ≥2, K ⊆{1, . . . , n} be the missing
diagonal set.
[Proved]
(i) If the public coordinate set T misses any off-diagonal coordinate (i, j), then no
matter how many rows W takes, ΦW is not injective on Ωn(p).
(ii) If all off-diagonal coordinates are public and |K| = 1, then Φw is injective if and
only if wi̸ = 0; if |K| = 2, then Φw is injective if and only if w1, w2̸ = 0 and w1̸ = ±w2.
(iii) If all off-diagonal coordinates are public and |K| = 3, write w = (w1, w2, w3). Then
Φw is injective if and only if it simultaneously satisfies: eight signed sums ε1w1+ε2w2+ε3w3
are pairwise different; for any pairwise different i,j,k and any c ∈Cp, we have c(wi−wj)̸ =
13
±wk. When p = 13, the eight signed sums of K = {1, 2, 3} and w = (1, 4, 6) are different
in pairs, but the two matrices S and S′ share all non-diagonal coordinates and weighted
traces, so a single functional is not injective.
(iv) The minimum number of functional functions satisfies the following exact values
and finite readings: m3(K) = |K| when p = 3; mp(K) = 2 when p ≥5 and |K| = 4;
m5(K) when p = 5 and m = 1 to 7, in turn: 1, 1, 2, 2, 3, 3, 4, when m = 8 4 ≤m5(K) ≤5
(the explicit five-row matrix gives an upper bound of 5, whether four rows is feasible is
undecided); when p = 7 and |K| = 5 or 6 m7(K) = 3; when 11 ≤p ≤97 There is a
complete classification when mp(K) = 2 (|K| = 5); |K| = 3: p = 3 is 3, p = 5, 7 or p ≡1
mod 4 is 2, p ≡3 mod 4 and p ≥11 is 1.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. (i) Let (i, j) be undisclosed off-diagonal coordinates. Take 2×2 block embedding:
take the identity matrix on the remaining coordinates, take Sij = 1, Sii = Sjj = 0 and
S′ij = −1, S′ii = S′jj = 0 on {i, j}.
Calculate directly that both 2 × 2 blocks are
symmetric and squared as I2; all their diagonal coordinates are exactly the same as the
rest of the non-diagonal coordinates, and only the (i, j)th coordinate differs in sign. So
the diagonal reading of any W is also the same, ΦW is not injective.
(ii) When |K| = 1, the only non-zero defect vector in K is ±ei, on which W is non-zero
if and only if wi̸ = 0. When |K| = 2 ∆K consists of ±e1, ±e2, ±(e1 −e2), ±(e1 −e2),
±(e1+e2) (two-point block parameter c̸ = 0 Only changing the non-zero multiple, the two-
point block does not exist when p = 5, but it does not affect this conclusion; p = 5 There
are also four-point blocks, and their amplitudes will only strengthen the constraints); w
is all non-zero on these vectors if and only if w1, w2̸ = 0 and w1̸ = ±w2.
(iii) According to the main theorem 1 and theorem 3.1, there are only two types of
inner block families in K: three single-point blocks; one two-point block plus remaining
single-point blocks. The first type requires eight signed and pairwise differences, which is
equivalent to non-vanishing linear combinations of all non-zero {0, ±1}. The second type
requires that c(wi −wj)̸ = ±wk holds for all c ∈Cp; wk̸ = 0 is already guaranteed by
the first type. The two sets of conditions combined are the expansion of main theorem
1 when |K| = 3.
The counterexamples are p = 13, w = (1, 4, 6).
Take b = 6 and
b2 = 36 ≡10 ≡−3 mod 13, let
S = [[2, 6, 0], [6, 11, 0], [0, 0, 1]], S′ = [[11, 6, 0], [6, 2, 0], [0, 0, 12]].
Both matrices are symmetric and squared I3, sharing off-diagonal coordinates S12 = 6,
S13 = S23 = 0; the diagonal coordinates are (2, 11, 1) and (11, 2, 12) respectively. The
weighted trace Lw(S) = 2 + 4 · 11 + 6 = 52 ≡0, Lw(S′) = 11 + 4 · 2 + 6 · 12 = 91 ≡0 mod
13, while the eight signed sums are {11, 9, 3, 12, 1, 10, 4, 2}, every pair is different. The
collision comes from the two-point block and the single-point block: taking c = 2 ∈C13,
then c(w1 −w2) = 2 · (−3) = 7 ≡−6 = −w3, violating the second set of conditions.
14
(iv) p = 3 From the dimensionality barrier of Theorem 3.3, we get m3(K) = |K|.
When |K| = 4 and p ≥5, the lower bound mp(K) ≥2 is impossible from a single
scalar on four missing coordinates. The proof is divided into three cases: p = 3 has been
processed separately, p = 5, 7, and 11 are sixteen quadruple symbols and mapped into p
remaining classes, 16 > p forces a collision; p ≡1 When mod 4, any ternary subset has
eliminated single scalar by three-coordinate classification; p ≡3 mod 4 and p ≥19, if the
sixteen quaternions are different from each other, then for the pairing {1, 2} and {3, 4},
the ratio (w1 −w2)/ (w3 −w4) does not belong When {±1}, it is covered by the quotient
set in Appendix D.1 Cp/ Cp = Fp× and taken as c1, c2 ∈Cp. Even if the amplitudes of
the two disjoint two-point blocks are equal or opposite, a collision will still occur; when
the ratio belongs to {±1}, the sixteen sums themselves collide. The product coverage
and quotient set coverage of Cp are proved using quadratic characteristic sum and Hasse
bound. See Appendix D.1 for details. Upper bound: p ≥5 and p̸ = 7 Take two rows of
W0, and the lines are (1, 2, 0, 0) and (0, 0, 1, 3); p = 7 Take two lines of W1, and the lines
are (4, 5, 0, 1) and (5, 5, 6, 2). The results of the family-by-family inspection of four single-
point blocks, two-point blocks plus two single-point blocks, double two-point blocks, and
four-vertex blocks, together with all their non-empty sub-families, are listed in Table D.1
and Table D.2 of Appendix D.2. They all passed, so mp(K) = 2. The exact value of
p = 5 is obtained by witnessing the counting lower bound 2m ≤5ℓand the coordinate
pair: the former gives ℓ≥⌈m log5 2⌉, and the latter groups m coordinates in twos, each
group uses one line (1, 2) to read out the four symbol combinations, and the remaining
single coordinates are read out in one line, giving ℓ≤⌈m/ 2⌉, when the two bounds
meet from m = 1 to 7, we get 1, 1, 2, 2, 3, 3, 4; when m = 8, the two bounds only give
4 ≤m5(K) ≤5 (the explicit five-row matrix gives an upper bound of 5, and the four-
point equal parts block makes the 4-row coordinate pair witness invalid (the feasibility
of 4 rows is undecided)), and the precise value has not yet been determined. p = 7 of
|K| = 5, 6 case: two lines cannot be given exhaustively by the line space. The weights
of two rows of any rank 2 are taken from their row spaces and converted into RREF, a
total of [5 choose 2]7 = 140050; when the rank is lower than 2, the image space is at most
7 elements, and the 32 signed sums of the five single-point blocks must be different in
pairs and must collide; there are a total of projective straight lines of ∆5 on F7 Article
411. Calculate the 3-dimensional kernel of the row space one by one and enumerate its 57
projective straight lines. All 140050 row spaces intersect with these 411 defective straight
lines, passing through 0, so |K| = 5 two rows are impossible; when |K| = 6 is limited to
any five-element subset, two rows are impossible. Three-row feasibility is checked block-
by-family by two explicit three-row matrices W5, W6 given in Appendix G.2. Twenty-one
primes of 11 ≤p ≤97: the lower bound 2 comes from the four-coordinate single-line
impossibility; the upper bound is given by the twenty-one 2 × 5 weight matrices one by
one through block family checking, and all 21 primes are covered.
The key points of the proof for the complete classification of three coordinates are
as follows. p = 3 by dimensionality barrier. p = 5, 7, ℓ= 1 because 8 signed sums
cannot fit into p elements; ℓ= 2 is given by ”read the third coordinate first, and then use
(1, 2, 0) to read the first two coordinates”. When p ≡1 mod 4, if the three signed and
two-by-two are different, the quadratic characteristic product corresponding to the three
15
edge amplitudes is always χ(−1) = 1; the three characteristics are all in {±1}, and the
product is 1, indicating that at least one characteristic is 1, that is, the edge falls into Cp,
so a single functional is always collided by a two-point block plus a single-point block.
When p ≡3 mod 4 and p ≥11, there are exactly (p −3)/4 parameters y that satisfy all
three characteristics of −1; when p ≥19 there are at least four, and there are at most
three bad parameters that will cause five-line signed and collision, so a good parameter y
can be picked so that w = (1, 2, y) passes two criteria; when p = 11 y = 7 passes directly.
Certification completed.
Table 3.2 summarizes the above thresholds. ”−” in the table indicates that the range
is not claimed in this article; ”≥3” indicates that only the lower bound is known. The
exact column of p = 5 is only asserted for m ≤8; the five-coordinate threshold of p ≥101
remains open.
Table 3.2. Summary of diagonal missing thresholds for symmetric orthogonal matrices
Parameter
range
Missing
number
Minimum number
of functional
functions
evidence
p = 3
any m
m
Theorem 3.3 Dimensionality Barrier
p ≥5
m = 4
2
handwritten certificate
p = 5
m = 1 to 7
1, 1, 2, 2, 3, 3, 4
Counting lower bound and coordinate pair witness;d = 2 block
family-by-family verification
p = 5
m = 8
4 or 5
Explicit five-row matrix gives upper bound 5; 4-row exclusion is
undetermined
p = 7
m = 5, 6
3
140050 Standard form exhaustion and three lines of witness
11 ≤p ≤97
m = 5
2
21 two-line witnesses verified item by item
p ≥101
m = 5
≥2
lower bound; upper bound undetermined
p ≡1 mod 4
m = 3
2
Quadratic characteristic product identity
p ≡3 mod 4,
p ≥11
m = 3
1
Feature counting and bad parameter exclusion
3.5
Boundaries of scalar distance and diagonal distance
In addition to the observation problem, the main theorem 1 also gives the distance
required for error correction. Assuming all off-diagonal coordinates are public, only ℓ
scalar readings may be in error. Define the diagonal subcode as the subset of the diag-
onal matrix diag(ε1, . . . , εn) (εi = ±1) in Ωn(p), and its distance is recorded as d∆(W).
For general W, the diagonal subcode distance and the full-fiber scalar distance satisfy
dscalar(W) ≤d∆(W). Below we write both as minimal supports on ∆K, and give the
complete small-dimensional bounds of the equality sign and strict inequality.
Theorem 3.5 (Scalar distance and diagonal distance corollary, Proved) Let p
be an odd prime number, n ≥2, K ⊆{1, . . . , n} non-empty, W ∈Fℓ×n
p
.
[Proved]
(i) The diagonal subcode distance satisfies
d∆(W) = min∅̸=A⊆K, ε∈{±1}Awt(Wa(A, ε)), (3.7)
Where a(A, ε) ∈FK
p takes εi on A and takes 0 on K \ A. The full-fiber scalar distance
is given by equation (3.4) of Theorem 3.2, and there is always dscalar(W) ≤d∆(W).
16
(ii) d∆(W) = ℓif and only if every row of W signed by wt and map ε ∈{±1}K 7→
P
i∈K εt
iwi are injectives. There exists W ∈Fℓ×n
p
such that d∆(W) = ℓif and only if
p ≥2|K|; when p ≥2|K|, take each row as binary weight (1, 2, 4, . . . , 2|K|−1) is enough.
(iii) If p = 3 or |K| ≤2, then for all W always dscalar(W) = d∆(W). If p ≥11 and
|K| = 3, take K = {1, 2, 3} and two lines W = [[1, 2, 4], [1, 2, 6]], then ΦW is injective,
d∆(W) = 2, dscalar(W) = 1, strict inequalities appear. If p = 7 and |K| = 3, any two-row
weight that makes ΦW injective is only dscalar(W) = d∆(W) = 1, which cannot produce
strict inequality; the row vector of three rows W7 is When (6, 4, 3), (1, 2, 2), (0, 4, 5), ΦW7
is injective, d∆(W7) = 2, dscalar(W7) = 1.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. (i) The difference between two points in the diagonal subcode diag(ε) and diag(ε′)
is the diagonal vector 2a, where a takes εi on A = {i : εi̸ = ε′
i} and 0 elsewhere; p is an
odd number so that 2 is invertible, and the support of the reading difference is equal to
wt(Wa). For A and ε, take the minimum to get formula (3.7). The diagonal difference
is a special case of the general fiber difference when only a single point block is flipped,
so from the main theorem one, dscalar(W) ≤d∆(W) is obtained.
(ii) d∆(W) ≤ℓalways holds, and d∆(W) = ℓif and only if every non-zero a ∈{0, ±1}K
reads non-zero on every line, that is, there are no two different signed sums ε, ε′ such that
ε and ε′ and are equal; this is equivalent to the signed sum mapped injectivity for each
line. Necessity gives a single line that feeds 2|K| signed sums into p elements, so p ≥2|K|.
The sufficiency takes each row as binary weight (1, 2, . . . , 2|K|−1): the signed sum is equal
to 2 times the subset sum minus 2|K| −1, while the subset sum goes over exactly 0, 1,
. . ., 2|K| −1; since p ≥2|K| and p For odd primes, these values differ modulo p.
(iii) When p = 3, Cp is empty, the non-zero element in F3 is only ±1, and all block
families belong to the single-point family, so the minimum set of equation (3.4) coincides
with equation (3.7). p = 5 Cp is also empty, but the four-point equal parts of d = 2 and
c = ±2 still exist; this article only uses the identity conclusion when |K| ≤2 because
the four-point block has no support at this time. |K| = 1 has only single point blocks.
When |K| = 2 and p ≥5, the block family only has single-point blocks and two-point
blocks (p ≥7 when the two-point block parameters are non-zero, p = 5 when there are
no two-point blocks) and they do not intersect; the two-point block direction c(e1 −e2)
is proportional to the diagonal direction e1 −e2, and the support is not less than The
corresponding terms in d∆(W), so the two types of minima are equal. Witness of p ≥11,
|K| = 3: The column vectors of W are w1 = (1, 1), w2 = (2, 2), w3 = (4, 6). The two
row vectors (1, 2, 4) and (1, 2, 6) each have eight different signed sums, so d∆(W) = 2.
Injectivity of ΦW: If the single-point block W(ε1 e1+ε2 e2+ε3 e3) = 0, then the two rows
are subtracted to 2ε3 = 0, there is no solution; the two-point block plus the single-point
block are checked pair by pair w1 −w2 and w3, w1 −w3 and w2, w2 −w3 and w1, the three
sets of determinants are −2, 4, and 2. They are all non-zero under p ≥11, so there is no
17
collision, ΦW is injective. To get dscalar(W) = 1: If χp(3) = 1, take c = ±1/ 2 ∈Cp, and
add w1 to the amplitude of the two-point block {2, 3} c(w2 −w3) to get (0, −1) or (0, 1),
support 1; if χp(3) = −1 and χp(15) = 1, take c = ±1/ 4 ∈Cp, add w1 to the same block
to get (1/2, 0) or (−1/2, 0), support 1; if χp(3) = χp(15) = −1, then χp(5) = χp(15)/
χp(3) = 1, take c = ±2/ 3 ∈Cp, the amplitude of the two-point block {1, 3} c(w1 −w3)
plus w2 Get (0, −4/3) or (0, 4/3), support 1. When p = 7, if each line of the two lines
W has eight different signed sums, it must be loaded into the seven elements of F7,
which is impossible; therefore, the signed sum mapping of each line collides. Taking the
difference of a pair of collision sign vectors in the first row gives non-zero a ∈{0, ±1}K,
then the first row reads zero, the support of Wa is at most 1, and a is the signed sum of
single-point blocks, which is a diagonal defect; then d∆(W) ≤1. If ΦW is injective, then
dscalar(W) ≥1, combined with dscalar ≤d∆, we get dscalar(W) = d∆(W) = 1. The three
column vectors of three rows W7 are (6, 1, 0), (4, 2, 4), (3, 2, 5); all block family checks
pass, d∆(W7) = 2, and w3 + 2(w1 −w2) ≡(0, 0, 4) support is 1, so strict inequality holds.
Certification completed.
Table 3.3 arranges the distance boundaries according to parameters into a directly
queryable form. In the table, dscalar ≤d∆is always true; ”equal” means that it is always
true for all weight matrices, ”can be strict” means that W exists so that strict inequalities
are true, and ”two rows are always equal when injecting” means that only three rows can
be strict when p = 7, |K| = 3.
Table 3.3. Boundaries of two types of scalar distances
parameters
Dimension
Conclusion
testimony or reason
p = 3 or 5
arbitrary
Constantly equal
Cp is empty
p ≥7
n ≤2
Constantly equal
Off-diagonal directions fall into diagonal
directions
p ≥11
n = 3
Strictly not equal can appear
Two lines W = [[1, 2, 4], [1, 2, 6]]
p = 7
n = 3
Two lines of injectives are always
equal, and three lines can be strictly
Three lines W7 explicit witness
The diagonal full
distance reaches
the threshold
any ℓ
p ≥2n
Binary rights separated line by line
The conclusion of this chapter can be condensed into one sentence: as long as all non-
diagonal coordinates are disclosed, all ambiguities of observations fall on ∆K; injectivity
asks whether W is non-zero everywhere on ∆K, distance asks about the minimum support
of W on ∆K, and the minimum number of generic functions asks about the minimum
subspace codimension to avoid ∆K. Chapter 4 turns to another type of counting problem:
when the object does not correspond to a linear equation on a defect cluster, but to a
symmetric orthogonal matrix itself, the fiber size is determined by the orthogonal space
decomposition and stabilizers.
18
4
Main Theorem 2: Orthogonal Fiber Decomposition and Sta-
bilizer Counting
The main theorem compresses observation ambiguity into a linear mapping on defect
clusters. Another type of question is not ”which two points are indistinguishable”, but
”how many objects are left after a given amount of disclosure, and what is their distri-
bution”. The symmetric orthogonal matrix is layered according to the non-degenerate
subspace under the action of the orthogonal group. The cardinality of each layer is given
by the ratio of the order of the orthogonal group and the stabilizer; the first row of dis-
closure, fixed space dimension and trace disclosure, and the value of the weighted trace
are all different sections of the same bijection. This chapter writes this structure as the
second main theorem and two supporting theorems.
4.1
Orthogonal group order and stabilizer formula
Assume q is an odd prime power, χ = χq is a quadratic feature, V = Fqn takes the
standard bilinear form, and its discriminant is 1. For non-zero vector u ∈V , write ⟨u,
u⟩= uTu. If ⟨u, u⟩̸ = 0, then u spans into a one-dimensional non-degenerate subspace;
if ⟨u, u⟩= 0 and u̸ = 0, then u is an isotropic vector. Orthogonal inversion refers to
the symmetric matrix S ∈Ωn(q), which is equivalent to a non-degenerate subspace V+
plus the diagonal effects of +1 and −1 on its orthogonal complement V−. The following
order formula is a classical result, and this article uses Witt decomposition to give the
key points of the proof.
Lemma 4.1 (Orthogonal group order, Proved)
Let V be a m-dimensional non-
degenerate symmetric space, the discriminant δ ∈{±1}, χ = χq. rule
[Proved]
o(q, 2r + 1, δ) = 2qr2 Qr
i=1(q2i −1), (4.1)
o(q, 2r, δ) = 2qr(r−1)(qr −δχ(−1)r) Qr−1
i=1(q2i −1). (4.2)
And for m = 0, it is agreed that o(q, 0, 1) = 1, o(q, 2, δ) = 2(q −δχ(−1)), o(q, 1, δ) = 2.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. Generalize on m. When m = 1 O(V ) = {±1}, the order is 2, which is consistent
with equation (4.1) when r = 0; when m = 2 the orthogonal group passes freely on the
unit circle ⟨u, u⟩= 1, and the unit circle has q −χ(−1) points (when the discriminant is
1; the discriminant is −1 is q + χ(−1) points), and the point-wise stabilizer is {±1}, so
o(q, 2, δ) = 2(q −δχ(−1)), which is consistent with equation (4.2) when r = 1. For m ≥
3, take the non-degenerate two-dimensional subspace H, whose orthogonal complement
dimension is m −2 and the discriminant is δ · ∆(H). The orthogonal group is transferred
on H; after fixing H, the elements are restricted to H and are arbitrary orthogonal
19
transformations on H ⊥; there are o(q, 2, ∆) choices on H, in which the discriminant ∆
traverses the orbits with half of the two values. Expand the step r inductively to obtain
the product factor of equation (4.1) and equation (4.2). All steps only use char Fq̸ = 2,
which is true when q is an odd prime power. Certification completed.
Lemma 4.1
gives ”how many orthogonal transformations are there”, but the public
quantity is often not the entire group element, but a subspace or a row of coordinates.
The next section writes the orbit −stabilizer formula as a general count.
4.2
Main Theorem 2: Orthogonal Fiber Decomposition and Counting
For 1 ≤m ≤n, δ ∈{±1} and 0 ≤r ≤m, let Nr(q, m, δ) be the number of r-
dimensional non-degenerate subspaces in the space of m-dimensional discriminant δ. De-
fine F(q, m, δ) = Pm
r=0 Nr(q, m, δ), and note N(q, n) = #Ωn(q). The following main
theorem places the subspace count, the orthogonal inversion count and the first row of
fibers in the same orbit −stable subframe.
Theorem 4.1 (Main Theorem 2: Orthogonal fiber decomposition and counting,
Proved) Let q be an odd prime power, n ≥1, V = Fqn take the standard form. Then:
[Proved]
(i) For 0 ≤r ≤m, δ ∈{±1}, we have
Nr(q, m, δ) = P
ε o(q, m, δ)/ [o(q, r, ε)o(q, m −r, δε)], (4.3)
Among them, when r = 0, only ε = 1 is taken, when r = m, only ε = δ is taken, and
when 0 < r < m, ε is taken all over {±1}.
(ii) The symmetric orthogonal inversion in Ωn(q) corresponds one-to-one with the
”non-degenerate subspace V+ ≤V ”, V+ is the +1 feature space, V−= V ⊥
+ ; therefore
N(q, n) = F(q, n, 1) = Pn
r=0 Nr(q, n, 1), and tr(S) = 2dim V+ −n.
(iii) For n ≥2, let v = ae1 + w ∈V satisfy ⟨v, v⟩= 1, w is supported on e⊥
1 . Then
the number of symmetric orthogonal matrices Fib(v) whose first column is v satisfies the
rule of thirds:
If a2̸ = 1, Fib(v) = F(q, n −2, χ(1 −a2));
If a2 = 1 and w = 0, Fib(v) = F(q, n −1, 1) = N(q, n −1);
If a2 = 1 and w̸ = 0, Fib(v) = Pn−3
r=0 qrNr(q, n −3, χ(−1)), where n = 3, χ(−1) = −1,
the branch does not appear; when n = 2 e1 ⊥is 1 dimension, w̸ = 0 has no solution to
the isotropic condition, and this branch does not appear.
(iv) The low-dimensional explicit count is
N(q, 2) = q + 2 −χ(−1), N(q, 3) = 2q2 + 2, (4.4)
N(q, 4) = 2 + 2q(q2 −1) + q2(q2 −1)2[(q −χ(−1))−2 + (q + χ(−1))−2]/ 2. (4.5)
What the label preserves. An exact count or structural description of a finite object: the
numerical value is determined by explicit parameters and does not carry an assertion of
computational difficulty. How it is misread. Read counting formulas as proofs of difficulty,
or asymptotic conditions as numerical approximations for small parameters.
20
Proof. First, (i). Fixed non-degenerate subspace U ≤V , dim U = r, discriminant ε.
Witt’s lemma says that any isometry U →U ′ can be extended to the isometry of V , so
O(V ) is transferred on a non-degenerate subspace of given dimensions and discriminant.
The stabilizer of U is O(U)×O(U ⊥), where U ⊥has dimension m−r and the discriminant
is δ/ ε = δε (ε−1 = ε in the square class). According to the orbital−stabilizer formula,
the orbital size of each fixed ε is a single term of equation (4.3); the sum of ε is the
number of all r-dimensional non-degenerate subspaces. ε is uniquely determined when
r = 0 and r = m, which is why only one term is taken in the summation.
Reproof (ii). If S is symmetric and S2 = I, then V+ = ker(S −I) and V−= ker(S +I)
are eigenspaces with different eigenvalues, which are orthogonal to each other, and from
the symmetry of S we know that V = V+ ⊥V−; the type restricted to V+ is non-
degenerate, so V+ is non-degenerate, dim V−= n −dim V+, and the discriminants
multiply to 1, so the discriminant of V−is equal to the discriminant of V+. In turn, given
non-degenerate U, let S be +I on U and −I on U ⊥, then S is symmetric about the
standard form and the square is I. The two directions are opposite to each other, so
N(q, n) = F(q, n, 1) = P Nr(q, n, 1). The trace is equal to dim V+ on V+, and is equal
to −(n −dim V+) on V−, adding up to 2dim V+ −n.
Reconfirm (iii). Let S ∈Ωn(q) and Se1 = v. Because S is symmetric, Sv = e1;
and S maintains the standard form, so ⟨v, v⟩= ⟨Se1, Se1⟩= 1, so only the unit vector
v is possible. Write v = ae1 + w, where w ∈e1 ⊥, then ⟨w, w⟩= 1 −a2. Case 1
a2̸ = 1: w is non-zero and non-isotropic, L = ⟨w⟩is a non-degenerate one-dimensional
subspace. S sends e1 to v = ae1 + w and v back to e1; restricted to the non-degenerate
plane span(e1, w), the role of S is uniquely determined by Se1 = v and Sv = e1; on the
orthogonal complement L ⊥S is any orthogonal inversion, and the dimension of L ⊥
is n −1, and the discriminant χ(⟨w, w⟩) = χ(1 −a2). The matrix block of S on L has
two rows and two columns and is determined by the condition. The remaining part is
a (n −2) dimensional orthogonal inversion, so Fib(v) = F(q, n −2, χ(1 −a2)). Case 2
a2 = 1 and w = 0: v = ±e1, the condition Se1 = ±e1 fixes the first coordinate, S is
any (n −1) dimensional orthogonal inversion on e1 ⊥, so Fib(v) = F(q, n −1, 1). Case 3
a2 = 1 and w̸ = 0: At this time ⟨w, w⟩= 0, w is an isotropic vector, and w ∈e1 ⊥. From
the symmetry of S and S2 = I, we get Se1 = e1 + w, Sv = e1, so Sw = S(v −e1) = −w.
Take z ∈e1 ⊥such that ⟨w, z⟩= 1, let z0 = z −(⟨z, z⟩/2)w, then z0 is isotropic and ⟨w,
z0⟩= 1. Let H = span(w, z0), then V = span(e1) ⊥H ⊥W0, where the dimension of
W0 = (e1 + H) ⊥is n −3 and the discriminant is χ(−1). S is −1 on L = ⟨w⟩, inducing
orthogonal inversion T on L ⊥/ L ∼= span(e1) ⊕W0, and T(e1) = e1. Let the T feature
space dimension of +1 on W0 be r; for each such T, take y ∈Fix(T) (a total of qr), let
Se1 = e1 + w, Sw = −w, Sz0 = e1 + (1/2)w −z0 + y, and for x ∈W0 let Sx = Tx + ⟨Tx,
y⟩w. Directly verify that S is symmetric, S2 = I, ⟨S·, S·⟩= ⟨·, ·⟩, and the first column
is indeed v = e1 + w; the reverse is uniquely restored by the effect of S on L and L ⊥/
L T and y. The fixed space count gives the number of r-dimensional non-degenerate
subspaces Nr(q, n −3, χ(−1)), so Fib(v) = Pn−3
r=0 qrNr(q, n −3, χ(−1)). When n = 2, the
dimension of W0 is negative and the branch is empty; when n = 3 and χ(−1) = −1, e1 ⊥
is a 2-dimensional anisotropic plane, there is no non-zero isotropy w, and the branch is
also empty; when n = 3 and χ(−1) = 1 W0 is 0 dimension, and the sum degenerates into
21
r = 0 term, Fib(v) = 1. Finally (iv) substitute the formula of (i) into r = 0, . . ., n and
expand it directly; when n = 2, r = 0, 2 each contributes 1, and the two ε of r = 1 total
q −χ(−1); n = 3, 4 Adding up items one by one in the same way gives formula (4.4) and
formula (4.5). Certification completed.
The second main theorem puts the matrix count and the subspace count on the same
table: The number of elements of Ωn(q) is equal to the total number of non-degenerate
subspaces. The three branches of the first row of fibers correspond to the first columns of
the three types of non-degenerate, coordinate axis and isotropy respectively. The follow-
ing two supporting theorems give two cross-sections of the distribution and spectrum.
4.3
Rule of thirds and trace distribution in the first row
Main Theorem 2(iii) gives the fiber size of a single first column v.
Grouping all
unit vectors by the first column and summing them, we get another decomposition of
Ωn(q); conversely, grouping S according to its fixed space dimension, we get the following
distribution identity. This identity is a system of Main Theorem 2(ii), but often appears
in independent form in applications.
Theorem 4.2 (First row trichotomy and trace distribution, Proved) Let q be
an odd prime power, n ≥1. Note Ak(q, n) = #{S ∈Ωn(q) : dimker(S −I) = k}, then
[Proved]
Ak(q, n) = Nk(q, n, 1), (4.6)
Pn
k=0 Ak(q, n) = N(q, n), tr(S) = 2k −n for fixed space dimension k of S. (4.7)
For n = 2, there are A0 = A2 = 1, A1 = q −χ(−1); for n = 3, there are A0 = A3 = 1,
A1 = A2 = q2; for n = 4, there are A0 = A4 = 1, A1 = A3 = q(q2 −1), and
A2(q, 4) = q2(q2 −1)2[(q −χ(−1))−2 + (q + χ(−1))−2]/ 2. (4.8)
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. According to the main theorem 2(ii), S and V+ = ker(S −I) have a one-to-one
correspondence, the number of S of dim V+ = k is equal to the number of k-dimensional
non-degenerate subspaces V+; the discriminant ε of V+ is its orthogonal complement The
discriminant of V−is the same, and the total discriminant of the standard space is 1,
so ε2 = 1 is automatically established. Summing all ε we get Nk(q, n, 1) = Ak(q, n),
which is equation (4.6). The second term of equation (4.7) comes from the linearity of
the trace: on V+ tr = +k, on V−tr = −(n −k), totaling 2k −n; because different k gives
different traces, the trace distribution and the fixed space dimension distribution are the
same distribution. The low-dimensional value is substituted into the stabilizer formula
of Nr(q, m, δ): when n = 2, the sum of the two terms of r = 1 is q −χ(−1); when n = 3,
r = 1 and r = 2 are each q2; when n = 4, the sum of two terms of r = 1 and r = 3 Each
is q(q2 −1), and the two discriminant contributions of r = 2 are added to obtain equation
22
(4.8). Certification completed.
Table 4.1 gives numerical readings of fixed spatial distributions of small dimensions
with two q.
It is consistent with the complete enumeration of the current round of
independent review scripts, and also shows that N(q, n) cannot be inferred from a single
total: the same N(q, 4) can be assembled from different Ak distributions, and only the
item-wise distribution of Equation (4.6) retains fixed spatial information.
Table 4.1. Small-dimensional readings of fixed spatial dimension distribution
and trace distribution
The following is a one-by-one comparison: ”Object, distribution or formula, q = 3
reading, q = 5 reading”.
n = 2, A0, A1, A2; 1, q −χ(−1), 1; 1, 4, 1; 1, 4, 1
n = 3, A0, A1, A2, A3; 1, q2, q2, 1; 1, 9, 9, 1; 1, 25, 25, 1
n = 4, A0, A1, A2, A3, A4; 1, q(q2 −1), formula (4.8), q(q2 −1), 1; 1, 24, 90, 24, 1; 1,
120, 650, 120, 1
Trace value; 2k −n; −2, 0, 2; −3, −1, 1, 3; same as left
4.4
Fourier−convolution identity of weighted trace
Trace distribution deals with unweighted trace tr(S). If we give each coordinate a
non-negative integer weight wi and expose the weighted trace Lw(D) = P wiDii, the
problem becomes subsets and fibers of diagonal signed vectors. The following theorem
writes the fiber as a discrete Fourier coefficient on the unit root and gives a linear time
evaluation formula under fixed q; it is also the forward algorithm side of the weighted
trace difficulty in the main theorem five.
Theorem 4.3 (Fourier −convolution identity of weighted trace, Proved) Let
n ≥1, w = (w1, . . . , wn) ∈Zn
≥0, W = P wi, q be an odd prime number and q > 2W.
Note Ωdiag
n
(q) = {diag(s1, . . . , sn) : si ∈{±1}}, and note B ∈{0, 1, . . . , W}
[Proved]
N(w, B; q) = #{D ∈Ωdiag
n
(q) : P wiDii ≡2B −W mod q}. (4.9)
Let ζ = e2πi/q. rule
N(w, B; q) = q−1 Pq−1
k=0 ζ−k(2B−W) Qn
i=1(ζkwi + ζ−kwi) (4.10)
= q−1 Pq−1
k=0 ζ−2kB Qn
i=1(1 + ζ2kwi). (4.11)
Given q, w and B, equation (4.10) can be evaluated in O(nq) subdomain operations;
this bound is O(n) when q is fixed, and pseudo-polynomial time when q = O(W).
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. Because q > 2W, the absolute value of the difference between any P wi si ∈[−W,
23
W] and 2B −W ∈[−W, W] does not exceed 2W < q, so modulo q congruence is
equivalent to the equality of integers. Corresponding each si ∈{±1} to A = {i : si = 1},
then P wi si = 2 P
i∈A wi−W, the condition is equivalent to the subset sum P
i∈A wi = B.
Using unit root orthogonality for integers c: q−1 Pq−1
k=0 ζk(c−(2B−W)) is 1 when c ≡2B −W
and 0 otherwise. By exchanging finite sum, we get
N(w, B; q) = q−1 Pq−1
k=0 ζ−k(2B−W) Pn
s∈{±1}ζk P wisi. (4.12)
The inner layer and coordinate-by-coordinate are decomposed into Q
i(ζkwi + ζ−kwi),
that is, formula (4.10) is obtained. Then extract the factor ζ−kW: ζkwi+ζ−kwi = ζ−kwi(1+
ζ2kwi), the product is ζ−kW Q(1 + ζ2kwi), and the external ζ−k(2B−W) is multiplied to get
ζ−2kB, which is equation (4.11). Each term of the two equations requires only one modular
q exponential operation and one multiplication, and the total workload O(nq); the result
is an exact integer rather than an approximation. Certification completed.
Equation (4.11) also has a layer of convolution explanation: Let fw(k) = Q
i(1+ζ2kwi)
be the Fourier transform of the product of n two-point distributions on the cyclic group
Z/qZ, then N(w, B; q) is the inverse Fourier coefficient of fw in 2B value at. After fixing
q, the fiber values of all B can be read out simultaneously by an inverse discrete Fourier
transform.
Section 7 will show that it is the scale of this q that determines when a
problem is polynomial and when it degenerates into a sum of subsets.
5
Main Theorem Three:
Burau −Dickson classification and
sixth-order exception
This chapter unifies the three-strand braid reduced Burau representation of the image
on a finite prime field. Let p be an odd prime number, t ∈Fp×, r = ordp(−t) be the
multiplicative order of −t. The two generator matrices are
A(t) = [[−t, 1], [0, 1]], B(t) = [[1, 0], [t, −t]], (5.1)
Note Gt = ⟨A, B⟩≤GL2(Fp), Pt = π(Gt) ≤PGL2(Fp), D = ⟨−t⟩. When r ≥7, the
Dickson classification of Pt only leaves two branches, PSL 2 and PGL 2; when r ≤6, six
small group structures are given one by one. The following main theorem combines these
two paragraphs into a classification by (r, χp(−t)) lookup table.
5.1
Dickson’s bisection and large-order unified formulas
Theorem 5.1 (Main Theorem 3: Burau −Dickson classification, Proved) Let p
be an odd prime number, t ∈Fp×, r = ordp(−t) ≥7, χp be a quadratic feature. Then:
[Proved]
(i)Pt = PSL2(Fp) if χp(−t) = 1; Pt = PGL2(Fp) if χp(−t) = −1.
(ii)Gt = {M ∈GL2(Fp) : det M ∈D}, Gt′ = SL2(Fp).
(iii) |Gt| = p(p2 −1)r; For each d ∈D, the cardinality of the determinant fiber
{M ∈Gt : det M = d} is equal to p(p2 −1).
24
(iv) The size of the scalar kernel Zt = {λI : λ ∈Fp×, λI ∈Gt} is 2r if χp(−t) = 1,
which is r if χp(−t) = −1; then |Gt|/ |Zt| = |Pt|.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. From formula (5.1), det A = det B = −t, so the determinant of any word equals
(−t)word length. Hence det Gt = D and |D| = r. Let C = AB. Direct calculation gives
C = [[0, −t], [t, −t]], satisfying C2 + tC + t2I = 0, hence C3 = t3I; C is non-scalar for
p ≥5, and r ≥7 forces p ≥11, so the projective order of π(C) is 3. The eigenvalues of
A are 1 and −t, and those of B are likewise 1 and −t; since r ≥7, −t̸ = 1, the order of
π(A) in PGL2 is r, and π(A) and π(C) do not commute (equivalently, AB and BA are
not proportional: the upper-left entry of AB is 0, while that of BA is −t̸ = 0). Thus
Pt contains elements of order r and order 3 and is noncommutative; since it contains an
element of order r, it is not a p-group.
Dickson’s classification of the PGL2(Fp) subgroup is used below. Any subgroup belongs
to one of the following types: elementary Abelian p−group of order p and its conjugate;
Borel Subgroup; dihedral group; A4, S4, A5; PSL2(Fp); PGL2(Fp); because p is a prime
number, there is no proper subfield subgroup. Exclude intermediate types on a class-by-
class basis. First, it is not a p−group, which has been explained by elements of order r
and gcd(r, p) = 1. Second, it does not fall into the Borel subgroup: the two characteristic
lines of A are L1 = span(1, 0) and L2 = span(1, t + 1), and the two characteristic lines
of B are M1 = span(0, 1) and M2 = span(t + 1, t); pairwise equality is only possible in
Occurs when L2 = M2, then (t + 1)2 = t, that is, t2 + t + 1 = 0, is equivalent to t3 = 1
and t̸ = 1, so (−t)6 = 1, r ≤6, which is contradictory to r ≥7. Therefore, A and B have
no common characteristic line, and Pt is not in any Borel subgroup.
Third, it is not a dihedral group. Assume that Pt falls within the dihedral group, then
its only cyclic subgroup of order r is normal; in this cyclic subgroup, π(A) and π(B)
are both elements of order r, and the order of elements outside the cyclic part of the
dihedral group is at most 2. If π(B) is not in the cyclic subgroup, its order is 2, which
is inconsistent with r ≥7; therefore π(B) is also in the cyclic subgroup, so π(A) and
π(B) are exchanged, and then A and B are exchanged in PGL 2, that is, A, B There
are common characteristic lines or one of them is a scalar quantity; the former is ruled
out, the latter by direct calculation. Therefore Pt is not a dihedron. Fourth, it is not A4,
S4, A5: the maximum element orders of these three groups are 3, 4, and 5 respectively,
which are all smaller than r ≥7 (A5 has order 5 elements, S4 has order 4 elements, A4
has a maximum of 3), and Pt contains order r elements. So only PSL2(Fp) and PGL2(Fp)
are left.
Use the determinant to distinguish the two branches. The kernel of π : GL2(Fp) →
PGL2(Fp) is a universal non-zero scalar matrix whose determinant is λ2, which falls in
the square subgroup.
If χp(−t) = 1, then D all fall in the square subgroup, so the
determinant of each element of Gt is square; then π(Gt) falls in PSL2(Fp), by PGL2(Fp)/
25
PSL2(Fp) ∼= C2 gets Pt = PSL2(Fp). If χp(−t) = −1, then −t is not a square, there exists
g ∈Gt whose determinant is non-square, π(g) /∈PSL2(Fp); Pt is therefore not in PSL 2
The subgroup in can only be PGL2(Fp) according to the above dichotomy. This is proved
by (i).
Prove again (ii) to (iv). From (i), π(Gt)′ = PSL2(Fp), so π(Gt′) = PSL2(Fp). Since
Gt′ ≤Gt and the determinant of each commutator is 1, we get Gt′ ≤SL2(Fp). Let
K = Gt′ ∩{±I}, where Z is the overall scalar matrix; if λI ∈Gt′, then λ2 = det(λI) = 1,
so K ⊆{I, −I}, |K| ≤2. If K is trivial, then Gt′ ∼= PSL2(Fp), with order p(p2 −1)/
2, is an exponential 2 subgroup of SL2(Fp), giving SL 2 to Non-trivial homomorphism of
C2; but when p ≥11 SL2(Fp) is a perfect group, that is, its commutative subgroup is
equal to itself (generated by the commutators of two elementary shear matrices), which
is a contradiction. Therefore K = {±I}, |Gt′| = 2 · |PSL2(Fp)| = p(p2 −1) = |SL2(Fp)|,
because Gt′ ≤SL2 gets Gt′ = SL2(Fp).
From det Gt = D, the core Gt ∩SL2 contains Gt′ = SL2 and itself is contained in SL 2,
so the core is exactly SL 2; then |Gt| = p(p2 −1)r. And if M ∈GL2 satisfies det M ∈D,
take g ∈Gt such that det g = det M, then det(Mg−1) = 1, so Mg−1 ∈SL2 = Gt′,
M ∈Gt; the reverse is obviously det Gt = D, so Gt = {M : det M ∈D}. Fix d ∈D,
choose g0 ∈Gt arbitrarily so that det g0 = d, then the fiber is g0 SL 2, and the base is
p(p2 −1).
Final proof (iv). λI ∈Gt if and only if det(λI) = λ2 ∈D. The two-to-one kernel
of the square map Fp× →(Fp×)2 is {±1}. If χp(−t) = 1, then −t is a square, D is
all included in the square subgroup, and each element in D has two square roots, so
|Zt| = 2r. If χp(−t) = −1, then −t is not a square, and only the index 2 subgroup D∩
square in D contains square roots; this subgroup contains r/2 elements, each of which
still has two square roots, so |Zt| = r (in this case r must be an even number, because
the order of the non-square element contains 2 factors). Finally, |Gt|/ |Zt| is equal to
p(p2 −1)/ 2 = |PSL2| and p(p2 −1) = |PGL2| respectively in two types of situations,
consistent with (i). Certification completed.
The essence of the third main theorem is: the entire structure of large-order image
groups is locked by two quantities, one is the order r, and the other is the quadratic
characteristic χp(−t). p(p2 −1)r is the cardinality of the image, r is the length of the
determinant cycle, and the scalar kernel size 2r or r distinguishes whether the image falls
on PSL 2 or PGL 2. The next section deals with the six types of small groups that are
not valid in Dickson’s elimination method when r ≤6.
5.2
Small-order exceptions and B3 group theory foundation
When r ≤6, the quotient of the triangular group relation ar = c3 = (ac)2 = 1 can be a
solvable group or a small alternating group, which cannot be excluded by ”the maximum
element order is less than r”. The following theorem gives a six-row complete table; the
group orders in the table are all fixed polynomials of p, indicating that exceptions only
occur on small-order parameters and do not generate new families as p increases.
Theorem 5.2 (Small-order exception r ≤6, Proved and Measured)
Let p be
26
an odd prime number, t ∈Fp×, r = ordp(−t) ∈{1, 2, 3, 4, 5, 6}. Then the structures
of Gt, Pt and scalar kernel Zt are as follows in Table 5.1. In the table, when r = 1,
Gt = SL2(Fp); when r = 2, Pt ∼= S3, order 6; when r = 3, Pt ∼= A4, order 12; when
r = 4, Pt ∼= S4, order 24; when r = 5 Pt ∼= A5, order 60; when r = 6 Pt ∼= Cp ⋊C6, order
6p. The six-line group order and scalar kernel are given by handwritten proofs, and the
closure enumerations of small primes p = 5, 7, 11, and 13 are reviewed item by item.
[Proved]
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Table 5.1. Small-order exceptions to r ≤6
r
Gt order
Pt Order and Type
scalar core
Description
1
p(p2 −1)
p(p2 −1)/ 2, PSL2
{±I}
t = −1, elementary shear generates SL2
2
6
6, S3
Ordinary
t = 1, dihedral quotient
3
24
12, A4
{±I}
∆(2, 3, 3) Quotient
4
96
24, S4
4
∆(2, 3, 4) Quotient
5
600
60, A5
10
∆(2, 3, 5) Quotient
6
6p
6p, Cp ⋊C6
Ordinary
Affine group
The key points of the proof are as follows. When r = 1, −t = 1, t = −1, A and B
are two standard elementary shear matrices, generating SL2(Fp), so |Gt| = p(p2 −1), the
projection image is PSL 2, and the scalar kernel is {±I}. When r = 2 t = 1, directly
calculate A2 = B2 = I, and the projective order of AB is 3, so Pt is S3; Gt does not contain
non-trivial scalars, and the order is 6. When r = 3, we get A C A = C−1 (C = AB)
from the braid relation, and the quotient of the triangular group ∆(2, 3, 3) ∼= A4 is given
in PGL 2; the normal subgroups of A4 are only 1, V4, A4, non-commutative exclusion C3
is the trivial quotient, so Pt ∼= A4, order 12. Then calculate |Gt|: Let H = Gt ∩SL2, then
det = 1 if and only if the word length is a multiple of 3; in Pt = A4, the classes of A and
B are non-trivial and equal (otherwise, the class of AB is zero, which is inconsistent with
its projective order 3), so The projection of H falls in V4; combining the order of A4 gives
|H| = 8, adding det like C3 gives |Gt| = 24, and the scalar kernel is {±I}. r = 4 is the
quotient of the triangular group ∆(2, 3, 4) ∼= S4, A4 is the unique index 2 subgroup of S4
and the element containing order 4 is not in A4, so Pt = S4, order 24; The scalar core is
a fourth-order cyclic subgroup, |Gt| = 96. When r = 5 is the quotient of ∆(2, 3, 5) ∼= A5,
A5 is not solvable and contains an element of order 5, so Pt ∼= A5 has order 60; the scalar
core is a tenth-order subgroup, |Gt| = 600. When r = 6, Pt is directly calculated from
the relation. It contains a normal subgroup of order p and a generator of order 6, so
Pt = Cp ⋊C6, order 6p; the scalar kernel is trivial. The rows of p = 5, 7, 11, and 13 in
Table 5.1 are verified one by one by closure enumeration for each t, and are consistent
with the above handwritten structure. Certification completed.
Proposition 5.1 (Garside and central base of B3, Proved)
Three-strand braid
group B3 = ⟨σ1, σ2|σ1σ2σ1 = σ2σ1σ2⟩contains central element z = (σ1σ2)3,B3/
27
⟨z⟩∼= PSL2(Z);B3 has a Garside normal form, and its regular simplex ∆= σ1σ2σ1
satisfies ∆2 = z. The pure braid group P3 is a rank 2 free group generated by σ2
1 and
σ2
2; the commutation of B3 is Z, given by the word length. Under the reduced Burau
representation, z is sent to (AB)3 = t3I as a scalar; when t = 2, Theorem 5.1 gives the
image group bisection of any p ≥13, and Table 5.1 gives the small parameters of p = 3,
5, 7, 11.
[Proved]
What the label preserves. Which branch is established under the set of pre-assumptions
”5.2 Small-order Exception and B3 Group Theory Base” How it is misread. Remove the
pre-assumptions and treat it as an unconditional conclusion.
Proof. The Garside normal form and ∆2 = z are the standard results of B3, see the
literature [2]; the pure braid group is freely generated by σ2
1 and σ2
2, B3/ P3 ∼= C2 is
given by the odd and even word lengths. The center z = (σ1σ2)3 is sent to (AB)3 under
the reduced Burau representation; the characteristic polynomial of AB calculated from
equation (5.1) is λ2 +tλ+t2, and its projective order is 3, so (AB)3 = t3I is a scalar, and
z is deconsistent in PGL 2. B3/ ⟨z⟩is the modular group PSL2(Z), and its finite field
quotient is exactly Pt classified by the main theorem three. When t = 2, −t = −2, when
p ≥13, directly test r = ordp(−2) ≥7, so from Theorem 5.1, we get that Pt is divided
into two parts by χp(−2); p = 3, 5, 7, 11 are from Table 5.1 The corresponding row of is
given. Certification completed.
So far, the first three of the five main theorems have been established: the first main
theorem unifies observations and distances into defect spectra; the second main theorem
unifies orthogonal fibers into stable subcounts; the third main theorem unifies Burau
images into Dickson bisections and six-row small-order tables. These three main theorems
cover all the matrix-side and group-image-side conclusions in A to L; the next chapter
turns to the trajectory, query and suggestion lower bound of the fusion surface side.
6
Main Theorem 4: Fusion of Table Orbits, Coordinate Deci-
sion Trees and Finite Spectrum
This chapter unifies the counting of legal fusion tables, isomorphic classes, definite sets
and coordinate queries into the same finite group function. The legal list of rank r is a
subset of 2C(r+1,3) candidates, and the unitary permutation group Sr−1 acts according to
its orbit; the orbit size is given by the automorphism group, the deterministic set is given
by the coordinate separability, the query depth is given by the binary decision tree, and
the proposal and quantum lower bound are given by the number of candidates M. Next,
we first state the main theorem 4, then give the boundaries of query and coverage, and
finally list the finite spectra of ranks 2 to 6.
28
6.1
Main Theorem 4: Orbital−stabilizer−decision tree
Fixed rank r ≥2, label set I = {0, 1, . . . , r −1}, the free coordinate set Cr consists of
ternary multisets {i, j, k} with 1 ≤i ≤j ≤k ≤r −1, and |Cr| = C(r + 1, 3). Let Lr be
the set of legal label tables satisfying the four axioms of unit, commutativity, self-duality
and integer associativity. Gr = Sr−1 acts through (σN)k
ij = N σ(k)
σ(i)σ(j) with σ(0) = 0. For
N ∈Lr, Aut(N) is the stabilizer and M(N) = |Gr|/ | Aut(N)| = (r −1)!/ | Aut(N)| is
the orbit size. A coordinate subset Σ ⊂Cr is called a determining set if the restriction
map N 7→N|Σ is injective on Lr; let τr be the minimum size of a determining set. If the
total weight W(N) = P
i≤j≤k N k
ij is additionally disclosed, let τ W
r
be the minimum |Σ|
such that the combined map (N|Σ, W(N)) is injective. The query model stipulates that
each query asks one free coordinate (i, j, k) and the answer is one bit N k
ij ∈{0, 1}.
Theorem 6.1 (Main Theorem 4: Orbit −coordinate −query, Proved)
Let
r ≥2. Then:
[Proved]
(i)|Lr| ≤2C(r+1,3), the number of free coordinates is C(r + 1, 3); orbit−stabilizer
identity
|Lr| = P
[N] (r −1)!/ | Aut(N)|, (6.1)
where the summation traverses the isomorphism class [N]; equivalently, the number
of orbitals is equal to (1/|Gr|) P
σ∈Gr |Fix(σ)|.
(ii) P ⊂Cr is a definite set if and only if for any two different legal tables N̸ = N ′ there
exists (i, j, k) ∈P such that N k
ij̸ = N ′k
ij; therefore τr ≥⌈log2|Lr|⌉(if only isomorphic
classes are required to be distinguished, the lower bound is ⌈log2Ωr⌉, Ωr is the number
of orbitals). Any deterministic algorithm for coordinate lookups requires at least ⌈log2
M(N)⌉queries to identify the label table in a given orbit.
(iii) If P is a definite set, then | P | ≥τr and | P | ≤C(r + 1, 3); if merging W
becomes W−a definite set, then τ W
r
≤τr. For fixed rank r, the adaptation depth d(N)
of coordinate query and the minimum non-adaptive determination set size n(N) satisfy
d(N) ≤n(N) ≤C(r + 1, 3); each adaptive query path is a binary tree from root to leaf,
and the number of leaves does not exceed 2d.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. The ternary multiset representation of (i) free coordinates is equivalent under
commutation and self-duality. The coordinate of unit 0 is fixed by the axiom, so there
are exactly C(r +1, 3) free coordinates, each taking 0 or 1, and the number of candidates
is at most 2C(r+1,3). Gr maintains four axioms, so it acts on Lr; each element in the
orbit is a label replacement of N, and the size of the orbit is equal to |Gr|/ | Aut(N)|.
The orbit-by-orbit summation yields formula (6.1). Burnside’s lemma writes the number
of orbits as the fixed-point average, and the fixed-point number is the N number that
29
satisfies σN = N.
(ii) Restrict the mapping to be injective on the finite set Lr if and only if it separates
any two points, which is the coordinate-by-coordinate condition of the definite set; the
information theory lower bound comes from the length of the binary coordinate string:
if | P | = s, then the value range of the mapping is restricted to at most 2s, and to cover
|Lr| tables must 2s ≥|Lr|. If only orbitals are separated, the value range only needs to
cover Ωr orbitals, and the lower bound is ⌈log2 Ωr⌉. For M(N) label tables in a given
orbit, there are only two possible answers for each coordinate query. The decision tree
with depth h has at most 2h leaves, and the leaves must correspond to unique candidates,
so 2h ≥M(N), h ≥⌈log2 M(N)⌉.
(iii) The first one is defined by; τ W
r
≤τr because W can provide more than one extra
bit of distinguishing information, allowing a smaller set of coordinates. Adaptive depth
to non-adaptive size: Querying any non-adaptive deterministic set in any order gives a
decision tree of depth n(N), so d(N) ≤n(N). The last one is the binary leaf number
bound. Certification completed.
Theorem 6.1 The problem of the upper half of the fusion table is reduced to finite orbits
and finite decision trees: the number of isomorphic classes is the number of orbits, the
number of label tables is the sum of the orbit sizes, the deterministic set is the binary
version of the separation set, and the query depth is the height of the corresponding
decision tree. Theorem 6.2 below gives an inner lower bound for the model that does not
rely on specific tables, and Theorem 6.3 gives exact readings from rank two to rank six.
6.2
Query lower bound, quantum separation and suggestion coverage
Assume a track is fixed, the track size M = M(N∗) = (r −1)!/ | Aut(N∗)|, the hidden
object is the label table in the track, and the query is the coordinate position N k
ij ∈{0, 1}.
In addition to deterministic queries, three classes of stronger models are considered:
classical queries that allow randomization, quantum queries that allow superposition of
queries, and queries that allow pre-given suggestions. The following theorem locks the
costs of the three types of models into logarithmic lower bounds, square root acceleration
and suggested −query coverage bounds respectively.
Theorem 6.2 (Query lower bound, quantum separation and single-label in-
variant predicate, Proved) Let the orbital size M ≥2.
[Proved]
(i) The deterministic coordinate query depth of the identification table in the orbit is
at least ⌈log2 M⌉; if M = 2s and there is a coordinate set that makes M label tables
have mutually different values on the coordinate set, then the lower bound is reachable.
(ii) Under the candidate test oracle model, the complexity of classical randomization
search is Θ(M) and the complexity of quantum search is Θ(√M); specifically, Grover
search finds the target with high probability within O(√M) queries, while any quantum
algorithm requires at least Ω(√M) queries when the probability of success is at least 2/3.
30
(iii) If the algorithm has L bit suggestions and does at most T binary coordinate
queries, and the success rate for uniform secrets is at least 1 −e (0 < e < 1), then there
must be
L + T ≥log2((1 −e)M). (6.2)
(iv) Single-label invariant predicate triviality: Suppose the legal table N has a non-
trivial automorphism π, π passes on the non-unitary label set I \ {0}. Then for any
predicate P(N, s) that only depends on the labeled list N and a single non-zero label
s ∈I \ {0}, and is invariant under Aut(N) relabeling, P in all s ∈I \ {0} Take the upper
constant value; in particular, there is no such predicate that distinguishes two different
non-zero labels.
What the label preserves. A conclusion with clear applicable conditions: it is only valid
within the range of the model and parameters, and will not be automatically inherited
beyond this range. How it is misread. Read as an unconditional assertion that holds for
all models, or read the lower bound as an exact value.
Proof. (i) is bounded by the number of decision leaves of Theorem 6.1(ii). If there is
a coordinate set that makes M label tables have different values point by point, then
bit-by-bit query according to this coordinate set can uniquely determine the candidate
on a complete binary tree with a depth of s, so it is reachable.
(ii) The candidate test oracle asks one candidate at a time and returns ”Yes/No”.
Grover’s algorithm uses O(√M) iterations to amplify the target amplitude when the
target is unique, and the success probability can rise to 1; the BBBV lower bound and
the opponent method give that any quantum algorithm requires Ω(√M) queries when
the success probability is at least 2/3; the two combined are Θ(√M). The adversary
lower bound for the classical side-unstructured search is Ω(M), and a linear scan of the
tests one by one gives O(M), so Θ(M).
(iii) Suggestion length L means at most 2L suggestion strings. The average success
rate for uniform secrets is 1−e, so there is a suggestion string a that succeeds for at least
(1 −e)M/ 2L secrets (otherwise the total number of successes is less than (1 −e)M).
After fixing this a, the algorithm can perform at most T binary queries and generate at
most 2T answer records; each record can only correspond to one correctly output secret,
so the number of secrets successfully covered does not exceed 2T. So (1 −e)M/ 2L ≤2T,
take the base 2 logarithm of both sides to get equation (6.2).
(iv) Take any s, t ∈I \ {0}. Passed by π on I \ {0}, there is element φ in Aut(N)
such that φ(s) = t.
The predicate is invariant under the relabeling of Aut(N), so
P(N, s) = P(N, φ(s)) = P(N, t); depending on s,t, P is a constant on I \ {0}. Cer-
tification completed.
The three bounds of Theorem 6.2 each have model premises: the logarithmic lower
bound only counts binary coordinate queries; the square root acceleration only holds for
candidate test predictions, which is not equivalent to the cryptographic difficulty of the
standard model; the proposal coverage bound allows suggestions to depend on secrets, and
is a combinatorial bound that holds for any proposal scheme. Writing these three bounds
31
as cross-sections of the main theorem 4 can avoid misinterpreting finite-rank small tables
as deployable cryptosystems.
6.3
Low-rank and rank-6 finite spectra
Exact finite reads for ranks two to six are listed below.
All numbers are jointly
registered by complete enumeration, table-by-table axiom review and accompanying
manuscript recalculation: the total number of labeled tables of ranks two to six is given
by exact enumeration and direct axiom review; the orbits, automorphism groups, gen-
erators, subring lattice and Z2 classification of rank six are given by orbit merging and
class-wise closure calculations; the query depth is given by decision tree dynamic pro-
gramming.
The numbers in the table are Measured readings and do not replace the
preceding general proof.
Theorem 6.3 (Low-rank and rank-six finite spectra, Measured) Let Lr be the
set of legal label tables of rank r.
[Measured]
(i) The number of label tables from rank two to rank six is 2, 6, 22, 132, 1230, and the
number of isomorphic classes is 2, 3, 6, 10, 20. The numbers of rigid label tables from
rank two to rank five are 2, 6, 12, and 72, totaling 92, and there are 10 rigid isomorphism
classes.
(ii) The minimum pure coordinate determination set size of rank four is 6, and the
minimum pure coordinate determination set size is 5 after combining the total weight W;
the minimum pure coordinate determination set size of rank five is 12, and the minimum
pure coordinate determination set size is 8 after combining W, and there are exactly 6
coordinate subsets reaching 8.
(iii) On the six isomorphic classes of rank four, the adaptive coordinate query depths
are 0, 2, 2, 2, 3, 3, and the minimum size of the non-adaptive determination set is 0, 2, 2,
2, 5, 4; on the 10 isomorphic classes of rank five, the adaptive depths are 3, 3, 3, 3, 4, 4,
4, 5, 5, 5, and the minimum non-adaptive size is 3, 3, 3, 3, 6, 4, 5, 6, 6, 6. The adaptive
depth of the three rigid rank five classes is equal to the information lower bound 5.
(iv) Among the 20 isomorphism classes of rank six, the orbital size distribution is
5 (category 2), 20 (category 1), 30 (category 4), 40 (category 3), 60 (category 4), 120
(category 6); the weighted sum of orbitals is equal to 1230; there are only six types of
automorphism groups C1, C2, C3, V4, S3, S4, the corresponding number of classes is 6, 4,
3, 4, 1, 2, the maximum automorphism order is 24, and the sum of Burnside fixed points
is 2400 (20 orbits times |G5| = 120).
(v) Among the 20 classes of rank six, 18 classes are generated by one element, and
the 12th and 20th classes require two elements; there are exactly 3 simple classes, and 17
non-simple classes all contain rank two subrings, and the total number of true subrings
is 47; Z2 The hierarchical space dimension distribution is 0-dimensional 15 classes, 1-
dimensional 4 classes, 2-dimensional 1 class, the only two-dimensional hierarchical class
is class 12, which has 8 subrings, 6 proper subrings and requires two generators. In the
32
rank six labeling table, the single generation class corresponds to 1195 pictures, and the
binary generation class corresponds to 35 pictures.
(vi) For any odd number k, the automorphism group of SU(2)k fusion table is trivial,
with rank k+1, thus giving an infinite rigid legal family of tables of any even rank; among
all tables of rank six, SU(2)5 represents exactly one isomorphism class. It is not the only
rigid class in rank six, but it is the only one. SU(2)5 type table.
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. (i) is reviewed one by one by the precise enumeration and axioms of the four
axioms; the rigidity number is obtained by multiplying the orbit count of | Aut(N)| = 1 by
the orbit size. (ii) The minimum deterministic set is obtained by checking the separability
of all coordinate subsets in increasing sizes; W−The deterministic set is appended with
a total weight column when checking, and the 6 subsets with rank 5 reaching 8 are
listed one by one and checked.
(iii) The query depth is constructed by constructing
the optimal decision tree for all the label tables in the track, and recursively selecting
the coordinates that minimize the maximum depth of the left and right subtrees; the
non-adaptive size is obtained by enumerating the determined set; the information lower
bound ⌈log2 24⌉= 5 gives the reason why three rigid rank five categories reach 5, and the
remaining categories make the track size less than 24 due to automorphism non-triviality,
and the lower bound is reduced accordingly. (iv) The orbital size is calculated class by
class by (r −1)!/ | Aut |; the Burnside identity is P
σ∈G5 |Fix(σ)| = P
N |Stab(N)| =
P
[N] |orbit(N)| · |Stab(N)| = 20 · 120 = 2400; the sum of orbital sizes P
[N] orbit(N) =
1230, the denominators of the two have different meanings and must not be confused;
the automorphism group is identified according to the element order distribution and
group theory type. The six types are trivial, second-order, third-order, Klein quaternary
group, cubic symmetry group and quartic symmetry group. (v) generators are calculated
by multiplicative closures starting from single-element and two-element sets; subrings
are enumerated by multiplicative closure index subsets containing 0; Z2 hierarchies are
obtained by solving the sign consistency of linear equations N k
ij, and the dimensions are
the solution space dimensions. All readings agreed point-to-point with the script output.
(vi) The SU(2)k rigidity of odd k is eliminated by the trace difference exchange of j and
k −j of the fusion matrix N1 and Nk−1, and then the label is fixed point by point along
the path graph distance; since k is any odd number, the rank k + 1 traverses all even
numbers. Rank six SU(2)5 identification is by direct comparison of the fusion matrix
with the table, and uniqueness is given by orbital merging. Certification completed.
Tables 6.1 and 6.2 arrange the above readings into a form that can be directly verified.
Table 6.1 summarizes counts, determination sets, and query depths for ranks two to six;
Table 6.2 gives a summary of rank six orbits and invariant distributions.
33
Table 6.1. Summary of finite spectra from ranks two to six
Rank r
Label
table
number
number of
isomorphic
classes
Rigid
labeling
table
Pure
coordinate
minimum
Union W
minimum
adaptive
depth
non-adaptive size
2
2
2
2
−
−
−
−
3
6
3
6
−
−
−
−
4
22
6
12
6
5
0, 2, 2, 2, 3,
3
0, 2, 2, 2, 5, 4
5
132
10
72
12
8
3, 3, 3, 3, 4,
4, 4, 5, 5, 5
3, 3, 3, 3, 6, 4, 5, 6, 6, 6
6
1230
20
−
−
−
−
−
Table 6.2. Distribution of rank six orbitals and structural invariants
The following is a one-by-one comparison: ”item, distribution or quantity”.
Track size: 5: Category 2; 20: Category 1; 30: Category 4; 40: Category 3; 60:
Category 4; 120: Category 6
Automorphism group types: C1: 6 types; C2: 4 types; C3: 3 types; V4: 4 types; S3: 1
type; S4: 2 types
Generator: unary: 18 categories; binary: 2 categories (categories 12 and 20)
Subring structure: 3 simple classes; 17 non-simple classes all containing rank two
subrings; total number of true subrings 47
Z2 Grading dimensions: 0 dimension: 15 categories; 1 dimension: 4 categories; 2
dimensions: 1 category (12th category)
Class 12 features: Orbital size 30; subrings 8; true subrings 6; binary generation;
unique 2D binning
Tables 6.1 and 6.2 show three boundaries worth remembering. First, the gap between
the number of label tables and the number of isomorphic classes at rank six reaches 61.5
times. Any statement that regards the number of label tables as the number of isomorphic
classes will exaggerate the classification scale; second, the combined total weight W does
indeed reduce the certain set threshold, with rank four reduced from 6 to 5, and rank
five reduced from 12 to 8, but the extent of the reduction is limited, and W cannot be
As a sufficient statistic to replace all coordinates; thirdly, only three rigid classes in the
rank-five query depth reach the information lower bound of 5, and the remaining classes
have smaller orbits due to non-trivial automorphism, and the depth is strictly lower than
5. This shows that the query lower bound must be calculated based on the orbit size
rather than the total number of label tables. Section 7 turns to a final set of questions:
when are these finite structures polynomially computable, when do they host subsets,
and how difficult is it to be isomorphic to a graph.
7
Main Theorem 5: Calculation of Phase Transformation and
Graph Isomorphism Embedding
This chapter writes the question of ”when can it be polynomially calculated and when
does it bear the difficulty of combination” in finite observation as a computational phase
change theorem. The four objects are: partially disclosed legal fusion table completions,
34
weighted trace fibers on diagonal subgroups, unit root evaluation formulas, and fusion
table isomorphisms with generator bases and edge labels. They are arranged under the
same criteria: the size of the public information, the size of the modulus q, and whether
marking is allowed, which determines whether the problem falls on the polynomial side
or the combinatorial difficulty side.
7.1
Main Theorem 5: Determine −search, subset sum and graph isomor-
phism
First fix the three calculation models. First, the fusion table completion model: input
rank r, free coordinate subset S ⊆Cr and its 0/1 assignment, determine whether there
is N ∈Lr consistent with the given assignment, and if so, output a table. Fusion table
verification only needs to check unitary, commutative, self-dual and integer combinations
item by item, and the verification time is O(r5). Second, weighted trace model: input
n, non-negative integer weight w1, . . ., wn, odd prime number q and B ∈{0, . . . , W},
W = P wi, count Ωdiag
n
(q) satisfying P wiDii ≡2B −W mod q of D. Third, the graph
isomorphism model: input two m vertex simple graphs G and H to determine whether
they are isomorphic; the encoded object is a commutative and self-dual fusion table of
rank 2m, equipped with a generating base B and an edge label M. The isomorphism
must maintain 0, N, B, M.
Theorem 7.1 (Main Theorem 5: Computing phase transitions and graph iso-
morphic embeddings, Proved) Let the following ”polynomial time” refer to the clas-
sical deterministic polynomial time of the input scale, unless otherwise noted.
[Proved]
(i) The determination of fusion table completion is equivalent to the search polynomial
time: there is a polynomial-time algorithm that determines whether a partial observation
has a legal completion if and only if there is a polynomial-time algorithm that outputs
a legal completion. More specifically, if the determiner A answers in the worst-case T(r)
steps, then asking A one-free coordinates constructs a completion in O(r3 T(r) + r5)
steps.
(ii) Finite search bound: The total number of legal label tables of rank r is at most
2C(r+1,3) ≤2r3; if the exposed |S| free coordinates are different from each other, the
number of remaining completions is at most 2C(r+1,3)−|S| ≤2r3−|S|. Checking the four
axioms table by table gives a verified upper bound for O(r5), so the completion problem
belongs to NP and the counting completion belongs to #P.
(iii) The weighted trace fiber corresponds exactly to the subset sum: let w ∈Zn
≥0,
W = P wi, q be an odd prime number and q > 2W. Then D = diag(s1, . . . , sn) 7→
{i : si = 1} gives the fiber N(w, B; q) and the subset solution A ⊆{1, . . . , n} satisfying
the bijection of P
i∈A wi = B. Therefore, counting weighted trace fibers is #P-hard, and
determining that they are non-empty is NP-hard; both can be obtained by subset and
instance reduction under randomized Las Vegas reduction, where q takes random odd
primes greater than 2W.
35
(iv) Fast evaluation and pseudo-polynomial degeneration of fixed q: Given q, w and
B, the fiber can be obtained in O(nq) operations by equation (4.10) of Theorem 4.3; if
all B are obtained at the same time, q point discrete Fourier transform can be used in
O(nq + q log q) Completed within. When q is fixed, it is O(n) time for all n and w; when
q = O(W), it is pseudo-polynomial time, which does not contradict the #P difficulty of
(iii).
Compressed embedding of (v) graph isomorphism into labeled fusion tables: Each m
vertex simple graph G can be encoded in O(m2) time as a commutative, self-dual fu-
sion table NG of rank r = 2m, equipped with a generating basis B and an edge label
MG, making graph isomorphism for any two graphs G,H The set of σ 7→φσ corresponds
one-to-one to the set of marked table isomorphisms; in particular, G ∼= H if and only if
(NG, BG, MG) and (NH, BH, MH) are marked isomorphisms. The compressed representa-
tion (write-only bases, addition rules, and edge labels) has an encoding length of O(m2)
and an explicit table length of r3 = 23m. Under the compressed representation, labeled
fusion table isomorphism has a polynomial time algorithm and graph isomorphism has a
polynomial time algorithm; under the explicit table model, the expansion of this encoding
requires exponential time.
What the label preserves.
Isomorphism at the structural level: only fixed isomorphic
classes or orbits, not specific mappings or representative elements. How it is misread.
Read as layer-by-level isomorphism, natural isomorphism, or an isomorphism that can be
written explicitly.
Proof. (i) Necessity: The search algorithm exists if it exists (run the search and check
the output). Sufficiency: Given the determiner A, ask one by one in any fixed order of
the free coordinates ”Set the current coordinates to 0 and keep the previously determined
coordinates, whether there is completion”; if the answer is yes, keep 0, otherwise set 1.
By induction, the current partial assignment can always be completed. After processing
C(r + 1, 3) coordinates, a full assignment is obtained; the last ”yes” answer of the de-
terminer indicates that the full assignment corresponds to the legal table. The number
of queries is at most C(r + 1, 3) ≤r3, and each time is at most T(r) steps. Finally, the
table is verified O(r5), and the total number of steps is O(r3T(r) + r5).
(ii) Each of the free coordinates takes 0 or 1, totaling C(r + 1, 3), so all candidates
are at most 2C(r+1,3); when |S| free coordinates have been disclosed, these bits are fixed,
and the remaining candidates are at most 2C(r+1,3)−|S|. Because C(r + 1, 3) ≤r3, it is
bounded. When verifying the four axioms, unitary, commutative and self-dual checks
O(r3) items; integer combination compares r4 quadruples item by item to compare the
sum of two lengths r, O(r5); when all candidates are enumerated at the same time, the
total time of table-by-table verification is 2r3 · O(r5), which is much larger than that of a
single table O(r5); Here we only advocate that the completed NP belongs to the property
and verification bounds, but do not advocate the enumeration of the polynomial itself.
(iii) The map D 7→A = {i : si = 1} is a bijection of Ωdiag
n
(q) and {0, 1}n. From
q > 2W, the difference between P wiDii = 2 P
i∈A wi −W and 2B −W falls within
(−q, q), modulo q is equal if and only if the integers are equal, that is, P
i∈A wi = B. The
36
subset sum count is #P complete, and the decision is NP complete; starting from any
subset and instance (w, B), taking a random odd prime number q > 2W and calculating
B results in a polynomial-time (in number of input digits) reduction; if you need Las
Vegas determinism, you can try the primes one by one and try again if the verification
fails. Therefore, two difficulty conclusions are established.
(iv) Based on the Fourier expansion of Theorem 4.3, each item needs to calculate
n factors and an exponent, a total of O(nq); the value of all B is the inverse Fourier
transform of the vector with length q on the cyclic group, which is completed by using
the fast Fourier transform O(q log q) plus O(nq) to calculate the product one by one.
When q is part of the input, is O(nq) a polynomial of the input scale: No, the value of q
can grow exponentially with W. At this time, according to the value O(nq) and O(nW)
are both pseudo-polynomials; it is linear time only when q is fixed (or q is given in unary
encoding). This does not conflict with (iii), since #P difficulty is measured as a binary
input.
(v) is encoded as follows. Given a m vertex graph G, take V = F m
2 , the label set is
2m elements of V , the identity element is 0; the fixed standard basis B = {b1, . . . , bm}.
Define the fusion coefficient NG(x, y, z) = 1 if and only if x + y = z. From the unitary,
commutative, self-duality (x + y = z is equivalent to x + z = y) and associativity of
F2 addition, NG is a commutative and self-dual fusion table. The edge label is MG =
{{bi, bj} : {i, j} ∈E(G)}; the generating basis is B. If σ is a graph isomorphism G →H,
let the generating basis of H be B′ = {b′1, . . . , b′m}, let φσ(bi) = b′σ(i) and F2 linearly
extend to V ; then φσ(x + y) = φσ(x) + φσ(y), so N is maintained; it sends B to B′ and
MG to MH, so it is a marked table isomorphism. Conversely, let φ be a marked table
isomorphism. For any x, y, NG(x, y, x + y) = 1, so NH(φx, φy, φ(x + y)) = 1, that is,
φx + φy = φ(x + y), so φ is a linear isomorphism of F2. From φ(B) = B′ and B is a
basis, there is a unique permutation σ such that φ(bi) = b′σ(i), φ is φσ; the edge labeling
condition φ(MG) = MH is equivalent to σ preserves edges, so σ is a graph isomorphism.
The two directions are inverse to each other, giving a bijection of the set. The compression
description only needs to write m basis vectors and at most C(m, 2) edges, O(m2) bits;
the explicit table must list r3 = (2m)3 = 23m triples. Therefore polynomial algorithms
under the compressed model can directly determine graph isomorphism, while the scale
of explicit table input is itself exponential. Certification completed.
The computational phase transition of Theorem 7.1 is not a slogan of ”hard or easy”,
but three behaviors of the same object under different encodings and parameters: linear
when the number of weights is small and q is fixed; pseudo-polynomial when q = O(W);
fiber counting is #P hard when the input is binary. Table 7.1 presents the three scenarios
side by side.
37
Table 7.1. Calculated phase transitions with limited observations
object or
parameter
algorithm or difficulty
time or reduction
evidence
Fixed q, input n,w
O(nq) accurate counting
O(n) Each right
Theorem 4.3, 7.1(iv)
q = O(W)
pseudopolynomial
O(nW)
Theorem 4.3, 7.1(iv)
q > 2W, binary input
#P difficult, NP difficult
Randomized Las Vegas
subsetting and reduction
Theorem 7.1(iii)
q > 2W, counting
#P Difficult
Subset and count reduction
Theorem 7.1(iii)
Fusion table
completion
Determination and search equivalence
O(r3T + r5)
Theorem 7.1 (i)
Total number of
candidates
≤2C(r+1,3)
Check table by table O(r5)
Theorem 7.1(ii)
Graph isomorphism to
labeled fusion table
Compressed Representation Polynomial
Time Embedding
Compressed O(m2),
explicit 23m
Theorem 7.1 (v)
This chapter does not write about graph isomorphic embeddings as standard model
cryptographic difficulties, nor does it write fast formulas for fixing q as polynomial algo-
rithms for binary inputs. Section 8 locates each core conclusion from A to L to five main
theorems, and gives a covering proof.
8
series covering theorem
Below, the core conclusions of the twelve articles in the series A to L are connected to
the five main theorems one by one. Coverage does not refer to each conclusion as a black
box, but points out that each conclusion is a special case of which main theorem under
which parameters, which section or which finite evaluation. For the arbitrary parameter
conclusion of the handwritten proof, the substituted parameters are given in the table;
for the finite enumeration conclusion, the rank and prime range are given in the table;
for the conclusion within the model, the model assumptions are given in the table.
Theorem 8.1 (Series Covering Theorem, Proved) All the core structural conclu-
sions of the series A to L are the main theorem one (theorem 3.2) and its corollaries 3.4,
3.5, the main theorem two (theorem 4.1) and its corollaries 4.2, 4.3, the main theorem
three (theorem 5.1) and its minor order table 5.2, the main theorem four (theorem 5.2)
6.1) and its corollaries 6.2 and 6.3, parameter substitution, cross-section restriction or fi-
nite evaluation of the main theorem five (Theorem 7.1). The item-by-item correspondence
is shown in Table 8.1.
[Proved]
What the label preserves. Which one is established under the set of pre-assumptions of
the ”8 Series Covering Theorem” How it is misread. Remove the pre-assumptions and
treat it as an unconditional conclusion.
38
Table 8.1. Unified coverage of the core conclusions of the series A to L
Chapter
Core structure conclusion
Main theorem substitution
Parameter, section or
limited range
A
Completion judgment −search self-reduction; finite rigid
search bound; single-label invariant predicate trivial; rank
two and three classification
Theorem 7.1 (i) (ii); Theorem
6.2 (iv); Theorem 6.3 (i)
Free coordinates S ⊆Cr;
M = 2, 6; π are transferred
on non-units
B
Ω2 counting and first line completion; Fibonacci and Ising
modulo data checking; Verlinde reconstruction
Theorem 4.1, 4.2; finite table
section of Theorem 6.1
q, n = 2; the first line v is
the unit vector
C
The Garside structure and central quotient of B3; the Burau
image order of t = 2
Proposition 5.1; Theorem 5.1,
5.2
t = 2, p ≥13; p = 3, 5, 7, 11
small order table
D
Ω2, Ω3 counting; coordinate determination set; first row fiber
and trace distribution
Theorem 4.1, 4.2; Theorem
3.1, 3.4
n = 2, 3; v is a unit vector
E
Free coordinates C(r + 1, 3); rank two to four classification;
rank four definite set and query
Theorem 6.1 (i) (ii); Theorem
6.3 (i) (ii) (iii)
r = 2, 3, 4; coordinate
subset and W
F
General rank counting; first row rule of thirds; fixed space
and trace distribution; t = 2 image order
Theorem 4.1, 4.2; Theorem
5.1, 5.2
Any odd prime power q,
n ≥1; t = 2
G
General rank count; first line; t = 2 image order; rank five
enumeration
Theorem 4.1, 4.2; Theorem
5.1; Theorem 6.3 (i)
Any q,n;r = 5
H
Weighted traces NP and #P; unit root formulas; graph
isomorphic embeddings; queries, quanta, and suggestion
bounds
Theorem 7.1(iii)(iv)(v);
Theorem 4.3; Theorem 6.2
q > 2W ; q fixed; L, T , M; G
rank 2m encoding
I
Mixed observations; parameterized Burau; SU(2) odd
rigidity; rank four and five thresholds
Theorem 3.2, 3.4; Theorem
5.1, 5.2; Theorem 6.3(ii)(vi)
Missing diagonals K; r ≥7
and r ≤6; ranks 4, 5; k is
an odd number
J
Amplitude decomposition; arbitrary omission criterion;
three-coordinate classification; distance boundary; SU(2) full
parameters
Theorem 3.1, 3.2, 3.4, 3.5;
Theorem 6.3(vi)
Any K; no more than 3
omissions; dscalar and d∆;
k ≥1
K
Four-coordinate thresholds; distances; rank-six complete
enumerations and invariants
Theorem 3.4, 3.5; Theorem 6.3
(i) (iv) (v)
The missing number is
4;p = 3 and p ≥5;r = 6
L
Block spectrum master theorem; modulo five, seven and 11
to 97 thresholds; distance; rank six invariant
Theorem 3.2 −3.5; Theorem
6.3 (i) (iv) (v)
p = 5 of m ≤8; p = 7 of
m = 5, 6; 11 ≤p ≤97; r = 6
Proof. Line-by-line checklist 8.1. For row A: the partial public completion is exactly the
fusion table model of Theorem 7.1(i), the candidate number bound is (ii), the single-
label invariant predicate triviality is given by Theorem 6.2(iv), the counts 2, 6 and class
numbers 2, 3 of ranks two and three are the values of Theorem 6.3 (i) in r = 2, 3.
For row B: Ω2 The count is the value of Theorem 4.1(iv) in n = 2; the first row is
completed by the rule of thirds of (iii); the modular data check is a direct axiomatic
review of finite tables. For C row: Garside normal form, central quotient and pure braid
group are given by Proposition 5.1; t = 2 The third main theorem gives the image order
p(p2 −1)r of p ≥13, and the small prime number of r ≤6 is given by Table 5.1. For
D rows: n = 2, the count of 3 and the fixed spatial distribution are the low-dimensional
formulas of Theorem 4.2; the coordinate determination set is the block decomposition
of Theorem 3.1 in |K| ≤3. For the E row: the free coordinate count and the orbit −
stable subformula (6.1) are given by Theorem 6.1; the rank four definite set and the query
depth are given by Theorem 6.3(ii)(iii). For lines F, G: the count of any q,n and the
trichotomy of the first line are direct substitutions of Theorems 4.1 and 4.2; the image
order of t = 2 is given by Theorem 5.1 in r ≥7 and Theorem 5.2 in r ≤6; the rank-five
enumeration is Theorem 6.3 (i). For the H row: Theorem 7.1(iii) gives the NP and
#P difficulty, (iv) gives the O(nq) evaluation, Theorem 4.3 gives the unit root identity,
Theorem 7.1 (v) gives the graph isomorphic embedding, Theorem 6.2 gives the query,
quantum and suggestion bounds.
For rows I, J, K, L: The threshold and distance
tables of Main Theorem 1 and Theorem 3.4, 3.5 cover mixed observations, amplitude
decomposition, three coordinates, four coordinates, modulo five, modulo seven and finite
readings from 11 to 97 item by item; Main Theorem 3 covers parameterization Burau
and SU(2) Rigidity; Main Theorem 4 and Theorem 6.3 cover counts, determinate sets,
39
queries and invariants of ranks 4 to 6. The parameters and cross-sections in each row
are consistent with those listed in the table, and no row relies on unlisted assumptions.
Certification completed.
The function of the coverage table is to turn ”unifications” into testable correspon-
dences: the fifteen numbered theorems are not fifteen parallel conclusions, but five general
structures plus ten supporting sections; the statements A to L each fall within these sec-
tions. Section 9 below lists the boundaries that are still open to avoid misinterpreting
coverage relationships as indicating that all issues are closed.
9
Boundaries, open questions and conclusions
The results of this article have clear boundaries of applicability. First, all block de-
compositions and defect spectra on the matrix side only hold for odd prime numbers p;
p = 2 The factor 2 in the time difference vector is irreversible, and the decomposition
of the orthogonal group and the symmetric orthogonal matrix needs to be established
separately. Second, the Burau image classification only deals with the image of the re-
duced representation of the three-strand braid on the prime field, and does not involve
the fidelity of the high number of strands Burau representation on the integer ring, nor
does it consider the group image structure as the cryptographic difficulty of the standard
model. Third, the fusion table only handles legal tables that satisfy the four axioms of
unitary, commutative, self-dual and integer combination. It does not check the category
realizability of F−symbols, nor does it write finite enumeration readings as theorems for
all ranks. Fourth, the complexity conclusions all come with models: weighted trace diffi-
culty is computed as binary input with randomized Las Vegas reduction, O(nq) for fixed
q is computed as numerical q, query and quantum lower bounds hold within candidate
test models or black-box models, graph isomorphism embeddings only give compressed
representation embeddings with labeled fusion tables.
There are still three sets of open questions within the above boundaries. The first set
is the complete spectrum for missing coordinate thresholds: p ≥5 and |K| ≥5, given
the exact value of m ≤8 for p = 5, the exact value of m = 5 for p = 7, the exact value
of 6, the two-line witness of m = 5 for 11 ≤p ≤97, and the general lower bound The
precise thresholds for mp(K) ≥2 and upper bounds |K|; p ≥101 for m = 5, p ≥7
and m ≥7, as well as general p, general K are still undetermined. The block spectrum
criterion of Theorem 3.2 unifies these thresholds into a finite set problem, but the set size
grows exponentially with |K|, requiring new symmetry reductions or higher-dimensional
versions of quadratic eigenproduct sets.
The second set is the exact distance for scalar channels only: Theorem 3.2 writes the
full-fiber scalar distance exactly as ΛK(W), Theorem 3.5 gives a signed subset of the
diagonal subcode distance and a low-dimensional complete bound with a formula equal
to both; but for n ≥4, p ≥7 general n with weights, dscalar(W) The relationship with
d∆(W) is only known as dscalar ≤d∆≤ℓ, and the necessary and sufficient conditions
for the establishment of the equal sign have not yet been classified. The third group is
40
the full classification of fusion tables of rank seven and above and the Burau high-strand
number generalization: the number of free coordinates of rank seven is 56, the candidate
space is 256, direct complete enumeration is no longer an affordable proof; this article does
not give a conclusion whether high-strand Burau images are still classified by a limited
number of parameters.
In the closed part, this article gives five unified main theorems and ten supporting the-
orems, for a total of fifteen numbered theorems. The first theorem (Theorem 3.2) unifies
the observed injectivity, scalar distance and the number of minimum functional functions
into a non-zero linear mapping on the defect cluster ∆K, and gives the dimension barrier
and the upper bound of the projective union; the second main theorem (Theorem 4.1)
unifies the symmetric orthogonal matrix count, first row fiber, fixed space and trace dis-
tribution into a stable subcount, Theorem 4.3 Write the weighted trace fibers as unit root
Fourier coefficients; the main theorem three (Theorem 5.1) unifies the three-strand braid
reduced Burau image into a Dickson bisection and r ≤6 six-line table; the main theorem
four (theorem 6.1) unifies the orbit, definite set, query depth and suggestion bound of
the legal fusion table into a finite group action and a decision tree, theorem 6.3 lists all
registered readings from rank two to rank six; the main theorem five (theorem 5) 7.1)
Unify completion judgment −search, weighted trace difficulty, fixed q fast evaluation and
graph isomorphism embedding into computational phase changes. Theorem 8.1 Locate
the core conclusions of A to L to these main theorems one by one.
The conclusion can be summarized in one sentence: The fifteen types of non-trivial
conclusions from A to L are not a collection of techniques that have nothing to do
with each other, but are cross-sections of five general structures under finite parameters.
The defect spectrum is responsible for ”what cannot be seen”, the orthogonal fiber is
responsible for ”how much is left”, the Dickson bisection is responsible for ”which image
group is”, the orbit−decision tree is responsible for ”how many times to ask”, and the
calculated phase change is responsible for ”when can it be calculated”. Four sets of finite
readings −−modulo five threshold m ≤7 of 1, 1, 2, 2, 3, 3, 4 and m = 8 of 4 ≤d5(8) ≤5,
modulo seven five and six coordinates are 3, two rows of witnesses of twenty-one prime
numbers from 11 to 97, and 1230 tables of rank six, 20 Individual classes and six-type
automorphisms −−provide recomputable anchor points for five general structures. Each
set of anchor points is simultaneously marked with the applicable boundaries of the
corresponding proof, so that the conclusion is both verifiable and does not exceed the
boundaries.
The duplicates, reading ledgers and hashes of this article are concentrated in Appendix
H: Each row of Table H.1 corresponds to one of the numbered statements above, and
Table H.2 gives the first twelve digits of SHA256 of the two documents. Any assertions
not included in the table are not within the scope of the recalculation and are not based
on the results of the recalculation.
Ledger and consistency check
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendices; the labels only take the three values
of certification, measurement, and program. The number of rows in Table 1 is equal to the
41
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
Theorem 3.1
Let q be an odd prime
power, n ≥2, A be a
symmetric zero diagonal
matrix, and there exists
a diagonal vector x such
that D . . .
Certified
Exact block
decomposition of
fixed off-diagonal
layers
The meaning of preservation: the existence of the object
under given assumptions; existence itself does not contain
constructability and uniqueness/easily misread as: read as
explicitly constructible, computable or unique.
Theorem 3.2
Let p be an odd prime
number, n ≥2, K ⊆
{1, . . . , n} is non-empty,
W ∈Fℓ×n
p
.
Certified
First principal
theorem:
Projection
duality of defect
spectrum−
Preserved meaning: Conditional sentence: The conclusion is
only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
Theorem 3.3
Suppose p is an odd
prime number, K ⊆
{1, . . . , n} is not empty,
V = FK
p .
Certified
Two dual
boundaries of
defective clusters
Preserved meaning: Conditional sentence: The conclusion is
only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
Theorem 3.4
Let p be an odd prime
number, n ≥2, K ⊆
{1, . . . , n} be the
missing diagonal set
Certified
Mixed
Observations,
Missing
Thresholds and
Mode Five Phase
Changes
Preserved meaning: Conditional sentence: The conclusion is
only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
Theorem 3.5
Let p be an odd prime
number, n ≥2, K ⊆
{1, . . . , n} is not empty,
W ∈Fℓ×n
p
Certified
The bounds of
scalar distance
and diagonal
distance
Preserved meaning: Conditional sentence: The conclusion is
only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
Lemma 4.1
Let V be a m-
dimensional non-
degenerate symmetric
space, the discriminant
δ ∈{±1}, χ = χq.
Certified
Orthogonal
group order and
stabilizer formula
Preserved meaning: Conditional sentence: The conclusion is
only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
42
Table 1 Ledger (part 2)
No.
statement
label
section
Caliber
Theorem 4.1
Let q be an odd prime
power, n ≥1, V = Fqn
take the standard form.
Certified
Main Theorem 2:
Orthogonal Fiber
Decomposition
and Counting
Preserved meaning: precise counting or structural
description of finite objects: numerical values are
determined by clear parameters, without assertions of
computational difficulty/easily misinterpreted as: reading
counting formulas as proofs of difficulty, or reading
asymptotic conditions as numerical approximations of
small parameters
Theorem 4.2
Let q be an odd prime
power, n ≥1.
Certified
The first row of
thirds and trace
distribution
Preserved meaning: Conditional sentence: The conclusion
is only valid within the scope of the stated premise. Once
the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is
invalid.
Theorem 4.3
Let n
≥
1, w
=
(w1, . . . , wn) ∈Zn
≥0,
W = P wi, q . . .
Certified
Fourier−
convolution
identity of
weighted trace
Preserved meaning: Conditional sentence: The conclusion
is only valid within the scope of the stated premise. Once
the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is
invalid.
Theorem 5.1
Let p be an odd prime
number, t ∈Fp×, r =
ordp(−t) ≥7, χp be a
quadratic feature.
Certified
Dickson’s
bisection and
large-order
unified formulas
Preserved meaning: Conditional sentence: The conclusion
is only valid within the scope of the stated premise. Once
the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is
invalid.
Theorem 5.2
Let p be an odd prime
number, t ∈Fp×, r =
ordp(−t) ∈{1, 2, 3, 4, 5 . . .
Certified
Small-order
exceptions and
B3 group theory
base
Preserved meaning: Conditional sentence: The conclusion
is only valid within the scope of the stated premise. Once
the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is
invalid.
Proposition 5.1
Three-strand braid group
B3 = ⟨σ1, σ2σ1σ2σ1 =
σ2σ1σ2⟩. . .
Certified
Small-order
exceptions and
B3 group theory
base
The meaning of preservation: The branch established under
the set of pre-assumptions of ”5.2 Small-order Exceptions
and B3 Group Theory Base” can easily be misinterpreted
as: removing the pre-assumptions and treating it as an
unconditional conclusion.
43
Table 1 Ledger (part 3)
No.
statement
label
section
Caliber
Theorem 6.1
Let r ≥2.
Certified
Main Theorem 4:
Orbital −Stabilizer
−Decision Tree
Preserved meaning: Conditional sentence: The conclusion
is only valid within the scope of the stated premise. Once
the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is
invalid.
Theorem 6.2
Let the track size
M ≥2
Certified
Query lower bounds,
quantum separations
and suggestion
coverage
The meaning of preservation: a conclusion with clear
applicable conditions: it is only valid within the range
of the model and parameters. It is not automatically
inherited beyond this range/can be easily misread as:
read as an unconditional assertion that is true for all
models, or read the lower bound as an exact value.
Theorem 6.3
Let Lr be the set of
legal label tables of
rank r
Measurement
Low rank and rank
six finite spectra
Preserved meaning: Conditional sentence: The conclusion
is only valid within the scope of the stated premise. Once
the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is
invalid.
Theorem 7.1
Let the following
”polynomial time”
refer to the classical
deterministic
polynomial time
of the input scale,
unless otherwise
noted
Certified
Main Theorem 5:
Determine −search,
subset sum and
graph isomorphism
Preserved meaning: Isomorphism at the structural level:
only fixes the isomorphism class or orbit, not the specific
mapping or representative element/Easy to be misread:
read as layer-by-layer isomorphism, natural isomorphism
or isomorphism that can be written explicitly.
Theorem 8.1
All the core
structural conclusions
of the series A to L
are the main theorem
one (Theorem 3.2)
and its corollary 3 . . .
Certified
Series covering
theorem
Preserved meaning: The one that holds true under
the set of pre-assumptions of the ”8 Series Covering
Theorem” can easily be misinterpreted as: removing
the pre-assumptions and treating it as an unconditional
conclusion.
Theorem D.1
Let p ≡3 mod 4 be
an odd prime and
p ≥19.
Certified
Appendix D
Supplementary
proof: Quadratic
characteristic
product and
Preserved meaning: Conditional sentence: The conclusion
is only valid within the scope of the stated premise. Once
the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is
invalid.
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
File: recheck −QRU.py; content: This recalculation script; SHA256 first twelve digits:
66ea5478e27b. File: readings−QRU.csv; content: This article reads the ledger; SHA256
first twelve digits: a076505df523.
Table 1 has 18 rows in total: certified 17, measurement 1, program 0. The six items
in Table 2 are checked one by one on the final document, and the result column only
indicates pass or fail, not the degree. The two files are submitted with the manuscript
44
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
[1] E. Artin. Theory of braids. Annals of Mathematics, 48(1):101–126, 1947.
[2] F. A. Garside. The braid group and other groups. Quarterly Journal of Mathematics,
20(1):235–254, 1969.
[3] J. S. Birman. Braids, Links, and Mapping Class Groups. Princeton University Press,
1974.
[4] V. F. R. Jones. Hecke algebra representations of braid groups and link polynomials.
Annals of Mathematics, 126(2):335–388, 1987.
[5] C. Kassel. Quantum Groups. Springer, 1995.
[6] B. Bakalov and A. Kirillov. Lectures on Tensor Categories and Modular Functors.
American Mathematical Society, 2001.
[7] L. E. Dickson. Linear Groups, with an Exposition of the Galois Field Theory. Teub-
ner, 1901.
[8] R. Lidl and H. Niederreiter. Finite Fields. Cambridge University Press, 2nd edition,
2006.
[9] L. K. Grover. A fast quantum mechanical algorithm for database search. In Proceed-
ings of the 28th Annual ACM Symposium on Theory of Computing, pages 212–219,
1996.
45
[10] C. H. Bennett, E. Bernstein, G. Brassard, and U. Vazirani. Strengths and weaknesses
of quantum computing. SIAM Journal on Computing, 26(5):1510–1523, 1997.
[11] Reshetikhin N, Turaev V. Ribbon graphs and their invariants derived from quan-
tum groups. Communications in Mathematical Physics, 1990, 127(1): 1-26. DOI:
10.1007/BF02096491.
[12] Zhou C, Zhou Z. Rigid Fusion Cryptography A: A Post-Quantum Public-Key Cryp-
tographic Framework Based on Fusion Categories and Ocneanu Rigidity. Zenodo,
2026. https://doi.org/10.5281/zenodo.25584973.
[13] Zhou C, Zhou Z. Rigid Fusion Cryptography B: Modular Data Cryptography—A
Security Framework Based on the Topological Spectral Rigidity of the S-Matrix and
T-Matrix. Zenodo, 2026. https://doi.org/10.5281/zenodo.25585164.
[14] Zhou C, Zhou Z. Rigid Fusion Cryptography C: Anyon Cryptography—A Security
Framework Based on Non-Abelian Braiding and Topological Quantum Computation.
Zenodo, 2026. https://doi.org/10.5281/zenodo.25585225.
[15] Zhou C, Zhou Z. Rigid Fusion Cryptography D: Public Coordinate Fibres and Mini-
mal Determining Sets of Symmetric Orthogonal Matrices over Finite Fields. Zenodo,
2026. https://doi.org/10.5281/zenodo.25586084.
[16] Zhou C, Zhou Z. Rigid Fusion Cryptography E: Complete Classification of Low-Rank
Commutative Self-Dual Fusion Tables and Candidate Compression. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25586291.
[17] Zhou C, Zhou Z. Rigid Fusion Cryptography F: Fibre Counts of Finite Observations
and the Exact Structure of the Burau Image. Zenodo, 2026. https://doi.org/10.
5281/zenodo.25586489.
[18] Zhou C, Zhou Z. Rigid Fusion Cryptography G: Fibre Counts of Finite Observations,
Public Coordinates and the Exact Structure of the Burau Image. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25617128.
[19] Zhou C, Zhou Z. Rigid Fusion Cryptography H: Fibre Embeddings, Marked Fusion-
Table Isomorphism and Lower Bounds for Three Attack Models. Zenodo, 2026.
https://doi.org/10.5281/zenodo.25617304.
[20] Zhou C, Zhou Z. Rigid Fusion Cryptography I: Mixed Observations, Parametric
Burau Images and Rigid Table Boundaries. Zenodo, 2026. https://doi.org/10.
5281/zenodo.25671562.
[21] Zhou C, Zhou Z. Rigid Fusion Cryptography J: Amplitude Decomposition, Three-
Coordinate Thresholds and Rank-Six Boundaries. Zenodo, 2026. https://doi.org/
10.5281/zenodo.25672035.
[22] Zhou C, Zhou Z. Rigid Fusion Cryptography K: Four-Coordinate Thresholds, Dis-
tance Boundaries and Complete Rank-Six Classification. Zenodo, 2026. https:
//doi.org/10.5281/zenodo.25672519.
46
[23] Zhou C, Zhou Z. Rigid Fusion Cryptography L: Unified Block-Spectrum Criteria,
Five-Coordinate Phase Transitions and Rank-Six Fusion-Ring Invariants. Zenodo,
2026. https://doi.org/10.5281/zenodo.25672941.
47
Appendix A Recalculated readings, environments and hashes
This appendix lists the limited readings, operating environment and file hashes re-
viewed by the accompanying script in the main text for item-by-item verification. The
copies of the calculations included with the manuscript are recheck −QRU.py and
readings −QRU.csv, both of which are Python 3 pure standard library implementa-
tions: power modules of integers, enumerations on finite fields, matrix multiplication,
set and dictionary operations; no random numbers, no external solver calls, and no net-
working. Script review Ω2/ Ω3 counts, first row feature space distribution of n = 2, five
sets of Burau orders for t = 2, modulo five thresholds, 21 two-row witnesses from 11
to 97, diagonal full distance minimum primes, low-rank fusion table with SU(2)k finite
spectrum, and Cp · Cp Bad prime scan. The complete classification readings of 1230 ta-
bles, 20 classes, 140050 row spaces of module 7 and 411 projective defects of rank six are
registered according to the enumeration records in the main text and appendix G. The
accompanying script does not rerun these full enumerations.
A.1 Eight items of machine inspection and judgment criteria
Table A.1. Eight items of machine inspection, input range, output reading and judgment
Project
input range
Output reading
Judgment
Orthogonal matrix
count
q = 3, 5, 7, n = 2,
3
|Ω2| = 6, 6, 10; |Ω3| = 20, 52, 100
Pass
n = 2 The first
row of feature space
distribution
q = 3, 5
The distributions are all {0 : 1, 1 : 4, 2 : 1}
Pass
Burau image order
(t = 2)
p = 3, 5, 7, 11, 13
Image order 24, 96, 42, 600, 26,208
Pass
Modulo five threshold
and modulo seven
parameters
p = 5,m = 1 to
8;p = 7
m ≤7: 1,1,2,2,3,3,4; m = 8: 4 ≤d5(8) ≤5; C7 = {2, 5}
Pass
11 to 97 Two Lines of
Testimony
21 prime
numbers,|K| = 5
21 2 × 5 weight matrices pass through all admissible block families one by
one
Pass
Low-rank fusion table
with SU(2)k
Rank 2 to 5;
k = 1 to 8
Tables 2, 6, 22, 132; classes 2, 3, 6, 10; automorphism numbers
1,1,1,2,1,2,1,2
Pass
Minimum prime
number with full
diagonal distance
n = 1 to 8
3, 5, 11, 17, 37, 67, 131, 257; 8/8 symbols and differences
Pass
Cp · Cp covers bad
primes
7 ≤p ≤499 and
p ≡3 mod 4
Bad prime numbers are exactly 7 and 11
Pass
The criterion for ”passing” in Table A.1 is integer equality or set equality, not statistical
significance. The enumeration of orthogonal matrices directly traverses qn2 matrices and
filters by ST = S and S2 = I; the feature space distribution of the first row is counted
according to rank(S −I); the Burau image order is generated by matrix product closure
to generate subgroups and compare orders; the modular five threshold is determined by
the finite field F5 Column vector separation set check on; witnesses 11 to 97 check all
admissible block families one by one; low-rank fusion table with SU(2)k is given by legal
mask enumeration, Sr track merging and label permutation check. Module 7’s 140050
row spaces, 411 projective defects and rank 6’s 1230 tables belong to the larger complete
enumeration classification record, registered according to Appendix G, and do not pretend
to be recalculated with the manuscript script.
A.2 File Hash
Table A.2. SHA −256 of the accompanying copy and reading ledger
The following compares the byte count and SHA−256 of the two documents attached
48
to the manuscript one by one.
recheck −QRU.py; 24129; 66ea5478
allowbreak e27b68da
allowbreak 555f3529
allowbreak bec2d24f
allowbreak 53fa3fd2
allowbreak 06175671
allowbreak b6b02ca0
allowbreak 6b38be06
readings −QRU.csv; 1713; a076505d
allowbreak f523d349
allowbreak 69fe09f2
allowbreak dbd382e4
allowbreak 05f67aef
allowbreak 62b202eb
allowbreak 7ab85be5
allowbreak c7a18dc0
The hash of Table A.2 is calculated directly from the bytes of the two accompanying
files in the current directory; any reader can recalculate the same algorithm and check it
word for word. Rank six classification and modular seven complete enumeration readings
not covered by the script are registered according to the complete enumeration record in
the text table and appendix G, and are not output as scripts.
A.3 The demarcation between handwritten proofs and limited readings
Among the fifteen numbered theorems in the text, Theorems 3.1 to 3.5, 4.1 to 4.3, 5.1,
5.2, 6.1, 6.2, 7.1 and 8.1 contain handwritten proofs; the finite reading of Theorem 6.3
and the small prime number row of Theorem 5.2 are reviewed by complete enumeration.
The six machine checks in Table A.1 only check limited readings and structural identi-
ties, and do not use enumeration to replace the proof of any parameters. For propositions
marked with ”Proved” in the text, their proofs only use finite field linear algebra, orthog-
onal spaces, finite group theory, decision trees or reductions; for readings marked with
”Measured”, their scope is limited to the ranks and prime numbers listed in the table.
The two are separated item by item in Table B.1.
Appendix B Proof dependencies and status of the fifteen num-
bered theorems
Table B.1 lists the proof dependencies, status and review points of the fifteen numbered
theorems. The dependency column only lists directly used theorems or tools; the review
points column describes the most error-prone links in the proof. All entries have been
checked one by one and no blanks are left.
49
Table B.1. Dependencies, status and review points of numbering theorem
No.
Depend on
Status
Points to review
Theorem 3.1
Symmetric orthogonal
equations, graph
connectivity branches
Proved
s = 0 Degenerate branches are classified into single-point blocks
Theorem 3.2
Theorem 3.1, Finite Field
Linear Algebra
Proved
Factor 2 is invertible; ker W ∩∆K =empty set
Theorem 3.3
Linear subspace
dimensions, union bounds
Proved
Kernel dimension and projection probability p−ℓ
Theorem 3.4
Theorem 3.1, 3.2,
3.3, three-coordinate
classification
Proved and
Measured
Modulo five 8-grid; modulo seven 140050 canonical form full sieve; 21 prime
numbers
Theorem 3.5
Theorem 3.2. Definition of
diagonal subcode
Proved
p = 7 three lines; p ≥11 two lines; binary threshold
Theorem 4.1
Witt’s lemma, orbital −
stabilizer
Proved
The first column of three branches; n = 2, 3, 4 expand
Theorem 4.2
Theorem 4.1, trace linearity
Proved
V+ discriminant self-pairing; A2 formula
Theorem 4.3
Unit root orthogonality,
product expansion
Proved
q > 2W is congruent and equivalent integers are equal
Theorem 5.1
Dickson classification, SL2
perfection
Proved
Borel exclusion; scalar kernel 2r and r
Theorem 5.2
Triangular group relations,
commutator calculations
Proved and
Measured
Group order and kernel from r = 1 to 6; small prime closure
Theorem 6.1
Orbital −stabilizer,
number of decision leaves
Proved
Free coordinates C(r + 1, 3); W −determined set
Theorem 6.2
Decision Tree, Grover,
BBBV, Suggestion Count
Proved
L + T ≥log2((1 −e)M); single-label invariant predicate
Theorem 6.3
Complete enumeration,
orbit merging, closure
calculation
Measured
2, 6, 22, 132, 1230; 20 categories; 47 true son rings
Theorem 7.1
Autoreduction, subset sum,
Fourier, graph coding
Proved
Verification O(r5); q > 2W ; Graph encoding bidirectional
Theorem 8.1
Theorems 3.2 to 7.1
Proved
Table 8.1 Line-by-line parameter correspondence
The three dependencies need to be explained separately. First, p = 5, p = 7 and lines
11 to 97 of Theorem 3.4 rely on finite enumeration, but p = 3 and the general lines of
four-coordinate and three-coordinate are handwritten proofs; the two kinds of evidence
within the same number are segmented by parameters. Second, the six-row group order
of Theorem 5.2 is given by triangular group relations and commutator calculations, and
the rows of small prime numbers are checked by closure enumeration; each row of Ta-
ble 5.1 lists both the handwritten structure and the enumeration check. Third, the 20
classes, orbits, and invariants of Theorem 6.3 are all finite readings, and the proof is not
handwritten item by item, but complete enumeration and axiom review; the text does
not use this type of readings for any inductive step of universal propositions.
Appendix C Symbols, terminology and reading paths
This appendix provides a unified explanation of the main symbols in the full text and
three reading paths. In Table C.1, ”first occurrence” refers to the chapter in which it
is defined or first used, and ”association theorem” refers to the numbered theorem that
mainly uses this symbol.
50
Table C.1. Main symbols, terms and related theorems
symbol or term
meaning
first
appearance
correlation
theorem
q, p
odd prime power; odd prime number
2.1, 2.2
Theorems 3.1 to
3.5, 4.1
Ωn(q)
Set of symmetric orthogonal matrices on Fq
2.1
Theorem 3.1, 4.1
En, On, Dn
Upper triangular, off-diagonal, diagonal coordinate sets
2.1
Theorem 3.1, 3.2
K, mp(K)
Missing diagonal sets; minimum number of functional functions
2.1, 2.4
Theorem 3.2, 3.4
∆K, ΛK(W )
defect cluster;defect spectrum
2.4
Theorem 3.2, 3.3,
3.5
Cp
{c ∈Fp×: χp(1 −c2) = 1}
2.4
Theorem 3.1, 3.4,
3.5
χp
Fp upper quadratic feature
2.2, 2.4
Theorem 3.4, 5.1
W , d∆, dscalar
Weight matrix; diagonal distance; full fiber distance
2.1, 3.5
Theorem 3.2, 3.5
Nr(q, m, δ)
Number of non-degenerate subspaces
4.1
Theorem 4.1, 4.2
Ak(q, n)
fixed spatial dimension distribution
4.3
Theorem 4.2
A(t), B(t)
Burau generator matrix
2.2, 5.1
Theorem 5.1, 5.2
r = ordp(−t), Pt, Gt
order, radiographic image, hologram
2.2, 5.1
Theorem 5.1, 5.2
Nk
ij, Lr
Fusion table and legal table collection
2.3
Theorem 6.1, 6.3,
7.1
Cr, Gr, Aut(N)
Free coordinates, unitary permutation group, automorphism group
2.3, 6.1
Theorem 6.1, 6.3
τr, τW
r
, M(N)
Determine set threshold, W −threshold, track size
6.1
Theorem 6.1, 6.2,
6.3
W (N)
total weight
2.3, 6.1
Theorem 6.1, 6.3
The three reading paths are as follows. The first main line of proof: Section 2 reads
objects and symbols, Section 3 reads defect spectra and observation thresholds, Section
4 reads orthogonal fibers and weighted traces, Section 5 reads Burau −Dickson classifi-
cation, Section 6 reads fusion table orbits and queries, and Section 7 reads calculation of
phase changes. The second main line of data: Table 3.2, Table 4.1, Table 5.1, Table 6.1
and Table 6.2 constitute all registered readings; Table A.1 and Table A.2 provide review
and hashing. The third main line of coverage: Table 1.2 is the compression picture, Table
8.1 is the item-by-item parameter positioning, and Table B.1 is the proof dependency and
state.
Terminology consistency statement: ”Missing coordinates” in the full text only refers
to missing diagonal coordinates; when non-diagonal coordinates are missing, Theorem 3.4
(i) will be dealt with. ”Minimum number of functionals” refers to the minimum number
of rows of diagonal scalar functionals, without counting coordinate readouts as scalar
rows. ”Determining the weight matrix” means ΦW injecting W on Ωn(q). ”Block family”
refers to a non-empty set of several pairwise disjoint admissible blocks. The empty block
family does not participate in the minimum value of the defect spectrum. ”Fusion table”
only refers to legal tables that satisfy the four axioms, and candidate tables that only
satisfy some of the axioms are not included in the count.
”Isomorphism class” only
refers to orbitals under the action of unitary permutation groups, and does not include
antiautomorphism or the more general Morita equivalence.
The term ”hologram” refers to Gt, explicitly written Pt when referring to the image;
”scalar kernel” refers to Zt = {λI : λI ∈Gt}, whose size is 2r when χp(−t) = 1 and
r when χp(−t) = −1. ”Query depth” refers to the minimum worst depth of adaptive
coordinate query, ”non-adaptive size” refers to the minimum size of the coordinate set
that does not depend on the answer; ”information lower bound” refers to ⌈log2M⌉, where
M is the orbit size, not the total number of label tables. L in the ”recommended coverage
bound” is the recommended number of bits, T is the number of binary coordinate queries,
and e is the allowable error. All terms are defined where they first appear in the text,
and no new symbols are introduced in the appendix.
51
The recalculation entry is recheck −QRU.py, and the reading file is readings −
QRU.csv. The hashes of the two are listed in Table A.2. Parameters and ranks not
listed in the main text do not imply conclusions; the three sets of open questions listed in
Section 9 form the boundaries of this paper. If the reader only checks one number, it is
recommended to start from 2, 6, 22, 132, 1230 in Table 6.1 and the 20 classes, six types
of automorphisms, 47 true subrings, Z2 classification 15/4/1 in Table 6.2; if the reader
is checking a theorem, it is recommended to start from ΛK and the theorem in Theorem
3.2 The orbital−stabilizer identities of 6.1 begin, since they are the total entrances to the
observation and counting sides respectively.
Appendix D Supplementary proof:
Quadratic characteristic
product and four-coordinate two-line witness
This appendix completes the two details of the upper and lower bounds of the four
coordinates in Theorem 3.4 of the main text: first, use quadratic characteristics and
prove the product coverage and quotient coverage of Cp, and then list the family-by-
family verification tables of W0 and W1. All calculations are performed on Fp, where p is
an odd prime number.
D.1 Quadratic characteristic product set and quotient set theorem
Theorem D.1 (Product and quotient covering of Cp, Proved) Let p ≡3 mod 4 be an
odd prime and p ≥19. Remember Cp = {c ∈Fp× : χp(1 −c2) = 1}. rule
[Proved]
Cp · Cp = Fp× removes {1, −1}, and Cp/ Cp = Fp×. (D.1)
What the label preserves. Conditional sentence: The conclusion is only valid within the
scope of the stated premises.
Once the premises are invalid, they will no longer be
inherited. How it is misread. Treat the premise as generally true, or continue to cite it
in the interval where the premise fails.
Proof. The proband product covers and does not contain ±1 on the right side. If a,
b ∈Cp and ab = 1, then b = a−1, then 1 −b2 = (a2 −1)/ a2 = −(1 −a2)/ a2. Since p ≡3
mod 4, χp(−1) = −1, therefore χp(1 −b2) = −χp(1 −a2) = −1, which is inconsistent
with b ∈Cp. If ab = −1, then b = −a−1, 1 −b2 = 1 −a−2 = (a2 −1)/ a2, similarly
χp(1 −b2) = −1, a contradiction. Therefore Cp · Cp ⊆Fp×remove{±1}.
Reconfirmation discontains. Fixed t ∈Fp× and removed {±1}, let N(t) = #{(a, b) ∈
Cp × Cp : ab = t}. Write b = t/a, then N(t) is a that satisfies a ∈Fp× minus {±1, ±t}
and χp(1 −a2) = χp(1 −t2/a2) = 1 number. Use indicator function expansion to first
calculate the global sum
R = P
a∈Fp×(1 + χp(1 −a2))(1 + χp(1 −t2/a2)). (D.2)
The four terms are: P
a̸=0 1 = p−1; P
a̸=0 χp(1−a2) = 0, because P
a∈Fp χp(1−a2) =
−P
a χp(a2−1) = 1, and the value at a = 0 is 1; P
a̸=0 χp(1−t2/a2) = P
b̸=0 χp(1−b2) = 0,
52
substitute b = t/a; cross term
C = P
a̸=0 χp(1 −a2)χp(1 −t2/a2) = −P
a̸=0 χp((a2 −1)(a2 −t2)). (D.3)
Let x = a2. For x ∈Fp×, the solution number of equation a2 = x is 1 + χp(x), so
C = −P
x̸=0(1 + χp(x))χp((x −1)(x −t2)). (D.4)
The first part adds the term χp(t2) = 1 of x = 0, and uses the characteristics of
quadratic polynomials with mutually different zero points and P
x∈Fp χp((x−1)(x−t2)) =
−1 to get −1 −1 = −2.
The second part is E(t) = P
x χp(x(x −1)(x −t2)).
So
C = 2 −E(t), R = (p −1) + 0 + 0 + 2 −E(t) = p + 1 −E(t).
Now deduct the boundary points a = ±1 and a = ±t. When a = ±1, the first factor
is 1, and the second factor is 1 + χp(1 −t2); when a = ±t, the second factor is 1, and the
first factor is 1 + χp(1 −t2). The total contribution of the four points is 4(1 + χp(1 −t2)).
Therefore
N(t) = (R −4(1 + χp(1 −t2)))/ 4 = (p −3 −4χp(1 −t2) −E(t))/ 4. (D.5)
The cubic polynomial x(x −1)(x −t2) has three mutually different zero points when
t2̸ = 0, 1, the curve y2 = x(x −1)(x −t2) is a non-singular elliptic curve, and the Hasse
bound gives |E(t)| ≤2√p. Also χp(1 −t2) ≤1, so
N(t) ≥(p −7 −2√p)/ 4. (D.6)
When p = 19 the right hand side is (19 −7 −8.718)/ 4 = 0.820 > 0; when p ≥19
p −7 −2√p increases with respect to p (derivative 1 −1/ √p > 0), so for all p ≥19 we
have N(t) > 0, that is t ∈Cp · Cp. Certification completed.
Reconfirm business set coverage.
Fixed r ∈Fp× and removed {±1}, let M(r) =
#{(a, b) ∈Cp × Cp : a = rb}. Write a = rb, then M(r) is b that satisfies b ∈Fp× minus
{±1, ±r−1} and χp(1 −b2) = χp(1 −r2b2) = 1 number. Order
S = P
b̸=0(1 + χp(1 −b2))(1 + χp(1 −r2b2)). (D.7)
For non-boundary b, the two factors (1 + χ) can only take 0, 2, and 4: when both
quadratic features are 1, each factor is 2 and contributes 4, otherwise at least one factor
is 0. The second factor at the four boundary points b = ±1 is 1 + χp(1 −r2), the first
factor at b = ±r−1 is 1 + χp(1 −r−2) = 1 −χp(1 −r2), and the total contribution of the
four points is 2[1 + χp(1 −r2)] + 2[1 −χp(1 −r2)] = 4. Therefore, the total contribution
of non-boundary points is S −4, and each valid point contributes 4, so M(r) = (S −4)/
4. And because r = ±1 when 1 −r2 = 0, we need to take another b ∈Cp; |Cp| = (p −3)/
2 ≥8 > 0, so the business set covering r = ±1 is also established. Expansion S: constant
term p −1; two linear eigensums are both 0 (the second one is replaced by a = rb); cross
term
C′ = P
b̸=0 χp(1 −b2)χp(1 −r2b2) = P
x̸=0(1 + χp(x))χp((x −1)(r2x −1)). (D.8)
Because p ≡3 mod 4, the multiplication of two negative signs is positive; the first
part is −2 (supplement the term x = 0 χp(1) = 1 and use mutually different zero-
point quadratic characteristics and −1), and the second part is recorded as E′(r) =
P
x χp(x(x−1)(r2x−1)). So C′ = −2+E′(r), S = p−3+E′(r), M(r) = (p−7+E′(r))/
4. When r /∈{±1}, the cubic polynomial has three mutually different zero points, and the
Hasse bound gives |E′(r)| ≤2√p, so p ≥19 when M(r) ≥(p −7 −2√p)/ 4 > 0. When
53
r = ±1 any b ∈Cp gives a = ±b ∈Cp, so the quotient set covers all Fp×. Certification
completed.
Theorem D.1 shows that when p ≡3 mod 4 and p ≥19, the amplitudes of two
non-intersecting two-point blocks can be forced to be equal or opposite by choosing c1,
c2 ∈Cp. This is the source of the lower bound of Theorem 3.4(iv) in the p ≡3 mod 4
branch; p = 3, 7, and 11 are directly collided by sixteen signed and 16 > p, and p ≡1
mod 4 is inherited by the three-coordinate classification.
D.2 Family-by-family verification of W0 and W1
Fixed K = {1, 2, 3, 4}, the column vector of two rows of weights W is denoted as vi =
(w1
i , w2
i ) ∈F2
p. There are four types of fully supported block families, and their injective
conditions are: sixteen and two-by-two differences among four single-point blocks; eight
sums and two-by-two differences among each two-point block plus two remaining single-
point blocks; four sums and two-by-two differences among two non-intersecting two-point
blocks; the two coordinates of the amplitude vectors of four-vertex and other partial
bipartite blocks are zero at the same time. During the inspection, each full support block
family and all its non-empty subfamilies are checked one by one. The bad prime number
column in Table D.1 contains the results of the subfamily check. The two lines of weight
W0 are (1, 2, 0, 0) and (0, 0, 1, 3); the two lines of W1 are (4, 5, 0, 1) and (5, 5, 6, 2).
Table D.1. Verification of each block family of W0 (all 60 prime numbers of 5 ≤p ≤300)
block family
Number
of blocks
or pairs to
check
bad prime
number
elimination exception
Conclusion
Four single point
blocks
1 family 16
and
None
None
All p ≥5 passed
Two-point block
{1, 2} plus single
point 3,4
Cp c
None
None
Pass
Two-point block
{1, 3} plus single
point 2,4
Cp c
None
None
Pass
Two-point block
{1, 4} plus single
point 2,3
|Cp| c
7
p = 5 or 7; when p = 5, the two-point block will
pass empty; the four-point block will be listed
separately.
Only p = 7 fails
Two-point block
{2, 3} plus single
point 1,4
Cp c
None
None
Pass
Two-point block
{2, 4} plus single
point 1,3
Cp c
None
None
Pass
Two-point block
{3, 4} plus single
point 1,2
Cp c
None
None
Pass
Two point block
pairing 12 and 34
C2
p Right
None
None
Pass
Two point block
pairing 13 and 24
C2
p Right
None
None
Pass
Two point block
pairing 14 and 23
C2
p Right
None
None
Pass
Four vertex blocks
12 and 34
Cp c
None
None
Amplitude (3, −4) non-zero
Four vertex blocks
13 and 24
Cp c
None
None
Amplitude (−1, −2) non-zero
Four vertex blocks
14 and 23
Cp c
None
None
Amplitude (−1, 2) non-zero
The only failed line in Table D.1 is the collision of the two-point block {1, 4} plus
single points 2 and 3 at p = 7; when p = 5 C5 is empty, and the line containing c of the
two-point block is passed empty; but the four-point blocks of d = 2, c = ±2 still exist,
and their amplitude vectors (3, −4), (−1, −2), (−1, 2) multiplied by non-zero c are all
54
non-zero, so the four-vertex block also passes at p = 5.
Use W1 instead when p = 7. Its column vectors are v1 = (4, 5), v2 = (5, 5), v3 = (0, 6),
v4 = (1, 2), C7 = {2, 5}. Table D.2 lists the number of inspection cases and collisions
for the four types of fully supported block families. The collision numbers are all zero;
the inspection also covers all non-empty subfamilies of each family, and no new collisions
occur in the subfamilies.
Table D.2. Block family verification of W1 in p = 7
block family
Check the
number of
cases
Each comparison object
number of
collisions
Status
Four single point
blocks
1
16 sums
0
Pass
Two point block
plus two single
points
6 × 2 = 12
8 sums per case
0
Pass
Two two point
blocks
3 × 2 × 2 = 12
4 sums per case
0
Pass
Four-vertex
bisection block
3 × 2 = 6
Amplitude two coordinates are non-zero
0
Pass
Table D.1 and Table D.2 combined give: W0 passes on all primes of p ≥5 and p̸ = 7,
W1 passes on p = 7; combined with the single scalar barrier of D.1, mp(K) = 2 holds for
all p ≥5 and |K| = 4.
Appendix E Theorem 5.2 Line-by-line proof completion of small-
order exceptions
The six small-order branches of Theorem 5.2 are given side by side in Table 5.1; this
appendix fully writes down the group-order calculations and scalar kernel calculations
of r = 3, 4, 5, and 6 to facilitate line-by-line checking. In the following, it is always
assumed that A = A(t) and B = B(t) are the two generators of equation (5.1), C = AB,
Pt = π(Gt), H = Gt ∩SL2(Fp).
r = 1:−t = 1,t = −1. A = [[1, 1], [0, 1]], B = [[1, 0], [−1, 1]] are two standard
elementary shear matrices, generating SL2(Fp); therefore |Gt| = p(p2 −1), Pt = PSL2,
Zt = {±I}. r = 2:−t = −1,t = 1. A = [[−1, 1], [0, 1]], B = [[1, 0], [1, −1]], directly
calculate A2 = B2 = I, C = [[0, −1], [1, −1]] satisfies C3 = I and C̸ = I; by The groups
generated by A and B are the quotients of S3 and contain two different involutions and
elements of order 3, so Pt ∼= S3, |Gt| = 6, Zt are trivial.
r = 3: Triangular group ∆(2, 3, 3) ∼= A4, so Pt is the quotient of A4. The normal
subgroups of A4 are 1, V4, A4; Pt is non-commutative, excluding the situation where the
quotient is 1 and C3 = A4/ V4, so Pt ∼= A4, |Pt| = 12. Now calculate |Gt|. det(Word) =
(−t)m, so det = 1 if and only if the word length m ≡0 mod 3. In the quotient A4/
V4 ∼= C3, π(A) and π(B) are both order 3 elements; if they are inverse to each other,
then the class of π(AB) is 0, which is inconsistent with the projective order 3 of π(AB);
therefore, they belong to the same non-zero class c in C3. The class of the word with
55
length m ≡0 mod 3 in C3 is mc = 0 and falls into V4; conversely, the image of the
exchange subgroup Gt′ is A′
4 = V4, so the image of H = Gt ∩SL2 is exactly V4, core
H ∩{±I} = {±I}, |H| = 2 · 4 = 8. det is of image order 3, so |Gt| = 8 · 3 = 24, Zt has
size 24/12 = 2.
r = 4: Triangular group ∆(2, 3, 4) ∼= S4, so Pt is the quotient of S4; the true quotients
of S4 are only S3, C2, and 1, none of which have order 4 elements, and the order of π(A)
is 4, so Pt ∼= S4,|Pt| = 24. Because det = 1 requires the word length m ≡0 mod 4,
especially m is an even number; in S4 π(A), π(B) are all 4−cycles of order 4, that is,
odd permutations, so the projection of even-length words falls on A4. And the image of
Gt′ is S′
4 = A4, so the image of H is exactly A4, the kernel {±I}, |H| = 2 · 12 = 24. det
image order 4, so |Gt| = 24 · 4 = 96, Zt size 96/24 = 4.
r = 5: the triangle group ∆(2, 3, 5) ∼= A5 is simple and Pt is nontrivial, so Pt ∼= A5
and |Pt| = 60. Since r = 5 is odd, −t is a square (the square subgroup has index 2, so
every element of odd order lies in it), hence Pt ⊆PSL2. The projective image of the
commutator subgroup Gt′ is A′
5 = A5, and Gt′ ≤SL2; the kernel Gt′ ∩{scalars} ⊆{±I}.
If the kernel were trivial, then Gt′ ∼= A5 would embed in SL2(Fp); but for odd prime p,
SL2(Fp) has only one element of order 2, namely −I, whereas A5 has 15 elements of order
2, a contradiction. Hence the kernel is {±I} and |Gt′| = 2 · 60 = 120; H contains Gt′
and its projective image is exactly A5, so |H| = 120. The determinant image has order
5, hence |Gt| = 120 · 5 = 600 and Zt has size 600/ 60 = 10.
r = 6: −t has order 6; write s = −t, so s3 = −1, s2 −s + 1 = 0, while t = −s satisfies
t2 +t+1 = 0. Direct verification shows that both A and B fix the line L = span(1, t+1):
A(1, t + 1) = (1, t + 1), and B(1, t + 1) = (1, −t2) = (1, t + 1) since t2 = −t −1. In a
basis containing L, both A and B have the form [[1, ∗], [0, −t]], so AB−1 = [[1, c], [0,
1]] is unipotent; since A̸ = B, we have c̸ = 0, and ⟨AB−1⟩generates the full unipotent
subgroup U ∼= Cp of order p. On the other hand, the determinant image ⟨−t⟩has order
6, and the diagonal images of A and B in Gt/U give an element of order 6; hence Gt/
U ∼= C6, |Gt| = 6p, Pt has the same order and structure Cp ⋊C6, and Zt is trivial. This
completes the proof.
The group-order argument in this appendix agrees row by row with the six rows of
Table 5.1; the closure enumeration results for p = 5, 7, 11, 13 fall respectively in the
branches r = 4, 6, 5 and ≥7, verifying the four values 96, 42, 600 and p(p2 −1)r in Table
5.1.
Appendix F:
class-by-class readings for the 20 isomorphism
classes of rank six
Table F.1 gives, for the 20 isomorphism classes of rank six, the orbit size, the number of
generators g, one sample generating set, the number of single generators, the total number
of subrings, the number of proper subrings, the rank distribution of proper subrings,
simplicity, and the dimension of the Z2 grading space. This table is the class-by-class
basis for Theorem 6.3(iv)(v); the orbit-weighted sum P orbit size = 1230, the total
56
number of proper subrings 47, and the grading-dimension distribution 0:15, 1:4, 2:1 are
all obtained by summing this table column by column.
Table F.1. Generation, subrings and grading readings for the 20 isomorphism classes of rank
six
Class
Orbit
g
Example Single
generators
Subrings
Proper
subrings
Rank distribution of proper subrings
Simple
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
Summing Table F.1 column by column: among orbit sizes, six classes have size 120,
four have 60, three have 40, four have 30, one has 20, and two have 5; the weighted sum
is 6 · 120 + 4 · 60 + 3 · 40 + 4 · 30 + 20 + 2 · 5 = 720 + 240 + 120 + 120 + 20 + 10
= 1230. The number of proper subrings is 0 · 3 + 1 · 3 + 2 · 8 + 4 · 3 + 5 · 2 + 6 · 1
= 47, of which 25 have rank two, 14 rank three and 8 rank four. There are 18 classes
with one generator and 2 classes with two generators, corresponding to the label counts
1230 −30 −5 = 1195 and 30 + 5 = 35. The grading dimensions are 0 for 15 classes, 1 for
4 classes and 2 for 1 class. The simple classes are exactly classes 1, 2 and 19; the unique
class of grading dimension two is class 12, with orbit 30, subrings 8, proper subrings 6,
and two generators. The Example column of Table F.1 gives a generating set for each
class, matching the generator-count column g row by row.
Appendix G Intermediate chain of threshold readings: modulo
five, modulo seven, and 11 to 97
This appendix gives the intermediate steps of the finite readings in Theorem 3.4(iv):
the counting lower bound modulo five, the complete-defect verification and coordinate-
pair witness, the normalized enumeration and filtering chain modulo seven, and the wit-
ness convention for the twenty-one primes from 11 to 97. All integers in the tables are
exact counts over finite fields, with no floating-point approximation; modulo five the lower
and upper bounds agree row by row for m ≤7, while m = 8 gives 4 ≤d5(8) ≤5, and
the candidate chain modulo seven reports the number remaining at each step for easy
checking.
G.1 Modulo five: complete-defect verification and the 4/5 boundary
57
Let p = 5 and let m be the number of omitted coordinates. The lower bound comes
from information counting: there are 2m diagonal sign patterns, while ℓscalar readings
take values in F ℓ
5, so 2m ≤5ℓ, that is, ℓ≥⌈m log5 2⌉; this counting lower bound for the
single-point family does not depend on four-point blocks. For m ≤7 the upper bound
comes from grouping coordinates in pairs: take two coordinates i,j and use one row of
weights with values (1, 2) in these two positions; the four sign combinations give ±1 ± 2,
namely 3, 1, −1, −3, which are pairwise distinct modulo 5. Pairing the m coordinates
and reading any leftover single coordinate with one row requires ⌈m/ 2⌉rows. Four-point
blocks must also be checked: for m ≤7 the numbers of complete defects are 80, 302, 1448,
7646 in order, and the coordinate-pair matrices are nonzero on all these vectors, so the
two bounds meet for m = 1 to 7, giving the exact values 1, 1, 2, 2, 3, 3, 4. For m = 8, the
coordinate-pair matrix annihilates exactly 96 of the 40230 complete defects, so four rows
cannot be used; the explicit five-row matrix W (8) (its first five columns are the standard
basis, and its last three columns correspond to (1, 3, 1, 1, 0)T, (1, 2, 4, 4, 0)T, (4, 1, 2, 0, 4)T)
annihilates 0 of the 40230 defects, giving the upper bound 5, hence 4 ≤d5(8) ≤5; whether
four rows are possible remains undetermined.
Table G.1. Lower bounds, upper bounds and known values of the modulo-five thresholds for
m = 1 to 8
m
2m
Lower bound ⌈m log5 2⌉
Upper
bound
d5(m) or interval
1
2
1
1
1
2
4
1
1
1
3
8
2
2
2
4
16
2
2
2
5
32
3
3
3
6
64
3
3
3
7
128
4
4
4
8
256
4
5
4 ≤d5(8) ≤5 (coordinate pairs fail; five-row matrix gives upper
bound 5)
The Lower bound column of Table G.1 is computed from the real number m log5
2 = m · ln2/ ln5 and rounded up, or directly by comparing integer powers: 5ℓ≥2m.
For m ≤7 the coordinate-pair matrix gives the upper bound and passes item by item on
complete defect clusters; for m = 8 the coordinate-pair matrix has 96 annihilated defects,
and the explicit five-row matrix changes the upper bound to 5, so m = 8 has only the
interval 4 ≤d5(8) ≤5, and whether four rows work remains undetermined. For m = 9
the lower bound is ⌈9 log5 2⌉= 4 and the coordinate-pair upper bound is ⌈9/ 2⌉= 5;
the two bounds differ, and the main text does not conflate this case with the interval for
m = 8.
The modulo-five ∆K structure must include four-point equal-part blocks: C5 being
empty excludes only two-point blocks and equal-part blocks of odd d, while four-point
equal-part blocks with d = 2 and c = 2, 3 still exist, with vectors supported on four
coordinates and coefficients ±2. Therefore ∆K cannot be written in the simple form
{0, ±1}K \ {0}; the coordinate-pair witness passes for m = 1 to 7 and fails at m = 8, so
m = 8 yields only 4 ≤m5(K) ≤5.
G.2 Modulo seven:
enumeration of 140050 row spaces and the three-row
58
witness
For p = 7 and |K| = 5, any two rows of weights can be checked: the two rows of a
weight matrix span a 2-dimensional subspace of F 5
7 , and conversely every 2-dimensional
subspace is given by some two rows of weights of rank 2.
Left multiplication by an
invertible 2 × 2 matrix does not change whether Wδ = 0 holds; if the two rows have
rank below 2, their kernel is larger and injectivity is even less possible, so it suffices to
enumerate 2-dimensional subspaces. Their RREFs are determined by two pivot columns
i < j and the free entries to the right of the pivots, giving the Gaussian binomial [5 choose
2]7 = 140050 in total. On the other hand, the projective lines of ∆5 are generated item
by item from admissible block families, 411 in total. For each 2-dimensional subspace
U, Wδ = 0 is equivalent to δ ∈U ⊥; the kernel U ⊥is 3-dimensional and contains 57
projective lines. Check its intersection with the 411 defect lines one by one: all 140050
row spaces intersect, and 0 pass. Thus for p = 7 and |K| = 5, any two rows of weights have
some δ ∈∆5 with Wδ = 0, so two rows are impossible and m7(5) ≥3. The complete
enumeration is verified by a standard-library program and recorded as 411 projective
defects, 140050 2-dimensional row spaces, 140050 intersections, and 0 feasible cases.
Table G.2. Enumeration readings for modulo-seven two-row weights on five
coordinates
Item-by-item comparison follows: item, reading, description.
Projective lines of ∆5; 411; single-point, two-point and four-vertex equal-part bipartite
blocks and their disjoint unions, deduplicated item by item
Normal forms of 2-dimensional row spaces; 140050; Gaussian binomial [5 choose 2]7
Row spaces meeting ∆5; 140050; the kernel is 3-dimensional, each line is a defect
direction of Wδ = 0
Feasible row spaces; 0; every two-row weight admits a defect annihilation
The last row of Table G.2 has 0 feasible cases, showing that two rows of weights are
impossible for p = 7 and |K| = 5, hence m7(5) ≥3. Three-row feasibility is given by two
explicit three-row matrices. For |K| = 5, take the three rows of W5 to be (0, 2, 1, 1, 5),
(6, 4, 4, 2, 0), (3, 5, 4, 5, 4); for |K| = 6, take the three rows of W6 to be (1, 2, 5, 3, 3, 3),
(2, 0, 5, 3, 0, 1), (3, 2, 4, 3, 3, 4). The complete defect clusters contain 411 projective lines
on five coordinates and 1924 on six coordinates; applying W5 and W6 to all defects gives
annihilated count 0 in both cases. Block by block, this means that the 32 sums of five
single-point blocks, the 16 sums of a two-point block plus three single-point blocks, the 4
sums of two disjoint two-point blocks plus a single-point block, the amplitudes of a four-
vertex equal-part bipartite block plus a single-point block, and all nonempty subfamilies
of these block families have no collision. The item-by-item check is verified by the same
standard-library enumeration. Hence m7(5) ≤3, and with the lower bound m7(5) = 3.
For |K| = 6, embed the five-coordinate filtering chain into six coordinates: any two-row
weight on six coordinates restricts to a two-row weight on any five-element subset; if six
coordinates were feasible then five coordinates would be feasible, contradicting the just-
proved impossibility for p = 7 on five coordinates. Hence m7(6) ≥3, and the three-row
witness W6 gives upper bound 3, so m7(6) = 3. This argument uses only the fact that
restriction preserves injectivity: if ΦW is injective on six coordinates, then it is injective
59
on every five-element subset.
G.3 11 to 97: two-row witnesses for twenty-one primes
For 11 ≤p ≤97 and |K| = 5, the lower bound 2 comes from the impossibility of
one scalar on four coordinates (the p ≥5, |K| = 4 case of Theorem 3.4(iv), since any
five-element set contains a four-element subset). The upper bound 2 is given by twenty-
one explicit 2 × 5 weight matrices, for the primes 11, 13, 17, 19, 23, 29, 31, 37, 41,
43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 21 in total. For each matrix over Fp, the
complete defect clusters (all nonempty block families and their subfamilies) are checked
item by item: the 32 sums of the five single-point blocks are pairwise distinct; the 16
sums of each two-point block plus three single-point blocks are pairwise distinct; the 4
sums of two disjoint two-point blocks plus one single-point block are pairwise distinct;
and the amplitude of a four-vertex equal-part bipartite block plus a single-point block is
nonzero. All 21 matrices pass with 0 mismatches; the item-by-item check is recorded in
the matrix list in Appendix G.4 and in the 11-to-97 witness rows of the accompanying
standard-library recomputation file.
G.4 List of two-row matrices for the twenty-one primes. Each prime p is given
a two-by-five matrix listed by rows; the complete check covers all nonempty
admissible block families and all readings pass. p = 11: first row (5, 5, 6, 2, 5),
second row (0, 3, 4, 4, 2); p = 13: first row (4, 4, 10, 9, 0), second row (7, 3, 11, 7, 6);
p = 17:
first row (7, 9, 3, 15, 5), second row (7, 14, 14, 8, 1); p = 19:
first row
(16, 2, 11, 13, 2), second row (3, 12, 7, 18, 16); p = 23: first row (9, 13, 9, 20, 21), sec-
ond row (17, 12, 1, 0, 2); p = 29: first row (10, 9, 14, 18, 7), second row (5, 3, 20, 27, 4);
p = 31: first row (28, 1, 21, 19, 24), second row (30, 27, 27, 27, 20); p = 37: first row
(35, 4, 20, 22, 5), second row (27, 11, 22, 27, 2); p = 41:
first row (23, 16, 25, 27, 0),
second row (14, 33, 37, 18, 9); p = 43:
first row (19, 23, 6, 34, 36), second row
(40, 17, 14, 2, 26); p = 47:
first row (45, 17, 29, 4, 43), second row (3, 34, 7, 26, 41);
p = 53:
first row (31, 26, 3, 19, 17), second row (21, 22, 12, 9, 19); p = 59:
first
row (7, 44, 14, 2, 9), second row (24, 38, 41, 6, 0); p = 61: first row (48, 53, 48, 30, 24),
second row (24, 38, 19, 34, 35); p = 67:
first row (10, 7, 49, 57, 8), second row
(59, 39, 55, 51, 42); p = 71: first row (1, 0, 11, 39, 63), second row (35, 42, 40, 22, 4);
p = 73: first row (40, 38, 37, 50, 62), second row (65, 18, 2, 47, 46); p = 79: first row
(59, 12, 70, 71, 26), second row (29, 34, 48, 40, 23); p = 83: first row (31, 3, 44, 79, 38),
second row (26, 62, 70, 39, 34); p = 89:
first row (6, 23, 22, 78, 68), second row
(50, 3, 38, 4, 44); p = 97: first row (34, 57, 23, 41, 59), second row (30, 63, 21, 5, 79).
The fifth item of Table A.1 reports the verdict for these 21 primes as pass; its input
is 21 2 × 5 weight matrices, and its output is a block-family collision count of 0 for each
matrix. The 21 discrete witnesses are not extrapolated here to a uniform formula for all
p ≥11: the threshold for |K| = 5 at p = 101 and beyond remains open, and Section 9
of the main text and Table 3.2 mark this boundary. In Table 3.2 the row p ≥101 writes
only ≥2, not equal to 2, precisely to preserve this undetermined interval.
The three finite-reading segments together cover all rows of Table 3.2: the 7 exact
values modulo five for m ≤7 and the double boundary 4 ≤d5(8) ≤5 for m = 8 are given
by Table G.1; the values 3 modulo seven for m = 5, 6 are given by the row-space enu-
60
meration and restriction argument in Table G.2; the 21 primes from 11 to 97 are covered
by 21 two-row witnesses. The three segments use three different methods (information
counting plus complete-defect verification, row-space enumeration, and prime-by-prime
explicit matrices), independent of one another, with readings summarized and recorded
in Table A.1 and Appendix G.
Appendix H Recomputation files, readings and hashes
The three recomputable materials of this article are submitted with the manuscript:
the recomputation script recheck −QRU.py, the readings ledger readings −QRU.csv,
and the reading-to-theorem correspondence in Table H.1. The first two are implemented
using only the standard library, and Table H.1 gives the correspondence between readings
and theorems; the script prints ALL PASS on its last line when it passes. Each row of
the readings ledger states the number of the theorem it corresponds to; readings without
a corresponding theorem are not entered in the ledger.
Table H.1. Correspondence between readings and theorems
Reading
Value
Corresponding
theorem
How read
Count of low-
order symmetric
orthogonal matrices
Ω2(3, 5, 7)= 6/6/10; Ω3(3, 5, 7)=
20/ 52/ 100
Theorem 4.1
Theorem 4.2
Enumerate symmetric matrices by upper-triangular
coordinates, verify S2 = I one by one, then summarize
by n = 2, 3 and q = 3, 5, 7
Eigenspace
distribution on
the first row for
n = 2: Ak(q, 2)
q = 3: {0 : 1, 1 : 4, 2 : 1}; q = 5:
{0 : 1, 1 : 4, 2 : 1}
Theorem 4.2
For Ω2(q), compute dim ker(S −I) one by one, and
count matrices of the three eigenspaces for q = 3, 5
Order of the Burau
image for parameter
t = 2
p = 3, 5, 7, 11, 13: 24/ 96/ 42/
600/ 26, 208
Theorem 5.1
Theorem 5.2
Generate the closure group by BFS with reduced Burau
generators, recording the group order for each prime
Modulo-five
threshold d5(m):
for m ≤7 it
is 1,1,2,2,3,3,4;
for m = 8 it is
4 ≤d5(8) ≤5
Complete defect counts
80,302,1448,7646,40230; for
m = 8 the coordinate-pair
matrix annihilates 96, the five-
row matrix 0
Theorem 3.4
Generate ∆5(K) from four-point blocks and disjoint
unions; verify with coordinate pairs for m ≤7 and with
the explicit five-row matrix W8 for m = 8
Two-row witnesses
for the 21 primes
from 11 to 97
21/21 pass
Theorem 3.4
Check, prime by prime, all five-coordinate admissible
block families and all signs of the two-row matrices in
Table C.1, with no zero sum
Smallest prime
for full diagonal
distance, n = 1..8
3,5,11,17,37,67,131,257; 8/8
witnesses pass
Theorem 3.5
For each n, take the smallest odd prime p ≥2n and,
with weights (1, 2, . . . , 2n−1), enumerate the 2n signed
sums and check that they are pairwise distinct
Low-rank fusion
tables and the finite
spectrum of SU(2)k
Ranks 2 to 5: tables 2/ 6/
22/ 132, classes 2/ 3/ 6/ 10;
12 tensor products, 6 classes,
closure 570 tables; SU(2)k
automorphisms 1,1,1,2,1,2,1,2
Theorem 6.3
Enumerate tables satisfying the associativity equations
and merge orbits under Sr; also construct 2 × 6 tensor-
product tables and verify the label automorphisms of
SU(2)k
Cp · Cp covers bad
primes
7 ≤p ≤499 and p ≡3 mod4:
the bad primes are exactly
{7, 11}
Theorem D.1
For all primes p ≡3 mod4, construct Cp and the
product set, and compare element by element with
Fp × \{±1}
File: recheck −QRU.py; content: This recalculation script; SHA256 first twelve digits:
66ea5478e27b. File: readings−QRU.csv; content: This article reads the ledger; SHA256
first twelve digits: a076505df523.
The hash is the first twelve characters of SHA256; changing one character changes it,
so it can be used to check whether the deliverable and the recomputation file are the
same version. The values in Table H.1 are output by the script actually running, not
61
filled in by hand; assertions not covered by the script do not appear in this table.
The following items are ordered by first appearance in the main text, and their numbers
agree with the square brackets in the text; each is a publicly available publication.
62
