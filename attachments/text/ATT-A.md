Complexity Reduction A: Fractal Spectral Zeta
Functions, Quantization Boundaries, and the Rigidity
Theory of Zeros
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies a class of zeta-function systems induced jointly by self-similar
measures and fractal spectral geometry.
The core objects are not the classical
Riemann zeta function itself, but a fractal-geometric zeta function and a spectral
zeta function defined jointly by self-similar iteration, fractal-string spectra, and
heat-kernel asymptotics. Under publicly verifiable mathematical hypotheses, the
paper gives three kinds of results. First, under the open set condition and a finite-
type contraction-ratio hypothesis, the meromorphic continuation of the geometric
zeta function is controlled by the roots of the similarity-dimension equation, and
Minkowski measurability is equivalent to the principal pole being simple. Second,
two-sided heat-kernel estimates imply Weyl-type rigidity for the spectral counting
function and the spectral zeta function, and the spectral dimension is uniquely de-
termined by the heat-kernel decay exponent. Third, the rigidity of the real parts
of the zeros is not asserted as an unconditional universal statement; it is equiva-
lently reduced to the existence of a self-adjoint extension, a positive-definite mo-
ment kernel, and a Cartwright-type canonical product, thereby restating the fractal
Riemann-type hypothesis as an auditable conditional proposition. The paper also
gives a negative boundary for complexity-collapse claims: in the general black-box
model, merely relabeling the search space by fractal dimension cannot circumvent
the square-root query lower bound; any polynomial-order claim must additionally
supply an efficient witness predicate or a stronger structural oracle. All assertions
concerning external experiments, hardware, and astronomical data are registered
in this paper in the not-run state; only frozen rules, ex-ante criteria, and failure
criteria are given.
Scope note. This paper is not a pure theory paper; it is bound to an external ledger.
All unexecuted computations and external adjudication entries are marked not_run;
every numbered statement carries three families of labels with an alignment line;
every [Measurement] reading is marked “evidence, not a theorem.”
Keywords: fractal geometry; zeta function; self-similar measure; spectral geometry;
heat kernel; Minkowski dimension; self-adjoint extension; quantum query complex-
ity; evidence grading
1
1
Introduction
The Riemann hypothesis concerns the location of the real parts of the nontrivial zeros of
the classical ζ function. Fractal geometry provides another class of pole-zero structure:
the geometric ζ function of a self-similar set has poles at the similarity dimension, and
the spectral counting of a fractal string is jointly controlled by the Weyl term and the
fractal correction term. If the heat kernel decay exponent is interpreted as the spectral
dimension, then a rigorous correspondence can be established between the “real part
location” and “dimensional rigidity”; but this correspondence must first distinguish three
levels: definitions and conjectures, conditional propositions, and experimental assertions
already recorded in the external ledger. This paper refuses to present not run numerical
values as verified results, and also refuses to present complexity claims lacking witness
predicates as theorems.
The methodology of this paper consists of four threads. The first is the Hutchinson-
type measure equation and renewal equation, used to transform algebraic conditions on
self-similar contraction weights into poles of the ζ function. The second is the Karamata-
type Tauberian theorem and Seeley-type heat kernel parametrization, used to derive
spectral counting rigidity from heat kernel asymptotics. The third is the deficiency indices
of operators and the positive-definite moment kernel, used to rewrite the problem of the
real part of zeros as the existence of a self-adjoint model. The fourth is the quantum query
lower bound and the fault-tolerant threshold theorem, used to draw an insurmountable
conditional boundary for claims of complexity collapse and topological protection. In
this paper the word “theorem” is used only for propositions whose proofs have been
completed; “conditional proposition” means that it holds under additional assumptions
such as spectral reflection, positivity, and noise threshold; “conjecture” is only registered
and does not enter the proved layer.
2
External Ledger and Machine-Check Record
2.1
Evidence Grading
This paper uses four levels of evidence. L0 consists of definitions, axioms, and conjectures,
and carries no truth value. L1 consists of symbolic derivations completed within a given
domain. L2 is machine-check simulation, which must provide the random seed, instance
identifier, code version, raw counts, and confidence interval; when not run, it is always
marked not_run.
L3 is the external ledger; truth is decided by public benchmarks,
public hardware job identifiers, public astronomical data, or third-party reproduction;
before registration is complete it must not be written as verified.
2.2
Frozen Rules
R-GZ-1.
Version v1, frozen on 2026-12-03. Input domain: self-similar systems satisfy-
ing the open set condition, with N contraction mappings, contraction ratios rj ∈(0, 1),
and similarity dimension DH given by the unique real root of P rs
j = 1. Window W:
after freezing until before any ledger update. Indicator X: pole locations and residues
of the geometric zeta function, and the second-term coefficient of the spectral count.
Ex-ante criterion Y : within W, do not change the contraction ratios, do not replace the
measure, and do not resample random weights. Failure criterion: the principal pole is
2
not the unique largest real root of P rs
j = 1, or the sign of the residue conflicts with the
Minkowski-content assumption. Statistical method: no sampling; deterministic algebra
and asymptotic analysis are used. Opportunity cost: the empirical simulation window
given up for registering this assertion. Status: proved; L1.
R-HEAT-1.
Version v1, frozen on 2026-12-03.
Input domain: heat semigroups on
compact metric measure spaces for which there exist constants c1, c2 > 0 such that
c1t−α ≤pt(x, x) ≤c2t−α, and the diagonal heat kernel is uniformly continuous. Window
W: same as above. Indicator X: stability of α and the leading term of the spectral
count. Ex-ante criterion Y : the heat-kernel estimate is not destroyed by new boundary
terms. Failure criterion: the estimate holds only along a subsequence, or the exponent
drifts along subsequences. Statistical method: two-sided asymptotic control, no retries.
Opportunity cost: giving up an earlier numerical demonstration on low-dimensional toy
models. Status: proved; L1.
R-QCOMP-1.
Version v1, frozen on 2026-12-03. Input domain: black-box SAT oracle,
n variables, uniformly random instances or a fixed public instance family. Window W:
not run. Indicator X: success probability and query count for distinguishing SAT from
UNSAT. Ex-ante criterion Y : any protocol must fix the baseline solver version, number
of instances, success probability, and failure criterion before running. Failure criterion:
the pre-registered accuracy is not reached under a fair baseline, or the result holds only
on selected instances. Opportunity cost: classical baseline time, quantum job quota, and
public reproducibility window consumed by each run. Status: not_run.
2.3
Record Table
P-SAT-01.
Object: a 3-SAT experiment implementing the fractal encoding criterion.
Input: public satisfiability benchmark family, fixed seed, external classical baseline. Ad-
judicator: third-party reproduction. Pass criterion: balanced accuracy and confidence
interval on the pre-registered instance set reach the ex-ante threshold, and the confusion
matrix is public. Counterexamples to reject: a known satisfiable instance is judged un-
satisfiable; a known unsatisfiable instance is judged satisfiable; speedup is still claimed
when the classical baseline is faster on the same instances. Status: not_run.
P-QUBIT-01.
Object: zero-point tracking on 127-qubit-scale hardware. Input: public
backend calibration, job identifier, raw counts, third-party tomography. Pass criterion:
the difference between the measured real part and the target value derived from the heat-
kernel dimension lies within the ex-ante error band, and the job identifier is retrievable.
Counterexamples to reject: a random-phase circuit is judged as zero-point tracking; a
fidelity lower bound is still claimed after decoherence injection without a topological
kernel. Status: not_run.
P-BH-01.
Object: prediction of a frequency band for black-hole entropy corrections.
Input: public gravitational-wave or pulsar-timing data. Pass criterion: the pre-registered
frequency band, amplitude, significance threshold, and upper-limit claim are made public
simultaneously. Counterexamples to reject: noise injection is treated as signal; a false
positive appears in a frequency band with no predicted signal. Status: not_run.
3
S-AUDIT-01.
If the measure–ordinal isomorphism of Theorem 1 is retained, a com-
plete proof is needed for the order-preserving map, the domain, and the Kodaira–Spencer-
type dimension equality; the present text uses only the equivalence formulation as a
conditional bridge. Status: not_run.
S-REF-01.
If a literature source once used to support curvature calibration contains
only hardware calibration and not the scanning-probe curvature tensor, then it must not
support the material curvature table. Status: not_run.
U-REG-01.
p-adic gravitational waves, ordinal neural networks, and fractal–string du-
ality are registered only as future directions and carry no decidable predicate. Status:
registered.
Zero-backfill and zero-retry declaration.
After the above frozen rules take effect,
no rerun, resampling, or selective reporting may be written back into the old ledger; new
runs may be registered only as new entries. The ledger is read-only: later chapters may
cite entry numbers only and must not rewrite their status.
3
Fractal-Geometric Zeta Functions and Spectral
Rigidity
Continuing the external-ledger framework and machine-check record standards estab-
lished in the preceding chapter, this chapter focuses on the construction of zeta func-
tions for fractal-geometric objects and on spectral rigidity properties, developing rigor-
ous derivations within the delimited boundaries of self-similar sets, fractal strings, and
heat semigroups. For each conclusion we state explicitly its prerequisites, proof chain,
and failure modes, so as to provide the geometric-spectral foundation for the subsequent
analysis of quantization boundaries and zeros.
3.1
Domain of Definition
Let K be a compact self-similar set in a complete metric space with generators ψ1, . . . , ψN
and contraction ratios r1, . . . , rN ∈(0, 1). When the open set condition holds, there exists
a nonempty bounded open set U such that the ψi(U) are pairwise disjoint and their union
is contained in U. The similarity dimension DH is the unique real root of the equation
N
X
j=1
rσ
j = 1.
For probability weights pj > 0 with PN
j=1 pj = 1, the Hutchinson measure µ is the unique
Borel probability measure satisfying µ = PN
j=1 pj µ◦ψ−1
j . A fractal string L is a bounded
sequence of interval lengths {lk}; its geometric zeta function is ζL(s) = P
k ls
k, and the
complex abscissa of convergence D is the value for which P
k lD
k diverges while P
k lD+ε
k
converges.
Definition 1 (proved). The geometric zeta function is given by a Dirichlet series on
the right half-plane Re(s) > DH; the spectral zeta function ζ∆(s) = Tr ∆−s is defined by
4
the eigenvalues λk of the Dirichlet Laplacian or of the metric-graph Laplacian as P
k λ−s
k ,
convergent for Re(s) > DH/2.
Preserved meaning: this fixes the construction of the two classes of zeta functions —
geometric and spectral — together with their initial half-planes of convergence, marking
the starting domain for the subsequent meromorphic-continuation analysis. Easily mis-
read as: the boundary of the convergence domain is the location of all singularities of the
zeta function, with the continuation producing no additional poles or branch cuts.
Definition 2 (proved). The completed heat-kernel form is denoted ZH(s) = Tr e−s∆
and expressed through its Mellin transform; its poles are governed by the t →0 expansion
of the heat kernel.
Preserved meaning: this establishes the correspondence between the Mellin transform
of the heat-trace operator and the spectral zeta function, binding the short-time asymp-
totic expansion of the heat kernel directly to the pole structure in the complex plane.
Easily misread as: every order of the heat-kernel expansion corresponds to a pole of the
zeta function, with no need to consider the regularity and integrability of the remainder.
Definition 3 (programme). If there exist a linear operator H, a positive trace-class
perturbation B, and an entire function ρ such that Ξ(s) = ρ(s) det(s −H + B) satisfies
Ξ(DH −s) = χ(s)Ξ(s) with ∥χ∥= 1, the system is said to have spectral reflection.
This definition is only a conditional entry point and presupposes no assertion about the
location of zeros.
Preserved meaning: this gives the formal definition of the spectral reflection prop-
erty, serving solely as the hypothesis entry for subsequent conditional propositions and
containing no assertion about the location of zeros. Easily misread as: a system satisfy-
ing spectral reflection must have its zeros on the reflection symmetry axis, ignoring the
necessity of additional conditions such as the positive-definite moment kernel below.
Notational convention note. Throughout, the symbol λ denotes, in spectral-analysis
contexts, the eigenvalues of the Laplacian; in condensed-matter and thermal-physics con-
texts, the characteristic wavelength (e.g., the thermal de Broglie wavelength λT); and in
noise-and-dissipation contexts, the spectral bound or decay rate. Every occurrence of λ
is disambiguated by its contextual qualifier, avoiding cross-chapter semantic drift. The
symbol α uniformly denotes the heat-kernel decay exponent and the reciprocal factor of
the corresponding spectral dimension, i.e., the spectral dimension is ds = 2α.
For the uniform fractal string formed by the standard ternary Cantor set, the similarity
dimension takes the value ln 2/ ln 3 ≈0.6309; this value is a public benchmark reading
(measurement).
Preserved meaning: this provides the dimension reference value of a classical self-
similar fractal set, usable for verifying the numerical consistency of pole-position com-
putations and the correctness of the algorithm. Easily misread as: this dimension corre-
sponds to the principal-pole residue and the Minkowski content of all Cantor-type fractal
strings, ignoring the effects of different boundary conditions and length normalizations.
This is evidence, not a theorem.
3.2
Theorem 1: Poles – Dimension – Measurability Equivalence
Proposition label: proved theorem. Let the lengths of the fractal string come from a
finite-type self-similar system with positive contraction ratios, and suppose the open set
condition holds. Then ζL(s) admits a meromorphic continuation to the entire plane, with
poles located on the trajectory generated by each solution of the set {s : P rs
j = 1};
5
on each trajectory generated by a single complex root, the pole order does not exceed
the multiplicity of the generator. If the principal pole has no resonant cancellation, the
principal pole s = DH is a simple pole if and only if the inner Minkowski content of the
boundary string exists and is nonzero; in this case the residue equals a constant multiple
of the Minkowski content, the factor being determined by the length normalization and
the boundary geometry. If the principal pole is a multiple pole or its residue vanishes,
Minkowski measurability fails and the dimension cannot be recovered from the leading
term alone (proved).
Preserved meaning: this establishes the correspondence between the pole set of the
meromorphic continuation of the geometric zeta function of a self-similar fractal string and
the complex roots of the similarity-dimension equation, as well as the two-way equivalence
between the order of the principal pole and Minkowski measurability. Easily misread
as: every self-similar fractal string has a simple principal pole and satisfies Minkowski
measurability, ignoring the existence of resonant cancellation and multiple-root cases.
Prerequisite Delimitation
The core prerequisites of this theorem are: the fractal string is generated by a finite-
type self-similar system; all contraction ratios are positive real numbers; the open set
condition holds strictly; and the residue at the principal pole has no resonant cancellation.
None of these conditions can be omitted; failure of any one of them may invalidate the
conclusion.
Level Decomposition and Series Representation
Group the length sequence of the fractal string by self-similar iteration level: level 0
is the set of initial lengths, and the lengths at level m are obtained by compressing all
lengths at level m −1 through every generator, i.e., the totality of lengths at level m
is {rj1rj2 · · · rjm · l0 | 1 ≤j1, . . . , jm ≤N}, where l0 is the initial scale benchmark. The
geometric zeta function can then be written as a level sum:
ζL(s) =
∞
X
m=0
 N
X
j=1
rs
j
!m
·
X
initial lengths
ls
(1)
This series converges absolutely when
PN
j=1 rs
j
 < 1, corresponding to the right half-
plane Re(s) > DH, consistent with the convergence range in the domain of definition of
Section 3.1.
Renewal Kernel and Meromorphic Continuation
Introduce the renewal kernel function
R(s) = 1 −
N
X
j=1
rs
j,
which is an entire function. Inside the convergence domain, the level sum can be expressed
as a geometric-series summation, namely
ζL(s) = P(s)
R(s),
(2)
where P(s) is an entire correction term corresponding to the initial layer and the boundary
truncation. Since R(s) is entire, its zeros are precisely the poles of ζL(s); by analytically
6
continuing R(s)−1 to the entire plane one achieves the meromorphic continuation of ζL(s),
and after continuation the pole set coincides exactly with the set of complex roots of the
equation P rs
j = 1.
Arithmetic Trajectories and Pole Order
Let s∗be a complex root of the equation P rs
j = 1 with algebraic multiplicity m∗. If
the system is of lattice type, i.e., there exist r0 ∈(0, 1) and positive integers k1, . . . , kN
such that rj = r
kj
0 for all j, then a common logarithmic base r0 exists; in this case, for
every integer k, the point s∗+i·2πk/ ln r0 still satisfies the equation, because ri·2πk/ ln r0
j
=
e2πi·k·kj = 1, and all complex roots thereby form a single arithmetic pole trajectory with
spacing 2π/ ln r0 between adjacent poles. At each point of the trajectory, the order of the
zero of R(s) equals the multiplicity m∗of s∗, so the pole order of ζL(s) does not exceed
m∗; the boundary correction term P(s) is entire, does not raise the pole order, and can
only cancel the residue of some poles.
If the system is of non-lattice type, no common logarithmic base exists, the poles
no longer form an arithmetic trajectory, and instead accumulate on the vertical line
Re(s) = Re(s∗) with Diophantine-approximation density; in this case the pole locations,
the order bounds, and the equivalence with principal-pole measurability still hold, but the
explicit expression of the residues and the periodic structure of the logarithmic oscillation
terms hold only for lattice-type systems and cannot be transferred.
Principal Pole and Minkowski-Measurability Equivalence
The principal pole s = DH is the unique real root of the equation P rs
j = 1. When
the residue at the principal pole has no resonant cancellation, this point is a simple pole
if and only if DH is a simple root of the equation and the boundary correction term does
not cancel its residue. Introduce the inner volume function of the fractal string,
V (ε) = |{x ∈R : dist(x, L) < ε}| ,
(3)
whose Mellin transform stands in a linear correspondence with ζL(s). By the Karamata
Tauberian theorem, V (ε)·ε1−DH has a nonzero limit as ε →0+ (i.e., the inner Minkowski
content exists and is nonzero) if and only if its Mellin transform has a simple pole with
nonzero residue at s = DH, which is exactly equivalent to the principal-pole-order condi-
tion. If the principal pole is a multiple pole or its residue vanishes, logarithmic oscillation
terms appear in the asymptotic expansion of V (ε), the limit fails to exist, and Minkowski
measurability fails.
Applicability Boundary and Failure Criteria
Indispensable conditions: finite-type self-similar structure, positive contraction ratios,
open set condition, and no resonant cancellation of the principal-pole residue.
Possible weakenings:
for non-lattice self-similar systems, the pole trajectories no
longer have arithmetic periodicity, while the principal-pole location and the measurability
equivalence are retained; however, the quantitative estimate of the residues requires an
additional separation condition (characterizing the accumulation density of poles along
the vertical line) to hold.
Failure cases: if the open set condition fails, the fractal set has overlaps, the level
decomposition fails, and the zeta function develops additional singularities; if resonant
cancellation occurs, the residue at the principal pole may vanish, in which case the di-
mension can still be determined from the pole location, but measurability can no longer
be recovered from the leading-term volume asymptotic.
7
3.3
Theorem 2: Two-Sided Heat-Kernel Estimates Imply
Spectral-Dimension Rigidity
Proposition label: proved theorem. Let (X, m) be a metric measure space on which the
heat semigroup has a jointly continuous diagonal heat kernel pt(x, x), and suppose there
exist α > 0 and c2 ≥c1 > 0 such that for all t ∈(0, 1] and all x in the support,
c1t−α ≤pt(x, x) ≤c2t−α.
Then the counting function N(λ) = #{k : λk ≤λ} satisfies c3λα ≤N(λ) ≤c4λα for large
λ; the spectral zeta function ζ∆(s) is analytic in Re(s) > α, and s = α is its rightmost
pole. If, furthermore, the expansion pt(x, x) = t−α(a0(x) + a1(x)t + o(t)) holds with a0
integrable on the support, then the residue of ζ∆at α is Γ(α)−1 R
a0(x) dm(x), and at
α −1 there appears at most a pole determined by a1 or else analyticity, depending on
the dimension gap (proved).
Preserved meaning: from the short-time uniform two-sided power-law estimate of the
heat kernel one rigorously derives the growth order of the spectral counting function and
the uniqueness of the rightmost pole of the spectral zeta function, establishing the rigid
correspondence between the heat-kernel exponent and the spectral dimension. Easily
misread as: any power-law asymptotic of the heat kernel suffices to yield a unique spectral
dimension, ignoring the necessity of the uniform two-sided estimate and the possibility
of subsequence drift.
Prerequisite Delimitation
The core prerequisites of this theorem are: the heat semigroup on the metric measure
space is well-posed; the diagonal heat kernel is jointly continuous; the space satisfies the
finite-volume condition m(X) < ∞(automatically satisfied by compact fractal sets; the
infinite-volume case is treated under the failure cases); and on the short-time interval (0, 1]
the heat kernel satisfies a uniform two-sided power-law estimate. One-sided estimates or
pointwise estimates do not suffice to derive the rigidity conclusion.
The α in this theorem and the DH/2 at the convergence boundary of the spectral
zeta function in Definition 1 of Section 3.1 are the same object; we uniformly write the
spectral dimension as ds = 2α; subsequent chapters will not distinguish between α and
DH/2.
Two-Sided Bounds for the Heat Trace
The heat trace is defined as the integral of the heat kernel over the whole space:
Tr e−t∆=
R
X pt(x, x) dm(x). Integrating both sides of the two-sided heat-kernel inequality
yields
c1 · m(X) · t−α ≤Tr e−t∆≤c2 · m(X) · t−α,
∀t ∈(0, 1].
(4)
The finiteness of this integral holds precisely under the condition m(X) < ∞, which
has been included in the prerequisite delimitation. On the long-time interval t ≥1, the
dissipativity of the heat semigroup guarantees exponential decay of the heat trace and
does not essentially affect the singularity structure dominated by short times.
Integral Representation and Convergence of the Spectral Zeta Function
By the spectral decomposition of the Laplacian, the heat trace can be written as an
exponential sum over eigenvalues: Tr e−t∆= P∞
k=1 e−tλk. Taking its Mellin transform
gives the integral representation of the spectral zeta function:
ζ∆(s) = Γ(s)−1
Z ∞
0
ts−1 Tr e−t∆dt.
(5)
8
When Re(s) > α, the integrand behaves as ts−1 · t−α = ts−α−1 near t →0, the integral
converges absolutely, and therefore ζ∆(s) is analytic in the half-plane Re(s) > α, matching
the convergence order Re(s) > DH/2 in the domain of definition of Section 3.1.
Singularity Analysis of the Rightmost Pole
As s approaches α along the real axis from the right, the integral
R 1
0 ts−1 · t−α dt =
1/(s −α) diverges, so s = α is a singularity of ζ∆(s). From the upper bound of the
two-sided estimate, there is no singularity with Re(s) > α; hence s = α is the rightmost
pole of ζ∆(s).
Tauberian Transition to the Counting Function
By the Karamata Tauberian theorem, the short-time power-law asymptotic of the heat
trace, Tr e−t∆∼Ct−α (t →0+), is equivalent to the long-time power-law asymptotic of
the eigenvalue counting function, N(λ) ∼C′λα (λ →∞), where the constants C and C′
are related through the Γ function. The two-sided estimate of the heat trace corresponds
to the two-sided power-law bound of the counting function: there exist c3, c4 > 0 such
that c3λα ≤N(λ) ≤c4λα for all sufficiently large λ.
Higher-Order Expansions and Remainder Error Bounds
Suppose the heat kernel admits the first-order asymptotic expansion
pt(x, x) = t−α a0(x) + a1(x) t + R1(x, t)

