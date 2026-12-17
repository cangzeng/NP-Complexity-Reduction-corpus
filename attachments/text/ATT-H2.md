Complexity Reduction H2: An S-Matrix
Representation of Solution-Space Dimension in
Unitary Rational Conformal Field Theory, and the
Truncation Window
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 17, 2026
Abstract
When a finite discrete problem is encoded in the representation category of a
unitary rational conformal field theory, the dimension of its solution space is written
as P
a d2
a, with da the quantum dimension of the primary a. This paper observes
that the sum need never be evaluated term by term: unitarity locks the zeroth row
of the S matrix to a unit vector, so that
D2 =
X
a
d2
a =
1
|S00|2
holds exactly. From this starting point the paper organises the question of truncat-
ing to a finite set of representations into three layers that are independent of one
another.
The first layer (exact, unconditional): the truncation error T(∆) = D2 −W(∆)
equals the tail mass of the vacuum row divided by |S00|2, that is T(∆) =
(1/|S00|2) P
ha>∆|S0a|2; the window criterion T(∆) ≤εD2 holds if and only if
P
ha>∆|S0a|2 ≤ε, which is an exact test on a finite sum. Existence of a window is
unconditional: taking ∆≥hmax makes the tail an empty sum.
The second layer (explicit, conditional on an exponential-decay hypothesis A1):
T(∆) ≤(CN/|S00|2)e−κ∆, hence the threshold ∆∗(ε) = κ−1 log(CN/ε) gives
T(∆) ≤εD2 for every ∆≥∆∗, with derivative d∆∗/dε = −1/(κε). The threshold
does not contain the central charge c. A construction with equidistant spectrum
is given in which the rate κ cannot be improved, together with the degenerate
statement that survives when A1 is dropped.
The third layer (boundary, with A1 removed): the window still exists, but its size
is controlled only by maxha>∆|S0a|2 and by N, and degenerates to the empty-sum
prescription ∆≥hmax, with no closed form tied to ε. The paper also separates a
counting direction that is routinely conflated: a lower-truncation count (the number
of ha ≤∆) does not bound an upper-truncation count (the number of ha > ∆),
and the tail can be controlled only through the total number N of primaries. The
convention for the Cardy rate is stated as well: exp(2π
p
c∆/6) refers to the one-
sided chiral weight ∆, not to the total scaling dimension.
One hand-checkable comparison: the Ising model (c = 1/2, N = 3, S00 = 1/2,
D2 = 4, hmax = 1/2) gives, at κ = C = 1 and ε = 10−3, the universal threshold
1


log 3000 ≈8.00637, an order of magnitude above the empty-sum threshold 1/2; the
former is universal and loose, the latter exact and spectrum-dependent.
Keywords: unitary rational conformal field theory; modular S matrix; quantum dimen-
sion; truncation error; explicit threshold; Cardy rate
1
Introduction
1.1
A sum that keeps reappearing
In constructions that encode a combinatorial problem into the representation structure
of a conformal field theory, the “dimension of the solution space” is usually written as
D2 =
X
a
d2
a,
where a runs over all primaries and da is the quantum dimension. The object has three
faces at once: it is a count of the solution space (the square root of a sum of squares), the
square of the global dimension of a fusion category, and a measurable quantity, namely
the inverse of the vacuum–vacuum entry of the modular transformation.
The difficulty lies in the notation itself: the sum presupposes that all primaries are
known. In practice one truncates to a weight window ha ≤∆, and then two questions
must be answered. How large is the truncation error? How large must the window be?
1.2
Two defects of the usual answer
The sentence that usually stands in for an answer is this: the density of states grows
like exp(2π
p
c∆/6), so it suffices to take ∆large. The sentence has two defects.
The first defect: a Cardy-type result is an asymptotic density. It gives the exponential
rate as ∆→∞; it is not an upper bound valid at every ∆. Treating an asymptotic formula
as an upper bound is the commonest overreach in this corner of the literature.
The second defect: even if the rate is granted, a prefactor and a remainder are needed.
Without them “large enough” cannot be turned into a threshold that someone can re-
compute.
1.3
The route taken here
The paper separates two things. The exponential rate is quoted from the standard
source (Cardy 1986) and is used only to explain why in practice a modest ∆already
suffices. The tail itself is bounded by Theorem 4.1, whose input is a termwise decay
hypothesis A1; A1 is far weaker than “the Cardy formula holds”. The price of this ar-
rangement is that the explicit layer carries a hypothesis; the benefit is that the hypothesis
can be checked item by item, and that the exact layer is entirely unconditional.
One clean fact makes the arrangement possible: D2 need not be computed by sum-
ming. Unitarity makes the zeroth row of S a unit vector, so D2 = 1/|S00|2. This turns
the solution-space dimension from a quantity to be enumerated into a matrix element,
2


and it turns the truncation error from an estimation problem into a question about tail
mass.
1.4
Five claims
Claim one (identity): D2 = 1/|S00|2, and D2 ≥N with equality if and only if da = 1
for all a.
Claim two (window criterion): T(∆) ≤εD2 if and only if P
ha>∆|S0a|2 ≤ε. This is
an exact test on a finite sum, with no approximation.
Claim three (explicit threshold): under A1, T(∆) ≤(CN/|S00|2)e−κ∆, hence ∆∗(ε) =
κ−1 log(CN/ε) and d∆∗/dε = −1/(κε); the threshold contains no c.
Claim four (optimality): within the family of equidistant spectra with exponentially
decaying tail coefficients, the rate κ appearing in A1 cannot be improved.
Claim five (counting direction): a lower-truncation count does not bound an upper-
truncation count; once A1 is removed, the tail can be controlled only through N and
max |S0a|2.
claim
how to refute it
one
exhibit a unitary matrix with P |S0a|2̸ = 1
two
exhibit ε, ∆where the two sides of the test disagree
three
exhibit a model satisfying A1 where the bound fails
four
exhibit a tail family with rate below κ
five
exhibit two spectra with the same lower count and different tails
Table 1.1: The five claims and their refutation entries.
How to read Table 1.1. the fifth entry is the two-spectrum construction of Section 5.1;
each of the other four points to a single computation, not to a literature comparison.
1.5
Interfaces with existing work
Modular transformations and fusion rules: Cardy [1] supplies the Cardy formula and
the framework of modular invariance; Verlinde [2] relates fusion rules to the S matrix;
Di Francesco et al. [3] and Blumenhagen–Plauschinn [7] are the standard textbooks;
Polchinski [8] and Kiritsis [9] fix the string-theory conventions; Ginsparg [6] collects the
modular invariance of conformal field theory. Anyons and subfactor models appear in
Kitaev [4]. The universal inequality is Hellerman [5].
source
what is borrowed here
what is not
[1]
the Cardy rate and its convention
its numerical prefactor
[2]
the Verlinde formula (definition of da)
details of fusion rules
[3][7][8][9]
textbook conventions and notation
model-specific constants
[4]
the physical origin of “solution-space dimension”
topological quantum
computation
Table 1.2: What each source contributes and what it does not.
How to read Table 1.2. from every source only the layer of definitions and conventions is
borrowed; no numerical value is transported.
1.6
Three objections
Objection one: “the identity is trivial, its proof is two lines”. Answer: granted, it
belongs to the structural layer. Its use is to replace the computation of D2 by the reading
3


of one matrix element, and to make the truncation error a tail mass; that step is the
ground on which every explicit bound below stands.
Objection two: “A1 is a hypothesis, so the explicit threshold is only a conditional
statement”. Answer: granted. A1 is weaker than “the Cardy formula holds”, but it is still
a hypothesis; Section 4.5 shows how κ and C are computed, and Section 4.6 gives the
Ising check by hand.
Objection three: “the threshold ∆∗= κ−1 log(CN/ε) uses an N that is too large, so
the bound has no practical value”. Answer: the bound is tight up to a logarithmic factor
(Section 4.4 exhibits a family attaining the rate); the looseness comes from the way N
is counted, every tail term being charged at the maximal value, not from a failure of the
method.
1.7
Structure
Section 2 gives the setting, the definition of da and the dimension identity. Section 3
gives the truncation window, the criterion, monotonicity and the lower/upper counting
divide. Section 4 gives A1, the tail bound, the threshold, its derivative, the optimality
statement and the Ising numbers. Section 5 gives the convention for the Cardy rate and
the argument that an asymptotic formula is not an upper bound. Section 6 treats families
in which S00 varies with n. Section 7 discusses limitations, Section 8 concludes.
The language used below and the provenance of a few facts are fixed here, with
numbering matching the bibliography. Cardy’s operator-content paper [1] is the physical
background of the dimension identity in Section 2; Verlinde’s fusion-rule paper [2] supplies
the algebraic context of the S matrix in Section 2; the textbook of Di Francesco et al.
[3] is the standard source for the notation of Section 2 and the Cardy rate of Section
5; Kitaev’s anyon paper [4] is the background for the quantum dimension in Section 2;
Hellerman’s universal inequality [5] is the comparison for da ≥1 and D2 ≥N in Section
2; Ginsparg’s lectures [6] give the context of the truncation window in Section 3; the
textbook of Blumenhagen and Plauschinn [7] fixes the conventions of the definitions in
Section 2; Polchinski’s textbook [8] is the background for the family case of Section 6;
Kiritsis [9] supplies the terminology of the boundary layer in Section 5; the conformal-
symmetry paper of Belavin et al. [10] is the origin of the primary fields of Section 2;
the ADE classification of Cappelli et al. [11] is the comparison for invertible theories in
Section 6; the unitarity paper of Friedan et al. [12] is the background for the equality case
of Proposition 2.2; the paper of Moore and Seiberg [13] supplies the technical context of
the spectral comparison in Section 5. These thirteen places serve as background only; no
assertion of this paper depends on the proof details of any of them.
2
Setting and the dimension identity
2.1
Setting
Take a unitary rational conformal field theory: primaries are labelled a = 0, 1, . . . , N−
1 with 0 the vacuum; conformal weights ha ≥0; central charge c > 0. The modular
transformation is given by the S matrix,
χa(−1/τ) =
X
b
Sab χb(τ),
4


