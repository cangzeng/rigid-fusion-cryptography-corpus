Rigid Fusion Cryptography G - Fibre Counts of Finite
Observations, Public Coordinates and the Exact
Structure of the Burau Image
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 25, 2026
Abstract
This series consists of seven papers. Paper A sets up the cryptographic model
of fusion categories and Ocneanu rigidity; paper B turns the symmetric orthogonal
constraints on the modular matrices into matrix equations over finite fields; paper C
takes the image of the reduced Burau representation of the three-strand braid group
modulo p as a finite measurement object; paper D studies coordinate projections
of symmetric orthogonal matrices and minimal determining sets; paper E classifies
commutative self-dual fusion tables of rank at most four and gives the completion
boundary; paper F merges the quantitative gaps left by the first five papers into one
finite-observation frame. Paper G (the present one) adds to the frame of paper F
three layers: public coordinates, low-rank fusion tables, and the rank-five enumer-
ation. Thirteen theorems are proved. On the counting side: Theorem 1 gives the
exact count and the Nr formula for symmetric orthogonal matrices over any odd
prime power q, any dimension n and any discriminant δ; Theorem 2 splits the first-
row fibre into three cases, the third expressed by a weighted lifting sum P qrNr over
the quotient space; Theorem 3 gives the exact distribution by fixed-space dimension
and by trace; Theorems 4, 6 and 7 prove that for p ≥13 the projective Burau image
modulo p is PSL2 or PGL2 according to χp(−2), that the commutator of the full
image is SL2, that the image order is p(p2 −1) ordp(−2), and that the central ker-
nel is ordp(8)Z; Theorem 5 pins the image orders at p = 3, 5, 7, 11 to 24, 96, 42, 600
by exact closure enumeration. On the public-coordinate side: Theorem 8 proves
that a subset of upper-triangular coordinates determines a symmetric orthogonal
matrix if and only if it is the full coordinate set; Theorem 9 gives the first-row and
diagonal fibres for n = 2, the four-branch first-row classification for n = 3, and the
reflection–non-isotropic-line bijection. On the fusion-table side: Theorem 10 proves
that commutativity and self-duality make the structure constants totally symmet-
ric, that the free coordinates are the C(r + 1, 3) ternary multisets, and that ranks
two, three and four have 2/2, 6/3 and 22/6 labelled tables / isomorphism classes;
Theorem 11 gives the determining-set distributions at rank three and rank four;
Theorem 12 closes the rank-five boundary left open by paper E with 132 labelled
tables and 10 isomorphism classes of orbit sizes 4, 4, 8, 8, 12, 12, 12, 24, 24, 24; The-
orem 13 gives 3,724 determining sets at rank five, minimum size 12, with counts
1
21, 264, 852, 1,176, 886, 400, 108, 16, 1 by size 12 to 20. All finite readings are pro-
duced by deterministic integer scripts: the 1,048,576 rank-five candidates were enu-
merated by two independent routes, both giving 132, and every surviving candidate
was rechecked against all 625 integer associativity equations. The paper does not
claim to settle average-case hardness, standard-model security, noisy completion,
arbitrary mixed public data, or the realizability of fusion categories by F-symbols.
Keywords: symmetric orthogonal matrices; public coordinates; determining sets; Bu-
rau representation; Dickson classification; fusion tables; rank-five classification; machine-
checked readings
1
Unified objects and main results
1.1
Four finite observation models
This paper uses four finite objects. Object one: an odd prime power q and a dimension
n ≥1, V = Fn
q with the standard symmetric bilinear form ⟨x, y⟩= Pn
i=1 xiyi and
discriminant class ∆(V ) = 1; a symmetric orthogonal matrix S means ST = S and
S2 = In. Equivalently, S is an involutive isometry of V , and V decomposes orthogonally
as V = V+ ⊥V−, where both eigenspaces are non-degenerate and mutually orthogonal,
S acts as +1 on V+ and as −1 on V−. Object two: a prime p and the three-strand
braid group B3 = ⟨σ1, σ2 | σ1σ2σ1 = σ2σ1σ2⟩; the reduced Burau representation modulo
p sends σ1, σ2 to two 2 × 2 matrices A, B; we write Gp = ⟨A, B⟩≤GL2(Fp), let π :
Gp →PGL2(Fp) be the quotient by scalars, and set ¯Gp = π(Gp). Object three: the
upper-triangular coordinate set En = {(i, j) : 1 ≤i ≤j ≤n}; for T ⊆En let S 7→S|T be
the coordinate projection, NT(v) = #{S ∈Ωn(q) : S|T = v} its fibre; T is a determining
set if the projection is injective. Object four: a rank-r commutative self-dual fusion table
N : I ×I ×I →{0, 1} with I = {0, 1, . . . , r−1}, whose free coordinates Cr are the ternary
multisets on {1, . . . , r −1}; for T ⊆Cr, T is a determining set if N 7→N|T is injective.
The common feature of the four objects is that the public information is a finite list of
entries or a finite set of generators, the full object is a finite set or a finite group, and
every question reduces to exact counting, a finite system of equalities, or a finite closure.
Conventions: χ = χp is the quadratic character modulo p, with χ(0) = 0 and χ(a) ∈
{±1} for a̸ = 0; δ denotes the square class of a discriminant and takes the values +1 or −1.
For a̸ = 0, ⟨a⟩denotes the multiplicative subgroup of Fp generated by a, and ordp(a) the
multiplicative order of a modulo p. The centre of B3 is generated by z = (σ1σ2)3. Under
the reduced Burau representation modulo p, σ1 7→A =
−2
1
0
1

and σ2 7→B =
1
0
2
−2

(matrices written by rows), so that AB =
0
−2
2
−2

, (AB)3 = 8I, ABA =
 0
−2
−4
0

,
(ABA)2 = 8I. These identities are rechecked by script R4 at p = 13, see Section 9.
2
Object 1: orthogonal involutions over Fq
ST = S, S2 = In on V = Fn
q ; V = V+ ⊥V−
public datum: first row
v = Se1, or dim V+ = k
public datum: coordi-
nate subset T ⊆En
fibres Fib(v), Ak(q, n), NT (v): Theorems 1–9
Object 2: Burau image modulo p
σ1
7→
A, σ2
7→
B: reduced
Burau representation modulo p
Gp = ⟨A, B⟩≤GL2(Fp)
¯Gp = π(Gp) ≤
PGL2(Fp)
χp(−2) = 1: ¯Gp = PSL2; χp(−2) = −1: ¯Gp =
PGL2 for p ≥13; exceptions p = 3, 5, 7, 11
Objects 3 and 4: rank-r commutative self-dual fusion tables N
: I × I × I
→{0, 1}, free co-
ordinates Cr of size C(r + 1, 3); rank five: 220 candidates, 132 tables, 10 classes (Theorems 10–13)
Figure 1.1: The four finite observation models. Left: an orthogonal involution is determined
by its +1-eigenspace, and the public datum (first row, fixed-space dimension, or a coordinate
subset) leaves a fibre counted in Theorems 1, 2, 3 and 8–9. Right: the Burau images generate
a subgroup of GL2(Fp) whose projective quotient is locked by the Dickson classification for
p ≥13, with four small-prime exceptions (p = 3, 5, 7, 11). Bottom: the fusion-table layer,
where associativity cuts the rank-five candidate space to 132 tables in 10 isomorphism classes.
1.2
Notation and counting functions
For m ≥1 and δ ∈{±1}, write o(q, m, δ) = |O(q, m, δ)| for the order of the or-
thogonal group of an m-dimensional non-degenerate symmetric space of discriminant δ;
set o(q, 0, 1) = 1.
Write Nr(q, m, δ) for the number of r-dimensional non-degenerate
subspaces in an m-dimensional space of discriminant δ, with N0(q, m, δ) = 1; when
r = m we have Nm(q, m, δ) = 1 (there is only the whole space); when m = 0 and
δ = −1 the space does not exist and the corresponding expression is never invoked.
Write F(q, m, δ) = Pm
r=0 Nr(q, m, δ) for the total number of non-degenerate subspaces,
equivalently of symmetric orthogonal involutions when m ≥1; set F(q, 0, 1) = 1 and
F(q, 0, −1) = 0. The central counting formula of this paper is
Nr(q, m, δ) =
X
ε
o(q, m, δ)
o(q, r, ε) o(q, m −r, δε),
where the sum is over ε = 1 only when r = 0, over ε = δ only when r = m, and over
ε ∈{±1} when 0 < r < m. This sum is not a formal symbol: for each ε it counts the
r-dimensional non-degenerate subspaces of discriminant ε, and the orbit size is given by
the Witt lemma together with the stabiliser O(r, ε) × O(m −r, δε). Section 2 turns this
step into Theorem 1.
1.3
Main results at a glance
The thirteen theorems, together with the gap each of them answers, the proving tool
and the evidence level, are listed below. There are two evidence levels: proved (a human-
written proof, some with finite-enumeration clauses) and proved (computer-assisted com-
plete enumeration of a finite set, with script and hash). The numerical tables of Section 9
are uniformly labelled measured; they serve to check theorems, not to replace them.
3
• Theorem 1 (general rank): exact count of symmetric orthogonal matrices and the
Nr formula. Gap addressed: the general-rank count of paper B. Tools: the Witt
lemma, orthogonal group orders, orbit–stabiliser. Proved.
• Theorem 2 (first row): the trichotomy for the first-row fibre and the lifting sum.
Gap addressed: partial row completion of paper B. Tools: orthogonal decomposition,
quotient discriminant, fibre lifting. Proved.
• Theorem 3 (distribution): distribution of the fixed-space dimension and of the trace.
Gap addressed: public entries and equation dimension of paper B. Tools: subspace
type counts, characteristic polynomial. Proved.
• Theorem 4 (projective image): for p ≥13 the projective image is PSL2 or PGL2.
Gap addressed: closed form for the Burau image order of paper C. Tools: the Dickson
classification, fixed-point equations. Proved.
• Theorem 5 (small primes): the exception table for p = 3, 5, 7, 11. Gap addressed:
the three finite measurements of paper C. Tools: closure enumeration modulo p,
element-order spectrum. Proved (computer-assisted).
• Theorem 6 (commutator): commutator equal to SL2 and the order formula for the
full image. Gap addressed: closed form for the image order of paper C. Tools: the
unique involution, surjectivity of the determinant. Proved.
• Theorem 7 (centre): central kernel, scalar intersection and projective kernel. Gap
addressed: kernels and faithfulness of paper C. Tools: the centre of B3, the order of
8I, quadratic residues. Proved.
• Theorem 8 (determining sets, paper D): the complete criterion for coordinate deter-
mining sets. Gap addressed: coordinate-by-coordinate disclosure of paper D. Tools:
diagonal sign flip and a 2 × 2 flip block. Proved.
• Theorem 9 (low dimensions, paper D): coordinate fibres for n = 2, 3 and the re-
flection bijection. Gap addressed: low-dimensional fibres of paper D. Tools: first-row
and diagonal equations, isotropic branch, reflections. Proved.
• Theorem 10 (fusion tables, paper E): total-symmetry compression and the rank
2–4 classification. Gap addressed: low-rank classification of paper E. Tools: S3 total
symmetry, integral associativity, orbit–stabiliser. Proved (with finite enumeration).
• Theorem 11 (determining sets, paper E): determining-set distributions at ranks
three and four.
Gap addressed: completion boundary of paper E. Tools: image
cardinality of projections, hitting of difference sets. Proved (with finite enumeration).
• Theorem 12 (rank five, new): complete classification of rank-five fusion tables. Gap
addressed: the open rank-five boundary of paper E. Tools: two integer enumerations
of 220 candidates, S4 orbits. Proved (computer-assisted).
• Theorem 13 (rank five, new): determining-set distribution at rank five. Gap ad-
dressed: the rank-five completion boundary of paper E. Tools: 8,114 difference sets,
subset-sum count on complements. Proved (computer-assisted).
4
1.4
Three reading rules
First, the label proved (computer-assisted) covers Theorems 5, 12 and 13; Theorem 5
is itself a finite-closure statement about four fixed primes, and Theorems 12 and 13 are
themselves finite complete-enumeration statements about fixed rank five and a fixed set
of 20 coordinates. Second, the third case of Theorem 2 carries the weighted sum P qrNr,
not F(q, n −3, χ(−1)); the two differ at q = 3, n = 4, where they give 2 against 4, and
reading only the former underestimates the fibre by a factor of two. This mismatch is
exactly the counterexample caught by the machine check, and it is kept below as the entry
point to the lifting weight. Third, all theorems speak only of public data consisting of a
complete first row, a subset of upper-triangular coordinates, a subset of free fusion-table
coordinates, or the generators A, B; noisy rows, standard-model hidden commitments
and average-case hardness are not discussed and are listed as still open in Section 10.
2
General count of symmetric orthogonal matrices over a finite
field
2.1
Orthogonal group orders and non-degenerate subspaces
Fix notation and group orders. For an odd prime power q, the discriminant δ of an
m-dimensional non-degenerate symmetric space V is defined as the square class of the
determinant of the Gram matrix in any basis; for the standard space V = Fn
q one has
δ = 1. The following two group order formulas are classical, see [1][2]; Appendix A gives
a check by induction on the Witt decomposition.
Lemma 1 (Order of the orthogonal group). Let q be an odd prime power, δ ∈{±1},
χ = χq.
1. If dim V = 2r + 1, then o(q, 2r + 1, δ) = 2 · qr2 · Qr
i=1(q2i −1), independent of δ.
2. If dim V = 2r, then o(q, 2r, δ) = 2 · qr(r−1) · (qr −δχ(−1)r) · Qr−1
i=1(q2i −1).
What the label preserves. existence under the stated hypotheses, with no claim of con-
structibility, computability or uniqueness. How it is misread. being read as explicitly
constructible, computable or unique.
Proof sketch. Decompose V into hyperbolic planes together with a one-dimensional or
zero-dimensional kernel; the order of the orthogonal group is peeled off one hyperbolic
plane at a time; each peeled hyperbolic plane multiplies the order by a factor of type
q2i −1; what remains at the end is a two-dimensional space whose orthogonal group
has order 2(qr −δχ(−1)r), which gives the bracket term. Lemma 1 is not claimed as
new; it is an input to the counting theorem, and its accuracy is checked indirectly by R1
in Section 9 against brute force on six parameter sets (the group orders do not appear
directly in the reading table, but every value N(q, n) is generated from these orders and
agrees item by item with the brute-force values).
□
5
Lemma 2 (Witt transitivity and stabiliser). Let V be a non-degenerate symmetric space
and let U, U ′ be non-degenerate subspaces of the same dimension and the same discrimi-
nant. Then there exists g ∈O(V ) with g(U) = U ′. Moreover, the stabiliser in O(V ) of a
subspace of fixed type is O(U) × O(U ⊥).
What the label preserves. existence under the stated hypotheses, with no claim of con-
structibility, computability or uniqueness. How it is misread. being read as explicitly
constructible, computable or unique.
Proof. The Witt lemma extends an isometry U →U ′ to an isometry of V ; a stabiliser
preserves U and U ⊥and acts on the two orthogonal components separately, hence is the
direct product. The lemma uses only that the characteristic is not 2, which holds for odd
prime powers q.
□
2.2
The general-rank count theorem
Theorem 1 (Symmetric orthogonal matrices and non-degenerate subspaces). Let q be
an odd prime power, n ≥1, and V = Fn
q with the standard form ∆(V ) = 1. Denote
N(q, n) = #{S ∈Mn(Fq) : ST = S, S2 = In}.
For 1 ≤m ≤n, δ ∈{±1} and
0 ≤r ≤m, let Nr(q, m, δ) be the number of r-dimensional non-degenerate subspaces of
an m-dimensional space of discriminant δ. Then:
1. Nr(q, m, δ) = P
ε o(q, m, δ)/[o(q, r, ε) o(q, m −r, δε)], where only ε = 1 is taken for
r = 0, only ε = δ for r = m, and ε ∈{±1} for 0 < r < m, with the convention
o(q, 0, 1) = 1; for m = 0 one has N0(q, 0, 1) = 1 and the case δ = −1 is never
called.
2. F(q, m, δ) = Pm
r=0 Nr(q, m, δ); for m ≥1, F(q, m, δ) equals the number of symmet-
ric orthogonal involutions on an m-dimensional space of discriminant δ.
3. N(q, n) = F(q, n, 1) = Pn
r=0 Nr(q, n, 1).
4. For n = 2, N(q, 2) = q + 2 −χ(−1); for n = 3, N(q, 3) = 2q2 + 2; for n = 4,
N(q, 4) = 2 + 2q(q2 −1) + q2(q2 −1)2
2

1
(q −χ(−1))2 +
1
(q + χ(−1))2

