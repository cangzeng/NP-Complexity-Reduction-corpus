# QUESTIONS.md — NP-Complexity-Reduction, candidate questions

This file lists candidates only. Status is in the register, not here.

**This repository is read as a negative-information corpus**: the useful content is not "NP is easy"
but *where* each reduction attempt is stopped, by what capacity boundary, and which statement is the
one that would have to hold for the arc to survive. A question below is a candidate for
`agent-math-ledger` only if a fixed command can re-check it on exact rationals or a finite
enumeration; otherwise it is protocol debt and is labelled as such.

Quote-prefixes are `[TBD]`: the text tracks exist and are hashed, but the exact sentence has not yet
been located. `[TBD]` means `filed`, not `verified` — do not quote this file as a paper quote.

## NQ-01 (math, candidate) — the capacity boundary in B is a theorem or a parameter choice?

Source: `attachments/text/ATT-B.md`, quote-prefix `[TBD]`.
Paper B states a curvature-driven solving framework with "capacity boundaries" and an *auditable
verification protocol*. That is the one paper in the collection that already names its own audit
shape.

Question: is the capacity boundary derived (a bound that follows from the framework) or stipulated
(a parameter the framework accepts)? If stipulated, the negative-information content is "the arc
stops at a chosen capacity", which is weaker than an obstruction.

Receipt: the boundary statement located verbatim, plus either its derivation chain or an explicit
`stipulated_by` field. A finite re-check is possible only if the boundary reduces to a counting
inequality on a finite object.

## NQ-02 (math, candidate) — F's transcendental obstruction theorems as a negative block

Source: `attachments/text/ATT-F.md`, quote-prefix `[TBD]`.
Paper F is the only one whose headline is an *obstruction* ("transcendental obstruction theorems").

Question: does F's obstruction bind the other nine papers, or only F's own algebraic-quantum solver?
A negative-information corpus is worth most when one paper's obstruction kills a shared premise; it
is worth least when each paper's obstruction is local and the arc survives by switching frameworks.

Receipt: a dependency table (F's hypotheses vs each other paper's stated bridging hypothesis), one
row per paper, each marked *shared* / *local* / *not comparable*.

## NQ-03 (math, candidate) — J's exact boundary as the calibration point

Source: `attachments/text/ATT-J.md`, quote-prefix `[TBD]`.
Paper J claims "exact boundaries of equivalence and complexity separation" — the only exact-boundary
claim in the arc.

Question: can J's boundary be re-checked as a finite enumeration (label space × equivalence classes),
and does the same enumeration, run on A–I, show where each of them crosses it?

Receipt: one checker run on J's finite object reproducing the stated boundary, then the same object
family instantiated for at least two other papers with the crossing point reported. This is the only
candidate here that plausibly reaches ADMISSIBLE in one step.

## NQ-04 (protocol debt) — is there one bridging hypothesis shared by all ten?

Source: whole collection, no single anchor.
Every paper "names the bridging hypothesis it needs" (README, Introduction). If those hypotheses are
ten different ones, the arc has ten independent failure points; if they are one hypothesis in ten
costumes, the arc has one.

Question: are they one or ten? This cannot be answered by reading one paper, and it cannot be checked
by a command — it is an editorial/archival task, hence protocol debt, not a math row.

Receipt: a table of the ten bridging hypotheses with their verbatim statements, and a verdict
*identical* / *equivalent* / *distinct* per pair. Until that table exists, any claim that "the arc
stands or falls together" is unsupported.

## NP3 candidate questions — A2, H2, K (registered 2026-12-17)

These eleven candidates were lifted from the `Open problems` paragraphs of the three newly added papers. Every quote-prefix below is verbatim in both the text track and the PDF after whitespace folding. All eleven were classified as mathematics and registered as `ROW-2026-0249` … `ROW-2026-0259`; no physics or falsification rows were opened (see `docs/_np3_feasibility.md`).

- **NP3-01 (math, ROW-2026-0249) — average-case tight values.** Source: `attachments/text/ATT-A2.md` (A2 Appendix F, F1), quote-prefix `F1: what are the average-case tight values of the three interfaces?`
  Question: what are the average-case tight values of the three interfaces O, M, M+? The paper determines only the worst-case tight values Θ(√N), Θ(N), Θ(log N).

