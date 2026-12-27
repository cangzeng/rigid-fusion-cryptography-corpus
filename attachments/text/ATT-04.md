Rigid Fusion Cryptography D - Public Coordinate
Fibres and Minimal Determining Sets of Symmetric
Orthogonal Matrices over Finite Fields
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 24, 2026
Abstract
Let q be an odd prime power, Fq the finite field with q elements, and Ωn(q) the
set of n × n matrices over Fq satisfying ST = S and S2 = I. This paper formulates
the question “how many matrices remain once some coordinates of a public matrix
are given” as a fibre counting problem for the coordinate projection: for a coordinate
subset T of Ωn, if the projection S 7→S|T is injective on the whole of Ωn(q), then T
is called a determining set. We give six results: first, a bijection between Ωn(q) and
orthogonal decompositions V = U ⊥U⊥is established, yielding a general counting
framework; second, |Ω2(q)| = q +2−χ(−1) and |Ω3(q)| = 2q2 +2 are proved; third,
for every n ≥2 and odd prime power q, a coordinate subset T is a determining
set if and only if T contains all n(n + 1)/2 upper triangular coordinates, and every
proper subset admits a consistent assignment with fibre of size at least 2; fourth,
for n = 2 the first-row fibres and the diagonal fibres are classified exactly; fifth, for
n = 3 a complete four-branch classification of first-row fibres is given, including the
zero-fibre branch when the vector norm is not 1; sixth, the bijection between non-
isotropic lines and reflections is proved, and the integer trace distribution for n = 3
is given. The whole text uses only finite-field linear algebra, quadratic characters
and elementary group actions, and does not interpret fibre counts as computational
hardness.
Keywords: symmetric orthogonal matrices; finite fields; projection fibres; minimal deter-
mining sets; orthogonal spaces; quadratic characters
1
Introduction
Symmetric orthogonal matrices over finite fields carry both symmetry and the invo-
lution property and are basic objects of orthogonal geometry, classification of bilinear
forms and classical group theory [1][2][3]; systematic treatments of classical groups and
linear groups are found in [4][5], and foundations of finite-field algebra and linear al-
gebra in [8][9]. Let V = Fn
q be equipped with the standard symmetric bilinear form
⟨x, y⟩= Pn
i=1 xiyi; then ST = S and S2 = I is equivalent to S being a self-adjoint
involutive isometry of V . The eigenvalues and eigenspaces of such matrices have a clear
structure: eigenvalues can only be ±1, the two eigenspaces are mutually orthogonal, and
both are non-degenerate subspaces [2][5].
When only part of the matrix entries is made public, a natural question is: given the
entry values on a subset T, how many matrices remain possible; and which coordinates
must be published to determine the whole matrix uniquely. This is not ordinary linear
interpolation, because the equations ST = S and S2 = I couple diagonal entries, off-
diagonal entries and the subspace decomposition. This paper writes these three questions
as a determining set criterion, fibre counts and a first-row fibre classification, and gives
complete closed forms in low dimensions.
The paper is organised as follows. Section 2 gives the definitions and the spectral
decomposition lemma. Section 3 proves the total count formulas in dimensions two and
three. Section 4 proves the minimal determining set criterion for general n. Section 5
gives the closed forms for the first-row and diagonal fibres at n = 2. Section 6 gives
the four-branch classification of first-row fibres at n = 3. Section 7 proves the reflection
bijection and the trace distribution.
Section 8 gives the finite checks and the model
boundary.
Conventions. Throughout, q is an odd prime power unless stated otherwise, Fq is
the finite field with q elements, V = Fn
q carries the standard symmetric bilinear form
⟨x, y⟩= Pn
i=1 xiyi, and Q(v) = ⟨v, v⟩= P
i v2
i is the associated quadratic form. The
quadratic character χ = χq takes the values 1 on nonzero squares, −1 on nonsquares
and 0 at 0; in particular χ(−1) = 1 when q ≡1 (mod 4) and χ(−1) = −1 when
q ≡3 (mod 4). Matrices act on column vectors, v is identified with the column of its
coordinates, and S|T denotes the restriction of the entries of S to a coordinate subset
T ⊆En. All equalities of entries are read in Fq; the integer trace is always written tr(S)
and is not a field element.
Relation to the literature. Symmetric matrices with square the identity are the self-
adjoint involutions of the orthogonal space (V, ⟨·, ·⟩); their classification by eigenspaces
is part of the standard theory of orthogonal spaces and classical groups [2][3][5], and the
counting of subspaces of given type goes back to [4][6][7]. The quadratic character sums
used here, including the counts of x2 + y2 = 1 and of zeros of x2
1 + x2
2 + x2
3, are drawn
from [1][8]. The present text does not use the classification of classical groups beyond the
elementary facts recalled in Section 2 and proves every count it uses; the contribution is
the organisation of the projection fibres and the explicit closed forms for n = 2, 3.
2
2
Definitions and the spectral decomposition lemma
Definition 2.1. Let q be an odd prime power, Fq the finite field with q elements, V = Fn
q ,
⟨x, y⟩= Pn
i=1 xiyi. Write Ωn(q) = {S ∈Mn(Fq) : ST = S, S2 = I} and N(q, n) =
|Ωn(q)|.
Definition 2.2. Write En = {(i, j) : 1 ≤i ≤j ≤n} for the upper triangular coordinate
set, |En| = n(n + 1)/2. For T ⊆En and a map v : T →Fq, call v consistent if there
is S ∈Ωn(q) with S|T = v; define the fibre NT(v) = |{S ∈Ωn(q) : S|T = v}|. Call T a
determining set if the restriction map S 7→S|T is injective on Ωn(q).
Notation. χ = χq is the quadratic character on Fq, with χ(0) = 0; for odd q one has
χ(−1) = 1 when q ≡1 (mod 4) and χ(−1) = −1 when q ≡3 (mod 4) [1].
For a subspace U ≤V , write U ⊥= {v ∈V : ⟨u, v⟩= 0 for all u ∈U}. Call U
non-degenerate if U ∩U ⊥= {0}; then V = U ⊥U ⊥is an orthogonal direct sum.
Lemma 2.3 (Spectral decomposition). S ∈Ωn(q) if and only if there is a non-degenerate
subspace U ≤V such that S is the identity on U and minus the identity on U ⊥; this U
is uniquely determined by S as the +1 eigenspace.
[Proved]
What the label preserves. A two-way equivalence: both directions hold on the given class,
and dropping either direction leaves only a one-sided implication. How it is misread.
Using one direction alone as a sufficient condition.
Proof. If ST = S and S2 = I, then S is self-adjoint. Its minimal polynomial divides
(x −1)(x + 1); since q is odd, the two factors are coprime, so S is diagonalisable. Let
U = ker(S −I), W = ker(S + I); then V = U ⊕W. For u ∈U and w ∈W, ⟨u, w⟩=
⟨Su, w⟩= ⟨u, Sw⟩= −⟨u, w⟩, so 2⟨u, w⟩= 0 and U ⊥W. If u ∈U ∩U ⊥, then u is
orthogonal to both U and W, hence to V , and non-degeneracy of the standard form gives
u = 0; the same holds for W. Hence U, W are non-degenerate and W = U ⊥. Conversely,
if V = U ⊥U ⊥with U non-degenerate, define S(u + w) = u −w for u ∈U, w ∈U ⊥.
This operator is self-adjoint for the standard inner product, so its matrix is symmetric,
and S2 = I.
3
V = Fn
q with ⟨x, y⟩= P
i xiyi
V+ = ker(S −I)
S = +1, dimension k
V−= ker(S + I)
S = −1, dimension n −k
non-degenerate U ≤V , V = U ⊥U⊥
S ∈Ωn(q), ST = S, S2 = I
|Ωn(q)| = Pn
k=0 Nn,k, Nn,k = number of k-dimensional non-degenerate subspaces
U = V+
W = V−= V ⊥
+
V = V+ ⊥V−
bijection of Lemma 2.3
Figure 2.1: Spectral decomposition of a symmetric orthogonal matrix. A matrix S ∈Ωn(q)
corresponds bijectively to a non-degenerate subspace U = V+, with S = +1 on U and S = −1
on U⊥= V−; summing over the possible dimensions k gives the counting framework of
Theorem 3.1.
3
Totals in dimensions two and three
Theorem 3.1 (general counting framework). For every n ≥1, N(q, n) = Pn
k=0 Nn,k,
where Nn,k is the number of k-dimensional non-degenerate subspaces of V .
[Proved]
What the label preserves. An exact count or structural description of a finite object:
the value is determined by explicit parameters and carries no assertion of computational
hardness. How it is misread. Reading the counting formula as a hardness proof, or reading
an asymptotic condition as a numerical approximation for small parameters.
Proof. By Lemma 2.3, S corresponds bijectively to its +1 eigenspace U; the subspace U
may be any non-degenerate subspace, its dimension k ranging from 0 to n. Summing
over k gives the formula.
Theorem 3.2 (closed forms in dimensions two and three). For an odd prime power q,
N(q, 2) = q + 2 −χ(−1) and N(q, 3) = 2q2 + 2.
[Proved]
What the label preserves. The branch that holds under the standing hypotheses of Sec-
tion 3, totals in dimensions two and three. How it is misread. Treating it as an uncondi-
tional statement after dropping the standing hypotheses.
Proof. For n = 2 write S =
a
b
b
d

. The condition S2 = I gives a2+b2 = 1, b(a+d) = 0,
b2 + d2 = 1. If b = 0, then a, d ∈{±1}, giving 4 matrices. If b̸ = 0, then d = −a and
4
a2 + b2 = 1. The equation a2 + b2 = 1 has q −χ(−1) solutions [1]; among them b = 0
gives a = ±1, two solutions. Hence b̸ = 0 contributes q −χ(−1) −2 matrices, and the
total is 4 + q −χ(−1) −2 = q + 2 −χ(−1).
For n = 3 count by dimension via Theorem 3.1. The dimensions k = 0 and k = 3
give one matrix each. For k = 1 the non-degenerate subspaces are non-isotropic lines;
F3
q has q2 + q + 1 lines in total, and the projective points with x2 + y2 + z2 = 0 lie on
a non-degenerate conic, q + 1 in number [6][7], so there are q2 non-isotropic lines. Non-
degenerate planes (k = 2) correspond to non-degenerate lines by U 7→U ⊥, so there are
q2 of them as well. The total is 1 + 1 + q2 + q2 = 2q2 + 2.
Example 3.3 (first values of the two closed forms). For q = 3, 5, 7, 11 the formula
q + 2 −χ(−1) gives 3 + 2 + 1 = 6, 5 + 2 −1 = 6, 7 + 2 + 1 = 10 and 11 + 2 + 1 = 14, since
χ(−1) = 1 for q ≡1 (mod 4) and −1 for q ≡3 (mod 4). For q = 3, 5, 7 the formula
2q2 + 2 gives 20, 52, 100. These six values at n = 3 and four values at n = 2 are exactly
the rows of Table C.1 obtained by direct enumeration, and the two columns of that table
agree in every row.
At n = 3 and q = 3 the counting framework of Theorem 3.1 reads |Ω3(3)| = N3,0 +
N3,1 + N3,2 + N3,3 = 1 + 9 + 9 + 1: the constants are I and −I; the 9 non-isotropic
lines give dim V+ = 1; their orthogonal complements, the 9 non-degenerate planes, give
dim V+ = 2. This is the same split 1/9/9/1 as in the trace table of Theorem 7.1, and the
same as the trace distribution recorded in Table C.5.
4
The minimal determining set criterion
Theorem 4.1 (determining set criterion for general n). Let q be an odd prime power and
n ≥2. For T ⊆En, T is a determining set if and only if T = En. Every proper subset
T admits a consistent partial assignment whose fibre has size at least 2.
[Proved]
What the label preserves. A two-way equivalence: both directions hold on the given class,
and dropping either direction leaves only a one-sided implication. How it is misread.
Using one direction alone as a sufficient condition.
Proof. Sufficiency is clear. For necessity, let T̸ = En and pick a coordinate e ∈En \ T.
If e = (i, i) is diagonal, take S = I and S′ = diag(1, . . . , 1, −1, 1, . . . , 1) with −1 in the
i-th diagonal position and 1 elsewhere. Both are symmetric with square the identity and
differ only at (i, i), so they agree on T while being distinct. If e = (i, j) with i < j is
strictly upper triangular, take the 2 × 2 block of S on coordinates {i, j} to be
0
1
1
0

with all other diagonal entries 1 and all other off-diagonal entries 0; take the block of S′ to
be
 0
−1
−1
0

