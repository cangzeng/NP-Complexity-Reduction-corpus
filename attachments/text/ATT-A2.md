Complexity Reduction A2: Representation Invariance
and the Information Deficit of Finite Observation —
Three Negative Propositions
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 17, 2026
Abstract
Two questions recur in complexity arguments and in numerical ones. Can the
query complexity of a search be lowered by giving the search space a different
geometric representation? Can the asymptotic decay rate of a quantity be decided
from data measured at finitely many scales? This paper splits each question into
statements that can be posed exactly and proved, and gives one main theorem with
its auxiliary results for each.
The first class (relabelling): in the black-box unordered search model, no bi-
jective relabelling of the ground set changes the query complexity — upper and
lower bounds are both preserved, because the decision trees are isomorphic under
the relabelling. The statement is written here as a two-way simulation theorem,
together with its exact dual: a many-to-one (non-bijective) map is not covered by
the theorem, and in that case what changes is the problem itself, not the labels.
The second class (query models):
the same search problem has tight costs
Θ(
√
N) (quantum black box with single-point identification), Θ(N) (classical: mem-
bership queries plus adjacency lists, no promise) and Θ(log N) (classical: member-
ship queries plus an interval promise) under the three interfaces. Each item is given
with both bounds: the polynomial method gives the
√
N lower bound and Grover-
style amplitude amplification attains it; the path-graph adversary gives the N lower
bound and sequential scanning attains it; information-theoretic counting gives the
⌈log2(N(N +1)/2)⌉lower bound and bisection attains 2⌈log2 N⌉. The three bounds
imply none of the others, and every acceleration comes from a promise.
The third class (finite observation): for any finite set S of observation points
and any p < q there is a function ∆that equals np pointwise on S and has asymp-
totic exponent q; the construction is explicit, ∆(n) = np + A P(n) nq−k with P a
polynomial whose zero set is exactly S. Two complementary statements are added:
a squeezing criterion (if a two-sided envelope is given by regularly varying func-
tions of one exponent, the true exponent is trapped) and a necessity statement (a
logarithmic error bound inside a single window does not determine the exponent).
Every statement carries an evidence level: structural (equivalence, simulation,
isomorphism), constructive (explicit interpolation, explicit algorithm), or standard
fact (the polynomial method, Grover amplitude amplification). No new algorithm
is designed here, and no unproved numerical assertion is made.
1


Keywords:
query complexity;
relabelling invariance;
decision-tree isomorphism;
promise; finite observation; asymptotic indistinguishability
1
Introduction
1.1
Two questions that are routinely confused
The first question: if the search space is changed from a linear order to a fractal string,
to a tree order, or to a hyperbolic embedding, does the search become faster? The second
question: if a quantity is computed numerically at finitely many scales and appears to
decay like n−α, may one assert that its asymptotic exponent is −α?
The two questions look unrelated and in fact share one structure: both ask whether
a certain transformation — of labels in the first case, of the mode of observation in the
second — carries new information. A transformation of the first kind changes only the
labels and gives the algorithm no new usable information; an observation of the second
kind gives only finitely many points and supplies no cross-scale structure.
question
transformation
new information
one
bijective relabelling
no
two
observation at finitely many points
no (finitely many values
only)
three
adding a promise
yes
Table 1.1: Three transformations and whether they carry new information.
How to read Table 1.1. the third row isolates the only transformation of the three that
carries new information, and it is exactly the one that corresponds to a real acceleration.
Any argument that claims an acceleration without exhibiting a promise is claiming a
transformation of the first or second kind, and the theorems below apply to it.
1.2
Why the language of models
The commonest mistake in the discussion of “does a change of representation make
things faster” is a mixture of models: a black-box lower bound is applied to a model with
adjacency lists, or an algorithm that uses a promise is run on an instance that has none.
The three models are therefore defined separately in Section 2, and each is given its own
pair of bounds in Section 4. Writing them separately has two purposes: it prevents a
misquotation, and it turns “where does the acceleration come from” into a question that
can be checked item by item. Throughout, TO denotes the quantum worst-case tight
value, while TM and TM+ denote classical deterministic worst-case tight values; every
cross-model comparison states its reading, and no same-model speed comparison is made
across them.
2


model
available information
tight cost (reading)
O
single-point identification
Θ(
√
N) (quantum)
M
single-point identification + adjacency lists
Θ(N) (classical)
M+
the above + interval promise
Θ(log N) (classical)
Table 1.2: The three interfaces: information increases downwards, cost decreases downwards.
How to read Table 1.2. the information grows layer by layer and the cost falls layer by
layer; this monotonicity is the formal content of Section 4.5, and it is the only sense in
which the three rows form a hierarchy.
1.3
Four claims
Claim one (relabelling). Under a bijective relabelling the query complexity is exactly
preserved, both bounds included.
Claim two (non-bijective maps). A many-to-one map changes the problem; a search
of size N can be turned explicitly into a search of size N/k, with the lower bound divided
by k in the exponent, that is from Ω(
√
N) to Ω(
p
N/k).
Claim three (separation of models). The three bounds Θ(
√
N) (quantum), Θ(N) and
Θ(log N) (classical deterministic) imply none of the others; and if the interval promise is
given to the black-box model, the black box can bisect as well.
Claim four (finite observation).
Pointwise data on an arbitrary finite set do not
constrain the asymptotic exponent; deciding the exponent requires a cross-scale envelope,
and the envelope must consist of regularly varying functions of the same exponent.
Each claim comes with a rebuttal entry, that is, with the form a counterexample would
have to take: for claim one, exhibit a bijection that changes the complexity; for claim two,
exhibit a many-to-one instance whose complexity is unchanged; for claim three, derive
one of the three bounds from another; for claim four, exhibit finitely many points that
decide an exponent. Each entry is concrete and writable, and the theorem corresponding
to each claim is precisely the proof that closes that entry.
Nothing weaker than the
closure of the entry is claimed anywhere in the paper.
1.4
Interface with existing work
On query complexity: Grover’s search algorithm [2] gives the Θ(
√
N) upper bound,
the polynomial method [4] and the adversary method [3] give matching lower bounds, and
the survey material is in [1] and [5]. Classical decision trees and decision problems are
treated in [6] and [8]. The theory of regular and slow variation is Karamata’s classical
work, of which only the dictionary statement is quoted, in Section 5.5.
A survey of
finite-sample lower-bound estimates is the counting method of Vapnik–Chervonenkis [7],
of which only the same kind of counting is used, in Section 4.3.
Four correspondences are used, and every quotation stops at the level of the name of
a method: [2] for the prototype of the Θ(
√
N) upper bound, [4] for the method behind
the lower bound, [8] for the terminology of decision trees and query models, and [7] for
a precedent in counting. No constant is transplanted, and no assertion of this paper
depends on the proof details of any of the four sources.
1.5
Three objections
First objection: relabelling invariance is trivial, since a bijection is just a renaming.
Answer: yes, it belongs to the structural level. But the triviality is itself useful: precisely
3


because the statement is trivial and exact, it forces the argument “a change of represen-
tation makes things faster” onto the question “where is your relabelling not a bijection”,
and that question is checkable (Section 3.5 gives the check).
Second objection: the separation of models is textbook material. Answer: the three
tight bounds are standard ([2], [4]), and what this paper adds is the organisation into the
form “no implication plus transplantable promise”, together with an information-theoretic
lower bound for the M+ tight value in Section 4.4; that last item is usually omitted from
the common statements.
Third objection: the interpolation construction behind claim four is the trick of pin-
ning values with zeros and buying the exponent with a higher-order term, which is too
easy. Answer: the easiness is the point. It shows that finite observation cannot decide
an exponent not because the technique is insufficient but because no such implication
exists. Section 5.6 discusses what must be added to the class of functions to exclude the
construction.
All three answers are concessions with a qualification, and none of them claims that
something new has been proved; the value of the paper is placed in the organisation and
in the exactness of the statements, not in the novelty of the three facts.
1.6
Structure
Section 2 gives the models, the decision trees and the three conventions. Section 3
gives the relabelling theorem, the decision-tree isomorphism and the many-to-one coun-
terexample. Section 4 gives the tight bounds for the three models, the non-implication
theorem and the promise-transplant theorem. Section 5 gives the interpolation theorem
for finite observation, its window version, the squeezing criterion and the necessity state-
ment. Section 6 gives the unified reading in terms of information. Section 7 gives the
limitations and the discussion, and Section 8 closes.
The sources of the language and of a few facts are listed at the end, numbered as in the
bibliography. [1] Bennett et al. give the complexity background of the three interfaces of
Section 4; [2] Grover’s algorithm is the source of the upper bound in Proposition 3.4; [3]
Ambainis gives the adversary method for the Ω(
√
N) bound of Section 4; [4] Beals et al.
give the polynomial method behind the lower bound of Proposition 3.4; [5] Nielsen and
Chuang give the standard reading of the quantum query model of Section 2; [6] Arora
and Barak give the definitions of decision trees and interfaces of Section 2; [7] Vapnik
and Chervonenkis give the methodological background of the finite-observation section;
[8] Goldreich gives the terminology of reductions and simulation used in Section 3; [9]
Motwani and Raghavan give the probabilistic comparison of Section 3; [10] Karamata
gives the technical source of the definition of the asymptotic exponent; [11] Shor gives
algorithm background outside the query model; [12] Brassard et al. give the query itera-
tion behind Theorem 4.5; [13] Boyer et al. fix the constants quoted in Proposition 3.4 and
Theorem 4.1. All thirteen serve only as background; no assertion of this paper depends
on the proof details of any of them.
4


2
Models and conventions
2.1
The search problem
Definition 2.1 Search problem. Let X be a finite set with |X| = N and let the target
be an unknown element x∗∈X. The search problem is: given a certain access interface
to X, output x∗.
The three components are the same in all three models: a finite set X with N elements,
an unknown target x∗, and an interface which is one of the three defined below. The whole
difference between the models lies in the interface, not in whether X carries a geometry;
the set is the same set in all three cases and the answer is the same element.
2.2
The three interfaces
Definition 2.2 Interface O. The algorithm may call an identification oracle: it queries
i ∈X and receives 1 if i = x∗and 0 otherwise.
Definition 2.3 Interface M.
Beyond O, the algorithm may read the adjacency list
of every vertex, the shape of the graph G being known in advance; the target position is
arbitrary.
Definition 2.4 Interface M+.
Beyond M, there is a promise: there is a fixed linear
order on X such that the position of x∗in that order lies in an unknown interval [L, R]
with 1 ≤L ≤R ≤N. Two further query types are allowed: a prefix-intersection query
Q≤(i) answers “is there a target position ≤i”, and a suffix-intersection query Q≥(i)
answers “is there a target position ≥i”.
interface
extra information
O
none
M
adjacency lists
M+
adjacency lists + interval promise + prefix and
suffix queries
Table 2.1: The extra information carried by each interface.
How to read Table 2.1. the promise is structural information about the position of the
target, and a prefix query is comparison-type information about an endpoint of the in-
terval; these two and the adjacency lists are three different kinds of information, and the
paper keeps them apart deliberately.
2.3
Algorithms and decision trees
Definition 2.5 Deterministic decision tree.
Under interface O a deterministic
algorithm is a binary tree: each internal node is labelled by a query i ∈X, the two edges
correspond to the answers 0 and 1, and each leaf is labelled by an output. The depth of
the tree, that is the maximum number of queries, is written D(A). The requirement is
that for every x∗∈X the leaf reached along the path where the query i is answered 1
exactly when i = x∗outputs x∗.
The three objects of such a tree are a node, one query; an edge, one of the two
answers 0 and 1; and the depth, the number of queries in the worst case. The quantity
5