with S an N × N unitary symmetric matrix: S† = S−1 and ST = S.
2.2
Quantum dimension
Definition 2.1 Quantum dimension. da := S0a/S00.
The definition is not a convention but a direct consequence of the Verlinde formula:
N c
ab = P
x SaxSbxS∗
cx/S0x gives the displayed expression for da on setting b = 0 (or c = 0);
see [2].
The dimension is therefore a special case of the fusion rules, not a separate
quantity.
2.3
Theorem: the dimension identity
Theorem 2.1 Dimension identity, structural layer.
For any unitary S matrix,
D2 := P
a d2
a = 1/|S00|2.
What the label preserves. the branch that holds under the hypotheses of Section 2.3,
namely the identity for a matrix whose zeroth row is a unit vector. How it is misread.
as an unconditional statement about any matrix carrying the name S, for instance a
numerically truncated one.
Proof. By Definition 2.1, P
a d2
a = (1/|S00|2) P
a |S0a|2. Unitarity makes the zeroth row a
unit vector, so P
a |S0a|2 = 1. Substitution gives the identity.
□
2.4
The lower bound and the equality case
Proposition 2.2 Lower bound and equality, structural layer. In a unitary theory
da ≥1 for every a, hence D2 ≥N. Equality holds if and only if da = 1 for all a, that is
in the invertible (simple-current) case.
What the label preserves. the two-way equivalence stated in the heading: both directions
hold on the given class, and dropping either leaves a one-sided implication. How it is
misread. as using one direction alone as a sufficient condition.
Proof. In a unitary fusion category the quantum dimension da is the Perron–Frobenius
eigenvalue of the fusion matrix Na ([3], Chapter 8), and Na is a non-negative integer
matrix whose eigenvalues are at least 1 (some row sum is at least 1). Hence da ≥1 and
P d2
a ≥N. Equality holds exactly when each term d2
a = 1, that is when every object is
invertible.
□
2.5
The dimension is not determined by the number of primaries
Two theories with the same N may have different D2, because the dimension is read
off S00 and not off the length of the sum.
2.6
The Ising model term by term
For Ising, c = 1/2, the primaries are 1, σ, ϵ with weights h = (0, 1/16, 1/2), and
S = 1
2


1
1
√
2
1
1
−
√
2
√
2
−
√
2
0

.
5


a
ha
S0a
da = S0a/S00
d2
a
0 (1)
0
1/2
1
1
σ
1/16
1/
√
2
√
2
2
ϵ
1/2
1/2
1
1
total
—
—
—
4
Table 2.1: The Ising model: vacuum row, quantum dimensions and their squares.
How to read Table 2.1. the total 1 + 2 + 1 = 4 agrees with 1/|S00|2 = 1/(1/4), and with
the familiar statement that σ has quantum dimension
√
2.
2.7
A dictionary between two readings
The identity can be read from the categorical side, where da is a quantum dimension,
or from the matrix side, where S0a is a modular overlap. The two readings correspond
term by term: the categorical sum is the matrix row norm, which is why the sum need
not be enumerated.
matrix language
categorical language
S0a
da up to the normalisation S00
sum of |S0a|2
row norm, equal to 1
D2 = 1/|S00|2
global dimension squared
inverse vacuum amplitude
solution-space dimension
Table 2.2: The dictionary between the two readings of one identity.
How to read Table 2.2. each row is the same number in two languages; the second row is
the reason the sum can be avoided.
2.8
Residual form when unitarity fails
Theorem 2.1 uses a single consequence of unitarity, that the zeroth row has norm one.
If numerical error or truncation destroys that, the identity acquires a residual.
Proposition 2.4 Non-unitary residual, structural layer. Let ρ := P
a |S0a|2. Then
P
a d2
a = ρ/|S00|2 = ρ D2id, where D2id := 1/|S00|2 is the right-hand side of the identity.
The relative deviation is therefore |ρ −1|.
What the label preserves. the branch that holds under the hypotheses of Section 2.8,
namely a row whose norm is ρ rather than one. How it is misread. as an unconditional
statement, or as evidence that the identity itself has failed.
3
The truncation window: exact layer
3.1
Window and error
Definition 3.1 Window and truncation error. For ∆≥0,
W(∆) =
X
ha≤∆
d2
a,
T(∆) = D2 −W(∆).
6


3.2
The error is a tail mass
Theorem 3.1 Tail form of the error, structural layer. For every ∆≥0,
T(∆) =
1
|S00|2
X
ha>∆
|S0a|2.
Proof.
By the identity, D2
=
P
a d2
a
=
(1/|S00|2) P
a |S0a|2, while W(∆)
=
(1/|S00|2) P
ha≤∆|S0a|2. Subtraction gives the stated form.
□
What the label preserves. the branch that holds under the hypotheses of Section 3.2,
namely the subtraction of two partial sums of one absolutely convergent series. How it is
misread. as an estimate; it is an identity, so no inequality enters.
3.3
The window criterion
Theorem 3.2 Window criterion, structural layer. For any ε ∈(0, 1),
T(∆) ≤ε D2
⇐⇒
X
ha>∆
|S0a|2 ≤ε.
Proof.
Substituting Theorem 3.1 into T(∆) ≤εD2 gives (1/|S00|2) P
ha>∆|S0a|2 ≤
ε/|S00|2; multiplying both sides by |S00|2 gives the claim.
□
What the label preserves. the two-way equivalence: both implications hold, and either
one alone is weaker than the criterion. How it is misread. as a one-sided upper bound,
which is all that a numerical check usually verifies.
The point of the criterion is that its left-hand side is a sum of at most N non-negative
reals. It can be evaluated term by term, with no asymptotic expansion. The question
“how large must the truncation be” is thereby answered in the exact layer; what remains
is the question “what input is needed to produce a closed-form ∆”.
3.4
Monotonicity and existence
Proposition 3.3 Existence, structural layer.
The sum P
ha>∆|S0a|2 is non-
increasing in ∆, and equals 0 once ∆≥hmax := maxa ha.
Hence for every ε > 0
there is a ∆(any ∆≥hmax) for which the criterion holds.
What the label preserves. the existence of the object under the stated hypotheses; existence
by itself carries neither constructibility nor uniqueness. How it is misread. as an explicit
construction, a computable value, or a unique answer.
Proof. As ∆increases the index set of the sum shrinks, so the sum is non-increasing; for
∆≥hmax the index set is empty and the empty sum is 0 < ε.
□
3.5
A lower bound on the dimension inside the window
Theorem 3.4 Lower bound inside the window, structural layer. If T(∆) ≤εD2
then W(∆) ≥(1 −ε)D2 ≥(1 −ε)N.
Proof. W = D2 −T ≥D2 −εD2 = (1 −ε)D2, and D2 ≥N by Proposition 2.2.
□
What the label preserves. the branch that holds under the hypotheses of Section 3.5,
where both the criterion and the lower bound D2 ≥N are available. How it is misread.
as a statement about the number of primaries inside the window rather than about their
squared dimensions.
7


3.6
A
lower-truncation
count
does
not
bound
an
upper-
truncation count
Proposition 3.5 The counting divide, structural layer.
Suppose only that the
number of primaries with ha ≤∆is at most M. This yields no bound on the number
with ha > ∆depending on M and ∆alone. Precisely: there are two spectra {ha} and
{h′
a} with the same lower count at ∆and upper counts differing by an arbitrary amount.
What the label preserves. a negative conclusion: under the stated hypotheses the required
map does not exist; it is not a statement about the existence of an object. How it is
misread. as a claim that the proposition is false, or that the objects in question do not
exist.
Proof (construction). Take a spectrum S1 with N = N1 and all weights ≤∆(upper
count 0). Take a spectrum S2 with N2 = N1 + K whose first N1 weights are ≤∆(so
the lower count is again N1) and which carries K further primaries of weight > ∆. The
lower counts agree, the upper counts are 0 and K.
□
The use of this divide is to keep the Cardy count out of tail estimates. A Cardy-type
count bounds the number of representations with h ≤∆from above by something of
the shape exp(2π
p
c∆/6); it is a lower-truncation count. Using it to estimate a tail is
precisely the step excluded by Proposition 3.5.
3.7
The only universal bound on the tail
Theorem 3.6 Tail bound without hypotheses, structural layer. For any ∆,
X
ha>∆
|S0a|2 ≤N max
a: ha>∆|S0a|2 ≤N max
a
|S0a|2 ≤N.
Proof. The tail is a sum of at most N terms, each no larger than the maximum over the
tail; and |S0a|2 ≤P
b |S0b|2 = 1.
□
What the label preserves. the branch that holds under the hypotheses of Section 3.7,
namely unitarity and nothing else. How it is misread. as a bound that improves with ∆;
it does not decay at all.
3.8
A second hypothesis-free bound: Markov type
Theorem 3.8 Markov-type tail bound, structural layer.
Let µ := P
a ha|S0a|2.
For every ∆> 0,
X
ha>∆
|S0a|2 ≤µ
∆,
hence
T(∆) ≤D2 µ
∆,
and in particular ∆≥µ/ε implies T(∆) ≤εD2.
What the label preserves. the branch that holds under the hypotheses of Section 3.8,
namely non-negative weights and normalisation. How it is misread. as a bound that
decays faster than 1/∆, or as one that uses the shape of the spectrum.
Proof. Theorem 3.6 charges every tail term at the maximum and uses nothing about the
numerical values of the weights. Regard pa := |S0a|2 as a probability distribution, which
unitarity makes legitimate since P
a pa = 1; then the tail sum is a tail probability of the
8


random variable h. Let µ := P
a hapa be its mean. For ∆> 0 Markov’s inequality gives
P
ha>∆|S0a|2 ≤µ/∆, and multiplication by 1/|S00|2 gives T(∆) ≤D2µ/∆.
□
bound
hypothesis
decay
contains N
Theorem 3.6
none
none (N caps it)
yes
Theorem 3.8 (Markov)
none
1/∆
no
Theorem 4.1
A1
e−κ∆
yes
Table 3.1: Three tail bounds and what separates them.
How to read Table 3.1. the three bounds differ only in whether a hypothesis is needed
and in how fast they decay; without hypotheses the cleanest is 1/∆, and only A1 buys
the exponential.
The Ising reading: µ = 0 · (1/4) + (1/16)(1/2) + (1/2)(1/4) = 1/32 + 1/8 = 5/32 =
0.15625, so at ε = 10−3 the Markov threshold is µ/ε = 156.25. That is two orders of
magnitude above the value 8.00637 of Section 4.6, but it needs no hypothesis at all,
whereas 8.00637 does.
3.9
Worked reading on the five-weight spectrum
The five-weight spectrum of Section 3.9 deserves to be read once in full, because it is
the smallest object on which all three layers can be seen at the same time.
The weights are h
=
(0, 0.1, 0.2, 0.3, 0.4) and the squared vacuum row is
(0.40, 0.30, 0.15, 0.10, 0.05), summing to one; with |S00|2 = 1/4 the identity gives D2 = 4,
so the truncation error is four times the tail sum. It runs T(∆) = 2.40, 1.20, 0.60, 0.20, 0.00
at ∆= 0, 0.1, 0.2, 0.3, 0.4: at ∆= 0 the whole tail is charged, at ∆= 0.4 the tail is empty.
Two facts are read off at once. First, the fall is not exponential in ∆term by term but is
a sum of five exponentials, one for each light primary; the shape on any window between
0.1 and 0.4 is therefore a step function with five steps, and its envelope on the scale of
∆is what A1 can bound. Second, the last step is a jump to zero at hmax = 0.4, not a
decay: the tail ends because there is no weight above the largest, which is the reason the
threshold of 4.5 degenerates to ∆≥hmax when A1 is unavailable.
Now take ε = 0.2. The criterion requires T(∆) ≤0.2 D2; walking up the column,
∆= 0.1 still charges 1.20 and fails, ∆= 0.2 charges 0.60 and passes. The smallest
admissible threshold is therefore 0.2. Take ε = 0.1: ∆= 0.2 fails at 0.60 and ∆= 0.3
passes at 0.20, so the threshold moves to 0.3. The movement is not proportional to the
tolerance: halving ε moved the threshold by 0.1, which is one spectral spacing, because
the spectrum is discrete and the error can only fall in jumps. This is the practical face
of the statement that ∆∗is an upper bound and not an identity: the exact threshold is
a step function of ε, and any closed form can only touch its upper corners.
The three bounds are then compared on the same numbers.
The hypothesis-free
bound charges the tail at N times its maximum: at ∆= 0.2 the tail has two terms
with maximum 0.10, so the bound reads 5 × 0.10 = 0.50 against a true tail sum of 0.15,
loose by a factor 3.3. The Markov bound reads µ/∆with the first moment µ = 0.11
recorded in the readings; at ∆= 0.2 it gives 0.55 against 0.15, and at ∆= 0.1 it gives
1.10 against 0.30, loose by the same factor 3.7. The explicit bound at C = κ = 1 reads
5e−0.2 = 4.09 at ∆= 0.2 and 5e−0.1 = 4.52 at ∆= 0.1, loose by factors 27 and 15:
on a five-point spectrum with a slow rate the exponential has not yet taken over. The
ordering of looseness across the three bounds is the reading of Section 4.11: the more is
9


