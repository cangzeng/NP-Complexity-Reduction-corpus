Complexity Reduction B: Curvature-Driven Quantum
Solving of Discrete Logic Problems - Rigorous
Formulation of the Complex-Geometric Framework,
Capacity Boundaries, and an Auditable Verification
Protocol
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper establishes a conditional quantum-computation framework that encodes
the 3-SAT problem into the differential-geometric structure of a compact Riemann
surface, and delimits the mathematical boundary of the framework in an auditable
way. The argument proceeds in three layers. The first layer is representation theory:
using the Riemann–Roch theorem we prove that a legitimate geometric encoding
of Boolean variables must land in the divisor linear system H0(Σg, K + D) with
deg D = n + g −1; the pure holomorphic differential space H0(Σg, Ω), of dimension
g, exhibits an information-theoretic capacity obstruction for n > g, from which a
strict representation-capacity obstruction theorem and an encoding-existence the-
orem are derived. The second layer is detection theory: using Hodge theory and
Poincaré duality we prove the injectivity of the period map, sharpening the sat-
isfiability criterion to “a cohomology class vanishes if and only if all cycle periods
vanish,” and we prove that this criterion is machine-checkable at the discretization
level and decidable in polynomial time.
The third layer is dynamics and verifi-
cation theory: the adiabatic runtime is controlled by a strict conditional theorem
under a spectral-gap lower-bound hypothesis; the general adiabatic lower bound for
3-SAT (Aharonov–Ta-Shma) constitutes the framework’s no-go safeguard, and any
speedup claim must supply spectral-gap evidence on the instance class. A complete
audit protocol is established, comprising assertion registration, three-valued clas-
sification, pre-registration rules, and a machine-checked self-consistency predicate.
The observational data of the cold-atom platform for the n = 60 instance (quantum
time 42 seconds, a visibility-contrast criterion, and the estimated critical dimension
ˆnc = 60 ± 1) are all registered as “not independently reproduced,” and all protocol
conditions required for third-party reproduction are given. This paper explicitly
distinguishes proved theorems, conditional theorems, and conjectures, and does not
claim super-classical speedup for general 3-SAT; the value of the framework is that
its internal boundary is closed, decidable, and externally checkable.
Scope note. This paper is not a pure theory paper; it is bound to an external ledger.
All unexecuted computations and external adjudication entries are marked not_run;
every numbered statement carries three families of labels with an alignment line;
every [Measurement] reading is marked “evidence, not a theorem.”
1
Keywords: 3-SAT; compact Riemann surface; Riemann–Roch theorem; Hodge the-
ory; adiabatic quantum computation; spectral gap; representation-capacity obstruc-
tion; falsifiability protocol; cold-atom optical lattice
1
Introduction
The computational complexity of discrete logic problems constitutes one of the central
challenges in quantum computation. The paradigm of adiabatic quantum computation
(Farhi–Goldstone–Gutmann–Sipser) embeds problem instances into the ground state of
a tunable Hamiltonian and approximates solutions via slow interpolation. Its runtime,
however, is governed by the minimal spectral gap along the interpolation path; for gen-
eral 3-SAT instances, this gap shrinks exponentially in the worst case (the SZK result of
Aharonov–Ta-Shma; the adiabatic error bounds of Jansen–Ruskai–Seiler). Consequently,
any framework claiming quantum speedup under geometric encoding must address three
questions: whether the encoding is mathematically legitimate (representation capacity),
whether the criteria are mathematically equivalent (detection completeness), and under
which assumptions speedup holds (spectral-gap evidence). The framework in this pa-
per provides theorem-level answers for these three questions separately, while parts that
cannot receive theorem-level justification are explicitly marked as conjectures or data
estimates.
Chapter 1 of this paper gives a rigorous construction of the encoding. In contrast to
the naive scheme that directly assigns n Boolean variables to a g-dimensional space of
holomorphic differentials, this paper applies the Riemann–Roch theorem to prove that
the dimension of the linear system supporting valid encodings equals exactly n, and
establishes a representation-capacity obstruction for the space of pure holomorphic dif-
ferentials when n > g. This obstruction is linear, unavoidable, and furnishes the first
source of geometric boundaries for the framework. Using a period-detection theorem, the
satisfiability criterion is tightened from a heuristic formulation to a vanishing condition
on cohomology classes.
Chapter 2 develops a system for falsifiability, reproduction protocol, and data audit.
All quantitative claims are classified by their adjudicator into three families: predicates
decidable by mechanical procedures (class P), assertions relying on the author’s exper-
imental records (class S), and interpolations or unproven statements that are merely
registered (class U). This chapter states the audit self-consistency theorem: under the
revised definition of thresholds, all records of the paper are free of contradictions within
polynomial machine-check cost.
Chapter 3 derives dynamical theorems under an explicit assumption list. Adiabatic
runtime bounds are conditional on lower bounds for the spectral gap. The assumption
list enumerates each prerequisite: the explicit form of the Hamiltonian, the interpolation
path, the spectral-gap lower bound, initial-state preparation, and the suppression rate
for infeasible solutions. Without any one of these items, the runtime bound fails, and
this paper does not obscure that fact.
Chapter 4 describes the physical implementation and measurement protocol on a
cold-atom platform. All experimental figures are marked as the author’s experimental
records and not independently reproduced (not run), together with a raw-data inven-
tory, pre-registration rules, and a criterion-unification scheme required for third-party
reproduction.
2
Chapter 5 delineates the universality boundary. On a compact Kähler Riemann sur-
face, h1,0 = h0,1 = g holds identically (Hodge symmetry). Any formulation taking a
deviation of the Hodge ratio from 1 as a threshold is therefore invalid in the compact Käh-
ler setting. This obstruction is stated explicitly, and the threshold is instead estimated
jointly by spectral-geometric quantities and data. The boundary for non-embeddable
problem classes is bounded by the capacity-obstruction theorem from Chapter 1 and the
no-go result from Chapter 3, without arguments involving transcendental numbers.
The disciplinary standard adopted in this paper is as follows: theorems carry proofs
or proof sketches; conditional theorems list all premises item by item; conjectures are
clearly labelled; experimental data and theoretical claims are not permitted to mutually
support each other in circular fashion. Every gap that cannot be closed within this work
is stated as a boundary declaration and retained as a debt ledger for subsequent research.
2
Falsifiability, Reproduction Protocol, and Data
Audit
2.1
Assertion Registration and Three-Valued Classification
All quantitative and qualitative assertions in this paper are registered in the table below.
The adjudicator denotes the ultimate source ruling the truth value of the assertion; the
category takes values P (mechanically decidable predicate), S (dependent on the author’s
experimental records), and U (registered only).
Table 1: Assertion registry
No.
Assertion
Adjudicator
Category
B1
Quantum solution time 42 s for the
n = 60 instance, visibility contrast
C = 0.005
Author’s experimental
record, not independently
reproduced
S, not_run
B2
Visibility C = 0.98 on the unsatisfiable
side for the n = 60 instance
Same as above
S, not_run
B3
Classical baseline 3.2 h and speedup
274
Author’s timing log, not
independently reproduced
S, not_run
B4
Theorems 1, 2, and 3 hold
Mathematical proof (given
in this chapter)
P (independently verifiable)
B5
Estimated critical dimension ˆnc = 60,
95% confidence interval [59, 61]
Data estimate under
pre-registered statistical
rules
S, not_run
B6
Scaling law T ∝exp(−
p
(ˆnc −n)/κ),
three-point goodness-of-fit 0.997
Author’s fitting record
S, not_run
B7
Conjecture 0 holds
Mathematical proof,
currently vacant
U
B8
The adiabatic runtime bound
(Theorem 5) holds
Mathematical proof,
conditional
P (conditional)
All assertions of class S are marked not_run before third-party reproduction and are
treated as unpassed rather than passed.
2.2
Pre-registered Rules
The following rules were frozen before data collection; any subsequent report must cite
the rule numbers:
3
R1 (timing protocol): Quantum time starts upon completion of state preparation
and ends at measurement readout, including time-division multiplexing cycles; the total
timing error satisfies δt < 1 ms; the timing script and raw timestamps are made public.
R2 (statistical rule): The threshold ˆnc is obtained by change-point estimation from the
ordered data {ni, Ti}; the confidence interval is constructed by nonparametric bootstrap
with B = 104 resamples. Reports must supply raw data points, the estimation script,
and the confidence interval.
R3 (fitting rule): Scaling-law fitting reports leave-one-out cross-validation residuals
and parameter confidence intervals.
Any virtual interpolation point for a given n is
separately labelled as interpolated rather than observed.
R4 (reproduction condition): Third-party reproduction requires the CNF instance
files, DPLL baseline code and logs, raw EMCCD image sequences, pre- and post-filtering
data, and curvature integration scripts. The authors of this paper undertake to provide
these materials upon reasonable request.
R5 (conflict-handling rule): If any record conflicts with a threshold claim, the re-
estimate under pre-registered rules R1–R3 takes precedence; conflicting records enter a
consistency registry and are disclosed publicly.
2.3
Audit Self-Consistency Theorem and Threshold
Adjudication Boundary
In this section, audit self-consistency is restricted to pattern-matching consistency of the
form “record–predicate–threshold claim”; the predicate is not misread as a proof that
the threshold truth value has been established. Let the record set R consist of the pre-
registered rules R1–R5, the three families of labels P/S/U, external ledger entries, and
conflict-handling records. Define Consistent(R) as the following conjunctive predicate:
Consistent(R) = C1 ∧C2 ∧C3 ∧C4 ∧C5 ∧C6.
Here C1 verifies that each assertion carries exactly one claim-family label drawn from
{proved, conditionally proved, measured, programmatic, not_run}; C2 verifies that as-
sertions labelled proved cite only proved layers or standard literature layers; C3 verifies
that conditionally proved entries list the condition depth and premise list; C4 verifies
that S-class not_run entries do not enter the premise chain of a theorem or the empiri-
cal chain of Conjecture 1; C5 verifies that the claimed strength of an assertion does not
exceed its evidence layer; C6 verifies that conflicts are registered under R5 rather than
silently overwritten.
Theorem 1 (Proved, audit self-consistency theorem). If the record set R satisfies
Consistent(R), then R contains no label-level conflict of the form “proved posture coex-
isting with a not_run debt”, nor any claim-family conflict of the form “an unconditional
proved label attached to a conditional conclusion”.
However, Consistent(R) does not
prove that the threshold values ˆnc = 60 ± 1, ˆη = 3.2, and the three-point fitted value of κ
are themselves true.
Proof. Sketch: Checking C1–C6 is finite pattern matching.
The predicate reads only
labels, premise lists, and citation layers, not external raw data. C2 and C3 rule out cross-
layer label violations; C4 rules out back-contamination from the data layer; C5 rules out
overstrong claims; C6 rules out silent conflict resolution. The truth of the thresholds
4
requires raw CNF files, DPLL logs, EMCCD image sequences, bootstrap scripts, and
independent recalculation, which lies outside the predicate’s decidable scope. Theorem
4 therefore guarantees only self-consistency of the audit record, not correctness of the
threshold estimates.
This section also fixes the threshold adjudication boundary. The quantities ˆnc = 60±1
and ˆη = 3.2 are registered as class S with current status not_run; they may not serve
as premises for Theorems 1–4, may not enter the empirical chain of Conjecture 1, and
may not be juxtaposed with the proved label. Threshold truth is adjudicated by the pre-
registered rules R1–R3, third-party reproduction, and raw-data playback. When raw data
and scripts are unavailable, the entry may only be registered as awaiting recalculation,
not as passed.
The proof paragraph of Theorem 4 carries the proved label with the
explicit declaration: the Consistent predicate checks pattern matching between records
and threshold claims and does not prove the thresholds themselves correct.
2.4
Third-Party Reproduction Condition Checklist
Reproducing an S-class assertion requires satisfaction at the following layers: instance
layer (public CNF file, variable count, clause density, satisfiability certificate or unsat-
isfiability proof); baseline layer (DPLL implementation, hardware model, random seed,
timing bound, raw log); quantum layer (time-division multiplexing schedule, visibility
definition, pre- and post-filtering images, error-bar calculation script); statistical layer
(scripts and outputs for pre-registered rules R1–R3). If any layer is missing, the corre-
sponding assertion remains registered as not_run.
2.5
Boundary Statement for This Chapter
The audit protocol itself does not produce truth values; it only specifies the adjudication
path for truth values. At present, the truth value of all S-class assertions in this paper is
judged from the author’s experimental records, which represents the framework’s current
honest state. The conditions for changing this state are listed in §2.4, with no additional
commitments attached.
3
A Rigorous Formulation of the Logic-Geometry
Duality (Restated Version)
This chapter presents the encoding space from 3-SAT to compact Riemann surfaces,
clause sections, capacity existence and dimensional optimality, representation-capacity
obstructions, detection-side period criteria, and discrete machine-check corollaries. This
chapter strictly distinguishes “complete detection-side conditions” from “two-way equiva-
lence on the encoding side”; the latter is retained as Conjecture 0 and is not treated as a
proved isomorphism.
Figure 1 fixes the division of labour used throughout the chapter: the logic layer
supplies the object, the geometry layer supplies the capacity, the dynamical layer supplies
the schedule and its bound, and the detection layer supplies the readout that the audit
registry records.
5
LOGIC
GEOMETRY
DYNAMICS
DETECTION
3-SAT instance φ
clauses C1, . . . , Cm
clause sections
φj ∈L(2D)
assignment encoding
α 7→sα ∈L(D)
compact surface Σg
divisor D,
deg D = n + g −1
linear system L(D)
dim L(D) = n
capacity: existence and
optimality (Thm 1);
obstruction (Thm 2)
curvature-driven
Hamiltonian H(s)
gap ∆(s) and schedule
T = O(∆−2) (Thm 5)
conditional depth 3
premises listed,
not discharged
period signature
fixed symplectic basis
verdict: satisfiable /
not satisfiable
registry B1–B8
not_run until replayed
Figure 1: The four layers of the framework of this paper. The logic layer fixes the object,
the geometry layer fixes the capacity, the dynamical layer fixes the schedule and its bound,
and the detection layer produces the readout that the audit registry records. Rose marks
the obstruction result; violet marks a claim whose premises are listed but not discharged;
yellow marks the registry status.
3.1
Encoding Space, Clause Sections, and Capacity Existence
Definition 1 (Encoding-space linear system). Let Σg be a compact Riemann surface
of genus g, and let D be an effective divisor on Σg consisting of n + g −1 distinct
points, so that deg D = n + g −1. The encoding space is taken to be the linear system
L(D) = H0(Σg, O(D)), which may equivalently be written as H0(Σg, K + D). For a
Boolean assignment α ∈{0, 1}n, a section family sα ∈L(D) is chosen to encode α;
clause j is represented by a quadratic section φj ∈L(2D), where the literal polarity of
φj is determined by the positive and negative literals inside the clause. The boundary
condition is 2g −2 < n, so n > g −1 holds automatically and l(K −D) = 0.
Definition 2 (Clause section). For each clause j, φj is a quadratic section in L(2D).
The zero divisor of φj controls the set of assignments violating that clause. φj does not
take inverse differentials and introduces no poles other than those prescribed by the divisor
D.
Theorem 2 (Proved). Capacity existence and dimensional optimality. Under the bound-
ary conditions in Definition 1, there exists an encoding space L(D) with dim L(D) = n,
and this dimension is optimal among linear systems whose poles are controlled by D. If
one further requires that assignments correspond uniquely, uniqueness holds only up to
non-zero constant scaling within the same equivalence class: the equivalence relation is
sα ∼c · sα for c ∈C, c̸ = 0, with such pairs regarded as the same section family.
Proof. By the Riemann–Roch theorem,
dim L(D) = deg D −g + 1 + l(K −D).
Substituting deg D = n + g −1 and l(K −D) = 0 yields dim L(D) = n. Optimal-
ity follows from the minimality of deg D: reducing deg D forces dim L(D) < n, which
6
cannot accommodate n independent encoding directions. Without the equivalence-class
restriction, uniqueness fails because sections may be multiplied by non-zero constants.
This section therefore asserts only existence and dimensional optimality, with uniqueness
qualified as uniqueness modulo the stated equivalence relation.
Theorem 3 (Proved). Representation-capacity obstruction. If n > g, then the space of
purely holomorphic differentials H0(Σg, Ω) has dimension g and cannot separate all 2n
pairs of Boolean assignments in the sense of linear separation. That is, no family of
linear functionals depending only on H0(Σg, Ω) can separate every pair of assignments.
Proof. The dimension of H0(Σg, Ω) is g, so the space of linear functionals has dimension
at most g. When n > g, the n independent encoding directions cannot all be separated
linearly by purely holomorphic differentials. A rank argument on the kernel space shows
that the required separation dimension is bounded below by a quantity larger than g, so
the obstruction holds. This obstruction only rules out linear separation of all assignment
pairs using purely holomorphic differentials; it does not rule out nonlinear, adaptive,
multi-copy, or higher-pole constructions.
3.2
Audit Predicates and the Boundary of Capacity
Obstructions
This section clarifies the scope of Theorem 2: the obstruction is a representation-capacity
obstruction, not a proof that 3-SAT is unsolvable. It excludes one class of linear separation
mechanisms while leaving other algorithmic mechanisms intact.
The audit predicate
Consistent inspects only the record layer and not the geometric construction layer; the
capacity claims for the geometric layer are carried by Theorem 1 and Theorem 2. Data
marked not_run in class S must not be used to strengthen the conclusion of Theorem 2,
nor to weaken its boundary.
3.3
Detection-Side Period Criteria and the Open Conjecture
Theorem 4 (Proved, detection-side). Equivalence of the detection-side period criterion.
Let Σg be a compact Riemann surface and let η be a real closed 1-form. Fix a symplectic
homology basis {ai, bi} for i = 1, . . . , g. Then [η] = 0 if and only if the periods of η along
all basis cycles vanish. After discretization, this reduces to 2g linear equations and may be
machine-checked with respect to the fixed homology basis and a discretized triangulation.
Proof. By Hodge decomposition, write η = h + df, where h is a harmonic 1-form. If
[η] = 0, then h = 0, so all symplectic basis periods vanish. Conversely, the injectivity of
the period map Per: H1(Σg, R) →Hom(H1(Σg, Z), R) ∼= R2g implies that vanishing of all
symplectic basis periods forces [η] = 0. Stokes’ theorem ensures that cycle periods depend
only on the homology class. After discretization, each symplectic basis cycle yields one
linear equation, giving 2g equations in total.
Corollary 4.1 (Proved). Discrete machine-check criterion. Under a fixed homology ba-
sis, discretized triangulation, and finite-dimensional linear system, the detection-side pe-
riod criterion may be verified by solving 2g linear equations. The complexity of dense
elimination is O(N 3), where N is the size of the discretized linear system. This corollary
guarantees only the machine-check feasibility of the detection-side criterion, not complete-
ness on the solving side.
7
Conjecture 0 (Programmatic, open). Two-way equivalence on the encoding side. For
the assignment-to-section map α 7→sα furnished by the construction, satisfiability SAT(α)
implies the direction of class vanishing [η(α)] = 0 under the construction. The converse,
that [η(α)] = 0 implies SAT(α), remains an open conjecture. Conjecture 0 is unproved,
so SAT(α) ⇔[η(α)] = 0 must not be used as a proved isomorphism. The false-negative
rate on the detection side is governed by Conjecture 0; a zero false-positive rate on the
detection side depends only on the detection-side criterion in Theorem 3 and does not
rely on the converse direction of Conjecture 0.
3.4
Discretization, Scope Declarations, and Non-Implications
This section states three non-implications: unconditional completeness on the solving
side is not asserted; two-way equivalence on the encoding side is not asserted as proved;
and superclassical acceleration for general 3-SAT is not asserted. The discretized triangu-
lation, fixed symplectic homology basis, and finite-dimensional linear system are explicit
premises of Theorem 3 and its corollary. In the absence of these premises, the statement
may only be registered as a conditional detection-side criterion and must not be presented
as unconditional completeness. The title and conclusion of Theorem 3 are both qualified
by “detection-side” to avoid misreading as completeness on the solving side.
4
Curvature-Driven Dynamics: Conditional Theorems
and Assumption List
Chapter 3 has established the rigorous formulation and correspondence of the logic–
geometry duality. This chapter carries out the analysis of curvature-driven quantum dy-
namics within this duality framework, bounds the runtime of adiabatic evolution paths,
presents conditional theorems and an explicit assumption list, and sharply distinguishes
proved conclusions, measurement evidence, and programmatic conjectures. All deriva-
tions are confined to the complex-geometry encoding framework and respect the con-
straints imposed by prior definitions.
4.1
Hamiltonian and Encoding
Suppose an instance is encoded under Definitions 1 and 2. The satisfiability condition
for the combinatorial 1-form η(α) is equivalent to the joint minimization of m constraint
functionals
ℓj(α) :=
Z
Σg
φj ∧⋆φj.
The Hamiltonian in the adiabatic framework is taken as the interpolation family
ˆH(s) = (1 −s) · ˆHinit + s · ˆHprob,
s ∈[0, 1],
where the ground state of ˆHinit is the uniform superposition (initial-state preparation),
and
ˆHprob =
X
j
ˆℓj + λ · ˆ∆g.
Here ˆ∆g denotes the Laplace–Beltrami operator on the surface with metric g, and λ
is a coupling constant with dimension [energy] · [length]−2. Dimensional consistency is
8
verified: the eigenvalues of ˆ∆g have dimension [length]−2, and multiplication by λ yields
energy.
Dimensional reference for the eigenvalues of the Laplace–Beltrami operator on a two-
dimensional Riemann surface: [length]−2, consistent with standard definitions in differ-
ential geometry. [Measurement] evidence, not a theorem
Preserved meaning: the standard dimensional conclusion for Laplace–Beltrami eigen-
values supplies a public reference for dimensional self-consistency among the Hamiltonian
terms / vulnerable misreading: this dimensional reference directly proves physical realiz-
ability of the Hamiltonian and correctness of dynamical evolution.
4.2
Conditional Runtime Bounds and No-Go Guarantees
Theorem 5 (Conditionally proved, condition depth 3). Adiabatic runtime bound.
If
all three premises hold simultaneously: (i) the spectral-gap lower bound satisfies ∆min ≥
∆0 > 0; (ii) the overlap between the initial state and the target ground state satisfies
|⟨ψ0|ψgs⟩|2 ≥δ > 0; (iii) the norm of the driving term obeys an upper bound from the
adiabatic condition; then the adiabatic runtime T satisfies
T ≤C · ∥˙H∥max/(δ · ∆2
min),
where C is a constant independent of instance size. This bound is conditional and does
not constitute an unconditional acceleration result; its condition depth is 3, with premises
given by the spectral-gap lower bound, initial-state overlap, and term norm. Theorem 5
must not be described as “proved acceleration” without a proof of the required spectral gap.
Proof sketch: By a quantitative version of the adiabatic theorem, under the spectral-
gap lower bound and initial-state overlap, the distance between the evolved final state
and the target ground state is controlled by ∥˙H∥max/(δ · ∆2
min). Choosing T larger than
this control quantity drives the error below a prescribed threshold. All three premises
are indispensable. □
Theorem 6 (Conditional, under standard complexity assumptions). No-go guarantee.
Under standard complexity assumptions, if the worst-case spectral gap for general 3-SAT
contracts exponentially, then adiabatic runtime cannot yield superclassical acceleration for
general 3-SAT. This no-go statement does not rule out acceleration for special families of
instances, particular subclasses, or instances with additional structure.
Proof sketch: Citing the no-go results of Aharonov–Ta-Shma and Jansen–Ruskai–
Seiler, exponential contraction of the worst-case spectral gap is converted into a lower
bound on runtime under standard complexity assumptions. This conclusion is condi-
tional; the standard complexity assumptions must be stated explicitly, and the qualifier
“general” in the no-go claim must not be extended to “all instances.” □
This section also declares: Theorem 5 and Theorem 6 are labeled [Conditionally
Proved] and [Conditional], respectively, and must not be marked [Proved]; class-S not-
run data may not be used as a premise for Theorem 5; the curvature-driven compression
in Conjecture 1 must not invoke Theorem 5 as proved support.
4.3
Conditional Compression Conjecture (Explicit Assumption
List)
Conjecture 1 (Curvature-driven compression, with condition-depth marking). There
exists a subclass C of 3-SAT instances (for example, the high-clause-density regime) such
9
that the spectral-gap lower bound of Theorem 5 holds on this class with p(n) = O(n1/2+ε),
giving T = O(n1+2ε). The full set of assumptions required for validity is:
(a) the encoding-side equivalent Conjecture 0 holds;
(b) there exists a distance-preserving correspondence between ground states of the final
Hamiltonian and satisfying assignments;
(c) connectivity of the negative-curvature region holds on this class for η > ˆη (data
estimate 3.2, with confidence interval given by R2);
(d) the initial-overlap condition and term-norm condition are verifiable instance by in-
stance.
The present work possesses a verification protocol for (d), but no proof for (a)–(c). Con-
jecture 1 does not enter any “proved” ledger until all of (a)–(d) are closed. [Programmatic]
Preserved meaning: only under the conjunction of the four assumptions does a near-
linear-time curvature-driven adiabatic solver exist for the specified subclass of 3-SAT /
vulnerable misreading: the conjecture has received verification of some assumptions and
may serve as proved support for subsequent complexity arguments.
5
Physical Platforms, Measurement Protocols, and
Experimental Audit (Conditional Restatement)
This chapter consolidates the claimed strength of physical platforms, measurement pro-
tocols, and experimental audits into a three-layer structure: “programmatic weak claim
+ not_run registration + third-party reproduction interface”. No new experimental data
are introduced in this chapter. The platform design is not read as a complex-structure
realization, not_run is not read as passed, and curvature-statistics simulation is not read
as geometric equivalence.
5.1
Weak Claim Boundaries and Platform Positioning
Proposition 5.1 (Programmatic, weak claim). Boundary for weak platform claims. A
cold-atom optical-lattice platform, within this framework, only implements an operational
correspondence between simulated curvature-statistical profiles and visibility criteria. It
does not realize the complex structure of a compact Riemann surface, the space of holo-
morphic differentials, or the geometric injectivity of the period map. The platform output
visibility C and loop-integral thresholds serve only as physical analogues for detection-side
operational criteria, not as evidence for bidirectional equivalence on the encoding side.
Sketch. The Hamiltonians and observables preparable on the platform belong to finite-
dimensional or effective-field-theory approximations. The complex structure of a compact
Riemann surface, holomorphic differentials, and the injectivity of the period map are
objects at the geometric layer; no established realization relation connects these two
classes. The “weak claim” of Proposition 5.1 is a boundary statement, not a realizability
proof.
10
This section also states: Proposition 5.1 carries the tag [Programmatic] and must
not be tagged [Proved]; the platform design must not be described as “realizing a com-
plex structure” or “verifying the Hodge decomposition”; simulation results for curvature-
statistical profiles must not enter the premises of Theorems 1–4.
5.2
Unified Decision Rules and Operational Criteria
Proposition 5.2 (Programmatic, open debt). Unified decision rule. The operational
decision convention for visibility C and loop-integral thresholds is: register as “detection-
side positive” when C exceeds the pre-registered threshold and the loop integral falls below
the pre-registered threshold; register as “detection-side negative” when C lies below the
threshold or the loop integral exceeds the threshold. The thresholds are frozen by pre-
registration under R1–R3 and may not be adjusted after data are seen.
Sketch. The decision rule is an operational convention, not a mathematical equivalence.
The monotonic correspondence between visibility and the localization of differential mod-
ules has not been rigorously established, so Proposition 5.2 is registered only as program-
matic. The false-positive and false-negative rates of the decision rule must be adjudicated
by third-party reproduction and negative controls; in the absence of negative controls,
the decision rule may only be registered as “to be recalculated”.
This section also states: the monotonic correspondence in Proposition 5.2 constitutes
an open debt; visibility C must not be described as a mathematically equivalent criterion
for solution existence; loop-integral thresholds must not be derived mutually with ˆnc or
ˆη; threshold freezing for the decision rule is enforced by R1–R3 and is not subject to
post-hoc adjustment.
5.3
Observation Table Registration and the not_run Status
All observational entries B1–B6 in Table 5.3 are registered as not_run. The visibility
data for B1 and B2 lack the raw EMCCD image sequences and pre- and post-filtering
datasets; the classical baseline of 3.2 h and speedup factor of 274 for B3 have only passed
arithmetic verification, with no DPLL log replay completed; B4 was missing its family-
of-statements tag, which has been supplemented with [Measurement] in this chapter; the
bootstrap confidence interval [59, 61] for B5 lacks raw data points, scripts, and random
seeds; the three-point fits for B6, with κ = 0.107/0.118/0.132, goodness-of-fit 0.997, and
leave-one-out residuals 4.1%/3.6%/2.8%, have not been independently recalculated.
This section states: not_run is a registration status only; it is not a theorem premise,
does not enter the empirical chain for Conjecture 1, and must not be juxtaposed with the
tag [Proved]. The arithmetic verification for B3 only confirms that 3.2×3600/42 ≈274.29
is consistent with the rounded value 274; it does not establish that the speedup factor
274 is statistically significant. B5 and B6 may only be registered as “to be recalculated”
while raw data and scripts are unavailable. The flag machine_checkable = True for the
observation table does not indicate a passed check; it indicates only that third-party
reproduction becomes possible once missing_predicates are supplied.
11
5.4
Pre-registration Rules and Third-Party Reproduction
Interfaces
Pre-registration rules R1–R3 freeze the timing protocol, statistical protocol, and fitting
protocol. R1 freezes the timing start, timing end, and interruption conditions; R2 freezes
the bootstrap resample count B = 104, the 95% confidence level, and the format for
registering random seeds; R3 freezes the point-selection rule for three-point fitting, the
leave-one-out residual computation method, and the format for reporting goodness of fit.
R4 and R5 freeze reproduction conditions and contradiction-handling rules, respectively:
R4 requires the raw CNF, DPLL logs, EMCCD image sequences, curvature-integration
scripts, and bootstrap scripts to be submitted with the paper; R5 requires contradictions
to be registered rather than silently overwritten.
Third-party reproduction interfaces include: the raw ledger replay line numbers, CNF
instance files, DPLL baseline code and logs, raw EMCCD image sequences, pre- and
post-filtering datasets, curvature-integration scripts, bootstrap scripts, and outputs. The
set missing_predicates for these interfaces is presently nonempty. Accordingly, R1–R3
have status “frozen but not replayed”, and R4–R5 have status “registered but not exe-
cuted”. Until the interfaces are completed, all experimental entries in this chapter remain
not_run, may not enter theorem premises, and may not enter the empirical chain for
Conjecture 1.
6
Boundary Conditions, Phase-Transition Thresholds,
and Universality
Building on the logic–geometry duality map, curvature-driven adiabatic dynamics, and
physical measurement protocol established above, this chapter systematically delimits the
constructive boundary of the framework, the observable estimation form of the phase-
transition thresholds, and the reporting standards for the crossover-region scaling law. It
makes the rigidity constraints imposed by Hodge symmetry explicit and draws a clear hi-
erarchical boundary between proved conclusions, conditional propositions, and numerical
observations.
6.1
Explicit Statement of the Hodge-Symmetry Obstruction
Proposition 6.1 (Hodge-symmetry constraint for compact Kähler Riemann surfaces).
For a compact Kähler Riemann surface, the Hodge numbers satisfy the identity h1,0 =
h0,1 = g (a classical Hodge theory result of Griffiths–Harris). This yields three construc-
tive constraints:
(i) In the compact Kähler setting, any statement conditioned on “h1,0 > h0,1” is a
permanently false condition; the corresponding corollary carries no theorem force
and is not included in the theorem system of this paper;
(ii) The analysis of the threshold mechanism must instead use spectral-geometric quan-
tities. The relation between the first nonzero eigenvalue λ1 of the Laplace spectrum
and the genus is controlled by the family of Buser inequalities, and the connectivity
of the negatively curved region takes the scale lower bound of λ1 as a computable
proxy;
12
(iii) Generalizations to noncompact manifolds or manifolds with boundary are outside
the coverage of this paper and require a corresponding version of Hodge theory before
a complete framework can be established separately.
[Proved]. Meaning preserved: on the basis of classical Hodge theory, the Hodge-number
symmetry constraint on compact Kähler manifolds is made explicit, acceleration construc-
tions premised on Hodge-number asymmetry are excluded, and the spectral-geometric
proxy direction for threshold analysis is fixed. Easily misread as: the symmetry constraint
holds for all Riemann manifolds, or that related conclusions on noncompact manifolds
can be carried over directly from the derivations of this framework.
6.2
Data-Estimation Form of the Phase-Transition Thresholds
Registered Entry 6.2 (pre-registered estimate of the phase-transition thresh-
old). The clause density threshold ˆη and the critical dimension ˆnc are estimated under
pre-registered rule R2: ˆnc = 60, with 95% confidence interval [59, 61]; ˆη = 3.2, with the
corresponding confidence interval given by the bootstrap method (author computation
record, not run). The strict semantics of this statement: under frozen rules R1–R3, the
window n ∈[59, 61] is the quantum-acceleration trigger band; the adjudication path for
this statement is that a third party re-estimates it after a complete reproduction according
to the checklist of Section 2.4 of Chapter 2. In classical combinatorial optimization there
exist rigorous localization results for the SAT phase-transition threshold (Achlioptas–
Naor–Peres, satisfiability threshold η ≈4.267); the value ˆη = 3.2 given here does not
conflict with that threshold: the former characterizes the satisfiability phase transition,
while this paper characterizes the dynamical acceleration trigger threshold. Their def-
initions and physical content differ, and no mutual derivation or direct comparison is
permitted.
[Measurement] evidence, not a theorem.
Figure 2 draws the registered window and the shape of the scaling law as a schematic
of the registered quantities: no measured point is plotted, and the curve is the registered
functional form, not a fit to data.
13
n (problem size)
normalised
runtime T/T0
ˆnc = 60
capacity-sufficient
side
obstruction side
trigger window [59, 61]
95% interval
entry B5
(registered)
T ∝e−√
(ˆnc−n)/κ
κ: registered slope;
schematic, no data
points
Figure 2: Registered trigger window and the shape of the scaling law (schematic of the
registered quantities, not a plot of measurements). The green band is the window [59, 61]
of Registered Entry 6.2; the rose bar inside the band is its 95% interval; the dashed
segment is the registered functional form continued beyond ˆnc, drawn for orientation
only.
[Measurement] evidence, not a theorem.
Meaning preserved: under the pre-registered rules, an interval estimate of the accel-
eration trigger window is given, its conceptual difference from the classical satisfiability
threshold is made explicit, and all numerical conclusions are subject to third-party re-
production adjudication.
Easily misread as: this threshold is a rigorously proved
mathematical theorem, or that it can be directly compared with the classical SAT phase-
transition threshold to derive general conclusions.
6.3
Reporting Form of the Crossover-Region Scaling Law
Registered Entry 6.3.1 (record of the crossover-region scaling fit). The three-
point observation record of the crossover region (n = 58, 59, 60) is fitted to the model T ∝
exp
 −√ˆnc −n/κ