with all other positions equal to those of S. Both matrices are symmetric
with square the identity and differ only at (i, j) and the symmetric position (j, i); since
5
the upper triangular coordinates record (i, j) once, the restrictions to T coincide while
the matrices differ. As q is odd, 1̸ = −1. Hence T is not a determining set, and the
common restriction value gives a consistent assignment whose fibre contains at least two
matrices.
Note to Theorem 4.1: if the publication mode is to release the upper triangular entries
one by one, then the unique minimal sufficient set of published coordinates is the full
set of entries; there is no combination that publishes only part of the entries and still
determines the whole family uniquely. This differs from publishing global quantities such
as a whole row, the trace, or the dimension of a fixed space: a global quantity is not a
coordinate subset, and its fibres can be larger than 1. The two publication modes must
not be mixed.
Example
4.2
(a
collision
at
n
=
3,
q
=
5).
Let
E3
=
{(1, 1), (1, 2), (1, 3), (2, 2), (2, 3), (3, 3)} and let T
= E3 \ {(2, 3)}.
The two matri-
ces
S =


1
0
0
0
0
1
0
1
0

,
S′ =


1
0
0
0
0
4
0
4
0


both lie in Ω3(5): each is symmetric, and each squares to I3 because 02 + 12 = 1 and
02 + 42 = 16 ≡1 (mod 5).
On the five coordinates of T they agree:
the entries
(1, 1), (1, 2), (1, 3), (2, 2), (3, 3) equal 1, 0, 0, 0, 0 for both. They differ only on (2, 3) and
its symmetric partner (3, 2). Hence the common restriction to T has fibre at least 2, and
T is not a determining set, in agreement with Theorem 4.1.
Example 4.3 (a diagonal collision at n = 2, q = 3). Let T = E2 \ {(2, 2)}. The two
matrices I2 =
1
0
0
1

and
1
0
0
2

both lie in Ω2(3) and agree on (1, 1) and (1, 2) (values
1 and 0), while they differ at (2, 2). The fibre of that common value on T has size 2,
again in agreement with Theorem 4.1.
Example 4.4 (an off-diagonal collision at n = 4, q = 3). Let T = E4 \ {(3, 4)}, so that
all upper triangular coordinates except the entry (3, 4) are published. Put
S =




1
0
0
0
0
1
0
0
0
0
0
1
0
0
1
0



,
S′ =




1
0
0
0
0
1
0
0
0
0
0
2
0
0
2
0



.
Both matrices are symmetric. For S the only nonzero entries lie in a 2 × 2 block
0
1
1
0

on coordinates {3, 4} whose square is I2, the rest being I2; hence S2 = I4, and the same
computation with 22 = 1 in F3 gives (S′)2 = I4. On T the two matrices have identical
entries: all diagonal entries equal 1, entries (1, 2), (1, 3), (1, 4), (2, 3), (2, 4) equal 0. They
differ only at (3, 4) (and (4, 3)). So the common restriction to T has a fibre with at least
two elements, and T is not a determining set, as Theorem 4.1 asserts for every n ≥2.
6
5
Closed forms for fibres in dimension two
Theorem 5.1 (first-row fibre for n = 2). Let q be an odd prime power and S ∈Ω2(q)
with first row (a, b). Given (a, b) ∈F2
q: if a2 + b2̸ = 1, the number of completions is 0; if
a2 + b2 = 1 and b̸ = 0, the number of completions is 1 (d = −a); if a2 + b2 = 1 and b = 0
(that is a = ±1), the number of completions is 2 (d = ±1).
[Proved]
What the label preserves. An exact count or structural description of a finite object:
the value is determined by explicit parameters and carries no assertion of computational
hardness. How it is misread. Reading the counting formula as a hardness proof, or reading
an asymptotic condition as a numerical approximation for small parameters.
Proof. The completion d must satisfy d2 = 1 −b2 = a2 and b(a + d) = 0. When b̸ = 0,
a + d = 0 and d = −a is unique; when b = 0, d2 = 1 and d = ±1, two choices.
Theorem 5.2 (diagonal fibre for n = 2). Given the diagonal (a, d): (i) if a = d, the
fibre is 2 (when a = 0), 1 (when a = ±1), 0 (otherwise); (ii) if a = −d and a̸ = 0, the
fibre is 1 + χ(1 −a2); (iii) if a̸ = ±d, the fibre is 0. At a = d = 0 both branch conditions
occur but give the same value 2; by convention this point is assigned to (i) to avoid double
counting.
[Proved]
What the label preserves. An exact count or structural description of a finite object:
the value is determined by explicit parameters and carries no assertion of computational
hardness. How it is misread. Reading the counting formula as a hardness proof, or reading
an asymptotic condition as a numerical approximation for small parameters.
Proof. (i) When a = d the conditions become a2 + b2 = 1 and 2ab = 0. If a = 0, then
b2 = 1 gives two solutions; if a = ±1, then b = 0 gives one solution; if a /∈{0, ±1},
then b = 0 contradicts a2 = 1 and there is no solution. (ii) When a = −d, the equation
b(a + d) = 0 holds automatically and only b2 = 1 −a2 remains; the number of solutions
of this equation is 1 + χ(1 −a2): two when 1 −a2 is a nonzero square, one when it is
zero, none when it is a nonsquare. (iii) If a̸ = ±d, then a2̸ = d2, and a2 + b2 = 1 and
d2 + b2 = 1 cannot hold simultaneously.
Example 5.3 (first-row and diagonal fibres at q = 5, n = 2). Over F5 the squares are
0, 1, 4. First rows: for (a, b) = (1, 0) one has a2 + b2 = 1 and b = 0, so the fibre is 2
(d = ±1); for (a, b) = (0, 1) one has a2 + b2 = 1 and b̸ = 0, so the fibre is 1 (d = 0);
for (a, b) = (2, 1) one has a2 + b2 = 4 + 1 = 0̸ = 1, so the fibre is 0. Diagonal pairs:
for (a, d) = (0, 0) branch (i) gives 2 (b = ±1); for (1, 4) branch (ii) gives 1 + χ(1 −1) =
1 + 0 = 1 (b = 0); for (2, 3) branch (ii) gives 1 + χ(1 −4) = 1 + χ(2) = 1 −1 = 0 since
2 is a nonsquare modulo 5; for (1, 1) branch (i) gives 1 (b = 0). Summing over all 25
first rows gives fibre counts 21/2/2 and over all 25 diagonals 20/4/1, in agreement with
Tables C.2 and C.3.
7
The two closed forms can also be checked against the totals of Lemma 2.3: summing
the first-row fibres of Theorem 5.1 over all first rows gives P
a,b F1(a, b) = N(q, 2), and
summing the diagonal fibres of Theorem 5.2 over all diagonals gives the same number.
At q = 5 both sums equal 0 · 21 + 1 · 2 + 2 · 2 = 6, in agreement with N(5, 2) = 6.
6
Four-branch classification of first-row fibres in dimension
three
Theorem 6.1 (first-row fibre for n = 3). Let v = (a, b, c) ∈F3
q and F(v) = |{S ∈
Ω3(q) : Se1 = v}|. Then: (i) if a2 + b2 + c2̸ = 1, then F(v) = 0; (ii) if v = ±e1, then
F(v) = N(q, 2) = q + 2 −χ(−1); (iii) if a2 + b2 + c2 = 1 and a2̸ = 1, then F(v) = 2; (iv)
if a2 + b2 + c2 = 1, a2 = 1 and (b, c)̸ = (0, 0), then F(v) = 1; this branch exists only when
−1 is a square in Fq.
[Proved]
What the label preserves. An exact count or structural description of a finite object:
the value is determined by explicit parameters and carries no assertion of computational
hardness. How it is misread. Reading the counting formula as a hardness proof, or reading
an asymptotic condition as a numerical approximation for small parameters.
Proof. (i) If S ∈Ω3(q), then S preserves the inner product, so ⟨Se1, Se1⟩= ⟨e1, e1⟩= 1;
on the other hand ⟨Se1, Se1⟩= a2 + b2 + c2, a contradiction.
(ii) If v = ±e1, then S preserves the line ⟨e1⟩and its orthogonal complement e⊥
1 ; the
latter is a two-dimensional non-degenerate space, and the restriction of S to e⊥
1 is an
arbitrary element of Ω2(q), so F(v) = N(q, 2).
(iii) Let a2̸ = 1. The plane P = span(e1, v) has Gram matrix
1
a
a
1

with determinant
1 −a2̸ = 0, so P is non-degenerate. From Se1 = v and S2 = I we get Sv = e1; thus S is
completely determined on the basis (e1, v). The complement P ⊥is a one-dimensional non-
degenerate space; on any one-dimensional non-degenerate space the only automorphisms
T with T T = T, T 2 = I are the identity and minus the identity (if the basis vector is u,
then Tu = λu with λ2 = 1, so λ = ±1), two choices. Hence F(v) = 2.
(iv) Let a2 = 1 and (b, c)̸ = (0, 0). Replacing S by −S preserves symmetry and the
involution property and multiplies the first row by −1, so it suffices to treat a = 1. From
a2 + b2 + c2 = 1 we get b2 + c2 = 0 with (b, c)̸ = (0, 0), so b, c are both nonzero and there
is λ ∈F×
q with c = λb and λ2 = −1. Write S =


1
b
c
b
d
e
c
e
f

. The condition S2 = I
gives b(1 + d) + ce = 0, c(1 + f) + be = 0, bc + de + ef = 0, as well as b2 + d2 + e2 = 1,
c2 + e2 + f 2 = 1. Substituting c = λb and λ2 = −1, the first two equations become
1 + d + λe = 0 and λ(1 + f) + e = 0, so d = −1 −λe and f = −1 + λe. Substituting
further into bc + de + ef = 0 gives λb2 −2e = 0, hence e = λb2/2, d = −1 + b2/2,
f = −1 −b2/2. Substituting these three expressions back into the two norm equations,
8
using b2 + c2 = 0, yields identities, so this S exists. Moreover, in the derivation above
each step determines e, d, f uniquely by linear equations, so the solution is unique; for
a = 1 the fibre is 1, and for a = −1 it is also 1 by S 7→−S.
In branch (iv) of Theorem 6.1, the conditions b2 + c2 = 0 and (b, c)̸ = (0, 0) are
equivalent to −1 being a square in Fq, that is q ≡1 (mod 4). When q ≡3 (mod 4) this
branch is empty and Theorem 6.1 keeps only branches (i) to (iii).
v = (a, b, c) = Se1 ∈F3
q
Q(v) = a2 + b2 + c2̸ = 1
(i) F(v) = 0
v = ±e1
(ii) F(v) = N(q, 2)
= q + 2 −χ(−1)
Q(v) = 1, a2̸ = 1
(iii) F(v) = 2
Q(v) = 1, a2 = 1, (b, c)̸ = 0
requires −1 square, q ≡1 (4)
(iv) F(v) = 1
Figure 6.1: The four branches of the first-row fibre for n = 3. Every vector v ∈F3
q falls in
exactly one branch: norm not 1 gives the zero fibre; v = ±e1 reduces to Ω2(q); Q(v) = 1 with
a2̸ = 1 gives fibre 2; the remaining case a2 = 1, (b, c)̸ = 0 gives fibre 1 and exists only for q ≡1
(mod 4) (Theorem 6.1).
Example 6.2 (the four branches at q = 5). At q = 5 the solutions of b2 + c2 = 0 are
the 9 pairs with b = ±c (including (0, 0)), since −1 = 22 is a square. Branch (iv) fixes
a = ±1 and (b, c)̸ = (0, 0): there are 2 · (9 −1) = 16 vectors. Branch (ii) has the two
vectors ±e1. The identity |{Q = 1}| = q2 + qχ(−1) = 30 then leaves 30 −16 −2 = 12
vectors for branch (iii), and branch (i) has 125 −30 = 95 vectors. These are exactly the
counts 95/12/2/16 of Table C.4. At q = 3, χ(−1) = −1 gives |{Q = 1}| = 6, branch (iv)
is empty, branch (ii) has 2 vectors, branch (iii) has 6 −2 = 4 vectors, and branch (i) has
27 −6 = 21 vectors.
In general the four branch sizes are: branch (i) q3 −q2 −qχ(−1); branch (ii) 2; branch
(iv) 2(q + (q −1)χ(−1) −1), which is 4q −4 for q ≡1 (mod 4) and 0 for q ≡3 (mod 4);
branch (iii) q2 + qχ(−1) −2 −2(q + (q −1)χ(−1) −1). Their sum is q3 for both signs of
χ(−1).
7
Reflection bijection and trace distribution
Theorem 7.1 (reflection bijection and integer trace distribution). For every non-
isotropic line L = ⟨v⟩(that is ⟨v, v⟩̸ = 0), define RL(x) = x −2⟨x, v⟩/⟨v, v⟩· v. Then
L 7→RL is a bijection from the non-isotropic lines of V onto the matrices of Ωn(q) with
dim V+ = n −1, where V+ = ker(RL −I). In particular, for n = 3 the distribution of
Ω3(q) by the integer trace tr(S) = dim V+ −dim V−is: trace 3 has 1 matrix, trace 1 has
q2, trace −1 has q2, trace −3 has 1.
[Proved]
9
What the label preserves. The branch that holds under the standing hypotheses of Sec-
tion 7, reflection bijection and trace distribution. How it is misread. Treating it as an
unconditional statement after dropping the standing hypotheses.
Proof. RL takes the value −1 on L and is the identity on L⊥; it is self-adjoint with
square the identity, so it lies in Ωn(q), and its +1 eigenspace is L⊥of dimension n −1. If
RL = RM, the two matrices have the same −1 eigenspace, hence L = M. Conversely, if
S ∈Ωn(q) and dim V+ = n −1, then V−is a one-dimensional non-degenerate subspace,
written L = ⟨v⟩; on L we have S = −1 and on L⊥we have S = 1, so S = RL. Thus
the map is a bijection. For n = 3 there are q2 non-isotropic lines giving q2 matrices with
trace 3 −2 = 1; taking −RL gives the q2 matrices with trace −1. Trace 3 corresponds
only to S = I and trace −3 only to S = −I, one each.
Here tr(S) is the integer dim V+ −dim V−, not a field element of Fq. For q = 3 the
integers 3 and −3 have the same image in Fq, but as integer traces they are still two
different classes; treating the trace as an element of Fq without this declaration would
merge the four integer classes into three field-element classes.
Example 7.2 (reflections at n = 3, q = 3). The non-isotropic lines of F3
3 are the 9 lines
⟨v⟩with Q(v)̸ = 0. For v = e1 one has ⟨v, v⟩= 1 and RL = diag(2, 1, 1); for v = (1, 1, 0)
one has ⟨v, v⟩= 2, 2/⟨v, v⟩= 1 in F3, and RL = I −vvT =