assumed, the smaller the constant, but even the sharpest of the three is far from tight on
a five-point spectrum.
What the example shows, finally, is that the exact layer is cheap: five numbers, five
steps, four subtractions. Nothing in the exact layer needs the central charge, the Cardy
rate or the asymptotic form of the density of states. Those enter only when a closed form
is asked for, and that is exactly the boundary between Section 3 and Section 4.
3.10
The window as a function of the tolerance
It is worth writing the window as a function rather than as a number, because its
shape is what the three layers agree and disagree about.
In the exact layer the window is a step function of the tolerance. Let the tail terms
be ordered as h(1) > h(2) > · · · > h(N) with ϖi = |S0ai|2, and let Pm = P
i≤m ϖi be the
partial sums. The criterion holds at ∆= h(m) exactly when Pm ≤ε, so the smallest
admissible window is h(m(ε)) with m(ε) the smallest index for which the partial sum falls
below ε. The step function has at most N steps, and its jumps are at the weights: the
window does not move between weights, because between two weights the tail does not
change.
In the explicit layer the window is a continuous, decreasing function of the tolerance:
∆∗(ε) = κ−1 log(CN/ε), with derivative −1/(κε). Two features of the continuous version
are worth naming. First, it is convex in ε: the derivative grows in magnitude as ε falls, so
the marginal cost of a further decimal place in the tolerance rises. Second, it is unbounded
as ε →0, whereas the exact window is bounded above by hmax; the discrepancy is not
an error but the honest statement that the explicit bound stops being informative once
it passes hmax.
The comparison between the two functions gives a usable rule. Compute the contin-
uous window; if it is already ≥hmax, the explicit layer has nothing to say on that theory
and the exact layer should be used with the partial sums. If it is well below hmax, the
explicit window is a good budget and the exact window, being a step function below it,
is better still. The rule costs O(N) to apply, since the continuous window needs the pair
(C, κ) and the sum N only.
3.11
Two readings of the tolerance
The tolerance ε enters the paper twice, once as a relative error and once as an absolute
one, and the two readings should be kept apart because only one of them is dimensionless.
In the first reading ε is relative: the window is admissible when the tail is at most an
ε fraction of the full dimension, T(∆) ≤εD2, which is the criterion of Theorem 3.2 after
division by D2. This is the reading used throughout, and it has the pleasant property
that the criterion is equivalent to a condition on the vacuum row alone, P
ha>∆|S0a|2 ≤ε,
with no S00 in sight. The cancellation is the reason the threshold of Corollary 4.2 contains
no reference to the dimension.
In the second reading ε is absolute: the window is admissible when the discarded sum
is at most ε in the units in which |S0a|2 is measured, that is P
ha>∆|S0a|2 ≤ε without
the division. Since the row sums to one, the two readings differ by the factor D2, and
a paper that mixes them reports a threshold off by log D2/κ. The error is not large in
practice, of order one unit of weight for the theories checked here, but it is systematic and
it always errs on the unsafe side: an absolute tolerance read as relative gives a window
that is too small.
10


The distinction also explains a small asymmetry in the tables. The exact thresholds
in Table 3.3 are computed from the relative criterion with ε = 0.2 and ε = 0.1, while
the explicit thresholds of Section 4.11 quote ε = 10−3 and ε = 10−6; the two sets are not
comparable term by term, and the paper never compares them as if they were. What is
comparable is the shape: both are step-like or logarithmic in ε, and both are cut off at
hmax when the tolerance is loose enough.
the window and the tail
h
|S0a|2
∆
window W(∆)
tail T(∆)
D2 = W(∆) + T(∆): a de-
composition, not an estimate
three upper bounds, one tail
∆
bound
N (Thm 3.6)
µ/∆(3.8)
CNe−κ∆(4.1)
left: the weights as bars, the window shaded and the tail left outside, so that the iden-
tity reads as a decomposition. right: one and the same tail bounded three ways,
by the number of terms, by the first moment, and by an exponential hypothesis.
Figure 3.1: The truncation window. Left: the vacuum-row weights along the weight axis, the
window W(∆) shaded and the tail left outside. Right: the three upper bounds on one and the
same tail.
3.12
Term-by-term readings on a five-weight spectrum
Take five primaries with weights and vacuum-row squared moduli as follows (a nu-
merical example only; no claim is made that it comes from a specific rational theory, and
the zeroth row need only be a unit vector).
a
ha
pa =
|S0a|2
0
0
0.40
1
0.1
0.30
2
0.2
0.15
3
0.3
0.10
4
0.4
0.05
Table 3.2: A five-weight spectrum with unit vacuum row.
How to read Table 3.2. P pa = 1.00, so the row is a unit vector. Take |S00|2 = 0.25, that
is D2 = 4; then T(∆) = 4 × (tail sum).
∆
tail sum P
ha>∆pa
T(∆) = 4× tail sum
0.0
0.60
2.40
0.1
0.30
1.20
0.2
0.15
0.60
0.3
0.05
0.20
0.4
0 (empty sum)
0
Table 3.3: The truncation error on the five-weight spectrum.
11


How to read Table 3.3. T falls in steps, one step per weight removed.
Read with the criterion of Theorem 3.2: at ε = 0.2 one needs a tail sum ≤0.2, so
the smallest admissible ∆is 0.2 (tail 0.15); at ε = 0.1 one needs ≤0.1, so the smallest
admissible ∆is 0.3 (tail 0.05). Against the Markov bound of Section 3.8: µ = P hapa =
0.1 · 0.30 + 0.2 · 0.15 + 0.3 · 0.10 + 0.4 · 0.05 = 0.03 + 0.03 + 0.03 + 0.02 = 0.11, and at
ε = 0.2 Markov gives ∆≥0.11/0.2 = 0.55, which is 2.75 times the exact threshold 0.2.
4
The explicit threshold: conditional layer
The three results of Section 3 assume nothing: the criterion is a finite sum, and
existence is supplied by the empty sum. Turning “a window exists” into “a window of
this size exists” needs one input. This section states that input, and then draws out
everything it implies: the tail bound, the threshold, its derivative, its optimality, and the
degenerate statement that survives its removal.
4.1
The input A1
Input A1 Exponential decay of the vacuum row. There are constants C ≥1 and
κ > 0 such that for every a̸ = 0,
|S0a|2 ≤C exp(−κha).
A1 says that the higher the weight of a primary, the smaller its modular overlap with
the vacuum. It is an upper bound and not an equality, and for that reason it is much
weaker than “the Cardy formula holds”: the Cardy formula asserts that a density grows
exponentially, an asymptotic equality, whereas A1 asserts termwise decay, an inequality.
The two point in opposite directions and have different strength.
4.2
The tail bound
Theorem 4.1 Explicit bound on the tail mass, conditional layer. Under A1, for
every ∆≥0,
T(∆) ≤
CN
|S00|2 exp(−κ∆).
What the label preserves. the branch that holds under the hypothesis written in the
heading, A1, which is itself not proved here. How it is misread. as an unconditional
statement, or as a statement about a model in which A1 fails.
Proof. By Theorem 3.1, T(∆) = (1/|S00|2) P
ha>∆|S0a|2. For each summand A1 gives
|S0a|2 ≤Ce−κha ≤Ce−κ∆, since ha > ∆. There are at most N summands, so the tail
sum is at most CNe−κ∆. Division by |S00|2 gives the claim.
□
4.3
The threshold and its corollaries
Corollary 4.2 Explicit threshold, conditional layer. Set ∆∗(ε) := κ−1 log(CN/ε).
Then for every ∆≥∆∗(ε), T(∆) ≤εD2.
12


What the label preserves. the branch that holds under the hypothesis written in the
heading; the hypothesis is not proved here. How it is misread. as a bound that holds in
a model where A1 is merely hoped for.
Proof. By Theorem 4.1 a sufficient condition for T(∆) ≤εD2 is (CN/|S00|2)e−κ∆≤
ε/|S00|2, that is e−κ∆≤ε/(CN), which after taking logarithms is ∆≥κ−1 log(CN/ε). □
Corollary 4.3 Elasticity in the tolerance, conditional layer. ∆∗(ε) is differentiable
in ε and
d∆∗(ε)
dε
= −1
κε.
What the label preserves. the branch that holds under the hypothesis written in the
heading; the derivative is the derivative of a bound, not of a true threshold. How it is
misread. as a statement about the exact threshold of a model, which the corollary does
not identify.
4.4
The threshold contains no central charge
The expression ∆∗(ε) = κ−1 log(CN/ε) contains no c. Once the tail decays term by
term, the size of the window is fixed by the rate κ, the number of primaries N and the
tolerance ε, and by nothing about how fast the density of states grows.
The role of the Cardy rate is different: it explains why in practice a modest ∆already
fills the window. Conflating the Cardy rate with a threshold is precisely the entry point
through which an asymptotic formula is smuggled in as an upper bound; Section 5.4
returns to this.
4.5
The rate cannot be improved
Theorem 4.4 Optimality of the rate, construction layer. There is a family of tail
profiles, satisfying A1 with C = 1, whose exact threshold is
∆∗
exact(ε) = κ−1 log
c
ε (eκδ −1),
where δ > 0 is the spectral spacing and c > 0 the tail coefficient. The dependence on
ε in this expression is κ−1 log(1/ε), the same as in Corollary 4.2. Consequently, on the
strength of A1 alone the rate κ in the threshold cannot be improved to any κ′ < κ.
What the label preserves. a negative conclusion: within the stated class the improved
bound does not exist; the statement is not that some object fails to exist. How it is
misread. as a claim that the profile fails to satisfy A1, or that no rational theory realises
it.
Construction. Take an equidistant spectrum ha = aδ for a = 0, 1, 2, . . . and set |S0a|2 =
ce−κaδ for a ≥1, with |S00|2 = 1 −c/(eκδ −1) chosen so that the zeroth row is a unit
vector (this requires c < eκδ −1). Then A1 holds with C = 1. For ∆= mδ,
X
ha>∆
|S0a|2 = c e−κ(m+1)δ
1 −e−κδ
=
c e−κδ
1 −e−κδ e−κ∆,
so T(∆) = Ke−κ∆with K := ce−κδ/((1 −e−κδ)|S00|2). The criterion T ≤εD2 becomes
e−κ∆≤ε(eκδ −1)/c, whose solution is the displayed threshold.
□
13


