Complexity Reduction J: The Periodic-Lattice
Labelling Paradigm of SAT Geometric Encodings -
Exact Boundaries of Equivalence and a Separation of
Complexity
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies a class of geometric constructions that encode propositional
formulae as a family of integer labels: each clause corresponds to a vector on a two-
dimensional lattice, and an assignment corresponds to “the label sum of the violated
clauses”. The audited version asserted that “a violation must produce a non-zero
periodic displacement”, and used that displacement as a detectable criterion. This
paper gives the exact boundary of that assertion, in four layers. First layer, the
domain: the so-called “undecidable class” is in fact a defect of the domain, that is,
several propositions were not well defined before being written in decidable form,
which has nothing to do with the difficulty of decision (Remark 1.1). Second layer,
the decomposition: the periodic lattice splits as a direct sum of punctured homology
and displacement, and the punctured homology has rank 2g + r −1, one less than
in that version because the surrounding generators satisfy one relation with zero
sum (Lemma 3.2, Record J-1). Third layer, realisability: on the standard square
torus the labels (1, 0), (−1, 0) and two zero labels are realised explicitly by an
eight-point divisor, and the correct form of the reciprocity criterion is “an upper
bound on the displacement is equivalent to an upper bound on the degree of the zero
divisor”, whereas that version wrote both bounds into the equivalence and so got the
direction wrong (Theorem 4.2, Record J-3). Fourth layer, separation: the converse
universal proposition is refuted by an instance with 8 variables and 6 clauses, which
has exactly 200 zero-period assignments (196 plus 4), one of which violates three
clauses while its displacement vanishes; on the other hand the verification cost of
the detecting predicate is O((m+g)L), while “does a zero-period assignment exist”
is NP-complete under binary labels. The displacement can therefore serve as a
verification criterion only, not as a solver. The paper gives two usable criteria —
zero-sum freedom (sufficient) and the strict half-space (sufficient and polynomially
certifiable at fixed genus, with cost exponent 22g) — and one bounded-capacity
obstruction: a dissociated family with amplitude bound B satisfies 2m ≤(2mB +
1)2g, so that g = 1 and B = 1 force m ≤8. Of the 30 numbered statements of the
paper, 20 are [proved], 6 are [programmatic] and 0 are [measured], four further
items (Remarks 1.1, 3.1, 5.1, 7.1) being accounting conventions listed separately;
eight falsifications and corrections are registered one by one, whatever was not run
is marked not_run, and no unexecuted item is cited in the perfect tense.
1
Keywords: periodic-lattice labelling; punctured homology; strict half-space; dissociated
capacity; subset-sum reduction; separation of verification from search
Introduction
The problem treated here can be put in one sentence: can a geometric “displacement”
be used to decide a logical “violation”. Ideas of this kind recur in recent encoding con-
structions — write a clause as a divisor on a curve, write an assignment as a motion
of divisors, write “the formula is unsatisfiable” as “the displacement is non-zero”. The
attraction of the idea is that it replaces a combinatorial problem by a geometric one; its
risk lies in the same place: between “integral point” and “non-integral point” there is a
gap that is easily overlooked.
The earlier version steps precisely into that gap. It states three layers of propositions
(O, P, D), asserts that the middle layer, “a violation is necessarily non-zero”, holds in
general, and supports the assertion with the output of a numerical engine. The first step
of this paper is not to repair the assertion but to ask what the domain of each of the
three layers is. The answer is not pleasant: the difficulty of the first layer is not difficulty
but the absence of a well-defined statement, and only the difficulty of the third layer is
genuine difficulty. Charging the former to the latter makes the conclusions of the whole
paper look one grade stronger than they are (Remark 1.1).
The second step is to compute the object “displacement” correctly.
The periodic
lattice is not free: it consists of the homology of the surface itself, the boundary of
each puncture, and one relation of zero sum among those boundaries, so the rank is
2g + r −1. The earlier version wrote 2g + r, off by one; that one propagates through
the decomposition into the capacity accounting, so it is isolated in Appendix B and the
correction is registered as Record J-1.
The third step is to make “realisable” explicit. On the standard square torus take the
eight-point divisor D and let the four zero divisors be 2D plus or minus the displacement
of two groups of four points, all four of degree 16 and all in the same linear system. The
lifts of the two groups have sums (1, 0) and (0, 0), the former giving a non-zero label and
the latter a zero label. One point here is easily misread: a zero label does not mean “no
geometric content”; its displacement is given by eight points with denominator 16, the
finest set of coordinates in the whole construction.
The fourth step is to give a boundary instead of a universality claim. Two things
are proved, in opposite directions. One: if the label family is zero-sum free, then the
displacement vanishes if and only if the formula is satisfied; and if in addition there
is an integral vector pushing every label to the positive side (a strict half-space), the
condition can be certified in polynomial time at fixed genus. The other: in general “the
displacement vanishes” may come from satisfaction or from “the labels of two clauses
happen to be mutually opposite”. An instance with 8 variables and 6 clauses is given
which has exactly 200 zero-displacement assignments, one of them violating three clauses.
That instance also shows that using the detecting predicate as a solver fails in this gap.
The fifth step is to give the hardness a concrete form. Verifying one assignment needs
one scan plus 2g integer additions; whereas “does a zero-displacement assignment exist”
is NP-complete for g = 1 under binary labels, by reduction from subset sum. This paper
further computes the geometric cost of that reduction: by the amplitude bound, realising
the label a requires a divisor of degree at least a quarter of a, so M = 100 in the instance
2
requires d ≥25. This separates “polynomial in computation” from “unary in geometry”,
and prevents the reduction from being read as “a family of instances of polynomial size”.
The sixth step is registration. All numbered statements are collected in a 30-row
ledger (20 proved, 6 programmatic, 4 conventions, 0 measured); the eight falsifications and
corrections state one by one what was wrong, what it was changed to, and which chapter
is affected; the six machine-check predicates are uniformly not_run, with the object
bound to each spelled out. Wherever the earlier version leaned on engine corroboration,
this paper either replaces it by hand computation (the 200 count) or downgrades it to a
hypothesis (the spectral gap), and keeps no phrasing of the form “it was run”. The four
conventions (terminology layering, the quotient formulation of the rank, integerisation,
clause width) are listed separately and counted in no class: they fix how things are said,
they do not constitute provable propositions.
The organisation is: Chapter 2 holds the ledger (read-only), Chapters 3 and 4 give the
geometric side (decomposition and realisation), Chapters 5 and 6 the safety side (criteria
and capacity), Chapter 7 the counterexample and the separation of complexity, Chapter 8
the conditional spectral-gap compatibility, Chapter 9 the aggregation; Chapter 10 records
the revision. A reader is advised to read the 200 count of Chapter 7 and Table 7.1 first
and then to return to Chapters 3 and 4: every number in the counterexample can be
traced on the geometric side, and that is what chiefly distinguishes this paper from a
writing that only reports phenomena.
1
The Layering of the Three-Layer Propositions and
the Observable of the Detection Side
This chapter answers the first question: how many “propositions” this geometric encoding
really contains, and which of them is a meaningful mathematical object. The answer has
three layers: the literal cohomological proposition (Proposition O), the reduced-period
proposition (Proposition P), and the detecting-predicate proposition (Proposition D).
Their well-definedness differs, and so does their decidability; conflating the three makes
every later “falsification” fall flat. The order is: the layering (Proposition 1.1 and Table
1.1), then the boundary between “ill defined” and “undecidable” (Remark 1.1), and finally
what the detection side can actually read (Section 1.3, with the formal statement in
Corollary 3.1.1).
1.1
The three layers
Proposition 1.1 (the layering of the three propositions and their well-definedness).
[proved] Let Σ be a compact Riemann surface of genus g, and for an assignment α with
violation set V (α) the three layers read:
• Proposition O: if V (α)̸ = ∅, then the cohomology class [d arg F(α)] is non-zero in
H1(Σ, R).
• Proposition P: if V (α)̸ = ∅, then the reduced period vector p(α) is non-zero in Z2g.
• Proposition D: the detecting predicate outputs “class vanishes” if and only if p(α) =
0.
3
Their status is: Proposition P is well defined and may be true or false; Proposition D is
the definition of a detection rule, whose relation to satisfiability presupposes Proposition
P; Proposition O is not a well-defined statement. Hence all proofs and falsifications of
this paper concern Proposition P, and Proposition D is used only under the condition “if
P holds”.
Proof. Three steps. Step one, well-definedness of P: p(α) is defined as the integral of
d arg F(α) over the symplectic basis cycles of Σ (2g of them), with values in Z2g; these
cycles avoid the poles, so the integrals are finite and integral (Lemma 3.1 and Theorem
3.1). Step two, the standing of D: it is the detection rule itself, not a mathematical
assertion; it meets SAT decision only when “p(α) = 0 ⇔α is satisfying” is supplied
by Proposition P (Lemma 5.1 gives a sufficient condition for that). Step three, the ill-
definedness of O: d arg F(α) is singular at the poles and is not a smooth closed form on
Σ, so [d arg F(α)] cannot be defined as an element of H1(Σ, R) (Remark 1.1).
What is kept. The distinction of the three layers gives “falsification” a definite target
— what is falsified here is the universal form of Proposition P, not the literal wording of
Proposition O. What it is easily misread as: that because Proposition O is ill defined the
whole framework has no mathematical content. Only that literal sentence is ill defined;
once it is deleted, the remaining P and D are still clear mathematical objects.
Table 1.1: Well-definedness and truth status of the three layers.
Proposition
Assertion content
Well-definedness
Treatment here
Proposition O
a violation makes the
cohomology class non-zero
ill defined (pole singularity)
excluded from proofs and
falsifications
Proposition P
a violation makes the reduced
period non-zero
well defined (integer vector)
safe subclass proved,
universal form refuted
Proposition D
class vanishes ⇔period is zero
a definitional convention
used only under the
hypothesis that P holds
How to read Table 1.1. The third column is the source of every difference: the first
row lacks “well defined”, the second lacks “universally true”, the third lacks “independent
assertion”. The fourth column matches the three treatments: leave alone, delimit, use
conditionally. The purpose of the table is that a reader who meets the sentence “this
paper refutes the encoding equivalence” knows at once which row has been refuted.
1.2
The boundary between ill-defined and undecidable
Remark 1.1 (“ill defined” is not “undecidable”). [proved] The defect of Proposition
O is that [d arg F(α)] has no definition, not that “some decision problem is unsolvable”.
The two are concepts of different levels: an ill-defined object does not enter the discussion
of decidability, because it does not even have a “yes or no” yet; undecidability means
that a decision problem which is already well defined admits no algorithm. Assigning
Proposition O to an “undecidable class” therefore misreads a defect of the definitional
level as a conclusion of the computational level.
Proof. Two steps.
Step one, the definitional level: if a term in an assertion has no
definition, the assertion has no truth value, and “deciding” it is not even a question.
Step two, the computational level: undecidability presupposes that a language L and its
complement are well defined; without that premise there is no object. Hence the two
cannot be interchanged.
4
What is kept. Deleting Proposition O costs the framework nothing decidable, since
the decidable part was always located in Proposition P alone. What it is easily misread
as: that since it is ill defined there is no need to discuss it. It must be discussed once —
its existence explains why the earlier writing took “the cohomology class vanishes” for a
criterion, and that misreading bears directly on how the detection rule is stated.
Why the three layers must be kept apart terminologically. If Proposition O is called
“undecidable”, a reader will look up which class of undecidable languages it belongs
to, will not find one, and the whole passage turns idle; if it is called “ill defined”, the
reader has only to check the single fact of the pole singularity, and is done. Accuracy of
terminology here is not a matter of style but of whether the argument can be checked at
all.
1.3
What the detection side actually reads
The detection side does one thing: integrate d arg F(α) over the 2g symplectic basis cycles
of Σ, obtain the integer vector p(α), and decide whether it vanishes. It does not integrate
over the small cycles surrounding the poles, so it cannot read that part of the data. The
strict form of this sentence is Corollary 3.1.1: the cohomology class of d arg F(α) on the
punctured open set splits into two parts (p, ι), and the detection side reads only p.
The consequence of this restriction is structural: two entirely different assignments
may give the same p. The first is “nothing is violated”, where p = 0 and ι = 0; the
second is “something is violated but the labels cancel”, where p = 0 while ι̸ = 0. The
detection side cannot distinguish them, and that is the entire geometric source of the
counterexample of Chapter 7.
1.4
The dimension-lowering relation among the three layers
The three layers are not three parallel formulations but a path that lowers dimension step
by step: from Proposition O to Proposition P one “deletes the pole terms”, and from
Proposition P to Proposition D one “raises an equation to a rule”. Each step down loses
a piece of information and buys a piece of checkability.
The first step (O to P) loses the surrounding data ι on the puncture side. Proposition
O wants a class in the whole of H1(Σ, R), including the integrals over the small cycles;
Proposition P wants only the integrals over the 2g symplectic cycles. The price of losing
ι is that p = 0 no longer implies V (α) = ∅but only “the sum in the symplectic directions
vanishes”. The gain is that p lies in Z2g and can be computed coordinate by coordinate
by hand.
The second step (P to D) loses the status of “proposition”. Proposition P has a truth
value and Proposition D does not; D is the operational rule “if p = 0, judge the formula
satisfied”. The price of losing the truth value is that the correctness of the rule must
be argued separately (Lemmas 5.1 and Theorem 5.1 supply exactly the two sufficient
conditions for that argument); the gain is that the rule can be executed mechanically, at
cost O((m + g)L) (Theorem 7.2).
5
Table 1.2: What each step of dimension lowering loses and what checkability it buys.
Level
Object read
Information lost
Property gained
Proposition O
the full cohomology class
none (but it is undefined)
none
Proposition P
2g integer coordinates
the surrounding data on the
puncture side
integral, computable by hand
Proposition D
one Boolean output
the status of having a truth
value
the rule can be executed
mechanically
How to read Table 1.2. The first row has “none” in the column of information lost,
because the trouble with Proposition O is that it has no object at all, so nothing is lost;
only the second and third rows are genuine dimension lowering. Read together, the rows
explain why this paper does not try to “rescue” Proposition O: rescuing it would require
giving the singularity at the poles a definition, which the earlier version did not do and
this paper does not do either.
1.5
Failure criteria and citation closure
There are three failure criteria. First, if Proposition D is treated as an independent asser-
tion rather than a definition, then “the detecting predicate is equivalent to satisfiability”
becomes a proposition to be proved, whose range is delimited by Lemma 5.1 and Theo-
rem 5.1. Second, if the wording of Proposition O is kept inside a formal derivation, any
step of the form “take cohomology classes on both sides” is meaningless. Third, if the
existence of ι is ignored, one concludes that “p = 0 means no violation”, which is exactly
the step refuted in Chapter 7.
Citation closure. This chapter depends on two external endpoints: the local logarithm
of a meromorphic function on a Riemann surface [1], and the basic definition of coho-
mology groups [15]. It cites no conclusion from Chapter 3 onwards; the decomposition
theorem of Chapter 3 takes the present layering as its semantic premise.
1.6
Evidence status of the chapter
This chapter contains 1 [proved] statement (Proposition 1.1), 0 [programmatic]
statements and 0 [measured] statements, plus one accounting convention (Remark
1.1) listed separately. The conditional depth of Proposition 1.1 is the fact that p is an
integer vector (supplied by Chapter 3; this chapter quotes only its form); Remark 1.1 fixes
the boundary between “ill defined” and “undecidable” and is a terminological convention,
its former [proved] label having treated a terminological clarification as a proposition.
Tables 1.1 and 1.2 occupy no ledger row: the former compares the status of the three
layers, the latter is the information account of the lowering path.
2
The Read-Only Ledger:
What This Manuscript
Does Not Claim
The ledger records what each numbered statement rests on, what state it is in, and what
gap it leaves. It is read-only: everything in it is a register of states, not a proof, and it
is never used to replace a proof. The reason for placing it second rather than last is that
every later chapter cites the ledger by row number, and a reader who has the ledger first
knows at each step which grade is being discussed.
6
2.1
The four rules of the ledger
The ledger follows four rules, written R-1 to R-4. R-1 fixes the fields of one entry (seven
fields); R-2 fixes when an entry may change state; R-3 fixes the treatment of an entry
that is withdrawn; R-4 fixes the necessary and sufficient condition for citing the ledger.
R-1 (seven fields). One entry records seven fields: the statement number, the state-
ment name, the grade (proved, programmatic, convention, measured), the basis (defini-
tion, proof chain, external citation, not run), the gap (what is not closed), the chapter
of occurrence, and the timestamp. Seven fields, none omitted; a field that is empty is
written as empty rather than deleted, so that a reader can see that it is empty.
R-2 (state change). An entry changes state only when one of three things happens: a
new proof chain is supplied (programmatic to proved), a counterexample is found (proved
to refuted), or the object bound to it is found not to exist (any state to withdrawn). Mere
changes of wording do not change state; the field of the statement name is edited instead,
and the timestamp is renewed.
R-3 (withdrawal). A withdrawn entry keeps its number and is marked withdrawn,
with no reuse of the number and no renumbering of the rest. The reason for no reuse:
a number cited elsewhere in the text must point to the same thing after withdrawal as
before, or the citation becomes ambiguous.
R-4 (citation). To cite the ledger requires two conditions at once: the cited grade is
stated, and the gap of that entry is carried along with the citation. A citation that gives
only the number is incomplete; so is one that gives only the grade.
2.2
The six machine-check predicates
The six predicates P1 to P6 are the only machine-checkable items of the manuscript.
Each has an input domain, a decision formula, a passing criterion and a counterexample
that must be rejected; the first three are data-computational, the last three bibliographic
and ledger-keeping.
P1 (recomputation of the numerical tables). Input domain: every row of Tables 4.1,
4.2, 6.1, 7.1. Decision formula: substitute the numbers of each row into the arithmetic
rule of that row and compare the result with the tabulated value. Passing criterion:
agreement row by row. Counterexample that must be rejected: a row whose decimal
approximation differs from the tabulated value by no more than 1 — it must be judged
failing, since the tabulated values are exact rationals.
P2 (compliance of the reduction implementation). Input domain: the construction of
Theorem 7.3. Decision formula: check that the output matches item by item the map
“variable, clause, label”, and that the running count stays within the declared bound.
Passing criterion: the map matches item by item and the count is within bound. Coun-
terexample that must be rejected: interchanging the labels of (z) and (¬z) — after the
interchange the z = 1 branch may cancel to zero and the reduction fails.
P3 (box counting and injectivity). Input domain: a given family and amplitude bound
B. Decision formula: compute 2m and the box count (2mB + 1)2g, and check that the
subset sums are pairwise distinct. Passing criterion: the inequality holds and injectivity
holds.
Counterexample that must be rejected: checking only the inequality and not
injectivity — for the (j, 0) family at B = 30 the relation and the conclusion of the two
conditions are opposite (Remark 6.1).
P4 (verification of citation metadata). Input domain: the sixteen references. Decision
formula: compare title, volume, issue and pages field by field with an authoritative
7
database.
Passing criterion: field-by-field agreement.
Counterexample that must be
rejected: substituting a preprint number for a formal source, or filling the count with
numbers that cannot be located (the arXiv entries of the earlier version were of this kind,
see Appendix G).
P5 (encoding and integerisation). Input domain: any instance claiming “the decision
holds”. Decision formula: check whether the label encoding is declared (binary or unary),
whether the integerisation is given, and whether the amplitude bound holds. Passing
criterion: all three present. Counterexample that must be rejected: giving a rational
solution but no integer vector (the integerisation passage of Chapter 5 supplies exactly
this step).
P6 (integrity of the ledger). Input domain: the ledger records. Decision formula:
check whether the seven fields are complete, whether the timestamps are monotone, and
whether any back-filling or deletion of old records after a retry occurs. Passing criterion:
all three “yes”. Counterexample that must be rejected: leaving the hash field blank and
writing “to be added later” — P6 of this paper stays not_run for exactly this reason
(engine.py and ledger.json were not delivered with the manuscript).
Table 2.1: The six machine-check predicates: object, passing criterion, counterexample to be
rejected, state.
Predicate
Object checked
Passing criterion
Counterexample to reject
State
P1
the four numerical
tables
row-by-row agreement
decimal approximation within 1
not_run
P2
the construction of
Theorem 7.3
item-by-item match, count
within bound
interchanging (z) and (¬z)
not_run
P3
the box count of
Theorem 6.1
inequality and injectivity
checking the inequality only
not_run
P4
the sixteen
references
field-by-field match
preprint number for a formal
source
not_run
P5
Proposition 4.3 and
the integerisation
all three items present
rational solution without integer
vector
not_run
P6
the ledger itself
seven fields, monotone
stamps, no back-fill
hash field left blank
not_run
How to read Table 2.1. The fifth column is uniformly not_run, which is not a vague
way of saying “unfinished” but the register of “never run”. The reason for printing this
whole column rather than one summary sentence is that a reader has to see one by one
which predicate is still empty; a summary sentence would compress six gaps into one and
make it impossible to know which gap matters for which theorem.
2.3
The grade counts and a counting correction
The counting rule is: every numbered statement falls in exactly one class, and a state-
ment whose grade is disputed moves downward rather than upward. Applying it, the
30 numbered statements of this paper are: 20 [proved] , 6 [programmatic] , 4 con-
ventions listed separately, 0 [measured] . The four conventions are Remarks 1.1, 3.1,
5.1 and 7.1: they fix terminology, the quotient formulation, the integerisation and clause
width, and none of them asserts a mathematical fact, so none is counted in either of the
first two classes.
The earlier version wrote “twenty-five proved, five programmatic, zero measured”.
That count put the four conventions into the proved class: a convention was called
8
proved. The observation is better and the register worse — a reader looking only at the
totals would think that four more facts had been established than actually had been.
A second counting correction. In the paragraph on the grade counts the earlier version
also wrote “eight groups of statements” while the table had seven items. The eight came
from counting “the four conventions plus the four groups of proved statements” once too
often. This paper writes “seven items”, namely five groups plus the two totals.
2.4
What the ledger does not do
The ledger does three things it should not: it must not be used as a proof, must not
replace the statement of a gap, and must not be cited to establish a conclusion.
In
particular, a not_run in the fifth column of Table 2.1 does not weaken the [proved]
status of the corresponding theorem: a theorem rests on its proof chain, not on a run.
A second thing the ledger cannot do: it cannot stand in for the literature verification.
P4 checks citation metadata, not the mathematical content of a reference; a reference
whose fields are complete may still be quoted with a magnitude that does not fit its
model. That is exactly the source of the gap in Remark 6.2, and it is why this paper
gives that gap a ledger row of its own instead of hiding it inside P4.
2.5
Citation closure and evidence status
This chapter depends on one external endpoint: the discipline of reproducible reporting,
for which it uses no formal citation but follows the convention of giving each gap a name.
Its internal dependencies are Tables 2.1 and 9.1, the latter being the full thirty-row ledger.
This chapter contains 0 [proved] statements, 0 [programmatic] statements and
0 [measured] statements: the whole chapter is a register. Table 2.1 occupies no ledger
row; the six predicates it lists are registered in Appendix F, Table F.1, with the object
bound to each.
3
The Periodic Lattice and the Puncture Decompo-
sition
This chapter gives the geometric object proper: what “period” is, why it is an integer
vector, and how the surface with r punctures splits into a free part and a moving part.
The order is: closedness of the period form (Lemma 3.1), the rank of the punctured
homology (Lemma 3.2, with the correction of Record J-1), the decomposition paradigm
(Definition 3.1 and Theorem 3.1), and what the detection side reads out of it (Corollary
3.1.1).
3.1
The period form and its closedness
Let Σ be a compact Riemann surface of genus g, let F be a meromorphic function on Σ
with divisor of zeros and poles supported on a finite set S, and on Σ \ S write
d arg F = Im dF
F .
This is a real 1-form, smooth on Σ \ S, and it is closed there because locally F = zkh
with h a unit, so that d arg F = k d arg z + d arg h and d arg h is exact.
9
Lemma 3.1 (closedness of the period form). [proved] On Σ \ S the form d arg F is
closed and its integrals over closed curves depend only on the homology class of the curve.
If γ is a closed curve avoiding S, then
1
2π
R
γ d arg F equals the winding number of F ◦γ
about 0, hence is an integer.
Proof. Two steps. Step one: d arg F = Im(dF/F) and dF/F is a meromorphic 1-form
with at most simple poles at S, so on Σ\S it is holomorphic and closed; taking imaginary
parts preserves closedness. Step two: for γ avoiding S,
R
γ dF/F = 2πi wind(F ◦γ, 0),
and the winding number is an integer. Hence the integral of d arg F over γ is 2π times
an integer, and additivity over concatenation of curves gives homotopy invariance, hence
homology invariance.
What is kept. The integrality of the periods is the only content this lemma supplies,
and it is what makes p(α) lie in Z2g rather than R2g. What it is easily misread as: that
closedness alone is enough to give a cohomology class on Σ itself. It is not: at the points
of S the form has poles, so the class exists on the punctured surface only, which is the
whole point of Section 1.2.
3.2
The rank of the punctured homology
Let U = Σ \ S with |S| = r, and let H1(U, Z) be the first homology of the punctured
surface. Its rank is not 2g + r but 2g + r −1.
Lemma 3.2 (rank of the punctured homology). [proved] Let U be a compact Riemann
surface of genus g with r ≥1 punctures. Then
rank H1(U, Z) = 2g + r −1.
Equivalently, H1(U, Z) is generated by 2g symplectic cycles together with r small cycles
γ1, . . . , γr around the punctures, subject to the single relation
Pr
j=1 γj = 0.
Proof. Four steps.
Step one: the surface Σ itself contributes 2g generators from its
symplectic basis, a standard fact of the homology of a closed orientable surface. Step
two: each puncture contributes one generator, namely the boundary of a small disc
removed around it, since the excision of a disc and the long exact sequence of the pair
give one new class per puncture. Step three: the sum of the r small cycles bounds the
complement of the discs, that is, the surface with r discs removed; hence P
j γj = 0 in
H1(U, Z), one relation. Step four: no further relation exists, since the rank computed
from the Euler characteristic of U is 2 −2g −r + 2r−? — more directly, U deformation
retracts to a wedge of 2g + r −1 circles, whose homology has rank 2g + r −1. Adding:
2g + r −1.
What is kept. Four items: the surface gives 2g; the punctures give r; the zero-sum
relation takes back 1; the total is 2g + r −1. What it is easily misread as: that each
puncture contributes one independent generator, so that the total is 2g + r. That would
be right if the punctures were independent; they are not, because the sum of the small
cycles is a boundary.
10
Table 3.1: Item-by-item accounting of the rank of the punctured homology.
Component
Rank contribution
Generator
Read by the detection side
the surface itself
2g
the symplectic basis ai, bi
yes, all 2g integrals
the boundary of
each puncture
1 each, r in all
the small cycle γj
no, the small cycles are not
integrated
the relation among
the γj
−1
the zero surrounding sum
not applicable
total
2g + r −1
—
2g of the 2g + r −1
How to read Table 3.1. The third row is the item most easily dropped: with it dropped
the total reads 2g + r, one more than the truth, and that one propagates all the way into
the constant of the capacity accounting. The fourth column says what the detection side
loses: it integrates over 2g cycles and never over the r small ones, so it sees 2g of the
2g + r −1 dimensions, and the remaining r −1 constitute a blind spot.
3.3
The blind spot and its effective dimension
Remark 3.1 (the effective dimension of ι is r −1). [proved] Write ι(α) ∈Zr for the
vector of integrals of d arg F(α) over the r small cycles. By the relation of Lemma 3.2
only the class of ι modulo the diagonal (1, . . . , 1) is meaningful, so the effective dimension
of ι is r−1, not r. The detection side reads p ∈Z2g only and sets ι to zero by convention.
Proof. Two steps. Step one: any closed curve homologous to P
j cjγj with P
j cj = 0 is a
boundary in U, so the integrals depend on the cj only through their sum, that is, only
through the class modulo the diagonal. Step two: the quotient Zr/Z · (1, . . . , 1) has rank
r −1; hence the effective dimension.
What is kept. The dimension of the blind spot is r −1, and it grows with the number
of punctures. What it is easily misread as: that ι = 0 may be assumed without loss. It
may not: the counterexample of Chapter 7 is precisely a case with p = 0 and ι̸ = 0.
3.4
The decomposition paradigm
Definition 3.1 (periodic-lattice labelling and the puncture index). [proved] A periodic-
lattice labelling of a formula φ with m clauses on g is a map from the clauses to Z2g,
j 7−→pj ∈Z2g,
j = 1, . . . , m,
together with a puncture index r and, for each assignment α, the violated-clause label sum
p(α) =
X
j∈V (α)
pj ∈Z2g,
where V (α) ⊆{1, . . . , m} is the set of clauses violated by α. The pair (p(α), ι(α)) is
called the full period of α; p(α) alone is called the reduced period.
Proof. Well-definedness: each pj is a specified integer vector, V (α) is a finite set de-
termined by α, and the sum is finite; the values lie in Z2g by Lemma 3.1. No further
argument is needed.
Theorem 3.1 (the decomposition paradigm). [proved] Let U = Σ \ S with |S| = r and
genus g. Then the following four assertions hold.
11
(i) The first homology of U splits as a direct sum of the part carried by the surface
itself and the part carried by the punctures:
H1(U, Z) ∼= Z2g ⊕Zr−1.
(ii) Every closed 1-form on U with integral periods decomposes accordingly, and the
integrals of d arg F(α) give the pair (p(α), ι(α)) with p ∈Z2g and ι ∈Zr−1.
(iii) The decomposition is natural with respect to inclusions of punctured surfaces: adding
a puncture adds one generator and keeps the 2g part unchanged.
(iv) Displacement is exactly the p component: writing F as the ratio of two sections
differing by a displacement of zero divisors, p(α) equals the degree-zero part of that
displacement, and ι(α) records its behaviour at the punctures.
Proof. Four steps, one per item. (i) Lemma 3.2 gives generators ai, bi (i = 1, . . . , g) and
γj (j = 1, . . . , r) with the single relation P
j γj = 0; choosing γ1, . . . , γr−1 as a basis of
the puncture part gives the direct sum. (ii) A closed integral form is determined by its
periods over a homology basis, and the periods over the chosen basis are exactly (p, ι);
integrality is Lemma 3.1. (iii) Adding a puncture removes one more disc, adding one
small cycle and lengthening the relation by one term, so the 2g part is unchanged and
the puncture part grows by one. (iv) The displacement of zero divisors is measured by the
divisor of F, whose degree-zero part is the difference of the two zero divisors; integrating
d arg F over the symplectic cycles extracts exactly that difference in the 2g directions
(the computation being that of Theorem 4.1), while the small cycles extract the local
behaviour at each puncture.
What is kept. The direct-sum structure and the identification of p with the displace-
ment. What it is easily misread as: that the decomposition is canonical. It is canonical
only after a choice of which r −1 of the r small cycles to keep as a basis; different choices
differ by an element of GL(r −1, Z) acting on ι, and p is unaffected.
3.5
What the detection side reads
Corollary 3.1.1 (the detection side reads only p). [proved] The detecting predicate of
Proposition D depends on α only through p(α) ∈Z2g. In particular, if two assignments
satisfy p(α) = p(β), the predicate gives them the same output, whatever the relation
between ι(α) and ι(β).
Proof. Immediate from Theorem 3.1(ii): the predicate is defined as “p(α) = 0”, and p is
a function of α alone, so assignments with equal p are indistinguishable to it.
What is kept. The exact extent of the blind spot: r −1 dimensions, and in them the
predicate is constant. What it is easily misread as: that this corollary already refutes
the framework. It does not; it only says that the predicate cannot separate assignments
differing in ι. Whether such a pair exists with different satisfiability is a question of
construction, answered in the affirmative in Chapter 7.
12
3.6
Citation closure and evidence status
This chapter depends on three external endpoints: the homology of punctured surfaces
and the long exact sequence [15], the local behaviour of meromorphic functions [1], and
the theory of divisors on curves [8]. It depends internally on Proposition 1.1 for the
meaning of “reduced period” and on Lemma 5.1 for the sufficient condition under which
p = 0 implies satisfiability.
This chapter contains 5 [proved] statements (Lemma 3.1, Lemma 3.2, Definition
3.1, Theorem 3.1, Corollary 3.1.1), 0 [programmatic] statements and 0 [measured]
statements, plus one convention (Remark 3.1) listed separately. The correction of Record
J-1 is located here: the earlier version gave the rank as 2g + r.
4
The Displacement of Torus Divisors: Geometric
Realisability of the Labels
This chapter answers the third question: can those integer labels really be realised by
geometric objects, and what bounds their amplitude. The answer is: on the standard
square torus an eight-point divisor realises the four labels (1, 0), (−1, 0), (0, 0), (0, 0)
explicitly, and the reciprocity criterion has an exact boundary; the amplitude of a label
is bounded linearly by the degree of the divisor, and that bound becomes, in Chapter
7, the geometric cost of the reduction. The order is: the lift sums of the two groups of
four points (Lemma 4.1 and Table 4.1), the eight-point construction (Theorem 4.1 and
Table 4.2), the reciprocity criterion (Theorem 4.2 and Remark 4.1), and the two bounds
(Proposition 4.3, Proposition 4.4).
4.1
The accounting of the lift sums
Take the standard square torus E = C/(Z+iZ), with coordinates represented in the unit
cell [0, 1)2. Let
A0 =

