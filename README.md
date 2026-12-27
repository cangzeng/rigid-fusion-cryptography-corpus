# rigid-fusion-cryptography-corpus — Rigid Fusion Cryptography 语料与锚点材料

**导航框 / Navigation frame**: this repository is CITATION MATERIAL, not a claim board.
本仓收录 Rigid Fusion Cryptography（刚性融合密码学）A–M 共 13 卷英文 PDF 原文及逐字文本抽取；
登记册中的行单向引用本仓，本仓不判定任何命题的真值或登记状态。

**单向依赖 / One-way dependency**: register rows cite INTO this corpus as
`rigid-fusion-cryptography-corpus/attachments/text/ATT-NN.md@<commit-sha>:"<quote-prefix>"`;
this corpus never points back to any register.
**完整性 / Integrity**: `MANIFEST.txt` lists sha256 for every file under `attachments/` (13 PDFs + 13 text tracks = 26 files).
**双轨 / Two tracks**: `attachments/ATT-NN.pdf` is the authoritative original;
`attachments/text/ATT-NN.md` is a verbatim line-wrapped extraction of the same PDF for quote location only.
A quote is valid only when it appears in BOTH tracks; a text-only quote is a debt (`filed`, not `verified`).

## 收录内容 / Contents

源目录：`F:\投稿\101\物理\555\0刚性融合密码学RGO-D-R-F-GIT-OK                    研究员没有`
（本机实测路径含多空格与“研究员没有”，构建时按父目录 `0刚性融合密码学*` 前缀定位）。
顶层 13 个英文 PDF 为正式卷 A–M；各中文子目录中的中文 PDF/DOCX 与 `OLD/` 旧版不进入引用轨。
共 13 卷（A–M），合计 611 页、36186 行文本；本仓的 PDF 为原样复制，未改动字节；
文本轨由 PyMuPDF 逐页 `get_text("text")` 拼接，保留 PDF 换行，不重新排版。

