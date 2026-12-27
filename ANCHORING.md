# ANCHORING — 引用格式 / citation format

登记行的 `source_anchor` 统一使用文本轨（text track）：

    rigid-fusion-cryptography-corpus/attachments/text/ATT-NN.md@<full-commit-sha>:"<引用文本前缀>"

- commit-sha 给出版本锚（L0 的位置与版本两项齐备）；
- 引用前缀给出段内定位；本仓所有 QRF 行的引文前缀均落在单行内，便于机检；
- 本格式同时适用于中英双语登记行的 `source_anchor_zh`。

## 双轨核读 / two-track verification

文本轨只是 PDF 的逐字抽取，不是独立权威。一条锚点成立需三步：

1. 按 commit-sha 取回 `attachments/text/ATT-NN.md`，定位引用前缀；
2. 回到同 commit 的 `attachments/ATT-NN.pdf`，按该前缀在原 PDF 中核读；
3. 用 `MANIFEST.txt` 对应行验证 PDF 与文本轨的 sha256。

前缀在文本轨存在但 PDF 中找不到 ⇒ 抽取错误，登记为债务，锚点判 `filed` 不可闭合。
三步齐全才算 L0 可验。本次 28 条 QRF 引文均由脚本在文本轨与 PDF `get_text("text")` 两轨同时命中（28/28）。

## 卷册与哈希 / Volume map

| ATT | Original PDF filename | Pages | PDF SHA-256 |
|---|---|---:|---|
| ATT-01 | `Rigid Fusion Cryptography A - A Public-Key Model Based on Partial Observations of Fusion Tables and Rigidity Certificates.pdf` | 39 | `8e3780f682ec7dcee52d63ccc642d6aedcd81a6f5b8c8c3e97856c5e5a685d04` |
| ATT-02 | `Rigid Fusion Cryptography B - Modular Data Cryptography.pdf` | 41 | `276ba465b9d7cb1bb681207ed4bf5d7b85e2c87a06249a9235c6a7297962919e` |
| ATT-03 | `Rigid Fusion Cryptography C - Anyon Cryptography.pdf` | 41 | `9516cd952a74eaa45327e171605920339dd66cb35effa8480a217e0949807396` |
| ATT-04 | `Rigid Fusion Cryptography D - Public Coordinate Fibres and Minimal Determining Sets of Symmetric Orthogonal Matrices over Finite Fields.pdf` | 37 | `07f49fb5846a10c49d2d20a820a315c0c8fb31db77cf7196c10bee6749d78ecc` |
| ATT-05 | `Rigid Fusion Cryptography E - Complete Classification of Low-Rank Commutative Self-Dual Fusion Tables and Candidate Compression.pdf` | 40 | `c8486f3a3f951d34978e33a10d5662dc98941cfcba9b714e7d209fb32f6aaa1b` |
| ATT-06 | `Rigid Fusion Cryptography F - Fibre Counts of Finite Observations and the Exact Structure of the Burau Image.pdf` | 42 | `d769330045361a49795bdcd12ad393d6bf44b717431adcced3dd3e9a36f76fd4` |
| ATT-07 | `Rigid Fusion Cryptography G - Fibre Counts of Finite Observations, Public Coordinates and the Exact Structure of the Burau Image.pdf` | 54 | `ef07d2a634ce0bbd6c007d80d463b4446e18c42beb17e1cff9cfc47bcdb97983` |
| ATT-08 | `Rigid Fusion Cryptography H - Fibre Embeddings, Marked Fusion-Table Isomorphism and Lower Bounds for Three Attack Models.pdf` | 43 | `bf5401ec1076318b71041597bb65d48a325deeaa7b1d87f735a74e0f16459e7d` |
| ATT-09 | `Rigid Fusion Cryptography I - Mixed Observations, Parametric Burau Images and Rigid Table Boundaries.pdf` | 50 | `56733f39ecfc840bba3c9338a3be0fbdbe6c6086214db60831b0b2a0735627e0` |
| ATT-10 | `Rigid Fusion Cryptography J - Amplitude Decomposition, Three-Coordinate Thresholds and Rank-Six Boundaries.pdf` | 48 | `97311341b4aff53e554d9b0817e94c28d817499925ad31a5b41fce1563c53497` |
| ATT-11 | `Rigid Fusion Cryptography K - Four-Coordinate Thresholds, Distance Boundaries and Complete Rank-Six Classification.pdf` | 51 | `324cd75be1698471aa5827fe845feff12580066fc3453595fbf2dea3d3fe4aac` |
| ATT-12 | `Rigid Fusion Cryptography L - Unified Block-Spectrum Criteria, Five-Coordinate Phase Transitions and Rank-Six Fusion-Ring Invariants.pdf` | 63 | `62882624952b070600b1e5402c8bca7ec7044bcd12856c3b96bbe16027c564ce` |
| ATT-13 | `Rigid Fusion Cryptography M - Defect Spectra, Orthogonal Fibres, Dickson Images and Orbit Queries.pdf` | 62 | `87c70a6746fec3a6bf4b3a9d229ad996ffee1b8daaaef3c553b6c584b5e5cde9` |