of interest throughout is the depth, that is the worst case, not the average depth; every
bound in this paper is a worst-case bound, and Section 2.6 explains why the two cannot
be interchanged.
2.4
The quantum query model
For a quantum algorithm a query is the unitary O : |i⟩7→(−1)1i=x∗|i⟩, a phase oracle.
The query count of an algorithm is the number of times it calls O and its inverse; success
is required with probability at least 2/3, or 1 −ε when stated.
The two answer formats differ: the classical oracle returns the bit 1i=x∗, the quantum
one returns the phase |i⟩7→(−1)1i=x∗|i⟩. Both are single-point identification, and the
lower-bound methods differ accordingly, the adversary method being used classically and
the polynomial method quantumly.
2.5
Three conventions
Convention one. “Complexity” means the worst-case number of queries. Time, space
and the number of qubits are not discussed.
Convention two. A “relabelling” means a bijection σ : X →X. In notation, the
instance obtained by replacing the target x∗with σ(x∗) is written Pσ.
Convention three (finite observation).
A “finite observation” means the values
{(s, ∆(s)) : s ∈S} of a function ∆: N →(0, ∞) on a finite set S ⊂(0, ∞); the
“asymptotic exponent” means limn→∞log ∆(n)/ log n, whenever that limit exists.
Three terms are fixed by these conventions: a relabelling is a bijection σ on X; a
finite observation is the values of ∆on a finite set S; and the asymptotic exponent is
lim log ∆(n)/ log n. The exponent, when the limit exists, is read off directly; the construc-
tions of Section 5 are designed so that the limit exists and equals the prescribed q, so
that no ambiguity about existence can be used as an escape from the negative statement.
2.6
Three measures kept apart
measure
definition
used here
worst case
the depth D(A)
yes (all
main
results)
average case
depth averaged uniformly over instances
no (Sec-
tion 7.1,
limitation
two)
expectation
over the random bits of the algorithm
no
Table 2.2: Three measures of cost, only the first of which is used.
How to read Table 2.2. every tight value in this paper is a worst-case query count; bounds
for the average and for the expectation cannot be inferred from a worst-case bound, and
the table exists so that no reader has to guess which measure a number belongs to.
The three measures cannot be mixed, and mixing them produces two familiar errors.
The first: concluding from a worst-case Ω(
√
N) that “the average case is also
√
N”. This
fails; the average can be much lower, as when one guesses a random element and needs
N/2 queries on average, which however is a different problem setting. The second error is
the converse inference from an average-case bound to a worst-case bound, which fails even
more plainly. There is no free implication in either direction, and when both measures
6


happen to share a tight value, that coincidence is a theorem about the problem and has
to be proved as one.
3
Relabelling invariance
3.1
The formal statement
Theorem 3.1 Relabelling invariance, structural level. Let σ : X →X be a bijec-
tion, let P be a search problem and let Pσ be the problem obtained by replacing the target
x∗with σ(x∗). Under interface O, classical or quantum, deterministic or randomised,
with any prescribed success probability ε < 1/2, the worst-case query complexities of P
and of Pσ are equal.
What the label preserves. the branch that holds under the hypotheses of Section 3.1,
namely an exact equality of two worst-case query counts under a bijection that leaves
the interface alone. How it is misread. as an unconditional statement about arbitrary
transformations of the ground set, or as a statement that includes the many-to-one case
of Section 3.6.
Proof. First the inequality ≤. Let A be an algorithm for Pσ. Turn it into an algorithm
A′ for P: when A issues a query i, the simulator A′ asks O for σ(i) and passes the answer
back unchanged. Since σ is a bijection, i = x∗if and only if σ(i) = σ(x∗). Hence the query
sequence of A′ corresponds one-to-one to that of A on the instance σ(x∗), the output is
the same, the success probability is the same and the query count is the same. Therefore
the complexity of P is at most that of Pσ. The reverse inequality uses σ−1 in the same
way.
□
Two directions are used and only one hypothesis enters: σ is a bijection, and no
structure of X is used at all. This is worth saying explicitly because it locates the exact
failure point of the arguments to be excluded in Section 3.10: those arguments always
smuggle in a quantity that is not preserved by an arbitrary bijection.
3.2
Isomorphism of decision trees
Theorem 3.2 Decision-tree isomorphism, structural level.
Under the hypothe-
ses above, the deterministic decision trees of P and of Pσ correspond one-to-one up to
isomorphism, and the correspondence preserves depth.
What the label preserves. sameness at the structural level: it fixes an isomorphism class,
not a particular map or representative. How it is misread. as a level-by-level isomorphism,
a natural isomorphism, or an isomorphism that can be written down explicitly.
Proof. Given a decision tree T for P, replace the query i at every node by σ(i), obtaining
a tree T σ. For an arbitrary x∗, the path determined by x∗in T, in which the query i is
answered 1i=x∗, agrees step by step with the path determined by σ(x∗) in T σ, in which
the query σ(i) is answered 1σ(i)=σ(x∗) = 1i=x∗; and the leaf output is carried from x∗to
σ(x∗). Hence T σ is a decision tree for Pσ of the same depth. The converse uses σ−1.
□
The isomorphism is label-level: the tree shape, the depth and the answer pattern along
every path are unchanged, and only the labels carried by the nodes are transported by σ.
Consequently nothing that is computed from the shape of the tree alone can distinguish
7


P from Pσ, which is the reason the three lower-bound methods of Section 4 all survive
relabelling.
what is transported
how, in T σ
the query i at a node
becomes σ(i)
the leaf output x∗
becomes σ(x∗)
the depth
unchanged
the answer pattern along each path
unchanged
Table 3.1: The four items transported by the relabelling, and the four that stay.
How to read Table 3.1. the first two rows are transported and the last two are invariant;
the table is the bookkeeping behind Theorem 3.2, and the invariance of the last two rows
is what makes every lower bound survive.
3.3
Lower bounds move with the relabelling
Corollary 3.3 . If the worst-case query complexity of P under interface O is Ω(f(N)),
classical or quantum, then so is that of Pσ.
Proof. By the equality of Theorem 3.1 the two complexities are equal.
□
Three lower-bound methods are used in this paper and all three survive relabelling.
The adversary method survives because the decision trees are isomorphic; the polynomial
method survives because the range of the oracle output is the same; and the counting
argument survives because the number of leaves is the same. In each case the reason is
the same: the method depends only on the answer structure of the decision tree or of the
oracle, never on the values of the labels.
3.4
The square-root bound of unordered search as a special case
Proposition 3.4 . Under interface O the complexity of unordered search is Θ(
√
N): the
lower bound Ω(
√
N) is given by the polynomial method [4] and the upper bound O(
√
N)
by Grover amplitude amplification [2].
What the label preserves. the branch that holds under the hypotheses of Section 3.4,
namely the standard two-sided statement in the black-box model with a fixed success
threshold. How it is misread. as an unconditional statement about arbitrary models, or
as a statement about the average-case number of queries.
The two directions together give Θ(
√
N), and this number is unchanged by any bi-
jective relabelling of the label system: this is the first concrete instance of Theorem 3.1,
and the instance that the arguments of Section 3.10 most often try to evade.
3.5
A corollary: one operable test
Corollary 3.5 The test.
Suppose an argument claims that after relabelling by some
geometric quantity, for instance a fractal dimension, the query complexity falls from f(N)
to g(N) < f(N). Then the argument is valid only if one of the following two conditions
holds: (a) the relabelling σ is not a bijection, in which case what has changed is the
problem, see Section 3.6; or (b) the new model supplies the algorithm with queryable
information that the old model did not supply, such as adjacency lists, promises or subset
tests, see Section 4.
8


What the label preserves. the branch that holds under the hypotheses of Section 3.5,
namely a dichotomy between a non-bijective map and a genuinely richer interface. How
it is misread. as an unconditional statement about arbitrary alterations of a problem, or
as a claim that the two conditions exhaust all conceivable escapes from a lower bound.
There is no third channel. If σ is a bijection and the interface is unchanged, Theo-
rem 3.1 gives exact invariance, and the claimed fall from f to g is a contradiction with a
proved equality rather than a gap in the literature.
the commuting square
instance x∗
instance σ(x∗)
tree T
tree T σ
σ
σ
solve
solve
both paths have the same length:
same depth, same answers
the two escape channels
(a) σ not a bijective: size N/k, bound
p
N/k
(b) interface richer: promise, prefix
query, adjacency list
no third channel: bijection and same
interface forces exact invariance
left: a bijective relabelling moves the instance and the tree by the same map, so the
two solution paths have equal length; right: an argument that claims a shorter path
must use one of the two channels, and the two are exactly (a) and (b) of Corollary 3.5.
Figure 3.1: Relabelling as a commuting square.
Left: the map σ acts on instances and on
decision trees simultaneously, and the two routes from an instance to its decision have equal
length. Right: the only two channels through which a claimed shortening can pass.
3.6
Non-bijective maps: the size of the problem is compressed
Proposition 3.6 Many-to-one maps, constructive level.
Let φ : X →Y be k-to-
one, so that |Y| = N/k and every y has k preimages, and suppose interface O can only
query y ∈Y. Then replacing “find x∗in X” by “find φ(x∗) in Y” changes the problem
size from N to N/k and the lower bound from Ω(
√
N) to Ω(
p
N/k).
What the label preserves. the existence of the stated object under the stated hypotheses;
existence by itself carries neither constructibility nor uniqueness. How it is misread. as
an explicit construction that is also computable and unique, or as a claim about the
complexity of the original problem.
Proof. On Y the target y∗= φ(x∗) is unknown and the algorithm can only ask whether
y = y∗, which is standard unordered search over a set of size N/k, with lower bound
Ω(
p
N/k). What has changed is the problem: the answer is no longer x∗but its image,
or equivalently the set of its preimages.
□
The magnitude of the gain is exactly the half power of k, since
p
N/k =
√
N/
√
k,
and it comes from the compression of the problem, not from the representation.
Corollary 3.7 .
Grouping X by some geometric quantity, for instance the covering
number of a rectangle, and treating one group as a single cell, is equivalent to applying a
many-to-one map: the acceleration factor is
√
k, where k is the number of preimages per
group. An argument that claims an acceleration without stating k has not said how much
the problem was compressed.
9


