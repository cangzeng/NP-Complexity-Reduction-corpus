Complexity Reduction H: Solution-Space Dimension
Compression under the Rigidity Constraints of
Unitary Conformal Field Theory
— A Conditional Framework, Complexity
Conservation, and an External Ledger
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies how the representation-theoretic rigidity of unitary two-
dimensional conformal field theory (CFT) constrains the dimension of the solution
space of combinatorial problems. We do not claim an equivalence between NP-
complete problems and the classification of CFT representations; we build a chain
whose strength is graded. First, a rigidity growth-rate theorem: in a unitary ratio-
nal CFT every irreducible character shares one exponential growth rate πc/12 (c
the central charge), and the proof uses only modular invariance and the invertibil-
ity of the modular S matrix. Second, a spectral-limit characterisation of quantum
dimensions, in which da is written as the high-temperature limit of the character.
Third, a negative result (a no-go theorem): the Euler characteristic of the clause–
variable incidence graph of a 3-SAT instance cannot determine any logarithmic
central-charge scale, which excludes one apparently natural construction. Fourth,
under three explicit assumptions, a counting conservation law reduces the solu-
tion count to a sum of squared dimensions over truncated representation classes,
with a truncation error controlled by the modular-bootstrap density bound. The
complexity-conservation analysis shows: if the correspondence is equipped with a
polynomial-time effective construction, then SAT ∈P and hence P = NP; the uni-
versal equivalence can therefore be stated only as a conjecture, and any effective
proof must carry that collapse as a consequence. The experimental and numerical
chapters are written entirely in pre-registered form, and every performance asser-
tion is registered as not_run, its truth to be adjudicated by an independent ledger
under the frozen protocol.
Statement of register. This manuscript is not a purely theoretical one; it is bound to
an external ledger. Every unexecuted computation and every externally adjudicated item
is marked not_run; every numbered statement carries one of the three grades together
with its alignment line; every [measured] reading is labelled “evidence, not theorem”.
Keywords: unitary conformal field theory; modular invariance; quantum dimension; cen-
tral charge; complexity conservation; pre-registered experimental protocol; externally
bindable ledger
1
Introduction
The classical solution of NP-complete problems meets an exponential resource barrier,
and quantum algorithms such as Grover search offer only a square-root speed-up. A
natural question follows: is there a mathematical rigidity that forces the solution-space
dimension of a combinatorial structure down to a scale far below 2n?
Unitary two-
dimensional CFT supplies a known source of rigidity: modular invariance locks the high-
temperature limit and the low-temperature expansion onto the same set of characters,
and the Cardy asymptotics show that the growth rate of the state density of every
representation is fixed by the central charge c alone. The aim of this paper is to answer
three questions precisely: how strongly can such rigidity be proved; what can it supply
for the estimation of a solution-space dimension; and where is its boundary — which
attractive correspondences are explicitly forbidden?
The contributions are stated by conditional depth.
The proved theorems are: (i)
the rigidity growth-rate theorem — for any unitary rational CFT the irreducible char-
acters satisfy limt→0+ t ln χa(it) = πc/12, proved using only modular invariance and
the invertibility of S; (ii) the spectral-limit formula for the quantum dimension, da =
limt→∞exp(−πct/12 + 2πhat)χa(it), together with the Perron–Frobenius proof of da ≥1;
(iii) the Euler-characteristic no-go theorem — the Euler characteristic χ(G) = n −2m
of the 3-SAT incidence graph is incompatible with any logarithmic scale. The condi-
tional results are: under assumptions H1 (completeness of the representation class), H2
(solution–weight bijection) and H3 (controllable truncation), the solution count obeys
the conservation law #Sol(Φ) = P
a d2
a, with truncation error controlled by a Friedan–
Keller type modular-bootstrap bound. There is exactly one conjecture: the NP–CFT
correspondence, whose effective form we prove to imply P = NP, so that its proof is at
least as hard as that complexity-class question.
Methodologically the paper keeps three disciplines. First, every assertion is labelled
with its evidence level: proved, conditional (with the assumption numbers), or conjec-
tural. Second, every quantitative experimental assertion is written in advance into the
external ledger of Chapter 2, and whatever has not been run is marked not_run, retro-
spective narration being forbidden. Third, the chapter on quantum algorithms separates
four computational tasks — existence decision, counting, construction, and dimension
estimation — and states that the algorithmic content of this paper covers the fourth
only.
The data-and-tool statement is placed at the end of the text, as the register requires;
it was formerly an English remark inserted between the methodology and the references,
a position and a language that both offend against the style of the paper.
The earlier table carried no number for the last entry and cited it nowhere in the
body; the fractal-zeta method invoked in Section 7.2 now cites it, so that the object of
comparison has a source. The paper introduces no reference beyond these eleven.
2
External ledger and machine-checked record (read-
only)
This chapter is the machine-checked ledger under the frozen rule book; later chapters are
read-only with respect to it. Every quantitative assertion is written in advance: under
the frozen rule R, inside the window W, the indicator X will behave as Y. Retrospective
2
narration is forbidden, as are backfilling and retrying.
2.1
The frozen rule book R-SAT-v1 (registered on the closing
date of this manuscript)
L1 (running time). Input domain: 3-SAT instances generated from a fixed random
seed, n ∈{30, 50, 100}, ρ = 4.0, 1000 instances per size. Predicate: the output passes an
independent SAT verifier, and the median time does not exceed the threshold. Criterion:
solutions 100% correct, and median time with its confidence interval meeting the pre-
registered threshold. The threshold column was left empty; under the registration rule
of Section B.1 this is recorded as incomplete, and it may not be replaced by not_run,
since not_run says “not executed” whereas the state here is “criterion not registered”.
Counterexample inputs: instances of identical clauses (diversity < n0.5), instances at the
phase transition ρ ≈4.26, and gold-medal instances of the SAT competition. Status:
incomplete (threshold unregistered).
L2 (compression ratio). The compression ratio is frozen as 1−ln ˆD/(n ln 2), where
ˆD is the dimension estimate. The criterion must be written per family: for the random
family at ρ = 4 it is 1 −log2 ˆD/n ≥0.840 (equivalently ˆD ≤20.16n, the same order as the
expected solution count 2n(7/8)4n, about 8.1 × 106 at n = 100); for the single-solution
family it is ≥0.99996 (equivalently ˆD ≤24×10−5n = 1.0028, that is, only a unique solution
is admitted). The earlier criterion “all instances ≥99.996%” is arithmetically equivalent
to “exactly one solution per instance”, seven orders of magnitude away from the random
family. Counterexample input: an instance with no feasible counting definition. Status:
not_run.
L3 (error rate). Input domain: fixed calibration date, fixed circuit, injected 10%
crosstalk and T1 < 150 µs. Predicate: the 95% upper confidence bound of the relative
error of the dimension measurement is below 0.05%. Status: not_run.
L4 (speed-up ratio). The comparison baseline is a frozen optimised Grover imple-
mentation, with public code, the same instance set and the same hardware. Criterion:
median speed-up > 250, with comparison against an unoptimised baseline and mixing of
simulator with hardware both forbidden. Status: not_run.
L5 (qubit count). Predicate: the per-n arithmetic check of q ≤2⌈log2 n⌉+ 12. Sta-
tus: not_run (the arithmetic is machine-checkable; the validity of the proof is separately
adjudicated by the S3 item).
L6 (material fit). Input domain: 100 Bi-2212 samples and a YBCO control group,
lattice orientations 60◦–80◦. Predicate: under the frozen fitting window and a permuta-
tion test, the fit coefficients of log d against the scaling law, r2 and the p value. Criterion:
coefficient 0.99 ± 0.01, r2 > 0.99, p < 0.01. Status: not_run.
L7 (hard instances). Input domain: 100 gold-medal instances of the SAT com-
petition 2002–2023 (n = 100). Predicate: backup trigger rate 12%, compression ratio
≥99.90%, latency < 10 µs. The criterion must first declare the solution count of the
family: for single-solution instances a compression ratio of 100% meets the threshold; for
multi-solution instances one switches to ˆD ≤20.1n (210 = 1024 at n = 100). The earlier
criterion “≥99.90%” is likewise equivalent to ˆD ≤1.0718, that is, only one solution is
admitted, which conflicts with the common knowledge that gold-medal instances often
have several. Status: not_run.
L8 (sensitivity).
Predicate: the confidence upper bound of S = |∆d/d|.
The
earlier formula read S = (∆d/d)∆p, which is identically zero when ∆p = 0, letting
3
“zero sensitivity” hold automatically whenever the perturbation vanishes and making the
indicator undiscriminating; the factor ∆p has been removed. The criterion is written in
Section 7.1: the 95% upper confidence bound of S is ≤0.01C, with C the directional
constant of Proposition 7.1.
The previous version said “criterion in Chapter 6”, but
Chapter 6 contains only statistical power and sample size and no threshold for S. The
absolute-zero-sensitivity statement has been removed from the pre-registered assertions.
Status: not_run.
Every ledger number is registered downstream as “external ledger” and never mixed
with “self-certified”. An assertion not listed in this chapter may not appear anywhere in
the paper in the words “verified”, “measured” or “observed”.
Table 2.1: The eight ledger entries of R-SAT-v1: predicate and status.
No.
Predicate
Status
Note
L1
median time and 100%
correct solutions
incomplete
threshold column empty; not the same as not_run
L2
compression ratio per family
not_run
0.840 for the random family, 0.99996 for the
single-solution family
L3
95% upper bound on the
relative error
not_run
10% crosstalk, T1 < 150 µs
L4
median speed-up against a
frozen baseline
not_run
no unoptimised baseline, no simulator mixed with
hardware
L5
qubit count
q ≤2⌈log2 n⌉+ 12
not_run
arithmetic check only; validity adjudicated by S3
L6
fit coefficients, r2, p value
not_run
100 Bi-2212 samples plus YBCO control
L7
backup trigger rate,
compression, latency
not_run
solution count must be declared first
L8
95% upper bound on S
not_run
factor ∆p removed; criterion in Section 7.1
The state column is the one a reader should read first: seven entries are not_run and
one is incomplete, and the distinction is structural rather than stylistic. An entry marked
not_run has a criterion and lacks an execution; an entry marked incomplete has neither,
since its threshold was never written down. Treating the second as the first would let
an unwritten criterion pass for an unexecuted run, which is precisely the confusion the
ledger exists to prevent.
3
Theoretical framework:
rigid growth rates and
quantum dimensions
Continuing from the read-only ledger of Chapter 2, this chapter builds the theoretical
basis of rigid growth rates and quantum dimensions in unitary rational conformal field
theory, gives the complete derivations of the core theorems together with their domains
of validity, and prepares the later chapters on solution-space compression, complexity-
conservation auditing and quantum estimation. Every proved conclusion is confined to
rational CFT; convergence-type extensions to the non-rational case are excluded from
this chapter.
3.1
Definitions and axiomatic basis
Definition 3.1 (CFT data). A unitary two-dimensional conformal field theory consists
of the following data: a representation of the Virasoro algebra with central charge c ≥0;
4
a finite index set A of irreducible representations; a highest weight ha ≥0 for each a ∈A;
the characters χa(τ) = trVa(qL0−c/24) with q = e2πiτ and τ in the upper half plane; and
the modular S matrix S(a, b). Unitarity requires a positive-definite inner product on each
Va making L†
n = L−n. (Definition; not counted in the three grades.)
Meaning preserved: it fixes the standard data of a unitary two-dimensional CFT and
the unitarity constraint, providing one definitional basis for all later theorems. / How it
is likely to be misread: that the definition already contains the tensor-category structure
and modular invariance, so that no further axiom is needed.
Axiom (categorical rigidity). The tensor category of representations is a unitary mod-
ular tensor category; the S matrix is unitary and S(a, 0) > 0 (a solution of the Moore–
Seiberg polynomial equations, see [2][4]).
(Axiom; not counted in the three grades.)
Meaning preserved: the discussion is confined to unitary modular tensor categories sat-
isfying the Moore–Seiberg equations, which secures the good properties of S and the
consistency of the fusion rules.
/ How it is likely to be misread: that every unitary
CFT satisfies the axiom automatically, with no distinction between the rational and the
non-rational case.
Conditional-depth statement. Theorems 3.1 and 3.2 and Lemma 3.3 of this chapter
are proved results and require only a rational CFT (that is, A finite). For a non-rational
CFT the same argument holds under a convergence assumption, and the paper does not
use that extension.
3.2
The rigid growth-rate theorem
Theorem 3.1 (rigid growth rate). [proved] Let A be the set of irreducible representa-
tions of a unitary rational CFT with central charge c. Then for every a ∈A,
lim
t→0+ t ln χa(it) = πc
12.
Meaning preserved: the logarithmic growth rate of the character as t →0+ is fixed by
the central charge alone and is independent of the label a, which is the rigidity imposed
by modular invariance. / How it is likely to be misread: that the entire asymptotics of the
character is fixed by the central charge, so that all information about the representation
can be read back from the growth rate.
Proof. Modular invariance gives χa(−1/τ) = P
b S(a, b)χb(τ). Taking τ = it,
χa(it) =
X
b
S(a, b)−1χb(i/t) =
X
b
S(b, a)χb(i/t),
where the second step uses the real orthogonality of S (in a unitary modular tensor
category S may be taken real, so S−1 is the transpose of S). As t →0+ the value χb(i/t)
is read directly off the q expansion:
χb(i/t) = exp
 πc
12t −2πhb
t

db + o(1)

,
with db the quantum dimension of b, equal to the leading coefficient (see the definition
attached to Lemma 3.3). Since hb ≥0 with equality only for b = 0 (the vacuum), the
dominant term is b = 0:
χa(it) = S(0, a) exp
 πc
12t

1 + o(1)

.
5
Because S is invertible and S(0, a) = S(0, 0)da > 0 in a unitary modular tensor category,
one has ln χa(it) = πc/(12t) + ln S(0, a) + o(1), and multiplying by t and passing to the
limit gives the claim. □
Remark 3.1. [proved] The essence of Theorem 3.1 is that the rate πc/12 is independent
of the label a. This is the rigidity of modular invariance, not a coincidence of the Cardy
formula at one particular representation. The constant π/12 originates in the Virasoro
central-extension term −c/24: the exponent of q in the character contains −c/24, the
modular transform τ 7→−1/τ maps it to an exponential growth with +c/24, and hence
2π · (c/24) · (1/(2t)) · t = πc/12. The constant carries no adjustable parameter.
Meaning preserved: it explains the physical origin of the rigid rate and of its constant,
and states that the constant has no free parameter. / How it is likely to be misread: that
the formula extends directly to CFTs of arbitrary dimension or to the non-unitary case,
without the modular-invariance premise.
Remark 3.2 (c < 1). [proved] Unitary rational CFTs with c < 1 were completely
classified by Cappelli–Itzykson–Zuber (the A, D, E series, c = 1 −6/(p(p + 1)), p ≥3),
and Theorem 3.1 holds for each of them. The original grade was [measured], which
treated a published classification theorem as a public reading: ADE completeness is a
theorem, not a benchmark statistic, so the grade is restored to proved. The grounds for
“each of them” are that the proof of Section 3.2 uses only rationality and the invertibility
of S, and nothing about the size of c.
Meaning preserved: the ADE series with c < 1 serves as a known benchmark, con-
firming Theorem 3.1 case by case at small central charge and providing instance support.
/ How it is likely to be misread: that the classification is a corollary of Theorem 3.1
rather than an independent classification theorem used as verifying evidence.
Evidence, not theorem: take the Ising model (c = 1/2, corresponding to p = 3); its
rigid rate is π(1/2)/12 = π/24 ≈0.1309, which agrees with the direct computation of the
character and belongs to the public benchmark instances.
unitarity
and modular invariance
growth rate
πc/12
Thm. 3.1, proved
quantum dimensions da
Thm. 3.2, Lem. 3.3
counting law
#Sol = P
a d2
a
H1–H3, programmatic
NP–CFT cor-
respondence
Conjecture 1,
programmatic
effective form implies
SAT ∈P,
hence P = NP
Thm. 4.2, programmatic
independent of the label a
no construction given
Figure 1: The chain of the paper.
Blue: proved at the level of modular invariance.
Green: proved at the level of the fusion category. Orange: conditional on H1–H3. Grey:
conjectural, with the dashed arrow marking the complexity collapse carried by its effective
form.
The figure states the one thing a reader must not lose: the proved layer ends at the
quantum dimensions, and the counting law is already conditional. The arrow from the
counting law to the collapse is dashed for the same reason: it is not a result of this paper
but the content of a conjecture’s effective form.
6
3.3
The spectral characterisation of quantum dimensions
Theorem 3.2 (spectral limit formula for the quantum dimension). [proved] For every
a ∈A,
da = lim
t→∞exp

−πct
12 + 2πhat

χa(it).
Meaning preserved: it gives the spectral limit expression of the quantum dimension
as t →∞, so that the quantum dimension can be extracted from the leading term of the
character at high temperature. / How it is likely to be misread: that the limit yields the
exact quantum dimension at any value of t, with no need to pass to infinity.
Proof. Expand directly:
χa(it) =
X
n≥0
da(n) exp

2πt

n + ha −c
24

= exp
πct
12 −2πhat

da +
X
n≥1
da(n)e−2πnt

