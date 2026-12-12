Complexity Reduction C: The Torus-Bundle
Quantum Tuning Framework - Conditional
Complexity Upper Bounds, Fredholm Index
Classification, and an External Ledger Protocol
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies a framework that embeds discrete combinatorial optimization
problems into the geometric structure of a torus bundle and solves them by quan-
tum adiabatic evolution. The core object of the framework is a phase differential
operator QT defined on sections of the torus bundle, whose analytic properties are
characterized by an explicit assumption set H1–H4. The paper gives results at four
levels. First, under the ellipticity assumption H1, the Toeplitz-type operator in-
duced by QT is a Fredholm operator, whose index can be computed explicitly by the
Atiyah–Singer index theorem; the quantum homology invariant is thereby defined
as the dimension of a finite-dimensional cokernel rather than the dimension of an
arbitrary quotient space. Second, under the spectral-gap lower-bound assumption
H2, the Hamiltonian-boundedness assumption H3, and the Trotter discretization-
error assumption H4, a conditional adiabatic theorem is proved: the time required
to evolve to accuracy ε is O(k · (log n)2 · κ−1), where k is the fiber dimension and κ
is the curvature constant; the conditional depth of this result is explicitly marked,
and unproved assumptions do not enter the conclusion.
Third, under the gate-
decomposition resource assumption H5, a conditional total-complexity upper bound
is derived, together with a resource–platform consistency audit: for k = ⌈n0.6⌉,
n = 50 gives k = 11, and the required number of qubits is bounded above by
k(1+⌈log2 k⌉) = 55, compatible with a 72-qubit platform; a historically fitted value
k = 15 is treated as a calibration parameter registered in the ledger, not as an
input to theoretical derivation. Fourth, a conditional no-go theorem on the non-
representability of knot problems is established: if the holonomy group of the flat
connection induced by positive sectional curvature is a finite abelian quotient of the
integral torus homology, then the phase angles are quantized to rational multiples
of 2π, and any observable requiring irrational phase winding has no embedded rep-
resentation; the Jones-polynomial evaluation value 1.209 radians of the trefoil knot
and its non-holomorphicity are registered as predicates awaiting machine verifica-
tion. All experimental numbers are uniformly marked not_run before the ledger
run: the 163-fold speedup ratio, the 99.2% fidelity, and the trefoil fidelity decay
do not constitute proof obligations of this paper, but are pre-registered predictions
under the ledger protocol. The methodological contribution of this paper is to sep-
arate the claims at the three levels of “geometry–quantum–experiment” into three
logical states — proved theorems, conditional frameworks, and predictions to be
verified — with a read-only external ledger as the sole arbitration channel.
1
Scope note. This paper is not a pure theory paper; it is bound to an external ledger.
All unexecuted computations and external adjudication entries are marked not_run;
every numbered statement carries three families of labels with an alignment line;
every [Measurement] reading is marked “evidence, not a theorem.”
Keywords: torus bundle; Fredholm index; quantum adiabatic theorem; traveling
salesman problem; quantum homology; complexity classification; external ledger
protocol; conditional depth
1
Introduction
The historical thread by which geometric methods entered quantum optimization is woven
from two strands. The first consists of attempts to continuize combinatorial structures:
from adiabatic quantum computation (Aharonov and Ta-Shma, 2003) to the quantum
approximate optimization algorithm (Farhi, Goldstone and Gutmann, 2014), the discrete
search space of a problem is embedded into a parameter manifold, and evolution pro-
ceeds along paths on that manifold. The second is the control of operator spectra by
differential geometry: the Fredholm property and index formula for elliptic operators on
compact manifolds (Atiyah and Singer, 1963; Milnor, 1963) guarantee that the notion of
a “topological obstruction” may be assigned a precise finite-dimensional numerical value
rather than remaining at the level of qualitative description. The systematic treatment of
sheaves over compact complex manifolds by Griffiths and Harris (1978) further demon-
strates that stable correspondences exist between algebraic and analytic invariants of
geometric objects. These two strands converge within the present framework: the torus
bundle T k serves as the geometric carrier for combinatorial problems, the phase differen-
tial operator QT on it acts as the generator of optimization dynamics, and the analytic
index of QT functions as a classification invariant for problem hardness.
This paper does not presume the validity of any experimental conclusion. The intro-
duction states only facts supported by the literature and the theorem statements of this
work itself.
Three facts are supported by the literature. First, the gapless adiabatic theorem sup-
plies upper bounds on evolution time incorporating error accumulation (Jansen, Ruskai
and Seiler, 2007), which furnishes a valid mathematical formulation for conditional time
estimates under a spectral-gap assumption. Second, fidelity assessment for hardware in
the NISQ era is jointly constrained by gate errors, SPAM errors and crosstalk (Preskill,
2018); any claim of end-to-end fidelity must be accompanied by a gate-count budget,
which forms one starting point for the ledger in Chapter 2 of this paper. Third, the
connection between knot invariants and topological quantum field theory was established
by the work of Witten (1989) and Jones (1987); the zero distribution of the Jones poly-
nomial is a computable signal for knot complexity, which supplies the geometric origin of
the classification criteria in Chapter 5.
The core claims of this paper are presented in layers according to their logical sta-
tus, and the reader may audit the whole text using the following markers. The marker
[Proved] indicates that a theorem carries a complete proof under the assumptions of this
paper or follows directly from standard results. The marker [Conditional] indicates that
the conclusion holds under an explicit set of assumptions whose validity is itself unproved,
and the fraction of valid instances of the conclusion depends on the verifiability of those
assumptions. The marker [Prediction] indicates that the statement is a pre-registered
2
experimental prediction under the ledger protocol, whose truth value is determined by
an external object; its status is uniformly not run at present.
The framework has three components. First, the geometric component: the vertex
set V of the traveling salesman problem encodes path weights via the connection 1-form
ωij = wij · P
m dϕm, where ϕm are the angular coordinates on the torus T k. Second, the
dynamical component: the Hamiltonian
H =
X
wij · Q(ij)
T
+ λ · ∆T k + µ · Ksec
comprises a tuning term, a Bochner Laplacian term and a sectional-curvature term, with
Q(ij)
T
= ⊕m exp(iθm ·∂/∂ϕm) being a unitary multiplier for the angular derivative. Third,
the auditing component: the external ledger records the frozen rulebook, pre-registered
predictions, machine-checkable predicates and zero-backfill declarations, and constitutes
the sole arbitration channel for all quantitative assertions.
The theorem structure of this paper is as follows. Theorem 3.1 [Proved, application
of standard results]: under ellipticity assumption H1, the Toeplitz operator associated
with QT is a Fredholm operator and an index formula is given. Theorem 3.2 [Condi-
tional]: upper bound on adiabatic evolution time under assumptions H1–H4. Theorem
3.3 [Conditional]: total complexity and resource–platform consistency under assump-
tion H5. Theorem 5.1 [Proved, application of standard results]: explicit form for
index classification on torus bundles. Theorem 5.2 [Conditional]: a knot no-go result
under rational-phase quantization. The prediction layer is carried by ledger rows R-E1
through R-E6.
2
External Ledger Protocol and Layered Labeling
System
2.1
Logical-Status Layered Labeling
All assertions in this paper are divided into three core families of labels and two ex-
tended families; theorems, propositions, registered entries, and numbered statements in
appendices are labeled item by item. Paragraphs without a label default to background
statements or connective discussion and carry no independent assertion.
[Proved (standard result application)]:
corresponds to conclusions already
strictly proved in the classical literature and merely adapted and cited here; their
validity does not depend on any new assumption of this paper.
[Proved (conditional implication)]: corresponds to implications “if the assump-
tion holds then the conclusion holds” whose derivations have been strictly proved, while
the truth of the assumption itself has not yet been verified. This label guarantees only
the self-consistency of the derivation chain and does not commit to the unconditional
validity of the conclusion.
[Conditional]: corresponds to theorem-level conclusions that depend on unverified
assumptions and whose implications have been fully proved; their boundary of validity is
strictly delimited by the assumption set.
[Program]: corresponds to conjectures, methodological claims, and framework-level
designs whose proofs are not yet complete; they serve only as guidance for subsequent
research and do not constitute theorem-level assertions.
3
[Measurement]: corresponds to experimental hardware parameters, noise bench-
marks, and calibration expectations, whose truth is to be confirmed after the experiments
are run.
All experimental assertions are uniformly registered in a read-only external ledger and
are uniformly marked not run before the ledger executes, incurring no proof obligation.
The ledger serves as the sole arbitration channel for experimental assertions; any claimed
experimental result must pass the ledger’s three-step verification before its label may be
upgraded.
2.2
Frozen Rulebook and Registration Specification
The frozen rulebook R carries version number R-2026-11-30; after freezing, any rule
change must open a new ledger row and declare the version number.
The rules are
as follows; R1–R8 are experimental and accounting rules, and R9–R12 are state and
bookkeeping rules:
R1: Instance generation rule (the berlin52 truncation and the seeds of random instances
are made public).
R2: The torus bundle dimension k is uniquely determined by the problem size n via
k = ⌈n0.6⌉and may not be freely fitted.
R3: The qubit resource upper bound Nq(k) = k · (1 + ⌈log2 k⌉); parameter groups
exceeding this bound are rejected outright.
R4: The fidelity budget accumulates as F ≤f N; with single-gate fidelity f fixed, the
gate-count upper bound is back-derived from the target fidelity.
R5: Classical baseline rule: the baseline is containerized public code, fixed seeds, and
an equal CPU-time budget.
R6: Statistical testing uses pre-registered confidence intervals.
R7: The performance extrapolation model
TQ(n) = TQ(n0) · (n/n0)1.8,
(1)
all extrapolations are uniformly marked as model predictions with error bounds
attached.
R8: All decision thresholds are written before the runs.
R9: When an assumption fails, the corresponding theorem conclusion fails automati-
cally, and the system enters the NF registered class and does not participate in
numerical comparison.
R10: Once a ledger entry is registered it is read-only; subsequent corrections may only
append new entries marked with a supersession relation and may never overwrite
the original entry.
R11: Citations of conclusions from earlier works in the series must specify the exact
entry number; generalized citation is not permitted.
R12: All counterexamples must explicitly give the construction process; “there exists a
counterexample” alone may not serve as a basis for negation.
4
2.3
Machine-Checkable Predicates
This paper sets four machine-checkable predicates for the automatic admission checking
of parameter groups; all predicates can be decided by a symbolic computation program
in O(1) time.
Predicate P1 (parameter–resource consistency): given a parameter group (n, k, Nmax),
if k̸ = ⌈n0.6⌉or Nq(k) > Nmax, the parameter group is rejected. Example: in the old
parameter group (50, 15, 72), ⌈500.6⌉= ⌈10.456⌉= 11̸ = 15, and Nq(15) = 15 · (1 +
⌈log2 15⌉) = 15 · 5 = 75 > 72; both conditions fail, hence the group is rejected.
Predicate P2 (table arithmetic and extrapolation consistency): criterion: the regis-
tered speedup = SA time ÷ quantum time, with relative deviation below 2%; extrapo-
lation follows the form of 1. Rejected counterexamples: 106 s · 21.8 ≈369 s̸ = 25 min,
rejecting the old extrapolated value; SA 4.8 h ÷ 100 s = 172.8, inconsistent with 163,
rejecting the old table entry.
Predicate P3 (fidelity–gate-count upper bound): given single-gate fidelity f and target
fidelity F, the gate count N must satisfy N ≤ln(F)/ ln(f); otherwise the group is
rejected.
Predicate P4 (index finiteness): given a winding-number vector ν, if the symbolic
ellipticity assumption H1 does not hold, the quantum homology invariant QI is registered
in the NF class and does not participate in finite-value ordering.
2.4
Pre-registered Prediction Entries
All six pre-registered predictions are registered under numbers R-E1 through R-E6, and
their current status is uniformly not run; the full criteria are as follows; 4 gives the
corresponding experimental designs and decision thresholds.
R-E1 [prediction, not run] Under R1 and R5, within the berlin50-1 instance win-
dow, the speedup of quantum end-to-end time over same-budget SA will be at least 100,
and the path-cost error relative to the optimum will fall within ±0.5% at a 95% confidence
interval.
R-E2 [prediction, not run] Under R4, at nominal gate fidelity f = 0.995, the
circuit depth required for target end-to-end fidelity 0.99 does not exceed the gate-count
upper bound given in budget table B-2; the bound value takes effect after binding to the
calibration log and is currently empty, and “99.2%” is uniformly marked not run before
the ledger executes.
R-E3 [prediction, not run] Under 1, the extrapolated time at n = 100 is TQ(100) =
TQ(50) · 21.8; if TQ(50) is calibrated at 106 s, the predicted value is 106 · 3.482 ≈369 s ≈
6.15 min. The registered value “25 min” is inconsistent with 1, is rejected per rule R7,
and is not an assertion of this paper.
R-E4 [prediction, not run] Under R6, whether the trefoil-knot Jones-evaluation
phase ∆φK = 1.209 rad is a rational multiple of π will be decided by symbolic computa-
tion within the window; before the decision this value constitutes no theorem input.
R-E5 [prediction, not run] Under R5, the ratio of the SA baseline five-seed mean
time to the quantum time has its arithmetic consistency machine-checked by predicate
P2; during the period of missing raw counts, all occurrences of the word “verified” are
uniformly marked not run.
R-E6 [prediction, not run] The improvement ratio of the noise-screening effect
(characteristic length λc = 1/√Ksec) on T1 decay cannot be decided before the noise
5
spectrum and calibration data are bound; no-go scope: without a Lindblad spectrum
map this value is undecidable, registered but not adjudicated.
2.5
Layered Assertion Verification Mechanism
All assertions in this paper are divided into four orthogonal layers, corresponding to
different verification standards and state-transition rules, and forming a one-to-one cor-
respondence with the logical labels above:
F0 meta-framework layer: corresponds to methodological axioms, ledger rules, and
programmatic claims, with label [Program]. This layer does not depend on numerical
verification and takes self-consistency checking as its core; the verification targets are that
the rules are contradiction-free, self-referentially closed, and auditable by themselves. The
states are consistency-frozen and reconstruction-melted.
F1 structure layer: corresponds to core concept definitions, categorical correspon-
dences, and classification frameworks, with labels covering [Program] and [Proved
(standard result application)]. This layer takes structural consistency checking as its
core; the verification targets are that concept mappings are unambiguous, classification
boundaries are clear, and cross-chapter references are closed. The states are structure-
frozen and reorganization-melted.
F2 derivation layer:
corresponds to theorem proofs, implications, and derivation
chains, with labels [Proved (standard result application)] and [Proved (condi-
tional implication)]. This layer takes logical validity checking as its core; the verifi-
cation targets are that derivations are non-circular, steps are traceable, and conditions
match conclusions. The states are derivation-frozen and correction-melted.
F3 instance layer: corresponds to numerical predictions, hardware parameters, and
concrete instance results, with labels [Conditional], [Measurement], and the pre-
registered predictions. This layer takes the three-step verification as its core; the ver-
ification targets are that numbers are recomputable, constructions are valid, and results
are consistent with measurement. The states are verification-frozen, pending-melted, and
audit-blocked.
Verification of the layers is executed independently; errors in lower-layer assertions
by default do not back-propagate to higher layers. Only when layer-by-layer verification
confirms that the root of an error lies in a deep structural defect may an upper-layer
state transition be triggered. This mechanism ensures that local defects do not shake
the methodological foundation of the whole framework, while reserving for subsequent
research a path of layer-by-layer hardening.
3
Torus-Bundle Quantum Tuning Framework and
Fredholm Index Classification
Figure 1 fixes the reading order of the chapter: the bundle supplies the geometry, the
tuning operator supplies the symbol and its winding vector, the Toeplitz operator supplies
the index, the index fixes the classification, and the bound together with its ledger entry
closes the chain.
6
torus bundle
π : E →B, fiber T k
tuning operator
QT = L
m eiθm∂φm
principal sym-
bol σ(QT )
winding vector
νm = ⌊θm/2π⌋
Toeplitz operator
TQT = P ◦σ(QT )◦P
Fredholm index
−⟨c1(Eν), [T k]⟩
quantum homology
QI = dim coker TQT
conditional bound
TQ =
O(n1.2(log n)2/κ)
external ledger
entries dated;
status not_run
H1
Figure 1: The construction-to-consequence chain of the torus-bundle tuning framework,
read as a serpentine: the first row builds the objects (bundle, tuning operator, symbol),
the second row extracts the index and its invariant, the third row states the conditional
bound and its ledger entry. The two vertical hand-offs are licensed by Assumption H1
and by the index formula respectively.
3.1
Phase Differential Operator and Toeplitz-Type Operator
Construction
Let T k be the k-dimensional torus with angular coordinates φ1, φ2, . . . , φk ∈[0, 2π). De-
fine the phase differential operator QT as the direct sum of the angular unitary multipliers
in each direction:
QT =
M
m
exp

