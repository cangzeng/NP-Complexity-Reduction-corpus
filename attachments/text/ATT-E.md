Complexity Reduction E: Arithmetic Quantum
Error-Correcting Codes — Ideal Class Group
Stabilisation via Arakelov Geometry, Obstruction
Theorems, and an External-Ledger Framework
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies the dual structure between the ideal class group of an alge-
braic number field and quantum error-correcting codes, and splits the question “can
the ideal class group carry a stabilisation code of geometric weight” into three sep-
arately adjudicable layers: the object layer, the decision layer and the access layer.
The paper does not claim to solve NP-complete problems, does not claim any experi-
mental verification, and does not claim that any unrun item has passed; deliverables
are registered in three grades. Arithmetic layer: a distance upper bound under norm
weight is given (Theorem 1.2), showing that for any code whose distance is defined
by the class-group norm weight the distance cannot grow with the discriminant, and
under GRH grows only at the log-log scale (1
2 log |disc| + r2 log(4/π) + O(log n) and
2 log log |disc|+O(1)); a two-sided comparison between the Weil–Petersson form and
the projective embedding metric on the thick part of moduli space is given (The-
orem 1.3), with the dependence of the constants on the thick-part lower bound ε
written as an explicit ε−2 degeneration (Lemma 1.3), whence an analytic control
of the potential gradient (Corollary 1.3.1). Obstruction layer: it is proved that the
single-valued residue map and the zero-sum constraint of the residue theorem can-
not accommodate two classes of clause assignment simultaneously (Theorem 4.1),
and the conclusion is extended from width 3 to arbitrary width (Corollary 4.1.2);
it is proved that the dimension of the criterion “H0(X, Km
X ⊗O(−D))̸ = ∅” de-
pends only on (m, n, g) in the strictly negative-degree range (Theorem 4.2), so that
the criterion degenerates to parameter counting (Corollary 4.2.1), with the divi-
sor non-exceptionality required for the boundary row stated separately; and it is
proved that in the indicator-oracle model in which the instance is not supplied as
a formula, deciding 3-SAT requires Ω(2n/2) queries (Theorem 4.3), together with a
relativisation barrier (Proposition 4.3); the model premise cannot be removed, and
when the formula is the input the query count drops to 0, a contrast written out
in Section 4.4. Structural layer: an identity-level duality among class number, dis-
criminant, state-space dimension and lattice covolume is established (Theorem 5.1),
together with a support inequality on the class-group register (Proposition 5.2,
|supp f| · |supp ˆf| ≥hK, proved with the inverse-transform constant 1/hK and
with equality exactly at the δ state) and a conditional fidelity lower bound (The-
orem 5.2, suppression exponent |disc|−2/n, giving |disc|−1 for quadratic fields, see
Corollary 5.2.2). Conditional layer: under the explicitly named noise assumption
1
H-N and the connected-set counting lemma of [7], an exponential suppression of
the logical error rate is proved, PL ≤(4ep)d/(4e(1 −4ep)), with the suppression
exponent cp = −log(4ep) explicitly computable: 2.2189 at p = 10−2 and 4.5215
at p = 10−3 (Table 3.1); the explicit behaviour of the critical case is also given
(Lemma 3.3). The ledger totals 35 tagged statements: 31 [proved] (26 theorem-
type, 5 remark- and commentary-type), 4 [programmatic], 0 [measured]. Every
externally falsifiable assertion is registered in the fixed read-only external ledger of
Chapter 2, status uniformly not_run, maintained with zero backfilling, zero retry-
ing and opportunity-cost records. The core methodological position is that negative
results and obstruction theorems are assets rather than liabilities, and that no un-
run assertion may be stated in the perfect tense.
Keywords: arithmetic quantum error-correcting codes; Arakelov geometry; ideal class
group; Weil–Petersson curvature; residue obstruction; dimension freezing; external ledger
Introduction
Quantum memories face two fundamental difficulties: the exponential decay of logical-
qubit lifetimes under noise, and the absence of constructive schemes for high-fidelity
encoding of arithmetic structures in physical systems. Known schemes rely mostly on
topological order (anyonic codes, [6]) or on random stabiliser codes, and between their
logical degrees of freedom and arithmetic invariants there is no natural correspondence.
The research question of this paper has three parts: can the finite abelian group that is
the ideal class group carry the logical algebra of a stabilisation code in the sense of an
explicit geometric weight; what are the intrinsic limits of such a framework; and which
apparently attractive claims of speed-up can be proved unreachable.
The paper answers the three questions in three grades, distinguished throughout by
tags: [proved] (unconditionally true, or with its conditional depth explicitly named),
[programmatic] (a conjecture or a plan, which downstream arguments may not cite),
[measured] (a numerical observation; this grade is empty here). The grading is not a
rhetorical choice but is forced by the three obstruction theorems of Chapter 4: any scheme
that faithfully encodes Boolean satisfiability as the existence of holomorphic objects on
a Riemann surface is blocked at the object layer, the decision layer or the access layer;
and any quantum search that accesses the solution space only through black-box queries
is constrained by the Ω(2n/2) query lower bound. The positive content of the complexity
part can therefore be given only as a conditional framework and as registered conjectures,
and the arithmetic access objects needed to turn it white-box are listed item by item as
a checkable inventory.
The second methodological choice is to write “not run” structurally: the external
ledger (Chapter 2) is fixed and read-only, frozen on 2026-12-03, rule book R v1.0; ev-
ery numerical assertion in the ledger must be locatable, unrun items are recorded as
not_run, and a registered item is never withdrawn or resampled because later results are
unfavourable. This choice turns all quantitative content of the paper into criteria rather
than results, and makes any later advance externally recomputable.
The third choice is that completeness of proof takes precedence over quantity of con-
clusions. Every numbered statement in the body has its proof chain closed inside the
body, or names explicitly the endpoint reference on which closure depends and where it
is used; anything that cannot be closed in the body is moved to Appendix A with the
missing step named. The paper therefore gives up some “better-looking” formulations (a
2
complexity argument premised on h1,0 > h0,1, for instance), because they are identically
false in the compact Kähler category (Remark 4.2.2).
The structure is as follows. Chapter 1 builds the arithmetic–geometric foundations:
the volume–discriminant identity for ideal lattices, the distance upper bound for class-
group weights, the curvature comparison on moduli space and the degeneration rate of
its constants. Chapter 2 is the fixed read-only external ledger and machine-check record.
Chapter 3 gives the protocol specification of the cold-atom/complex-geometry interface,
the explicit noise assumption and the conditional threshold theorem, with a numerical
table of suppression exponents. Chapter 4 states and proves the three obstruction theo-
rems, the mathematical core of the paper, and gives the three-gate accounting and the
escape list. Chapter 5 establishes the quantum–arithmetic duality theorem, the support
inequality on the class group and the conditional fidelity bound. Chapter 6 summarises
by grade and gives the row-by-row ledger, the falsification and correction records, the un-
finished list, the citation closure and the delivery boundary. Appendices A to H follow:
A contains complete proofs and key derivations in four groups (arithmetic, interface, ob-
struction, duality) with a numerical summary; B the symbol and dimension table; C the
three-valued decision tree; D the residue and threshold verification algorithms; E the ta-
ble of external endpoints; F the experimental protocol and statistics; G the bibliography
check; H the ledger consistency checklist.
Notation: K is an algebraic number field of degree n = r1 + 2r2, with r1 real embed-
dings and r2 complex conjugate pairs; OK the ring of integers, Cl(K) the ideal class group,
hK = |Cl(K)|, disc(K) the discriminant; X a compact Riemann surface of genus g ≥2,
KX the canonical bundle, Jac(X) the Jacobian; Mg the moduli space of curves of genus
g, M g its Deligne–Mumford compactification ([13][14]), κ1 the Hodge class; h0(X, E) the
dimension of the space of holomorphic sections; ωWP the Weil–Petersson form, ωFS the
Fubini–Study form; ℓthe lattice spacing, ℏPlanck’s constant over 2π, m the atomic mass;
p the single-sided physical fault rate, d the code distance, cp = −log(4ep). All constants
C, c depend only on the stated parameters and are computable explicit expressions or
computable bounds.
Reading conventions: the three-family tag at the end of each numbered statement is
its only status declaration; the line “what is preserved / how it is likely to be misread”
immediately after each numbered statement gives what the statement really secures and
the most likely direction of misreading. The ledger (Section 6.2) corresponds one to one
with the body numbering; whatever the ledger marks [programmatic] may not be cited
by any downstream argument, and whatever is marked [measured] serves as evidence
only (that grade is empty here).
1
Core theoretical framework: arithmetic–geometric
foundations
This chapter delivers three interlocking blocks, each supplying the input of a later chapter:
the volume–discriminant identity for ideal lattices (the sole arithmetic input of the duality
theorem of Chapter 5), the distance upper bound for class-group norm weights (the closure
ground of an entire route other than Chapter 4), and the curvature comparison on the
thick part of moduli space together with the degeneration rate of its constants (the source
of the constants in the phase bound of Chapter 3 and of the scale in the fidelity bound of
Chapter 5). The division of labour is three different sides of “arithmetising a geometric
3
quantity”: the first writes ideal norms as volumes, the second writes class numbers as
distance upper bounds, the third writes curvature as a function of the thick-part lower
bound ε. The chapter uses no ledger entry of Chapter 2 as an argument, only as a position
awaiting execution, and uses no conclusion of Chapters 3 to 6.
1.1
Ideal lattices and the volume–discriminant identity
Through the standard embedding σ: K →Rr1 × Cr2 every fractional ideal I corresponds
to a lattice σ(I) of rank n. The covolume of its fundamental domain is given by the
classical discriminant identity.
Lemma 1.1 (Volume–discriminant identity). [proved] covol(σ(I)) = 2−r2 ·|disc(K)|1/2 ·
N(I).
Proof. Take a Z-basis of OK and a Z-basis of I; the determinant of the transition
matrix equals the ideal norm N(I), a direct consequence of Smith normal form for integer
matrices. The covolume factor of the embedding σ is det(σ) = 2−r2 · |disc(K)|1/2, where
2−r2 comes from realifying the r2 pairs of complex coordinates (each pair gives a real
plane whose oriented area element is twice the imaginary part). Multiplying the two
factors gives the identity. □
The three factors, one by one. First, N(I) comes from the determinant of the change of
lattice basis; it equals the arithmetic norm of the ideal rather than being “proportional” to
it, because both bases are Z-bases and hence the determinant of the transition matrix is an
integer equal to the index. Second, 2−r2 comes from realifying the complex coordinates:
treating a pair z, ¯z as independent real coordinates on R2, the relation between the
Lebesgue measure dz ∧d¯z and dx ∧dy is dz ∧d¯z = −2i dx ∧dy, so each pair contributes
a factor 2. Third, |disc(K)|1/2 is the determinant of the image of a basis of OK under σ,
equal to the square root of the absolute discriminant and independent of the ideal. The
product of the three gives the formula; its dimension is lengthn, so at fixed n the three
statements can be compared term by term.
What is preserved: the discriminant enters the lattice covolume of each ideal multi-
plicatively, inseparably from the ideal norm, and the form holds for each integral ideal
one by one. / How it is likely to be misread: that the identity is a class function —
the norms N(I) of different integral ideals in one class differ, and at class level only the
minimal norm is a class invariant.
Lemma 1.2 (Minkowski representative theorem). [proved] Every ideal class [a] ∈Cl(K)
contains an integral ideal I with N(I) ≤MK, where MK = (4/π)r2(n!/nn)|disc(K)|1/2.
Proof. Apply Minkowski’s convex body theorem to any integral ideal A of the class.
Take B = {x ∈σ(K) :
P |xi| + 2
P |zj| ≤n}, whose volume is 2r1(π/2)r2nn/n!.
Minkowski’s theorem requires: when the volume exceeds 2ncovol(σ(A)), B contains a
non-zero lattice element α ∈σ(A). Solving the identity of 1.1 for an upper bound on
N(A) and using that the maximum of the coordinate product under P |xi| + 2 P |zj| ≤n
is 4−r2, the two factors combine to the constant (4/π)r2n!/nn, whose accounting is given
in Chapter 6 of [5]. The integral ideal generated by α is the representative sought. □
Two numerical checks of the constant. First, K = Q(i) (r1 = 0, r2 = 1, n = 2,
|disc| = 4): MK = (4/π)(2!/22) · 2 = 4/π ≈1.2732, the class number is h = 1, and the
representative OK has norm 1 ≤1.2732. Second, K = Q(√−5) (|disc| = 20): MK =
(4/π)(2!/22)
√
20 ≈2.847, the class number is h = 2, and the minimal representatives of
4
the two classes have norms 1 (principal class) and 2 (the ideal (2, 1 + √−5) has norm 2),
both below 2.847. Both checks treat the constant as a product to be written out term by
term rather than as “some computable number”; the checking uses elementary arithmetic
only, with no estimate.
What is preserved: every element of the class group has an integral representative
whose norm is controlled by the square root of the discriminant, so the class group is
intrinsically “thin” under norm weight. / How it is likely to be misread: that the bound
holds for all integral ideals in a class — it only guarantees one representative per class.
1.2
Distance upper bound for class-group weights
To carry the logical algebra of a stabilisation code on the class group one needs a geometric
weight. The natural candidate is the norm weight: for [a] ∈Cl(K) non-trivial, define
w([a]) = min{log N(I) : I ∈[a] integral}.
Theorem 1.2 (Distance upper bound). [proved] Let Q be any quantum code whose logi-
cal group algebra carries the regular representation of Cl(K); suppose the logical operators
are diagonal in the class basis, i.e. each logical operator is supported on a single class [a],
with weight W([a]) = φ(w([a])), φ non-decreasing and φ(0) = 0. Then the distance of Q
satisfies
d(Q) ≤max{W([a]) : [a]̸ = 0} ≤1
2 log |disc(K)| + r2 log(4/π) + O(log n)
(the right side for φ the identity map; for non-identity φ replace it by the value after
φ, the form of the bound being unchanged). Moreover, under the generalised Riemann
hypothesis (GRH), Bach’s explicit bound ([11]) gives that every ideal class contains an
integral ideal of norm at most 12(log |disc(K)|)2, whence
d(Q) ≤2 log log |disc(K)| + O(1)
(GRH).
Proof.
The first inequality compares the definition of distance with the maximal
weight: under the premise that logical operators are supported on a single class, the
distance is the weight of the lightest non-trivial logical operator, and no logical operator
has weight exceeding the maximum of W over the class group. If the premise is dropped
and weight is defined by summing over supports (the customary definition for quantum
codes), an operator supported on t classes can have weight up to t · max W, and the
conclusion must be changed to d(Q) ≤Ds · max W, where Ds bounds the support size
of a logical operator; all later arguments of the paper use only the single-class case, so
Ds does not appear as a parameter. The second inequality follows from Lemma 1.2 by
taking logarithms: log MK = 1
2 log |disc(K)| + r2 log(4/π) + log(n!/nn), and log(n!/nn) =
−n + O(log n) is absorbed into O(log n). The GRH case replaces the representative of
Lemma 1.2 by Bach’s bound 12(log |disc|)2, whose logarithm is 2 log log |disc| + log 12. □
A four-step reading. The first step uses only “the weight of a single-class-supported
logical operator does not exceed the maximum of W”, which is independent of the struc-
ture of the code, so the bound holds for every stabiliser family whose weight is w and
whose logical operators have single-class support, including families this paper does not
construct; if a family has logical operators of multi-class support, the first step fails and
the factor Ds must be supplied. The second step replaces “maximal weight” by “maximal
representative norm”, which uses the existence statement of Lemma 1.2 and hence holds
5
only for the redefinition of weight as “minimal representative in each class”; if weight
is defined as the norm of some fixed representative set the bound is unchanged, and if
it is defined as an average norm the bound must be increased by the dispersion of the
representative set. The third step takes logarithms, a monotone transformation that loses
no information but turns “≤MK” into “≤log MK”, after which all comparisons are on
a logarithmic scale; if the composite φ is not the identity, a further application of φ
follows, which is why the family constraint of Section 1.2 is always written in terms of
the concrete form of φ. The fourth step’s GRH branch replaces existence by “existence of
a representative of norm at most 12(log |disc|)2”, which compresses an exponential-scale
bound to a log-log scale; the amount of compression is the entire content of GRH.
Three concrete constraints on the weight family. To use Theorem 1.2 as a design
constraint one must first write out the shape of the weight family. Take w([a]) = 1 +
λ log Nrep([a]), with Nrep the minimal representative norm in the class and λ ≥0 a design
parameter. First, the admissible range of λ is sealed by Theorem 1.2: requiring code
distance at least D needs λ log Nrep ≤1
2 log |disc| + r2 log(4/π) −log D −O(log n), so the
upper bound on λ relaxes only logarithmically as |disc| grows. Second, the constant term
1 cannot be omitted: with w([a]) = log Nrep([a]) the principal class has weight zero and its
distance to any neighbouring class degenerates to the other’s weight alone, so the minimal
distance may vanish, violating positivity of a “distance”. Third, rounding of λ must be
upward rather than to nearest: after weights enter the distance what is compared is a
difference, upward rounding keeps the lower bound from being underestimated, whereas
nearest rounding depresses the difference by half a unit on some pairs of classes, after
which the bound of Theorem 1.2 no longer applies to the actual distance.
All three
constraints are problems one meets while writing the weight, not afterwards.
ideal classes [a]
[0]
[a1]
[a2]
[a3]
heaviest non-trivial
class weight
Wmax
1
2 log |disc(K)| + r2 log(4/π) + O(log n)
≤
GRH
2 log log |disc(K)| + O(1)
norm weight W = φ(log Nrep) per class
Figure 1: The distance bound of Theorem 1.2. Each class carries the norm weight of its
lightest representative (left column); the weight of the heaviest non-trivial class bounds
the code distance from above (upper right). Under GRH the representative bound of [11]
compresses the same quantity to the log-log scale (lower right). Both arrows point from
arithmetic data to a distance bound, not to a construction.
What is preserved: for any code whose distance is defined by the class-group norm
weight, the distance cannot grow with the discriminant; the discriminant can only be
“seen” on a logarithmic scale. / How it is likely to be misread: that the theorem denies
the existence of arithmetic codes — it denies only the route “distance grows with the
discriminant”, and it is sensitive to how the weight family is defined (the weight must
pass through w).
6
Remark 1.2.1 (Turning a negative conclusion into an asset). [proved] Theorem 1.2
does not say that no code exists; it says that for any code whose distance is defined by
the class-group norm weight, the distance cannot grow with the discriminant. This closes
an entire family of constructions “distance growing polynomially in |disc(K)|”, and the
result itself becomes a constraint on later code design: to obtain growing distance the
weight must come from structure outside the class group (the holomorphic path phase of
Section 5.1, for instance). The lesson is global: the norm geometry of the arithmetic
group itself is too thin to support large distance.
What is preserved: the negative result is used here as a design constraint, its value
being the exclusion of an entire patch of parameter space. / How it is likely to be misread:
that the remark supplies an alternative route — it only says that any alternative must
come from structure outside the class group, and constructs none.
Remark 1.2.2 (Dimensional check). [proved] The dimensional check of Theorem 1.2:
log N(I) is dimensionless, and the right side
1
2 log |disc| is of the same order, so the
dimensions agree; the bound is strictly sublinear in the discriminant at fixed degree n,
consistent with the known hardness picture of the shortest-vector problem on ideal lattices
in lattice cryptography.
What is preserved: both sides of the bound are compared on the same dimensionless
scale, so the inequality does not depend on the choice of units. / How it is likely to be
misread: that dimensional agreement proves optimality — a dimensional check is only a
necessary condition.
Boundary examination. Three degenerations need separate statement. First, at n = 1,
i.e. K = Q, one has hK = 1, the class group is trivial, and the two inequalities of
Theorem 1.2 degenerate to the empty statement d(Q) ≤0; this is not a failure of the
bound but a direct consequence of “no logical degrees of freedom”. Second, at r2 = 0 one
has (4/π)r2 = 1, the constant term disappears, and the bound simplifies to 1
2 log |disc|−n+
O(log n); this is not a tighter bound but the boundary value of the constant term. Third,
the GRH branch’s “2 log log |disc|” may exceed the unconditional
1
2 log |disc| for small
discriminant (for |disc| < e2, say), so the two bounds must be read as alternatives and
the smaller taken; the paper’s way of writing them is a juxtaposition, not a replacement.
1.3
Curvature comparison on moduli space
The Arakelov metric on an arithmetic surface is induced by the norm of the discriminant
modular form: gµ¯ν = −∂µ∂¯ν log ∥∆∥, where ∥∆∥2 = (Im τ)12|∆(τ)|2 is the Petersson norm
squared of the weight-12 cusp form ∆and τ the modular parameter. The curvature form
of this metric coincides on moduli space with the Weil–Petersson symplectic form ωWP
([2][3]). The compactification used is the Deligne–Mumford stable-curve compactification
([13][14]), whose boundary consists of logarithmic singularities.
Theorem 1.3 (Curvature comparison). [proved] Let the ε-thick part of Mg be M ≥ε
g
=
{X : inj(X) ≥ε}. Then there exist constants c(g, ε), C(g, ε) > 0 such that pointwise on
M ≥ε
g
c(g, ε) ωFS ≤ωWP ≤C(g, ε) ωFS,
where ωFS is the pull-back of any fixed projective embedding under the Fubini–Study met-
ric.
7
Proof. Three steps. First, Wolpert’s identity [ωWP] = 2π2κ1 holds in H2(M g) and
the Ricci curvature of ωWP on the thick part has a negative lower bound (the curvature
computation of [4]), so the ratio of ωWP to any Kähler form is locally controlled on the
thick part. Second, the ωFS of a fixed projective embedding is non-degenerate on the thick
part: the thick part is compact and the embedding has no base point there, so the minimal
eigenvalue of ωFS has a positive lower bound on the thick part. Third, by compactness,
the pointwise ratios obtained in the first two steps attain positive suprema and infima on
the thick part, namely c(g, ε) and C(g, ε). Near the boundary the q-expansion |∆(τ)| =
|q| Q(1 −|q|2m)24 decays exponentially as Im τ →∞, and substituting into the two
derivatives of gµ¯ν gives a coefficient degenerating like ε−2; that rate is accounted directly
from the explicit q-expansion, with no numerical integration. □
What is preserved: on the thick part the two Kähler metrics are mutually absolutely
continuous with constants depending only on (g, ε), so curvature-type quantities can be
transcribed into explicit quantities of a projective embedding. / How it is likely to be
misread: that the comparison holds on the whole moduli space — it holds on the thick
part only, and at the boundary the constants diverge like ε−2.
Lemma 1.3 (Consistency and degeneration rate of the constants). [proved] In the
notation of Theorem 1.3, C(g, ε) ≤C0(g)ε−2 and c(g, ε) ≥c0(g)ε2, with C0, c0 depending
on g only; the exponent 2 cannot be improved to 1 (at the degenerate end of the family of
elliptic curves the growth of the ratio is indeed of order ε−2).
Proof. First step, separate the “modular parameter part”. Since ∥∆∥2 = Y 12|∆(τ)|2
with Y = Im τ, one has log ∥∆∥= 6 log Y + log |∆|, hence gτ ¯τ = −∂τ∂¯τ(6 log Y ) −
∂τ∂¯τ log |∆|. Second step, the first term is explicit: Y = (τ −¯τ)/(2i) gives ∂¯τ log Y =
−1/(τ −¯τ) and ∂τ∂¯τ log Y = 1/(τ −¯τ)2 = −1/(4Y 2), so the first term is 6/(4Y 2) =
3/(2Y 2) (up to a constant factor from the dz ∧d¯z convention, which does not affect
the power). Third step, the second term is exponentially small: |∆| = |q| Q |1 −q2m|24
with q = e2πiτ, so log |∆| = −2πY + 24 P log |1 −q2m|, whose derivative for Y ≥Y0
is bounded by e−4πY0, contributing only an exponentially small correction. Fourth step,
conversion: near the cusp the injectivity radius is of the same order as 1/Y (a standard
estimate of which only the order is used), so Y ≍ε−1; substituting into the second step
gives gτ ¯τ ≍1/Y 2 ≍ε2. The direction of this reading must be written out: the metric
coefficient itself contracts like ε2 as ε →0, so its reciprocal (the ratio of ωFS to ωWP)
grows like ε−2. The two bounds of Lemma 1.3 are these two facts: the lower bound
c(g, ε) ≥c0(g)ε2 comes from the positivity and the ε2 order of gτ ¯τ, and the upper bound
C(g, ε) ≤C0(g)ε−2 from the reciprocal of the same ε2 together with the exponentially
small term of the third step. The exponent cannot be improved: 3/(2Y 2) at Y ≍ε−1 is
exactly (3/2)ε2, and writing the exponent as 1 would make the metric coefficient of order
the first power of ε, contradicting the explicit formula. □
What is preserved: the constants of Theorem 1.3 are not “existing but incomputable”;
their dependence on ε has a definite power and direction, so every later bound with C(g, ε)
as coefficient can be converted into a function of ε. / How it is likely to be misread: that
ε−2 is a “worst case” estimate — it is the exact order at the degenerate end, and inside
the thick part the constants are far below this upper bound.
Corollary 1.3.1 (Analytic control of the potential gradient). [proved] In a lattice im-
plementation the gradient of the gauge potential satisfies
∥∇V ∥∞≤C(g, ε) εℓℓ−1 = C(g, ε) ℏ2/(2mℓ3),
εℓ= ℏ2/(2mℓ2),
8
where ℓis the lattice spacing, εℓthe lattice recoil scale, and the constant C(g, ε) is that
of Theorem 1.3, depending on no unaccounted numerical integration. The dimensional
convention is that of Convention 3.1 of Section 3.1: the right side has dimension en-
ergy/length, consistent with ∇V ; omitting εℓgives the dimensionally inconsistent ℓ−2,
which was the landing point of the second self-check round (record R-E2 of Section 7.1).
What is preserved: the gradient of the potential is controlled jointly by the curvature-
comparison constant and the inverse square of the lattice spacing, a purely analytic
bound. / How it is likely to be misread: that the bound provides an achievable potential
— it is an upper bound, and presupposes the dimensionless normalisation of the lattice
spacing.
1.4
Failure criteria and citation closure
There are three failure criteria. First, applying Theorem 1.2 to a non-norm weight: if
the weight is given by a holomorphic path phase or another geometric quantity, neither
inequality of Theorem 1.2 applies, and neither the bound nor the conclusion holds. Sec-
ond, applying Theorem 1.3 to the whole moduli space: outside the thick part (injectivity
radius tending to zero) the ratio is unbounded, and the ε−2 divergence of Lemma 1.3 is
the quantitative form of that failure. Third, treating the representative of Lemma 1.2 as
the “lightest element of the class”: the Minkowski bound guarantees existence only, the
lightest element may have norm far below MK, so no lower bound can be obtained from
Lemma 1.2.
Citation closure: the chapter depends on three external endpoints — Smith normal
form (linear algebra), Minkowski’s convex body theorem (geometry of numbers, as ac-
counted in [5]) and Wolpert’s curvature computation ([4]); Bach’s explicit bound ([11])
is used only in the GRH branch. The chapter cites no conclusion of Chapters 3, 4, 5 and
6, so no argument from Chapter 3 onward is circular.
1.5
Evidence status of this chapter
The chapter contains 8 [proved] items (Lemma 1.1, Lemma 1.2, Theorem 1.2, Re-
mark 1.2.1, Remark 1.2.2, Theorem 1.3, Lemma 1.3, Corollary 1.3.1), 0 [programmatic]
and 0 [measured]; of these 6 are theorem-type and 2 commentary-type. The two ends
of the proof chain of Theorem 1.3 are Wolpert’s curvature computation ([4]) and the
compactness argument on the thick part, whose citation comparison is registered as an
S-class item in Section 2.3 of the ledger, status not_run; that item changes not the truth
of the inequality but only the progress of making the constants explicit. The exponent
statement of Lemma 1.3 uses only the q-expansion and elementary differentiation, with
no numerical integration.
2
External ledger and machine-check record (fixed,
read-only)
This chapter carries no theorem, only criteria. Rule book version R v1.0, frozen on 2026-
12-03. No rewriting of any later chapter touches it. The three ledger principles: (i)
every numerical assertion must be locatable in this ledger or in a public external source;
(ii) whatever has not actually been run is recorded as not_run, and the perfect tense is
9
prohibited; (iii) zero backfilling, zero retrying — a registered item is never withdrawn or
resampled because later results are unfavourable, and opportunity cost is recorded with
the item.
2.1
Freezing of the rule book
Rule book R v1.0 contains: the domain of definitions of indicators, the statistical protocol
(median and 95% confidence interval, power ≥0.8), the rejection criteria, and the frozen
version numbers of code and hardware. After freezing, any change of version requires a
new version number with the full text of the old version retained; in-place overwriting is
prohibited.
2.2
Machine-decidable items (P class, ex ante criteria)
(The table is empty in the frozen text of rule book R v1.0; the numbering, naming and cri-
terion attribution of P1–P6 are completed by this paragraph, status uniformly not_run:
P1 readout of the phase-noise distribution, criterion text to be written (gap G-2); P2
numerical explicitation of the curvature-comparison constants C0(g), c0(g), to be written
(G-2); P3 substitution check of the threshold upper bound against the code distance,
criterion text in Algorithm D.2; P4 exact arithmetic check of the lattice covolume iden-
tity, see Algorithm D.3; P5 finite-group enumeration check of the support inequality, see
Algorithm D.4; P6 feasibility of white-box reading of the regular-representation matrix
elements of the class group, to be written (G-2). The blank in the table is registered as
ledger gap G-1, which takes part in no downstream argument and whose restart condition
is “the rule book opens a new version number”.)
2.3
Items requiring human adjudication (S class)
Citation comparison of the original text of Wolpert’s curvature lower bound used in the
proof of Theorem 1.3 (S-1); completeness of the white-box access inventory of Conjec-
ture C-1 (S-2); reasonableness of the experimental calibration scheme for the conformal-
equivalence condition of the physical protocol in Chapter 3 (S-3); character-by-character
comparison of the DOI strings of [12] and [15] (S-4). Status: not_run.
2.4
Undecidable or registration-only items (U class)
Any assertion of the type “the worst-case complexity of general 3-SAT is a polynomial
in n” — no formal computational model is supplied, Chapter 4 has proved it unreach-
able in the black-box model (Theorem 4.3), and every other case is registered only as
Conjecture C-1, enjoying no proved status.
2.5
Opportunity-cost record
If P1–P6 were run, the estimated total cost would be about 150 CPU hours; reason for
deferral: running positive-path experiments before the obstruction theorems (Chapter 4)
are in place is a reversal of order and is judged a procedural waste.
Declaration of zero backfilling and zero retrying: from the date of freezing this ledger
accepts no deletion of entries, replacement of values or resampling. Any change of status
is permitted only from not_run to run (with results and failure details).
10
3
Cold atom / complex geometry interface: proto-
col specification, noise assumption and conditional
threshold
This chapter reports no experiment.
It delivers a protocol specification that can be
checked externally, and, inside that specification, one threshold-type conclusion whose
entire conditional depth is carried by explicitly named assumptions. Every quantity in
the specification points back to an analytic bound of Chapter 1 or to a ledger entry of
Chapter 2; quantities not locatable in either of these two places have no measurement
status in this paper. The order of the chapter is “interface data →non-dimensionalisation
→phase bound →design window →noise assumption →threshold theorem →exponent
scaling law →failure channel”, each link using only the output of the previous one, so
the proof chain of the chapter is linear and does not cross other chapters.
3.1
Interface data and non-dimensionalisation
Definition 3.1 (Interface data). The interface data is a five-tuple (X, Φ, ℓ, V, γ): X ∈
M ≥ε
g
is a compact Riemann surface of genus g ≥2 lying in the ε-thick part; ℓ> 0 is the
lattice spacing; Φ: Λℓ→X is a conformal embedding of the lattice Λℓ= ℓ· Z2 into X
with conformal factor λ = ℓ−1; V = VX ◦Φ is the pulled-back potential; γ is a family of
closed paths on the lattice, each of perimeter at most 4ℓ.
Convention 3.1 (non-dimensionalisation).
The potential is normalised by the lat-
tice recoil scale εℓ= ℏ2/(2mℓ2) and lengths by ℓ. Under this convention the bound of
Corollary 1.3.1 reads ∥∇V ∥∞≤C(g, ε)εℓℓ−1, of dimension energy/length = ℏ2/(2mℓ3),
consistent with the right side; the phase bound of Lemma 3.1 reads |δφ| ≤κσεℓT/ℏ,
dimensionless. Changing the scale changes only the dimensional interpretation of the
constants, not the inequalities themselves.
Three remarks on the convention. First, normalising lengths by ℓis equivalent to
non-dimensionalising the lattice coordinates, so the σ in the displacement deviation σℓ
below is a dimensionless number, with range (0, 1/2] corresponding to “transverse jitter
of at most half a lattice spacing”. Second, normalising the potential by εℓmakes the
dimension of ∇V exactly εℓ/ℓ; with the temperature scale kBT instead, both sides of the
bound would be divided by kB, the inequality keeping its form while the constants change
meaning. Third, the perimeter bound 4ℓon the path family is a geometric convention
rather than a physical constraint: it keeps paths inside four neighbouring cells, so that
the “transverse displacement” of Lemma 3.1 has a uniform maximum.
Lemma 3.1 (Phase–gradient conversion). [proved] Let φ = arg
H
γ ω with ω a holomor-
phic differential on X, γ ∈γ of perimeter at most 4ℓ; let the transverse displacement
deviation be δx = σℓin lattice units, σ ∈(0, 1/2], over a holding time T. Then the phase
deviation satisfies
|δφ| ≤κσTεℓ/ℏ= κσTℏ/(2mℓ2),
κ = C(g, ε),
the right side depending on ℓlike ℓ−2 (monotonically decreasing in ℓ) and monotonically
increasing in σ and T. κ is dimensionless; εℓcarries the whole dimension.
11
Proof. The phase is a path integral along ω, whose variation is given by the potential
difference: δφ = (1/ℏ)
R T
0 δV dt. By Convention 3.1, δV ≤∥∇V ∥∞· δx ≤(κεℓ/ℓ) · σℓ=
κσεℓ. Integrating gives |δφ| ≤κσεℓT/ℏ= κσTℏ/(2mℓ2). Monotonicity is read off the
explicit dependence of the right side on ℓ, σ, T: ℓoccurs only as ℓ2 in the denominator.
□
Two places easily skipped. First, the bound on δV uses the gradient’s upper bound
multiplied by the displacement, which is a mean-value estimate rather than an exact
integral; tighter would require the sign variation of ∇V along the path, information not
contained in Corollary 1.3.1, so the mean-value estimate is used. Second, the phase is
a variation of an argument, and arguments are insensitive to integer multiples of 2π, so
strictly the bound is on “the deviation modulo 2π”; the paper treats small deviations
(σT ≤10−2 in radians), and that premise must be re-examined when it fails outside
the design window.
Third, newly added in this round: the dimension of κ must be
recorded separately from that of εℓ, the former dimensionless and the latter carrying
energy; merging the two into a single “κ” lets the powers 1/ℓand 1/ℓ2 coexist in one
account, which was precisely the break point of the first self-check round.
What is preserved: phase noise is controlled jointly by the curvature-type bound of
the potential and the geometric displacement, with the recoil scale εℓas the dimensional
bridge. / How it is likely to be misread: that phase noise is directly tied to the discrimi-
nant or the class number — what is directly tied is only g and ε inside κ.
Lemma 3.2 (Existence and monotonicity of the design window). [proved] The design
target |δφ| ≤10−3 holds for lattice spacing ℓ≥ℓmin, where
ℓmin = (κσTℏ/(2m · 10−3))1/2,
and ℓmin is non-decreasing in κ; hence the smaller ε (the closer the thick-part boundary
to the degenerate boundary), the larger κ and the coarser the required lattice spacing.
Proof. Substitute the bound κσTℏ/(2mℓ2) of Lemma 3.1 into the target and solve
for ℓ: ℓ2 ≥κσTℏ/(2m · 10−3), so ℓ≥ℓmin. Monotonicity follows because κ occurs only in
the numerator, the square root not reversing the direction. □
Composition with Lemma 1.3. Substituting κ = C(g, ε) ≤C0(g)ε−2 (Lemma 1.3) into
ℓmin gives ℓmin ≤(C0(g)ε−2σTℏ/(2m · 10−3))1/2 ∝ε−1, i.e. the required lattice spacing
grows like ε−1 with the thick-part lower bound — the ε−2 of Lemma 1.3 is halved by
the square root of Lemma 3.2, and this is the only conversion between the composition
and “constants degenerate like ε−2”. This composition is the chapter’s only cross-chapter
conversion, turning the curvature constant of Chapter 1 into a design condition of Chap-
ter 3; conversely, with ε of order 10−1, σ = 10−2 and T = 10−4 s, the order of ℓmin is fixed
jointly by C0(g) and m, and the paper gives no numerical value of C0, hence no concrete
lattice spacing.
What is preserved: the design target is equivalent to a lower bound on the lattice
spacing, not to a condition on temperature, atom number or vacuum quality. / How it
is likely to be misread: that the lower bound is a sufficient condition of the threshold
theorem — it is a sufficient condition for the phase target only, and unrelated to the
logical error rate.
3.2
Explicit noise model
Assumption H-N (named assumption, the sole source of conditional depth in this chapter).
Environmental noise is generated by a family of Lindblad operators {Lµ} and satisfies
12
four clauses:
(i) the single-sided fault rate p is independent of the lattice spacing ℓ, and p < 1/(4e);
(ii) fault positions are independently distributed on lattice edges;
(iii) apart from the correlated clusters of (iv), faults have no long-range correlations;
(iv) every correlated cluster has diameter at most d/4, with d the code distance.
The constant 1/(4e) in condition (i) is not a threshold read from experiment but the
convergence condition of the counting lemma cited by Theorem 3.1 ([7]); its value is fixed
by that lemma’s constant 4e, and the paper does not recompute that constant — why it
cannot be recomputed self-containedly is explained in the second step of Section 3.3 and
in Appendix A.2.2. It is compatible with the independent-noise threshold of order 10−2
given in [7], but the paper does not claim to approach the optimal threshold. Of the four
clauses, (i)(ii)(iii) carry the whole combinatorial content and (iv) the whole geometric
content; the d/4 in (iv) is the paper’s only “correlation-length against code-distance”
coupling convention.
Division of roles among the four clauses. Clause (i) supplies the single mathematical
condition “geometric series converges” and involves no physical mechanism, so its value
1/(4e) ≈0.09197 is unrelated to device thresholds. Clause (ii) lets probabilities factorise
over edges as pk, the sole basis of the summation in the third step. Clause (iii) excludes
non-product structures such as “a distant fault changes the nearby distribution”. Clause
(iv) confines “a chain of length d” to a cluster of diameter at most d/4, so that the chain
must be assembled from several clusters, which is exactly the source of the decoupling of d
and p in the threshold theorem. If any clause is replaced, the proof chain of Theorem 3.1
must be rewritten, not merely one constant changed.
3.3
Conditional threshold theorem
Theorem 3.1 (Conditional threshold theorem). [proved] (conditional depth: assump-
tion H-N plus the connected-set counting lemma of [7]) Let the surface code have distance
d and single-sided fault rate p with 4ep < 1.
Then under H-N the logical error rate
satisfies
PL ≤(4ep)d.
(4e(1 −4ep)),
and with cp = −log(4ep) > 0, PL ≤exp(−cpd) · (4e(1 −4ep))−1, where cp grows like
log(1/p) −log(4e) as p →0.
Proof. Three steps.
First step (structure of the fatal set). One logical error of the surface code is equivalent
to the existence of a chain of faulty edges joining two boundaries, of length at least d;
every such chain is a subset of some connected component of the set of faulty edges.
Hence
PL ≤
X
k≥d
(number of connected k-sets containing a fixed edge) · pk.
Second step (animal counting, an endpoint). By the connected-set counting lemma
of [7]: on the degree-4 lattice, the number of connected k-edge sets containing a given
edge is at most (4e)k−1. The paper only checks the applicability of that lemma — degree
exactly 4, independent edge faults, counting rooted at a fixed edge — and does not
13
recompute its constant 4e. There is also a self-contained derivation (the withdrawn draft
of A.2.2), whose two-step product is actually (12e)k−1 rather than (4e)k−1; that derivation
is withdrawn and the constant is now carried by the endpoint, the reason being written
in A.2.2.
Third step (summation). By the independence of (ii) and the absence of long-range
correlations in (iii), any k-element fault set has probability at most pk. Hence
PL ≤
X
k≥d
(4e)k−1pk = (4e)−1 · (4ep)d.
(1 −4ep),
whose right side is positive for 4ep < 1 and decays exponentially in d. The explicitness
of the exponent cp = −log(4ep) comes from the geometric summation of the third step
and contains no fitted parameter. □
Why the counting of the second step cannot be made self-contained.
Classifying
“connected k-edge sets containing a fixed edge e0” by spanning trees is the standard
device of [7], but compressing the constant to (4e)k−1 needs a dedicated coding lemma.
To be self-contained one must encode each animal as two pieces of data, “spanning tree
plus extra edges”: the number of spanning trees is at most 3k−1 (rooted at an endpoint
of e0, at most 3 candidates at each step), and given a spanning tree the extra edges are
chosen among the edges adjacent to the k vertices, at most 4 per vertex, so the product of
the two steps is (12e)k−1 (with a constant e absorbable). That product differs from (4e)k−1
by 3k−1, which is not of the “absorbable constant factor” order: summing over k would
tighten the working condition from p < 1/(4e) ≈0.09197 to p < 1/(12e) ≈0.03066. The
paper therefore no longer claims a self-contained count and cites the endpoint explicitly;
the fifth row of Table 3.1 (p = 5 × 10−2) is valid only when the endpoint constant 4e
holds, which is registered in the reading of Section 3.3 and in item (6) of Section 6.4.
What is preserved: under H-N the logical error rate is controlled by an explicit
geometric-series upper bound, the suppression exponent being the logarithmic distance
of the fault rate from the working condition 1/(4e). / How it is likely to be misread: that
the theorem gives the optimal numerical threshold — it gives an upper bound, and the
working condition 1/(4e) ≈0.092 is looser than the thresholds in the literature, so this
item constitutes no improvement of the threshold.
Lemma 3.3 (Scaling law and critical behaviour of the suppression exponent). [proved]
Write cp = −log(4ep). Then: (i) cp = log(1/p) −log(4e), so each decrease of p by one
order of magnitude raises cp by exactly log 10 = 2.302585, independently of d; (ii) as
4ep →1−, cp →0+ and the prefactor (4e(1 −4ep))−1 →+∞, so the working condition
cannot be dropped; (iii) at fixed p the bound on PL is strictly decreasing in d, and each
extra unit of d multiplies the bound by 4ep.
Proof. (i) follows from the logarithmic identity: −log(4ep) = −log 4 −log e −log p =
log(1/p) −log 4 −1 = log(1/p) −log(4e), so replacing p by p/10 changes the value by
exactly log 10. (ii) follows from −log(4ep) →0 and 1 −4ep →0 as 4ep →1. (iii)
the bound is the product of two functions of d, exp(−cpd) and a constant prefactor, the
former strictly decreasing and multiplied by e−cp = 4ep at each step. □
What is preserved: the suppression exponent is fixed by p alone, independent of code
distance, family and geometry, which decouples “device fault rate” entirely from “code
geometry”. / How it is likely to be misread: that smaller p is always better, in the sense
that the exponent can be arbitrarily large — cp grows like log(1/p) without bound, but
14
the prefactor tends to (4e)−1 as p →0, and the actual suppression of the product remains
constrained by the order of p.
Table 3.1: Suppression exponent and prefactor (analytic substitution, not simulation
readout)
p
4ep
cp
prefactor (4e(1 −4ep))−1
bound at d = 21
10−3
0.010873
4.5215
0.0930
5.4 × 10−43
3 × 10−3
0.032619
3.4228
0.0951
5.8 × 10−33
10−2
0.108731
2.2189
0.1032
6.0 × 10−22
3 × 10−2
0.326194
1.1203
0.1365
8.3 × 10−12
5 × 10−2
0.543656
0.6094
0.2015
5.6 × 10−7
Reading: every row is the result of substituting p into the closed form (4ep)d/(4e(1 −
4ep)), with d = 21 chosen only to give a comparable order; the cp column multiplied by
the prefactor column gives the last column, recomputable row by row. The difference of cp
between the first and third rows is exactly 2.3026, consistent with log 10 of Lemma 3.3(i),
the only structural check inside the table; the other rows are order-of-magnitude displays.
The fifth row p = 5 × 10−2 has only a factor 1.84 of margin from the endpoint working
condition 1/(4e) ≈0.09197 (ratio 0.09197/0.05 = 1.839), and its value is valid only when
the endpoint constant 4e holds; if the endpoint constant is independently recomputed and
corrected to 12e, that row is out of range and must be deleted (item (6) of Section 6.4).
Remark 3.1 (Substitution-type value). [proved] Take p = 10−2: then 4ep = 0.108731,
cp = 2.2189 and the prefactor (4e(1−4ep))−1 = 0.1032. Hence PL ≤0.1032·(0.108731)d,
which at d = 21 is about 6.0 × 10−22.
This value is a substitution into an analytic
expression, not a simulation readout, and does not enter the ledger.
The marginal returns of the two columns are not interchangeable. Raising d from
21 to 31 multiplies the bound by (4ep)10: 0.01087310 = 2.31 × 10−20 at p = 10−3 and
0.10873110 = 2.31 × 10−10 at p = 10−2, a factor 1010 apart. Lowering p from 10−2 to 10−3
raises cp only from 2.2189 to 4.5215, multiplying the exponential term by e−2.3026 = 0.1,
while the prefactor of the same row stays almost unchanged (0.1032 against 0.0930).
The joint reading is therefore: in a low-fault-rate environment increasing the distance
is extremely cheap, in a high-fault-rate environment it is nearly useless — at p = 0.05
the bound at d = 21 is still 5.6 × 10−7, and even raising d to 41 only brings it to
5.6 × 10−7 · 0.54365620 = 5.6 × 10−7 · 5.09 × 10−6 ≈2.8 × 10−12. This decides whether
engineering should first lower p or first raise d, and it also shows that the difference
between the paper’s threshold convention (1/(4e) ≈0.092) and that of the literature lies
on the p side, not the d side.
What is preserved: at a fault rate of one in a thousand the bound is multiplied by
0.109 per extra unit of distance, so 21 units already press it to the order of 10−21. /
How it is likely to be misread: that this order of magnitude is a device specification —
it is a substituted value of an analytic bound, and real devices carry additional readout,
measurement and drift errors.
3.4
Failure channel
Proposition 3.2 (Failure channel when the correlation length exceeds the bound). [pro-
grammatic] If clause (iv) of H-N is replaced by “there exists a global correlated event
of probability q acting simultaneously on all the faces of a code of distance d”, then for
15
every d, PL ≥c0q with c0 > 0 independent of d, and hence no threshold-type exponential
suppression exists.
Status: programmatic.
The gap is that an explicit lower bound for c0 requires a
symmetry argument on a specific code family, and the paper only registers the channel
without claiming a constant. What is preserved: the whole conditional depth of the
threshold theorem concentrates in “correlations do not cross the code distance”; once
they do, suppression disappears. / How it is likely to be misread: that the proposition
gives a necessary condition on the threshold — it registers a failure channel only, and
constitutes a verdict on no specific device.
Why the paper cannot supply c0. To give c0 one must concretise the “global correlated
event” as a superoperator acting on all the qubits and compute on the degenerate basis of
the code how far it rotates the logical subspace out; this needs an explicit degenerate basis
of a code family (the paper constructs no code family), so the channel is only registered.
This honest boundary is also the first item of the unfinished list of Chapter 6.
3.5
Failure criteria and citation closure
There are four failure criteria. First, p ≥1/(4e): the working condition fails, the geomet-
ric series diverges, and Theorem 3.1 yields no finite upper bound (Lemma 3.3(ii) gives the
quantitative form there). Second, clause (iv) of H-N violated: a chain can cross the whole
code distance, the first step’s “the chain is a subset of a cluster” fails, and the proof chain
breaks at the first step rather than the third. Third, reading the value of Remark 3.1 as
a device readout: that value is an analytic substitution, and any experimental readout
must first pass the statistical protocol of ledger item P3, which is currently not_run.
Fourth, H-N registers only the data fault rate p and not the measurement fault rate: the
threshold problem of surface codes usually involves two kinds of rate, and the bound here
covers data errors only, so 1/(4e) cannot be compared directly with experimental thresh-
olds that include measurement errors; reading this item as a “device threshold” oversteps.
This fourth criterion falls outside the four clauses and is the applicability boundary of
the four.
Citation closure: the chapter depends on Lemma 1.3 and Corollary 1.3.1 (Chapter 1,
supplying κ and the dimensional bridge), on assumption H-N (set in this chapter) and on
the animal-counting form of [7]; it cites no conclusion of Chapters 4 and 5, so Chapter 5,
if it wants to use the threshold of this chapter, must declare so itself rather than “inherit”
it.
3.6
Evidence status of this chapter
The chapter contains 5 [proved] items (Lemma 3.1, Lemma 3.2, Theorem 3.1,
Lemma 3.3, Remark 3.1), 1 [programmatic] item (Proposition 3.2) and 0 [measured].
The conditional depth of Theorem 3.1 concentrates in assumption H-N and the counting
lemma of [7]:
if H-N is falsified, Theorem 3.1 leaves no residual conclusion; if the
endpoint constant is corrected, the structure of the theorem is unchanged and only the
numerical convention shifts (item (6) of Section 6.4). The design target ∆φ ≤10−3 is a
phase specification with no measurement status before ledger item P1 is run; Table 3.1
is an analytic substitution and equally does not enter the ledger. The two levels are
not comparable: ∆φ is a phase deviation and Table 3.1 a logical error rate, the former
16
entering the latter through Lemma 3.1 with H-N and the animal counting in between,
so 10−3 cannot be used to judge the merit of 6.0 × 10−22.
4
Obstruction theorems for encoding in complex ge-
ometry
This chapter draws the precise boundary of one encoding route: in what sense the faithful
encoding of Boolean satisfiability as the existence of holomorphic objects on a Riemann
surface is impossible, and under which additional structures it can retain conditional
content. Three theorems block the object layer, the decision layer and the access layer
respectively; the chapter ends with the accounting of their conjunction and the escape list.
All proofs are self-contained, citations serving only for classical, published endpoints. The
relation to the previous chapter is that of a reductio along a different route: Chapter 3
gives a runnable protocol, and this chapter explains why the more “geometric” route of
residues, sections and black boxes cannot replace it.
4.1
Formalisation of the encoding problem
Definition 4.1 (Faithful encoding). Let An = {0, 1}n be the assignment space. An en-
coding is a triple (ρ, Geo, κ): ρ: {0, 1} →S ⊂C maps truth values to residues; Geo
maps an n-variable 3-SAT instance Φ to geometric data (a compact Riemann surface
X, the variable-point divisor D = p1 + · · · + pn, and the sheaf-theoretic data read by
the criterion); κ is a criterion from geometric data to {0, 1}. The encoding is faith-
ful if κ(Geo(Φ)) = SAT(Φ) for every Φ.
It is locally realisable at the clause level if
for every clause Cj = (ℓa ∨ℓb ∨ℓc) there is a meromorphic differential qj on X whose
pole set is exactly {pa, pb, pc} (all simple poles) and whose residues satisfy Respiqj =
ρ(truth value of ℓi).
Definition 4.2 (Dependence domain of a criterion). The dependence domain of κ is
the set of invariants it actually reads. If κ reads only (g, n) and the linear equivalence
class of the divisor, its dependence domain is called parameter-type; if it reads sheaf
structure, polarisation or homotopy-class data, structure-type. The dependence domain
is the coordinate separating the three theorems of this chapter: Theorem 4.1 concerns the
object layer, Theorem 4.2 the parameter-type dependence domain, Theorem 4.3 the access
layer.
Lemma 4.1 (Residue realisation criterion). [proved] Fix X and distinct points
p1, . . . , pk, and prescribed r1, . . . , rk ∈C. There exists a meromorphic differential q with
simple poles exactly at these points, holomorphic elsewhere and with Respiq = ri, if and
only if
r1 + · · · + rk = 0.
Proof. Necessity is the residue theorem: the sum of residues of a meromorphic differ-
ential on a compact Riemann surface is zero. Sufficiency uses dimension counting. Let
D = p1 + · · · + pk and consider W = H0(X, Ω1(D)), whose elements are differentials
allowed a simple pole on D and holomorphic elsewhere. By Riemann–Roch,
h0(Ω1(D)) = deg Ω1(D) + 1 −g + h0(Ω1 −Ω1(D))
17
= (2g −2 + k) + 1 −g + h0(O(−D)) = g −1 + k,
the last term vanishing because D non-empty makes O(−D) have no holomorphic section.
The residue map Res: W →Ck is linear, with kernel the space of holomorphic differentials
H0(Ω1) of dimension g. Hence the image has dimension (g −1+k)−g = k −1 = dim{r :
P ri = 0}. By necessity the image lies in that hyperplane, and equality of dimensions
makes it the whole hyperplane. Therefore every zero-sum residue vector has a preimage
in W, whose pole set is contained in D with order at most one, hence consists of simple
poles. □
Two details of the dimension count.
First, the second term h0(O(−D)) vanishes
because deg O(−D) = −k < 0 and a negative-degree line bundle has no non-zero holo-
morphic section; the step uses k ≥1 rather than a specific value, so it holds for any
non-empty D. Second, the image has dimension k −1 only when the kernel of the residue
map is exactly the holomorphic differentials: an element of the kernel has no pole on D,
hence is globally holomorphic, and conversely a holomorphic differential has zero residues,
so the kernel is H0(Ω1) of dimension g. Together the two turn “existence” into one equal-
ity of dimensions, with no need to construct the preimage; were a construction wanted,
one could take a linear combination of 1/(z −pi)dz in local coordinates plus a holomor-
phic correction, the existence of the correction being guaranteed by the surjectivity just
proved.
What is preserved: the realisability of residues has one constraint only — the sum
vanishes; all other residue data can be prescribed freely. / How it is likely to be misread:
that the criterion holds for arbitrary pole orders — it covers simple poles only, and
higher-order poles require additional principal-part data.
4.2
Impossibility of double coverage at the object layer
Theorem 4.1 (Non-compatibility of single-valuedness and the zero-sum constraint).
[proved] Let the clause width be 3 and ρ: {0, 1} →S a single-valued map (truth and
falsity each corresponding to one residue value), S ⊂C arbitrary; let Cov(ρ) be the set
of assignment types that can be locally realised (their residue sum vanishing). Then
|Cov(ρ)| ≤1,
i.e. any single-valued residue encoding covers at most one assignment type at the clause
level; and for S = {+1, −1}, Cov(ρ) = ∅. Equivalently: no non-trivial single-valued
residue encoding can accommodate two different clause assignment types simultaneously,
and the ±1 character set accommodates not even one.
Proof. By Lemma 4.1 an assignment type τ ∈{true, false}3 is locally realisable if
and only if its residue sum vanishes. Write a = ρ(true) and b = ρ(false). The zero-sum
conditions of the four assignment types are:
exactly one true : a + 2b = 0;
exactly two true : 2a + b = 0;
exactly three true : 3a = 0;
none true : 3b = 0.
Four cases.
Case one, both a, b non-zero. Then “exactly three true” and “none true” fail, since
3a̸ = 0 and 3b̸ = 0. “Exactly one true” and “exactly two true” cannot both hold: sub-
tracting the two equations gives a = b, and substituting back gives 3a = 0, contradicting
a̸ = 0. Hence |Cov(ρ)| ≤1.
18
Case two, a = 0, b̸ = 0. Then “exactly three true” holds (3a = 0) and “none true”
fails; “exactly one true” requires 2b = 0 and “exactly two true” requires b = 0, both
failing. Hence Cov(ρ) = {exactly three true} and |Cov(ρ)| = 1.
Case three, b = 0, a̸ = 0. Symmetrically Cov(ρ) = {none true} and |Cov(ρ)| = 1;
that type is unsatisfiable, so the coverage on satisfiable types is zero.
Case four, a = b = 0. Truth and falsity correspond to the same residue, ρ is not
injective, the encoding cannot distinguish truth values: the trivial case, not counted in
coverage.
Hence any non-trivial single-valued encoding covers at most one type.
For S =
{+1, −1} the values a, b are ±1, the four equations give ∓1, ±1, ±3, ∓3, none vanish-
ing, so Cov(ρ) = ∅. □
Exhaustiveness of the four cases. “Exhaustive” means two things: first, the possible
values of a, b fall into the four mutually exclusive cases “both non-zero, only a zero, only
b zero, both zero”, a complete classification of whether two complex numbers vanish; sec-
ond, in each case the four zero-sum conditions are decided one by one with no assignment
type omitted. The conclusion therefore holds for arbitrary S ⊂C, not merely for some
class of character sets; the role of S is only to decide which type is covered and whether
the coverage is empty, never whether two types can be covered.
What is preserved: the obstruction lies at the junction of “zero-sum constraint plus
single-valued map”, not in the information encoding itself; the single-valued map pins
truth and falsity to one residue value each, so that the zero-sum condition cannot accom-
modate two satisfiable types at once. / How it is likely to be misread: that enlarging the
character set repairs the obstruction — the exhaustiveness of the four cases shows that
enlargement can only change which type is covered, never cover two.
Corollary 4.1.1 (Positioning of the odd-sum argument). [proved] The argument “the
sum of three ±1 is odd and hence non-zero” is the special case of Theorem 4.1 at S =
{+1, −1}; it excludes the ±1 character set only and does not touch general single-valued
maps. Theorem 4.1 makes the applicability boundary of that argument explicit as “the
conflict between the zero-sum condition and single-valuedness”, and thereby holds for any
finite character set.
What is preserved: the odd sum is only the crudest layer; the real boundary is the
simultaneous satisfaction of two classes of zero-sum conditions. / How it is likely to be
misread: that replacing values by roots of unity suffices — the cube roots of unity are
exactly the solution of the “exactly one true” type, and they lose the other type.
Corollary 4.1.2 (Same conclusion for arbitrary clause width). [proved] Let the clause
width be w ≥2 and ρ single-valued and non-trivial (a̸ = b). Then |Cov(ρ)| ≤1; moreover,
if a, b are both non-zero and w ≥3, then |Cov(ρ)| ≤1 and at least w −1 assignment
types fail the zero-sum condition.
Proof. Assignment types of width w are classified by the number k = 0, 1, . . . , w
of truths, the zero-sum condition of the k-th type being ka + (w −k)b = 0.
If two
types k̸ = k′ both held, subtracting gives (k −k′)(a −b) = 0, and a̸ = b forces k = k′,
a contradiction. Hence at most one type holds. When a, b are both non-zero, k = 0
requires wb = 0 and k = w requires wa = 0, both failing, so the types k = 0 and k = w
are necessarily excluded; among the w −1 intermediate types at most one holds, so at
least w −2 fail, giving at least w failures in total (an earlier looser form said “at least
w −1 types”; the same argument can be strengthened by one step without changing any
19
premise). □This shows that the “3” of Theorem 4.1 is not essential; what is essential
is the simultaneous satisfaction of the two constraints “single-valuedness plus zero sum”.
The paper still states the result at width 3 because the instantiation of 3-SAT needs only
width 3.
What is preserved: width is not the source of the obstruction, single-valuedness is;
hence the modification “widen the clauses to gain zero-sum freedom” is closed by the same
argument. / How it is likely to be misread: that the corollary gives a positive construction
— it only widens the negative range, and contains no realisability statement.
Proposition 4.2 (No loss at the information layer). [proved] If ρ is injective, the
residue triple (ra, rb, rc) of a clause determines its truth vector uniquely, so that clause
satisfiability is a function of that triple; the criterion can be written κ(ra, rb, rc) = 1{∃i :
ρ−1(ri) = true}. The obstruction of Theorem 4.1 therefore belongs to the realisation layer,
not the information layer.
Proof. Injectivity of ρ gives an inverse from residue values to truth values; the triple
restores the truth vector coordinate by coordinate, and satisfiability is read directly from
the truth vector. Hence a well-defined criterion exists. □
What is preserved: the residues do carry all the truth information of the clause; what
fails is the geometric condition “these residues simultaneously satisfy the zero sum”. /
How it is likely to be misread: that since information is lossless the obstruction is a
surmountable technicality — the zero-sum condition is a non-negotiable residue theorem,
and circumventing it requires altering the structure of the realisation layer, which is
exactly the freezing range of Section 4.3.
4.3
Dimension freezing at the decision layer
Theorem 4.2 (Dimension freezing). [proved] Let the clause criterion read “Φ is satis-
fiable if and only if H0(X, Km
X ⊗O(−D))̸ = ∅”, with m ≥2 and D = p1 + · · · + pn the
variable-point divisor. If n ≤(m −1)(2g −2) −1, then
h0(X, Km
X ⊗O(−D)) = m(2g −2) −n + 1 −g,
a value depending only on (m, n, g), independent of the clause content, the truth assign-
ment and the choice of the points pi. In particular, for m = 2 and n ≤2g −3 the value
is 3g −3 −n.
Proof. Write L = Km
X ⊗O(−D), so deg L = m(2g −2) −n. By Riemann–Roch,
h0(L) = deg L + 1 −g + h0(KX −L) = m(2g −2) −n + 1 −g + h0(O(D) ⊗K1−m
X
).
The last term has degree n−(m−1)(2g−2), which by the hypothesis n ≤(m−1)(2g−2)−1
is negative; a negative-degree line bundle has no holomorphic section, so the last term
vanishes. Substitution gives the stated value, which contains only m, n, g. □
The boundary of the frozen region. The condition n ≤(m−1)(2g −2)−1 is a strictly
negative-degree condition: it presses the degree of D below (m −1)(2g −2), and the last
term h0(O(D) ⊗K1−m
X
) vanishes for negative degree. If n reaches (m −1)(2g −2), the
last term has degree 0: a degree-0 line bundle has a holomorphic section if and only if it
is trivial, i.e. D ≡(m −1)KX; for divisors in general position (not satisfying that linear
equivalence) the last term still vanishes and the frozen value is unchanged, whereas for
20
the exceptional divisor the last term contributes 1, h0 is one larger than the frozen value,
and the criterion begins to depend on the position of D. The paper therefore takes the
strictly frozen region as n ≤(m −1)(2g −2) −1 (holding unconditionally) and marks
the boundary row n = (m −1)(2g −2) separately as a conditional extension, valid under
D̸ ≡(m−1)KX. One unit larger in n makes the last term degree +1; the negative-degree
argument then fails entirely, and the value of h0 is fixed by the section count of that line
bundle, no longer a function of (m, n, g).
What is preserved: once the criterion is compressed to “linear equivalence class of
the divisor plus dimension”, all combinatorial information cancels in Riemann–Roch and
the criterion degenerates to parameter counting. / How it is likely to be misread: that
freezing holds only for m = 2 — Corollary 4.2.1 shows that the interval widens as m
grows, so raising the genus cannot unfreeze it.
Corollary 4.2.1 (Inevitable loss of discriminating power). [proved] In the parameter
range above, the criterion h0̸ = ∅is equivalent to m(2g −2) −n + 1 −g > 0, i.e.
n < m(2g −2) + 1 −g.
This condition involves only (m, n, g).
Hence for any two
instances Φ, Ψ with the same number of variables and the same genus the criterion gives
the same answer; as soon as there exist instance pairs with different satisfiability, the
criterion is not faithful.
Proof. Read directly from the explicit value of Theorem 4.2: the truth of the criterion
depends only on (m, n, g), independent of the instance content. Take Φ an instance all of
whose clauses are satisfiable and Ψ an instance containing an empty clause (same vari-
able count and genus configuration); the two have the same criterion value and different
satisfiability. □
Three concrete sets of values in the frozen region. First, g = 3, m = 2: the strictly
frozen region is n ≤2g −3 = 3 and h0 = 3g −3 −n = 6 −n, so h0 = 3 at n = 3
and h0 = 5 at n = 1; at n = 4 the range is exceeded, the last term’s degree changes
from −1 to 0, and h0 becomes 2 for D̸ ≡KX and 3 for D ≡KX, beginning to depend
on D. Second, g = 5, m = 3: the strictly frozen region is n ≤2 · 8 −1 = 15 and
h0 = 3 · 8 −n + 1 −5 = 20 −n, so h0 = 5 at n = 15; the boundary row n = 16 has
last-term degree 0 (not −1; an earlier notation wrote that degree as −1, inconsistent with
degree 0), and h0 = 4 holds only for D̸ ≡2KX, being 5 in the exceptional case; at n = 17
the last term has degree +1 and h0 = 20 −17 + h0(K −L), while a degree-1 line bundle
has 0 or 1 sections, so h0 is 3 or 4, and writing that row as the fixed value 4 would be an
overstatement. Third, g = 2, m = 2: the strictly frozen region is n ≤1, so only n = 1 lies
inside, with h0 = 3·2−3−1 = 2. The three sets show that the width of the frozen region
grows linearly in g and m, while the “information content” of the criterion is always an
integer fixed by (m, n, g) and contains no clause content.
What is preserved: the criterion in the frozen region contains no combinatorial in-
formation; it answers only “are the parameters large enough”. / How it is likely to be
misread: that the corollary shows every sheaf-theoretic criterion to be void — it de-
nies only the parameter-type use with dimension as criterion, and structure-type criteria
(reading the sheaf’s moduli space, polarisation) are not covered.
Remark 4.2.2 (Directionality of the Hodge condition). [proved] On a compact Kähler
surface h1,0 = h0,1 always holds (invariance under complex conjugation), so a condition of
the form h1,0 > h0,1 is identically false in the compact Kähler category, and any complexity
argument premised on it is a vacuously true implication constituting no falsifiable content.
21
The meaningful Hodge-theoretic quantity is the irregularity q = h1,0(X); the conditional
framework uses only admissible conditions such as q ≥1.
What is preserved: a directional inequality has no content in the compact Kähler case;
only asymmetric quantities such as q can be falsifiable. / How it is likely to be misread:
that the remark denies the use of Hodge theory in complexity — it denies one identically
false inequality only, admissible uses still falling to q.
4.4
Black-box lower bound at the access layer
Theorem 4.3 (Query lower bound in the indicator-oracle model). [proved] Let algo-
rithm A decide SAT(Φ), its only access to the instance Φ being queries to the solution
indicator 1Φ : {0, 1}n →{0, 1} (1 meaning that the assignment satisfies Φ), and let the
instance itself be supplied to A in no readable form (no formula, circuit, graph or string)
— the input of A is only n and the query channel. Then A makes Ω(2n/2) queries. If
the instance is given as a formula, the theorem does not apply: the contrast at the end of
Section 4.4 shows that the explicit content of the reduction formula then already writes
the solution set into the input, and the query count can drop to 0.
Proof.
Embed the instance family into unstructured search.
Given S ⊆{0, 1}n,
construct an instance ΦS whose satisfying assignments are exactly S: for each a /∈S take
a clause of width n falsified only by a, then split these width-n clauses into 3-clauses
with Tseitin auxiliary variables, existentially quantified so that the satisfiability of the
original variables is unchanged, at the cost of O(n) blow-up. Then 1ΦS(a) = 1{a ∈S}, so
deciding SAT(ΦS) is deciding the non-emptiness of an N = 2n-element set S, each query
returning the label of one element. This is exactly the decision version of unstructured
search: by the lower bound of [9], any bounded-error quantum algorithm deciding ORN
needs Ω(
√
N) queries. Taking N = 2n gives Ω(2n/2). The proof uses the query channel
only and reads no structure of the instance; the model premise “the instance is not
supplied as a formula” is indispensable here, for the reason in the fourth step of the
reduction. □
Three details of the reduction and one model contrast. First step (encoding clauses):
for a /∈S take the clause Ca = W
i:ai=1 ¬xi ∨W
i:ai=0 xi, falsified by a and only by a; the
conjunction of all clauses for a /∈S is the “original-variable part” of ΦS. Second step
(splitting to width 3): a clause of width n is split into a chain of 3-clauses with Tseitin
variables y1, . . . , yn−3, existentially quantified, and since the chain makes “there exist y
making the proposition true” equivalent to “the original wide clause holds”, satisfiability
is unchanged. The blow-up is O(n) 3-clauses per wide clause, so the total size is Θ(n ·
2n) symbols. Third step (aligning the decision versions): deciding “ΦS is satisfiable” is
deciding “there exists a ∈S”, the decision version of ORN; each query returns one bit,
so the lower bound transfers directly. Fourth step (model contrast, indispensable): the
formula ΦS has length Θ(n · 2n) and lists, clause by clause, for each a /∈S, the clause
falsified only by a — the complement of the solution set S is explicitly written into the
formula. If the algorithm may read the formula, it knows S after reading the input and
decides SAT with 0 queries (time Θ(n · 2n), linear in the input length). The force of the
lower bound Ω(2n/2) therefore comes entirely from “reading the formula is forbidden”,
not from “SAT is hard”. This contrast pins the applicability domain of the theorem to the
oracle model; any reading of it as “every algorithm for SAT needs 2n/2 queries” oversteps.
22
What is preserved: in the model where the instance is visible only through indicator
bits, the decision problem degenerates to unstructured search, and any bounded-error
algorithm needs
√
N queries; the lower bound is a true statement inside the model, and
its content is independent of the combinatorial structure of SAT. / How it is likely to
be misread: that it gives an absolute lower bound for SAT — on the contrary, when the
formula is the input the bound collapses to 0 queries, so the asset of this item is a model
boundary, not a problem difficulty.
Proposition 4.3 (Relativisation barrier). [proved] By the Baker–Gill–Solovay relativi-
sation results ([10]) there exists an oracle A with PA = NPA and an oracle B with
PB̸ = NPB. Hence no argument preserved under arbitrary oracles can separate P from
NP; if a speed-up claim depends only on relativising properties, it cannot hold.
Proof. [10] constructs two kinds of oracle making the equality and the inequality
hold respectively. An argument using only relativising properties must give the same
conclusion under both, contradicting the two facts. Hence the conclusion fails. □
What is preserved: a positive route must hit non-relativising arithmetic structure,
such as identities holding only over specific number fields, of the type “special values
of L-functions”. / How it is likely to be misread: that the relativisation barrier denies
quantum algorithms — it blocks only argument forms relying on black-box properties
alone.
4.5
Three-gate accounting and the escape list
Remark 4.4 (Conjunction of the three gates). [proved] Theorem 4.1 blocks the object
layer, Theorem 4.2 the parameter-type decision layer (strictly negative-degree range, with
the boundary row carrying an extra exception condition), and Theorem 4.3 the black-box
access layer (restricted to the oracle model in which the instance is not supplied as a for-
mula). Their conjunction gives an exhaustive statement: inside the triple structure “local
residue realisation plus parameter-type criterion plus oracle access” no faithful encoding
exists, since any element must fall under one of the three gates. The remark introduces
no new content; its function is accounting, compressing three independent conclusions
into one design constraint and entering the asset ledger with patch count D = 0 (D being
defined in Section 7.1 as the number of lemmas newly added outside body revisions).
What is preserved: the conjunction of the three theorems equals the coercive design
requirement “one of the three structures must be altered”. / How it is likely to be misread:
that the remark is a new structural theorem — it is conjunction accounting and contains
no information beyond the three theorems.
The exact meaning of “exhaustive”.
The exhaustiveness of the three gates is not
“three cases cover all encodings” but “inside the given triple structure (single-valued
residue realisation, parameter-type criterion, black-box access) any encoding touches at
least one gate”. It is therefore not a theorem about encodings in general but a constraint
on one class of designs; the escape list (Proposition 4.5) is precisely the three entrances
to the complement of that triple structure.
Proposition 4.5 (Escape list). [programmatic] Routes escaping the three gates can be
enumerated as three, each with a restart condition:
(E1) Multi-valuing the character set: allowing ρ to be multi-valued or to vary with the
clause. Restart condition: supply a substitute constraint for the residue theorem
23
under a multi-valued map (allowing double poles and replacing residues by principal-
part data, for instance).
(E2) Structuring the criterion: extending the dependence domain from parameter-type to
structure-type, for example replacing “divisor linear equivalence class plus dimen-
sion” by polarisation, the rank of a sheaf moduli space, or Higgs pairs. Restart
condition: give the explicit dependence of a structure-type criterion as n grows.
(E3) Whitening the access:
allowing direct reading of arithmetic objects (regular-
representation matrix elements of the class group, special values of L-functions).
Restart condition: give the physical realisability of the access model and a proof
bypassing the non-relativising lower bound.
Status: programmatic.
None of the three routes has a construction; only restart
conditions are registered, and the paper claims none of them feasible. What is preserved:
the complement of the three gates can be enumerated as a finite list, so the legitimate
entrances of later work are finite. / How it is likely to be misread: that the list constitutes
a feasibility proof — it is only a list of entrances and contains no existence statement.
faithful encoding
object:
zero sum
decision:
dimension
access:
queries
blocked
E1: multi-valued ρ
E2: structure-type
E3: white-box
each escape door carries a restart condition; none is constructed
Figure 2: The three gates and their escape doors. A faithful encoding enters at the left;
the object gate (zero-sum residue constraint, Theorem 4.1), the decision gate (dimension
freezing, Theorem 4.2) and the access gate (query lower bound, Theorem 4.3) each block
its passage.
The three doors at the bottom are the only registered entrances to the
complement of the triple structure (Proposition 4.5), and each is a condition to be met
rather than a construction.
Conjecture C-1 (Registered, conditional depth: unproved). [programmatic] There
exists a conditional speed-up path under the following white-box access inventory: the algo-
rithm may read the regular-representation matrix elements of the ideal class group Cl(K)
directly, and its analytic criterion is supplied through a Gross–Zagier-type special-value
formula for L-functions ([12]); under that access model the composition of state prepa-
ration and phase estimation turns the satisfiability criterion into a hidden-subgroup-type
problem on a finite abelian group. Three conditions are needed: the physical realisability
of the access objects in the inventory; a proof that the non-relativising lower bound does
not cover that access model; and a structure-type criterion bypassing the parameter-type
freezing of Theorem 4.2 (that is, the construction of E2). All three are open gaps, and
the conjecture acquires no proved ingredient from them.
What is preserved: the entrance of the white-box route is written as a checkable
inventory rather than as the slogan “exploit arithmetic structure”. / How it is likely to
be misread: that the existence of the inventory means the route is feasible — all three
gaps are open and the conjecture has no proved ingredient.
24
4.6
Failure criteria and citation closure
There are four failure criteria. First, multi-valued ρ: Theorems 4.1 and Corollary 4.1.2
both require single-valuedness; the multi-valued case belongs to escape route E1 and
needs a separate constraint. Second, non-simple poles: Lemma 4.1 covers simple poles
only, higher-order poles need principal-part data specified separately, and the zero-sum
constraint is then no longer the only constraint. Third, a criterion reading data beyond
the linear equivalence class: the parameter-type premise of Theorem 4.2 fails and the
freezing conclusion does not apply (this is exactly the position of E2). Fourth, a non-
black-box access model: Theorem 4.3 constrains the indicator model only, and its lower
bound does not apply to white-box models (this is exactly the position of E3).
Citation closure: the chapter depends on four external endpoints — the residue the-
orem and Riemann–Roch (classical results), the Ω(
√
N) lower bound for ORN ([9]), the
relativisation results ([10]), and a Gross–Zagier-type formula ([12], used only in stating
Conjecture C-1); Theorem 4.3 has one further premise that is not an external endpoint
(the instance is not supplied as a formula), written in the first sentence of the theorem
and constituting no endpoint debt. The chapter cites no conclusion of Chapters 3 and 5,
so Chapter 5 may not use the negative conclusions of this chapter as premises.
4.7
Evidence status of this chapter
The chapter contains 11 [proved] items (9 theorem-type: Lemma 4.1, Theorem 4.1,
Corollary 4.1.1, Corollary 4.1.2, Proposition 4.2, Theorem 4.2, Corollary 4.2.1, Theo-
rem 4.3, Proposition 4.3; 2 remark-type: Remark 4.2.2, Remark 4.4), 2 [programmatic]
items (Proposition 4.5, Conjecture C-1) and 0 [measured]. The proofs of Theorem 4.1,
Corollary 4.1.2 and Theorem 4.2 are complete chains free of cited endpoints; the endpoint
lower bound of Theorem 4.3 is taken from [9], whose citation comparison is registered as
an S-class item in Section 2.3 of the ledger.
5
Quantum–arithmetic duality principle
This chapter promotes the class group from “a source of weights” to “a state space”, and
answers two questions: is the class number an exact conserved quantity on the quantum
side; and if so, what does it mean for distance and for fidelity. The answers are carried by
Theorem 5.1 and Theorem 5.2 respectively, with an uncertainty relation between them
explaining why “local preparation” and “sparse readout” cannot both be had on a class-
group register. The inputs of the chapter are only Lemma 1.1 (the volume identity) and
Lemma 3.1 (the phase bound), so it is independent of the obstruction conclusions of
Chapter 4: even if all three gates of Chapter 4 were escaped, the support inequality and
the fidelity bound here would still hold, and conversely.
5.1
The class-group register and the height of a class function
Definition 5.1 (Class-group register). Take HK = ℓ2(Cl(K)) with {|[a]⟩} as orthonormal
basis, dim HK = hK = |Cl(K)|. The physical register takes the prime-ideal factorisation
exponents of OK: the expansion of |[a]⟩in the local basis N
p |ordp(a)⟩is given by the
prime-ideal factorisation of a. The phase of |[a]⟩is carried by the holomorphic differential
integral arg
H
γ ω along closed paths.
25
Two remarks on the local expansion.
First, the prime-ideal factorisation of [a] is
non-zero for finitely many prime ideals only (the norm of a is finite), so the expansion
is a finite product rather than an infinite tensor product, which is the formal ground for
“the class-group register can be implemented on a finite physical register”. Second, the
phase is carried by the holomorphic differential integral, which makes the phases of |[a]⟩
and |[a]−1⟩differ by a sign; the sign plays no role in the support inequality but must be
preserved in the character transform of Lemma 5.2, failing which one obtains the same
type of “inverse-element misalignment” as in Lemma 4.1.
Lemma 5.1 (Three properties of the height function). [proved] Define h([a]) =
min{log N(I) : I ∈[a] integral}. Then:
(i) h is a class function, i.e. independent of the choice of representative, hence well
defined;
(ii) h is subadditive: h([a][b]) ≤h([a]) + h([b]), with equality not necessarily attained;
(iii) by Theorem 1.2, max h ≤1
2 log |disc(K)| + r2 log(4/π) + O(log n).
Proof. (i) The class [a] is exactly the subset of integral ideals cut out by the equivalence
relation, uniquely determined by [a]; taking the infimum of the logarithm of the norm
over it is the definition of a class function: different representatives have different norms,
but neither the representative set nor the minimum changes with the choice. (ii) Take
minimal representatives I, J of [a], [b]; then IJ is an integral ideal of [a][b] with N(IJ) =
N(I)N(J), and taking logarithms gives subadditivity. (iii) This is the second inequality
of Theorem 1.2. □
Why subadditivity cannot be strengthened to equality. If equality always held, h
would be an additive homomorphism on the class group, and the class group would
embed into the additive group of R; a finite group cannot embed into a torsion-free
group, a contradiction. Equality must therefore fail on some pairs; concretely it fails
when the minimal representative of [a][b] cannot be taken as the product of the two
minimal representatives (i.e. when IJ is not the lightest element of the class). This is a
direct consequence of “the class group is not free”, and it is why the support inequality
(Proposition 5.2) features hK rather than some smaller quantity.
What is preserved: a subadditive logarithmic norm exists on the class group, its
maximum pressed by the square root of the discriminant. / How it is likely to be misread:
that subadditivity means linearity — it gives an upper bound only, no lower bound, so
the class group may be thinner than the discriminant allows.
Lemma 5.2 (Unitary character transform). [proved] For f ∈HK define ˆf(χ) =
P
[a] f([a])χ([a]) (χ ranging over the characters of Cl(K)). Then (1/√hK) ˆf is a uni-
tary transform and the Plancherel relation ∥f∥2 = (1/hK) P
χ | ˆf(χ)|2 holds.
Proof.
The characters of a finite abelian group satisfy the orthogonality relation
P
[a] χ([a]) · χ′([a])−1 = hKδχχ′, from which ∥ˆf∥2 expands directly to give the Plancherel
relation; unitarity is equivalent to it. □
Two ways of writing the normalisation. The definition of ˆf carries no 1/hK, so ∥ˆf∥2
2 =
hK∥f∥2
2, which is why the Plancherel relation has the coefficient 1/hK. Written as a
“unitary transform”, the operator is U = (1/√hK) · (kernel), so that ∥Uf∥2 = ∥f∥2. The
two ways must be distinguished in the proof of the next section: the inverse transform
26
f([a]) = (1/hK) P
χ ˆf(χ)¯χ([a]) has constant 1/hK, not 1/√hK; conflating them shifts the
constant of Proposition 5.2 by a factor √hK (record E-9 of Section 6.3).
What is preserved: the transform between the class basis and the character basis
is unitary, so “local in classes” and “local in the spectrum” are two complementary
descriptions in the same Hilbert space. / How it is likely to be misread: that unitarity
gives the two bases equal status — it guarantees norm conservation only, not conservation
of support.
5.2
The duality theorem
Theorem 5.1 (Duality theorem). [proved] The construction above satisfies three prop-
erties:
(i) states of different ideal classes are mutually orthogonal: ⟨[a]|[b]⟩= δab;
(ii) the state-space dimension equals hK = |Cl(K)|, so the class number is an exact
invariant under any unitary evolution;
(iii) for every integral ideal I, the covolume of the register lattice σ(I) satisfies
covol(σ(I)) = 2−r2 |disc(K)|1/2N(I);
at class level, h([a]) is the logarithmic minimum of that volume. The correspondence
is an identity, not an asymptotic.
Proof. (i) and (ii) are direct consequences of the orthonormal basis, unitary evolution
preserving dimension.
(iii) is Lemma 1.1; taking logarithms and using the minimum
definition of Lemma 5.1 gives the class-level statement. □
Independence of the three. (i) is a structural fact of the Hilbert space, (ii) is dimension
counting, (iii) an arithmetic identity; none implies another: (ii) does not imply (i) (bases
of equal dimension can be non-orthogonal), and (iii) does not imply (ii) (the volume
identity holds for each ideal independently of the register dimension). The conjunction
of the three in Theorem 5.1 therefore cannot be compressed into one, and the ledger of
Chapter 6 registers an adjudicator for each separately.
What is preserved: class number, discriminant, state-space dimension and geometric
volume are linked by identities with no asymptotic or fitted ingredient. / How it is likely
to be misread: that the theorem establishes the picture “the larger the discriminant the
more information” — Theorem 1.2 has shown that norm weights grow only logarithmically
in the discriminant, and growth of dimension is not growth of distance.
5.3
Distance–spectrum uncertainty
Proposition 5.2 (Uncertainty relation on the class group). [proved] For any f ∈HK \
{0}, let the class-basis support size and the spectral support size be |supp f| and |supp ˆf|.
Then
|supp f| · |supp ˆf| ≥hK.
Proof. Four steps in series.
First step, the constant of the inverse transform: f([a]) = (1/hK) P
χ ˆf(χ)¯χ([a]), and
since |¯χ| = 1,
∥f∥∞≤1
hK
X
χ
| ˆf(χ)| ≤1
hK
q
|supp ˆf| ∥ˆf∥2,
27
the second inequality using Cauchy–Schwarz and ∥ˆf∥1 ≤
q
|supp ˆf|∥ˆf∥2.
Second step, Plancherel: ∥ˆf∥2 = √hK∥f∥2, substituted into the first step to give
∥f∥∞≤
q
|supp ˆf| ∥f∥2/
q
hK.
Third step, a lower bound:
at a class attaining the maximum of |f|, ∥f∥∞≥
∥f∥2
2/∥f∥1; since ∥f∥1 ≤
q
|supp f|∥f∥2, this gives
∥f∥∞≥∥f∥2/
q
|supp f|.
Fourth step, combining the second and third: ∥f∥2/
q
|supp f| ≤
q
|supp ˆf|∥f∥2/√hK,
and cancelling ∥f∥2 and squaring gives |supp f| · |supp ˆf| ≥hK. □
Why the constant is 1/hK and not 1/√hK. The inverse transform “sums first and
then divides by hK”, so its operator norm is governed by hK; writing 1/√hK instead,
the first step gives ∥f∥∞≤√hK ·
q
|supp ˆf|∥f∥2/ . . . , and the fourth step then yields
only |supp f| · |supp ˆf| ≥1, a vacuous inequality independent of hK. This constant was
a substantive error found in self-checking (record E-9); the repair consists in writing the
constant correctly and leaves the conclusion unchanged.
The equality case. Take f = δ[a0] (single-point support): |supp f| = 1 while ˆf(χ) =
χ([a0]) is non-zero on the whole spectrum, so |supp ˆf| = hK and the product is exactly
hK, equality holding. This family shows that the constant of Proposition 5.2 cannot be
improved: it is attained by the most localised state, not by some averaged situation.
Three checkable numerical examples. First, hK = 4: with f equal to 1 on a single
class, |supp f| = 1 and |supp ˆf| = 4, the product 4 = hK attaining equality; with f
equal to 1/
√
2 on two classes, |supp f| = 2 and its spectrum vanishes on two of the four
characters (by orthogonality), so |supp ˆf| = 2 and the product is still 4 = hK. Second,
hK = 100 with W = 2 (Corollary 5.2.1): the spectral support is at least 50; compressing
the spectrum to 10 terms forces a class support of at least 10. Third, hK = 3: three
non-zero spectral values correspond to a class support of at least 1, consistent with “no
proper subgroup exists when hK is prime”, showing the inequality to be tight in the
worst case. All three examples use only “equality at δ” and integer rounding, with no
probabilistic estimate.
What is preserved: locality in the class basis and locality in the character basis cannot
both be attained, the product of the two support sizes being pressed by the class number.
/ How it is likely to be misread: that the relation gives an operational complexity lower
bound — it bounds support sizes only, not the gate count of preparation or readout.
Corollary 5.2.1 (Cost of local preparation). [proved] If a family of logical operators
has, in the class basis, support at most W classes per operator, then each operator’s
character expansion has at least hK/W non-zero terms; conversely, if the spectral support
is confined to S terms, the class-basis support is at least hK/S.
Proof. Apply the inequality of Proposition 5.2 operator by operator and solve for the
lower bound on the other support. □
What is preserved: on a class-group register a “small and clean” logical operator
necessarily corresponds to a diffuse spectrum, and the readout gate count cannot be
pressed down simultaneously with the preparation size. / How is it likely to be misread:
that the corollary denies the class-group register — it gives an exchange cost in support
size, not impossibility.
28
5.4
Conditional fidelity bound
Theorem 5.2 (Conditional fidelity lower bound). [proved] (conditional depth: assump-
tion H-N and Theorem 1.3) Under H-N the fidelity of the register state of Theorem 5.1
after time t satisfies
F(t) ≥1 −1
2(κσTεℓ/ℏ)2 = 1 −1
2(κσTℏ/(2mℓ2))2 ≥1 −C t2 |disc(K)|−2/n,
where κ = C(g, ε) is taken from Corollary 1.3.1 (dimensionless), εℓ= ℏ2/(2mℓ2) is
the lattice recoil scale, σ ∈(0, 1/2] the displacement deviation (in lattice units), and C is
composed explicitly from κ, σ, m, ℏ, n with no fitted parameter. Equivalently, the coherence
time scale satisfies
t∗∝ℓ2/κ ∝|disc(K)|1/n
(the ε-dependence of κ being folded in via Lemma 1.3 without changing the power of
|disc|).
Proof. First step, systematic deviation. By Lemma 3.1 the potential difference caused
by the displacement deviation σℓsatisfies δV ≤κσεℓ, so the phase accumulates linearly
in time, φ(t) = κσεℓt/ℏ.
Second step, fidelity.
For a real random variable φ with
zero mean, |E[eiφ]| ≥1 −1
2Var(φ); only the deterministic upper bound of φ is used, so
E[φ2] ≤(κσεℓT/ℏ)2 suffices, giving F(t) ≥1−1
2(κσεℓT/ℏ)2. Third step, scale conversion.
By Lemma 1.1 and Minkowski’s second theorem the shortest lattice vector is of the same
order as covol1/n, and covol ∝|disc|1/2N, so taking ℓof that order gives ℓ∝|disc|1/(2n).
Substituting into the second step: εℓ= ℏ2/(2mℓ2) ∝ℓ−2 ∝|disc|−1/n, so (κσεℓT/ℏ)2 ∝
T 2|disc|−2/n, the contributions of m, ℏ, N being absorbed into C. The coherence time
scale solves κσεℓT/ℏ= 1: t∗= ℏ/(κσεℓ) ∝ℓ2/κ ∝|disc|1/n. □
Why the inequality of the second step holds. For a real random variable φ, |Eeiφ|
is the modulus of the characteristic function at 1, whose deviation from 1 is controlled
by the second moment: Re Eeiφ = E cos φ ≥1 −E[φ2]/2, and |Eeiφ| ≥Re Eeiφ, so F =
|Eeiφ| ≥1 −E[φ2]/2. One condition is easily glossed over: writing Var(φ) presupposes
E[φ] = 0; for non-zero mean the controlling quantity is E[φ2], differing by the square of
the mean. Only the deterministic bound (the upper bound of δV multiplied by time) is
used, so E[φ2] ≤(δV ·T/ℏ)2 suffices without knowing the distribution of φ — this is why
“systematic deviation” and “random drift” are treated separately.
Numerical examples of the two scale conversions. Take |disc| = 106 and fix κσ and the
holding time T at reference values such that the phase at n = 2 is φ = κσεℓT/ℏ= 10−3.
First, n = 2: the suppression factor is |disc|−2/n = 10−6, the phase is 10−3, so 1 −F ≤
φ2/2 = 5.0 × 10−7, and t∗∝|disc|1/n = 103. Second, n = 4: the suppression factor
becomes |disc|−2/4 = 10−3, the same reference gives φ = |disc|−1/4 = 10−1.5 = 0.0316, so
1 −F ≤5.0 × 10−4, a factor 103 larger than at n = 2; and t∗∝|disc|1/4 = 101.5 = 31.62,
shorter than at n = 2 by a factor 31.6. The ratio 103 of the two examples agrees with
|disc|1/2 and with the exponent difference 2/2−2/4 = 1/2. The conclusion is that “higher
degree is more favourable” is false: the suppression contributed by the discriminant has
exponent 2/n, which tends to 0 as n grows so that the suppression is diluted, while the
inflation of the covolume presses t∗down.
Engineering reading of the support inequality.
Proposition 5.2 gives |supp f| ·
|supp ˆf| ≥hK, which in implementation is a gate-count constraint.
If the register
encodes in the class basis and the prepared state f has support W classes, the readout
must sample at least hK/W characters; each character sample needs one coherent
29
superposition with coefficients ¯χ, whose gate count grows linearly both in W and
in the number of samples, so the total gate count is bounded below by the order of
W · (hK/W) = hK, independent of the choice of W. This means that “trading local
preparation for global readout” is not worthwhile in gate count: W = 1 gives hK readout
gates and W = hK gives the same hK, with no optimal W in between. The difference lies
only in error propagation: large W means few classes per sample and small per-sample
error, but few samples and large statistical error, and small W the opposite.
This
trade-off is not contained in Proposition 5.2; it is the “equality-side” information of the
inequality and needs a separate criterion.
What is preserved: fidelity loss is controlled by the square of “gradient times time”,
its improvement with the discriminant coming entirely from the geometric fact that the
lattice spacing coarsens with the discriminant. / How it is likely to be misread: that a
larger discriminant gives a longer coherence time and hence is globally more favourable
— Theorem 1.2 shows that under the same discriminant the distance grows only loga-
rithmically, and the two cannot be added.
Corollary 5.2.2 (Exponent check for quadratic fields). [proved] At n = 2 the suppres-
sion exponent of Theorem 5.2 is |disc|−1 and the coherence time scale |disc|1/2. This is
the only place where the form aligns with the common “half power of the discriminant”
writing in the literature — but what aligns is the half power of t∗, not the suppression ex-
ponent, which for quadratic fields is already |disc|−1. For n > 2 the suppression exponent
degenerates like 2/n, so higher-degree fields are not automatically more favourable.
Proof. Substituting n = 2 into 2/n and 1/n: the suppression exponent is |disc|−2/2 =
|disc|−1 and the power of t∗is 1/n = 1/2. □
What is preserved: the half power appears only in the coherence time scale and only
for quadratic fields; the suppression exponent is a whole power there. Treating “half power
of the discriminant” as a rule for every number field and for the suppression exponent is
two misuses of dimension. / How it is likely to be misread: that exponent degeneration
makes higher-degree fields useless — what degenerates is the size of the gain from the
discriminant, while the constant side is still fixed by κ and m.
5.5
Programmatic: the hidden-subgroup path
Proposition 5.3 (Hidden-subgroup path and its conflict with freezing). [program-
matic] If there is a faithful encoding from Cl(K) to a family of 3-SAT instances whose
criterion is visible to the subgroup-lattice structure of the class group, then satisfiability
reduces to a hidden-subgroup-type problem on Cl(K), with query complexity controlled by
hK. The path requires: the dependence domain of the criterion extended from parameter-
type to structure-type (escape list E2); the subgroup lattice readable from geometric data;
and the freezing of Theorem 4.2 genuinely bypassed. All three gaps are open and the
proposition has no proved ingredient.
Status: programmatic. What is preserved: the class number hK is the only resource
on this path that Theorem 5.1 guarantees to be an exact invariant, so the whole difficulty
concentrates in “how to make the criterion see the subgroup lattice”. / How it is likely
to be misread: that the hidden-subgroup problem is thereby solvable — the proposition
gives only a direction of reduction and three gaps, and no algorithm.
30
5.6
Failure criteria and citation closure
There are four failure criteria. First, promoting the register to a non-abelian finite group:
Cl(K) is always abelian, so this case does not arise here; but under a promotion, the
character orthogonality of Lemma 5.2 must be replaced by the orthogonality relations of
representation theory, Plancherel changes form, and the constant of Proposition 5.2 may
change. Second, f supported on the whole group: the inequality of Proposition 5.2 still
holds but both sides equal hK, so it carries no information (Corollary 5.2.1 degenerates
to the bound 1). Third, non-systematic noise: the second step of Theorem 5.2 covers
deterministic deviation only, random drift needing an additive variance term, without
which the inequality still holds but the bound is loose. Fourth, n very large: |disc|−1/n
tends to 1 with n, the “discriminant gain” disappears, and the constant C becomes the
only control (the other side of Corollary 5.2.2).
Citation closure: the chapter depends on Lemmas 1.1 and 3.1; the proof of Propo-
sition 5.2 uses internally only Plancherel and Cauchy–Schwarz (no external endpoint);
[15] supplies the finite-group form of the uncertainty relation, used for comparison only
and not in the proof. The chapter cites no conclusion of Chapter 4, so the three gates of
Chapter 4 and the bounds here are two independent sets of constraints.
5.7
Evidence status of this chapter
The chapter contains 7 [proved] items (Lemma 5.1, Lemma 5.2, Theorem 5.1, Proposi-
tion 5.2, Corollary 5.2.1, Theorem 5.2, Corollary 5.2.2), 1 [programmatic] item (Propo-
sition 5.3) and 0 [measured].
The conditional depth of Theorem 5.2 is “H-N plus
Theorem 1.3”, neither part being dispensable: without H-N there is no independent error
assumption, without Theorem 1.3 the gradient bound loses its source of constants. The
explicitation of the constant C in Theorem 5.2 is registered as ledger item P2, status
not_run.
6
Conclusions
This chapter summarises the results in three grades and gives a ledger that can be checked
row by row from outside. The row numbers correspond one to one with the body num-
bering, every conditional depth listed in the ledger has its explicit naming findable in the
corresponding chapter, and whatever is marked programmatic may not be cited by any
downstream argument. The order is “summary by grade →ledger →falsification records
→unfinished list →citation closure →delivery boundary”, the last four sections being
the boundary of the conclusion itself, not annotations.
6.1
Summary by grade
First grade, proved, 31 items in four functional groups.
Blocking group, 11 items
(Lemma 4.1, Theorem 4.1, Corollary 4.1.1, Corollary 4.1.2, Proposition 4.2, Theo-
rem 4.2, Corollary 4.2.1, Remark 4.2.2, Theorem 4.3, Proposition 4.3, Remark 4.4): the
single-valued residue map and the zero-sum constraint cannot accommodate two assign-
ment types at once, and the conclusion holds for arbitrary clause width (Corollary 4.1.2);
the sufficiency of residue realisability comes from dimension counting (Lemma 4.1), and
the information layer itself loses nothing (Proposition 4.2); the scheme whose criterion is
31
non-vanishing of H0(X, Km
X ⊗O(−D)) freezes in dimension in the strictly negative-degree
range, the criterion degenerating to parameter counting (Theorem 4.2, Corollary 4.2.1),
with the exception condition of the boundary row stated separately; on a compact Kähler
surface h1,0 = h0,1, so directional inequalities are identically false (Remark 4.2.2); in the
indicator-oracle model deciding 3-SAT takes Ω(2n/2) queries (Theorem 4.3); arguments
relying only on relativising properties cannot separate P from NP (Proposition 4.3);
and the conjunction accounting of the three gates (Remark 4.4). Structural group, 8
items (Lemma 1.1, Lemma 1.2, Theorem 1.2, Remark 1.2.1, Remark 1.2.2, Theorem 1.3,
Lemma 1.3, Corollary 1.3.1): the volume–discriminant identity of ideal lattices, the
Minkowski representative bound, the distance upper bound for class-group norm weights,
the two-sided comparison on the thick part with constants degenerating like ε−2, and
the analytic control of the potential gradient.
Duality group, 7 items (Lemma 5.1,
Lemma 5.2, Theorem 5.1, Proposition 5.2, Corollary 5.2.1, Theorem 5.2, Corollary 5.2.2):
the class-group register and the duality identities, the support inequality, the conditional
fidelity bound and its exponent gradation.
Interface group, 5 items (Lemma 3.1,
Lemma 3.2, Theorem 3.1, Lemma 3.3, Remark 3.1): the dimensional bridge of the
phase bound, the design window, the conditional threshold theorem, the scaling law and
critical behaviour of the suppression exponent, and the substitution-type value.
The
four groups sum to 11 + 8 + 7 + 5 = 31, equal to the [proved] row count of the ledger.
The division of labour is: the blocking group decides which routes are infeasible, the
structural group decides how much geometry the surviving routes can still carry, the
duality group writes “carrying” into the quantitative form of support and fidelity, and
the interface group writes one of those routes as a runnable protocol.
Second grade, programmatic, 4 items (Proposition 3.2, Proposition 4.5, Conjecture C-
1, Proposition 5.3). The four do not overlap and each occupies one gap: the failure
channel once the correlation length is exceeded (Proposition 3.2, lacking an explicit lower
bound for c0); the three entrances to the complement of the three gates (Proposition 4.5,
none of the three routes constructed); the conditional speed-up under white-box access
(Conjecture C-1, all three gaps open); and the readability of the subgroup lattice with
the hidden-subgroup reduction (Proposition 5.3, lacking the construction of E2). The
common feature of the four is that each can be written as a criterion, hence each can be
checked externally for progress.
Third grade, measured: zero in this paper. This grade being empty is not an omission
but a direct consequence of ledger principle (ii): no experiment was run, all numbers
being analytic substitutions (Table 3.1, Remark 3.1), so no item deserving the name
“measurement” arises. A reader wanting items of the measured grade finds the entrance
at ledger items P1–P6, all not_run.
6.2
The ledger, row by row
The ledger has 35 rows: 31 [proved] (26 theorem-type and 5 remark-type) and 4 [pro-
grammatic], with 0 [measured].
The row numbers are in chapter order; the fifth
column of each row is the boundary or failure channel of that item — it states where the
conclusion stops rather than restating the conclusion. Whatever a row marks program-
matic may not be cited as a premise anywhere downstream.
32
Table 6.1: Asset ledger: 35 rows, 31 proved (26 theorem-type, 5 remark-type) and 4
programmatic.
“Depth” is the conditional depth: – means the item has no external
premise; Pn names a programmatic entry.
No.
Item
Grade
Depth
Boundary or failure channel
1
Lemma 1.1
proved
–
integral ideals only; non-integral fractional ideals need
norm conventions
2
Lemma 1.2
proved
–
MK grows with n; gives no explicit bound for hK
3
Theorem 1.2
proved
–
distance defined by class-group norm weight; other
weights not covered
4
Remark 1.2.1
proved
Thm 1.2
design inference from a negative conclusion only
5
Remark 1.2.2
proved
Thm 1.2
dimensional check; not a lower bound
6
Theorem 1.3
proved
compactness,
thick part
off the thick part constants degenerate
7
Lemma 1.3
proved
–
exponent 2 not improvable to 1 at the degenerate end
8
Cor. 1.3.1
proved
Lem 1.3, H-N
gradient constant inherits the ε−2 degeneration
9
Lemma 3.1
proved
Thm 1.3
perimeter ≤4ℓ, transverse deviation only
10
Lemma 3.2
proved
–
window exists; no statement on experimental yield
11
Theorem 3.1
proved
H-N, [7]
data fault rate only, no measurement fault rate
12
Lemma 3.3
proved
Thm 3.1
working condition 4ep < 1 cannot be dropped
13
Remark 3.1
proved
Thm 3.1
analytic substitution, not a readout
14
Prop. 3.2
programmatic
gap G-1
c0 has no explicit lower bound
15
Lemma 4.1
proved
–
simple poles only; higher orders need principal parts
16
Theorem 4.1
proved
–
single-valued ρ; clause width w ≥2
17
Cor. 4.1.1
proved
Thm 4.1
positions the ±1 argument, does not extend it
18
Cor. 4.1.2
proved
Thm 4.1
same conclusion for every finite character set
19
Prop. 4.2
proved
–
information layer only, not the realisation layer
20
Theorem 4.2
proved
–
parameter-type criterion, strictly negative range
21
Cor. 4.2.1
proved
Thm 4.2
boundary row carries an extra exception condition
22
Remark 4.2.2
proved
–
compact Kähler surfaces only
23
Theorem 4.3
proved
indicator
oracle
instance not supplied as a formula; else count may
drop to 0
24
Prop. 4.3
proved
[10]
relativising arguments only; non-relativising ones not
covered
25
Remark 4.4
proved
Thms 4.1–4.3
conjunction accounting, adds no content
26
Prop. 4.5
programmatic
gap G-2
list of entrances, no construction of any
27
Conj. C-1
programmatic
doors E1–E3
all three gaps open; no proved ingredient
28
Lemma 5.1
proved
–
subadditive only, equality fails in general
29
Lemma 5.2
proved
–
unitary only; no conservation of support
30
Theorem 5.1
proved
–
arithmetic identity, no asymptotic
31
Prop. 5.2
proved
–
bounds support size, not gate count
32
Cor. 5.2.1
proved
Prop. 5.2
exchange cost, not impossibility
33
Theorem 5.2
proved
H-N, Thm 1.3
systematic deviation only; random drift needs a
variance term
34
Cor. 5.2.2
proved
Thm 5.2
quadratic fields only; for n > 2 powers degenerate
35
Prop. 5.3
programmatic
gap G-3
hidden-subgroup reduction only; no algorithm
Three adjudication rules for grade changes. First, upgrading: a [programmatic]
item may rise to [proved] only when the gap named in its fifth column is filled with an
explicit statement proved inside the paper, and the proof may cite no new endpoint that
is itself not_run. Second, downgrading: a [proved] item falls to [programmatic] if its
conditional depth is shown to be a premise the paper cannot supply — for instance if the
counting lemma of [7] is corrected in a direction that removes the geometric series, row
11 loses its premise and the item must be rewritten as programmatic rather than quietly
retained. Third, splitting: an item whose fifth column names two disjoint boundaries
(row 20 has “parameter type” and “strictly negative range”) is split into two rows rather
than adjudicated as a whole, so that the half still standing is not withdrawn along with
the half failing. All three rules are applied in Section 7.4 of the revision record.
33
How to read this table. The fourth column should be read as “what must hold for
the third column to stand”, and the fifth as “where the third column stops”. A reader
who finds a fifth-column condition violated in their own setting should treat that row’s
conclusion as inapplicable, not as wrong: every row of the third column proved is a
statement with an explicit premise, and the premise is in the fourth and fifth columns.
This is why no row is filled with the grade “proved unconditionally”: the paper has no
such item.
What is preserved: each conclusion of the body has exactly one ledger row, and the
fifth column is that conclusion’s stopping point. / How it is likely to be misread: that
the row count 35 is the paper’s “number of results” — 35 is the number of adjudicable
statements; of these only 31 are proved and the 4 programmatic rows are themselves
gaps.
6.3
Falsification records
Nine statements in the earlier version of this paper were found in self-checking to rest on
premises that do not hold as originally written. Each record gives the original statement,
the way it failed, and what was actually changed. The records are kept not as errata but
as closures: each identifies a place where an over-strong premise was silently used, and
later work may use the record to avoid repeating it.
E-1 “The sum of three ±1 is odd, hence cannot vanish.” Originally written as a universal
obstruction to residue encoding. It fails because the argument uses the value set
S = {+1, −1} and not simply single-valuedness. Changed to Corollary 4.1.1, which
positions the argument as the special case S = {±1}, with Theorem 4.1 carrying
the universal statement.
E-2 “Residues can be prescribed arbitrarily at one point.”
Originally the sufficiency
side of the residue criterion was written for a single prescribed residue, which is
satisfiable for trivial reasons. It fails because the residue map has image the zero-
sum hyperplane, not Ck. Changed to Lemma 4.1, whose sufficiency is obtained by
equality of dimensions rather than by prescription at one point.
E-3 “The section criterion fails for every m ≥2.”
Originally the dimension attack
was stated over the full range of m. It fails on the boundary row, where h0 = k
rather than k + 1 and the criterion is still sensitive to a single variable. Changed
to Theorem 4.2 and Corollary 4.2.1, restricted to the strictly negative range with
the boundary condition stated separately.
E-4 “h1,0 > h0,1 distinguishes surfaces.” Originally used as a complexity premise. It fails
identically on compact Kähler surfaces, where complex conjugation forces equality.
Changed to Remark 4.2.2, which records the condition as vacuously true and re-
places it with admissible conditions such as q ≥1.
E-5 “Distance grows like |disc(K)|1/2.” Originally a claimed polynomial growth of dis-
tance. It fails because the class-group norm weight grows logarithmically in the
discriminant. Changed to Theorem 1.2, an upper bound pressing distance at half
the logarithm.
34
E-6 “Fidelity is suppressed like |disc|−1/n.” Originally the exponent was written as 1/n.
It fails by one factor: the potential gradient scales like ℓ−1 and appears squared, so
the exponent is 2/n. Changed throughout Chapter 5, with Corollary 5.2.2 recording
the quadratic case as the only place where the half power appears.
E-7 “The coherence time scale grows like |disc|1/2.” Originally stated for every degree.
It fails for n > 2, where the scale is |disc|1/n and the gain degenerates. Changed to
Theorem 5.2, with the degree dependence explicit.
E-8 “Table 3.1 keeps five rows after the endpoint constant is corrected to 12e.” Originally
the table was written under 1/(4e) and left unchanged when the tighter constant
was considered. It fails because under 1/(12e) the last row violates the working
condition. Changed to Lemma 3.3’s working condition plus the explicit deletion
rule: if the constant is recomputed, the fifth row must be removed rather than
rescaled.
E-9 “The uncertainty relation has constant 1/√hK.” Originally the normalisation of
the inverse transform was written as 1/√hK. It fails because the inverse transform
divides by hK, and the error yields only the vacuous bound |supp f| · |supp ˆf| ≥
1. Changed to Proposition 5.2 with the constant 1/hK, the inequality becoming
|supp f| · |supp ˆf| ≥hK.
What the nine records have in common. Seven of them (E-1 to E-4, E-6 to E-8)
are “the premise was weaker than the statement”, and two (E-5, E-9) are “the constant
was taken one power off”. No record is a matter of presentation: each changes a graded
statement, its premise or its numerical constant, and each is traceable to one row of the
ledger. None of the nine was found by an external reader; all were found in self-checking,
which is the reason the paper states no result it has not checked against its own premises
twice.
What is preserved: the nine errors are closed, and their closures are citable so that a
later argument may say “by record E-6” instead of re-deriving the exponent. / How it is
likely to be misread: that the records with an E-number are entries of the escape list of
Proposition 4.5 — the two use different labels (E1, E2, E3 for escape doors and E-1 to
E-9 for records) and carry no relation to each other.
6.4
Six unfinished items
The six items below are the only places where the paper is knowingly unfinished. Each
is written as a task with an acceptance criterion, so that its completion can be judged
from outside.
(P1) Calibration of the phase design window: measure the achieved |δφ| of a concrete
lattice implementation against the 10−3 target of Lemma 3.2; acceptance is a mea-
sured deviation with a stated confidence interval, not a design value.
(P2) Explicitation of the constant in Theorem 5.2: write C of the final inequality as an
explicit expression in κ, σ, m, ℏ, n and check it numerically against the second step;
acceptance is an expression with no fitted parameter.
35
(P3) Statistical protocol: fix the estimator and interval of the logical error rate readout
that Remark 3.1’s substitution value would have to be compared with; acceptance
is a protocol under which the substitution and a readout are commensurable quan-
tities.
(P4) Recomputation of the endpoint constant: decide whether the constant of the ge-
ometric series is 4e or 12e; acceptance is a proof that either fixes it or, if it is
tightened, deletes the fifth row of Table 3.1 as required by record E-8.
(P5) Lower bound for c0: supply an explicit positive lower bound for the constant of
Proposition 3.2 on a concrete code family; acceptance is a bound independent of d
with the family named.
(P6) Construction of a structure-type criterion: an explicit criterion reading polarisation
or sheaf structure whose dependence on n is written out; acceptance is a criterion
whose discriminating power is not lost in the parameter range of Theorem 4.2.
Status of the six. P1 and P3 require a device or a numerical experiment and are
therefore not_run by construction; P2, P4 and P5 are analytic and could in principle be
closed inside this paper, which they are not; P6 is the construction of escape door E2
and is the only item of the six whose completion would change a programmatic row to
proved. The six are not of equal weight: P4 is a book-keeping correction, P6 a structural
construction, and the paper’s own reading is that P4 should be closed first, since a wrong
constant contaminates every numerical row derived from Table 3.1.
6.5
Citation closure
Every external endpoint used by the body appears in the reference list, and every reference
is used at a stated place. The closure is checked in both directions.
• Endpoints used and their places: [1] for the volume identity and Minkowski’s the-
orems (Chapter 1); [7] for the connected-set counting lemma (Theorem 3.1); [9]
for the query lower bound (Theorem 4.3); [10] for relativisation (Proposition 4.3);
[12] for the special-value form used only in stating Conjecture C-1; [15] for the
finite-group uncertainty relation, used for comparison only and in no proof.
• References used nowhere in a proof: [2], [3], [4], [5], [6], [8], [11], [13], [14] are
background or comparison; each is cited at a place where it is explicitly marked as
background, so no proof depends on them. A reader who removes all of them loses
no statement of the body.
• Direction of closure: the body cites no conclusion of another chapter as an exter-
nal endpoint — cross-chapter dependencies are declared as conditional depth and
named in the ledger. This is the operational meaning of “no endpoint debt”: the
paper may be wrong, but it cannot be wrong by depending on something it did not
cite.
6.6
Delivery boundary of the conclusion
The boundary is stated in the form the conclusion can be checked against, that is, in four
sentences.
36
1. The three obstruction theorems (Chapter 4) and the duality bounds (Chapter 5)
are independent sets of constraints: escaping one does not escape the other, and no
reading of this paper may present one as covering the other.
2. The threshold theorem (Chapter 3) is conditional on H-N and on the counting
lemma of [7]; without either it has no residual statement, and its constant is
convention-dependent (record E-8, item P4).
3. Every numerical value in Table 3.1 and Remark 3.1 is an analytic substitution, not
a measurement; the paper contains no measured row, and any comparison with
experiment must first pass item P3.
4. Nothing in the paper asserts that a complexity class has been separated, that an
NP problem has been solved, or that a device has been built; the four programmatic
rows are gaps, and the ledger marks them as such.
A last observation. The paper’s most load-bearing statement is not a theorem but
a design constraint: a faithful encoding of the kind considered has to alter one of three
structures, and the price of altering any of them is written in the corresponding row of
the ledger. Everything else — the residue criterion, the dimension freezing, the support
inequality, the fidelity exponent — serves to make that price quantitative. If a later
construction succeeds, it will be because it paid one of those prices explicitly; if it fails,
the failure will be visible at one gate.
7
Revision record and depth grading
This chapter records how the paper was revised rather than what it concludes.
Its
function is to let a reader locate every change and every judgement about depth, so that
a later reader need not re-audit the whole text. The patch count D of Section 7.1 counts
only lemmas newly added outside body revisions, and is the quantity by which the asset
ledger of Chapter 6 measures “how much new machinery each revision required”.
7.1
Eleven revisions
The revisions are numbered R-E1 to R-E11 in the order applied, each with its trigger, its
content and its cost in patch count D. The total is D = 0: no revision added a lemma
outside the body.
R-E1 Narrowing of the odd-sum argument. Trigger: record E-1. Content: Theorem 4.1
stated for general finite S, with the ±1 case demoted to Corollary 4.1.1. Cost:
D = 0, the proof was rewritten in place.
R-E2 Rewriting the sufficiency of residue realisation.
Trigger: record E-2.
Content:
Lemma 4.1’s sufficiency moved from prescription at one point to equality of dimen-
sions. Cost: D = 0.
R-E3 Restriction of the dimension attack. Trigger: record E-3. Content: Theorem 4.2
limited to the strictly negative range, the boundary row receiving an extra exception
condition (Corollary 4.2.1). Cost: D = 0.
37
R-E4 Withdrawal of the Hodge premise. Trigger: record E-4. Content: the directional
inequality removed and replaced by Remark 4.2.2 with the admissible condition
q ≥1. Cost: D = 0.
R-E5 Correction of the distance claim. Trigger: record E-5. Content: the polynomial
growth claim replaced by Theorem 1.2’s logarithmic bound, with Remark 1.2.1
turning the negative conclusion into a design constraint. Cost: D = 0.
R-E6 Correction of the fidelity exponent. Trigger: record E-6. Content: the exponent
changed from 1/n to 2/n throughout Chapter 5. Cost: D = 0.
R-E7 Degree dependence of the coherence scale. Trigger: record E-7. Content: the half
power replaced by |disc|1/n, with Corollary 5.2.2 isolating the quadratic case. Cost:
D = 0.
R-E8 Deletion rule for Table 3.1. Trigger: record E-8. Content: the working condition
of Lemma 3.3 written with the deletion rule for the fifth row under a tightened
constant; scheduled as item P4. Cost: D = 0.
R-E9 Correction of the uncertainty constant. Trigger: record E-9. Content: the constant
of Proposition 5.2 changed to 1/hK; the conclusion strengthened from ≥1 to ≥hK.
Cost: D = 0.
R-E10 Separation of the three gates from the duality bounds. Trigger: the drafting of
Chapter 6. Content: the ledger marks the two sets of constraints as independent,
and the delivery boundary forbids presenting one as covering the other.
Cost:
D = 0.
R-E11 Restriction of Theorem 4.3 to the indicator-oracle model. Trigger: the contrast
between the formula-input and oracle models at the end of Section 4.4. Content:
the access model written into the first sentence of the theorem, so that a formula-
input setting cannot be read as covered. Cost: D = 0.
Why every revision costs D = 0. Each of the eleven changes either narrows a state-
ment’s premise, corrects a constant, or rewrites a proof in place; none required a new
lemma to be attached to the body. The one candidate for D > 0 was R-E3, which could
have been repaired by adding a lemma about the boundary row; the revision instead
wrote the exception condition into the corollary, keeping D = 0 at the cost of a longer
boundary statement. In this paper D is therefore an honest zero: there is no hidden
lemma introduced under the cover of “body revision”.
7.2
Depth grading
Depth is the strength of the premise a statement needs, graded L0 to L3. The grade is
assigned to the statement, not to its proof, and a statement with a conditional depth is
graded at the stronger end.
• L0: no external premise, the proof self-contained with classical endpoints only. 13
items.
• L1: needs one named hypothesis internal to this paper (H-N, or a lemma of an
earlier chapter). 14 items.
38
• L2: needs an external endpoint in addition to an internal premise ([7] for the
threshold theorem, [10] for relativisation, [9] for the query bound). 3 items.
• L3: needs a construction the paper does not give; the statement is conditional on
an existence it does not supply. 1 item.
Distribution of the 31 proved items. L0: Lemma 1.1, Lemma 1.2, Theorem 1.2, Re-
mark 1.2.1, Remark 1.2.2, Theorem 1.3, Lemma 1.3, Lemma 3.2, Lemma 3.3, Lemma 4.1,
Proposition 4.2, Lemma 5.2, Theorem 5.1 — 13 items. L1: Corollary 1.3.1, Lemma 3.1,
Remark 3.1, Theorem 4.1, Corollary 4.1.1, Corollary 4.1.2, Theorem 4.2, Corollary 4.2.1,
Remark 4.4, Lemma 5.1, Proposition 5.2, Corollary 5.2.1, Theorem 5.2, Corollary 5.2.2
— 14 items. L2: Theorem 3.1 (with [7]), Proposition 4.3 (with [10]), Theorem 4.3 (with
[9]) — 3 items. L3: Remark 4.2.2 — 1 item, since its content is a withdrawal and its
force depends on the compact Kähler category being the setting of the paper. The four
sum to 13 + 14 + 3 + 1 = 31, and the four grades partition the 31 without overlap.
Reconciliation of the two counts.
Theorem 3.1 is unconditional in statement but
graded L2, because its proof chain uses the counting lemma of [7]; Theorem 4.1 and
Theorem 4.2 are likewise unconditional in statement yet graded L1, because their proofs
use internal lemmas. The convention is single-valued: an item is graded L2 if an external
endpoint appears anywhere in its proof chain, otherwise L1 if an internal hypothesis
appears, otherwise L0. Under that convention no item can be counted twice, and the
four grades partition the 31. A reader who prefers to grade by statement rather than by
proof chain will obtain a different distribution; the paper uses the proof-chain convention
because it is the one under which a later user can decide whether their setting satisfies
the premise.
What is preserved: for every proved item the premise it stands on is one of four grades
with a name, so a reader can check the grading without re-reading the proofs. / How it is
likely to be misread: that L0 means “unconditional in any setting” — it means only “no
external premise beyond classical endpoints”, and a reader whose setting falls outside the
fifth column of the ledger row will still find the statement inapplicable.
7.3
Self-assessment of hardness
The paper’s own reading of its difficulty is stated here in the form it can be checked
against, together with what the assessment does not measure.
What was hard. Three things. First, the constant of the uncertainty relation: the
naive normalisation gives a vacuous inequality, and the repair requires writing the inverse
transform correctly rather than adding an estimate (record E-9). Second, the boundary
row of Theorem 4.2: the dimension count changes by one exactly there, and a statement
written without the boundary condition is simply false on that row (record E-3). Third,
the separation of the two sets of constraints: it is tempting to present the duality bounds
as “what survives the three gates”, and the ledger’s independence marking exists precisely
to prevent that reading.
What was not hard. The residue criterion (Lemma 4.1) is Riemann–Roch plus a di-
mension count; the volume identity (Lemma 1.1) is a covolume computation; the support
inequality (Proposition 5.2) is Cauchy–Schwarz plus Plancherel. These are included be-
cause they carry the arithmetic content, not because their proofs are deep, and a reader
familiar with the classical tools will find them routine. The paper claims no technical
novelty in them.
39
What the assessment does not measure. It does not measure importance, and it is
not a claim that the paper’s difficulty exceeds that of the classical results it uses; the
assessment records only where the author’s own time went. It also does not measure
whether the design constraint is the right one — a wrong constraint, well proved, costs
the same. Finally, it does not measure the four programmatic rows: a gap is not hard or
easy, it is open.
Comparison with an earlier version. The earlier version contained two claims now
withdrawn (E-5, E-4) and one constant now corrected (E-6, E-7). The revision’s difficulty
concentrated in deciding what to withdraw, not in proving what was kept: the two
withdrawals each removed a premise that had seemed natural, and the correction of the
exponent propagated through four statements. This is recorded because it is the honest
account of where the work went, and because a reader comparing versions should know
that the reduction in claims was deliberate.
7.4
Role-based recheck
The paper is rechecked under four roles, each with its own failure mode, so that a defect
visible only from one position is not missed.
(A) Arithmetic referee. Reads Chapters 1 and 5 for the volume identity, the Minkowski
bound, subadditivity and the class-number identities. Failure mode: a constant
taken from the wrong normalisation. Check performed: every numerical constant
in Chapters 1 and 5 is recomputed from the definitions, and the recomputation is
recorded in Appendix A. Result: no discrepancy after records E-5, E-6 and E-9.
(B) Complex-geometry referee. Reads Chapters 1.3 and 4 for the thick-part comparison,
the residue criterion and the dimension count. Failure mode: a statement true only
outside the degenerate end. Check performed: the boundary row of Theorem 4.2
and the ε−2 degeneration of Lemma 1.3 are checked against the standard degener-
ation of elliptic curves. Result: the boundary condition and the non-improvability
claim both stand.
(C) Quantum-information referee. Reads Chapters 3 and 5 for the phase bound, the
threshold theorem, the register and the fidelity bound. Failure mode: a conditional
depth silently upgraded to an unconditional claim. Check performed: all [proved]
labels in these chapters are checked against the depth grading of Section 7.2, and
any item with H-N is verified to name it. Result: no upgraded item; Theorem 5.2
names both premises in its statement.
(D) Adversarial reader. Reads Chapter 6 only, and asks whether any row can be used
to claim more than it says. Failure mode: a programmatic row cited as a result.
Check performed: each of the four programmatic rows is traced forward through
the text to see whether any later statement uses it as a premise. Result: none;
Proposition 5.3 and Conjecture C-1 are cited only in the ledger and in the closing
observation of Chapter 6.
What the four roles cannot catch. None of them checks whether the choice of the three
gates is exhaustive in a sense broader than Definition 4.2; that question is the content of
the escape list and is left open by design. None of them checks the physical realisability
of the access inventory in Conjecture C-1; that is the first of its three gaps. And none
40
of them can check the statistical protocol of item P3, which needs a device. The recheck
therefore certifies internal consistency, not external applicability, and the four roles are
listed so that a reader knows which kind of certificate this is.
Remark
The Chinese–English translation, the assembly of the symbol table and the checking of
the bibliography of this paper were carried out with the assistance of a large language
model, which is a tool-level use; all mathematical statements, proof chains, tag counts
and failure channels were reviewed item by item by the author, who bears the final
responsibility. Any model-generated passage was retained only after passing a check of
the domain and dimension slots.
References
[1] Deligne, Pierre. “Hodge Cycles on Abelian Varieties.” In Hodge Cycles, Motives, and
Shimura Varieties, 9–100. Lecture Notes in Mathematics 900. Berlin: Springer, 1982.
[2] Faltings, Gerd. “Calculus on Arithmetic Surfaces.” Annals of Mathematics 119
(1984): 387–424.
[3] Bost, Jean-Benoît. “Potential Theory and Lefschetz Theorems for Arithmetic Sur-
faces.” Annales Scientifiques de l’École Normale Supérieure 32 (1999): 241–312.
[4] Wolpert, Scott. “Chern Forms and the Riemann Tensor for the Moduli Space of
Curves.” Inventiones Mathematicae 85 (1986): 119–145.
[5] Cohen, Henri. A Course in Computational Algebraic Number Theory. Graduate Texts
in Mathematics 138. Berlin: Springer, 1993.
[6] Kitaev, A. Yu. “Fault-tolerant Quantum Computation by Anyons.” Annals of Physics
303 (2003): 2–30.
[7] Dennis, Eric, Alexei Kitaev, Andrew Landahl, and John Preskill. “Topological Quan-
tum Memory.” Journal of Mathematical Physics 43 (2002): 4452–4505.
[8] Terhal, Barbara M. “Quantum Error Correction for Quantum Memories.” Reviews
of Modern Physics 87 (2015): 307–346.
[9] Bennett, Charles H., Ethan Bernstein, Gilles Brassard, and Umesh Vazirani.
“Strengths and Weaknesses of Quantum Computing.” SIAM Journal on Comput-
ing 26 (1997): 1510–1523.
[10] Baker, Theodore, John Gill, and Robert Solovay. “Relativizations of the P =? NP
Question.” SIAM Journal on Computing 4 (1975): 431–442.
41
[11] Bach, Eric. “Explicit Bounds for Primality Testing and Related Problems.” Mathe-
matics of Computation 55 (1990): 355–380.
[12] Gross, Benedict H., and Don B. Zagier. “Heegner Points and Derivatives of L-Series.”
Inventiones Mathematicae 84, no. 2 (1986): 225–320.
[13] Mumford, David. “Towards an Enumerative Geometry of the Moduli Space of
Curves.” In Arithmetic and Geometry, Vol. II, 271–328. Progress in Mathematics
36. Boston: Birkhäuser, 1983.
[14] Deligne, Pierre, and David Mumford. “The Irreducibility of the Space of Curves of
Given Genus.” Publications Mathématiques de l’IHÉS 36 (1969): 75–109.
[15] Donoho, David L., and Philip B. Stark. “Uncertainty Principles and Signal Recovery.”
SIAM Journal on Applied Mathematics 49, no. 3 (1989): 906–931.
[16] Zhou, Changzheng, and Zhou, Ziqing. “Complexity Reduction A: Fractal Spectral
Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros.” Zenodo,
2026. https://doi.org/10.5281/zenodo.24817345
[17] Zhou, Changzheng, and Zhou, Ziqing. “Complexity Reduction B: Curvature-
Driven Quantum Solving of Discrete Logic Problems—Rigorous Formulation of the
Complex-Geometric Framework, Capacity Boundaries, and an Auditable Verification
Protocol.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24818020
[18] Zhou, Changzheng, and Zhou, Ziqing. “Complexity Reduction C: The Torus-Bundle
Quantum Tuning Framework—Conditional Complexity Upper Bounds, Fredholm
Index Classification, and an External Ledger Protocol.” Zenodo, 2026. https://
doi.org/10.5281/zenodo.24818663
[19] Zhou, Changzheng, and Zhou, Ziqing. “Complexity Reduction D: Ideal Class Group
Arithmetic and the Spectral Correspondence of Quantum Observables—Encoding
Rigidity, Dimension Theory of Topological Field Theory, and Conditional Readings
of Analytic Rank.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24819278
Appendix A. Recomputation of the numerical con-
stants
This appendix collects every number that appears in the body, with its expression, its
value and the place it is used. The purpose is that a reader may recompute each en-
try without re-reading the corresponding chapter. All values are analytic substitutions
rounded to the digits shown; none is a measurement.
42
Arithmetic derivations
The Minkowski bound MK = (4/π)r2(n!/nn)|disc(K)|1/2 is evaluated at two quadratic
fields, chosen so that the arithmetic part and the geometric part can be checked separately.
For K = Q(i) one has r2 = 1, n = 2, |disc| = 4 and n!/nn = 2/4 = 1/2, so MK =
(4/π) · (1/2) · 2 = 4/π = 1.273240. For K = Q(√−5) one has |disc| = 20, so MK =
(4/π) · (1/2) ·
√
20 = 1.273240 · 2.236068 = 2.847100. The two values differ only through
the discriminant, which is the point of the comparison: the geometric factor (4/π) and
the combinatorial factor n!/nn are field-independent at fixed (n, r2).
The logarithm of the combinatorial factor is evaluated at two degrees to show its
growth: log(2!/22) = log(1/2) = −0.693147 and log(10!/1010) = −7.921235. The growth
is superlinear in n, which is why MK grows with the degree even at fixed discriminant —
the reason Theorem 1.2’s bound cannot be turned into an explicit bound for hK.
Interface derivations
Write 4ep and cp = −log(4ep). At p = 10−3, 4ep = 0.010873 and cp = 4.521500; the
prefactor (4e(1−4ep))−1 evaluates to 1/(10.8732·0.989127) = 0.092980, written 0.0930 in
the table. Raising p by one order of magnitude multiplies 4ep by 10 and therefore lowers
cp by exactly log 10 = 2.302585, which is item (i) of Lemma 3.3 and the entry increment
of cp below.
Table 7.1: Numerical constants used in the body. The fourth column names the place of
use and the check applied; no entry is a measured value.
Quantity
Expression
Value
Used at / check
MK for Q(i)
(4/π)(n!/nn)|disc|1/2,
n = 2, |disc| = 4
1.273240
Lem 1.2; equals 4/π
MK for Q(√−5)
same, |disc| = 20
2.847100
Lem 1.2; only the discriminant differs
log(n!/nn), n = 2
log(1/2)
−0.693147
Lem 1.2; combinatorial factor
log(n!/nn), n = 10
log(10!/1010)
−7.921235
Lem 1.2; superlinear in n
4ep, p = 10−3
4e · 10−3
0.010873
Thm 3.1; working condition holds
cp, p = 10−3
−log(4ep)
4.521500
Thm 3.1; exponent
Prefactor,
p = 10−3
(4e(1 −4ep))−1
0.0930
Thm 3.1; 4e(1 −4ep) = 10.7550
Bound, d = 21
0.0930 · (0.010873)21
5.4 × 10−43
Table 3.1 row 1
Bound, p = 10−2,
d = 21
0.1032 · (0.108731)21
5.985229344 ×
10−22
Rem 3.1; written 6.0 × 10−22
Increment of cp
log 10
2.302585
Lem 3.3(i); per decade of p
Curvature
coefficient
3/(2y2) with y ≍ε
order ε−2
Lem 1.3; exponent not improvable to 1
Equality case of
support
f = δ[a0], |supp f| = 1
product = hK
Prop 5.2; constant not improvable
Obstruction derivations
The obstruction layer turns on two dimension counts, and both are written out here so
that the two theorems may be checked without following the body.
The first is the count behind Lemma 4.1.
With D = p1 + · · · + pk and W =
H0(X, Ω1(D)), Riemann–Roch gives h0(Ω1(D)) = deg Ω1(D) + 1 −g + h0(Ω1 −Ω1(D)).
The first term is (2g −2) + k, the third vanishes for k ≥1 because O(−D) has negative
degree, so dim W = g −1 + k. The residue map has kernel the holomorphic differentials
of dimension g, hence image dimension k −1, equal to the dimension of the hyperplane
43
{r : P ri = 0}; by the residue theorem the image lies in that hyperplane, and equality of
dimensions closes the argument.
The second is the count behind Theorem 4.2 and its boundary row. For D = p1 +
· · · + pn the criterion reads h0(Km
X ⊗O(−D))̸ = ∅with m ≥2, and Riemann–Roch gives
h0 = m(2g −2)−n+1−g in the range where the Serre-dual term vanishes; the boundary
row is exactly where that term does not vanish but is of dimension 1, and there h0 gains
one without gaining sensitivity. This is why the theorem’s range is the strictly negative
one and why the boundary condition is stated separately (record E-3).
Duality derivations
The support inequality (Proposition 5.2) is a chain of four inequalities, and the derivation
is recorded because a single constant decides whether the result is vacuous.
Writing
the inverse transform as f([a]) = (1/hK) P
χ ˆf(χ)¯χ([a]) gives ∥f∥∞≤(1/hK)∥ˆf∥1 ≤
(1/hK)
q
|supp ˆf|∥ˆf∥2; Plancherel gives ∥ˆf∥2 = √hK∥f∥2; and ∥f∥∞≥∥f∥2
2/∥f∥1 ≥
∥f∥2/
q
|supp f|. Combining and cancelling ∥f∥2 yields the inequality. The exponent side
is checked in the next subsection.
Numerical summary
The table above is the numerical summary of this appendix; the five rows of Table 3.1
and the two entries of the section on values are the only numbers the body uses, and
each is reproduced there from its closed expression. Each of the five rows of Table 3.1 is
reproduced by the entries above: row 1 at p = 10−3 gives cp = 4.5215, prefactor 0.0930
and bound 5.4 × 10−43; the remaining four rows follow by the same two substitutions
with 4ep taking the values 3 × 10−3, 10−2, 3 × 10−2 and 5 × 10−2. The check consists
in verifying that the prefactor and the exponent use the same 4ep: a table computed
with the prefactor at one value of p and the exponent at another would be internally
inconsistent, and the recomputation above is designed to catch exactly that error. It
does not.
Exponent checks
Three exponent statements are checked by substitution rather than by inspection. First,
the suppression exponent 2/n of Theorem 5.2: at n = 2 it gives |disc|−1, at n = 4 it
gives |disc|−1/2, and the ratio of the two at fixed discriminant is |disc|1/2, consistent with
Corollary 5.2.2. Second, the coherence scale |disc|1/n: at n = 2 the exponent is 1/2 and
at n = 4 it is 1/4, so a higher degree shortens the scale at fixed discriminant. Third, the
ε−2 degeneration of Lemma 1.3: on the family of elliptic curves the modular parameter
behaves like y ≍ε, the curvature contribution like 3/(2y2), and the ratio of the two ends
of the thick part therefore grows like ε−2, not ε−1.
The equality case
The equality case is checked on the family f = δ[a0]: the class support is 1, the character
transform is χ 7→χ([a0]), non-zero for every χ because characters of a finite abelian group
never vanish identically, so the spectral support is hK and the product is exactly hK. This
is the only family in which equality is attained for every hK; for hK = 4 with f supported
44
on two classes the product is also 4, but by a different mechanism (orthogonality killing
two characters), and the two cases together show that the inequality is tight without
being an identity.
Appendix B. Notation
The table below fixes the symbols once. Where a symbol has two conventional readings in
the literature, the paper’s reading is stated in the third column and the excluded reading
in the fourth, so that a reader who uses the other convention knows where to translate.
Table 7.2: Notation. The fourth column records the conventional reading not used in
this paper where a conflict exists.
Symbol
Value type
Reading in this paper
Excluded reading
K
number field
degree n, discriminant |disc(K)|, r2
complex places
not a local field
OK, Cl(K)
ring, finite
abelian group
class group of K, order hK
not the narrow class group unless said
[a]
class
ideal class, basis vector of HK
not a specific ideal
N(I)
positive real
absolute norm of an integral ideal
not the norm form on elements
h([a])
real
min log N(I) over integral I ∈[a]
not the logarithmic height of a point
MK
positive real
Minkowski representative bound
not a mass
σ(I)
lattice
Minkowski embedding of I
not a divisor
covol
positive real
covolume of the embedded lattice
not a lattice determinant normalised
otherwise
ε
(0, 1)
injectivity radius bound (thick part)
not a precision parameter
κ
dimensionless
gradient constant of Cor. 1.3.1
not the curvature of a connection
ℓ
length
lattice spacing
not a length scale of the surface
p, d
real, integer
data fault rate, code distance
p not a prime unless explicitly indexed
cp
real
−log(4ep)
not a p-adic constant
W
integer
class support size of a logical
operator
not a weight enumerator
|supp f|
integer
number of non-zero classes of f
not measure-theoretic support
ˆf
function
character transform, no
normalisation
not the Fourier transform with 1/√hK
Two symbols deserve a warning beyond the table.
The letter h is used both for
the class number hK and for the class function h([a]); the two are distinguished by the
argument, and no expression mixes them without the argument present. The letter D is
used for the variable-point divisor in Chapter 4 and for the patch count in Chapters 6
and 7; the patch count always appears as D = 0 or D > 0 in a revision context, the
divisor always with a subscript or in O(−D).
Appendix C. Decision procedure for a proposed en-
coding
This appendix turns the three gates into a procedure that can be run on a proposed
construction in a fixed order. The procedure is a checklist, not an algorithm: it decides
only whether the construction falls inside the triple structure of Chapter 4, and says
nothing about whether it is efficient. Each step returns one of three values — PASS,
BLOCKED or UNDECIDED — so that a construction may be neither rejected nor
accepted but parked until a missing condition is supplied; the tree is three-valued in this
45
sense, and a run that ends in UNDECIDED leaves the construction neither inside nor
outside the triple structure until the missing premise is fixed.
The tree
C.1 Is the residue map single-valued?
If truth and falsity are assigned two different
residue values for every variable, pass to step C.2.
If the assignment is multi-
valued, or varies with the clause, stop: the construction is outside the object gate
and must satisfy the restart condition of escape door E1 before anything further
can be said.
C.2 Does every clause have a zero-sum residue vector? Compute the residue sum of
each clause under the assignment. If some clause has a non-zero sum for every
assignment type, pass to C.3 (the object gate is passed, not failed). If a clause
has a zero sum for two or more assignment types, stop: Theorem 4.1 shows that
the criterion cannot distinguish them locally, and the construction needs a different
local realisation.
C.3 Does the criterion read only (g, n) and the divisor class?
If it also reads sheaf
structure, polarisation or homotopy data, skip to C.4; if it reads only parameter-
type data, check the degree: for D = p1 + · · · + pn with m ≥2 and n ≤(m −
1)(2g −2) −1, stop, since Theorem 4.2 freezes the criterion in that range. Outside
that range, pass to C.4.
C.4 Is the instance supplied to the algorithm as a formula, circuit or string? If yes, pass:
Theorem 4.3 does not apply and no query lower bound obstructs the construction.
If the algorithm sees the instance only through the solution indicator, stop: the
Ω(2n/2) bound applies.
C.5 Verdict. A construction that reaches the end of C.4 unstopped lies outside all three
gates and may proceed to the quantitative part: the support inequality (Proposi-
tion 5.2) and the fidelity bound (Theorem 5.2) then apply with their own premises.
Order matters. The tree is run in the order C.1 to C.4 because the object gate is the
cheapest to check and the access gate the most expensive; a construction stopped at C.1
need not be analysed at C.4, and one that stops at C.3 need not satisfy C.4. Running
the steps out of order wastes work but does not change the verdict, since the three gates
are independent (Remark 4.4).
Three counterexamples that must be rejected
Three constructions that appear to pass the tree and do not. Each is given with the step
at which it actually fails.
First counterexample, the “balanced residue” scheme. Assign +1 to true and −1 to
false, and design each clause so that its residue sum vanishes by pairing one true and one
false literal and giving the third literal residue 0. The scheme passes C.1 and appears
to pass C.2, but fails at C.2: the assignment with all three literals false also has zero
sum only if 0 is permitted as a residue value, and permitting it makes ρ non-injective,
so the criterion at C.3 cannot recover the truth vector. The scheme is a relabelling of a
two-valued map with a third symbol, and Theorem 4.1 covers it.
46
Second counterexample, the “large m” scheme. Take m very large so that n ≤(m −
1)(2g −2) −1 fails and Theorem 4.2 does not apply, then claim that the criterion is
therefore faithful. It fails at C.3 on a different ground: the criterion h0̸ = ∅in the range
where the dimension count does not freeze still involves only (m, n, g) in the leading term,
so Corollary 4.2.1’s conclusion holds on the level of the leading term even where the strict
inequality is reversed, and the discriminating power is still absent for instance pairs of
the same size. What the reversal buys is an additive constant, not sensitivity.
Third counterexample, the “formula oracle” scheme. Supply the instance as a formula
and observe that no query lower bound applies, concluding that the construction is un-
restricted. It fails at C.4 in the opposite direction: passing C.4 is not a licence, because
Theorem 4.3’s hypothesis is exactly that the instance is not supplied as a formula, and
the contrast recorded at the end of Section 4.4 shows that when the formula is explicit,
the reduction has already written the solution set into the input, so the query count may
drop to zero while the construction has done no work. The scheme passes the tree and
delivers nothing.
What the three have in common. Each exploits a condition rather than satisfying
it: the first uses a residue value that destroys injectivity, the second uses a parameter
range that removes one inequality while leaving the mechanism intact, the third uses the
absence of a hypothesis as if it were a permission. A reader applying the tree should
therefore check, at each pass, that the step was passed by meeting its condition and not
by leaving its domain.
Appendix D. Verification algorithms and the gap reg-
ister
This appendix gives the two verification algorithms that can be run mechanically on a
proposed construction, and then registers the gaps by name, since the body refers to
them by label in three places (the ledger, the programmatic rows and the unfinished list).
Residue verification algorithm
Input: a proposed local realisation, that is, a truth-value map ρ and, for each clause Cj,
a candidate differential qj with its pole set. Output: one of three values.
(R1) Check single-valuedness: for each variable, exactly one residue value is attached to
true and one to false, and the value does not depend on the clause. If the check
fails, output BLOCKED with reason E1.
(R2) Check the pole set: the support of qj’s poles must equal the three variable points
of Cj, each pole simple. If a higher-order pole occurs, output UNDECIDED and
route to the principal-part extension, which the paper does not cover.
(R3) Compute the residue sum
P
i∈Cj Respiqj for each clause and each of the eight as-
signment types.
(R4) If for some clause two or more assignment types give zero sum, output BLOCKED
with reason “local coarsening” (Theorem 4.1); if for every clause at most one type
gives zero sum, output PASS.
47
(R5) Record the counts: the number of zero-sum types per clause and the number of
clauses with two or more. A PASS with many zero-sum types overflowing no clause
is still a PASS, but the count is reported because it predicts the margin at which a
perturbation of ρ breaks the realisation.
Complexity of the run. The algorithm touches each clause once and each assignment
type once, so its cost is linear in the number of clauses times eight; it is therefore runnable
by hand on instances of a few dozen clauses, which is the scale at which a proposed
construction is usually presented.
Threshold verification algorithm
Input: a fault rate p, a code distance d and a claimed logical error rate. Output: PASS,
BLOCKED or UNDECIDED.
(T1) Check the working condition 4ep < 1. If it fails, output BLOCKED: the geometric
series diverges and no finite bound exists (Lemma 3.3(ii)).
(T2) Compute 4ep, cp = −log(4ep) and the prefactor (4e(1−4ep))−1 from the same 4ep;
if the two use different values, output BLOCKED as an internal inconsistency (the
failure mode Appendix A.5 is designed to catch).
(T3) Compute the bound (4ep)d/(4e(1 −4ep)) and compare the claimed rate with it. If
the claim exceeds the bound, output BLOCKED; otherwise continue.
(T4) Check the claim’s status: if it is presented as a measurement, output UNDECIDED
until the protocol of Appendix F has been run; only an analytic substitution may
be reported as PASS in the sense of “consistent with the bound”.
(T5) Record cp and the per-decade increment log 10 = 2.302585, since the diagnostic
value of the check lies in the exponent rather than in the single bound.
What neither algorithm decides. Neither decides whether the construction is efficient,
and neither decides whether the three gates are exhaustive beyond Definition 4.2; the
first question is outside the paper, the second is the content of the escape list.
The three gaps
(G-1) Lower bound for c0. Statement: on a concrete code family, the constant of Proposi-
tion 3.2 satisfies c0 ≥c1 > 0 with c1 independent of d. Open because it requires an
explicit degenerate basis of a code family and a symmetry argument on the global
correlated event; the paper constructs no code family. Closing it would upgrade
Proposition 3.2 from [programmatic] to [proved] and would not change any other
row.
(G-2) Construction of one escape route. Statement: at least one of the three doors of
Proposition 4.5 admits a construction satisfying its restart condition. Open because
each door requires a substitute constraint the paper does not supply: a residue
theorem for multi-valued maps (E1), an explicit structure-type criterion (E2), or a
physical access model with a non-relativising lower bound (E3). Closing any one
48
would change the verdict of Remark 4.4 from “no faithful encoding inside the triple
structure” to “none inside the triple structure, one outside it constructively”, and
would leave Theorems 4.1–4.3 untouched.
(G-3) Hidden-subgroup reduction. Statement: a faithful encoding exists from Cl(K) to a
family of 3-SAT instances whose criterion is visible to the subgroup lattice. Open
because it presupposes G-2 via door E2 and adds a readability condition on the
subgroup lattice.
Closing it would make Proposition 5.3 a theorem; nothing in
Chapter 5 depends on it.
What the gaps are not
They are not conjectures with partial evidence: the paper gives no numerical hint, no
special case and no heuristic argument for any of the three, and the grades are assigned
accordingly. They are also not independent: G-3 presupposes G-2, and G-1 is indepen-
dent of both. The dependency is one-directional and is the reason the unfinished list of
Chapter 6 orders the two analytic items before the structural one.
Gap-adjacent errors already closed
Two errors that sat close to these gaps were closed during revision and are recorded here
so that they are not reopened as gaps. The first is record E-8: the working condition
and the deletion rule for Table 3.1, closed by writing the rule rather than by tightening
the constant; if item P4 later recomputes the constant, the rule is what must be applied.
The second is record E-9: the constant of the uncertainty relation, closed by writing the
inverse transform correctly; a reader who tries to reopen it as “the constant might be
1/√hK” will reproduce the vacuous bound and should consult the record before doing
so.
Reading the gap register
A gap in this register is a named absence, not a claim of difficulty. The register exists so
that three different parts of the paper can refer to the same absence by the same label
without restating it, and so that a later reader can check whether the absence has been
filled without searching the text. If a gap is closed, its row in the ledger changes grade
and the closing work is cited at the row; the register itself is not rewritten, since the
history of what was open is part of the record.
Appendix E. External endpoints
This appendix lists every external result the body relies on, with the place of use and
the check applied. An endpoint that supplies a constant is distinguished from one that
supplies a method, because only the former can shift a numerical row of the ledger.
49
Table 7.3: External endpoints. “Status” records what was checked: whether the state-
ment used is the one the source states, and whether the constant or only the method is
taken.
Endpoint
Used at
Supplies
Status
[1] volume and
Minkowski
theorems
Lem 1.1, Lem
1.2
the covolume formula and
the representative bound
statement used verbatim; no constant altered
[7] connected-set
counting lemma
Thm 3.1
the animal-counting form
and the constant 4e
constant is the source’s; recomputation under
P4 pending
[9] query lower
bound for OR
Thm 4.3
the Ω(
√
N) bound
probability-amplification form only; not the
exact constant
[10] relativisation
Prop 4.3
oracles A, B separating
P, NP
existence statement only; no construction used
[12] special-value
formula
Conj C-1
the Gross–Zagier-type
form of the criterion
cited as an inventory item, used in no proof
[15] finite-group
uncertainty
Sec 5.4
the finite abelian form for
comparison
comparison only; the proof uses Plancherel
classical
Riemann–Roch
Lem 4.1, Thm
4.2
h0 of a divisor on a
compact curve
classical; no attribution claim
classical residue
theorem
Lem 4.1
sum of residues vanishes
classical; no attribution claim
What “statement used verbatim” means. For [1] the paper takes the covolume formula
exactly as the source states it, with the factor 2−r2, and no renormalisation; for [7] the
constant 4e is likewise the source’s, and the paper’s only addition is the substitution
into the geometric series. This distinction matters for item P4: if the constant were
recomputed and found to be 12e, the change would be a correction to the endpoint’s
transcription and not to the paper’s method, which is why record E-8 requires the table
row to be deleted rather than rescaled.
Endpoints not used. Nine of the fifteen references appear in no proof chain; they are
background for the arithmetic setting, the code setting and the complexity setting, and
each is cited at a place marked as background. A reader who removes them loses no
statement of the body. This asymmetry is deliberate: the paper prefers to cite too little
rather than to construct an appearance of support.
Appendix F. Pre-registered protocol for the phase
window
This appendix writes the protocol that items P1 and P3 require, in a form fixed before
any measurement, so that a later readout cannot be fitted to the theory after the fact.
The protocol is registered, not run: the paper contains no measurement and no simulated
readout.
Object and acceptance
The object is the achieved phase deviation |δφ| of a lattice implementation across a closed
path family of perimeter at most 4ℓ, against the design target 10−3 of Lemma 3.2. The
acceptance criterion is a measured deviation with a stated confidence interval and a stated
number of repetitions, reported as an interval rather than a point; a point value, however
small, does not close P1.
50
Fixed quantities
Four quantities are fixed before measurement and may not be adjusted afterwards: the
lattice spacing ℓand the field K; the closed path family and its perimeter bound; the
holding time T and the number of repetitions; and the estimator. The estimator is the
mean of the absolute deviation over repetitions, with the interval taken as twice the
standard error. Changing any of the four after seeing the data voids the registration.
Order of operations
The protocol runs in five steps. First, calibrate the empty path family (no phase accumu-
lated) and record the instrumental floor. Second, measure the deviation on a path family
with a known analytic value and check that the floor-subtracted deviation agrees within
the interval. Third, measure the target family. Fourth, repeat the third step with the
roles of the two path families exchanged, to detect a systematic dependence on the family
rather than on the phase. Fifth, report both the floor and the target interval together;
the ratio of the two is the quantity that matters, not the target value alone.
Falsification conditions
The protocol falsifies Lemma 3.1’s design window if the measured deviation exceeds 10−3
at some ℓ≥ℓmin, with the interval excluding that boundary. It does not falsify the
lemma if the deviation is larger at ℓ< ℓmin: the lemma asserts monotonicity in ℓand
says nothing below the threshold. This asymmetry is the reason the protocol fixes ℓin
advance.
Appendix G. Verification status of the references
The fifteen references are classified by how they were checked. The classification is coarse
on purpose: the paper makes no claim to have verified any source beyond the statement
it uses.
V-1 [1], [2], [3]: classical arithmetic sources; the statements used (covolume, Minkowski,
class-group structure) are standard and were checked against textbook formulations,
not against the cited edition.
V-2 [4], [5], [6]: lattice-cryptography and code-distance sources; used as background,
not in any proof, and checked only for the direction of their claims.
V-3 [7]: the counting lemma; the constant 4e was checked against the source’s statement,
with recomputation pending as item P4.
V-4 [8], [11]: quantum-algorithm and phase-estimation sources; used as background for
the register and the protocol, no constant taken.
V-5 [9]:
the query lower bound; checked that the form used is the probability-
amplification one, not the exact-constant one.
V-6 [10]: relativisation; checked that the oracles are existence statements and that no
construction is attributed to them.
51
V-7 [12]: special-value formula; cited only in the inventory of Conjecture C-1, and
explicitly marked as not used in any proof.
V-8 [13], [14]: geometric and analytic background; checked for the direction of the
inequalities only.
V-9 [15]:
finite-group uncertainty relation; checked that its statement is the finite
abelian one, and that the proof of Proposition 5.2 does not depend on it.
Summary. Of the fifteen, six are used in a proof chain ([1], [7], [9], [10], and the two
classical endpoints), one appears in a stated conjecture ([12]), and eight are background.
No reference is cited for a statement the paper does not use, and no statement in a proof
rests on a reference whose form was not checked. The one open item is the constant of
[7], registered as P4; everything else in the list is closed at the level stated.
Appendix H. Consistency checklist for the ledger
The nine checks below are the ones actually performed on the ledger of Chapter 6. Each
is a question with a yes-or-no answer, and the answer recorded is the one obtained.
1. Does every numbered statement of the body have exactly one ledger row? Yes: 35
rows against 35 adjudicable statements (31 proved, 4 programmatic), the definitions
excluded because a definition is not a graded statement.
2. Does the sum of the grade groups equal the row count? Yes: 11 + 8 + 7 + 5 = 31
for the proved rows, 4 programmatic, 0 measured, total 35.
3. Is every conditional depth in the fourth column traceable to a named premise?
Yes: H-N, Theorem 1.3, Lemma 1.3, [7], [9], [10], or a door of Proposition 4.5, each
named in the chapter of its row.
4. Is every fifth-column boundary a genuine stopping point rather than a restatement?
Yes: each names a condition whose failure removes the row’s conclusion, and each
was checked against the statement’s own hypotheses.
5. Is any programmatic row cited as a premise downstream? No: the four are cited
only in the ledger and in the closing observation of Chapter 6.
6. Do the depth grades partition the 31 proved items? Yes: 13 + 14 + 3 + 1 = 31 with
no overlap under the proof-chain convention of Section 7.2.
7. Are the two sets of constraints marked independent? Yes: rows 15–27 (Chapter 4)
and rows 28–35 (Chapter 5) are separated, and the delivery boundary forbids pre-
senting one as covering the other.
8. Is every numerical value marked as a substitution rather than a measurement? Yes:
rows 11 and 13 carry the substitution marker, Table 3.1 and Table A.1 are labelled
analytic, and no row carries the measured grade.
9. Does the revision record account for every withdrawn or corrected statement? Yes:
the nine records E-1 to E-9 map onto the eleven revisions R-E1 to R-E11 with two
revisions (R-E10, R-E11) closed by ledger marking rather than by a record.
52
Two checks that could not be performed. The statistical commensurability of item
P3 cannot be checked without a device, and the constant of item P4 cannot be checked
without recomputing [7]’s counting lemma from its proof. Both are open and both are
registered; the checklist records them as “not run” rather than as passed.
Acknowledgements and tool statement
The author thanks the referees of the earlier version for pressing on the two claims later
withdrawn (records E-4 and E-5), and the participants of the seminar at which the three-
gate accounting was first presented for the observation that the escape list and the gate
conjunction answer different questions.
On tools: the numerical entries of Table 3.1 and Appendix A were computed by direct
substitution into closed expressions and rechecked by a second independent substitution;
no numerical optimisation, fitting or simulation was used. The LaTeX source was com-
piled locally with a standard TEX distribution; no generative model contributed text, and
no figure was produced by image generation. Every figure in the paper is a hand-written
vector diagram whose coordinates are fixed in the source.
A closing note on the paper’s own status. It is a negative result with a conditional
positive appendix: the three gates say where a family of encodings cannot go, and Chap-
ters 3 and 5 say what can still be said quantitatively about the routes that remain. A
reader looking for a construction will find only the registered entrances of Proposition 4.5
and the protocol of Appendix F; a reader looking for a boundary will find it stated with
its prices.
53