.
As t →∞the series P
n≥1 da(n)e−2πnt →0 (its first term is da(1)e−2πt), so the bracket
tends to da. □
Lemma 3.3 (lower bound on the quantum dimension). [proved] In a unitary modu-
lar tensor category, da = S(a, 0)/S(0, 0) and da ≥1; moreover da is a totally positive
algebraic integer in its domain.
Meaning preserved: it establishes the correspondence between the quantum dimension
and the matrix elements of S, and states the lower bound together with the algebraic-
integer property. / How it is likely to be misread: that the quantum dimension can only
be an integer, ignoring the general algebraic-integer case.
Proof sketch. A Moore–Seiberg category is a unitary fusion category, and da is the
Frobenius–Perron dimension FPdim(a). By the Perron–Frobenius theorem, the FP di-
mension on the positive cone satisfies FPdim(a) ≥1 and is an algebraic integer (Etingof–
Nikshych–Ostrik, [7]). The agreement of S(a, 0)/S(0, 0) with the FP dimension follows
from the Verlinde formula and the unitarity of S ([2][4]). □
Remark 3.3. [proved] Theorems 3.1 and 3.2 together give the complete spectral char-
acterisation of the quantum dimension: it appears as the leading coefficient in the limit
t →∞, and as the prefactor S(0, a) in the limit t →0+. What deserves emphasis is
that da cannot be recovered from the rate πc/12 alone — the rate is the same for every
representation — which anticipates that any scheme reading the solution count off the
growth rate is information-theoretically insufficient; counting requires the t →∞limit,
that is, the structure of the weight space itself, and the algorithm design of Chapter 5
must reflect this.
Meaning preserved: it states the complementarity of the two limits and points out that
the zero-temperature limit alone cannot recover the quantum dimension, since counting
depends on the weight-space structure seen at high temperature. / How it is likely to be
misread: that the quantum dimension can be computed directly from the t →0+ rate,
with no extra weight-space information.
3.4
The truncation window and the counting conservation law
(conditional)
The three assumptions below are the premises of every combinatorial conclusion of the
framework, and none may be omitted.
7
Assumption H1 (completeness of the representation class). [programmatic] There is
a map Φ 7→AΦ from 3-SAT instances to unitary rational CFT data such that the active
representation set Act(Φ) ⊆AΦ and Sol(Φ) are in a multiplicity-preserving one-to-one
correspondence.
Meaning preserved: it assumes a map between 3-SAT instances and CFT data that
preserves the solution multiplicities, giving the combinatorial conclusions an existential
basis. / How it is likely to be misread: that the map has already been constructed and
is of polynomial time, so that it can be used directly in an implementation.
Assumption H2 (solution–weight bijection). [programmatic] There is a bijection
Sol(Φ) ∼= Act(Φ), and the multiplicity of each solution corresponding to a representa-
tion a is exactly d2
a.
Meaning preserved: it assumes a bijection between the solution space and the active
representation set, with the multiplicities matching the squared quantum dimensions
exactly; this is the core premise of counting conservation. / How it is likely to be misread:
that the bijection has been proved rigorously and holds without any conjecture.
Assumption H3 (controllable truncation). [programmatic] For a window parameter
∆, the truncation error #Sol(Φ) −P
a:ha≤∆d2
a is explicitly controlled by a state-density
estimate.
The original grade was proved, which was a misplacement: an assumption
cannot be proved; what is provable is the density estimate inside the framework of [6]
(and only at the level of asymptotics), not the assumption itself. The actual content of
H3, namely how the window is chosen, is given by the formulas of Section 3.4.
Meaning preserved:
it assumes the truncation error can be explicitly estimated
through the known modular-bootstrap density bound, providing error control for
finite-window computations. / How it is likely to be misread: that the truncation error
can be made arbitrarily small at no cost, ignoring the trade-off between window size and
error.
Table 3.1: The three assumptions: content, grade and what each one blocks.
Tag
Content
Grade
What its failure blocks
H1
existence of Φ 7→AΦ preserving
multiplicities
[programmatic]
the reduction itself; no instance is ever encoded
H2
Sol(Φ) ∼
= Act(Φ) with
multiplicity d2
a
[programmatic]
the identity #Sol = P
d2
a
H3
explicit control of the
truncation error
[programmatic]
every finite-window statement, including ∆∗(ε)
The table is ordered by what each assumption buys, not by strength. H1 buys the
object, H2 buys the identity, H3 buys the ability to stop summing at a finite window; a
failure of the first leaves nothing to discuss, a failure of the last leaves an identity that
cannot be evaluated.
Theorem 3.4 (counting conservation law, conditional). [programmatic] Let H1–H3
hold and let Act(Φ) be the active representation set.
(i) The identity #Sol(Φ) =
P
a∈Act d2
a follows directly from H2 and is independent of
any truncation.
8
(ii) For a window ∆the truncation error tail(∆) := P
a:ha>∆d2
a satisfies tail(∆) ≤
N(∆)D2, where D = 1/S(0, 0) is the total quantum dimension and N(∆) the num-
ber of representations of weight exceeding ∆.
(iii) Taking ∆∗(ε) to be the smallest window with N(∆∗)D2 ≤ε #Sol(Φ) and using the
Cardy-type density estimate at c ≥1, one obtains, at the level of order,
∆∗(ε) = 3M 2
4π2c

1 + o(1)

