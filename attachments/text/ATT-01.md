Rigid Fusion Cryptography A - A Public-Key Model
Based on Partial Observations of Fusion Tables and
Rigidity Certificates
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 24, 2026
Abstract
The fusion rules of a fusion category are described by a family of nonnegative integer
structure constants Nk
ij, and Ocneanu rigidity states that once the fusion rules are
given, there are only finitely many systems of F-symbols satisfying the pentagon
and triangle equations. This paper does not take this rigidity directly as a proved
cryptographic hardness; it turns it into a testable finite model: on the class of
commutative, multiplicity-free, self-dual fusion tables we define partial observations,
the completion decision problem, rigidity certificates and a commitment scheme,
and we prove five statements. The first is a search-to-decision self-reduction for the
completion problem: if completion can be decided in time T(r), then a solution can
be found in time O(r3(T(r)+r4)). The second is binding of the commitment scheme
and its hiding in the random oracle model, the former reduced to collision resistance
and the latter following directly from the uniformity of the random salt. The third
is a finite rigidity search bound: given rank r and a partial observation, there
are at most 2r3 completing tables, and checking associativity table by table takes
exponential time. The fourth is a negative statement: in the model where the public
key is determined only by the structure of the fusion table and the private key is a
single simple-object label, if the table admits a nontrivial automorphism transitive
on the nonunit objects, then no single-label scheme satisfies perfect correctness, key
hiding and soundness simultaneously. At the end we give a calibrating enumeration
for the associativity of cyclic group tables and for the S3 representation fusion table;
every closed form agrees item by item with the brute-force enumeration.
Keywords: fusion tables; Ocneanu rigidity; commitment schemes; completion problem;
self-reduction; impossibility results
Introduction
Constructions of public key cryptography usually start from a class of computational
problems: integer factorization, discrete logarithms, shortest vectors in lattices, decoding
1
of codes. Fusion categories provide another kind of object: finitely many simple objects
together with a set of integer fusion coefficients satisfying a unit, commutativity, duality
and associativity.
The theorem of Ocneanu rigidity states that once the fusion rules
are fixed, the systems of F-symbols compatible with them are finite in number up to
gauge equivalence; this means that the monoidal structure of a fusion category has no
continuous free parameter, and that one cannot generate an infinite family of keys by
tuning real parameters.
This point is both attractive and dangerous. It is attractive because, if the public key
exposes only part of the fusion table while the full table or the F-symbols serve as the
private key, an attacker faces a finite but huge algebraic constraint system which might
be a more suitable post-quantum candidate than integer factorization. It is dangerous
because finiteness by itself is not hardness: writing “satisfying the pentagon equation
is NP-hard” and then reading NP-hardness as cryptographic security is a conceptual
jump. The aim of this paper is to separate the part that can be proved from the part
that remains an assumption. The provable part contains the self-reduction structure of
the completion problem, the binding and hiding of the commitment scheme, the finite
search bound, and the impossibility of single-label schemes when the fusion table has a
nontrivial automorphism. The part that remains an assumption is an explicit “fusion
table completion hardness assumption”, which appears only as a condition for protocol
security and is not presented as a theorem.
The model of this paper is restricted to commutative, multiplicity-free fusion tables:
the structure constants N k
ij take values in {0, 1}, the unit is the object numbered 0, the
product is commutative, and associativity holds for all quadruples. This restriction is not
a classification claim about general fusion categories; it only gives the finite enumeration
and the dual-implementation cross-check a definite boundary. Outside this restriction,
for instance noncommutative fusion rings, fusion rules with multiplicities larger than one,
or objects of noninteger dimension, we claim nothing.
The paper is organized as follows. Section 1 defines fusion tables, partial observations
and the completion problem. Section 2 states five theorems and gives their proofs. Section
3 combines the completion problem with the commitment scheme into an identification
protocol and states the security boundary. Section 4 gives the finite enumeration for
cyclic groups and for S3. Section 5 discusses attacks and parameter choices. Section
6 locates the work in the literature. Appendices A to X give the registry of theorems,
the four-piece enumeration package, the recomputation record, the symbol table, proof
completions and the protocol checklists.
1
Fusion tables and partial observations
1.1
Commutative multiplicity-free fusion tables
Let I be a finite set, |I| = r, and fix an element 0 ∈I. A commutative multiplicity-free
fusion table is a function N : I × I × I →{0, 1} satisfying the following four axioms.
Unit axiom: for all j, k ∈I, N k
0j = 1 if and only if j = k.
2
Commutativity axiom: for all i, j, k, N k
ij = N k
ji.
Duality axiom: we consider only the self-dual case, that is, the conjugate of every object
i equals itself; then N k
ij = N j
ik for all i, j, k.
Associativity axiom: for all i, j, k, l ∈I,
X
m∈I
N m
ij N l
mk =
X
m∈I
N m
jkN l
im.
In a fusion category, N k
ij is the multiplicity of k in the decomposition of the tensor
product of i and j. Commutativity corresponds to commutativity of the Grothendieck
ring of a braided fusion category; self-duality is an extra restriction of our model. We call
any N satisfying the four axioms a fusion table and the pair (I, 0, N) a table structure.
Two tables are isomorphic if there is a bijection π : I →I fixing 0 such that N π(k)
π(i)π(j) = N k
ij
for all triples.
It must be stressed that the associativity axiom is only a necessary condition for a
fusion category, not a sufficient one. A general fusion category further requires the F-
symbols to satisfy the pentagon and triangle equations and the gauge conditions. The
finite model of this paper checks associativity only at the level of the fusion table; wherever
F-symbols appear they are motivation and future work, not hypotheses of our theorems.
The price of this choice is weaker conclusions; its benefit is that every theorem can be
verified on explicitly defined finite objects.
1.2
Partial observations and the completion problem
Let S ⊆I × I × I be a public set of coordinates, called the observation set. A partial
observation is the restriction N|S of N to S. The completion problem Com(r, S, obs) asks
whether there exists a fusion table N with N|S = obs. The completion search problem
asks for the output of such an N, or the answer “none” if none exists.
In cryptographic applications the choice of S determines how much information is
public. If S is empty, the public information contains no structure constant and the
private key is the whole table; if S is all coordinates, the table is completely public and
the private key has no content; only the intermediate case can contain a secret. We do
not assume that S is chosen at random; it is treated as a public protocol parameter, and
the results are proved for every S. This avoids treating “the attacker does not know S”
as security by obscurity.
1.3
Rigidity certificates and canonical forms
Given a fusion table N, its rigidity certificate is the triple cert(N) = (r, S, obs) with
obs = N|S, together with a canonically encoded copy of the full table N. Verification of
a certificate has two steps: first, check that N satisfies the unit, commutativity, duality
and associativity axioms; second, check that N agrees with obs on S. If both steps pass,
the certificate is valid. The verification time is governed by r and |S|: the associativity
check runs over r4 quadruples, each requiring two sums of length r, so the time is O(r5);
this is negligible for small r and requires sparsification or algebraization for large r.
The canonical form problem is hard in general fusion categories: deciding whether
3
two tables are isomorphic requires running over r! permutations. We make no general
algorithmic claim about the isomorphism problem; only in the finite enumeration for
r ≤3 do we test all permutations by brute force. For the cryptographic protocol the
labels are fixed in advance by the participants and do not depend on an isomorphism
decision; this avoids smuggling graph-isomorphism-style hardness into the security proof.
1.4
Axioms and hardness assumptions
The proofs of this paper rely only on two standard cryptographic assumptions and one
explicit hardness assumption.
Axiom A1: the hash function H is collision resistant; in the random oracle model H is
treated as a random function.
Axiom A2: the random salt in a commitment has length at least the security parameter
λ and is drawn from a uniform distribution unpredictable to the attacker.
Assumption A3 (fusion table completion assumption): for the pair (r, S) selected by the
protocol, there is no uniform algorithm running in time below the bound corresponding to
the security parameter that solves the search version of Com(r, S, obs) with nonnegligible
advantage.
A3 is a conditional assumption, not a theorem. Every protocol security statement
in this paper explicitly says “under A1 and A3”; no sentence claiming post-quantum
security without a condition appears here.
1.5
Structural constraints on the design of the observation set
The observation set S is not the smaller the better. If S is empty, the commitment
leaks nothing about the table, but the verifier cannot distinguish a prover holding the
true table from a prover holding an arbitrary random string, and the protocol degenerates
into a mere commitment check; if S is too large, the attacker can complete the table
directly from the partial observation and the private key loses its secrecy. Three classes
of constraints govern the design of S. The first is the generation constraint: the full
multiplication row of a generator must not be placed in S, since in the cyclic group case
the whole table is determined by that row. The second is the closure constraint: if S
contains the products of some object with all objects, it should also contain the dual
coordinates, so that verifier and prover do not hold asymmetric information about the
same object. The third is the checking constraint: S need not contain the associativity
quadruples, but the verifier must run the completion check at the opening stage, otherwise
local forgeries pass the verification.
In our model the observation set and the challenge set are separate: S is public and
fixed, Q is chosen at random in each round by the verifier. The attacker knows S but does
not know Q in advance; this distinction makes “leakage through partial observation” and
“leakage through interactive opening” two independent lines of analysis. Merging the two
into one set would make it impossible to separate leakage by protocol design from leakage
by the verification process, and would deprive the challenge set of its randomness.
4
1.6
Distance from general fusion categories
The set of simple objects of a general fusion category need not be commutative, the
fusion coefficients may be integers larger than one, the duality need not be the iden-
tity, and the pentagon equation for F-symbols is a stronger constraint than associativity.
We restrict the model to commutative, multiplicity-free, self-dual tables for three rea-
sons: associativity is a necessary condition for a fusion table to be an associative algebra
structure and can be verified in polynomial time; multiplicity-freeness turns completion
into a binary search problem and makes exact counting bounds available; self-duality
reduces the duality axiom to a symmetry and lowers the enumeration dimension. These
restrictions make the conclusions clear, but they also mean that the theorems cannot be
transported directly to general fusion categories; a generalization would have to reprove
the self-reduction and the counting bound and to handle the pentagon constraint for
F-symbols.
2
Five theorems
Fusion table N: r3 coordinates
in {0, 1}
Observation set S
public, obs = N|S
free coordinates
m = r3 −|S| bits
at most 2m
candidate tables
unit, commutativity,
duality, associativity
valid table
or “none”
decision oracle D inside the self-reduction of Theorem 2.1
Figure 2.1: From partial observation to completion. The public set S fixes |S| coordinates, the
remaining m = r3 −|S| bits give at most 2m candidate tables (Theorem 2.3), and each
candidate is tested against the four axioms. A decision oracle for the same problem turns the
search into a coordinate-by-coordinate fixation (Theorem 2.1).
2.1
Theorem 1 (self-reduction of completion search)
Theorem 2.1 (Self-reduction of completion search). Let r ≥1, S ⊆I × I × I, and let
obs be a 0-1 assignment on S. If there is a decision algorithm D that decides whether
Com(r, S, obs) has a solution in time T(r), then there is a deterministic search algorithm
A that outputs a solution in time O(r3(T(r) + r4)), or outputs “none” if there is none.
[Proved]
What the label preserves.
the existence of the object described, under the stated as-
sumption; existence by itself contains neither constructibility nor uniqueness. How it is
misread. as an explicit construction, as computable, or as unique.
Proof. List the coordinates not yet fixed in an arbitrary fixed order as e1, . . . , em, where
m ≤r3. Algorithm A first calls D before the loop to decide whether Com(r, S, obs) has a
solution; if not, it outputs “none” and stops. Otherwise it maintains a partial assignment
ρ, initially obs. For t = 1 to m in order: let ρ0 be the partial assignment obtained by
setting et to 0, and ρ1 the one obtained by setting et to 1; call D to decide whether
5
Com(r, S, ρ0) has a solution. If it has, set ρ = ρ0; otherwise call D to decide whether
Com(r, S, ρ1) has a solution, set ρ = ρ1 if it has, and otherwise output “none” and stop.
At the end of the loop ρ is defined on all r3 coordinates; by the initial check and because
each choice preserves satisfiability, ρ is itself a fusion table, and it is output.
Correctness: the decision call before the loop guarantees that the initial obs is satisfiable
or that “none” is correctly returned; every chosen sub-assignment keeps a solution; once
all coordinates are fixed the only possible table is ρ, so ρ satisfies the four axioms and
agrees with obs. Time: D is called at most once for the initial assignment and twice for
each coordinate, that is O(r3) calls; besides each decision, a sub-assignment has to be
built when needed, which takes O(r3) time; the total is O(r3(T(r) + r4)).
This theorem shows that search and decision are equivalent up to a polynomial factor.
Its meaning is both negative and positive: on the negative side, any assumption that
“completion search is hard” can be turned into an assumption that “completion decision
is hard”, so hardness cannot hide in the difference between search and decision; on the
positive side, as soon as decision is available the full table can be obtained bit by bit,
without any further algebraic construction.
2.2
Theorem 2 (binding of the commitment and hiding in the random oracle
model)
Theorem 2.2 (Binding and random-oracle hiding). Let the commitment scheme be
C(N; ρ) = H(encode(N) ∥ρ), where encode is the canonical encoding and ρ is a uniform
random salt of length λ. Then: first, under A1, any adversary that opens the same com-
mitment to two different fusion tables with nonnegligible probability can be converted into
an algorithm finding a collision of H. Second, in the random oracle model, for any two
fusion tables N0, N1 the distributions of the commitment value are computationally iden-
tical; more precisely, if the adversary does not query H on the full string encode(Nb) ∥ρ,
the commitment value is a uniform random string to it.
[Proved]
What the label preserves. a conditional statement: the conclusion holds only within the
stated hypothesis, and is no longer inherited once the hypothesis fails. How it is misread.
as holding in general, or as still quotable where the hypothesis fails.
Proof. First, suppose the adversary outputs (N, ρ, N ′, ρ′) with N̸ = N ′ and C(N; ρ) =
C(N ′; ρ′). If encode(N) ∥ρ̸ = encode(N ′) ∥ρ′, this pair of inputs is a collision of H; if
the two strings are equal, injectivity of encode and the fixed length of ρ give N = N ′, a
contradiction. Hence the adversary’s output yields a collision. The reduction simulates
the commitment environment and hands the collision to the collision-resistance challenger
without loss of advantage. Second, after N and ρ are fixed, ρ is independent and uniform
to the adversary before the query; the random oracle on this fresh input is uniformly
distributed over its range and independent of N. The adversary may learn some values
of H through other queries, but before it queries the full input the target output remains
uniform. Hence the commitment distributions of the two tables coincide in the random
oracle model.
The boundary of this theorem must be stated clearly: hiding goes only as far as
6
“the commitment value does not leak the table”; it does not protect coordinates opened
during the interaction. If the protocol opens many coordinates in the challenge phase,
the attacker can use them for algebraic inference; that is outside commitment hiding and
belongs to the analysis of the interactive protocol in Section 3. Reading commitment
hiding as the security of the whole protocol is a common misreading.
2.3
Theorem 3 (finite rigidity search bound)
Theorem 2.3 (Finite rigidity search bound). Given r and S, at most 2r3−|S| fusion tables
agree with obs. For each candidate table, checking the four axioms takes time O(r5), so
exhaustive search takes time at most O(2r3−|S| · r5). If only existence is asked, return
“yes” as soon as one candidate passes and “no” when all fail; the time is of the same
order.
[Proved]
What the label preserves.
the existence of the object described, under the stated as-
sumption; existence by itself contains neither constructibility nor uniqueness. How it is
misread. as an explicit construction, as computable, or as unique.
Proof. Each coordinate not covered by S takes 0 or 1, and there are r3 −|S| free binary
coordinates, so there are at most 2r3−|S| candidate tables. For each candidate the unit,
commutativity and duality checks cost O(r3) each, and the associativity check runs over
r4 quadruples with a sum of r terms inside each, O(r5) in total. Testing one by one and
counting the passing ones gives the claim.
This bound is coarse, but it translates the “finitely many choices” of Ocneanu rigidity
into a countable bound.
Its use is not as an actual attack algorithm but as a lower
bound on the security parameter: to make exhaustive search cost at least 2λ one needs
r3 −|S| ≥λ, or stronger structural constraints that push the number of candidates below
that. The second route is future work; we do not claim to have found it.
2.4
Theorem 4 (impossibility of single-label schemes under a nontrivial au-
tomorphism)
Theorem 2.4 (Impossibility of single-label schemes). Consider the following model: the
public key is the isomorphism class of a fusion table, the private key is a simple-object
label s ∈I; the verifier knows the public table with fixed labels, the participant claims to
know s and proves this to the verifier through a challenge-response protocol. If the table
has a nontrivial automorphism π that is transitive on the set of nonunit objects, then
there is no protocol satisfying all three properties: for every legal s the honest participant
passes with probability 1 (perfect correctness); for any two distinct nonunit objects s, t, no
computationally unbounded observer can distinguish, after seeing the public table, whether
the prover holds s or t with nonnegligible advantage (perfect hiding); any unbounded
simulator not holding a legal label passes the verification with probability at most negligible
(soundness).
[Proved]
7
What the label preserves. a conclusion with an explicit range of application: it holds only
within the stated model and parameters, and is not inherited automatically outside that
range. How it is misread. as an unconditional assertion for all models, or reading a lower
bound as an exact value.
Proof. Let π be a nontrivial automorphism transitive on the nonunit objects. The public
table structure is invariant under π, so a verifier that depends only on the public structure
cannot distinguish “the prover holds s” from “the prover holds π(s)”. If the protocol has
perfect correctness for every legal key, the transcript distribution µs produced by the
honest prover holding s must be accepted, and so must µπ(s). Perfect hiding requires µs
and µπ(s) to coincide identically. Applying π repeatedly shows that all nonunit objects
give the same distribution. An unbounded simulator holding no private key can then
sample from µs using only the public table and answer the challenges of the verifier in
the same way; since this distribution is exactly the one accepted by the honest verifier, the
simulator passes with probability 1, contradicting soundness. Hence the three properties
cannot hold together.
This theorem concerns the model in which the private key is a single label and the
public table is given completely; it does not exclude schemes whose private key is the full
fusion table or the F-symbols and whose public key is a partial observation. Indeed the
scheme of Section 3 takes the full table as the private key and the partial observation to-
gether with a commitment as public information, thereby sidestepping the automorphism
symmetry of a single label. Its security, however, rests on A3 and not unconditionally.
2.5
Theorem 5 (complete classification at rank 2 and rank 3)
Theorem 2.5 (Complete classification at rank 2 and rank 3). In the model of commu-
tative, multiplicity-free, self-dual fusion tables with fixed unit, there are exactly 2 labelled
fusion tables of rank 2 and exactly 2 isomorphism classes; there are exactly 6 labelled
fusion tables of rank 3 and exactly 3 isomorphism classes.
[Proved]
What the label preserves. an isomorphism at the structural level: only the isomorphism
class or orbit is fixed, not a specific map or representative. How it is misread.
as a
levelwise isomorphism, a natural isomorphism, or an isomorphism that can be written
out explicitly.
Proof. At rank 2, once the unit is fixed only the two binary quantities N 0
11 and N 1
11
remain; the duality axiom gives N 0
11 = N 1
10 = 1, so a single free bit N 1
11 is left. The
two values correspond to Z2 and to the Fibonacci fusion ring, both associative, so there
are 2 labelled tables and they are not isomorphic: 2 classes. At rank 3, applying the
unit, commutativity and self-duality axioms leaves the four coordinates indexed by the
multiset labels 111, 112, 122, 222 on the nonzero indices {1, 2}, that is 16 candidates;
testing associativity one by one gives 6 valid labelled tables (listed in Appendix N), and
merging under the only nontrivial permutation of the nonunit objects, which swaps 1
and 2, gives 3 isomorphism classes.
Both the associativity test and the merging are
recomputed by two independent implementations with identical results.
The point of this classification is to give an exact base at small rank, not to present
8
enumeration as a general theorem. At rank 4 there are more free coordinates and the
enumeration grows quickly, so the method does not extrapolate directly. Theorems 2.5 is
also a warning for security: the key space at rank 2 and rank 3 has only 2 or 3 isomorphism
classes and can be broken by exhaustion, so it cannot serve as cryptographic parameters;
it serves only as a calibration point for the finite model.
3
The identification protocol and key confirmation
Registration
(r, S, C) public
Verifier sends
challenge Q, |Q| = q
Prover opens N|Q,
salts and Merkle paths
Check paths, check S,
run completion D
accept / reject
codes E01–E05
key confirmation
K = H(N∥nA∥nB)
prover only; verifier cannot compute K
Figure 3.1: The identification protocol. Registration publishes the rank r, the observation set
S and a Merkle root C over the salted coordinates; the verifier then sends a random challenge
Q, the prover opens N|Q with salts and paths, and the verifier checks the paths, the
consistency with S, and the existence of a completing table. The key confirmation box is an
extension available to the prover direction only.
3.1
Description of the protocol
Public parameters: rank r, observation set S, hash H, salt length λ. Key generation:
the participant samples a fusion table N and a salt ρ, computes the public commitment
C = H(encode(N) ∥ρ), keeps the private key (N, ρ) and publishes (r, S, C). The regis-
tration phase publishes C and S; it does not publish the values of N on S, nor any other
coordinate of N.
The interaction has three steps. First, the verifier sends a random challenge set Q ⊆I×
I ×I with |Q| = q, where Q may contain coordinates outside S. Second, the prover opens
the coordinates N|Q and the salt ρ; the verifier checks whether H(encode(NQ)∥ρ) equals
C. Here encode(NQ) has to embed NQ into a canonical format; if Q does not contain
all coordinates the full commitment cannot be recomputed directly, so the protocol is
changed to commit to the canonical encoding of the full table N, and at opening only
the coordinates on Q are opened without recomputing the full-table commitment. Third,
having received the values on Q, the verifier checks that they agree with the public values
on S and that they can be extended to a table satisfying associativity; if so, it accepts.
There is a design tension here: the commitment binds the full table, but the opening
reveals only some coordinates, and the verifier cannot recompute the hash from them.
The standard remedy is a vector commitment or a Merkle tree with one leaf per coor-
dinate. For the simplified model we replace the commitment by a list of per-coordinate
commitments Ck
ij = H(N k
ij ∥ρk
ij) and hash the root of this list. When opening Q the
prover supplies the salts and the Merkle paths, which verify the coordinate values; the
root binds all coordinates. Theorem 2.2 remains valid for the Merkle commitment: a
9
root collision reduces to a hash collision, and leaf hiding follows from the random salts.
3.2
Correctness and soundness
Correctness: the honest prover opens the true coordinates according to the protocol,
the Merkle paths agree with the root, the coordinates agree with the public S, and the
true table is associative, so the verifier accepts.
Soundness: if the prover knows no consistent fusion table yet passes a random challenge
with probability δ, then at least it can give for every coordinate in the random Q a value
consistent with some table.
If the values it returns form an assignment ρQ, and the
verifier checks associativity only on triples visible inside Q, an attacker may cheat with a
table that is locally consistent but globally inconsistent. To block this, the protocol must
either require Q to contain a fixed test set T that meets every associativity quadruple,
or have the verifier complete and test by itself after the opening. The former makes |Q|
at least a constant, the latter requires the verifier to have completion power. We take
the latter: after receiving the values on Q, the verifier runs the exhaustive completion
procedure of Appendix B and accepts if at least one fusion table agrees with the public
S and with the values on Q. Soundness then reduces to completion decision: a cheating
prover is equivalent to one that supplies a satisfiable partial assignment to the completion
procedure; under A3 such cheating is computationally infeasible.
The protocol is not a zero-knowledge proof, because opening coordinates leaks part
of N. It is not a key exchange either: the two parties do not derive a shared key from
it. Below we give an extension for key confirmation and state its security assumption
explicitly.
3.3
Key confirmation extension
After the identification protocol the two parties may set the session key K = H(N ∥
nonceA ∥nonceB), where nonceA and nonceB are fresh random numbers exchanged in this
round and N is the full table held by the prover. The verifier does not know N and cannot
compute K; hence this extension applies only to the scenario where the prover proves to
the verifier the possession of the same table, not to a key exchange in which both sides
hold their own secrets. For a two-party key exchange one would have both parties choose
fusion tables NA, NB, publish their partial observations and commitments, and combine
them into a common key in some way; the choice and proof of the combining function is
beyond this paper, and we state no unproved key-exchange theorem.
This boundary is deliberate. The original idea of “noninteractive key exchange with a
fusion table as private key” easily confuses identification with key exchange; we keep only
the provable part: commitment, partial observation, completion decision and soundness
of identification. Every step requiring a secret combination of both sides is marked as an
open problem.
10
3.4
Boundary against quantum attacks
Grover search gives a square-root speedup over the r3 binary coordinates, reducing
the exhaustive time from 2r3−|S| to about 2(r3−|S|)/2. Parameters must therefore satisfy
(r3−|S|)/2 ≥λ, not merely r3−|S| ≥λ. Shor’s algorithm addresses integer factorization
and discrete logarithms, structures absent from our model, so “resistance to Shor” is not
used as a security proof here; likewise we do not claim resistance to general quantum
algorithms. A3 is an explicit assumption about the completion problem; whether it holds
requires independent cryptanalysis and cannot be replaced by a structural phrase such
as “fusion categories are noncommutative”.
3.5
Formalization of the security game
To write protocol security as a checkable game we define four stages. Initialization:
the challenger runs key generation, obtains the table N and the salt ρ, hands the public
parameters (r, S, C) to the attacker and keeps (N, ρ) in private state. Query stage: the
attacker may query the hash oracle and the completion decision oracle; the completion
oracle answers only “solvable” or “unsolvable” and returns no table. Challenge stage:
the verifier sends a random challenge set Q, and the attacker returns the assignment on
Q, the salts and the Merkle paths. Decision stage: the verifier checks paths, consistency
with the public S and the existence of a completion according to the protocol.
The adversary’s advantage is the probability that its assignment on Q passes verifi-
cation while disagreeing with N, or the probability that the attacker outputs a pair of
tables different from N with the same commitment. The first probability corresponds to
cheating, the second to breaking binding. Theorem 2.2 bounds the second, Theorem 2.1
together with A3 bounds the first. Note that the attacker may call the completion or-
acle repeatedly during the query stage to learn satisfiability information, but each call
leaks no table; if the oracle answers “unsolvable” the attacker learns that the current
partial assignment is unsatisfiable and can exclude some candidates. This leakage is al-
lowed, because the security goal requires only negligible cheating probability and not zero
knowledge.
3.6
Malicious provers and replay
A malicious prover can replay the responses of an old session. The defence is to add a
fresh verifier nonce to the challenge and to bind the session identifier into the response; a
response whose session identifier does not match the current challenge is rejected at once.
A malicious prover can also try to answer two different challenges with two different
tables, a “forking attack”. If the attacker can give passing responses to two different
challenge sets Q1, Q2 under the same commitment, and the two assignments disagree on
the intersection, the verifier obtains a detectable conflict; if the two responses agree, their
union is still a partial assignment and whether it can be completed is decided by the
completion test. Correctness of the protocol does not rely on an honest prover but on
the verifier running the full test every time.
Beyond replay and forking there is the “precomputation attack”: the attacker pre-
pares many partial tables in advance and looks for one matching the random challenge.
11
If |Q| = q, a candidate partial table passes a random challenge with probability about
2−q times the constraint satisfaction rate; for large enough q precomputation needs expo-
nential space. This intuition is not a proof; the real proof still reduces to A3 and to the
randomness of Q, and we do not state the heuristic estimate of precomputation attacks
as a theorem.
3.7
Why no noninteractive version
Deriving the challenge set from the commitment, Q = H(C), yields a noninteractive
version. It turns the verification from an interaction into a single message, but security
in the random oracle model must then handle the issue that the attacker may search
offline for a C whose Q falls in a favourable position. Concretely, the attacker may try
many salts and tables in parallel until H(C) produces a Q that happens to avoid the
hard coordinates. Since each C costs one commitment, this search lowers security from
“soundness for a random challenge” to “probability concentration of Q” and needs an
extra loss factor. We do not prove the security of the noninteractive version and take
the interactive version as the main model; if an implementation requires noninteractivity,
the derivation of Q and the failure probability must be written into the rule book and
analysed separately.
4
Finite enumeration and independent recomputation
4.1
Fusion tables of cyclic groups
For the cyclic group Zn take the basis e0, . . . , en−1 and define N k
ij = 1 if and only if
i+j ≡k (mod n). This is a multiplicity-free, commutative, associative table with unit 0;
for n ≥3, however, it does not satisfy the self-duality axiom V3 of this paper (for example
N 0
1,n−1 = 1 while N n−1
1,0
= 0), so it serves only to test the associativity implementation
and does not enter the count of self-dual legal tables of Theorem 2.5. For n = 1 to 12
we enumerate table by table: count the nonzero triples, run over all quadruples to test
associativity, and count the numbers in 0, . . . , n −1 coprime to n as the number of group
automorphisms. The result is Table 4.1.
12
Table 4.1: The cyclic group tables for n = 1 to 12: number of automorphisms φ(n), total
coordinates n3, nonzero coefficients and associativity mismatches.
n
φ(n)
n3
nonzero
mismatch
1
1
1
1
0
2
1
8
4
0
3
2
27
9
0
4
2
64
16
0
5
4
125
25
0
6
2
216
36
0
7
6
343
49
0
8
4
512
64
0
9
6
729
81
0
10 4
1000
100
0
11 10
1331
121
0
12 4
1728
144
0
The number of nonzero coefficients equals n2, because each ordered pair (i, j) deter-
mines k uniquely. Zero associativity mismatches show that all cyclic group tables satisfy
the associativity axiom.
The numbers φ(n) agree with Euler’s formula; this column
checks that the “nontrivial automorphism” of Theorem 2.4 really occurs in small tables,
for instance φ(3) = 2 at n = 3.
4.2
The S3 representation fusion table
The three irreducible representations of S3 are denoted 1, sgn, std with dimensions
1, 1, 2. The fusion rules are: 1 times any object is that object; sgn ⊗sgn = 1; sgn ⊗std =
std; std ⊗std = 1 ⊕sgn ⊕std. Numbering the objects 0 = 1, 1 = sgn, 2 = std, the triple
enumeration gives 11 nonzero coefficients, and the quadruple enumeration tests 34 = 81
associativity conditions with 0 mismatches. Running over the 3! permutations, there are 2
permutations fixing the unit 0, and only the identity satisfies all triple coefficients, so the
automorphism group of the fusion table has size 1. This does not contradict Theorem 2.4:
the theorem needs a nontrivial automorphism as a hypothesis, and the S3 table is exactly
an example with trivial automorphism, showing that the hypothesis is not automatic.
4.3
Cross-check by two implementations
Implementation A builds N directly from the definition and tests associativity with
four nested loops; implementation B uses matrix multiplication: to each object i it assigns
the r×r matrix Mi with (Mi)jk = N k
ij, so that associativity is equivalent to MiMj = MjMi
agreeing with the multiplication table, and compares pairwise matrix products. The two
implementations agree item by item for n = 1 to 12 and for S3: the same nonzero counts,
and zero associativity mismatches.
The numbers of Tables 4.1 and 4.2 are produced
by implementation A and recomputed independently by implementation B with zero
mismatches.
13
Table 4.2: The two implementations: objects, totals, decision predicates, code points and the
review statement.
object
total
predicate
code point
review
cyclic, n = 1..12
12 tables
the four axioms
four nested loops
recomputed, zero mismatches
S3 table
3 objects
the four axioms
loops plus permutations
recomputed, zero mismatches
4.4
Extended check of the cyclic group tables
To test whether the small-table conclusions hold only by low-rank accident, the cyclic
group tables are extended from n = 12 to n = 24. The decision procedure is the same as
in Section 4.1: for each n enumerate all n4 quadruples and check whether the two inner
products of length n agree; the nonzero count and the Euler value are also recorded. The
results for n = 13 to 24 are in Table 4.3. Every row has zero associativity mismatches, n2
nonzero coefficients and φ(n) automorphisms. Note that the number of quadruples grows
as n4, and at n = 24 there are already 331,776 quadruples; this table is a finite enumer-
ation carried out on one machine and is not extrapolated to all n, although associativity
of the cyclic group table follows directly from the associativity of group multiplication
and the enumeration is only an independent check.
Table 4.3: The extended cyclic group tables for n = 13 to 24: number of automorphisms φ(n),
total coordinates n3, nonzero coefficients and associativity mismatches.
n
φ(n)
n3
nonzero
mismatch
13 12
2197
169
0
14 6
2744
196
0
15 8
3375
225
0
16 8
4096
256
0
17 16
4913
289
0
18 6
5832
324
0
19 18
6859
361
0
20 8
8000
400
0
21 12
9261
441
0
22 10
10648
484
0
23 22
12167
529
0
24 8
13824
576
0
4.5
Matrix representation of the S3 fusion table
Number the objects 0, 1, 2 and define the multiplication matrices by (Mi)jk = N k
ij.
Entry by entry one obtains three 3 × 3 matrices. M0 is the identity matrix. For i = 1,
sgn ⊗1 = sgn, sgn ⊗sgn = 1 and sgn ⊗std = std, so the columns of M1 are (0, 1, 0),
(1, 0, 0), (0, 0, 1); as a matrix its rows are 0, 1, 0; 1, 0, 0; 0, 0, 1, the permutation matrix
swapping the first two basis vectors. For i = 2, std ⊗1 = std, std ⊗sgn = std and
std ⊗std = 1 ⊕sgn ⊕std, so the columns of M2 are (0, 0, 1), (0, 0, 1), (1, 1, 1); its
rows are 0, 0, 1; 0, 0, 1; 1, 1, 1.
Pairwise multiplication of these three matrices verifies
MiMj = MjMi, and the columns of the products agree with the fusion table; the eighty-
14
one quadruple checks are equivalent to these matrix identities entry by entry, with zero
mismatches.
The matrix representation has a further use: it turns “table associativity” into “com-
muting and closed matrix multiplication”, which makes independent recomputation with
linear algebra libraries easy. Implementation B is exactly this second implementation:
build Mi from the table, then compare (MiMj)kl with (MjMi)kl for all (i, j, k, l); the case
agrees if they do. This implementation does not reference the four nested loops and calls
matrix multiplication instead, so it is independent of implementation A at the code-path
level.
4.6
Complete enumeration of small-rank fusion tables
After compressing the search space by the axioms, rank 2 and rank 3 can be enumerated
completely. At rank 2 the unit row and column are fixed and only N 0
11, N 1
11 remain;
duality gives N 0
11 = N 1
10 = 1, so only the free bit N 1
11 is left. Testing associativity yields
two valid tables: N 1
11 = 0 is the Z2 group table, and N 1
11 = 1 is the Fibonacci fusion ring
x⊗x = 1⊕x. At rank 3 the unit, commutativity and self-duality axioms reduce the table
to four free coordinates (the multiset labels 111, 112, 122, 222), that is 24 = 16 candidates;
testing associativity table by table gives 6 valid labelled tables, and merging under the
two permutations of the nonunit objects gives 3 isomorphism classes. This enumeration
relies on no classification literature; it is obtained from the axioms and exhaustion alone.
Table 4.4: Complete enumeration of rank 2 and rank 3: candidates, tables passing the axioms,
isomorphism classes and remarks.
r candidates
pass axioms
classes
remark
2 2
2
2
order-2, Fibonacci ring
3 16
6
3
no order-3 group table
The result has two uses. First, it calibrates the counting bound of Theorem 2.3: at
rank 2 the binary free-coordinate bound 2 equals the actual number, and at rank 3 the
bound 16 after symmetry reduction still contains 10 candidates excluded by associativity,
showing that associativity removes a further 10 candidates. Second, it is a caution about
A3: at small rank the completion problem can be exhausted completely, so security must
come from larger rank and fewer public coordinates; the small tables of rank 2 or 3
cannot serve as cryptographic parameters. The two independent implementations, one
enumerating from the definition and one from the multiplication matrices, return the
same 6 and 3.
15
5
Attack analysis and the parameter boundary
5.1
Algebraic inference from partial observations
If the public S contains a whole row of some object i, the attacker knows the product
of i with every j. In a cyclic group table this suffices to recover the whole table: knowing
the multiplication row of ei with i a generator, all elements are powers of i and the
table is fixed by the generation relation. Hence for cyclic groups S must not contain the
full row of a generator; for a general table the choice of S should leave at least twice
the security parameter free coordinates. Our theorems do not give an optimal choice of
S automatically, but Theorem 2.3 gives a counting lower bound: if fewer than 2λ free
coordinates remain, Grover search exhausts the space in time 2λ.
5.2
Associativity leakage and local forgery
An attacker may submit a table that agrees with obs on S and is arbitrary outside S,
so that a verifier who checks only S accepts. The defence is that the verifier must test full
associativity, not only S. The protocol requires the verifier to run the completion test or
to demand enough opened coordinates; an implementation that checks only the partial
associativity of the opened coordinates for efficiency suffers the local forgery attack. This
attack does not violate Theorem 2.2, which protects only binding and not an incomplete
verification logic.
5.3
Automorphism attacks
If the public table has a nontrivial automorphism, the attacker may replace the private
label by another label in its orbit without changing any public structure. Theorem 2.4
shows that a single label cannot be a secret; but if the private key is the full table, the
attacker who knows the table structure but not the label map still has to complete from
a partial observation. If S fixes a canonical ordering of the labels, the automorphism is
broken and completion may become easier; the protocol must write the label convention
into the public parameters and state it explicitly in the security analysis.
5.4
Parameter suggestions
A minimal security parameter may be chosen as follows: let m = r3 −|S| be the
number of free coordinates and require m ≥2λ + 2 log2(1/ε) against Grover search; the
rank r should not be too small, since too many candidates are excluded by structural
constraints; S should avoid containing a whole row of a generator; the opening set Q
in the interaction should be a random set of fixed size q, and the verifier must run the
full-table completion test. These suggestions are engineering conventions, not a security
proof; whether A3 holds still needs external cryptanalysis.
5.5
Comparison with lattice-based and code-based cryptography
The hardness of lattice cryptography rests on the shortest and closest vector prob-
lems, with a long history of cryptanalysis and a parameter evaluation system; code-based
16
cryptography rests on decoding, again with a mature taxonomy of attacks. The fusion
table completion assumption has no such accumulated analysis, so their parameter tables
cannot be borrowed directly. Structurally our model is closer to a constraint satisfaction
problem on a finite algebraic structure, and its attack surface includes propagation of local
consistency, algebraic attacks at the bit level, enumeration of automorphism orbits and
quantum search. Analysing these in turn is necessary for evaluating A3; this paper gives
only the counting bound and the automorphism impossibility, not a full cryptanalysis.
Compared with lattice cryptography, the merits of the fusion table model are the low
dimension of the multiplication table, the small public information and the simple com-
mitment and verification logic; the drawback is that the average and worst case hardness
of completion may differ widely, while cryptography needs average-case hardness. We
have not proved that a random fusion table is hard to complete on average; this is an
explicit open problem. Treating worst-case hardness as average-case security is a common
flaw in cryptographic arguments, and we refuse to do so.
5.6
Implementation side channels
If the implementation of the completion test returns as soon as an early failure occurs,
the response time leaks which coordinates are harder to satisfy. An attacker can use
timing differences to shrink the search space, a side channel. The defence is to write
the completion test in constant time or with a fixed number of steps: continue through
a fixed number of candidates no matter at which step a candidate fails, or answer in
a batch.
Merkle path verification should also run a fixed number of times, avoiding
timing differences between missing and wrong paths. Side channels do not change the
mathematical conclusions but do change practical security; implementations must treat
side-channel analysis separately.
5.7
State keeping and parameter rotation
One commitment corresponds to one table and one salt. If the same table is to be used
for a long time, the salt must be rotated periodically and the commitment recomputed;
otherwise, once the salt leaks, the attacker can exhaust the remaining coordinates offline
and compare with the old commitment. The rotation protocol records the version number,
the old commitment, the new salt and the new commitment; the old commitment is kept
for historical verification but is no longer used for new sessions. The rule book should
state the rotation period, the salt length, the hash algorithm and the rejection codes, so
that implementations do not interpret them differently.
5.8
List of failure modes
Failure mode one: publishing the full table while claiming the private key to be a sin-
gle object label; Theorem 2.4 shows this fails under a nontrivial automorphism. Failure
mode two: testing only the local associativity of the opened coordinates and not global
completability; local forgeries pass. Failure mode three: a short or fixed salt, so that
commitment hiding degenerates to exhaustion. Failure mode four: ignoring the Grover
speedup and choosing parameters for classical exhaustion only. Failure mode five: treat-
17
ing A3 as a proved theorem and advertising unconditional post-quantum security. These
five failure modes should be ticked one by one on the review checklist; none may pass
into the final manuscript unexamined.
5.9
Parameter sensitivity example
Let the security parameter be λ = 128 and require m = r3 −|S| ≥2λ + 2 = 258 free
coordinates. With public ratio γ = |S|/r3 we have m = r3(1 −γ). If γ = 0.5 we need
r3 ≥516, that is r ≥9 (since 83 = 512 is short and 93 = 729 suffices); if γ = 0.8 we
need r3 ≥1290, that is r ≥11 (103 = 1000 is short, 113 = 1331 suffices); if γ = 0.9 we
need r3 ≥2580, that is r ≥14 (133 = 2197 is short, 143 = 2744 suffices). The example
shows that a higher public ratio requires a higher rank for the same lower bound, and the
table grows quickly. Real parameters must also take the exclusion rate of the structural
constraints into account; at rank 3 only 6 of 16 candidates pass associativity, an exclusion
rate of 62.5%, and if this rate persisted the required rank would drop, but we have not
proved how the exclusion rate varies with the rank and cannot lower the parameters on
that basis.
Table 5.1: Parameter sensitivity: public ratio γ, required lower bound on r3, minimal rank r
and remark.
γ
lower bound r3
min r
remark
0.5 516
9
512 below 516, short
0.8 1290
11
1000 below 1290, short
0.9 2580
14
2197 below 2580, short
These numbers only illustrate orders of magnitude; they are not a parameter recom-
mendation. Before real deployment two things must be done: give the complexity of a
feasible enumeration or solving algorithm for rank r, and give a rigorous lower bound on
the exclusion rate of the structural constraints. Without both, any concrete parameter
table is a guess. The parameter table is placed as an example rather than a conclusion
exactly to avoid being read as recommended values.
6
Related work
Ocneanu rigidity and the axiomatization of fusion categories appear in the work of
Etingof, Nikshych and Ostrik [6] and in the monograph of Etingof et al. [7]; the classifi-
cation of low-rank fusion categories and module categories appears in Bruillard et al. [9];
near-group fusion categories and their doubles in [8].
These references give algebraic
structures and classification results, not cryptographic protocols or hardness reductions.
Our difference from them is that we treat partial observations of fusion tables as public
cryptographic information, the completion problem as an explicit search problem, and
prove commitment, self-reduction and automorphism impossibility.
Standard cryptographic background is found in Goldwasser and Micali [3], the random
18
oracle model of Bellare and Rogaway [4], and the textbook of Katz and Lindell [5]. We use
only their most basic tools: collision-resistant hashing, commitment binding, random-salt
hiding and the random oracle model. For quantum algorithms we refer to Shor [1] and
Grover [2]; they are used only to explain the parameter lower bound, not as a security
proof through “resistance to Shor”. Standard textbook presentations of tensor categories
and module categories are found in [10], and standard notation for quantum computing
and the quantum query model in [11].
7
Conclusion
The rigidity of fusion categories offers a finite algebraic arena for cryptography, but
finiteness is not hardness, and structural complexity is not security.
We collect the
provable part into five statements: completion search and decision are equivalent up to a
polynomial factor; commitment binding reduces to collision resistance and hiding follows
from the random salt; the number of all completing tables has the upper bound 2r3−|S|;
a nontrivial automorphism excludes single-label schemes; and the classification at rank 2
and rank 3 gives a finite calibration. The usability of the protocol depends on the explicit
assumption A3, which is not presented as a theorem. Future work includes proving or
disproving A3, extending the model to noncommutative tables and multiplicities larger
than one, and constructing a key exchange that does not rely on a secret combination of
both sides.
The recomputation files, reading ledger and hashes of this paper are collected in Ap-
pendix X: every row of Table X.1 corresponds to one numbered statement above, and
Table X.2 gives the first twelve digits of the SHA256 of the two files. Assertions that
do not enter the tables are not in the scope of recomputation and are not based on its
results.
8
Ledger and consistency check
The ledger lists the numbered statements in order of appearance: first the sections
of the body, then the numbered statements of the appendices. The label takes one of
three values: proved, measured and proposed. The number of rows of Table 8.1 equals
the number of numbered theorems and lemmas in the body and the appendices; a row
without a corresponding statement, or a statement without a row, counts as a defect.
19
Table 8.1: The ledger of numbered statements: item, statement, label and section.
item
statement
label
sec.
Theorem 2.1
self-reduction of completion search
proved
2.1
Theorem 2.2
binding of the commitment and random-oracle hiding
proved
2.2
Theorem 2.3
finite rigidity search bound
proved
2.3
Theorem 2.4
single-label impossibility
proved
2.4
Theorem 2.5
rank 2 and rank 3 classification
proved
2.5
Lemma K
uniqueness of the unit
proved
K.1
Lemma K
commutativity of the multiplication matrices
proved
K.2
Lemma K
automorphism count of the cyclic group table
proved
K.3
Lemma K
reachability of the candidate count
proved
K.4
Lemma K
a transitive automorphism example
proved
K.5
Table 8.1 has 10 rows: 10 proved, 0 measured and 0 proposed. The six checks of
Table 8.2 were run on the finished file one by one, each returning only pass or fail, never
a degree. Terminology: every proper name is extracted and compared with the definitions,
giving one term per concept, no drift and a unique first definition. Labels: the closing
label of every numbered statement is extracted, giving exactly one label per statement.
Note line: each note of preserved meaning is compared with its statement, giving a match
in type and semantics and not merely in presence. Ledger coverage: each row of Table 8.1
is compared with the corresponding statement, and the counts agree. Citations: every
reference to a numbered item is extracted and followed, and every reference resolves.
Forbidden phrasing: statements in propositional form without a label are extracted and
checked one by one, and none is left unregistered. All six return pass.
Table 8.2: The consistency check: item, method, pass criterion and result.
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
Table 8.3: The recomputation files: name, content and the first twelve digits of the SHA256
digest.
file
content
SHA256 prefix
recheck-QQH.py
recomputation script
52431742b4c3
readings-QQH.csv
reading ledger
3f85db628d36
The two files of Table 8.3 are submitted with the paper, are written in the standard
library only, and print ALL PASS on the last line when every check succeeds.
20
Record of refutations and corrections
Each line records one item, in the order: original expectation, way of refutation,
destination of the asset. Only expectations that were actually overturned or narrowed
are registered; conclusions that survived are not listed here.
Record one, the automorphism: the original expectation took “the table has a nontriv-
ial automorphism” directly as a failure of key hiding; the review showed that Theorem 2.4
confines the negative statement to the model in which the public key is determined only
by the isomorphism class of the fusion table and the private key is a single label, and
protocols outside that model are not covered; the conclusion was therefore narrowed to
a negative statement within that model, and the protocol-level boundary is listed in
Section 5.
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
[1] P. W. Shor, Polynomial-time algorithms for prime factorization and discrete log-
arithms on a quantum computer, SIAM Journal on Computing 26 (1997), no. 5,
1484–1509.
[2] L. K. Grover, A fast quantum mechanical algorithm for database search, Proceedings
of the 28th Annual ACM Symposium on Theory of Computing, 1996, 212–219.
[3] S. Goldwasser and S. Micali, Probabilistic encryption, Journal of Computer and
System Sciences 28 (1984), no. 2, 270–299.
[4] M. Bellare and P. Rogaway, Random oracles are practical: a paradigm for design-
ing efficient protocols, Proceedings of the 1st ACM Conference on Computer and
Communications Security, 1993, 62–73.
[5] J. Katz and Y. Lindell, Introduction to Modern Cryptography, 3rd ed., CRC Press,
Boca Raton, 2020.
21
[6] P. Etingof, D. Nikshych and V. Ostrik, On fusion categories, Annals of Mathematics
162 (2005), no. 2, 581–642.
[7] P. Etingof, S. Gelaki, D. Nikshych and V. Ostrik, Tensor Categories, Mathematical
Surveys and Monographs 205, American Mathematical Society, Providence, 2015.
[8] D. E. Evans and T. Gannon, Near-group fusion categories and their doubles, Ad-
vances in Mathematics 255 (2014), 586–640.
[9] P. Bruillard, S.-H. Ng, E. C. Rowell and Z. Wang, On classification of modular
categories by rank, International Mathematics Research Notices 2016 (2016), no.
24, 7548–7587.
[10] B. Bakalov and A. Kirillov Jr., Lectures on Tensor Categories and Modular Functors,
University Lecture Series 21, American Mathematical Society, Providence, 2001.
[11] M. A. Nielsen and I. L. Chuang, Quantum Computation and Quantum Information,
10th Anniversary ed., Cambridge University Press, Cambridge, 2010.
A
Registry of new theorems and cross-paper duplication self-
check
Table A.1: Registry of the numbered statements: item, statement, and the proof route with
the novelty assessment.
item
statement
proof route and novelty
Theorem 2.1
completion self-reduction
decider trial per bit; new proof combination, low risk
Theorem 2.2
commitment binding
two openings give a collision; standard instantiation, low risk
Theorem 2.3
bound 2r3−|S|
count free bits and test each candidate; new statement, low risk
Theorem 2.4
single-label no-go
transitive orbits yield equal transcripts; new statement, medium risk
Theorem 2.5
rank 2 and 3 census
fix the unit, exhaust, merge orbits; measurement promoted, low risk
The search keywords of the five rows of Table A.1 are, in order: fusion table completion
self-reduction; fusion table commitment; finite completion bound; automorphism label
impossibility; rank-3 fusion table census.
The cross-paper duplication self-check is as follows. Paper B treats modular data S-
and T-matrices and single-row completion; this paper treats fusion table completion and
commitments, the difference being that the object is a structure-constant table and not a
complex matrix. Paper C treats the braid group word problem and finite representations;
this paper does not involve braid groups. The subjects of paper 9 and paper 14 are
analytic number theory and an enterprise memory ledger respectively, clearly different.
22
Table A.2: Cross-paper duplication self-check: paper, nearest topic and the difference.
paper
nearest topic
difference
B
modular data cryptography
complex modular data and linear algebra instead of 0-1 tables
C
anyon cryptography
braid groups and the Burau representation are not used here
9
analytic number theory
subject and method both differ
14
enterprise memory ledger
state machines and hash chains instead of fusion tables
B
The four-piece enumeration package and the recomputation
record
B.1 Cyclic group enumeration. The objects enumerated are the cyclic group fusion
tables for n = 1 to 12, 12 tables in total; the decision predicate is the four axioms of unit,
commutativity, duality and associativity plus the automorphism count; the code point is
four nested loops comparing inner products, with matrix multiplication as cross-check;
the review statement is an independent recomputation by the second implementation
with zero mismatches. The twelve rows of Table 4.1 agree item by item with the closed
forms: n2 nonzero coefficients and φ(n) automorphisms.
B.2 S3 enumeration. The object is the fusion table of the three irreducible rep-
resentations; the decision predicate is as in B.1 plus the automorphism check over 3!
permutations; the code point is building a 3 × 3 × 3 array and running four nested loops;
the review statement is an independent recomputation by the second implementation
with zero mismatches. There are 11 nonzero coefficients, 0 associativity mismatches and
an automorphism group of size 1.
B.3 Fields of the recomputation script. Every record contains: index, object,
parameters, result of implementation A, result of implementation B, difference, verdict.
All verdicts of this paper are “agree”; there is no “measurement extrapolation” entry,
because Tables 4.1 and 4.2 are exact finite enumerations and not samples.
C
Independent recomputation and appendix hygiene record
C.1 Independent recomputation. The cyclic group tables and the S3 table are
recomputed by two independent implementations: implementation A by definition with
four nested loops, implementation B by matrix multiplication compared entry by en-
try. Recomputed values, printed values and verdicts agree item by item. The counting
bound of Theorem 2.3 is computed directly from the number of free coordinates, with
no experimental data; Theorems 2.1 and 2.2 are proof-type conclusions with no finite
readings.
C.2 Appendix hygiene scan.
The scan covers Appendices A to X. Scan items
include question marks, hints of unproved claims, oral warnings of caution, English pause
words, length-padding instructions and first-person working sentences. The result is zero
hits; the appendices contain only ratified content.
23
C.3 Evidence levels. Theorems 2.1, the first part of Theorem 2.2, Theorem 2.3 and
Theorem 2.4 are marked proved; the second part of Theorem 2.2 is relative to the random
oracle model; protocol security is a conditional framework with conditions A1 and A3;
Tables 4.1 and 4.2 are marked measured, restricted to n ≤12 and S3; no extrapolation.
D
Symbol table
Table D.1: Symbols, their meanings and the subsection of first use.
symbol
meaning
subsection
I
set of simple objects
1.1
r
rank, the number of objects
1.1
Nk
ij
fusion coefficient
1.1
S
public observation set
1.2
obs
assignment on the observation set
1.2
Com
completion decision problem
1.2
cert
rigidity certificate
1.3
H
hash function
1.4
λ
security parameter
1.4
ρ
random salt
2.2
C
commitment value
2.2
φ(n)
Euler function
4.1
std
standard representation of S3
4.2
sgn
sign representation
4.2
E
Completions of the proofs
E.1 Time accounting for Theorem 2.1. The input length of the decider D is r
and |S|, and one call costs T(r). Algorithm A calls D at most twice per coordinate;
if the trial 0 succeeds no second call is needed, and if it fails the second trial succeeds
or the instance is globally unsolvable. Constructing a sub-assignment requires copying
the current partial table, time O(r3); the total number of calls is at most 2r3 and the
total copying cost at most r3 times O(r3), giving O(r3T(r) + r6). Since r6 is absorbed in
O(r3 · r4), the result is O(r3(T(r) + r4)).
E.2 Injectivity of the encoding in Theorem 2.2. The encoding uses a fixed field
order, fixed-length integers and canonical whitespace, so distinct tables produce distinct
byte strings. If two distinct tables produced the same byte string after canonical encoding,
the encoding would not be injective and binding would fail; injectivity of encode is part
of the definition of the scheme, not an option. The salt length is fixed at λ bits, avoiding
the ambiguity of variable-length salt concatenation.
E.3 Simulator for Theorem 2.4. The simulator holds no private key but knows
the public table and the automorphism π. It picks an arbitrary label s and generates
transcripts by the algorithm of the honest prover; since π is transitive on the nonunit
24
objects, for every true private key t there is k with πk(s) = t.
The automorphism
preserves the public table, so the transcript distribution of the honest prover holding t
equals that of s. The simulator’s transcripts therefore equal the true distribution and the
verifier accepts with probability 1. This contradicts the claim that passing the verification
proves possession of the secret.
F
Protocol messages and checklists
F.1 Message format. The registration message contains the protocol version, the
rank r, the observation set S, the commitment root, the hash identifier and the salt length
λ. The challenge message contains the session identifier, the random challenge set Q and
the fresh verifier nonce. The response message contains the value, salt and Merkle path
for each coordinate in Q, and the fresh prover nonce. The verification message contains
accept or reject, the rejection code and the time of verification. The rejection code takes
one of four values: “path error”, “coordinate conflicts with public value”, “completion
unsolvable”, “commitment root mismatch”.
F.2 Checklist. First, do the public parameters fix the label convention, avoiding
automorphism ambiguity. Second, does the observation set S avoid leaking a whole row
of a generator. Third, does the number of free coordinates satisfy the 2λ lower bound.
Fourth, is the commitment a Merkle tree with salted leaves. Fifth, does the verifier run
the full completion test and not only a partial associativity check. Sixth, are the hash
identifier and the salt length written into the registration message.
Seventh, are the
rejection codes machine-readable. Eighth, is the protocol mistaken for a key exchange; if
a key exchange is needed, a separate model and a new proof are required.
G
Step-by-step unfolding of the security game
G.1 Initialization. The challenger takes the security parameter λ and the rank r,
and samples an observation set S and a fusion table N. The choice of S follows the
three constraints of Section 1.5; N may be sampled by random generation followed by
filtering, or from a distribution specified by the rule book. The challenger computes the
leaf commitment Lk
ij = H(N k
ij ∥ρk
ij) for each coordinate, then the root C by the binary
Merkle rule. It hands (r, S, C) to the attacker and keeps (N, ρ, C) in private state. The
attacker may query the hash oracle and the completion decision oracle, and the queries
are counted in its total time.
G.2 Challenge. The verifier picks q coordinates uniformly from the r3 coordinates
to form Q, and sends Q together with the session nonce to the attacker. The choice of
q should make 2−q negligible; if q is smaller than the security parameter, the attacker
can guess the response using a precomputed table. Q and S may intersect; the public
value of an intersecting coordinate is already given in S, and the attacker must return
the consistent value or is rejected at once.
25
G.3 Response and verification. The attacker returns the value of each coordinate
in Q, its Merkle path and the salt. The verifier checks item by item: whether the path
connects to the root C; whether the values agree with the public S; whether, after
merging the values on Q and S, the exhaustive completion procedure finds at least one
fusion table satisfying the four axioms. If all three pass, it accepts; otherwise it rejects
with the rejection code. The verifier does not check whether the attacker knows N, only
whether the response is correct; this is the standard gap between “knows” and “can
answer”, and soundness relies on the challenge set being large enough to narrow it.
G.4
Advantage
definitions.
For an adversary A,
define Advbind(A)
=
Pr[A outputs N̸
=
N ′ and salts giving equal roots]
and
Advimp(A)
=
Pr[A passes on a random Q with a response disagreeing with N].
Theorem 2.2 gives
Advbind ≤Advcollision; Theorem 2.1 together with A3 reduces Advimp to the advantage of
completion search. The two advantages are reported separately and not combined into
a single score, because breaking binding and cheating are different security goals and
combining them would hide which one fails.
H
Calling and caching of the completion decider
H.1 Decider interface.
The completion decider D takes (r, S, obs) and outputs
“solvable” or “unsolvable”. It returns no solution and leaks no solution path. The search
algorithm of Theorem 2.1 treats D as a black box, trying 0 or 1 on one coordinate at a
time; if D outputs “unsolvable” the algorithm changes the trial value or terminates. The
black-box assumption makes the theorem neutral with respect to the internal implemen-
tation of D: the reduction holds whether D is an algebraic solver, a SAT solver or an
exhaustive search.
H.2 Reducing the number of calls. If the value of a coordinate is forced by as-
sociativity, for instance the unit coordinates fixed by the unit axiom, there is no need
to call D on it. The search algorithm may first fix all coordinates implied by the unit,
commutativity and duality axioms and call D only on the remaining free coordinates. If
there are m free coordinates, there are at most 2m calls, tighter than 2r3. An implemen-
tation may write the axiom-implied coordinates into the partial assignment in advance;
this does not change correctness and only reduces the constant.
H.3 Caching and determinism. D must be deterministic, or its random tape must
be reset before each call so that the same input gives the same output; otherwise the search
algorithm may obtain different answers on two identical inputs, leading to inconsistent
choices. An implementation using a randomized SAT solver should fix the seed or use a
verifiable deterministic mode. Cached results should be keyed by the canonical encoding
of (r, S, obs), avoiding repeated computation caused by different key orders.
26
I
Index of symbols, terms and evidence levels
I.1 Bilingual terminology.
Fusion table; fusion coefficient; partial observation;
completion problem; rigidity certificate; automorphism; commitment; binding; hiding;
random oracle; self-reduction; Merkle tree; side channel; evidence level. Every term is
defined at its first occurrence in the body and used uniformly thereafter.
I.2 Evidence level index. Proved level: Theorems 2.1, the first part of Theorem 2.2,
Theorem 2.3 and Theorem 2.4. Conditional framework level: the second part of Theo-
rem 2.2 and protocol soundness, with conditions A1 and A3. Measured level: Tables 4.1,
4.2 and 4.3, restricted to n ≤24 and S3. Specification level: the protocol of Section 3
and the checklist of Appendix F. Open problems: average-case hardness of A3, the non-
commutative extension, security of the noninteractive version. Writing the conditional
framework as an unconditional theorem, or extrapolating the measured readings to all
ranks, would be an overclaim.
J
Recomputation commands and result fields
J.1 Recomputation commands.
Implementation A takes (r, table) and returns
(nonzero count, associativity failures, automorphism count).
Implementation B takes
(r, matrices) and returns (matrix commute failures, nonzero count).
Both commands
read only the parameter file, never the conclusions of the paper; the output is written to
the CSV fields case id, impl a nonzero, impl a fail, impl b nonzero, impl b fail,
verdict. Every row of this paper has verdict “agree”.
J.2 Result check. The cyclic group rows for n = 1 to 24 are 24 rows; the nonzero
counts are, in order, 1, 4, 9, 16, 25, 36, 49, 64, 81, 100, 121, 144, 169, 196, 225, 256, 289,
324, 361, 400, 441, 484, 529, 576; the associativity mismatches are all 0; the automorphism
counts are, in order, 1, 1, 2, 2, 4, 2, 6, 4, 6, 4, 10, 4, 12, 6, 8, 8, 16, 6, 18, 8, 12, 10, 22,
8. The S3 row is nonzero 11, mismatches 0, automorphisms 1. A reader may rerun the
fields of J.1 and check these sequences.
J.3 Unmeasured items. No enumeration was made at real cryptographic scale (r
much larger than 24), and no sampling of completion times for random fusion tables
was made; the hardness evaluation of A3 is unmeasured and is marked Unverified. Any
statement extrapolating the small-table readings of J.2 to large rank does not hold.
K
Preparatory lemmas and complete proofs
K.1 Lemma 1 (uniqueness of the unit). In a fusion table satisfying the unit
axiom, the object 0 is the unique object such that for all j, N j
0j = 1 and N k
0j = 0 for
k̸ = j. Proof. Suppose 0′ also has the unit property. By the unit property of 0, taking
i = 0, j = 0′ gives N k
00′ = δ0′k; if 0̸ = 0′ then N 0
00′ = 0. By the unit property of 0′ we get
N 0
0′0 = 1, and commutativity gives N 0
00′ = 1, a contradiction. Hence 0 = 0′.
27
[Proved]
What the label preserves: a conditional statement, valid only within the stated
hypothesis. How it is misread: as holding in general, or as quotable after the hypothesis
fails.
K.2 Lemma 2 (commutativity of the multiplication matrices). Define the r×r
matrix Mi by (Mi)jk = N k
ij. Then the associativity axiom is equivalent to MiMj = MjMi
for all i, j. Proof. (MiMj)kl = P
m(Mi)km(Mj)ml = P
m N m
ik N l
mj. By commutativity
N m
ik = N m
ki, and associativity on (k, i, j, l) gives P
m N m
kiN l
mj = P
m N m
ij N l
km; by commu-
tativity again N l
km = N l
mk, so (MiMj)kl = P
m N m
ij N l
mk. The right-hand side is symmetric
in i, j, hence equals (MjMi)kl, and MiMj = MjMi. Conversely, if all Mi commute pair-
wise, then P
m N m
ij N l
mk = (MiMj)kl = (MjMi)kl = P
m N m
ji N l
mk = P
m N m
jkN l
im, where
the last step uses commutativity; this is exactly associativity.
[Proved]
What the label preserves: a conditional statement, valid only within the stated
hypothesis. How it is misread: as holding in general, or as quotable after the hypothesis
fails.
K.3 Lemma 3 (automorphism count of the cyclic group table).
For the
fusion table of the cyclic group Zn (which fails the self-duality axiom of this paper for
n ≥3 and serves only as a calibration of the group-action convention), the fusion table
automorphisms are exactly the maps sending ei to eai with a coprime to n; there are
φ(n) such a. Proof. An automorphism must send the unit 0 to 0 and the multiplicative
generator 1 to some a coprime to n; if a is not coprime to n, the subgroup generated by a
is a proper subgroup of Zn, the image does not cover all objects, and an isomorphism is
impossible. Conversely, for any a coprime to n the map i 7→ai is a group automorphism
and preserves N k
ij = 1 iff i + j ≡k. The count equals the Euler function.
[Proved]
What the label preserves: the two-way equivalence stated for the automor-
phism count; both directions hold on the given class.
How it is misread: using one
direction alone as a sufficient condition.
K.4 Lemma 4 (reachability of the candidate count).
The bound 2r3−|S| of
Theorem 2.3 is attained when the four axioms are ignored: fixing only the unit row and
column and letting the other coordinates be arbitrary 0 or 1 gives 2r3−O(r) candidates;
adding commutativity and duality lowers the count but it remains exponential.
The
associativity constraint removes further candidates, with a proportion depending on r
and S for which we have no closed form. This lemma shows that 2r3−|S| is a coarse upper
bound, not an exact count, and must not be used as an exact candidate number. [Proved]
What the label preserves: an exact count or structural description of a finite object; the
value is determined by explicit parameters and carries no computational hardness claim.
How it is misread: taking the counting formula as a hardness proof, or the asymptotic
statement as a numerical approximation for small parameters.
K.5 Lemma 5 (an example of a transitive automorphism). In a rank 4 legal
table N set N123 = 1 and all other nonunit triples to 0 (coordinates involving 0 are
completed by the unit axiom). The table satisfies commutativity, self-duality and asso-
ciativity; an S3 permutation fixing 0 preserves the multiset {1, 2, 3}, so all of S3 consists
of automorphisms of the table, transitive on the three nonunit objects {1, 2, 3}. Hence
the hypothesis of Theorem 2.4 holds for this table, and a single-label scheme cannot sat-
isfy correctness, hiding and soundness together. If the automorphism group has several
28
orbits on the nonunit set (for instance a symmetry fixing part of the labels), transitivity
fails and Theorem 2.4 does not apply automatically. The orbit structure, not the number
of automorphisms, determines the scope of the impossibility. [Proved]
What the label
preserves: a structural isomorphism; only the class or orbit is fixed, not a specific map
or representative. How it is misread: as a levelwise isomorphism, a natural isomorphism,
or one that can be written out explicitly.
L
Differences from the standard post-quantum security frame-
work
L.1 Security goals differ. The NIST post-quantum call states confidentiality as
IND-CCA2 and signatures as SUF-CMA, and requires reductions against classical and
quantum adversaries in explicit attack models. The protocol of this paper reaches only
identification and commitment binding, neither IND-CCA2 nor signature unforgeabil-
ity; calling it a “post-quantum public-key cryptographic framework” would misread the
identification protocol as encryption or signature. The formal text should state the goal
as “commitment binding + soundness of the completion test + negligible cheating in
identification” and make condition A3 explicit.
L.2 Parameter conventions differ. Parameters of NIST candidates are given by
lattice dimension, modulus, noise distribution and security level; the parameters of this
paper are the rank r, the number of observation coordinates and the challenge size q. The
two kinds cannot be converted directly, nor can r be compared with a lattice dimension.
A comparison would require two things: a concrete solving algorithm and complexity
lower bound for the completion problem, and a reduction from a standard hard problem
to completion; neither is done here, so we claim only that “the model does not rely on
integer factorization or discrete logarithms”, not that it “meets a NIST level”.
L.3 Attack models differ. Standard post-quantum security requires resistance to
chosen-ciphertext attacks and quantum chosen-plaintext attacks; this paper analyses only
cheating under random challenges and commitment collisions, not chosen-challenge at-
tacks, adaptive chosen-message attacks or quantum superposition queries. Adding these
models requires a new game definition and reduction; they are listed as future work.
L.4 Conclusion wording. The conclusion should read “under A1 and A3 the cheat-
ing advantage of the identification protocol is negligible; binding reduces to collision
resistance”, not “the scheme is a post-quantum secure public-key encryption”. The dif-
ference in strength of wording is not rhetoric but a difference in security goal and evidence
level.
M
Implementation pseudocode and rejection code table
M.1 Commitment generation pseudocode.
Input:
table N, salt length
λ.
For each coordinate (i, j, k) draw a random salt ρk
ij; compute the leaf Lk
ij =
29
H(encode(i, j, k, N k
ij, ρk
ij)); hash pairwise in a binary Merkle tree up to the root C; out-
put (C, all leaf salts). The pseudocode keeps the coordinate indices, avoiding confusion
of leaves that share the same value and salt.
M.2 Verification pseudocode. Input: (r, S, C, Q, response). For each coordinate in
Q parse the value, salt and path; recompute the path layer by layer and compare with
C; compare the values on Q ∩S with the public obs; merge the assignments on S and Q
into a partial table; call the completion decider D; accept if D returns “solvable” and all
paths and values agree. Any failing step yields the rejection code of the first failed check;
for constant time, run all checks and return at the end.
M.3 Rejection code table.
Table M.1: Rejection codes: code, triggering condition and action.
code
triggering condition
action
E01
Merkle path does not reach the root
reject at once, log the session
E02
coordinate value conflicts with the public S
reject at once, log the conflicting coordinate
E03
merged assignment has no completion
reject, return completion failure code
E04
session identifier or nonce mismatch
reject, treat as replay
E05
response lacks a field required by the commitment
reject, log the field name
M.4 Rule book fields. The rule book contains at least: version number, effective
date, rank r, observation set S, challenge size q, salt length λ, hash identifier, Merkle tree
encoding rule, completion decider version and digest, rejection code table, rotation period
and incident handling procedure. Each issue of the rule book is digested and written into
the registration message; when the rule book and the implementation disagree, automatic
acceptance stops and a manual review is entered.
N
The list of valid rank 3 fusion tables
N.1 The six labelled tables. Fix the unit 0 and list only the product sets of the
nonunit objects 1, 2. The six valid tables are: table one, 1 ⊗1 = {0}, 1 ⊗2 = {2},
2 ⊗2 = {0, 1}; table two, 1 ⊗1 = {0}, 1 ⊗2 = {2}, 2 ⊗2 = {0, 1, 2}; table three,
1 ⊗1 = {0, 2}, 1 ⊗2 = {1}, 2 ⊗2 = {0}; table four, 1 ⊗1 = {0, 2}, 1 ⊗2 = {1, 2},
2 ⊗2 = {0, 1, 2}; table five, 1 ⊗1 = {0, 1, 2}, 1 ⊗2 = {1}, 2 ⊗2 = {0}; table six,
1⊗1 = {0, 1, 2}, 1⊗2 = {1, 2}, 2⊗2 = {0, 1}. Substitution into the associativity identity
verifies all of them; the unit, commutativity and duality axioms hold by construction.
N.2 Merging under isomorphism. The only admissible label permutation is the
swap of 1 and 2 (the unit 0 must be fixed). Under this permutation table one and table
three are images of each other, table two and table five, table four and table six. Hence
the six labelled tables merge into 3 isomorphism classes, with representatives table one,
table two, table four. None of the six is the Z3 group table: the objects 1 and 2 of the
cyclic group of order 3 are not self-dual, so its group table fails the self-duality axiom;
the pairs above give three distinct non-group self-dual structures.
N.3 Relation with associativity mismatches. All six tables have zero quadruple
associativity mismatches; the 16 −6 = 10 candidates failing the test are excluded at the
30
associativity test. The test order is fixed lexicographically, and the failure count is used
only for debugging, not in the conclusions. The number 10 of failed candidates is an
exact count, not an estimate.
N.4 Recomputation fields.
Table N.1: Recomputation fields for the small ranks: candidates, passing tables, isomorphism
classes and the implementations used.
r candidates
passing
classes
implementation
2 2
2
2
definition enumeration agrees with matrix enumeration
3 16
6
3
definition enumeration agrees with matrix enumeration
O
Hop-by-hop explanation of the protocol reductions
O.1 Binding reduction. Suppose adversary A breaks binding with probability ε,
outputting N̸ = N ′ and salts with equal roots. The reducer B simulates the commitment
environment, forwards A’s hash queries to the collision-resistance challenger, and checks
at A’s output whether the two encoded strings differ. If they are equal, injectivity of
the encoding is broken and the reduction fails; if they differ, a collision is obtained. The
failure event has negligible probability, so the collision advantage of B is at least ε minus
a negligible term. This hop uses only A1, not A3.
O.2 Cheating reduction. Suppose adversary A passes verification on a random
challenge Q with probability δ while its response disagrees with the true table N. The
reducer B builds a partial assignment ρQS from A’s response and gives it to the completion
decider; if ρQS is unsolvable, A’s response could not have passed the protocol test, a
contradiction; if ρQS is solvable, B obtains a table N ′ consistent with A’s response. If
N ′̸ = N, the response is indeed not the true table and B outputs N ′ as the solution of
completion search. Hence the cheating advantage of A is at most the advantage of the
completion search algorithm plus the verification error probability. This hop uses A3.
O.3 Independence of the random challenge. Q is chosen fresh by the verifier in
each session, independent of the commitment root C, of the public S and of the history
of the attacker. If an implementation derives Q from the commitment root, then Q is
correlated with C, the premise “random challenge” in O.2 fails, and the cheating reduc-
tion no longer holds; this is exactly why Section 3.7 rejects the noninteractive version.
Applying the reduction of the interactive protocol verbatim to a noninteractive version
is a common proof flaw.
O.4 Reduction time. The running time of B includes the time to simulate A, the
time to build the partial assignment and one call of completion search. Completion search
is implemented by the algorithm of Theorem 2.1; if the decider costs T(r), the search costs
O(r3(T(r)+r4)); thus the time of B is that of A plus this term. The phrase “polynomial
time” in the security statement is understood in this sense, without hiding the running
time of the A3 algorithm.
O.5 Multiple sessions. If the same key is used for several sessions, the attacker may
31
splice responses of different sessions onto one challenge. The defence is to bind the session
identifier into the leaf commitments and the responses, so that cross-session splicing fails
the path or session check. The multi-session reduction spreads the advantage of A over
the number of sessions, the security loss factor equals the number of sessions; hence
the key rotation period should be written into the rule book, avoiding an unbounded
accumulation of sessions.
P
Formula index and parameter quick reference
P.1 Formula index. The time bound O(r3(T(r) + r4)) of Theorem 2.1 is in Sec-
tion 2.1; the candidate bound 2r3−|S| in Section 2.3; the nonzero count n2 of cyclic group
tables in Section 4.1; the S3 nonzero count 11 in Section 4.2; the 2 valid tables at rank 2
and 6 at rank 3 in Section 4.6; the Grover condition (r3 −|S|)/2 ≥λ in Section 3.4; the
rejection codes E01 to E05 in Appendix M; the six rank 3 labelled tables in Appendix N.
Formulas correspond item by item to the references in the body; there are no isolated
formulas.
P.2 Parameter quick reference.
Table P.1: Parameters: symbol, meaning, suggested lower bound and effect.
symbol
meaning
suggested bound
effect
λ
security parameter
at least 128 bits
salt length and hash output
r
rank
r3 −|S| ≥2λ
table size and search space
|S|
number of public coordinates
at most r3 −2λ
amount of public information
q
challenge size
at least λ
cost of precomputation attacks
m
number of free coordinates
at least 2λ
classical and quantum exhaustion bounds
β
salt length
equal to λ
hiding
P.3 Term index. Associativity axiom: Section 1.1; observation set: 1.2; completion
decision: 1.2; canonical form: 1.3; hardness assumption: 1.4; self-reduction: 2.1; commit-
ment binding and hiding: 2.2; rigidity search bound: 2.3; automorphism impossibility:
2.4; identification protocol: 3.1; security game: 3.5; finite enumeration: Section 4; attack
analysis: Section 5; related work: Section 6. Each term is defined at its first occurrence
in the body; the appendices only index, they do not redefine.
P.4 Reading guidance. For the provable conclusions read the five theorems of Sec-
tion 2 and the lemmas of Appendix K; for the protocol read Section 3 and Appendices G
and O; for the data read Section 4 and Appendices B and N; for the boundary read
Section 5 and Appendix L. The four reading routes are independent; a reader may choose
without reading in page order.
Q
Extension of Theorem 4 and the counterexample boundary
Q.1 Orbit form of Theorem 2.4. Let Aut(N) be the automorphism group of the
fusion table N. For a nonunit object s define its orbit O(s) = {π(s) : π ∈Aut(N)}. If
32
the orbit O(s) has at least two elements, then a single-label scheme whose public key is
only the isomorphism class of N and whose private key is a single label cannot satisfy
perfect correctness, perfect hiding and soundness together on this whole orbit. The proof
is the same as that of Theorem 2.4: the automorphism maps s to another element of the
orbit without changing the public structure, so the transcript distributions of the two
private keys must coincide; a simulator without a secret sampling the same distribution
passes the verification, violating soundness.
Q.2 Fixpoints. If s is a fixed point of some automorphism, its orbit has one element
and the orbit argument does not apply; but this only says that this single label is not
excluded by this symmetry argument, not that all nonunit objects are uniformly safe. If
the protocol allows every nonunit object as a private key, it still falls into some orbit of
size greater than one and fails; if it restricts the private key to fixed points, security needs
a separate analysis, and typically the number of fixed points is too small to form a key
space.
Q.3 Counterexample: the S3 fusion table. The automorphism group of the S3
table has size 1, and every nonunit object is a fixed point. The hypothesis of Theorem 2.4
fails, and the single-label scheme has no symmetry obstruction; but the S3 table has only
3 objects, so the key space is tiny and the attacker can exhaust three labels, and it
cannot serve as a cryptographic scheme. This counterexample shows that “no nontrivial
automorphism” is not a sufficient security condition; it only removes one specific source
of impossibility, while key space size, completion hardness and public information must
be assessed separately.
Q.4 Relation with other negative statements. Theorem 2.4 is not a statement
about the hardness of the completion problem but about label symmetry. It cannot be
used to prove that “all fusion table schemes are insecure”; it narrows the design space
to “the private key must contain the full table or extra information beyond the partial
observation”.
The scheme of Section 3 is designed under this narrowing, but it still
assumes A3. Reading Theorem 2.4 as “fusion category cryptography is impossible as a
whole” enlarges a local impossibility into a global negation, an overclaim.
R
Complexity notation and proof conventions
R.1 Notation.
O(·) denotes an asymptotic upper bound up to constant factors;
Ω(·) an asymptotic lower bound; a polynomial factor means a polynomial in r. T(r)
is the running time of the completion decider, with no extra assumption on the input
encoding length. r3 is the number of triples, r4 the number of quadruples, r5 the naive
bound for checking associativity entry by entry. In probability expressions ε denotes the
advantage of the adversary and δ its cheating probability. All probabilities are taken over
the random salt inside the protocol and the random challenge of the verifier.
R.2 Proof conventions.
Each theorem states its hypotheses first, then gives a
constructive proof or a contradiction. Every use of a standard assumption (collision re-
sistance, random oracle) names the assumption explicitly; every reading from a finite
33
enumeration states its parameter range; every conditional conclusion states “under as-
sumption A3” in the statement. Lemmas in the appendices supply proof details for the
body and introduce no conclusion not stated there. A reader who finds a proof step
relying on an unlisted assumption may trace it in the dependency table of Appendix T
to check whether that assumption is listed explicitly.
R.3 Recomputation conventions. Every integer in the body that comes from an
enumeration must have a corresponding row in Appendix B, N or J; every integer from
a closed form must be given with the formula and the substituted value; every integer
from the literature must carry a reference number. None may be missing. No unchecked
literature value is cited; references serve only as background and tools, not as substitutes
for proofs in this paper.
S
Boundary statement relative to the original “fusion category
public-key” framework
S.1 Retained intuition. The original framework treats the rigidity of fusion cat-
egories as a security resource: once the fusion rules are fixed the F-symbols have only
finitely many choices, so the structure behind the private key cannot be tuned con-
tinuously.
We retain the finite part of this intuition: in the model of commutative,
multiplicity-free, self-dual fusion tables, the number of candidate tables given a partial
observation is at most 2r3−|S|, and the completion problem is therefore a finite search
problem. This bound points in the same direction as “rigidity”, but it is only a count
and not a hardness proof.
S.2 Removed jumps. The original framework inferred “security” from “reconstruct-
ing the fusion rules is hard”, and “quantum resistance” from “noncommutative fusion
rings”. We remove both jumps: first, reconstruction hardness must be written as an ex-
plicit search problem and hardness assumption and cannot be replaced by a phrase such
as “nonlinear equations”; second, there is no known theorem linking noncommutativity
to the speed of quantum algorithms, so the inapplicability of Shor’s algorithm cannot be
taken as a proof of resistance to all quantum algorithms. After removing the jumps fewer
conclusions remain, but each carries explicit conditions.
S.3 Work not yet completed. First, cryptanalysis of A3: a concrete algorithm and
complexity estimate for completing random fusion tables are needed before any parameter
can be judged realistic. Second, the extension to noncommutative tables and multiplicities
larger than one: the pentagon constraint for F-symbols must be handled, while this paper
handles only table associativity. Third, key exchange: this paper gives only identification
and commitment, and a key exchange combining secrets of both sides remains open.
Fourth, security in the standard model: hiding here is in the random oracle model, and
a standard-model version needs another commitment scheme. Fifth, formal verification:
the proofs are paper proofs plus finite enumeration and have not entered a proof assistant.
S.4 Conclusion wording. The conclusion should read: “in the model of commuta-
tive, multiplicity-free, self-dual fusion tables, completion search and decision are equiva-
34
lent, commitment binding and hiding are provable, the candidate count has an explicit
upper bound, and a nontrivial automorphism excludes single-label schemes; protocol se-
curity is conditional on A1 and A3”. It should not read “a quantum-resistant public-key
cryptosystem is proposed” or “fusion category cryptography is proved secure”. The for-
mer is a model with theorems, the latter an unproved claim; separating the two is the
core of this paper.
T
Dependencies of the five theorems and checklist
T.1 Dependency table.
Table T.1: Dependencies: theorem, direct hypotheses, proof location and evidence level.
theorem
direct hypotheses
proof
evidence level
2.1
completion decision, binary coordinates
2.1
proved
2.2
collision-resistant hash, random salt
2.2
proved in the random oracle model
2.3
the four axioms, definitions of r and S
2.3
proved
2.4
transitivity, perfect correctness, hiding
2.4
proved
2.5
the four axioms, enumeration at r = 2, 3
2.5
proved, recomputed
T.2 Check items. First, whether the number of decider calls in Theorem 2.1 is at
most 2r3 and whether the time accounting absorbs r6. Second, whether the collision re-
duction of Theorem 2.2 covers both the equal-encoding and the unequal-encoding cases.
Third, whether the candidate count in Theorem 2.3 is computed from the free coordi-
nates without double-counting the axiom constraints. Fourth, whether the simulator of
Theorem 2.4 depends only on the public table and the automorphism, whether the sound-
ness hypothesis is stated explicitly, and whether computational restrictions are avoided.
Fifth, whether the permutation merging in Theorem 2.5 allows only permutations fixing
the unit. All five must pass for the proof chain to be closed.
T.3 Common errors. Error one: writing “finitely many candidates” as “decidable
in polynomial time”; the count 2r3 is exponential, not polynomial. Error two: writing
“hiding in the random oracle model” as standard-model hiding; the two models differ.
Error three: assuming that the transitivity of automorphism orbits holds for all tables;
the S3 table and the Z4 table are counterexamples. Error four: extrapolating the rank 2
and rank 3 counts of Theorem 2.5 to rank 4; there is no complete enumeration at rank
4 here. Error five: taking the zero associativity mismatch of the cyclic group tables as a
proof for general tables; the cyclic group is only a special case.
T.4 Boundary statement of the proofs. This paper does not prove A3, does
not prove that solving the pentagon equation of a general fusion category is hard, does
not prove standard-model security of the protocol, and does not prove resistance to all
quantum algorithms. Any claim beyond these four is not a conclusion of this paper.
Stating the boundary clearly tells the reader which steps may be quoted directly and
which need new proofs.
35
U
Frequently misread points and clarifications
U.1 Misreading one: “fusion tables are finite, so brute force always works,
so the scheme is secure”. Clarification: a feasible finite search is not polynomial-time
feasibility; the candidate count 2r3 grows exponentially with r and exhaustion is infeasible
for large r. But neither may “infeasible” be read as proved hardness; A3 is an assumption
that needs independent analysis.
U.2 Misreading two: “trivial automorphism implies security”. Clarification:
the S3 table has trivial automorphism yet only 3 objects and an exhaustible key space.
Trivial automorphism removes only the symmetry attack of Theorem 2.4, not exhaustion,
completion or other attacks.
U.3 Misreading three: “Theorem 2.2 says the protocol is zero knowledge”.
Clarification: Theorem 2.2 says only that the commitment value leaks nothing about the
table; opening coordinates in the interaction leaks part of the table. The protocol is not
a zero-knowledge proof and does not meet the definition of zero knowledge.
U.4 Misreading four: “Grover only reduces exhaustion from 2m to 2m/2, so
m ≥λ suffices”. Clarification: to make quantum exhaustion cost at least 2λ one needs
m/2 ≥λ, that is m ≥2λ; taking m ≥λ halves the security strength.
U.5 Misreading five:
“the cyclic group tables show no mismatch up to
n = 24, so all fusion tables are associative”. Clarification: associativity of cyclic
group tables follows from associativity of group multiplication and the enumeration is
only a check; general fusion tables need not be associative, and at rank 3 only 6 of 16
candidates pass.
U.6 Misreading six:
“A3 is a standard assumption”.
Clarification: A3 is
a specific assumption defined in this paper and has not undergone long cryptanalytic
study; placing it alongside the shortest vector assumption of lattice cryptography would
be inappropriate.
U.7
Format
of
the
clarifications.
The misreadings above are paired as
“misreading–clarification” and do not constitute theorems of the body; a reader who
meets a similar statement in a review may quote the corresponding item directly. The
numbering U.1 to U.6 is independent of the body and serves only as an appendix index.
V
Decidability boundary and closed-form check
V.1 Levels of decidability. Three classes of problems appear in this paper with
different complexity levels.
The first is completion decision: given (r, S, obs), decide
whether a fusion table satisfying the four axioms exists; since the candidate space is fi-
nite (at most 2r3), the problem is decidable, and the naive algorithm is exponential. The
second is completion search: output a solution or “none”; by Theorem 2.1 it is equivalent
to decision up to a polynomial factor. The third is protocol cheating: defined under ran-
dom challenges and a computationally bounded attacker, it is not a pure decision problem
and its security rests on A1 and A3. Confusing the three leads to wrong conclusions such
36
as “decidable hence secure” or “exponential hence unbreakable”.
V.2 Closed-form check table.
Table V.1: Closed forms: object, formula, value and check.
object
formula
value
check
cyclic nonzero count
n2
1, 4, 9, . . . , 576
counted per table
cyclic automorphisms
φ(n)
agrees with enumeration
check gcd(a, n) = 1
free candidates
2r3−|S|
2; bound 16 at rank 3
binary enumeration
rank 3 labelled tables
no closed form
6
16 candidates tested
rank 3 classes
6 divided by orbits
3
swapping 1 and 2
Grover condition
(r3 −|S|)/2 ≥λ
Section 5.9 example
substitution
V.3 Nearest boundary. If the model is changed from multiplicity-free to allowing
arbitrary nonnegative integers N k
ij, the candidate space is no longer finite, the counting
bound of Theorem 2.3 fails, and the binary self-reduction of Theorem 2.1 must become
a bounded integer search whose bound depends on the maximum coefficient M; without
a prior bound on M even completion decision may cease to be a finite search problem.
This case is not treated here. If self-duality is dropped, the duality axiom becomes the
existence of a permutation ∗with N k
ij = N j
ik∗, and the rank 3 enumeration space grows
from 9 free bits to a larger space including the duality permutation; this enumeration is
not done here.
V.4 Boundary of Theorem 2.5.
The numbers 2 and 6 of Theorem 2.5 count
labelled tables, not fusion categories. A fusion table may correspond to several F-symbol
systems, or to no fusion category at all; this paper checks associativity only, not the
pentagon equation. Hence Theorem 2.5 cannot be written “there are 3 fusion categories
of rank 3” but only “there are 3 isomorphism classes of commutative multiplicity-free
self-dual fusion tables of rank 3”. The difference in wording is substantial: the former
needs a classification theorem, the latter only an enumeration.
W
Defence-style question list
W.1 Q: why only commutative tables? A: commutative tables correspond to
the Grothendieck ring of braided fusion categories, the structure constants multiply com-
mutatively, and the matrix representation and the associativity check are more direct;
noncommutative tables introduce a duality permutation and noncommuting matrices as
extra variables, not treated here and marked as a boundary in Sections 1.6 and V.3.
W.2 Q: why does binding cover only the commitment and not the whole
protocol? A: commitment binding is a necessary condition of protocol soundness, not
a sufficient one; the protocol also relies on the completion hardness assumption A3 and
on the random challenge. Taking commitment binding as protocol security would miss
cheating paths; the two are proved separately and their conditions stated separately.
W.3 Q: is the reduction of Theorem 2.1 circular? A: no. The theorem reduces
search to decision only and does not assume decision to be easy; it shows that the two
lie in the same complexity class. If decision is easy then search is easy; if search is hard
37
then decision is hard: two sides of the same hardness.
W.4 Q: is the bound 2r3−|S| of Theorem 2.3 too loose? A: it is a loose upper
bound; Sections 4.6 and Appendix N give actual counts at rank 2 and 3 far below it. A
loose bound is still useful: it gives a parameter lower bound and shows that exhaustion is
certain when free coordinates are insufficient; it does not claim tightness and is not used
to estimate actual attack costs.
W.5 Q: why does rank 3 have 6 labelled tables but only 3 isomorphism
classes? A: the unit must be fixed, leaving only the swap of 1 and 2; the six tables pair
into three orbits. This merging can be checked by hand; Appendix N lists the six tables
and the pairing.
W.6 Q: why does the S3 table have trivial automorphism yet only 3 objects?
A: trivial automorphism shows only the absence of the symmetry attack, not a large key
space; with only 3 objects exhaustion is trivial, so it cannot serve as a cryptographic
parameter. This counterexample shows that Theorem 2.4 is a local conclusion.
W.7 Q: is the protocol quantum resistant? A: this paper does not prove re-
sistance to general quantum algorithms.
Grover gives only a square-root speedup of
exhaustion, Shor addresses factorization and discrete logarithms and has no direct re-
lation to our model. A quantum-resistance conclusion needs independent cryptanalysis
and is not given here.
W.8 Q: why is there no key exchange?
A: when both sides hold their own
secret tables, combining two tables and public observations into a common key lacks a
provable combining function and security reduction; this paper does identification and
commitment only and lists key exchange as open, avoiding the confusion of identification
with key exchange.
W.9 Q: why not use a model other than the random oracle model? A: in
the standard model commitment hiding needs a concrete assumption (such as a trapdoor
permutation or a lattice assumption) which is not selected here; in the random oracle
model hiding follows directly from the random salt, which keeps theorem and assumption
separate. Choosing the random oracle model is a scope restriction, not a claim that it
holds in the standard model too.
W.10 Q: what is the greatest limitation of this paper? A: A3 has no indepen-
dent cryptanalytic support, average-case hardness is not proved, general fusion categories
are not treated, and the protocol has neither a standard-model proof nor a key exchange.
All four limitations are stated in Appendices S and T; the paper should be read as a
finite model with a provable boundary, not as a deployable cryptosystem.
X
Recomputation files, readings and hashes
Three
recomputable
items
accompany
the
paper:
the
recomputation
script
recheck-QQH.py, the reading ledger readings-QQH.csv, and the correspondence be-
tween readings and theorems of Table X.1. All three use the standard library only; the
script prints ALL PASS on its last line when it succeeds; every row of the reading ledger
38
states the theorem number it belongs to, and readings without a corresponding theorem
do not enter the ledger.
Table X.1: Readings and the theorems they belong to: reading, value, theorem, how to read it.
reading
value
theorem
how to read it
rank 2 legal tables
2
2.5
2 labelled tables, 2 isomorphism classes
rank 3 isomorphism classes
3
2.5
6 labelled tables split into 3 classes
rank 3 legal tables
6
2.5
6 of 16 candidates satisfy associativity
cyclic group associativity
8
Introduction
n = 1..8 all pass item by item
S3 table associativity
1
Section 4
the 3 × 3 table is associative item by item
Table X.2: The recomputation files: name, content and the first twelve digits of the SHA256
digest.
file
content
SHA256 prefix
recheck-QQH.py
recomputation script
52431742b4c3
readings-QQH.csv
reading ledger
3f85db628d36
The hashes are the first twelve digits of SHA256, which change with a single altered
character and thus verify that the delivered files and the recomputation files are one
version.
The values of Table X.1 are outputs of the running script, not hand-filled;
assertions not covered by the script do not appear in this table.
39