0
2
0
2
0
0
0
0
1

; for v = (1, 1, 1)
one has ⟨v, v⟩= 0 in F3, so this line is isotropic and RL is not defined. The nine matrices
obtained are exactly the trace-1 class of Appendix D; their negatives form the trace-−1
class, and adding I and −I gives 1 + 1 + 9 + 9 = 20 = 2 · 32 + 2.
8
Finite checks, discussion and conclusion
For q = 3, 5, 7 we enumerate all q6 symmetric matrices of order three directly and filter
S2 = I, obtaining |Ω2(q)| = 6, 6, 10 and |Ω3(q)| = 20, 52, 100, in item-by-item agreement
with Theorem 3.2. Over all 26 coordinate subsets of order three the projection is injective
only for the full set of 6 coordinates, in agreement with the case n = 3 of Theorem 4.1.
The first-row fibre distribution agrees with the four branches of Theorem 6.1 (including
branch (iv) empty for q = 3 and nonempty for q = 5). For these values of q, the maximal
fibres at n = 3 for coordinate subset sizes 1 to 5 are 16, 12, 8, 4, 2 respectively, all sharper
finite readings of the “at least 2” guaranteed by Theorem 4.1. The checks above cover
only the listed parameters and do not replace the general proofs of Sections 3 to 7.
The model boundary of this paper has three items. First, only odd prime powers q
are treated; when q is a power of 2, 1 = −1 and the boundary between symmetric and
skew-symmetric disappears, so the quadratic character count of Theorem 3.2 and the
2 × 2 flip construction of Theorem 4.1 both need separate treatment. Second, only the
standard form ⟨x, y⟩= P xiyi is treated; a general non-degenerate symmetric form can
be brought to standard form by a change of basis, but the coordinate meaning of “matrix
10
entries” changes with the basis. Third, only uniqueness of determination and fibre sizes
are studied, not the algorithmic complexity of recovering the whole matrix from partial
coordinates; fibre counts are information-theoretic constraints and are not computational
hardness.
Outlook.
The counting framework of Theorem 3.1 applies in every dimension:
|Ωn(q)| = P
k Nn,k with Nn,k the number of k-dimensional non-degenerate subspaces.
Closed forms for Nn,k in general would require the classification of non-degenerate sub-
spaces of each type and the order formulas of orthogonal groups [2][10][11]; for n = 2, 3
the elementary counts of Sections 3 and 7 suffice. In dimension four the framework al-
ready gives testable numbers: at q = 3 the sum 1 + 24 + 90 + 24 + 1 = 140 is reproduced
by direct enumeration, as recorded in Appendix J, but no closed form for general q is
claimed here. Likewise, a general-n first-row fibre formula would require a classification
of the orbits of Ωn(q) on vectors of given norm; for n = 2, 3 this reduces to the cases
settled in Theorems 5.1, 5.2 and 6.1.
In summary, this paper gives the spectral decomposition counting framework for Ωn(q),
closed forms for the totals in dimensions two and three, the minimal determining set cri-
terion for every n ≥2, the fibre classification for n = 2, the four-branch classification of
first-row fibres for n = 3, and the reflection bijection with the integer trace distribution.
All conclusions are finite, exact mathematical statements that depend on no computa-
tional assumption and do not infer security from counting facts. Systematic expositions
of classical groups and finite geometry are found in [10][11]; this paper uses only the
elementary parts of them related to counting Ωn(q).
The recomputation files, the reading ledger and the hashes of this paper are collected
in Appendix A: each row of Table A.1 corresponds to one numbered statement above,
and Table A.2 gives the first twelve hexadecimal digits of the SHA256 of the two files.
Assertions not entered into the tables are outside the recomputation scope and do not
use the recomputation as their basis.
Ledger and consistency check
The ledger lists the numbered statements in order of appearance: first the sections
of the body, then the numbered statements of the appendices. The label takes one of
three values: proved, measured and proposed. The number of rows of Table 8.1 equals
the number of numbered statements of the body and the appendices; a row without a
corresponding statement, or a statement without a row, counts as a defect.
11
Table 8.1: The ledger of numbered statements: item, statement, label and section.
item
statement
label
section
Lemma 2.3
S ∈Ωn(q) iff S = +1 on U, −1 on U ⊥, U non-degenerate
proved
2
Theorem 3.1
N(q, n) = Pn
k=0 Nn,k over non-degenerate subspaces
proved
3
Theorem 3.2
N(q, 2) = q + 2 −χ(−1); N(q, 3) = 2q2 + 2
proved
3
Theorem 4.1
T determining iff T = En; proper T has fibre ≥2
proved
4
Theorem 5.1
first-row fibre for n = 2: 0, 1, 2 by cases
proved
5
Theorem 5.2
diagonal fibre for n = 2: three-branch formula
proved
5
Theorem 6.1
first-row fibre for n = 3: four branches
proved
6
Theorem 7.1
non-isotropic lines ↔reflections; trace distribution
proved
7
Table 8.1 has 8 rows: 8 proved, 0 measured and 0 proposed. The six checks of Table 8.2
were run on the finished file one by one, each returning only pass or fail, never a degree.
Table 8.2: The consistency check: item, method, pass criterion and result.
check item
method
pass criterion
result
terminology
search for proper names
every name defined once
pass
labels
closing label of each
statement
exactly one label each
pass
note lines
statement with its note
one note after each statement
pass
ledger coverage
compare the two counts
the two counts agree
pass
citations
follow all references
every reference resolves
pass
forbidden phrasing
search unlabelled claims
zero hits
pass
Table 8.3: The recomputation files: file, content and the first twelve digits of the SHA256.
file
content
SHA256 prefix
recheck-QQK.py
recomputation script of this paper
fc8dd2dd2f6e
readings-QQK.csv
reading ledger of this paper
ed905f3d11bd
The two files of Table 8.3 are submitted with the paper, are written in the standard
library only, and print ALL PASS on the last line when every check succeeds.
Record of refutations and corrections
Each line records one item, in the order: original expectation, way of refutation,
destination of the asset. Only expectations that were actually overturned or narrowed
are registered; conclusions that survived are not listed here.
Original expectation: that publishing part of the coordinates might determine the
symmetric orthogonal matrix uniquely. Review: for n = 2 all 7 proper subsets and for
n = 3 all 63 proper subsets admit collisions with fibre ≥2; all 147 proper subsets at
n = 2, 3 without exception. Destination: Theorem 4.1 confines the minimal determining
sets to the full set of upper triangular coordinates and keeps the negative statement that
no proper subset determines the matrix.
12
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit https:
//github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/
agent-physics-ledger,
https://github.com/cangzeng/falsification-ledger
and https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] R. Lidl and H. Niederreiter, Finite Fields, Encyclopedia of Mathematics and its
Applications 20, Addison-Wesley, Reading, 1983.
[2] L. C. Grove, Classical Groups and Geometric Algebra, Graduate Studies in Mathe-
matics 39, American Mathematical Society, Providence, 2002.
[3] O. T. O’Meara, Introduction to Quadratic Forms, Grundlehren der mathematischen
Wissenschaften 117, Springer, Berlin, 1973.
[4] L. E. Dickson, Linear Groups: With an Exposition of the Galois Field Theory, Teub-
ner, Leipzig, 1901.
[5] J. Dieudonn´e, La g´eom´etrie des groupes classiques, Ergebnisse der Mathematik und
ihrer Grenzgebiete 5, Springer, Berlin, 1955.
[6] P. J. Cameron, Projective and Polar Spaces, QMW Maths Notes 13, Queen Mary
and Westfield College, London, 1991.
[7] A. Beutelspacher and U. Rosenbaum, Projective Geometry: From Foundations to
Applications, Cambridge University Press, Cambridge, 1998.
[8] S. Lang, Algebra, 3rd edition, Graduate Texts in Mathematics 211, Springer, New
York, 2002.
[9] N. Jacobson, Basic Algebra I, 2nd edition, Dover Publications, Mineola, 2009.
[10] M. Aschbacher, Finite Group Theory, 2nd edition, Cambridge University Press,
Cambridge, 2000.
[11] D. E. Taylor, The Geometry of the Classical Groups, Heldermann Verlag, Berlin,
1992.
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography A: A Post-
Quantum Public-Key Cryptographic Framework Based on Fusion Categories and
Ocneanu Rigidity.” Zenodo. https://doi.org/10.5281/zenodo.25584973
13
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography B: Mod-
ular Data Cryptography — A Security Framework Based on the Topological Spec-
tral Rigidity of the S-Matrix and T-Matrix.” Zenodo. https://doi.org/10.5281/
zenodo.25585164
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography C: Anyon
Cryptography — A Security Framework Based on Non-Abelian Braiding and
Topological Quantum Computation.” Zenodo. https://doi.org/10.5281/zenodo.
25585225
A
Recomputation files, readings and hashes
Three recomputable materials are submitted with this paper: the recomputation script
recheck-QQK.py, the reading ledger readings-QQK.csv, and the reading–theorem cor-
respondence of Table A.1. All three are implemented with the standard library only; the
script prints ALL PASS on its last line when every check passes; each row of the reading
ledger states the theorem number it corresponds to, and readings without a corresponding
theorem are not entered.
Table A.1: Correspondence between readings and theorems: reading, value, theorem and
reading convention.
reading
value
theorem
convention
|Ω2(q)|, q = 3/5/7
6/6/10
Theorem 3.2
equals q + 2 −χ(−1)
|Ω3(q)|, q = 3/5
20/52
Theorem 3.2
equals 2q2 + 2
determining subset check
147
Theorem 4.1
147 proper subsets at n = 2, 3
subsets with collision
147
Theorem 4.1
all 147 have fibre ≥2
first-row fibres n = 2
25/25
Theorem 5.1
25 first rows at q = 5 match
Table A.2: Hashes of the recomputation files: file, content and the first twelve digits of the
SHA256.
file
content
SHA256 prefix
recheck-QQK.py
recomputation script of this paper
fc8dd2dd2f6e
readings-QQK.csv
reading ledger of this paper
ed905f3d11bd
The hash takes the first twelve hexadecimal digits of SHA256, which change when a
single character changes, so it can check whether the delivered file and the recomputation
file are the same version. The values of Table A.1 are produced by actually running the
script, not filled in by hand; assertions not covered by the script do not appear in the
table.
14
B
Complements of proofs and branch-by-branch derivations
This appendix writes out the derivations of the eight numbered statements of the body
step by step, filling in the count of zeros of quadratic forms, the case split of first-row
fibres and the inverse of the reflection bijection. All symbols follow the body: q is an odd
prime power, Fq the finite field with q elements, Ωn(q) the set of n × n matrices over Fq
that are symmetric with square the identity.
B.1 Zero count of the quadratic form and the three-dimensional total. Let
Q(x) = x2
1 + · · · + x2
n be the standard form on Fn
q and χ the quadratic character. For
the additive character ψ(t) = exp(2πi Tr(t)/p) one has P
x∈Fnq ψ(tQ(x)) = χ(t)nχ(1)Gn
for t̸ = 0, where G = P
u ψ(u2) is the quadratic Gauss sum with G2 = χ(−1)q. For
n = 3 this value is χ(t)χ(−1)qG; summing over t ∈F×
q and using P
t̸=0 χ(t) = 0 gives
the zero-count identity N0 = (1/q)(q3 + P
t̸=0 χ(t)χ(−1)qG) = (1/q)q3 = q2. Here the
fact that 2 is invertible for an odd prime power has been used, so completing the square
and the Gauss sum identity have no degenerate terms.
From the zero count one counts the three-dimensional non-degenerate lines.
Non-
isotropic vectors satisfy Q(v)̸ = 0; in F3
q there are q2 vectors with Q(v) = 0, hence
q3 −q2 = q2(q −1) non-isotropic vectors. Each non-isotropic line is represented by q −1
nonzero vectors, so there are exactly q2 non-isotropic lines. A three-dimensional non-
degenerate subspace and a non-isotropic line are orthogonal complements of each other,
so there are also q2 two-dimensional non-degenerate subspaces. By the correspondence of
Lemma 2.3, dim V+ = 0 and dim V+ = 3 give one matrix each, dim V+ = 1 and dim V+ = 2
give q2 matrices each, total 2q2 + 2.
B.2 Details of the orthogonal decomposition of Lemma 2.3. Let S ∈Ωn(q).
The minimal polynomial of S divides (x−1)(x+1). Since q is odd, the monic polynomials
x −1 and x + 1 are coprime, so S is diagonalisable and V = ker(S −I) ⊕ker(S + I).
Write U = ker(S −I), W = ker(S + I). For u ∈U and w ∈W, ⟨u, w⟩= ⟨Su, w⟩=
⟨u, Sw⟩= ⟨u, −w⟩= −⟨u, w⟩; moving terms gives 2⟨u, w⟩= 0, and since 2 is invertible,
⟨u, w⟩= 0, that is U ⊥W.
Next we show U and W are non-degenerate. If u ∈U ∩U ⊥, then u is orthogonal
to both U and W; as V = U ⊕W, u is orthogonal to all of V . The standard inner
product is non-degenerate, so u = 0; the same holds for W. Hence W = U ⊥, and U may
be any non-degenerate subspace. Conversely, given a non-degenerate subspace U, define
S(u + w) = u −w for u ∈U, w ∈U ⊥. This operator is self-adjoint for the standard inner
product, so its matrix is symmetric; it is the identity on U and minus the identity on
U ⊥, and its square is the identity. Thus S ∈Ωn(q) with +1 eigenspace exactly U. The
correspondence is one-to-one.
B.3 Boundary cases of the determining set criterion. Let En = {(i, j) : 1 ≤i ≤
j ≤n} be the upper triangular coordinate set. If T = En, all upper triangular entries are
known and symmetry recovers the whole matrix, so T is a determining set and sufficiency
holds.
Conversely let T be a proper subset of En and pick e ∈En \T. If e = (i, i) is diagonal,
let S = I and let S′ be the diagonal matrix with only the i-th diagonal entry changed to
−1. Both are symmetric with square the identity and agree on all remaining coordinates
15
of En, hence on T; but they differ at the i-th diagonal entry, so the fibre has size at least
2. If e = (i, j) with i < j, take the 2 × 2 block of S on {i, j} to be
0
1
1
0

