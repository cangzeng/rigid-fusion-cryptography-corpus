# QUESTIONS.md — rigid-fusion-cryptography corpus, candidate questions

This file lists candidates only. Status is in the register, not here.

All 28 candidates route to the mathematics ledger. Routing rationale and closed/superseded items are in `docs/QUESTION-TRIAGE-2026-12-27.md`.

## QRF-01 (A) — A3 的密码分析与平均情形困难性

Source: `attachments/text/ATT-01.md`, line 1775, quote-prefix "First, cryptanalysis of A3: a concrete algorithm and".

Question: A 卷 §S.3 第一项留问 A3 的密码分析：需要给出补全随机融合表的具体算法与复杂度估计；F §7.3、G §10.1 与 H 表 7.1 仍把平均情形困难性列为未解。

English: Paper A §S.3 first item asks for the cryptanalysis of assumption A3: a concrete algorithm and complexity estimate for completing random fusion tables are needed before any parameter can be judged realistic. Papers F §7.3, G §10.1 and H Table 7.1 still list average-case hardness as unsolved.

Receipt / acceptance: A concrete algorithm with complexity estimate for completing random fusion tables (a cryptanalysis of A3), or a proof of average-case hardness/failure witness at named parameters, with reproducible verification.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-02 (A) — 非交换融合表与重数大于一的扩张

Source: `attachments/text/ATT-01.md`, line 1777, quote-prefix "the extension to noncommutative tables and multiplicities".

Question: A 卷 §S.3 第二项留下非交换融合表与重数大于一的扩张：必须处理 F-symbol 的五边形约束，而 A 卷只处理表结合性。G §10.1 仍列为未解。

English: Paper A §S.3 second item leaves open the extension to noncommutative fusion tables and multiplicities larger than one; the pentagon constraint for F-symbols must be handled, whereas A treats only table associativity. Paper G §10.1 still lists non-commutative fusion and multiplicities greater than one as unsolved.

Receipt / acceptance: A proved model or theorem covering a named class of noncommutative fusion tables or multiplicity > 1 tables, with explicit axioms and reproducible checks, or a verified obstruction.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-03 (E) — F-symbol 与融合范畴可实现性

Source: `attachments/text/ATT-05.md`, line 449, quote-prefix "Second, the paper does not treat F-symbols, the pentagon equation".

Question: A §S.3 指出需处理 F-symbol 五边形约束；E 卷模型边界说明满足 (V1)-(V4) 的合法表未必可实现为融合范畴；H 开放问题六与 K §6.2 第四项指出 F-symbol、五边形/三角形方程以及哪些秩六类可提升为融合范畴仍未解决。

English: Paper A §S.3 notes that the pentagon constraint for F-symbols must be handled beyond bare table associativity; Paper E's model boundary states that a legal table under (V1)-(V4) need not be realisable as a fusion category; Paper H open problem six and Paper K §6.2 fourth item state that F-symbols, pentagon/triangle equations and which rank-6 classes lift to fusion categories remain open.

Receipt / acceptance: An explicit F-symbol/pentagon/triangle solution for a named legal table class, or a proof that no solution exists; or a verified classification of which rank<=6 classes are realisable as fusion categories.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-04 (A) — 非交互版本的安全性

Source: `attachments/text/ATT-01.md`, line 523, quote-prefix "We do not prove the security of the noninteractive version and take".

Question: A 卷声明“We do not prove the security of the noninteractive version”，只把交互版本作为主模型；从 H(C) 推导挑战会集中挑战分布，需要额外损失因子。非交互版本的安全性仍开放（A §I.2、F §7.3、G §10.1）。

English: Paper A states: 'We do not prove the security of the noninteractive version and take' the interactive version as the main model; a noninteractive challenge derivation from H(C) concentrates the challenge distribution and needs an additional loss factor. Security of the noninteractive version remains open (A §I.2, F §7.3, G §10.1).

Receipt / acceptance: A security proof or an explicit attack for the noninteractive version in a stated model, including challenge distribution and advantage bound.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-05 (B) — 标准模型下的承诺隐藏性