The scope of Theorem 4.4 must be stated. It says that, granted A1 and nothing else,
the rate κ cannot be improved. It does not say that the profile is the S matrix of a
specific rational conformal field theory; that is not asserted here. Its use is to exclude the
possibility that A1 alone could turn a logarithmic threshold into a better shape.
4.6
The Ising check
For Ising, c = 1/2, N = 3, S00 = 1/2 and h = (0, 1/16, 1/2). Take κ = C = 1 and
ε = 10−3.
It must be asked whether A1 holds for Ising with κ = C = 1. The vacuum row is
(1/2, 1/2, 1/
√
2) with weights (0, 1/16, 1/2). For a = σ: |§0σ|2 = 1/2 ≤e−1/16 ≈0.93941,
true; for a = ϵ: |§0ϵ|2 = 1/4 ≤e−1/2 ≈0.60653, true. So (C, κ) = (1, 1) is an admissible
pair for Ising, though not the best one.
a
ha
|S0a|2
Ce−κha,
C = κ = 1
holds?
σ
1/16
1/2
0.93941
yes
ϵ
1/2
1/4
0.60653
yes
Table 4.1: A1 verified term by term on Ising.
How to read Table 4.1. A1 is checkable term by term on Ising, and the pair (1, 1) is not
the best available.
With C = 1, A1 requires κ ≤−ln(|S0a|2)/ha for both terms: the σ term gives
κ ≤16 ln 2 ≈11.09035, the ϵ term gives κ ≤ln 4/(1/2) = 2 ln 4 = ln 16 ≈2.77259.
Taking the smaller, the best rate at C = 1 is κ = ln 16 ≈2.77259.
Recomputing the threshold with κ = ln 16 and C = 1 gives ∆∗= (1/ ln 16) ln 3000 ≈
8.00637/2.77259 ≈2.8878. This is within a factor 5.8 of hmax = 1/2, where the earlier
value was within a factor 16; the universal bound is still loose, but of the same order.
4.7
Degeneration after A1 is removed
Theorem 4.5 Degenerate bound without A1, structural layer.
Without A1,
Theorem 3.6 gives T(∆) ≤(N/|S00|2) maxha>∆|S0a|2.
The criterion T(∆) ≤εD2 is
therefore guaranteed by the sufficient condition maxha>∆|S0a|2 ≤ε/N. Since nothing is
known about the decay of that maximum, the only ε-independent guarantee is ∆≥hmax,
where the tail is empty and T = 0.
What the label preserves. the two-way equivalence stated in the heading, where both
directions hold on the given class. How it is misread. as a sufficient condition used alone,
which is what the sufficient condition in the body actually is.
4.8
What would falsify the explicit layer
The explicit layer is a conditional statement, so its falsification has two distinct shapes,
and they should not be confused.
The first shape attacks the hypothesis: exhibit a unitary rational theory in which no
pair (C, κ) with κ > 0 satisfies A1 term by term. Such a theory would need a vacuum
row that does not decay at high weight, that is a row whose entries stay bounded below,
and Proposition 6.3 shows that abelian families with bounded weights are of this kind.
A falsification of this shape does not refute Theorem 4.1; it removes its applicability in
that family and leaves the hypothesis-free layer in charge.
14


The second shape attacks the conclusion: keep A1 and exhibit a theory in which
the bound of Theorem 4.1 fails. This cannot happen, since the proof is a three-step
enlargement of a finite sum (Appendix B.2), and the only way to break it would be to
break one of the three enlargements. A claimed counterexample of this shape would
therefore have to contain an arithmetic error or a hidden change of convention, and the
convention is the natural place to look: a tail computed in the total-dimension convention
against a bound derived in the one-sided convention differs by a factor of two in ∆and
would look like a violation.
There is a third, subtler, shape worth naming: a theory in which A1 holds but with
a rate so small that the threshold exceeds hmax, so that the bound is true and empty.
The theorem is not refuted, but nothing is gained by it. The remedy is not to weaken
the theorem but to report the pair (C, κ) and the resulting threshold, so that a reader
can see whether the explicit layer is doing any work in that example. On Ising it does:
the threshold at ε = 10−3 is 2.8878 against hmax = 1/2, so the bound is five times larger
than the trivial one and still finite.
4.9
Two numerical readings of the derivative
The derivative −1/(κε) deserves two concrete readings, since it is the only place where
the tolerance enters the closed form at all.
The first reading is budgetary. At ε = 10−3 and κ = ln 16, one further decimal place of
tolerance costs 1/(κε) of window at the current point, that is 1/(2.77259×10−3) = 360.7 in
units of ∆; at ε = 10−6 the same decimal place costs 360, 700 times 10−3... more precisely,
the cost of a decade at tolerance ε is κ−1 log 10 = 0.8305 per decade, independent of ε.
The two statements look contradictory and are not: the derivative grows as ε falls, while
the cost of a whole decade is constant. The derivative is a local statement; the decade
is an integral of it, and the integral of 1/(κε) over a decade is κ−1 log 10 whatever the
starting point.
The second reading is about the rate. Halving ε adds κ−1 log 2 to the window, so
the increment is inversely proportional to κ: a theory with a fast-decaying vacuum row
gains little window from a tighter tolerance, while a theory with a slow rate pays for it.
On Ising, ln 2/ ln 16 = 0.25 exactly, so halving the tolerance costs a quarter of a unit of
weight, which is half of hmax; on the five-weight spectrum with κ = 1 it costs 0.6931, which
is more than one spectral spacing and therefore cannot be bought without admitting at
least one further primary into the tail. The difference between the two theories is entirely
in κ, and that is the point of Section 4.4.
4.10
The two errors that are called the same thing
Two distinct quantities are called “the error of the truncation” in the literature, and
the paper uses only one of them, so the difference should be stated once.
The first is the discarded dimension: T(∆) = D2 −W(∆), an absolute quantity in the
units of D2. Its relative version is T(∆)/D2, which is the tail probability of the vacuum
row. Bounds on T are bounds on a number, and their looseness is measured in absolute
terms.
The second is the relative error of an approximate dimension, ˆD2(∆) = D2 −T(∆)
read as an estimate of D2. Here the error is T/D2 as well, but the question asked is
different: not “how much is discarded” but “how wrong is the estimate”. On the window
criterion the two coincide, which is why the paper can pass from one to the other without
15


comment; off the criterion, in statements such as Theorem 4.5, they do not, because an
empty tail gives both zero while a large window gives a small error of one kind and a
large error of the other.
A third quantity is sometimes called an error and is not one: the difference between
the exact threshold and the closed-form threshold. That is a discrepancy between two
upper bounds, not an error of an approximation, and it can be large without anything
being wrong. The readings table records it as a ratio, not as an error, for that reason.
threshold against tolerance
log(1/ε)
∆∗
κ = 1
κ = ln 16
hmax
Ising, ε = 10−3
what the threshold contains
in: κ, C, N, ε
out: c, the Cardy rate, |S00|2
the threshold is affine in log(1/ε)
with slope 1/κ, and blind to
the growth of the density
left: the closed-form threshold as a function of the tolerance at two rates, with the empty-sum value hmax
for comparison. right: the four inputs of the closed form, and the three quantities that do not enter it.
Figure 4.1: The explicit threshold. Left: ∆∗against log(1/ε) at two rates, with the empty-sum
threshold for comparison. Right: what the closed form contains and what it does not.
4.11
Summary: the hypotheses of this section
item
hypothesis
content
Theorem 4.1
A1
T(∆) ≤(CN/|S00|2)e−κ∆
Corollary 4.2
A1
∆≥κ−1 log(CN/ε) ⇒T ≤εD2
Corollary 4.3
A1
d∆∗/dε = −1/(κε)
Theorem 4.4
A1 only
the rate κ cannot be improved, within the profile family
Theorem 4.5
none
∆≥hmax
Table 4.2: The five results of Section 4 and their hypotheses.
How to read Table 4.2. four of the five are conditional on A1 and one is unconditional;
the “A1 only” of the fourth row stresses that it states a limit of A1 by itself.
4.12
Stability of the vacuum entry
Every threshold above presupposes exact values for S. If S is known only numerically,
for instance from a numerical diagonalisation, a stability bound is needed.
Proposition 4.6 Perturbation bound for the vacuum entry, structural layer.
Let a := |S00| > 0, let δ ∈(0, a) and suppose |S′
00 −S00| ≤δ. Then
|D2′ −D2| ≤
2δ
(a −δ)3.
16


Proof. The derivative of f(x) = 1/x2 is −2/x3, whose absolute value on [a−δ, a+δ] is at
most 2/(a −δ)3. By the mean value theorem |f(a′) −f(a)| ≤2δ/(a −δ)3 with a′ = |S′
00|.
□
What the label preserves. the branch that holds under the hypotheses of Section 4.9,
namely a perturbed vacuum entry within δ of the exact one. How it is misread. as a
bound that also covers perturbations of the rest of the row, which it does not.
The use of the bound is practical: when D2 is checked numerically, knowing the error
δ of S00 gives the error bar on D2 without recomputing all the da.
4.13
The division of labour between threshold and term count
Expanding Theorem 4.1 into a product of three factors,
T(∆) ≤
C
|S00|2 · N · e−κ∆,
shows what each factor does.
4.14
A table of the threshold against the tolerance
Take the Ising parameters N = 3, C = 1, κ = 1, the first admissible pair of Section
4.6, so that ∆∗(ε) = log(3/ε).
ε
∆∗at
κ = 1
∆∗at
κ = ln 16
10−2
5.70378
2.0573
10−3
8.00637
2.8878
10−4
10.30895
3.7183
10−6
14.91412
5.3791
10−8
19.51929
7.0396
10−10
24.12446
8.7007
10−12
28.72963
10.3620
Table 4.3: The threshold at seven tolerances and two rates.
How to read Table 4.3. every decrease of ε by one order of magnitude raises ∆∗by exactly
ln 10 ≈2.302585: that slope is the derivative of Corollary 4.3 converted through 1/ε.
4.15
A checklist for the legitimacy of the input
Theorem 4.1 and Corollary 4.2 presuppose A1 with admissible constants. The follow-
ing inputs must be rejected.
5
The boundary layer:
counting direction and the
Cardy convention
Every conclusion of Section 4 rests on the single input A1. What remains when A1 is
removed is the boundary layer: the window is still there, and its size degenerates. This
section makes two boundaries of that layer explicit, one about the counting direction (a
lower count cannot bound an upper count) and one about the convention (two exponential
forms of the Cardy rate).
17