.
What the label preserves. the branch that holds under the standing hypotheses stated
in Theorem 1. How it is misread. being read as an unconditional conclusion once those
hypotheses are dropped.
Proof. First (1). Fix 0 < r < m and ε ∈{±1}. By Lemma 2, O(V ) is transitive on
the set of r-dimensional non-degenerate subspaces of discriminant ε. Fix one such U; the
stabiliser is O(U)×O(U ⊥). The space U ⊥has dimension m−r and discriminant δ/ε = δε
(since ε−1 = ε in square classes). Hence the orbit size is |O(V )|/[|O(U)| · |O(U ⊥)|] =
o(q, m, δ)/[o(q, r, ε)o(q, m −r, δε)]. Summing over ε gives the count of all r-dimensional
non-degenerate subspaces. For r = 0 the only subspace is the zero space, corresponding
only to ε = 1; for r = m the only subspace is the whole space, whose discriminant must
be δ, so only ε = δ is taken. This gives (1). The first half of (2) is a definition; for the
second half, given S, both V+ = ker(S −I) and V−= ker(S + I) are non-degenerate
6
subspaces (distinct eigenspaces of a symmetric operator are mutually orthogonal and
V = V+ ⊕V−), and S is +1 on V+ and −1 on V−; conversely, given a non-degenerate
subspace U = V+, let S be +1 on U and −1 on U ⊥, then S is symmetric and S2 = I.
Thus involutions correspond bijectively to “an arbitrary non-degenerate subspace U”,
and the total is P
r Nr(q, m, δ) = F(q, m, δ). (3) is the special case of (2) with δ = 1,
m = n: the standard form has discriminant 1, and every S corresponds to a unique V+.
For (4), substitute (1) for r = 0, 1, 2, 3, 4 and simplify with Lemma 1. For n = 2: r = 0, 2
contribute 1 each; for r = 1 the two values of ε each give orbit size (q −χ(−1))/2, so the
sum is q −χ(−1), and the total is q+2−χ(−1). For n = 3: r = 0, 3 give 1 each; for r = 1
the two values of ε contribute q(q2−1)/[2(q−χ(−1))] and q(q2−1)/[2(q+χ(−1))], whose
sum is q2; r = 2 equals r = 1, and the total is 2q2 + 2. For n = 4: r = 0, 4 give 1 each;
r = 1 and r = 3 each contribute twice q(q2−1)/2 (after summing over ε, r = 1 contributes
q(q2 −1) in total, and so does r = 3), so these two layers total 2q(q2 −1); for r = 2 the
two values of ε contribute q2(q2 −1)2/[2(q −χ(−1))2] and q2(q2 −1)2/[2(q + χ(−1))2],
whose sum is the bracket term. This completes the proof.
□
What the label preserves. Theorem 1 turns the “general-rank count” of paper B into an
explicit finite sum whose every term is an integer, with no rounding and no asymptotic
error; the closed forms for n = 2, 3, 4 are its low-rank expansions, the n = 2 formula is
exactly q + 2 −χ(−1) measured in paper B, and n = 3, 4 give integer polynomials that
can be substituted directly. The count depends only on q, n and the discriminant class δ,
not on the particular symmetric matrix; it is therefore “the total number of completions
when the public structure is given”, not the probability of some random matrix.
How it is misread. First, F(q, n, 1) counts symmetric orthogonal matrices, not orthog-
onal matrices: a general orthogonal matrix only satisfies STS = I, without ST = S, so
there are o(q, n, 1) of them, far more than N(q, n). Second, o(q, r, ε) in the Nr formula is
not the orthogonal group of all r-dimensional subspaces but the orthogonal group of the
restricted form on that subspace; replacing o(q, r, ε) by o(q, r, 1) produces a non-integer in
the ε = −1 term. Third, the n = 4 formula contains denominators (q ±χ(−1))2 but is an
integer as a whole; a machine check should divide exactly term by term before adding, or
bring to a common denominator first, not approximate in floating point and then round.
2.3
Interface with the rank-two formula of paper B
Paper B gives N(q, 2) = q + 2 −χ(−1) in rank two and checks it on small finite-
field tables. Part (4) of Theorem 1 at n = 2 agrees with it verbatim, so the rank-two
result of paper B becomes the boundary term of the general formula here rather than an
isolated observation. Moreover, 2q2 + 2 at n = 3 and the explicit expression at n = 4
give two extrapolable test points: for q = 3, N(3, 3) = 20 and N(3, 4) = 140; for q = 5,
N(5, 3) = 52 and N(5, 4) = 892; for q = 7, N(7, 3) = 100 and N(7, 4) = 3124. The first
low values (n = 2, 3, 4 at q = 3, n = 2, 3 at q = 5, n = 2 at q = 7) are checked item by
item against brute force in Section 9; the values at q = 5, n = 4 and q = 7, n = 3, 4 are
computed directly from the formula without full enumeration and are kept as checkable
predictions.
7
2.4
Discriminants and the boundary of the low-rank formulas
Theorem 1 requires q to be an odd prime power, because the proofs of Lemmas 1 and
2 use that 2 is invertible in Fq; when q is a power of 2 the boundary between symmetric
and alternating forms disappears and the discriminant square classes must be defined
separately. We do not extrapolate the formulas to powers of 2. Next, for n = 0 there is
only the empty matrix, N(q, 0) = 1, consistent with F(q, 0, 1) = 1; for n = 1, S = [±1],
N(q, 1) = 2, consistent with the two terms 1+1 of F(q, 1, 1). Again, formula (1) does not
apply when r = m and δ /∈{±1}, but here δ only takes the values ±1; for an odd prime
power q there are exactly two discriminant square classes. Finally, Theorem 1 gives the
total count, not the refinement by eigenvalue multiplicity; the refined version is given by
Theorem 3, and it cannot be recovered from the total alone, because one total can be
assembled from different multiplicity distributions.
3
The first-row fibre and distributions at fixed spaces
3.1
Trichotomy of the first-row fibre
Let S be an n × n symmetric orthogonal matrix and let v = Se1 be its first column
(since S is symmetric, its first row is vT). The condition vTv = 1 holds automatically
because STS = I. Conversely, take any unit vector v ∈Fn
q (⟨v, v⟩= 1); we ask how
many S satisfy Se1 = v. Write v = ae1 + w with a = v1 ∈Fq and w ∈Fn−1
q
; then
⟨w, w⟩= 1 −a2. Write L = ⟨w⟩. Theorem 2 gives the exact count in three cases.
Theorem 2 (Trichotomy of the first-row fibre). Let q be an odd prime power, n ≥2,
and v = ae1 + w ∈Fn
q with ⟨v, v⟩= 1. Denote Fib(v) = #{S ∈Mn(Fq) : ST = S, S2 =
In, Se1 = v}. Then:
1. If a2̸ = 1, then Fib(v) = F(q, n −2, χ(1 −a2)), where χ = χq; for n = 2 the value
is taken by the convention on F(q, 0, δ).
2. If a2 = 1 and w = 0 (that is, v = ±e1), then Fib(v) = F(q, n −1, 1) = N(q, n −1).
3. If a2 = 1 and w̸ = 0 (then w is necessarily a non-zero isotropic vector), then
Fib(v) =
n−3
X
r=0
qr Nr(q, n −3, χ(−1)),
where for n = 3 the sum has only the term r = 0 with N0 = 1; for n = 3 and
χ(−1) = −1 no non-zero isotropic w exists, so this branch does not occur.
What the label preserves. an exact count or structural description of a finite object, fixed
by explicit parameters, with no claim of computational difficulty. How it is misread. being
read as a hardness proof, or an asymptotic condition as a numerical approximation for
small parameters.
Proof. We first establish two basic facts. Since S is symmetric and Se1 = v, we have
Sv = S2e1 = e1; and for all x, y, ⟨Sx, y⟩= ⟨x, Sy⟩. We now treat the cases.
8
Case (1): a2̸ = 1. Put u+ = e1 + v and u−= e1 −v. Then u+̸ = 0 (since a̸ = −1),
u−̸ = 0 (since a̸ = 1), ⟨u+, u−⟩= 1 −1 = 0, and ⟨u+, u+⟩= 2(1 + a), ⟨u−, u−⟩= 2(1 −a).
Since a2̸ = 1, both norms are non-zero, so U0 = span(u+, u−) is non-degenerate with
discriminant square class (1 + a)(1 −a) = 1 −a2. Since Su+ = u+ and Su−= −u−,
U0 is S-invariant; since S is an isometry, U ⊥
0 is also S-invariant. Hence the restriction
of S to W = U ⊥
0 is a symmetric orthogonal involution; conversely, given any symmetric
orthogonal involution T on W = U ⊥
0 , let S be +1 on u+, −1 on u−and T on W;
then S is symmetric, S2 = I and Se1 = v. Therefore Fib(v) = F(q, n −2, δW), where
δW = ∆(V )/∆(U0) = 1/(1 −a2) = 1 −a2 (inversion does not change a square class),
that is χ(1 −a2). For n = 2 one has W = 0, and by the convention F(q, 0, 1) = 1,
F(q, 0, −1) = 0, the formula still holds.
Case (2): a2 = 1 and w = 0, so v = ±e1. Then Se1 = ±e1, so S acts as ±1 on the
line ⟨e1⟩. Its orthogonal complement W = ⟨e1⟩⊥has dimension n −1 and discriminant
∆(V )/1 = 1 (since ⟨e1, e1⟩= 1). S preserves W and restricts to a symmetric orthogonal
involution there; conversely, any symmetric orthogonal involution on W, glued with ±1
on ⟨e1⟩, gives an S. Hence Fib(v) = F(q, n −1, 1) = N(q, n −1).
Case (3): a2 = 1 and w̸ = 0. From ⟨v, v⟩= 1 we get ⟨w, w⟩= 0, so L = span(w) is an
isotropic line. From Sv = e1 and Se1 = v we compute Sw = −aw: indeed S(ae1+w) = e1,
while S(ae1) = a(ae1 + w), and subtracting gives Sw = −aw. Put u+ = e1 + (a/2)w (2
is invertible in Fq). A direct computation gives Su+ = au+ and ⟨u+, u+⟩= 1 (since w
is isotropic), so W0 = u⊥
+ is non-degenerate of dimension n −1 and discriminant 1, and
S preserves W0. On W0 the eigenvalues of S are ±1, and w ∈W0 satisfies Sw = −aw.
Let E = {x ∈W0 : Sx = −ax}; then E is a non-degenerate subspace of W0 containing
L. Conversely, given any non-degenerate subspace E of W0 containing L, let S be a on
u+, −a on E and +a on E⊥; then S is a symmetric orthogonal involution with Se1 = v
(checked directly by expanding e1 = u+ −(a/2)w). Thus E and the S with Se1 = v
correspond bijectively.
It remains to count the non-degenerate subspaces E of W0 containing L. Put U = E⊥
(orthogonal complement inside W0). Since E is non-degenerate and L ⊂E, U is a non-
degenerate subspace of W0 with U ⊂L⊥∩W0 and U ∩L = 0; conversely, a subspace
U of W0 with U non-degenerate, U ⊂L⊥∩W0 and U ∩L = 0 gives E = U ⊥⊃L.
Now L⊥∩W0 has dimension n −2 and radical L, and the quotient K = (L⊥∩W0)/L
has dimension n −3 and inherits a non-degenerate symmetric form. Its discriminant
follows from W0 = H ⊥K (H the hyperbolic plane spanned by L and a paired vector,
discriminant −1): ∆(K) = ∆(W0)/(−1) = −1, that is the square class of χ(−1). The
preimage in L⊥∩W0 of each r-dimensional non-degenerate subspace ¯U ⊂K is not
unique: after fixing one linear section, all lifts are graphs of linear maps ¯U →L, there
are qr of them, and they are pairwise distinct, all non-degenerate and all disjoint from
L. Hence Fib(v) = P
r qrNr(q, n −3, χ(−1)). The range is 0 ≤r ≤n −3; for n = 3, K
is 0-dimensional, r = 0, and W0 is a two-dimensional space of discriminant 1 in which
a non-zero isotropic w exists if and only if χ(−1) = 1, and the formula gives 1. This
completes the proof.
□
What the label preserves. Theorem 2 writes “how much freedom remains after the first
row is known” as exact values in three cases: for a2̸ = 1 there remains all involutions of
9
an orthogonal space of one dimension less; for v = ±e1 there remain all involutions of the
whole orthogonal complement; for a2 = 1 with w non-zero isotropic the remaining fibre
is not all involutions of some lower-dimensional space but a sum of the non-degenerate
subspaces of the quotient in each dimension weighted by qr, the weight qr being exactly
the number of choices of linear map when a subspace of the quotient is lifted to the whole
space. This term is the complete answer to the “partial row completion” problem of
paper B in the first-row case.
How it is misread. First, the weight qr of the third case cannot be omitted: writing
F(q, n−3, χ(−1)) instead gives 2 at q = 3, n = 4, v = (1, 1, 1, 1) while the actual fibre is 4;
the four completing matrices are given by the first row (1, 1, 1, 1) together with the 0, 1, 2
arrangements of the lower-right 3×3 block, and the machine check R2 books mismatches
of this type row by row. Second, “w non-zero isotropic” in case (3) already forces n ≥3;
for n = 2 the space W0 has no non-zero isotropic w and this branch cannot be used.
Third, Fib(v) counts only symmetric orthogonal matrices with first row fixed to v, not
first-row fibres of general orthogonal matrices; a general orthogonal matrix has first-row
fibre of size |O(n −1)|, different from the values of F here.
3.2
Finite check of the first-row fibre
Section 9, R2, checks whole fibres on three parameter sets: for q = 3, n = 3 there are
6 admissible first rows, all matching; for q = 5, n = 3 there are 30 admissible first rows,
all matching; for q = 3, n = 4 there are 24 admissible first rows, all matching. In the case
q = 3, n = 4 the 16 rows with the highest risk of mismatch are exactly those with a = ±1
and w a non-zero isotropic vector of F3
3; each such row has actual fibre 4; by case (3) of
Theorem 2, n −3 = 1, χ3(−1) = −1, K is a one-dimensional space of discriminant −1,
N0 = N1 = 1, and the weighted sum 1 + 3 = 4 matches row by row. There is also one
row with q = 5, n = 4, v = (1, 1, 2, 0) (a = 1, w = (1, 2, 0) isotropic): enumerating all
q6 = 15625 tuples of the six independent entries of the lower-right 3×3 block gives actual
fibre 6; the formula gives 1 + 5 = 6, and the two agree. This single-row check covers the
third case at q = 5 with χ(−1) = 1, complementary to q = 3 with χ(−1) = −1.
3.3
Distribution of the fixed-space dimension and the trace
Theorem 3 (Fixed-space dimension and trace). Let q be an odd prime power, n ≥1,
and let S range over the symmetric orthogonal matrices on V = Fn
q . Denote Ak(q, n) =
#{S : dim ker(S −I) = k}. Then for 0 ≤k ≤n,
Ak(q, n) =
X
ε∈{±1}
Nk(q, n, ε),
where only ε = 1 (the zero subspace) is taken for k = 0, only ε = 1 (the whole space
has discriminant 1) for k = n, and ε ∈{±1} for 0 < k < n. Moreover the trace tr(S)
takes only the values n −2k (0 ≤k ≤n), the number of matrices with trace n −2k is
exactly Ak(q, n); in particular Ak(q, n) = An−k(q, n). Consequently the distributions for
n = 2, 3, 4 are:
1. n = 2: 1 each at k = 0, 2, and q −χ(−1) at k = 1, total q + 2 −χ(−1);
10
2. n = 3: 1 each at k = 0, 3, and q2 each at k = 1, 2, total 2q2 + 2;
3. n = 4: 1 each at k = 0, 4, q(q2−1) each at k = 1, 3, and q2(q2−1)2[1/(q−χ(−1))2+
1/(q + χ(−1))2]/2 at k = 2, total N(q, 4) of Theorem 1.
What the label preserves. the branch that holds under the standing hypotheses stated
in Theorem 3. How it is misread. being read as an unconditional conclusion once those
hypotheses are dropped.
Proof. V+ = ker(S −I) is a non-degenerate subspace of dimension k and discriminant
ε; V−= V ⊥
+ has dimension n −k and discriminant 1/ε = ε. By part (1) of Theorem 1,
the number of non-degenerate subspaces of dimension k and discriminant ε is Nk(q, n, ε),
and summing over ε gives Ak(q, n). Since tr(S) = k · 1 + (n −k) · (−1) = 2k −n, a
fixed k corresponds to a unique trace, so the trace distribution equals the dimension
distribution. The orthogonal complement map V+ 7→V ⊥
+ gives equal A-values at k and
n −k (the discriminant changes sign but both sides are summed over the same range).
The low-rank values are read off the decompositions of Section 2 for n = 2, 3, 4: for n = 2,
k = 1 contributes q −χ(−1); for n = 3, k = 1, 2 contribute q2 each; for n = 4, k = 1, 3
contribute q(q2−1) each, and the two ε contributions at k = 2 combine into the displayed
expression.
□
What the label preserves. Theorem 3 shows that N(q, n) is not merely a total: it de-
composes exactly by fixed-space dimension and, equivalently, by trace. For n = 4 the
distribution is 1, q(q2−1), q2(q2−1)2[1/(q−χ(−1))2+1/(q+χ(−1))2]/2, q(q2−1), 1. For
q = 3 it is 1, 24, 90, 24, 1, total 140; for q = 5, n = 3 it is 1, 25, 25, 1, total 52. This answers
a boundary version of the “public entries and equation dimension” question of paper B:
if only the trace or only the fixed-space dimension is known, the public information does
not determine S, and the size of the remaining family is exactly Ak(q, n); if only the first
row is known, the remaining family is given by Theorem 2.
How it is misread. Ak(q, n) is not “the fixed-space distribution of a random symmetric
matrix” but “the number of symmetric orthogonal matrices whose fixed space has dimen-
sion k”; it has not been divided by the total N(q, n), and a probability requires dividing
by N(q, n) afterwards. Also, the trace value n −2k can only be an integer of the same
parity as n, so the number of matrices with any other trace is 0, not some term of the
formula.
3.4
Interface with the public-information problem of paper B
Paper B discusses “least sufficient public information”: if part of a row or part of the
entries is public, does the dimension of the solution space of the remaining equations
suffice to guarantee hiding? Theorems 2 and 3 give exact answers at two ends: at one
end only the first row is public, and the fibre is given in three cases; at the other end the
fixed-space dimension or the trace is public, and the fibre is Ak; if all entries are public
the fibre is 1. Intermediate cases (several arbitrary-position entries, noisy rows, standard-
model commitments) are not solved here, and the reason is not a shortage of counting
tools: arbitrary-position entries destroy the “first row–orthogonal complement” chain
decomposition, and the remaining object is in general no longer a single low-dimensional
non-degenerate space. This boundary is explicitly listed as still open in Section 10; the
11
first-row conclusions are not extrapolated to arbitrary positions.
4
Exact classification of the projective Burau image modulo p
4.1
Generators, centre and three identities
Take the reduced Burau representation of the three-strand braid group modulo p in
the form σ1 7→A = [ −2 1
0
1 ], σ2 7→B = [ 1
0
2 −2 ], where all entries are regarded as elements
of Fp, p an odd prime. Write Gp = ⟨A, B⟩≤GL2(Fp), let π : Gp →PGL2(Fp) be the
quotient by non-zero scalars, and ¯Gp = π(Gp). Write x = ABA, y = AB, C = AB−1.
Direct multiplication gives
AB =
0
−2
2
−2

,
x =
 0
−2
−4
0

,
C =
−1
−1/2
1
−1/2

,
and x2 = 8I, y3 = 8I. Since det A = det B = −2, we have det x = (−2)3 = −8 and
det y = (−2)2 = 4. Also x = yA (because x = ABA = (AB)A = yA), so A = y−1x; and
y = AB, so B = A−1y. Hence ⟨x, y⟩= ⟨A, B⟩= Gp; in the projective image likewise
⟨¯x, ¯y⟩= ¯Gp. This change of generators fixes the orders of x and y at 2 and 3 in the
projective sense, and is the key to excluding the dihedral and tetrahedral types.
4.2
The projective image theorem for p ≥13
Theorem 4 (Dickson lock of the projective image). Let p ≥13 be prime, A, B as above,
Gp = ⟨A, B⟩, ¯Gp = π(Gp) ≤PGL2(Fp), χ = χp. Then:
1. ¯Gp is contained in no Borel subgroup;
2. ¯Gp is contained in no torus normaliser (that is, no dihedral subgroup);
3. ¯Gp is isomorphic to none of A4, S4, A5;
4. ¯Gp = PSL2(Fp) when χ(−2) = 1, and ¯Gp = PGL2(Fp) when χ(−2) = −1.
What the label preserves. the branch that holds under the standing hypotheses stated
in Theorem 4. How it is misread. being read as an unconditional conclusion once those
hypotheses are dropped.
Proof. (1) In PGL2(Fp) a subgroup lies in a Borel subgroup if and only if all its elements
have a common fixed point on the projective line; equivalently A, B have a common fixed
point, equivalently x, y have a common fixed point (since A = y−1x and B = A−1y, a
common fixed point is closed under passing to the generators). Write a projective point
as (z : 1) (the point at infinity is checked separately: the lower-right entries of x and y
are 0 and −2, both non-zero, so infinity is not fixed by either). Now x(z, 1) = (−2, −4z),
collinear with (z, 1) if and only if −4z2 = −2, that is z2 = 1/2; and y(z, 1) = (−2, 2z −2),
collinear with (z, 1) if and only if z(2z −2) = −2, that is z2 −z + 1 = 0. Combining:
substituting z2 = 1/2 into the second gives z = 3/2, and back-substitution gives 9/4 =
1/2, that is 9 = 2, p = 7. Hence for p ≥13 there is no common fixed point and ¯Gp is in
no Borel subgroup.
12
(2) Suppose ¯Gp lies in some torus normaliser N(T). Any torus normaliser in PGL2 is
dihedral or cyclic, so any subgroup K = ⟨¯x, ¯y⟩is again dihedral or cyclic. Since ¯y has
projective order 3 (y3 = 8I and y is not scalar) and ¯x has projective order 2 (x2 = 8I
and x is not scalar), a subgroup of a dihedral or cyclic group generated by an element of
order 2 and an element of order 3 must make ⟨¯y⟩normal (if K is cyclic it is abelian; if K
is dihedral, the order-3 subgroup lies in the cyclic rotation subgroup and is characteristic,
hence normal in K). Therefore ¯x must normalise ⟨¯y⟩, that is ¯x¯y¯x−1 ∈{¯y, ¯y2}. Compute
xyx (and x−1 differs from x by the scalar 8, so is the same in the projective image):
xyx =
−16
8
−32
0

∼
2
−1
4
0

.
While y =
 0 −2
2 −2

and y2 =
 −4 4
−4 0

