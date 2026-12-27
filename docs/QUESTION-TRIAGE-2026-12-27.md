# QUESTION-TRIAGE — 2026-12-27

## 判据

按附件《提示词模板：语料仓 → 三册分流登记》顺序裁定：

1. 是否依赖尚未释放的观测数据？——否（本系列全部为纯数学、有限组合、群论与计算复杂度文本，无外部观测数据）。
2. 是否含物理测量、方向判定、冻结输入切片与容差带（`frozen_window` / `tolerance_band` / `direction_stipulations` / `cut_registration`）？——否（“anyon / modular data / 拓扑量子计算”是形式代数对象，不构成测量或容差协议）。
3. 命题是否关于结构、数、组合、算法可判定性与精确有限枚举？——是。

因此 28 条全部进入数学册；物理册 0 条、证伪册 0 条。没有把 `programmatic` / “未运行”标签当开放问题，
没有把外部锚点通过当数学内容核验。去重闸：三册既有 rows 对 `rigid fusion / fusion table / Burau / symmetric orthogonal / 融合表 / 对称正交` 等关键词的扫描仅命中两条无关记录（ROW-2026-0235 与 PHY-0035），无同题重复。

## 活跃问题清单（28 条，全部数学册）

| QID | 卷 | ATT | 文本行 | 引文前缀 | 成熟度 |
|---|---|---|---|---:|---|
| QRF-01 | A | ATT-01 | 1775 | `First, cryptanalysis of A3: a concrete algorithm and` | A1-artifact open |
| QRF-02 | A | ATT-01 | 1777 | `the extension to noncommutative tables and multiplicities` | A1-artifact open |
| QRF-03 | E | ATT-05 | 449 | `Second, the paper does not treat F-symbols, the pentagon equation` | A1-artifact open |
| QRF-04 | A | ATT-01 | 523 | `We do not prove the security of the noninteractive version and take` | A1-artifact open |
| QRF-05 | B | ATT-02 | 1958 | `third, hiding of commitments in the standard model; fourth, the minimal sufficient set` | A1-artifact open |
| QRF-06 | A | ATT-01 | 1780 | `and commitment, and a key exchange combining secrets of both sides remains open.` | A1-artifact open |
| QRF-07 | A | ATT-01 | 1783 | `the proofs are paper proofs plus finite enumeration and have not entered a proof assistant.` | A1-artifact open |
| QRF-08 | B | ATT-02 | 1956 | `First, whether partial row completion at rank r ≥3 admits` | A1-artifact open |
| QRF-09 | B | ATT-02 | 1957 | `second, the key recovery complexity under noisy row models;` | A1-artifact open |
| QRF-10 | G | ATT-07 | 1844 | `set for a mixed disclosure of coordinates with global quantities such as the trace and` | A1-artifact open |
| QRF-11 | B | ATT-02 | 1960 | `dimension of the equation system at general rank. None of these is solved in this paper;` | A1-artifact open |
| QRF-12 | C | ATT-03 | 724 | `problems: whether a hard problem usable for public key cryptography exists on B3;` | A1-artifact open |
| QRF-13 | F | ATT-06 | 1257 | `Second, the structure of finite quotients of braid groups at higher` | A1-artifact open |
| QRF-14 | C | ATT-03 | 1136 | `of braid groups with more strands; a zero-knowledge version of the protocol. Evidence` | A1-artifact open |
| QRF-15 | K | ATT-11 | 1644 | `The third is the full classification of fusion tables of rank seven and above. The number` | A1-artifact open |
| QRF-16 | K | ATT-11 | 1621 | `The first is the exact minimum number of functional functions for p ≥5 and |K| ≥` | A1-artifact open |
| QRF-17 | L | ATT-12 | 2669 | `(1) The precise threshold of the modulo five missing number m ≥9.` | A1-artifact open |
| QRF-18 | L | ATT-12 | 2685 | `(2) The threshold of the missing number of modulo seven m ≥7 and the missing five-` | A1-artifact open |
| QRF-19 | L | ATT-12 | 2700 | `(3) Complete classification of strictly unequal boundaries in n ≥4. This article only` | A1-artifact open |
| QRF-20 | L | ATT-12 | 2711 | `(4) Simultaneous reachability of diagonal full distance and full-fiber single shot. The-` | A1-artifact open |
| QRF-21 | K | ATT-11 | 1643 | `the minimum feasible prime number given n, ℓis still an open problem.` | A1-artifact open |
| QRF-22 | H | ATT-08 | 1802 | `isomorphism after removing the markings is GI-hard or lies in P is not answered. Low-` | A1-artifact open |
| QRF-23 | H | ATT-08 | 1783 | `neither gives a reduction from LWE, Module-LWE,` | A1-artifact open |
| QRF-24 | H | ATT-08 | 1795 | `is missing between worst-case NP-hardness (randomized reduction) and cryptographic` | A1-artifact open |
| QRF-25 | H | ATT-08 | 1778 | `poly(log W) prime in (2W, 4W), which is open in the distribution of primes in short` | A1-artifact open |
| QRF-26 | H | ATT-08 | 1812 | `algorithm can exploit Boolean combinations of coordinate bits for a query advantage is` | A1-artifact open |
| QRF-27 | I | ATT-09 | 1948 | `for the fusion table determination set of ranks 4 and 5, but this article only counts the` | A1-artifact open |
| QRF-28 | L | ATT-12 | 60 | `five-element witnessing, it is undecided whether four-element is feasible. For module 7,` | A1-artifact open |