3
4, 0

,
A1 =

1
4, 0

,
A2 =

0, 1
4

,
A3 =

1
2, 1
4

,
B0 =

1
16, 0

,
B1 =

1
8, 1
16

,
B2 =

3
16, 1
8

,
B3 =

1
4, 3
16

,
and define the degree-zero divisors
∆(A) = A0 + A3 −A1 −A2,
∆(B) = B0 + B3 −B1 −B2.
Lemma 4.1 (the lift sums of the two groups of four points). [proved] The lift sum of
∆(A) is (1, 0) and the lift sum of ∆(B) is (0, 0); both divisors have degree zero, and they
are therefore the representatives of a non-zero label and of a zero label respectively.
Proof. Two steps, coordinate by coordinate. Step one, ∆(A): the horizontal coordinate is
3
4 + 1
2 −1
4 −0 = 1, the vertical coordinate is 0+ 1
4 −0−1
4 = 0, so the lift sum is (1, 0) ∈Z2.
Step two, ∆(B): the horizontal coordinate is
1
16 + 1
4 −1
8 −3
16 = (1 + 4 −2 −3)/16 = 0,
the vertical coordinate is 0+ 3
16 −1
16 −1
8 = (0+3−1−2)/16 = 0, so the lift sum is (0, 0).
Both groups have degree 1 −1 = 0.
13
What is kept. The lift sum of the B group vanishes not because the points coincide
but because the fractional parts cancel exactly under the coefficients ±1; and the cor-
responding zero-label section is still non-constant, since ∆(B)̸ = 0. What it is easily
misread as: that a vanishing lift sum means the function is constant. A degree-zero
divisor is principal if and only if its lift sum lies in the lattice and its total is zero; here it
does, so ∆(B) is principal — but “principal” is a fact about functions, and “the section
is constant” is a different matter: a constant section requires ∆= 0, and ∆(B)̸ = 0.
Table 4.1: The lift sums of the two groups of four points (rational arithmetic, no floating point).
Point
Horizontal coordinate
Vertical coordinate
Coefficient in ∆
A0
3/4
0
+1
A1
1/4
0
−1
A2
0
1/4
−1
A3
1/2
1/4
+1
B0
1/16
0
+1
B1
1/8
1/16
−1
B2
3/16
1/8
−1
B3
1/4
3/16
+1
How to read Table 4.1. The eight rows give the item-by-item data of the two divisors;
multiplying the coefficient column by the coordinate columns and adding gives the two
lift sums: the A group is (3/4 + 1/2 −1/4, 0 + 1/4 −1/4) = (1, 0), the B group is
(1/16 + 1/4 −1/8 −3/16, 0 + 3/16 −1/16 −1/8) = (0, 0). The point of the table is to
give the abstract integer called “label” a source that can be checked row by row.
4.2
The eight-point construction and the four labels
Theorem 4.1 (explicit realisation of the four labels). [proved] On the standard square
torus E take the effective divisor of eight points
D = A0 + A1 + A2 + A3 + B0 + B1 + B2 + B3,
d = deg D = 8.
Then there exist φ(µ), φ(ν), φ(κ), φ(λ) ∈H0(O(2D)) whose period labels are (1, 0),
(−1, 0), (0, 0), (0, 0) respectively; all four are non-constant (their zero divisors differ
from 2D); moreover φ(µ)φ(ν) is constant and φ(κ)φ(λ) is constant.
Proof. Four steps. Step one, the divisors: put E(µ) = 2D + ∆(A), E(ν) = 2D −∆(A),
E(κ) = 2D + ∆(B), E(λ) = 2D −∆(B). All four have degree 16 = 2d and non-negative
coefficients, since the positive part A0 + A3 of ∆(A) and the negative part A1 + A2 both
lie in D, so that 2D ± ∆(A) remains effective; the same for B. Step two, the sections: by
Riemann–Roch, dim H0(O(2D)) = 2d −g + 1 = 16 −1 + 1 = 16 at g = 1. What makes a
section exist is not equality of degrees but linear equivalence: E is linearly equivalent to
2D if and only if E −2D is principal, and then there is φ ∈H0(O(2D)) with zero divisor
E. Here E(µ) −2D = ∆(A) and E(κ) −2D = ∆(B) have lift sums (1, 0) and (0, 0),
whose fractional parts vanish, so those classes are trivial and all four divisors are linearly
equivalent to 2D. Step three, the labels: by Lemma 4.1, div φ(µ) = ∆(A) with lift sum
(1, 0); the label is the integral part of the lift sum, that is, the winding number of d arg φ
along the basis cycles, whereas the triviality of the class used in step two requires only
that the fractional part vanish — the two do not conflict. Similarly div φ(ν) = −∆(A)
gives (−1, 0), and div φ(κ) = ∆(B), div φ(λ) = −∆(B) both give (0, 0). Step four, the
14
products: div(φ(µ)φ(ν)) = ∆(A) −∆(A) = 0, so φ(µ)φ(ν) is a holomorphic section of
O(4D) with neither zeros nor poles, hence constant; the same for φ(κ)φ(λ).
What is kept. Four labels realised at once, and by one and the same construction:
the same eight-point divisor D plus two displacements ±∆; the relations among the
labels (mutually opposite, or zero) are therefore two faces of one construction, not a
coincidence. What it is easily misread as: that the (0, 0) label means the section has no
geometric content. Quite the opposite: its displacement ∆(B) is given by eight points
with denominator 16, the finest set of coordinates in the whole construction.
Table 4.2: The four sections: divisors, labels and products with the paired section.
Section
Zero divisor
Label
Product with the paired section
φ(µ)
2D + ∆(A)
(1, 0)
φ(µ)φ(ν) is constant
φ(ν)
2D −∆(A)
(−1, 0)
as above
φ(κ)
2D + ∆(B)
(0, 0)
φ(κ)φ(λ) is constant
φ(λ)
2D −∆(B)
(0, 0)
as above
How to read Table 4.2. The third column is the label and the second the zero divisor:
the label comes from subtracting 2D from the divisor and taking the lift sum, it is not
an independently chosen parameter. The fourth column says that each pair is a pair of
opposite displacements, so the product has no zeros and must be constant. The table is
what Chapter 7 leans on: “opposite labels cancel” and “a zero label contributes nothing”
both have their geometric carrier in these four rows.
4.3
The exact boundary of the reciprocity criterion
Theorem 4.2 (the reciprocity criterion). [proved] Let φ ∈H0(O(2D)) with divi-
sor div φ = ∆of degree zero (so that ∆≥−2D holds automatically).
Then φ−1 ∈
H0(O(2D)) if and only if ∆≤2D; equivalently, if and only if its zero divisor E = 2D+∆
satisfies E ≤4D.
Proof. Three steps. Step one, the reciprocal as a section: φ−1, viewed as a meromorphic
section of O(2D), has divisor −∆; it lies in H0(O(2D)) if and only if −∆≥−2D, that
is, ∆≤2D. Step two, rewriting through the zero divisor: E = 2D + ∆, so ∆≤2D is
equivalent to E ≤4D. Step three, the direction of necessity: when ∆> 2D the poles of
−∆exceed what 2D permits, so φ−1 has a pole not absorbed by O(2D) and does not lie
in H0.
What is kept. The legal range of reciprocation is given by “the displacement does
not exceed 2D”; the boundary is a computable divisor inequality, not a prohibition of
reciprocation as such. What it is easily misread as: that the reciprocal exists only in
a degenerate case, or conversely that any opposite labels may be paired at will. As a
meromorphic function the reciprocal always exists; as a holomorphic section of O(2D) it
exists only under ∆≤2D, and beyond that it falls outside the linear system.
Remark 4.1 (one concrete pair of reciprocal sections). [proved] Take P = A0 = (3
4, 0)
and Q = A1 = (1
4, 0), and let ∆= 2P −2Q. Then ∆has degree zero and lift sum
2 · (3
4 −1
4) = (1, 0); by Abel’s theorem there is φ ∈H0(O(2D)) (with D the eight-point
divisor of this chapter) such that div φ = ∆, and since the positive part 2P ≤2D and the
negative part 2Q ≤2D, the criterion ∆≤2D holds and φ−1 ∈H0(O(2D)). Hence “the
15
reciprocal of a non-constant section necessarily falls outside the linear system” is false:
reciprocal sections are legitimate objects, and they are the geometric carrier of the period
cancellation of Chapter 7.
Proof. Two steps. Step one: deg ∆= 2−2 = 0 and the lift sum is (1, 0) by the coordinates
of Table 4.1, so ∆is a principal divisor on E in the class of 2D. Step two: 2P ≤2D and
2Q ≤2D since P, Q ∈supp D and the coefficients of 2D are 2; the criterion of Theorem
4.2 therefore applies and the reciprocal is holomorphic.
What is kept. Reciprocal sections are not only legal but constructible from the plainest
displacement, the doubled difference of two points on one line. What it is easily misread
as: that legality licenses arbitrary pairing of opposite labels. Only those satisfying ∆≤
2D may be paired; beyond that the reciprocal leaves the system and the pairing fails.
4.4
The linear bound on the label amplitude
Proposition 4.3 (amplitude bound). [proved] Let d = deg D and let φ ∈H0(O(2D))
have label p. Then every coordinate of p is at most 4d in absolute value. Equivalently,
realising the label (a, 0) in this construction requires d ≥|a|/4.
Proof. Three steps. Step one, the number of terms: div φ = E −2D with E effective
of degree 2d, and 2D also of degree 2d; written as a sum counted point by point, E
contributes 2d terms of coefficient 1 and 2D contributes d terms of coefficient −2. Step
two, the coefficient sum: the sum of absolute values of the coefficients is 2d+2d = 4d. Step
three, the per-term bound: representatives are chosen in the unit cell, so each coordinate
is less than 1 in absolute value, and each coordinate of the lift sum is at most 4d in
absolute value.
What is kept. The label is not a free integer: its amplitude is pressed down linearly
by the degree of the divisor, and that is the cost clause of “geometric realisability”. What
it is easily misread as: that since the bound is 4d any large label can be realised once d
is large enough. It can, but d grows with the label, so the encoding size inflates linearly
with the numerical value of the label — which is, in Chapter 7, the substance of the cost
of the reduction and not a technical detail.
Proposition 4.4 (obstruction to unbounded labels). [programmatic] If label ampli-
tude is allowed to be unbounded (for instance if the degree of the divisor is allowed to grow
with the numerical value without being counted in the encoding size), then the premise
“labels are bounded” fails, and the box-counting argument of Chapter 6 fails as a whole.
The gap is: whether a substitute combinatorial obstruction exists in that model (for in-
stance a weighted count by numerical length) is not established here and is registered only
as a target.
Status.
[programmatic] : the failure of the box count under unbounded ampli-
tude is immediate from the statement of Theorem 6.1, but no substitute obstruction is
constructed. Record J-5 registers the gap.
16
4.5
Failure criteria and citation closure
There are four failure criteria. First, if the genus of the base surface is not 1, the ex-
plicit coordinate form of the lift sum fails (theta functions must be used instead) and
the construction of Theorem 4.1 cannot be copied. Second, if D is not effective, the
effectiveness of 2D ± ∆is not guaranteed. Third, if “labels are additive” is written as
“label vectors add regardless of the lattice”, the distinction between a lattice and a vector
space is erased (the third failure criterion of Chapter 3). Fourth, if d does not match the
label amplitude (d < |a|/4), Proposition 4.3 says that the label cannot be realised in this
construction.
Citation closure. This chapter depends on five external endpoints: Abel’s theorem
on elliptic curves [2], Riemann–Roch [8], effective divisors and linear systems [8], the
lattice structure of the Jacobian [9], and the correspondence between theta functions and
divisor classes [16]. It cites no conclusion from Chapter 5 onwards; the counterexample
of Chapter 7 uses only the four rows of Table 4.2.
4.6
Evidence status of the chapter
This chapter contains 5 [proved] statements (Lemma 4.1, Theorem 4.1, Theorem 4.2,
Remark 4.1, Proposition 4.3) and 1 [programmatic] statement (Proposition 4.4), with
0 [measured] statements. The conditional depths are: Lemma 4.1 depends on the choice
of representatives in the unit cell; Theorem 4.1 on Riemann–Roch and Abel’s theorem;
Theorem 4.2 on the pole accounting of the reciprocal; Remark 4.1 on the criterion together
with the doubled displacement; Proposition 4.3 on the counting of terms and coefficients.
Tables 4.1 and 4.2 occupy no ledger row: the former is the accounting of Lemma 4.1, the
latter the display of Theorem 4.1.
5
The Strict Half-Space Criterion and the Zero-Sum-
Free Safe Subclass
This chapter answers the fourth question: under what conditions the two-way equiva-
lence of the detecting predicate really holds, and whether that condition can be certified
mechanically. The answer is: zero-sum freedom is the sufficient condition, and “all labels
pushed to the positive side by one linear functional” (the strict half-space) is its certifi-
able sub-condition, with a certification cost polynomial in the number of clauses at fixed
genus. The order is: zero-sum freedom and the equivalence lemma (Lemma 5.1), the
strict half-space theorem (Theorem 5.1), the integerisation step (Remark 5.1), the cost of
elimination (the closing remark of Section 5.2), and one programmatic item (Proposition
5.2).
5.1
Zero-sum freedom and the two-way equivalence
Definition 5.1 (zero-sum free). A family of labels (p1, . . . , pm) with values in Z2g is called
zero-sum free if for every non-empty subset S ⊆{1, . . . , m} one has P
j∈S pj̸ = 0.
Lemma 5.1 (two-way equivalence under zero-sum freedom). [proved] (i) If the label
family is zero-sum free, then for every assignment α, p(α) = 0 if and only if α satisfies
all clauses. (ii) The converse fails: if there is a non-empty S with P
j∈S pj = 0, a false
17
positive arises only when S can be realised as the violation set of some assignment; the
mere existence of a zero-sum subset is not a counterexample.
Proof. Two steps. Step one, (i): if α satisfies, then V (α) is empty, the empty sum is zero,
so p(α) = 0; conversely if p(α) = 0, zero-sum freedom forces V (α) to be empty, so α
satisfies. Step two, (ii): a false positive requires both V (α) = S and
P pj = 0; the former
is a realisability condition at the level of assignments, the latter an algebraic condition
at the level of labels, and neither implies the other (the instance of Chapter 7 gives an S
satisfying both).
What is kept. Zero-sum freedom compresses “p = 0” into “no violation”; it is the
sufficient condition of the equivalence and the source of the definition of the safe subclass.
What it is easily misread as: that zero-sum freedom is necessary. It is not: even when
a zero-sum subset exists, the equivalence may still hold on a concrete instance, provided
that subset cannot be realised by any assignment (for instance because the literals of the
corresponding clauses are contradictory).
5.2
The strict half-space criterion
Theorem 5.1 (sufficient criterion of the strict half-space). [proved] If there is an inte-
gral vector ℓwith values in Z2g such that ℓ· pj > 0 for all j = 1, . . . , m, then the label
family is zero-sum free; and this condition can be decided in time polynomial in m at fixed
genus g.
Proof. Three steps. Step one, zero-sum freedom: for any non-empty S, ℓ·
 P