map
size
lower bound
bijection
N
Ω(
√
N)
k-to-one
N/k
Ω(
p
N/k)
Table 3.2: The two rows of the dichotomy, with the size of the problem and the lower bound.
How to read Table 3.2. the second row is the whole content of the “compression” idiom:
the acceleration is
√
k, it is bought by shrinking the problem, and an argument that does
not name k has not yet named its gain.
3.7
A more general two-way simulation lemma
Abstracting the proof of Theorem 3.1 gives a lemma that says which transformations
fail to change the complexity, and the answer is a statement about the coupling between
algorithm and interface.
Lemma 3.8 Two-way simulation, structural level.
Let the problems P and P ′
carry one interface each, and suppose there are maps f : interface(P ′) →interface(P)
and g : answers →answers such that, for every instance of P ′ and every allowed query q′,
the answer of the oracle of P at f(q′), passed through g, equals the answer of the oracle of
P ′ at q′; and suppose the correspondence of targets is a bijection. Then every algorithm
for P ′ translates query by query into an algorithm for P with the same query count and
the same success probability, and conversely.
What the label preserves. the two-way equivalence stated in Section 3.7: both directions
hold on the given class, and deleting either one leaves only a one-sided implication. How
it is misread. as a single direction used on its own as a sufficient condition, which would
silently drop the other half of the equivalence.
Proof. Translate query by query: the simulator keeps the state of the algorithm for P ′;
whenever that algorithm issues q′, the simulator asks the oracle of P for f(q′) and hands
back g(answer).
By hypothesis every handed-back value is correct, so the whole run
agrees with the run of P ′: the query count is the same and the success event is the same.
The reverse direction is symmetric.
□
The bijection hypothesis enters twice: once in the correspondence of targets and once,
in Theorem 3.1, in the map σ itself. Under interface O the map f is σ itself, transporting
query indices, and g is the identity. Under interface M the map f would also have to
transport the adjacency lists, and an adjacency list is not a query but information supplied
in advance, so the lemma does not apply: this is the formal reason why Theorem 3.1 does
not cover M.
3.8
A transformation that is easily confused: delaying the oracle
Consider the operation of delaying an oracle answer by one step, so that the query
is recorded now and answered at the next step. The query count does not change and
the success probability does not change, but the timeline of the algorithm does. Such
an operation leaves the complexity alone only because the complexity counts queries; if
the cost were measured in time steps, the operation would change it. The invariance
statements of this paper are therefore statements about one specific quantity, the query
count, and not the claim that nothing changes at all.
Three transformations are worth setting side by side. A relabelling leaves both the
query count and the time steps unchanged. Delaying an answer leaves the query count
10


unchanged and adds one time step. Passing to interface M changes both, since new
information enters and the model of access changes.
3.9
Relabelling and “geometric quantities”
A geometric quantity — a fractal dimension, the curvature of a hyperbolic embedding,
the depth of a tree — is a labelling function that can be put on X; a relabelling σ can
transport such a function arbitrarily. Theorem 3.1 says that the complexity is insensitive
to the values of the labelling function. More precisely:
Proposition 3.9 Insensitivity to the labelling function, structural level.
Let
φ : X →Y be a labelling map, a bijection that attaches to each element of X a label in Y,
and suppose the algorithm may read the labels but nothing beyond them. Then the search
complexity on X equals the search complexity on Y.
Proof. Pull the algorithm on Y back to X through φ−1 and simulate query by query, as
in Theorem 3.1.
□
Three label systems illustrate the point: the integer order with labels in {1, . . . , N},
a fractal string with labels in {0, 1}∗, and the nodes of a tree with labels in V (T). In all
three cases the complexity is the same, and the only difference lies in what Y looks like.
3.10
A claim that fails: geometric quantities as lower-bound pa-
rameters
Three argument forms recur in the literature, and each conflicts with Theorem 3.1.
The first: “a set of fractal dimension d needs Nd/2 queries”. The expression N d/2 depends
on the numerical value of a label, and Theorem 3.1 excludes exactly that dependence. The
second: “a hyperbolic embedding reduces the diameter, hence reduces the complexity”.
The diameter is a labelling function, not a query structure. The third: “the tree depth is
less than N, hence fewer than N queries are needed”. The tree order is itself a label. In
each case the quantity that is claimed to control the complexity is transported arbitrarily
by a bijection, and by Theorem 3.1 the complexity cannot depend on it.
4
Tight bounds for the three interfaces
4.1
The summary table
iface.
available information
lower bound
upper bound
tight value (reading)
O
single-point identification
Ω(
√
N)
O(
√
N)
Θ(
√
N) (quantum)
M
+ adjacency lists
N −1
N −1
Θ(N) (classical)
M+
+ interval promise + prefix query
⌈log2
N(N+1)
2
⌉
2⌈log2 N⌉
Θ(log N) (classical)
Table 4.1: The three interfaces with their lower bounds, upper bounds and tight values.
How to read Table 4.1. the three rows use three different lower-bound methods, the
polynomial method, an adversary and a counting argument, and three different upper-
bound methods, amplitude amplification, sequential scanning and bisection; the column
headed “reading” states which of the two registers, quantum or classical deterministic,
the number refers to.
11


4.2
The tight value for the black-box interface
Theorem 4.1 Tightness for O, standard-fact level. For search over an N-element
set under interface O: the quantum worst-case lower bound is Ω(
√
N) with success prob-
ability at least 2/3 and the quantum upper bound is O(
√
N); the classical lower bound is
N and the classical upper bound is N.
What the label preserves. the branch that holds under the hypotheses of Section 4.2, that
is the standard black-box statement with a fixed success threshold and no promise. How it
is misread. as an unconditional statement covering promised instances, or as a statement
about randomised classical algorithms with a different threshold.
The classical and quantum rows differ by exactly the square root, and the difference
comes from the phase structure of the oracle. It is worth recording that the quantum
acceleration is insensitive to the shape of the labels: the polynomial method sees only
the answer vector of the oracle.
The shape of the lower-bound argument is as follows, without reproving it, the ref-
erence being [4]. Let a quantum algorithm make T queries with success probability at
least 2/3. For each possible target y write the acceptance probability as a polynomial py
of degree at most 2T in the oracle outputs. For y̸ = y′ there is a point at which py and
py′ differ by at least 1/3, by the success condition and the interpolation property of the
operators. A Markov-type inequality relating the degree of a polynomial to the size of
its values on a bounded interval then gives T = Ω(
√
N). Three steps, and none of them
refers to a geometric quantity attached to the labels: this is the method-side counterpart
of Section 3.
4.3
Tightness for the model with lists and without a promise
Theorem 4.2 Tightness for M without a promise, structural level.
Under
interface M and without a promise there is an N-vertex graph G, namely the path, for
which N −1 membership queries are necessary in the worst case; sequential scanning
attains N −1. Hence the tight value is Θ(N).
What the label preserves. the existence of the stated object under the stated hypotheses;
existence by itself carries neither constructibility nor uniqueness. How it is misread. as an
explicit construction that is also computable and unique, or as a statement about every
graph on N vertices.
Proof (lower bound). Take G to be the path on N vertices. Suppose an algorithm asks at
most k < N −1 vertices and receives the answer “no” to all of them. Since k < N −1, at
least two vertices remain unqueried, and the algorithm cannot tell on which of them the
target lies; hence some instance fails. Therefore N −1 queries are necessary in the worst
case. For the upper bound, query N −1 vertices in order; if all answers are negative, the
last vertex must be the target.
□
The lower and upper bounds coincide, so the tight value is exactly N −1, and the
adjacency list is of no use at all: on a path the adjacency relation says nothing about
where the target sits.
4.4
Tightness for the promised model
Theorem 4.3 Tightness for M+, structural level.
Let the query types of M+ be
the prefix and suffix intersection queries: Q≤(i) answers “is there a target position ≤i”,
12


that is L ≤i, and Q≥(i) answers “is there a target position ≥i”, that is R ≥i. The target
is the definite interval [L, R] with 1 ≤L ≤R ≤N. Then the upper bound is 2⌈log2 N⌉
queries, the lower bound is ⌈log2(N(N + 1)/2)⌉queries, and the tight value is Θ(log N).
What the label preserves. the existence of the stated objects under the stated hypotheses;
existence by itself carries neither constructibility nor uniqueness. How it is misread. as an
explicit construction that is also computable and unique, or as a statement about every
query type that mentions an interval.
Proof (upper bound). Bisect on L: the predicate i 7→Q≤(i) = 1L≤i is monotone non-
decreasing in i, so bisection on [1, N] for its least true point yields L in ⌈log2 N⌉queries.
The same for R with the predicate i 7→Q≥(i) = 1R≥i, which is monotone non-increasing
in i; bisection for its greatest true point yields R in ⌈log2 N⌉queries. In total 2⌈log2 N⌉.
□
Proof (lower bound, counting). A deterministic algorithm is a binary tree of depth d with
at most 2d leaves. Every interval [L, R], of which there are N(N + 1)/2, corresponds to a
different correct output, namely the interval itself, so the intervals must occupy different
leaves. Hence 2d ≥N(N + 1)/2 and d ≥⌈log2(N(N + 1)/2)⌉.
□
Two readings of the lower bound matter. If the task is to output the whole interval,
the requirement is at least N(N +1)/2 leaves and the bound is ⌈log2(N(N +1)/2)⌉. If the
task is only to output one position inside the interval, the requirement drops to N leaves
and the bound weakens to ⌈log2 N⌉. This paper takes the first reading, since determining
the interval is the task that the promise is about.
4.5
Non-implication and strict separation
Theorem 4.4 Strict separation, structural level.
Let TO(N) be the quantum tight
value of interface O and let TM(N) and TM+(N) be the classical deterministic tight values.
Then TM+(N) = o(TO(N)) and TO(N) = o(TM(N)), so the three bounds imply none of
the others. Concretely: the Ω(
√
N) lower bound of TO cannot be used for M, where the
tight value is N −1, larger than
√
N; the N lower bound of TM cannot be used for M+,
where the tight value is Θ(log N), smaller than N; and the O(log N) algorithm of TM+
cannot be used for M, where without a promise the prefix query is undefined and the
access model contains no such query.
What the label preserves. the branch that holds under the hypotheses of Section 4.5,
namely the three tight values in their own registers, compared only through elementary
inequalities. How it is misread. as a same-model speed comparison between a quantum
and a classical register, or as a statement that one of the three bounds is empty.
Proof. Insert the tight values of Theorems 4.1–4.3 and compare elementarily: log N =
o(
√
N) and
√
N = o(N −1).
□
bound
model
cannot be used for
reason
Θ(
√
N)
O
M, M+
the tight value of M is larger, that of M+ smaller
Θ(N)
M
O, M+
the tight value of O is smaller, that of M+ smaller
Θ(log N)
M+
M
no promise, no prefix query
Table 4.2: Which bound may not be transported to which model, and why.
How to read Table 4.2. “cannot be used” has two distinct reasons, namely a different tight
value and a definition that fails; the third row is of the second kind, since the algorithm
refers to a query that the other model does not possess.
13


