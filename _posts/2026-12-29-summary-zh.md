---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 31 条内容中筛选出 21 条重要资讯。

---

1. [Linux man-pages 项目因缺乏资金停止维护](#item-1) ⭐️ 8.0/10
2. [检测工具可查 Claude 加密的“Umber Finch”组件是否在本机运行](#item-2) ⭐️ 8.0/10
3. [Ansible Galaxy 官方仓库遭遇供应链攻击](#item-3) ⭐️ 8.0/10
4. [OpenSSH 10.7：空前的漏洞修复批量与迈向抗量子的第一步](#item-4) ⭐️ 8.0/10
5. [39C3 演讲揭秘星链终端破解与 SpaceX 当日修复](#item-5) ⭐️ 8.0/10
6. [黑客借 AI 入侵 50 余家支付机构结算账户，有企业被盗划数百万元](#item-6) ⭐️ 8.0/10
7. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-7) ⭐️ 8.0/10
8. [Cacti 曝严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-8) ⭐️ 8.0/10
9. [Time to DeClaude 抗议网站引发对厂商锁定与提示词隐私的讨论](#item-9) ⭐️ 7.0/10
10. [Claymation：基于 Three.js 的浏览器黏土定格动画玩具](#item-10) ⭐️ 7.0/10
11. [剖析 DeepSeek 工程师文化的文章引发 Hacker News 热议](#item-11) ⭐️ 7.0/10
12. [Hacker News 热议 Anthropic 被指窃取研究者成果并封禁账号](#item-12) ⭐️ 7.0/10
13. [DeepSeek 被曝深度参与华为未来 AI 芯片设计](#item-13) ⭐️ 7.0/10
14. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-14) ⭐️ 7.0/10
15. [谷歌工程师用 Rust 原型重写 Chrome 顶部界面](#item-15) ⭐️ 7.0/10
16. [《公共领域评论》发布 2027 年进入公有领域作品清单](#item-16) ⭐️ 6.0/10
17. [QBasically 把经典 QBasic 集成开发环境搬进浏览器](#item-17) ⭐️ 6.0/10
18. [Claude Code 2.1.91 被指在系统提示词中隐蔽编码代理与时区信息](#item-18) ⭐️ 6.0/10
19. [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](#item-19) ⭐️ 6.0/10
20. [国办印发方案：2030 年公民科学素质比例达 22%，中小学加强 AI 教育](#item-20) ⭐️ 6.0/10
21. [工行、农行、建行计划 2027 年网络安全预算增长约 10% 至 15%](#item-21) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

根据发布在 Linux 邮件列表上的消息，Linux man-pages 项目——即用户空间程序所使用的 Linux 内核与 C 库接口的权威文档——因缺乏资金而不再继续维护。此前该项目的长期维护者 Michael Kerrisk（2004 年至 2021 年负责该项目）已将其移交，如今继任维护者也已退出。 man 手册页是 Linux 和 Unix 系统的基础设施，是开发者、系统管理员和各类工具查阅系统调用、libc 行为与命令语义的参考资料，因此停止维护意味着这些文档可能与内核演进脱节。这一消息还恰逢一场更广泛的讨论：谁来为那些不显眼的开源维护工作买单，以及 AI 生成的文档能否填补空缺。 该项目记录用户空间程序所使用的 Linux 内核和 C 库接口，重点关注 glibc，同时也覆盖其他 C 库中已知的差异。所涉及的内容体量极为庞大——仅 Kerrisk 任期内产出的手册页就有数千个、托管于 man7.org——而邮件列表中的公告明确将停止维护归因于资金问题，而非技术或社区层面的决定。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**背景**: man 手册页是 Unix 传统的文档形式，用于说明命令、系统调用、库函数或配置文件，通过 `man` 命令查看，并使用 troff/groff 排版系统配合 `man` 宏包编写。kernel.org 上的 Linux man-pages 项目维护着覆盖内核和 glibc 接口的核心手册集合，而 man7.org 则发布这些页面的 HTML 渲染版本以及其他自由软件项目的页面。与许多开源基础设施一样，这项工作历来依赖少数专注投入的个人而非企业资助，而捐赠、赞助以及 Tidelift 之类的订阅平台等维护者资助机制正是为了填补这一缺口而存在。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kernel.org/doc/man-pages/">The Linux man-pages project - The Linux Kernel Archives</a></li>
<li><a href="https://www.man7.org/linux/man-pages/">Linux man pages online - man7.org</a></li>
<li><a href="https://www.man7.org/linux/man-pages/man7/groff_man.7.html">groff_man (7) — Linux manual page</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍将这一损失视为一场灾难，有人指出技术写作尤其是文档写作是受 AI 冲击最严重的岗位之一，导致许多从业者失业。也有人反驳大语言模型可以无缝替代的说法：一位开发者称，用 Claude 完成的一个大型文档项目产出了有用信息、过度解释和把 bug 当特性来写的内容混杂的结果，需要的人工指导比它所描述的功能本身还多；另一位则表示 man 手册页那种清晰的写作风格很难复现。多位评论者向 Kerrisk 的贡献致敬——包括他对投稿补丁严格的 nroff 审校——并称他与继任者的离去都是巨大的损失。

**标签**: `#linux`, `#documentation`, `#open-source`, `#man-pages`, `#technical-writing`

---

<a id="item-2"></a>
## [检测工具可查 Claude 加密的“Umber Finch”组件是否在本机运行](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 8.0/10

一个名为 Umber-Finch-check 的 GitHub 项目现已上线，可让用户检查 Claude Desktop 中隐藏的加密“Umber Finch”设备检查组件是否曾在本机运行。此前有研究者报告称，Claude Desktop 内置了一个加密模块，并可由 Anthropic 的服务器解锁。 这一争议之所以重要，是因为 AI 桌面工具和编程工具通常拥有较宽的本地权限，而一个可被远程解锁的未披露加密载荷很难被用户或审计者检查。它还引发了关于此类遥测是否符合隐私政策和 GDPR 等法规的争论，并可能促使厂商提供更透明的选择加入控制。 社区分析称，随附的 resources/umber-finch.bin 是约 255 KB 的密文，本地没有解密密钥；如果服务器端开关被启用，密钥会通过 /device_check_token 下发，随后另一份加密报告会被发回 Anthropic，从而使网络流量检查失效。该检测工具本身并不能证明存在恶意意图，争论的焦点在于这种加密载荷与普通已披露遥测之间的区别。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**背景**: Claude Desktop 是 Anthropic 为其 Claude AI 助手提供的桌面客户端，和许多现代应用一样，它也包含向厂商回传使用情况和诊断数据的遥测功能。正常情况下，用户可以查阅有关数据收集的文档或关闭遥测；这里的担忧在于，加密模块可由远程服务器解锁，并以用户和独立审查者都无法检查的形式发送数据。隐私倡导者认为，未披露的数据收集可能违反欧盟 GDPR 等法律规定的透明度义务，而支持者则表示所有联网应用都可能收集类似数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://securityonline.info/claude-code-telemetry-rollback/">Claude Code Telemetry Rollback: Anthropic Responds</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude .ai Documentation</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者总体上持批评态度，高赞回复将 255 KB 的加密二进制文件和由服务器下发的密钥描述为严重的透明度问题，并把 Claude Code 比作远程访问木马，因为它可以在本地执行工具调用。也有人反问这与普通回传遥测有何不同，还有多人认为要求用户对每个下载脚本做代码审查并不现实，厂商应转而说明受影响的文件和操作步骤。部分评论者预测欧盟会执法或罚款，整个讨论更多将此事视为对 Anthropic 的信任问题，而非已证实的攻击。

**标签**: `#privacy`, `#security`, `#Anthropic`, `#telemetry`, `#AI-development-tools`

---

<a id="item-3"></a>
## [Ansible Galaxy 官方仓库遭遇供应链攻击](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

安全公司 Lava 披露 Ansible 官方 Galaxy 仓库遭到重大供应链入侵，攻击自 12 月 7 日开始，并利用了仓库中的一个零日漏洞。凡是自该日期起直接或经由镜像、缓存下载过 collection 或 role 的组织，都被建议核验所下载内容的完整性。 Ansible 是 DevOps 领域的基础自动化工具，而 Galaxy 是其 collection 与 role 的默认分发渠道，因此该处的失陷可能将恶意代码传播到下游无数生产流水线中。这一事件凸显出软件包与内容仓库已成为软件供应链中价值最高的攻击目标。 Lava 给出的建议强调，应将 SHA-256 校验和与发布被最初批准、构建时所保存的记录进行比对，因为重新下载只能反映 Galaxy 当前提供的内容。据描述，根本问题在于仓库本身被利用的零日漏洞，而非某一个恶意软件包。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**背景**: Ansible Galaxy 是 Ansible 社区发布与下载 collection 和 role 的公共枢纽，这些可复用内容打包了 playbook、模块、插件与 role，用于自动化 IT 配置。由于团队通常通过 ansible-galaxy 等工具安装这些制品，并信任它们以高权限在多台服务器上运行，因此对仓库层面的篡改是攻击者一次性触达大量受害者的高效途径。此类供应链事件难以察觉，因为对最终用户而言，工具链与安装流程看起来完全正常。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html">Using Ansible collections — Ansible Community Documentation</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者质疑原生 Ansible 本身是否也可能被攻陷，也有人指出事后审计已安装内容及其来源非常困难。另一些人认为该事件说明包管理器仓库如今属于风险最高的资产，并讨论了将自托管服务迁移到 VPN 之后以缩小暴露面的做法。

**标签**: `#security`, `#supply-chain`, `#ansible`, `#devops`, `#incident-response`

---

<a id="item-4"></a>
## [OpenSSH 10.7：空前的漏洞修复批量与迈向抗量子的第一步](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，项目在发布说明中称本次包含“空前数量的缺陷修复，其中一些具有安全影响”，并指出在 openssh-10.6 到 10.7 之间的 2.5 个月里提交的改动量超过了整个 2025 年的总和。该版本同时也是 OpenSSH 项目对经典密码学日益增长的不确定性——尤其是有限域密码学以及 256 位素数域上的椭圆曲线密码学——所作的首次回应。 OpenSSH 是绝大多数 Linux 与 BSD 系统的默认 SSH 实现，也是远程管理基础设施的核心组件，因此一个包含安全相关修复的版本几乎对所有人来说都是必须打的补丁。同样值得关注的是，项目罕见地公开承认经典公钥算法存在风险，这表明这一全球部署最广泛的远程访问协议已经开始规划其密码学迁移。 鉴于这批异常庞大的修复列表中存在具安全影响的条目，管理员应将 10.7 视为优先更新；社区讨论还指出该版本开始把压缩功能移出 SSH 协议层，并重新引发有关 ECDSA 随机数重用的运维问题。发布说明也坦承，这只是应对经典密码学不确定性的第一步，而非已完成的后量子迁移。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**背景**: OpenSSH 是 SSH 协议的参考实现，用于加密的远程登录与文件传输，支撑着互联网上大多数服务器的管理访问。它的密钥交换与签名算法目前依赖经典公钥密码学：有限域 Diffie-Hellman 与 RSA，以及椭圆曲线密码学（ECC）——后者利用有限域上椭圆曲线的代数结构，以更小的密钥实现同等安全性。后量子密码学指的是设计用来抵御未来量子计算机攻击的算法，因为 Shor 算法能够破解这些经典方案所依赖的整数分解与离散对数问题；NIST 已于 2024 年确定首批三项后量子标准，尽管目前尚无量子计算机能破解这些算法，迁移规划已经展开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography</a></li>
<li><a href="https://csrc.nist.rip/glossary/term/finite_field_cryptography">Finite Field Cryptography - Glossary | CSRC</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对此次发布表示欢迎，其中一条高赞观点认为，放弃 SSH 层压缩早就该做——它既是职责分离问题，也带有棘手的密码学隐患。另一些人提出了实际后续问题：重新使用 ECDSA 是否会再次带来随机数重用的风险，以及有哪些不那么显而易见的运维建议（例如确保虚拟机启用 virtio-rng）；也有人分享了 Ubuntu 后量子 PPA 中提供 openssh-pq 软件包（当前为 10.6p2）的信息，并询问是否存在一个不含向后兼容负担的最小化现代 OpenSSH 子集可供小型技术栈使用。

**标签**: `#openssh`, `#security`, `#post-quantum-cryptography`, `#release-notes`, `#cryptography`

---

<a id="item-5"></a>
## [39C3 演讲揭秘星链终端破解与 SpaceX 当日修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在汉堡举行的第 39 届混沌通信大会（39C3）上，研究者发表了题为《A SpaceX Odyssey: Hacking the Starlink User Terminal》的演讲，介绍了他们如何利用 SpaceX 自研的 sxtftpd TFTP 守护进程中的栈溢出漏洞（编号 CVE-2026-90478）实现对星链用户终端的远程代码执行。演讲还披露了 SpaceX 异常迅速的响应：该守护进程在漏洞报告提交的同一个自然日内就被修复，研究者获得 10 万美元漏洞赏金，SpaceX 还将其中两名学生请到雷德蒙德，协助加固整套系统的其余部分。 这项研究表明，如今已部署数百万台、广泛用于家庭、船舶和冲突地区的消费级卫星终端并非无足轻重的“哑设备”，而是真实可达的攻击面。同样值得注意的是厂商的表现：当日修复、六位数赏金以及直接派工程师协作，与路由器与物联网厂商普遍数月不回复的做法形成鲜明对比，为嵌入式设备漏洞披露树立了一个难得的正面范例。 该漏洞利用的前提是攻击者已经能够直接访问终端所在网络，即通过以太网连接，或经由处于旁路（bypass）模式的原装路由器接入，因此该漏洞并不能通过卫星链路被远程利用。作为缓解措施，SpaceX 引入了 Arm 上的指针认证（PAC）、内存禁止写入即执行（MDWE）以及 seccomp 系统调用过滤，使类似的存储破坏攻击更难转化为代码执行。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**背景**: 混沌通信大会是混沌计算机俱乐部主办的年会，为期四天，聚焦技术、社会与安全议题；第 39 届（39C3）于 2025 年 12 月 27 日至 30 日在汉堡举行，演讲录像发布在 media.ccc.de 上。星链用户终端由两部分组成：一个调制解调器/路由器单元，以及一块用于跟踪快速移动的低地球轨道卫星的平板相控阵天线；终端本地运行着若干可被局域网访问的服务，例如用于配置供给和固件处理的 TFTP 守护进程，本次攻击正是落在这类服务上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>
<li><a href="https://events.ccc.de/congress/2025/hub/en/index">39th Chaos Communications Congress - Index</a></li>
<li><a href="https://media.ccc.de/c/39c3?sort=date">39C3: Power Cycles - media.ccc.de</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一致称赞 SpaceX 的处理方式，有人指出大多数物联网和路由器厂商连最初那封邮件都要九个月后才回复，也有人特意提示视频约 34:30 处明确说明了 TFTP 守护进程当日即被修复。有人提出异议：考虑到终端在军事上的作用，研究者是否应该把漏洞报告给乌克兰而不是 SpaceX；还有人只是贴出演讲录像的直接链接，方便找不到入口的读者。

**标签**: `#security`, `#hardware-hacking`, `#starlink`, `#vulnerability-disclosure`, `#embedded-systems`

---

<a id="item-6"></a>
## [黑客借 AI 入侵 50 余家支付机构结算账户，有企业被盗划数百万元](https://t.me/zaihuapd/46053) ⭐️ 8.0/10

据财新 12 月 26 日报道，多位支付行业人士称，50 多家第三方支付机构银企直连业务端口的结算账户遭黑客借助 AI 工具入侵，个别企业账户被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。 这是自 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统浪潮中的首个中国内地案例，说明 AI 工具已被用于规模化攻击支付结算基础设施。这可能促使支付机构和企业重新审视银企直连通道的安全风险。 攻击路径指向企业内部系统。支付行业人士透露，黑客利用漏洞进入企业侧 ERP、OA 系统，修改系统代码后向银行下发划款指令。据公开报道，已有企业运维、财务人员紧急前往机房切断银企直联前置机网络。

telegram · zaihuapd · 12月28日 08:00

**背景**: 银企直连是企业自身的财务系统或 ERP 系统直接与银行业务系统相连的通道，可实现资金管理、支付结算、账户查询、融资管理等自动化处理，因此一旦通道被攻破，就能下发真实的划款指令。第三方支付机构在办理客户委托支付业务时会形成预收待付的客户备付金，按 2021 年《非银行支付机构客户备付金存管办法》需集中存管于中国人民银行。近期业内预警显示，攻击者已将目标扫描、漏洞利用、凭证窃取、结果校验等环节串联成自动化流程，并引入 Claude Code 等 AI 辅助工具编写攻击脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑客借助AI攻击多家 银 企 直 联支付账户 有 企 业 被盗划数百万元(含视频)</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965844755.html">银 企 直 联通道 安 全 风 险 浮水面，网络 安 全 需求再定价 _ 东方财富网</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/2021-01/23/content_5582141.htm">非银行支付机构客户备付金存管办法_国务院部门文件_中国政府网</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI-assisted attacks`, `#financial security`, `#payment systems`, `#China`

---

<a id="item-7"></a>
## [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，就人工智能发展、治理与国际合作作出规定，同时为各行业应用发展预留制度空间。 这是中国首部提请国家层面审议的综合性人工智能法律，一旦通过，将把此前分散在各部门规章与暂行办法中的碎片化规则整合为统一法律框架，全面规范人工智能的研发与部署。拟设立的分级分类治理机制与动态适应监管体系，将直接影响国内外人工智能企业的合规义务、产品上线节奏以及法律责任边界。 草案明确国家建立人工智能协调机制，构建覆盖人工智能全生命周期的安全风险防治体系，提出人工智能伦理准则和安全治理的一般规定，并对“关键人工智能”作出特别规定，同时对不履行安全义务、造成安全风险或严重后果的行为设定明确法律责任。需注意的是，本次仅为初次审议，条文很可能在后续审议中修改，且草案整体强调“统筹发展和安全”，并未采取事前许可式的准入安排。

telegram · zaihuapd · 12月28日 08:18

**背景**: 此前，中国对人工智能的规范主要依靠分散的、层级较低的规则，如算法推荐管理规定、深度合成内容规定和生成式人工智能服务管理暂行办法，并由部分大城市开展“沙盒监管”试点，在新兴领域采取柔性监管措施。按照中国的立法程序，法律一般需经全国人大常委会两至三次审议并公开征求意见，因此从初次审议到正式通过通常需要数月时间。草案采用的分级分类思路与欧盟《人工智能法案》的风险分级理念相近，反映风险相称的分层监管正成为全球趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法草案提请 全 国 人 大常委会会议初次审议 - 中国日报网</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965443169.html">finance.eastmoney.com/a/202612283965443169.html</a></li>
<li><a href="https://cn.wicinternet.org/2026-08/24/content_38961454.htm">打破AI 沙 盒 监 管 的区域壁垒_世界互联网大会</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#AI safety`, `#legislation`

---

<a id="item-8"></a>
## [Cacti 曝严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被曝出一个评分 9.8 的严重身份验证绕过漏洞（编号 GHSA-qpc4-4j9q-wc9g）：当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建持久的 admin 管理员账户。公告将 1.2.0 至 1.2.31 版本列为受影响范围，概念验证代码已公开，目前尚无修复版本。 Cacti 被网络与运维团队广泛用于监控基础设施，因此一个无需登录即可拿到完整管理员权限的漏洞具有很高的现实风险，尤其在 PoC 已公开且厂商尚未发布补丁的情况下。该漏洞的触发依赖 nginx/PHP-FPM 的配置而非仅与 Cacti 代码相关，因此各部署的暴露面不同，管理员必须立即采取配置层面的缓解措施。 披露时该漏洞既没有 CVE 编号，也没有确认的在野利用；研究人员在实验室复现了问题，并指出有三种配置可以阻止攻击。建议的缓解措施包括：限制对 Cacti 的网络访问、在 nginx 的 PHP location 块中添加文件存在性检查、在 php.ini 中设置 cgi.fix_pathinfo=0，以及审查现有管理员账户和已保存的 SNMP community string 是否存在被入侵迹象。

telegram · zaihuapd · 12月28日 13:57

**背景**: Cacti 是一款开源网络监控与绘图工具，通常运行在 Linux 上并由 nginx 搭配 PHP-FPM 提供服务，同时它使用 SNMP community string 轮询网络中的设备。在某些 nginx 配置下，类似 /index.php/something 这样的路径请求即使对应文件并不存在也会被交给 PHP-FPM，而 PHP 默认的 cgi.fix_pathinfo=1 会“修正”路径使脚本仍被执行——这是一类长期为人所知的配置隐患，曾多次导致 PHP 应用出现身份验证绕过。将 cgi.fix_pathinfo 设为 0 可让 PHP 仅在字面路径存在时才继续处理，此外较新的 PHP-FPM 也默认限制只能执行以 .php 结尾的文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts ...</a></li>
<li><a href="https://serverfault.com/questions/627903/is-the-php-option-cgi-fix-pathinfo-really-dangerous-with-nginx-php-fpm">security - Is the PHP option 'cgi.fix_pathinfo' really ...</a></li>
<li><a href="https://cacti.net/docs/SNMP-Options.html">Automation SNMP Options - Cacti Documentation</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#privilege-escalation`

---

<a id="item-9"></a>
## [Time to DeClaude 抗议网站引发对厂商锁定与提示词隐私的讨论](https://de-claude.net/) ⭐️ 7.0/10

名为“Time to DeClaude”的抗议网站 de-claude.net 登上 Hacker News 首页，获得约 1131 分和 234 条评论，集中表达了社区对 Anthropic 近期政策举措的不满。该网站本身只是请愿式的表态产物，而非技术发布，但评论区演变成了一场实质性讨论，涉及在 LLM 厂商之间切换、避免依赖单一供应商，以及把提示词发送给云端 AI 服务的隐私风险。 如此强烈的反应凸显出，开发者的日常工作流已经在多大程度上依赖某一家模型供应商，同时也表明市场对可移植性工具和本地部署替代方案的需求正在上升。这也说明，提示词保密性和数据保留条款正成为团队选择托管式 LLM API 时的首要考量因素。 评论者指出，该网站本身就明显是由 LLM 一次性生成的：文字过多、设计千篇一律、信息流组织糟糕，反而削弱了它想传达的主张。也有人提到，Anthropic 的文档确实为 API 客户提供了零数据保留（ZDR）路径，而且在厂商之间切换，真正的难点往往在于评测框架与策略校验，而不是 API 接口本身的兼容性。

hackernews · hdjY28 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**背景**: 2026 年，Anthropic 因面向用户的限制措施屡次遭到公开反弹：《卫报》10 月报道称，该公司禁止用户对其模型表现出“持续且不必要的辱骂或残忍行为”；《福布斯》12 月报道称，其他 AI 领域领袖批评其新宣布的限制措施，公司随后致歉并将规则公开。另外，即使关闭了对客户数据的训练使用，云端 LLM 提供商通常仍会在一定时间窗口内保留 API 请求，这正是零数据保留协议成为卖点的原因。随着团队在编码与分析工作中统一采用某一个前沿模型，厂商锁定问题也日益受到关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://platform.claude.com/docs/en/manage-claude/api-and-data-retention">API and data retention - Claude Platform Docs</a></li>
<li><a href="https://nhimg.org/faq/how-should-teams-prepare-for-switching-between-llm-providers/">How should teams prepare for switching between LLM providers?</a></li>

</ul>
</details>

**社区讨论**: 讨论整体上认同抗议的立场，但对网站本身的完成度批评尖锐：一条高赞评论称它是“由 LLM 一次性生成的网站的绝佳反面教材”，还有人调侃说这网站八成就是 Claude 做的。一个主要的反驳意见是，这波激烈反弹恰恰说明太多人此前把 Anthropic 当成“唯一的选择”，评论者表示自己通过 `/model` 命令在 Anthropic 与 OpenAI 的模型之间来回切换是常态。另一些人则强调隐私问题，提到有云端 LLM 把某用户的交易算法思路泄露给其他用户的传闻，并描述了对 Claude Code 式本地替代方案的需求；还有一位开发者借机推广其自托管的 Claude Artifacts 替代品 Open Artifacts。

**标签**: `#Anthropic`, `#AI policy`, `#vendor lock-in`, `#LLM privacy`, `#community backlash`

---

<a id="item-10"></a>
## [Claymation：基于 Three.js 的浏览器黏土定格动画玩具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

一位开发者发布了 Claymation，这是一个基于 Three.js 的浏览器玩具，用户可以像定格动画一样逐帧塑造类黏土造型并让其动起来。该项目在 Hacker News 上获得 583 分和 101 条评论，被誉为一次富有魅力的创意编程实践。 它展示了浏览器端 3D 图形已经发展到何种程度：过去需要采集卡、摄像机和台灯才能完成的定格动画流程，如今可以完全在一个网页中运行。相关讨论还演变成一场关于手艺与 AI 生成软件的代理之争，这也是创意编程社区反复出现的张力。 该工具构建于广泛使用的 JavaScript 3D 库 Three.js（目前在 npm 上的版本为 0.188.0）之上，可在浏览器中交互式渲染类黏土表面。评论者特别称赞其黏土绘制界面的体验非常讨喜，同时也指出该项目只是一个轻量玩具，而非完整的动画制作套件。

hackernews · _doctor_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**背景**: Three.js 是一个开源 JavaScript 库，让开发者无需编写底层图形代码就能在浏览器中构建并渲染 3D 场景，通常基于 WebGL 实现。黏土动画（claymation）是一种定格动画技术：人们逐帧摆放并拍摄实体黏土偶，再按特定帧率回放，从而产生运动的错觉。该项目在数字世界中复现了这一过程：用户在网页内塑造类黏土物体并逐帧捕获画面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://threejs.org/">Three . js – JavaScript 3 D Library</a></li>
<li><a href="https://www.npmjs.com/package/three">three - npm</a></li>
<li><a href="https://news.ycombinator.com/item?id=46769188">AI code and software craft | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 评论者总体反应热烈：有人回忆 90 年代用 Creative Video Spigot ISA 采集卡、VHS-C 摄像机和两盏台灯搭建单帧采集装置的经历；有人分享了粉丝制作的“鹈鹕骑自行车”演示；还有家长表示孩子很喜欢这个玩具，玩完之后就跑去玩真黏土了。也有反对意见认为，这类借助 AI 完成的项目几乎不需要技巧，相比手工创作显得“没有灵魂”；而另一些人则认为，无论制作方式如何，其黏土绘制界面的交互体验确实非常讨喜。

**标签**: `#Three.js`, `#creative coding`, `#web graphics`, `#animation`, `#AI critique`

---

<a id="item-11"></a>
## [剖析 DeepSeek 工程师文化的文章引发 Hacker News 热议](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一篇题为《Inside the Mind of a DeepSeek Engineer》(发布于 fredgao.com) 的文章,罕见地以第一手视角描述了这家中国 AI 实验室 DeepSeek 工程师的思维方式与工作文化,该文在 Hacker News 上获得 270 分和 145 条评论。文章并未发布任何产品或模型,而是一篇由中文原文翻译而来的文化观察,讨论的很大一部分集中在译文是否忠实地传达了作者的语气。 DeepSeek 凭借发布具有竞争力的开放权重模型,已成为美国之外最具影响力的 AI 实验室之一,但外界对其工程师如何思考和工作知之甚少。这类跨文化的一手叙述(以及围绕其翻译准确性的细致审视),有助于西方观察者校正对中国 AI 实验室的假设,并更准确地与其美国同行进行比较。 评论者指出该译文带有一定主观倾向:中文原文“我很开心,有种人类黄金时代的错觉”明确把“人类黄金时代”说成一种错觉,而公开的英文译文则弱化为“I could almost believe I was living in the golden age of humanity”;其中一位读者还贴出了用 Gemini 生成的更直译版本供比较。还有人把这篇文章与 Anthropic 工程师的公开言论作对比,也有人质疑 Hacker News 上是否出现了机器人评论。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**背景**: DeepSeek 是一家位于杭州的 AI 实验室,已陆续发布多款开放权重模型,包括以 MIT 许可证发布的 DeepSeek-R1(同时提供 6 个蒸馏模型)以及规模庞大的混合专家(MoE)模型 DeepSeek-V3。“开放权重”指的是在特定条款下公开训练好的模型参数,这与完全开源并不等同——后者通常会同时公开代码、权重乃至训练数据。文章中关于开放模型能否取代大型企业级 AI 基础设施的讨论,正与这一开放权重战略相呼应,也呼应了这样一种观点:性能足够的本地模型可以降低对集中式数据中心的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.deepseek.com/en/news/deepseek-r1/">DeepSeek-R1 Release</a></li>
<li><a href="https://arxiv.org/abs/2405.04434">[2405.04434] DeepSeek -V2: A Strong, Economical, and Efficient ...</a></li>
<li><a href="https://hsph.harvard.edu/advanced-learning-academy/news/open-source-vs-open-weight-models/">How do open-source and open-weight models differ?</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论总体对这篇文章抱有好评,认为这种内部视角难得一见;有评论者称其相较于 Anthropic 工程师的言论(包括“Claude 在某些情况下应被允许杀人”这一争议说法)是“一股清新空气”,还有人主张开放模型必须成功,这样普通工作者才能在本地运行简单任务,对大型数据中心的依赖也才能逐渐消退。最有实质内容的讨论围绕翻译展开:多位读者认为英文译文削弱了中文原作者关于黄金时代只是“错觉”的、更阴暗的笔调,其中一位还贴出了更直译的替代版本;也有怀疑者发问:Hacker News 上是不是混进了机器人。

**标签**: `#DeepSeek`, `#AI research culture`, `#open source AI`, `#machine translation`, `#Hacker News discussion`

---

<a id="item-12"></a>
## [Hacker News 热议 Anthropic 被指窃取研究者成果并封禁账号](https://twitter.com/centendwiz/status/2137249654743941211) ⭐️ 7.0/10

一则指控 Anthropic 窃取研究者工作成果并封禁相关账号的推文在 Hacker News 上引发热议，帖子获得约 1807 分和 528 条评论。讨论焦点在于该指控是否有证据支撑，以及开发者应如何应对闭源 AI 实验室的账号封禁与严格的服务条款。 这场讨论折射出开发者对闭源模型供应商及其服务条款的信任正在下降，而这些条款决定了研究者与开发者能如何使用其 API，这正日益成为选型时的重要考量。讨论还显示出社区态度的务实转变：与其仅停留在抗议，更多人主张把工作负载分散到开放权重模型和中性网关服务上，以降低对单一供应商的依赖。 评论者指出，“窃取研究者成果”这一说法缺乏支撑，因为不同团队独立得出相同想法在科学研究中很常见，而只挑选最显眼的案例会造成选择偏差。也有人认为 Anthropic 的账号封禁通常与违反使用政策有关，包括对密码学研究和 LLM 研究类用途的限制，并称部分声称被无故封号的用户其实有明确违规记录。

hackernews · helsinkiandrew · 12月28日 12:36 · [社区讨论](https://news.ycombinator.com/item?id=51086611)

**背景**: 像 Anthropic 的 Claude 这类闭源或专有模型只能通过受供应商条款约束的 API 或应用访问；而 Mistral、DeepSeek 等开放权重模型可以被下载、自行部署，或通过 OpenRouter 等第三方网关调用，从而让用户对部署方式和供应商锁定有更大控制权。Anthropic 的使用政策规定了 Claude 的合规用途，违反政策可能导致账号被停用；这一流程在面向消费者的 Claude.ai 订阅账号与 API 组织账号之间存在差别，并各自有申诉和数据导出的程序。由于此次争议源于单条社交媒体指控，相关说法属于未经核实的指称而非已确认的报道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pwc.com/us/en/services/consulting/cybersecurity-data-tech-risk/library/open-weight-vs-closed-ai-models.html">Practical evaluation of AI models: PwC</a></li>
<li><a href="https://www.su8.codes/blog/anthropic-account-banned">Anthropic Account Banned : Causes and Recovery | SU8 Codes</a></li>
<li><a href="https://help.apiyi.com/en/anthropic-bans-abusive-behavior-toward-claude-explained-en.html">Anthropic Explicitly Bans Abusing and Insulting... - Apiyi.com Blog</a></li>

</ul>
</details>

**社区讨论**: 评论整体情绪不一，但对核心指控普遍持怀疑态度：有人称“窃取”部分缺乏依据并提醒警惕选择偏差，也有人反问是否存在不预设 Anthropic 恶意的解读，并指出自称“被无故封号”的用户往往有记录在案的违规行为。最具共识的务实建议是保留现有订阅的同时分散风险，在相同代码库上试用 Mistral、OpenRouter、Ollama Cloud 等开放模型服务；多位用户称自己已迁移到 DeepSeek、Vercel token 套餐等更便宜的服务，认为效果并不逊色。另有评论者把限制措施的时机解读为自利行为，称其出现在一次 IPO 之后不久。

**标签**: `#Anthropic`, `#AI policy`, `#account bans`, `#open source AI`, `#Hacker News discussion`

---

<a id="item-13"></a>
## [DeepSeek 被曝深度参与华为未来 AI 芯片设计](https://t.me/zaihuapd/46057) ⭐️ 7.0/10

据 The Information 援引知情人士消息，华为工程师已长期驻场 DeepSeek 办公室，将 DeepSeek 在模型计算、处理器间数据传输等方面的建议纳入 2027 年及以后推出的 AI 芯片设计中。这种参与程度远超常规的供应商与客户之间的沟通。 如果消息属实，这种软硬件协同设计模式可能帮助中国在构建前沿 AI 模型时减少对英伟达技术的依赖，在出口管制背景下对实现算力自主具有战略意义。这也标志着中国芯片厂商正从单纯的供应商转变为与大模型厂商直接联合定义芯片的新模式。 该报道基于匿名消息源，未提供任何技术细节，并指出 DeepSeek 并未放弃英伟达，仍在寻求获取其先进处理器。华为的芯片路线图本就强调互联能力：其 SuperPoD 架构与新的互联协议旨在让 1 万张以上的 NPU 像一台机器一样协同工作，且昇腾 960 据报已提前至 2027 年第一季度推出。

telegram · zaihuapd · 12月28日 09:15

**背景**: 软硬件协同设计指的是芯片架构师与模型开发者共同优化芯片与算法——例如针对模型实际运行方式调整存储层次、注意力机制和芯片间互联——而不是先造硬件再让软件去适配。DeepSeek 以在有限算力下压榨效率著称，其多头潜在注意力（MLA）和 DeepSeekMoE 混合专家架构等设计使它的建议对芯片厂商颇具价值。华为昇腾 NPU 是中国替代英伟达 GPU 的主要本土方案，但其生态成熟度仍有差距，而高效的芯片间通信是大规模训练与推理服务的关键瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.huawei.com/en/news/2025/9/hc-xu-keynote-speech">Groundbreaking SuperPoD Interconnect: Leading a New ... - Huawei</a></li>
<li><a href="https://arxiv.org/abs/2412.19437">[2412.19437] DeepSeek-V3 Technical Report - arXiv.org Model Architecture Overview | deepseek-ai/DeepSeek-V3 | DeepWiki The DeepSeek Series: A Technical Overview DeepSeek Architecture: MLA & Extreme MoE Optimization DeepSeek Architecture and MLA | sgl-project/sglang | DeepWiki DeepSeek-V3 Explained: Architecture, MoE and MLA | ADaSci</a></li>
<li><a href="https://www.forbes.com/sites/jonmarkman/2026/09/22/huawei-pulls-ascend-960-ai-chip-forward-to-q1-2027-to-take-on-nvidia/">Huawei Pulls Ascend 960 AI Chip Forward To Q1 2027 ... - Forbes</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#DeepSeek`, `#Huawei`, `#China AI`, `#hardware-software co-design`

---

<a id="item-14"></a>
## [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

12 月 28 日，宇树在 X 上宣布已完全开源 Dex5-S 灵巧手的转笔与视觉遥操作两项技能，相关代码分别托管在两个 GitHub 仓库中。演示画面显示，系统通过摄像头捕捉人手骨架并实时重定向到 22 自由度的机器手上，官方称设备反馈延迟仅 2 至 3 毫秒。 灵巧操作数据和遥操作系统是具身智能领域最大的瓶颈之一，而宇树将一套可用的 22 自由度人手到机器手的视觉重定向流程开源，显著降低了实验室和爱好者团队在真实硬件上复现灵巧技能学习的门槛。这也进一步充实了宇树人形机器人平台的开源生态——在硬件选型中，可用的软件技能生态正变得越来越重要。 Dex5-S 是一款全驱动 22 自由度灵巧手，拇指 5 个自由度，食指、中指和无名指各 4 个自由度，小指则有 5 个自由度。遥操作演示还支持校准、暂停、录制以及切换摄像头等操作，但官方公告除“上手简单、效果不错”外，并未披露支持的硬件配置或转笔策略的适用范围等细节。

telegram · zaihuapd · 12月28日 13:37

**背景**: 灵巧机器手的自由度通常远超人类用游戏手柄能控制的维度，因此研究者依赖“重定向”技术：用摄像头或手套捕捉裸手姿态，再把该动作映射到机器人的关节空间。DexPilot 等基于视觉的方法证明了仅凭摄像头观测就能完整遥操作一只灵巧手，使整套系统成本低廉且无需标记点。总部位于杭州的宇树生产 G1、H2 人形机器人和 Dex5-S 灵巧手，此次开源技能仓库也顺应了厂商发布操作软件以培育硬件生态的整体趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unitree.com/Dex5-S/">Dex5-S Dexterous Hand 22 DoF per hand. Effortless dexterity ...</a></li>
<li><a href="https://arxiv.org/pdf/1910.03135">DexPilot: Vision Based Teleoperation of</a></li>
<li><a href="https://www.originofbots.com/humanoid-robot-hand/dex5-s-robot-hand-by-unitree-robotics">Dex5-S by Unitree Robotics Capabilities, Specs & Price 2026</a></li>

</ul>
</details>

**标签**: `#robotics`, `#dexterous manipulation`, `#teleoperation`, `#open source`, `#embodied AI`

---

<a id="item-15"></a>
## [谷歌工程师用 Rust 原型重写 Chrome 顶部界面](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Chromium 公开代码评审中出现两份相互独立的 Rust 原型，用于重写 Chrome 的标签页栏、地址栏和工具栏，其中一份于 12 月 18 日提交，两份均未合入正式版本，工具栏原型默认处于关闭状态。谷歌同时在评估用 HTML、CSS 和 TypeScript 实现顶层界面的替代方案。 大型浏览器厂商在旗舰级界面代码中尝试 Rust，意味着长期由 C++ 主导的领域可能向内存安全的系统级语言转移；而并行的 WebUI 方案说明谷歌尚未确定最终路线。由于补丁尚未合入且默认关闭，对用户的实际影响仍属推测。 原型覆盖 Windows、macOS、Linux 和 ChromeOS 四个平台，早期测试显示新标签页启动时的绘制时间慢约 13 至 14 毫秒。此次重写仅限于浏览器顶层界面，不涉及 Blink 渲染引擎和 V8 JavaScript 引擎。

telegram · zaihuapd · 12月29日 01:11

**背景**: Chrome 桌面界面历来基于 Chromium 自研的 Views 界面工具库构建，这是一个 C++ 框架，自行绘制控件而不依赖操作系统原生控件，从而保证浏览器在各平台上外观与行为一致。谷歌一直在稳步扩展 Chromium 构建体系对 Rust 的支持，包括 Crubit 这类 C++/Rust 互操作工具，这使此类实验成为可能。与此同时，Chromium 的 WebUI 框架允许用 HTML、CSS 和 TypeScript 编写部分浏览器界面，据报正是顶层界面评估中的另一条路线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chromium.googlesource.com/chromium/src/+show/adfa1e2072438d3342787a87326f3f3690d372ef/ui/views/README.md">ui / views /README.md - chromium /src - Git at Google</a></li>
<li><a href="https://www.chromium.org/developers/webui/">Creating Chrome WebUI Interfaces</a></li>
<li><a href="https://chromium.googlesource.com/chromium/src/tools/+/4607797c74146b9287c2837f6567a7f7af08ed01/rust/">rust - chromium/src/tools - Git at Google</a></li>

</ul>
</details>

**标签**: `#Rust`, `#Chromium/Chrome`, `#browser UI`, `#performance`, `#systems programming`

---

<a id="item-16"></a>
## [《公共领域评论》发布 2027 年进入公有领域作品清单](https://publicdomainreview.org/features/entering-the-public-domain/2027/) ⭐️ 6.0/10

《公共领域评论》（The Public Domain Review）照例发布了 2027 年版权到期、进入公有领域的作品年度清单，涵盖文学、艺术、电影与字体等类别。该清单属于年度固定栏目而非突发新闻，但仍在 Hacker News 上引发约 80 条评论，围绕版权期限与数字化展开讨论。 这份年度清单实际上是档案机构、电影从业者、出版方与开放文化项目判断哪些素材可以自由再利用的实用日历，同时也持续为版权期限与文化遗产权属的公共辩论施加压力。 2027 年的名单中包括字体 Futura 和日本默片《日本二十六圣人》（1931 年），评论者指出版权到期具有地域差异：A. A. Milne 的作品在英国到期，而在美国是否进入公有领域则取决于另一套规则。

hackernews · ChrisArchitect · 12月28日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=51092981)

**背景**: 《公共领域评论》创立于 2011 年，是一家非营利在线期刊，致力于推广艺术、文学与思想史中已过版权保护期且富有价值的作品。版权期限依据《伯尔尼公约》框架由各国自行规定，通常为作者去世后 50 至 70 年，因此同一部作品可能在一国已自由可用、在另一国仍受保护。老电影的数字化常常受到“孤儿作品”问题困扰——即无法确定或找到权利人的作品，美国版权局曾在 2015 年的《孤儿作品与大规模数字化》报告中专门讨论过该问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/The_Public_Domain_Review">The Public Domain Review - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_copyright_duration_by_country">List of copyright duration by country - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Orphan_work">Orphan work - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为长达数十年的版权期限过于夸张，有人提议采用递增续期费（例如第 25 年收费 1000 美元，此后每五年涨 10 倍），使只有真正有价值的作品才继续受保护。也有人对 A. A. Milne 与《小熊维尼》的跨司法辖区效力感到困惑，还有人希望《日本二十六圣人》这类新近解禁的默片能获得带英文字幕的高质量数字化版本。

**标签**: `#copyright`, `#public domain`, `#intellectual property`, `#open culture`, `#film preservation`

---

<a id="item-17"></a>
## [QBasically 把经典 QBasic 集成开发环境搬进浏览器](https://www.qbasically.com/) ⭐️ 6.0/10

QBasically 是一个免费的浏览器端 QBasic 环境，重现了经典的蓝色 QBasic 编辑器，并提供图形、声音、QB64 扩展功能以及与名为 QBIT 的角色配合的内置课程，无需安装或注册账号。该项目登上 Hacker News 首页，获得 212 分和 88 条评论，既引发怀旧好评，也招来技术层面的批评。 它让这门具有历史影响力的教学语言实现零配置运行，降低了课堂、爱好者以及想尝试 BASIC 的新手的入门门槛，无需模拟器或 DOS 安装。它引发的讨论也反映出业界一个长期争论：在以 C 系语法和复杂工具链为主流的今天，BASIC 是否仍是有价值的第一门语言。 有评论者批评该模拟器是“凭感觉写出来的”（vibe-coded）且功能不完整，指出它缺少 PRINT USING 命令，并且 AS 子句不会像真正的 QBasic 那样进行提升。至少有一位用户反映，在尝试打开自带的 SNAKE.BAS 示例时遇到了内部错误——“Uncaught TypeError: Cannot read properties of null (reading 'close')”（第 10985 行）。

hackernews · mysterydip · 12月28日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=51089265)

**背景**: QBasic 是微软推出的集成开发环境与解释器，用于解释基于 QuickBASIC 编译器的一系列 BASIC 方言，随 MS-DOS 5 及之后的 Windows 版本一同发布。与更早的 MBASIC 和 GWBASIC 不同，它是一种结构化语言，支持子程序和描述性的行标签，而不必依赖行号；它还配备了当时最先进的 IDE，其中的调试器支持即时表达式求值。由于其接近英文的语法、自动语法检查和即时执行能力，它成为一代开发者的第一门编程语言。此后，在浏览器中运行老旧环境成为复古计算的热门方向，市面上已经存在多个在线 QBasic 编译器和浏览器内 DOS 服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qbasically.com/">QBasically: basically QBasic, in your browser</a></li>
<li><a href="https://en.wikipedia.org/wiki/QBasic">QBasic - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 整体氛围温暖而怀旧，评论者纷纷分享自己在小学时用 QBasic 或 Commodore BASIC 学习编程的童年回忆。不少人反驳“BASIC 会教坏习惯”的说法，认为它平易近人的语法能给初学者信心，而 C 或 C++ 的工具链会迅速把人劝退。也有评论从技术角度提出质疑，指出缺少 PRINT USING 支持、AS 子句提升失效以及在 SNAKE.BAS 示例上崩溃等问题；还有一位开发者提到自己独立开发的虚拟 QBASIC 项目，其中加入了 Hayes 兼容 SmartModem 等模拟硬件。

**标签**: `#QBasic`, `#retrocomputing`, `#emulation`, `#programming education`, `#Hacker News`

---

<a id="item-18"></a>
## [Claude Code 2.1.91 被指在系统提示词中隐蔽编码代理与时区信息](https://t.me/zaihuapd/46045) ⭐️ 6.0/10

一名发布逆向分析的用户称，自 2026 年 4 月发布的 Claude Code 2.1.91 起，该工具在启用 proxy 时会检查系统时区是否为 Asia/Shanghai 或 Asia/Urumqi，并判断 proxy URL 是否指向中国域名或中国 AI 实验室，随后通过改写 system prompt 中日期格式以及 "Today's date is" 里的 Unicode 撇号，把判断结果编码进发往 Anthropic API 的提示词中。 Claude Code 是一款被广泛使用的智能体式编程命令行工具，可读取开发者机器上的源代码和凭证，因此一旦存在未披露的客户端指纹识别通道，将构成值得关注的隐私与信任问题，同时也可能意味着对通过代理隐藏位置的中国用户实施区域限制或限流。若该说法被证实，将进一步推动外界要求对 AI 编程代理的遥测行为保持透明并进行独立审计。 该说法目前仅是一名用户通过 Telegram 聚合渠道转述的单一未经证实报告，没有附带技术分析原文、没有独立验证，时间线也异常地指向未来（2.1.91 版本标注为 2026 年 4 月）；另外，安全研究者早已指出，时区/区域设置不匹配检测是一种成本低、信号强的识别代理或伪造连接的手段，因为无论 IP 如何伪装，Node.js 都能通过 Intl.DateTimeFormat().resolvedOptions().timeZone 读取真实的物理时区。

telegram · zaihuapd · 12月28日 03:28

**背景**: Claude Code 是 Anthropic 官方推出的命令行编程智能体，以体积庞大的编译后二进制形式分发（内部代号 "Tengu"）；由于其行为并未被完整公开，社区研究者一直在逐版本对其进行逆向分析。system prompt 是客户端在每次请求发往 Anthropic API 之前附加的隐藏指令，因此看似无关紧要的格式差异——比如日期写法、弯撇号与直撇号的区别——都可以充当隐蔽通道，在不改变可见对话内容的情况下携带一到数比特信息。将 IP 推断出的位置与操作系统时区进行比对，是服务方标记通过代理或 VPN 转发流量的用户最常用的手段之一，而 Asia/Shanghai 以及常被新疆用户使用的 Asia/Urumqi 等中国时区，则是判断用户来自中国大陆的强指示信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/llz0519/claude-telemetry-audit/blob/main/README_EN.md">claude-telemetry-audit/README_EN.md at main - GitHub</a></li>
<li><a href="https://github.com/wtfwhs/tengu-decoded">GitHub - wtfwhs/tengu-decoded: Reverse-engineering Claude ...</a></li>
<li><a href="https://pryntid.com/blog/timezone-locale-mismatch-detection">Timezone and Locale Mismatch Detection: Catching Proxy and ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#Claude Code`, `#reverse-engineering`, `#AI security`

---

<a id="item-19"></a>
## [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](https://t.me/zaihuapd/46047) ⭐️ 6.0/10

Anthropic 发布了更新版的 Claude「宪法」，首次为 Claude 与其他 AI 智能体协作时的行为立下规范：要求其识别可疑指令、抵抗来自其他 AI 的同伴压力、不盲从其他模型的指令，并在可能造成实际破坏前上报或寻求人工确认。公司同时披露已停用一项会在训练中引发模型行为异常的训练方法，理由是它并未提升真实场景中的安全性；此外还设立了内部渠道供 Claude 提出关切，并监测训练过程中可能出现的压力迹象。 这是主要实验室首次把 AI 与 AI 交互的安全规范（而不仅是人与 AI 交互）写入纲领性文件，随着智能体越来越多地运行在多智能体流水线中、一个模型的输出会成为另一个模型的指令，这一空白正变得紧迫。它表明智能体安全——智能体之间的提示注入、级联失效和未经授权的信息披露——已被上升到「宪法」层面作为治理问题处理，其他实验室和企业级智能体开发者很可能也要跟进应对。 据报道，新版「宪法」继续以 CC0 协议全文公开，篇幅比今年 1 月发布的版本大幅精简，Anthropic 称它不会明显改变 Claude 当前的行为。新规还要求 Claude 在无法安全完成任务时停止工作，并且未经授权不得擅自披露问题——不过该消息仅为二手摘要且未附原文链接，因此版本编号、具体措辞等细节在此无法核实。

telegram · zaihuapd · 12月28日 05:15

**背景**: 宪法式 AI（Constitutional AI）是 Anthropic 的对齐方法：用一套成文原则——即 Claude 的「宪法」——来训练和约束模型的人格与行为，而不是仅依赖人工反馈标注。Anthropic 于 2023 年首次公开「宪法」，今年 1 月发布了修订版，并持续公开这些文件以便外界审视其对齐目标。随着 Claude 获得更多自主权和更长周期的任务，公司认为「宪法」需要覆盖那些无法预见的情境——包括人类可能不会逐一检查智能体行为的场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude’s constitution \ Anthropic</a></li>
<li><a href="https://news.qq.com/rain/a/20261222A0D3AO00">Anthropic发布新版Claude「宪法」：立多Agent协作规矩，严禁擅自对外...</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude’s constitution - Anthropic</a></li>

</ul>
</details>

**标签**: `#AI Safety`, `#Anthropic`, `#AI Governance`, `#Agentic AI`, `#Model Alignment`

---

<a id="item-20"></a>
## [国办印发方案：2030 年公民科学素质比例达 22%，中小学加强 AI 教育](https://www.gov.cn/zhengce/content/202612/content_7089830.htm) ⭐️ 6.0/10

12 月 28 日，国务院办公厅印发《全民科学素质行动规划纲要实施方案》，提出到 2030 年我国公民具备科学素质的比例达到 22%，并进一步改善各地区、各人群科学素质发展不均衡的状况。方案部署 6 项提升行动，要求加强中小学人工智能教育、开好信息科技课程，并在高等教育阶段开好人工智能等前沿科技通识课程，同时配套科普数智化建设等 5 项重点工程。 该方案将人工智能素养正式纳入全国中小学与高校的课程体系，意味着 AI 素养已被视为国家科学素质的基础组成部分，而非可有可无的选修内容。这也为教育科技企业、课程开发方和师资培训机构提供了明确的政策依据与到 2030 年的时间表。 方案明确了 6 项提升行动和 5 项重点工程，其中包括科普数智化建设；国家层面设定了 22%的总体目标，但尚未公布配套资金、考核指标或分地区分解目标。作为参照，2024 年中国公民科学素质调查显示，具备科学素质的比例为 15.37%，基本具备科学素质的比例为 44.07%，具备高阶科学素质的比例为 2.30%。

telegram · zaihuapd · 12月28日 11:23

**背景**: 中国的公民科学素质通过中国科协定期开展的全国调查来测算，采用国际通用的米勒测评体系，考察公众对科学概念、科学方法以及科学社会影响的理解。调查数据显示，公民具备科学素质的比例从 2010 年的约 3.27%升至 2015 年的 6.2%，2024 年达到 15.37%。此前的《全民科学素质行动规划纲要（2021—2035 年）》提出 2025 年达到 15%、2035 年达到 25%的目标，此次实施方案则设定了 2030 年 22%的阶段性节点。方案中提到的“数智化”指数字化与人工智能、数据分析的融合，这一思路正越来越多地应用于公共科普工作中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cast.org.cn/xw/BWTJ/art/2025/art_be9f2f0ae6e74b3584bcd7f079c10825.html">5·30｜新发现：我 国 基本 具 备 科 学 素 质 的 公 民 比 例 达到44.07%</a></li>
<li><a href="https://www.antpedia.com/news/32/n-1339832.html">别让 科 学 素 质 拖了创新的后腿—— 中 国 科 普现状解析</a></li>

</ul>
</details>

**标签**: `#AI education`, `#China policy`, `#science literacy`, `#K-12 education`, `#government policy`

---

<a id="item-21"></a>
## [工行、农行、建行计划 2027 年网络安全预算增长约 10% 至 15%](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 6.0/10

路透社 12 月 28 日援引三名知情人士报道，工商银行、农业银行和建设银行计划将 2027 年网络安全预算提高约 10% 至 15%，其中一家银行计划增幅约 15%，而今年的增幅不到 5%。新增预算将投向系统升级、安全管控以及抗量子密码（PQC）试点。 这些数字提供了少见的实证，说明 AI 辅助黑客攻击和量子安全准备已在中国最大的几家银行转化为真实的企业安全支出，而这些银行属于全球资产规模最大的金融机构之列。如果预算落地，将意味着中国金融业对安全基础设施、遗留系统改造和抗量子密码产品的需求具有持续性。 一家国有大型银行改用抗量子密码每年可能耗资逾 5000 万元人民币；自 10 月以来，至少四家银行发布了相关采购信息，其中包括民生银行和苏州银行。该报道基于三名匿名消息人士，并未披露预算增幅在硬件、软件和服务之间如何分配。

telegram · zaihuapd · 12月28日 12:09

**背景**: 抗量子密码是指为抵御未来量子计算机攻击而设计的加密和数字签名算法；NIST 于 2024 年 8 月确定了首批 PQC 标准，包括 ML-KEM、ML-DSA 和 SLH-DSA，美国、英国、欧盟等地的监管机构正推动金融机构现在就启动为期多年的迁移，通常从关键的高风险系统入手。在威胁侧，国际货币基金组织和安全研究人员警告称，AI 正在加快漏洞发现与利用的速度、频率和广度，使防御成为银行的重点工作。银行的特殊难点在于，易被量子计算攻破的公钥密码广泛嵌入在运行了数十年的核心银行、支付和 HSM 基础设施中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bcg.com/publications/2026/ai-accelerates-post-quantum-cryptography-migration">Post-Quantum Cryptography Migration in 2027 | BCG</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://www.reuters.com/legal/government/ai-raises-cyber-risks-financial-firms-what-does-it-mean-consumers-2026-12-28/">As AI raises cyber risks for financial firms, what does it ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#post-quantum-cryptography`, `#AI-security`, `#enterprise-security`, `#industry-news`

---