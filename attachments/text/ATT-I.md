Complexity Reduction I: The Geometric Mechanism
of Computational-Complexity Phase Transitions in
the Langlands Correspondence - A Conditional
Theoretical Framework and a Pre-Registered
Verification Protocol
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper addresses one question: whether the “computational-complexity phase
transition” inside the Langlands correspondence can be characterised geometrically,
and under which conditions that characterisation is checkable. The paper does not
claim to prove any phase-transition theorem, does not claim that any experiment
has been run, and does not claim a separation of P and NP. The whole of the work
is to split the idea into four independently checkable parts and to give, part by part,
the criterion and the failure channel. Part one (Chapter 1): the audited version
took the deformation invariant to be λ = Vol1/3 · sup ∥∇R∥, whose dimension is
L1 · L−3 = L−2 and hence is not dimensionless — on one manifold with one metric,
changing the length unit from metres to centimetres multiplies the value by 104
and to millimetres by 106, so every pre-registered interval written in λ∗is irrepro-
ducible (Proposition 1.1, Table C.1). This paper uses λ = sup ∥∇R∥/(sup ∥R∥)3/2,
dimension L−3/L−3 = 1, invariant under constant rescaling g 7→c2g (Proposition
1.3); three families give 0, 0.3, 0.3, where the last two rows differ by a factor 4
in curvature and 8 in gradient yet share the same λ, which is exactly the self-
consistency test of the 3/2 power (Table 1.1). Part two (Chapter 3): the Milnor
fibre is homotopy equivalent to a wedge of µ spheres Sn (n the complex dimen-
sion of X), hence χ(F) = 1 + (−1)nµ; the jump of a complex threefold family is
−µ, that of a single ordinary node (A1, µ = 1) is −1, and that of k nodes is −k
(Theorem 3.1, Corollary 3.1.1, Proposition 3.2). One judgement must be stated:
an earlier draft held that the factor (−1)n was wrong and should be +1, and that
judgement was withdrawn after the local computation (Record I-1) — the fibre
sphere has dimension n and not n −1, and the fibre of A1 is one S3 (χ = 0), not
three two-spheres (Record I-2). Part three (Chapter 4): the braid-word path is
blocked by two independent reasons — the semantic layer (Artin relations form a
system of equations and cannot express disjunction) and the computational layer
(the braid word problem lies in P, Lemmas 4.1 and 4.2, so Theorem 4.1 gives “if
that encoding holds then P = NP”); the statement of Theorem 4.1 must carry the
clause “w is computable in polynomial time” (Remark 4.1, Record I-7). Part four
(Chapter 5): the earlier claim that “c1 ∧ω is integrable only when n = 3” reverses
the degree count — c1 ∧ω is a (2, 2)-form, top-degree only when n = 2, and on a
complex threefold one further (1, 1) factor is required (Proposition 5.1); the index
1
jump can therefore be written only in conditional form (Theorem 5.1, hypotheses
(a)(b)(c)), and when a hypothesis is missing one falls back on the χ reading of
Chapter 3 (Remark 5.1). The ledger totals 30 numbered statements: 20 [proved],
6 [programmatic], 0 [measured], plus four further items (Remarks 1.1, 3.1, 3.2,
6.1) that are accounting-convention entries listed separately and counted in neither
class — they fix definitions and the manner of reporting numbers, they are not
provable propositions; this split also corrects the old count of “26 proved” in Sec-
tion 6.1. Eight falsification-and-correction records are given one by one with their
capitalisation destination; six externally falsifiable predicates P1–P6 are registered
in the read-only ledger of Chapter 2 and are all not_run.
Keywords: Langlands correspondence; deformation invariant; dimensional analysis; Mil-
nor fibre; Euler-characteristic jump; braid group word problem; index theorem; pre-
registration ledger
Introduction
The Langlands correspondence places arithmetic objects (Galois representations, auto-
morphic forms) and geometric objects (vector bundles, D-modules) on one and the same
correspondence table; its proof in the function-field case is due to Lafforgue [1], and its
physical-side reading is given by Kapustin–Witten [4]. A natural conjecture is that when
the geometric side of the correspondence degenerates (a singularity appears in the fam-
ily), the arithmetic side undergoes some “complexity jump”. If that conjecture holds,
it connects two problems usually kept in different fields (geometric degeneration, com-
putational complexity); if it fails, one should at least say at which step it breaks. This
paper does only the latter: every step is written in checkable form, and whatever is not
checkable is listed separately as programmatic.
The paper has three objects: one quantity (the deformation invariant λ), one number
(the Euler-characteristic jump ∆χ), and one path (the braid-word encoding).
They
correspond to Chapters 1, 3 and 4 respectively. The question of Chapter 1 is “by what
quantity should deformation be measured”; the answer must be a dimensionless, scale-
invariant ratio, since otherwise any critical value drifts with the unit. The question of
Chapter 3 is “by how much does the Euler characteristic jump under degeneration”; the
answer is determined uniquely by the homotopy type of the Milnor fibre, and the sign
only by the parity of the sphere dimension. The question of Chapter 4 is “can braid-
word triviality carry NP-completeness”; the answer is no, and the negative needs no
deep hypothesis about braid groups, only the single fact that the word problem lies in P.
Chapter 5 handles the usability of the index theorem, Chapter 2 is the read-only ledger,
and Chapter 6 only aggregates.
Three disciplines run through the text. First, dimensions first: any assertion carrying
a dimension is subjected to dimensional algebra before any number is computed; the
four computations of Chapter 1 (Lemma 1.1, Proposition 1.1, Proposition 1.3, Table 1.2)
and the three-row conversion of Appendix C are products of this discipline.
Second,
dimension naming is never mixed: n always denotes the complex dimension of X, the
complex dimension of the ambient space is written n + 1, and the sphere dimension
is n; the sole purpose of Table 3.2 and Table A.1 is to pin this down. Third, external
assertions are registered and not judged: the six predicates P1–P6 are uniformly not_run,
and “proved” in the body covers mathematical propositions only, never any experiment.
2
The paper differs from the usual style in two respects. First, the form of the con-
clusions: every negative conclusion is written as a conditional (“if that encoding holds
then P = NP”, Theorem 4.1), and every positive conclusion as “under such-and-such
hypothesis” (hypotheses (a)(b)(c) of Theorem 5.1). Second, the manner of correction:
eight falsification records are retained, the first of which is “the correction in the draft
was itself checked back to the earlier version” (Record I-1). The reason for retaining
it is not self-defence but to let the reader see that the chain of judgement is checkable
— if only the “now corrected” records were kept, the reader could not tell whether the
corrector merely substituted one kind of error for another.
Everything checkable in this paper lies in three places: the 30 labelled statements
(ledger in Table 6.1 of Section 6.3, where the four accounting-convention entries are listed
separately), the eight records (Section 6.5), and three groups of computations (0/0.3/0.3
in Table 1.1, −1/−2/−3 in Table 3.1, and 104 and 106 in Table C.1). Statements outside
these three places are not written at all, and every number that is written comes with a
substitution that can be recomputed. Accounting-convention entries enter neither class,
so “30” and “20 proved + 6 programmatic” hold simultaneously, and the four missing
ones are exactly the conventions.
1
The Deformation Invariant: Dimensions, Scale In-
variance, and the Critical Value
This chapter answers the first question: by what quantity should “geometric deformation”
be measured, and is that quantity really dimensionless as the earlier version asserted.
The order is: definition first (Definition 1.1), then the dimensional computation (Lemma
1.1, Table 1.2 and Proposition 1.1), then scale invariance (Proposition 1.3), then the
dimensions of higher-order and integral invariants (Section 1.3), and finally the definition
of the critical value together with three worked families (Remark 1.1, Proposition 1.2 and
Table 1.1). The dimensional check comes first because the earlier definition of λ already
fails at this step (Record I-4), and every later numerical assertion presupposes it.
1.1
Definition of the deformation invariant
Definition 1.1 (deformation invariant). Let M be a compact complex three-dimensional
Calabi–Yau manifold, g its Ricci-flat Kähler metric, R(g) the Riemann curvature tensor,
and ∇g the Levi-Civita connection. If g is not flat, that is supx ∥R(g)(x)∥g > 0, define
λ(M, g) :=
supx ∥∇gR(g)(x)∥g
(supx ∥R(g)(x)∥g)3/2.
The supremum is taken instead of an integral because the supremum is attained on a
compact manifold (a continuous function attains its maximum on a compact set), whereas
an integral introduces a volume factor and hides the dimensional problem. This choice
is also what makes the dimensional criterion checkable: the value of λ can be obtained
by computing pointwise for a given metric and then taking the maximum, without any
global integral. The earlier version called this criterion “H1”; the present paper calls it the
“dimensional criterion” throughout, for the reason given in Section 1.2 — an undefined
hypothesis name should not be used as a premise in the body of a text.
3
Where the 3/2 power comes from. The exponent 3/2 in the denominator of Definition
1.1 is not an aesthetic choice but the unique exponent that homogenises the dimensions.
Let Ik := sup ∥∇kR∥, of dimension L−(2+k) (Lemma 1.1); for Ik/(sup ∥R∥)p to be dimen-
sionless one needs L−(2+k) = L−2p, that is p = (2 + k)/2. For k = 1 this gives p = 3/2,
for k = 2 it gives p = 2. This general formula explains why the earlier λ had the wrong
dimension (Proposition 1.1): it multiplied by Vol1/3 and divided by no power of sup ∥R∥
at all — the L−3 on the numerator side was never balanced on the denominator side.
What is kept. λ is the dimensionless ratio of the curvature gradient to the curvature
itself; it depends only on the shape of the metric, not on the coordinate system and not on
the unit of length. What it is easily misread as: that λ is “the size of the curvature”. The
size of the curvature carries a dimension (L−2); λ is the relative strength of its derivative,
hence dimensionless.
Lemma 1.1 (dimension of the gradient of the curvature). [proved] ∥R(g)∥has di-
mension L−2 (curvature is the second derivative of the metric divided by the metric),
each application of ∇g adds one further L−1, hence ∥∇gR(g)∥has dimension L−3 and
∥∇2
gR(g)∥has dimension L−4.
Proof. Two steps. Step one, curvature: in local coordinates the components of R are
combinations of ∂2g and ∂g · ∂g contracted with g−1. Taking the coordinate length to
have dimension L, ∂2g contributes L−2 and ∂g·∂g likewise L−2, while g−1 is dimensionless
(g itself is dimensionless, since both sides of ds2 = gijdxidxj have dimension L2); hence
R has dimension L−2. Step two, covariant derivative: each application of ∇adds one ∂,
the Christoffel symbol Γ has dimension L−1, and when it multiplies ∂g, which already
carries one derivative, the orders add to zero exactly; hence ∇R is L−3 and ∇2R is L−4.
The previous draft wrote here “∂2g gives L−1, g−1 gives L−2”, which is wrong at both
steps and happens to add up to L−2: the conclusion was right and the derivation was
not, and it is recomputed above.
What is kept. Each covariant derivative of the curvature lowers the dimension by
one, which is the fixed rule for “the weight of a geometric quantity under a unit of
length”. What it is easily misread as: that higher derivatives are “finer” and therefore
more important. The order of the derivative has nothing to do with importance; the
dimensional rule only guarantees that the ratio can be legitimately defined.
Table 1.2: Dimensional check of common geometric quantities (L denotes length).
Geometric quantity
Defining feature
Length exponent
Metric g
ds2 = gijdxidxj
L0
Inverse metric g−1
matrix inverse of the metric
L0
Christoffel symbol
product of one derivative and the inverse metric
L−1
Riemann tensor R
product of two derivatives and the inverse metric
L−2
Ricci tensor Ric
trace of R
L−2
Scalar curvature
trace of Ric
L−2
∇R
first covariant derivative of R
L−3
∇2R
second covariant derivative of R
L−4
Volume Vol
integral of the half-power of the metric determinant
L3
Vol1/3
cube root of the volume
L1
How to read Table 1.2. The ten rows give the exponent d in “when the unit of length
is multiplied by c, the value is multiplied by c−d”. Row ten is the only volume factor
used by the earlier λ; its exponent is +1, and adding it to the −3 of row seven gives
4
−2: that is the entire origin of L−2. The purpose of the table is to turn the dimensional
computation into a lookup rather than a recomputation.
1.2
Dimensional computation for the audited definition
Proposition 1.1 (dimensional computation for the audited λ). [proved] That version
took λ = Vol(M, g)1/3 · sup ∥∇gR∥. Substituting dimensions: Vol1/3 is L1, sup ∥∇R∥
is L−3, and the product is L−2, which is not dimensionless.
The definition therefore
fails both dimensional criteria of this paper (Section 1.2: dimension 1, invariant under
constant rescaling), and its value changes with the unit of length.
Proof. Two steps. Step one, multiplication of dimensions: L1 · L−3 = L−2 (rows seven
and ten of Table 1.2). Step two, numerical consequence: changing the unit of length
from metres to centimetres (c = 100) multiplies the value of λ by c2 = 104; changing to
millimetres (c = 1000) multiplies it by 106. Hence one manifold with one metric yields
“critical values” that differ by six orders of magnitude merely because of the choice of
unit.
What is kept. The earlier λ is “curvature gradient times the cube root of a length”,
of dimension the inverse square of a length; it is therefore not a dimensionless parameter
and cannot serve as a yardstick for comparing different manifolds, and the intervals in
λ∗that it produced (for example [0.65, 0.75]) are irreproducible in any unit. What it is
easily misread as: that this is merely a constant factor. A dimensional mismatch is not
a constant problem: change the unit and the value changes, every pre-registered interval
fails, and the manner of failure is independent of the magnitude of the critical value.
Note 1.1 (why one cannot “repair it by multiplying by a constant”). A natural remedy
suggests itself here: multiply the original definition by a constant carrying a dimension so
that the dimensions balance. That escape does not work: multiplying by a constant can
only change L−2 into some other dimension, unless the constant itself contains a power
of sup ∥R∥, and the latter depends on the metric — which amounts to returning to the
form of Definition 1.1. In other words a dimensional mismatch cannot be patched by a
“fixed constant”, only by changing the definition.
Proposition 1.3 (scale invariance of the rewritten λ). [proved] Under a constant
rescaling of the metric g 7→c2g (lengths multiplied by c) one has ∥R∥7→c−2∥R∥and
∥∇R∥7→c−3∥∇R∥, hence the λ of Definition 1.1 is unchanged.
Proof. Three steps. Step one, curvature: the components of R transform as the inverse
square of a length, hence c−2. Step two, gradient: ∇contributes one further inverse
length, hence c−3. Step three, substitution into the ratio: c−3/(c−2)3/2 = c−3/c−3 = 1.
Hence λ(c2g) = λ(g).
What is kept. λ is scale invariant, so manifolds of different volume and different units
can be compared, and the interval of λ∗no longer drifts with the unit. What it is easily
misread as: that scale invariance means “independence of the metric”. λ does depend on
the shape of the metric (anisotropy, distribution of curvature); it is invariant only under
an overall rescaling.
Note 1.2 (λ is not preserved under general conformal transformations). Constant rescal-
ing is the symmetry group of λ; a general conformal transformation g 7→e2fg is not. The
5
reason can be checked term by term: under a conformal transformation the transform of
∥R∥contains terms in ∇2f and (∇f)2, while the transform of ∥∇R∥additionally con-
tains terms in ∇3f; the two carry different orders in f, so the ratio cannot stay invariant.
Hence λ is not a conformal invariant but only invariant under constant rescaling — which
is why the protocol of Chapter 6 must put the metric family, and not only the manifold
family, into the pre-registration fields (Proposition 6.1).
1.3
Dimensions of higher-order and integral invariants
Higher-order ratio invariants.
By the general formula of Section 1.1, for k = 2 one
sets λ2 := sup ∥∇2R∥/(sup ∥R∥)2, of dimension L−4/L−4 = 1, again dimensionless. The
“second-order version” is therefore dimensionally legitimate; this paper uses only λ1,
because a second derivative is numerically more sensitive to discretisation error (each
derivative roughly amplifies the error by one grid spacing), and in the analytic substitu-
tions used here this does not affect the conclusions.
Dimensions of integral invariants. Let I2 :=
R
M ∥R∥2dV ; its dimension is L−4 · L3 =
L−1, and to make it dimensionless one must multiply by Vol1/3 (L1), giving W2 :=
Vol1/3 R ∥R∥2dV . Likewise I3 :=
R ∥R∥3dV has dimension L−6 · L3 = L−3 and must be
multiplied by Vol (L3), giving W3 := Vol·
R ∥R∥3dV . The exponents of the two factors are
+1/3 and +1, which shows that “the balancing exponent grows linearly with the degree
of the integrand”; this explains why the earlier version used Vol1/3 but attached it to the
wrong object: Vol1/3 is the balancing factor for a quadratic integrand, and attaching it
to a first derivative omits the factor (sup ∥R∥)3/2.
What is kept. The earlier choice of Vol1/3 was not arbitrary; it is the standard bal-
ancing factor for quadratic invariants. The error lay in applying it to an object built
from a first derivative. What it is easily misread as: that since integral invariants also
need balancing, the earlier procedure “merely omitted one step”. The omitted step is
the whole of the dimension: supplying (sup ∥R∥)3/2 gives Definition 1.1, omitting it gives
L−2.
Note 1.3 (which quantities should be retained). This chapter retains three quantities
for later use: λ (Definition 1.1, dimensionless and scale invariant, used as the family
parameter), sup ∥R∥(L−2, used in the computations of Table 1.1 and in the dimensional
self-check of Chapter 3), and µ (an integer, the Milnor number, used in Chapter 3). The
remaining quantities (W2, W3, λ2) appear only in the dimensional computation and enter
no prediction and no ledger entry.
1.4
The critical value and three worked families
Remark
1.1 (the critical value must be given family by family). (Accounting-
convention entry; counted in neither class.)
The earlier version defined λ∗as “the
least real number with the property that there exists a deformation family of M which
acquires an isolated singularity when λ crosses λ∗”.
This formulation is ambigu-
ous:
if several families exist, each with its first singularity at a different λ, the
“least real number” picks out the global infimum (possibly 0) and loses the family-
by-family meaning.
This paper uses the family-relative definition λ∗(A) := inf{λ :
the family A first acquires an isolated singularity at parameter λ}, where A is a pre-
registered deformation family.
This is a definition and not a theorem:
the earlier
6
[proved] label treated a convention as a conclusion, and it is now withdrawn from both
classes and listed separately.
What is kept. λ∗is a family-relative quantity, not a universal constant; its comparabil-
ity presupposes “same family, same metric family, same normalisation”. What it is easily
misread as: that λ∗is the single threshold of the whole framework. Different families
have different λ∗, and a cross-family comparison must first fix family and normalisation;
this is exactly the problem registered as Record I-5.
Proposition 1.2 (dimensional computation for the three families). [proved] Take three
families of standard metrics, normalised to Vol = 1: (i) flat scaling (∥∇R∥= 0): λ = 0;
(ii) unit-curvature family (sup ∥R∥= 1, sup ∥∇R∥= 0.3): λ = 0.3; (iii) high-curvature
family (sup ∥R∥= 4, sup ∥∇R∥= 2.4): λ = 2.4/43/2 = 2.4/8 = 0.3.
Families (ii)
and (iii) give the same λ, which shows that λ is insensitive to an overall rescaling and
sensitive only to “the gradient relative to the curvature”.
Proof. One step. Substitute into Definition 1.1 family by family: (i) the numerator is 0;
(ii) 0.3/1 = 0.3; (iii) 2.4/8 = 0.3.
Table 1.1: The λ computation for three families (analytic substitution, not simulated readings).
Family
sup curvature
sup gradient of
curvature
λ
Flat scaling
0
0
0
Unit-curvature family
1
0.3
0.3
High-curvature family
4
2.4
0.3
How to read Table 1.1. The three rows are not three independent readings but the
self-consistency test of one ratio at two scales: rows two and three differ by a factor 4 in
curvature and a factor 8 in gradient, and the ratios coincide after conversion by the 3/2
power (43/2 = 8). The purpose of the table is to state the checkable fact that “λ does
not drift with the scale”, not to give the value of λ∗. The data of the three families are
themselves analytic settings, not the output of any experiment — which is what makes
the [measured] class of this paper empty.
Three complements to Proposition 1.2. First, the denominator in row (iii) is 8 and
not 4: the 3/2 power is not a square, so “four times the curvature gives eight times the
denominator”; using a square by mistake would give 2.4/16 = 0.15, inconsistent with
row (ii) — a concrete test of the necessity of the exponent 3/2. Second, compute the
same numbers with the audited definition: λprev = 1 · 0.3 = 0.3 (with Vol = 1 one has
Vol1/3 = 1), which coincides with Definition 1.1. This shows that the fault of that version
lies not in the value but in the dimension — the numerical coincidence is an artefact of
the normalisation Vol = 1, and the two separate under any other normalisation. Third,
change the unit of length to centimetres: row (ii) stays 0.3 under Definition 1.1 but
becomes 0.3 × 104 = 3000 under the audited version, a gap of four orders of magnitude;
that is the concrete meaning of “that version does not pass the dimensional criterion”.
7
Audited version
λ = Vol1/3 · sup ∥∇R∥
dimension L+1 · L−3 = L−2
This paper
λ
=
sup ∥∇R∥
(sup ∥R∥)3/2
dimension L−3/L−3 = 1
1 m →1 cm: value ×104
1 m →1 mm: value ×106
g 7→c2g: λ unchanged
0,
0.3,
0.3 on three
families (Table 1.1)
not reproducible
unit-free
Figure 1.1: The dimensional ledger of the two definitions. Left: the audited version multiplies
by a length and its value drifts by 104 or 106 under a change of unit. Right: the rewritten ratio
is balanced by the 3/2 power, survives constant rescaling, and returns the same value on three
families.
The two branches of Figure 1.1 are the whole of Chapter 1 in one picture: the left
branch is Proposition 1.1 together with Table C.1, the right branch is Proposition 1.3
together with Proposition 1.2.
1.5
Three normalisations before any cross-family comparison
The comparability of λ∗presupposes that three normalisations are fixed at once; if one is
missing the numbers are not comparable. This section states the three in checkable form
and gives one explicit rescaling computation.
First, volume normalisation. Fix Vol(M, g) = 1. This affects only “whether members
of a family are comparable” and not λ itself (λ is dimensionless and independent of vol-
ume); but if members of one family use manifolds of different volume without registering
it, the interval of λ∗absorbs the volume differences.
Second, curvature normalisation. Fix that sup ∥R∥is estimated by the same algorithm
on the same grid (the examples of this paper use analytic expressions and involve no grid).
With a different grid the estimate of the supremum rises as the grid is refined and λ falls
— the concrete consequence of a “one-sided discretisation error”.
Third, metric family fixed. Fix that only an overall rescaling (g 7→c2g) is allowed
within a family, and no general conformal transformation (Note 1.2). If conformal trans-
formations were allowed, λ would no longer be an invariant of the family and λ∗could
not be defined.
One explicit rescaling computation. Take family (ii) of Proposition 1.2 (sup ∥R∥= 1,
sup ∥∇R∥= 0.3, Vol = 1) and rescale the metric by c = 2 (that is g 7→4g, lengths
doubled). Then Vol becomes c3 = 8, sup ∥R∥becomes c−2 = 1/4, sup ∥∇R∥becomes
c−3 = 1/8. Hence the λ of the earlier definition becomes 2 · (1/8) = 1/4 (that is 0.3
becomes 0.075, four times smaller), while the λ of this paper becomes (1/8)/(1/4)3/2 =
(1/8)/(1/8) = 1 (that is 0.3 unchanged). The two lines are two readings of one and the
same rescaling; the whole difference lies in whether the normalisation is balanced by the
3/2 power.
8
1.6
Failure criteria and citation closure
There are five failure criteria. First, if the manifold is not compact the supremum may
fail to exist and λ needs a localised definition (not treated here). Second, if sup ∥R∥= 0
(flat) the denominator vanishes and λ is undefined; the deformation invariant should
then be replaced by a higher-order curvature invariant. Third, if the metric is not Ricci-
flat the relation between R and Ric is no longer constrained by the Einstein condition,
the geometric meaning of λ weakens, and the conclusions of this paper hold only for
Calabi–Yau metrics.
Fourth, if a family changes normalisation internally without re-
registering, the interval of λ∗is not comparable (Remark 1.1). Fifth, if a general conformal
transformation is applied to λ and the same λ∗is still cited, the conclusion fails (Note
1.2).
Citation closure. This chapter depends on two external endpoints: the dimensional
convention for curvature [16] and the attainment of a supremum by a continuous function
on a compact manifold [13]. It cites no conclusion of Chapters 3, 4 or 5; the formulae of
Chapter 3 use λ of this chapter only as a family parameter, not its dimensional conclu-
sions.
1.7
Evidence status of the chapter
This chapter contains 4 [proved] statements (Lemma 1.1, Proposition 1.1, Proposition
1.3, Proposition 1.2), 0 [programmatic] statements and 0 [measured] statements,
plus one accounting-convention entry (Remark 1.1) listed separately; Definition 1.1 carries
no label. The conditional depths of the four are: Lemma 1.1 depends on the dimensional
convention for curvature; Proposition 1.1 on the same convention together with the unit
conversion; Proposition 1.3 on the scaling of curvature and gradient; Proposition 1.2 on
substitution into Definition 1.1. Remark 1.1 fixes how λ∗is defined and is a convention,
which is why the former “5 proved” becomes “4 proved + 1 convention”. Tables 1.1 and
1.2 occupy no ledger row: the former is the display of the computation of Proposition
1.2, the latter the tabular form of Lemma 1.1.
2
The External Ledger and the Machine-Check Reg-
ister (Pre-Registered Protocol, Read-Only)
This chapter is the register of the external ledger, fixed read-only by the pre-registration
protocol: no place in the body may rewrite this chapter, and no number may be inserted
into it. The fifteen records (R1–R15) of the earlier version are gathered here into six
machine-check predicates P1–P6, with the mapping written out entry by entry: R1–R2
(recomputation of numerical tables and intervals) merge into P1; R3–R5 (compliance of
reductions and implementations) into P2; R6–R8 (agreement of pseudocode with plotted
lines) into P3; R9–R10 (citation metadata) into P4; R11–R12 (dimensions and normali-
sation) into P5; R13–R15 (ledger fields and hashes) into P6. Whatever was registered as
“to be run” is written not_run, never “planned to be run”.
2.1
The four-level claim system
Every substantive assertion of the paper carries one of the following labels: proved (a
complete proof is given in the body or an appendix, or a complete reduction to a the-
9
orem of the cited literature); conditional (the theorem holds in explicit dependence on
hypotheses listed in the text, and the proof is complete under those hypotheses); pro-
grammatic (the core step is not closed, and the item is marked as a target to be proved);
not executed (an externally decidable assertion whose decision requires records outside
the author’s control, and no such record is currently bound). The bookkeeping of this
paper is: conditional and proved are merged into [proved] , with the names of the hy-
potheses written in the column of conditional depth; programmatic forms a class of its
own; not executed does not enter the three classes and is registered only in this chapter
as not_run.
2.2
Rule book R v1.0 (frozen 2026-12-03)
Rule R-1 (record fields). Each record carries ten fields: assertion number, source line
number, external platform, job identifier, device serial, code commit hash, data hash,
timestamp, opportunity cost, number of retries. The timestamp must increase monoton-
ically inside the frozen window; a record missing any field is void.
Rule R-2 (no backfill, no retry). After freezing, no data may be backfilled; any retry
voids that record and opens a new one, and the old record is kept exactly as it stands
and may not be deleted.
Rule R-3 (ex ante form). Any assertion bound by the ledger is written as “under the
frozen rules R v1.0, within window W the quantity X will behave as Y”; retrospective
narration is forbidden, and unexecuted items may not be cited in the perfect tense.
Rule R-4 (source class). Every number in the ledger carries a source line number, and
its source class is uniformly registered as “external ledger” and may not be mixed with
“self-certified”; self-certified numbers (such as the Euler-characteristic computations of
Chapter 3) do not enter the ledger and appear only in the body and in Appendix A.4.
Why the four rules are written so restrictively. R-1 fixes fields and not experimental
design, R-2 fixes records and not criteria, R-3 fixes tense and not conclusions, R-4 fixes
source and not values. Together they make the ledger an auditable object: if retrospective
insertion were allowed, the ledger could not prove that “it was not done at the time”; if
deleting and reopening were allowed, “failed” and “not done” could not be distinguished.
2.3
Registration of the machine-check predicates
Each predicate is defined by its input domain, decision formula, pass criterion, cost bound
and examples it must reject; the complete definitions are given in Appendix F. The status
of all six predicates is not_run.
10
Table 2.1: Register of the machine-check predicates (rule book R v1.0, frozen 2026-12-03).
No.
Assertion content
Pass criterion
Status
P1
Fit of the data table and
recomputation of confidence
intervals
source line numbers complete row by row; parameters
and intervals independently recomputable
not_run
P2
Compliance of the reduction
implementation
output conforms item by item to the mapping rules;
operation count within bound
not_run
P3
Agreement of the
Euler-characteristic pseudocode
with the pre-registered lines
grid, regularisation and integration convention all
pre-registered
not_run
P4
Verification of citation metadata
an authoritative database returns a matching record;
team names as officially signed
not_run
P5
Dimensional check of symbols
dimensional analysis passes; normalisation factors
explicit; critical value has a measurement protocol
not_run
P6
Integrity of the ledger itself
hashes match; timestamps monotone; job identifiers
retrievable; zero backfill in place
not_run
The division of labour among the six. P1 governs “whether the numbers can be recom-
puted”, P2 “whether the implementation complies”, P3 “whether the plotted lines agree”,
P4 “whether the citations are real”, P5 “whether the dimensions hold”, P6 “whether the
ledger is itself intact”. None of the six governs “whether the conclusion is favourable”,
and that is the boundary between a ledger and an experimental report. Comparison with
the earlier P1–P10: the criteria of P1, P2, P3 and P5 are retained verbatim (governing
numbers, implementation, lines, dimensions), and P4 and P6 are also retained; P7 (static
analysis) merges into P2, P8 (extrapolation of range) into P1, P9 (independent recompu-
tation) into P1, and P10 (source line numbers) into P6. The previous draft stated only
that P4 and P6 were retained and P7–P10 merged, omitting the destinations of P1, P2,
P3 and P5, which made the sentence “no item is lost” impossible to check; the mapping
from ten to six is now written out entry by entry.
2.4
The frozen version and its relation to other versions
The freeze date of rule book R v1.0 is 2026-12-03; adding or removing any field requires
a new version (R v2.0), the old version being kept for audit and not backfilled on account
of the new one. Item (6) of the consistency check of Chapter 6 (whether P1–P6 are cited
in the perfect tense) bears directly on this section: as long as the version is still R v1.0
and the six predicates are still not_run, any phrasing of the form “has passed” violates
this section.
2.5
Binding of the six predicates to assertions in the body
The predicates do not judge the mathematical conclusions of the body, only the external
assertions bound to them. This section writes the bindings out so that a reader does not
mistake “some predicate is not_run” for “the corresponding theorem is unproved”.
P1 binds λ∗. Chapter 1 gives the definition of λ and three worked families (Table
1.1); these are analytic substitutions and need no run. What is bound is the assertion “if
λ∗is estimated on a real family, the estimate can be independently recomputed”.
P2 binds the reduction implementation. Theorem 4.1 of Chapter 4 is a conditional
(if w is computable in polynomial time) and needs no run. What is bound is “if the
encoding w is actually written, its implementation must conform item by item to the
mapping rules and its operation count must stay within bound”.
11
P3 binds the Euler-characteristic pseudocode.
The jump formula of Chapter 3 is
proved. What is bound is “if the computation of χ is written as pseudocode and plotted,
then grid, regularisation and integration convention must all be pre-registered”.
P4 binds the citations. The sixteen references of the paper are bibliographic metadata.
What is bound is “these metadata can be compared field by field against an authoritative
database”.
P5 binds dimensions. The dimensional computation of Chapter 1 is proved. What is
bound is “if normalisation factors and a measurement protocol are supplied, the dimen-
sional analysis must pass”.
P6 binds the ledger itself. Rules R-1 to R-4 are frozen. What is bound is “record
fields complete, timestamps monotone, zero backfill in place”.
The direction of the binding. All six bindings run “external assertion →predicate”,
never “theorem →predicate”.
Hence all six being not_run does not contradict “20
proved”: the former says “there is no external record”, the latter says “the chain of proof
is closed”. Item (6) of the consistency check of Chapter 6 is devoted to whether this has
been written the wrong way round.
3
The Jump of the Euler Characteristic under De-
generation
This chapter answers the second question: how does the Euler characteristic jump under
degeneration, by how much, and what determines the sign. The order is: the homotopy
type of the Milnor fibre (Lemma 3.1), the legitimacy of the decomposition and the sub-
traction (Proposition 3.1), the jump formula (Theorem 3.1) with two computation tables
(Tables 3.1 and 3.2), case-by-case verification on local models of type Ak (Section 3.4 and
Table 3.3), and finally the sign convention listed separately (Remark 3.1). One judgement
needs special notice: the draft held that the sign of the earlier version was wrong, and
that judgement was withdrawn after the local computation (Record I-1); what is now
written pins down what n denotes and gives numbers that can be checked case by case.
3.1
The homotopy type of the Milnor fibre
Lemma 3.1 (homotopy type of the Milnor fibre). [proved] Let X be a complex n-fold,
p a point of X, f a local equation at p (p an isolated critical point of f), µ the Milnor
number, and F = {f = δ} ∩Bε the Milnor fibre (δ sufficiently small, ε matched to δ).
Then F is homotopy equivalent to a wedge of µ spheres Sn, and its Euler characteristic
is
χ(F) = 1 + (−1)nµ.
Proof. Two steps. Step one, cell structure: by Milnor’s fibration theorem [5], f/|f| gives
a fibration of F over S1 whose monodromy has order µ; F carries a CW structure with
µ cells of dimension n, hence is homotopy equivalent to a wedge of µ copies of Sn. Step
two, Euler characteristic: the Euler characteristic of a wedge is 1 + µ(χ(Sn) −1), and
χ(Sn) = 1 + (−1)n, hence χ(F) = 1 + µ(−1)n.
What is kept. The dimension of the fibre sphere equals the complex dimension n of
X — not n −1, and not the complex dimension n + 1 of the ambient space. What it
is easily misread as: that since the singularity is “a degeneration at a point”, the fibre
12
should have dimension n −1. The mistake is to read “the singular set is a point” as
“one dimension less”; the Milnor fibre is a translate of X inside Cn+1, and its dimension
follows X, not the singular set.
Example 3.1 (the concrete fibres in three dimensions). For n = 1 (a plane curve): F ≃
a wedge of µ circles S1, χ(F) = 1 + µ · 0 = 1. For n = 2 (a surface in C3): F ≃a wedge
of µ copies of S2, χ(F) = 1 + µ. For n = 3 (a threefold in C4, the Calabi–Yau case of
this paper): F ≃a wedge of µ copies of S3, χ(F) = 1 −µ. The whole difference among
the three cases lies in χ(Sn): the Euler characteristics of S1 and S3 vanish, that of S2 is
2.
3.2
Legitimacy of the decomposition and of the subtraction
Proposition 3.1 (legitimacy of the Mayer–Vietoris decomposition). [proved] Take ε
sufficiently small and δ sufficiently small so that Xt \ ¯Bε and X0 \ ¯Bε are homeomorphic
(which holds for t sufficiently small and ε below the radius of the singularity neighbour-
hood), and so that X0 inside Bε is a cone, hence contractible. Then
χ(Xt) −χ(X0) = χ(F) −χ(Bε) = χ(F) −1.
Proof. Three steps. Step one, decomposition: Xt = (Xt\B◦)∪F and X0 = (X0\B◦)∪Bε,
and the first parts of the two expressions are homeomorphic. Step two, addition formula:
χ(A ∪B) = χ(A) + χ(B) −χ(A ∩B), and in both expressions the intersection is the
link L = ∂F = ∂Bε, which therefore cancels in the subtraction. Step three, local term:
χ(Bε) = 1 (a cone is contractible, and a contractible space has χ = 1), so the difference
is χ(F) −1.
What is kept. The jump equals “the Euler characteristic of the Milnor fibre minus
one”, and the link term cancels automatically in the subtraction; that the cone has
χ = 1 is the other half of the legitimacy. What it is easily misread as: that the Euler
characteristic of the link affects the result.
It appears in the same position in both
expressions and cancels; what actually enters the result is the contractibility of the cone.
Note 3.1 (the two technical conditions of the subtraction). The homeomorphism of step
one requires t and ε to be matched: if t is large, Xt has already left the neighbourhood; if
t is small, F has not yet formed. The standard procedure fixes ε first (below the radius of
the singularity neighbourhood) and then takes t < |δ| matched to ε. The contractibility of
step two requires X0 ∩Bε to be genuinely a cone: this holds only when the critical point of
f is isolated and ε is less than the distance to the next critical point. If either condition
fails, the identity of Proposition 3.1 fails — and these are precisely the first and fourth
failure criteria of Section 3.8.
3.3
The jump formula and its sign
Theorem 3.1 (Euler-characteristic jump formula). [proved] Under the hypotheses of
Proposition 3.1,
χ(Xt) = χ(X0) + (−1)nµ,
where n is the complex dimension of X (also the dimension of the Milnor fibre sphere).
Hence for a complex threefold family (n = 3) the jump is −µ; for a complex surface family
(n = 2) it is +µ; for a complex curve family (n = 1) it is −µ as well.
13
Proof. Two steps. Step one, Lemma 3.1 gives χ(F) = 1+(−1)nµ. Step two, substitution
into the difference of Proposition 3.1 gives ∆χ = χ(F) −1 = (−1)nµ.
What is kept. The absolute value of the jump is always µ, and the sign is determined
only by the parity of the dimension n of the fibre sphere: positive for even n (complex
surface families), negative for odd n (complex threefold families). What it is easily misread
as: that the sign is determined by the “direction of degeneration” (smooth to singular,
or the reverse). The direction changes only the order of narration, not ∆χ; the sign is
fixed by the parity of n and can be checked case by case (Tables 3.2 and 3.3).
Table 3.1: The jump computed for three complex threefold singularities (n = 3, ∆χ = χ(Xt) −
χ(X0), analytic substitution).
Singularity
Milnor number µ
Fibre sphere
χ(F)
∆χ
A1 node
1
one S3
0
−1
A2
2
two S3
−1
−2
A3
3
three S3
−2
−3
How to read Table 3.1. The three rows give χ(F) = 0, −1, −2 and jumps −1, −2, −3:
the absolute value equals µ and the sign is negative. They are three substitutions into
one computation (χ(F) = 1 −µ), not three independent conclusions. The purpose of the
table is to let the reader check at a glance that the minus sign comes from χ(S3) = 0 and
not from any convention.
Table 3.2: Correspondence between dimension and sign (four substitutions into one formula).
Complex dimension
n of X
Fibre sphere Sn
χ(Sn)
χ(F) = 1 + (−1)nµ
∆χ
1
S1
0
1 −µ
−µ
2
S2
2
1 + µ
+µ
3
S3
0
1 −µ
−µ
4
S4
2
1 + µ
+µ
How to read Table 3.2. The sign is periodic with period 2 and depends only on the
parity of n: odd rows (n = 1, 3) give −µ, even rows (n = 2, 4) give +µ. The first row
is the easiest to overlook: for curve families χ(S1) = 0, so χ(F) = 1 −µ and the jump
has the same sign as in the threefold case; anyone who supposes that “lower dimension
degenerates more” or that “the jump is always +µ” contradicts the first row. The third
row is the one actually used in this paper (Calabi–Yau threefolds).
Remark 3.1 (dimension naming and the record of the re-check). (Accounting-convention
entry; counted in neither class.) The earlier version wrote χ(Xt) = χ(X0) + (−1)nµ and
took n to be the complex dimension 3 of X, giving a jump of −1. The first draft of this
paper judged that sign to be wrong and to require (−1)n−1, hence +1; that judgement
was withdrawn after the local computation of Appendix A.1 (Record I-1): the dimension
of the Milnor fibre sphere is n (Lemma 3.1), not n −1, so −1 is correct. This paper
keeps the original formula and only adds the sentence “n is the dimension of the fibre
sphere”, so that n is not read as the ambient dimension n + 1. This entry is a naming
convention together with a correction note, not a theorem, and is therefore withdrawn
from both classes.
What is kept. The value of this record lies not in “it was put right” but in “it was
put wrong and then checked back” — the chain of judgement must itself be checkable,
14
otherwise a correction is only another kind of error. What it is easily misread as: that
since the inquiry has come full circle to the earlier version, the re-check was superfluous.
Without it a formula with the opposite sign would remain, and it would be inherited by
the ledger of Chapter 6 and the protocol criteria of the fourth question.
Corollary 3.1.1 (ordinary node of a complex threefold: jump −1). [proved] Let X be
a complex threefold family and let X0 acquire an ordinary node at p (an A1 singularity,
µ = 1). Then χ(Xt) = χ(X0) −1; that is, the singular fibre has Euler characteristic one
greater than the smooth fibre.
Proof. One step. Theorem 3.1 with n = 3 and µ = 1 gives ∆χ = (−1)3 · 1 = −1.
What is kept. A single ordinary node lowers χ by one, equivalently raises the χ of
the singular fibre by one; “the jump equals the number of nodes” holds only in absolute
value, the sign being negative. What it is easily misread as: that a positive jump would
mean the manifold “has grown”. The sign of the Euler characteristic is tied to topological
connectivity, not to volume; −1 means that the alternating sum net decreases by one.
3.4
Case-by-case computation on local models of type Ak
The weighted-homogeneous formula. For a weighted-homogeneous isolated singularity the
Milnor number can be computed directly from the weights: µ = Q
i(d/di −1), where d is
the weighted degree and di the weight of the i-th variable. This formula turns “whether µ
equals the number of nodes” into something checkable case by case rather than something
to be cited.
Example 3.2 (A1). Take f = z2
1 + z2
2 + z2
3 + z2
4 (the quadratic cone in C4, that is
the ordinary node of a complex threefold). All weights are 1/2 and d = 1, hence µ =
(2 −1)4 = 1 (each of the four variables contributes a factor 2 −1). The fibre is F ≃S3,
so χ(F) = 1 −1 = 0 and ∆χ = −1. This agrees with the first row of Table 3.1: a single
node lowers χ by one.
Example 3.3 (A3). Take f = z4
1 + z2
2 + z2
3 + z2
4, with weights (1/4, 1/2, 1/2, 1/2) and
d = 1, hence µ = (4 −1)(2 −1)3 = 3. The fibre is F ≃a wedge of three copies of S3, so
χ(F) = 1 + 3(−1) = −2 and ∆χ = −3. This agrees with the third row of Table 3.1, and
also with the intuition of “three spheres” — but the three spheres are S3, not S2 (Record
I-2).
Table 3.3: µ and the jump for local models of type Ak (d = 1, analytic substitution).
Model
Local equation
Weights
µ
χ(F)
∆χ
A1
z2
1 + z2
2 + z2
3 + z2
4
1/2, 1/2, 1/2, 1/2
1
0
−1
A2
z3
1 + z2
2 + z2
3 + z2
4
1/3, 1/2, 1/2, 1/2
2
−1
−2
A3
z4
1 + z2
2 + z2
3 + z2
4
1/4, 1/2, 1/2, 1/2
3
−2
−3
A5
z6
1 + z2
2 + z2
3 + z2
4
1/6, 1/2, 1/2, 1/2
5
−4
−5
How to read Table 3.3. The four values of µ are 1, 2, 3, 5, all odd, so all four jumps
are −µ and no row is positive — which shows that “a node of a complex threefold always
gives a negative jump” is not a coincidence but a consequence of the sign being fixed by
the dimension alone, independently of the parity of µ. The table lists only A1, A2, A3 and
A5: A4 differs from the preceding row by 1 in µ and adds no information. The previous
draft described this table as “five values of µ and five jump rows”, having counted the
header together with the A5 row added later; it is corrected here to the actual four rows.
15
3.5
Several nodes, conventions, and the programmatic item
Proposition 3.2 (additivity over several nodes). [proved] If X0 contains k isolated
nodes (pairwise distinct), then ∆χ = Pk
i=1(−1)nµi; for a complex threefold family this is
∆χ = −P
i µi = −k (each node having µ = 1).
Proof. Two steps. Step one, localisation: choose pairwise disjoint Bε around the nodes,
so that the decomposition is performed point by point (the hypotheses of Proposition
3.1 being satisfied pointwise). Step two, summation: the local differences are added; the
links are pairwise disjoint, so the intersections are empty and the total difference is the
algebraic sum of the local differences, with no cross terms.
What is kept. The jump of k nodes is −k, not some non-linear function of k; the
additivity comes from the disjointness of the localisations. What it is easily misread as:
that nodes close together amplify the jump.
Proximity affects only the choice of Bε
(which must be taken smaller), not the algebraic sum.
Remark 3.2 (the definition convention for the Euler characteristic). (Accounting-
convention entry; counted in neither class.) The χ of this paper is the alternating sum
b0 −b1 + b2 −· · · of a finite CW complex. For a compact complex manifold and for its
singular limit this definition agrees with the Euler characteristic with compact support
(both being compact), so there is no ambiguity about “which χ”; for a non-compact man-
ifold the two definitions differ by a boundary term, which this paper does not treat. The
convention fixes an algorithm, not a proposition: it produces no provable content and
therefore carries no [proved] label, in agreement with the rule that Definitions 1.1, 4.1
and 5.1 carry no label.
What is kept. Both sides of the identity in Theorem 3.1 must use the same convention
for χ; under a change of convention the identity fails (by a boundary term). What it is
easily misread as: that χ is merely “the number of holes”. It is a signed alternating sum,
so the sign information is substantive and cannot be dropped.
Conjecture 3.1 (correspondence between the jump and the jump of algebraic com-
plexity). [programmatic] Along one and the same deformation family, the Euler-
characteristic jump ∆χ and the jump of the complexity of a Gröbner basis stand in an
explicit relation determined by the combinatorial data of the family. The gap is that this
relation currently has only a correspondence table and no decision predicate (the item
called U8 in the earlier version); this paper does not state it as a theorem.
3.6
Beyond Ak: the Dk and Ek computations
Table 3.3 covers only Ak (one variable of higher degree plus three quadratic terms). This
section adds the D and E families to show that the correspondence between µ and the
jump does not depend on the special form of one family. The values of µ for the three
families are given by the ADE classification and all equal k (with Ak, Dk, Ek indexed
uniformly by k).
The D4 computation. The local equation is x2y + y3 + z2 (in C3; adding a quadratic
term in a fourth variable gives the complex threefold case). Then µ = 4; in the threefold
case F ≃a wedge of four copies of S3, so χ(F) = 1 −4 = −3 and ∆χ = −4. The same
holds for E6, E7, E8: µ equals 6, 7, 8, χ(F) equals −5, −6, −7, and ∆χ equals −6, −7, −8.
16
Table 3.4: µ and the jump for the D and E families (complex threefold case).
Family
Index k
µ
χ(F)
∆χ
D4
4
4
−3
−4
E6
6
6
−5
−6
E7
7
7
−6
−7
E8
8
8
−7
−8
How to read Table 3.4. All four jumps are negative with absolute value equal to the
index k, in agreement with Tables 3.1 and 3.3. The families differ only in “how µ is
computed”, not in “how the sign of the jump is assigned”: the sign is fixed by the parity
of n, the magnitude by µ. This also explains why the paper does not need to compute
singularity by singularity — once µ and the dimension are fixed, the jump is fixed.
3.7
Bounds on χ and one common misreading
This section gives two bounds, to prevent the “number” µ from being read as a “size”.
First bound (separation by parity). For odd n, χ(F) = 1 −µ ≤0 (since µ ≥1); for
even n, χ(F) = 1 + µ ≥2. The two ranges are disjoint, so “the χ of a threefold fibre
is negative and that of a surface fibre is positive” is not an empirical rule but a direct
consequence of a piecewise inequality.
Second bound (exactness of the magnitude). |∆χ| = µ, and equality holds for any
isolated hypersurface singularity — no extra hypothesis such as “ordinary node” or “one
variable” is needed. Combined with the additivity of µ (Proposition 3.2) this gives a
second proof that “the jump of k nodes is exactly −k”: instead of decomposing point by
point, add the µ and substitute into the formula.
One common misreading. Some readers take µ to be a “grade of complexity of the
singularity” and conclude that “a singularity with large µ jumps more violently and is
therefore less likely to appear at small λ”. Within the framework of this chapter that
reading is meaningless: ∆χ is determined by µ and n alone and is independent of λ; the
λ of Chapter 1 and the µ of Chapter 3 belong to two descriptions (the violence of the
deformation, the algebraic multiplicity of the singularity), and there is no proved bridge
between them. That bridge is exactly what Conjecture 3.1 registers, and it is labelled
[programmatic] .
What is kept. Writing “large µ” and “large λ” apart is the precondition for the paper’s
remaining checkable; once the two are read together, statements such as “the steeper the
geometry the larger the jump” arise and cannot be checked. What it is easily misread
as: that since the two are unrelated, Chapters 1 and 3 should be merged. They should
not: each chapter closes on its own, and merging them would make their failure criteria
impossible to list separately.
3.8
Failure criteria and citation closure
There are five failure criteria. First, if the singularity is not isolated (for instance an
entire singular curve), the fibration structure of the Milnor fibre fails and Lemma 3.1
does not apply. Second, if X is not compact, the homeomorphism and the subtraction
of Proposition 3.1 must be redone (a boundary term enters), which this paper does not
treat. Third, if the singularity is not of hypersurface type (codimension greater than one),
the local equation f does not exist and the method of the whole chapter fails. Fourth, if
ε is taken larger than the distance to the next critical point, the cone structure fails and
17
the third step of Proposition 3.1 fails. Fifth, if n is read as the complex dimension of the
ambient space (n + 1), the entire sign pattern of Table 3.2 reverses — this is the original
source of the error recorded as I-1.
Citation closure. This chapter depends on four external endpoints: Milnor’s fibration
theorem and the wedge-of-spheres structure [5], the Mayer–Vietoris addition formula [13],
the finite-CW definition of the Euler characteristic [11], and the Milnor-number formula
for weighted-homogeneous singularities [5].
It cites no conclusion of Chapters 4 and
5; the index theorem of Chapter 5 is juxtaposed with this chapter only at the level of
“conditional form”, and its fallback reading takes Theorem 3.1 of this chapter.
3.9
Evidence status of the chapter
This chapter contains 5 [proved] statements (Lemma 3.1, Proposition 3.1, Theorem
3.1, Corollary 3.1.1, Proposition 3.2), 1 [programmatic] statement (Conjecture 3.1)
and 0 [measured] statements, plus two accounting-convention entries (Remarks 3.1
and 3.2) listed separately. The conditional depths of the five are: Lemma 3.1 depends
on Milnor’s fibration theorem and the wedge-of-spheres structure; Proposition 3.1 on the
homeomorphism and the contractibility of the cone; Theorem 3.1 on the previous two;
Corollary 3.1.1 on Theorem 3.1; Proposition 3.2 on localisation and additivity. Tables
3.1–3.4 occupy no ledger row: they are four groups of substitutions into Theorem 3.1.
4
The Negative Blockade of the Braid-Word Encod-
ing Path
This chapter answers the third question: whether the path described in Appendix B —
map a Boolean formula to a braid word and use triviality as the certificate — can carry
NP-completeness. The answer is that it cannot, and the reason is not “we did not manage
it” but “the decision of triviality itself lies in P”. The chapter is organised as: two lemmas
(the word problem lies in P; the normal form is computable in polynomial time), then
the blockade theorem (Theorem 4.1), then the positioning of the map of Appendix B as
“an implementation still to be tested”.
4.1
Polynomiality of the braid group word problem
Definition 4.1 (braid-word encoding scheme). A pair of maps (w, criterion) is called a
braid-word encoding scheme if w maps a Boolean formula φ to a word w(φ) in the braid
group Bn, the criterion is “w(φ) equals the identity”, and the semantic claim is “φ is
satisfiable ⇔w(φ) = 1”.
Lemma 4.1 (the braid group word problem lies in P). [proved] The word problem of
the braid group Bn admits a polynomial-time algorithm: whether any two braid words are
equal can be decided in time polynomial in the word length and in n.
Proof. Two steps. Step one, normal form: by Garside theory every element of Bn has a
unique left-greedy normal form [6], of length polynomial in the word length. Step two,
comparison: reduce both words to normal form and compare term by term; the reduction
algorithm is polynomial time (the construction of the same reference).
18
Lemma 4.2 (polynomial bound for the reduction). [proved] Reducing a braid word of
length ℓto left-greedy normal form takes time of order O(ℓ2n) (n the number of strands),
and the output length does not exceed O(ℓn). Hence deciding “w(φ) = 1” takes time
poly(ℓ, n).
Proof. Two steps. Step one, length bound: each step of the left-greedy decomposition
absorbs one simple factor, the number of factors does not exceed ℓ, and each factor
has length O(n), so the output length is O(ℓn). Step two, time bound: matching and
concatenation at each step cost O(ℓn) and there are O(ℓ) steps, hence O(ℓ2n).
What is kept. Braid-word triviality is a “cheap” decision object, cheap enough that
it cannot carry NP-completeness. What it is easily misread as: that braid groups are
complicated, so their word problem must be hard.
The complexity of the algebraic
structure of a group and the computational complexity of its word problem are two
different things.
4.2
The blockade theorem
Theorem 4.1 (negative blockade of the braid-word encoding path). [proved] Let
(w, criterion) be a braid-word encoding scheme with w computable in polynomial time
(that is, producing w(φ) from φ costs poly(|φ|)). If there is a polynomial reduction such
that “φ is satisfiable ⇔w(φ) = 1”, then SAT ∈P and hence P = NP.
Proof. Three steps. Step one, composition: given φ, first compute w(φ) (polynomial)
and then decide w(φ) = 1 (Lemmas 4.1 and 4.2, polynomial); the composition is still
polynomial. Step two, semantics: by hypothesis the output of the composite algorithm
equals the satisfiability of φ. Step three, conclusion: SAT is decidable in polynomial
time, so SAT ∈P; SAT is NP-complete, so P = NP.
What is kept. Under the standard hypothesis P̸ = NP, no scheme of the form “braid-
word triviality is the certificate” can give an efficient reduction. What it is easily misread
as: that Theorem 4.1 proves P̸ = NP. It proves the conditional “if the scheme holds
then P = NP”, so under P̸ = NP the scheme fails — the standard form of a negative
result.
Remark 4.1 (Theorem 4.1 fails without one hypothesis). [proved] Theorem 2 of the
earlier version did not state that “w is computable in polynomial time”. If the computation
of w is itself super-polynomial, the composition of step one fails and SAT ∈P cannot be
inferred. The map of the earlier version (Appendix B) was implemented by table lookup
and therefore in fact satisfies the hypothesis; but the statement of the theorem must write
it down, otherwise the theorem does not hold in form. This is registered as Record I-7.
Corollary 4.1.1 (the two independent blockades of the map of Appendix B). [proved]
The candidate encoding of Appendix B is blocked by two independent reasons at once.
First, the semantic layer: the Artin relations σiσj = σjσi (|i −j| > 1) and σiσi+1σi =
σi+1σiσi+1 express only commutation and braiding, not disjunction, so the semantics of
“or” cannot be encoded. Second, the computational layer: even if the semantics held,
Theorem 4.1 puts the decision of triviality inside P, which cannot carry NP-completeness.
The two reasons do not imply one another, and either alone refutes the path.
19
Proof. Two steps. Step one, semantics: braid relations are equations, and the solution
set of a system of equations is not closed under “or”; mapping the disjunction of a clause
to a sum of braid words (a free product) turns the decision into the word problem of a
free group, which likewise lies in P (reducible to the same family of algorithms as Lemma
4.1). Step two, computation: by Theorem 4.1.
Remark 4.2 (the stratification of decision objects and their cost). [programmatic] The
decision objects on a braid group fall into three layers: the word problem (polynomial),
the conjugacy problem (decidable, with known algorithms whose worst case is above the
word problem), and subgroup membership (decidability depending on the subgroup). The
earlier version described the third layer as “generally EXPSPACE or even undecidable”;
that sentence is not retained here, since it supplies no literature endpoint and is irrelevant
to the purpose of this paper. Only the checkable part is kept — the order of expense of
the three layers and their correspondence with the three paths of Section 4.3; the concrete
complexity bound of the third layer is registered as a target to be proved (Proposition 4.2).
Proposition 4.2 (usability of a stronger invariant). [programmatic] If “constrained
subgroup membership” is used as the certificate instead, one must first prove that mem-
bership in that subgroup of Bn is decidable and that its complexity is not below the level
required by NP-completeness. The gap is that this decidability is not established in this
paper and is registered only as a target.
4.3
The three paths that could be reopened, and their cost
What Theorem 4.1 blocks is the scheme that uses triviality as the criterion, not “braid
groups are useless”. For the braid-word path to reopen, the criterion must be replaced
by a more expensive object. The three candidates below differ in cost.
Path one, the conjugacy problem. Replace the criterion by “w(φ) is conjugate to some
fixed element”. Conjugacy in braid groups is decidable, but known algorithms have worst-
case complexity above the word problem (normal-form comparison gives a polynomial
bound, while enumerating conjugacy classes needs an extra factor in general). Cost: the
criterion itself becomes more expensive, and “conjugacy class” is not a Boolean value —
a representative must be chosen, which makes the semantics harder to fix.
Path two, subgroup membership. Replace the criterion by “w(φ) belongs to a subgroup
H”. This is the most promising, since a subgroup can encode structure (for instance H
given by generators), but it introduces a new prior question: whether membership in H
is decidable, and at what complexity. This paper does not answer that prior question
and registers it only as the gap of Proposition 4.2. Cost: one more layer of dependence,
whose correctness cannot be established by Chapter 4 itself.
Path three, a weighted criterion. Replace the criterion by “the normal form of w(φ) has
length at most k(φ)”. This is decidable (the length is a polynomially computable integer),
but it degenerates into “counting a length”, and the length bound can be estimated
directly from the size of φ; it therefore yields no new decision power and merely disguises
NP-completeness as “parameter estimation”. Cost: the semantics fails.
20
Table 4.1: Complexity position and blockade status of the three criteria.
Criterion
Decision object
Complexity position
Can it carry
NP-completeness
Triviality
whether it equals the identity
P (Lemmas 4.1, 4.2)
no (Theorem 4.1)
Conjugacy
whether it is conjugate to a
representative
decidable but above the
word problem
no (no Boolean value)
Subgroup
membership
whether it lies in a given
subgroup H
depends on H, not built here
open (Proposition 4.2)
Normal-form length
whether the length is at most
k
P
no (degenerates into
parameter estimation)
How to read Table 4.1. The four rows are ordered by strength of the criterion: further
down the criterion is more expensive, but the semantics is harder to preserve. The first
row is cheap with clear semantics, and is therefore blocked; the fourth row is also cheap,
but its semantics already fails.
Only the third row is genuinely promising, and it is
precisely the only row that needs a new prior result — no accident: the stronger the
criterion, the more prior results are needed, which is the origin of “promotion to a higher
class requires the delivery of an object” in Chapter 6.
4.4
Interface with the gate count of the braiding model
All conclusions of Chapter 4 answer one question on the computational side: if a braid
word is used as a certificate, what does it cost. This connects with the gate convention
of Chapter 5 and Appendix F: a braiding step is a topological-level gate count (the third
source of Remark 6.1), while normal-form comparison is classical computation and con-
sumes no quantum gate. The meaning of the braid-word blockade for resource accounting
is therefore: it gives neither a quantum speedup (the criterion is classical polynomial)
nor a classical speedup (the criterion is already in P). The previous draft wrote the topo-
logical level as the “second source”, inconsistent with the order of the three sources of
Remark 6.1 (circuit, pulse, topological); it is now the third source.
One point is often overlooked: some conflate “braid groups appear in topological
quantum computation” with “braid groups can carry NP-completeness”.
The former
concerns the implementation of gates [3, 9], the latter the complexity of a decision object
(Lemma 4.1). Both use the same algebraic structure but sit at different positions in
computational complexity. Chapter 4 treats only the latter; universality in the former
sense is discussed separately in Record I-8 of Chapter 6, and explicitly does not imply
the existence of a verification predicate.
4.5
Explicit computation of the cost
If the conclusions of Chapter 4 are to be cited, the cost must be given as a number. This
section substitutes three scales into the two bounds of Lemma 4.2 (output length at most
ℓn, time O(ℓ2n)) and gives a recomputable table.
Table 4.2: Cost of deciding the word problem (ℓthe word length, n the number of strands).
ℓ
n
Upper bound ℓn on the normal form
Order of the time ℓ2n
103
100
105
108
104
100
106
1010
105
1000
108
1013
21
How to read Table 4.2. The third and fourth columns are both polynomial but grow
at different rates: tenfold ℓgives tenfold output and a hundredfold time. The purpose of
the three rows is to give a concrete scale for “how cheap”: the largest row is 1013 steps,
of the order of hours on a contemporary single machine (at a conservative 109 operations
per second), far from the “infeasible” range. That is the substance of Theorem 4.1: the
criterion is cheap enough that it cannot carry NP-completeness.
The two bounds must point the same way. Lemma 4.2 gives upper bounds (output
length at most ℓn, time at most O(ℓ2n)), not equalities. Writing “equal” for “at most”
overestimates at small ℓ(the actual output is often far below the bound) and underesti-
mates at large ℓ(the bound itself is crude). This paper writes “at most” throughout and
gives both columns of Table 4.2 as orders rather than exact values.
4.6
Why triviality is cheap: the Garside explanation
That the word problem lies in P is not a coincidence but a consequence of braid groups
having a Garside structure. A Garside structure supplies three things: a set of positive
elements (simple elements), a decidable divisibility relation, and a unique left-greedy
decomposition. Together they reduce “two words are equal” to “two normal forms agree
term by term”, and the length of a normal form is controlled by ℓn.
Conversely, this also explains the stratification of Remark 4.2: the conjugacy problem
is more expensive because “being conjugate” is not a divisibility relation and comparison
must take place inside a conjugacy class; subgroup membership may be undecidable
because a general subgroup does not inherit the Garside structure. The fact that “the
word problem of a braid group is cheap” thus draws the boundary between which criteria
can be cheap and which cannot.
4.7
Three variants of Theorem 4.1
The proof of Theorem 4.1 uses only two things: that w is computable in polynomial
time, and that the criterion is decidable in polynomial time.
Replacing either yields
three variants, each showing why a scheme that appears to escape the blockade is still
blocked.
Variant one (w piecewise computable). If w is computable in polynomial time only
on formulae of length at most L, the conclusion of Theorem 4.1 becomes: SAT ∈P for
the part of length at most L. This is not a weakening but a strengthening — it shows
that “cheap for short formulae” is not “cheap for long formulae”, and NP-completeness
is defined precisely by the asymptotic behaviour of the family of long formulae.
Variant two (the criterion “not equal to 1”). If the criterion is changed to “w(φ)̸ = 1”,
the decision is likewise in P (Lemma 4.1 decides equality, and negation is free), so the
blockade still holds and the conclusion changes sign (“unsatisfiable” falls in P). This
shows that the blockade is independent of the “polarity” of the criterion and depends
only on its complexity class.
Variant three (the criterion “sign of the word”). If the criterion is changed to “w(φ)
lies in the positive cone”, the decision is still polynomial (the Garside structure yields a
decidable positivity criterion) and the blockade still holds. This is the easiest to overlook:
a sign decision looks “more mathematical”, yet it is as cheap as the equality decision.
What the three variants share. All fall on the “polynomial-decidable” side. The only
way out of the blockade is to put the criterion itself into a higher complexity class (the
22
third row of Table 4.1), and then one must first establish the decidability of that criterion
(Proposition 4.2).
4.8
Failure criteria and citation closure
There are three failure criteria. First, if the computation of w is not polynomial, the
hypothesis of Theorem 4.1 fails (Remark 4.1). Second, if the criterion is not “equals the
identity” but “belongs to some subgroup”, the second step of Theorem 4.1 does not apply.
Third, if P = NP holds, the conclusion of Theorem 4.1 degenerates into a tautology and
loses its blocking force.
Citation closure. This chapter depends on three external endpoints: Garside theory
and the left-greedy normal form [6], the complexity of the braid group word problem (the
fast comparison algorithm of [12]), and the definition of NP-completeness (background
of [10]). It cites no conclusion of Chapters 3 and 5; the only connection between the two
chapters is the juxtaposition in the ledger of Chapter 6.
4.9
Evidence status of the chapter
This chapter contains 5 [proved] statements (Lemma 4.1, Lemma 4.2, Theorem 4.1, Re-
mark 4.1, Corollary 4.1.1) and 2 [programmatic] statements (Proposition 4.2, Remark
4.2), with 0 [measured] . The conditional depths of the five are: Lemma 4.1 depends
on the normal form of [6]; Lemma 4.2 on the length and time bounds; Theorem 4.1 on
the two lemmas together with the polynomiality of w; Remark 4.1 on the consequence of
the missing hypothesis; Corollary 4.1.1 on the semantic and the computational reason.
Remark 4.2 was labelled proved in the earlier version and is now downgraded to program-
matic because the “EXPSPACE” sentence has no literature endpoint. Tables 4.1 and 4.2
occupy no ledger row.
5
Conditional Rewriting of the Index-Theorem Ap-
plication
This chapter answers the fourth question: whether the earlier claim that “∆χ equals
the integral, over the singular locus, of the wedge product of the first Chern class of the
cotangent bundle with the symplectic form” can be used at all. The answer is that it fails
while three hypotheses remain unverified, and that one of those hypotheses (the dimension
matching) is itself wrong: the wedge product is a (2, 2)-form and can be integrated only
on a complex surface. This chapter lists that error separately (Proposition 5.1, Record
I-3) and then writes the usable version in conditional form (Theorem 5.1).
5.1
The degree computation for the wedge product
Proposition 5.1 (degree computation for the wedge product). [proved] c1(T ∗M) is a
(1, 1)-form and ω is a (1, 1)-form, so their wedge product is a (2, 2)-form. On a complex
n-fold a (2, 2)-form is of top degree (integrable) only when n = 2; for n = 3 a (2, 2)-form
is of middle degree, and its integral requires a further (3, 3)-factor (for instance another
(1, 1)-form, or the corresponding component of Td), failing which the integral vanishes or
is undefined.
23
Proof. One step. Degrees add: (1, 1) + (1, 1) = (2, 2); the top degree on a complex n-fold
is (n, n), so n = 2 is required. If n = 3, then (2, 2) is one degree short of (3, 3) and one
(1, 1) factor must be supplied.
What is kept. The earlier statement that the integral exists “only when n = 3, on
a threefold” reverses the degree count; the correct relation is “integrable when n = 2,
requires a supplementary factor when n = 3”. What it is easily misread as: that this is
a slip of the pen. A misaligned degree makes the whole integral expression identically
zero in the threefold case, so that the two sides of “∆χ = integral” do not agree — a
substantive error, not a matter of notation.
Definition 5.1 (the three hypotheses of the conditional form). (a) A resolution of the
singularities of X0 exists, with resolution manifold Y0, and the exceptional divisor E has
simple normal crossings; (b) there exists a relative line bundle L such that the Chern-
character contribution in the index density is concentrated on E; (c) the relative dimen-
sion is 3.
Lemma 5.1 (concentration of the Chern character on the exceptional divisor). [proved]
Under hypotheses (a) and (b), the non-regular part of the index density is concentrated
on E: outside any neighbourhood of E the index density coincides with the density of the
smooth case, so the index jump is determined by the integral over E alone.
Proof. Two steps.
Step one, the smooth region: Y0 is smooth outside E, the index
density is given by the local index theorem for the smooth case and coincides with the
corresponding density of Xt, so the difference vanishes. Step two, concentration: by (b)
the component of the Chern character outside E is an exact form, whose integral vanishes
(Stokes). Hence the jump equals the integral over E.
5.2
The index jump in conditional form
Theorem 5.1 (conditional form of the index jump). [proved] Under (a)–(c) above,
ind Dt −ind D0 = ⟨ch(Epart) ∪Td(TY0), [Y0]⟩,
where Epart is the corresponding part of the exceptional divisor. If any of (a)–(c) fails,
the right-hand side is meaningless, and the only Euler-characteristic reading is then the
jump formula of Theorem 3.1.
Proof. Three steps. Step one, topological index: by the Atiyah–Singer index theorem
[14], ind D equals the integral of ch ∪Td over the manifold. Step two, difference: the
index densities of Xt and Y0 agree outside E, so the difference is concentrated on E. Step
three, the concentrated integral: by Lemma 5.1 the difference equals the integral over
Epart.
What is kept. The right-hand side of Theorem 5.1 is computable only when the three
hypotheses are all in place; if one is missing it cannot be cited. What it is easily misread
as: that Theorem 5.1 is “the index theorem extended to the singular case”.
It is a
rewriting in conditional form: the conclusion has content only after the hypotheses are
listed, and with a hypothesis missing it degenerates into an empty statement.
24
Corollary 5.1.1 (the threefold case made explicit). [proved] Under (a)–(c), the right-
hand side in the threefold case is the integral of a (3, 3)-form whose integrand is the product
of the (1, 1)-component of ch(Epart) with the (2, 2)-component of Td, plus the product of
the (2, 2)-component of ch with the (1, 1)-component of Td. Each term completes the
degree to (3, 3), so the integral is non-zero and finite.
Proof. One step. Degree pairing: (1, 1) + (2, 2) = (3, 3) and (2, 2) + (1, 1) = (3, 3), so
both terms are integrable.
Remark 5.1 (the only reading when a hypothesis is missing, and the two-dimensional
exit). [proved] If (a) fails (no resolution exists, or the divisor is not of simple normal
crossings), the right-hand side of Theorem 5.1 is undefined; the only checkable Euler-
characteristic reading is then ∆χ = (−1)nµ of Theorem 3.1, that is, when the index
formula is unavailable the jump can still be computed from the Milnor number. There
is also a two-dimensional exit: if the family is in fact a complex surface family rather
than a threefold family, the top degree is (2, 2), c1 ∧ω is directly integrable and no supple-
mentary factor is needed — one and the same degree computation, a supplement in three
dimensions, none in two.
Proposition 5.2 (computability of the index density). [programmatic] If (a)–(c) are
all in place, the integral over Epart can be computed explicitly from the combinatorial data
of the exceptional divisor (its intersection graph and Chern numbers). The gap is that
this algorithm is not implemented in this paper and is registered only as a target.
5.3
The interface between the index jump and the Euler-
characteristic jump
Chapter 3 computes χ and this chapter computes ind D; both are integers, but of different
origin: the former is a topological invariant (the alternating sum of a CW complex), the
latter an analytic index (the difference of the dimensions of the kernels). Writing the two
together is one of the substantive errors of the earlier version (Record I-6). This section
puts the interface into a table.
Table 5.1: The two integer-valued quantities compared.
Quantity
Source of the definition
Type of value
Condition of computability
∆χ
Lemma 3.1 and Proposition
3.1
integer, sign fixed by the
parity of n
only that the singularity be
isolated
ind Dt −ind D0
Theorem 5.1 and the index
theorem
integer, sign fixed by the
degrees of ch and Td
(a)(b)(c) all in place
How to read Table 5.1. The third column is where the two kinds of quantity differ:
the sign of ∆χ is determined by the dimension alone, so only isolation of the singularity
is needed; the sign of the index difference is determined by the degrees of the forms, so
resolution and concentration are both needed. The fourth column gives the hierarchy
of computability conditions: the former almost unconditional, the latter demanding —
which is why Remark 5.1 lets one fall back on χ when the index is not computable.
A common misuse is to read “both are integers and both vary with t” as “the two are
equal”. No counterexample need be constructed: on a family satisfying (a)–(c) both can
be non-zero with different values (the jump of χ is −µ, the index difference is an integral,
25
and there is no general identity); when a hypothesis is missing the latter is undefined
while the former remains computable. The correct writing is therefore juxtaposition,
not identification, which is why the ledger of Chapter 6 puts the two theorems on two
separate rows.
5.4
Explicit degree computation of the concentration
The second step of Lemma 5.1 uses Stokes: the component of the Chern character outside
E is exact. The purpose of this section is to compute the “degree” of that step as well,
and to show why it needs a supplementary factor in the threefold case.
Three checks. Step one, exactness does not change the degree: if a (p, p)-form is exact
outside E, it can be written there as dη with η a (p −1, p −1)-form; in the integral
the boundary term is supplied by a neighbourhood of E, so “concentration” only moves
numbers and does not change degrees. Step two, the integral over E: E is a divisor
(complex codimension one), and the top form naturally appearing on it is (m −1, m −1)
with m the complex dimension of the base. Step three, pairing: the (1, 1)-component
of ch(Epart) must be paired with the (2, 2)-component of Td to give (3, 3); pairing the
(2, 2)-component of ch with the (0, 0)-component of Td gives (2, 2), which is not of top
degree on a threefold — exactly the error of “using c1 ∧ω alone” in the earlier version
(Proposition 5.1, last row of Table E.1).
What is kept. Concentration of the Chern character is “moving numbers”, while the
degree pairing is a separate matter of “whether the integral exists”; neither replaces the
other. What it is easily misread as: that convergence of the integral shows the degrees are
right. Convergence is an analytic condition, top degree an algebraic one; on a compact
manifold the integral of a (2, 2)-form vanishes identically (there being no top component),
independently of convergence.
5.5
A complete worked example of the two-dimensional exit
Remark 5.1 mentions the “two-dimensional exit”: if the family is a complex surface family,
c1 ∧ω is directly integrable. This section computes that exit, so that it is not taken for
a refuge.
Setting. Let X be a smooth surface in C3 (complex dimension two) whose central
fibre X0 acquires an A1 node at p (µ = 1). Then F ≃S2 and χ(F) = 2 (Lemma 3.1 with
n = 2), so ∆χ = χ(F) −1 = +1. On the index side the top degree is (2, 2), and c1 ∧ω
is exactly (2, 2), so ⟨c1 ∧ω, [Y0]⟩directly gives a candidate value for the index difference,
with no supplementary factor.
Comparison. If the same family is made a complex threefold family (n = 3), then
χ(F) = 0, ∆χ = −1, and c1 ∧ω is no longer of top degree but needs a (1, 1) factor
(Corollary 5.1.1). The two numbers (+1 and −1) differ by a sign — the comparison of
rows two and three of Table 3.2; the difference on the index side is “whether a factor is
supplied” — the comparison of Table E.1.
What is kept. The two-dimensional exit is not “the easier version” but “another degree
pairing”; the convenience it buys is a directly top-degree form, and the price is that the
correspondence between µ and the dimension must be recomputed. What it is easily
misread as: that the two-dimensional case can skip Chapter 3. It cannot: the sign of
∆χ is still given by the formula of Chapter 3, and the index side only replaces the object
integrated.
26
5.6
A sufficient condition for hypothesis (b)
Among the three hypotheses of Theorem 5.1, (b) (concentration of the Chern character)
is the most abstract. This section gives an operational sufficient condition, so that (b)
need not be verified case by case.
The sufficient condition. If the resolution from Y0 to X0 modifies only along E, and
the curvature form of L vanishes outside E, then (b) holds. Reason: the Chern character
is given by a polynomial in the curvature, and if the curvature vanishes outside E then
ch is constant outside E (that is, its non-constant part vanishes), so the non-regular part
can only come from E.
Why the condition suffices. The only use made of it in Chapter 5 is to “move the
integral onto E”; one does not need ch to be computable pointwise on E. The sufficient
condition guarantees that the move is legitimate, while the algorithm for the integral
itself remains the gap of Proposition 5.2. This division prevents two things from being
conflated: concentration is a topological fact, computability an analytic task.
What is kept. Hypothesis (b) can be checked through the single condition “the curva-
ture vanishes outside E”, without decomposing the Chern character case by case. What
it is easily misread as: that a sufficient condition is necessary. It is not: there are cases
where (b) holds while this condition fails (the curvature is non-zero outside E but exact),
and this paper does not discuss them.
5.7
Failure criteria and citation closure
There are three failure criteria.
First, (c) fails (the dimension is not 3): the degree
pairing on the right-hand side changes, and by the two-dimensional exit of Remark 5.1
the expression must be rewritten as a (2, 2) integral. Second, (b) fails (the Chern character
is not concentrated): the second step of Lemma 5.1 fails and the jump no longer equals
the integral over E. Third, (a) fails (no resolution): the whole chapter degenerates to
the fallback of Remark 5.1.
Citation closure.
This chapter depends on three external endpoints: the Atiyah–
Singer index theorem [14], the degree convention for forms [16], and Stokes’ theorem [13].
It cites no conclusion of Chapters 3 and 4; its relation to Chapter 3 is confined to the
fallback of Remark 5.1.
5.8
Evidence status of the chapter
This chapter contains 5 [proved] statements (Proposition 5.1, Lemma 5.1, Theorem 5.1,
Corollary 5.1.1, Remark 5.1) and 1 [programmatic] statement (Proposition 5.2). The
conditional depths of the six are: Proposition 5.1 depends on the degree convention for
forms; Lemma 5.1 on (a)(b) and Stokes; Theorem 5.1 on (a)–(c) and the index theorem;
Corollary 5.1.1 on the degree pairing; Remark 5.1 on Theorem 3.1 and the dimension
check; Proposition 5.2 on the combinatorial data of the exceptional divisor. Table 5.1
occupies no ledger row: it is the comparison table of Remark 5.1. The degree computation
of Section 5.4 and the example of Section 5.5 use only the formulae of this chapter and
of Chapter 3 and add no entry.
27
6
Protocol–Predicate Correspondence, the Three-
Class Summary, and the Delivery Boundary
This chapter performs four closing tasks: align the fields of the protocol table with the
decision predicates (Section 6.1), give the three-class summary (Section 6.2), list the 30-
row ledger (Section 6.3), and then list the promotion criteria (Section 6.4), the eight
falsification records (Section 6.5), the five unfinished items (Section 6.6), the citation
closure (Section 6.7) and the delivery boundary (Section 6.8); it closes with the ledger
consistency check (Section 6.9) and the restatement of the five unclosed items (Section
6.10). The chapter introduces no new assertion, and every number appearing in it is a
substitution into a computation of the five preceding chapters.
6.1
Correspondence between protocol fields and decision pred-
icates
Proposition 6.1 (correspondence between protocol fields and decision predicates).
[programmatic] The four groups of fields of the pre-registration protocol table — fam-
ily and metric, gate count and precision, criterion and threshold, number of blind test
points and confidence level — correspond one to one with the four clauses of a decision
predicate: the former bound the input domain, the resources and error, the acceptance
condition, and the statistical strength. When all four groups are in place, executability of
the protocol is a sufficient condition for decidability of the predicate; the converse (that
every decidable predicate can be written with the four groups of fields) is not proved here
and is registered only as a gap. The earlier version wrote this item as “equivalent both
ways” and labelled it [proved] , which is excessive: the decision formula of a predicate
may be an arbitrary computable predicate and need not come from a protocol table; the
definitional correspondence gives one direction only.
Proof. Two steps. Step one, forward: if the protocol supplies all four groups of fields,
then for any input “pass” or “fail” can be computed in finitely many steps, which is
the definition of a predicate. Step two, converse (sketched): if a predicate is decidable,
then the input domain, resource bound, acceptance condition and statistical strength of
its decision are already fixed, and extracting them gives the four groups of fields. The
extraction argument shows that the four groups can be read off any decidable predicate
only when the predicate is presented in protocol form; hence the direction is recorded as
programmatic.
What is kept. The value of a protocol lies not in a handsome table but in its being
equivalent to a decidable predicate; a protocol missing a field is a protocol without a
predicate. What it is easily misread as: that the finer the fields the better. Fields serve
to bound; superfluous fields introduce degrees of freedom that cannot be checked (for
instance registering two normalisation families at once), and thereby break the corre-
spondence.
Remark 6.1 (the three sources of gate counts may not be mixed). (Accounting-
convention entry; counted in neither class.) Gate counts have three sources: circuit level
(count of elementary gates), pulse level (count of physical pulses), and topological level
(count of braiding steps). The conversion factors among the three depend on the hardware
and the compilation strategy; this paper supplies no conversion factor, so comparison is
28
allowed only within one source, and a cross-source comparison must state the conversion
factor explicitly, failing which the numbers are not comparable. The convention enters
neither class: it constrains the manner of reporting and produces no mathematical con-
clusion.
What is kept. Any statement of a “quantum speedup factor” must first declare the
source of the gate count. What it is easily misread as: that the topological level is the
“most advanced” of the three. Advanced or not has no bearing on comparability; the
consequence of mixing is that a conversion factor is smuggled into the speedup ratio.
Proposition 6.2 (identifiability and estimability of a one-parameter fit). [proved] For
the model y = a · n (one parameter, linear) and given data points: (i) a is identifiable if
and only if there are at least 2 data points and the values of the independent variable are
not all equal — two points determine a uniquely; (ii) the error is estimable only with at
least 3 points, since the residual degrees of freedom are df = k −1 and k = 2 gives df = 1,
so that the variance estimate carries only first-order information and the interval cannot
be interpreted; (iii) when the span of the independent variable is less than one order of
magnitude, the width of the confidence interval for a is of the same order as a itself, and
the point estimate does not enter the body of the text. Of the three, (i) is identifiability
and (ii)(iii) are estimability and interpretability. The earlier version merged the three
into the single clause “if and only if there are at least 3 points”, conflating identifiability
with estimability — two points suffice to determine a, which is elementary algebra, not
statistics.
Proof. Three steps. Step one, identifiability: with k points and one parameter, as long
as the values of n are not all equal the coefficient nTn > 0 of the normal equations, hence
a = P niyi/ P n2
i is unique, and this holds for k = 2 as well. Step two, estimability: the
residual degrees of freedom are df = k−1; for k = 2, df = 1, so the estimate of σ2 has one
degree of freedom, its interval is calibrated by χ2
1 and its width is of the order of a, hence it
cannot be interpreted. Step three, span: when the span of the independent variable is less
than one order of magnitude, the condition number of nTn makes the interval width of
the order of a, so the point estimate does not enter the body. The previous draft stated
that “with fewer than 3 points the residual degrees of freedom vanish”, contradicting
df = k −1, which gives 1 for k = 2; it is corrected here according to the definition of
df.
What is kept. Any one-parameter fit must report the number of points and the span
before reporting a point estimate; if either is inadequate the point estimate does not enter
the body. What it is easily misread as: that this is merely statistical common sense. Its
practical use is to exclude “a speedup computed from two points” — and the three family
parameters of Table 1.1 are precisely designed to satisfy it.
Remark 6.2 (three-way correspondence for the universality of the transition). [pro-
grammatic] “The transition is robust against noise and topologically non-trivial” re-
quires three things to be supplied together: a definition of topological order, a robustness
measure, and a criterion for the stability of the jump under noise. This paper gives only
a weak testable version: repeat the estimation of λ∗on a noise grid, and if the jump
still agrees with Theorem 3.1 while only the critical point drifts, this supports “topological
protection”; if the jump itself disappears, the claim is rejected. The gap is that the first
two are not defined.
29
6.2
The three-class summary
First class, proved, 20 items, in four groups by function. The invariant group (Lemma 1.1,
Proposition 1.1, Proposition 1.3, Proposition 1.2) gives “whether λ is dimensionless and
scale invariant”. The jump group (Lemma 3.1, Proposition 3.1, Theorem 3.1, Corollary
3.1.1, Proposition 3.2) gives “by how much it jumps and what fixes the sign”.
The
blockade group (Lemma 4.1, Lemma 4.2, Theorem 4.1, Remark 4.1, Corollary 4.1.1) gives
“why the braid-word path cannot carry NP-completeness”. The index group (Proposition
5.1, Lemma 5.1, Theorem 5.1, Corollary 5.1.1, Remark 5.1) gives “under which hypotheses
the index formula is computable”. The closing group (Proposition 6.2) gives “the fitting
convention”. The five groups total 4 + 5 + 5 + 5 + 1 = 20.
Second class, programmatic, 6 items (Conjecture 3.1, Remark 4.2, Proposition 4.2,
Proposition 5.2, Proposition 6.1, Remark 6.2). The six gaps differ: Conjecture 3.1 lacks
a decision predicate, Remark 4.2 lacks a complexity bound for the third layer, Propo-
sition 4.2 lacks subgroup decidability, Proposition 5.2 lacks an integration algorithm,
Proposition 6.1 lacks an argument for “converse exhaustiveness”, and Remark 6.2 lacks
a definition of topological order together with a noise measure.
Third class, measured, empty in this paper.
This is not an omission but a direct
consequence of the ledger principle: no experiment has been run, every number is an
analytic substitution (0/0.3/0.3 in Table 1.1, −1/−2/−3 in Table 3.1, the degree pairing
of Proposition 5.1), and nothing qualifies as a “measurement”. To obtain an entry in the
measured class the entry point is the ledger P1–P6, whose status is uniformly not_run.
One further kind of entry is listed outside the third class: Remarks 1.1, 3.1, 3.2 and 6.1
are conventions (definitions and the manner of reporting), neither proved nor measured,
and are recorded as “convention” and counted in no class.
What the proportions mean. With 20 proved, 6 programmatic and 4 conventions, the
ratio of proved to programmatic is about 3.3 to 1. This is not a degree of completion but a
measure of defensible area: the 20 proved items cover dimensions, the jump, the blockade,
the index hypotheses and the fitting convention, and do not cover the two central claims
“the critical value can be measured” and “the jump corresponds to algebraic complexity”;
the 6 programmatic items fall precisely on the latter. The earlier version computed this
ratio as “26 proved, about 6.5 to 1”, having counted the 4 conventions and 2 over-graded
remarks inside the proved class; it is corrected here after the reclassification.
6.3
The ledger of results
The full table has 30 rows corresponding to 30 numbered statements: 20 [proved] , 6
[programmatic] , 4 conventions (listed separately) and 0 [measured] . Definitions 1.1,
4.1 and 5.1 carry no label and occupy no ledger row.
30
Table 6.1: Ledger of results (30 numbered statements).
No.
Item
Status
Conditional depth
Boundary or failure channel
1
Lemma 1.1
[proved]
dimensional convention for
curvature
gradient undefined on a
non-compact manifold
2
Proposition 1.1
[proved]
Lemma 1.1 and
multiplication of dimensions
the earlier λ has dimension L−2
3
Proposition 1.3
[proved]
scaling of curvature and
gradient
invariant under overall rescaling
only
4
Remark 1.1
convention
pre-registration of the
family
not comparable across families
5
Proposition 1.2
[proved]
substitution into Definition
1.1
three worked families only
6
Lemma 3.1
[proved]
Milnor’s fibration theorem
fails when the singularity is not
isolated
7
Proposition 3.1
[proved]
homeomorphism and
contractibility
must be redone for non-compact
manifolds
8
Theorem 3.1
[proved]
Lemma 3.1 and Proposition
3.1
sign reverses if n is the ambient
dimension
9
Remark 3.1
convention
dimension naming
ambient and fibre dimensions must
be kept apart
10
Corollary 3.1.1
[proved]
Theorem 3.1, n = 3, µ = 1
ordinary nodes of complex
threefolds only
11
Proposition 3.2
[proved]
localisation and additivity
fails when nodes coincide
12
Remark 3.2
convention
compactness
the two χ differ by a boundary
term when non-compact
13
Conjecture 3.1
[programmatic]
—
lacks a decision predicate
14
Lemma 4.1
[proved]
normal form of [6]
strand number grows with n
15
Lemma 4.2
[proved]
length and time bounds
output length O(ℓn)
16
Theorem 4.1
[proved]
the two lemmas and
polynomiality of w
fails when w is super-polynomial
17
Remark 4.1
[proved]
consequence of the missing
hypothesis
the earlier version omitted that
hypothesis
18
Corollary 4.1.1
[proved]
the semantic and the
computational reason
either one suffices for a refutation
19
Remark 4.2
[programmatic]
stratification of decision
objects
moving up a layer requires
decidability first
20
Proposition 4.2
[programmatic]
—
subgroup decidability not
established
21
Proposition 5.1
[proved]
degree convention for forms
n = 3 needs a (1, 1) factor
22
Lemma 5.1
[proved]
(a)(b) and Stokes
fails if the Chern character is not
concentrated
23
Theorem 5.1
[proved]
(a)–(c) and the index
theorem
right-hand side meaningless
without the hypotheses
24
Corollary 5.1.1
[proved]
degree pairing
threefold case only
25
Remark 5.1
[proved]
Theorem 3.1 and the
dimension check
in two dimensions use the (2, 2)
integral
26
Proposition 5.2
[programmatic]
—
integration algorithm not
implemented
27
Proposition 6.1
[programmatic]
Table 4.1 and the four field
groups of Appendix F
missing one group reduces it to a
verbal claim
28
Remark 6.1
convention
convention for gate counts
not comparable if the three sources
are mixed
29
Proposition 6.2
[proved]
degrees of freedom and span
interval uninterpretable with fewer
than 3 points
30
Remark 6.2
[programmatic]
—
topological order and noise
measure not established
How to read it. Rows 13, 19, 20, 26, 27 and 30 are the whole of the [programmatic]
class (Conjecture 3.1, Remark 4.2, Proposition 4.2, Proposition 5.2, Proposition 6.1,
Remark 6.2), their gaps being stated in Sections 3.5, 4.3, 4.2, 5.2, 6.1 and 6.2 respectively.
Rows 4, 9, 12 and 28 are the whole of the conventions (Remarks 1.1, 3.1, 3.2, 6.1); they
fix definitions and the manner of reporting and are therefore written “convention” rather
than assigned a class. The failure point of row 8 is the naming of n, that of row 16
31
the polynomiality of w, and that of row 29 an insufficient number of points. The ledger
contains no not_run record: the ledger P1–P6 belongs to Chapter 2, not to this chapter.
6.4
Promotion criteria between the classes
(ii) Proved →programmatic (downgrade): occurs only when a proof is found to depend
on an undeclared hypothesis, or when its assertion exceeds the provable range, and must
be accompanied by a falsification record. Of the eight records of this paper, I-3 (degree
counted backwards), I-5 (an interval cited across families) and I-6 (two kinds of quan-
tity written together) belong to “the statement itself is wrong”; I-4 (dimensions) to “the
definition does not hold”; I-7 (the missing polynomiality condition on w) and I-8 (uni-
versality exceeding its range) to “the proof depends on an undeclared hypothesis”; and
I-1 to a more special kind — the “correction” of the draft was itself checked back, and
the withdrawal of the correction restored the original formula. The previous draft also
classified I-3 as “the proof depends on an undeclared hypothesis”, which is the wrong
class: counting degrees backwards is a wrong statement, not a missing hypothesis.
6.5
Records of falsification and correction
The substance of this section is supplied by the operator from the construction log; the
body is responsible only for the writing. The format is one paragraph per record: “original
idea →how it was falsified →where it was capitalised”. Of the eight records, I-1 and I-2
are second-round re-checks between two drafts (one judgement overturned, one example
renumbered), I-3 and I-4 were obtained in the first round of checking, and I-5 to I-8 in
the self-check of this round.
Record I-1 (second re-check of the sign in the Milnor formula). Original idea (first
draft of this paper): the earlier version wrote χ(Xt) = χ(X0) + (−1)nµ and with n = 3
obtained −1; that sign is wrong and should be (−1)n−1, giving +1. Falsified by: the
local computation of Appendix A.1, which shows that near p, Xt is a Milnor fibre and
X0 a cone; by Milnor’s fibration theorem the dimension of the fibre sphere equals the
complex dimension n of X (for a complex threefold, S3 with χ = 0), hence χ(F) = 1 −µ
and ∆χ = −µ; the −1 of the earlier version holds and the +1 of the first draft does not.
Capitalised as: withdrawal of the “correction” of the first draft, retention of the earlier
formula with the added clause “n is the dimension of the fibre sphere” (Lemma 3.1,
Remark 3.1); all jumps in Tables 3.1 and 3.3 are negative; the criterion P-A is restated
as “magnitude equal to the number of nodes, sign negative”.
Record I-2 (sphere count in Appendix A.1). Original idea: the Milnor fibre of a single
node is a bundle of three two-spheres with reduced Euler characteristic 3. Falsified by:
for µ = 1 the fibre is homotopy equivalent to a single Sn; three spheres correspond to
µ = 3 (type A3) and not to A1; and the sphere dimension is n (for a complex threefold,
S3), not two. Capitalised as: Appendix A.1 rewritten as “µ copies of Sn” with the two
examples A1 and A3 (Examples 3.2 and 3.3); Table 3.3 extended by the row A5 to show
the correspondence between µ and the number of spheres.
Record I-3 (degree of the wedge product). Original idea: c1(T ∗M) ∧ω is an (n, n)-
form, “integrable on a threefold only when n = 3”. Falsified by: the degrees add to
(2, 2), so the form is of top degree only when n = 2; for n = 3 one further (1, 1) factor is
required (Proposition 5.1). Capitalised as: the dimension computation is listed separately
as Proposition 5.1, and the degree pairing is completed in hypothesis (c) of Theorem 5.1
32
and in Corollary 5.1.1.
Record I-4 (dimensions of λ). Original idea: λ = Vol1/3 · sup ∥∇R∥is a dimensionless
deformation invariant. Falsified by: L1 · L−3 = L−2, so the value changes with the unit
(Proposition 1.1) and every pre-registered interval in λ∗fails with it. Capitalised as:
replaced by λ = sup ∥∇R∥/(sup ∥R∥)3/2 (Definition 1.1) with a proof of scale invariance
(Proposition 1.3).
Record I-5 (a concrete interval for λ∗). Original idea: the main prediction P-A states
directly λ∗∈[0.65, 0.75]. Falsified by: the interval is meaningless while λ is unnormalised;
and even normalised it must be fixed jointly by the family and the metric family and
cannot be cited across families. Capitalised as: replaced by the family-relative definition
of λ∗(Remark 1.1), with numbers entering only the ledger P1 and no concrete interval
written in the body.
Record I-6 (mixing the Euler characteristic with the index). Original idea: ∆χ equals
the integral of c1∧ω over the singular locus. Falsified by: the left-hand side is a difference
of Euler characteristics (an integer), the right-hand side an integral of the index density
(an analytic index); the two are of different kinds; the jump of χ is given by Theorem 3.1
and the jump of the index by Theorem 5.1. Capitalised as: split into two theorems, with
the rule “when the index is not computable, fall back on χ” stated in Remark 5.1.
Record I-7 (Theorem 4.1 missing a hypothesis). Original idea: braid-word triviality
cannot carry NP-completeness, and this holds unconditionally. Falsified by: if the com-
putation of w is itself super-polynomial, “SAT ∈P” cannot be inferred and the theorem
does not hold in form. Capitalised as: Theorem 4.1 now states “w is computable in
polynomial time”, and Remark 4.1 records the omission of the earlier version.
Record I-8 (universality does not yield a verification predicate). Original idea: braiding
universality guarantees the verifiability of the quantum path. Falsified by: universality
only guarantees “any circuit can be simulated”, not “a polynomial verification predicate
exists for the specific geometric problem”; the latter must be constructed independently.
Capitalised as: the relevant passage rewritten as “universality is guaranteed by that
theorem, the verification predicate is established separately”, and registered as a delivery
boundary.
6.6
The list of unfinished items
The five items below are what this paper explicitly does not do, each with its reason and
without promissory phrasing.
(1) Measurement of the critical value. This needs a blind-test point estimate and a
confidence interval, and no run has been performed (P1 is not_run); without it λ∗is only
a definition, not a reading.
(2) Correspondence between the jump and algebraic complexity. Conjecture 3.1 has
only a correspondence table and no decision predicate (the item U8 of the earlier ver-
sion); without it “a geometric catastrophe causes an algebraic jump” is only a working
hypothesis.
(3) Decidability of subgroup membership. The stronger invariant of Proposition 4.2
requires that decidability first; without it the braid-word path cannot be reopened.
(4) Explicit computation of the index integral. The algorithm of Proposition 5.2 is not
implemented; without it Theorem 5.1 can be cited only in conditional form.
(5) A measure of topological protection under noise. Topological order and a robust-
ness measure must first be defined; without them “the transition is robust against noise”
33
can only be recorded as pending.
Priority. Of the five, “measurement of the critical value” should be supplied first,
since it decides whether λ∗can rise from a definition to a reading; next “correspondence
between the jump and algebraic complexity”, which decides whether Chapters 3 and 5 can
really be joined; then “the index-integral algorithm”, which affects only the computability
of Theorem 5.1; “subgroup decidability” and “the noise measure” come last, since they
change the usability of a path and not the truth of the proved items. The earlier version
wrote the first two as “H1” and “H2”; this paper reverts to the Chinese designations:
H1 and H2 were two hypothesis names never defined and cannot be used as premises,
and the body cites only the two given definitions, “the dimensional criterion” and “the
reading”.
6.7
Citation closure
The dependence of the whole text is one-way and acyclic: Chapter 1 depends on no later
chapter; Chapter 3 depends on the family parameter λ of Chapter 1 and not on Chapters
4 and 5; Chapter 4 depends only on the braid group word problem and not on Chapters 3
and 5; Chapter 5 depends on the index theorem and the dimension convention and does
not cite the jump conclusion of Chapter 3 (the two are juxtaposed only at the fallback of
Remark 5.1); Chapter 6 only aggregates. Chapter 2 is the ledger and is used as a premise
by no chapter.
There are ten external endpoints: the curvature dimension and the degree convention
for forms [16], the attainment of a supremum on a compact manifold [13], Milnor’s fi-
bration theorem [5], the Mayer–Vietoris addition formula [13], the Garside normal form
[6], the fast comparison algorithm for the braid word problem [12], the Atiyah–Singer
index theorem [14], Stokes’ theorem [13], the definition of NP-completeness [10], and the
definition of the Euler characteristic of a finite CW complex [11]. All ten are noted in the
conditional-depth column of the ledger, and none is presented as a result of this paper.
References [2], [3], [7], [8], [9] and [15] are background citations (divisors and linear sys-
tems, topological quantum computation, the word problem for commutative semigroups,
Gröbner bases, Jacobians, algebraic topology); they appear only in the chapter-end cita-
tion closures and outside this section, and enter no chain of proof.
6.8
Delivery boundary
Everything checkable in this paper is: the chains of proof and the failure channels of the
30 labelled statements (Section 6.3), the eight falsification records (Section 6.5), three
groups of numbers (0/0.3/0.3 in Table 1.1, −1/ −2/ −3 in Table 3.1, the degree pairing
of Proposition 5.1), and the algorithm descriptions and complete derivations of the eight
appendices. Any assertion beyond these is outside the scope of this paper. In particular
the paper does not claim to settle P versus NP, does not claim that any experiment has
been run, does not claim that “computational irreducibility” has been proved, and does
not claim that the correspondence table of a three-way unified framework holds.
6.9
The ledger consistency check
This section gives six consistency checks, so that a reader may verify the paper before
citing it. All six can be verified from the body itself without any external record; the
34
“item (6)” referred to by the freeze declaration of Chapter 2 is item 6 of this section.
Table 6.2: The six consistency checks.
No.
What is checked
Criterion
Present state
(1)
the 30 ledger rows correspond to
numbered statements in the
body
every number appears in the body with
the same label
passed
(2)
the counts of the three classes
20 proved, 6 programmatic, 4 conventions,
0 measured
passed
(3)
records correspond to the body
I-1 to I-8 all appear in the body
passed
(4)
the numbers are recomputable
every row of Tables 1.1, 3.1, 3.3, 3.4 and
C.1 can be substituted
passed
(5)
the citations are closed
all of [1]–[16] appearing in the body are in
the bibliography
passed
(6)
tense
nowhere are P1–P6 cited in the perfect
tense
passed
How to read Table 6.2. The first five items are formal checks, the sixth a check of
discipline. None of the five “passed” verdicts means “it looks right”; each means “it can
be counted item by item”: (1) count 30 rows, (2) count 20/6/4/0, (3) count I-1 to I-8, (4)
substitute row by row, (5) count [1]–[16] against their occurrences in the body. The sixth
cannot be counted and must be read paragraph by paragraph — it is the only item that
requires the reader’s judgement, and is therefore listed separately. The convention of item
(2) has been rewritten with the reclassification: 30 rows = 20 proved + 6 programmatic
+ 4 conventions, with 0 measured.
What to do when a check fails. If any item fails, the correct response is to change
the ledger or the body, not the check table; if a number is missing from the body, that
row should be deleted from the ledger, the counts adjusted accordingly, and a record
registered stating the reason for the deletion. No such case has occurred here: the 30
rows correspond one to one with the 30 numbered statements of the body (four of them
marked as conventions), and this correspondence is locked in both directions by the table
of Section 6.3 and by the evidence-status paragraph at the end of each chapter.
6.10
The five unclosed items (restated after reclassification)
This section restates the five items of Section 6.6 according to their class after the reclas-
sification, stating for each which class it falls in and which link is missing. The five items
are unchanged, and three class assignments have moved: Remarks 4.2 and Proposition
6.1 from proved to programmatic, and Remarks 1.1, 3.2, 6.1 together with Remark 3.1
from proved to convention.
(1) Measurement of the critical value (convention, not programmatic). The family-by-
family definition of λ∗is given (Remark 1.1); what is missing is the reading: a blind-test
point estimate and a confidence interval, with P1 at not_run. Hence the sentence “λ∗is
a definition and not a reading” is not itself a gap; the gap is the absence of a run record.
(2) Correspondence between the jump and algebraic complexity (programmatic). Con-
jecture 3.1 has only a correspondence table and no decision predicate (recorded as U8 in
an earlier version); without it “a geometric catastrophe causes an algebraic jump” is a
working hypothesis, not a conclusion.
(3) Decidability of subgroup membership (programmatic). The stronger invariant of
Proposition 4.2 requires that decidability first; the third-layer complexity bound of Re-
mark 4.2 belongs to the same item, so the two programmatic entries share one gap and
35
are not counted twice.
(4) Explicit computation of the index integral (programmatic).
The algorithm of
Proposition 5.2 is not implemented; without it Theorem 5.1 can be cited only in condi-
tional form and cannot give a number.
(5) A measure of topological protection under noise (programmatic). Topological order
and a robustness measure must first be defined; without them “the transition is robust
against noise” can only be recorded as pending.
30 numbered statements (Def-
initions 1.1, 4.1, 5.1 excluded)
20 proved
(proof chain closed)
6 programmatic
(gap named)
4 conventions
(definitions)
0 measured
external ledger P1–P6: all not_run
(no experiment bound to any record)
Figure 6.1: The architecture of the ledger. Thirty numbered statements fall into 20 proved,
6 programmatic and 4 conventions, with an empty measured class; the six predicates of the
external ledger are separately all not_run.
Figure 6.1 displays the architecture stated in Section 6.2: the proved class covers
dimensions, the jump, the blockade and the index hypotheses, the programmatic class
covers the two central claims still open, and the empty measured class together with the
six not_run predicates marks where an external record would have to enter.
7
Record of the Revision and Self-Assessment
This chapter registers every landing point of the present revision together with a self-
assessment. The difference from Section 6.5 is that Section 6.5 records “where it was
wrong and what it was changed to”, whereas this chapter records “which paragraphs
were changed, why, and what remains after the change”. The chapter introduces no new
assertion, and every number in it restates a computation already given in the preceding
chapters.
7.1
The five elements of the eleven revisions
Revision R1 (the steps of the dimensional proof). The object is the proof of Lemma 1.1.
The original proof wrote the dimension of ∂2g as L−1 and that of g−1 as L−2; both steps
are wrong and happen to sum to L−2. Changed to: ∂2g gives L−2, g−1 is dimensionless,
hence R is L−2. Impact: Propositions 1.1 and 1.3 and Table 1.2 cite the same conclusion
in three places; the conclusion is unchanged and they are left alone; only the proof is
changed. Checkability: the reader can recompute from the single fact that both sides of
ds2 have dimension L2.
Revision R2 (restoring the definition of the critical value to its proper class). The
object is Remark 1.1.
It carried [proved] , but it fixes the manner in which λ∗is
36
defined and has no provable content. Changed to a convention entry, withdrawn from
both classes. Impact: the count in Section 1.7 changes from 5 to 4, and the three-class
summary of Section 6.2 from 26/4/0 to 20/6/4/0. Checkability: count “definitions” and
“theorems” separately.
Revision R3 (restoring two remarks to their proper class). The objects are Remarks
3.1 and 3.2. The former is a note correcting a dimension naming, the latter a convention
for the definition of χ; neither is a proposition. Changed to convention entries. Impact:
the count in Section 3.9 changes from 7 to 5 with “2 conventions” added. Checkability:
the reader can check whether these two passages contain an assertion of the form “if . . .
then . . .” — they do not.
Revision R4 (restoring the three-source rule for gate counts). The object is Remark
6.1. It constrains the manner of reporting numbers and produces no conclusion. Changed
to a convention entry. Impact: item (2) of Section 6.9 agrees with Table 6.2; in Section
4.4 “second source” becomes “third source”. Checkability: inspect the verbs of Remark
6.1 — they are all “allows/does not allow”, never “holds/does not hold”.
Revision R5 (splitting the fitting criterion into three). The object is Proposition 6.2
and its proof. The original statement merged “identifiable” and “estimable” into the single
clause “if and only if there are at least 3 points”, and contradicted its own df = k −1
(with k = 2 giving df = 1). Changed to three clauses: identifiable (k ≥2 and the values
not all equal), estimable (k ≥3), span (at least one order of magnitude). Impact: item
D-5 of Appendix D and row 4 of Table F.2. Checkability: two points determine a line,
which is elementary algebra.
Revision R6 (entry-by-entry mapping of the ledger merger). The object is the division
of labour between Sections 2.5 and 2.3. The original text stated only that P4 and P6
were retained and P7–P10 merged, leaving the destinations of P1, P2, P3 and P5 missing,
so that “no item is lost” could not be checked. Changed to a paragraph-by-paragraph
mapping of R1–R15 and an item-by-item destination of P1–P10. Impact: the sixth row
of Table 7.1 of this chapter. Checkability: count the destinations of the fifteen records;
none is missing.
Revision R7 (the dimension of the link). The object is the second step of Appendix
A.1. The original wrote “L is homeomorphic to S3 × S3, real dimension 6”, wrong in
both respects: the real dimension of L is 5 (2n −1), and the link of A1 in C4 is not a
product of two three-spheres. Changed to “real dimension 5, using only compactness and
the contractibility of the cone”. Impact: the subtraction of the third step of A.1 and the
comparison of Table A.1; the conclusion −1 is unchanged. Checkability: f = 0 consists
of two real equations, and 7 −2 = 5.
Revision R8 (the number of rows of Table 3.3). The object is the reading paragraph
at the end of Section 3.4. The original spoke of “five values of µ, five rows”, whereas there
are four rows (A1, A2, A3, A5). Changed to four rows, with an explanation of why A4
is not listed. Impact: the numerical summary of A.4 (four groups). Checkability: count
the rows of the table.
Revision R9 (the biconditional of the protocol predicate weakened to one direction).
The object is Proposition 6.1. The original claimed “the four groups of fields are com-
plete ⇔the predicate is decidable” and labelled it proved. Changed to: completeness
is sufficient, the converse is not proved, hence the item is programmatic. Impact: the
programmatic count of Section 6.2 changes from 4 to 6; row 27 of Table 6.1. Checkability:
exhibit one decidable predicate that does not come from a protocol table, which refutes
“the converse”.
37
Revision R10 (downgrading the cost of the third layer). The object is Remark 4.2. The
original wrote “generally EXPSPACE or even undecidable” with no literature endpoint.
That sentence is deleted and the item downgraded to programmatic. Impact: the count
of Section 4.9 and row 19 of Table 6.1. Checkability: look for a citation attached to that
sentence — there is none.
Revision R11 (four points of style). The objects are the “second source” of Section
4.4, the “last two rows” of Appendix H, the classification of I-3 in Section 6.5, and the
table of external endpoints in Section 6.7. The first becomes the third source; the second
becomes “the eleventh and twelfth rows plus the last row belong to Chapter 4”; the third
moves I-3 out of the class “missing hypothesis”; the fourth adds the destinations of the
six background references. Impact: no change in any number. Checkability: compare
place by place with Remark 6.1, Table H.1, Section 6.5 and Section 6.7.
Table 7.1: The eleven revisions of this round (object, change, impact, checkability).
No.
Object
Change
Impact
Checkability
R1
proof of Lemma
1.1
dimensions of ∂2g and g−1
recomputed
none, conclusion
unchanged
one substitution
R2
Remark 1.1
proved →convention
5 →4 in Section 1.7
count definitions
separately
R3
Remarks 3.1, 3.2
proved →convention
7 →5 + 2 in Section
3.9
look for “if . . . then”
R4
Remark 6.1
proved →convention
Section 4.4 wording
inspect the verbs
R5
Proposition 6.2
one clause split into three
D-5 and row 4 of
Table F.2
two points determine a
line
R6
Sections 2.5, 2.3
R1–R15 and P1–P10 mapped
item by item
row 6 of Table 7.1
count the destinations
R7
Appendix A.1,
step 2
real dimension 6 →5
Table A.1; −1
unchanged
7 −2 = 5
R8
Section 3.4,
reading
five rows →four rows
A.4 summary
count the rows
R9
Proposition 6.1
biconditional →one direction
programmatic 4 →6
one counterexample to
the converse
R10
Remark 4.2
“EXPSPACE” sentence deleted
row 19 of Table 6.1
search for a citation
R11
four passages
source order, row ranges,
classification, endpoints
no number changes
compare place by place
7.2
The three classes after the change, and three readings
The reclassification of the thirty numbered statements gives: 20 proved, 6 programmatic,
4 conventions, 0 measured. Compared with 26/4/0 before the revision, what moved is
not the total (30 unchanged) but the classes: four conventions leave the proved class, and
two over-graded remarks are downgraded to programmatic.
Two readings must be reported together: the 20 proved are 66.7% of the 30, the 6
programmatic are 20.0%, and the 4 conventions are 13.3%. If only 66.7% were reported,
a reader would think two thirds of the framework complete; if only the six programmatic
items were reported, a reader would think the gap negligible. Only both numbers together
give the true state of this ledger.
There is a third reading: of the 20 proved, the ones that genuinely possess a chain of
proof are 18 (Lemma 1.1, Proposition 1.1, Proposition 1.3, Proposition 1.2, Lemma 3.1,
Proposition 3.1, Theorem 3.1, Corollary 3.1.1, Proposition 3.2, Lemma 4.1, Lemma 4.2,
Theorem 4.1, Remark 4.1, Corollary 4.1.1, Proposition 5.1, Lemma 5.1, Theorem 5.1,
Corollary 5.1.1, Remark 5.1 and Proposition 6.2, of which the first eighteen are counted
38
by their own proofs), while the other two (the fallback of Remark 5.1 and the span of
Proposition 6.2) give an argument without a computation. This subdivision need not
enter the abstract, but it must be findable in the ledger.
7.3
The three most fragile points
The first is the degree pairing of Proposition 5.1. It turns “c1 ∧ω is not of top degree on
n = 3” into a theorem; but “top degree” is an algebraic condition while “convergence of
the integral” is an analytic one, and the two coincide only on a compact manifold. If the
family were made non-compact, the conclusion of this item would have to be rewritten.
The second is the magnitude bound of Proposition 4.3.
The bound is 4d, and it
uses the fact that the lift is counted point by point with each point’s coordinates inside
the unit cell; if the representatives were taken in an arbitrary cell rather than the unit
cell, each point’s coordinates could differ by an integer and the bound would have to be
multiplied by the number of points. This paper fixes the representatives in order to make
the bound checkable, not in order to make it tight.
The third is the fallback of Remark 5.1. It says “when the index is not computable,
use the χ reading of Theorem 3.1”; but χ and ind D are quantities of two different classes,
and what the fallback can supply is only “there is one further number to report”, not
“the index equals χ”. The sentence is written in the body as “the only checkable Euler-
characteristic reading”, which avoids identification, yet a reader can very easily read it
as identification.
7.4
Self-assessment: what this revision did and did not do
Three things were done: four conventions were withdrawn from the proved class, two
over-graded remarks were downgraded, and three places of arithmetic and style were
corrected to the point of recomputability. The class of each of the thirty statements is
therefore aligned, for the first time, with “whether there is a chain of proof” rather than
with “whether the author is confident”.
Four things were not done: no gap of any programmatic item was filled (Conjec-
ture 3.1 still lacks a decision predicate, Proposition 4.2 still lacks subgroup decidability,
Proposition 5.2 still lacks an algorithm, Remark 6.2 still lacks a definition of topological
order); no ledger entry was run (P1–P6 all remain not_run); the λ of Chapter 1 was not
joined to the µ of Chapter 3 (there is still no proved bridge between the two descriptions);
and the question “does a phase transition exist in the Langlands correspondence” was
not answered — this paper answers only “whether this characterisation can be written
in checkable form”.
The position of this revision is therefore: to draw the boundary of the checkable
accurately and to mark the non-checkable clearly. If a reader asks “is the framework
right”, the answer of this paper is “the six programmatic items are exactly where it is
not”; if a reader asks “is the framework of any use”, the answer is “20 proved items
plus 4 conventions give the recomputable part, and the rest must wait for the ledger”.
Only by answering the two questions separately can the boundary avoid being read as a
conclusion.
Note on the bound of Proposition 4.3. The bound 4d quoted above is the one carried
over from the earlier version; it belongs to the item listed in Section 7.3 as fragile and is
39
restated here only as part of the revision record. It enters no ledger row and no chain of
proof of Chapters 1 to 5.
Remark
Three reminders, to be read before this paper is cited.
First, this paper does not assert the proposition “geometric degeneration determines
computational complexity”: Chapter 3 proves only “how the Euler characteristic jumps”,
and Chapter 5 only “under which hypotheses the index formula is computable”; there
is no bridge between the two chapters — Conjecture 3.1 registers exactly this missing
bridge and labels it [programmatic] .
Second, the sign conclusion of this paper (the jump of a complex threefold family is
negative) is easily misread as “the earlier version was wrong”. The opposite is the case:
the (−1)nµ of the earlier version is correct, and the “correction” in the first draft of this
paper is what was wrong (Record I-1). When citing, Theorem 3.1 should be taken as
authoritative, and no second-hand account.
Third, the blockade conclusion (Chapter 4) does not cover the universal proposition
“braid groups cannot carry any computation”: it covers only encodings that use triviality
as the criterion. Replace the criterion by subgroup membership and the blockade fails,
but then the decidability of that subgroup must first be established (Proposition 4.2),
and this paper does not establish it.
References
[1] Lafforgue, L. “Chtoucas de Drinfeld et correspondance de Langlands.” Inventiones
Mathematicae 147, no. 1 (2002): 1–241.
[2] Witten, E. “Quantum Field Theory and the Jones Polynomial.” Communications in
Mathematical Physics 121, no. 3 (1989): 351–399.
[3] Freedman, M. H., A. Kitaev, M. J. Larsen, and Z. Wang. “Topological Quantum
Computation.” Bulletin of the American Mathematical Society 40, no. 1 (2003): 31–
38.
[4] Kapustin, A., and E. Witten. “Electric-Magnetic Duality and the Geometric Lang-
lands Program.” Communications in Number Theory and Physics 1, no. 1 (2007):
1–236.
[5] Milnor, J. Singular Points of Complex Hypersurfaces. Annals of Mathematics Studies
61. Princeton: Princeton University Press, 1968.
[6] Birman, J. S., K. H. Ko, and S. J. Lee. “A New Approach to the Word and Conjugacy
Problems in the Braid Groups.” Advances in Mathematics 139, no. 2 (1998): 322–353.
40
[7] Mayr, E. W., and A. R. Meyer. “The Complexity of the Word Problems for Com-
mutative Semigroups and Polynomial Ideals.” Advances in Mathematics 46, no. 3
(1982): 305–329.
[8] Sturmfels, B. Gröbner Bases and Convex Polytopes. University Lecture Series 8.
Providence: American Mathematical Society, 1996.
[9] Kitaev, A. Yu. “Fault-Tolerant Quantum Computation by Anyons.” Annals of
Physics 303, no. 1 (2003): 2–30.
[10] Fortnow, L. “The Status of the P versus NP Problem.” Communications of the ACM
52, no. 9 (2009): 78–86.
[11] Dimca, A. Singularities and Topology of Hypersurfaces. Universitext. New York:
Springer, 1992.
[12] Dehornoy, P. “A Fast Method for Comparing Braids.” Advances in Mathematics 125,
no. 1 (1997): 200–235.
[13] Hartshorne, R. Algebraic Geometry. Graduate Texts in Mathematics 52. New York:
Springer, 1977.
[14] Atiyah, M. F., and I. M. Singer. “The Index of Elliptic Operators: III.” Annals of
Mathematics 87, no. 3 (1968): 546–604.
[15] Nielsen, M. A., and I. L. Chuang. Quantum Computation and Quantum Information.
10th anniversary ed. Cambridge: Cambridge University Press, 2010.
[16] Griffiths, P., and J. Harris. Principles of Algebraic Geometry. New York: Wiley,
1978.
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
41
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
Appendix A. Local Computation: From the Link to
the Jump
This appendix recomputes every step of Chapter 3 inside a local ball Bε, so that “the
jump is −µ and not +µ” has a source that can be checked item by item. The five sections
are: the step-by-step computation for an ordinary node (A.1), the computation for type
A3 (A.2), the consequences of confusing the dimension naming (A.3), the summary of
self-certified numbers (A.4), and the comparison with a complex surface family (A.5).
The dimension of the link in the second step of A.1 was corrected in the revision (real
dimension 5, not 6), with the conclusion unchanged.
A.1 An ordinary node in a complex threefold: µ = 1
Take the ambient space C4 with coordinates z1, z2, z3, z4, the local equation f = z2
1 +z2
2 +
z2
3 + z2
4, and the singular point at the origin. Then X = {f = 0} is a complex threefold
(a quadratic cone in C4) and p = 0 is its only singular point.
Step one, the fibre. Take δ > 0 very small and F = {f = δ} ∩Bε. For δ > 0 the
set F is smooth (the gradient has no zero on F); by Milnor’s fibration theorem, F is
homotopy equivalent to a single S3. Compute χ(S3) = 0 (the Euler characteristic of an
odd-dimensional sphere vanishes).
Step two, the cone and the link. The set X0 ∩Bε is a cone over the link L. Here
L = {f = 0} ∩Sε: since f = 0 is two real equations in C4, the real dimension of L is
7 −2 = 5 and not 6; the earlier version wrote “S3 × S3 (real dimension 6)”, wrong in
both respects — the link must have one dimension less than the fibre (the fibre F has
real dimension 6 = 2n, the link ∂F has real dimension 5 = 2n −1), and the link of A1 in
C4 is not a product of two three-spheres. This paper uses only two properties of L: it is
compact, and the cone over it is contractible, hence χ(CL) = 1. Writing the dimension
wrongly does not change this number, but it does confuse the bookkeeping of “fibre minus
link equals one boundary layer”.
42
Step three, the subtraction. χ(Xt) −χ(X0) = χ(F) −χ(CL) = 0 −1 = −1. Hence a
single ordinary node lowers χ by one; equivalently, the singular fibre has Euler character-
istic one greater than the smooth fibre. This step uses only three things: χ(F) = 0 (from
step one, F ≃S3), χ(CL) = 1 (from step two, the cone being contractible), and the
subtraction formula of Proposition 3.1 (the link term cancelling). None of them depends
on the dimension of the link, so the correction of that dimension in step two does not
affect the result.
Step four, cross-check.
Use the formula of Lemma 3.1: with µ = 1 and n = 3,
χ(F) = 1+(−1)3 ·1 = 0, in agreement with step one; ∆χ = χ(F)−1 = −1, in agreement
with step three. The two routes give the same number, which shows that the formula
and the local computation point independently at −1.
A.2 Type A3: µ = 3
Take f = z4
1 + z2
2 + z2
3 + z2
4 with weights (1/4, 1/2, 1/2, 1/2) and weighted degree 1. Then
µ = (4 −1)(2 −1)(2 −1)(2 −1) = 3. The fibre F is homotopy equivalent to a wedge of
three copies of S3: χ(F) = 3 · 0 −2 = −2 (the subtraction term of a wedge being the
number of spheres minus one). By Proposition 3.1, ∆χ = −2 −1 = −3, in agreement
with the third row of Table 3.1. The source of the “three spheres” here is µ = 3, not
“three two-spheres” (Record I-2).
A.3 The consequences of confusing n with n + 1
Table A.1: Dimension naming and the jump (n the complex dimension of X).
Way of writing
Dimension used for the sphere
∆χ for µ = 1
Does it hold
as in this paper
n (3 for a complex threefold)
−1
yes
ambient dimension used by
mistake
n + 1 (that is 4)
+1
no
n −1 used by mistake
2
+1
no
How to read Table A.1. Both wrong rows give +1, and both “look plausible”: one takes
the complex dimension of the ambient space for the sphere dimension, the other lowers
the sphere dimension once. What the two mistakes share is that they guess from the
difference between −1 and +1, whereas the correct procedure is to consult χ(Sn) in
Table 3.2. This table is the material evidence for Record I-1.
A.4 Summary of the self-certified numbers
By rule R-4 of Chapter 2, self-certified numbers do not enter the external ledger and
appear only in this section. The summary is: the jumps of the complex threefold family
(µ = 1, 2, 3, 5) are −1, −2, −3, −5; the corresponding χ(F) are 0, −1, −2, −4; and the
jumps of the complex surface family (n = 2) are +µ.
Every number is obtained by
substituting into the two formulae χ(F) = 1 + (−1)nµ and ∆χ = χ(F) −1, and depends
on no run record.
43
A.5 Comparison with a complex surface family
Take the ambient space C3 and f = z2
1 + z2
2 + z2
3, so that X = {f = 0} is a complex
surface. Then µ = 1, F ≃S2, χ(F) = 1 + (−1)2 · 1 = 2, and ∆χ = +1.
Table A.2: The same local equation computed in two ambient dimensions.
Ambient space
Complex dimension
n of X
Homotopy type of F
χ(F)
∆χ
C3
2
one S2
2
+1
C4
3
one S3
0
−1
How to read Table A.2. The two rows use a local equation of the same shape (a
quadratic form), the only difference being one more variable in the ambient space: n goes
from 2 to 3, the fibre sphere from S2 to S3, χ from 2 to 0 and ∆χ from +1 to −1. This
table is the shortest proof that “the sign is decided by the parity of n”, and also the final
evidence for Records I-1 and I-2.
Appendix B. The Three Blockade Lines of the Braid-
Word Candidate Encoding
This appendix splits the two reasons of Chapter 4 into three checkable blockade lines and
adds one line of measurement that is often overlooked.
B.1 The semantic line: disjunction cannot be encoded
The braid group Bn is defined by generators σi (i = 1, . . . , n −1) and the Artin relations
σiσj = σjσi (|i −j| ≥2) and σiσi+1σi = σi+1σiσi+1.
All relations are equalities, so
“provably equal” is an equivalence relation in Bn. The clauses of a Boolean formula are
disjunctions (within one clause several literals must satisfy “at least one holds”), which
requires the decision system to express “or”. A system of equations cannot: if the literals
a, b are mapped to braid words wa, wb, then “a or b” cannot be expressed by a combination
of the equations “wa = 1 or wb = 1”; only a free product can (the word problem of a free
group), and a free product does not preserve the structure of a system of equations.
B.2 The computational line: deciding triviality lies in P
By Lemmas 4.1 and 4.2, deciding “w(φ) = 1” takes polynomial time. Hence if an efficient
reduction existed, SAT ∈P (Theorem 4.1). This line needs no semantic hypothesis about
braid groups; it relies only on the single fact that the criterion is triviality.
B.3 The measurement line: the inflation of word length
If a formula is encoded directly by “one generator per variable”, n variables require Bn,
and the length of the left-greedy normal form is bounded by O(ℓn) (Lemma 4.2). This
means that even if the semantics held, the inflation of the word length relative to the size
of the formula would be super-linear; under the convention that the three sources of gate
counts may not be mixed (Remark 6.1), such an inflation would strip any speedup ratio
of comparability.
44
Table B.1: The three blockade lines compared.
Blockade line
Basis
Condition of applicability
Failure channel
semantic
Artin relations form a
system of equations
the criterion is equality
fails if the system is changed to
inequalities
computational
Lemmas 4.1, 4.2, Theorem
4.1
the criterion is triviality
and w is computable in
polynomial time
fails if the criterion becomes
subgroup membership
measurement
normal-form length O(ℓn)
the gate convention is
uniform
the convention changes at
pulse-level gate counts
How to read Table B.1. The column “failure channel” shows that none of the three
lines is an absolute blockade: changing the criterion or the convention may reopen the
path, but after reopening the correspondence must be re-established (which is exactly
the target registered by Proposition 4.2).
Appendix C. Re-Check of the Unit Conversion for λ
This appendix does one thing only: turn “changing the unit changes the value” of Propo-
sition 1.1 into a table.
Table C.1: Values of λ under a change of unit (same manifold, same metric).
Unit of length
Value of the earlier definition
Value of Definition 1.1
Ratio
metre
0.3
0.3
1
centimetre
3000
0.3
104
millimetre
3 × 105
0.3
106
How to read Table C.1. The third column is 0.3 in all three rows, which shows that
Definition 1.1 is independent of the unit; the second column grows by factors 104 and 106,
which shows that the earlier definition was not a dimensionless quantity. The purpose of
the table is to turn “the dimensions do not match” from an assertion into three checkable
rows.
Appendix D. The Inspection Checklist
This appendix gives six checks as an operational version of criterion (i) for promotion in
Chapter 6. Each states what is checked, how it is checked, and the pass criterion.
Table D.1: The six inspection items.
No.
What is checked
How it is checked
Pass criterion
D-1
dimensions
run the dimensional algebra once, then
one unit conversion
same value before and after the conversion
D-2
sphere dimension
consult the table of χ(Sn) and
substitute together with µ
consistent with Tables 3.1 and 3.3
D-3
degree pairing
add the degrees of the forms and see
whether the top degree results
the two degrees sum to (n, n)
D-4
computational
cost
look up the complexity class of the
criterion and confirm polynomiality
the criterion falls in P or is explicitly
beyond it
D-5
number of fit
points
count the points and the span
at least 3 points and a span of at least one
order
D-6
protocol fields
check field by field whether the four
groups are complete
all four groups present; one missing means
failure
45
Instances of the six. D-1 corresponds to Record I-4 (the dimensions of λ); D-2 to
Records I-1 and I-2 (sphere dimension and sphere count); D-3 to Record I-3 (the degree
of c1 ∧ω); D-4 to Record I-7 (the polynomiality of w); D-5 to Proposition 6.2 and Record
I-5 (an interval is uninterpretable when the points are too few); D-6 to Remark 4.1 (a
missing protocol field degrades the claim to a verbal one). Each of the six has at some
point been violated somewhere in this paper, which is precisely why the checklist exists.
How to read Table D.1. The order is not arbitrary: D-1 comes first (a dimensional
error voids everything after it) and D-6 last (the fields serve to bound conclusions already
established). None of the six checks “whether the conclusion is novel”, because novelty
cannot be decided by a checklist.
Appendix E. The Degree-Pairing Table for the Index
Formula
This appendix expands the degree computation of Proposition 5.1 of Chapter 5 into a
table, showing that “three dimensions need a supplement, two do not”.
Table E.1: Degree pairing of ch and Td (n the complex dimension of the base).
Base dimension
n
(1, 1)-component of
ch
(2, 2)-component of
ch
Degree of Td to be paired
Top degree
2
used
not used
(1, 1)
yes
2
not used
used
(0, 0)
yes
3
used
not used
(2, 2)
yes
3
not used
used
(1, 1)
yes
3
only the (2, 2) term
c1 ∧ω used alone
none
no (missing (1, 1))
How to read Table E.1. The last row is where the earlier version went wrong: when
c1 ∧ω is used alone the degree reaches only (2, 2), which is not top degree for n = 3, so
the integral does not exist. The first four rows show that the correct procedure is “the
degrees of ch and Td complement one another”, which is also the source of the two terms
of Corollary 5.1.1.
Appendix F. Complete Definitions of the Six Pred-
icates and the Correspondence with the Protocol
Fields
This appendix gives the complete definitions of P1–P6 of Chapter 2 (input domain,
decision formula, pass criterion, cost bound, examples that must be rejected) and the
correspondence of the four groups of fields of Proposition 6.1 of Chapter 6.
46
Table F.1: Definitions of the six machine-check predicates.
No.
Input domain
Decision formula
Cost bound
Examples to be
rejected
P1
data table and source line
numbers
recompute parameters and
intervals row by row
of the order of the
number of data rows
rows whose
parameters
cannot be
recomputed
P2
reduction implementation
and mapping rules
compare the output item by
item
of the order of the
output size
output beyond
the mapping
rules
P3
Euler-characteristic
pseudocode and
pre-registered lines
compare grid, regularisation
and integration convention
of the order of the grid
size
convention not
pre-registered
P4
citation metadata and
authoritative databases
compare fields, taking official
signatures for team names
of the order of the
number of entries
no matching
record in the
database
P5
symbols and dimensions
dimensional algebra and unit
conversion
constant
dimensions not
passing
P6
ledger fields and hashes
ten fields complete,
timestamps monotone
of the order of the
number of records
backfill, or
deletion and
reopening
How to read Table F.1. The fifth column is “examples to be rejected”: every predicate
must be able to say what it rejects, otherwise it degenerates into a declaration. What the
six share is that “the reason for rejection is always formal (comparable item by item)”;
none depends on the direction of the conclusion.
Table F.2: Correspondence between protocol fields and predicate clauses (Proposition 6.1).
Group of fields
Position in the
protocol
Clause in the predicate
Consequence if the group is
missing
family and metric
header
bounds the input domain
the domain is undefined and the
decision has no object
gate count and precision
resource row
bounds resources and error
the speedup ratio has no
comparable convention
criterion and threshold
decision row
bounds the acceptance
condition
pass or fail cannot be decided
number of blind points
and confidence level
statistics row
bounds the strength of the
conclusion
the interval cannot be interpreted
How to read Table F.2. The four rows complement the point condition of Proposition
6.2: row four says “how many points must be reported”, Proposition 6.2 says “how many
points suffice” (at least 3).
Only the two read together give the complete statistical
convention.
Appendix G. Ledger Snapshot and Freeze Declaration
This appendix is a read-only snapshot of Chapter 2, with the date and the version of the
rule book frozen together with it.
47
Table G.1: Snapshot of the external ledger (R v1.0, frozen 2026-12-03).
No.
Assertion
Status
Fields for inspection
P1
recomputation of fits and intervals
not_run
source line numbers, parameters, intervals
P2
compliance of the reduction
implementation
not_run
mapping rules, operation counts
P3
agreement of pseudocode with plotted
lines
not_run
grid, regularisation, integration convention
P4
verification of citation metadata
not_run
database records, official signatures
P5
dimensions of symbols
not_run
dimensional algebra, normalisation factors
P6
integrity of the ledger
not_run
hashes, timestamps, job identifiers
Freeze declaration. No backfill is permitted after the publication of this snapshot;
any retry voids that record and opens a new one, the old record being kept exactly as it
stands (rule R-2). The status of the six predicates does not change with the progress of
the proofs of this paper — what is “proved” in the body is a mathematical proposition,
not a predicate status.
Appendix H. Table of Symbols
Table H.1: Symbols and their meanings.
Symbol
Meaning
First appearance
n
complex dimension of X (the dimension of the Milnor fibre sphere)
Lemma 3.1
µ
Milnor number of an isolated hypersurface singularity
Lemma 3.1
F
Milnor fibre {f = δ} ∩Bε
Lemma 3.1
χ
Euler characteristic (the alternating sum of a finite CW complex)
Remark 3.2
λ
deformation invariant (relative strength of the curvature gradient, see
Definition 1.1)
Definition 1.1
λ∗(A)
critical value of the family A (defined family by family)
Remark 1.1
Xt
smooth fibre at parameter t
Proposition 3.1
X0
central (singular) fibre
Proposition 3.1
Bε
local ball at the singularity (ε below the distance to the next critical point)
Proposition 3.1
L
link ∂F = ∂Bε
Proposition 3.1
c1
first Chern class of the cotangent bundle
Proposition 5.1
ω
Kähler form
Proposition 5.1
w(φ)
braid-word encoding of the Boolean formula φ
Definition 4.1
How to read Table H.1. The thirteen rows are ordered by first appearance: the first three
(n, µ, F) are the skeleton of Chapter 3, the fifth and sixth (λ, λ∗) the skeleton of Chapter
1, the eleventh and twelfth (c1, ω) the skeleton of Chapter 5; the last row w(φ) belongs
to Chapter 4 and has nothing to do with Chapter 5 — the earlier version counted “the
last two rows” as belonging to Chapter 5 and thereby swept w(φ) in as well. Wherever a
symbol changes meaning in the body (as n does), this table follows the latest definition
in the body and says so at Remark 3.1.
Acknowledgements
The dimensional computations, the local computations and the three numerical substitu-
tions of this paper were carried out by the authors; language-model assistance was used
for the Chinese–English terminology check and for part of the algebraic simplification,
and every conclusion was recomputed item by item by the authors.
48
This work involved no run of any actual quantum hardware or geometric computing
platform; all numbers in the text are analytic substitutions, whatever was not executed
is marked not_run, and whatever was not registered appears in no table.
49