4.6
Transplanting the promise: the acceleration comes from in-
formation
Theorem 4.5 Transplantation of the promise, structural level.
Let interface
O∗supply prefix and suffix intersection queries together with the interval promise but no
adjacency lists. Then under O∗there is an algorithm with 2⌈log2 N⌉queries, of the same
order as under M+.
What the label preserves. the existence of the stated object under the stated hypotheses;
existence by itself carries neither constructibility nor uniqueness. How it is misread. as
an explicit construction that is also computable and unique, or as a claim that adjacency
lists are useless in every model.
Proof. The upper-bound proof of Theorem 4.3 uses only the bisection of the two monotone
predicates Q≤and Q≥, and never the adjacency lists.
Hence the same algorithm is
available under O∗with the same query count.
□
iface.
prefix query
promise
adjacency list
complexity
O
no
no
no
Θ(
√
N)
M
no
no
yes
Θ(N)
M+
yes
yes
yes
Θ(log N)
O∗
yes
yes
no
Θ(log N)
Table 4.3: Four interfaces and the four items of information they carry.
How to read Table 4.3. the last row has the same order as the third while carrying no
adjacency lists: the adjacency lists neither accelerate O nor enter the algorithm of M+,
so their presence is decoration.
Three verdicts follow, and they are the practical content of the section. The claim
that a geometry lowers the complexity is false, by Theorem 3.1. The claim that a promise
plus a prefix query lowers the complexity is true, by Theorems 4.3 and 4.5. The claim
that adjacency lists lower the complexity is false, since Theorem 4.2 gives the tight value
N −1 and Section 4.6 does not use them.
4.7
Comparing the three bounds and reading the numbers
N
TO:
√
N (quantum)
TM: N −1 (classical)
TM+: log2
N(N+1)
2
(classical)
16
4
15
7
64
8
63
11
256
16
255
15
1024
32
1023
19
Table 4.4: The three tight values at four sizes.
How to read Table 4.4. the separation grows with N: at N = 1024 the quantum black-box
value 32 is already close to the M+ lower bound 19, while the M value 1023 stays two
orders of magnitude above both.
The table has one counter-intuitive feature. At N = 1024 the quantum value
√
N = 32
and the classical lower bound of M+, which is 19, are of the same order, whereas both
differ from the classical TM = 1023 by two orders of magnitude. This is an order-of-
magnitude comparison across registers — the TO column is quantum, the other two are
classical — and not a same-model speed comparison. Inside one classical model the tight
14


value of interface O is Θ(N) by the classical half of Theorem 4.1, of the same order as
TM; inside that model the acceleration comes from the promise, which lowers the tight
value from Θ(N) to Θ(log N).
Two asymptotic readings make the same point. Comparing
√
N with N, the ratio
diverges like N 1/2; comparing log N with
√
N, the ratio
√
N/ log N, which is 32/10 = 3.2
at N = 1024, diverges only logarithmically, so at moderate sizes the two are separated
by a constant factor that a numerician may find unimpressive.
4.8
On the constants of the tight values
The upper bound of M+ is 2⌈log2 N⌉and the lower bound is ⌈log2(N(N + 1)/2)⌉=
2 log2 N −1 + o(1). The ratio tends to 1 and the two differ by a constant between 1
and 2, so the tight value of M+ is almost exactly 2 log2 N. Nothing in the argument is
asymptotic in a hidden way: the counting bound is exact for every N, and the bisection
bound is exact for every N.
three growth curves
log N
log T
TM = N −1
TO =
√
N
TM+ = log N
information versus cost
O: point test; quantum →Θ(
√
N)
M: lists, no promise →Θ(N)
M+, O∗: promise, prefix →Θ(log N)
more information, less cost: the
arrow is monotone downward
left: on log–log axes the three tight values are straight lines of slope 1, 1/2 and 0; right: the four inter-
faces sorted by the amount of information they carry, with the cost falling as the information grows.
Figure 4.1: The three tight values. Left: their growth on logarithmic axes, with slopes 1, 1/2
and 0. Right: the four interfaces ordered by information, with the cost decreasing downwards.
4.9
Interface with decision-tree theory
The deterministic decision tree of interface O is the decision tree of unordered search:
every internal node must ask about a different element, since a repeated query is useless,
hence the depth is at least N −1. This agrees with Theorem 4.2, and the reason is
instructive: the classical half of O and the promiseless half of M share this quantity
exactly, the only difference being that M carries adjacency lists which are not used.
4.10
The common structure of the three lower-bound methods
The three methods, adversary, polynomial and counting, look different and share one
structure: each finds a small set in the space of answer sequences that no decision tree
can distinguish.
The adversary exhibits at least two all-negative instances, giving N −1 on the path
graph. The polynomial exhibits two targets whose acceptance probabilities differ by at
least 1/3 while both are polynomials of degree at most 2T.
The counting argument
exhibits more intervals than there are leaves, that is 2d ≥N(N + 1)/2. In each case the
15


lower bound is a relation between a measure of the decision tree — its size, its degree,
its leaf count — and N.
The reading of the common structure is that a lower bound is a statement about how
large the decision tree has to be, and the three methods differ only in how they measure
that size: adversarially, algebraically or by counting. This is why the three tight values
have different shapes,
√
N, N and log N, while the underlying object is one and the same.
4.11
A glance at the three bounds
N
TO = ⌈
√
N⌉
TM = N −1
TM+ = ⌈log2
N(N+1)
2
⌉
4
2
3
4
8
3
7
6
16
4
15
7
32
6
31
9
Table 4.5: Small sizes, where the ordering of the three values is not yet the asymptotic one.
How to read Table 4.5. at N = 4 the M+ value exceeds both others, because determining
the whole interval asks for more information than finding one element; from N = 8
onwards M+ is the smallest, and the asymptotic ordering of Table 4.4 has set in.
4.12
Interval intersection queries: what would change
Every bound of this section is stated for a query type that names a side: a prefix
query asks whether the target lies below a point, a suffix query whether it lies above.
The natural generalisation, an interval intersection query Q[i,j] that answers whether the
target lies in [i, j] and names neither side, is not covered, and it is worth saying why the
omission is not cosmetic.
Two facts are clear. On the one hand, a prefix query is an interval query with j = N
and a suffix query is an interval query with i = 1, so the interval type is at least as
strong as the two used here; the upper bound 2⌈log2 N⌉therefore survives. On the other
hand the counting lower bound survives a fortiori, since it counts the number of possible
answers and not the number of query types. What is unclear is whether the interval
type is strictly stronger, that is whether the lower bound can be raised. A single interval
query can exclude a middle range, which two prefix queries cannot do in one step, so one
expects an improvement; whether the improvement reaches a constant factor or changes
the exponent is open, and it is registered as F3 in Appendix F.
There is a methodological point in this. The three tight values of Table 4.1 are tight
for the query types named in the table and for nothing else. A reader who quotes Θ(log N)
for “queries about intervals” in general is quoting a theorem about a strictly smaller class
of queries, and the gap is exactly where F3 sits.
4.13
What the classical half of the black-box model does and
does not say
The classical half of Theorem 4.1 gives N for both bounds, while Theorem 4.2 gives
N −1 for the promiseless model with adjacency lists. The two numbers differ by one and
the difference is not an artefact: in the promiseless model the last vertex need not be
queried, since if all others answer no the target is determined, whereas in the black-box
model the algorithm must confirm. This is a small illustration of a general principle
16


of this paper: a bound belongs to an interface, and a change of interface changes the
constant before it changes the exponent.
Nothing about the adjacency lists enters either number. Their presence in the promise-
less model is a reminder that information which is supplied but never queried is not in-
formation at all in the sense used here; the formal reading is that of Section 3.7, where an
adjacency list fails to be a query and so cannot be transported by the simulation lemma.
5
Finite observation and the asymptotic exponent
5.1
Definitions
Definition 5.1 Asymptotic exponent.
For ∆: N →(0, ∞), if the limit
limn→∞log ∆(n)/ log n exists it is called the asymptotic exponent of ∆and written
Exp(∆).
Definition 5.2 Finite observation. Let S ⊂N be finite and let v = (vs)s∈S be a family
of positive numbers. Say that ∆agrees with (S, v) if ∆(s) = vs for every s ∈S.
A finite observation is therefore nothing more than a set of values on a finite set; the
phrase carries no claim that the values are approximate, and Section 5.9 insists on the
difference between an imprecise value and an insufficient set of points.
5.2
The interpolation theorem
Theorem 5.1 Interpolation does not determine the exponent, constructive
level. Let S ⊂N be finite, let p > 0 and q > p. Then there is ∆: N →(0, ∞) such that
(i) ∆(s) = sp for every s ∈S, and (ii) Exp(∆) = q.
What the label preserves. the direction and the order of magnitude of the statement,
together with the existence of the object; no exact constant is given. How it is misread.
as an exact identity for all n, or as a statement that holds uniformly in every parameter
without the explicit choice of A.
Proof. Put k = |S|, P(n) = Q
s∈S(n −s) and M = max S. Define
∆(n) = np + A P(n) nq−k,
with A > 0 to be chosen. For (i): if s ∈S then P(s) = 0, hence ∆(s) = sp. For (ii):
∆(n)
nq
= np−q + A P(n)
nk .
As n →∞one has P(n)/nk = Q
s∈S(1 −s/n) →1, while np−q →0 because q > p; hence
∆(n)/nq →A > 0, and therefore
lim
n→∞
log ∆(n)
log n
= lim
n→∞
log
 Anq(1 + o(1))

log n
= q.
Positivity: for n > M one has P(n) > 0, so the second term is non-negative and ∆(n) ≥
np > 0. For the finitely many 1 ≤n ≤M with n /∈S, set
A := 1
2 min
n
np
|P(n)| nq−k : 1 ≤n ≤M, n /∈S
o
,
17


