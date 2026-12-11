# 伪随机相关生成器PCG based on QA-SD

## 1. 伪随机相关生成器相关论文

### 1.1 相关论文

+ ***[BCG+20a]Efficient Pseudorandom Correlation Generators from Ring-LPN***
  + 基于不同变体的Ring-LPN（特别是splittable Ring-LPN）构造大域上的programmable PCG for OLE、authenticated multiplication triples和matrix product correlations；是BCCD23的直接技术前身。并非首次提出所有形式的Ring-LPN。
  + 论文发表在CRYPTO 2020，论文链接见[eprint](https://eprint.iacr.org/2022/1035)
+ ***[BCG+20b]Correlated Pseudorandom Functions from Variable-Density LPN***
  + 提出基于Variable-Density LPN (VDLPN)的PCF，并发展linear-test framework，为后续结构化LPN及QA-SD的安全性分析提供理论基础。
  + 论文发表在FOCS 2020，论文链接见[IEEE](https://doi.org/10.1109/FOCS46700.2020.00103)
+ ***[BCG+22]Correlated Pseudorandomness from Expand-Accumulate Codes***
  + 提出EA codes并用于高效PCG for OT/VOLE、PCF及circuit-dependent correlations；是与QA-SD-based VOLE及programmable PCF进行比较的重要基准。
  + 论文发表在CRYPTO 2022，论文链接见[eprint](https://eprint.iacr.org/2022/1014)
+ :triangular_flag_on_post:***[BCCD23]Correlated Pseudorandomness from the Hardness of Quasi-Abelian Decoding***
  + 首次提出quasi-abelian syndrome decoding (QA-SD)假设，推广QC-SD及特定Ring-LPN假设，构造任意有限域 $\mathbb{F}_q$（$q>2$）上的programmable PCG for OLE，并用于多方silent MPC；同时研究search-to-decision reduction及linear-test framework下的安全性。
  + 论文发表在CRYPTO 2023，论文链接见[eprint](https://eprint.iacr.org/2023/845)
+ ***[RRT23]Expand-Convolute Codes for Pseudorandom Correlation Generators from LPN***
  + 提出EC codes用于PCG for OT/VOLE，并重新评估EA codes及Silver codes的距离性质和安全性；对QA-SD-based PCG的距离分析和参数选择具有参考价值。
  + 论文发表在CRYPTO 2023，论文链接见[eprint](https://eprint.iacr.org/2023/882)
+ ***[BBC+24]FOLEAGE: F4OLE-Based Multi-party Computation for Boolean Circuits***
  + BCCD23的后续工作，优化 $\mathbb{F}_4$ 上的QA-SD-based programmable PCG for OLE，并将 $\mathbb{F}_4$ correlations转换为 $\mathbb{F}_2$ 上的Beaver triples，用于Boolean MPC。另对QA-SD的concrete security进行了分析（§6），包括folding及ISD，并修正了BCCD23部分参数的安全性估计；其原始参数后来受到BDHV25和Joux26的挑战。
  + 论文发表在ASIACRYPT 2024，论文链接见[eprint](https://eprint.iacr.org/2024/429)
+ ***[MMST25] Pseudorandom Correlation Generators for Multiparty Beaver Triples over $\mathbb{F}_2$***
  + 结合Sparse Primal LPN与Dual LPN构造 $\mathbb{F}_2$ 上的programmable PCG for OLE，并用于multiparty Beaver triples；无需QA-SD，通信量较小，但seed expansion仍有随内部LPN维度增长的计算和存储开销，并非准线性展开的替代方案。
  + 论文发表在ASIACRYPT 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1182)
+ ***[BCM+25] Fast Pseudorandom Correlation Functions from Sparse LPN***
  + 在random oracle model下基于Sparse LPN构造高效PCF，并分析Sparse LPN的concrete security及参数选择，包括LPN-friendly codes、距离性质和linear-test framework等相关问题；属于QA-SD-based PCG的替代技术路线和安全性分析参考。
  + 论文发表在ASIACRYPT 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1644)
+ ***[KPRR25] Stationary Syndrome Decoding for Improved PCGs***
  + 首次提出Stationary Syndrome Decoding (SSD)假设：多个SD实例共享允许产生噪声的位置集合（stationary support），但这些位置的系数独立均匀采样（可为0），且公开矩阵可独立采样。利用SSD摊销PCG中的噪声生成开销，应用于OT/VOLE，并讨论Ring-LPN-based Beaver triples；是QA-SSD的重要前置工作。
  + 论文发表在CRYPTO 2025，论文链接见[eprint](https://eprint.iacr.org/2025/295)
+ :triangular_flag_on_post:***[LXYY25a]Efficient Pseudorandom Correlation Generators for Any Finite Field***
  + 构造支持任意有限域（包括 $\mathbb{F}_2$）的programmable PCG for OLE，采用QA-SD或Ring-LPN及域扩展/转换技术；还讨论circuit-dependent preprocessing、matrix triples和string OT等应用。不同实例所依赖的假设及参数应分别分析。
  + 论文发表在EUROCRYPT 2025，论文链接见[eprint](https://eprint.iacr.org/2025/169)
+ :triangular_flag_on_post:***[LXYY25b]Efficient Pseudorandom Correlation Generators over $\mathbb{Z}/p^k\mathbb{Z}$***
  + 将programmable PCG扩展到整数模素数幂环 $\mathbb{Z}/p^k\mathbb{Z}$ 及Galois rings，基于相应的QA-SD/Ring-LPN变体；应用于SPDZ2k authenticated multiplication triples和多方silent MPC，而不只限于 $\mathbb{Z}/2^k\mathbb{Z}$。
  + 论文发表在CRYPTO 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1223)
+ ***[HRK25]Pseudorandom Correlation Functions from Ring-LWR***
  + 基于Ring-LWR和FHE构造通用两方PCF，可生成由算术电路描述的相关性，包括Beaver triples和matrix triples；属于不同于QA-SD的替代路线。
  + 论文发表在ASIACRYPT 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1637)
+ ***[LLX+26a]Faster Pseudorandom Correlation Generators via Walsh-Hadamard Transform***
  + 利用Walsh-Hadamard Transform (WHT)优化大素数域上的QA-SD-based PCG for OLE及VOLE，使变换阶段主要使用加减法而非乘法，并适用于不具备传统FFT友好结构的素数域；另在附录讨论QA-SSD。
  + 论文发表在CRYPTO 2026，论文链接见[eprint](https://eprint.iacr.org/2026/196)
+ ***[BGH+26]Fast PCGs for Batch-Authenticated Multiplication Triples***
  + 基于LPN类假设（包括QA-SD及其stationary变体）构造高效PCG for batch-authenticated multiplication triples (BAMT)，使seed size和seed generation time均可随输出规模次线性增长，并降低相较传统authenticated multiplication triples的相关性冗余。
  + 论文发表在CRYPTO 2026，论文链接见[Springer](https://link.springer.com/chapter/10.1007/978-3-032-35418-1_16)
+ ***[LLX+26b]Efficient Pseudorandom Correlation Generators over Binary Extension Fields and More***
  + 利用QA codes及相应QA-SD假设构造二元扩展域 $\mathbb{F}_{2^k}$ 上的高效PCG，重点优化VOLE并涉及OT/OLE；进一步给出Galois rings上的(V)OLE构造及QA codes的快速编码算法。
  + 论文发表在ASIACRYPT 2026，论文链接见[eprint](https://eprint.iacr.org/2026/1940)
+ ***[LLX+26c] More Efficient SNARKs via Quasi-Abelian Codes: Faster, Smaller, and Field-Agnostic***
  + 研究群代数 $\mathbb{F}_p[\mathbb{Z}_2^n]$ 上rank-1、index-c随机QA codes的具体最小距离界及快速编码，并应用于SNARK；为大素数域QA-SD的距离及linear-test安全性分析提供工具，但并未直接证明QA-SD假设的计算困难性。
  + 论文链接见[eprint](https://eprint.iacr.org/2026/939)
+ ***[HR26] Pseudorandom Correlation Functions for Multiparty Beaver Triples from Sparse LPN***
  + 基于MMST25的PCG和BCM+25的递归思想，从Sparse LPN构造任意有限域上的programmable OLE PCF，进而支持multiparty degree-two correlations及两方authenticated degree-two correlations；不依赖QA-SD。
  + 论文发表在ASIACRYPT 2026，论文链接见[eprint](https://eprint.iacr.org/2025/2002)
+ ***[DS26]Efficient Pseudorandom Correlation Functions for Programmable OLE***
  + 结合EA codes和Sparse LPN构造非对称programmable OLE PCF，改善已有EA-based及recursive Sparse LPN-based PCF的seed size和evaluation cost；为HR26的直接竞争性工作。
  + 论文发表在ASIACRYPT 2026，论文链接见[Springer](https://link.springer.com/chapter/10.1007/978-3-032-45166-8_3)
+ ***[CC26]On Threshold Signatures from MPC-in-the-Head***
  + 研究MPC-in-the-head签名的threshold化，并讨论QA-SD-based PCG用于预处理及BDHV25对参数安全性的影响；是QA-SD-based PCG的相关应用，而非新的QA-SD构造。
  + 论文发表在IACR Communications in Cryptology 2026，论文链接见[eprint](https://eprint.iacr.org/2024/1897)，[CiC](https://doi.org/10.62056/aesgyu7sf)
+ ***[BCMM26]Pseudorandom Correlation Generators for Matrix Triples***
  + 提出两种PCG for matrix triples，分别基于QA-SD和Weyl-Pauli twisted group algebra上的twisted QA-SD；种子大小对矩阵维度及triples数量均为polylogarithmic，第二种构造的展开效率接近明文矩阵乘法。
  + 目前为预印本，论文链接见[eprint](https://eprint.iacr.org/2026/2298)
+ ***[BDW26]Concrete Minimum Distance Bounds of Accumulate Codes over any Fixed Finite Field***
  + 研究固定有限域（$q>2$）上RA、RAA、EA codes的具体最小距离界，给出适用于有限参数的失败概率上界；可作为QA codes与其他LPN-friendly codes的距离分析及比较参考。
  + 目前为预印本，论文链接见[eprint](https://eprint.iacr.org/2026/2712)
+ ***[BEWW26]Field Switching in Learning Parity with Noise***
  + 提出field switching工具，建立同特征有限域之间的LPN安全性归约及扩展域上的search-to-decision reduction（在相应条件下）；还研究(singleton) stationary LPN、Galois rings上的LPN以及QA-SD的归约。对理解QA-SSD及不同域/环上的QA-SD假设尤为重要。
  + 论文发表在TCC 2026，论文链接见[Springer](https://link.springer.com/chapter/10.1007/978-3-032-43588-0_14)
+ ***[Has26]HatTrick: Efficient Dishonest-Majority MPC with Half-Authenticated Triples***
  + 提出基于QA-SD的programmable PCG for half-authenticated tensor products，支持任意有限域或Galois rings上的恶意安全MPC；结合stationary noise思想及高效的maliciously secure key generation。
  + 目前为预印本，论文链接见[eprint](https://eprint.iacr.org/2026/3136)
+ ***[WWW26]On the NP-Completeness of Worst-Case (2,1)-Quasi-Cyclic Syndrome Decoding***
  + 证明二元域上worst-case (2,1)-QCSD在低权重区间（$w<\sqrt{n}$）的NP-completeness，并扩展到prime block lengths及固定(a,b)-QCSD。QCSD是QA-SD的结构特例，但该worst-case结果不直接推出PCG所需的average-case decisional QA-SD假设。
  + 目前为预印本，论文链接见[eprint](https://eprint.iacr.org/2026/3059)
+ ***[JCGB26]MatNova: Asymptotically Efficient Matrix Triple PCGs with GPU Acceleration***
  + 提出PCG for matrix triples，基于QA-DSSD变体
  + 目前为预印本，论文链接见[eprint](https://eprint.iacr.org/2026/3233)




### 1.2 密码分析文章

+ ***[GZ08]Asymptotic Improvement of the Gilbert-Varshamov Bound for Linear Codes***
  + 研究随机二元double-circulant codes的渐近最小距离，证明特定码族可达到改进的GV bound；是结构化随机码距离研究的基础文献。
  + 论文发表在IEEE Transactions on Information Theory 2008，论文链接见[arxiv](https://arxiv.org/abs/0708.4164)
+ ***[FL15]Thresholds of Random Quasi-Abelian Codes***
  + 证明固定coindex、固定rate而index趋于无穷时，随机QA codes的相对最小距离具有GV-bound阈值性质；注意该渐近区间不同于部分PCG采用的固定index、增大群规模的区间。
  + 论文发表在IEEE Transactions on Information Theory 2015，论文链接见[arxiv](https://arxiv.org/abs/1306.5377)
+ ***[BGS+22] The Concatenated Structure of Quasi-Abelian Codes***
  + 给出QA codes的concatenated decomposition，并证明其与Chinese remainder decomposition的等价性，进而得到一般最小距离界；属于编码理论基础，并非直接密码分析。
  + 论文发表在Designs, Codes and Cryptography, 2022，论文链接见[arxiv](https://arxiv.org/abs/1807.01246)
+ ***[BØ23] A New Algebraic Approach to the Regular Syndrome Decoding Problem and Implications for PCG Constructions***
  + 给出利用regular noise结构的RSD代数密码分析及具体参数评估，是后续RSD algebraic/hybrid analyses的基础工作。
  + 论文发表在EUROCRYPT 2023，论文链接见[eprint](https://eprint.iacr.org/2023/176)
+ ***[CCJ23] Short Signatures from Regular Syndrome Decoding in the Head***
  + 基于二元RSD假设构造MPC-in-the-head签名，并系统回顾RSD的已知密码分析；不是QA-SD直接密码分析。
  + 论文发表在EUROCRYPT 2023，论文链接见[eprint](https://eprint.iacr.org/2023/1035)
+ ***[BCD23] Pseudorandomness of Decoding, Revisited: Adapting OHCP to Code-Based Cryptography***
  + 基于OHCP的思想提出OCP/OHSP框架，给出一般SD的worst-case to average-case search-to-decision reduction，并讨论结构化码归约的困难；并未证明一般结构化SD的search-to-decision reduction。
  + 论文发表在ASIACRYPT 2023，论文链接见[eprint](https://eprint.iacr.org/2022/1751)
+ ***[DFP23]Decoding Quasi-Cyclic codes is NP-complete***
  + 研究QC code decoding的worst-case复杂性，证明其search problem为NP-hard、相应decision problem为NP-complete；是WWW26进一步研究固定块数QCSD的相关前置工作。该结果不能直接推出average-case QA-SD困难性。
  + 论文链接见[eprint](https://eprint.iacr.org/2023/1064)
+ ***[ES24] Not Just Regular Decoding: Asymptotics and Improvements of Regular Syndrome Decoding Attacks***
  + 系统研究RSD的渐近困难性、可多项式时间求解的参数区间以及改进的具体安全性分析。
  + 论文发表在CRYPTO 2024，论文链接见[eprint](https://eprint.iacr.org/2023/1568)
+ ***[KL24] Reduce and Prange: Revisiting Prange’s ISD for Solving LPN/RSD over Large Fields***
  + 改进Prange/ISD在大有限域SD及regular-noise SD上的具体安全性估计；为大域LPN/PCG参数选择提供参考。
  + 论文链接见[eprint](https://eprint.iacr.org/2024/276)
+ ***[RVV24] Indistinguishability Obfuscation from Bilinear Maps and LPN Variants***
  + 基于双线性映射、Large-field LPN与Sparse LPN构造iO；附录中的Sparse LPN安全性分析可作为PCG参数研究参考。
  + 论文发表在TCC 2024，论文链接见[eprint](https://eprint.iacr.org/2024/856)
+ ***[DJ24]Lossy Cryptography from Code-Based Assumptions***
  + 提出Dense-Sparse LPN假设，研究其复杂性基础及安全性，并构造lossy trapdoor functions等原语；不是专门针对QA-SD的密码分析。
  + 论文发表在CRYPTO 2024，扩展版发表于Journal of Cryptology 2025，论文链接见[arxiv](https://arxiv.org/abs/2402.03633)，[JoC](https://doi.org/10.1007/s00145-025-09553-6)
+ ***[LWYY24]The Hardness of LPN over Any Integer Ring and Field for PCG Applications***
  + 系统研究PCG应用中有限域及整数环上低噪声LPN的具体安全性，包括exact-to-regular noise reduction、整数环与有限域的安全性差异、search-to-decision reduction，并提供LPN安全性估计工具。
  + 论文发表在EUROCRYPT 2024，论文链接见[eprint](https://eprint.iacr.org/2022/712)
+ ***[WWY+25]A Hybrid Algorithm for the Regular Syndrome Decoding Problem***
  + 结合ISD与代数方法研究RSD的hybrid analysis，重新评估二元域、大域及Ferret、Wolverine等方案的具体参数。
  + 论文发表在ASIACRYPT 2025，论文链接见[eprint](https://eprint.iacr.org/2025/1284)
+ ***[LWY+25]AGB 2.0: Refined Algebraic Attack against Regular Syndrome Decoding for PCG Applications***
  + 改进RSD的AGB代数分析并重新评估PCG相关参数，是BØ23和后续RSD安全性研究的重要延续。
  + 论文链接见[eprint](https://eprint.iacr.org/2025/1476)
+ ***[BDHV25]Practical Cryptanalysis of Pseudorandom Correlation Generators Based on Quasi-abelian Syndrome Decoding***
  + 针对小域QA-SD给出基于sparse multivariate polynomial interpolation与compressed sensing的具体密码分析，表明BCCD23、FOLEAGE及LXYY25a中的部分原始参数不能达到预期安全性；不代表全部QA-SD实例均不安全。
  + 论文发表在ASIACRYPT 2025，论文链接见[eprint](https://eprint.iacr.org/2025/892)
+ ***[Joux26]A Correlation Duet: Correlation Attacks on Correlation Generators***
  + 提出针对小域QA-SD-based PCG的correlation-based cryptanalysis，相比BDHV25进一步改善分析效率，并指出包括FOLEAGE在内的若干方案需要重新评估参数。
  + 论文发表在ASIACRYPT 2026，论文链接见[eprint](https://eprint.iacr.org/2026/1126)
+ ***[LMZ26]Hardness and Algorithms for Batch LPN under Dependent Noise***
  + 研究具有相关噪声分布的Batch LPN，建立与标准LPN的安全性归约并分析其困难性边界；可作为SSD/QA-SSD中dependent noise的理论参考，但Batch LPN的模型与stationary SD不同，结论不能直接套用。
  + 论文发表在TCC 2026，论文链接见[eprint](https://eprint.iacr.org/2025/2164)
+ ***[KKLL26] Regular Syndrome Decoding Is Easier Than Previously Estimated***
  + 进一步研究RSD的具体安全性，改进hybrid algebraic analysis并重新评估Ferret、Wolverine、Committed VOLE及其他PCG的参数；其结果针对RSD，不应未经分析直接套用至QA-SD。
  + 目前为预印本，论文链接见[eprint](https://eprint.iacr.org/2026/2563)


### 1.3 相关随机性阅读材料

这里列出一些专著和博士论文
+ ***Getting Started on Pseudorandom Correlation Generators***：伪随机相关生成器的博客，由[Geoffroy Couteau](https://geoffroycouteau.github.io)2025年10月撰写，链接见[pcg](https://geoffroycouteau.github.io/posts/pcg/)
+ ***[Cou26]An Introduction to Silent Secure Computation***：伪随机相关生成器的专著，由[Geoffroy Couteau](https://geoffroycouteau.github.io)撰写，链接见[HDR manuscript](https://geoffroycouteau.github.io/assets/pdf/hdr.pdf)，[book](https://link.springer.com/book/10.1007/978-3-032-07089-0)
+ ***[Bom23]Structured Codes for Cryptography: from Source of Hardness to Applications***，Maxime Bombar的博士论文，论文链接在[thesis pdf](https://maximebombar.fr/phd/bombar_phd.pdf)
+ ***[Mel25]Better, Faster, Stronger: Improving Security, Efficiency, and Primitives for MPC***：Nikolas Melissaris的博士论文，论文链接在[thesis pdf](https://nikolasmelissaris.github.io/thesis/thesis.pdf)
+ ***[Duc24]Multiparty Computation from the Hardness of Coding Theory***：Clément Ducros的博士论文，论文链接在[thesis pdf](https://clement-ducros.github.io/_pages/thesisDucros.pdf)
+ ***[Bui25]Efficient Secure Computation from Correlated Pseudorandomness***：Dung Bui的博士论文，论文链接在[Dung Bui's thesis PDF](https://dungbui15.github.io/files/thesis.pdf)
+ ***[Sch25]New Tools for On-the-Fly Secure Computation***：Sacha Servan-Schreiber的博士论文，论文链接在[thesis pdf](https://sachaservanschreiber.com/papers/thesis.pdf)


### 1.4 其他相关论文
+ [Block-Accumulate Codes: Accelerated Linear Codes for PCGs and ZK](https://eprint.iacr.org/2025/1828?utm_source=chatgpt.com)
+ [Fully Distributed Multi-Point Functions for PCGs and Beyond](https://eprint.iacr.org/2025/2294)
+ [Instantiating the Hash-then-evaluate paradigm: Strengthening PRFs, PCFs, and OPRFs](https://doi.org/10.1007/s12095-025-00825-3)