- **NP3-02 (math, ROW-2026-0250) — identification inside a bounded-parameter analytic family.** Source: `attachments/text/ATT-A2.md` (A2 Appendix F, F2), quote-prefix `the optimal identification scheme from finite observation inside a bounded-parameter`
  Question: what is the optimal identification scheme from finite observation inside a bounded-parameter analytic family?

- **NP3-03 (math, ROW-2026-0251) — interval-intersection query type.** Source: `attachments/text/ATT-A2.md` (A2 Appendix F, F3), quote-prefix `F3: if the query type is interval intersection without a specified side, is`
  Question: if the query type is interval intersection without a specified side, is the tight value of M+ still Θ(log N)?

- **NP3-04 (math, ROW-2026-0252) — tail count.** Source: `attachments/text/ATT-H2.md` (H2 Appendix E, first open problem), quote-prefix `number of tail terms requires a tail count.`
  Question: can the bound replace the total number N by the number of tail terms, which requires a tail count?

- **NP3-05 (math, ROW-2026-0253) — spectral spacing factor.** Source: `attachments/text/ATT-H2.md` (H2 Appendix E, second open problem), quote-prefix `requires an equidistant or nearly equidistant spectrum.`
  Question: when does the spectral spacing give the factor (1 − e^{−κδ})^{-1}, which requires an equidistant or nearly equidistant spectrum?

- **NP3-06 (math, ROW-2026-0254) — explicit κ for WZW models.** Source: `attachments/text/ATT-H2.md` (H2 Appendix E, third open problem), quote-prefix `explicit value of κ for a general Wess–Zumino–Witten model requires a model-by-model`
  Question: what is the explicit value of κ for a general Wess–Zumino–Witten model; the paper leaves it to model-by-model computation.

- **NP3-07 (math, ROW-2026-0255) — asymptotics of Δ*(n, ε).** Source: `attachments/text/ATT-H2.md` (H2 Appendix E, fourth open problem), quote-prefix `the asymptotics of ∆∗(n, ε) in the family case requires an explicit`
  Question: what are the asymptotics of Δ*(n, ε) in the family case, which requires an explicit formula for S_{00}^{(n)}?

- **NP3-08 (math, ROW-2026-0256) — attainable maximum at d ≥ 4.** Source: `attachments/text/ATT-K.md` (K Appendix E, first open problem), quote-prefix `The attainable maximum at d ≥4 and B = 1: enumeration has not been carried`
  Question: what is the attainable maximum number of separated vectors at d ≥ 4 and B = 1? Enumeration has not been carried out; d = 4 already has 80 non-zero vectors.

- **NP3-09 (math, ROW-2026-0257) — separation beyond the box count.** Source: `attachments/text/ATT-K.md` (K Appendix E, second open problem), quote-prefix `beyond the box count: the structural information is not used, and no refinement is given`
  Question: what sufficient condition for separation goes beyond the box count by using the structural information that the box count discards?

- **NP3-10 (math, ROW-2026-0258) — sharper class-number bounds.** Source: `attachments/text/ATT-K.md` (K Appendix E, third open problem), quote-prefix `Class-number bounds sharper than`
  Question: can the explicit class-number bound h_K ≤ Σ_{m≤x} d(m) be sharpened with deeper analytic or geometric tools?

- **NP3-11 (math, ROW-2026-0259) — common abstraction of the three channels.** Source: `attachments/text/ATT-K.md` (K Appendix E, fourth open problem), quote-prefix `A common abstraction of the three channels, for instance a categorical`
  Question: is there a common abstraction of the arithmetic, linear, and combinatorial channels (for example a categorical formulation)? The paper does not attempt it.

## Measurement note (not a row)

The README's Introduction is the only summary used to seed these candidates. No full-text reading was
performed for this file; that is why every quote-prefix is `[TBD]`. A candidate promoted to a row
must first have its quote located in both tracks and its `claim_ceiling` copied from the paper's own
label.