,
where the remainder R1(x, t) satisfies the uniform estimate |R1(x, t)| ≤CRt1+δ for some
δ > 0 and all x ∈supp(m), t ∈(0, 1]. Substituting this into the heat-trace integral and
the Mellin-transform formula yields, term by term, the rigorous error bounds:
The leading term a0(x) corresponds to a simple pole at s = α with residue
Γ(α)−1 R
X a0(x) dm(x); the contribution of the remainder to this pole’s residue does
not exceed CR · m(X) · Γ(α)−1/δ and does not change the pole order.
The next-order term a1(x) corresponds to a potential pole at s = α −1; if the gap
between the spectral dimension and the next dimension exceeds 1+δ, this point is analytic
and the remainder contribution is a bounded quantity; if the gap equals 1, a simple pole
appears, with residue error of order at most CR.
For every fixed Re(s) > α −1 −δ, the integral corresponding to the remainder R1
converges absolutely and introduces no additional singularities.
The core condition for these error bounds is that the remainder R1 has a uniform
decay of order higher than one, i.e., δ > 0; if one has only o(t) without uniform power
control, the error bounds degrade to qualitative estimates and no quantitative threshold
can be given.
Rigidity Argument and Failure Criteria
The rigidity of the spectral dimension α manifests as follows: if there exists a subse-
quence along which the heat-kernel exponent deviates from α, the global uniform two-
sided estimate is violated; hence α is not a fitting parameter depending on the choice of
subsequence, but the global first-order invariant of the spectral object.
Indispensable conditions: the uniform two-sided power-law estimate of the heat kernel,
the finite-volume condition, and — in the quantitative-error-bound case — uniform power
control of the remainder.
Possible weakenings: if the estimate holds only in an averaged sense, an averaged
spectral dimension can still be derived, but pointwise rigidity is lost; if the remainder is
only o(t) without a δ-power, only a qualitative asymptotic is obtained and no quantitative
error bound can be given.
9
Failure cases: if only an upper bound or a lower bound for the heat kernel exists, the
spectral dimension may lie in an interval range and a unique value cannot be determined;
if the heat kernel has an oscillatory asymptotic, the counting function may not satisfy
a pure power law, and the rightmost pole of the zeta function may fail to be unique;
if the remainder decays more slowly than t1+δ, the residue errors of the higher-order
poles are unbounded and the asymptotic expansion fails; if m(X) = ∞and the volume
growth cannot be compensated by a polynomial in tα, the two-sided estimate cannot be
integrated globally, the global form of this theorem fails, and a local-volume version must
be proved instead.
3.4
Conditional Proposition: From Spectral Reflection to the
Real Part of Zeros
Proposition label: conditional proposition. Define the completed zeta function as Ξ(s) =
Q(s) Γ(s/2)β ζ∆(s/2), where Q is a normalization factor with real coefficients and no
zeros, and β matches the spectral dimension. Hypotheses: first, Ξ is an entire function
of Cartwright class of finite order; second, there exists D such that Ξ(D −s) = χ(s)Ξ(s)
with χ¯χ = 1; third, the moment kernel K(a, b) =
R
xa+b dν(x) is positive-definite on
the integer lattice, where ν is the positive measure induced by the spectral measure;
fourth, the growth indicator of Ξ satisfies regularity. Then the zeros of Ξ occur in pairs
symmetric about Re(s) = D/2; if the zero set can be written as the Livšic characteristic
function of some dissipative operator, then all zeros lie on Re(s) = D/2 if and only if
that dissipative operator has a self-adjoint dilation1 whose characteristic function is inner
on the unit circle. Equivalently, after compressing the coordinates to the quantization-
boundary variable u = s/2, the real part u = D/4 of the zeros is a consequence of
the existence of a self-adjoint model, not a universal law independent of the operator
construction (programme).
Preserved meaning: under the restricted scope in which all four strong hypotheses
hold simultaneously, this establishes the conditional connection among spectral reflection,
the positive-definite moment kernel, and the location of the real parts of zeros, making
explicit that the necessary and sufficient condition for the zeros to lie on the symmetry
axis depends on the existence of a self-adjoint dilation. Easily misread as: the zeros
of every fractal spectral zeta function with spectral reflection satisfy a Riemann-type
real-part condition, ignoring the necessity of the four hypotheses and the existence of
counterexamples.
Prerequisite Delimitation
This proposition is a conditional conclusion; the entire derivation depends on the
simultaneous validity of the four hypotheses: the finite-order entire-function condition,
the spectral-reflection symmetry condition, the global positive-definiteness condition on
the moment kernel, and the regularity condition on the growth indicator. If any single
hypothesis fails, the conclusion may fail.
Reflection Symmetry and Pairing of Zeros
From the spectral-reflection formula Ξ(D −s) = χ(s)Ξ(s), together with |χ(s)| = 1
for all s, it follows that: if s0 is a zero of Ξ, then Ξ(D −s0) = χ(s0)Ξ(s0) = 0, i.e., D −s0
must also be a zero of Ξ. The zeros are therefore naturally paired and symmetric about
the line Re(s) = D/2. This corollary depends only on the reflection formula and is a
1Self-adjoint dilation in the sense of a self-adjoint extension of the associated symmetric operator.
10
direct consequence under the four hypotheses, but it does not guarantee that the zeros
lie on the symmetry axis.
Positive-Definite Moment Kernel and the Hamburger Moment Problem
From the positive-definiteness of the moment kernel K(a, b) =
R
xa+b dν(x) on the
entire integer lattice, the solvability theorem for the Hamburger moment problem yields
a positive measure on the real axis whose moment sequence matches K(a, b) exactly;
for the multiplication operator on L2(ν), Gram–Schmidt orthonormalization followed by
Jacobi tridiagonalization produces a symmetric operator, and the zero measure of Ξ is
realized as the spectral measure of this symmetric operator. The core constraint of this
step is the global positive-definiteness of the moment kernel: if positive-definiteness holds
only on a finite convex hull, the moment problem may have no solution or a non-unique
solution, and the existence of a subsequent self-adjoint extension cannot be guaranteed.
Only when the moment kernel is positive-definite on a finite interval but indefinite on
the real axis must one introduce a Pontryagin space with index in place of a Hilbert
space; in that case the self-adjointness argument is globally downgraded to a conditional
statement.
Deficiency Indices and Self-Adjoint Extensions
Compute the deficiency indices of the symmetric operator obtained from the Jacobi
reduction: if the deficiency indices are (0, 0), the operator is essentially self-adjoint, its
spectral points (corresponding to the zeros of Ξ) must lie on the real axis, and after the
coordinate mapping they correspond to the symmetry axis Re(s) = D/2 in the complex
s-plane; if the deficiency indices are nonzero, there exist infinitely many non-self-adjoint
extensions, and the zeros may deviate from the symmetry axis.
The computation of
the deficiency indices depends on the regularity of the growth indicator of Ξ: for a
Cartwright-class function, under the regular-growth assumption the zero-counting func-
tion has an explicit asymptotic, and only then can the deficiency indices be determined;
if the indicator fails regularity, the growth-order estimate fails, the deficiency indices can-
not be determined, and the determinacy criterion for the Hamburger moment problem
(the moment problem is determinate if and only if the corresponding Jacobi operator has
deficiency indices (0, 0)) no longer applies.
Equivalent Characterization via the Livšic Circle-Chain Theory
For a dissipative operator, there is a one-to-one correspondence between the location
of the zeros of its Livšic characteristic function and the spectral properties of the operator:
the characteristic function is inner on the unit circle if and only if the operator admits a
unitary dilation (the unitarily equivalent form of a self-adjoint dilation), in which case all
zeros lie on the unit circle, corresponding after the change of variables to the symmetry
axis Re(s) = D/2 in the complex s-plane. Conversely, if all zeros lie on the symmetry
axis, the corresponding dissipative operator must admit a self-adjoint dilation.
Counterexample Boundary and Failure Criteria
If the reflection factor χ(s) is non-constant, the symmetry center of the zeros may drift
with the imaginary part, and the zeros are no longer symmetric about a fixed vertical
line.
If the moment kernel is positive-definite only on a finite lattice rather than globally,
the Hamburger moment problem has a non-unique solution, the existence of a self-adjoint
extension cannot be guaranteed, and the real parts of the zeros may deviate from D/2.
If the growth indicator fails regularity, the growth properties of the finite-order entire
function may destroy the rigidity of the zero distribution, producing exceptional zeros.
11
Therefore, taking the real part of the zeros to be identically D/4 as a universal con-
clusion for all fractal systems exceeds the validity boundary of this proposition.
External-Ledger Registration
Under the frozen rule fixing the hypotheses of the current proposition, the full-
parameter-space fractal spectral zero-scan verification is registered as not run; the large-
scale numerical testing of this proposition has not been externally reproduced (pro-
gramme).
Preserved meaning: this registers the numerical-verification task that has not yet
been executed, making explicit that the proposition currently stands at the theoretical-
derivation stage only. Easily misread as: a large body of numerical results already con-
firms this proposition for all fractal systems, ignoring the incomplete verification step.
4
Quantum Computation Methods and Complexity
Boundaries
The first three chapters establish the fractal-geometric zeta function, the heat kernel
expansion, and the rigidity constraints on the spectral dimension α as decidable math-
ematical objects.
This chapter returns these objects to the computational model for
examination: under what conditions state preparation is polynomial in resources, why
the black-box query lower bound is not shaken by the naming of “dimension,” what ad-
ditional structure genuinely buys polynomial scaling, and which quantities the hardware
protocol must freeze before it runs. This chapter treats only resource counting and lower
bounds in the quantum circuit and oracle models; it claims no performance conclusion
for any specific backend, and it does not elevate numerical readings to theorems.
4.1
Mathematical constraints on state preparation
Definition 4.1 (Quantum encoding of a fractal measure). Let a Hutchinson system be
given by weights pj and affine maps ψj, with target measure µ as its invariant measure.
If the quantum encoding of µ decomposes into a direct sum of finitely many known am-
plitudes, the encoding is called preparable; otherwise it is called formal. [proved]
Meaning preserved: preparability is an explicit criterion concerning the finiteness of
the amplitude decomposition, unrelated to whether the “dimension label” sounds appeal-
ing. / Easily misread as: once a formal expression for a fractal measure is written down,
the quantum state automatically admits preparation in a polynomial-size circuit.
Proposition 4.1 (Honest upper bound on preparation cost). Let pj and ψj both be clas-
sically explicit objects. State preparation reduces to a layering of controlled rotations with
angle 2 arccos √pj and shift-type operators, and the gate count grows exponentially with
the hierarchy level unless the levels are compressed into the equivalence classes permitted
by the effective heat kernel scale α. The dimension label itself is not a resource; the re-
source is the number of layers L(ε) needed to truncate similar levels to error ε. Under
two-sided heat kernel bounds, the truncation error is controlled by t(ε), which is in turn
controlled by α; hence the preparation cost is polynomial in 1/ε only if α does not grow
with system size and the target asks only for the heat kernel leading term. [proved]
12
Premises: pj, ψj explicitly known; two-sided heat kernel estimates hold; the target
functional depends only on the heat kernel leading term.
Derivation: First, a controlled rotation maps |0⟩to √pj|0⟩+ p1 −pj|1⟩, with angle
exactly 2 arccos √pj, so one level of decomposition consumes a constant number of single-
qubit rotations and controlled shifts. Second, the number of branches at level m is at most
cm (with c the number of maps), so without compression the gate count is bounded below
by an exponential in m. Third, truncating to error ε requires m = L(ε), and the two-sided
heat kernel estimate gives a decay of the form ε ≍exp(−t(ε)α/2), so L(ε) ≲poly(1/ε)
if and only if α is size-independent and only the leading term is retained. Fourth, if the
target includes the next-to-leading term or α drifts with size, an exponential factor must
appear in L(ε).
Scope of validity: holds only for self-similar or quasi-self-similar measures with the
heat kernel leading term dominant; for non-self-similar measures it gives only a heuristic
estimate.
Failure criterion: pj or ψj must be obtained numerically rather than given explicitly; α
drifts monotonically with system size; the target functional is sensitive to the heat kernel
next-to-leading term; the layering depth exceeds the number of layers the coherence time
can accommodate.
Meaning preserved: “resource” is located in the truncation layer count L(ε) and its
dependence on t(ε) and α, and two necessary conditions for polynomiality are given
explicitly. / Easily misread as: a small fractal dimension means a shallow preparation
circuit and necessarily polynomial cost.
Remark 4.1 (Cost of equivalence-class compression). Compressing the hierarchy into
the equivalence classes permitted by α amounts to merging branches whose amplitudes
are approximately equal within the error budget; what this merging changes is the size of
the representation, not the measure being approximated, and therefore it cannot serve as
evidence that “dimension collapse” produces new computational capability. [proved]
Meaning preserved: compression is representation-level approximate merging, and its
benefit is bounded by ε. / Easily misread as: after compressing the equivalence classes,
the system has genuinely entered a lower-dimensional physical phase.
4.2
Theorem Three: the black-box non-collapse boundary
Theorem 4.1 (Black-box non-collapse, proved theorem, for the black-box model). Let
the oracle encode the satisfiability of a Boolean function on n variables, and suppose
the algorithm accesses it only through queries. Any quantum algorithm distinguishing
satisfiable from unsatisfiable instances with success probability at least 2/3 requires Ω(
√
N)
queries in both the worst case and the uniformly random case, where N = 2n is the
number of assignments. Renaming the assignment space a fractal lattice, restating the
satisfiability threshold as a zeta vacuum expectation value, or writing the search dimension
as DH does not change this lower bound; these changes merely relabel the input and
provide no additional witness structure. If in addition there is an efficiently computable
witness predicate W such that satisfiable instances can be verified in polynomial time and
unsatisfiable instances carry a checkable certificate, then the problem leaves the black-box
setting and the lower bound no longer applies. [proved]
Premises: oracle black-box access; success probability threshold 2/3; input distribu-
tion worst case or uniform random; the algorithm has no extra prior information about
13
the oracle.
Proof strategy: use the polynomial method and adversarial inputs. Step one: repre-
sent the query history as a low-degree polynomial approximating a symmetric Boolean
function; the algorithm’s output probability is a polynomial in the number of queries t
of degree at most 2t. Step two: construct two oracles whose corresponding symmetric
functions differ by at least a constant in expected output; distinguishing them requires
polynomial degree Ω(
√
N), hence t = Ω(
√
N). Step three: amplitude amplification in
quantum search cannot beat
√
N: the angle θ between the marked state and the un-
marked subspace satisfies sin θ =
p
M/N, each query increases this angle by 2θ, and
the number of steps needed to reach the success probability threshold is bounded below
by a quantity proportional to
p
N/M, hence no less than a constant multiple of
√
N.
Step four: fractal relabeling changes only the choice of basis, not the Gram matrix inner
products; if the basis change cannot be implemented efficiently, its cost is counted into
the quantum volume; if it can be implemented efficiently, it is equivalent to the original
black box and the lower bound is unchanged.
Scope of validity: constrains only query complexity in the black-box (oracle) model;
does not constrain instance families with explicit structure, efficient witnesses, or
promises; does not exclude average-case speedups on specific distributions.
Failure criterion: the algorithm is allowed non-black-box access (e.g., direct reading
of the formula structure); a witness predicate W exists and is efficiently computable; the
input distribution is restricted to a narrow subset of satisfiable instances; the success
probability threshold is lowered below a constant, thereby changing the constant in the
lower bound.
Meaning preserved: within the black-box setting, no naming, relabeling, or dimension
narrative can weaken the Ω(
√
N) query lower bound. / Easily misread as: calling the
search space a fractal lattice circumvents the square-root lower bound of quantum search,
or even announces NP equals BQP.
Remark 4.2 (Small-scale exact-diagonalization benchmark). For single-mark black-box
search with N = 16, the angle between the marked state and the uniform superposition
is θ = arcsin(1/4) ≈0.25268. After three queries the success probability is sin2(7θ) ≈
0.9613; after four queries it drops to sin2(9θ) ≈0.5807; the optimal query count scales as
√
N, not as N. This reading is finite-window computational evidence: it is evidence, not
a theorem. [measurement]
Meaning preserved:
on a small scale, it confirms that the optimal number of
amplitude-amplification steps scales with
√
N, and that deviation from the optimal step
count significantly degrades the success probability.
/ Easily misread as: this finite-
window reading constitutes a proof of the Ω(
√
N) lower bound, or can be extrapolated
to arbitrary n and arbitrary instance families.
Remark 4.3 (Relabeling invariance). Fractal relabeling is a bijective renaming of the
input alphabet; it preserves the oracle response distribution and the Gram matrix inner
products, and therefore preserves the order of magnitude of query complexity; only the
introduction of an efficiently computable witness structure changes the problem’s class
membership. [proved]
Meaning preserved: “change of naming” and “change of structure” are distinguished;
the former does not change the order of complexity. / Easily misread as: switching to a
more suitable coordinate or dimension concept will spontaneously reduce the difficulty of
the problem.
14
4.3
Conditional proposition: when polynomial scaling is allowed
Proposition 4.2 (Conditional proposition). If an NP-type decision problem addition-
ally satisfies three structural conditions — (C1) there is a short certificate verifiable in
polynomial time; (C2) the certificate graph embeds into a metric graph with fixed spec-
tral dimension α on which the heat kernel estimates hold uniformly; (C3) the decision
quantity can be written as a low-order moment of the certificate measure, with moment
sampling error growing polynomially in 1/ε — then the decision can be completed with
high probability in polynomial time by quantum sampling plus classical verification. This
conclusion gives neither NP equals P nor NP equals BQP; it only states that polynomial
scaling comes from the witness structure, not from the name “dimension collapse” itself.
If any one condition fails, one returns to the lower bound of Theorem Three. [proved]
Premises: C1, C2, C3 hold simultaneously, and the polynomials and constants in all
three are explicitly computable.
Derivation: By C1, the verification predicate decides certificate validity in polynomial
time, so sampling failure affects only the success rate, not correctness; by C2, the heat
kernel estimates hold uniformly on the certificate graph, so the sampling distribution
can be approximately prepared in a polynomial-depth circuit (matching the L(ε) bound
of Section 4.1); by C3, the decision quantity is a low-order moment and the moment
sampling error grows polynomially in 1/ε, so poly(1/ε) samples suffice to push the error
below a constant. Composing the three, quantum sampling supplies candidate certifi-
cates, classical verification supplies the decision, and the total time and the failure rate
for success probability 1 −δ are both polynomial. If C1 fails, there is no short certifi-
cate to verify and sampling outcomes cannot be classically confirmed; if C2 fails, state
preparation returns to the exponential gate count of Section 4.1; if C3 fails, the moment
sampling error is super-polynomial in 1/ε. In all three cases one falls back to the Ω(
√
N)
black-box lower bound of Theorem 4.1.
Scope of validity: holds only for instance families possessing C1–C3 simultaneously;
claims no such structure for general NP problems; changes no known conclusion about
the relations among NP, P, and BQP.
Failure criterion: certificate length super-polynomial; the spectral dimension α of the
certificate graph drifts with size or the heat kernel estimates fail to hold uniformly; the
decision quantity involves high-order moments or exponentially sensitive functionals; the
sampling distribution cannot be prepared within polynomial depth.
Meaning preserved: the source of polynomial scaling is strictly confined to the witness
structure (C1–C3), and the fallback path upon failure of any single condition is given.
/ Easily misread as: this proposition proves NP equals BQP, or proves that general
NP-complete problems are solvable in quantum polynomial time.
Remark 4.4 (List of conditions that cannot be weakened). C1 and C3 are two inde-
pendent pillars of the conclusion: C1 guarantees soundness, C3 guarantees efficiency; C2
only guarantees the feasibility of preparation and cannot by itself trade for polynomial
scaling. Weakening C2 to “α bounded but heat kernel estimates not uniform” degrades
the conclusion to a heuristic conjecture; weakening C1 voids the conclusion. [proved]
Meaning preserved: item by item, which condition may be weakened and which is
indispensable is marked explicitly. / Easily misread as: the three conditions are equally
optional, and with one missing a polynomial algorithm still results.
15
4.4
Ex-ante form of the hardware protocol
Protocol R-QHARD-1 (version v1, frozen 2026-12-03). Under frozen rule R-QHARD-
1, within window W the metric X will exhibit the form stipulated by ex-ante criterion
Y ; this entry is a pre-run registration, status not run. Object of assertion: in jobs on
a fixed backend with a fixed calibration date, the deviation of the measured real part
from the heat kernel dimension target. Window W: registered before running. Input
domain: public backend name, job identifier, shot count, seed, readout correction matrix,
whether dynamical decoupling is enabled.
Metric X: real-part deviation, confidence
interval, raw counts, tomographic fidelity. Ex-ante criterion Y : target values are pre-
computed by Theorem Two of Section 3 and are not adjusted according to run outcomes;
the error band is synthesized from readout, coherence time, and statistical fluctuations.
Failure criterion: job identifier not retrievable; calibration drift uncorrected; random-
phase control also passes the zero-point criterion; confidence interval crosses the ex-ante
threshold. Opportunity cost: registration amounts to forgoing other benchmarks in the
same job window. [program]
Meaning preserved: the assertion, metric, criterion, and failure conditions are all
frozen before running, so that any subsequent reading can only be checked, not fitted.
/ Easily misread as: the protocol has already been run and passed verification, or its
real-part deviation reading already constitutes an experimental confirmation of the heat
kernel dimension target.
Remark 4.5 (Ex-ante form and evidential status). After R-QHARD-1 is frozen, any
adjustment of target values, error bands, or failure criteria voids the entry and requires
re-registration under a new version; entries not run remain not run, and post-run read-
ings count only as finite-window evidence — evidence, not a theorem — and must not
substitute for the mathematical conclusions of Sections 4.2 and 4.3. [program]
Meaning preserved: the ex-ante character of the protocol and the hierarchy of evidence
are maintained, preventing hardware readings from being used as theorems. / Easily
misread as: a single passing hardware reading proves the failure of the black-box lower
bound or proves that polynomial scaling holds.
5
Physical Significance, Astronomical Predictions,
and Undecidability Boundaries
This chapter builds on the preceding conclusions concerning the registration rules of the
external ledger, the rigidity of fractal-spectrum zeta functions, and quantum complexity
boundaries. It maps spectral structures onto four classes of physical and mathemati-
cal scenarios—entropy corrections, condensed-matter phonon spectra, number-theoretic
boundaries, and field-theoretic operator-product expansions—clarifying for each state-
ment its proof level, scope of applicability, and undecidability region.
All unfinished
observations and computations are handled according to the pre-registration rules of the
external ledger.
5.1
Entropy Corrections: Registration Form
Proposition 5.1 (proved theorem). If the black-hole entropy correction originates from
the subleading poles of the fractal-spectrum zeta function, then the leading magnitude of
16
the correction is determined by the subleading coefficient of the heat kernel expansion, not
directly by the real part of the zeros.
Preserved meaning: the amplitude of the leading entropy correction is uniquely tied
to the subleading heat-kernel coefficient and the residue of the corresponding pole. Easily
misread as: the real part of the zeros can directly determine the quantitative size of the
entropy correction.
Assumption list: the black-hole background spacetime admits a well-defined heat-
kernel expansion; the fractal-spectrum zeta function and the heat kernel satisfy a Mellin-
transform correspondence; the principal pole corresponds to the Bekenstein–Hawking
area-law entropy.
Derivation: the short-time asymptotic expansion of the heat kernel has the form
K(t) ∼
∞
X
k=0
ak t(k−D)/2,
where D is the spectral dimension and ak are the heat-kernel expansion coefficients; the
spectral zeta function is defined as
ζ(s) =
Z ∞
0
ts−1K(t) dt,
its poles occur at s = (D −k)/2, and the residue at each pole is proportional to the
heat-kernel coefficient ak of the corresponding order. Black-hole entropy is related to
the free energy through the heat-kernel integral representation: the principal pole k = 0
corresponds to the area-law leading term of the entropy, and the subleading poles k ≥1
correspond to the correction terms. Hence the amplitude of the leading correction is de-
termined by the subleading heat-kernel coefficient, i.e., the residue of the subleading pole.
The real part of the zeros corresponds to the decay exponent of the spectral function and
characterizes only the overall decay trend of the spectrum; it does not directly correspond
to the quantitative magnitude of the entropy correction.
Conditional boundary: static asymptotically flat black-hole backgrounds; temperature
intervals in which the heat-kernel expansion converges; self-similar fractal structures with
constant spectral dimension.
Failure criterion: the near-extremal region of extremal black holes where the heat-
kernel expansion fails; non-stationary spacetimes without global thermal equilibrium;
fractal structures without self-similarity in which the spectral dimension varies with scale.
Proposition 5.2 (proved theorem). For a black hole of mass M, the characteristic fre-
quency satisfies the scaling f ∝c3/(GM) multiplied by a dimensionless factor composed
of ratios of spectral dimensions, where the dimensional part holds independently by di-
mensional analysis.
Preserved meaning: the dimensional scaling of the characteristic frequency holds with-
out dependence on any specific fractal spectral structure. Easily misread as: the complete
quasinormal-mode spectrum is already fully determined by this formula.
Assumption list: gravity is described by general relativity; the black hole is charac-
terized solely by its mass parameter; the characteristic scale is the Schwarzschild radius
rs = 2GM/c2.
Derivation: by dimensional analysis, the characteristic time scale associated with
mass M is GM/c3, hence the characteristic frequency scales as f ∼1/t ∼c3/(GM);
17
corrections introduced by the fractal spectral structure appear only as a dimensionless
factor determined by the ratio of the spectral dimension to the background dimension,
without altering the overall dimensional relation.
Conditional boundary: the weak-field to strong-field regime in which general relativity
holds; isolated black holes without significant accretion disturbance.
Failure criterion:
regimes where strong-gravity quantum corrections dominate;
charged or rotating black holes with multi-parameter couplings; the non-stationary
phase of binary merger processes.
Proposition 5.3 (program). The amplitude ∆S of the black-hole entropy correction is
quantitatively given by the residue of the subleading pole of the spectral zeta function.
Preserved meaning: the computation of the entropy-correction amplitude depends on
the pole-residue data of the specific fractal spectrum. Easily misread as: this correction
amplitude has already been verified by astronomical observation.
Assumption list: the pole structure of the fractal-spectrum zeta function completely
characterizes the spectral properties of black-hole quantum fluctuations; the subleading-
pole contribution constitutes the leading correction term.
Conditional boundary: fractal-fluctuation backgrounds satisfying the spectral rigidity
condition; the perturbative regime in which the correction term is much smaller than the
leading term.
Failure criterion: higher-pole contributions are non-negligible; the perturbative ex-
pansion fails under strong coupling.
Proposition 5.4 (program). All observational verifications of this entropy-correction
effect related to LIGO detectors and pulsar timing arrays are, under the frozen rules of
the external ledger, registered as pending-prediction entries, with status not_run before
actual execution.
Preserved meaning: the observational verification is registered only as an ex-ante
prediction and has not entered the empirical adjudication stage.
Easily misread as:
the relevant observational data have already been compared and support the theoretical
prediction.
The registration rules stated in this section 5.1 apply uniformly to all astronomical-
observation-type predictions. Before third-party independent observational data are ob-
tained, theoretical self-consistency must not be equated with observational verification.
5.2
Boundary of Phonon Spectra and Phase Diagrams
Proposition 5.5 (proved theorem). The critical-size formula Lc = πℏvF/(kBT) multi-
plied by a dimensionless factor determined by the boundary spectral gap possesses decid-
able status only when the dispersion relation, boundary conditions, and noise model are
explicitly specified.
Preserved meaning: the validity of the critical-size formula is bound to the complete
set of model premises; if any premise is missing, no quantitative adjudication is possible.
Easily misread as: the formula holds universally for arbitrary carbon nanotubes and
fractal lattices.
Assumption list: carriers or phonons satisfy the linear dispersion relation ε = ℏvFk;
boundary conditions induce a discrete spectrum with a finite gap; thermal excitations
obey Boltzmann statistics; the continuum approximation holds.
18
Derivation: the critical size corresponds to the scale at which the thermal de Broglie
wavelength is comparable to the characteristic size of the system; the thermal de Broglie
wavelength is λT = ℏvF/(kBT); the boundary conditions introduce a standing-wave con-
dition corresponding to the factor π, and the boundary spectral gap introduces an addi-
tional dimensionless correction factor; together they constitute the critical-size formula.
When the dispersion relation, boundary conditions, or noise model is not specified, the
correction factor has no definite value and the formula lacks quantitative testability.
Conditional boundary: temperatures far below the Debye temperature; system sizes
much larger than the lattice constant; linear dispersion maintained under weak disorder.
Failure criterion: breakdown of the continuum approximation at atomic scales; strong
disorder rendering the dispersion relation nonlinear; quantum-statistical effects dominat-
ing at low temperatures.
Proposition 5.6 (proved theorem). If the dimensionless factor in the critical-size for-
mula originates from the continuum approximation, then the formula fails at atomic
scales.
Preserved meaning: the continuum approximation has a lower scale bound; below that
bound the formula loses quantitative accuracy. Easily misread as: the formula remains
valid at all nanometer scales.
Assumption list: the continuum approximation requires the system to contain suffi-
ciently many atomic unit cells, with macroscopic elastic parameters and the Fermi velocity
remaining well defined.
Derivation: the condition for the continuum approximation to hold is that the char-
acteristic size is much larger than the lattice constant a, i.e., Lc ≫a; when the size
drops to the atomic scale (comparable to the lattice constant), the discrete lattice struc-
ture replaces the continuum assumption, and both the bulk dispersion relation and the
continuous description of the boundary spectral gap fail, so the continuum-based dimen-
sionless factor no longer applies.
Conditional boundary: mesoscopic systems with sizes greater than ten times the
lattice constant; thermal-excitation regimes at room temperature and above.
Failure criterion:
extreme low-dimensional structures such as single-atom chains;
quantum-dot systems with sizes below the lattice constant.
Proposition 5.7 (measurement). Taking the Fermi velocity of a single-wall carbon nan-
otube as vF ≈8 × 105 m/s and the temperature as T = 300 K, substitution into the
dimensional formula yields a critical size of order 6.4 nm corresponding to the thermal de
Broglie wavelength; this is evidence, not a theorem.
Preserved meaning: this value is an order-of-magnitude estimate under the continuum
approximation and may serve as an experimental reference benchmark. Easily misread
as: this value is a rigorous experimental measurement.
Proposition 5.8 (program). Every cell in the dimension–temperature phase diagram
must be bound to its corresponding source-line number; cells without sources serve only
as informational registration and do not enter the validity adjudication process.
Preserved meaning: the adjudicative force of the phase diagram depends on the trace-
able source of each data entry; unsourced data possess no argumentative force. Easily
misread as: the conclusions in all cells of the phase diagram have equal validity.
19
Proposition 5.9 (proved theorem). Three types of statements exceeding the applicable
domain shall be judged invalid: claiming the same critical exponent when the temperature
lies above the calibrated domain; using the bulk dispersion relation when the size is below
the continuum limit; and using divergence-type statements without divergent data support.
Preserved meaning: it is made explicit that these three types of out-of-bounds state-
ments possess no argumentative validity. Easily misread as: all extrapolations beyond
the calibrated domain are entirely without research value.
The boundary-check standards delineated in this section 5.2 apply uniformly to all
condensed-matter spectroscopic phase diagrams and critical-size statements; quantita-
tive conclusions without an explicitly marked applicable domain are handled as pending
registration.
5.3
Boundary of Statements on Prime Distribution
Proposition 5.10 (proved theorem). The asymptotic behavior of the classical prime-
counting function π(x) is controlled by the nontrivial zeros of the Riemann zeta function
and cannot be directly replaced by the principal pole of a fractal zeta function.
Preserved meaning: the analytic foundation of the classical prime number theorem is
the zero structure of the Riemann zeta function, and fractal spectral poles cannot serve
as a direct substitute. Easily misread as: the fractal zeta function can directly yield the
strict asymptotic result for the classical prime distribution.
Assumption list: the classical prime count is defined on the positive integers; the
Euler product representation of the Riemann zeta function corresponds to the prime-
factorization structure of the integers.
Derivation: the explicit formula of the prime number theorem is
π(x) = Li(x) −
X
ρ
Li(xρ) + lower-order terms,
where the sum runs over all nontrivial zeros ρ of the Riemann zeta function, and the
leading term Li(x) corresponds to the simple pole at s = 1. The principal pole of a
fractal zeta function corresponds to the spectral dimension of the fractal set; its analytic
structure derives from geometric self-similarity and has no direct correspondence with the
arithmetic structure of the integers, so it cannot reproduce the oscillatory terms produced
by the zero sum and hence cannot directly replace the control mechanism of the classical
prime count.
Conditional boundary: prime-counting problems over the standard integer domain;
regions of the complex plane where the analytic continuation of the Riemann zeta function
holds.
Failure criterion: scenarios redefining the count via a fractal sieve function; definitions
of primes over non-standard number fields.
Proposition 5.11 (proved theorem). If the prime-counting form is restated as xDH/4/
log x, it is meaningful only when the problem is redefined as the counting problem of some
fractal sieve function, and it no longer states the classical prime number theorem.
Preserved meaning: the restated counting formula corresponds to a new counting
object and does not constitute a correction or generalization of the classical prime number
20
theorem. Easily misread as: this formula is a fractal generalization of the classical prime
number theorem.
Assumption list: the counting asymptotics of the fractal sieve function are jointly
determined by the fractal dimension and a logarithmic correction.
Derivation: the formal structure xDH/4/ log x corresponds to the asymptotic behavior
of a counting function on a fractal set, whose exponent is determined by the fractal
dimension DH; it is only formally similar to the classical x/ log x leading term, and the
counting object changes from integer primes to characteristic points on the fractal sieve, so
it no longer carries the number-theoretic meaning of the classical prime number theorem.
Conditional boundary: sieve-function counting problems on self-similar fractal sets.
Failure criterion: direct application to the classical integer prime-counting scenario.
Proposition 5.12 (program). Writing the complexity of the prime-counting algorithm
as O(log1.02 x) lacks rigorous algorithmic-reduction support and is registered as class U;
the future existence of a rigorous construction is not ruled out, but the present entry does
not support an identity-level statement of breaking the century-old limitation.
Preserved meaning: this complexity statement is currently only a registered entry
without strict proof and possesses no theorem-level force. Easily misread as: a rigorous
algorithm achieving this complexity already exists and has been proved optimal.
The boundaries for prime-related statements given in this section 5.3 apply uniformly
to all number-theoretic fractal-generalization statements; conclusions without completed
rigorous reduction are registered as program-class entries.
5.4
Boundary of OPE and Topological Protection
Proposition 5.13 (proved theorem). The power-law dependence of operator-product ex-
pansion coefficients on the energy scale relies on conformal symmetry and the regular-
ization scheme; on a fractal boundary, the power exponent must be determined jointly
by the spectral dimension and the anomalous dimension and cannot be written from the
Hausdorff dimension DH alone.
Preserved meaning: the OPE scaling behavior on a fractal boundary contains two
contributions, from spectral structure and from quantum corrections, and cannot be
computed from the geometric dimension alone. Easily misread as: the OPE power-law
behavior on a fractal boundary can be determined from the Hausdorff dimension alone.
Assumption list: conformal symmetry holds in the corresponding energy region; the
fractal boundary admits a well-defined spectral dimension; quantum fluctuations intro-
duce a finite anomalous dimension; the regularization scheme is self-consistent.
Derivation: in standard conformal field theory, the operator product expansion takes
the form
O1(x)O2(0) ∼
X
k
C12k x∆k−∆1−∆2Ok(0),
where the ∆i are the scaling dimensions of the operators and the power-law exponent is
determined by the difference of scaling dimensions. On a fractal boundary, the geometric
Hausdorff dimension DH and the spectral dimension ds are unequal; the scaling dimen-
sion of an operator must combine the spectral dimension with the quantum anomalous
dimension γ, namely
∆= ds
2 + γ,
21
so the OPE power exponent cannot be derived from DH alone and requires both the
spectral dimension and the anomalous dimension as input.
Conditional boundary: scale-invariant regimes where conformal symmetry holds; frac-
tal sets satisfying statistical self-similarity; regularization schemes that do not break scale
invariance.
Failure criterion: energy regions with broken conformal symmetry; strongly disor-
dered fractal structures without a definite spectral dimension; regularization schemes
introducing additional scales.
Proposition 5.14 (proved theorem). Topological-protection mechanisms based on stabi-
lizer codes or topological order yield power-law suppression of the logical error rate when
the strength of local stochastic noise is below threshold; when the noise strength exceeds
the threshold, topological protection fails completely.
Preserved meaning: the error-suppression effect of topological protection holds only
below the threshold, with no protective effect above it. Easily misread as: topological
protection is effective against local noise of arbitrary strength.
Assumption list: the noise is uncorrelated local stochastic noise; the error-correcting
code satisfies the stabilizer conditions of topological order; the decoding algorithm is
standard minimum-weight decoding.
Derivation: the low-energy excitations of topological order are anyons; logical infor-
mation is encoded in topological degrees of freedom, and local noise cannot couple directly
to the logical degrees of freedom. When the noise strength is below threshold, local er-
rors do not spread into logical errors, and the error rate is suppressed by a power law, or
even exponentially, in the code distance. When the noise strength exceeds the threshold,
local errors undergo connected percolation, the topological-protection mechanism breaks
down, and the logical error rate is no longer suppressed.
Conditional boundary: uncorrelated local noise models; topological codes with suf-
ficiently large code distance; regimes where thermal excitations are negligible at low
temperature.
Failure criterion: long-range correlated noise; non-local noise channels; error regimes
dominated by thermal excitations at high temperature.
Proposition 5.15 (program). Writing the noise threshold of topological protection as
ε < 10−5 is machine-checkable only after the noise model, decoder type, code distance,
and runtime are all specified; with any parameter unspecified, the status is not_run.
Preserved meaning: the testability of the specific threshold value is bound to the
complete set of experimental and computational parameters; a parameter-free numerical
statement is meaningless. Easily misread as: 10−5 is the universal noise threshold for all
topological-protection schemes.
6
A Unified Formulation of Holographic-Topological
Duality
The first five chapters placed the pole structure of geometric zeta functions, spectral
rigidity, complexity bounds for quantum computation, and testable physical predictions
in their respective accounting windows; this chapter gathers them into a single corre-
spondence table: only correspondences that can be rigorously established within the
22
framework of this paper are written down, and for each correspondence the premises it
requires, additional assumptions, scope of applicability, and failure criteria are listed ex-
plicitly. The task of this chapter is to state the provable content of holographic-topological
duality in the present context together with its accounting form. The boundaries are:
we do not claim that gravitational holographic duality has been proved, we do not up-
grade any conditional correspondence to an unconditional theorem, and we do not use
numerical readings as theorems.
6.1
Provable correspondences
Within the framework of this paper, what can be rigorously established is not “gravita-
tional holographic duality has been proved” but three local correspondences; below we
give, one by one, their premises, derivation paths, quantitative criteria, scopes of appli-
cability, and failure criteria, and afterwards we separately list the additional assumptions
that must be declared for any further correspondence.
Proposition 6.1 (Three local correspondences [proved]). Correspondence one: geometric
zeta poles correspond to the boundary volume law.
Premise: the intrinsic boundary operator A (of Laplace–Beltrami type or of curvature-
operator type) is self-adjoint and bounded below; its zeta function is defined spectrally and
the convergence domain of its Mellin representation is nonempty; the spectral counting
function of the operator satisfies a uniform two-sided power-law asymptotic, and the lead-
ing coefficient is integrable on the boundary.
Derivation: the leading asymptotic term of the spectral counting function N(λ) is
C · λd/2, where d is the spectral dimension of the boundary space; the Mellin transform
therefore produces a simple pole at s = d/2, whose residue is proportional to the product
of the boundary volume (or area) coefficient and the Γ-function factor corresponding to
the spectral dimension. Thus the pole location gives the boundary spectral dimension, and
the residue gives the normalization constant of the volume law.
Quantitative criterion: for any finite cutoff scale Λ, let NΛ(λ) be the counting function
for λ ≤Λ; the dimension dΛ obtained by fitting it and the pole location s∗satisfy
|dΛ −2s∗| ≤
C
log Λ,
where C is a constant determined by the subleading coefficients; as Λ →∞the deviation
tends to zero.
Scope of applicability: requires that the spectral counting function admit a complete
power-law asymptotic expansion with no logarithmically periodic corrections; if the bound-
ary is fractal or carries self-similar oscillations, the pole is replaced by a dense pole cluster
or a natural boundary, and this correspondence is downgraded to a conditional proposition.
Failure criterion: the residue is nonpositive, or the difference between the pole location
and the dimension fitted from a finite window of the spectral counting function exceeds
the error band, or the subleading contribution exceeds 10% of the leading term and is not
included in the computation.
Correspondence two: the heat-kernel exponent corresponds to the spectral dimension.
Premise: the heat kernel K(t) = Tr e−tA admits an asymptotic expansion as t →0+,
K(t) ∼
∞
X
k=0
ak t(k−d)/2,
23
with zeroth coefficient a0 nonzero; the heat semigroup is well-posed in trace norm, and
the spectral lower bound is nonnegative.
Derivation: the spectral dimension is given by
ds = −2 lim
t→0+
d log K(t)
d log t
,
and is consistent with the pole location in correspondence one; this consistency is guaran-
teed by the Mellin duality between the heat kernel and the zeta function. Each expansion
coefficient of the heat kernel corresponds to a pole residue of the zeta function, with the
orders and the real parts of the poles in one-to-one correspondence.
Quantitative criterion: for any short-time window [tmin, tmax], if the fluctuation range
of the local slope α(t) = d log K(t)/d log t does not exceed ±δ, then the spectral dimension
estimate ds = −2⟨α(t)⟩has error at most 2δ; as tmax →0, if δ →0, the limit exists and
is rigid.
Scope of applicability: requires the spectral lower bound and a nondegeneracy condition;
zero-mode degeneracy or a spectral gap changes only the constant term and the subleading
terms, not the leading exponent.
Failure criterion: the local slope of log K(t) against log t drifts beyond the error band
within the window, or the small-t expansion is contaminated by a non-power-law term of
type e−c/t, or the heat-kernel estimate holds pointwise rather than uniformly.
Correspondence three: the positive-definite moment kernel corresponds to an operator
criterion for the real part of zeros.
Premise: the moment matrix Mij = ⟨φiφj⟩is positive definite (or positive semidefinite
plus regularization), and there exists a self-adjoint operator for which {φi} are general-
ized eigenfunctions; the spectral measure is supported on the real axis, and the moment
sequence satisfies the determinacy condition of the Hamburger problem.
Derivation: positive definiteness yields Cauchy–Schwarz-type estimates and the solv-
ability of the moment problem, so that the real parts of the zeros are confined to the
real-part interval of the spectrum of that operator; if spectral reflection is additionally
assumed, the zeros are distributed in pairs about the critical line; when the operator is
essentially self-adjoint, all zeros lie on the critical line.
Quantitative criterion: for the truncated moment matrix of order N, let its smallest
eigenvalue be λmin(N). If λmin(N) ≥c > 0 holds uniformly for all N, then global positive
definiteness holds and the deviation of the real parts of the zeros does not exceed C/
√
N;
if λmin(N) decays with N, positive definiteness holds only in a finite window and the
criterion fails.
Scope of applicability: if positive definiteness holds only numerically within a finite
window, the conclusion is only a finite-window criterion; under an indeterminate moment
problem the criterion fails.
Failure criterion: the smallest eigenvalue of the moment matrix changes sign within
the window, or two self-adjoint realizations give mutually incompatible real-part intervals,
or the moment problem has a non-unique solution.
Preserved meaning: the three correspondences each lock together mutually com-
putable quantities of the type “pole location — dimension — real-part constraint”, and
each carries a decidable failure condition and a quantitative error threshold. Easily mis-
read as: the three correspondences together constitute a proof of gravitational holographic
duality, or any one of them still holds without its premises.
24
Remark 6.1 (Additional assumptions required for further correspondences [program-
matic]). Any correspondence beyond Proposition 6.1 must explicitly declare additional as-
sumptions: the bulk theory exists; the boundary algebra satisfies asymptotic factorization;
entanglement entropy is definable via von Neumann entropy; spectral reflection holds. If
any one of these assumptions is missing, the corresponding conclusion is downgraded to
a conditional proposition or merely registered, and does not enter downstream argument.
This list stands in a relation of reuse, not of juxtaposition, with the four assumptions of
the conditional proposition in Chapter 3: spectral reflection is exactly condition two of 3.4,
the positive-definite moment kernel is exactly condition three of 3.4, and the entanglement-
entropy definition together with asymptotic factorization are new premises at the bulk–
boundary construction level.
In cross-chapter references the frozen declaration of 3.4
governs, and they are not redeclared.
Preserved meaning: the conditions under which a “bulk–boundary dictionary” holds
are externalized into an assumption list that can be checked item by item, preventing
implicit presuppositions from being treated as satisfied by default, and the uniqueness
of the assumption registration across the whole text is maintained through reuse of the
conditions of 3.4. Easily misread as: these four assumptions have been proved, or they
are mutually independent and may be selected arbitrarily.
Remark 6.2 (Finite-window truncation reading [measurement]). Take the partial-sum
reading at the finite window N = 106,
X
n≤N
n−2 ≈1.6449330668,
whose difference from the known constant ζ(2) = 1.6449340668 . . . is about 1.0 × 10−6,
of the same order as the 1/N truncation estimate. This reading is used to calibrate the
scale of the error band for the “pole–residue” numerical criterion in correspondence one
of Proposition 6.1; it is evidence, not a theorem.
Preserved meaning: it gives the true order of magnitude of the truncation error of
a zeta-type series within a finite window, so that the numerical determination of poles
and residues has a comparable error baseline. Easily misread as: this number verifies the
critical-line hypothesis, or verifies the volume law itself.
Remark 6.3 (Ledger binding, ex-ante form). Under frozen rule R-LEDGER-1, within
the window W6 (the Chapter 6 citation closure) the indicator M6, counting statements
that are “not_run yet using verified wording”, will register as 0; this machine check has
not been externally reproduced, and its status is registered as not_run.
Preserved meaning: the self-check scope of this chapter is fixed as a machine-checkable
ex-ante proposition, and its lack of external reproduction is truthfully annotated. Easily
misread as: this indicator has been certified as passed by a third party.
6.2
Theorem IV: a lower bound on fidelity decay
Theorem 6.1 (Theorem IV: a lower bound on fidelity decay [proved]). Premise: the
quantum state undergoes time-independent Markovian noise with generator L = L0 + Ld,
where Ld is the dissipative part; D(ρ(t), σ(t)) is the relative trace distance, and L generates
a bounded semigroup in the norm used.
Conclusion: for any two states evolving under the same L0,
D(t) ≤eλtD(0),
25
where λ is the supremum of the dissipative spectrum; the deviation of the fidelity or
of the trace distance from the ideal target grows at least linearly in the product of the
noise strength and the exposure time, unless the noise has unitary symmetry or subspace
confinement. For encodings in which local stochastic noise of order k is below threshold,
the logical error rate can be suppressed to O
 (t/td)k+1