and A = 1 if that set is empty; then A|P(n)|nq−k ≤np/2 and hence ∆(n) ≥np/2 > 0. □
The construction does exactly two things: it pins finitely many values with the zeros
of a polynomial, and it prescribes the exponent with a higher-order term. Positivity costs
nothing asymptotically, since the sign of P is settled once n > M and only finitely many
points need a small A.
5.3
The window version and the downward push
Corollary 5.2 Window version. Let S = {N0, N0 + 1, . . . , N0 + W −1} be an integer
window of length W and let q > p > 0. Then there is ∆equal to np on S with Exp(∆) = q.
What the label preserves. the existence of the stated object under the stated hypotheses;
existence by itself carries neither constructibility nor uniqueness. How it is misread. as an
explicit construction that is also computable and unique, or as a statement about infinite
windows.
Proof. The set S is finite with k = W, so Theorem 5.1 applies directly.
□
Theorem 5.3 The exponent can be pushed down, constructive level. Let S ⊂N
be finite, let vs > 0 and let q ∈(0, ∞) be arbitrary. Then there is ∆: N →(0, ∞) with
∆(s) = vs for s ∈S and Exp(∆) = q.
What the label preserves. the direction and the order of magnitude of the statement
together with the existence of the object; no exact constant is given. How it is misread.
as an exact identity, or as a statement restricted to q > p as in Theorem 5.1.
Proof. Let k = |S| and M = max S. By Lagrange interpolation there is a polynomial R
of degree at most k −1 with R(s) = vs −sq for every s ∈S. Define ∆(n) = nq + R(n)
for n > M, ∆(n) = 1 for n ≤M with n /∈S, and ∆(n) = vs for n ∈S. For positivity:
R(n)/nq →0 as n →∞, so ∆(n) > 0 for all sufficiently large n; the finitely many n > M
with nq + R(n) ≤0 are then reset to 1, which changes neither the values on S nor the
asymptotics. Hence ∆(n)/nq →1, so Exp(∆) = q, and every value on S is correct.
□
The two theorems differ exactly in whether the exponent is above or below the ob-
served one. Theorem 5.1 lets a higher-order term dominate, which requires q > p; The-
orem 5.3 interpolates the difference vs −sq directly, which works for every q including
q < p. Nothing is left of the observed data after Theorem 5.3: the observations fix finitely
many values of the interpolating polynomial and the exponent is chosen at will.
the set S
constructible
reference
arbitrary finite set
yes
Theorem 5.1
integer window
yes
Corollary 5.2
infinite set
not always
Section 5.5
Table 5.1: Three shapes of an observation set and what can be interpolated on each.
How to read Table 5.1. the boundary is between finite and infinite: on a finite set the
exponent is free, and on an infinite set the exponent is constrained, but only by a cross-
scale envelope and not by any finite amount of data.
5.4
Finite observation constrains no exponent
Theorem 5.4 Zero information, structural level.
Let (S, v) be an arbitrary finite
observation, with S ⊂N finite and vs > 0. Then for every q ∈(0, ∞) there is ∆q agreeing
with (S, v) and satisfying Exp(∆q) = q.
18


What the label preserves. the existence of the stated objects under the stated hypotheses;
existence by itself carries neither constructibility nor uniqueness. How it is misread. as
an explicit construction that is also computable and unique, or as a statement about a
particular family of functions.
Proof. Apply Theorem 5.3 with the given (S, v) and the given q; the construction there
is uniform in q and uses only R(s) = vs −sq.
□
A direct corollary is worth stating in words.
Any inference rule that reads only
finitely many observation points cannot have a singleton as its possible output set: if it
were correct for every ∆agreeing with the observation, it would have to output q for
every q, which is impossible. Enlarging the reading does not require reading everything;
what it requires is a two-sided structure that spans scales.
5.5
The squeezing criterion: when the exponent is determined
Theorem 5.5 Squeezing criterion, structural level.
Let ℓ, u : N →(0, ∞) satisfy
ℓ(n) = npL(n) and u(n) = npU(n), where L and U are positive slowly varying functions,
that is L(λn)/L(n) →1 for every λ > 0, and likewise for U. If ℓ(n) ≤∆(n) ≤u(n) for
all n ≥n0, then Exp(∆) = p.
What the label preserves. the branch that holds under the hypotheses of Section 5.5,
namely a two-sided envelope whose two sides are slowly varying with the same exponent.
How it is misread. as an unconditional statement about any two-sided bound, or as a
statement about one-sided bounds.
Proof. Take logarithms and divide by log n:
p + log L(n)
log n
≤log ∆(n)
log n
≤p + log U(n)
log n
.
For a slowly varying function log L(n)/ log n →0, which is an equivalent form of
Karamata’s theorem, see Appendix A.5.
Both ends tend to p, so the squeeze gives
log ∆(n)/ log n →p.
□
The hypothesis “envelope of one exponent” contains two requirements: a bound from
both sides, and the same exponent on both sides. A two-sided bound with two different ex-
ponents constrains the exponent to an interval and determines nothing, as Appendix A.6
shows with ℓ(n) = n2 and u(n) = n3.
5.6
What it would take to exclude the interpolation
The constructions of Theorems 5.1 and 5.3 do two things only: pin finitely many
points with zeros or with interpolation, and prescribe the exponent with a term that
dominates asymptotically. To exclude them one must restrict the class of functions so
that this writing is forbidden. Three restrictions are common. Monotonicity, or convexity,
constrains the shape between the observation points but does not exclude the exchange of
exponents, as Section 5.7 shows. A finite-parameter analytic family, in which one already
assumes ∆(n) = Cn−α(1 + o(1)) with finitely many parameters, does determine α under
an identifiability condition, but that has replaced the question by identification inside a
family. A cross-scale two-sided envelope determines the exponent by Theorem 5.5, at the
price of data that spans scales. The three costs are, in order: not enough, a different
question, and more data.
19


5.7
Monotonicity does not stop interpolation
Add to the previous paragraph the requirement that ∆be eventually monotone non-
increasing, and finite observation is still insufficient to determine the exponent.
The
construction is a splice.
Given S = {s1 < · · · < sk} and values vi decreasing in i,
first apply Theorem 5.3 to obtain ∆agreeing with the observation with Exp(∆) = q.
Then, for n > max S, replace ∆by a monotone splice that decreases from vk to the
prescribed asymptotic shape, for instance ∆(n) = vk(n/ max S)−q′ on a transitional range,
chosen so that the spliced function is monotone non-increasing throughout and decays
with exponent q.
The values on S are untouched, the monotonicity holds from the
splice onwards, and the exponent is the prescribed one: an interpolating instance that is
eventually monotone.
The conclusion is that monotonicity cannot replace a two-sided envelope. What it
constrains is the local shape between neighbouring points; what it does not constrain is
the exponent at infinity, which is a statement about a limit and not about neighbours.
5.8
A worked envelope
The criterion of Theorem 5.5 asks for two-sided bounds, and one hand-computable
example shows how the exponent is trapped. Take ℓ(n) = n2/ log n and u(n) = n2 log n.
Both are n2 times a slowly varying function, since 1/ log n and log n are both slowly
varying, so both have exponent 2. If a function ∆satisfies ℓ≤∆≤u for all n ≥n0,
then Exp(∆) = 2 by Theorem 5.5.
n
ℓ(n) = n2/ log n
u(n) = n2 log n
width of the envelope in logs
10
100/2.303 = 43.4
230.3
2 log log 10 = 1.60
100
104/4.605 = 2171.5
46051.7
2 log log 100 = 3.05
1000
106/6.908 = 144764
6.908 × 106
2 log log 1000 = 3.86
Table 5.2: A two-sided envelope of exponent 2, read numerically at three scales.
How to read Table 5.2. the envelope is wide in absolute terms and narrow in relative ones:
its logarithmic width is 2 log log n, which grows, but divided by log n it tends to 0, so
log ∆/ log n is trapped in 2 ± log log n/ log n →2.
5.9
Two kinds of error in finite observation
The statement “finite observation cannot determine the exponent” is often misread as
a statement about observational error. There are two different things. Observational error
means the values themselves are imprecise, say vs known within ±ε; this is a question
of data quality, and more precise observations repair it. Structural insufficiency means
the values are exact, with vs = ∆(s) holding exactly, but the observation points are
finitely many; this is a question of information structure, and more precision does not
help, because Theorem 5.4 shows that the exponent remains arbitrary however exact the
vs are.
Everything in this section concerns the second kind. A reader who objects that ten
decimal places should count for something is answering a question about the first kind.
5.10
Window length and identifiability
Fix a window of length W and Theorem 5.1 produces infinitely many functions with
the same observation and different exponents. Suppose instead that the window length
20


W grows with N, and that some regularity is granted inside the window, for instance a
bound on the total variation. What can then be determined is an open question, listed
as F2 in Appendix F. What this paper does determine is the negative half: if only the
pointwise values inside the window are given and nothing outside it, the exponent is
undetermined, and this follows from Theorem 5.1 for every finite W.
5.11
Three comparisons that recur
Three mistaken statements recur in numerical work, and each has its exact counterpart
here. “A slope of −α was fitted, so the decay exponent is −α”: finite observation does not
determine the exponent, by Theorem 5.4. “Adding monotonicity settles the exponent”:
monotonicity is not enough, by Section 5.7. “The data are accurate to ten decimal places,
so the exponent is credible”: precision and structure are different things, by Section 5.9.
The common feature of the three mistakes is that data quality is mistaken for information
structure.
mistaken statement
the corresponding statement here
the fitted slope is the exponent
finite observation determines no exponent (5.4)
monotonicity settles the exponent
monotonicity is insufficient (5.7)
more digits make the exponent credible
precision is not structure (5.9)
Table 5.3: Three mistakes and the sections that refute them.
How to read Table 5.3. all three mistakes treat data quality as information structure; the
third column of each refutation names the theorem or section that separates the two, and
no numerical claim is needed to make the separation.
5.12
From observation to exponent: one route that works
If the exponent really is to be extracted from data, the only route this paper offers is
Theorem 5.5: produce a two-sided envelope by slowly varying functions of one exponent.
The operation has three steps. First, take scales nk increasing geometrically, for instance
nk = 2k, and estimate a local value near each scale, forming a sequence. Second, test for
two-sided bounds: look for slowly varying L and U with L(n) ≤∆(n)/np ≤U(n). Third,
verify slow variation: for a few fixed λ, for instance 2 and 3/2, check that L(λn)/L(n) →1.
When the three steps are done the exponent p is trapped.
All three steps are tests on the data and none of them assumes an analytic form for
∆. This is the precise sense in which the paper is not hostile to numerical work: what is
excluded is the inference from finitely many points to an exponent, not the use of data
to test a cross-scale structure.
5.13
Why the exponent, and not a local regularity
The exponent Exp(∆) is a statement about a limit and therefore about no particular
scale. It is worth separating it from a local quantity that is often used in its place, the
slope of a straight line fitted to log ∆against log n over one window. The fitted slope is
a function of the window, not of the function; changing the window changes it, and by
Section 5.7 it can be changed without touching the values that motivated the fit.
Two consequences follow. First, a fitted slope may be a perfectly good summary of
the window and a false statement about the exponent; the two are different objects and
neither implies the other. Second, a bound on the total variation inside the window,
which is the strongest local regularity one can impose without assuming a parametric
21


