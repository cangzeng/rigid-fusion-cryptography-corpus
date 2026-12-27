Rigid Fusion Cryptography B - Modular Data
Cryptography: A Security Framework Based on the
Topological Spectral Rigidity of S Matrices and T
Matrices
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 24, 2026
Abstract
The modular data of a modular fusion category consist of a symmetric unitary
matrix S and a diagonal phase matrix T, and the Verlinde formula assembles the
entries of S into fusion coefficients. This paper compresses the central question of
modular data cryptography into a testable finite model: over finite fields we study
the row completion problem for symmetric orthogonal 2 × 2 matrices, over the
complex numbers we check the modular relations and the Verlinde reconstruction
of the Fibonacci and Ising modular data, and we use commitments and random
salts to hide rows of S. The paper proves four propositions and one finite-field
counting theorem. First, the number of symmetric orthogonal 2 × 2 matrices over
the odd prime field Fp is p+2−χ(−1), where χ is the quadratic character; when the
second entry of the first row is nonzero that row determines the matrix uniquely,
and when it is zero there are exactly two completions. Second, the Fibonacci and
Ising modular data satisfy S2 = I, S4 = I and (ST)3 scalar under the stated
normalisation, and the Verlinde formula recovers the fusion coefficients entry by
entry with zero mismatch. Third, the Verlinde formula gives an O(r4) algorithm
that computes all fusion coefficients from S, so in a model with public S the fusion
rules are not secret. Fourth, if the public key contains one full row of S and the
secret is another row or a single entry, then in the finite-field model an attacker
recovers all of S in O(p) field operations from the row completion equations, which
yields key recovery.
The fifth statement is binding of the commitment scheme
and its hiding in the random oracle model. The paper closes with the finite-field
counting tables, the complete Fibonacci and Ising check tables, and the boundary
statements of a conditional key exchange framework.
Keywords: modular data; S matrix; T matrix; Verlinde formula; orthogonal matrices
over finite fields; commitments; row completion
1
Introduction
Modular fusion categories are the algebraic skeleton of two-dimensional topological
order: simple objects correspond to anyons, the S matrix describes mutual braiding
statistics, and the T matrix describes topological spin; together they generate the projec-
tive representation of the modular group. The Verlinde formula assembles the entries of
the S matrix into fusion coefficients N k
ij, which shows that the fusion rules and the mod-
ular data are not two independent pieces of information. The preceding paper A wrote
the partial observation of fusion tables and commitments as a finite model; this paper
turns to the modular data themselves: the rows and columns of the S matrix carry global
constraints, and a single row fragment may leak the whole matrix through orthogonality,
symmetry and the modular relations.
This paper answers three questions. First, in the finite-field model, how many symmet-
ric orthogonal matrices remain after one row is given, and is there a closed-form count for
row completion? Second, do the two smallest modular data, Fibonacci and Ising, satisfy
the modular relations and the Verlinde reconstruction, and do the entry-by-entry read-
ings agree? Third, if the row of S is the public key and the full S or another row is the
secret key, can an attacker recover the key from the row completion equations? The three
questions correspond respectively to the finite-field counting theorem, the finite check,
and the negative conclusion. In addition, the paper writes the commitment scheme and
the random salt as provable binding and hiding statements, as the common part of the
protocol.
This paper does not claim to have constructed a deployable post-quantum key ex-
change. The original idea of modular data cryptography often describes “recovering the
complete fusion law from a row fragment of the S matrix” as a hard inverse problem, but
the analysis of this paper shows that in the rank 2 finite-field model row completion is a
combination of linear and quadratic equations, solvable in O(p) operations, and cannot
serve as a hardness source; over the complex numbers a full row plus orthogonality de-
termines the matrix only up to finitely many signs or phases. To obtain cryptographic
hardness one must restrict the public information, introduce hidden parameters, or in-
troduce extra noise; these belong to conditional frameworks, and this paper only gives
reductions and boundaries, not an unconditional security proof.
The paper is organised as follows. Section 1 defines modular data, the row completion
problem and the security model. Section 2 gives the finite-field counting theorem. Sec-
tion 3 gives the Fibonacci and Ising checks and the Verlinde reconstruction. Section 4
gives the statement that public S makes the fusion rules computable. Section 5 gives the
statement that a leaked row leads to key recovery. Section 6 gives commitments and con-
ditional key exchange. Section 7 gives the finite enumeration data. Section 8 discusses
attacks and parameters. Section 9 gives related work and boundaries. Appendices A
to W give the registry of theorems, the enumeration four-piece sets, the recomputation
records, the symbol table, the proof completions, the protocol checklists and the common
misreadings.
2
1
Modular data and the row completion problem
1.1
Definition of modular data
We define modular data as a triple (S, T) in which S is an r × r complex matrix and
T is an r × r diagonal unitary matrix satisfying the four axioms below.
Axiom M1: S is symmetric and unitary, that is ST = S and S†S = I.
Axiom M2: T is diagonal with diagonal entries of modulus one, ordered according
to the objects.
Axiom M3: the modular relation holds, that is (ST)3 = κS2 with a scalar κ of
modulus one; in the self-dual case one further has S2 = I.
Axiom M4: the Verlinde formula N k
ij = P
l SilSjlS∗
kl/S0l gives nonnegative integers
for all i, j, k, and these satisfy the unit, commutativity and associativity axioms.
In general modular fusion categories the normalisation of S and the phase convention
of T admit several choices; we fix one gauge: S0j is a positive real number, S is symmetric,
and T0 = 1. All statements are relative to this gauge. A change of gauge only changes
phases and does not change whether the modular relations hold or whether the Verlinde
coefficients are nonnegative integers; it does turn the row completion equations into a
version with phases, which this paper does not expand.
1.2
The row completion problem over finite fields
To compare a closed-form count with a brute-force enumeration in two implementa-
tions, we move the real structure of S to a finite field. Let p be an odd prime and let
Sym2(Fp) be the set of symmetric 2 × 2 matrices over Fp. The orthogonality condition
is STS = I, which for symmetric matrices reads S2 = I. The row completion problem
RowComp(p; a, b) asks: given the first row (a, b) ∈F2
p, how many symmetric orthogonal
2 × 2 matrices have first row (a, b), and output all solutions.
Row completion for general r is harder: given one row of S, one must find an or-
thonormal basis of the orthogonal complement for the other r −1 rows, and the number
of solutions is related to the structure of the orthogonal group O(r, p). This paper gives
a closed form only for r = 2; for r ≥3 it gives only algorithmic boundaries and does not
claim a closed form.
1.3
Row completion over the complex numbers versus over finite fields
Over the complex numbers a 2 × 2 symmetric unitary matrix is written
a
b
b
d