5.1
Separating the lower count from the upper count
Proposition 5.1 Two spectra compared, structural layer.
There are two lists of
conformal weights, each with N primaries and 0 the vacuum, for which the number of
ha ≤∆agrees while the number of ha > ∆differs.
What the label preserves. the existence of the pair under the stated hypotheses; existence
carries neither constructibility nor uniqueness. How it is misread. as a statement that the
two spectra are unique, or that the pair is hard to find; the construction is two lines.
Construction. Take any N1 and ∆. The spectrum S1: weights (0, 1/N1, . . . , 1), normalised
so that hmax = ∆and every weight is ≤∆. The spectrum S2: the first N1 weights as in
S1, plus K further primaries of weight > ∆, so that N2 = N1 + K. The two have the
same lower count N1 at ∆and upper counts 0 and K.
□
spectrum
primaries
count of
h ≤∆
count of h > ∆
S1
N1
N1
0
S2
N1 + K
N1
K
Table 5.1: The same lower count, two upper counts.
How to read Table 5.1. an identical lower count N1 goes with completely different upper
counts, 0 and K: the lower count exerts no constraint on the upper count.
The use of the proposition is to keep the Cardy count out of tail estimates. The
Cardy result bounds the count of h ≤∆asymptotically, by something of the form
exp(2π
p
c∆/6); that is a lower count. Using it to estimate a tail (an upper count) is
precisely the step excluded by Proposition 5.1.
5.2
The tail mass and the number of primaries
Theorem 3.6 gives the hypothesis-free tail bound P
ha>∆|S0a|2 ≤N maxha>∆|S0a|2,
and the bound has two extreme readings. If every heavy term is small, that is if the
maximum over the tail is itself exponentially small, the bound decays with ∆and the tail
is controlled by the maximum alone, which is the regime in which A1 lives. If the heavy
terms are not small, the bound is capped by N: the tail cannot exceed the number of
terms, and no choice of ∆below hmax improves the factor. The two readings are the two
ends of one inequality, and the passage from the first to the second is the passage from
the explicit layer to the boundary layer.
5.3
The two exponential forms of the Cardy rate
The Cardy rate appears in the literature in two forms, and the two differ by where
the factor 2 sits. In the one-sided chiral convention the count of primaries with weight at
most ∆grows like exp(2π
p
c∆/6), with ∆the chiral weight h. In the convention where
∆denotes the total scaling dimension h + ¯h, the same growth is written exp(2π
p
c∆/3).
The two are the same statement read at two scales, since ∆tot = 2h turns the first form
into the second.
For a check, take Ising with c = 1/2: πc/12 = π/24 ≈0.1308997 and c/6 = 1/12 ≈
0.0833333. The former is π times c/12; the numbers are recorded only to fix the notation,
since the rate quoted here has the form 2π
p
c∆/6 with c/6 = 1/12 for Ising.
18


5.4
Why an asymptotic rate is not an upper bound
The Cardy rate has the form ρ(∆) ≈exp(2π
p
c∆/6), and the error hidden in “≈”
is not controlled uniformly.
Treating it as an upper bound produces two errors: an
underestimate of the prefactor, hence of the required window, and a substitution of a
lower count for an upper bound, the step excluded by Section 5.1. The arrangement
adopted here is that the rate explains why a modest ∆already suffices, while the window
is supplied by the bound of Theorem 4.1, and the two are never interchanged.
5.5
The decision procedure
For a given theory, the following steps decide how small the window may be.
1. Write down the zeroth row of S, or read S00 and S0a off a known model.
2. Compute D2 = 1/|S00|2 with Theorem 2.1, without summing.
3. Compute T(∆) = (1/|S00|2) P
ha>∆|S0a|2 and test the criterion of Theorem 3.2.
4. If a closed-form threshold is wanted, take (C, κ) satisfying A1, checked term by
term, and apply Corollary 4.2 to get ∆∗= κ−1 log(CN/ε).
5. If A1 fails, only Theorems 3.6 and 4.5 remain, and the conclusion degenerates to
∆≥hmax.
5.6
The case of multiplicities
Everything above assumes at most one primary per weight. If a weight h carries m(h)
primaries, the counting is simply done with multiplicity.
Proposition 5.2 Multiplicity case, conditional layer. Let M := P
a ma be the total
counted with multiplicity, and suppose A1 holds term by term. Then
T(∆) ≤CM
|S00|2e−κ∆,
and the threshold of Corollary 4.2 becomes ∆∗(ε) = κ−1 log(CM/ε).
What the label preserves. the branch that holds under the hypothesis written in the
heading, A1 applied to each copy separately. How it is misread. as an improvement; the
multiplicity only changes a constant inside the logarithm.
Proof. The proof of Theorem 4.1 applies verbatim with the number of terms N replaced
by the multiplicity-weighted count M.
□
5.7
The criterion as an algorithm, and its cost
Theorem 3.2 can be written as a procedure that runs.
1. Read N, the weights ha and the entries S0a, that is O(N) real numbers.
2. Compute |S00|2 and D2 = 1/|S00|2, in O(1).
3. Sort the tail terms by decreasing ha and accumulate |S0a|2 until the running sum is
≤ε, in O(N log N).
19


4. Record the current ∆as the smallest admissible threshold; whether the criterion
holds is read off the final sum of step 3.
Against this, the closed-form threshold of Corollary 4.2 costs O(N) to verify A1 and
O(1) to evaluate ∆∗. Both routes are linear; what differs is what they deliver.
5.8
The Cardy rate as a count of the light states
It is worth saying what the Cardy rate counts, because the phrase “density of states”
invites the opposite reading. The rate exp(2π
p
c∆/6) is asymptotic in ∆and counts
the primaries with h ≤∆; that is, it is a statement about how fast the light end of the
spectrum fills up as the threshold is raised. It says nothing about how the heavy end
behaves, and in a rational theory the heavy end is finite: there is a largest weight, and
above it the count is exactly zero.
Two consequences follow, and both are used above. First, on a window below hmax
the count of light states grows like the exponential while the count of heavy states falls
like a complementary exponential; the two are not independent, since their sum is N, but
neither determines the other. Second, at the top of the spectrum the exponential stops
being an approximation to anything: the count is a step, and the step is at hmax. A bound
built on the rate therefore has to be cut off at hmax, which is exactly what Theorem 4.5
records and what the explicit threshold does automatically once κ is positive.
The same reading explains why the threshold is insensitive to c.
The exponent
2π
p
c∆/6 involves c and ∆only through the product c∆, so an increase of c is com-
pensated by a decrease of ∆at fixed rate; but the threshold of Corollary 4.2 contains
neither c nor ∆, only κ and the number of terms. The compensation is therefore invisible
in the threshold, which is the reading of Section 4.4: the central charge sets the scale at
which the asymptotic regime begins, not the size of the window.
one lower count, two tails
h
count
∆
S1: upper count 0
S2
upper count K
the same count to the left of ∆,
two different counts to the right
two conventions, one factor 2
∆
log ρ
2π
p
c∆/6
2π
p
c∆/3
one-sided: ∆= h; total:
∆= h + ¯h, equivalently c 7→2c
left: two spectra agreeing to the left of ∆and differing to the right, which is why
a lower count cannot bound an upper count. right: the two exponential forms of
the Cardy rate, which differ by
√
2 in the exponent, that is by the factor 2 in c.
Figure 5.1: The counting divide and the convention. Left: two spectra agreeing to the left of ∆
and differing to the right. Right: the two forms of the Cardy rate.
20


6
Family case: the vacuum entry varies with the pa-
rameter
6.1
Setting for families
In some constructions the theory grows with a parameter n: the number of primaries
N(n) increases with n, as happens for finite groups, Zn subgroups or truncated modular
tensor categories. On each fixed n the identity of Theorem 2.1 holds verbatim:
D2
n =
1
|S(n)
00 |2.
6.2
Reading dimension compression
Proposition 6.1 Compression is growth of the vacuum entry, structural layer.
If |S(n)
00 |2 = Θ(n−ρ) with ρ > 0, then D2n = Θ(nρ).
What the label preserves. the branch that holds under the stated asymptotic hypothesis
on the vacuum entry. How it is misread. as an exact identity for a particular family; the
statement is about order of growth, not about a constant.
6.3
A point that is often missed
An argument that watches only the length of the sum, that is N, misses the following:
the growth rate of P d2
a and the growth rate of N can differ (the same order for abelian
theories, faster for Ising-type ones). Dimension compression is carried by the growth rate
of S00, not by the number of terms.
6.4
Degeneration in abelian families
Proposition 6.3 A1 fails for abelian families, structural layer. For an abelian Zn
theory the vacuum row is uniform, |S0a|2 = 1/n for every a. If all weights ha are bounded
independently of n, then A1 fails for every κ > 0; the explicit threshold degenerates and
only the exact layer (D2 = n, T = 0 once ∆≥hmax) and the Markov bound of Section
3.8 remain.
What the label preserves. the direction and order of a bound: it gives the scale and the
sign, not a sharp constant. How it is misread. as an exact identity, or as a statement valid
uniformly in all parameters.
Proof. If A1 held with some κ > 0, then 1/n ≤Ce−κha for all a. Taking a subsequence
on which ha is bounded, the right-hand side has a positive lower bound, contradicting
1/n →0.
□
family
N
|S0a|2
does A1 hold?
Zn (h
bounded)
n
1/n
no, for any κ > 0
Ising
3
(1/4, 1/2, 1/4)
yes, (1, 1) admissible
Table 6.1: A1 in two families.
How to read Table 6.1. the difference is that the abelian vacuum row is uniform and does
not decay, while the Ising row decays term by term.
21