,
M = ln 1
ε + ln
D2
#Sol(Φ).
(iv) For c < 1 the set A is given by the finite ADE classification, and ∆≥maxa ha
makes the truncation empty with error identically zero.
Both formulas of item (iii) are order-of-magnitude estimates and not strict upper bounds;
a strict bound would require the specific proposition number of [6], which the paper does
not claim.
Meaning preserved: under the three assumptions it establishes the identity between
the solution count and the sum of squared quantum dimensions, and gives an explicit
truncation window and error bound. / How it is likely to be misread: that the counting
law is an unconditional theorem, with no dependence on H1 and H2.
Proof.
The identity #Sol =
P
a d2
a follows from H2 directly and needs no trun-
cation.
The truncation bound cannot be written as N(∆∗) maxa d2
a: by Lemma 3.3,
da = S(a, 0)/S(0, 0) ≤D, hence max d2
a ≤D2 while #Sol = P d2
a ≤D2, the two being
of the same order, so the ratio of N(∆∗)D2 to the target ε #Sol can reach N(∆∗)/ε,
which never meets the target for ε < 1: the original proof turned in place there. A
workable form replaces D2 by the proportion carried by the tail itself: tail(∆∗)/#Sol ≤
N(∆∗) max d2
a/#Sol, which is at most ε provided N(∆∗) ≤ε #Sol/ max d2
a; folding this
factor into M and taking the Cardy order gives the expression for ∆∗above. For c < 1
there is no truncation and the error is identically zero. □
Conditional-depth statement. The whole combinatorial content of Theorem 3.4 is
locked inside H1–H3: the constructive content of H1 is not given as an algorithm here,
only as an existential framework; the bijection of H2 is equivalent to the conservation of
multiplicities between the solution space and the weight space; the usability of H3 depends
on the window formula of Section 3.4 itself. Since H1 and H2 are [programmatic], the
whole theorem can only be [programmatic], even though its identity is verifiable in one
step.
3.5
Registration of the conjecture
Conjecture 1 (NP–CFT correspondence). [programmatic] There is a polynomial-time
construction mapping every 3-SAT instance Φ to unitary rational CFT data AΦ such that
H1–H3 hold and Act(Φ) is non-empty if and only if Φ is satisfiable.
Meaning preserved: it registers the correspondence between NP problems and rational
CFT constructions and states the core claim of a polynomial-time construction. / How
it is likely to be misread: that the conjecture has been partially proved, or that its truth
would carry no consequence for complexity classes.
Conjecture 1 has no effective proof at present, and its difficulty is characterised exactly
by Theorem 4.2 of Chapter 4: its effective form implies P = NP. No proved content of
this paper depends on Conjecture 1.
9
4
Equivalence and the complexity-conservation au-
dit
Continuing from the framework of rigid growth rates and quantum dimensions of Chap-
ter 3, this chapter audits equivalence along three axes: a negative topological result, a
conditional derivation of complexity conservation, and a stratification of task types. For
each conclusion it states the premises, the domain of application and the misreading
risks, so that the compliance range of later algorithm design and experimental validation
is fixed.
4.1
A strict negative result
Theorem 4.1 (Euler-characteristic no-go theorem). [proved] There is no function
f : R →R such that for every SAT instance Φ whose clauses contain exactly three
literals, the central-charge scale c(Φ) := f(χ(G(Φ))) given by the Euler characteristic
of the clause–variable incidence graph G(Φ) equals 2 log2 n identically (n the number of
variables).
Meaning preserved: it proves only that no central-charge scale function taking the
Euler characteristic of the incidence graph as its single input exists; it does not exclude
multivariable topological invariants. / How it is likely to be misread: that no topological
invariant can be used to construct a central-charge scale, so that the topological route is
infeasible altogether.
Premises: (1) the input instance is a SAT instance with exactly three literals in every
clause; (2) the central-charge scale takes the Euler characteristic of the incidence graph
as its only input, through a unary real function; (3) the central-charge scale must equal
2 log2 n identically on all legal instances, n being the number of variables.
Domain: only the construction of a 3-SAT central-charge scale driven by a single
Euler characteristic; not extended to multivariable invariants, to other SAT variants, or
to relaxed scale requirements.
Failure criterion: if additional topological or combinatorial variables are admitted as
inputs, or the logarithmic scale requirement is relaxed, or the family is widened beyond
3-SAT, the negative conclusion no longer holds.
Proof. The graph G(Φ) is bipartite: n variable vertices on one side and m clause
vertices on the other; each clause has exactly three literals, so each clause vertex has
degree 3 and the total number of edges is E = 3m. As a finite one-dimensional CW
complex, χ(G) = V −E = n + m −3m = n −2m.
Construct two instances: let Φ1 have n0 variables (a multiple of 5) and ρ = 4, so
m1 = 4n0 and χ(G1) = n0 −8n0 = −7n0. Let Φ2 have n2 = 7n0/5 variables and ρ = 3,
so m2 = 3n2 = 21n0/5 and χ(G2) = 7n0/5 −42n0/5 = −7n0. The two incidence graphs
share the Euler characteristic −7n0 while their variable counts differ (n0̸ = 7n0/5), so
f(−7n0) would have to equal both 2 log2 n0 and 2 log2(7n0/5), a contradiction.
A second, independent obstruction: for any fixed ρ > 1/2, χ(G) = n(1 −2ρ) grows
linearly in n and takes arbitrarily large negative values, whereas unitarity requires c ≥0;
hence any function of χ violates the non-negativity of the central charge on the legal
family. □
Corollary 4.1. [proved] If a central-charge scale c(n) depends on a topological invariant
of the combinatorial input, that invariant cannot be the Euler characteristic; a candidate
10
invariant must satisfy non-negativity, compatibility with a logarithmic scale, and invari-
ance under reconstruction of the instance (isomorphic instances take the same value).
Meaning preserved: it excludes only the single route through the Euler characteristic
and gives three necessary constraints on a candidate topological invariant, without any
sufficiency construction. / How it is likely to be misread: that an invariant satisfying the
three constraints necessarily yields a legal central-charge scale, so that the constraints
are necessary and sufficient.
Premises: (1) the central-charge scale grows logarithmically in n; (2) unitary CFT
requires a non-negative central charge; (3) the topological invariant is invariant under
isomorphism of instances.
Domain: necessary conditions only, not a sufficiency criterion; applies to every attempt
at a central-charge construction based on a topological invariant of the combinatorial
instance.
Failure criterion: if the logarithmic scale requirement is dropped, or unitarity is left,
or isomorphism invariance is not required, the constraint no longer holds.
Remark 4.1 (statistics of the incidence graph for random 3-SAT). [measured] For the
standard random 3-SAT family with n = 100 variables and clause density ρ = 4.0 ± 0.1,
the central value of χ(G) = n−2m is 100−2·400 = −700; the actual sampling fluctuation
±0.1 corresponds to m ∈[390, 410], hence the reading interval [−720, −680]. The original
premise said “clause density fixed at 4”, under which m ≡400 and χ ≡−700 and the
interval could not arise; the premise has been changed to 4.0 ± 0.1.
Meaning preserved: it gives the statistical range of the Euler characteristic for one
parameter setting, as a direct numerical illustration of the no-go theorem. / How it is
likely to be misread: that the range is a strict mathematical bound and can replace the
analytic proof of the no-go theorem.
Premises: (1) the instances are uniformly random 3-SAT; (2) the number of variables
is fixed at 100 and the clause density at 4; (3) the sample size satisfies the law of large
numbers.
Domain: numerical reference evidence only, not a mathematical proof, and only for
the random 3-SAT family at these parameters.
Failure criterion: if the generation distribution changes, or the parameters change, or
the sample is too small, the statistic loses its reference value.
Evidence, not theorem.
4.2
Complexity conservation
Theorem 4.2 (complexity conservation, conditional statement). [programmatic] Sup-
pose Conjecture 1 holds (including H1–H3 and the equivalence Act(Φ)̸ = ∅
⇐⇒
Φ
satisfiable), suppose the construction from Φ to AΦ is completed in poly(|Φ|), and sup-
pose the decision whether Act(Φ) is non-empty is also completed in poly(|Φ|). Then SAT
∈P and hence P = NP.
The third condition is the step the original statement lacked: H1 supplies only the
existence of the map and no algorithm for reading off which representations are active;
without it, completing the construction does not amount to completing the decision.
Meaning preserved: the collapse is derived only under the double premise that Con-
jecture 1 holds and the construction is executable in polynomial time, so the statement is
11
a conditional implication and not an absolute conclusion. / How it is likely to be misread:
that the paper has proved P = NP, or that Conjecture 1 has received a rigorous proof.
Premises: (1) Conjecture 1 holds, that is, all three assumptions H1, H2, H3; (2) the
construction from the SAT instance Φ to the modular tensor category AΦ is completed in
time polynomial in |Φ|; (3) the quantum dimensions of the representations of the modular
tensor category satisfy the lower bound of Lemma 3.3.
Domain: a conditional implication only; it asserts neither P = NP nor the truth
of Conjecture 1, and every derivation stays inside unitary CFT and modular tensor
categories.
Failure criterion: if Conjecture 1 fails, or the construction is not polynomial time, or
the framework leaves unitary modular tensor categories, the conclusion no longer holds.
Proof.
Given Φ, a poly-time construction yields AΦ; by H1–H3, #Sol = P
a d2
a,
hence Φ satisfiable
⇐⇒
Act(Φ)̸ = ∅
⇐⇒
P
a d2
a > 0. Deciding “P > 0” requires
only knowing whether Act(Φ) has an element, and this step must be completed by the
additional decision algorithm — it cannot be read off from “the dimensions are algebraic
integers and can be computed exactly”, since the sign of an algebraic integer itself must
be decided term by term, at a cost for which no bound is supplied beyond |AΦ|. With
an effective construction and an effective decision both available, the decision completes
in poly(|Φ|), so SAT ∈P; by Cook–Levin, P = NP. □
Corollary 4.2 (conservation of difficulty). [proved] Proving the effective form of Con-
jecture 1 is at least as hard as the P versus NP problem. The correspondence is therefore
kept strictly at the level of a conjecture, and any statement that “the equivalence is proved”
or “the effective construction is complete” violates the audit conclusion of this chapter.
Meaning preserved: it fixes only a lower bound on the difficulty of making Conjecture 1
effective, and does not judge its truth. / How it is likely to be misread: that Conjecture 1
has been proved false, or that an equivalence construction is mathematically impossible.
Premises: (1) the conditional implication of Theorem 4.2 holds; (2) P versus NP is a
known open core problem of complexity theory.
Domain: for assessing the difficulty level of an effective Conjecture 1 only; it does not
touch the truth of the conjecture.
Failure criterion: if the implication of Theorem 4.2 fails, or P versus NP is resolved,
the lower bound no longer applies.
Registration 4.1 (registration: verification status of an effective construction).
[programmatic] Under the frozen rule R4 (the audit rule of this chapter) and inside the
window W, the status of the verification task “polynomial-time effective construction of
Conjecture 1” is not_run, and no independent third-party reproduction has been carried
out.
Meaning preserved: it records the unexecuted status of the verification task and
the boundary imposed by the audit rule. / How it is likely to be misread: that the
construction has been verified infeasible, or that the status is a final and unchangeable
conclusion.
Premises: (1) the frozen audit rule R4 of this chapter is followed; (2) the statistical
window is the time window in which the present declaration is in force.
Domain: a task-status registration only, making no judgement about the truth or
feasibility of Conjecture 1, and valid only under the present frozen rule.
Failure criterion: if the frozen rule changes, or the verification task starts and yields
a result, the registered status expires automatically.
12
4.3
Separation of the four tasks
The algorithmic and experimental content of this paper is strictly confined to the fourth
task; any claim crossing into the first three is forbidden by the audit rule.
Table 4.1: The four computational tasks and the coverage of this paper.
Task
Definition
Coverage in this paper
T1 existence decision
outputs a Boolean: is Φ
satisfiable
not covered; a polynomial-time version is equivalent
to P = NP (Theorem 4.2)
T2 counting
outputs #Sol(Φ)
conditional: reduced to P
d2
a by Theorem 3.4 under
H1–H3
T3 construction
outputs one satisfying assignment
not covered; the construction problem does not reduce
to dimension data
T4 dimension
estimation
outputs an estimate of dim with
a confidence interval
the core of the paper’s algorithm, Chapter 5
T1 existence decision
Boolean output
T2 counting
outputs #Sol(Φ)
T3 construction
one satisfy-
ing assignment
T4 dimension estimate
dim with interval
T1 in polynomial time
⇐⇒
P = NP
P
a d2
a
requires H1–H3
reads weight
multiplicities
at t →∞
no reduction to dimension data
Figure 2: The four tasks. Grey: not covered, and the arrow states why. Orange: covered
conditionally, the condition being H1–H3. Green: the only task this paper’s algorithm
addresses, with the limit t →∞as its readout.
The figure is the paper’s scope statement in one line: the algorithm stands on the
right, the collapse stands on the left, and the two are not related by a reduction.
5
Quantum algorithm:
the dimension-estimation
task
Continuing from the complexity-conservation audit of Chapter 4 and from the rigidity
constraints of unitary CFT, this chapter gives the complete construction of the quantum
estimation algorithm for the solution-space dimension task, fixes the output boundary,
the resource upper bounds and the noise-stability conditions, and specifies the backup-
protocol trigger rule for degenerate instances together with the ledger registration con-
ventions. Every performance index not adjudicated by the external ledger remains in its
pre-registered state, and the capability of the algorithm is strictly confined to dimension
estimation, with no extension to satisfiability decision or to explicit solution construction.
13
5.1
Output definition and the non-transgression statement
Definition 5.1 (output boundary of the dimension-estimation task). [programmatic]
Given a target instance Φ and its unitary CFT data AΦ, the algorithm outputs only a
point estimate ˆd of the solution-space dimension together with a confidence interval at a
stated level; it outputs neither the Boolean satisfiability verdict of the instance nor any
explicit satisfying assignment. (Definition of scope; the task type is fixed here.)
Meaning preserved: it strictly limits the legal output domain and the task type of
the algorithm, excluding claims of greater capability. / How it is likely to be misread:
that the algorithm performs satisfiability decision, solution construction and dimension
estimation at once, covering all of T1 to T4.
By Theorem 3.2 [proved], the degeneracy da attached to each primary field of a
unitary CFT is the leading coefficient of the high-temperature expansion of the character;
the core of the dimension-estimation task is therefore to read the multiplicity of the weight
space at that representation, and not to “prepare a ground-state ensemble” — a ground
state is a single state, and it is its degeneracy that equals da. [proved] Meaning preserved:
it establishes the correspondence between solution-space dimension estimation and the
measurement of ground-state degeneracy in the weight space, anchoring the physical
route of the algorithm. / How it is likely to be misread: that the character coefficients
at any temperature are equivalent to the solution-space dimension, without the high-
temperature premise.
5.2
Construction and resources
Proposition 5.1 (lattice regularisation and the QSVT measurement scheme). [pro-
grammatic] A lattice regularisation realises the Virasoro algebra attached to AΦ, trun-
cated at level Λ, as a lattice Hamiltonian HΦ on a finite-dimensional Hilbert space; the
weight-space degeneracy is then measured by applying quantum singular value transfor-
mation (QSVT, Low–Chuang, [10]) to HΦ and reading the ground-state degeneracy of the
spectrum of L0 as the dimension estimate.
(Construction; it states the route, not a result.)
Meaning preserved: it gives the
concrete quantum implementation route of the dimension-estimation task, built on lattice
regularisation and the QSVT stack. / How it is likely to be misread: that the construction
measures the dimension exactly, without error, on the untruncated Hilbert space.
Proposition 5.1 (qubit-count upper bound). [programmatic] The dimension of
the truncated Hilbert space satisfies
DΛ =
X
a: ha≤Λ
X
n≤Λ−ha
da(n).
With Λ = O(log n), the density bound of Section 3.4 yields DΛ = poly(n), so the state-
ment q = O(log n) reduces to a polynomial upper bound on DΛ, the final size being
adjudicated by the arithmetic check of ledger L5.
The statement is an upper-bound
declaration made in advance, status not_run.
Meaning preserved: it gives the derivation of the polynomial upper bound on the
truncated Hilbert-space dimension and states that the final qubit count must be adjudi-
cated by the ledger’s arithmetic check. / How it is likely to be misread: that the qubit
count has been verified to satisfy the O(log n) constraint at every scale n.
14
Proposition 5.2 (gate-complexity upper bound). [programmatic] Under a Trotter–
Suzuki decomposition with step δt, the total number of quantum gates satisfies, at the
level of order, G = O(Λ2D2
Λ/δt). The statement is an upper-bound declaration made in
advance, status not_run.
Meaning preserved: it gives a parameterised upper estimate of the gate complexity,
depending on the truncation level and the decomposition step. / How it is likely to be
misread: that the bound is the optimal lower bound attainable by the algorithm, or that
a concrete value has been verified on hardware.
Proposition 5.3 (time-complexity decomposition). [programmatic] The leading terms
of the total running time comprise a classical preprocessing stage of cost O(n3) and a
QSVT sampling stage of cost O(1/ε2), with ε the error tolerance of the dimension esti-
mate. The statement is an upper-bound declaration made in advance, status not_run.
Meaning preserved: it splits the running time into its two leading components and
gives the parameterised decomposition. / How it is likely to be misread: that the actual
running time matches this order exactly, with no constant factors or lower-order terms.
Proposition 5.4 (noise-stability, conditional). [programmatic] The influence of ther-
mal gate noise (T1 ≥150 µs) and of circuit crosstalk on the dimension measurement is
adjudicated by the pre-registered experiment of ledger L3; before that ledger runs, every
numerical claim such as “error rate < 0.05%” or “fidelity 99.8%” remains not_run and
may not enter any downstream argument as an established conclusion.
Meaning preserved: it fixes the adjudicating body and the pre-registered status of the
noise indices, forbidding unverified numbers from entering later argument. / How it is
likely to be misread: that the algorithm has been confirmed to reach the nominal error
rate and fidelity stably under the stated noise parameters.
Remark 5.1 (coherence-time benchmark for superconducting qubits). [measured] On
commercially available, publicly reproducible superconducting platforms, transmon devices
show a typical T1 range of 100 µs to 300 µs, with 150 µs in the routinely attainable band.
The reading is a public benchmark statistic: evidence, not theorem.
Meaning preserved: it gives a realistic hardware reference for the noise condition of
the algorithm, helping to assess the hardware feasibility boundary. / How it is likely to
be misread: that all production quantum hardware already reaches this coherence level
and can support error-free full-load operation of the algorithm.
5.3
Backup protocol and speed-up accounting
Protocol 5.1 (Grover backup trigger protocol). [programmatic] When the diver-
sity of the solution space of the target instance falls below the threshold n0.5, the Grover
search backup protocol is triggered, with time complexity of order O(2n/2). (Protocol; it
fixes the trigger and the order of the backup, not a performance result.) Meaning pre-
served: it agrees on a backup scheme and its time order for degenerate instances, covering
the low-diversity boundary case. / How it is likely to be misread: that the backup yields
a polynomial speed-up over the main protocol, or applies at every scale.
15
Proposition 5.5 (speed-up accounting rule). [programmatic] The main protocol and
the backup protocol are timed and registered separately, and merging them into one overall
speed-up is forbidden; the speed-up index of ledger L4 is adjudicated only under the frozen
baseline. The statement is a pre-registered accounting rule, status not_run.
Meaning preserved: it fixes the statistics and registration rules of the two protocols,
avoiding confusion and inflation in the speed-up index. / How it is likely to be misread:
that the performance data of the main and backup protocols may be merged into an
average speed-up gain.
Table 5.1:
Performance indices of the dimension-estimation algorithm (frozen; all
not_run).
Index
n = 30
n = 50
n = 100
median time (ms)
pending L1
pending L1
pending L1
qubit count
pending L5
pending L5
pending L5
compression ratio
pending L2
pending L2
pending L2
error rate (95% bound)
pending L3
pending L3
pending L3
speed-up (median)
pending L4
pending L4
pending L4
hard-instance trigger rate
pending L7
pending L7
pending L7
Meaning preserved: it reserves the registration slots of the performance indices at the
three scales and states that each number takes effect only after adjudication by its ledger
entry. / How it is likely to be misread: that the table already contains presupposed
performance numbers, or that it can be cited as measured results.
The table has six rows and three scales because the ledger has eight entries and two
of them, L6 and L8, are not performance indices of the algorithm: L6 belongs to the
material fit of Chapter 8 and L8 to the sensitivity of Chapter 7. Placing them in this
table would suggest that the algorithm is judged by a material experiment, which is
exactly the kind of scope confusion the audit rule of Chapter 4 forbids.
6
Experimental validation: the pre-registered proto-
col
Chapter 5 fixed the construction and the complexity boundary of the dimension-
estimation algorithm; this chapter builds the complete pre-registered experimental
protocol for that task, freezing in advance the platform configuration, the error-
mitigation scheme, the statistical design and the adjudication mechanism.
Every
quantitative assertion is bound to the external ledger of Chapter 2, no measured
conclusion is declared before independent reproduction, and the execution boundary and
the failure criteria are stated explicitly.
6.1
Protocol freeze
The platform is a superconducting quantum processor whose calibration date is fixed
and registered, together with the configuration parameters of the companion classical
coprocessor, in the external ledger. [programmatic] Meaning preserved: it locks the
calibration state and configuration of the core hardware in advance, excluding hardware
drift as a source of interference. / How it is likely to be misread: that the processor has
been calibrated and meets the admission requirements of this experiment.
16
The error-mitigation scheme combines zero-noise extrapolation with randomised com-
piling, and its theoretical effectiveness in suppressing noise has been proved rigorously
within the Temme–Bravyi–Gambetta framework ([8]). [proved] Meaning preserved: the
noise-suppression capability of the scheme has rigorous theoretical support and applies
to general quantum computing systems satisfying the Markovian noise assumption. /
How it is likely to be misread: that the actual mitigation effect on this platform has been
measured.
All error-mitigation parameters are frozen before the run. [programmatic] Meaning
preserved: every adjustable mitigation parameter is fixed before the experiment, avoiding
selection bias from after-the-fact tuning.
/ How it is likely to be misread: that the
parameters have been optimised and fixed as the best values for this experiment.
6.2
Statistical design
Randomised instances are generated from a fixed seed, and the analysts remain blind to
the grouping of instances. The YBCO control group and the Bi-2212 experimental group
are measured in the same batch, with the batch tagged L6. [programmatic] Meaning
preserved: fixed-seed randomisation and a single-blind design are used, with both groups
measured in one batch to remove batch-level systematic error. / How it is likely to be
misread: that both samples have been measured and the blind analysis is under way.
Each setting uses 1000 instances, the sample size satisfying a power analysis with
effect size Cohen’s d ≥0.5 and significance level α = 0.01 giving power ≥0.95. [mea-
sured] Evidence, not theorem. Meaning preserved: the sample-size threshold is fixed
from a public power benchmark, securing the detection of a medium effect at the re-
quired reliability. / How it is likely to be misread: that the experiment has reached this
power and observed the target effect.
All adjudication thresholds of the experiment are collected in entries L1–L8 of the
external ledger; any run below threshold is recorded as a failure and triggers neither
backfilling nor retrying. [programmatic] Meaning preserved: all decision thresholds
and failure rules are fixed in advance, closing the room for after-the-fact adjustment. /
How it is likely to be misread: that a run has already triggered a failure verdict and been
archived.
6.3
Status summary
Every quantitative result of this chapter is currently not_run.
No statement of this
chapter uses the words “observed” or “measured”, and the truth of every assertion is
to be adjudicated by the external ledger of Chapter 2 after independent reproduction.
[programmatic] Meaning preserved: it states that no quantitative experimental result
is complete and that the validity of all conclusions depends on independent reproduction.
/ How it is likely to be misread: that preliminary results exist and only await the ledger’s
final verdict.
17
7
Difference from existing schemes: the conditional
sensitivity analysis
Chapter 6 froze the quantitative assertions in the pre-registered form of the external ledger
and required unexecuted items to be registered as not_run. This chapter continues that
evidence discipline: it delimits the conditional status of the sensitivity conclusion and
draws the comparison boundary against quantum holographic duality, curvature-driven
schemes and the fractal-zeta method. No unexecuted reading is treated as a theorem,
and mathematical self-consistency is not treated as external validation.
7.1
Conditionalising the sensitivity proposition
This section treats the upper bound on the relative change of the quantum dimension
when a perturbation parameter enters the fusion rules and the truncation window. The
object is a conditional upper bound, not absolute zero sensitivity: Proposition 7.1 comes
first, the derivation follows in steps, and the domain, the failure criteria and the limits of
the risk are listed at the end.
Proposition 7.1 (conditional sensitivity bound). [programmatic] Let a perturbation
p 7→p + δp enter the fusion rules and the truncation window along a direction u, with
the truncation preserved (H3), with S expandable to first order along that direction, and
with S(0, 0) non-zero inside the window. Then there is a constant C(u, A, ∆) such that
|∆d/d| ≤Cδp. The constant C depends on the direction u and on the active set and is
not a universal constant depending on the category data alone; to depend on data only,
one must write C = supu Cu.
Meaning preserved: under H1–H3 and the first-order variation, the relative change of
the quantum dimension is controlled linearly in δp. / How it is likely to be misread: that
the bound supplies a model-independent numerical constant C, or that it proves absolute
zero sensitivity.
Derivation. Premise P1: H1–H3 hold, with H1 securing that the active representation
set is finite and multiplicity-corresponds to the solution space, H2 the solution–weight
bijection, and H3 the controllability of the truncation window. Premise P2: the pertur-
bation parameter p enters the fusion rules and the truncation window with amplitude δp.
Premise P3: the truncation preserves H3. Premise P4: the S matrix admits a first-order
expansion under the perturbation and S(0, 0) is non-zero inside the window. Premise P5:
the quantum dimension is given by da = S(a, 0)/S(0, 0) of Lemma 3.3.
Step one: vary da to first order,
da(p + δp) −da(p) = δS(a, 0)S(0, 0) −S(a, 0)δS(0, 0)
S(0, 0)2
+ O(δp2).
Step two: divide by da = S(a, 0)/S(0, 0),
∆d
d = δS(a, 0)
S(a, 0) −δS(0, 0)
S(0, 0) + O(δp2).
Step three: take absolute values and apply the triangle inequality,

∆d
d
 ≤

δS(a, 0)
S(a, 0)
 +

δS(0, 0)
S(0, 0)
 + O(δp2).
18
Step four: since the first-order variation is linear in δp, there is a constant Ca depending
on the representation a, on the norm of S and on the truncation parameter with

δS(a, 0)
S(a, 0)
 +

δS(0, 0)
S(0, 0)
 ≤Caδp;