| ATT | Title (from PDF filename) | Pages | Original PDF filename | PDF SHA-256 (prefix) |
|---|---|---:|---|---|
| ATT-01 | Rigid Fusion Cryptography A - A Public-Key Model Based on Partial Observations of Fusion Tables and Rigidity Certificates | 39 | `Rigid Fusion Cryptography A - A Public-Key Model Based on Partial Observations of Fusion Tables and Rigidity Certificates.pdf` | `8e3780f682ec7dce…` |
| ATT-02 | Rigid Fusion Cryptography B - Modular Data Cryptography | 41 | `Rigid Fusion Cryptography B - Modular Data Cryptography.pdf` | `276ba465b9d7cb1b…` |
| ATT-03 | Rigid Fusion Cryptography C - Anyon Cryptography | 41 | `Rigid Fusion Cryptography C - Anyon Cryptography.pdf` | `9516cd952a74eaa4…` |
| ATT-04 | Rigid Fusion Cryptography D - Public Coordinate Fibres and Minimal Determining Sets of Symmetric Orthogonal Matrices over Finite Fields | 37 | `Rigid Fusion Cryptography D - Public Coordinate Fibres and Minimal Determining Sets of Symmetric Orthogonal Matrices over Finite Fields.pdf` | `07f49fb5846a10c4…` |
| ATT-05 | Rigid Fusion Cryptography E - Complete Classification of Low-Rank Commutative Self-Dual Fusion Tables and Candidate Compression | 40 | `Rigid Fusion Cryptography E - Complete Classification of Low-Rank Commutative Self-Dual Fusion Tables and Candidate Compression.pdf` | `c8486f3a3f951d34…` |
| ATT-06 | Rigid Fusion Cryptography F - Fibre Counts of Finite Observations and the Exact Structure of the Burau Image | 42 | `Rigid Fusion Cryptography F - Fibre Counts of Finite Observations and the Exact Structure of the Burau Image.pdf` | `d769330045361a49…` |
| ATT-07 | Rigid Fusion Cryptography G - Fibre Counts of Finite Observations, Public Coordinates and the Exact Structure of the Burau Image | 54 | `Rigid Fusion Cryptography G - Fibre Counts of Finite Observations, Public Coordinates and the Exact Structure of the Burau Image.pdf` | `ef07d2a634ce0bbd…` |
| ATT-08 | Rigid Fusion Cryptography H - Fibre Embeddings, Marked Fusion-Table Isomorphism and Lower Bounds for Three Attack Models | 43 | `Rigid Fusion Cryptography H - Fibre Embeddings, Marked Fusion-Table Isomorphism and Lower Bounds for Three Attack Models.pdf` | `bf5401ec1076318b…` |
| ATT-09 | Rigid Fusion Cryptography I - Mixed Observations, Parametric Burau Images and Rigid Table Boundaries | 50 | `Rigid Fusion Cryptography I - Mixed Observations, Parametric Burau Images and Rigid Table Boundaries.pdf` | `56733f39ecfc840b…` |
| ATT-10 | Rigid Fusion Cryptography J - Amplitude Decomposition, Three-Coordinate Thresholds and Rank-Six Boundaries | 48 | `Rigid Fusion Cryptography J - Amplitude Decomposition, Three-Coordinate Thresholds and Rank-Six Boundaries.pdf` | `97311341b4aff53e…` |
| ATT-11 | Rigid Fusion Cryptography K - Four-Coordinate Thresholds, Distance Boundaries and Complete Rank-Six Classification | 51 | `Rigid Fusion Cryptography K - Four-Coordinate Thresholds, Distance Boundaries and Complete Rank-Six Classification.pdf` | `324cd75be1698471…` |
| ATT-12 | Rigid Fusion Cryptography L - Unified Block-Spectrum Criteria, Five-Coordinate Phase Transitions and Rank-Six Fusion-Ring Invariants | 63 | `Rigid Fusion Cryptography L - Unified Block-Spectrum Criteria, Five-Coordinate Phase Transitions and Rank-Six Fusion-Ring Invariants.pdf` | `62882624952b0706…` |
| ATT-13 | Rigid Fusion Cryptography M - Defect Spectra, Orthogonal Fibres, Dickson Images and Orbit Queries | 62 | `Rigid Fusion Cryptography M - Defect Spectra, Orthogonal Fibres, Dickson Images and Orbit Queries.pdf` | `87c70a6746fec3a6…` |

## 开放问题 / Open questions

`QUESTIONS.md` 收录从 A–M 卷中定位的 28 条活跃开放问题候选 QRF-01..QRF-28；
全部按三册判据进入数学册（`row` 编号与登记状态见 `agent-math-ledger`），物理册 0 条、证伪册 0 条。
分流、去重与“后续卷已关闭 / 收窄”的核账见 `docs/QUESTION-TRIAGE-2026-12-27.md`。
全部 28 条在文本轨均单行唯一命中，且该引文可直接在对应 PDF 抽取文本中复核（28/28）。

## 引用与口径 / Citation discipline

- 引用格式、双轨核读步骤：见 `ANCHORING.md`；对外收据语法与边界：见 `AGENT-FACING.md`。
- `claim_ceiling` 只抄论文自己的标签（proved / measured / programmatic / not_run），不把 `programmatic` 说成开放问题，不把外部锚点通过当作数学内容已核验。
- 本仓的 “Open question” 标签来自原卷相应段落，不是本仓的定理主张；PDF 原文中的定理、证明与“未运行/测量”标签以原卷为准。
- 本仓不收录中文机翻，不进行二次改写；中文说明仅用于检索与分流记录。

## 同族语料仓 / Related corpus repositories

- [semantic-grounding-corpus](https://github.com/cangzeng/semantic-grounding-corpus)
- [multi-order-ledger-corpus](https://github.com/cangzeng/multi-order-ledger-corpus)
- [generative-boundary-corpus](https://github.com/cangzeng/generative-boundary-corpus)
- [constraint-failure-corpus](https://github.com/cangzeng/constraint-failure-corpus)
- [negative-information-corpus](https://github.com/cangzeng/negative-information-corpus)