6.5
Families of Wess–Zumino–Witten type
Take the Wess–Zumino–Witten model SU(2)k. Then N = k +1 and the zeroth row is
|S0a|2 =
2
k + 2 sin2 π(a + 1)
k + 2 ,
a = 0, 1, . . . , k,
with weights ha = a(a + 2)/(4(k + 2)). By Theorem 2.1,
D2
k =
1
|S00|2 =
k + 2
2 sin2(π/(k + 2)).
k
N
D2k
κk at C = 1
∆∗(10−3)
1
2
2
2.77259
2.7415
2
3
4
2.77259
2.8878
3
4
7.23607
2.5420
3.1497
4
5
12
2.21807
3.7393
5
6
18.5917
2.0362
4.1829
Table 6.2: The SU(2)k family.
How to read Table 6.2. as k grows, N grows linearly while D2 grows quadratically: the
superlinear growth of the dimension is the direct reading of S00 = Θ(k−1/2), the case
ρ = 1 of Proposition 6.1.
Here κk := mina≥1[−ln |S0a|2]/ha is the best admissible rate at C = 1. It equals
2.77259 at k = 1 and at k = 2, and then decreases slowly, reaching 2.0362 at k =
5; meanwhile ∆∗(ε) = κ−1
k log(N/ε) only rises from 2.74 to 4.18, which is the reading
promised by Corollary 4.2: the threshold grows logarithmically in the number of terms
and does not follow the growth of the dimension.
range
growth of N
growth of D2
growth of ∆∗
1 →5
2 →6 (×3)
2 →18.59 (×9.3)
2.74 →4.18 (×1.53)
Table 6.3: Three growth rates side by side.
How to read Table 6.3. the dimension grows fastest and the threshold slowest: the thresh-
old is decoupled from the dimension.
6.6
What the family case adds
Three things are added by the family case, and none of them is available in a single
theory.
First, the family case separates the two growth rates that a single theory cannot
distinguish. In one theory N and D2 are two numbers, and any relation between them is
vacuous; in a family they are two functions of n, and the statement that D2 grows faster
than N becomes a statement with content, namely the exponent ρ of Proposition 6.1.
The abelian family has ρ = 1 exactly, Ising is a single point with no n, and the SU(2)k
family grows quadratically against a linear count.
Second, the family case exhibits the failure of A1 as a family phenomenon and not as
an isolated pathology. In the abelian family the vacuum row is uniform at every n, so no
choice of κ can rescue the exponential hypothesis; the failure is structural and persists
along the whole family. This is the cleanest example of the boundary layer, since nothing
in it is accidental.
22


Third, the family case shows that the threshold does not track the dimension. In
SU(2)k the dimension grows by a factor of 9.3 between k = 1 and k = 5 while the
threshold grows by a factor of 1.53; the dimension and the window are decoupled, and
the decoupling is the practical content of the logarithmic form. A reader who wants a
small window in a large theory should therefore look at the rate κ, which is a property
of the vacuum row, and not at the size of the theory.
7
Discussion and limitations
7.1
The standing of the identity
The proof of Theorem 2.1 is two lines long, and honesty requires saying that the result
belongs to the structural layer rather than to the deep ones: it is a direct consequence
of unitarity. Its use is to turn an enumeration into a reading, and that is the ground on
which every later bound stands. Calling it a profound theorem overstates it; calling it
trivial and useless misses the point.
Three descriptions are worth separating. “A profound theorem” is an exaggeration,
since the proof is two lines. “Trivial and useless” is a misreading, since the identity is what
makes the tail-mass form available. “A structural identity” is the accurate description,
and it is the one used here.
7.2
The standing of A1
A1 cannot be assumed at will: it is equivalent to saying that the vacuum row is
exponentially small at high weight.
In a unitary theory this is usually true, but the
explicit values of C and κ require the S matrix of a specific model. Ising can be done
by hand (Section 4.6): (C, κ) = (1, 1) is admissible, and the best rate at C = 1 is
κ = ln 16 ≈2.77259.
For a general theory the pair (C, κ) comes from the explicit
expression for S and is a computable quantity, not a structural obstacle.
7.3
Relation to the universal inequalities
Modular invariance yields universal inequalities, statements of the form “a certain
combination must be non-negative” (Hellerman [5]).
They constrain the macroscopic
shape of the spectrum but give no termwise bound on a row of S. They can therefore
help to bound c from below and cannot replace A1. The two are tools of different layers
and should not impersonate each other.
7.4
The looseness of the bound
The bound of Theorem 4.1 is loose: it charges every term at the maximum Ce−κ∆
while the actual terms are smaller.
The looseness comes from the crudest counting,
the number of terms times the maximum; the rate κ itself is tight (Theorem 4.4). Two
directions of improvement exist, and both need extra input: replacing N by the number of
tail terms, which needs a tail count, and using the spectral spacing, which turns P e−κha
into a geometric series carrying a factor (1 −e−κδ)−1.
23


7.5
The boundary of the numerical check
Every numerical check in this paper is done on Ising (c = 1/2, N = 3, S00 = 1/2).
The reason is not that Ising is special but that it has three primaries and a hand-writable
S, which makes it the smallest example that can be checked to the end. Larger theories
(Potts, Wess–Zumino–Witten) require an explicit S matrix and are not treated here.
Four numbers are worth recording, in the roles they actually play: D2 = 4 and
hmax = 1/2 are unconditional and exact; ∆∗(10−3) = 8.00637 at (C, κ) = (1, 1) and
2.8878 at (C, κ) = (1, ln 16) are conditional on the choice of constants in A1.
7.6
First limitation: no proof of the Cardy formula is claimed
This paper does not claim to prove the Cardy formula unconditionally; what it treats
is the remainder and the window. “Asymptotic rate” and “upper bound” have long been
conflated in the literature (Section 5.4); here the former is used only to explain and the
latter only to bound.
7.7
Second limitation: the cost of verifying A1
Verifying A1 term by term requires writing out all N entries of the zeroth row. For
families with large N (Section 6) this costs O(N); it is not a logical obstacle but a
practical one. If only the existence of some pair (C, κ) is wanted, the pair can be read off
the explicit formula for S; if the best κ is wanted, one solves mina −ln(|S0a|2/C)/ha.
7.8
Third limitation: the universal bound on the tail is crude
The bound N of Theorem 3.6 is crude: it charges the tail at N times the maximum,
whereas the tail is usually far below N. This is not a logical gap but the price of assuming
nothing: without A1 there is no reason to think the tail terms small.
7.9
An information-theoretic reading
Regard pa = |S0a|2 as a probability distribution. The truncation problem is then a
problem of tail control: with h a random variable under p,
T(∆)
D2
= P(h > ∆).
Each object of the paper has a probabilistic counterpart: T(∆)/D2 is the tail probability,
the tail sum is the tail mass, A1 is an exponential upper bound on the tail, and ∆∗(ε)
is an upper bound on the quantile at which the tail probability drops below ε. Theorem
3.2 says that the quantile is exact; Corollary 4.2 gives an explicit upper bound for it.
One by-product: the entropy H(p) = −P pa log pa is related to the tail through the
Markov bound of Section 3.8, which uses only the first moment. Entropy bounds are not
developed here; the point is only that the tail-probability reading lets the three results
of Section 3 be carried over verbatim into probabilistic language.
7.10
The common shape of the three bounds
The three bounds (Theorems 3.6, 3.8 and 4.1) can be written in one shape,
T(∆) ≤D2 B(∆), with B an upper bound on the tail probability. For Theorem 3.6,
B = N max |S0a|2 and the input is N; for Theorem 3.8, B = µ/∆and the input is the
first moment µ; for Theorem 4.1, B = (CN/|S00|2)D2−1e−κ∆and the input is A1. The
24


three differ only in which upper bound they place on one and the same tail probability:
one by the number of terms, one by the first moment, one by an exponential hypothesis.
7.11
What is deliberately not claimed
Four things are not claimed, and the list is worth stating so that the paper is not read
as claiming them.
No proof of the Cardy formula is claimed. The rate is used as an explanation of why a
modest window suffices, never as a bound; Section 5.4 states the distinction and Section
7.6 repeats it.
No classification of theories is claimed. The paper says what follows from unitarity
and from A1; it does not say which theories satisfy A1, beyond the two families checked
in Section 6 and the Ising case.
No optimality of the constant is claimed. Theorem 4.4 says the rate cannot be im-
proved inside A1; it says nothing about the constant C, which is fixed by the model and
is reported as found.
No numerical claim beyond Ising and the two families is made. Every number in the
tables comes from those three objects, and the readings table names the theorem each
number belongs to. A number without a theorem is not entered, and a theorem without
a number is listed as programme.
7.12
Reading the three bounds as one object
It helps to see the three bounds as one object with three faces. Write the tail probabil-
ity q(∆) = T(∆)/D2. The exact layer gives q exactly, as a finite sum. The hypothesis-free
layer bounds q from above by N max |S0a|2, which is the crudest possible reading of a
finite sum: charge every term at the largest. The moment layer bounds q by µ/∆, which
is the crudest possible reading of a first moment: charge every term at ∆. The explicit
layer bounds q by (CN/|S00|2)D2−1e−κ∆, which is the reading of an exponential tail:
charge every term at the threshold and count the terms.
The four readings are ordered by what they assume and, correspondingly, by how
sharp they are. With nothing assumed, N max |S0a|2 is available and is sharp only when
the tail is concentrated in one term. With a first moment, µ/∆is available and is sharp
only when the tail sits just above the threshold. With A1, the exponential bound is
available and is sharp only when the tail is spread evenly along an exponential profile,
which is exactly the family constructed in the proof of Theorem 4.4. Each bound is
therefore sharp in one regime, and the paper’s claim is not that one dominates but that
the three cover the three regimes.
7.13
On the words window and threshold
Three words are used almost interchangeably in the literature and are kept apart here,
because conflating them is the most common source of a factor-of-two disagreement.
The window is a set: the primaries with weight at most ∆, together with the partial
dimension they carry. It is an object, and it depends on ∆in a stepwise way, since no
primary enters or leaves between two consecutive weights.
The threshold is a number: a value of ∆at which the criterion holds, usually the
smallest such value. It is a function of the tolerance and of the theory, and it is what
Corollary 4.2 bounds from above. A window is admissible because its threshold is below
the chosen ∆; the threshold itself is not the window.
25


The cut is an operation: the replacement of D2 by the partial sum. The error of the
cut is what T(∆) measures. Statements about the error are statements about the cut,
not about the threshold, and a bound on the error does not by itself produce a threshold
unless it is inverted, which is exactly the step taken in Corollary 4.2.
With the three words separated, several apparent disagreements dissolve. A paper
that reports a small error at a large threshold and a paper that reports a large threshold
for a small tolerance are saying the same thing in different vocabularies. A paper that
reports the partial dimension and a paper that reports the tail are reporting the two sides
of one sum. And a paper that reports the count of light states is reporting neither the
error nor the threshold, but the size of the window as a set, which is why the Cardy rate
speaks to that question and to no other.
8
Conclusion
This paper organises the truncation of the solution-space dimension P d2
a into three
layers.
The exact layer, unconditional: D2 = 1/|S00|2 (Theorem 2.1); the truncation error
T(∆) = (1/|S00|2) P
ha>∆|S0a|2 (Theorem 3.1); the window criterion T(∆) ≤εD2 if and
only if P
ha>∆|S0a|2 ≤ε (Theorem 3.2); unconditional existence of a window (Proposition
3.3).
The explicit layer, conditional on A1: T(∆) ≤(CN/|S00|2)e−κ∆(Theorem 4.1); the
threshold ∆∗(ε) = κ−1 log(CN/ε) (Corollary 4.2), with d∆∗/dε = −1/(κε) (Corollary
4.3) and no c in the expression; the rate κ cannot be improved within A1 (Theorem 4.4).
The boundary layer, without A1: the tail is controlled only through N and max |S0a|2
(Theorem 3.6), the threshold degenerates to ∆≥hmax (Theorem 4.5); a lower count does
not bound an upper count (Proposition 5.1); the Cardy rate is an asymptotic lower count
and not an upper bound (Section 5.4), and its one-sided form is exp(2π
p
c∆/6) (Section
5.3).
The Ising check: D2 = 4, hmax = 1/2, πc/12 ≈0.1308997, and ∆∗(10−3) = 8.00637 at
C = κ = 1, or 2.8878 at C = 1, κ = ln 16.
Of the three layers two are unconditional and one is conditional; the strength of the
condition decides whether the threshold is logarithmic or is simply the largest weight.
The recalculations, the ledger of readings and the hashes are collected in Appendix I:
every row of Table I.1 corresponds to a numbered statement above, and Table I.2 gives
the first twelve hexadecimal digits of the SHA256 of the two files submitted with the
paper. Assertions not in the table are outside the scope of the recalculation and are not
supported by it.
Ledger of results
The ledger follows the order of the text, and its labels take three values: proved,
measured, programme. The number of rows equals the number of numbered theorems,
propositions, lemmas and corollaries in the text; a row without a statement, or a state-
ment without a row, counts as a defect. The column “where” gives the section in which
26


