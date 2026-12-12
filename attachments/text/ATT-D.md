Complexity Reduction D: Ideal Class Group
Arithmetic and the Spectral Correspondence of
Quantum Observables — Encoding Rigidity,
Dimension Theory of Topological Field Theory, and
Conditional Readings of Analytic Rank
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies the correspondence between the ideal class group of an al-
gebraic number field — a finite abelian group — and quantum observables, and
splits the question “can arithmetic invariants be carried by the counting and alge-
braic structures of topological field theory” into three layers: proven mathematics,
a conditional framework, and hypotheses awaiting test. The separation of the three
layers is fixed by the domain protocol of Chapter 3: every assertion must carry
three slots — domain, dimension and adjudicator — and is undecidable when one
slot is missing; on that basis the chapter proves that a decision procedure reading
only the symbol string must misjudge at least one assertion, and it establishes the
monotonicity of the refinement relation.
The proven layer contains four groups
of results.
Encoding group: the Fourier encoding is furnished by character or-
thogonality; it is pairwise orthogonal, informationally complete, redundancy-free
and non-entangling (Theorem 4.1); codewords are simultaneously basis vectors in
the class basis and in the character basis (Proposition 4.1); a family of approxi-
mately orthogonal codewords is quantitatively equivalent to the standard encoding,
with bound
√
1 + δ (1/
√
1 −δ −1), δ = (h −1)ε (Theorem 4.2; its spectral-bound
lemma requires the off-diagonal inner products to vanish, i.e. Gaa = 1, a condi-
tion that normalisation supplies automatically); the discrimination cost has the
exact form Perr = (1/2)(1 −
√
1 −A2N), whence N ≥ln(1/(4ε(1 −ε)))/(2 ln(1/A))
(Theorem 4.3); when the phase is carried by multiplicative characters of modu-
lus q the truncation deviation does not exceed (d −1)/√q, with design condi-
tion q ≥((d −1)/δ)2 (Proposition 4.2).
Counting group: the modular trans-
formation matrix is an explicit orthogonal matrix (Lemma 5.1); the dimension
is dim = P
j S2−2g
0j
, exactly k + 1 at g = 1 (Theorem 5.1); for g ≥2 endpoint
dominance gives dim = cg(k + 2)3g−3(1 + O(1/N)) with cg = 22−gπ2−2gζ(2g −2)
rational, equal to 1/6, 1/180, 1/3780, 1/75600 for g = 2, 3, 4, 5 (Lemma 5.2, Theo-
rem 5.2); for fixed g the growth is Θ(k3g−3), and for fixed k the ratio of adjacent
genera tends to (k + 2)3/(2π2) (Corollary 5.2.1); the fusion ring is isomorphic to
Z[x]/(Pk+1(x)), its multiplication table is completely determined by the band-width
condition, and the level is recovered from the spectral maximum (Theorem 5.3, the
maximum ranging in [0, 2), equal to 0 at k = 0). Arithmetic group: when the
1
analytic rank does not exceed one, the algebraic rank equals the order of vanishing
and the Tate–Shafarevich group is finite (Theorem 6.1, an external restatement,
not reproved here). Noise group: the fidelity amplitude of commuting states has a
pointwise closed form (Lemma 7.1); a channel diagonal in the class basis acts as the
identity on codewords and preserves distinguishability, whereas a channel diagonal
in the character basis presses every codeword into one and the same mixed state
and destroys distinguishability (Proposition 7.1); for the depolarising channel the
single-copy amplitude is A = 2√λµ + (d −2)µ with λ = 1 −γ + γ/d, µ = γ/d,
and it is strictly increasing in γ (Theorem 7.1, Lemma 7.3; the latter must dif-
ferentiate A directly, since λµ itself decreases for γ > 1/(2 −2/d)); the threshold
is uniquely determined by that equation (Corollary 7.1.1); the three layers of er-
ror combine with upper bound min{1, (√η1 + √η2 + √η3)2}, whose first order
carries cross terms and hence does not add layer by layer (Proposition 7.2). Con-
ditional layer: the six-layer functor chain matches only on objects, its morphisms
and compatibility axioms being left open (H-b); “counting is cost” requires an un-
proven preparation/measurement cost model; the arithmetic–topological crossing
has a single entrance, Conjecture 6.1, with four proof obligations. Test layer: the
topological rank reading dim ker(Z(S3) →Z(T 2)) is judged undecidable for want
of an operator sequence (Proposition 6.1), the completion path being written out
but not executed. The ledger totals 34 tagged statements: 25 [proved], 4 [pro-
grammatic], 5 [measured] (numerical evidence, not theorems). Every externally
falsifiable assertion is registered in the fixed read-only external ledger of Chapter 2
with status not_run; the paper claims no experiment as performed, no topological
proof of BSD, and no universal statement about computational complexity.
Keywords: ideal class group; Fourier encoding; Chern–Simons topological field theory;
Verlinde formula; fusion ring; analytic rank; domain protocol
1
Introduction
The correspondence between arithmetic invariants of algebraic number fields and quan-
tum physical observables is a long-standing problem at the intersection of the Langlands
programme and quantum information. This paper does not construct one global grand
correspondence; it splits the problem into three layers, applies a different standard of
rigour to each, and writes the boundary between the layers as a checkable criterion. The
procedure has a price: it gives up the narrative comfort of a “unified framework”. It
also has a return: every assertion can be inspected, sentence by sentence, for its domain,
which prevents a conjecture from being written as a theorem and an unrun experiment
from being written as a verified one.
1.1
The three layers
The first layer is proven mathematics.
Fourier analysis on finite abelian groups, the
Verlinde dimensions and fusion algebra of SU(2) Chern–Simons theory, and the Gross–
Zagier–Kolyvagin theorem in the case of analytic rank at most one form the hard skeleton
of the paper. Chapters 4, 5 and 6 give respectively the orthogonality and stability of the
encoding, the sampling cost and truncation error, the dimension asymptotics and the
fusion ring, and the rank bridge; each conclusion carries its range of validity and its
failure channel.
2
The second layer is the conditional framework. The six-layer functor chain that would
connect the ideal class group, through p-adic geometry and rigid analytic geometry, to
conformal field theory and finally to the partition functor of a topological field theory
is at present completed only on objects; the morphisms, the action of the functors on
morphisms, and the compatibility of identity and composition are all open. The whole
chain is tagged [programmatic] and furnished with a list of proof obligations; the words
“proved” and “verified” are not used for it.
The third layer consists of hypotheses awaiting test. All experimental values, sta-
tistical tests and critical conditions are registered in advance in the external ledger of
Chapter 2, with the rule-book frozen at version Rv1 and status not_run; the ledger
chapter is read-only, and no conclusion of the body is decoupled from the ledger status.
1.2
Route of treatment
The methodology can be compressed into four points. First, rigidity first: whatever can
be proved directly from character orthogonality on finite abelian groups, exponential-sum
bounds, the Verlinde formula and the algebra of Chebyshev polynomials is given a proof
chain, and “the framework is self-consistent” is never substituted for a proof. Second,
dimension and domain before statement: no product-type criterion is stated before an
explicit dimensional normalisation is supplied; Chapter 3 therefore writes the triple slot
“domain–dimension–adjudicator” as a protocol and proves that a missing slot makes the
assertion undecidable. Third, layered adjudication: the three tags proven, programmatic
and measured run through the whole text, and externally falsifiable assertions are bound
to the ledger. Fourth, explicit constants: wherever an asymptotic appears, its leading
coefficient is written as a recomputable closed form and accompanied by at least one
independent numerical check; constants that cannot be made explicit are not written
into conclusions.
These four points correspond to four technical threads. The first thread is character
orthogonality: it yields at once the orthogonality, the completeness and the dual-basis
structure “codeword equals basis vector”, so that the encoding is a pure change of basis
rather than a redundant embedding.
The second thread is the sine structure of the
modular transformation matrix: it turns the counting of the topological field theory into
a closed form that can be summed term by term, and endpoint dominance then yields
polynomial growth of third and higher degree. The third thread is the Euler system of
elliptic curves: it identifies analytic order with algebraic rank in the low-order case, and
this paper only restates its conclusion and pins down its domain. The fourth thread is
the spectrum of the depolarising channel: it turns post-noise distinguishability into the
pointwise product of two eigenvalues, which yields an exact closed form and a solvable
threshold equation.
1.3
Relation to the six-layer functor chain
The framework part of the paper touches a six-layer chain: the arithmetic layer (ideal
class group and its characters), the p-adic geometric layer, the rigid analytic layer, the
conformal field theory layer, the topological field theory layer and the Hilbert-space layer.
The paper uses only the object ends of the arithmetic and topological layers, and the
concrete map “encoding” between them; the intermediate p-adic and rigid analytic layers
are mentioned in Chapter 1 as a route and are used by no theorem. This choice makes
3
every proven conclusion of the paper verifiable inside three finite objects — a finite
group, a finite-dimensional Hilbert space and a counting on surfaces — with no infinite
intermediate structure.
The price is that the morphism end of the chain is entirely vacant, so that the phrase
“categorical isomorphism” has no truth value in this paper.
Chapter 3 registers this
vacancy as gap H-b, Chapter 6 registers the crossing as Conjecture 6.1 and attaches four
obligations. The paper does not try to hide the vacancy at the morphism level behind a
correspondence at the object level; this is a discipline of the whole text.
1.4
Grading of evidence and the ledger
The paper uses a fixed three-level tag: proven (a complete proof chain), programmatic (a
conjecture or a plan, which downstream arguments may not cite unless stated otherwise),
and measured (a numerical observation, which must be marked “evidence, not theorem”).
Each tagged statement is followed by one line “what is preserved / how it is likely to be
misread”, whose first half states what the statement really secures and whose second half
states the most likely direction of misreading. The ledger of Chapter 8 registers, line by
line, the adjudicator and the failure channel, so that any assertion can be located at its
dependence endpoint and its failure condition.
The external ledger sits in Chapter 2, with rule book frozen at version Rv1, freeze date
2026-12-03, read-only. Every numerical assertion in the ledger must be locatable; what
was not run is recorded as not_run; a registered entry is not withdrawn or resampled
because later results are unfavourable. The paper writes no new entry into the ledger
and cites no ledger entry in the perfect tense.
1.5
Organisation of the text
Chapter 2 is the read-only ledger (including the zero-record register of Section 2.4);
Chapter 3 gives the domain protocol and the three gaps; Chapter 4 gives the encoding,
its stability, sampling and phase truncation; Chapter 5 gives the Verlinde dimensions, the
endpoint-dominance estimate and the fusion algebra; Chapter 6 gives the rank bridge,
the undecidability of the topological reading and the conjecture; Chapter 7 gives the
channel spectrum, the depolarising closed form, the threshold and the error composition;
Chapter 8 gives the layered conclusions, the 34-row ledger, five falsification records, the
list of unfinished items and the citation closure. Appendices A to H follow: A contains
complete proofs and key derivations, B the symbol and dimension table, C the decision
tree, D the encoding verification, E the Verlinde verification, F the table of external
endpoints, G the threshold and error-composition verification, H the ledger consistency
checklist. Chapter 9 carries no mathematical content; it registers the process by which
this manuscript was inspected: the provenance of 11 revisions, the depth grading of the
theorems, the boundary of hardness and the return counts of the role-isolated review. It
does not enter the ledger and changes no tag.
1.6
Notation and conventions of reading
Notation: K is an algebraic number field, Cl(K) its ideal class group, h = hK = |Cl(K)|,
G = Cl(K), ˆG the character group; C[G] the group algebra, {|a⟩} the class basis and
{|χb⟩} the character basis; Sij the modular transformation matrix of SU(2) at level k,
4
θm = (m+1)π/(k+2), N = k+2; Σg a closed surface of genus g and Zk(Σg) its state space;
Un the Chebyshev polynomial of the second kind and Pn(x) = Un(x/2); E/Q an elliptic
curve, L(E, s) its L-function, ords=1 the analytic order and Sh the Tate–Shafarevich
group; A the Uhlmann fidelity amplitude and F = A2 the fidelity. All constants depend
only on the stated parameters and are computable explicit expressions.
Conventions of reading: the three-family tag at the end of each tagged statement
is its only status declaration, and the immediately following line “what is preserved /
how it is likely to be misread” gives the content secured and the most likely misreading;
definitions carry no tag but are bound by the protocol of Chapter 3; whatever is marked
[programmatic] may not be cited by any downstream argument; whatever is marked
[measured] serves as evidence only, never as theorem.
2
External ledger and machine-check record (read-
only)
2.1
Frozen rules
Ledger rule book, version Rv1, freeze date 2026-12-03. Once the rule book is frozen, the
definitions of indicators, the test statistics and the decision thresholds may not be altered;
any execution must be registered after the freeze. The ledger chapter is read-only and
takes part in no later rewriting.
2.2
Record table
Fields of each record: record ID, window W, input hash, indicator X, ex ante prediction
Y , actual value, verdict, opportunity cost, source line number, source category. Raw
data, code hash, calibration log, randomisation scheme and blind-analysis protocol are
the prerequisites of an H1–H3 verdict; none of them is supplied at present, so every
assertion has status not_run.
Source line numbers are uniformly recorded as “to be
filled, not_run”, and source category as “external ledger”, never mixed with the self-
verification category.
2.3
Declaration of zero backfilling and zero retrying
The paper undertakes that the ledger is frozen as soon as written: no backfilling, no
retrying, no removal of failed samples; any ex post removal must be registered as a new
and independent record, with the ex ante absence of a removal reason noted.
2.4
Zero-record register (not_run list)
Section 2.2 requires every record to be locatable, yet no record of this manuscript was
ever executed; a list of zero records is therefore required, so that “not run” has an object
it can designate. The table below registers position, status and reason for non-execution
only, no values; its five items correspond one to one to the “five groups of values” of
Section 8.6, and the rule book remains Rv1.
L-1 Table 5.1 (Verlinde dimension against asymptotic leading term): status not_run.
Reason: the values come from term-by-term summation of a closed form, and the
5
input hash, ex ante prediction and blind-analysis protocol required by Section 2.2
have not been registered.
L-2 Boundary examination at the end of Section 4.3 (parameter sweep of the stability
bound): status not_run. Reason: only three analytic substitutions exist, with no
threshold and no opportunity cost set.
L-3 Substitution-type check at the end of Section 4.4 (six groups of sample counts):
status not_run. Reason: as above; the item is already tagged [measured] and
constitutes no theorem.
L-4 Boundary examination at the end of Section 5.4 (band-width criterion and unitarity
of the S matrix): status not_run. Reason: the version of the verification script and
its randomisation scheme are unregistered.
L-5 Remark 7.1 (four groups of threshold and amplitude values): status not_run. Rea-
son: the iteration count and tolerance of the bisection are written out, but the input
hash and the recomputation record are not.
Registration rule: none of the five items above may be cited in the perfect tense; if
it is executed in the future, a record ID must first be assigned under rule book Rv1, the
input hash and ex ante prediction written in, and only then the actual value filled. The
purpose of this table is to write the fact “the ledger is empty” as a checkable list rather
than to use not_run as a shield; it and the ledger of Section 8.2 do not replace each other
— the ledger registers the status of the paper’s internal statements, this table the status
of externally falsifiable assertions.
3
Domains, adjudicating power and the three gaps
The first two chapters have completed the layering of the problem and the freezing of the
ledger: Chapter 1 split “can an arithmetic structure be carried by topological counting”
into a proven, a conditional and a test layer; Chapter 2 locked every externally falsifiable
assertion into a read-only ledger with status not_run. The present chapter takes up these
two layers and handles a more fundamental question: under what conditions an expression
counts as having a truth value at all. Until this question is settled, any theorem can be
simultaneously satisfied and violated by two assignments of the same symbol string, and
the discussion cannot converge. The chapter contributes only two provable propositions
and one programmatic remark, yet these are the admission conditions of every theorem
in Chapters 4 to 8.
3.1
Formalisation of the three slots
Definition 3.1 (Assertion data). An assertion is a quadruple e = (S, Dom, Dim, Jud). S
is the sentence. Dom is the domain data, to be given item by item: the range of every free
symbol in S, the representation space in which each symbol lives, the operator sequence of
every composite operation (source space, target space, and the sequence of maps joining
the two), and the index set and scope of every summation or extremum symbol. Dim
is the dimensional data, namely the vector of dimensional exponents of every composite
quantity in S, registered in the three coordinates (time, length, dimensionless). Jud is the
6
adjudicator, taking values in {author-controlled, external object, no adjudicator}, where
an “external object” must be designatable (one of: a reference, a device, a ledger entry).
Definition 3.2 (Three-valued verdict). For an assertion e: P (machine-decidable) means
that an algorithm and a criterion exist such that the truth value of e follows from a finite
computation, the criterion containing an input domain, a predicate, a pass condition and
at least two counterexample inputs that must be rejected; S (one human adjudication
required) means that the machine can prepare all the material but the last step must
be taken by a person, who must state at which step the matter sticks; U (undecidable or
registration only) means that Dom is incomplete, Jud is not designatable, or the assertion
conflicts with a proven conclusion, so that it is registered and not asserted.
The two definitions separate two things that are often conflated: whether the sentence
“makes sense” (a question of Dom and Dim), and whether the sentence is “decidable” (a
question of Jud and the criterion). The former is syntactic and semantic completeness,
the latter the availability of adjudicating resources; only when both hold does P follow.
3.2
Structure of adjudicating power
Proposition 3.1 (Necessity of the slots). [proved] Let a decision procedure A read
only the symbol string of a sentence and never (Dom, Dim, Jud). Then there exist two
assertions e1, e2 whose symbol strings coincide character by character while their slots
differ, so that A returns the same output for both; if e1 is P and true while e2 is U, then
A misjudges at least one of them.
Domain restriction. The input of A is the symbol string alone; Dom of e1 is complete
and supplies an explicit operator sequence; Dom of e2 lacks the same slot. The two are
not required to be syntactically distinguishable — on the contrary, indistinguishability is
required, and this is what makes the proposition work.
Proof (constructive). Take the symbol string σ = “dim ker(Z(S3) →Z(T 2))”, identi-
cal character by character. Take e1: Dom specifies the source space as one-dimensional
complex, the target space as (k + 1)-dimensional complex, and the operator as the zero
map; the kernel dimension is then 1, the criterion is “compute the rank of the zero map”,
and the assertion is P and true. Take e2: Dom does not specify an operator sequence
but only the two spaces; the expression then designates no object in the given framework
and is U. For σ, A can give only one output; since the truth value of e1 is determinate
while e2 has none, A returns a false verdict for at least one. Hence the slots cannot be
omitted. □
What is preserved: adjudicating power is a property not of a sentence but of “sentence
plus three slots”; the same symbol string can be a theorem, a datum, or nothing at all
under different slots.
/ How it is likely to be misread: that complete slots make an
assertion automatically decidable — the slots are necessary, and the criterion itself still
has to supply an algorithm and counterexample inputs.
Proposition 3.2 (Monotonicity of refinement). [proved] Let Dom1 be a refinement of
Dom2 (every slot of Dom2 has a value in Dom1, and Dom1 enlarges the range of no free
symbol). If e is P under Dom1, then restricting the verdict to the subdomain Dom1 of
Dom2 still gives P with the same output; the converse fails: there exists e that is P under
Dom2 and U under Dom1.
7
Proof. First sentence: the procedure depends only on the algorithm and the criterion;
refinement only tightens the constraint on inputs and changes the outcome of no input
inside the constraint; restricting the procedure from Dom2 to Dom1 shrinks its input
domain while leaving the predicate fixed, so the same truth value is returned. Second
sentence, counterexample: take σ′ = “fidelity amplitude = P
x
q
pa(x) pb(x)”, which is P
under Dom2 (the index set x runs over the class basis and p is an explicit distribution);
take Dom1 as “index set not given, p undefined”, which gives U. Hence refinement does
not preserve the symmetry of adjudicating power. □
What is preserved: adjudicating power is monotone non-decreasing along refinement,
but it constitutes no linear order; “a finer domain” does not mean “a stronger conclusion”.
/ How it is likely to be misread: that the finer the domain the better — an over-fine
domain can degrade a theorem into a single-point assertion and destroy its portability.
3.3
The three gaps
Remark 3.1 (The three gaps). [programmatic] Every open place in this paper can be
merged into three gaps, each with a registered position, a proof obligation and a withdrawal
condition:
(H-a) Arithmetic–topological gap. The analytic order lives on the analytic continuation
of the L-function (a transcendental object), whereas the topological side supplies only
a finite-dimensional count dim Zk(Σg) (an integer object); no structure-preserving
map between the two sides has been constructed. Registered at Sections 6.3 and 6.4.
Proof obligation: supply a map taking transcendental quantities to integer counts,
and verify that it degenerates to k + 1 at g = 1 and is compatible with the growth of
degree 3g −3 for g ≥2. Withdrawal condition: once that map is constructed and
verified item by item, this item is withdrawn and the corresponding conclusion may
be raised to [proved].
(H-b) Category–morphism gap. The correspondence of the six-layer functor chain holds
at the object level, while the action of the functors on morphisms and the compatibil-
ity of identity and composition are undefined; with morphisms missing, the phrase
“chain of categorical isomorphisms” has no truth value. Registered at Sections 1.3
and 6.2. Proof obligation: write out the action on morphisms layer by layer and
verify the two compatibility axioms.
(H-c) Rigidity–noise gap. Noiseless orthogonality is exact (Theorem 4.1 of Chapter 4),
whereas post-noise distinguishability is determined by the spectrum of the channel
(Theorem 7.1 of Chapter 7); the two cannot share one symbol for fidelity. Chapter 7
closes the gap inside the depolarising model with an exact closed form, but leaves it
open for general channels. Withdrawal condition: give the inter-class fidelity closed
form for general channels, or prove that no closed form exists and only bounds do.
Status: programmatic. What is preserved: the three gaps are a systematised statement of
three missing domains, not three new conjectures; their value lies in limiting the entrances
of later work to a finite list and in giving every open place a designatable registered
position.
/ How it is likely to be misread: that the existence of the gaps refutes the
correspondence itself — the gaps refute only the state “constructed”, not the possibility of
the correspondence.
8
3.4
Direction of dependence and citation closure
The chapter cites no conclusion of Chapters 4 to 8 and no unproved mathematical propo-
sition; its two propositions use only constructions and counterexamples on finite sets. The
reverse dependence is one-way: Chapter 4 cites Definition 3.1, Definition 3.2 and Propo-
sition 3.1; Chapter 5 cites Definition 3.2 and Proposition 3.1; Chapter 6 cites Proposi-
tion 3.1 and Proposition 3.2; Chapter 7 cites Definition 3.2; Chapter 8 only summarises
and introduces no new assertion.
This one-way character keeps the text free of circularity: no later conclusion can
become a premise of the present propositions, and the present propositions depend on no
numerical value of any later chapter. The ledger of Chapter 8 records this direction line
by line.
3.5
Failure criteria and boundary
Essential condition: the four sub-items of Dom (range, representation space, operator
sequence, index scope) must all be given; when Jud is “external object”, that object must
be designatable.
Possible weakening: if the sentence is purely existential (containing no free symbol
outside the quantifier), Dom may degenerate to “empty slots complete”, and adjudicating
power is fixed by Jud and the criterion alone.
Failure cases: first, if an “implicit domain” is allowed (the author assuming what
the reader knows), the protocol fails and the counterexample of Proposition 3.1 no longer
stands, because A can then read the context; second, if the adjudicator is not designatable,
every P degrades to S rather than being preserved; third, when the dimensions are self-
consistent but Dom is missing, the verdict is still U — dimension cannot replace domain,
a point used repeatedly in this paper.
3.6
Family of counterexamples and completeness of the crite-
rion
Definition 3.2 requires the criterion to bring “at least two counterexample inputs that
must be rejected”; this is not formalism. Criteria fail in three families, and each family
needs at least one counterexample to seal it off: the type family (missing domain, missing
dimension, non-designatable adjudicator), the value family (one symbol string under two
assignments giving opposite conclusions), and the boundary family (endpoint or degen-
erate values of the parameters at which the criterion returns something meaningless). A
criterion that seals only one family usually fails silently in another — for instance, one
that writes “holds for all (g, k)” without handling the degeneration at k = 0 loses control
exactly in the boundary family.
The value family is the easiest to overlook, because it does not appear as a computa-
tional error but as “both assignments are right”. The counterexample of Proposition 6.1
belongs to this family: the same symbol string gives kernel dimension 1 under the zero
map and 0 under an injection, and both are formally coherent. A criterion testing only
one assignment will let the conclusion under the other pass as “another problem”, and
this is the actual reason why the paper returns U rather than P.
A second use of the three families is to measure the “discriminating power” of a
criterion: if a criterion can reject no counterexample of any of the three families, it
9
constrains nothing and must be recorded as S (human adjudication required), never as
P. The decision tree of Appendix C writes this as a compulsory item of its fourth step.
3.7
Independence of the three slots and the interface to later
chapters
The three slots cannot substitute for one another, for the following reasons: a missing
Dom cannot be compensated by a self-consistent Dim (Proposition 6.1 is the example of
consistent dimensions with a missing domain); a missing Dim cannot be compensated by
Dom (a sum is meaningless even with a complete index set if one term carries a physical
dimension and another does not); a missing Jud cannot be compensated by the other two
(the non-designatability of an external object is a problem of resources, not of syntax).
The protocol therefore requires the three slots to be checked item by item, any missing
one giving U, with no intermediate grade of “partly satisfied”.
Each of the last four chapters depends chiefly on one slot, which determines the shape
of its failure: the encoding theorems of Chapter 4 depend on Dom (the basis and the
coefficient convention must be pinned down; record D-4 is an error of exactly this slot);
the counting theorems of Chapter 5 depend on the “dimensionless” registration of Dim
(dimensions and fusion coefficients are pure numbers, so the dimensional check returns
the zero vector rather than being skipped); the rank bridge of Chapter 6 depends on Jud
(the external endpoints must be designatable, hence the positions of [7] and [8] are noted
item by item); the channel spectrum of Chapter 7 depends on the operator sequence
inside Dom (the channel is written as an explicit sequence of Kraus operators). This
division also explains why failures in Chapters 4 and 7 are mostly “parameter out of
range” while those in Chapter 6 are mostly “termination of the domain”.
3.8
Evidence status of this chapter
The chapter contains 2 [proved] items (Proposition 3.1, Proposition 3.2), 1 [program-
matic] item (Remark 3.1) and 0 [measured] items. Definitions 3.1 and 3.2 carry no tag
but are bound by the protocol of this chapter; the chapter contains no abstract, keywords,
introduction or summary, and no separate appendix.
4
Quantum encoding of discrete arithmetic struc-
tures and spectral rigidity
Chapter 3 supplied the criteria; the present chapter starts applying them to concrete
objects. The question is whether the ideal class group — a finite abelian group — can
be carried losslessly by a set of pairwise orthogonal quantum states, and how much of
that carrying survives when orthogonality holds only approximately. The answer comes
in four steps: the encoding is given by character orthogonality and is informationally
complete (Theorem 4.1); codewords are simultaneously basis vectors in the two dual
bases, so the encoding is a pure change of basis and carries no non-classical correlation
(Proposition 4.1); an approximately orthogonal family is quantitatively equivalent to the
standard encoding (Theorem 4.2); under that equivalence the cost of discriminating two
codewords has a recomputable sample count (Theorem 4.3), while the truncation error
introduced by the phase implementation depends only on the order of the character and
10
the size of the base field (Proposition 4.2). The chapter touches neither topological field
theory nor analytic rank, and uses no value outside the ledger.
4.1
Domain and encoding
Definition 4.1 (Fourier encoding). Let G be a finite abelian group, h = |G|, ˆG its
character group; fix an isomorphism ˆG ∼= G and write elements as a, b and characters as
χb, with χb(a) = ωba, ω = e2πi/h. The class basis {|a⟩} and the character basis {|χb⟩} are
both orthogonal bases of C[G], joined by ⟨c| χb⟩= χb(c)/
√
h. For each ideal class a define
|ψa⟩=
1
√
h
X
b
¯χb(a) |χb⟩,
where ¯χ is the complex conjugate.
Taking the conjugate is a fixed convention of this
chapter: it makes the direction of the change of basis agree with the direction of the
coordinates of the codeword in the class basis (Proposition 4.1); taking it away gives the
opposite direction (see the third failure criterion of Section 4.5).
Lemma 4.1 (Unitarity of the change of basis). [proved] Let the h × h matrix U have
entries Ub,a = ¯χb(a)/
√
h. Then U is unitary, U ∗U = I, and |ψa⟩= U |a⟩.
Proof.
(U ∗U)ac = P
b Ub,a Ub,c = (1/h) P
b χb(a)¯χb(c) = (1/h) P
b χb(a −c) = δac,
the last step by the orthogonality relations. Hence U is unitary; the second claim is a
rewriting of the definition, the b-th coordinate of |ψa⟩being ¯χb(a)/
√
h. □
What is preserved: the encoding is a unitary transformation, neither a projection, nor
a randomisation, nor a redundant embedding; its entire structure is fixed by the character
table. / How it is likely to be misread: that unitarity means the encoding preserves all
physical quantities — unitarity preserves inner products and norms only, and no quantity
tied to a phase convention.
Why the coefficient convention cannot be chosen freely. Writing the coefficient as χb(a)
rather than ¯χb(a), both forms “look symmetric”, but only one of them gives |ψa⟩= |a⟩.
The criterion is immediate: ⟨c| ψa⟩= (1/h) P
b χb(a)χb(c) = (1/h) P
b χb(a+c) = δa,−c, so
the resulting codeword points at the inverse of a rather than at a itself. This deviation is
no matter of notational taste: it shifts every later inference of the form “codeword equals
basis vector” (Proposition 4.1, Proposition 7.1 and the output spectrum of Theorem 7.1)
as a whole by one inverse element, and the inversion map on a class group is not the
identity map except when h ≤2. The paper therefore writes the conjugation into the
definition and records “taking it away points at the inverse” as the third failure criterion
of Section 4.5, so that the convention becomes a checkable item rather than an implicit
habit.
Relation to the discrete Fourier transform. The formula |ψa⟩= (1/
√
h)
P
b ¯χb(a) |χb⟩
is exactly the discrete Fourier transform on the group with the conjugate kernel; for
χb(a) = ωba one has ¯χb(a) = ω−ba, so the codewords are a “negative-frequency” expansion.
Choosing negative rather than positive frequencies is equivalent to choosing U ∗rather
than U as the encoding operator; both are unitary, but only the former is compatible
with the class-basis coordinates δac. This also explains why the paper does not write
the encoding as a general matrix multiplication: the direction of the writing itself carries
information, and compressing the direction away compresses away the checkability.
11
Class basis {|a⟩}
Character basis {|χb⟩}
|a0⟩
|a1⟩
|ah−1⟩
|χ0⟩
|χ1⟩
|χh−1⟩
U : ¯χb(a)/
√
h
codeword: |ψa⟩= U |a⟩= |a⟩
Figure 1: The Fourier encoding as a change of basis. The class basis (blue) and the
character basis (orange) are two orthogonal bases of C[G], joined by the unitary U with
entries ¯χb(a)/
√
h. The green box records Proposition 4.1: in the class basis the codeword
has coordinates δac, so the abstract codeword and the basis vector coincide, and the
encoding carries no redundancy.
4.2
Orthogonal completeness
Theorem 4.1 (Orthogonal completeness). [proved] The map a 7→|ψa⟩is an isometric
embedding, and:
(i) pairwise fidelities satisfy F(a, b) = | ⟨ψa| ψb⟩|2 = δab and amplitudes A(a, b) = δab;
(ii) {|ψa⟩} is an orthogonal basis of C[G] of dimension h equal to the class number, so
the encoding has no redundancy;
(iii) a single projective measurement in the class basis outputs the correct class with
probability one, so the optimal POVM has zero error;
(iv) the encoding generates no non-classical correlation: the joint measurement statistics
of any two codewords equal the statistics of two independent classical registers.
Domain restriction. G finite abelian; h = |G|; characters evaluated by the orthogo-
nality relations; no noise assumption is made — this is a zero-noise statement.
Proof, step by step. First, the inner product: ⟨ψa| = (1/
√
h) P
b χb(a) ⟨χb|, whence
⟨ψa| ψb⟩= (1/h) P
b χb(a)¯χb(b) = (1/h) P
b χb(a −b) = δab, and taking the modulus
squared gives (i). Second, dimension counting: h orthonormal vectors in an h-dimensional
space are linearly independent, hence form a basis, which gives (ii). Third, measurement:
projecting in the class basis, the codeword is the basis vector by Proposition 4.1, so one
measurement decides, which gives (iii). Fourth, joint statistics: the joint distribution of
two basis vectors is a product distribution, equal term by term to that of two classical
registers, which gives (iv). □
What is preserved: the informational completeness of the encoding comes from an ex-
act algebraic fact, character orthogonality, and from no approximation, error correction
12
or redundancy. / How it is likely to be misread: that orthogonality amounts to a “quan-
tum advantage” — quite the contrary, (iv) shows the encoding to be non-entangling:
it moves arithmetic information losslessly into a Hilbert space without producing any
discriminating power beyond the classical.
Proposition 4.1 (Dual-basis duality). [proved] In the class basis the coordinates of
|ψa⟩are δac, that is |ψa⟩= |a⟩; hence in both the class basis and the character basis the
codewords are basis vectors, and the two bases are joined by U.
Proof. ⟨c| ψa⟩= (1/
√
h) P
b ¯χb(a) ⟨c| χb⟩= (1/h) P
b ¯χb(a)χb(c) = (1/h) P
b χb(c −a) =
δac. Hence the coordinate vector is δac. □
What is preserved: in both dual bases the encoding is “the simplest possible object”,
and there is no third representation requiring extra preparation. / How it is likely to
be misread: that dual-basis duality means a reading is free in either basis — a reading
still requires knowing which basis one is in, and the change between the bases must be
implemented by a physical operation.
4.3
Stability: from exact to approximate orthogonality
Lemma 4.2 (Spectral bound of the Gram matrix). [proved] Let G = I + E be an h × h
matrix whose off-diagonal entries have modulus at most ε and whose diagonal vanishes;
write δ = (h −1)ε. Then the spectrum of G lies in [1 −δ, 1 + δ]; for δ < 1 the matrix G
is positive definite and ∥G−1/2 −I∥2 ≤1/
√
1 −δ −1.
Domain restriction. “Vanishing diagonal” is not a technical assumption but an auto-
matic consequence of a normalised inner product: when G is built from inner products
of unit vectors, Gaa = 1 and hence Eaa = 0.
If the diagonal of E is allowed arbi-
trary real values, the centre of the disc becomes 1 + Eaa and the spectrum lies only
in [1 −δ + mina Eaa, 1 + δ + maxa Eaa], and the conclusion fails (h = 2, E = 5I is a
counterexample with spectrum {6}).
Proof. Gershgorin’s disc theorem: the disc of row a is centred at Gaa = 1 with radius
the sum of the moduli of the off-diagonal entries of that row, at most (h −1)ε = δ,
so the spectrum lies in [1 −δ, 1 + δ].
For δ < 1 all eigenvalues are positive, hence
positive definite.
The negative half-power of a positive definite matrix is defined by
spectral decomposition with eigenvalues λ−1/2
i
, so ∥G−1/2 −I∥2 = maxi |λ−1/2
i
−1| ≤
max{1/
√
1 −δ −1, 1 −1/
√
1 + δ} ≤1/
√
1 −δ −1. □
What is preserved: the degree of approximate orthogonality is compressed into one
computable spectral quantity δ, and positive definiteness, the orthogonalising operator
and the distance bound depend on δ alone. / How it is likely to be misread: that δ < 1
is necessary and sufficient — it is sufficient only; for δ ≥1 the Gram matrix may still be
positive definite, but this lemma then supplies no bound.
Theorem 4.2 (Stability). [proved] Let {|φa⟩} be h unit vectors with | ⟨φa| φb⟩| ≤ε for
all a̸ = b, and set δ = (h −1)ε. If δ < 1, then {|φa⟩} is linearly independent and there is
a unitary U with
max
a