. If [ 2 −1
4
0 ] ∼y, then the lower-right entry −2λ = 0
forces λ = 0, a contradiction; if it is ∼y2, then from 2 = −4λ and −1 = 4λ by division
one gets 2 = 1 (that is 2 = 0), a contradiction for an odd prime p. Hence ¯x does not
normalise ⟨¯y⟩, and ¯Gp is in no torus normaliser.
(3) Let C = AB−1 =
h
−1 −1/2
1
−1/2
i
. Direct computation gives the upper-right entries of
Ck for 1 ≤k ≤6 as
−1/2,
3/4,
−5/8,
3/16,
11/32,
−45/64.
The denominators are powers of 2 and the numerators are ±1, ±3, ±5, ±11, ±45; for
p ≥13 none of these numerators is divisible by p, so all upper-right entries are non-zero,
hence Ck is not scalar and the projective order of C in PGL2 exceeds 6. But the largest
element order in A4, S4, A5 is 3, 4, 5 respectively (A4 has orders 1, 2, 3; S4 has 1, 2, 3, 4; A5
has 1, 2, 3, 5), so ¯Gp is isomorphic to none of the three.
(4) By Dickson’s classification of subgroups of PGL2(Fp) (see Appendix B): for odd
prime p, any subgroup that lies in no Borel subgroup, in no torus normaliser and is
isomorphic to none of A4, S4, A5 must be PSL2(Fp) or PGL2(Fp).
By (1)–(3), ¯Gp ∈
{PSL2(Fp), PGL2(Fp)}. Now decide by the determinant: in PGL2, PSL2 is exactly the
subgroup of determinant in the square class; det A = det B = −2. If χ(−2) = 1, then
−2 is a square, the images of A and B lie in PSL2, so ¯Gp ≤PSL2, and with the two
alternatives ¯Gp = PSL2; if χ(−2) = −1, the image of A does not lie in PSL2, so ¯Gp is
not contained in PSL2 and can only be PGL2.
□
What the label preserves. Theorem 4 splits the open problem of paper C, “is there a
closed form for the order of the Burau image modulo p”, into the first of two steps: the
projective image has only two possibilities, decided by computing the Legendre symbol
χp(−2), without enumerating the whole group. For p ≥13 any argument about the
structure of the image can first be carried out in PGL2 and then χ(−2) decides PSL
or PGL; this reduces a uniform argument over infinitely many primes to three fixed
computations of fixed points, orders and normalisers.
How it is misread. First, “the projective order of C exceeds 6” is used only to exclude
A4, S4, A5, not to exclude dihedral groups, because a dihedral group can have elements
of arbitrarily large order; dihedral groups are excluded by ¯x not normalising ⟨¯y⟩, that is
¯x¯y¯x−1̸ = ¯y, ¯y2. Second, “−2 is a square” decides membership of PSL2 inside PGL2, not
13
whether Gp = SL2; Gp contains matrices of determinant −2, so it is never contained in
SL2, rather it contains SL2 (Theorem 6). Third, Theorem 4 holds only for p ≥13; at
p = 3, 5, 7, 11 the fixed-point, order-of-C and normaliser arguments fail at different steps
and require the separate table of Theorem 5.
Gp = ⟨A, B⟩
generators A, B
det = −2
no Borel
fixed points
force p = 7
no dihedral
¯x does not
normalise ⟨¯y⟩
no A4, S4, A5
projective order
of C exceeds 6
Dickson
classification
¯Gp ∈
{PSL2(Fp),
PGL2(Fp)}
χp(−2) = 1
¯Gp = PSL2(Fp)
χp(−2) = −1
¯Gp = PGL2(Fp)
small primes p
=
3, 5, 7, 11: the three exclusions fail at different steps; the closure enu-
meration of Theorem 5 gives |Gp|
=
24, 96, 42, 600 and ¯Gp
=
A4, S4, C7 ⋊C6, A5
Figure 4.1: Structure of the proof of Theorem 4. The three exclusions eliminate the Borel,
dihedral and sporadic alternatives of the Dickson list for p ≥13; the Legendre symbol χp(−2)
decides between the remaining two, and the four small primes fall to the computer-assisted
enumeration of Theorem 5.
4.3
The small-prime exceptions
Theorem 5 (Exact image groups at four small primes). For p = 3, 5, 7, 11, the order
of Gp = ⟨A, B⟩, the scalar intersection, the order of the projective image, the order of
the intersection with SL2 and the projective type are as in Table 4.1. For p = 5, 7, 11
the actual image order differs from the closed-form value p(p2 −1) ordp(−2); for p = 3
the actual image order 24 equals the closed-form value 24 numerically, but its structure is
fixed separately by closure enumeration and is not deduced from the commutator argument
of Theorem 6.
What the label preserves. the branch that holds under the standing hypotheses stated in
the group of Section 4.3, small primes. How it is misread. being read as an unconditional
conclusion once those hypotheses are dropped.
Table 4.1: The Burau image for p = 3, 5, 7, 11: closure enumeration modulo p.
p
|Gp|
|Gp ∩F∗
pI|
| ¯Gp|
|Gp ∩SL2 |
projective type
ordp(−2)
ordp(8)
closed-form value
3
24
2
12
24
A4
1
2
24
5
96
4
24
24
S4
4
4
480
7
42
1
42
7
C7 ⋊C6 (Borel)
6
1
2016
11
600
10
60
120
A5
5
10
6600
Proof (computer-assisted). Algorithm C.1: start from H0 = {I}, repeatedly multiply
every element of the current set on the left by A, A−1, B, B−1 and add the new matrices,
until the set no longer grows; all multiplications and inversions are carried out in Z/pZ.
14
When the closure is stable, |Gp| is the size of the set; the scalar intersection is the
number of matrices with b = c = 0 and a = d; the projective order is |Gp|/|Gp ∩F∗
pI|; the
intersection with SL2 is the number of elements with ad −bc = 1. For p = 3, 5, 7, 11 one
obtains orders 24, 96, 42, 600, scalar intersections 2, 4, 1, 10, projective orders 12, 24, 42, 60,
and SL-intersections 24, 24, 7, 120. The projective type is determined by the element order
spectrum of the projective group: at p = 3 the spectrum is 112338 and the order is 12,
hence A4; at p = 5 it is 11293846 and the order is 24, hence S4; at p = 7 there are
elements of order 7 and the order is 42, hence the Borel subgroup C7 ⋊C6; at p = 11
it is 11215320524 and the order is 60, hence A5. The entries ordp(−2) and ordp(8) in the
table are obtained by repeated multiplication, and the column of closed-form values is
computed as | SL2(Fp)| · ordp(−2) = p(p2 −1) ordp(−2); the closed-form values of the
rows p = 5, 7, 11 all differ from |Gp|; the closed-form value 24 of the row p = 3 equals
the actual value 24, but the projective type and scalar structure are still listed from the
closure table. All intermediate sets and final readings are checkable in the script output
of Appendix C.
□
What the label preserves. Theorem 5 supplies the three finite measurements of paper C
(the values 96, 42, 600 at p = 5, 7, 11) with a uniform modulo-p convention and includes
p = 3 as well; the four exceptions are not “errors of the formula” but genuine appearances
of the low-order subgroups A4, S4, A5 and the Borel subgroup of the Dickson list at small
primes: at p = 5 the projective image is S4, at p = 11 it is A5, at p = 7 it is the order-42
Borel subgroup, and at p = 3 it is A4. These exceptions also explain why the numerical
table of paper C could not be extrapolated directly: p = 5, 7, 11 fall exactly in the range
of primes where low-order subgroups exist.
How it is misread. First, the “closed-form value” column of Table 4.1 is not a prediction
but a comparison value obtained by applying the formula of Theorem 6 to small primes;
it is visibly larger than the actual value, which shows that the conclusion of Theorem 6
(Gp contains SL2) holds only for p ≥13, and the closed form must not be mistaken for a
statement about all primes. Second, the closed-form value 24 at p = 3 happens to equal
the actual value 24; this is a numerical coincidence, and G3 = SL2(F3) is not deduced
from the commutator argument of Theorem 6 but is still treated as an exception. Third,
the projective type in the table is identified from the element order spectrum together
with the Dickson list, not from the group order alone; for example, there is more than
one group of order 24 besides S4, so the order spectrum must be compared as well.
5
The full image, commutators and the central kernel
5.1
The commutator theorem
Theorem 4 determines only the projective image. To obtain the order of the full image
Gp itself one still has to prove that Gp contains SL2(Fp). This step cannot be deduced from
“the determinant is a square or a non-square” alone, because the determinant controls
only the quotient G/(G∩SL2), not the intersection. The next theorem excludes index-two
subgroups by Dickson’s classification of subgroups of SL2 and shows that the commutator
15
subgroup of Gp is exactly SL2.
Theorem 6 (Commutator and order of the full image). Let p ≥13 be prime, Gp =
⟨A, B⟩, H = ⟨−2⟩≤F∗
p, m = ordp(−2). Then:
1. [Gp, Gp] = SL2(Fp);
2. Gp = det−1(H) = {M ∈GL2(Fp) : det(M) ∈H};
3. |Gp| = | SL2(Fp)| · |H| = p(p2 −1) · ordp(−2);
4. Gp ∩SL2(Fp) = SL2(Fp) and Gp/ SL2(Fp) ∼= H; the quotient has order m, and
[GL2(Fp) : Gp] = (p −1)/m;
5. For any M ∈GL2(Fp), M ∈Gp if and only if det(M) ∈⟨−2⟩.
What the label preserves. the branch that holds under the standing hypotheses stated
in Theorem 6. How it is misread. being read as an unconditional conclusion once those
hypotheses are dropped.
Proof. (1) Write G′ = [Gp, Gp]. Since det is a homomorphism and its target F∗
p is abelian,
det(G′) = 1, so G′ ≤SL2(Fp).
Projecting G′ to PGL2 gives π(G′) = [ ¯Gp, ¯Gp].
By
Theorem 4, ¯Gp is PSL2(Fp) or PGL2(Fp). For p ≥13, PSL2(Fp) is simple and perfect, so
[PSL2, PSL2] = PSL2; and PGL2 / PSL2 is an abelian group of order 2, so [PGL2, PGL2] ≤
PSL2, which together with the perfection of PSL2 gives [PGL2, PGL2] = PSL2. Hence in
both cases π(G′) = PSL2(Fp).
The kernel of π on SL2(Fp) is {±I}, of order 2.
Hence |G′| = | PSL2(Fp)| or
2| PSL2(Fp)| = | SL2(Fp)|. If |G′| = | SL2(Fp)|, then G′ = SL2(Fp) and the conclusion
holds. It remains to exclude |G′| = | PSL2(Fp)|. If this happened, then G′ ≤SL2(Fp)
and |G′| = | SL2(Fp)|/2, so G′ would be an index-two subgroup of SL2(Fp) with
G′ ∩{±I} = {I}, that is G′ would be projectively isomorphic to PSL2(Fp). Note that
for odd prime p the number | PSL2(Fp)| = p(p2 −1)/2 is even; by Cauchy’s theorem G′
contains an element g of order 2. In SL2(Fp), an element g of order 2 satisfies g2 = I and
det g = 1: if g̸ = ±I then g is diagonalisable with eigenvalues 1, −1 and determinant −1,
a contradiction; if g = I it is not of order 2; hence the only element of order 2 is −I. So
−I ∈G′, contradicting G′ ∩{±I} = {I}. Therefore |G′| cannot be | PSL2(Fp)| and must
be | SL2(Fp)|, that is G′ = SL2(Fp).
(2) First Gp ≤det−1(H): det A = det B = −2, so det(Gp) ⊆⟨−2⟩= H. For the
reverse inclusion, take any M ∈GL2(Fp) with det(M) ∈H, choose h ∈Gp with det(h) =
det(M) (since det(Gp) = H, and the images of A, B generate H; more concretely, det(Gp)
contains −2, hence contains all of H). Then det(Mh−1) = 1, so Mh−1 ∈SL2(Fp) = G′ ≤
Gp; and h ∈Gp, hence M = (Mh−1)h ∈Gp. The two inclusions give (2).
(3) By (2), |Gp| = | SL2(Fp)| · |H|. Since | SL2(Fp)| = | GL2(Fp)|/(p −1) = [p(p −
1)2(p + 1)]/(p −1) = p(p2 −1) and |H| = m, (3) follows.
(4) Gp ∩SL2(Fp) clearly contains G′ = SL2(Fp), and the reverse inclusion follows
because the intersection lies in SL2. The determinant gives a surjection Gp →H with
kernel Gp ∩SL2(Fp) = SL2(Fp), so Gp/ SL2(Fp) ∼= H. Finally | GL2(Fp)| = p(p −1)2(p +
1) = (p −1) · p(p2 −1) = (p −1)| SL2(Fp)|, so the index is (p −1)/m.
16
(5) This is the elementwise form of (2).
□
What the label preserves. Theorem 6 determines the full image for p ≥13 completely:
it is not only “large” but has a form described by the determinant, Gp = det−1(⟨−2⟩),
with commutator subgroup exactly SL2. Hence the image order is no longer an unknown
quantity but the product of p(p2 −1) and the multiplicative order of −2 modulo p;
structurally, Gp is assembled from SL2 and the cyclic quotient H. Paper C previously
listed the image orders 96, 42, 600 at p = 5, 7, 11 as finite measurements and asked whether
a closed form exists; the answer here is that for p ≥13 the closed form is the one above,
and that p = 5, 7, 11 are exceptions where low-order subgroups really occur, not fitting
errors of the formula; the closed-form value 24 at p = 3 equals the measurement but is
still listed separately as an exception and is not deduced from Theorem 6.
How it is misread. First, “Gp contains SL2” does not mean Gp = GL2; when χ(−2) = 1
the group H is only part of the square subgroup (of order ordp(−2), possibly far below
(p −1)/2), so Gp is usually a proper subgroup of GL2 of index (p −1)/m. Second, “the
commutator is SL2” does not mean that every element of Gp is a commutator of two
elements of SL2; the commutator subgroup is the subgroup generated by commutators,
G′ = [G, G] is the group generated by all commutators and is not equal elementwise to
the set of single commutators. Third, “membership is decided by the determinant alone”
holds only for p ≥13; at small primes Gp ∩SL2 is not all of SL2, and the determinant
condition is only necessary, not sufficient.
5.2
The central kernel, the scalar intersection and the projective kernel
Theorem 7 (Central kernel and scalar intersection). Let p ≥13, let ρp : B3 →GL2(Fp)
be the reduced Burau representation, Gp = ρp(B3), H = ⟨−2⟩, m = ordp(−2), χ = χp.
Then:
1. The centre of B3 is Z(B3) = ⟨z⟩with z = (σ1σ2)3, and ρp(z) = 8I; the intersection
of the linear kernel with the centre is
ker(ρp) ∩Z(B3) = ordp(8) · Z
(that is zk ∈ker(ρp) ⇐⇒ordp(8) divides k).
2. The scalar matrices in Gp form Λ = {λI : λ2 ∈H}. Their number is 2m when
χ(−2) = 1 and m when χ(−2) = −1.
3. The projective kernel ker(π ◦ρp) contains all of Z(B3); and the kernel of the pro-
jection map π restricted to Gp is exactly Λ.
4. The projective image has order | ¯Gp| = p(p2 −1)/2 when χ(−2) = 1 and p(p2 −1)
when χ(−2) = −1; the proportion of the image in GL2 is m/(p −1).
What the label preserves. the branch that holds under the standing hypotheses stated
in Theorem 7. How it is misread. being read as an unconditional conclusion once those
hypotheses are dropped.
Proof. (1) The centre of B3 is generated by z = (σ1σ2)3, a standard fact on the three-
strand braid group (see [3], also [4]). Under the reduced Burau representation the images
17
of σ1, σ2 are A, B, and direct multiplication gives (AB)3 = 8I; since ρp is a homomor-
phism, ρp(z) = ρp((σ1σ2)3) = (AB)3 = 8I. Hence the image of zk is 8kI, which equals I
if and only if 8k ≡1 (mod p), that is ordp(8) divides k. This gives (1).
(2) λI ∈Gp if and only if det(λI) = λ2 ∈H (by Theorem 6(5)). In the cyclic group F∗
p
the squaring map λ 7→λ2 has kernel {±1} and image the square subgroup. If χ(−2) = 1,
then H is generated by a square, so H lies in the square subgroup and the preimage of
H under squaring has size 2|H| = 2m. If χ(−2) = −1, then exactly half of the elements
of H are squares (H is cyclic of even order and the generator has odd exponent), and the
preimage has size 2 · (m/2) = m. This gives (2).
(3) For every k, ρp(zk) = 8kI is scalar, so π ◦ρp(zk) = I and the whole of Z(B3) lies
in the projective kernel. On the other hand the kernel of π inside Gp is by definition
Gp ∩F∗
pI, which is Λ of (2); the full preimage of Λ under π ◦ρp is larger than the centre,
but the inclusion already shows that the projective representation is not faithful on the
centre. The second half of (3) holds by the definition of π.
(4) By Theorem 4, ¯Gp is PSL2 or PGL2; their orders are | SL2 |/2 = p(p2 −1)/2 and
| PGL2 | = | GL2 |/(p −1) = p(p2 −1). By (3) one may also verify by dividing |Gp| by the
number of scalars: for χ = 1, |Gp| = p(p2−1)m and the scalar number is 2m, the quotient
is p(p2−1)/2; for χ = −1, the scalar number is m and the quotient is p(p2−1), consistent.
The proportion m/(p −1) follows from |Gp|/| GL2 | = (p(p2 −1)m)/(p(p −1)2(p + 1)) =
(m(p+1))/((p−1)(p+1)) = m/(p−1), and is also the reciprocal of the index (p−1)/m.
□
What the label preserves. Theorem 7 gives three operational criteria. First, to decide
whether zk lies in the linear kernel of the Burau representation modulo p, one only has
to check whether ordp(8) divides k; this is far cheaper than enumerating group elements.
Second, to decide whether M ∈GL2(Fp) belongs to Gp for p ≥13, one only has to check
whether det(M) belongs to ⟨−2⟩; this is the most direct structural statement of paper
C on “whether the Burau image can serve as a finite cryptographic object”: the image
group has no hidden further subgroup obstruction, and the membership problem reduces
to a multiplicative-subgroup membership problem of discrete-logarithm type. Third, the
projective representation kills the whole central kernel, so any construction using the
centre of B3 as a secret is invisible at the projective level; at the linear level the centre
retains only the period ordp(8), and the remaining powers also fall into the kernel.
How it is misread. First, ordp(8) and ordp(−2) are in general different; in Table 9.3,
at p = 7 one has ord7(8) = 1 while ord7(−2) = 6, and at p = 11 one has ord11(8) = 10
while ord11(−2) = 5, so the period of the central kernel must not be confused with
m in the order formula of the full image. Second, the number of scalars is 2m when
χ(−2) = 1 and m when χ = −1, not always 2m; the reason is that whether H lies in the
square subgroup depends on the quadratic character of −2. Third, the projective kernel
containing Z(B3) does not mean that the linear kernel contains Z(B3): ρp(zk) = 8kI
equals I only when ordp(8) divides k, and for other k it is a non-trivial scalar; confusing
“projective kernel” with “linear kernel” would wrongly treat the whole centre of B3 as
kernel of the representation.
18
5.3
Examples and checks
For p = 13: −2 = 11 is a non-square (χ = −1), ord13(11) = 12, ord13(8) = 4.
Theorem 6 predicts |G13| = 13 · 168 · 12 = 26208, and Theorem 7 predicts 12 scalars,
projective order 2184 and SL-intersection 2184; the measurement R3 of Section 9 gives
exactly 26208, 12, 2184, 2184, all four entries matching. For p = 17: −2 = 15 is a square
(χ = 1), ord17(15) = 8, ord17(8) = 8; the formula gives 17·288·8 = 39168, with 16 scalars,
projective order 2448 and SL-intersection 4896; the measurement matches all four entries.
For p = 19: −2 = 17 is a square, ord19(17) = 9, ord19(8) = 6; the formula gives 19·360·9 =
61560, with 18 scalars, projective order 3420 and SL-intersection 6840; the measurement
matches all entries. The same holds item by item for p = 23, 29, 31, 37, 41, 43, see Table 9.3
in Section 9.
6
Public
coordinates,
minimal
determining
sets
and
low-
dimensional fibres
Paper D advanced the public disclosure of a symmetric orthogonal matrix from “a
whole row” to “coordinate by coordinate”: given a subset T ⊆En of upper-triangular
coordinates, is the projection S 7→S|T injective on Ωn(q), and how large is the fibre over
a given assignment? This section condenses the question into Theorems 8 and 9, and
separates it from the whole-row fibres and trace distributions of Sections 2 and 3.
6.1
The complete criterion for coordinate determining sets
Let q be an odd prime power, V = Fn
q with the standard form, Ωn(q) = {S ∈Mn(Fq) :
ST = S, S2 = In} and N(q, n) = |Ωn(q)|. Let En = {(i, j) : 1 ≤i ≤j ≤n} be the
upper-triangular coordinate set, |En| = n(n + 1)/2. For T ⊆En and an assignment
v : T →Fq, call v consistent if some S ∈Ωn(q) satisfies S|T = v; the fibre is NT(v) =
#{S ∈Ωn(q) : S|T = v}. Call T a determining set if S 7→S|T is injective on Ωn(q). Note
that T records matrix coordinates, not global quantities such as a whole row, the trace
or the fixed-space dimension.
Theorem 8 (Complete criterion for coordinate determining sets). Let q be an odd prime
power and n ≥2. For T ⊆En, T is a determining set if and only if T = En. Every
proper subset T admits a consistent partial assignment v with NT(v) ≥2.
What the label preserves.
the two-way equivalence stated for coordinate determining
sets: both directions hold in the given class, and dropping either direction leaves only a
one-sided implication. How it is misread. being read as a sufficient condition used alone.
Proof. Sufficiency is clear: knowing all upper-triangular coordinates means knowing the
whole symmetric matrix. For necessity, let T̸ = En and pick e ∈En \ T. If e = (i, i)
is a diagonal coordinate, take S = In and S′ = diag(1, . . . , 1, −1, 1, . . . , 1) (only the i-th
diagonal entry is −1); both are symmetric and square to In, they differ only at (i, i),
hence agree on T while being distinct matrices. If e = (i, j) with i < j is a strictly
19
upper-triangular coordinate, take S with the 2 × 2 block on coordinates {i, j} equal to
0
1
1
0

and all other diagonal entries 1, all other off-diagonal entries 0; take S′ with the
corresponding block
 0
−1
−1
0