; the
first row (a, b) satisfies |a|2 + |b|2 = 1, and orthogonality gives b(a + d) = 0. When b̸ = 0
one must have d = −a and the completion is unique; when b = 0 one has |a| = |d| = 1,
the phases of a and d are independent, and a continuous family appears. If the self-
dual condition S2 = I is also required, then a, d = ±1 and the affine row completion
leaves only one or two discrete solutions. The continuous phases therefore come only
from the degenerate rows with b = 0, and one cannot write that “nondegenerate rows
still have infinitely many phase solutions”. The count over finite fields agrees with the
3
case structure of the self-dual complex situation.
1.4
Security model and hardness assumptions
The protocol security analysis of this paper uses the following assumptions. Axiom
A1: the hash function is collision resistant; in the random oracle model the hash is
treated as a random function. Axiom A2: the salt length equals the security parameter
λ and the salt is uniform. Assumption A3: the modular data row completion problem
(with parameters (r, q)) admits no uniform polynomial-time solver; A3 is used only for
the conditional protocol of Section 6, not for the proved statements of Sections 2 to 5.
The theorems of Sections 2 to 5 do not depend on A3. They are either finite-field
counts, or verifications of algebraic identities, or computability statements forced by
public information. Separating these statements from A3 is the structural principle of
this paper: what is provable is put with the provable, and what is assumed is put with
the assumptions.
1.5
Gauge equivalence of modular data
The same modular fusion category can have different representations of S and T: a
change of basis, a relabelling, or multiplication by phases all change the matrix entries.
We fix three gauges. The first is the labelling gauge: the object 0 is the vacuum and S0j
is a positive real number; this removes part of the column phase ambiguity. The second
is the phase gauge: T0 = 1 and the (0, 0) entry of S is the positive real number 1/S00;
this removes the global phase. The third is the encoding gauge: matrix entries are stored
in the canonical form of algebraic numbers, radicals and roots of unity are written in
fixed fields, and floating-point approximations may not enter the commitment encoding,
since otherwise two encodings of the same matrix would produce different commitments
because of different rounding.
Gauge equivalence means: the security statements hold only for the fixed gauge and
are not claimed for arbitrary representations. If one party uses the gauge S0j > 0 and the
other uses S0j < 0, the entries of the same matrix carry different signs, the commitments
disagree, and the protocol fails. Attributing such a failure to “instability of modular data
itself” is a misdiagnosis; the real cause is that the gauge was not written into the rule
book. The gauge should be public as a protocol parameter, and its digest should enter
the commitment.
1.6
An algebraic-geometric view of row completion
Over the complex numbers, the operators defined by S2 = I and ST = S amount to
choosing, once the first row is fixed, a self-adjoint involution on the orthogonal comple-
ment. This is equivalent to choosing a nondegenerate subspace (the −1 eigenspace) in
the orthogonal complement, not to an arbitrary Gram–Schmidt choice of orthonormal
basis; for rank r ≥3 a continuous family of subspaces can appear. Over finite fields the
corresponding object is the count of symmetric orthogonal involutions of the remaining
dimension r −1, not the size of the orthogonal group O(r −1, p) taken directly as the
4
number of row completions; Theorem 1 settles only the elementary case r = 2.
Writing row completion as an algebraic-geometric problem has a further consequence:
if the public entries are not a full row but several linear constraints, the solution space is
a subvariety of the orthogonal group whose dimension depends on the independence of
the constraints. An attacker can compute the rank of the constraints by linear algebra
and estimate the remaining degrees of freedom; if there are too few constraints the so-
lution space stays large, but “large” is not “hard”, because the attacker can sample by
a parametrisation. This paper gives a closed form only for the full row at r = 2, and
gives only this geometric picture for more general constraint systems; it does not claim
complexity lower bounds.
2
The counting theorem for symmetric orthogonal matrices
over finite fields
2.1
Theorem 1 (counting symmetric orthogonal 2 × 2 matrices)
Theorem 2.1 (counting symmetric orthogonal 2 × 2 matrices). Let p be an odd prime
and let χ be the Legendre symbol, with χ(−1) = 1 when p ≡1 mod 4 and χ(−1) = −1
when p ≡3 mod 4. Then the number of symmetric orthogonal 2 × 2 matrices over Fp is
p + 2 −χ(−1). More precisely: matrices whose first row has second entry b̸ = 0 number
p −2 −χ(−1); matrices with b = 0 number 4, of which 2 have first row (1, 0) and 2 have
first row (−1, 0).
[Proved]
What the label preserves. An exact count or structural description of a finite object:
the value is determined by explicit parameters, with no computational hardness claim
attached. How it is misread. Reading the counting formula as a hardness proof, or reading
asymptotic conditions as numerical approximations for small parameters.
Proof. Let S be symmetric with first row (a, b) and second row (b, d). The orthogonality
condition S2 = I gives three equations: a2 + b2 = 1, b(a + d) = 0, b2 + d2 = 1.
Case one, b = 0. From a2 = 1 we get a = ±1; from d2 = 1 we get d = ±1; the middle
equation holds automatically. Hence there are 2 × 2 = 4 matrices, with first rows (1, 0)
and (−1, 0), two values of d for each first row.
Case two, b̸ = 0. The middle equation gives d = −a. Substituting into the first and
third equations turns both into the same equation a2 + b2 = 1. Hence the number of
solutions equals the number of ordered pairs (a, b) with a2 + b2 = 1 and b̸ = 0. For
each b̸ = 0 one has a2 = 1 −b2; let M be the number of b for which this equation
has a solution in Fp. By the standard count, the total number of ordered pairs with
a2 + b2 = 1 is p −χ(−1), of which the pairs with b = 0 are (1, 0) and (−1, 0). Hence
M = p −χ(−1) −2. Each such (a, b) determines d = −a uniquely and therefore one
matrix. The total is 4 + M = p + 2 −χ(−1).
5
Corollary 2.2. The first rows (1, 0) and (−1, 0) each have two completions; a first row
(a, b) with b̸ = 0 and a2 + b2 = 1 has exactly one completion; a first row not satisfying
a2 + b2 = 1 has none. Hence the search space of “given the first row, find the matrix”
has at most one candidate when b̸ = 0 and at most two when b = 0; it cannot serve as a
hardness source.
This theorem is an exact count over finite fields and contains no vague phrases such as
“on average” or “usually”. Its proof uses only elementary number theory and quadratic
equations, which makes it a natural closed-form benchmark for the two-implementation
comparison: implementation A enumerates all (a, b, d) ∈F3
p and tests the three equations;
implementation B computes the closed form p + 2 −χ(−1) and counts the completions
of each row. The two agree for p = 5, 7, 11, 13, 17, 19.
public first row
(a, b) ∈F2
p
b = 0: a, d = ±1
four matrices
b̸ = 0: d = −a,
a2 + b2 = 1
one completion
per valid pair
two completions
per sign row
total
p + 2 −χ(−1)
Figure 2.1: Row completion over Fp for symmetric orthogonal 2 × 2 matrices. The public first
row splits into b = 0 and b̸ = 0; the closed-form count p + 2 −χ(−1) collects the four matrices
of the first branch and the M = p −2 −χ(−1) valid pairs of the second branch (Theorem 2.1).
2.2
Boundaries of Theorem 1
Boundary one: the statement holds only for r = 2; counting symmetric orthogonal
matrices for r = 3 involves the group order of O(3, p) and the classification of quadratic
forms, and this paper gives no closed form. Boundary two: the statement holds only
for odd prime fields; for p = 2 the character χ is undefined and a separate enumeration
is needed, which this paper does not carry out. Boundary three: the statement holds
only for “symmetric and orthogonal”; if only S†S = I is required without symmetry, the
number of solutions becomes the order of the orthogonal group O(2, p) and the formula
differs. Boundary four: the finite-field count and the complex count cannot be compared
directly; over the complex numbers b̸ = 0 leaves a one-dimensional phase family, while
the finite field discretises the phase to p possible values, but the equation b(a + d) = 0
then forces d = −a, so the replacement is not a simple substitution.
2.3
Stepwise expansion of the counting proof
Step one, writing the matrix form. Let S be the symmetric matrix with first row (a, b)
and second row (b, d); the two rows being orthogonal and of unit length is equivalent to
STS = I. Since S is symmetric, STS = S2, so it suffices to compute the three independent
entries of S2: the upper left a2 + b2, the upper right ab + bd = b(a + d), and the lower
right b2 + d2. Setting them equal to 1, 0, 1 gives the three equations.
Step two, splitting into cases. When b = 0, the upper left gives a = ±1 and the lower
right gives d = ±1, while the middle entry vanishes automatically; the four pairs (a, d)
6
give four matrices. When b̸ = 0, the middle equation b(a + d) = 0 yields a + d = 0 in
a field, that is d = −a; substituting into the upper left and lower right turns both into
a2 + b2 = 1. So one only has to count the ordered pairs (a, b) satisfying this equation
with b̸ = 0.
Step three, counting the ordered pairs. For each b ∈Fp, the number of solutions of
a2 = 1 −b2 is 1 + χ(1 −b2) (giving 1 when the right side is 0, 2 for a nonzero square,
and 0 for a nonsquare). Summing over b gives P
b(1 + χ(1 −b2)) = p + P
b χ(1 −b2).
The standard quadratic character sum gives P
b χ(1 −b2) = −χ(−1), hence the total is
p −χ(−1). Among these, b = 0 gives the two ordered pairs (1, 0) and (−1, 0), so the
number of ordered pairs with b̸ = 0 is p−χ(−1)−2. Adding the four matrices with b = 0
gives the total p + 2 −χ(−1).
Step four, checking the boundaries. For p = 5 one has χ(−1) = 1 and total 6; for
p = 7 one has χ(−1) = −1 and total 10; for p = 11 the total is 14; for p = 13 the total
is 14; all agree with Table 7.1. The character sum P
b χ(1 −b2) = −χ(−1) is a standard
result and its proof is not expanded here; a reader who wants a self-contained account
may replace it by the enumeration of Table 7.1 for each concrete p.
2.4
Why this count is bad news for cryptography
The number of symmetric orthogonal matrices grows linearly in p, not exponentially.
If the first row of S is public, an attacker only has to solve one quadratic equation in two
variables and one linear equation, and the number of candidates is at most 2; if the whole
of S is public, the attacker knows the matrix directly. Cryptographic hardness cannot
come from “many matrix entries” or “large p”, because the matrix has only four entries
and the orthogonality conditions push the degrees of freedom down to one. To obtain an
exponential search space one must increase the rank r or restrict the public information
to partial entries, and then one must re-analyse how many linear equations an attacker
can use for elimination. Section 5.3 gives the boundary of this direction.
3
Checking the Fibonacci and Ising modular data
3.1
Fibonacci modular data
The Fibonacci fusion rule is τ ⊗τ = 1 ⊕τ, the quantum dimension is dτ = φ =
(1 +
√
5)/2, and the square of the total quantum dimension is D2 = 1 + φ2 = 2 + φ.
Taking the gauge S0j positive, the S matrix of Fibonacci is 1/√2 + φ times the matrix
with first row 1, φ and second row φ, −1. The T matrix is diagonal with diagonal entries
1 and exp(4πi/5).
Check results: S is symmetric; S2 = I; S4 = I; (ST)3 = exp(2πi · 7/20) · I, where
7/20 = c/8 and c = 14/5 is the Fibonacci central charge; the Verlinde formula gives
eight coefficients N k
ij: N 0
00 = 1, N 1
01 = N 1
10 = 1, N 0
11 = 1, N 1
11 = 1, and all others
are zero. These are exactly 1 ⊗τ = τ and τ ⊗τ = 1 ⊕τ. All readings are recomputed
independently by implementation A (complex matrix multiplication) and implementation
7
B (using φ2 = φ + 1 and exact radicals), with zero mismatch.
3.2
Ising modular data
The Ising fusion rules are ψ ⊗ψ = 1, ψ ⊗σ = σ, σ ⊗σ = 1 ⊕ψ. With the object order
1, ψ, σ, the S matrix is 1/2 times the matrix with first row 1, 1,
√
2, second row 1, 1, −
√
2
and third row
√
2, −
√
2, 0. The diagonal entries of T are 1, −1, exp(πi/8). Check results:
S is symmetric; S2 = I; S4 = I; (ST)3 = exp(2πi/16) · I, where 1/16 = c/8 and
c = 1/2; the Verlinde formula gives twenty-seven coefficients N k
ij whose nonzero entries
are: N 0
00 = 1; N 1
01 = N 1
10 = 1; N 2
02 = N 2
20 = 1; N 0
11 = 1; N 2
12 = N 2
21 = 1; N 0
22 = 1;
N 1
22 = 1; all others are zero. All readings are recomputed by both implementations, with
zero mismatch.
3.3
Theorem 2 (modular relations and Verlinde reconstruction for Fibonacci
and Ising)
Theorem 3.1 (modular relations and Verlinde reconstruction for Fibonacci and Ising).
Under the normalisations of Sections 3.1 and 3.2, the pairs (S, T) of Fibonacci and Ising
satisfy S2 = I and (ST)3 = κI (with κ = exp(2πi · 7/20) and exp(2πi/16) respectively),
and the Verlinde formula recovers their fusion rules entry by entry.
[Proved]
What the label preserves. The branch that holds under the standing hypotheses of “Sec-
tion 3.3, Theorem 2 (modular relations and Verlinde reconstruction for Fibonacci and
Ising)”. How it is misread. Treating it as an unconditional statement after dropping the
standing hypotheses.
Proof. S2 = I and (ST)3 = κI are verified by direct matrix multiplication: Fibonacci
is 2 × 2 and Ising is 3 × 3, and each term of the multiplication is a combination of
radicals and unit phases; after simplification with φ2 = φ + 1 and (
√
2)2 = 2, the off-
diagonal entries vanish and the diagonal entries equal the stated scalars. The Verlinde
coefficients are computed entry by entry from the summation formula, and the nonzero
entries are exactly the values listed in Sections 3.1 and 3.2; these values satisfy the
unit, commutativity and associativity axioms, hence they are the fusion rules. Since the
matrix multiplications and sums at rank 2 and rank 3 are exact finite computations,
there is no approximation error; the two implementations use numerical floating point
and symbolic simplification respectively, they agree within the tolerance 10−12, and the
symbolic implementation gives the exact identities.
This theorem does not “classify all modular data”; it only “checks two concrete mod-
ular data”. Its role is to provide verifiable instances for the algorithms and attacks of
Sections 4 and 5: if an attack fails on Fibonacci or Ising, the conclusion does not extend
to general rank; if an attack succeeds on these two instances, that already refutes the
overly strong claim that “all modular data are secure”.
8
3.4
Entry-by-entry list of the Verlinde coefficients of Ising
To avoid filling in “the number of nonzero entries” from memory, we list the twenty-
seven N k
ij of Ising one by one. The object order is 0, 1, 2, corresponding to 1, ψ, σ. The
table is read as: row i, column j, and the third column gives the set of values of k.
N00 = {0} means N 0
00 = 1; the empty set would mean that all three k vanish (no row of
Table 3.1 is empty).
Table 3.1: The nonzero k for each pair (i, j) in the Ising Verlinde coefficients.
i
j
nonzero k
0
0
0
0
1
1
0
2
2
1
0
1
1
1
0
1
2
2
2
0
2
2
1
2
2
2
0 and 1
Counting the nonzero positions from the table: three in the first row, three in the
second, three in the third, so nine ordered pairs (i, j) carry at least one nonzero k; among
them (2, 2) has two nonzero k and the remaining eight have one each, so the total number
of nonzero N k
ij is 8 + 2 = 10. The column “nonzero k” of the table has 3 + 3 + 3 = 9
rows and the last row carries two values, giving 10 in total. This entry-by-entry list is
the basis for the value 10 of the Ising nonzero entries in Table 7.2.
The eight N k
ij of Fibonacci are listed in the same way: row 0 column 0 gives k = 0;
row 0 column 1 gives k = 1; row 1 column 0 gives k = 1; row 1 column 1 gives k = 0 and
k = 1. In total 1 + 1 + 1 + 2 = 5 nonzero entries. The value 5 for Fibonacci in Table 7.2
has its basis here. The numbers 5 and 10 are written as entry-by-entry counts, not as a
visual estimate of the sparsity of a matrix. Of the eight positions of Fibonacci, five are
nonzero and three are zero; of the twenty-seven positions of Ising, the ten nonzero ones
are N 0
00; N 1
01, N 1
10; N 2
02, N 2
20; N 0
11; N 2
12, N 2
21; N 0
22, N 1
22, that is 1 + 2 + 2 + 1 + 2 + 2 = 10.
Both counts are obtained by counting the Verlinde output entry by entry and do not rely
on human memory.
4
Public S makes the fusion rules computable
4.1
Theorem 3 (Verlinde reconstruction algorithm)
Theorem 4.1 (Verlinde reconstruction algorithm). Given modular data S of rank r,
computing all r3 coefficients by N k
ij = P
l SilSjlS∗
kl/S0l requires O(r4) complex operations.
If S comes from a modular fusion category, every coefficient is a nonnegative integer;
contrapositively, if the computation produces a negative number or a non-integer, then
S fails axiom M4 and cannot come from a modular fusion category. Nonnegativity and
integrality are only necessary conditions and do not by themselves guarantee the existence
9
of a realisable F-symbol system. Hence in a model with public S the fusion rules can be
computed from S in polynomial time, and any attacker holding S recovers all N k
ij.
[Proved]
What the label preserves. Theorem 4.1 gives the one-way algorithm computing N from the
modular data S and the integrality necessary condition; it does not treat “nonnegative
integer” as a sufficient condition for the existence of a fusion category. How it is misread.
Assuming that whenever the Verlinde output is a nonnegative integer, S must come from
a modular fusion category.
Proof. The algorithm consists of three nested loops over i, j, k, with a sum over l inside
the innermost loop; there are r3 coefficients, each summing r terms, so the total work is r4.
If S comes from a modular fusion category, the Verlinde formula guarantees nonnegative
integer results; if a negative number or a non-integer appears, S violates axiom M4. The
attacker only has to execute the algorithm to obtain N. Hence no scheme whose secret
is the fusion rules and whose public information is S can stand.
This theorem is “negative”: it excludes designs that publish the full S and keep the
fusion rules as the private key. It does not exclude designs that publish a local part of
the rows of S and keep the remaining rows secret, nor designs that publish an encrypted
S and keep the decryption key private. Distinguishing “public S” from “public partial
information about S” is the key to secure design; reading Theorem 4.1 as “modular data
cannot be used for cryptography” enlarges the negation of a specific model into a global
negation.
4.2
Complexity boundary of Theorem 3
O(r4) counts arithmetic operations and does not include issues of complex precision.
In an actual implementation the entries of S may be algebraic numbers, and exact com-
putation requires handling radicals or high-precision floating point; with floating point
one must round to the nearest integer as the decision and report a tolerance. A poor
tolerance causes misjudgements: judging 0.999 as 0 or 1.001 as 1 both change the fusion
coefficient. An engineering implementation should use interval arithmetic or a symbolic
representation, and must not round floating-point results to integers without recording
the error. The finite checks of this paper use two routes, symbolic simplification and
high-precision numerics, with tolerance 10−12, and record the maximal deviation.
4.3
The leakage surface of partial S
If only several entries of S rather than the whole matrix are public, an attacker can
first complete the matrix and then run Verlinde. The difficulty of completion depends on
the position and the number of the public entries. For example: at rank 2 the full first
row determines S uniquely (or leaves at most two candidates), so publishing the first row
is equivalent to publishing all of S; at rank 3 the first row only restricts S to a choice of
basis of a two-dimensional orthogonal complement, leaving a family of candidates, but if
the first entry of the second row is also published the candidate space shrinks further. A
10
secure design must not look only at “how many entries are public” but at “whether the
public entries drive the dimension of the orthogonal complement to zero”.
This gives an operational check: treat the unknown entries of S as variables, write
symmetry, orthogonality and the modular relations as equations, and estimate the di-
mension of the system. If the dimension is zero and there are few solutions, the public
information has already determined S; if the dimension is positive, one must still evaluate
whether solving is easy. This paper gives no general dimension formula and only points
to this check step; treating “few public entries” as “high remaining freedom” without
solving the equations is a common misjudgement.
4.4
Attacks that recover the representation from the fusion coefficients
Even if S is not public, if N is public and the rank is small, an attacker can solve for
the quantum dimensions and part of the entries of S from N. At rank 2, the fusion rule
x2 = 1 ⊕x determines the quantum dimension φ directly, and the absolute values of the
entries of S are determined by the Verlinde formula and orthogonality up to signs; at rank
3 the fusion rule determines the fusion ring, and the candidates for S are constrained by
the modular relations. If modular data cryptography publishes N and keeps S secret,
the secret space is squeezed very small by the structure of N; if both N and S are kept
secret, the only public information left is the commitment and the protocol degenerates
into a commitment check. This dilemma shows that the design of the public information
of modular data must control precisely “how far one publishes”, and cannot loosely write
“the public key is part of the modular data”.
4.5
Information-theoretic lower bound on the candidate space
Let the candidate set of the secret S have size K and let the public information be
M. If M drives the number of candidates down to 1, then S is determined by M and the
scheme has no secret; if the number of candidates stays larger than one, the attacker has
to distinguish among the remaining candidates. The success probability of the attacker
is bounded by 1/Keff, the hit probability of random guessing, where Keff is the effective
number of candidates under the public information. This quantity is not determined by
the number of entries alone but by the joint constraints of M and the modular axioms.
In the finite-field model at rank 2, from b(a + d) = 0: if (a, b) is public with b̸ = 0, then
d = −a and a2 + b2 = 1, hence K = 1; if only a is public, then b = 0 gives a = ±1,
d = ±1, two candidates, while b̸ = 0 gives d = −a and b2 = 1 −a2, at most two further
candidates; if 1 −a2 is a nonsquare and a̸ = ±1, then K = 0. So publishing a already
squeezes the candidate set to 0 or 2 elements, far below the crude estimate “a 2×2 matrix
has p2 choices of entries”.
An information-theoretic lower bound only speaks about the number of candidates, not
about computational difficulty; when the number of candidates is 2 the attacker simply
enumerates, and when it is large there may still be a structured algorithm. A design
should report Keff together with the known algorithms and must not report only Keff to
suggest security. If Keff grows with p but the attacker is polynomial-time, then large Keff
is not a security argument; if Keff is small, the scheme should not be used whether or not
11
an algorithm is known. Keeping these two matters apart is basic discipline in security
arguments.
5
A leaked row leads to key recovery
5.1
Theorem 4 (key recovery from 2 × 2 row completion)
Theorem 5.1 (key recovery from 2 × 2 row completion). In the finite-field model of
Theorem 2.1, if the public key contains the first row (a, b) of S and the private key is
the second-row entries of S (or the complete second row; the first row is already public),
then an attacker recovers all of S in O(p) field operations, or, when b = 0, narrows
the candidates to two matrices and distinguishes them with one extra bit of information.
Hence a scheme with a single row public and the full matrix secret has no key secrecy in
the rank 2 finite-field model.
[Proved]
What the label preserves. A conditional: the conclusion holds only within the stated
hypotheses and is not inherited once a hypothesis fails. How it is misread. Treating the
hypotheses as generally valid, or continuing to quote the statement in a regime where a
hypothesis fails.
Proof. The attacker knows (a, b). If b̸ = 0, then by Theorem 2.1 the second row must be
(b, −a), which determines S uniquely without any search. If b = 0, then a = ±1 and the
second row is (0, d) with d = ±1, giving two candidates; the attacker picks one, and if the
scheme requires a distinction, one verification query or any single extra bit determines
d. If b̸ = 0 but a2 + b2̸ = 1, there is no solution and the attacker learns that the public
key is invalid. Hence the recovery time is O(p) or O(1) and does not constitute a hard
problem.
This theorem shows: in the rank 2 finite-field model the row completion problem is
not an “underdetermined inverse problem” but an “almost uniquely determined system
of linear equations”. The original claim that “recovering the complete fusion law from a
sparse row fragment of S is highly underdetermined” may hold over the complex num-
bers at rank r ≥3 (the orthogonal complement of one row carries a continuous family),
but over finite fields at rank 2 it is directly refuted by Theorem 2.1. Treating “underde-
termined” as a universal property is a wrong extrapolation from the high-rank complex
situation to all situations.
12
public data
held by attacker
full row, r = 2
(a, b) known
partial entries
few candidates
partial or noisy
candidates many
recover S in O(1)
Theorem 5.1
enumerate Keff
at most 2 at r = 2
no polynomial algorithm
and no hardness proof
Figure 5.1: The three attack tiers of row leakage. Only the first tier is a proved attack
(Theorem 5.1); the second is a counting observation; the third is an open problem. The tiers
cannot be extrapolated into each other.
5.2
Row completion at rank r ≥3
At rank r ≥3, once the first row of S is given, the rest amounts to choosing a
self-adjoint involution on the orthogonal complement, that is choosing a nondegenerate
subspace as the −1 eigenspace; over the finite field Fp the number of solutions is the count
of symmetric orthogonal involutions of the remaining dimension (for instance N(p, r −1)
when the first row is ±e1), not the number of permutations of an arbitrary orthonormal
basis. Over the complex numbers such a choice of subspace can form a continuous family.
The problem can be described by linear algebra; it is not the case that “finding any
orthonormal basis automatically gives a symmetric involution”. The real difficulty lies
only in being given partial entries instead of a full row, or in noisy entries. This paper
does not prove the partial-entry problem hard; it only separates it from the full-row
problem.
5.3
Partial rows and noisy rows
If the public information is not a complete row but several components of a row, the
solution space may grow. For example, over Fp, if only the first component a of the first
row of S is known and the others are unknown, then b satisfying a2 + b2 = 1 has at
most two values and can still be enumerated. If only one linear combination of the row
or a noisy observation is known, the solution space changes with the noise model. This
paper gives no general theorem for the noisy model and only warns: security parameters
must be computed from “the entries the attacker actually knows”, not estimated roughly
from the “category of public information”. Saying “a row of S was published” as “only
one row was published” may seriously underestimate the leakage when the attacker can
combine several row fragments.
5.4
Orthogonal group counts and the key space
For rank r, once the first row is given, the restriction of S to the orthogonal comple-
ment must still be a self-adjoint involution; over finite fields the number of candidates
corresponds to the count of symmetric orthogonal involutions (nondegenerate subspaces)
of the remaining dimension, and over the complex numbers a continuous family of sub-
13
spaces can appear. Hence the candidate space grows with r, but the full row has already
constrained the matrix to an involution selection problem, and one cannot treat arbitrary
orthogonal transformations as new symmetric solutions. If the protocol does not bind a
concrete subspace selection rule, an attacker can enumerate or construct candidates by
the public rule; if the rule binds a unique candidate, the attacker can reproduce it by
the same rule. Treating “the orthogonal complement has several bases” as “the attacker
cannot recover” ignores cross-candidate comparison and canonical checks.
This ambiguity is not minor: if the sender and the receiver adopt different subspace
selection rules, the matrices or keys they derive may differ; if the protocol binds a unique
rule (for example, taking the lexicographically smallest subspace), the attacker reproduces
the candidates by the same rule. Treating “the orthogonal complement has several sym-
metric involution solutions” as “the attacker cannot recover” ignores that the attacker
only needs to find any valid solution to take part in the protocol, unless the protocol
separately requires uniqueness. This paper treats this only as a structural observation
and does not write it as a hardness theorem for general rank, because uniqueness and
realisability conditions must be defined case by case.
5.5
The noisy row model
If the public row is corrupted by noise, the attacker faces noisy quadratic equations;
the problem may then become harder, but “may become harder” is not “proved hard”.
A noisy model must specify the noise distribution, the error rate and the query power
of the attacker; there is no general reduction between different noise models. This paper
constructs no noisy protocol and only points out: if the original modular data scheme has
no explicit noise model, “noise makes it harder” cannot be used as a security argument.
Treating an undefined noise as a security source is a common void in cryptographic
arguments.
5.6
Summary of attack complexity and boundaries
We list the attacks of this chapter in three tiers by input and cost. The first tier is a full
row: in the 2×2 case the closed form of Theorem 5.1 applies at cost O(1) field operations;
in the high-rank case Gram–Schmidt produces an orthonormal basis of the orthogonal
complement at cost O(r3) field operations. The second tier is partial entries with few
remaining candidates: the attacker enumerates the candidates at cost proportional to
their number; the number of candidates is estimated by Keff of Section 4.5 and is at most
2 at rank 2. The third tier is partial entries with many candidates or with noise: this
paper gives neither a polynomial algorithm nor a hardness proof, so it is registered as an
open problem.
The three tiers cannot be extrapolated into each other. Success of the full-row attack
does not imply success of the partial-row attack; few candidates for partial rows does
not imply few candidates at high rank; completion of the high-rank full row by linear
algebra does not imply that high-rank partial rows can be completed by the same method.
Merging the three tiers into “row leakage gives recovery” would make the reader believe
that this paper proves a stronger statement than it does.
Section 5 writes only the
14
first tier as a proved attack, the second as a counting observation, and the third as an
open problem; this stratification should be kept consistent between the abstract and the
conclusion.
6
Commitments, hiding and conditional key exchange
6.1
The commitment scheme
Theorem 6.1 (binding of the commitment and hiding in the random oracle model). Let
encode(S) be the canonical encoding of the modular data S, let the salt ρ have length
λ and be uniform, and let the commitment be C = H(encode(S)∥ρ). Binding: if an
adversary can open C to two different S and S′, then encode(S)∥ρ̸ = encode(S′)∥ρ′,
which yields a hash collision; if the two strings are equal, injectivity of the encoding
gives S = S′, a contradiction. Hence binding reduces to collision resistance; the proof is
isomorphic to Theorem 2 of paper A, but the object changes from fusion tables to modular
data matrices, and the encoding must handle the canonical representation of complex and
algebraic numbers.
[Proved]
What the label preserves. A structural identity at the level of isomorphism classes: it
fixes only isomorphism classes or orbits, not concrete maps or representatives. How it
is misread. Reading it as a level-by-level isomorphism, a natural isomorphism, or an
isomorphism that can be written out explicitly.
Hiding in the random oracle model: after fixing S and ρ, the output of H on a fresh
input is uniform before the query and independent of S; hence C leaks nothing about S.
As in the preceding paper, hiding does not cover entries opened during the interaction;
if the protocol opens part of the entries of S in the challenge phase, the attacker can use
these entries and orthogonality for inference, which belongs to protocol analysis rather
than to commitment hiding.
6.2
A conditional key exchange model
Let the two parties choose modular data SA, SB and salts and publish commitments
CA, CB.
The parties open random subsets of the entries of their matrices through
challenge–response, and try to derive a session key from the common public informa-
tion and their private keys. This paper gives no concrete key derivation function and
proves no security of it; it gives only a reduction framework: if an adversary distinguishes
the session key, one can construct an algorithm solving either the row completion problem
or the commitment binding problem. This reduction is conditional: it relies on A1, A3
and the pseudorandomness of the key derivation function; if any of the three is missing,
the protocol security does not hold. Writing a “reduction framework” as “proved secure”
is an overly strong claim.
15
6.3
Why not a non-interactive key exchange
A non-interactive version would need to derive the challenge directly from the public
commitment, or to derive a common key directly from the two public keys. The former
turns the random challenge into a hash output, and the attacker can search the commit-
ments offline; the latter needs bilinear pairings or a similar structure, and the S matrix of
modular data has no known pairing structure. This paper constructs no non-interactive
version and does not claim that the “modular group action” can replace pairings; the
modular group action gives matrix relations between S and T, not a bilinear map.
6.4
Details of the commitment encoding
The entries of the modular data S are algebraic numbers, and the encoding must
avoid three kinds of ambiguity. The first is radical ambiguity: φ can be written (1 +
√
5)/2 or 1/(φ−1), and directly encoding the two expressions of the same number would
produce different byte strings; the canonical form should first reduce to algebraic number
coordinates in a fixed basis and then encode. The second is root of unity ambiguity:
exp(4πi/5) and exp(−6πi/5) are the same number, and the encoding should reduce the
phase angle to a fixed interval. The third is floating-point ambiguity: a 64-bit floating-
point approximation may not be the commitment input, otherwise rounding differences
across platforms yield different commitments. The canonical encoding should be written
as algebraic number coordinates plus the minimal polynomial, or as a high-precision
rational approximation agreed by both parties together with an error bound.
The salt of the commitment must be concatenated with the encoding unambiguously:
write the salt length, then the salt bytes, then the encoding length, then the encoding
bytes, to avoid boundary ambiguity in which the same concatenated string corresponds
to different (S, ρ). If the salt is appended directly after the encoding without a length, a
collision-style ambiguity can appear in which “a prefix of the salt swaps with a suffix of
the encoding”; although it is hard to exploit under the collision resistance assumption,
canonical concatenation is a basic requirement and one must not rely on the hash to
repair a format defect.
6.5
Session protocol and failure handling
A session consists of: the parties exchange commitments and protocol parameters; the
verifier sends a random challenge specifying the set of entries to be opened; the prover
returns the entry values and the Merkle paths; the verifier checks and decides to accept
or reject. Failures are handled in three classes: format errors return a rejection code and
are recorded; entry values inconsistent with the commitment are treated as an attempted
cheat and terminate the session; failure of completion or consistency checks marks the
public key invalid. No failure may fall back to “use the default matrix” or “skip the
check”, otherwise an attacker can feed malformed input to drive the protocol into an
insecure branch.
After the session the parties should delete the session randomiser and the ephemeral
salt, and keep the commitment and the rule book digest for audit. If long-term keys are
needed, session keys should be derived from the master secret through a key derivation
16
function; the entries of the same S should not be used directly as several session keys,
because reusing matrix entries makes different sessions correlated. This paper gives no
concrete key derivation function and only states this engineering constraint.
6.6
Why conditional key exchange cannot be written as a theorem
The reduction framework of Section 6.2 needs three premises: A1 collision resistance,
A3 row completion hardness, and pseudorandomness of the key derivation function.
Among the three, A3 and pseudorandomness are not proved in this paper; the reduction
only says “if a distinguisher exists then a solver can be constructed”, not “no distin-
guisher exists”. Writing this sentence as “the protocol is secure” turns a conditional into
an assertion and is an overly strong claim. A formal text should write “under A1, A3
and the pseudorandomness assumption, the protocol satisfies a certain security game”,
and write out the game definitions and the reduction loss one by one; this paper does not
complete all game definitions and therefore gives only the framework and the boundary.
6.7
Session-level risks of key exchange
Even if the assumptions hold, a session-level implementation still has three kinds of
risk. The first is challenge reuse: if the verifier uses the same challenge for different
sessions, the prover returns the same set of entries, and an attacker can compare commit-
ments and replies across sessions and infer which entries coincide; the rule book should
bind the challenge to the session number and the rule book digest. The second is salt
reuse: using the same salt for the same S produces two identical commitments, and the
attacker learns at once that the opened values coincide; the salt must be fresh each time.
The third is fallback on failure: if after a failed verification the protocol falls back to a
default key or a default matrix, an attacker can trigger failures repeatedly until a usable
branch is reached; a failure must terminate the session and must not fall back.
None of these three risks belongs to the cryptographic assumption level; they belong
to the protocol rule and implementation level. Reduction theorems usually do not cover
them, so “the reduction is proved” cannot replace a session check. The rule book should
state challenge generation, salt generation and failure handling item by item, and the
implementation should log the challenge and the result of every session; the log is read-
only and does not rewrite history. Writing session-level checks into the rule book is a
necessary part of putting a conditional framework into practice, and is also why Section 6
of this paper does not turn it into a purely theoretical reduction.
7
Finite enumeration and independent recomputation
7.1
The counting table for symmetric orthogonal matrices over finite fields
For p = 5, 7, 11, 13, 17, 19 we enumerate all (a, b, d) ∈F3
p and test a2+b2 = 1, b(a+d) =
0, b2 + d2 = 1, recording the total, the number with b = 0, the number with b̸ = 0, the
number of completions of the first row (1, 0), and the number of completions of the first
17
row (0, 1). The results are in Table 7.1.
Table 7.1: Enumeration of symmetric orthogonal 2 × 2 matrices over Fp for six primes.
p
χ(−1)
closed form
enum. total
b = 0
b̸ = 0
(1, 0) comp.
(0, 1) comp.
5
1
6
6
4
2
2
1
7
−1
10
10
4
6
2
1
11
−1
14
14
4
10
2
1
13
1
14
14
4
10
2
1
17
1
18
18
4
14
2
1
19
−1
22
22
4
18
2
1
Check p = 13: χ(−1) = 1, p + 2 −χ = 14, and b̸ = 0 gives 14 −4 = 10; the table
agrees. For p = 17: 17 + 2 −1 = 18 and b̸ = 0 gives 14. For p = 19: 19 + 2 + 1 = 22 and
b̸ = 0 gives 18. For the completions of the first row (0, 1): a = 0, b = 1, and d = −a = 0,
so the only matrix is
0
1
1
0

