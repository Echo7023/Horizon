---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 29 items, 15 important content pieces were selected

---

1. [Google finds root-level backdoor in Debian's anacron package](#item-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 Ships 1,055 Commits with New Attention and KV-Cache Optimizations](#item-2) ⭐️ 8.0/10
3. [The Grug Brained Developer: Complexity Is the Enemy](#item-3) ⭐️ 8.0/10
4. [China's NMPA Approves World's First Invasive Brain-Computer Interface Medical Device](#item-4) ⭐️ 8.0/10
5. [Freenet 1.0 released as Rust and WebAssembly rewrite of decentralized network](#item-5) ⭐️ 7.0/10
6. [Backdoor Found on NixOS Laptop Disguised as 'Nix Update' Service](#item-6) ⭐️ 7.0/10
7. [Ask HN Questions Whether Opted-Out Claude Traces Feed RL Environments](#item-7) ⭐️ 7.0/10
8. [Eight Tech Giants Jointly Back U.S. Post-Quantum Cryptography Guidance](#item-8) ⭐️ 7.0/10
9. [ZeroTier Discloses Unauthorized Access, Tells Users to Rebuild Networks](#item-9) ⭐️ 7.0/10
10. [Trump signs voluntary AI safety pact with six tech giants](#item-10) ⭐️ 7.0/10
11. [Inference Cooperative: a user-owned AI inference co-op debated on Hacker News](#item-11) ⭐️ 6.0/10
12. [dbshare.town Publishes SQLite Databases Over Bluesky's AT Protocol](#item-12) ⭐️ 6.0/10
13. [Goldman Sachs: AI Boom to Keep Pushing PC and Phone Prices Up Through 2027](#item-13) ⭐️ 6.0/10
14. [Google Antigravity Ships Native iOS/Android Apps, Opens Remote Agents to Free Users](#item-14) ⭐️ 6.0/10
15. [Japan's Digital Agency Reports Unauthorized Access; Data of 300,000 May Have Leaked](#item-15) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Google finds root-level backdoor in Debian's anacron package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

Google's security team reported on the oss-security mailing list that Debian's anacron package, in versions 2.3-46 through 2.3-53, contains an implanted backdoor that can execute a specific 4 KB payload with root privileges. The team confirmed the backdoor works locally, notified Debian on December 23, and Debian has since reverted the malicious commit and released a fixed version 2.3-53.1. This is a serious software supply-chain compromise: anacron runs as root and ships in Debian and in derivatives such as Ubuntu and Kali Linux, so a backdoor accepted into the official archive means downstream distributions and their users could be silently exposed. It also highlights how a malicious change smuggled inside an apparently benign bug-fix patch can survive review and distribution for a long period. According to the disclosure, the backdoor was hidden inside a bug-fix patch and had been present since December 2025; it triggers when a file whose SHA256 hash matches a preset value is present, and then runs a single attacker-controlled 4 KB payload as root, which is believed to be a stager that loads further code. Google's Charlie Schaezlein published the finding, and Debian pushed the fix to its unstable branch after reverting the offending commit.

telegram · zaihuapd · Dec 25, 04:40

**Background**: Anacron is an asynchronous task scheduler found on Linux systems; unlike cron, it is designed to run scheduled jobs that were missed while a machine was powered off, which is why it is common on desktops and laptops and typically runs with root privileges. Because distribution packages are maintained through volunteer and maintainer uploads rather than a single audited pipeline, a malicious commit that passes maintainer review becomes part of the official archive and is picked up by downstream distributions such as Ubuntu and Kali Linux. Supply-chain attacks of this kind are hard to detect precisely because the injected code is small, obfuscated, and bundled with legitimate fixes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.secrss.com/articles/96950">谷歌安全发现Debian潜伏一年的后门，Kali、Ubuntu都被波及 - 安全内参...</a></li>
<li><a href="https://www.51cto.com/article/864990.html">谷歌发现 Debian Anacron 后门，潜伏一年可 root 权限执行隐藏载荷-51...</a></li>
<li><a href="https://developer.aliyun.com/article/970005">Linux 系统 定 时 任 务 ：crontab, anacron -阿里云开发者社区</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#Debian`, `#backdoor`, `#root-privilege`

---

<a id="item-2"></a>
## [vLLM v0.36.0 Ships 1,055 Commits with New Attention and KV-Cache Optimizations](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM released v0.36.0, a large release containing 1,055 commits from 427 contributors (107 first-timers) that adds a wide range of new models and multimodal support plus attention, KV-cache and speculative-decoding improvements across NVIDIA, AMD ROCm, Intel XPU and CPU backends. Highlights include native FP8-KV attention on Hopper SM90 via FlashAttention 4, an NVFP4 KV cache for full-attention layers paired with FP8 for sliding-window layers, a new `--attention-backend CAKE` option, and an Intel XPU `XPU_ATTN` backend with extensible KV cache. vLLM is one of the most widely deployed open-source LLM serving frameworks, so its release cadence directly shapes what models and hardware combinations production teams can serve efficiently; the KV-cache quantization and attention-backend work here translates into lower memory footprints and higher throughput for long-context and sliding-window models. The breadth of vendor coverage — NVIDIA, AMD ROCm, Intel XPU and CPU — also matters for teams diversifying inference hardware away from a single GPU vendor. Performance work is concentrated on NVIDIA, including full specialized decode for GLM-5.3-Flash on Hopper (+11.8–12.0% end-to-end throughput), Humming WNA16 linear replacing per-forward dequantization (1.1–3.4x end-to-end throughput), and a roughly 3x faster exact Triton top-k/top-p sampler. The release also adds a Rust frontend with Anthropic `/v1/messages` compatibility, gRPC KV-cache event streaming, `cp311-abi3` wheel tagging, and ROCm 10.1 images upgraded to PyTorch 2.14.

github · khluu · Dec 25, 10:21

**Background**: vLLM is an open-source inference and serving engine for large language models built around PagedAttention, a technique that manages the KV cache — the stored key/value tensors for previously processed tokens — in fixed-size blocks like an operating system's virtual memory pages, which greatly reduces memory fragmentation during batched serving. Attention backends are pluggable implementations of the attention kernel (for example FlashAttention or FlashInfer); vLLM lets users select among them with the `--attention-backend` flag, and the new CAKE option routes paged decode and prefill calls through FlashInfer's Cake FMHA kernels on NVIDIA SM100/SM103 GPUs. KV-cache quantization (FP8, NVFP4) stores those cached tensors in lower precision to cut memory use, and sliding-window attention restricts each token to a fixed-size window of recent tokens so its cache stays bounded regardless of sequence length.

<details><summary>References</summary>
<ul>
<li><a href="https://mortalapps.com/infrastructure/transformer-attention-optimization/sliding-window-attention/">Sliding Window Attention | AI Infrastructure | MortalApps</a></li>

</ul>
</details>

**Tags**: `#vLLM`, `#LLM inference`, `#release notes`, `#KV cache`, `#multimodal`

---

<a id="item-3"></a>
## [The Grug Brained Developer: Complexity Is the Enemy](https://grugbrain.dev/) ⭐️ 8.0/10

The Grug Brained Developer, a 2022 essay by htmx creator Carson Gross, resurfaced on Hacker News and drew 533 points and 179 comments. The essay argues that complexity is the primary enemy of software projects and offers memorable heuristics such as 'complexity very, very bad.' Because it distills hard-won engineering wisdom into memorable, humorous principles, it has become a widely shared reference for teaching maintainability and simplicity to junior developers. The renewed thread shows the topic remains relevant, with commenters extending the discussion to abstraction trade-offs and LLM-assisted coding. The essay is not a new release but a repost of a 2022 piece; its advice is heuristic and opinionated rather than benchmarked, emphasizing explicit, simple code for long-term maintainability. Commenters highlighted the 'expression complexity principle' and noted that an AI appendix has been written to apply the ideas to LLM coding.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**Background**: The Grug Brained Developer is a widely shared essay written in the voice of a self-deprecating 'grug' programmer, using caveman-style humor to share lessons from many years of software work. It popularized 'grug' as shorthand for a pragmatic developer who distrusts cleverness and favors simple, explicit solutions. The author, Carson Gross, is also the creator of htmx, and the essay has inspired spinoffs such as a data-science version and a book.

<details><summary>References</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://www.youtube.com/watch?v=V_RL9CN02WU">The Grug Brained Developer (the book) - YouTube</a></li>
<li><a href="https://jakob.engbloms.se/archives/3585">Blog: Grug Brained Developer Make Sense – Observations from...</a></li>

</ul>
</details>

**Discussion**: Commenters largely endorsed the essay's simplicity-first message: one said they live by 'complexity very, very bad' and ask juniors to imagine maintaining code five years later, while another called it essential reading for junior programmers. A notable counterpoint argued that many spaghetti codebases suffer from too little abstraction and architecture, not too much, and another commenter linked an AI appendix applying the essay's ideas to LLM coding.

**Tags**: `#software-engineering`, `#complexity`, `#programming-philosophy`, `#maintainability`, `#hacker-news`

---

<a id="item-4"></a>
## [China's NMPA Approves World's First Invasive Brain-Computer Interface Medical Device](https://t.me/zaihuapd/45998) ⭐️ 8.0/10

China's National Medical Products Administration (NMPA) approved the innovative product registration of Boruikang Medical Technology (Shanghai)'s "Implantable Brain-Computer Interface Hand Motor Function Compensation System," making it the first invasive BCI to be cleared as a marketable medical device anywhere in the world. This marks the transition of brain-computer interfaces from laboratory research to regulated clinical practice, giving the neurotechnology and implantable medical device industries a first regulatory precedent that could accelerate approvals elsewhere. It directly affects patients with cervical spinal cord injury and establishes China as an early mover in BCI commercialization. The system uses minimally invasive epidural implantation (placing electrodes on the brain's surface rather than inside tissue) together with wireless power and communication, and works with a pneumatic glove to restore hand grasping in quadriplegic patients aged 18 to 60 caused by cervical spinal cord injury. Clinical trial results reportedly showed clear improvements in grasping ability and, consequently, in quality of life.

telegram · zaihuapd · Dec 25, 07:55

**Background**: Brain-computer interfaces read neural signals from the brain and translate them into commands for external devices; invasive versions implant electrodes to get higher-quality signals, and the epidural approach sits on the outer surface of the dura mater to avoid damaging brain tissue. Wireless power transfer and wireless data links let such implants operate without transcutaneous wires or large batteries, which is important for reducing infection risk and enabling long-term use. Hand-function rehabilitation devices such as pneumatic gloves apply air pressure to move the fingers, and pairing them with decoded neural intent lets a paralyzed user trigger grasping rather than relying on residual muscle control.

<details><summary>References</summary>
<ul>
<li><a href="https://www.startupresearcher.com/news/china-greenlights-world-s-first-invasive-brain-computer-interface">China Approves First Invasive Brain - Computer Interface (BCI)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Brain–computer_interface">Brain – computer interface - Wikipedia</a></li>
<li><a href="https://www.mdpi.com/2624-6120/1/2/12">Wireless Power Transfer Approaches for Medical Implants: A Review</a></li>

</ul>
</details>

**Tags**: `#brain-computer interface`, `#neurotechnology`, `#medical devices`, `#regulatory approval`, `#China`

---

<a id="item-5"></a>
## [Freenet 1.0 released as Rust and WebAssembly rewrite of decentralized network](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released by Ian Clarke's project, marking a ground-up Rust rewrite of the decentralized network that is now built on WebAssembly with sandboxed contracts, allowing developers to build real-time applications without servers. Reaching 1.0 gives a decades-old P2P project a modern, serverless application platform, while the release also rekindles debates about whether such designs offer meaningful anonymity compared with the ordinary internet and about WebAssembly host platforms inventing incompatible ABIs. Contracts define shared state and update logic — playing a role similar to databases and publish-subscribe in traditional services, and required to merge any two valid states into a new one — while executing untrusted WASM in a sandbox, with delegates providing private user-side computation. The release faces scrutiny over its anonymity guarantees and over fragmentation, since hosts like Cloudflare, Extism and Shopify all define their own bespoke Wasm ABIs.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**Background**: Ian Clarke's original Freenet, dating from his final-year university project on a distributed decentralized information storage and retrieval system, was a distributed anonymous document store often described as an oblivious version of IPFS. That older Java codebase was renamed Hyphanet in 2023, while another project, Locutus, adopted the Freenet name and became the modern, Rust-based Freenet that is more like a decentralized version of the web. Both ultimately pursue the same goal of a serverless, censorship-resistant network, but with different designs and implementations.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/build/manual/components/contracts/">Contracts | Freenet</a></li>
<li><a href="https://github.com/freenet/freenet-core/tree/main/docs/architecture/contracts">freenet-core/docs/architecture/contracts at main - GitHub</a></li>
<li><a href="https://www.webassembly.guide/webassembly-guide/webassembly/wasm-abis">Wasm ABIs | WebAssembly Guide</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters first worked to untangle the confusing lineage, noting that the current Freenet is a Rust rewrite of what was previously Locutus, distinct from the older Hyphanet. Several argued that if Freenet does not provide strong anonymity it has essentially no unique selling point against the existing internet, acknowledging that anonymity enables both harmful content and genuine free speech. Others praised the WebAssembly foundation while complaining that most Wasm host platforms — Shopify, Extism, Cloudflare, Zed — invent their own bespoke ABIs, making it hard for toolchains to support them automatically.

**Tags**: `#p2p networks`, `#decentralization`, `#anonymity`, `#webassembly`, `#rust`, `#open source releases`

---

<a id="item-6"></a>
## [Backdoor Found on NixOS Laptop Disguised as 'Nix Update' Service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A NixOS forum user reported discovering a backdoor on their laptop disguised as a "nix-update" service; in an update to the post, they said fwupd.service itself appears to be the malicious program, rather than a legitimate service being hijacked, and that it was not part of their NixOS configuration and should not have been running as a user-level service. The thread became one of the most-discussed Linux security posts of the week (458 points and 360 comments on Hacker News), offering a concrete real-world case study in supply-chain compromise and how easily a plain Linux binary can masquerade as trusted system tooling. Commenters stressed that the affected component is a statically linked Go binary, which could be dropped onto virtually any Linux distribution, and there is no evidence the attacker targeted official Nix channels or the Nix store — a malicious npm/PyPI package or install script is a plausible entry point.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**Background**: NixOS is a Linux distribution built around the Nix package manager, which declares the entire system in configuration files and builds it reproducibly, with atomic upgrades and rollbacks; packages normally come from the curated nixpkgs collection and land in the read-only /nix/store. That model makes software installed outside of Nix — via a vendor script, a tarball, or a language package manager — stand out as unmanaged and unaudited. "curl | sh" install instructions, which pipe a remote script straight into a shell, have become a common distribution shortcut that bypasses exactly that review.

<details><summary>References</summary>
<ul>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a " nix - update ..."</a></li>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment was pushback against framing this as a NixOS vulnerability: commenters argued the malicious Go binary could hit any distro and that the user likely installed it themselves, possibly via a dubious agent proxy or a malicious npm/PyPI package. Others blamed the "curl -s script | sh" install-script culture — which they say spread from Windows "expats" and vendor pressure to skip distro repositories — while some asked whether any mainstream OS is still equipped to handle the current security climate, floating QubesOS and GrapheneOS as alternatives.

**Tags**: `#security`, `#supply-chain`, `#nixos`, `#linux`, `#malware`

---

<a id="item-7"></a>
## [Ask HN Questions Whether Opted-Out Claude Traces Feed RL Environments](https://news.ycombinator.com/item?id=51050528) ⭐️ 7.0/10

An Ask HN thread (item 51050528, ~150 comments) asks whether Anthropic can still use traces from users who opted out of model training to build reinforcement learning (RL) environments for similar problems. The poster points to an apparent tension inside Anthropic's privacy policy: Section 10 says inputs and outputs may be used "to improve the Services and conduct research (excluding model training)," while Section 2 says data is used "to train and improve Anthropic AI models, unless you opt out." The thread exposes a gap between the plain meaning of an opt-out and how AI labs may still extract value from user data via adjacent research or agentic pipelines, which matters for anyone assuming an opt-out fully removes their data from model improvement. It also raises governance questions about whether RL environments—mechanically distinct from standard training corpora—are covered by opt-out language. Commenters noted that Anthropic reportedly retains opted-out traces for 30 days, and raised the concern that even without human employees using them, an internal agent swarm that designs model improvements might interact with such data. Others countered that labs rarely train directly on raw user inputs because of prompt-injection and poisoning risk, instead rewriting and redacting data first—and only for users who granted permission.

hackernews · dmitriisn · Dec 25, 15:34

**Background**: In reinforcement learning, an "RL environment" is the simulated world an agent operates in—it defines the states the agent observes, the actions it can take, and the rewards it receives—and such environments are increasingly used to train models like Claude on reasoning and tool use. Anthropic introduced a consumer privacy setting that lets users toggle conversation data for model training on or off, with opting in extending retention (reportedly up to five years) versus a shorter window for opted-out chats. The thread's original poster speculates that such data reuse would help explain how $20/$200 consumer subscriptions are subsidized relative to API pricing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.patronus.ai/guide-to-rl-environments">RL Environments: Tutorial & Examples - Patronus AI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reinforcement_learning">Reinforcement learning - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment was skeptical but largely speculative: one commenter challenged the widely repeated claim that subscriptions are a loss-leader, saying the only evidence is API-rate comparison, while another focused on the 30-day retention and an internal agent swarm whose actions exceed human monitoring. A commenter pushed back that opt-outs are respected and that raw inputs are rewritten and redacted before any training, and another reported an Anthropic employee's emphatic denial, adding that good ideas are already public in code repositories anyway.

**Tags**: `#AI privacy`, `#data governance`, `#Anthropic`, `#RL environments`, `#AI training data`

---

<a id="item-8"></a>
## [Eight Tech Giants Jointly Back U.S. Post-Quantum Cryptography Guidance](https://t.me/zaihuapd/45990) ⭐️ 7.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement saying they strongly support U.S. government guidance and urging organizations to adopt the algorithms in NIST's post-quantum cryptography (PQC) standards and accelerate migration as soon as possible. The companies said they are working to help organizations and governments implement this change across the internet. When eight of the largest cloud, AI and edge-infrastructure providers align behind a single migration message, it signals to enterprise security teams and vendors that post-quantum readiness is moving from optional research to a procurement and planning requirement. Their collective weight covers most of the world's TLS traffic and cloud workloads, so their timelines effectively set the de facto migration pace for the wider internet. The statement follows the NSA's December 1 cybersecurity advisory telling National Security System operators to immediately accelerate PQC migration, starting with inventorying cryptographic assets and upgrading to TLS 1.3. NIST's finalized standards center on ML-KEM (based on CRYSTALS-Kyber) for key encapsulation plus the ML-DSA and SLH-DSA signature schemes, while NSA's CNSA 2.0 suite sets out a phased replacement of CNSA 1.0 algorithms running through 2031.

telegram · zaihuapd · Dec 25, 03:01

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to resist attacks from future quantum computers, which are expected to be able to break widely used RSA and elliptic-curve cryptography. The concern is "harvest now, decrypt later": adversaries can record encrypted traffic today and decrypt it once a sufficiently powerful quantum machine exists, which is why migration must begin years before the threat materializes. NIST finalized its first three PQC standards in 2024, and hybrid key exchange — combining a classical and a post-quantum algorithm in the TLS 1.3 handshake — is the common first step for internet-facing systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/Resources/CNSA-Suite/">CNSA Suite - National Security Agency/Central Security Service</a></li>
<li><a href="https://www.cobalt.io/blog/post-quantum-readiness-is-a-planning-problem-not-a-panic-problem-a-cisos-view">Post - quantum readiness is a planning problem, not a panic problem...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#quantum computing`, `#TLS 1.3`

---

<a id="item-9"></a>
## [ZeroTier Discloses Unauthorized Access, Tells Users to Rebuild Networks](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier reported that it detected unauthorized access to its systems on December 21, 2026, with the intrusion assessed to have occurred between December 18 and 22. The company said internal networks, databases, limited billing data, and possibly code repositories were affected, and that attackers may have been able to reach the hosted controller keys for customer networks. Hosted controller keys govern which devices belong to a network and what rules they receive, so possible key exposure means existing customer networks can no longer be fully trusted. Anyone running ZeroTier-hosted networks is advised to create new networks, migrate every device, and reset MFA — a significant operational burden for a product widely used as zero-trust VPN/overlay infrastructure. ZeroTier has no evidence that keys were actually taken or that any network configuration was tampered with, but it advises rebuilding anyway; networks created after the December 25 notice use new controller keys and are not affected. Users should also watch for unfamiliar members or unexpected configuration changes in their accounts.

telegram · zaihuapd · Dec 25, 04:13

**Background**: ZeroTier builds encrypted overlay networks that let devices communicate as if on the same local network, using a controller–agent architecture: each device runs a local software agent, while membership and configuration rules are managed by a controller identified by its Node ID. In ZeroTier Central, those controllers are hosted by the company, so the controller key is effectively the root credential for a customer's virtual network.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ZeroTier">ZeroTier - Wikipedia</a></li>
<li><a href="https://keyrook.com/news/zerotier-breach-rebuild-networks-reset-mfa/">ZeroTier breach: rebuild your networks and reset MFA now</a></li>
<li><a href="https://www.rescana.com/post/zerotier-central-security-incident-controller-keys-migrate-networks-reset-mfa-now">ZeroTier Central Security Incident Could Have Exposed Hosted ...</a></li>

</ul>
</details>

**Tags**: `#security-incident`, `#zerotier`, `#vpn-networking`, `#supply-chain-risk`, `#infrastructure-security`

---

<a id="item-10"></a>
## [Trump signs voluntary AI safety pact with six tech giants](https://t.me/zaihuapd/46008) ⭐️ 7.0/10

On September 29, US President Donald Trump and the heads of Google, Anthropic, Meta, OpenAI, xAI and Nvidia signed a one-page AI agreement that Trump posted on Truth Social and described as "morally binding." The pact asks the companies to set up a four-layer control mechanism: cooperating with independent external auditors to assess their AI control systems, establishing independent board-level oversight committees, and continuously monitoring AI capabilities and alignment during training and deployment for cyber, biological and chemical threats. The agreement puts the White House on record favoring industry-led voluntary safety commitments over binding regulation for frontier AI labs, setting expectations that other major developers may be pressured to match. Because the commitments are framed as "morally binding" rather than legally enforceable, the real test will be whether named independent audits and board-level oversight actually materialize across all six companies. The document is only one page and carries no stated penalties or enforcement mechanism, and the widely circulated post cites 联合早报 and CBS News without linking to a primary text or independent verification. Practical implementation is also unclear: there are still no widely recognized auditing standards or certified auditors for frontier model safety evaluations, so third-party verification of cyber, biological and chemical risk claims remains hard to operationalize.

telegram · zaihuapd · Dec 25, 16:00

**Background**: AI alignment refers to steering AI systems toward human-intended goals, values and rules rather than letting them pursue unintended objectives, and it is the concept behind the monitoring requirements in the pact. Leading labs have already published "frontier safety frameworks" that track dangerous capabilities such as cyber, biological and chemical risks, and government bodies like the UK AI Safety Institute have run evaluations across exactly those categories. Independent third-party auditing of frontier models is a much newer idea, and critics note that mandatory audit requirements risk becoming an empty formality without established standards, certified auditors and methodologies.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_alignment">AI alignment - Wikipedia</a></li>
<li><a href="https://www.aisi.gov.uk/blog/advanced-ai-evaluations-may-update">Advanced AI evaluations at AISI: May update | AISI Work</a></li>
<li><a href="https://youcongress.org/p/mandatory-third-party-ai-audits">Mandate third - party audits for major AI systems / YouCongress</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI policy`, `#AI governance`, `#regulation`, `#industry news`

---

<a id="item-11"></a>
## [Inference Cooperative: a user-owned AI inference co-op debated on Hacker News](https://docs.inference.coop/) ⭐️ 6.0/10

A Hacker News thread (231 points, 90 comments) discussed Inference Cooperative, a member-governed cooperative whose documentation describes how members join, browse a model catalogue, obtain API access, and participate in governance. The founder appeared in the thread for an AMA, while commenters pushed back on whether the organization is really a cooperative. Cooperatives are a rare organizational form in AI infrastructure, and this experiment tests whether member ownership can give users leverage over pricing and model choice rather than simply adding another reseller layer. It also surfaces a broader debate about whether AI capacity should be pooled through ownership or through distributed hardware sharing. Skeptics note the cooperative currently resells capacity from three external providers, so users remain exposed to cutoff risk and price increases, and one commenter's estimate using Claude put its pricing at roughly 2–4x the model vendors' direct API rates or OpenRouter for comparable models, with only the $5 introductory allowance looking competitive. The documentation itself is thin, and no roadmap for owning hardware was presented in the thread.

hackernews · ntnsndr · Dec 25, 15:49 · [Discussion](https://news.ycombinator.com/item?id=51050669)

**Background**: A cooperative is an organization owned and democratically governed by its members rather than outside investors, which traditionally gives members leverage over the means of production. LLM inference is the process of running a trained model to generate responses, and most developers access it through paid APIs. OpenRouter is a widely used intermediary that routes requests across many model providers, so a new cooperative reseller is naturally compared against it on price. Distributed inference, by contrast, spreads model serving across many independent machines instead of a single provider's data centers.

<details><summary>References</summary>
<ul>
<li><a href="https://inference.coop/">Inference Cooperative — AI, governed together</a></li>
<li><a href="https://docs.inference.coop/guides/api-access/">API access - Inference Cooperative docs</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment was skepticism: commenters argued that a coop reselling from three external providers looks like an intermediary rather than ownership of the means of production, and that pricing at 2–4x vendor rates undercuts the value proposition. Others proposed a more compelling distributed model in which individuals monetize idle GPU hardware — one citing a DGX Spark running Qwen and GLM models — with routing and context management handling priority for personal use, while a member testified that the group moves quickly and fairly and framed coops as an evolution of the open-source movement.

**Tags**: `#cooperatives`, `#LLM-inference`, `#AI-infrastructure`, `#API-pricing`, `#distributed-computing`

---

<a id="item-12"></a>
## [dbshare.town Publishes SQLite Databases Over Bluesky's AT Protocol](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 6.0/10

Alex Garcia's dbshare.town, showcased in day 24 of the Datasette Advent calendar series, lets people publish SQLite databases using the AT Protocol that powers Bluesky. Because the shared database files are stored as blobs in each user's own repository on their Personal Data Server rather than on dbshare.town's servers, the service operator never has to host the data himself. It demonstrates a practical decentralized data-sharing pattern in which a small web service can act as a discovery layer and UI without taking on storage costs or becoming a single point of failure for hosted files. This could make it far cheaper and more resilient to run public data publishing services, and it shows the AT Protocol ecosystem being reused for non-social data. The published databases live in user repositories under the repo:town.dbshare scopes that define which collections the application may write to, and the resulting files integrate with Datasette Lite so they can be explored directly in a browser. The announcement itself is only a short Advent-calendar video link with no accompanying deep technical write-up.

rss · Simon Willison · Dec 24, 22:58

**Background**: The AT Protocol (atproto) is an open, decentralized protocol for social web applications, and it is the system that underpins Bluesky. Each user has an identity (a DID) and a repository hosted on a Personal Data Server (PDS), which can hold both structured records in a content-addressed Merkle tree and larger binary blobs such as files. Datasette is Simon Willison's open-source tool for exploring and publishing SQLite databases, and Datasette Lite is a version of it that runs entirely in the browser using Python compiled to WebAssembly via Pyodide. The Datasette Advent calendar is a series of short videos published through December showcasing projects in the Datasette ecosystem.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/9/dbshare-town/">dbshare . town publishes SQLite databases via AT Protocol and...</a></li>
<li><a href="https://atproto.com/guides/overview">Protocol Overview - AT Protocol</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>

</ul>
</details>

**Tags**: `#sqlite`, `#datasette`, `#at-protocol`, `#data-sharing`, `#decentralization`

---

<a id="item-13"></a>
## [Goldman Sachs: AI Boom to Keep Pushing PC and Phone Prices Up Through 2027](https://www.businessinsider.com/goldman-sachs-ai-inflation-computers-smartphones-prices-2026-12) ⭐️ 6.0/10

Goldman Sachs chief US economist David Mericle forecasts that AI datacenter buildout will keep driving memory chip costs sharply higher, with memory prices rising roughly 300% in 2026 and transmitting into consumer devices. He expects PC prices to climb about 10% and smartphone prices about 5% by the end of 2027, while AI-related costs add roughly 0.15 percentage points to US PCE inflation over the coming year. This is one of the first mainstream Wall Street estimates to treat AI infrastructure spending as a measurable driver of consumer inflation, not just a corporate capex story. If correct, it means households buying laptops and phones — and central bankers watching PCE — will feel the AI buildout directly through higher device prices. The forecast comes with a reversal: Goldman expects computer prices to fall back by up to 3% in 2028 but still remain above current levels, while phone prices are projected to be flat to slightly higher. The call rests on a projected ~300% jump in memory prices during 2026, and the inflation pass-through estimate of ~0.15pp applies to the coming year's PCE measure.

telegram · zaihuapd · Dec 25, 06:03

**Background**: Memory chips — DRAM, and especially the high-bandwidth memory (HBM) stacked alongside GPUs in AI servers — have become the tightest link in the AI hardware supply chain. TrendForce has revised up its HBM blended average selling price forecast for 2027 to a 121% year-over-year increase, and Samsung raised fourth-quarter DRAM contract prices about 20% sequentially, because HBM consumes large amounts of advanced-node wafer capacity and its stacking yields remain difficult. PCE (personal consumption expenditure) price index is the inflation gauge the Federal Reserve prefers over CPI, which is why an AI-driven memory shock showing up in PCE matters for rate policy.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260929A0BWKP00">HBM产能持续吃紧，2027年价格或高涨121%_腾讯新闻</a></li>
<li><a href="https://news.qq.com/rain/a/20261208A09OQI00">三星四季度DRAM合约价再涨20% HBM涨幅居前_腾讯新闻</a></li>
<li><a href="https://zh.wikipedia.org/zh-hans/個人消費支出物價指數">个人消费支出物价指数 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#hardware costs`, `#semiconductor memory`, `#inflation`, `#consumer electronics`

---

<a id="item-14"></a>
## [Google Antigravity Ships Native iOS/Android Apps, Opens Remote Agents to Free Users](https://t.me/zaihuapd/45996) ⭐️ 6.0/10

Google Antigravity is now available as a native app on both Android and iOS, letting users monitor and manage AI agents and receive push notifications without going through the web-based remote page. The launch coincides with Google opening Remote Agents to all users over the weekend, including cloud-hosted remote projects for free-tier users. Agentic coding tools are increasingly judged by how easily a developer can supervise long-running tasks away from the desk, so a native mobile client with push-based approvals turns agents from a desk-bound tool into always-on assistants. Opening Remote Agents to free users also lowers the barrier to cloud agent execution, intensifying competition with Cursor, GitHub Copilot and other AI IDEs. The mobile interface is optimized for small screens and lets users review code changes and approve or reject agent commands from their phone. Remote Agents run in the cloud, and the Antigravity app and desktop browser can watch a remote browser live as the agent navigates and tests pages.

telegram · zaihuapd · Dec 25, 06:30

**Background**: Google Antigravity is Google's agent-first AI development platform (often described as an agentic IDE), positioned against rivals such as Cursor and notable for offering free access to models like Gemini 3 Pro and Claude Sonnet 4.5. Remote Agents extend that concept by running agents in cloud sessions instead of only locally, so tasks can continue independently of the developer's machine; previously, managing them from a phone required opening a web remote page. The new native apps close that gap with push notifications and in-app review flows.

<details><summary>References</summary>
<ul>
<li><a href="https://antigravity.google/docs/remote-agents/">Remote Agents | Google Antigravity Docs</a></li>
<li><a href="https://help.apiyi.com/google-antigravity-ai-ide-beginner-guide-2025.html">Google Antigravity 新手完全指南：对标 Cursor 的免费 AI ...</a></li>
<li><a href="https://www.aihub.cn/tools/google-antigravity/">Google Antigravity - Google 推出的 Agent-first... - AIHub</a></li>

</ul>
</details>

**Tags**: `#Google Antigravity`, `#AI agents`, `#mobile apps`, `#developer tools`, `#Google`

---

<a id="item-15"></a>
## [Japan's Digital Agency Reports Unauthorized Access; Data of 300,000 May Have Leaked](https://www.digital.go.jp/press/20261225_01) ⭐️ 6.0/10

Japan's Digital Agency said on December 25 that its Mynaportal e-application system and the one-stop corporate registration service suffered unauthorized external access, potentially exposing the names and addresses of roughly 300,000 people — including about 9,000 My Number IDs and 11,000 bank account numbers. The agency detected the anomaly on December 19 and suspended the affected services the same day. Mynaportal is the Japanese government's central online gateway for administrative procedures tied to the My Number national ID system, so a breach touching My Number IDs and bank account numbers raises concrete risks of identity fraud and phishing. The incident also tests public trust in Japan's digitalization push, which depends on citizens adopting the My Number Card for tax, social security, and even disaster-response services. The Digital Agency has not yet confirmed any secondary damage from the breach and is aiming to restore the services as early as January next year, while noting the disclosed figures may change as the investigation continues. The agency has not publicly detailed the attack vector or mitigation measures in this report.

telegram · zaihuapd · Dec 25, 09:10

**Background**: Mynaportal (マイナポータル) is the Japanese government's online one-stop portal for administrative procedures for individuals, letting users check income and local tax information and complete procedures such as moving or passport applications using their My Number Card. My Number is Japan's 12-digit national identifier used in tax, social security, and administrative filings, and the My Number Card is the physical ID card that stores a holder's name, photo, address, and date of birth. The Digital Agency, established to drive Japan's digital transformation, operates both Mynaportal and the corporate registration one-stop service involved in this incident.

<details><summary>References</summary>
<ul>
<li><a href="https://myna.go.jp/?lng=en">ホーム | マイナポータル</a></li>
<li><a href="https://www.digital.go.jp/en/policies/myna_portal">Mynaportal｜Digital Agency - デジタル庁</a></li>

</ul>
</details>

**Tags**: `#security`, `#data-breach`, `#privacy`, `#government-systems`, `#japan`

---