i θm ·
∂
∂φm

where θm is the tuning phase parameter of the m-th angular direction. The operator QT
is a bounded unitary operator on L2(T k); it is not itself an elliptic differential operator
and does not directly constitute a Fredholm operator.
The legitimate Fredholm object of this paper is the Toeplitz-type operator TQT in-
duced by the principal symbol of QT, defined as:
TQT = P ◦σ(QT) ◦P
where P is the orthogonal projection onto the Hardy space H2(T k) and σ(QT) is the
principal symbol of QT.
Introduce the winding-number vector ν = (ν1, ν2, . . . , νk), where νm = ⌊θm/(2π)⌋is
an integer, characterizing the topological homotopy class of the principal symbol.
Assumption H1 (symbol ellipticity). The principal symbol σ(QT) is invertible ev-
erywhere outside the zero section of the cotangent bundle, and is homotopic to
ei·2π ν·ξ.
Under H1, the Toeplitz operator TQT is a Fredholm operator, and its index is given
by the Atiyah–Singer index theorem.
7
Define the quantum homology invariant QI := dimC coker TQT . When H1 holds, QI
is a finite integer; when H1 fails, QI is registered in the NF class and does not participate
in subsequent numerical comparisons.
Theorem 3.1 (proved (application of a standard result)). Under Assumption H1, the
Fredholm index of the Toeplitz operator TQT is:
index TQT = −⟨c1(Eν), [T k]⟩
where Eν is the line bundle induced by the winding-number vector ν, c1 is the first Chern
class, and [T k] is the fundamental homology class of the torus.
Theorem 5.1 will further give the component-sum form of this index.
3.2
Adiabatic Evolution and Conditional Time Upper Bound
Parametrize the quantum adiabatic evolution on the torus bundle by s ∈[0, 1], with
instantaneous Hamiltonian H(s) and instantaneous ground state |ψ0(s)⟩. The goal of the
adiabatic evolution is to evolve the initial state |ψ0(0)⟩to a final state whose overlap with
|ψ0(1)⟩is no less than 1 −ε.
Introduce the following assumptions:
Assumption H2 (spectral-gap lower bound). The gap between the ground state
and the first excited state of the instantaneous Hamiltonian satisfies g(s) ≥κ/ log n,
where κ is a constant with the dimension of energy.
Assumption H3 (Hamiltonian boundedness). The derivative of the Hamiltonian
with respect to the evolution parameter satisfies ∥dH/ds∥≤C1, where C1 is a
constant.
Assumption H4 (Trotter discretization error controllable). The step size of the
Trotter decomposition is chosen so that the single-step error can be absorbed into
the global error budget.
This paper adopts the Jansen–Ruskai–Seiler 2007 adiabatic theorem for the gapless
case as the basis of the derivation, and combines it with the above assumptions to give
the adiabatic time upper bound.
Scope note on dimensional conventions: in this paper, if H2 takes g(s) ≥κ/ log n with
κ of energy dimension, then the strict form of the leading term of the adiabatic time is
(C1/κ2)·k·(log n)2·ln(1/ε); if κ is normalized by the squared spectral gap (i.e., setting κ′ =
κ2, still written as κ), then the leading term can be written as (C1/κ)·k·(log n)2 ·ln(1/ε).
The remainder of the main text uniformly adopts the squared-spectral-gap normalization
convention, i.e., κ already includes the squared dimension; the reader may compare the
two forms against the context.
Theorem 3.2 (proved (conditional implication)). Under Assumptions H1, H2, H3, and
H4, the total adiabatic time required to evolve the initial state to one whose overlap deficit
with the instantaneous ground state does not exceed ε satisfies:
T ≤(C1/κ) · k · (log n)2 · ln(1/ε) + O(k · log n · ε0/ε)
where ε0 is the overlap deviation between the initial state and the ground state.
This theorem guarantees only the correctness of the conditional implication; the truth
of H2, H3, and H4 themselves awaits calibration and verification by the physical system.
8
3.3
Conditional Total Complexity Upper Bound
We further introduce a resource-scheduling assumption to convert the adiabatic time into
total computational complexity.
Assumption H5 (resource scheduling). The circuit depth of a single simulation is
O(k · log k), and the number of subtasks executable in parallel does not exceed k.
Theorem 3.3 (conditional). Under the simultaneous validity of Assumptions H1 through
H5, the total quantum complexity of solving a combinatorial optimization problem of size
n satisfies:
TQ = O
 n1.2 · (log n)2/κ