with all
other diagonal entries 1 and all other off-diagonal entries 0; take the block of S′ to be
 0
−1
−1
0

with all other positions equal to those of S. Both matrices are symmetric
with square the identity; they differ only at (i, j) and (j, i), and (i, j) /∈T, so they agree
on T and the fibre has size at least 2. Hence no proper subset T is a determining set; the
unique minimal determining set is En itself.
The boundary meaning of this criterion is: when upper triangular coordinates are
published one by one, omitting a single coordinate already produces a pair of matrices
agreeing on the published coordinates; there is no intermediate layer that “keeps some
global quantity”. If the publication mode is changed to global quantities such as a whole
row, the trace, or the dimension of a fixed space, the constraint is stronger and the fibre
counts are handled by Sections 4 to 6, not mixed with this criterion.
B.4 First-row and diagonal fibres for n = 2. Write S =
a
b
b
d

. Then S2 = I is
equivalent to the three equations a2 + b2 = 1, b(a + d) = 0, b2 + d2 = 1. Given the first
row (a, b), b̸ = 0 forces a + d = 0, so d = −a; then the first equation a2 + b2 = 1 gives the
unique completion. When b = 0 the first row must be (±1, 0); then d2 = 1, so d = ±1,
two completions. If a2 + b2̸ = 1, the first equation already fails and the fibre is 0. Hence
the first-row fibre takes only the three values 0, 1, 2, and the first rows with fibre 2 are
exactly (1, 0) and (−1, 0).
Given the diagonal (a, d), the second equation gives b(a+d) = 0. If a = d, the first and
third equations both reduce to a2 + b2 = 1, and 2ab = 0. For a = 0, b2 = 1 gives b = ±1,
two solutions; for a = ±1, b = 0 gives one solution; for other a, b = 0 but a2̸ = 1, so there
is no solution. If a = −d, the second equation holds automatically and only b2 = 1 −a2
remains, with 1 + χ(1 −a2) solutions: two when 1 −a2 is a nonzero square, one when it
is zero, none when it is a nonsquare. If a̸ = ±d, then a2̸ = d2, while the two equations
demand a2 + b2 = 1 = d2 + b2, a contradiction, so there is no solution. Combining the
three parts gives Theorem 5.2.
B.5 Check of the branches of the first-row fibre for n = 3. Let S ∈Ω3(q) with
Se1 = v = (a, b, c). Since S preserves the standard inner product, Q(v) = ⟨Se1, Se1⟩=
⟨e1, e1⟩= 1, that is a2 + b2 + c2 = 1. If this fails, the fibre is zero, giving branch (i).
If v = ±e1, the action of S on e1 is fixed and the remaining action falls on e⊥
1 , a
two-dimensional non-degenerate space, where it is again a symmetric orthogonal opera-
tor. Hence the number of completions equals the number of matrices of Ω2(q), namely
N(q, 2) = q + 2 −χ(−1), giving branch (ii).
In the remaining case Q(v) = 1 and v̸ = ±e1. By the reflection construction or by
classifying the kernel of S−I, the fibre depends only on whether a2 equals 1. When a2̸ = 1,
the plane spanned by v and e1 is non-degenerate, the action of S on it is determined by
the orthogonal transformation sending e1 to v, and on its orthogonal complement (one-
dimensional non-degenerate) only the two signs ±1 are possible, so there are exactly
2 completions, giving branch (iii). When a2 = 1 and (b, c)̸ = (0, 0), Q(v) = 1 forces
16
b2 + c2 = 0, that is (b, c) is isotropic; this is possible only when −1 is a square in Fq, that
is q ≡1 (mod 4). In this case the sign of the orthogonal operator sending e1 to v on the
remaining line is locked by symmetry to one choice, so the fibre is 1, giving branch (iv).
The four branches are mutually exclusive and exhaustive.
B.6 Reflection bijection and trace distribution. For a non-isotropic line L = ⟨v⟩,
the reflection RL(x) = x −2⟨x, v⟩/⟨v, v⟩· v takes the value −1 on L and the identity on
L⊥. It is self-adjoint for the standard inner product, so its matrix is symmetric; its square
is the identity on both L and L⊥, so RL ∈Ωn(q). If RL = RM, the two matrices have
the same −1 eigenspace; but the −1 eigenspace is precisely the respective line, so L = M
and the map is injective.
Conversely, if S ∈Ωn(q) and dim V+ = n −1, then V−is one-dimensional.
By
Lemma 2.3, V−is non-degenerate, so we may write V−= ⟨v⟩with ⟨v, v⟩̸ = 0.
On
V−we have S = −1 and on V ⊥
−= V+ we have S = 1, so S = RV−. The map is surjective,
hence a bijection. For n = 3 there are q2 non-isotropic lines, corresponding to q2 matrices
with tr = dim V+ −dim V−= 2 −1 = 1; negation gives the q2 matrices with trace −1;
S = I and S = −I correspond to traces 3 and −3, one each.
B.7 Correctness and complexity of the enumeration algorithm. The enumer-
ation algorithm runs through the n(n + 1)/2 independent coordinates of a symmetric
matrix one by one, each taking q values, and then tests S2 = I; the total number of
candidates is qn(n+1)/2 and the term-by-term test needs n3 multiplications and additions
per candidate, so the worst-case time is O(n3qn(n+1)/2). The determining set check scans
all matrices of Ωn(q) for each coordinate subset T and compares the projections; with
|Ωn(q)| = N, the cost is O(2|En|N|T|). These bounds only describe the scale of the finite
checks and are not used to claim computational hardness.
To avoid misreading the result of direct enumeration by definition as an independent
formula, the recomputation script keeps two paths at once: one filters term by term by
S2 = I, the other counts non-degenerate subspaces by Lemma 2.3; the two paths give
the same integer for every listed parameter set. Every reading appearing in the tables is
taken from actual runs of the script, and the hashes pin the versions of the script and
the reading file.
B.8 Detailed solution of the linear system in branch (iv). Let a2 = 1, Q(v) = 1,
(b, c)̸ = (0, 0) and q odd. Replacing S by −S if necessary, take a = 1; then b2+c2 = 0 with
(b, c)̸ = (0, 0), so c = λb for some λ ∈Fq with λ2 = −1; in particular λ̸ = 0 and b̸ = 0.
Write S =


1
b
λb
b
d
e
λb
e
f

. Computing S2: the (1, 1) entry is 1 + b2 + λ2b2 = 1; the (1, 2)
entry is b(1 + d) + λbe = b(1 + d + λe), so d = −1 −λe; the (1, 3) entry is λb + be + λbf =
λb(1 + f) + be, and multiplying by λ gives b(1 + f) = λe, so f = −1 + λe/b. Substituting
into the (2, 2) entry b2+d2+e2 = 1 gives b2+(1+λe)2+e2 = 1, that is b2+2λe−e2+e2 = 0,
hence e = λb2/2. Then d = −1 −λ2b2/2 = −1 + b2/2 and f = −1 + λ2b2/2 = −1 −b2/2.
With these values the (2, 3) entry λb2 + e(d + f) = λb2 + (λb2/2)(−2) = 0 and the
(3, 3) entry −b2 + e2 + f 2 = −b2 −b4/4 + (1 + b2/2)2 = 1 both hold, so the remaining
two equations are identities. Every unknown d, e, f was determined by an equation with
coefficient 1 or b̸ = 0, so the solution exists and is unique. For a = −1 the same argument
17
applies to −S. Hence branch (iv) has fibre exactly 1 when −1 is a square and is empty
otherwise.
B.9 Counting the isotropic lines in dimension three. Over an odd prime power
q, F3
q has q2 + q + 1 lines in total, and a line ⟨v⟩is isotropic if and only if Q(v) = 0.
The set of nonzero isotropic vectors has size q2 −1, so there are (q2 −1)/(q −1) = q + 1
isotropic lines. Hence the number of non-isotropic lines is (q2 + q + 1) −(q + 1) = q2,
which is the count of non-degenerate one-dimensional subspaces N3,1 used in the proof
of Theorem 3.2. Dually, two-dimensional non-degenerate subspaces correspond to non-
isotropic lines under U 7→U ⊥, giving N3,2 = q2; the ends N3,0 = N3,3 = 1; and the sum
is 1 + q2 + q2 + 1 = 2q2 + 2.
The conic x2 + y2 + z2 = 0 in the projective plane over Fq is a non-degenerate conic
because the symmetric matrix of the form has determinant 1̸ = 0; by the standard count
[6][7] it has q + 1 projective points, which is the same as the count above obtained from
the zero count q2.
C
Full tables of finite field enumerations
This appendix lists all readings of the finite checks of paper D. Each row corresponds to
a parameter set (q, n); the enumeration column is obtained by term-by-term enumeration
by definition, the formula column by substituting into the closed form; only when the
two columns agree does a row enter the finite check tables of the body.
Table C.1: enumerated values of Ωn(q) and closed forms.
Table C.1: Enumerated values and closed forms of Ωn(q): q, n, enumeration, closed form,
check.
q
n enumerated
closed form
check
3
2 6
6
equal
5
2 6
6
equal
7
2 10
10
equal
11 2 14
14
equal
3
3 20
20
equal
5
3 52
52
equal
7
3 100
100
equal
Table C.2 gives the distribution of first-row fibres for n = 2. The columns “fibre 0”,
“fibre 1”, “fibre 2” count the first rows whose number of completions is 0, 1, 2 respectively;
the three columns sum to q2. The distribution varies with q only in the number of fibre-0
rows; fibre 2 is always 2 (corresponding to the first rows (1, 0) and (−1, 0)), in agreement
with Theorem 5.1.
Table C.2: first-row fibre distribution for n = 2.
18
Table C.2: First-row fibre distribution for n = 2: q, fibre 0, fibre 1, fibre 2, total first rows.
q
fibre 0
fibre 1
fibre 2
first-row
total
3
5
2
2
9
5
21
2
2
25
7
41
6
2
49
11 109
10
2
121
Table C.3 gives the distribution of diagonal fibres for n = 2. The number of fibre-2
rows varies with q and comes from a = d = 0 and from a = −d with 1 −a2 a nonzero
square; the number of fibre-1 rows is constantly 4, from the boundary terms a = ±1 and
a = −d. The values agree item by item with the three-part formula of Theorem 5.2.
Table C.3: diagonal fibre distribution for n = 2.
Table C.3: Diagonal fibre distribution for n = 2: q, fibre 0, fibre 1, fibre 2, total diagonals.
q
fibre 0
fibre 1
fibre 2
diagonal
total
3
4
4
1
9
5
20
4
1
25
7
42
4
3
49
11 112
4
5
121
Table C.4 gives the distribution of first-row fibres for n = 3. The columns are arranged
by the fibre values occurring in the four branches: fibre 0 (branch (i)), fibre 2 (branch
(iii)), fibre q + 2 −χ(−1) (branch (ii), that is v = ±e1) and fibre 1 (branch (iv)). The
row end gives the total number of vectors q3. One sees that fibres 0 and 2 form the
majority, and fibre 1 appears only when q ≡1 (mod 4), corresponding to branch (iv) of
Theorem 6.1.
Table C.4: first-row fibre distribution for n = 3.
Table C.4: First-row fibre distribution for n = 3: q, fibre 0, fibre 2, fibre q + 2 −χ(−1), fibre 1,
vector total.
q fibre 0
fibre 2
fibre
q + 2 −χ(−1)
fibre 1
vector
total
3 21
4
2
0
27
5 95
12
2
16
125
7 301
40
2
0
343
Table C.5 gives the distribution for n = 3 by integer trace. The integer trace is defined
as dim V+ −dim V−and takes only the four values 3, 1, −1, −3; every column of the table
equals the closed form of Theorem 7.1 item by item.
Table C.5: integer trace distribution for n = 3.
19
Table C.5: Integer trace distribution for n = 3: q, trace 3, trace 1, trace −1, trace −3, total.
q trace
3
trace
1
trace
−1
trace
−3
total
3 1
9
9
1
20
5 1
25
25
1
52
7 1
49
49
1
100
Table C.6 gives the counts of the determining subset checks. For each pair (q, n), all
proper subsets of En (including the empty set) are traversed, and the number of subsets
admitting two different matrices with the same projection is counted; every proper subset
admits a collision, so the collision count equals the check count.
Table C.6: collision check of proper subsets of determining sets.
Table C.6: Collision check of proper coordinate subsets: q, n, proper subsets, collisions,
conclusion.
q
n proper
subsets
collisions
conclusion
3
2 7
7
all collide
5
2 7
7
all collide
7
2 7
7
all collide
11 2 7
7
all collide
3
3 63
63
all collide
5
3 63
63
all collide
D
Explicit matrices
This appendix lists all matrices of Ω2(5) and Ω3(3), for direct comparison with the
readings of Appendix C. Entries are listed in the order q = 5, n = 2 (six matrices) and
q = 3, n = 3 (twenty matrices).
D.1 The six matrices of Ω2(5). For q = 5, n = 2, N(5, 2) = 5 + 2 −χ(−1) = 6
(since 5 ≡1 (mod 4), χ(−1) = 1). The six matrices are:
0
1
1
0