the statement occurs, and the column “reading” records whether the statement is uncon-
ditional or rests on A1.
no.
statement
label
where
2.1
D2 = P
a d2
a = 1/|S00|2 for any unitary S
proved
2.3
2.2
da ≥1, hence D2 ≥N, with equality iff all da = 1
proved
2.4
2.4
residual ρ/|S00|2 when the zeroth row has norm ρ
proved
2.8
3.1
T(∆) = (1/|S00|2) P
ha>∆|S0a|2
proved
3.2
3.2
T(∆) ≤εD2 ⇐⇒P
ha>∆|S0a|2 ≤ε
proved
3.3
3.3
the tail sum is monotone and vanishes for ∆≥hmax
proved
3.4
3.4
W(∆) ≥(1 −ε)D2 ≥(1 −ε)N
proved
3.5
3.5
a lower count does not bound an upper count
proved
3.6
3.6
tail ≤N maxha>∆|S0a|2 ≤N
proved
3.7
3.8
tail ≤µ/∆, so T ≤D2µ/∆
proved
3.8
4.1
T(∆) ≤(CN/|S00|2)e−κ∆under A1
programme
4.2
4.2
∆≥κ−1 log(CN/ε) implies T ≤εD2
programme
4.3
4.3
d∆∗/dε = −1/(κε)
programme
4.3
4.4
the rate cannot be improved within A1 (profile family)
proved
4.4
4.5
without A1 the threshold degenerates to ∆≥hmax
proved
4.7
4.6
|D2′ −D2| ≤2δ/(a −δ)3
proved
4.9
5.1
two spectra, one lower count, two upper counts
proved
5.1
5.2
multiplicity M replaces N in the bound and threshold
programme
5.6
6.1
|S(n)
00 |2 = Θ(n−ρ) gives D2n = Θ(nρ)
proved
6.2
6.3
A1 fails for abelian families with bounded weights
proved
6.4
Table 8.1: Ledger: twenty items, sixteen proved at the structural or constructive level and four
programme items resting on A1.
Count. Twenty items, of which sixteen are proved here and four are conditional on A1.
Consistency check
1. The symbols S00, S0a, da, D2, W(∆), T(∆), hmax, C, κ, ∆∗carry one meaning
throughout; the symbol list is Appendix A.
2. Every statement that uses A1 names it at the head; no statement uses A1 silently.
3. Every threshold is stated in the one-sided chiral convention of Section 5.3; no state-
ment mixes the two conventions.
4. The exact layer is never presented as depending on A1, and the explicit layer never
as unconditional.
5. The counting direction is respected: no bound on a tail is derived from a lower
count.
6. The ledger covers every numbered statement, and the count agrees with the text.
7. The comparison with Selberg-type arguments, where it appears in Section 7, is
labelled a reading and not a theorem.
27


Remark: The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
Record of falsification
Three claims were corrected during drafting, and the corrections are registered in
Appendix J. The first: the Markov threshold on the five-weight spectrum was expected
to be of the same order as the exact threshold; the recalculation gives 0.55 against 0.2 at
ε = 0.2 and 1.10 against 0.3 at ε = 0.1, that is loose by a factor between 2.75 and 3.7, and
the reading table keeps both columns. The second: ∆∗was expected to depend on S00;
the division in Theorem 4.1 cancels it, so the threshold is independent of the dimension
and the statement was weakened. The third: the rate κ for SU(2)k was asserted to peak
at k = 2; the table gives the same value 2.77259 at k = 1 and k = 2, and the text was
corrected to say so. Each correction is arithmetic or structural, and none of them changes
a theorem statement.
References
Entries [1] to [13] are the sources cited in the text. Entries [14] to [25] are the companion
papers of this series, each listed with its DOI so that it can be resolved directly.
[1] Cardy, J. L. 1986. “Operator Content of Two-Dimensional Conformally Invariant
Theories.” Nuclear Physics B 270: 186–204.
[2] Verlinde, E. 1988. “Fusion Rules and Modular Transformations in 2D Conformal
Field Theory.” Nuclear Physics B 300: 360–376.
[3] Di Francesco, P., P. Mathieu, and D. Sénéchal. 1997. Conformal Field Theory.
New York: Springer.
[4] Kitaev, A. Yu. 2003. “Fault-Tolerant Quantum Computation by Anyons.” Annals
of Physics 303 (1): 2–30.
[5] Hellerman, R. 2011.
“A Universal Inequality for CFT and Quantum Gravity.”
Journal of High Energy Physics 2011 (8): 130.
[6] Ginsparg, P. 1988.
“Applied Conformal Field Theory.”
Les Houches Lectures,
arXiv:hep-th/9108028.
[7] Blumenhagen, R., and E. Plauschinn. 2009. Introduction to Conformal Field The-
ory. Lecture Notes in Physics 779. Berlin: Springer.
28


[8] Polchinski, J. 1998.
String Theory.
Vol. 1.
Cambridge: Cambridge University
Press.
[9] Kiritsis, E. 2007. String Theory in a Nutshell. Princeton: Princeton University
Press.
[10] Belavin, A. A., A. M. Polyakov, and A. B. Zamolodchikov. 1984. “Infinite Con-
formal Symmetry in Two-Dimensional Quantum Field Theory.” Nuclear Physics B
241 (2): 333–380.
[11] Cappelli, A., C. Itzykson, and J.-B. Zuber.
1987.
“The ADE Classification of
Minimal and A(1)
1
Conformal Invariant Theories.” Communications in Mathematical
Physics 113 (1): 1–26.
[12] Friedan, D., Z. Qiu, and S. H. Shenker. 1984. “Conformal Invariance, Unitarity, and
Critical Exponents in Two Dimensions.” Physical Review Letters 52 (18): 1575–
1578.
[13] Moore, G., and N. Seiberg. 1989. “Classical and Quantum Conformal Field Theory.”
Communications in Mathematical Physics 123 (2): 177–254.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction A: Fractal Spec-
tral Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros.
Zenodo. https://doi.org/10.5281/zenodo.24817345.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction B: Curvature-
Driven Quantum Solving of Discrete Logic Problems—Rigorous Formulation of the
Complex-Geometric Framework, Capacity Boundaries, and an Auditable Verifica-
tion Protocol. Zenodo. https://doi.org/10.5281/zenodo.24818020.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction C: The Torus-
Bundle Quantum Tuning Framework—Conditional Complexity Upper Bounds,
Fredholm Index Classification, and an External Ledger Protocol. Zenodo. https:
//doi.org/10.5281/zenodo.24818663.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction D: Ideal Class
Group Arithmetic and the Spectral Correspondence of Quantum Observables—
Encoding Rigidity, Dimension Theory of Topological Field Theory, and Condi-
tional Readings of Analytic Rank. Zenodo. https://doi.org/10.5281/zenodo.
24819278.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction E: Arithmetic
Quantum Error-Correcting Codes—Ideal Class Group Stabilisation via Arakelov
Geometry, Obstruction Theorems, and an External-Ledger Framework.
Zenodo.
https://doi.org/10.5281/zenodo.24820107.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction F: An Algebraic–
Quantum Solver Framework for Order-Encodable Problem Classes—Encoding The-
orems, Transcendental Obstruction Theorems, and a Pre-Registered Experimental
Protocol. Zenodo. https://doi.org/10.5281/zenodo.24850826.
29


[20] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction G: A Quan-
tum Ordinal Holographic Framework—Categorical Encoding of Discrete NP Prob-
lems and Conditional Speed-up.
Zenodo.
https://doi.org/10.5281/zenodo.
24851016.
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction H: Solution-
Space Dimension Compression under the Rigidity Constraints of Unitary Confor-
mal Field Theory—A Conditional Framework, Complexity Conservation, and an
External Ledger. Zenodo. https://doi.org/10.5281/zenodo.24851152.
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction I: The Geomet-
ric Mechanism of Computational-Complexity Phase Transitions in the Langlands
Correspondence—A Conditional Theoretical Framework and a Pre-Registered Ver-
ification Protocol. Zenodo. https://doi.org/10.5281/zenodo.24851346.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction J: The Periodic-
Lattice Labelling Paradigm of SAT Geometric Encodings—Exact Boundaries of
Equivalence and a Separation of Complexity. Zenodo. https://doi.org/10.5281/
zenodo.24851496.
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction A2: Representa-
tion Invariance and the Information Deficit of Finite Observation—Three Negative
Propositions. Zenodo. https://doi.org/10.5281/zenodo.25309877.
[25] Zhou, Changzheng, and Zhou Ziqing.
2026.
Complexity Reduction H2: An S-
Matrix Representation of Solution-Space Dimension in Unitary Rational Conformal
Field Theory, and the Truncation Window. Zenodo. https://doi.org/10.5281/
zenodo.25310166.
A
Symbols
a: a primary index, with 0 the vacuum. N: the number of primaries. ha: the one-
sided conformal weight. c: the central charge. Sab: the modular S matrix. da = S0a/S00:
the quantum dimension.
D2 = P d2
a = 1/|S00|2: the global dimension squared.
∆:
the weight threshold. W(∆): the squared dimensions inside the window. T(∆): the
truncation error. C, κ: the constants of A1. ∆∗(ε): the explicit threshold. hmax: the
largest weight. Every symbol is defined where it first occurs in the text; this list is an
index only.
B
Derivation details
B.1. The two lines of Theorem 2.1. P
a d2
a = P
a(S0a/S00)2 = (1/|S00|2) P
a |S0a|2 =
1/|S00|2. Step three is the only step that uses unitarity.
B.2. The termwise expansion of Theorem 4.1.
T(∆) =
1
|S00|2
X
ha>∆
|S0a|2 ≤
1
|S00|2
X
ha>∆
Ce−κha ≤
1
|S00|2 N C e−κ∆.
30