### 文本轨 sha256 / Text-track hashes

| ATT | File | SHA-256 |
|---|---|---|
| ATT-01 | `attachments/text/ATT-01.md` | `135895ac4ce23b693fbdba3aa52b131c3eb44102431b46147b7693eb95250f6d` |
| ATT-02 | `attachments/text/ATT-02.md` | `600c183a4424b6893e85b2482f721515b988f8df5aa506e6743b8363e9219eeb` |
| ATT-03 | `attachments/text/ATT-03.md` | `98e99b3a6e1c5dece4efcd8721be4babf9ed7e00121a867b1e3ed37221462373` |
| ATT-04 | `attachments/text/ATT-04.md` | `a8928fb8990186e1ff8ea3b8dff3c02de3ab7d1e122c88d70c6e08207f5867eb` |
| ATT-05 | `attachments/text/ATT-05.md` | `b34911e0077accf96cfefc6f3c8487cb1bf95cbb99f7406de191a4b8c02c1140` |
| ATT-06 | `attachments/text/ATT-06.md` | `225899dd9d2728f3c3d49d00acc173ff6f1fa50fd00dc4724924fb1b03df8c9f` |
| ATT-07 | `attachments/text/ATT-07.md` | `0f006ce49afcd107b672f50253e58d28e3bf7adf6ac558d739cc7aae52a7fef8` |
| ATT-08 | `attachments/text/ATT-08.md` | `3ea7c1a145e62478fadaf6c17bbbf36a362a0998db97a6fb2f46c226e43d0c03` |
| ATT-09 | `attachments/text/ATT-09.md` | `5f7bd9db455fcb59334986023b1445c82c1d7d4202283f317b4be3ad53f3cd23` |
| ATT-10 | `attachments/text/ATT-10.md` | `ab8a91149d66b4dc12bbeed1294ec2a8548bf9367a5ab787cc3d7bb242dfdfb7` |
| ATT-11 | `attachments/text/ATT-11.md` | `40ec772b18e6247424edac0466ad85a9e02bbc66f224a4c45b1292c9cc650863` |
| ATT-12 | `attachments/text/ATT-12.md` | `7a24f1779c0a46107cbef7f017ed57228ca1884b0b1bd76bf60394b7941f8b1f` |
| ATT-13 | `attachments/text/ATT-13.md` | `9a74f99eef3acd4b6cd9d76ba8e4e437d53c994969e9a3aa2620db5a0a777f4a` |

## 分卷读取顺序 / Reading order

A–M 是相接系列：A 提出融合表局部观测公钥模型的五条可证结果与 A3 假设；B 处理模数据 S/T 矩阵的局部行泄漏与条件密钥交换；
C 界定三股辫群 B3 与 Burau 像的边界；D–E 给出对称正交矩阵坐标纤维、确定集与低秩融合表分类；F–G 统一有限观测计数并闭合
一般秩对称正交矩阵计数、首行纤维与 Burau 像阶，同时完成秩五分类；H 给出加权迹纤维、带标记表 GI 嵌入与三类攻击模型下界；
I 处理混合观测、参数化 Burau 像与刚性表边界；J–L 给出幅值分解、三/四/五坐标阈值、标量信道距离界与秩六全分类；
M 以缺陷谱统一 A–L 并列出仍开放的边界。后续卷可能关闭前面卷的开放条目；
分流核账见 `docs/QUESTION-TRIAGE-2026-12-27.md`，本表不把任何条目升级为定理。