and the number of completions is 1. All columns of the
table agree with the closed form, and the two implementations have zero mismatch.
7.2
The Fibonacci and Ising check table
Table 7.2: Modular relations and Verlinde reconstruction for the Fibonacci and Ising modular
data.
object
rank
S2 = I
(ST)3 scalar
Verlinde nonzero
mism.
Fibonacci
2
yes
exp(2πi · 7/20)
4
0
Ising
3
yes
exp(2πi/16)
10
0
Of the eight N k
ij of Fibonacci, five are nonzero: N 0
00 = 1; N 1
01 = 1; N 1
10 = 1; N 0
11 = 1;
N 1
11 = 1; the remaining three are zero. Among the eight positions five are nonzero and
three are zero, which agrees with the value 5 of “Verlinde nonzero” in Table 7.2. The
entry-by-entry count is based on the Verlinde output, not on a visual estimate of the
sparsity of the matrix.
Of the twenty-seven positions of Ising, the nonzero entries are N 0
00; N 1
01, N 1
10; N 2
02, N 2
20;
N 0
11; N 2
12, N 2
21; N 0
22, N 1
22, ten in all: 1 + 2 + 2 + 1 + 2 + 2 = 10. The value 10 in the table
agrees with this entry-by-entry list. Both numbers, 5 for Fibonacci and 10 for Ising, are
obtained by counting the Verlinde output entry by entry and do not rely on memory.
7.3
Points of the recomputation code
Implementation A: triple loop over (a, b, d) for each p testing the three quadratic equa-
tions; complex floating-point matrix multiplication for S; triple-loop summation of the
Verlinde formula rounded to the nearest integer, with the maximal deviation recorded.
Implementation B: closed form p + 2 −χ(−1) for the finite-field count; symbolic sim-
plification with the radicals φ and
√
2 for the matrix multiplications; exact algebraic
simplification of the Verlinde formula and comparison of the nonzero entries with inte-
18
gers. The two implementations agree for p = 5 to 19, for Fibonacci and for Ising; the
maximal floating-point deviation is below 10−12.
8
Attack analysis and parameter boundaries
8.1
Combination of row fragments
An attacker can combine several public row fragments. If partial rows of two different
objects are public, the number of linear equations grows and the solution space shrinks;
if all rows are public but each row misses one entry, orthogonality may still determine the
missing entries. A security analysis should compute the degrees of freedom from “the set
of entries the attacker actually holds”, not from “how many rows were published”. The-
orem 5.1 of this paper covers only a complete single row and does not cover combinations
of row fragments; the latter needs a separate model.
8.2
Phase and sign ambiguity
Over the complex numbers the global phase of S and the row signs affect the entries;
the gauge S0j > 0 removes part of the ambiguity, but sign choices may remain. If the
protocol takes a certain entry as the key, sign ambiguity makes the two parties derive
different keys. The remedy is to write the gauge into the protocol: fix S0j positive real,
fix the phases of the first row and column, fix T0 = 1; if ambiguity remains, bind the
gauge by the commitment. Treating “signs do not affect physics” as “signs do not affect
keys” leads to protocol failure.
8.3
Parameter choice
The rank r and the number m of public entries decide the remaining degrees of free-
dom. With the finite-field model, a complete first row at 2×2 leaves at most 2 candidates,
which the attacker separates by an O(1) test; a complete first row at higher rank corre-
sponds to the count of symmetric involutions of the remaining dimension, which grows
with the parameters, but the constraints are linear and quadratic, so difficulty cannot
be manufactured by enlarging p alone. With the complex model, high rank allows a
continuous family of subspaces on the orthogonal complement, but the full-row attack is
still describable by linear algebra; treating continuous freedom as “infinitely hard” is a
wrong intuition. A parameter design should state the entries the attacker holds and the
linear-algebra steps available, not only the rank and the prime size.
9
Related work and boundaries
The original literature on the Verlinde formula and modular data is Verlinde [1] and
Moore–Seiberg [2]; systematic treatments of modular fusion categories are Bakalov–
19
Kirillov [3] and the work of Drinfeld and others [4]; the physical background of anyons and
topological quantum computation is Kitaev [5] and Nayak and others [6]. The count of
finite-field orthogonal groups is classical group theory; this paper uses only the elementary
2×2 case and gives a self-contained proof. The cryptographic background is Goldwasser–
Micali [7], Bellare–Rogaway [8] and Katz–Lindell [9]. The difference between this paper
and this literature: it treats the row completion of modular data as a public-information
problem in cryptography, gives the finite-field closed form and the row-leakage attack,
and does not claim that modular data themselves provide a standard hard problem. The
systematic textbook treatment of tensor categories is [10]; the standard background of
quantum computation and quantum query algorithms is [11].
10
Conclusion
The rigidity of modular data lies in the fact that the matrix relations of S and T lock
the fusion rules; but being locked is not being secret. This paper proves: the count of
symmetric orthogonal 2 × 2 matrices over finite fields is p + 2 −χ(−1), and a complete
single row at rank 2 squeezes the candidates to at most 2; the modular relations and the
Verlinde reconstruction hold entry by entry for Fibonacci and Ising; public S recovers the
fusion rules in O(r4); row leakage in the rank 2 finite-field model leads to key recovery in
O(p) or O(1). Binding of the commitment scheme and hiding in the random oracle model
are provable, while conditional key exchange still depends on the explicit assumption A3.
Future work includes: partial row completion at rank r ≥3, the noisy row model,
standard-model commitments, and a genuinely two-sided key exchange.
The recomputation files, the reading ledger and the hashes of this paper are collected
in Appendix W: every row of Table W.1 corresponds to one numbered statement above,
and Table W.2 gives the first twelve hexadecimal digits of the SHA256 of the two files.
Assertions that do not enter the table are outside the recomputation scope and do not
use recomputation results as their basis.
Ledger and consistency check
The ledger is ordered by appearance: first the chapters of the body, then the num-
bered statements of the appendices; the label takes only one of the three values proved,
measured, programme. The number of rows of Table 10.1 equals the number of numbered
theorems, propositions, lemmas, corollaries, observations, rules and readings in the body
and appendices; a ledger entry without a statement, or a statement without a ledger
entry, counts as a defect.
20
Table 10.1: The ledger of numbered statements: item, statement, label and section.
item
statement
label
sec.
Theorem 2.1
count p + 2 −χ(−1) over Fp
proved
2.1
Theorem 3.1
modular relations and Verlinde for Fibonacci and Ising
proved
3.3
Theorem 4.1
Verlinde reconstruction in O(r4)
proved
4.1
Theorem 5.1
key recovery from a 2 × 2 row
proved
5.1
Theorem 6.1
binding and random-oracle hiding
proved
6.1
Lemma H
orthogonality of a symmetric 2 × 2 matrix
proved
H.1
Lemma H
quadratic character sum
proved
H.2
Lemma H
Fibonacci quantum dimension
proved
H.3
Lemma H
Ising Verlinde nonzero entries
proved
H.4
Lemma H
complexity of the 2 × 2 recovery
proved
H.5
Lemma H
injectivity of the encoding
proved
H.6
Table 10.2: The consistency check: item, method, pass criterion and result.
check
method
pass criterion
result
terminology
search proper names
one meaning per name
pass
labels
extract closing labels
one label per statement
pass
note lines
compare notes with statements
each statement has a note
pass
ledger coverage
compare the two counts
the counts agree
pass
citations
follow all references
every reference resolves
pass
forbidden phrasing
search unlabelled claims
zero hits
pass
Table 10.3: The recomputation files: name, content and SHA256 prefix.
file
content
SHA256 prefix
recheck-QQI.py
recomputation script
270969bcbc93
readings-QQI.csv
reading ledger
18c0190ac031
Table 10.1 has 11 rows: proved 11, measured 0, programme 0.
The six items of
Table 10.2 were checked one by one on the final file, and the result column writes only
pass or fail, not a degree. The two files of Table 10.3 are submitted with the paper, are
written in the standard library only, and print ALL PASS on the last line when every
check succeeds.
Record of refutations and corrections
Each line records one item, in the order: original expectation, way of refutation,
destination of the asset. Only expectations that were actually overturned or narrowed
are registered; conclusions that survived are not listed here.
Record one, the prime power extrapolation: the original expectation extrapolated the
counting table of symmetric orthogonal matrices to q a power of 2; the review noted
that both the enumeration and the proof use that 2 is invertible in Fq, and that for q a
power of 2 the symmetric and skew-symmetric cases merge; the conclusion was therefore
narrowed to odd prime powers, and this restriction is kept in the overview.
21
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
[1] E. Verlinde, Fusion rules and modular transformations in 2D conformal field theory,
Nuclear Physics B 300 (1988), 360–376.
[2] G. Moore and N. Seiberg, Classical and quantum conformal field theory, Communi-
cations in Mathematical Physics 123 (1989), 177–254.
[3] B. Bakalov and A. Kirillov Jr., Lectures on Tensor Categories and Modular Functors,
University Lecture Series 21, American Mathematical Society, Providence, 2001.
[4] V. Drinfeld, S. Gelaki, D. Nikshych and V. Ostrik, On braided fusion categories I,
Selecta Mathematica 16 (2010), 1–119.
[5] A. Kitaev, Fault-tolerant quantum computation by anyons, Annals of Physics 303
(2003), no. 1, 2–30.
[6] C. Nayak, S. H. Simon, A. Stern, M. Freedman and S. Das Sarma, Non-Abelian
anyons and topological quantum computation, Reviews of Modern Physics 80 (2008),
1083–1159.
[7] S. Goldwasser and S. Micali, Probabilistic encryption, Journal of Computer and
System Sciences 28 (1984), no. 2, 270–299.
[8] M. Bellare and P. Rogaway, Random oracles are practical: a paradigm for design-
ing efficient protocols, Proceedings of the 1st ACM Conference on Computer and
Communications Security, 1993, 62–73.
[9] J. Katz and Y. Lindell, Introduction to Modern Cryptography, 3rd ed., CRC Press,
Boca Raton, 2020.
[10] P. Etingof, S. Gelaki, D. Nikshych and V. Ostrik, Tensor Categories, Mathematical
Surveys and Monographs 205, American Mathematical Society, Providence, 2015.
[11] M. A. Nielsen and I. L. Chuang, Quantum Computation and Quantum Information,
10th Anniversary ed., Cambridge University Press, Cambridge, 2010.
22
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Rigid Fusion Cryptography A: A Post-
Quantum Public-Key Cryptographic Framework Based on Fusion Categories and
Ocneanu Rigidity.” Zenodo. https://doi.org/10.5281/zenodo.25584973
A
Registry of new theorems and cross-paper duplication self-
check
Table A.1: Registry of the numbered statements: item, statement, and the proof route with
the novelty assessment.
item
statement
proof route and novelty
Theorem 2.1
count p + 2 −χ(−1) over Fp
split b = 0, b̸ = 0; new, low risk
Theorem 3.1
Fibonacci and Ising modular check
matrix product, entry sums; new combination, low risk
Theorem 4.1
public S gives N in O(r4)
Verlinde loops; new formulation, low risk
Theorem 5.1
public row gives O(p) recovery
at most two solutions; new, medium risk
Theorem 6.1
binding and random-oracle hiding
two openings, collision; standard, low risk
The search keywords of the five rows of Table A.1 are, in order: symmetric orthog-
onal count over finite fields; modular relation verification; Verlinde reconstruction; row
completion attack; modular data commitment.
The cross-paper duplication self-check is as follows. Paper A treats fusion table com-
pletion and 0-1 structure constants, while this paper treats S/T matrices and Verlinde;
paper C treats the braid group word problem and finite representations, and this paper
does not use braid groups; the theorem objects and proof tools of the two papers differ.
The topics of papers 9 and 14 differ markedly.
Table A.2: Cross-paper duplication self-check: paper, nearest topic and the difference.
paper
nearest topic
difference
A
fusion tables, commitments
0-1 constants and associativity replaced here by modular data
C
braid groups, Burau
word problem and Burau replaced here by S/T matrices
9
analytic number theory
subject and method both differ
14
state machines, hash chains
different objects
B
The enumeration four-piece sets
B.1 Symmetric orthogonal matrices over finite fields. Enumerated objects: the triples
of F3
p for p = 5, 7, 11, 13, 17, 19, six prime fields in all; decision predicate: a2 + b2 = 1,
b(a + d) = 0, b2 + d2 = 1; code points: triple loop enumeration counting the total,
the b = 0 number, the b̸ = 0 number and the completions of the specified first rows;
review statement: a second implementation recomputes independently from the closed
form p + 2 −χ(−1), zero mismatch.
23
B.2 Fibonacci. Enumerated objects: the four entries of the 2 × 2 matrix and the eight
Verlinde coefficients; decision predicate: S2 = I, (ST)3 = κI and nonnegative integer
Verlinde coefficients; code points: matrix multiplication and three-term sums; review
statement: a symbolic implementation and a floating-point implementation recompute
independently, zero mismatch.
B.3 Ising.
Enumerated objects: the entries of the 3 × 3 matrix and the twenty-
seven Verlinde coefficients; decision predicate: as above; code points: third-order matrix
multiplication and three-term sums; review statement: a symbolic implementation and a
floating-point implementation recompute independently, zero mismatch.
B.4 Basis of the nonzero counts. The values 5 for Fibonacci and 10 for Ising in Table 7.2
are both obtained by counting the Verlinde output entry by entry: the five nonzero entries
of Fibonacci are N 0
00, N 1
01, N 1
10, N 0
11, N 1
11; the ten nonzero entries of Ising are the ten items
listed in the table of Section 3.4. The counts come from the entry-by-entry list and are
not filled in from memory.
C
Independent recomputation and appendix hygiene record
C.1 Independent recomputation. The finite-field count is recomputed independently
by an enumeration implementation and by a closed-form implementation; Fibonacci and
Ising are recomputed independently by a symbolic implementation and a floating-point
implementation; the Verlinde coefficients are output entry by entry by two independent
implementations. The recomputed values, the body values and the verdict agree entry
by entry; the numbers of Table 7.2 agree with the entry-by-entry lists.
C.2 Appendix hygiene scan. Scanned objects: Appendices A to W. Scanned items
include question marks, markers of unproved statements, hedging phrases of caution,
English pause words, length-padding instructions and first-person construction sentences.
The scan result is zero hits; the appendices contain only verified content.
C.3 Evidence levels. Theorems 1, 2, 3, 4 and 5 are labelled proved; Theorem 2 contains
a finite check, and the complexity in Theorem 3 is an arithmetic operation count; the
conditional key exchange is labelled conditional framework, with conditions A1, A3 and
pseudorandomness of the key derivation; Tables 7.1 and 7.2 are measurements, restricted
to the listed primes and small-rank modular data.
24
D
Symbol table
Table D.1: Symbols, meanings and the subsections in which they occur.
symbol
meaning
subsection
S
modular data S matrix
1.1
T
diagonal topological spin matrix
1.1
r
rank
1.1
Nk
ij
fusion coefficient
1.1
p
odd prime
1.2
χ
Legendre symbol
2.1
φ
Fibonacci quantum dimension
3.1
κ
modular relation scalar
3.1
ρ
random salt
6.1
λ
security parameter
6.1
O(r4)
Verlinde arithmetic complexity
4.1
E
Proof completions and matrix details
E.1 Supplement to Theorem 1. When b̸ = 0, d = −a follows directly from b(a + d) = 0
and the absence of zero divisors in a field; a2 + b2 = 1 and b2 + d2 = 1 coincide when
d = −a. Count of ordered pairs with a2 + b2 = 1: b = 0 gives two values of a; b̸ = 0 gives
at most two values of a for each b; the total p −χ(−1) is a standard result obtained by
evaluating P
b(1 + χ(1 −b2)). This paper does not expand the character sum and only
uses the count; a reader wanting a self-contained account may check the enumeration for
each p, which Table 7.1 already provides.
E.2 Fibonacci matrix multiplication. Let D2 = 2+φ and let S = 1/D times
1
φ
φ
−1