family, still leaves the exponent free in the sense that it does not force a limit; whether
it narrows the exponent to an interval is the open question F2.
There is an analogy that is exact rather than illustrative. In the theory of slowly
varying functions the statement “L is slowly varying” is a statement about ratios at
distant scales, and it cannot be checked at one scale: the check is that L(λn)/L(n) →1
for some fixed λ̸ = 1, which is a two-scale test. The three steps of Section 5.12 are the
same test applied to an unknown envelope instead of a known function.
5.14
What an objection to the zero-information theorem would
have to be
Theorem 5.4 says that for every finite observation and every q there is a function
agreeing with the observation and having exponent q. An objection would have to exhibit
a finite observation and a q for which no such function exists. The proof of Theorem 5.3
constructs the function for arbitrary data, so the objection cannot be met by exhibiting
a single counterexample: it would have to point to a step of the construction that fails.
Two steps are candidates, and both survive scrutiny. The first is positivity, which the
construction repairs by the reset of finitely many values to 1, a repair that changes neither
the values on S nor the limit. The second is the existence of the interpolating polynomial,
which is Lagrange’s theorem and needs only that the points of S be distinct.
The only remaining line of objection is that the resulting function is unnatural. That
is true and irrelevant: the theorem is a statement about what the data imply, and a
class of functions that excludes the constructed one is a restriction on the class, which is
exactly what Section 5.6 lists as the price of determining the exponent.
one set of points, two exponents
log n
log ∆
the observed points
fit of slope q
fit of slope q′
a two-sided envelope squeezes
log n
log ∆
u = npU(n)
ℓ= npL(n)
middle line: slope forced to p
left: two straight-line fits to the same five points, with slopes q and q′,
so no finite set of points selects one; right: two slowly varying bounds
with one exponent leave no room, and the slope between them is forced.
Figure 5.1: Finite observation against cross-scale observation. Left: the same five points, fitted
by two straight lines of different slope, q and q′; the data alone do not choose between them.
Right: a two-sided envelope of slowly varying functions of one exponent forces the slope.
22


6
A unified reading: information, not appearance
6.1
The three conclusions have one source
Placed side by side, the three conclusions are facets of one sentence. Theorem 3.1
says that a transformation which carries no new information does not change the cost;
its justification is the comparison of definitions. Theorem 4.4 says that supplying new
information, in the form of a promise, strictly lowers the cost; its justification is the
comparison of tight values. Theorem 5.4 says that an observation without cross-scale
information cannot determine an asymptotic quantity; its justification is the interpolation
construction. In all three cases the cost, and the set of quantities that can be decided,
are fixed by the information available.
6.2
Three formalisations of “information”
The word appears in three forms here, each with its own section. The first is the
interface, treated in Sections 3 and 4: which queries the algorithm may issue and which
answers it receives. The second is the promise, treated in Section 4: a prior constraint
on the shape of the instance. The third is cross-scale structure, treated in Section 5: an
envelope for n →∞, two-sided and of one exponent.
The three forms are not interchangeable. A promise cannot be used as an interface,
since it does not say what may be asked; and an interface cannot replace a cross-scale
structure, since finitely many answers say nothing about a limit. The reason the three ap-
pear in one paper is that arguments in the literature routinely substitute one for another,
and each substitution has an exact refutation here.
6.3
Two operable rules
Rule one, about “a change of representation makes things faster”. First ask whether
the relabelling is a bijection. If it is, Theorem 3.1 fixes the cost, whatever geometry the
labels carry. A claim of acceleration must then exhibit either (i) a point at which the
relabelling fails to be bijective, together with the value of k, or (ii) the new interface or
promise that the new model supplies.
Rule two, about “the numerics confirm the decay rate”. First ask whether what is on
offer is single-point data or a two-sided envelope. If single points only, Theorem 5.4 leaves
the exponent undetermined. If an envelope is claimed, it must be stated that there are
two sides, that both have the same exponent, and that both are slowly varying, the test
being that the ratio tends to 1 after multiplying the argument by λ. If these questions
cannot be answered, the claim does not hold.
Both rules have the same form: they ask for the answer to a specific question, not for
assent to a conclusion.
6.4
Evidence levels of the three theorems
The three main negative statements sit at different levels, and it is worth recording
which. Theorems 3.1, 3.2 and Lemma 3.8 are structural: they are proved by the definitions
of simulation and isomorphism. Propositions 3.6 and 3.9 are constructive: the objects,
a k-to-one map and a labelling map, are written down. Theorem 4.1 is a standard fact,
quoted from [2] and [4]. Theorems 4.2, 4.3, 4.4 and 4.5 are structural, proved by an
adversary and by counting. Theorems 5.1, 5.2, 5.3 and 5.4 are constructive, with explicit
23


interpolations. Theorem 5.5 is structural, an application of Karamata’s theorem. Two of
the six groups are constructive and the rest are structural or standard; there is no group
whose evidence is a new numerical bound.
6.5
What each conclusion refutes
The three conclusions are tools of refusal rather than of construction, and each re-
fuses a specific form of argument. Theorem 3.1 refuses arguments of the type “a fractal
representation lowers the complexity”. Theorem 4.4 refuses arguments that quote a lower
bound across models. Theorem 5.4 refuses arguments of the type “the numerical fit fixes
the exponent”. In each case the conclusion names the exact premise that the refused
argument would have to establish.
6.6
The common shape of the three proofs
All three proofs construct an object: a simulator for Theorem 3.1, an adversary or
a leaf count for Theorems 4.2 and 4.3, a function ∆built from zeros and a higher-order
term for Theorems 5.1 and 5.3. None of them relies on a non-constructive object in a
proof by contradiction. This matters for verification: a reader who wants to check a proof
here can build the object and look at it.
6.7
Boundary conditions at a glance
Every theorem has its boundary written on its face. Theorem 3.1 requires a bijec-
tion and an unchanged interface, and fails for a non-bijection, which is Proposition 3.6.
Theorem 4.2 requires the absence of a promise, and fails once a promise is added, which
is Theorem 4.3. Theorem 4.3 requires prefix or suffix queries, and fails if only equality
queries are allowed. Theorem 5.4 requires S finite, and fails for an infinite set with an
envelope, which is Theorem 5.5. Removing a hypothesis always names the counterexam-
ple.
6.8
Three follow-up questions
First question: if a “fractal relabelling” is neither bijective nor supplies new infor-
mation, what is its complexity? Answer: there is no such object here. A non-bijection
already falls under Proposition 3.6, where the problem is compressed; and a map that is
not bijective and does not compress sends two elements to one image and leaves some
image without a preimage, at which point the problem is not even well posed.
Second question: Theorem 4.4 says the three bounds imply none of the others, so may
one take their minimum and obtain a unified bound? Answer: no. The three bounds
belong to three interfaces, and taking a minimum is an operation across models, which
is undefined. What can be said is that the richest interface, M+ or O∗, has the lowest
cost, namely Θ(log N).
Third question: does Theorem 5.4 mean that numerical experiment is pointless? An-
swer: no. It means that a fit on finitely many points cannot determine an exponent.
Numerical work remains useful for testing whether an envelope exists, by the three steps
of Section 5.12, and for testing a specific parametric family, as in Section 5.6. What is
excluded is the direct inference from finitely many points to an exponent.
24


7
Discussion and limitations
7.1
Three limitations
Limitation one, on the scope of Theorem 3.1. The theorem holds for interfaces of
single-point identification type. Under interface M the adjacency lists are themselves
extra information, and the simulation of a relabelling no longer holds automatically; this
is not a defect of the theorem but the boundary of its hypotheses.
Limitation two, on the reading of the tight values. The tight values of Theorems 4.1–
4.3 are all worst-case query counts, with TO quantum and TM, TM+ classical deterministic.
Average-case questions are outside the paper, and an average-case bound depends on the
distribution of instances, so it cannot be inferred from a worst-case bound.
Limitation three, on the integer set in Theorem 5.4. The interpolations of Theorems
5.1–5.3 are carried out for S ⊂N; if the observation points are non-integral reals, one
moves the zeros of P to those reals, the domain of ∆remaining N and s being read as a
real value in the formula. The construction is unaffected. This is a technical detail and
does not touch the conclusions.
7.2
Several checkable assertions
Four assertions admit a hand check. V1: under O, 2⌈
√
N⌉queries suffice for search
on N elements, checked by substituting into the amplitude-amplification bound. V2: the
path graph under M needs N −1 queries, checked by substituting into the adversary
argument. V3: the M+ lower bound is ⌈log2(N(N + 1)/2)⌉, which at N = 4 equals 4.
V4: finitely many points admit an arbitrary exponent, checked by taking S = {100} and
q = 1/2 in Theorem 5.3. Each assertion is decidable by hand, and V3 and V4 come with
concrete numbers or parameters.
7.3
On the phrase “three negative theorems”
The three main results are stated negatively: invariance, non-implication, indeter-
minacy. The value of a negative theorem is its permanence: once true it stays true and
needs no updating. The price is that a reader may feel it says only that something cannot
be done. Each negative result is therefore paired here with a positive face: Theorem 3.1
with the test of Section 3.5, which names the single exit; Theorem 4.4 with the transplant
of Sections 4.5–4.6, which names the source of the acceleration; Theorem 5.4 with the
squeezing criterion of Section 5.5, which names what does determine the exponent.
7.4
The three-valued classification
Each item is classified as P, provable by machine; S, requiring human judgement; or U,
registered without a verdict. The simulation of Theorem 3.1 is P, since it can be checked
step by step. The value N −1 of Theorem 4.2 is P, since small N can be exhausted,
with N = 3 giving 2. The counting bound of Theorem 4.3 is P, being integer arithmetic.
The interpolation of Theorem 5.1 is P, since A and ∆can be computed from S, p and
q. The applicability of Theorem 5.5 is S, since it requires a human judgement that L
and U are slowly varying. Only the philosophical paraphrase “finite observation cannot
determine an exponent” is U, and it is registered without a verdict; the mathematical
version, Theorem 5.4, is P.
25


