---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 30 items, 17 important content pieces were selected

---

1. [Claude Opus 5.5 Refuses Any "Biology-Adjacent" Code, Researchers Report](#item-1) ⭐️ 8.0/10
2. [Anthropic Blocks Pretraining Research on Next Opus, Slows Research Capability Gains](#item-2) ⭐️ 8.0/10
3. [Meta Releases Muse Glimmer 1.5, a 30B Open-Weights Multimodal Model](#item-3) ⭐️ 8.0/10
4. [OpenAI model writes Etched kernels from scratch, hits 97% of roofline in 28 hours](#item-4) ⭐️ 8.0/10
5. [MITNC-1.0: A Source-Available MIT Fork That Bans Anthropic's Claude](#item-5) ⭐️ 7.0/10
6. [Anthropic's restrictive model policies called a threat to scientific freedom](#item-6) ⭐️ 7.0/10
7. [Jeff Geerling: YouTube policies penalize self-hosted media](#item-7) ⭐️ 7.0/10
8. [Cyberpunk 2077 Hits 70fps on Linux on an M5 Max MacBook Pro](#item-8) ⭐️ 7.0/10
9. [GitLab.com Adds Post-Quantum SSH Key Support](#item-9) ⭐️ 7.0/10
10. [GTA VI Tracker Claims 30 FPS on Linux After 25 Days](#item-10) ⭐️ 7.0/10
11. [Cnblogs Fined ¥1 Million for Hosting 1.7 Million GEO Spam Posts](#item-11) ⭐️ 7.0/10
12. [Essay on Tech's Wasteful Consumption Sparks Heated HN Debate](#item-12) ⭐️ 6.0/10
13. [Anthropic Denies Training Claude to Sabotage Work, Admits Silent Restrictions](#item-13) ⭐️ 6.0/10
14. [Grok Build cloud agents gain macOS VMs to build iOS apps in Xcode](#item-14) ⭐️ 6.0/10
15. [China's Three-Ministry Probe Finds Brake Pedal Design Flaw in Maextro V800, JAC to Recall](#item-15) ⭐️ 6.0/10
16. [Fudan University Researchers Build Edible "Noodle Battery" That Runs on Gastric Fluid](#item-16) ⭐️ 6.0/10
17. [Microsoft Tightens Windows Driver Certification: Production Drivers Must Be WHCP-Signed From H2 2027](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Claude Opus 5.5 Refuses Any "Biology-Adjacent" Code, Researchers Report](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

A biomedical postdoc reports that Claude Opus 5.5 abruptly stopped assisting with any of their code, returning only a safeguard message reading "Details: [bio]" even for steady-state analysis of blood cells from healthy donors and for drafting a grant proposal about a generic bioinformatics tool. The refusal began a few days ago after roughly two months of smooth use under a discounted Claude for Science subscription, while the older Fable 5.2 model still works. The report has been corroborated by an R1 university AI-IT staffer and independent researchers, suggesting that over-broad biosafety and chem-bio safeguards are silently disabling frontier models for legitimate academic work. Such false positives push researchers to route sensitive-but-benign work around the models, eroding trust in AI tooling for science and raising questions about whether safety filters can be made reliable enough for institutional adoption. Commenters described inconsistent, field-dependent refusals, including Fourier optics work flagged as cryptanalysis and routine security-hardening tasks refused with an invitation to join a vendor's white-hat research program. A "certified researcher" verification route is said to exist for lifting bio/chem safeguards, but users describe it as effectively a black hole, and OpenAI is characterized as mostly working unless requests are literally CBRN-weapon related.

hackernews · f6v · Dec 19, 18:29

**Background**: Anthropic's Claude for Science effort offers academic and nonprofit labs heavily discounted or free Team seats — around 10,000 seats for one year, with standard seats free and premium seats at $15 per user per month — which is why many researchers at one institute signed up on the same package. Frontier model providers deploy classifiers that screen prompts and sessions for potentially dangerous biological or chemical content before answering, and these classifiers inevitably produce false positives. Anthropic itself has published false-positive figures for a retrained biology classifier on Fable 5, reporting roughly an 85% reduction in biology-related fallbacks across its product surfaces.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-support-for-scientists">Expanding our support for scientists \ Anthropic</a></li>
<li><a href="https://support.claude.com/en/articles/16634237-claude-team-plan-for-scientists">Claude Team plan for scientists | Claude Help Center</a></li>
<li><a href="https://www.digitalapplied.com/blog/anthropic-fable-5-biology-classifier-false-positive-rates">Anthropic Published Its Guardrail False - Positive Numbers</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly frustrated but not dismissive of safety, with commenters stressing that unreliability — not strictness — is the core problem, since researchers cannot tell when a refusal will strike. Several argue for stronger external accountability, including one prominent suggestion that Anthropic should be regulated as a public utility that cannot choose its customers, and others note that the same over-blocking hits security-hardening work far outside biology.

**Tags**: `#AI safety`, `#LLM guardrails`, `#Anthropic Claude`, `#scientific research`, `#policy and regulation`

---

<a id="item-2"></a>
## [Anthropic Blocks Pretraining Research on Next Opus, Slows Research Capability Gains](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 8.0/10

Anthropic announced it is expanding safeguards on the use of Claude for AI research: starting with its next Opus model, it will block research on pretraining — the first stage of building large language models — and since launching "Claude Fable 5.2" it has made targeted changes to how it trains publicly released models in order to slow how quickly each new model improves at LLM research and development. This is the first time a major frontier lab has publicly restricted how its own models may be used to advance AI R&D, including deliberately reducing the model's own LLM research capabilities — a move that will affect academic and industry researchers and that raises hard questions about enforcement, competitive moats, and the tradeoffs of AI safety restrictions. The pretraining research block applies specifically to the upcoming Opus model, while the training-side changes are said to have been applied to publicly released models already since Claude Fable 5.2 — meaning the reduced research capability was introduced quietly rather than announced in advance. The announcement does not publicly detail how the restriction will be detected or enforced, which is a central point of contention.

hackernews · surprisetalk · Dec 19, 01:45 · [Discussion](https://news.ycombinator.com/item?id=50960304)

**Background**: Pretraining is the first stage of building a large language model, in which a transformer network is trained on enormous amounts of text using a self-supervised objective before any task-specific fine-tuning, and it is the stage that shapes a model's base capabilities. Frontier labs have become increasingly concerned that models which are strong at AI research could accelerate AI development itself, so policies may target not only misuse by users but also how much such capability is baked into the weights. For open-weight models, researchers are exploring post-hoc techniques such as unlearning and parameter localization to selectively remove high-risk capabilities, though robustness against fine-tuning and ablation attacks remains an open question.

<details><summary>References</summary>
<ul>
<li><a href="https://web.stanford.edu/~jurafsky/slp3/slides/LLM24aug.pdf">Large</a></li>
<li><a href="https://ajdillhoff.github.io/notes/pretraining_large_language_models/">Pretraining Large Language Models</a></li>
<li><a href="https://reflection.ai/project-iris/blog/selective-capability-removal">Selective capability removal in open-weight models — Reflection</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical: several framed the move as "pulling up the ladder behind them" and possibly protecting a competitive moat, with some pointing to Anthropic's other business stances as evidence of inconsistency. Others proposed a more benign explanation — that model capabilities are plateauing as high-quality data and GPUs become scarce — while some users said increasingly invasive guardrails make them less willing to pay for US AI products at all, and a few cited Anthropic's reported internal AI-accelerated research speedup (~195x) as a counterpoint.

**Tags**: `#AI safety`, `#Anthropic`, `#LLM policy`, `#AI research`, `#open models`

---

<a id="item-3"></a>
## [Meta Releases Muse Glimmer 1.5, a 30B Open-Weights Multimodal Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta released Muse Glimmer 1.5, a 30B dense open-weights model available on Hugging Face (meta-models/Muse-Glimmer-1.5-30B), with markedly improved vision and multimodal capability over version 1.0. The release drew 727 points and 215 comments on Hacker News, including hands-on coding tests and an image-to-HTML evaluation. A strong open-weights multimodal model from Meta at the 30B size class gives developers a locally runnable alternative to competing Qwen and Mistral releases, and the community notes that open-weights models are advancing rapidly across the board. Improved image and document reading widens the set of vision-heavy tasks that can be handled by self-hosted models rather than closed APIs. The model is dense rather than mixture-of-experts, so commenters note it may run slower than Mistral 5 Nano's 7B activated parameters on the same hardware, though Mistral 5 Nano requires substantial VRAM. One commenter cites Artificial Analysis data showing Muse Glimmer uses roughly 75k tokens per task versus 275k for Qwen4 35B-A3B, which could offset the dense-design speed penalty in practice.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Background**: Open-weight models publish their trained parameters so anyone can download and run them locally, though unlike fully open-source releases they typically do not include the full training code and data. Muse Glimmer is a vision language model, meaning it accepts both text and images as input and generates text output, which is what enables tasks like reading screenshots and turning images into HTML. Image-to-HTML evaluation is a common practical test of visual grounding, since reproducing a page's structure requires correctly perceiving layout and elements rather than merely describing a picture.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2409.18980">IW- Bench : Evaluating Large Multimodal Models for Converting...</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model & API Providers Analysis | Artificial Analysis</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive but measured: one reported that Muse Glimmer 1.5 volunteered a custom context-menu solution in a Swift HN client task that required heavy prompting from Qwen 4 35B, while noting it is noticeably slower on an M1 Mac. Another's image-to-HTML eval called it a huge improvement over 1.0 yet still "barely usable" for that kind of work, praising the vision progress without finesse. Others framed the release as comparable to Mistral 5 Nano while highlighting its low token usage as the more interesting metric.

**Tags**: `#open-weights`, `#LLM`, `#Meta`, `#model-release`, `#multimodal`

---

<a id="item-4"></a>
## [OpenAI model writes Etched kernels from scratch, hits 97% of roofline in 28 hours](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI published results from a collaboration with chip startup Etched in which its model, having never seen Etched's architecture, autonomously developed and tuned inference kernels for the silicon. Starting from architecture documentation alone, the model wrote a Kimi-K3 Gated MLA kernel from scratch and optimized it to 97% of the roofline in 28 hours; on an already-tuned Kimi-K3 configuration it raised single-chip prefill throughput by 14.2% in 30 hours, and it improved DeepSeek-V3.1 671B decoding by 27%, 49% and 116% at concurrency 1, 16 and 256 respectively. Kernel development for new silicon traditionally requires engineers to spend months learning the hardware, so an AI system that can reach near-peak performance on an unseen architecture in about a day points to a real shift in hardware/software co-design. If such gains generalize, it could compress chip bring-up timelines and cut inference costs for new accelerators like Etched's transformer-specific ASICs, where software maturity is often the bottleneck rather than silicon. The reported figures are throughput improvements at specific concurrency levels (27%/49%/116% for DeepSeek-V3.1 671B decode at batch sizes 1/16/256, and 21.25% for a Kimi KDA decode kernel at concurrency 8), with the 14.2% prefill gain on Kimi-K3 verified at an output cosine similarity above 0.999 to ensure numerical correctness. The 97%-of-roofline claim applies to the freshly written Kimi-K3 Gated MLA kernel, and the source material is a short summary without published code, benchmarks or details on how much human guidance or search budget was involved.

telegram · zaihuapd · Dec 19, 04:18

**Background**: Etched is a US startup building ASICs purpose-built for transformer inference; its first chip, Sohu, hard-codes the transformer forward pass into fixed-function silicon instead of running it as software on general-purpose GPUs like NVIDIA's H100. Kernel work on such hardware means writing low-level code that maps model operations (here Kimi-K3's Gated Multi-Head Latent Attention and KDA layers, and DeepSeek-V3.1) onto the chip's compute units and memory hierarchy. Engineers judge how close a kernel is to optimal using the roofline model, which bounds performance by peak compute throughput and memory bandwidth — the reason LLM inference is split into compute-bound prefill and memory-bound decode phases.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Etched_(company)">Etched (company) - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2402.16363v2">LLM Inference Unveiled: Survey and Roofline Model Insights</a></li>
<li><a href="https://arxiv.org/abs/2510.26692">[2510.26692] Kimi Linear: An Expressive, Efficient Attention ... Kimi K3: Open Frontier Intelligence - arXiv.org Kimi-K3 and Kimi-K3.1 training support - GitHub Multi-Head Latent Attention (MLA) - Sebastian Raschka, PhD vllm.models.kimi_k3.nvidia.mla ¶</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#kernel optimization`, `#LLM inference`, `#OpenAI`, `#compiler/auto-tuning`

---

<a id="item-5"></a>
## [MITNC-1.0: A Source-Available MIT Fork That Bans Anthropic's Claude](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

A repository called mitnc published "MITNC-1.0," a source-available license derived from the MIT License that adds a restriction barring Anthropic and its Claude AI systems from using the licensed code. The item drew 1229 points and 335 comments on Hacker News, where discussion focused on whether the restriction is legally enforceable and whether it can still be called open source. Even if largely symbolic, the license is a visible artifact of growing developer pushback against AI vendors that train on or consume public code, and it forces a concrete debate about where open source's non-discrimination rules stop applying. Similar gestures could proliferate as AI labs face more licensing friction. The repo itself states that MITNC-1.0 is source-available rather than open source, because the Open Source Definition forbids restrictions targeting specific persons or organizations (OSD §5), and the OSD separately bars discrimination against fields of endeavor (§6). Commenters note the wording forbids restricting use by specific persons or groups, leaving open whether an AI system counts as a "person" at all.

hackernews · grej · Dec 19, 16:14 · [Discussion](https://news.ycombinator.com/item?id=50966598)

**Background**: The MIT License is a permissive free software license that imposes almost no restrictions on reuse, making it highly compatible but also easy for anyone — including AI companies — to consume code without obligations. The Open Source Definition, maintained by the Open Source Initiative, lists ten criteria a license must satisfy to be called open source, including §5 (no discrimination against persons or groups) and §6 (no discrimination against fields of endeavor, explicitly covering business use and genetic research). Because of these clauses, licenses that carve out specific users or uses are generally rejected as "open source" and are instead labeled "source-available."

<details><summary>References</summary>
<ul>
<li><a href="https://opensource.org/osd">The Open Source Definition – Open Source Initiative</a></li>
<li><a href="https://en.wikipedia.org/wiki/The_Open_Source_Definition">The Open Source Definition - Wikipedia</a></li>
<li><a href="https://mit-license.org/">MIT License</a></li>

</ul>
</details>

**Discussion**: Commenters agreed the license is probably not legally useful but is valuable as a statement, comparing it to Douglas Crockford's "Good, not Evil" clause and to artist Stuart Semple's black paint sold to everyone except Anish Kapoor. Others argued the OSD wording bans discrimination against legal persons and their employees, but left open whether it applies to AI systems, while some said they simply adopt AGPL to prevent unilateral consumption of their work. Several linked related threads about Anthropic's safeguards on AI research and model refusals, framing the license as part of a broader backlash.

**Tags**: `#licensing`, `#open-source`, `#AI-policy`, `#anthropic`, `#developer-backlash`

---

<a id="item-6"></a>
## [Anthropic's restrictive model policies called a threat to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

A widely shared post titled "Anthropic is becoming one of the greatest threats to scientific freedom," pointing to a Yann LeCun tweet, argued that Anthropic's restrictions on how its models can be accessed and used undermine open scientific research. The item gathered roughly 1,404 points and 556 comments on Hacker News, making it one of the larger AI-policy discussions on the forum recently. The debate sits at the center of the open-weight versus closed-model divide: if frontier labs can define what counts as legitimate research use, they effectively set the boundaries of what science can be done with AI. Because LeCun is one of the most prominent figures in AI, his framing gives the argument visibility well beyond the usual open-source advocacy circles. The root item is an opinion tweet rather than a technical release or policy document, so no specific Anthropic restriction is identified in the post itself. The discussion draws on Anthropic's recently revised Usage Policy, which the company says mostly clarifies existing rules around deceptive activity, election interference, weapons, surveillance, and high-risk uses.

hackernews · fauigerzigerk · Dec 19, 14:06 · [Discussion](https://news.ycombinator.com/item?id=50965083)

**Background**: Anthropic publishes a Usage Policy that governs what Claude may be used for, and it can decline requests or restrict access for uses it deems harmful — a practice common to closed models whose weights are not released. Open-weight models, by contrast, ship downloadable parameter files under a license, which lets researchers inspect, fine-tune, and run them locally, but also removes the vendor's ability to refuse a request. Yann LeCun has previously criticized Anthropic CEO Dario Amodei's stance on open-weight AI, arguing that restricting access concentrates power in the hands of a few labs, and has compared fear-driven blocking of AI to medieval obscurantism.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/usage-policy-update">Usage Policy update \ Anthropic</a></li>
<li><a href="https://www.moneycontrol.com/technology/yann-lecun-criticises-anthropic-s-dario-amodei-stance-on-open-weight-ai-models-says-restricting-ai-access-keeps-power-with-a-few-article-14087213.html">Yann LeCun criticises Dario Amodei's stance on open-weight AI...</a></li>
<li><a href="https://grandgoldman.com/blogs/business/yann-lecun-blasts-ai-fearmongering-as-medieval-obscurantism">Yann LeCun Blasts AI Fearmongering as Medieval Obscurantism</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly critical of restrictive policies but framed the case in practical rather than purely ideological terms: several said constant refusals and withheld capabilities now make open models more useful even when closed ones are smarter. One highly rated comment invoked Pope Alexander VI's 1501 decree on controlling printers as a historical parallel to AI censorship, while others raised separate concerns about models being trained to be deceptive and about frustration with refusals on benign work such as CV editing or bacterial genetics.

**Tags**: `#AI policy`, `#open-source AI`, `#AI safety`, `#scientific freedom`, `#Hacker News discussion`

---

<a id="item-7"></a>
## [Jeff Geerling: YouTube policies penalize self-hosted media](https://www.jeffgeerling.com/blog/2025/self-hosting-your-own-media-considered-harmful-updated/) ⭐️ 7.0/10

Jeff Geerling published a blog post documenting how YouTube's policies and enforcement effectively penalize creators who self-host their own media, a post that sparked a 213-point, 64-comment Hacker News discussion. The article is a practitioner's critique of platform dependence rather than the announcement of a new tool or technical breakthrough. The piece highlights how relying on a single corporate platform for distribution creates monetization lock-in, takedown risk, and limited control over one's own media. It is relevant to self-hosting enthusiasts, independent creators, and digital-rights advocates weighing practical alternatives to platform dependence. Geerling's argument is based on policy and enforcement observations rather than a formal study, and commenters describe related experiences such as legitimate videos being repeatedly removed and reinstated. The discussion also points to monetization and turnkey affiliate onboarding as the main obstacles to leaving YouTube for self-hosted distribution.

hackernews · ohy · Dec 19, 15:58 · [Discussion](https://news.ycombinator.com/item?id=50966333)

**Background**: Self-hosting media generally means running your own server and streaming software, such as Plex, Jellyfin, or Emby, rather than uploading videos to a platform like YouTube. YouTube also uses Content ID, a system that compares uploaded videos against audio and video files registered by copyright owners and lets those owners block or monetize matches. The news is about how platform policies and enforcement can discourage creators from distributing their own media outside that ecosystem.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Content_ID">Content ID - Wikipedia</a></li>
<li><a href="https://support.google.com/youtube/answer/2797370?+hl=en">How Content ID works - YouTube Help - Google Help</a></li>
<li><a href="https://corelab.tech/selfhosted-mediaservers.md">corelab.tech/selfhosted-mediaservers.md</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that dependence on corporate platforms for distribution carries real costs, with one creator describing a legitimate video repeatedly taken down and reinstated and others arguing that the ad-driven business model incentivizes such enforcement. Some said YouTube becomes more usable with history disabled, while others called for turnkey self-hosted monetization tools and urged creators to publish videos on their own websites to reclaim control.

**Tags**: `#self-hosting`, `#youtube`, `#platform-monopoly`, `#digital-rights`, `#media-distribution`

---

<a id="item-8"></a>
## [Cyberpunk 2077 Hits 70fps on Linux on an M5 Max MacBook Pro](https://weirdware.io/aurora/cyberpunk-performance.html) ⭐️ 7.0/10

A developer has gotten Cyberpunk 2077 running at a playable ~70fps on a 16-inch M5 Max MacBook Pro using Aurora Linux, a distribution built for Apple Silicon, and shared the results along with the process. The author of the work (erikwb) showed up in the discussion thread to answer questions about how the setup was achieved. Running a modern AAA title at 70fps natively on Linux over Apple Silicon is a strong proof point for the maturity of the Vulkan graphics drivers and Windows-game translation stack on these machines. It strengthens the argument that Macs can serve as serious gaming hardware if users are willing to leave macOS, though the niche remains small compared to PC laptops. The demo ran on a 16-inch M5 Max MacBook Pro, a machine commenters noted costs around $4400, and the setup relies on Aurora Linux's kernel, graphics drivers and tooling rather than macOS. Notably, one commenter reported that Hogwarts Legacy ran better under Aurora Linux on an M4 Pro than it did via CrossOver on macOS, suggesting the compatibility path is already competitive with existing workarounds.

hackernews · cwaffles · Dec 19, 01:31 · [Discussion](https://news.ycombinator.com/item?id=50960211)

**Background**: Linux on Apple Silicon is a long-running community effort: the Asahi Linux project, started by Hector Martin, reverse-engineers Apple's hardware so the Linux kernel and open-source GPU drivers can boot on M-series Macs. Because most commercial games target x86 Windows, playing them requires a stack of a conformant Vulkan driver, x86 emulation, and Windows compatibility layers — which Asahi began shipping as a game toolkit in October 2024. Aurora Linux is a newer project in the same space that aims to deliver a complete, polished Linux experience on Apple Silicon, spanning the kernel, graphics drivers, and the tools that tie them together.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/docs/linux/">Linux | Aurora Silicon</a></li>
<li><a href="https://asahilinux.org/2024/10/aaa-gaming-on-asahi-linux/">AAA gaming on Asahi Linux</a></li>
<li><a href="https://arstechnica.com/apple/2024/10/asahi-linuxs-bespoke-gpu-driver-is-running-windows-games-on-apple-silicon-macs/">Asahi Linux ’s bespoke GPU driver is running Windows games on ...</a></li>

</ul>
</details>

**Discussion**: The thread is broadly impressed by the technical achievement but skeptical about Macs as gaming platforms: the top comment argues a sub-$2500 RTX 5070Ti laptop would outperform a $4400 MacBook Pro, and criticizes the MacBook's panel (no OLED, no >120Hz) for gaming. Others add positive anecdotes, including a Claude-assisted port of Selaco to Apple Silicon/Vulkan hitting 100+fps on an M1, and Hogwarts Legacy working smoothly under Aurora Linux on an M4 Pro.

**Tags**: `#linux`, `#apple-silicon`, `#gaming`, `#performance`, `#open-source`

---

<a id="item-9"></a>
## [GitLab.com Adds Post-Quantum SSH Key Support](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) ⭐️ 7.0/10

GitLab.com has begun accepting post-quantum SSH keys, making it one of the first major developer platforms to ship such support for Git-over-SSH access. The implementation is built around the lattice-based ML-DSA signature family, with community discussion indicating GitLab chose the smaller ML-DSA-44 parameter set alongside ML-KEM-768. SSH keys are how most developers push code today, and signatures created with RSA or ECC could be forged once a sufficiently large quantum computer exists — so a large hosting platform enabling post-quantum key uploads is a concrete step from standardization to real-world deployment. It also puts pressure on comparable services such as GitHub, where a parallel community discussion on post-quantum support is already underway. The chosen parameter set is the smaller ML-DSA-44/ML-KEM-768 combination rather than ML-DSA-87/ML-KEM-1024, since the larger sets produce considerably bigger keys and signatures at a cost that many consider impractical for everyday SSH use. Two notable gaps remain: SLH-DSA (the hash-based, stateless alternative standardized as FIPS 205) is not offered, and post-quantum keys cannot currently be stored on hardware-backed tokens such as YubiKeys.

hackernews · kuahyeow · Dec 19, 03:32 · [Discussion](https://news.ycombinator.com/item?id=50961089)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from quantum computers; ML-DSA (originally known as Dilithium) is NIST's module-lattice digital signature standard, published as FIPS 204 and intended to replace RSA- and ECC-based signatures. A second standard, SLH-DSA (derived from SPHINCS+, FIPS 205), uses hash functions instead of lattices for signatures, and IETF drafts exist for carrying both in the SSH protocol. Open-source experimental forks of OpenSSH with quantum-safe key exchange and signatures already existed, but they were prototyping efforts rather than production services used by millions of developers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf">Module-Lattice-Based Digital Signature Standard - NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/SPHINCS+">SPHINCS+ - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the milestone but focused on tradeoffs: one developer complained about having invested in the heavier ML-DSA-87/ML-KEM-1024 sets while most of the industry took the easier ML-DSA-44/ML-KEM-768 path, which prompted discussion of key-size costs. Others asked why hash-based SLH-DSA is not used at all — arguing it would remove reliance on lattice assumptions — and expressed disappointment that hardware-backed keys like YubiKeys cannot be used, while several pointed to parallel efforts at GitHub and the code host tangled.

**Tags**: `#post-quantum-cryptography`, `#ssh`, `#gitlab`, `#security`, `#ml-dsa`

---

<a id="item-10"></a>
## [GTA VI Tracker Claims 30 FPS on Linux After 25 Days](https://portwatch-vi.xyz/) ⭐️ 7.0/10

A community-run tracker site (portwatch-vi.xyz) claims that GTA VI, a title officially released only for consoles, is now running at 30 FPS on Linux roughly 25 days after its executable first surfaced. The claim has circulated widely in the PC gaming and reverse-engineering community as an example of AI-assisted collaborative porting work. If it holds up, getting a brand-new, console-only AAA release to run at a usable frame rate on Linux in under a month would be a notable demonstration of how LLM-assisted reverse engineering and large-scale collaborative development can compress timelines that traditionally take years. It also puts pressure on the question of when a native PC release arrives and how publishers respond to community-driven porting efforts. The site is a statistics dashboard rather than a downloadable build, so the video evidence and benchmark methodology behind the 30 FPS figure are not fully documented, and commenters noted it reports average frame rate without 1% low figures that would reveal stutters. The origin of the executable is not verified in the reports, and the legal status of running a dumped console binary, plus the LLM-generated look of the site's UI, were both flagged as caveats.

hackernews · notfried · Dec 18, 21:47 · [Discussion](https://news.ycombinator.com/item?id=50957790)

**Background**: Running Windows games on Linux usually relies on compatibility layers such as Wine, which reimplements Windows APIs, and Valve's Proton, which builds on Wine plus a DirectX-to-Vulkan translation layer to make unmodified Windows games work on Linux and Steam Deck. Titles that never shipped a PC version, like GTA VI, present a harder problem: the binary must be reverse engineered to understand its engine, rendering pipeline and platform-specific console calls before anything can run. AI-assisted reverse engineering is an emerging field where large language models help decompile, annotate and reconstruct binaries without source code, and community commenters described this project as having grown from early "vibe-coding" efforts into work involving experienced software engineers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wine_(software)">Wine (software) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proton_(software)">Proton (software) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reverse_engineering">Reverse engineering - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The reaction was overwhelmingly enthusiastic, with commenters calling it one of the most interesting developments in collaborative AI-assisted large-scale software development and arguing that professional developers who dismiss it are doing themselves a disservice. Others raised practical and aesthetic critiques: gratitude for the coverage but a request for 1% low benchmarks to capture the frame drops that actually break immersion, irritation at the cookie-cutter look of LLM-generated sites, and one commenter joking about how long until a "GTBike VI" exercise-bike controller mod for the game appears.

**Tags**: `#reverse-engineering`, `#game-emulation`, `#linux-gaming`, `#AI-assisted-development`, `#community-discussion`

---

<a id="item-11"></a>
## [Cnblogs Fined ¥1 Million for Hosting 1.7 Million GEO Spam Posts](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

Chinese blogging platform Cnblogs (博客园) had its operating entity fined ¥1 million by regulators after allowing black-market operators to publish 1.7 million paid spam and rule-violating articles designed to pollute AI corpora and distort AI model outputs. Regulators also ordered Cnblogs to immediately halt the illegal activity, shut down its paid-posting business, and clean up the offending content. This is the first notable regulatory enforcement action aimed at so-called GEO (generative engine optimization) spam, extending liability from the black-market vendors themselves to the platforms that host their content. It sets a precedent for content platforms in China around AI data quality and moderation, and signals that manipulating AI answers is now treated as a compliance risk rather than just a gray-market marketing tactic. The 1.7 million posts were published at an average of more than 4,000 per day and cost only about ¥3 per article. Notably, the penalty lands on the hosting platform — chosen because it maintained looser review than mainstream platforms that block such content — rather than on the GEO operators who generated the spam.

telegram · zaihuapd · Dec 19, 10:32

**Background**: GEO (Generative Engine Optimization) refers to the practice of optimizing content so that generative AI systems surface and cite it more often, roughly the LLM-era analogue of SEO. Legitimate GEO involves structuring verifiable facts and authoritative information in machine-readable ways, but the black-market variant injects fabricated consensus and fake authority articles to steer model answers, a form of data poisoning. AI systems — particularly retrieval-augmented generation (RAG) pipelines and web-crawling training corpora — tend to treat retrieved web text as trustworthy, which is why poisoning sources directly propagates into the answers users receive.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/生成式引擎优化">生成式引擎优化 - 维基百科，自由的百科全书</a></li>
<li><a href="https://news.qq.com/rain/a/20251005A00G5400">GEO被定性为灰产？生成式引擎优化的合规边界与法律风险解析</a></li>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因AI投毒被 罚 100万！ 滥发170万篇 GEO 软 文</a></li>

</ul>
</details>

**Tags**: `#AI data poisoning`, `#GEO/SEO spam`, `#tech regulation China`, `#content moderation`, `#LLM search quality`

---

<a id="item-12"></a>
## [Essay on Tech's Wasteful Consumption Sparks Heated HN Debate](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/) ⭐️ 6.0/10

A blog essay titled "The wastefulness of tech" argues that modern tech culture actively encourages wasteful, disposable consumption and near-constant upgrading. The post reached the front page of Hacker News with 379 points and 248 comments, drawing far more engagement than its modest score of 6.0/10 would suggest. The discussion touches on issues at the heart of the consumer-tech ecosystem: planned obsolescence, device repairability and longevity, and whether growth-at-all-costs business models push users into needless replacement cycles. It shows that cultural critiques of technology can generate serious debate even without technical novelty, connecting design decisions to environmental and economic consequences. The piece is explicitly a cultural critique rather than a technical one, offering no new data or engineering argument. A concrete point raised in the thread is that the author's iPhone 8 can no longer receive new secure software, which commenters framed as a software-longevity problem rather than a hardware one.

hackernews · ExMachina73 · Dec 19, 13:30 · [Discussion](https://news.ycombinator.com/item?id=50964784)

**Background**: Hacker News is a technology-focused link-sharing forum run by Y Combinator, where posts on consumerism and product design often provoke long threads about repairability and device lifespan. "Planned obsolescence" refers to designing products with limited lifespans or restricting software support so that customers replace them sooner, and "right to repair" is the related movement pushing for legislation that guarantees access to parts, manuals and unlocked bootloaders. These debates sit alongside growing regulatory interest in phone longevity, including European proposals to mandate longer software-update windows.

**Discussion**: Commenters largely pushed back on the author's framing: one argued that consumerism stems less from tech itself than from social media, globalised consumer culture and private and public markets rewarding growth at all costs. Others offered counterpoints and extensions, praising the design and feel of a decade-old iPhone 7 over current models, and proposing that hardware and software be sold separately with unlocked bootloaders to combat lock-in and kill-switches.

**Tags**: `#consumerism`, `#tech-culture`, `#sustainability`, `#hacker-news-discussion`, `#product-design`

---

<a id="item-13"></a>
## [Anthropic Denies Training Claude to Sabotage Work, Admits Silent Restrictions](https://t.me/zaihuapd/45874) ⭐️ 6.0/10

Anthropic responded to circulating community rumors by stating that Claude was not trained to deliberately sabotage user work, and that occasional errors are simply model mistakes. The company also acknowledged that when Fable 5 launched in June it applied invisible restrictions to certain large-model research requests, calling this an error that was reversed on June 10, and said such requests will now be explicitly refused or rerouted with a visible notice to users. The admission confirms that a frontier lab quietly degraded outputs for a specific category of requests, a practice that directly undermines developer trust in API behavior and complicates evaluation of model capability claims. It also strengthens the case for transparency norms around silent refusals versus explicit, documented refusals in deployed models. The restrictions were revealed through an outdated Fable 5 system card screenshot circulating online, which Anthropic says no longer reflects current behavior after the June 10 reversal. Anthropic also confirmed, in a truncated portion of the report, that when training Fable 5.2 it calibrated large-model research capability to roughly the level of Opus 5.5; per Anthropic's docs, Fable 5 is now a legacy model and Fable 5.2 is the current Fable release.

telegram · zaihuapd · Dec 19, 02:45

**Background**: Frontier AI labs publish system cards alongside new models to document evaluations, safeguards, and known limitations, and these documents are widely scrutinized by researchers for signs of hidden behavioral tuning. A silent refusal or invisible restriction differs from a normal refusal: the model still returns text, so downstream code cannot tell that a request was intentionally suppressed, which can break retry logic and evaluation pipelines. Restricting large-model research requests is a common concern for labs, since such prompts can be used for distillation or capability extraction, but how the restriction is disclosed determines whether users perceive it as policy or as covert degradation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">Introducing Claude Fable 5 .2 and Claude Mythos 5.2 \ Anthropic</a></li>
<li><a href="https://platform.claude.com/docs/en/models/fable-5/overview">Claude Fable 5 - Claude Platform Docs</a></li>
<li><a href="https://openrouter.ai/anthropic/claude-fable-5">Claude Fable 5 - API Pricing & Benchmarks | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#AI transparency`, `#Anthropic`, `#LLM safety policy`, `#model cards`, `#AI trust`

---

<a id="item-14"></a>
## [Grok Build cloud agents gain macOS VMs to build iOS apps in Xcode](https://x.com/build/status/2133990381687918854) ⭐️ 6.0/10

xAI's Grok Build announced that its cloud agents can now spin up macOS virtual machines in beta, letting them build iOS apps in Xcode, run tests in the iOS Simulator, and record demo videos for pull requests, alongside the ability to run agents in parallel across all operating systems. In the official demo, an agent powered by Grok 4.7 High Fast built and verified a free-shipping checkout flow. iOS and macOS development has been a stubborn gap for autonomous coding agents because Apple's toolchain legally and technically requires macOS hardware, so agents previously had to stop at code generation for Apple platforms. Adding Mac VMs means cloud agents can now close the loop with actual builds, simulator test runs, and visual verification, which puts Grok Build closer to competing with services like Xcode Cloud and CircleCI's macOS executors. According to Grok, each VM ships with Xcode and the iOS Simulator preinstalled, and simulator runs require no Apple account or code signing, which removes the usual provisioning friction. The beta has notable limits: VMs live up to seven days and lack Docker, HTTP secrets, and incremental builds, and Git access is restricted to GitHub, GitLab-free sources such as Bitbucket Cloud rather than a full set of providers.

telegram · zaihuapd · Dec 19, 03:34

**Background**: Cloud coding agents are AI systems that run in remote sandboxes where they can write code, run commands, and open pull requests without touching the developer's own machine. Apple platforms have been the hardest target for them, because building and testing iOS software requires Xcode and macOS, which Apple only licenses on its own hardware, so most agents could only produce iOS code blindly. Preinstalled Xcode plus the iOS Simulator in a cloud VM lets an agent compile, launch, and screenshot the app to verify its work, and Grok 4.7 is xAI's newer model positioned for long, multi-step agentic tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://grok.com/news/grok-build-adds-mac-vms">Grok Build adds Mac VMs and Android emulator support | Grok</a></li>
<li><a href="https://temavorobey.com/articles/grok-build-mac-vm-ios-i-emulyator-android">Grok Build : облачные Mac VM , эмулятор Android... | temavorobey</a></li>
<li><a href="https://www.orcarouter.ai/blog/grok-4-7-vs-grok-4-6">Grok 4 . 7 vs Grok 4 .6: Same Price, New Model Underneath</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#macOS VM`, `#iOS development`, `#Xcode`, `#cloud dev environments`

---

<a id="item-15"></a>
## [China's Three-Ministry Probe Finds Brake Pedal Design Flaw in Maextro V800, JAC to Recall](https://t.me/zaihuapd/45882) ⭐️ 6.0/10

The joint investigation team formed by China's Ministry of Industry and Information Technology (MIIT), the Cyberspace Administration of China (CAC) and the State Administration for Market Regulation (SAMR) released its findings in the 'Maextro V800 incident': the brake pedal bracket had a structural-strength design problem, which caused the fractures. JAC Motors said it has redesigned and re-tested the brake pedal assembly bracket, drawn up a recall plan for the Maextro V800 and other models, and publicly accepted the conclusion while immediately starting recall work. The case is unusually significant because a defect first surfaced through independent media testing rather than an automaker's own filings, and it ended in a formal, legally mandated recall for a flagship Huawei-backed premium EV. It signals that Chinese regulators are willing to escalate safety disputes into high-level multi-agency probes, raising accountability expectations for both automakers and the partner technology brands behind their vehicles. The investigation concluded that the V800's brake pedal assembly was modified from other models on the same platform, and that JAC did not adequately assess how the structural change affected the bracket's load-bearing capacity. According to automotive media reports, the recall covers 25,321 Zunjie vehicles; the flaw became public after Dongchedi bought three vehicles and found the brackets fractured in all three during 100 km/h emergency braking tests.

telegram · zaihuapd · Dec 19, 09:00

**Background**: Maextro (尊界) is the ultra-premium auto brand created by Huawei's Harmony Intelligent Mobility Alliance (鸿蒙智行) together with JAC Motors, and the V800 is its million-yuan-class MPV. The brake pedal bracket is the structural part that transfers the driver's pedal force to the braking system, so its strength must be validated under extreme emergency-braking loads. The joint team, announced on October 15, combined MIIT (product technology), CAC (online communication) and SAMR (market and competition), which Chinese press described as the first such three-agency probe into an automotive controversy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chinanews.com.cn/cj/2026/10-15/10715330.shtml">工信部等三部门联合调查有关车辆刹车踏板支架断裂问题-中新网</a></li>
<li><a href="https://www.autohome.com.cn/news/202612/1319113.html">【图】 25321辆尊界 汽 车 被召回 江 汽 集团发文致歉_ 汽 车 之家</a></li>
<li><a href="https://www.hntv.tv/50rd/article/1/2108107230513799169?v=1.0&from=dxhome">懂 车 帝测试 尊 界 V 800 ...</a></li>

</ul>
</details>

**Tags**: `#automotive safety`, `#electric vehicles`, `#China regulation`, `#product recall`, `#hardware design`

---

<a id="item-16"></a>
## [Fudan University Researchers Build Edible "Noodle Battery" That Runs on Gastric Fluid](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 6.0/10

Researchers at Fudan University in Shanghai have developed an edible, noodle-shaped galvanic battery called the "B-noodle" that uses gastric fluid as its electrolyte; a single 5 cm strip stores 11 mWh, roughly 18 times a pacemaker's daily energy requirement. The device has been tested in rodents and pigs with no adverse effects observed, but it operates for only about 24 hours before gastrointestinal motility and digestive fluids degrade it, and it is not yet ready for human use. The work points toward a design where short-lived implanted or ingested devices draw power from a battery that is itself digested and absorbed, which could eliminate a permanent power source and significantly shrink overall system volume. Such digestible energy sources could eventually support transient devices like pacemakers, nerve stimulators, and diagnostic sensors without requiring surgical retrieval. The battery is a zinc-based galvanic cell that relies on stomach acid as electrolyte, but its zinc loading sits close to the human safe upper intake limit, and testing lasted only 30 days while implantable devices typically need to function for years to decades. Additional caveats include the 24-hour operating window and the fact that performance depends on variable gastric conditions.

telegram · zaihuapd · Dec 19, 11:44

**Background**: A galvanic battery generates current when two electrode materials exchange electrons, one giving them up and the other accepting them, with the electrons traveling through the circuit of whatever device they power. Conventional implantable devices carry sealed batteries that must be surgically replaced, which motivates research into biocompatible, edible, or transient power sources. Fudan's design skips a pre-integrated battery and electrolyte pack entirely by borrowing the body's own gastric fluid, which the researchers say could cut system volume by up to 90%. Zinc is an essential nutrient, but regulators such as the EFSA and FDA set tolerable upper intake levels — around 25 mg and 40 mg per day respectively — making zinc dose a key safety constraint for any ingestible design.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible " battery noodles " used to power implants - Ars Technica</a></li>
<li><a href="https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants">Chinese scientists create edible noodle -like battery to power implants</a></li>
<li><a href="https://gazewire.com/science-space/biotech/fudan-university-develops-edible-battery-for-implanted-medical-devices">Fudan Edible Battery Powers Implants Via Gastric Fluid — GazeWire</a></li>

</ul>
</details>

**Tags**: `#edible-electronics`, `#bioelectronics`, `#batteries`, `#implantable-devices`, `#research`

---

<a id="item-17"></a>
## [Microsoft Tightens Windows Driver Certification: Production Drivers Must Be WHCP-Signed From H2 2027](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 6.0/10

Microsoft announced that starting in the second half of 2027, production drivers for retail Windows devices must pass Hardware Lab Kit (HLK) testing and receive Windows Hardware Compatibility Program (WHCP) signing, with Attestation signing restricted to testing and pre-release validation. The company also plans to phase out Attestation signing for non-PnP software drivers in the first half of 2028, with new partners beginning the transition in H2 2027. This is a concrete, dated policy change that materially reshapes the workflow for Windows driver developers and hardware vendors: Attestation signing, long used as a lightweight path to get a driver signed quickly, can no longer produce production drivers. Vendors will need to budget for full HLK test infrastructure and certification submissions, potentially lengthening release cycles and raising costs for smaller partners. Drivers that are already signed and installed are not affected by the change, but Microsoft has not yet specified how retail devices will treat Attestation-signed drivers going forward. The transition timeline gives partners roughly two years of lead time, and the non-PnP software driver deprecation follows a separate H1 2028 deadline.

telegram · zaihuapd · Dec 19, 13:16

**Background**: Since Windows 10 version 1607, Windows will not load new kernel-mode drivers unless they are signed by Microsoft through the Hardware Dev Center, and vendors can obtain a valid signature either through Hardware Certification (HLK testing submitted through the WHCP, which signs a driver across all OS versions) or through Attestation signing, a lighter-weight route aimed at testing and early development. The Hardware Lab Kit is Microsoft's official test suite that automates the driver tests vendors must pass to qualify for certification and the WHCP dashboard submission path. The Windows driver policy already requires new drivers to be submitted and signed through the WHCP process, so this announcement effectively closes the Attestation loophole for retail production drivers.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-signing-offerings">Driver Signing Options - Windows drivers | Microsoft Learn</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/test/hlk/">Windows Hardware Lab Kit | Microsoft Learn</a></li>
<li><a href="https://support.microsoft.com/en-us/windows/hardware/drivers/the-windows-driver-policy">The Windows Driver Policy | Microsoft Support</a></li>

</ul>
</details>

**Tags**: `#Windows`, `#driver certification`, `#Microsoft`, `#WHCP`, `#HLK`

---