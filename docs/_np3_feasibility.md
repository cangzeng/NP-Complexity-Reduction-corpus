# Feasibility and classification — A2, H2, K open problems (2026-12-17)

## Gate used

- **Math (`agent-math-ledger`)**: proposition about structure / number / combinatorics
  or algorithm decidability; conclusion re-checkable by a fixed command on exact
  rationals or finite enumeration; not dependent on unobserved external measurement.
- **Physics (`agent-physics-ledger`)**: quantitative boundary + direction decision +
  frozen input slice + tolerance band, all frozen before data and persistent; receipt
  recomputes on a frozen fixture.
- **Falsification (`falsification-ledger`)**: bet on future observation / refutation
  branch; thresholds, channel and window frozen before unblinding.

## Classification of the 11 candidates

| Row | Source cell | Question | Class | Why |
|---|---|---|---|---|
| `ROW-2026-0249` | A2 F1 | average-case tight values of the three interfaces | math | finite query models; exact theorem / adversary or enumeration task |
| `ROW-2026-0250` | A2 F2 | optimal identification scheme inside a bounded-parameter analytic family | math | formal identification problem; proof or exact family counterexample |
| `ROW-2026-0251` | A2 F3 | tight value of M+ for interval-intersection queries | math | exact query-complexity decision; finite input model |
| `ROW-2026-0252` | H2 open 1 | replacing N by the number of tail terms needs a tail count | math | exact count/asymptotic theorem on modular S-matrix data |
| `ROW-2026-0253` | H2 open 2 | spectral-spacing condition for the (1 − e^{−κδ})^{-1} factor | math | formal spectral condition; proof or explicit spectrum counterexample |
| `ROW-2026-0254` | H2 open 3 | explicit κ for a general WZW model | math | model-by-model representation-theoretic computation; no measurement slice |
| `ROW-2026-0255` | H2 open 4 | asymptotics of Δ*(n, ε) in the family case | math | explicit formula / asymptotic proof for S_{00}^{(n)} |
| `ROW-2026-0256` | K open 1 | attainable maximum at d ≥ 4, B = 1 | math | finite extremal enumeration / bound for separated subset sums |
| `ROW-2026-0257` | K open 2 | sufficient condition for separation beyond the box count | math | structural sufficient condition / counterexample |
| `ROW-2026-0258` | K open 3 | class-number bounds sharper than the divisor-sum bound | math | number-theoretic explicit bound; proof artifact |
| `ROW-2026-0259` | K open 4 | common abstraction of the three channels | math | formal structural question; categorical or equivalent abstraction |

Totals: **11 math rows**, **0 physics rows**, **0 falsification rows**.

## Why no physics rows

None of the eleven statements supplies all four physics gates together:

1. no quantitative boundary tied to a physical observable;
2. no empirical direction decision;
3. no frozen input slice from an external measurement;
4. no numerical tolerance band.

H2 is set in unitary rational conformal field theory, but its four open problems ask for
mathematical input (a tail count, a spectral-spacing condition, a model-by-model value
of κ, and an explicit formula for S_{00}^{(n)}). They are representation-theoretic /
asymptotic statements, not measurements of a physical system, so they are registered in
the math ledger rather than the physics ledger.

## Why no falsification rows

None of the eleven statements is a bet on future unobserved data, and none freezes a
threshold, observation channel and time window before unblinding. A future mathematical
counterexample or proof is a theorem-style closure, not a preregistered empirical
falsification branch; so no FAL row is opened.

## Material debt (honest boundary)

All eleven are registered as `SUSPENDED` with `material_debt: true` in their artifact
slots: no proof, no solver and no complete definition pack for the open problem itself
is on file yet. The rows therefore give the question, source anchor, acceptance
predicate, refutation shape, failure-branch payment and named missing artifacts; they
do not claim closure or runnable certificates. The corpus README and `MANIFEST.txt`
provide the two-track source of record.