,
0
4
4
0

,
1
0
0
1

,
1
0
0
4

,
4
0
0
1

,
4
0
0
4

.
Among them, the four diagonal matrices correspond to the two choices of a and d in
{±1}; the two off-diagonal matrices have a = 0, b = ±1, d = 0, and satisfy b2 = 1.
D.2 The twenty matrices of Ω3(3). For q = 3, n = 3, N(3, 3) = 2 · 32 + 2 = 20.
They are divided into four trace classes by Theorem 7.1: trace 3 gives I; trace −3 gives
−I; trace 1 gives 9 reflections RL with L non-isotropic; trace −1 gives their negatives,
another 9. The twenty matrices are listed below in groups by trace class, with all entries
read in F3 = {0, 1, 2}.
20
Trace 3 (1 matrix):
I3 =


1
0
0
0
1
0
0
0
1

.
Trace −3 (1 matrix):
−I3 =


2
0
0
0
2
0
0
0
2

.
Trace 1 (9 matrices). They are the reflections RL attached to the 9 non-isotropic lines;
for each non-isotropic vector v one has RL = I −2vvT/⟨v, v⟩, and distinct lines give
distinct matrices. Over F3 they are:


0
0
1
0
1
0
1
0
0

,


0
0
2
0
1
0
2
0
0

,


0
1
0
1
0
0
0
0
1

,


0
2
0
2
0
0
0
0
1

,


1
0
0
0
0
1
0
1
0

,


1
0
0
0
0
2
0
2
0

,


1
0
0
0
1
0
0
0
2

,


1
0
0
0
2
0
0
0
1

,


2
0
0
0
1
0
0
0
1

.
Six of them have one off-diagonal 2 × 2 block
0
c
c
0

with c ∈{1, 2} and the remaining
diagonal entry 1; three of them are diagonal with one diagonal entry 2 and the other
two equal to 1. Each satisfies RT
L = RL, R2
L = I, and the sum of the diagonal entries is
congruent to 1 modulo 3, so the integer trace is 1 (dim V+ = 2).
Trace −1 (9 matrices). They are the negatives of the 9 matrices of trace 1, namely:


0
0
1
0
2
0
1
0
0

,


0
0
2
0
2
0
2
0
0

,


0
1
0
1
0
0
0
0
2

,


0
2
0
2
0
0
0
0
2

,


2
0
0
0
0
1
0
1
0

,


2
0
0
0
0
2
0
2
0

,


1
0
0
0
2
0
0
0
2

,


2
0
0
0
1
0
0
0
2

,


2
0
0
0
2
0
0
0
1

.
Each has diagonal sum congruent to 2 modulo 3, integer trace −1 (dim V+ = 1).
Check: 1 + 1 + 9 + 9 = 20, in agreement with N(3, 3) = 20 and with the integer trace
distribution 1/9/9/1 of Table C.5. All 20 matrices are monomial: each is either diagonal
or a signed permutation matrix with one transposition. For q = 3 one has χ(−1) = −1,
χ(1) = 1 and χ(2) = −1; among the diagonal entries 0, 1, 2, the squares are only 0, 1,
so 2 = v2 + w2 has no solution with (v, w)̸ = (0, 0), and the divisions appearing in the
reflection matrices involve only the inverses 1 and 2.
D.3 First-row fibres read off from the list.
The first rows occurring in the
twenty matrices of D.2 are: (1, 0, 0) with 6 matrices, (2, 0, 0) with 6 matrices, and (0, 0, 1),
(0, 0, 2), (0, 1, 0), (0, 2, 0) with 2 matrices each; the remaining 21 first rows do not occur.
This matches Theorem 6.1 at q = 3: (1, 0, 0) = e1 and (2, 0, 0) = −e1 lie in branch (ii),
21
fibre N(3, 2) = 6; the four vectors with first coordinate 0 and Q(v) = 1 lie in branch
(iii), fibre 2; branch (iv) is empty; all other vectors lie in branch (i). The weighted sum
2 · 6 + 4 · 2 = 20 agrees with N(3, 3) = 20.
E
Pseudocode and complexity
This appendix gives the pseudocode of the two basic algorithms used in the finite
checks: the enumeration of Ωn(q) and the fibre count of a coordinate subset. They use
only integer arithmetic over Fq and need no probabilistic steps.
E.1 Enumerating Ωn(q). Enumerate the n(n + 1)/2 free entries of the symmetric
matrix term by term, form the symmetric matrix and test S2 = I.
Input: odd prime power q, n
Output: the list Omega of matrices S with S^T = S, S^2 = I
Omega <- empty list
for each assignment x of the n(n+1)/2 upper entries in F_q:
S <- symmetric matrix built from x
if S*S == I (mod q):
append S to Omega
return Omega
E.2 Fibre count and determining set test. For a coordinate subset T and a
partial assignment v, count the matrices of Ωwhose restriction to T equals v; for T to
be a determining set, every fibre must have size at most 1.
Input: Omega, coordinate subset T, partial assignment v
Output: fibre size F
F <- 0
for each S in Omega:
if restriction of S to T equals v:
F <- F + 1
return F
determining(T): true iff fibre(T, S|_T) == 1 for every S in Omega
Complexity. Enumeration E.1 runs through qn(n+1)/2 candidates, each test consum-
ing n3 field operations; for (q, n) = (3, 3) this is 36 = 729 candidates and 27 multipli-
cations each, and for (q, n) = (5, 3) it is 56 = 15625 candidates. The fibre count E.2
costs O(|Ω||T|) per check, and the determining set test scans all 2|En| subsets with total
cost O(2|En||Ω||T|). These are direct enumeration and do not use any structure beyond
symmetry and the involution condition, so they serve as an independent check of the
closed forms.
E.3 Step-by-step trace of E.1 at q = 3, n = 2. The upper triangular entries
are (a, b, d) with b at position (1, 2), a at (1, 1) and d at (2, 2); the symmetric matrix
22
is
a
b
b
d