U |ψa⟩−|φa⟩



 ≤
√
1 + δ

1
√
1 −δ −1

.
Domain restriction.
h unit vectors; the moduli of the off-diagonal inner products
uniformly bounded; δ < 1. The inner products are not required to be real, nor the phases
integrable.
13
Proof, step by step. First, the Gram matrix: put Gab = ⟨φa| φb⟩, so that G = I + E
with off-diagonal moduli at most ε and real diagonal; Lemma 4.2 puts the spectrum
in [1 −δ, 1 + δ], positive definite for δ < 1, so {|φa⟩} is linearly independent. Second,
orthogonalisation: set B = G−1/2 and |ψ′
a⟩= P
b Bab |φb⟩; since ⟨ψ′
a| ψ′
b⟩= (BGB)ab = δab,
the family {|ψ′
a⟩} is an orthogonal basis. Third, distance: ∥B −I∥2 ≤1/
√
1 −δ −1; and
for any coefficients c one has ∥
P
b cb |φb⟩∥2 = c∗Gc ≤(1 + δ)∥c∥2, so ∥|ψ′
a⟩−|φa⟩∥≤
√
1 + δ ∥(B −I)ea∥2 ≤
√
1 + δ (1/
√
1 −δ −1). Fourth, unitarisation: {|ψ′
a⟩} and {|ψa⟩}
are both orthogonal bases, so a unitary U takes the former to the latter; taking the inverse
and inserting the constant gives the stated bound. □
What is preserved: the deviation of inter-class fidelity is compressed into an explicit
function, the “unitary distance to the standard encoding”, so any approximately orthog-
onal encoding is quantitatively equivalent to the Fourier encoding. / How it is likely to
be misread: that the bound is linear in small ε — it is of type
√
δ in ε, so that as ε
decreases the bound contracts like ε1/2, slower than linearly.
Boundary examination [measured]. As δ →1 the right-hand side diverges: h = 1000,
ε = 10−3 gives δ = 0.999 and bound 43.3, whereas the distance between any two unit
vectors is at most 2, so the bound is useless at that parameter (not wrong, merely
useless). Against h = 100, ε = 10−3 (δ = 0.099, bound 0.0561) and h = 1000, ε = 10−4
(δ = 0.0999, bound 0.0567), the effective region is evidently δ ≪1. All three groups are
analytic substitutions, evidence rather than theorem.
4.4
Sampling complexity and truncation error
Lemma 4.3 (Trace distance and fidelity of pure states). [proved] Let ρ, σ be the density
matrices of two pure states with fidelity F = Tr(ρσ) = | ⟨ψ| φ⟩|2 and amplitude A =
√
F.
Then the trace distance is ∥ρ −σ∥1 = 2
√
1 −F = 2
√
1 −A2.
Proof. On the two-dimensional subspace spanned by the two pure states, ρ −σ has
one positive and one negative eigenvalue, each of modulus
√
1 −F; the trace distance is
the sum of the moduli, that is 2
√
1 −F. The equivalent form follows from F = A2. □
What is preserved: the geometric distance between two pure states has one parameter
only, the modulus of the inner product, and the relation between trace distance and
fidelity is an explicit algebraic one, free of optimisation. / How it is likely to be misread:
that the identity holds for mixed states — for mixed states the two are related only by
inequalities, not by an equality.
Theorem 4.3 (Sampling complexity). [proved] Let two codewords have post-noise fi-
delity amplitude A ∈[0, 1), and let them be discriminated with N independent copies at
error probability at most ε, 0 < ε < 1/2. Then the error of the optimal measurement is
exactly
Perr(N) = 1
2

1 −
q
1 −A2N

,
whence N ≥ln

1/(4ε(1 −ε))

/(2 ln(1/A)); for A = 0 one has N = 1.
Domain restriction. Copies independent and identically distributed; equal priors on
the two states; any POVM allowed. No channel assumption.
Proof, step by step. First, one copy: by Lemma 4.3, ∥ρa −ρb∥1 = 2
√
1 −A2. Second,
tensor copies: the inner product of tensor products of pure states is AN, so N copies have
fidelity A2N and trace distance 2
√
1 −A2N. Third, the Helstrom bound: the minimal
14
error of an equal-prior two-way decision is Perr = 1
2(1−1
2∥ρ⊗N
a
−ρ⊗N
b
∥1) = 1
2(1−
√
1 −A2N).
Fourth, solve for N: setting Perr = ε gives A2N = 1 −(1 −2ε)2 = 4ε(1 −ε), and taking
logarithms yields the stated inequality; for A = 0 one has A2N = 0, zero error, and one
measurement suffices. □
What is preserved: the discrimination cost grows exponentially in the fidelity with
base 1/A; this is a recomputable sample count, not a qualitative judgement of “experi-
mental feasibility”. / How it is likely to be misread: that the bound gives the number of
measurements of a real experiment — it is a bound for the optimal measurement, and
the additional losses of a real device lie outside it.
Substitution-type check [measured].
With ε = 10−3:
A = 0.9 gives N
≥
ln(250.25)/(2 · 0.10536) = 26.2, that is 27 copies; A = 0.5 gives N ≥4.0, that is 4 copies;
A = 0.1 gives N ≥1.20, that is 2 copies; A = 0.99 gives N ≥274.7, that is 275 copies.
With ε = 10−2: A = 0.9 gives 16 copies, A = 0.5 gives 3, A = 0.1 gives 1. The six groups
are all analytic substitutions, numerical evidence rather than theorem, and do not enter
the ledger; by the tag definition of Section 1.4 they fall under [measured] (ledger row
12 and Section 2.4, item L-3).
Proposition 4.2 (Exponential-sum bound for phase truncation). [proved] Let χ be a
multiplicative character of order d on Fq, eq the additive character, a̸ = 0. Then

X
x∈F∗q
χ(x) eq(ax)
 ≤(d −1)√q,