and all other positions as in S. Both are symmetric and
square to In, and they differ only at (i, j) and (j, i); since T records only upper-triangular
coordinates and does not contain (i, j), they agree on T. Because q is odd, 1̸ = −1, so
S̸ = S′. The common assignment on T yields a consistent v with NT(v) ≥2.
What the label preserves.
Theorem 8 settles the minimal-sufficiency problem for
coordinate-by-coordinate disclosure completely: in the model where only upper-triangular
entries are made public, no genuine part of the entries determines the whole family
uniquely; any scheme that withholds a single coordinate leaves at least two completions.
It does not conflict with Theorems 2 and 3: the latter disclose a whole row, the trace or
the fixed-space dimension, which are not coordinate subsets of En, and their fibres may
be larger than one and may have exact formulas. The two kinds of disclosure must be
stated separately.
How it is misread. First, T = En being a determining set does not mean that disclosing
all entries is information-theoretically the most economical scheme; if one allows global
quantities such as the trace or the fixed-space dimension, the disclosed data are not a
coordinate subset and the problem has changed. Second, the “at least 2” of Theorem 8
is a lower bound on the fibre over some consistent assignment, not the exact fibre over
every partial assignment; for some T and some assignments the fibre may be very large.
Third, the 2 × 2 flip-block construction works only in odd characteristic; when q is a
power of two, 1 = −1 and the construction breaks down.
6.2
Coordinate fibres in dimensions two and three
Theorem 9 (Coordinate fibres in dimensions two and three, and the reflection bijection).
Let q be an odd prime power, χ = χq, Ωn(q) as above. Then:
(1) For n = 2: first-row fibre: given (a, b), it is 0 if a2 + b2̸ = 1; it is 1 if a2 + b2 = 1
and b̸ = 0; it is 2 if a2 + b2 = 1 and b = 0 (that is, a = ±1). Diagonal fibre: given
(a, d), it is, if a = d, equal to 2 for a = 0, to 1 for a = ±1 and to 0 otherwise; if
a = −d, it equals 1 + χ(1 −a2); if a̸ = ±d, it is 0.
(2) For n = 3: for v = (a, b, c) ∈F3
q, the first-row fibre F(v) = #{S ∈Ω3(q) : Se1 = v}
satisfies: F(v) = 0 if a2 + b2 + c2̸ = 1; F(v) = N(q, 2) = q + 2 −χ(−1) if v = ±e1;
F(v) = 2 if a2 + b2 + c2 = 1 and a2̸ = 1; F(v) = 1 if a2 + b2 + c2 = 1, a2 = 1 and
(b, c)̸ = (0, 0), a branch that exists only when χ(−1) = 1.
(3) For a non-isotropic line L = ⟨v⟩(⟨v, v⟩̸ = 0), the reflection RL(x) = x−2⟨x,v⟩
⟨v,v⟩v gives
a bijection from non-isotropic lines to those matrices in Ωn(q) with dim ker(S−I) =
n −1. For n = 3, the distribution by the integer trace tr(S) = dim ker(S −I) −
dim ker(S + I) has 1, q2, q2, 1 matrices at tr = 3, 1, −1, −3 respectively.
What the label preserves. an exact count or structural description of a finite object, fixed
by explicit parameters, with no claim of computational difficulty. How it is misread. being
20
read as a hardness proof, or an asymptotic condition as a numerical approximation for
small parameters.
Proof. (1) For n = 2 write S =
a
b
b
d

; S2 = I gives a2 +b2 = 1, b(a+d) = 0, b2 +d2 = 1.
If b̸ = 0 then d = −a is uniquely determined; if b = 0 then a2 = d2 = 1 and d = ±1. The
first-row statements follow. For the diagonal case: when a = d, either b = 0 with a2 = 1
or b = ±1 with a = 0, giving 2 solutions for a = 0, 1 for a = ±1 and 0 otherwise; when
a = −d the equation b(a + d) = 0 holds automatically and only b2 = 1 −a2 remains,
hence 1 + χ(1 −a2) solutions; when a̸ = ±d, a2̸ = d2 contradicts a2 + b2 = d2 + b2 = 1.
(2) If a2+b2+c2̸ = 1, then since S preserves the inner product, ⟨Se1, Se1⟩= ⟨e1, e1⟩= 1,
so the fibre is empty. If v = ±e1, then S preserves ⟨e1⟩and its orthogonal complement,
and its restriction to the two-dimensional complement is an arbitrary element of Ω2(q),
so F(v) = N(q, 2). If a2̸ = 1, the plane P = span(e1, v) has Gram determinant 1−a2̸ = 0,
and on the basis (e1, v) the map S satisfies e1 7→v, v 7→e1 and is completely determined;
on the one-dimensional orthogonal complement it can only be ±1, so there are exactly
2 completions. If a2 = 1 and (b, c)̸ = (0, 0), then b2 + c2 = 0 from a2 + b2 + c2 = 1,
hence χ(−1) = 1; write c = λb with λ2 = −1, and set S =


1
b
c
b
d
e
c
e
f