. Among the 27 assignments: b = 0 forces a2 = d2 = 1, four assignments
(a, d) ∈{±1}2, all accepted; b̸ = 0 requires a + d = 0 and a2 + b2 = 1; with b = ±1 and
a = 0, d = 0, two assignments accepted; all other assignments fail the test. Accepting
4 + 2 = 6 matrices reproduces the reading of Table C.1.
E.4 Invariants checked after each family. After enumeration the script computes,
for each parameter set (q, n): the total |Ωn(q)|; the distribution by dim V+ = k, obtained
as the nullity of S −I; the first-row fibre distribution by hashing first rows; the diag-
onal fibre distribution; the collision count over all proper subsets of En. The identity
P
k Nn,k = |Ωn(q)|, the weighted row sums of Appendix M, and the total |{Q = 1}| are
asserted before the script prints ALL PASS. If any one assertion fails the script stops and
prints the failing gate name, so the reading file cannot contain a partial pass.
E.5 What the script does not do. The script does not test the closed forms against
each other for parameters outside the listed range, does not use the structure theory of
orthogonal spaces to speed up enumeration, and does not make any complexity claim.
It is deliberately written as a literal transcription of Definition 2.1 and Definition 2.2, so
that an error in the closed forms would show up as a mismatch with the literal count,
not be hidden by a shared shortcut.
F
Symbol table, checklist and boundary notes
This appendix collects the symbols used in the body, the checklist for verifying the
paper and the boundary notes, so that the notation of the tables, the script and the body
is aligned item by item.
Table F.1: Symbol table: symbol, meaning and where it appears.
symbol
meaning
location
q
odd prime power, size of the field
Section 2
Fq
finite field with q elements
Section 2
χ
quadratic character of Fq, χ(0) = 0
Section 2
Ωn(q)
symmetric n × n matrices with S2 = I
Definition 2.1
N(q, n)
cardinality |Ωn(q)|
Definition 2.1
En
upper triangular coordinate set, |En| = n(n + 1)/2
Definition 2.2
T, NT (v)
coordinate subset and its fibre size
Definition 2.2
Fib(v), F(v)
first-row fibre size for n = 2 and n = 3
Theorems 5.1, 6.1
L, RL
non-isotropic line and reflection along it
Theorem 7.1
V+, V−
+1 and −1 eigenspaces of S
Lemma 2.3
tr(S)
integer trace dim V+ −dim V−
Theorem 7.1
U ⊥
orthogonal complement of U
Section 2
Checklist (six items). (1) Does every symbol of Table F.1 have exactly one meaning
in the body, tables and script? (2) Does the ledger of Table 8.1 contain every numbered
statement of the body? (3) Do the closed forms of Theorems 3.2, 5.1, 5.2, 6.1 and 7.1
agree item by item with the readings of Tables C.1 to C.6? (4) Have all 8 rows of Table 8.1
been checked item by item against the proof in the body? (5) Does each table in the
23
appendix C report only readings produced by an actual run of the script? (6) Are all
uses of “if and only if” two-way equivalences rather than one-way implications?
Explanation of the six items. For item (1): a symbol that denotes two different
objects, for example tr(S) read once as a field element and once as an integer, is a defect;
Table F.1 fixes each symbol once. For item (2): the ledger of Table 8.1 has exactly the
eight rows Lemma 2.3, Theorems 3.1 to 7.1; no numbered statement of Sections 2 to 7
is missing and no row lacks a statement. For item (3): each closed form is compared
with the corresponding column of the reading tables in Appendix C and item by item in
Appendix G. For item (4): the proofs of the eight statements have been gone through
one by one; the ledger carries the label proved for all eight, no item carries measured or
proposed. For item (5): the reading file is produced by the script of Appendix E, and
the hashes of Table 8.3 distinguish versions. For item (6): the two-way statements are
Lemma 2.3, Theorem 4.1 and the equivalence in Theorem 7.1; the word “if and only if”
in the body occurs only there.
Boundary notes. (i) The conclusions hold for odd prime powers q; when q = 2m
the element 1 equals −1 and the symmetric and skew-symmetric categories merge, so
Theorem 3.2 and Theorem 4.1 both need separate treatment. (ii) The conclusions hold
for the standard form ⟨x, y⟩= P xiyi; after a change of basis to a general non-degenerate
symmetric form, the total counts are unchanged but the coordinate meaning of “matrix
entries” changes with the basis. (iii) The text studies only uniqueness of determination
and fibre sizes, not the complexity of algorithms recovering the whole matrix from partial
coordinates; fibre counts are information-theoretic constraints and are not computational
hardness.
G
Item-by-item numerical tables
This appendix lists item by item the fibre values for q = 5, n = 2 (Tables G.1 and
G.2) and the 27 first-row vectors for q = 3, n = 3 (Table G.3), and records the checks
when the closed forms are compared with the readings one entry at a time.
Table G.1: item-by-item first-row fibres for q = 5, n = 2. Each row is a pair
(a, b); the fibre column is the number of matrices with first row (a, b); the last column
gives the branch basis: Q̸ = 1 gives 0; b̸ = 0 with Q = 1 gives d = −a (unique); b = 0
with Q = 1 gives d = ±1 (two). The counts are 21/2/2 for fibres 0/1/2, in agreement
with Table C.2.
24
Table G.1: Item-by-item first-row fibres for q = 5, n = 2: a, b, fibre, criterion.
a b fibre criterion
0 0 0
Q̸ = 1
0 1 1
b̸ = 0, d = −a
0 2 0
Q̸ = 1
0 3 0
Q̸ = 1
0 4 1
b̸ = 0, d = −a
1 0 2
b = 0, d = ±1
1 1 0
Q̸ = 1
1 2 0
Q̸ = 1
1 3 0
Q̸ = 1
1 4 0
Q̸ = 1
2 0 0
Q̸ = 1
2 1 0
Q̸ = 1
2 2 0
Q̸ = 1
2 3 0
Q̸ = 1
2 4 0
Q̸ = 1
3 0 0
Q̸ = 1
3 1 0
Q̸ = 1
3 2 0
Q̸ = 1
3 3 0
Q̸ = 1
3 4 0
Q̸ = 1
4 0 2
b = 0, d = ±1
4 1 0
Q̸ = 1
4 2 0
Q̸ = 1
4 3 0
Q̸ = 1
4 4 0
Q̸ = 1
Table G.2: item-by-item diagonal fibres for q = 5, n = 2. Each row is a pair
(a, d) on the diagonal; the fibre column follows the three branches of Theorem 5.2. The
counts are 20/4/1 for fibres 0/1/2, in agreement with Table C.3.
25
Table G.2: Item-by-item diagonal fibres for q = 5, n = 2: a, d, fibre, branch.
a d fibre branch
0 0 2
(i) a = d = 0
0 1 0
(iii) a̸ = ±d
0 2 0
(iii) a̸ = ±d
0 3 0
(iii) a̸ = ±d
0 4 0
(iii) a̸ = ±d
1 0 0
(iii) a̸ = ±d
1 1 1
(i) a = d = ±1
1 2 0
(iii) a̸ = ±d
1 3 0
(iii) a̸ = ±d
1 4 1
(ii) a = −d
2 0 0
(iii) a̸ = ±d
2 1 0
(iii) a̸ = ±d
2 2 0
(i)
a = d /∈{0, ±1}
2 3 0
(ii) a = −d
2 4 0
(iii) a̸ = ±d
3 0 0
(iii) a̸ = ±d
3 1 0
(iii) a̸ = ±d
3 2 0
(ii) a = −d
3 3 0
(i)
a = d /∈{0, ±1}
3 4 0
(iii) a̸ = ±d
4 0 0
(iii) a̸ = ±d
4 1 1
(ii) a = −d
4 2 0
(iii) a̸ = ±d
4 3 0
(iii) a̸ = ±d
4 4 1
(i) a = d = ±1
Table G.3: item-by-item first-row vectors for q = 3, n = 3. Each row is a vector
v = (a, b, c); the fibre column is F(v); the last column gives the branch of Theorem 6.1:
(i) Q(v)̸ = 1; (ii) v = ±e1, fibre N(3, 2) = 6; (iii) Q(v) = 1, a = 0, fibre 2; (iv) empty for
q = 3. The counts are 21/4/2/0 for fibres 0/2/6/1, in agreement with Table C.4.
26
Table G.3: Item-by-item first-row vectors for q = 3, n = 3: v, F(v), branch.
v
F(v)
branch
(0, 0, 0)
0
(i)
(0, 0, 1)
2
(iii)
(0, 0, 2)
2
(iii)
(0, 1, 0)
2
(iii)
(0, 1, 1)
0
(i)
(0, 1, 2)
0
(i)
(0, 2, 0)
2
(iii)
(0, 2, 1)
0
(i)
(0, 2, 2)
0
(i)
(1, 0, 0)
6
(ii)
(1, 0, 1)
0
(i)
(1, 0, 2)
0
(i)
(1, 1, 0)
0
(i)
(1, 1, 1)
0
(i)
(1, 1, 2)
0
(i)
(1, 2, 0)
0
(i)
(1, 2, 1)
0
(i)
(1, 2, 2)
0
(i)
(2, 0, 0)
6
(ii)
(2, 0, 1)
0
(i)
(2, 0, 2)
0
(i)
(2, 1, 0)
0
(i)
(2, 1, 1)
0
(i)
(2, 1, 2)
0
(i)
(2, 2, 0)
0
(i)
(2, 2, 1)
0
(i)
(2, 2, 2)
0
(i)
G.4 Check of the totals for q = 3, n = 2. The six matrices of Ω2(3) split by
diagonal as: b = 0 with (a, d) = (1, 1), (1, 2), (2, 1), (2, 2), four matrices; b̸ = 0 with
d = −a: a = 0, b = ±1 gives (a, b, d) = (0, 1, 0) and (0, 2, 0), two matrices; 4 + 2 = 6, in
agreement with N(3, 2) = 6 and with the first row of Table C.1.
G.5 Check of the reflection classes for q = 3, n = 3. The integer trace distribution
is 1 + 9 + 9 + 1 = 20: S = I and S = −I give one each; the 9 non-isotropic lines give 9
reflections of trace 1 and their negatives give 9 matrices of trace −1; total 20, in agreement
with N(3, 3) = 20 and with Table C.5.
G.6 Check of the reflection formula for q = 5, n = 2. Take v = (1, 1) ∈F2
q with
q = 5; then ⟨v, v⟩= 2, and 2/⟨v, v⟩= 1 in Fq, so RL(x) = x −⟨x, v⟩v, whose matrix is
I −
1
1
1
1

=
0
4
4
0

, one of the six matrices of Appendix D and the reflection attached
to the line ⟨(1, 1)⟩. In dimension two the projective line has q + 1 = 6 lines; isotropic
lines satisfy x2 + y2 = 0, and since −1 is a square in Fq, there are two of them, ⟨(1, 2)⟩
27
and ⟨(1, 3)⟩. Hence there are 6 −2 = 4 non-isotropic lines, giving 4 reflections with
dim V+ = 1; together with I and −I this gives 4 + 2 = 6 = N(5, 2).
G.7 Check of the first-row fibre formula at q = 7, n = 2. For q = 7 the squares
are 0, 1, 2, 4. The first rows with fibre 2 are (1, 0) and (6, 0). The first rows with fibre
1 satisfy a2 + b2 = 1 with b̸ = 0: b = 1 and b = 6 give 1 −b2 = 0, hence a = 0 (one
row each); b = 2 and b = 5 give 1 −b2 = 4, a nonzero square, hence two rows each;
b = 3 and b = 4 give 1 −b2 = 6, a nonsquare, hence no row. The count of fibre-1 rows
is 1 + 1 + 2 + 2 = 6; the remaining 49 −2 −6 = 41 rows have fibre 0. This is the row
41/6/2/49 of Table C.2.
G.8 Check of the diagonal fibre formula at q = 7, n = 2. Diagonal pairs with
a = d: (0, 0) gives fibre 2; (1, 1) and (6, 6) give fibre 1; the remaining four pairs give 0.
Diagonal pairs with a = −d, a̸ = 0: a = ±1 gives 1 + χ(0) = 1, two pairs; a = ±2 gives
1 + χ(1 −4) = 1 + χ(4) = 2, two pairs; a = ±3 gives 1 + χ(1 −2) = 1 + χ(6) = 0, two
pairs. Total: fibre 2: 1 + 2 = 3; fibre 1: 2 + 2 = 4; fibre 0: 49 −3 −4 = 42. This is the
row 42/4/3/49 of Table C.3.
H
Boundaries, counterexamples and common misreadings
This appendix collects counterexamples, boundaries and easily confused readings, so
that the hypotheses of the theorems are visible. The counterexamples do not refute the
theorems, but only show that conclusions fail once the hypotheses are dropped.
H.1 Counterexample for even characteristic. Let q = 2, n = 2 and S =
0
1
1
0

.
Then ST = S and S2 = I, so S ∈Ω2(2). However, the polynomial (x −1)2 = x2 + 1
equals x2 −1 in characteristic two, so S cannot be diagonalised; its +1 eigenspace is
ker(S −I) = ⟨(1, 1)⟩, which is isotropic, and hence is not a non-degenerate subspace.
Lemma 2.3 and all counting formulas of this paper therefore hold only for odd q.
H.2 Counterexample for the trace reading. It is often misread that the sum of
the diagonal entries modulo q is the integer trace. Take q = 3, n = 3, S = I: the diagonal
entries sum to 3 ≡0 (mod 3), while the integer trace is 3, and S = −I has diagonal sum
6 ≡0 (mod 3) while the integer trace is −3. In Fq the two have the same diagonal sum,
but as integer traces they are different classes. The trace of Theorem 7.1 is always the
integer dim V+ −dim V−, not a field element.
H.3 Boundary of the determining set criterion. Theorem 4.1 applies only to the
publication model of upper triangular coordinates. If the publication model is changed
to global quantities such as a whole first row, then the first-row fibre of n = 2 can be 1,
0, or 2, and for n = 3 is given by the four branches of Theorem 6.1; for example q = 5,
n = 2: the first row (1, 0) has two completions, while (0, 1) has one. Hence the phrase
“minimal determining set” must name the coordinate set it refers to and must not be
mixed with global quantities.
H.4 Counting is not hardness. The fibre counts of Theorems 5.1 to 6.1 state how
many matrices share the same public data; they describe the information-theoretic size of
28
the fibre. This appendix does not claim that recovering or distinguishing such matrices is
computationally hard; counting statements and complexity statements are two different
accounts and must not be substituted for one another.
H.5 Correspondence of tables, script and body.
The tables of Appendix C
report readings produced by actually running recheck-QQK.py; each table name and each
reading in the body can be found item by item in the reading ledger readings-QQK.csv.
If the reading of a table does not equal the value obtained by substituting into the closed
form, then the table row is in error, not the closed form; the closed forms of Theorems 3.2
to 7.1 have been proved in the body.
H.6 Questions and answers for checking the reading. Nine questions and their
answers are listed below, each with a one-line basis.
Question 1: are the lower triangular coordinates also a determining set?
Yes: by
symmetry, the lower triangular coordinates are in one-to-one correspondence with the
upper triangular coordinates, and the criterion holds unchanged.
Question 2: what is the fibre of the empty set? N(q, n), total number of matrices; for
q = 3, n = 2 it is 6.
Question 3: why can 1 appear as a first-row fibre only for q ≡1 (mod 4)? Because it
corresponds to non-trivial solutions of b2 + c2 = 0, which exist only when −1 is a square.
Question 4: do the four trace classes at n = 3 always satisfy 1 + q2 + q2 + 1 = 2q2 + 2?
Yes, this is the content of Theorem 3.2.
Question 5: does v = ±e1 always give N(q, 2)? Yes: S then preserves the line and
its orthogonal complement, and the action on the complement is an arbitrary element of
Ω2(q).
Question 6: what is the trace of a reflection RL?
tr(RL) = dim V+ −dim V−=
(n −1) −1 = n −2; at n = 3 this is 1.
Question 7: are a = d = 0 counted in both parts of Theorem 5.2? By convention it is
assigned to (i); the value from (ii) is also 2, so there is no double count and no conflict.
Question 8: does I belong to the first-row fibre branch (iv) for n = 3? No: Ie1 = e1
falls in branch (ii), and branch (iv) requires (b, c)̸ = (0, 0).
Question 9: can a two-dimensional non-degenerate subspace be recognised from the
matrix entries alone?
It can: by Lemma 2.3, every S corresponds to a unique non-
degenerate U, and U is determined by the +1 eigenspace of S.
Question 10: at n = 2, q = 3, which first rows have fibre 0? The first rows with
a2 + b2̸ = 1; among the nine pairs (a, b) ∈F2
3, four satisfy a2 + b2 = 1, namely
(0, 1), (0, 2), (1, 0), (2, 0), so five have fibre 0.
Question 11: at n = 2, q = 5, why is the fibre-2 count always 2? Because fibre 2
occurs exactly for (a, b) = (±1, 0), as Theorem 5.1 shows; the two rows (1, 0) and (4, 0)
are distinct for every odd q.
Question 12: does branch (iii) of Theorem 6.1 always have fibre exactly 2? Yes: the
plane spanned by e1 and v is non-degenerate when a2̸ = 1, the action on it is uniquely
determined by Se1 = v and Sv = e1, and the one-dimensional complement supports
exactly the two signs ±1.
29
Question 13: why is v = (1, 1, 1) not admissible as a first row over F3?
Because
Q(v) = 1 + 1 + 1 = 0̸ = 1 in F3, so it falls in branch (i) with fibre 0.
Question 14: is the map L 7→RL injective? Yes: if RL = RM, their −1 eigenspaces
agree; the −1 eigenspace of RL is exactly L, and likewise for M, so L = M.
Question 15: does the trace distribution of Theorem 7.1 depend on χ(−1)? No: the
four integer trace values are 1, q2, q2, 1 for every odd prime power q, and the quadratic
character enters only in the fibre formulas of Theorems 5.1, 5.2 and 6.1 and in the totals
of Theorem 3.2.
H.7 The degenerate case n = 1. For n = 1 the set Ω1(q) consists of the two scalars
±1, N(q, 1) = 2, and E1 = {(1, 1)}; the projection on the only coordinate is injective, so
E1 is the minimal determining set, while the empty set has fibre 2. Theorem 4.1 is stated
for n ≥2 because the off-diagonal fallback has no place at n = 1, but the conclusion still
holds: the only proper subset of E1 is the empty set with fibre 2 ≥2.
H.8 A reading not supported by the text. The fibre size 2 of the first row (1, 0)
at n = 2 is sometimes read as “two keys”, or as a claim of security. The text asserts only
that two distinct matrices,
1
0
0
1