7.5
Relation to the phrase “three negations”
The title speaks of three negative theorems, meaning Theorem 3.1, invariance under
relabelling; Theorem 4.4, non-implication; and Theorem 5.4, indeterminacy. The negative
form of Theorem 4.4 is “the three cannot be derived from one another”, and its positive
content is the three tight values themselves. This has to be said when the theorem is
quoted, since otherwise a reader may take Theorem 4.4 to say that all three bounds
are empty. The positive content of Theorem 3.1 is an exact equality of costs, that of
Theorem 5.4 is a construction in which every q is realised.
7.6
Comparison with information-theoretic lower bounds
The counting lower bound of Section 4.4 has the form 2d ≥the number of intervals.
A source-coding lower bound has the form: the number of codewords is at least 2nR.
The common form is that the number of leaves, or codewords, is at least the number of
objects. The counting bound is therefore an instance of an information-theoretic bound,
with intervals as messages and answer sequences as codewords, and this is the precise
sense in which the M+ bound is information-theoretic rather than geometric.
7.7
Two uses of the word “representation”
In the literature “representation” means two different things. In the first sense it is
a labelling system, and Theorem 3.1 covers it, with the complexity unchanged. In the
second sense it is a computational model or interface, and Section 4 covers it, with the
complexity changeable.
Most disputes about whether representation matters dissolve
once the two senses are kept apart, and the frequency of the confusion is the reason the
first section of this paper is a table about transformations rather than about theorems.
7.8
A summary decision procedure
Four questions, each answered yes or no, decide any argument of the two kinds dis-
cussed here. First: is the relabelling a bijection? If not, pass to Section 3.6 and ask
for k. Second: has the interface or the promise changed? If not, the complexity is un-
changed by Theorem 3.1. Third: does the observation span scales? If not, the exponent
is undetermined by Theorem 5.4. Fourth: is the envelope two-sided, of one exponent and
slowly varying? If not, return to Theorem 5.4. No step requires an estimate, and no step
requires reading a proof.
7.9
Levels of the three conclusions
Eight items are collected here with their levels. Theorem 3.1, invariance, is structural
and unconditional. Proposition 3.6, compression by a many-to-one map, is constructive
and unconditional. Theorem 4.1 in Θ(
√
N) is a standard fact and depends on [2] and [4].
Theorems 4.2 and 4.3, at Θ(N) and Θ(log N), are structural and unconditional, as is the
strict separation of Theorem 4.4. The interpolation theorems 5.1–5.4 are constructive and
unconditional, and Theorem 5.5 is structural, unconditional given Karamata’s theorem.
Only Theorem 4.1 depends on an external estimate; the rest are elementary proofs or
proofs from definitions.
26


7.10
What this paper does not do
Three things are left undone and are declared. Average-case tight values are outside
the worst-case reading. Tight values for interval-intersection queries that specify neither
prefix nor suffix are left as problem F3 in Appendix F. Identifiability under a total-
variation bound is open. None of the three is a hidden gap: each is marked where it
occurs.
8
Conclusion
Three classes of conclusion are given. On relabelling: under a bijective relabelling the
query complexity of interface O is exactly invariant, Theorems 3.1 and 3.2; when the map
is not bijective what changes is the problem itself, with size falling from N to N/k and
the lower bound from Ω(
√
N) to Ω(
p
N/k), Proposition 3.6. On query models: the three
interfaces have tight values Θ(
√
N), Θ(N) and Θ(log N), Theorems 4.1–4.3, the three
are strictly separated, Theorem 4.4, and an interval promise together with prefix queries
alone already attains Θ(log N), Theorem 4.5, so the acceleration comes from information
and not from geometry. On finite observation: consistent data on an arbitrary finite
set can be matched with an arbitrary asymptotic exponent, Theorems 5.1, 5.3 and 5.4,
while deciding the exponent needs a two-sided envelope of slowly varying functions of one
exponent, Theorem 5.5; monotonicity cannot replace the envelope, Section 5.7.
Apart from Theorem 4.1, which quotes standard results, every proof here is elemen-
tary.
The recalculations, the ledger of readings and the hashes are collected in Ap-
pendix G: every row of Table G.1 corresponds to a numbered statement above, and
Table G.2 gives the first twelve hexadecimal digits of the SHA256 of the two files submit-
ted with the paper. Assertions not in the table are outside the scope of the recalculation
and are not supported by it.
Ledger of results
The ledger follows the order of the text, and its labels take only two values, proved and
measured; there is no programmatic item among the numbered statements. The number
of rows equals the number of numbered theorems, propositions, lemmas and corollaries
in the text; a row without a statement, or a statement without a row, counts as a defect.
The column “where” gives the section in which the statement occurs, and the column
“reading” records whether the statement is unconditional or rests on a quotation.
27


no.
statement
label
where
3.1
bijective relabelling leaves the worst-case query complexity of O exactly
invariant
proved
Section 3.1
3.2
the decision trees of P and Pσ correspond up to isomorphism, depth
preserved
proved
Section 3.2
3.3
a lower bound Ω(f(N)) for P carries over to Pσ
proved
Section 3.3
3.4
unordered search under O has complexity Θ(
√
N)
proved
Section 3.4
3.5
a claimed acceleration needs a non-bijection or a richer interface
proved
Section 3.5
3.6
a k-to-one map gives size N/k and bound Ω(
p
N/k)
proved
Section 3.6
3.7
grouping by a geometric quantity is a many-to-one map with gain
√
k
proved
Section 3.6
3.8
two-way simulation transfers algorithms in both directions
proved
Section 3.7
3.9
search complexity is insensitive to the labelling function
proved
Section 3.9
4.1
O has quantum Θ(
√
N) and classical Θ(N)
standard
fact
Section 4.2
4.2
M without a promise has tight value N −1 on the path
proved
Section 4.3
4.3
M+ has upper bound 2⌈log2 N⌉and lower bound ⌈log2
N(N+1)
2
⌉
proved
Section 4.4
4.4
the three tight values are strictly separated and imply none of the others
proved
Section 4.5
4.5
the promise alone, without adjacency lists, attains Θ(log N)
proved
Section 4.6
5.1
interpolation pinned by the zeros of P realises any q > p
proved
Section 5.2
5.2
the same on an integer window
proved
Section 5.3
5.3
any prescribed q ∈(0, ∞) is realised with arbitrary observed values
proved
Section 5.3
5.4
finite observation constrains no exponent at all
proved
Section 5.4
5.5
a two-sided envelope of slowly varying functions of one exponent
determines it
proved
Section 5.5
Table 7.1: Ledger: nineteen items, eighteen proved at the structural or constructive level and
one a standard fact.
Count. Nineteen items, of which eighteen are proved here and one is quoted from the
literature.
Consistency check
1. The symbols X, x∗, σ, Pσ, TO, TM, TM+, Q≤, Q≥, S, v, Exp carry one meaning
throughout; the symbol list is Appendix B.
2. Every statement that uses a promise names it at the head; no statement uses a
promise silently.
3. The worst-case reading is used for every number; no average-case number appears.
4. The quantum and classical registers are distinguished wherever the two are com-
pared, and no same-model comparison is drawn across them.
5. The counting bound of Theorem 4.3 is exact for every N, not only asymptotically.
6. The interpolation of Theorem 5.3 covers q < p as well as q > p, so no exponent is
excluded.
7. The comparison with Selberg-type variance arguments, where it appears in Sec-
tion 7, is labelled a reading and not a theorem.
28


Remark: The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
Record of falsification
Three claims were corrected during drafting, and the corrections are registered in
Appendix H. R-02 moved two subsections back into their chapters, where they had drifted
behind Appendix F. R-05 replaced a reference to Section 4.10 by a reference to Section 7.1,
since the average case is discussed in neither. R-13 replaced the value 5 at N = 4 by 4,
the correct value being ⌈log2 10⌉= 4. Each correction is arithmetic or structural, and
none of them changes a theorem statement.
References
Entries [1] to [13] are the sources cited in the text. Entries [14] to [25] are the companion
papers of this series, each listed with its DOI so that it can be resolved directly.
[1] Bennett, C. H., E. Bernstein, G. Brassard, and U. Vazirani.
1997.
“Strengths
and Weaknesses of Quantum Computing.” SIAM Journal on Computing 26 (5):
1510–1523.
[2] Grover, L. K. 1997. “Quantum Mechanics Helps in Searching for a Needle in a
Haystack.” Physical Review Letters 79 (2): 325–328.
[3] Ambainis, A. 2000. “Quantum Lower Bounds by Quantum Arguments.” In Pro-
ceedings of the 32nd Annual ACM Symposium on Theory of Computing, 636–643.
New York: ACM.
[4] Beals, R., H. Buhrman, R. Cleve, M. Mosca, and R. de Wolf. 2001. “Quantum
Lower Bounds by Polynomials.” Journal of the ACM 48 (4): 778–797.
[5] Nielsen, M. A., and I. L. Chuang. 2000. Quantum Computation and Quantum
Information. Cambridge: Cambridge University Press.
[6] Arora, S., and B. Barak. 2009. Computational Complexity: A Modern Approach.
Cambridge: Cambridge University Press.
[7] Vapnik, V. N., and A. Ya. Chervonenkis. 1971. “On the Uniform Convergence of
Relative Frequencies of Events to Their Probabilities.” Theory of Probability and
Its Applications 16 (2): 264–280.
[8] Goldreich, O. 2008. Computational Complexity: A Conceptual Perspective. Cam-
bridge: Cambridge University Press.
29


[9] Motwani, R., and P. Raghavan. 1995. Randomized Algorithms. Cambridge: Cam-
bridge University Press.
[10] Karamata, J. 1930. “Sur un mode de croissance régulière des fonctions.” Mathe-
matica (Cluj) 4: 38–53.
[11] Shor, P. W. 1997. “Polynomial-Time Algorithms for Prime Factorization and Dis-
crete Logarithms on a Quantum Computer.” SIAM Journal on Computing 26 (5):
1484–1509.
[12] Brassard, G., P. Høyer, M. Mosca, and A. Tapp.
2002.
“Quantum Amplitude
Amplification and Estimation.” Contemporary Mathematics 305: 53–74.
[13] Boyer, M., G. Brassard, P. Høyer, and A. Tapp. 1998. “Tight Bounds on Quantum
Searching.” Fortschritte der Physik 46 (4–5): 493–505.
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
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. Complexity Reduction G: A Quan-
tum Ordinal Holographic Framework—Categorical Encoding of Discrete NP Prob-
lems and Conditional Speed-up.
Zenodo.
https://doi.org/10.5281/zenodo.
24851016.
30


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
Supplements to the proofs
A.1
The randomised version of Theorem 3.1
The proof of Theorem 3.1 is unchanged in the randomised and quantum settings:
what is transported is the query index, from i to σ(i). In the deterministic case this
is the theorem itself. In the randomised case the same simulation preserves the success
probability, since the distribution over the random bits is untouched. In the quantum
case the calls to the oracle at σ(i) correspond one-to-one to the calls at i, and the phase
1σ(i)=σ(x∗) equals 1i=x∗, so the amplitudes are carried over exactly. In none of the three
cases does anything beyond “σ is a bijection” enter.
A.2
The many-to-one map of Proposition 3.6
The map φ has |X| = N and |Y| = N/k, every image having exactly k preimages. The
induced problem on Y is unordered search of size N/k, so the lower bound is Ω(
p
N/k)
and the acceleration factor is
√
k. A reader who wishes to see the factor is invited to
check that k = 4 gives 2, that k = 16 gives 4 and that k = 64 gives 8.
A.3
The case of four elements in the lower bound of Theorem
4.3
At N = 4 the number of intervals is N(N + 1)/2 = 10, and ⌈log2 10⌉= 4. The upper
bound is 2⌈log2 4⌉= 4. The two coincide: two bisections of two queries each, four in
31