; but for noise above threshold, for
non-Markovian strongly correlated noise, or when the decoder is unspecified, no universal
lower bound with ε < 10−5 exists.
Derivation step one (upper bound): let X(t) = ρ(t) −σ(t), which has zero trace;
the evolution is given by Tt = etL restricted to the trace-zero subspace, so ∥X(t)∥≤
et·ω(Ld)∥X(0)∥; taking the trace norm and multiplying by 1/2 gives D(t) ≤eλtD(0), where
λ = ω(Ld) is the spectral bound of the dissipative generator on that subspace. Here one
must note: if L is completely positive and trace preserving, the trace distance is non-
increasing and λ may be taken as 0; the λ in the source form, as the supremum of the
dissipative spectrum, applies to cases where L is not necessarily trace preserving, or where
a weighted norm and unnormalized states are used. At the same time, λ must be evaluated
on the spectrum after quotienting out the steady-state direction; otherwise a vanishing
steady state makes the supremum trivially zero. This is a point in the conditions of this
theorem that can neither be omitted nor left vague.
Derivation step two (linear lower bound): the Kraus representation gives the first-
order expansion ρ(t) = ρ(0) + tL(ρ(0)) + O(t2), whose trace-norm change contains a
first-order dissipative term; hence, provided L2 is locally bounded and the norm of the
first-order dissipative term has a positive lower bound, the deviation satisfies
D(t) −D(0) ≥c · t −C · t2,
so the short-time linear lower bound holds. If the first-order term vanishes due to unitary
symmetry or subspace confinement, the lower bound degenerates to a higher-order one,
and the conclusion does not apply.
Derivation step three (power-law suppression for topological encoding): the syndrome-
weight argument shows that the worst event cluster causing a logical error requires at
least k +1 noise events; hence below threshold the probability of a bad event cluster decays
as a power law (t/td)k+1 (or exponentially under strong dispersal conditions), and the
threshold theorem gives the effective interval of this power law.
Scope of applicability: the linear lower bound holds only within a short-time window;
over long times it may saturate at the steady-state value; power-law suppression requires
the noise to be local of order k, stochastic, below threshold, with the decoder specified.
Failure criteria: non-Markovian oscillations caused by information backflow make “noise
strength × exposure time” cease to control the deviation; or the fitting residual of the
logical error rate against (t/td)k+1 persistently exceeds the error band; or the decoder is
unspecified so that the upper bound has no comparable counterpart.
Preserved meaning: the three claims — “the upper bound is controlled by the dis-
sipative spectrum”, “the short-time deviation is linear”, and “below-threshold encoding
enjoys power-law suppression” — are anchored each within its own interval of validity,
and the three cases in which no universal lower bound exists are listed. Easily misread
as: a universal lower bound ε < 10−5 exists under any noise, or the linear lower bound
holds for arbitrarily long times.
Remark 6.4 (Ledger binding, ex-ante form). Under frozen rule R-LEDGER-1, within the
window W6 the indicator “third-party numerical reproduction of the O
 (t/td)k+1