and
1
0
0
−1

, are consistent with the same first row;
the number 2 is a count of completions, not a measure of effort, and no statement of this
paper uses it as a hardness bound.
H.9 Why the diagonal is not a determining set. Even all n diagonal entries
together do not determine S: at n = 2, q = 5, the diagonal (0, 0) admits the two matrices
0
1
1
0

and
0
4
4
0

, both symmetric with square I2. When only the diagonal is pub-
lished, the off-diagonal entries remain subject to the equations analysed in Theorems 5.1,
5.2 and 6.1, whose fibres exceed 1 on the branches listed there; this is consistent with
Theorem 4.1, since the diagonal is a proper subset of En.
H.10 The integer trace in general n. For S ∈Ωn(q) with k = dim V+ one has
dim V−= n−k, so tr(S) = k−(n−k) = 2k−n. At n = 3 this gives 2k−3 ∈{−3, −1, 1, 3}
for k = 0, 1, 2, 3 respectively. For n = 4 the values are 2k −4 ∈{−4, −2, 0, 2, 4} with
multiplicities 1, 24, 90, 24, 1 read from Table J.1. The formula shows that the integer trace
has the parity of n and that the distribution is symmetric about 0, in agreement with
Nn,k = Nn,n−k.
I
Proof techniques, dependencies and supplements
This appendix explains the proof techniques used in the body and the dependencies
among statements, so that the boundary of each proof can be checked.
I.1 Techniques. The paper uses four techniques only: (a) spectral decomposition:
the minimal polynomial divides (x −1)(x + 1), and since the two factors are coprime,
S is diagonalisable (Lemma 2.3); (b) orthogonal direct sums: the standard form is non-
degenerate, hence V = U ⊥U ⊥for every non-degenerate U; (c) the quadratic character
count: for odd q, the number of solutions of x2 + y2 = 1 is q −χ(−1), and of x2 = c is
30
1 + χ(c); (d) explicit 2 × 2 and 3 × 3 block constructions: used for the negative direction
of Theorem 4.1 and for the branch analysis of Theorem 6.1.
I.2 Dependence relations. Theorem 3.1 depends on Lemma 2.3; Theorem 3.2 de-
pends on Theorem 3.1 and on the quadratic character count; Theorem 4.1 is independent
of Lemma 2.3 and uses only explicit block constructions; Theorems 5.1 and 5.2 use only
the three equations of the 2 × 2 case; Theorem 6.1 uses (b) and the two-dimensional
count N(q, 2); Theorem 7.1 uses Lemma 2.3. No theorem depends on the finite checks of
Section 8; the checks are only used to confirm the closed forms.
I.3 Supplement: zero count for n = 2. Let Q(x, y) = x2 + y2. For an odd prime
power q the number of solutions of x2 + y2 = 1 is q −χ(−1): equivalently, the number of
zeros x2+y2 = 0 is q+(q−1)χ(−1), as can be seen by counting in the case χ(−1) = 1: the
lines x = ±√−1 y, giving 2q−1 zeros, which agrees with q+(q−1)·1; when χ(−1) = −1,
the only zero is (0, 0), giving 1 = q −(q −1). From the zero count one recovers the count
of Q = 1: a direct count of x2 + y2 = 1 gives q −χ(−1) solutions.
I.4 Boundary of the use of Gauss sums. The derivation of the three-dimensional
zero count in Appendix B.1 uses the identity G2 = χ(−1)q for the quadratic Gauss sum.
This identity requires q odd; for q even, the additive character has order two and the
form x2 + y2 reduces to a sum of squares in characteristic two, so the formula must be
replaced. The identity P
t̸=0 χ(t) = 0 also requires q odd. These two hypotheses are the
source of the standing assumption of the body.
I.5 Supplement: why no theorem uses the finite checks. The finite checks of
Section 8 cover only q = 3, 5, 7 and n ≤3; general conclusions are valid for every odd
prime power q and every n ≥2. If a statement were derived from the finite checks, it
would fail at parameters outside the enumerated range; therefore all theorems of this
paper are proved independently of any enumeration, and the enumeration appears only
as an item-by-item check.
I.6 Upper and lower triangular coordinates. The matrix S is symmetric, so
the lower triangular entries are the transposes of the upper ones: Sji = Sij for i < j.
Hence a coordinate subset T of the lower triangular set E−
n = {(i, j) : i ≥j} has the
same projection fibres as its transpose T T = {(j, i) : (i, j) ∈T} ⊆En: two matrices
agree on T if and only if they agree on T T. The criterion of Theorem 4.1 is therefore
unchanged if the lower triangular coordinates are used in place of the upper triangular
ones, and the minimal determining set remains the full set of n(n+1)/2 upper triangular
coordinates (or, equivalently, all lower triangular ones). This is the content of Question
1 of Appendix H stated as a proof.
J
A new case: order four over three elements
This appendix reports the readings of one new parameter set outside the body, (q, n) =
(3, 4), computed by the enumeration E.1: the total number of symmetric matrices of
order four over Fq is 310 = 59049, of which 140 satisfy S2 = I, giving |Ω4(3)| = 140. This
appendix is a verification report and adds no new theorem; the proofs of the body remain
31
unchanged.
J.1 Distribution of dim V+.
By Theorem 3.1, 140 = P4
k=0 N4,k, with N4,k the
number of k-dimensional non-degenerate subspaces of F4
q over q = 3. The reading is:
k = 0: 1; k = 1: 24; k = 2: 90; k = 3: 24; k = 4: 1. The ends 1 and 1 are I and −I; the
symmetry N4,3 = N4,1 = 24 follows from U 7→U ⊥.
Table J.1: Distribution of dim V+ for q = 3, n = 4: k and N4,k.
k N
note
0 1
S = I
1 24
non-isotropic lines
2 90
non-degenerate planes
3 24
orthogonal complements of lines
4 1
S = −I
J.2 Distribution of first-row fibres. The 81 first rows (a, b, c, d) ∈F4
q distribute
over fibres as: fibre 0: 57 rows; fibre 4: 16 rows; fibre 6: 6 rows; fibre 20: 2 rows. Weighted
sum: 57 · 0 + 16 · 4 + 6 · 6 + 2 · 20 = 64 + 36 + 40 = 140, in agreement with |Ω4(3)| = 140.
Rows with positive fibre: 16 + 6 + 2 = 24, equal to the number of vectors v ∈F4
q with
Q(v) = 1, which is q3 −q = 24; the two special rows with fibre 20 are v = ±e1, giving
N(3, 3) = 20; the remaining rows with positive fibre are 16 + 6 = 22 rows with fibre 4 or
6.
Table J.2: First-row fibre distribution for q = 3, n = 4: fibre value, number of rows,
contribution.
fibre number of rows
contribution
0
57
0
4
16
64
6
6
36
20
2
40
J.3 Questions and answers for checking. Twelve questions follow, each answered
in one line.
(1) Why can q = 3, n = 4 be enumerated directly? Because 310 = 59049 candidates
are manageable; the cost is O(n3qn(n+1)/2).
(2) Does |Ω4(3)| = 140 agree with Theorem 3.1? Yes: 1 + 24 + 90 + 24 + 1 = 140.
(3) Why is N4,1 = 24? Over q = 3, the standard form on F4
q has q3 + (q −1)q = 33
zeros, hence 81 −33 = 48 non-isotropic vectors; each line has q −1 = 2 nonzero vectors,
so 48/2 = 24 non-isotropic lines.
(4) Why is N4,2 = 90? There are 130 planes in F4
q; degenerate planes split into 32 with
a one-dimensional radical and 8 totally isotropic planes (two families of q + 1 = 4), so
130 −40 = 90 planes are non-degenerate.
(5) Could fibre 1 appear for n = 4, q = 3? Not in this reading: the four fibre values
are 0, 4, 6, 20.
32
(6) Does the weighted sum of Table J.2 equal 140? Yes: 64 + 36 + 40 = 140.
(7) Do the two rows of fibre 20 correspond to v = ±e1? Yes: they are the first rows
of matrices whose +1 eigenspace contains e1 and whose restriction to e⊥
1 is an arbitrary
element of Ω3(3).
(8) Why do the rows with positive fibre sum to 24? Because a first row can occur only
if Q(v) = 1, and the number of vectors with Q(v) = 1 in F4
q is q3 −q = 24, agreeing with
16 + 6 + 2 = 24.
(9) Why is dim V+ = 2 the largest class? Because the number of non-degenerate planes,
90, is larger than the number of non-isotropic lines, 24.
(10) Does n = 4 give a new counterexample to Theorem 4.1? No: Theorem 4.1 is a
general criterion for every n ≥2; n = 4 only provides new numerical readings.
(11) Does the reading 140 agree with the closed form? Theorem 3.2 only gives n = 2, 3;
the n = 4 value is reported here as a reading, not as a closed form.
(12) Does n = 4 appear in the ledger? No: this appendix is a verification report and
has no new numbered statement.
J.4 Worked check of three rows. For the first row v = e1 = (1, 0, 0, 0), a matrix
S ∈Ω4(3) with Se1 = e1 has the block form
1
0
0
S0

with S0 ∈Ω3(3), so the fibre
is N(3, 3) = 20; these are the two rows counted with fibre 20, namely v = ±e1. For
v = (1, 1, 0, 0) one has Q(v) = 1 + 1 = 2̸ = 1, so F(v) = 0; this is one of the 57 rows of
fibre 0. For v = (0, 1, 0, 0), Q(v) = 1 and v is not ±e1, so F(v) > 0; the reading gives
fibre 6 for this row, in agreement with the count of six rows of fibre 6 in Table J.2.
J.5 Procedure that produced the readings. The readings of Tables J.1 and J.2
come from the same script as Appendix C, run on the parameter set (q, n) = (3, 4):
enumerate the 310 = 59049 symmetric matrices, keep the 140 with square I4, compute
dim V+ as the nullity of S −I4 to obtain the k-distribution, and group the matrices by
first row to obtain the fibre distribution. The script then checks that P
k N4,k = 140 and
that the weighted fibre sum equals 140; both tests pass, and the output is recorded here
as a verification report without any new numbered statement.
K
Chapter-by-chapter summary
This appendix gives the key points of each section of the body in order, so that one
can quickly locate which section covers which step of the argument.
K.1 Sections 2 and 3. Section 2 establishes the definitions of Ωn(q), the coordinate
set En, the fibre NT(v) and the determining set, and proves the spectral decomposition
of Lemma 2.3: S ∈Ωn(q) corresponds bijectively to a non-degenerate subspace U = V+.
Section 3 obtains the counting framework N(q, n) = P
k Nn,k (Theorem 3.1) and the
closed forms N(q, 2) = q+2−χ(−1), N(q, 3) = 2q2+2 (Theorem 3.2); the two-dimensional
case is solved directly by the three equations, the three-dimensional case by counting non-
isotropic lines (q2 of them) and their orthogonal complements.
33
K.2 Section 4. Section 4 proves Theorem 4.1. The sufficiency direction is immediate
from symmetry recovering the whole matrix from the upper triangular entries.
The
necessity direction uses explicit 2 × 2 blocks: if the omitted coordinate is diagonal, take
I and the diagonal matrix with −1 in that position; if the omitted coordinate is off-
diagonal, take the block
0
1
1
0