Source: `attachments/text/ATT-02.md`, line 1958, quote-prefix "third, hiding of commitments in the standard model; fourth, the minimal sufficient set".

Question: B §S.4 第三个开放问题：标准模型下的承诺隐藏性。F §7.1 与 G §10.1 补充说明大纤维不蕴含不可区分性；A/B 的随机预言机隐藏证明不能解决标准模型隐藏性。

English: Paper B §S.4 third open problem: hiding of commitments in the standard model. Paper F §7.1 and G §10.1 add that a large fibre does not imply indistinguishability; the random-oracle hiding proof of A/B does not settle standard-model hiding.

Receipt / acceptance: A standard-model commitment scheme for modular data/fusion tables with binding and hiding proofs under an explicit assumption, or a separation/attack showing a proposed scheme fails.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-06 (A) — 双向密钥交换

Source: `attachments/text/ATT-01.md`, line 1780, quote-prefix "and commitment, and a key exchange combining secrets of both sides remains open.".

Question: A §S.3 第三项：结合双方秘密的密钥交换仍开放；B 卷结论把“真正的双向密钥交换”列为未来工作；F/G 仍把密钥交换列为未解。

English: Paper A §S.3 third item: a key exchange combining secrets of both sides remains open; Paper B conclusion lists 'a genuinely two-sided key exchange' as future work; Papers F/G leave key exchange unresolved.

Receipt / acceptance: A two-party key exchange protocol with a security proof in a stated model, or an explicit impossibility/attack result.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-07 (A) — 证明助手形式化

Source: `attachments/text/ATT-01.md`, line 1783, quote-prefix "the proofs are paper proofs plus finite enumeration and have not entered a proof assistant.".

Question: A §S.3 第五项：证明是纸面证明加有限枚举，尚未进入证明助手。A 卷主定理（自归约、绑定、有限刚性搜索界、自同构排除等）的形式化验证仍开放。

English: Paper A §S.3 fifth item: the proofs are paper proofs plus finite enumeration and have not entered a proof assistant. Formal verification of the main theorems (e.g. self-reduction, binding, finite rigidity search bound, automorphism exclusion) remains open.

Receipt / acceptance: A machine-checked formalization of at least one named theorem in a proof assistant with no admitted sorry/axiom beyond stated assumptions, with reproducible build log hash.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-08 (B) — 任意位置的局部条目补全算法

Source: `attachments/text/ATT-02.md`, line 1956, quote-prefix "First, whether partial row completion at rank r ≥3 admits".

Question: B §S.4 第一个开放问题：秩 r≥3 的部分行补全是否有多项式算法。F §7.1 解决了公开首行以及迹/固定空间极值的计数，但任意位置的局部条目仍开放；G §10.2 仍列为开放边界。

English: Paper B §S.4 first open problem: whether partial row completion at rank r>=3 admits a polynomial algorithm. Paper F §7.1 solves the completion count for a public first row and trace/fixed-space extrema, but leaves arbitrary-position partial entries open; Paper G §10.2 still lists arbitrary-position partial entries as open.

Receipt / acceptance: A polynomial-time algorithm with proof for arbitrary-position partial-entry completion, or a hardness reduction / verified worst-case family; or an exact general count with proof.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-09 (B) — 含噪模型下的密钥恢复

Source: `attachments/text/ATT-02.md`, line 1957, quote-prefix "second, the key recovery complexity under noisy row models;".

Question: B §S.4 第二个开放问题：含噪行模型下的密钥恢复复杂度。B §5.5 要求明确噪声分布、错误率与查询能力；F §7.1 与 G §10.1 仍把含噪行/坐标列为开放，需要概率模型。

English: Paper B §S.4 second open problem: key recovery complexity under noisy row models. Paper B §5.5 requires an explicit noise distribution, error rate and query power; Paper F §7.1 and G §10.1 still list noisy rows/coordinates as open, needing a probabilistic model.