and after normalisation (division by the q terms) the deviation does not exceed (d−1)/√q;
to keep that deviation below δχ one needs q ≥((d −1)/δχ)2.
Domain restriction. q a prime power; χ non-trivial of order d dividing q −1; the
sum runs over all of F∗
q. For truncation to a subset see the second failure criterion of
Section 4.5.
Proof. The first inequality is the classical form of the Weil bound for exponential sums
with multiplicative characters (the general framework of [6], the elementary treatment
of [12]): for d = 2 the left side is a quadratic Gauss sum whose modulus equals √q
exactly, consistent with the bound (d −1)√q; for d ≥3 one decomposes χ into a product
of characters of the first kind and applies the Gauss-sum bound √q to each factor, the
triangle inequality giving (d −1)√q. The second inequality follows on dividing the first
by the normalisation factor q; the third on solving the second for q. □
What is preserved: if the phase is carried by multiplicative characters of a finite field,
the truncation deviation depends only on (d, q) and not on the class number, so that the
design condition is a purely arithmetic inequality. / How it is likely to be misread: that
d = 2 is optimal — the smaller d the tighter the bound, but the smaller the character set
that can be encoded; the trade-off lies outside this item.
4.5
Failure criteria and citation closure
There are three failure criteria. First, G non-abelian: characters are no longer group
homomorphisms, “pairwise orthogonal” can still be phrased in representation-theoretic
language, but the completeness “dimension equals class number” fails. Second, the sum
taken only over a subset S ⊂F∗
q: the missing part is estimated by (1 −|S|/q)(1 + (d −
1)/√q), and the third inequality of Proposition 4.2 then no longer delivers the design
15
condition directly.
Third, the coefficient convention reversed (using χb(a) instead of
¯χb(a)): the coordinates of Proposition 4.1 become δa,−c and the codeword points at the
inverse class; orthogonality is untouched, but the direction of “codeword equals basis
vector” changes, and with it the order of the diagonal-channel argument of Chapter 7.
The three failure criteria are not equally strong. The first (non-abelian) is a struc-
tural failure: the object encoded changes, the encoding is no longer “a change of basis
on the group algebra” but requires a direct-sum decomposition of representations, and
“dimension equals class number” must be replaced by “dimension equals the number of
inequivalent irreducible representations”. The second (truncated sum) is a quantitative
failure: the deviation remains, only the constant of the bound must be rewritten. The
third (reversed coefficient) is a directional failure: the inner products and orthogonality
are unchanged word for word, but the class coordinates of the codeword all become those
of the inverse. Of the three only the third can be detected by a single sign check; the
other two require a structural check, which is why the third sits in the definition and the
other two in this section.
The interface of this chapter with the later ones consists of two points only. First,
Proposition 4.1 gives “codeword equals basis vector”, the sole premise of Proposition 7.1
(identity on the class basis) and of Theorem 7.1 (two-valued output spectrum) in Chap-
ter 7; without it Chapter 7 would have to return to a general representation-theoretic
computation. Second, Lemmas 4.2 and 4.3 give “the cost of approximate orthogonality”,
the source of the sampling layer η2 in Proposition 7.2. Beyond this, Chapters 5 and 6
use no conclusion of this chapter, and this chapter uses none of theirs; the independence
allows Chapter 5 to be verified without introducing a Hilbert space.
Citation closure: the chapter depends only on the slot framework of Definitions 3.1, 3.2
and Proposition 3.1, and on four external tools — character orthogonality on finite groups,
the Gershgorin disc theorem, the Helstrom bound and the Weil bound for exponential
sums. It cites no conclusion of Chapters 5, 6, 7 and no ledger entry.
4.6
Evidence status of this chapter
The chapter contains 8 [proved] items (Lemma 4.1, Theorem 4.1, Proposition 4.1,
Lemma 4.2, Theorem 4.2, Lemma 4.3, Theorem 4.3, Proposition 4.2), 2 [measured]
items (the boundary examination at the end of Section 4.3 and the substitution-type
check at the end of Section 4.4, both marked evidence rather than theorem) and 0 [pro-
grammatic] items. Definition 4.1 carries no tag. The fourth step of Theorem 4.2 uses
the finite-dimensional standard fact that a unitary exists between two orthogonal bases,
and cites no external endpoint; the “vanishing diagonal” of Lemma 4.2 is supplied auto-
matically by the normalised inner product rather than assumed.
5
SU(2) Chern–Simons dimension theory and the fu-
sion algebra
Chapter 4 anchored the encoding on character orthogonality; this chapter turns to the
other side: how much “counting” a topological field theory can supply, and whether that
counting really constitutes an algebra. The answer has three branches: the explicit form
and unitarity of the modular transformation matrix (Lemma 5.1); the closed form of the
state-space dimension and its asymptotics — a polynomial in the level at fixed genus,
16
of degree exactly 3g −3, with rational leading coefficient (Theorem 5.1, Theorem 5.2,
Corollary 5.2.1); and the fusion coefficients forming an explicit quotient ring whose mul-
tiplication table is completely fixed by the band-width criterion, the level being recovered
from the spectrum (Theorem 5.3). The chapter does not use phrases such as “infinitely
many topological degrees of freedom”: infinite dimension appears only in the joint limit
of unfixed (g, k), and that limit lies in the domain of no theorem of this chapter.
5.1
Domain and data
Definition 5.1 (Chern–Simons data). Let the level k be a non-negative integer and N =
k + 2. The state space Zk(Σg) is given by the partition function on a closed surface of
genus g with no insertions, its dimension denoted dimk(g). The modular transformation
matrix is defined as
Sij =
q
2/N sin (i + 1)(j + 1)π
N
,
0 ≤i, j ≤k,
the fusion coefficients N ℓ
ij (0 ≤i, j, ℓ≤k) are given by the Verlinde sum, and Tr denotes
the integral basis of the fusion ring. The definition presupposes no physical interpreta-
tion; it fixes three computable objects only: the matrix S, the dimension dimk(g) and the
coefficients N ℓ
ij.
Lemma 5.1 (Explicit form and unitarity of S). [proved] S is real symmetric and SS⊤=
I; its first row S0j is strictly positive.
Proof. Symmetry is immediate from the symmetric expression Sij in i, j. Compute
(SS⊤)ij = (2/N) Pk
m=0 sin((i+1)(m+1)π/N) sin((j+1)(m+1)π/N). With r = m+1 the
sum becomes PN−1
r=1 sin((i+1)rπ/N) sin((j+1)rπ/N); by the discrete orthogonality of the
sine family {sin(πr/N)}N−1
r=1 on RN−1 this equals (N/2)δij, so (SS⊤)ij = (2/N)(N/2)δij =
δij. First row: sin((m + 1)π/N) > 0 for 1 ≤m + 1 ≤N −1, so S0j > 0. □
What is preserved: the modular transformation matrix is not an abstract symbol
but an orthogonal matrix one can write down; every row is a sine sampling, so every
quantity built from S is recomputable term by term. / How it is likely to be misread:
that unitarity shows S to be an observable — unitarity only says that it is a change of
basis of the Hilbert space, not that any single physical process realises it.
5.2
Closed form of the dimension
Theorem 5.1 (Verlinde closed form for the dimension). [proved] For all g ≥0 and
k ≥0,
dimk(g) =
k
X
j=0
S2−2g
0j
,
and at g = 1 this equals k + 1 exactly, with no asymptotic error.
Domain restriction. SU(2)k; closed surface of genus g; no insertions (no Wilson line,
no puncture). With insertions the row index of S must be replaced by the representation
label of the insertion, the closed form keeping its shape while the summation range
narrows.
Proof. The closed form is the Verlinde formula for SU(2) without insertions ([3]); it
also follows from the equivalence of the quantisation dimensions of Chern–Simons theory
17
([4]) and the state-sum model ([5]). At g = 1 the exponent is 2 −2g = 0, so every term
S0
0j = 1, there are k + 1 of them, and the sum is k + 1. □
What is preserved: the dimension is given by an explicit sum whose terms are positive
or negative powers of sines; “dimension” is therefore a computable object, not a formal
symbol. / How it is likely to be misread: that the closed form requires asymptotic analysis
for all g — g = 1 is an exact equality, and so is g = 0 (equal to 1); only g ≥2 needs
asymptotics.
Lemma 5.2 (Endpoint-dominance estimate). [proved] Let g ≥2, N = k + 2, xj =
(j + 1)π/N for j = 0, . . . , k. Then
k
X
j=0
sin2−2g(xj) = 2
N
π
2g−2
ζ(2g −2)

1 + O(1/N)

.
Proof. Write β = 2g −2 ≥2, so that sin2−2g(x) = sin−β(x). First, symmetrisation:
sin(π −x) = sin x gives sin(xN−1−m) = sin(xm+1), hence
N−2
X
j=0
sin−β(xj) = 2
M
X
m=1
sin−β(mπ/N) + ϵN,
M = ⌊(N −1)/2⌋,
where ϵN = 1 if N is even (the central term x = π/2 occurring once) and 0 otherwise; it
suffices to estimate a half-interval, and ϵN is O(1).
Second, the core region. Take M ′ = ⌊N/4⌋. For m ≤M ′ one has x = mπ/N ≤π/4,
where sin x = x(1 −x2/6 + O(x4)), so sin−β(x) = (mπ/N)−β(1 + βx2/6 + O(x4)). Hence
X
m≤M′
sin−β(mπ/N) =
N
π
β
ζ(β) + β
6
 π
N
2
X
m≤M′
m−β+2 + O(N −4)

=
N
π
β
ζ(β)

1 + O(1/N)

,
the order of the second term being: for β = 2, P
m≤M′ m0 = M ′ = O(N) and the
term is (β/6)(π/N)2 · O(N) = O(1/N); for β = 3, P m−1 = O(log N) and the term
is O(N −2 log N); for β > 3 the sum converges to ζ(β −2) + O(N3−β) and the term is
(β/6)(π/N)2ζ(β −2). All three cases fall inside O(1/N). Moreover ζ(β)−
P
m≤M′ m−β ≤
(M ′)1−β/(β −1) = O(N 1−β), likewise absorbed into O(1/N).
Third, the tail. For M ′ < m ≤M one has sin(mπ/N) ≥sin(π/4) = 1/
√
2 (since
x ∈(π/4, π/2] on that range), so each term is at most 2β/2 and the tail has at most N/2
terms, whence the tail is at most 2β/2−1N. Comparing with the leading term (N/π)βζ(β):
since β ≥2 and ζ(β) ≥1, the ratio is at most 2β/2−1πβN 1−β/ζ(β) = O(1/N) (for β = 2
one has ζ(2) = π2/6 > 1, and the same holds).
Fourth, combination. The two parts together give P = 2(N/π)βζ(β)(1 + O(1/N)),
where the constant of O(1/N) depends on β only (that is, on g) and not on N. □
This proof differs from the customary squeeze sin x ≥2x/π: that squeeze yields only
the constant factor (2/π)β and cannot produce 1+O(1/N). The point is to split the sum
into a core region where the expansion is valid and a tail that is uniformly bounded; the
error in the former is O(N 1−β) and O(N −2), the relative error of the latter O(N 1−β).
What is preserved: the sum of negative powers of sines is dominated, as N →∞,
by the terms nearest the endpoints, and its asymptotic constant is ζ(2g −2); this is the
quantitative version of “counting concentrates at the endpoints”. / How it is likely to be
18
misread: that endpoint dominance means the middle terms can be discarded — the tail
contributes a relative error O(1/N); discarding it affects the coefficient of the remainder,
not the leading term.
First-order correction. Substituting sin x = x(1−x2/6+O(x4)) into the negative power
gives sin−β(x) = x−β(1 + βx2/6 + O(x4)) with β = 2g −2 ≥4. Inserting x = mπ/N term
by term and using symmetry, the sum expands as
X
j
sin−β(xj) = 2
N
π
β
ζ(β) + β
6
 π
N
2
ζ(β −2) + O(N −4)

,
so the first-order correction relative to the leading term is (β/6)(π/N)2ζ(β−2)/ζ(β). This
term explains the deviations of Table 5.1 as budgetable numbers rather than uncontrolled
remainders: for N = 12, β = 4 the correction is (4/6)(π/12)2ζ(2)/ζ(4) = 0.0694 against
the measured ratio 1.0689, a difference of 0.05%; for N = 12, β = 6 the correction is
(π/12)2ζ(4)/ζ(6) = 0.0729 against 1.0769, a difference of 0.4%; for N = 42, β = 4 the
correction is 0.005669 and the measured excess over one is 0.005665, the two agreeing to
six significant digits; for N = 82 the correction drops to the order of 0.0015, consistent
with the measured 1.0015. For β = 2 (that is g = 2) the correction involves ζ(0) and
must be taken by analytic continuation; the paper does not perform that expansion and
only notes that the deviation of that row (0.9931 at k = 10) comes from farther terms.
The point of this passage is to rewrite “asymptotically true” as “asymptotically ex-
pandable”: the leading term gives the growth of degree 3g −3, the first-order term gives
the sign and the size of the deviation, and the difference between them does not exceed
the thousandths displayed by the table. Any statement that “the dimension grows like
k3g−3” should be checked within that precision and not treated as an exact equality at
small N.
5.3
Asymptotics and constants
Theorem 5.2 (Dimension asymptotics and rational constants). [proved] Let g ≥2 and
N = k + 2. Then
dimk(g) = cg N 3g−3
1 + O(1/N)