; then S2 = I gives
d = −1 −λe, f = −1 + λe, e = λb2/2, so the solution is unique; the case a = −1 is
carried to the unique solution with a = 1 by S 7→−DSD with D = diag(1, −1, −1), and
is unique as well.
(3) The reflection RL acts as −1 on L and as 1 on L⊥, so it is symmetric, squares to
I and has +1-eigenspace L⊥; if RL = RM then the −1-eigenspaces coincide, so L = M.
Conversely, if S ∈Ωn(q) and dim ker(S −I) = n −1, then the −1-eigenspace is a
one-dimensional non-degenerate line L and S is exactly RL. For n = 3 there are q2 non-
isotropic lines, giving q2 matrices with tr = 1; negating gives q2 with tr = −1; S = ±I
give one each at tr = ±3. Here tr is the integer trace, not a field element of Fq; identifying
tr = 3 with −3 as field elements would merge two classes.
What the label preserves. Theorem 9 writes the low-dimensional fibres of paper D as
exact formulas that can be substituted directly: for n = 2 the first-row and diagonal
fibres involve only the quadratic character; for n = 3 the first-row fibre falls into four
classes according to the norm, a2 −1 and the isotropic branch; the reflection bijection
turns the trace distribution for n = 3 into the count q2 of non-isotropic lines.
How it is misread. First, the branch condition “(b, c)̸ = 0” in the fourth case for n = 3 is
empty when χ(−1) = −1 and must not be read as a branch that always exists. Second,
the trace distribution is taken over integer traces; at q = 3 the values tr = 3 and tr = −3
are congruent in F3 but remain two different classes. Third, the first-row fibre fixes only
the first row (first column), and cannot be extrapolated to arbitrary coordinate subsets;
the latter are governed by the completely different criterion of Theorem 8.
21
6.3
Interface with papers B and D
Theorem 8 answers the coordinate version of the “minimal sufficient public informa-
tion” question of paper B: if disclosure is restricted to upper-triangular coordinates, the
only minimal sufficient set is all of En; this negative conclusion of paper D is comple-
mentary to the positive counts of Sections 2 and 3.
The question of paper B about
the “minimal sufficient set of an arbitrary combination of entries”, if coordinates may
be mixed with global quantities such as the trace and the fixed-space dimension, is not
covered by Theorem 8 and remains open. The diagonal fibres for n = 2 and the four
first-row branches for n = 3 in Theorem 9 fill in the low-dimensional table of paper D;
these numbers describe fibre sizes only, not the computational complexity of recovering
the whole matrix from partial coordinates.
6.4
Finite check
R9 exhausts all qn(n+1)/2 symmetric matrices for q = 3, 5, 7 and filters S2 = In. For
n = 2 the values of |Ω2(q)| are 6, 6, 10, matching q + 2 −χ(−1); for n = 3 the values of
|Ω3(q)| are 20, 52, 100, matching 2q2 + 2. For the 26 = 64 coordinate subsets at n = 3 the
image cardinality of each projection is computed; for all three values of q only the full
set is determining, and the number of determining subsets is 1 in each case. For n = 3
the maximum fibres by coordinate count 1 to 5 are 16, 12, 8, 4, 2 at q = 3 and q = 5, and
32, 20, 10, 4, 2 at q = 7; all are compatible with the lower bound “at least 2” of Theorem 8
for proper subsets, and give finer finite readings. These checks cover only the listed q and
n = 2, 3 and do not replace the general proofs of Theorems 8 and 9.
7
Total-symmetry compression of commutative self-dual fusion
tables and low-rank classification
Paper E studies a layer weaker than fusion categories: it keeps only the four axioms of
commutativity, multiplicity-freeness, self-duality and integral associativity. This section
combines the compression theorem of paper E, the complete classification of ranks two
to four, the determining-set distributions and the integral-associativity calibration into
Theorems 10 and 11, and leaves rank five to Section 8.
7.1
Axioms and total-symmetry compression
Let r ≥1, I = {0, 1, . . . , r −1}, with 0 the unit object. A rank-r admissible fusion
table is a function N : I × I × I →{0, 1}, written N k
ij = N(i, j, k), satisfying: (V1) unit
axiom N k
0j = δjk, N k
i0 = δik; (V2) commutativity N k
ij = N k
ji; (V3) self-duality N k
ij = N j
ik;
(V4) integral associativity P
m∈I N m
ij N l
mk = P
m∈I N m
jkN l
im for all i, j, k, l. Two tables
N, N ′ are isomorphic if there is a bijection π : I →I fixing 0 with N π(k)
π(i)π(j) = N ′
ij
k for
all indices. Let Fr be the set of rank-r admissible tables. By (V2) and (V3) the free
coordinates may be taken to be the ternary multisets on {1, . . . , r −1}, denoted Cr, with
|Cr| = C(r + 1, 3).
22
Theorem 10 (Total-symmetry compression and the complete classification at ranks 2–4).
Let r ≥2.
(1) Under (V1)–(V3), N k
ij is totally symmetric in its three indices, all coordinates con-
taining 0 are fixed, the free coordinates are the ternary multisets in Cr, C(r + 1, 3)
in number, and the total number of candidate tables is 2C(r+1,3). For r = 2, 3, 4, 5
the numbers of free coordinates are 1, 4, 10, 20 and the numbers of candidates are
2, 16, 1,024, 1,048,576.
(2) |F2| = 2, and the number of isomorphism classes is 2.
(3) |F3| = 6, the number of isomorphism classes is 3, and every orbit contains 2 labelled
tables.
(4) |F4|
=
22, the number of isomorphism classes is 6;
the six orbits have
sizes
1, 6, 3, 3, 6, 3
and
automorphism
group
orders
6, 1, 2, 2, 1, 2.
Taking
the
nonzero
indices
{1, 2, 3},
the
six
representatives
are
A:
{123};
B:
{111, 122, 123};
C:
{111, 112, 122, 123, 222};
D:
{112, 113, 122, 223};
E:
{111, 112, 122, 123, 133, 222, 223}; F: {111, 112, 113, 123, 222, 333}.
(5) In the symmetry-compressed candidate space, the fractions satisfying integral asso-
ciativity at ranks 2, 3, 4 are 1, 3/8 and 11/512; for rank at most four there are at
most 1,024 candidates, and checking 44 = 256 integer equalities for each completes
the classification.
What the label preserves. an isomorphism at the level of structure: only isomorphism
classes or orbits are fixed, not the specific maps or representatives. How it is misread.
being read as a layer-by-layer or natural isomorphism, or as an isomorphism that can be
written down explicitly.
Proof. (1) Swapping the first two indices and swapping the last two indices generate
S3, so N k
ij depends only on the multiset {i, j, k}; coordinates containing 0 are fixed by
(V1), and the remaining free coordinates are the multisets of size three, with repetitions,
on {1, . . . , r −1}, whose number is C(r + 1, 3). Each multiset takes the value 0 or 1
independently, giving 2C(r+1,3) candidates; substituting r = 2, 3, 4, 5 gives 1, 4, 10, 20 and
2, 16, 1,024, 1,048,576.
(2) For r = 2 the only free coordinate is (1, 1, 1), which takes 0 or 1; both tables
satisfy (V4), and this coordinate is invariant under isomorphisms, so there are two non-
isomorphic classes.
(3) For r = 3 the 16 candidates are completed by (V1) and tested against all 34 = 81
quadruples; exactly 6 pass.
The transposition 1 ↔2, fixing 0, splits the six tables
into three orbits of size two, with representatives {122}, {122, 222}, {112, 122, 222}; the
numbers 1, 2, 3 of nonzero non-unit coordinates are invariant under isomorphism, so the
three classes are pairwise distinct.
(4) For r = 4 the 1,024 candidates are tested against all 44 = 256 integer equal-
ities; exactly 22 pass.
Merging by S3 orbits, the stabilisers of the six representa-
tives have sizes 6, 1, 2, 2, 1, 2, so by the orbit–stabiliser theorem the orbit sizes are
6/6, 6/1, 6/2, 6/2, 6/1, 6/2, namely 1, 6, 3, 3, 6, 3, summing to 22; the orbits are disjoint, so
23
the six representatives are pairwise non-isomorphic. The six representatives are listed in
the coordinate order (111, 112, 113, 122, 123, 133, 222, 223, 233, 333) by the nonzero non-
unit multisets taking the value 1; coordinates containing 0 are completed by (V1).
(5) The candidate counts are 2, 16, 1,024 and the passing counts are 2, 6, 22; the frac-
tions reduce to 1, 3/8, 11/512. For each candidate all r4 quadruples are tested one by
one; for r = 4 these are 256 integer equalities.
What the label preserves. Theorem 10 writes the low-rank classification of paper E as a
finite table that can be rechecked independently: the free coordinates shrink from r3 to
C(r + 1, 3), and rank four shrinks from 227 to 210; the correspondence between the 22
labelled tables and the 6 isomorphism classes is given by the orbit–stabiliser theorem.
How it is misread. First, an admissible table need not come from a fusion category; this
paper does not test F-symbols or the pentagon equation. Second, 22 is the number of
labelled tables and 6 the number of isomorphism classes; the two must not be confused.
Third, 11/512 is a passing fraction among candidates, not a probability.
Table 7.1: The six isomorphism classes of rank four: representatives.
class
non-unit multisets taking value 1
orbit size
| Aut |
A
{123}
1
6
B
{111, 122, 123}
6
1
C
{111, 112, 122, 123, 222}
3
2
D
{112, 113, 122, 223}
3
2
E
{111, 112, 122, 123, 133, 222, 223}
6
1
F
{111, 112, 113, 123, 222, 333}
3
2
7.2
Determining-set distributions
Theorem 11 (Determining-set distribution of rank three and rank four). (1) On F3,
among the four free coordinates only the full set is determining, the number of determining
sets is 1, and no subset of size at most three is determining. (2) On F4, among the 10
free coordinates no subset of size at most five is determining; the numbers of determining
sets of sizes 6, 7, 8, 9, 10 are 13, 34, 30, 10, 1; the total number of determining sets is 88
and the minimum determining-set size is 6.
What the label preserves. the branch that holds under the standing hypotheses stated for
determining-set distributions at ranks three and four. How it is misread. being read as
an unconditional conclusion once those hypotheses are dropped.
Proof. For T ⊆Cr, T is determining if and only if the number of images of N 7→N|T
on Fr equals |Fr|. Exhausting all subsets directly: for r = 3 there are 24 = 16 subsets,
the image cardinality is below 6 whenever the size is at most three, and only the full
set gives 6; for r = 4 there are 210 = 1,024 subsets, and counting subset by subset
gives 88 determining sets, with 13, 34, 30, 10, 1 at sizes 6 to 10 and 0 at size at most
five. Equivalently, take the difference set ∆(N, N ′) for each pair of distinct admissible
tables; T is determining if and only if T meets every difference set; at r = 4 there are
214 distinct difference sets, and the count of subsets hitting all of them agrees with the
image-cardinality criterion.
24
What the label preserves. Theorem 11 exhibits a phenomenon isomorphic in form but on
a different layer from Theorem 8: for symmetric orthogonal matrices the coordinate-by-
coordinate determining set is only the full set; for fusion tables, associativity compresses
the 22 tables into 6 classes, and smaller coordinate sets (minimum 6 out of 10) separate
all 22 tables. This “6” is a global quantity for the whole family F4, not the shortest
description of a single table.
How it is misread. First, determining sets refer to the whole family F4, not to a single N.
Second, the numbers 13, 34, 30, 10, 1 have denominators C(10, 6) = 210, C(10, 7) = 120,
C(10, 8) = 45, C(10, 9) = 10, C(10, 10) = 1 respectively, and are counts, not probabilities.
Third, the rank-three conclusion cannot be extrapolated to rank four and above.
7.3
Integral-associativity calibration and model boundary
The calibration point is that (V4) must be compared in the integers. At r = 4, the
1,024 candidates pass in 22 cases under integer comparison; if both sides of the sum are
compared modulo 2, then 64 pass, of which 42 are false positives caused by a difference
of 2 between the two sides being flattened. At r = 3 both comparisons give 6, so a pilot
at r = 3 alone cannot detect the modulo-two error; at rank five the candidate space is
larger still, and integer comparison remains mandatory.
The model boundary has three items. First, only commutative, multiplicity-free, self-
dual fusion tables under (V1)–(V4) are treated; non-commutative fusion rings, rings with
multiplicities greater than one, non-self-dual rings and rings with non-integer quantum
dimensions are not treated. Second, F-symbols, the pentagon equation and the triangle
equation are not treated; an admissible table need not be realizable as a fusion category.
Third, the finite readings of paper E cover only r ≤4; rank five is closed in Section 8,
and rank six and above remain open.
Relation to paper A: the public objects of paper A include local entries of fusion tables
and constraints on the matrices S, T; Theorems 10 and 11 treat only the weaker bare-
table layer and provide a finite calibration point for paper A, without claiming to imply
average-case hardness or categorical realizability for paper A.
8
Complete classification of rank-five fusion tables and their
determining sets
Paper E listed rank five as an explicit boundary: the number of free coordinates is
C(6, 3) = 20, the number of candidates is 220 = 1,048,576, and paper E gave neither the
number of passing tables, nor the number of isomorphism classes, nor the determining-set
distribution. This section closes that boundary in Theorems 12 and 13; all numbers are
read out by two independent enumerations of the same script together with a determining-
set count.
25
8.1
Candidate space and the two enumerations
At rank five the nonzero indices are {1, 2, 3, 4} and the 20 free coordinates are ordered
lexicographically as 111, 112, 113, 114, 122, 123, 124, 133, 134, 144, 222, 223, 224, 233,
234, 244, 333, 334, 344, 444; each candidate is a 20-bit 0/1 string. Associativity (V4) is
checked on all 54 = 625 quadruples; quadruples containing the index 0 hold automatically
by the unit axiom, leaving 44 = 256 nonzero quadruples, which after removing duplicates
under the symmetry of the equation give 154 independent equalities, each computed on
both sides in the integers. The enumeration is implemented along two independent routes:
the first sorts the 154 deduplicated equalities by constraint strength and filters candidates;
the second does not deduplicate and does not sort, and scans all 256 nonzero quadruples
one by one. Both routes traverse all 1,048,576 candidates and produce identical sets of
admissible bitmasks; the SHA-256 of the 132 bitmasks concatenated in increasing order is
05103f360d1d94ca41b1634131c604b69487aaa7a2a97ab25ec301527dd0d488; every sur-
viving candidate is then rechecked by an independent function over all 625 quadruples.
220 candidates
20 free co-
ordinates
route 1: 154 dedu-
plicated equalities,
sorted by strength
route 2: all 256
nonzero quadru-
ples, unsorted
132 admissible tables
identical bitmask sets
625-quadruple
integer recheck
of every survivor
S4 orbits: 10 classes,
sizes 4, 4, 8, 8, 12,
12, 12, 24, 24, 24
determining sets: 8,114 difference sets, subset-sum count on
the complement; 3,724 sets, minimum size 12 (Theorem 13)
Figure 8.1: The rank-five pipeline. Two independent integer enumerations of the 220
candidates give the same 132 admissible tables; each survivor is rechecked on all 625
quadruples; the S4 orbits give 10 classes. Below: the determining-set count.
8.2
Complete classification of rank five
Theorem 12 (Complete classification of rank-five fusion tables). The set F5 of admissible
rank-five tables contains exactly 132 labelled tables; under the action of S4 by permutations
of the nonzero indices fixing 0 they fall into exactly 10 isomorphism classes. The ten orbit
sizes are 4, 4, 8, 8, 12, 12, 12, 24, 24, 24, the stabiliser orders are 6, 6, 3, 3, 2, 2, 2, 1, 1, 1, and
the orbit sizes sum to 132. The fraction of candidates in the symmetry-compressed space
passing integral associativity is 132/1,048,576 = 33/262,144.
What the label preserves. an isomorphism at the level of structure: only isomorphism
classes or orbits are fixed, not the specific maps or representatives. How it is misread.
being read as a layer-by-layer or natural isomorphism, or as an isomorphism that can be
written down explicitly.
Proof (computer-assisted complete enumeration). In the coordinate order and by the two
enumerations of Section 8.1, all 220 = 1,048,576 candidates are tested one by one; route
one and route two give exactly the same 132 bitmasks, and every admissible table passes
26
an independent integral check over all 625 quadruples. The 24 permutations of S4 fixing
0 act on the 132 tables by relabelling the coordinates; computing orbit by orbit gives 10
disjoint orbits with the sizes above, and the orbit–stabiliser theorem gives the stabiliser
sizes 4 = 24/6, 8 = 24/3, 12 = 24/2, 24 = 24/1; the sum 132 equals the total number
of admissible tables, so the classification is complete. Table 8.1 lists for each of the ten
orbits the smallest bitmask representative (the least in coordinate lexicographic order),
displaying the multisets taking the value 1; all other non-unit multisets take the value
0.
Table 8.1: The ten isomorphism classes of rank five (nonzero indices {1, 2, 3, 4}).
class
non-unit multisets taking value 1
orbit
stabiliser
1
{122, 134, 223, 224}
4
6
2
{122, 134, 222, 223, 224}
4
6
3
{112, 123, 134, 222, 224, 233}
12
2
4
{111, 112, 123, 133, 134, 222, 224, 233}
24
1
5
{111, 112, 122, 123, 133, 134, 222, 223, 224, 233}
24
1
6
{111, 112, 113, 123, 133, 134, 222, 224, 233, 333}
12
2
7
{111, 112, 113, 122, 123, 133, 134, 223, 224, 233, 333}
12
2
8
{111, 112, 122, 123, 133, 134, 144, 222, 223, 224, 233, 234, 333}
24
1
9
{112, 114, 123, 133, 223, 224, 334}
8
3
10
{111, 113, 122, 123, 124, 144, 222, 223, 224, 234, 333, 334, 444}
8
3
What the label preserves. Theorem 12 closes the rank-five open boundary of paper E: the
numbers of labelled tables at ranks two to five are 2, 6, 22, 132 in order, and the numbers of
isomorphism classes are 2, 3, 6, 10. Rank five is no longer in the state “candidate number
known, admissible number unknown”.
How it is misread. First, 132 is the number of labelled tables and 10 the number of
isomorphism classes. Second, 33/262,144 is an integral-associativity passing fraction, not
a probability. Third, admissible tables are only bare tables satisfying (V1)–(V4) and are
not claimed to come from fusion categories. Fourth, the ten representatives are chosen as
the lexicographically least bitmasks; choosing other representatives does not change the
orbits or the stabilisers.
8.3
Determining-set distribution at rank five
Theorem 13 (Determining-set distribution at rank five). For the 132 admissible tables
of F5, among the 220 = 1,048,576 subsets of the 20 free coordinates there are 3,724
determining sets; the counts by size 12 to 20 are 21, 264, 852, 1,176, 886, 400, 108, 16, 1;
there is no determining set of size at most 11, so the minimum determining-set size is
12.
What the label preserves. the branch that holds under the standing hypotheses stated for
the rank-five determining-set distribution. How it is misread. being read as an uncondi-
tional conclusion once those hypotheses are dropped.
Proof (computer-assisted). Take the difference set ∆(N, N ′) for each pair of the 132 ad-
missible tables; there are 8,114 distinct nonzero difference sets. T is determining if and
27
only if T meets every difference set (otherwise two tables agree on T). On the 20-bit com-
plement C = U \ T run a subset-sum dynamic programme: let f(C) = #{∆: ∆⊆C};
then T is determining if and only if f(U \ T) = 0. Counting over all 220 = 1,048,576
subsets gives the total 3,724 and the distribution 21, 264, 852, 1,176, 886, 400, 108, 16, 1
over sizes 12 to 20; the count at size at most 11 is 0. The result agrees with the definition
by image cardinality of projections (see R8).
What the label preserves. Theorem 13 gives the complete completion boundary of F5:
although the candidate space has 1,048,576 elements, a minimum of 12 coordinates suffices
to distinguish all 132 tables of the whole family; the total number of determining sets is
3,724, a sharp rise over the 88 at rank four.
How it is misread. First, the minimum 12 is a global quantity for the whole family F5,
not the shortest description of each table. Second, 3,724 is the number of determining
coordinate subsets, not the number of admissible tables. Third, all computations of the
difference-set hitting criterion are carried out in exact integer or Boolean arrays, with no
probabilistic hashing.
8.4
Boundary and continuation
At rank six the number of free coordinates is C(7, 3) = 35 and the number of candidates
is 235 = 34,359,738,368, beyond the reach of the complete integer enumeration of this
paper; Theorems 12 and 13 do not extrapolate to r ≥6. The determining-set distribution
holds only for the 20 coordinates at r = 5 and is not given in closed form for general
r. The use of the rank-five classification is to provide a low-rank calibration point: it
shows that associativity leaves only 132 tables in a 20-bit candidate space, split by S4
into 10 classes; it does not claim that these tables are fusion categories, nor does it give
a criterion for the existence of F-symbols.
9
Finite checks and recomputation
9.1
R1: orthogonal count check
Table 9.1 lists the six groups of R1, each comparing brute-force enumeration with the
formula value. The brute-force enumeration traverses all symmetric matrices through
their n(n + 1)/2 independent entries (qn(n+1)/2 candidates) and tests S2 = I entry by
entry; the formula value is computed from Theorem 1 as N(q, n) = F(q, n, 1). For all six
groups the triple (brute value, formula value, verdict) is (equal), that is, the values agree
term by term.
28
Table 9.1: R1: brute-force values and formula values for the total count of symmetric
orthogonal matrices.
(q, n)
brute value
formula value
verdict
(3, 2)
6
6
equal
(3, 3)
20
20
equal
(3, 4)
140
140
equal
(5, 2)
6
6
equal
(5, 3)
52
52
equal
(7, 2)
10
10
equal
The six groups of Table 9.1 cover the three dimensions n = 2, 3, 4 at q = 3, the
two dimensions n = 2, 3 at q = 5, and n = 2 at q = 7; here q = 3, n = 4 is the
smallest dimension exhibiting the third first-row fibre and is also the parameter set at
which Section 3 detected the mismatch of the obsolete candidate formula. The formula
gives 892 at q = 5, n = 4, 100 at q = 7, n = 3 and 3124 at q = 7, n = 4; these
three sets were not enumerated exhaustively and are listed as recheckable predictions; at
q = 3, n = 5 the formula gives 1784 (distribution 1, 81, 810, 810, 81, 1), likewise without
exhaustive enumeration.
9.2
R2: first-row fibre check
Table 9.2 summarises R2. For each pair (q, n) all symmetric orthogonal matrices are
first obtained by brute force and grouped by their first row, which yields the actual fibre
of every admissible first row; the formula of Theorem 2 is then compared row by row. The
column “rows” is the number of admissible first rows, and “mismatches” is the number
of rows on which the actual and formula values differ.
Table 9.2: R2: row-by-row check of the first-row fibre.
parameter and object
admissible first rows
mismatches
verdict
q = 3, n = 3
6
0
all match
q = 3, n = 4
24
0
all match
q = 5, n = 3
30
0
all match
q = 5, n = 4, v = (1, 1, 2, 0)
1 (single-row enumeration q6 = 15625)
0
6 against 6
The first three rows of Table 9.2 are whole-fibre checks: not a single first row is sampled,
but every first row that can occur is compared with the formula. The 6 rows at q = 3,
n = 3, the 30 rows at q = 5, n = 3 and the 24 rows at q = 3, n = 4 all have zero
mismatches. The fourth row is a single-row, high-cost check: at q = 5, n = 4 the vector
v = (1, 1, 2, 0) belongs to the third case (a = 1, w = (1, 2, 0) isotropic); fixing the first
row leaves only the 6 independent entries of the lower-right 3 × 3 symmetric block, and
enumerating 56 = 15625 candidates gives exactly 6 completions, while the formula gives
P qrNr(q, 1, 1) = 1 + 5 = 6. This single-row check supplies the third case at q = 5 with
χ(−1) = 1, complementary to the third case at q = 3, n = 4 with χ(−1) = −1.
9.3
R3: closure enumeration of the Burau image
Table 9.3 lists the exact closure readings at thirteen primes p = 3 to 43. Column
meanings: χ = χp(−2); m = ordp(−2); d = ordp(8); |G| is the closure size; formula is
29
p(p2 −1)m; “scalars” is |Gp ∩F∗
pI|; “projective” is | ¯Gp|; “SL” is |Gp ∩SL2 |. The four rows
p = 3, 5, 7, 11 are listed separately as exceptions (rows where the formula value and the
measurement differ are marked “exception” in the verdict column), while the nine rows
with p ≥13 agree one by one.
Table 9.3: R3: closure enumeration of the Burau image modulo p and comparison with
Theorems 6 and 7.
p
χ
m
d
|G|
formula
scalars
projective
SL
verdict
3
1
1
2
24
24
2
12
24
exception (numerical coincidence)
5
−1
4
4
96
480
4
24
24
exception
7
−1
6
1
42
2016
1
42
7
exception
11
1
5
10
600
6600
10
60
120
exception
13
−1
12
4
26208
26208
12
2184
2184
equal
17
1
8
8
39168
39168
16
2448
4896
equal
19
1
9
6
61560
61560
18
3420
6840
equal
23
−1
22
11
267168
267168
22
12144
12144
equal
29
−1
28
28
682080
682080
28
24360
24360
equal
31
−1
10
5
297600
297600
10
29760
29760
equal
37
−1
36
12
1822176
1822176
36
50616
50616
equal
41
1
20
20
1377600
1377600
40
34440
68880
equal
43
1
7
14
556248
556248
14
39732
79464
equal
The nine rows with p ≥13 in Table 9.3 verify not only the closed form of |G| but
also the scalar number (2m when χ = 1, m when χ = −1) and the projective order
(p(p2 −1)/2 when χ = 1, p(p2 −1) when χ = −1): for example, at p = 41 we have χ = 1,
m = 20, the formula gives |G| = 41 · 1680 · 20 = 1377600, the scalars should be 40 (the
table gives 40), the projective order 34440 (the table gives 34440) and the SL intersection
68880 (the table gives 68880); at p = 43 we have χ = 1, m = 7, scalars 14, projective
order 39732 and SL intersection 79464, agreeing term by term. Among the nine primes,
χ = −1 occurs at p = 13, 23, 29, 31, 37 (five rows) and χ = 1 at p = 17, 19, 41, 43 (four
rows); each sign is covered several times, so this is not a one-sided fit.
9.4
Identities and recomputation statement
R4 checks at p = 13 the identities for x = ABA, y = AB: x2 = (8, 0, 0, 8) = 8I,
y3 = (8, 0, 0, 8) = 8I, verdict 1. The sequence of upper-right entries of powers of C in the
proof of Theorem 4 is computed in exact rational arithmetic, and the numerators are not
divisible by p for p ≥13; at p = 13 the upper-right entry 91/128 of C7 is divisible by 13,
but Theorem 4 only needs Ck (1 ≤k ≤6) to be non-scalar, so k = 7 does not affect the
conclusion.
Recomputation statement: the orthogonal counts, first-row fibres and Burau closure
readings of R1–R4 follow the recomputation conventions of paper F; the core items such
as the orthogonal counts at q = 3, 5, 7, the first-row fibre at q = 5, n = 2 and the closures
at p = 13, 17, 19, 23 can be replayed in the companion script recheck-QQM.py of paper F,
and the remaining rows are rechecked independently under the same definitions. R5–R8
are recomputed in integer arithmetic by the companion script recheck-QQN.py of this
paper: rank three and four admissible tables 6/22, rank-four isomorphism classes 6 with
88 determining sets, rank-five admissible tables 132, isomorphism classes 10 with orbit
sizes 24, 24, 24, 12, 12, 12, 8, 8, 4, 4, rank-five determining sets 3724 with minimum size 12
30
and distribution 12:21 to 20:1. The coordinate counts of R9 and the determining-set
and maximum-fibre readings at q = 3, 5, 7, n = 2, 3 are checked item by item under the
projection definitions of Section 6 and Appendix C. The companion script and readings
file recheck-QQN.py, readings-QQN.csv sit in the folder of this paper; the first twelve
digits of their hashes are in Table I.2 of Appendix I, and no non-existent archive path is
cited. All readings are mechanically repeatable finite computations.
9.5
Fusion-table classification and determining-set check
Table 9.4 summarises the readings of R5–R8.
The numbers of candidates at
ranks 2, 3, 4, 5 are 2, 16, 1,024, 1,048,576, the numbers of admissible labelled tables
are 2, 6, 22, 132, the numbers of isomorphism classes are 2, 3, 6, 10, and the num-
bers of determining sets are 1, 1, 88, 3,724.
The rank-four determining sets by size
6 to 10 are 13, 34, 30, 10, 1;
the rank-five determining sets by size 12 to 20 are
21, 264, 852, 1,176, 886, 400, 108, 16, 1.
The integral-associativity passing fractions are
1, 3/8, 11/512, 33/262,144 in order.
The two independent rank-five enumerations give
identical sets of 132 bitmasks, whose concatenation in increasing order has SHA-
256 05103f360d1d94ca41b1634131c604b69487aaa7a2a97ab25ec301527dd0d488;
the
ten isomorphism classes have orbit sizes 4, 4, 8, 8, 12, 12, 12, 24, 24, 24 and stabiliser or-
ders 6, 6, 3, 3, 2, 2, 2, 1, 1, 1.
Table 9.4: R5–R8: fusion-table classification and determining-set readings.
object
candidates
admissible labelled tables
isomorphism classes
determining sets
rank 2
2
2
2
1
rank 3
16
6
3
1
rank 4
1,024
22
6
88
rank 5
1,048,576
132
10
3,724
9.6
Coordinate disclosure check
R9 is summarised in the text as follows. At q = 3, 5, 7 the values of |Ω2(q)| are 6, 6, 10
and those of |Ω3(q)| are 20, 52, 100, matching the formula values term by term; among
the 26 = 64 coordinate subsets at n = 3 only the full set is determining (the number of
determining subsets is 1), and the same holds for n = 2. For n = 3 the maximum fibres
by coordinate count 1 to 5 are 16, 12, 8, 4, 2 at q = 3, 5 and 32, 20, 10, 4, 2 at q = 7, all
compatible with the fibre lower bound of Theorem 8.
10
Return to the open problems of the series
10.1
Papers D and E: closure of public coordinates and low-rank tables
The coordinate disclosure problem posed by paper D is answered by Theorems 8 and 9:
under coordinate-by-coordinate disclosure, the only determining set for Ωn(q) is the full
set of upper-triangular coordinates, every proper subset admits a consistent assignment
with fibre at least 2, and the first-row and diagonal fibres for n = 2, the four first-
31
row branches for n = 3 and the reflection bijection all have exact closed forms. The
rank 2–4 classification and determining-set distributions of paper E are summed up by
Theorems 10 and 11; the rank-five classification and completion explicitly left by paper
E as a boundary are closed by Theorems 12 and 13: 132 labelled tables, 10 isomorphism
classes, 3,724 determining sets, minimum determining-set size 12.
What remains open must be kept apart from what is solved: the minimal sufficient
set for a mixed disclosure of coordinates with global quantities such as the trace and
the fixed-space dimension still has no general criterion; fibre counts for noisy coordinates
or noisy rows require a probabilistic model; the candidate number for fusion tables of
rank six and above is 235, and no complete enumeration is given here; F-symbols and
realizability as fusion categories lie outside (V1)–(V4).
10.2
Papers B and C: the state of the quantitative problems
The general rank-r ≥3 count of paper B, the number of completions of a given first
row, and the fibres when the trace or the fixed-space dimension is public are settled by
Theorems 1, 2 and 3 respectively and checked in R1 and R2 of Section 9. The Burau
image order problem modulo p of paper C is settled by Theorems 4, 5, 6 and 7: for
p ≥13 the projective image is PSL2 or PGL2 according to χp(−2), the full image order
is p(p2 −1) ordp(−2), the commutator is SL2, the central kernel is ordp(8)Z, and the four
exceptions p = 3, 5, 7, 11 have image orders 24, 96, 42, 600.
The open boundary: for paper B, arbitrary-position partial entries, noisy completion,
standard-model hidden commitments, and the general relation between public entries and
equation dimension; for paper C, hard public-key problems on B3, finite quotients of braid
groups on more strands, and zero-knowledge versions. The membership test det(M) ∈
⟨−2⟩given by Theorem 6 makes the image-group structure transparent; membership in
the image group cannot itself be taken as a hardness assumption.
10.3
Papers A and F: finite models and the layering of evidence
The fusion-category model of paper A, the symmetric orthogonal matrix equations of
paper B, the Burau image groups of paper C, the coordinate fibres of paper D, the low-
rank fusion tables of paper E and the unified counts of paper F share one structure: the
public information is a finite list of entries or a finite set of generators, the full object is a
finite set or a finite group, and the question reduces to exact counting, a finite system of
equalities, or a finite closure. Theorems 8 and 10 show that the same phrase “determining
set” can receive completely different answers on the coordinate-projection layer and on
the fusion-table isomorphism layer: the former has only the full set, the latter has 13
determining sets of size 6 at rank four.
Paper F gathers the quantitative problems of the first six papers into one finite-
observation frame; this paper (paper G) continues paper F by adding public coordinates
and the rank-five classification to the same frame, without packaging counting facts as
cryptographic security and without packaging admissible bare tables as a classification of
fusion categories.
32
10.4
Falsifiable predictions and boundary
This paper leaves four predictions that can be checked directly. Prediction one: at
p = 47 we have χ47(−2) = −1, ord47(−2) = 46, ord47(8) = 23, hence |G47| = 47·2208·46 =
4,773,696, with 46 scalars and projective order 103,776. Prediction two: at p = 53 we have
χ53(−2) = −1, ord53(−2) = 52, ord53(8) = 52, hence |G53| = 53 · 2808 · 52 = 7,738,848,
with 52 scalars and projective order 148,824. Prediction three: at q = 3, n = 5 we
have N(3, 5) = 1,784, with distribution 1, 81, 810, 810, 81, 1 over fixed-space dimensions
k = 0 to 5. Prediction four: any independent implementation rerunning the rank-five
enumeration in the 20-coordinate order and under integral associativity of Section 8 must
obtain 132 admissible labelled tables, 10 classes under S4, and 3,724 determining sets; if
any reading differs, Theorem 12 or 13 is refuted.
Boundary statement: the proved conclusions of this paper are confined to odd prime
powers q, the Burau three-strand model at primes p ≥13, coordinate fibres at n = 2, 3,
and fusion tables at r ≤5 under (V1)–(V4). They do not cover q a power of two, p = 2,
Burau at n ≥4, noisy or arbitrary mixed disclosure, fusion tables at r ≥6, realizability
by F-symbols, or any claim of computational hardness. The finite checks cover only the
parameters listed in Tables 9.1–9.4; parameters not listed are covered by the theorem
proofs, not extrapolated from the finite tables.
11
Conclusion
This paper writes the quantitatively closable problems left by the six-paper series as
thirteen theorems. On the counting and image-group side: Theorem 1 gives the exact
count and the Nr formula for symmetric orthogonal matrices over any odd prime power
q, any dimension n and discriminant δ; Theorem 2 splits the first-row fibre into three
cases and expresses the isotropic branch by the lifting sum P qrNr; Theorem 3 gives
the distribution by fixed-space dimension and by trace; Theorems 4, 6 and 7 prove that
for p ≥13 the projective Burau image modulo p is PSL2 or PGL2 according to χp(−2),
that the commutator of the full image is SL2, that |Gp| = p(p2 −1) ordp(−2), and that
the central kernel is ordp(8)Z; Theorem 5 pins the image orders at p = 3, 5, 7, 11 to
24, 96, 42, 600 by exact closure enumeration.
On the public-coordinate and fusion-table side: Theorem 8 proves that the only de-
termining set of upper-triangular coordinates for Ωn(q) is the full set; Theorem 9 gives
the closed forms of the fibres for n = 2, 3 and the reflection–non-isotropic-line bijection;
Theorem 10 proves that the structure constants of commutative self-dual fusion tables
are totally symmetric, that the number of free coordinates is C(r + 1, 3), and classifies
ranks 2, 3, 4 into 2/2, 6/3, 22/6 labelled tables / isomorphism classes; Theorem 11 gives
the determining-set distributions at ranks three and four; Theorem 12 closes rank five
under the new machine check into 132 labelled tables, 10 isomorphism classes and orbit
sizes 4, 4, 8, 8, 12, 12, 12, 24, 24, 24; Theorem 13 gives 3,724 rank-five determining sets of
minimum size 12, with counts 21, 264, 852, 1,176, 886, 400, 108, 16, 1 by size 12 to 20. By
evidence level, Theorems 1–4 and 6–11 are hand-written proofs (several finite clauses of
33
which are checked by R1–R6 and R9), and Theorems 5, 12 and 13 are computer-assisted
complete enumerations of finite sets or exact integer decisions; every finite reading lands
on a script, a readings file and a SHA-256 hash. The still-open boundary is kept item by
item in Section 10 and is not mixed with the solved items.
The recomputation files, readings ledger and hashes of this paper are collected in
Appendix I: every row of Table I.1 corresponds to one numbered statement above, and
Table I.2 gives the first twelve digits of the SHA256 of the two files. Assertions not entered
in the tables lie outside the recomputation scope and do not rest on recomputation results.
Ledger and consistency check
The ledger is ordered by appearance: first the chapters of the body, then the numbered
statements in the appendices; the label takes only the three values proved, measured,
proposed. The number of entries equals the number of numbered theorems, propositions,
lemmas, corollaries, notes, observations, rules and readings in the body and appendices;
any entry present in the ledger but absent from the text, or present in the text but absent
from the ledger, counts as a defect. The eighteen numbered statements are: Lemmas 1
and 2; Theorems 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13; Theorems B.1 and B.2 of
Appendix B; and Proposition E.1 of Appendix E. All eighteen carry the label proved;
none is labelled measured or proposed. Each proved statement is followed directly by
its pair of paragraphs headed “What the label preserves” and “How it is misread”, and
the body tables and appendix tables carry captions and data. The six consistency items
are checked one by one on the finished file: terminology is unified (every proper name is
defined once at first use or in the symbol table of Appendix D); labels are complete (every
numbered statement carries exactly one label); the label paragraphs are complete (every
statement is followed by the preserved/misread pair); ledger coverage holds (the count of
statements equals the count of ledger entries); references are reachable (every reference
in the text finds its target); and the prohibited-phrasing search (unlabelled theorem-style
assertions) returns zero hits.
Table 11.1: Recomputation files: file, content, first twelve digits of SHA256.
file
content
first twelve digits of SHA256
recheck-QQN.py
recomputation script of this paper
6789023f6d19
readings-QQN.csv
reading ledger of this paper
ea129e1801df
The two items of Table 11.1 are submitted with the paper and are implemented in the
standard library only; the last line of the script prints ALL PASS when the check passes.
Falsification and correction record
This record has one line per entry, arranged under three headings: the original idea,
the way it was falsified, and where the asset was booked. Only ideas actually refuted or
narrowed are registered; established conclusions do not appear here.
Original idea: the rank-five determining sets might be formed by fewer than 12 coor-
dinates. / Check: the exhaustion of 220 subsets gives 3,724 determining sets, minimum
size 12, and nothing at size at most 11. / Destination: Theorem 13 records the minimum
34
determining-set size as 12 and gives the full distribution over sizes 12 to 20.
Remark
The Chinese source of this paper was translated into English by Deepseek, and
the mathematical modelling and literature checking were assisted by Deepseek.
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
[1] L. E. Dickson. Linear Groups: With an Exposition of the Galois Field Theory.
Leipzig: B. G. Teubner, 1901 (Dover reprint, 1958).
[2] L. C. Grove. Classical Groups and Geometric Algebra. Graduate Studies in Mathe-
matics 39. Providence: American Mathematical Society, 2002.
[3] E. Artin. Theory of braids. Annals of Mathematics, 1947, 48(1): 101–126.
[4] F. A. Garside. The braid group and other groups. Quarterly Journal of Mathematics,
Oxford Series, 1969, 20(1): 235–254.
[5] J. S. Birman. Braids, Links, and Mapping Class Groups. Annals of Mathematics
Studies 82. Princeton: Princeton University Press, 1974.
[6] S. Bigelow. The Burau representation is not faithful for n = 5. Geometry & Topology,
1999, 3: 397–404.
[7] J. A. Moody. The Burau representation of the braid group Bn is unfaithful for large
n. Bulletin of the American Mathematical Society, 1991, 25(2): 379–384.
[8] D. Krammer. Braid groups are linear. Annals of Mathematics, 2002, 155(1): 131–156.
[9] E. Verlinde. Fusion rules and modular transformations in 2D conformal field theory.
Nuclear Physics B, 1988, 300: 360–376.
[10] B. Bakalov, A. Kirillov Jr. Lectures on Tensor Categories and Modular Functors.
University Lecture Series 21. Providence: American Mathematical Society, 2001.
[11] C. Kassel, V. Turaev. Braid Groups. Graduate Texts in Mathematics 247. New York:
Springer, 2008.
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography A: A Post-
Quantum Public-Key Cryptographic Framework Based on Fusion Categories and
Ocneanu Rigidity.” Zenodo. https://doi.org/10.5281/zenodo.25584973
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography B: Mod-
ular Data Cryptography — A Security Framework Based on the Topological Spec-
35
tral Rigidity of the S-Matrix and T-Matrix.” Zenodo. https://doi.org/10.5281/
zenodo.25585164
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography C: Anyon
Cryptography — A Security Framework Based on Non-Abelian Braiding and
Topological Quantum Computation.” Zenodo. https://doi.org/10.5281/zenodo.
25585225
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography D: Public
Coordinate Fibres and Minimal Determining Sets of Symmetric Orthogonal Matrices
over Finite Fields.” Zenodo. https://doi.org/10.5281/zenodo.25586084
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography E: Com-
plete Classification of Low-Rank Commutative Self-Dual Fusion Tables and Candi-
date Compression.” Zenodo. https://doi.org/10.5281/zenodo.25586291
[17] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography F: Fibre
Counts of Finite Observations and the Exact Structure of the Burau Image.” Zenodo.
https://doi.org/10.5281/zenodo.25586489
A
Check of the orthogonal group orders by decomposition
A.1
Inductive conventions for the two order formulas
The group order formulas quoted in Lemma 1 come from the classical theory of
quadratic forms and orthogonal groups [2]; a check that does not rely on character tables
is given here, so that a reader can verify them directly for small q.
Let V be an m-dimensional non-degenerate symmetric space of discriminant δ. If V
contains a hyperbolic plane H = span(e, f) with ⟨e, f⟩= 1 and ⟨e, e⟩= ⟨f, f⟩= 0, then
V = H ⊥W with W of dimension m −2 and discriminant δHδW = δ; here δH = −1 (the
Gram matrix
0
1
1
0

has determinant −1), so δW = −δ. An orthogonal transformation
stabilising H acts on H through O(H) and on W through O(W); transitivity of O(V ) on
hyperbolic planes is guaranteed by the Witt lemma. Peeling off hyperbolic planes one at
a time reduces o(q, m, δ) to the group order of a terminal one- or two-dimensional space
times the orbit factor at each step.
Two-dimensional case: the order of O(q, 2, δ) is 2(q −δχ(−1)). When δ = 1, whether
the space contains a nonzero isotropic vector depends on χ(−1): if χ(−1) = −1 (as for
q = 3) the space is anisotropic, O(q, 2, 1) is isomorphic to the semidirect product of the
cyclic group of norm-one elements (order q+1) with {±1}, of order 2(q+1) = 2(q−χ(−1));
if χ(−1) = 1 (as for q = 5) the space splits and O(q, 2, 1) has order 2(q−1) = 2(q−χ(−1)).
For δ = −1 the same argument gives 2(q + χ(−1)). One-dimensional case: O(q, 1, δ) =
{±1} of order 2, independent of δ.
Odd dimension 2r + 1: after peeling off r hyperbolic planes a one-dimensional space
remains; at each step the orbit factor is a factor (q2i −1) together with a power of
q, and collecting terms gives o(q, 2r + 1, δ) = 2qr2 Qr
i=1(q2i −1). Even dimension 2r:
36
after peeling off r −1 hyperbolic planes a two-dimensional space remains; the factor
(qr −δχ(−1)r) of the two-dimensional order merges with the peeling factors and gives
o(q, 2r, δ) = 2qr(r−1)(qr −δχ(−1)r) Qr−1
i=1(q2i −1). This derivation uses only the existence
of hyperbolic planes and the Witt transitivity, not any explicit matrix representation.
Table A.1 lists the group orders for q = 3 and m = 1 to 4; each is obtained by direct
substitution, and each can also be checked by a low-dimensional matrix count: o(3, 1) = 2,
o(3, 2, 1) = 8, o(3, 2, −1) = 4, o(3, 3) = 48, o(3, 4, 1) = 1152, o(3, 4, −1) = 1440.
Table A.1: Low-dimensional orthogonal group orders at q = 3 (computed from Lemma 1).
m and δ
o(3, m, δ)
low-dimensional check
m = 1
2
S = [±1]
m = 2, δ = 1
8
2 × 2 orthogonal matrices preserving x2 + y2 (anisotropic type)
m = 2, δ = −1
4
2 × 2 orthogonal matrices preserving xy (split type)
m = 3
48
at q = 3, |O(3, 3)| = 2 · 3 · (9 −1) = 48
m = 4, δ = 1
1152
2 · 9 · (9 −1)2 = 1152
m = 4, δ = −1
1440
2 · 9 · (9 + 1) · 8 = 1440
Substituting the o-values of Table A.1 into the Nr formula of Theorem 1: at q = 3,
n = 2 the two ε-terms at r = 1 contribute (3 −(−1))/2 = 2 each, total 1 + 2 + 2 + 1 = 6;
at q = 3, n = 4 the terms r = 1 and r = 3 contribute 12 + 12 = 24 each, the two ε-terms
at r = 2 contribute 12 and 72 with sum 90, total 1+24+90+24+1 = 140, in agreement
with the brute-force value of R1. At q = 5, n = 3 the terms r = 1 and r = 2 contribute
25 each, total 1 + 25 + 25 + 1 = 52; at q = 7, n = 2 the term r = 1 contributes 4 + 4 = 8,
total 1 + 8 + 1 = 10; both agree with R1.
A.2
Convention on the discriminant sign
In even dimension 2r, whether δ is the true discriminant (square class of the Gram
determinant) or a “split/non-split” sign may differ between references by χ(−1)r. This
paper uniformly adopts the convention of Table A.1: δ = 1 is the discriminant of the
standard form P x2
i , and δ = −1 is its non-square multiple; hence the factor δχ(−1)r
appears in the formula. A reader using the other convention (multiplying δ by χ(−1)r)
need only replace δ in the formula simultaneously; the sum defining Nr is unaffected,
because the sum runs over ε = ±1 and an overall change of sign merely swaps the two
terms. All readings tables of this paper are generated under the convention above; the
values N = 140 at q = 3, n = 4 and N = 52 at q = 5, n = 3 serve as anchors for the
consistency of the convention.
B
Quotations from the Dickson classification
B.1
Subgroups of PGL2(Fp)
Theorem B.1 (Dickson [1]). Let p be an odd prime and H ≤PGL2(Fp). Then H belongs
to one of the following types (if H is neither PSL2 nor PGL2 itself, it is contained in one
of the classes):
37
(1) H is contained in a Borel subgroup (the stabiliser of a point of P 1(Fp)), whose order
divides p(p −1);
(2) H is contained in a torus normaliser; a split torus normaliser is isomorphic to the
dihedral group Dp−1 (order 2(p −1)), a non-split one to Dp+1 (order 2(p + 1));
(3) H is isomorphic to A4, S4 or A5;
(4) H = PSL2(Fp) or H = PGL2(Fp).
What the label preserves. the branch that holds under the standing hypotheses stated in
the Dickson classification quoted for subgroups of PGL2(Fp). How it is misread. being
read as an unconditional conclusion once those hypotheses are dropped.
How this theorem is used: Theorem 4 first excludes (1), (2), (3), leaving only (4), and
then distinguishes PSL2 from PGL2 by the quadratic character of the determinant. Note
that the dihedral orders in (2) grow with p, so “an element of order exceeding 6” cannot
exclude dihedral groups; the exclusion of (2) here uses that ¯x does not normalise ⟨¯y⟩, a
matrix computation independent of p, with p ≥13 used only to keep the denominator 2,
the fractional arithmetic and the subsequent discriminations valid.
B.2
Subgroups of SL2(Fp)
Theorem B.2 (Dickson [1]). Let p ≥5 be a prime and K < SL2(Fp) a proper subgroup.
Then K belongs to one of the following types:
(1) K is contained in a Borel subgroup, whose order divides p(p −1);
(2) K is contained in a torus normaliser, whose order divides 2(p −1) or 2(p + 1);
(3) K is isomorphic to the binary tetrahedral, binary octahedral or binary icosahedral
group, of orders 24, 48, 120 respectively (or to a quotient or subgroup of one of these);
(4) K is contained in a conjugate of one of the classes above.
What the label preserves. the branch that holds under the standing hypotheses stated in
the Dickson classification quoted for subgroups of SL2(Fp). How it is misread. being read
as an unconditional conclusion once those hypotheses are dropped.
Hence, if the order of K is strictly greater than p(p −1), strictly greater than 2(p + 1)
and strictly greater than 120, then K can only be SL2(Fp) itself. Theorem B.2 is kept
here for reference on the subgroup structure of SL2; the proof of Theorem 6 in excluding
|G′| = | PSL2(Fp)| actually uses the shorter unique-involution argument: SL2(Fp) (p odd)
has only one element of order 2, namely −I, whereas | PSL2(Fp)| is even, so any subgroup
of index two isomorphic to PSL2(Fp) contains an element of order 2, hence contains −I,
contradicting G′ ∩{±I} = {I}. The two arguments are independent, and the unique-
involution argument does not rely on the completeness of the classification list, so the
body follows it. This step is the only place in the proof of Theorem 6 where the index-two
commutator hypothesis is used.
38
B.3
Where the threshold p ≥13 comes from
The threshold p ≥13 of this paper is not a consequence of the group order formulas;
it is the common safety margin of three exclusion computations: first, the common fixed-
point equations for Borel subgroups give jointly p = 7, and for p ≥13 there is no
common root; second, the upper-right entries of Ck for k = 1 to 6 have numerators
1, 3, 5, 11, 45 and denominators powers of 2, and p ≥13 divides neither the numerators
nor the denominators; third, the maximal element orders in A4, S4, A5 are 3, 4, 5, so a
projective order of C exceeding 6 excludes them, and p ≥13 ensures that the computation
showing Ck non-scalar does not degenerate.
The primes p = 3, 5, 7, 11 fall into the
exceptions at different stages and are therefore listed separately in Theorem 5.
The
prime p = 13 itself satisfies p ≥13, and the readings at p = 13 in Table 9.3 agree with
the formulas, showing that the formulas already hold at the threshold.
C
Machine-check scripts, readings and version ledger
C.1
Core algorithms of the scripts
The machine checks of this paper come in two blocks. The basic block R1–R4 follows
the recomputation conventions of paper F (definitions and summary readings in Section 6
and Appendices C and I of paper F); the fusion-table block R5–R8 is executed by the
companion script recheck-QQN.py of this paper, which outputs readings-QQN.csv; the
coordinate-disclosure block R9 is checked item by item under the coordinate projection
definitions of Section 6 and the counting frame of paper D.
(1) R1: for (q, n) ∈{(3, 2), (3, 3), (3, 4), (5, 2), (5, 3), (7, 2)} traverse the qn(n+1)/2 sym-
metric matrix candidates, test S2 = I and count (brute value); at the same time evaluate
F(q, n, 1) from the sum of Theorem 1 (formula value); compare the two. (2) R2: reuse
the brute-force matrix list of R1, group by first row; for every first row v that occurs
invoke the three-branch formula of Theorem 2; count mismatching rows; in addition, for
q = 5, n = 4, v = (1, 1, 2, 0) traverse the q6 lower-right symmetric blocks and check the
fibre of the third branch. (3) R3: for p = 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, start
from {I} and close under left multiplication by A, A−1, B, B−1; record |G|, scalar inter-
section, projective order, SL intersection; also compute χp(−2), ordp(−2), ordp(8) and
the formula p(p2 −1) ordp(−2). (4) R4: at p = 13 check x2 = 8I and y3 = 8I (x = ABA,
y = AB) and check the modular reduction of matrix multiplication.
C.2
Readings file and hashes
The companion script recheck-QQN.py of this paper outputs readings-QQN.csv with
6 summary data rows, covering rank-four admissible tables 22, rank-four determining
sets 88, rank-five admissible tables 132, rank-five isomorphism classes 10, rank-five deter-
mining sets 3724 and the distribution 12:21 to 20:1; the SHA-256 of the script and of the
CSV are 6789023f6d199fdd3d32a49f7b4965555fd2fded4324d19b554fc7822403646e
and
ea129e1801df9b1a158bc3cd7e84d8e881ae6569e60087a3d668e76e4080c4e5
re-
39
spectively, whose first twelve digits appear in Table I.2 of Appendix I.
C.3
Failure ledger (with version key)
Version V0: the candidate formula was Fib(v) = F(q, n −3, χ(−1)) (for the case
a = ±1 with w nonzero isotropic). In the R2 check at q = 3, n = 4 this candidate
produced 16 mismatching rows: of the 24 admissible first rows, 16 have actual fibre 4
while the candidate gives 2; the mismatching rows are exactly those with a = ±1 and
w ∈F3
3 a nonzero isotropic vector.
V0 is not used as a theorem in this paper; it is
registered only as a failed reading and must not be cited. Version V1: the candidate is
replaced by the lifting sum Fib(v) = Pn−3
r=0 qrNr(q, n −3, χ(−1)); the same R2 check has
0 mismatches, and the single-row check at q = 5, n = 4 gives 6 against 6. The difference
between V0 and V1 is whether one counts the qr linear maps lifting a subspace of the
quotient space to L⊥∩W0: V0 treats the lift as unique, V1 counts the lifts. Keeping the
failed version in the ledger prevents the simple formula of V0 from being mistaken for a
conclusion later; the failing parameter (q, n) = (3, 4) of V0 and the passing parameters
of V1 overlap completely, so this is not a difference of parameter extrapolation but a
genuine divergence of formula structure.
Version V2 (modulo-two false positives): comparing both sides of (V4) modulo 2 would
pass 64 candidates at r = 4, whereas integer comparison passes only 22; 42 of the 64 are
false positives caused by a difference of 2 between the two sides being flattened.
At
r = 3 both comparisons give 6, so a pilot at r = 3 alone cannot detect the error. All
associativity tests of this paper compare in the integers; V2 is kept only as a failed ledger
entry and must not be used as a basis for classification.
C.4
Recomputation steps and boundary
Recomputation has two blocks. The first block is the basic block R1–R4: checked
against the recomputation conventions of paper F and the independent records in the
same directory, without recording scripts that are not submitted as rerun.
The sec-
ond block is the fusion-table block R5–R8: enter the folder of this paper, run python
recheck-QQN.py, confirm that the last line is ALL PASS, and check the SHA-256 of
recheck-QQN.py and readings-QQN.csv with Get-FileHash; R9 is checked item by
item under the coordinate projection definitions of Section 6 and the records of Ap-
pendix C. The script uses no network and reads no external data; all intermediate sets
are kept in memory. The cases p = 47, 53 and q = 3, n = 5 are predictions not run here
and must not be cited as measured readings.
40
D
Symbol table and contribution status
D.1
Symbol table
Table D.1: Symbols used throughout the paper.
symbol
meaning
first appearance
q
odd prime power
Section 1
n
dimension of the vector space
Section 1
V = Fn
q
vector space with the standard form
Section 1
⟨x, y⟩
standard bilinear form P xiyi
Section 1
S
symmetric orthogonal matrix (ST = S, S2 = I)
Section 1
∆(V )
discriminant square class
Section 1
δ
discriminant value ±1
Section 1
χ = χq
quadratic character modulo q
Section 1
o(q, m, δ)
order of O(q, m, δ)
Lemma 1
Nr(q, m, δ)
number of r-dimensional non-degenerate subspaces
Theorem 1
F(q, m, δ)
total number of non-degenerate subspaces
Theorem 1
N(q, n)
total number of symmetric orthogonal matrices over Fn
q
Theorem 1
Fib(v)
number with fixed first row v
Theorem 2
Ak(q, n)
number with fixed-space dimension k
Theorem 3
p
odd prime (≥13 or the exceptions 3, 5, 7, 11)
Section 4
A, B
reduced Burau images of σ1, σ2 modulo p
Section 4
x = ABA, y = AB
auxiliary generators C = AB−1
Section 4
Gp = ⟨A, B⟩
full Burau image modulo p
Section 4
¯Gp = π(Gp)
projective image
Section 4
H = ⟨−2⟩
determinant image subgroup
Theorem 6
m = ordp(−2)
multiplicative order of −2 modulo p
Theorem 6
z = (σ1σ2)3
generator of the centre of B3
Theorem 7
ordp(8)
order of 8 mod p (central period)
Theorem 7
En
upper-triangular coordinate set, |En| = n(n + 1)/2
Section 6
Ωn(q)
set of symmetric orthogonal matrices over Fq
Section 6
NT (v)
fibre size over the assignment v on coordinates T
Section 6
I = {0, . . . , r −1}
index set of a fusion table, 0 the unit
Section 7
Cr
ternary multisets on {1, . . . , r −1}
Section 7
Nk
ij
fusion-table structure constants, 0 or 1
Section 7
Fr
set of admissible rank-r fusion tables
Section 7
∆(N, N′)
difference set of two tables
Section 8
D.2
Contribution status
All thirteen theorems are proved: Theorems 1, 2, 3, 4, 6, 7, 8, 9, 10 and 11 have
hand-written proofs, with finite-enumeration clauses in the case of Theorems 10 and 11;
Theorems 5, 12 and 13 are proved by computer-assisted closure or exact integer enumer-
ation. The boundaries are: Theorem 1 for odd prime powers q and δ = ±1; Theorem 2
for a first row only, not covering arbitrary-position partial entries; Theorem 3 for odd
prime powers q and n ≥1, as a count and not a probability; Theorem 4 for p ≥13 in
the reduced three-strand model; Theorem 5 for the four listed primes only; Theorems 6
and 7 for p ≥13; Theorem 8 for coordinate-by-coordinate disclosure without a mixture
of global quantities; Theorem 9 for n = 2, 3 and the integer trace; Theorems 10 and 11
for r ≤4 and bare tables under (V1)–(V4), with determining sets referring to the whole
family rather than to a shortest description of a single table; Theorems 12 and 13 for
r = 5, 20 coordinates and bare tables.
The readings of R1–R9 (Tables 9.1, 9.2, 9.3
and 9.4, with R9 in the text of Section 9) are measured, holding for the listed parameters
only: six pairs (q, n) for R1, three whole parameter sets plus one row for R2, thirteen
primes from 3 to 43 for R3, the full integer enumerations at r = 2 to 5 for R5–R8, and
41
q = 3, 5, 7, n = 2, 3 for R9. The predictions at p = 47, p = 53, q = 3, n = 5 (and some
rows at q = 7, n = 4) are proposed and not measured, left for external checking. The
open items are average-case hardness, arbitrary mixed disclosure, noise, standard-model
security, finite quotients on more strands, zero knowledge, and fusion tables at r ≥6;
they are listed in Section 10 and Appendix F.
D.3
Index of “what the label preserves” and “how it is misread”
To avoid repetition, the body prints the two paragraphs “What the label preserves”
and “How it is misread” after every main theorem; only an index is given here. Theorem 1:
the count is not the count of orthogonal matrices, and the group order in Nr cannot be
replaced by o(q, r, 1). Theorem 2: the qr weight in the third case cannot be omitted;
a first-row fibre is not a general orthogonal-matrix first-row fibre. Theorem 3: Ak is a
count, not a probability; the trace takes only values of the same parity as n. Theorem 4:
projective order of C exceeding 6 excludes only A4, S4, A5, not dihedral groups; χ(−2)
decides projective membership, not membership in SL2. Theorem 5: the closed-form
values at p = 5, 7, 11 are mismatch controls, not predictions; the value 24 at p = 3 is
a numerical coincidence.
Theorem 6: Gp contains SL2 but is not equal to GL2; the
determinant-only membership test holds only for p ≥13.
Theorem 7: ordp(8) and
ordp(−2) must not be mixed; the number of scalars depends on χ(−2); the projective
kernel contains the whole centre of B3 while the linear kernel contains only ordp(8)Z.
Theorem 8: the coordinate-by-coordinate determining set is only the full set; global
quantities are not coordinate subsets. Theorem 9: traces are integer traces; the fourth
branch at n = 3 exists only when χ(−1) = 1. Theorem 10: admissible tables need not
come from fusion categories; 22 counts labelled tables and 6 counts classes. Theorem 11:
determining sets refer to the whole family Fr, not to a shortest description of one table.
Theorem 12: 132 counts labelled tables and 10 counts S4 orbits; 33/262,144 is not a
probability. Theorem 13: the minimum 12 is a global quantity for the whole family F5;
3,724 counts determining sets, not admissible tables.
D.4
Closing statement
The thirteen theorems, the body and appendix tables, and the ten reading blocks
(basic R1–R4, fusion-table and coordinate-disclosure R5–R9) form one closed delivery
unit: the theorems give checkable formulas, the readings give mechanically repeatable
finite controls, and the boundary paragraphs state what is not claimed. The label “proved
(computer-assisted)” refers only to Theorems 5, 12 and 13; the computation of Ck in
Theorem 4 is an exact rational check independent of floating-point arithmetic. Neither
the body nor the appendices present an unmeasured prediction as a measured reading,
nor turn a counting conclusion into a cryptographic security claim. If a reader checks
only two things, it is recommended to check first the row p = 13 of Table 9.3 and the
row q = 3, n = 4 of Table 9.2: the former covers the signs and scalar counts of the
group-theoretic formulas, the latter covers the lifting weight of the third first-row fibre;
both rows correspond directly to the formula structures most prone to error.
42
E
Supplementary derivations and theorem-by-theorem self-
check
E.1
Explicit values of the first-row fibre in low dimension
Theorem 2 gives the trichotomy for general n. Substituting n = 2, 3, 4 writes the fibres
of the three cases as explicit values involving only q and the quadratic character; these
values also give the complete explanation of Table 9.2.
n = 2: the space is V = F2
q, w is one-dimensional, and for w̸ = 0 we have ⟨w, w⟩=
w2
1̸ = 0, so the third case (w nonzero isotropic) does not occur. In case (1), a2̸ = 1,
Fib(v) = F(q, 0, χ(1 −a2)): if χ(1 −a2) = 1 the fibre is 1, if χ(1 −a2) = −1 it is 0; the
former means that the plane spanned by v and e1 is non-degenerate and the action of S on
it is uniquely determined, the latter means that the plane is degenerate and no symmetric
orthogonal involution exists. In case (2), v = ±e1, Fib(v) = F(q, 1, 1) = 2 (the two one-
dimensional subspaces: zero space and whole space, corresponding to involutions +1 and
−1). The total N(q, 2) = q + 2 −χ(−1) can be checked class by class: for a = ±1 there
is one vector each, giving 2 completions each, total 4; for other values of a, w2 = 1 −a2
exists if and only if 1 −a2 is a nonzero square, in which case each admissible a gives two
vectors w, and each w gives a unique completion (fibre 1); these contributions together
with 4 give exactly q +2−χ(−1), in agreement with the n = 2 formula of Theorem 1. No
term-by-term pairing is expanded here; only the point is stressed that among the three
cases at n = 2 the third is indeed empty, and the weighted formula with q + 1 must not
be applied to n = 2.
n = 3: in case (1), a2̸ = 1, Fib(v) = F(q, 1, δ), and a one-dimensional non-degenerate
space has only two non-degenerate subspaces (zero and the whole), so F(q, 1, δ) = 2
independently of δ. In case (2), v = ±e1, Fib(v) = F(q, 2, 1) = N(q, 2) = q + 2 −χ(−1).
In case (3), w nonzero isotropic and a2 = 1, n −3 = 0, K is zero-dimensional and by
convention Fib(v) = 1; but this case exists only when χ(−1) = 1 has nonzero isotropic
w (the necessary and sufficient condition for F2
q to contain isotropic lines is χ(−1) = 1),
so at q = 3 the third case does not occur for n = 3, while at q = 5, 7 and other primes
with χ(−1) = 1 it occurs with fibre 1. Adding the three classes gives N(q, 3) = 2q2 + 2:
at q = 3 case (1) covers the rows of v with a2̸ = 1, case (2) gives 6 on each of two rows,
total 20, in agreement with R1; at q = 5 the total is 52, again in agreement with R1.
n = 4: in case (1), Fib(v) = F(q, 2, δ) with δ = χ(1 −a2). The number of non-
degenerate subspaces of all dimensions in a two-dimensional space of discriminant δ is
q + 2 −δχ(−1): for δ = 1 this is N(q, 2) = q + 2 −χ(−1); for δ = −1 the two ε-
terms at r = 1 contribute (q + χ(−1))/2 each, and adding the r = 0, 2 terms gives
q + 2 + χ(−1) = q + 2 −δχ(−1). In case (2), v = ±e1, Fib(v) = F(q, 3, 1) = 2q2 + 2. In
case (3), n−3 = 1, K is one-dimensional of discriminant χ(−1), N0 = 1, N1 = 1, and the
weighted sum is 1 + q · 1 = q + 1, independent of the sign of δ. Table E.1 lists the fibre
values of the three cases at q = 3, 5, 7, together with the condition on χ(−1) required for
these cases to occur.
43
Table E.1: Explicit values of the first-row fibre at n = 4.
q
χ(−1)
case (1) F(q, 2, δ)
case (2) 2q2 + 2
case (3) q + 1
3
−1
δ = 1: 6; δ = −1: 4
20
4 (w nonzero isotropic exists)
5
1
δ = 1: 6; δ = −1: 8
52
6 (w nonzero isotropic exists)
7
−1
δ = 1: 10; δ = −1: 8
100
8 (w nonzero isotropic exists)
In Table E.1, case (3) at q = 3, n = 4 gives 4, which is exactly the source of the 16
rows with actual fibre 4 in R2; the single row v = (1, 1, 2, 0) at q = 5, n = 4 gives 6,
in agreement with the q6 enumeration; at q = 7, n = 4 no whole-fibre enumeration was
performed, and case (3) gives 8, listed as a prediction checkable by Theorem 2. Note that
the fibre of case (1) depends on the sign of χ(1 −a2), so different first rows at the same
q, n may have different fibres; cases (2) and (3) depend only on q, n.
E.2
Complement symmetry of non-degenerate subspaces
Proposition E.1. Let q be an odd prime power, 1 ≤m, δ ∈{±1}, 0 ≤r ≤m. Then
Nr(q, m, δ) = Nm−r(q, m, δ).
What the label preserves. the branch that holds under the standing hypotheses stated
in the complement symmetry of subspaces of a non-degenerate space. How it is misread.
being read as an unconditional conclusion once those hypotheses are dropped.
Proof. In the m-dimensional non-degenerate space V , the map U 7→U ⊥sends an r-
dimensional non-degenerate subspace to an (m−r)-dimensional non-degenerate subspace,
and (U ⊥)⊥= U; the discriminants satisfy ∆(U ⊥) = ∆(V )/∆(U) = δ/∆(U). If U has
discriminant ε, then U ⊥has discriminant δε. Hence, after summing over the type ε, the
total at r equals the total at m −r.
This symmetry appears in Theorem 3 as Ak(q, n) = An−k(q, n), and is directly visible
in the n = 4 distribution 1, q(q2 −1), . . . , q(q2 −1), 1. It is also an internal check of
the formula values in Table 9.1: if a computation takes the ε-range of Nr wrongly (for
example, taking only ε = 1 when r > m/2), the end-to-end symmetry breaks and the
n = 4 case of R1 immediately produces non-integers or unequal sums. The script of this
paper sums over both ε for 0 < r < m and takes only the endpoint values for r = 0, m,
precisely to preserve this symmetry.
E.3
Projective element-order spectra at the four small primes
Theorem 5 used element-order spectra to identify the projective type. Table E.2 lists
the projective group order and the number of elements of each order at p = 3, 5, 7, 11 for
independent checking; notation ab means b elements of order a.
Table E.2: Projective element-order spectra at p = 3, 5, 7, 11.
p
| ¯Gp|
element-order spectrum
identification
3
12
112338
order 12 with no elements of order 4 or 6: A4
5
24
11293846
order 24, nine involutions: S4
7
42
112731461476
contains elements of order 7: Borel C7 ⋊C6
11
60
11215320524
order 60 with orders only 1, 2, 3, 5: A5
44
The correspondence between the spectra of Table E.2 and the Dickson list is as follows:
a group of order 12 containing elements of order 3 and none of order 4 or 6 can only be A4;
a group of order 24 with 9 involutions and 6 elements of order 4 matches the conjugacy-
class counts of S4; a subgroup of order 42 containing elements of order 7 must be Borel
(order p(p −1) = 42); order 60 with element orders only 1, 2, 3, 5 is exactly the order
spectrum of A5. The 9 involutions at p = 5 come from the 6 transpositions and 3 double
transpositions of S4; the 24 elements of order 5 at p = 11 match the 24 five-cycles of A5.
The spectra are obtained by raising each element of the closure set to powers, not guessed
from the group order; the script records only |Gp|, the scalar number, the projective order
and the SL intersection, while the spectrum table is obtained from the same closure set
by computing the projective order of every element; it is not written into the summary
rows of the companion readings-QQN.csv but is kept as a by-product of the proof of
Theorem 5.
E.4
Theorem-by-theorem self-check
The thirteen theorems are checked line by line as follows. Theorem 1: hypotheses q an
odd prime power, n ≥1, δ = ±1; key steps are the Witt transitivity, the stabiliser O(r)×
O(m−r) and the group order formulas; finite check R1, six groups, all brute-force values
equal; boundary: q a power of two not covered, and the count is not that of orthogonal
matrices. Theorem 2: hypothesis vTv = 1, first row only; key steps are the three-case
decomposition, the quotient K and the qr lifting in the third case; finite check R2, three
whole fibres plus the single row at q = 5, n = 4; boundary: arbitrary-position partial
entries not covered. Theorem 3: hypotheses q an odd prime power, n ≥1; key steps are
the fixed space V+ and its orthogonal complement, summation over Nk; finite check: the
n = 4, q = 3 distribution 1, 24, 90, 24, 1 from the Nr decomposition; boundary: a count,
not a probability, traces only of the same parity. Theorem 4: hypotheses p ≥13, reduced
Burau modulo p; key steps are the common fixed-point exclusion of Borel, xyx excluding
dihedral, Ck excluding A4, S4, A5, Dickson classification; finite check R4 identities and
exact rational powers of C; boundary: p < 13 listed separately in Theorem 5, reduced
model only. Theorem 5: hypotheses p = 3, 5, 7, 11; key steps are closure enumeration,
order spectrum and the projective types at the four small primes; finite check the four rows
of R3 (24, 96, 42, 600); boundary: these four primes only, computer-assisted. Theorem 6:
hypothesis p ≥13; key steps are the projective commutator equal to PSL2, the unique
element of order 2 in SL2, namely −I, excluding index-two subgroups, and det(G) = ⟨−2⟩;
finite check the nine rows with p ≥13 of R3; boundary: p < 13 not covered and no
average-case hardness implied. Theorem 7: hypothesis p ≥13; key steps are z 7→8I,
λI ∈G iff λ2 ∈H, and χ(−2) deciding the preimage count; finite check scalars, projective
order and SL intersection row by row in R3; boundary: linear and projective kernels must
not be confused. Theorem 8: hypotheses q an odd prime power, n ≥2, T ⊆En; key
steps are the diagonal sign flip and the 2 × 2 flip block; finite check R9, only the full set
determining for three values of q; boundary: coordinate disclosure only, global quantities
separate. Theorem 9: hypotheses q an odd prime power, n = 2, 3; key steps are the first-
row and diagonal equations, the unique solution in the isotropic branch, the reflection
bijection; finite check the full R9 table; boundary: n = 2, 3 only, no extrapolation to
arbitrary coordinate subsets.
Theorem 10: hypotheses r = 2 to 5, (V1)–(V4), and
45
classification at r ≤4; key steps are S3 generated by commutativity and self-duality,
integral associativity filtering, orbit–stabiliser; finite check R5 and R7, full enumeration at
ranks 2 to 5; boundary: bare tables, no F-symbols, r ≥6 open. Theorem 11: hypotheses
r = 3, 4; key steps are image cardinality equal to the number of admissible tables, hitting
of difference sets; finite check R6 giving 1 and 88; boundary: determining sets for the
whole family, not shortest descriptions of single tables. Theorem 12: hypotheses r = 5,
(V1)–(V4); key steps are the 220 candidates, two integer enumerations, S4 orbits; finite
check R7 giving 132 and 10 classes; boundary: computer-assisted, no extrapolation to
r ≥6. Theorem 13: hypotheses r = 5, 20 coordinates; key steps are 8,114 difference sets
and a subset-sum dynamic programme on complements; finite check R8 giving 3,724 and
the distribution over 12 to 20; boundary: as stated, not probabilistic.
E.5
Further note on the boundary of “computer-assisted”
Three theorems are labelled proved (computer-assisted): Theorem 5 is a finite-closure
statement about the four fixed primes p = 3, 5, 7, 11, with image orders 24, 96, 42, 600;
Theorem 12 is a complete finite enumeration statement about r = 5 and 220 candidates,
two independent integer enumerations giving 132 admissible tables; Theorem 13 is an
exact finite counting statement about rank five and 20 coordinates, giving 3,724 deter-
mining sets. This is not treating enumeration as general proof: the three statements are
themselves finite statements at fixed parameters, the algorithms are deterministic and
use no floating-point comparison, and the domain is traversed item by item. In contrast,
Theorems 4, 6 and 7 hold for all p ≥13, Theorems 1–3 for all odd prime powers q,
Theorems 8 and 9 for all n ≥2 or the specified low dimensions, and the formula parts
of Theorems 10 and 11 for all r ≥2; Tables 9.1–9.4 are finite checks only and cannot
replace proofs in the reverse direction. All tables labelled measured claim equality only
for the listed parameters; the rows labelled predicted (p = 47, 53; q = 3, n = 5; q = 7,
n = 4) have not been executed and may be checked by the reader.
F
Interface with the open problems of the series and recheck
samples
F.1
Item-by-item comparison of open problems
The open problems raised by papers A, B, C, D and E, together with the rank-six
boundary left by paper F, are listed below under three headings: source and problem,
status in this paper, and basis or landing point. The status takes only four values: solved
(with theorem and check), partially solved (with boundary results but not covering the
whole problem), unsolved (not addressed here), still a boundary (explicitly not crossed
here). The purpose of this list is not to package “unsolved” as “solved”, but to let a later
reader find at a glance where each problem lands.
Paper A: average-case hardness, unsolved, Section 10, counts do not imply distribu-
tions or reductions. Paper A: non-commutative fusion and multiplicities greater than
46
one, unsolved, Section 10, only commutative Fq-symmetric forms and (V1)–(V4) bare
tables are treated. Paper A: security of non-interactive versions, unsolved, Section 10.
Paper A: standard-model security, unsolved, Section 10. Paper A: pentagon constraint
on F-symbols, unsolved, Section 10, associators of fusion categories are not treated. Pa-
per A: key exchange, unsolved, Section 10.
Paper B: count of symmetric orthogonal
matrices at rank r ≥3, solved, Theorem 1 and the six groups of R1. Paper B: number
of completions of a given partial row, partially solved (the first row is solved), Theo-
rem 2, arbitrary-position partial entries remain open. Paper B: completion and error
correction for noisy rows, unsolved, Section 10, a probabilistic model is needed. Paper B:
standard-model hidden commitments, unsolved, Section 10, a large fibre does not imply
indistinguishability. Paper B: minimal sufficient public information, partially solved (the
coordinate-by-coordinate version is solved), Theorem 8 gives the criterion for coordinate
conjunctions, Theorems 2 and 3 cover whole rows and traces, mixed disclosure remains
open. Paper B: relation between public entries and equation dimension, partially solved,
the Ak distribution of Theorem 3 and the coordinate criterion of Theorem 8, arbitrary
positions remain open. Paper C: closed form for the Burau image order modulo p, solved,
Theorems 4–7 for p ≥13 and Theorem 5 for 3, 5, 7, 11. Paper C: hard public-key problem
on B3, unsolved, Section 10, transparent membership does not constitute hardness. Paper
C: structure of finite quotients on more strands, unsolved, Section 10, only the reduced
three-strand model is treated. Paper C: zero-knowledge version, unsolved, Section 10,
no interactive protocol is simulated here.
Paper D: complete criterion for coordinate
determining sets, solved, Theorem 8, R9 gives only the full set determining. Paper D:
coordinate fibres and reflection bijection for n = 2, 3, solved, Theorem 9, R9. Paper
D: minimal sufficient set mixing arbitrary coordinates and global quantities, unsolved,
Section 10, Theorem 8 covers coordinate disclosure only. Paper D: from coordinate fi-
bres to computational hardness, unsolved, Section 10, only information-theoretic fibres
are given. Paper E: complete classification of fusion tables at ranks 2 to 4, solved, Theo-
rem 10, R5. Paper E: determining-set distributions at ranks 3, 4, solved, Theorem 11, R6.
Paper E: rank-five classification and determining sets, solved, Theorems 12 and 13, R7
and R8. Paper E: F-symbols and realizability as fusion categories, unsolved, Section 10,
only (V1)–(V4) bare tables are treated. Paper F: classification of fusion tables at rank
six and above, unsolved, Section 8, candidate number 235.
There are 25 problem rows in all: all 6 rows of paper A are unsolved; among the 6
rows of paper B, 1 is solved, 3 partially solved and 2 unsolved; among the 4 rows of
paper C, 1 is solved and 3 unsolved; among the 4 rows of paper D, 2 are solved and 2
unsolved; among the 4 rows of paper E, 3 are solved and 1 unsolved; paper F leaves 1
rank-six boundary unsolved. In total, 25 rows contain 7 solved, 3 partially solved and 15
unsolved; the body neither records the partially solved as solved nor removes the unsolved
from the list.
F.2
Three recheck samples
Sample one (the four completions of a first-row fibre): q = 3, n = 4, v = (1, 1, 1, 1).
By case (3) of Theorem 2, n −3 = 1, χ3(−1) = −1, K is one-dimensional of discriminant
−1; N0 = 1, N1 = 1, and the weighted sum is 1 + 3 = 4. The four completion matrices
47
are
M1 =