Receipt / acceptance: A specified noisy model with concrete attack or lower-bound theorem/experiment, reproducible; or a reduction separating noise models.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-10 (G) — 坐标与全局量的混合披露极小充分集

Source: `attachments/text/ATT-07.md`, line 1844, quote-prefix "set for a mixed disclosure of coordinates with global quantities such as the trace and".

Question: G §10.1：坐标与迹、固定空间维数等全局量混合披露时的极小充分集仍无一般判据。I 表 6.1 给出对角线性泛函加坐标的部分结果，但任意混合/非线性全局量仍开放。

English: Paper G §10.1: the minimal sufficient set for a mixed disclosure of coordinates with global quantities such as the trace and the fixed-space dimension still has no general criterion. Paper I Table 6.1 gives partial results for diagonal linear functionals plus coordinates but leaves arbitrary mixed/nonlinear global quantities open.

Receipt / acceptance: An exact criterion/classification for a stated mixed coordinate-plus-global-quantity disclosure family, or an explicit counterexample to a proposed criterion.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-11 (B) — 公开条目与方程系统维数的关系

Source: `attachments/text/ATT-02.md`, line 1960, quote-prefix "dimension of the equation system at general rank. None of these is solved in this paper;".

Question: B §S.4 第五个开放问题：一般秩下公开条目与方程系统维数的关系；G §10.2 仍把公开条目与方程维数的一般关系列为开放边界。

English: Paper B §S.4 fifth open problem: the relation between public entries and the dimension of the equation system at general rank; Paper G §10.2 lists the general relation between public entries and equation dimension as an open boundary.

Receipt / acceptance: An exact formula or criterion for the equation-system dimension as a function of the public entry set at general rank, with proof or counterexample.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-12 (C) — B3 上的公钥困难问题

Source: `attachments/text/ATT-03.md`, line 724, quote-prefix "problems: whether a hard problem usable for public key cryptography exists on B3;".

Question: C §7.2 第一个开放问题：B3 上是否存在可用于公钥密码的困难问题。F §7.2 补充说定理 5.1 用 det(M)∈<−2> 使像群结构透明，秘密必须放在像群之外；既未构造也未排除方案。

English: Paper C §7.2 first open problem: whether a hard problem usable for public-key cryptography exists on B3. Paper F §7.2 adds that Theorem 5.1 makes the image-group structure transparent via det(M) in <−2>, so the secret must lie outside the image group; no scheme is constructed or excluded.

Receipt / acceptance: A public-key scheme on B3 with security reduction in a stated model, or a hardness proof/impossibility for a named B3 problem, reproducible.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-13 (F) — 高阶辫群的有限商与 Burau 核

Source: `attachments/text/ATT-06.md`, line 1257, quote-prefix "Second, the structure of finite quotients of braid groups at higher".

Question: C §7.2 第二个开放问题：更多股辫群的有限商结构。F §7.2 指明 n≥4 的 Burau 核与有限商分类不在其范围；M §9 指出高股 Burau 像分类仍开放。

English: Paper C §7.2 second open problem: structure of finite quotients of braid groups with more strands. Paper F §7.2 specifies the kernel of the Burau representation for n>=4 and classification of finite quotients as outside its scope; Paper M §9 notes high-strand Burau image classification remains open.

Receipt / acceptance: An exact description/classification of finite quotients or the Burau kernel for a named n>=4, with proof, or a verified counterexample.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-14 (C) — 零知识版本

Source: `attachments/text/ATT-03.md`, line 1136, quote-prefix "of braid groups with more strands; a zero-knowledge version of the protocol. Evidence".

Question: C 附录 E.4 与 §7.2 第三项：识别协议的零知识版本仍开放；它需要交互与模拟器证明，F §7.2 与 G §10.2 仍把零知识版本列为未解。

English: Paper C Appendix E.4 and §7.2 third item: a zero-knowledge version of the identification protocol is left open; it requires interaction and a simulator proof, while Papers F §7.2 and G §10.2 list zero-knowledge versions as unsolved.

