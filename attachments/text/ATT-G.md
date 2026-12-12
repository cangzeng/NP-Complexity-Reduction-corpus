Complexity Reduction G: A Quantum Ordinal
Holographic Framework — Categorical Encoding of
Discrete NP Problems and Conditional Speed-up
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper splits the question “can a discrete NP problem be carried by the
ordinal structure of a number field, and under what conditions does that carrying
yield a speed-up” into five layers — encoding, capacity, quantum, protocol, obstruc-
tion — and gives each layer its own criterion and its own boundary. The paper
does not claim to resolve the separation of P from NP, does not claim that any
experiment has been run, and does not claim that any unexecuted item has passed.
Encoding layer: a parameterised problem class NPor,p(φ, K, κ) is defined (Defini-
tion 1.1), and an explicit encoding of 3-SAT by the class group of a cyclotomic field
is constructed (Theorem 1.1), whose image has dim φ = O(n/ log n) generators,
21.71 at n = 100. The capacity accounting (Lemma 1.1, Proposition 1.1) gives the
capacity condition for injectivity: injectivity requires 2n ≤|Cl(Kn)|, equivalently
n log 2 ≤log |Cl(Kn)| ≤c pn log pn; at n = 100 with pn = 211 the left side is 69.3
nats and the right side 1129.2c nats, a factor 16.3 at c = 1, and the direction is
that capacity is sufficient rather than insufficient (comparing 1129 bits with 2100
mixes a logarithm with a cardinality). What still makes injectivity infeasible is
that the decidable subset recognises norms only (Proposition 1.2) together with
the inevitability of class-group folding (Remark 1.1.1). Quantum layer: an ordinal
Hamiltonian is given (Definition 3.1) with three assumptions H1–H3, and under
H1–H3 the collapse theorem is proved (Theorem 3.1); the linear interpolation path
needs T = O(n3/2/ε), that is 109 at n = 106, while the local adiabatic path gives
O(n1/2 log n), about 1.38 × 104 at n = 106, and it is proved that the earlier state-
ment “T = O(ε−1∥H∥2∆−2), that is O(n1+ε0)” is dimensionally self-contradictory
(Remark 3.1.1), the correct three-branch conclusion being given explicitly by the
gap exponent c. Protocol layer: the pre-registered ledger Rv1 (frozen 2026-12-03) is
fixed as Chapter 2 and read-only, its six predicates P1–P6 are uniformly not_run,
and the criteria and opportunity costs of the three protocols E-1–E-3 are registered
one by one; the unidentifiability of “formula first, data fitted” is proved (Proposi-
tion 4.1), the earlier formula T = 0.01·n1.01 ms and the tabulated 18.3 ms differing
by a factor 25 at n = 70 (0.73 ms against 18.3 ms), a contradiction registered as
record G-6. Obstruction layer: an obstruction theorem for norm-preserving embed-
dings is given (Theorem 5.1), its proof landing on the computability layer rather
than the transcendence layer; the earlier form of the obstruction as “the optimum is
transcendental” is falsified (record G-1): π and e are transcendental yet computable
to any precision in polynomial time, so transcendence itself is no obstruction, and
the same holds for the Kepler density δ = π/
√
18 = 0.7404805; what is genuinely
1
excluded is only the layer “a real input leaves the input model of the Turing ma-
chine” (Proposition 5.1). The ledger totals 30 tagged statements: 26 [proved],
4 [programmatic], 0 [measured]. All externally falsifiable assertions are regis-
tered in the read-only ledger of Chapter 2, status uniformly not_run. The paper
contains no retrospective narration of a “verified” character, and physical interpre-
tations (holographic duality, black-hole entropy analogies) are uniformly demoted
to discussion material outside the theorem system.
Keywords: ordinal encoding; ideal class group; adiabatic quantum evolution; conditional
complexity; pre-registered ledger; obstruction theorem
Introduction
Whether NP-complete problems admit a quantum speed-up is a question restated many
times in theoretical computer science without an answer.
Shor’s algorithm gives an
exponential speed-up for factoring and discrete logarithm ([12]), Grover’s algorithm a
quadratic speed-up for unstructured search ([13]), and adiabatic quantum computation
offers another route for combinatorial optimisation ([8]); yet in the worst-case sense no
known quantum algorithm is proved to break the classical barrier on NP-complete classes,
and the existing complexity evidence (query lower bounds, relativisation barriers) sug-
gests that a general breakthrough is very unlikely. The whole work of this paper is a
subtraction around that “impossible”: shrink the problem class to an explicitly param-
eterisable subclass, write the conclusions as conditionals, and list every external depen-
dence separately.
The object of the paper is the parameterised problem class NPor,p(φ, K, κ), whose
membership is determined by three explicit parameters: the encoding map φ, the field
family K, and the compression parameter κ (Definition 1.1). The motivation of this
design is a structural observation: the solution space of a discrete combinatorial problem
is a finite assignment on a finite set, and the ideal class group of a number field is exactly
a finite abelian group, so at the level of group theory there is a natural homomorphic
channel between them; continuous geometric problems, by contrast, fall outside the input
model of the Turing machine because their input is itself a real number, which is an
obstruction at the representation layer. The observation is no proof of NP ⊆BQP, but
inside the explicitly parameterised class it produces structure that can be checked.
The organisation is five layers, narrowing one by one: Chapter 1 gives the encoding
layer and answers “can it be encoded, and what is lost in encoding”; Chapter 2 gives
the ledger, which registers and does not judge; Chapter 3 gives the quantum layer and
answers “is the speed-up a theorem or an assumption”; Chapter 4 gives the protocol layer
and answers “if it is to be tested, what is tested and what counts as passing”; Chapter 5
gives the obstruction layer and answers “which problems cannot enter at all”. Chapter 6
only summarises and introduces no new assertion. The purpose of this order is that a
reader may see at any point what a conclusion depends on, rather than being told at the
end that “all of the above is conditional”.
Three disciplines run through the text. First, marking of conditional depth: every the-
orem lists explicitly the assumptions it depends on, every unverified condition is written
as a conditional, and the conditional-depth column must be findable in the ledger. Sec-
ond, external-ledger discipline: all experimental assertions are registered in pre-registered
form in Chapter 2, unexecuted ones are marked not_run, retrospective narration is for-
2
bidden and reference in the perfect tense is forbidden. Third, provability of the proofs:
all proofs use standard tools only (algebraic number theory, the adiabatic theorem, the
Trotter decomposition), and any negative argument whose reason is “a transcendental
number cannot be represented” is explicitly identified and replaced.
What differs from the common way of writing is not the novelty of the conclusions
but their falsifiability: every negative conclusion states under what condition it fails
(Sections 1.5, 3.6, 4.5, 5.4), every falsified original idea keeps an asset destination (the
eight records of Section 6.4), and every numerical value is given with a recomputable
expression (the thirteen rows of Appendix A.4). Statements outside these ranges are not
written.
A remark before citation
Three reminders for a reader before citing the paper. First, the “speed-up” is always a
conditional: Theorem 3.1 has H1–H3 as premises, of which H2 (a polynomial lower bound
on the gap) has no analytic proof on general instance families, and the paper writes it as
an independently checkable condition and not as a proved fact. Second, the “encoding”
is always many-to-one: the capacity accounting (Proposition 1.1) proves that an injec-
tive encoding cannot carry all assignments, so the conclusions cover decision only and
not search; any citation reading the paper as “giving a solution path” is a misreading.
Third, the “obstruction” is always a narrow criterion: Theorem 5.1 excludes the inter-
section “norm-preserving embedding plus non-computable optimum”, not the universal
statement “continuous problems are uniformly unencodable”; the latter is registered here
as a statement with no adjudicator (Remark 5.2).
1
The parameterised problem class: syntax, capacity
and encoding
This chapter is the encoding layer and answers the first question: can a discrete NP
problem be carried by the ideal class group of a number field, and what is lost in carrying
it. The order is: first the finite syntax (Definition 1.1), then the capacity accounting
(Lemma 1.1 and Proposition 1.1), then the explicit encoding of 3-SAT (Theorem 1.1), and
finally decidability as a proposition of its own (Proposition 1.2). The capacity accounting
precedes the encoding because it decides how far an encoding can go: first compute “it
does not fit” or “it fits”, then discuss how to put things in.
1.1
Finite syntax and the three parameters
Definition 1.1 (Ordinal-encodable problem class). Let K = {Kn} be a family of number
fields constructible in time poly(n), let φ = {φn} be a family of maps, and let κ > 0 be
a compression parameter. A decision problem L belongs to NPor,p(φ, K, κ) if and only if
there is a polynomial-time computable map φn from the n-size instances of L to Cl(Kn)
satisfying three conditions: (1) preservation of solvability: x ∈L if and only if φn(x) ∈
S(Kn), where S(Kn) ⊆Cl(Kn) is an explicitly given decidable subset whose membership
test runs in time poly(n); (2) dimension constraint: log |Cl(Kn)| ≤c n log n, that is,
the bit length of the class group is polynomial in n — the bound is not taken as O(log n)
because, by the capacity condition of Section 1.2, injectivity requires n log 2 ≤log |Cl(Kn)|,
3
and writing the upper bound as O(log n) would contradict the 2n candidate assignments
and exclude every non-empty encoding; (3) compression condition: κ · dim(φn) ≥104
holds in the target size range, where dim(φn) is the number of generators of the image of
φn.
The three conditions have different roles. The first (preservation of solvability) is
semantic and decides whether the encoding is correct; the second (dimension constraint)
is a capacity condition and decides whether the encoding fits; the third (compression)
is a size condition and decides at what scale the encoding has content. None implies
another: if the semantics hold and the capacity does not, the encoding works only at
small scale (Table 1.1); if the capacity is ample and the semantics fail, the encoding is
only a homomorphism and gives no decision; if both hold and the compression does not,
the framework has no content at the target scale. Chapters 1 and 3 correspond to the
first two conditions and to the third respectively.
The first clause of the definition deserves a word of its own. It uses “an explicitly
given decidable subset” and not “the subset of the class group corresponding to valid
assignments”, because the latter is circular: if S(Kn) were defined as “corresponding
to valid assignments”, the property to be proved (faithfulness of the encoding) would
already be written into the definition. The present wording requires S(Kn) to be given at
definition time by an explicit algorithm (here the norm criterion, Section 1.4), and leaves
faithfulness to a theorem. This step is the foundation of the whole text: a definition that
does not presuppose the conclusion leaves the conclusion with content.
The three parameters act differently. φ decides what is encoded and must be com-
putable in polynomial time, otherwise even the first clause cannot start; K decides where
the encoding lands, its class-group size deciding the capacity and its construction decid-
ing whether φ can be written explicitly; κ decides how tightly things are compressed and
appears only in the third clause, as the multiplier converting “the number of generators
of the image” into “a compression ratio”. Of the three, only the choice of K constrains
φ in return: the smaller the class group, the more crowded the image of φ and the more
folding (Proposition 1.1).
What is preserved: NPor,p is a class explicitly delimited by three parameters, whose
membership can be checked clause by clause, and not a container of “all encodable prob-
lems”. / How it is likely to be misread: that the class is a subclass of NP and hence that
the paper gives a speed-up for an NP subclass. The relation of the class to NP is not
given here: the decision complexity of each problem inside the class is given conditionally
by Chapter 3, and whether problems outside the class admit encodings is not discussed
(item (1) of Section 6.5).
Three optional structures for the class group, each with its price. First, the imaginary
quadratic field: the class group is small (hK often between 1 and a few tens), the group law
can be realised explicitly by binary quadratic forms, and the price is the lowest; but the
capacity cannot carry the image of n variables (the injectivity threshold of Proposition 1.1
is tightest on this family). Second, the cyclotomic field: the class-group size grows with
pn, the capacity is ample, but the pre-computation table has O(pn) entries — 211 entries
at pn = 211, storable; not storable at pn = 221 (Proposition 1.3).
Third, a general
number field: neither the capacity nor the price is controlled, and the paper does not
use it. The comparison shows that the cyclotomic choice is made not because it is more
natural mathematically, but because its capacity and its pre-computation price can both
be written as explicit functions of n.
4
1.2
Capacity against solution-space size
Lemma 1.1 (Analytic upper bound on class-group capacity). [proved] Let Kn = Q(ζpn)
be the cyclotomic field with pn the least prime greater than 2n. Then there is an absolute
constant c with log |Cl(Kn)| ≤c pn log pn (natural logarithm). Moreover, if the encoding
is required to be injective, then 2n ≤|Cl(Kn)|.
Proof. Two steps. First, the upper bound: the analytic class-number formula of the
cyclotomic field writes log |Cl(Kn)| as a finite product of values L(1, χ) plus logarithmic
terms, the Minkowski bound bounds the norm of an integral ideal in each class, and the
standard estimate ([4], Chapter 3) gives log |Cl(Kn)| = O(pn log pn) with a constant c
independent of pn. Second, the necessary condition for injectivity: an injective encoding
maps 2n candidate assignments to pairwise distinct classes, so the cardinality of the image
is at least 2n, and the image lies in Cl(Kn), whence 2n ≤|Cl(Kn)|. □
Proposition 1.1 (Capacity does not rule out injectivity; the obstruction lies in the
criterion). [proved] Suppose log |Cl(Kn)| ≤c pn log pn with pn the least prime greater
than 2n (so pn < 4n by Bertrand’s estimate). Then the capacity condition for an injective
encoding is n log 2 ≤c pn log pn. Taking n = 100 and pn = 211: the left side is 69.3 nats,
the right side 1129.2c nats, and at c = 1 the right side is 16.3 times the left; as n grows
the right side grows like 2n log 2n and the left like n log 2, so the ratio grows like 2 log n
and the capacity becomes more ample. Hence capacity is no obstruction to injectivity;
injectivity fails because the decision subset recognises norms only and because the decision
cost cannot keep up (Proposition 1.2), not because the things do not fit.
Proof. Three steps. First, substitution: at n = 100 the least prime greater than 200 is
211, and pn log pn = 211 × 5.352 = 1129.2 nats. Second, comparison: injectivity requires
n log 2 = 69.3 ≤1129.2c, that is c ≥0.061; the inequality is slack (the left side is 1/16.3
of the right), so the capacity admits injectivity. Third, growth: the right side is about
2n log 2n, the left is n log 2, and the ratio is about 2 log n, increasing monotonically in n,
so the capacity becomes more ample with n. □
One correction. Reading this item as an “injectivity threshold” reads the inequality
backwards: when the left side is smaller than the right, the condition holds rather than
fails. The threshold language belongs to the opposite inequality, and the paper writes
the item in the direction actually used.
The coupling of capacity and criterion. Capacity (the bit count of the class-group
order) and criterion (the decision cost of the decidable subset) are two things, and the
accounting here computes them separately: capacity gives “how much can be put in
at most”, the criterion gives “how much can be taken out”. Capacity alone gives the
wrong conclusion “injectivity is feasible”; criterion alone gives the wrong conclusion “the
encoding is useless”. Together they give the correct picture: the capacity suffices while
the criterion recognises norms only, so the image of an injective encoding falls into the
undecidable part (Remark 1.2). This coupling is the ground for the division of labour
between this chapter and Chapter 3: Chapter 3 needs only the capacity (the order of D),
not the criterion.
What is preserved: the capacity accounting does not say “capacity is insufficient”
but “capacity grows faster than the solution space while the cost of the decidable subset
cannot keep up”. / How it is likely to be misread: that Proposition 1.1 proves an injective
encoding impossible. It proves that, with S(Kn) given by the norm criterion, the image
of an injective encoding falls into the undecidable part (Remark 1.2); if an arbitrary
5
decidable subset were allowed, injectivity would not be impossible in capacity, and the
construction here simply does not adopt it.
Remark 1.1 (The size price of the compression condition). [proved] The compression
condition κ · dim(φn) ≥104 combined with dim(φn) = O(n/ log n) requires n/ log n ≥
104/κ. At κ = 1 the minimal size is n ≈1.17×105 (n/ log n first reaches 104 at 116,672);
at κ = 10 it is about 9.1 × 103; at κ = 100 it is about 648 (the first integer solution
of n/ ln n = 100, since n/ ln n = 100.0 at n = 648).
The compression condition is
therefore not a slogan holding at every scale but an inequality that pins the size lower
bound (Table 1.1).
Table 1.1: Minimal size of the compression condition (computed with dim φ = n/ log n
and κ · dim φ ≥104).
κ
required n/ log n
minimal n (rounded)
note
1
104
1.17 × 105
end-to-end validation (protocol E-3) is far below this scale
10
103
9.1 × 103
one order of magnitude lower than the κ = 1 row
100
102
648
648/ ln 648 = 100.0; usable as a supplement beyond
n = 1, 2, 3
Reading Table 1.1. The three rows differ only in the first column: raising κ tenfold
lowers the required size by about one order of magnitude, because n/ log n increases
monotonically in n. This does not mean “a knob that buys speed-up”: κ changes only
the threshold of the compression condition and not the time bound of Theorem 3.1, which
is fixed by the gap exponent c alone (Remark 3.1.1). The table turns “compression” from
an adjective into a checkable size lower bound.
1.3
Existence of the encoding
Lemma 1.2 (Supply of split prime ideals). [proved] Let Kn = Q(ζpn) with pn prime.
Then for every rational prime q with q ≡1 (mod pn) there are exactly n prime ideals of
norm q in Kn, each with residue field Fq; for a prime power qe the ideal (q)e has norm
qen, while a single prime ideal can have norm only q or pn. Hence “for every integer N
there is a prime ideal of norm N” is false: the norm is the cardinality of the residue field
and can only be a rational prime (or its power). The class of a split prime q is located in
the pre-computed table in O(log hK) group operations.
Proof. Two steps. First, existence: for q ≡1 (mod pn) the ideal (q) splits completely
into n prime ideals, each with residue field Fq and hence norm q; for q = pn one has
(pn) = (1 −ζ)pn−1 with norm pn. Second, exclusion: if every prime factor of N is neither
≡1 (mod pn) nor equal to pn, then (N) does not split and no prime ideal of norm N
exists; this step excludes “arbitrary N” and is the reason Theorem 1.1 can use split primes
only as weights. □
Theorem 1.1 (Existence of an ordinal encoding of 3-SAT). [proved] There exist an
explicitly constructed field family K = {Q(ζpn)}, an explicitly decidable subset S(Kn) ⊆
Cl(Kn) and a polynomial-time computable map φn such that for an n-variable instance
x of 3-SAT: x is satisfiable if and only if φn(x) ∈S(Kn); and log |Cl(Kn)| = O(n log n)
with dim(φn) = O(n/ log n).
6
Proof. Three steps. First, reduction at the combinatorial layer: a 3-SAT instance is
converted by the textbook reduction into a subset-sum instance with m = O(n) clauses,
satisfiability preserved, size poly(n). Second, encoding into the class group: take pn the
least prime greater than 2n and n split primes q1, . . . , qn, each qi ≡1 (mod pn), which
exist by Lemma 1.2 and Dirichlet’s theorem. Let φn(x) be the class coordinates of the
ideal ax =
Q
i:xi=1 qi; by unique factorisation N(ax) =
Q
i:xi=1 qi, that is the multiplicative
subset-sum value b of the assignment. Let S(Kn) be the set of all ideal classes whose
reduced representative has norm in the realisable subset-sum value set V .
This step
closes only for instance families “all prime factors of the weights are split primes”; the
congruence-type encoding for general weights is item (2) of Section 6.5. Third, capacity
and dimension: log |Cl(Kn)| ≤c pn log pn = O(n log n), and the image is generated by
the class coordinates of b, so dim(φn) = O(m/ log m) = O(n/ log n). □
Two prices of the reduction.
First, the clause count: m = O(n) comes from the
standard 3-SAT reduction (one row per clause), so m is of the same order as n. Second,
the modulus: the subset-sum target b has bit length O(m log m), and taking prime ideals
requires N ≤pn, so pn must exceed the order of b; this is the direct reason for taking
pn greater than 2n (Proposition 1.3). The two prices show that the reduction does not
change satisfiability but changes the size parameter, and the capacity accounting must
be done at the changed size.
A sentence to add to the third step of the proof. dim(φn) = O(n/ log n) does not
mean “the generators are few” but “the dimension of the image is below the number of
variables”: n variables need n bits to be distinguished, while the class group offers only
O(n/ log n) generators, so the dimension of the image is insufficient, which is the source
of the “assignments are not preserved” of Section 1.4. Written clearly, this step prevents
a reader from taking Theorem 1.1 as “lossless encoding”.
3-SAT
instance x
subset sum
(A, b, m)
split primes
qi ≡1 (pn)
ideal
ax = Q
xi=1 qi
class
[ax] ∈Cl(Kn)
membership
[ax] ∈S(Kn)
reduction, m = O(n)
norm N(ax) = b
criterion: norm only
capacity: 2n assignments fold onto |Cl(Kn)| classes
faithful for decision, lossy for assignments
Figure 1: The encoding pipeline of Theorem 1.1. The instance is reduced to a subset
sum, the target value b is realised as the norm of an ideal built from split primes, and
the ideal is read as a class of the cyclotomic class group. The last box is the decidable
subset: membership is decided by a norm comparison only, which is why the encoding is
faithful for decision and lossy for assignments.
Proposition 1.3 (The prime choice of the earlier version breaks the dimension
constraint). [proved] Suppose, as in the earlier version, that pn is taken as the
least prime greater than 2m+1 (m the bit length of the reduced subset-sum instance).
Then log |Cl(Kn)| ≤c pn log pn grows exponentially in 2m, and clause (2) of Defini-
tion 1.1, log |Cl(Kn)| ≤c n log n, fails; at m = 20 one has pn > 221 = 2,097,152 and
pn log pn ≈2.1 × 106 × 14.6 = 3.06 × 107, so log2 |Cl| is already of order 107 while the
polynomial bound in n is of order 101.
Proof. Two steps. First, substitution: pn > 2m+1 gives pn log pn ≥2m+1 ·(m+1) log 2,
exponential in m. Second, comparison: with m = poly(n) the right side is 2poly(n), while
7
clause (2) requires log |Cl(Kn)| = O(n log n); the two cannot hold together. Hence the
earlier choice conflicts with the third clause of Theorem 1.1, and the present text takes
pn as the least prime greater than 2n (Theorem 1.1), which makes log |Cl| = O(n log n)
compatible with dim φ = O(n/ log n). □
What is preserved: the prime choice is the size knob of the encoding — taken large,
the capacity grows fast but the dimension constraint collapses; taken small, the dimension
constraint holds but the capacity is tight. / How it is likely to be misread: that Theo-
rem 1.1 and Theorem 3.1 can be joined directly. Their size requirements differ by about
five orders of magnitude (Corollary 3.1.1), a gap written as a diagnosis in Chapter 3.
Remark 1.1.1 (Folding is inevitable, not a defect of the construction). [proved] By
Proposition 1.1 and the third step of Theorem 1.1, every encoding satisfying the dimension
constraint (2) must fold the 2n candidate assignments onto |Cl(Kn)| ≤2O(n) classes, a
folding factor of at least 2n−O(log n). The construction here arranges the folding to occur
“only on unsatisfiable assignments”, that is, several assignments in one class are either
all satisfiable or all unsatisfiable; this property is guaranteed by the norm criterion for
S(Kn) (Proposition 1.2).
What is preserved: folding is a structural price of the encoding, not sloppiness of
an implementation. Any text claiming “a lossless encoding of NP problems into a class
group of polynomial size” conflicts with Proposition 1.1. / How it is likely to be misread:
that folding means the encoding is unfaithful. Faithfulness requires only “satisfiable iff
the image lies in S(Kn)”, and what is folded away are exactly the assignments with the
same satisfiability, so faithfulness survives and the assignments do not.
Remark 1.2 (Three consequences of many-to-one). [proved] First, decision is pre-
served: assignments in one class have the same satisfiability, so membership in S(Kn)
gives a decision. Second, assignments cannot be recovered: given [a] ∈S(Kn), no unique
assignment can be read back from the class coordinates, the cost being at least the folding
factor 2n−O(log n). Third, the search layer needs a mechanism of its own: to output an
assignment one must add a readout protocol (H3 of Chapter 3 and E-3 of Chapter 4),
and that protocol guarantees fidelity only under H3.
What is preserved: Theorem 1.1 gives an encoding of the decision problem, not of the
search problem. / How it is likely to be misread: that since the encoding is decidable,
solving equals deciding. Deciding returns “yes/no”, while solving must return an assign-
ment, which needs a readout mechanism at a separate cost (third clause of Remark 1.2).
1.4
Decidability of the criterion
Proposition 1.2 (Membership in S(Kn) is decidable in polynomial time). [proved]
Suppose S(Kn) is given by the norm criterion: for an ideal class [a] with representative
ideal a, [a] ∈S(Kn) if and only if N(a) belongs to the realisable subset-sum value set V .
Then the membership test takes O(log |disc|) bit operations, independent of the instance
size.
Proof. Three steps. First, the norm: N(a) is given by the prime-ideal decomposition
of a, each prime ideal having a rational prime as norm, and the product is N(a), at a
cost of O(log |disc|) bit operations for the decomposition. Second, set comparison: V
consists of the O(m) target values of the subset-sum instance, compared at cost O(m).
8
Third, verification of the class coordinates: [a] is located in the pre-computed table of
Lemma 1.2 at cost O(log hK). The three steps total poly(log |disc|, m) = poly(n). □
What is preserved: the decision cost is independent of the instance size and depends
only on the bit length of the discriminant, which is why a “decidable subset” can enter
the definition. / How it is likely to be misread: that a small decision cost means an easy
encoding. The cost of encoding (constructing a) is separate: it requires solving a subset
sum, and the paper does not claim that this can be done in polynomial time (item (2) of
Section 6.5).
Two ways of writing the encoding map. First, the norm type: φ(x) is given by the
norm of the target value b, that is by the class of a prime ideal of norm b; the advantage is
a simple criterion (the norm comparison of Proposition 1.2), the disadvantage is many-to-
one (one norm may carry several classes). Second, the coordinate type: φ(x) is given by
the coordinate vector of b in the generators of the class group; the advantage is uniqueness
of the coordinates, the disadvantage is that computing them requires solving a discrete-
logarithm-type problem at high cost. The paper takes the first type because checkability
of the criterion takes precedence over uniqueness of the coordinates: only a decision is
needed, not recovery of coordinates (Remark 1.2).
Criterion and certificate. The criterion (Proposition 1.2) answers “is a given class
in S(Kn)”, the certificate answers “is a given ideal really a representative of that class”.
The former is a set-membership problem, the latter a representative problem. The paper
separates them: the criterion compares norms and coordinates, the certificate needs
an additional verification of the decomposition (the third step of Appendix D.1). The
separation matters because deciding needs only the criterion, while verifying a candidate
solution needs a certificate; conflating the two would suggest that “fast decision” equals
“fast verification”.
1.5
Failure criteria and citation closure
There are three failure criteria. First, if K is taken as a general number field instead
of a cyclotomic one, the analytic bound of Lemma 1.1 no longer holds (class numbers
of general fields have no equally strong upper bound) and the threshold accounting of
Proposition 1.1 fails. Second, if S(Kn) is given not by the norm criterion but by “some
non-linear predicate on the class coordinates”, the third step of Proposition 1.2 fails and
the decision cost rises to O(hK). Third, if κ is taken as 0 (no compression), the third
clause of Definition 1.1 holds trivially, the compression condition loses its content, and
the size diagnosis of Chapter 3 (Corollary 3.1.1) no longer applies.
Citation closure.
The chapter depends on three external endpoints: the analytic
estimate of cyclotomic class numbers ([4]); Dirichlet’s theorem and Bertrand’s estimate
(Lemma 1.2 and the bound on pn in Proposition 1.1, [5]); and the construction of the
class-group pre-computed table ([2], Chapter 5). It cites no conclusion of Chapters 2–5;
the Hamiltonian of Chapter 3 uses only the class-group structure of this chapter, and the
obstruction of Chapter 5 uses only Definition 1.1.
1.6
Evidence status of the chapter
The chapter contains 9 [proved] items (Lemma 1.1, Proposition 1.1, Remark 1.1,
Lemma 1.2, Theorem 1.1, Proposition 1.3, Remark 1.1.1, Remark 1.2, Proposition 1.2),
0 [programmatic] and 0 [measured]; Definition 1.1 carries no tag. The nine condi-
9
tional depths are: Lemma 1.1 depends on the analytic class-number formula and the
Minkowski bound; Proposition 1.1 on Lemma 1.1 and Bertrand’s estimate; Remark 1.1
on dim φ = O(n/ log n); Lemma 1.2 on Dirichlet’s theorem and the splitting law of cy-
clotomic fields; Theorem 1.1 on Lemma 1.2 and the capacity accounting; Proposition 1.3
on the prime choice of Theorem 1.1 and the exponential growth of log |Cl|; Remark 1.1.1
on Proposition 1.1 and the third step of Theorem 1.1; Remark 1.2 on the folding factor;
Proposition 1.2 on the norm criterion and the pre-computed table of Lemma 1.2. If any
of these endpoints is replaced, the corresponding item must be recomputed, not merely
given a different constant.
2
External ledger and machine-checked registration
This chapter is the registration site of the external ledger, fixed as read-only by the pre-
registered protocol: no place in the body may rewrite this chapter, and no number may be
filled in inside it. It does two things only — pin down the four-level declaration system
and the clauses of rule book Rv1, and register every externally falsifiable assertion as
not_run. A reader who wants to check whether the “unexecuted” of this paper is honest
checks the six-row registration table of this chapter and the field table of Appendix F.
2.1
The four-level declaration system
Every substantive assertion in the text carries one of the following labels: proved (a com-
plete proof is given in the body or the appendix, or a complete reduction to a theorem of a
cited source); conditional (the theorem holds with an explicit dependence on assumptions
listed in the text, the proof being complete under those assumptions); programmatic (the
core step is unclosed and is marked as a target to be proved); not executed (an externally
decidable assertion whose adjudication needs a record outside the author’s control, with
no such record currently bound). The bookkeeping here is: conditional and proved are
merged into [proved], but the conditional-depth column must name the assumptions
relied on; programmatic is a file of its own; not executed does not enter the three grades
and is registered in this chapter as not_run only. Any assertion about concrete hardware,
running time, fidelity or speed-up ratio is not executed and appears only in pre-registered
form.
2.2
Rule book Rv1 (frozen 2026-12-03)
Rule Rv1-1 (record fields): every experimental record contains eight fields — record_id,
claim_id, timestamp, backend name, job_id, calibration-snapshot hash, instance hash,
code commit number; a record missing any field is void, and no “note saved elsewhere”
may replace it.
Rule Rv1-2 (zero backfill, zero retry): after the freeze no data may be backfilled and
no retried result may be selected; failed runs are registered alike, and a failed entry may
not be removed from the sample because it is unfavourable.
Rule Rv1-3 (pre-registered form): every assertion bound by the ledger is written
as “under the frozen rules Rv1, the metric X will behave as Y within window W”;
retrospective narration is forbidden and reference in the perfect tense to an unexecuted
item is forbidden.
10
Rule Rv1-4 (source class): every number in the ledger carries the line number of its
source, and the source class is uniformly registered as “external ledger”, never mixed with
“self-certified”; self-certified numbers (such as the analytic accounting of Chapter 1) do
not enter the ledger and appear only in the body and in Appendix A.4.
Why the four rules are so restrained. Rv1-1 fixes fields and not the experimental
design; Rv1-2 fixes records and not the criteria; Rv1-3 fixes the tense and not the con-
clusion; Rv1-4 fixes the source and not the value. Together they make the “external
ledger” an auditable object rather than promotional material: a rule that allowed “filling
in afterwards” would leave the ledger unable to prove that something was not done at the
time, and a rule that allowed “selecting retries” would leave it unable to distinguish “not
measured” from “measured but only the good ones kept”. The restraint lies in the fact
that none of the four carries a methodological duty — methodology lives in Chapter 3
and Appendix F.
The division of labour among the six predicates: P1 governs “is the encoding correct”,
P2 “is the calibration stable”, P3 “is the comparison credible”, P4 “is the slope inter-
pretable”, P5 “is the instance recomputable”, and P6 “are failures explicitly recorded”.
None of the six governs “is the result favourable” — and that is the boundary between
a ledger and an experimental report: the ledger registers assertions and criteria, not the
quality of conclusions. None of the six governs “is the theory correct” either: the truth
of the theory is carried by the proofs and the ledger of Chapters 1, 3 and 5, while the
ledger carries only the externally decidable part.
2.3
Registration of the machine-checked predicates
Each predicate defines an input domain, a decision formula, a pass criterion, a cost bound
and a refusal case, and the complete definitions accompany the protocols of Appendix F.
The status of all six predicates is not_run, and the criterion texts are given in Appendix D.
Table 2.1: Registration of the machine-checked predicates (rule book Rv1, frozen 2026-
12-03). All six are not_run.
No.
Assertion
Pass criterion
Status
P1
the encoding preserves satisfiability on
n = 1, 2, 3 instances
end-to-end rerun agrees, and an empty-set
return must be asserted explicitly
not_run
P2
the peak of the κ scan falls inside the
pre-registered window
independent rerun agrees on the peak,
opportunity-cost line locatable
not_run
P3
the quantum time against the frozen
baseline falls inside the independent rerun
interval
baseline version, timeout and single-thread
configuration all frozen
not_run
P4
the 95% confidence interval of the fitted
slope contains the pre-registered value
single-blind, readout and decoherence all
three present before synthesis
not_run
P5
the instance hash and seed are
pre-registered
instance hash and generation seed
recomputable
not_run
P6
known risk channels of the reference
implementation
an empty-set return at large norm must
trigger an assertion, not a silent skip
not_run
The relation between the version number and ledger consistency. The version number
does not mark “old and new” but delimits “which group of records counts”. If fields are
filled in without changing the version number, old and new records mix and item (6) of
Appendix H (no reference in the perfect tense) cannot pass; if the version number changes
while old records are overwritten, the “zero backfill” of Rv1-2 is violated. Hence only one
operation is allowed: open a new version number and append records, keeping the old
version as it stands.
11
2.4
Freeze date and version relation
The freeze date of rule book Rv1 is 2026-12-03 and the version number of this paper is
Rv1-v1; any addition or removal of a field requires a new version number (Rv1-v2), and
the records of the old version neither lapse because of the new one nor are backfilled by
it. Item (6) of the ledger consistency check of Chapter 6 (whether P1–P6 are cited in
the perfect tense) is directly related to this section: as long as the version number is still
Rv1-v1 and the six predicates are still not_run, any writing of “has passed” violates this
section. The point appears in three places in the body (below Table 2.1, in the criterion
column of protocol E-2 in Section 4.3, and at the end of Appendix D), all pointing to
the same thing in different words, and the reader should take the end of Appendix D as
authoritative.
The read-only character of this chapter and the proportion of “not executed” are two
sides of one thing: if an assertion is turned into the perfect tense, Rv1-3 is violated; if a
not_run item is treated in the body as established, item (6) of the ledger consistency check
of Chapter 6 fails. This chapter takes part in no rewriting; the rewriting proceeds chapter
by chapter from Chapter 1, and Chapter 6 only summarises without citing numbers from
this chapter.
3
The ordinal Hamiltonian and the collapse theorem
This chapter is the quantum layer and answers the second question: is the speed-up a
theorem or an assumption. The answer is in the title: it is a conditional theorem, and
the list of conditions is the whole content of the chapter. The organisation is “truncation
— assumptions — time bound — diagnosis”: first the Hamiltonian is written as a finite
object (Definition 3.1), then the conditions are named one by one (H1–H3), then the time
bound follows from the adiabatic lower bound (Lemma 3.1, Theorem 3.1), and finally a
diagnosis (Corollary 3.1.1) states at what scale the construction of this paper fails by
itself.
3.1
Finite truncation of the ordinal Hamiltonian
Definition 3.1 (Ordinal Hamiltonian, finite version). Fix a number field Kn and a frozen
basis {|g⟩: g ∈G} with G a generator set of Cl(Kn) (frozen by the class-group pre-
computed table) and basis dimension D = |Cl(Kn)|. The ordinal Hamiltonian is H =
Pm
i=1 aiZi+λ P
p N(p)Xp, where m = |G|, ai is given by the class coordinates of the image
of φn through an explicit homomorphism, the second sum runs only over prime ideals p
of norm at most poly(n), N(p) is the absolute norm of the prime ideal, Xp is a Pauli-X
operator acting on a specified bit, and λ is a real coupling constant. All operators act on
a D-dimensional space; there is no non-finite object.
The relation between the basis dimension D and the class number hK. Definition 3.1
takes D = |Cl(Kn)| = hK, so D grows with hK. The analytic upper bound on hK is
given by Lemma 1.1 (O(pn log pn) bits) and the lower bound by the class-number formula
(typically 1 to a polynomial). The range of D decides two things: the upper bound
m = |G| ≤log2 D (first step of Proposition 3.1) and the order of the readout cost log D
(third and fourth steps of Theorem 3.1). Hence the paper requires only “polynomial bits”
of D, not a specific value — the value varies with the field family and writing it down
would make it uncheckable.
12
The first constraint of the definition is that G is a generator set and not the whole
group. This makes m = |G| ≤log2 D hold, and it also determines that the later bound
on ∥H∥1 can be written as n1/2 and not as D. With the whole group one would have
m = D, and the coefficient-sum bound would fail at once (the first step of Proposition 3.1
depends on m ≤n1/2/2).
Three prohibitions of the truncation. First, infinite-dimensional carriers are forbidden:
any infinite-dimensional object called an “ordinal state” may not enter the Hamiltonian,
since it has no finite input-output predicate and cannot be decided. Second, untruncated
sets of prime ideals are forbidden: the second sum runs only over prime ideals of norm
at most poly(n), the remainder is truncated, and the truncation error must be listed
separately in the Trotter error of Appendix A.2.5.
Third, an undefined “connection-
kernel” term is forbidden: if a term’s action cannot be written as a linear combination
of finitely many Pauli operators, it cannot be compiled into a circuit and cannot enter
H1.
The three prohibitions compress the Hamiltonian from a formal notation into a
compilable object.
What is preserved: every term of the Hamiltonian is a finite object — finitely many
qubits, finitely many coefficients, finitely many interaction edges. / How it is likely to
be misread: that the definition already gives a physical implementation. The definition
fixes the mathematical form only; H1 carries the layer “can it be realised on a gate set”.
The compilation cost of the Hamiltonian. The Pauli sum of Definition 3.1 must be
compiled into a gate sequence, and the cost is decided by two things: the number of
terms m and the number of qubits per term (at most 3-local). The number of terms is
O(n), so the compilation depth is of order O(n); with parallelism allowed, the depth can
be compressed to O(log n) by layering non-commuting terms through the commutation
relations. The paper does not claim that the compilation has been carried out, and writes
the compilation cost as one segment of the pipeline (Section 4.1), because the constant
factor of the compilation does not affect the exponent of Theorem 3.1.
3.2
The assumption system H1–H3
H1 (compression condition): κ·dim(φn) ≥104. This looks technical but is a size threshold;
by Table 1.1 the minimal size is 1.17 × 105 at κ = 1 and about 700 at κ = 100. At any
scale not satisfying H1 the claim of a compression ratio does not hold.
H2 (gap condition): the gap of H between the ground state and the first excited state
satisfies ∆(n) ≥c0n−1/2 with c0 > 0, and ∆can be verified by an independent spectral
computation. This is the only hard condition of the chapter: only when H2 fails does the
time bound jump from polynomial to exponential.
H3 (ground-state faithfulness): the squared overlap between the support of the ground
state of H and the computational basis state corresponding to a satisfying assignment is
at least 2/3. This connects “evolving to the ground state” with “the correctness of the
decision”; without it the readout has no fidelity guarantee.
The consequences of failure, listed one by one for audit. H1 fails: the compression-
ratio claim does not hold, but the time bound is unaffected (H1 enters only clause (3)
of Definition 1.1, not Theorem 3.1). H2 fails: the denominator changes from n−2c to
exponentially small, the time bound becomes exponential, and this is the only one of
the three that changes the nature of the conclusion. H3 fails: the final measurement
can decide only “lowest energy”, not “satisfiable”, and the framework falls back to an
energy-minimisation machine. The three consequences do not overlap, and this list is the
13
direct source of the “boundary or failure channel” column of the ledger of Section 6.2.
3.3
Coefficient sum and adiabatic lower bound
Proposition 3.1 (Explicit bound on the coefficient sum). [proved] (conditional depth:
the compression convention of clause (3) of Definition 1.1 and the convention that G is
a generator set) If m ≤n1/2/2 and λ P
p |N(p)| ≤n1/2/2, then ∥H∥1 ≤n1/2, and hence
∥H∥≤n1/2 (the spectral norm does not exceed the coefficient sum).
Proof. Three steps. First, the Z terms: P |ai| ≤m max |ai|, and by the generator
count of H1 together with the normalisation max |ai| ≤1 this is at most m. Second, the
X terms: the hypothesis gives at most n1/2/2 directly. Third, sum and spectral norm:
∥H∥1 ≤m + n1/2/2 ≤n1/2, and the spectral norm does not exceed the coefficient sum
(Pauli operators have spectral radius 1). □
The coupling of the coefficient sum with the norm decay. The bound of Proposition 3.1
rests on two conventions: the generator count m ≤n1/2/2 and the norm weight λ P |N| ≤
n1/2/2. The former is guaranteed by H1, the latter by the decay of Lemma 3.2. If only one
holds, the coefficient-sum bound fails: exceeding m lets the Z terms overflow, exceeding
λ
P |N| lets the X terms overflow. The paper writes both as explicit inequalities rather
than “chosen suitably”, so that the bound can be checked term by term (Appendix A.2.1).
Numerical accounting. Take n = 104, so n1/2/2 = 50 and n1/2 = 100. If m = 30 (that
is log2 D ≤30, corresponding to D ≤1.07×109) and λ P |N| = 50, then ∥H∥1 = 80 ≤100
and the condition of Proposition 3.1 holds. The use of this example is to show that the
bound of H1 is no asymptotic slogan: at n = 104 it only requires D to stay below the
order of 109.
Lemma 3.2 (Convergence of the norm-weighted sum). [proved] Let λ
P
p |N(p)| run
only over prime ideals of norm at most poly(n), each counted with the multiplicity
with which it occurs in the class group.
With truncation X
= n log n, the sum
P
N(p)≤X |N(p)| = O(n log n) (and O(n) when the coefficients are normalised by 1/N(p));
if the coefficients decay like log−2 N(p), the sum converges to O(n) with truncation error
O(n/ log2 n). The statement and the proof use the same X, and there are no longer two
truncations “first poly(n), then n log n”.
Proof.
Two steps.
First, counting: the number of prime ideals of norm at most
X is O(X/ log X), and after normalisation each contributes weight 1, so the sum is of
order O(X/ log X); taking X = n log n gives O(n), since log(n log n) is of the same
order as log n. Second, decay: with coefficients decaying like log−2, the sum becomes
P 1/ log2 N(p), and the integral form of the prime number theorem gives O(X/ log X ·
log−2 X) = O(X/ log3 X), which is O(n) at X = n log n. □
What is preserved: the checkability of the coefficient sum comes from two conventions
— “generator count ≤log2 D” and “norms normalised by 1/N” — and not from an
asymptotic theorem. / How it is likely to be misread: that the coefficient-sum bound is
a technical constant irrelevant to the conclusion. It fixes the order of ∥H∥, and ∥H∥is
the numerator of the time bound (Lemma 3.1).
Lemma 3.1 (Adiabatic lower bound on the evolution time). [proved] Along the adiabatic
path H(s) with minimal gap ∆, the evolution time needed to reach final-state fidelity
1 −ε satisfies t ≥maxs ∥dH/ds∥/(∆2ε) (the constant factor being fixed by the path and
the initial state, in the form of [9], Theorem 3). For linear interpolation ∥dH/ds∥=
14
∥H1 −H0∥= O(∥H∥), so t = Θ(∥H∥/(∆2ε)) suffices for fidelity 1 −ε, and any shorter
evolution does not guarantee that fidelity.
Proof. Two steps. First, the citation: the gap-type adiabatic theorem of Jansen–
Ruskai–Seiler gives the error bound ε ≤C maxs ∥dH/ds∥/(∆2t).
Second, substitu-
tion:
under linear interpolation the derivative norm is ∥H1 −H0∥≤2∥H∥, hence
t ≥2C∥H∥/(∆2ε), and at the order of equality t = Θ(∥H∥/(∆2ε)). □
Remark 3.1 (A local adiabatic path pushes the exponent down to 1/2). [proved]
If a Roland–Cerf type local interpolation is used ([10]), the path is segmented so
that each segment’s derivative norm is controlled, and the required time falls to
t = O(∆−1 poly(log n)); with ∆= c0n−1/2 this is t = O(n1/2 poly(log n)), about
1.38 × 104 at n = 106 (taking poly(log n) = log n = 13.8).
This stands beside the
linear-interpolation conclusion of Theorem 3.1; the two differ by a factor n, and the
difference lies in the path choice, not in the strength of the assumptions.
What is preserved: the order of the time is “derivative norm divided by the squared
gap”, the numerator an energy scale and the denominator the square of the gap. / How
it is likely to be misread: that a non-zero gap already gives polynomial time. A gap of
n−c becomes n−2c when squared, and that is the whole source of the exponent 2c.
3.4
The collapse theorem and three gap branches
Theorem 3.1 (Ordinal collapse theorem, conditional form). [proved] The statement
rests on the conditional depth H1–H3, which is assumed throughout. Then there is an
adiabatic path and a running time T for which the satisfiability of the instance is decided
correctly with probability at least 2/3; moreover the two paths give two bounds: (i) the
linear interpolation path T = O(ε−1∥H∥/∆2) = O(n3/2/ε); (ii) the local interpolation
path T = O(∆−1 poly(log n)) = O(n1/2 poly(log n)). Both hold as conditionals, and c and
c0 in H2 allow the exponent to be written 1/2 + 2c or 1/2.
Proof.
Four steps.
First, numerator: by Proposition 3.1, ∥H∥≤n1/2.
Second,
denominator: by H2, ∆2 ≥c2
0n−1, that is n−2c in the special case c = 1/2.
Third,
substitution: linear interpolation gives T = O(n1/2 · n/ε) = O(n3/2/ε) by Lemma 3.1,
and local interpolation gives T = O(n1/2 poly(log n)) by Remark 3.1. Fourth, probability:
H3 with majority voting raises the success probability above 2/3. □
Remark 3.1.1 (Dimensional misplacement of the earlier exponent). [proved] The ear-
lier version wrote T = O(ε−1∥H∥2∆−2) ⊆O(n1+ε0).
Substituting ∥H∥= n1/2 and
∆= n−1/2 gives ∥H∥2∆−2 = n · n = n2, contradicting the O(n3/2) written in the same
paragraph; and ∥H∥2 has the dimension of an energy squared while ∆−2 has that of an
inverse energy squared, whose product is a dimensionless number, and multiplying it by
ε−1 still cannot give a time. There is only one correct writing: T = O(ε−1∥H∥/∆2)
(linear) or T = O(∆−1 poly(log n)) (local). The former gives n3/2 at ∆= n−1/2 and
the latter n1/2 poly(log n); writing the two as n1+ε0 merges “an improvement of the path
choice” with “an improvement of the gap exponent” into a single exponent.
Where the three branches come from. They are not three independent fits but one
formula substituted over “two paths × two gap regimes”: first, linear interpolation with
c = 1/2, giving n3/2; second, linear interpolation with c = 0.005 (the gap strengthened
15
to ∆= n−0.005), giving n1/2+0.01 = n0.51; third, local interpolation with c = 1/2, giv-
ing n1/2 poly(log n). One correction of wording: the third branch comes from the path
improvement (Remark 3.1), not from “a constant gap”; writing a path improvement as
a gap exponent would insert a c = 0 branch that does not exist. All three branches
share the premise ∥H∥≤n1/2 (Proposition 3.1); if it failed (for instance with m taken as
the whole group), all three would shift upwards, so the comparison is valid only where
Proposition 3.1 holds.
The dimensional check inside the proof of Theorem 3.1. The third step substitutes
“time = energy divided by energy squared”, which is an inverse energy, and multiplying
by ε−1 gives a time — dimensionally consistent. Written as ∥H∥2∆−2 the substitution
is “energy squared over energy squared = a dimensionless number”, and multiplying by
ε−1 still gives a dimensionless number, which cannot be a time: this is not a matter of
constants but a formula whose dimensions do not close (record G-2). The check is placed
inside the proof rather than in the appendix because it is the first sieve for the truth of
a formula, and a reader can perform it on the spot.
Numerical accounting of the three branches.
Take n = 106.
Linear interpolation
with ∆= n−1/2: T = n3/2 = 109. Local interpolation: T ≈n1/2 log n = 1000 × 13.8 =
1.38 × 104. With the gap strengthened to ∆= n−0.005 (c = 0.005), linear interpolation
gives T = O(n1/2+0.01) = n0.51 ≈1.15 × 103; the third branch (local, c = 1/2) is the
1.38 × 104 above, and there is no branch “constant gap”. The largest ratio among the
three is 8.7 × 105 (about five point nine orders of magnitude), which shows that a single
parameter, the gap exponent, decides whether a speed-up exists: it is the only hard
parameter of the chapter, not a technical refinement.
∆= n−1/2 (c = 1/2)
∆= n−0.005 (c = 0.005)
linear
local
n3/2
109
n0.51
1.15 × 103
n1/2 log n
1.38 × 104
no branch
−
n = 106; linear interpolation spans 1.15 × 103 to 109, local interpolation sits at 1.38 × 104
Figure 2: Two paths against two gap regimes. The exponent is that of the time bound
of Theorem 3.1, evaluated at n = 106: linear interpolation gives n3/2 at c = 1/2 and n0.51
at c = 0.005; local interpolation gives n1/2 log n at c = 1/2, and there is no local branch
at c = 0.005 because the path improvement was never claimed to interact with the gap
exponent. Reading down a column isolates the path; reading across a row isolates the
gap.
What is preserved: the truth of the speed-up depends on one thing only, whether the
gap closes at a polynomial rate. / How it is likely to be misread: that the compression
condition (H1) alone gives the speed-up. H1 guarantees size only, H2 decides; when H1
holds and H2 fails the conclusion is still super-polynomial.
Corollary 3.1.1 (Size diagnosis of the construction here). [proved] (conditional depth:
the prime choice of Theorem 1.1 and the size threshold of H1) The construction of The-
orem 1.1 takes pn as the least prime greater than 2n, with dim(φn) = O(n/ log n). At
16
κ = 1, H1 requires n ≥1.17×105, while protocol E-3 validates only n = 1, 2, 3. Hence an
unfilled size gap of about five orders of magnitude lies between the encoding construction
and Theorem 3.1.
Proof. Two steps. First, by Remark 1.1 and Table 1.1, the minimal n with n/ log n ≥
104 at κ = 1 is 116,672. Second, by the size window of protocol E-3, the end-to-end
validation covers only n = 1, 2, 3.
The difference of the two steps is the gap: n ∈
[4, 1.17 × 105) has neither end-to-end validation nor H1. □
What is preserved: the encoding construction can be joined to Theorem 3.1 only at
small scale, and the gap is written as checkable integers. / How it is likely to be misread:
that the framework fails as a whole. What fails is the link “end-to-end validation”; the
conditional conclusion of Theorem 3.1 does not change its nature because of the gap, it
merely cannot be cited as established while its premise stays unverified.
Why H2 has the weakest testability. Of the three assumptions H1 is checked by size
accounting (Table 1.1) and H3 by ground-state sampling (the readout protocol); only H2
needs an independent piece of evidence for a lower bound on the gap. Such lower bounds
have no analytic expression in most models: small scale can be diagonalised exactly (of
order n ≤20), medium scale can only be estimated numerically, for instance by density-
matrix renormalisation, and large scale has no method at all. Hence the testability of H2
decreases with scale, which is why the paper can write it only as a conditional and not
as a “verified premise” (row 14 of the ledger of Section 6.2 is exactly that depth).
3.5
Programmatic items:
gap enhancement, decay sampling,
limit registration
Conjecture 3.1 (Gap enhancement). [programmatic] For the ordinal Hamiltonian
obtained from the 3-SAT reduction, the gap satisfies ∆(n) ≥c0n−1/2 for some c0 inde-
pendent of the instance family. The intuition comes from constraint propagation on a
finite abelian group: each clause constraint compresses one direction of the class-group
coordinates, the number of compressions is of the same order as the clause count, so the
gap closes like n−1/2. The gap of the conjecture is that the step “number of compressions
of the constraint propagation” is visible only in small-scale spectral computation, and the
paper runs none (ledger P4 remains not_run).
Proposition 3.2 (A sampling scheme for the Trotter coefficient decay). [program-
matic] If the coefficients of H decay like log−2 N(p), then the first-order Trotter formula
at step δ = Θ(n−1/2) has total error at most ε with t/δ = O(n1+ε0) steps; the checkable
form of the premise is “sampling the coefficient decay rate by small-scale spectral compu-
tation”, the scheme being given in Appendix A.2.5. The gap is that sampling can verify
finitely many scales only, not a general decay rate.
Remark 3.2 (No adjudicator for the limit of dimeff). [programmatic] The quantity
dimeff = log dim(Hsol)/ log |Cl(Kn)| may be retained as a defined quantity, but the as-
sertion “it tends to a constant as n →∞” has neither an existence proof for the limit
nor an error bound; the paper does not state the assertion and only registers it (class U
of Chapter 2). The item corresponds to row 30 of the ledger of Section 6.2: anything
involving a limit stays outside the theorem system.
17
3.6
Failure criteria and citation closure
There are four failure criteria. First, H2 fails (the gap is exponentially small): the time
bound becomes exponential and Theorem 3.1 no longer gives a polynomial conclusion.
Second, H1 fails (the scale is below the bound of Table 1.1): the compression-ratio claim
fails, while the conditional conclusion of Theorem 3.1 is unchanged.
Third, H3 fails
(the overlap between the ground state and the satisfying assignments is too small): the
correctness of the decision has no guarantee and the readout protocol falls back to “energy
minimisation”.
Fourth, if the poly(log n) factor of local interpolation is written as a
constant, the bound of Remark 3.1 loses its checkability and the 1.38 × 104 at n = 106
can no longer be recomputed.
Citation closure. The chapter depends on four external endpoints: the gap-type adia-
batic theorem ([9]); the local adiabatic path ([10]); the adiabatic computation model ([8]);
and the spectral properties of Pauli operators ([11], Chapter 4). It cites no obstruction
conclusion of Chapter 5; the only connection between the two chapters is at the level of
the ledger of Chapter 6, where they stand side by side in one list and are not premises of
one another.
3.7
Evidence status of the chapter
The chapter contains 7 [proved] items (Proposition 3.1, Lemma 3.2, Lemma 3.1, Re-
mark 3.1, Theorem 3.1, Remark 3.1.1, Corollary 3.1.1), 3 [programmatic] (Conjec-
ture 3.1, Proposition 3.2, Remark 3.2) and 0 [measured]; Definition 3.1 and H1–H3 carry
no tag. The seven conditional depths are: Proposition 3.1 on the generator-count conven-
tion of H1; Lemma 3.2 on the integral form of the prime number theorem; Lemma 3.1 on
the gap-type theorem of [9]; Remark 3.1 on the local interpolation of [10]; Theorem 3.1
on H1–H3; Remark 3.1.1 on the dimensional structure of Lemma 3.1; Corollary 3.1.1 on
the prime choice of Theorem 1.1 and Table 1.1.
4
Pre-registered experimental protocol:
pipeline,
criteria and fitting discipline
This chapter is the protocol layer and answers the third question: if the framework of this
paper is to be tested, what is tested and what counts as passing. One discipline governs
the writing: assertions not executed appear only in pre-registered form, and numbers
appear only in “recomputable expressions”. The chapter reports no experimental result;
it defines the fields, the criteria and the opportunity costs of an experiment.
4.1
Processor pipeline and state preparation
The full pipeline has five segments: reduction of the instance (classical, poly(n)); classical
pre-computation of class-group elements (given by the pre-computed table); compilation
of the ordinal Hamiltonian into a circuit (the Pauli sum of Definition 3.1 compiled into
a gate sequence); adiabatic evolution (linear or local interpolation, depending on which
bound of Theorem 3.1 is used); measurement of the solution state and majority voting.
The cost of preparing the ordinal state. The preparation cost has two parts: initial-
ising |+⟩⊗n, of cost O(n), and compiling the constraints into a diagonalising circuit, of
cost O(m). The former is of the same order as the number of variables and the latter as
18
the number of clauses, so the total is O(n). This term does not enter the time bound of
Theorem 3.1 (which counts evolution time only), but it is a real cost in the pipeline; it is
listed separately so that a reader does not take “evolution time O(n3/2)” for “end-to-end
time O(n3/2)” — the end-to-end time also carries the O(n) preparation and the O(log D)
readout.
The ordinal state is prepared by the Kleene encoding protocol: each clause constraint
is compiled into a set of at most 3-local Pauli terms, and the ordinal state is the result
of applying the diagonalising circuit to the tensor product of the prepared states of the
constraints. The adiabatic evolution takes H(s) = (1−s)Hinit +sH with Hinit = −P Xk,
whose ground state |+⟩⊗n is exactly preparable. The point of this paragraph is to separate
“the initial state can be prepared” from “the final state can be measured”: the former is
an engineering condition, the latter is the content of H3.
What is preserved: every segment of the pipeline has a definite input and output type,
so a failure in any segment can be located. / How it is likely to be misread: that the
pipeline has been realised. The paper runs no segment; the six predicates of Chapter 2
are all not_run.
Interface conventions of the five segments. The reduction segment outputs a subset-
sum instance (A, b, m) of size poly(n); the pre-computation segment outputs the class-
group and prime tables of size O(pn); the compilation segment outputs a gate sequence of
depth O(n); the evolution segment outputs a histogram of final-state samples; the mea-
surement segment outputs a decision bit. All five interfaces are written as explicit data
types so that “which segment failed” can be located: if reduction and pre-computation
agree while evolution does not, the problem is noise (P3); if pre-computation and com-
pilation disagree, the problem is the encoding (P1).
4.2
Fidelity definition and noise diagnosis
Fidelity uses the standard definition: for a target pure state |ψ⟩and a measured state ρ,
F = ⟨ψ|ρ|ψ⟩, recomputed from the raw sampling histogram. The cross-entropy indicator
FXEB = Ex[log(pmeas(x)/ptheo(x))] is listed separately as an independent diagnostic of
noise, and the paper does not call it fidelity.
Remark 4.1 (Fidelity and XEB cannot replace each other). [proved] Fidelity is a state-
layer quantity and XEB a distribution-layer quantity: the former is sensitive to global
phase and local noise, the latter to sampling bias. Their inequivalence has an example:
if the measured state is an equal-weight mixture of the target state and an orthogonal
state, then F = 1/2 while XEB can be close to 0 (the distribution still concentrating on
high-probability strings). The paper therefore registers both and forbids using one in place
of the other as a pass criterion (the criterion of P3 recognises fidelity only and that of P4
recognises the slope only).
What is preserved: there is more than one noise diagnostic, and each has its own
place among the criteria. / How it is likely to be misread: that a high XEB means high
fidelity. Their sensitivities differ, and the paper does not merge them.
The paper uses no non-standard “connection-kernel error correction” protocol. Error
suppression uses Clifford random compilation, whose effectiveness is judged by compar-
ing the effective noise channels before and after compilation through quantum process
tomography, an experiment registered under P3.
19
4.3
The three protocols
Protocol E-1 (calibration). Input: a set of known satisfiable instances (generation method
and seed pre-registered, P5). Procedure: scan κ, measure the solution-state probability
Psol(κ), and fit the peak position blind. Pre-registered assertion: the peak falls inside the
95% confidence interval given by the first calibration round, and the R2 of the fit exceeds
the pre-registered threshold (P2). Pass criterion: independent rerun agrees on the peak
and the opportunity-cost line is locatable. Opportunity cost: about 103 hardware jobs
per scan.
Protocol E-2 (complexity scaling). Input: random 3-SAT instances with clause-to-
variable ratio 4.2, instance hash pre-registered (P5). Size window W = {50, 70, 100}.
Pre-registered assertion: the 95% confidence interval of the slope of log Tq = γ log n + C
contains the pre-registered value (P4); the quantum time, fidelity and frozen baseline
comparison fall inside the independent rerun interval (P3). The classical baseline uses a
frozen configuration, and the timeout threshold is recorded as a censored data point and
not as “infinity”.
Protocol E-3 (small-instance correctness).
The reference implementation of Ap-
pendix A.1 runs at the specified version on n = 1, 2, 3 instances and verifies that the
encoding preserves satisfiability (P1).
This protocol is a precondition for citing any
encoding construction: before E-3 passes, Theorem 1.1 may be used only as an existence
construction and may not be cited as a verified construction.
Table 4.1: Fields and criteria of the three protocols (corresponding to ledger P1–P6).
Protocol
Input domain
Pre-registered assertion
Pass criterion
E-1
calibration
known satisfiable instances, seed
pre-registered
peak inside the first-round 95%
interval
independent rerun agrees,
cost line locatable
E-2 scaling
random 3-SAT, ratio 4.2, window
50/70/100
slope interval holds the registered
value and the comparison lies
inside the rerun interval
frozen baseline, censoring,
double-blind readout all
present
E-3
correctness
n = 1, 2, 3 instances
encoding preserves satisfiability
end-to-end rerun agrees,
empty return asserted
The correspondence between the protocols and the assumptions of Chapter 3. E-
3 corresponds to H1: only if the encoding preserves satisfiability at n = 1, 2, 3 does
the size bound of the compression condition mean anything.
E-1 corresponds to the
checkable part of H2: the gap cannot be measured directly at small scale, so a calibration
window tests it indirectly (a stable peak is a necessary condition for a stable gap). E-2
corresponds to the exponent of Theorem 3.1: the registered value of the slope interval
must correspond to the path used (linear or local), otherwise the slope is uninterpretable.
The three protocols are not “additional experiments” but the external counterparts of
the three assumptions; this is why the protocols sit in Chapter 4 and not in an appendix.
Reading Table 4.1. The third column of all three rows is a pre-registered assertion
and not an expected result: it was written before the freeze date and therefore cannot
be changed because the outcome is unfavourable. The fourth column all contains “inde-
pendent rerun”, which excludes “ran once” from counting as evidence. Any indicator not
in the table is not a pass criterion (the division of labour between fidelity and XEB in
Remark 4.1 is an instance of this rule).
Proposition 4.2 (Coverage relation between the protocols and the ledger predicates).
[proved] The three protocols of Table 4.1 cover the ledger predicates P1–P6, but not one
20
to one: E-1 ↔P2 (peak window), E-2 ↔P3 and P4 (comparison and slope), E-3 ↔
P1 (preservation of satisfiability), while P5 (instance hash and seed) is a precondition
shared by all three and P6 (the empty-set assertion of the reference implementation) is
the failure channel of E-3. The correspondence can be checked item by item from the field
table (Appendix F).
Proof. Check one by one: the input domain of E-1 requires a pre-registered seed (P5)
and its criterion is peak agreement (P2); the input domain of E-2 requires a pre-registered
hash (P5) and its criteria are the comparison interval (P3) and the slope interval (P4); the
criterion of E-3 is preservation of satisfiability (P1) and its failure channel the empty-set
assertion (P6). Each of the six predicates is covered by at least one protocol; no predicate
is left without a protocol and no protocol without a predicate. □
The order dependence of the three protocols. E-3 must precede E-2: if the encoding
itself cannot preserve satisfiability at n = 1, 2, 3, the size scan of E-2 is meaningless (it
measures the time of a wrong encoding). E-1 must precede E-2: without a calibration
window the time readings of E-2 lack a baseline and the slope is uninterpretable. The
order is hence E-3 →E-1 →E-2, reflected in the record_id numbering of the field table
of Appendix F (E-3 owns the smallest record numbers).
4.4
Self-consistency constraints on the time formula
Proposition 4.1 (Unidentifiability of formula and data). [proved] When only one ob-
servation (n, T) is available and the fitted model is T = τ0nγ, the pair (τ0, γ) cannot be
identified jointly: for any value of γ some τ0 fits the same data exactly. Hence “formula
first, data fitted” is statistically undetectable and can only be forbidden by discipline.
Proof. One step. Given γ, take τ0 = Tn−γ and the fit is exact with zero residual; this
holds for every γ. Hence the data cannot constrain γ in return unless there are several
observations with a sufficiently wide span (degrees of freedom n −2). □
A concrete contradiction of the earlier version. The earlier manuscript wrote T(n) =
0.01 · n1.01 ms while the same table gave 18.3 ms at n = 70. Substitution: 0.01 × 701.01 =
0.730 ms, a factor 25.05 away from 18.3 ms. The contradiction is no rounding error but
a direct consequence of “formula first”: the formula gives a guess made before the fit and
the table gives an (unregistered) reading, and the two were never aligned. The discipline
of this paper is that formula and data can only rest on one side’s independent fit; hence
no τ0 and no γ are presupposed, and both are produced from the data of E-2 through
the pre-registered procedure.
What is preserved: τ0 and γ are not conclusions of the paper but quantities to be
measured; the paper gives the measurement scheme only. / How it is likely to be misread:
that the paper concludes T = 0.01 · n1.01 ms. That formula was falsified (record G-6),
and the paper no longer uses any concrete time coefficient.
Why the fitting window must be pre-registered. If the window W = {50, 70, 100}
were chosen after the data existed, it would amount to picking favourable abscissae and
the slope would be artificially lowered or raised. Pre-registration fixes that choice before
the data: the three points inside the window, the transition at ratio 4.2, and the baseline
configuration are all written before the freeze date. Proposition 4.1 shows exactly that
“choosing the window afterwards” is statistically undetectable, so it can only be forbidden
by pre-registration and not discovered by a goodness-of-fit.
21
4.5
Failure criteria and citation closure
There are three failure criteria. First, if E-3 does not pass, Theorem 1.1 cannot be cited as
a verified construction and H1 of Chapter 3 cannot be checked. Second, if the data points
inside the window of E-2 are fewer than three, the unidentifiability of Proposition 4.1 takes
effect and the slope interval is uninterpretable. Third, if the baseline configuration is not
frozen (version, timeout or single-thread configuration varying), the comparison of P3
fails and no statement of a “speed-up ratio” holds.
Citation closure. The chapter depends on three external endpoints: the generation of
random 3-SAT instances and the transition at ratio 4.2 (the experimental background of
[14]); the timing discipline of a frozen baseline (set by the paper itself, see Appendix F);
and the standard definition of quantum process tomography ([11], Chapter 8). It cites
no obstruction conclusion of Chapter 5; the landing accounting of Chapter 5 is cited only
at the layer “which problems cannot enter”.
4.6
Evidence status of the chapter
The chapter contains 3 [proved] items (Remark 4.1, Proposition 4.2, Proposition 4.1),
0 [programmatic] and 0 [measured]; protocols E-1–E-3 and Table 4.1 are registration
material, carry no tag and occupy no ledger row.
The three conditional depths are:
Remark 4.1 on the standard definitions of fidelity and XEB; Proposition 4.2 on Table 4.1
and the field table of Appendix F; Proposition 4.1 on the identifiability of a linear model.
None of the three depends on an experimental result, so their validity is independent of
the ledger status.
5
The obstruction of norm-preserving embeddings:
theorem, landings and empty domain
This chapter is the obstruction layer and answers the fifth question: which problems
cannot enter at all.
The organisation is “definition — theorem — landing — empty
domain”: two definitions first (norm-preserving embedding, computable encoding), then
an obstruction theorem (Theorem 5.1), then its landing on concrete problems (Corol-
lary 5.1.1), and finally the “how much does the theorem really exclude” written as a
checkable empty domain (Remark 5.1). One point is central: the earlier version put the
obstruction on transcendence, and this paper proves that it does not hold there and must
be moved to computability (record G-1).
5.1
Two definitions
Definition 5.1 (Norm-preserving embedding). Let P be an optimisation problem and
v(P) ∈R a numerical invariant of its optimal value or optimal configuration. Say that P
embeds norm-preservingly into the ordinal framework if there exist a field family K and
a map ψ such that the class-group norm N(ψ(v(P))) is an explicitly computable function
of v(P) over the rationals, that is, there is an algorithm A such that A(N(ψ(v))) gives
an approximation of v to any precision.
Definition 5.2 (Computable encoding). A real number v has a computable encoding if
there is a Turing machine which, on input 1k, outputs a rational approximation of v with
22
error at most 2−k in time polynomial in k.
The key difference between the two definitions lies in “precision” and “cost”: Defini-
tion 5.1 requires “to any precision” (an infinite requirement) and Definition 5.2 requires
“to any precision in polynomial time” (a finite cost). The whole content of the obstruc-
tion theorem lies in that difference: the norm is a positive integer and computing it takes
polynomial time, so if the embedding exists then v acquires a polynomial approximation
channel; if v has no such channel, no embedding exists.
What is preserved: a norm-preserving embedding requires that the infinite-precision
information of the value be recoverable by finite classical computation. / How it is likely
to be misread: that any v lying in some number field counts as norm-preserving. The
definition requires a computable correspondence between the norm and v, not “v lies in
some field”.
Boundary examples of the two definitions. For Definition 5.1: if the norm of ψ(v) can
be computed only to finite precision (for instance only a lower bound is given), then “to
any precision” fails and no norm-preserving embedding exists. For Definition 5.2: if the
cost of the approximation grows exponentially in k, then no computable encoding exists
in the polynomial sense of Definition 5.2, though one exists in the wide sense of “com-
putable”. Both definitions take the strict sense because the strength of the obstruction
theorem comes from strictness: in the wide sense almost everything is computable and
the theorem would have no content.
5.2
The obstruction theorem
Lemma 5.1 (Computability of the class-group norm). [proved] For any number field
K and any integral ideal a, N(a) can be computed in O(log |disc(K)|) bit operations and
N(a) is a positive integer. If the prime-ideal decomposition of a is known the computation
is a single product; if not, the decomposition costs O(|disc|1/4+o(1)), still a fixed function
of the parameters of K.
Proof. Two steps. First, positivity: N(a) is the product of the cardinalities of the
residue fields of a, each finite, hence a positive integer. Second, computability: from
a = Q pep one has N(a) = Q N(p)ep, each N(p) a rational prime power, and the product
costs O(log |disc|) bit operations ([2], Chapter 4). □
Theorem 5.1 (Obstruction theorem for norm-preserving embeddings). [proved] If the
optimal value v(P) of P has no computable encoding in the sense of Definition 5.2, then
P admits no norm-preserving embedding in the sense of Definition 5.1.
Proof. By contradiction. Suppose a norm-preserving embedding ψ exists. By Defini-
tion 5.1 there is an algorithm A such that A(N(ψ(v))) approximates v to any precision.
By Lemma 5.1, N(ψ(v)) is computed in polynomial bit operations. Hence v has a com-
putable encoding, the cost of the approximation being “the norm computation plus the
cost of A”, both polynomial. This contradicts the hypothesis that v has no computable
encoding, so no such ψ exists. □
The scope of the theorem. It can be put in one sentence: problems with “an encoded
input and an unencoded optimum” are excluded; problems with “an unencoded input”
lie outside the model; problems with “an encoded optimum” are not addressed by the
theorem. The three sentences cover all cases and do not overlap. The advantage of this
23
wording is that it does not depend on the easily misunderstood word “transcendental”:
a reader need only decide “is there an encoding”, not “is it a transcendental number”.
What is preserved: Theorem 5.1 is a purely algorithmic obstruction and has noth-
ing to do with whether v is transcendental. / How it is likely to be misread: that all
transcendental optima are excluded. The condition of Theorem 5.1 is “no computable
encoding”, not “transcendental”; π is transcendental and has a computable encoding, so
Theorem 5.1 does not exclude problems whose optimum is π (record G-1).
Proposition 5.1 (The boundary between exclusion at the definition layer and at the
theorem layer). [proved] For continuous optimisation problems whose input is itself a
real number, the exclusion belongs to the definition layer: the input of a Turing machine
is a finite string, and a real input must first have a computable encoding before it can
enter any algorithmic model, so such problems are not “excluded by Theorem 5.1” but
“never entered the model”. Exclusion at the theorem layer applies only to the case “input
encoded, optimum not encoded”.
Proof. Two steps. First, the input layer: the object of Definition 5.2 is input and
output; if the input has no encoding, the problem is not an object a Turing machine can
decide and there is no question of embedding. Second, the output layer: if the input is
encoded and the optimum is not, Theorem 5.1 applies. The boundary of the two steps is
the content. □
The relation between the obstruction and the positioning of the framework.
The
framework covers only discrete problems with “an encoded input and an encoded or at
least decidable optimum”; the obstruction theorem writes that boundary as a theorem
rather than a slogan. Without Theorem 5.1 the boundary could only be written as “we
do not discuss continuous problems”, which is an attitude rather than a result; with
Theorem 5.1 it becomes “if the optimum has no computable encoding, no embedding
exists”, which is a refutable proposition. All negative content of the paper appears in
this refutable form, and that is the precondition for the eight records of Section 6.4 to
stand.
What is preserved: the obstruction has two non-overlapping exclusion channels —
the definition layer (input unencoded) and the theorem layer (optimum unencoded). /
How it is likely to be misread: that the two channels are one. The former is exclusion
outside the model, the latter impossibility inside the model; writing the former as the
latter exaggerates “not defined” into “proved not to exist”.
Why the contrapositive is the only usable form here. The direct form of Theorem 5.1
requires the negative premise “no computable encoding”, while for most problems the
optimum is proved neither computable nor non-computable, so the direct form cannot
start on most problems. The contrapositive (embedding exists ⇒computable encoding)
is different: it needs only the positive fact “an embedding has been constructed” to infer
computability, which turns computability into a by-product of the construction. The two
forms are logically equivalent and differ in usability: all landing accounts of the paper
(Corollary 5.1.1) use the contrapositive, because only it can move from “constructed” to
“computable”.
5.3
Landing accounting
Corollary 5.1.1 (Two concrete landings). [proved] First, the optimal density of the
densest Euclidean packing, δ = π/
√
18 = 0.7404805: δ is transcendental (π transcen-
dental,
√
18 a non-zero algebraic number), yet δ has a computable encoding (π can be
24
computed to k digits in O(k log2 k) bit operations by a Machin-type series), so Theo-
rem 5.1 does not exclude it and its exclusion can only fall at the definition layer (the
real-data search for packing configurations). Second, the continuous-coordinate version of
Euclidean TSP: the input itself is real and it likewise belongs to exclusion at the definition
layer.
Proof. Two steps. First, transcendence: δ = π/
√
18 with π transcendental (Linde-
mann, [7]) and
√
18 a non-zero algebraic number, and a transcendental number divided
by a non-zero algebraic number is transcendental ([3], Chapter 2). Second, computabil-
ity: the k-digit computation of π = 16 arctan(1/5) −4 arctan(1/239) costs O(k log2 k)
bit operations, so δ has a computable encoding in the sense of Definition 5.2. The two
steps together: the condition of Theorem 5.1 (no computable encoding) fails, so δ is not
excluded by the theorem. □
Remark 5.1 (Narrowing of the empty domain: the theorem excludes only a small piece).
[proved] Put the scope of Theorem 5.1 in the language of sets: with A the class of
problems whose optimum carries no computable encoding and B the class whose optimum
is transcendental, the theorem excludes A while the earlier version wished to exclude
B. The difference B \ A is non-empty and large: π, e and γ (Euler’s constant, if its
computability holds) all lie in B \ A. Hence the earlier “transcendental implies excluded”
is wrong, and the correct statement is “non-computable implies excluded”.
Table 5.1: Landing accounting of the obstruction (exclusion channels for three classes of
problems).
Problem class
Number-theoretic type of
the optimum
Computable encoding
Exclusion channel
Euclidean densest packing
(Kepler density)
transcendental (π/
√
18)
yes (Machin series,
O(k log2 k))
definition layer (real
configuration search)
Euclidean TSP, continuous
coordinates
real, usually
transcendental
input unencoded
definition layer (outside the
input model)
Integer-metric TSP
integer (algebraic)
yes
not excluded (empty domain
of Remark 5.1)
Reading Table 5.1. The three rows differ only in the third column: the one with an
encoding (first row) is not excluded by the theorem, the one without an encoded input
(second row) lies outside the model, and the one with an encoding and an algebraic
optimum (third row) was never within range of the obstruction. The table turns “ob-
struction” from a slogan into three checkable landings: the exclusion of the paper occurs
only in the second row, and it is an exclusion at the definition layer, not a negation at
the theorem layer.
Proposition 5.2 (Trichotomy of the obstruction). [proved] For any optimisation prob-
lem P, its embedding judgement has only three outcomes: if v(P) has no computable
encoding, excluded (reason: Theorem 5.1); if v(P) has a computable encoding and an em-
bedding has been constructed, not excluded (reason: the construction); if the computability
of v(P) is unknown (neither an encoding nor its absence proved), registered only, with
the reason written as “missing a computability decision”.
Proof. From Theorem 5.1 take its contrapositive: if an embedding exists then v has a
computable encoding. Hence “no encoding” gives exclusion, “encoding plus constructed
25
embedding” gives non-exclusion, and the remaining case is a shortage of adjudicating
resources and not a mathematical conclusion. □
Remark 5.2 (A universal statement with no adjudicator). [programmatic] The uni-
versal proposition “every continuous optimisation problem containing a transcendental
constant falls outside NPor,p” has no decidable truth condition while “containing a tran-
scendental constant” is not qualified by computability: its truth depends on the open ques-
tion whether every transcendental constant is non-computable. The paper does not state
the proposition and registers it as a statement with no adjudicator (class U of Chapter 2),
giving instead the decidable version, the trichotomy of Proposition 5.2.
Remark 5.3 (Computable transcendental values are not excluded: a numerical compari-
son). [proved] The error of the Machin-type series π = 16 arctan(1/5)−4 arctan(1/239)
decays like 1/52n, so computing k decimal digits needs n ≈k/(2 log10 5) ≈0.715k terms
and O(k log2 k) bit operations. Taking k = 103 gives n ≈715 terms and k = 106 gives
n ≈7.15 × 105 terms. The numbers show that “transcendental” and “non-computable”
are independent properties: the transcendence of π is backed by Lindemann’s theorem and
its computability by the convergence rate above, and the two hold together without con-
tradiction. Theorem 5.1 does not exclude π-type optima precisely because its condition is
the latter and not the former.
Three ways of narrowing the empty domain. First, by the input model: problems
with real input are excluded as a whole (Proposition 5.1), the widest cut. Second, by the
type of the optimum: only the subclass “optimum without computable encoding” is kept
(Theorem 5.1), the narrowest cut. Third, by the embedding definition: only embeddings
whose norm is explicitly computable are kept (Definition 5.1), a cut that removes the
intermediate case “an embedding exists but is not computable”. The three cuts do not
contain one another; the obstruction here uses only the first two, and the third is left as
an undescribed empty domain (item (5) of Section 6.5).
5.4
Failure criteria and citation closure
There are three failure criteria. First, if “no computable encoding” is replaced by “tran-
scendental”, Theorem 5.1 fails (this is the object falsified by record G-1). Second, if the
embedding allows a non-single-valued map (one instance corresponding to several ideal
classes), the proof of Theorem 5.1 breaks at the step “ψ maps an instance to an ideal
class” (Definition 5.1 maps the optimal value v, not the instance). Third, if the cost
of the encoding of v is super-polynomial but finite (for instance exponential time to k
digits), Theorem 5.1 does not apply and a separate criterion of “cost stratification” would
be needed, which the paper does not provide.
Citation closure. The chapter depends on three external endpoints: the computabil-
ity of the class-group norm ([2], Chapter 4); the transcendence of π ([7]); and the bit
complexity of the Machin-type series (the accounting of Appendix A.3.3). It cites no
quantum conclusion of Chapter 3; the only connection between the two chapters is the
side-by-side listing in the ledger of Chapter 6.
5.5
Evidence status of the chapter
The chapter contains 7 [proved] items (Lemma 5.1, Theorem 5.1, Proposition 5.1, Corol-
lary 5.1.1, Remark 5.1, Proposition 5.2, Remark 5.3), 1 [programmatic] (Remark 5.2)
26
and 0 [measured]; Definitions 5.1 and 5.2 carry no tag. The seven conditional depths are:
Lemma 5.1 on the computation of the class-group norm; Theorem 5.1 on Lemma 5.1 and
Definition 5.2; Proposition 5.1 on the input model of the Turing machine; Corollary 5.1.1
on [7] and the Machin series; Remark 5.1 on the accounting of the set difference B \ A;
Proposition 5.2 on the contrapositive of Theorem 5.1; Remark 5.3 on the convergence
rate of the Machin series.
6
Three-grade summary, result ledger and delivery
boundary
This chapter summarises only and introduces no new assertion. The order is: summary
by grade (6.1), the 30-row ledger (6.2), upgrading criteria (6.3), eight falsification records
(6.4), five unfinished items (6.5), citation closure (6.6), delivery boundary (6.7), and
four negative propositions stating what the paper does not answer (6.8). Every number
appearing here is the result of an expression already given in the first five chapters; the
chapter adds no new expression.
6.1
Summary by grade
First grade, proved, 26 items in four functional groups. Encoding group (Lemma 1.1,
Proposition 1.1, Remark 1.1, Lemma 1.2, Theorem 1.1, Proposition 1.3, Remark 1.1.1,
Remark 1.2, Proposition 1.2): “can it be encoded, and what is lost in encoding”. Quantum
group (Proposition 3.1, Lemma 3.2, Lemma 3.1, Remark 3.1, Theorem 3.1, Remark 3.1.1,
Corollary 3.1.1): “under what conditions the speed-up holds, and of what order”. Protocol
group (Remark 4.1, Proposition 4.2, Proposition 4.1): “what is tested, and what counts as
passing”. Obstruction group (Lemma 5.1, Theorem 5.1, Proposition 5.1, Corollary 5.1.1,
Remark 5.1, Proposition 5.2, Remark 5.3): “which problems cannot enter”. The four
groups sum to 9 + 7 + 3 + 7 = 26, equal to the [proved] row count of the ledger.
Second grade, programmatic, 4 items (Conjecture 3.1, Proposition 3.2, Remark 3.2,
Remark 5.2). Their common point is that the core step is unclosed and the paper gives
only a skeleton and a testable scheme. Their gaps differ: Conjecture 3.1 lacks a spectral
computation, Proposition 3.2 a general decay rate, Remark 3.2 an existence proof for the
limit, and Remark 5.2 a truth condition.
Third grade, measured: zero in this paper. The vacancy is no omission but a direct
consequence of the ledger principle: no experiment was run, all numbers being analytic
substitutions (the pn = 211 accounting of Lemma 1.1, the 80 < 100 of Proposition 3.1, the
1.17 × 105 of Remark 1.1, the 1.38 × 104 of Remark 3.1, the 0.7404805 of Corollary 5.1.1,
the 0.730 against 18.3 of record G-6), so no item deserving the name “measurement”
arises. A reader wanting items of the measured grade finds the entrance at ledger P1–P6,
status uniformly not_run.
What the proportion means. 26 proved against 4 programmatic is about 6.5 : 1. The
ratio measures not “completeness” but “defensible area”: the 26 cover encoding, order
of magnitude, criteria, protocols and obstruction, and do not cover the central claim
“the speed-up holds on all instances”, while the 4 fall exactly on the key links of that
claim (gap, decay rate, limit, universal proposition). Reading the ratio as “five sixths of
the framework is done” is a misreading; the correct reading is “five sixths are checkable
boundary conditions and one sixth is the unclosed core”.
27
6.2
The result ledger
The table has 30 rows corresponding to 30 numbered statements: 26 [proved], 4 [pro-
grammatic], 0 [measured]. The conditional-depth column states what the non-trivial
content of the row depends on; the boundary column states under what condition it fails.
Definitions 1.1, 3.1, 5.1, 5.2 and H1–H3 carry no tag and occupy no row.
Table 6.1: Result ledger (30 numbered statements): 26 proved, 4 programmatic, 0 mea-
sured. “Depth” is the conditional depth; – marks an item with no external premise.
No.
Item
Grade
Depth
Boundary or failure channel
1
Lemma 1.1
proved
analytic class-number
formula, Minkowski bound
general fields have no equally strong
bound
2
Prop. 1.1
proved
Lemma 1.1, Bertrand
estimate
a non-linear predicate breaks the
threshold accounting
3
Remark 1.1
proved
dim φ = O(n/ log n)
κ = 0 empties the compression condition
4
Lemma 1.2
proved
Dirichlet, splitting law
splitting law fails if pn is not prime
5
Theorem 1.1
proved
Lemma 1.2, capacity
accounting
decision only, assignments not preserved
6
Prop. 1.3
proved
prime choice of Thm 1.1
log D grows exponentially at pn > 2m+1
7
Remark 1.1.1
proved
Prop. 1.1, Thm 1.1 step 3
folding factor grows with n
8
Remark 1.2
proved
folding-factor accounting
assignments unrecoverable; search needs
another mechanism
9
Prop. 1.2
proved
norm criterion, pre-computed
table
cost rises to O(hK) for a non-linear
predicate
10
Prop. 3.1
proved
generator-count convention of
H1
sum fails if m > n1/2/2
11
Lemma 3.2
proved
integral form of the prime
number theorem
sum diverges without truncation
12
Lemma 3.1
proved
gap-type theorem [9]
exponential time if the gap is
exponentially small
13
Remark 3.1
proved
local interpolation [10]
uncheckable if poly(log n) is a constant
14
Theorem 3.1
proved
H1–H3
no fidelity guarantee if H3 fails
15
Remark 3.1.1
proved
dimensional structure of Lem
3.1
adding ρ to 2c gives a wrong exponent
16
Cor. 3.1.1
proved
prime choice, Table 1.1
size gap of about five orders of
magnitude
17
Conjecture 3.1
programmatic
–
lacks small-scale spectral computation
18
Prop. 3.2
programmatic
–
sampling covers finitely many scales
19
Remark 3.2
programmatic
–
limit without adjudicator, outside the
theorems
20
Remark 4.1
proved
standard definitions of
fidelity, XEB
the two cannot replace each other
21
Prop. 4.2
proved
Table 4.1, field table of App.
F
a missing field voids the record
22
Prop. 4.1
proved
identifiability of a linear
model
interval uninterpretable below three
points
23
Lemma 5.1
proved
computation of the
class-group norm
cost rises to |disc|1/4 if the split is
unknown
24
Theorem 5.1
proved
Lemma 5.1, Def. 5.2
fails if “non-computable” is replaced by
“transcendental”
25
Prop. 5.1
proved
input model of the Turing
machine
unencoded input is exclusion outside the
model
26
Cor. 5.1.1
proved
[7], Machin series
covers two landings only
27
Remark 5.1
proved
accounting of the set
difference B \ A
the universal proposition fails
28
Prop. 5.2
proved
contrapositive of Thm 5.1
a trichotomy only, no construction
29
Remark 5.3
proved
convergence rate of the
Machin series
computability only, not an encoding
30
Remark 5.2
programmatic
–
universal statement without adjudicator
28
Reading the table. Rows 17, 18, 19 and 30 are the whole of the [programmatic]
grade, their gaps and restart conditions being written in Sections 3.5, 3.5, 3.5 and 5.3;
the failure point of row 14 is H2 or H3, and that of row 16 is the prime choice of the
construction. The ledger contains no not_run record: P1–P6 of Section 2.3 belong to
Chapter 2 and not to this chapter.
6.3
Upgrading criteria between the grades
The three grades are states, not evaluations, and every upgrade must hand over a check-
able object. (i) Programmatic to proved: an explicit construction or bound in the same
domain and of the same dimension must be given, and the construction must be checkable
by one of the algorithms of Appendix D; what each of the four programmatic items lacks
is written in rows 17, 18, 19, 30, and the four missing objects are distinct. (ii) Proved
to programmatic (downgrading): this happens only when a proof is found to depend on
an undeclared premise, and a falsification record must be registered at the same time; of
the eight records only one genuinely downgrades — G-7, the limit of dimeff demoted to
Remark 3.2; G-2 rewrites a formula and G-8 rewrites the delivery boundary, and both
change the wording and the positioning without moving the grade. (iii) The vacancy
of the measured grade: as long as P1–P6 remain not_run, no item may appear in that
grade; passing an analytic substitution off as a measurement is the most easily misread
point of all. (iv) Grades may not be mixed: one statement cannot carry two grades;
if part is proved and part still programmatic, it must be split into two rows, and the
exemplar here is Conjecture 3.1 with Proposition 3.2 (a target and a test scheme).
Three forms of the upgrading object. (i) An explicit construction checkable item by
item by the algorithms of Appendix D (for example the encoding of Theorem 1.1). (ii)
An explicit bound of the same dimension as the conclusion, derived only from endpoints
registered in the ledger (for example ∥H∥1 ≤n1/2 of Proposition 3.1). (iii) An independent
criterion recomputable by a third party without shared hardware (for example the Machin
term count of Remark 5.3). The common point of the three forms is “can be handed to
someone else to check”, which is why upgrading is defined as handing over an object.
6.4
Falsification and correction records
The records are given in the form “original idea →way it was falsified →where the asset
went”. Five belong to the first round and three to the present self-check.
G-1 Transcendental implies excluded. Original idea: if the optimum is transcendental,
no norm-preserving embedding exists. Falsified: π and e are transcendental yet
computable to k digits by a Machin-type series in O(k log2 k) bit operations (Re-
mark 5.3), so the condition “no computable encoding” fails; the same holds for
the Kepler density δ = 0.7404805. Asset: the obstruction was moved from the
transcendence layer to the computability layer (Theorem 5.1), and the exclusion
of continuous problems was made explicitly a definition-layer exclusion (Proposi-
tion 5.1).
G-2 The exponent of the total time. Original idea: T = O(ε−1∥H∥2∆−2) ⊆O(n1+ε0).
Falsified: substituting ∥H∥= n1/2 and ∆= n−1/2 gives n2, contradicting the
29
O(n3/2) of the same paragraph, and the dimension of ∥H∥2∆−2 is that of a dimen-
sionless number. Asset: rewritten as the two path bounds (Theorem 3.1(i) and
(ii)), with the “ρ cannot be added to 2c” separated as Remark 3.1.1.
G-3 Prime choice against the dimension constraint. Original idea: taking pn greater
than 2m+1 guarantees ample capacity while log |Cl| = O(n log n) still holds. Falsi-
fied: pn log pn grows exponentially in 2m, already of order 107 at m = 20, conflicting
with O(log n) (Proposition 1.3). Asset: the prime was changed to the least prime
greater than 2n, and the conflict written as Proposition 1.3 and this record.
G-4 The size price of the compression condition.
Original idea: κ · dim φ ≥104 is
a condition satisfiable “by turning a knob”. Falsified: with dim φ = O(n/ log n)
the minimal size at κ = 1 is 1.17 × 105, while protocol E-3 only reaches n = 3.
Asset: written as Table 1.1 and the size gap of Corollary 3.1.1 (about five orders
of magnitude), and used as the reason why the construction may not be cited as
verified.
G-5 The concrete numbers of the calibration window. Original idea: the pre-registered
assertion of protocol E-1 written as “the peak lies in [1384, 1394]”. Falsified: that
window came from an early unregistered scan, and P2 has no corresponding record,
so the window has no source. Asset: changed to “the 95% confidence interval of
the first calibration round”; the numbers do not enter the paper and go into the
ledger only.
G-6 Formula and tabulated value side by side. Original idea: T(n) = 0.01 · n1.01 ms can
stand beside the tabulated value. Falsified: at n = 70 the formula gives 0.730 ms
while the table gives 18.3 ms, a factor 25.05 (the numerical example of Proposi-
tion 4.1). Asset: the discipline “formula and data rest on one side’s independent fit
only” was installed, and the paper presupposes neither τ0 nor γ.
G-7 The limit of dimeff. Original idea: dimeff tends to a constant as n grows and can
serve as a “compression rate” conclusion. Falsified: there is neither an existence
proof for the limit nor an error bound, so it is a statement with no adjudicator. As-
set: demoted to programmatic (Remark 3.2), with the rule that anything involving
a limit stays outside the theorem system.
G-8 NPor,p ⊆BQP. Original idea: the conditional inclusion theorem can be written
as “this class falls into BQP”. Falsified: membership in the class presumes the
existence of an encoding, and for general NP-complete problems the existence of an
encoding is unproved, so the writing reads a conditional as unconditional. Asset: the
conclusion was rewritten as “members have a quasi-polynomial quantum algorithm
under explicit conditions” (Section 6.7) and registered as a delivery boundary.
What the eight records have in common. Six are “an intermediate object was used
before being registered”: π standing for computability, ∥H∥2 standing for energy, 2m+1
standing for size, κ standing for scale, a window standing for a calibration, a formula
standing for data. None is a mathematical difficulty; each is a line of writing that was
missing, and without that line the conclusion quietly rises to a strength it does not deserve
— a transcendental optimum read as uncomputable, an energy squared read as a time,
an exponential field read as a polynomial class, a knob read as a proof.
30
6.5
The unfinished list
The five items below are what the paper explicitly does not do, each with its reason and
no promise.
(1) A gap lower bound on general instance families. H2 of Theorem 3.1 needs ∆≥
c0n−1/2; the paper gives only a skeleton in Conjecture 3.1 and no proof. Without
it Theorem 3.1 can be cited only as a conditional.
(2) A polynomial-time solution path for the encoding construction. Theorem 1.1 gives a
decision encoding only, and Remark 1.2 states that assignments cannot be recovered.
Without it the paper constitutes no solving algorithm.
(3) A scale bridge for end-to-end validation. Protocol E-3 reaches n = 3 only, and
the size gap of Corollary 3.1.1 is about five orders of magnitude. Without it the
encoding and Theorem 3.1 cannot be joined at one scale.
(4) A general proof of the Trotter coefficient decay rate. Proposition 3.2 gives a small-
scale sampling scheme only; without it the step estimate of Appendix A.2.5 is a
conditional.
(5) Coverage of “super-polynomial but finite” encoding costs by the obstruction
theorem.
Theorem 5.1 covers only “no computable encoding”, not “cost super-
polynomial”; without it a piece of the empty domain stays undescribed (the third
failure criterion of Section 5.4).
Priority of the five. Ordered by “whether it can change the conclusion”: (1) first, since
it decides whether Chapter 3 can rise from a conditional to an unconditional statement;
(3) second, since it decides whether the encoding layer and the quantum layer can speak
at the same scale; (4) third, since it affects only a constant factor of the step count;
(2) and (5) last, since they change the positioning of the paper (decision rather than
search) and the completeness of the empty domain, not the truth of the proved items.
The principle of the ordering is “first what changes the nature of a conclusion, last what
changes only its coverage”.
Why the ledger is a chapter of its own and not an appendix. An appendix at the
end would be read as a supplementary note and skipped when the body’s conclusions are
cited. Placing the ledger as Chapter 2 and making it read-only raises “not executed” to
the same level as a theorem: a reader who sees Theorem 3.1 in Chapter 3 must go back
to Chapter 2 and confirm that the predicate corresponding to H2 is still not_run before
deciding whether the theorem can be cited as established. This arrangement is the most
unusual feature of the paper and the formal condition under which the word “final” can
be used.
The three formal conditions of “final”. First, the 30 ledger rows agree in number with
the tagged statements of the body (item (3) of Appendix H). Second, each of the eight
falsification records has the three columns “original idea →way it was falsified →where
the asset went”, and the asset is findable in the body (the last sentence of each record
above). Third, the six predicates are all not_run and the body cites none of them in the
perfect tense (item (6) of Appendix H). Only when the three hold together is the text
called final; if any fails, it descends to a working draft (last sentence of Appendix H).
31
6.6
Citation closure
The dependence of the whole text is one-way and acyclic: Chapter 1 depends on no later
chapter; Chapter 3 depends on the class-group structure and the order of dim φ from
Chapter 1 and on neither Chapter 4 nor Chapter 5; Chapter 4 depends on the encoding
of Chapter 1 and the bounds of Chapter 3, not on Chapter 5; Chapter 5 depends on
Definition 1.1 of Chapter 1 and on algebraic closure, not on Chapters 3 and 4; Chapter 6
only summarises and introduces no new assertion. Chapter 2 is the ledger, used by no
chapter as an argument and cited only as a registration site.
There are ten external endpoints:
Dirichlet’s theorem and Bertrand’s estimate
(Lemma 1.2, Proposition 1.1); the analytic estimate of cyclotomic class numbers
(Lemma 1.1); the construction of the class-group pre-computed table (Lemma 5.1,
Proposition 1.2); the gap-type adiabatic theorem (Lemma 3.1); the local adiabatic path
(Remark 3.1); the adiabatic computation model (the background of [8]); the spectral
properties of Pauli operators (Proposition 3.1); the transcendence of π (Corollary 5.1.1);
the bit complexity of the Machin series (Remark 5.3); and the definition of quantum
process tomography (Remark 4.1). All ten are named in the conditional-depth column
of the ledger, and none is presented as a result of this paper.
6.7
Delivery boundary
The checkable content of the paper is: the proof chains and failure channels of the 30
tagged statements (Section 6.2); the eight falsification records (Section 6.4); six groups
of numbers (the pn = 211 and 1129c of Lemma 1.1, the 1.17 × 105 of Remark 1.1, the
80 < 100 of Proposition 3.1, the 1.38×104 of Remark 3.1, the 0.7404805 of Corollary 5.1.1,
the 0.730 against 18.3 of Proposition 4.1); and the algorithm descriptions and complete
derivations of the eight appendices. Any assertion beyond these is outside the scope of
the paper. The paper does not claim to resolve the separation of P from NP, does not
claim that any experiment has been run, does not claim that any programmatic item
has acquired a proved component, and does not claim the universal proposition “every
continuous optimisation problem containing a transcendental constant is unencodable”.
6.8
What the paper does not answer: four negative propositions
Collecting the places that could be misread as “conclusions” into negative propositions
is the closing task. First, it does not answer whether P and NP are separated: con-
ditionals are given inside NPor,p(φ, K, κ) only, and the decision complexity outside the
class is untouched. Second, it does not answer whether the speed-up really exists: the
premise H2 of Theorem 3.1 has no analytic proof, and only its testable form is given
(Conjecture 3.1 and ledger P4), so the speed-up is a conditional order of magnitude, not
an observed fact. Third, it does not answer whether the encoding can produce a solution:
Remark 1.2 states that assignments cannot be recovered, and the encoding carries one bit
of decision information, search needing a separate readout protocol. Fourth, it does not
answer whether continuous problems can be carried by number fields: Theorem 5.1 ex-
cludes the intersection “optimum without a computable encoding”, while problems with
an unencoded input belong to exclusion at the definition layer, and the two cannot be
exchanged (Proposition 5.1).
The common point of the four is that each can be refuted by a single sentence and
therefore each can be checked: the refutations being respectively the construction of a
32
problem outside the class, a gap lower bound, a readout protocol, and an encoding of a
real input. On the day the four are supplied, the four “does not answer” become “has
answered”; before that, any citation reading the paper as “the framework is closed” reads
a conditional as an indicative.
One point of style, stated last. The paper has 30 numbered statements: 26 [proved],
4 [programmatic], 0 [measured]. The proportion does not measure completeness but
defensible area; reading 26/30 as “five sixths done” misses that the 4 fall exactly on the
key links of the central claim (gap, decay rate, limit, universal proposition). The sentence
is repeated here because it is the one most easily skipped.
7
Revision record and self-assessment
This chapter is outside the argument chain of the body: it records the landing points
of the second self-check and the standards of self-assessment.
Mathematical content
repeated from earlier chapters is not restated; each line says what was changed, why it
had to change, how it is checked afterwards, and what meaning is preserved.
7.1
Revision list
Each item has five elements: the erroneous statement, the place where it fails, the revised
statement, the failure criterion, and the meaning preserved. The patch count D is defined
as “the number of lemmas added outside this section”, and D = 0: all eleven revisions
are rewrites, narrowings or corrections of bookkeeping, and none adds a lemma. One
checkable fact: the numbered statements total 30 both before and after the revision (26
[proved] / 4 [programmatic] / 0 [measured]), and the landing points total 87 (45
rewritten paragraphs, 5 table cells, 37 added paragraphs).
R-G1 The abstract and Proposition 1.1 mixed logarithms with cardinalities. The erroneous
statement called “1129c bits far below 2100 ≈1.27 × 1030, hence the encoding must
be many-to-one”.
The failure was that 1129.2 is an upper bound on log |Cl| in
nats while 2100 is the order of the group itself, the two differing by a factor of
a hundred on the logarithmic scale; the correct comparison is n log 2 = 69.3 ≤
1129.2c, in the direction “capacity suffices”.
Revised: Proposition 1.1 renamed
“Capacity does not rule out injectivity; the obstruction lies in the criterion”, with
the abstract and Table A.1 brought into line. Failure criterion: recompute with
the 69.3 and 1129.2 of the same page and obtain the ratio 16.3 in the direction
“suffices”. Meaning preserved: many-to-one comes from class-group folding, not
from insufficient capacity — and this is what lets Chapter 3 need the capacity only.
R-G2 The “arbitrary N” of Lemma 1.2 does not hold. The erroneous statement claimed
that for every integer N ≤pn there is a prime ideal of norm exactly N, and set
q = N.
The failure: the norm of a prime ideal is the cardinality of a residue
field and can only be a rational prime (or pn), and complete splitting requires q ≡
1 (mod pn), so an arbitrary N is unreachable. Revised: the lemma is restricted to
split primes and their powers, the weights of Theorem 1.1 are split primes q1, . . . , qn,
and the encoding takes ax = Q
xi=1 qi with N(ax) the multiplicative subset-sum
value. Failure criterion: with N = 6 = 2 · 3, neither factor being 1 (mod 11), no
prime ideal of norm 6 is found. Meaning preserved: the weights of the encoding are
33
not free, they are constrained by the splitting law, and “arbitrary instance” must
be replaced by “all prime factors of the weights are split primes”.
R-G3 Clause (2) of Definition 1.1 conflicted with Theorem 1.1. The erroneous statement
wrote log |Cl(Kn)| = O(log n) while Theorem 1.1 gives O(n log n).
The failure:
O(log n) contradicts the injectivity condition n log 2 ≤log |Cl| outright, equivalent
to excluding every non-empty encoding, so the construction of Theorem 1.1 would
not lie in the class it claims. Revised: clause (2) now reads log |Cl(Kn)| ≤c n log n
(polynomial bit length), with the reason for not taking O(log n) written out. Failure
criterion: substitute n = 100 into both writings, obtaining 1129 bits against about
7 bits, and compare with the 100 bits required. Meaning preserved: the “capacity
condition” of the class constrains the bit length and not the group order, and that
single word decides whether the class is empty.
R-G4 The numbering of the ledger predicates and of Appendix D was mismatched. The
erroneous statement labelled D.2 “the criterion part of P2”, D.3 “P3” and D.4
“P4, P5”. The failure: P2 is the peak of the κ scan and P3 the comparison of
quantum time against a frozen baseline, both experimental predicates that cannot
be carried by a theoretical recomputation; D.2 recomputes Proposition 1.1 and D.3
recomputes Theorem 5.1. Revised: D.1 serves P1 and the failure channel of P6,
D.2 and D.3 are marked “no corresponding predicate”, and D.4 serves the slope
criterion of P4 with a note that P5 is carried by field F4 of Appendix F; the gap
note adds “the criteria of P2 and P3 are in Table 4.1”. Failure criterion: ask of each
algorithm “is its input a measured reading or an analytic quantity” — the inputs
of D.2 and D.3 are all analytic. Meaning preserved: a verification algorithm can
verify recomputable theoretical quantities only; hanging an experimental predicate
on a theoretical algorithm makes the ledger look as if it had criteria when it has
none.
R-G5 The κ = 100 scale of Remark 1.1 and Table 1.1. The erroneous statement gave the
minimal size at κ = 100 as “about 700”. The failure: the solution of n/ log n = 100
is n ≈648 (648/ ln 648 = 100.0), while at 700 one has n/ ln n = 106.8, exceeding by
6.8%. Revised: 648, annotated in the table as “the first integer solution”. Failure
criterion: substitute n = 648 and n = 700 back into κ · n/ log n ≥104; the for-
mer equals 104 exactly. Meaning preserved: the size table is where “compression”
becomes an integer, and the integer must be reproducible by bisection.
R-G6 Section numbers and hierarchy of Appendix A were out of order. The erroneous
statement placed A.3.1 (Lemma 3.1 with Theorem 3.1) between A.2.2 and A.2.3,
A.2.3 (the three-branch constants) between two A.3.x, and A.4.1 inside “A.3 ob-
struction layer”. The failure: section numbers did not match the hierarchy, so a
reader searching by number landed in the wrong section, and the six body refer-
ences to A.4.1 (Trotter), A.4.2 (sampling) and A.4.3 (Machin) all pointed wrong.
Revised: the quantum layer is A.2.1–A.2.7, the obstruction layer A.3.1–A.3.4, and
the numerical summary A.4, with the six body references redirected. Failure crite-
rion: count the sections node by node — seven in the quantum layer, four in the
obstruction layer, one summary — and each reference lands in its section. Meaning
preserved: an appendix is not a dustbin, its section numbers are an index, and
when the index is wrong the checkability is zero.
34
R-G7 The downgrade count of Section 6.3. The erroneous statement said three of the
eight records (G-2, G-7, G-8) trigger a “proved to programmatic” downgrade. The
failure: G-2 changes the writing of the time formula and G-8 the wording of the
delivery boundary, and neither moves the grade; only G-7 genuinely downgrades
(the limit of dimeff to programmatic Remark 3.2). Revised: “only G-7” and a note
that the other two change wording and positioning. Failure criterion: count the
[programmatic] rows of the ledger; of the four, only Remark 3.2 came down from
[proved]. Meaning preserved: a downgrade is a checkable action and must match
the row count; recording a rewrite as a downgrade inflates the grade statistics.
R-G8 Two truncation parameters in Lemma 3.2.
The erroneous statement offered
O(n log n) and O(n) in the claim while the proof first took X = poly(n) for
O(poly(n)/ log poly(n)) and then X
= n log n for O(n).
The failure:
two
truncation values inside one lemma leave the reader unable to tell which is the
conclusion, and O(poly/ log poly) is of a different order from O(n).
Revised: a
single X = n log n, the first step giving O(n), the second O(n), with truncation
error O(n/ log2 n). Failure criterion: substitute X = n log n back into X/ log X,
obtaining n/ log(n log n) ≈n/ log n, which differs from O(n) by one logarithm.
Meaning preserved: the checkability of the coefficient-sum bound depends on the
truncation point being written down; unwritten, it is uncheckable.
R-G9 The three branches and the two paths were conflated. The erroneous statement said
“c = 1/2 gives n3/2, c = 0.005 gives n0.51, c = 0 gives n1/2”. The failure: the
third branch comes from local interpolation (a path improvement) and not from
“a constant gap”; writing a path improvement as a gap exponent inserts a c = 0
branch that never existed and distorts the “six orders of magnitude” claim. Revised:
the three branches are linear with 1/2, linear with 0.005, local with 1/2, and the
ratios are 7.2 × 104, 12 and 8.7 × 105 (about five point nine orders of magnitude).
Failure criterion: substitute each branch into T = O(ε−1∥H∥/∆2); c = 0 would
give n1/2 = 103 while local interpolation gives 1.38×104, so the two differ. Meaning
preserved: path and gap are two knobs, and merging them into one exponent makes
“where the improvement came from” unanswerable.
R-G10 Two citations and two attributions. The erroneous statement said in Section 2.4
that “the point appears three times in the body and the three wordings agree”,
attributed the 0.730 against 18.3 in Section 6.1 to Proposition 4.1, and wrote the
conditional depth of Proposition 3.1 as “m ≤log2 D of H1”. The failure: the three
wordings do not agree (the third concerns the ban on backfilling, not the version
number); 0.730 against 18.3 is the numerical example of record G-6; and m ≤log2 D
comes from “G is a generator set”, not from H1. Revised: the three places are
named with a pointer to the end of Appendix D as authoritative; Section 6.1 points
to record G-6; the conditional depth points to clause (3) of Definition 1.1 and the
generator-set convention. Failure criterion: turn to each written place and find the
sentence meant; each is findable. Meaning preserved: the checkability of a citation
equals “it can be turned to”; what cannot be turned to was not cited.
R-G11 Five points of vocabulary and style. The erroneous statements were: Proposition 4.2
saying “one-to-one correspondence”; Appendix C writing “no convergent encoding”;
the title of Section 3.5 mentioning only the gap and the coefficient decay; Section 5.4
writing “ψ maps an instance to an ideal class”; and the first row of Table A.1 halting
35
at “and log2”. The failures: P5 is shared by all three protocols and P6 is only
the failure channel of E-3, so the correspondence is not one-to-one; “convergent”
and “computable” are not the same word as defined in Definition 5.2; Remark 3.2
concerns a limit and belongs to neither gap nor decay; Definition 5.1 maps the
optimal value v and not the instance; and the first row of Table A.1 was cut mid-
sentence. Revised: “coverage relation”; “computable encoding”; the title extended
with “and limit registration”; “ψ maps the optimal value v to an ideal”; and the
first row completed as 21.71 = 100/4.605. Failure criterion: compare each of the
five against the original wording of Definition 5.1, Definition 5.2 and Table 4.1; each
lands on its sentence. Meaning preserved: style is not decoration but the discipline
“one name for one object”.
7.2
Depth grades
The grades are four: L0 depends on an undeclared premise and cannot be checked; L1 the
proof closes but at least one endpoint or convention is unchecked; L2 the proof closes, the
endpoints are published, and a third party can check it against the written expressions;
L3 the proof is short, checkable on the spot, and depends on no undeclared convention.
The grade judges checkability only, not importance.
Chapter 1, 9 items: Lemma 1.1 is L2 (the analytic estimate of cyclotomic class num-
bers is an endpoint and the constant c cannot be made explicit); Proposition 1.1 is L3
(three substitutions, 69.3 and 1129.2 computable on the spot); Remark 1.1 is L3 (a bi-
section on n/ log n, 648 and 700 one substitution apart); Lemma 1.2 is L2 (Dirichlet’s
theorem an endpoint, the splitting law checkable); Theorem 1.1 is L2 (explicit construc-
tion, but the weights are restricted to split primes, see R-G2); Proposition 1.3 is L2
(exponential growth an endpoint); Remark 1.1.1 is L2 (a folding-factor accounting); Re-
mark 1.2 is L2 (three qualitative consequences, checkable one by one); Proposition 1.2 is
L2 (the cost of the norm criterion depends on the pre-computed table).
Chapter 3, 7 items: Proposition 3.1 is L3 (30 + 50 = 80 ≤100); Lemma 3.2 is L2
(the integral form of the prime number theorem an endpoint); Lemma 3.1 is L2 (the
gap-type theorem of [9] an endpoint); Remark 3.1 is L2 (the segmented interpolation
of [10] an endpoint); Theorem 3.1 is L1 (H2 unchecked, and H2 has no analytic proof);
Remark 3.1.1 is L3 (the dimensional check can be done on the spot); Corollary 3.1.1 is
L3 (the difference between 1.17 × 105 and 3 is four and a half orders of magnitude).
Chapter 4, 3 items: Remark 4.1 is L2 (the standard definitions of fidelity and XEB
are endpoints); Proposition 4.2 is L3 (six predicates named one by one, countable on the
spot); Proposition 4.1 is L2 (the identifiability of a linear model an endpoint, provable in
one line).
Chapter 5, 7 items: Lemma 5.1 is L3 (the norm is a product of residue-field cardinal-
ities, positivity and computability visible on the spot); Theorem 5.1 is L3 (two steps by
contraposition); Proposition 5.1 is L3 (the boundary of the input model is a definition-
layer fact); Corollary 5.1.1 is L3 (0.7404805 and 715 terms are computable); Remark 5.1
is L3 (the set difference B \ A is non-empty, π an example); Proposition 5.2 is L3 (the
contrapositive of Theorem 5.1); Remark 5.3 is L3 (the term count 0.715k).
Counts: 13 L3, 12 L2, 1 L1, 0 L0, totalling 26, equal to the [proved] rows of the ledger.
The single L1 is Theorem 3.1, which concentrates the conditional depth of the paper; L0
is zero because every statement depending on an undeclared premise has been moved into
[programmatic] or registered as having no adjudicator (Remark 3.2, Remark 5.2).
36
7.3
Hardness
The three load-bearing claims differ in hardness, and hardness is inverse to width of
application. First, the capacity accounting of Proposition 1.1: it uses only 69.3 = 100 log 2
and 1129.2 = 211 log 211, which anyone can recompute in a minute, but it only refutes
one erroneous obstruction and says nothing about speed-up.
Second, the trichotomy
of Proposition 5.2: it uses only the contrapositive of Theorem 5.1, its strength lying
entirely in the strict sense of “computable encoding”; in the wide sense (exponential time
allowed) the trichotomy collapses into one case.
Third, the coefficient-sum bound of
Proposition 3.1: it depends on two conventions (m ≤n1/2/2 and λ P |N| ≤n1/2/2), the
most technical of the three and also the only quantitative source on the numerator side
of Theorem 3.1.
The difference between the three is no defect but a division of labour: the hardest
conclusion is the narrowest, the widest is the softest.
Side by side in one ledger, a
reader may take “the conjunction of the three theorems” for “one unified framework”;
the revision list exists to take that conjunction apart, each revision corresponding to one
disassembled link.
One more point of hardness. The hardness of Theorem 3.1 is not decided by its proof
but by H2: the four steps are elementary, while H2 is a gap lower bound with no analytic
proof. The hardness of Theorem 3.1 is therefore borrowed — it lends its hardness to
Conjecture 3.1. An honest grading must say so on the table, otherwise L1 would be read
as L2.
7.4
Recheck by role
Recorded honestly: the four roles of the paper (pre-review, A3 engineering audit, com-
mander’s review, integration) were played by the same model within the same session.
The model has no information channel independent of itself, so the four conclusions are
not four independent pieces of evidence but four projections of one self-check.
The actual gain of the role recheck is two enforced practices: the commander’s role
is required to give the verdict before the reasons, which forces the choice to be made
first (which single item, if it held, would force withdrawal); the engineering-audit role
is required to give, item by item, “substitution — number — verdict”, which forces the
checkability of every change to be written down. Both practices are usually omitted in
single-role writing.
The risk must be written too: the blind spots of one model are shared by four roles,
and an error that is not hit will not be found by “changing role”. This section therefore
offers no statement of “passed external review”, only “which items were checked and with
which expression”. A reader wanting an independent recheck should walk through the
eight items of Appendix H rather than trust this self-assessment.
Remark
The Chinese–English translation, the assembly of the symbol table and the checking of
the bibliography of this paper were carried out with the assistance of a large language
model, which is a tool-level use; all mathematical statements, proof chains, tag counts
37
and failure channels were reviewed item by item by the author, who bears the final
responsibility. Any model-generated passage was retained only after passing a check of
the domain and dimension slots.
References
[1] Hales, Thomas C. “A Proof of the Kepler Conjecture.” Annals of Mathematics 162,
no. 3 (2005): 1065–1185.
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
38
[15] Kitaev, A. Yu. “Quantum Measurements and the Abelian Stabilizer Problem.”
arXiv:quant-ph/9511026, 1995.
[16] Aaronson, Scott. “The Complexity of Quantum States and Transformations: From
Quantum Money to Black Holes.” SIAM Review 60, no. 4 (2018): 755–786.
[17] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction A: Fractal Spectral
Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros.” Zenodo,
2026. https://doi.org/10.5281/zenodo.24817345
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
[22] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction F: An Algebraic–
Quantum Solver Framework for Order-Encodable Problem Classes — Encoding The-
orems, Transcendental Obstruction Theorems, and a Pre-Registered Experimental
Protocol.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24850826
Appendix A. Complete proofs and key derivations
This appendix writes the proofs of the chapters in a form that can be checked step by
step, and supplies the intermediate quantities compressed out of the body: the three-point
accounting of the capacity threshold, the two bounds of the prime choice, the truncation
error of the norm-weighted sum, the constant behind the adiabatic time, the Trotter
error sum, and the term count of the Machin series. It uses the symbols of the body and
introduces no new assumption.
39
Encoding layer
A.1.1 Lemma 1.1 (class-group capacity). The proof is in the body; one dimensional
check is added here. The constant c in log |Cl(Kn)| ≤c pn log pn is dimensionless and
pn log pn is measured in bits, so the right side is a bit count. At n = 100, pn = 211 and
pn log pn = 211 × 5.352 = 1129.2, so the bit bound is 1129.2c, that is 1129 bits at c = 1.
A.1.2 Proposition 1.1 (injectivity threshold). Three points. First, the 2n assign-
ments occupy n log2 2 = n bits, 100 bits at n = 100. Second, the bit bound of the class
group is 1129.2c, and the comparison gives “capacity suffices”. Third, the capacity of the
decidable subset is not 1129 bits but O(n) bits (the criterion of Proposition 1.2 recognises
a norm comparison only), so the real bottleneck of injectivity lies in the criterion and not
in the capacity. The accounting answers the question “it looks feasible yet impossible”
raised in the body.
A.1.3 Lemma 1.2 (supply of prime ideals). One count is added. For primes q ≡
1 (mod pn) there are infinitely many (Dirichlet), so there are at least n prime ideals of
norm N (complete splitting); these fall into at most hK classes, so on average each class
contains n/hK prime ideals of norm N. The count shows that the step “take a prime
ideal of norm b” does not depend on luck and needs the table only when hK is very small.
One sentence must be added: the norm can only be a product of the qi, so “a prime ideal
of arbitrary norm b” does not exist, and the weights of Theorem 1.1 must be split primes.
A.1.4 Theorem 1.1 (existence of the encoding). The constants of the five steps:
the first step takes 2n + 1 primes, 201 of them at n = 100; the second step spends
one modulus per clause on the symbol budget; the third step merges the congruences
modulo Q = 4 Q qj of bit length O(n log n); the fourth step gives N(a) of bit length
P log pi = O(n log n), about 201 × 5.35 = 1075 bits at n = 100; the fifth step needs only
hK ≥2, realised by the discriminant −20.
A.1.5 Proposition 1.3 (prime choice). Two points. First, with pn > 2m+1 the lower
bound on log2 |Cl| is of order (m+1) log2 pn; at m = 20 one has pn > 221 = 2,097,152 and
log2 pn ≈21, so log2 |Cl| already reaches 4.4 × 107. Second, after changing to the least
prime greater than 2n, pn log pn = O(n log n) and log2 |Cl| = O(n), the two differing by
one logarithmic factor. The comparison shows that “which prime is taken” decides the
order, not a constant.
A.1.6 Proposition 1.2 (cost of the criterion). One addition: in the cost O(log |disc|)
of the norm computation, with |disc| = 106 one has log2 |disc| = 19.93, so a single norm
comparison costs about 20 bit operations; the table lookup of the class coordinates costs
O(log hK), which is one group operation at hK = 2. The sum is still of constant order,
so “the decision is independent of the instance size” is checkable.
Quantum layer
A.2.1 Proposition 3.1 (coefficient-sum bound).
Accounting: m ≤n1/2/2 and
λ P |N| ≤n1/2/2 add to ∥H∥1 ≤n1/2; the spectral norm does not exceed the coeffi-
cient sum because Pauli operators have spectral radius 1 and distinct Pauli terms are
orthogonal. Numerical example: n = 104, m = 30, λ P |N| = 50, sum 80 < 100.
A.2.2 Lemma 3.2 (convergence of the sum). One addition: with coefficients de-
caying like log−2 N, the sum P 1/ log2 N over N ≤X is of order X/ log3 X (given by
40
the integral form
R X
2 dt/ log3 t of the prime number theorem); taking X = n log n gives
(n log n)/ log3(n log n) = O(n/ log2 n), so the truncation error is O(n/ log2 n), consistent
with the body.
A.2.3 Lemma 3.1 with Theorem 3.1 (time bound). Where the constants come
from:
the adiabatic theorem gives ε ≤C maxs ∥dH/ds∥/(∆2t), so with ε constant
t ≥C∥H∥/(∆2ε); under linear interpolation max ∥dH/ds∥= ∥H1 −H0∥≤2∥H∥;
H2 gives ∆2 ≥c2
0n−1. Combining, the required time is of order 2C∥H∥n/(c2
0ε), that is
O(n3/2/ε) since ∥H∥≤n1/2. Local interpolation uses the bound of [10], O(∆−1 polylog) =
O(n1/2 log n).
A.2.4 How the three-branch constants combine. The three values are not three
independent estimates but one formula T = O(ε−1∥H∥/∆2) substituted at three values of
∆: ∆= n−1/2 gives n3/2 (linear); ∆= n−1/2 with local interpolation gives n1/2 log n; ∆=
n−0.005 gives n0.51. The constant factors are 2C/c2
0, poly(log n) and 2C/c2
0 respectively,
and the paper does not merge them, since merging would need the value of c0 and c0
depends on the instance family (H2 gives existence only). Not merging keeps the three
branches individually checkable, at the price that the reader must choose the branch
matching the path used.
A.2.5 Trotter error formula. The error of the first-order Trotter formula at step δ
satisfies ∥e−iHt −Q e−iHjδ∥≤(t2/2δ) P
j<l ∥[Hj, Hl]∥; the commutator norm of the local
terms is O(|ajal|), and the sum gives P
j<l ∥[Hj, Hl]∥= O(n); taking δ = Θ(n−1/2)
makes the total error at most ε with t/δ = O(n1+ε0) steps. This is the closed part of
Proposition 3.2; the unclosed part is the premise that the coefficients decay like log−2.
A.2.6 Dependence graph of H1–H3.
H1 enters only clause (3) of Definition 1.1
and the generator-count convention of Proposition 3.1; H2 enters only the denominator
(Lemma 3.1); H3 enters only the readout and the probability amplification. None of the
three implies another: with H1 holding and H2 failing the conclusion is super-polynomial;
with H2 holding and H3 failing the decision has no fidelity; with H3 holding and H1 failing
the compression-ratio claim fails while the time bound is unchanged. The graph lands
“failed condition” on a specific step, one by one.
A.2.7 The double relation between steps and time. The Trotter bound gives “steps
× single-step error”, the single-step error being proportional to δ2, so the total error is
inverse in δ and quadratic in t; taking δ = Θ(n−1/2) keeps the total error below ε with
t/δ = O(n1+ε0) steps. There are two relations at once: δ fixes the single-step error and
the step count fixes the accumulated error; shrinking δ lowers the single-step error but
raises the step count, and only the product is the total cost. The bound here takes the
branch with the least total cost, which is why the step count is written O(n1+ε0) and not
O(n).
Obstruction layer
A.3.1 Lemma 5.1 (computability of the norm). One addition: if the prime-ideal
decomposition of a is unknown, factoring costs O(|disc|1/4+o(1)) (the order of the number-
field sieve), and at |disc| = 106 one has |disc|1/4 = 31.6, so even the decomposition is
feasible; the sentence shows that “the norm is computable” is no idealised assumption
but an algorithmic fact with an explicit price.
41
A.3.2 Theorem 5.1 (the obstruction). The proof has two steps: if an embedding
exists, Definition 5.1 gives a polynomial approximation of v by the norm, contradicting
“no computable encoding”. One logical check is added: the contrapositive is “if v has a
computable encoding, the embedding is not restricted by this theorem”, so the theorem
excludes one class only and not the other; this is what the set language of Remark 5.1
expresses.
A.3.3 Corollary 5.1.1 (two landings). Accounting: δ = π/
√
18 = 0.7404804897 (the
decimal check being 3.14159/4.24264); the Machin series 16 arctan(1/5)−4 arctan(1/239)
needs 0.715k terms for k decimal digits, 715 terms at k = 103 and 7.15 × 105 at k = 106;
hence the encoding of δ costs O(k log2 k) bit operations. The point of the accounting is
to confirm that “transcendental” and “computable” do not contradict.
A.3.4 Proposition 5.1 (boundary of the two exclusions).
One addition: the
definition layer excludes “unencoded input” and the theorem layer excludes “unencoded
optimum”; the boundary is seen from an example: if a problem takes real coordinates
as input it is not even an “instance” (an instance must be a finite string), and talk of
embedding is meaningless, whereas if a problem has an integer matrix as input and π
as optimum it enters the range of the theorem layer.
The two exclusions cannot be
exchanged.
Numerical cross-check summary
Table A.1: Numerical cross-check summary (analytic substitutions, not simulated read-
ings).
No.
Quantity
Expression and value
Check
1
embedding dimension, n = 100
100/4.605 = 21.71
against log2, rounded down
2
prime choice, n = 100
least prime above 200: 211
trial division
3
capacity bound, p = 211
211 × 5.352 = 1129.2
the bound of Lemma 1.1
4
candidate assignments, n = 100
2100 = 1.27 × 1030
direct multiplication
5
injectivity threshold
1129.2c against 69.3, ratio
16.3
capacity suffices, not insufficient
6
minimal size, κ = 1
n/ log n = 104: 1.17 × 105
bisection on monotonicity
7
minimal size, κ = 100
n/ log n = 102: 648
first integer solution (R-G5)
8
coefficient sum, n = 104
30 + 50 = 80
condition of Proposition 3.1
9
linear-interpolation time, n = 106
n3/2 = 109
Theorem 3.1(i)
10
local-interpolation time, n = 106
103 × 13.8 = 1.38 × 104
Remark 3.1
11
Kepler density
π/
√
18 = 0.7404805
direct division
12
Machin terms, k = 103
0.715k = 715
convergence rate of the series
13
time formula against table, n = 70
0.730 against 18.3, ratio
25.05
record G-6
The thirteen rows cover every numerical assertion of the paper; any number not in the
table is symbolic and makes no quantitative claim. Row 7 carries the corrected value 648
of revision R-G5, and the earlier 700 is withdrawn here rather than left in the table, since
a table with a stale row is worse than a table with a correction.
42
Appendix B. Symbols, dimensions and the three-slot
table
This appendix registers the symbols appearing in the body, with their meaning, their
dimension (time, length, dimensionless) and the place of introduction. Any symbol not
in the table is defined at its first occurrence.
Table B.1: Symbols and dimensions.
Symbol
Meaning
Dimension
Introduced in
n, m, pn
variables, clauses, cyclotomic prime
none
Introduction,
Sec. 1.1
Cl(Kn), hK, D
class group, class number, basis
dimension
none
Secs. 1.1, 3.1
φn, S(Kn), κ
encoding map, decidable subset,
compression parameter
none
Sec. 1.1
dim φ, dimeff
generator count of the image, effective
dimension
none
Secs. 1.1, 3.5
v(P), δ
optimal value, Kepler density
none
Secs. 5.1, 5.3
H, ∆, c, c0
Hamiltonian, gap, gap exponent
H, ∆energy; c, c0 none
Secs. 3.1, 3.2
coefficient sum, λ, N(p)
coefficient sum, coupling, ideal norm
λ none, N none
Sec. 3.3
T, ε, γ, τ0
total time, target error, fitted exponent,
prefactor
T time; γ, τ0 mixed
Secs. 3.4, 4.4
One note on dimensions. The quantitative assertions fall into two classes: dimen-
sionless counts (bit lengths, class numbers, degrees, time exponents) and quantities
carrying the dimension of time (T). The only bridge between the two is the formula
T = O(ε−1∥H∥/∆2) of Theorem 3.1, which converts an energy ratio into a time. Any
comparison crossing that bridge must be dimensionalised first, and the paper makes no
exception; the earlier version multiplied ∥H∥2 by ∆−2 to obtain a dimensionless number
and wrote it as a time, which is exactly the crossing (record G-2).
The three-slot table, stated in words. Each symbol above occupies one of three slots:
a count slot (integers and bit lengths), an energy slot (H, ∆, λ and the norms), and a
time slot (T, ε as a dimensionless target). No symbol occupies two slots, and the only
formula with one foot in each is the bridge above. The slots explain why the gap exponent
c cannot be added to the dimension exponent ρ: c lives in the time slot and ρ in the
count slot, and their sum has no slot at all.
Appendix C. Three-valued decision tree
Algorithm C.1 (embeddability decision tree). Input domain: a description of an optimi-
sation problem (objective, constraints, optimal value or numerical invariant). Output:
P, S or U, standing for “embeddable”, “excluded” and “undecidable”.
Step one: check the input model.
If the input contains a real number without a
computable encoding (the criterion of Section 5.1), mark “outside the input model”,
output U, and give the definition-layer exclusion as the reason.
Step two: check the encoding. If the optimum has a computable encoding (algorithm
and cost given), go to step three; if it is proved to have none, output S (reason: The-
orem 5.1); if neither is available, mark “encoding undecided” and output U, registering
which step is missing.
43
Step three: check the construction. If an explicit embedding satisfying Definition 5.1
exists, output P; if only an encoding and no embedding exists, output S, naming the
missing construction.
Step four: check the scale. If the size of the problem falls outside the lower bound of
Table 1.1, mark “compression condition fails”, output U, and give the failure of H1 as
the reason.
Four counterexamples that must be refused: (a) an exclusion premised on “tran-
scendental means unencodable” — a π-type optimum is a counterexample and must be
judged U (record G-1); (b) an encoding construction premised on “injectivity preserves
all assignments” — Proposition 1.1 is the counterexample and the verdict is S; (c) a
polynomial-time claim premised on “a gap exists” — H2 is unproved, so the verdict is
U (which is why n1.01 is confined to the conditional with c = 0.005); (d) a speed-up
statement premised on “formula first” — Proposition 4.1 is the counterexample and the
verdict is U.
Dependence: only the symbol table and finite-set operations are needed, with no
external code repository. Complexity: at most four linear scans per problem.
Appendix D. Verification algorithms
Algorithm D.1 (encoding check; serves ledger P1 and carries the failure channel of P6).
Input domain: 3-SAT instances with n ∈{1, 2, 3}, the choice of primes, and the choice
of clause moduli. Criterion: for each instance compute the norm and class coordinates
of φn(x), which must satisfy “satisfiable iff all congruences hold”. Pass condition: all
instances agree, and an empty-set return must trigger an explicit assertion. Counterex-
amples that must be refused: (a) a repeated prime value (unique factorisation fails); (b)
clause moduli ≡3 (mod 4) (the symbols flip as a whole); (c) an empty-set return at large
norm skipped silently (must be judged a failure).
Algorithm D.2 (capacity check; no corresponding predicate, a recomputation of Propo-
sitions 1.1 and 1.3). Input domain: the injectivity of a candidate encoding and the bit
length of the class-group order. Criterion: check whether 2n ≤hK and hK ≤nk can hold
at once. Pass condition: their not holding at once establishes “injectivity impossible”.
Counterexamples that must be refused: (a) using the actual value of hK while replacing
its lower bound by an upper bound on 2n; (b) reading “polynomial class-group order” as
“polynomial bit length of the class group”.
Algorithm D.3 (obstruction criterion; no corresponding predicate, a recomputation
of Theorem 5.1 and Proposition 5.2). Input domain: the optimal value (a number or
a numerical invariant) and its encoding.
Criterion: give the trichotomy by the four
steps of Algorithm C.1. Pass condition: the result agrees with the constant accounting
of Appendix A.4 (δ = 0.7404805, 715 Machin terms). Counterexamples that must be
refused: (a) judging a transcendental optimum as excluded; (b) treating “undecided” as
“nonexistent”; (c) writing “input unencoded” as a corollary of Theorem 5.1.
Algorithm D.4 (time-bound check; serves the slope criterion of P4, while the hash
pre-registration of P5 is carried by field F4 of Appendix F). Input domain: c, D, m,
λ P N. Criterion: substitute item by item into T = O(n1/2+2c) and ∥H∥1 ≤n1/2. Pass
condition: both hold together. Counterexamples that must be refused: (a) adding ρ to
2c; (b) taking D so that log2 D > n1/2 (H1 squeezed); (c) substituting c = 0 (H2 read as
“constant gap”).
44
The gap register (gap D-1, numbered apart from the falsification records G-1 to G-8
of Chapter 6). The P-class table of Section 2.3 is a registration table inside the frozen
text, and the criterion texts are carried by D.1–D.4 of this appendix; the restart condition
of the gap is “the rule book opens a new version number”, and before that the results of
D.1–D.4 are drafts only and may not be backfilled into the ledger. Two points must also
be stated: the criteria of P2 (the peak of the κ scan) and of P3 (quantum time against a
frozen baseline) are carried by the criterion columns of protocols E-1 and E-2 (Table 4.1)
and do not fall inside these four algorithms; listing D.2, D.3 and D.4 side by side with
P2, P3 and P4 is the result of reading “what is verified” and “what is registered” as one
thing.
Appendix E. Table of external endpoints
This appendix registers which step uses which external theorem and what premise it rests
on; it does not restate the content. The paper contributes nothing to these theorems, so
the table delimits a debt rather than claims a result.
Table E.1: The ten external endpoints, the reference used and the premise they rest on.
Endpoint
Ref.
Used in
Premise it rests on
Dirichlet’s theorem
[5]
Lemma 1.2
pn prime
Bertrand’s estimate
[6]
Prop. 1.1
pn < 4n
cyclotomic class-number estimate
[4]
Lemma 1.1
analytic class-number formula
class-group pre-computed table
[2]
Lemma 5.1, Prop. 1.2
class coordinates stored as integer
vectors
gap-type adiabatic theorem
[9]
Lemma 3.1
gap lower bound
local adiabatic path
[10]
Remark 3.1
piecewise controllability
Pauli spectral properties
[11]
Prop. 3.1
spectral radius 1
Lindemann’s theorem
[7]
Cor. 5.1.1
π transcendental
Machin series
App. A.3.3
Remark 5.3
convergence rate 1/52n
quantum process tomography
[11]
Remark 4.1
standard definition
Two entries deserve a note. The Machin series is not an external reference but the
accounting of Appendix A.3.3, written here because Remark 5.3 uses the convergence rate
1/52n as an external fact. Entries seven and ten share the same reference [11] for different
content (the spectral algebra and the tomography definition); sharing a reference is not
a claim of a shared source.
Appendix F. Fields and statistical conventions of the
pre-registered protocol
This appendix fixes the interface between the unexecuted part of Chapter 6 and the
ledger P1–P6. The fields are listed one by one under rule Rv1-1, and a record missing
any field is judged a failure.
The eight fields
(F1) record id and claim id: each record corresponds to one assertion number, taken
from the table of Section 2.3.
45
(F2) timestamp, backend name and job id: for locating the hardware and the queue;
without them nothing can be rechecked.
(F3) hash of the calibration snapshot: the calibration state at the moment of the run,
with “the calibration of the day” forbidden as a substitute.
(F4) instance hash and generation seed: 3-SAT instances are generated from a fixed seed,
and the hash is frozen with the rule book.
(F5) code commit number and transpilation configuration: the configuration includes
the optimisation level and the mapping strategy.
(F6) number of shots and the path of the raw count file: the raw counts may not be
stored as a summary only.
(F7) classical baseline command and log path: the baseline version, the timeout and the
single-thread configuration are all frozen.
(F8) statement of opportunity cost: the reason for choosing this baseline and this time
convention, written line by line.
Statistical conventions
Five conventions. The interval is the 95% confidence interval. The sample size is com-
puted at pre-registration for a statistical power of at least 0.8. Multiple comparisons are
controlled by the Holm procedure, and the number of comparisons must be registered
before the main analysis. Drift-type errors (temperature, magnetic field, laser power) are
registered stratified by run period, and a global mean may not hide the stratification. A
timed-out data point is recorded as censored and may not be written as infinity.
The five preconditions and what counts as done
Until the five preconditions (pre-registration, domain, raw-data format, blind analysis,
independent-reproduction interface) are complete, every physical assertion of Chapter 3
stays not_run; and since no baseline is frozen, the paper makes no comparison with any
classical algorithm.
The criterion of each precondition is not “we intend to” but “what counts as done”.
(F1) done means: the analysis plan was frozen before the data were sealed, and its hash
agrees with the record. (F2) done means: readings outside the domain are explicitly
marked and excluded, with the reason written in the record. (F3) done means: the raw
file can be recomputed by a third party with the same script, with zero error. (F4) done
means: the hash of the analysis script was registered before sealing, and the analyst never
touched the group labels. (F5) done means: a third party reproduces the same interval
without sharing the hardware. All five are decidable completions, not best efforts.
Appendix G. Verification of the references
The table has 16 entries, [1]–[16], all of them core citations already carried by this frame-
work; the paper introduces no new unverified reference.
46
Verification falls into two grades. Checked: the volume, issue and pages of [1] (Annals
of Mathematics 162(3), 1065–1185); the series number of [2] (GTM 138); the series num-
ber of [3] (Grundlehren 322); the series number of [4] (GTM 83); the arXiv number of [8]
(quant-ph/0001106); the volume, issue and article number of [9] (J. Math. Phys. 48(10),
102111); the volume, issue and article number of [10] (Phys. Rev. A 65(4), 042308);
the volume, issue and pages of [12] (SIAM Review 41(2), 303–332); the volume of [14]
(Quantum 2, 79); the arXiv number of [15] (quant-ph/9511026); the volume, issue and
pages of [16] (SIAM Review 60(4), 755–786). That is eleven entries.
Not checked item by item, status not_run, still awaiting comparison with the pub-
lisher’s page: the original volume and pages of [5]; the pages 355–380 of [6]; the series
number 11 of [7]; the edition year of [11]; the conference pages 212–219 of [13]. That is
five entries. Where a claim leans on one of the five, the citation is confined to background
and enters no proof chain: the only such place is the noise discussion of Section 4.2, where
the assertion is a definition (fidelity against XEB) rather than a quoted result.
Declaration.
The paper contains no fabricated reference.
If a later check fails to
locate an entry, the entry is deleted and the reason and the range of effect are registered
in the ledger; wherever the body cites it, the corresponding statement is downgraded to
[programmatic] at the same time. Any data source that cannot be verified is not cited
at all; the paper uses no public benchmark dataset, and all quantitative content consists
of criteria and analytic upper bounds.
Appendix H. Ledger consistency checklist
The eight items below are for external review; each can be settled by reading, without
running a program.
(1) Whether every tagged statement carries one of the three grades, and whether defi-
nitions, conventions and assumptions carry none.
(2) Whether every statement has a “meaning preserved / how it may be misread” pair,
and whether the two lines contradict each other.
(3) Whether the ledger row count equals the number of tagged statements of the body
(30 here), and whether the grade counts are 26/4/0.
(4) Whether the conditional-depth column agrees with the assumptions or endpoints
declared in the body, in particular H1–H3 of Theorem 3.1 and Definition 5.2 of
Theorem 5.1.
(5) Whether every [programmatic] item states a restart condition or a gap, and
whether any sentence uses a programmatic item as a premise (must be zero).
(6) Whether any sentence cites the ledger P1–P6 in the perfect tense (must be zero).
(7) Whether every numerical assertion traces to an analytic substitution or to the
thirteen rows of Appendix A.4, and whether any is labelled as a measurement (the
measured grade is zero here).
(8) Whether the concluding chapter contains any assertion beyond the 30 ledger rows.
The eight items all passing is the only ground on which the paper calls itself final; if any
one fails, the paper descends to a working draft.
47
Acknowledgements and tool statement
The author thanks the readers who reported the two arithmetic slips (the mixing of
logarithms with cardinalities and the 2m+1 prime choice), which became R-G1 and R-
G3. On tools: the English translation, the checking of the reference entries and several
algebraic and numerical computations were carried out by the author with the help
of a large language model tool; all mathematical statements, numerical conventions,
ledger rows and ledger statuses were recomputed item by item by the author, who bears
responsibility for them.
The participation of the tool was confined to language and
computation assistance and is neither an independent verification of any theorem nor
an external review; where the paper conflicts with the conclusion of another author, the
recomputable expression prevails.
The second self-check was carried out by the same model playing four roles (pre-review,
engineering audit, commander’s review, integration), whose division of labour and limits
are written in Section 7.4. The author bears final responsibility for all revisions: the
eleven revision lines and the 87 landing points (45 rewritten paragraphs, 5 table cells, 37
added paragraphs) can be traced item by item through Chapter 7 and Section 5.5.
48
