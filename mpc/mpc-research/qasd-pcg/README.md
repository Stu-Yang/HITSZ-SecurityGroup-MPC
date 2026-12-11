# 伪随机相关生成器PCG based on QA-SD

## 1. 伪随机相关生成器相关论文

### 1.1 相关论文

+ :triangular_flag_on_post:***[BCCD23]Correlated Pseudorandomness from the Hardness of Quasi-Abelian Decoding***
  + 首次提出quasi-abelian syndrome decoding problem (QA-SD)，并应用到PCG for OLE over \mathbb{F}_p, p > 3.
  + 论文发表在CRYPTO 2023，论文链接见[eprint](https://eprint.iacr.org/2023/845)
+ ***[BBC+24]FOLEAGE: F4OLE-Based Multi-party Computation for Boolean Circuits***
  + BCCD23的后续工作，基于F4 QA-SD-based PCG for OLE
  + 论文发表在AsiaCrypt 2024，论文链接见[eprint](https://eprint.iacr.org/2024/429)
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
+ :triangular_flag_on_post:***[LXYY25]Efficient Pseudorandom Correlation Generators for Any Finite Field***
  + 提出了第一个支持任意域的可编程PCG for OLE，基于QA-SD and Ring LPN
  + 论文发表在EuroCrypto 2025，论文链接见[eprint](https://eprint.iacr.org/2025/169)
+ :triangular_flag_on_post:***[LXYY25]Efficient Pseudorandom Correlation Generators over Z/p^kZ***
  + 提出了第一个可编程PCG for OLE over Z2k，基于QA-SD and Ring LPN
  + 论文发表在CRYPTO 2025，论文链接见[eprint](http://eprint.iacr.org.cn/2025/1223)
+ ***[LLX+26]Faster Pseudorandom Correlation Generators via Walsh-Hadamard Transform***
  + 提出了大域上的QA-SD-based PCG for VOLE and OLE，并利用walsh-hadamard transform优化，在附录提出了QA-SSD
  + 论文发表在CRYPTO 2026，论文链接见[eprint](https://eprint.iacr.org.cn/2026/196)
+ ***[BGH+26]Fast PCGs for Batch-Authenticated Multiplication Triples***
  + 基于QA-SD and QA-SSD构造了PCG for Batch-authenticated multiplication triples
  + 论文发表在CRYPTO 2026，论文链接见[Springer](https://link.springer.com/chapter/10.1007/978-3-032-35418-1_16)
+ ***[Joux26]A Correlation Duet: Correlation Attacks on Correlation Generators***
  + 提出了针对QA-SD-based PCG的攻击
  + 论文发表在AsiaCrypt 2026，论文链接见[eprint](https://eprint.iacr.org/2026/1126)
+ ***[LLX+26]Efficient Pseudorandom Correlation Generators over Binary Extension Fields and More***
  + 基于二元扩展域和Galois ring下的QA-SD问题，设计PCG for OT, VOLE, OLE correlations
  + 论文发表在AsiaCrypt 2026，论文链接见[eprint](https://eprint.iacr.org/2026/1940)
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


### 1.2 相关随机性阅读材料

这里列出一些专著和博士论文
+ ***Getting Started on Pseudorandom Correlation Generators***：伪随机相关生成器的博客，由[Geoffroy Couteau](https://geoffroycouteau.github.io)2025年10月撰写，链接见[pcg](https://geoffroycouteau.github.io/posts/pcg/)
+ ***[Cou26]An Introduction to Silent Secure Computation***：伪随机相关生成器的专著，由[Geoffroy Couteau](https://geoffroycouteau.github.io)撰写，链接见[HDR manuscript](https://geoffroycouteau.github.io/assets/pdf/hdr.pdf)，[book](https://link.springer.com/book/10.1007/978-3-032-07089-0)
+ ***[Bom23]Structured Codes for Cryptography: from Source of Hardness to Applications***，Maxime Bombar的博士论文，论文链接在[thesis pdf](https://maximebombar.fr/phd/bombar_phd.pdf)
+ ***[Mel24]Better, Faster, StrongerImproving Security, Efficiency, and Primitives for MPC***：Nikolas Melissaris的博士论文，论文链接在[thesis pdf](https://nikolasmelissaris.github.io/thesis/thesis.pdf)
+ ***[Duc24]Multiparty Computation from the Hardness of Coding Theory***：Clément Ducros的博士论文，论文链接在[thesis pdf](https://clement-ducros.github.io/_pages/thesisDucros.pdf)
+ ***[BUI25]Efficient Secure Computation from Correlated Pseudorandomness***：Dung Bui的博士论文，论文链接在[Dung Bui's thesis PDF](https://dungbui15.github.io/files/thesis.pdf)
+ ***[Sch25]New Tools for On-the-Fly Secure Computation***：Sacha Servan-Schreiber的博士论文，论文链接在[thesis pdf](https://sachaservanschreiber.com/papers/thesis.pdf)




</details>