Receipt / acceptance: An interactive protocol with completeness, soundness and a simulator-based zero-knowledge proof in a stated model.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-15 (K) — 秩七及以上融合表的完全分类

Source: `attachments/text/ATT-11.md`, line 1644, quote-prefix "The third is the full classification of fusion tables of rank seven and above. The number".

Question: K §6.2 第三个开放边界：秩七及以上融合表的完全分类；秩七有 C(8,3)=56 个自由坐标、2^56 个候选。L §6.2(5) 与 M §9 重申秩七分类与结构不变量仍开放。

English: Paper K §6.2 third open boundary: complete classification of fusion tables of rank seven and above; rank 7 has C(8,3)=56 free coordinates and 2^56 candidates. Paper L §6.2(5) and M §9 repeat that rank-7 classification and structural invariants remain open.

Receipt / acceptance: Exact counts/classification/orbit data for a named rank >=7 family, or a structural reduction/obstruction theorem, with reproducible proofs or computation.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-16 (K) — 一般 p≥5、|K|≥5 的最小泛函数

Source: `attachments/text/ATT-11.md`, line 1621, quote-prefix "The first is the exact minimum number of functional functions for p ≥5 and |K| ≥".

Question: K §6.2 第一个开放边界：p≥5 且 |K|≥5 时对角线性泛函的最小个数仍开放；已知界 2≤m_p(n,K)≤|K| 与特例 p=5 到 m=8、p=7 的 m=5,6、p≤97 的 m=5。M §9 重申一般 p,K 阈值未定。

English: Paper K §6.2 first open boundary: the exact minimum number of diagonal linear functionals for p>=5 and |K|>=5 remains open; only bounds 2 <= m_p(n,K) <= |K| and special cases p=5 up to m=8, p=7 m=5,6, p<=97 m=5 are known. Paper M §9 repeats the general p,K threshold is undetermined.

Receipt / acceptance: An exact value/formula for m_p(K) for a named (p,K) or matching lower/upper bound proof, with reproducible verification.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-17 (L) — p=5 时 m=9 的阈值

Source: `attachments/text/ATT-12.md`, line 2669, quote-prefix "(1) The precise threshold of the modulo five missing number m ≥9.".

Question: L §6.2(1)：p=5 时 m≥9 的精确阈值；m=9 时信息下界为 4、成对见证上界为 5。是否存在 F5^4 中九列在 {−1,0,1} 上线性无关（可分离集）是有限开放问题。

English: Paper L §6.2(1): precise threshold for p=5, m>=9; at m=9 the information lower bound is 4 and pair-witness upper bound is 5. Whether nine columns in F5^4 are {−1,0,1}-independent (a separable set) is a finite open problem.

Receipt / acceptance: An explicit nine-column witness or an exhaustive proof that none exists, with reproducible checker output.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-18 (L) — p=7 高阶缺失与 p≥101 五坐标阈值

Source: `attachments/text/ATT-12.md`, line 2685, quote-prefix "(2) The threshold of the missing number of modulo seven m ≥7 and the missing five-".

Question: L §6.2(2)：模 7 缺失数 m≥7 与 p≥101 的五坐标阈值。三行权重是否对所有 m≥5 模 7 可行、以及对所有素数 p≥11 是否存在统一两行构造，均仍开放。

English: Paper L §6.2(2): threshold for missing count m>=7 modulo 7 and missing-five-coordinate threshold for p>=101. Whether three-row weights are feasible for all m>=5 mod 7 and whether a unified two-row construction exists for all primes p>=11 remain open.

Receipt / acceptance: An explicit row-weight family/construction for the stated range, or a verified first failing prime with witness; reproducible checker.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-19 (L) — n≥4 时 d_scalar < d_Δ 的分类

Source: `attachments/text/ATT-12.md`, line 2700, quote-prefix "(3) Complete classification of strictly unequal boundaries in n ≥4. This article only".

