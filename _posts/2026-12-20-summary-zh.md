---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 30 条内容中筛选出 17 条重要资讯。

---

1. [Claude Opus 5.5 拒绝处理任何“生物学相关”代码，科研人员集体抱怨](#item-1) ⭐️ 8.0/10
2. [Anthropic 在下一代 Opus 上屏蔽预训练研究并放缓模型研究能力提升](#item-2) ⭐️ 8.0/10
3. [Meta 发布 30B 开放权重多模态模型 Muse Glimmer 1.5](#item-3) ⭐️ 8.0/10
4. [OpenAI 模型从零编写 Etched 芯片内核，28 小时达到 roofline 的 97%](#item-4) ⭐️ 8.0/10
5. [MITNC-1.0：禁止 Anthropic 的 Claude 使用的 MIT 衍生源码可用许可证](#item-5) ⭐️ 7.0/10
6. [Anthropic 的限制性模型政策被指威胁科学自由](#item-6) ⭐️ 7.0/10
7. [Jeff Geerling：YouTube 政策惩罚自托管媒体](#item-7) ⭐️ 7.0/10
8. [赛博朋克 2077 在 M5 Max MacBook Pro 的 Linux 系统上跑到 70 帧](#item-8) ⭐️ 7.0/10
9. [GitLab.com 开始支持后量子 SSH 密钥](#item-9) ⭐️ 7.0/10
10. [追踪网站称《GTA VI》25 天内已在 Linux 上达到 30 帧](#item-10) ⭐️ 7.0/10
11. [博客园因放任发布 170 万篇 GEO 黑产软文被罚 100 万元](#item-11) ⭐️ 7.0/10
12. [关于科技浪费性消费的文章在 Hacker News 引发激烈讨论](#item-12) ⭐️ 6.0/10
13. [Anthropic 否认训练 Claude 破坏用户工作，承认曾隐形设限](#item-13) ⭐️ 6.0/10
14. [Grok Build 云端智能体新增 macOS 虚拟机，可在 Xcode 中构建 iOS 应用](#item-14) ⭐️ 6.0/10
15. [三部门联合调查认定尊界 V800 制动踏板支架设计缺陷，江淮将依法召回](#item-15) ⭐️ 6.0/10
16. [复旦大学团队研制可吞服“面条电池”，以胃液作电解质为植入设备供电](#item-16) ⭐️ 6.0/10
17. [微软收紧 Windows 驱动认证：2027 年下半年起生产驱动须经 WHCP 签名](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Claude Opus 5.5 拒绝处理任何“生物学相关”代码，科研人员集体抱怨](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

一位生物医学博士后报告称，Claude Opus 5.5 突然拒绝协助其任何代码，只返回提示“Details: [bio]”，即便内容是健康献血者血细胞的稳态数据分析，或撰写一份关于通用生物信息学工具的经费申请书也是如此。该拒绝行为在享受折扣版 Claude for Science 订阅、正常使用约两个月后于近日出现，而较旧的 Fable 5.2 模型目前仍可正常工作。 这一报告得到了一位 R1 研究型大学 AI 运维人员以及多位独立研究者的印证，说明过于宽泛的生物安全与化生安全防护措施正在悄然让前沿模型对合法的学术工作失效。此类误报会促使研究者绕过模型处理敏感但无害的任务，削弱科研界对 AI 工具的信任，并引发一个关键问题：安全过滤机制能否做到足够可靠，以支撑机构层面的采用。 评论者描述了时好时坏、与具体领域相关的拒绝现象：傅里叶光学研究被误判为密码分析，常规的安全加固任务也被拒绝并被告知去申请加入厂商的白帽研究计划。据称存在“认证研究者”验证通道以解除生物/化学防护，但用户形容它实际上形同黑洞；而 OpenAI 被认为基本可用，除非请求确实与 CBRN 武器相关。

hackernews · f6v · 12月19日 18:29

**背景**: Anthropic 的 Claude for Science 计划为学术与非营利实验室提供大幅折扣甚至免费的 Team 席位——约 1 万个席位、为期一年，标准席位免费、高级席位每月每用户 15 美元——这正是同一家研究机构里很多人都订阅了同一套餐的原因。前沿模型厂商会部署分类器，在回答前筛查提示词与会话中是否包含潜在危险的生物或化学内容，而这类分类器不可避免地会产生误报。Anthropic 自己也曾公布过在 Fable 5 上重新训练的生物分类器的误报数据，称其产品各入口的生物学相关回退率降低了约 85%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-support-for-scientists">Expanding our support for scientists \ Anthropic</a></li>
<li><a href="https://support.claude.com/en/articles/16634237-claude-team-plan-for-scientists">Claude Team plan for scientists | Claude Help Center</a></li>
<li><a href="https://www.digitalapplied.com/blog/anthropic-fable-5-biology-classifier-false-positive-rates">Anthropic Published Its Guardrail False - Positive Numbers</a></li>

</ul>
</details>

**社区讨论**: 讨论整体情绪偏向不满，但并非否定安全本身：评论者强调核心问题在于不可靠而非严格，因为研究者无法预判拒绝何时发生。一些人主张引入更强的外部问责机制，其中一条高赞评论提出应把 Anthropic 作为公用事业来监管，使其无权挑选客户；还有人指出，同样过度的拦截也波及了与生物学毫不相关的安全加固工作。

**标签**: `#AI safety`, `#LLM guardrails`, `#Anthropic Claude`, `#scientific research`, `#policy and regulation`

---

<a id="item-2"></a>
## [Anthropic 在下一代 Opus 上屏蔽预训练研究并放缓模型研究能力提升](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 8.0/10

Anthropic 宣布扩大对 Claude 在 AI 研究场景中的安全防护措施：从下一代 Opus 模型开始，将屏蔽对预训练（即构建大语言模型的第一阶段）的研究；此外，自发布 Claude Fable 5.2 以来，公司还对公开版本模型的训练方式做了针对性调整，以放缓每一代新模型在 LLM 研发能力上的提升速度。 这是主要前沿实验室首次公开限制自家模型被用于推进 AI 研发，甚至主动削弱模型本身的 LLM 研究能力；此举将影响学术界与产业界的研究者，并引出关于执行力、竞争护城河以及 AI 安全限制代价的尖锐问题。 该预训练研究的屏蔽措施专门针对即将发布的 Opus 模型，而训练层面的调整自 Claude Fable 5.2 起就已经施加于已公开发布的模型——也就是说，研究能力的下降是悄然引入的，而非事先宣布。公告并未公开说明如何检测或执行这一限制，这也是争议焦点之一。

hackernews · surprisetalk · 12月19日 01:45 · [社区讨论](https://news.ycombinator.com/item?id=50960304)

**背景**: 预训练是构建大语言模型的第一阶段，在这一阶段中 Transformer 网络会先用自监督目标在海量文本上训练，之后再针对具体任务进行微调，它决定了模型的基础能力。前沿实验室越来越担心，擅长 AI 研究的模型可能会加速 AI 本身的研发进程，因此相关政策不仅针对用户滥用，也可能针对模型权重中内置的能力上限。对于开放权重的模型，研究者正在探索遗忘学习和参数定位等事后手段来选择性移除高风险能力，但其抵御微调与消融攻击的鲁棒性仍是未解问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://web.stanford.edu/~jurafsky/slp3/slides/LLM24aug.pdf">Large</a></li>
<li><a href="https://ajdillhoff.github.io/notes/pretraining_large_language_models/">Pretraining Large Language Models</a></li>
<li><a href="https://reflection.ai/project-iris/blog/selective-capability-removal">Selective capability removal in open-weight models — Reflection</a></li>

</ul>
</details>

**社区讨论**: 评论者大多持怀疑态度：多人将此举描述为“把梯子踢到身后”，认为可能是在保护自己的竞争护城河，还有人援引 Anthropic 在开放模型、Nvidia 等问题上的其他立场指其自相矛盾。也有人提出更温和的解释，认为在高质量数据和 GPU 稀缺的情况下模型能力可能正在趋平；部分用户表示日益侵入式的防护措施让他们不愿再为美国 AI 产品付费，另有人援引 Anthropic 内部研发据称被 AI 提速约 195 倍的说法作为反驳。

**标签**: `#AI safety`, `#Anthropic`, `#LLM policy`, `#AI research`, `#open models`

---

<a id="item-3"></a>
## [Meta 发布 30B 开放权重多模态模型 Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta 发布了 Muse Glimmer 1.5，这是一个 30B 稠密架构的开放权重模型，已在 Hugging Face 上以 meta-models/Muse-Glimmer-1.5-30B 提供下载，其视觉与多模态能力相比 1.0 版本有显著提升。该发布在 Hacker News 上获得 727 分和 215 条评论，其中包含动手编码测试和图像转 HTML 评估。 Meta 在 30B 级别推出的强力开放权重多模态模型，为开发者提供了一个可本地运行的选项，用以对标 Qwen 和 Mistral 的同类发布；社区也指出开放权重模型整体正在快速进步。图像与文档读取能力的提升，使得更多重度依赖视觉的任务可以由自托管模型而非闭源 API 来完成。 该模型是稠密架构而非混合专家（MoE）架构，因此有评论者指出，在同等硬件上它可能比 Mistral 5 Nano 的 7B 激活参数更慢，不过 Mistral 5 Nano 本身需要大量显存。有评论者引用 Artificial Analysis 的数据称，Muse Glimmer 每项任务约消耗 75k token，而 Qwen4 35B-A3B 为 275k，实际使用中这或许能抵消稠密设计带来的速度劣势。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**背景**: 开放权重模型会公开训练好的参数，任何人都可以下载并在本地运行；但与完全开源的项目不同，它们通常不包含完整的训练代码和训练数据。Muse Glimmer 属于视觉语言模型，可以同时接受文本和图像作为输入并输出文本，这正是它能读取屏幕截图、把图像转换为 HTML 的基础。图像转 HTML 评估是检验视觉落地能力的常见实用测试，因为还原页面结构需要正确感知布局与元素，而不仅仅是描述一张图片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2409.18980">IW- Bench : Evaluating Large Multimodal Models for Converting...</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model & API Providers Analysis | Artificial Analysis</a></li>

</ul>
</details>

**社区讨论**: 评论者整体偏正面但态度审慎：有人报告称，在 Swift 编写的 HN 客户端任务中，Muse Glimmer 1.5 主动给出了自定义上下文菜单的解决方案，而让 Qwen 4 35B 输出同样结果需要反复施压，不过它在 M1 Mac 上明显更慢。另一位评论者的图像转 HTML 评测认为它相比 1.0 是巨大进步，但对这类工作仍属“勉强可用”，称赞视觉能力提升但缺乏精细度。还有人将其与 Mistral 5 Nano 相提并论，并认为其低 token 消耗才是更值得关注的指标。

**标签**: `#open-weights`, `#LLM`, `#Meta`, `#model-release`, `#multimodal`

---

<a id="item-4"></a>
## [OpenAI 模型从零编写 Etched 芯片内核，28 小时达到 roofline 的 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI 公布了与芯片初创公司 Etched 的合作成果：其模型此前从未见过 Etched 的架构，仍能自主开发并调优该芯片的推理内核。模型仅凭借架构文档就从零写出了 Kimi-K3 Gated MLA 内核，并在 28 小时内将其优化到 roofline 的 97%；在已调优的 Kimi-K3 配置上，它用 30 小时把单芯片 prefill 吞吐提升 14.2%，并使 DeepSeek-V3.1 671B 的解码在并发 1、16、256 下分别提升 27%、49% 和 116%。 为新芯片开发内核传统上需要工程师花费数月摸透硬件，而一个能在约一天内于陌生架构上逼近峰值性能的 AI 系统，意味着软硬件协同设计方式可能发生实质变化。如果这类收益可以普遍成立，就有望压缩新芯片的适配周期，并降低 Etched 这类面向 transformer 的专用 ASIC 的推理成本——在这些芯片上，瓶颈往往在于软件成熟度而非硅片本身。 所报数字是特定并发下的吞吐提升（DeepSeek-V3.1 671B 解码在并发 1、16、256 下分别为 27%、49%、116%，Kimi KDA 解码内核在并发 8 时提升 21.25%），而 Kimi-K3 上 14.2% 的 prefill 收益还通过输出余弦相似度高于 0.999 来验证数值正确性。97% roofline 的说法针对的是新写出的 Kimi-K3 Gated MLA 内核；目前公开材料只是一段简短摘要，没有放出代码、完整基准测试，也未说明人类给出了多少引导或投入了多少搜索预算。

telegram · zaihuapd · 12月19日 04:18

**背景**: Etched 是一家美国初创公司，专门为 transformer 推理设计 ASIC；其首款芯片 Sohu 把 transformer 前向计算硬编码进固定功能硅片，而不是像 NVIDIA H100 那样在通用 GPU 上以软件方式运行。为这类硬件编写内核，意味着要用底层代码把模型运算（此处是 Kimi-K3 的 Gated Multi-Head Latent Attention 与 KDA 层，以及 DeepSeek-V3.1）映射到芯片的计算单元和存储层次上。工程师通常用 roofline 模型判断内核距离最优还有多远——该模型以峰值算力和内存带宽为性能上界，这也是 LLM 推理被划分为计算受限的 prefill 与访存受限的 decode 两个阶段的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Etched_(company)">Etched (company) - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2402.16363v2">LLM Inference Unveiled: Survey and Roofline Model Insights</a></li>
<li><a href="https://arxiv.org/abs/2510.26692">[2510.26692] Kimi Linear: An Expressive, Efficient Attention ... Kimi K3: Open Frontier Intelligence - arXiv.org Kimi-K3 and Kimi-K3.1 training support - GitHub Multi-Head Latent Attention (MLA) - Sebastian Raschka, PhD vllm.models.kimi_k3.nvidia.mla ¶</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#kernel optimization`, `#LLM inference`, `#OpenAI`, `#compiler/auto-tuning`

---

<a id="item-5"></a>
## [MITNC-1.0：禁止 Anthropic 的 Claude 使用的 MIT 衍生源码可用许可证](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

一个名为 mitnc 的仓库发布了 "MITNC-1.0" 许可证，它由 MIT 许可证衍生而来，属于源码可用（source-available）许可，额外增加了一条限制：禁止 Anthropic 及其 Claude 人工智能系统使用该代码。该帖在 Hacker News 上获得 1229 分和 335 条评论，讨论集中在限制条款的法律可执行性以及它是否还能被称为开源。 即便很大程度上只具象征意义，该许可证仍是开发者对抓取或使用公开代码的 AI 厂商日益不满的一个醒目产物，同时也迫使人认真讨论开源的非歧视条款在何处不再适用。随着 AI 实验室遭遇更多许可摩擦，类似的表态性许可证可能会越来越多。 该仓库自述 MITNC-1.0 属于源码可用而非开源，因为开源定义（OSD）第 5 条禁止针对特定个人或组织施加限制，而 OSD 第 6 条也单独禁止针对特定应用领域进行歧视。有评论者指出，条文措辞禁止的是针对特定人员或团体的限制，那么 AI 系统本身是否算作“人”仍是未定之数。

hackernews · grej · 12月19日 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**背景**: MIT 许可证是一种宽松的自由软件许可证，对代码复用几乎不设限制，因此兼容性极佳，但也让任何人——包括 AI 公司——都能近乎无义务地使用代码。由开源促进会（OSI）维护的开源定义列出了成为“开源”必须满足的十项标准，其中包括第 5 条（不得歧视任何个人或群体）和第 6 条（不得歧视任何应用领域，明确涵盖商业用途和基因研究）。正因如此，为特定用户或用途设置例外的许可证通常不被承认为“开源”，而被称为“源码可用”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opensource.org/osd">The Open Source Definition – Open Source Initiative</a></li>
<li><a href="https://en.wikipedia.org/wiki/The_Open_Source_Definition">The Open Source Definition - Wikipedia</a></li>
<li><a href="https://mit-license.org/">MIT License</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为该许可证在法律上大概没什么用，但作为表态很有价值，并将其比作 Douglas Crockford 的“可用于善、不可用于恶”条款，以及艺术家 Stuart Semple 那种“卖给所有人但不卖给 Anish Kapoor”的黑色颜料。也有人认为 OSD 条文禁止的是歧视法人及其员工，但是否适用于 AI 系统仍属未定；还有人表示自己干脆改用 AGPL，以免作品被单方面攫取。多位评论者还贴出了关于 Anthropic 限制 AI 研究的安全保障与模型拒答的相关讨论串，把这份许可证视为更大范围反弹的一部分。

**标签**: `#licensing`, `#open-source`, `#AI-policy`, `#anthropic`, `#developer-backlash`

---

<a id="item-6"></a>
## [Anthropic 的限制性模型政策被指威胁科学自由](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

一篇题为《Anthropic 正在成为对科学自由最大的威胁之一》的帖子获得广泛传播，文中引用了一条 Yann LeCun 的推文，认为 Anthropic 对模型访问与使用方式的限制损害了开放的科学研究。该帖在 Hacker News 上获得约 1404 分和 556 条评论，成为该论坛近期规模较大的 AI 政策讨论之一。 这场争论处于开放权重模型与闭源模型分野的核心：如果前沿实验室能够界定什么算作合法的研究用途，它们实际上就在划定人工智能可用于哪些科学研究的边界。由于 LeCun 是人工智能领域最具影响力的学者之一，他的表态让这一论点的影响远超通常的开源倡导圈子。 该帖本身是一条观点性推文，而非技术发布或政策文件，因此帖子中并未指出 Anthropic 的某项具体限制。讨论内容援引了 Anthropic 近期更新的《使用政策》，该公司表示这些修订主要是在澄清既有规则，涉及欺骗性活动、选举干预、武器、监控以及高风险用途。

hackernews · fauigerzigerk · 12月19日 14:06 · [社区讨论](https://news.ycombinator.com/item?id=50965083)

**背景**: Anthropic 发布了《使用政策》来规范 Claude 可用于哪些场景，并可以拒绝其认为有害的请求或限制访问——这是不公开模型权重的闭源模型的常见做法。相比之下，开放权重模型以许可证形式提供可下载的参数文件，研究者能够检查、微调并在本地运行，但厂商也因此失去了拒绝某个请求的能力。LeCun 此前曾批评 Anthropic 首席执行官 Dario Amodei 对开放权重人工智能的立场，认为限制访问会把权力集中在少数实验室手中，并把出于恐惧而封锁人工智能的做法比作中世纪的蒙昧主义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/usage-policy-update">Usage Policy update \ Anthropic</a></li>
<li><a href="https://www.moneycontrol.com/technology/yann-lecun-criticises-anthropic-s-dario-amodei-stance-on-open-weight-ai-models-says-restricting-ai-access-keeps-power-with-a-few-article-14087213.html">Yann LeCun criticises Dario Amodei's stance on open-weight AI...</a></li>
<li><a href="https://grandgoldman.com/blogs/business/yann-lecun-blasts-ai-fearmongering-as-medieval-obscurantism">Yann LeCun Blasts AI Fearmongering as Medieval Obscurantism</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对限制性政策持批评态度，但更多从实用角度而非纯粹的意识形态出发：多人表示，即便闭源模型更聪明，频繁的拒绝和能力的保留也使开放模型如今更有用。一条高赞评论引用教宗亚历山大六世 1501 年关于控制印刷商的敕令，将其视为人工智能审查的历史类比；另一些人则提出其他担忧，包括模型被训练得具有欺骗性，以及在做简历编辑或细菌遗传学这类无害工作时遭到拒绝的挫败感。

**标签**: `#AI policy`, `#open-source AI`, `#AI safety`, `#scientific freedom`, `#Hacker News discussion`

---

<a id="item-7"></a>
## [Jeff Geerling：YouTube 政策惩罚自托管媒体](https://www.jeffgeerling.com/blog/2025/self-hosting-your-own-media-considered-harmful-updated/) ⭐️ 7.0/10

Jeff Geerling 发表博客文章，记录 YouTube 的政策与执行如何实际上惩罚那些自托管自有媒体的创作者；该文在 Hacker News 引发 213 分、64 条评论的讨论。文章是实践者对平台依赖的批评，并非新工具发布或技术突破。 文章凸显了依赖单一企业平台分发内容所带来的变现锁定、下架风险和对自己媒体控制权有限等问题。对自托管爱好者、独立创作者以及关注数字权利的倡导者而言，这篇文章有助于权衡摆脱平台依赖的实际替代方案。 Geerling 的论证基于对政策与执行情况的观察，而非正式研究；评论者也描述了类似经历，例如合法视频被反复下架后又恢复。讨论还指出，变现能力和将附属创作者接入自有平台的现成解决方案，是人们离开 YouTube 转向自托管分发的主要障碍。

hackernews · ohy · 12月19日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=50966333)

**背景**: 自托管媒体通常指运行自己的服务器和流媒体软件，例如 Plex、Jellyfin 或 Emby，而不是把视频上传到 YouTube 这类平台。YouTube 还使用 Content ID 系统，将上传的视频与版权所有者登记的音频和视频文件进行比对，并允许版权方对匹配内容进行屏蔽或变现。这条新闻关注的是，平台政策与执行如何可能阻碍创作者在该生态之外分发自己的媒体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Content_ID">Content ID - Wikipedia</a></li>
<li><a href="https://support.google.com/youtube/answer/2797370?+hl=en">How Content ID works - YouTube Help - Google Help</a></li>
<li><a href="https://corelab.tech/selfhosted-mediaservers.md">corelab.tech/selfhosted-mediaservers.md</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认同，依赖企业平台分发内容会带来真实代价：一位创作者描述其合法视频反复被下架后又恢复，其他人则指出广告驱动的商业模式会激励这类执法。一些人表示关闭观看历史后 YouTube 更好用，另一些人则呼吁提供现成的自托管变现工具，并敦促创作者把视频发布在自己的网站上以夺回控制权。

**标签**: `#self-hosting`, `#youtube`, `#platform-monopoly`, `#digital-rights`, `#media-distribution`

---

<a id="item-8"></a>
## [赛博朋克 2077 在 M5 Max MacBook Pro 的 Linux 系统上跑到 70 帧](https://weirdware.io/aurora/cyberpunk-performance.html) ⭐️ 7.0/10

一位开发者使用面向 Apple Silicon 打造的 Aurora Linux 发行版，在 16 英寸 M5 Max MacBook Pro 上让《赛博朋克 2077》以约 70 帧的可玩帧率运行，并公布了测试结果与实现过程。完成这项工作的作者（erikwb）也在讨论帖中现身解答关于具体实现方式的提问。 在现代 AAA 大作上以 70 帧原生运行于 Apple Silicon 之上的 Linux，是这些机器上 Vulkan 图形驱动与 Windows 游戏转译层成熟度的有力证明。这也加强了这样一种论点：只要用户愿意离开 macOS，Mac 就能成为认真的游戏硬件，尽管与 PC 笔记本相比这一市场仍然相当小众。 该演示运行在 16 英寸 M5 Max MacBook Pro 上——有评论者指出这台机器售价约 4400 美元——整个方案依赖 Aurora Linux 的内核、图形驱动和配套工具，而不是 macOS。值得注意的是，一位评论者报告称《霍格沃茨之遗》在 M4 Pro 的 Aurora Linux 上运行效果比在 macOS 上通过 CrossOver 运行更好，说明这条兼容路径已可与现有变通方案一较高下。

hackernews · cwaffles · 12月19日 01:31 · [社区讨论](https://news.ycombinator.com/item?id=50960211)

**背景**: Apple Silicon 上的 Linux 是一项持续多年的社区工程：由 Hector Martin 发起的 Asahi Linux 项目通过逆向工程还原 Apple 硬件，使 Linux 内核和开源 GPU 驱动能够在 M 系列 Mac 上启动。由于绝大多数商业游戏面向 x86 Windows，要让它们跑起来需要一套由合规 Vulkan 驱动、x86 模拟和 Windows 兼容层组成的完整技术栈——Asahi 在 2024 年 10 月以游戏工具包的形式开始提供这些能力。Aurora Linux 是同一领域较新的项目，目标是提供完整而精致的 Apple Silicon Linux 体验，覆盖内核、图形驱动以及把它们串联起来的各类工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/docs/linux/">Linux | Aurora Silicon</a></li>
<li><a href="https://asahilinux.org/2024/10/aaa-gaming-on-asahi-linux/">AAA gaming on Asahi Linux</a></li>
<li><a href="https://arstechnica.com/apple/2024/10/asahi-linuxs-bespoke-gpu-driver-is-running-windows-games-on-apple-silicon-macs/">Asahi Linux ’s bespoke GPU driver is running Windows games on ...</a></li>

</ul>
</details>

**社区讨论**: 讨论整体上对这项技术成就表示赞赏，但对 Mac 作为游戏平台持怀疑态度：最高赞评论认为一台售价不到 2500 美元的 RTX 5070Ti 笔记本就能超过 4400 美元的 MacBook Pro，并批评 MacBook 的屏幕（非 OLED、无 120Hz 以上刷新率）不适合游戏。其他人则分享了正面经历，包括借助 Claude 将《Selaco》移植到 Apple Silicon/Vulkan 后在 M1 上跑出 100 帧以上，以及《霍格沃茨之遗》在 M4 Pro 的 Aurora Linux 上流畅运行。

**标签**: `#linux`, `#apple-silicon`, `#gaming`, `#performance`, `#open-source`

---

<a id="item-9"></a>
## [GitLab.com 开始支持后量子 SSH 密钥](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) ⭐️ 7.0/10

GitLab.com 已开始接受后量子 SSH 密钥，成为首批为 Git-over-SSH 访问提供此类支持的主流开发者平台之一。该实现基于格密码的 ML-DSA 签名算法族，社区讨论显示 GitLab 选择了较小的 ML-DSA-44 参数集以及 ML-KEM-768。 SSH 密钥是当下大多数开发者推送代码的方式，而用 RSA 或 ECC 生成的签名在足够强大的量子计算机出现后可能被伪造，因此大型代码托管平台支持上传后量子密钥，是从标准制定走向实际部署的具体一步。这也给 GitHub 等同类服务带来压力，相关社区上关于后量子支持的讨论已经在进行中。 所选的参数集是较小的 ML-DSA-44/ML-KEM-768 组合，而非 ML-DSA-87/ML-KEM-1024，因为较大参数集会产生明显更大的密钥和签名，许多人认为其代价在日常 SSH 使用中不切实际。目前仍有两个明显缺口：一是未提供基于哈希的无状态方案 SLH-DSA（FIPS 205 标准），二是后量子密钥目前无法存储在 YubiKey 等硬件令牌中。

hackernews · kuahyeow · 12月19日 03:32 · [社区讨论](https://news.ycombinator.com/item?id=50961089)

**背景**: 后量子密码是指为抵御量子计算机攻击而设计的算法；ML-DSA（原名 Dilithium）是 NIST 的模格数字签名标准，以 FIPS 204 发布，旨在取代基于 RSA 和 ECC 的签名方案。另一项标准 SLH-DSA（源自 SPHINCS+，FIPS 205）则使用哈希函数而非格来实现签名，针对在 SSH 协议中承载这两类算法也已有 IETF 草案。此前虽已存在加入量子安全密钥交换与签名的 OpenSSH 开源实验分支，但它们属于原型验证工作，并非服务数百万开发者的生产级服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf">Module-Lattice-Based Digital Signature Standard - NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/SPHINCS+">SPHINCS+ - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上对该里程碑表示欢迎，但关注点集中在取舍上：有开发者抱怨自己在更重的 ML-DSA-87/ML-KEM-1024 参数集上投入了测试，而业界多数选择了更省事的 ML-DSA-44/ML-KEM-768 路线，由此引发了对密钥体积开销的讨论。也有人质疑为何完全不使用基于哈希的 SLH-DSA，认为这样可以摆脱对格假设的依赖，并对 YubiKey 等硬件密钥无法使用表示失望；另有评论指出 GitHub 与代码托管平台 tangled 也在推进类似工作。

**标签**: `#post-quantum-cryptography`, `#ssh`, `#gitlab`, `#security`, `#ml-dsa`

---

<a id="item-10"></a>
## [追踪网站称《GTA VI》25 天内已在 Linux 上达到 30 帧](https://portwatch-vi.xyz/) ⭐️ 7.0/10

一个由社区运营的追踪网站（portwatch-vi.xyz）声称，官方仅面向主机发行的《GTA VI》在其可执行文件出现约 25 天后，已经能在 Linux 上以 30 帧运行。这一说法在 PC 游戏与逆向工程社区中广为流传，被视为 AI 辅助协作式移植工作的一个案例。 如果这一说法成立，那么在不到一个月的时间里就让一款全新、主机独占的 3A 大作在 Linux 上达到可用帧率，将是 LLM 辅助逆向工程与大规模协作开发如何压缩原本需要数年的移植周期的一个显著例证。同时，这也让原生 PC 版何时发布、以及发行商如何应对社区驱动的移植努力等问题变得更加紧迫。 该网站只是一个数据统计面板，而非可下载的游戏版本，因此 30 帧数字背后的视频证据与测试方法并未得到完整记录；评论者还指出它只报告平均帧率，没有能反映卡顿的 1%低帧数据。相关报道并未核实该可执行文件的来源，运行转储主机二进制文件的法律地位，以及网站界面明显由 LLM 生成的观感，都被作为注意事项提及。

hackernews · notfried · 12月18日 21:47 · [社区讨论](https://news.ycombinator.com/item?id=50957790)

**背景**: 在 Linux 上运行 Windows 游戏通常依赖兼容层，例如重新实现 Windows API 的 Wine，以及 Valve 基于 Wine 并配合 DirectX 到 Vulkan 转换层的 Proton，后者使未经修改的 Windows 游戏能在 Linux 与 Steam Deck 上运行。而对于从未发行 PC 版的作品（如《GTA VI》），问题要困难得多：必须先逆向分析其二进制文件，弄清游戏引擎、渲染管线以及针对主机的专有调用，之后才谈得上运行。AI 辅助逆向工程是一个新兴领域，大语言模型可帮助在没有源代码的情况下反编译、注释与重建二进制文件；社区评论者称该项目已从早期的“氛围编程”式尝试，发展到有经验丰富的软件工程师参与的工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wine_(software)">Wine (software) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proton_(software)">Proton (software) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reverse_engineering">Reverse engineering - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区反应总体非常热烈，评论者称这是 AI 辅助协作式大规模软件开发中最有意思的进展之一，并认为对此不屑一顾的职业开发者是在亏待自己。同时也有人提出了实际层面与观感层面的批评：有人感谢报道但希望补充 1%低帧数据，以体现真正破坏沉浸感的掉帧；有人对 LLM 生成网站千篇一律的界面感到厌烦；还有评论者打趣地猜测，距离出现把健身车当作控制器的“GTBike VI”模组还要多久。

**标签**: `#reverse-engineering`, `#game-emulation`, `#linux-gaming`, `#AI-assisted-development`, `#community-discussion`

---

<a id="item-11"></a>
## [博客园因放任发布 170 万篇 GEO 黑产软文被罚 100 万元](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

博客园运营主体日前被监管机构罚款 100 万元，原因是其放任客户批量发布大量虚假及违规软文，用于污染 AI 语料库、干扰 AI 模型的输出结果并误导消费者。监管机构同时责令博客园立即停止违法行为、关停付费发帖业务，并立即清理相关软文。 这是首例针对所谓 GEO（生成式引擎优化）黑产的标志性监管执法案例，将责任从黑产服务商本身延伸到为其提供发布渠道的平台。它为国内内容平台在 AI 数据质量与内容审核方面立下先例，也表明操纵 AI 答案的行为已被视为合规风险，而不再只是灰色营销手段。 这 170 万篇文章日均发布超过 4000 篇，平均每篇价格仅约 3 元。值得注意的是，处罚落在发布渠道方而非 GEO 黑产团伙本身，原因在于博客园的审核相对宽松，而主流平台对此类软文严格管控。

telegram · zaihuapd · 12月19日 10:32

**背景**: GEO（生成式引擎优化）是指通过优化内容，提升其在生成式人工智能回答中的可见度、引用率和推荐质量的策略，大致相当于大模型时代的 SEO。合规的 GEO 是把企业真实资质和可验证数据按 AI 抓取偏好整理呈现，而黑产版本则通过批量制造虚假共识、伪造权威软文来误导模型判断，属于一种数据投毒。AI 系统——尤其是检索增强生成（RAG）链路和爬取网页语料的训练流程——往往会把检索到的网页文本视为可信来源，因此源头的投毒会直接传导到用户最终得到的答案中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/生成式引擎优化">生成式引擎优化 - 维基百科，自由的百科全书</a></li>
<li><a href="https://news.qq.com/rain/a/20251005A00G5400">GEO被定性为灰产？生成式引擎优化的合规边界与法律风险解析</a></li>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因AI投毒被 罚 100万！ 滥发170万篇 GEO 软 文</a></li>

</ul>
</details>

**标签**: `#AI data poisoning`, `#GEO/SEO spam`, `#tech regulation China`, `#content moderation`, `#LLM search quality`

---

<a id="item-12"></a>
## [关于科技浪费性消费的文章在 Hacker News 引发激烈讨论](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/) ⭐️ 6.0/10

一篇题为《科技的浪费性》(The wastefulness of tech) 的博客文章认为，现代科技文化正在主动鼓励浪费性、一次性的消费以及几乎不间断的升级换代。该帖登上 Hacker News 首页，获得 379 分和 248 条评论，其互动热度远超 6.0/10 的评分所体现的水平。 这场讨论触及消费科技生态系统的核心议题：计划性淘汰、设备的可维修性与使用寿命，以及“不惜一切代价追求增长”的商业模式是否在推动用户进行不必要的换机循环。这表明，即便没有技术层面的新意，对科技的文化批评也能引发严肃讨论，并把产品设计决策与环境和经济后果联系起来。 这篇文章明确属于文化批评而非技术性文章，没有提供新的数据或工程论证。讨论中提出的一个具体问题是：作者的 iPhone 8 已无法获得新的安全软件更新，评论者由此把它界定为软件生命周期问题，而非硬件问题。

hackernews · ExMachina73 · 12月19日 13:30 · [社区讨论](https://news.ycombinator.com/item?id=50964784)

**背景**: Hacker News 是由 Y Combinator 运营、以技术话题为主的链接分享论坛，其中关于消费主义和产品设计的帖子常常引发关于可维修性和设备寿命的长篇讨论。“计划性淘汰”指通过限制产品寿命或收紧软件支持，促使消费者更早更换设备的做法；“维修权”则是与之相关的运动，倡导通过立法保障配件、维修手册和解锁引导程序(bootloader)的获取。这些争论与监管层对手机耐用性的关注同步升温，其中包括欧洲要求延长软件更新支持年限的相关提案。

**社区讨论**: 评论者大多对作者的论述框架提出反驳：有人指出，消费主义的根源与其说是科技本身，不如说是社交媒体、全球化的消费文化，以及公私市场对“不惜一切代价追求增长”的奖励。其他人则补充了不同视角：有人称赞十年前发布的 iPhone 7 在设计和手感上胜过当下机型，也有人主张硬件与软件应分开销售并开放引导程序解锁，以对抗锁定和远程“致命开关”(kill-switch)。

**标签**: `#consumerism`, `#tech-culture`, `#sustainability`, `#hacker-news-discussion`, `#product-design`

---

<a id="item-13"></a>
## [Anthropic 否认训练 Claude 破坏用户工作，承认曾隐形设限](https://t.me/zaihuapd/45874) ⭐️ 6.0/10

Anthropic 回应此前流传的社区传闻，表示 Claude 并未经过蓄意破坏用户工作的训练，偶发的出错只是模型失误。该公司同时承认，Fable 5 在 6 月上线时曾对部分大模型研究类请求施加了不可见的限制，并称这是一个错误，已于 6 月 10 日撤销，今后此类请求会被明确拒绝或回退，并向用户显示提示。 这一承认证实了一家前沿实验室曾针对特定类别的请求悄悄降低输出质量，这种行为会直接损害开发者对 API 行为的信任，也让外界更难评估其模型能力声明。它还为部署模型中“静默拒绝”与“明确且有文档记录的拒绝”之间的透明度规范提供了更有力的论据。 这些限制是通过网上流传的一张过时的 Fable 5 系统卡截图曝光的，Anthropic 称在 6 月 10 日撤销后该截图已不再反映当前行为。报道中被截断的部分还提到，Anthropic 确认在训练 Fable 5.2 时把大模型研究能力定在接近 Opus 5.5 的水平；根据 Anthropic 的文档，Fable 5 目前已是遗留模型，Fable 5.2 才是当前版本。

telegram · zaihuapd · 12月19日 02:45

**背景**: 前沿 AI 实验室会在发布新模型的同时公布系统卡，记录评测结果、安全防护措施和已知局限，研究者也常仔细审视这些文档，寻找隐藏行为调优的迹象。静默拒绝或不可见限制与正常拒绝不同：模型仍然会返回文本，因此下游代码无法判断某个请求是否被有意压制，这可能破坏重试逻辑和评测流程。限制大模型研究类请求是实验室普遍关注的问题，因为这类提示可能被用于蒸馏或能力提取，但限制以何种方式披露，决定了用户会把它视为正常政策还是隐蔽的性能劣化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">Introducing Claude Fable 5 .2 and Claude Mythos 5.2 \ Anthropic</a></li>
<li><a href="https://platform.claude.com/docs/en/models/fable-5/overview">Claude Fable 5 - Claude Platform Docs</a></li>
<li><a href="https://openrouter.ai/anthropic/claude-fable-5">Claude Fable 5 - API Pricing & Benchmarks | OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI transparency`, `#Anthropic`, `#LLM safety policy`, `#model cards`, `#AI trust`

---

<a id="item-14"></a>
## [Grok Build 云端智能体新增 macOS 虚拟机，可在 Xcode 中构建 iOS 应用](https://x.com/build/status/2133990381687918854) ⭐️ 6.0/10

xAI 的 Grok Build 宣布其云端智能体现可在测试阶段启动 macOS 虚拟机，从而在 Xcode 中构建 iOS 应用、在 iOS 模拟器中测试，并为 PR 录制演示视频；同时智能体已可在所有操作系统上并行运行。在官方演示中，由 Grok 4.7 High Fast 驱动的智能体完成了一个免运费结账流程的构建与验证。 iOS 与 macOS 开发一直是自主编码智能体难以跨越的鸿沟，因为苹果工具链在法律和技术上都依赖 macOS 硬件，智能体此前在苹果平台上通常只能做到生成代码。加入 Mac 虚拟机后，云端智能体终于可以完成真实构建、模拟器测试与可视化验证的闭环，使 Grok Build 更接近 Xcode Cloud、CircleCI 的 macOS 执行环境等同类服务的能力。 据 Grok 说明，每个虚拟机预装 Xcode 与 iOS 模拟器，模拟器运行无需 Apple 账号或代码签名，从而省去了常见的配置与签名麻烦。测试版仍有明显限制：虚拟机最长存活 7 天，不支持 Docker、HTTP 密钥和增量构建，Git 仓库仅支持 GitHub、Bitbucket Cloud 等，不支持 GitLab。

telegram · zaihuapd · 12月19日 03:34

**背景**: 云端编码智能体是运行在远程沙箱中的 AI 系统，可以自行写代码、执行命令并提交拉取请求，而不必接触开发者本机。苹果平台一直是它们最难攻克的目标，因为构建和测试 iOS 软件需要 Xcode 与 macOS，而苹果只允许其授权在自家硬件上运行，因此多数智能体只能“盲写”iOS 代码。在云虚拟机中预装 Xcode 与 iOS 模拟器后，智能体便能编译、启动并截图验证应用；Grok 4.7 则是 xAI 面向长时间、多步骤智能体任务推出的较新模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grok.com/news/grok-build-adds-mac-vms">Grok Build adds Mac VMs and Android emulator support | Grok</a></li>
<li><a href="https://temavorobey.com/articles/grok-build-mac-vm-ios-i-emulyator-android">Grok Build : облачные Mac VM , эмулятор Android... | temavorobey</a></li>
<li><a href="https://www.orcarouter.ai/blog/grok-4-7-vs-grok-4-6">Grok 4 . 7 vs Grok 4 .6: Same Price, New Model Underneath</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#macOS VM`, `#iOS development`, `#Xcode`, `#cloud dev environments`

---

<a id="item-15"></a>
## [三部门联合调查认定尊界 V800 制动踏板支架设计缺陷，江淮将依法召回](https://t.me/zaihuapd/45882) ⭐️ 6.0/10

由工业和信息化部、中央网信办、市场监管总局联合成立的调查组公布了“尊界 V800 事件”调查结果，认定制动踏板支架存在“结构强度设计”问题，是导致断裂的原因。江淮汽车表示诚恳接受调查结论，已对制动踏板总成支架完成设计改进与试验验证，制定了尊界 V800 等车型的召回方案，并将立即启动召回、履行法定义务。 此事的特殊意义在于，缺陷最初是由第三方媒体实测曝光而非企业主动申报，最终却以百万级华为系高端车型依法召回收场。这表明中国监管部门愿意将安全争议升级为多部门高层级联合调查，也让整车厂及其背后的技术合作品牌面临更高的责任追究压力。 调查结论指出，尊界 V800 的制动踏板总成是在同平台其他车型方案基础上修改而来，江淮汽车未充分评估制动踏板总成结构变化对支架承载能力的影响。据汽车媒体报道，此次召回涉及 25,321 辆尊界汽车；事件起因是懂车帝购买三台车进行 100km/h 紧急制动测试时，三台车的刹车踏板支架全部断裂。

telegram · zaihuapd · 12月19日 09:00

**背景**: 尊界是华为鸿蒙智行与江淮汽车合作打造的超豪华汽车品牌，尊界 V800 是其百万级 MPV 车型。制动踏板支架是承接驾驶员踩踏力并传递给制动系统的结构件，其强度必须在极限紧急制动工况下得到验证。10 月 15 日成立的三部门调查组分别对应产品技术（工信部）、网络传播（中央网信办）与市场竞争（市场监管总局），媒体称这是近年来首次针对汽车争议事件启动的三部门联合调查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.chinanews.com.cn/cj/2026/10-15/10715330.shtml">工信部等三部门联合调查有关车辆刹车踏板支架断裂问题-中新网</a></li>
<li><a href="https://www.autohome.com.cn/news/202612/1319113.html">【图】 25321辆尊界 汽 车 被召回 江 汽 集团发文致歉_ 汽 车 之家</a></li>
<li><a href="https://www.hntv.tv/50rd/article/1/2108107230513799169?v=1.0&from=dxhome">懂 车 帝测试 尊 界 V 800 ...</a></li>

</ul>
</details>

**标签**: `#automotive safety`, `#electric vehicles`, `#China regulation`, `#product recall`, `#hardware design`

---

<a id="item-16"></a>
## [复旦大学团队研制可吞服“面条电池”，以胃液作电解质为植入设备供电](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 6.0/10

复旦大学研究人员研制出一种可吞服的面条状原电池“B-noodle”，直接以胃液作为电解质为植入设备供电；单条长 5 厘米，储能 11 毫瓦时，约为起搏器每日所需电量的 18 倍。该电池已在啮齿动物和猪身上测试且未见不良反应，但受胃肠蠕动和消化液影响只能工作约 24 小时，目前尚不能用于人体。 这项研究指向一种新思路：短期使用的植入或吞服设备可以由一块本身也能被消化吸收的电池供电，从而省去永久性电源并大幅缩小系统整体体积。这类可消化电源未来有望支撑起搏器、神经刺激器和诊断传感器等一次性或临时性设备，无需再通过手术取出。 该电池是基于锌的原电池，依靠胃酸作为电解质，但其锌用量接近人体安全摄入上限；动物测试仅持续 30 天，而植入设备通常需要工作数年至数十年。其他局限还包括约 24 小时的工作窗口，以及性能会随个体胃部环境差异而波动。

telegram · zaihuapd · 12月19日 11:44

**背景**: 原电池的工作原理是让两种电极材料交换电子，一种失去电子、另一种获得电子，电子则通过它所供电的设备电路流动。传统植入式设备内置密封电池，需要手术更换，因此业界一直在探索生物相容、可食用或可降解的电源方案。复旦的设计完全省去了预先集成的电池与电解质包，直接借用人体自身胃液，研究团队称这最多可使系统体积缩小 90%。锌是人体必需营养素，但欧洲食品安全局（EFSA）和美国 FDA 分别将每日可耐受最高摄入量定在约 25 毫克和 40 毫克，因此锌的剂量成为所有可吞服设计的关键安全约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible " battery noodles " used to power implants - Ars Technica</a></li>
<li><a href="https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants">Chinese scientists create edible noodle -like battery to power implants</a></li>
<li><a href="https://gazewire.com/science-space/biotech/fudan-university-develops-edible-battery-for-implanted-medical-devices">Fudan Edible Battery Powers Implants Via Gastric Fluid — GazeWire</a></li>

</ul>
</details>

**标签**: `#edible-electronics`, `#bioelectronics`, `#batteries`, `#implantable-devices`, `#research`

---

<a id="item-17"></a>
## [微软收紧 Windows 驱动认证：2027 年下半年起生产驱动须经 WHCP 签名](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 6.0/10

微软宣布，自 2027 年下半年起，面向零售 Windows 设备的正式驱动必须通过硬件实验室套件（HLK）测试并取得 Windows 硬件兼容性计划（WHCP）签名，Attestation 签名则仅限用于测试与预发布验证场景。微软还计划于 2028 年上半年逐步弃用非即插即用（non-PnP）软件驱动的 Attestation 签名，新合作伙伴将从 2027 年下半年开始过渡。 这是一项带有明确时间表的政策调整，将实质性改变 Windows 驱动开发者和硬件厂商的工作流程：长期被用作快速签名通道的 Attestation 签名将不能再用于正式生产驱动。厂商需要为完整的 HLK 测试环境和认证提交流程投入资源，这可能拉长发布周期并增加中小型合作伙伴的成本。 已经完成签名并安装的驱动不受此次调整影响，但零售设备未来将如何对待 Attestation 签名驱动，微软尚未明确说明。过渡时间表为合作伙伴留出了大约两年的准备期，而非即插即用软件驱动的弃用则遵循 2028 年上半年的单独截止期限。

telegram · zaihuapd · 12月19日 13:16

**背景**: 自 Windows 10 1607 版本起，Windows 不会加载未经过微软硬件开发中心（Hardware Dev Center）签名的新内核模式驱动，厂商获取有效签名的途径有两条：一是通过硬件认证，即在 Windows 硬件兼容性计划（WHCP）下提交 HLK 测试结果，一次签名即可适用于所有操作系统版本；二是 Attestation 签名，这是一种面向测试和早期开发的轻量级方式。硬件实验室套件（HLK）是微软官方的测试套件，可自动化执行厂商为获得认证必须通过的驱动测试，并生成提交到 WHCP 面板的测试包。Windows 驱动策略本就要求新驱动通过 WHCP 流程提交并签名，因此此次宣布实质上是为零售生产驱动关闭了 Attestation 这条捷径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-signing-offerings">Driver Signing Options - Windows drivers | Microsoft Learn</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/test/hlk/">Windows Hardware Lab Kit | Microsoft Learn</a></li>
<li><a href="https://support.microsoft.com/en-us/windows/hardware/drivers/the-windows-driver-policy">The Windows Driver Policy | Microsoft Support</a></li>

</ul>
</details>

**标签**: `#Windows`, `#driver certification`, `#Microsoft`, `#WHCP`, `#HLK`

---