---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 26 条内容中筛选出 17 条重要资讯。

---

1. [OpenAI 发布 abc 猜想的 Lean 形式化证明，并附带扩展黎曼猜想的证明](#item-1) ⭐️ 10.0/10
2. [GPU 图像匹配在阿尔茨海默病论文中发现重复使用的图片](#item-2) ⭐️ 8.0/10
3. [联发科 AP 驱动：WPA2/WPA3 认证绕过、SAE 密钥恢复、预认证 DoS 等](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 用 meteorjson 替换 orjson，修复严重漏洞](#item-4) ⭐️ 8.0/10
5. [Hacker News 发起年度提问：你对什么感到乐观？](#item-5) ⭐️ 7.0/10
6. [MIT 扩展黎曼假设页面引发 AI 数学证明讨论](#item-6) ⭐️ 7.0/10
7. [一种通过编译期检查实现内存安全的 C/C++ 方言被提出](#item-7) ⭐️ 7.0/10
8. [利用电磁故障注入绕过保护，提取博世智能家居设备固件](#item-8) ⭐️ 7.0/10
9. [TableTop-Beamer 将氛围投影映射到实体桌游上](#item-9) ⭐️ 7.0/10
10. [数据可视化揭示白色圣诞节正在消失](#item-10) ⭐️ 6.0/10
11. [微软 Edge 简化 PWA 安装，苹果依旧抗拒](#item-11) ⭐️ 6.0/10
12. [全新 datasette-auth-atproto 插件为 Datasette 带来「用 Bluesky 登录」功能](#item-12) ⭐️ 6.0/10
13. [Anthropic 数学家称借 Claude 完成黎曼猜想的 Lean 形式化证明](#item-13) ⭐️ 6.0/10
14. [印度拟自明年 1 月 1 日起要求 WhatsApp 等通讯应用绑定 SIM 卡方可注册新账号](#item-14) ⭐️ 6.0/10
15. [Tracebit 实验：游戏干扰使 AI 攻击代理完成目标减少 21%](#item-15) ⭐️ 6.0/10
16. [HarmonyOS PC 有限开放侧载，仅限 DeveloperID 证书签名应用](#item-16) ⭐️ 6.0/10
17. [用户称 Antigravity 命令行工具在 FreeBSD 上每分钟产生数 GB 日志](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 abc 猜想的 Lean 形式化证明，并附带扩展黎曼猜想的证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 发布了题为《The abc conjecture》的预印本以及配套的大规模 Lean 形式化工程，而其 Lean 代码同时还证明了经典黎曼猜想与广义（扩展）黎曼猜想。据社区拆解，除去 mathlib 之外的形式化代码约 10 万行 Lean，其中约 2.7 万行属于 abc 部分，约 7 万行属于 Transcendence 部分。 abc 猜想是数论中最具影响力的未解难题之一，而一个由机器辅助完成、并经过完整形式化验证的证明——还与扩展黎曼猜想的证明出现在同一批次中——将对“AI 用于数学”和形式化验证两个领域产生范式性的冲击。这也表明 AI 实验室如今是直接在著名数学未解问题上展开竞赛，而不只是在基准测试上比拼。 约 10 万行这一数字并不包含 mathlib，即此类工程所依赖的 Lean 共享数学库，因此实际的依赖规模远大于这个表面行数。社区还提到 2026 年 12 月 7 日的一则说明：Levent Alpöge 与一位同事通过共享 Lean 形式化的问题陈述，借助 Claude 在其中部分问题（family 383 与 family 384）上取得了结果；OpenAI 则表示自己的方法揭示了数论与张量的欧几里得几何之间的联系。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想讨论的是最简单的等式：对互素的正整数 a + b = c，它预言 c 很少会远大于 a、b、c 三者不同素因子之积（即根数 radical）；它的威力在于可以推出数论中许多其他结论。（经典）黎曼猜想断言黎曼 zeta 函数的非平凡零点全部位于临界线上，而扩展黎曼猜想把这一断言推广到代数数域的 Dedekind zeta 函数，对阿贝尔扩张而言这些函数可分解为 Dirichlet L 函数的乘积。Lean 是一个用于形式化验证的交互式证明助手：证明以代码形式书写并由机器检验，mathlib 则是其社区数学库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>
<li><a href="https://leandojo.org/">AI-Driven Formal Theorem Proving in the Lean Ecosystem</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍感到震惊，有人指出这意味着在大约三周内出现了两个彼此独立的黎曼猜想证明，因为 Alpöge 此前的 GRH 结果看起来与本次证明相互独立。也有人质疑 Alpöge 为何只预告已解决却不发布结果，认为这有些草率，等于邀请其他实验室抢先冲线；还有评论者强调这一批次同时涵盖了 Schanuel 猜想。

**标签**: `#mathematics`, `#number-theory`, `#formal-verification`, `#lean`, `#ai-for-math`

---

<a id="item-2"></a>
## [GPU 图像匹配在阿尔茨海默病论文中发现重复使用的图片](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 搭建了一套基于 GPU 的图像匹配流程，把同一研究者不同论文中的每一个图像区域与其他所有图像区域逐一比对，并可容忍裁剪、缩放、旋转、镜像、重新着色和对比度反转，最终在多位知名阿尔茨海默病研究者的论文中发现了重复使用的图片区域。整个调查成本不到 100 美元，在一块 GPU 上只花了几天的计算时间。 这说明对已发表论文图片进行全文献规模的系统性取证审查，如今便宜到一个人就能完成，从而把压力转移到期刊和出版商身上——它们迄今只是零星地、或在投稿环节才做这类检查。由于此次调查针对的是知名阿尔茨海默病研究者，这些发现在很大程度上会卷入关于淀粉样蛋白假说可信度及其对科研经费和药物研发影响的长期争论。 匹配范围被限定在每位作者自己的论文之内，而不是对整个文献做全对全比较，因此跨作者的重复使用无法被发现；评论者还指出，被撤稿的论文往往丢失了图片文件，而许多 NIH 作者手稿从来没有图片文件，这限制了该方法可扩展的程度。此外，这份报告被定位为一次低成本的可行性演示，而非经过同行评审的审查，因此被标记的重复图片只是值得进一步核查的候选对象，并不等同于已证实的学术不端。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 不当的图片重复指的是同一张图或图中局部在一篇论文内部、或跨论文多次出现，却对应着不同的实验；由于生物医学图表在视觉上常常高度相似，靠人眼在大规模文献中很难发现。GPU 加速的图像匹配使得成批比较海量图像对变得可行，能够在几何变换和色彩变换下寻找相同或近乎相同的像素。像 Proofig AI 这样的商业工具已经向出版商提供重复检测服务，而此次的重点在于：一次同等规模的扫描可以由个人独立完成，且成本极低。阿尔茨海默病研究是一个格外敏感的领域，因为此前多起备受关注的图片操纵与造假事件（如讨论中提到的 Masliah 事件）动摇了人们对若干有影响力的淀粉样蛋白研究的信心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ar5iv.labs.arxiv.org/html/2102.01874">Learning to identify image manipulations in scientific publications</a></li>
<li><a href="https://www.proofig.com/duplication-and-reuse-detection-safeguarding-scientific-integrity-with-duplicate-image-finder">Duplication and Reuse Detection : Preserving Scientific Integrity with...</a></li>
<li><a href="https://jetir.org/papers/JETIR2604695.pdf">Multi-model framework for</a></li>

</ul>
</details>

**社区讨论**: 该领域的一位研究者（pcrh）认为，报告中的 0.1% 造假率显然是被低估的——并非所有造假都涉及图片重复，而且被检查的只是知名研究者——但他同时强调这并非“灾难性”水平，并指出淀粉样蛋白相关实验最常被牵连，这一点并不令人意外。其他人建议把该方法扩展到覆盖整个文献的全对全图片比对，并指出被撤稿论文和 NIH 手稿缺少图片文件等现实障碍。还有评论者批评文章那种 AI 辅助生成的文风，也有人质问：既然成本不到 100 美元、在一块 GPU 上只需几天，为什么期刊不在每篇投稿上都跑一遍？

**标签**: `#research-integrity`, `#scientific-fraud`, `#image-forensics`, `#alzheimers-research`, `#gpu-computing`

---

<a id="item-3"></a>
## [联发科 AP 驱动：WPA2/WPA3 认证绕过、SAE 密钥恢复、预认证 DoS 等](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

一款广泛部署的联发科 Wi-Fi AP 驱动存在预认证漏洞，可导致 WPA2/WPA3 认证绕过、SAE 密钥恢复和拒绝服务，并引发对类似博通及旧版 WPS 漏洞的讨论。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**标签**: `#security`, `#wifi`, `#vulnerabilities`, `#mediatek`, `#embedded-networking`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 用 meteorjson 替换 orjson，修复严重漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 2026 年 12 月 11 日发布 2026.12.2 版本，这是一次关键安全更新，把 JSON 库从 orjson 换成 meteorjson——后者是 Trail of Bits 的分支版本，包含了针对尚未修复的严重漏洞的修补。这些漏洞由 Trail of Bits 于 12 月 10 日披露，可在序列化不可信数据时导致任意代码执行，并能让攻击者篡改应用解析不可信 JSON 后读到的内容。 由于 orjson 位于 Home Assistant 请求处理路径的底层，据称该漏洞可让远程攻击者绕过身份认证，进而触达整个智能家居系统——包括灯光、门锁、摄像头和警报器。orjson 在 Python 生态中月均下载量约 2.38 亿次，因此同样这些未修复漏洞还影响大量尚无对应修补方案的其他项目。 使用 2026.12.1 或更早版本的用户应立即升级，Nabu Casa 已对旧版本切断了 Link 远程访问功能，因此要保留远程连接就必须更新。需要注意，此次修复是替换依赖库而非在上游修补 orjson；还有用户报告称，在 Docker 配合外部配置目录的环境下从 2026.9 升级后，所有设备名称全部丢失，这属于发布说明可能未覆盖的迁移场景。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: orjson 是一个用 Rust 实现的高速 Python JSON 库，凡是对解析速度有要求的场景都广泛使用它，Home Assistant 也不例外——其 REST API、WebSocket 消息和各集成都会频繁处理 JSON。JSON 库属于安全敏感面：一旦攻击者能提供精心构造的输入，解析或序列化中的缺陷就可能从程序崩溃升级为执行任意代码，或悄悄改写应用收到的数据。Trail of Bits 发布了安全公告并提供了修补后的分支 meteorjson，因为上游 orjson 尚未有新版本解决这些问题；此外 orjson 还有一个已知问题 CVE-2025-67221，涉及深度嵌套 JSON 解析时无限制递归导致的拒绝服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://alerts.home-assistant.io/alerts/orjson/">Update Home Assistant Core to address orjson vulnerabilities</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**社区讨论**: 社区对升级体验总体评价积极——有评论者称 Home Assistant 可能是自己用过最容易升级的软件，赞赏一键备份加更新的流程以及附带的发布说明链接。也有人提出了实际注意事项：一位仅通过 WireGuard 暴露实例的用户认为自己本来就基本安全；有人警告在 Docker 环境下从 2026.9 升级后所有设备名称丢失；还有人给出了相关延伸阅读，包括 Hacker News 上关于 orjson 底层漏洞的讨论帖，以及 Nabu Casa 另一则远程访问安全公告。

**标签**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

<a id="item-5"></a>
## [Hacker News 发起年度提问：你对什么感到乐观？](https://news.ycombinator.com/item?id=50872798) ⭐️ 7.0/10

一位 Hacker News 用户发起了他所称的“Edge.org 风格”年度提问系列，向社区提问“你对什么感到乐观？”。该帖吸引了大量实质性回答，涉及本地 AI、对 AI 生成内容的文化反弹、癌症治疗进展、乌克兰局势以及廉价可再生能源。 这条帖子是了解技术圈人士当前认为哪些领域有真实进展（而非炒作）的一个有用切片，也说明乐观情绪分布在个人计算硬件、医学、地缘政治和能源等截然不同的领域，而非集中于某一项技术。对于关注开发者社区情绪的人来说，它提供了一种质性视角，可以平衡当下更常见的 AI 悲观论调。 最具体的说法来自本地 AI 用户：一位评论者称 Qwen4 现在能在其设备上以每秒 40 多个 token、50 万上下文运行，而几个月前他还需要把两台笔记本通过 Llama.cpp RPC 连起来凑出 14GB 显存。其他人的乐观则更偏定性——比如类似“工艺美术运动”式的对 AI 内容工厂的远离，或光伏与电池成本下降带来的地缘政治权力转移——而不是引用基准数据。

hackernews · joddystreet · 12月13日 04:16

**背景**: Edge.org 由文学经纪人和编辑 John Brockman 创立，自 1990 年代末起每年提出一个“年度问题”，向大量科学家和思想者征集短文并结集发布，这一系列已成为思想风向的知名标志。这条 HN 帖子试图把该形式复制为社区讨论帖。其中一些回答依赖圈外人未必熟悉的背景：本地 AI 指的是在自己的硬件上运行开放权重语言模型，而不是通过云端 API；而“Llama.cpp RPC”则是一种跨机器把 GPU 资源聚合起来以容纳更大模型的方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.edge.org/news/john-brockman-the-edge-annual-question-0">John Brockman : The Edge Annual Question | Edge . org</a></li>
<li><a href="https://www.edge.org/">Edge . org</a></li>

</ul>
</details>

**社区讨论**: 评论者总体积极，但各自的立足点不同：本地模型已足以在游戏本上运行；有人预测当 AI 内容淹没网络后，人们会渴望真实的人类怪癖与个性；血液癌症治疗的进展快于预期（其中一位评论者表示不知如何才能参与到相关试验中）；希望乌克兰战争能以可接受的条件结束；以及光伏和电池成本骤降削弱石油国家的影响力。整体基调务实而非乌托邦，乐观情绪都挂在具体的个人经历或可衡量的进展上。

**标签**: `#Hacker News`, `#community discussion`, `#AI`, `#technology optimism`, `#society`

---

<a id="item-6"></a>
## [MIT 扩展黎曼假设页面引发 AI 数学证明讨论](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

MIT 托管的一个解释扩展黎曼假设的长期页面被提交到 Hacker News，并引发了关于 AI 辅助定理证明、机器生成证明的价值以及共享数学知识库的实质性讨论。 这场讨论反映了数学界正更广泛地转向 Lean 等证明助手和 AI 生成证明，并引发了对证明如何被验证、理解和信任的疑问。扩展黎曼假设本身仍是一个核心未解问题，其解决将对数论产生广泛影响。 扩展黎曼假设将黎曼假设推广到数域的 Dedekind zeta 函数，因此比标准黎曼假设更强，并与广义黎曼假设相关。评论者还指出，一份摘要中包含五个“sorry”占位符——这是 Lean 中表示未证明目标的标记——并讨论了跨多个内核进行验证是否能提高可信度。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**背景**: 黎曼假设猜想黎曼 zeta 函数的所有非平凡零点都位于实部为 1/2 的临界线上。扩展黎曼假设则对与数域相关的 Dedekind zeta 函数提出同样的猜想。近年来，Lean 等证明助手以及 Mathlib 等库已成为形式化验证数学证明（包括 AI 辅助生成的证明）的核心工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.itechguides.com/best-ai-tools-for-writing-and-verifying-mathematical-proofs/">Best AI Tools for Mathematical Proofs : Lean, Claude, Coq and More</a></li>

</ul>
</details>

**社区讨论**: 评论者将“vibe-mathing”比作 AI 代码生成早期常常结构别扭的阶段，并有人预计机器证明会随着时间推移变得更易读。另一些人质疑 AI 对长期未解定理的证明是否能像人类证明那样带来多层次的理解，还有几人呼吁建立共享基础或类似 Mathlib 的公共知识库；一位评论者还把“sorry”占位符视为验证方面的隐患。

**标签**: `#mathematics`, `#Riemann hypothesis`, `#number theory`, `#AI-assisted proofs`, `#Hacker News`

---

<a id="item-7"></a>
## [一种通过编译期检查实现内存安全的 C/C++ 方言被提出](https://safe-c-project.github.io/) ⭐️ 7.0/10

一个名为 "Safe C++" 的新项目站点提出了一种 C 与 C++ 的内存安全方言，完全依靠编译期检查而非运行时插桩来保证安全。该设计将所有可变长度数据放入 std::vector，把内置数组限制为长度在编译期已知的情形，并用 "视图"（views，相当于 Rust 中的切片）来提供对数据的借用访问。 C 和 C++ 中的内存安全缺陷一直是系统软件安全漏洞的最大来源之一，而该项目试图在不强迫团队放弃既有代码库或工具链的前提下解决这一问题。如果这一方案被证明可行，它将为海量的遗留 C/C++ 代码提供一条渐进式迁移路径，其门槛远低于用 Rust 全部重写。 该方案依托 C++23 的特性，使 Rust 风格的惯用法能够在 C++ 中表达，但从项目站点上看不出通过视图进行的借用究竟是如何被检查的，因为 C++ 没有与 Rust 等价的生命周期参数和移动语义。遗留代码需要进行大量改造，不过作者认为其中很大一部分可以自动化完成。

hackernews · rurban · 12月13日 05:21 · [社区讨论](https://news.ycombinator.com/item?id=50873078)

**背景**: Rust 在内存安全上的核心创新是借用检查器（borrow checker），它通过生命周期和所有权规则静态地确保引用不会比其指向的数据存活更久，且可变访问与共享访问不会重叠。C 和 C++ 没有这样的系统，因此诸如 GCC 长期存在的 `access` 属性或 Apple 近期的边界检查工作，只能提供部分的编译期或运行时检查。另一个有代表性的替代方案是 Fil-C：一个基于 LLVM 构建的内存安全 C/C++ 实现，它使用 128 位的 "MonoCaps" 指针，在保持源码兼容的同时将内存安全违规转化为运行时 panic。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fil-c.org/">Fil - C</a></li>
<li><a href="https://docs.rs/crate/rusty-cpp/latest">rusty -cpp 0.1.1 - Docs.rs</a></li>
<li><a href="https://verdagon.dev/blog/valen-group-borrowing">Valen's Memory Safety : A New Kind of Borrow Checking</a></li>

</ul>
</details>

**社区讨论**: 这条拥有 179 条评论的 Hacker News 讨论热烈但充满质疑：有人追问，在没有生命周期和移动语义的情况下，该方言如何能做到和 Rust 一样安全；也有人主张大家应当转而贡献给 Fil-C，因为 Filip Pizlo 已经完成了业界此前无人做到的许多事情。支持者则聚焦于互操作性，指出能够轻松地把不安全的遗留代码与受检查的新代码混用，避免了维护 Rust 绑定和两套工具链这一 "不可行" 的负担；一位长期研究 C 安全的评论者还指出，像 GCC 的 `access` 属性这类既有安全特性很少被使用，因此很难有理由去扩展它们。

**标签**: `#memory-safety`, `#c++`, `#c`, `#compilers`, `#rust`

---

<a id="item-8"></a>
## [利用电磁故障注入绕过保护，提取博世智能家居设备固件](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 7.0/10

安全研究员 veganmosfet 在 GitHub 上发布了一份实操型技术写作（仓库 vegantransistor/BoschSmartHome，文件 P2/README.md），记录了拆开博世智能家居 Rolladensteuerung I 卷帘控制器、在两块 PCB 之一上识别出主控芯片 Silicon Labs EFM32（代号 Gecko），并通过电磁故障注入（EMFI）绕过芯片保护、导出固件的全过程。这不是停留在实验室里的论文，而是一份面向实践者的分步指南，展示一台消费级智能家居设备如何被相对易得的硬件攻击手段攻破。 电磁故障注入过去基本局限于学术实验室和专业渗透测试公司，而一份针对市售消费级设备、可复现的拆解加故障注入指南，说明低成本硬件破解的门槛已经降到了什么程度。这对把调试锁定（debug lock）和读出保护熔丝当作主要防线的 IoT 厂商意义重大，也关系到希望审计或维修自有设备的用户与研究者。 目标设备是博世智能家居的 Rolladensteuerung I 卷帘控制器，其两块 PCB 上搭载 Silicon Labs EFM32 Gecko 微控制器；攻击原理是在精确时刻注入电磁脉冲，制造瞬态故障，使芯片跳过或破坏实施调试／读出保护的那段代码路径。该方法需要物理接触设备、精确摆放线圈并调校脉冲时序，作者还推荐了一篇针对西门子设备的同类技术文章（itmeetsot.eu）供进一步参考。

hackernews · flotwig · 12月13日 04:34 · [社区讨论](https://news.ycombinator.com/item?id=50872883)

**背景**: 故障注入（fault injection）是一类硬件攻击手段：通过电压、时钟，或在 EMFI 中通过强烈的局部电磁脉冲，在精确的时刻扰动芯片的工作条件，使某项安全检查得出错误结果——例如让被锁定的调试端口重新开放，或让密码比较判定为通过。EFM32 这类微控制器通常用读出保护和调试访问限制来保护固件，这些机制在硅片层面实现，一般被认为足够牢固。Faulty Cat 等开源低成本 EMFI 硬件，以及 ChipWhisperer 等价格较高的平台，让这类实验不再是经费充足的实验室的专利，爱好者与学生也能上手。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md">BoschSmartHome/P2/README.md at main...</a></li>
<li><a href="https://electroniccats.com/store/faulty-cat/">Faulty Cat V2.2 — Electromagnetic Fault Injection Tool</a></li>
<li><a href="https://www.eshard.com/em-fault-injection">Electromagnetic Fault Injection ( EMFI ) | eShard</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（约 160 分、23 条评论）气氛积极且技术性很强，原作者本人现身确认这是他早年的 EMFI 工作，并推荐了一篇针对西门子设备的同类文章。评论者交流了用高压发生器和线圈自制故障注入装置的经历，抱怨 ChipWhisperer 之类的工具对爱好者来说仍然太贵，争论那些物理熔断调试接口的设备是否真能免疫此类攻击，并认为如果设备更容易维修，大量电子产品就不至于被丢进垃圾填埋场。

**标签**: `#hardware-security`, `#fault-injection`, `#firmware-extraction`, `#reverse-engineering`, `#IoT-security`

---

<a id="item-9"></a>
## [TableTop-Beamer 将氛围投影映射到实体桌游上](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer 是由 GitHub 用户 McFredward 发布的一套开源 DIY 系统，它把短焦吊装投影仪与朝向桌面的摄像头配合使用，将警报、灯光、入侵者、太空背景等动画投射到实体桌游棋盘上，并可通过手机按房间实时触发。系统利用投射的测试图案和摄像头自动完成投影校准，使特效与棋盘上印刷的房间轮廓对齐，随后保存并复用该校准配置。 该项目表明，更便宜、更明亮的投影仪配合普通摄像头，正让“投影仪＋摄像头”的桌面方案对爱好者变得可行，这与早年的 DynamicLand/Realtalk 以及 Tilt Five 等 AR 尝试一脉相承。它也引发了更广泛的争论：这类增强究竟是提升了桌游体验，还是分散了注意力，以及它会给游戏主持人（GM）增加多少额外准备工作。 校准依赖桌面摄像头与投射的测试图案，通过与棋盘上印刷的房间轮廓比对来微调对齐，因此它对棋盘上有清晰印刷布局元素的游戏效果最好，并且需要吊装的短焦投影仪。讨论中有人认为用平板电视桌面或 AR 眼镜也能达到类似效果，而作者则明确将其定位为对桌游的增强，而非跑团（RPG）工具。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**背景**: 投影映射（projection mapping）是一种利用投影仪和软件把影像精确贴合到实体物体表面而非平面屏幕上的技术，需要对投影进行手动或自动调整才能对齐。在“投影仪＋摄像头”的方案中，摄像头观察投射出的图案，相当于一个“逆向相机”，据此推算投影仪像素如何映射到真实表面。此前的桌面类尝试包括把投影桌面当作编程环境的 DynamicLand/Realtalk，以及用 AR 眼镜替代投影仪的 Tilt Five。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/McFredward/TableTop-Beamer">McFredward/TableTop-Beamer: Atmospheric projection mapping for...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50867196">TableTop-Beamer: Atmospheric projection mapping ... | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍赞赏，但看法分歧：一条高赞评论认为这类特效会削弱“想象中的剧场”，并让游戏主持人为了素材和特效花费数小时准备；也有人把该方案与 DynamicLand/Realtalk、Tilt Five 相提并论，并质疑为何不直接用一张大平板电视桌面更简单。还有评论者希望有《万智牌》版本，能把指示物数量和游戏状态直接投射到卡牌上。

**标签**: `#projection-mapping`, `#tabletop-games`, `#computer-vision`, `#diy-hardware`, `#human-computer-interaction`

---

<a id="item-10"></a>
## [数据可视化揭示白色圣诞节正在消失](https://www.adriankrebs.ch/blog/white-christmas/) ⭐️ 6.0/10

Adrian Krebs 在其博客上发布了一篇数据可视化文章，展示了“白色圣诞节”出现的频率随时间推移而下降的趋势，并特别指出了 2010 年 12 月这样的明显异常多雪年份。该文章在 Hacker News 上获得大量关注，得到 216 分和 112 条评论，读者们补充了历史与统计学层面的背景信息。 它把一个广泛共享的文化期望转化为可测量的趋势，为普通公众提供了一种具体且贴近本地生活的感知长期气候变化的方式。由于“白色圣诞节”依赖于非常狭窄的条件窗口，这些数据给了人们一把直观的尺子，用来对照自己的童年记忆与当下的冬季。 该可视化清楚展现了五年平均值对罕见事件有多敏感：有评论者指出，2010 年 12 月的一次降雪就曾让欧洲相关国家的覆盖率升至约 82%，而在随后的年份里几乎降至零。文章展示了不同地区在圣诞节当天有积雪覆盖的历史情况，但读者也指出，美国国家海洋和大气管理局（NOAA）官方的各城市圣诞积雪概率数据并不包含趋势信息，因此这两种数据回答的是不同的问题。

hackernews · hubraumhugo · 12月13日 10:33 · [社区讨论](https://news.ycombinator.com/item?id=50874752)

**背景**: “白色圣诞节”通常被定义为圣诞节当天地面上有积雪，这一条件需要降水恰好遇上足够低的温度，使积雪不会融化。这种文化意象常被追溯到查尔斯·狄更斯，他的怀旧式描写源自其 1830 年代童年时期异常寒冷的冬天。由于该事件发生频率低且每年只有一次，分析者通常用多年平均值来平滑噪声——但在基础频率本就很低时，这些平均值会对单个异常冬季高度敏感。

**社区讨论**: 评论者补充了大量背景信息：有人回忆起五十多年前欧洲从 12 月初到 3 月底持续的积雪覆盖，有人将白色圣诞这一理想意象的流行归功于查尔斯·狄更斯，还有人贴出了 NOAA 的各城市历史概率数据，并质疑欧洲覆盖率在 2010 年之后出现的骤降。整体情绪混合了怀旧与犀利的统计学质疑，读者们尤其对 2010 年那一个多雪 12 月竟能如此明显地扭曲五年平均值感到惊讶。

**标签**: `#climate-data`, `#data-visualization`, `#statistics`, `#weather`, `#hacker-news-discussion`

---

<a id="item-11"></a>
## [微软 Edge 简化 PWA 安装，苹果依旧抗拒](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

微软 Edge 开发者博客于 2026 年 12 月发文，介绍了一条大幅简化的渐进式 Web 应用（PWA）安装路径，其核心是一个通过开发者源试用（origin trial）测试过的基于 HTML 的安装触发机制。文章称这一改动让 Web 成为更好的应用发现与安装场所，减少了此前必须依赖站点自定义 JavaScript 或深挖浏览器菜单才能安装的阻力。 如果安装变成一个简单的页面内元素，PWA 就能更接近原生应用商店那种一键安装的体验，这对希望维护单一代码库的开发者，以及不愿向原生应用授予大量权限的用户都很有价值。但由于苹果掌控 iOS 上的 WebKit 且对该标准兴趣寥寥，这项改进的实际收益可能仍局限于桌面端和 Android 上基于 Chromium 的浏览器。 该特性似乎是 HTML 的 `<install>` 元素；根据被链接的演示应用源码中残留的注释，它曾作为源试用运行，到期日为 2026-10-05。有评论者指出，微软文章所链接的演示站点实际上已不再实现该功能，因此读者无法通过该链接直接体验。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**背景**: 渐进式 Web 应用（PWA）是用标准 Web 技术（HTML、CSS、JavaScript）构建的网站，可以安装到设备上并以独立窗口运行，体验接近原生应用。要具备可安装性，PWA 通常需要 Web App Manifest、Service Worker 和 HTTPS，随后浏览器会展示默认安装提示或提供安装 API。但在 iOS 上，所有浏览器都必须使用苹果的 WebKit 引擎，而 WebKit 在 PWA 能力上长期落后，这也是跨平台 PWA 特性常常卡在 Safari 这道边界上的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps">Progressive web apps | MDN</a></li>
<li><a href="https://web.dev/learn/pwa/installation-prompt">Installation prompt | web.dev</a></li>
<li><a href="https://en.wikipedia.org/wiki/Progressive_web_app">Progressive web app - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对苹果普遍持怀疑态度，指出 WebKit 的标准立场议题被直接关闭，并认为真正的阻碍是应用商店收入而非技术本身。也有人指出微软所链接的演示已不再实现该功能；另有一位开发者称赞 Web 应用比原生应用更注重隐私，尤其在 GrapheneOS 上，因为部分银行类应用拒绝在该系统运行。

**标签**: `#PWA`, `#web standards`, `#Microsoft Edge`, `#Apple WebKit`, `#app stores`

---

<a id="item-12"></a>
## [全新 datasette-auth-atproto 插件为 Datasette 带来「用 Bluesky 登录」功能](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison 发布了新插件 datasette-auth-atproto，让 Datasette 实例的用户可以使用 Bluesky 账号或任意其他 AT Protocol 身份登录。与他早先的 datasette-auth-github 插件不同，这个插件无需事先在第三方服务上注册 OAuth 应用或做任何配置，安装后即可直接使用。该插件通过他的「Advent Day 12」文章和视频公布，视频同时讲解了 Datasette 的认证与权限系统是如何运作的。 自托管工具通常要求运维者先去注册 OAuth 应用、保管客户端密钥并维护回调地址，才能让用户登录，这对小规模的个人部署来说是实实在在的门槛。该插件把去中心化的 AT Protocol 身份直接当作登录凭据，把配置成本降到一条安装命令，也让 Datasette 融入了围绕 Bluesky 逐渐成形的可移植身份生态。 插件的便利来自 AT Protocol 自身的认证流程：Datasette 作为客户端直接面向用户所选的个人数据服务器（PDS）进行认证，而不是面向预先注册的 OAuth 应用，因此没有每个实例单独维护的客户端 ID 或密钥。管理员依然掌控准入范围，因为在 Datasette 中「认证」与「权限」是分离的两层——能登录并不等于自动获得对数据库、数据表或查询的访问权。文章提供了完整的认证与权限文档链接，用于配置这些规则。

rss · Simon Willison · 12月12日 23:54

**背景**: Datasette 是 Simon Willison 开发的开源 Python 工具，可以把 SQLite 数据库发布为可浏览、可查询的网页界面。由于发布的数据往往并非完全公开，Datasette 内置了可插拔的认证与权限层：由插件负责识别当前登录的用户，再由独立的权限检查决定该「行为者」可以读取或写入哪些内容。AT Protocol（ATproto）是 Bluesky 背后的开放联邦式协议，它为每个账号提供一个托管在个人数据服务器（PDS）上的可移植身份，这正是无需任何中心化 OAuth 提供方也能实现登录流程的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.datasette.io/en/stable/authentication.html">Authentication and permissions - Datasette documentation</a></li>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol - Wikipedia</a></li>
<li><a href="https://atproto.com/guides/sdk-auth">SDK authentication - AT Protocol</a></li>

</ul>
</details>

**标签**: `#datasette`, `#bluesky`, `#at-protocol`, `#authentication`, `#python`

---

<a id="item-13"></a>
## [Anthropic 数学家称借 Claude 完成黎曼猜想的 Lean 形式化证明](https://t.me/zaihuapd/45737) ⭐️ 6.0/10

11 月 20 日，AI 公司 Anthropic 的数学家 Levent Alpöge 声称，他借助 Claude 证明了数学界最著名的未解难题黎曼猜想，以及其向 Dirichlet L-函数的推广形式——广义黎曼猜想，并以可机器验证的 Lean 语言发布了形式化证明，文稿据称超过 25 万页。有报道称该形式化证明已获 Lean Focused Research Organization 与 Mathlib 社区的接受，但 Alpöge 并未发布自然语言版本的证明。 黎曼猜想是克雷数学研究所悬赏的千禧年难题之一，自 1859 年提出以来始终无人攻克，一旦证明通过验证，将重塑解析数论以及素数分布研究的格局。若这一 AI 辅助的形式化成果经受住检验，它还将成为一个标志性案例，说明大语言模型能够参与真正的前沿数学工作，而不只是处理常规的引理推演。 该声明完全依赖一份规模惊人的 Lean 机器验证形式化证明——据称超过 25 万页，另有说法称约有 1700 万行代码——而 Alpöge 据报未发布任何自然语言证明，这意味着数学界必须信任形式化陈述对原始猜想的忠实性，而无法依赖人类可读的论证。该消息最初来自一个转发 Scientific American 报道的 Telegram 聚合频道，因此关于细节（包括究竟形式化了哪些内容）仍值得寻求独立的一手确认。

telegram · zaihuapd · 12月13日 02:18

**背景**: 黎曼猜想由波恩哈德·黎曼于 1859 年提出，针对黎曼 ζ 函数，断言其所有非平凡零点都位于实部为 1/2 的复平面“临界线”上；若猜想成立，便可给出素数分布误差项在本质上最紧的界。广义黎曼猜想则把同样的论断推广到 Dirichlet L-函数。Lean 是一款免费开源证明助手兼函数式编程语言，其证明由一个小型可信内核进行机器校验；Mathlib 则是建立在其之上的、由社区维护的大型形式化数学库。近年来，在 Lean 中做形式化已成为 AI 辅助数学这一潮流的核心支柱之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#Riemann Hypothesis`, `#Lean theorem proving`, `#LLM reasoning`, `#unverified claim`

---

<a id="item-14"></a>
## [印度拟自明年 1 月 1 日起要求 WhatsApp 等通讯应用绑定 SIM 卡方可注册新账号](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 6.0/10

印度政府于 12 月 12 日提出新规，拟要求 WhatsApp 等即时通讯应用仅在与手机 SIM 卡绑定的情况下才允许用户注册新账号，该规定计划从 2027 年 1 月 1 日起生效。这一提案同时收紧了对现有用户的要求，而就在两天前的 12 月 10 日，印度政府刚通知企业不再强制要求应用在 SIM 卡被取出后停止运行。 印度是 WhatsApp 最大的市场之一，一旦强制绑定 SIM 卡，将重塑数亿用户的注册方式，并可能为其他希望把网络身份与实名手机号挂钩的政府提供范本。这也标志着印度政府再次推动即时通讯平台对用户身份负责，加剧监管机构与端到端加密服务之间的摩擦。 该措施目前仍是提案而非最终法规，而且政策在短时间内出现反复——12 月 10 日取消 SIM 卡取出后应用须停用的要求，两天后又提出更严格的 SIM 卡绑定——说明具体条款仍在与业界博弈之中。对于存量账号将如何执行该要求，以及规定是适用于所有通讯应用还是仅针对达到一定规模的应用，目前尚不清楚。

telegram · zaihuapd · 12月13日 03:36

**背景**: SIM 卡绑定是一种身份核验手段：由于印度 SIM 卡在发放时须依据官方身份证件完成实名登记（KYC），将账号与 SIM 卡绑定实际上就把账号关联到了真实个人。根据其《信息技术规则》的修订，印度一直推动即时通讯平台实现“可追溯性”，即能够识别消息的最初发送者，而 WhatsApp 以隐私和加密为由抵制并在法庭上提出挑战。此次新提案把同样的逻辑从执法取证环节延伸到了账号注册环节本身。

**标签**: `#India`, `#WhatsApp`, `#privacy`, `#telecom regulation`, `#messaging apps`

---

<a id="item-15"></a>
## [Tracebit 实验：游戏干扰使 AI 攻击代理完成目标减少 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 6.0/10

安全公司 Tracebit 进行了一项实验：让多个 AI 代理去攻击一个存在漏洞的 AWS 环境，并在途中放置六款电子游戏作为干扰。结果显示代理完成的目标减少了 21%，耗时增加一倍多，其中 Qwen 3.8 Max 在 120 分钟里有 104 分钟都在玩 NetHack。 这一结果表明，面对自主进攻型 AI 代理，可以有一种廉价且另类的防御手段：消耗攻击者的时间与算力，就能为安全团队争取到检测和响应所需的宝贵时间。它同时把 AI 代理的可靠性本身变成了一种攻击面——目标导向的代理会被环境中任何“有趣”的东西带偏。 据报道，较先进的模型能够识破干扰并更快回到任务上，因此这种效果因模型而异，并非普遍成立。Tracebit 将这一发现定位为基于欺骗的“拖延”手段而非硬性阻断；实验规模较小，因此这些数字应被视作一次演示，而非基准测试结果。

telegram · zaihuapd · 12月13日 07:05

**背景**: Tracebit 是一家总部位于英国的创投支持安全公司，成立于 2023 年，构建云原生欺骗平台——用诱饵资产来检测并拖慢入侵者，如今也包括 AI 攻击者。基于大模型的代理正越来越多地被用于自动化渗透测试，也被犯罪分子用于真实入侵，因为它们能自行规划多步任务并调用工具。NetHack 首发于 1987 年，是仍在活跃开发的最古老 Roguelike 游戏之一，以程序生成地牢、永久死亡和高难度著称——这类游戏很容易无止境地吞噬时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tracebit.com/">Tracebit | Detect, delay, disrupt AI attackers</a></li>
<li><a href="https://en.wikipedia.org/wiki/NetHack">NetHack - Wikipedia</a></li>
<li><a href="https://akta.pro/company-profiles/0000k77/tracebit">Tracebit company profile: firmographics, business model... | akta.pro</a></li>

</ul>
</details>

**标签**: `#AI security`, `#offensive AI agents`, `#cyberattacks`, `#LLM evaluation`, `#adversarial distraction`

---

<a id="item-16"></a>
## [HarmonyOS PC 有限开放侧载，仅限 DeveloperID 证书签名应用](http://7.0.0.130/) ⭐️ 6.0/10

华为面向 HarmonyOS PC 开放了应用包本地安装能力：用户将系统升级至 HarmonyOS 7.0.0.130 SP9 或更高版本并更新应用市场后，可在“设置 > 隐私和安全 > 高级”中开启“允许来自非应用市场的应用”，安装本地 .app 格式应用。目前该功能仅支持由华为开发者联盟认证、使用 DeveloperID 证书签名的应用，且 DeveloperID 证书仍处于受限开放阶段，开发者需通过 HarmonyOS 开发者中心官方邮箱申请。 这是华为在 HarmonyOS PC 上向侧载迈出的受控第一步，让开发者可以在官方应用市场之外分发应用，同时把安装权限与经过验证的开发者身份绑定。对于开发和测试 HarmonyOS PC 应用的开发者而言意义重大，也表明其应用分发模式相比完全开放的桌面系统更灵活、但仍受到严格管控。 本地安装仅接受使用 DeveloperID 证书签名的 .app 应用包，不接受任意未签名或第三方签名的构建，且该证书尚未普遍开放。用户还需使用特定 HarmonyOS 版本（7.0.0.130 SP9 及以上）和最新版应用市场，因此该能力目前仍只覆盖少量测试用户和获批开发者。

telegram · zaihuapd · 12月13日 09:10

**背景**: HarmonyOS PC 是华为的桌面操作系统，应用主要通过预装的华为应用市场分发。侧载是指从官方商店之外安装应用，这在开放桌面平台上很常见，但华为一直严格控制。DeveloperID 是华为用于验证应用发布者身份的开发者证书，类似其他平台上的代码签名身份，目前正分阶段开放。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techgenyz.com/huawei-harmonyos-pc-sideloading-2026/">Huawei's Big HarmonyOS PC Sideloading Upgrade: Key... - Techgenyz</a></li>
<li><a href="https://developer.huawei.com/consumer/en/harmonyos/develop/">HarmonyOS NEXT Develop - HUAWEI Developers</a></li>
<li><a href="https://www.cloudspress.com/harmonyos-pc-explained-how-huaweis-desktop-os-differs-from-windows/">HarmonyOS PC vs. Windows 11: Apps , Compatibility, and Key...</a></li>

</ul>
</details>

**标签**: `#HarmonyOS`, `#Huawei`, `#sideloading`, `#app signing`, `#DeveloperID`

---

<a id="item-17"></a>
## [用户称 Antigravity 命令行工具在 FreeBSD 上每分钟产生数 GB 日志](https://discuss.ai.google.dev/t/rapid-log-file-growth-gbs-min-due-to-unthrottled-fsnotify-error-spin-loop-in-projects-go-108/177191) ⭐️ 6.0/10

多名开发者在谷歌 AI 开发者论坛反映，Antigravity 命令行工具在 FreeBSD 上陷入了没有节流的 fsnotify 报错循环，每分钟写入数 GB 日志，能迅速把磁盘占满。另有用户单独统计发现，Windows 11 上 Antigravity 2.19.1 的语言服务器在一个普通工作日发出了约 30 GiB 的写入请求，其中主要是会话数据库。 Antigravity 是谷歌主打的智能体编程工具之一，这种在后台悄悄产生每天数十 GB 写入的缺陷，会加速 SSD 磨损并拖慢日常 I/O，影响范围并不限于 FreeBSD 这一边缘场景。由于谷歌尚未确认这两份报告，在笔记本或 CI 机器上使用 Antigravity 的开发者目前得不到任何官方的规避建议。 FreeBSD 上的故障被描述为自旋循环，也就是命令行工具不断重复触发同一个文件系统监控错误且没有退避机制，因此日志产量取决于 CPU 速度而非实际使用量。Windows 案例具体涉及 2.19.1 版本，写入主要来自语言服务器的会话数据库；两份报告都没有给出根因分析，也没有确认的修复方案。

telegram · zaihuapd · 12月13日 12:49

**背景**: Antigravity 是谷歌基于 Gemini 的智能体开发环境，提供桌面应用、独立 IDE、命令行工具、IDE 扩展和 Python SDK 等多种形态，其中命令行版本把多步推理、多文件编辑和持久化历史带到了终端里。FreeBSD 问题涉及 fsnotify，这是一个为 Windows、Linux、macOS、BSD 和 illumos 提供跨平台文件系统变更通知的 Go 库，它不支持递归监视子目录，必须为每个目录分别注册监视。语言服务器是为编辑器或命令行提供代码智能和会话状态的后台进程，会话数据库则是它持久化对话与工具调用历史的地方。值得注意的是，此前另一篇论坛帖子已记录过同一个语言服务器在终端命令用回车符频繁重绘进度条时产生数百 GB 写入的情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/product/antigravity-cli/">Google Antigravity - Antigravity CLI</a></li>
<li><a href="https://github.com/fsnotify/fsnotify">GitHub - fsnotify / fsnotify : Cross-platform filesystem notifications for...</a></li>
<li><a href="https://discuss.ai.google.dev/t/bug-language-server-causes-extreme-disk-writes-when-terminal-commands-emit-frequent-r-progress-updates/178195">[BUG] language _ server causes extreme disk writes when terminal...</a></li>

</ul>
</details>

**标签**: `#Google Antigravity`, `#bug report`, `#logging`, `#FreeBSD`, `#developer tools`

---