Question: L §6.2(3)：n≥4 时严格不等边界的完全分类。对每个 (p,n) 判定 d_scalar(W)=d_Δ(W) 是对所有 W 成立、对某些 W 成立、还是对某些 W 失败；已知仅有 n=3 见证与 n≤2 等号。

English: Paper L §6.2(3): complete classification of strictly unequal boundaries for n>=4. For each (p,n), determine whether d_scalar(W)=d_Δ(W) always, for some W, or fails for some W; only n=3 witnesses and n<=2 equality are known.

Receipt / acceptance: A classification theorem for the equality/inequality boundary across stated (p,n), or explicit separating witnesses with verification.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-20 (L) — d_Δ=ℓ 与单次捕获同时可达

Source: `attachments/text/ATT-12.md`, line 2711, quote-prefix "(4) Simultaneous reachability of diagonal full distance and full-fiber single shot. The-".

Question: L §6.2(4)：对 p≥2n 是否存在权重 W 同时满足 d_Δ(W)=ℓ 与 Λ_K(W)>0（对角全距离与全纤维单次捕获同时成立）；定理 4.2 只覆盖对角子码距离。

English: Paper L §6.2(4): whether for p>=2n there exists a weight W with d_Δ(W)=ℓ and Λ_K(W)>0 (diagonal full distance and full-fiber single-shot injectivity) simultaneously; Theorem 4.2 covers only diagonal subcode distance.

Receipt / acceptance: An explicit weight W with verification for a named (p,n,K), or a proof of impossibility.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-21 (K) — 全距离所需最小素数阈值

Source: `attachments/text/ATT-11.md`, line 1643, quote-prefix "the minimum feasible prime number given n, ℓis still an open problem.".

Question: K §6.2 第二个开放边界：定理 4.3 的门槛 p>ℓ(3n−1) 只是充分条件而非必要；给定 n,ℓ 时确定最小可行素数 p 仍开放。

English: Paper K §6.2 second open boundary: the threshold p>ℓ(3n−1) in Theorem 4.3 is sufficient but not necessary; determining the minimum feasible prime p given n,ℓ is still open.

Receipt / acceptance: The exact minimum feasible prime threshold as a function of n,ℓ, or a verified counterexample below the sufficient bound with witness.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-22 (H) — 裸融合表同构的复杂度

Source: `attachments/text/ATT-08.md`, line 1802, quote-prefix "isomorphism after removing the markings is GI-hard or lies in P is not answered. Low-".

Question: H §7.2 开放问题三：去掉标记后的裸融合表同构是 GI-hard 还是属于 P，未有答案；低秩裸表靠枚举解决，高秩结构空间与刚性表计数没有一般定理。

English: Paper H §7.2 open problem three: whether bare fusion-table isomorphism after removing markings is GI-hard or lies in P is not answered; low-rank bare tables are settled by enumeration, while high-rank structure and rigid-table counts have no general theorem.

Receipt / acceptance: A polynomial algorithm or GI-hardness reduction for bare fusion-table isomorphism, or a verified obstruction at named ranks.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-23 (H) — 后量子假设到纤维问题的归约

Source: `attachments/text/ATT-08.md`, line 1783, quote-prefix "neither gives a reduction from LWE, Module-LWE,".

Question: H §7.2 开放问题一：加权迹纤维的 NP/#P 定理与带标记表的 GI 嵌入都没有给出从 LWE、Module-LWE、SIS 或其他后量子假设到纤维/融合表问题的归约；缺少保参数的多项式归约与平均情形困难性证明。

English: Paper H §7.2 open problem one: neither the weighted-trace fibre NP/#P theorem nor the marked-table GI embedding gives a reduction from LWE, Module-LWE, SIS or other post-quantum assumptions to fibre or fusion-table problems; a parameter-preserving polynomial reduction and average-case hardness proof are absent.

Receipt / acceptance: An explicit parameter-preserving polynomial reduction from a named post-quantum assumption, or a separation/impossibility result.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-24 (H) — 平均情形分布桥

Source: `attachments/text/ATT-08.md`, line 1795, quote-prefix "is missing between worst-case NP-hardness (randomized reduction) and cryptographic".