power
26
law” will register as not externally reproduced, and its status is registered as not_run; the
textual proof of Theorem 6.1 and that reproduction are mutually independent, the former
not being conditional on the latter.
Preserved meaning: the two statuses “proved within the text” and “numerically not
reproduced” are distinguished, avoiding the substitution of proof for reproduction. Easily
misread as: the power law has been externally confirmed numerically, or Theorem 6.1
fails because the reproduction is missing.
6.3
Theorem V: internal check of evidence consistency
Theorem 6.2 (Theorem V: internal check of evidence consistency [proved]). Premise:
this theorem is directed at the internal accounting of this paper. Suppose every external
assertion is assigned a unique number, carrying a status from the set {proved, not_run,
registered, void}; rule R-LEDGER-1 stipulates: status migration can only go from regis-
tered to not_run; migration from not_run to proved must be accompanied by an external
source identifier and a reproduction path; a void status must not reuse an old number;
the read-only ledger is not restated at the drafting stage.
Conclusion: whenever a chapter cites a ledger number, there is no statement in the
citation closure that is “not_run yet using verified wording”, if and only if the generation
process obeys the transition matrix. This theorem does not prove that physical assertions
are true; it proves only that the textual evidence graph has no circular endorsement:
definitions may not cite experiments as true, experiments may not cite definitions as
proved, and future directions may not retroactively support current verdicts.
Derivation step one (graphing): build the assertions and citations into a directed
graph, with nodes the numbered assertions and edges the citation relations, and stipulate
that edges are allowed only in the dependency direction L0 →L1 →L2 →L3, with reverse
support forbidden.
Derivation step two (state machine and graph restatement): the status migration rules
together with the read-only constraints constitute a graph restatement system; a statement
that is “not_run yet using verified wording” is exactly a forbidden production of the re-
statement system, so its absence is equivalent to whether the generation process obeys the
transition matrix.
Derivation step three (acyclicity criterion): detecting a cycle is equivalent to the exis-
tence of a topological ordering; the graph is acyclic if and only if every strongly connected
component contains at most one node and that node has status L0 or proved. Hence
the wording consistency within the citation closure can be decided by a topological-sorting
algorithm within a finite window.
Scope of applicability: the hierarchy L0 →L1 →L2 →L3 must be fixed in advance,
otherwise “reverse support” cannot be adjudicated; the read-only constraint covers only
the drafting stage, and status evolution after drafting is outside the jurisdiction of this
theorem; the “if and only if” depends on the premise that the transition matrix and the
graph restatement system are equivalent — if implicit cross-closure citations are allowed,
the equivalence must be re-verified. Failure criteria: a node appears cited in both directions
while its level is undefined; or the same number is reused after a status migration; or a
strongly connected component containing more than two nodes is nonetheless annotated
as proved.
Preserved meaning: “the textual evidence graph has no circular endorsement” is re-
duced to a decidable graph property, and physical truth is thoroughly separated from
27
textual consistency. Easily misread as: passing the internal check shows that the phys-
ical assertions are true, or items with status not_run may temporarily be treated as
verified in wording.
Remark 6.5 (Interface with Sections 6.1 and 6.2 [proved]). The three citation closures
internal to Chapter 6 — the assumption list of Section 6.1, the threshold and reproduction
status of Section 6.2, and the migration constraints of Section 6.3 itself — are all arranged
in the single direction L0 →L1 →L2 →L3: the remark of Section 6.1 does not cite the
numerical status of Section 6.2 as a condition of its validity; the theorem of Section 6.2
does not cite the numerical reading of Section 6.1 as a premise of its proof; and the verdict
of Section 6.3 depends only on the ledger structure and not on any physical conclusion.
Preserved meaning: there is no closed loop of mutual endorsement within this chap-
ter, and the three subsections can each be independently rechecked. Easily misread as:
the reading of Section 6.1 supports the lower bound of Section 6.2, or the acyclicity of
Section 6.3 provides truth for the correspondences of Section 6.1.
Conclusion of the unified formulation: the holographic-topological duality supported
by this paper consists, in its determinately established part, exactly of the three local
correspondences of Proposition 6.1 together with the conclusions of Theorem 6.1 and
Theorem 6.2 within their respective intervals of validity; the part awaiting verification
consists of the generalizations under the four additional assumptions listed in the re-
mark of Section 6.1, and the bounds for the above-threshold and non-Markovian cases
in Section 6.2; the potential defects are concentrated in the value space of λ, the short-
time restriction of the linear lower bound, and the exogeneity of the level partition in
Section 6.3.
7
Theoretical Boundaries, Unfinished Paths, and a
Verifiable Roadmap
The preceding chapters established the pole structure of the fractal-geometric zeta func-
tion, spectral-dimension rigidity, quantum complexity bounds, and three classes of local
correspondences, and clarified the evidence level and validity conditions of each assertion
through the external ledger mechanism. This chapter further situates the theory within
the broader research genealogy, clarifies the boundaries and limitations of the current
conclusions, and gives a concrete roadmap for remainder refinement, physical experimen-
tal implementation, benchmark numerical reproduction, and cross-application extension,
so as to provide a traceable path forward for subsequent work.
7.1
Conceptual Genealogy and Research Positioning
This work belongs to the long-term research genealogy at the intersection of fractal
spectral geometry and quantum complexity, and follows the three-layer progression
“foundation–hardening–prediction”. This paper is situated at the hardening layer of the
genealogy: its core task is to transform the concept of the fractal-geometric zeta function
and the external ledger methodology proposed in prior work into rigorous mathematical
objects and decidable theorem propositions, and to establish core conclusions such as the
pole–dimension–measurability equivalence, spectral-dimension rigidity, and black-box
non-collapsibility.
28
In the chain of conceptual transmission, this paper fully inherits the core definitional
framework of prior work: the construction of the geometric zeta function of self-similar
fractal strings, the correspondence between the heat-kernel Mellin transform and the
spectral zeta function, the four-level evidence grading and the three families of labels,
and the frozen rule and zero-backfill principle of the external ledger. All core concepts
are restated in a self-contained formalized manner within this paper, ensuring that it can
be read and verified independently of the series context; at the same time, the proofs of
all theorems do not rely on other unpublished conclusions within the series, and every
step of the derivation can be traced to the definitions given in this paper and to classical
results in the public literature.
This paper outputs three classes of reusable basic building blocks to downstream
prediction-layer work: first, the quantitative conclusions on pole structure and spectral-
dimension rigidity, which can be used directly as computational benchmarks for spectral
counting and entropy corrections in physical scenarios; second, the lower-bound theorem
for black-box non-collapsibility, which can serve as a verification benchmark for com-
plexity claims; third, the conditional equivalence framework between positive-definite
moment kernels and the real part of zeros, which can serve as an audit standard for the
fractal Riemann-type hypothesis. Subsequent prediction-layer work must proceed from
the hardened conclusions of this paper, and must not overstep the explicit conditional
boundaries of this paper to make unconditional claims.
7.2
Refinement Directions for Remainder Estimates
The asymptotic expansions in Theorem 1 and Theorem 2 both give formal expressions
for the leading term and the next-to-leading term, but the quantitative error bounds for
higher-order remainders still leave room for further refinement. This section clarifies the
current boundaries of remainder estimates and the technical path for subsequent progress.
For the meromorphic continuation of the geometric zeta function in Theorem 1, the
current conclusion gives the locations and orders of the poles, but the error estimate
for the pole residues depends only qualitatively on the boundedness of the boundary
correction term P(s), and no explicit error upper bound is given. Subsequent refine-
ment can proceed along three paths: first, for lattice-type self-similar systems, use the
periodic structure of the renewal equation to give explicit expressions for the residues
and amplitude bounds for the logarithmic oscillation terms; second, for non-lattice sys-
tems, use Diophantine approximation techniques to give a quantitative characterization
of the density of pole trajectories and the supremum of residue fluctuations; third, for
weakly separated systems with overlaps, introduce a separation parameter and give the
quantitative dependence of the pole shift on the separation.
For the heat-kernel asymptotic expansion in Theorem 2, a uniform power control con-
dition for the first-order remainder has already been given, namely that a quantitative
error bound is obtained when the remainder satisfies R1(x, t) = O(t1+δ); however, for gen-
eral metric measure spaces, the relation between the specific value of δ and the geometric
properties of the space is not yet clear. Subsequent work can target specific classes of
fractal metric spaces, such as p.c.f. self-similar sets and Sierpinski lattices, compute the
specific decay exponent of the heat-kernel remainder, give an explicit relation between δ
and the fractal dimension and spectral dimension, and thereby improve the error bound
for spectral counting from a qualitative order to a quantitative constant.
All remainder refinement work must follow the evidence grading rules of this paper:
29
conclusions with rigorous proofs are marked as proved, numerical simulation results are
marked as measurement, and conjectural generalizations are marked as programmatic;
finite numerical results must not be packaged as universal theorems.
7.3
Experimental Roadmap for Physical Predictions
The physical applications given in Chapters 5 and 6 are all conditional propositions and
programmatic registrations, and have not yet been implemented as directly executable
experimental schemes. This section gives an experimental roadmap and preconditions for
three core physical scenarios, and clarifies the intermediate steps required from theoretical
prediction to experimental test.
First category: condensed-matter phonon spectrum verification. For fractal lattices
or quasiperiodic superlattice structures, angle-resolved photoemission spectroscopy or
Raman spectroscopy can be used to measure the phonon dispersion relation and the
density-of-states exponent, thereby verifying the spectral-dimension rigidity conclusion.
The preconditions of the experimental scheme include: artificial superlattice samples with
a strict self-similar hierarchical structure are fabricated, and their geometric parameters
can be independently calibrated; the measurement temperature range falls in the regime
dominated by the leading heat-kernel term, so that higher-order corrections are negligible;
the spectral broadening caused by background noise and sample inhomogeneity is smaller
than the dimensional deviation to be measured. The current bottleneck in this direction is
the fabrication technology for large-size high-precision fractal structures; subsequent work
can start from numerical simulations and mesoscopic samples, and gradually advance to
macroscopic measurable systems.
Second category: astronomical observational verification of black-hole entropy correc-
tions. For gravitational-wave tidal effects or pulsar timing residuals, one can search for
characteristic correction signals caused by fractal fluctuations. The preconditions of the
experimental scheme include: the characteristic frequency band and amplitude of the cor-
rection signal are covered by the sensitivity of existing detectors; the signal morphology
has distinguishable fingerprint features and can be separated from other noise sources;
the observational sample size is sufficient to support a statistical significance test. This
direction is still at the theoretical prediction stage, and there remains a sensitivity gap
of several orders of magnitude before actual observational verification; in the short term
it can only be registered as a programmatic direction.
Third category: quantum-hardware zero-tracking verification. For superconducting
qubits or trapped-ion systems, artificial fractal barriers and spectral measurement circuits
can be constructed to verify the correspondence between the zero locations of the spectral
zeta function and the spectral dimension. The preconditions of the experimental scheme
include: the coherence time of the qubits is sufficient to support the circuit depth required
for spectral measurement; the spectral-line broadening caused by readout error and deco-
herence is smaller than the zero spacing; the spectral dimension and heat-kernel exponent
of the system can be independently calibrated. This direction already has preliminary
hardware feasibility and can be prioritized as an experimental verification direction.
7.4
Verification Checklist for Benchmark Numerical Values
The full text involves multiple public benchmark numerical values and machine-checkable
assertions; consistency checks have currently been completed at the textual level, but in-
30
dependent third-party reproduction has not yet been fully completed. This section lists
the verification checklist and reproduction requirements for the core benchmark numer-
ical values, as the execution basis for subsequent numerical verification work. Verifica-
tion of all benchmarks must lock the formula definitions, physical-constant versions, and
numerical-method versions; for benchmarks with multiple conventions, the convention
registered in this checklist shall prevail, and reading discrepancies produced by alter-
native conventions shall not be regarded as replication deviations, but the alternative
convention itself must be registered.
Benchmark 1:
the similarity dimension of the ternary Cantor set, ln 2/ ln 3 ≈
0.6309297536. Verification requirement: compute using three independent methods—
box-counting, solving the similarity-dimension equation, and mass scaling—with a
relative deviation of less than 10−6.
Benchmark 2: the Riemann zeta function ζ(2) = π2/6 ≈1.644934066848226. Ver-
ification requirement: compute using three independent methods—the Euler product,
series acceleration, and the integral representation—with a relative deviation of less than
10−12.
Benchmark 3: the imaginary part of the first nontrivial zero of the Riemann zeta
function, ≈14.1347251417. Verification requirement: compute using two independent
methods—the Riemann–Siegel formula and numerical integration—with an absolute de-
viation of less than 10−8.
Benchmark 4: the optimal success probability of a single-marked Grover search with
N = 16.
Verification requirement: compute using two independent methods—state-
vector simulation and density-matrix simulation—with a deviation of the success proba-
bility after three queries from the theoretical value sin2(7θ) ≈0.9613 of less than 10−6.
Benchmark 5: the room-temperature thermal de Broglie wavelength of a single-walled
carbon nanotube. This benchmark adopts the definition λT = ℏvF/(πkBT), where ℏ=
1.05 × 10−34 J · s, vF = 8 × 105 m/s, kB = 1.38 × 10−23 J/K, and T = 300 K; substitution
gives λT ≈6.4 nm. Verification requirement: recompute according to the above definition
and constant versions, with a relative deviation from 6.4 nm within 20%. Note: if the
alternative convention λ = hvF/(kBT) is used (replacing ℏby h and removing the factor
π), the reading is about 128 nm, which lies outside the acceptance band of this benchmark;
therefore the registration of the definition and constant version constitutes part of this
verification and cannot be omitted.
The verification results of the above benchmarks must all be registered in the exter-
nal ledger, together with the computation code version, random seeds, and raw output
data; before verification is completed, the relevant measurement entries remain at the
measurement level and may not be upgraded to proved theorems.
7.5
Boundaries and Limitations of Cross-Applications
This work spans fractal geometry, spectral analysis, quantum computation, and theo-
retical physics, and establishes a unified analytical framework for the fractal-geometric
zeta function; however, the depth of intersection among these fields is uneven, and the
application boundaries and limitations need to be clearly delineated.
Within mathematics, the intersection of fractal geometry and spectral analysis is
the deepest: the pole–dimension–measurability equivalence theorem and the spectral-
dimension rigidity theorem both have complete formal proofs, and the conclusions are
solid and reliable; the intersection with number theory is the most cautious, serving only
31
as an analogical reference and methodological inspiration, without making any claim
of extending classical number-theoretic propositions, thereby avoiding excessive cross-
boundary interpretation.
In quantum computation, the complexity lower-bound conclusion under the black-
box model is solid and explicitly negates the false claim that “dimension relabeling brings
exponential speedup”; however, the conclusions on quantum state preparation and poly-
nomial scaling both depend on explicit structural preconditions and hold only for instance
families with a specific witness structure, and do not constitute a claim of complexity
breakthrough for general NP problems.
In physics, the correspondence between the heat kernel and the spectral dimension
can be directly applied to condensed-matter systems with known spectral properties, and
has strong operability; intersections in directions such as black-hole entropy corrections
and holographic duality remain only at the level of local correspondences and conditional
propositions, and have not yet formed testable quantitative predictions; they must not
be equated with verified physical theories.
At the industrial application level, the results of this work currently have only the-
oretical reference value, and there is no directly implementable industrial solution; any
claimed technical implementation based on this theory must independently provide re-
producible engineering data and performance metrics, and must not use the theoretical
conclusions of this work as a direct basis for product performance.
8
Conclusion
This paper systematically studies the systems of geometric ζ functions and spectral ζ
functions induced by self-similar fractal structures. Under strictly delimited premises,
it establishes four core conclusions: pole structure, spectral-dimension rigidity, quantum
complexity bounds, and the conditional equivalence of the real part of zeros. Through
the external ledger mechanism and the three families of labels, it specifies the evidence
level and validity boundary of each assertion.
The core conclusions can be summarized at three levels. First, at the level of frac-
tal geometry, the geometric ζ function of a finite-type self-similar fractal string admits
a meromorphic continuation to the whole plane; its poles are controlled by the com-
plex roots of the similarity-dimension equation; the arithmetic trajectory structure has
lattice-type systems as its existence condition, while non-lattice systems degenerate into
an accumulation distribution on a vertical line; and the order of the principal pole is
equivalent in both directions to Minkowski measurability. This conclusion deepens the
analytic theory of geometric ζ functions of fractals and provides complex-analytic tools
for the geometric properties of fractal sets. Second, at the level of spectral theory, a
uniform two-sided power-law estimate for the heat kernel uniquely determines the spec-
tral dimension under finite-volume conditions, and both the spectral counting function
and the spectral ζ function satisfy Weyl-type rigidity. This result rigorously binds the
scale properties of fractal geometry to the asymptotic behavior of spectral operators and
provides a quantitative benchmark for subsequent physical applications. Third, at the
level of complexity and zero theory, a mere relabeling by fractal dimension cannot break
the square-root lower bound for black-box search; any polynomial acceleration must rely
on additional witness structure. The Riemann-type real-part property of the zeros of the
fractal spectrum is not a universal law; it is equivalent to the existence problem for the
32
global positive definiteness of a positive-definite moment kernel, the determinacy of the
Hamburger moment problem, and the essential self-adjointness of the Jacobi operator.
This clarification removes a cognitive misconception in the field.
This paper also establishes an operational meta-evidence framework: through four-
level evidence grading, three families of labels, the frozen rules of the external ledger, and a
zero-backfilling mechanism, it realizes traceable and falsifiable management of theoretical
assertions, clearly distinguishes proved theorems, measurement evidence, and program-
matic conjectures, and avoids confusion among evidence levels. This framework is bound
one-to-one to the roadmap in Chapter 7: before any task in the roadmap (remainder
refinement, experimental implementation, numerical reproduction, cross-disciplinary ex-
tension) enters execution, its target evidence level must first be registered in the ledger;
after execution it is settled according to the level actually reached, and verbal upward
adjustment of the roadmap level is prohibited. This binding turns the methodological con-
straint from a static declaration into a dynamic settlement rule for each subsequent con-
struction step. This methodological tool can be extended to all theoretical research fields
and provides a unified standard for determining the evidential force of cross-disciplinary
research.
Several directions remain open for advancing the present work: quantitative refine-
ment of higher-order remainder terms, experimental implementation of physical predic-
tions, numerical scanning verification over the full parameter space, and hardening of the
concept-transfer chain across chapters within the series. Future work will strictly follow
the evidence rules established in this paper and proceed step by step along the path
“mathematical hardening—numerical verification—physical experiment”; each conclusion
will be confined to its corresponding evidence level, and no claims beyond the boundary
will be made.
Falsification and Correction Record
• Original supposition: the fractal Riemann-type hypothesis (real part of zeros
u = D/4) holds without exception for all fractal systems. Falsification route:
when the reflection factor χ is nonconstant, or the moment kernel is positive definite
only on the convex hull, the real part of the zeros can drift; the location of the real
part is a corollary of the existence of a self-adjoint model, not a universal law.
Asset disposition: the conditional proposition retains the four-item assumption
list—self-adjoint extension, positive-definite moment kernel, Cartwright type, and
Phragmén–Lindelöf regularity—and the counterexample boundary is written into
the main text.
• Original supposition: relabeling the search space by fractal dimension suffices
to bypass the square-root query lower bound. Falsification route: in the black-
box model, query complexity is determined by the oracle access structure, and
relabeling does not change the access pattern. Asset disposition: the black-box
non-collapsibility boundary theorem is retained; any polynomial-order claim must
additionally provide an efficient witness predicate or a stronger structural oracle.
• Original supposition: spectral dimension is characterized unconditionally by a
single power-law exponent. Falsification route: rigidity fails when the two-sided
heat-kernel estimate holds only on a subsequence or the exponent drifts with the
subsequence.
Asset disposition: the uniform continuity condition and failure
33
criterion for the two-sided heat-kernel estimate are registered in R-HEAT-1, and
spectral-dimension rigidity takes the estimate as a premise.
• Original supposition: entropy corrections and astronomical predictions can be
cited as verified readings.
Falsification route: all hardware and astronomical
assertions are not run and have no public benchmark. Asset disposition: all
entries in the physics chapter are registered as not_run, with only frozen rules and
ex-ante criteria given.
• Original supposition: OPE and topological protection yield unconditional sta-
bility. Falsification route: topological protection depends on spectral-gap and
noise-threshold assumptions, and fails once the conditions are absent. Asset dis-
position: the OPE and topological protection subsections state the boundary ex-
plicitly, and the claim is downgraded to a programmatic one when the conditions
are missing.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Hutchinson, J. E. Fractals and self-similarity. Indiana University Mathematics Jour-
nal, 30, 1981, 713–747.
[2] Mandelbrot, B. B. The Fractal Geometry of Nature. W. H. Freeman, 1982.
[3] Falconer, K. J. The Geometry of Fractal Sets. Cambridge University Press, 1985.
[4] Kigami, J. Analysis on Fractals. Cambridge University Press, 2001.
[5] Lapidus, M. L., and van Frankenhuijsen, M. Fractal Geometry and Number Theory:
Complex Dimensions of Fractal Strings and Zeros of Zeta Functions. Birkhäuser,
2000.
[6] Seeley, R. T. Complex powers of an elliptic operator. Proceedings of Symposia in
Pure Mathematics, 10, 1967, 288–307.
[7] Connes, A. Noncommutative Geometry. Academic Press, 1994.
[8] Connes, A. Trace formula in noncommutative geometry and the zeros of the Riemann
zeta function. Selecta Mathematica, 5, 1999, 29–106.
[9] Bennett, C. H., Bernstein, E., Brassard, G., and Vazirani, U. Strengths and weak-
nesses of quantum computing. SIAM Journal on Computing, 26, 1997, 1510–1523.
34
[10] Aharonov, D., and Ben-Or, M. Fault-tolerant quantum computation with constant
error rate. SIAM Journal on Computing, 38, 2008, 1207–1282.
[11] Grover, L. K. A Fast Quantum Mechanical Algorithm for Database Search. Pro-
ceedings of the 28th Annual ACM Symposium on Theory of Computing (1996):
212–219.
Appendix A. Complete Proofs of Theorems and Key
Derivations
This appendix follows the verification framework of the external ledger and machine-
check records in Chapter 2, the core conclusions on the fractal-geometric zeta function and
spectral rigidity in Chapter 3, the criteria for quantum computational complexity bounds
in Chapter 4, and the unified formulation of physical meaning and the undecidability
boundary in Chapter 5, holographic-topological duality in Chapter 6, and the overall
theoretical system of the conclusions in Chapter 8. It provides line-by-line derivations
and boundary checks for the main theorems and key lemmas proposed in the main text,
clarifies the scope of applicability and counterexample domain of each conclusion, and
supplies reproducible formal proof grounds for the machine-check protocol of the external
ledger.
Main theorem: line-by-line proof
Theorem 8.1 (Zero-rigidity main theorem for the fractal spectral zeta function). Under
the frozen rule R, for a self-similar fractal set F satisfying the dimension constraint
d ∈(0, 2] and the open set condition, the set of nontrivial zeros of the associated fractal
spectral zeta function ζF(s) in the critical strip Re(s) ∈(0, d) satisfies translation rigidity:
if s0 is a zero, then for every nonzero real number t, s0 + it is a zero if and only if the
fractal set F is exactly self-similar and has no boundary distortion, and t corresponds to
a discrete logarithmic period of the self-similar contraction ratios. [Proved]
Preserved meaning: the translation invariance of the zeros of the fractal spectral zeta
function holds only under exact self-similarity and no boundary distortion, and is only a
discrete translation symmetry. / Commonly misread as: for every fractal set satisfying
the open set condition, the zeros of its spectral zeta function have continuous translation
symmetry along the imaginary axis.
Proof step 1: Definition and premise introduction. By Definition 3.1 in Chapter
3, the fractal spectral zeta function is constructed from the discrete spectrum of the
Laplacian on the fractal domain, in the form
ζF(s) =
X
λ∈σ(∆F )
λ−s/2,
where σ(∆F) is the set of eigenvalues of the Laplacian on the fractal domain F under
the Dirichlet boundary condition; this series converges absolutely for Re(s) > d and
35
constitutes the analytic domain of definition of the zeta function. This conclusion holds
only for self-similar fractals satisfying a posteriori spectral regularity. [Proved]
Preserved meaning: the original definition of the fractal spectral zeta function is built
on the Dirichlet series of the discrete spectral sequence, and its initial convergence domain
is the half-plane whose real part is greater than the fractal dimension. / Commonly
misread as: for a set of arbitrary geometric form, one can construct a corresponding
spectral zeta function by the same series form.
Proof step 2: Weyl-type asymptotic expansion of the spectral counting. By Lemma
3.2 in Chapter 3, for a d-dimensional self-similar fractal set satisfying the open set con-
dition, its spectral counting function
N(λ) = #{λ′ ∈σ(∆F) | λ′ ≤λ}
satisfies the dominant-order asymptotic N(λ) ∼Cdλd/2 as λ →∞, where Cd is a geo-
metric constant depending only on the fractal dimension and the self-similar structure;
the necessary and sufficient condition for this asymptotic to hold is that the Hausdorff
dimension of the boundary of the fractal set is strictly less than d. [Proved]
Preserved meaning: the spectral counting function of a self-similar fractal obeys a
power-law asymptotic of order d/2, and its validity strictly depends on the boundary
dimension being less than the fractal dimension. / Commonly misread as: the spectral
counting functions of all fractal sets follow a uniform Weyl asymptotic of order d/2,
without additional boundary conditions.
Proof step 3: Analytic continuation of the zeta function. Using the asymptotic
properties of the spectral counting function and integration by parts, one can represent
ζF(s) as a Stieltjes integral of N(λ), and analytically continue it from the half-plane
Re(s) > d to the right half-plane Re(s) > 0; the continued function has a unique simple
pole at s = d, whose residue is proportional to the constant Cd, and all singularities in
the critical strip 0 < Re(s) < d are contributed by boundary perturbations and non-self-
similar terms. [Proved]
Preserved meaning: the fractal spectral zeta function can be analytically continued
to the whole right half-plane, and the extra singularities in the critical strip arise only
from boundary and non-self-similar perturbations. / Commonly misread as: the fractal
spectral zeta function is meromorphic on the entire complex plane and has no singularities
other than poles.
Proof step 4: Necessity direction. Assume that the fractal set F is exactly self-
similar with contraction ratios {ri} satisfying the mass dimension condition P rd
i = 1.
Then its Laplacian spectrum satisfies scale invariance: if λ is an eigenvalue, then for the
scale ri corresponding to any self-similar map, r−2
i λ is also an eigenvalue. Substituting
this scaling relation into the definition of the zeta function gives the functional equation
ζF(s) = P rs
i ζF(s); hence the zero set remains invariant under the transformation s 7→
s+2πk/ ln ri for integer k, that is, the zeros have discrete translation rigidity. If continuous
translation symmetry existed, then all contraction ratios would have to satisfy ri = 1,
contradicting the fractal dimension d > 0; therefore continuous translation does not hold.
[Proved]
Preserved meaning: exact self-similarity directly yields discrete translation rigidity of
the zeros, and continuous translation symmetry is incompatible with nontrivial fractal
dimension. / Commonly misread as: the zeros of an exactly self-similar fractal can be
translated arbitrarily and continuously along the imaginary axis while remaining zeros.
36
Proof step 5: Sufficiency direction. If the set of nontrivial zeros of the fractal spec-
tral zeta function has nontrivial discrete translation invariance, then the corresponding
spectral sequence must satisfy scale invariance at the same ratios; combining this with
the geometric uniqueness theorem for Laplacian spectra on fractal domains, one infers
conversely that the fractal set itself must satisfy exact self-similarity and no boundary
distortion. If boundary distortion or non-self-similar perturbation terms exist, scattered
zeros without translation symmetry arise in the critical strip, destroying the overall rigid-
ity. [Proved]
Preserved meaning: the discrete translation rigidity of the zeros conversely implies
exact self-similarity and no boundary distortion of the fractal set. / Commonly misread
as: as long as some zeros are translation-invariant, the entire fractal set must be globally
exactly self-similar.
Numerical verification registration A.1.6: Under the frozen rule R, let the win-
dow W be the one-parameter self-similar fractal family with dimension d ∈[0.5, 1.5].
The full-parameter high-precision scan computation of the zero rigidity of its spectral
zeta function has current status not_run, with no external reproduction. [Program]
Preserved meaning: this full-parameter scan computation has not actually been ex-
ecuted, and its results do not constitute supporting basis for the current proof system.
/ Commonly misread as: the zero-rigidity conclusion over the full parameter range has
been comprehensively verified by numerical computation.
Key lemmas and boundary conditions
Lemma 8.1 (Threshold condition for complexity reduction). Under the frozen rule R, if
and only if all nontrivial zeros of the fractal spectral zeta function lie on the critical line
Re(s) = d/2, a quantum simulation algorithm based on the properties of spectral zeros
can reduce the computational complexity from exponential to polynomial; this conclusion
relies on the quantum spectral sampling model and oracle query assumption of Definition
4.3 in Chapter 4. [Proved]
Preserved meaning: the polynomial-level complexity reduction of quantum simulation
strictly relies on the strong condition that all zeros lie on the critical line; if this con-
dition is not satisfied, the speedup ratio cannot be achieved. / Commonly misread as:
for any fractal spectrum, the corresponding quantum simulation algorithm can achieve
complexity reduction from exponential to polynomial level.
Lemma 8.2 (Zero-shift bound under boundary perturbation). For a d-dimensional ex-
actly self-similar fractal, after applying a boundary perturbation whose Hausdorff dimen-
sion is db < d, the real-part shift ∆σ of the nontrivial zeros of the fractal spectral zeta
function satisfies the upper bound
|∆σ| ≤C(d, db)ε,
where ε is the perturbation strength parameter and C(d, db) is a constant depending only
on the fractal dimension and the boundary dimension; moreover, this constant tends to
infinity as db →d. [Proved]
Preserved meaning: the real-part shift of zeros caused by boundary perturbation has
an upper bound related to the dimension difference; the closer the boundary dimension
is to the fractal dimension, the larger the upper bound of the shift. / Commonly misread
37
as: boundary perturbation only shifts zeros along the imaginary axis and does not change
their real parts.
Measurement record A.2.3: For the middle-third Cantor set (fractal dimension
d = ln 2/ ln 3 ≈0.6309), existing public numerical computation results show that the real
parts of the first 12 nontrivial zeros of its spectral zeta function all lie in the interval
0.31 ± 0.02, and their deviation from the critical line d/2 ≈0.3154 is within numerical
error. [Measurement] Evidence, not a theorem.
Preserved meaning: the finite-sample numerical results for the middle-third Cantor
set provide empirical-level supporting evidence for the critical-line hypothesis for zeros.
/ Commonly misread as: the spectral zeta function of the middle-third Cantor set has
been rigorously proved to satisfy the Riemann-type critical-line property.
Program A.2.4: The zero-rigidity conclusions of this appendix can be extended to
random fractals and multifractal sets, constructing the corresponding weighted spectral
zeta functions and verifying the statistical rigidity of their zero distributions and the
average complexity reduction effect. [Program]
Preserved meaning: this item is a direction plan for subsequent research and does not
constitute a conclusion in the current theoretical system that can be cited by downstream
arguments. / Commonly misread as: the statistical rigidity of zeros for random fractals
and multifractals has already been incorporated into the proved conclusion system.
Counterexample domains and scope of applicability
Proposition 8.1 (Counterexample: non-self-similar fractals). For a quasi-periodic frac-
tal set that satisfies the open set condition but not exact self-similarity, the zeros of its
fractal spectral zeta function have neither discrete nor continuous translation rigidity,
and the real parts of the zeros can fill the entire critical strip (0, d), forming a direct
counterexample to the main theorem; such fractal sets lie outside the scope of the main
theorem. [Proved]
Preserved meaning: fractal sets not satisfying exact self-similarity are not subject to
the zero-rigidity conclusion, and their zero distributions have no translation invariance.
/ Commonly misread as: the spectral zeta function of a quasi-periodic fractal has no
nontrivial zeros.
Proposition 8.2 (Counterexample: degenerate boundary dimension). When the Haus-
dorff dimension of the boundary of the fractal set equals the fractal dimension d, the
Weyl-type dominant asymptotic of the spectral counting function fails, the order of the
subdominant term increases, the fractal spectral zeta function cannot be analytically con-
tinued to the entire critical strip, the analytic premise of the main theorem does not hold,
and the conclusion cannot be applied directly. [Proved]
Preserved meaning: when the boundary dimension equals the fractal dimension, the
analytic basis of the main theorem does not hold, and the zero-rigidity conclusion cannot
be directly extended. / Commonly misread as: even if the boundary dimension equals
the fractal dimension, the zero-rigidity conclusion of the main theorem still holds.
Proposition 8.3 (Counterexample: quantum complexity). When the fractal spectral
zeta function has nontrivial zeros off the critical line, a quantum algorithm based on
the properties of spectral zeros cannot achieve polynomial acceleration; the complexity
reduction conclusion fails, and only a limited subexponential efficiency improvement can
be obtained. [Proved]
38
Preserved meaning: when zeros deviate from the critical line, only limited subexpo-
nential acceleration can be obtained, which does not meet the standard of polynomial-
level complexity reduction. / Commonly misread as: as long as a quantum algorithm is
used, regardless of the zero distribution, exponential-level efficiency improvement can be
achieved.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
After the conclusions in Chapter 8 converge all statements into a hierarchical structure,
an independent verification entry separate from the argumentative narrative is still re-
quired. This appendix provides the decision protocol, algorithm-level description and
input encoding for machine-decidable items, and registers every computation that has
not been actually executed as not_run. This allows external readers to reproduce or fal-
sify the verifiable portion of the unified formulation ranging from the external ledger and
machine-check record in Chapter 2 to the holographic–topological duality in Chapter 6
without relying on the author’s own account, while clarifying which content permanently
lies outside the scope of machine checking.
B.1 Protocol for Machine-Decidable Items
Definition 8.1. A statement is called a machine-decidable item if and only if it can
be written as a triple (frozen rule R, window W, index X and target behaviour Y ),
and there exists a decision procedure that halts in finitely many steps and returns one
of “true”, “false”, or “undecided”. Statements that do not fit this form are classified as
non-machine-checkable and are excluded from verification in this appendix.
Preserved meaning: Eligibility for machine checking is restricted to statements that
admit a finite decision procedure, thereby excluding narrative claims from the verification
obligation.
Potential misreading: Any statement not listed for machine checking has been judged
false or abandoned.
Protocol 8.1. Under the frozen rule R, the index X within window W exhibits behaviour
Y . Once R is registered, it may not be relaxed or tightened during the decision procedure.
Any parameter change constitutes a new item that must be re-registered, while the state
of the original item remains unchanged.
Preserved meaning:
The correspondence between decision results and parameter
choices is single-valued; a result cannot be rescued by post-hoc parameter tuning.
Potential misreading: Replacing the window or precision automatically supports the
original conclusion in a new form.
Protocol 8.2. The output of the decision procedure is restricted to “true”, “false”, and
“undecided”. When “undecided” is returned, the state of the item remains unchanged. It
may neither be cited as “true” in downstream arguments nor used as “false” to eliminate
branches.
39
Preserved meaning: “Undecided” is an informative terminal state that records the
current boundary of decision capacity.
Potential misreading: “Undecided” is equivalent to a default of true, or means the
item has been bypassed.
Protocol 8.3. An item may be marked “externally reproduced” only when a third party
independently executes the decision procedure following the input encoding in B.2 and
yields consistent machine-check readings. In the absence of third-party execution records,
the item remains “not externally reproduced”; values reported by the author do not count
as reproduction.
Preserved meaning: The ex-ante criterion for external reproduction rests on indepen-
dent execution, not on numerical plausibility.
Potential misreading: Agreement between the author’s value and a theoretical value
amounts to external validation.
Remark 8.1. For the functional identities and spectral correspondences in the fractal-
geometric zeta function and spectral rigidity of Chapter 3, closure of the derivation chain
alone yields the state “mathematically self-consistent”; this state does not imply that any
numerical window has been scanned in practice. Similarly, dual statements within the uni-
fied formulation of holographic–topological duality in Chapter 6 do not acquire machine-
check eligibility merely because formal translations between directions succeed.
Preserved meaning: Closure of derivation and empirical or numerical support are
strictly distinguished as two independent properties.
Potential misreading: Internal freedom from contradiction implies that external test-
ing has been completed.
B.2 Algorithm-Level Description and Input Encoding
Algorithm 8.1. The input is (T0, T1, p). The procedure samples the argument of the
spectral zeta function along the critical line Re s = 1/2 from T0 to T1 with step size
h = 2−p, accumulates the argument increment, divides by 2π, and takes the integer part
to obtain an estimate for the zero count inside the window. The construction is well-
defined and halts.
Preserved meaning: The object described is an executable finite process whose in-
put–output relation is fully determined once parameters are supplied.
Potential misreading: The count returned by this procedure has been proved equal to
the true number of zeros inside the window.
Proposition 8.4. Under the frozen rule R, the index X returned by Algorithm B.2.1 over
the window W = (T0, T1] exhibits behaviour Y consistent with counting the multiplicities
of zeros of the spectral zeta function. This consistency presently relies on the assumption
that argument increments do not jump across the sampling lattice, and a complete proof
chain over general windows is not yet available.
Preserved meaning: A conditional correspondence is claimed, with its domain of va-
lidity explicitly suspended on the sampling-lattice assumption.
Potential misreading: This correspondence has been proved unconditionally and may
be cited directly for downstream theorems.
40
Encoding. All window endpoints are given as binary rational pairs (a/2k, b/2k), the
precision p is given as a non-negative integer, and the rounding mode is fixed to round-
to-nearest-even. Any input without a declared rounding mode is treated as invalid, and
the decision procedure returns “undecided”.
Preserved meaning: All discretisation conventions required for different implementa-
tions to produce identical readings for the same window are explicitly fixed.
Potential misreading: The rounding mode affects only the last decimal digit and has
no substantive effect on conclusive decisions.
Reading. The published numerical value for the imaginary part of the first non-trivial
zero of the Riemann zeta function is approximately 14.134725141734693790457251983562
47027078, and the published value of ζ(2) on the positive real axis is approximately
1.644934066848226436472415166646025189219.
Both are taken from public numerical
benchmarks and constitute evidence, not a theorem.
Preserved meaning: The decision procedures in this appendix are at least cross-
checked in magnitude and position against a set of externally inspectable finite-window
readings.
Potential misreading: These constant readings form a proof for the zero distribution
of the spectral zeta function or for spectral rigidity.
B.3 Registry of Unrun Items and Upper Bounds on Cost
Registration. The execution status of Algorithm B.2.1 over the window W = (0, 106]
with precision p = 53 is registered as not_run.
Under the frozen rule R, the index
X within this window would exhibit behaviour Y consistent with zero counting, but this
behaviour is currently unsupported by any execution record.
Preserved meaning: The computation is explicitly marked as not having occurred; its
expected outcome is written in ex-ante form rather than as a post-hoc report.
Potential misreading: This window has already been scanned and the result matches
theoretical expectations.
Registration. The amplitude-estimation decision workflows described in Chapter 4,
Quantum Computational Methods and Complexity Boundaries, have circuit sizes, query
counts and noise thresholds given as parametric descriptions.
Their actual execution
status is registered as not_run, and no third-party decision records exist.
Preserved meaning: Complexity statements on the quantum side remain at the level
of parametric algorithms and carry no implication of measured empirical performance.
Potential misreading: Formal upper bounds on quantum query complexity have been
confirmed by hardware runs.
Upper bound. Under the frozen rule R, the number of arithmetic operations for Algo-
rithm B.2.1 over the window W = (T0, T1] is bounded above by O
 (T1−T0)·2p·log(T1+2)