1
1
1
1
1
1
2
2
1
2
1
2
1
2
2
1

,
M2 =


1
1
1
1
1
1
2
2
1
2
2
1
1
2
1
2

,
M3 =


1
1
1
1
1
2
1
2
1
1
2
2
1
2
2
1

,
M4 =


1
1
1
1
1
2
2
1
1
2
1
2
1
1
2
2

.
All four matrices are symmetric, square to I and have first row v; they correspond to the
q = 3 lifts of one K-line together with the one completion with U = 0: U = 0 gives M1
(the case E = K ⊂W0), and the three nonzero lifts give M2, M3, M4. If the qr weight is
omitted, only the single completion of type M1 is left, or the three lifts are merged into
one, giving 2 instead of 4; this is precisely the mechanism of the failure of version V0.
Sample two (full-image check at p = 13): A =
−2
1
0
1

≡
11
1
0
1

, B =
1
0
2
−2

≡
1
0
2
11

(mod 13). Then x = ABA =
 0
−2
−4
0

≡
0
11
9
0

, y = AB =
0
−2
2
−2

≡
0
11
2
11

. Direct multiplication gives x2 = y3 = 8I (mod 13), in agreement with R4.
χ13(−2) = χ13(11) = −1, ord13(11) = 12, ord13(8) = 4; Theorems 6 and 7 give |G13| =
13 · 168 · 12 = 26208, 12 scalars, projective order 2184 and SL intersection 2184; the R3
readings of Table 9.3 agree term by term. This sample checks at once the non-square
branch and the branch where the number of scalars is m rather than 2m.
Sample three (the unmeasured prediction at p = 47): −2 ≡45 (mod 47), χ47(45) =
−1, ord47(45) = 46, ord47(8) = 23. Theorems 6 and 7 predict |G47| = 47 · 2208 · 46 =
4773696, 46 scalars, projective order 103776 (equal to | SL2(F47)|, since the projective
image is PGL2 when χ = −1), and SL intersection equal to | SL2(F47)| = 103776. If
a reader runs the same closure algorithm at p = 47, a mismatch in any of the four
columns refutes the corresponding theorem; this row is in neither recheck-QQM.py nor
recheck-QQN.py nor their readings CSVs and must not be cited as a measured value.
F.3
Terminology and evidence conventions
The evidence words used in this paper and their strict meanings are as follows, to avoid
mixing predictions, measurements and proofs. Proved: a complete human-written proof
is given, with hypotheses and conclusion written in the body; Theorems 1–4 and 6–11.
Proved (computer-assisted): the statement is at fixed finite parameters, with a deter-
ministic integer algorithm and complete enumeration readings; Theorems 5, 12 and 13.
Measured: a value read out by a script at specified parameters, responsible only for those
parameters; Tables 9.1, 9.2, 9.3 and 9.4. Proposed: a value computed from a proved for-
mula but not executed by the scripts of this paper, open to external checking; p = 47, 53;
q = 3, n = 5; some rows at q = 7, n = 4. Open: not answered here, explicitly listed in
Section 10 and Appendix F, not phrased in the proved tone; the 15 unsolved rows and
the open parts of the 3 partially solved rows of the list above.
48
F.4
Delivery self-check
The final self-check follows five items, each with a counterpart in the body or in the
readings files: first, abstract, keywords, introduction, body, references and appendices are
complete; second, all thirteen theorems have hypotheses, proof and boundary paragraphs,
and the body and appendix tables have captions and data; third, the basic numbers
are reconciled with the recomputation conventions of paper F, and the fusion-table and
coordinate-disclosure numbers with readings-QQN.csv and the independent records of
Appendix C; fourth, no sentence presents an unmeasured prediction as measured; fifth,
every finite check gives the four items: object, predicate, code point and recomputation
statement. The criterion for passing the self-check is not the page count but the item-
by-item checkability of these five items; the length arises naturally from the proofs, the
check tables and the boundary notes, with no artificial compression target.
G
Item-by-item expansion of matrix identities and finite in-
stances
G.1
Matrix multiplications of the Burau generators
Take A =
−2
1
0
1