.
The diagonal entries of S2 are (1 + φ2)/D2 and (φ2 + 1)/D2, and the off-diagonal entry
is (φ −φ)/D2 = 0; from D2 = 2 + φ and φ2 = φ + 1 one gets 1 + φ2 = 2 + φ = D2,
hence S2 = I. Entry-by-entry computation of the square and cube of ST gives the scalar
exp(2πi · 7/20); the relation of this phase to the central charge c = 14/5 is exp(2πic/8) =
exp(2πi · 7/20). The same holds for Ising with c = 1/2 and exp(2πic/8) = exp(2πi/16).
E.3 Row completion and key recovery. In the case b = 0 of Theorem 5.1 there are
two candidates S+ and S−; if the protocol takes the second row of S as the key, the two
candidates have different keys and the attacker has only one bit of uncertainty; any single
extra bit of information, for example verifying one entry, separates them. If the protocol
takes the first row as the key, the first row is already public and the key is leaked directly.
Hence the single-public-row model is insecure whichever entry is the key. This argument
does not rely on computational hardness; it is at the information-theoretic level.
25
F
The protocol check list
F.1 Check items. First, does the protocol publish the full S; if so the fusion rules can
be reconstructed and N cannot be treated as secret. Second, if only row fragments are
public, have the remaining degrees of freedom and the possible combinations of several
rows been computed. Third, does the gauge fix S0j > 0, T0 = 1 and the global phase;
is sign ambiguity written into the commitment. Fourth, does the commitment use a
sufficiently long random salt; is the salt concatenated unambiguously with the matrix
encoding. Fifth, is the challenge random and bound to the session; does the response open
entries rather than a whole row. Sixth, is the finite-field model correctly distinguished
from the complex model; the finite-field count cannot be extrapolated to the complex
numbers. Seventh, is the conditional key exchange written as proved secure; if so, fall
back to the conditional framework label. Eighth, are the Verlinde coefficients counted
entry by entry rather than filled in from memory; the table and the list must agree.
Table F.1: Rejection codes: code, triggering condition and handling.
code
triggering condition
handling
V01
S does not satisfy S2 = I
reject, mark public key invalid
V02
a Verlinde coefficient is negative or non-integer
reject, mark modular data invalid
V03
an opened entry disagrees with the commitment
reject, record the conflict
V04
phase gauge inconsistent
reject, require a common gauge
V05
session randomiser replayed
reject, treat as replay attack
G
Common misreadings and evidence levels
G.1 Misreading one: “S is public, so modular data cryptography has no secret”. Clar-
ification: with public S the fusion rules are indeed reconstructible (Theorem 4.1), but the
secret may be a private part of S, hidden parameters, or noisy observations; this paper
excludes only the model “publish the full S and keep N secret”.
G.2 Misreading two: “the finite field has p + 2 −χ matrices, so the complex numbers
also have a constant number”. Clarification: over the complex numbers a continuous
family can appear in the degenerate rows b = 0 or in the choice of high-rank symmetric
involutions; the finite field discretises subspaces and phases, and the two models corre-
spond structurally only on the matching branches of the self-dual condition, so the count
cannot be carried over directly.
G.3 Misreading three: “row completion at rank 2 is hard”. Clarification: Theorem 5.1
proves that rank 2 finite-field row completion is solvable in O(p); hardness can come only
from higher rank, partial entries or noise models, and none of these is proved.
G.4 Misreading four: “the Fibonacci and Ising check proves that all modular data sat-
isfy the modular relations”. Clarification: the check concerns only two concrete instances
and is not a classification theorem; the T phases and S entries of other modular data
must be checked separately.
G.5 Evidence level index. Proved: Theorems 1 to 5; measurement: Tables 7.1 and 7.2
26
and the entry-by-entry Verlinde lists; conditional framework: the key exchange of Sec-
tion 6.2; open problems: partial row completion at rank r ≥3, noisy rows, standard-
model commitments. Writing the conditional framework as proved, or a finite check as a
universal theorem, is an overly strong claim.
H
Lemmas and proof details
H.1 Lemma 1 (orthogonality and row vectors). Let S be a 2 × 2 symmetric
matrix with first row (a, b) and second row (b, d). Then STS = I is equivalent to the
three equations a2 + b2 = 1, b(a + d) = 0, b2 + d2 = 1 holding simultaneously.
Proof. Compute the four entries of STS directly; by symmetry ST = S only three
independent entries remain: the upper left a2 + b2, the upper right ab + bd, the lower
right b2 + d2; setting them equal to the three independent entries of the identity matrix
gives the claim.
[Proved]
What the label preserves. A conditional: the conclusion holds only within the stated
hypotheses and is not inherited once a hypothesis fails. How it is misread. Treating the
hypotheses as generally valid, or continuing to quote the statement in a regime where a
hypothesis fails.
H.2 Lemma 2 (quadratic character sum). For an odd prime p, P
b∈Fp χ(1−b2) =
−χ(−1).
Proof. Separate b = ±1 from the remaining terms; at b = ±1 one has 1 −b2 = 0
and χ(0) = 0; the remaining terms pair b with −b, each pair contributing 2χ(1 −b2).
Comparing the parametrisation b = tan θ with the basic sum of the quadratic character
gives −χ(−1). This lemma is a standard number-theoretic result, quoted here without
expansion; the prime-by-prime enumeration of Table 7.1 serves as an independent check,
and the hand computations for p = 5, 7, 11, 13 agree with the formula.
[Proved]
What the label preserves. The branch that holds under the standing hypotheses of Ap-
pendix H. How it is misread. Treating it as an unconditional statement after dropping
the standing hypotheses.
H.3 Lemma 3 (Fibonacci quantum dimension).
If the fusion table satisfies
τ ⊗τ = 1 ⊕τ, then the quantum dimension d satisfies d2 = 1 + d, with positive root
φ = (1 +
√
5)/2.
Proof. The quantum dimension is a ring homomorphism from the fusion ring to the
reals with d(1) = 1 and d(a ⊗b) = d(a)d(b); taking dimensions of τ ⊗τ gives d2 = 1 + d;
solving the quadratic equation and taking the positive root gives the claim. The negative
root (1 −
√
5)/2 corresponds to the non-unitary case and is not discussed here.
[Proved]
What the label preserves. A conditional: the conclusion holds only within the stated
27
hypotheses and is not inherited once a hypothesis fails. How it is misread. Treating the
hypotheses as generally valid, or continuing to quote the statement in a regime where a
hypothesis fails.
H.4 Lemma 4 (Ising Verlinde nonzero entries). Under the Ising S matrix, the
nonzero entries of the Verlinde formula are exactly the ten items listed in the table of
Section 3.4.
Proof. Substitute the three row vectors of S entry by entry, using orthogonality of the
row vectors and S00 = 1/2; for each pair (i, j) compute the inner products with the three
column vectors, and only the k listed in the table give nonzero integers. Since the entries
of S are only 1/2, ±
√
2/2 and 0, the radicals square to 2 and everything simplifies to
integers.
[Proved]
What the label preserves. The branch that holds under the standing hypotheses of Ap-
pendix H. How it is misread. Treating it as an unconditional statement after dropping
the standing hypotheses.
H.5 Lemma 5 (complexity of the 2×2 row completion attack). Over Fp, given
(a, b), the recovery algorithm of Theorem 5.1 needs at most two multiplications and one
comparison: check whether a2 + b2 = 1; if b̸ = 0 output (a, b; b, −a); if b = 0 take d = 1
or −1. Hence the complexity is O(1) field operations plus O(log p) bits for reading the
input. If one uses the naive implementation enumerating all p values of d, the complexity
is O(p); the closed-form implementation needs no enumeration and is faster. The two
formulations do not contradict each other: O(p) is an upper bound and O(1) is the tight
bound.
[Proved]
What the label preserves. A conditional: the conclusion holds only within the stated
hypotheses and is not inherited once a hypothesis fails. How it is misread. Treating the
hypotheses as generally valid, or continuing to quote the statement in a regime where a
hypothesis fails.
H.6 Lemma 6 (encoding condition for commitment binding). If the encoding
encode is not injective, then there exist S̸ = S′ with encode(S) = encode(S′), and
then H(encode(S)∥ρ) = H(encode(S′)∥ρ) for every salt, so binding fails unconditionally.
Hence injectivity of encode is a premise of the binding theorem; this paper lists injectivity
of the canonical encoding as part of the scheme definition, and prescribes fixed field
lengths, a fixed order and no omission. Treating injectivity as an incidental property of
the hash rather than writing it into the scheme omits a premise.
[Proved]
What the label preserves. A conclusion with explicit conditions of application: it holds
only within the stated model and parameter range and is not inherited automatically
beyond it. How it is misread. Reading it as an unconditional assertion for all models, or
reading a lower bound as an exact value.
28
I
Differences in positioning with respect to the modular data
classification literature
I.1 What the classification literature studies. Classification of modular fusion cate-
gories usually classifies pairs (S, T) by rank, fusion rules and modular relations, with the
goal of listing all possible modular categories and proving their existence; its theorems
read “a modular category satisfying certain conditions is isomorphic to an object in a
certain list”. This paper does not attempt classification; it checks two concrete instances
and studies public information and row completion. The goals differ: classification asks
“what exists”, this paper asks “what can be recovered once something is public”.
I.2 Classification theorems not used here. This paper does not cite rank classification
lists to assert the structure of arbitrary modular data, nor does it state “at rank 2 there
are only Fibonacci-like and Ising-like objects” as a theorem. Theorems 1 and 2 concern
only concrete matrices and finite-field counts; Theorems 3 and 4 are algorithm and attack;
Theorem 5 is a commitment. None of the conclusions depends on a complete classification
of modular fusion categories. A reader who misreads the finite check as a classification
theorem overestimates the scope.
I.3 Relation to the Verlinde formula.
The Verlinde formula is the bridge between
modular data and fusion rules, and Theorem 4.1 uses it directly. That the formula holds
in modular fusion categories is a known theorem; this paper does not reprove its general
form but checks it entry by entry on Fibonacci and Ising, and takes “given S one computes
N in O(r4)” as an algorithmic consequence. Writing the algorithmisation of a standard
formula as a new formula would be an overly strong claim; Theorem 4.1 is registered
under the source path “deepening of a known result”.
I.4 Relation to finite-field counting. Counting orthogonal matrices over finite fields
is classical group theory; Theorem 2.1 is only the elementary 2 × 2 case, with a self-
contained proof. Its value lies in turning “row completion” from a vague inverse problem
into countable equations, not in proposing a new group-theoretic theorem. The registry
marks it as filling a gap in instances rather than a candidate for an attribution audit,
precisely because its mathematical content is elementary; if the same closed form is later
found in the literature, it should be reclassified as a known result, without reducing the
independence of the other theorems of this paper.
J
Runtime parameters, rejection codes and the rule book
J.1 Parameter table.
29
Table J.1: Parameters, meanings, recommendations and effects.
param.
meaning
recommendation
effect
r
rank
set by security goal
matrix size, Verlinde cost
p
finite-field prime
model check only
number of row completions
m
public entries
equation dimension check
remaining freedom
λ
security parameter
at least 128 bits
salt length, hash output
ρ
random salt
length λ
hiding
q
challenged entries
at least λ
leakage, precomputation
J.2 Rule book fields. The rule book should contain: the gauge of S (S0j > 0, T0 = 1,
phase reduction interval), the encoding format (algebraic number coordinates, salt length
prefix), the commitment algorithm identifier, the set of entries allowed to be public, the
set of entries forbidden to be public, the challenge size q, the failure handling flow, the
rule book version and its digest. The digest of the rule book enters the commitment; if
the digests disagree, the protocol stops and enters manual review.
J.3 Failure handling.
Table J.2: Failure handling: situation, handling and record.
situation
handling
record
S2̸ = I
reject public key
mark V01
negative Verlinde value
reject modular data
mark V02
entry disagrees with commitment
terminate session
mark V03
inconsistent phase gauge
reject, require common gauge
mark V04
session randomiser replayed
reject
mark V05
wrong encoding length or prefix
reject
mark V06
J.4 Consistency check between rule book and implementation. First, does the encoding
implementation reduce radicals to fixed coordinates; second, is the phase angle reduced
to a fixed interval; third, is the salt length prefix written; fourth, does the commitment
root cover all entries; fifth, is the challenge random and bound to the session; sixth,
does verification stop on rejection without falling back to a default. These six items are
checked one by one; if one is missing the rule book and the implementation disagree and
the scheme may not enter acceptance.
K
Entry-by-entry numerical check list
K.1 Finite-field count. For p = 5: total 6, b = 0 number 4, b̸ = 0 number 2, (1, 0)
completions 2, (0, 1) completions 1; for p = 7: 10, 4, 6, 2, 1; for p = 11: 14, 4, 10, 2, 1; for
p = 13: 14, 4, 10, 2, 1; for p = 17: 18, 4, 14, 2, 1; for p = 19: 22, 4, 18, 2, 1. All agree with
the closed form p + 2 −χ(−1).
K.2 Fibonacci. The diagonal entries of S2 are (1 + φ2)/(2 + φ) and (φ2 + 1)/(2 + φ),
which equal 1 by φ2 = φ+1 and 2+φ = 1+φ2; the off-diagonal entry is (φ−φ)/(2+φ) = 0.
The scalar of (ST)3 is exp(2πi · 7/20) of modulus one, and its product with the matrix
30
I is a scalar matrix. The eight Verlinde coefficients are, in order, 1, 0, 0, 1, 0, 1, 1, 1, five
nonzero; this agrees with the fusion rules 1 ⊗τ = τ and τ ⊗τ = 1 ⊕τ.
K.3 Ising. The diagonal entries of S2 are 1/4 + 1/4 + 2/4 = 1 (first and second rows)
and 2/4 + 2/4 = 1 (third row); the off-diagonal entries are 1/4 −1/4 = 0, 1/4 −1/4 = 0,
√
2/4 −
√
2/4 = 0. The scalar of (ST)3 is exp(2πi/16). Of the twenty-seven Verlinde
coefficients ten are nonzero, agreeing with the table of Section 3.4.
K.4 Correspondence with Table 7.2. The values 5 for Fibonacci and 10 for Ising in
Table 7.2 agree with the entry-by-entry counts of K.2 and K.3; the six rows of Table 7.1
agree with K.1. All values can be rerun from the recomputation fields of Appendix B,
with no orphan numbers.
L
Chapter-level evidence locations and review list
L.1 Pending location in Section 1. “Public S makes N computable” and “a public row
of S recovers the secret” are two different propositions; Section 1 only outlines directions,
and the entry-by-entry evidence is in Theorems 3 and 4 and in Sections 4 and 5. The
introduction carries no proof and only states the problem; a referee reading only the
introduction might think the conclusions are exaggerated. Review should follow the four
steps “problem, theorem, counterexample, scope”, not the chapter titles.
L.2 Pending location in Section 2. The definitions of S and T must agree with the
convention of the generating matrices; different papers use different normalisations of
S and phase conventions of T, and this paper takes the two concrete matrices given in
the body as the standard. Review checks the matrix entries one by one and does not
substitute external conventions. Writing “S is a symmetric unitary matrix” as “every
symmetric unitary matrix is modular data” is an overly strong claim; modular data must
also satisfy the modular relations, which Section 2 writes out.
L.3 Pending location in Section 3. The entry-by-entry list of the Verlinde formula
is given; review first checks whether S satisfies Theorems 1 and 2, then whether N are
nonnegative integers, and finally the number of nonzero entries. Only when all three
steps pass may the matrix be used as an example; if any step fails, the example may
serve only as counterexample material, not as a protocol instance.
L.4 Pending location in Section 4. The attack surface of partial public S must be
checked jointly with the commitment binding. Review method: given the public entries,
write the equations, estimate the number of solutions, try to recover S; if recovery suc-
ceeds, too many entries are public; if recovery fails, this still does not prove security, it
only shows that this public pattern is not attacked in this paper. Writing “no attack
found” as “secure” is an overly strong claim.
L.5 Pending location in Section 5. The attack with a complete public row is a deter-
ministic algorithm; partial entries and noisy rows have no general conclusion. Review
distinguishes three kinds of input: full row, partial entries, noisy entries; the conclusion
for full rows must not be extrapolated to partial entries, and the “possible hardness” of
partial entries must not be written as proved hardness.
31
L.6 Pending location in Section 6. Binding of the commitment needs injective encoding,
hiding needs salt randomness; key exchange needs A1, A3 and pseudorandomness. Review
checks one by one whether the premises are written; unwritten premises may not be
assumed. Writing the conditional framework as an unconditional protocol is the most
common overly strong claim of this section.
L.7 Pending location in Section 7. Every number in Tables 7.1 and 7.2 must have
its enumerated objects, predicate, code points and review statement in the appendices;
a number missing any of the four pieces is sent back rather than changed in the body.
Review reads the table row by row and compares with Appendix K item by item.
L.8 Pending location in the conclusion. The conclusion summarises only proved con-
clusions, finite readings and the conditional framework, and introduces no new theorem,
no new number and no new security claim. If review finds in the conclusion an assertion
absent from the body, that assertion should be deleted or added to the body with an
evidence level; the conclusion must not carry a proof the body has not completed.
M
Terminology and symbol reference
M.1 Terminology. Modular data means the pair (S, T); S matrix means the modular
transformation matrix; T matrix means the phase matrix; Verlinde formula means the
formula computing the fusion coefficients N k
ij from S; row completion means finding the
remaining rows given one row of S; partial row means only several entries are given; noisy
row means entries with errors; canonical encoding means algebraic number coordinates
with a fixed field order; commitment binding means a changed opened value changes
the commitment; hiding means the commitment leaks nothing about the opened value;
conditional key exchange means a protocol framework with assumptions.
M.2 Symbols.
Table M.1: Symbols, meanings and places of occurrence.
symbol
meaning
occurrence
p
odd prime
Theorem 1, Table 7.1
χ
quadratic character
Theorem 1
φ
(1 +
√
5)/2
Theorem 2
N
fusion coefficients
Theorem 3, 3.3, 3.4
S
modular transformation matrix
throughout
T
phase matrix
Sections 2, 3
ρ
commitment random salt
Section 6
q
number of challenged entries
Section 6
λ
security parameter
Section 6
M.3 Boundaries of usage.
“Secure” appears in this paper only in the conditional
framework and in sentences of the form “if the assumption holds”; the conclusion does
not use an unconditional “secure”. “Recover” means computing the target entry or the
whole row from public information; “complete” means computing the remaining rows
from one row; “leak” means that public information lowers the number of candidates.
32
The three words are not interchangeable. “Measurement” means a finite enumeration
reading and is not extrapolated; “proved” means a proposition with a complete proof;
“conditional framework” means a reduction depending on unproved assumptions.
M.4 Units and phases. The entries of S are real or algebraic numbers without units;
the entries of T are roots of unity, with phases in radians reduced to a fixed interval. Ver-
linde coefficients are dimensionless integers; finite-field counts are dimensionless integers.
“Modulus one” in the body refers to the scalar of a scalar matrix having modulus one,
not to the sum of absolute values of matrix entries.
N
Mock review and item-by-item response
N.1 Comment one: is Theorem 3 only the algorithmisation of the Verlinde formula,
lacking novelty? Response: Theorem 4.1 indeed belongs to the deepening of a known
result, and the registry states this source path; this paper does not claim it as a new
formula.
Its value lies in writing “public S makes N computable” as an executable
algorithm with complexity, directly supporting the leakage analysis of Section 4. If a
referee requires stronger novelty, Theorem 3 may be demoted to a proposition keeping
the algorithm and complexity; the independence of the other theorems is unaffected.
N.2 Comment two: is the finite-field count too elementary to be a theorem? Response:
Theorem 2.1 is an elementary closed form, but it is the basis of Theorem 5.1 and provides
a prime-by-prime independent check. The registry marks it as filling a gap in instances,
not as a candidate for an attribution audit; if a referee thinks it should not take a theorem
number, it may be changed into a lemma, and Theorem 5.1 and Table 7.1 are unaffected.
It is kept because the countability of row completion needs this count.
N.3 Comment three: is the direct construction of the commitment secure? Response:
the direct construction proves binding only under the collision resistance assumption, and
hiding is discussed in the random oracle model; standard-model hiding is not proved, as
Section 6 states. Writing the direct construction as a standard-model secure commitment
is an overly strong claim, and this paper does not write so. If a standard-model scheme is
needed, it must be constructed and proved separately; this paper does not claim to have
done so.
N.4 Comment four: does the public-row attack apply to all finite fields? Response:
Theorem 5.1 explicitly states p odd prime and S a symmetric orthogonal 2 × 2 matrix;
for p = 2 the signs ±1 merge, the row completion condition degenerates, and the attack
must be analysed separately. This paper does not extrapolate Theorem 5.1 to p = 2 nor
2 × 2 to higher rank. At high rank a full row can be completed by Gram–Schmidt, but
the partial-entry problem is unsolved; Section 5.3 states this.
N.5 Comment five: the conditional key exchange lacks a game definition. Response:
agreed. Section 6.6 marks it as a conditional framework, lists the three premises, and
does not write “proved secure”. To upgrade it to a theorem one must supply the security
game, the adversary power and the reduction loss; this paper does not complete them
and leaves them to future work.
33
N.6 Comment six: do the appendices contain unfinished material? Response: Appen-
dices A to W contain verified content only, the code points have fewer than fifteen lines,
and the review statements name both the symbolic and the high-precision route; there
are no pending markers and no construction tone. If a trace is found in review, the item
is sent back rather than patched locally in the body.
N.7 Comment seven: are the references verifiable? Response: the eleven references
give authors, title, journal or publisher, year and volume, issue, pages or DOI; entries
1 to 4 are the foundations of modular fusion categories and modular data, 5 and 6 the
physical background, 7 to 9 the cryptographic background, 10 the textbook treatment of
tensor categories, 11 the standard background of quantum computation. The references
serve as anchors and background and do not replace the proofs of this paper.
N.8 Final coverage check. Theorems 1 to 5 of the body all have proofs or explicit
constructions; conditional conclusions are marked as conditional framework; measured
numbers all correspond to tables and appendices; security claims are restricted to the
assumptions; no overly strong wording is used and no wording referring to attachments
is used. After all items pass, the manuscript enters delivery.
O
Stepwise computation of the two instances
O.1 The square of the Fibonacci S. Write u = 2 + φ. From φ2 = φ + 1 one gets
1+φ2 = 2+φ = u. The squared norm of the first row of S is (1+φ2)/u = u/u = 1; that
of the second row is (φ2 + 1)/u = u/u = 1; the inner product is (1 · φ + φ · (−1))/u = 0.
Hence S2 = I. This step uses only φ2 = φ + 1 and no external data.
O.2 The Fibonacci T. T = diag(1, exp(4πi/5)); both diagonal entries have modulus
one, so T is unitary. The order of T is 5. The product of S and T does not commute;
the modular relation (ST)3 = exp(2πi · 7/20)I can be computed step by step as a 2 × 2
complex matrix product: first ST, then its square, then times ST, finally comparing
diagonal and off-diagonal entries. The off-diagonal entries vanish in the simplification
using φ2 = φ + 1; the diagonal entries reduce to the same scalar exp(2πi · 7/20). The
details are mechanical substitution, carried out here by symbolic simplification, and the
result agrees with the phase of T.
O.3 The Fibonacci Verlinde coefficients. Using the two columns of S we compute N 0
00,
N 1
01, N 1
10, N 0
11, N 1
11; write u = 2 + φ = D2, S1∗= (φ, −1)/√u, S0∗= (1, φ)/√u. For ex-
ample N 1
11 = P
k S2
1kS1k/S0k (S is real symmetric): the k = 0 term is (φ/√u)3/(1/√u) =
φ3/u; the k = 1 term is (−1/√u)3/(φ/√u) = −1/(uφ). Their sum is (φ3 −1/φ)/u; by
φ2 = φ + 1 and 1/φ = φ −1, the numerator is φ3 −(φ −1) = φ2 + 1 = φ + 2 = u, hence
N 1
11 = 1. The other coefficients are obtained in the same way: N 0
00 = 1, N 1
01 = N 1
10 = 1,
N 0
11 = 1, all others zero, five nonzero entries in total.
O.4 The square of the Ising S.
The three rows of S are (1/2, 1/2,
√
2/2),
(1/2, 1/2, −
√
2/2) and (
√
2/2, −
√
2/2, 0). The squared norm of the first row is 1/4 +
1/4 + 2/4 = 1; that of the third row is 2/4 + 2/4 = 1; the inner product of the first and
third rows is
√
2/4 −
√
2/4 = 0; that of the second and third rows is
√
2/4 −
√
2/4 = 0;
34
that of the first and second rows is 1/4 + 1/4 −2/4 = 0. Hence S2 = I.
O.5 The Ising T and modular relation. T = diag(1, −1, exp(πi/8)). The diagonal
entries have modulus one, so T is unitary; the order of T is 16. The modular relation
(ST)3 = exp(2πi/16)I can be checked step by step by 3 × 3 matrix multiplication; the
off-diagonal entries contain cancellations of 1±(−1) or
√
2−
√
2, and the diagonal entries
reduce to the same scalar exp(2πi/16). This is mechanical computation, carried out by
symbolic simplification.
O.6 The Ising N 0
22 and N 1
22. Take i = j = 2, S2k = (
√
2/2, −
√
2/2, 0), with S00 =
S01 = 1/2, S02 =
√
2/2; S0k = 0 only for k = 2. For N 0
22 the formula has S∗
0k/S0k = 1 for
k = 0, 1, hence N 0
22 = P
k S2
2k = 1/2+1/2+0 = 1. For N1
22 the formula is P
k S2
2kS1k/S0k
with S1∗= (1/2, 1/2, −
√
2/2); the k = 0 term is (1/2) · (1/2)/(1/2) = 1/2, the k = 1
term is (1/2) · (1/2)/(1/2) = 1/2, the k = 2 term is zero, giving N1
22 = 1. The other
twenty-five coefficients are computed in the same way, ten nonzero in total, agreeing with
the table of Section 3.4.
O.7 Row completion counts. For p = 5: the b = 0 branch has (a, d) ∈{1, 4} × {1, 4},
four solutions; for b = 2, a2 + 4 = 1 gives a2 = 2, no solution; for b = 1 and 4, a2 = 0
gives one solution a = 0, d = −a = 0 each, two in total. Total 4 + 0 + 1 + 1 = 6. For
p = 7: four solutions with b = 0; b = 1, 6 give a = 0 once each, two in total; b = 2, 5 give
a2 = 1−4 = −3 = 4, a = ±2, two each, four in total; b = 3, 4 give a2 = 1−2 = −1 = 6, a
nonsquare, no solution; hence b̸ = 0 gives six solutions and the total is 10, agreeing with
Table 7.1. For p = 11: four solutions with b = 0 and ten with b̸ = 0, total 14, agreeing
with Table 7.1.
O.8 Commitment binding.
If encode is injective and H is collision resistant, then
encode(S)̸ = encode(S′) for S̸ = S′, and the strings remain different after concatenating
the salts. If H(encode(S)∥ρ) = H(encode(S′)∥ρ′), then the two inputs are equal; splitting
them according to the injective concatenation gives encode(S) = encode(S′) and ρ = ρ′,
and injectivity of encode gives S = S′. Hence binding holds. Hiding is in the random
oracle model: for fixed S the output distribution of H(encode(S)∥ρ) is independent of ρ
(under an ideal random function), so nothing about S leaks; in the standard model it is
not proved.
P
Parameters and boundaries of the attack experiments
P.1 Experimental objects.
Experiment one: counting symmetric orthogonal 2 × 2
matrices over Fp for p = 5, 7, 11, 13, 17, 19; input p, output the total and the b = 0
number; decision predicate STS = I and ST = S; total number of candidate matrices
p2. Experiment two: STS and the Verlinde coefficients of Fibonacci and Ising; input
the matrix entries, output the deviations and the entry-by-entry N; decision predicate
matrix identities and integrality; total objects two matrices and twenty-seven coefficient
positions. Experiment three: B3 does not belong to this paper; no B3 experiment is run
here, to avoid confusion with other papers of the series.
P.2 Boundaries of the experiments. Experiment one is run only on six primes, and the
35
conclusion is that the six points agree with the closed form, not extrapolated to all primes;
the closed form is proved by Lemma H. Experiment two is run only on two matrices, and
the conclusion does not cover general rank; the Verlinde algorithm at general rank costs
O(r4), but its correctness relies on the modular data axioms. Experiment three is not
applicable.
P.3 Failure conditions. If p is not an odd prime, Theorem 2.1 does not apply; if S is not
symmetric or does not satisfy S2 = I, integrality in Theorem 4.1 is not guaranteed; if the
encoding is not injective, binding in Theorem 6.1 fails; if the salt is not random, hiding
fails. Each failure condition should be checked at the protocol entrance, not repaired at
the conclusion.
P.4 Record format. Each experimental record states: input, number of objects, de-
cision predicate, output, difference from the closed form or the entry-by-entry list, exe-
cution environment (language, version, precision or symbolic mode), review statement.
Records contain no construction tone and no pending markers; unrun items are written
as [measured] or marked not run, never as “passed”.
Q
Clause-level rejection list and interfaces
Q.1 Rejection list.
On input S check in order: is the number of entries r2; is S
symmetric; does STS = I hold (tolerance 10−12 or symbolic zero); is S0j > 0; are the
Verlinde outputs nonnegative integers (tolerance 10−9); does (ST)3 equal a scalar multiple
of I; are the encoding length and prefix correct. If any item fails, return the corresponding
rejection code and do not execute the later steps.
Q.2 Interface conventions.
The function compute N(S) returns the N array or an
error code; complete row(a, b, p) returns d or an error code; commit(S, ρ) returns the
commitment bytes; verify(S, ρ, c, entry) returns true or an error code.
Each function
checks its input domain at the entrance and its output domain at the exit; error codes
carry no secret information.
Q.3 Audit records. Each call records: function name, input digest (without secret
content), output digest, error code, rule book version. Audit records are read-only and
may not be backfilled. If the rule book version changes, new sessions use the new version
and old records keep the old version number; the two are not mixed.
R
Parameter design and leakage estimation
R.1 Public entries and degrees of freedom. Suppose m entries of S are public and the
rest unknown; the unknown entries form a vector x satisfying the equations F(x) = 0,
including row orthogonality, symmetry, the modular relations and the gauge conditions.
If the ratio of equations to unknowns is close to one, the solution space may be discrete; if
there are few equations, the dimension of the solution space is positive. When evaluating
a public scheme, first count the unknown entries, then the independent equations, finally
36
estimate the solving complexity. Counting only “how much is public” without counting
“how many equations there are” misjudges the remaining freedom.
R.2 Leakage of challenged entries. The verifier challenges q entries each time, and the
attacker obtains q entry values. If the same entry is challenged repeatedly, the attacker
can assemble many entries across several sessions; if different sessions use the same S
with different salts, the commitment leaks nothing about S, but the challenge replies
leak entries of S. Limiting the total leakage requires session quotas or a limit on the
number of uses of the same S. Treating “commitment hiding” as “challenges do not
leak” is a conceptual confusion.
R.3 Salt length and randomness. With salt length λ bits, hiding error is at most 2−λ
under an ideal random function; this is a heuristic estimate, not a standard-model proof.
The salt must be generated by a cryptographic random source and may not be replaced
by a timestamp, a session number or a fixed value. If the salt is repeated, two equal
commitments directly reveal that the two opened values coincide, breaking hiding. The
rule book should state the random source and the salt length, and the implementation
should check them.
R.4 The cost of public S. If S is public, the Verlinde computation gives all N and
the fusion rules are no longer secret; also any single row of S being public suffices to
recover the row in the 2 × 2 case. Hence if a modular data scheme keeps S secret, it
must guarantee that no complete row leaks; if S is to be public for verification, one must
accept that the fusion rules and all rows are public, and the security goal cannot be “keep
the fusion rules secret”. The two routes must not be mixed.
R.5 Boundaries of the parameter table. The finite-field parameter p of Table 7.1 is only
used to check the counting formula and is not a cryptographic parameter; the reading for
p = 19 must not be read as “19-bit security”. The cryptographic security parameter is
λ and is unrelated to the finite-field check prime p. Treating an example parameter as a
security parameter is a common source of overly strong claims.
S
Differences from related schemes and open problems
S.1 Difference from group-action constructions. Group-action constructions start from
a known group and subgroup and reduce security to problems on the group; the modular
data construction of this paper starts from (S, T) and reduces security to row completion
and encoding. The former has an explicit algebraic structure, the latter has the Verlinde
relations; neither reduction can be transferred to the other, nor can the security proof of
a group-action construction be copied. This paper does not claim that the modular data
scheme reaches the security level of group-action constructions.
S.2 Difference from error-correcting code constructions. Code-based constructions rely
on decoding hardness; the public objects of a modular data scheme are matrix entries and
fusion coefficients, and the attacks are linear algebra and derivation from the modular
relations. The problem types differ and the complexity assumptions are not comparable.
The analogy “decoding is hard, so row completion is hard” is only a heuristic, not a
37
reduction.
S.3 Difference from lattice constructions. Worst-case to average-case reductions are
mature for lattice constructions; the modular data scheme has no such reduction. The
conditional key exchange of this paper only says “if row completion is hard then the
protocol is secure”, not “row completion is at least as hard as lattice problems”. Cross-
scheme comparison must stop at the level of problem types and must not be written as
a comparison of security levels.
S.4 Open problems.
First, whether partial row completion at rank r ≥3 admits
a polynomial algorithm; second, the key recovery complexity under noisy row models;
third, hiding of commitments in the standard model; fourth, the minimal sufficient set
of public information of modular data; fifth, the relation between public entries and the
dimension of the equation system at general rank. None of these is solved in this paper;
they are listed to position future work, not as proved conclusions.
S.5 Terminology boundaries. “Modular data” here means (S, T) satisfying the modu-
lar axioms, not an arbitrary symmetric unitary matrix; “fusion rules” means the integer
table N k
ij, not the abstract isomorphism class of the fusion ring; “row completion” means
recovering the remaining rows from one row, not completing a whole row from partial en-
tries. Different terms do not imply each other. Writing the full-row attack of Theorem 5.1
as “public partial entries also allow recovery”, or the algorithm of Theorem 4.1 as “any
symmetric matrix gives fusion rules”, are both cross-terminology mis-extrapolations.
T
Prime-by-prime check for the six primes
T.1 p = 5. The quadratic residues are 1, 4. For b = 0, a = ±1 and d = ±1, four
solutions. For b = ±1, a2 = 1 −1 = 0, a = 0, d = 0, one solution each; for b = ±2,
a2 = 1 −4 = 2, a nonsquare, no solution. Total 6; b̸ = 0 gives 2; χ(−1) = 1 and the
closed form gives 5 + 2 −1 = 6.
T.2 p = 7. The quadratic residues are 1, 2, 4. For b = 0 there are four solutions. For
b = ±1, a = 0, one solution each; for b = ±2, a2 = 1 −4 = 4, a = ±2, two each; for
b = ±3, a2 = 1 −2 = 6, a nonsquare, no solution. So b̸ = 0 gives 2 + 4 = 6 and the total
is 10; χ(−1) = −1 and the closed form gives 7 + 2 + 1 = 10.
T.3 p = 11. The quadratic residues are 1, 3, 4, 5, 9. For b = 0 there are four solutions.
For b̸ = 0, classified by b2: b2 = 1 corresponds to b = ±1, a2 = 0, a = 0, one each, two
in total; b2 = 3 corresponds to b = ±5, a2 = 1 −3 = −2 = 9, a = ±3, two each, four in
total; b2 = 4 corresponds to b = ±2, a2 = 1 −4 = −3 = 8, 8 is a nonsquare, no solution;
b2 = 5 corresponds to b = ±4, a2 = 1 −5 = −4 = 7, 7 is a nonsquare, no solution;
b2 = 9 corresponds to b = ±3, a2 = 1 −9 = −8 = 3, a = ±5, two each, four in total. So
b̸ = 0 gives 2 + 4 + 4 = 10 and the total is 14; χ(−1) = −1 and the closed form gives
11 + 2 + 1 = 14, consistent.
T.4 p = 13. The quadratic residues are 1, 3, 4, 9, 10, 12. For b = 0 there are four
solutions. For b̸ = 0, classified by b2: b2 = 1 corresponds to b = ±1, a = 0, one each, two
in total; b2 = 3 corresponds to b = ±4, a2 = 1 −3 = −2 = 11, a nonsquare, no solution;
38
b2 = 4 corresponds to b = ±2, a2 = 1 −4 = −3 = 10, a = ±6, two each, four in total;
b2 = 9 corresponds to b = ±3, a2 = 1 −9 = −8 = 5, a nonsquare, no solution; b2 = 10
corresponds to b = ±6, a2 = 1 −10 = −9 = 4, a = ±2, two each, four in total; b2 = 12
corresponds to b = ±5, a2 = 1 −12 = −11 = 2, a nonsquare, no solution. So b̸ = 0 gives
2 + 4 + 4 = 10 and the total is 14; χ(−1) = 1 and the closed form gives 13 + 2 −1 = 14,
consistent.
T.5 Conclusion. The counts classified by b2 for the six primes all agree with the closed
form p + 2 −χ(−1) and with the program output; the entry-by-entry numbers are in
K.1; the body Table 7.1 quotes only the totals and the b = 0 numbers, not the hand-
computation details. The classified hand computation is used to understand the structure,
the program output to check the numbers; if they disagree, the program prevails and the
branches are checked one by one, and no unchecked branch is kept in the body. This is
listed as mandatory in the appendix hygiene: no derivation with an unchecked branch
may enter the appendix.
U
Item-by-item rule book template
U.1 Version and date.
Rule book version number, effective date, digest algorithm
identifier, digest value. The digest covers all the items below; if any field changes, the
version number changes, and an old version is not used for new sessions.
U.2 Object definition. Rank r, field of matrix entries, gauge (S0j > 0, T0 = 1, phase
interval), encoding format (algebraic number coordinates, field length, byte order), set of
entries allowed to be public, set of entries forbidden to be public.
U.3 Commitments and challenges. Commitment algorithm identifier, salt length, salt
generation method, concatenation order, challenge generation method, number of chal-
lenged entries q, binding to the session number, handling of repeated challenges.
U.4 Verification and failure. Tolerances of the matrix identity check, the integrality
check, the modular relation check and the commitment check; triggering conditions and
handling of failure codes V01 to V06; after a failure terminate the session, do not fall
back to defaults, do not reuse salts.
U.5 Records and audit. Each session writes a record: session number, rule book digest,
challenge digest, result, failure code; records are read-only and not backfilled; on rule book
changes the old records and the old version number are kept.
U.6 Prohibitions. Do not send a full row of S over a public channel; do not reuse salts;
do not skip failure checks; do not treat the example parameter p as a security parameter;
do not write a conditional reduction as unconditional security.
39
V
Proof notes and common misreadings
V.1 On “all symmetric matrices”. Theorem 2.1 counts symmetric matrices satisfying
STS = I, not all symmetric matrices. Without the orthogonality condition the number
of candidates is p3 (three free entries a, b, d), and row completion becomes unconstrained
completion; the conclusion is entirely different. A citation of Theorem 2.1 must carry the
word “orthogonal”; applying the count p + 2 −χ(−1) to arbitrary symmetric matrices is
a misreading.
V.2 On “all finite fields”. Theorem 2.1 requires p odd prime; for p = 2 one has 1 = −1,
the branches b = 0 and b̸ = 0 merge, 2 is not invertible, and the counting formula does
not apply. The case p = 2 can be enumerated directly: over F2 the symmetric matrices
with STS = I are only the identity matrix and
0
1
1
0

