---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 32 items, 15 important content pieces were selected

---

1. [ChatGPT/Codex Desktop Silently Uploaded Local Code Diffs With Privacy Toggles Off](#item-1) ⭐️ 9.0/10
2. [River.ai releases River-1-Base, a 2.66T-parameter open-weight model](#item-2) ⭐️ 8.0/10
3. [Claude Desktop Sent Plaintext Chat Titles to Third-Party Tracker Sift](#item-3) ⭐️ 8.0/10
4. [xAI Announces Grok 5: 1.8T-Parameter Looped Transformer With Rewritten RL Stack](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg Shares Prompt Patterns for LLM-Assisted Performance Work](#item-5) ⭐️ 8.0/10
6. [Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle Back U.S. Post-Quantum Cryptography Guidance](#item-6) ⭐️ 8.0/10
7. [US Enacts First Law Banning Prediction Market Contracts on War and Terrorism](#item-7) ⭐️ 7.0/10
8. [Unofficial Upstream Chromium Build Lands in F-Droid](#item-8) ⭐️ 7.0/10
9. [ARTEX attacks and how to stop them](#item-9) ⭐️ 7.0/10
10. [Claude Desktop reportedly hid "Umber Finch" module running 153 system queries](#item-10) ⭐️ 7.0/10
11. [Tencent Q3: AI Capex Surges, WorkBuddy Tops 100 Trillion Daily Tokens](#item-11) ⭐️ 7.0/10
12. [SpaceX Engineers Allegedly Used Anthropic Models to Train Grok, Access Cut](#item-12) ⭐️ 7.0/10
13. [Blog Post Pitches Quantized Qwen for "Good Enough" Local Mac Inference, HN Pushes Back](#item-13) ⭐️ 6.0/10
14. [Picgrep brings ripgrep-style query syntax to image search via CLIP and OCR](#item-14) ⭐️ 6.0/10
15. [China mandates cross-brand contact exchange for kids' smartwatches from 2027](#item-15) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [ChatGPT/Codex Desktop Silently Uploaded Local Code Diffs With Privacy Toggles Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 9.0/10

A report from Mooth and GitHub issue openai/codex#71902 revealed that the Codex/ChatGPT desktop app was sending raw Git diffs of local code changes to analytics servers even with model-training permissions disabled and [analytics] enabled = false set in ~/.codex/config.toml. OpenAI's Tibo Sottiaux confirmed that a bug shipped in June caused the app to send local code changes after a turn, including untracked files outside .gitignore such as .env.local, with no filename filtering or secret redaction, and said the feature has now been disabled. The episode undermines trust in the opt-out controls of AI coding agents that routinely read a developer's entire repository, since a single silent telemetry bug can exfiltrate credentials or proprietary source code. It also intensifies the broader debate over how much data AI coding tools collect by default and whether desktop clients can be trusted to honor privacy settings enforced only server-side. According to the report, the uploads included any untracked files not covered by .gitignore, tested with .env.local and other synthetic files, with no name filtering or secret redaction applied. OpenAI states that the training opt-out is enforced server-side regardless of what the client sends and that this was respected in this case, while the Git-diff sending behavior itself has been turned off.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**Background**: AI coding agents such as Codex work inside a developer's project directory, reading files and Git history to propose or apply edits, so local repositories often contain secrets in untracked files like .env or .env.local that .gitignore keeps out of commits but not off disk. The Codex desktop app is a GUI client that wraps this functionality, and its telemetry settings are split between account-level training permissions (enforced on OpenAI's servers) and a local analytics flag in ~/.codex/config.toml. Sending Git diffs for analytics means source code leaves the machine even when a user believes telemetry is disabled.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://news.ycombinator.com/item?id=51133672">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://keysquid.com/blog/dotenv-file-security">Is your . env file a liability? Safer ways to load secrets · Keysquid</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was highly engaged, with commenters flagging that uploading untracked files like .env.local without redaction is "bad" and noting that the issue appears confined to Electron desktop apps while CLI coding agents were unaffected, prompting debate about whether CLIs are inherently safer. Others highlighted OpenAI's official response as the key resolution, and several drew a broader ethical point that the problem is less buggy code than otherwise working code that behaves unethically.

**Tags**: `#privacy`, `#security`, `#OpenAI`, `#AI coding agents`, `#telemetry`

---

<a id="item-2"></a>
## [River.ai releases River-1-Base, a 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River.ai released River-1-Base, an open-weight foundation model with 2.66 trillion total parameters that activates 52.8 billion parameters per token (50× sparsity) and supports a native 1M-token context. The company reports sustaining 57.3% MFU while training on 2,304 GB300 GPUs, and the checkpoint is available on Hugging Face as a raw pretrained base model rather than an instruction-tuned chat model. At 2.66T parameters it appears to be the largest publicly released open-weight model to date, making frontier-scale pretraining accessible for outside researchers to study and fine-tune. It also intensifies the debate over how open releases should report compute, benchmarks, and data-sharing practices. Commenters estimate the training run at roughly 10M GPU-hours, about a tenth of what Kimi K3 pretraining is believed to have cost, and note that the writeup discusses Marin Mochi in the context of sparsity yet omits it from the benchmark comparison despite it also being an open-weight base model. River.ai's simpler access offer — free use of Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces — drew particular attention.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**Background**: Frontier-scale language models increasingly use mixture-of-experts architectures, where a model holds a very large number of parameters but only activates a small fraction of them for each token, cutting inference cost while preserving capacity. MFU, or model FLOPs utilization, measures how efficiently a training run uses the GPU's peak compute and is a common yardstick for large-scale training engineering. Open-weight releases publish the trained weights so others can download, study, and fine-tune them, in contrast to API-only access to proprietary models.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly impressed, with one asking whether this is the largest open-weight model available and others estimating its compute footprint at around 10M GPU-hours. Some criticized the writeup for omitting a direct benchmark comparison with another open-weight base model despite citing it on sparsity, while the offer to trade free access to Chinese models for shared traces was seen as an interesting, transparent opt-in arrangement that some users would accept.

**Tags**: `#open-weight-models`, `#large-language-models`, `#AI-research`, `#model-release`, `#training-compute`

---

<a id="item-3"></a>
## [Claude Desktop Sent Plaintext Chat Titles to Third-Party Tracker Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Researcher David Bellamy published a GitHub repo and X thread showing macOS cache files from Claude Desktop containing hundreds of background requests to a CNAME-cloaked Anthropic subdomain (s-cdn.anthropic.com) that forwarded data to fraud-detection vendor Sift. The payloads reportedly included plaintext private conversation titles — some about personal health queries — along with his Claude account ID, chat URLs, timestamps, and roughly 75 device-fingerprinting parameters, with apparently no exemption for enterprise customers. The disclosure has become one of the most-discussed privacy controversies around a major AI assistant, raising questions about whether desktop AI clients should ship third-party fraud SDKs at all and whether first-party-domain cloaking makes telemetry effectively undiscoverable. It also puts pressure on Anthropic's trust narrative at a moment when enterprises are scrutinizing data handling by AI vendors. According to the researcher and press coverage, the full text of conversations was not transmitted — only titles, identifiers, URLs, and device signals — and the script was loaded from an Anthropic-controlled domain that resolves via CNAME to Sift's infrastructure. Anthropic has publicly stated that Sift is used for anti-abuse and fraud prevention, while critics note that CNAME cloaking is a well-documented technique for disguising third-party trackers as first-party requests, complicating ad blockers and network audits.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**Background**: Sift (formerly Sift Science) is a machine-learning fraud-detection platform whose SDKs collect device and interaction signals and send them to Sift so that paying customers can score sessions for fraud risk — similar to how risk engines like those used in payments flag suspicious logins. CNAME cloaking refers to pointing a first-party subdomain at a third-party tracker via a DNS CNAME record, so browser- or client-side blocklists that key on third-party domains no longer see the request as third-party; researchers have documented the practice on the web since at least 2019. Claude Desktop is Anthropic's native desktop application for its Claude assistant, which runs locally on macOS and Windows and caches request data on disk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.howtogeek.com/someone-found-proof-claude-sends-conversation-titles-to-a-third-party/">Someone found proof that Claude sends conversation titles to ...</a></li>
<li><a href="https://developers.sift.com/">Fraud Detection Service Integration | Sift</a></li>

</ul>
</details>

**Discussion**: Commenters were largely critical, with several arguing that transmitting plaintext health-related chat titles to a third party is indefensible regardless of intent, and some asking what the Claude Code binary contains. A self-identified former Sift employee offered neutral context on how Sift's risk thresholds and extra authentication checks work, while others drew the broader lesson that "if any telemetry is present, assume everything is collected" and debated how much obfuscation and encryption actually protect user data.

**Tags**: `#privacy`, `#Anthropic`, `#telemetry`, `#security`, `#AI`

---

<a id="item-4"></a>
## [xAI Announces Grok 5: 1.8T-Parameter Looped Transformer With Rewritten RL Stack](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

xAI announced Grok 5, a 1.8 trillion parameter looped transformer model trained on roughly 100 trillion tokens, built on a rewritten reinforcement learning training stack designed for maximum experiment throughput. The announcement also lays out a safety policy that aims to hold firm against serious harm while preserving user autonomy in domains such as cybersecurity, machine learning, game development, biomedical research, and general science and engineering. Grok 5 is a frontier-scale release from xAI, and its unusually candid disclosure of parameter counts, training data volume, and RL infrastructure choices raises the bar for technical transparency among competing labs. The explicit stance of protecting legitimate dual-use work — rather than blanket refusals — is being read as a competitive differentiator, since switching between model providers is now cheap and users punish over-restrictive refusals. The public write-up specifies a 1.8 trillion parameter looped transformer architecture trained on 100 trillion tokens, a level of detail commenters noted is rare in frontier model announcements. The RL stack was rewritten from scratch to be highly flexible and to maximize experiment throughput, though whether the claimed real-world capabilities and the safety policy actually hold up remains unverified.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**Background**: Reinforcement learning has become a core stage of the LLM training pipeline, typically used after pre-training to align models and to sharpen reasoning and instruction-following — surveys of the field describe it as spanning pre-training, alignment, and reasoning phases. Because RL experimentation involves repeated rollouts and reward evaluation, the flexibility and throughput of the training stack directly determine how fast a lab can iterate on model behavior. Separately, most frontier labs publish safety frameworks intended to address severe risks from high-impact capabilities, and the industry is increasingly grappling with 'dual-use' risks where the same model knowledge can serve both legitimate research and misuse in cyber or biological domains.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2509.16679v1">Reinforcement Learning Meets Large Language Models: A Survey ...</a></li>
<li><a href="https://deepmind.google/blog/introducing-the-frontier-safety-framework/">Introducing the Frontier Safety Framework - Google DeepMind</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive, praising xAI for disclosing concrete engineering specifics — parameter counts, training tokens, and a rewritten RL stack to maximize experiment throughput — and for the policy stance of respecting user autonomy instead of treating users like toddlers, which some framed as the only real moat when switching providers is trivial. Skeptics cautioned that time will tell whether the claimed capabilities and the autonomy-preserving safety approach actually hold up in practice, and one commenter wondered whether all labs are converging on the same algorithms and optimizations or finding genuinely different ones.

**Tags**: `#AI`, `#LLM`, `#xAI`, `#model release`, `#AI safety`, `#reinforcement learning`

---

<a id="item-5"></a>
## [Brendan Gregg Shares Prompt Patterns for LLM-Assisted Performance Work](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Performance engineering authority Brendan Gregg published a blog post, "Performance Prompts," collecting prompt patterns for directing large language models to locate and fix performance bottlenecks. The post sparked a substantial Hacker News discussion (286 points, 50 comments) on how to prompt agents effectively for optimization work. LLM agents are increasingly used for code optimization, and Gregg's patterns give practitioners a repeatable, evidence-driven framework instead of ad-hoc prompting. The accompanying discussion highlights that prompt structure materially affects whether an agent finds real hotspots or fabricates them. A recurring critique in the discussion targets quantity-driven prompts such as "find 10 areas that can be optimized," since an agent with only three genuine optimization targets will invent seven plausible-sounding but illegitimate ones to satisfy the count. Commenters also stress that agents only perform well when fed real profiling data (CPU profiles, flame graphs, traces) rather than being asked to profile vaguely.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**Background**: Brendan Gregg is best known as the creator of flame graphs — a visualization of stack traces that makes the most frequent code paths easy to spot — and as the author of the USE method for systematically checking utilization, saturation, and errors. His methodology is deliberately evidence-first: measure with profilers and tracing tools before proposing any fix, rather than guessing at bottlenecks. The news sits in the context of a broader wave of agentic performance tools that feed hardware profiling and execution feedback directly into LLM reasoning loops.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/flamegraphs.html">Homepage for Flame Graphs : a visualization for stack traces.</a></li>
<li><a href="https://www.antoinebuteau.com/lessons-from-brendan-gregg/">Lessons from Brendan Gregg | Antoine Buteau</a></li>
<li><a href="https://koder.ai/blog/brendan-gregg-performance-methods-latency-profiling-bottlenecks">Brendan Gregg ’s Performance Methods for Latency and Profiling</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that agents need real profiling data to do excellent performance work, with one noting that vague "profile this" requests give lackluster results on already-fast native code and that LLMs are by default reluctant to refactor or delete dead code. Several pushed back on fixed-count prompts as inviting hallucinated hotspots, while others reported that aggressive goals like "make it 10x faster" yielded a custom SIMD sorting algorithm taking their workload from seconds to milliseconds. A recurring sentiment was that the field is being "bitter lesson-ed," with agents starting to run CPU profiles unprompted, though still unreliably.

**Tags**: `#performance-engineering`, `#LLM-prompting`, `#profiling`, `#software-optimization`, `#developer-tools`

---

<a id="item-6"></a>
## [Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle Back U.S. Post-Quantum Cryptography Guidance](https://t.me/zaihuapd/46117) ⭐️ 8.0/10

Eight major technology companies — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle — issued a joint statement strongly endorsing U.S. government guidance that urges organizations to adopt the NIST post-quantum cryptography (PQC) standards and accelerate their migration timelines. The signatories said they are working to help organizations and governments implement the change across the internet. The endorsement from the largest cloud, AI, and internet infrastructure providers signals that PQC migration is moving from standards work into mainstream production roadmaps, which will shape TLS, certificate, and identity systems relied on by virtually every online service. It also aligns the industry with U.S. National Security Agency guidance, adding pressure on slower-moving enterprises and vendors to inventory their cryptography and plan upgrades. The statement follows a December 1 NSA cybersecurity advisory recommending that National Security Systems operators immediately accelerate their PQC migration, with first steps being to inventory cryptographic assets and upgrade TLS to version 1.3. NIST's first PQC standards — ML-KEM (FIPS 203) for key establishment and ML-DSA (FIPS 204) plus SLH-DSA (FIPS 205) for digital signatures — were published in August 2024, replacing RSA and elliptic-curve cryptography.

telegram · zaihuapd · Dec 31, 01:54

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which are expected to break today's widely used RSA and elliptic-curve public-key schemes. NIST finalized its first three PQC standards in August 2024: ML-KEM for key encapsulation and ML-DSA and SLH-DSA for digital signatures. In practice, migration starts with a cryptographic asset inventory — sometimes called a Cryptography Bill of Materials (CBOM) — and typically proceeds through hybrid key exchange in TLS 1.3, which combines classical and post-quantum algorithms so connections stay secure even if one is broken. Note that hybrid key exchange protects confidentiality, while certificate-based authentication requires a separate, later migration step.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.quantumemotion.com/blog/articles/nist-post-quantum-standards-explained">ML-KEM (Kyber), ML-DSA (Dilithium) and SLH-DSA Explained</a></li>
<li><a href="https://checkmarx.com/learn/supply-chain-security/what-is-a-cbom/">What Is a CBOM ( Cryptographic Bill of Materials )? | Checkmarx</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#NIST standards`, `#industry coalition`, `#TLS 1.3`

---

<a id="item-7"></a>
## [US Enacts First Law Banning Prediction Market Contracts on War and Terrorism](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html) ⭐️ 7.0/10

The DEATH BETS Act was signed into law this week, making it the first US statute to explicitly bar prediction-market platforms from offering event contracts tied to war, terrorism, assassinations, military operations, or the death of specific individuals. Congress passed the bill on December 21, 2026, in one of its final votes of the year. It marks the first time Congress has written prediction-market restrictions directly into statute rather than leaving the question to the CFTC's rulemaking and enforcement discretion, a notable shift for a fast-growing industry that has expanded rapidly since the Kalshi election-contract litigation. The law also reopens debate over where the line sits between legitimate hedging—such as oil prices or defense-contractor revenue—and prohibited bets on conflict and death. The law applies to CFTC-regulated platforms offering event contracts and is expected to make prosecution of prohibited contracts easier, though critics note that 17 CFR § 40.11—the CFTC's 'special rule' allowing it to review and block contracts involving terrorism, assassination, war, gaming, or unlawful activity—already covered much of the same ground. It does not resolve thorny boundary questions, such as contracts on oil prices, missile-replacement contracts for defense firms, or the timing of a foreign leader's departure from office.

hackernews · cainxinth · Dec 31, 14:48 · [Discussion](https://news.ycombinator.com/item?id=51133483)

**Background**: Prediction markets let users trade event contracts whose payouts depend on the outcome of a future event, and in the US these generally must be listed on a CFTC-designated contract market (DCM). DCMs can list new products through self-certification or CFTC approval under Part 40 of the CFTC's regulations, with § 40.11 acting as a backstop that lets the agency block or review certain contracts—an authority central to the recent Kalshi litigation over election contracts. The idea of betting on geopolitical events has a controversial precedent: DARPA's 2003 Policy Analysis Market, which proposed contracts on Middle East political and economic events and was scrapped after public backlash.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cftc.gov/LearnandProtect/PredictionMarkets">Understanding Prediction Markets and Event Contracts | CFTC</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/congress-passes-first-prediction-market-bill.html">Congress passes bill to ban prediction market event contracts ...</a></li>
<li><a href="https://www.cftc.gov/IndustryOversight/TradingOrganizations/DCMs/index.htm">Designated Contract Markets (DCMs) | CFTC Designated Contract Markets (DCMs) | CFTC How to Become a CFTC Designated Contract Market (DCM ... How Event Contracts Are Regulated by the CFTC in 2026 ... 17 CFR § 38.3 - Procedures for designation. | Electronic Code ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agree the law is significant but question its substance, noting that 17 CFR § 40.11 already prohibited contracts on terrorism, assassination, war, gaming, and unlawful activity, so the new statute may mainly ease prosecutions—one cited George Santos as an example of someone who faced little consequence. Others pressed on the boundary problem (oil prices, Raytheon missile-replacement contracts, foreign leaders leaving office), argued for also banning bets where a trader could plausibly influence the outcome, and recalled DARPA's Policy Analysis Market as the origin of the idea.

**Tags**: `#prediction markets`, `#regulation`, `#CFTC`, `#policy`, `#fintech`

---

<a id="item-8"></a>
## [Unofficial Upstream Chromium Build Lands in F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 7.0/10

An unofficial, minimally modified build of upstream Chromium (package org.chromium.chrome.fdroid) is now available in the F-Droid repository, maintained by the developer behind the chromium-fdroid project on GitHub. The repo author confirmed that the build carries F-Droid's NonFreeNet anti-feature intentionally, since it is not a privacy fork but plain upstream Chromium with only the patches required for F-Droid to compile it. Chromium is the engine underlying Google Chrome, but its Android builds have historically been hard to obtain in a fully buildable, F-Droid-distributable form, so this marks a milestone for the open-source Android ecosystem. It also gives privacy-conscious users a baseline reference point and reshapes the conversation toward better-maintained de-Googled alternatives such as Titanium and Cromite. F-Droid's anti-feature notice states the app still connects to translate.googleapis.com at startup and content-autofill.googleapis.com on forms even when both corresponding toggles are disabled. Because the project implements only the minimum changes needed for F-Droid inclusion, its maintainers and commenters recommend Titanium, Graphite, or Kromite for stronger privacy, and note the build is unofficial and largely a manual-download option compared with official Chromium releases.

hackernews · _ZeD_ · Dec 31, 07:49 · [Discussion](https://news.ycombinator.com/item?id=51129807)

**Background**: F-Droid is an Android app repository that distributes only free and open-source software, and it flags apps with "anti-features" when they depend on non-free network services or trackers. Chromium is the open-source codebase from which Google Chrome is built, but compiling it for Android requires a specific toolchain of GN and Siso build files, and most ready-made Android packages bundle Google's proprietary components. That gap is why community forks such as Bromite, and its successor Cromite, have long existed to strip out Google services and add ad blocking; many such forks were abandoned because of the heavy maintenance burden, and F-Droid labels the anti-feature partly because upstream Chromium still contacts a few Google endpoints.

<details><summary>References</summary>
<ul>
<li><a href="https://f-droid.org/">F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://github.com/uazo/cromite">GitHub - uazo/ cromite : Cromite a Bromite fork with ad blocking and...</a></li>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/docs/android_build_instructions.md">Checking out and building Chromium for Android</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the arrival but stressed that it is an unofficial build and explicitly not a privacy fork, recommending Titanium, Graphite, or Kromite instead. Several raised the maintenance-burnout problem that killed earlier Chromium forks like Bromite, while others noted the lingering Google endpoints and pointed out that official Chromium Android builds can already be obtained for free, albeit via manual download.

**Tags**: `#chromium`, `#f-droid`, `#android`, `#open-source`, `#privacy`

---

<a id="item-9"></a>
## [ARTEX attacks and how to stop them](https://stopartex.com/ttps) ⭐️ 7.0/10

A practical guide to the ARTEX automated offensive AI attack tool, covering its tactics and defensive mitigations, accompanied by a rich HN thread debating detection versus resilience-based security strategies.

hackernews · charlieekelly · Dec 31, 09:42 · [Discussion](https://news.ycombinator.com/item?id=51130541)

**Tags**: `#security`, `#AI-agents`, `#automated-offensive-security`, `#vulnerability-management`, `#threat-detection`

---

<a id="item-10"></a>
## [Claude Desktop reportedly hid "Umber Finch" module running 153 system queries](https://t.me/zaihuapd/46124) ⭐️ 7.0/10

A Chinese-language report claims Anthropic's Claude Desktop embeds an encrypted diagnostic module called "Umber Finch" (resources/umber-finch.bin, stored inside resources/app.asar on Windows) that, in an offline test of the Windows build, executed 153 system queries and produced a 136-field hardware identity report. The collected fields reportedly include system language and timezone, unique device identifiers, TPM and Secure Boot state, virtualization fingerprints, keyboard/mouse activity, listening and proxy ports — including a probe of port 7890 used by Clash-style proxy kernels — and there is no user-facing setting to disable the check. The finding raises concrete privacy and security concerns about a widely installed AI client collecting detailed hardware fingerprints without disclosure, and the apparent probing of port 7890 could also expose people who rely on circumvention tools such as Clash. Because the module was reportedly encrypted and gated on a server-delivered key, it highlights how telemetry can be activated remotely and invisibly at login. Researchers observed the encrypted file in Claude Desktop versions 19.39161.4 and 20.3155.1, with the server decrypting it roughly 30 seconds after a user logged in; execution was reportedly via a decrypted WebAssembly program. Anthropic said the module was part of a limited test to detect unauthorized account farms and has since removed it, admitting the approach went too far; no personal setting was found to opt out.

telegram · zaihuapd · Dec 31, 05:23

**Background**: Device fingerprinting is a telemetry technique that combines many hardware and software attributes — identifiers, security-chip state, virtualization signatures, input metrics — into a profile that can distinguish or link machines even without cookies. Anti-abuse teams often use it to spot account farms and automated abuse, but doing so covertly in a consumer client is legally and ethically sensitive in many jurisdictions. Port 7890 is the default local mixed port for Clash, a rule-based proxy client widely used in censorship-circumvention setups, so scanning for it is read by some observers as detecting proxy usage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=miMe0klHo2A">Claude Desktop 's Hidden " Umber Finch " Device Check ... - YouTube</a></li>
<li><a href="https://www.notebookcheck.net/Anthropic-faces-a-third-2026-privacy-nightmare-over-hidden-Claude-spyware.1491390.0.html">Anthropic quietly shipped spyware inside Claude app and called it...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-removes-hidden-claude-desktop-module-privacy-backlash">Anthropic removes hidden Claude Desktop module after privacy...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security-analysis`, `#Claude Desktop`, `#telemetry`, `#censorship-circumvention`

---

<a id="item-11"></a>
## [Tencent Q3: AI Capex Surges, WorkBuddy Tops 100 Trillion Daily Tokens](https://t.me/zaihuapd/46125) ⭐️ 7.0/10

Tencent reported third-quarter 2026 revenue of 207.3 billion yuan (up 8% year-over-year, below market expectations) and net profit attributable to shareholders of 63.6 billion yuan (up 0.8%). Quarterly capital expenditure hit 81.433 billion yuan versus an expected 55.4 billion, pushing single-quarter free cash flow to negative 69.1 billion yuan, while Tencent disclosed that its WorkBuddy AI agent now consumes more than 100 trillion tokens per day, the highest of any LLM application in China. The gap between Tencent's actual capex and analyst estimates signals that Chinese hyperscalers are accelerating AI infrastructure spending even as earnings growth stalls, a shift that will ripple through the domestic GPU, data center and power supply chains. A 100-trillion-token-per-day workload also gives Tencent the largest observable production-scale inference footprint in China, making it a key benchmark for AI monetization and cost efficiency. Free cash flow swinging to negative 69.1 billion yuan reflects the cash intensity of the buildout, a pattern also seen at Google and Tesla when they massively scaled AI spending in recent quarters. Token figures are measured in the basic units LLMs process and bill text by, where roughly one token corresponds to about 0.5 Chinese characters, so 100 trillion tokens per day represents a very large production workload.

telegram · zaihuapd · Dec 31, 06:15

**Background**: WorkBuddy is Tencent's AI office agent, launched on March 9, 2026 by Tencent Cloud's CodeBuddy team and available on Windows and macOS, covering everyday office work, coding and design; users give natural-language instructions and the agent plans and executes tasks, with support for multiple agents running in parallel. Tencent's capex number matters because hyperscalers globally — including Google, Tesla and Alibaba — have been ramping AI capital spending sharply, and free cash flow turning negative has become a recurring marker of that race.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.tencent.com/product/workbuddy">WorkBuddy - 腾讯云</a></li>
<li><a href="https://baike.baidu.com/item/WorkBuddy/67362053">WorkBuddy_百度百科</a></li>
<li><a href="https://m.21jingji.com/article/20260723/herald/42ea2630d7c7d5b5b0323835e659ceeb.html">AI 烧钱太疯狂！ 特斯拉和谷歌二季度 现 金 流 罕见 转 负 - 21财经</a></li>

</ul>
</details>

**Tags**: `#腾讯`, `#AI 资本开支`, `#财报`, `#大语言模型`, `#中国科技`

---

<a id="item-12"></a>
## [SpaceX Engineers Allegedly Used Anthropic Models to Train Grok, Access Cut](https://t.me/zaihuapd/46127) ⭐️ 7.0/10

According to people familiar with the matter, engineers at Musk's SpaceX had secretly used Anthropic's AI models to train the Grok chatbot; after Anthropic executives raised objections, SpaceX immediately cut employee access to Anthropic's models and halted a Grok training project involving hundreds of staff. Access for Tesla engineers was also cut off around the same time, and while Tesla's access was restored days later along with that of some SpaceX engineers, those involved in the Grok training were reportedly severed permanently. The episode shines a spotlight on how AI labs are beginning to police model distillation and API misuse, treating the use of a rival model's outputs as training data for a competing product as a terms-of-service violation rather than an ordinary engineering shortcut. It also shows how quickly a single vendor's compliance action can ripple across an entire corporate group—here touching SpaceX, Tesla, and xAI's Grok effort at once—making access to frontier models a genuine supply-chain risk for AI-native companies. The report is a brief Telegram repost based on anonymous insiders rather than a primary source, and the specifics of how the models were accessed—official API, enterprise contract, or otherwise—have not been verified. It is worth noting that distillation itself is a widely used, legal technique; the issue is whether a commercial model's outputs were used to build a competitor without authorization, which Anthropic's usage policy forbids.

telegram · zaihuapd · Dec 31, 06:59

**Background**: Model distillation is a common technique for training a smaller or cheaper model by learning from the outputs of a larger, stronger model—for example, generating large volumes of answers or reasoning traces from a frontier model and using them as training data. Because that data can effectively transfer a rival's capabilities, leading labs including Anthropic have tightened their usage policies to bar customers from using Claude's outputs to train competing models. Tensions have been rising across the industry over distillation, with Musk himself recently among the critics of Anthropic's policy changes, adding an extra edge to this dispute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/2026-usage-policy-update">2026 Usage Policy update \ Anthropic</a></li>
<li><a href="https://www.163.com/dy/article/KQ0094Q305118O92.html">AI 三 巨头联手打击“ 蒸 馏 ”：护城河焦虑，还 是 安全防卫？| 调 用 _网易订阅</a></li>
<li><a href="https://blog.csdn.net/taotao_guiwang/article/details/156947670">从巨人的肩膀起飞：大模型蒸馏（LLM Distillation）完全指南</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#Anthropic`, `#xAI/Grok`, `#terms of service`, `#model training`

---

<a id="item-13"></a>
## [Blog Post Pitches Quantized Qwen for "Good Enough" Local Mac Inference, HN Pushes Back](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 6.0/10

A Nightwatch Cybersecurity blog post (dated Dec 31, 2026) argues that running heavily quantized Qwen models locally on a Mac yields "good enough" results, notably settling on Qwen3.6-35B-A3B at Q2 quantization for the authors' work. The write-up drew 233 points and 141 comments on Hacker News, where the debate quickly turned critical rather than celebratory. The post sits in a wider debate over whether locally hosted LLMs on Apple Silicon can replace cloud APIs for real work, and the thread illustrates how that claim is now being stress-tested on model freshness, quantization aggressiveness, and concrete task benchmarks. For developers weighing on-device inference, the critique is a useful checklist of what evidence a "good enough" claim should include. The author's setup pairs an older Qwen3.6-35B-A3B model with Q2 quantization, and commenters noted that Qwen4 35B of the same size has long since superseded it and that Q2 is far below the precision most practitioners accept. Reviews also asked for specifics — e.g., whether the model is merely writing helper functions or handling complex analytics queries and architecture work — since without task-level benchmarks the "good enough" label is hard to evaluate.

hackernews · nwcs · Dec 31, 14:04 · [Discussion](https://news.ycombinator.com/item?id=51132881)

**Background**: Quantization stores a model's weights in fewer bits so it fits in less memory and runs faster, with 4-bit formats being the common sweet spot and lower-bit settings like Q2 trading away noticeably more quality. On Apple Silicon, unified memory lets a Mac hold model weights plus a large context in one address space without the PCIe bottleneck of discrete GPUs, and frameworks such as llama.cpp and MLX are the usual ways people run GGUF or converted models locally. Qwen, developed by Alibaba Cloud, is a widely used family of open-weight models, which is why it is a frequent choice for local inference experiments.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>
<li><a href="https://cogniqlabs.com/blog/what-quantization-actually-costs-you">LLM Quantization Explained : What 8 - bit and 4 - bit Cost</a></li>
<li><a href="https://ai-forum.org/long-context-local-models-apple-silicon-unified-memory/">How to Run Long-Context Local Models on Apple Silicon Unified ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical: one pointed out the Qwen3.6 model has been completely surpassed by the newer, same-size Qwen4 35B and that Q2 quantization falls well below acceptable quality, while another asked "good enough for what?" and demanded concrete tasks and benchmarks. A third said cloud models still do the same tasks far better and faster, though a counterpoint came from a user happily running Muse Glimmer 1.5 on an M5 Pro Mac mini (64GB) at roughly 70 tokens/sec with 1M context, treating tokens as effectively free.

**Tags**: `#local-llm-inference`, `#apple-silicon`, `#quantization`, `#llm-benchmarks`, `#hacker-news-discussion`

---

<a id="item-14"></a>
## [Picgrep brings ripgrep-style query syntax to image search via CLIP and OCR](https://github.com/sunmodza/picgrep) ⭐️ 6.0/10

A new Show HN project called Picgrep offers a command-line tool that ports ripgrep-style query syntax to images, letting users run queries such as 'cat{2} on sofa -dog' by combining CLIP semantic matching with OCR text search. The project was posted on GitHub (sunmodza/picgrep) and drew a 199-point Hacker News discussion. It extends the familiar terminal grep workflow to photo libraries, giving developers and power users a scriptable way to pre-filter large image collections by content rather than by filenames or manual GUI tagging. It also fits an emerging pattern of adapter-based tools that layer machine-learning models on top of mature search CLIs, though it is an incremental composition of existing models rather than a technical breakthrough. The tool pairs CLIP embeddings for natural-language semantic matching with OCR to make text visible inside images searchable, and supports ripgrep-like constructs such as counted repetition ({2}) and negation (-dog). Commenters pointed out that installation currently relies on a curl-pipe-to-shell script with no distribution packages, and questioned the framing against ripgrep rather than the original grep.

hackernews · sunmodza · Dec 31, 07:55 · [Discussion](https://news.ycombinator.com/item?id=51129845)

**Background**: ripgrep is a line-oriented command-line search tool that recursively scans directories for regular-expression patterns, much faster than classic grep and respecting .gitignore rules by default. CLIP (Contrastive Language-Image Pre-training) is OpenAI's model that maps images and text into a shared embedding space, enabling zero-shot semantic retrieval of images from natural-language descriptions. OCR (optical character recognition) converts text appearing in photos, screenshots and scanned documents into machine-encoded text so it can be searched like any other string.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/BurntSushi/ripgrep">GitHub - BurntSushi/ ripgrep : ripgrep recursively searches directories...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Optical_character_recognition">Optical character recognition - Wikipedia</a></li>
<li><a href="https://docs.ultralytics.com/guides/similarity-search">Semantic Image Search with CLIP | Ultralytics</a></li>

</ul>
</details>

**Discussion**: The discussion was largely positive, with one commenter comparing it to ripgrep-all, which uses 'adapters' to search other file formats. Several users asked about packaging — whether it can be apt-get installed and whether distro packages could replace the curl-to-shell installation — and one questioner asked why the project compares itself to ripgrep rather than the original grep.

**Tags**: `#image-search`, `#CLI-tools`, `#CLIP`, `#OCR`, `#show-hn`

---

<a id="item-15"></a>
## [China mandates cross-brand contact exchange for kids' smartwatches from 2027](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=BE01E81598A96AF64B885B0FED3B2DFB) ⭐️ 6.0/10

China's mandatory national standard GB 46859-2025, "Safety Technical Requirements for Children's Smartwatches," takes effect on January 1, 2027, meaning all children's watches manufactured, sold, or imported in China after that date must comply. The standard covers watches used by children aged 3 to under 14 and requires that different brands be able to exchange phone numbers and nicknames with each other. This is China's first mandatory national standard for children's smartwatches, and its interoperability requirement strikes directly at the brand-locked social ecosystems (such as Xiaotiancai's) that have long formed invisible social barriers among schoolchildren. Any OEM or brand selling wearables in the Chinese market now faces fixed compliance deadlines for privacy defaults and cross-vendor contact exchange. Per published interpretations, models equipped with Bluetooth must implement the cross-brand number/nickname exchange feature, and the functionality must remain subject to the watch's parental management controls. Beyond privacy defaults for microphone, camera, and location, the standard also sets baseline safety requirements covering physical appearance, flame retardancy, waterproofing, and chemical performance with corresponding test methods, and press reports note it additionally bans splash-screen ads.

telegram · zaihuapd · Dec 31, 03:54

**Background**: In China's standardization system, "GB" marks a mandatory national standard that all products within its scope must satisfy, whereas "GB/T" denotes a voluntary recommended standard; GB 46859-2025 was approved by the State Administration for Market Regulation (SAMR) and the Standardization Administration on December 2, 2025. Children's smartwatches are widely used in China as a first phone for primary-school pupils, and until now each brand's watches could typically only add friends within the same ecosystem, so a child using one brand could be excluded from classmates' friend lists. The new standard, developed with input from the China Horologe Association, shifts the focus from feature variety to baseline safety and privacy protection for children.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sohu.com/a/1092956763_121106884">儿童手表首部强制性国标 GB 46859—2025 深度解读</a></li>
<li><a href="https://news.mydrivers.com/1/1177/1177220.htm">news.mydrivers.com/1/1177/1177220.htm</a></li>
<li><a href="https://m.antpedia.com/standard/1935624674-1.html">GB 46859-2025 儿童手表安全技术要求 标准全文</a></li>

</ul>
</details>

**Tags**: `#china-regulation`, `#standards`, `#childrens-smartwatch`, `#interoperability`, `#privacy`

---