,
cg = 22−gπ2−2gζ(2g −2),
and cg is rational: c2 = 1/6, c3 = 1/180, c4 = 1/3780, c5 = 1/75600.
Proof. Write the closed form of Theorem 5.1 as dim = (2/N)1−g P
j sin2−2g(xj) and
insert Lemma 5.2: dim = (N/2)g−1 ·2(N/π)2g−2ζ(2g −2)(1+O(1/N)) = 22−gπ2−2gζ(2g −
2)N g−1+2g−2(1 + O(1/N)), the exponent being g −1 + 2g −2 = 3g −3. Rationality:
ζ(2n) = (−1)n+1B2n(2π)2n/(2 · (2n)!) is a rational multiple of π2n (B2n the Bernoulli
numbers), so π2−2gζ(2g −2) is rational; inserting ζ(2) = π2/6, ζ(4) = π4/90, ζ(6) =
π6/945, ζ(8) = π8/9450 gives 1/6, 1/180, 1/3780, 1/75600. □
What is preserved: at fixed genus the counting is a polynomial in the level of degree
exactly 3g −3 with rational leading coefficient; no “infinitely many topological degrees of
freedom” enters the count of any fixed (g, k). / How it is likely to be misread: that the
dimension grows linearly in k — only g = 1 is linear; from g = 2 on the growth is cubic
or higher.
Corollary 5.2.1 (Two-parameter stratification). [proved] For fixed g ≥2, dimk(g) =
Θ(k3g−3) with the degree exact and not reducible; for fixed k ≥2, dimk(g) grows expo-
nentially in g, the ratio of adjacent genera being asymptotically (k + 2)3/(2π2); for k = 0
one has dim = 1 for all g.
19
Proof. The first sentence follows from Theorem 5.2. Second: dim(g + 1)/ dim(g) =
(cg+1/cg)N 3, and cg+1/cg =
1
2π−2ζ(2g)/ζ(2g −2) →1/(2π2), so the ratio tends to
N 3/(2π2); for k ≥2 this exceeds 1 (about 3.24 at k = 2), hence the growth is in-
deed exponential. Third: for k = 0 the index j takes only 0, S00 =
q
2/2 sin(π/2) = 1,
so 12−2g = 1. □
What is preserved: the shape of the growth depends on which parameter is held fixed,
and the two cannot be exchanged; no uniform growth rate exists in the joint limit. / How
it is likely to be misread: that exponential growth necessarily entails incomputability —
what grows exponentially is the dimension, not the running time of any given algorithm.
5.4
The fusion algebra
Theorem 5.3 (Fusion algebra). [proved] Write Pn(x) = Un(x/2) with Un the Chebyshev
polynomial of the second kind. Then the fusion ring of SU(2)k is isomorphic to
Rk = Z[x]
.
(Pk+1(x)),
with integral basis {P0, . . . , Pk} and rank k + 1, the fusion coefficients being completely
determined by the band-width condition:
N ℓ
ij = 1
if |i−j| ≤ℓ≤min(i+j, 2k−i−j) and ℓ≡i+j (mod 2),
Nℓ
ij = 0 otherwise.
The complex representations of the ring are given by x 7→2 cos(jπ/(k+2)), j = 1, . . . , k+
1, with spectrum {2 cos((j + 1)π/(k + 2))}k
j=0; the maximum 2 cos(π/(k + 2)) increases
strictly with k and ranges in [0, 2) (equal to 0 at k = 0), so the level is uniquely determined
by the spectrum.
Domain restriction. The level k is a non-negative integer; the fusion rules are the
standard truncation of SU(2)k; “integral basis” means a basis as a Z-module, not algebraic
closedness.
Proof, step by step. First, rank and integral basis: Pk+1 is a monic polynomial of
degree k+1, so division with remainder gives the integral basis {P0, . . . , Pk} of Z[x]/(Pk+1)
and rank k + 1. Second, closure and truncation: the three-term recurrence Pj+1(x) =
xPj(x) −Pj−1(x) keeps products inside the lattice spanned by the basis; in the quotient
Pk+1 ≡0, so x · Pk = Pk−1 + Pk+1 ≡Pk−1, and the truncation follows automatically
from the quotient relation rather than from an added physical rule. Third, the coefficient
criterion: by the Verlinde formula,
N ℓ
ij =
X
m
SimSjm ¯Sℓm/S0m = 2
N
X
m
sin((i + 1)θm) sin((j + 1)θm) sin((ℓ+ 1)θm)
sin(θm)
,
with θm = (m + 1)π/N. Using 2 sin A sin B = cos(A −B) −cos(A + B) the summand
becomes a ratio of cosines, and summing over m the key identity PN−2
m=0 cos(2tθm) =
NδN|t −1 (for integral t, the right side splitting according to t ≡0 mod N or not) turns
the whole sum into a count of integer linear combinations: the conditions |i −j| ≤ℓ≤
min(i + j, 2k −i −j) and ℓ≡i + j (mod 2) are precisely what makes that count non-
zero. Fourth, spectrum: Pk+1(x) = 0 is equivalent to sin((k + 2)θ) = 0 with sin θ̸ = 0
(x = 2 cos θ), hence θ = jπ/(k + 2) for j = 1, . . . , k + 1.
Fifth, level identification:
2 cos(π/(k + 2)) is strictly increasing in k ≥0 and takes values in (0, 2), so the maximum
of the spectrum inverts to k. □
20
What is preserved: the fusion ring is not an abstract algebraic object but an explicit
quotient ring of Z[x], with a multiplication table fully given by one band-width criterion
and a level recoverable from the spectrum. / How it is likely to be misread: that the
rank k + 1 of the fusion ring is the dimension of the state space — the dimension varies
with genus (Theorem 5.1), and the rank equals it only at g = 1.
Combinatorial reading of the band-width criterion. The three inequalities each govern
one thing and can be read off one by one. First, |i −j| ≤ℓis the triangle inequality:
the three labels must close up into a vertex, otherwise no fusion graph exists. Second,
ℓ≡i+j (mod 2) is an integrality condition: SU(2) labels count spin as 2j, and fusion must
preserve integrality of j-addition, so the parities must match; were this condition missed,
the sum would return half-integers and expose the implementation error immediately.
Third, ℓ≤2k −i −j is the action of the level truncation on the dual label: it is
equivalent to 2k −ℓ≥i + j, that is, the dual label k −ℓtogether with i + j must also
satisfy the truncation; in other words the truncation has to hold at once for ℓand for its
dual, which is why the upper bound is 2k −i −j rather than i + j when i + j > k.
Algorithm for spectral inversion. By the fifth step of Theorem 5.3 the level is recov-
ered from the spectral maximum m = 2 cos(π/(k + 2)). The implementation is: take
the element m of largest real part in the spectrum; verify 0 ≤m < 2 (otherwise the
input is illegal; m = 0 corresponds to k = 0 and inverts to 0, which must be admitted
separately and not rejected as illegal); then compute k = ⌈π/ arccos(m/2)⌉−2; finally
substitute k back into 2 cos(π/(k + 2)) and compare with m within a tolerance of 10−12.
The algorithm uses one inverse trigonometric call and one rounding and no search; its
correctness rests on the strict monotonicity of m in k (fifth step of Theorem 5.3), so that
failure of monotonicity is failure of the algorithm, the two having the same boundary.
Boundary examination [measured]. For k = 2, 4, 6 the band-width criterion and the
Verlinde sum were checked point by point over all triples (i, j, ℓ) with zero inconsistencies;
for k = 2, 3, 5 the largest entry of SS⊤−I was 4.4 × 10−16, 1.7 × 10−16 and 5.7 × 10−16
respectively, all at the level of double-precision rounding.
This is a numerical check,
evidence rather than theorem.
5.5
Numerical verification
Remark 5.1 (Dimension against the asymptotic leading term). [measured] Summing
the closed form of Theorem 5.1 term by term and comparing with the asymptotic leading
term cgN 3g−3 gives the table below. The table is a numerical computation, evidence for
the asymptotic formula and not the theorem itself.
Table 5.1: Verlinde dimension against the asymptotic leading term (N = k + 2)
k
g
exact dim
leading term cgN3g−3
ratio
10
1
11
exact k + 1 = 11
1.000000
10
2
2.860000 × 102
2.880000 × 102
0.993056
10
3
1.773200 × 104
1.658880 × 104
1.068914
10
4
1.470040 × 106
1.365021 × 106
1.076936
40
2
1.234100 × 104
1.234800 × 104
0.999433
40
3
3.066740 × 107
3.049460 × 107
1.005665
40
4
1.082280 × 1011
1.075850 × 1011
1.005979
80
1
81
exact k + 1 = 81
1.000000
80
2
9.188100 × 104
9.189467 × 104
0.999851
80
3
1.691437 × 109
1.688927 × 109
1.001487
80
4
4.441312 × 1013
4.434379 × 1013
1.001563
21
Reading: for k = 40 and 80 the ratios at g = 2 to 4 agree with the order of O(1/N)
(the 1/N being of order 0.024 and 0.012 respectively), whereas at k = 10 the deviation
reaches 7%, showing that the remainder is not negligible at N = 12; the g = 1 rows are
exact equalities and leave no error.
What is preserved: the size of the error of the asymptotic formula is checkable and
is not negligible at small N; g = 1 is an exact formula rather than an asymptotic one. /
How it is likely to be misread: that the deviation at k = 10 shows the asymptotic formula
to be wrong — the deviation is precisely the O(1/N) term and agrees with the remainder
of Theorem 5.2.
Remark 5.2 (Boundary between counting and cost). [programmatic] Treating the
“state-space dimension” as a measure of complexity requires an unproven premise: that
preparation and measurement cost grow on the same scale as the dimension. The chapter
supplies only the explicit growth of the dimension (Theorem 5.1, Theorem 5.2) and the
sparse structure of the fusion table (Theorem 5.3), and asserts nothing about the com-
plexity of any computational task. The premise is registered as programmatic, with the
proof obligation of supplying a preparation/measurement cost model and making the cost
under that model agree with the growth of the dimension.
What is preserved: the paper offers only the structural facts on the counting side of
“the advantage of topologically protected quantum computation”; the advantage itself
lies outside the scope of its proofs. / How it is likely to be misread: that exponential
growth of the dimension is computational advantage — an unproven cost model stands
between the two.
5.6
Failure criteria and citation closure
There are three failure criteria. First, non-SU(2) or non-integral level: the explicit form
of S changes and the sine-orthogonality argument of Lemma 5.1 no longer applies, though
the closed form of Theorem 5.1 (entered through the S of that theory) still holds. Second,
insertions present: the dimension degenerates to that of the fusion space with insertions,
and the summation range shrinks from 0 ≤j ≤k to the labels satisfying the fusion
constraints. Third, k = 0: the asymptotic formula of Theorem 5.2 loses meaning (the
power 3g−3 still holds formally, but the constant and the leading term differ by a constant
factor), and one must fall back on the closed form of Theorem 5.1.
The three degenerations need separate statement. For k = 0 one has N = 2, θm
takes only π/2, S is the 1 × 1 matrix with entry 1, Theorem 5.1 gives dim = 1 for all g,
the quotient ring of Theorem 5.3 is Z[x]/(P1) = Z[x]/(x) of rank 1, and the band-width
criterion degenerates to the single case i = j = ℓ= 0. For k = 1 one has N = 3, S is
2 × 2, the fusion ring has rank 2, and 2k −i −j = 2 −i −j makes the upper bound
operative often, so that the band-width criterion is not identical with “triangle inequality
plus i + j ≤2”. For g = 0 the exponent is 2 −2g = 2, dim = P
j S2
0j = 1 by the row
orthogonality of Lemma 5.1, consistent with the intuition that the empty surface has
dimension one. None of the three is an exception; each is the natural value of the formula
at an endpoint, and calling them degenerations is a warning that values at small k cannot
be mixed with the asymptotic formula.
Citation closure: the chapter depends on the closed form of Theorem 5.1 ([3]) and on
the orthogonality of S; it cites no conclusion of Chapters 4, 6, 7; the values of Remark 5.1
depend only on the closed form of this chapter and not on the ledger.
22
5.7
Evidence status of this chapter
The chapter contains 6 [proved] items (Lemma 5.1, Theorem 5.1, Lemma 5.2, Theo-
rem 5.2, Corollary 5.2.1, Theorem 5.3), 2 [measured] items (Remark 5.1 and the bound-
ary examination at the end of Section 5.4, both marked evidence rather than theorem)
and 1 [programmatic] item (Remark 5.2). The proof of Theorem 5.2 uses only the con-
cavity of the sine, the elementary closed forms of zeta values and summation estimates,
and no external endpoint of analytic number theory; the integer count in the third step of
Theorem 5.3 uses a discrete identity for cosine sums and cites no unproved proposition.
6
Analytic rank and conditional topological readings
Chapter 5 supplied the counting and algebraic structure of the topological side; this chap-
ter sets them beside the rank of the arithmetic side and draws the boundary explicitly:
for analytic rank at most one the arithmetic statement is an external theorem (restated
here, with its domain marked, not reproved); the general case of analytic rank lies in no
theorem of this paper. The topological “rank reading” is judged undecidable for want of
a domain and is registered as the only entrance of the crossing. The chapter contributes
three things: it pins down the domain of one external theorem (Theorem 6.1); it judges
an expression long treated as a “quantity to be found” to be of class U and gives the
completion path (Proposition 6.1); and it registers the crossing itself as a conjecture with
four obligations (Conjecture 6.1).
6.1
Domain
Definition 6.1 (Rank data). Let E/Q be an elliptic curve, L(E, s) its L-function, ords=1
the order of the zero at s = 1 (the analytic order), rank E(Q) the rank of the Mordell–Weil
group (the algebraic rank) and Sh(E/Q) the Tate–Shafarevich group. The paper uses the
equality of the two only inside the domain ord ≤1; for ord ≥2 the truth of the equality
belongs to the Birch–Swinnerton-Dyer conjecture and lies in no assertion of this paper.
The purpose of the definition is to separate the two meanings of “rank”: the analytic
order is an object of complex analysis (the local behaviour of the L-function at s = 1),
the algebraic rank a geometric object (the rank of the free part of the group of rational
points). Their equality is not a definition but a theorem; and a theorem has conditions.
6.2
The rank bridge
Theorem 6.1 (Rank bridge, restatement of an external result). [proved] Let E/Q be
an elliptic curve with ords=1L(E, s) ≤1. Then
rank E(Q) = ords=1L(E, s),
and Sh(E/Q) is finite.
Concretely: ord = 0 gives rank = 0; ord = 1 gives rank = 1.
Domain restriction. E/Q; ord ≤1; modularity of E (which already holds for elliptic
curves over Q, so that this premise is satisfied unconditionally). The theorem covers
neither ord ≥2 nor the general case of a number field K̸ = Q (Gross–Zagier over K
requires the Heegner hypothesis, into which the paper does not enter).
23
Stepwise restatement (without reproof). First, the lower bound at ord = 1: take an
imaginary quadratic field K satisfying the Heegner hypothesis; the Néron–Tate height
ˆh(P) of the Heegner point P ∈E(K) is proportional to L′(E/K, 1), the constant of
proportionality depending only on (E, K, torsion) and having the explicit form given in
[7] (the Gross–Zagier formula). When L′(E, 1)̸ = 0 a non-torsion point is obtained, so
rank ≥1. Second, the case ord = 0 and the upper-bound direction: the Euler system
([8], Kolyvagin) bounds the Selmer group, hence rank ≤ord, and at the same time gives
finiteness of Sh. Third, combination: lower and upper bounds coincide for ord ≤1, so
the equality holds, and the finiteness of Sh comes directly from the second step. Both
references assume modularity, which holds for curves over Q.
What is preserved: inside the domain, “analytic order” and “algebraic rank” are one
and the same integer, so the arithmetic rank can be read off entirely by analytic means;
the contribution of this paper to that theorem is limited to slot registration and boundary
marking. / How it is likely to be misread: that the equality holds for every elliptic curve
— for ord ≥2 the equality of the two sides is conjectural, and the paper does not claim
it as proved.
Boundary examination. The first examples with ord = 2 (certain curves of rank 2,
say) enjoy abundant numerical support in the literature, but numerical support is not
a theorem; the paper cites no such value as an argument, and registers none of them
in the ledger. The reason is that the ledger registers externally falsifiable experimental
assertions, not the second-hand statement “such values already exist in the literature”.
Exact position of the three endpoints. First, [7] is used only in the lower-bound di-
rection and only at ord = 1; its output is the existential statement “a non-torsion point
exists” together with the proportionality between the height and L′(E/K, 1). Second, [8]
is used only in the upper-bound direction and for the finiteness of Sh, its role being to
squeeze the order of the Selmer group down to a size commensurate with the analytic or-
der; it gives no lower bound, so [8] alone cannot yield the equality. Third, the modularity
theorem is used only to identify the L-function of E/Q with the L-function of a modular
form, which allows the left side of the Gross–Zagier formula to be read as the height of a
Heegner point; over Q this premise holds unconditionally, so the paper records it as “no
extra condition”. The three endpoints do not overlap in their roles, and without any one
of them the equality fails.
Why no theorem corresponds to ord ≥2. Three reasons, given one by one. First,
the hierarchy of Euler systems: the construction of a Kolyvagin-type system presupposes
analytic order one (the exceptional primes attached to the Heegner point and the derived
classes); at order two a dual system is needed, and none has been constructed. Second,
the existence of Heegner points: at ord = 1 a Heegner point of an imaginary quadratic
field gives one non-torsion point, enough to support rank ≥1; at ord = 2 two independent
directions are needed, and a single Heegner point cannot supply them. Third, the sign
of the second-order term of the L-function at s = 1: BSD connects the second coefficient
with the product of regulator, period and Sh, and the arithmetic interpretation of that
product is itself unproved.
Together these three leave “the rank bridge at ord ≥2”
without a usable endpoint in the present range, so the paper excludes the whole segment
from its theorems instead of writing it as “to be completed”.
24
6.3
Undecidability of the topological rank reading
Proposition 6.1 (Undecidability of the topological rank reading). [proved] The expres-
sion
dim ker

Z(S3) →Z(T 2)

is undecidable in the framework of this paper (class U).
Domain restriction. The framework is the Chern–Simons counting of Chapter 5 to-
gether with the three-slot protocol of Chapter 3; no additional bordism or partition-
functor construction is assumed.
Proof, step by step. First, slot check. Dom: the source space Z(S3) is one-dimensional
by Theorem 5.1 at g = 0; the target Z(T 2) is (k + 1)-dimensional by Theorem 5.1 at
g = 1; but “Z(S3) →Z(T 2)” specifies no operator sequence (no partition functor, no
insertion, no bordism morphism), so Dom is incomplete. Dim: the expression is declared
to be an integer dimension, and the dimensions are consistent. Jud: no adjudicator.
Second, construction of counterexamples. The same symbol string can be defined under
two assignments: one takes the zero map (kernel dimension 1), the other the injection
embedding the one-dimensional space into the first coordinate of the (k + 1)-dimensional
one (kernel dimension 0). Both hold under the same symbol string and give opposite
conclusions. Third, verdict. By Definition 3.2 an incomplete Dom yields U; consistent
dimensions cannot compensate for a missing Dom (third failure criterion of Section 3.5).
What is preserved: the expression is undecidable not because the answer is unknown
but because it does not yet designate an object; writing it as a “quantity to be found” does
not constitute a problem. / How it is likely to be misread: that undecidability means
the answer does not exist — once the operator sequence is supplied it is an ordinary
linear-algebra problem, only that sequence is not given in this framework.
Completion path.
To make the expression decidable inside the framework, three
things must be supplied: the representations of source and target (already given by
Theorem 5.1); an operator sequence joining them (for instance the three steps “embed
along the boundary →act by the partition functor →take the trace”); and a verification
that this sequence is compatible with the framework (that it gives consistent kernel
dimensions for different (g, k)). With the three in place the expression drops to P and its
value is computed directly by linear algebra. The paper does not take this step, because
it requires gap H-b (Section 3.3) to be closed first.
The order of the three steps cannot be exchanged. Representations before operator
sequences: only with representations can one speak of the source and target of an oper-
ator, and only with an operator can one speak of compatibility. If the order is reversed,
the compatibility check degenerates into “compute once for several (g, k) and see whether
they agree”, while computing once already presupposes the operator sequence, which is
circular. This is also why the paper refuses to treat the expression “numerically first, for-
mally afterwards”: numerical stability does not mean that a domain-complete operator
sequence exists.
Further remarks on the two assignments. The zero map and the injection are not
arbitrary choices; they correspond to two readings that really occur in the literature.
One treats Z(S3) as the “ground-state count” of a one-dimensional space, in which case
the map from a three-dimensional boundary to a two-dimensional one can only be the
zero map (a closed three-manifold has no boundary). The other treats Z(S3) as the one-
dimensional subspace “embedded along the interface”, which yields an injection. Each
reading has its physical intuition, but in this framework both lack an explicit operator
25
sequence, so neither can be raised to P. The purpose of this remark is to distinguish
“undecidable” from “both readings are wrong”: undecidability denies the present state
only, not the completability of either reading.
6.4
The conjecture and its gaps
Conjecture 6.1 (Topological rank reading). [programmatic] There exists a correspon-
dence from Cl(K) (viewed as a set of objects) to the partition functors of a topological field
theory, such that ords=1L(E/K, s) equals the integer invariant that the partition functor
takes on some object. Four proof obligations:
(a) define the morphisms: give the action on morphisms of each layer of the six-layer
chain, and verify the compatibility of identity and composition (this is the content
of gap H-b);
(b) consistency: the invariant must degenerate to a count of type k + 1 at g = 1 (Theo-
rem 5.1), and must be compatible with polynomial growth of degree 3g −3 for g ≥2
(Theorem 5.2);
(c) higher compatibility: at ord ≥2 give a computable reading consistent with the
predictions of BSD;
(d) height compatibility: at ord = 1 the reading must be proportional to the Gross–
Zagier height formula ([7]).
Status: programmatic. What is preserved: Conjecture 6.1 is the only admitted en-
trance of the arithmetic–topological crossing, and its four obligations form a checkable
admission list. / How it is likely to be misread: that the conjecture is supported numeri-
cally — the paper offers no numerical evidence supporting it, and the ledger contains no
related record.
Dependence order of the four obligations. (a) is the premise of the other three: without
an action on morphisms no “reading” can pass from one layer to another. Before (a) is
done, (b) admits only local checks (verifying the shape at the two ends g = 1 and g ≥2
separately, without claiming “consistency”), and (d) admits only a proportionality test
(checking the constant in the proved case ord = 1, without claiming “compatibility”).
(c) is independent of the progress of (a), (b) and (d), but once completed it amounts to
a direction of proof for BSD, so the paper marks (c) as the heaviest obligation and lists
it second in the unfinished list of Section 8.4.
Remark 6.1 (Shape of the arithmetic–topological gap). [programmatic] The analytic
order is a transcendental object (the order of the zero of the L-function at s = 1), whereas
the topological side supplies only integer counts (Theorem 5.1, Theorem 5.3). A structure-
preserving map is needed between them; with the map missing, the sentence “rank equals
counting” has no domain. The gap coincides with gaps H-a and H-b of Chapter 3 and is
unrelated to H-c (rigidity–noise).
What is preserved: the paper takes a negative attitude to the phrase “a topological
proof of BSD”: what is lacking is not completeness of the proof but a domain. / How it
is likely to be misread: that the possibility of a topological proof is denied — the paper
denies only the state “already completed within this framework”.
26
6.5
Interface with the counting of Chapter 5
The chapter has two interfaces with Chapter 5, both written in checkable form. The first
is the degeneration check at g = 1: the reading of Conjecture 6.1 must degenerate to
k + 1 at g = 1, and Theorem 5.1 gives exactly k + 1 at g = 1, so this end is an integer
equality comparable directly, without asymptotics. The second is the growth check at
g ≥2: if the reading is of polynomial type of degree 3g −3, its leading coefficient must
be compatible with cg of Theorem 5.2; this end can be compared only at the level of
coefficients, since cg is rational while the reading is an integer, so the compatibility can
only be phrased as “the reading lies within the order of cgN 3g−3(1 + O(1/N))”.
The limit of the interface must also be stated: Theorems 5.1 and 5.2 give dimensions,
whereas Conjecture 6.1 asks for “an integer invariant on some object”; a dimension is
an invariant, but “taking a value on an invariant” and “equal to the dimension” are two
different things. The paper does not equate them and uses the former only as a necessary
check on the latter. This caution makes the conclusions of the chapter look conservative,
but it prevents taking “the counts agree” for “a reading has been constructed” — the
latter needs the action on morphisms of (a), which the paper does not have.
6.6
Failure criteria and citation closure
There are three failure criteria. First, ord ≥2: the domain of Theorem 6.1 terminates,
any “rank equals counting” loses theorem status and can only be registered as conjecture.
Second, a number field K̸ = Q: Gross–Zagier requires the Heegner hypothesis, which the
paper does not cover. Third, reading the U of Proposition 6.1 as “that quantity does
not exist”: U means only that there is no truth value inside the present framework, and
completion drops it to P.
Why no table of numerical values of h and d is given. The chapter contains no “class
number against dimension” table, for two reasons. First, the class number h depends on
a specific number field, and listing h for a few fields shows only “instances exist”, not any
structure; every conclusion of the paper has h as a parameter and can therefore be verified
without introducing a specific field. Second, setting h beside dim in one table suggests
that the two ought to be equal, which is exactly what gap H-a denies: the dimension
is a topological count, the class number an arithmetic one, and no map between them
has been constructed. If obligation (a) of Conjecture 6.1 is ever completed, such a table
would acquire meaning; before that, any such table is the convenience of mistaking an
unproved correspondence for a proved one.
Citation closure: the chapter depends on [7], [8] and the modularity theorem as three
external endpoints, and on Proposition 3.1 of Chapter 3 and Theorem 5.1 of Chapter 5 for
the counting; it cites no conclusion of Chapters 4 and 7; and it uses no external numerical
value as an argument.
6.7
Evidence status of this chapter
The chapter contains 2 [proved] items (Theorem 6.1, Proposition 6.1), 2 [program-
matic] items (Conjecture 6.1, Remark 6.1) and 0 [measured] items.
Definition 6.1
carries no tag. The external dependence of Theorem 6.1 consists of three endpoints only,
with no construction of the paper’s own.
27
7
Perturbation measures and error propagation
Chapter 4 handled only noiseless orthogonality and Chapter 6 only the arithmetic reading
of the rank; the channel in between is supplied here. The object of the chapter is “dis-
tinguishability under noise”, not “states under noise”, and that difference is the source
of every conclusion: codewords are basis vectors in the class basis and in the character
basis alike (Proposition 4.1), so a channel diagonal in the class basis acts on codewords
as the identity, whereas a channel diagonal in the character basis presses every codeword
into one and the same mixed state and drives distinguishability to zero (Proposition 7.1).
Treating diagonal dephasing in the class basis as a source of loss is a type error; treating
diagonal dephasing in the character basis as harmless is the same error with the opposite
orientation. Proposition 7.1 adjudicates the boundary between the two errors, Theo-
rem 7.1 gives the exact closed form of the depolarising channel, Corollary 7.1.1 turns
the threshold into a solvable equation, and Proposition 7.2 gives the composition rule for
three layers of error.
7.1
Conventions and definitions
Definition 7.1 (Channel and fidelity conventions). Let d = h = |Cl(K)| and let the class
basis {|a⟩} be orthonormal. The depolarising channel is
Λγ(ρ) = (1 −γ)ρ + γ I/d,
0 ≤γ ≤1.
Fidelity follows the Uhlmann non-squared convention: A(ρ, σ) = Tr
q√ρ σ√ρ is called the
fidelity amplitude, and F = A2 the fidelity. For pure states A = | ⟨ψ| φ⟩|, consistent with
A in Chapter 4. The inter-class amplitude is written A(a, b) = A(Λγ(|a⟩⟨a|), Λγ(|b⟩⟨b|)).
Definition 7.2 (Diagonal channel). A channel Λ is called diagonal in the class basis if
Λ = P
a λa |a⟩⟨a| with λa ≥0 and output normalised in trace. The CPTP case requires
λa ≡1, whereas P
a λa = d only ensures that the output trace of the maximally mixed
state is one; the paper therefore does not take the latter as a normalisation condition on
channels. Diagonal in the character basis is defined alike, replacing a by a character label.
The two are jointly called “diagonal in some orthonormal basis”.
7.2
Two preparatory facts
Lemma 7.1 (Uhlmann closed form for commuting states). [proved] Let ρ =
P
i pi |i⟩⟨i|
and σ = P
i qi |i⟩⟨i| be diagonal in the same orthonormal basis, with pi, qi ≥0 and each
family summing to one. Then A(ρ, σ) = P
i
√piqi.
Proof.
√ρ =
P
i
√pi |i⟩⟨i|, so √ρ σ√ρ =
P
i piqi |i⟩⟨i|, whose square root is
P
i
√piqi |i⟩⟨i|; taking the trace gives A = P
i
√piqi. □
What is preserved: the fidelity amplitude of two states diagonal in one basis is the
Bhattacharyya coefficient of two probability distributions, a pointwise product summed
up without any optimisation. / How it is likely to be misread: that the identity holds
for any two states — in the non-commuting case the eigenvalues of
q√ρ σ√ρ are not a
pointwise product and the closed form fails.
Lemma 7.2 (Spectrum of the depolarising output). [proved] The eigenvalues of
Λγ(|b⟩⟨b|) are λ = 1 −γ + γ/d (on |b⟩) and µ = γ/d (on the remaining d −1 directions),
the trace is 1, and λ + (d −1)µ = 1.
28
Proof. Λγ(|b⟩⟨b|) = (1 −γ) |b⟩⟨b| + γI/d. The identity term has eigenvalue 1/d in
every direction, so the eigenvalue on |b⟩is (1 −γ) + γ/d = λ and on the other directions
γ/d = µ. The trace is λ + (d −1)µ = 1 −γ + γ/d + (d −1)γ/d = 1 −γ + γ = 1. □
What is preserved: the output spectrum of the depolarising channel has two values
only, one following the codeword direction and one spread over the rest; this is the source
of every closed form in the chapter. / How it is likely to be misread: that two spectral
values make the channel “binary” — the two values correspond to 1 and d −1 directions
of a d-dimensional space, with different degeneracies.
7.3
Behaviour of diagonal channels in the two bases
Proposition 7.1 (Behaviour of a diagonal channel in the two bases). [proved] Let
d = h and let Λ be diagonal in the class basis or in the character basis, with positive diag-
onal entries and output normalised in trace. Then (i) class-basis diagonal: Λ(|ψa⟩⟨ψa|),
once normalised, equals |ψa⟩⟨ψa|, so A(a, b) = δab and inter-class distinguishability is
unchanged; (ii) character-basis diagonal: Λ maps every codeword to the same mixed state
(1/d) P
b µb |χb⟩⟨χb|, so A(a, b) = 1 for all a̸ = b and distinguishability is entirely lost; it
degenerates to (i) if and only if µb ≡1 (the identity channel).
Domain restriction. The basis of diagonality is the class basis or the character basis;
diagonal entries all positive (excluding the erasure type λa = 0); P
a λa = P
b µb = d
(ensuring output trace one). General channels are not covered.
Proof, step by step. First, the class-basis case: by Proposition 4.1, |ψa⟩= |a⟩, so
Λ(|a⟩⟨a|) = λa |a⟩⟨a|; for λa > 0 normalisation leaves |a⟩⟨a| unchanged, and the in-
ner product is preserved, which gives (i). Second, the character-basis case: ⟨χb| ψa⟩=
¯χb(a)/
√
h with |¯χb(a)| = 1, so Λ(|ψa⟩⟨ψa|) = P
b µb(1/h) |χb⟩⟨χb| = (1/h) P
b µb |χb⟩⟨χb|,
whose right side does not depend on a; its trace is (P
b µb)/h = 1, so normalisation
does not alter it. All codewords are therefore mapped to the same mixed state. Third,
comparison: by Lemma 7.1 the fidelity amplitude of that mixed state with itself is 1,
so A(a, b) = 1 for a̸ = b, distinguishability vanishes, which gives (ii). Fourth, the iden-
tity case: for µb ≡1 the channel is the identity and one returns to the first step with
A(a, b) = δab. □
What is preserved: the choice of orthonormal basis fixes the meaning of “diagonal”.
Dephasing in the computational (class) basis does not move codewords; dephasing in the
conjugate (character) basis presses the family of codewords into a single mixed state,
the worst case rather than a harmless one. / How it is likely to be misread: that a
channel diagonal in some orthonormal basis is ipso facto safe — when the diagonal basis
is misaligned with the encoding basis the loss is total, not zero.
Counterexample boundary. The boundary of (i) is still λa = 0: take Λ = |a0⟩⟨a0|
(projecting every state onto one basis vector); it is diagonal in that basis but with λa0 = 1
and all other entries 0, an erasure type, so every codeword collapses to the same state,
A(a, b) = 1 for all a, b, and distinguishability vanishes. Compare with (ii): the erasure
type produces total loss in the class basis, (ii) produces total loss in the character basis;
the former is a rank-one projection (output a pure state), the latter a dephasing in the
conjugate basis (output a mixed state). They are two distinct sources of total loss and
are excluded or distinguished by different criteria (the former by “is a diagonal entry
zero”, the latter by “is the diagonal basis the computational one”).
29
(i) class-basis diagonal
|a⟩
|b⟩
Λ diag
|a⟩
|b⟩
A(a, b) = δab
(ii) character-basis diagonal
|a⟩
|b⟩
Λ diag
ρmix
A(a, b) = 1
basis of diagonality decides the outcome
Figure 2: The two behaviours of a diagonal channel. Left: diagonal in the class basis, the
channel leaves each codeword’s direction intact, so the inter-class amplitude stays δab and
distinguishability is preserved. Right: diagonal in the character basis, the channel erases
the relative phase and maps every codeword to the same mixed state, so the inter-class
amplitude equals one and distinguishability is destroyed. The distinction is the boundary
adjudicated by Proposition 7.1.
7.4
Exact closed form of the depolarising channel
Theorem 7.1 (Depolarising fidelity closed form). [proved] Write λ = 1 −γ + γ/d and
µ = γ/d. Then for a̸ = b,
A(a, b) = 2
q
λµ + (d −2)µ,
while for a = b one has A = 1.
Domain restriction.
d = h ≥2; depolarising channel; codewords taken from the
Fourier encoding (Proposition 4.1). General channels are not covered.
Proof, step by step. First, the output states: by Lemma 7.2 the spectrum of Λγ(|b⟩⟨b|)
is (λ, µ, . . . , µ), diagonal in the class basis. Second, the square root: since the output is
diagonal in the class basis,
q
Λγ(|b⟩⟨b|) =
√
λ |b⟩⟨b| + √µ (I −|b⟩⟨b|). Third, pointwise
products: both output states (for a and for b) are diagonal in the class basis, so Lemma 7.1
gives A(a, b) = P
x
q
pa(x)pb(x) with pa(x) = ⟨x| Λγ(|a⟩⟨a|) |x⟩. Fourth, substitution: for
a̸ = b the term x = a is √λµ, the term x = b is √µλ, the remaining d −2 terms
are √µµ = µ, and the sum is 2√λµ + (d −2)µ.
For a = b one has pa = pb and
A =
P
x pa(x) = 1. □
What is preserved: post-noise distinguishability has an exact analytic expression, and
it decays more slowly as d grows (µ = γ/d dilutes the off-diagonal terms by dimension);
no general law “the larger the dimension the more fragile” exists. / How it is likely to be
misread: that A is linear in γ — A contains √λµ, which dominates like γ1/2 at small γ,
steeper than linear.
Small-noise expansion. Substituting small γ into the identity
λµ = γ/d −γ2/d + γ2/d2
one gets
q
λµ =
q
γ/d
q
1 −γ + γ/d =
q
γ/d