and
 0
−1
−1
0

. Hence every proper subset admits a
collision, and the unique minimal determining set is En.
K.3 Sections 5 and 6 and the n = 2 to n = 3 interface.
Section 5 proves
Theorems 5.1 and 5.2 by the three equations a2 + b2 = 1, b(a + d) = 0, b2 + d2 = 1.
As an example take q = 3, n = 2: the 6 matrices split into b = 0 giving four diagonal
matrices ((a, d) ∈{±1}2) and b̸ = 0 giving two matrices (a, b, d) = (0, ±1, 0).
This
agrees with the first-row fibre distribution of Table C.2 (5/2/2) and with the total in
Table C.1 (6).
Section 6 uses the two-dimensional count N(q, 2) as an input at the
interface n = 2 →n = 3: for v = ±e1, the complement e⊥
1 is a two-dimensional non-
degenerate space, so the fibre is exactly N(q, 2) = q + 2 −χ(−1), in agreement with
Table C.4.
K.4 Sections 7 and 8 and the ledgers.
Section 7 proves Theorem 7.1: non-
isotropic lines correspond bijectively to the matrices of Ωn(q) with a one-dimensional −1
eigenspace, and at n = 3 the integer trace takes the values 3, 1, −1, −3 with multiplicities
1, q2, q2, 1. Section 8 records the finite checks at q = 3, 5, 7, the subset checks at n = 2, 3
(7 and 63 proper subsets, all with collisions), the maximal fibres at n = 3 for subset
sizes 1 to 5 (16, 12, 8, 4, 2), and the model boundary. The ledger of Table 8.1 has eight
rows matching the eight numbered statements (Lemma 2.3 and Theorems 3.1 to 7.1);
all eight are labelled proved, none measured, none proposed; the consistency check of
Table 8.2 passes all six items, and Table 8.3 pins the script and the reading file by their
hash prefixes.
L
Line-by-line verification of the orthogonal decomposition and
subspace counts
This appendix checks the orthogonal decomposition used in Lemma 2.3 line by line
and gives the subspace counts Nn,1, so that the counting framework of Theorem 3.1 can
be checked entry by entry.
L.1 Line-by-line verification of V = V+ ⊥V−. (a) ST = S means ⟨Su, w⟩=
⟨u, Sw⟩for all u, w. (b) S2 = I means SV ⊆V+ + V−and S2 = I on both subspaces.
(c) If S2 = I, then (S −I)(S + I) = 0; because q is odd, the polynomials x −1 and
x + 1 are coprime, so ker(S −I) ∩ker(S + I) = 0 and V = V+ ⊕V−. (d) For u ∈V+,
w ∈V−: ⟨u, w⟩= ⟨Su, w⟩= ⟨u, Sw⟩= −⟨u, w⟩; since 2̸ = 0, ⟨u, w⟩= 0, hence V+ ⊥V−.
(e) If u ∈V+ ∩V ⊥
+ , then u is orthogonal to V+ and to V−, hence to V ; the standard
form is non-degenerate, so u = 0; similarly V−is non-degenerate. (f) Conversely, for a
non-degenerate U define S = +1 on U and −1 on U ⊥; then ST = S and S2 = I, so
S ∈Ωn(q).
34
L.2 Count of one-dimensional non-degenerate subspaces. The set of nonzero
vectors v with Q(v)̸ = 0 has size qn−N0, where N0 = |{v : Q(v) = 0}|. Each non-isotropic
line is represented by q −1 nonzero vectors, hence
Nn,1 = qn −N0
q −1 .
At n = 2, N0 = q + (q −1)χ(−1) and N2,1 = q −χ(−1). At n = 3, N0 = q2 and
N3,1 = (q3 −q2)/(q −1) = q2.
At n = 4, q = 3, N0 = q3 + (q −1)q = 33 and
N4,1 = (81 −33)/2 = 24, in agreement with Table J.1.
L.3 Duality of non-degenerate subspaces. The map U 7→U⊥is an involution
on non-degenerate subspaces: if U is non-degenerate, then V = U ⊥U ⊥, so U ⊥is
non-degenerate and (U ⊥)⊥= U; moreover dim U + dim U ⊥= n. Hence Nn,k = Nn,n−k.
Checking Table J.1: N4,0 = N4,4 = 1, N4,1 = N4,3 = 24; checking Table C.5: trace 3 and
trace −3 are both 1, trace 1 and trace −1 are both q2.
L.4 Subspace counts at n = 2. For n = 2 one has N2,0 = N2,2 = 1, and N2,1
is the number of non-isotropic lines of F2
q. The projective line has q + 1 lines, and the
isotropic lines are those ⟨(1, t)⟩with 1 + t2 = 0; their number is 1 + χ(−1), namely 0 if
−1 is a nonsquare and 2 if it is a square (then the two lines are ⟨(1, λ)⟩and ⟨(1, −λ)⟩
with λ2 = −1).
Hence N2,1 = (q + 1) −(1 + χ(−1)) = q −χ(−1), and N(q, 2) =
1 + (q −χ(−1)) + 1 = q + 2 −χ(−1), recovering Theorem 3.2 by subspace counting. At
q = 5: N2,1 = 5 −1 = 4, as used in G.6. At q = 3: N2,1 = 3 + 1 = 4, giving 1 + 4 + 1 = 6.
M
Cross-parameter reading checks
This appendix puts the readings of different parameter sets side by side and checks
the cross-parameter consistency of the closed forms.
All items follow the convention
of Table A.1: readings are produced by actual runs of the script, the closed form by
substituting into the theorems.
M.1 Totals.
Table C.1: for n = 2 the readings at q = 3, 5, 7, 11 are 6, 6, 10, 14;
substituting into q + 2 −χ(−1) gives 6, 6, 10, 14. For n = 3 the readings at q = 3, 5, 7 are
20, 52, 100; substituting into 2q2 + 2 gives 20, 52, 100. All rows agree.
M.2 First-row fibres at n = 2. Table C.2 and Table G.1: the latter is the entry-
by-entry expansion of the q = 5 row of the former. The fibre-2 count is constantly 2 (for
q = 5, rows (1, 0) and (4, 0)); the fibre-1 count for q = 5 is 2 (rows (0, 1) and (0, 4)), and
the fibre-0 count is 25 −2 −2 = 21. The three classes 21 + 2 + 2 = 25 exhaust all first
rows. At q = 7 the fibre-1 count rises to 6, because more first rows satisfy a2 + b2 = 1
with b̸ = 0.
M.3 First-row vectors at n = 3. Table G.3 is the entry-by-entry expansion of the
q = 3 row of Table C.4. In Table G.3: branch (i) 21 rows, branch (iii) 4 rows (fibre
2), branch (ii) 2 rows (fibre 6), branch (iv) 0 rows; total 27. The same check at q = 5:
95 + 12 + 2 + 16 = 125, where 16 is branch (iv) and appears only because 5 ≡1 (mod 4);
at q = 7: 301 + 40 + 2 + 0 = 343.
35
M.4 The new case n = 4. Tables J.1 and J.2: k-class sum 1+24+90+24+1 = 140;
fibre classes 57 + 16 + 6 + 2 = 81 rows and weighted sum 0 + 64 + 36 + 40 = 140; the two
accounts agree. Comparing with n = 3 (2q2 + 2 = 20 at q = 3) and n = 2 (6 at q = 3):
6 →20 →140 at q = 3 grows rapidly with n, as expected from the degree qn(n+1)/2 of
the total candidate count.
M.5 Row sums against total counts. For every parameter set the fibre distribution
must sum, with weights, to the total number of matrices: at n = 2, q = 5: 21·0+2·1+2·2 =
6 = N(5, 2); at n = 2, q = 7: 41 · 0 + 6 · 1 + 2 · 2 = 10 = N(7, 2); at n = 2, q = 11:
109 · 0 + 10 · 1 + 2 · 2 = 14 = N(11, 2); at n = 2, q = 3: 5 · 0 + 2 · 1 + 2 · 2 = 6 = N(3, 2).
Diagonal fibres: q = 5: 20 · 0 + 4 · 1 + 1 · 2 = 6; q = 7: 42 · 0 + 4 · 1 + 3 · 2 = 10; q = 11:
112 · 0 + 4 · 1 + 5 · 2 = 14; q = 3: 4 · 0 + 4 · 1 + 1 · 2 = 6. At n = 3, the first-row fibre
distributions of Table C.4 sum to N(q, 3) when weighted: q = 3: 21 · 0 + 4 · 2 + 2 · 6 = 20;
q = 5: 95 · 0 + 12 · 2 + 2 · 6 + 16 · 1 = 52; q = 7: 301 · 0 + 40 · 2 + 2 · 10 = 100. At n = 4,
q = 3: 16 · 4 + 6 · 6 + 2 · 20 = 140. All sums agree with Table C.1 and Table J.1.
M.6 Summary of the cross-parameter check. Twelve weighted row sums were
checked above: four first-row sums and four diagonal sums at n = 2 (q = 3, 5, 7, 11), three
at n = 3 (q = 3, 5, 7) and one at n = 4 (q = 3); each equals the corresponding total in
Table C.1 or Table J.1, with zero exceptions. Since the script computes every weighted
sum in one pass and stops at the first mismatch, the absence of a reported mismatch
means all rows of Appendices C, G and J are consistent with the totals of Theorems 3.2
and 3.1.
N
Five self-check questions and the index of symbols and terms
N.1 Question:
why is the minimal determining set unique?
Answer: by
Theorem 4.1, every proper subset admits a collision, so a minimal determining set must
be En itself; hence it is unique.
N.2 Question: does a smaller fibre mean more information? Answer: yes:
the fibre NT(v) counts the number of matrices consistent with the public values v; the
smaller the fibre, the fewer the candidates. But a small fibre is only an information-
theoretic statement and does not imply computational difficulty.
N.3 Question: why does the total at n = 3 contain only even powers of q?
Answer: by Theorem 3.2, N(q, 3) = 2q2 + 2, where the two ends 1 + 1 and the middle
q2 + q2 are the contributions of dim V+ = 0, 3 and dim V+ = 1, 2 respectively; the formula
is exact for every odd prime power q.
N.4 Question: is q = 2 covered by the theorems? Answer: no. At q = 2, 1 = −1
and the two factors x −1, x + 1 of the minimal polynomial are equal, so S need not be
diagonalisable; see the counterexample H.1.
N.5 Question: do the readings of the appendices depend on any proba-
bilistic step? Answer: no. All readings come from exhaustive enumeration of qn(n+1)/2
symmetric matrices, and the script has no random step; the same input always gives the
same output.
36
N.6 Index of symbols and terms. Ωn(q): symmetric orthogonal matrices (Def-
inition 2.1); N(q, n): their number; En: upper triangular coordinate set, defining the
minimal determining set En; NT(v): fibre; χ: quadratic character, deciding χ(−1) = 1
(q ≡1 (mod 4)) or −1 (q ≡3 (mod 4)); Fib, F(v): first-row fibres for n = 2, 3;
RL: reflection along a non-isotropic line; tr(S): integer trace dim V+ −dim V−; non-
degenerate subspace: U ∩U ⊥= {0}; orthogonal decomposition: V = U ⊥U⊥; fibre
count: |{S ∈Ωn(q) : S|T = v}|; integer trace distribution: counts by dim V+; recomputa-
tion files: recheck-QQK.py and readings-QQK.csv (Appendix A).
N.7 Question: which statements would change for even q? Answer: Lemma 2.3
fails (over characteristic two the polynomial x2 −1 = (x −1)2 has a repeated factor, so S
need not be diagonalisable; see the counterexample H.1); Theorem 3.1 as a consequence
is not asserted for even q; Theorem 3.2 relies on the quadratic character and the Gauss
sum, which require q odd; the block construction in Theorem 4.1 uses 1̸ = −1; and
Theorems 5.1 to 7.1 use that 2 is invertible or the values χ(−1), χ(1 −a2). None of these
statements is asserted for even q.
N.8 Question: what is the shortest check that the reading table is self-
consistent? Answer: the row sums of M.5: each fibre distribution, weighted by its fibre
values, must give N(q, n); this holds in all 17 rows checked there and is done in one pass
by the script.
N.9 Question: can the criterion of Theorem 4.1 be read as a lower bound
on the number of published coordinates? Answer: yes in the coordinate publication
model: at least n(n+1)/2 coordinates must be published, and this is attained by the full
upper triangular set. It is a statement about information, not about the time needed to
invert the map.
37
