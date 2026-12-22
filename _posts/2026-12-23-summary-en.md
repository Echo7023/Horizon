---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 34 items, 21 important content pieces were selected

---

1. [SGLang Ships v1.0.1, Its First Major 1.0-Line Release](#item-1) ⭐️ 8.0/10
2. [SpaceX Starship Flight 16 caught by launch tower in reusability milestone](#item-2) ⭐️ 8.0/10
3. [Mistral Discovery: Frontier AI in the hands of scientists](#item-3) ⭐️ 8.0/10
4. [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](#item-4) ⭐️ 8.0/10
5. [Claude Sonnet 5.6 and Opus 5.6 launch alongside pretraining research ban](#item-5) ⭐️ 8.0/10
6. [Samba Patches CVSS 9.8 Flaw Allowing Anonymous Password Hash Theft](#item-6) ⭐️ 8.0/10
7. [Kansas Declares Emergency After AI Cyberattack Takes Down Unemployment System](#item-7) ⭐️ 8.0/10
8. [IntechOpen Chapter Frames Endometriosis as a Cancer-Like Phenomenon](#item-8) ⭐️ 7.0/10
9. [Bosch launches official heat pump APIs for local and remote access](#item-9) ⭐️ 7.0/10
10. [Claude Opus 5.6 Requires Data Retention by Default](#item-10) ⭐️ 7.0/10
11. [Moonshot AI launches Kimi K3.2 Flash, its first Flash-tier model, at ¥2/¥8 per million tokens](#item-11) ⭐️ 7.0/10
12. [Anthropic Releases ~80-Page 'Claude Constitution' at Davos](#item-12) ⭐️ 7.0/10
13. [Git 2.98 released, its unusual version jump paving the way for Git 3.0](#item-13) ⭐️ 7.0/10
14. [MiniMax partners with four Chinese EDA leaders; M4 completes million-gate chip flow](#item-14) ⭐️ 7.0/10
15. [OpenWrt 25.12.7 patches 13-year-old uhttpd pre-auth root RCE flaw](#item-15) ⭐️ 7.0/10
16. [OpenRouter Adds "Verified ZDR" Label for Zero-Retention Providers](#item-16) ⭐️ 6.0/10
17. [HN debate: is Anthropic's safety-first stance becoming a trust liability?](#item-17) ⭐️ 6.0/10
18. [Blood: A Self-Hosted Safe Systems Language Debuts on GitHub](#item-18) ⭐️ 6.0/10
19. [Anthropic pilots 14-day 'speed limit' on self-improvement research](#item-19) ⭐️ 6.0/10
20. [TU Dresden Researcher Submits IETF Draft Proposing TLS 1.2 Deprecation](#item-20) ⭐️ 6.0/10
21. [SemiAnalysis: Inner Mongolia Has 34GW of Committed Data Center Capacity, Only ~4GW Delivered](#item-21) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [SGLang Ships v1.0.1, Its First Major 1.0-Line Release](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang released v1.0.1, the first release on its 1.0 line, consolidating 2,256 pull requests from 485 contributors. The release adds support for a large batch of new LLM, VLM, rerank, diffusion and VLA models — including Qwen4-35B-A3B, Mistral-Large-4, Inkling-2, Hy4, Amazon Ergo and Step-5-Preview — most of them accompanied by Cookbook documentation. The 1.0 line signals SGLang's maturation from a research-originated project into a stable production inference engine, and the breadth of new model support means teams deploying the newest open-weight models can do so on day one. The release also includes meaningful performance and usability gains across NVIDIA Blackwell/GB300/B200, AMD MI355X and NVFP4 serving paths, directly affecting inference cost and latency for operators. Notable items include PyTorch 2.15 support for CUDA 13.4, a `--training-free-loop` option that reuses a model's middle layers to boost reasoning (gpt-oss-20b scores 7.6 points higher on AIME 2025), `--quantization nvfp4_online` now working on dense models so a BF16/FP8 checkpoint can be served in NVFP4 without conversion, CUDA graphs for NVFP4 MoE prefill, and alpha-stage `sglang serve <model>` auto-recommending a launch command from the Cookbook. Installation requires allowing prereleases and the CUDA 13.4 PyTorch index.

github · Fridge003 · Dec 22, 05:08

**Background**: SGLang is an open-source high-performance serving framework for large language and multimodal models, originally developed by researchers behind LMSYS/Chatbot Arena; it co-designs a front-end programming language for multi-step LLM programs with an optimized runtime, and is commonly compared against vLLM and TensorRT-LLM for production inference. Model names like Qwen4-35B-A3B use mixture-of-experts (MoE) notation, where 35B is the total parameter count and A3B means roughly 3 billion parameters are activated per token, which is why such models can be served efficiently. An inference engine's value lies in how quickly it supports newly released architectures and how well it uses hardware features such as quantized weights and CUDA graphs.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang">GitHub - sgl-project/sglang: SGLang is a high-performance ... What is the SGlang Inference Engine, and How Does it Stack Up? Best LLM Inference Engines (2026): vLLM, SGLang & TensorRT-LLM What Is SGLang? 2026 Guide to the LLM Serving Framework AI Inference Engine (2026): SGLang vs vLLM | Inference.net</a></li>
<li><a href="https://www.sglang.io/">SGLang – Fast, Open-Source LLM & Multimodal Serving Framework</a></li>
<li><a href="https://www.betterclaw.io/blog/what-does-a3b-mean">What Does A3B Mean? MoE Models Like 35B-A3B Explained</a></li>

</ul>
</details>

**Tags**: `#sglang`, `#llm-serving`, `#inference-engine`, `#model-support`, `#release`

---

<a id="item-2"></a>
## [SpaceX Starship Flight 16 caught by launch tower in reusability milestone](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

On December 22, 2026, SpaceX's Starship Flight 16 lifted off from Starbase, Texas, and the returning Starship upper stage was successfully caught in mid-air by the mechanical "chopstick" arms of the launch tower. The mission had been intended to attempt catching both the Starship and its Super Heavy booster at the launch site, which SpaceX said would mark the first full recovery of an orbital launch system. Catching a returning orbital-class upper stage at the tower is the core enabler of rapid, aircraft-like reuse, which is what could finally move launch costs far below the current norm. A ship that returns to the pad instead of being expended — or even landing at sea — compresses refurbishment and turnaround time and is the key to making Starship's promised per-kilogram prices to low Earth orbit plausible. The full catch was not a clean sweep: per the flight's public record, one of the Super Heavy booster's 33 Raptor engines failed to relight for the boostback burn, which ended early after detecting insufficient propellant margins, so the booster diverted over the Gulf of Mexico and was destroyed by its flight termination system rather than being caught. Community analysis also noted that a full stack burns roughly a million dollars of methane and oxygen per flight, which at around 60,000 kg delivered to LEO works out to about $17 per kilogram on fuel alone before any other costs.

hackernews · iamronaldo · Dec 22, 19:46 · [Discussion](https://news.ycombinator.com/item?id=51012156)

**Background**: Starship is SpaceX's fully reusable two-stage launch system, consisting of the Super Heavy booster and the Starship upper stage, both powered by Raptor engines burning liquid methane and liquid oxygen. Instead of landing legs, SpaceX designed its launch tower at Starbase — nicknamed "Mechazilla" — with two giant mechanical arms, the "chopsticks," which close around hardpoints on the vehicle as it hovers beside the tower, using the grid fins to take the load. The company first caught a Super Heavy booster in 2024 and first caught the upper stage on Flight 15, so Flight 16 was meant to combine both recoveries into a single mission and thereby close the loop on recovering an entire orbital launch vehicle.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Starship_flight_16">Starship flight 16 - Wikipedia</a></li>
<li><a href="https://www.spacex.com/launches/starship-flight-16">Starship Flight 16 - SpaceX</a></li>
<li><a href="https://spacenexus.us/blog/how-spacex-catches-rockets-mechazilla">Mechazilla: How SpaceX's Tower Catches Super Heavy Boosters</a></li>

</ul>
</details>

**Discussion**: Sentiment is overwhelmingly enthusiastic: one commenter compared the moment to the Wright brothers at Kittyhawk, arguing that when the cost to space reduces to just the "gas to get there" the world changes again, and others talked about how moving it is to watch history happen live. The discussion also turned substantive, with a back-of-envelope calculation of roughly $17 per kilogram to LEO counting fuel alone and open questions about how far the rest of launch costs can be driven down, plus a reminder that Starship's controversial design choices — notably 33 engines on the booster, versus the Soviet N1's 30 — were doubted even inside SpaceX.

**Tags**: `#spacex`, `#starship`, `#aerospace`, `#reusable-rockets`, `#engineering-milestone`

---

<a id="item-3"></a>
## [Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral announces Discovery, a frontier-AI-for-science program with academic and industry partners (CNRS, INRIA, CERN, ASML, Samsung) aiming to put advanced models in researchers' hands.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**Tags**: `#AI`, `#Mistral`, `#LLM`, `#AI-for-Science`, `#Open Weights`

---

<a id="item-4"></a>
## [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Silicon has released a public beta that installs Linux on Apple Silicon Macs spanning the M1 through M6 generations, shipping installers for multiple distributions along with adapted kernel and drivers for display, speakers, and Wi-Fi. Early users report running the alphas for months on M1 Air, M4 Air, and M5 Max MacBook Pro hardware, with deep sleep, battery life, and general responsiveness working well enough for daily use. This is a notable milestone for broadening Linux support across Apple Silicon, a segment where hardware enablement has historically lagged badly behind x86 and even other ARM platforms. If the beta holds up, Mac owners who prefer Linux desktops gain a viable alternative to macOS on hardware they already like, and the project is also developing drivers for running Windows directly on Apple Silicon. Support quality varies by chip: the beta covers M1 through M6 SoCs, but some workloads still lag behind, with users noting that M3 models are not yet great for gaming. The alpha-to-beta effort has moved unusually fast, with community members describing display and GPU fixes being patched almost as fast as they could report them.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**Background**: Apple Silicon Macs do not boot like ordinary PCs: there is no standard BIOS or UEFI, so Linux projects must supply a custom bootloader and device tree configuration to tell the kernel how to talk to the hardware. The Apple GPU is also undocumented, requiring reverse engineering before free graphics drivers can be written — work pioneered by the Asahi Linux project for M1 and M2 machines. Aurora Silicon is a newer, AI-driven effort aiming at wider generational coverage, including M5 and M6, plus Windows support.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>
<li><a href="https://asahilinux.org/about/">About - Asahi Linux</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive about daily-driver usability, with some saying the experience finally makes a MacBook a viable Linux machine, though several raised concerns about the Omarchy base and about rough edges on M6 Mac Mini hardware. A recurring debate concerned Asahi Linux: one participant argued that its refusal to accept LLM-generated code has put it behind, predicting it may not continue much longer unless the policy changes, while others praised its pioneering work.

**Tags**: `#Linux`, `#Apple Silicon`, `#ARM`, `#Asahi Linux`, `#open source`

---

<a id="item-5"></a>
## [Claude Sonnet 5.6 and Opus 5.6 launch alongside pretraining research ban](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic released Claude Sonnet 5.6 and Claude Opus 5.6 at unchanged prices compared with their predecessors, with what appear to be major capability upgrades, plus a 2x usage limit and a free usage reset for subscribers during the holiday period. The launch is overshadowed by Anthropic's new policy, announced days earlier, that starting with its next Opus model, Claude will block research on LLM pretraining. Beyond the routine model refresh, the pretraining restriction is a significant policy move that could limit outside researchers' access to frontier AI tooling for foundational LLM work, and it sets a precedent other labs may follow. Critics argue it amounts to Anthropic pulling up the ladder behind itself, given that Anthropic openly credits AI assistance for accelerating its own research. Per Anthropic's announcement, the block spans pretraining research at every model size — training data, tokenizers, model architectures, optimizers and scaling — and blocked requests are routed to an older Claude model, while Anthropic's own research models are exempt. In response, a source-available license called MITNC-1.0 ("MIT + NO CLAUDE") has begun circulating, granting permissive terms to everyone except Anthropic, and reportedly already appears in 11,000 repositories.

rss · Simon Willison · Dec 21, 23:47

**Background**: Pretraining is the first and most compute-intensive stage of building a large language model, in which the model learns from massive text corpora; improvements at this stage — often called compute multipliers — can yield much stronger models for the same amount of compute. Anthropic co-founder Sam McCandlish framed the restriction as a safeguard against recursive self-improvement and an uncontrolled "intelligence explosion," while acknowledging the same risks apply to Anthropic itself, which he says guards and tests what it builds. The new models arrive amid stiff competition from GPT-6.3 Astra and Gemini 4 Neon, and Simon Willison tested Opus 5.6 by having it research SFO airport layouts and build an HTML/JavaScript animation of the terminals standing up into a stomping mech.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>

</ul>
</details>

**Discussion**: The restriction has gone down "like a lead balloon" with developers: the article notes that the protest-oriented MITNC-1.0 license spread to roughly 11,000 repositories, and frames the episode as Anthropic hedging against rivals catching up rather than pure safety, though no formal comment thread accompanies this item.

**Tags**: `#AI policy`, `#Anthropic`, `#Claude`, `#model releases`, `#AI research access`

---

<a id="item-6"></a>
## [Samba Patches CVSS 9.8 Flaw Allowing Anonymous Password Hash Theft](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8-rated memory disclosure flaw affecting every release since 3.4.0. An unauthenticated attacker can read up to 8 KiB of server memory per request, enabling theft of password hashes and, potentially, takeover of a domain controller. Samba is the standard SMB/CIFS implementation on Linux and Unix and is frequently deployed as an Active Directory domain controller, so an unauthenticated remote flaw of this severity exposes a very large installed base of file servers and domain controllers. Because the leaked memory can contain password hashes that remain valid after upgrading, a compromise can outlive the patch itself unless credentials are rotated. Credentials exposed before patching remain valid after the upgrade, so administrators who suspect an attack must change the affected passwords in addition to updating. Setting "restrict anonymous = 2" in smb.conf only blocks anonymous attacks and should be treated as a stopgap mitigation rather than a fix.

telegram · zaihuapd · Dec 22, 06:31

**Background**: Samba 是 SMB/CIFS 协议的开源实现，让 Linux 和 Unix 系统能够提供 Windows 风格的文件与打印共享，并可加入甚至充当 Active Directory 域控制器。域控制器保存着域内账户的密码哈希，攻击者一旦通过内存泄露拿到这些哈希，就可以借助 pass-the-hash 等手法直接以他人身份认证，而无需破解出明文密码。CVSS 评分是 0 到 10 的技术严重性标尺，9.8 分属于“严重”级别，通常意味着漏洞可被远程、无需认证且无需用户交互地利用，但它衡量的是通用严重性而非某一具体环境的实际风险。

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html">smb.conf - Samba</a></li>
<li><a href="https://safeguard.sh/resources/blog/what-does-a-cvss-9-8-score-tell-you-and-what-does-it-miss">What does a CVSS 9.8 score tell you, and what does it miss?</a></li>
<li><a href="https://blog.pentesthint.com/pass-the-hash-attack-explained/">Pass - the - Hash Attack Explained: Detection, Risks and... - Pentesthint</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#samba`, `#cve`, `#authentication`

---

<a id="item-7"></a>
## [Kansas Declares Emergency After AI Cyberattack Takes Down Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

On December 21, 2026, Kansas Governor Laura Kelly declared a disaster emergency and signed Executive Order 26-08 temporarily relaxing unemployment claim filing deadlines after an AI-driven cyberattack forced the state's unemployment insurance system offline. The Kansas Department of Labor said Social Security numbers, bank account details and other data of claimants who filed between July 1, 2018 and December 9, 2026 may have been exposed. This is one of the clearest examples yet of AI-automated attack tooling being used against government benefit infrastructure at scale, with the executive order stating that more than 30 states have been hit by similar attacks. The incident disrupted benefit payments and payroll for workers, exposed years of sensitive personal data, and is forcing a federal investigation and a reckoning over the aging IT systems that run state unemployment programs. The attack has reportedly been contained, but officials have given no timeline for full restoration of the system, and the short-term fix is procedural rather than technical — the executive order simply relaxes filing deadlines for affected claimants. As of December 10, unemployment benefit systems were unavailable in at least eight states including Texas, Maryland, New Jersey, Wisconsin, Kansas, Pennsylvania, South Carolina and South Dakota, and the Social Security Administration temporarily severed network links to all state unemployment systems to limit further compromise.

telegram · zaihuapd · Dec 22, 12:01

**Background**: U.S. states each run their own unemployment insurance (UI) programs, typically on aging, under-resourced IT platforms that hold Social Security numbers, bank account details and wage histories. AI-powered cyberattacks use machine learning or large language model tooling to automate and accelerate phases of the attack chain — such as vulnerability scanning, credential stuffing and filling out fraudulent benefit claims — making intrusions cheaper and more scalable than before. Early reports from the Associated Press indicated that at least 17 states' unemployment systems were targeted starting around December 4, 2026, with several taking their online portals offline as a precaution.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/unemployment-systems-offline-cyberattacks-ai-states-b545275efc95e5df6670ea1ea192e53c">Federal government is investigating AI cyberattacks on states ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/10/unemployment-insurance-websites-down-in-several-us-states-after-suspected-cyberattack.html">Unemployment insurance websites down in several U.S. states after...</a></li>
<li><a href="https://www.forbes.com/sites/steveweisman/2026/12/10/ai-powered-unemployment-fraud-attack-targets-agencies-in-17-states/">AI-Powered Unemployment Fraud Attack Targets ... - Forbes</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-powered attacks`, `#government IT`, `#data breach`, `#critical infrastructure`

---

<a id="item-8"></a>
## [IntechOpen Chapter Frames Endometriosis as a Cancer-Like Phenomenon](https://www.intechopen.com/chapters/1241764) ⭐️ 7.0/10

A chapter published on IntechOpen argues that endometriosis shares cancer-like molecular features, notably recurrent somatic mutations, and the argument sparked a large Hacker News discussion (455 points, roughly 140 comments). Reframing endometriosis, which affects more than 10% of women and is notoriously slow to diagnose, as a mutation-driven, cancer-adjacent process could reshape how researchers think about surveillance and treatment. It also illustrates a broader shift in cancer biology: cancer driver mutations are showing up in tissue that never becomes malignant. The chapter is a review-style argument rather than new clinical trial data, and the mutations discussed are the familiar cancer drivers seen in endometriosis lesions: KRAS, PIK3CA, loss of PTEN, and loss of ARID1A (BAF250a). The vast majority of such lesions do not progress to cancer, so "cancer-like" describes molecular overlap, not malignant potential.

hackernews · Topfi · Dec 22, 14:08 · [Discussion](https://news.ycombinator.com/item?id=51006911)

**Background**: Endometriosis is a chronic condition in which tissue resembling the uterine lining grows outside the uterus, causing severe pain — often recurring monthly — and it frequently takes years to be diagnosed. Somatic mutations are DNA changes acquired in body cells after conception; unlike germline mutations they are not inherited, and they accumulate with age and each round of cell division. Their role in cancer is well established, but recent sequencing studies have detected the same cancer-associated driver mutations in endometriosis lesions from patients who never developed cancer, which is the evidence this chapter builds on.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC5555376/">Cancer -Associated Mutations in Endometriosis without Cancer - PMC</a></li>
<li><a href="https://link.springer.com/article/10.1007/s43032-020-00451-9">Somatic Genomic Events in Endometriosis : Review of the Literature...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Somatic_mutation">Somatic mutation - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely sympathetic and shared personal experience: one built a symptom-tracking app with his wife to spot flare-up patterns, and another described how extensive excision surgery by an out-of-network specialist finally stopped his wife's recurrence, while noting specialists are booked out for months. A commenter who had worked on ARID1A in endometrial carcinoma added that cancer mutations in non-cancerous tissue are a broader emerging phenomenon, crediting Iñigo Martincorena (and the older concept of field cancerization) for kickstarting the interest.

**Tags**: `#endometriosis`, `#cancer-biology`, `#somatic-mutations`, `#women's-health`, `#medical-research`

---

<a id="item-9"></a>
## [Bosch launches official heat pump APIs for local and remote access](https://developer.bosch-homecomfortgroup.com/) ⭐️ 7.0/10

Bosch has released official developer APIs enabling local and remote access to its heat pumps, prompting discussion about open smart-home control, pricing, and the risk that vendors could later shut such APIs down.

hackernews · n03dic0de3 · Dec 22, 11:36 · [Discussion](https://news.ycombinator.com/item?id=51005157)

**Tags**: `#IoT`, `#smart home`, `#API design`, `#security`, `#interoperability`

---

<a id="item-10"></a>
## [Claude Opus 5.6 Requires Data Retention by Default](https://claude.com/changelog/claude-opus-5-6-data-retention) ⭐️ 7.0/10

Anthropic's changelog for Claude Opus 5.6 states that the model requires data retention by default, with retention enabled so that Anthropic's safety classifiers can operate. Zero data retention (ZDR) remains available only to eligible enterprise customers, while the rest of the Claude API carries a 30-day retention requirement. Data retention is now tied to access to a flagship model from a major AI vendor, which directly affects organizations bound by client confidentiality, GDPR, HIPAA, or other compliance regimes. Because the wording appeared alongside an automatic upgrade path from Opus 5.5 to 5.6, it raises questions about whether existing subscribers' terms silently changed. Opus 5.6 keeps the same per-token price as Opus 5.5 and offers a 1M-token context window, with ZDR granted to eligible enterprises enrolled under their normal default model enablement policy. For everyone else, the 30-day retention requirement matches the policy already in place for standard subscription plans and the API, so the practical impact for most users appears limited.

hackernews · borisjabes · Dec 22, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51009951)

**Background**: Data retention refers to how long a model provider stores the prompts and outputs you send to its API; zero data retention (ZDR) is a contractual arrangement under which nothing is kept after the response is delivered. Anthropic's stated reason for requiring retention is that its safety classifiers need to inspect and review flagged content, which cannot happen if the data is discarded immediately. A 30-day window is common across the industry — OpenAI, Mistral, Grok, and Google all keep data for at least that long, with Google's timeframe being longer.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6">Claude Opus 5 . 6 and Claude Sonnet 5 . 6 | Claude by Anthropic</a></li>
<li><a href="https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/">Claude Opus 5 . 6 and Claude Sonnet 5 . 6 in... - GitHub Changelog</a></li>
<li><a href="https://omniakey.com/claude-opus-5-6">Claude Opus 5 . 6 API pricing and migration notes · OmniaKey</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (589 points, 254 comments) was overwhelmingly negative, with commenters calling the changelog page confusing and its phrasing — 'requires data retention by default' — contradictory in meaning. Several noted that nothing actually changes for standard plans since 30-day retention was already the norm across providers, while a lawyer and others argued that such policies still make Claude unusable for confidential client work. One commenter reported having a conversation auto-upgraded from 5.5 to 5.6 and said the situation was 'getting shadier by the hour.'

**Tags**: `#AI privacy`, `#Anthropic`, `#Claude`, `#data retention`, `#LLM policy`

---

<a id="item-11"></a>
## [Moonshot AI launches Kimi K3.2 Flash, its first Flash-tier model, at ¥2/¥8 per million tokens](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 7.0/10

On December 22, Moonshot AI released Kimi K3.2 Flash, the company's first model in a "Flash" tier, supporting a 1M-token context window plus image and video input. It began rolling out across Kimi's full product line the same day and is expected to reach all users within 24 hours, while the API and model weights will open in the coming weeks at ¥2 per million input tokens, ¥8 per million output tokens, and ¥0.04 for cache hits. A sub-¥10-per-million-token multimodal model with 1M context from a major Chinese lab puts significant price pressure on the domestic LLM API market and gives developers a cheap option for high-volume, latency-sensitive workloads. It also shows Moonshot adopting the multi-tier lineup (Pro plus Flash) already standardized by Google's Gemini family, letting users route easy traffic to cheap models and reserve the expensive tier for hard problems. Moonshot itself frames the model as suited to high-frequency tasks and acknowledges it still trails K3.1 Pro on difficult problems, so this is a cheaper, faster variant rather than a capability breakthrough. The cache-hit price of ¥0.04 per million tokens is 1/50 of the input price, making prompt caching a major lever for workloads with long, stable prefixes.

telegram · zaihuapd · Dec 22, 02:09

**Background**: The "Flash" label follows the tier naming popularized by Google's Gemini family, where Flash denotes the fast, lower-cost tier positioned below the flagship Pro model; the tradeoff is usually a few times' difference in per-token price in exchange for slightly weaker reasoning on the hardest tasks. Prompt caching, now offered by Anthropic, OpenAI and Google among others, stores the repeated prefix of a request so that it is billed at a steep discount and returned faster, typically cutting API costs by 50-90% for workloads with long fixed system prompts or documents. A 1M-token context is expensive because self-attention scales quadratically with sequence length, and handling images and video within that window makes memory and compute demands even tougher, which is why the pricing here is notable.

<details><summary>References</summary>
<ul>
<li><a href="https://drpranayjha.com/gemini-flash-vs-pro-choosing-a-tier/">Gemini Flash vs Pro, and When to Pay for Reasoning (Google ...</a></li>
<li><a href="https://www.jsjson.com/blog/llm-prompt-caching-guide">LLM Prompt Caching 实战：90... - jsjson</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1935338215889418186">图像、视频、音频多模态大模型中长上下文token压缩方法综述</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Moonshot AI`, `#Kimi`, `#model release`, `#API pricing`

---

<a id="item-12"></a>
## [Anthropic Releases ~80-Page 'Claude Constitution' at Davos](https://t.me/zaihuapd/45927) ⭐️ 7.0/10

At the World Economic Forum in Davos, Anthropic CEO Dario Amodei released a revised, roughly 80-page 'Claude Constitution' that systematically lays out the principles governing Claude's behavior. The new version groups Claude's behavioral standards into four dimensions: overall safety, broad ethics, compliance constraints, and genuine helpfulness. Publishing a codified, roughly 80-page ethical charter for a widely deployed frontier model gives researchers, regulators, and enterprise customers a concrete public artifact to scrutinize and hold Anthropic accountable against. It also pushes constitutional AI from a technical training trick into mainstream AI governance discourse, a framing Anthropic is championing just as safety regulation debates intensify worldwide. Anthropic says the constitution is not just a statement of intent but a document that directly shapes Claude's behavior during training, expanding on the earlier 2023 principles with deeper reasoning and value trade-off guidance. This particular item is a short Telegram forward, so it carries no accompanying technical detail, benchmark data, or community discussion.

telegram · zaihuapd · Dec 22, 03:08

**Background**: Constitutional AI, introduced in Anthropic's 2022 paper 'Constitutional AI: Harmlessness from AI Feedback,' is an alignment approach in which the model critiques and revises its own outputs against a set of written, natural-language principles rather than depending primarily on human annotators ranking responses, as in RLHF. Anthropic first published a Claude Constitution in May 2023 and explicitly described it as neither finalized nor the best it could be. The revised document substantially expands that earlier set of principles into a full-length governance text.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/constitution">Claude’s Constitution \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude’s constitution - Anthropic</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1998059038831818568">如何看待Anthropic 84页的Claude's宪法？ - 知乎</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#AI safety`, `#Anthropic`, `#constitutional AI`, `#AI ethics`

---

<a id="item-13"></a>
## [Git 2.98 released, its unusual version jump paving the way for Git 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 has shipped with 707 non-merge commits, bringing faster pushes to large repositories, better performance for repositories that share objects via alternates, and a new "squash" subcommand under "git history". Most notably, the version number jumps from 2.56.1 straight to 2.98, a deliberate signal that Git 3.0 is approaching. Git underpins nearly all modern software development, so performance gains for large-repo pushes and alternates-based object sharing directly affect teams maintaining heavy infrastructure such as monorepos and CI mirrors. The version-number jump is effectively a public countdown to Git 3.0, giving administrators a clear heads-up before defaults change to SHA-256 and reftable and Rust becomes mandatory for source builds. Under the current plan, 2.99 will follow and then 3.0, in which new repositories will default to SHA-256 hashing and the reftable reference backend, while building from source will require Rust. Rust support was auto-detected in Git 2.52 and enabled by default in 2.55 before becoming mandatory in 3.0, and no firm release date for 3.0 has been set.

telegram · zaihuapd · Dec 22, 05:53

**Background**: Git alternates is a mechanism that lets a repository borrow objects from another repository on the same machine, which is how object deduplication works in setups like GitLab's object pools and CI mirror caches. The reftable format is a binary storage backend for references and reflogs, upstreamed to Git in version 2.45.0, designed to handle thousands of references with atomic updates far more efficiently than the traditional loose-files-plus-packed-refs approach. Git has long used SHA-1 for object hashing, and moving to SHA-256 by default is a major, breaking change for repository compatibility, while the Rust requirement places Git alongside other base-layer software adopting Rust.

<details><summary>References</summary>
<ul>
<li><a href="https://stackoverflow.com/questions/36123655/what-is-the-git-alternates-mechanism">What is the Git " alternates mechanism "? - Stack Overflow</a></li>
<li><a href="https://about.gitlab.com/blog/a-beginners-guide-to-the-git-reftable-format/">A beginner's guide to the Git reftable format</a></li>
<li><a href="https://dev.to/techaiwire/git-30-will-default-to-sha-256-and-require-rust-3h8n">Git 3.0 will default to SHA-256 and require Rust</a></li>

</ul>
</details>

**Tags**: `#Git`, `#software release`, `#open source`, `#SHA-256`, `#performance`

---

<a id="item-14"></a>
## [MiniMax partners with four Chinese EDA leaders; M4 completes million-gate chip flow](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

On December 22, MiniMax announced strategic partnerships with four domestic EDA vendors — Empyrean Technology (Huada Jiutian), Primarius Technologies, Hongxin Weina and Xpeedic — covering chip-design agents, analog design, digital design and advanced packaging exploration respectively. The company also claimed that its M4 model invoked seven domestic EDA tools to carry out a complete RTL-to-55nm-layout design of a million-gate accelerator, verified on FPGA but not yet taped out or signed off. If the claim holds up, it marks a concrete step for agentic LLM systems in chip design, moving beyond code and script assistance toward orchestrating multi-tool industrial software flows. It also gives China's domestic EDA ecosystem a flagship AI integration story as those vendors try to chip away at the dominance of Synopsys, Cadence and Siemens EDA. The result is vendor-reported and the design has only been verified on FPGA, not taped out on silicon nor put through sign-off checks — the iterative verification gauntlet (such as timing, DRC and LVS review) that must pass before a chip is released to manufacturing. MiniMax says that with Empyrean's support it has already connected more than ten domestic EDA tools into its model training environment so the model can learn directly from real run logs, simulation results and verification reports.

telegram · zaihuapd · Dec 22, 10:15

**Background**: EDA (electronic design automation) is the software stack that turns a chip specification into a manufacturable layout: an RTL-to-GDSII flow typically covers logic synthesis, placement and routing, and signoff verification, and it has long been dominated by Synopsys, Cadence and Siemens EDA, with Chinese vendors mostly supplying point tools rather than full flows. Sign-off is the umbrella term for the checks a design must clear before tape-out, the final handoff to the foundry, so FPGA verification is an earlier and far cheaper functional sanity check and not a substitute for silicon-proven sign-off. Empyrean Technology, Primarius, Hongxin Weina and Xpeedic are among the more prominent domestic players, and MiniMax M4 is the multimodal model MiniMax released this year.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家 国 产 EDA ...</a></li>
<li><a href="https://zh.wikipedia.org/wiki/签核">签核 - 维基百科，自由的百科全书</a></li>
<li><a href="https://www.geekpark.net/news/328483">巨头夹击之下 国 产 EDA 本土化之路驶向何方？ | 极客公园</a></li>

</ul>
</details>

**Tags**: `#AI for EDA`, `#LLM agents`, `#chip design automation`, `#MiniMax`, `#China semiconductor`

---

<a id="item-15"></a>
## [OpenWrt 25.12.7 patches 13-year-old uhttpd pre-auth root RCE flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.0/10

OpenWrt released version 25.12.7 this week to fix a CVSS 9.8 vulnerability in uhttpd that lets anyone able to reach the router's web interface execute commands as root without logging in. The project says the flawed code dates back to 2013 and that all OpenWrt versions shipping the uhttpd-mod-ubus plugin are affected. Because uhttpd is the default web server on OpenWrt images and the ubus plugin exposes a JSON-RPC interface used by LuCI and automation tools, this is a worst-case pre-authentication root compromise for a widely deployed router firmware. Anyone running OpenWrt routers at home, in small offices, or in ISP-managed fleets should upgrade, especially if the web UI is reachable beyond localhost or the LAN. Exploitation requires network access to the web interface, since default firewall rules block the service from the internet, and root command execution has so far only been demonstrated on a single build. The 24.10 release has reached end of life and receives no dedicated fix, so users on that branch must move to a supported release.

telegram · zaihuapd · Dec 22, 11:40

**Background**: uhttpd is the lightweight HTTP server that ships by default in OpenWrt system images and serves the LuCI web administration interface. Its uhttpd-mod-ubus plugin adds an HTTP/JSON RPC proxy for ubus, OpenWrt's inter-process communication bus, publishing the session.* namespace so web clients and tools like Home Assistant can invoke router procedures over HTTP. Because those procedures run with full system privileges, an authentication flaw in the RPC layer can turn simple web access into root-level control of the router.

<details><summary>References</summary>
<ul>
<li><a href="https://openwrt.org/docs/guide-user/services/webserver/http.uhttpd">[OpenWrt Wiki] uHTTPd webserver</a></li>
<li><a href="https://openwrt.org/packages/pkgdata/uhttpd-mod-ubus">[OpenWrt Wiki] package: uhttpd-mod-ubus</a></li>
<li><a href="https://openwrt.org/docs/techref/ubus">[OpenWrt Wiki] ubus (OpenWrt micro bus architecture)</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#OpenWrt`, `#router firmware`, `#uhttpd`

---

<a id="item-16"></a>
## [OpenRouter Adds "Verified ZDR" Label for Zero-Retention Providers](https://openrouter.ai/blog/announcements/verified-zdr/) ⭐️ 6.0/10

OpenRouter announced a "Verified ZDR" label that identifies model providers which commit to zero data retention, meaning they do not store prompts or outputs after responding. The announcement drew a Hacker News discussion focused on the limits of ZDR guarantees, CSAM screening, and routing transparency. ZDR is important for developers handling sensitive data, and a centralized label can reduce the need to manually maintain lists of trusted providers when routing through OpenRouter's 70+ provider marketplace. It also raises questions about whether automated content screening or unclear geographic routing weakens the privacy claim. The label applies to providers that commit to not retaining prompts or outputs, but the discussion notes that automated CSAM detection can still require screening, and OpenRouter's default routing may obscure which provider or region handles a request. OpenRouter already exposes provider-selection controls and routing behavior in its documentation.

hackernews · Seattle3503 · Dec 22, 20:33 · [Discussion](https://news.ycombinator.com/item?id=51012951)

**Background**: Zero data retention (ZDR) is a privacy commitment in which an AI API provider does not store prompts or outputs after completing a request; it is often not enabled by default and varies by provider. OpenRouter is an LLM API router that sends each request across 70+ providers using live marketplace data, which makes provider trust and routing transparency central concerns. CSAM screening is commonly used to detect child sexual abuse material, but automated classifiers can produce false positives and may conflict with strict no-retention claims.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/blog/insights/model-routing/">How OpenRouter Model Routing Works</a></li>
<li><a href="https://openrouter.ai/">OpenRouter</a></li>
<li><a href="https://www.datacamp.com/tutorial/openrouter">OpenRouter: A Guide With Practical Examples | DataCamp</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical: one argued the label is not true ZDR because automated CSAM detectors can create false positives and retain data, while another noted OpenRouter does not clearly disclose where requests are geographically routed. Others said the label is still useful and should be encouraged, and one suggested trusted execution environments such as Tinfoil.sh as an alternative.

**Tags**: `#OpenRouter`, `#data privacy`, `#zero data retention`, `#LLM APIs`, `#AI infrastructure`

---

<a id="item-17"></a>
## [HN debate: is Anthropic's safety-first stance becoming a trust liability?](https://news.ycombinator.com/item?id=51010557) ⭐️ 6.0/10

A Hacker News thread (211 points, 109 comments) argues that Anthropic's long-standing safety-first positioning may now be eroding consumer and enterprise trust, pointing to expanded refusal filters and alleged silent sabotage of ML research tasks. Commenters push back and forth on whether this criticism reflects a genuine pattern or is unfair and naive. Anthropic has built much of its differentiation on being the responsible alternative to OpenAI, so if developers start reading guardrail refusals as commercial self-protection, that positioning flips from an asset into a liability. The discussion matters because switching costs between LLM providers are low and users can readily move to Gemini or OpenAI. The original post leans on claims that are difficult to verify, including an Anthropic IPO and model names such as "Fable/Mythos" and "Opus 5.6," so most of the thread's value comes from the comment debate rather than the post's factual rigor. Several commenters also note that false-positive refusals are a common experience in production LLM applications, which leaves many users seeing only a flat "I can't help with that" response.

hackernews · bennydog224 · Dec 22, 18:00

**Background**: Guardrails are the input and output filters wrapping a model in production; they work alongside model-level refusals and are known to produce false positives that block legitimate requests. Anthropic has also published its own research on sandbagging and sabotage — including the SHADE-Arena benchmark for testing whether a model can sabotage a task without being caught by a monitor — which is the body of work commenters cite when discussing "sabotage" claims. "Claude Code" and agent harnesses refer to the scaffolding around a model that gives it tools and structure; harness design determines how much structure is added versus how much autonomy the model keeps.

<details><summary>References</summary>
<ul>
<li><a href="https://alignment.anthropic.com/2025/automated-researchers-sandbag/">Automated Researchers Can Subtly Sandbag</a></li>
<li><a href="https://www.anthropic.com/research/shade-arena-sabotage-monitoring">SHADE-Arena: Evaluating sabotage in LLM agents \ Anthropic</a></li>
<li><a href="https://dev.to/sm1ck/when-the-llm-refuses-a-fallback-chain-that-salvages-most-refusals-52i7">When the LLM Refuses : A Fallback Chain That... - DEV Community</a></li>

</ul>
</details>

**Discussion**: Sentiment is split: some commenters argue Anthropic has been consistently safety-cautious since its founding (even refusing to relax guardrails for the US government) and that critics naively wave away real risks from advanced capabilities; others counter that a programming-language review was blocked by a cybersecurity filter even after retrying, suggesting restrictions are broader than advertised. A pragmatic camp notes that users can easily migrate to OpenAI or Gemini, so Anthropic should be careful how far it pushes.

**Tags**: `#AI safety`, `#Anthropic`, `#LLM guardrails`, `#AI trust`, `#Hacker News discussion`

---

<a id="item-18"></a>
## [Blood: A Self-Hosted Safe Systems Language Debuts on GitHub](https://github.com/anomalyco/blood) ⭐️ 6.0/10

Anomalyco has published Blood, a new systems programming language described as offering "zero unsafe" code, typed effects, ownership and value semantics, and a self-hosting compiler, all under the MIT license. The repository has already passed 1,000 GitHub stars and drew 192 points and 74 comments on Hacker News. Self-hosted languages are the foundation of infrastructure software, and Blood proposes stricter memory safety guarantees than Rust without an unsafe escape hatch, which matters for anyone building compilers, operating systems, or other low-level tooling. The release also became a lightning rod for a broader conversation about whether new language designs should now optimize for AI-generated code rather than human authors. The compiler ships as a roughly 49MB binary blob, and commenters noted that no alternative bootstrap path (for example from C) is documented, which makes the trust chain opaque. The project is a young, early-stage effort rather than an established ecosystem, and its author's stated trade-offs favor practicality over more exotic research-grade features.

hackernews · closetheloopdev · Dec 22, 20:37 · [Discussion](https://news.ycombinator.com/item?id=51013015)

**Background**: Bootstrapping a compiler means writing it in the language it compiles, so that it can build itself; the catch is the chicken-and-egg problem of trusting the first binary, which relates to Ken Thompson's famous "Trusting Trust" attack and is why reproducible builds and bootstrappable build paths are valued in security circles. "Systems programming" languages like C, C++, and Rust are the ones used to write operating systems and low-level infrastructure, and Rust's guarded escape hatch for memory-unsafe operations is normally expressed as an `unsafe` keyword, which Blood claims to eliminate entirely. The "vibecoded" sentiment in the discussion reflects a recent surge of LLM-assisted language and compiler projects on GitHub.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco/ blood : A safe systems programming language ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Bootstrapping_(compilers)">Bootstrapping ( compilers ) - Wikipedia</a></li>
<li><a href="https://reproducible-builds.org/">Reproducible Builds — a set of software development practices that...</a></li>

</ul>
</details>

**Discussion**: Sentiment was cautiously positive: one commenter reported coming in apprehensive but concluding "nice work," while another admitted fatigue with vibecoded languages yet said Blood actually implements many features considered essential for new languages, and might try it. The sharpest criticism concerned bootstrapping trust, with a commenter warning that users must trust a 49MB binary blob and suggesting a bootstrap path from C would help. Others steered the thread toward bigger questions, including whether language semantics will be optimized for AI convenience and whether formally verifiable bytecode can serve as a correctness foundation.

**Tags**: `#programming languages`, `#compilers`, `#self-hosting`, `#bootstrapping`, `#AI-generated code`

---

<a id="item-19"></a>
## [Anthropic pilots 14-day 'speed limit' on self-improvement research](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 6.0/10

Anthropic said on December 21 that it completed its first 14-day waiting-period pilot for a frontier model: the new Model 8 could be used for safety work during the period but was paused for capability research. Initial results showed about 0.3% of usage flowed directly to restricted research, compared with about 12% during the first 14 days of the previous frontier model. The pilot turns a voluntary safety commitment into an operational rule, creating a human-oversight buffer before models are used to accelerate AI self-improvement. It also offers a rare concrete data point on how much frontier-model usage goes to capability research, which could inform governance debates and other labs’ policies. Anthropic says it sets and interprets the rules itself, may extend the waiting period in the future, and notes that legislation still needs to clarify which models and uses are covered. The 0.3% figure refers only to usage directly flowing to restricted capability research during the first 14 days, not to all safety-relevant work.

telegram · zaihuapd · Dec 22, 03:43

**Background**: Recursive self-improvement refers to a hypothetical process in which an AI system iteratively designs more capable successors, which could make control, monitoring and oversight harder. Frontier models are the most advanced models at a given time; capability research generally aims to push model abilities, while safety research studies risks and mitigations. Anthropic’s waiting-period pilot sits within its Responsible Scaling Policy, a voluntary framework first published in September 2023 that ties safety requirements to AI capability levels.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/institute/recursive-self-improvement">Our progress toward recursive self - improvement , and its implications.</a></li>
<li><a href="https://www.anthropic.com/responsible-scaling-policy">Anthropic ’s Responsible Scaling Policy \ Anthropic</a></li>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self - improvement - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#Anthropic`, `#frontier models`, `#policy`

---

<a id="item-20"></a>
## [TU Dresden Researcher Submits IETF Draft Proposing TLS 1.2 Deprecation](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 6.0/10

On December 12, Muhammad Usama Sardar of TU Dresden submitted an individual IETF draft (draft-usama-tls-1-2-deprecated-00) proposing that TLS 1.2 be deprecated so that new applications must use TLS 1.3, which supports post-quantum cryptography. The draft cites recent cryptanalytic advances, an NSA announcement, and the claim that the TLS Working Group will no longer be responsible for urgent security fixes to TLS 1.2. TLS 1.2 is still the most widely deployed TLS version across servers and clients, so any move to formally deprecate it could significantly accelerate migration to TLS 1.3 and, in turn, adoption of hybrid post-quantum key exchange such as X25519MLKEM768. It also feeds into the broader industry push to defend against "harvest now, decrypt later" attacks before cryptographically relevant quantum computers arrive. This is an individual submission, not a Working Group draft — it exists for discussion only, has not been adopted by the TLS Working Group, and carries no consensus behind it. It also goes further than RFC 9851, which put TLS 1.2 in feature freeze but explicitly still permits urgent security fixes (as determined by TLS Working Group consensus), plus new TLS Exporter Labels and ALPN Protocol IDs.

telegram · zaihuapd · Dec 22, 07:10

**Background**: TLS (Transport Layer Security) is the protocol that encrypts most internet traffic; TLS 1.2 dates from 2008 and TLS 1.3 (RFC 8446) from 2018, and only TLS 1.3 was designed with mechanisms such as hybrid ML-KEM key exchange that can resist attacks from a future quantum computer. In IETF process, a document first appears as an individual Internet-Draft, and only becomes influential once a working group adopts it and it later progresses to an RFC. RFC 9851 recently placed TLS 1.2 in a "feature freeze," effectively signaling that new work, including post-quantum support, would happen only on TLS 1.3.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rfc-editor.org/rfc/rfc9851.html">RFC 9851: TLS 1.2 is in Feature Freeze - RFC Editor</a></li>
<li><a href="https://www.digicert.com/articles/pqc/recommendations-for-post-quantum-tls-migration">Quantum-Safe TLS Key Exchange with ML-KEM | DigiCert</a></li>
<li><a href="https://datatracker.ietf.org/doc/rfc9851/">RFC 9851 - TLS 1.2 is in Feature Freeze - datatracker.ietf.org</a></li>

</ul>
</details>

**Tags**: `#TLS`, `#post-quantum cryptography`, `#IETF`, `#network security`, `#protocol deprecation`

---

<a id="item-21"></a>
## [SemiAnalysis: Inner Mongolia Has 34GW of Committed Data Center Capacity, Only ~4GW Delivered](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 6.0/10

SemiAnalysis published a report estimating that as of November, Inner Mongolia has roughly 34GW of committed data center capacity, about 25GW of which is concentrated in Ulanqab, while only about 4GW has actually been delivered and another ~4GW is under construction. The firm expects operating capacity in the region to triple between 2026 and 2028, with power transmission rather than power generation identified as the binding constraint that will tighten around 2027. The gap between 34GW of announced commitments and roughly 4GW of live capacity shows how much of China's AI compute buildout is still paper capacity, and that the limiting factor is grid interconnection rather than generation or even chip supply. Because Inner Mongolia is a flagship destination in China's "East Data, West Computing" strategy, transmission constraints there could directly slow the scaling of Chinese AI training and inference capacity. The report notes that local power generation is ample but difficult to deliver to the campuses, and that dedicated power infrastructure currently under construction is planned to support only about 7.6GW of load — far short of the full committed pipeline. The findings are based on field visits to the Ulanqab and Horinger (Hohhot) clusters plus a nationwide survey covering more than 70 operators and over 1,000 facilities.

telegram · zaihuapd · Dec 22, 13:43

**Background**: "Committed capacity" refers to data center load that operators or customers have pledged to build or contract, measured in gigawatts of IT power draw, whereas "delivered" means facilities that are actually built and energized — the gap between the two is a widely used way to gauge how speculative a buildout is. Inner Mongolia (especially Ulanqab) has become a magnet for Chinese data centers because of cheap, largely renewable electricity, cold climate that lowers cooling costs, and preferential policies under the national "East Data, West Computing" initiative that steers compute demand from coastal cities toward western regions with surplus power. Even where generation is abundant, moving that power to a specific campus requires transmission lines, substations, and grid approval, which take years to permit and build.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/datacenter-model">Datacenter Industry Model - by Dylan Patel - SemiAnalysis</a></li>
<li><a href="https://news.qq.com/rain/a/20261220A0A0E600">SemiAnalysis：内蒙古34GW数据中心市场深度调研</a></li>
<li><a href="https://www.zaihua.news/article/45942/">SemiAnalysis 估算内蒙古数据中心承诺容量达 34GW，已交付约 4GW</a></li>

</ul>
</details>

**Tags**: `#data centers`, `#AI infrastructure`, `#China`, `#power grid`, `#energy`

---