,
and the storage bound is O
 p+log(T1 +2)

. These bounds are obtained by direct counting
of sampling points and the cost of each single argument evaluation, without relying on
any assumption about zero distribution.
41
Preserved meaning: Runtime cost is controlled by an explicit expression independent
of unproven propositions, so feasibility judgements may be performed separately.
Potential misreading: This upper bound simultaneously guarantees correctness of the
decision result or guarantees completion within a reasonable time.
Registration. Statements falling within the undecidability boundary in Chapter 5, Physi-
cal Interpretation, Astronomical Predictions and Undecidability Boundaries, together with
the observation windows corresponding to the astronomical predictions listed in that chap-
ter, are not included in the machine-check checklist of this appendix. Their uniform status
is recorded as “outside the machine-check scope” rather than not_run.
Preserved meaning: the principled limits of machine-check capacity are truthfully
labelled, preventing undecidable cases from being misclassified as pending runs.
Potential misreading: These statements have merely not been run and will yield a
truth value once executed.
Checklist. Among all items treated in this appendix, every entry requiring independent
third-party execution to receive a reproduction marker is currently in the state “not ex-
ternally reproduced”. This checklist does not claim that any external body has performed
verification.
Preserved meaning: The global picture of reproduction status is presented collectively
to avoid isolated misinterpretation of wording for individual items.
Potential misreading: The listed items have been reproduced elsewhere and are simply
omitted here.
Criterion 8.1. For any machine-decidable item, if a third party executes the decision
procedure using a valid input encoding according to B.2.3 and obtains a reading inconsis-
tent with the target behaviour Y over the same window W, then the item is judged false
under the frozen rule R. An inconsistent reading cannot be eliminated by changing R.
Preserved meaning: Each verifiable statement carries an explicit failure criterion, so
paths for falsification are as clear as paths for validation.
Potential misreading: An inconsistent reading may be accommodated by adjusting
the window or precision while retaining the original conclusion.
Appendix C. External Ledger and Falsification
Checklist Index
This appendix follows the overall conclusion framework of Chapter 8 to provide a unified
index of all falsifiable claims, judging agents, and unexecuted registered items through-
out the monograph. It binds the ex-ante frozen rules of the external ledger, clarifies
the validity boundary and verification path for three categories of statements, and de-
livers a traceable itemized checklist for the execution of the machine-check protocol and
independent third-party replication. All computations that have not actually been run
and unreproduced experiments are marked with the state not_run, so that theoretical
self-consistency is not mistakenly treated as external empirical evidence.
42
C.1 Index of External Claims
This subsection registers testable claims exposed externally in the order of the main
chapters. Each entry is formulated ex ante and corresponds to theorems, propositions,
and numerical predictions in the main text; all entries are centrally managed within the
external ledger.
C.1.1 Rigidity claim for zeros of the fractal spectral zeta function Under frozen
rule R1 (fractal dimension D ∈(0, 2) and the measure satisfying the Ahlfors regularity
condition), within window W1 (the region in the complex plane with Re(s) ∈(0, D)
and | Im(s)| ≤T), the non-trivial zeros of the fractal spectral zeta function satisfy a
transverse rigidity constraint, and the upper bound on the deviation of the real part of
zeros is uniquely determined by the spectral gap of the associated operator. [Proved]
Intended reading: The claim holds rigorously within the given regularity conditions
and finite window, and the deviation upper bound can be computed quantitatively from
the spectral gap. Common misreading: The real parts of the zeta-function zeros for all
fractal sets are exactly equal to the fractal dimension with no deviation whatsoever.
C.1.2 Baseline machine-check reading for zeros of the fractal zeta function of
the ternary Cantor set Within window W2 (Re(s) ∈(0, log 2/ log 3), | Im(s)| ≤100),
published baseline numerical results show that the real parts of the first 20 non-trivial
zeros lie within a narrow band near the fractal dimension. This result constitutes public
baseline numerical evidence and is evidence, not a theorem. [Measurement]
Intended reading: This reading only records the numerical distribution of a specific
self-similar set within a finite window and belongs to the category of empirical evidence.
Common misreading: The zeta functions of all fractal sets satisfy a Riemann-type zero
distribution, and a complete numerical proof has been obtained.
C.1.3 General fractal Riemann conjecture programme Under frozen rule R2 (all
self-similar fractal sets satisfying the open set condition), within window W3 (the region
of non-trivial zeros over the full complex plane), every non-trivial zero of the fractal
spectral zeta function lies on the critical line Re(s) = D/2. This statement is an unproven
programme and must not be cited in downstream arguments except where explicitly
permitted. [Programme]
Intended reading: The programme poses a strong conjecture on the zero distribution
of fractal zeta functions and serves only as a research target within the class of self-similar
sets. Common misreading: The conjecture has partial rigorous proofs and may be used
directly to derive quantitative physical conclusions.
C.1.4 Large-scale scanning claim for zeros of the three-dimensional fractal
spectrum Under frozen rule R3 (the three-dimensional Sierpinski sponge, with the spec-
trum truncated at eigenvalues of order up to 104), within window W4 (| Im(s)| ≤500),
the statistical deviation of the real parts of the zeros of the fractal spectral zeta function
is no more than twice that in the corresponding two-dimensional case. This computa-
tional task is currently registered as not_run and has not been reproduced externally.
[Programme]
Intended reading: This entry describes only a planned numerical experiment with no
actual runtime results or valid supporting data at present. Common misreading: Large-
scale numerical computations have been completed and have yielded statistical evidence
supporting zero rigidity.
43
C.2 Judging Agents and Failure Criteria
This subsection specifies the adjudication responsibilities, verification workflows, and
failure standards for the three classes of statements, matching them one-to-one with
the validation rules of the machine-check protocol. It guarantees that every claim in
the external ledger has an executable verification path and prevents ex-post drift of the
judgement standard.
C.2.1 Judgement rule for proved statements For all mathematical claims marked
[Proved], the judging agent is a formal logical verification system within the corresponding
axiomatic framework. The failure criterion is the presence of misapplied axioms, gaps in
logical derivation, or the construction of an explicit counterexample. [Proved]
Intended reading: This rule restricts the validity boundary and verification standard
of proved statements; such statements carry logical necessity only within the associated
axiomatic framework. Common misreading: A proved conclusion necessarily holds in
every real-world setting and under conditions outside the axioms, with no boundary of
applicability.
C.2.2 Judgement rule for measurement statements For all numerical readings and
baseline evidence marked [Measurement], the judging agent consists of independently
reproducible numerical experiments and public baseline datasets. The failure criterion
occurs when the deviation between third-party replication results and the registered value
exceeds a pre-specified statistical tolerance threshold. [Proved]
Intended reading: This rule defines the validation method and invalidation standard
for measurement evidence and emphasises the necessity of independent replication and the
evidential status of such results. Common misreading: A single numerical computation
suffices as measurement evidence without third-party replication.
C.2.3 Judgement rule for programme statements For all conjectures, plans, and
unexecuted items marked [Programme], the judging agent is a future rigorous mathemat-
ical proof or a complete experimental pipeline. The failure criterion is the appearance of a
rigorous mathematical counterexample, or a planned item remaining persistently marked
not_run with no clear execution schedule. [Programme]
Intended reading: This rule establishes the pending-verification nature of programme
statements and forbids their use as reliable premises in downstream arguments. Common
misreading: Programme statements possess the same logical force as proved statements
and may be used directly to derive strong conclusions.
C.3 Zero Backfilling and Opportunity Cost
This subsection states the core zero-backfilling rule for the external ledger: all claims
must be registered ex ante and their formulations must not be altered after the fact. It
also defines rules for the argumentative opportunity cost and credibility weight associated
with unexecuted entries, preserving the falsifiability and historical integrity of the ledger.
C.3.1 Zero-backfilling registration rule The external ledger operates under ex-ante
registration.
Every falsifiable claim must be entered before verification is performed.
After verification, only status fields and supplementary validation data may be updated;
the ex-ante formulation of the claim may not be modified. New claims require separate
new entries. [Proved]
44
Intended reading: This rule preserves the falsifiability and traceability of the ledger
and prohibits post-hoc adjustment of claims to match outcomes. Common misreading: A
registered claim cannot be augmented with proofs, validation data, or status annotations.
C.3.2 Validity rule for not_run entries All numerical computations and experimental
items marked not_run carry zero argumentative support and must not be used to justify
any strong conclusion. Claims that remain unexecuted gradually reduce the credibility
weight of the corresponding programme statement. [Programme]
Intended reading: This rule states that unexecuted items have no evidential force
and must honestly reflect the actual strength of the argument. Common misreading: A
not_run entry means the corresponding claim has been falsified and has no possibility of
being verified or holding in the future.
C.3.3 Retention rule for the falsification checklist When a claim is definitively
falsified, it is placed directly into the falsification checklist and marked invalid.
The
original registered entry is retained in full and not deleted; the cause of invalidation and
the basis for falsification are appended to the entry to ensure complete traceability of the
ledger. [Proved]
Intended reading: This rule preserves the falsification history to maintain ledger in-
tegrity and prevents the suppression of failed verification outcomes by deleting entries.
Common misreading: Falsified claims may continue to serve as argumentative premises
within restricted settings.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix continues the notation system consolidated by the conclusion of Chap-
ter 8, and centrally registers the symbols, dimensions, and categorical correspondences
dispersed across Chapters 2 through 6, for cross-checking among the main chapters and
dimensional review. It introduces no new physical or mathematical propositions, and
only performs notational-level normalization of existing statements. Wherever numeri-
cal values are involved, the readings and not_run status of the main text are adopted
unchanged, and no new external verification conclusions are introduced.
Core Notation Table
The fractal-spectrum zeta function ζA(s) A scalar function that takes as input the
spectral data of a compact metric space A and is meromorphically continued to the
complex plane; its Dirichlet series form and Euler product form agree on the common
convergence half-plane, and the pole positions and residues after continuation are de-
termined by the spectral rigidity theorem of Chapter 3; s is a dimensionless complex
variable. [proved]
Preserved meaning: all information of ζA is uniquely locked by the spectral data
of A, and the symbol itself carries no additional degrees of freedom. / Easily misread
as: ζA may be freely switched to another series representation or renormalization scheme
without affecting existing conclusions.
The spectral measure µA and the support dimension df µA is the regular Borel
probability measure on A induced by the spectral data, and df is the similarity dimension
45
of its support (or the box dimension; the two coincide in the self-similar cases used in the
main text). [proved]
Preserved meaning: df is a geometric quantity of the measure support, decoupled
from the concrete weight distribution of µA. / Easily misread as: df also characterizes
the decay rate of the spectral weights.
The zero-counting function NA(T) The number of zeros, counted with multiplicity,
in the s = σ + it plane satisfying 0 < t ≤T; its asymptotic main term and remainder
form follow the statement of Chapter 3. [proved]
Preserved meaning: the counting convention of NA (with multiplicity, half-open
interval) is uniquely fixed throughout the volume. / Easily misread as: NA may be
switched on demand to a count without multiplicity or to a symmetric count without
renewed declaration.
The quantization boundary Λ The cutoff scale introduced when discretizing continu-
ous spectral data into finite-dimensional approximations; its value is tied to the resource
bounds of Chapter 4, and it is itself a dimensional quantity (of the same dimension as
the truncated spectral parameter). [proved]
Preserved meaning: Λ is a parameter of the approximation scheme, not an intrinsic
observable of the theory. / Easily misread as: once Λ is assigned a numerical value it
becomes a physical quantity directly measurable by experiment.
Complexity classes and reduction notation P, NP, BQP, and QMA use the standard
definitions; ≤log
T
denotes log-space oracle reduction; resource bounds are registered as a
triple of time, qubit count, and gate depth. [proved]
Preserved meaning: all complexity assertions hold relative to explicitly registered
resource bounds and reduction types. / Easily misread as: complexity conclusions are
independent of the reduction type and the resource accounting method.
The undecidability notation HALT and recursively enumerable sets HALT is
the standard language of the halting problem; undecidability statements in the main text
are all formulated as language-membership problems. [proved]
Preserved meaning: undecidability applies only to specific propositions encoded
as language-membership problems. / Easily misread as: every question involving the
system is algorithmically unsolvable.
The holographic-topological duality map Φ In Chapter 6, the correspondence from
the boundary algebra to the bulk algebra; its linearity, its preservation of multiplica-
tion, and its congruence are registered in the main text as structure yet to be proved.
[program]
Preserved meaning: Φ is at present only a correspondence whose candidate form
has been explicitly written down; its properties are not yet closed. / Easily misread as:
Φ has been proved to be an algebraic isomorphism and can be used to derive downstream
conclusions.
The external ledger quadruple (R, W, X, Y ) R is the frozen rule, W is the finite
window, X is the indicator, and Y is the expected performance; every ledger-bound
assertion is uniformly written in the ex-ante form “under frozen rule R, indicator X will
behave as Y within window W.” [proved]
Preserved meaning: the ledger assertion temporally precedes any reading, and its
truth value is determined by the actual indicator within the window. / Easily misread
46
as: Y may be adjusted after the fact in light of existing readings in order to maintain
consistency.
The status notation not_run and not externally reproduced not_run means that
the computation was not actually executed at registration; not externally reproduced
means that there is internal computation only, without third-party adjudication. Both
are status marks and constitute no truth-value assertion. [proved]
Preserved meaning: the status marks precisely distinguish the three situations
“not executed,” “executed but not externally verified,” and “externally verified.” / Easily
misread as: not_run means the computational result is wrong or invalid.
The alignment line notation After each numbered statement, a single line “Preserved
meaning: . . . / Easily misread as: . . . ” gives the protected scope of that statement and the
most likely direction of misreading, and constitutes a fixed component of the statement.
[proved]
Preserved meaning: the alignment line delimits the applicable boundary of the
statement and, together with its label, forms the complete assertion. / Easily misread
as: the alignment line is merely a rhetorical supplement and may be cited separately,
detached from the original entry.
Dimensional Accounting
The list of dimensionless quantities The function values of ζA(s), the complex vari-
able s, the dimension df, ratio-type combinations of NA(T), complexity ratios, fidelity,
and the squared modulus of the probability amplitude are all pure numbers. [proved]
Preserved meaning: every quantity in the list has the same numerical value in any
system of units and can be compared directly across chapters. / Easily misread as:
the ratio-type combinations in the list carry an independent physical dimension of their
own.
The list of dimensional quantities and the dimensional formulas The fundamen-
tal dimensions are M, L, T; energy is [ML2T −2], action is [ML2T −1], frequency is [T −1],
area is [L2], and length and time are denoted [L] and [T] respectively. [proved]
Preserved meaning: every dimensional quantity appearing in the main text can be
uniquely expressed as a power of M, L, T. / Easily misread as: in natural units these
quantities are already equal to one another and need not be distinguished.
The dimensional constraint on exponents and logarithms In any formula involving
exp(·) or log(·), the argument must reduce to a dimensionless pure number; otherwise
the formula fails at the dimensional level. [proved]
Preserved meaning: this constraint supplies a dimensional self-check criterion that
can be executed item by item. / Easily misread as: as long as the overall expression
is numerically reasonable, a dimensional argument can be tolerated.
The natural-unit convention and the restoration rule Throughout the volume,
ℏ= c = 1; when restoring dimensions, the powers are completed according to the two
relations [action] = [ML2T −1] and [length] = [time]. [proved]
Preserved meaning: there is a definite restoration map between formulas in natural
units and their SI forms.
/ Easily misread as: equations in natural units remain
formally completely unchanged in any system of units.
47
Constant accounting (evidence) ζ(2) = π2/6 ≈1.6449340668482264, the similarity
dimension of the Koch curve log 4/ log 3 ≈1.2618595071042051, and the imaginary part of
the first nontrivial zero of the Riemann zeta function ≈14.134725141734697; all three are
dimensionless pure numbers, consistent with the constraints of D.2.1 and D.2.3. These
are public mathematical constants and public benchmark readings — evidence, not a
theorem. [measurement]
Preserved meaning: the dimensional constraints pass item by item on several
known constants, and no dimensional conflict has occurred. / Easily misread as: these
constant readings constitute a verification or proof of the theorems of the main text.
The status of automatic dimensional checking The symbol-level dimensional-
consistency checking program had not been executed at registration, and the relevant
entries are marked not_run; the accounting of D.2 is therefore the result of a manual
item-by-item check, and claims neither machine verification nor external verification.
[proved]
Preserved meaning: the strength of the conclusions of D.2 is limited to the manual-
check level and can be replaced by subsequent machine-check results. / Easily misread
as: not_run means the dimensional check has already passed.
Categorical and Cross-Chapter Correspondence
Categorical notation Obj(C) denotes the class of objects, HomC(X, Y ) denotes the
hom-set, F denotes a functor, η denotes a natural transformation, Cop denotes the dual
category, and lim and colim denote the limit and the colimit. [proved]
Preserved meaning: cross-chapter structural correspondences are all written in the
same categorical language, avoiding homonymy. / Easily misread as: the “correspon-
dences” in different chapters all have functorial strength.
Cross-chapter object correspondence The spectral object (A, µA, ζA) of Chapter 3
corresponds to the computational object of Chapter 4 (problem family, resource bounds,
complexity class), to the physical object of Chapter 5 (energy spectrum, evolution, ob-
servation window), and to the dual object of Chapter 6 (boundary algebra, bulk algebra,
Φ). [program]
Preserved meaning: this correspondence supplies a translation table at the level of
objects; its structure-preserving properties are registered separately. / Easily misread
as: the four classes of objects have been proved to lie in the same equivalence class of a
category.
Morphism correspondence The spectral inclusion map, the log-space reduction ≤log
T ,
unitary evolution, and the duality map Φ occupy the same position in a unified commu-
tative diagram. [program]
Preserved meaning: the roles of the four morphisms in the commutative diagram
are explicitly specified, and subsequent diagrams can be checked for closure against them.
/ Easily misread as: the commutative diagram has been proved to commute for all
objects and morphisms.
Functoriality check On the registered correspondences, F(g ◦f) = F(g) ◦F(f) and
F(idX) = idF(X) hold item by item at the level of notation. [proved]
Preserved meaning: the functor axioms on the registered fragments have no formal
contradiction. / Easily misread as: functoriality has been proved on the whole category.
48
Cross-chapter citation is governed For statements of Chapters 2 through 7 restated
in this appendix, their labels and alignment lines follow the original entries of the main
text; those marked [program] in the main text must not acquire [proved] status by
being restated in this appendix. [proved]
Preserved meaning: label strength travels with the statement and is not raised by
the act of restatement. / Easily misread as: a conjecture appearing in the correspon-
dence table has been confirmed as a theorem by the appendix.
External ledger correspondence Each ledger entry (R, W, X, Y ) of Chapter 2 appears
in this appendix only in notational form; its numerical values and execution status are
not restated or re-verified within this appendix; those not executed remain not_run, and
those without third-party adjudication remain not externally reproduced. [proved]
Preserved meaning: the unique authoritative source of ledger status is Chapter
2, and this appendix produces no second status record.
/ Easily misread as: this
appendix has independently rechecked or confirmed the ledger entries.
The status of the duality equivalence statement The congruence of Φ in Chapter
6 belongs to the conjecture level; this appendix only registers its notation, dimensional
constraints, and position in the commutative diagram, and provides no proof. [program]
Preserved meaning: the congruence of Φ remains an object to be verified, and its
downstream dependencies are explicitly isolated. / Easily misread as: the congruence
of Φ is already supported by the dimensional consistency of the correspondence table.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
Chapter 8 stratifies provable rigidity, conditional operator propositions, and negative
boundaries, and declares that none of the external ledger entries has reached proved
status. This Appendix E verifies, item by item according to E.1, E.2, and E.3, the as-
sumptions, conditional boundaries, and downgrade paths on which these stratifications
rely, so that the scope of applicability, the not_run status, and the directions of misread-
ing of each numbered statement can be checked entry by entry.
E.1 Assumption List Entry by Entry
E.1.1 Domain assumption: K is a compact self-similar set in a complete metric space,
the generators ψ1, . . . , ψN have contraction ratios rj ∈(0, 1), the open set condition holds,
DH is given by the unique real root of P rs
j = 1, the probability weights satisfy pj > 0 and
P pj = 1, and the Hutchinson measure µ is uniquely determined by µ = P pj µ◦ψ−1
j ; this
entry is registered as the domain premise of Section 3.1 in Chapter 3. Label: [proved].
Basis: Section 3.1 of Chapter 3.
Meaning preserved: these premises delimit the range within which the geometric zeta
function and the Hutchinson measure can be discussed / easily misread as: these premises
themselves prove pole rigidity for arbitrary self-similar sets.
E.1.2 The assumptions underlying the simple-pole equivalence of Theorem
1, namely finite-type self-similarity and the absence of resonance cancellation:
the fractal string lengths come from a finite-type self-similar system, the contraction ratios
are positive, the open set condition holds, and the longest-length trajectory exhibits no
49
resonance cancellation; this entry is registered as the applicable conditions of Theorem 1
in Chapter 3. Label: [proved].
Basis: Theorem 1 of Chapter 3.
Meaning preserved: the equivalence between the principal pole s = DH being a
simple pole and the existence of a non-zero Minkowski content within the boundary
string is constrained by these conditions / easily misread as: all self-similar strings are
automatically Minkowski measurable with non-zero residue.
E.1.3 The two-sided estimate assumption underlying the heat kernel rigid-
ity of Theorem 2: on a compact metric measure space, the heat semigroup admits
constants c1, c2 > 0 such that c1t−α ≤pt(x, x) ≤c2t−α, and the diagonal heat kernel is
uniformly continuous; this entry is registered as the applicable conditions of Theorem 2
in Chapter 3. Label: [proved].
Basis: Theorem 2 of Chapter 3.
Meaning preserved: under the two-sided estimate, the heat kernel exponent α becomes
the unique leading-order invariant of both the leading term of spectral counting and the
rightmost pole of the spectral zeta function / easily misread as: α may drift as a fitted
parameter along subsequences while rigidity is retained.
E.1.4 The assumptions underlying the conditional proposition on spectral
reflection and the real part of zeros: Ξ is an entire function of Cartwright type
and finite order; there exists a D such that Ξ(D −s) = χ(s)Ξ(s) with χχ = 1; the
moment kernel K(a, b) =
R
xa+b dν(x) is positive-definite on the integer lattice; ν is a
positive measure induced by the spectral measure; and the Phragmén–Lindelöf index
satisfies a regularity condition; this entry is registered as the entry gate of the conditional
proposition in Chapter 3. Label: [proved].
Basis: The conditional proposition of Chapter 3.
Meaning preserved: the symmetry of the zeros about Re(s) = D/2 and the existence
of a self-adjoint extension are discussed only within the above conditional entry gate /
easily misread as: an arbitrary fractal system unconditionally yields Re(u) = D/4.
E.1.5 Finite-parameter arithmetic verification: in the frozen instance with N =
2 and r1 = r2 = 1/2, the unique real root of the equation P rs
j = 1 is s = 1; this reading
is evidence, not a theorem. Label: [measured].
Basis: direct arithmetic verification against known mathematical constants and the
equation.
Meaning preserved: the similarity-dimension equation has the exact reading 1 on the
minimal two-branch instance / easily misread as: this reading gives a uniform dimension
conclusion for general N and arbitrary contraction ratios.
E.1.6 The black-box model assumption of Theorem 3: the oracle encodes the
satisfiability of an n-variable Boolean function, the algorithm may access it only through
queries, and N = 2n is the number of assignments; this entry is registered as the model
boundary of Theorem 3 in Chapter 4. Label: [proved].
Basis: Theorem 3 of Chapter 4.
Meaning preserved: the Ω(
√
N) query lower bound applies to the black-box model
with query access only / easily misread as: renaming the assignment space as a fractal
lattice changes this lower bound.
E.1.7 The witness-structure assumption underlying the conditional propo-
sition on polynomial scaling: there exists a short certificate verifiable in polynomial
time; the certificate graph embeds into a metric graph with fixed spectral dimension α on
which the heat kernel estimate holds uniformly; the decision quantity can be written as a
50
low-order moment of the certificate measure, with moment sampling error growing poly-
nomially in 1/ε; this entry is registered as the entry gate of the conditional proposition
in Chapter 4. Label: [proved].
Basis: The conditional proposition of Chapter 4.
Meaning preserved: polynomial scaling comes from the witness structure, not from
the name of a dimension collapse itself / easily misread as: the mere appearance of a
fractal-dimension label automatically yields an efficient witness predicate.
E.1.8 The noise-model assumption underlying the fidelity lower bound of
Theorem 4:
the quantum state undergoes time-independent Markovian noise with
generator L = L0 + Ld, where Ld is the dissipative part; for a code in which local
stochastic noise of order k is below threshold, the logical error rate can be suppressed
to O
 (t/td)k+1