, B =
1
0
2
−2

; the identities below are first computed in integer
matrices and then reduced modulo any odd prime p (expressions with denominator 2 are
read through the inverse of 2 modulo p).
Step 1: AB =
(−2) · 1 + 1 · 2
(−2) · 0 + 1 · (−2)
0 · 1 + 1 · 2
0 · 0 + 1 · (−2)

=
0
−2
2
−2

.
Step 2: ABA = (AB)A =
0 · (−2) + (−2) · 0
0 · 1 + (−2) · 1
2 · (−2) + (−2) · 0
2 · 1 + (−2) · 1

=
 0
−2
−4
0

. This is
exactly x.
Step 3: x2 =
 0
−2
−4
0
2
=
0 · 0 + (−2)(−4)
0(−2) + (−2) · 0
(−4) · 0 + 0(−4)
(−4)(−2) + 0 · 0

=
8
0
0
8

= 8I.
Step 4: y = AB =
0
−2
2
−2

, y2 =
0 · 0 + (−2) · 2
0(−2) + (−2)(−2)
2 · 0 + (−2) · 2
2(−2) + (−2)(−2)

=
−4
4
−4
0

;
y3 = y2y =
(−4) · 0 + 4 · 2
(−4)(−2) + 4(−2)
(−4) · 0 + 0 · 2
(−4)(−2) + 0(−2)