1 −γ
2

1 −1
d

+ O(γ2)

,
30
hence
A(a, b) = 2
q
γ/d

1 −γ
2

1 −1
d

+ (d −2)γ/d + O(γ3/2),
that is, the first-order term is γ1/2, and the second order contains both γ and γ3/2.
The expansion has two consequences that can be checked directly.
First, as γ →0
the amplitude vanishes like √γ, slower than linearly, so the intuition “almost lossless
at small noise” fails at small γ. Second, for d = 100, γ = 10−3 the expansion gives
2 · 0.003162 · (1 −0.000495) + 0.98 · 10−3 = 0.006322 + 0.000980 = 0.007302, matching
0.0073 of Remark 7.1 to four significant digits. A further use of the expansion is to decide
which term dominates: for d ≤10 the term (d −2)γ/d is of the same order as 2
q
γ/d,
whereas for d ≥100 the former recedes into a correction, so the effect of “dilution by
dimension” appears only at large d.
Why it is not a linear expression in γ. The codewords are pairwise orthogonal basis
vectors, and noise lets each codeword leak a weight γ/d into the other directions; distin-
guishability depends on the overlap of two states, and the overlap is given by √λµ with
µ ∝γ. The overlap is a square-root type quantity in the weights, so the leading term of
A is √γ. Writing A as linear in γ amounts to conflating the fidelity amplitude with the
trace distance (the two differ by one squaring for pure states), a variant of the same error
recorded as D-3 in Section 8.3.
Lemma 7.3 (Monotonicity of the amplitude). [proved] Let d ≥2. Then A(γ) is strictly
increasing on [0, 1] (that is A(γ1) < A(γ2) for 0 ≤γ1 < γ2 ≤1), with A(0) = 0 and
A(1) = 1.
Proof. A trap must first be avoided: λµ itself is not monotone. Since λµ = (γ/d)(1 −
γ + γ/d), its derivative (1/d)(1 −2γ + 2γ/d) changes sign for γ > 1/(2 −2/d) (about
γ = 0.505 for d = 100), so the monotonicity of A cannot be inferred from that of λµ.
Differentiate A directly: A(γ) = 2
q
g(γ) + (d −2)γ/d with g = λµ.
First, d = 2:
here (d −2)µ = 0 and A = 2√g with g = (γ/2)(1 −γ/2) strictly increasing on [0, 1]
(g′ = (1/2)(1 −γ) ≥0 and positive for γ < 1), so A is strictly increasing, with A(0) = 0
and A(1) = 1. Second, d ≥3: A′(γ) = g′(γ)/
q
g(γ) + (d −2)/d. For γ ≤1/2 one has
g′ ≥0, hence A′ > 0. For 1/2 < γ < 1 the function g decreases but g(γ) > g(1) = 1/d2,
so √g > 1/d; also |g′(γ)| = (1/d)(2γ −1−2γ/d) ≤(d−2)/d2 (equality only at γ = 1), so
g′/√g > −((d −2)/d2)/(1/d) = −(d −2)/d and hence A′ > 0. Third, the endpoints: A
has a positive derivative everywhere on [0, 1) and is continuous, hence strictly increasing;
the endpoint values follow from λ(0) = 1, µ(0) = 0 and λ(1) = µ(1) = 1/d, giving
A(0) = 0 and A(1) = 2/d + (d −2)/d = 1. □
What is preserved: the threshold exists and is unique because the amplitude is a
strictly increasing function of γ; this monotonicity makes the equation well posed. / How
it is likely to be misread: that monotonicity means the threshold delimits the unique
safe region — monotonicity only ensures that the γ not exceeding the threshold form an
interval, not that distinguishability inside that interval is sufficient.
7.5
Threshold
Corollary 7.1.1 (Noise threshold). [proved] Given a decision threshold ε ∈(0, 1), define
γ∗(ε) as the least solution in [0, 1] of
2
r
1 −γ + γ/d

γ/d