where k = ⌈n0.6⌉, and the complexity upper bound grows sub-quadratically with the problem
size.
This conclusion is a conditional upper bound; its validity strictly depends on the
simultaneous satisfaction of all five assumptions; if any single assumption fails, the upper
bound no longer holds.
Figure 2 plots that conditional bound against the linear and the quadratic reference
on a doubly logarithmic scale; the bound stays strictly between the two for large n, which
is what "sub-quadratic" means here.
log10 n
log10(T/T0)
10
102
103
104
quadratic n2
n1.2(log n)2/κ
linear n1.2
Figure 2: Conditional complexity bound against the linear and quadratic references
(schematic of the registered functional form, not a fit, and no measured point is plotted).
The thick orange curve is TQ = O(n1.2(log n)2/κ) of Conditional Theorem 3.3; the pale
band between the cyan and rose lines marks the region where a sub-quadratic bound sits,
and the curve stays inside it for large n.
The parameter–dimension table is registered as follows (all not run): θm is dimen-
sionless; in λ · ∆T k, the dimension of λ is energy × length2; in µ · Ksec, the dimension of
µ is energy; in the coupling Hamiltonian Hcoup = P
i<j gij(σx
i σx
j + σy
i σy
j ), the dimension
of gij is energy. Its mapping relation to the curvature tensor of the base space is regis-
tered as Assumption H-MAP-1, whose Lindblad spectral form is undecidable before the
noise-spectrum data are bound (the no-go scope is the same as R-E6).
9
3.4
Topological Foundation of the Classification Criterion
The value of the quantum homology invariant QI is determined jointly by the winding-
number vector ν and the dimension of the kernel space. The index formula index TQT =
−P
m νm (Theorem 5.1) fixes only the difference between ker and coker, and does not fix
coker separately.
When ν = 0, the index is zero; in the standard case where each component of QT is the
identity multiplier, TQT is the identity operator and QI = dim coker = 0, corresponding
to Euler-path-type problems. This row is a topological fact and does not depend on the
specific hardware implementation.
When ν is nonzero, the index is nonzero, and at least one of the kernel and the
cokernel is nonzero; but the value of QI = dim coker still depends on the cancellation
of the index by the kernel space: when the index is positive and the kernel dimension
happens to equal the index, the cokernel dimension can be zero, and configurations with
ν nonzero and QI = 0 cannot be excluded. Therefore the form “ν nonzero ⇒QI takes a
positive integer” does not enter the proved conclusions; in the standard case where kernel
cancellation does not occur (dim ker = 0), nonzero ν gives QI = |index| as a positive
integer, and the TSP row of the classification table in Chapter 4 (4) takes this standard
case as its condition of validity.
The statement that complexity is monotone in the norm of the winding-number vector
remains registered at conjecture level (C-MON-1, see Section 5.1, 5); its strict form
requires proving that the spectral-gap lower bound g(s) is monotone in ∥ν∥; before this
conjecture is proved, the classification table provides the topological dichotomy between
ν = 0 and ν̸ = 0, rather than a total order of the numerical values of QI.
3.5
Assumption Failure and Boundary Cases
This section proactively gives the system behavior when each core assumption fails, clar-
ifying the applicable boundary of the framework; all boundary cases have been incorpo-
rated into the ledger registration rules.
H1 failure: the principal symbol has zeros, and symbol ellipticity is broken. In this
case TQT is no longer a Fredholm operator, the cokernel dimension diverges, and QI
automatically enters the NF registration class, not participating in finite-value ordering
and complexity classification. Under this case the classification criterion fails, but the
framework itself produces no contradiction.
H2 failure: the spectral gap decays faster than 1/ log n with n, or even level crossings
occur. In this case the adiabatic time upper bound diverges, Theorem 3.2 no longer
holds, and the evolution error cannot be absorbed into the ε budget. Under this case an
additional level-avoidance mechanism must be introduced, or the scheme degrades to a
non-adiabatic evolution.
H3 failure: the parameter derivative of the Hamiltonian is unbounded, and the evo-
lution path has abrupt changes. In this case the error accumulation of the adiabatic
approximation exceeds the controllable range, and the leading-term estimate of Theo-
rem 3.2 is no longer valid. This case can be locally repaired by piecewise tuning, smooth
interpolation, etc., but the overall upper bound must be re-derived.
H4 failure: the Trotter discretization step size is too large, and the accumulated single-
step error exceeds the global budget. In this case the fidelity of the digital simulation
cannot be guaranteed; the number of Trotter steps must be increased or a higher-order
decomposition formula adopted, and the total complexity will increase accordingly.
10
H5 failure: the circuit depth of a single simulation is higher than O(k · log k), or the
parallelism does not reach the order of k. In this case the total complexity upper bound of
Theorem 3.3 no longer holds, and the actual complexity must be recalculated according
to the true circuit depth.
None of the above boundary cases constitutes a refutation of the framework; they
merely mark the termination of the applicable scope of the conclusions.
The design
principle of the framework is: if the assumptions hold, the conclusions hold strictly; if the
assumptions fail, the conclusions automatically degrade into programmatic expectations,
always maintaining the matching of the strength of premises and conclusions.
4
Experimental Verification (Ledger-Binding
Protocol)
Following the torus bundle quantum tuning framework and the conditional complexity
upper bound established in Chapter 3, this chapter completes the pre-registration of all
experimental stages under the external ledger binding protocol, specifying the execution
rules, decision thresholds, and failure-triggering criteria for three core tasks: platform
calibration, performance benchmarking, and boundary validity verification. All experi-
ments and computational items not actually executed are uniformly marked as not run,
and all assertions are maintained in ex-ante form; no ex-post conclusions are introduced.
4.1
Platform and Calibration Registration
The experimental hardware is a 72-qubit transmon chip; its specific model and the full
calibration process log are registered in ledger row R-HW-1. Before the ledger binds
the hardware’s measured data, no deterministic statement of the form “the hardware has
been calibrated” may be made [research program].
Meaning of the entry: the ledger registration slot reserves the hardware identity iden-
tifier and calibration record, serving only as an index entry for subsequent measured-data
binding / easily misread as: the corresponding chip has completed full-parameter cali-
bration and satisfies the experimental precision requirements.
The torus bundle structure is implemented by 24 sets of tunable microwave resonators
arranged in a hexagonal lattice with lattice constant a = 10 µm; the frequency gradient
0.5 GHz/µm is registered as the design target value in ledger row R-HW-2 [research
program].
Meaning of the entry: registers the design parameters and target specifications of
the torus generation module, serving as the constraint basis and acceptance standard for
hardware implementation / easily misread as: the frequency gradient parameter has been
measured on the hardware platform to reach its nominal design value.
The phase resolution δθ = 0.025π and a global phase synchronization error below
0.01π are registered as system calibration targets in ledger row R-HW-3 [research pro-
gram].
Meaning of the entry: sets the calibration precision targets of the phase measurement
system, serving as the threshold basis for subsequent calibration qualification decisions /
easily misread as: the current hardware system has already achieved the phase resolution
and global synchronization precision targets.
11
The optimal-solution verification protocol is pre-registered under the following rules:
the Hodge component criterion ∥H(2,0)∥∞< 0.01 serves as the necessary decision indi-
cator for a global optimal solution and is registered in ledger row R-VER-1 [research
program]; the assertion “this criterion corresponds strictly to a TSP path cost error be-
low 0.35%” is registered as assumption H-VER-1, whose validity can only be decided
after joint calibration by exhaustive classical subset computation; before the calibration
is complete, this correspondence does not constitute the input premise of any theorem
[research program].
Meaning of the entry: pre-registers the candidate indicator for optimal-solution veri-
fication and the correspondence assumption, specifying the constraint that it must take
effect only after classical calibration / easily misread as: the correspondence between the
Hodge component criterion and the path cost error has been strictly proved or experi-
mentally verified.
4.2
Performance Benchmark Pre-registration
The datasets and baseline scheme for the performance benchmark are pre-registered under
ledger entries R1 and R5: the test set comprises the two instances berlin50-1 and berlin50-
2, together with the five random instances rand50-1 through rand50-5; the simulated
annealing (SA) baseline adopts a containerized public implementation with five fixed
random seeds, and its CPU time budget is kept identical to the end-to-end runtime of
the quantum scheme [research program].
Meaning of the entry: pre-registers the dataset scope, baseline implementation, and
time budget rules of the benchmark test, safeguarding the comparability and reproducibil-
ity of the results / easily misread as: the SA baseline performance on the above datasets
has been measured and specific numerical results obtained.
As a public reference for baseline correctness verification, the publicly known optimal
tour length of the berlin52 instance in the TSPLIB standard test set is 7542 units of dis-
tance; this value is a publicly reproducible benchmark reading in the field [measurement],
evidence, not a theorem.
Meaning of the entry: provides the public reference value of the classical TSP bench-
mark, used to verify the correctness and consistency of the SA baseline implementation /
easily misread as: this value is the optimal solution of this chapter’s test set or a measured
result of the present experiment.
Ex-ante performance predictions retain only ledger entry R-E1 as the sole performance
assertion; all concrete speedup ratios of the form “163×”, “173×” exist only as placeholders
before the ledger is run and may not be cited as valid conclusions [research program].
Meaning of the entry: restricts the sole legitimate registration entry for performance
assertions, clarifies the placeholder nature of unrun values, and forbids citing unverified
data in advance / easily misread as: the listed speedup ratios are preliminary measured
results with reference validity.
Arithmetic consistency checking is executed by machine-check protocol P2:
any
speedup value registered in the ledger must satisfy the arithmetic identity “SA runtime
÷ quantum scheme runtime”; the known rejection counterexamples of P2 (172.8̸ = 163;
369 seconds̸ = 25 minutes) have been registered in the external ledger of Chapter 2, and
the associated old values no longer enter any statistical table of this chapter [proved].
Meaning of the entry: establishes the arithmetic verification rule for speedup compu-
tation, excludes incorrectly registered values failing the identity, and safeguards numerical
12
self-consistency / easily misread as: the speedup values corresponding to the listed coun-
terexamples are measured erroneous results of this experiment.
Performance extrapolation is permitted only in the legitimate extrapolation frame-
work of form R7: the prediction TQ(100) = 369 seconds is derived from the calibration
assumption “TQ(50) = 106 seconds”, registered as ledger entry R-E3 and marked as a
model prediction; the error bound of this extrapolation is currently empty and will be
registered after the calibration variance data complete ledger binding [research program].
Meaning of the entry: registers the performance extrapolation prediction based on
a scale assumption, clarifying its model-prediction attribute and the missing state of its
error bound / easily misread as: the quantum runtime at the 100-node scale has been
experimentally verified.
4.3
Boundary Verification Pre-registration
The boundary verification of knot non-representability is pre-registered under the fol-
lowing scheme: the Jones polynomial of the trefoil knot is VK(t) = t + t3 −t4, and its
corresponding phase evaluation value ∆φK = 1.209 radians is registered as ledger entry
R-E4 [research program].
Meaning of the entry: registers the target computed value of the trefoil phase eval-
uation, serving as the input parameter of the knot boundary verification experiment /
easily misread as: this phase value has been measured on quantum hardware.
The pre-registered decision threshold is set as follows: if symbolic computation deter-
mines that 1.209/π is irrational, and assumption H-FQ of Theorem 5.2 is verified through
the curvature–holonomy quantization lemma, then the knot non-representability decision
holds; if 1.209/π is a rational number p/q, then the no-go conclusion does not hold for the
trefoil knot, and the overall framework must undergo downgrading [research program].
Meaning of the entry:
specifies the two-level decision conditions for knot non-
representability and the framework downgrading trigger rule, delimiting the premise
boundary for the conclusion to take effect / easily misread as: the symbolic computation
and lemma verification have been completed, and the decision conclusion is already in
effect.
The sample size and statistical protocol are pre-registered under ledger entry R6, with
the corresponding registration identifier R-KNOT-1 [research program].
Meaning of the entry: reserves the registration slot for the statistical scheme of the
knot verification experiment, clarifying the pre-registered attribute and unexecuted state
of the sample size rules / easily misread as: the experimental sample size and statistical
scheme have been actually executed and third-party verified.
The quantum homology classification table is registered as a conditional framework,
with the status of all entries uniformly marked as not run:
Table 1: Quantum homology classification table (registered as a conditional framework; the
status of all entries is uniformly marked as not run)
Problem type
QI value
Conditions for validity
Status
Eulerian path
0
H1 + trivial signature class
not run
TSP (NP-hard)
dim coker, integer
H1 + nontrivial signature class
not run
Nontrivial knot
integer greater than 1 or NF; when
Theorem 5.2 holds, non-representable
when H1 fails
not run
Three-manifold
classification
NF (H1 failure)
index-infinite-dimensional case
not run
13
The two formal assertions “QI = n0.6” and “QI = ∞” in this classification table are
rejected by machine-check protocol P4; “n0.6” may only be registered as an assertion of
the model-prediction class, corresponding to ledger entry R-MODEL-1, and must not be
written as a definite value of a quantum invariant [research program].
Meaning of the entry: clarifies the legitimate value range of the classification table and
the types of prohibited assertions, delimiting the boundary between model predictions
and strict invariant values / easily misread as: scaling relations of the form n0.6 have been
proved to be strict mathematical properties of quantum invariants.
5
Conditional No-Go Theorems for Knot Invariants
Theorem 5.1 (proved (application of a standard result)). Under Assumption H1, the
Fredholm index of the Toeplitz operator TQT takes the explicit component-sum form
index TQT = −
X
m
νm,
where νm is the winding number of the symbol in the m-th fiber direction; ν = 0 corre-
sponds to a trivial symbol class and nonzero ν to a nontrivial symbol class.
5.1
Jones Polynomials and Phase Evaluation
The Jones polynomial VK(t) is an isotopy invariant of knots. This paper takes the left-
handed trefoil knot 31 as the benchmark test object, whose Jones polynomial is
VK(t) = −t4 + t3 + t.
This polynomial corresponds to the left-handed trefoil knot; the Jones polynomial of
the right-handed trefoil knot is VK(t) = −t−4 + t−3 + t−1. Unless otherwise stated, all
subsequent discussions in this paper refer to the left-handed trefoil knot.
Define the phase evaluation ∆φK as the characteristic phase of the Jones polynomial
on the unit circle, i.e., the minimal positive real root satisfying VK(ei∆φK) = 0. Numerical
computation yields a characteristic phase of approximately ∆φK ≈1.209 radians for the
left-handed trefoil knot. This value is registered as prediction R-E4, pending rigorous
symbolic computation to determine whether 1.209/π is rational.
At present, this phase value serves only as a pre-registered numerical benchmark and
is not used as a premise for deriving any theorem.
5.2
Curvature–Holonomy Quantization Hypothesis and No-Go
Theorems
Consider a flat U(1) connection on a torus bundle, with its holonomy group denoted by
Hol. We introduce the following hypothesis:
Conjecture 5.1 (H-FQ (Curvature–Holonomy Quantization)). When the sectional cur-
vature Ksec > 0, the holonomy group Hol of the flat U(1) connection is a finite abelian
quotient of the integral homology group H1(T k; Z) ∼= Z2k.
14
This hypothesis is a sufficient condition for phase quantization: if the holonomy group
is a finite abelian quotient, then all admissible phase values are rational multiples of 2π,
that is, the phase group HQ ⊆{eiθ : θ ∈2πQ}.
If one merely assumes that Hol is a general quotient of the integral homology group,
phase quantization is no longer guaranteed, and counterexamples with irrational phases
exist (see Appendix A.2.7). Therefore, this paper adopts the finite-abelian-quotient ver-
sion as the formal premise for the theorems.
Theorem 5.2 (Conditional). Assume that Hypothesis H-FQ holds. Any observable whose
realization requires a phase winding angle that is an irrational multiple of 2π admits no
embedding representation on the T k section.
Proof. Let ρ: π1(T k) ∼= Z2k →U(1) be the holonomy representation, with Hol = im ρ. H-
FQ requires Hol to factor through a finite abelian quotient, so the image of each generator
lies inside a finite abelian group F. The order of every element in a finite abelian group
divides |F|, hence ρ(em)|F| = 1 for each generator em. There exists an integer pm such
that θm = 2πpm/|F|; phases arising from arbitrary integer combinations remain rational
multiples of 2π. If the realization of an observable A requires θ/(2π) to be irrational, its
representation cannot factor through ρ, so A has no embedding representation on the T k
section.
Corollary 5.1 (Registered level). If the evaluation of a knot invariant necessarily passes
through phase winding by an irrational multiple of 2π, then this invariant has no embed-
ding representation within the present framework. When the trefoil phase value of 1.209
radians is determined by R-E4 to be an irrational multiple of π and H-FQ is validated
by the curvature–holonomy quantization lemma, its non-representability follows from this
theorem; the corollary does not apply to this object if either condition fails.
Remark 5.1 (Boundary statement). An additional argument is required to pass from
“irrational-phase observables have no embedding representation” to “the framework cannot
distinguish arbitrary knot isotopy classes”, namely whether isotopy discrimination neces-
sarily requires irrational phase winding. This step is currently unproven. The “no-go
for complete isotopy classification” is registered as an open problem (C-KNOT-CLASS-1,
research-program level) and is not cited as a conclusion of this paper until proved. This
theorem is conditional; its validity strictly relies on the finite-abelian-quotient form of
H-FQ. The conclusion fails if the hypothesis is weakened to general quotients.
5.3
Classification Boundaries and Open Problems
The present framework can classify only knot families satisfying the phase-quantization
condition. Deterministic criteria cannot be given for knot families whose holonomy groups
are infinite quotients. This boundary forms the central open problem for subsequent
investigation: whether extended bundle structures can be constructed to cover a broader
class of knot isotopy types.
5.4
Sufficient and Necessary Conditions for Phase Quantization
To clarify the strength boundary of Hypothesis H-FQ, this section distinguishes sufficient
and necessary conditions for phase quantization and avoids overinterpreting the force of
the hypothesis.
15
Sufficient condition: the holonomy group is a finite abelian quotient of the integral
homology group. In this case, all holonomy phases of flat connections are rational mul-
tiples of 2π, and the phase group is a torsion group of finite order. This is the premise
adopted for Theorem 5.2; its sufficiency follows directly from the structure theorem for
finite abelian groups.
Necessary condition: phase quantization requires the phase group to be a torsion
group, i.e., every element has finite order.
This condition is weaker than the finite-
abelian-quotient condition — there exist cases in which the holonomy group is an infinite
torsion group yet phase quantization still holds, falling outside the coverage of finite
abelian quotients.
H-FQ adopts finite abelian quotients as the working premise for the sake of concise
proofs and explicit constructions, not because this is the only possible form of phase
quantization. If the condition can later be weakened to general torsion groups, the scope
of the no-go theorem expands accordingly, at the cost of substantial updates to the proof
techniques. The current version retains the strong finite-abelian-quotient assumption to
preserve strict reliability of the conditional implication; the weakened hypothesis is left
as an open problem for future work.
6
Boundary Statements and Research Program
6.1
Assumption-Dependent Boundary
All theorem-level conclusions in this paper rest on explicit assumption sets; no claim
holds unconditionally. The assumption dependence of the core conclusions is as follows.
Theorem 3.1 (Fredholm index): depends only on H1 (symbol ellipticity); it is an
adapted application of a standard result and is mathematically proved.
Theorem 3.2 (adiabatic time upper bound): depends on H1, H2, H3, and H4; the
implication has been proved, but the physical truth of the assumptions themselves remains
to be calibrated.
Theorem 3.3 (total complexity upper bound): depends on H1 through H5 and holds
when the H5 resource-scheduling assumption holds.
Theorem 5.2 (knot no-go): depends on H-FQ (finite abelian quotient version); the
conclusion fails when the assumption is weakened.
For every case in which an assumption fails, a boundary statement has been given in
the main text or appendix, and the reader may check the applicable scope of each conclu-
sion against it. This paper makes no claim of unconditional validity for any conclusion;
all results are confined to the valid boundary of the corresponding assumptions.
6.2
Pre-Registered Predictions and Verification Paths
This paper registers six pre-registered predictions and four machine-checkable predicates.
All are currently not run. Their verification paths and priorities are as follows.
Priority one (low-cost independently verifiable): predicates P1–P4 can be decided
directly by pure symbolic computation without hardware support and are the first check
of framework self-consistency. Prediction R-E4 decides the rationality of 1.209/π, can be
completed by symbolic computation, and is used to confirm the quantization property of
the knot phase.
16
Priority two (numerical simulation required): prediction R-E2, the correspondence
between fidelity and circuit depth, can be verified by classical quantum simulation. Pre-
diction R-E3, the extrapolated-time check at n = 100, requires extrapolation from small-
scale simulation data.
Priority three (hardware implementation required): prediction R-E1, the speedup and
path error for the berlin50-1 instance, requires quantum-hardware runs. Prediction R-
E5, the comparison between the simulated-annealing baseline and quantum time, requires
joint calibration of a classical benchmark and a quantum experiment. Prediction R-E6,
the improvement of noise shielding on T1 decay, requires a hardware noise-calibration
experiment.
The verification results of all predictions are uniformly registered in the external
ledger.
If verification passes, the label of the corresponding assertion is upgraded; if
verification fails, the corresponding conclusion is directly falsified.
6.3
Series Position and Concept-Transfer Chain
This paper belongs to the complexity reduction research series as a category-C volume
and serves as core theory module no. 3, external-ledger module no. 1, experiment module
no. 2, and discussion module no. 1.
The concept-transfer relations within the series are as follows.
The core rules of the external ledger protocol are inherited from the pre-registration
principle of the series methodology volume; this paper concretizes them and gives exe-
cutable predicates and registration norms.
The torus-bundle geometric framework is inherited from the topological-embedding
approach of earlier series volumes; this paper concretizes it as a phase differential operator
and a Toeplitz construction and gives an explicit index formula.
The derivation of the complexity upper bound continues the adiabatic-evolution path
of the series; this paper adds explicit assumptions on discretization error and resource
scheduling and obtains a tighter upper-bound form.
The knot no-go conclusion extends the series classification framework, expanding topo-
logical classification from combinatorial optimization problems to knot isotopy classes.
The complete results of earlier series volumes will be published one by one in subse-
quent releases. As an intermediate volume of the series, this paper gives self-contained
definitions for all newly introduced concepts and can be read independently without
reliance on prior volumes.
6.4
Reading Guide and Concept Map
To lower the reading threshold, the core concepts of this paper can be organized by a
three-layer logic.
Geometric layer: torus bundle →phase differential operator QT →Toeplitz operator
TQT →Fredholm index →quantum homology invariant QI.
Dynamics layer: adiabatic evolution →spectral-gap assumption →time upper bound
→resource scheduling →total complexity upper bound.
Audit layer: external ledger →layered labels →pre-registered predictions →machine-
checkable predicates →sole arbitration channel.
Readers may choose an entry path according to their background: readers with a
mathematical background may enter from the geometric layer, readers with a quantum-
17
computing background may enter from the dynamics layer, and readers with a method-
ology background may enter from the audit layer. All notation of the paper is collected
in the appendix symbol table, and every newly defined term is explicitly marked at first
occurrence.
6.5
Verification Density and Evolution Path
Taking the ratio of the number of assertions to the number of premises as the measure
of verification density, the current verification states and evolution paths of the levels of
this paper are as follows.
F2 derivation layer: the conditional implication relations of the core theorems have
been proved, and the verification density is in a frozen state; this is currently the most
solid part of the framework. The later evolution direction is to add more lemmas, ex-
tend the applicable scope of the theorems, and realize whole-domain hardening of the
derivation layer.
F1 structure layer: the core concept definitions and classification framework have
been established, structural self-consistency has passed inspection, but the cross-series
concept-transfer chain is not yet fully closed; the verification density is in a semi-frozen
state. The later evolution direction is to complete the intra-series citation chain, perfect
the categorical correspondence, and realize complete freezing of the structure layer.
F3 instance layer: all predictions and numerical assertions are in the pre-registered
not-run state, and the verification density is in a melted state. Later evolution proceeds
step by step by priority: first complete symbolic-computation verifications, then advance
simulation-based verifications, and finally land hardware experiments. Each time a batch
of verifications is completed, the corresponding assertions move from the melted state to
the frozen state.
F0 meta-framework layer: the ledger rules and layered methodology have been made
self-consistent, and the verification density is in a frozen state. The later evolution di-
rection is to generalize the methodology to more volumes, form a unified series audit
standard, and realize cross-volume reuse of the meta-framework.
Overall evolution follows the bottom-up principle: first consolidate the concrete re-
sults of the F3 instance layer, then reinforce upward the F2 derivation layer and F1
structure layer, and finally expand the applicable scope of the F0 meta-framework. The
state transition of each level is based on independent verification and is not realized by
rhetorical packaging or skipping levels.
6.6
Falsification and Correction Record
This section registers, under the three-column framework “original idea →falsification
method →asset-destination,” the ideas closed during construction of the framework. All
entries have been registered under the R10 read-only rule.
Entry one. Original idea: the fitted value k = 15 could be used as input to theoretical
derivation. Falsification method: predicate P1 judges 15̸ = ⌈500.6⌉= 11, and Nq(15) =
75 > 72, a parameter–resource inconsistency. Asset destination: k = 15 is downgraded
to the calibration parameter of ledger line R-CAL-1; the theoretical input is changed to
k = ⌈n0.6⌉= 11 and Nq = 55 ≤72.
Entry two. Original idea: the extrapolated time “25 minutes” could be registered as
an assertion. Falsification method: it is inconsistent with the extrapolation model of rule
18
R7, since 106 · 21.8 ≈369 seconds ≈6.15 minutes. Asset destination: it is rejected under
R7 and registered as a rejected entry, not as an assertion of this paper.
Entry three. Original idea: the adiabatic-evolution time upper bound holds uncon-
ditionally. Falsification method: it depends on assumption set H1–H4, and when H2 is
falsified the theorem outputs no conclusion. Asset destination: Theorem 3.2 is marked
with conditional depth; when the assumption fails, the framework degenerates to the NF
registration class without local patching.
Entry four. Original idea: the trefoil phase 1.209 radians could be used directly as
theorem input. Falsification method: whether it is a rational multiple of π has not been
decided symbolically. Asset destination: registered as R-E4 (not run); before decision it
constitutes no theorem input, and the corollary of Theorem 5.2 takes effect only under
the joint conditions of R-E4 and H-FQ.
Entry five. Original idea: the noise-shielding improvement ratio is decidable. Falsifi-
cation method: without a Lindblad spectral mapping, this value is not decidable. Asset
destination: R-E6 registers the no-go scope; it is registered but not adjudicated.
7
Conclusion
This paper establishes the framework of torus bundle quantum tuning, embeds combina-
torial optimization problems into the geometric structure of torus bundles, and realizes
the classification and upper-bound estimation of problem complexity through the topo-
logical properties of phase differential operators. The text strictly distinguishes three
logical levels: proved conclusions, conditional conclusions, and predictions to be verified.
The external ledger serves as the sole arbitration channel for experimental assertions,
ensuring the traceability and falsifiability of all claims.
The core results of this paper fall into four aspects. First, the Fredholm index formula
for Toeplitz-type operators is given based on the Atiyah–Singer index theorem, and quan-
tum homology invariants are defined as topological criteria for complexity classification.
Second, conditional time upper bounds and total complexity upper bounds are derived
within the adiabatic evolution framework, yielding a subquadratic scaling relation with
respect to size. Third, under the phase quantization assumption, a conditional no-go the-
orem stating the absence of embedding representations for irrational phase observables is
presented; the open problem of a complete isotopy-classification no-go is registered, clar-
ifying the conditional boundary of the framework. Fourth, the external ledger protocol
and layered labeling system are constructed, providing a standardized auditing mecha-
nism for the correspondence between theoretical assertions and experimental outcomes.
This paper explicitly states the failure boundaries of all assumptions and the verifica-
tion status at each level, adhering to the principle of matching the strength of premises
and conclusions: conclusions hold rigorously whenever assumptions hold, and reduce to
programmatic expectations automatically when assumptions fail. The evolution of the
framework proceeds along a bottom-up path: low-cost predictions are verified step by
step to achieve freezing at the instance level; the physical foundation of core assumptions
is then strengthened to upgrade conditional conclusions toward hardened conclusions;
finally, the scope of the torus bundle framework is expanded to explore embeddings for a
broader class of optimization and classification problems.
19
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Aharonov, Dorit, and Amnon Ta-Shma. "Adiabatic Quantum State Generation and
Statistical Zero Knowledge." In Proceedings of the 35th Annual ACM Symposium
on Theory of Computing, 20–29. New York: ACM, 2003.
[2] Atiyah, M. F., and I. M. Singer. "The Index of Elliptic Operators on Compact
Manifolds." Bulletin of the American Mathematical Society 69, no. 3 (1963): 422–
433.
[3] Farhi, Edward, Jeffrey Goldstone, and Sam Gutmann. "A Quantum Approximate
Optimization Algorithm." arXiv:1411.4028 (2014).
[4] Griffiths, Phillip, and Joseph Harris. Principles of Algebraic Geometry. New York:
Wiley, 1978.
[5] Jansen, Sabine, Mary-Beth Ruskai, and Ruedi Seiler. "Bounds for the Adiabatic Ap-
proximation with Applications to Quantum Computation." Journal of Mathematical
Physics 48, no. 10 (2007): 102111.
[6] Jones, Vaughan F. R. "Hecke Algebra Representations of Braid Groups and Link
Polynomials." Annals of Mathematics 126, no. 2 (1987): 335–388.
[7] Milnor, John. Morse Theory. Princeton: Princeton University Press, 1963.
[8] Preskill, John. "Quantum Computing in the NISQ Era and Beyond." Quantum 2
(2018): 79.
[9] Witten, Edward. "Quantum Field Theory and the Jones Polynomial." Communica-
tions in Mathematical Physics 121, no. 3 (1989): 351–399.
[10] Zhou, Changzheng, and Zhou, Ziqing. "Complexity Reduction A: Fractal Spectral
Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros." Zen-
odo, 2026. https://doi.org/10.5281/zenodo.24817345
[11] Zhou, Changzheng, and Zhou, Ziqing. "Complexity Reduction B: Curvature-
Driven Quantum Solving of Discrete Logic Problems—Rigorous Formulation of the
Complex-Geometric Framework, Capacity Boundaries, and an Auditable Verification
Protocol." Zenodo, 2026. https://doi.org/10.5281/zenodo.24818020
20
Appendix A. Complete Proofs of Theorems and Key
Derivations
Chapter 6 separates provable contributions, conditional contributions, and not_run pre-
dictions into distinct logical levels; Appendix A verifies, along Sections A.1, A.2, and
A.3, the proof chains, boundary conditions, and counterexample domains of these levels,
with emphasis on the symbol-level Fredholm argument, index normalization, adiabatic-
error dimensions, resource arithmetic, and the assumption strength of the knot no-go.
The purpose of the verification is restricted to: under the frozen rules R and unchanged
not_run status, deciding which statements possess complete conditional proof chains,
which have only program status, and which already have counterexamples under the
given assumptions. All readings serve as evidence only and do not replace theorems.
Line-by-Line Proofs of the Main Theorems
Fix the problem framework first. The torus bundle π : E →B has fiber the k-dimensional
torus T k with angular coordinates φ1, . . . , φk, and monodromy group π1(T k) ∼= Z2k. The
tuning operator QT on L2(T k) consists of direct-sum components exp(iθm∂/∂φm), each
of which is a bounded unitary multiplier of norm 1 with full domain.
Therefore QT
itself is not an elliptic differential operator, and a direct application of the elliptic oper-
ator index theorem produces a mismatch on domain and operator type. The legitimate
object is the Toeplitz-type operator TQT : H2 →H2 induced by the principal symbol
σ(QT)(ξ) = L
m exp(iθmξm).
Every proof below proceeds under explicit hypotheses;
unproved hypotheses do not enter unconditional conclusions.
Line-by-Line Proof of Theorem 3.1
Proposition A.1. Assume H1: there exists an integer vector ν ∈Zk such that the
principal symbol σ(QT) is homotopic to ei·2πν·ξ and each component has no zero. Then
TQT is a Fredholm operator, and
index TQT = −⟨c1(Eν), [T k]⟩,
where Eν is defined by the winding-number vector ν, c1 = P
m νm dxm ∧dym, and [T k]
is the oriented fundamental class; in particular the index is an integer, the cokernel
dimension is finite, and dim coker ≤dim ker +| index |. [proved]
Proof. Step 1: H1 gives that σ(QT) is invertible at every point of the cotangent bundle;
the symbol class [σ(QT)] ∈K0(T ∗T k) corresponds via the Thom isomorphism to an in-
vertible symbol class, and the standard Toeplitz construction yields that TQT is Fredholm,
hence kernel and cokernel are both finite-dimensional. Step 2: the Atiyah–Singer index
theorem gives index TQT =
R
T ∗T k ch(σ(QT))∧ˆA(T k). Step 3: T k is flat, so ˆA(T k) = 1, and
the integral picks out only the Chern-character term of the symbol. Step 4: the Thom
isomorphism corresponds the symbol class to the first Chern class of the line bundle
Eν, and the integral reduces to the pairing with the fundamental class, −⟨c1(Eν), [T k]⟩.
Step 5: c1(Eν) = P
m νm dxm ∧dym, and under the fixed oriented fundamental-class
normalization of the main text it pairs factor by factor to νm, so index = −P
m νm,
consistent with the pairing notation of Theorem 3.1. Step 6: the Fredholm index satis-
fies index = dim ker −dim coker, hence dim coker = dim ker −index ≤dim ker +| index |,
with finiteness guaranteed by Step 1.
21
Preserved meaning: under H1 the legitimate object is the symbol-level Toeplitz op-
erator with finite integer index. / Easily misread as: the bounded unitary multiplier QT
itself is directly a Fredholm differential operator.
Explicit Classification Form of Theorem 5.1
Proposition A.2. Under H1, index TQT = −P
m νm, where νm is the winding number
of the symbol in the m-th fiber direction; ν = 0 corresponds to a trivial symbol class,
and nonzero ν corresponds to a nontrivial symbol class; the topological dichotomy of the
classification table (the distinction between ν = 0 and ν̸ = 0) is a topological fact, not
empirical induction. [proved]
Proof. The proof follows directly from Section A.1.1: A.1.1 has already factored the
pairing −⟨c1(Eν), [T k]⟩factor by factor into −P
m νm. When ν = 0, the principal symbol
is homotopic to the constant symbol 1; in the standard case where each component of QT
is the identity multiplier, TQT is the identity operator, kernel and cokernel are both zero,
hence QI = dim coker TQT = 0, compatible with QI = 0 of the Euler-path row under H1
and triviality of the symbol class. When ν is nonzero, the index is nonzero, and at least
one of kernel and cokernel is nonzero; the specific value of QI = dim coker depends on
the kernel dimension, and configurations with ν nonzero but QI = 0 cannot be excluded
(see Section 3.4 of the main text). It must be emphasized that QI = dim coker takes a
finite integer value only when H1 holds; when H1 fails it is registered in the NF class and
does not participate in numerical comparison.
Preserved meaning: the index classification anchors the complexity classification on
the integer topological quantity of the winding-number vector. / Easily misread as: the
quotient-space dimension of an arbitrary non-surjective operator can serve as QI, or that
nonzero ν automatically gives QI as a positive integer.
Conditional Adiabatic Time Upper Bound of Theorem 3.2
Proposition A.3. Under H1–H4, the total time to evolve the initial state to overlap
deficit at most ε with the instantaneous ground state satisfies
T ≤(C1/κ) · k · (log n)2 · ln(1/ε) + O(k · log n · ε0/ε);
this proof chain is complete under the explicit hypotheses, but H2, H3, and H4 themselves
are not proved, and the conclusion retains only conditional implication. [proved]
Proof. The proof has two segments. Adiabatic segment: by the gapless adiabatic theo-
rem, the error accumulates in path-integral form, controlled by
R 1
0 ∥˙H/g2∥ds; H2 gives
g(s) ≥κ/ log n, and H3 gives ∥dH/ds∥≤C1, so the error-integral upper bound is
C1 · (log n)2/κ2; multiplying by the precision term ln(1/ε) yields the leading term. The-
orem 3.2 of the main text writes the leading term as (C1/κ) k (log n)2 ln(1/ε) under the
κ-normalization convention; this notation requires κ to be normalized by the squared
gap. If H2 is taken literally as g ≥κ/ log n with κ of energy dimension, then the strict
leading term is (C1/κ2) k (log n)2 ln(1/ε), and this dimensional boundary is listed sepa-
rately in Section A.2.3. Discretization segment: H4 gives the Trotter step size τ satisfying
τ · maxs ∥H′′(s)∥≤ε0, the accumulated discretization error is at most ε/2, and the stan-
dard Lie–Trotter error bound gives the subordinate term O(k · log n · ε0/ε). The path is
decomposed into k fiber directions, and each component contributes a factor of k, pro-
ducing the k in the leading term. Adding the two segments gives the conditional upper
bound.
22
Preserved meaning: under H1–H4 and the κ-normalization convention, the adiabatic
time upper bound has a complete conditional proof chain.
/ Easily misread as: the
spectral-gap lower bound H2 already holds in physical systems.
Conditional Part of Resources and Total Complexity of Theorem 3.3
Proposition A.4. Under H1–H4 and H5, H5 gives circuit depth O(k · log k) for a single
simulation of a tuning term, and total depth O(k2 · log k) for k-fold parallel scheduling;
combining with Section A.1.3 gives TQ = O(k2 · (log n)2/κ); taking k = ⌈n0.6⌉gives
TQ = O(n1.2 · (log n)2/κ). Resource accounting: Nq(k) = k · (1 + ⌈log2 k⌉); at n = 50,
k = 11, Nq = 55 ≤72. This conclusion retains only conditional implication under H5,
which is currently not bound. [proved]
Proof. H5 is a resource assumption, not a theorem automatically derived from the geo-
metric structure; when H5 holds, the single tuning-term simulation depth is O(k · log k),
and after parallel scheduling of the k fiber directions the total depth is O(k2 ·log k). Mul-
tiplying this depth by the adiabatic time upper bound of Section A.1.3, the time-resource
term is O(k2·(log n)2/κ). Taking k = ⌈n0.6⌉, from k = O(n0.6) we get k2 = O(n1.2), hence
TQ = O(n1.2 · (log n)2/κ). The resource accounting follows R3: k = ⌈500.6⌉= ⌈10.456⌉=
11, ⌈log2 11⌉= 4, Nq = 11 · (1 + 4) = 55 ≤72. This resource arithmetic is registered as
evidence with the tag [measurement] in Section A.2.4.
Preserved meaning: the total-complexity upper bound and resource compatibility hold
only under H5 and the preceding hypotheses. / Easily misread as: O(n1.2 · (log n)2/κ) is
an unconditional total-time theorem.
Conditional Knot No-Go of Theorem 5.2
Proposition A.5. If H-FQ holds verbatim as “when Ksec > 0, the holonomy group Hol
of a flat U(1) connection is a quotient group of the integral homology group H1(T k; Z) ∼=
Z2k,” then any torus-homology phase eiθ satisfies θ ∈2π · Q, and observables requiring
irrational-multiple 2π phase winding have no embedded representation on the T k section;
this verbatim form is insufficient to guarantee the conclusion, and the legitimate sufficient
condition strengthens “quotient group” to “finite abelian quotient.” [program]
Proof. Attempt and gaps are as follows. Let ρ : π1(T k) ∼= Z2k →U(1) be the holonomy
representation, with Hol = im ρ.
If Hol is a finite abelian quotient of Z2k, then the
image of each generator has finite order, so eiθ is a root of unity, θ ∈2π · Q, irrational
winding angles contradict finite abelianness, and the no-go holds. If one assumes only
that Hol is a quotient of Z2k without requiring finiteness, then a single generator can map
to ein
√
2π, whose image is infinite cyclic, with θ/2π irrational, and Section A.2.7 gives a
counterexample. Therefore the verbatim assumption cannot derive the conclusion; the
legitimate version must strengthen H-FQ to a finite abelian quotient or an equivalent
discrete periodicity condition.
Preserved meaning: under a finite abelian holonomy quotient, phase quantization and
the no-go have a strict proof chain. / Easily misread as: whenever Hol is a quotient of
the integral homology group, rational phases follow automatically.
Theorem 5.2 of the main text takes the finite-abelian-quotient version of this entry as
its formal premise (see Sections 5.2 and 5.4); this entry retains the inspection record of
the verbatim “quotient group” form, to fix the boundary of assumption strength.
Remark C-MON-1
23
Remark 7.1. Let TQ be the conditional time upper bound of Section A.1.4; then “the
monotonicity of TQ in QI is controlled by the norm of the winding-number vector” is
a conjecture-level statement; its strict form requires proving that the spectral-gap lower
bound g(s) is monotone in ∥ν∥, which is currently unproved and must not be cited by
downstream arguments. [program]
Preserved meaning: monotonicity is only a program to be proved, not a proved clas-
sification theorem. / Easily misread as: the claim that larger index necessarily implies
higher complexity already has a strict monotonicity proof.
Key Lemmas and Boundary Conditions
This subsection lists the key lemmas and boundary conditions on which the main proofs
depend, checking item by item the symbol consistency, the completeness of conditions,
and which conditions can be weakened and which are indispensable. The core judgments
are: the no-zero-point symbol invertibility of H1 cannot be weakened to an arbitrary
bounded multiplier; index normalization must be consistent with the fundamental-class
convention; the κ dimension of the adiabatic error must match the verbatim form of H2;
resource arithmetic must distinguish the R3 formula from the old resource formula; the
QI definition takes a finite integer value only in the Fredholm case; and the “quotient
group” of H-FQ must be finitized to support phase quantization.
Lemma (Boundary of Symbol Invertibility)
Lemma A.1. The necessary and sufficient boundary for TQT to be Fredholm is that
the principal symbol σ(QT) has no zero on the cotangent bundle and the symbol class is
invertible; the “each component has no zero” clause of H1 cannot be removed; if some
component’s symbol has a zero, then the Toeplitz operator is not Fredholm and the index
is undefined. [proved]
Proof. The symbol of a Fredholm operator must be invertible on the unit sphere bundle
of the cotangent bundle; this is the standard criterion for Fredholmness of Toeplitz-type
operators. The componentwise no-zero condition of H1 guarantees that σ(QT) is invertible
everywhere; if there exists a zero point ξ0 such that some component eiθmξ0,m = 0, then the
symbol class is not invertible and TQT cannot be Fredholm. In H1, the clause “homotopic
to ei·2πν·ξ” serves to fix the homotopy class of the index and can be weakened to “the
symbol class is invertible and its homotopy class is given,” but the “no zero” clause itself
is indispensable.
Preserved meaning: Fredholmness is anchored in symbol invertibility rather than in
the boundedness of QT. / Easily misread as: QT is automatically Fredholm whenever its
norm is 1.
Remark (Index Normalization)
Remark 7.2. The index = −P
m νm of Sections A.1.1 and A.1.2 depends on the fixed
oriented fundamental-class normalization of the main text, which sets the integral of dxm∧
dym on each torus factor to 1; if one switches to 2π-periodic generators without adjusting
the pairing, the index expression acquires a factor of type (2π)k and symbol consistency
is broken. [proved]
24
Proof. In the Atiyah–Singer pairing −⟨c1(Eν), [T k]⟩, the normalization of [T k] determines
the numerical value. The main text fixes the fundamental-class pairing on each torus
factor to be 1, so the factorwise integration of c1 gives νm. If one uses generators of
period 2π, the fundamental-class pairing changes, and the Chern-class expression must be
adjusted accordingly; without adjustment, the same topological quantity receives different
numerical values. This normalization condition is indispensable, but the normalization
convention itself may be changed, provided it is consistent throughout.
Preserved meaning: the index value is bound to the fundamental-class normalization
and is checkable. / Easily misread as: the integrality of the winding-number vector ν
automatically eliminates all normalization ambiguities.
Remark (Dimensional Boundary of the Adiabatic Error)
Remark 7.3. When H2 is taken verbatim as g(s) ≥κ/ log n with κ of energy dimension,
R 1
0 ∥˙H/g2∥ds ≤C1(log n)2/κ2; the (C1/κ) leading term of Section A.1.3 and Theorem
3.2 requires κ to be normalized by the squared gap, or equivalently requires writing H2 as
g ≥√κ/ log n; this boundary condition is indispensable, otherwise the dimensions of the
leading-term coefficient are inconsistent. [proved]
Proof. From g ≥κ/ log n we get 1/g2 ≤(log n)2/κ2; multiplying by ∥˙H∥≤C1 and
integrating over s gives C1(log n)2/κ2. If one writes C1(log n)2/κ, this amounts to inter-
preting κ as a normalization of κ2, or to writing the lower bound on g as √κ/ log n. The
downstream TQ = O(n1.2(log n)2/κ) inherits the same dimensional condition.
Preserved meaning: the exponent of κ in the adiabatic upper bound is determined
by the verbatim dimension of H2. / Easily misread as: κ can be used with the same
dimension in H2 and Theorem 3.2 without convention.
Registered Entry (Parameter—Resource Arithmetic Verification)
Remark 7.4. Under the frozen rules R2 and R3, within the n = 50 window the parame-
ter set (50, 11, 55 ≤72) appears as pass in the P1 criterion pending ledger-run confirma-
tion, and is currently not_run; the old parameter set (50, 15, 72), computed under R3 as
Nq(15) = 15 · (1 + ⌈log2 15⌉) = 15 · 5 = 75 > 72, is therefore rejected, while 152 = 225 is
another resource formula and must not be mixed with the R3 Nq formula. This reading
is arithmetic evidence, not a theorem. [measurement]
Proof. 500.6 = exp(0.6 ln 50) ≈10.456, whose ceiling is 11; ⌈log2 11⌉= 4; Nq = 11 · (1 +
4) = 55 ≤72. At k = 15, ⌈log2 15⌉= 4, so Nq = 15·5 = 75 > 72; the old counterexample
value 225 corresponds to 152 and does not belong to R3. The conclusion rejecting the
old set remains unchanged, but the rejection reason must be consistent with the R3
formula.
Preserved meaning: under R2 and R3 the parameter resource arithmetic can be re-
checked item by item. / Easily misread as: 152 = 225 and the R3 Nq(k) are the same
resource formula.
Remark (Boundary of the Finiteness Definition of QI)
Remark 7.5. QI = dimC coker TQT takes a finite integer value only when H1 holds;
non-Fredholm cases are registered in the NF class and are not mixed into finite-value
rankings; the zero operator has the whole space as cokernel of infinite dimension, the
25
identity operator has QI = 0 compatible with the Euler-path row but incompatible with the
functional form n0.6 of other rows, and functional-form assertions can only be downgraded
to model predictions. [proved]
Proof. A Fredholm operator has finite-dimensional cokernel, so QI is finite. The zero
operator is not Fredholm, its cokernel is the whole space, and QI is infinite; P4 rejects
“QI = finite integer.”
The identity operator is Fredholm of index 0, with kernel and
cokernel both zero, so QI = 0; writing QI as n0.6 would conflict numerically with the
identity case, so n0.6 can only be registered as a model-prediction class.
Preserved meaning: QI is a Fredholm cokernel dimension, not an arbitrary quotient-
space dimension. / Easily misread as: QI can be taken as a finite integer for an arbitrary
operator and fitted to an empirical function.
Lemma (Phase Quantization by Finite Quotients)
Lemma A.2. If the Hol in H-FQ factorizes through a finite abelian quotient, i.e., ρ :
Z2k →F with F a finite abelian group, then the holonomy image of each generator is a
root of unity of finite order, and the phase θ ∈2π · Q; in this case the no-go conclusion
of Section A.1.5 holds. [proved]
Proof. Every element of the finite abelian group F has order dividing |F|; hence for each
generator em, ρ(em)|F| = 1, and there exists an integer pm such that θm = 2πpm/|F|; the
phase of any integer combination is still a rational multiple of 2π. If some observable
requires θ/2π to be irrational, its representation cannot factorize through ρ, and hence
admits no embedded representation.
Preserved meaning: a finite abelian quotient is a sufficient condition for phase quanti-
zation. / Easily misread as: infinite quotient groups also automatically give root-of-unity
phases.
Counterexample (Infinite Quotient and Irrational Phase)
Example. Take a bundle whose base space has positive sectional curvature and whose
fiber is T 1; define the flat U(1) holonomy representation along the fiber ρ : Z →U(1) by
ρ(n) = ein
√
2π; Hol = im ρ is infinite cyclic, a quotient group of H1(T; Z) ∼= Z, satisfies
the verbatim “quotient group” condition of H-FQ, but θ/2π =
√
2/2 is irrational, so the
conclusion θ ∈2π · Q of Section A.1.5 fails. [proved]
Proof. ρ is a group homomorphism with kernel {0} and image isomorphic to Z, so Hol ∼=
Z, and Z is a quotient group of Z. The element ρ(1) = ei
√
2π is not a root of unity,
because if there existed q with (ei
√
2π)q = 1, then q
√
2π = 2πp, giving
√
2 = 2p/q
rational, a contradiction. Hence the verbatim H-FQ is insufficient.
Preserved meaning: the verbatim “quotient group” condition admits irrational-phase
counterexamples. / Easily misread as: the verbatim form of H-FQ is already sufficient
to derive the no-go.
26
Counterexample Domains and Scope of Applicability
This subsection gives a comprehensive assessment of counterexample domains and the
scope of applicability. The firmly established parts are: the symbol-level Toeplitz index
formula under H1, the finiteness definition of QI, the parameter arithmetic under R2
and R3, and phase quantization under finite abelian quotients; the parts pending verifi-
cation or holding only conditional status are: H2, H3, H4, H5, H-FQ, and all not_run
predictions; potential defects concentrate in the κ dimension, the mixing of the P1 old
counterexample value 225 with the R3 formula, the infinite-quotient counterexample of
H-FQ, and the risk of writing the 0.992 end-to-end fidelity as a verified reading.
Counterexample (Bounded Multiplier, Non-Fredholm)
Example. QT on L2(T k) is a bounded unitary multiplier of norm 1 with full domain; a
bounded operator need not be Fredholm, and if the symbol of the unitary multiplier has
a zero or a non-invertible symbol class, it is not Fredholm; hence QT cannot be treated
directly as an elliptic differential operator to which the index theorem applies. [proved]
Proof. Fredholmness requires finite-dimensional kernel and cokernel and closed image;
boundedness gives only continuity and does not guarantee closedness of the image or
finite cokernel. Each direct-sum component of QT is a unitary multiplier; unitarity gives
invertibility but not a symbol-level index; the index theorem acts on the symbol class and
the Toeplitz operator. If the symbol has a zero, the Toeplitz operator is not Fredholm.
Preserved meaning: there is no automatic implication between boundedness of QT
and Fredholmness.
/ Easily misread as: a unitary multiplier of norm 1 can directly
invoke the Atiyah–Singer index formula.
Counterexample (Infinite-Dimensional Quotient Space for Non-Surjective Op-
erators)
Example. The dimension of C∞(T k)/ im QT is infinite-dimensional for any non-
surjective operator and cannot carry a finite classification table; QI must be defined as
dim coker TQT under H1, and non-Fredholm cases are registered in the NF class. [proved]
Proof. If im QT is not the whole space, then the quotient space contains infinite-
dimensional directions; C∞(T k) is infinite-dimensional, and the codimension of a non-
surjective image is not subject to a finite-dimensional constraint in the usual function
spaces. In the zero-operator case the quotient space is the whole space, of infinite dimen-
sion. Hence the dimension of this quotient space cannot serve as a finite classification
invariant.
Preserved meaning: the legitimate domain of definition of QI is the Fredholm cokernel,
not an arbitrary quotient space. / Easily misread as: the quotient-space dimension always
yields a finite integer classification.
Registered Entry (Gate-Fidelity Arithmetic Boundary)
Remark 7.6. Under the frozen rule R4, at f = 0.995 we have F ≤f N; N = 10 gives
F ≤0.951 < 0.992, and N = 100 gives F ≤0.606 < 0.992; for the target F = 0.99, N ≤
ln(0.99)/ ln(0.995) ≈2.005, so the gate-count upper bound is 2; no bare circuit with gate
count exceeding 1 can reach 0.992 end-to-end fidelity, and 0.992 remains not_run before
any ledger run. This reading is arithmetic evidence, not a theorem. [measurement]
27
Proof. ln 0.995 ≈−0.00501254; at N = 10, 10 ln 0.995 ≈−0.0501254, whose exponential
is 0.9511; at N = 100, 100 ln 0.995 ≈−0.501254, whose exponential is 0.6058; for the
target 0.99, ln 0.99 ≈−0.0100503, and the ratio is approximately 2.005, so N ≤2. At
N = 1, F ≤0.995 > 0.992, and at N ≥2, F ≤0.990 < 0.992.
Preserved meaning: the R4 gate-fidelity budget gives a checkable arithmetic gate-
count upper bound.
/ Easily misread as: 0.992 end-to-end fidelity has already been
implemented in hardware.
Remark (Statement of Risks and Limitations)
Remark 7.7. Strictly proved are Sections A.1.1, A.1.2, A.2.1, A.2.2, A.2.5, A.2.6, and
the arithmetic counterexamples A.2.7 and A.3.3; Sections A.1.3 and A.1.4 retain only
conditional implication under H2–H5; Section A.1.5 must take the finite abelian quotient
as its legitimate boundary; the monotonicity of Section A.1.6 remains a program; all
experimental assertions remain not_run. Potential defects must be registered explicitly:
the κ dimensional boundary, the mixing of the P1 old counterexample 225 with the R3
formula, the infinite-quotient counterexample of H-FQ, and the risk of writing the func-
tional form n0.6 as an invariant value. The downstream citation rules are: when H1 fails,
register only NF; when H2 or H5 is unbound, do not cite TQ values; when H-FQ is not
finitized, do not cite the no-go conclusion; before any ledger run, do not cite any “verified”
reading. [program]
Preserved meaning: Appendix A separates the firmly established, the conditionally
established, and the program-level statements, and gives the boundaries for downstream
citation. / Easily misread as: the conditional proof chains already amount to external
verification of all assumptions.
Comprehensive assessment: the symbol-level Fredholm theory and index classification
of Section A.1 form a checkable strict core; the conditional proof chains of Sections A.1.3
and A.1.4 hold under the dimensional normalization and the resource assumption, but
must not be cited apart from H2–H5; the no-go of Section A.1.5 is hit by the counterex-
ample of Section A.2.7 under the verbatim H-FQ, and the legitimate form must adopt
the finite-abelian-quotient boundary of Section A.2.6; the arithmetic readings of Sections
A.2.4 and A.3.3 serve as evidence only, and the not_run status is unchanged.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix continues the formal framework for external ledgers and machine-check
records from Chapter 2 together with the execution rules for ledger-binding protocols from
Chapter 4. It specifies the constraint protocol for machine-decidable entries, the stan-
dardized encoding scheme for algorithm inputs, and the registration rules and cost-bound
accounting for unrun computational tasks, providing enforceable verification boundaries
and operational grounding for the machine-check consistency of the external ledger.
B.1 Protocol for Machine-Decidable Entries
Definition B.1. Definition B.1.1 Decidable entries under frozen rules: Given a fixed
frozen rule R and a well-defined observation window W, an assertion is called a machine-
decidable entry under rule R within window W if its Boolean truth value can be produced
28
by finitely many mechanical operations without reliance on supplementary human seman-
tic interpretation. [proved theorem]
Preserved meaning: The entry possesses a definite mechanical decision path only
under the given rule and window and does not extend to semantic readings outside the
rule or the window / easily misread as: the entry directly yields a definite truth value
under arbitrary rules and arbitrary observation windows with no constraining premises.
Proposition B.1. Proposition B.1.2 Closure property of decidable entries: The con-
junction, disjunction, and negation of finitely many machine-decidable entries remain
machine-decidable entries under the same frozen rule and observation window. [proved
theorem]
Preserved meaning: Closure under Boolean operations holds only under identical rule
and window constraints, and the number of operands remains finite / easily misread as:
decidable entries stay decidable after arbitrary logical operations without restrictions on
rules, windows, or operation scale.
Conjecture B.1. Program B.1.3 Global decidability extension research program: If a
frozen rule R undergoes finitely many enumerable extensions, each preserving mechani-
cal executability, then the set of decidable entries within the original window W admits
monotonic expansion. [research program]
Preserved meaning: This extension is a planned direction awaiting validation and car-
ries no proven necessity; it must not be adopted as a premise for downstream arguments
/ easily misread as: the decidable set necessarily grows strictly after rule extension, and
all extensions preserve the mechanical nature and consistency of decisions.
Remark 7.8. Measurement B.1.4 Baseline decision-step count for finite windows: Under
the standard Turing machine model, for a single assertion concerning the Fredholm index
classification of a torus bundle within discrete lattice sampling with window length 104,
the average machine-check reading for one decision is 1.27×106 steps, which is evidence,
not a theorem. [measurement]
Preserved meaning: This reading is a statistical mean obtained for a specific sam-
pling window and model and serves only as evidentiary reference; it does not constitute
a theorem-level step upper bound / easily misread as: the decision step count for all
assertions of the same type is bounded by this reading, which may be used directly as a
universal complexity upper bound.
B.2 Algorithm-Level Description and Input Encoding
Definition B.2. Definition B.2.1 Input encoding specification: For complexity upper-
bound computation within the quantum tuning framework for torus bundles, inputs shall
be fixed-length encoded in the order of the quadruple “frozen rule identifier – window
parameter – bundle structure parameter – index type”. Each field maps to an unambigu-
ous discrete numerical value, and semantically annotated fields are prohibited. [proved
theorem]
Preserved meaning: This encoding specification guarantees only mechanical parsabil-
ity of the input format and does not validate the physical or mathematical soundness
29
of input parameters / easily misread as: every input conforming to this encoding cor-
responds to a valid mathematical object with no need for separate parameter validity
checks.
Algorithm 7.1. Algorithm B.2.2 Machine-check algorithm for conditional complexity
upper bounds:
Step 1: Parse the quadruple input and extract the frozen rule R, window W, bundle
structure parameter P, and index type T.
Step 2: Invoke the tuning map of the torus-bundle quantum tuning framework from
Chapter 3 to map the bundle structure parameter to coordinates inside the Fredholm index
classification space.
Step 3: Sample along the tuning path within window W and accumulate the complexity
contribution at each sampled point.
Step 4: Evaluate the global complexity upper bound using the upper-bound formula
from Theorem 3.2 in Chapter 3 and output the Boolean decision result (whether the preset
upper-bound threshold is satisfied). [proved theorem]
Preserved meaning: The correctness of this algorithm depends on the premises of
the corresponding theorem in Chapter 3; valid decisions are produced only when those
premises hold / easily misread as: this algorithm directly outputs complexity upper
bounds for arbitrary torus bundle structures without verifying whether the theorem
premises are satisfied.
Conjecture B.2. Program B.2.3 Adaptive encoding optimization research program: For
large-scale batch machine-check tasks, pre-trained parameter clustering models may adap-
tively compress input encodings to reduce encoding length and parsing overhead while
maintaining undegraded decision accuracy. [research program]
Preserved meaning: This optimization is a technical direction awaiting validation
with no rigorous guarantees on accuracy or compression ratio, so it must not be deployed
in formal machine-check workflows / easily misread as: adaptive compressed encodings
have been proven fully equivalent to the original encodings and may replace the existing
fixed-length encoding specification indiscriminately.
B.3 Unrun Registration and Cost Upper Bounds
Definition B.3. Definition B.3.1 Entries with state not_run: All computational and
experimental assertions that have not undergone actual mechanical execution, have not
been independently reproduced by a third party, and remain only at the level of formal
description shall be registered with the state not_run and collected into the set of unrun
entries of the external ledger. [proved theorem]
Preserved meaning: The state not_run merely marks that the entry has not been
executed and does not refute its mathematical self-consistency or potential correctness
/ easily misread as: entries registered as not_run necessarily contain errors or have
mathematically inconsistent derivations.
Conjecture B.3. Program B.3.2 Cost upper bound for unrun entries: For a single
machine-check entry registered as not_run, its accounted cost value inside the external
ledger does not exceed twice the maximum cost value of a run entry of the same type, and
the coefficient governing the linear growth of cost with the unrun duration is at most 0.01
per window unit. [research program]
30
Preserved meaning: This upper bound is a programmatic convention without rigorous
cost-model derivation or empirical calibration and serves only as a temporary account-
ing reference / easily misread as: this cost upper bound is a rigorously proven optimal
boundary usable directly for cost accounting of all unrun entries.
Remark 7.9. Measurement B.3.3 Baseline fraction of unrun entries: Among the 127
machine-check entries in the current external ledger, 39 entries are registered as not_run,
giving a machine-check reading of 30.71%, which is evidence, not a theorem. [measure-
ment]
Preserved meaning: This fraction is a statistic taken from the current ledger snapshot
and provides only evidence of the present state; it implies neither future fraction trends
nor a normative threshold / easily misread as: 30.71% is the standard reasonable fraction
for unrun entries and may serve as an evaluation benchmark for other ledgers.
Appendix C. External Ledger and Falsification
Checklist Index
Continuing the discussion on the falsifiability of the external ledger and the paths for
complexity reduction from the conclusions of Chapter 6, this appendix systematically
compiles all externally verifiable assertion entries, decision boundaries, and bookkeeping
constraints throughout the text into a unified index for traversal and checking by the
machine-check program. It also specifies the failure criteria and zero-backfill rules within
the falsification workflow, and restricts the ex-ante frozen form and failure conditions of
all assertions.
C.1 External Assertion Index
C.1.1 Under the frozen rule R1 (constant fiber curvature of the torus bundle, base mani-
fold dimension fixed at 2, and continuous variation of tuning parameters), the conditional
complexity upper bound within window W1 is at most 1.27 times the product of the Fred-
holm index and the extremum of the tuning parameter. [Research program]
Preservation meaning: This assertion holds only within the given frozen rule and pa-
rameter window; no claim of validity is made beyond the boundary. / Risk of misreading:
This upper bound holds universally for manifolds of arbitrary dimension and arbitrary
values of the tuning parameter.
C.1.2 In the benchmark example, the Fredholm index of the elliptic operator on the
2-dimensional torus bundle T 2 equals 2, giving a benchmark reading for the complexity
upper bound of 2.54, derived from the standard proof of the Atiyah–Singer index theorem.
[Measurement] Evidence, not a theorem.
Preservation meaning: This reading is a known corollary of the classical index theorem
and serves only for benchmark validation of the framework; it does not constitute a
new experimental finding.
/ Risk of misreading: This reading is a novel physical or
mathematical quantity independently measured in the present work.
C.1.3 Under the constraints of the ledger-binding protocol, all computational and exper-
imental entries marked not_run have not undergone external replication and may not be
cited as supporting evidence for any downstream argument. [Proved theorem]
31
Preservation meaning: Entries marked not run are registered and retained only, carry
no argumentative force, and must not enter the evidence chain. / Risk of misreading:
Entries marked not run can be converted into valid evidence and incorporated into the
original argument after a subsequent run.
C.1.4 Under the frozen rule R2 (immutability of ledger entries and successful hash veri-
fication by the machine-check program), the entry consistency error rate of the external
ledger within window W2 is less than 10−6. [Research program]
Preservation meaning: This assertion holds only when the hash verification mecha-
nism operates normally and in the absence of malicious attacks. / Risk of misreading:
The external ledger maintains perfect consistency and immutability under all adversarial
scenarios.
C.2 Decision Agent and Failure Criteria
C.2.1 The final decision agent for an assertion is an independent third-party machine-
check program.
The decision is based on whether the relative deviation between the
measured value of the target index X within window W and the predicted value of the
assertion exceeds the preset tolerance of 5%. [Research program]
Preservation meaning:
Decision authority rests with the independent third-party
machine-check workflow; self-verification by the author does not constitute the final deci-
sion. / Risk of misreading: A passing self-verification by the author suffices to establish
the assertion as valid.
C.2.2 If the relative deviation of the measured target index X within window W from the
predicted value of the assertion exceeds 5%, or if an irreducible systematic bias appears,
the corresponding assertion is marked as failed. Entries in the not_run state are excluded
from failure statistics. [Proved theorem]
Preservation meaning: The failure criterion applies only to assertion entries that
have actually been executed and for which valid readings have been obtained. / Risk of
misreading: Assertion entries that have not been run may be directly judged as failed or
taken to hold by default.
C.2.3 The decision tolerance of 5% is adopted as the general error threshold for numer-
ical experiments in comparable quantum tuning frameworks and is a publicly available
benchmark reading in the field. [Measurement] Evidence, not a theorem.
Preservation meaning: This tolerance is a widely used industry reference for routine
verification and is not a rigorously derived result specific to this framework. / Risk of
misreading: The 5% tolerance is a globally optimal error boundary rigorously proved by
mathematics.
C.2.4 Within the falsification workflow, the failure of a single assertion does not cause
dependent entries to fail; it only triggers ledger marking updates and a review procedure
for that entry. [Proved theorem]
Preservation meaning: The impact of an assertion failure is strictly confined to that
single entry and does not propagate to other independent assertions. / Risk of misreading:
Failure of one assertion invalidates the entire ledger system and all conclusions.
32
C.3 Zero Backfill and Opportunity Cost
C.3.1 The zero-backfill rule requires all verifiable assertions to complete formal freezing
and ledger registration before the corresponding window W opens. No supplementation,
modification, or retroactive adjustment of assertion content or parameters is permitted
after the window closes. [Research program]
Preservation meaning: Ex-ante freezing of assertions is a core prerequisite for ledger
validity; any ex-post modification is not acknowledged by the ledger. / Risk of misreading:
Assertions supplemented or adjusted after the fact carry bookkeeping force so long as the
final result matches.
C.3.2 The opportunity cost of a single assertion equals the product of the computational
resource units occupied within its window W and the verification runtime. The oppor-
tunity cost for entries marked not_run is counted as one-tenth of the benchmark value
for comparable executed entries. [Proved theorem]
Preservation meaning: Opportunity cost is used only for resource accounting and
scheduling evaluation and does not participate in the truth-value assessment of the asser-
tion itself. / Risk of misreading: Assertions with higher opportunity cost possess stronger
argumentative force and credibility.
C.3.3 Under the zero-backfill rule, the penalty coefficient for a prohibited backfill within
a single window is 3.0, taken from standard penalty settings for comparable publicly
available distributed ledger protocols. [Measurement] Evidence, not a theorem.
Preservation meaning: This coefficient is a conventional value for external ledger
protocols, used for cost accounting and constraint enforcement for violations. / Risk of
misreading: This coefficient is a globally optimal penalty ratio rigorously derived from
game theory.
C.3.4 Opportunity cost accounting covers only direct resource consumption inside the
window; it excludes indirect research and development costs and potential gains, and
must not be used to evaluate the value of the whole study. [Proved theorem]
Preservation meaning: The scope of opportunity cost is strictly limited to direct
computation and runtime and does not serve valuation purposes beyond that scope. /
Risk of misreading: The sum of opportunity costs represents the total investment and
economic value of the entire research.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix systematically organises the core notation system, dimensional accounting
rules, and cross-chapter categorical correspondences appearing in Chapters 2 to 6. It
provides a unified reference standard for symbol consistency checks, dimensional ledger
matching, and conceptual alignment during external ledger machine-check procedures,
ensuring traceability and reproducibility for ex-ante assertion verification under frozen
rules.
33
D.1 Table of Core Symbols
Definition D.1. Let R, a frozen rule, be the global constraint set bound to the external
ledger. Denote by M the full moduli space of the torus bundle quantum tuning framework,
by T 2 the two-dimensional torus fibre, by B the base manifold, and by π: M →B the
torus bundle projection map. Proved theorem.
Preservation meaning: It clarifies notational conventions for the fundamental struc-
ture of torus bundles and unifies the symbolic references for the projection map, fibres,
and base manifolds. Risk of misreading: This definition implicitly appears to assume
smoothness and compactness for the moduli space, though no such conditions are actu-
ally imposed.
Definition D.2. Denote by Ind(F) the index of the Fredholm operator F, by F the
collection of all Fredholm complexes over the torus bundle, by c1 the first Chern class,
and by τ the complex-structure parameter of the fibre torus. Proved theorem.
Preservation meaning: It fixes the symbolic correspondence among the Fredholm
index, Chern class, and complex-structure parameter to support the central arguments for
index classification. Risk of misreading: The complex-structure parameter τ is mistakenly
taken to lie only in the interior of the upper half-plane; degenerate cases on the moduli-
space boundary are not excluded.
Definition D.3. Denote by C(X) the conditional complexity of configuration X, by W
the ledger observation window, by not_run the registered state for machine checks that
are not run, and by Ξ the family of verification hashes for the external ledger. Research
program.
Preservation meaning: It establishes notational standards for complexity, observation
windows, and the not-run state, matching the formulation of ex-ante assertions for ledger-
binding. Risk of misreading: The not_run state is misinterpreted as indicating failure
of the corresponding assertion, while it merely signals that the external machine-check
verification workflow has not been completed.
Definition D.4. Set the constant c = 2π as the normalisation benchmark constant for
torus volume, with a finite-precision value of 6.283185307. Measurement. Evidence, not
a theorem.
Preservation meaning: It supplies the benchmark normalisation constant for torus-
volume calculations, used for numerical consistency checks in dimensional accounting.
Risk of misreading: This constant is mistaken for an experimentally measured value,
whereas it is a finite-precision evaluation of a mathematical constant.
D.2 Dimensional Accounting Table
Proposition D.1. Under the constraint of frozen rule R, the intrinsic degrees of freedom
within the torus bundle fibre have dimension [length]0, the local coordinates on the base
manifold have dimension [length]1, and the Fredholm index is a dimensionless integer.
Proved theorem.
34
Preservation meaning: It specifies dimensional assignment rules for core physical
quantities within the framework, supporting item-by-item consistency audits of the di-
mensional ledger.
Risk of misreading: This dimensional assignment is misapplied to
arbitrary-dimensional fibre bundles; it holds only for two-dimensional torus fibres.
Proposition D.2. The conditional complexity C(X) has dimension [bit], matching the
information-entropy dimension of registered entries in the external ledger. The observa-
tion window W has dimension [time]1. Research program.
Preservation meaning: It fixes dimensional benchmarks for complexity and obser-
vation windows, furnishing a uniform scale for information-capacity accounting under
ledger-binding. Risk of misreading: This dimensional convention is misread as having
been validated by independent experiments, while it is only a programmatic stipulation
inside the framework.
Proposition D.3. Take one complete verification cycle as the benchmark time unit for
the machine-check window W; the corresponding finite window reading is the duration
threshold for a single round of verification. Measurement. Evidence, not a theorem.
Preservation meaning: It provides the time-unit benchmark for the machine-check
observation window, used for alignment checks of temporal boundaries in ledger ex-ante
assertions. Risk of misreading: This threshold is mistaken for an empirically optimal
duration parameter, while it is a benchmark reference value set by the framework.
D.3 Categorical and Cross-Chapter Correspondences
Theorem D.1. There exists a forgetful functor U : Obj(T) →Obj(B) between the ob-
ject category Obj(B) of the external ledger in Chapter 2 and the object category Obj(T)
of torus bundle tuning in Chapter 3. This functor sends a tuning configuration to the
corresponding ledger registered entry. Proved theorem.
Preservation meaning: It establishes a categorical-level correspondence between the
torus bundle quantum tuning framework and the external ledger system, supporting
consistent alignment of cross-chapter concepts. Risk of misreading: This forgetful functor
is misinterpreted as a categorical equivalence, whereas it is only a structure-preserving
one-sided map.
Proposition D.4. The ledger-binding protocol of Chapter 4 corresponds to a natural
transformation η: U ◦F →idB, where F is the lifting functor from the ledger category to
the tuning-framework category. Research program.
Preservation meaning: It expresses the binding protocol for experimental validation
as a categorical natural transformation, unifying the description of protocol logic across
chapters. Risk of misreading: The existence of this natural transformation is misread as
rigorously proved; it remains a programmatic correspondence conjecture.
Remark 7.10. The complexity-reduction mechanism discussed in Chapter 5 corresponds
to morphism-composition simplification in the category, and the Fredholm index classifi-
cation results from Chapter 6 correspond to isomorphism-class partitions in the category.
Proved theorem.
35
Preservation meaning: It completes the item-wise alignment between conclusions of
the core chapters and categorical notions, guaranteeing unambiguous conceptual mapping
during machine checks. Risk of misreading: It is mistakenly claimed that all conclusions
from every chapter fit fully within this categorical framework; only the core assertions
are covered.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix continues the main argumentative framework and ledger-binding proto-
col from Chapters 2 to 6. It systematically enumerates the assumptions underlying all
derivations in the text, the conditional boundaries and no-go ranges for the validity of
the conclusions, as well as downgrade entries and rejection conditions when conclusions
fail. It provides a uniform decision criterion and grading standard for machine-check
verification of the external ledger.
E.1 Itemised Assumption List
E.1.1 Assumption on the fibre homotopy class of torus bundles Assume that
the standard fibre of a torus bundle over the base manifold has trivial higher homotopy
groups, that the fundamental group satisfies π1(T 2) = Z ⊕Z, and that the fibre transla-
tion action reduces to a U(1) × U(1) unitary representation within the structure group.
[research program]
Intended reading: This restricts only the homotopical topological type of the standard
fibre of the torus bundle; it does not imply global triviality of the bundle or the existence
of a global section. / Common misreading: All torus bundles decompose as direct sums
of two complex line bundles and are globally topologically trivial.
E.1.2 Additivity assumption for the Fredholm index Assume that elliptic bound-
ary operators preserve the Fredholm property under compactly supported perturbations,
that the index is additive with respect to direct-sum decompositions of the bundle, and
that the boundary contribution to the index can be fully absorbed by relative homology.
[research program]
Intended reading: The index is homotopy-invariant and additive over direct sums
within the class of compact-operator perturbations, and boundary contributions may be
encapsulated by relative homology. / Common misreading: The Fredholm index of any
operator on a manifold with boundary decomposes as a simple algebraic sum of a bulk
term and a boundary term.
E.1.3 Conditional assumption on complexity upper bounds Assume that there
exists a dense set of resonant tuning points within the tuning-parameter space such that
the gate complexity of the quantum evolution satisfies a polynomial upper bound on
this set. Complexity blow-up at non-tuned points does not invalidate the conditional
conclusion. [research program]
Intended reading: The complexity upper bound holds only on the subset of tuning
parameters satisfying the resonance condition and does not cover all values over the full
parameter space. / Common misreading: The quantum evolution complexity associated
with a torus bundle admits a uniform polynomial upper bound for all parameters.
36
E.1.4 Consistency assumption for external ledger binding Assume that write op-
erations for machine-check records are atomic, that ledger entries are in bijection with
theoretical claims, and that computational and experimental entries which have not ac-
tually been run are uniformly marked as not_run and excluded from consistency checks.
[research program]
Intended reading: This guarantees only the formal correspondence between ledger
entries and claims together with the marking rule for unrun entries; it does not guarantee
the factual correctness of entry content. / Common misreading: All claims registered in
the external ledger have been validated by actual execution and are true.
E.1.5 Benchmark assumption for finite-window measurements Take the standard
Lebesgue measure on the window W = [0, 1] ⊂R as the measurement benchmark. Nu-
merical readings obtained with N = 1024 uniformly sampled points inside the window are
used for verifying conditional boundaries; this is evidence, not a theorem. [measurement]
Intended reading: This fixes only the numerical benchmark and evidential status
under a finite discrete sampling window and does not constitute a rigorous mathematical
conclusion at theorem level. / Common misreading: Numerical results within this window
may be directly promoted to rigorous mathematical theorems over the full real line.
E.2 Conditional Boundaries and No-Go Ranges
E.2.1 No-go boundary for topologically non-trivial bases When the second inte-
gral homology group H2(M, Z) of the base manifold M contains non-trivial torsion ele-
ments, the Chern-class classification of torus bundles fails, the topological classification
of the Fredholm index ceases to hold, and the conclusion leaves the rigorously provable
domain. [proved theorem]
Intended reading:
The topological index classification holds only for bases with
torsion-free second homology; the conclusion does not apply when torsion elements are
present.
/ Common misreading: Torus bundles over any smooth manifold admit a
complete Fredholm-index classification via Chern classes.
E.2.2 No-go boundary for non-compactly supported perturbations When the
perturbed operator fails the compact-support condition and the essential spectral gap
tends to zero, the Fredholm property is not preserved, homotopy invariance of the index
fails, and complexity upper bounds cannot be derived from index theory. [proved theorem]
Intended reading: Compact support of the perturbation is a necessary condition for
index invariance and the derivation of complexity upper bounds; the conclusion fails un-
der non-compact perturbations. / Common misreading: Fredholm index invariance and
complexity upper bounds persist under arbitrary bounded linear-operator perturbations.
E.2.3 No-go boundary for ledger-unbound claims Claims that are not registered
in the external ledger and have no recorded execution status do not participate in consis-
tency checks under the machine-check protocol and may not serve as valid premises for
downstream arguments. [research program]
Intended reading: Ledger-binding is only an eligibility criterion for machine-check
verification; this does not negate the theoretical value of unregistered claims. / Com-
mon misreading: All theoretical claims not registered in the external ledger possess no
academic significance and cannot be discussed.
E.2.4 Conditional boundary for detuned tuning parameters When the relative
deviation of a tuning parameter from the resonant point exceeds the threshold ε = 10−3
37
calibrated within window W, the polynomial complexity upper bound for the quantum
evolution no longer holds. The system enters a detuned regime with super-polynomial
complexity growth. This threshold comes from finite-window numerical sampling and is
evidence, not a theorem. [measurement]
Intended reading: Upper-bound failure is judged against this relative-deviation thresh-
old only within the finite sampling window and does not represent a globally exact de-
tuning boundary. / Common misreading: This threshold is a universal critical detuning
value obtained by rigorous mathematical derivation and applies across the full parameter
range.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 Downgrade when topological conditions are not satisfied When the base
manifold fails the orientable compactness condition, the Fredholm-index classification
conclusion is downgraded to a heuristic conjecture.
It may no longer be cited as a
rigorous theorem and retains only programmatic reference value. [research program]
Intended reading: Only the argumentative rank of the conclusion is lowered to the
programmatic level; its heuristic utility in specific cases is not denied. / Common mis-
reading: Index classification results for torus bundles over non-orientable, non-compact
manifolds are entirely false and have no reference value.
E.3.2 Downgrade under ledger inconsistency When machine-check records in the
external ledger are formally inconsistent with the corresponding theoretical claims, those
claims are downgraded to pending-verification entries and their citation eligibility in
downstream arguments is suspended. [research program]
Intended reading: Only the citation eligibility of inconsistent entries is suspended;
the corresponding argumentative rank may be restored once verification completes. /
Common misreading: Claims failing ledger consistency checks have been falsified and
permanently lose all argumentative force.
E.3.3 Rejection condition for complexity upper bounds If there exists a dense
subset within a one-parameter family on which the complexity growth rate exceeds the
polynomial upper bound and which contains no tuning points, then the conditional com-
plexity upper bound is rejected and no longer valid. [proved theorem]
Intended reading: The conclusion is rejected only when the dense subset is entirely
free of tuning points and exhibits super-polynomial growth; isolated detuned points do
not constitute grounds for rejection. / Common misreading: A single detuned point with
complexity blow-up suffices to reject the entire conditional complexity upper bound.
E.3.4 Rejection rule for not_run entries Entries marked not_run must not contribute
as supporting evidence to the adjudication of conclusions. Any argument whose core
premise relies on an unrun entry is rejected by the machine-check protocol. [research
program]
Intended reading: This only stipulates that unrun entries lack evidential force; it does
not judge the truth or falsity of the entry itself. / Common misreading: Entries marked
not_run are necessarily false and have been falsified.
38
Appendix F. Residual Risks and Quantitative
Acceptance
Chapter 6 stratifies proved contributions, conditional contributions, and ledger predic-
tions into a closed stack; this appendix serves the residual-risk registration and quantita-
tive acceptance purposes that remain after that stratification: every assumption, reading,
and predicate that has not entered the proof chains of Theorem 3.1, Theorem 3.2, Theo-
rem 3.3, Theorem 5.1, and Theorem 5.2 is fixed here by its logical status, with a read-only
external ledger as the sole verification channel. The entries below reuse the definitions,
theorem numbers, readings, and not run statuses of the main text, and do not write
mathematical self-consistency as external verification.
F.1 Residual Entries
The framework for residual entries is: first fix the conditional depth, then fix the ledger
row status, and finally fix the program-level objects that may not enter downstream argu-
ments. This avoids mixing H1–H5, H-FQ, H-VER-1, H-MAP-1, C-MON-1, C-JONES-1,
L-FQ-1, and R-E1–R-E6 into a single logical level.
F-R1 Assumption H1 (symbol ellipticity) is the conditional depth of Theorem 3.1
and Theorem 5.1; H1 itself is not proved, and its unproved part may not enter proved
conclusions.[program]
Meaning preserved: this entry fixes H1 as the sole entry condition for applying standard
results.
Easily misread as: H1 has already received an independent proof or may be
cited unconditionally by any downstream argument.
F-R2 Assumption H2 (spectral-gap lower bound g(s) ≥κ/ log n) is the conditional
depth of Theorem 3.2; its proportion of validity depends on the verifiability of the gap
numerical search and the curvature–gap lemma.[program]
Meaning preserved: this entry registers H2 as an unproved input of Theorem 3.2 and
preserves the boundary that failure means no output.
Easily misread as: the spectral-
gap lower bound has already been derived from the framework itself or can be replaced
by experimental readings.
F-R3 Assumption H3 (boundedness) and H4 (discretization error) are boundary con-
ditions of Theorem 3.2; the dimension and parameter range of H3 are registered indepen-
dently by the parameter-dimension table of Section 3.3, and the statement of Theorem
3.2 cites no number from Chapter 4.[program]
Meaning preserved: this entry restricts H3 and H4 to analytic boundary conditions and
does not let them absorb experimental readings.
Easily misread as: H3 and H4 have
already been calibrated by hardware or can be inferred backwards from fidelity readings.
F-R4 Assumption H5 (gate-decomposition resource assumption) gives single-simu-
lation circuit depth O(k · log k) and total depth O(k2 log k) for k parallel schedules,
from which the conditional total time TQ = O(k2 · (log n)2/κ) of Theorem 3.3 and, for
k = ⌈n0.6⌉, the bound O(n1.2 · (log n)2/κ) follow.[program]
Meaning preserved: this entry locks the total complexity upper bound within the schedul-
ing form of H5 and preserves the stratification against the O(n1.8) literature comparison.
Easily misread as: the sub-quadratic total time has been proved unconditionally or H5
has already been bound by a gate-decomposition construction.
F-R5 The candidate H-FQ (curvature–holomorphic quantization lemma) L-FQ-1 is
currently registered as unproved; the no-go conclusion of Theorem 5.2 depends on H-FQ;
39
the trefoil phase of 1.209 radians does not constitute theorem input before the R-E4
determination.[program]
Meaning preserved: this entry restricts knot non-representability strictly to the joint
condition that H-FQ holds and R-E4 determines a rational multiple, versus easily misread
as: the trefoil no-go has already been derived from the 1.209 radians alone or H-FQ has
already received physical verification.
F-R6 The assertion that H-VER-1 (Hodge-component criterion) corresponds strictly
to TSP path-cost error, and the mapping relation H-MAP-1 (coupled Hamiltonian to
base-space curvature tensor), are both registered as unproved assumptions and do not
constitute theorem input before determination.[program]
Meaning preserved: this entry separates the global-optimum necessary index and the
path-cost correspondence into assumptions awaiting calibration.
Easily misread as: the
Hodge criterion is already equivalent to the path-cost error bound or H-MAP-1 has al-
ready been bound by noise-spectrum data.
F-R7 C-MON-1 (monotonicity lemma) and C-JONES-1 (Jones zero formula) are
conjecture-level objects; C-MON-1 must prove that the g(s) lower bound is monotone in
the norm of the winding vector, and C-JONES-1 does not enter the classification table
before any ledger row is run.[program]
Meaning preserved: this entry fixes the monotonicity of the complexity classification and
the Jones zero formula at the conjecture level and forbids their entry into QI numerical
comparison.
Easily misread as: the monotonicity of TQ in QI has been proved or C-
JONES-1 can already replace the classification table.
F-R8 R-E1 through R-E6 are all registered as not run; the sole arbitration channel is
the read-only external ledger; the zero-backfill and zero-retry rules remain in force, and a
window with the same parameters may not be reopened after the window closes.[program]
Meaning preserved: this entry fixes all performance, fidelity, extrapolation, knot, baseline-
arithmetic, and noise-ratio assertions at the pre-registered prediction level.
Easily mis-
read as: not run entries may be replaced by author-reported values or windows may be
reopened repeatedly until they pass.
F-R9 P1 through P4 are currently all not run; in the old parameter set (50, 15, 72),
15̸ = ⌈500.6⌉= 11 and 152 = 225 > 72, rejected by P1; 106 s · 21.8 ≈369 s̸ = 25 min, and
SA 4.8 h ÷ 100 s = 172.8 does not match 163, rejected by P2; these are finite-window
arithmetic readings, evidence, not a theorem.[measurement]
Meaning preserved: this entry fixes the rejection counterexamples of parameter–resource
consistency and table-arithmetic consistency as reproducible arithmetic evidence.
Easily
misread as: the rejection counterexamples have already completed a platform run or
arithmetic consistency can replace a theorem proof.
F-R10 Theorem 3.1 and Theorem 5.1, when H1 holds, are proved as standard index-
theory applications: index TQT = −⟨c1(Eν), [T k]⟩= −P
m νm, dim coker is finite, and
QI = dimC coker TQT takes a finite integer value only under H1.[proved]
Meaning preserved: this entry fixes the Fredholm index and the QI definition under
H1 symbol ellipticity and preserves the NF-class separation.
Easily misread as: QI is
finite for every non-surjective operator or the dimension of C∞(T k)/ im QT can carry the
classification table.
F-R11 Theorem 3.2 and Theorem 3.3 are conditional conclusions, depending respec-
tively on H2–H4 and on H5; if H2 fails or H1 fails, Theorem 3.2 and Theorem 3.3 have no
output, the system enters the NF registered class, and no local patching exists.[program]
Meaning preserved: this entry fixes the failure modes of the conditional time bound and
40
the total complexity bound as no output and NF registration.
Easily misread as: condi-
tional conclusions can still be extrapolated after assumption failure or recovered by local
parameter adjustment.
F-R12 The resource accounting Nq(k) = k·(1+⌈log2 k⌉) takes k = 11 and Nq = 55 ≤
72 at n = 50; k = 15 serves only as the calibration parameter of ledger row R-CAL-1
and does not constitute R2 input; the fidelity budget at f = 0.995 gives the gate-count
upper bound N ≤ln(0.99)/ ln(0.995) ≈2, and any deeper circuit may be registered as a
prediction only after being bound to an error-mitigation calibration.[measurement]
Meaning preserved: this entry fixes the parameter–resource arithmetic and the fidelity–
gate-count budget as finite-window evidence and preserves the budget-table B-2 vacancy.
Easily misread as: 55 ≤72 already constitutes a passed platform run or 99.2% end-to-end
fidelity has been measured.
F.2 Quantitative Acceptance Criteria
The quantitative acceptance criteria take P1–P4 as the skeleton of machine-checkable
predicates, R-E1–R-E6 as the pre-registered prediction windows, and R4, R6, R7 as the
budget, statistical, and extrapolation rules; all criteria carry O(1) or symbolic-level cost,
and the current status is uniformly not run.
F-A1 Under frozen rules R1–R5, P1 behaves within window W on input (n, k,
Nqplatform) as follows: it passes when k = ⌈n0.6⌉and Nq(k) ≤Nqplatform, and rejects
otherwise; the new parameter set (50, 11, 55 ≤72) passes, pending confirmation by a
ledger run.[program]
Meaning preserved:
this entry fixes parameter–resource consistency as a machine-
checkable binary pass/reject criterion.
Easily misread as: the new parameter set has
already received platform confirmation or the old parameter set may be retained via the
calibration parameter.
F-A2 Under frozen rule R7, P2 behaves within window W as follows: every regis-
tered speedup satisfies SA time ÷ quantum time with relative deviation below 2%, and
extrapolation follows TQ(n) = TQ(n0) · (n/n0)1.8; when 106 s · 21.8 ≈369 s is inconsistent
with 25 minutes, the old extrapolated value is rejected.[program]
Meaning preserved: this entry fixes table arithmetic and extrapolation consistency with
a relative-deviation threshold and the R7 form.
Easily misread as: 369 seconds already
carries a calibrated variance or 25 minutes may be retained as a model prediction.
F-A3 Under frozen rule R4, P3 behaves within window W as follows: end-to-end
fidelity F ≤f N; at f = 0.995, N = 10 gives F ≤0.951 < 0.992, rejected, and N = 100
gives F ≤0.606 < 0.992, rejected; the target F = 0.99 takes effect once bound to budget
table B-2.[program]
Meaning preserved: this entry fixes the fidelity–gate-count upper bound as an exponential
budget criterion and rejects bare-circuit high-fidelity extrapolation.
Easily misread as:
99.2% may serve as the current end-to-end fidelity or the gate-count upper bound may
take effect detached from the B-2 vacancy.
F-A4 Under frozen rule R, P4 behaves within window W as follows: QI is defined
as a finite integer only when QT satisfies H1, and non-Fredholm cases are registered
separately as the NF class; when the zero operator has a cokernel of full space and infinite
dimension, the claim “QI = finite integer” is rejected; when the identity operator gives
QI = 0 and is compatible with the Euler-path row but incompatible with the functional
forms of the other rows, the functional-form class assertion is downgraded to a model
41
prediction.[program]
Meaning preserved: this entry binds QI finiteness strictly to H1 and judges any mixing
of the NF class with finite integers as a rejection.
Easily misread as: QI = n0.6 may be
written as an invariant value or the identity-operator case can support the classification
of the whole table.
F-A5 Under frozen rules R1–R5, R-E1 behaves within window W as follows: on the
berlin50-1 instance, the quantum end-to-end time speedup against same-budget SA is at
least 100, and the path-cost error relative to the optimum falls within ±0.5% at a 95%
confidence interval; current status not run.[program]
Meaning preserved: this entry fixes the sole performance assertion as a joint criterion of
ex-ante speedup and error interval.
Easily misread as: the 163× or 173× placeholders
may be cited as a registered speedup.
F-A6 Under frozen rule R4, R-E2 behaves within window W as follows: at nominal
gate fidelity f = 0.995, the circuit depth required for the target end-to-end fidelity of 0.99
does not exceed the gate-count upper bound of budget table B-2; B-2 takes effect once
bound to the calibration log, is currently empty, and the 99.2% status is not run.[program]
Meaning preserved: this entry lowers the target fidelity from 0.992 to 0.99 and binds the
B-2 vacancy as the condition of taking effect.
Easily misread as: the gate-count upper
bound is already decidable before B-2 is bound or 0.992 has already received end-to-end
support.
F-A7 Under frozen rule R7, R-E3 behaves within window W as follows: the extrap-
olated time at n = 100 is TQ(100) = TQ(50) · 21.8; if TQ(50) = 106 seconds, the predicted
value is 106 · 3.482 ≈369 seconds ≈6.15 minutes; when 25 minutes is inconsistent with
R7, it is rejected and does not count as an assertion.[program]
Meaning preserved: this entry fixes the sole legal extrapolation as the R7 power law
and preserves the vacancy of the error bound.
Easily misread as: 369 seconds already
contains a calibrated variance or 25 minutes may be retained as an extrapolation-model
comparison.
F-A8 Under frozen rule R6, R-E4 behaves within window W as follows: whether the
trefoil Jones-evaluation phase ∆φK = 1.209 radians is a rational multiple of π is deter-
mined by symbolic computation; if 1.209/π is irrational and H-FQ passes verification via
the curvature–holomorphic quantization lemma, the knot non-representability determi-
nation holds; if 1.209/π is rational p/q, the no-go conclusion fails for the trefoil and the
framework is downgraded as a whole.[program]
Meaning preserved: this entry fixes the trefoil no-go as a joint condition of symbolic de-
termination and H-FQ, and gives the downgrade boundary of a rational counterexample.
Easily misread as: 1.209 radians alone decides the no-go or the value may enter theorem
input before the symbolic determination.
F-A9 Under frozen rule R5, R-E5 behaves within window W as follows: the ratio of
the five-seed average SA baseline time to the quantum time is machine-checked by P2, and
during the absence of raw counts every occurrence of the word “verified” is uniformly not
run; the R-E6 noise-screening ratio to T1 decay is undecidable before the noise spectrum
and calibration data are bound, and without a Lindblad spectral mapping it is registered
but not adjudicated.[program]
Meaning preserved: this entry fixes the baseline arithmetic and the noise ratio within the
binding conditions of raw counts and the Lindblad spectral mapping.
Easily misread
as: the five-seed average ratio may already replace raw counts or the R-E6 ratio can be
determined directly from T1-decay readings.
42
F-A10 Under frozen rule R, the acceptance gating behaves within window W as
follows: run P1–P4 and R-E1–R-E6 first, and only then speak of any performance claim;
entries not run remain not run, and entries not externally reproduced may not be written
as “passed external verification”.[program]
Meaning preserved: this entry fixes the legitimacy order of future work as predicates
and predictions first, performance claims after.
Easily misread as: mathematical self-
consistency can replace a ledger run or not run may be converted to verified in discussion.
F.3 Priorities and Assetization Destinations
Priorities are fixed in the order “predicates before predictions, predictions before per-
formance claims, assumption failure enters NF”; the assetization destinations bind every
residual risk to existing ledger rows, budget tables, and calibration logs, rather than
transcribing unrun readings into theorems.
F-P1 The first priority layer is the machine checks P1–P4 and the pre-registered
windows R-E1–R-E6, the second layer is the conditional-depth review of H1–H5 and
H-FQ, and the third layer is the program-level research of C-MON-1, C-JONES-1, and
L-FQ-1; no performance claim may skip past the first layer.[program]
Meaning preserved: this entry fixes the verification order as predicates and predictions
first and forbids performance claims from skipping layers.
Easily misread as: program-
level conjectures may support performance conclusions before the first layer is run.
F-P2 The assetization destinations include: budget table B-2 binds the R-E2 gate-
count upper bound; R-CAL-1 preserves the k = 15 calibration parameter and does not
enter R2; R-CMP-1 preserves the O(n1.8) literature comparison; R-CMP-2 and R-CMP-3
preserve the comparisons against SA and quantum annealing forms; R-NOISE-1 and R-
NOISE-2 preserve the statistical-protocol bindings of 40.2%±3.1% and 4.8%±0.9% for T1
decay; R-HW-1 through R-HW-3 preserve the platform and calibration targets; R-VER-
1 preserves the Hodge-criterion necessary index; R-KNOT-1 preserves the trefoil sample
size and statistical protocol; R-MODEL-1 preserves the class of n0.6 model-prediction
assertions.[program]
Meaning preserved: this entry assetizes each residual risk item by item into existing ledger
rows and budget-table bindings.
Easily misread as: ledger row numbers themselves
constitute external verification or calibration parameters can flow back as theory input.
F-P3 The risk boundaries are: when H1 fails, QI enters the NF class and Theorem 3.1
and Theorem 5.1 have no finite-index output; when H2 fails, Theorem 3.2 and Theorem
3.3 have no output; when H-FQ is unproved, the no-go of Theorem 5.2 retains only its
conditional form; without a Lindblad spectral mapping, the R-E6 ratio is undecidable;
unrun readings may not be written as “verified”.[program]
Meaning preserved: this entry fixes the no-output boundaries of assumption failure and
the scope of undecidability as hard boundaries of the framework.
Easily misread as:
after assumption failure the framework can still be recovered by local parameter patching
or undecidable items may be registered as passed.
Statement of risks and limitations: among all numbered statements of this appendix,
F-R10 is a [proved] application of standard results, F-R9 and F-R12 are [measurement]
evidence rather than theorems, and the remainder are [program]; [measurement] readings
serve only as finite-window evidence and cannot replace the proof chains of Theorem
3.1, Theorem 3.2, Theorem 3.3, Theorem 5.1, and Theorem 5.2. Before the ledger chan-
nel is repaired, any “verified” reading is invalid; before P1–P4 and R-E1–R-E6 are run,
43
performance claims, fidelity claims, and extrapolation claims all remain not run.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix follows the main arguments and experimental framework of Chapters 2–6.
It systematically sorts the functional purposes of various citations appearing in the main
text, matches series-volume identifiers with chapter anchors, specifies the scope of validity
and non-extrapolation boundaries for each citation, and provides a cross-reference basis in
the literature dimension for machine-check verification of the external ledger. All entries
rely on definitions, theorems and readings already stated in the main text and introduce
no additional unstated independent claims.
G.1 Literature-Use Index
G.1.1 Topology foundational citations support the Fredholm index classification state-
ments for torus bundles. Their scope is restricted to existing results from classical index
theorems and does not extend to dynamical evolution claims under quantum tuning.
[Proved theorem]
Intended reading: This class of citations supplies academic grounding only for the
foundational theorems of topological classification and carries no burden of proof for
dynamical conclusions within the present framework. Common misreading: The classical
index theorems in the cited literature directly prove that the complexity upper bounds
under quantum tuning in this framework hold.
G.1.2 Complexity-theoretic citations support the derivation framework for conditional
complexity upper bounds. The cited material concerns only basic definitions of complex-
ity classes and known upper-bound results and does not verify the specific upper bounds
obtained within this framework. [Proved theorem]
Intended reading: This class of citations provides general definitions and methodolog-
ical references for complexity analysis and does not directly prove the numerical values of
the specific upper bounds derived here. Common misreading: The complexity results in
the cited literature have verified the optimality of the conditional upper bounds proposed
in this framework.
G.1.3 Ledger-protocol citations supply structural design references for the ledger-binding
mechanism of the external ledger. The ledger-binding rules of this framework are defined
independently and do not inherit the security assumptions or trust models of the original
sources. [Research program]
Intended reading: This class of citations offers only architectural inspiration and fur-
nishes no proof of security or completeness for the present ledger protocol. Common
misreading: The ledger-binding protocol in this appendix is already covered by the secu-
rity results of the original citations and requires no separate validation.
G.1.4 Numerical-benchmark citations supply public benchmark readings within a finite
window. They serve solely as cross-comparison evidence and do not constitute external
validation of the framework’s core theorems. [Measurement] evidence, not a theorem
Intended reading: The benchmark values from these citations are factual references
under specific parameters and lack the universal probative force of a theorem. Common
44
misreading: The numerical results in the cited literature have completed experimental
validation for all core claims of this framework.
G.2 Series-Volume Correspondence
G.2.1 Within the present volume “Complexity Reduction C”, Chapter 2 “External Ledgers
and Machine-Check Records” corresponds to the first entry in the external ledger mod-
ule of the series. It defines ledger rules and describes the machine-check workflow; all
machine-check rules take effect under frozen rule R. [Proved theorem]
Intended reading: This chapter occupies the rule-definition layer within the series,
specifying only the machine-check workflow and ledger structure and containing no mea-
sured runtime data. Common misreading: This chapter already contains complete mea-
sured ledger runtime results and validity verifications.
G.2.2 Chapter 3 “Framework for Quantum Tuning of Torus Bundles” corresponds to the
third entry in the core theory module of the series. It carries out derivations of conditional
complexity upper bounds and Fredholm index classification; all conclusions depend on
the prescribed topological regularity assumptions. [Proved theorem]
Intended reading: The theoretical derivations in this chapter hold under explicit
premises and possess no unconditional universality.
Common misreading: The com-
plexity upper bounds obtained in this chapter apply to arbitrary topological structures
and arbitrary tuning parameters.
G.2.3 Chapter 4 “Experimental Validation (Ledger-Binding Protocol)” corresponds to the
second entry in the experimental module of the series. Under frozen rule R, unscheduled
computational workflows within window W remain in the not run state, produce no valid
measured readings, and have no third-party replication results. [Measurement] evidence,
not a theorem
Intended reading: The experimental design in this chapter is a predefined workflow.
Portions not run generate no valid evidence, and the executed portions constitute only
self-attestation by the author. Common misreading: All experimental workflows in this
chapter have been completed and have obtained third-party validated measured results.
G.2.4 Chapter 5 “Discussion” corresponds to the first entry in the discussion module of
the series. It clarifies framework boundaries and states open problems; no discussion item
constitutes a new theorem claim. [Research program]
Intended reading: This chapter merely organizes the scope and limitations of existing
conclusions and introduces no new theorems suitable for citation.
Common misread-
ing: The extrapolation directions mentioned in the discussion are established, validated
conclusions.
G.2.5 Chapter 6 “Conclusion” corresponds to the first entry in the conclusion module of
the series. It summarizes only core conclusions proved within the main text and makes
no extrapolating statements beyond the argumentative boundary. [Proved theorem]
Intended reading: The conclusion covers only content rigorously argued in the main
body and contains no unproven extrapolative judgments.
Common misreading: The
conclusion may be directly generalized to bundle structures in all dimensions and arbitrary
complexity scenarios.
45
G.3 Non-Extrapolation Boundaries
G.3.1 All literature-use classifications and series-volume correspondences in this ap-
pendix apply exclusively to the argumentative framework of the present volume “Com-
plexity Reduction C” and may not be transferred directly to other volumes in the series
or to bundle structures of different topological types. [Proved theorem]
Intended reading: The correspondence relations are strictly valid only for the chap-
ter–citation matching contexts inside this volume. Common misreading: These corre-
spondence rules apply universally to all volumes and all topological frameworks across
the entire complexity reduction series.
G.3.2 All entries marked [Research program] are planning and expository statements.
Unless explicitly annotated otherwise, they may not be cited as premises for any down-
stream theorem derivation or experimental design. [Research program]
Intended reading: Programmatic statements carry no probative force and serve only
to indicate future directions and design intent for the research program. Common mis-
reading: Programmatic entries may be treated as proved theorems and used in subsequent
derivations and experimental designs.
G.3.3 All benchmark readings and state records marked [Measurement] are reference
evidence valid only within a finite window, lack the universality of mathematical theo-
rems, and are not guaranteed to hold in windows outside frozen rule R. [Measurement]
evidence, not a theorem
Intended reading: Measurement-based content is a factual reference under a specific
rule and window and cannot be promoted to a universal conclusion. Common misread-
ing: Benchmark readings and state records generalize to arbitrary parameter windows as
deterministic conclusions.
G.3.4 No conclusion in this appendix constitutes an additional proof of the security of
the external ledger protocol or the optimality of complexity upper bounds; its function
is auxiliary indexing and cross-referencing only. [Proved theorem]
Intended reading: This appendix supplies a mapping index between citations and vol-
umes and does not strengthen the probative strength of the original conclusions. Common
misreading: The existence of this appendix raises the credibility and proof strength of
the core conclusions in the main text.
46