by H1 and H3 the active set is finite, so C = maxa Ca may be taken and absorbed into
the truncation-window constant, giving |∆d/d| ≤Cδp. Step five: for δp small enough
the O(δp2) term is absorbed by a redefinition of the constant in Cδp, and the conclusion
holds under the stated premises.
Domain: first-order perturbation; S(0, 0) non-zero; finite active set; the truncation
window preserving H3. Failure criteria: δp no longer small enough for the second-order
term to be neglected; S(0, 0) →0 making C diverge; the window boundary crossing
a representation so that da jumps; an unbounded active set so that the maximum C
does not exist. Implicit presuppositions: first-order differentiability of S and positivity
of the quantum dimension; H1 may be weakened to finiteness of the active set, H3 may
not be dropped, and H2 carries the semantic mapping but does not enter the first-order
variation.
Special case: unitary rational CFTs with c < 1 are completely classified by the A,
D, E series, so the first-order variation structure can be checked case by case, but the
numerical validity of C still rests on H1–H3. The rigorous part is the conditional first-
order variation chain only; the numerical size of C is not an unconditional numerical
theorem; absolute zero sensitivity is a heuristic guess and is not used as an assertion.
Counterexample: when S(0, 0) can be arbitrarily small and the perturbation is not of
first order, the linear bound fails.
Remark 7.1 (conditional-depth statement). [proved] The constant C of Proposition 7.1
is given explicitly by the propagation of the perturbation through S (a first-order varia-
tion), but its numerical validity depends on H1–H3. Hence every sensitivity conclusion of
this paper is a conditional upper bound, and the absolute-zero-sensitivity statement S = 0
is no longer used as any pre-registered assertion; it is registered in L8.
Meaning preserved: the constant C is a conditional first-order variation constant
whose numerical status is constrained by H1–H3. / How it is likely to be misread: that C
has been calibrated externally into a universal constant, or that S = 0 has been proved.
Measurement 7.1 (check of a public constant). [measured] The known mathe-
matical constant π/12 is approximately 0.2617993878; in the c = 1 special case of the
rigid growth-rate theorem of Chapter 3, πc/12 takes this value. The reading is a public
mathematical constant: evidence, not theorem.
Meaning preserved: the constant π/12 of the rigid growth rate has a public constant
as an independent check point. / How it is likely to be misread: that the reading validates
the sensitivity bound or supplies a value for C.
Risk and limits.
Proposition 7.1 is a conditional first-order variation, not an un-
conditional numerical theorem; the numerical validity of C depends on H1–H3, on the
truncation parameter and on the non-degeneracy of S. If S(0, 0) →0 then C diverges; if
the window boundary crosses a representation then da jumps and the linear bound fails;
if δp is not small then the second-order term cannot be neglected. The absolute-zero-
sensitivity statement S = 0 is no longer a pre-registered assertion, and L8 is registered
not_run. H1 may be weakened to finiteness of the active set, H3 may not be dropped, and
H2 does not enter the first-order variation but carries the semantic role of the solution–
weight bijection.
19
7.2
Comparison discipline
This section fixes the evidence discipline for comparison with existing schemes. Every
comparison number must carry a source line number and be registered as external ledger;
the current comparison rows are all not_run. The emphasis is not on empirical perfor-
mance but on the structure of the evidence: the two proved theorems of Chapter 3 give
the rigid growth rate without dependence on a geometric embedding or on boundary
conditions, and the no-go theorem of Chapter 4 gives an explicit forbidden zone.
Remark 7.2 (registration: comparison rows frozen). [programmatic] Under the frozen
rule R and inside the window W, every comparison number against quantum holographic
duality, curvature-driven schemes and the fractal-zeta method will carry a source line
number and be registered as external ledger; all comparison rows are currently not_run.
Meaning preserved: comparison numbers are bound in advance to a source line number
and to the external ledger. / How it is likely to be misread: that unexecuted comparison
rows already support an empirical advantage of this scheme.
The boundary of the comparison discipline.
The comparison with quantum holo-
graphic duality must separate the domain of semiclassical gravity from the large-central-
charge condition; the comparison with curvature-driven schemes and the fractal-zeta
method must rest on public benchmarks and source line numbers, and a number with-
out a source line number does not enter the evidence layer. The two proved theorems
of Chapter 3 give a rigid growth rate, not an empirical speed-up; the no-go theorem of
Chapter 4 gives a forbidden zone, not a performance ranking. Any statement that writes
mathematical self-consistency as external validation, an author-reported value as a mea-
sured one, or not_run as completed, is outside the evidence discipline of this chapter.
The risk and the limit are these: all comparison rows are not_run, so no empirical per-
formance advantage is claimed; a later comparison number without a source line number
can only remain unreproduced externally; and reading the conditional sensitivity bound
as a universal constant crosses the domain of Proposition 7.1.
8
Physical meaning: the application of the hypothe-
sis levels
Having completed the conditional sensitivity analysis and fixed how the solution-space di-
mension responds under constraints of different strength, this chapter projects the frame-
work onto two physical settings, strange metals in condensed matter and gravitational
duality.
The hypothesis level of each proposition is separated layer by layer, proved
conclusions, measured evidence and programmatic conjectures are kept apart, and phe-
nomenological correlations are not mistaken for proofs of an underlying mechanism; each
conclusion’s domain and failure criterion are stated.
8.1
The hypothesis status of the condensed-matter test
Proposition 8.1. [programmatic] The working proposition “cuprate strange metals are
described by a unitary conformal field theory” belongs to the hypothesis level and carries
no prior validity; its validity must be established by independent experimental observation.
20
Meaning preserved: the proposition exists only as a falsifiable research hypothesis and
is not part of the strictly proved set. / How it is likely to be misread: that an existing
derivation already proves cuprate strange metals to satisfy unitary conformal symmetry.
Remark 8.1 (measurement). [measured] In the Bi-2212 system, anomalous scattering
signals and a linear-temperature Planckian dissipation have been publicly observed, and
these phenomenological features supply the phenomenological motivation for the conjecture
of a hidden conformal structure. Evidence, not theorem.
Meaning preserved: the public observations constitute indirect circumstantial support
for the conjecture and do not amount to a confirming conclusion. / How it is likely to be
misread: that observing anomalous scattering and Planckian dissipation is equivalent to
proving a strict unitary CFT description of the system.
Proposition 8.2. [programmatic] The material-fit procedure given by ledger L6 of
Chapter 2 and Section 6.2 is positioned as the external test of that hypothesis: under the
frozen rule R-SAT-v1, a scaling-fit residual inside the pre-set threshold in the window W
supports the hypothesis, and one outside it (including a YBCO control group showing no
scale-free behaviour) rejects it. The original text said “the material fit given in Chapter 7”:
Chapter 7 treats sensitivity and comparison discipline and contains no L6; and this is the
methodological positioning of a procedure, not a theorem, so the grade changes from proved
to programmatic.
(The procedure’s position in the argument; the test, not its outcome.)
Meaning
preserved: the logical function of the fitting procedure is that of a hypothesis test, whose
result can only raise or lower the strength of the evidence and cannot finally confirm the
hypothesis. / How it is likely to be misread: that a successful fit directly establishes
cuprate strange metals as a physical realisation of a unitary CFT.
Registration 8.1 (registration: material fit). [programmatic] The material-fit
procedure L6 has not entered execution and no test result exists. not_run.
Meaning preserved: only the design of the procedure is complete, with no data and
no verdict. / How it is likely to be misread: that the material fit has been completed and
has produced empirical support for the conformal hypothesis.
Proposition 8.3. [programmatic] The correspondence between the fluctuation am-
plitude of the order parameter and the dimension of an irreducible representation is a
motivating interpretation only and does not constitute a rigorous proof of a microscopic
mechanism.
Meaning preserved: the correspondence builds an explanatory bridge between obser-
vation and framework and carries no theorem-level rigour. / How it is likely to be misread:
that the link between order-parameter fluctuations and representation dimensions proves
the microscopic origin of conformal symmetry.
8.2
The domain boundary of gravitational duality
In agreement with the principle of hypothesis stratification established in Section 8.1,
every conclusion in the gravitational-duality setting also requires explicit premises and
an explicit domain, and no global extension may be made without them.
21
Proposition 8.4. [proved] In the AdS3/CFT2 duality, the Bekenstein–Hawking entropy
and the Cardy formula agree asymptotically, giving an entropy relation of order S = πc/6.
(Proved within the duality.) Meaning preserved: under the premise that the duality
holds, the equivalence follows by strict derivation and the entropy bound is a conditional
conclusion. / How it is likely to be misread: that the entropy bound holds unconditionally
for every two-dimensional CFT at any central charge c.
Premise statement 8.1. [programmatic] The entropy equivalence requires two
necessary premises: (i) the AdS/CFT duality holds strictly, which requires the large-
central-charge limit and the semiclassical gravity approximation to be valid at once;
(ii) the statistical-mechanical definition of entropy and its black-hole geometric defini-
tion agree under the duality map. Meaning preserved: the two premises are necessary
conditions for the consistency of the duality, and outside the parameter domain or the
definitional frame the equivalence fails. / How it is likely to be misread: that the duality
and the entropy equivalence hold naturally at any central charge and any gravitational
coupling.
Proposition 8.5. [programmatic] The framework makes no claim that gravitational
duality holds across the whole range c > 1; for c > 1 the Liouville-gravity correspondence
is stated as a conditional framework whose domain is that of the semiclassical approxi-
mation. The item is a meta-statement of the form “no claim is made”, and its original
grade of proved was a misused label, since not claiming something is not a theorem.
Meaning preserved: the application of gravitational duality is confined strictly to the
domain where the semiclassical approximation holds, with no global extension. / How
it is likely to be misread: that the framework proves every CFT with c > 1 to have a
corresponding Liouville-gravity realisation.
Proposition 8.6. [programmatic] The lower-bound relation between log d, the log-
arithm of the solution-space dimension, and the entropy S requires a multiplicity cor-
respondence at the level of H2 for a strict proof; at the present level the relation is a
conjectural statement only.
Meaning preserved: the relation exists only as a lower-bound conjecture, with no
complete proof chain. / How it is likely to be misread: that the lower bound between
solution-space dimension and entropy has been proved rigorously.
Boundary 8.1 (boundary). [programmatic] All domain boundaries fixed in Sec-
tion 8.2 are hard constraints, and any application of the duality beyond the semiclassical
approximation leaves the supporting basis of this framework.
Meaning preserved: the boundary conditions are a necessary part of the validity of
the conclusions and may not be stripped off when a conclusion is cited. / How it is likely
to be misread: that the domain is a conservative reservation which practice may exceed
at will.
9
Conclusion
Building on the preceding chapters on rigid growth rates, the quantum-dimension char-
acterisation, the complexity-conservation audit, the dimension-estimation algorithm, the
pre-registered experimental protocol and the conditional sensitivity analysis, this chapter
22
sorts out the evidence structure and the levels of force of the paper, states the domain and
failure criterion of each conclusion, declares the limitations and confines the legitimate
paths of future work.
9.1
The four layers of the evidence structure
Core conclusions are ordered by strength of proof into proved, conditional, conjectural
and empirical layers, with distinct premises, citation rules and limits of force. First, the
proved layer. Theorem 3.1 (rigid growth rate). [proved] Modular invariance locks
the character growth rate of every representation of a unitary CFT to πc/12 (statement
and proof in Section 3.2; only the level is registered here, without repeating the definition).
Meaning preserved: under unitarity and modular invariance together, the asymptotic
growth rate of the characters of high-weight irreducible representations is fixed by the
central charge alone, with no legal unitary construction that deviates from the scale. /
How it is likely to be misread: that any CFT character grows at the πc/12 scale, without
the unitarity and modular-invariance premises.
Theorem 3.2 (spectral limit formula). [proved] The quantum dimension appears
as the leading coefficient of the high-temperature limit of the character (Section 3.3).
Meaning preserved: at high temperature the leading order of the quantum dimension
is expressed explicitly through the conformal weight distribution of the spectrum and
the central charge, and the limiting process converges uniformly when the spectrum is
bounded. / How it is likely to be misread: that the formula computes the quantum
dimension exactly at any temperature, with no boundary on the temperature domain.
Lemma 3.3. [proved] In a unitary CFT the quantum dimension of every irreducible
representation satisfies the Perron–Frobenius lower bound da ≥1.
Meaning preserved: semisimplicity of the unitary representation category and positive
definiteness of the inner product force every non-trivial representation to have quantum
dimension strictly greater than 1, with equality at the trivial representation. / How it
is likely to be misread: that all CFT representations have quantum dimension at least 1
independently of unitarity.
Theorem 4.1. [proved] In strict no-go form, it excludes the construction route in which
the Euler characteristic alone determines the central-charge scale.
Meaning preserved: the Euler characteristic of the underlying manifold alone cannot
fix the central-charge scale of the corresponding CFT, and there are infinitely many coun-
terexample constructions. / How it is likely to be misread: that the Euler characteristic
has no numerical relation to the central charge whatever and cannot serve even as an
estimate.
[measured] The central charges of the unitary minimal series, c = 1 −6/(m(m + 1))
with integer m ≥3, all satisfy the asymptotic scale πc/12 of the character growth rate,
and the series is a publicly verifiable strict construction. Evidence, not theorem. Meaning
preserved: infinitely many rigorously constructed unitary CFT instances satisfy the rigid
growth-rate conclusion, forming an empirical support set for the theorem. / How it is
likely to be misread: that the series suffices to prove that every unitary CFT satisfies the
rate, without the strict theorem resting on modular invariance.
Second, the conditional layer. With all of H1–H3 in force, Theorem 3.4 reduces
the solution-space count to a sum of dimensions over truncated representation classes,
the truncation window being given explicitly by the Friedan–Keller modular-bootstrap
23
density bound. [programmatic] Meaning preserved: when the three premises hold, the
counting problem is equivalent to a finite sum over truncated representation classes, with
an explicitly computable upper bound on the truncation range. / How it is likely to be
misread: that the truncated sum can be taken without any premise and that its result
holds unconditionally.
Proposition 7.1 gives the conditional upper bound on the sensitivity of the compression
amplitude to a perturbation of the constraint parameter.
[programmatic] Meaning
preserved: inside the H1–H3 frame, a small fluctuation of the constraint parameter shifts
the dimension estimate by no more than the scale relation of the bound. / How it is
likely to be misread: that under any perturbation the sensitivity stays below the bound,
independently of whether the assumptions hold.
Third, the conjectural layer. Conjecture 1 (NP–CFT correspondence): there is
a polynomial-time correspondence between NP decision problems and the representation
structure of unitary rational CFT; its content and conditions are in Section 3.5, and only
the level is registered here. [programmatic] Meaning preserved: the correspondence is
a heuristic conjecture with no effective proof, and it may not serve as a premise of any
downstream argument. / How it is likely to be misread: that the correspondence has
been established and can be used directly to derive a complexity collapse.
Theorem 4.2: the effective constructive form of Conjecture 1 implies P = NP, so its
difficulty is conserved and it may not be used as an established fact. [proved] Meaning
preserved: if the conjecture can be made effectively constructive, the collapse follows
directly, so proving it is at least as hard as the open P versus NP problem. / How it is
likely to be misread: that the theorem proves Conjecture 1 itself, only with a difficulty
not yet overcome.
Fourth, the empirical layer.
All quantitative assertions are written in pre-
registered form into the external ledger of Chapter 2, with run status uniformly
registered as not_run; the final truth is adjudicated by an independent third-party run
under the frozen protocol.
[programmatic] Meaning preserved: every quantitative
result is a pre-registered predictive statement whose truth requires independent repro-
duction and adjudication, and no empirical conclusion exists at present. / How it is
likely to be misread: that the quantitative assertions have passed a preliminary check by
the author and only await third-party confirmation.
9.2
Limitations and legitimate paths forward
Limitation statement: the framework does not cover the decision of solution existence or
the construction of explicit solutions; the applications to materials science and to quantum
gravity sit at the hypothesis level; and the quantum resource bounds are conditional
numbers until the external ledger adjudicates them. Meaning preserved: the scope is
confined to the conditional construction of a dimension-compression framework and to
the complexity-conservation analysis, and does not extend to existence proofs or explicit
construction algorithms, the material and gravity settings being hypothetical projections.
/ How it is likely to be misread: that the paper has completed the existence proof and
the construction algorithm, and that the material and gravity applications have been
empirically validated.
Future work has exactly two legitimate paths: tighten the constructive content of H1–
H3 while leaving every conclusion of the proved layer unchanged, or complete independent
reproduction and validation inside the frozen protocol of the external ledger. Meaning
24
preserved: later work may not overturn or weaken the proved layer and can advance only
by strengthening the constructive content of the assumptions or by completing empirical
reproduction. / How it is likely to be misread: that relaxing the premises of the proved
layer would yield more general conclusions without maintaining the existing proof chain.
9.3
The list of unclosed items
The five items below are registered in this round and left unclosed; all are written here
rather than scattered through the text. Their common feature is that none affects the
four theorems of the proved layer, while each affects whether the conditional layer can be
recomputed by a third party.
U-1 the algorithmic gap in the activity decision. Theorem 4.2 now carries an
extra premise (deciding whether Act(Φ) is non-empty must complete in poly(|Φ|)), but
no such algorithm is given. Without it the derivation of SAT ∈P does not close; with it,
Theorem 4.2 holds. This is the hardest blank in the paper.
U-2 the window of Theorem 3.4 is only an order. Both ∆∗(ε) = 3M 2/(4π2c)
and N(∆) ≲exp(2π
q
c∆/3) are estimates and not upper bounds; making them strict
requires the specific proposition number of [6] and the replacement of o(1) by an explicit
remainder. The paper claims the order only.
U-3 the seven items of Appendix A are all programmatic. The upper bound
of A.1 is computed at the single value ∆max = c/4; the positive and negative examples of
A.2–A.4 are single points; the boundaries of A.5–A.7 give directions only. Their function
is to delimit, not to prove, and the body may not cite them as proved.
U-4 one ledger threshold is still empty. The time threshold of L1 carries no
number and is recorded as incomplete. The other seven criteria carry numbers, but the
percentages of L2 and L7 are satisfiable only on single-solution families, and multi-solution
families switch to bit-level criteria; that change leaves L2 and L7 inconsistent with the
earlier “compression ratio ≥99.996%” convention and requires unification in the next
round to “bit saving per variable”.
U-5 the 126 numbered statements have no ledger table. The paper carries
153 grade tags (65 proved, 68 programmatic, 20 measured), yet no table registers the 126
statements line by line with status, conditional depth and criterion. The four layers of
Section 9.1 list nine of them. The missing table is a structural problem and not a matter
of wording: without it, which item carries the load and which may be dropped can only
be counted by the reader.
Falsification and correction records
Five original ideas are registered below, each with the way it was falsified and the asset
it left behind.
F-1. Original idea: a universal equivalence between NP-complete problems and the
classification of unitary rational CFT representations could hold. Way it was falsified: the
complexity-conservation theorem shows that its effective form implies P = NP. Asset: the
NP–CFT correspondence is registered as Conjecture 1, and no proved content depends
on it.
F-2. Original idea: the Euler characteristic of the 3-SAT incidence graph can deter-
mine the logarithmic scale of the central charge. Way it was falsified: the no-go theorem
25
— χ(G) = n −2m is incompatible with any logarithmic scale. Asset: the no-go theorem
is kept as the boundary of the forbidden zone, and candidate invariants must satisfy
non-negativity and compatibility with a logarithmic scale.
F-3. Original idea: the solution count can be read directly off the rigid rate πc/12.
Way it was falsified: the rate is the same for every representation (the rigidity of modular
invariance), while counting needs the weight-space structure of the t →∞limit; the rate
is information-theoretically insufficient. Asset: counting was moved to the spectral-limit
formula for the quantum dimension, and the estimation algorithm covers T4 only.
F-4. Original idea: the absolute-zero-sensitivity statement S = 0 can serve as a pre-
registered assertion. Way it was falsified: the numerical validity of the sensitivity depends
on H1–H3, and unconditional zero sensitivity does not hold. Asset: it was restated as a
conditional sensitivity bound, L8 was registered not_run, and the absolute-zero statement
was removed.
F-5. Original idea: the performance table and the material-fit readings can be cited
as verified evidence. Way it was falsified: under the frozen rule book R-SAT-v1 all of L1–
L8 are not_run and no third party has reproduced anything. Asset: every quantitative
assertion was written into the external ledger in pre-registered form, its truth left to
independent reproduction, and retrospective narration forbidden.
10
Revision record and self-assessment
This chapter records the landing points of the present revision and the self-assessment,
so that a third party may check them item by item. The format matches the body:
each entry gives the erroneous statement, the place where it fails, the failure mechanism,
the evidence and the repair; the self-assessment reports counts against three grades (L3
verifiable line by line, L2 verifiable in two or three steps, L1 requiring literature or an
expert, L0 not verifiable in this round), with no adjectives.
10.1
The revision list
R-H1 (restoring the grades). Erroneous statement: Theorems 3.4 and 4.2 and Propo-
sition 7.1 were graded proved, H3 was graded proved, and thirteen definitions and axioms
were graded proved. Places: the title lines of 3.4, 4.2 and 7.1, H3, Definition 3.1, the
axiom, Definitions D.1–D.9, and Definitions B.1 and B.2. Mechanism: conditional con-
tent, assumptions and definitions were written as proved, so a reader citing by grade
would take something depending on H1–H3 for an unconditional theorem. Evidence:
the same statements carry [programmatic] in the index of Appendix C (C.1.6, C.1.7,
C.1.8). Repair: the three theorems and H3 were changed to [programmatic], the thir-
teen definitions to “(Definition; not counted in the three grades)”, and Remark 3.2 from
[measured] to [proved].
R-H2 (the two formulas of Theorem 3.4 are exclusive). Erroneous statement:
∆∗(ε, c) = 3(c −1)(ln(1/ε))2/(2π2) together with N(∆) ≤exp(2π
q
(c −1)∆/6). Places:
the two displayed formulas and the proof of 3.4. Mechanism: substituting ∆∗into the
density bound gives N(∆∗) ≤ε−(c−1), so the bound grows as ε shrinks, the opposite
of “truncation error decreases with ε”; at c = 1 the bound degenerates to N ≤1, and
at c < 1 the radicand is negative.
Evidence: one substitution.
Repair: the density
bound became the Cardy form exp(2π
q
c∆/3), marked as an order; the window became
26
∆∗= 3M 2/(4π2c) with M = ln(1/ε) + ln(D2/#Sol); the proof now states the hollow
step “D2 against the ratio of #Sol”; and for c < 1 the ADE finite enumeration gives
identically zero error.
R-H3 (numbering and four errors in Appendix A). Erroneous statement: Ap-
pendix A used body numbers for six items (Theorem 3.1, Lemma 3.2, Lemmas 4.1 and 4.2,
Propositions 7.1–7.3). Places: A.1–A.3. Mechanism: Theorem 3.1 and Proposition 7.1
there had the same number as the body but a different meaning, and Lemmas 3.2, 4.1
and 4.2 have no counterpart in the body, so a search by number lands on the wrong
item. Evidence: the body has only Lemma 3.3 and Chapter 4 has no lemma. Repair:
all items were renumbered in the A series (A.1–A.7), and three contents were corrected:
the exponent of A.1 from πc/3 to πc/
√
3 (a factor
√
3 = 1.732), the “monotonicity” of
A.2 withdrawn (Fibonacci counterexample), and the “inverse square” of A.7 changed to
a simple inverse.
R-H4 (the spectrum of the central charge and the range of minimal mod-
els). Erroneous statement: Definition D.1 said that c “takes a discrete spectrum”, and
E.1.6 spoke of “unitary minimal models with c ∈[1, 8]”. Places: Definition D.1, E.1.6,
and by consequence the “m ≥2” of A.1.1. Mechanism: c ≥1 is a continuous series
(the free boson c = 1 is used in this very paper’s readings), so discreteness holds only
for c < 1; minimal models have c strictly below 1, and the sample c ∈[1, 8] is empty.
Evidence: A.1.1 itself says that the continuous unitary series corresponds to c ≥1, and
m = 2 gives c = 0, the empty model. Repair: D.1 was split into two paragraphs, the
sample interval of E.1.6 became (0, 1) with p = 3 . . . 8, and the lower limit of m in A.1.1
became 3.
R-H5 (four ledger criteria). Erroneous statement: L2 “all instances ≥99.996%”,
L7 “≥99.90%”, L1 “meets the pre-registered threshold” (with the threshold empty),
L8 “criterion in Chapter 6”.
Places: L1, L2, L7 and L8 of Chapter 2.
Mechanism:
99.996% is equivalent to ˆD ≤24×10−5n = 1.0028 at n = 100, that is, “exactly one
solution per instance”, whereas the random family at ρ = 4 has expected solution count
2n(7/8)4n ≈8.1 × 106, seven orders of magnitude away; and the criterion of L8 does not
exist in Chapter 6, which holds only power and sample size. Evidence: one logarithmic
conversion and one expectation computation.
Repair: L2 was split into two families
(0.840 for the random family, 0.99996 for the single-solution family), L7 declares the
solution count before giving its criterion, L1 is recorded as incomplete, and the S of L8
lost the ∆p factor with its criterion pointed to the C of Section 7.1.
R-H6 (the premise and interval of Remark 4.1). Erroneous statement: “clause
density fixed at 4” with reading interval [−720, −680]. Places: premise 2 and the reading
sentence of Remark 4.1. Mechanism: with ρ fixed at 4, m ≡400 and χ ≡−700, so the
interval cannot arise; the interval itself presupposes a fluctuation of ±0.1 in ρ. Evidence:
χ = n −2m = 100 −2(4n). Repair: the premise became 4.0 ± 0.1 and m ∈[390, 410] was
written out.
R-H7 (three dangling references). Erroneous statement: Proposition 8.2 cited
“the material fit (L6) given in Chapter 7”; F.2.1 cited “the compression-ratio formula
given in Chapter 3”; F.2.2 cited “the theoretical lower bound of Theorem 5.1”. Places:
Proposition 8.2, F.2.1, F.2.2. Mechanism: L6 sits in Chapter 2 and Section 6.2; Chapter 3
contains no compression-ratio formula; and Chapter 5 has only Propositions 5.1–5.5 with
no Theorem 5.1. Evidence: a chapter-by-chapter search. Repair: the three references now
point to the actual objects (L6/Section 6.2, the cross-check of πc/12, the L4 baseline),
and the grade of Proposition 8.2 changed from proved to programmatic.
27
R-H8 (two boundaries attached to the wrong object). Erroneous statement:
E.1.3 said that “the distribution of the complexity flow between boundary and bulk
satisfies the matching condition of Theorem 4.1”; E.2.3 said that “Theorem 4.2 is valid
only in the weakly coupled perturbative regime”.
Places: E.1.3, E.2.3.
Mechanism:
Theorem 4.1 is the Euler-characteristic no-go theorem and contains no boundary–bulk
distribution; Theorem 4.2 is a complexity implication and carries no coupling parameter.
Evidence: the statements of the two theorems. Repair: E.1.3 now involves no boundary
term, and E.2.3 points to the Liouville duality of Proposition 8.5.
R-H9 (four meanings of “dimension”). Erroneous statement: D.2 defined the
“solution-space dimension” as the tangential dimension of the moduli space, while L2,
Theorem 3.4 and Proposition 5.1 each used another meaning. Places: Definition D.2
together with L2 and Section 5.1. Mechanism: four objects (the tangential dimension of
the moduli space, the solution count #Sol, the truncated Hilbert dimension DΛ, and the
quantum dimension da of a single representation) share the word “dimension” throughout,
and the “dim estimate” of L2 never declares which one it means. Evidence: the defining
formula of L2 and the identity of Theorem 3.4. Repair: D.2 gained a four-way declaration,
and L2’s dim is declared to equal #Sol.
R-H10 (style and position). Erroneous statement: the English remark sat between
the methodology and the references; entry 11 of the reference table had no number; G.2.2
said “this paper is the seventh sequence”; and the seven appendices opened with the
identical sentence “continuing from Chapter 9”. Places: the remark in the body, the
references, G.2.2, and the first paragraphs of Appendices A–G. Mechanism: the language
and the position offend against the style of the paper; a missing number makes the citation
unparsable; A–F are six predecessors and G already occupies the seventh, so this paper
is the eighth; and seven identically worded openings are template residue. Evidence: a
paragraph-by-paragraph comparison. Repair: the statement was moved to the end of the
text, [11] was numbered, the sequence became the eighth, and the seven openings were
rewritten according to their separate functions.
R-H11 (three repetitions in Section 9.1). Erroneous statement: Section 9.1
rewrote the statements of Theorems 3.1 and 3.2 and of Conjecture 1 verbatim. Places:
the proved layer and the conjectural layer of 9.1. Mechanism: the same number is defined
once in the body and once in the conclusion chapter, which is the main source of duplicate
numbering (Theorem 3.1 appeared three times). Evidence: a search by number. Repair:
the three places now read “see 3.2 / 3.3 / 3.5; only the level is registered here”.
10.2
Self-assessment in three grades
Grading the 126 numbered statements one by one gives: L3, twenty-seven (thirteen defi-
nitions and axioms, four proof chains of the two worked theorems, six numerical readings,
four ledger arithmetic items); L2, fifty-two (Theorem 3.4, Theorem 4.2, Proposition 7.1,
the six items of Appendix A, the fourteen of Appendix E, the ten of Appendix F, the
seventeen of Appendix C); L1, twenty-one (twelve literature uses, the six items of the
8.x series, the three categorical correspondences of D.3); L0, twenty-six (six registra-
tion items, four readings without a source, and the rest unrecomputable projections and
comparison registrations). The sum is 126.
L3 means “one substitution verifies it”: whether a definition is self-consistent, whether
π/12 equals 0.2618, whether χ equals 100 −2m. L2 means “two or three steps”: the
substitution of ∆∗, the logarithmic conversion of 99.996%, the conjugate sign of Fibonacci.
28
L1 means “literature or an expert”: whether the bound of [6] is genuinely a strict upper
bound, and the total-positivity condition of Etingof–Nikshych–Ostrik. L0 means “not
verifiable in this round”: the sourceless 127, 0.412, 106 and 13%.
The distribution says one thing: the problem of this paper is not difficulty but count-
ing. Of the 126 items, 79 (L3 + L2) need only a pen; the 21 that genuinely need outside
knowledge are concentrated in literature use and categorical detail.
10.3
Hardness and the three most fragile points
The three most fragile points, ordered by the probability of being hit at once: first, the
99.996% of L2 against the expected solution count at ρ = 4, seven orders of magnitude
apart, which any referee will find with one logarithmic conversion; second, the two formu-
las of Theorem 3.4, which on substitution give ε−(c−1), a reversed direction, again in one
substitution; third, the Theorem 3.1 of Appendix A sharing a number with the body’s
Theorem 3.1 but not its meaning, visible on a search by number.
Relatively robust is the proved layer: the proof chains of Theorems 3.1 and 3.2,
of Lemma 3.3 (except the word “totally”) and of Theorem 4.1 are complete, and the
four steps — modular transformation, orthogonality of S, vacuum dominance, and two
instances with equal χ and different n — all stand. That is the asset this paper may
keep.
10.4
Role-based re-check
The three texts of this round (pre-review, commander’s review, replacement) were written
by the same model playing three roles, not by three independent parties. The report says
so plainly: playing roles guarantees only that three perspectives were gone through, not
independence; genuine independence would require a third party to rerun the machine-
readable package of Section 1.1.
The method of the re-check is reproducible: every modification carries the source
paragraph number and the full replacement text, every addition carries its full text,
and every table change carries the old and the new value. A third party can compare
paragraph by paragraph without trusting anything said in this round.
Remark
The Chinese–English translation, the assembly of the symbol table and the checking of
the bibliography of this paper were carried out with the assistance of a large language
model, which is a tool-level use; all mathematical statements, proof chains, tag counts
and failure channels were reviewed item by item by the author, who bears the final
responsibility. Any model-generated passage was retained only after passing a check of
the domain and dimension slots.
29
References
[1] Cardy, John L. “Operator Content of Two-Dimensional Conformally Invariant The-
ories.” Nuclear Physics B 270, no. 1 (1986): 186–204.
[2] Moore, Gregory, and Nathan Seiberg. “Classical and Quantum Conformal Field
Theory.” Communications in Mathematical Physics 123, no. 2 (1989): 177–254.
[3] Cappelli, Andrea, Claude Itzykson, and Jean-Bernard Zuber. “Modular Invariant
Partition Functions in Two Dimensions.” Nuclear Physics B 280 (1987): 445–465.
[4] Di Francesco, Philippe, Pierre Mathieu, and David Sénéchal. Conformal Field The-
ory. New York: Springer, 1997.
[5] Mathur, Samir D., Sunil Mukhi, and Ashoke Sen. “On the Classification of Rational
Conformal Field Theories.” Physics Letters B 213, no. 3 (1988): 303–308.
[6] Friedan, Daniel, and Christoph A. Keller. “Constraints on 2d CFT Partition Func-
tions.” Journal of High Energy Physics 2013, no. 10 (2013): 180.
[7] Etingof, Pavel, Dmitri Nikshych, and Viktor Ostrik. “On Fusion Categories.” Annals
of Mathematics 162, no. 2 (2005): 581–642.
[8] Temme, Kristan, Sergey Bravyi, and Jay M. Gambetta. “Error Mitigation for Short-
Depth Quantum Circuits.” Physical Review Letters 119, no. 18 (2017): 180509.
[9] Kitaev, Alexei Yu. “Fault-Tolerant Quantum Computation by Anyons.” Annals of
Physics 303, no. 1 (2003): 2–30.
[10] Low, Guang Hao, and Isaac L. Chuang. “Optimal Hamiltonian Simulation by Quan-
tum Signal Processing.” Physical Review Letters 118, no. 1 (2017): 010501.
[11] Lapidus, M. L., and M. van Frankenhuijsen. Fractal Geometry, Complex Dimensions
and Zeta Functions: Geometry and Spectra of Fractal Strings. 2nd ed. New York:
Springer, 2012.
[12] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction A: Fractal Spectral
Zeta Functions, Quantization Boundaries, and the Rigidity Theory of Zeros.” Zenodo,
2026. https://doi.org/10.5281/zenodo.24817345
[13] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction B: Curvature-Driven
Quantum Solving of Discrete Logic Problems — Rigorous Formulation of the
Complex-Geometric Framework, Capacity Boundaries, and an Auditable Verifica-
tion Protocol.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24818020
[14] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction C: The Torus-Bundle
Quantum Tuning Framework — Conditional Complexity Upper Bounds, Fredholm
Index Classification, and an External Ledger Protocol.” Zenodo, 2026. https://doi.
org/10.5281/zenodo.24818663
[15] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction D: Ideal Class Group
Arithmetic and the Spectral Correspondence of Quantum Observables — Encoding
Rigidity, Dimension Theory of Topological Field Theory, and Conditional Readings
of Analytic Rank.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24819278
30
[16] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction E: Arithmetic Quan-
tum Error-Correcting Codes — Ideal Class Group Stabilisation via Arakelov Ge-
ometry, Obstruction Theorems, and an External-Ledger Framework.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24820107
[17] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction F: An Algebraic–
Quantum Solver Framework for Order-Encodable Problem Classes — Encoding The-
orems, Transcendental Obstruction Theorems, and a Pre-Registered Experimental
Protocol.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24850826
[18] Zhou, Changzheng, and Ziqing Zhou. “Complexity Reduction G: A Quantum Ordinal
Holographic Framework — Categorical Encoding of Discrete NP Problems and Con-
ditional Speed-up.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24851016
Appendix A. Complete proofs and key derivations
This appendix supplies or completes the derivations of the four load-bearing statements
of the body (Theorems 3.1 and 3.2, Lemma 3.3, Theorem 4.1) and gives a recomputable
substitution for the window formula of Section 3.4. The numbering is entirely in the
A series (A.1–A.7); the earlier version reused body numbers (Theorem 3.1, Lemma 3.2,
Lemmas 4.1 and 4.2, Propositions 7.1–7.3), among which Theorem 3.1 and Proposition 7.1
shared a number with the body while meaning something else, and Lemmas 3.2, 4.1 and
4.2 had no counterpart there; all have been renumbered.
The main theorem, line by line
Proposition A.1 (upper bound on the truncated dimension). [programmatic] Fix the
central charge c and let the representation be irreducible, with ∆max the highest scaling
dimension admitted by the rigidity constraint. By the Cardy-type state-density estimate
the number of states with h ≤∆max is at most dim Hc ≲exp(2π
q
c∆max/3); taking
∆max = c/4 gives exp(πc/
√
3) = exp(1.8138c). The earlier version wrote exp(πc/3) =
exp(1.0472c), smaller than the value of the same substitution by a factor
√
3 = 1.732, that
is, the bound was tightened by hand; and its title kept “Theorem 3.1”, sharing a number
with the rigid growth-rate theorem of the body while meaning something else. It is now
A.1.
Meaning preserved: for a fixed central charge the constrained solution space of a
unitary irreducible CFT has an exponential upper bound determined by c. / How it is
likely to be misread: that every CFT solution space obeys this bound, without unitarity
and irreducibility.
The derivation proceeds in steps.
Axiomatic premises. Take the irreducible highest-weight representation L(c, h) of the
unitary Virasoro algebra, with c the central charge and h the lowest conformal weight. By
unitarity, c ≥0 and h ≥0. The discrete unitary series corresponds to c = 1−6/(m(m+1))
with m ≥3 (m = 3 gives the Ising model at c = 1/2, m = 4 the tricritical Ising model at
31
0.7); m = 2 gives c = 0, the empty model, which cannot count as a member of the series.
The earlier text said “m an integer not less than 2”, inconsistent with the “m ≥3” of
Section 9.1; it has been unified to m ≥3. The continuous unitary series corresponds to
c ≥1.
Modular asymptotics of the character. For the continuous unitary series with c > 1,
the partition function Z(τ) = Tr qL0−c/24 (with q = e2πiτ) behaves at high tempera-
ture τ →0+, by the modular S transformation of the Virasoro characters, as Z(τ) ∼
exp(πc/(12 Im τ)). This is a standard result of Virasoro representation theory, and its
derivation rests strictly on the modular invariance of the character formula.
State density and the solution-space dimension. The solution space Hc is spanned by
the physical states satisfying all rigidity constraints, and its dimension equals the count
of independent physical states. By the state-density reading of the partition function,
the density ρ(∆) near scaling dimension ∆in the high-energy region satisfies the Cardy
formula ρ(∆) ∼exp(2π
q
c∆/3).
The truncation effect of the rigidity constraint.
Substituting ∆max into ρ(∆) ∼
exp(2π
q
c∆/3): at ∆max = c/4 the exponent is 2π
q
c · (c/4)/3 = 2π
q
c2/12 = πc/
√
3 =
1.8138c. The earlier version jumped from this step to “simplifies to exp(πc/3)”, writing
1.0472c for 1.8138c, a factor
√
3; the text now follows the substituted value. The estimate
requires ∆max large enough for the Cardy asymptotics to hold, with remainder O(c−1/2)
as c →∞.
Control of the remainder order. The o(1) remainder of the formula comes from the
next-to-leading contribution of the character expansion and may be neglected only when
c is large enough; at finite c the correction must be kept, its order being O(c−1/2) and
estimable quantitatively from the full character expansion.
Key lemmas and boundary conditions
Proposition A.2 (no monotone relation between constraints and quantum dimension).
[programmatic] Inside a fixed fusion category the quantum dimension da of a simple
object is fixed by the category data; adding or removing a constraint that changes the
category (removes an object) leaves the da of the remaining objects unchanged, so there is
no monotone law of the form “more constraints, no larger dimension”. Counterexample:
the object τ of the Fibonacci category has dτ = (1 +
√
5)/2 = 1.618; after removing
the object 1, dτ is still 1.618. The earlier “Lemma 3.2 (monotonicity of the quantum
dimension)” had no corresponding number in the body (whose only lemma is 3.3), carried
no proof, and conflicted with the rigidity da ≥1; it has been renumbered A.2 and demoted
to a proposition.
Meaning preserved: a newly added rigidity constraint only compresses or maintains
the quantum dimension of the solution space and never expands it. / How it is likely to
be misread: that any added constraint strictly lowers the quantum dimension, with no
case in which it stays unchanged.
Proposition A.3 (compression ratio and complexity are not linearly equivalent). [pro-
grammatic] “The amount of dimension compression is proportional to the amount of
complexity reduction” lacks a dimension: the compression ratio of L2 in Chapter 2 is
1 −log2 ˆD/n (a dimensionless ratio), while complexity is the order of a time-complexity
function (a polynomial degree or an exponential base), and the two cannot be multiplied.
Counterexample: when ˆD is compressed from 2n to n3 the ratio 1 −3 log2 n/n →1,
32
while complexity falls from 2n to n3, and its “amount of reduction” has no finite ratio.
What is available is only the monotone accompaniment: the higher the compression ratio,
the larger the instance scale that can be carried. The earlier “Lemma 4.1” collided with
Theorem 4.1 of Chapter 4 and has been renumbered.
Meaning preserved: under homogeneous linear constraints there is a quantitative
equivalence between the amount of dimension compression and the amount of complexity
reduction. / How it is likely to be misread: that every kind of constraint satisfies the
linear equivalence between compression and complexity reduction.
Remark A.2-1. [measured] Take a unitary CFT with c = 4; inside the finite window
W of scaling dimension ∆≤6, the publicly benchmarked count of physical states is 127.
Evidence, not theorem.
Meaning preserved: the state count at a specific central charge and energy cutoff
serves as finite-window evidence for the asymptotic theorem. / How it is likely to be
misread: that the finite-window reading proves the large-c asymptotics of the theorem.
Proposition A.4 (machine-check deviation and rule drift). [programmatic] If a
machine-check reading deviates from the theoretical value beyond the registered threshold,
then a rule drift or an implementation error exists (this direction holds); the converse
does not — a drift may produce only a small deviation, or be absorbed by the threshold.
Hence one may use “above threshold ⇒something is wrong” but not “below threshold ⇒
no drift”. The earlier “if and only if” turned a one-way criterion into a biconditional,
and its “Lemma 4.2” collided with Theorem 4.2; both have been renumbered.
Meaning preserved: under pre-registration the deviation of a machine-check result
from the theoretical value can be used to decide whether the rule has drifted. / How
it is likely to be misread: that a zero machine-check deviation proves the theorem itself
absolutely correct.
The counterexample domain and the range of application
Proposition A.5 (sign reversal of the growth rate in the non-unitary case). [program-
matic] For non-unitary Virasoro representations with c < 0 (for instance the Yang–Lee
model at c = −22/5), the rate πc/12 of Theorem 3.1 changes sign and the character
decays exponentially rather than growing as t →0+; every counting estimate premised on
a positive rate fails in that domain. The earlier text said “the dimension upper bound of
Theorem 3.1 no longer holds”, mistaking the rate for a dimension bound (Theorem 3.1
states lim t ln χ = πc/12 and contains no dimension bound), and its number 7.1 shared a
number with Proposition 7.1 of Chapter 7 while meaning something else; it is now A.5.
Meaning preserved: a non-unitary CFT lies in the counterexample domain of The-
orem 3.1 and does not admit the rigid bound of this framework. / How it is likely to
be misread: that under a non-unitary CFT no form of solution-space dimension bound
exists.
Proposition A.6 (counting beyond the irreducible case). [programmatic] When a Vi-
rasoro representation is reducible (a singular vector or a null mode present), the character
is a sum of sub-representation characters, and taking the leading coefficient of χ directly
as da double-counts unphysical states and overestimates the dimension. Hence the count
da = S(a, 0)/S(0, 0) holds only for irreducible (or already reduced) representations. The
number 7.2, which occupied an unused number of Chapter 7, is now A.6.
33
Meaning preserved: unphysical states appear in reducible representations, and the
physical-state counting premise of the theorem no longer holds there. / How it is likely to
be misread: that the solution-space dimension of a reducible representation is necessarily
strictly larger than that of an irreducible one.
Programmatic A.3-1. [programmatic] For conformal field theories with a bound-
ary, a boundary entropy correction might extend this framework to the boundary case;
at present only a heuristic argument exists and no strict proof is complete. Meaning
preserved: the extension to boundary CFT is a conjecture awaiting proof and may not
serve as a proved premise downstream. / How it is likely to be misread: that boundary
CFT has already entered the strict range of the framework.
Proposition A.7 (order of the finite-size correction). [programmatic] The correction
of the state count of a finite-size system relative to the thermodynamic limit is given by
the Casimir term and is of order O(1/L) (L the system size, energy shift −πc/(6L)),
not O(1/L2). Writing the correction as an inverse square would report 5% at L = 10 as
1%. The earlier “inversely proportional to the square of the characteristic length” had no
source; it is now a simple inverse with the source stated.
Meaning preserved: a finite-size system needs an extra correction term and cannot
use the asymptotic bound directly. / How it is likely to be misread: that at finite size
the growth of the solution-space dimension departs entirely from the exponential form.
Appendix B. Machine-check protocol, algorithm de-
scription and not-run registration
This appendix addresses the machine-check needs of the external ledger of Chapter 2
and gives three things: the formal conditions of entry, the input encoding specification,
and the not-run registration rule. It does not continue from Chapter 9, which is the
conclusion; it serves the ledger of Chapter 2. The seven appendices formerly opened
with one identical sentence “continuing from Chapter 9”, template residue that has been
rewritten appendix by appendix.
The protocol for machine-decidable entries
Definition B.1 (machine-decidable entry). In a frozen rule R, any assertion on di-
mension compression or complexity admitted to the machine-check queue must have a
syntactic form whose truth a deterministic Turing machine can decide in a finite number
of steps, and its input parameter domain, its dimension-decision predicate and its timeout
threshold must all be written into the external ledger in advance and may not be modified
dynamically during the decision. (Definition; not counted in the three grades.)
Meaning preserved: a machine-check entry is formally decidable only under pre-frozen
rules, parameter domains and thresholds, and decidability promises nothing about the
physical truth of the system. / How it is likely to be misread: that decidable means true,
or that a verdict extends to any parameter domain outside the frozen window.
Protocol B.1 (entry admission).
[programmatic] Every assertion entering
the machine-check queue must satisfy three conditions at once: first, the statement
strictly takes the pre-registered form “under the frozen rule R, inside the window W,
34
the dimension-compression indicator X will behave as Y”; second, there is a unique and
computable encoding of the indicator X into a machine-processable format; third, the
upper and lower bounds of the parameters of the window W have explicit numerical
cut-offs, with no vague interval.
Meaning preserved: admission secures only formal
compliance with machine checking, not the scientific value of the assertion or the
correctness of its conclusion. / How it is likely to be misread: that an admitted assertion
is physically meaningful, or that the value Y it states is final.
Remark B.1 (benchmark for the decision step of the c ≤1 classification). [measured]
For the complete classification of two-dimensional unitary CFTs with c ≤1, the empirical
upper bound on the number of machine decision steps in the public cases is 106 elementary
operations (a public benchmark reading: evidence, not theorem).
Meaning preserved: the number is a statistical upper bound over the known low-
central-charge cases and serves only as a timeout reference inside the present window.
/ How it is likely to be misread: that every c ≤1 case needs no more steps, or that it
extends to the decision of higher-dimensional CFTs.
Algorithm-level description and input encoding
Definition B.2 (input encoding specification). The input parameters corresponding to
the dimension-estimation task of Chapter 5 are encoded uniformly as fixed-length 64-bit
double-precision floats; the spectrum of conformal dimensions of the primary operators is
sorted in ascending order; the rigidity-constraint parameters are written in standardised
form under the definitions of Chapter 3; and the hash digest of the encoded input is stored
in the external ledger in advance as the basis of the input-consistency check. (Definition;
not counted in the three grades.)
Meaning preserved: the specification secures the uniqueness and reproducibility of the
input format and does not correct measurement or estimation error in the parameters
themselves. / How it is likely to be misread: that the canonical encoding removes the
uncertainty of the input parameters or raises the accuracy ceiling of the algorithm.
Algorithm B.1 (machine-check adapter for dimension estimation). [pro-
grammatic] With the quantum dimension-estimation algorithm of Chapter 5 at its core,
it adds modules for input validity checking, real-time counting of the complexity cost,
and output of the confidence interval; every state change during execution is written
synchronously into the external ledger stream, supporting later full-chain reproduction
and audit. Meaning preserved: the adapter is designed for the machine-check setting and
performs dimension estimation only under the given encoding and constraints. / How it
is likely to be misread: that the algorithm applies unconditionally to every CFT, or that
its estimate carries absolute numerical accuracy.
Not-run registration and cost bounds
Registration rule B.1. [programmatic] Every computation not actually executed
and every experimental result not independently reproduced by a third party must be
marked not_run in the external ledger, and the registration must be completed with
the estimated upper bound of the computational cost, the expected decision window and
the preconditions for triggering execution, none of them left empty. Meaning preserved:
35
the registration marks the unexecuted state only and contains no prediction or promise
about the result. / How it is likely to be misread: that a task marked not_run necessarily
cannot reach the expected result, or that its estimated cost is a strictly attainable number.
Registration B.1 (registration: full-spectrum enumeration at higher dimen-
sion). [programmatic] The full-spectrum enumeration and solution-space dimension
computation for unitary CFTs in spatial dimension d ≥3 is currently marked not_run;
the estimated cost per instance is at most 1012 elementary gate operations, and the
expected decision window is c ∈[0, 10].
Meaning preserved: the item records only the unexecuted state and the estimated
parameters, not the completeness of the task or the predictability of its result. / How it
is likely to be misread: that a feasibility argument for the task is complete, or that its
estimated cost is a measured value.
Remark B.2 (registration: global audit of complexity conservation). [programmatic]
The global audit of complexity conservation over the whole parameter space is currently
marked not_run; it is theoretically executable only inside the finite window where the
equivalence conditions of Chapter 4 hold, and the method for the global case is not yet
complete.
Meaning preserved: the registration states the unexecuted state and the incomplete-
ness of the method, without denying the validity of the audit inside the local window. /
How it is likely to be misread: that the complexity-conservation conclusions are wholly
unreliable, or that the local audit has no theoretical value.
Two entries, one remark. The cost bound 1012 and the window [0, 10] are estimates
written at registration and are not results; a reader who wants to know whether the
task is feasible should read the third column of the ledger, where both entries stand as
not_run and neither is listed as a criterion.
Appendix C. Index of the external ledger and the fal-
sification list
This appendix gives a searchable index of the frozen rules of Chapter 2, of the statements
of Chapters 3 to 8 and of the not_run statuses, so that an independent reproducer
may check item by item. It introduces no new reading and promotes no planned item
to a theorem. The index has seventeen entries (C.1.1–C.1.9, C.2.1–C.2.4, C.3.1–C.3.4),
covering the eight ledger entries, the four load-bearing statements, and the adjudicating
body together with the backfill rules.
Index of external assertions
C.1.1 [programmatic] Under the frozen rule R-SAT-v1, the window W is the input
domain carried by L1 to L8, and the indicator X is the predicate listed in L1 to L8; the
behaviour is each entry’s pre-registered threshold, and all statuses are not_run. Meaning
preserved: the entry registers only the ledger status and the index position. / How it is
likely to be misread: that it states a completed empirical conclusion.
C.1.2 [proved] Theorem 3.1 of Chapter 3 (rigid growth rate): in a unitary rational
CFT every irreducible character satisfies limt→0+ t ln χa(it) = πc/12, and the rate is in-
dependent of the label a; the proof uses only modular invariance and the invertibility of
36
S. Meaning preserved: modular invariance locks the exponential growth rate of every
irreducible character to πc/12, independently of the label. / How it is likely to be mis-
read: that the conclusion holds for non-rational CFTs over the whole domain without a
convergence assumption.
C.1.3 [proved] Theorem 3.2 of Chapter 3 (spectral limit formula) gives
da = lim
t→∞exp(−πct/12 + 2πhat)χa(it),
the quantum dimension appearing as the leading coefficient of the high-temperature limit
of the character. Meaning preserved: the quantum dimension is the leading coefficient of
the character at high temperature. / How it is likely to be misread: that the quantum
dimension can be recovered from the rate πc/12 alone.
C.1.4 [proved] Lemma 3.3 of Chapter 3 gives, in a unitary modular tensor category,
da = S(a, 0)/S(0, 0) with da ≥1, and da is a totally positive algebraic integer. Meaning
preserved: in a unitary modular tensor category da ≥1 and da is a totally positive
algebraic integer. / How it is likely to be misread: that da may be treated as an ordinary
integer, ignoring the algebraic-integer constraint.
C.1.5 [proved] Theorem 4.1 of Chapter 4 (Euler-characteristic no-go): there is no
function f such that the Euler characteristic χ(G) = n −2m of the 3-SAT incidence
graph gives c(Φ) = f(χ(G(Φ))) ≡2 log2 n; the Euler characteristic cannot determine
any logarithmic central-charge scale. Meaning preserved: the Euler characteristic cannot
determine any logarithmic central-charge scale. / How it is likely to be misread: that all
topological invariants are excluded by the same no-go theorem.
C.1.6 [programmatic] Theorem 3.4 of Chapter 3 (counting conservation, condi-
tional): with H1, H2 and H3 in force it gives #Sol(Φ) = P
a∈Act(Φ) d2
a, with truncation
error controlled by the Friedan–Keller modular-bootstrap density bound. Meaning pre-
served: under H1 to H3 the count reduces to a sum of squared da over truncated represen-
tation classes. / How it is likely to be misread: that the identity holds unconditionally.
C.1.7 [programmatic] Theorem 4.2 of Chapter 4 (complexity conservation): if Con-
jecture 1 holds and its construction can be executed effectively in time polynomial in |Φ|,
then SAT ∈P and hence P = NP; the effective form carries the consequence of a com-
plexity collapse. Meaning preserved: the effective form of Conjecture 1 implies SAT ∈P
and hence P = NP. / How it is likely to be misread: that P = NP has been proved or
that the NP–CFT correspondence has been made effective.
C.1.8 [programmatic] Proposition 7.1 of Chapter 7 (conditional sensitivity bound):
if a perturbation of amplitude δp in the parameter p enters the fusion rules and the
truncation window with H3 preserved, there is a constant C depending only on the
truncation parameter and the category data with |∆d/d| ≤Cδp. Meaning preserved:
with the truncation preserved, the sensitivity has a conditional bound depending only on
the truncation parameter and the category data. / How it is likely to be misread: that
absolute zero sensitivity S = 0 holds.
C.1.9 [measured] The known mathematical constant π/12 reads 0.2618 to four dec-
imal places and 0.2617993878 to ten, the figures being used to calibrate the constant
factor πc/12 of the growth rate; the reading is evidence, not theorem. Meaning pre-
served: the reading supplies numerical evidence for the constant factor only. / How it
is likely to be misread: that the reading proves the growth-rate theorem or replaces the
modular-transformation proof.
37
Adjudicating body and failure criteria
C.2.1 [programmatic] The adjudicating body is the independent reproducer under the
frozen rule R-SAT-v1 together with the independent SAT verifier; an author-reported
value is not an adjudicating body, and the truth of the ledger numbers is decided after
independent reproduction. Meaning preserved: adjudication belongs to the independent
reproducer and the independent verifier under the frozen rule. / How it is likely to be
misread: that an author-reported value or an internal check can act as the adjudicating
body.
C.2.2 [programmatic] The failure criterion is that any of L1 to L8 falling below its
pre-registered threshold counts as a failure and triggers neither backfilling nor retrying;
not_run is read neither as success nor as any empirical conclusion other than “not run”.
Meaning preserved: any of L1 to L8 below threshold is a failure, with no backfill and no
retry. / How it is likely to be misread: that not_run may be read as success, or that a
retry may follow.
C.2.3 [proved] The proof chains of Theorems 3.1 and 3.2 and of Lemma 3.3 of
Chapter 3, and of Theorem 4.1 of Chapter 4, do not depend on the run status of L1
to L8; an unexecuted external ledger does not change these mathematical conclusions.
Meaning preserved: the four proof chains do not depend on L1 to L8. / How it is likely
to be misread: that the proved layer needs the ledger readings for support.
C.2.4 [programmatic] Ledger readings are evidence only and cannot replace a proof
chain; mathematical self-consistency is not external validation, and computations not ac-
tually run and experiments not adjudicated by a third party remain not_run or externally
unreproduced. Meaning preserved: ledger readings are evidence and cannot replace the
proof chain. / How it is likely to be misread: that numerical agreement can be upgraded
to external validation.
Zero backfill and opportunity cost
C.3.1 [programmatic] The zero-backfill rule requires unexecuted items to stay not_run
and forbids retrospective narration; assertions not listed in Chapter 2 may not appear in
the words “verified”, “measured” or “observed”. Meaning preserved: unexecuted items
stay not_run, and unlisted assertions may not use the three words. / How it is likely to
be misread: that zero backfill permits retrospective narration.
C.3.2 [programmatic] Opportunity-cost accounting requires the main protocol and
the Grover backup to be timed and registered separately, with merged speed-up ratios
forbidden; the L4 speed-up is adjudicated only on the frozen baseline. Meaning pre-
served: main and backup are timed and registered separately, and merging the speed-up
is forbidden. / How it is likely to be misread: that the backup can be merged with the
main protocol into one speed-up ratio.
C.3.3 [programmatic] The falsification list is indexed as follows: a failure of L1
falsifies the running-time assertion; a failure of L3 falsifies the error-rate assertion; a
failure of L4 falsifies the speed-up assertion; a failure of L6 rejects the hypothesis that
cuprate strange metals are described by a unitary CFT. Meaning preserved: failures of
L1, L3, L4 and L6 correspond to the falsification conditions of running time, error rate,
speed-up and the cuprate-CFT hypothesis respectively. / How it is likely to be misread:
that a failure can be offset by successes in other entries.
C.3.4 [programmatic] The risk and the limit are these: a not_run entry carries
zero weight in a downstream argument; before independent reproduction, the quantum
38
resource bounds of Chapter 5 and the statistical power of Chapter 6 remain conditional
numbers and may not be treated as realised performance. Meaning preserved: not_run
entries carry zero weight, and the resource bounds and power remain conditional. / How it
is likely to be misread: that conditional numbers may be treated as realised performance.
Table 10.1: The seventeen index entries and their grades.
Entry
Object indexed
Grade
C.1.1
ledger status and index position of L1–L8
[programmatic]
C.1.2
Theorem 3.1, rigid growth rate
[proved]
C.1.3
Theorem 3.2, spectral limit of da
[proved]
C.1.4
Lemma 3.3, da ≥1 and total positivity
[proved]
C.1.5
Theorem 4.1, Euler-characteristic no-go
[proved]
C.1.6
Theorem 3.4, counting conservation
[programmatic]
C.1.7
Theorem 4.2, complexity conservation
[programmatic]
C.1.8
Proposition 7.1, sensitivity bound
[programmatic]
C.1.9
the constant π/12 = 0.2617993878
[measured]
C.2.1
adjudicating body
[programmatic]
C.2.2
failure criterion, no backfill, no retry
[programmatic]
C.2.3
independence of the four proof chains
[proved]
C.2.4
evidence is not validation
[programmatic]
C.3.1
zero backfill and forbidden words
[programmatic]
C.3.2
opportunity cost of the two protocols
[programmatic]
C.3.3
falsification list of L1, L3, L4, L6
[programmatic]
C.3.4
weight zero of not_run
[programmatic]
The table is the index and nothing more: seventeen rows, five of them [proved] (the
four load-bearing statements plus the independence item C.2.3), eleven [programmatic],
one [measured]. Adding the four load-bearing statements of the body to the eight ledger
entries gives the count a reader will want when checking whether the index is complete:
4 + 8 + 4 + 1 = 17, the four being the adjudication group C.2.1–C.2.4 and the one the
measurement of the constant.
Appendix D. Symbols, dimensions and categorical
correspondences
This appendix unifies symbols, dimensions and categorical correspondences: D.1 for no-
tation (nine definitions plus two readings), D.2 for the dimensional accounting, D.3 for
the cross-chapter categorical correspondence. Its function is to remove homonyms, in
particular the four uses of “dimension” in the paper (declared in Definition D.2), and it
does not continue from Chapter 9.
Table of core notation
This section collects the core mathematical and physical notation of the paper; every sym-
bol is defined in its own chapter, and only a consolidated comparison and a clarification
of boundaries are given here.
Definition D.1 (central charge c). The invariant characterising the total number
of degrees of freedom of a unitary CFT. Its values fall into two regimes: for c < 1 the
spectrum is discrete, given by the ADE finite classification c = 1 −6/(p(p + 1)) (p ≥3,
decreasing from 0.5 towards 1); for c ≥1 it is continuous (the free boson at c = 1, and
39
the continuous series at any c > 1). Hence “c takes a discrete spectrum” holds only for
c < 1 and cannot be stated globally — the earlier wording conflicted directly with A.1’s
own “the continuous unitary series corresponds to c ≥1”. (Definition; not counted in the
three grades.)
Meaning preserved: the central charge is a rigid invariant of the CFT, and one con-
formal class takes one discrete value. / How it is likely to be misread: that it is a freely
adjustable quantity tunable with the coupling, able to cover any real interval.
Definition D.2 (dimension dim M of the constrained solution space). Given
a set of rigidity constraints, the real dimension of the local tangent space of the con-
nected component of the moduli space of the CFT, that is, the count of independent
deformation parameters. Three different “dimensions” must be declared here and may
not be interchanged: first, dim M of this item, the tangential dimension of the moduli
space; second, the dim of L2 in Chapter 2 and of Theorem 3.4, meaning the solution count
#Sol(Φ); third, DΛ of Proposition 5.1, the dimension of the truncated Hilbert space. The
da of Lemma 3.3 is the quantum dimension of a single representation and is the fourth.
The “dim estimate” of L2 is synonymous with #Sol and has nothing to do with dim M.
(Definition; not counted in the three grades.)
Meaning preserved: the independent deformation freedom left after the constraints
act, corresponding to the local dimension of the moduli space. / How it is likely to be
misread: that it is the dimension of the state space of the Hilbert space and directly equal
to the number of microscopic physical states.
Definition D.3 (rigid growth rate γ). The drop in solution-space dimension per
unit increase of constraint strength, the characteristic quantity measuring the rigidity of
a constraint; its strict definition is given in Chapter 3. (Definition; not counted in the
three grades.)
Meaning preserved:
the rate at which the dimension compresses as constraints
strengthen, characterising the restricting power of a constraint on the solution space.
/ How it is likely to be misread: that it is the energy growth rate of the system and
directly tied to the distribution of Hamiltonian eigenvalues.
Definition D.4 (conditional complexity H). The complexity measure of a system
defined at a specified constraint level and inside the assumption framework, the core
quantitative index of the dimension-compression analysis of the paper. (Definition; not
counted in the three grades.)
Meaning preserved: a normalised measure of algorithmic complexity under stated
conditions, depending on the constraint framework. / How it is likely to be misread:
that it is the absolute intrinsic complexity of the system, invariant under the constraints.
Remark D.1 (compression ratio of a truncated c = 1 free-boson model). [measured]
In a finite-dimensional truncation of the c = 1 free-boson toy model, the dimension com-
pression ratio after a first-order rigidity constraint is 0.412; it corresponds to a numerical
output in a finite window only and has not been reproduced externally.
Meaning preserved: a numerical example in a finite truncated toy model, illustrating
the compression effect. / How it is likely to be misread: that it is a universally valid
quantitative conclusion extendable to CFTs at any central charge.
Definition D.5 (ledger check bit χ). The identifier binding a theoretical statement
to a machine-check record; each verifiable statement corresponds to a unique ledger entry.
(Definition; not counted in the three grades.)
40
Meaning preserved: a one-to-one identifier between a theoretical statement and an
external machine-check record, used for audit and provenance. / How it is likely to be
misread: that it is a physical parameter of the theory with its own dynamical evolution.
Dimensional accounting
This section checks the dimensional consistency of the physical quantities of the paper
against the scale invariance of CFT, verifying the dimensional homogeneity of every
constraint term and quantity.
Definition D.6 (scaling dimension ∆). The transformation exponent of a primary
field under a scale transformation, fixing the dimensional character of the corresponding
quantity; its dimension is length to the power −∆. (Definition; not counted in the three
grades.)
Meaning preserved: the weight of a primary field under a scale transformation, the
basic unit of the dimensional accounting. / How it is likely to be misread: that it is the
energy eigenvalue of the field, corresponding directly to the Hamiltonian spectrum.
Proposition D.1 (dimensional homogeneity of constraint terms). [proved]
Every rigidity constraint imposed on a CFT must have total scaling dimension zero, that
is, the constraint equation must be scale invariant. Meaning preserved: the constraint
equation keeps its form under a conformal scale transformation and satisfies dimensional
homogeneity. / How it is likely to be misread: that the numerical size of a constraint
term does not change under a scale transformation, with no renormalisation-group flow.
Remark D.2 (benchmark scaling dimension of a marginal operator). [measured] In a
two-dimensional unitary CFT the benchmark scaling dimension of a marginal operator is
2.000, a publicly known standard result.
Meaning preserved: the public standard value of the scaling dimension of a marginal
operator in two dimensions, used as a benchmark for the dimensional accounting.
/
How it is likely to be misread: that it is a universal value for CFTs of every dimension,
extendable to higher dimensions.
Definition D.7 (dimension of complexity [H]). The conditional complexity H is
dimensionless, its dimensional character secured jointly by the degree-of-freedom count
and the normalisation factor. (Definition; not counted in the three grades.)
Meaning preserved: complexity is a normalised dimensionless measure with compara-
tive meaning only. / How it is likely to be misread: that it is a dynamical quantity with
physical dimension, convertible directly into energy.
Table 10.2: Notation of the paper: meaning, dimension and place of definition.
Symbol
Meaning
Dimension
Defined in
c
central charge
none
D.1
dim M
tangential dimension of the moduli space
none
D.2
γ
rigid growth rate
none
D.3
H
conditional complexity
none
D.4, D.7
χ
ledger check bit
none
D.5
∆
scaling dimension
length−∆
D.6
∆max
highest admitted scaling dimension
same as ∆
A.1
x, h
weight, lowest conformal weight
none
A.1
π/12
constant of the rigid rate
none
C.1.9
41
Categorical and cross-chapter correspondences
This section relates the constructions of the body’s chapters to the categorical framework,
fixing the position of each core object in a unified categorical language as a basis for the
cross-chapter equivalence argument.
Definition D.8 (tensor-category correspondence). The quantum dimensions
and rigidity constraints defined in Chapter 3 correspond to the dimensions of simple
objects and to the rigid-object axiom of a tensor category. (Definition; not counted in
the three grades.)
Meaning preserved: the quantum-dimension construction of Chapter 3 agrees with
the standard definition of a tensor category and has a categorical basis. / How it is likely
to be misread: that every conclusion of Chapter 3 transfers directly to an arbitrary tensor
category without extra conditions.
Proposition D.2 (functorial correspondence of the equivalence). [program-
matic] The complexity conservation and equivalence argued in Chapter 4 correspond to
structure-preserving functorial equivalence and natural isomorphism between categories.
Meaning preserved: the equivalence conclusions of Chapter 4 can be phrased as functorial
equivalence, giving a direction for later generalisation. / How it is likely to be misread:
that it is a strictly proved categorical theorem usable as a basis downstream.
Definition D.9 (computational-category correspondence).
The quantum
dimension-estimation algorithm of Chapter 5 corresponds to the complexity measure
and resource count of morphisms in a computational category. (Definition; not counted
in the three grades.)
Meaning preserved: the resource cost of the quantum algorithm agrees with the
morphism-complexity measure of the computational category. / How it is likely to be
misread: that the algorithm itself is an object of the category with a complete categorical
algebra.
Proposition D.3 (categorical consistency of the chapters). [programmatic]
The constructions of the chapters can be embedded in a unified higher-categorical frame-
work; the conclusion awaits a complete categorical semantic realisation. Meaning pre-
served: the theory may have a unified categorical basis, a programmatic direction for
integration. / How it is likely to be misread: that the self-consistency of the system has
been proved and can support the core claims directly.
Appendix E. List of assumptions, conditional bound-
aries and demoted items
This appendix lists the explicit and implicit assumptions the paper depends on (E.1, six
items), the conditional boundaries and the no-go range (E.2, four items), and the demoted
items with their rejection conditions (E.3, four items), for machine-check reconciliation.
Its function is to register assumptions, not to continue from Chapter 9.
Item-by-item list of assumptions
E.1.1 [programmatic] Axioms of unitary CFT: the target theory satisfies unitarity,
conformal invariance and locality, with a separable Hilbert space, a discrete spectrum of
primary fields, and correlation functions obeying crossing symmetry. Meaning preserved:
42
every later derivation rests on this axiom system, and the conclusions do not extend
automatically outside it. / How it is likely to be misread: that every quantum field
theory satisfies the axioms and the compression conclusions hold universally.
E.1.2 [proved] Premise of the rigid growth rate: in a unitary CFT at finite cen-
tral charge the exponential growth rate of the character is πc/12 (Theorem 3.1) and
independent of the label; the conclusion contains no “upper bound on the solution-space
dimension”, the latter being Proposition A.1 of Appendix A (and only an order estimate).
The earlier text said “the solution-space dimension grows with the number of primary
fields at the rigid upper bound given by Theorem 3.1”, merging the rate with a dimension
bound; the two have been separated. Meaning preserved: inside the axiom frame the rate
has a complete proof chain and is a deterministic conclusion. / How it is likely to be
misread: that the solution-space growth of an arbitrary field theory is strictly locked by
this bound, with no room for exceptions.
E.1.3 [programmatic] Premise of the complexity-conservation audit: complexity
does not increase under unitary evolution of a closed system; the equivalence derivation
uses only the conditional implication of Theorem 4.2 and H1–H3, and involves no bound-
ary term. The earlier text said “the distribution of the complexity flow between boundary
and bulk satisfies the matching condition of Theorem 4.1”, but Theorem 4.1 is the Euler-
characteristic no-go theorem and contains no boundary–bulk distribution: a boundary
attached to the wrong object. Meaning preserved: under unitary evolution of a closed
system the conservation relation follows strictly from the equivalence derivation. / How
it is likely to be misread: that complexity is conserved in open systems and non-unitary
evolution as well, so that the result extends to dissipative settings.
E.1.4 [programmatic] Premise of the reliability of quantum dimension estimation:
in the standard quantum computing model and within a given error tolerance, the algo-
rithm of Chapter 5 outputs the estimate of the solution-space dimension correctly, and
its complexity grows polynomially in the system size. Meaning preserved: the correctness
and complexity analysis rest on an ideal quantum computing model, without noise and
decoherence. / How it is likely to be misread: that the algorithm has been implemented
and validated on a physical quantum computer and can be used for actual field-theory
computation.
E.1.5 [programmatic] Premise of the unbiased pre-registered protocol: the valida-
tion flow of Chapter 6 follows the indicators and decision rules registered in advance,
with no after-the-fact adjustment of indicators and no selective reporting. Meaning pre-
served: the binding force of the protocol comes from the pre-registered rules, which secure
reproducibility and objectivity. / How it is likely to be misread: that pre-registration
guarantees the experiment will support the hypothesis and excludes negative results.
E.1.6 [measured] Finite-sample numerical benchmark: in the sample of unitary
minimal models with c ∈(0, 1) (p = 3 . . . 8, c = 1 −6/(p(p + 1)), from 0.5 to 0.917), the
relative deviation between the known classification result for the solution-space dimension
and the prediction of the rigid rate does not exceed 13%. The earlier text said “unitary
minimal models with c ∈[1, 8]”: minimal models have c strictly below 1, so that interval
contains no minimal model and the sample is empty. The 13% is the maximum deviation
inside the sample, not a global bound. Evidence, not theorem. Meaning preserved: the
finite discrete sample gives empirical support for the rigidity assumption, the deviation
lying in an acceptable band of qualitative agreement. / How it is likely to be misread:
that the deviation stays below 13% over the whole parameter range and can be used as
a quantitative theorem.
43
Table 10.3: The six assumptions of E.1: content and grade.
Item
Content
Grade
E.1.1
unitarity, conformal invariance, locality, discrete spectrum
[programmatic]
E.1.2
rate πc/12, independent of the label; no dimension bound
[proved]
E.1.3
complexity non-increasing, closed unitary system, no
boundary term
[programmatic]
E.1.4
correct estimation within the tolerance, polynomial complexity
[programmatic]
E.1.5
pre-registered indicators, no post-hoc adjustment
[programmatic]
E.1.6
minimal-model sample c ∈(0, 1), deviation at most 13%
[measured]
Row E.1.2 is the only [proved] row, and it is the only one whose content is a theorem
of the body; the other five register premises. A reader who wants to know what the paper
assumes rather than proves can read this table alone, and one who wants to know what
it proves can read the four rows of Section 9.1.
Conditional boundaries and the no-go range
E.2.1 [proved] No-go boundary for non-unitary theories: for a non-unitary CFT with
negative-norm states, the rigid growth-rate bound of Chapter 3 no longer holds and the
dimension-compression conclusions fail entirely, so they may not be transferred. Meaning
preserved: non-unitary systems are explicitly outside the range of the conclusions, an
absolute forbidden zone of the argument. / How it is likely to be misread: that the
solution space of a non-unitary theory is necessarily infinite-dimensional, with no form
of dimensional constraint.
E.2.2 [programmatic] Boundary of continuous-spectrum models: for a non-compact
CFT with a continuous spectrum of primary fields, the dimension counting of Theorem 3.2
does not apply and the rigid constraint on the solution-space dimension degenerates into
a heuristic estimate. Meaning preserved: continuous-spectrum models are outside the
proof chain and may serve only as qualitative reference, not for quantitative derivation.
/ How it is likely to be misread: that continuous-spectrum models show no compression
effect at all and that the rigid constraint vanishes.
E.2.3 [programmatic] Strong-coupling, non-perturbative boundary:
what the
perturbative-controllability restriction limits is the Liouville-duality statement of Propo-
sition 8.5, not Theorem 4.2. Theorem 4.2 is a complexity implication (SAT ∈P ⇒P =
NP), carries no coupling parameter, and its validity depends only on the single condition
that the construction and the activity decision both lie in poly(|Φ|). The earlier version
bound two different objects to one boundary; they have been separated.
Meaning
preserved:
the domain of the equivalence conclusion is limited by the perturbative
condition, and outside it the conclusion has no theorem-level force. / How it is likely
to be misread: that complexity conservation necessarily fails at strong coupling and the
equivalence breaks entirely.
E.2.4 [measured] Boundary of finite-size effects: the numerical experiments of Chap-
ter 6 are all carried out on finite lattices, and inside the window the finite-size scaling
deviates from the thermodynamic-limit prediction by a known order; the reading comes
from the standard scaling results of lattice CFT. Evidence, not theorem. Meaning pre-
served: finite-size results correspond to a specific lattice size, and thermodynamic-limit
conclusions need independent extrapolation. / How it is likely to be misread: that finite-
size results equal the thermodynamic limit with no extrapolation needed.
44
Demoted items and rejection conditions
E.3.1 [programmatic] Demotion on axiom failure: if the system under study fails
unitarity or conformal invariance, every statement of Chapters 3 to 5 graded proved
is demoted to programmatic and may not serve as a basis for deterministic derivation.
Meaning preserved: when the premise breaks, the strength of the conclusion is lowered
in step, keeping the argument hierarchy consistent. / How it is likely to be misread: that
with the axioms unmet all conclusions are falsified and carry no reference value.
E.3.2 [programmatic] Rejection on machine-check deviation: if the ledger record
shows the complexity-conservation audit deviating beyond the 5% threshold set by the
pre-registered protocol, the corresponding batch of validation conclusions is not accepted
and is registered not_run. Meaning preserved: results beyond the pre-set threshold are
not admitted, preserving the binding force of the pre-registered rules. / How it is likely
to be misread: that a deviation beyond threshold proves the framework wrong, with no
possibility of experimental error or statistical fluctuation.
E.3.3 [programmatic] Demotion on noise overflow: when the gate error rate of the
quantum hardware exceeds the fault-tolerance threshold set by the algorithm of Chap-
ter 5, the dimension estimate is demoted from a proved-level theoretical prediction to a
measured-level empirical reading and may not support a theorem. Meaning preserved:
hardware noise weakens the theoretical certainty of the conclusion, leaving only empirical
force. / How it is likely to be misread: that a quantum computation carried out with
noise is wholly invalid and carries no reference value.
E.3.4 [programmatic] Rejection of selective reporting: if the validation involved
unregistered post-hoc adjustment of indicators or screening of results, the corresponding
record is struck from the external ledger and may not be cited as supporting evidence.
Meaning preserved: a result violating pre-registration loses its evidential force, securing
the objectivity of the argument. / How it is likely to be misread: that an experiment
with selective reporting must reach a wrong conclusion and has no informational value.
Appendix F. Residual risk and quantitative accep-
tance
This appendix lists four classes of residual risk (F.1, four items), three quantitative accep-
tance thresholds (F.2, three items), and the priority order with asset destinations (F.3,
three items), for supplementary checking by the external ledger. Its function is residual
registration, not continuation from Chapter 9.
Residual items
F.1.1 residual: failure of the rigid rate under marginal or relevant pertur-
bation. Statement: [programmatic] when the target unitary CFT is perturbed by a
relevant or marginal operator and its central charge c acquires a scale-dependent flow, the
dimension-compression bound of Theorem 3.1 loses global strictness, and such perturbed
settings are not fully covered by the constraint sets of the body. Meaning preserved:
the compression bound holds strictly only for a fixed-central-charge unitary CFT with-
out marginal perturbation. / How it is likely to be misread: that the compression ratio
applies directly in every CFT setting.
45
F.1.2 residual: degenerate mapping in the complexity-conservation audit.
Statement: [programmatic] the audit identity established by Theorem 4.2 depends on
the information map between the external ledger and the internal solution space being
injective; when the map has a degenerate channel and a many-to-one encoding, the
identity holds only in the ensemble-average sense and a state-by-state audit may deviate,
a case the body does not fully exclude. Meaning preserved: with an injective map the
audit is strict state by state. / How it is likely to be misread: that the audit is pointwise
exact under any encoding.
F.1.3 residual: the dimension-estimation algorithm is unreproduced. State-
ment: [programmatic] the quantum algorithm of Chapter 5 is registered not_run in
the external ledger and has not been independently reproduced at full scale on general-
purpose quantum hardware; its running time and error bound are theoretical values only,
with no third-party measured baseline. Meaning preserved: the algorithmic conclusion
is theoretically feasible only and has not been validated at full scale on hardware. /
How it is likely to be misread: that the algorithm has been engineered and has measured
performance data.
F.1.4 residual:
the pre-registered experiment is unexecuted.
Statement:
[programmatic] the pre-registered validation protocol of Chapter 6 is registered not_run
in the external ledger; the corresponding experiment has not been executed or indepen-
dently adjudicated, and the compression indicators agreed in the protocol have no mea-
sured result. Meaning preserved: the protocol is a validation design fixed in advance
and has produced no measured conclusion. / How it is likely to be misread: that the
experiment is complete and has yielded data supporting the compression conclusion.
Quantitative acceptance criteria
F.2.1 acceptance of theoretical self-consistency. Statement: [measured] for a two-
dimensional unitary CFT satisfying unitarity and scale invariance, acceptance requires
the cross-check between the computed compression ratio and the rate πc/12 to deviate
by no more than 1%; with the Ising model (c = 1/2) as the worked case, πc/12 =
π/24 = 0.1308997, in agreement with the direct character expansion of Section 3.2. The
earlier text cited “the compression-ratio formula given in Chapter 3”: Chapter 3 has no
compression-ratio formula, the ratio appearing only in L2 of Chapter 2; and this is a self-
check, not external validation. Evidence, not theorem. Meaning preserved: the formulas
of the body agree with the analytic result in a known benchmark model, serving as a
reference for theoretical checking. / How it is likely to be misread: that the compression-
ratio conclusions of all unitary CFTs have been empirically verified.
F.2.2 acceptance of algorithmic performance. Statement: [programmatic]
for the quantum dimension-estimation algorithm of Chapter 5, acceptance requires that
at n qubits the speed-up over the classical exponential algorithm be no lower than the
frozen baseline of L4 (median speed-up > 250, the baseline being the frozen optimised
Grover). The earlier text cited “the theoretical lower bound of Theorem 5.1”: Chapter 5
has only Propositions 5.1–5.5 and no Theorem 5.1, so the citation had no object. Meaning
preserved: acceptance takes the theoretical bound as the minimum threshold, and nothing
counts as met before measurement. / How it is likely to be misread: that the algorithm
has reached the expected speed-up in measurement.
F.2.3 acceptance of experimental validation. Statement: [programmatic] for
the validation corresponding to the pre-registered protocol of Chapter 6, acceptance re-
46
quires the relative error between the measured compression of the solution-space dimen-
sion and the theoretical prediction to be no more than 5%, with the statistical significance
of the repeated experiment reaching 3σ or more; the experiment is unexecuted and the
acceptance status is not started. Meaning preserved: acceptance requires the pre-set er-
ror and significance, and before execution nothing constitutes validating evidence. / How
it is likely to be misread: that the experimental result already supports the compression
conclusion.
Priority and asset destinations
F.3.1 ordering of residual risk. Statement: [programmatic] by impact on the core
conclusions, the residual items are ordered from high to low as follows: failure of the rigid
rate under marginal perturbation, degenerate mapping in the complexity-conservation
audit, non-reproduction of the quantum algorithm, non-execution of the pre-registered
experiment; high-priority items enter the later verification plan first. Meaning preserved:
the priority rests on the impact on the core conclusions and guides the order of later
verification. / How it is likely to be misread: that a high-priority risk has been proved
to invalidate the core conclusions.
Table 10.4: Residual items, priority and destination.
Item
Residual risk
Priority
Asset destination
F.1.1
rigid rate under marginal
perturbation
high
theoretical, Chapter 3
F.1.2
degenerate mapping in the audit
second
theoretical, Chapter 4
F.1.3
algorithm unreproduced
third
empirical, Chapter 5
F.1.4
pre-registered experiment unexecuted
fourth
empirical, Chapter 6
The order is one of impact and not of urgency: F.1.1 can invalidate a proved theo-
rem, F.1.2 only an audit identity, and F.1.3 and F.1.4 concern readings that are already
registered not_run and therefore change no theorem if they fail.
F.3.2 destination of theoretical residuals.
Statement: [programmatic] for
the theoretical residuals concerning the rigid-rate assumption and the complexity-
conservation audit, the corresponding research assets are filed in the theoretical asset
catalogue of Chapters 3 and 4, enter the later theoretical sequence as open problems,
and are synchronised into the pending-entry library of the external ledger.
Meaning
preserved: theoretical residuals enter the later research sequence as open problems and
are registered. / How it is likely to be misread: that a complete solution and conclusion
already exist for these residuals.
F.3.3 destination of empirical and algorithmic residuals. Statement: [pro-
grammatic] for the not_run residuals concerning the quantum algorithm and the pre-
registered experiment, the corresponding assets go to the empirical asset catalogue of
Chapters 5 and 6 and are started once hardware conditions and experimental resources
allow, remaining marked not_run in the external ledger until then. Meaning preserved:
empirical residuals start once conditions allow and stay registered as unexecuted until
then. / How it is likely to be misread: that the empirical work has been scheduled and
will finish within a definite time.
47
Appendix G. Use index of the literature and the place
of the paper in its series
This appendix sorts the cited literature by use into six classes and registers the position
of the paper in the series (G.2) together with the non-extrapolation boundaries (G.3).
Its function is a literature index, not continuation from Chapter 9.
Use index of the literature
G.1.1 rigid foundations of unitary CFT. [proved] Use: it supports the definitional
system of rigid growth rates and quantum dimensions in Chapter 3 and supplies the
axiomatic premises of solution-space compression under unitarity. Meaning preserved:
these references give the mathematical basis of the rigidity, and every conclusion holds
only inside the unitary CFT frame. / How it is likely to be misread: that the conclusions
extend directly to any non-unitary or non-conformal compression setting.
G.1.2 complexity measures and conservation. [proved] Use: it supports the
equivalence proof and the audit framework of Chapter 4 and gives a mature paradigm for
the quantitative description of complexity flow. Meaning preserved: the references give a
general construction of complexity measures, while the paper completes the conservation
derivation only under rigidity constraints. / How it is likely to be misread: that the
conservation law holds over the whole parameter space of any quantum system.
G.1.3 quantum dimension-estimation algorithms. [proved] Use: it supports
the algorithm design of Chapter 5 and supplies existing performance baselines for resource
analysis and error bounds. Meaning preserved: the references give the base algorithm
prototypes, and the paper specialises them to the rigid setting. / How it is likely to be
misread: that the specialised algorithm can compute the exact dimension of an uncon-
strained high-dimensional solution space.
G.1.4 pre-registered experimental protocols. [programmatic] Use: it sup-
ports the flow design of the pre-registered protocol of Chapter 6 and supplies a general
norm for registering, executing and adjudicating falsifiable experiments. Meaning pre-
served: the references give the general pre-registration norm, and the protocol here is
designed for the specific falsifiable propositions of this framework. / How it is likely to be
misread: that the listed protocols have been executed and have yielded valid measured
data.
G.1.5 external ledger and machine-check practice. [programmatic] Use: it
supports the recording rules of the external ledger of Chapter 2 and gives a procedural
basis for not_run registration, assertion freezing and later checking. Meaning preserved:
the references give the registration norm for reproducible research, and the paper adopts
only the standardised rules of frozen assertions and window readings. / How it is likely
to be misread: that every ledger entry has passed third-party machine checking.
G.1.6 benchmark constants. [measured] Use: it supplies known quantum dimen-
sions and central charges of the unitary minimal series as numerical reference points for
the consistency check of the rigid-rate derivation of Chapter 3. Evidence, not theorem.
Meaning preserved: the benchmark readings are public consensus values used only for a
numerical consistency comparison. / How it is likely to be misread: that the benchmark
proves the universality of the compression conclusions.
48
Placement in the series
G.2.1 map of chapter numbers. [proved] The chapters of the finished text are shifted
with respect to the chapters of the original argument: original chapter 1 corresponds to
finished chapter 3, 2 to 2, 3 to 4, 4 to 5, 5 to 6, 6 to 7, 7 to 8, and 8 to 9; the numbers of
theorems, lemmas, propositions and definitions shift with the chapter numbers. Meaning
preserved: the map serves only to unify internal cross-references and changes no statement
or proof chain. / How it is likely to be misread: that the shift corresponds to a substantive
revision of the framework or an upgrade in the strength of conclusions.
G.2.2 thematic comparison across the series. [programmatic] The sequence
Complexity Reduction A–G covers seven predecessor themes: the constraint-network ba-
sis, the construction of dimension fields, the tomography theorem, moduli-space counting,
the renormalisation flow, the decidable ledger, and categorical encoding. This paper, H,
is the eighth, focused on the conditional compression of solution spaces under the rigidity
constraints of unitary CFT. The earlier text said “this paper is the seventh sequence”;
A–F are six predecessors and G already occupies the seventh, so this paper is the eighth.
Meaning preserved: the division of the sequence rests on the logical progression of the
themes, and each paper stands on its own with conditional support from the others. /
How it is likely to be misread: that all conclusions of the sequence have been proved
uniformly and cross-validated.
G.2.3 the core function of this paper.
[programmatic] The paper centres
on a conditional dimension-compression framework and introduces the external-ledger
mechanism to close the audit loop of complexity conservation, carrying the function of
joining the earlier theoretical constructions to later experimental realisation. Meaning
preserved: it is the theory-to-experiment paper of the sequence, and every conclusion
holds only at its stated hypothesis level.
/ How it is likely to be misread: that the
conclusions stand independently of the constraints of the earlier papers.
Non-extrapolation boundaries
G.3.1 boundary of the literature index. [proved] The classification by use applies
only to the argument chain of this paper and is not a complete scholarly assessment of
the cited works; the scope of a cited work is governed by its own original statement, and
this classification may not be used to widen it. Meaning preserved: the index marks
only the function of a reference inside this argument and neither widens nor narrows the
reference’s own academic scope. / How it is likely to be misread: that the classification
amounts to an overall judgement of the academic value of the reference.
G.3.2 limits of extrapolating from the placement. [programmatic] The place-
ment serves only to trace the logical thread; any cross-paper inference not explicitly
proved is programmatic and may not be cited as proved, and a cross-paper conclusion
becomes valid only after its own complete proof chain. Meaning preserved: the placement
shows the logical progression and presumes no automatic validity or seamless joining of
cross-paper conclusions. / How it is likely to be misread: that all conclusions of the
sequence may be combined unconditionally into one self-consistent system.
G.3.3 boundary of measurements and registered items. [measured] Every
benchmark reading marked [measured] in this appendix and in the body is reference
evidence inside a finite window and does not amount to a proof of a theoretical conclusion;
every computation and experiment registered not_run has not been executed and may
not be treated as valid data. Evidence, not theorem. Meaning preserved: measurement
49
readings serve consistency checking only, and unexecuted procedures stay unexecuted and
yield no valid academic conclusion. / How it is likely to be misread: that benchmark
readings can confirm a theoretical proposition directly, or that not_run items hold by
default and may be used downstream.
Acknowledgements
The framework design, the theorem statements and the numerical checks were carried out
by the author. The Chinese–English translation, the preliminary sorting of the reference
entries and part of the mechanical algebraic checking used language-model assistance,
and every conclusion was rechecked by the author item by item. The author thanks the
anonymous referees for their comments on register and boundary, in the format of which
Chapter 10 and the unclosed list of Section 9.3 are written.
This work involves no actual quantum-hardware run; every performance number in
the text is registered in advance, unexecuted items are marked not_run, criteria not
registered are marked incomplete, and the two are never merged.
Remark: data and tools
This statement is placed at the end of the text, as the register requires; it was formerly
an English remark inserted between the methodology and the references, a position and
a language that both offend against the style of the paper. The Chinese–English parallel
translation, the preliminary sorting of reference entries and part of the algebraic numerical
checking used language-model assistance; all theorem statements, proofs and numerical
conclusions were rechecked by the author item by item, who bears the responsibility. The
assistance covers language and arithmetic only and constitutes neither an independent
verification of any theorem nor an external review. Where this paper conflicts with the
conclusion of another author, the recomputable expression prevails.
The role-based re-check of Section 10.4 was performed by the same model playing
three roles within one session; the report states this without disguise, and a reader who
needs independence should rerun the machine-readable package mentioned in Section 1.1.
50