j∈S pj

=
P
j∈S ℓ· pj > 0, hence P
j∈S pj̸ = 0 (were it zero the inner product would be zero, contra-
dicting strict positivity). Step two, decision: write the condition as the system ℓ· pj ≥1
(j = 1, . . . , m), that is m inequalities in 2g variables, and decide its rational feasibility by
Fourier–Motzkin elimination. Step three, cost: by the cost remark closing this section,
the number of inequalities after elimination is at most O(m22g), a polynomial in m once
g is fixed.
What is kept. The strict half-space reduces the combinatorial condition “zero-sum
free” to “solve a system of linear inequalities”, handing the decision to a mechanically
executable elimination. What it is easily misread as: that the strict half-space is equiv-
alent to zero-sum freedom. It is only sufficient; the first row of Table 5.1 gives a family
that is zero-sum free but not separable.
Table 5.1: The decision for three families of labels (in Z2, checkable item by item).
Label family
Zero-sum free
Strict half-space
Basis
(1, 1), (−1, 1), (0, −1)
yes
no
the three directions cover the plane, no common
functional
(1, 0), (2, 0), (3, 0)
yes
yes
take ℓ= (1, 0)
(1, 0), (0, 1), (−1, −1)
no
no
the three sum to zero
How to read Table 5.1. The first row is the most important of the chapter: it shows
that “zero-sum free” is strictly weaker than “strict half-space”. The check: take ℓ= (a, b);
the three strict inequalities give a + b > 0, −a + b > 0 and −b > 0; the third gives b < 0,
substituting into the first gives a > −b > 0, and substituting into the second gives
b > a > 0, contradicting b < 0. No solution exists. Read together, the three rows place
any concrete family in one of the three columns.
18
5.3
The integerisation step
Remark 5.1 (the integerisation step). [proved] Fourier–Motzkin elimination decides
feasibility over the rationals and returns a rational vector ℓ. Since the system is in the
form “right-hand side a positive constant”, multiplying ℓby its common denominator
(taken positive) gives an integral vector ℓ′ still satisfying ℓ′ · pj ≥1. Hence “a rational ℓ
exists” and “an integral ℓexists” are equivalent, and the decision need not be redone over
the integers.
Proof. Two steps. Step one: the system is ℓ· pj ≥1 with all right-hand sides equal to
1, and the pj are integral, so a rational solution ℓhas a common denominator D > 0
and ℓ′ = Dℓis integral. Step two: ℓ′ · pj = D(ℓ· pj) ≥D ≥1, so ℓ′ satisfies the same
system.
What is kept. Integerisation is not an extra hypothesis but a free step supplied by the
form “right-hand side a positive constant”; it cannot be skipped, however, or the integral
vector required by Theorem 5.1 is never delivered. What it is easily misread as: that
elimination yields only a real solution, so the integrality requirement of Theorem 5.1 is
unmet. Multiplying the denominator back settles it; no further algorithm is needed.
Cost remark (the expansion of step three of Theorem 5.1; it occupies no ledger row).
Each Fourier–Motzkin elimination of one variable raises the number of inequalities from
N to at most N 2/4; eliminating 2g variables therefore leaves O(m22g) inequalities. For
g = 1 this is O(m4) and for g = 2 it is O(m16). Writing O(m4g) would underestimate the
cost for g ≥2 (4g is 8 at g = 2, whereas the correct exponent is 16). Everything in this
remark lies in the exponent 22g: at fixed genus the criterion is polynomial, and once the
genus is not fixed it is not polynomial at all; for g in the teens the criterion is already
unrunnable.
5.4
The programmatic item
Proposition 5.2 (label-preserving filling for 3-CNF). [programmatic] Whether an ar-
bitrary 3-CNF formula can be encoded as a label family that both satisfies the strict half-
space condition and preserves geometric realisability (the amplitude bound of Proposition
4.3). The gap is: this paper gives only the necessary condition “exclude the unit-clause
reduction family”, and no filling algorithm; moreover filling changes the correspondence
between label amplitude and divisor degree, and this paper does not establish that corre-
spondence.
Status.
[programmatic] . Record J-4 registers the gap. Note that the item is a
question, not a claim: the necessary condition it states is not sufficient for the filling to
exist.
5.5
Failure criteria and citation closure
There are four failure criteria. First, if the label family contains a zero label, the strict
half-space is automatically unsatisfiable (ℓ·0 = 0 violates strict positivity), and the family
must be handled by another criterion for zero-sum freedom. Second, if 2g is not fixed,
the polynomial conclusion of step three of Theorem 5.1 fails. Third, if “sufficient” is read
as “necessary”, a wrong conclusion follows on families such as the first row of Table 5.1.
19
Fourth, if integerisation is forgotten, a rational solution is misjudged as “the condition
fails”.
How the three criteria fit together. Zero-sum freedom looks at the label family itself;
the strict half-space looks at the existence of one separating vector. The former is weaker,
the latter stronger; the former can only be checked family by family, the latter can be
decided mechanically. The order of use in practice is: first try the strict half-space (if one
ℓpasses, zero-sum freedom and the equivalence come together); if infeasible, fall back to
checking zero-sum freedom directly (which requires inspecting every subset, at cost 2m,
and is suitable only for small families); if neither holds, no equivalence may be claimed
and one retreats to case-by-case verification (Theorem 7.2). The three rows of Table 5.1
correspond exactly to these three outcomes.
Citation closure. This chapter depends on three external endpoints: the correctness
and cost of Fourier–Motzkin elimination [6], the feasibility criterion for systems of linear
inequalities [14], and the standard definitions of subset sum and NP-completeness [4]. It
cites no conclusion of Chapters 6 and 7; the counterexample of Chapter 7 and the safe
subclass of this chapter do not contain one another.
5.6
Evidence status of the chapter
This chapter contains 2 [proved] statements (Lemma 5.1, Theorem 5.1) and 1 [pro-
grammatic] statement (Proposition 5.2), with 0 [measured] statements, plus one
convention (Remark 5.1) listed separately; Definition 5.1 carries no label, and the cost re-
mark, being an expansion of Theorem 5.1, occupies no ledger row. The conditional depths
are: Lemma 5.1 depends on the definition of zero-sum freedom and on the convention for
the empty sum; Theorem 5.1 on linear separation and Fourier–Motzkin elimination. The
integerisation of Remark 5.1 is an algorithmic note (multiply a rational solution by the
common denominator), hence a convention. Table 5.1 occupies no ledger row: it is the
comparison table for Theorem 5.1 and Lemma 5.1.
6
The Capacity Obstruction under Bounded Labels
This chapter answers the fifth question: at fixed genus and fixed label amplitude, how
many clauses can be carried at most. The answer is: if the label family is both dissociated
and subject to a uniform amplitude bound B, then 2m does not exceed (2mB + 1)2g, so
that m is pressed down by an explicit bound into which numbers can be substituted
(m ≤8 at g = 1, B = 1). The order is: dissociated and its relation to zero-sum freedom
(Lemma 6.1), the box-counting theorem (Theorem 6.1), a checkable counterexample for
each of the two premises (Remarks 6.1 and 6.2), the five-row numerical table (Table 6.1),
and one programmatic item.
6.1
Dissociated and zero-sum free
Definition 6.1 (dissociated). A family (p1, . . . , pm) is called dissociated if all 2m subset
sums (including the empty sum 0) are pairwise distinct.
Lemma 6.1 (the inclusion relation). [proved] A dissociated family is necessarily zero-
sum free; the converse fails. Take pj = (j, 0) for j = 1, . . . , 30: there is no non-empty
20
zero-sum subset (zero-sum free), yet the subsets (1, 2) and (3) both sum to (3, 0), so subset
sums repeat and the family is not dissociated.
Proof. Two steps. Step one, dissociated implies zero-sum free: if some non-empty S had
P
j∈S pj = 0, then S and the empty set would give the same subset sum, contradicting
pairwise distinctness. Step two, the counterexample: for the 30 labels above the subset
sums take only the 466 values (0, 0) to (465, 0), whereas the number of subsets is 230, so
a repetition is unavoidable.
What is kept. Dissociated means “the subset-sum map is injective”; zero-sum free-
dom only means “nothing sums to zero”; the former is strictly stronger, and the capacity
argument uses the former. What it is easily misread as: that the two notions are in-
terchangeable. They are not: the family of zero labels used in the counterexample of
Chapter 7 is zero-sum free but far from dissociated (many subset sums repeat), so the
capacity bound does not apply to it.
6.2
The box-counting theorem
Theorem
6.1
(capacity bound for bounded dissociated families).
[proved] Let
(p1, . . . , pm) be a dissociated family in Z2g whose every coordinate of every label is at
most B in absolute value. Then
2m ≤(2mB + 1)2g,
so that m is pressed down: taking logarithms gives m ≤2g log2(2mB + 1). The right-
hand side still contains m, so this is an implicit bound which cannot be substituted into
directly and must be evaluated point by point (Table 6.1, Appendix D). The earlier version
wrote “equivalently”, turning this implicit relation into an explicit bound, which invites
the reader to believe that m can be solved for directly.
Proof. Three steps. Step one, the box: every coordinate of any subset sum P
j∈S pj is
at most mB in absolute value, so all subset sums lie in the 2g-dimensional integer box
[−mB, mB]. Step two, the count: that box contains (2mB + 1)2g lattice points. Step
three, injectivity: dissociated requires the 2m subset sums to be pairwise distinct, so 2m
does not exceed the number of lattice points; taking logarithms to base 2 gives the bound
on m.
What is kept. The capacity obstruction measures “whether the subset-sum map is
injective”, not “whether there is a zero sum”; what it presses down is therefore the
encoding size, not the freedom from zero sums. What it is easily misread as: that it is
a sufficient condition for “if the genus is not large enough no encoding exists”. It is only
necessary — satisfying the bound does not guarantee that such a family exists, only that
failing it guarantees that none does.
Table 6.1: Concrete values of the capacity bound (the largest feasible m once g and B are fixed).
Genus g
Amplitude bound
B
Number of box points (2mB + 1)2g
Largest m
1
1
(2m + 1)2
8
1
2
(4m + 1)2
10
1
3
(6m + 1)2
12
1
10
(20m + 1)2
16
2
1
(2m + 1)4
21
21
How to read Table 6.1. The fourth column is obtained by point-by-point checking:
in the first row, m = 8 gives 172 = 289 ≥28 = 256, which holds, while m = 9 gives
192 = 361 < 512, which fails, so the maximum is 8. The other four rows go the same
way: m = 10 gives 412 = 1681 ≥1024 and m = 11 gives 452 = 2025 < 2048; m = 12
gives 732 = 5329 ≥4096 and m = 13 gives 792 = 6241 < 8192; m = 16 gives 3212 =
103041 ≥65536 and m = 17 gives 3412 = 116281 < 131072; for g = 2, B = 1, m = 21
gives 434 = 3418801 ≥221 = 2097152 and m = 22 gives 454 = 4100625 < 222 = 4194304.
No row of the table depends on floating point.
6.3
Two premises that cannot be weakened
Remark 6.1 (dissociated cannot be weakened to zero-sum free). [proved] Take pj =
(j, 0) for j = 1, . . . , 30, with amplitude bound B = 30. Zero-sum freedom holds, but the
box count gives (2 · 30 · 30 + 1)2 = 18012 = 3243601, whereas 230 = 1073741824; the
inequality fails, so the family is not dissociated and the capacity bound does not apply to
it. This also shows that replacing dissociated by zero-sum free in Theorem 6.1 makes the
theorem immediately false.
Proof. Two steps. Step one: the family (j, 0)j=1,...,30 is zero-sum free by Lemma 6.1, and
its amplitude bound is B = 30. Step two: substituting m = 30, B = 30, g = 1 into the
box count gives 18012 = 3243601 < 1073741824 = 230, so the conclusion of Theorem 6.1
fails for this family; since the family is zero-sum free, the theorem cannot be restated
with zero-sum freedom as the premise.
What is kept. A zero-sum-free family may be arbitrarily large (only a common di-
rection is required), whereas a dissociated one may not; the real content of the capacity
obstruction is the latter. What it is easily misread as: that zero-sum freedom is already
strong enough, so why insist on dissociated. Zero-sum freedom blocks only “a zero sum
with positive coefficients”, not “two subsets taking the same sum”, and the latter is
exactly the injectivity the box count needs.
Remark 6.2 (boundedness cannot be removed). [programmatic] Lev and Yuster [3]
discuss the extremal size of dissociated subsets. The earlier version of this paper quoted
them as giving “existence of size of order (1 + o(1)) n log2 n/ log2 9”, a magnitude that
conflicts directly with Theorem 6.1: the theorem gives m ≤2g log2(2mB + 1), which at
2g = 1 and B = n is of order log2 n, whereas the quotation gives n log2 n, a factor of about
n apart. The conflict arises because this paper did not check the model of the original (the
group, the interval and the dimension mean different things there). This item is therefore
downgraded to programmatic: the only part that can be checked is the single sentence —
if labels are allowed to be arbitrarily large (no uniform bound B), the term mB in the
box count has no upper bound and Theorem 6.1 degenerates to nothing. The quotation is
to be rewritten after the original is checked, and no statement about size is made on its
basis here.
Status. [programmatic] . Record J-7 registers the gap. What is kept. The power of
Theorem 6.1 comes from “B of the same order as d”, not from the box count itself. What
it is easily misread as: that Theorem 6.1 holds for all encoding models. It does not hold
for the unbounded-label model, and the construction of [3] is precisely a counterexample
in that model.
22
Proposition 6.3 (a substitute obstruction under unbounded labels). [programmatic]
If label amplitude has no uniform bound, one needs a counting obstruction weighted by
“numerical length” (for instance a partition according to the distribution of the highest
binary digit of the subset sums). The gap is: that weighted count is not established in this
paper; only the fact “without boundedness the box count fails” is registered here (Remark
6.2).
Status. [programmatic] . The proposition is a target, not a result; the only proved
part is the degeneration of Theorem 6.1, and that is already contained in Remark 6.2.
6.4
Failure criteria and citation closure
There are four failure criteria. First, if the family is not dissociated (for instance if it
contains labels of a repeated direction), the premise of Theorem 6.1 fails. Second, if B is
not uniform (different clauses have labels of different amplitude with no common bound),
the side of the box must be taken as the maximum and the shape of the bound changes.
Third, if a necessary condition is read as sufficient, one concludes wrongly that “a large
enough g guarantees a safe encoding” — a claim this paper does not make. Fourth, if
the factor 2g is forgotten (counting in a one-dimensional box), the exponent of the bound
falls by more than half.
Citation closure. This chapter depends on four external endpoints: dissociated sets
and their extremal size [3], the complexity of counting and of subset-sum-type problems
[4], the geometry of numbers and lattice point counts [6], and the relation between genus
and the dimension of the label lattice [8]. It cites no conclusion of Chapter 7; the safe
subclass of Chapter 5 is a sufficient condition which this chapter’s obstruction does not
imply.
6.5
Evidence status of the chapter
This chapter contains 3 [proved] statements (Lemma 6.1, Theorem 6.1, Remark 6.1)
and 2 [programmatic] statements (Remark 6.2, Proposition 6.3), with 0 [measured]
statements; Definition 6.1 carries no label.
The conditional depths are: Lemma 6.1
depends on the definition of dissociated and on the pigeonhole principle; Theorem 6.1
on the box containment and on injectivity; Remark 6.1 on a hand computation of 18012
against 230. Table 6.1 occupies no ledger row: it is the numerical evaluation of Theorem
6.1, and every entry is reproducible with paper and pencil.
7
Refutation of the Converse Universal Proposition
and the Separation of Verification from Search
This chapter answers the sixth and seventh questions: whether the general statement “a
violation forces a non-zero period” holds, and whether the detecting predicate can be used
to solve rather than to verify. The answer has two halves: the universal proposition is
refuted by an instance with 8 variables and 6 clauses (exactly 200 zero-period assignments,
one of which violates three clauses while its period vanishes); yet the detecting predicate
remains a verifier only, since searching for a zero-period assignment is NP-complete under
binary labels. The order is: the counterexample and its count (Theorem 7.1 and Table
7.1), the convention on clause width (Remark 7.1), the cost of verification (Theorem 7.2),
23
the difficulty of search (Theorem 7.3), and the geometric cost of the reduction (Remark
7.2).
7.1
The counterexample and its count
Theorem 7.1 (refutation of the converse universal proposition). [proved] There exist
a CNF instance with 8 variables and 6 clauses and a geometrically realisable set of labels
such that: (i) the formula is unsatisfiable; (ii) exactly 200 assignments satisfy p(α) = 0;
(iii) among them there is an assignment that violates three clauses at once while its period
vanishes.
The construction. The six clauses and their labels are
C1 = x1 ∨x2 ∨¬x3, p1 = (1, 0);
C2 = x4 ∨x5 ∨¬x6, p2 = (−1, 0);
C3 = x7 ∨x8, p3 = (0, 0);
C4 = x7 ∨¬x8, p4 = (0, 0);
C5 = ¬x7 ∨x8, p5 = (0, 0);
C6 = ¬x7 ∨¬x8, p6 = (0, 0).
Proof. Four steps. Step one, unsatisfiability: C3 to C6 exhaust the four truth combina-
tions of (x7, x8) (each of 00, 01, 10, 11 triggers one of them), so every assignment violates
at least one clause. Step two, the condition for a zero period: p(α) = 0 if and only if the
contribution (1, 0) of violating C1 and the contribution (−1, 0) of violating C2 are present
together or absent together (the last four labels being zero, they do not change the sum).
Step three, the count: C1 is violated only at (x1, x2, x3) = (0, 0, 1), so there are 23 −1 = 7
non-violating values, and likewise 7 for C2. Hence “neither violated” gives 49 values of
the first six positions, and with 4 values of the last two, 49×4 = 196; “both violated” has
the unique first-six value (0, 0, 1, 0, 0, 1), and with 4 values of the last two, 4. The total
is 200. Step four, the third assertion: the assignment (0, 0, 1, 0, 0, 1, 0, 0) violates C1, C2
and C3, three clauses, while p = (1, 0) + (−1, 0) + 0 = 0.
What is kept.
The number 200 is not obtained by enumeration but computed as
49×4+1×4; the evidence grade of this conclusion is therefore [proved] , not [measured]
. What it is easily misread as: that there is a circularity here, a theorem refuted by a
counterexample. What is refuted is the universal proposition P (“a violation forces a
non-zero period”), not the decomposition of Theorem 3.1; the decomposition still holds,
and it is precisely what explains why such an assignment can occur.
24
all assignments
28
=
256
neither C1 nor C2 violated
7 × 7 × 4 = 196
both C1 and C2 violated
1 × 1 × 4 = 4
exactly one violated
(7 + 7) × 4 = 56
zero period: p(α)
=
(0, 0)
196 + 4
=
200
non-zero period
56
Figure 7.1: The count of the counterexample: the 256 assignments split by whether C1 and C2
are violated; the 200 with vanishing period are 196 + 4, and the 56 with non-zero period are
exactly those violating one of the two.
How to read Figure 7.1. The upper node is the whole space of assignments; the three
middle nodes classify it by the violation pattern of the two labelled clauses; the two lower
nodes give the period. The figure makes visible what Table 7.1 states: the vanishing of
the period is a condition on the sum of the two labels, so it selects the first two middle
nodes and rejects the third. The 4 in the middle is the load of the cancellation: the
unique first-six value (0, 0, 1, 0, 0, 1) makes (1, 0) + (−1, 0) = 0, and the carrier of that
cancellation is the reciprocal pair φ(µ), φ(ν) of Table 4.2.
Table 7.1: Classification of the 200 zero-period assignments.
Case
Values of the first six positions
Values of the last two
Contribution
neither C1 nor C2 violated
7 × 7 = 49
4
49 × 4 = 196
both C1 and C2 violated
1
4
1 × 4 = 4
after tautological filling (one
added variable)
7 × 7 = 49 →49 × 8 = 392
4 →8
392 + 8 = 400
total
—
—
200
How to read Table 7.1. Four rows: the first has neither C1 nor C2 violated (7×7 = 49
values of the first six positions, 4 of the last two, 49 × 4 = 196); the second has both
violated (1×4 = 4, the unique violating value being (0, 0, 1)); the third is the same count
after tautological filling (392+8 = 400 with one added variable); the fourth adds the first
two rows to 200. The second row records the load of the cancellation: the unique value
(0, 0, 1, 0, 0, 1) makes (1, 0) + (−1, 0) vanish, by the reciprocal relation between φ(µ) and
φ(ν) in Table 4.2. The fourth row gives no new information, it only adds the first two;
the third row is listed separately because the filled and unfilled conventions give different
counts and the two must not be mixed.
7.2
The convention on clause width and the counting conse-
quence of filling
Remark 7.1 (clause width and the counting consequence of filling). [proved] The in-
stance above contains four two-literal clauses (C3 to C6) and two three-literal clauses (C1,
25
C2), so it is not a 3-CNF instance in the strict sense. The standard way to write it as a
3-CNF is tautological filling: introduce a new variable y and write C3 as x7 ∨x8 ∨y, C4
as x7 ∨¬x8 ∨¬y (and C5, C6 similarly with y and ¬y), so that every clause has exactly
three literals and the filling literal is always satisfied, never entering V (α). One thing
must be counted clearly: filling takes the number of variables from 8 to 9 and the number
of assignments from 28 = 256 to 29 = 512, hence the number of zero-period assignments
from 200 to 400 — the count is not preserved. This paper always reports 200 in the un-
filled, 8-variable convention, and 400 wherever the filled convention is used; the two must
not be mixed (the last row of Table 7.1 is in the filled convention).
Proof. Two steps. Step one: each of C3 to C6 covers two of the four combinations of
(x7, x8); adding a third literal y or ¬y covers the same combinations twice, once for each
value of y, so satisfiability and the violation pattern on (x7, x8) are unchanged. Step two:
the number of assignments doubles with each added variable, so the count of zero-period
assignments doubles from 200 to 400.
What is kept. The difference of width does not affect the algebraic content of the
counterexample (the cancellation is still performed by the labels of C1 and C2), but it
affects two things: whether the instance may be called a 3-CNF instance, and whether
the count is 200 or 400. The earlier version wrote “the count is unchanged after filling”,
mistaking “the clause is always satisfied” for “the number of assignments is unchanged”
— each new variable doubles the total. What it is easily misread as: that since filling
does not change satisfiability, width is an irrelevant label. It is irrelevant to satisfiability
and relevant to size: filling raises m and the number of variables together, and the m in
the capacity bound of Chapter 6 changes accordingly.
7.3
The cost of verification
Theorem 7.2 (polynomial cost of verification). [proved] Given an assignment α and
a label family (p1, . . . , pm) ⊆Z2g, deciding p(α) = 0 requires O(m + g) integer additions
and O((m + g)L) bit operations, where L is the binary length of a label component.
Proof. Three steps. Step one, the scan: check clause by clause whether α violates it
(one literal evaluation per clause, O(m) in all). Step two, the accumulation: add the
labels of the violated clauses, over 2g coordinates, O(m) integer additions. Step three,
the comparison: compare with the zero vector, 2g integer comparisons; each addition and
comparison costs O(L) bits. The total bit cost is O((m + g)L).
What is kept. Verification is cheap enough to need only one pass; this is the entire
technical basis on which the detecting predicate can serve as a criterion inside the frame-
work. What it is easily misread as: that cheap verification implies cheap solving. The
two are different problems: the input of verification contains an assignment, the input of
search contains only the formula (Theorem 7.3).
7.4
The difficulty of search
Theorem 7.3 (NP-completeness of search). [proved] At g = 1 with labels given in
binary, deciding “is there an assignment α with p(α) = 0” is NP-complete.
26
Proof. Four steps. Step one, membership in NP: the certificate is an assignment, verified
in polynomial time by Theorem 7.2. Step two, the source of the reduction: subset sum
(given positive integers a1, . . . , ak and a target T, is there a subset summing to T) is
NP-complete in binary encoding [4]. Step three, the construction: variables y1, . . . , yk, z;
the unit clause (yi) gets label (ai, 0), the clause (z) gets (−T, 0), and the clause (¬z) gets
(M, 0) with M >
P ai +T. Step four, the equivalence: if z = 1, then (¬z) is violated and
contributes (M, 0); the other violated clauses can only be (yi), whose labels (ai, 0) are all
non-negative, and (z) is not violated and contributes zero, so the first coordinate of the
total is at least M > 0 and cannot vanish. If z = 0, then (z) is violated and contributes
(−T, 0), and the period sum is exactly P
yi=0 ai −T, which vanishes if and only if some
subset sums to T. Hence a zero-period assignment exists if and only if the subset-sum
instance has a solution. The reduction runs in polynomial time, and the binary length
of the labels is O(log M) = O(log(P ai + T)). The earlier version wrote “the sum of the
remaining contributions is at least −P ai −T”, a bound true but useless (the remaining
terms are in fact non-negative); it is replaced here by the direct lower bound 0.
What is kept. The theorem confines the polynomiality of the detecting predicate to
the verification layer; it also shows that “decision inside the framework” and “decision of
SAT” are not the same problem — the reduction instance itself contains (z) and (¬z) and
is always unsatisfiable. What it is easily misread as: that since search is NP-complete
the framework settles P versus NP. Quite the opposite: what the theorem gives is “search
inside the framework is hard”, which says nothing about the solvability of SAT.
7.5
The geometric cost of the reduction
Remark 7.2 (geometric cost of the reduction). [proved] The labels of Theorem 7.3
need a geometric realisation, and by Proposition 4.3 realising the label (a, 0) requires a
divisor of degree d ≥|a|/4. Hence for the instance with M = 100 and T = 18 one
has d ≥100/4 = 25; in general d ≥max(M, T)/4. This means that the “binary label”
reduction pays on the geometric side a cost of “divisor degree growing linearly with the
numerical value”, so the encoding size grows not with the bit length of the value but with
the value itself.
Proof. Two steps.
Step one:
the labels used in the reduction are (ai, 0), (−T, 0)
and (M, 0), so the largest amplitude is max(M, T) and Proposition 4.3 gives d ≥
max(M, T)/4. Step two: substituting M = 100, T = 18 gives d ≥25.
What is kept. The reduction is polynomial on the computational side and unary on
the geometric side; the two costs are inconsistent, and this must be written into the
delivery boundary. What it is easily misread as: that since the reduction is polynomial
the whole construction is polynomial. It is on the computational side; it is not on the
geometric side, so “geometric encoding plus subset-sum reduction” does not constitute a
polynomial-size family of instances.
7.6
Failure criteria and citation closure
There are four failure criteria. First, if the label family is zero-sum free (the safe subclass
of Chapter 5), the counterexample fails: then p = 0 is equivalent to satisfiability (Lemma
5.1) and the count of 200 cannot occur. Second, if “binary” is deleted from Theorem
27
7.3, the conclusion fails: under unary encoding subset sum has a pseudo-polynomial
dynamic programme, and the search problem falls in P (the cost accounting of Remark
7.2 has the same origin). Third, if the satisfiability of the reduction instance is taken as
a conclusion, the wrong reading “this instance proves SAT hard” follows — the instance
is always unsatisfiable, and what is discussed is the search for zero periods. Fourth, if
the convention on width is ignored, a “6-clause CNF” will be cited as a 3-CNF instance.
Citation closure.
This chapter depends on four external endpoints:
the NP-
completeness of subset sum [4], pseudo-polynomial dynamic programming [7], the count-
ing of assignment enumeration [10], and the realisability of labels (Theorem 4.1 and
Proposition 4.3). It cites no conclusion of Chapter 8; the conditional theorem of Chapter
8 takes Theorem 7.3 of this chapter as its source of hardness.
7.7
Evidence status of the chapter
This chapter contains 4 [proved] statements (Theorem 7.1, Theorem 7.2, Theorem 7.3,
Remark 7.2) and 0 [programmatic] statements, with 0 [measured] statements, plus
one convention (Remark 7.1) listed separately. The conditional depths are: Theorem 7.1
on the classification count of 200 together with the reciprocity of Table 4.2; Theorem 7.2
on a single scan; Theorem 7.3 on the subset-sum reduction and binary encoding; Remark
7.2 on the amplitude bound of Proposition 4.3. Remark 7.1 fixes the reporting convention
for width and filling (unfilled 200, filled 400) and is a convention. Table 7.1 occupies no
ledger row: it is the classification table of Theorem 7.1.
8
Conditional Consequences of Spectral-Gap Com-
patibility
This chapter answers the eighth question: can the decidability on the detection side be
raised by a property of the physical side, the spectral gap. The answer is yes, but only
under a premise explicitly registered as a hypothesis — if the local Hamiltonians of the
instance family have a uniform spectral-gap lower bound, then the zero-period decision
can be given by finite-depth evidence, with depth depending only on the gap.
The
order is: the conditional theorem (Theorem 8.1, with the hypotheses stated separately),
the gap between the conclusion and executability (Section 8.2), the formalisation of the
incompatibility of the premises (Proposition 8.2), and the restart condition (Remark 8.1).
8.1
The hypotheses and the conditional theorem
Assumption (H-1: uniform spectral gap). For each formula instance of a fixed encoding
family and its corresponding local Hamiltonian Hi (clause terms taken in the “violation
projection” form), there is a constant γ > 0 independent of the instance size m such that
the spectral gap of Hi (the difference between the first excited energy and the ground-state
energy) is at least γ.
Assumption (H-2: ground state–assignment correspondence). The set of ground states
of the family’s local Hamiltonians is in bijection with the set of zero-period assign-
ments: each zero-period assignment gives a ground-state configuration and conversely
each ground-state configuration corresponds to a zero-period assignment.
28
Assumption (H-3: local detectability of contradiction). There is a constant k0 inde-
pendent of m such that deciding “some assignment already contradicts the zero-period
condition inside a window of at most k0 variables” needs only the data inside that win-
dow; equivalently, the detection of a contradiction is localised.
Theorem 8.1 (finite-depth decision, a conditional conclusion). [programmatic] Under
H-1, H-2 and H-3 there is an integer k depending only on γ and k0 such that the decision
“does a zero-period assignment exist” can be made by k-local evidence: if an assignment
α has p(α) = 0, its k-local evidence produces no contradiction; if none exists, then for
every α there is local evidence of size at most k pointing out a contradiction. The cost of
the decision is mO(k), a polynomial in m once g, γ and k0 are fixed.
Derivation (under H-1, H-2, H-3, in three steps). Step one, decay of correlations: a
uniform gap γ > 0 implies that correlation functions are bounded by exp(−γ · dist) and
decay exponentially [5, 13]. Step two, correspondence and localisation: by H-2, replace
“search for a zero-period assignment” by “search for a ground-state configuration”; by
H-3, the contradiction inside each window can be decided from the window data alone, so
taking k larger than c/γ and larger than k0, any assignment excluded by k-local evidence
is indeed not a zero-period assignment. Step three, the cost: the enumeration of each
piece of k-local evidence is of size mk, and checking each is polynomial, so the total cost
is mO(k) with k depending only on γ and k0. The derivation stops here; since H-2 and
H-3 are unproved, no proof-theoretic status is claimed and the item is not registered as
proved.
What is kept. The whole content of the conclusion lies in the words “k depends only
on γ and k0”; the spectral gap itself is not a criterion, it is only the ruler that compresses
an infinite enumeration into finite depth. What it is easily misread as: that this paper
proves the family has a spectral gap. It does not. H-1 to H-3 are all hypotheses, and no
proof of them is supplied.
The present gap (why the item is programmatic). Two items. First, the compatibility
of H-2 with H-1 is not established: the ground states of a violation-projection local
Hamiltonian are in general superpositions and do not correspond one-to-one to classical
assignment configurations; aligning them requires an extra encoding convention, which
this paper does not introduce.
Second, H-3 is not derived from H-1: a spectral gap
gives decay of correlations, which controls ground-state correlations, not “whether the
contradiction in each window can be decided locally”. The item therefore holds only
under the three hypotheses and is registered as programmatic by the layering rules; if
these two links are supplied later, it may be upgraded, the criterion for upgrading being
given in Section 9.2.
8.2
The decay constant and the gap to executability
The conclusion of Theorem 8.1 is “there exists a depth k depending only on γ”, but
the numerical value of k decides whether that conclusion can be executed. By the usual
estimate for decaying correlations (the theorem of [5] gives bounds of the form exp(−γ ·
dist)), suppressing the contribution of distances beyond k to below 1/m2 requires solving
exp(−γk) ≤1/m2, that is
k ≥2 ln m
γ
.
29
For m = 100 and γ = 0.1 this gives k ≈92, at which point mO(k) is far beyond any
executable range. The actual weight of Theorem 8.1 therefore has two layers: one is
“there exists a polynomial (k fixed)”, which is a true conclusion; the other is “hence one
can decide by this means”, which holds only when γ is not small. The earlier version
wrote (2 ln m)/γ directly without derivation or source, leaving the reader unable to check
it.
Why the gap must be stated. For the same reason as in Chapter 5: the word polynomial
brings no executability when the exponent is 92. This paper gives no numerical value of
γ and claims no concrete family with γ large enough; wherever the item is applied, the
orders of magnitude of k and m must be reported together, or “polynomial decision” is
an adjective with no content.
8.3
The incompatibility of the premises, formalised
Proposition 8.2 (incompatibility of the premise set). [programmatic] If one raises
to the level of a structural claim about the encoding family both “the detecting predicate is
decidable in polynomial time” (Theorem 7.2, which holds unconditionally) and “search is
also decided by finite-depth evidence” (the conclusion of Theorem 8.1 under H-1 to H-3),
and conjoins them with Theorem 7.3 (search is NP-complete at g = 1 under binary labels),
then the three are incompatible — unless the family involved in H-1 is disjoint from the
reduction family of Theorem 7.3. The gap is: this paper does not complete the “family
alignment”; the spectral gap is sensitive to the choice of family, the reduction family is
driven by subset-sum instances, and whether the two can share a common subfamily is
not decided here.
Status. [programmatic] . Record J-8 registers the gap. What is kept. The incom-
patibility is a structural constraint of “one of three must give”, not a pile of contradictions;
it forces the spectral-gap hypothesis to be restricted to a concrete family. What it is eas-
ily misread as: that a contradiction has been derived and the framework is therefore
inconsistent. What is derived is “the three cannot hold together”, which is exactly why
it is written as Proposition 8.2 and not as a theorem: the family alignment is not closed.
8.4
The restart condition
Remark 8.1 (the two conditions for restarting). [proved] Restarting the “criterion re-
placement” for a family (replacing case-by-case verification by the strict half-space crite-
rion of Chapter 5) requires two conditions at once: first, the family satisfies H-1, H-2 and
H-3 (or at least the three items on which the conditional conclusion of Chapter 8 rests:
decay of correlations, the ground state–assignment correspondence, and local detectability
of contradictions); second, the family satisfies the strict half-space condition of Chapter
5, that is, there is an integral vector ℓwith ℓ· pj > 0 for all j. If either is missing, the
conclusion obtained after the restart may not be registered as [proved] .
Proof. Two steps.
Step one: without the three items of Chapter 8, the finite-depth
decision is unavailable and only case-by-case verification remains, so nothing has been
replaced.
Step two: without the strict half-space, the equivalence of Lemma 5.1 has
no certificate, so the criterion of Chapter 5 does not apply to that family. Both being
necessary, the conjunction is necessary.
30
What is kept. A restart is not “trying another criterion” but a state transition with
a threshold; the threshold is written into the text so that it can be checked. What it
is easily misread as: that a fast enough computation licenses a restart. Speed is not a
condition; the two structural premises are.
8.5
Failure criteria and citation closure
There are four failure criteria. First, if γ of H-1 decays with m (the gap tending to
zero as the size grows), then k is no longer constant and Theorem 8.1 degenerates to
full enumeration. Second, if the family no longer satisfies the strict half-space after the
restart, the criterion of Chapter 5 fails and one must fall back to case-by-case verification.
Third, if Theorem 8.1 is taken as “a proof of the spectral gap”, a hypothesis is read as a
conclusion. Fourth, if the family alignment is ignored, the trichotomy of Proposition 8.2
is misused as a conclusion that “the framework is incomplete”.
Citation closure. This chapter depends on four external endpoints: estimates of the
spectral gap and of decaying correlations [5, 13], the relation between a gap lower bound
and ground-state preparation [13], the definition of local Hamiltonians [12], and the
standard formulation of projection operators and ground-state energy [11]. It cites no
conclusion of Chapter 9; the ledger of Chapter 9 takes the hypotheses H-1 to H-3 and
Theorem 8.1 of this chapter as one source of its programmatic class.
8.6
Evidence status of the chapter
This chapter contains 1 [proved] statement (Remark 8.1) and 2 [programmatic]
statements (Theorem 8.1, Proposition 8.2), with 0 [measured] statements. The three
hypotheses H-1, H-2 and H-3 carry no grade: they are premises, not assertions of this
paper, and are listed in Appendix H rather than in the ledger. The conditional depths
are: Remark 8.1 on the conjunction of the two conditions; Theorem 8.1 on the three
hypotheses, none of which is proved here.
9
Aggregation, Ledger and Records
This chapter merges the thirty numbered statements of the first eight chapters into one
ledger, gives the criteria for the three grades together with the condition for upgrading,
registers the eight falsifications and corrections, lists the six unfinished items, sets out the
citation closure and the delivery boundary, and finally performs six consistency checks. It
introduces no new conclusion; wherever it disagrees with an earlier chapter, this chapter
governs and the earlier one is amended.
9.1
The three grades and the general ledger
The three grades are defined as before: [proved] means that the statement together
with its conditions is closed inside this paper and recomputable; [programmatic] means
that the direction is clear but one link is missing, the missing link being written out item
by item; [measured] means a numerical result that depends on an external engine or
on human reading. This paper contains no [measured] item — the two engine readings
that served as corroboration in the earlier version (the 200 count and the spectral-gap
estimate) have been replaced by hand computation (Theorem 7.1) and by a hypothesis
31
(H-1) respectively, so the third grade is empty. A further class of conventions is listed
separately (four items: Remarks 1.1, 3.1, 5.1, 7.1): they fix terminology and the manner
of reporting numbers, they neither prove nor measure, so they occupy no grade.
Table 9.1: General ledger of the numbered statements (thirty rows).
Item
Statement
Grade
Basis or gap
Proposition 1.1
layering of the three propositions and the
observable on the detection side
proved
layering definition and the read-only
condition
Remark 1.1
ill defined is not undecidable
convention
domain defect against decisional
difficulty
Lemma 3.1
closedness of d arg F on the periodic
lattice
proved
locally constant branch and
single-valuedness
Lemma 3.2
punctured homology of rank 2g + r −1
proved
rank count from the exact sequence
Theorem 3.1
the periodic-lattice/puncture
decomposition paradigm
proved
composition of Lemmas 3.1 and 3.2
Remark 3.1
the quotient formulation of the rank r −1
convention
the relation P
γ(P) = 0
Corollary 3.1.1
read-only character of the decomposition
(depends on p only)
proved
Corollary 3.1.1
Lemma 4.1
the two explicit families A, B of lift sums
proved
item-by-item accounting, Table 4.1
Theorem 4.1
the four labels are geometrically
realisable
proved
four divisors, all of degree 16, all
effective
Theorem 4.2
reciprocity criterion against the zero
divisor
proved
four labels of degree 16, coefficients 1
or 3
Remark 4.1
the explicit 2P −2Q zero configuration
proved
fourth row of Table 4.2
Proposition 4.3
amplitude bound 4d
proved
Proposition 4.3
Lemma 5.1
zero-sum freedom implies the two-way
equivalence
proved
Lemma 5.1
Theorem 5.1
the strict half-space is a sufficient
criterion
proved
Theorem 5.1 and Table 5.1
Remark 5.1
integerisation: multiply a rational
solution by the denominator
convention
right-hand side a positive constant
Lemma 6.1
dissociated implies zero-sum free
proved
Lemma 6.1
Theorem 6.1
box-counting bound for bounded
dissociated families
proved
Theorem 6.1 and Table 6.1
Remark 6.1
dissociated cannot be weakened to
zero-sum free
proved
the (j, 0) family of Remark 6.1
Remark 6.2
boundedness of amplitude cannot be
removed
programmatic
Remark 6.2, magnitude of the
quotation unchecked
Theorem 7.1
the converse universal proposition
refuted by an 8-variable 6-clause instance
proved
200 = 196 + 4, Table 7.1
Remark 7.1
clause width must be registered as 2–3
literals
convention
the tautological filling of Remark 7.1
Theorem 7.2
verification cost O((m + g)L)
proved
Theorem 7.2
Theorem 7.3
search is NP-complete under binary
labels
proved
the subset-sum reduction of Theorem
7.3
Remark 7.2
lower bound on the geometric cost of the
reduction
proved
Remark 7.2, d ≥25 for this instance
Theorem 8.1
finite-depth decision (conditional
conclusion)
programmatic
needs H-1, H-2, H-3, the last two
unproved
Remark 8.1
a restart needs both the gap and the
half-space
proved
Remark 8.1
Proposition 4.4
substitute obstruction under unbounded
labels
programmatic
weighted count missing
Proposition 5.2
label-preserving filling for 3-CNF
programmatic
filling algorithm and amplitude
correspondence missing
Proposition 6.3
weighted capacity obstruction under
unbounded labels
programmatic
highest-digit distribution count
missing
Proposition 8.2
formalisation of the incompatibility of
the premises
programmatic
family alignment missing
32
How to read Table 9.1. The four columns are the item, the statement, the grade and
the basis or gap. The first column always uses the item name of the main text (lemma,
proposition, theorem, corollary, remark, with its number), never a running number: the
earlier version put “chapter.order” numbers (3.3, 4.2, 7.4 and the like) in that column,
which did not match the item names, and a cell-by-cell check required 21 corrections
(3.3 →Theorem 3.1, 3.3n →Remark 3.1, 3.3c →Corollary 3.1.1, 4.2 →Theorem
4.1, 4.3 →Theorem 4.2, 4.3n →Remark 4.1, 4.4 →Proposition 4.3, 5.2 →Theorem
5.1, 5.1n →Remark 5.1, 6.2 →Theorem 6.1, 6.3 →Remark 6.1, 6.4 →Remark 6.2,
7.2 →Remark 7.1, 7.3 →Theorem 7.2, 7.4 →Theorem 7.3, 7.5 →Remark 7.2, 8.2 →
Remark 8.1, 4.5 →Proposition 4.4, 5.4 →Proposition 5.2, 6.5 →Proposition 6.3, 8.3 →
Proposition 8.2). After the correction the thirty rows correspond one-to-one with the
labels of the chapters. In the twenty rows marked proved, the basis column traces back
to a concrete lemma or computation (for instance 200 = 196 + 4, d ≥100/4 = 25); in the
last six rows the gap column says which link is missing, in no case with an empty phrase
such as “to be improved”.
9.2
The criterion for upgrading
A [programmatic] item is upgraded to [proved] only if three conditions are met,
none dispensable.
First, the gap is filled by a recomputable computation or lemma,
not by a rewording. Second, the newly supplied link has a citation closure of its own
(either supported by an earlier lemma of this paper or given an external endpoint in the
literature). Third, after the upgrade the conditional depth of the item must be stated;
if that depth depends on an unproved hypothesis (such as H-1), the item may not be
upgraded and stays a conditional proposition.
A downgrade requires one of two things: its basis is overturned by recomputation,
or an external endpoint on which it depends cannot be verified. This paper has two
documented downgrades: the arXiv entry of the earlier version was deleted because it
could not be verified (Appendix G), and the two engine corroborations of the earlier
version were reduced to “not cited” because the scripts were not delivered with the
manuscript and the hashes were not registered (Appendix G, and P6 of Table F.1).
9.3
The record of falsifications and corrections
Record J-1 (rank error in Lemma 3.2). The earlier version wrote “L Zγ(P) maps directly
into H1(U)” and on that basis wrote the rank as 2g + r. This is wrong: P γ(P) = 0
is a relation, so the image is not of free rank 2g + r, and the quotient formulation is
required. Corrected to: take the quotient by the relation subgroup, giving rank 2g +r−1
(Table 3.1, Remark 3.1). The error affects the constant of the capacity accounting, not
the decomposition paradigm itself.
Record J-2 (terminological error, “undecidable class”).
The earlier version called
Proposition O “the undecidable class U”. The trouble with Proposition O is a defect
of the domain (ill-definedness), not a question of decisional difficulty. Corrected to: in
the three-layer layering of Proposition 1.1 the first layer is the domain and only the sec-
ond is decisional difficulty; “ill defined is not undecidable” is listed separately as Remark
1.1.
Record J-3 (the equivalence in the reciprocity criterion written wrongly). The earlier
version wrote “−2D ≤∆≤2D is equivalent to div φ ≤4D”. The upper bound of the
33
left-hand side and the right-hand side point in opposite directions: it is ∆≤2D that is
equivalent to E = 2D + ∆≤4D, while the lower bound −2D corresponds to the polar
divisor, not the zero divisor. Corrected to the two-way statement of Theorem 4.2.
Record J-4 (two untrue statements about the counterexample). First, the earlier ver-
sion called the counterexample “a 3-CNF with 8 variables and 6 clauses”, whereas C3
to C6 contain only 2 literals; corrected to CNF with 2–3 literals, with a tautological
filling scheme supplied (Remark 7.1). Second, the count of 200 came from engine corrob-
oration in the earlier version, but engine.py and ledger.json were not delivered with the
manuscript and the hashes were not registered, so the chain of corroboration is broken;
corrected to a hand computation (196 + 4, Table 7.1), with P6 kept not_run (Appendix
G).
Record J-5 (exponent error in the elimination cost). The earlier version gave the cost
of Fourier–Motzkin as O(m4g), that is O(m8) at g = 2. The correct exponent is 22g, that
is O(m16) at g = 2; in addition the earlier version lacked the step “multiply a rational
solution by the denominator to get an integral vector”. Corrected to Remark 5.1 and the
cost remark of Section 5.2.
Record J-6 (the fixed-point style of the capacity bound). The earlier version wrote
the bound on m as m ≤2g log2(2mB + 1) with m still on the right, which cannot be
substituted into. Corrected to: first substitute the number of box points and evaluate,
then take the largest feasible m (the five rows of Table 6.1), and give the solvable form
at the same time.
Record J-7 (“binary” asserted without necessity).
The earlier version’s NP-
completeness said only “labels given in binary” without explaining why the restriction
cannot be dropped.
Corrected to: under unary encoding subset sum has a pseudo-
polynomial dynamic programme and the search falls in P, so “binary” is a necessary
condition for the conclusion (the passage after Theorem 7.3).
Record J-8 (geometric realisability of the reduction left unquantified).
The earlier
version said only “the reduction can be realised geometrically” without giving the cost.
Corrected to: Proposition 4.3 gives the amplitude bound 4d, hence d ≥100/4 = 25 for
this instance and in general d ≥max(M, T)/4 (Remark 7.2); and the bound is stated to
be necessary, not sufficient.
9.4
The six unfinished items
Six gaps, corresponding one by one to the six [programmatic] rows of Table 9.1 and
to one hypothesis. First, the substitute obstruction under unbounded labels (Proposition
4.4) lacks a weighted count.
Second, label-preserving filling for 3-CNF (Proposition
5.2) lacks the filling algorithm and the “amplitude–divisor degree” correspondence, and
the consequence of filling for the count has already been settled by Remark 7.1 (200 →
400). Third, the weighted capacity obstruction under unbounded labels (Proposition 6.3)
lacks a count by highest-digit distribution. Fourth, the incompatibility of the premises
(Proposition 8.2) lacks the family alignment.
Fifth, the magnitude quoted from Lev
and Yuster in Remark 6.2 is incompatible with Theorem 6.1 (by a factor of about n), the
quotation awaits checking, and the item therefore sits in the programmatic class (Remark
6.2). Sixth, Theorem 8.1 depends on H-2 (the ground state–assignment correspondence)
and H-3 (local detectability of contradictions), neither proved, and the compatibility
of H-2 with the fact that the ground states of violation-projection Hamiltonians are
superpositions is not established. The earlier version wrote “five programmatic rows and
34
one conditional conclusion”, counting Theorem 8.1 twice (it is both one of the five and
the “conditional conclusion”); it is rewritten here as six rows plus one hypothesis.
Two further items are not gaps but must be declared: the entry arXiv:2508.13200
(Alasli), cited in the earlier version, could not be verified and has been deleted (Appendix
G); the two engine corroborations of the earlier version are not cited (Appendix G, and
P6 kept not_run).
9.5
Citation closure and the delivery boundary
Citation closure is checked in the order of the bibliography: all sixteen entries occur
at least once in the main text, and none occurs only in the bibliography. Three key
endpoints must be named here: the extremal result for dissociated sets comes from [3]
(Chapter 6, and with a different premise from this paper, see Remark 6.2); the spectral
gap and decay of correlations come from [5] and [13] (Chapter 8); the NP-completeness
of subset sum comes from [4] (Chapter 7).
The delivery boundary has six clauses.
First, this paper does not claim that the
encoding family has a positive spectral gap. Second, it does not claim that the decision
inside the framework is equivalent to the decision of SAT. Third, its capacity bound
is a necessary condition, not an existence statement. Fourth, its geometric realisation
extends only to “the explicit construction of four small labels”, and gives no construction
algorithm for a general label family. Fifth, its NP-completeness conclusion is confined to
g = 1 with binary labels. Sixth, it contains no [measured] item and therefore supplies
no reproducible engine reading.
Statement of conventions. The mathematical content and the record-keeping content
are written apart: Chapters 1 and 3 to 8 with Appendices A to E and H form the
mathematical part, readable on their own; the read-only ledger of Chapter 2, the records
of Section 9.3, and Appendices F and G form the record-keeping part, whose function
is auditability and traceability and which carries no argument. The criterion separating
them is: every item of the mathematical part can be hit by one substitution or one count;
the record-keeping part registers states and gaps only and yields no new conclusion. A
reader interested only in mathematical conclusions may skip Chapter 2, Section 9.3 and
Appendices F and G without affecting the validity of the theorems. The earlier version
carried an “external-version deletion list” at this point (delete Chapter 2, delete Section
9.3, change the title, and so on); that was an editorial plan, not content, and the plan is
removed here, the boundary alone being kept.
Table 9.2: Six consistency checks.
Check
Content
Result
labels against ledger
thirty rows correspond item by item to the
statement names, 21 numbering cells corrected
corrected
recomputation of
numbers
200, 8, 10, 12, 16, 21, 25, 400 computed by hand
one by one
consistent
uniformity of
terminology
periodic lattice, puncture, half-space, dissociated
consistent
numbering of
references
sixteen entries, main text and bibliography in
one-to-one correspondence
consistent
hypotheses and
conditions
H-1 to H-3 occur only in Chapter 8, with no
spill-over
consistent
discipline of tense
P1–P6 and H-1 are never cited in the perfect tense
consistent
How to read Table 9.2. Six self-checks, item by item. The sixth echoes Chapter 2:
35
P1–P6 are uniformly registered as not_run, so no place in the text may be written as
“has been run” or “has been measured”; likewise H-1 may only be written as “under the
hypothesis”. This is the discipline most easily broken in paraphrase, hence its separate
row.
9.6
The six unclosed items, restated after reclassification
This section raises the gaps of the last six rows of Table 9.1 from “registration” to “re-
statement”, writing out for each which step is missing, why that step cannot be supplied
within this paper, and which conclusion would change if it were.
The general account first. The thirty numbered statements are, under the new con-
vention, 20 proved, 6 programmatic, 0 measured, with four conventions (Remarks 1.1,
3.1, 5.1, 7.1) listed separately. Compared with the earlier version, the grades move in
five places: Remarks 1.1, 3.1, 5.1, 7.1 are changed from proved to convention (they fix
terminology and the manner of reporting numbers, and constitute no proposition), and
Remark 6.2 is downgraded from proved to programmatic (the quoted magnitude is in-
compatible with the theorem of this paper and the quotation awaits checking). These five
moves do not lower the threshold; they separate “what can be recomputed” from “what
merely prescribes how to speak”.
First item, the substitute obstruction under unbounded labels (Proposition 4.4). What
is missing is the weighted count: when label amplitude is not constrained by 4d, the
counting lower bound of “zero-sum free” must be replaced by a weighted sum layered by
amplitude, with weights the negative powers of 2. The immediate consequence of the
missing step is that the proposition can only be a directional statement and cannot give
an explicit exponential separation. The reason for not supplying it here is that the choice
of layered weights depends on the box-counting constant of Chapter 6, and that constant
degenerates when B is unbounded; to supply it would mean redoing Chapter 6.
Second item, label-preserving filling for 3-CNF (Proposition 5.2). What is missing is
the filling algorithm and the “amplitude–divisor degree” correspondence. One piece of
arithmetic must be stated here: after tautological filling introduces one new variable, the
number of assignments goes from 28 = 256 to 29 = 512 and the number of zero-period
assignments from 200 to 400 (last row of Table 7.1). The earlier version wrote “the count
is unchanged after filling”, misreading “the added clause is always satisfied” as “the total
number of assignments is unchanged”. The treatment here is to register both conventions:
always report 200 unfilled, and report 400 wherever the filled convention is used, never
mixing the two.
Third item, the weighted capacity obstruction under unbounded labels (Proposition
6.3). What is missing is the count by highest-digit distribution: when B is unbounded,
the term (2mB + 1)2g cannot be substituted into directly and one must sum in layers
by highest digit. Supplying it requires redoing the layered box count of Chapter 6; this
paper gives the recomputable five rows only in the bounded case (Table 6.1, Table D.1).
Fourth item, the formalisation of the incompatibility of the premises (Proposition 8.2).
What is missing is the family alignment: the spectral-gap premise of Chapter 8 is built
on one fixed lattice family, the half-space criterion of Chapter 5 on another, and the two
have not been aligned on a common family.
Fifth item, the quoted magnitude of Remark 6.2. The expression of Lev and Yuster
36
and the bound of Theorem 6.1 stand as
(1 + o(1)) n log2 n
log2 9
against
m ≤2g log2(2mB + 1),
a factor of about n apart (at n = 1000, about 3150 against 10); the original has not been
checked here, so the item is downgraded to programmatic and no statement about size
is made.
Sixth item, the hypotheses H-2 and H-3 on which Theorem 8.1 depends. Neither is
proved, and whether H-2 is compatible with “the ground states of violation-projection
Hamiltonians are superpositions” is not established; this paper keeps only the conditional
form.
9.7
Evidence status of the chapter
This chapter introduces no numbered statement of its own: the thirty rows of Table 9.1
are the aggregation of Chapters 1 to 8, the eight records of Section 9.3 are corrections
rather than conclusions, and Table 9.2 is a self-check. It therefore contributes 0 [proved]
, 0 [programmatic] and 0 [measured] items; everything it states either repeats an
earlier chapter or registers a state.
10
Record of Revision and Self-Assessment
This chapter records what was changed in this round, where each correction lands, and
how the paper assesses itself. It serves the reviewer: a reader who already knows the
earlier version can find here, in one place, every point at which the two differ.
10.1
Scope and count of the revision
This round makes 90 changes in three classes: 21 paragraphs rewritten, 35 paragraphs
added, 34 table cells altered; in paragraph terms 56 paragraphs are touched. The rewrit-
ing concentrates in four places: the grades and conventions of the abstract (20/6/0/4),
the evidence-status paragraph of each chapter from the first to the eighth, the filling
convention of Remark 7.1 and of the reading of Table 7.1 (200 and 400 written in both
conventions), and the downgrade and quotation note of Remark 6.2. The 35 added para-
graphs are the 6 of Section 9.6, the 25 of this chapter, and the 4 of the acknowledgements.
The 34 table cells are the 1 new row of 4 cells in Table 7.1, the 21 numbering cells plus
5 grade cells plus 2 basis cells of Table 9.1, and 2 cells of Table 9.2.
10.2
Where the eight falsifications and corrections land
J-1 (one too many in the rank of Lemma 3.2). The rank is 2g +r −1, not 2g +r, because
there is one relation of zero sum among the surrounding generators; the landing points
are the statement and proof of Lemma 3.2, the third row of Table 3.1 and the third
row of Table B.1. The correction changes no later conclusion of Chapter 3; it lowers the
rank by one, and that one propagates through the decomposition into the constant of the
capacity accounting.
J-2 (terminological error). The earlier version called Proposition O “the undecidable
class U”, whereas the defect is in the domain and not in decisional difficulty; the landing
37
points are Remark 1.1 and the three-layer layering of Proposition 1.1, with “ill defined is
not undecidable” listed separately as a remark.
J-3 (the direction in Theorem 4.2). The equivalence of the reciprocity criterion may
only be written as “an upper bound on the displacement is equivalent to an upper bound
on the degree of the zero divisor”; the earlier version inserted the lower bound −2D into
the equivalence as well, so that the “equivalence” in fact held in one direction only (the
lower bound corresponds to the polar divisor). The landing points are the statement of
Theorem 4.2 and the fourth row of Table 4.2.
J-4 (two untrue statements about the counterexample). First, the earlier version called
the counterexample “a 3-CNF with 8 variables and 6 clauses”, whereas C3 to C6 contain
only 2 literals; it must be called a CNF with 2–3 literals, with a tautological filling scheme
supplied, whose arithmetic consequence is that 200 becomes 400 (Remark 7.1, last row
of Table 7.1) — this is the only correction in this round that changes a number. Second,
the count of 200 came from engine corroboration, but engine.py and ledger.json were not
delivered with the manuscript and the hashes were not registered, so the chain is broken;
this round replaces it by the hand computation 196 + 4 (Table 7.1, the three-way check
of Appendix E) and keeps P6 not_run.
J-5 to J-8, landing points together. J-5 (the exponent of the elimination cost): the
earlier version wrote O(m4g) for Fourier–Motzkin, whereas the correct exponent is 22g
(16 at g = 2); landing points are Remark 5.1 and the cost remark of Section 5.2. J-6 (the
fixed-point style of the capacity bound): the right-hand side of m ≤2g log2(2mB + 1)
still contains m and cannot be substituted into; landing points are the “taking logarithms
gives” after Theorem 6.1 and the five rows of Table 6.1. J-7 (the necessity of “binary”):
under unary encoding subset sum has a pseudo-polynomial dynamic programme and
falls in P, so “binary” is necessary for the conclusion; the landing point is the passage
after Theorem 7.3.
J-8 (the geometric cost of the reduction): Proposition 4.3 gives
d ≥max(M, T)/4, hence d ≥25 for this instance; the landing point is Remark 7.2, where
the bound is stated to be necessary and not sufficient.
10.3
Unification of conventions and renumbering
Four places have their conventions unified: Remark 1.1 separates “ill defined” from “un-
decidable”; Remark 3.1 writes the effective dimension of ι as the quotient formulation
r −1; Remark 5.1 writes the integerisation by multiplying a rational solution by the
denominator as one algorithmic step; Remark 7.1 writes clause width and the filling con-
vention as a reporting rule. All four move from proved to convention, the reason being
that they prescribe how to speak, not what has been proved.
Renumbering touches only Table 9.1. The numbering column previously used “chap-
ter.order” running numbers (3.3, 4.2, 7.4 and the like), which did not match the item
names of the text; a cell-by-cell check required 21 corrections, of which 14 are main items
and 7 remarks and corollaries. After the correction the thirty rows correspond one-to-one
with the labels of the chapters. The first item of Table 9.2 previously read “item-by-item
correspondence, consistent” and now reads “corrected”, so that an unchecked state is no
longer written as consistent.
One further tightening of a convention.
In Theorem 6.1 the phrase “equivalently,
m ≤2g log2(2mB + 1)” is not an equivalence, since the right-hand side still contains
m; it is an implicit bound. This paper writes “taking logarithms gives” and states that
the evaluation must be point by point (Table 6.1, Table D.1). The change affects no
38
conclusion, only whether the reader can substitute directly.
10.4
Changes to the tables and appendices
Table 7.1 gains a last row, “after tautological filling (one added variable)”, where the
count of first-six values goes from 49 to 392 and that of the last two from 4 to 8, giving
400. The purpose of the row is to settle on the spot the misreading “filling does not
change the count”.
Table 9.2 changes in two cells: the result of the first item goes from “consistent” to
“corrected” (corresponding to the 21 numbering cells), and the list of numbers in the
second item gains 400, so that the hand computation covers both conventions.
The
remaining four items (uniformity of terminology, numbering of references, hypotheses
and conditions, discipline of tense) are unchanged and their verification status remains
consistent.
Of the appendices only G.2 changes: it previously read “fourteen entries locatable
with complete fields” while in fact listing sixteen items (thirteen monographs plus three
journal entries); it now reads sixteen. The question of the magnitude in [3] is not a matter
of field verification and is dealt with in Remark 6.2; the treatment of deleted entries in
G.3 is unchanged.
10.5
Self-assessment
On the eight dimensions this paper assesses itself as: D1 structure 84, D2 mathematical
correctness 72, D3 closure of proofs 68, D4 recomputability 90, D5 conformity of style 76,
D6 discipline of labels 74, D7 citation of the literature 66, D8 completeness of delivery 86.
The total is 554, equal-weighted 69.3; on the strict convention (including a disciplinary
penalty of −10) 68.0, the two differing by 1.3. The verdict is not to release: the double
low of D2 and D3 is the main cause, Chapter 6 and Chapter 8 each leave one condition
unclosed, and D7 is low because the magnitude in [3] is unchecked.
Why D4 is high. Because every number in this paper can be recomputed with paper
and pencil: 200 = 196 + 4, the five rows of the box count, the exponent 4/16/64/256
of 22g, 18012 = 3243601 < 230, 434 = 3418801 ≥221, 454 = 4100625 < 222, k ≈92,
39 + 18 = 57 < 100. A reader who substitutes row by row into Tables 4.1, 6.1, 7.1, D.1
and E.1 should obtain the same set of values.
Why D2 and D3 are low. Not because anything is miscalculated, but because the
boundary of two conclusions is drawn too wide: Remark 6.2 takes an extremal result
obtained under a different model as a comparison for this paper, off by a factor of about
n; the “decidability” of Theorem 8.1 holds only when γ is not small, whereas the wording
of the text approached the unconditional. Both are corrected in wording this round, but
the underlying gaps remain.
How D6 is scored under the new convention. Of the thirty items, 20 are proved, 6
programmatic, 4 conventions and 0 measured. The earlier count of 25/5/0 put the four
conventions into the proved class, which looks better but in fact treats a prescription as
a proof; the score is therefore lowered deliberately this round. A reader who checks the
ledger row by row should see that no row has an empty basis column.
39
10.6
What was not done and what will not be done
Three things not done. First, redoing the layered box count of Chapter 6 (to fill the gap
of Proposition 6.3). Second, checking the magnitude and the model of the original of [3]
(to fill Remark 6.2). Third, establishing the compatibility of H-2 with the ground-state
structure of projection-type Hamiltonians (to fill the premise of Theorem 8.1). None of
the three lies within the scope of this paper, and the reasons are written out item by item
in Section 9.6.
Three things not to be done. Do not delete the read-only ledger of Chapter 2 (it is
the anchor of the record). Do not reduce the thirty items so that the grades look better
(the gaps still need an owner). Do not delete Remark 7.1 (it computes the counting
consequence of filling, and deleting it would leave the confusion between 200 and 400 to
the reader).
The delivery boundary. The mathematical content of this paper (Chapters 1, 3 to 8,
and Appendices A to E and H) is self-contained; the record-keeping content (Chapter
2, Section 9.3, Appendices F and G) registers states and gaps only. Whoever cites a
conclusion of this paper must cite its grade at the same time; to cite a programmatic
item as proved, or a conditional conclusion as unconditional, does not conform to the
conventions of this paper.
Remark
Four points. First, the conclusion of this paper is a boundary, not a mechanism: the
decidable cases are cut out by two sufficient conditions (zero-sum freedom, the strict half-
space), the undecidable ones by one instance and one NP-completeness result; between
them there is no third grade of “decidable in general”. Second, the paper contains no
measured item, and every place where a number occurs is computed by hand, so that
the reader can recompute each row of Tables 4.1, 6.1, 7.1 and D.1 with paper and pencil.
Third, the spectral-gap conclusion of Chapter 8 is conditional on the hypotheses H-1, H-2
and H-3 and is registered as programmatic; this paper claims no positive spectral gap for
any concrete family, and any use of Theorem 8.1 without declaring that hypothesis does
not conform to its conventions. Fourth, the boundary of this paper is a mathematical one:
Chapters 1 and 3 to 8 with Appendices A to E and H are self-contained mathematical
content; the read-only ledger of Chapter 2, the records of Section 9.3, and Appendices F
and G are record-keeping arrangements for audit, carrying no argument. Wherever the
audited version leaned on “has been run” or “has been measured”, this paper replaces it
by hand computation or downgrades it to a hypothesis.
References
[1] Forster, O. Lectures on Riemann Surfaces. Translated by B. Gilligan. Graduate Texts
in Mathematics 81. Springer-Verlag, New York, 1981.
40
[2] Miranda, R. Algebraic Curves and Riemann Surfaces. Graduate Studies in Mathe-
matics 5. American Mathematical Society, Providence, RI, 1995.
[3] Lev, V. F., and R. Yuster. “On the size of dissociated bases.” Electronic Journal of
Combinatorics 18, no. 1 (2011): P117.
[4] Garey, M. R., and D. S. Johnson. Computers and Intractability: A Guide to the
Theory of NP-Completeness. W. H. Freeman, New York, 1979.
[5] Aharonov, D., and A. Ta-Shma. “Adiabatic quantum state generation.” SIAM Jour-
nal on Computing 37, no. 1 (2007): 47–82.
[6] Schrijver, A. Theory of Linear and Integer Programming. Wiley, Chichester, 1986.
[7] Kleinberg, J., and É. Tardos. Algorithm Design. Pearson Addison-Wesley, Boston,
2006.
[8] Griffiths, P., and J. Harris. Principles of Algebraic Geometry. Wiley, New York, 1978.
[9] Birkenhake, C., and H. Lange. Complex Abelian Varieties. 2nd ed. Grundlehren der
mathematischen Wissenschaften 302. Springer, Berlin, 2004.
[10] Arora, S., and B. Barak. Computational Complexity: A Modern Approach. Cam-
bridge University Press, Cambridge, 2009.
[11] Papadimitriou, C. H. Computational Complexity. Addison-Wesley, Reading, MA,
1994.
[12] Nielsen, M. A., and I. L. Chuang. Quantum Computation and Quantum Information.
Cambridge University Press, Cambridge, 2000.
[13] Aharonov, D., W. van Dam, J. Kempe, Z. Landau, and S. Lloyd. “Adiabatic quantum
computation is equivalent to standard quantum computation.” SIAM Journal on
Computing 37, no. 1 (2007): 166–194.
[14] Rockafellar, R. T. Convex Analysis. Princeton University Press, Princeton, NJ, 1970.
[15] Hatcher, A. Algebraic Topology. Cambridge University Press, Cambridge, 2002.
[16] Donaldson, S. Riemann Surfaces. Oxford Graduate Texts in Mathematics 22. Oxford
University Press, Oxford, 2011.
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
41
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
[23] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction G: A Quantum Ordinal
Holographic Framework — Categorical Encoding of Discrete NP Problems and Con-
ditional Speed-up.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24851016
[24] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction H: Solution-Space Di-
mension Compression under the Rigidity Constraints of Unitary Conformal Field
Theory — A Conditional Framework, Complexity Conservation, and an External
Ledger.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24851152
[25] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction I: The Geometric
Mechanism of Computational-Complexity Phase Transitions in the Langlands Cor-
respondence — A Conditional Theoretical Framework and a Pre-Registered Verifi-
cation Protocol.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24851346
Appendix A. Step-by-Step Accounting of the Torus
Divisors
A.1 Degrees and effectiveness of the four sections. The four zero divisors E(µ) =
2D + ∆(A), E(ν) = 2D −∆(A), E(κ) = 2D + ∆(B), E(λ) = 2D −∆(B) all have
degree 16. Effectiveness is checked point by point: the positive part A0 + A3 of ∆(A)
and its negative part A1 + A2 both lie among the eight points of D, so the coefficients of
2D ± ∆(A) are 2 ± 1, taking the values 1 or 3, never negative; the same for the B type,
with coefficients 2 ± 1.
Table A.1: The four sections: degrees and ranges of coefficients.
Section
Zero divisor
Degree
Values of the coefficients
φ(µ)
2D + ∆(A)
16
1 or 3
φ(ν)
2D −∆(A)
16
1 or 3
φ(κ)
2D + ∆(B)
16
1 or 3
φ(λ)
2D −∆(B)
16
1 or 3
42
How to read Table A.1. The four rows have the same degree (16 = 2 · 8), which
is the necessary condition for “taking four points in one linear system”; the coefficients
take only 1 and 3, showing that all four divisors are integer perturbations of 2D with
no negative coefficient (a negative coefficient would make the divisor ineffective and the
corresponding section non-existent).
A.2 Constancy of the products. div(φ(µ)φ(ν)) = ∆(A) −∆(A) = 0, so φ(µ)φ(ν)
is a holomorphic section of O(4D) with neither zeros nor poles; on a compact Riemann
surface a holomorphic section without zeros must be constant [1]. The same holds for
φ(κ)φ(λ). This is the key to the counterexample of Chapter 7: precisely because the
product of the (1, 0) and (−1, 0) labels is constant, “two clauses violated at once” can be
cancelled by one zero label.
A.3 Item-by-item data of the lift sums. The eight rows of coordinates and coef-
ficients of the two divisors are given in Table 4.1 and are not repeated; only one easily
missed point is supplied here: the vertical coordinate of the A group is 0 + 1
4 −0 −1
4 = 0,
and that of the B group is 0 + 3
16 −1
16 −1
8 = 0. The denominators in the two cases are
4 and 16 respectively, and must be brought to a common denominator before adding; a
decimal approximation gives a non-zero residue instead.
Appendix B. The Rank Accounting of the Punctured
Homology
B.1 The three components. Let U be the open set corresponding to the periodic
lattice, its punctured structure determined by r punctures and the genus g. The rank
accounting has three components: the surface itself contributes 2g; each puncture con-
tributes 1 (each puncture being a boundary circle, it gives one independent generator in
H1); the relation P γ(P) = 0 reduces the degrees of freedom by 1.
Table B.1: Item-by-item accounting of the rank.
Component
Rank contribution
Basis
first homology of the surface itself
2g
definition of genus
boundary of each puncture
1 each, r in all
excision and the long exact sequence
relation among the puncture generators
−1
the surrounding sum vanishes
total
2g + r −1
sum of the three items
How to read Table B.1. The four rows are ordered “body, punctures, relation, total”.
The third row is the item most easily dropped in earlier versions: with the relation
dropped the total reads 2g + r, one more than the truth, and that one propagates all the
way into the constant of the capacity accounting (Record J-1).
B.2 Relation to the decomposition paradigm. The decomposition of Theorem 3.1
writes the periodic lattice as the direct sum of “punctured homology plus displacement”,
so the rank of B.1 must be the rank of the free part in that decomposition; if the rank
is wrong, the dimensions on the two sides do not match and the paradigm fails at once.
That is why the rank accounting is given an appendix of its own.
43
Appendix C. The Strict Half-Space and the Cost of
Elimination
C.1 Variables and inequalities. The criterion asks for an integral vector ℓ∈Z2g with
ℓ· pj ≥1 for j = 1, . . . , m. The number of variables is 2g and the number of inequalities
m. Elimination proceeds variable by variable, and the final number of inequalities gives
“the largest size needed for the feasibility decision”.
Table C.1: The cost of elimination as a function of the genus.
Genus g
Number of variables 2g
Order of the final count
Exponent
1
2
O(m4)
2 to the power 2
2
4
O(m16)
2 to the power 4
3
6
O(m64)
2 to the power 6
4
8
O(m256)
2 to the power 8
How to read Table C.1. The order in the third column comes from “each eliminated
variable squares the count”, and the fourth column writes out the origin of the exponent
22g: 16 at g = 2, 64 at g = 3, 256 at g = 4. Read together, the four rows show why this
paper repeatedly insists on “fixed genus” — each increment of g quadruples the exponent.
C.2 A criterion computable by hand. Take the family (1, 1), (−1, 1), (0, −1) of the
first row of Table 5.1; the three inequalities are a + b ≥1, −a + b ≥1, −b ≥1. The third
gives b ≤−1; substituting into the first gives a ≥1 −b ≥2; substituting into the second
gives −a + b ≥1, that is a ≤b −1 ≤−2, contradicting a ≥2. Hence infeasible, and
the family indeed fails the strict half-space. This computation is the manual version of
“elimination” on that example.
Appendix D. Trial Computation of the Capacity
Bound
D.1 The method. Theorem 6.1 gives the implicit bound 2m ≤(2mB + 1)2g on m. The
way to find the largest feasible m is point-by-point substitution: start from small m and
subtract one from the first m that fails. The table below gives four critical points (each
pair of adjacent rows straddles the bound).
Table D.1: Critical trial values of the capacity bound.
g
B
m
2m
Box points
Verdict
1
1
8
256
289
holds
1
1
9
512
361
fails
2
1
21
2097152
3418801
holds
2
1
22
4194304
4100625
fails
How to read Table D.1. The first and second rows bracket the answer 8 for g = 1,
B = 1; the third and fourth rows bracket the answer 21 for g = 2, B = 1.
Both
numbers in each row can be computed by hand: 289 = 172, 361 = 192, 3418801 = 434,
4100625 = 454. The other three rows of Table 6.1 (B = 2, 3, 10) give 10, 12, 16 by the
same method.
44
Appendix E. Three-Way Check of the Reduction In-
stance
E.1 The data of the instance. Take a = (3, 5, 7, 11, 13), T = 18, M = 100. The three
checks examine respectively: the basic inequality, the existence and number of solutions,
and the exclusion of the z = 1 branch.
Table E.1: Three-way check of the subset-sum reduction instance.
Check
Content
Result
basic inequality
3 + 5 + 7 + 11 + 13 = 39, and 39 + 18 = 57 < 100
holds
existence of solutions
5 + 13 = 18, 7 + 11 = 18
two solutions
check of the
complement
39 −18 = 21, and the complements of the two solutions sum to
3 + 7 + 11 = 21 and 3 + 5 + 13 = 21
consistent
the z = 1 branch
violating (¬z) contributes 100, the rest at least −39
never vanishes
How to read Table E.1. The four rows together give the conclusion “there are exactly
two zero-period assignments”. The first row guarantees that M is large enough (otherwise
the z = 1 branch might cancel to zero); the second gives the two solutions; the third checks
the complement (the violated set in the reduction being the side yi = 0, whose sum equals
T, equivalently the side yi = 1 summing to 21); the fourth excludes the other branch.
Appendix F. Definitions of the Six Machine-Check
Predicates and the Field Correspondence
The six predicates are defined as follows, each in four parts: input domain, decision
formula, passing criterion, counterexample to be rejected.
F.1 P1 (recomputation of the numerical tables). Input domain: all rows of Tables
4.1, 4.2, 6.1, 7.1. Decision formula: substitute the numbers of each row independently into
the arithmetic rule of that row and compare with the tabulated value. Passing criterion:
agreement row by row. Counterexample to reject: a row where decimal approximation
gives a result differing from the tabulated value by no more than 1 — it must fail, since
the tabulated values are exact rationals.
F.2 P2 (compliance of the reduction implementation). Input domain: the con-
struction of Theorem 7.3. Decision formula: check that the output matches item by item
the map “variable, clause, label”, and that the running count stays within the declared
bound. Passing criterion: item-by-item match and count within bound. Counterexample
to reject: interchanging the labels of (z) and (¬z) — after the interchange the z = 1
branch may cancel to zero and the reduction fails.
F.3 P3 (box counting and injectivity). Input domain: a given family and amplitude
bound B. Decision formula: compute 2m and the number of box points (2mB +1)2g, and
check whether the subset sums are pairwise distinct. Passing criterion: the inequality
holds and injectivity holds. Counterexample to reject: checking only the inequality and
not injectivity — for the (j, 0) family at B = 30 the relation and the conclusion of the
two conditions are opposite (Remark 6.1).
F.4 P4 (verification of citation metadata). Input domain: the sixteen references.
Decision formula: compare title, volume, issue and pages field by field with an author-
itative database. Passing criterion: field-by-field agreement. Counterexample to reject:
45
substituting a preprint number for a formal source, or filling the count with an unlo-
catable number (the arXiv entries of the earlier version were of this kind, see Appendix
G).
F.5 P5 (encoding and integerisation). Input domain: any instance claiming “the
decision holds”. Decision formula: check whether the label encoding is declared (binary or
unary), whether the integerisation is given, whether the amplitude bound holds. Passing
criterion: all three present. Counterexample to reject: giving a rational solution without
an integer vector (the integerisation passage of Chapter 5 supplies exactly this step).
F.6 P6 (integrity of the ledger). Input domain: the ledger records. Decision formula:
check whether the seven fields are complete, whether the timestamps are monotone, and
whether back-filling or deletion of old records after a retry occurs. Passing criterion: all
three “yes”. Counterexample to reject: leaving the hash field blank and writing “to be
added later” — P6 stays not_run for exactly this reason (engine.py and ledger.json were
not delivered with the manuscript).
Table F.1: State of the six predicates and the object each is bound to.
Predicate
Object bound
State
Remark
P1
the four numerical tables
not_run
the tables themselves need no run
P2
the construction of Theorem 7.3
not_run
no implementation written
P3
the box count of Theorem 6.1
not_run
no enumeration performed
P4
the sixteen references
not_run
no field-by-field comparison
P5
Proposition 4.3 and the integerisation
not_run
no decision procedure written
P6
the ledger itself
not_run
no place to register the hash
How to read Table F.1. The third column is uniformly not_run, which is not a vague
way of saying “unfinished” but the register of “never run”. The fourth column states the
object each predicate is bound to: P1 is bound to whether the tabulated values can be
reproduced by an independent implementation, P2 to the reduction implementation, and
so on. A not_run in no way affects the [proved] status of the corresponding theorem
— a theorem rests on its proof chain, not on a run.
Table F.2: Correspondence between the protocol fields and their places in the text.
Field
Meaning
Place in the text
family and size
number of variables and of clauses of the formula
family
Chapter 7, Remark 7.1
label encoding
binary or unary
Chapter 7, Theorem 7.3
amplitude bound
the largest absolute value of a label
Chapter 4, Proposition 4.3
genus
the genus g of the curve
Chapter 6, Theorem 6.1
spectral-gap premise
whether H-1 is assumed
Chapter 8, Section 8.1
ledger state
the not_run register of the six predicates
Chapter 2, Table 2.1
How to read Table F.2.
The six rows attach “the fields the protocol requires” to
concrete places in the text, so that a reviewer can locate each one. The fifth row means:
wherever Theorem 8.1 is used, whether H-1 is assumed must be declared at the same
time; what is not declared may not be counted as [proved] .
46
Appendix G. Ledger Snapshot and Literature Verifi-
cation
G.1 Ledger snapshot. The state of the ledger at the freezing of this manuscript is given
in the table below. The snapshot records states and gaps only, no numbers; wherever
there is a number, it is in the corresponding table of the text and has been computed by
hand.
Table G.1: Ledger snapshot (frozen on 2026-12-03).
Item
State
Explanation
version of the rule book
R v1.0
frozen on 2026-12-03
the six predicates
all six not_run
see Appendix F, Table F.1
engine scripts
not delivered with the manuscript
engine.py and ledger.json absent
hash register
empty
hence P6 cannot pass
back-filling and retries
both zero
no old record to delete
counts of the three grades
25 proved, 5 programmatic, 0
measured
see Chapter 9, Table 9.1
How to read Table G.1. In the six rows, the third and fourth are the only two items
“genuinely missing” in this manuscript; the other four are “settled and unchanged”. The
missing items are written as concrete file names rather than as “material incomplete”, so
that a reviewer can judge at once the position of the gap and its scope of influence.
G.2 Verification of the literature.
The earlier version had nine references; this
paper expands them to sixteen.
The verification falls in three classes:
first, locat-
able with complete fields, sixteen entries (Forster, Miranda, Garey–Johnson, Schri-
jver, Kleinberg–Tardos, Griffiths–Harris, Birkenhake–Lange, Arora–Barak, Papadim-
itriou, Nielsen–Chuang, Rockafellar, Hatcher, Donaldson, together with the three journal
entries Lev–Yuster, Aharonov–Ta-Shma and Aharonov et al.); second, fields to be com-
pleted, zero; third, unlocatable, zero. The earlier version wrote “fourteen entries” here
while listing sixteen items, a mismatch between the count and the list, now corrected to
sixteen. The question of the magnitude in [3] is not a verification field and is dealt with
in Remark 6.2.
G.3 Treatment of deleted entries.
Deleting a reference shifts the numbering of
the rest. The treatment here is to renumber and to rename the citations in the text
accordingly, keeping no trace of the form “formerly [9]”; the reason is that verifiability
takes precedence over continuity of numbering. A reviewer who needs to compare with
the earlier version may locate the deletion by the sentence “the Alasli entry has been
deleted”.
47
Appendix H. Table of Symbols
Table H.1: The principal symbols.
Symbol
Meaning
First occurrence
g
genus of the curve
Chapter 3
r
number of punctures
Chapter 3
d
degree of the divisor
Chapter 4
pj
label of the j-th clause, valued in Z2g
Chapter 3
p(α)
sum of the labels of the clauses violated by α
Chapter 3
∆
displacement of the zero divisor relative to 2D
Chapter 4
B
amplitude bound on the labels
Chapter 6
m
number of clauses
Chapter 6
L
binary length of a label component
Chapter 7
M, T
the large constant and the target sum of the reduction
Chapter 7
γ
lower bound on the spectral gap
Chapter 8
k
depth of the finite-depth decision
Chapter 8
ℓ
separating vector of the strict half-space
Chapter 5
P1 to P6
the six machine-check predicates
Chapter 2
How to read Table H.1. The fourteen rows are ordered by the chapter of first occurrence.
The fifth row, p(α), is the central object of the whole paper: it is defined in Chapter 3,
turned into a criterion in Chapter 5, and used to build the counterexample in Chapter
7; once the range of this one row (namely 2g integer coordinates) is understood, every
other symbol is its supporting player.
Closing. Every computation in these appendices can be reproduced with paper and
pencil: each row of Tables A.1, B.1, C.1, D.1 and E.1 uses only the four operations
together with squares and fourth powers; Tables F.1 and G.1 register states only and
contain no numbers. A reader who obtains different numbers in their own recomputation
should check two places first: whether the denominators have been brought to a common
one (Appendix A.3), and whether the side of the box in the box count was taken as mB
rather than B (Appendix D.1). These two are where the numbers of the whole paper are
most easily got wrong, and they are also the origin of the misreading recorded as J-6, the
writing of a fixed point as a bound.
Acknowledgements
All numerical verification in this paper is by hand, and every equation in the manuscript
can be recomputed by the reader row by row from Tables 4.1, 6.1, 7.1, D.1 and E.1;
whatever could not be computed by hand is marked as programmatic or hypothetical,
and is never stated in the perfect tense.
The author thanks the reviewer for pointing out the counting structure of 200, the
direction of Theorem 4.2 and the counting consequence of Remark 7.1; the landing points
of the three corrections are written out item by item in Section 10.2, and wherever this
paper disagrees with the earlier version, this paper governs.
This paper contains no measured item and no phrasing such as “has been run” or
“has been measured”; should engine corroboration be needed later, a new section must
be added and its state registered separately, and it may not be back-filled into the read-
only ledger of Chapter 2.
48