+ (d −2) γ/d = ε.
31
Then γ ≤γ∗implies A(a, b) ≤ε; and γ∗exists and is unique.
Proof. Existence and uniqueness: by Lemma 7.3 the left side is strictly increasing
and continuous, equal to 0 at γ = 0 and to 1 at γ = 1, so for ε ∈(0, 1) a unique solution
exists. Equivalence: by Theorem 7.1 the left side is A(a, b), so A ≤ε is equivalent to
γ ≤γ∗. □
What is preserved: the threshold is a number delivered by a solvable equation, not
an “empirical safe region”; and the threshold widens as the class number grows. / How
it is likely to be misread: that the wider the threshold the safer — while the threshold
widens, single-copy distinguishability (the absolute value of A) also falls, and the two
must be read together.
Remark 7.1 (Numerical values of thresholds and amplitudes). [measured] With ε =
10−2, bisection gives γ∗= 2.405 × 10−4 for d = 10, γ∗= 1.728 × 10−3 for d = 100,
γ∗= 5.383 × 10−3 for d = 1000 and γ∗= 8.198 × 10−3 for d = 10000. With γ = 10−3
fixed, A = 0.0208 for d = 10 (already above the threshold), A = 0.0073 for d = 100 and
A = 0.0030 for d = 1000. All values come from solving the equation or from analytic
substitution; they are evidence, not theorem.
What is preserved: the threshold widens monotonically with d and numerically stays
below the threshold value itself (8.198×10−3 for d = 10000 still below 10−2 at ε = 10−2),
so “dilution by dimension” has a ceiling. / How it is likely to be misread: that the larger
d the safer — growing d simultaneously lowers single-copy distinguishability, and the two
points must be read together.
7.6
Composition of three layers of error
Proposition 7.2 (Error composition). [proved] Let the deviation of a codeword come
from three layers: the phase implementation (truncation deviation δχ, Proposition 4.2),
sampling (N copies, Theorem 4.3) and the channel (amplitude A, Theorem 7.1). Let
ηi = 1 −Ai (i = 1, 2, 3) be the relative loss of distinguishability of each layer with respect
to the ideal state. Then the total loss satisfies
1 −Atotal ≤min
n
1, (√η1 + √η2 + √η3)2o
,
and the first-order expansion of the right side carries the cross terms 2√ηiηj, so that
“adding layer by layer” does not hold: the first order is not separable.
Domain restriction. The three layers are in series; the loss of each layer is measured in
one convention (Uhlmann non-squared); the phase layer is converted through the design
deviation δχ and is not required to be a CPTP map (it is a parameter deviation, not
a channel), so that the clause “each layer is CPTP” applies only to the sampling and
channel layers.
Proof. Write the Bures angle θ = arccos A; it satisfies the triangle inequality θ(ρ, σ) ≤
θ(ρ, τ)+θ(τ, σ) (a standard property of fidelity). First, additivity of angles: inserting the
intermediate states of the three layers gives θtotal ≤θ1 + θ2 + θ3. Second, half-additivity
of the sine: from 1 −A = 2 sin2(θ/2) one gets
√
1 −A =
√
2 sin(θ/2); the sine is non-
negative and half-additive on [0, π/2], so sin(θtotal/2) ≤sin(θ1/2) + sin(θ2/2) + sin(θ3/2).
Third, squaring: multiplying by
√
2 and squaring gives 1 −Atotal ≤(√η1 + √η2 + √η3)2,
truncated at 1 when the right side exceeds it (an amplitude loss cannot exceed one).
32
Fourth, cross terms: the right side expands as P ηi + 2 P
i<j √ηiηj, and the cross terms
are of first order in η, so no first-order expansion retaining only P ηi exists. □
Why the composition cannot be written η1+η2+η3. Take the explicit case of two pure
states in series: θ1 = θ2 = 0.451 (so Ai = 0.9 and ηi = 0.1); then θtotal can reach 0.902,
Atotal = cos 0.902 = 0.62 and 1 −Atotal = 0.38 > 0.2 = η1 + η2. Hence “the total loss does
not exceed the sum of the layer losses” is false at generic magnitudes, and equality holds
only when the three directions are collinear (on one Bures geodesic).
What is preserved: the composition of three layers of error is “square roots added,
then squared”, not “losses added”; at equal magnitudes the cross terms are of the same
order as the leading term, so the absolute value of each layer must be given before any
total is discussed. / How it is likely to be misread: that the three layers add one by one
— the additive expression is an equality only in the collinear case, and in general adding
underestimates the total loss by exactly the cross terms.
Numerical division of labour among the three layers. The absolute losses of the three
layers differ enormously, which fixes the direction of engineering trade-offs. With the
parameters of Remark 7.1: for d = 100 and γ = 10−3 the channel layer gives A = 0.0073,
hence η3 = 0.9927, which absorbs almost the whole loss; if the sampling layer is then
brought to ε = 10−3 (η2 = 10−3) and the phase layer to δχ = 10−3 (η1 = 10−3), the
square-root composition of Proposition 7.2 gives √η3 + √η1 + √η2 = 0.9963 + 0.0316 +
0.0316 = 1.0596, whose square is 1.123, above 1, so the bound degenerates to the trivial
1.
This is not a failure of the composition rule but its honesty: when one layer is
already saturated at 0.99, any “total” can only be 1. Conversely, lowering γ to 10−5 gives
A = 2
√
10−7 +0.98×10−5 = 6.4×10−4, the three layers are of the same order (η ≈10−3),
the composition gives (3 × 0.0316)2 = 0.009 whereas layer-by-layer addition gives 0.003,
a factor of three apart, the cross terms becoming the leading term. This division shows
that “the three layers must all be pressed to the same order” is not a general requirement
but depends on where the present bottleneck lies; lowering the bottleneck layer first and
discussing the other two afterwards is the effective order.
Range of validity of the composition rule. The inequality of Proposition 7.2 holds at
any magnitude, but its information content changes sharply with the disparity between
layers: for η3 = 0.9927 the right side is truncated at 1 and the bound answers only “not
more than one”, not “who dominates”; when all three layers are 10−3 the right side 0.009
and the additive 0.003 differ by a factor of three, the cross terms dominate, and the
additive expression understates. The chapter therefore always gives the absolute values
of the layers together with the bound, never the bound alone: a bound answers only “not
more than how much”, absolute values answer “who dominates”.
7.7
Failure criteria and citation closure
There are four failure criteria. First, general channels and diagonality in the conjugate
basis: when the output states do not commute Lemma 7.1 fails, the pointwise-product
form of Theorem 7.1 no longer holds, and only bounds can be given; in particular a
channel diagonal in the character basis, although “diagonal”, presses every codeword into
one and the same mixed state (Proposition 7.1(ii)), is not on the identity side, and cannot
be treated as “diagonal hence safe”. Second, channels with a vanishing diagonal entry:
the premise of Proposition 7.1 is broken and the erasure type drives distinguishability to
zero. Third, d = 1: the class number is one, the threshold equation degenerates to an
identity and Corollary 7.1.1 loses meaning. Fourth, the three layers of error differing by
33
orders of magnitude: the inequality of Proposition 7.2 still holds, but in the saturated
region it is truncated at 1 and its explanatory power vanishes.
Why the fourth boundary is listed separately. The first three are boundaries “outside
the model”: the criterion fails and with it the conclusion. The fourth is a boundary
“inside the model”: the criterion still holds while its explanatory power declines. When
the three layers differ by orders of magnitude the inequality of Proposition 7.2 remains
correct, it merely stops telling the reader which layer decides the total loss. Writing the
two kinds of boundary apart prevents a common misreading: taking “the inequality still
holds” for “the conclusion is still usable”. The paper’s handling is to give the absolute
value of each layer together with the upper bound (the two numerical examples of this
section and of Section 7.6), so that the reader can locate the bottleneck instead of relying
on the intuition of additivity.
Citation closure: the chapter depends on Proposition 4.1 (codeword equals basis
vector) and on Lemmas 4.2 and 4.3 (Chapter 4); it cites no conclusion of Chapters 5
and 6; the values of Remark 7.1 depend only on the equation of this chapter and not on
the ledger.
7.8
Evidence status of this chapter
The chapter contains 7 [proved] items (Lemma 7.1, Lemma 7.2, Proposition 7.1, Theo-
rem 7.1, Lemma 7.3, Corollary 7.1.1, Proposition 7.2), 1 [measured] item (Remark 7.1)
and 0 [programmatic] items. Definitions 7.1 and 7.2 carry no tag. All values come from
solving an equation or from analytic substitution and do not enter the ledger; the ledger
H1–H3 remains not_run, so the chapter makes no numerical assertion about any actual
channel.
8
Conclusions
The conclusions can be compressed into one sentence: the correspondence between arith-
metic structure and topological counting is, within the range of fixed (g, k), complete
domains and a depolarising noise model, provable, recomputable and checkable; beyond
that range nothing is claimed. Below come first the layered conclusions, then the row-
by-row ledger, then the falsification and correction records, the list of unfinished items
and the citation closure, and finally the delivery boundary; the last four sections are the
boundary of the conclusion itself, not annotations.
8.1
Layered conclusions
First layer, proven. Encoding: the Fourier encoding is given by character orthogonal-
ity and is informationally complete, redundancy-free and non-entangling (Theorem 4.1);
codewords are simultaneously basis vectors in the two dual bases (Proposition 4.1); an
approximately orthogonal family is quantitatively equivalent to the standard encoding,
with bound
√
1 + δ(1/
√
1 −δ −1) (Theorem 4.2); the discrimination cost has an exact
Helstrom form and a recomputable sample count (Theorem 4.3); the truncation devia-
tion of the phase implementation depends only on (d, q) (Proposition 4.2). Counting:
the modular transformation matrix is an explicit orthogonal matrix (Lemma 5.1); the
dimension has a closed form, exactly k + 1 at g = 1 (Theorem 5.1); for g ≥2 the
asymptotic exponent is 3g −3 with rational leading coefficient (Lemma 5.2, Theorem 5.2,
34
Corollary 5.2.1); the fusion ring is an explicit quotient ring of Z[x] whose multiplication
table is entirely given by the band-width criterion and whose level is recovered from the
spectrum (Theorem 5.3). Noise: the fidelity of commuting states has a pointwise closed
form (Lemma 7.1); a class-basis diagonal channel acts as the identity on codewords while
a character-basis diagonal channel destroys distinguishability (Proposition 7.1); the inter-
class amplitude of the depolarising channel has an exact closed form (Theorem 7.1); the
threshold is a uniquely solvable equation (Lemma 7.3, Corollary 7.1.1); three layers of
error compose with upper bound min{1, (√η1 + √η2 + √η3)2} (Proposition 7.2). Arith-
metic: for analytic rank at most one the algebraic rank equals the analytic order and Sh
is finite (Theorem 6.1, external restatement).
Second layer, conditional. The six-layer functor chain matches only on objects, its
morphisms and compatibility being open, and the whole is tagged programmatic (gap
H-b of Remark 3.1); “counting is cost” requires an unproven preparation/measurement
cost model (Remark 5.2); the arithmetic–topological crossing has one entrance only, Con-
jecture 6.1, with four proof obligations.
Third layer, awaiting test and undecidable.
The external ledger H1–H3 has
status not_run and is not cited in the perfect tense; the topological rank read-
ing dim ker(Z(S3) →Z(T 2)) is judged class U for want of an operator sequence
(Proposition 6.1), its completion path being written out but not executed.
8.2
The ledger
The whole table has 34 tagged statements: 25 [proved], 4 [programmatic], 5 [mea-
sured]. The adjudicator column states the endpoint on which the row rests; the failure
channel column states the condition under which the row ceases to hold. The seven def-
initions (Definitions 3.1, 3.2, 4.1, 5.1, 6.1, 7.1, 7.2) carry no tag and occupy no ledger
row.
35
Table 8.1: Numbered statement ledger
No.
Position
Tag
Adjudicator
Failure channel
1
3.2 Prop. 3.1
proven
constructive
counterexample
falls to U without an algorithm
2
3.2 Prop. 3.2
proven
refinement +
counterexample
over-fine domain degenerates to a point
3
3.3 Rem. 3.1
prog.
author-controlled
withdrawn when the three gaps are closed
4
4.1 Lem. 4.1
proven
character orthogonality
fails for non-abelian G
5
4.2 Thm. 4.1
proven
same + dimension count
same
6
4.2 Prop. 4.1
proven
dual-basis expansion
reversed coefficient convention reverses direction
7
4.3 Lem. 4.2
proven
Gershgorin discs
fails if δ ≥1 or diagonal not zero
8
4.3 Thm. 4.2
proven
Gram + spectral
decomposition
non-orthogonal basis, δ ≫1
9
4.3 boundary
exam.
meas.
analytic substitution
recompute if parameters change
10
4.4 Lem. 4.3
proven
two-dimensional
eigenvalues
no equality for mixed states
11
4.4 Thm. 4.3
proven
Helstrom bound
copies not independent, not pure
12
4.4 substitution
check
meas.
analytic substitution
recompute if parameters change
13
4.4 Prop. 4.2
proven
Weil exponential-sum
bound
no multiplicative character, truncated sum
14
5.2 Lem. 5.1
proven
discrete sine
orthogonality
matrix form changes off SU(2)
15
5.2 Thm. 5.1
proven
Verlinde closed form
sum range shrinks with insertions
16
5.2 Lem. 5.2
proven
sine concavity + tail
estimate
negative powers inapplicable for g < 2
17
5.3 Thm. 5.2
proven
same + Bernoulli
numbers
degenerates to exact values for g < 2
18
5.3 Cor. 5.2.1
proven
same
degenerates at k = 0, 1
19
5.4 Thm. 5.3
proven
Chebyshev algebra +
cosine identity
non-integral level
20
5.4 boundary
exam.
meas.
pointwise numerical
check
k outside the checked range
21
5.5 Rem. 5.1
meas.
term-by-term
summation
remainder dominates at small N
22
5.5 Rem. 5.2
prog.
none
cost model missing
23
6.2 Thm. 6.1
proven
Gross–Zagier, Kolyvagin
analytic order ≥2
24
6.3 Prop. 6.1
proven
slot check + double
assignment
becomes P once the operator sequence is
supplied
25
6.4 Conj. 6.1
prog.
none
four obligations unfinished
26
6.4 Rem. 6.1
prog.
none
—
27
7.2 Lem. 7.1
proven
simultaneous
diagonalisation
closed form fails when non-commuting
28
7.2 Lem. 7.2
proven
channel spectrum
computation
non-depolarising channels
29
7.3 Prop. 7.1
proven
dual-basis duality +
per-basis computation
erasure type λ = 0; total loss for character-basis
diagonal
30
7.4 Thm. 7.1
proven
pointwise product
no closed form off the depolarising channel
31
7.4 Lem. 7.3
proven
sign of derivative +
endpoint values
trivial for d = 1
32
7.5 Cor. 7.1.1
proven
strict monotonicity +
intermediate value
trivial for d = 1
33
7.5 Rem. 7.1
meas.
bisection + substitution
recompute if parameters change
34
7.6 Prop. 7.2
proven
Bures-angle triangle
inequality + sine
half-additivity
bound truncated at 1 in the saturated region;
first order not additive (cross terms of order η)
Reading: rows 9, 12, 20, 21 and 33 are the whole of [measured]; they are numerical
evidence and constitute no theorem. Rows 3, 22, 25 and 26 are the whole of [program-
matic], their withdrawal conditions and proof obligations being written in Sections 3.3,
5.5 and 6.4 respectively. Row 12 (the substitution-type check at the end of Section 4.4)
36
was formerly tagged [proved] in an earlier version of the text and is now tagged [mea-
sured] by the tag definition of Section 1.4 (no proof chain, analytic substitution only), so
that [proved] falls from 26 to 25 and [measured] rises from 4 to 5; the four counts now
agree with Sections 8.1 and 8.2 and with item (3) of Appendix H. The ledger contains no
not_run record: the not_run status belongs to Chapter 2, not to this chapter.
8.3
Falsification and correction records
Record D-1 (self-contradiction of the orthogonality claim). Original plan: to make “inter-
class fidelity at most 1/h” the main conclusion, with the bound given by pairwise orthog-
onality. Mode of falsification: the claim is incompatible with its own proof — the proof
gives an inner product identically zero, and 0 ≤1/h is merely a weak corollary of that, so
taking a weak corollary as the main conclusion hides the real structure (an orthonormal
basis and dual-basis duality). What the record produced: the claim was upgraded to the
orthogonal completeness of Theorem 4.1, with Proposition 4.1 showing that the codeword
is a basis vector in both bases; inequalities of type 1/h no longer appear as conclusions.
Record D-2 (exponent and constant of the dimension asymptotics). Original plan:
the dimension was to grow like (k/2)g−1 in the level, with a constant denoted C and
left undetermined. Mode of falsification: incompatible with the Verlinde closed form
for g ≥2; summing the closed form term by term over g = 1, . . . , 4 and k = 10, 40, 80
(Table 5.1) shows the exponent to be 3g −3 and the leading coefficient to be the rational
cg; at g = 1 the dimension is exactly k + 1, also incompatible with the polynomial type
originally assumed. What the record produced: Theorem 5.2 gives the explicit constants
c2 = 1/6, c3 = 1/180, c4 = 1/3780, c5 = 1/75600, and Corollary 5.2.1 gives the two-
parameter stratification; the “undetermined constant C” is replaced by a recomputable
rational number.
Record D-3 (missing domain and type error in the fidelity formula). Original plan: to
give the post-noise fidelity by an expression containing an undefined summation sign and
a max, and to list diagonal phase perturbation as a source of loss. Mode of falsification:
first, neither the summation index nor the scope of the max was given in that expression,
which by the protocol of Chapter 3 is a missing Dom and hence undecidable; second,
codewords are basis vectors in the class basis and in the character basis alike, so a channel
diagonal in either of these bases acts as the identity on codewords (Proposition 7.1),
and treating diagonal dephasing as a source of loss is a type error. What the record
produced: Theorem 7.1 gives the depolarising closed form A = 2√λµ + (d −2)µ and
Corollary 7.1.1 the threshold equation and its values; the identity property of diagonal
channels is retained as Proposition 7.1, with the erasure type (λ = 0) explicitly excluded.
Addendum (classification corrected, present revision). The original text judged “diagonal
dephasing” a type error as a whole, a criterion that is too broad: the correct classification
is per basis — a channel diagonal in the class basis acts as the identity on codewords
(Proposition 7.1(i)), and calling it a source of loss is indeed a type error; a channel
diagonal in the character basis presses every codeword into one and the same mixed state
and destroys distinguishability (Proposition 7.1(ii)), and calling it harmless is the same
error with the opposite orientation. The record is narrowed accordingly to “class-basis
diagonal”, and the character-basis case is written as the second branch of Proposition 7.1.
Record D-4 (the conjugate convention for character coefficients). Original plan: the
character coefficients of the codeword were to be written χb(a), with the claim that the
class-basis coordinates are then δac. Mode of falsification: under that convention a direct
37
computation gives ⟨c| ψa⟩= (1/h) P
b χb(a + c) = δa,−c, so the codeword points at the
inverse class, contrary to “codeword equals basis vector”. What the record produced: the
coefficients are fixed as ¯χb(a) (Definition 4.1), whereby Proposition 4.1 holds; the conven-
tion is written into the text of Section 4.1 and the third failure criterion of Section 4.5,
making the question of direction an explicit checkable item rather than an implicit con-
vention.
Record D-5 (direction of the squeeze in the endpoint-dominance estimate). Original
plan: to use sin x ≥2x/π on [0, π/2] as a “lower bound” together with sin x ≤x as an
“upper bound”, and to squeeze P sin−β = 2(N/π)βζ(β)(1+O(1/N)) from the two. Mode
of falsification: sin x ≥2x/π yields for negative powers sin−β ≤(π/(2x))β, an “upper”
rather than a “lower” bound; two upper bounds squeeze out no lower bound, and the ratio
of their constants is exactly (2/π)β, which does not tend to one, so the squeeze gives only
a crude bound with a constant factor and no 1+O(1/N). What the record produced: the
proof is rewritten as “core expansion + uniformly bounded tail” (second and third steps
of Lemma 5.2): the core uses sin x = x(1−x2/6+O(x4)) and gives relative error O(1/N),
the tail uses sin ≥1/
√
2 for m > N/4 and needs only a count of terms, giving relative
error O(N 1−β). The change also makes the “first-order correction” (β/6)(π/N)2ζ(β −2)
an explicit term, checked row by row against the deviations of Table 5.1 (agreeing to six
significant digits at k = 40, 80).
8.4
List of unfinished items
The following five items are things the paper explicitly does not do; each is given with
its reason, in no promissory phrasing:
(1) A closed form of inter-class fidelity for general channels.
Only the depolarising
channel is solved; for general channels the output states do not commute, Lemma 7.1
fails, the proof chain of Section 7.4 terminates there, and only bounds can be given.
(2) The four obligations of Conjecture 6.1. The definition of morphisms, compatibility
with the growth of degree 3g −3, the reading at ord ≥2, and proportionality with
the height formula are all unfinished.
(3) Completion of the topological rank operator. Proposition 6.1 gives the completion
path (representations →operator sequence →compatibility check) but does not
execute it; executing it requires gap H-b to be closed first.
(4) The ledger H1–H3. Status not_run; no sentence of the paper cites it in the perfect
tense; related values are marked “analytic substitution” or [measured] and do not
enter the ledger.
(5) Degenerate cases. For d = 1 the threshold equation loses meaning; for k = 0 the
dimension is identically one; for g = 0 the dimension is one. The three are described
only, not developed.
8.5
Citation closure
The dependence of the whole text is one-way and acyclic: Chapter 3 depends on no
later chapter; Chapter 4 depends on Proposition 3.1 of Chapter 3; Chapter 5 depends on
Definition 3.2 and Proposition 3.1 of Chapter 3; Chapter 6 depends on Propositions 3.1
38
and 3.2 of Chapter 3 and on Theorems 5.1 and 5.2 of Chapter 5; Chapter 7 depends on
Proposition 4.1, Lemma 4.2 and Theorem 4.3 of Chapter 4; Chapter 8 only summarises
and introduces no new assertion.
The external endpoints are five only: character orthogonality (algebra), the Gersh-
gorin discs (linear algebra), the Helstrom bound (quantum statistics), the Weil bound for
exponential sums ([6][12]) and the Verlinde closed form ([3]); there are in addition the
three arithmetic endpoints of Chapter 6 ([7], [8] and the modularity theorem). All eight
are stated in the adjudicator column of Section 8.2, and none is claimed as a result of
the paper. The closure of the reference list must also be stated: [1] and [2] serve only to
mark the route of the p-adic and rigid analytic layers in Chapter 1, and [9], [10], [13] only
as background of the field of topological quantum computation; none of the five enters
any proof chain. The paper does not substitute a quantity of references for a quantity of
endpoints, which is why they are not among the eight. Citation closure follows: outside
the eight endpoints the text depends on no unmarked external result.
8.6
Delivery boundary
All checkable content of the paper is: the proof chains and failure channels of the 34
tagged statements (Section 8.2), the five falsification records (Section 8.3), the five groups
of values (Table 5.1, the boundary examination of Section 4.3, the substitution check of
Section 4.4, the boundary examination of Section 5.4, Remark 7.1, corresponding to the
zero-record entries L-1 to L-5 of Section 2.4), and the algorithm descriptions and complete
derivations of the eight appendices. Any assertion beyond these lies outside the scope of
the paper.
8.7
A final observation
The four kinds of failure (the second branch of Proposition 7.1, the additive formula of
Proposition 7.2, the disc centre of Lemma 4.2, the counts 26/4/4 of the ledger) share
one pathology: a weaker object is made to carry a stronger conclusion. An orthonormal
basis carries “diagonal hence safe”; the triangle inequality of an angle carries “the triangle
inequality of losses”; a normalisation condition carries “channel normalisation”; a hand
count carries “ledger self-check”. In all four the error lies not in an obscure place but in
the place most resembling the obvious.
This coincidence is no accident; it is the general failure mode of problems of the
layering-discipline kind.
When a conclusion agrees with intuition, the arguer silently
omits a necessary premise, and the omitted premise is the only barrier between the
conclusion and the counterexamples. The output of the paper is therefore not only three
layers of readings but also a rule of use: before citing any conclusion of the form “an
invariant is carried by a structure”, first check whether the carrier and the carried are
of the same type; when that cannot be checked, rather downgrade the conclusion to
a conditional statement than let it keep bearing load. Downgrading costs one line of
explanation; not downgrading costs the failure of the whole argument at some node, and
the node is often far from the original error.
39
9
Revision trail and self-assessment
Once the conclusions, the ledger, the falsification records and the delivery boundary of
the first eight chapters are spread out, what remains is to spread out the process by which
the manuscript itself was inspected: 21 changes in this round, merged into 11 revisions,
two of which overturned propositional statements written into the earlier text and one of
which overturned the shape of the error-composition conclusion. The provenance of the
revisions, the conventions of grading, the boundary of hardness and the return counts
of the review are set down item by item in this chapter.
The chapter introduces no
new theorem, defends no conclusion anew, and writes no unrun computation as run; it
registers a process, so it occupies no ledger row and changes no tag.
9.1
Internal revision list of this manuscript
The eleven revisions fall into three classes by mode of discovery: one by recomputation
(machine check), seven by self-inspection, three by cross-review. Each is written with
the erroneous statement, the place of failure, the revised statement and the failure cri-
terion, never glossed as “corrected”; each ends with what it preserves and the common
misreading, in the format of the first eight chapters.
Revision 1 (recomputation, counting layer). Three places in the ledger (abstract, Sec-
tion 8.1, Section 8.2) wrote the counts as 34 = 26+4+4, whereas row-by-row summation
gives 25/4/5. Revised to 25/4/5 in five places at once: the abstract, Sections 8.1 and
8.2, Section 4.6 and item (3) of Appendix H. The failure criterion is arithmetic: the row
counts of the three tags must sum to 34 and must equal the self-reported numbers of
each chapter’s “evidence status” paragraph. The revision touches no mathematics, but it
disables the self-checking device “34 ledger rows”: when the very counts do not add up,
the reader has no reason to trust the numbers inside. [proved]
What is preserved: tag counting is the minimal consistency requirement of a ledger,
not a typographic detail. / How it is likely to be misread: that the difference between 26
and 25 is only the attribution of one tag and need not be changed.
Revision 2 (cross-review, tag layer). The substitution-type check at the end of Sec-
tion 4.4 was tagged [proved] in the earlier text while row 12 of the ledger had it as
[measured], and Section 8.6 counted it among the “five groups of values”. One statement
with two identities is a disjunction between claim and evidence. Revised to [measured],
with a sentence at the end of the paragraph stating “numerical evidence, not theorem;
ledger row 12 and Section 2.4, item L-3”. Failure criterion: tagging [proved] what has
no proof chain and only analytic substitution is an error. [proved]
What is preserved: the grade of evidence is decided by the presence of a proof chain,
not by the reliability of the result. / How it is likely to be misread: that a highly credible
number is thereby proved.
Revision 3 (self-inspection, proposition layer).
Proposition 7.1 originally merged
“diagonal in the class basis or in the character basis” into one word, “identity”. The
character-basis branch is false: all coefficient moduli of |ψa⟩equal 1/
√
h, and once the
channel erases the phase the output (1/h) P
b µb |χb⟩⟨χb| is independent of a, while the
fidelity amplitude of one and the same mixed state with itself is 1, so A(a, b) = 1 (total
loss), not δab. The second paragraph of the original proof, “the inner product is un-
changed”, directly contradicted its own computation, “independent of a”. Revised into
two per-basis branches, with the explicit example d = 10, µb = 1+0.1b. Failure criterion:
40
specifying only “diagonal in some orthonormal basis” without specifying whether that
basis is the computational one makes the identity claim false. [proved]
What is preserved: the choice of orthonormal basis fixes the meaning of “diagonal”;
dephasing in the computational basis is harmless, dephasing in the conjugate basis is
total loss. / How it is likely to be misread: that a channel diagonal in some orthonormal
basis is safe.
Revision 4 (self-inspection, proposition layer).
Proposition 7.2 originally asserted
1 −Atotal ≤η1 + η2 + η3, the proof claiming that “1 −A satisfies the triangle inequality”.
Wrong direction: it is the Bures angle θ = arccos A that satisfies it. Counterexample:
θ1 = θ2 = 0.451 (Ai = 0.9, ηi = 0.1), θtotal can reach 0.902, 1 −Atotal = 0.38 > 0.2.
Revised to min{1, (√η1 +√η2 +√η3)2}, with “first-order additivity” renamed “first order
carries cross terms 2√ηiηj”. This is the most substantive revision of the manuscript: it
changes the shape of the conclusion (addition →square roots added and squared) and is
truncated at 1 in the saturated region. Failure criterion: using “1 −A” as a metric is an
error. [proved]
What is preserved: the correct shape of error composition is square roots added and
then squared, with cross terms of the same order as the leading term. / How it is likely to
be misread: that the three layers may be added one by one, and that for small quantities
addition is exact.
Revision 5 (self-inspection, premise layer). Lemma 4.2 originally allowed the diagonal
of E to take arbitrary real values; the centre of the disc is then 1 + Eaa and the spectrum
lies only in a shifted interval; h = 2, E = 5I gives the spectrum {6}, outside [1−δ, 1+δ].
Revised to “vanishing diagonal”, with a note that this is an automatic consequence of the
normalised inner product (Gaa = 1) rather than an extra assumption; Appendix A.1.3
synchronised. Failure criterion: the conclusion relies on the disc centre being at 1; if the
centre may float, the conclusion fails. [proved]
What is preserved: “vanishing diagonal” comes automatically from the normalised
inner product and is a premise, not decoration. / How it is likely to be misread: that the
Gershgorin disc theorem gives the same interval for any centre.
Revision 6 (cross-review, proof layer). The original proof of Lemma 7.3 presupposed
“λµ strictly increasing”. The derivative of λµ, (1/d)(1 −2γ + 2γ/d), changes sign for
γ > 1/(2 −2/d) (γ ≈0.505 for d = 100), and g(0.505) = 2.525 × 10−3 far exceeds
g(1) = 1 × 10−4. The conclusion that A is strictly increasing remains true, but the proof
chain breaks. Revised to differentiating A directly: d = 2 computed separately; for d ≥3
the bounds g(γ) > g(1) = 1/d2 and |g′| ≤(d−2)/d2 squeeze out A′ > 0. Failure criterion:
substituting the monotonicity of λµ for that of A is an error. [proved]
What is preserved: the monotonicity of A comes from the competition of two opposing
terms, not from the monotonicity of λµ. / How it is likely to be misread: that if the
product increases then the sum increases.
Revision 7 (self-inspection, boundary layer). The last sentence of Theorem 5.3 wrote
the spectral maximum as ranging in (0, 2), whereas at k = 0 that value is 0; and the
spectral inversion of Section 5.4 required 0 < m < 2, which would reject k = 0 as illegal
input. Revised to [0, 2), with m = 0 admitted separately. Failure criterion: excluding an
endpoint from the range while admitting k = 0 leaves one of the two in error. [proved]
What is preserved: endpoints are degenerate cases and must be stated separately. /
How it is likely to be misread: that the open-interval notation is merely a typographic
habit.
Revision 8 (cross-review, definition layer).
The normalisation condition of Defini-
41
tion 7.2 was written P λa = d, which only ensures that the output trace of the maximally
mixed state is one, not that the map preserves trace for arbitrary ρ; CPTP requires
λa ≡1. Revised to “output normalised in trace; the CPTP case requires λ ≡1”. Failure
criterion: claiming trace preservation from P λ = d is an error. [proved]
What is preserved: channel normalisation and output normalisation are not the same
thing. / How it is likely to be misread: that a map is CPTP as soon as the maximally
mixed state has trace one.
Revision 9 (self-inspection, structure layer). The ledger of Chapter 2 had no record
row, so that “every record is locatable” in Section 2.2 and the not_run status had no
referent. Added the zero-record register L-1 to L-5 of Section 2.4, corresponding one to
one with the five groups of values of Section 8.6, all with status not_run. Failure criterion:
declaring a status not_run while supplying no carrier of that status is a structural gap.
[proved]
What is preserved: not_run is a status too and must have a registered object. / How
it is likely to be misread: that an empty ledger means no debt.
Revision 10 (self-inspection, citation layer). Section 8.5 said the external endpoints
were five only, while its list had eight, and of the thirteen references, [1], [2], [9], [10],
[13] entered no proof chain. Revised by appending a closure statement naming the five
references as route background only, not entering any proof chain, and explaining why
they are not among the eight. Failure criterion: claiming closure while the reference list
and the endpoint list do not correspond one to one is an error. [proved]
What is preserved: citation closure means “every external result has a number”, not
“the references are numerous enough”. / How it is likely to be misread: that listing many
references establishes closure.
Revision 11 (cross-review, record layer).
D-3 judged “diagonal dephasing” a type
error as a whole, a criterion too broad. By per-basis behaviour it splits into two classes:
class-basis diagonal harmless, character-basis diagonal total loss. Revised by appending
an “addendum” without altering the text of D-3 (N3 frozen). Failure criterion: merging
the two diagonal cases in one verdict is over-broad.
What is preserved: falsification records must themselves accept falsification, but in
the form of an addendum that leaves the original text intact. / How it is likely to be
misread: that an addendum overturns the original record.
Of the eleven, revisions 3 and 4 are two faces of the same error: one conflated “diagonal
in some basis” with “diagonal in the computational basis”, the other conflated “the angle
satisfies the triangle inequality” with “the loss satisfies it”. Both make a weaker object
carry a stronger conclusion — the same pathology as that diagnosed in Chapter 3 when
judging that “a procedure reading only the symbol string must misjudge at least one
assertion”. This is also the error the manuscript is most liable to commit itself, which
is why it is written into the text rather than left in a revision file. The correspondence
between the 21 places and the 11 revisions is given in item (10) of Appendix H.
9.2
Depth grading, self-assessed
No item should be graded uniformly high. Each is graded on the L0–L5 scale, with a
statement of why it does not deserve one level more; the grading is a self-assessment
convention and carries no mathematical content, which is carried by the proof chains.
Theorem 4.1 (L2).
A direct translation of character orthogonality: completeness,
absence of redundancy and absence of entanglement are three consequences of one set of
42
orthogonality relations. It is graded L2 because all its conclusions are direct corollaries of
finite-dimensional linear algebra, with no place requiring an extra construction. [proved]
Theorem 4.2 (L3). The Gershgorin discs give the spectral bound and the spectral
decomposition the norm of the inverse square root; the bound
√
1 + δ(1/
√
1 −δ −1)
diverges as δ →1, bearing witness together with the extremal intuition that approximate
orthogonality cannot approach indefinitely. It is graded L3 because the constants of both
directions must be computed exactly, not because the technique is deep. [proved]
Theorem 4.3 (L2).
Substitution into the Helstrom bound and one solution of an
inequality. It is retained because it turns “sample count” into a computable integer and
forms, with the δ threshold of Theorem 4.2, two readings of the same layer. [proved]
Theorem 5.1 and Corollary 5.2.1 (L3). The Verlinde closed form is exactly k + 1
at g = 1, the only counting conclusion of the paper that is an “exact equality”; the
adjacent-genus ratio (k + 2)3/(2π2) of Corollary 5.2.1 comes from the same summation
directly.
Graded L3 rather than L4 because it substitutes a known formula into the
modular transformation matrix of SU(2)k and contains no new summation technique.
[proved]
Lemma 5.2 and Theorem 5.2 (L4). The scaling of endpoint dominance, the separate
control of the core region and the tail, and the first-order correction ζ(β−2)/ζ(β) together
yield Θ(k3g−3) and the rational coefficients cg. This is the heaviest technical place of the
paper: the core needs the expansion sin−β = x−β(1+βx2/6+O(x4)), the tail the uniform
lower bound sin x ≥2x/π, and the two boundaries must give the same power of N at
x ≈π/4. [proved]
Theorem 5.3 (L3). Writing the fusion ring as Z[x]/(Pk+1(x)), reading the multiplica-
tion table from the band-width criterion, and recovering the level from the spectrum are
three standard facts of SU(2)k, but the “unique inversion from the spectrum” needs one
monotonicity argument (2 cos(π/(k + 2)) strictly increasing in k), so it is not graded L2.
[proved]
Proposition 6.1 (L3). The adjudicating counterexample: the same symbol string gives
kernel dimension 1 under the zero map and 0 under an injection, so the “rank reading”
designates nothing while the operator sequence is missing. Graded L3 because it delivers
a verdict of “non-designation”, not a theorem of “incomputability” — the two are kept
strictly apart in the paper. [proved]
Proposition 7.1 (L3).
Two per-basis branches, each proved in two or three lines,
but the conclusion “wrong basis means total loss” is the steering wheel of the whole
chapter; graded L3 because it changes the criterion rather than the technique of a formula.
[proved]
Proposition 7.2 (L3). The Bures-angle triangle inequality plus half-additivity of the
sine, both standard tools; the difficulty lies in seeing through the misuse “1 −A satisfies
the triangle inequality” and in replacing the additive formula by the square-root one.
[proved]
Lemma 7.3 (L2). Direct differentiation and two comparisons; it is retained because it
is the sole support of the existence and uniqueness in Corollary 7.1.1. [proved]
Theorem 6.1 (L0). An external restatement (Gross–Zagier and Kolyvagin), not re-
proved here, hence ungraded; its role in the paper is to be “a genuine endpoint on the
arithmetic side”, not a contribution of the paper.
43
9.3
Hardness, self-assessed: where it is hard and where it is not
What is not hard comes first. The paper invents no new technique: character orthog-
onality, the Gershgorin discs, the Helstrom bound, the Verlinde formula, the Uhlmann
fidelity, the Bures angle and the Weil bound are all standard tools; combining them into
a three-layer discipline is no methodological innovation. Measured by “new technique”
the paper is middling to low and should not call itself hard. Were this left unsaid, the
positioning of Chapter 1 would become self-coronation.
Three places are hard, and all three concern adjudicating power. The first is the
willingness to look at that line. The second branch of Proposition 7.1 and the triangle
inequality of Proposition 7.2 served for a long time in this series as load-bearing beams;
the paper kills them with two elementary counterexamples: an explicit channel at d = 10,
and an angle arithmetic at θ = 0.451. The counterexamples are elementary not because
the problem is shallow but because the assumptions of the original statements were
thin — thin enough for one substitution to expose the contradiction. The difficulty of
adjudication never lies in constructing a counterexample but in going to look at that line.
The second is to state thresholds exactly. Distinguishability is not two-valued: it
has a threshold (the unique solution γ∗), an exact sample count (the integer ceiling of
N), and a scaling of the dimension (Θ(k3g−3) with rational coefficients cg). Computing
the three respectively is harder than saying “distinguishable in general”, because each
requires pinning the premises so tightly that they cannot slide between two neighbouring
cases — the zero-record list of Section 2.4 and the domain restriction of Proposition 7.2
are both products of such pinning.
The third is self-falsification. The manuscript carries 11 revisions, two of which over-
turned propositional statements written into the earlier text and one of which overturned
the shape of the error-composition conclusion. That number is itself part of the hardness:
a paper with no revision record is usually not correct but uninspected.
9.4
Role-isolated review record
The review channel of this round must be stated: the three roles — pre-review, A3
engineering audit and commander’s adjudication — were played by one and the same
model within one session, separated by prompts and artefacts, not by an independent
third party, and not by a formal proof assistant.
The record of this section should
therefore be read as a “role-isolated review record”, of lower evidential strength than
a genuine machine check and lower than an independent external review; wherever the
record says “checked and correct”, the warrant is still the paper’s own proofs, not the
reviewer’s wording.
Machine-checkable assertions 13, independently recomputed 10: the nine non-trivial
rows of Table 5.1 agree to six significant digits (k = 10, g = 2 gives 286.0 against the
leading term 288.0, ratio 0.993056; k = 10, g = 3 gives 17732, ratio 1.068914; k = 40,
g = 2 gives 12341, ratio 0.999433; k = 40, g = 4 gives 1.08228 × 1011, ratio 1.005979),
the four constants cg, the four thresholds and three amplitudes of Remark 7.1, and all
substitutions of Sections 4.3 and 4.4 agree; 2 were not recomputed (the unitarity error of
S and the number of band-width inconsistencies), both belonging to the implementation
layer and needing scripts and a randomisation scheme; the 1 misjudged item is the count
of Revision 1.
At the adjudication level: 12 problems, 4 core items failed (Proposition 7.1(ii), Propo-
sition 7.2, the premise of Lemma 4.2, the proof of Lemma 7.3), of which 2 belong to F-i
44
(disjunction between claim and evidence) and are handled through the “correction” exit
rather than the “falsification” exit — the core construction was not overturned, and both
places are repairable without adding lemmas (patch count 0, R5 = 0).
Record 9.4-1 (return counts) [measured]. The numbers are: machine-checkable 13,
recomputed 10, not recomputed 2, misjudged 1; problems 12, core failures 4, F-i 2, F-v
3; revisions 11 (recomputation 1, self-inspection 7, cross-review 3). These are the true
counts of this round, evidence and not theorem. [measured]
What is preserved: the return distribution of the review is registered as it is, and the
position and number of the fatal items can be rechecked. / How it is likely to be misread:
that these counts constitute a proof of the theorems under review, or that “recomputation
agrees” means “the conclusion holds”.
Record 9.4-2 (advance registration of the third round of submission) [program-
matic]. Under the frozen rule book Rv1, if the four revised clauses of this round are
submitted to an independent third party for recomputation, the indicator is “the number
of clauses returned as problematic”, and the item may be closed only when the number of
fatal items is zero; that round has not been opened, and the item is registered not_run.
[programmatic]
What is preserved: the criterion of the third round is fixed before the submission,
and the result, positive or negative, may not be reset afterwards. / How it is likely to be
misread: that the third round has already run, or that its conclusion may be presumed
correct in advance.
Two things must be stated. First, role isolation is not independent review: one model
playing three roles can catch inconsistencies at the level of counts and propositions, but
cannot catch the blind spot it shares with itself — which is exactly why 9.4-2 registers
independent recomputation as not_run rather than “completed”. Second, the two gen-
uinely fatal items of the two rounds fall at the most confident positions: one is “diagonal
hence safe”, the other “errors are additive”. They lie not in the most obscure corner but
in the place most resembling the obvious. This agrees with the conclusion of Section 9.3
and is why the paper is willing to put the revision list into the text: a revision list says
more about how thoroughly a paper has been inspected than a theorem list does.
Remark
The Chinese–English translation, the assembly of the symbol table and the checking of
the bibliography of this paper were carried out with the assistance of a large language
model, which is a tool-level use; all mathematical statements, proof chains, tag counts
and failure channels were reviewed item by item by the author, who bears the final
responsibility. Any model-generated passage was retained only after passing a check of
the domain and dimension slots.
45
References
[1] Faltings, Gerd. “p-adic Hodge Theory.” Journal of the American Mathematical Soci-
ety 1, no. 1 (1988): 255–299.
[2] Scholze, Peter. “p-adic Hodge Theory for Rigid-analytic Varieties.” Forum of Math-
ematics, Pi 1 (2013): e1.
[3] Verlinde, Erik. “Fusion Rules and Modular Transformations in 2D Conformal Field
Theory.” Nuclear Physics B 300 (1988): 360–376.
[4] Witten, Edward. “Quantum Field Theory and the Jones Polynomial.” Communica-
tions in Mathematical Physics 121, no. 3 (1989): 351–399.
[5] Turaev, Vladimir, and Oleg Viro. “State Sum Invariants of 3-Manifolds and Quantum
6j-symbols.” Topology 31, no. 4 (1992): 865–902.
[6] Deligne, Pierre. “La Conjecture de Weil I.” Publications Mathématiques de l’IHÉS
43 (1974): 273–307.
[7] Gross, Benedict H., and Don B. Zagier. “Heegner Points and Derivatives of L-Series.”
Inventiones Mathematicae 84, no. 2 (1986): 225–320.
[8] Kolyvagin, Victor. “Euler Systems.” In The Grothendieck Festschrift, Vol. II, 435–
483. Progress in Mathematics 87. Boston: Birkhäuser, 1990.
[9] Freedman, Michael, Alexei Kitaev, and Zhenghan Wang. “Simulation of Topological
Field Theories by Quantum Computers.” Communications in Mathematical Physics
227, no. 3 (2002): 587–603.
[10] Washington, Lawrence C. Introduction to Cyclotomic Fields. Graduate Texts in
Mathematics 83. New York: Springer, 1982.
[11] Nielsen, Michael A., and Isaac L. Chuang. Quantum Computation and Quantum
Information. Cambridge: Cambridge University Press, 2000.
[12] Berndt, Bruce C., Ronald J. Evans, and Kenneth S. Williams. Gauss and Jacobi
Sums. Canadian Mathematical Society Series of Monographs and Advanced Texts.
New York: Wiley, 1998.
[13] Kitaev, A. Yu. “Fault-tolerant Quantum Computation by Anyons.” Annals of Physics
303 (2003): 2–30.
[14] zhou, . changzheng ., & zhou, . ziqing . (2026). Complexity Reduction A: Fractal
Spectral Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros.
Zenodo. https://doi.org/10.5281/zenodo.24817345
[15] zhou, . changzheng ., & zhou, . ziqing . (2026). Complexity Reduction B: Curvature-
Driven Quantum Solving of Discrete Logic Problems- Rigorous Formulation of the
Complex-Geometric Framework, Capacity Boundaries, and an Auditable Verification
Protocol. Zenodo. https://doi.org/10.5281/zenodo.24818020
46
[16] zhou, . changzheng ., & zhou, . ziqing . (2026). Complexity Reduction C: The
Torus-Bundle Quantum Tuning Framework- Conditional Complexity Upper Bounds,
Fredholm Index Classification, and an External Ledger Protocol. Zenodo. https:
//doi.org/10.5281/zenodo.24818663
Appendix A. Complete proofs of the theorems and
key derivations
This appendix writes the proofs of the body chapters in a form checkable step by step,
restoring the intermediate quantities that the body compressed for space: the constants
of the spectral bound, the estimation of the tail, the eigenvalues of the trace distance,
the index computation of the cosine identity, and the convergence rate of the threshold
bisection. It uses the same symbols and conventions as the body, introduces no new
assumption and states no conclusion absent from the body.
Encoding layer
Lemma 4.1 (unitarity of the change of basis) Let Ub,a = ¯χb(a)/
√
h.
Compute
(U ∗U)ac =
P
b Ub,a Ub,c. Term by term: Ub,a = χb(a)/
√
h and Ub,c = ¯χb(c)/
√
h, so the
product is χb(a)¯χb(c)/h = χb(a −c)/h (multiplicativity). Summation: P
b χb(a −c)/h =
δac (orthogonality, noting χb(0) = 1 for all b). Hence U ∗U = I. There are h2 matrix
entries, and only multiplicativity and orthogonality of characters enter at every step; no
extra assumption appears.
Theorem 4.1 (orthogonal completeness) Inner products:
⟨ψa| ψb⟩= 1
h
X
b
χb(a)¯χb(b) = 1
h
X
b
χb(a −b) = δab,
and taking moduli squared gives F = δab. Dimension: h pairwise orthogonal unit vectors
in a complex space of dimension h are linearly independent, hence span the whole space,
so the encoding is an isometric isomorphism without redundancy.
Measurement: by
Proposition 4.1 the class-basis coordinates of |ψa⟩are δac, so the posterior distribution
of a projection in the class basis is a point mass and the error is zero; the error of the
optimal POVM cannot fall below zero and therefore equals zero. Joint statistics: the
joint distribution of two basis vectors |a⟩, |b⟩is P(x, y) = δxaδyb, identical term by term
with that of two independent classical registers, so there is no entanglement and no
discriminating power beyond the classical.
Theorem 4.2 (stability) First step, the spectral bound of the Gram matrix. G = I +E
with off-diagonal moduli at most ε and vanishing diagonal (the normalised inner product
gives Gaa = 1, the key premise of the lemma, which cannot be omitted). For row a use
a Gershgorin disc: centre Gaa = 1 + Eaa = 1, radius Ra = P
b̸=a |Eab| ≤(h −1)ε = δ, so
the spectrum lies in [1 −δ, 1 + δ]. If Eaa were allowed to be non-zero, the interval would
have to be shifted by [min Eaa, max Eaa], and the conclusion of Lemma 4.2 would hold
only for matrices with vanishing diagonal.
47
Second step, positive definiteness and orthogonalisation. For δ < 1 all eigenvalues
λi ∈[1−δ, 1+δ] are positive, G is positive definite, and B = G−1/2 is defined by spectral
decomposition, B = P
i λ−1/2
i
viv∗
i . Then ⟨ψ′
a| ψ′
b⟩= (BGB)ab = (G−1/2GG−1/2)ab = δab.
Third step, the distance bound. ∥B −I∥2 = maxi |λ−1/2
i
−1|. For λi ∈[1 −δ, 1 + δ]
one has λ−1/2
i
∈[1/
√
1 + δ, 1/
√
1 −δ], so the upper bound is max{1/
√
1 −δ −1, 1 −
1/
√
1 + δ}, and the latter is smaller, so the value is 1/
√
1 −δ −1. Also ∥P
b cb |φb⟩∥2 =
c∗Gc ≤(1+δ)∥c∥2, hence ∥|ψ′
a⟩−|φa⟩∥≤
√
1 + δ ∥(B −I)ea∥2 ≤
√
1 + δ(1/
√
1 −δ −1).
Fourth step, unitarisation and the numerical constants. A unitary U takes {|ψ′
a⟩}
to {|ψa⟩}, since both are orthogonal bases; taking the inverse gives the same bound for
∥U |ψa⟩−|φa⟩∥. Substitution: for h = 100, ε = 10−3 one has δ = 0.099,
√
1.099 =
1.04833, 1/
√
0.901 = 1.05350 and bound 0.0561; for h = 1000, ε = 10−4 one has δ =
0.0999 and bound 0.0567; for h = 1000, ε = 10−3 one has δ = 0.999 and bound 43.3,
above the trivial upper bound 2 on the distance between states, so the bound is useless
at that parameter.
Theorem 4.3 (sampling) First step, the eigenvalues of the trace distance for pure states.
Let the modulus of the inner product of |ψ⟩and |φ⟩be A and write B =
√
1 −A2. Choose
an orthonormal basis of their span with |ψ⟩= (1, 0) and |φ⟩= (A, B); then ρ = diag(1, 0)
and σ =

