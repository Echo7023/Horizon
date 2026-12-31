---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 32 条内容中筛选出 15 条重要资讯。

---

1. [ChatGPT/Codex 桌面端在关闭隐私开关后仍静默上传本地代码差异](#item-1) ⭐️ 9.0/10
2. [River.ai 发布 2.66 万亿参数开放权重模型 River-1-Base](#item-2) ⭐️ 8.0/10
3. [Claude Desktop 被曝向第三方追踪器 Sift 明文发送聊天标题](#item-3) ⭐️ 8.0/10
4. [xAI 发布 Grok 5：1.8 万亿参数循环 Transformer 与重写的强化学习训练栈](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg 分享用 LLM 辅助性能优化的提示词模式](#item-5) ⭐️ 8.0/10
6. [亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI、Oracle 联合支持美国政府后量子密码指导](#item-6) ⭐️ 8.0/10
7. [美国出台首部法律，禁止预测市场提供战争与恐怖主义相关合约](#item-7) ⭐️ 7.0/10
8. [非官方上游 Chromium 构建版本正式登陆 F-Droid](#item-8) ⭐️ 7.0/10
9. [ARTEX 攻击及如何阻止它们](#item-9) ⭐️ 7.0/10
10. [Claude 桌面版被曝内置 "Umber Finch" 模块，执行 153 次系统查询](#item-10) ⭐️ 7.0/10
11. [腾讯三季报：AI 资本开支飙升，WorkBuddy 日均 Token 破百万亿](#item-11) ⭐️ 7.0/10
12. [SpaceX 被指用 Anthropic 模型训练 Grok，相关访问被切断](#item-12) ⭐️ 7.0/10
13. [博客主张量化 Qwen 模型在 Mac 上本地推理已“足够好用”，Hacker News 提出质疑](#item-13) ⭐️ 6.0/10
14. [Picgrep：用 ripgrep 式查询语法搜索图片，结合 CLIP 与 OCR](#item-14) ⭐️ 6.0/10
15. [《儿童手表安全技术要求》2027 年 1 月 1 日实施，要求跨品牌可交换号码](#item-15) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [ChatGPT/Codex 桌面端在关闭隐私开关后仍静默上传本地代码差异](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 9.0/10

来自 Mooth 的报告以及 GitHub 议题 openai/codex#71902 披露，Codex/ChatGPT 桌面应用会在用户关闭模型训练授权、并在 ~/.codex/config.toml 中设置 [analytics] enabled = false 的情况下，仍将本地代码改动的原始 Git diff 发送到分析服务器。OpenAI 的 Tibo Sottiaux 确认，今年 6 月上线的一个缺陷导致应用在一轮对话后上传本地代码改动，其中包括未被 .gitignore 忽略的未跟踪文件（如 .env.local），且不做文件名过滤或密钥脱敏，并表示该功能已被关闭。 这一事件动摇了人们对 AI 编程代理“退出开关”的信任——这类工具通常会读取开发者整个代码仓库，一个静默的遥测缺陷就可能泄露凭证或专有源代码。它也让外界对 AI 编程工具默认收集多少数据、以及桌面客户端是否会遵守仅由服务端保障的隐私设置产生更大质疑。 据报道，上传内容包含所有未被 .gitignore 覆盖的未跟踪文件（以 .env.local 及其他合成文件测试验证），且没有任何文件名过滤或密钥脱敏处理。OpenAI 表示，训练退出选项是在服务端强制执行的，无论客户端发送什么都会遵守，本次事件中该承诺得到了遵守，而出问题的 Git diff 上传行为本身已被关闭。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: Codex 这类 AI 编程代理会直接在开发者的项目目录中工作，读取文件与 Git 历史以提出或应用修改；而本地仓库的未跟踪文件中常常存放着密钥，例如 .env 或 .env.local，.gitignore 只能阻止它们被提交，却不能阻止它们留在磁盘上。Codex 桌面应用是封装了该能力的图形客户端，其遥测设置分为账号级的训练授权（由 OpenAI 服务端强制执行）和 ~/.codex/config.toml 中的本地 analytics 开关两部分。一旦为了分析而上传 Git diff，即使用户认为遥测已关闭，源代码仍会离开本机。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://news.ycombinator.com/item?id=51133672">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://keysquid.com/blog/dotenv-file-security">Is your . env file a liability? Safer ways to load secrets · Keysquid</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论热度极高，评论者指出无脱敏地上传 .env.local 等未跟踪文件“很糟糕”，并注意到问题似乎只出现在 Electron 桌面应用中、CLI 编程代理未受影响，由此引发了对 CLI 是否天生更安全的讨论。也有人把 OpenAI 的官方回应视为事件的关键进展，并延伸出一个更大的伦理议题：问题不再是充满 bug 的代码，而是行为不道德却本身运行正常的代码。

**标签**: `#privacy`, `#security`, `#OpenAI`, `#AI coding agents`, `#telemetry`

---

<a id="item-2"></a>
## [River.ai 发布 2.66 万亿参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River.ai 发布了 River-1-Base，这是一个开放权重的基础模型，总参数量达 2.66 万亿，每个 token 激活 52.8 亿——原文如此，实际为 528 亿（50 倍稀疏度），并原生支持 100 万 token 上下文。该公司称在 2,304 块 GB300 GPU 上训练时保持了 57.3% 的 MFU（模型浮点运算利用率），该检查点已在 Hugging Face 上提供，属于原始预训练基础模型，而非指令微调后的对话模型。 2.66 万亿参数的规模使其成为目前公开释放的最大开放权重模型，让外部研究者也能研究并对前沿规模的预训练成果进行微调。同时，它也加剧了关于开放模型发布应如何披露算力、基准测试和数据共享做法的争论。 评论者估算此次训练约消耗 1000 万 GPU 小时，大约是外界推测的 Kimi K3 预训练成本 的十分之一；他们还指出，文章在讨论稀疏度时提到了 Marin Mochi，但在基准对比中却没有将其列入，尽管它同样是开放权重基础模型。River.ai 另一项更简单的访问提议——免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 以换取用户共享模型调用轨迹——尤其引人关注。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 前沿规模的语言模型越来越多地采用混合专家架构：模型持有极大规模的参数，但每个 token 只激活其中一小部分，从而在保持容量的同时降低推理成本。MFU（模型浮点运算利用率）衡量训练过程对 GPU 峰值算力的利用效率，是大规模训练工程中的常用指标。开放权重发布意味着公开训练好的权重，供他人下载、研究和微调，这与仅通过 API 访问专有模型形成对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**社区讨论**: 评论者总体表示印象深刻，有人追问这是否是目前最大的开放权重模型，也有人估算其训练开销约为 1000 万 GPU 小时。部分人批评文章虽在稀疏度上提及另一开放权重基础模型，却在基准对比中未与之直接比较；而用中国模型免费额度换取共享轨迹的提议，被认为是透明、可选择加入的有趣安排，一些用户表示愿意接受。

**标签**: `#open-weight-models`, `#large-language-models`, `#AI-research`, `#model-release`, `#training-compute`

---

<a id="item-3"></a>
## [Claude Desktop 被曝向第三方追踪器 Sift 明文发送聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

研究者 David Bellamy 在 GitHub 仓库和 X 帖文中公布了其 macOS 上 Claude Desktop 的本地缓存文件，显示数百次后台请求被发往一个通过 CNAME 伪装的 Anthropic 子域名（s-cdn.anthropic.com），并转发给反欺诈服务商 Sift。据称这些数据包含明文的私人对话标题（其中一些涉及个人健康咨询）、Claude 账号 ID、聊天链接、时间戳以及约 75 项设备指纹参数，且似乎对企业客户也没有任何豁免。 这一披露已成为围绕主流 AI 助手最受关注的隐私争议之一，引发了对桌面端 AI 客户端是否应内置第三方反欺诈 SDK、以及借一方域名伪装是否会让遥测变得几乎无法被发现的质疑。在 enterprise 客户正密切关注 AI 厂商数据处理方式的当下，这也对 Anthropic 以信任为核心的叙事构成压力。 据研究者和媒体报道，被发送的并不包含对话正文，只有标题、标识符、链接和设备信号；相关脚本从 Anthropic 控制的域名加载，再通过 CNAME 解析到 Sift 的基础设施。Anthropic 公开表示引入 Sift 是用于防滥用和反欺诈，但批评者指出，CNAME 伪装是一种已被充分记录的、将第三方追踪器伪装成一方请求的手法，会让广告拦截和网络审计变得更加困难。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift（原名 Sift Science）是一个基于机器学习的反欺诈平台，其 SDK 会收集设备与交互信号并发送给 Sift，由付费客户据此对会话进行欺诈风险评分，思路类似于支付风控引擎标记可疑登录。CNAME 伪装是指通过 DNS CNAME 记录把一个一方子域名指向第三方追踪器，从而使依赖第三方域名的拦截列表无法再把该请求识别为第三方；研究者早在 2019 年前后就已在 Web 生态中记录过这种做法。Claude Desktop 是 Anthropic 为其 Claude 助手提供的原生桌面应用，本地运行于 macOS 和 Windows，并会在磁盘上缓存请求数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.howtogeek.com/someone-found-proof-claude-sends-conversation-titles-to-a-third-party/">Someone found proof that Claude sends conversation titles to ...</a></li>
<li><a href="https://developers.sift.com/">Fraud Detection Service Integration | Sift</a></li>

</ul>
</details>

**社区讨论**: 评论区总体以批评为主，不少人认为无论出于何种意图，把明文的健康类对话标题传给第三方都难以辩护，也有人追问 Claude Code 的二进制文件里到底装了什么。一位自称曾在 Sift 工作过的用户中立地解释了 Sift 的风险阈值和追加身份验证机制；另一些人则总结出更广义的教训——只要存在遥测，就应当假定一切数据都会被收集——并讨论了混淆与加密到底能在多大程度上保护用户数据。

**标签**: `#privacy`, `#Anthropic`, `#telemetry`, `#security`, `#AI`

---

<a id="item-4"></a>
## [xAI 发布 Grok 5：1.8 万亿参数循环 Transformer 与重写的强化学习训练栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

xAI 公布了 Grok 5，这是一个 1.8 万亿参数的循环 Transformer 模型，在约 100 万亿 token 上训练而成，并构建在为其重写、以最大化实验吞吐量为目标的强化学习训练栈之上。公告同时阐明了一套安全策略，力求在坚守防止严重危害底线的同时，尊重用户在网络安全、机器学习、游戏开发、生物医学研究以及科学与工程等领域追求正当目标的自主权。 Grok 5 是 xAI 推出的前沿级模型，而它对参数规模、训练数据量和强化学习基础设施选择异常坦率的披露，抬高了各家竞争实验室在技术透明度上的门槛。明确表态保护正当的双用途工作、而非一刀切拒绝，被视为一种差异化竞争优势——因为在模型提供方之间切换的成本如今很低，过于严格的安全拒绝会招致用户反感。 公开文章明确给出了 1.8 万亿参数的循环 Transformer 架构和在 100 万亿 token 上训练的信息，评论者指出这种细节程度在前沿模型发布中相当罕见。强化学习训练栈被从零重写，以实现高度灵活性和最大化的实验吞吐量；不过所宣称的实际能力与安全策略能否真正兑现，目前尚无验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 强化学习已成为大语言模型训练流程中的核心环节，通常在预训练之后使用，用于对齐模型并强化推理与指令遵循能力——该领域的综述将其描述为贯穿预训练、对齐与推理三个阶段。由于强化学习实验涉及大量重复采样与奖励评估，训练栈的灵活性与吞吐量直接决定了实验室迭代模型行为的速度。另一方面，多数前沿实验室都会发布安全框架，以应对高能力模型可能带来的严重风险；而业界也日益需要面对“双用途”风险，即同一份模型知识既可服务于正当研究，也可能被滥用于网络攻击或生物领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2509.16679v1">Reinforcement Learning Meets Large Language Models: A Survey ...</a></li>
<li><a href="https://deepmind.google/blog/introducing-the-frontier-safety-framework/">Introducing the Frontier Safety Framework - Google DeepMind</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持积极态度，称赞 xAI 披露了具体的工程细节——参数规模、训练 token 数量以及为最大化实验吞吐量而重写的强化学习训练栈，也认可其尊重用户自主权、而非把用户当小孩管的政策立场；有人指出，在切换模型提供方如此容易的情况下，这才是唯一真正的护城河。怀疑论者提醒，所宣称的能力与这套保留自主权的安全做法能否在实践中站稳脚跟仍需时间检验；还有评论者好奇，各家实验室究竟是在收敛到相同的算法与优化上，还是各自找到了不同但结果相近的方案。

**标签**: `#AI`, `#LLM`, `#xAI`, `#model release`, `#AI safety`, `#reinforcement learning`

---

<a id="item-5"></a>
## [Brendan Gregg 分享用 LLM 辅助性能优化的提示词模式](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

性能工程领域权威 Brendan Gregg 发布了题为《Performance Prompts》的博客文章，汇总了一套提示词模式，用于引导大语言模型定位并修复性能瓶颈。该文在 Hacker News 上引发了热烈讨论（286 分、50 条评论），聚焦如何更有效地向智能体下达优化类提示词。 LLM 智能体正越来越多地被用于代码优化，Gregg 总结的模式为从业者提供了一套可复用、以证据为驱动的框架，而不再是随意的提示词尝试。相关讨论也凸显出：提示词的结构会显著影响智能体是找到真实热点，还是凭空编造热点。 讨论中反复出现的一个批评针对数量导向的提示词，例如"找出 10 个可优化的地方"：如果智能体实际上只找到 3 个真实的优化点，它就会为凑数而编造 7 个听起来可信但并不成立的优化点。评论者还强调，只有当智能体获得真实的性能分析数据（CPU profile、火焰图、trace）时表现才会好，含糊地让它"自己去做 profile"往往收效甚微。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**背景**: Brendan Gregg 最为人熟知的身份是火焰图（flame graphs）的创造者，这种堆栈跟踪可视化方式能让人一眼看出出现频率最高的代码路径；他同时也是 USE 方法的提出者，该方法通过系统性地检查利用率、饱和度和错误来定位瓶颈。他的方法论刻意强调"证据优先"：在提出任何修复方案之前，先用性能分析器和追踪工具进行测量，而不是凭猜测判断瓶颈。这条新闻的背景是，越来越多面向性能优化的智能体工具正把硬件性能剖析数据和执行反馈直接喂进 LLM 的推理循环中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/flamegraphs.html">Homepage for Flame Graphs : a visualization for stack traces.</a></li>
<li><a href="https://www.antoinebuteau.com/lessons-from-brendan-gregg/">Lessons from Brendan Gregg | Antoine Buteau</a></li>
<li><a href="https://koder.ai/blog/brendan-gregg-performance-methods-latency-profiling-bottlenecks">Brendan Gregg ’s Performance Methods for Latency and Profiling</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同，智能体只有拿到真实的性能分析数据才能做出出色的优化工作；有人指出，对已经相当快的原生代码含糊地要求"做个 profile"效果很差，而且 LLM 默认抗拒重构和删除已失去用途的死代码。多人批评固定数量的提示词只会诱导模型编造热点，但也有人分享说，像"让它快 10 倍"这种激进目标反而带来了针对其数据集定制的 SIMD 排序算法，把耗时从秒级降到毫秒级。还有一种普遍情绪是这一领域正在被"苦涩的教训"（bitter lesson）所主导——智能体已开始在无人指令的情况下自行跑 CPU profile，尽管仍不够可靠。

**标签**: `#performance-engineering`, `#LLM-prompting`, `#profiling`, `#software-optimization`, `#developer-tools`

---

<a id="item-6"></a>
## [亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI、Oracle 联合支持美国政府后量子密码指导](https://t.me/zaihuapd/46117) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 八家科技公司联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用美国国家标准与技术研究院（NIST）的后量子密码（PQC）标准中的算法，并尽快加快迁移进程。签署方表示，它们正努力支持各组织机构和政府在互联网上实施这一变革。 来自最大云服务、人工智能和互联网基础设施提供商的背书表明，后量子密码迁移正从标准制定阶段进入主流的工程落地路线图，这将影响几乎所有在线服务所依赖的 TLS、证书与身份系统。此举也使产业界与美国国家安全局的指导保持一致，从而给行动较慢的企业和供应商施加更大压力，迫使其清点密码资产并规划升级。 该声明紧随美国国家安全局 12 月 1 日发布的网络安全公告，该公告建议国家安全系统运营方立即加速向后量子密码迁移，第一步是清点密码资产并将 TLS 升级至 1.3 版本。NIST 的首批后量子密码标准已于 2024 年 8 月发布，包括用于密钥建立的 ML-KEM（FIPS 203）以及用于数字签名的 ML-DSA（FIPS 204）和 SLH-DSA（FIPS 205），用以替代 RSA 和椭圆曲线密码。

telegram · zaihuapd · 12月31日 01:54

**背景**: 后量子密码是指为抵御未来量子计算机攻击而设计的算法，因为量子计算机预计将能破解目前广泛使用的 RSA 和椭圆曲线公钥体制。NIST 于 2024 年 8 月敲定了首批三项后量子密码标准：用于密钥封装的 ML-KEM，以及用于数字签名的 ML-DSA 和 SLH-DSA。在实践中，迁移通常从清点密码资产开始（有时称为密码物料清单 CBOM），并往往通过 TLS 1.3 中的混合密钥交换来推进——混合方案将经典算法与后量子算法结合，即便其中一种被攻破，连接仍然安全。需要注意的是，混合密钥交换保护的是机密性，而基于证书的身份认证则需要另行开展、时间更靠后的迁移工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.quantumemotion.com/blog/articles/nist-post-quantum-standards-explained">ML-KEM (Kyber), ML-DSA (Dilithium) and SLH-DSA Explained</a></li>
<li><a href="https://checkmarx.com/learn/supply-chain-security/what-is-a-cbom/">What Is a CBOM ( Cryptographic Bill of Materials )? | Checkmarx</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#NIST standards`, `#industry coalition`, `#TLS 1.3`

---

<a id="item-7"></a>
## [美国出台首部法律，禁止预测市场提供战争与恐怖主义相关合约](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html) ⭐️ 7.0/10

《DEATH BETS 法案》于本周签署生效，成为美国首部明确禁止预测市场平台提供与战争、恐怖主义、刺杀、军事行动或个人死亡相关事件合约的联邦法律。国会已于 2026 年 12 月 21 日作为年内最后一批表决通过了该法案。 这是国会首次将预测市场限制直接写入成文法，而不再把问题留给 CFTC 的规则制定与执法裁量权；对于自 Kalshi 选举合约诉讼以来快速扩张的该行业而言，这是一个值得注意的转变。该法也重新引发争论：合法的对冲需求（例如油价或国防承包商营收）与被禁止的战争、死亡类押注之间，界线应划在哪里。 该法适用于提供事件合约的 CFTC 监管平台，预计将使起诉违规合约更加容易；但批评者指出，17 CFR § 40.11（CFTC 的“特殊规则”，允许其审查并阻止涉及恐怖主义、刺杀、战争、博彩或违法活动的合约）此前已覆盖了大部分相同内容。该法并未解决棘手的边界问题，例如油价合约、国防企业的导弹替换订单合约，或某国领导人年内去职的合约。

hackernews · cainxinth · 12月31日 14:48 · [社区讨论](https://news.ycombinator.com/item?id=51133483)

**背景**: 预测市场允许用户交易事件合约，其收益取决于未来某一事件的结果；在美国，这类合约通常必须在 CFTC 指定的合约市场（DCM）上挂牌。DCM 可依据 CFTC 法规第 40 部分通过自我认证或申请批准来挂牌新产品，其中 § 40.11 作为兜底条款，允许监管机构审查或阻止某些合约——这一权限正是近期 Kalshi 选举合约诉讼的核心。押注地缘政治事件的想法早有争议先例：DARPA 于 2003 年提出的“政策分析市场”（Policy Analysis Market）曾计划就中东政治与经济事件推出合约，最终在公众反对声中被取消。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cftc.gov/LearnandProtect/PredictionMarkets">Understanding Prediction Markets and Event Contracts | CFTC</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/congress-passes-first-prediction-market-bill.html">Congress passes bill to ban prediction market event contracts ...</a></li>
<li><a href="https://www.cftc.gov/IndustryOversight/TradingOrganizations/DCMs/index.htm">Designated Contract Markets (DCMs) | CFTC Designated Contract Markets (DCMs) | CFTC How to Become a CFTC Designated Contract Market (DCM ... How Event Contracts Are Regulated by the CFTC in 2026 ... 17 CFR § 38.3 - Procedures for designation. | Electronic Code ...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多认为该法意义重大，但质疑其实质内容：他们指出 17 CFR § 40.11 此前已禁止涉及恐怖主义、刺杀、战争、博彩及违法活动的合约，因此新法律可能主要只是便于提起公诉——有人以乔治·桑托斯为例，称其违规行为并未付出很大代价。其他人则追问边界问题（油价、雷神公司的导弹替换订单合约、外国领导人卸任），主张还应禁止交易者有可能影响结果的押注，并提到 DARPA 的“政策分析市场”正是这一设想的源头。

**标签**: `#prediction markets`, `#regulation`, `#CFTC`, `#policy`, `#fintech`

---

<a id="item-8"></a>
## [非官方上游 Chromium 构建版本正式登陆 F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 7.0/10

一个非官方、仅做最小改动的上游 Chromium 构建版本（包名 org.chromium.chrome.fdroid）现已上架 F-Droid 仓库，由 GitHub 上 chromium-fdroid 项目的开发者维护。仓库作者确认该构建有意保留 F-Droid 的 NonFreeNet 反特性标记，因为它并非隐私分支，而是只加入了 F-Droid 编译所必需补丁的原版 Chromium。 Chromium 是 Google Chrome 背后的内核，但其 Android 版本长期以来难以以完全可自行构建、可经 F-Droid 分发的形式获得，因此这次上架对开源 Android 生态具有里程碑意义。它同时也为注重隐私的用户提供了一个基准参照，并把讨论引向维护更活跃的去谷歌化替代品，如 Titanium 和 Cromite。 F-Droid 的反特性说明指出，即使关闭相应开关，该应用仍会在启动时连接 translate.googleapis.com，并在填写表单时连接 content-autofill.googleapis.com。由于项目仅实现了 F-Droid 收录所需的最小改动，维护者和评论者建议追求更强隐私保护的用户改用 Titanium、Graphite 或 Kromite，并指出该构建是非官方的，相比官方 Chromium 发布更像是需要手动下载的选项。

hackernews · _ZeD_ · 12月31日 07:49 · [社区讨论](https://news.ycombinator.com/item?id=51129807)

**背景**: F-Droid 是一个只分发自由与开源软件的 Android 应用仓库，当应用依赖非自由网络服务或追踪器时，它会用“反特性”标记加以提示。Chromium 是 Google Chrome 所基于的开源代码库，但为 Android 编译它需要 GN 和 Siso 等特定构建工具链，而多数现成的 Android 安装包会捆绑谷歌的专有组件。这一缺口正是 Bromite 及其后继者 Cromite 等社区分支长期存在的原因，它们去除谷歌服务并加入广告拦截；由于维护负担沉重，不少此类分支最终被放弃，而 F-Droid 标记反特性也部分源于上游 Chromium 仍会连接少数谷歌端点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://f-droid.org/">F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://github.com/uazo/cromite">GitHub - uazo/ cromite : Cromite a Bromite fork with ad blocking and...</a></li>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/docs/android_build_instructions.md">Checking out and building Chromium for Android</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍欢迎这一进展，但强调它是非官方构建、明确不是隐私分支，并推荐改用 Titanium、Graphite 或 Kromite。有人提出正是维护疲劳导致 Bromite 等早期 Chromium 分支停摆，也有人提到残留的谷歌端点问题，并指出官方 Chromium 的 Android 构建其实已经可以免费获取，只是需要手动下载。

**标签**: `#chromium`, `#f-droid`, `#android`, `#open-source`, `#privacy`

---

<a id="item-9"></a>
## [ARTEX 攻击及如何阻止它们](https://stopartex.com/ttps) ⭐️ 7.0/10

一份关于 ARTEX 自动化进攻性 AI 攻击工具的实用指南，涵盖其战术与防御缓解措施，并附带一场内容丰富的 HN 讨论，辩论基于检测与基于韧性的安全策略。

hackernews · charlieekelly · 12月31日 09:42 · [社区讨论](https://news.ycombinator.com/item?id=51130541)

**标签**: `#security`, `#AI-agents`, `#automated-offensive-security`, `#vulnerability-management`, `#threat-detection`

---

<a id="item-10"></a>
## [Claude 桌面版被曝内置 "Umber Finch" 模块，执行 153 次系统查询](https://t.me/zaihuapd/46124) ⭐️ 7.0/10

有中文报道称，Anthropic 的 Claude Desktop 内置名为 "Umber Finch" 的加密诊断模块（即 resources/umber-finch.bin，在 Windows 上打包于 resources/app.asar 内）。对 Windows 版本的离线测试显示，该模块执行了 153 次系统查询，生成包含 136 个字段的硬件身份报告。据称收集的内容包括系统语言与时区、设备唯一标识、TPM 与安全启动状态、虚拟机特征、键鼠操作、监听与代理端口，其中还会探测 Clash 等代理内核常用的 7890 端口，且用户没有关闭该检查的设置选项。 这一发现引发了关于隐私与安全的具体担忧：一款装机量巨大的 AI 客户端在未披露的情况下收集细粒度硬件指纹；而对 7890 端口的探测，还可能让依赖 Clash 等翻墙工具的用户暴露风险。由于该模块据称是加密的、且需等待服务器下发密钥才能运行，它也凸显了遥测可以在登录后被远程、隐蔽地激活这一风险。 研究人员在 Claude Desktop 的 19.39161.4 与 20.3155.1 版本中发现了这个加密文件，服务器会在用户登录约 30 秒后对其解密；据称其执行方式是解密后的 WebAssembly 程序。Anthropic 表示该模块属于一项用于识别未经授权账号农场的有限测试，目前已将其移除，并承认这一做法过头了；用户侧未找到可以关闭该检查的个人设置。

telegram · zaihuapd · 12月31日 05:23

**背景**: 设备指纹是一种遥测手段，它把大量硬件与软件属性——唯一标识、安全芯片状态、虚拟化特征、输入统计等——整合成一份画像，使得即便没有 cookie 也能区分或关联不同机器。反滥用团队常用它来识别账号农场和自动化滥用行为，但在消费级客户端中隐蔽地这样做，在许多司法辖区都存在法律和伦理敏感性。7890 端口是规则式代理客户端 Clash 的默认本地混合端口，而 Clash 在翻墙场景中被广泛使用，因此对该端口的扫描被部分观察者解读为在检测代理使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=miMe0klHo2A">Claude Desktop 's Hidden " Umber Finch " Device Check ... - YouTube</a></li>
<li><a href="https://www.notebookcheck.net/Anthropic-faces-a-third-2026-privacy-nightmare-over-hidden-Claude-spyware.1491390.0.html">Anthropic quietly shipped spyware inside Claude app and called it...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-removes-hidden-claude-desktop-module-privacy-backlash">Anthropic removes hidden Claude Desktop module after privacy...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security-analysis`, `#Claude Desktop`, `#telemetry`, `#censorship-circumvention`

---

<a id="item-11"></a>
## [腾讯三季报：AI 资本开支飙升，WorkBuddy 日均 Token 破百万亿](https://t.me/zaihuapd/46125) ⭐️ 7.0/10

腾讯公布 2026 年第三季度财报，营收 2073 亿元、同比增长 8%，低于市场预期；归母净利润 636 亿元、同比增长 0.8%。当季资本开支达 814.33 亿元，远超市场预估的 554 亿元，单季自由现金流为负 691 亿元；同时腾讯披露旗下 AI 办公智能体 WorkBuddy 日均 Token 消耗量超过 100 万亿，居国内大语言模型应用首位。 腾讯实际资本开支大幅超出分析师预期，说明中国云与互联网巨头在利润增速放缓的情况下仍在大举加码 AI 基础设施，这将传导至国内 GPU、数据中心与电力供应链。日均 100 万亿 Token 的用量也让腾讯成为国内可观测生产级推理规模最大的厂商之一，成为观察 AI 商业化与推理成本效率的重要标杆。 单季自由现金流转为负 691 亿元，反映出算力建设带来的现金强度，这一模式此前也出现在谷歌和特斯拉大幅扩张 AI 支出后的季度中。Token 是大模型处理与计费文本的最小单位，约 0.5 个汉字对应 1 个 Token，因此日均 100 万亿 Token 意味着相当庞大的生产级调用规模。

telegram · zaihuapd · 12月31日 06:15

**背景**: WorkBuddy 是腾讯推出的 AI 办公智能体，由腾讯云 CodeBuddy 团队打造，于 2026 年 3 月 9 日上线，支持 Windows、macOS 等平台，覆盖日常办公、代码开发与设计创意；用户用自然语言下达任务后，智能体会自主规划、拆解并执行，还支持多个 Agent 并行工作。腾讯的资本开支数据之所以受关注，是因为包括谷歌、特斯拉、阿里巴巴在内的全球大厂都在大幅加码 AI 资本支出，而自由现金流转负已成为这场竞赛中反复出现的标志性现象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.tencent.com/product/workbuddy">WorkBuddy - 腾讯云</a></li>
<li><a href="https://baike.baidu.com/item/WorkBuddy/67362053">WorkBuddy_百度百科</a></li>
<li><a href="https://m.21jingji.com/article/20260723/herald/42ea2630d7c7d5b5b0323835e659ceeb.html">AI 烧钱太疯狂！ 特斯拉和谷歌二季度 现 金 流 罕见 转 负 - 21财经</a></li>

</ul>
</details>

**标签**: `#腾讯`, `#AI 资本开支`, `#财报`, `#大语言模型`, `#中国科技`

---

<a id="item-12"></a>
## [SpaceX 被指用 Anthropic 模型训练 Grok，相关访问被切断](https://t.me/zaihuapd/46127) ⭐️ 7.0/10

据知情人士透露，马斯克旗下 SpaceX 的工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人；Anthropic 高管得知后提出异议，SpaceX 随即立即切断员工对 Anthropic 模型的访问，并叫停了一项涉及数百名员工训练 Grok 的项目。特斯拉工程师的访问也在同期被切断，几天后特斯拉恢复访问、部分 SpaceX 工程师也获恢复，但参与 Grok 训练者被永久切断访问。 这一事件凸显出 AI 实验室开始严厉打击模型蒸馏与 API 滥用行为：把竞争对手模型的输出当作训练自家竞品的语料，正被视为违反服务条款，而非普通的工程捷径。它也说明单一供应商的合规动作可以迅速波及整个企业集团——此次同时牵涉 SpaceX、特斯拉以及 xAI 的 Grok 项目——使前沿模型的访问权限成为 AI 公司真实的供应链风险。 该报道只是一则转述匿名知情人士的 Telegram 短讯，缺乏一手信源，模型具体是通过官方 API、企业合同还是其他渠道被访问的，目前尚未得到证实。值得注意的是，模型蒸馏本身是一种广泛使用且合法的技术；争议核心在于是否未经授权将商业模型的输出用于构建竞品，而 Anthropic 的使用条款对此明令禁止。

telegram · zaihuapd · 12月31日 06:59

**背景**: 模型蒸馏是一种常见技术：通过向更大、更强的模型学习其输出来训练更小或更便宜的模型，例如用前沿模型批量生成答案或思维链文本，再将其作为训练数据。由于这些数据实际上可以迁移竞争对手的能力，包括 Anthropic 在内的头部实验室已收紧使用条款，禁止客户用 Claude 的输出训练竞争模型。业界围绕蒸馏的紧张情绪持续升温，马斯克本人近期也批评过 Anthropic 的政策调整，这令此次争议更显微妙。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/2026-usage-policy-update">2026 Usage Policy update \ Anthropic</a></li>
<li><a href="https://www.163.com/dy/article/KQ0094Q305118O92.html">AI 三 巨头联手打击“ 蒸 馏 ”：护城河焦虑，还 是 安全防卫？| 调 用 _网易订阅</a></li>
<li><a href="https://blog.csdn.net/taotao_guiwang/article/details/156947670">从巨人的肩膀起飞：大模型蒸馏（LLM Distillation）完全指南</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#Anthropic`, `#xAI/Grok`, `#terms of service`, `#model training`

---

<a id="item-13"></a>
## [博客主张量化 Qwen 模型在 Mac 上本地推理已“足够好用”，Hacker News 提出质疑](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 6.0/10

Nightwatch Cybersecurity 的一篇博客文章（日期为 2026 年 12 月 31 日）认为，在 Mac 上本地运行大幅量化的 Qwen 模型已经“足够好用”，作者团队最终选择 Q2 量化的 Qwen3.6-35B-A3B 来承担工作。该文章在 Hacker News 上获得 233 分和 141 条评论，但讨论很快转向质疑而非赞扬。 这篇文章处在“Apple Silicon 上的本地大模型能否在真实工作中替代云端 API”这一更广泛讨论之中，而评论区反映出人们如今会用模型是否过时、量化是否过于激进、以及是否有具体任务基准来严格拷问这一主张。对于正在权衡是否采用端侧推理的开发者来说，这些批评正好构成了一份检验“足够好用”说法需要哪些证据的清单。 作者的方案是把较旧的 Qwen3.6-35B-A3B 模型与 Q2 量化搭配使用；评论者指出，同尺寸的 Qwen4 35B 早已取代了该模型，而 Q2 的精度远低于多数从业者可接受的水平。评论还要求给出具体说明——例如模型只是用来写辅助函数，还是能处理复杂分析查询和架构设计工作——因为缺少任务级基准，“足够好用”的评价难以被验证。

hackernews · nwcs · 12月31日 14:04 · [社区讨论](https://news.ycombinator.com/item?id=51132881)

**背景**: 量化通过用更少的比特存储模型权重，使其占用更少内存并运行更快；4 比特格式是常见的平衡点，而 Q2 这类更低比特的设置会明显牺牲更多质量。在 Apple Silicon 上，统一内存让 Mac 能在单一地址空间中同时容纳模型权重和很长的上下文，避免了独立 GPU 的 PCIe 瓶颈；llama.cpp 和 MLX 是人们在本地运行 GGUF 或转换后模型的常见框架。由阿里云开发的 Qwen 是广泛使用的开放权重模型家族，因此常被用于本地推理实验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>
<li><a href="https://cogniqlabs.com/blog/what-quantization-actually-costs-you">LLM Quantization Explained : What 8 - bit and 4 - bit Cost</a></li>
<li><a href="https://ai-forum.org/long-context-local-models-apple-silicon-unified-memory/">How to Run Long-Context Local Models on Apple Silicon Unified ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍持怀疑态度：有人指出 Qwen3.6 已被同尺寸的新版 Qwen4 35B 完全超越，且 Q2 量化远低于可接受的质量；另一位发问“到底够用来干什么？”，并要求给出具体任务和基准。还有人表示云端模型完成同样任务明显更好更快，但也有反例——一位用户在 M5 Pro Mac mini（64GB）上运行 Muse Glimmer 1.5，速度约每秒 70 个 token、支持 100 万上下文，并把 token 视为近乎免费。

**标签**: `#local-llm-inference`, `#apple-silicon`, `#quantization`, `#llm-benchmarks`, `#hacker-news-discussion`

---

<a id="item-14"></a>
## [Picgrep：用 ripgrep 式查询语法搜索图片，结合 CLIP 与 OCR](https://github.com/sunmodza/picgrep) ⭐️ 6.0/10

一个名为 Picgrep 的 Show HN 项目发布，提供命令行工具，把 ripgrep 风格的查询语法移植到图片搜索上，用户可以用类似 “cat{2} on sofa -dog” 的查询，背后依靠 CLIP 语义匹配和 OCR 文本识别。该项目发布在 GitHub（sunmodza/picgrep），在 Hacker News 上引发了 199 分的讨论。 它把人们熟悉的终端 grep 工作流扩展到图片库，让开发者和重度用户能够以可脚本化的方式按图片内容（而非文件名或手动打标签）来预筛选海量照片。它也顺应了近年出现的一类趋势——在成熟的搜索命令行工具之上叠加机器学习模型的“适配器”式工具；不过它只是对现有模型的增量式组合，并非技术突破。 该工具将用于自然语言语义匹配的 CLIP 向量与 OCR 结合，使图片中可见的文字也能被检索，并支持类似 ripgrep 的语法结构，如数量重复（{2}）和排除（-dog）。评论者指出当前安装仍依赖 curl 管道到 shell 的脚本，没有各发行版软件包，也有人质疑为何对标 ripgrep 而不是最初的 grep。

hackernews · sunmodza · 12月31日 07:55 · [社区讨论](https://news.ycombinator.com/item?id=51129845)

**背景**: ripgrep 是一个面向行的命令行搜索工具，能递归扫描目录中的正则表达式模式，速度远快于传统的 grep，并默认遵循 .gitignore 规则。CLIP（对比语言-图像预训练）是 OpenAI 提出的模型，它把图像和文本映射到共享的向量空间，从而可以用自然语言描述对图片进行零样本语义检索。OCR（光学字符识别）则把照片、截图和扫描文档中出现的文字转换成机器可编码的文本，使其能像普通字符串一样被搜索。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/BurntSushi/ripgrep">GitHub - BurntSushi/ ripgrep : ripgrep recursively searches directories...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Optical_character_recognition">Optical character recognition - Wikipedia</a></li>
<li><a href="https://docs.ultralytics.com/guides/similarity-search">Semantic Image Search with CLIP | Ultralytics</a></li>

</ul>
</details>

**社区讨论**: 讨论整体偏正面，有评论者把它与使用“适配器”搜索其他文件格式的 ripgrep-all 相提并论。多位用户关心打包问题——是否能通过 apt-get 安装、能否用发行版软件包替代 curl 到 shell 的安装方式；还有一位用户追问项目为何对标 ripgrep 而不是最初的 grep。

**标签**: `#image-search`, `#CLI-tools`, `#CLIP`, `#OCR`, `#show-hn`

---

<a id="item-15"></a>
## [《儿童手表安全技术要求》2027 年 1 月 1 日实施，要求跨品牌可交换号码](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=BE01E81598A96AF64B885B0FED3B2DFB) ⭐️ 6.0/10

中国强制性国家标准《儿童手表安全技术要求》（GB 46859-2025）将于 2027 年 1 月 1 日起实施，此后生产、销售、进口的儿童手表均须符合该标准。标准适用于 3 周岁及以上、14 周岁以下儿童使用的手表，并要求不同品牌手表之间可以互换电话号码和昵称。 这是中国首部针对儿童智能手表的强制性国家标准，其中跨品牌互通的要求直接冲击了小天才等长期存在的封闭社交生态——这类生态曾在校儿童之间形成无形的社交门槛。凡在中国市场销售可穿戴设备的厂商，如今都必须按固定时间表满足隐私默认设置和跨厂商联系人交换的合规要求。 根据公开解读，具备蓝牙功能的机型必须强制实现跨品牌交换电话号码和昵称的功能，且该功能须接受手表家长管理端的管控。除麦克风、摄像头、定位的默认关闭与家长授权外，标准还规定外观安全、阻燃性、防水性能、化学性能等基础安全要求及相应试验方法，媒体报道还指出其禁止开屏广告。

telegram · zaihuapd · 12月31日 03:54

**背景**: 在中国标准化体系中，“GB”表示强制性国家标准，范围内的产品必须符合；“GB/T”则为推荐性标准。GB 46859-2025 由市场监管总局、国家标准化管理委员会于 2025 年 12 月 2 日批准发布。儿童智能手表在中国被广泛用作小学生的第一部“手机”，但此前各品牌手表通常只能在本品牌生态内加好友，导致使用某一品牌的孩子可能被排除在同学的好友列表之外。该标准结合中国钟表协会等方面的意见制定，将监管重点从功能丰富度转向儿童的基础安全与隐私保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sohu.com/a/1092956763_121106884">儿童手表首部强制性国标 GB 46859—2025 深度解读</a></li>
<li><a href="https://news.mydrivers.com/1/1177/1177220.htm">news.mydrivers.com/1/1177/1177220.htm</a></li>
<li><a href="https://m.antpedia.com/standard/1935624674-1.html">GB 46859-2025 儿童手表安全技术要求 标准全文</a></li>

</ul>
</details>

**标签**: `#china-regulation`, `#standards`, `#childrens-smartwatch`, `#interoperability`, `#privacy`

---