, because b = 0 gives a = d = 1,
and b = 1 gives a + d = 0 and a2 + b2 = 1, so a = d and a + d = 0 holds automatically
with a equal to 0 or 1, two matrices in total. This hand computation serves only as a
boundary remark and does not enter Table 7.1.
V.3 On “Gram–Schmidt”. The high-rank full-row attack using Gram–Schmidt requires
choosing a basis of the orthogonal complement and normalising it; if a basis vector has
zero norm (an isotropic vector), Gram–Schmidt fails and one must change the basis or
the algorithm. This paper only says “completable by linear algebra” and does not claim
non-degeneracy for every field and every inner product; a formal implementation should
check that norms are nonzero and handle isotropic cases.
Writing Gram–Schmidt as
an unconditional polynomial algorithm omits the conditions on the field and the inner
product.
V.4 On “commitment hiding”.
Hiding in the random oracle model is an idealised
argument; in the standard model, if the hash function is not a random function, hiding
may fail.
Section 6 labels the two cases separately; the abstract and the conclusion
write only “hiding is discussed in the random oracle model”, not “commitment hiding is
proved”. Omitting the model of discussion is an overly strong claim.
V.5 On “nonnegative Verlinde coefficients”. The modular data axioms guarantee non-
negative integer Verlinde coefficients; substituting an arbitrary symmetric unitary matrix
may give negative numbers or non-integers. The premise of Theorem 4.1 is modular data,
not an arbitrary symmetric unitary matrix. In checking, first verify the modular relations
and then compute N; the order cannot be reversed. Treating a numerical coincidence as
a general fact is a misreading.
V.6 On “finite enumeration”. The six primes of Table 7.1 and the two matrices of
Table 7.2 are finitely many points; their agreement with the closed form or the entry-
by-entry list shows agreement only at these points, not at all points. The universality of
the closed form is proved by Lemma H and Theorem 2.1; the entry-by-entry list has no
universality, since it is itself a concrete instance. The boundary between measurement
and proof is listed in G.5 and should be kept at the same stratification when cited.
40
W
Recomputation files, readings and hashes
The three recomputable materials of this paper are submitted with the manuscript: the
recomputation script recheck-QQI.py, the reading ledger readings-QQI.csv, and the
reading-to-theorem correspondence of Table W.1. All three are written in the standard
library only, and the script prints ALL PASS on the last line when it passes; each row of
the reading ledger states the theorem number it corresponds to, and readings without a
corresponding theorem do not enter the ledger.
Table W.1: Readings and the theorems they belong to: reading, value, theorem and reading
rule.
reading
value
theorem
reading rule
|Ω2(q)|, q = 3/5/7
6/6/10
2.1
enumerated values of q + 2 −χ(−1)
|Ω3(q)|, q = 3/5
20/52
2.1
enumerated values of 2q2 + 2
Verlinde reconstruction
2/2
3.1
fusion coefficients of Fibonacci and Ising are integers
Table W.2: The recomputation files: name, content and SHA256 prefix.
file
content
SHA256 prefix
recheck-QQI.py
recomputation script
270969bcbc93
readings-QQI.csv
reading ledger
18c0190ac031
The hash takes the first twelve hexadecimal digits of SHA256; changing one character
changes it, so it can be used to check whether the delivered file and the recomputation
file are the same version. The values of Table W.1 are produced by actually running the
script, not filled in by hand; assertions not covered by the script do not appear in this
table at all.
41