total, and the information-theoretic bound is attained exactly. This is the smallest size
at which the two bounds meet, and it is the value asserted in V3 of Section 7.2.
A.4
The positivity check of Theorem 5.1
Three ranges are distinguished. For n > max S one has P(n) > 0 and A > 0, so
∆(n) ≥np. For n ≤max S with n /∈S the second term may have either sign, and
positivity is bought by taking A small, as in the definition of A in the proof. For n ∈S
one has P(n) = 0 and hence ∆(n) = np. Each range has its own guarantee, so no single
restriction on A has to serve all of them.
A.5
Logarithmic properties of slowly varying functions
A positive function L is slowly varying when L(λn)/L(n) →1 for every λ > 0. Two
properties are used. The first is the control of the logarithm: log L(n)/ log n →0. The
second is closure under products and powers, which allows 1/ log n and log n to be used
as the two sides of one envelope. The function log n is slowly varying, whereas nε is not,
since after multiplying the argument by λ the ratio tends to λε̸ = 1.
A.6
The numerical check of Theorem 5.5
With ℓ(n) = n2/ log n and u(n) = n2 log n both exponents equal 2 and the criterion
gives Exp(∆) = 2. With ℓ(n) = n2 and u(n) = n3 the two exponents differ and the
criterion determines nothing: the exponent of ∆is only trapped between 2 and 3. The
pair of examples is the reason the criterion is stated with the phrase “of one exponent”
rather than with the phrase “two-sided”.
A.7
A worked run of the decision procedure
Suppose an argument claims that embedding a 16-element search space in a 4-
dimensional hypercube and walking along its edges lowers the complexity from
√
16 = 4
to 2. Running the four questions: is the relabelling a bijection? Yes, the embedding is
injective, so pass to the second question. Has the interface changed? No, single-point
identification is all that is offered, so by Theorem 3.1 the complexity is unchanged, and
the claim fails at the second step. The remaining two questions do not apply, since no
observation is involved.
Suppose a second argument claims that encoding 1000 elements by three decimal digits
and asking digit by digit determines the target in three queries. Asking whether the target
is in a given set of digits is an intersection query of prefix type, which lies outside interface
O; with such queries allowed, the argument has changed the interface, and the step count
3 is of the order ⌈log2 1000⌉, consistent with Section 4.4. The argument is therefore not
a relabelling that accelerates, but a change of query type. The same procedure sorts two
superficially similar arguments into entirely different classes.
32


B
Table of symbols
symbol
meaning
X
the search space with N elements
x∗
the target
σ
a bijective relabelling
Pσ
the problem after relabelling
D(A)
the depth of the decision tree of A
O, M, M+, O∗the four interfaces
Q≤, Q≥
prefix and suffix intersection queries
S, v
the observation set and the observed values
P(n)
the polynomial whose zero set is S
Exp(∆)
the asymptotic exponent
L, U
slowly varying functions
Eleven symbols are listed, of which P(n) is defined once, in Theorem 5.1, and used
nowhere else in the paper except in its own proof and in Appendix C.2.
C
Worked examples
C.1
The interval count for four elements
The intervals of length 1 number 4, those of length 2 number 3, those of length 3
number 2, and the single interval of length 4 gives 1. The total is 4 + 3 + 2 + 1 = 10,
which equals N(N + 1)/2 with N = 4, and ⌈log2 10⌉= 4 is the lower bound used in
Appendix A.3.
C.2
An explicit numerical case of Theorem 5.1
Take S = {2}, p = 1 and q = 3. Then k = 1, P(n) = n −2, and with A = 1/4 one
has
∆(n) = n + 1
4 (n −2) n2.
At n = 2 this gives ∆(2) = 2 = 21, so the observation is reproduced. At n = 10 it gives
10 + 0.25 · 8 · 100 = 210, and 210/1000 = 0.21. At n = 100 it gives 100 + 0.25 · 98 · 104 =
245100, and 245100/106 = 0.2451. The ratios tend to A = 1/4, so the exponent is 3
while the observed value at 2 is 21: the two facts are consistent and neither determines
the other.
D
A table of paraphrases
Six paraphrases recur in the literature, and each has an exact counterpart here. “A
fractal representation lowers the complexity”: a bijective relabelling, cost unchanged,
Theorem 3.1. “The search space is compressed”: a k-to-one map, size N/k, Proposi-
tion 3.6. “Added structure makes it faster”: a promise with prefix queries, Theorems
4.3 and 4.5. “The numerics fit an exponent”: finite observation determines none, Theo-
rem 5.4. “Monotonicity settles it”: monotonicity is not enough, Section 5.7. “A two-sided
envelope settles it”: the squeezing criterion, Theorem 5.5. The six cover the three main
conclusions and their two corollaries.
33


E
List of recalculation items
Five items are recomputable by hand or by substitution. E1: the simulation of The-
orem 3.1. E2: the count 10 at N = 4 together with ⌈log2 10⌉= 4. E3: the construction
of Theorem 5.1, with ∆(2) = 2 and ∆(n)/n3 →1/4. E4: the numbers of Appendix C.2.
E5: the logarithmic property of the slowly varying function log n. Each item either is
arithmetic or is a substitution of small numbers into a formula.
F
Open problems
F1: what are the average-case tight values of the three interfaces?
F2: what is
the optimal identification scheme from finite observation inside a bounded-parameter
analytic family? F3: if the query type is interval intersection without a specified side, is
the tight value of M+ still Θ(log N)? F3 is the natural complement of the query type
that Section 4.4 simplified away, and F2 is the open half of Section 5.6.
G
Recalculation files, readings and hashes
Three recalculable materials accompany this paper: the script recheck-QNA2.py, the
ledger of readings readings-QNA2.csv, and the correspondence between readings and
theorems in Table G.1. All three use the standard library only, and the last line of the
script prints ALL PASS when the run succeeds. Every row of the readings ledger names
the theorem it corresponds to; a reading without a theorem is not entered.
reading
value
theorem
interpolation (5.3)
S = {2, 3, 5}, q = 2.5: residual on S is 0.0;
log ∆/ log n equals 2.4997 at 106, 2.5000 at 109 and
1012
5.3
interpolation (5.1)
p = 1, q = 3: A = 0.0625, residual on S is 0.0,
min ∆= 0.500; log ∆/ log n equals 2.9599 at 1030
and 2.9799 at 1060
5.1
squeezing
n2/ log n ≤n2(log n)0.3 ≤n2 log n: 0 violations;
log ∆/ log n = 2.0570 at 106
5.5
Grover iteration
N = 102: k = 5, k/
√
N = 0.5000; N = 104: k = 48,
0.4800; N = 106: k = 478, 0.4780
3.4
M+ bisection
0 violations in 8 groups; worst case 2, 4, 6, 8, 16 at
N = 2, 4, 8, 16, 256, equal to 2⌈log2 N⌉
4.3
relabelling and
compression
N = 2..6, 20 permutations each: 0 discrepancies in
the worst-case count; many-to-one with k = 4, 16, 64:
ratio 1.000000
3.1, 3.6
Table G.1: Readings and the theorems they support.
file
content
first twelve of SHA256
recheck-QNA2.py
the recalculation script
ECCBBD5C0D2D
readings-QNA2.csv
the ledger of readings
B7AA3104FA26
Table G.2: The two files submitted with the paper and their hashes.
The hashes are the first twelve hexadecimal digits of SHA256; changing a single char-
acter changes them, so they serve to check that the delivered file and the recalculated file
are the same version. The values in Table G.1 are produced by an actual run of the script
34


and are not typed in by hand; an assertion the script does not cover does not appear in
the table.
H
Register of revisions
This appendix registers the actual changes made to the text in this round of auditing.
Each row corresponds to one change: the column “where” gives the section and the object,
the column “disposition” gives the form after the change, and the column “ground” gives
the arithmetic relation, the counterexample or the stylistic constraint that decides the
change. Items that were only checked and found correct are not entered.
no.
where
problem
disposition
R-01
Sections 7.4, 7.5
placed behind Appendix F,
so that Chapter 7 lacked
7.4 and 7.5
moved back between 7.3 and 7.6
R-02
Section 6.6
placed behind Appendix F,
so that 6.5 was followed by
6.7
moved back after 6.5
R-03
Section A.14
the number did not
continue A.1–A.6 and the
text sat behind Appendix
F
moved to the end of Appendix A and renamed A.7
R-04
Section headings
4.8–4.12
4.6 was followed directly by
4.8
renumbered 4.7–4.11
R-05
the summary line of
Section 1.3
cited Section 4.10, which
does not treat the average
case
cited Section 7.1, limitation two
R-06
Appendix A,
numerical check
a check mark at the end of
the line ∆(2) = 2 = 21
replaced by the words “checked”
R-07
reading lines of
Lemma 3.8,
Proposition 3.9,
Theorem 4.4
the template did not match
the shape of the statement
Lemma 3.8 given the two-way template, the other
two the hypothesis template
R-08
the recomputation
table
duplicated the content of
Table G.2
deleted, with the text now pointing to Table G.2
R-09
Table 2, consistency
check
narrowed one row and
added another
references made reachable, terminology unified, six
rows became seven
R-10
two rows of the source
table in Section 1.4
items 2 and 7 lacked their
numbers
“[2]:” and “[7]:” inserted
R-11
Theorem 4.4 and its
ledger row
two clauses ran together
for want of a comma
comma inserted in both places
R-12
first row of the level
table in Section 6.4
the row named 3.7, which
is a corollary
changed to 3.1, 3.2, 3.8
R-13
row V3 of Section 7.2
gave 5 at N = 4
changed to 4, since ⌈log2 10⌉= 4
R-14
abstract, Sections 1.2,
4.1, 4.7, 4.11,
Theorem 4.4, Section
7.1
the quantum value
√
N
was set beside the classical
TM and TM+ without
stating the register
register stated in the abstract and in every column
head; Section 4.7 rewritten as an order-of-magnitude
comparison
Table H.1: Fourteen actual changes, each with the ground that decides it.
35