The three inequalities enlarge in three ways: by C, by the threshold, and by the count.
B.3. The geometric series of Theorem 4.4. P
a≥m+1 ce−κaδ = ce−κ(m+1)δ/(1 −e−κδ), with
first term ce−κ(m+1)δ and ratio e−κδ. Summing a geometric series preserves the exponential
shape, hence the rate κ; that is the whole content of Section 4.4.
C
The Ising model in full
c = 1/2, N = 3, h = (0, 1/16, 1/2), S00 = 1/2, S0σ = 1/
√
2 ≈0.707107, S0ϵ = 1/2,
d = (1,
√
2, 1), D2 = 4, P |S0a|2 = 1, hmax = 1/2, πc/12 ≈0.1308997, ∆∗(10−3) =
8.00637 at (1, 1) and 2.8878 at (1, ln 16). The A1 checks are 1/2 ≤e−1/16 ≈0.93941 and
1/4 ≤e−1/2 ≈0.60653, both true, so (C, κ) = (1, 1) is admissible.
D
Recalculation list
The following six computations can be redone by hand: R1, 1/(1/4) = 4; R2, 1/4 +
1/2 + 1/4 = 1; R3, log 3000 = 8.00637; R4, log 3000/ log 16 = 2.8878; R5, π/24 =
0.1308997; R6, 1 −1/(e −1) = 0.41802. Items R1–R5 correspond to the readings of
Sections 2.6, 3.8 and 4.6, and R6 to the vacuum entry of the construction in Theorem
4.4.
E
Open problems
Four problems are left open, and each needs extra input. First, replacing N by the
number of tail terms requires a tail count. Second, using the spectral spacing to gain a
factor (1 −e−κδ)−1 requires an equidistant or nearly equidistant spectrum. Third, the
explicit value of κ for a general Wess–Zumino–Witten model requires a model-by-model
computation. Fourth, the asymptotics of ∆∗(n, ε) in the family case requires an explicit
formula for S(n)
00 .
F
Terminology
Primary: a highest-weight representation under modular transformations. Quantum
dimension: da = S0a/S00. Vacuum row: row 0 of S. Tail mass: P
ha>∆|S0a|2. Lower
count: the number of ha ≤∆.
Upper count: the number of ha > ∆.
Empty-sum
threshold: hmax. Each term is defined where it first occurs; this list is for quick reference.
G
Supplementary derivation: the Markov bound
Step one: pa = |S0a|2 with P pa = 1. Step two: P
ha>∆pa ≤P
ha>∆(ha/∆)pa ≤µ/∆,
which is Markov’s inequality in termwise form, using 1 ≤ha/∆for ha > ∆. Step three:
T(∆) = (1/|S00|2) P
ha>∆pa ≤D2µ/∆.
31


H
List of propositions and theorems
The numbered statements fall into four groups. Exact layer: 2.1, 2.2, 2.4, 3.1, 3.2,
3.3, 3.4, 3.5, 4.6, none of which uses A1. Boundary layer: 3.6, 3.8, 4.5, 5.1, again with
no hypothesis. Explicit layer, conditional on A1: 4.1, 4.2, 4.3, 4.4, 5.2. Family layer:
6.1 and 6.3. Each statement either is proved or constructed in the text, or carries the
programme label of the ledger.
I
Recalculation files, readings and hashes
Three recalculable items accompany the paper: the script recheck-QNH2.py, the
ledger of readings readings-QNH2.csv, and the correspondence of Table I.1 between
readings and theorems. All three use the standard library only, and the script prints
ALL PASS on its last line when it passes; every row of the readings ledger names the
theorem it belongs to, and a reading with no theorem is not entered.
reading
value
theorem
Ising check
unitarity error 2.2 × 10−16; d = (1.000, 1.000, 1.414),
P d2 = 4.000 = 1/|S00|2 = 4.000
2.1
lower bound and
residual
Fibonacci D2 = 2 + φ = 3.6180 ≥N = 2; non-unitary row with ρ = 0.99 gives
P d2 = 3.960 = ρ/|S00|2
2.2, 2.4
five-weight
spectrum
T = 2.40, 1.20, 0.60, 0.20, 0.00 at ∆= 0.0, 0.1, 0.2, 0.3, 0.4; exact thresholds 0.2 and
0.3; µ = 0.11, Markov thresholds 0.55 and 1.10
3.1, 3.2
hypothesis-free
tail
500 cases: no violation of tail ≤N max and of tail ≤µ/∆
3.6
explicit threshold
ε = 10−3: ∆∗(C = 1, κ = ln 16) = 2.8877, ∆∗(κ = 1) = 8.0064; ε = 10−6: 14.9141;
derivative −2000, −1000, −500 at κ = 0.5, 1, 2
4.2, 4.3
A1 tail bound
500 cases times 17 thresholds: no violation of T ≤(CN/|S00|2)e−κ∆
4.1
Table I.1: Readings and the theorems they belong to.
file
content
first twelve of SHA256
recheck-QNH2.py
the recalculation script
227D1A57F9BC
readings-QNH2.csv
the ledger of readings
E49617626787
Table I.2: The two files submitted with the paper.
The hash is the first twelve digits of SHA256, so a single changed character alters it,
which makes it usable for checking that the delivered paper and the recalculation refer
to one version. The values of Table I.1 are printed by an actual run of the script and are
not typed in by hand; assertions the script does not cover do not appear in that table.
J
Register of revisions
This appendix registers the changes made to the text in the present audit. Each
row corresponds to one change: the location column gives the section and the object,
the treatment column gives the form after the change, and the ground column gives the
arithmetic relation, counterexample or hard stylistic constraint on which the change rests.
Entries that were merely checked and left unchanged do not appear.
32


no.
location
treatment
ground
R-01
2.3, Theorem 2.1
the identity is stated inside
the statement paragraph and
the separate display between
statement and label is
deleted
a statement must be complete in one place
R-02
Theorems 3.1, 3.2,
3.4, 3.6, 4.1;
Proposition 4.6
statement and proof
separated at the word
“Proof”
“Proof” marks the start of a proof
R-03
Section 3.6
an ellipsis carrying an
assertion replaced by an
explicit sentence
an ellipsis cannot carry an assertion
R-04
Table of the
recalculation files
duplicate of Table I.2
deleted, text now points to
Appendix I
the total number of tables is capped at twenty
R-05
consistency check
one row on reference
reachability narrowed and a
cross-reference row added
a table does not certify a check that was not made
R-06
Section 3.8, ledger
Theorem 3.8 cited by
Sections 3.9 and 7.10 had no
numbered statement; a
statement, a label and a
ledger row were added
a cited numbered item must have a statement and a
ledger row
R-07
Section 6.5
“peaks at k = 2” corrected,
since κk equals 2.77259 at
k = 1 and at k = 2
the table gives the same value at k = 1 and k = 2
R-08
throughout
full-width bars and
abbreviated subscripts
unified to |S0a|, |S00|
one notation only: S0a occurs zero times, the symbol
is S0a
Table J.1: The eight revisions of the present audit.
K
A second worked theory: the Fibonacci model
The Fibonacci model is the smallest non-abelian example and serves as a check that
the abelian case of Section 6.4 is not the whole story. It has two primaries, N = 2, with
weights h = (0, 2/5) and vacuum entry |S00|2 = 1/(2 + φ), where φ = (1 +
√
5)/2 ≈
1.618034 is the golden ratio.
Hence D2 = 2 + φ ≈3.618034 and d1 = φ, so that
P d2
a = 1 + φ2 = 1 + 2.618034 = 3.618034, which reproduces the identity of Theorem 2.1
to six digits. The lower bound D2 ≥N reads 3.618034 ≥2 and is strict, as it must be
for a non-abelian theory.
The tail is as simple as it can be. There is one heavy primary, at h1 = 2/5, with
|S0a|2 = φ/(2 + φ) ≈0.723607.
The truncation error is therefore T(∆) = 0.723607
for ∆< 2/5 and 0 for ∆≥2/5; the tail probability is q = 0.723607/3.618034 = 0.2
exactly, which is the reciprocal of 5 and is a pleasant check that the two numbers are
not independent. With ε = 0.2 the criterion holds at ∆= 2/5 and fails below it, so
the smallest admissible threshold equals hmax, and the explicit threshold at C = κ = 1,
ε = 0.2, N = 2 reads log(2/0.2) = log 10 = 2.302585, which is larger than hmax = 0.4
by a factor of 5.76. The bound is correct and useless, in the sense of Section 4.13: on
a two-primary theory the exponential cannot beat the trivial threshold, and the honest
report is the pair of numbers together.
Two readings follow.
First, the Fibonacci model shows that the sharpness of the
explicit layer is a property of the tail profile and not of the theory: with one heavy
term there is no profile to speak of, and the geometric family of Theorem 4.4 cannot be
represented. Second, it shows that the deficit D2 −N and the tail mass are different
measurements: here the deficit is 1.618034 while the tail probability is exactly 0.2, and
neither is a function of the other.
33


L
Answers to the three questions of the introduction
The introduction asked three questions, and it is fair to close with the answers in the
same order, each in the shortest form that the paper supports.
The first question asked what the solution-space dimension is, given only the modular
data. The answer is the identity: it is the reciprocal square of the vacuum entry of S,
and nothing else is needed. The identity is not an approximation, needs no hypothesis
beyond unitarity, and makes the dimension readable from one number rather than from
a sum of N terms.
The second question asked how much of the dimension survives when the spectrum is
cut at a threshold. The answer has two parts. Exactly, the surviving part is D2 minus the
tail T(∆), and the tail is the reciprocal-square-scaled sum of the squared vacuum row over
the heavy weights. Conditionally, if the vacuum row decays exponentially with rate κ,
the tail is bounded by (CN)e−κ∆and the criterion holds once ∆exceeds κ−1 log(CN/ε);
the bound is logarithmic in the number of primaries, so a large theory does not need a
proportionally large window.
The third question asked what can be said when nothing is assumed. The answer
is: two bounds and a divide. The bounds are N max |S0a|2 and µ/∆, the first counting
the terms and the second charging them at the threshold; the divide is that a statement
about the light end of the spectrum, however sharp, says nothing about the heavy end,
so the Cardy rate cannot be turned into a window without an extra hypothesis, and the
threshold degenerates to the largest weight when that hypothesis fails.
Read together, the three answers separate what is arithmetic from what is conditional.
Of the objects used in the paper, the identity, the tail form, the criterion, the monotonic-
ity, the two hypothesis-free bounds, the failure of the rate, and the abelian degeneration
are arithmetic or structural; only the exponential bound and its threshold rest on a hy-
pothesis about the vacuum row. The separation is the paper’s main bookkeeping claim,
and the ledger of Section 7 is its accounting.
34