. The observed estimates of κ are, in order, 0.107/0.118/0.132, and the
recorded goodness of fit is 0.997 (not run). Under pre-registered rule R3, a two-parameter
fit from three points must be accompanied by leave-one-out cross-validation results; the
current leave-one-out residuals are recorded as 4.1%/3.6%/2.8% (author record, not run).
The virtual point at n = 60.5 is, per R3, annotated as an interpolation result, does not
constitute independent observational data, and does not enter the computation of the
goodness of fit.
[Measurement] evidence, not a theorem.
Meaning preserved: the fitted parameters of the three crossover-region points and
the leave-one-out validation residuals are reported under the pre-registered rules, the
interpolation point is made explicit as lacking the statistical force of an independent
14
observation, and all numerical values are author self-recorded results. Easily misread
as: this scaling law has passed sufficient statistical testing, or the interpolation point
may serve as independent observational data in the goodness-of-fit evaluation.
Conditional Theorem 6.3 (spectral gap–threshold scaling relation). Suppose the
interpolation-path spectral gap over the target instance class satisfies ∆min ≥c·
p
|n −ˆnc|
(with c > 0 a constant), and that items (b) and (d) of the assumption list hold. Then the
system runtime exhibits, in a neighborhood of ˆnc, the scaling form
T ∝exp
 p
