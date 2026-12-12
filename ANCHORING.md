# ANCHORING — 引用格式与谱系 / citation format and provenance

登记行的 `source_anchor` 统一使用文本轨：

    NP-Complexity-Reduction-corpus/attachments/text/ATT-<L>.md@<full-commit-sha>:"<引用文本前 8-16 字前缀>"

- commit-sha 给出版本锚；引用前缀给出段内定位。
- 若引用跨段，用 `|` 连接多个前缀。

## 双轨核读 / two-track verification

1. 按 commit-sha 取回 `attachments/text/ATT-<L>.md`，定位引用前缀；
2. 回到同 commit 的 `attachments/ATT-<L>.pdf`，在该 PDF 中核读；
3. 用 `MANIFEST.txt` 对应行验证两份文件的 sha256。

前缀在文本轨存在但 PDF 中找不到 ⇒ 抽取错误，登记为债务，锚点判 `filed` 不可闭合。

## theory-of 映射 / provenance mapping

This table records lineage, not equivalence. A row is added only after its quoted sentence has been
located in both tracks; a row without a located quote stays out of this table on purpose.

| source | downstream shape |
|---|---|
| (pending) | (each row is added when its quote is located in both tracks) |
