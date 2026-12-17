# Corpus intake — A2, H2, K (2026-12-17)

## Source

Directory: `F:\投稿\101\物理\555\1110NP复杂度降低RGO-D-R-F- GIT ...` (the long directory name is part of the source path).

Taken: the three paper directories only, one top-level PDF each:

- `复杂度降低A2;  表示不变性与有限观测的信息不足-三条否定性命题`
- `复杂度降低H2;  酉有理共形场论中解空间维数的 S 矩阵表示与截断窗口`
- `复杂度降低K;  代数编码的容量-类数上界、线性可分计数与子集和盒计数`

Drafts, LaTeX sources, scripts and working files in those folders were not touched
and are not part of this repository.

## Counts (measured)

New in this intake:

- PDFs: **3** (`ATT-A2.pdf`, `ATT-H2.pdf`, `ATT-K.pdf`), byte-for-byte copies
  (2,164,548 bytes total).
- Text tracks: **3** (`attachments/text/ATT-A2.md`, `ATT-H2.md`, `ATT-K.md`), extracted with
  PyMuPDF page text in page order, CRLF → LF, otherwise kept as extracted.
- Pages: **103** in total (A2 35, H2 34, K 34).
- Extracted characters: **270,712** in total (A2 97,439; H2 86,259; K 87,014).
- `MANIFEST.txt`: 6 new lines (3 PDF sha256 + 3 text sha256), 26 lines total.

After intake the repository holds **13** papers (A–J, A2, H2, K):

- PDFs: 13 (9,321,557 bytes total).
- Text tracks: 13 (1,862,115 characters total).
- Pages: 611 in total.
- `MANIFEST.txt`: 26 lines.

| ATT | tag | pages | chars | pdf bytes |
|---|---|---:|---:|---:|
| ATT-A2 | A2 | 35 | 97439 | 710437 |
| ATT-H2 | H2 | 34 | 86259 | 707851 |
| ATT-K | K | 34 | 87014 | 746260 |
| **new total** | | **103** | **270712** | **2164548** |

## Method

1. Located the A2, H2, K working folders; matched each one’s single top-level PDF.
2. Copied each PDF into `attachments/ATT-A2.pdf`, `attachments/ATT-H2.pdf`,
   `attachments/ATT-K.pdf` with `shutil.copyfile` (no re-encoding).
3. Extracted text with `pymupdf` (page by page, `get_text()`), joined pages with a blank
   line, CRLF → LF; wrote `attachments/text/ATT-A2.md`, `ATT-H2.md`, `ATT-K.md` UTF-8.
4. Computed sha256 for each new PDF and text file; appended 6 lines to `MANIFEST.txt`.
5. Verified: every PDF re-read byte-identical to source; all MANIFEST lines re-hash;
   every quote-prefix used by the 11 register rows appears in both the text track and
   the PDF after whitespace folding.

## Known limitations

- Text track is the raw extraction, including page numbers and footnotes; it is not
  cleaned and line breaks follow the PDF layout.
- The arXiv/Zenodo DOI metadata comes from each source folder’s `DOI.txt`; the README DOI
  rows were copied from those files, not reconstructed.
- No PDF page image was OCR’d; the text track follows the PDF text layer.

## Classification of open problems (summary)

Read the `Open problems` paragraph of A2 (3 items, F1–F3), H2 (4 items), and K
(4 items). All **11** were classified as mathematics and registered in
`agent-math-ledger` as `ROW-2026-0249` … `ROW-2026-0259`. **0** physics rows and
**0** falsification rows were opened; reasons are in `docs/_np3_feasibility.md`.