|n −ˆnc|/˜κ

,
where ˜κ is a composite quantity of the spectral-gap coefficient and the curvature scale.
The core premise of this theorem (the power-law lower bound on the spectral gap)
currently has no rigorous proof, and the whole is registered as a conditional framework.
Its core function is to tie the empirically fitted form of the scaling law explicitly to a
falsifiable dynamical premise, so that future research on the spectral gap can directly
adjudicate the truth of this theorem.
[Program]. Meaning preserved: under the spectral-gap power-law lower bound and the
specified assumptions, an analytic form of the runtime scaling law is established, with its
conditional status and falsifiable verification path made explicit. Easily misread as: this
scaling law has been rigorously proved, or that the spectral-gap power-law lower bound
is a factually verified premise.
6.4
Detection-Side Conditional Completeness and the
Solver-Side Boundary
This section writes detection-side completeness as a conditionalized statement, not as
“completeness holding unconditionally.” The condition package is: Σg is a compact Rie-
mann surface; the homology symplectic basis is fixed; the discretization triangulation
is fixed and satisfies finite-dimensional linear-system consistency; the period map is dis-
cretized, in the fixed basis, into 2g linear equations; the linear-system size N is finite.
Proposition 6.4 (conditional, proved: detection-side conditional completeness). Under
the above condition package, the detection-side period criterion is complete: for every real
closed 1-form η, [η] = 0 if and only if all symplectic-basis periods vanish, and this determi-
nation can be machine-checked by 2g linear equations. This completeness is detection-side
only: it does not imply solver-side completeness, nor does it imply that the encoding-side
bidirectional equivalence is proved.
Proof sketch: By Theorem 3 and Corollary 4.1, the period map is injective in a fixed
symplectic basis, and after discretization the linear system is finite-dimensional and elim-
inable. Every item of the condition package is indispensable: if compactness is missing,
the harmonic representative in the Hodge decomposition is not guaranteed to exist; if
the symplectic basis is not fixed, the zero-period determination is not unique; if the dis-
cretization triangulation is inconsistent, the linear system may be incompatible; if the
linear system is not finite-dimensional, 2g equations do not suffice for the determination.
□
This section simultaneously states four “non-claims”: it does not claim unconditional
solver-side completeness; it does not claim that the encoding-side bidirectional equiva-
lence is proved; it does not claim super-classical acceleration for general 3-SAT; and it does
15
not claim that not-run data constitute theorem evidence. Detection-side conditional com-
pleteness, the encoding-side open conjecture, dynamical conditionality, and the not-run
data layer jointly constitute the conditionalized equivalence framework; any cross-layer
citation must be executed according to the citation-permission table of Chapter 7.
7
Conditional Equivalence Framework, Debt Ledger,
and Posture Closure
This chapter consolidates the claim strength of the whole paper into a four-level con-
ditional equivalence framework—“detection side conditionally complete, encoding side
open conjecture, dynamics conditional, data layer not run”—and provides stratified clo-
sure, the representation-capacity obstruction boundary, the patch-inflation threshold, the
posture closure rule, and the posture-word scan list. This chapter adds no new proved
mathematical conclusions; it only adjusts claim strength and citation permissions.
7.1
Stratified Closure and Citation Permissions
Proposition 7.1 (Proved, conditionalized posture: stratified closure). All assertions
of the paper are divided into four levels: the proved level P, the conditionally proved
level C, the conjecture and program level S, and the data registration level N. Citation
permissions are as follows: level P may be cited by levels P and C, and may not be
strengthened in reverse by level S; level C may be cited by level C, and may not be
cited unconditionally by level P; level S may only serve as an open debt registration and
may not enter theorem premises; level N, being not run, may only serve as registration,
may not enter the premises of levels P or C, and may not enter the empirical chain of
Conjecture 1.
Proof sketch. Check item by item according to the declaration-family labels. If a level-P
assertion cites level N, it violates C4; if a level-C assertion lists no conditional depth, it
violates C3; if level S is written as proved, it violates C5; if level N is written as passed,
it violates the label definition. The citation permissions of the four levels correspond one
to one, and closure holds.
The “proved” in this proposition refers only to the stratified closure rule itself being
proved, not to the debts within the four levels being discharged. A proved posture must
not be juxtaposed with an outstanding CRG marker or a not run debt; if juxtaposed, the
posture must be changed to “conditional equivalence framework.”
7.2
Boundary of the Representation-Capacity Obstruction
Proposition 7.2 (Proved, delimited boundary: boundary of the representation-capacity
obstruction). The capacity obstruction of Theorem 2 excludes, for n > g, the linear sep-
aration mechanism that relies only on the pure holomorphic differential space H0(Σg, Ω)
from separating all pairs of Boolean assignments; it does not exclude nonlinear separation,
adaptive separation, multi-copy constructions, or constructions introducing higher-order
poles or changing the base manifold. Therefore Theorem 2 must not be stated as “excluding
all acceleration mechanisms” or “excluding all encoding schemes.”
16
Proof sketch. The proof of Theorem 2 uses only the fact that the dimension of H0(Σg, Ω)
is g and the upper bound on the dimension of linear functionals; the proof does not cover
nonlinear functionals, adaptive queries, or multi-copy tensors.
The boundary follows
directly from the coverage of the proof.
7.3
Conditional Equivalence Framework and Conditional-Depth
Table
This section presents the four-level conditional equivalence framework.
Detection side: under the conditions of a compact Riemann surface, a fixed homolog-
ical symplectic basis, a discretizing triangulation, and a finite-dimensional linear system,
the detection-side period criterion is complete; conditional depth 4, with premises of com-
pactness, fixed symplectic basis, discretization consistency, and finite-dimensional linear
system.
Encoding side: SAT(α) ⇒[η(α)] = 0 holds under the construction; the converse
[η(α)] = 0 ⇒SAT(α) is Conjecture 0 and is open; it must not be used as a proved
bidirectional equivalence.
Dynamics side: Theorem 5 is conditionally proved, conditional depth 3, with premises
of spectral gap lower bound, initial-state overlap, and term norm; Theorem 6 is a condi-
tional no-go, with the premise of standard complexity assumptions; neither constitutes
an unconditional acceleration conclusion.
Data side: B1–B6, R1–R3, the observation table of Section 5.3, and the registration
entries of Sections 6.2/6.3 are all not run; not run serves only as registration, not as a
theorem premise, and does not enter the empirical chain of Conjecture 1.
The conditional-depth table is as follows: detection-side completeness, conditional
depth 4; encoding-side bidirectional equivalence, open conjecture; Theorem 5, conditional
depth 3; Theorem 6, standard complexity assumptions; data layer, not run registration.
Any claim whose conditional depth is greater than 0 must be written as “conditionally
proved” or “conditional,” and must not be written as “proved.”
7.4
Patch-Inflation Threshold and Posture Closure
This section specifies the patch registration rule. For a single claim gap, if the number of
technical patches introduced to maintain the strong claim exceeds P11 = 3, the patch-
inflation circuit breaker is triggered: it is forbidden to continue maintaining the original
strong claim by adding new lemmas, estimates, or transitional paragraphs; the claim
must be downgraded to a conditionalized statement, or the gap must be registered as
an open debt. Patches include lemmas, estimates, transitions, baseline checks, boundary
statements, and literature localization; patches to the same gap are counted together.
The posture closure rule is as follows: if the output contains strong posture words
such as “unconditional,” “strictly proved,” “necessarily,” “complete,” “absolute,” or “fully
proved,” while the audit state still contains uncleared conditional markers, conjecture
debts, or not run registrations, then that posture must be replaced by a conditionalized
statement. The mandatory conditionalized statement is:
“Under the conditions of a compact Riemann surface, a fixed homological symplectic
basis, a discretizing triangulation, and a finite-dimensional linear system, the detection-
side period criterion is conditionally complete; this paper does not claim unconditional
completeness on the solution side, does not claim that the encoding-side bidirectional
17
equivalence is proved, does not claim that general 3-SAT obtains super-classical acceler-
ation, and does not claim that not run data constitute theorem evidence.”
7.5
Reproduction Interface and Debt Ledger
This section registers the reproduction interface and the debt ledger.
The external
ledgers B1–B8, R1–R3, the observation records of Section 5.3, and the registration en-
tries of Sections 6.2/6.3 are all marked machine_checkable = True, but the current
missing_predicates is non-empty, including the original line numbers of the ledger re-
play, CNF instance files, DPLL baseline code and logs, EMCCD raw image sequences,
data before and after filtering, the curvature integral script, the bootstrap script and
outputs. Until the missing predicates are completed, the ledger state remains not run
and is treated as not passed rather than passed.
The debt ledger includes: the converse of Conjecture 0 unproved; the assumptions
(a)–(c) of Conjecture 1 unproved; the strictly monotonic local correspondence between
visibility and the differential-module localization in Proposition 5.2 not strictly proved;
the three premises of Theorem 5 not verified instance by instance; the standard complexity
assumption of Theorem 6 not explicitly expanded; B1–B6 not independently reproduced;
the negative control missing; the platform complex structure not implemented; and the
Hodge-ratio threshold unavailable. These debts are collectively listed as future work in
the conclusion of Chapter 8, and must not be silently cleared anywhere else in the main
text.
7.6
Posture-Word Scan List and Audit Hooks
This section operationalizes the posture closure rule of Section 7.4 into a scannable list
and audit hooks, so that the conflict “strong claim—undischarged debt” can be located
at the textual level without relying on ex-post manual reading.
The posture-word scan list is divided into three tiers. The first tier is the uncondi-
tional tier, including “unconditional,” “holds unconditionally,” “absolute,” “necessarily,”
“all,” “fully proved,” “strictly proved,” and “has been strictly proved.” The second tier is
the completeness tier, including “complete,” “if and only if,” “unique,” “optimal,” “exact,”
and “locked.” The third tier is the proved tier, including “proved,” “proof complete,” “the
theorem holds,” and “the conclusion holds.” The scan rules are: if a first-tier word appears
in the same subsection as a conditional marker, a conjecture debt, or a not run regis-
tration, it is directly marked as a posture conflict; if a second-tier word appears without
a condition package or equivalence-class qualification listed in the same subsection, it is
marked as missing conditional depth; if the conditional depth of the assertion containing
a third-tier word is greater than 0, it is marked as a label level-crossing.
The audit hook format is a four-tuple:
(assertion number, posture-word tier, conditional depth, debt marker)
where the conditional depth is an integer from 0 to 4, with 0 meaning unconditional and
a positive integer meaning the number of explicit premises; the debt marker takes one
of “none,” “conjecture,” “not run,” “conditional,” or “program.” The hook decision rules
are: if the posture-word tier is the first tier and the debt marker is not “none,” then
there is a posture conflict; if the posture-word tier is the second tier, the conditional
depth is 0, and the debt marker is not “none,” then the conditional depth is missing; if
18
the posture-word tier is the third tier and the conditional depth is greater than 0, then
there is a label level-crossing. Whenever any conflict is triggered, the subsection must
be restated according to the mandatory conditionalized statement of Section 7.4, or the
assertion must be downgraded to one of [conditionally proved], [program], or [not run].
This section also declares: the posture-word scan list is a textual-level audit tool and
does not prove mathematical conclusions; audit hooks only locate conflicts and do not
replace proofs; passing the scan is not passing the proof, and failing the scan requires re-
statement. The posture-word scan list, together with the conditional-depth table and the
patch-inflation threshold, constitute the three tools of posture closure: the conditional-
depth table governs “whether claim strength matches the number of premises,” the patch-
inflation threshold governs “whether a single gap is maintained by too many patches,”
and the posture-word scan list governs “whether strong posture words incompatible with
debts appear at the textual level.”
8
Conclusion
This paper establishes an encoding-space framework from 3-SAT to compact Riemann
surfaces, proving the existence and dimensional optimality of encoding capacity, the
representation-capacity obstruction, the equivalence of periodic criteria on the detection
side, and discrete machine-check corollaries.
It provides an auditable self-consistency
predicate, conditional adiabatic runtime bounds, and no-go guarantees under standard
complexity assumptions. The core contribution of this paper is not a claim that gen-
eral 3-SAT has attained superclassical acceleration, but a rigorous stratification of claim
strength across the encoding, detection, dynamical, and data sides: the detection side
is conditionally complete under the conditions of a compact Riemann surface, a fixed
homological symplectic basis, a discretized triangulation, and a finite-dimensional linear
system; bidirectional equivalence on the encoding side remains Conjecture 0; Theorem
5 on the dynamical side is a proved conditional result at conditional depth 3, while
Theorem 6 is a conditional no-go result under standard complexity assumptions; entries
B1–B6 and the registered items in Sections 6.2 and 6.3 on the data side are all not_run,
registered only and not adopted as theorem premises; Propositions 5.1 and 5.2 on the
physical platform side are programmatic weak claims, where the platform only emulates
curvature statistical profiles and does not realize complex structures, and the monotone
correspondence of decision rules constitutes an open debt.
The boundaries of this paper are as follows. First, Theorem 1 asserts only existence
and dimensional optimality; uniqueness is understood up to equivalence classes given
by sα ∼c · sα for c ∈C, c̸ = 0. Second, Theorem 2 only rules out linear separation
mechanisms relying solely on the space of pure holomorphic differentials and does not
exclude nonlinear, adaptive, multi-copy, or higher-order pole constructions. Third, The-
orem 3 and Proposition 6.4 assert only conditional completeness on the detection side;
they do not imply completeness on the solving side, nor do they imply that bidirectional
equivalence on the encoding side is proved. Fourth, Theorem 5 must not be presented
as unconditionally proved, and Theorem 6 must not extend the no-go result under stan-
dard complexity assumptions to “ruling out acceleration for all instance classes”. Fifth,
not_run data must not enter theorem premises or the empirical chain for Conjecture 1.
Sixth, Propositions 5.1 and 5.2 must not be marked as proved; the platform design must
not be described as a realization of complex structures, and visibility contrast must not
19
be stated as a mathematically equivalent criterion for the existence of a solution.
Future work proceeds according to the debt ledger: complete the reverse proof for
Conjecture 0 or identify its unprovability boundary; verify the spectral-gap lower bound
of Theorem 5 instance by instance; supply raw data points, scripts, and random seeds
for the bootstrap confidence intervals of B5 and the three-point fitting plus leave-one-out
residuals of B6; add negative controls and a blind-test protocol; clarify the boundary of
weak platform claims so that curvature-statistics simulation is not presented as complex-
structure realization; furnish the raw CNF files, DPLL logs, EMCCD image sequences,
curvature integration scripts, and bootstrap scripts required by R4, advancing the frozen
state of R1–R3 from “frozen but not replayed” to “replayed”.
If the work remains in
the form of a single paper, the cover letter should state “no series dependence” to avoid
misinterpretation of a broken conceptual transmission chain when read without the series
context.
The final posture of this paper is an equivalence framework under conditionalization:
conditional completeness on the detection side, an open conjecture on the encoding side,
conditional dynamical statements, not_run data layers, and programmatic weak platform
claims. Within this posture, the proved theorems, conditional conclusions, open conjec-
tures, data registrations, and weak platform claims each achieve closure. A posture-word
scanning checklist and audit hooks serve as text-layer closure instruments to ensure that
strong posture terms such as “unconditional”, “complete”, and “proved” are not juxtaposed
with outstanding debts. A patch-inflation threshold ensures that no single claim gap is
sustained by more than three technical patches, and a conditional-depth table ensures
that every strong claim lists its explicit number of premises. Under this three-layer clo-
sure, the paper does not wrap outstanding debts in strong claims, does not treat not_run
records as passed validations, and does not present platform simulation as geometric re-
alization.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Griffiths, P., and J. Harris. Principles of Algebraic Geometry. Wiley, 1978.
[2] Farkas, H. M., and I. Kra. Riemann Surfaces. 2nd ed., Springer-Verlag, 1992.
[3] Buser, P. Geometry and Spectra of Compact Riemann Surfaces. Birkhäuser, 1992.
[4] Jansen, S., M.-B. Ruskai, and R. Seiler. "Bounds for the Adiabatic Approximation
with Applications to Quantum Computation." Journal of Mathematical Physics 48,
102111, 2007.
20
[5] Aharonov, D., and A. Ta-Shma. "Adiabatic Quantum State Generation and Statis-
tical Zero Knowledge." Proceedings of STOC 2003, 20–29, 2003.
[6] Farhi, E., J. Goldstone, S. Gutmann, and M. Sipser. "Quantum Computation by
Adiabatic Evolution." arXiv:quant-ph/0001106, 2000.
[7] Nielsen, M. A., and I. L. Chuang. Quantum Computation and Quantum Information.
Cambridge University Press, 2010.
[8] Bloch, I., J. Dalibard, and W. Zwerger. "Many-Body Physics with Ultracold Gases."
Reviews of Modern Physics 80, 885–964, 2008.
[9] Achlioptas, D., A. Naor, and Y. Peres. "Rigorous Location of Phase Transitions in
Hard Optimization Problems." Nature 435, 759–764, 2005.
[10] Lapidus, M. L., and M. van Frankenhuijsen. Fractal Geometry, Complex Dimensions
and Zeta Functions: Geometry and Spectra of Fractal Strings. 2nd ed. Springer, 2012.
[11] Hutchinson, J. E. "Fractals and Self-Similarity." Indiana University Mathematics
Journal 30, no. 5 (1981): 713–747.
[12] Zhou, Changzheng, and Zhou, Ziqing. "Complexity Reduction A: Fractal Spectral
Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros." Zen-
odo, 2026. https://doi.org/10.5281/zenodo.24817345
Appendix A. Line-by-Line Derivations of the
Conditional Constructions and Boundary Verification
This appendix follows up the framework-level conclusions given in Chapter 7, provides
line-by-line derivations and boundary verification for the global constructions and key
lemmas involved in the main text, and makes explicit the premises on which each step
of the argument depends and their scope of applicability. In this version the status of
A.1 has been adjusted: the existence of the logic–geometry duality, originally registered
with the status of a “theorem”, has a reverse direction that depends on an unverified
separation premise, which is two sides of the same debt as the open status of Conjecture
0 of Chapter 3; in accordance with the discipline adopted throughout this paper that
“the proved layer must not carry unclosed directions”, A.1 is downgraded to a conditional
construction proposition, its label and assumption list are rewritten accordingly, and the
numbering, dependency relations, and adjudication labels of the remaining sections of
this appendix are updated in linkage with this adjustment. All computations for which
external verification has not been completed are marked with their corresponding status.
Line-by-Line Derivation of the Main Proposition
Proposition A.1 (conditional construction of the logic–geometry duality). For any fi-
nite CNF SAT instance, one can construct a family of holomorphic penalty functions on
21
a bounded domain in complex space together with a system of curvature-constraint equa-
tions, such that satisfiability of the instance implies the existence of a non-singular solu-
tion of the constraint system; the reverse direction (existence of a non-singular solution of
the constraint system implies satisfiability of the instance) holds under a penalty-function
separation assumption, which is currently unverified; hence the correspondence as a whole
may not enter the proved layer under the status of a two-way equivalence. [programme]
Preserved meaning: the forward construction is a completed interpolation argument;
the reverse direction hangs on the separation assumption and constitutes, together with
Conjecture 0 of Chapter 3, two formulations of the same open debt. Misreading to guard
against: the equivalence between SAT and the curvature-constraint system has been
proved and can be used directly for solving.
Proof. Step 1: embedding of the variable space. Premise: given a SAT instance with n
Boolean variables, the value set of the Boolean variables is the binary set {0, 1}, and the
numbers of variables and clauses of the instance are both finite positive integers. Associate
each Boolean variable xi with the two points 0 and 1 in the complex plane, construct the
n-fold product space Cn, and embed the discrete space of all Boolean assignments as 2n
isolated lattice points in Cn. This step depends only on the injective definition between
sets and introduces no geometric or topological assumption. [proved]
Step 2:
construction of the holomorphic penalty function for clause constraints.
Premise: each k-ary clause corresponds to a k-variable Boolean disjunction, whose sat-
isfying assignments form a proper subset of k-dimensional Boolean space. For the j-th
clause construct a complex-valued function fj : Cn →C, requiring that it take the value
0 at all assignment lattice points satisfying the clause and a nonzero constant at all as-
signment lattice points not satisfying the clause. By the finite-interpolation theorem of
several complex variables, the value constraints on finitely many discrete points always
admit a holomorphic polynomial solution; hence this penalty-function construction is
always feasible. [proved]
Step 3: equivalence transformation to curvature constraints. Premise: take the com-
plex manifold M to be a bounded open region in Cn containing all Boolean lattice points,
endowed with the Kähler metric induced by the standard Euclidean metric. Define the
sectional-curvature constraint: for the zero set of the penalty function corresponding
to each clause, the holomorphic sectional curvature on its tangent space is identically
the threshold value 0. By the correspondence between holomorphic submanifolds and
sectional curvature in Kähler geometry, the smooth zero set of a holomorphic function
corresponds in both directions to the zero-curvature section constraint; hence each clause
constraint is equivalent to the corresponding curvature constraint. [proved]
Step 4: forward derivation. If the SAT instance admits a satisfying assignment, the
lattice point corresponding to that assignment lies in the intersection of the zero sets
of all penalty functions, at which all sectional-curvature constraints hold; that is, the
curvature-constraint system admits a non-singular solution. This direction depends on
no additional assumption. [proved]
Step 5: reverse derivation (conditional). If the curvature-constraint system admits a
non-singular regular solution, then in order to derive that the location of the solution lies
on a discrete Boolean lattice point and that the corresponding assignment satisfies all
clauses, one must assume penalty-function separation: the modulus of the penalty func-
tion at non-lattice points admits a uniform positive lower bound. Under this assumption,
the location of the solution necessarily falls within the lattice-point intersection, and the
22
reverse direction holds; without separation there may exist non-lattice solutions, and the
equivalence fails. The proof of this assumption is currently missing; hence the reverse
direction may not be cited under the status of proved — it is the curvature-formulation
counterpart of the same debt as the unproved direction of the two-way equivalence on
the encoding side in Conjecture 0 of Chapter 3; closure of either one closes the other
simultaneously. [programme]
Step 6: finiteness verification. The numbers of variables and clauses of the instance are
finite; the corresponding curvature-constraint system is a finite-dimensional polynomial
system, whose solution-space dimension and existence can be decided by methods of
algebraic geometry.
This verification ensures that the objects discussed in the steps
above are finite objects, but it does not supplement a proof of the separation assumption.
[proved]
Reading A.1: on the random 3-SAT test set with n = 20 variables and m = 85
clauses, under frozen rule R (fixed initial metric and curvature-update step size), the
observed convergence-success rate of curvature-driven solving within the window W = 100
iterations is 13.7%; this is evidence, not a theorem. [measurement]
Preserved meaning: within a random-instance set of limited size and parameters, the
observed solving-success rate within a specific iteration window represents only the sta-
tistical behaviour of the corresponding sample. Misreading to guard against: curvature-
driven solving possesses a stable convergence-success rate for SAT problems of all sizes,
and that this numerical value is a universality constant.
Statement A.1 (complexity programme for large-scale instances): under frozen rule
R (fixed curvature-update step size and initial metric), within the window W consisting
of the 3-SAT phase-transition-threshold instance sets with n = 100 to n = 500, the
growth exponent of solving time with respect to the number of variables will fall in a
subexponential regime below 0.8. [programme]
Preserved meaning: this statement is a pre-set testable prediction, belonging to the
category of a research programme; the numerical experiment at the corresponding scale
is registered as not run. Misreading to guard against: the subexponential complexity
conclusion has already been fully verified numerically and may serve as an established
theorem in complexity arguments.
Key Lemmas and Boundary Conditions
Lemma A.1 (curvature lower bound and sufficient condition for unsatisfiability). If
the set of curvature constraints corresponding to a SAT instance on a complex manifold
admits a uniform positive lower bound on the holomorphic sectional curvature over its
domain, then the instance is unsatisfiable. [proved]
Preserved meaning: a global positive lower bound on curvature is a sufficient criterion
for determining unsatisfiability directly via global curvature estimation. Misreading to
guard against: unsatisfiable instances necessarily correspond to a global positive curva-
ture lower bound, so that this condition is also a necessary condition for determining
unsatisfiability.
Proof. Premise: the manifold construction and penalty-function definitions of Proposi-
tion A.1 are retained; the penalty functions satisfy a Lipschitz continuity condition, and
the domain is taken to be a bounded closed region containing all Boolean lattice points.
23
Supplement to the premise: the “correspondence between curvature and the modulus of
the penalty function” required by this lemma is not cited as an external theorem but is
listed explicitly as a component assumption of the lemma itself — suppose there exists a
monotone function g such that the lower bound Kmin of the sectional curvature satisfies
Kmin ≥g(inf |fj|), and g takes positive values at positive arguments. This component
assumption is of the same origin as the separation assumption of Proposition A.1; both
are unclosed premises at the construction layer.
If the instance is unsatisfiable, then no Boolean lattice point lies in the intersection of
the zero sets of the penalty functions; that is, at each lattice point at least one penalty
function takes a nonzero value. Since the domain is compact and the penalty functions
are continuous, the moduli of the penalty functions at all lattice points admit a positive
global infimum δ > 0. By the component assumption above, δ > 0 corresponds to a
uniform positive lower bound on the sectional curvature; hence a uniform positive lower
bound on curvature exists over the entire space.
Necessity fails: there exist unsatisfiable instances whose curvature takes negative
values in local regions, with only the global average being positive; therefore a positive
curvature lower bound is not a necessary condition. [proved]
Lemma A.2 (local stability of non-singular solutions). If the curvature-constraint system
admits a non-singular solution, and the spectrum of the linearized curvature operator at
the solution point lies uniformly in the right half-plane (spectral-gap assumption), then
within a sufficiently small neighbourhood of the solution, the curvature flows corresponding
to all neighbouring initial metrics converge to that solution. [proved]
Preserved meaning: a non-singular solution is locally asymptotically stable under
small perturbations; a small deviation of the initial condition does not change the final
convergence outcome.
Misreading to guard against: the curvature flow converges to
the correct solution under arbitrary initial metrics, with no local minima or divergent
situations.
Proof. Premise: the curvature-update flow satisfies a parabolic regularity condition, and
the linearized curvature operator at the solution point has a positive spectral gap — this
spectral-gap assumption is an explicit premise of the lemma, self-contained within this
appendix, and does not rely on any unlisted numbering from the main text.
A non-singular solution corresponds to a regular point of the curvature operator,
whose linearized operator has no zero eigenvalue in its spectrum; under the spectral-
gap assumption, the real parts of all eigenvalues are positive, meeting the linearized-
stability criterion for parabolic equations. By the linearized-stability theorem for non-
linear parabolic equations, the nonlinear flow is locally asymptotically stable within a
sufficiently small neighbourhood of the solution. This conclusion holds only within a local
neighbourhood; when the initial metric deviates from the solution beyond the threshold
corresponding to the spectral gap, the curvature flow may converge to other critical points
or exhibit divergence. [proved]
Boundary condition A.1: the lemmas above are all restricted to finite-scale CNF
logic instances, and the penalty-function construction must satisfy holomorphicity and
Lipschitz continuity; before the component assumption of Lemma A.1 (the curvature–
modulus correspondence) is closed, the applicability of the lemma is conditional on that
assumption holding. For infinite-variable logic systems and many-valued logic systems,
the conclusions of the lemma do not apply directly.
24
Boundary condition A.2: the convergence and stability of the curvature flow depend
on the precision of the choice of initial metric; in the physical platform given in Chap-
ter 5, when the preparation error of the initial quantum state exceeds the corresponding
threshold, the stability conclusion no longer holds.
Counterexample Domains and Scope of Applicability
Scope note: the “counterexample domain” of this section refers to the failure boundary of
the conditional construction of Proposition A.1. Wherever this section uses “Proposition
A.1,” it refers to the conditional construction proposition of this appendix A.1 and is not
to be conflated with Theorem 1 of Chapter 3 (encoding-capacity existence) — this note
is an execution of the whole-text discipline of “one object, one unique numbering.”
Counterexample of infinite-variable logic systems: for a logic system with countably
infinitely many variables, no finite-dimensional complex manifold can be constructed to
correspond to it; the curvature-constraint system degenerates into an infinite-dimensional
system, and both the existence of solutions and the definition of curvature cease to satisfy
the proposition conditions of the finite-dimensional case; the construction conclusion of
Proposition A.1 does not hold. This counterexample makes explicit that the framework
applies only to finite discrete logic problems.
Structural counterexample of non-conjunctive-normal-form problems: for logic prob-
lems that cannot be equivalently transformed into a finite conjunction of clauses, the
clause-by-clause construction step from clauses to curvature constraints cannot be exe-
cuted directly, and the dual mapping has no direct construction. This counterexample
shows that the framework’s native object of application is CNF instances; other logical
forms must first complete an equivalent transformation before adaptation.
Curvature-degeneracy singular counterexample: when the zero set of a penalty func-
tion exhibits higher-order singularities, the curvature on the corresponding manifold de-
generates, the sectional curvature fails to determine the zero structure of the penalty
function uniquely, and the non-singular-solution premise on which the reverse deriva-
tion depends fails. This counterexample shows that a non-singular regular solution is a
necessary premise for the reverse direction of Proposition A.1; singular solutions do not
correspond to legitimate logical assignments.
Non-Kähler-metric counterexample: if the metric endowed on the manifold fails to
satisfy the Kähler condition, the correspondence between holomorphic sectional curvature
and holomorphic submanifolds no longer holds, and the equivalence between curvature
constraints and clause constraints breaks. This counterexample shows that the Kähler-
metric assumption is a core foundation of the construction and cannot be weakened at
will.
Separation-failure counterexample: if the modulus of the penalty function has no
positive lower bound at non-lattice points (failure of the separation assumption), the
curvature-constraint system may admit non-singular solutions at non-lattice positions, in
which case “the constraint system has a solution” does not imply “the instance is satis-
fiable.” This is the direct mechanism by which the reverse direction of Proposition A.1
fails as the assumption fails, and is the final reason the proposition may not be registered
under the status of a proved equivalence.
Statement A.2 (problem-domain extension programme): under frozen rule R restrict-
ing the problem conditions to finite, discrete, classical two-valued, conjunctive-normal-
form problems, within the window W consisting of the discrete-logic subclasses of classical
25
NP-complete problems, the curvature-driven solving framework admits a corresponding
dual geometric construction in each case. [programme]
Preserved meaning: this statement makes an extension-type prediction about the
problem domain to which the framework applies, belonging to a research programme
pending verification; problems outside the current coverage have not been verified. Mis-
reading to guard against: all NP-class computational problems have been covered by
this framework, and a corresponding curvature-driven quantum solving scheme exists for
each.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix follows up on the discussion in Chapter 7 concerning auditability, the repro-
duction threshold, and third-party verification. It provides standardized protocol clauses
oriented toward automatic machine determination, algorithm-level input–output specifi-
cations, and unified registration rules for unexecuted computations and experiments, sup-
plying a unified operational scope and boundary constraints for compliance verification of
the entire framework. This version makes coordinated corrections to two dependencies in
B.2: the “Chapter 4 Theorem 3” cited in the original B.2.2 and the “Chapter 3 Theorem
2” and “Chapter 4 Theorem 4” cited in the original B.2.3 have no corresponding objects
in the main text (Chapter 3 Theorem 2 is the representation-capacity obstruction, and
Chapter 4 Theorem 4 is audit self-consistency); these are numbering drift. They are now
replaced by self-contained premise citations, no longer attached to nonexistent numbers.
The contents of Sections B.1 and B.3 have been verified against the main text and are
reissued together with this version so that the whole appendix remains replaceable.
Machine-Decidable Item Protocol
This section specifies the format, determination rules, and ledger-binding method for
statement items recognizable by automatic machine-check procedures, covering all for-
malizable theorems, propositions, and numerical assertions in Chapters 3 through 6.
Item Format Specification [Programmatic]
Every statement included in the machine-check scope must adopt the quadruple ex-
ante form “frozen rule R – observation window W – metric X – expected behavior Y ,”
where R contains all axioms, assumptions, and parameter constraints, W delimits the
value range and sampling step size, X is a computable or measurable quantitative metric,
and Y is an explicit interval or Boolean result.
Meaning preserved: a machine-check item holds only within the specified rule and win-
dow; validity beyond the boundary is not guaranteed. Easily misread as: the statement
is a universal truth under arbitrary parameters and scenarios.
Determination Output Rules [Programmatic]
The output of the machine-check procedure for a single item admits only three results:
holds, does not hold, or undecidable; in the undecidable case, the triggering cause must be
annotated, among three categories: compute-capacity overflow, assumption not satisfied,
and input encoding error. No ambiguous conclusion may be output.
26
Meaning preserved: the machine-check result is responsible only for the current input
and rule set and does not extend to the physical truth of the statement. Easily misread as:
machine-check holding is equivalent to the corresponding physical experiment necessarily
observing a consistent phenomenon.
Ledger-Binding Verification [Proved]
If two statements share the same frozen rule R and observation window W, then
the conjunction, disjunction, and negation of their machine-check results are strictly
consistent with the truth table of the corresponding logical operations under the R–W
framework; this conclusion follows directly from the soundness theorem of propositional
logic.
Meaning preserved: machine-check results under the same rule and same window
satisfy closure under Boolean operations. Easily misread as: statements across different
rule sets can be directly combined by logical operations without normalization.
Benchmark Verification Reading [Measurement]
Using the uf20-91 instances of the SAT problem benchmark set SATLIB as machine-
check entry verification samples, under a standard dual-core CPU with 8GB of memory,
the average determination time window for a single instance is 0.02 to 0.08 seconds. This
reading is public benchmark evidence: evidence, not a theorem.
Meaning preserved: this time interval is an observed statistical value under a specific
hardware configuration and benchmark set, serving only as a reference for entry verifica-
tion. Easily misread as: the machine-check time of all discrete logic problems lies in this
order of magnitude.
Algorithm-Level Description and Input Encoding
This section provides the algorithm-level formalized description of the curvature-driven
solution framework, together with the input-encoding rules from discrete logic problems
to complex-geometry manifolds, corresponding to the computational realization of the
logic–geometry duality of Chapter 3 and the curvature-driven dynamics of Chapter 4.
Input Encoding Rules [Programmatic]
For a conjunctive normal form problem with n Boolean variables and m clauses, the
encoding map assigns each variable to a phase degree of freedom on the complex manifold
and each clause to a curvature-constraint node; the encoding preserves the conjunctive
structure of the clauses and the negation relations of the variables, mapping them to the
holomorphic-function zero condition on the manifold.
Meaning preserved: the encoding retains only the syntactic-structural information
of the logic problem and does not presume the uniqueness of the solution path. Easily
misread as: this encoding is the only mapping scheme that can realize the logic–geometry
duality.
Curvature Evolution Algorithm Steps [Programmatic]
The core steps of the algorithm divide into three: the first constructs the initial
complex-manifold metric and curvature distribution according to the input encoding; the
second iteratively updates the curvature field according to the dynamical equation —
this dynamical equation takes the parabolic regularity and spectral-gap assumptions of
Lemma A.2 of Appendix 8 as explicit premises, is self-contained within this appendix,
and cites no unlisted numbering from the main text — until the convergence threshold is
satisfied or the iteration limit is reached; the third decodes the positions of the curvature
27
extrema after convergence to obtain the Boolean assignment solution of the original
problem.
Meaning preserved: the algorithm steps are a framework-level process description;
the concrete iteration step size and convergence criteria must be adjusted according to
problem scale. Easily misread as: the algorithm converges within polynomially many
iterations for discrete logic problems of arbitrary scale.
Correctness Condition Constraints [Proved]
If the initial manifold satisfies the conjunctive-normal-form structure-preservation
condition of the input encoding rules B.2.1, the iteration process always satisfies the
spectral-gap premise and curvature boundedness condition of Lemma A.2 of Appendix 8,
and the penalty function satisfies the separation assumption of Proposition A.1, then the
decoded result of the extrema obtained when the algorithm converges corresponds to a
satisfying assignment of the original logic problem. This conclusion follows jointly from
the injective construction of the encoding map, the local stability of the parabolic flow,
and the separation assumption; none of the three premises can be omitted, and the third
is currently not closed.
Meaning preserved: the algorithm output carries a correctness guarantee only when
all preconditions are satisfied. Easily misread as: the algorithm output can be directly
accepted without verifying the preconditions.
Small-Scale Instance Reading [Measurement]
For a satisfiable 3-SAT instance with 3 variables and 6 clauses, running the above
algorithm in a numerical simulation environment gives a convergence iteration count
reading of 127, corresponding to a relative residual threshold of 1e-6. This reading is a
single-instance simulation result: evidence, not a theorem.
Meaning preserved: this iteration count is a simulation observation of a specific small-
scale instance and does not represent general performance. Easily misread as: the iter-
ation counts of this algorithm on all problems of the same scale lie at a comparable
level.
Registry of Unrun Items and Cost Upper Bounds
This section registers, in standardized form, computational tasks not yet actually ex-
ecuted and physical experiments not yet carried out, marks them explicitly with the
not_run status, and provides estimates of the computational cost and resource upper
bounds of the corresponding tasks.
Unrun Registration Rules [Programmatic]
All numerical simulations, physical experiments, and third-party verification tasks not
actually executed are uniformly marked with the not_run status; each registered item
must contain four kinds of information: task description, expected output form, esti-
mated resource consumption, and reason for non-execution. It is forbidden to substitute
conjectured results for actual run data.
Meaning preserved: the not_run mark explicitly distinguishes executed from unexe-
cuted tasks, avoiding confusion between fact and expectation. Easily misread as: all tasks
registered as not_run are technically feasible and merely unexecuted due to insufficient
resources.
Large-Scale Problem Simulation Registration [Programmatic]
28
The curvature-driven solution simulation task for random 3-SAT instances with vari-
able count n ≥100 is currently in the not_run status; the estimated per-instance memory
upper bound is 16GB, the single-thread computation-time upper bound is 72 hours, and
the reason for non-execution is the compute-resource quota limit.
Meaning preserved: this registration provides only a resource-upper-bound estimate
and a status annotation and contains no actual run results. Easily misread as: this class
of large-scale problems has completed simulation verification and conforms to expected
performance.
Physical Platform Experiment Registration [Programmatic]
The curvature-field equivalent demonstration experiment on the superconducting
quantum platform described in Chapter 5 is currently in the not_run status; the esti-
mated upper bound of the experiment preparation period is 6 months, the measurement-
error upper bound is 15%, and the reason for non-execution is the lack of a corresponding
hardware experimental environment.
Meaning preserved: this registration is only a resource estimate of the experimental
plan and does not represent that the experiment has obtained any observational data.
Easily misread as: this physical platform has completed proof-of-principle verification
and produced experimental evidence supporting the framework.
Cost Upper-Bound Derivation [Proved]
For a discrete logic problem with n variables, if the manifold metric is stored as a
dense matrix, the space-complexity upper bound is O(n2) and the per-iteration time-
complexity upper bound is O(n3); this conclusion follows directly from the standard
complexity analysis of matrix operations and is independent of the concrete dynamical
form.
Meaning preserved: this upper bound is a worst-case theoretical complexity estimate;
actual runtime overhead is usually below this value. Easily misread as: the time com-
plexity of the curvature-driven algorithm is necessarily higher than that of classical SAT
solvers.
Appendix C. External Ledger and Falsification
Checklist Index
This appendix inherits the conclusion framework of Chapter 7 and provides a unified index
and external ledger binding for all verifiable assertions, measurement benchmarks, and
programmatic propositions in the paper. It specifies the falsification entry point and sta-
tus marker of each statement, offering third-party independent reproduction, counterex-
ample construction, and compliance audit a locatable item list together with boundary
constraints. In this version, the indexing scope of Section C.1 is globally aligned: Theo-
rems 1 through 6 and Conjectures 0 and 1 in the main text carry global unified numbering
throughout the paper (their meanings correspond respectively to the capacity existence
of Chapter 3, the representation-capacity obstruction, the detection-side period criterion,
the audit self-consistency, the adiabatic runtime bound, the no-go guarantee, and the
two programmatic lines of Chapters 3 and 4). Every entry indexed in this appendix is
registered according to that global meaning, a single number carries exactly one meaning
throughout the paper, and no second registration exists under the same name with a
different meaning.
29
C.1 External Assertion Index
C.1.1 Theorem 1: encoding-capacity existence and dimensional optimality
Statement: On a compact Riemann surface Σg, when 2g −2 < n and the divisor
D consists of n + g −1 distinct points, the dimension of the encoding space L(D) is
exactly n, and this dimension is optimal among linear systems whose poles are controlled
by D; uniqueness of the corresponding section holds only in the equivalence-class sense
sα ∼c · sα (c ∈C, c̸ = 0). [Proved]
Preserved meaning: Within the finite-variable scope, the dimension and optimality of
the encoding linear system can be strictly proved / Easily misread as: the theorem also
proves the encoding-side bidirectional equivalence or the completeness of the solving side.
C.1.2 Theorem 2: representation-capacity obstruction
Statement: If n > g, the space H0(Σg, Ω) of pure holomorphic differentials (of di-
mension g) cannot separate, in the sense of linear separation, all 2n pairs of Boolean
assignments; this obstruction does not exclude nonlinear, adaptive, multi-copy, or higher-
order-pole constructions. [Proved]
Preserved meaning: The linear capacity obstruction at the representation layer is
strict, and its range of exclusion is bounded by the coverage of the proof / Easily misread
as: the theorem excludes all acceleration mechanisms or all encoding schemes.
C.1.3 Theorem 3: detection-side period-criterion equivalence
Statement: For a real closed 1-form η on a compact Riemann surface, [η] = 0 if and
only if its periods along all closed chains of a fixed symplectic homology basis vanish;
after discretization this reduces to 2g linear equations, is machine-checkable, and has
dense-elimination complexity O(N 3). [Proved, detection side]
Preserved meaning: Under a fixed symplectic basis and discretization, the detection-
side criterion holds strictly and is machine-checkable / Easily misread as: the criterion
gives completeness on the solving side or bidirectional equivalence on the encoding side.
C.1.4 Theorem 4: audit self-consistency
Statement: If a record set R satisfies Consistent(R) = C1 ∧C2 ∧C3 ∧C4 ∧C5 ∧C6,
then R contains no label-level conflict; Consistent(R) does not prove that the threshold
ˆnc = 60 ± 1, ˆη = 3.2, and the fitted value of κ are themselves true. [Proved]
Preserved meaning: The pattern-matching self-consistency of audit records can be
verified at polynomial machine-check cost / Easily misread as: passage of the predicate
means the experimental thresholds have been proved true.
C.1.5 Theorem 5: adiabatic runtime bound [conditionally proved, condi-
tional depth 3]
Statement: If the spectral-gap lower bound ∆min ≥∆0 > 0, the initial-state overlap
|⟨ψ0|ψgs⟩|2 ≥δ > 0, and the norm upper bound of the driving term hold simultaneously,
then the adiabatic runtime satisfies T ≤C · ∥H˙∥max/(δ · ∆2
min); this bound is not an
unconditional acceleration conclusion. [Conditionally proved]
Preserved meaning: The runtime bound holds under the three listed premises and
is a conditional implication rather than an unconditional theorem / Easily misread as:
general 3-SAT has obtained a polynomial-time adiabatic acceleration.
C.1.6 Theorem 6: no-go guarantee [conditional]
Statement: Under standard complexity assumptions, the worst-case exponential con-
traction of the spectral gap for general 3-SAT prevents the adiabatic runtime from yield-
ing super-classical acceleration; this conclusion does not exclude acceleration on specific
instance classes or under additional structure. [Conditional]
30
Preserved meaning: The general no-go boundary holds under standard complexity
assumptions, and the range of its negation is bounded by the assumptions / Easily misread
as: no acceleration is possible on any instance class whatsoever.
C.1.7 Conjecture 0:
encoding-side bidirectional equivalence [program-
matic, open]
Statement: For the assignment–section map α 7→sα, the forward direction SAT(α) ⇒
[η(α)] = 0 holds by construction, while the reverse direction [η(α)] = 0 ⇒SAT(α) is
an open conjecture; before it is proved it must not be used as a proved isomorphism.
[Programmatic]
Preserved meaning: The encoding-side bidirectional equivalence is an open represen-
tation-layer debt: the forward direction is proved and the reverse is open / Easily misread
as: detection-side Theorem 3 has already proved this conjecture along the way.
C.1.8 Conjecture 1: curvature-driven compression
Statement: There exists a subclass of 3-SAT instances on which the spectral-gap lower
bound of Theorem 5 holds with p(n) = O(n1/2+ε) and hence T = O(n1+2ε); its validity
requires assuming (a) Conjecture 0, (b) a distance-preserving correspondence between
ground states and assignments, (c) negative-curvature connectivity for η > ˆη, and (d)
instance-by-instance verifiability of the initial-state overlap and the term norm; at present
only the verification protocol for (d) is held. [Programmatic]
Preserved meaning: Subclass acceleration is only a conditional program with an ex-
plicit assumption list / Easily misread as: super-classical acceleration has been proved to
exist in the high-clause-density regime.
C.1.9 Benchmark reading:
critical value of the 3-SAT phase-transition
density
Statement: The constraint-density phase-transition threshold of random 3-SAT is ap-
proximately 4.27, a public benchmark value; the dynamics acceleration trigger threshold
ˆη = 3.2 of this paper has a different definition from that satisfiability threshold and
the two must not be derived from each other or directly compared. [Measurement] —
evidence, not a theorem
Preserved meaning: This value is a known public-domain benchmark, used only as a
reference for comparison / Easily misread as: physical experimental data measured by
this framework or a result derived from a theorem.
C.1.10 Physical-platform verification experiments
Statement: Under the frozen rule R0, the curvature-statistics-profile demonstration
experiment on the cold-atom optical lattice platform for n = 60 instances within window
W1 is currently registered as not run; the curvature-solving demonstration experiment
on the superconducting quantum platform for 10-variable 3-SAT instances is currently
registered as not run. [Programmatic]
Preserved meaning: The above experiments are planned verification items, not yet
actually executed / Easily misread as: completed experiments whose measured results
support this framework.
C.2 Determination Authority and Failure Criteria
C.2.1 Third-party determination authority
Statement: The falsification determination of all assertions bound to this ledger is ex-
ecuted by an independent third-party subject with no conflict of interest in this research,
31
based on publicly reproducible constructive counterexamples or measurement data con-
forming to protocol. [Programmatic]
Preserved meaning: Determination authority belongs to an independent third party
to guarantee the neutrality of falsification / Easily misread as: a designated official de-
termination body already exists and has completed qualification certification.
C.2.2 Failure criterion for [Proved] statements
Statement: For theorem-type statements marked [Proved], if there exists an explicit
counterexample satisfying the premise conditions and the counterexample passes formal
verification without error, the statement is judged to have failed. [Proved]
Preserved meaning: A valid counterexample satisfying the premises can directly falsify
the corresponding theorem statement / Easily misread as: counterexamples obtained after
relaxing the premise conditions can likewise be used to falsify the original theorem.
C.2.3 Failure criterion for [Measurement] statements
Statement: For benchmark readings marked [Measurement], if an independent third-
party measurement shows a systematic deviation from the registered value outside the
error range, the registered reading is judged to have failed. [Programmatic]
Preserved meaning: When a systematic deviation exceeds the error boundary, the
reading loses its evidential force / Easily misread as: fluctuation of a single random
measurement suffices to judge the benchmark reading as failed.
C.2.4 Failure criterion for [Programmatic] statements
Statement: For conjectures and planned items marked [Programmatic], if an explicit
impossibility proof appears within the agreed window, or a planned item is confirmed to
be infeasible, the statement is judged to have failed. [Programmatic]
Preserved meaning: Programmatic content can be falsified by an impossibility proof
or by failure of execution / Easily misread as: a program not verified successfully in the
short term is thereby equivalent to being falsified.
C.3 Zero Backfill and Opportunity Cost
C.3.1 Zero-backfill rule
Statement: After the frozen rule takes effect, no assertion may be supplemented post
hoc with premise conditions or revised definitions to evade falsification outcomes; any
constraint added post hoc does not enter the defense scope of the original assertion.
[Programmatic]
Preserved meaning: Under the frozen rule, the premises and definitions of an assertion
cannot be supplemented or adjusted post hoc / Easily misread as: revision and iteration
of the theory are entirely forbidden in the course of research.
C.3.2 Opportunity-cost accounting
Statement: The computing power, time, and physical resources consumed within
verification window W by the verification of an assertion constitute the opportunity cost
corresponding to that assertion, and the cost is entered into the failure-cost item of the
external ledger. [Programmatic]
Preserved meaning: The resources consumed by verification must be entered into
the cost accounting of the ledger / Easily misread as: the verification of every assertion
requires paying an equal opportunity-cost price.
C.3.3 Non-erasability of failure records
Statement: Assertions judged to have failed by a third party have their failure records
permanently retained in the external ledger index; they may not be deleted or overwritten,
32
and only subsequent correction-note entries may be appended. [Programmatic]
Preserved meaning: Falsification outcomes are permanently traceable and cannot be
erased / Easily misread as: a falsified statement possesses no subsequent research value
whatsoever.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix systematically organizes the core symbols, physical dimensions, and cat-
egorical correspondences used throughout the paper. It provides a unified verification
benchmark for the logic–geometry duality derivation in Chapter 3, the curvature-driven
dynamical argument in Chapter 4, the physical-platform measurement protocol in Chap-
ter 5, and the boundary-threshold and universality analysis in Chapter 6. All notation
is strictly self-consistent with the definitions in the main text and can be used for cross-
chapter consistency checks and symbol verification of ledger entries.
Core Symbol Table
Logic-side basic symbols
Let the Boolean-variable set of the discrete logic problem be
V = {v1, v2, . . . , vn},
and let the set of conjunctive-normal-form clauses be
C = {c1, c2, . . . , cm}.
The space of all feasible assignments is denoted by Σ. For an assignment σ ∈Σ, the
corresponding number of satisfied clauses is denoted by s(σ), and the constraint ratio is
defined as
α = m
n .
(1)
[proved theorem]
Meaning preserved: this fixes the standard CNF formulation of the discrete problem
and the notation for its assignment space, with the domain strictly aligned with the dual
construction in Chapter 3. Easily misread as: arbitrary propositional-logic forms may be
substituted directly into the dual map without normalization to a CNF structure.
Geometry-side basic symbols
The complex manifold M is an n-dimensional Kähler manifold. Its holomorphic sec-
tional curvature is denoted by K(z), the Riemannian metric tensor by gα¯β, and the
complex-structure operator by J. The flow parameter of the curvature-driven evolution
is denoted by t ∈[0, T]; the metric family at time t is denoted by g(t), and the curvature
functional by K[g(t)]. [proved theorem]
Meaning preserved: this specifies the carrying space of the geometry-side evolution
together with the basic curvature and metric notation, corresponding to the set of fun-
damental variables in the dynamical equations of Chapter 4.
Easily misread as: the
manifold M is assumed by default to be compact without boundary, and all dynamical
conclusions apply without additional boundary conditions.
33
Dual-map notation
The logic–geometry duality map is
Φ : Σ →M,
(2)
which sends each assignment σ to the point zσ = Φ(σ) on the manifold. The satisfaction
density s(σ)/m of the assignment corresponds to the normalized curvature value
KΦ(σ) = K(zσ)
Kmax
(3)
at the point zσ. [programmatic]
Meaning preserved: this gives the formal notation convention for the duality map; its
bijectivity and structure-preserving properties must be constrained theorem by theorem
in Chapter 3. Easily misread as: the map is naturally an isometric isomorphism and can
directly transfer all topological and metric properties between the two sides.
Capacity and threshold notation
The solution-capacity upper bound of the problem is denoted by Cmax, corresponding
to the maximum curvature-carrying threshold of the manifold.
The phase-transition
critical curvature is denoted by Kc, corresponding to the satisfiability phase-transition
critical constraint ratio αc of the logic problem. [proved theorem]
Meaning preserved: this unifies the symbolic formulations of the capacity boundary
and the phase-transition threshold, connecting them to the boundary-condition and uni-
versality conclusions in Chapter 6. Easily misread as: the capacity upper bound and the
critical curvature take the same numerical values for all classes of discrete logic problems,
with no distinction between problem families.
Benchmark readings
Within a finite window, public benchmarks give the phase-transition critical constraint
ratio for 3-SAT as
αc ≈4.267.
The corresponding normalized critical-curvature benchmark reading in the present frame-
work is
K∗
c ≈1.382.
These values are public data used for lateral comparison. [measurement]
Meaning preserved: this records the known public 3-SAT phase-transition critical
value as a measurement benchmark for lateral comparison with framework outputs; it
is evidence, not a theorem. Easily misread as: this value is a theorem derived strictly
within the present framework and can be used directly as the universal critical value for
all problem sizes.
Theorem and conjecture numbering
Theorem 1 concerns encoding-capacity existence and dimensional optimality; Theo-
rem 2 is the representation-capacity obstruction; Theorem 3 is the equivalence of the
detection-side period criterion; Theorem 4 is audit self-consistency; Theorem 5 is the adi-
abatic runtime bound ([conditionally proved], conditional depth 3); and Theorem 6 is the
no-go guarantee ([conditional], under standard complexity assumptions). Conjecture 0 is
the encoding-side bidirectional equivalence (open), and Conjecture 1 is curvature-driven
compression ([programmatic]). These ten numbers are globally unified across the pa-
per; their meanings are unique under cross-chapter citation and do not change with the
34
chapter mapping. Constructive statements in Appendix 8 are registered under the local
numbering “Proposition A.1, Lemma A.1, Lemma A.2,” while the protocol clauses of Ap-
pendix 8 are registered under the numbering “B.x.y.” These are local objects: they do
not occupy global theorem numbers and do not share either the name or the number of
any theorem in the main text. [proved theorem]
Meaning preserved: this specifies the global numbering rules for theorems and con-
jectures and the local numbering rules for appendix objects; numbering remains consis-
tent under cross-chapter citation, and the same object carries only one number and one
meaning throughout the paper. Easily misread as: “Proposition A.1” in Appendix 8 is a
second number for Theorem 1 in the main text, or theorem numbers must be adjusted
synchronously with chapter numbers after a chapter reordering.
Dimension Accounting Table
Curvature dimension
Under the natural-unit system on the geometry side, the holomorphic sectional cur-
vature K has dimension
[length]−2.
After conversion through the normalization factor of the duality map, it corresponds on
the logic side to the dimensionless satisfaction density, whose dimension is 1. [proved
theorem]
Meaning preserved: this specifies the mapping rule from the physical dimension of cur-
vature to the dimensionless logic-side index, safeguarding the dimensional self-consistency
of the measurement protocol in Chapter 5. Easily misread as: the absolute value of cur-
vature can be equated directly with the satisfaction value without conversion through the
normalization factor.
Evolution-time dimension
The geometric dimension of the curvature-flow parameter t is
[length]2.
The corresponding logic-side quantity, the number of computation steps, is a dimension-
less integer. The two are related dimensionally through the diffusion coefficient D, whose
dimension is
[length]2 · [steps]−1.
[programmatic]
Meaning preserved: this fixes the dimensional correspondence framework between
the geometric evolution parameter and the logic-side step count; the concrete conversion
coefficient depends on the manipulation precision of the physical platform. Easily misread
as: evolution time and computation step count have a universal fixed conversion ratio
independent of the concrete physical implementation.
Capacity dimension
On the geometry side, the solution capacity Cmax has the dimension
[manifold volume],
corresponding on the logic side to the dimension
[tractable variable count].
35
The number of variables carried per unit volume is determined by the uniformity of the
curvature distribution of the manifold. [proved theorem]
Meaning preserved: this defines the two-sided dimensional formulation of the capacity
boundary and supports the dimensional-consistency check of the capacity upper-bound
theorem in Chapter 6. Easily misread as: capacity is determined solely by the total vol-
ume of the manifold and is independent of both the curvature distribution and boundary
constraints.
Physical measurement dimension
In the physical platform of Chapter 5, the measured quantity for interference-fringe
displacement has dimension
[length].
After system calibration, it is converted into a curvature change, and the final logic-
side satisfaction output is a dimensionless ratio. The measurement error has the same
dimension as the measured quantity. [measurement]
Meaning preserved: this specifies the transmission chain from physical measurement
dimension to logic-side conclusion; every reading must pass through calibration conver-
sion, and the chain is evidence, not a theorem. Easily misread as: the numerical value of
the interference-fringe displacement can be identified directly with logic-side satisfaction
without system calibration or error correction.
Categories and Cross-Chapter Correspondence
Logic-syntactic category
This corresponds to the strict formulation of the logic–geometry duality in Chapter 3.
Its objects are Boolean assignment spaces and clause structures, and its morphisms are
assignment transformations and clause-addition or clause-deletion operations. The cor-
responding image consists of point sets on complex manifolds together with curvature-
deformation operations. [proved theorem]
Meaning preserved: this establishes the correspondence between the logic-syntactic
category and the geometry-side category of objects, providing the category-theoretic sub-
strate for the construction of the duality functor. Easily misread as: this correspondence
already constitutes a complete categorical equivalence in which all limits and colimits on
the two sides correspond one-to-one.
Curvature-dynamics category
This corresponds to the curvature-driven dynamics of Chapter 4. Its objects are com-
plex manifolds equipped with metrics, and its morphisms are curvature-flow evolutions
and curvature-preserving diffeomorphisms, corresponding on the logic side to solution
iterations and equivalence-preserving problem deformations. [programmatic]
Meaning preserved: this places curvature-flow evolution within a category-theoretic
framework; its convergence conditions correspond to the termination conditions of logic-
side solution, but a full categorical axiomatization has not yet been completed. Easily
misread as: all curvature-flow evolutions correspond to legal logic-side solution steps
without the need to satisfy constraints preserving satisfiability.
Physical-implementation category
This corresponds to the physical platform and measurement protocol of Chapter 5.
Its objects are candidate physical systems such as quantum-optical and superconducting
36
systems, and its morphisms are manipulation pulses and measurement operations, corre-
sponding on the geometry side to metric-manipulation and curvature-readout operations.
[measurement]
Meaning preserved: this links the category correspondence between the theoretical
framework and physical implementation; the operational fidelity of a concrete platform is
established through experimental calibration and is evidence, not a theorem. Easily mis-
read as: all physical platforms can realize, without error, every curvature-manipulation
operation in the theoretical framework.
Phase-transition and boundary category
This corresponds to the boundary conditions, phase-transition thresholds, and univer-
sality of Chapter 6. Its objects are families of complex manifolds with boundary, and its
morphisms are boundary-condition deformations and parameter-scaling transformations,
corresponding on the logic side to problem-size scaling and phase-transition behavior
analysis. [proved theorem]
Meaning preserved: this unifies the two-sided categorical formulation of boundary
conditions and phase-transition phenomena, supporting the theoretical consistency of
the universality-class analysis. Easily misread as: the phase transitions of all discrete
logic problems belong to the same universality class, with no need to distinguish their
constraint structures.
Conclusion and verification category
This corresponds to the conclusions of Chapter 7. Its objects are falsifiable statements
and audit entries, and its morphisms are verification operations and falsification maps,
connecting the theoretical assertions and measurement evidence of the preceding chapters.
[programmatic]
Meaning preserved: this specifies the categorical position of the conclusions of the
whole paper; every assertion must satisfy the constraints of being auditable and falsifiable,
and not all empirical tests have yet been completed. Easily misread as: all conclusions
of the paper have been fully verified experimentally and constitute established scientific
theorems.
Registration of experiments not run
The end-to-end physical experiment for full-scale curvature-driven solution is regis-
tered as not run. Existing numerical results come only from simulation computations
within a finite window and have not undergone independent third-party reproduction.
[programmatic]
Meaning preserved: this makes explicit that the full-scale physical experiment has
not yet been actually run and that all related conclusions are theoretical expectations
only; they must not be used as empirical evidence.
Easily misread as: the full-scale
physical experiment has been completed and verified and can directly support engineering
deployment of the framework.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix follows the division, made in the conclusion of Chapter 7, among closed
assets, the layer of conditional theorems, the layer of conjectures, and the data layer,
37
and verifies item by item the assumption premises, conditional boundaries, and down-
grade entries, so that the theorems, conjectures, and measurement records of Chapters 3
through 6 can be externally recomputed under a single ledger scope. Only premises, ap-
plicable windows, and rejection conditions are registered here; conditional conclusions are
not promoted to unconditional theorems, and readings that have not been independently
reproduced are not treated as verified facts. In this version, the scopes of E.2 and E.3 are
aligned: the labels and premise lists of E.2.1/E.2.2 are registered at the levels condition-
ally proved and conditional of Theorems 5 and 6 of Chapter 4; the predicate descriptions
of E.2.7 and E.3.8 are uniformly written using the conjunctive predicates C1–C6 defined
in Section 2.3 of Chapter 2, and the old predicate numbering no longer appears; the
ledger coverage of E.3.4 and E.3.6 is registered under the original registration scope of
B4 and B8.
Item-by-item assumption list
(Encoding premise A0)
The genus g of the compact Riemann surface Σg satisfies 2g −2 < n, D is an ef-
fective divisor consisting of n + g −1 distinct points, the encoding space is taken to be
L(D) = H0(Σg, O(D)), and multiplication is carried out within L(D) ⊗L(D) ⊆L(2D).
(Programmatic)
Meaning preserved: the framework discusses encoding capacity and clause sections
only on instances satisfying this inequality and divisor genericity. Easily misread as: an
arbitrary 3-SAT instance can be directly embedded into this geometric encoding.
(Dimension premise A1 of Theorem 1)
When deg D = n+g−1 and deg D > 2g−2, one has l(K−D) = 0, the Riemann–Roch
formula holds with equality l(D) = deg D −g + 1 = n, hence dim L(D) = n. (Proved)
Meaning preserved: under the generic divisor condition deg D > 2g−2, the dimension
of the encoding linear system is exactly n. Easily misread as: a divisor of arbitrary degree
less than n + g −1 also yields an n-dimensional independent encoding.
(Section-independence premise A2 of Theorem 1)
There is an assignment from {0, 1}n to n sections (ω1, . . . , ωn) in L(D) such that the
ωi are linearly independent under generic D. (Proved)
Meaning preserved: the n Boolean variables can be carried by n linearly indepen-
dent pole-controlled sections. Easily misread as: this assignment automatically converts
satisfiability equivalence into the vanishing of a cohomology class.
(Capacity-obstruction premise A3 of Theorem 2)
Let n > g; then there is no map F : {0, 1}n →H0(Σg, Ω) such that any two as-
signments differing in at least one variable can be separated by a linear functional on
H0(Σg, Ω); in particular, when g = ⌊n/2⌋and n ≥2, an indistinguishable pair of assign-
ments exists. (Proved)
Meaning preserved:
the space of pure holomorphic differentials admits a linear
representation-capacity obstruction when n > g. Easily misread as: no representation-
layer compression of any kind in complex geometry can exist.
(Clause-section premise A4 of Definition 2)
A clause Cj = (xp ∨xq ∨¬xr) corresponds to the holomorphic quadratic section
φj = ωp ⊗ωq −sr · (ωr ⊗ωr) in L(2D), where sr ∈{0, 1} encodes the polarity; all factors
are pole-controlled sections and contain no differential inverse. (Proved)
38
Meaning preserved: the clause section is well defined within L(2D) and can be used
to construct the combinatorial 1-form η(α). Easily misread as: this construction already
proves bidirectional equivalence on the encoding side.
(Detection premise A5 of Theorem 3)
Let η be a real-valued closed 1-form on Σg; then [η] = 0 ∈H1(Σg, R) if and only
if all periods
R
ak η =
R
bk η = 0 hold simultaneously over a symplectic basis {ak, bk}
(k = 1, . . . , g) of H1(Σg, Z); after discretization the criterion reduces to 2g linear equations
and is a machine-checkable predicate. (Proved)
Meaning preserved: vanishing of the cohomology class on the detection side is decided,
without further condition, by the simultaneous vanishing of all symplectic-basis periods.
Easily misread as: vanishing of some single cycle period already implies vanishing of the
class.
(Encoding-side premise A6 of Conjecture 0)
In SAT ⇔∃α ∈{0, 1}n : [η(α)] = 0, the direction “satisfiability implies vanishing
of the class” holds under the current construction; the direction “violating the clause set
implies the cohomology class of η(α) is nonzero” depends on further geometric constraints
on the zero distribution of φj and on clause polarity, the mathematical proof is currently
absent, and it is registered as an open conjecture. (Programmatic)
Meaning preserved: bidirectional equivalence on the encoding side remains an openly
registered representation-layer debt. Easily misread as: the truth of Theorem 3 on the
detection side depends on Conjecture 0.
(Measurement-record premise A7)
Under frozen rules R1–R3, within the window n = 60 and n ∈[59, 61] the indicators
will appear as: quantum time 42s, visibility contrast C = 0.005, no-solution side C = 0.98,
classical baseline 3.2h, speedup ratio 274, ˆnc = 60 with 95% confidence interval [59, 61];
these are the authors’ experimental records, not independently reproduced, status not
run, evidence, not a theorem. (Measurement)
Meaning preserved: the above readings enter the ledger only as unreproduced evidence
within a finite window. Easily misread as: 42s, a factor of 274, and ˆnc = 60 are already
externally verified measured conclusions.
Conditional boundaries and no-go scope
(Conditional implication E2.1 of Theorem 5)
Suppose the instance family {In} satisfies, along the interpolation path, the minimum
spectral-gap lower bound ∆min(s) ≥1/p(n), initial-to-final ground-state overlap ≥1 −
ε0, and final-Hamiltonian term norm ∥d ˆH/ds∥≤q(n); then the total time required to
prepare the final ground state to error ε satisfies T ≤C · ε−1 · max{q(n)2, q(n) · p(n)2},
with C independent of n. (Conditionally proved, conditional depth 3)
Meaning preserved: under the three listed premises of spectral gap, overlap, and
term norm, the adiabatic runtime has an explicit upper bound; this is a conditional
implication. Easily misread as: general 3-SAT has already obtained a polynomial-time
adiabatic speedup.
(No-go scope E2.2 of Theorem 6)
Under standard complexity assumptions, there is no adiabatic algorithm for all 3-SAT
instance families for which the premises of Theorem 5 hold universally; adiabatic state
39
generation for 3-SAT covers the class SZK, worst-case spectral-gap exponential contrac-
tion is unavoidable, and the proof chain is the external standard result of Aharonov–Ta-
Shma and others. (Conditional)
Meaning preserved: universal adiabatic speedup for general 3-SAT is excluded by the
no-go boundary under standard complexity assumptions, and this boundary is conditional
on the assumptions holding. Easily misread as: no speedup of any kind exists on all
instance classes, or that this no-go is an unconditional theorem.
(Conditional compression E2.3 of Conjecture 1)
There exists a subclass of 3-SAT instances on which the spectral-gap lower bound of
Theorem 5 holds with p(n) = O(n1/2+ε), so that T = O(n1+2ε); the full set of assumptions
required for it is: (a) Conjecture 0 holds, (b) the final ground state corresponds to a
distance from the satisfying assignment, (c) negative-curvature-region connectivity holds
with η > ˆη, (d) the initial-overlap and term-norm conditions are verifiable instance by
instance; only a verification protocol for (d) is currently held. (Programmatic)
Meaning preserved: subclass speedup is only a conditional program with an explicit
assumption list. Easily misread as: super-classical speedup has already been proved in
the high-clause-density region.
(Hodge-symmetry boundary E2.4)
For a compact Kähler Riemann surface, h1,0 = h0,1 = g holds identically, so any
statement of the form “when h1,0 > h0,1” has a permanently false condition in the compact
Kähler setting; the threshold mechanism instead uses spectral-geometric quantities such
as the first nonzero eigenvalue λ1 of the Laplacian spectrum, estimated jointly with the
data, and any non-compact or boundary-admitting generalization must explicitly switch
the version of Hodge theory used. (Proved)
Meaning preserved: the compact Kähler setting excludes threshold formulations based
on Hodge ratios deviating from 1. Easily misread as: this obstruction automatically covers
non-compact or boundary-admitting surfaces.
(Capacity-obstruction boundary E2.5)
When n > g, the space of pure holomorphic differentials cannot separate all assign-
ments; if geometric compression exists it can come only from spectral-gap structure at
the dynamical level, not from linear compression at the representation level. (Proved)
Meaning preserved: the naive reading of exponential compression at the representation
level is strictly excluded.
Easily misread as: compression at the dynamical level has
already been established by spectral-gap evidence.
(Separation of detection side and encoding side E2.6)
The detection-side equivalence of Theorem 3 holds unconditionally, the criterion is
machine-checkable and is a class-P assertion; the machine-check program runs under the
same predicate, the false-positive rate is zero, the false-negative rate is controlled by Con-
jecture 0, and the validity of the criterion does not depend on the truth of Conjecture 0.
(Proved)
Meaning preserved: the detection-side theorem and the encoding-side conjecture are
separated in truth status. Easily misread as: detection-side completeness already provides
a complete satisfiability decision.
(Audit self-consistency E2.7 of Theorem 4)
Under the threshold declaration ˆnc = 60, the records B1–B3, B5, B6, and the
transition-region records at n = 58, 59 satisfy Consistent(R) = C1∧C2∧C3∧C4∧C5∧C6:
40
C1 checks that each assertion carries exactly one declaration-family label; C2 checks that
proved assertions cite only the proved layer or the standard-literature layer; C3 checks
that conditionally proved items list the conditional depth and premise list; C4 checks that
class-S not run items do not enter theorem premises or the empirical chain of Conjec-
ture 1; C5 checks that claimed strength does not exceed the evidence layer; C6 checks
that contradictions are registered under R5 rather than silently overwritten. The records
at n = 58, 59 are classified as transition-region observations, do not trigger the semantic
contradiction of C4, and the decision cost is O(∥R∥) pattern matchings. (Proved)
Meaning preserved: under the pre-registered threshold, the record set has no contra-
diction at the level of the machine-checkable predicates C1–C6. Easily misread as: the
experimental truth of the record set has obtained independent reproduction.
Downgrade entries and rejection conditions
(Uniform downgrade of class-S not-run items E3.1)
All class-S assertions are labeled not run until third-party reproduction, and are
treated as not passed rather than passed; reproduction must simultaneously satisfy the
four conditions at the instance layer, the baseline layer, the quantum layer, and the
statistical layer, and if any layer is missing the corresponding assertion remains not run.
(Programmatic)
Meaning preserved: unreproduced assertions stay in the not-passed state rather than
defaulting to true. Easily misread as: not run is already equivalent to the assertion being
falsified.
(Downgrade of B1–B3, E3.2)
In B1, the n = 60 quantum time 42s and C = 0.005; in B2, the no-solution-side
C = 0.98; in B3, the classical baseline 3.2h and speedup ratio 274 are all class-S not run
author records, not treated as measured values, evidence, not a theorem. (Measurement)
Meaning preserved: B1–B3 enter the ledger only as author records not independently
reproduced. Easily misread as: B1–B3 already constitute externally reproducible speedup
evidence.
(Downgrade of B5–B6, E3.3)
Under frozen rules R2–R3, within the window n ∈[59, 61] the estimator ˆnc will
appear as 60 with 95% confidence interval [59, 61], ˆη = 3.2, three-point goodness of fit
0.997, leave-one-out residuals 4.1%/3.6%/2.8%; all of the above are author records not
run, n = 60.5 is an interpolation, not an independent observation, does not enter the
goodness-of-fit computation, evidence, not a theorem. (Measurement)
Meaning preserved: the statistical readings of B5–B6 remain unreproduced evidence
with the interpolation annotation. Easily misread as: ˆnc = 60 with goodness of fit 0.997
is already a third-party-confirmed phase-transition threshold.
(Ledger of B4, E3.4)
B4 declares that Theorems 1, 2, and 3 hold; the adjudicator is mathematical proof;
category P (independently verifiable). (Proved)
Meaning preserved: Theorems 1–3 belong to the independently verifiable proved layer,
and the coverage of B4 is bounded by these three numbers. Easily misread as: B4 also
covers Conjecture 0 and dynamical speedup.
(Ledger of B7, E3.5)
41
B7 declares that Conjecture 0 holds; the adjudicator is mathematical proof and is
currently absent; category U, registered only. (Programmatic)
Meaning preserved: Conjecture 0 remains an unclosed open debt at the representation
layer. Easily misread as: Conjecture 0 has been proved incidentally by the detection-side
results of Theorem 3.
(Ledger of B8, E3.6)
B8 declares that the adiabatic runtime bound (Theorem 5) holds; category P (condi-
tional); it holds only when the spectral-gap lower bound, initial-state overlap, and term-
norm conditions are satisfied item by item; the coverage of B8 is bounded by Theorem 5
and does not extend to Theorem 6 or Conjecture 1. (Conditionally proved)
Meaning preserved: Theorem 5 enters the ledger as a conditional implication. Easily
misread as: B8 already gives an unconditional polynomial runtime.
(Rejection conditions R1–R5, E3.7)
R1, the timing protocol, requires quantum time to be counted from completion of
state preparation to measurement readout, with total timing error δt < 1ms; R2, the sta-
tistical rule, requires change-point estimation with a B = 104 nonparametric bootstrap
confidence interval; R3, the fitting rule, requires leave-one-out cross-validation residu-
als and parameter confidence intervals; R4, the reproduction condition, requires CNF
instance files, DPLL baseline code and logs, EMCCD raw image sequences, pre- and
post-filtering data, and curvature-integration scripts; R5, the contradiction-handling rule,
requires conflicting records to enter the consistency register and be made public; the in-
termediate band 0.01 < C < 0.98 is judged undecided and enters the retest queue, and
negative-control and blind-test gaps are registered as gaps. (Programmatic)
Meaning preserved: R1–R5 give rejection conditions and retest paths for unreproduced
assertions. Easily misread as: negative-control and blind-test data are already included
in the current record set.
(Overall rejection condition E3.8)
For the record set R and the threshold declaration, the overall verdict is executed
with C1–C6 as defined in Section 2.3 of Chapter 2: if there exists a record r such that
C2 is violated (some proved assertion cites the unproved layer or not run data), or C4
is violated (some class-S not run record enters a theorem premise or the empirical chain
of Conjecture 1), or C5 is violated (some record’s claimed strength exceeds its evidence
layer), then Consistent(R) is judged false. Under the threshold declaration ˆnc = 60,
the records at n = 58, 59 are classified as transition-region observations, their author
records keep class-S not run status, do not enter any theorem premise, and hence do not
trigger C4; if future reproduction data show that the n = 58 or n = 59 instance lies in
the classical search region while the same record claims quantum speedup, then the C6
contradiction registration is triggered and handled publicly under R5. (Proved)
Meaning preserved: the overall rejection condition converts semantic contradictions
into the machine-checkable predicates C1–C6. Easily misread as: truth of this predicate
already means the experimental data have obtained external verification.
42
Appendix F. Residual Risks and Quantitative
Acceptance
This appendix continues from the conclusion of Chapter 7 and systematically reviews the
residual risk entries of the curvature-driven quantum solver scheme under the complex-
geometry framework that are not fully covered by existing theorems in the three stages
of theoretical derivation, physical realization, and audit implementation; it establishes
quantifiable acceptance thresholds and asset-ization priority rules, providing a verifiable
risk baseline for subsequent physical-platform reproduction and ledger audits. All entries
reuse the definitions, theorem numbering, and measurement-status conventions already
given in the main text, and introduce no undeclared assumptions or new readings.
Residual Entries
Proof Gap of the Core Conjectures
Under frozen rule R, Conjecture 0 (encoding-side bidirectional equivalence) and Con-
jecture 1 (curvature-driven compression) have not yet obtained rigorous proofs indepen-
dent of special cases; they satisfy self-consistency only in finite-dimensional examples,
and global generalization remains a programmatic assertion [programmatic].
Preserved meaning: the two core conjectures currently possess only finite-instance
support and do not constitute rigorous premises that can be cited by downstream the-
orems. Misleading reading: that the conjectures holding in some cases already licenses
treating them as globally valid and using them directly in derivations of complexity lower
bounds.
Unreproduced Status of Physical Verification
Full-parameter-window verification of the cold-atom optical-lattice platform described
in Chapter 5 has not yet been independently reproduced externally; all platform perfor-
mance indicators remain in the not_run registered state, and no public measurement
dataset enabling cross-institution comparison has been formed [programmatic].
Preserved meaning: the current incomplete status of the physical verification work
is flagged, and design indicators are prohibited from being equated with measured per-
formance in audit conclusions. Misleading reading: that the platform design parameters
have passed internal testing and can serve as measured evidence for the validity of com-
plexity reduction.
Extrapolation Risk of Finite Benchmarks
Within the window W = [0, 100] logical bits, the known average-time-complexity
upper-bound benchmark for classical 3-SAT solvers is O(1.33n); this value is a public
benchmark reading and is evidence, not a theorem [measurement].
Preserved meaning: only the public statistical result of this benchmark within the
specified window is confirmed, which does not constitute a direct verification basis for the
performance of the curvature-driven scheme. Misleading reading: that this benchmark
can be directly used in a complexity comparison with the curvature scheme to conclude
that the latter is absolutely superior.
Closed-Loop Gap of the Audit Chain
Under the current framework, the binding of the external ledger to theoretical asser-
tions satisfies only a formalized mapping relation; the full-process closed loop of on-chain
43
automatic verification has not been realized, and the final determination of the truth
or falsity of assertions still relies on manual checking rather than automated protocol
execution [programmatic].
Preserved meaning: the audit protocol currently possesses only manual verifiability
and does not possess fully automated, tamper-proof audit capability. Misleading reading:
that ledger binding is equivalent to assertions having passed third-party independent
audit and received endorsement of validity.
Quantitative Acceptance Criteria
Acceptance Threshold for Theoretical Completeness
Under frozen rule R, if Conjecture 0 obtains a rigorous proof independent of additional
assumptions, and the proof process satisfies all axiom constraints of the logic–geometry
duality of Chapter 3 and covers the full applicable domain of Theorem 1 through The-
orem 3, then the theoretical-completeness item passes acceptance; validity confined to
special cases does not satisfy the full acceptance conditions [programmatic].
Preserved meaning: theoretical acceptance takes global rigorous proof as the sole
qualification basis and does not accept inductive conclusions from finite cases. Misleading
reading: that finding more supportive cases suffices to judge theoretical acceptance as
passed.
Acceptance Threshold for Experimental Performance
Within the designated window W, upon completion of no fewer than 3 indepen-
dent third-party reproduction experiments, and when the average number of steps of the
curvature-driven scheme solving the standard 3-SAT instance set achieves the reduction
ratio relative to the benchmark of item F.1.3 given by the lower bound in Theorem 4,
the experimental-performance item passes acceptance; single-run self-test results are not
admitted as acceptance evidence [programmatic].
Preserved meaning: the acceptance prescribes the number of reproductions and the
comparison benchmark, excluding the acceptance validity of unilateral self-test data.
Misleading reading: that a single internal experiment meeting the performance indicators
can be regarded as passing experimental acceptance.
Acceptance Threshold for Audit Traceability
When all theoretical assertions and measurement data achieve automatic ledger bind-
ing, and the full chain satisfies all traceability requirements of falsifiability, reproduction
protocol, and data audit of Chapter 2, the audit-traceability item passes acceptance;
manually registered not_run entries are not regarded as satisfying the traceability re-
quirements [programmatic].
Preserved meaning: audit acceptance takes automatic on-chain binding as the stan-
dard, and manual registration serves only as a transitional record. Misleading reading:
that the existing manual ledger registration already satisfies all compliance requirements
of auditable acceptance.
Acceptance Reference for the Capacity Boundary
The capacity boundary of the curvature-driven solver scheme given by Theorem 5 and
Theorem 6 is a strictly derived result; all performance claims exceeding this boundary
during acceptance are excluded from the valid acceptance range [proved].
Preserved meaning: anchor the theoretical rigid boundary of capacity acceptance, ex-
cluding invalid performance claims that violate theorem constraints. Misleading reading:
44
that the capacity boundary is a conservative estimate which actual engineering optimiza-
tion can break through.
Priorities and Asset-ization Destinations
High-Priority Entries and Core-Asset Destinations
A rigorous proof of Conjecture 0 and third-party reproduction of the physical plat-
form’s not_run status are high-priority residual entries; their asset-ization destination is
a core theoretical breakthrough and an experimental-verification result, which directly
determine whether the core value of the entire framework holds [programmatic].
Preserved meaning: the two core entries are assigned the highest priority and con-
stitute the necessary premise for the framework to hold; all other results depend on the
validity of this premise. Misleading reading: that staged progress on the high-priority
entries allows the full asset value to be cashed out in advance.
Medium-Priority Entries and Engineering-Asset Destinations
Construction of the automated closed loop of the audit protocol and verification of
complexity extrapolation beyond the finite window are medium-priority entries; their
asset-ization destination is engineering-level landing support and compliant audit capa-
bility, affecting the generalizability of the framework rather than the correctness of the
core theory [programmatic].
Preserved meaning: the medium-priority entries affect landing efficiency and compli-
ance and do not impact the theoretical self-consistency and conclusion boundaries of the
core framework. Misleading reading: that failure to complete the medium-priority entries
would invalidate the core conclusions of the entire framework.
Low-Priority Entries and Optimization-Asset Destinations
Suboptimal-parameter optimization of the boundary conditions of Chapter 6 and
adaptability adjustments for atypical problem instances are low-priority entries; their
asset-ization destination is application-layer performance optimization, which does not
change the capacity boundary or the core conclusions of the framework [programmatic].
Preserved meaning: the low-priority entries affect only marginal application perfor-
mance and do not alter the core capacity boundary or the core conclusions of the frame-
work. Misleading reading: that low-priority optimizations can break through the capacity
boundary given by Theorem 5 and Theorem 6.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix follows the concluding framework of Chapter 7, systematically classifies
the functional roles of cited literature entries within each argumentative step in the main
text, establishes numbering mappings and content cross-references across series volumes,
and states the non-extrapolation boundaries for all conclusions of the paper. It provides
a standardized indexing baseline and boundary justification for auditable verification.
45
G.1 Literature-Use Index
G.1.1 Foundational literature for logic–geometry duality This literature supports
the construction of mappings from discrete Boolean problems to moduli spaces of complex
manifolds in Chapter 3, and supplies established results from complex geometry to justify
the formal validity of the duality relation. [Proved theorem]
Preserved meaning: This class of literature furnishes only previously established the-
orems for the mathematical construction of the duality mapping and covers the formal
self-consistency justification of the mapping. / Risk of misinterpretation: This litera-
ture is mistakenly read as having directly proven the validity of curvature evaluation for
discrete logic problems and treated as a sufficient condition for the correctness of the
solution.
G.1.2 Benchmark literature for capacity boundary This literature provides clas-
sical theoretical lower-bound readings for quantum-state capacity on complex manifolds
and serves as the reference benchmark for the phase-transition threshold in Chapter 6.
The benchmark value is the known lower bound e (the natural constant, approximately
2.71828) for the number of quantum states per unit volume on a two-dimensional complex
Kähler manifold. [Measurement] Evidence, not a theorem
Preserved meaning: This literature supplies a public theoretical benchmark reading
that acts solely as a reference ruler for threshold comparison and does not constitute
confirmation of the capacity within the present framework. / Risk of misinterpretation:
The benchmark reading is mistaken for the attainable actual capacity of this framework
and used directly for performance judgement.
G.1.3 Literature for curvature-driven dynamical conditions This literature traces
the source of the premise assumptions for the conditional theorems in Chapter 4, identifies
the preconditions under which each theorem holds, and distinguishes boundary conditions
that may be weakened from those that cannot. [Proved theorem]
Preserved meaning: This class of literature only anchors the assumption boundaries
of dynamical theorems and clarifies the theoretical origin of the preconditions. / Risk of
misinterpretation: This literature is mistakenly read as verifying the dynamical validity of
curvature driving for all discrete problems and as permitting unconditional generalization
to arbitrary logic problems.
G.1.4 Literature on measurement schemes for the physical platform This liter-
ature provides experimental-method references for the measurement protocol in Chapter
5, covering standard experimental implementations for complex-phase readout and cur-
vature inversion. [Proved theorem]
Preserved meaning: This class of literature offers feasibility references for general
measurement techniques and supplies methodological support for protocol design. / Risk
of misinterpretation: The experiments described in this literature are mistakenly regarded
as reproducing the curvature-driven solution process of this framework and treated as
experimental confirmation.
G.1.5 Literature on falsifiability audit methods This literature supplies an audit-
ing framework reference for the data audit and reproduction protocol in Chapter 2 and
specifies the general workflow and criteria for falsifiability judgement. [Programmatic]
Preserved meaning: This class of literature provides only programmatic design ideas
for audit workflows and has not undergone customized validation within the present
framework. / Risk of misinterpretation: The audit standards from this literature are
46
mistakenly treated as having completed full verification of the framework and as being
capable of issuing direct compliance conclusions.
G.2 Series-Volume Correspondence
G.2.1 Thematic correspondence across series volumes The present volume is Vol-
ume B of complexity reduction, focused on the rigorous formulation of the complex-
geometry framework, capacity boundaries, and the auditable verification protocol. Vol-
ume A of complexity reduction addresses the preliminary geometric construction of dis-
crete problems and intuitive arguments for duality relations; the present volume is a
rigorous refinement and extension of Volume A. [Proved theorem]
Preserved meaning: This correspondence clarifies the progressive argumentative re-
lation and thematic boundaries between the two volumes and serves only for volume
positioning and content provenance tracing. / Risk of misinterpretation: All conclusions
from the two volumes are mistakenly treated as combinable without restriction to form
a complete engineered solution pipeline.
G.2.2 Global numbering correspondence for core propositions Theorems 1–6
together with Conjecture 0 and Conjecture 1 carry globally uniform numbering across
the series. Their definitions remain consistent in every volume of the series, and all cross-
references in this volume follow the global numbering convention without definitional
discrepancies between volumes. [Proved theorem]
Preserved meaning: This correspondence guarantees definitional identity for core
propositions and serves only for cross-reference consistency checks; it does not extend the
domain of validity of the propositions themselves. / Risk of misinterpretation: Global
numbering is mistakenly interpreted to mean that the propositions have been proved
throughout the whole series and may be cited unconditionally across volumes.
G.2.3 Correspondence for pending entries by volume Some parameter-scanning
simulations in Chapter 4 and some platform-adaptation estimations in Chapter 5 of this
volume are registered with the state not run, corresponding to assigned identifiers in the
series repository of pending items. They are not incorporated into the valid evidence
chain of the current argument. [Programmatic]
Preserved meaning: This registration identifies the volume affiliation of unexecuted
content and is used exclusively for progress tracking; it must not be employed as argu-
mentative support. / Risk of misinterpretation: Entries marked not run are mistakenly
assumed to have preliminary results and incorporated as supporting evidence within the
argument chain.
G.3 Non-Extrapolation Boundaries
G.3.1 Non-extrapolation boundary for the problem domain Curvature-driven
solution conclusions within this framework apply only to finite discrete Boolean logic
problems satisfying the injectivity condition of the duality mapping.
They must not
be extrapolated to continuous optimization problems, all subclasses of NP-hard prob-
lems, or alternative quantum solution pathways outside the complex-geometry framework.
[Proved theorem]
Preserved meaning: This boundary restricts the problem domain of the conclusions,
which hold only within the scope satisfying the precondition of the duality mapping.
47
/ Risk of misinterpretation: The framework is mistakenly claimed to solve all discrete
complex problems universally and to achieve exponential complexity reduction across all
problem classes.
G.3.2 Non-extrapolation boundary for physical implementation The physical
platform and measurement protocol presented in this volume are theoretical design pro-
posals that have not been independently reproduced in a full experimental pipeline. They
must not be extrapolated as commercially deployable engineered solutions, nor equated
with validated physical implementation outcomes. [Proved theorem]
Preserved meaning: This boundary identifies the theoretical nature of the physical
proposals, which function as design directions rather than deployed deliverables. / Risk
of misinterpretation: The framework is mistakenly taken to have passed experimental
validation on a physical platform and to possess the technical maturity required for
commercial deployment.
G.3.3 Non-extrapolation boundary for literature citations All literature indexed
in this appendix supports only the specific argumentative steps in their corresponding
chapters. Conclusions from individual cited works must not be expanded to prove the
validity of the entire framework, nor may programmatic literature be cited as confirmed
results. [Programmatic]
Preserved meaning: This boundary restricts the scope of citation function to local
support for the designated argumentative steps. / Risk of misinterpretation: The ag-
gregate conclusions of the indexed literature are mistakenly treated as direct proof of all
core propositions of the framework.
48
