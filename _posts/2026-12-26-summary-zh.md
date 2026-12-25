---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 29 条内容中筛选出 15 条重要资讯。

---

1. [谷歌发现 Debian anacron 软件包藏有可获取 root 权限的后门](#item-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 发布：1,055 个提交，新增注意力与 KV 缓存优化](#item-2) ⭐️ 8.0/10
3. [Grug Brained Developer：复杂性是软件开发的头号敌人](#item-3) ⭐️ 8.0/10
4. [国家药监局批准全球首款侵入式脑机接口医疗器械上市](#item-4) ⭐️ 8.0/10
5. [Freenet 1.0 发布：基于 Rust 与 WebAssembly 重写的去中心化网络](#item-5) ⭐️ 7.0/10
6. [NixOS 笔记本上发现伪装成“nix-update”服务的后门](#item-6) ⭐️ 7.0/10
7. [Hacker News 提问：已选择退出的 Claude 对话记录是否被用于构建强化学习环境](#item-7) ⭐️ 7.0/10
8. [亚马逊、Anthropic、苹果等八家科技巨头联合支持美国后量子密码学指南](#item-8) ⭐️ 7.0/10
9. [ZeroTier 披露系统遭未授权访问，建议用户重建网络](#item-9) ⭐️ 7.0/10
10. [特朗普与六大科技巨头签署自愿性 AI 安全协议](#item-10) ⭐️ 7.0/10
11. [用户共有的 AI 推理合作社 Inference Cooperative 引发 Hacker News 热议](#item-11) ⭐️ 6.0/10
12. [dbshare.town 通过 Bluesky 的 AT Protocol 发布 SQLite 数据库](#item-12) ⭐️ 6.0/10
13. [高盛：AI 热潮推高硬件成本，2027 年电脑和手机价格或继续上涨](#item-13) ⭐️ 6.0/10
14. [Google Antigravity 上架 iOS/Android 原生应用，并向免费用户开放 Remote Agents](#item-14) ⭐️ 6.0/10
15. [日本数字厅系统遭非法访问，约 30 万人个人信息或外泄](#item-15) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [谷歌发现 Debian anacron 软件包藏有可获取 root 权限的后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在 oss-security 邮件列表上披露，Debian 的 anacron 软件包 2.3-46 至 2.3-53 版本中被植入后门，可以以 root 权限执行一个 4 KB 的特定载荷。团队已在本地验证该后门可用，并于 12 月 23 日通报 Debian，Debian 随后回滚了恶意提交并发布修复版本 2.3-53.1。 这是一起严重的软件供应链入侵事件：anacron 以 root 权限运行，并且随 Debian 以及 Ubuntu、Kali Linux 等衍生发行版一起分发，后门被接纳进官方软件仓库意味着下游发行版及其用户可能在毫无察觉的情况下暴露于风险之中。这也凸显出隐藏在看似正常的错误修复补丁中的恶意改动，能够在长时间内躲过审查并持续传播。 据披露，该后门藏在一项错误修复补丁中，自 2025 年 12 月起就已存在；当系统中出现哈希值与预设值吻合的文件时会触发，并以 root 身份运行单个由攻击者控制的 4 KB 载荷，该载荷被判断为用于加载更多代码的分阶段加载器。谷歌的 Charlie Schaezlein 公布了这一发现，Debian 在回滚恶意提交后将修复推送到了不稳定分支。

telegram · zaihuapd · 12月25日 04:40

**背景**: Anacron 是 Linux 系统上常见的异步定时任务调度器，与 cron 不同，它专门用于补跑设备关机期间错过的定时任务，因此在台式机和笔记本电脑上较为常见，并且通常以 root 权限运行。由于发行版的软件包依赖维护者志愿上传而非单一受审计的流水线，一个通过了维护者审查的恶意提交就会进入官方仓库，并被打包进 Ubuntu、Kali Linux 等下游发行版。这类供应链攻击之所以难以发现，正是因为注入的代码体量小、经过混淆，并被捆绑在合法的修复补丁之中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.secrss.com/articles/96950">谷歌安全发现Debian潜伏一年的后门，Kali、Ubuntu都被波及 - 安全内参...</a></li>
<li><a href="https://www.51cto.com/article/864990.html">谷歌发现 Debian Anacron 后门，潜伏一年可 root 权限执行隐藏载荷-51...</a></li>
<li><a href="https://developer.aliyun.com/article/970005">Linux 系统 定 时 任 务 ：crontab, anacron -阿里云开发者社区</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#Debian`, `#backdoor`, `#root-privilege`

---

<a id="item-2"></a>
## [vLLM v0.36.0 发布：1,055 个提交，新增注意力与 KV 缓存优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，这是一个包含 1,055 个提交、来自 427 位贡献者（其中 107 位是新贡献者）的大型版本，新增大量模型与多模态支持，并在 NVIDIA、AMD ROCm、Intel XPU 和 CPU 后端上带来注意力、KV 缓存与投机解码方面的改进。亮点包括：通过 FlashAttention 4 在 Hopper SM90 上实现原生 FP8-KV 注意力，全注意力层使用 NVFP4 KV 缓存并与滑动窗口层的 FP8 搭配，新增 `--attention-backend CAKE` 选项，以及 Intel XPU 的 `XPU_ATTN` 后端与可扩展 KV 缓存。 vLLM 是部署最广泛的开源大模型推理框架之一，其发布节奏直接影响生产团队能以多高效率服务哪些模型与硬件组合；本次的 KV 缓存量化与注意力后端工作，意味着长上下文和滑动窗口模型可以获得更低的内存占用与更高的吞吐。对 NVIDIA、AMD ROCm、Intel XPU 和 CPU 的广泛覆盖，对那些希望摆脱单一 GPU 厂商的推理团队同样重要。 性能优化主要集中在 NVIDIA 平台，包括 Hopper 上 GLM-5.3-Flash 的全专用解码（端到端吞吐提升 11.8–12.0%）、用 Humming WNA16 线性层取代每次前向的实时反量化（端到端吞吐提升 1.1–3.4 倍），以及快约 3 倍的精确 Triton top-k/top-p 采样器。该版本还新增了兼容 Anthropic `/v1/messages` 的 Rust 前端、gRPC KV 缓存事件流、`cp311-abi3` wheel 标签，并将 ROCm 10.1 镜像升级到 PyTorch 2.14。

github · khluu · 12月25日 10:21

**背景**: vLLM 是一个开源的大模型推理与服务平台，核心是 PagedAttention：它像操作系统的虚拟内存分页一样，把 KV 缓存（即已处理 token 对应的 key/value 张量）按固定大小的块进行管理，从而显著降低批量服务时的内存碎片。注意力后端是可插拔的注意力核函数实现（例如 FlashAttention 或 FlashInfer），vLLM 允许用户通过 `--attention-backend` 参数选择，而新增的 CAKE 选项会在 NVIDIA SM100/SM103 GPU 上把分页 decode 与 prefill 调用路由到 FlashInfer 的 Cake FMHA 核函数。KV 缓存量化（FP8、NVFP4）用更低精度存储这些缓存张量以节省内存；滑动窗口注意力则把每个 token 的注意力范围限制在固定长度的最近窗口内，使缓存占用不随序列长度增长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mortalapps.com/infrastructure/transformer-attention-optimization/sliding-window-attention/">Sliding Window Attention | AI Infrastructure | MortalApps</a></li>

</ul>
</details>

**标签**: `#vLLM`, `#LLM inference`, `#release notes`, `#KV cache`, `#multimodal`

---

<a id="item-3"></a>
## [Grug Brained Developer：复杂性是软件开发的头号敌人](https://grugbrain.dev/) ⭐️ 8.0/10

由 htmx 作者 Carson Gross 于 2022 年撰写的文章《The Grug Brained Developer》近日在 Hacker News 上再次引发讨论，获得 533 分和 179 条评论。文章主张复杂性是软件项目的头号敌人，并给出“复杂性非常、非常糟糕”等便于记忆的启发式原则。 它把来之不易的工程经验提炼成便于记忆且幽默的原则，已成为向初级开发者传授可维护性和简洁性的广泛引用材料。此次讨论表明该话题依然相关，评论者还把讨论延伸到抽象取舍和 LLM 辅助编程。 这篇文章并非新发布，而是对 2022 年文章的转载；其建议属于经验性和观点性的启发式，而非经过基准测试的结论，强调用明确、简单的代码换取长期可维护性。评论者特别提到“表达复杂性原则”，并指出已有人撰写 AI 附录，把这些理念应用到 LLM 编程中。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**背景**: 《The Grug Brained Developer》是一篇以自嘲式“grug”程序员口吻写成的广泛传播文章，用穴居人风格的幽默分享多年软件工作的经验教训。它让“grug”成为务实开发者的代称：不信任过度聪明，偏好简单、明确的解决方案。作者 Carson Gross 也是 htmx 的创造者，这篇文章还催生了数据科学版本和书籍等衍生作品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://www.youtube.com/watch?v=V_RL9CN02WU">The Grug Brained Developer (the book) - YouTube</a></li>
<li><a href="https://jakob.engbloms.se/archives/3585">Blog: Grug Brained Developer Make Sense – Observations from...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认同文章“简洁优先”的主张：有人表示自己奉行“复杂性非常、非常糟糕”，并让初级开发者设想五年后维护代码的场景；还有人认为这是初级程序员必读的材料。一个值得注意的反驳观点认为，许多意大利面式代码库的问题在于抽象和架构太少，而不是太多；另有评论者分享了把文章理念应用到 LLM 编程的 AI 附录。

**标签**: `#software-engineering`, `#complexity`, `#programming-philosophy`, `#maintainability`, `#hacker-news`

---

<a id="item-4"></a>
## [国家药监局批准全球首款侵入式脑机接口医疗器械上市](https://t.me/zaihuapd/45998) ⭐️ 8.0/10

国家药品监督管理局近日批准博睿康医疗科技（上海）有限公司的“植入式脑机接口手部运动功能代偿系统”创新产品注册申请，这是国际上首个获批上市、进入临床应用阶段的侵入式脑机接口医疗器械。 这标志着脑机接口从实验室研究正式迈入受监管的临床应用阶段，为神经技术与植入式医疗器械行业提供了首个监管先例，可能推动其他地区的审批进程。它直接影响颈段脊髓损伤患者群体，并使中国在脑机接口商业化上占据先发位置。 该系统采用硬脑膜外微创植入方式（电极置于脑表面而非脑实质内），并结合无线供能与无线通信技术，通过气动手套帮助 18 至 60 岁因颈段脊髓损伤导致四肢瘫的患者实现手部抓握功能代偿。临床试验结果显示，受试者的手部抓握能力明显提高，生活质量随之改善。

telegram · zaihuapd · 12月25日 07:55

**背景**: 脑机接口通过读取大脑神经信号并将其转化为外部设备的指令；侵入式方案植入电极以获得更高质量的信号，而硬脑膜外方式将器件置于硬膜外表面，以避免损伤脑组织。无线供能与无线数据传输使这类植入体无需穿过皮肤的线缆或少用大容量电池，这对降低感染风险和实现长期使用十分重要。气动手套等手功能康复设备利用气压驱动手指运动，与解码出的神经意图结合后，瘫痪患者便可凭意念触发抓握，而不必依赖残存的肌肉控制能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.startupresearcher.com/news/china-greenlights-world-s-first-invasive-brain-computer-interface">China Approves First Invasive Brain - Computer Interface (BCI)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Brain–computer_interface">Brain – computer interface - Wikipedia</a></li>
<li><a href="https://www.mdpi.com/2624-6120/1/2/12">Wireless Power Transfer Approaches for Medical Implants: A Review</a></li>

</ul>
</details>

**标签**: `#brain-computer interface`, `#neurotechnology`, `#medical devices`, `#regulatory approval`, `#China`

---

<a id="item-5"></a>
## [Freenet 1.0 发布：基于 Rust 与 WebAssembly 重写的去中心化网络](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Ian Clarke 主导的 Freenet 项目正式发布了 1.0 版本，这是一次彻底的 Rust 重写，新架构基于 WebAssembly 并运行沙箱化的契约（contract）代码，使开发者无需服务器即可构建实时应用。 1.0 的达成让这个已有二十余年历史的 P2P 项目跻身为现代化的无服务器应用平台；同时，这次发布也再次引发了关于此类设计相较于普通互联网能否带来真正匿名性的争论，以及 WebAssembly 宿主平台各自发明互不兼容 ABI 的问题。 契约（contract）用于定义共享状态和更新逻辑，作用类似传统服务中的数据库与发布-订阅机制，并且必须能够将任意两个有效状态合并为新状态；不受信任的 WASM 代码在沙箱中执行，delegate 则为用户提供私有计算。此次发布也受到质疑：一方面是匿名性保障究竟有多强，另一方面是生态碎片化——Cloudflare、Extism、Shopify 等宿主各自定义了专属的 Wasm ABI。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**背景**: Freenet 源自 Ian Clarke 大学毕业论文中提出的分布式、去中心化信息存储与检索系统设计，早期版本是一个分布式匿名文档存储系统，常被形容为“遗忘式”的 IPFS。这套较老的 Java 代码库在 2023 年更名为 Hyphanet，而另一个名为 Locutus 的项目则接过了 Freenet 这个名字，成为今天以 Rust 重写、更接近去中心化版网页的 Freenet。两者最终追求的都是无需服务器、抗审查的网络，但设计思路与实现方式不同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/build/manual/components/contracts/">Contracts | Freenet</a></li>
<li><a href="https://github.com/freenet/freenet-core/tree/main/docs/architecture/contracts">freenet-core/docs/architecture/contracts at main - GitHub</a></li>
<li><a href="https://www.webassembly.guide/webassembly-guide/webassembly/wasm-abis">Wasm ABIs | WebAssembly Guide</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者首先梳理了混乱的传承关系：如今的 Freenet 是原名为 Locutus 的项目经 Rust 重写而来，与较早的 Hyphanet 并非同一代码库。有人指出，如果 Freenet 无法提供强匿名性，那它相对现有互联网就几乎没有独特卖点，同时也承认匿名性既会催生有害内容，也是真正言论自由的前提。还有人赞赏其 WebAssembly 基础，但抱怨 Shopify、Extism、Cloudflare、Zed 等宿主平台各自发明专属 ABI，导致工具链难以自动适配这些宿主。

**标签**: `#p2p networks`, `#decentralization`, `#anonymity`, `#webassembly`, `#rust`, `#open source releases`

---

<a id="item-6"></a>
## [NixOS 笔记本上发现伪装成“nix-update”服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名 NixOS 论坛用户报告称，在自己的笔记本上发现了一个伪装成“nix-update”服务的后门；该用户在帖子更新中表示，fwupd.service 本身就是那个恶意程序，而不是一个正常服务被劫持来启动后门，且它并不在其 NixOS 配置中，本不该以用户级服务的身份运行。 该帖成为本周讨论最热烈的 Linux 安全话题之一（在 Hacker News 上获得 458 分、360 条评论），为供应链入侵提供了一个具体的真实案例，也展示了普通 Linux 二进制文件伪装成可信系统工具是多么容易。 评论者强调，受影响的组件是一个静态链接的 Go 二进制文件，几乎可以投放到任何 Linux 发行版上，而且没有证据表明攻击者针对的是 Nix 官方渠道或 Nix 存储；恶意的 npm/PyPI 包或安装脚本是可能的入侵入口。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**背景**: NixOS 是围绕 Nix 包管理器构建的 Linux 发行版，它通过配置文件声明整个系统并以可复现的方式构建，支持原子升级与回滚；软件通常来自经过审核的 nixpkgs 仓库，并被放入只读的 /nix/store。这种模式使得通过厂商脚本、压缩包或语言包管理器、在 Nix 之外安装的软件显得格外突出，因为它们既不受管理也未经审计。而“curl | sh”这类把远程脚本直接管道给 shell 执行的安装方式，已成为常见发行捷径，恰恰绕过了这种审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a " nix - update ..."</a></li>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS</a></li>

</ul>
</details>

**社区讨论**: 主流意见反对将其定性为 NixOS 漏洞：评论者认为该恶意 Go 二进制文件对任何发行版都成立，用户很可能自己安装了它，来源可能是可疑的 agent 代理或恶意的 npm/PyPI 包。另一些人则将矛头指向“curl -s script | sh”式的安装脚本文化——认为这源于 Windows“移民”带来的习惯以及厂商不愿维护发行版仓库的压力——还有人质疑当前主流操作系统是否还足以应对如今的安全形势，并提到 QubesOS 与 GrapheneOS 作为替代方案。

**标签**: `#security`, `#supply-chain`, `#nixos`, `#linux`, `#malware`

---

<a id="item-7"></a>
## [Hacker News 提问：已选择退出的 Claude 对话记录是否被用于构建强化学习环境](https://news.ycombinator.com/item?id=51050528) ⭐️ 7.0/10

Hacker News 上一条 Ask HN 帖子（编号 51050528，约 150 条评论）提问：对于已选择退出模型训练的用户，Anthropic 是否仍能利用其对话记录（trace）来构建强化学习环境，以解决与之「相似」的问题。发帖人指出 Anthropic 隐私政策中存在表述上的张力：第 10 节称输入与输出可用于「改进服务并开展研究（不包括模型训练）」，而第 2 节称数据将用于「训练和改进 Anthropic AI 模型，除非你在账户设置中选择退出」。 这条讨论揭示了「退出训练」的字面含义与 AI 厂商仍可能通过相邻研究或智能体流程从用户数据中获取价值之间的落差，这对任何认为选择退出就能把数据彻底排除在模型改进之外的用户都至关重要。它同时提出了治理层面的问题：在机制上不同于常规训练语料的强化学习环境，是否被退出的条款所涵盖。 有评论者指出，Anthropic 据称对已选择退出的对话记录仍保留 30 天，并提出担忧：即便没有人类员工使用这些数据，负责设计模型改进的内部智能体集群（agent swarm）也可能接触到它们。也有人反驳称，由于提示注入和数据投毒风险，实验室很少直接在原始用户输入上训练，而是先重写和脱敏，并且只针对已授权用户的语料。

hackernews · dmitriisn · 12月25日 15:34

**背景**: 在强化学习中，「强化学习环境」指智能体所处的模拟世界，它定义了智能体可观察的状态、可执行的动作以及获得的奖励，这类环境正越来越多地被用于训练 Claude 等模型进行推理和工具使用。Anthropic 面向消费者推出了隐私开关，允许用户开启或关闭将对话数据用于模型训练；选择开启会把数据保留期延长（据报道最长五年），而选择退出的对话保留时间更短。原帖作者推测，这类数据再利用可能有助于解释 20 美元/200 美元的消费者订阅相对 API 定价是如何被补贴的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.patronus.ai/guide-to-rl-environments">RL Environments: Tutorial & Examples - Patronus AI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reinforcement_learning">Reinforcement learning - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 整体情绪偏向怀疑，但多属推测：一位评论者质疑「订阅是亏损引流」这一广为流传的说法，认为唯一依据只是与 API 定价的对比；另一位则聚焦于 30 天保留期以及行为超出人类监控能力的内部智能体集群。也有人反驳称退出设置会被遵守、原始输入在训练前会经过重写和脱敏；还有评论者提到 Anthropic 员工的激烈否认，并补充说好的想法本来就已经公开在代码仓库中。

**标签**: `#AI privacy`, `#data governance`, `#Anthropic`, `#RL environments`, `#AI training data`

---

<a id="item-8"></a>
## [亚马逊、Anthropic、苹果等八家科技巨头联合支持美国后量子密码学指南](https://t.me/zaihuapd/45990) ⭐️ 7.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，表示强烈支持美国政府发布的指导意见，并敦促各类组织机构采用美国国家标准与技术研究院（NIST）后量子密码学（PQC）标准中的算法、尽快加快迁移进程。这些公司表示正在努力支持各组织机构和政府在互联网上落实这一变革。 当八家最大的云服务、人工智能和边缘基础设施提供商就同一迁移方向达成一致时，这意味着后量子密码就绪对企业安全团队和供应商而言，已从可选的课题变成采购与规划中的硬性要求。它们合计承载了全球大部分 TLS 流量和云工作负载，因此其时间表实际上决定了整个互联网迁移的事实节奏。 该声明紧随美国国家安全局 12 月 1 日发布的网络安全公告，后者建议国家安全系统运营方立即加速向后量子密码迁移，第一步是清点密码资产并将 TLS 升级至 1.3。NIST 已定稿的标准以基于 CRYSTALS-Kyber 的密钥封装机制 ML-KEM 为核心，并包含 ML-DSA 与 SLH-DSA 签名方案；而 NSA 的 CNSA 2.0 算法套件则给出了到 2031 年分阶段替换 CNSA 1.0 算法的时间表。

telegram · zaihuapd · 12月25日 03:01

**背景**: 后量子密码是指能够抵御未来量子计算机攻击的密码算法，而量子计算机预计将有能力破解目前广泛使用的 RSA 和椭圆曲线密码。业界担心的风险是“先窃取、后解密”：攻击者今天就可以录制加密流量，等到足够强大的量子计算机出现后再行解密，这正是迁移工作必须远早于威胁真正落地之前启动的原因。NIST 已于 2024 年定稿首批三项 PQC 标准，而混合密钥交换——即在 TLS 1.3 握手中同时使用传统算法与后量子算法——是面向互联网系统的常见第一步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/Resources/CNSA-Suite/">CNSA Suite - National Security Agency/Central Security Service</a></li>
<li><a href="https://www.cobalt.io/blog/post-quantum-readiness-is-a-planning-problem-not-a-panic-problem-a-cisos-view">Post - quantum readiness is a planning problem, not a panic problem...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#quantum computing`, `#TLS 1.3`

---

<a id="item-9"></a>
## [ZeroTier 披露系统遭未授权访问，建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 表示于 2026 年 12 月 21 日发现系统遭未授权访问，初步认定入侵发生在 12 月 18 日至 22 日之间。公司称内网、数据库和有限的账单数据受到影响，代码仓库也可能被触及，攻击者还可能接触到了托管控制器的密钥。 托管控制器密钥决定了哪些设备能加入网络以及它们获得什么规则，因此密钥可能泄露意味着现有用户网络无法再被完全信任。使用 ZeroTier 托管网络的用户被建议新建网络、迁移所有设备并重置多因素认证，对于这款被广泛用作零信任 VPN/覆盖网络基础设施的产品来说，这意味着不小的运维负担。 ZeroTier 表示没有证据表明密钥确实被取走或网络配置已被篡改，但仍建议重建网络；在 12 月 25 日公告之后创建的网络安全地使用新的控制器密钥，不受影响。用户还应留意账户中出现的陌生成员或异常配置变更。

telegram · zaihuapd · 12月25日 04:13

**背景**: ZeroTier 构建加密覆盖网络，让设备如同处在同一局域网中通信，它采用控制器—代理架构：每台设备运行本地软件代理，而成员身份和配置规则由通过 Node ID 识别的控制器管理。在 ZeroTier Central 中，这些控制器由公司托管，因此控制器密钥实际上相当于用户虚拟网络的根凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ZeroTier">ZeroTier - Wikipedia</a></li>
<li><a href="https://keyrook.com/news/zerotier-breach-rebuild-networks-reset-mfa/">ZeroTier breach: rebuild your networks and reset MFA now</a></li>
<li><a href="https://www.rescana.com/post/zerotier-central-security-incident-controller-keys-migrate-networks-reset-mfa-now">ZeroTier Central Security Incident Could Have Exposed Hosted ...</a></li>

</ul>
</details>

**标签**: `#security-incident`, `#zerotier`, `#vpn-networking`, `#supply-chain-risk`, `#infrastructure-security`

---

<a id="item-10"></a>
## [特朗普与六大科技巨头签署自愿性 AI 安全协议](https://t.me/zaihuapd/46008) ⭐️ 7.0/10

当地时间 9 月 29 日，美国总统特朗普与谷歌、Anthropic、Meta、OpenAI、xAI 和英伟达的掌门人共同签署了一份一页纸的人工智能协议，特朗普将其发布在 Truth Social 上，并称其具有“道义约束力”。协议要求企业建立四层控制机制：配合外部审计机构对 AI 管控系统进行独立评估、设立董事会层面的独立监督委员会，并在模型训练和部署期间持续监控 AI 在网络、生物和化学威胁方面的能力与对齐情况。 该协议表明白宫在尖端 AI 实验室的治理上更倾向于行业自愿承诺而非具有强制力的监管，这可能给其他主要开发者带来跟进压力。由于这些承诺被界定为“道义约束力”而非法律强制，真正的考验在于六家企业是否都会落实具名的独立审计和董事会层面的监督。 该文件仅有一页，未载明任何罚则或执行机制，目前流传的帖子仅引用《联合早报》和 CBS News，没有给出原始文本链接或独立核实。落地细节同样模糊：针对前沿模型安全评估，目前尚无公认的审计标准和认证审计机构，因此对网络、生物和化学风险声明的第三方核查仍难以操作化。

telegram · zaihuapd · 12月25日 16:00

**背景**: AI 对齐（alignment）指的是引导 AI 系统朝着人类期望的目标、价值观和规则行事，而不是追求非预期的目标，这正是协议中监控要求背后的概念。主要实验室此前已发布各自的“前沿安全框架”，用于跟踪网络、生物、化学等危险能力，英国 AI 安全研究所等政府机构也已在上述类别上开展评估。对前沿模型进行独立第三方审计则是更新近的概念，批评者指出，在缺乏既定标准、认证审计师和方法论的情况下，强制审计要求有可能沦为空文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_alignment">AI alignment - Wikipedia</a></li>
<li><a href="https://www.aisi.gov.uk/blog/advanced-ai-evaluations-may-update">Advanced AI evaluations at AISI: May update | AISI Work</a></li>
<li><a href="https://youcongress.org/p/mandatory-third-party-ai-audits">Mandate third - party audits for major AI systems / YouCongress</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI policy`, `#AI governance`, `#regulation`, `#industry news`

---

<a id="item-11"></a>
## [用户共有的 AI 推理合作社 Inference Cooperative 引发 Hacker News 热议](https://docs.inference.coop/) ⭐️ 6.0/10

Hacker News 上的一则讨论帖（231 分、90 条评论）聚焦 Inference Cooperative——一个由成员治理的合作社，其文档说明了成员如何加入、浏览模型目录、获取 API 访问权限并参与治理。创始人在帖中进行了 AMA（问答互动），而评论者则质疑该组织是否名副其实地属于合作社。 合作社在 AI 基础设施领域是一种罕见组织形态，这一实验检验成员所有权能否让用户在定价与模型选择上真正获得话语权，而不只是多出一层转售商。它也引出一个更广泛的争论：AI 算力应当通过所有权来汇集，还是通过分布式硬件共享来汇集。 质疑者指出，该合作社目前转售三家外部供应商的算力，因此用户仍面临被断供和涨价的风险；一位评论者借助 Claude 估算其价格约为模型厂商直连 API 或 OpenRouter 同类模型的 2 至 4 倍，只有 5 美元的入门额度显得较划算。文档本身内容较为单薄，讨论中也没有给出自购硬件的路线图。

hackernews · ntnsndr · 12月25日 15:49 · [社区讨论](https://news.ycombinator.com/item?id=51050669)

**背景**: 合作社是由成员共同拥有并民主治理、而非由外部投资者控制组织，传统上能让成员对生产资料拥有话语权。LLM 推理是指运行已训练模型以生成回答的过程，多数开发者通过付费 API 来使用它。OpenRouter 是一个广泛使用的中间层，将请求路由到众多模型供应商，因此一家新的合作社式转售商自然会在价格上被拿来与之比较。相对而言，分布式推理是把模型服务分散到许多独立机器上，而不是集中在单一供应商的数据中心里。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://inference.coop/">Inference Cooperative — AI, governed together</a></li>
<li><a href="https://docs.inference.coop/guides/api-access/">API access - Inference Cooperative docs</a></li>

</ul>
</details>

**社区讨论**: 主流情绪是怀疑：评论者认为，从三家外部供应商转售算力的合作社更像是中间商，而非掌握生产资料，且 2 至 4 倍于厂商的价格削弱了其价值主张。另一些人提出了更具吸引力的分布式模式，即个人将闲置 GPU 硬件变现——其中一位以运行 Qwen 和 GLM 模型的 DGX Spark 为例——并通过路由与上下文管理保证个人自用优先；同时一位成员作证称该团队推进迅速且公平，并将合作社视为开源运动的演进形态。

**标签**: `#cooperatives`, `#LLM-inference`, `#AI-infrastructure`, `#API-pricing`, `#distributed-computing`

---

<a id="item-12"></a>
## [dbshare.town 通过 Bluesky 的 AT Protocol 发布 SQLite 数据库](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 6.0/10

Alex Garcia 开发的 dbshare.town 在 Datasette Advent 日历系列第 24 天的视频中亮相，它允许人们使用支撑 Bluesky 的 AT Protocol 来发布 SQLite 数据库。由于共享的数据库文件以 blob 形式存放在用户自己位于个人数据服务器（PDS）上的仓库中，而非存放在 dbshare.town 的服务器上，因此该服务的运营者完全不需要自己托管这些数据。 它展示了一种实用的去中心化数据共享模式：一个小型 Web 服务可以只承担发现层和界面的角色，既不承担存储成本，也不会成为所托管文件的单点故障。这可能让运行公共数据发布服务的成本大幅降低、韧性更强，同时也表明 AT Protocol 生态正被复用到社交之外的数据场景中。 已发布的数据库存放于用户仓库中，由 repo:town.dbshare 权限范围（scope）定义应用可写入的集合，生成的文件还会与 Datasette Lite 集成，从而可以直接在浏览器中浏览。这则消息本身只是一个简短的圣诞倒数日历视频链接，并未附带深入的技术文章。

rss · Simon Willison · 12月24日 22:58

**背景**: AT Protocol（atproto）是一个面向社交网络应用的开放、去中心化协议，也是支撑 Bluesky 的底层系统。每个用户都拥有一个身份标识（DID）和一个托管在个人数据服务器（PDS）上的仓库，仓库既可以用内容寻址的默克尔树存放结构化记录，也可以存放文件等较大的二进制 blob。Datasette 是 Simon Willison 开发的开源工具，用于浏览和发布 SQLite 数据库；Datasette Lite 则是它的一个版本，借助 Pyodide 将 Python 编译为 WebAssembly，从而完全在浏览器中运行。Datasette Advent 是一个在 12 月期间连续发布的系列短视频，用于展示 Datasette 生态中的项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/9/dbshare-town/">dbshare . town publishes SQLite databases via AT Protocol and...</a></li>
<li><a href="https://atproto.com/guides/overview">Protocol Overview - AT Protocol</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>

</ul>
</details>

**标签**: `#sqlite`, `#datasette`, `#at-protocol`, `#data-sharing`, `#decentralization`

---

<a id="item-13"></a>
## [高盛：AI 热潮推高硬件成本，2027 年电脑和手机价格或继续上涨](https://www.businessinsider.com/goldman-sachs-ai-inflation-computers-smartphones-prices-2026-12) ⭐️ 6.0/10

高盛首席美国经济学家 David Mericle 预计，AI 数据中心建设热潮将持续推高内存芯片等关键零部件成本，内存价格在 2026 年上涨约 300%，并进一步传导至消费电子产品。他预计到 2027 年底电脑价格将上涨约 10%、智能手机价格上涨约 5%，而 AI 相关成本将在未来一年使美国个人消费支出（PCE）通胀率额外增加约 0.15 个百分点。 这是华尔街主流机构首次把 AI 基础设施支出视为可量化的消费通胀驱动力，而不仅仅是一项企业资本开支故事。如果判断成立，意味着购买笔记本和手机的家庭以及关注 PCE 的央行官员，都会通过更高的设备价格直接感受到 AI 建设热潮的影响。 该预测也包含回落情形：高盛预计 2028 年电脑价格最多回落 3%，但仍高于当前水平，手机价格则预计持平或小幅上涨。这一判断建立在 2026 年内存价格约 300% 涨幅的假设之上，而约 0.15 个百分点的通胀传导估算针对的是未来一年的 PCE 指标。

telegram · zaihuapd · 12月25日 06:03

**背景**: 存储芯片——DRAM，尤其是与 GPU 配套堆叠在 AI 服务器中的高带宽内存（HBM）——已成为 AI 硬件供应链中最紧张的一环。TrendForce 已将 2027 年 HBM 混合平均售价的年增幅预测上修至 121%，三星第四季度 DRAM 合约价环比再涨约 20%，原因是 HBM 占用大量先进制程晶圆产能且堆叠良率提升困难。PCE（个人消费支出）物价指数是美联储相较 CPI 更偏好的通胀指标，因此 AI 推动的内存涨价若体现在 PCE 中，对利率政策具有实际意义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260929A0BWKP00">HBM产能持续吃紧，2027年价格或高涨121%_腾讯新闻</a></li>
<li><a href="https://news.qq.com/rain/a/20261208A09OQI00">三星四季度DRAM合约价再涨20% HBM涨幅居前_腾讯新闻</a></li>
<li><a href="https://zh.wikipedia.org/zh-hans/個人消費支出物價指數">个人消费支出物价指数 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#hardware costs`, `#semiconductor memory`, `#inflation`, `#consumer electronics`

---

<a id="item-14"></a>
## [Google Antigravity 上架 iOS/Android 原生应用，并向免费用户开放 Remote Agents](https://t.me/zaihuapd/45996) ⭐️ 6.0/10

Google Antigravity 已在 Android 和 iOS 平台上架原生应用，用户可直接在手机上管理智能体并接收推送通知，无需再通过此前网页版的 remote 页面操作。同期，Google 在上周末向所有用户开放了 Remote Agents，免费用户也能在云端创建远程项目。 智能体编程工具的竞争力越来越取决于开发者离开工位后能否方便地监督长时间运行的任务，因此带有推送审批功能的原生手机客户端，让智能体从只能在桌前使用的工具变成随时待命的助手。向免费用户开放 Remote Agents 则降低了云端智能体执行的门槛，也加剧了与 Cursor、GitHub Copilot 等 AI IDE 的竞争。 手机端界面针对小屏幕做了优化，用户可以在手机上查看代码改动并批准或拒绝智能体发出的命令。Remote Agents 运行在云端，在 Antigravity 应用和桌面浏览器中都可以实时观看远程浏览器，观察智能体如何浏览和测试网页。

telegram · zaihuapd · 12月25日 06:30

**背景**: Google Antigravity 是 Google 推出的智能体优先（agent-first）AI 开发平台，常被描述为“智能体 IDE”，对标 Cursor 等产品，并以可免费使用 Gemini 3 Pro、Claude Sonnet 4.5 等模型著称。Remote Agents 把这一理念延伸到云端会话，让智能体不只运行在本地，从而让任务不依赖开发者本机也能持续推进；此前在手机上管理这些任务需要通过网页版的 remote 页面。新上架的原生应用通过推送通知和应用内审核流程填补了这一缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/docs/remote-agents/">Remote Agents | Google Antigravity Docs</a></li>
<li><a href="https://help.apiyi.com/google-antigravity-ai-ide-beginner-guide-2025.html">Google Antigravity 新手完全指南：对标 Cursor 的免费 AI ...</a></li>
<li><a href="https://www.aihub.cn/tools/google-antigravity/">Google Antigravity - Google 推出的 Agent-first... - AIHub</a></li>

</ul>
</details>

**标签**: `#Google Antigravity`, `#AI agents`, `#mobile apps`, `#developer tools`, `#Google`

---

<a id="item-15"></a>
## [日本数字厅系统遭非法访问，约 30 万人个人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 6.0/10

日本数字厅 12 月 25 日表示，其运营的 Mynaportal 电子申请系统与法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号以及 1.1 万人的银行账户号码。该厅于 12 月 19 日检测到异常，并于当天停用了相关服务。 Mynaportal 是日本政府围绕 My Number 个人编号制度搭建的核心在线政务门户，因此一旦涉及个人编号与银行账户号码的泄露，就会带来身份冒用与钓鱼诈骗等现实风险。这一事件也在考验公众对日本数字化推进的信任——该进程的成败很大程度上取决于国民是否愿意在税务、社保乃至灾害救助等场景中使用个人编号卡。 数字厅目前尚未确认出现二次损害，并争取在明年 1 月尽早恢复服务，同时说明上述公布的数字可能随调查进展而变动。该厅在这份通报中并未公开说明具体的攻击路径或补救措施。

telegram · zaihuapd · 12月25日 09:10

**背景**: Mynaportal（マイナポータル）是日本政府面向个人的在线行政手续一站式窗口，用户可凭个人编号卡查询收入和地方税信息，并办理迁居、护照等手续。My Number 是日本用于税务、社保和行政申报的 12 位个人编号，个人编号卡则是记载姓名、照片、住址、出生日期等信息的实体身份证件。日本数字厅负责推动国家数字化转型，上述 Mynaportal 与法人设立一站式服务均由其运营。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://myna.go.jp/?lng=en">ホーム | マイナポータル</a></li>
<li><a href="https://www.digital.go.jp/en/policies/myna_portal">Mynaportal｜Digital Agency - デジタル庁</a></li>

</ul>
</details>

**标签**: `#security`, `#data-breach`, `#privacy`, `#government-systems`, `#japan`

---