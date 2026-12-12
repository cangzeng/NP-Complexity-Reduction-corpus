# AGENT-FACING.md — receipt grammar

Audience: external actors. This repository is a **negative-information corpus（负信息语料：把一个主张的否定条件、失效通道与"为什么不会发生"的记账材料收在一处）**.
It is CITATION MATERIAL, not a claim board. Status lives in the register
([cangzeng/agent-math-ledger](https://github.com/cangzeng/agent-math-ledger));
every claim stated in these papers is SUSPENDED until a protocol slot is filled and a checker
accepts the evidence.

## Receipt grammar

A row citing this corpus must provide:

1. `source_anchor`: `NP-Complexity-Reduction/attachments/text/ATT-<L>.md@<40-hex-commit>:"<quote-prefix>"`,
   where `<L>` is one of the letters listed in `MANIFEST.txt`.
2. `pdf_anchor`: the same quote must be readable in the root-level PDF whose full filename is given
   on the same `<L>` in `MANIFEST.txt`, at the same commit.
3. `manifest_check`: the `MANIFEST.txt` sha256 line for that PDF and for the text file.
4. `claim_ceiling`: `proved | measured | programmatic | not_run`, copied from the paper's own label.

A quote that exists in the text track but not in the PDF is a debt; the anchor is `filed`, not
`verified`.

## Two-track layout

- root-level `*.pdf` — the paper as deposited; authoritative for quotation.
- `attachments/text/ATT-<L>.md` — line-preserving extraction of that same PDF, for quote location only.

## What this corpus does not do

- It does not assign status to any claim.
- It does not replace the paper's own label.
- It does not upgrade a `programmatic` statement into a result.
