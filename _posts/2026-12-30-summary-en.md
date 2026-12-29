---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 26 items, 13 important content pieces were selected

---

1. [26-Year-Old glibc Flaw Gives Local Root Without a Password](#item-1) ⭐️ 9.0/10
2. [Google: attacker used employee credential to steal Gemini model code](#item-2) ⭐️ 9.0/10
3. [GitHub Repo Claims Langlands Reciprocity for GL_n and Grand Riemann Hypothesis](#item-3) ⭐️ 9.0/10
4. [380kv.eu: Live Dashboard Maps Europe's Electricity Generation, Flows and Prices](#item-4) ⭐️ 7.0/10
5. [Moore Threads Unveils KUAE 3.0: 100,000-Card Cluster for 10T+ Parameter AI Training](#item-5) ⭐️ 7.0/10
6. [Claude Desktop Found to Contain Hidden 'Umber Finch' Device-Scanning Module](#item-6) ⭐️ 7.0/10
7. [Telegram Open-Sources TinyASR Speech Recognition Model Supporting 75 Languages](#item-7) ⭐️ 7.0/10
8. [SpaceX Files with FCC for 605-Satellite Lunarlink Constellation](#item-8) ⭐️ 7.0/10
9. [Marlin-4B: a 2.6GB model at 115 tokens/s claiming to beat bigger models](#item-9) ⭐️ 6.0/10
10. [CCC talk shows training a 10M-parameter LLM from scratch via chat](#item-10) ⭐️ 6.0/10
11. [WeChat Windows wcprobe.dll alleged to run 113 device checks](#item-11) ⭐️ 6.0/10
12. [Nadella says AI hasn't yet delivered real economic value](#item-12) ⭐️ 6.0/10
13. [Google Gemini Tests Offline On-Device Chat with Downloadable Gemma 4 Model](#item-13) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [26-Year-Old glibc Flaw Gives Local Root Without a Password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

Researchers at Wakefield disclosed CVE-2026-136270, a 26-year-old local privilege-escalation vulnerability in glibc that lets any local user obtain root on most Linux distributions through setuid programs such as su. The flaw stems from glibc's privileged environment-variable blacklist missing OUTPUT_CHARSET, which controls the character set used for error messages, and fixes are now available for Ubuntu and Debian. Because glibc underpins virtually every Linux system and the bug has existed for 26 years, the pool of affected, long-lived installations is enormous, and the CVSS 7.8 rating reflects that exploitation needs only local access — no password required. It also renews scrutiny of the legacy C string-handling patterns that continue to produce high-impact flaws in the core of the Linux desktop and server stack. The exploit chain abuses several layers of string handling: the charset "name" itself accepts programmable substitution rules, unknown options are silently ignored by the charset parser (where the attacker smuggled bytes), glibc packs lists into strings with NUL separators, and a NUL becomes "+AA" under UTF-7 encoding, altering the length computed by strlen. The oversized translated message then flows into getopt, which passes it as the format-string argument to fprintf, letting attacker-controlled bytes escape the translation.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**Background**: glibc (the GNU C Library) supplies core routines for essentially every Linux distribution — including getopt for command-line parsing, gconv/iconv for character-set conversion, and the gettext machinery that translates error messages. Programs such as su run with elevated privileges via the setuid bit and are supposed to run in "secure" (AT_SECURE) mode, where dangerous environment variables like those controlling charsets are stripped or ignored. In C, strings are plain NUL-terminated byte arrays, so length calculations, truncation and encoding transforms can be manipulated in ways that higher-level languages avoid — which is exactly the avenue here: corrupting a translated message so that it is reused as a format string.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26 - Year - Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**Discussion**: Commenters broadly shared a "strings are evil" sentiment: BoppreH enumerated the unnecessary string operations behind the bug, from blacklists of environment-variable names to NUL-packed lists and UTF-7 length confusion, while k0dyn mused that C arrays with out-of-band lengths might have produced a very different technological landscape. Others took a forward-looking view, with jacobgold predicting that AI-assisted analysis will have glibc, GCC, LLVM, the Linux kernel and browsers replaced by more secure rewrites within a couple of years, and privacyishuman arguing the discovery validates GrapheneOS's long-standing criticism of the desktop Linux stack. One reader noted the article omits exploit.py, making independent verification hard.

**Tags**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#vulnerability-research`

---

<a id="item-2"></a>
## [Google: attacker used employee credential to steal Gemini model code](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

Google disclosed in a blog post, reported by The Guardian and The New York Times on December 29, 2026, that an attacker used a compromised employee credential to obtain copies of code associated with two widely available Gemini AI models from a testing environment. The company said it has seen no indication that user data was exfiltrated or that the perpetrator accessed its other models. Model code and training pipelines are among the most valuable intellectual property a frontier AI lab holds, so a credential-based exfiltration at Google raises questions about whether access controls at the industry's largest AI labs can withstand targeted social or credential attacks. Because the models involved are already publicly available, the immediate competitive damage appears limited, but the incident feeds a broader industry debate over how frontier labs gate access to capabilities. The exfiltration came from a testing environment rather than a production system, and Google's language leaves unclear whether model weights, training code, or an inference engine were actually taken — the post refers to "code" from "versions of two widely available AI models" but then says no other "models" were accessed. Google has not published the number of affected employees, the duration of access, or details on how the credential was compromised.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**Background**: AI development typically runs across separate environments: developers work in sandboxed development and testing environments before code is promoted to a production environment that serves real users, which is why Google stresses that the testing environment was involved. "Model code" is distinct from model weights — the trained numerical parameters that effectively constitute the model — and from the inference engine that serves it, a distinction that matters both legally and competitively. Exfiltration of this kind usually traces back to credential compromise, where an attacker obtains an employee's login (often through password reuse or phishing) and uses legitimate access rather than exploiting a software flaw, which is why incident response teams focus on access logs, containment, and validating whether access actually became data theft.

<details><summary>References</summary>
<ul>
<li><a href="https://launchdarkly.com/blog/what-is-a-production-environment/">What is a production environment ? | LaunchDarkly</a></li>
<li><a href="https://secbriefs.com/briefs/asos-reports-employee-credential-theft-used-to-reach-customer-communicat">ASOS reports employee credential theft used to reach</a></li>
<li><a href="https://rmail.com/glossary/data-exfiltration">Data Exfiltration : Detection, Prevention & Protection Guide | RMail</a></li>

</ul>
</details>

**Discussion**: Commenters were split: several praised Google's security track record and took relief that no user data leaked, while others faulted the blog post as hard to parse and speculated that what was actually taken was the inference engine rather than weights. The thread widened into a debate over frontier labs restricting access while open-weight labs are suspected of extracting frontier capabilities, and some commenters were surprised Google publicized an incident with no user impact at all.

**Tags**: `#ai-security`, `#google-gemini`, `#data-exfiltration`, `#model-ip`, `#incident-response`

---

<a id="item-3"></a>
## [GitHub Repo Claims Langlands Reciprocity for GL_n and Grand Riemann Hypothesis](https://github.com/constantterm/gln) ⭐️ 9.0/10

A GitHub repository (constantterm/gln) surfaced on Hacker News claiming a proof of Langlands reciprocity for GL_n over number fields together with the Grand Riemann Hypothesis, submitted alongside a Scientific American article asking whether mathematics' "grand unified theory" has just been solved by AI. The item drew a large, intense thread (273 points, 189 comments) of mostly forensic discussion rather than direct verification. If the claimed proof holds up, it would be a landmark mathematical achievement that settles a whole batch of famous open problems at once, including modularity of elliptic curves over number fields, the Fontaine-Mazur conjecture, the generalized Ramanujan conjecture, and the weight-monodromy conjecture. Because the work appears to be AI-assisted, it would also be a major test case for the claim that AI is beginning to solve research-level mathematics. The result is unverified and unrefereed, which is exactly why the item was scored 9 rather than 10. Commenters trace the repository to an unredacted version of an earlier redacted release and claim to identify the author through stylistic fingerprints, notably an exact 100-column line break.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**Background**: The Langlands program is a web of conjectures proposed by Robert Langlands linking number theory, the theory of automorphic forms, and geometry; its central theme is reciprocity, which generalizes class field theory, the fully proved GL_1 abelian case. The Grand Riemann Hypothesis is the natural generalization of both the classical Riemann Hypothesis (posed by Bernhard Riemann in 1859) and the generalized Riemann Hypothesis, asserting that all non-trivial zeros of automorphic L-functions lie on the critical line Re(s) = 1/2. The classical Riemann Hypothesis matters in number theory largely because it implies sharp bounds on the distribution of primes.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields ... | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters cross-referenced a prior redacted release attributed to Alpoge and pointed to a 100-column line break as the give-away clue about the author. One participant enumerated roughly half a dozen entries from a "ProofAtlas top 100" list of open problems—beginning with Langlands reciprocity itself—that would fall if the proof verifies, while another argued the bigger implication is structural: once a problem is formalized, a solution now seems to arrive within about a week, upending the usual asymmetry between finding and solving problems.

**Tags**: `#mathematics`, `#Langlands program`, `#Riemann Hypothesis`, `#AI for math`, `#research breakthrough`

---

<a id="item-4"></a>
## [380kv.eu: Live Dashboard Maps Europe's Electricity Generation, Flows and Prices](https://380kv.eu/) ⭐️ 7.0/10

A new site, 380kv.eu, presents a live dashboard of Europe's electricity grid, showing each country's generation mix alongside cross-border import/export flows and wholesale prices. The launch was shared on Hacker News, where it gathered 494 points and 207 comments. It turns opaque, market-coupled cross-border power trading into something the public can inspect in real time, making phenomena like France's nuclear exports and price arbitrage between neighbouring countries immediately visible. Energy analysts, journalists, traders and informed citizens get a free, single-glance view of how starkly national generation mixes differ. Commenters pointed out that the panel does not break down what the imported electricity was actually generated from in the exporting country, and one reader traced the project's lineage through the creator's LinkedIn post: a UK version came first, the Netherlands version was cloned from it, and the remaining countries extend the NL version. Readers also asked whether 380kv.eu is related to 50hertz, another grid-data site that several countries link to.

hackernews · plurby · Dec 29, 16:56 · [Discussion](https://news.ycombinator.com/item?id=51106419)

**Background**: Europe's power system is one of the most interconnected in the world, with the first cross-border line — transmitting electricity from France via Switzerland to Italy over roughly 700 km — entering service back in 1921. Cross-border networks are operated under EU network codes and guidelines that govern operators and how access is granted across borders, which is why power can be traded and arbitraged between countries with very different price levels. Because national generation mixes differ dramatically — France is nuclear-heavy, Norway is hydro-dominated, Italy burns gas and Germany is led by wind — those differences show up directly in flows and prices.

<details><summary>References</summary>
<ul>
<li><a href="https://energy.ec.europa.eu/topics/markets-and-consumers/wholesale-energy-market/electricity-network-codes-and-guidelines_en">Electricity network codes and guidelines</a></li>
<li><a href="https://meta.eeb.org/2023/06/26/breaking-borders-europes-energy-future-lies-in-interconnection/">Breaking Borders : Europe 's Energy Future Lies In Interconnection</a></li>
<li><a href="https://energyboard.eu/en/electricity-mix/">Electricity mix in Europe by country — EnergyBoard</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was enthusiastic but analytical: one commenter calculated that France was sending 2.25 GW to Switzerland at €30.53/MWh while Switzerland sent 2.51 GW to Italy at €65.73/MWh, calling it "a good gig" for the Swiss, and another highlighted the sharply contrasting mixes (France ~65% nuclear, Germany ~65% wind, Italy ~70% gas, Norway ~68% hydro). A pro-nuclear commenter credited French nuclear exports for helping neighbours, while the top-voted complaint was a stylistic gripe about the "X, Y" headline phrasing rather than the data itself.

**Tags**: `#energy`, `#data-visualization`, `#electricity-grid`, `#europe`, `#nuclear-power`

---

<a id="item-5"></a>
## [Moore Threads Unveils KUAE 3.0: 100,000-Card Cluster for 10T+ Parameter AI Training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

At its MUSA Developer Conference 2026 on December 29, Moore Threads announced the KUAE 3.0 100,000-card supercomputing cluster, which it claims delivers 240 EFLOPS of AI compute, 25PB of system memory, and 350PB of storage while supporting training of models with more than 10 trillion parameters. The company also launched an accompanying AI training suite that includes the KUAE Insight training diagnostics tool and the SimuMax performance simulation tool, with support for common reinforcement learning frameworks. If the figures hold up, a 100,000-card domestic cluster with 240 EFLOPS and 350PB of storage would put Moore Threads in the same infrastructure class as Meta's 100,000-H100 clusters, a significant step for China's self-sufficient AI compute buildout under ongoing export controls. The bundled KUAE Insight and SimuMax tooling also signals a shift from selling chips alone toward offering a complete, CUDA-aligned training stack. The system is built as a single 100,000-card liquid-cooled supernode, with vendor-claimed operating stability above 95% and a total system power draw of 185MW. All performance numbers are unverified vendor claims, and the announcement provided no benchmark results, workload descriptions, or hardware specifics to substantiate them.

telegram · zaihuapd · Dec 29, 04:22

**Background**: Moore Threads is a Chinese GPU design company whose MUSA architecture is a unified system architecture and software stack positioned as a domestic alternative to NVIDIA's CUDA; the term MUSA now also names its annual developer conference. KUAE (夸娥) is the company's intelligent computing cluster brand, and previous KUAE generations focused on features such as GPU virtualization and cloud-native cluster management. SimuMax, published as an open-source project on GitHub, is a static analytical simulator that models compute, communication, and memory to estimate throughput, peak memory, and pipeline behavior for large-scale LLM training without actually running a full training job.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MooreThreads/SimuMax">GitHub - MooreThreads/SimuMax: a static analytical model for ...</a></li>
<li><a href="https://www.icviews.cn/news/38105/7">摩尔线程发布 KUAE Training Suite... | 半导纵横</a></li>
<li><a href="https://post.smzdm.com/p/an56nl80/">摩 尔 线 程 发布新一代GPU 架 构 ，打造 MUSA 生态对标英伟达CUDA_CPU...</a></li>

</ul>
</details>

**Tags**: `#AI-Infrastructure`, `#GPU-Computing`, `#Moore-Threads`, `#LLM-Training`, `#China-AI`

---

<a id="item-6"></a>
## [Claude Desktop Found to Contain Hidden 'Umber Finch' Device-Scanning Module](https://t.me/zaihuapd/46070) ⭐️ 7.0/10

An offline test of Anthropic's Claude Desktop on Windows reportedly showed a built-in module called 'Umber Finch' executing 153 system queries and assembling a 136-field report, covering system language and timezone, unique device identifiers, hardware details, proxy and listening ports, keyboard and mouse activity, Secure Boot and TPM status, and virtual machine detection. The module also probed port 7890, the default mixed-port used by Clash-family proxy kernels. Claude Desktop is a widely installed AI client, so a hidden module that fingerprints hardware and network configuration raises significant privacy and surveillance concerns, especially given that port 7890 probing could fingerprint users who rely on proxy tools for censorship circumvention. The case also highlights the broader tension between AI providers' anti-abuse and geolocation controls and user privacy expectations for desktop software. The finding comes from a single Telegram-sourced report without the underlying methodology or an official Anthropic response, though third-party coverage describes the module as remotely triggerable and says Anthropic later shipped Claude Desktop 20.3155.2 with 'umber-finch' removed from the app. A community-made audit script, Umber-Finch-check, was published on GitHub so users could test whether the module ran on their own machines.

telegram · zaihuapd · Dec 29, 05:30

**Background**: Device fingerprinting collects relatively stable attributes of a machine — such as hardware IDs, installed language, timezone, and network settings — to distinguish one device from another; it is commonly used for licensing, fraud prevention, and abuse detection, but also carries privacy risks when it is hidden and extensive. TPM (Trusted Platform Module) is a dedicated secure cryptoprocessor on the motherboard that stores keys and measures boot integrity for features like BitLocker and Windows Hello, and Secure Boot verifies that the boot chain starts from trusted software. Clash is a popular proxy client family in China, and its default mixed-port is 7890, so checking that port is a strong signal that a user is running a proxy kernel. Virtual machine detection is typically used by software to block emulated, sandboxed, or multi-account/unusual environments.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device -scanning test... | Cybernews</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/ Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/tpm-fundamentals">Trusted Platform Module (TPM) fundamentals | Microsoft Learn</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#Anthropic`, `#Claude Desktop`, `#telemetry`

---

<a id="item-7"></a>
## [Telegram Open-Sources TinyASR Speech Recognition Model Supporting 75 Languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has released tinyasr on GitHub and Hugging Face, an open-source speech recognition library built around an INT4-quantized Zipformer model covering 75 languages, with each single model weighing roughly 30–38 MiB. Founder Pavel Durov stated that TinyASR ranks first across all categories on Hugging Face and is the best on-device speech-to-text model across those 75 languages, and the project can be used free of charge in anyone's own projects. A multilingual ASR model that fits in tens of megabytes and runs on phones, PCs and browsers lowers the barrier to adding voice input and transcription to apps that cannot depend on cloud APIs, which matters for privacy-sensitive, offline or low-bandwidth use cases. Backing from a large messaging platform like Telegram may also accelerate open-source on-device speech tooling for developers who want to avoid per-request API costs. The library ships an INT4-quantized Zipformer model and reportedly runs on mobile, desktop and in the browser via WebAssembly, but the announcement provides no benchmark numbers, word error rates or latency figures to substantiate the claims. Durov's assertion that the model is the top-ranked across all Hugging Face categories has not been independently verified and carries a promotional tone.

telegram · zaihuapd · Dec 29, 16:11

**Background**: Zipformer is an ASR encoder architecture published by the Next-Gen Kaldi (k2/icefall) group in 2023 as a faster, more memory-efficient alternative to the widely used Conformer encoder; it uses a U-Net-like multi-stage downsampling structure and reports state-of-the-art recognition results with roughly 50% fewer FLOPs than Conformer. INT4 quantization compresses model weights to 4 bits each, cutting memory footprint by roughly four times versus 16-bit weights at some cost in accuracy, which is what makes a 30–38 MiB model feasible. WebAssembly lets code compiled from C/C++ run inside the browser sandbox at near-native speed, and paired with Web ML runtimes it allows speech models to execute locally without uploading audio to a server.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2310.11230">[2310.11230] Zipformer: A faster and better encoder for ... 语音识别模型进化史：从Conformer到Zipformer，这些改进到底解决了什... TinyASR双架构深度解析：Zipformer+TDT与Zapformer v10模型架构原理-C... Zipformer: A faster and better encoder for automatic speech ... Zipformer 模型解析 - 知乎 zipformer/README-zh.md at master · pkufool/zipformer · GitHub Zipformer 模型详解 - 新一代 Kaldi</a></li>
<li><a href="https://blog.csdn.net/gitblog_01060/article/details/173106809">TinyASR双架构深度解析：Zipformer+TDT与Zapformer v10模型架构原理-C...</a></li>
<li><a href="https://juejin.cn/post/7449635547687632947">WebAssembly ：将 浏 览 器 带入高性能时代 WebAssembly ...</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source`, `#on-device-ml`, `#quantization`, `#multilingual`

---

<a id="item-8"></a>
## [SpaceX Files with FCC for 605-Satellite Lunarlink Constellation](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has filed an application with the US Federal Communications Commission to deploy a 605-satellite lunar communications system called Lunarlink, comprising 288 satellites in lunar orbit and 317 in cislunar space. The network is intended to serve lunar surface operations and spacecraft travelling between Earth and the Moon, including Starship, by relaying traffic via optical inter-satellite links back into the Starlink network. If approved and built, this would be the first large-scale commercial communications, navigation and imaging infrastructure spanning lunar orbit and cislunar space, positioning SpaceX as the de facto connectivity provider for the emerging lunar economy. It also gives Starship a dedicated relay backbone, which matters as NASA and international partners plan sustained crewed lunar activity. The lunar-orbit segment foresees up to 10 orbital shells between 300 and 1,800 km altitude, plus a dedicated sub-300 km layer for high-resolution lunar surface imaging; individual satellites weigh roughly 2,500 kg with a 5-year design life and would be deployed by Starship. Phased-array antennas are intended to support rover teleoperation, lunar surface navigation and crewed spacecraft data transmission, and this remains a regulatory proposal rather than an operational milestone.

telegram · zaihuapd · Dec 29, 16:39

**Background**: Laser inter-satellite links are already deployed at scale in SpaceX's Starlink constellation, where they let satellites in the same or different orbital planes pass traffic directly to one another without ground stations — the same mechanism Lunarlink would use to tie lunar satellites back to the terrestrial Starlink network. Meanwhile, NASA has been developing its own lunar communications and navigation architecture to support the sharp rise in planned lunar missions, and researchers have proposed distributed cislunar constellation designs to meet those communication and navigation needs. SpaceX's filing effectively proposes a commercial alternative to that government-led infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk's Next Frontier: SpaceX Files Plans For 605 Satellites Orbiting...</a></li>
<li><a href="https://charter97.org/en/news/2026/12/29/710496/">SpaceX Announced The Development Of The Lunarlink ... - Charter'97</a></li>
<li><a href="https://hackaday.com/2024/02/05/starlinks-inter-satellite-laser-links-are-setting-new-record-with-42-million-gb-per-day/">Starlink’s Inter-Satellite Laser Links Are Setting New Record ...</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#satellite communications`, `#lunar infrastructure`, `#FCC regulation`, `#Starlink`

---

<a id="item-9"></a>
## [Marlin-4B: a 2.6GB model at 115 tokens/s claiming to beat bigger models](https://github.com/simeronAI/marlin) ⭐️ 6.0/10

A GitHub project (simeronAI/marlin) released Marlin-4B, a 4B-parameter, 2.6GB model that runs at roughly 115 tokens per second on an Apple M4 Max and is claimed to beat 11 open models of up to 24B parameters across six benchmarks, including Mistral Small 24B, Phi-4 14B, Gemma 3 12B, Qwen3 8B and Llama 3.1 8B, while running about 3.6x faster than Qwen3.5 9B. It illustrates how quantized, fine-tuned small models can now reach acceptable quality while running comfortably on consumer hardware, which matters for anyone who wants local inference without cloud dependency or GPU clusters. At the same time, the discussion shows that raw benchmark leadership in this crowded space is fleeting, so the real value is task-specific local specialization rather than headline comparisons against older models. Commenters note the headline baselines are stale: Mistral Small 24B is roughly a year and a half old and was officially deprecated by Mistral about nine months ago, and Gemma 4 E4B reportedly scores higher on the shared benchmarks (58.6% vs 54.0% GPQA Diamond, 69.4% vs 65.7% MMLU-Pro, 52.0% vs 27.4% LiveCodeBench v6, 96.7% vs 78.4% IFEval). The 115 tokens/s figure is measured on an Apple M4 Max, and the weaker "Marlin-Dory" variant trails Marlin-4B on every listed benchmark.

hackernews · CostasSarantino · Dec 29, 15:45 · [Discussion](https://news.ycombinator.com/item?id=51105330)

**Background**: Small language models with 4B or fewer parameters are increasingly used for local inference: quantization shrinks them to a few gigabytes so they fit in laptop memory, and tokens per second measures the generation throughput after the first token arrives. Fine-tuning with LoRA or QLoRA keeps the base model frozen and trains small adapter weights, letting practitioners specialize a modest model for a single framework, SDK or recurring task at a fraction of the cost of a frontier model. Tooling such as llama.cpp and its llama-server make these models easy to try locally, which is why releases like this one attract hands-on evaluation.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51105330">Marlin - 4 B , 2.6 GB model beating Mistral 24B and... | Hacker News</a></li>
<li><a href="https://amanxai.com/2026/06/03/fine-tuning-a-small-language-model-locally/">Fine - Tuning a Small Language Model Locally | Aman Kharwal</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion is skeptical of the marketing framing but broadly positive about the underlying idea: commenters dismiss the Mistral 24B comparison as unimpressive and surface newer, stronger small-model baselines, while one argues that fine-tuned narrow-task local models are genuinely under-used and could make sense for pinning a single framework or SDK with LoRA SFT on 8-16B models. Others share hands-on enthusiasm, with one user running a quantized Marlin-9B variant via llama-server and praising its concise, to-the-point answers.

**Tags**: `#llm`, `#small-language-models`, `#local-inference`, `#fine-tuning`, `#benchmarks`

---

<a id="item-10"></a>
## [CCC talk shows training a 10M-parameter LLM from scratch via chat](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 6.0/10

At the 40th Chaos Communication Congress (40C3), Aurelie Herbelot presented a 38-minute talk on a Flask app that trains a 10-million-parameter LLM simply by holding a conversation with it. The team used it to train Botchen, a chatbot built on roughly 300,000 words and steered toward interests in small animals and environmentalism. The project is framed as an art project aimed at democratizing and demystifying LLM training, making the pipeline accessible to people without large compute budgets. It also highlights how tiny models trained on limited data systematically fail to capture aspects of language such as negation and quantification. The model has about 10 million parameters and Botchen was trained on around 300,000 words, far below the scale of modern LLMs; the talk's goal was to expose limitations rather than set benchmarks. A slide noted that surface-form training omits phenomena not expressed directly in surface language, including negation, quantification, genericity, possible worlds, intension, modality, abduction and idiolects.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**Background**: The Chaos Communication Congress is an annual hacker conference organized by the Chaos Computer Club; the 40th edition, 40C3, is scheduled for 27–30 December 2026 in Hamburg. Small language models in the 10–100 million parameter range are often used for education and experimentation because they can be trained or run on modest hardware, but web-crawled data can yield gibberish at the 10M scale. Flask is a lightweight Python web framework, which here serves as the conversational interface for collecting training data and steering the model's character.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/">40th Chaos Communication Congress Infos</a></li>
<li><a href="https://preporato.com/labs/train-slm">Train a Small Language Model from Scratch | Preporato</a></li>

</ul>
</details>

**Discussion**: Commenters were mixed: one provided a useful TL;DW summary, while another asked for a deeper explanation of which linguistic phenomena surface-form training omits and why. Others raised practical concerns about running the setup on 8GB of VRAM or posted skeptical and sarcastic remarks about permissions and safety.

**Tags**: `#language-models`, `#small-models`, `#training-from-scratch`, `#democratization`, `#conference-talk`

---

<a id="item-11"></a>
## [WeChat Windows wcprobe.dll alleged to run 113 device checks](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 6.0/10

An X platform user claims that wcprobe.dll, the device-inspection module embedded in the WeChat Windows client, generates collection records across 113 check dimensions at numerous interaction and background trigger points. The alleged scope includes local processes and command-line arguments, Wi-Fi and ARP neighbor tables, cross-process TCP connection records, hardware serial numbers and peripherals, keyboard/mouse input traits and idle duration, plus detection of remote desktops, remote-control tools, UI automation, virtual machines, debuggers, and memory integrity. WeChat's Windows client is installed on a huge number of machines, so any broad local probing of hardware identifiers, running processes, and input behavior raises concrete privacy and compliance questions for hundreds of millions of users. If verified, the disclosure also matters for security researchers and enterprise IT teams who rely on virtual machines, remote desktop, or automation tools that could now be flagged. The claimed trigger points include login, adding a friend, posting to Moments, opening red packets, sending messages, taking screenshots, and collapsing chats, alongside idle-time and scheduled full checks. However, the report is a secondhand relay of an unverified X user's claim with no technical artifacts, methodology, or examples of captured data, and Tencent has not issued an official response or explanation of the data's handling and retention.

telegram · zaihuapd · Dec 29, 09:06

**Background**: wcprobe.dll is described by observers as a genuinely Tencent-signed module inside the WeChat PC build, whose behavior has been documented by reverse engineers as extensive environment probing. Such checks are a standard anti-abuse technique: applications build a device fingerprint from hardware IDs, network tables like ARP, and running processes to distinguish real users from bots, emulators, and fraud farms, especially around monetized flows such as red packets. Because device fingerprinting inherently touches personal information, it sits in a grey zone under data-protection rules like China's PIPL, where collection must be justified by necessity and disclosed to users.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nodeseek.com/post-1166038-1">微信 Windows 端 wcprobe.dll 被指含 113 项设备检查，多场景触发</a></li>
<li><a href="https://x.com/grok/status/2137828402367254645">Grok on X: "Yes. wcprobe.dll is a real Tencent-signed module ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#WeChat`, `#telemetry`, `#reverse-engineering`

---

<a id="item-12"></a>
## [Nadella says AI hasn't yet delivered real economic value](https://t.me/zaihuapd/46077) ⭐️ 6.0/10

In a February 2025 podcast, Microsoft CEO Satya Nadella said that despite the company's massive investment in OpenAI, AI has not yet generated meaningful economic growth. He argued that the industry should stop fixating on inflated concepts like AGI and instead focus on whether AI genuinely raises productivity and economic growth rates. The remarks come from the head of the company that is arguably the largest financial backer of frontier AI, giving them unusual weight in the ongoing debate over AI ROI and hype. They signal that even top executives see a gap between capability demos and measurable macroeconomic impact, which could temper expectations for near-term AI-driven growth. Nadella set a concrete benchmark: AI would only count as an 'industrial revolution'-scale breakthrough if it drove global economic growth to around 10% a year, and he noted that today's systems still require heavy human supervision and suffer from hallucinations. The item itself is a short, truncated Telegram paraphrase of the podcast with no technical detail or accompanying discussion.

telegram · zaihuapd · Dec 29, 13:24

**Background**: AGI, or artificial general intelligence, is a hypothetical AI that could match humans across nearly all cognitive tasks, and it remains a contested and loosely defined goal that companies often use as a marketing benchmark. 'Hallucinations' refer to large language models confidently generating plausible but factually wrong output, a problem researchers trace to how models are trained and evaluated. Nadella's framing echoes the productivity-paradox idea that big technological investments often take years to show up in aggregate economic statistics.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ultralytics.com/zh/glossary/artificial-general-intelligence-agi">通 用 人 工 智 能 （ AGI ） | Ultralytics</a></li>
<li><a href="https://cloud.tencent.com/developer/article/2581759">大语言模型也会“幻觉”？揭秘AI胡说八道的背后原因与破解之道</a></li>

</ul>
</details>

**Tags**: `#AI economics`, `#AI hype`, `#Microsoft`, `#Satya Nadella`, `#productivity`

---

<a id="item-13"></a>
## [Google Gemini Tests Offline On-Device Chat with Downloadable Gemma 4 Model](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 6.0/10

An APK teardown of the Android Google app reveals a test interface that lists Gemma 4 as a downloadable model for Gemini, enabling offline on-device reply generation with a download package of roughly 2.6 GB. The code also shows background downloading, checksum verification, and a retry mechanism for failed downloads, plus the ability to switch between cloud and on-device models within the same conversation. The feature signals Google's move toward hybrid cloud/edge inference for Gemini, which could let users keep chatting without a network connection while reducing data sent to servers and cutting cloud inference costs. It also positions Gemini to compete with other assistants pushing on-device models for privacy and low-latency responses. The roughly 2.6 GB download size implies a quantized, memory-conscious build of Gemma 4 so it can run within phone storage and RAM constraints. Google has not announced any launch timeline, and because the feature was only found in reversed code, offline reply quality and device support requirements remain untested and unconfirmed.

telegram · zaihuapd · Dec 29, 15:26

**Background**: An APK teardown is the practice of decompiling an Android app package to inspect code, strings, and resources for features that are not yet live, so findings like this describe work in progress rather than shipped functionality. Gemma is Google DeepMind's family of open-weights models, and Gemma 4 comes in multiple sizes, including small E2B and E4B variants explicitly targeted at phones and other edge devices, with multimodal text, image, and in some sizes audio input, capable of running fully offline. Running a language model on a phone normally relies on quantization, which shrinks weights from 16-bit floating point to 4-bit or 8-bit integers to cut memory use and speed up inference with minimal quality loss.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/gemma-4/">Gemma 4 — Google DeepMind</a></li>
<li><a href="https://ai.google.dev/gemma/docs/core/model_card_4">Gemma 4 model card | Google AI for Developers</a></li>
<li><a href="https://developers.google.com/edge/litert-lm/models/gemma-4">Gemma 4 | Google AI Edge | Google for Developers</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#Gemma`, `#on-device AI`, `#LLM`, `#Android`

---