=
8
0
0
8

= 8I. Hence for every odd
prime p, x2 = y3 = 8I holds in Fp; the readings (8, 0, 0, 8) and (8, 0, 0, 8) produced by R4
at p = 13 are merely an instance of this general identity.
Step 5: B−1. Since det B = −2, B−1 = (−1/2)
−2
0
−2
1

=
1
0
1
−1/2

; indeed BB−1 =
1
0
2
−2
 1
0
1
−1/2

=

1
0
2 −2
−1 + 1

= I.
Step 6: C = AB−1 =
−2
1
0
1
 1
0
1
−1/2

=
−2 + 1
−1/2
1
−1/2

=
−1
−1/2
1
−1/2

.
49
The powers of C are computed in exact rational arithmetic; Table G.1 lists the four
entries for k = 1 to 6.
Note only that the upper-right entries for k = 1 to 6 are
−1/2, 3/4, −5/8, 3/16, 11/32, −45/64 in order, with denominators powers of 2 and numer-
ators ±1, ±3, ±5, ±11, ±45; for p ≥13 no numerator is divisible by p, so the upper-right
entries of Ck are nonzero and Ck is not scalar.
Table G.1: Exact rational entries of Ck (k = 1 to 6).
k
upper left
upper right
lower left
lower right
1
−1
−1/2
1
−1/2
2
1/2
3/4
−3/2
−1/4
3
1/4
−5/8
5/4
7/8
4
−7/8
3/16
−3/8
−17/16
5
17/16
11/32
−11/16
23/32
6
−23/32
−45/64
45/32
−1/64
The lower-right entries of Table G.1, together with the upper-right ones, show that Ck
is non-scalar for k = 1 to 6 even at p = 13; the upper-right entry 91/128 of C7 contains
the factor 13, so at p = 13 the upper-right entry of C7 is 0, but this does not affect
the conclusion that the projective order of C exceeds 6, because excluding A4, S4, A5
only requires checking that Ck is non-scalar for k = 1 to 6. At p = 5 the numerator of
−45/64 is divisible by 5, and at p = 3 the numerator −45 is divisible by 3, consistent
with p = 5, 3 falling into the exception table; at p = 7, 11 the numerators for k = 1 to
6 are still nonzero, but other stages (common roots for Borel, or the structure of low-
order subgroups) place the classification in the exceptions, which are therefore listed in
Theorem 5.
G.2
Projective computation of xyx and the dihedral exclusion
x =
 0
−2
−4
0

, y =
0
−2
2
−2

. First xy =
0 · 0 + (−2) · 2
0(−2) + (−2)(−2)
(−4) · 0 + 0 · 2
(−4)(−2) + 0(−2)

=
−4
4
0
8

. Multiplying by x: xyx =
(−4) · 0 + 4 · (−4)
(−4)(−2) + 4 · 0
0 · 0 + 8 · (−4)
0(−2) + 8 · 0

=
−16
8
−32
0

.
Since x2 = 8I, x−1 = x/8, and in projective space x−1 is in the same class as x, so xyx−1
and xyx differ only by a nonzero scalar. Dividing xyx by −8 gives
2
−1
4
0

.
Comparing
2
−1
4
0

with y =
0
−2
2
−2

: if [ 2 −1
4
0 ] = λ[ 0 −2
2 −2 ] for some λ ∈F∗
p, the lower-
right corner gives 0 = λ(−2), hence λ = 0, a contradiction (2̸ = 0 for odd p). Comparing
2
−1
4
0

with y2 =
−4
4
−4
0

: if [ 2 −1
4
0 ] = µ[ −4 4
−4 0 ], the lower-right corner 0 = µ · 0 gives
no constraint; the upper-left corner gives 2 = −4µ, so µ = −1/2; the lower-left corner
gives 4 = −4µ, so µ = −1; the two give −1/2 = −1, that is 1/2 = 0, a contradiction
for odd p. Hence xyx does not lie in the projective image of ⟨y⟩= {I, y, y2}, and x does
not normalise ⟨y⟩. This computation is independent of p (it only requires p̸ = 2) and
therefore holds for all p ≥7; at p = 3 the projective order of y may degenerate, but p = 3
is listed separately in Theorem 5.
50
G.3
Determinant image and scalar intersection at p = 13
At p = 13, −2 = 11.
Powers of 11: 111 = 11, 112 = 121 ≡4, 113 ≡44 ≡5,
114 ≡55 ≡3, 115 ≡33 ≡7, 116 ≡77 ≡12 ≡−1, 117 ≡−11 ≡2, 118 ≡22 ≡9,
119 ≡99 ≡8, 1110 ≡88 ≡10, 1111 ≡110 ≡6, 1112 ≡66 ≡1. Hence ord13(11) = 12 and
H = ⟨11⟩= F∗
13. The determinant image is all of F∗
13; by Theorem 6, G13 = det−1(F∗
13) =
GL2(F13), of order | SL2(F13)| · 12 = 13 · 168 · 12 = 26208, equal to the |G| of Table 9.3.
A scalar matrix λI lies in G13 if and only if λ2 ∈F∗
13, which always holds, so the scalar
intersection consists of all 12 nonzero scalars (scalars 12 in the table); the projective order
is 26208/12 = 2184 = | PGL2(F13)| (projective 2184 in the table); the SL intersection is
SL2(F13) itself, of order 2184. Note that here χ13(−2) = −1, so Theorem 7 gives the
scalar number m = 12 rather than 2m = 24; using 2m would contradict the 12 in the
table.
Order of 8 modulo 13: 81 = 8, 82 = 64 ≡12 ≡−1, hence 84 ≡1 and ord13(8) = 4
(d = 4 in Table 9.3). The image of the central element z = (σ1σ2)3 is 8I; the intersection
of the linear kernel with the centre is 4Z, that is, at p = 13 the power zk falls into the
linear kernel if and only if 4 divides k. The projective kernel contains the whole ⟨z⟩,
because 8kI is scalar for every k. The two periods 4 and 12 must not be mixed; the “How
it is misread” paragraph of Theorem 7 is set precisely for this point.
G.4
Check of the four completion matrices of a first-row fibre
For q = 3, n = 4, v = (1, 1, 1, 1), the four matrices M1 to M4 of sample one are
symmetric, with first row v. Direct computation of M 2
i modulo 3: for M1, the inner
product of the first row with the first column is 1 · 1 + 1 · 1 + 1 · 1 + 1 · 1 = 4 ≡1;
with the second column 1 · 1 + 1 · 1 + 1 · 2 + 1 · 2 = 6 ≡0; with the third column
1·1+1·2+1·1+1·2 = 6 ≡0; with the fourth column 1·1+1·2+1·1+1·2 = 6 ≡0; the
remaining entries follow step by step from symmetry and the equal row lengths. The four
matrices differ only in the arrangement of the lower-right 3 × 3 block: M1 corresponds to
E = K (the one-dimensional subspace of the quotient K taken in full, the zero lift with
U = 0), while M2 to M4 correspond to the three nonzero lifts of the same one-dimensional
subspace K of the quotient space to L⊥∩W0; if the lifts are taken to be unique, M2 to
M4 merge into one, giving the candidate value 2 instead of the actual 4. This check
corresponds item by item to the qr weight of case (3) of Theorem 2, and is exactly where
versions V0 and V1 of the failure ledger in Appendix C differ.
G.5
Arithmetic expansion of the prediction at p = 47
At p = 47, −2 ≡45. To test χ47(45): 45 ≡−2; 47 ≡7 (mod 8), so (−2/47) =
(−1/47)(2/47) = −1 (since 47 ≡3 (mod 4), (−1/47) = −1; 47 ≡7 (mod 8), (2/47) =
1), hence χ47(45) = −1. ord47(45) = 46 by successive multiplication (45 generates F∗
47),
and ord47(8) = 23. | SL2(F47)| = 47(472 −1) = 47 · 2208 = 103776; |G47| = 103776 · 46 =
4773696; by Theorem 7 the scalar number is m = 46 when χ = −1; the projective order
is |G|/46 = 103776, equal to | SL2(F47)| (when χ = −1 the projective image is PGL2, of
order p(p2 −1) = 103776); the SL intersection is SL2(F47) itself, of order 103776. The
row p = 43 in Table 9.3 (with χ = −1, m = 7) has the same structure as the prediction
51
at p = 47, and a reader may take p = 47 as the next check point.
H
Proof dependency graph and recheck list
H.1
Dependencies among the theorems
The proof dependencies of this paper can be organised into seven chains, each with
inputs that land in the body or the appendices. First, the counting chain: Lemma 1 (or-
thogonal group orders) and Lemma 2 (Witt transitivity and stabilisers) →Theorem 1 (Nr
and N(q, n)) →low-rank closed forms; Theorem 1 →Theorem 3 (fixed-space and trace
distributions); Theorem 1 →cases (1) and (2) of Theorem 2, while case (3) additionally
needs the quotient discriminant and the qr lifting. Second, the projective Burau chain:
matrix identities x2 = y3 = 8I (G.1) →common fixed-point exclusion of Borel (Theo-
rem 4 (1)) →xyx excluding dihedral (G.2) →Ck excluding A4, S4, A5 (G.1) →Dickson
PGL2 classification (Appendix B.1) →Theorem 4. Third, the full-image chain: Theo-
rem 4 →projective commutator equal to PSL2 →the unique involution of SL2 excluding
index-two subgroups →Theorem 6 (commutator and full image order) →Theorem 6 (5)
membership criterion. Fourth, the centre chain: z 7→8I (G.1) →Theorem 7 (1); Theo-
rem 6 (5) →scalar intersection λ2 ∈H →Theorem 7 (2); Theorems 4 and 6 →projective
order →Theorem 7 (4). Fifth, the exception chain: closure algorithm C.1 →Theorem 5
and the four rows p = 3, 5, 7, 11 of Table 9.3; this chain does not depend on the Dickson
classification and is an independent finite check. Sixth, the coordinate-disclosure chain:
spectral decomposition of Ωn(q) →diagonal flips and the 2 × 2 flip block of Theorem 8;
the n = 2 equations and the n = 3 isotropic branch →Theorem 9; exhaustive check
R9. Seventh, the fusion-table chain: commutativity and self-duality generating S3 →
free coordinates of Theorem 10; integral associativity filtering of all candidates →rank
2 to 4 classification →Theorem 10 and R5; projection images and difference-set hitting
→Theorem 11 and R6; two independent enumerations and S4 orbits →Theorem 12 and
R7; 8,114 difference sets and subset-sum count on complements →Theorem 13 and R8.
There is no cycle in these dependencies: case (3) of Theorem 2 uses Nr (Theorem 1) but
not conversely; Theorem 6 uses Theorem 4 but not conversely; Theorem 7 uses Theorem 6
(5) and Theorem 4, but is not cited by Theorem 6; Theorems 8 and 9 do not depend
on the Burau chain; Theorems 10–13 use only (V1)–(V4) and finite enumeration and do
not depend on Theorems 1–9. The only forward reference is that Section 1 first lists the
theorem numbers and the later sections give the proofs; a reader may read Sections 2, 3,
6 and 7 first, then return to the list of Section 1.
H.2
Recheck list
It is suggested to recheck in the following order, each step having a counterpart in the
body or in the scripts. Step one: read Theorem 1 and its proof, substitute q = 3, n = 4
into r = 0, 1, 2, 3, 4 and check the sum 1 + 24 + 90 + 24 + 1 = 140. Step two: read case
(3) of Theorem 2, check the discriminant −1 of the quotient K and the lifting weight qr,
substitute q = 3, n = 4 and obtain 1+3 = 4. Step three: read parts (1)–(4) of Theorem 4
52
and check the Borel common root p = 7, xyx /∈⟨y⟩and the upper-right entries of C1 to
C6. Step four: read the proof of Theorem 6 and check the unique element of order 2,
namely −I, and the two inclusions for G = det−1(H); then read Theorem 7 and check
the branches 2m and m according to χ(−2). Step five: read Theorems 8 and 9 and check
the n = 2 equations and the unique solution in the n = 3 isotropic branch. Step six: read
Theorems 10 and 11 and Section 8 with Theorems 12 and 13, and check the number of
free coordinates, the orbit–stabiliser relation and the difference-set hitting criterion. Step
seven: run the companion script recheck-QQN.py and check rank-four admissible tables
22, classes 6, determining sets 88, rank-five admissible tables 132, classes 10, determining
sets 3,724; the basic block R1–R4 and the coordinate-disclosure block R9 are checked
under the conventions of papers F and D and the records of Appendix C. Beyond these
steps, Appendix F gives the unsolved problems and the evidence conventions; if one
remembers only one thing, remember that Theorems 5, 12 and 13 are computer-assisted
finite statements, the remaining theorems have hand-written proofs, Tables 9.1–9.4 are
measurements, and p = 47, 53 and q = 3, n = 5 are predictions.
H.3
Result of the delivery self-check
Checking the five items of Appendix F.4 one by one: abstract, keywords, introduc-
tion, body, references and appendices are complete; all thirteen theorems have hypothe-
ses, proof and boundary paragraphs, and the body tables and the appendix tables of
Appendices A, D, E, F, G and I are present; the basic numbers of the body are rec-
onciled under the recomputation conventions of paper F, the fusion-table numbers with
readings-QQN.csv, and the coordinate numbers with the independent records of Sec-
tion 6 and Appendix C; the R1 six groups, R2 four groups, R3 thirteen groups, R4 one
group, R5 seven groups, R6 three groups, R7 thirteen groups, R8 ten groups and R9 six
groups all have counterparts in the body or appendices; the predictions p = 47, 53, q = 3,
n = 5 and q = 7, n = 4 are all marked unmeasured; every finite check gives object,
predicate, code point and recomputation statement. The self-check passes, and the page
count is formed by the content rather than by artificial compression.
I
Recomputation files, readings and hashes
Three recomputable materials accompany this paper:
the recomputation script
recheck-QQN.py, the readings ledger readings-QQN.csv, and the reading–theorem cor-
respondence of Table I.1. All three are implemented in the standard library only; the last
line of the script prints ALL PASS when the check passes; every row of the readings ledger
states the theorem it corresponds to, and readings without a corresponding theorem are
not entered.
53
Table I.1: Correspondence between readings and theorems.
reading
value
theorem
reading
rank-4 admissible tables
22
Theorem 10
22 labelled tables, 6 classes
rank-4 determining sets
88
Theorem 11
total 88
rank-5 admissible tables
132
Theorem 12
132 labelled tables
rank-5 classes
10
Theorem 12
10 classes, sizes 24, 24, 24, 12, 12, 12, 8, 8, 4, 4
rank-5 determining sets
3724
Theorem 13
total 3724, minimum size 12
rank-5 distribution
12:21, . . . , 20:1
Theorem 13
sizes 12 to 20: 21, 264, 852, 1176, 886, 400, 108, 16, 1
Table I.2: Hashes of the recomputation files.
file
content
first twelve digits of SHA256
recheck-QQN.py
recomputation script of this paper
6789023f6d19
readings-QQN.csv
reading ledger of this paper
ea129e1801df
The hash is the first twelve digits of SHA256; changing one character changes it, so it
can be used to check whether the delivered files and the recomputation files are of the
same version. The values of Table I.1 are outputs of the actual run of the script, not
hand-filled; any assertion not covered by the script does not appear in this table.
54