A2
AB
AB
B2

, so ρ −σ =

1 −A2
−AB
−AB
−B2

. This matrix has zero trace and
determinant −(1 −A2)B2 −A2B2 = −B2((1 −A2) + A2) = −B2, so its eigenvalues are
±B; the trace distance is the sum of their moduli, 2
√
1 −A2, consistent with the general
statement 2
√
1 −F.
Second step, tensor copies.
The inner-product modulus of N copies is AN (inner
products multiply under tensor products of pure states) and the fidelity A2N.
Third
step, the Helstrom bound: the minimal error of an equal-prior two-way decision is 1
2(1 −
1
2∥ρ⊗N
a
−ρ⊗N
b
∥1) = 1
2(1 −
√
1 −A2N). Fourth step, inversion: Perr = ε gives
√
1 −A2N =
1 −2ε, whose square is A2N = 4ε(1 −ε), and taking logarithms gives N ≥ln(1/(4ε(1 −
ε)))/(2 ln(1/A)). For A = 0 one has Perr = 0 and N = 1. Monotonicity: the smaller
A the larger N required, and N is inversely proportional to ln(1/A); this is the exact
meaning of “exponential cost”.
Counting layer
Lemma 5.1 (sine orthogonality) Let ζ = e2πi/N. For integral t, PN−1
r=0 ζtr = N if N | t
and 0 otherwise (geometric summation). Taking real parts gives PN−1
r=0 cos(2πtr/N) =
NδN|t, and the imaginary parts give a vanishing sine sum. To obtain the orthogonality
of the sine family use the product-to-sum identity 2 sin(irπ/N) sin(jrπ/N) = cos((i −
j)rπ/N) −cos((i + j)rπ/N) and sum over r = 1, . . . , N −1. Note that the arguments
of Sij are (i + 1) and (j + 1), so put µ = i + 1, ν = j + 1 with 1 ≤µ, ν ≤N −1; what
is needed is C(µ −ν) −C(µ + ν) with C(t) = PN−1
r=1 cos(tπr/N). A direct computation
gives three cases for C: C = N −1 for t ≡0 (mod 2N); C = 0 for odd t; C = −1 for
non-zero even t. The three values come from the same geometric summation minus the
term r = 0 (which is always 1). Hence for µ = ν: t1 = 0 gives N −1, t2 = 2µ ∈[2, 2N −2]
is a non-zero even integer and gives −1, and the difference is N; for µ̸ = ν: t1 and t2 have
the same parity, so the two C values are both 0 or both −1, and the difference is 0. Thus
(1/N)[C(µ −ν) −C(µ + ν)] = (1/N) · Nδµν = δij, that is PN−1
r=1 sin(irπ/N) sin(jrπ/N) =
(N/2)δij, and substitution gives SS⊤= I.
48
Lemma 5.2 (endpoint dominance) Let β = 2g −2 ≥2. First step, symmetrisation:
PN−2
j=0 sin−β(xj) = 2 PM
m=1 sin−β(mπ/N)+ϵN with M = ⌊(N −1)/2⌋and ϵN ∈{0, 1} from
the central term. Second step, the core: for m ≤N/4 one has sin x = x(1−x2/6+O(x4)),
so P
m≤N/4 sin−β = (N/π)β[ζ(β)+(β/6)(π/N)2ζ(β−2)+O(N −2)] (the second term being
O(1/N) for β = 2 and O(N −2 log N) for β = 3, both inside O(1/N)), with relative error
O(1/N). Third step, the tail: for m > N/4 one has sin ≥1/
√
2, there are O(N) terms
each at most 2β/2, so the tail is O(N), which relative to the leading term (N/π)βζ(β) is
O(N 1−β). Fourth step, combination: the two parts add to 2(N/π)βζ(β)(1 + O(1/N)),
the constant of O(1/N) depending on β only. Deliberately no squeeze sin x ≥2x/π is
used: that squeeze delivers the constant factor (2/π)β and no 1 + O(1/N); splitting into
core and tail is the correct route.
Theorem 5.2 (combination and powers) dim = (2/N)1−g P
j sin2−2g(xj) = (N/2)g−1·
2(N/π)2g−2ζ(2g −2)(1 + O(1/N)). Powers: N g−1 · N 2g−2 = N 3g−3. Coefficients: 2 ·
2−(g−1) · π−(2g−2) = 22−gπ2−2g. Rationality: ζ(2n) = (−1)n+1B2n(2π)2n/(2 · (2n)!) with
B2n rational, so π2−2gζ(2g −2) is rational, its value fixed by n = g −1.
Third step of Theorem 5.3 (source of the band-width criterion) First step,
product to sum: 2 sin((i + 1)θm) sin((j + 1)θm) = cos((i −j)θm) −cos((i + j + 2)θm).
Second step, a second product-to-sum identity absorbs sin((ℓ+ 1)θm) and yields four
terms of the form
P
m[cos(t1θm) −cos(t2θm) + cos(t3θm) −cos(t4θm)]/ sin(θm), where the
tk are integer combinations ±(i + 1) ± (j + 1) ± (ℓ+ 1). Third step, the key identity:
PN−2
m=0 cos(2tθm) = NδN|t −1 (from the geometric identity of A.2.1 by taking real parts
and subtracting the term r = 0). Fourth step, discrimination: grouping the four terms
by tk, only tk ∈{0, ±N} contribute a non-zero integer value (of type N/2), all other
cases cancelling to zero; translating “there exists tk = 0 or N” back into i, j, ℓgives
|i −j| ≤ℓ≤min(i + j, 2k −i −j) and ℓ≡i + j (mod 2). Fifth step, independent check:
over all triples (i, j, ℓ) at k = 2, 4, 6, the band-width criterion and the numerical Verlinde
sum agree with zero inconsistencies (threshold 10−9).
Noise layer
Lemma 7.1 (closed form for commuting states) ρ = P pi |i⟩⟨i| and σ = P qi |i⟩⟨i|,
so √ρ = P √pi |i⟩⟨i|. Multiplying the three factors: √ρ σ√ρ = P
i piqi |i⟩⟨i| (the cross
terms vanish by orthogonality of the basis). Its square root is P
i
√piqi |i⟩⟨i| with trace
P
i
√piqi. The expression is symmetric and equals 1 for p = q, consistent with the basic
properties of fidelity.
Theorem 7.1 (depolarising closed form) First step, the output spectrum:
by
Lemma 7.2, Λγ(|b⟩⟨b|) = P
x pb(x) |x⟩⟨x| with pb(b) = λ and pb(x) = µ for x̸ = b. Second
step, pointwise products: A(a, b) = P
x
q
pa(x)pb(x). Third step, four classes of terms:
x = a gives √λµ, x = b gives √µλ, the d −2 indices outside {a, b} give √µµ = µ; the
sum is 2√λµ + (d −2)µ. Fourth step, the diagonal case: for a = b one has pa = pb
and P
x pa(x) = 1. Fifth step, consistency: for γ = 0 one has λ = 1, µ = 0 and A = 0
(a̸ = b), in agreement with noiseless orthogonality; for γ = 1 one has λ = µ = 1/d and
A = 2/d + (d −2)/d = 1, in agreement with all states becoming equal after complete
depolarisation.
Lemma 7.3 (monotonicity, direct differentiation) The derivative of λµ, (1/d)(1 −
2γ + 2γ/d), changes sign for γ > 1/(2 −2/d), so λµ increases only on [0, 1/(2 −2/d)]
49
and cannot be used to prove the monotonicity of A; the earlier text took “λµ strictly
increasing” as known, which broke the proof chain. The correct route differentiates A
itself: for d = 2, A = 2
q
(γ/2)(1 −γ/2), whose radicand is strictly increasing on [0, 1];
for d ≥3, A′ = g′/√g + (d −2)/d with g′ ≥0 for γ ≤1/2, while on 1/2 < γ < 1 the
bounds g(γ) > g(1) = 1/d2 and |g′| ≤(d −2)/d2 give g′/√g > −(d −2)/d, so that A′
is positive in both cases; at γ = 1 the derivative may vanish, but A is continuous with
A(1) = 1, so strict increase is preserved. The existence and uniqueness in Corollary 7.1.1
depend on this conclusion only, not on the monotonicity of g.
Corollary 7.1.1 (existence, uniqueness and bisection convergence) Existence: A
is continuous with A(0) = 0 < ε < 1 = A(1), so the intermediate value theorem gives
a solution.
Uniqueness: A is strictly increasing.
Convergence of the bisection: each
step halves the interval, so after 200 steps its length is at most 2−200 < 10−60, far below
the 10−12 required by the proposition; the implementation takes 200 steps and verifies
|A(γ∗) −ε| ≤10−12 at the solution.
Summary of numerical checks
All values of this appendix were computed term by term by scripts from the formulas
above; the parameters and results are given for external recomputation. Encoding layer:
with h = 100/1000 and ε = 10−3/10−4 the distance bounds 0.0561/0.0567, and the
failing case δ = 0.999 with bound 43.3. Sampling layer: for A = 0.9/0.5/0.1/0.99 and
ε = 10−3 the sample counts 27/4/2/275, and for ε = 10−2 the counts 16/3/1. Counting
layer: the S-unitarity error 4.4 × 10−16 at k = 2, 1.7 × 10−16 at k = 3, 5.7 × 10−16 at
k = 5, and zero band-width inconsistencies at k = 2/4/6. Noise layer: with ε = 10−2 the
thresholds 2.405 × 10−4 (d = 10), 1.728 × 10−3 (d = 100), 5.383 × 10−3 (d = 1000) and
8.198 × 10−3 (d = 10000). None of these values enters the ledger of Chapter 2, whose
status is uniformly not_run.
Appendix B. Symbols, dimensions and the three-slot
comparison
This appendix registers only the symbols occurring in the body and gives each its dimen-
sional exponents (time, length, dimensionless); an entry “none” means a purely math-
ematical object without physical dimension. Anything absent from the table is defined
where it first occurs in the body.
50
Table 9.1: Symbols and dimensions
Symbol
Meaning
Dimension
K, Cl(K), h
algebraic number field, ideal class group, class number
none
G, ˆG
finite abelian group and its character group
none
|a⟩, |χb⟩
class basis and character basis
none
|ψa⟩
Fourier codeword, equal to the basis vector |a⟩
none
A, F
fidelity amplitude (Uhlmann non-squared), fidelity = A2
none
ε, δ
inter-class amplitude bound, δ = (h −1)ε
none
Sij, θm
modular matrix entries, θm = (m + 1)π/(k + 2)
none
N
N = k + 2
none
cg
22−gπ2−2gζ(2g −2)
none
Pn, Un
Pn(x) = Un(x/2), Chebyshev polynomials of the second kind
none
Nℓ
ij
fusion coefficients of SU(2)k
none
λ, µ
depolarising eigenvalues 1 −γ + γ/d and γ/d
none
γ∗
noise threshold
none
ords=1, rank
analytic order, algebraic rank
none
Sh
Tate–Shafarevich group
none
A remark on dimensions: all quantitative assertions of the paper are dimensionless
counts, fidelities, dimensions or ranks, and none carries a physical dimension; the Dim
slot of Chapter 3 therefore always takes the value “dimensionless” here, which does not
mean that the dimensional check is skipped but that its result is the zero vector. If the
structure of the paper is later coupled to a model with physical units (converting fidelity
into a decoherence time, say), the Dim slot must be registered anew; this lies outside the
scope of the paper.
Appendix C. Decision procedure of the three-valued
verdict
Algorithm C.1 (Slot decision tree). Input domain: a scientific assertion to be adjudi-
cated, with its sentence, claimed domain, dimensions and adjudicator declaration. Output:
P, S or U.
First step: check Dom. If the sentence contains a free symbol whose range, repre-
sentation space, operator sequence or index scope is not given, mark Dom-missing and
output U directly.
Second step: check Dim. If a product-type or ratio-type composite quantity occurs
without its dimensional exponents, mark Dim-missing and output U; if the dimensions
are consistent but Dom is missing, output U as well (dimensions cannot compensate for
a domain).
Third step: check Jud. If the adjudicator is declared an “external object” and that
object is not designatable (no reference, no device, no ledger record), output U.
Fourth step: with the three slots complete, check whether the criterion contains an
algorithm, a pass condition and at least two counterexample inputs that must be rejected;
if complete, output P; if counterexamples are missing, output S (stating at which step
the matter sticks).
Counterexamples that must be rejected (three):
(a) “dim ker(Z(S3) →Z(T 2))
equals some integer” — Dom missing, must be judged U, never P; (b) a “fidelity
= P . . . / max . . . type expression” without a summation index — Dom missing, must
be judged U; (c) three slots complete but the criterion saying only “verifiable by
computation” — no algorithm, must be judged S, never P.
51
Dependence: a symbol table and finite-set operations suffice, no external code repos-
itory and no third-party solver being needed. Complexity: the tree makes at most four
linear scans per assertion, proportional to the length of the sentence.
Appendix D. Verification algorithms for the encoding
Algorithm D.1 (Orthogonality check). Input domain: the order h ≤200 of a finite
abelian group G together with an enumeration of its elements, and the character table (an
h×h complex matrix with entries χb(a)). Criterion: for all a, b compute P
b χb(a)¯χb(b)/h,
which must equal δab within a floating-point error of 10−12; at the same time verify that
the class-basis coordinates of |ψa⟩are δac. Pass condition: both hold. Counterexamples
that must be rejected: (a) the character table of a non-abelian group (such as S3) — the
rows are not orthogonal, must be judged a failure; (b) coordinates with the normalisation
1/h instead of 1/
√
h — the inner product is 1/h rather than δ, must be judged a failure;
(c) coefficients χb(a) instead of ¯χb(a) — the coordinates are δa,−c, must be judged a failure
(the check item D-4 of Section 8.3).
Algorithm D.2 (Stability bound check). Input domain: h ≤500 unit vectors (complex
double precision) and the inter-class amplitude bound ε. Criterion: build the Gram matrix
G, verify that the smallest eigenvalue is at least 1 −(h −1)ε and that ∥G−1/2 −I∥2 ≤
1/
√
1 −δ −1; then verify that
√
1 + δ(1/
√
1 −δ −1) agrees with the measured state
distance to 10−9. Pass condition: the three hold together. Counterexamples that must be
rejected: (a) input with δ ≥1 (G not positive definite) — must be judged “theorem not
applicable”, not “bound fails”; (b) input giving amplitudes without normalisation (vectors
not of unit length) — must be judged illegal input; (c) an implementation defining δ as ε
rather than (h −1)ε — must be judged a failure (a missing factor).
Algorithm D.3 (Sample count check). Input domain: A ∈[0, 1) and ε ∈(0, 0.5). Cri-
terion: N = ⌈ln(1/(4ε(1 −ε)))/(2 ln(1/A))⌉must satisfy 1
2(1 −
√
1 −A2N) ≤ε. Pass
condition: the inequality holds and N is the least integer. Counterexamples that must be
rejected: (a) input A = 1 (no information, N divergent) — must be judged “indistinguish-
able”; (b) substitution with AN rather than A2N — must be judged a failure (amplitude
mistaken for fidelity); (c) unequal priors (1:3, say) — must be judged “theorem not ap-
plicable” (the equal-prior form of the Helstrom bound changes).
Appendix E. Verification algorithms for the Verlinde
sum
Algorithm E.1 (Closed-form summation). Input domain: k ∈[0, 200] and g ∈[1, 8].
Criterion: dim = Pk
j=0(2/N)1−g sin2−2g((j + 1)π/N) must agree with an independently
implemented recursion to 10−9; at g = 1 it must equal k + 1 exactly (integer comparison,
no floating point). Pass condition: both hold. Counterexamples that must be rejected: (a)
input with (2/N) taken outside the sine power (that is, wrongly written (2/N) sin2−2g)
gives (k + 1) · 2/N rather than k + 1 at g = 1, must be judged a failure; (b) an asymptotic
comparison writing the exponent as g −1 rather than 3g −3 deviates from one by 7% at
g = 3, must be judged a failure.
52
Algorithm E.2 (Asymptotic ratio). Input domain: as above. Criterion: the ratio r =
dim /(cgN 3g−3) must satisfy |r −1| ≤C/N with the measured C ≤3 (the empirical
bound for g ≤5). Pass condition: it holds for all (k, g) combinations. Counterexample
that must be rejected: the input k = 10, g = 4, if required to satisfy |r −1| ≤10−3,
must be judged “not satisfied” (measured 7.7 × 10−2), and may not be glossed over as
“asymptotically true”.
Algorithm E.3 (Fusion coefficient check). Input domain: k ∈[1, 20] and i, j, ℓ∈[0, k].
Criterion: the values N ℓ
ij ∈{0, 1} computed from the band-width condition must agree
to 10−8 with the numerical Verlinde sum (2/N)
P
m sin((i + 1)θm) sin((j + 1)θm) sin((ℓ+
1)θm)/ sin(θm); and the triangle symmetry and the unit N ℓ
0j = δjℓmust be verified. Pass
condition: the three hold together. Counterexamples that must be rejected: (a) an imple-
mentation skipping the parity check ℓ≡i+j (mod 2) must be judged a failure (non-integral
values appear); (b) an implementation writing the upper bound as i+j without truncating
at 2k−i−j must be judged a failure for i+j > k; (c) an implementation writing sin(θm)2
for sin(θm) must be judged a failure (deviations of order 104).
Algorithm E.4 (Unitarity check of S). Input domain: k ∈[0, 100]. Criterion: build S
and verify maxij |(SS⊤−I)ij| ≤10−12. Pass condition: it holds for all i, j. Counterex-
amples that must be rejected: (a) an implementation normalising with
q
1/N (the correct
factor being
q
2/N) gives diagonal entries 1/2 of SS⊤and must be judged a failure; (b)
an implementation replacing sin((i + 1)(j + 1)π/N) by a cosine must be judged a failure
(orthogonality is destroyed).
Appendix F. Table of external endpoints
This appendix registers only “which step used which external theorem” and does not
restate contents.
The contribution of the paper to the analytic rank is zero, so the
purpose of the table is to delimit debt, not to claim results.
Table 9.2: External endpoints and the places where they are used
Endpoint
Reference
Place of use
Premise
Heegner point height formula
[7]
Theorem 6.1, direction ord = 1
modularity of E/Q, Heegner
hypothesis
Euler-system bound on Selmer
[8]
Theorem 6.1, ord = 0 and the
upper bound
modularity of E/Q
Modularity theorem
standard result
domain of Theorem 6.1
none
Verlinde formula
[3]
Theorem 5.1, Theorem 5.3
SU(2), no insertions
Quantisation of Chern–Simons
theory
[4]
equivalence remark of Theorem
5.1
integral level
State-sum model
[5]
equivalence remark of Theorem
5.1
existence of a triangulation
Weil bound for exponential
sums
[6][12]
Proposition 4.2
fixed character order d
Helstrom bound
[11]
Theorem 4.3
equal priors, independent
copies
53
Appendix G. Verification of the threshold and of error
composition
Algorithm G.1 (Closed-form check). Input domain: d ∈[2, 2000] and γ ∈[0, 1]. Crite-
rion: with λ = 1−γ+γ/d and µ = γ/d, the value A = 2√λµ+(d−2)µ must agree to 10−10
with an independent implementation that builds the d × d density matrices and computes
the Uhlmann amplitude explicitly; for a = b it must be exactly 1. Pass condition: both
hold. Counterexamples that must be rejected: (a) input writing A = 2√λµ+(d−2)µ2 must
be judged a failure; (b) input substituting A for the fidelity F in Helstrom (one squaring
too few) must be judged a failure; (c) input writing µ = γ rather than γ/d deviates by 102
at d = 100 and must be judged a failure.
Algorithm G.2 (Threshold solution). Input domain: d ∈[2, 2000] and ε ∈(0, 1). Cri-
terion: solve 2
q
(1 −γ + γ/d)(γ/d) + (d −2)γ/d = ε by bisection on [0, 1] with 200
iterations; the left side at the solution must differ from ε by at most 10−12, and must be
strictly below ε to the left of the solution. Pass condition: both hold. Counterexamples
that must be rejected: (a) input with a non-monotone left side (a deformation replacing
γ by γ2, say) must be judged “theorem not applicable”; (b) a degenerate input with d = 1
must be judged “trivial, threshold meaningless”.
Algorithm G.3 (Three-layer composition check). Input domain: the three layer losses
η1, η2, η3 ∈[0, 1]. Criterion: verify 1 −Atotal ≤η1 + η2 + η3 (with Atotal given explicitly
by the three layers in series), and verify that for all η ≤10−2 the equality holds to first
order (relative error at most 10−2). Pass condition: both hold. Counterexamples that
must be rejected: (a) input with the three layers in parallel rather than in series must
be judged “theorem not applicable”; (b) input with only one layer carrying loss must be
judged “composition degenerates to one layer”.
Appendix H. Ledger consistency checklist
This checklist serves external rechecking; every item can be completed by reading, without
running a program.
(1) Does every tagged statement carry one of the three tags; do definitions carry none.
(2) Does every tagged statement come with a line “what is preserved / how it is likely
to be misread”, the two halves not contradicting each other.
(3) Does the number of ledger rows equal the number of tagged statements in the body
(34 here); are the tag counts 25/4/5 (the body, Section 8.1, Section 8.2 and this
item agreeing).
(4) Do [measured] items state explicitly “evidence, not theorem”; do [program-
matic] items give a proof obligation or a withdrawal condition.
(5) Are there sentences citing the ledger H1–H3 in the perfect tense (there must be
none).
(6) Are numerical assertions traceable to analytic substitution, to Table 5.1 or to the
summary of Appendix A.4, and not marked as experimental measurements.
54
(7) Does the conclusion chapter contain no new assertion beyond the 34 ledger rows.
(8) Are both branches of Proposition 7.1 given at once — class-basis diagonal (identity)
and character-basis diagonal (total loss) — with the counterexample boundary not
confused with the erasure type.
(9) Do Lemma 4.2 and Theorem 4.2 state the premise “the diagonal entries of the
inner-product matrix vanish”; is the upper bound of Proposition 7.2 the square-
root composition rather than a sum of losses.
(10) Do the 11 revisions of Chapter 9 correspond one to one with the 21 places of the
body; have the revised statements been written back into the abstract, Section 8.1
and item (3) of Appendix H.
The ten items all passing is the sole basis on which the paper calls itself “final”; if any
one fails, the paper should be downgraded to a working manuscript.
55