- 28 条均登记为 `A1-artifact`（`ARTIFACT_OPEN` / material debt：问题、验收谓词、缺失项齐，缺的是证明/分类/见证工件）。
- 未建立或未声称任何物理/证伪行。

## 后续卷已关闭或已收窄的条目（不重复开行）

| 原卷条目 | 原卷位置 | 后续处理 | 去向 |
|---|---|---|---|
| C：Burau 像模 p 阶的闭式 | C §7.2 / E.4 | F 卷定理 4.1–5.2 对 p≥13 给出 p(p²−1)ord_p(−2) 及 p=3,5,7,11 例外；I 卷推广到一般参数 t | 关闭，不登记 |
| B：秩 r≥3 对称正交矩阵计数 | B §S.4 | F 卷定理 2.3 与 G 卷定理 1 给出精确计数与 N_r 公式 | 关闭，不登记 |
| D：坐标确定集判据与 n=2,3 纤维闭式 | D Outlook | G 卷定理 8–9 与 I 卷混和披露边界给出判据/闭式 | 关闭，不登记 |
| E：秩 2–4 融合表分类；秩五边界 | E §8–9 | G 卷定理 10–13 闭合秩五（132 表/10 类/3724 决定集）；K/L 完成秩六 | 关闭，不登记 |
| F：秩六边界（2^35 候选） | F §7.1 / G §10.1 | K 卷定理 5.1–5.3 给 1230 表、20 类、6 种自同构群；L 卷补融合子环与 Z2 分级 | 关闭，不登记 |
| G：秩 6 及以上候选数 2^35 | G §10.1 | 秩六已由 K 闭合；秩七及以上归 QRF-15 | 收窄为 QRF-15 |
| I Problem A：一般缺失集幅值判据 | I §6.1 | J 卷定理 3.1–3.2 给连通块分解与任意 K 判据 | 关闭，不登记 |
| I Problem B：秩六结构（新自同构阶/纯新刚性类） | I §6.1 | J 卷定理 5.2 给出阶 4 与三个纯新刚性类；K 卷全分类 | 关闭，不登记 |
| I Problem C：n=3,K=3 最小泛函数 | I §6.1 | J 卷定理 3.5–3.7 对全部素数分类；一般情形仍开放 | 归 QRF-16/QRF-17/QRF-18 |
| J/K/L：p=5 m≤7、m=8 上界 5、p=7 m=5,6、p≤97 m=5 | K §6.2 / L §6.2 | 已由 K/L 的精确认证闭合或给出显式见证 | 已闭合部分不登记；剩余归 QRF-16/17/18/28 |
| I：SU(2)_k 无穷刚性族与秩≤5计数 | I §6.1 | I 卷定理 5.1 给出偶数秩无穷刚性族；5.4 给出 162 表/21 类/92 刚性表/10 刚性类 | 关闭，不登记 |
| H：带标记融合表 GI 嵌入 | H §7 | 定理 3 已给出嵌入；裸表同构仍开放 | 带标记已解决；裸表归 QRF-22 |
| K：秩六融合子环与 Z2 分级 | K §6.2 / L §4 | L 卷给出 20 类的生成元、子环格与 Z2 分级读数 | 关闭，不登记 |

## 备注

- 本系列论文自带的有限预测（F 卷 p=47,53 与 q=3,n=5；G 卷秩五 132/10/3724；K 卷秩六读数）属于对已证定理的可复算预测/读数，不当作新的开放问题登记；其复核槽位可在数字册 `T1-recompute` 层另行接入。
- 物理/证伪册均无新行：没有任何条目把形式融合结构说成已实现的物理测量，也没有任何条目依赖未来观测数据。
