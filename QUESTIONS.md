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

## Measurement note (not a row)

The README's Introduction is the only summary used to seed these candidates. No full-text reading was
performed for this file; that is why every quote-prefix is `[TBD]`. A candidate promoted to a row
must first have its quote located in both tracks and its `claim_ceiling` copied from the paper's own
label.