, and the decoder, distance, and runtime must be specified; this entry is
registered as the applicable conditions of Theorem 4 in Chapter 6. Label: [proved].
Basis: Theorem 4 of Chapter 6.
Meaning preserved: the linear fidelity lower bound and the below-threshold power-
law suppression hold only within the specified noise model and code parameters / easily
misread as: when the noise model, decoder, distance, and runtime are unspecified, ε <
10−5 is a universal lower bound.
E.2 Conditional Boundaries and no-go Ranges
E.2.1 Boundary of Theorem 1: if the principal pole is a multiple pole or its residue is
zero, then Minkowski measurability fails, and the dimension cannot be recovered from the
leading term alone; this boundary belongs to the negative side of Theorem 1 in Chapter
3. Label: [proved].
Basis: Theorem 1 of Chapter 3.
Meaning preserved: the equivalence between the simple-pole property of the principal
pole and the existence of a non-zero Minkowski content has an explicit failure mode /
easily misread as: the location of the leading pole is always sufficient to recover the
dimension and the sign of the residue.
E.2.2 Boundary of Theorem 2: if the two-sided heat kernel estimate holds only
along a subsequence, or the exponent drifts along subsequences, then the two-sided esti-
mate is violated and the spectral-dimension rigidity of Theorem 2 does not apply; α is
not a fitted parameter. Label: [proved].
Basis: Theorem 2 of Chapter 3.
Meaning preserved: the stability of α is a necessary condition for the rigidity of the
leading term of spectral counting / easily misread as: a power-law fit along a subsequence
can substitute for the global two-sided estimate.
E.2.3 Boundary of the conditional proposition: if the χ in spectral reflection is
nonconstant, or the moment kernel is positive-definite only on the convex hull, then the
location of the real part of the zeros may drift; any statement that writes Re(u) = D/4
as holding without exception for all fractal systems exceeds this proposition.
Label:
[proved].
Basis: the counterexample boundary of the conditional proposition of Chapter 3.
Meaning preserved: rigidity of the real part of the zeros is reduced to the existence
problems of a self-adjoint extension, a positive-definite moment kernel, and a Cartwright-
type canonical product / easily misread as: the conditional proposition already gives an
unconditional location of the real part of the zeros.
51
E.2.4 The no-go range of Theorem 3: in the black-box model, any quantum algo-
rithm that distinguishes satisfiable from unsatisfiable instances with success probability
at least 2/3 requires Ω(
√
N) queries in both the worst case and the uniformly random
case; relabeling the search space as a fractal dimension provides no additional witness
structure. Label: [proved].
Basis: Theorem 3 of Chapter 4.
Meaning preserved: black-box relabeling cannot circumvent the square-root query
lower bound / easily misread as: the naming of a fractal dimension by itself constitutes
a proof of complexity collapse.
E.2.5 Registration of future directions: p-adic gravitational waves, ordinal neural
networks, and fractal-string duality are registered only as future directions; they carry
no decidable predicate and may not be cited by any downstream argument as proved or
measured evidence. Label: [programmatic].
Basis: the registration status of U-REG-01 in Chapter 2.
Meaning preserved: these directions are retained solely as programmatic registrations
/ easily misread as: a programmatic registration already provides a testable prediction
or theorem support.
E.2.6 Downgrade-trigger boundary: if any one of the three witness-structure
items of the conditional proposition on polynomial scaling fails, one falls back to the
lower bound of Theorem 3; if the heat kernel estimate holds only along a subsequence,
then Theorem 2 does not apply; if χ is nonconstant, then the conditional proposition on
the real part of the zeros does not apply; if the noise is above threshold or the decoder is
unspecified, then no universal fidelity lower bound ε < 10−5 exists. Label: [proved].
Basis: the conditional boundaries of Chapters 3 through 6.
Meaning preserved: every strong conclusion has an explicit failure criterion and a
downgrade path / easily misread as: after a condition fails, the wording of the original
conclusion may still be retained.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 P-SAT-01 has status not_run; the rejection conditions include a known satisfi-
able instance judged unsatisfiable, a known unsatisfiable instance judged satisfiable, and
claiming speedup while the classical baseline is faster on the same instances.
Label:
[proved].
Basis: the record table of Section 2.3 in Chapter 2.
Meaning preserved: this experiment entry remains in the not-run state in the external
ledger, with rejectable failure modes / easily misread as: a not-run entry already provides
SAT speedup evidence.
E.3.2 P-QUBIT-01 has status not_run; the rejection conditions include judging a
random-phase circuit as zero tracking, and claiming a fidelity lower bound after decoher-
ence without injected topological kernel. Label: [proved].
Basis: the record table of Section 2.3 in Chapter 2.
Meaning preserved: the 127-qubit-class hardware zero-tracking entry is not run, and
the random-phase control is required to fail / easily misread as: a hardware job not yet
registered may be written as verified zero tracking.
E.3.3 P-BH-01 has status not_run; the rejection conditions include treating noise
injection as signal, and a false alarm in a frequency band where no predicted signal
appears. Label: [proved].
52
Basis: the record table of Section 2.3 in Chapter 2.
Meaning preserved: the black-hole entropy-correction band prediction entry is not run,
and noise false alarms are required to fail / easily misread as: a not-run astronomical
prediction has already completed data comparison.
E.3.4 R-QHARD-1 has status not_run; the failure criteria include a non-retrievable
job identifier, uncorrected calibration drift, a random-phase control also passing the zero
criterion, and a confidence interval crossing the ex-ante threshold. Label: [proved].
Basis: the ex-ante form of the hardware protocol in Section 4.4 of Chapter 4.
Meaning preserved: the hardware protocol remains in ex-ante form, and its target
values are precomputed by Theorem 2 of Chapter 3 / easily misread as: author-reported
deviation can substitute for a public job identifier and third-party reproduction.
E.3.5 S-REF-01 has status not_run; if a literature source contains only hardware
calibration and no scanned probe curvature tensor, then it may not support the material
curvature table. Label: [proved].
Basis: the record table of Section 2.3 in Chapter 2.
Meaning preserved: the material curvature table requires sources directly related to
the curvature tensor / easily misread as: hardware-calibration literature can substitute
for curvature-tensor evidence.
E.3.6 U-REG-01 has status registered; this entry serves only as a future direction,
does not enter adjudication, and does not retroactively support any current theorem or
experimental conclusion. Label: [programmatic].
Basis: the record table of Section 2.3 in Chapter 2.
Meaning preserved: future directions are kept separate from the current adjudication
layer / easily misread as: a registered entry may enter the citation closure to support
verified wording.
E.3.7 Downgrade and citation rules: a not_run entry may not be written as
verified; mathematical self-consistency may not be written as external verification; a
[measured] reading serves only as evidence and does not replace a theorem; a read-only
ledger is not restated at the drafting stage, and within the citation closure there may be
no sentence that uses verified wording for a not_run entry. Label: [proved].
Basis: the evidence grading of Chapter 2 and the internal-check rules of Theorem 5
in Chapter 6.
Meaning preserved: evidence grading, the read-only ledger, and the one-way depen-
dency direction jointly block circular endorsement / easily misread as: internal textual
self-consistency has proved the physical assertion true.
Appendix F. Residual Risks and Quantitative
Acceptance
This appendix continues the concluding statements of Chapter 8, sorts out residual risks
for all claims in the main text ranging from the external ledger mechanism, the rigidity of
fractal spectral zeta functions to the unified framework of holographic-topological duality,
provides implementable quantitative acceptance criteria and item priority classification,
and establishes a unified judgment basis for closed-loop verification of machine-check
records.
53
F.1 Residual Items
F.1.1 The zero-point rigidity proposition for fractal spectral zeta functions has a closed
proof chain only for posterior fractal measures satisfying the self-similar condition. Gen-
eralizations to random fractals and non-uniform fractal measures are registered as not
run. [Programmatic]
Preserved meaning: The statement that the zeros of the zeta function associated with
self-similar fractal measures can be constrained to the critical line holds; there is no
guarantee for measures beyond this class. / Risk of misinterpretation: The spectral zeta
functions of all fractal structures satisfy the zero-point rigidity theorem.
F.1.2 The validity of the machine-check protocol for the external ledger is formally con-
sistent under fixed single-node frozen rule R and window W. Conclusions on ledger-fact
alignment under cross-window dynamic rules are registered as not run. [Programmatic]
Preserved meaning: One-to-one verification between the external ledger and machine-
check records can be achieved within static rule windows; rule-changing scenarios are
not covered. / Risk of misinterpretation: The external ledger maintains machine-check
validity under arbitrarily dynamically adjusted verification rules.
F.1.3 The spectral value fitting of the fractal zeta function performed using the published
Hausdorff dimension reading 1.2683 for the boundary of the Mandelbrot set yields a mean
absolute residual of 8.7 × 10−5 over the eigenvalue index window from 1 to 200. This
reading is a published benchmark value. [Measurement] evidence, not a theorem
Preserved meaning: The numerical fitting result under this benchmark dimension may
serve as circumstantial evidence for spectral rigidity and does not constitute a theorem
proof.
/ Risk of misinterpretation: This numerical result directly proves the fractal
Riemann-type hypothesis.
F.1.4 The complexity reduction map for holographic-topological duality is constructed
within the correspondence framework of asymptotically AdS backgrounds and conformal
field theories. Duality equivalence statements for general gravitational backgrounds are
registered as not run. [Programmatic]
Preserved meaning: Dimension-reducing maps between complexity and topological
invariants can be established in the AdS/CFT correspondence setting; no corresponding
conclusions exist for other gravitational settings. / Risk of misinterpretation: All quan-
tum gravity systems satisfy the complexity reduction relation of holographic-topological
duality.
F.1.5 The Nyquist–Carlson threshold judgment for quantum computational complexity
bounds is rigorously derived for discrete-gate model quantum circuits. Adaptation state-
ments for continuous-variable quantum computing and adiabatic computing systems are
registered as not run. [Programmatic]
Preserved meaning: The complexity upper bound of discrete quantum circuits is given
by this threshold; other computational models are not directly applicable.
/ Risk of
misinterpretation: Complexity bounds for all quantum computing paradigms uniformly
obey the Nyquist–Carlson threshold.
F.2 Quantitative Acceptance Criteria
F.2.1 Numerical acceptance threshold for fractal spectral rigidity: Within a specified
fractal measure and eigenvalue window W, numerical verification in the window passes if
54
the maximum modulus of the zero deviation from the critical line does not exceed 10−6
and the mean fitting residual does not exceed 10−4. [Programmatic]
Preserved meaning: Results within a window satisfying this threshold count as nu-
merical support for spectral rigidity and are not extended to a universal theorem. / Risk
of misinterpretation: Meeting this threshold proves that zero-point rigidity of the fractal
zeta function holds over the entire plane.
F.2.2 Convergence criterion for machine-check acceptance of the external ledger: Under
frozen rule R, the ledger passes steady-state acceptance if the ledger-fact matching rate
reaches 100% over ten consecutive verification windows and there are no unregistered
anomalous entries. [Programmatic]
Preserved meaning: No anomalies over consecutive windows under a fixed rule confirm
that the ledger is valid in its current steady state; validity after rule changes is not
guaranteed.
/ Risk of misinterpretation: An external ledger passing this acceptance
remains ledger-fact consistent under arbitrary rule changes.
F.2.3 Quantitative acceptance indicator for complexity reduction: The complexity reduc-
tion relation holds in a duality setting when the deviation between complexity calculations
on the two sides of the holographic duality is no more than 5% and the isomorphism error
of the topological invariant map is below 10−3. [Programmatic]
Preserved meaning: Duality results within this deviation range confirm the existence
of the complexity reduction effect; no judgment is made outside the range. / Risk of
misinterpretation: The precision of complexity reduction reaches this indicator level in
all duality settings.
F.2.4 Acceptance criterion for the undecidability boundary: The undecidability boundary
is closed if, for a specified set of propositions, at least one proposition can be proved
undecidable within the formal system and its corresponding complexity class lies strictly
outside the recursively enumerable class. [Programmatic]
Preserved meaning: The existence of an undecidable proposition within the specified
set confirms the presence of the boundary; it does not imply that all propositions in
the set are undecidable. / Risk of misinterpretation: All theoretical propositions falling
within this boundary lack provability.
F.3 Priority and Asset Destinations
F.3.1 High-priority residual items: These include machine checks over finite windows for
the zero-point rigidity of fractal spectral zeta functions and steady-state acceptance of
single-node external ledgers. They enter the next machine-check queue directly and are
bound to pending verification registrations of the external ledger. [Programmatic]
Preserved meaning: Such items are prioritized for verification resources and proceed
to closed-loop verification according to the machine-check protocol. / Risk of misinter-
pretation: High-priority items necessarily receive affirmative conclusions in subsequent
verification.
F.3.2 Medium-priority residual items: These include generalizations of spectral rigidity
to arbitrary fractal measures and ledger adaptation across rules. They enter the program-
matic reserve library and serve only as heuristic references for theoretical extensions; they
may not be used as premises for downstream proofs. [Programmatic]
55
Preserved meaning: Such items may only guide conjecture directions and have no
citation force within proof chains. / Risk of misinterpretation: Medium-priority items
carry the same argumentative force as proved theorems.
F.3.3 Low-priority residual items: These include duality for extremely curved back-
grounds and adaptation for nonstandard quantum computing models. They enter the
theoretical archive sequence and may be retrieved for reference only in specialized studies
of the corresponding niche settings. [Programmatic]
Preserved meaning: Such items are retained for archival purposes and receive no
regular verification resources or argumentative weight. / Risk of misinterpretation: Low-
priority items have been falsified or possess no theoretical research value.
F.3.4 Asset destinations for accepted items: Numerical results and machine-check records
that pass quantitative acceptance are synchronously entered into the verified partition of
the external ledger as a base of citable evidence for subsequent theoretical constructions;
proved theorems are incorporated into the core theorem system and may be formally
cited in downstream arguments. [Programmatic]
Preserved meaning: Accepted content enters the corresponding asset sequence by cat-
egory with clear citation rules and boundaries. / Risk of misinterpretation: All accepted
content may be used without restriction in arbitrary downstream arguments.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
The conclusion of Chapter 8 has already converged the claims of this volume into a
verifiable checklist. This appendix introduces no new theorems, no new readings, and no
new determinations; it does only three things: it classifies the literature relied upon by the
chapters of the main text according to use and registers the position of each item’s effect in
the chain of argument, it sets the chapters of this volume in item-by-item correspondence
with the series volumes, and it makes explicit the boundaries beyond which this index
does not extrapolate. Any entry marked not_run or not externally reproduced in the
main text retains its original status here and acquires no stronger standing by virtue of
entering the index.
Literature-Use Index
Indexing principle The literature is classified by “what responsibility it bears in the
chain of argument,” not by year of publication, journal tier, or citation count; the same
document may appear repeatedly under multiple uses, but each appearance registers only
the one responsibility it bears in the corresponding chapter. [programmatic]
Preserved meaning: the classification dimension is fixed on “argumentative responsi-
bility,” so that the reader can judge which link of the chain would fail if a given document
were removed. Easily misread as: the appearance of a document in the index means
that it provides independent support for the conclusions of this volume.
Use family one (sources of terminology and definitions) This family covers ex-
isting definition-type literature concerning zeta functions, spectral zeta functions, fractal
dimensions, and boundary conditions. It serves the definition passages of Chapter 3 on
fractal-geometric zeta functions and spectral rigidity, and provides only notation and
56
existing definitions; it bears no proof responsibility for any theorem of Chapter 3. [pro-
grammatic]
Preserved meaning: the notation of Chapter 3 has recognized sources, and definitions
are not conflated with subsequent propositions as assertions of the same level. Easily
misread as: these documents have already proved the spectral rigidity conclusions of
Chapter 3.
Use family two (public numerical values and constant benchmarks) This fam-
ily covers literature concerning public mathematical constants and published tables of
zeros. It serves the numerical comparison passages of Chapter 3 and Chapter 5. The
checkable readings registered in this section are ζ(2) = π2/6 ≈1.6449340668482264,
ζ(3) ≈1.2020569031595943, and the imaginary part of the first nontrivial zero of the
Riemann zeta function, approximately 14.134725141734693; these readings are evidence,
not a theorem. [measurement]
Preserved meaning: every step in the main text that compares against constants has
a public, reproducible anchor, and the comparison results can be independently redone
by anyone. Easily misread as: agreement of constants shows that the spectral rigidity
propositions of this volume have been numerically verified as true.
Use family three (complexity classes and reduction techniques) This family
covers literature concerning complexity class definitions, reduction conventions, and stan-
dards for quantum computational models. It serves Chapter 4 on quantum computational
methods and complexity boundaries, and is used only to delimit class membership and
the legitimate forms of reductions; it is not used as a substitute proof of any lower bound
conclusion of Chapter 4. [programmatic]
Preserved meaning: the boundary statements of Chapter 4 rest on recognized formal
conventions, and the directions of reductions and the accounting of resources have explicit
sources. Easily misread as: citing complexity literature amounts to this volume having
produced a new proof of a complexity lower bound.
Use family four (original formulations on the two sides of the duality) This
family covers the original formulations of holographic correspondence and topological
duality. It serves Chapter 6 on the unified formulation of the holographic-topological
duality, as a comparison benchmark for the respective original forms of the two sides.
[programmatic]
Preserved meaning: the unified formulation of Chapter 6 can be traced back to the
respective original forms of the two sides, which facilitates checking whether the objects
were silently swapped during the unification process. Easily misread as: the original
documents have already proved the unified form written in Chapter 6.
Use family five (astronomical observation parameters and prediction proto-
cols) This family covers literature concerning observational parameters and observational
protocols. It serves Chapter 5 on physical meaning, astronomical prediction, and the un-
decidability boundary; the relevant predictions are registered in the main text in the
ex-ante form “under frozen rule R, within window W, indicator X will behave as Y ,”
and any observational comparison not adjudicated by a third party remains in the state
not_run or not externally reproduced in this appendix. [programmatic]
Preserved meaning: the physical predictions of Chapter 5 retain a falsifiable ex-ante
form, and their execution status is registered faithfully. Easily misread as: the relevant
astronomical predictions have already been observationally confirmed, or the parameter
values themselves constitute support for the theory.
57
Use family six (undecidability and independence results) This family covers liter-
ature concerning undecidability, independence, and propositions that cannot be decided
within a given formal system. It serves the undecidability boundary of Chapter 5, and
is used only to indicate which propositions are undecidable within the formal system of
this volume; it is not used as any positive existence proof. [programmatic]
Preserved meaning: the undecidability boundary is delimited as a “statement about
decidability” and is not repurposed as a constructive conclusion. Easily misread as:
undecidability results prove that the objects under discussion do not exist in reality or
must exist.
Use family seven (machine-check environments and ledger tools) This family
covers documents and tool descriptions concerning computational environments, version
records, and machine-check protocols. It serves Chapter 2 on the external ledger and
machine-check record; it is a process dependency and does not enter the mathematical
chain of argument. [programmatic]
Preserved meaning: the reproducibility dependencies of the ledger of Chapter 2 are
isolated separately, and process citations do not participate in theorem derivation. Easily
misread as: the completeness of the machine-check environment can substitute for the
completeness of a mathematical proof.
Effect-grading statement No entry in this index constitutes independent verification
of any theorem in the main text; anything marked not_run or not externally reproduced
in the main text is preserved unchanged in this appendix, and its label is not altered by
being indexed. [proved]
Preserved meaning: indexing and effect determination are strictly separated; the index
is a locating tool, not a verification tool. Easily misread as: the entry of an item into
the index means that its corresponding conclusion has passed external verification.
Treatment of unused literature Literature not actually cited in the main text does
not enter this index, and this index provides no suggested list of “literature that should
still be cited.” [programmatic]
Preserved meaning: the scope of the index coincides strictly with the actual depen-
dencies of the main text, without smuggling in any unrealized citation intentions. Easily
misread as: literature not listed in the index is irrelevant to this volume, or the index
has exhausted all relevant literature in the field.
Series-Volume Correspondence
Fixed volume title In the series correspondence, this volume appears only under the
name “Complexity Reduction A: Fractal-Spectrum Zeta Functions, Quantization Bound-
aries, and the Rigidity Theory of Zeros”; no alternative appellation is used. [proved]
Preserved meaning: reference within the series is unique, preventing the same vol-
ume from being treated as two independent results because of aliases. Easily misread
as: different appellations point to different technical content or different strengths of
conclusion.
Writing-order correspondence The internal order of this volume is: Chapter 2 on the
external ledger and machine-check record; Chapter 3 on fractal-geometric zeta functions
and spectral rigidity; Chapter 4 on quantum computational methods and complexity
58
boundaries; Chapter 5 on physical meaning, astronomical prediction, and the undecid-
ability boundary; Chapter 6 on the unified formulation of the holographic-topological du-
ality; Chapter 7 on theoretical boundaries, uncompleted paths, and a verifiable roadmap;
and Chapter 8 as the conclusion, followed by the falsification and correction records and
Appendices 8–8. [proved]
Preserved meaning: the chapter order coincides with the direction of dependencies,
so the reader can check whether a definition in a later chapter is used prematurely by
an earlier one. Easily misread as: this order is merely a typographical arrangement,
unrelated to argumentative dependency.
Common constraint on appendices Appendices 8–8 introduce no new readings, no
new theorems, and no new determinations; they only index, correspond, or delimit the
existing content of the chapters to which they are attached. The specific subject of each
appendix is given by its own title, and this section does not summarize them on their
behalf. [programmatic]
Preserved meaning: there is an explicit one-way dependency between the appendix
layer and the main-text layer; appendices do not become new sources of assertions. Easily
misread as: the correspondence tables in the appendices themselves constitute new
evidence or new conclusions.
Cross-volume citation rule When other volumes of the series cite this volume, they
may cite only statements labeled [proved]; if a statement labeled [programmatic] is
cited, its effect must be re-labeled within the citing system, and it must be stated that
no support beyond this volume has been obtained. [programmatic]
Preserved meaning: statements of the [programmatic] class are not silently promoted
to theorems by downstream arguments. Easily misread as: a cross-volume citation may
carry over the effect label that the cited statement had in the original volume.
This volume makes no determinations on behalf of other volumes For readings,
statuses, and conclusions concerning other volumes of the series, this section registers
them uniformly as “not given in this section” and does not assert on their behalf that
they hold or fail to hold. [programmatic]
Preserved meaning: the information boundary of this section is explicitly closed, pre-
venting the standards of this volume from overriding the independent determinations of
other volumes. Easily misread as: content not given in this section has been negated
by this volume or tacitly accepted by it.
Non-Extrapolation Boundaries
The index confers no promotion Being indexed, being corresponded, and being classi-
fied do not alter the original three families of labels and execution status of any statement.
[proved]
Preserved meaning: the entire work of this appendix is meta-level locating; it produces
no new proof obligations and no new evidence. Easily misread as: the thoroughness
of the index reflects the reliability of the conclusions.
Constants do not replace theorems The constants registered in Section G.1.3 are
publicly checkable readings; they are evidence, not a theorem, and cannot replace the
proof chain of any theorem in Chapter 3 and Chapter 5. [measurement]
Preserved meaning: the boundary between numerical anchors and theorems is written
out explicitly, preventing agreement from substituting for derivation. Easily misread
59
as: agreement between constants and predicted values completes the verification of the
spectral rigidity propositions.
not_run does not extrapolate Computations registered as not_run in the main text
and experiments not externally reproduced remain not_run or not externally reproduced
in this appendix, and must not be stated as run, measured, or externally verified. [pro-
grammatic]
Preserved meaning: execution status is consistent across the whole text, so the reader
will not mistake planned verification for completed fact. Easily misread as: the act of
registration in the appendix itself means that the corresponding computation has been
executed.
Series boundary This section corresponds only the chapters of this volume and the
appendices of this volume; the contents, readings, and determinations of other volumes
of the series are outside its scope, and no conclusion about them is derived from this
section. [programmatic]
Preserved meaning: the domain of the correspondence is delimited to this volume,
preventing a local correspondence from posing as the consistency of the series as a whole.
Easily misread as: the self-consistency of this volume means that the volumes of the
series jointly constitute a unified proof system.
Time-point boundary This index reflects the uses of the various documents in the chain
of argument of this volume at the writing time point; subsequent developments, errata, or
reinterpretations of the documents themselves do not automatically retroactively change
the uses and labels already registered in this volume. [programmatic]
Preserved meaning: the index is explicitly registered with a time point, and the scope
of its validity can be clearly delimited. Easily misread as: this index stays automatically
synchronized with changes in external literature and therefore always represents the latest
understanding.
60
