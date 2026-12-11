# 伪随机相关生成器PCG based on QA-SD

## 1. 伪随机相关生成器相关论文

### 1.1 相关论文

+ ***[BCG+20]Efficient Pseudorandom Correlation Generators from Ring-LPN***
  + 首次提出Ring LPN，并应用到PCG for OLE over \mathbb{F}_p, p为大素数.
  + 论文发表在CRYPTO 2020，论文链接见[eprint](https://eprint.iacr.org/2022/1035)
+ :triangular_flag_on_post:***[BCCD23]Correlated Pseudorandomness from the Hardness of Quasi-Abelian Decoding***
  + 首次提出quasi-abelian syndrome decoding problem (QA-SD)，并应用到PCG for OLE over \mathbb{F}_p, p > 2.
  + 论文发表在CRYPTO 2023，论文链接见[eprint](https://eprint.iacr.org/2023/845)
+ ***[BBC+24]FOLEAGE: F4OLE-Based Multi-party Computation for Boolean Circuits***
  + BCCD23的后续工作，基于F4 QA-SD-based PCG for OLE
  + 论文发表在AsiaCrypt 2024，论文链接见[eprint](https://eprint.iacr.org/2024/429)
+ ***[MMST25] Pseudorandom Correlation Generators for Multiparty Beaver Triples over F2***
  + 构造了二元域上的高效 programmable PCG for OLE，并进一步用于生成 multiparty Beaver triples。基于Primal/Dual LPN
  + 论文发表在AsiaCrypt 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1182)
+ ***[BCM+25] Fast Pseudorandom Correlation Functions from Sparse LPN***
  + 讨论了LPN-friendly codes 的 dual distance，linear-test framework 提供的理论保证，理论最小距离与具体安全参数之间的差距，如何判断结构化 LPN 的具体困难性。
  + 论文发表在AsiaCrypt 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1644)
+ ***[KPRR25] Stationary Syndrome Decoding for Improved PCGs***
  + 首次提出 Stationary Syndrome Decoding（SSD）问题，允许多个 SD 实例共享噪声向量的 support，但使用独立采样的噪声系数。
  + 论文发表在CRYPTO 2025，论文链接见[eprint](https://eprint.iacr.org/2025/295)
+ :triangular_flag_on_post:***[LXYY25a]Efficient Pseudorandom Correlation Generators for Any Finite Field***
  + 提出了第一个支持任意域的可编程PCG for OLE，基于QA-SD and Ring LPN
  + 论文发表在EuroCrypto 2025，论文链接见[eprint](https://eprint.iacr.org/2025/169)
+ :triangular_flag_on_post:***[LXYY25b]Efficient Pseudorandom Correlation Generators over Z/p^kZ***
  + 提出了第一个可编程PCG for OLE over Z2k，基于QA-SD and Ring LPN
  + 论文发表在CRYPTO 2025，论文链接见[eprint](http://eprint.iacr.org.cn/2025/1223)
+ ***[LLX+26a]Faster Pseudorandom Correlation Generators via Walsh-Hadamard Transform***
  + 提出了大域上的QA-SD-based PCG for VOLE and OLE，并利用walsh-hadamard transform优化，在附录提出了QA-SSD
  + 论文发表在CRYPTO 2026，论文链接见[eprint](https://eprint.iacr.org.cn/2026/196)
+ ***[BGH+26]Fast PCGs for Batch-Authenticated Multiplication Triples***
  + 基于QA-SD and QA-SSD构造了PCG for Batch-authenticated multiplication triples
  + 论文发表在CRYPTO 2026，论文链接见[Springer](https://link.springer.com/chapter/10.1007/978-3-032-35418-1_16)
+ ***[LLX+26b]Efficient Pseudorandom Correlation Generators over Binary Extension Fields and More***
  + 基于二元扩展域和Galois ring下的QA-SD问题，设计PCG for OT, VOLE, OLE correlations
  + 论文发表在AsiaCrypt 2026，论文链接见[eprint](https://eprint.iacr.org/2026/1940)
+ ***[LLX+26c] More Efficient SNARKs via Quasi-Abelian Codes: Faster, Smaller, and Field-Agnostic***
  + 大素数域下的 QA-SD 参数分析
  + 论文链接见[eprint](https://eprint.iacr.org/2026/939)
+ ***[HR26] Pseudorandom Correlation Functions for Multiparty Beaver Triples from Sparse LPN***
  + 将 sparse LPN-based PCG 扩展为 PCF，并支持任意有限域上的 programmable OLE、multiparty degree-two correlations，以及两方情形下的 authenticated degree-two correlations
  + 论文发表在AsiaCrypt 2026，论文链接见[eprint](https://eprint.iacr.org/2025/2002)
+ ***[BCMM26]Pseudorandom Correlation Generators for Matrix Triples***
  + 提出了基于QA-SD and twisted QA-SD变体的PCG for matrix triples
  + 论文链接见[eprint](https://eprint.iacr.org/2026/2298)
+ ***[BDW26]Concrete Minimum Distance Bounds of Accumulate Codes over any Fixed Finite Field***
  + 研究了固定有限域下常用code的最小距离
  + 论文链接见[eprint](https://eprint.iacr.org/2026/2712)
+ ***[BEWW26]Field Switching in Learning Parity with Noise***
  + 研究了LPN问题和QA-SD问题的归约问题
  + 论文发表在TCC 2026，论文链接见[Springer](https://link.springer.com/chapter/10.1007/978-3-032-43588-0_14)
+ ***[Has26]HatTrick: Efficient Dishonest-Majority MPC with Half-Authenticated Triples***
  + 提出了QA-SSD over field Galois rings，并用于生成 tensor-product correlations
  + 论文链接见[eprint](https://eprint.iacr.org/2026/3136)
+ ***[WWW26]On the NP-Completeness of Worst-Case (2,1)-Quasi-Cyclic Syndrome Decoding***
  + 研究了固定块数的 Quasi-Cyclic Syndrome Decoding (QC-SD，QCSD 是 QASD 的一个特例) 是否为 NP-complete
  + 论文链接见[eprint](https://eprint.iacr.org/2026/3059)


### 1.2 密码分析文章

+ ***[BGS+22] The Concatenated Structure of Quasi-Abelian Codes***
  + 从代数编码理论角度研究 QA codes 的 concatenated structure
  + 论文发表在Designs, Codes and Cryptography, 2022，论文链接见[arxiv](https://arxiv.org/abs/1807.01246)
+ ***[BØ23] A New Algebraic Approach to the Regular Syndrome Decoding Problem and Implications for PCG Constructions***
  + RSD 代数密码分析的基础工作
  + 论文发表在EuroCrypt 2023，论文链接见[eprint](https://eprint.iacr.org/2023/176)
+ ***[CCJ23] Short Signatures from Regular Syndrome Decoding in the Head***
  + RSD 安全性及其密码学应用
  + 论文发表在EuroCrypt 2023，论文链接见[eprint](https://eprint.iacr.org/2023/1035)
+ ***[BCD23] Pseudorandomness of Decoding, Revisited: Adapting OHCP to Code-Based Cryptography***
  + SD 的 search-to-decision reduction
  + 论文发表在AsiaCrypt 2023，论文链接见[eprint](https://eprint.iacr.org/2022/1751)
+ ***[ES24] Not Just Regular Decoding: Asymptotics and Improvements of Regular Syndrome Decoding Attacks***
  + 系统分析 RSD 的渐近与具体困难性
  + 论文发表在Crypto 2024，论文链接见[eprint](https://eprint.iacr.org/2023/1568)
+ ***[KL24] Reduce and Prange: Revisiting Prange’s ISD for Solving LPN/RSD over Large Fields***
  + 大域上的 LPN/RSD 安全性
  + 论文链接见[eprint](https://eprint.iacr.org/2024/276)
+ ***[RVV24] Indistinguishability Obfuscation from Bilinear Maps and LPN Variants***
  + 附录中有 Sparse LPN Cryptanalysis
  + 论文链接见[eprint](https://eprint.iacr.org/2024/856)
+ ***[DJ24]Lossy Cryptography from Code-Based Assumptions***
  + 对于Dense-Sparse LPN进行了密码学分析
  + 论文发表在Crypto 2024 and Joc 2025，论文链接见[arxiv](https://arxiv.org/pdf/2402.03633)
+ ***[LWYY24]The Hardness of LPN over Any Integer Ring and Field for PCG Applications***
  + 研究整数环和域上LPN-based PCG应用的安全性
  + 论文发表在EuroCrypt 2024，论文链接见[eprint](https://eprint.iacr.org/2022/712)
+ ***[WWY+25]A Hybrid Algorithm for the Regular Syndrome Decoding Problem***
  + 对Regular Syndrome Decoding问题的密码学分析
  + 论文发表在AsiaCrypt 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1284)
+ ***[LWY+25]AGB 2.0: Refined Algebraic Attack against Regular Syndrome Decoding for PCG Applications***
  + 对Regular Syndrome Decoding问题的密码学分析
  + 论文链接见[eprint](https://eprint.iacr.org.cn/2025/1476)
+ ***[BDHV25]Practical Cryptanalysis of Pseudorandom Correlation Generators Based on Quasi-abelian Syndrome Decoding***
  + 对于QA-SD的密码学分析
  + 论文发表在AsiaCrypt 2025，论文链接见[eprint](https://eprint.iacr.org/2025/892)
+ ***[Joux26]A Correlation Duet: Correlation Attacks on Correlation Generators***
  + 提出了针对QA-SD-based PCG的攻击
  + 论文发表在AsiaCrypt 2026，论文链接见[eprint](https://eprint.iacr.org/2026/1126)
+ ***[KKLL26] Regular Syndrome Decoding Is Easier Than Previously Estimated***
  + 论文进一步研究 RSD 的具体安全性，并重新评估 Ferret、Wolverine、Committed VOLE 等方案所使用的参数。
  + 论文链接见[eprint](https://eprint.iacr.org/2026/2563)






### 1.3 相关随机性阅读材料

这里列出一些专著和博士论文
+ ***Getting Started on Pseudorandom Correlation Generators***：伪随机相关生成器的博客，由[Geoffroy Couteau](https://geoffroycouteau.github.io)2025年10月撰写，链接见[pcg](https://geoffroycouteau.github.io/posts/pcg/)
+ ***[Cou26]An Introduction to Silent Secure Computation***：伪随机相关生成器的专著，由[Geoffroy Couteau](https://geoffroycouteau.github.io)撰写，链接见[HDR manuscript](https://geoffroycouteau.github.io/assets/pdf/hdr.pdf)，[book](https://link.springer.com/book/10.1007/978-3-032-07089-0)
+ ***[Bom23]Structured Codes for Cryptography: from Source of Hardness to Applications***，Maxime Bombar的博士论文，论文链接在[thesis pdf](https://maximebombar.fr/phd/bombar_phd.pdf)
+ ***[Mel24]Better, Faster, StrongerImproving Security, Efficiency, and Primitives for MPC***：Nikolas Melissaris的博士论文，论文链接在[thesis pdf](https://nikolasmelissaris.github.io/thesis/thesis.pdf)
+ ***[Duc24]Multiparty Computation from the Hardness of Coding Theory***：Clément Ducros的博士论文，论文链接在[thesis pdf](https://clement-ducros.github.io/_pages/thesisDucros.pdf)
+ ***[BUI25]Efficient Secure Computation from Correlated Pseudorandomness***：Dung Bui的博士论文，论文链接在[Dung Bui's thesis PDF](https://dungbui15.github.io/files/thesis.pdf)
+ ***[Sch25]New Tools for On-the-Fly Secure Computation***：Sacha Servan-Schreiber的博士论文，论文链接在[thesis pdf](https://sachaservanschreiber.com/papers/thesis.pdf)




</details>