Question: H §7.2 开放问题二：最坏情形 NP 困难性与密码学平均情形困难性之间缺分布桥；需要定义显式公开分布并证明高概率下纤维计数/恢复困难，并分析格约化、生日攻击与代数攻击。

English: Paper H §7.2 open problem two: a distribution bridge is missing between worst-case NP-hardness and cryptographic average-case hardness; one must define an explicit public distribution and prove fibre counting/recovery hard with high probability, analysing lattice reduction, birthday and algebraic attacks.

Receipt / acceptance: An explicit public distribution with average-case hardness proof or a reproducible polynomial/lattice attack at concrete parameters.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-25 (H) — 短区间素数的确定性构造

Source: `attachments/text/ATT-08.md`, line 1778, quote-prefix "poly(log W) prime in (2W, 4W), which is open in the distribution of primes in short".

Question: H §7.2 开放问题零：定理 1 的归约用 AKS 在 (2W,4W) 中选 q；标准确定性 Karp 归约需要确定性 poly(log W) 算法在 (2W,4W) 中找素数，这在短区间素数分布中仍开放。

English: Paper H §7.2 open problem zero: the reduction of Theorem 1 uses AKS to choose q in (2W,4W); a standard deterministic Karp reduction would first need a deterministic poly(log W) prime in (2W,4W), which is open in the distribution of primes in short intervals.

Receipt / acceptance: A deterministic poly(log W) algorithm/proof finding a prime in (2W,4W), or an alternative deterministic Karp reduction with proof, or a verified obstruction.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-26 (H) — 量子查询与量子建议下界

Source: `attachments/text/ATT-08.md`, line 1812, quote-prefix "algorithm can exploit Boolean combinations of coordinate bits for a query advantage is".

Question: H §7.2 开放问题四：对融合表的一般坐标查询，量子算法能否利用坐标比特的布尔组合取得查询优势，既无下界也无例证；量子建议/随机性下界尚未建立。

English: Paper H §7.2 open problem four: for general coordinate queries on fusion tables, whether a quantum algorithm can exploit Boolean combinations of coordinate bits for a query advantage is neither bounded below nor exhibited; quantum advice/randomness lower bounds are not developed.

Receipt / acceptance: A quantum query lower/upper bound or separation for general coordinate queries, or quantum advice lower bounds, with proof.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-27 (I) — 秩四、五融合表决定集的极小距离谱

Source: `attachments/text/ATT-09.md`, line 1948, quote-prefix "for the fusion table determination set of ranks 4 and 5, but this article only counts the".

Question: I §6.1 问题 D：秩 4、5 融合表决定集的极小 Hamming 距离谱尚未计算；文中只统计决定集的大小与个数。（对称正交矩阵的标量信道距离后由 K/L 处理。）

English: Paper I §6.1 Problem D: the minimum Hamming distance distribution for determining sets of fusion tables at ranks 4 and 5 has not been computed; only size and number of determining sets are counted. (For symmetric orthogonal matrices later K/L treat scalar-channel distance.)

Receipt / acceptance: Exact minimum-distance spectrum for rank-4/rank-5 fusion-table determining sets, or a named subfamily, with reproducible enumeration or proof.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QRF-28 (L) — p=5 时 m=8 的四行泛函可行性

Source: `attachments/text/ATT-12.md`, line 60, quote-prefix "five-element witnessing, it is undecided whether four-element is feasible. For module 7,".

Question: L §6.2 开篇与摘要记录 4≤d_5(8)≤5 并给出显式五行见证；m=8 是否存在四元素可行集仍未决定。M §9 重申该边界值。

English: Paper L §6.2 opening and abstract record 4 <= d_5(8) <= 5 with an explicit five-row witness; whether m=8 admits a four-element feasible set remains undecided. Paper M §9 repeats the boundary value.

Receipt / acceptance: An explicit four-row witness for p=5,m=8, or an exhaustive proof none exists, with reproducible checker.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.
