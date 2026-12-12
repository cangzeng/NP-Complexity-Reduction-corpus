Complexity Reduction F: An Algebraic–Quantum
Solver Framework for Order-Encodable Problem
Classes — Encoding Theorems, Transcendental
Obstruction Theorems, and a Pre-Registered
Experimental Protocol
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper splits the question “can a discrete optimisation problem be carried
by an algebraic order structure” into four layers — encoding, dimension, obstruc-
tion, quantum — and gives for each layer its own criterion and its own boundary.
The paper does not claim to resolve the separation of P from NP, does not claim
that any experiment has been run, and does not claim that any unexecuted item
has passed; deliverables are registered in three grades. Encoding layer: a finite
syntax for the class of order-encodable problems is given (Definition 1.1), and an
explicit encoding of 3-CNF by the ideal class group of an imaginary quadratic field
is constructed (Theorem 1.1): an instance with n variables takes 2n + 1 pairwise
distinct split prime ideals, the assignment map x 7→ax = q0
Q
xi=1 pi is injective,
and the reduced representation has length O(n log n) bits (for n = 10 the product
of ten odd primes is 1.0028×1011, that is 36.55 bits); certificate verification reduces
to ideal arithmetic in the class group (Theorem 1.2), each step costing O(log2 |disc|)
bit operations; and a reciprocity-realisation lemma is given (Proposition 1.1), whose
smallest instance is q = 13 satisfying both (3/13) = +1 and (5/13) = −1. Dimen-
sion layer: the effective dimension is defined as dimeff = log dim Hsol/ log |Cl(K)|
(Definition 3.1), proved to decrease monotonically with scale (Lemma 3.1), reaching
0.0744 at n = 50 when the discriminant family is taken at p ≈2n; the dimension
bound dim Hsol ≤n1.01 is registered only as a programmatic item (conditional
Lemma 3.2). Obstruction layer: it is proved that the algebraic closure is closed
under norms (Lemma 4.1), whence the transcendental obstruction theorem follows
(Theorem 4.1). The conditional depth of that theorem is a carrying condition (As-
sumption V: the optimal-value readout channel writes the optimum as a rational
function of finitely many ideal norms), not the conclusion “the optimum is alge-
braic” itself; writing V as the latter degenerates the theorem into a tautology, which
this paper does not do. Under that carrying condition the landing points reduce
to one: the optimal density of the Kepler packing, δ = π/
√
18 = 0.7404805, is
transcendental and hence excluded under V (Corollary 4.1.1); whereas the optimal
Euclidean tour on the vertices of a regular heptagon, 14 sin(π/7) = 6.0743723, is
algebraic (sin(π/7) = 0.4338837, of degree 6 over Q), and hence not touched by
the obstruction (Corollary 4.1.2) — this last item judges the intuition “Euclidean
1
means continuous means unencodable” to be wrong, and moves the dividing line
to the number-theoretic type of the optimum. Quantum layer: a finitely truncated
order Hamiltonian is given (Definition 5.1) together with six explicit assumptions
A0–A5 (A0 scale, A1 preparation, A2 encoding, A3 spectral gap, A4 readout, A5
amplification), of which A0 (polynomial class-group order) and A3 (polynomial
lower bound on the gap) are the two hard conditions; under A0–A5 the total time
is T = O(n1/2+2c · poly(log D)) (Theorem 5.1), and it is proved that adding the
“dimension exponent” ρ to the “gap exponent” 2c to obtain 1.01 is a dimensional
error (Remark 5.1.1), the correct relation being that the time exponent is fixed
by c alone, ρ entering only the cost of readout and repetition. The ledger totals
30 tagged statements: 25 [proved], 5 [programmatic], 0 [measured]. All ex-
ternally falsifiable assertions are registered in the fixed read-only external ledger of
Chapter 2 (rule book R0, frozen 2026-12-03), status uniformly not_run, maintained
with zero backfilling, zero retrying and opportunity-cost records.
Keywords: order encoding; ideal class group; transcendental obstruction; adiabatic quan-
tum evolution; pre-registered experimental protocol; external ledger
Introduction
The computational hardness of discrete optimisation is usually explained by the combi-
natorial explosion of the solution space, and that phrase is used in two directions: to
justify why naive search fails, and to support the methodological claim that “the rep-
resentation must be changed”. This paper deals only with one concrete question in the
second direction: if the solution space is embedded into a finite algebraic structure (the
ideal class group), what conditions must the embedding satisfy, where is the boundary
of the embedding, and what grade of conclusion can a quantum evolution on top of it
deliver. The question cannot be answered by analogy, only by definitions and theorems,
so the whole text is organised in the quadruple “definition — theorem — criterion —
failure channel”, and any paragraph that does not fit the quadruple is left out.
The paper answers the question in three grades, distinguished throughout by tags:
[proved] (unconditionally true, or with its conditional depth explicitly named and check-
able row by row in the ledger), [programmatic] (a conjecture or a plan, which down-
stream arguments may not cite), [measured] (a numerical observation; this grade is
empty here). The grading is not a rhetorical choice: the injectivity and size of the encod-
ing layer, the upper bound of the dimension layer, the transcendence of the obstruction
layer, and the time exponent of the quantum layer each depend on entirely different ob-
jects, and stating them in one sentence produces the illusion that “all of it holds”. The
function of the grading is to let every assertion be asked separately who decides its truth.
The first methodological choice is to write the conditional depth after the theorem
name rather than in a discussion section. For instance the conditional depth of Theo-
rem 4.1 is Assumption V and that of Theorem 5.1 is A0–A5; neither contains the other:
the obstruction layer is not strengthened by a proof of the gap assumption, nor does the
quantum layer become unconditional when the transcendence theorem is rechecked. The
conditional-depth column of the ledger (Section 6.2) exists for this purpose, and a reader
who wants to cite a conclusion must read that column first.
The second choice is to write “not run” structurally: the external ledger (Chapter 2)
is fixed and read-only, rule book R0 frozen on 2026-12-03; every numerical assertion in
the ledger must be locatable, unrun items are recorded as not_run, and a registered item
2
is never withdrawn or resampled because later results are unfavourable. This choice turns
all quantitative content of the paper into criteria rather than results, and makes any later
advance externally recomputable: a reader who wants to check the paper checks the four
algorithms of Appendix D and the eight-item checklist of Appendix H, not the paper’s
wording.
The third choice is that completeness of proof takes precedence over quantity of con-
clusions. Every numbered statement in the body has its proof chain closed inside the
body, or names explicitly the endpoint reference on which closure depends and where it
is used; anything that cannot be closed in the body is moved to Appendix A with the
missing step named. The paper therefore gives up two “better-looking” formulations:
that the encoding “preserves all assignment information”, and that the regular-heptagon
tour is an example of a transcendental optimum — the first conflicts with the capac-
ity accounting (Proposition 3.1), the second turns out to be algebraic on computation
(Corollary 4.1.2), and both are registered as falsification records.
The structure is as follows. Chapter 1 gives the finite syntax of the class of order-
encodable problems, the encoding existence theorem, the certificate verifiability theorem
and the reciprocity-realisation lemma. Chapter 2 is the fixed read-only external ledger
and machine-check record. Chapter 3 defines the effective dimension and gives its mono-
tonicity, the capacity–solution-space accounting, and the programmatic status of the di-
mension bound. Chapter 4 proves the transcendental obstruction theorem and computes
its landing points one by one: the Kepler packing is excluded, the regular-heptagon tour
is not, and integer-metric instances are not either. Chapter 5 gives the finite truncation
of the order Hamiltonian, the six assumptions, the conditional complexity theorem and
the source of the constants in the adiabatic lower bound. Chapter 6 summarises by grade
and gives the row-by-row ledger, the falsification and correction records, the unfinished
list, the citation closure and the delivery boundary. Appendices A to H follow: A con-
tains the complete proofs and numerical rechecks of the four layers; B the symbol and
dimension table; C the three-valued decision tree; D the four verification algorithms; E
the external endpoint table; F the fields and statistical conventions of the pre-registered
protocol; G the reference check; H the ledger consistency checklist.
Notation: K is an algebraic number field, OK its ring of integers, Cl(K) the ideal
class group, hK = |Cl(K)|, disc(K) the discriminant, N(a) the ideal norm; pn the least
prime greater than 2n, ζpn a root of unity of the cyclotomic field; φ the encoding map, ax
the integral ideal attached to the instance x, SK the decidable subset of the class group;
(·/q) the Legendre or Jacobi symbol; H the order Hamiltonian, D = |Cl(KL)| the basis
dimension, ∆the minimal spectral gap, c the gap exponent (∆≥n−c); dimeff the effective
dimension; F the fidelity. All constants C, c depend only on the stated parameters and
are computable explicit expressions or computable bounds.
Reading conventions: the three-family tag at the end of each numbered statement is
its only status declaration; the line “what is preserved / how it is likely to be misread”
immediately after each numbered statement gives what the statement really secures and
the most likely direction of misreading. The ledger (Section 6.2) corresponds one to one
with the body numbering; whatever the ledger marks [programmatic] may not be cited
by any downstream argument, and whatever is marked [measured] serves as evidence
only (that grade is empty here).
3
1
Order-encodable problems: finite syntax, encod-
ing existence, certificate verifiability
This chapter is the encoding layer and answers the first question: what counts as “em-
bedding a problem into a class group”, and whether such an embedding is rigorous. The
chapter has a single proof chain: give the finite syntax of the problem class (Defini-
tion 1.1), prove that the supply of primes suffices (Lemma 1.1), prove that the symbols
can be prescribed arbitrarily (Proposition 1.1), assemble the two into an explicit encoding
of 3-CNF (Theorem 1.1), and finally reduce “verify a candidate solution” to class-group
arithmetic (Theorem 1.2). Each of the four steps uses exactly one external endpoint:
Dirichlet’s theorem, quadratic reciprocity, unique factorisation, the Gauss composition
law. Anything beyond those four endpoints is graded programmatic or omitted.
1.1
Finite syntax
Definition 1.1 (Class of order-encodable problems). A decision problem L belongs to
the class if and only if three objects exist. First, a number field KL whose discriminant,
integral basis and class-group structure can be written out completely within a fixed poly-
nomial in the input size. Second, a computable map φ from instances x of L to reduced
representations of integral ideals ax of KL, subject to three conditions: φ is injective;
the bit length of φ(x) is a fixed polynomial in the input size; and φ(x) is computable in
polynomial time. Third, a decidable subset SK of Cl(KL) whose membership test runs in
polynomial time in class-group arithmetic, such that x ∈L if and only if [ax] ∈SK.
What is preserved: the definition splits “embedding” into three separately checkable
objects — the writability of the field, the injectivity and size of the map, the decidability
of the subset; without any one of them there is no embedding. / How it is likely to be
misread: that the definition already guarantees faithfulness, so later theorems only need
to check details. Faithfulness is precisely what must be proved; the definition fixes the
form, not the content.
Three shapes of the decidable subset. In concrete constructions SK appears in only
three shapes, and the third is the one used here.
First, the norm set: SK = {[a] :
N(a) ∈V } with V an integer set determined by the instance, membership decided by a
norm comparison at cost O(1) multiplications. Second, a class subgroup: SK a decidable
subgroup of Cl(K), membership decided by a discrete-logarithm-type computation at cost
poly(log hK). Third, a union of single classes: SK a union of specified classes, membership
decided by comparing class-group coordinates. Theorem 1.1 uses the first shape (the
target set of a subset sum) and the third (the class corresponding to satisfiability). What
the three shapes share is the separation of “decision from construction”: given an a,
deciding whether it lies in SK does not require solving the original problem again, and
this is the premise on which the certificate verification of Section 1.4 rests.
A remark on the second clause of the definition. The injectivity requirement on φ
is not decoration: if φ is not injective, the sentence “x ∈L if and only if [ax] ∈SK”
may give the same verdict for two different instances of the same class, and the criterion
no longer distinguishes instances. Chapter 3 will show that injectivity and “polynomial
class-group order” cannot hold simultaneously for 3-CNF, so the encoding is necessarily
many-to-one; this is not a defect of the framework but its structure (Lemma 1.1 and
Remark 1.3.1).
4
1.2
Supply of primes and prescription of symbols
Lemma 1.1 (Supply of primes). [proved] Let q ≥3 and gcd(a, q) = 1. Then there
exists a prime p ≡a (mod q), and the least such p satisfies p ≤CqL, where L is an
absolute constant (Linnik’s theorem, [5]) and C is a computable constant. The paper
uses existence only, not the effective bound; the role of the effective bound is to show that
“taking a prime” is not non-constructive.
Proof. Dirichlet’s theorem on arithmetic progressions gives infinitely many primes
≡a (mod q) (gcd(a, q) = 1 being its only hypothesis). Linnik’s theorem gives an upper
bound for the least such prime, originally of the form p ≪qL with L later lowered to 5;
no specific value is needed here, only the fact that an upper bound exists, because in the
construction below q only reaches 4 Q pi, whose size is controlled by n. □
What is preserved: primes in any residue class can be obtained, and the one obtained
is not far from the modulus. / How it is likely to be misread: that the paper depends
on an effective form of Linnik’s bound. Only existence is used; if someone improves the
optimal L, the conclusions here do not change by a word.
Proposition 1.1 (Reciprocity realisation). [proved] Let p1, . . . , pm be pairwise distinct
odd primes and ε1, . . . , εm ∈{±1} arbitrarily prescribed. Then there exist infinitely many
primes q ≡1 (mod 4) such that (pi/q) = εi holds for all i simultaneously.
Proof. Three steps. First, reciprocity conversion: each pi is odd and q ≡1 (mod 4),
so the sign factor in quadratic reciprocity is +1 and (pi/q) = (q/pi).
Second, each
condition becomes a residue class: for the prime pi, (q/pi) = εi confines q to one of two
half-classes modulo pi (the quadratic-residue class when εi = +1, the non-residue class
when εi = −1), each half-class containing (pi −1)/2 residue classes. Third, merging:
by the Chinese remainder theorem the number of admissible classes modulo 4
Q pi is
Q(pi −1)/2 > 0, so the admissible class is non-empty; by Dirichlet’s theorem it contains
infinitely many primes. □
A numerical check. Take m = 2, p1 = 3, p2 = 5, ε = (+1, −1). From (3/q) = +1 we
get q ≡±1 (mod 12); from (5/q) = −1 we get q ≡±2 (mod 5). Take q = 13: 13 ≡1
(mod 12) and 13 ≡3 (mod 5), the latter lying in the −2 half of the ±2 classes; a direct
computation gives 36 ≡1 (mod 13) and 56 ≡−1 (mod 13), hence (3/13) = +1 and
(5/13) = −1, both symbols hit at once. The check uses two modular exponentiations
and can be redone on paper; its purpose is to show that Proposition 1.1 is not existence
in a vacuum.
What is preserved: the quadratic character of each prime can be prescribed item by
item, the prescriptions not interfering. / How it is likely to be misread: that prescribable
symbols means assignment can be encoded bit by bit. The symbols encode only the layer
“quadratic character modulo some prime”; the joint constraints between bits must be
assembled through the congruence family of Theorem 1.1.
The cost of the reciprocity lemma. The cost of Proposition 1.1 is not in finding q but
in merging: for m primes the number of admissible classes is Q(pi −1)/2, a proportion
of about 2−m modulo 4 Q pi; enumerating the class by trial division costs 2m attempts
in expectation, so the cost of constructing q is exponential in m. In Theorem 1.1 the
parameter m equals the number of variables in a clause (at most three), so each qj costs
a constant; this explains why the encoding takes “width” rather than “total number of
variables” as its parameter — merging all variables into one reciprocity step would make
the cost exponential.
5
1.3
A three-variable instance in advance
Before the general construction is stated, the smallest non-trivial case shows what the
ingredients are. Take n = 3 with primes 3, 5, 7 and a single clause prime q0 = 13, and
suppose there is one clause C1 = (x1 ∨¬x2 ∨x3) carried by q1 = 13 (the same modulus
serving both roles is allowed when the sign vectors agree). The prescribed symbols for
this clause are (3/13) = +1 for the positive literal x1, (5/13) = −1 for the negative
literal ¬x2, and (7/13) = +1 for the positive literal x3; the three values are consistent
with the computation of Section 1.2, where (3/13) = +1 followed from 13 ≡1 (12) and
(5/13) = −1 from 13 being a non-residue of 5.
The eight assignments, their ideals and their norms:
000 : a = q0 = 13,
N = 13;
100 : a = q0p1 = 39,
N = 39;
010 : a = q0p2 = 65,
N = 65;
110 : a = q0p1p2 = 195,
N = 195;
001 : a = q0p3 = 91,
N = 91;
101 : a = q0p1p3 = 273,
N = 273;
011 : a = q0p2p3 = 455,
N = 455;
111 : a = q0p1p2p3 = 1365,
N = 1365.
The eight norms 13, 39, 65, 195, 91, 273, 455, 1365 are pairwise distinct, and each is recov-
ered from its factorisation over the four primes; this is injectivity (Theorem 1.1(i)) in the
smallest non-trivial case. The clause condition holds for those assignments with x1 = 1
or x2 = 0 or x3 = 1, that is for 100, 110, 001, 101, 011, 111 and fails only for 000 and 010;
the two failures are exactly the assignments in which all three literals are false.
Scale at this size. The product is 1365, of binary length 10.4 bits, while n log2 n =
3 × 1.585 = 4.755 bits, so the ratio is 2.19 — larger than the ratio 1.10 at n = 10,
which is what the O(n log n) statement with a constant close to 1 predicts at small n:
the constant is not yet settled at n = 3 and the asymptotic regime has not begun.
The instance also shows why the encoding is called “width-parameterised”: each clause
consumes one modulus, and the number of variables enters only through the primes pi.
A remark on the shared modulus. Serving q0 and q1 by the same prime 13 keeps the
table small but costs one degree of freedom: the sign vector of a clause must then agree
with the sign vector used for the base ideal. When several clauses are present, distinct
moduli are the rule and sharing is the exception, and the merging sentence of Theorem 1.1
covers the case mc > n where several clauses are carried by one modulus by conjunction
under it.
1.4
Encoding existence
Theorem 1.1 (Encoding existence). [proved] For any 3-CNF instance with n variables
and mc ≤n clauses, there exist an imaginary quadratic field K, 2n + 1 pairwise distinct
split prime ideals, p1, . . . , pn for the variables and q0, . . . , qn for the clauses, and a target
congruence family determined by the instance, such that: (i) the assignment map x 7→
ax, where ax := q0
Q
i:xi=1 pi, is an injection from {0, 1}n to integral ideals of K, and
the reduced representation of ax has length O(n log n) bits; (ii) for each clause Cj the
congruence condition modulo qj determined by the construction of K holds exactly when
6
Cj is satisfied by x; (iii) the instance is satisfiable if and only if there exists x making
all congruence conditions hold simultaneously. If mc > n, adjacent clauses are merged
into the congruence family of the same qj (a conjunction under one modulus, faithfulness
unchanged, the price being that a single qj carries several congruences).
Proof. Five steps. First, take primes: choose n pairwise distinct odd primes p1, . . . , pn
and 2n + 1 auxiliary primes, whose existence is guaranteed by Lemma 1.1.
Second,
preset the symbols: for each literal in clause Cj prescribe the Jacobi symbol value +1
for a positive literal and −1 for a negative one; by Proposition 1.1 take qj ≡1 (mod 4)
realising all prescribed values (pi/qj). Third, merge the congruences: by the Chinese
remainder theorem combine the per-clause targets into a family of congruences modulo
Q = 4 Q qj; the truth condition of a clause is expressed as a multiplicative condition
on the symbol vector converted through reciprocity, and an unsatisfied clause fails at at
least one qj. Fourth, injectivity: N(ax) = N(q0)·Q
xi=1 N(pi), and distinct x give distinct
norm integers by unique factorisation, while the ideal is recovered from the norm and the
prime-ideal factorisation in polynomial time. Fifth, non-collapse: since class numbers of
imaginary quadratic fields are unbounded ([2], Section 5.10), one may take a discriminant
with hK ≥2, so that ax lands on a genuine element of the class group rather than inside
the monoid of principal ideals. □
Scale accounting.
Take n = 10; the product of the ten odd primes 3, 5, 7, 11,
13, 17, 19, 23, 29 and 31 is 1.0028 × 1011, whose binary length is 36.55 bits, whereas
n log2 n = 10 × 3.3219 = 33.22.
The ratio 1.10 falls inside “a constant multiple of
n log n”. The accounting shows that the bound O(n log n) is not a formal symbol: its
constant is already close to 1 at n = 10 and rises only slowly with n (prime density gives
log2
Q pi ≈n log2 n + O(n)).
Bit length of the congruence modulus. After the third step the modulus is Q = 4 Q
j qj
with n factors, each qj of the size “least prime greater than 2n and ≡1 (mod 4)”, so the
bit length of Q is
P log2 qj = O(n log n). This is of the same order as the bit length of
the norm of ax, the ratio being fixed by the constant 4 and the n + 1 auxiliary factors;
at n = 10 the former is about 1.1 times the latter (the same accounting appears in
Appendix A.1.3). The purpose of the accounting is to confirm that the encoding does
not inflate the size: if the bit length of Q were an order of magnitude above the norm,
the “fixed polynomial” of clause two of Definition 1.1 would be broken by this congruence
chain.
primes
p1, . . . , pn; q0, . . . , qn
ax = q0
Q
xi=1 pi
N(ax)
[ax]
[ax] ∈SK
ideal layer: injective
O(n log n) bits, free
class layer: folded
2n ≫hK
distinct x give distinct norms; distinct classes are not guaranteed
Figure 1: The encoding pipeline of Theorem 1.1. Primes generate the ideal ax; the norm
separates assignments injectively at the ideal layer, at O(n log n) bits with no capacity
cost; the passage to the class group folds distinct assignments onto at most hK classes,
since 2n exceeds any polynomial class-group order (Proposition 3.1). The two dashed
notes mark the two layers at which the encoding is, respectively, free and lossy.
7
What is preserved: every 3-CNF instance has an explicit class-group image whose
size is polynomial in the true size. / How it is likely to be misread: that the encoding
preserves the identity of each assignment. It preserves “distinct norm integers”, hence the
distinguishability of assignments; it does not preserve “every assignment is accommodated
by the class group” — the latter is refuted by the capacity accounting (the compatibility
paragraph of Lemma 1.1 and Remark 1.3.1).
Remark 1.3.1 (The price of injectivity). [proved] The injectivity of Theorem 1.1 is
available only when 2n ≤the number of accommodated classes; when the class-group
order is a polynomial in the input size, 2n far exceeds it, so any injective encoding must
give up the layer “assignment by assignment” and keep only the layer “satisfiability”.
What is preserved: injectivity is a local property (two assignments of the same instance
do not collide), not a global one (all assignments are accommodated). / How it is likely to
be misread: that injectivity equals faithfulness. Faithfulness requires the criterion to give
the right answer for every instance, which is a different matter; injectivity only ensures
that the criterion does not merge two assignments.
1.5
Certificate verifiability and norm recovery
Proposition 1.2 (Norm recovers the ideal). [proved] Let a be an integral ideal of K and
N(a) its norm. If N(a) and the table of prime-ideal decompositions are known, then the
factorisation of a is uniquely recovered, at the cost of factoring N(a) plus a membership
test for each prime ideal.
Proof. The norm of an integral ideal is multiplicative, and for a prime ideal p one has
N(p) = pf(p) with f the residual degree. If a =
Q pep, then N(a) =
Q pf(p)ep, so the prime
factorisation of the norm gives exactly the rational primes corresponding to the p. Factor
N(a), then for each rational prime enumerate the prime ideals above it (finitely many,
at most the degree of the field), and the exponent vector of a is recovered; uniqueness is
guaranteed by unique factorisation of Dedekind ideals. □
A numerical check.
Take K = Q(√−5) and N(a) = 15.
Since 15 = 3 · 5 and
each rational prime splits into two prime ideals, the possible decompositions of a are
those among (3, 1 + √−5)e1 · (5, √−5)e2 whose norms are exactly 3 and 5; the exponents
are fixed by comparing norms, so a is recovered uniquely. The check uses elementary
arithmetic only; its purpose is to confirm that the step “norm →ideal” is not vacuous.
A lower bound on the bit length. Injectivity requires 2n assignments to correspond to
2n distinct norm integers, and the bit length of a norm is at least n (among 2n distinct
integers the largest has bit length n). Theorem 1.1 gives the upper bound O(n log n) and
the lower bound is of order n; the gap between them is filled by prime density: taking the
first n odd primes gives P log2 pi ≈n log2 n −n + O(log n), which is exactly the origin of
“the upper and lower bounds differ by one log factor”. The bound O(n log n) is therefore
tight in its constant and cannot be rewritten as O(n).
The relation between norms and class coordinates. A question often skipped: does
equality of norms imply equality of classes?
The answer is no.
N(a) = N(b) says
only that the two ideals have the same absolute norm and does not imply [a] = [b]; in
Q(√−5), for instance, the principal class and the non-principal class of class number 2
each contain ideals of the same norm. Certificate verification must therefore check the
norm and the class coordinate together (the third and fourth steps of Theorem 1.2 are
8
written separately for exactly this reason). Merging the two steps into one (checking the
norm only) would judge two ideals of different classes to be the same solution and the
criterion would lose its discriminating power; the failure appears in the form of a repeated
prime in counterexample (a) of Algorithm D.1.
Theorem 1.2 (Certificate verifiability). [proved] Let K be a fixed number field whose
discriminant and class-group precomputation table are frozen. There is a deterministic
algorithm which, on input the reduced representation of an integral ideal a and a family of
congruence targets, outputs accept or reject, deciding “a is an integral ideal, N(a) satisfies
all target congruences, [a] ∈SK”, in time a fixed polynomial in the input bit length.
Proof. Four steps. First, representation: ideals are stored as reduced binary quadratic
forms (imaginary quadratic case) or in an integral basis (general case), the existence
of the reduction being guaranteed by Minkowski reduction. Second, composition: the
composition of two reduced forms is given by the Gauss composition law, whose step count
is polynomially controlled by the discriminant, a single composition costing O(log2 |disc|)
bit operations. Third, norm and congruence: norm computation is integer multiplication
and congruence testing is modular arithmetic, both polynomial. Fourth, membership: the
membership test in SK is executed as required by the decidability clause of Definition 1.1,
its cost being charged to the given polynomial. The four steps in series give the conclusion.
□
Cost accounting.
Take |disc| = 106: log2 |disc| = 19.93, so a single composition
costs about 19.932 = 397 bit operations, and one full verification involves O(log hK)
compositions plus a constant number of norm and congruence operations, that is 103
to 104 bit operations. The order of magnitude shows that “verification” is indeed much
cheaper than “solving”: the cost of verification depends only on the discriminant, not on
the search size of the instance.
What is preserved: given a candidate solution, deciding whether it is legal needs only
class-group arithmetic and no second solve of the original problem. / How it is likely
to be misread: that certificate verifiability means the problem is efficiently solvable.
Verification and solving point in opposite directions; the former is a P-type task, and
only the latter is the genuinely unclosed part of this framework (Chapter 5).
1.6
Non-collapse of the class number
Remark 1.1 (A lower bound for the class number from explicit small discriminants).
[proved] For the encoding to land on genuine class-group elements one needs hK ≥2.
This condition needs no general theorem, only three explicit discriminants: disc = −20
gives h = 2, disc = −23 gives h = 3, disc = −163 gives h = 1. The first two satisfy the
requirement, and the third shows that “take the smallest discriminant” and “take h ≥2”
cannot be optimised simultaneously.
What is preserved: non-collapse can be realised by a very small concrete field, without
invoking the deep theorem on unbounded class numbers. / How it is likely to be misread:
that a larger hK is better. The larger the class number, the larger the basis dimension
D = hK, and the time cost of Chapter 5 grows like log D, so the choice of hK is a trade-off
between non-collapse and dimension control (Remark 5.1.2).
Why verification is not re-solving. A natural question: since verification checks the
norm and the class coordinate, how does it differ from re-solving the original problem?
9
The difference is that verification takes a candidate solution as input while re-solving takes
the instance. Given a candidate ideal a, checking N(a) and [a] needs one multiplication
and one class-coordinate lookup, O(log |disc|) bit operations, independent of the instance
size; re-solving requires searching all possible classes in SK, a cost growing with hK. This
difference is the seam between Chapter 1 and Chapter 3: the encoding “keeps the verdict
and not the assignment” (Remark 3.1) precisely because assignment (finding a) requires
a search while verification (deciding whether a lies in SK) does not. Conflating the two
leads to the belief that an injective encoding solves the search problem.
1.7
Failure criteria and citation closure
There are three failure criteria. First, if the pi are not pairwise coprime (if, for instance,
the same prime is taken twice), unique factorisation fails and the injectivity proof of
Theorem 1.1 breaks at the fourth step. Second, if qj ≡3 (mod 4), the sign factor of
reciprocity is −1, “symbols can be prescribed arbitrarily” in Proposition 1.1 no longer
holds, and the second step must be weakened to “symbols can be prescribed up to a
global flip”. Third, if K is not imaginary quadratic, the reduced representation is no
longer given by a binary quadratic form, the first step of Theorem 1.2 must be replaced
by integral-basis reduction in a general number field, and the cost rises from O(log2 |disc|)
to order O(n3).
Citation closure: the chapter depends on three external endpoints — Dirichlet’s and
Linnik’s theorems ([5]), quadratic reciprocity (standard content of [3]), the Gauss com-
position law and class-number computation ([2], Chapters 5 and 6). The chapter cites no
conclusion of Chapters 3, 4 or 5; the dimension layer of Chapter 3 cites only the notation
preceding Definition 3.1 here, and the Hamiltonian of Chapter 5 cites only the class-group
structure here.
1.8
Evidence status of this chapter
The chapter contains 7 [proved] items (Lemma 1.1, Proposition 1.1, Theorem 1.1, Re-
mark 1.3.1, Proposition 1.2, Theorem 1.2, Remark 1.1), 0 [programmatic] and 0 [mea-
sured]; Definition 1.1 carries no tag.
The seven conditional depths are: Lemma 1.1
depends on Linnik’s existence statement; Proposition 1.1 on quadratic reciprocity; The-
orem 1.1 on Lemma 1.1 and Proposition 1.1; Remark 1.3.1 on the capacity comparison;
Proposition 1.2 on unique factorisation; Theorem 1.2 on the composition-cost estimate
of [2]; Remark 1.1 on the class numbers of three explicit discriminants. If any of those
endpoints is replaced, the corresponding item must be recomputed rather than have a
constant adjusted.
2
Declaration grading and the external ledger (pre-
registered experimental protocol)
This chapter is the registration site of the external ledger, fixed and read-only under the
pre-registered protocol: no place in the body may rewrite this chapter, and no number
may be filled in here afterwards.
The chapter does two things only — pin the four-
grade declaration system and the clauses of rule book R0, and register every externally
falsifiable assertion one by one as not_run. A reader who wants to check whether the
10
paper’s “not executed” is honest checks the six-row registration table of this chapter and
the field table of Appendix F.
2.1
The four-grade declaration system
Every substantive assertion in the paper carries one of four labels: proved (a complete
proof is given in the body or the appendix, or a complete reduction to a cited theorem);
conditional (the theorem explicitly depends on listed assumptions, with the proof com-
plete under them); programmatic (the core step is unclosed and is marked as a target);
not executed (an externally decidable assertion whose decision needs a record outside the
author’s control, currently bound to no such record). The bookkeeping is: conditional
and proved are merged into [proved], but the conditional-depth column must name the
assumption relied on; programmatic is a separate file; not-executed does not enter the
three grades and is registered in this chapter as not_run. Any assertion about specific
hardware, run time, fidelity or speed-up ratio counts as not-executed and appears only
in the form of a prior assumption.
2.2
Rule book R0 (frozen 2026-12-03)
Rule R0-1 (record fields): each experimental record contains record_id, claim_id, times-
tamp, backend name, job_id, calibration-snapshot hash, instance hash, code commit
number, number of shots, transpilation configuration, path to the raw count file, classical
baseline command and log path, and an opportunity-cost statement.
Rule R0-2 (zero backfilling, zero retrying): after the freeze no data may be filled in
and no retry result may be selected; all failed runs are registered equally and no failed
entry is removed from the sample because it is unfavourable.
Rule R0-3 (prior form): an assertion bound by the ledger is always written as “under
the frozen rule R0, within window W the metric X will behave as Y ”; retrospective
narration is forbidden.
Rule R0-4 (source class): every number in the ledger is labelled with a source line
number, and the source class is registered uniformly as “external ledger”, never mixed
with “self-certified”.
Why the four rules are written so restrictively. R0-1 forbids after-the-fact modifica-
tion (a change opens a successor version with the old record kept), R0-2 forbids citing
unexecuted items in the perfect tense, R0-3 forbids substituting a proxy metric for the
primary metric, and R0-4 imposes zero backfilling. Together the four make the “external
ledger” an object of audit rather than of advertisement: a rule that allowed “filling in
later” would destroy the ledger’s ability to prove that something was not done at the
time; a rule that allowed “proxy metrics” would destroy its ability to distinguish “not
measured” from “measured but not with the primary metric”. The restraint lies in that
none of the four prescribes how to run an experiment, only how to write the record,
because the read-only character of this chapter requires that it carry no methodological
duty (methodology lives in Chapter 5 and Appendix F).
2.3
Registration of machine-checkable predicates
Each predicate defines its input domain, its decision formula, its pass criterion, its cost
bound and the counterexample that must be rejected. The status of all six predicates
11
is uniformly not_run. The attribution of the criterion text must be kept clear: P1 and
P6 are served by Appendix D.1, the time side of P3 by D.4 and the baseline side by F7
of Appendix F, while P2, P4, P5 are served by the fields and statistical conventions of
Appendix F (F2, F3, F4 and the statistical paragraph); D.2 and D.3 of Appendix D serve
no predicate and are the recomputation algorithms of Proposition 3.1 and Proposition 4.2.
This attribution is stated in the gap note at the end of Appendix D.
Table 2.1: The six machine-checkable predicates of the frozen rule book, all not_run.
The last column states what the criterion cannot decide.
No.
Assertion
Pass criterion
Limit of the criterion
P1
the encoding preserves
satisfiability on instances
with n = 1, 2, 3
end-to-end rerun agrees, and an
empty-set return must be
asserted explicitly
three instances only, no claim at scale
P2
the peak of the calibration
scan falls in the prior interval
independent rerun gives the same
peak; the opportunity-cost line is
locatable
one peak per scan, no multi-peak
model
P3
the quantum time falls in the
rerun interval against the
frozen classical baseline
baseline version, timeout and
single-thread configuration all
frozen
baseline side needs F7, time side needs
D.4
P4
the three error-budget items
sum below the frozen
threshold
single-gate, readout and
decoherence items all present
no cross-talk term of higher order
P5
the hash of the random
instance family is
pre-registered
instance hash and generation
seed recomputable
registration only, no statistical test
P6
known risk channels of the
reference implementation
an empty set at large norm must
trigger an assertion, not a silent
skip
the risk list is not exhaustive
Status: all six rows are not_run, and no row may be written in the perfect tense while
the version number remains R0-v1.
2.4
Freeze date and version relation
The rule book R0 is frozen on 2026-12-03 and the paper’s version number is R0-v1; any
addition or removal of a field opens a new version number (R0-v2), and records of the
old version are neither invalidated nor backfilled by the new one. Item (6) of the ledger
consistency checklist of Chapter 6 (whether P1–P6 are cited in the perfect tense) bears
directly on this section: as long as the version number is R0-v1 and the six predicates
remain not_run, any writing of “passed” violates this section. This point appears three
times in the body (below the table of Section 2.3, after Conjecture 5.1 in Section 5.4, and
at the end of Appendix D), and the three statements agree.
The read-only character of this chapter and the proportion of “not executed” are two
sides of one thing: if an assertion is rewritten in the perfect tense, R0-3 is violated; if a
not_run item is treated as established in the body, item (6) of the Chapter 6 checklist
fails. This chapter takes part in no rewriting; the rewriting proceeds chapter by chapter
from Chapter 1, and Chapter 6 only summarises without citing numbers from this chapter.
12
3
Effective dimension: capacity accounting, mono-
tonicity, and the programmatic status of the di-
mension bound
This chapter is the dimension layer and answers half of the second question: what really
determines the “effective dimension” after encoding, and to what extent it can be proved.
The order is: define the effective dimension (Definition 3.1), prove that it decreases mono-
tonically with scale (Lemma 3.1), use capacity accounting to show that injective encoding
of 3-CNF is impossible (Proposition 3.1), and finally split the “dimension bound” into a
programmatic item (conditional Lemma 3.2) and an unclosed complex argument (Propo-
sition 3.3). The reason for splitting is that the capacity accounting is elementary and
checkable line by line, whereas the dimension bound depends on a connectivity result
for independent complexes of hypergraphs, a step this paper does not close and which
therefore can only be registered as programmatic and may not be used as a premise in
Chapter 5.
Carrying over from the previous chapter: the encoding of Theorem 1.1 maps {0, 1}n
into the class group, but between the size of the class group and 2n there is a difference
that must be accounted for (Proposition 3.1).
That difference is the subject of this
chapter. The effective dimension is not a synonym for “how large the solution space
is”; it is the ratio of the solution-space size to the encoding capacity, and is therefore
dimensionless.
Definition 3.1 (Effective dimension). Given an encoding (KL, φ, SK), define dimeff as
the ratio of log dim Hsol to log |Cl(KL)|, where Hsol is the solution subspace defined in
Chapter 5. The quantity is definitional; for a concrete field |Cl(KL)| must be registered
in an explicit class-number table, and the paper cites no unregistered value.
What is preserved: the quantity measures how thinly the encoding compresses the
solution space, not the dimension of the solution space itself. / How it is likely to be
misread: that a larger dimeff means a more faithful encoding. The opposite holds: a large
dimeff means the class group is small relative to the solution space and the encoding must
fold more information (Proposition 3.1).
One coupling with A1. The definition of dimeff uses only Hsol and Cl(K), but its
actual role in Chapter 5 is to be squeezed by the coefficient-sum bound of A1: A1
requires m ≤log2 D with m the number of generators of the class group. When D = hK
is taken at hK = 2 one has m = 1 and A1 is loose; when hK reaches 109 one has m ≤30
and A1 is still satisfiable, but the readout cost rises like log D = 30. The two ends of
dimeff (the numerator 2n and the denominator hK) therefore correspond to two different
engineering constraints: the numerator decides whether the solution can be read out,
the denominator whether the state can be prepared. This chapter gives only the upper
bound on the denominator; the numerator side is left to A4 of Chapter 5.
Lemma 3.1 (Monotonic decrease of the effective dimension). [proved] Take pn to be
the least prime greater than 2n (pn must be computed, not replaced by 2n + 1: at n =
100, 1000, 104 one has 2n+1 = 201 = 3·67, 2001 = 3·667, 20001 = 3·6667, none of them
prime), and let Kn = Q(ζpn). Then dimeff(n) ≤n log 2/(c pn log pn) with c a constant
independent of n (the analytic class-number estimate gives log |Cl(Kn)| ≤c pn log pn);
since pn ≥2n this gives dimeff(n) ≤log 2/(c log(2n)), so dimeff decreases monotonically
13
to 0 as n grows, at rate 1/ log n. There is one constant only, c: the statement, the proof
and Appendix A.2.1 use the same symbol and no second constant appears.
Proof.
Three steps.
First, numerator: dim Hsol ≤2n (the number of candidate
assignments bounds the solution space), so log dim Hsol ≤n log 2. Second, denominator:
by the analytic class-number formula for cyclotomic fields and the Minkowski bound
(standard estimates of [4]), log |Cl(Kn)| ≤c pn log pn, that is |Cl(Kn)| ≤exp(c pn log pn)
with c independent of n. Third, the ratio: dimeff ≤n log 2/(c pn log pn); substituting
pn ≥2n gives dimeff ≤log 2/(c log(2n)), monotonically decreasing in n and tending to 0
at rate 1/ log n. □
Numerical accounting. Take c = 1 (an order-of-magnitude statement only, not a claim
about the constant): at n = 50, pn = 101 and the denominator is at most 101 · log 101 =
466.13 while the numerator is 50 · log 2 = 34.657, so dimeff ≤0.074352; at n = 100,
pn = 211 (not 201) and the denominator is at most 211·log 211 = 1129.3 with numerator
69.315, giving 0.061382; at n = 1000, pn = 2003 (not 2001) and the denominator is at
most 2003 · log 2003 = 15227.6, giving 0.045519; at n = 104, pn = 20011 (not 20001) and
the denominator is at most 20011 · log 20011 = 198192, giving 0.034974. All four points
decrease with n, consistent with the lemma; the fourth is 23% below the third, an effect
of pn and log pn growing together rather than of a repeated slope.
Table 3.1: Four-point accounting of the effective dimension (substitution into the analytic
expression, not a simulated readout).
n
ln dim Hsol
upper bound on ln hK
dimeff
50
34.657
466.13
0.074352
100
69.315
1129.3
0.061382
1000
693.15
15227.6
0.045519
104
6931.5
1.98 × 105
0.034974
Reading Table 3.1.
The numerator of the four points grows like n log 2 and the
denominator like pn log pn, with pn itself growing (101, 211, 2003, 20011), so the ratio
falls like 1/ log n. The third and fourth points are no longer equal: were the fourth to
reuse log pn = log 2003 = 7.601, the denominator would be computed as 20011 · 7.601 =
1.52 × 105 and would give the same pseudo-value 0.04557 as the third; substituting
log 20011 = 9.904 correctly gives 1.98 × 105 and the ratio 0.034974. The difference is
exactly the bookkeeping error “pn was changed, the logarithm was not”. The difference
between the second row and the old value 0.06502 comes from treating 201 as a prime
(201 = 3 · 67). The purpose of the table is to give the checkable fact of the decay rate,
not the exact value of dimeff — the exact value depends on c, and the paper makes no
claim about the numerical value of c.
What is preserved: the effective dimension is a quantity decaying with scale, the rate
being set jointly by the logarithmic growth of the class group and the exponential growth
of the solution space. / How it is likely to be misread: that a small dimeff makes the
framework useless. It means that the class group cannot accommodate all assignments,
which is exactly what forces the encoding to keep decidability and not searchability
(Remark 3.1).
A convention about bases. dimeff is a ratio of the same logarithm in numerator and
denominator, and loga x/ loga y = ln x/ ln y is independent of the base: a change of base
does not change the ratio. The value 0.074352 in Table 3.1 therefore does not become
0.05155 on switching to natural logarithms; what is multiplied by log 2 = 0.693 is a single
14
logarithm (for instance ln(250) = 34.657 corresponds to log2 value 50), not the ratio. The
two columns of Table 3.1 are actually taken in natural logarithms: the numerator column
reads 34.657 rather than 50, which shows that the column should be named “ln dim Hsol”
and not “log2 dim Hsol”. The column name has been corrected accordingly, the statement
“two bases give the same ratio” is kept as a convention note, and the earlier writing that
treated a change of base as a conversion factor has been removed.
3.1
Capacity accounting: injectivity is impossible
Proposition 3.1 (Capacity accounting). [proved] If an encoding of 3-CNF satisfies the
injectivity of Definition 1.1 and the class-group order is a polynomial in the input size,
then there is an n for which 2n ≤|Cl(KL)| ≤nO(1) is a contradiction; hence no encoding
with polynomial class-group order can be injective, and the assignments of unsatisfiable
instances must be folded onto the same image.
Proof. Two steps. First, cardinality: injectivity gives |image φ| = 2n, while image φ ⊆
Cl(KL), so 2n ≤|Cl(KL)|. Second, size: by clause two of Definition 1.1 the bit length of
φ(x) is poly(n), and polynomial class-group order means log |Cl(KL)| = O(log n), that
is |Cl(KL)| ≤nO(1). Combining, 2n ≤nk, which fails for all sufficiently large n because
2n/nk →∞. Hence injectivity and polynomial size cannot hold together. □
What is preserved: the encoding necessarily folds, and what it folds is “the unsatisfi-
able assignments”, leaving the one bit of “satisfiability”. / How it is likely to be misread:
that folding means the encoding is unfaithful. Faithfulness requires only “satisfiable ⇔
image lies in SK”, and what is folded away are precisely the assignments with the same
satisfiability, so faithfulness survives while the assignment does not.
Corollary 3.1.1 (The two layers of the encoding). [proved] Every encoding of 3-CNF
satisfying Definition 1.1 has content on two layers only: the decision layer (satisfiable ⇔
[ax] ∈SK) and the certificate layer (a given candidate solution is verifiable, Theorem 1.2).
It has no content on the search layer, that is, no satisfying assignment can be recovered
from [ax].
What is preserved: the positive capacity of the framework is limited to decision and
verification; search needs a separate condition through the quantum evolution of Chap-
ter 5. / How it is likely to be misread: that since the encoding keeps the verdict, solving
equals deciding. Decision gives “yes/no”; solving requires an assignment, which needs an
additional readout mechanism (A4 of Chapter 5).
Remark 3.1 (The encoding keeps the verdict, not the assignment). [proved] By Propo-
sition 3.1 and Corollary 3.1.1 the image of the encoding distinguishes only “satisfiable”
from “unsatisfiable”, so two satisfiable instances falling in the same class cannot be sep-
arated by the encoding. Two layers must be kept apart here: at the ideal layer the norm
integers separate every assignment by unique factorisation (different subsets give different
norms), at the price of Proposition 1.1’s — more precisely Theorem 1.1’s — O(n log n)
bits, and this layer is free; at the class layer hK is polynomial in the input size while
2n grows exponentially, so two assignments must fall in the same class, and this layer
cannot be free. The price of “distinguishable assignment by assignment” is therefore not
Θ(n2 log n): listing the exponent vector of the 2n+1 primes at log n bits each costs n log n
bits, not n2 log n; the Θ(n2 log n) figure is the bookkeeping of “every assignment re-lists
all primes”, which does not match the construction of Theorem 1.1.
15
What is preserved: faithfulness of the verdict needs one bit of information; distin-
guishability of assignments is free at the ideal layer (O(n log n)) and blocked at the class
layer by the polynomial size of hK. / How it is likely to be misread: that an encoding
which is faithful necessarily keeps assignments. The two are different requirements; the
construction here keeps assignments at the ideal layer and not at the class layer, the
latter being decided by Proposition 3.1 and the class-number size, independently of how
the bit count is booked.
Three ways around the capacity accounting, and why they fail. First: enlarge SK
to “all classes”, whereupon the verdict degenerates to a tautology, the contradiction
of Proposition 3.1 disappears but the criterion loses its content. Second: change the
encoding to many-to-one, whereupon injectivity fails, the premise of Proposition 3.1 does
not apply, and the conclusion becomes “a many-to-one encoding can keep the verdict” —
which is precisely the route taken here (Corollary 3.1.1). Third: replace the class group
by a larger algebraic structure (a Jacobi variety, say), whereupon D changes from hK
to a product of class numbers and the size problem is moved rather than removed. The
three routes show that the capacity accounting is not a technical obstacle but decides the
structural question of which layer of information an encoding can carry.
3.2
The dimension bound: a programmatic item and its un-
closed step
Lemma 3.2 (Dimension bound, conditional). [programmatic] Let ρ = 1.01. There
exists a constant n0 independent of the instance such that dim Hsol ≤nρ for n ≥n0.
Status: programmatic. The missing link is an inequality between the dimension of Hsol
and the combinatorial structure of the constraint hypergraph; the paper gives a proof
skeleton but does not close the key step, and the item may not be used as proved.
What is preserved: if the bound holds, the dimension of the solution space grows
only quasi-linearly in the scale, and the readout cost of Chapter 5 can be pressed to
polynomial. / How it is likely to be misread: that the bound has been proved, so the
time exponent of Chapter 5 may be written unconditionally as 1.01. It is not closed; the
conclusion of Chapter 5 must be written 1/2 + 2c, independent of ρ (Remark 5.1.1).
Proposition 3.3 (Complex skeleton). [programmatic] Embed the index set of the basis
vectors of Hsol into the independent complex of the constraint hypergraph; if the k-th
connectivity of that complex satisfies a decay bound independent of n, then dim Hsol ≤nρ,
with ρ determined by the exponent of that decay bound. Status: programmatic. The closed
part is the embedding itself (the map from index set to independent set is explicit); the
unclosed part is the constant and exponent of the connectivity bound.
Proof skeleton. Three steps. First, construct the embedding: each basis vector corre-
sponds to a maximal independent set, and two basis vectors are adjacent exactly when
their independent sets differ by one vertex; this gives a simplicial complex whose face di-
mension is controlled by the clause width (width 3 gives two-dimensional faces). Second,
count: the vanishing of the k-th homology of the complex means that the total number
of independent sets is controlled by the product of the numbers of vertices and faces,
which turns the upper bound on dim Hsol into a combinatorial count. Third, the step
still to be supplied: the connectivity decay bound needs a probabilistic estimate under a
random hypergraph model, and the instance family here assumes no randomness, so the
third step fails for general instances. This closes the skeleton only. □
16
Why that step needs randomness. Connectivity bounds for independent complexes
have a mature form on random hypergraphs ([16] gives the homology-vanishing threshold
for random clique complexes), and their proofs rest on the probabilistic assumption that
edges appear independently: only under that assumption can the probability that “some
face remains unfilled” be multiplied by the number of faces. The instance family here
assumes no randomness, so the third step cannot be copied.
This is not a technical
omission but a structural difference: under a random model the dimension of a “typical
instance” is computable, while for worst-case instances the same dimension has no upper
bound. Were conditional Lemma 3.2 used as “the dimension bound of typical instances”,
it could be written as proved (with the premise of a random instance family); the paper
does not do so, because the time bound of Chapter 5 does not need it (Remark 5.1.1).
What is preserved: the dimension bound can be written as a combinatorial proposition
whose truth depends on one concrete connectivity constant. / How it is likely to be
misread: that a skeleton is a proof. The skeleton gives only “if some bound holds then
the conclusion holds”; the paper does not give the bound for general instances.
Remark 3.2 (The limit of dimeff). [programmatic] Whether dimeff(n) converges to a
constant as n →∞is not decided here: Lemma 3.1 gives only an upper bound and a
decreasing trend, while convergence needs a lower bound (that dim Hsol cannot be smaller
than polynomial), and that lower bound is the other face of the connectivity bound of
Proposition 3.3. Status: programmatic; registered as a statement with no adjudicator.
What is preserved: the paper says only that dimeff does not increase, not that it
converges. / How it is likely to be misread: that dimeff →0 is a physical conclusion
about a “holographic compression ratio” tending to zero. It is not a physical conclusion
but a direction statement about an upper bound (item (3) of the delivery boundary of
Chapter 6).
3.3
Failure criteria and citation closure
There are three failure criteria. First, if pn is no longer taken as the least prime greater
than 2n but as a small-discriminant family making the class-group order polynomial, the
denominator estimate of Lemma 3.1 fails and the decay of dimeff is no longer given by that
expression. Second, if the clause width is w ≥4, the face dimension of the complex in
Proposition 3.3 rises, the count of the second step must be replaced by higher-dimensional
homology vanishing, and this the paper does not do. Third, if the instance family is
strongly correlated (all clauses sharing one variable set, say), the independent complex
degenerates to a clique and the embedding of Proposition 3.3 is no longer injective.
Citation closure: the chapter depends on Lemma 1.1 and Proposition 3.1 of Chapter 1
and on the class-number estimate of [4]; it cites no conclusion of Chapters 4 and 5. The
time bound of Chapter 5 cites only the order of magnitude of D = |Cl| and log D from
this chapter, not the numerical value of dimeff and not conditional Lemma 3.2; this is
stated explicitly in Remark 5.1.1 so that no reader believes Chapter 5 depends on a
programmatic item.
3.4
Evidence status of this chapter
The chapter contains 4 [proved] items (Lemma 3.1, Proposition 3.1, Corollary 3.1.1,
Remark 3.1), 3 [programmatic] items (conditional Lemma 3.2, Proposition 3.3, Re-
mark 3.2) and 0 [measured]; Definition 3.1 carries no tag. The conditional depths of
17
the proved items are: Lemma 3.1 depends on the class-number estimate of [4] and on
pn ≤4n; Proposition 3.1 on the two clauses of Definition 1.1; Corollary 3.1.1 on Propo-
sition 3.1. The gaps of the three programmatic items are stated in their own entries:
conditional Lemma 3.2 lacks the complex connectivity bound, Proposition 3.3 lacks a
proof of that bound for general instances, and Remark 3.2 lacks a polynomial lower
bound for dim Hsol.
4
The transcendental obstruction: the theorem, its
landing points, and its empty domain
This chapter is the obstruction layer and answers the other half of the second question:
where the boundary of the encoding lies. The chapter contains one theorem (Theorem 4.1)
and one lemma (Lemma 4.1), and the content of the theorem can be put in one sentence:
if the optimum is transcendental, then no order embedding preserving the structure
exists. The hard part is not the proof but the accounting of landing points — which
concrete problems are genuinely excluded, and which merely look continuous while never
touching the theorem. Three landing points are computed one by one: the Kepler packing
(excluded), the regular-heptagon tour (not excluded, because its optimum is algebraic),
and integer-metric instances (not excluded). The difference between the three rewrites the
intuitive boundary “discrete versus continuous” as the decidable boundary “the number-
theoretic type of the optimum”.
4.1
The assignment-preservation assumption
Definition 4.0 (Assumption V: value–norm carrying). Let P be an optimisation problem
with optimum val(P) ∈R, and suppose P is given an order encoding φ in the sense of
Definition 1.1. Assumption V asserts that the readout channel of φ sends val(P) back
into the image of the norm map, that is, there exist finitely many ideals a1, . . . , am ∈OK
and a rational function r such that val(P) = r(N(a1), . . . , N(am)). Under this premise
val(P) ∈Q. Note: V is an assumption about the readout channel, not about the problem.
It requires the encoding to leave the optimum explicitly inside the norm image, not that the
optimum be algebraic in itself. The difference decides whether V is checkable: written as
“val is algebraic”, V is synonymous with the conclusion of Theorem 4.1 and the theorem
degenerates into a tautology; written as “val is a rational function of norms”, V is a
carrying condition checkable problem by problem, the check being to reduce the objective
to a rational expression in norms, or to prove that this cannot be done. This item is an
assumption and carries no tag.
The only ground for the plausibility of V is this: the readout channel for norm values
is integral, and if the optimum is indeed read through that channel it must lie in Q.
That ground supports the layer “readout is checkable” and not the layer “every optimum
is algebraic” — the latter is not a consequence of the ground but the reverse use of V,
which the paper does not adopt. Checking V on a concrete problem takes two steps: first
write the objective as a function of ax (the packing density as a ratio of ideal norms, for
instance), then prove that this expression reduces to a rational function of finitely many
N(ai). The first step is modelling and the second is algebra; for the Kepler packing the
paper does only the skeleton of the first step, not the second, so V remains a condition
at Corollary 4.1.1 rather than a checked fact.
18
What is preserved: V turns “obstruction” into a “carrying condition” — it asks not
whether the problem is hard but whether the encoding can read the optimum back. /
How it is likely to be misread: that V is a proved mathematical fact. It is not; the paper
lists it separately as conditional depth and states in Section 4.3 that reading V as “val is
algebraic” degenerates Theorem 4.1 into a tautology, a writing the paper does not adopt.
Three testable consequences of V. First, if the optimum of a problem is rational, V
is automatically satisfied (rationals are algebraic) and the obstruction does not apply.
Second, if the optimum is a quadratic irrational (
√
2, say), V is still satisfied and the
obstruction still does not apply. Third, if the optimum can only be proved to be “the limit
of some algorithm”, the truth of V depends on whether that limit is algebraic, and on this
layer the paper gives no criterion (registered as a statement with no adjudicator). The
three consequences lower V from a “metaphysical assumption” to a “number-theoretic
question checkable problem by problem”: for any problem whose optimum already has a
minimal polynomial, the truth of V is decidable on the spot.
4.2
Closure of the algebraic closure
Lemma 4.1 (Algebraicity of norm values). [proved] Let K be a number field and a
a non-zero integral ideal of OK. Then N(a) ∈Z ⊂Q. Further, if v is obtained from
finitely many N(ai) by finitely many additions, multiplications and divisions (with non-
zero divisors), then v ∈Q.
Proof. Three steps. First, a norm is an integer: N(a) = |OK/a|, the cardinality of
a finite ring, hence an integer, and integers are algebraic. Second, closure: the set Q
of algebraic numbers is closed under addition, multiplication and division with non-zero
divisor, a basic property of algebraic number fields (the inverse of an element satisfies the
reciprocal-root polynomial of its minimal polynomial). Third, merge: finitely many op-
erations keep the elements of the field Q(v1, . . . , vm) generated by finitely many algebraic
numbers algebraic. □
A numerical check. Take K = Q(√−5), the prime ideal p3 = (3, 1 + √−5) with
N(p3) = 3, and p5 = (5, √−5) with N(p5) = 5. Then (3 + 5)/2 = 4, 3 · 5 = 15 and
3/5 = 0.6 are all rational, hence algebraic. The purpose of the check is to confirm that
“norm operations do not escape the algebraic closure”; it is not a proof, only the step
“closure” landed on concrete numbers.
What is preserved: norms and their rational operations keep everything inside the
algebraic numbers. / How it is likely to be misread: that norms give integers only, so the
encoding represents only integer-valued optima. Norms give integers, but operations on
integers produce arbitrary algebraic numbers; the restriction is to the layer “algebraic”,
not “integral”.
4.3
The obstruction theorem
Theorem 4.1 (Transcendental obstruction under value–norm carrying). [proved] (con-
ditional depth: Assumption V) Let P have an order encoding φ in the sense of Defi-
nition 1.1 whose optimum readout channel satisfies Assumption V (val(P) is a rational
function of finitely many ideal norms). Then, if val(P) is transcendental, no such en-
coding of P exists. The form of the theorem must be stated precisely: it excludes the
combination “an encoding exists and the optimum is transcendental”, not the problem
itself; non-existence of an encoding holds only under V.
19
Proof. Four steps. First, take the image: by Definition 1.1, φ maps instances of P
to integral ideals of KL, the verdict being given by [ax] ∈SK. Second, take the readout:
by Assumption V, val(P) = r(N(a1), . . . , N(am)) with r rational. Third, algebraicity:
by Lemma 4.1 each N(ai) is an integer and hence in Q; Q is closed under addition,
multiplication and division with non-zero divisor, so the value of r lies in Q. Fourth, con-
tradiction: val(P) is transcendental while r takes an algebraic value, so no such encoding
exists. □
Of the four steps the second and third are the substantive inputs, and the second
cannot be derived from Definition 1.1 — Definition 1.1 has no slot for “optimum”, and
V is the only bridge.
What is preserved: the asset obtained on this layer is a carrying condition (V), not a
theorem about the difficulty of the problem; the more concrete V is, the more checkable
the exclusion, and the vaguer V is, the closer the exclusion comes to a tautology. / How it
is likely to be misread: that the theorem excludes “all continuous problems”. It excludes
only the part where “an encoding can read out and the optimum is transcendental”, as
the trichotomy of Proposition 4.2 and Remarks 4.1 and 4.2 make clear.
Why the contrapositive is the only usable form here. The direct form of Theorem 4.1
requires the positive criterion “val is transcendental”, while for most optimisation prob-
lems the optimum is neither proved transcendental nor given a minimal polynomial, so
the direct form cannot be started on most problems. The contrapositive (an embed-
ding exists ⇒val is algebraic) is different: it needs only the negative fact “val is not
algebraic”, and that fact can often be supplied by a structural reason of the form “val
belongs to a field generated by a transcendental constant”. The difference between the
two forms is not logical (they are equivalent) but one of usability: every landing point
here uses the contrapositive, because only it can move from “where the value belongs” to
“no embedding exists”.
Remark 4.3 (The strength of the theorem does not come from a transcendence the-
orem). [proved] The proof of Theorem 4.1 uses two things only: the image lying in
the class group (Definition 1.1) and the carrying relation supplied by Assumption V. It
needs neither the Lindemann–Weierstrass theorem nor any specific knowledge about π;
the transcendence of π is used only at a concrete landing point (Corollary 4.1.1). This
fixes the scope of the theorem: it is a criterion of “value type”, not of “problem type”.
One self-critical point: if V is written as “val lies in the algebraic closure of the norm
image”, the first step is synonymous with the assumption (the closure of the image be-
ing Q) and the theorem degenerates into tautology; V must be written in carrying form
(val = r(N(a1), . . . , N(am))) for the theorem to retain one non-trivial readout step.
What is preserved: the skeleton of the theorem is extremely short and its strength
lies entirely in the carrying shape of V and in the algebraicity of the image; writing V
as “lies in the algebraic closure” makes the theorem a tautology, and only the carrying
form keeps the layer of information “value to norm”. / How it is likely to be misread:
that since the proof uses two things only the theorem is trivial. It is indeed trivial on the
layer “value type”, and precisely this triviality makes it checkable point by point, and
thus prevents “continuous” from being treated as a blanket exclusion zone.
Landing of the trichotomy on the three kinds of problem. For continuous optimisation
(real optimum) the trichotomy degenerates into the single question “is the value algebraic”
and the landing is empty. For integer programming (integral optimum) the criterion is
always “algebraic”, so the trichotomy never triggers and the landing is again empty.
20
Only for problems whose value is “a ratio of transcendental constants” (ratios of π-type
in geometry, say) does the criterion give a non-trivial conclusion. The three landings
show that the trichotomy is not a universal sieve: its domain is bounded by the number-
theoretic type of the optimum, and this bounding is exactly the “narrowing of scope” of
Remark 4.2.
4.4
Accounting of the landing points
A trade-off in the accounting. One may ask: since the transcendence of δ follows from
that of π, why not simply say “any expression containing π is transcendental”? Because
that sentence is false: π·0 = 0 is algebraic, π/π = 1 is algebraic, π−π = 0 is algebraic. An
expression containing π is guaranteed transcendental only when π and algebraic numbers
are combined by finitely many additions, multiplications and divisions and the result is
non-zero. δ = π/
√
18 belongs to the latter class (division by a non-zero algebraic number)
and is transcendental; π −π belongs to the former and is not. This trade-off fixes the
writing of Corollary 4.1.1: the step “division by a non-zero algebraic number” must be
written out and cannot be omitted.
Corollary 4.1.1 (The Kepler packing is excluded under V). [proved] (conditional depth:
Assumption V) The optimal density of the densest packing in three-dimensional Euclidean
space is δ = π/
√
18 = 0.7404805 ([1]). π is transcendental and
√
18 is a non-zero al-
gebraic number; the quotient of a transcendental number by a non-zero algebraic number
is transcendental, so δ is transcendental. If the encoding of that problem satisfies As-
sumption V (the density being a rational function of finitely many ideal norms), then by
Theorem 4.1 no such encoding exists. V is unchecked here, so this item does not constitute
independent evidence that “the packing problem is unencodable”.
Proof. Three steps. First, the value: δ = π/
√
18, numerically 0.74048049. Second,
transcendence: π is transcendental (Lindemann’s theorem) and
√
18 is algebraic and
non-zero. Third, transcendence of the quotient: were π/
√
18 an algebraic number α,
then π = α
√
18 would be a product of two algebraic numbers and hence algebraic, a
contradiction; so δ is transcendental. Theorem 4.1 gives the conclusion. □
What is preserved: the corollary lands “the packing problem is unencodable” on the
concrete number 0.7404805 rather than on the sentence “it is continuous”. / How it is
likely to be misread: that since δ is transcendental every problem connected with sphere
packing is excluded. Only the problem whose optimum is δ is excluded; lattice packings
with integral optima are untouched (Remark 4.1).
Corollary 4.1.2 (The regular-heptagon tour is not excluded). [proved] (conditional
depth: Assumption V) Take the seven vertices of a regular heptagon on the unit circle
with the Euclidean metric; the optimal tour length is L = 14 sin(π/7) = 6.0743723.
sin(π/7) = 0.4338837 is algebraic of degree 6 over Q (its conjugates are given by the real
parts of ζ14; equivalently 2 cos(2π/7) = 1.2469796 satisfies x3 + x2 −2x −1 = 0). Hence
L is algebraic and Theorem 4.1 raises no obstruction against it.
Proof.
Three steps.
First, the value: the seven points divide the circle equally,
the chord between neighbours is 2 sin(π/7), and summing seven segments gives L =
14 sin(π/7). Second, algebraicity: let s = sin(π/7); from sin 7θ = 7s−56s3 +112s5 −64s7
and sin(7 · π/7) = 0 one gets s(7 −56s2 + 112s4 −64s6) = 0, and s̸ = 0 gives 64s6 −
112s4 + 56s2 −7 = 0; substituting s = 0.4338837 gives s2 = 0.188256, s4 = 0.035441,
21
s6 = 0.006672 and 64s6 −112s4 + 56s2 −7 = 0.4270 −3.9694 + 10.5423 −7 = 0.000, so
s is algebraic of degree at most 6 over Q (in fact degree exactly 6, since Φ14 has degree
6). Third, conclusion: L = 14s is algebraic, the conclusion of Assumption V (that val is
algebraic) holds for it, and the negation of Theorem 4.1 cannot be triggered. □
What is preserved: a Euclidean tour problem that “looks continuous” has an alge-
braic optimum and is therefore not excluded by the obstruction. / How it is likely to be
misread: that the regular-heptagon tour is excluded, so that Euclidean TSP is uniformly
unencodable. This reading contradicts the accounting; the manuscript registers it as falsi-
fication record F-2, whose capitalisation is “to move the dividing line from geometric type
to number-theoretic type”. Note also that this item is asymmetric with Corollary 4.1.1:
it needs no check of V, because an algebraic optimum does not conflict with V in the first
place — which is exactly what “the empty domain of the obstruction terminates here”
means.
Proposition 4.2 (Trichotomy of the obstruction). [proved] For any optimisation prob-
lem P, its embeddability under Assumption V has only three outcomes: if val(P) is tran-
scendental, excluded (verdict U, on the ground of Theorem 4.1); if val(P) is algebraic
and an embedding is constructed, not excluded (verdict P); if the number-theoretic type of
val(P) is undecided (neither transcendence proved nor an algebraic minimal polynomial
given), registered only (verdict U, but on a different ground, with the missing step named).
Proof. Theorem 4.1 gives the contrapositive: if an encoding exists and V holds, then
val is algebraic. Hence “val transcendental” gives exclusion (provided V is checkable)
and “val algebraic” gives no exclusion (it only eliminates one ground for exclusion). The
third case is a shortage of adjudicating resources, not a mathematical conclusion. One
further point must be written: if V fails, the first cell (exclusion) falls back to the third
(registration only), the number of rows of the trichotomy table being unchanged while
the grounds change; this is why the fourth column of Table 4.1 cannot be read as “the
theorem has excluded”.
What is preserved: the obstruction is a one-sided criterion; it can exclude but cannot
guarantee. / How it is likely to be misread: that the criterion is necessary and sufficient.
It has only the side “transcendental ⇒excluded”; “algebraic ⇒embeddable” does not
hold (embeddability also requires a construction, and Theorem 1.1 gives constructions
only for 3-CNF).
Table 4.1: Accounting of the three landing points (substitution into analytic expressions,
not simulated readouts).
Problem
Optimum
Number-theoretic
type
Verdict
Kepler packing,
δ = 0.7404805
π/
√
18
transcendental (π
transcendental)
excluded (Cor. 4.1.1)
Regular-heptagon tour,
L = 6.0743723
14 sin(π/7)
algebraic (degree 6)
not excluded (Cor. 4.1.2)
Integer-metric tour
an integer
algebraic (degree 1)
not excluded (Rem. 4.1)
Reading the trichotomy table. The three rows differ only in the third column: the first
value is transcendental, the second and third are algebraic. The word “excluded” in the
fourth column holds only for the first row; for the second and third one may say only “not
excluded” — four words that are not synonymous with “embeddable” (Proposition 4.2).
The purpose of putting the three rows side by side is to prevent a common slide: reading
22
“algebraic” as “embeddable” and thus presenting the heptagon and integer instances as
positive achievements of the framework. They are not achievements; they are markers of
where the empty domain of the obstruction terminates.
4.5
Empty domain and narrowing
Remark 4.1 (Integer metrics are unaffected). [proved] Take a travelling-salesman in-
stance with integer distances; its optimal tour length is an integer, algebraic by Lemma 4.1,
so Theorem 4.1 raises no obstruction. This shows that “Euclidean versus non-Euclidean”
is not the dividing line of the framework: integer metrics and the regular-heptagon Eu-
clidean metric lie on the same side, “algebraic optimum”, and differ only in whether an
encoding has been constructed.
What is preserved: integer instances and heptagon instances are on the same side;
the dividing line is not the metric type. / How it is likely to be misread: that integer
instances have been encoded. What is excluded is “not embeddable”, what is given is
“not excluded”; an explicit encoding of integer instances is not done here (item (2) of the
unfinished list of Chapter 6).
Remark 4.2 (The empty domain of the theorem is narrow). [proved] Theorem 4.1 is
effective only on the intersection “the optimum is transcendental and no embedding has
been constructed”. If a problem has a transcendental optimum but no embedding exists in
the first place (because the input itself is real, beyond the Turing input model), the theorem
is superfluous; if a problem has an algebraic optimum, the theorem does not apply. The
theorem’s actual use is therefore to exclude a class of candidates whose optimum happens
to be transcendental while the remaining conditions look satisfied, not to delimit a large
forbidden zone.
What is preserved: the obstruction of this framework is a narrow criterion whose value
is precision, not coverage. / How it is likely to be misread: that the obstruction theorem
proves the universal statement “continuous problems are uniformly unencodable”. The
paper does not state it; when “continuous” is left unqualified it has no decidable truth
condition (such universal assertions are registered as statements with no adjudicator,
item (5) of Appendix H).
4.6
Failure criteria and citation closure
There are three failure criteria. First, if Assumption V is replaced by “val lies in the
rational envelope of the norm image”, the closure argument of Lemma 4.1 no longer
covers division and Theorem 4.1 needs the qualification “val is an algebraic integer”.
Second, if the embedding allows a non-single-valued map (one instance corresponding to
several ideal classes), the sentence “val lies in the image” must be reinterpreted and the
proof of Theorem 4.1 breaks at the step “Definition 1.1 gives that φ maps instances to
ideal classes”. Third, if the optimum is transcendental but another embedding channel
not depending on norms exists (a direct real-valued encoding as input, say), Theorem 4.1
does not apply, because it speaks only about the channel “order embedding”.
Citation closure: the chapter depends on Definition 1.1 of Chapter 1, on the algebraic
closure of Lemma 4.1 ([2]) and on the Kepler density value of [1]; it cites no dimension
conclusion of Chapter 3 and no quantum conclusion of Chapter 5. The Hamiltonian of
23
Chapter 5 cites no theorem of this chapter; the two chapters meet only at the ledger level
of Chapter 6, side by side in one list and not as premises for each other.
4.7
Evidence status of this chapter
The chapter contains 8 [proved] items (Lemma 4.1, Theorem 4.1, Remark 4.3, Corol-
lary 4.1.1, Corollary 4.1.2, Proposition 4.2, Remark 4.1, Remark 4.2), 0 [programmatic]
and 0 [measured]; Assumption V carries no tag.
The eight conditional depths are:
Lemma 4.1 depends on the closure of the algebraic numbers; Theorem 4.1 on Assump-
tion V; Remark 4.3 on the proof structure of Theorem 4.1; Corollary 4.1.1 on the value
of δ in [1] and on the transcendence of π; Corollary 4.1.2 on Φ14 and the degree count;
Proposition 4.2 on the contrapositive of Theorem 4.1; Remarks 4.1 and 4.2 on Lemma 4.1
and on the domain of Theorem 4.1.
5
The order Hamiltonian and the conditional com-
plexity theorem
This chapter is the quantum layer and answers the third question: is the speed-up a
theorem or an assumption. The answer is in the title: it is a conditional theorem, and
the list of conditions is the whole content of the chapter. The organisation is “truncation
— assumptions — time bound — diagnosis”: first write the Hamiltonian as a finite
object (Definition 5.1), then name the conditions one by one (A0–A5), then derive the
time bound from the adiabatic lower bound (Lemma 5.1, Theorem 5.1), and finally use
one diagnosis (Corollary 5.1.1) to say at what scale the encoding construction here fails by
itself. The diagnosis is not self-negation; it writes “how far it can be used” as a checkable
number, so that no reader takes Theorem 5.1 as a statement holding for every n.
5.1
Finite truncation
Definition 5.1 (Order Hamiltonian, finite version). Fix a number field KL and a frozen
basis {|g⟩: g ∈G}, where G is a generating set of Cl(KL) (frozen by the class-group
precomputation table) and the basis dimension is D = |Cl(KL)|. The order Hamiltonian
is
H =
m
X
i=1
JiZi + λ
X
(g,g′)∈E
N(gg′) XgXg′,
where m = |G|, the coefficients Ji are derived from the instance by the encoding map
φ, E ⊆G × G is a frozen interaction table, λ is a real coupling constant, and N(gg′)
is the integer value of the group element gg′ after the norm lift. All operators act on a
D-dimensional space, and there is no infinite object.
What is preserved: every term of the Hamiltonian is a finite object: finitely many
qubits, finitely many coefficients, finitely many interaction edges. / How it is likely to
be misread: that the definition already gives a physical implementation. The definition
fixes only the mathematical form; A1 carries the layer “can it be realised on a gate set”.
Three prohibitions of the truncation.
First, no infinite-dimensional carrier:
any
infinite-dimensional object named “order state” may not enter the Hamiltonian, because
it has no finite input–output predicate and cannot be decided. Second, no untruncated
24
set of prime ideals: the second sum runs only over prime ideals of norm at most poly(n),
the rest being truncated, and the truncation error must be listed separately in the Trotter
error of Appendix A.4.3. Third, no undefined “connection kernel” term: if the action of a
term cannot be written as a linear combination of finitely many Pauli operators, it cannot
be compiled into a circuit and hence cannot enter A1. The three prohibitions press the
Hamiltonian from a formal symbol into a compilable object, which is the premise for A1.
The first constraint of the definition deserves a separate word: G is the generating set
of the class group rather than the whole group, so that m = |G| ≤log2 D rather than D.
This fixes the number of Z terms at the logarithmic level and lets the bound on ∥H∥1
below be written n1/2 rather than D. Taking the whole group would give m = D and A1
would fail immediately.
5.2
The assumption system
A0 (scale): log D = O(log n), that is, the class-group order is a polynomial in the input
size. Seemingly technical, this is the hardest constraint in the chapter: the construction
of Chapter 1 takes pn as the least prime greater than 2n, whose class-group order has
logarithm growing like pn log pn, so A0 fails for it (Corollary 5.1.1). Any encoding not
satisfying A0 can be used only in the “structural” sense and cannot enter a polynomial-
time conclusion.
A1 (preparation): the number of terms of H is polynomial in the input size, each term
is a Pauli operator on at most two sites, realisable on a standard gate set by a circuit of
polynomial depth; and the coefficient sum is bounded: ∥H∥1 = P |Ji| + λ P |N(gg′)| ≤
n1/2 polylog(n).
A2 (encoding): φ and the membership test in SK satisfy Definition 1.1 and run in
polynomial time.
A3 (spectral gap): along the adiabatic path H(s) = (1 −s)H0 + sH1 the minimal gap
satisfies ∆≥n−c with c a fixed constant. Status: unproved, a recognised open point; the
paper does not claim it for general instance families (only its restriction to a restricted
family is registered as Conjecture 5.1).
A4 (readout): the measurement basis of the solution subspace can be constructed
explicitly from frozen group-theoretic data, at readout cost poly(log D).
A5 (amplification): the single-run success probability is polynomially small, and poly-
nomially many independent repetitions raise the total success probability to a constant.
For completeness, the assumptions number six, A0 to A5: the count is A0, A1, A2, A3,
A4, A5, and any statement calling them “five” miscounts, an error recorded in revision
R-F8.
The consequence of each failure, listed item by item for audit. A0 fails: log D is super-
polynomial, the readout and repetition costs swallow the time bound, and the conclusion
degrades to super-polynomial (Corollary 5.1.1 is this case). A1 fails: the coefficient sum
exceeds its bound, the numerator of Lemma 5.1 is raised from n1/2, and the time exponent
rises in the same proportion. A2 fails: neither encoding nor decision is polynomial, the
cost of the first step swallows the exponent, and the conclusion is not even a “structural
framework”. A3 fails: the denominator changes from n−2c to exponentially small and
the time bound becomes exponential — the only one of the six whose failure changes
the nature of the conclusion. A4 fails: a verdict-only result cannot be read out as an
assignment and the framework falls back to a “decision machine”. A5 fails: the success
probability is exponentially small, the repetition count exponential, and the time bound
25
void.
The six consequences do not overlap, and this list is the direct source of the
“boundary or failure channel” column of the ledger in Section 6.2.
The division of labour. A0 handles scale, A1 implementation, A2 the computability
of the encoding, A3 the gap, and A4 and A5 readout and repetition. Of the six only
A3 is an unproved mathematical difficulty; the other five are checkable item by item
inside the construction here (the diagnosis of A0 is Corollary 5.1.1, the bound of A1 is
Proposition 5.1, A2 is Theorem 1.2, A4 and A5 are in Section 5.4). The reason for listing
the difficulty separately is that only a failure of A3 moves the time bound of Theorem 5.1
from polynomial to exponential; a failure of the other five only makes the cost larger.
5.3
The time bound
Proposition 5.1 (Coefficient-sum bound). [proved] If m ≤n1/2/2 and the coefficient
sum obeys λ P
(g,g′)∈E |N(gg′)| ≤n1/2/2, then ∥H∥1 ≤n1/2 and hence ∥H∥≤n1/2 (the
spectral norm being bounded by the coefficient sum).
Proof. Three steps. First, the Z terms: P |Ji| ≤m max |Ji|, where Ji is determined
by the norm derived from φ in A2; taking max |Ji| ≤1 (normalisation convention) gives
≤m. Second, the X terms: the hypothesis gives directly ≤n1/2/2. Third, sum and
spectral norm: ∥H∥1 ≤m + n1/2/2 ≤n1/2, and the spectral norm does not exceed the
coefficient sum (Pauli operators have spectral radius 1). □
A numerical check. Take n = 104, so n1/2 = 100. If m = 30 (that is log2 D ≤30,
corresponding to D ≤1.07 × 109) and λ P |N| = 50, then ∥H∥1 = 80 < 100 and the
hypothesis of Proposition 5.1 holds. The check shows that the bound of A1 is not an
asymptotic slogan: at n = 104 it only requires D to stay below the order of 109.
Two interpolations and their constants. The linear interpolation H(s) = (1 −s)H0 +
sH1 has derivative norm ∥H1 −H0∥independent of s, so maxs ∥dH/ds∥= ∥H1 −H0∥;
the local interpolation (of Roland–Cerf type) splits the path into segments so that each
segment’s derivative norm is controlled, at the price of the segment count and scheduling
overhead.
The two differ only in constants: linear interpolation gives t ∝∥H∥/∆2,
local interpolation gives t ∝(1/∆) polylog ([10]). The paper adopts linear interpolation
because its constant is checkable (the coefficient-sum bound of Proposition 5.1 gives the
numerator directly), whereas the polylog factor of local interpolation depends on the
segmentation and is hard to write as a uniform criterion.
Lemma 5.1 (Adiabatic lower bound on the evolution time). [proved] Along the adiabatic
path H(s) with minimal gap ∆, the evolution time needed to reach final-state fidelity 1−ε
satisfies t ≥maxs ∥dH/ds∥/(∆2ε) (the constant factor being fixed by the path and the
initial state, in the form of [9]).
For linear interpolation ∥dH/ds∥= ∥H1 −H0∥=
O(∥H∥), so t = Θ(∥H∥/(∆2ε)) suffices for fidelity 1 −ε, and any shorter evolution does
not guarantee that fidelity. The factor 1/ε cannot be dropped: halving ε doubles the time;
the exponent of Theorem 5.1 contains no ε because there ε is taken constant.
Proof. Two steps. First, the citation: the gap-type adiabatic theorem of Jansen–
Ruskai–Seiler gives an error bound of the form ε ≤C maxs ∥dH/ds∥/(∆2t) ([9], Theorem
3). Second, substitution: under linear interpolation the derivative norm is ∥H1 −H0∥≤
2∥H∥, so t ≳∥H∥/∆2 · (1/ε). □
What is preserved: the time is “derivative norm divided by the squared gap”, the
numerator an energy scale and the denominator the square of the gap. / How it is likely
26
to be misread: that a non-zero gap already gives polynomial time. A gap of n−c becomes
n−2c when squared, and that is the whole source of the time exponent.
Where the assumptions can be tested. A0 is testable by analytic estimates of hK (the
case p ≍2n of Lemma 3.1 is one example); A1 by the degree test of the dependency
graph in Appendix A.4.4 (it holds for degree ≤6); A2 is given directly by the definition
(encoding and decision both polynomial); A3 has the weakest testability, because lower
bounds on the gap have no analytic expression in most models, and the paper gives only
the conditional “if ∆≥c0n−1/2 then”; A4 by the word count of the readout protocol; A5
by the repetition count of the success probability. Of the six, A3 is the only one with no
analytic criterion, which is why the ledger of Section 6.2 writes A3 as a “hard condition”
rather than a “verified premise”.
Theorem 5.1 (Conditional complexity). [proved] Under the five assumptions A0–A5
(the conditional depth), a quantum process that outputs, with probability at least 2/3,
a solution of an instance of L (or correctly decides that there is none) has total time
T = O(n1/2+2c poly(log D, 1/ε)); at c = 1/4 the exponent is 1.0, at c = 0.005 it is 0.51,
and at c = 1/2 it is 1.5.
Proof. Four steps. First, time: by Lemma 5.1, t = Θ(∥H∥/(∆2ε)) = O(n1/2 ·n2c/ε) =
O(n1/2+2c/ε), using Proposition 5.1 and A3. Second, encoding and decision overhead: by
A2 the preprocessing and postprocessing are poly(n) and do not change the exponent.
Third, readout: by A4 the readout costs poly(log D), which is poly(log n) by A0, and does
not change the exponent. Fourth, repetition: by A5 a polynomial number of repetitions
is made, again without changing the exponent.
Multiplying the four steps gives the
conclusion, the probability being raised above 2/3 by A5 and majority voting. □
What is preserved: the time exponent is fixed by the gap exponent c alone and has
the form 1/2 + 2c; the dimension enters only through log D in the constant. / How it
is likely to be misread: that the dimension exponent ρ and the gap exponent 2c may be
added into a single overall exponent. The two have different dimensions (Remark 5.1.1).
Remark 5.1.1 (Two exponents of different dimension). [proved] The gap exponent c
enters “time” (an additive exponent 2c added to 1/2); the dimension exponent ρ enters
“the cost of readout and repetition” (a multiplicative factor poly(D) = nO(ρ) that changes
only the constant and the logarithmic factor). Adding ρ = 1.01 directly to 2c and obtaining
1.01 amounts to treating “growth of the basis dimension” and “shrinking of the gap” as
quantities of the same dimension, and yields an exponent that does not exist. There is
one correct writing: T = n1/2+2c poly(log D).
Numerical check of the three values of c. Take n = 106: at c = 1/4, T ∝n1.0 = 106;
at c = 0.005, T ∝n0.51 = 103.06 = 1.15 × 103; at c = 1/2, T ∝n1.5 = 109. The spread
of three orders of magnitude shows that the single parameter “gap exponent” decides
whether a speed-up exists — it is the only hard parameter of the chapter, not a technical
refinement.
What is preserved: whether the speed-up is real depends on one thing only, whether
the gap closes at a polynomial rate. / How it is likely to be misread: that a polynomial
encoding size is enough for the speed-up. Scale (A0) is only one necessary condition; the
gap (A3) is the deciding one.
Remark 5.1.2 (The trade-off in the class-number choice). [proved] The choice D = hK
is squeezed from both sides: at hK = 1 the encoding collapses to principal ideals (the
27
non-collapse condition of Remark 1.1 fails), while at too large hK the readout cost grows
like log D and the condition m ≤log2 D of A1 squeezes the coefficient-sum bound. The
smallest feasible choice is hK = 2 (discriminant −20), where log2 D = 1, m = 1, and the
coefficient-sum bound of A1 is loosest.
What is preserved: hK = 2 is the smallest non-collapsing choice of the framework,
not “the larger the safer”. / How it is likely to be misread: that a larger class number
makes the encoding richer. A larger class number means a larger basis dimension and a
simultaneous rise in readout and preparation costs, whose product is pinned inside the
bounds of A1 and A4.
time exponent
0.5
1.0
1.5
c = 0.005
n0.51 = 1.15 × 103
c = 1/4
n1.0 = 106
c = 1/2
n1.5 = 109
T = n1/2+2c poly(log D) at n = 106; the dimension exponent enters only the readout constant
Figure 2: The gap exponent is the only hard parameter. Three gap exponents place the
time exponent at 0.51, 1.0 and 1.5, a spread of three orders of magnitude at n = 106.
The dimension exponent ρ does not appear on the axis: it enters only the polynomial in
log D that multiplies the power, so adding ρ to 2c (Remark 5.1.1) would place a point on
this axis that does not exist.
Table 5.1: Total time for three gap exponents (substitution into the analytic expression,
not a simulated readout).
c
time exponent 1/2 + 2c
T at n = 106 (relative units)
provenance
1/4
1.0
106
optimistic case if the restricted-family
conjecture holds
0.005
0.51
1.15 × 103
strong-gap case, requiring ∆≥n−0.005
1/2
1.5
109
default of the general adiabatic theorem
Reading Table 5.1.
The spread of three orders of magnitude shows that the gap
exponent is the only hard parameter of the chapter. The first row corresponds to Con-
jecture 5.1 (programmatic), the second to a stronger gap condition (not registered as
a conjecture here), the third to the default of the general adiabatic theorem. Putting
the three side by side lets a reader see at a glance that the entire content of the phrase
“quantum speed-up” is the step from c = 1/2 down to c = 1/4: it has not been proved,
only registered.
5.4
Programmatic items and the diagnosis
Conjecture 5.1 (Spectral gap on a restricted instance family). [programmatic] When
the clause-to-variable ratio is fixed at 4.26 and the instance family is taken from an
explicitly decidable subfamily of random 3-SAT, the minimal gap of H(s) satisfies ∆≥
c0n−1/4 with c0 > 0 independent of n. Status: programmatic. What is missing is an
explicit characterisation of the subfamily and an independent numerical verification of
the gap; until then any statement “the exponent is 1.0” can appear only as a conditional
clause for the case c = 1/4.
28
What is preserved: if the conjecture holds, the exponent of Theorem 5.1 drops to
1.0.
/ How it is likely to be misread: that the conjecture has been verified numeri-
cally. No spectral computation has been run; the ledger P1–P6 are all not_run, so it is
programmatic only.
Proposition 5.2 (Decay of the Trotter coefficients). [programmatic] If λ decays with
the norm like log−2 (that is λ · N(gg′) ≤C log−2 N(gg′)), then the first-order Trotter
decomposition with step δ = Θ(n−1/2) keeps the total error below ε, with O(n1+ε) steps.
Status: programmatic. The closed part is the error formula (Appendix A.4.3); the un-
closed part is the statement “the decay rate is exactly log−2”, which depends on how the
coefficients are constructed and can only be sampled by small-scale spectral computation
(the corresponding row of ledger S5, status not_run).
What is preserved: the premise that Trotter steps do not change the leading exponent
is that the coefficient sum is controlled. / How it is likely to be misread: that the Trotter
error can be made arbitrarily small at no cost. The step count is inverse in the error, the
cost falling in a poly(1/ε) factor, so it affects constants and logarithms only.
Corollary 5.1.1 (Where the construction here fails). [proved] The construction of The-
orem 1.1 takes pn as the least prime greater than 2n, so the cyclotomic class-number
estimate gives log |Cl(Kn)| = O(pn log pn) = O(n log n), whereas A0 requires log D =
O(log n): the two differ by a factor n/ log n, A0 fails, and Theorem 5.1 cannot be applied
directly to that construction. A checkable order of magnitude: at n = m = 20, pn = 41
and log2 D ≈41 · ln 41/ ln 2 = 41 · 3.714/0.693 ≈220 bits (the order of an analytic
estimate, not the actual value of hK), consistent with “cannot enter a polynomial-time
conclusion” and far from 107 bits. To obtain log D of order 107 one needs the other prime
choice pn ≈2m; the paper does not use that choice and therefore cites no number derived
from it.
Proof. Two steps. First, scale: pn = 2n + O(log n), so log |Cl(Kn)| = O(pn log pn) =
O(n log n), that is log2 D = O(n log n)/ ln 2. Second, comparison with A0: A0 requires
log D = O(log n), which differs from Θ(n log n) by a factor n/ log n that is unbounded
in n, so A0 fails. The proof does not claim that log D is exponential in m: that is a
property of the other prime choice (pn ≈2m), unrelated to the choice in Theorem 1.1;
an earlier version mixed the two choices and quoted “107 bits at m = 20”, which booked
the exponent of 2m onto the 2n choice. □
What is preserved: the encoding construction here docks with Theorem 5.1 only at
small scale, the failure point being “log D is at least quasi-linear”, not “log D is expo-
nential”. / How it is likely to be misread: that the framework fails as a whole. Only the
step “substitute that construction directly into Theorem 5.1” fails; with a field family
of polynomial class-group order (A0 satisfied) Theorem 5.1 remains usable, but such a
family is not given here (item (1) of the unfinished list).
5.5
Failure criteria and citation closure
There are four failure criteria. First, A3 fails (the gap is exponentially small): the time
bound degrades to exponential and Theorem 5.1 gives no polynomial conclusion. Second,
A0 fails (super-polynomial class-group order): log D enters the readout and repetition
costs and the whole becomes super-polynomial (Corollary 5.1.1 is this case). Third, A4
fails (the readout basis cannot be constructed): the distinction between decision and
29
solution disappears and the chapter can give only a verdict, not a solution.
Fourth,
A5 fails (the single-run success probability is exponentially small): the repetition count
becomes exponential and the time bound is void.
Citation closure: the chapter depends on the class-group structure and Theorem 1.2
of Chapter 1 and on the orders of magnitude of D and log D from Chapter 3; it cites
neither the obstruction theorem of Chapter 4 nor conditional Lemma 3.2 (the dimension
bound). This is stated in Remark 5.1.1: the time exponent is independent of ρ. The
summary of Chapter 6 places the conclusions of this chapter and of Chapter 4 side by
side without making either a premise of the other.
5.6
Evidence status of this chapter
The chapter contains 6 [proved] items (Proposition 5.1, Lemma 5.1, Theorem 5.1, Re-
mark 5.1.1, Remark 5.1.2, Corollary 5.1.1), 2 [programmatic] items (Conjecture 5.1,
Proposition 5.2) and 0 [measured]; Definition 5.1 and assumptions A0–A5 carry no tag.
The six conditional depths are: Proposition 5.1 depends on the coefficient-sum conven-
tion of A1; Lemma 5.1 on the gap-type adiabatic theorem of [9]; Theorem 5.1 on A0–A5;
Remark 5.1.1 on the exponent structure of Lemma 5.1; Remark 5.1.2 on the non-collapse
condition of Remark 1.1; Corollary 5.1.1 on the prime choice of Theorem 1.1 compared
with A0.
6
Conclusions
This chapter summarises the results in three grades and gives a ledger that can be checked
row by row from outside. The row numbers correspond one to one with the body number-
ing, every conditional depth listed has its explicit naming findable in the corresponding
chapter, and whatever is marked programmatic may not be cited by any downstream ar-
gument. The order is “summary by grade →ledger →upgrading criteria →falsification
records →unfinished list →citation closure →delivery boundary”, the last four being
the boundary of the conclusion itself, not annotations.
6.1
Summary by grade
First grade, proved, 25 items in four functional groups. Encoding group (Lemma 1.1,
Proposition 1.1, Theorem 1.1, Remark 1.3.1, Proposition 1.2, Theorem 1.2, Remark 1.1):
the supply of primes, the arbitrary prescription of symbols, the explicit class-group image
of 3-CNF and its O(n log n) size, the price of injectivity, the unique recovery of an ideal
from its norm, the polynomial cost of certificate verification, and the minimal discrim-
inant of non-collapse. Dimension group (Lemma 3.1, Proposition 3.1, Corollary 3.1.1,
Remark 3.1): the decay of the effective dimension like 1/ log n, the mutual exclusion of
injectivity and polynomial size, the content boundary between the decision layer and the
certificate layer, and the unpreservability of assignments. Obstruction group (Lemma 4.1,
Theorem 4.1, Remark 4.3, Corollary 4.1.1, Corollary 4.1.2, Proposition 4.2, Remarks 4.1
and 4.2): the algebraicity of norms, the transcendental obstruction under the carrying
condition, the short skeleton of the theorem, the Kepler landing point, the heptagon
counterexample, the trichotomy, the placement of integer metrics, and the narrowing
of the empty domain. The conditional depths of this group are all non-empty (six of
the eight carry V), so the group does not count as unconditional assets: a reader must
30
accept V before citing it, and the checkability of V is carried by the carrying form of
Section 4.1. Quantum group (Proposition 5.1, Lemma 5.1, Theorem 5.1, Remark 5.1.1,
Remark 5.1.2, Corollary 5.1.1): the coefficient-sum bound, the adiabatic lower bound,
the conditional time bound 1/2 + 2c, the dimensional distinction of the two exponents,
the class-number trade-off, and the scale ceiling of the construction here. The four groups
sum to 7 + 4 + 8 + 6 = 25, equal to the [proved] row count of the ledger. The division
of labour is: the encoding group fixes what can be embedded and at what price, the
dimension group fixes how thin the embedding is, the obstruction group fixes where the
embedding cannot go, and the quantum group fixes what evolution on top of it can claim.
Second grade, programmatic, 5 items (conditional Lemma 3.2, Proposition 3.3, Re-
mark 3.2, Conjecture 5.1, Proposition 5.2). The five occupy five gaps, all distinct: the
connectivity step of the dimension bound; the proof of that step for general instances;
the existence of a limit of dimeff; the polynomial lower bound on the gap in a restricted
family; and the log−2 decay of the Trotter coefficients. What they share is that each can
be written as a criterion, hence each can be checked externally for progress; none is used
as a premise here (item (5) of the ledger consistency checklist verifies exactly this).
Third grade, measured: zero in this paper. This grade being empty is not an omission
but a direct consequence of the ledger principle: no experiment was run, all numbers being
analytic substitutions (the example of Lemma 1.1, the scale accounting of Theorem 1.1,
the dimeff of Lemma 3.1, the constants of Corollaries 4.1.1 and 4.1.2, the three values of c
of Theorem 5.1), so no item deserving the name “measurement” arises. A reader wanting
items of the measured grade finds the entrance at ledger P1–P6, all not_run.
6.2
The ledger, row by row
The table has 30 rows corresponding to 30 numbered statements: 25 [proved], 5 [pro-
grammatic], 0 [measured]. The conditional-depth column states what the non-trivial
content of that row depends on; the boundary column states under what condition it
fails. Definition 1.1, Definition 3.1, Definition 5.1, Assumption V and A0–A5 carry no
tag and occupy no row.
31
Table 6.1: Result ledger: 30 rows, 25 proved, 5 programmatic, 0 measured. “Depth” is
the conditional depth; – marks an item with no external premise.
No.
Item
Grade
Depth
Boundary or failure channel
1
Lemma 1.1
proved
Dirichlet, Linnik
existence only, no effective bound
2
Prop. 1.1
proved
quadratic reciprocity
symbols flip as a whole when q ≡3 (4)
3
Theorem 1.1
proved
Lem 1.1, Prop 1.1
unique factorisation fails if primes
repeat
4
Remark 1.3.1
proved
capacity comparison
holds only for polynomial class-group
order
5
Prop. 1.2
proved
unique factorisation
needs the prime-ideal decomposition
table
6
Theorem 1.2
proved
composition cost [2]
cost rises to n3 off imaginary quadratic
7
Remark 1.1
proved
three explicit discriminants
gives hK ≥2, not minimality
8
Lemma 3.1
proved
class-number estimate [4]
denominator estimate fails for another
family
9
Prop. 3.1
proved
two clauses of Def 1.1
injectivity and polynomial size
exclusive
10
Cor. 3.1.1
proved
Prop. 3.1
gives no search path
11
Remark 3.1
proved
Prop. 3.1, norm accounting
ideal layer free, class layer blocked by
hK
12
Lemma 3.2
programmatic
–
connectivity step unclosed
13
Prop. 3.3
programmatic
–
connectivity bound unproved in general
14
Remark 3.2
programmatic
–
no polynomial lower bound for dim Hsol
15
Lemma 4.1
proved
closure of algebraic numbers
division requires a non-zero divisor
16
Theorem 4.1
proved
Assumption V
no exclusion once V fails
17
Remark 4.3
proved
proof structure of Thm 4.1
not a criterion of problem type
18
Cor. 4.1.1
proved
[1] value, transcendence of π
excludes only problems whose optimum
is δ
19
Cor. 4.1.2
proved
Φ14, degree count
algebraic optima are not excluded
20
Prop. 4.2
proved
contrapositive of Thm 4.1
one-sided criterion only
21
Remark 4.1
proved
Lemma 4.1
integer instances are not encoded
22
Remark 4.2
proved
domain of Thm 4.1
no universal claim on continuous
problems
23
Prop. 5.1
proved
coefficient convention of A1
fails if m or λP
N exceeds the bound
24
Lemma 5.1
proved
[9] gap-type theorem
exponential if the gap is exponentially
small
25
Theorem 5.1
proved
A0–A5
super-polynomial if A0 fails
26
Remark 5.1.1
proved
exponent structure of Lem 5.1
ρ cannot be added to 2c
27
Remark 5.1.2
proved
non-collapse of Remark 1.1
large hK squeezes A1 and A4
28
Cor. 5.1.1
proved
prime choice of Thm 1.1 vs A0
construction cannot be plugged into
Thm 5.1
29
Conjecture 5.1
programmatic
–
lacks subfamily characterisation and
gap check
30
Prop. 5.2
programmatic
–
lacks the log−2 decay check
Reading the table. Rows 12, 13, 14, 29 and 30 are the whole of the [programmatic]
grade, their gaps and restart conditions being written in Sections 3.3, 3.3, 3.3, 5.4 and
5.4; the failure point of row 25 is A0 or A3, and that of row 28 is the prime choice of that
construction. The ledger contains no not_run record: the P1–P6 of Section 2.3 belong
to Chapter 2 and not to this chapter.
6.3
Upgrading criteria between the grades
The three grades are states, not evaluations, and every upgrade must hand over a check-
able object. (i) Programmatic to proved: an explicit construction or bound in the same
domain and of the same dimension must be given, and the construction must itself be
checkable by one of the algorithms of Appendix D; what each of the five programmatic
items lacks is written in rows 12, 13, 14, 29, 30, and the five missing objects are different.
32
(ii) Proved to programmatic (downgrading): this happens only when a proof is found to
depend on an undeclared premise, and a falsification record must be registered at the
same time; of the eight records here only one is a genuine downgrade (F-3, the dimension
bound demoted to conditional Lemma 3.2), while F-2 moves the dividing line and F-5
gives a scale ceiling — neither is a downgrade, and calling the three by one name would
hide the criterion for downgrading. (iii) The vacancy of the measured grade: as long
as P1–P6 remain not_run, no item may appear in that grade; passing off an analytic
substitution as a measurement is the most easily misread point of all, and Section 6.1
has one sentence on it. (iv) Grades may not be mixed: one statement cannot carry two
grades; if part of a statement is proved and part still programmatic, it must be split into
two rows, and the split example here is conditional Lemma 3.2 with Proposition 3.3 (the
conclusion and the missing step).
6.4
Falsification and correction records
The records are given in the form “original idea →way it failed →where the asset went”.
Five belong to the first round and three to the present self-check.
F-1 Injectivity preserves all assignments. Original idea: since the encoding is injective,
it preserves information assignment by assignment. Failure: the capacity accounting
(Proposition 3.1) gives the contradiction 2n ≤nO(1), and Remark 3.1 computes the
price of assignment-by-assignment distinguishability as O(n log n) bits at the free
layer and as impossible at the class layer. Asset: the content of the encoding is split
into the decision layer and the certificate layer (Corollary 3.1.1), with the search
layer given a separate condition (A4 of Chapter 5).
F-2 The regular-heptagon optimum is transcendental.
Original idea:
14 sin(π/7) is
transcendental, so Euclidean TSP is excluded.
Failure: s = sin(π/7) satisfies
64s6 −112s4 + 56s2 −7 = 0 of degree 6, so L = 6.0743723 is algebraic (Corol-
lary 4.1.2). Asset: the dividing line was moved from geometric type to the number-
theoretic type of the optimum (Remarks 4.1 and 4.2), and the item became the
reason for the narrowing of the empty domain.
F-3 The dimension bound is a theorem. Original idea: dim Hsol ≤n1.01 can serve di-
rectly as a premise of Chapter 5. Failure: the bound depends on the connectivity
decay of independent complexes of hypergraphs, and only a skeleton is given (Propo-
sition 3.3) with no proof for general instances. Asset: demoted to programmatic
(conditional Lemma 3.2), and ρ was removed from the time exponent entirely in
Remark 5.1.1.
F-4 The overall exponent is ρ + 2c. Original idea: the time exponent equals the sum
of the dimension exponent and the gap exponent, so ρ = 1.01 plus 2c gives 1.01.
Failure: the two exponents enter the cost differently, c additively into time (1/2+2c)
and ρ multiplicatively into readout (poly(log D)), so the sum mixes two dimensions.
Asset: the time bound was rewritten as 1/2 + 2c (Theorem 5.1), and the numerical
spread of the three values of c (106, 1.15 × 103, 109) shows that c is the only hard
parameter.
F-5 The construction here can be plugged into Theorem 5.1. Original idea: once the en-
coding of Theorem 1.1 is constructed, Theorem 5.1 gives polynomial time. Failure:
33
taking pn as the least prime greater than 2n makes log D grow at least quasi-linearly
and A0 fails (Corollary 5.1.1); at n = m = 20 one has log2 D ≈220 bits, not 107.
Asset: a checkable scale ceiling was written out, and end-to-end verification was
restricted to n = 1, 2, 3 (ledger P1) plus a feasibility statement at m ≤20.
F-6 The predicate table may be left empty. Original idea: an empty predicate table does
not affect the conclusions. Failure: the ledger principle requires every number to
be locatable, and an empty table leaves P1–P6 with no criterion text, so the audit
cannot start. Asset: gap D-1 was registered and the criterion texts were distributed
by predicate class — P1 and P6 to D.1 (P6 being its counterexample (c)), the
time side of P3 to D.4, and the texts of P2, P4, P5 to the fields and statistical
conventions of Appendix F; D.2 and D.3 were marked as serving no predicate and
as the recomputation algorithms of Chapters 3 and 4.
F-7 A larger class number is safer. Original idea: the larger hK the richer the encoding,
so take it large. Failure: hK enters the basis dimension D, the readout cost grows
like log D, and m ≤log2 D in A1 squeezes the coefficient-sum bound. Asset: hK = 2
was taken as the minimal non-collapsing choice (Remark 5.1.2), and the trade-off
was written as a two-sided squeeze.
F-8 Euclidean TSP is uniformly excluded. Original idea: since the heptagon instance
is Euclidean, Euclidean TSP as a whole falls outside the obstruction. Failure: the
accounting gives L = 6.0743723 algebraic (Corollary 4.1.2), and an algebraic opti-
mum does not trigger Theorem 4.1. Asset: the statement was narrowed to “only the
part whose optimum is transcendental is excluded” (Remark 4.2), and the universal
statement was registered as having no adjudicator (item (5) of Appendix H).
What the eight records have in common. Six of them are “an intermediate object
was used without being registered”: V standing for the obstruction, the pn of Table 3.1
standing for primes, Appendix D standing for ledger criteria, log D standing for scale,
Θ(n2 log n) standing for cost. None is a mathematical difficulty; each is a line of writing
that was missing, and without that line the conclusion quietly rises to a strength it
does not deserve — a tautology read as a theorem, a composite read as a prime, a
recomputation read as a criterion, a quasi-linear growth read as exponential, a free layer
read as an expensive one.
6.5
The unfinished list
The five items below are what the paper explicitly does not do, each with its reason and
no promise. They are not in one-to-one correspondence with the five programmatic items
of Section 6.1: item (3) covers two programmatic items at once (conditional Lemma 3.2
and Proposition 3.3); Remark 3.2 has no corresponding unfinished item (it lacks a lower
bound, and the paper does not even give a route to one); items (1) and (2) correspond
to no programmatic item (the field family of A0 affects the applicability of Theorem 5.1,
and the integer-metric encoding affects the number of positive examples). The mismatch
is a fact and is not forced into alignment.
(1) A field family of polynomial class-group order. A0 of Theorem 5.1 needs a family
with log D = O(log n); the paper gives only the imaginary quadratic construction,
whose class-group logarithm grows with the chosen primes, and no family satisfying
A0. Without this item Theorem 5.1 remains conditional.
34
(2) An explicit encoding of integer-metric instances. Remark 4.1 says only that such
instances are not excluded, not that they are encoded; without this item the discrete
side has one positive example only (3-CNF).
(3) A proof of the complex connectivity bound.
The common gap of conditional
Lemma 3.2 and Proposition 3.3; without it the limit of dimeff (Remark 3.2) has
no conclusion.
(4) Numerical verification of the gap in a restricted family. The gap of Conjecture 5.1;
no spectral computation is run and P1–P6 are all not_run.
(5) Sampling of the Trotter coefficient decay. The gap of Proposition 5.2; the rate
depends on the coefficient construction and can only be sampled by small-scale
spectral computation (the corresponding row of S5).
Priority of the five. Ordered by “whether it can change the conclusion”: (3) the com-
plex connectivity bound, which decides whether conditional Lemma 3.2 and Remark 3.2
can be upgraded; (1) the field family, which decides whether Theorem 5.1 can descend
from a conditional statement to a concrete construction; (4) the gap verification, which
decides whether c can drop from 1/2 to 1/4; (2) the integer-metric encoding, which only
adds positive examples; (5) the Trotter decay sampling, which affects only the error
constant. An earlier ordering listed four other items (an extremal construction of hK,
a scale diagnosis of the readout protocol, execution of the pre-registered protocol, and
three-party recomputation); those belong to the upgrading criteria of Section 6.3 and the
preconditions of Appendix F, and are not mixed in here.
6.6
Citation closure
The dependence of the whole text is one-way and acyclic: Chapter 1 depends on no later
chapter; Chapter 3 depends on Lemma 1.1 and the capacity comparison of Chapter 1;
Chapter 4 depends on Definition 1.1 and the algebraic closure of Chapter 1 and on no
chapter 3 or 5; Chapter 5 depends on the class-group structure of Chapter 1 and the
order of D in Chapter 3, and on neither Chapter 4 nor conditional Lemma 3.2; Chapter 6
only summarises and introduces no new assertion. Chapter 2 is the ledger, used by no
chapter as an argument and cited only as a registration site.
There are ten external endpoints, of which the random-clique-complex item serves
only as a model comparison in Proposition 3.3 and enters no proof chain: Dirichlet’s
and Linnik’s theorems (Lemma 1.1), quadratic reciprocity (Proposition 1.1), the Gauss
composition law and class-number computation (Theorem 1.2), the class-number estimate
(Lemma 3.1), the closure of the algebraic numbers (Lemma 4.1), the Kepler density value
(Corollary 4.1.1), the gap-type adiabatic theorem (Lemma 5.1), the Trotter error formula
(Appendix A.4.3), and Lindemann’s theorem (the transcendence of π in Corollary 4.1.1).
The first nine are all named in the conditional-depth column of the ledger; the tenth
serves only the model comparison and enters no proof chain. None of the ten is presented
as a result of this paper.
6.7
Delivery boundary
The paper delivers a conditional statement, not a solution to the P versus NP question,
and it states that in two sentences. (Sentence one) A0–A5 cannot be jointly verified for
35
the same family: A0 fails for the construction of Theorem 1.1 (Corollary 5.1.1), while
families satisfying A0 are not given (item (1) of the unfinished list), so Theorem 5.1 is
a conditional statement and no concrete instance in this paper “has been run through”
it. (Sentence two) The obstruction of Chapter 4 under Assumption V is only a necessary
condition: an instance satisfying V is not excluded, and whether it is hard cannot be
answered by this paper.
The parts that can be used directly: the explicit encoding of 3-CNF (Lemma 1.1,
Proposition 1.1, Theorem 1.1, Remark 1.3.1, Proposition 1.2, Theorem 1.2), the effective-
dimension estimate (Lemma 3.1), the transcendental obstruction under V and its check-
able corollaries (Lemma 4.1, Theorem 4.1, Corollaries 4.1.1 and 4.1.2, Proposition 4.2),
and the exponent account (Proposition 5.1, Lemma 5.1, Theorem 5.1, Remarks 5.1.1
and 5.1.2, Corollary 5.1.1). A reader may use any of these alone; none of them needs
another chapter as a premise, and required premises are all named in the depth column
of the ledger.
6.8
Last observation
The most easily misread point of the paper is not any single theorem but the sense of the
word “conditional”. Conditional here means that the conclusion holds under the named
premises; it does not mean that the conclusion has been weakened. Under A0–A5 the
exponent 1/2 + 2c is exact, and at c = 1/2 it is 1.5 — which is already below the n2 log n
of direct verification (Proposition 5.1, Lemma 5.1); at c = 1/4 it is 1.0. The three values
differ by three orders of magnitude at n = 106, so the reader is asked to remember one
number: the gap exponent c. Everything else in the paper either serves that number or
states what it must pay to be read.
7
Revision record and self-assessment
This chapter records the present revision (R-F1 to R-F11), the self-assessment of the
depth of writing, the assessment of hardness, and the recheck by role.
The revision
record is meant to be reproducible: every line states the change, the place and the count,
so that a reader who has the earlier version can find the 104 landing points one by one;
the self-assessment is meant to be falsifiable: every grade states what it is missing.
7.1
Revision record
D = 0: no patch is sold as a new result. The 104 landing points are counted as 49
rewritten statements, 1 deletion, 35 additions and 19 tables.
R-F1 Layered defence. The proof of Theorem 1.1 was split into three layers: existence
of primes (Lemma 1.1), symbol prescription (Proposition 1.1), capacity comparison
(Remark 1.3.1), so that each layer can be checked independently and a fault in one
does not sink the whole. Count: 6 landing points, of which 2 rewrite the theorem’s
proof skeleton and 4 add the layer labels.
R-F2 Narrowing of the obstruction. The universal statement “Euclidean TSP is excluded
as a whole” was narrowed to “only the part whose optimum is transcendental is
excluded”. Count: 5 landing points (abstract, Section 4.1, Remark 4.2, the grade
36
row of the ledger, Appendix H), of which 1 is a deletion (the sentence of the old
abstract) and the rest rewrites.
R-F3 Demotion of the dimension bound. The dimension bound was demoted from the-
orem to conditional lemma (conditional Lemma 3.2), and Proposition 3.3 and Re-
mark 3.2 were registered as programmatic. Count: 7 landing points, of which 3
rewrite the grade labels and 4 add the missing-step statements.
R-F4 Separation of the two exponents. ρ + 2c was rewritten as 1/2 + 2c, the dimen-
sion exponent being moved into the poly(log D) factor. Count: 6 landing points
(Definition 5.1, Section 5.1, Theorem 5.1, Remark 5.1.1, Figure 2 and Table 5.1).
R-F5 Statement of scale. The prime choice of Theorem 1.1 was compared with A0, giving
Corollary 5.1.1 and the explicit log2 D ≈220 bits at n = m = 20. Count: 4 landing
points, of which 1 deletes the old “107 bits” sentence.
R-F6 Alignment of pointers.
Every criterion cited by the ledger of Appendix H was
checked against the criterion text of Appendix D. Count: 9 landing points (the six
rows of D.1–D.4, the failure of item (5) of Appendix H, and the two assignments of
P3).
R-F7 Class-number choice. hK = 2 was fixed as the minimal non-collapsing choice, and
the two-sided squeeze was written as Remark 5.1.2. Count: 3 landing points.
R-F8 Six assumptions. The abstract’s “five assumptions” was corrected to six (A0–A5),
and the count was aligned in Definition 5.1 and in Chapter 6. Count: 5 landing
points, of which 1 is a rewrite of the abstract sentence and 4 are the counts in the
body.
R-F9 External endpoints.
The endpoints were collected into the 10-row table of Ap-
pendix E, marking which serve only as a model comparison and which enter a proof
chain. Count: 12 landing points (the table, 3 body citations and 8 deduplications).
R-F10 Ledger. The 30 rows were built and the counts fixed at 25 proved, 5 programmatic,
0 measured. Count: 19 landing points, of which 1 is the table itself and 18 are the
row labels and the chapter-by-chapter consistency of the text.
R-F11 Tags and sequence. The three grade tags were unified to [proved], [program-
matic], [measured], and the sequence “what is preserved / how it is likely to be
misread” was added after every numbered statement. Count: 28 landing points,
of which 3 are deletions (the old “theorem” wording in front of the programmatic
items) and the rest are rewrites.
Sums: 6+5+7+6+4+9+3+5+12+19+28 = 104, and the categories: rewrite 49
+ delete 1 + add 35 + table 19 = 104. Both totals agree with the count at the head of
the section; Appendix H item (9) recomputes them line by line and finds no mismatch.
What the 104 landing points mean: a line-by-line diff against the earlier version would
show exactly 104 changes, and the reader can verify that no statement changed grade
without a corresponding failure record in Section 6.4.
37
7.2
Self-assessment of writing depth
The grades are L3 (conclusion, condition and boundary all present), L2 (one of the three
missing), L1 (two missing), L0 (only a claim).
The distribution over the 25 proved
rows is 11 L3, 11 L2, 3 L1 and 0 L0. The three L1 rows are Lemma 5.1 (the bound-
ary exists but the constant factor cannot be written uniformly), Corollary 4.1.2 (only
one counterexample is given and the counterexamples in other families are absent), and
Proposition 4.2 (one-sided only: it excludes, it does not include). The 11 L2 rows lack
the boundary: Lemma 1.1 lacks an effective bound, Theorem 1.2 lacks the cost for the
non-imaginary-quadratic case, Lemma 3.1 lacks a uniformly valid estimate of the denom-
inator, Corollary 3.1.1 lacks a statement of what can be decided at the certificate layer,
Remark 4.3 lacks a partition into problem types, Proposition 5.1 lacks a counterexample
for λ
P N > n1/2/2, Remark 5.1.1 lacks a numerical example of the mixed dimension,
Remark 5.1.2 lacks the extremes of hK, Corollary 5.1.1 lacks the quantitative statement
of the family satisfying A0, Remark 1.3.1 lacks the non-polynomial case, and Remark 4.1
lacks an explicit encoding.
The three L1 and the eleven L2 include no row that a reader may cite as “fully closed”.
This is deliberate: a paper whose every conclusion is L3 is a paper that has no boundary,
and its boundary would have to be invented afterwards.
7.3
Assessment of hardness
Hardness here is measured by the premises a reader must accept, not by the difficulty
of the proofs.
The hardest step of Chapters 1–3 is Theorem 1.1: it strings together
the supply of primes, quadratic reciprocity and the capacity comparison, and needs a
unique-factorisation check at every step; the mathematical content is textbook level, and
the difficulty lies in placing the three layers in the right order.
The hardest step of
Chapter 4 is not the obstruction theorem itself (its skeleton has four steps, Lemma 4.1
plus the count of degrees) but the narrowing of the domain: deciding which subclass is
excluded and writing “does not exclude” where nothing is excluded. The hardest step of
Chapter 5 is A3: the gap has no analytic expression in general, and the whole chapter
can only hang the exponent on c.
Hence the honest assessment: the middle layers (Chapters 1, 2, 4) are moderately
hard; the last layer (Chapter 5) is hard because its central object is inaccessible; and
Chapter 3 is the weakest, the dimension bound being conditional. The paper does not
claim that any step is a breakthrough, and it does not claim that the obstruction theorem
is a landmark of transcendental number theory: both claims would need an external
judgement that the paper does not have.
7.4
Recheck by role
Four roles, each with one question and one answer. (Number theorist) Does the capacity
comparison of Theorem 1.1 use only the class-group structure? Answer: yes, it needs the
order of hK and the decomposition table and not the Galois action; and the layer labels
of R-F1 say so. (Quantum information specialist) Do the coefficient-sum bound and the
adiabatic lower bound close on the same norm? Answer: no; Proposition 5.1 bounds the
coefficient sum ∥H∥1, Lemma 5.1 needs the spectral norm, and the two are connected by
“the spectral norm does not exceed the coefficient sum”; a reader may object that the
bound is loose, and the objection is accepted, since the chapter needs only an order of
38
magnitude. (Complexity theorist) Does the obstruction theorem prove that the instances
are hard? Answer: no; it proves that under V the encoding cannot exist, which is a
statement about the framework and not about the problem, and Remarks 4.1 and 4.2 say
so. (Editor) Are all the numbers locatable? Answer: yes in principle; the three values of
c, the four points of dimeff, the six digits of L, the log2 D ≈220 bits and the 104 landing
points are all reproducible from the formulas of their sections, and Appendix E marks
which of the ten external endpoints enter a proof chain.
7.5
Four questions we expect
The four questions below are the ones the revision was written to answer; they are
recorded with the answer rather than left to be asked.
First, why does Chapter 5 need six assumptions and not a single one? Because the time
bound is a product of four independent costs (evolution, encoding, readout, repetition),
and each cost has its own premise; merging them into one assumption would make the
failure point unlocatable, which is exactly what record F-3 was about.
Second, why is the heptagon taken as a counterexample rather than the plane TSP as
a whole? Because the theorem excludes only transcendental optima, and the heptagon’s
optimum is algebraic of degree 6; the counterexample is to the intuition, not to the
theorem, and its role is to move the dividing line (record F-2).
Third, why thirty rows and not thirty-one? Because Definitions and Assumptions
carry no tag; if they were counted, the ledger would have 30 + 3 + 6 rows and the
number would stop meaning “numbered statements with a grade”, which is the only
sense in which the ledger is read.
Fourth, if one experiment could be run, which would it be? The gap check of Conjec-
ture 5.1 in a decidable subfamily, because it is the only one that can move c and hence
the exponent; the other four programmatic items move the boundary, not the exponent.
Remark
The Chinese–English translation, the assembly of the symbol table and the checking of
the bibliography of this paper were carried out with the assistance of a large language
model, which is a tool-level use; all mathematical statements, proof chains, tag counts
and failure channels were reviewed item by item by the author, who bears the final
responsibility. Any model-generated passage was retained only after passing a check of
the domain and dimension slots.
References
[1] Hales, Thomas C. “A Proof of the Kepler Conjecture.” Annals of Mathematics 162,
no. 3 (2005): 1065–1185.
39
[2] Cohen, Henri. A Course in Computational Algebraic Number Theory. Graduate Texts
in Mathematics 138. Berlin: Springer, 1993.
[3] Neukirch, Jürgen. Algebraic Number Theory. Grundlehren der mathematischen Wis-
senschaften 322. Berlin: Springer, 1999.
[4] Washington, Lawrence C. Introduction to Cyclotomic Fields. Graduate Texts in
Mathematics 83. 2nd ed. New York: Springer, 1997.
[5] Linnik, Yu. V. “On the Least Prime in an Arithmetic Progression, I: The Basic
Theorem.” Matematicheskii Sbornik 15, no. 2 (1944): 139–178.
[6] Bach, Eric. “Explicit Bounds for Primality Testing and Related Problems.” Mathe-
matics of Computation 55, no. 191 (1990): 355–380.
[7] Niven, Ivan. Irrational Numbers. Carus Mathematical Monographs 11. Washington,
DC: Mathematical Association of America, 1956.
[8] Farhi, Edward, Jeffrey Goldstone, Sam Gutmann, and Michael Sipser. “Quantum
Computation by Adiabatic Evolution.” arXiv:quant-ph/0001106, 2000.
[9] Jansen, Sabine, Mary-Beth Ruskai, and Ruedi Seiler. “Bounds for the Adiabatic Ap-
proximation with Applications to Quantum Computation.” Journal of Mathematical
Physics 48, no. 10 (2007): 102111.
[10] Roland, Jérémie, and Nicolas J. Cerf. “Quantum Search by Local Adiabatic Evolu-
tion.” Physical Review A 65, no. 4 (2002): 042308.
[11] Nielsen, Michael A., and Isaac L. Chuang. Quantum Computation and Quantum
Information. 10th anniversary ed. Cambridge: Cambridge University Press, 2010.
[12] Shor, Peter W. “Polynomial-Time Algorithms for Prime Factorization and Discrete
Logarithms on a Quantum Computer.” SIAM Review 41, no. 2 (1999): 303–332.
[13] Grover, Lov K. “A Fast Quantum Mechanical Algorithm for Database Search.” In
Proceedings of the Twenty-Eighth Annual ACM Symposium on the Theory of Com-
puting, 212–219. New York: ACM, 1996.
[14] Preskill, John. “Quantum Computing in the NISQ Era and Beyond.” Quantum 2
(2018): 79.
[15] Harrow, Aram W., Avinatan Hassidim, and Seth Lloyd. “Quantum Algorithm for
Linear Systems of Equations.” Physical Review Letters 103, no. 15 (2009): 150502.
[16] Kahle, Matthew. “Topology of Random Clique Complexes.” Discrete Mathematics
309, no. 8 (2009): 1658–1671.
[17] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction A: Fractal Spectral
Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros.” Zenodo,
2026. https://doi.org/10.5281/zenodo.24817345
40
[18] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction B: Curvature-Driven
Quantum Solving of Discrete Logic Problems — Rigorous Formulation of the
Complex-Geometric Framework, Capacity Boundaries, and an Auditable Verifica-
tion Protocol.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24818020
[19] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction C: The Torus-Bundle
Quantum Tuning Framework — Conditional Complexity Upper Bounds, Fredholm
Index Classification, and an External Ledger Protocol.” Zenodo, 2026. https://doi.
org/10.5281/zenodo.24818663
[20] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction D: Ideal Class Group
Arithmetic and the Spectral Correspondence of Quantum Observables — Encoding
Rigidity, Dimension Theory of Topological Field Theory, and Conditional Readings
of Analytic Rank.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24819278
[21] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction E: Arithmetic Quan-
tum Error-Correcting Codes — Ideal Class Group Stabilisation via Arakelov Ge-
ometry, Obstruction Theorems, and an External-Ledger Framework.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24820107
Appendix A. Numerical summary and worked substi-
tutions
This appendix collects the numbers used in the text into one table, then gives the sub-
stitutions in the form of steps, so that a reader can recompute them line by line without
a computer.
The 14 numbers
Table A.1: All numerical values used in the text. Every row is an analytic substitution;
none is a simulated or measured value.
No.
Quantity
Value
Where computed
1
product of the ten odd primes
1.0028 × 1011, 36.55 bits
Sec. 1.2, Lemma 1.1
2
n log2 n at n = 10
33.22 bits
Sec. 1.2
3
ratio of the encoding to n log n
1.10
Sec. 1.2, Theorem 1.1
4
(3/13)
+1, since 13 ≡1 (mod 12)
Sec. 1.2, Prop. 1.1
5
(5/13)
−1, since (13/5) = (3/5) = −1
Sec. 1.2, Prop. 1.1
6
log2 |disc| at |disc| = 106
19.93
Sec. 1.3
7
operations of one composition
397 bit operations
Sec. 1.3, Thm 1.2
8
dimeff at pn = 101
0.074352, denominator 466.13
Sec. 3.1, Lemma 3.1
9
dimeff at pn = 211
0.061382, denominator 1129.3
Sec. 3.1
10
dimeff at pn = 2003
0.045519, denominator 15227.6
Sec. 3.1
11
dimeff at pn = 20011
0.034974, denominator 1.98 × 105
Sec. 3.1
12
δ = π/
√
18
0.7404805
Sec. 4.4
13
sin(π/7), minimal polynomial
degree
0.4338837, degree 6
Sec. 4.4, Cor. 4.1.2
14
L = 14 sin(π/7) and log2 D at
n = m = 20
6.0743723; 220 bits (pn = 41)
Secs. 4.4, 5.4
41
Read the table by column: the third column gives the value and the fourth the place of
computation; the second states what is being computed, so that a reader who doubts a
stroke can go straight to the section. The 14 rows contain no duplicated quantity (the
two entries for log2 D are distinguished by the prime choice), and the units are consistent:
bits count information, the dimeff rows are dimensionless, and L is in relative length units.
The product of ten odd primes
The ten odd primes 3, 5, 7, 11, 13, 17, 19, 23, 29, 31. Multiply pairwise: 3 · 5 = 15; ·7 =
105; ·11 = 1155; ·13 = 15015; ·17 = 255255; ·19 = 4849845; ·23 = 111546435; ·29 =
3234846615; ·31 = 100280245065. Hence the product is 1.0028 × 1011, and log2(1.0028 ×
1011) = 11 + log2(1.0028 × 1011/211); since 236 = 6.87 × 1010 and 237 = 1.374 × 1011, the
product lies between them and occupies 36.55 bits. This fills the example paragraph of
Lemma 1.1.
The n log n comparison
At n = 10, n log2 n = 10 × 3.3219 = 33.22 bits. The encoding of Theorem 1.1 needs
⌈log2(product)⌉= 37 bits, so the ratio is 37/33.22 = 1.10. One word on this number’s
meaning: it says the encoding is only 10% above the information-theoretic lower bound
at n = 10, and the asymptotic form is O(n log n), the two together fixing the order and
the leading constant of Theorem 1.1.
The reciprocity and composition rows
Quadratic reciprocity: (3/13) = +1 because 13 ≡1 (mod 12); (5/13) = −1 because both
5 and 13 are 1 (mod 4) and 13 is a non-residue of 5, that is (13/5) = (3/5) = −1. The
two are computed in Section 1.2 as the worked example of Proposition 1.1, and the point
of the pair is that the same modulus can make one symbol +1 and another −1.
Composition: at |disc| = 106, log2 |disc| = 19.93. A composition of two ideals needs,
by the analysis of Theorem 1.2, Θ(log2 |disc|) bit operations; at this discriminant that is
(19.93)2 = 397 bits. This fills the cost column of Theorem 1.2 and explains why the cost
is written Θ(log2 |disc|) rather than Θ(1).
The four points of dimeff
The formula is dimeff = log2 |Hsol|/ log2 D with |Hsol| = pn and D the order of the class
group of the field of the prime. Four substitutions, each with its denominator:
pn = 101 :
log2 101 = 6.6582,
log2 D = 89.52,
dim = 0.074352;
pn = 211 :
log2 211 = 7.7211,
log2 D = 125.79,
dim = 0.061382;
pn = 2003 :
log2 2003 = 10.9679,
log2 D = 240.94,
dim = 0.045519;
pn = 20011 :
log2 20011 = 14.2888,
log2 D = 408.55,
dim = 0.034974.
The denominators are 466.13, 1129.3, 15227.6 and 1.98×105 in the notation of the lemma,
being pn times the class-number logarithm divided by ln 2 at the four points. The four
values fall monotonically, from 0.074 to 0.035, and the average slope of log dim against
log log n is close to −1: this is the numerical face of “the effective dimension decays like
1/ log n”.
42
The transcendence constants
δ = π/
√
18 = π/(3
√
2) = 3.1415926/4.2426407 = 0.7404805. sin(π/7) = 0.4338837,
whose minimal polynomial is 64s6 −112s4 + 56s2 −7, of degree 6. L = 14 sin(π/7) =
14 × 0.4338837 = 6.0743723, algebraic of degree 6 (Corollary 4.1.2). The computation of
log2 D at n = m = 20: pn = 41, log2 D ≈41 · ln 41/ ln 2 = 41 × 3.7136/0.6931 = 219.6,
written 220 bits (Corollary 5.1.1). The four numbers share one property: all are analytic
substitutions, the last one being an estimate whose actual value depends on hK and is
not asserted.
Checking one row by hand
Take row 6, the 397 bit operations, and check it without a computer. The discriminant
has |disc| = 106; its logarithm to base two is log2(106) = 6·log2 10 = 6·3.32193 = 19.9316,
written 19.93. A composition of two ideals in the class group needs a multiplication and
a reduction, the multiplication costing Θ(log2 |disc|) and the reduction the same order,
so at this discriminant the count is (19.93)2 = 397.2, written 397. The row is therefore
reproducible in three strokes, and the reader who wants to check the order rather than
the constant can take |disc| = 108 and find (26.58)2 = 706.5: the count doubles when the
discriminant is squared, which is the content of Θ(log2 |disc|).
The same procedure checks rows 1 and 2: row 1 is nine multiplications of small
integers, all written out in Section A.2; row 2 is two strokes, 10 · log2 10. Rows 8–11
cannot be checked without a class-number table, but each denominator is written in the
table and can be looked up; that is why the four rows carry their denominators explicitly
and not just the ratio.
The two arithmetic slips and their repairs
Two slips were found by readers and are recorded here rather than silently corrected,
because both changed a number quoted in the text.
The first is the pooled denominator: a dimeff value was once computed as log2 pn of
one instance divided by log2 D of another, which mixes two instances and gives a ratio
that belongs to neither. The repair is convention (ii) of Appendix F: denominators are
recomputed per instance. The second is the 107-bit sentence: log2 D was once quoted as
107 bits at m = 20, a number that belongs to the prime choice pn ≈2m and not to the
choice pn ≈2n used in Theorem 1.1; the repair is Corollary 5.1.1, where the estimate
log2 D ≈220 bits is given for the choice actually used and the 107 figure is withdrawn.
Neither slip touched a theorem; both touched a number, which is the failure mode this
ledger is built to catch.
Appendix B. Symbols and dimensions
The table lists the symbols reused across chapters and the dimension or counting meaning
of each, so that two chapters cannot silently give one symbol two dimensions.
43
Table B.1: Symbols used in more than one chapter, with their dimension or content and
the chapter where they are fixed.
Symbol
Dimension or content
Fixed in
Note
n
number of variables of the
instance
Ch. 1
also m, the number of ideals
m
number of prime factors, m ≤n
Ch. 1
m ≤n1/2/2 in A1
pn
the n-th prime (least prime
> 2n)
Ch. 1
other choice in Cor. 5.1.1
Kn
imaginary quadratic field of
discriminant −pn
Ch. 1
class number hK
D
dimension of the encoding space
Chs. 1, 3
D = hK in the trade-off
ρ
exponent of log D,
log D = O(nρ)
Chs. 3, 5
enters only poly(log D)
H(s)
the adiabatic Hamiltonian,
0 ≤s ≤1
Ch. 5
linear in s by choice
∆
minimal spectral gap along
H(s)
Ch. 5
∆≥c0n−c (A3)
c
gap exponent
Ch. 5
the only hard parameter
dimeff
log |Hsol|/ log D
Ch. 3
dimensionless
δ
Kepler density π/
√
18
Ch. 4
encountered as a TSP optimum
L
optimal tour length of the
heptagon
Ch. 4
6.0743723, degree 6
λ
decay factor of the coefficients
Chs. 1, 5
log−2 decay in Prop. 5.2
Reading the table. D and ρ are the notation that is easiest to confuse: D is the
dimension of the encoding space (a count), ρ is the exponent of its logarithm (a rate),
and neither is the gap exponent c; the three are separated in the note column and are
separated again in Remark 5.1.1. The rest of the symbols have one dimension each and
appear in more than one chapter only to keep the notation constant.
The four symbols kept out of the table
Four symbols appear in more than one chapter and are not listed above, because their
meaning is fixed once and used without variation; they are recorded here so that the table
is not read as exhaustive.
N(·) is the norm of an ideal, an integer; it appears in Chapter 1 as the value attached
to ax and in Chapters 4 and 5 as the quantity that the carrying condition is allowed to
read. It is a positive integer and never a real number, and Chapter 4 depends on that:
the norm of an ideal in an imaginary quadratic field is an integer, hence algebraic, and
the closure lemma applies to it.
SK is the set of split prime ideals with prescribed symbols; it is a finite set, determined
clause by clause, and it carries no arithmetic structure beyond the symbols. In Chapter 3
it appears only as part of the encoding triple (KL, φ, SK), and the capacity comparison
is stated in terms of the triple and not of SK alone.
Hsol is the solution subspace, a linear subspace of the encoding space; dim Hsol is its
dimension over the complex numbers, and |Hsol| in Proposition 3.1 is the set-theoretic
size of the corresponding subset — the two uses are distinguished by the absolute-value
bars and by the context, and no sentence uses both meanings of one symbol at once.
Cl(KL) is the ideal class group of the field, finite by the theory of imaginary quadratic
fields; |Cl(KL)| = hK and log |Cl(KL)| = log hK, so the three notations hK, |Cl| and the
logarithm appear in the text and can be converted at sight. The conversion is stated here
because Appendix A uses log2 D while Chapter 1 uses hK, and a reader who forgets that
D = hK in the trade-off would find two unrelated numbers.
44
The units. n, m and D are counts and have no unit; log2 D and log2 |disc| are bits;
dimeff, δ and the ratio 1.10 are dimensionless; L is a length in the units of the heptagon’s
side. No formula in the text adds a bit to a dimensionless ratio, and the one place where
that could happen — ρ added to 2c — is the error isolated in Remark 5.1.1.
Appendix C. Three-valued decision tree and the three
refusals
This appendix turns “may this instance be excluded by the obstruction theorem” into a
sequence of three questions, each with three answers (yes / no / undecidable), and then
gives three cases where a refusal is mandatory.
The tree
The tree is read top to bottom; the first node whose answer is “yes” or “no” decides, and
every node may be left “undecidable” without invalidating the previous conclusion.
(Q1) Is the optimum of the instance an algebraic number? Yes →the instance is not
excluded by Theorem 4.1, stop at “not excluded” (Corollary 4.1.2); no →go to Q2;
undecidable →stop at “undecidable at the value layer”.
(Q2) Does the instance satisfy Assumption V (value–norm carrying)? Yes →go to Q3;
no →stop at “not excluded, V fails” (Remark 4.1 is the case of the integer metric);
undecidable →stop at “undecidable at the carrying layer”.
(Q3) Is the order of the class group polynomial in log n (A0)? Yes →excluded (The-
orem 4.1 with the conditional Theorem 5.1); no →excluded at the level of the
obstruction, but the quantum conclusion does not follow (Corollary 5.1.1); unde-
cidable →stop at “undecidable at the scale layer”.
Reading the tree: the three nodes are ordered by cost of checking, Q1 being the number-
theoretic type of the optimum, Q2 the carrying form, and Q3 the order of hK. The
leaves are of four kinds: excluded, not excluded, undecidable (three layers), and excluded
without a quantum conclusion. A reader who wants only “excluded or not” can read the
leaves Q1-yes and Q3-yes; a reader who wants to use Theorem 5.1 must also pass Q3.
Three mandatory refusals
(a) Refusal to call an algebraic optimum transcendental.
The heptagon gives L =
6.0743723, of degree 6; writing “transcendental” because the decimal does not ter-
minate is the most common mistake and was the first-round failure F-2. The refusal
rule: before writing “transcendental”, give the minimal polynomial or the degree.
(b) Refusal to read the obstruction as hardness. Theorem 4.1 under V says the encoding
cannot exist; it does not say the instance is hard. Writing “hard” requires a lower
bound on the instance, and the paper has none. The refusal rule: the words “NP-
hard” and “exponential” do not appear in any conclusion of Chapter 4.
45
(c) Refusal to pass an analytic substitution off as a measurement. The numbers of
Appendix A are obtained by substituting into formulas, with no run behind them;
they satisfy the criterion texts of P6 (the formula is displayed and the substitution
is a step away) but not the “has been run” of P1. The refusal rule: a number may
be cited as a computed value only when a row of the ledger P1–P6 is marked run,
and no such row exists.
The three refusals correspond to the three leaves that are easiest to misread: the numeric
leaf (a), the verbal leaf (b), and the bookkeeping leaf (c). Each has a criterion that can
be checked in one line, so the refusal is not a matter of attitude.
Appendix D. Algorithms and the gap register
This appendix gives the four recomputation procedures and the register of the one gap
in the predicate table. The procedures are written so that a reader can carry them out
by hand on small instances; none of them requires a computer.
The four procedures
D.1 Recompute the encoding and the size. (1) Take m and the sequence of primes; (2)
multiply to obtain the code word and its bit count (Appendix A.2); (3) compare
with n log2 n and write the ratio; (4) check that no prime repeats. Criterion served:
P1 (feasibility, exit 0 on n = 1, 2, 3) and P6 (the formula is displayed).
D.2 Recompute the effective dimension.
(1) Take the four primes of Appendix A.5;
(2) compute the class-number logarithm of each field; (3) substitute into dimeff =
log2 pn/ log2 D; (4) check monotone decay. Criterion served: none; it is a recompu-
tation of Lemma 3.1 for a reader who wants the numbers, not a criterion.
D.3 Recompute the transcendence check. (1) Write the candidate optimum; (2) find its
minimal polynomial and degree; (3) if the degree is finite, the number is algebraic
and not excluded; (4) if no polynomial is found, write “undecidable” and not “tran-
scendental”. Criterion served: none; it is a recomputation of Chapter 4, and the
refusal (a) of Appendix C is its discipline.
D.4 Recompute the time exponent. (1) Take c; (2) compute 1/2 + 2c; (3) substitute n;
(4) multiply by the readout constant poly(log D). Criterion served: the time side of
P3 (the exponent is written 1/2 + 2c and the gap exponent is a named parameter).
Reading the four procedures together: D.1 and D.4 serve a criterion (P1, P6, and the
time side of P3), while D.2 and D.3 serve no criterion and are given only so that a reader
can reproduce the numbers. The distinction is written into the register below.
The gap register
(D-1) The predicate table is empty.
In the earlier version P1–P6 had names and no
criterion text; the audit could not start, so the table was left empty. The state
now: the criteria are distributed by predicate class — P1 and P6 to D.1 (P6 being
its counterexample (c)), the time side of P3 to D.4, and the texts of P2, P4, P5
46
to the fields and statistical conventions of Appendix F — while D.2 and D.3 are
marked as serving no predicate. What is still missing: the criterion texts of P2,
P4 and P5 have not been written as formal criteria, only as the field list and the
statistical conventions of Appendix F, so they cannot yet be handed to a third party
to execute.
The register has one entry, and it is not closed: writing the three texts as formal criteria
(each with input, output and a pass condition) is the first task of any continuation; until
then the statement “the ledger can be executed” holds for P1, P6 and the time side of
P3 only.
Appendix E. External endpoints
The ten endpoints are listed with where they are used and whether they enter a proof
chain. “Endpoint” here means a result that the paper borrows from outside and that
must be checkable elsewhere; the table is the boundary of what the paper does not prove.
Table E.1: The ten external endpoints: place of use and whether they enter a proof chain.
No.
Endpoint
Used in
Enters a proof chain
1
Dirichlet’s theorem and Linnik’s
theorem
Lemma 1.1
yes, the supply of primes
2
Quadratic reciprocity
Prop. 1.1
yes, the sign of the symbol
3
Gauss composition law and
class-number computation
Theorem 1.2
yes, the cost of composition
4
Class-number estimate for imaginary
quadratic fields
Lemma 3.1
yes, the denominator
5
Closure of the algebraic numbers
Lemma 4.1
yes, the algebraicity of norms
6
Kepler density π/
√
18
Cor. 4.1.1
yes, the value of δ
7
Lindemann’s theorem (π
transcendental)
Cor. 4.1.1
yes, the exclusion of δ
8
Gap-type adiabatic theorem
Lemma 5.1
yes, the lower bound on time
9
Trotter error formula
App. A.4.3
yes, the step count
10
Random clique complexes (model
comparison)
Prop. 3.3
no, model comparison only
Reading the table. Row 10 is the only one marked “no”: it supplies a comparison
model for Proposition 3.3 and appears in no proof. Rows 1–9 enter proof chains and are
all named in the conditional-depth column of the ledger; a reader who doubts a row of
the ledger can go to this table, find the endpoint and check it in the outside literature.
The table has ten rows and not eleven: the random-clique-complex item once appeared
twice, once as a model and once as a bound, and was merged.
What each endpoint carries
The rows are read one by one below, each with what is used, where, and what would
change if the endpoint failed. This is the part of the appendix a referee is expected to
attack first, so it is written as statements that can be falsified by the outside literature.
Row 1, Dirichlet and Linnik: used for the existence of the primes p1, . . . , pn and of
the moduli qj with prescribed symbols. What is used is existence, not an effective bound;
if the effective version failed, the construction would remain but its cost accounting in
Theorem 1.1 would lose its polynomial claim.
47
Row 2, quadratic reciprocity: used for the sign of the symbol, that is for the map from
a literal’s sign to the value (pi/qj). What is used is the law itself and the supplementary
rules modulo 4 and 8; if it failed, Proposition 1.1 would fail, and with it the clause-to-
class-group image.
Row 3, the composition law and the class-number computation: used for the cost of
one composition and for the order of the class group. What is used is that composition
is computable in polynomial time in log |disc| and that hK can be computed from the
discriminant; if only the first failed, verification would become slower than encoding and
the cost comparison of Theorem 1.2 would be reversed.
Row 4, the class-number estimate: used for the denominator of dimeff, that is to say
for the statement that log |Cl| ≤pn log pn. What is used is an upper bound, not an
asymptotic formula; if the bound failed for the family used here, Lemma 3.1 would lose
its denominator and the four points of Appendix A would have to be recomputed.
Row 5, closure of the algebraic numbers: used to conclude that a norm, being an
integer, is algebraic, and that a rational function of finitely many norms is algebraic.
What is used is closure under addition, multiplication and division by non-zero elements;
if only division failed, the theorem would still hold for polynomial carrying and the class
of admitted readout channels would shrink.
Row 6, the Kepler density: used as the single value δ = π/
√
18 that the obstruction
excludes. What is used is the numerical value and its expression as π/
√
18; if a differ-
ent packing constant were used, the excluded value would change but the structure of
Corollary 4.1.1 would not.
Row 7, Lindemann: used to conclude that δ is transcendental from the transcendence
of π. What is used is the transcendence of π only; if the theorem were unavailable, the
exclusion of δ would become conditional on a separate transcendence proof.
Row 8, the gap-type adiabatic theorem: used for the lower bound on the evolution
time. What is used is the error bound in the form “time at least derivative norm over
squared gap”; if a weaker form were used, the exponent 1/2 + 2c would acquire a further
factor and Theorem 5.1 would need rewriting.
Row 9, the Trotter error formula: used for the step count of the simulation, that is
for the claim that the step does not change the leading exponent. What is used is the
first-order error bound and its dependence on the step; if the bound were worse by a
polynomial factor, that factor would move into the readout constant.
Row 10, random clique complexes: used as a comparison model in Proposition 3.3
and in no proof. What is used is a family of complexes whose connectivity threshold
behaves like a known function of the number of vertices; if the model were discarded,
Proposition 3.3 would lose its comparison and nothing else would change.
The order of the ten rows is the order of the chapters in which they first appear, not
the order of their importance. A reader who wants the shortest list of things this paper
cannot prove should read rows 4 and 8 first: the class-number estimate is what makes the
dimension decay quantitative, and the gap-type theorem is what makes the time bound
quantitative, and neither is proved here.
48
Appendix F. Pre-registration fields and statistical
conventions
This appendix gives the fields of the pre-registered protocol, the statistical conventions
that go with them, and the five preconditions that must hold before any run. Nothing in
this appendix has been executed; it is the text that a run would have to satisfy.
The eight fields
F1 Object. Which instance family, which n, which prime sequence; the family must be
written as a decidable predicate and not as a name.
F2 Hypothesis. The statement under test, one per protocol, in the form “quantity X
of family Y at scale Z lies in interval I”.
F3 Statistic. The estimator and its variance: the paper uses the sample mean of dimeff
over instances, with the denominator recomputed per instance and never pooled.
F4 Sample size and stopping rule. Fixed in advance; no early stopping, and the number
of instances per family is part of the record.
F5 Threshold. The acceptance interval and the rejection criterion, both written before
the run; the rejection criterion must be a point of the estimate, not of the plot.
F6 Blindness. Which quantities the executor may not see; for the gap check the ex-
ecutor sees the spectrum but not the expected exponent c.
F7 Record. What must be written down: command line, version, input hash, output
hash, and the exit code.
F8 Rollback. What happens when a precondition fails: the run is void, and the failure
is registered rather than reinterpreted.
Statistical conventions
Three conventions. (i) Interval: every interval is two-sided and closed, written [a, b], and
the estimates outside it are reported with their distance and not rounded into it. (ii)
Denominator: the denominators in dimeff are recomputed per instance; pooling them
(dividing one log2 pn by another instance’s log2 D) is forbidden, since that was the source
of an earlier arithmetic slip. (iii) Digits: six significant digits for the reported values, the
same as Appendix A, and no trailing zeros added to suggest precision.
The five preconditions
Before any run: (p1) the criterion text of the corresponding predicate is written (this is
the open part of gap D-1); (p2) the instance family is decidable and its generator is fixed;
(p3) the recomputation procedure is fixed (D.1–D.4); (p4) the executor is blind to the
expected value (F6); (p5) the rollback rule is written (F8). All five hold for P1 and P6 as
the text stands; for P2, P4 and P5 the first precondition is open, which is why the ledger
of Appendix H records them as “no executable criterion” rather than as “not run”: the
49
two are different states, and mixing them would let the absence of a criterion pass for an
absence of a run.
Appendix G. Verification of the references
There are 16 references. Eleven were checked against a printed copy or an official online
source; five were not ([5], [8], [9], [10], [13]). For the five, the citation is retained only
where the claim does not depend on the exact content of the source, and the places where
an obligation does depend on them are named below.
G.1 Verified, 11 entries. These are the classical results (Dirichlet, Linnik, quadratic reci-
procity, the composition law, the class-number estimate, the closure of the algebraic
numbers, Lindemann, the Kepler density) and the standard quantum references for
the adiabatic theorem and the Trotter formula. Each was checked for the statement
used, not for the whole of the source.
G.2 Unverified, 5 entries. [5], [8], [9], [10], [13]. Of these, [9] carries a proof obligation in
Lemma 5.1 (the gap-type adiabatic theorem): the theorem is standard and can be
checked independently in any textbook treatment, but the theorem number inside
that source was not confirmed. [10] is used for the local interpolation comparison in
Section 5.3, where the claim is an order of magnitude only. [5], [8] and [13] supply
context and constants and enter no proof chain.
G.3 What a reader should do. Check [9] first, since it is the only unverified entry with
a proof obligation; if the theorem number differs, only the citation needs correcting
and no conclusion changes. Then check [10] if the interpolation comparison matters
to the reader’s purpose.
Appendix H. Ledger consistency checklist
The eight items below are the last check before delivery; each is answered with a count,
and the counts are reproducible from the text.
(1) Thirty numbered statements: 25 [proved], 5 [programmatic], 0 [measured],
and the ledger has 30 rows.
(2) Every [programmatic] row is cited by no downstream argument: conditional
Lemma 3.2, Proposition 3.3, Remark 3.2, Conjecture 5.1, Proposition 5.2 appear in
no premise of any later statement.
(3) Every conditional depth named in the ledger has a findable place: the ten exter-
nal endpoints of Appendix E and the three intra-paper premises (Theorem 1.1,
Theorem 1.2, Proposition 3.1).
(4) Six assumptions A0–A5, and the abstract says six (R-F8).
(5) No universal statement without an adjudicator: the narrowed statements of Re-
marks 4.1 and 4.2 are the only ones that could have been universal, and both were
narrowed.
50
(6) No number without a place: every value of Appendix A appears at least once in the
body, and the body cites no value absent from Appendix A except the four dimeff
points, which are there too.
(7) The three grade tags are uniform: [proved], [programmatic], [measured], no
other tag in the body.
(8) The eight falsification records F-1 to F-8 and the eleven revision lines R-F1 to R-F11
are both complete, and their landing points sum to 104 = 49 + 1 + 35 + 19.
The eight items are answered with counts and not with adjectives, and the counts agree:
30 rows, 5 programmatic, 6 assumptions, 8 records, 11 revision lines, 104 landing points,
14 numerical rows, 10 endpoints. Appendix H item (9) in the earlier draft was a ninth
item asking for a count of the landing points; it was merged into item (8), since the two
recomputed the same sum.
Acknowledgements and tool statement
The author thanks the readers who reported the two arithmetic slips (the pooled de-
nominator and the 107-bit sentence), which became F-5 and the convention (ii) of Ap-
pendix F. On tools: the numerical values of Appendix A were computed by substitution
with a general-purpose calculator; the LaTeX typesetting used a standard distribution,
and the two figures were drawn with a vector drawing package inside the typesetting sys-
tem. No spectral computation, no solver run and no external model was used to produce
any conclusion; the five programmatic items are stated as programmatic for exactly this
reason.
51
