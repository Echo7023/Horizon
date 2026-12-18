---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 38 items, 20 important content pieces were selected

---

1. [Google Launches Gemini Helium for High-Throughput Workloads](#item-1) ⭐️ 8.0/10
2. [libjpeg-turbo Maintainer Questions Project's Future Amid Burnout](#item-2) ⭐️ 8.0/10
3. [NoModem runs full LTE stack on a $5 ESP32-S3 without modem or SIM](#item-3) ⭐️ 8.0/10
4. [Anthropic Releases Rattle, an Early Research Language for Verification](#item-4) ⭐️ 8.0/10
5. [Hamel Husain Critiques AI Benchmark Validity, Sparking Heated HN Debate](#item-5) ⭐️ 8.0/10
6. [Anna's Archive Goes Dark as Community Plots Preservation](#item-6) ⭐️ 8.0/10
7. [Germany's Bundestag approves mandatory IP address retention by ISPs](#item-7) ⭐️ 8.0/10
8. [Tool Triages Anna's Archive Torrent Swarm Health](#item-8) ⭐️ 7.0/10
9. [OpenAI launches GPT-Live 1.2 with full-duplex video in ChatGPT](#item-9) ⭐️ 7.0/10
10. [UK Tax Agency HMRC Hacked, Never Told 8.5 Million Victims Their Data Was Stolen](#item-10) ⭐️ 7.0/10
11. [Contabo breach raises disputed timeline and customer ID exposure concerns](#item-11) ⭐️ 7.0/10
12. [US Opens National Security Probe of Router Maker TP-Link](#item-12) ⭐️ 7.0/10
13. [LongCat-2.5 Released: 1.6T-Parameter Native Multimodal Model for Long-Horizon Agents](#item-13) ⭐️ 7.0/10
14. [DeepSeek Opens Security Model API With High-Trust Access Requirements](#item-14) ⭐️ 7.0/10
15. [Meet.hn Repost Reignites Debate on How to Run HN Meetups](#item-15) ⭐️ 6.0/10
16. [Open-Source 30 MB Go Alternative to OpenAI's Skydive Computer-Use Agent](#item-16) ⭐️ 6.0/10
17. [NVIDIA Said to Hold Final Say on Large AI Chip Order Allocation](#item-17) ⭐️ 6.0/10
18. [Cryptography Researchers Urge Anthropic, OpenAI to Open Frontier Models for Vulnerability Research](#item-18) ⭐️ 6.0/10
19. [Nvidia Tells Cloud Partners to Vet Downstream Customers for Export Violations](#item-19) ⭐️ 6.0/10
20. [Kimi to Launch First Flash Model, Adapted for Domestic Chips Like T-Head](#item-20) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Google Launches Gemini Helium for High-Throughput Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google announced Gemini Helium, a new Gemini model built for high-volume coding, document analysis, mixed-length video processing, complex multi-step tasks and parallel subagent workflows. At the default thinking level it matches the top intelligence score of Gemini Hydrogen while using more than 40% fewer output tokens, and it is available starting today in the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, and for Google AI Pro and Ultra subscribers. The release targets the cost-sensitive, latency-sensitive end of the market — high-volume agentic and multi-step workloads — where Google can now claim equal intelligence to its flagship at a lower token budget, directly competing with Claude and other providers on throughput economics. For developers building subagent pipelines or heavy batch processing, cheaper and faster output tokens can materially change per-task economics at scale. Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens, supports a 1 million token context window, and Google expects a 20% to 30% cost reduction in medium thinking mode on its internal real-time coding tests. Google also emphasizes strengthened safety safeguards across developer, enterprise and consumer surfaces, and the model reportedly outperforms Gemini Hydrogen across configurable thinking levels while using fewer output tokens.

hackernews · _hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**Background**: Gemini is Google's family of large language models that powers its Gemini chatbot and virtual assistant, succeeding LaMDA and PaLM 2; the family was first announced in December 2023 with tiers such as Gemini Pro, Deep Think, Flash and Flash Lite. Google has since repeatedly reshuffled its model naming scheme, and this latest generation uses element-like names such as Hydrogen and Helium rather than the earlier Pro/Flash split. Helium specifically replaces the speed-oriented role previously filled by Flash-tier models, which is why its positioning stresses token efficiency and cost rather than raw peak capability.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-helium/">Gemini Helium - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Discussion**: Commenters broadly praised Helium's speed/intelligence tradeoff, with one team reporting that on its KradleBench multi-agent, long-horizon Minecraft benchmark Helium was the best-performing Google model and well suited to latency-sensitive work. The dominant complaint, however, was Google's cryptic model naming and brand perception, which commenters said makes it hard to mentally compare Google models against rivals; several also drew comparisons to Claude and Cursor, with one noting Gemini's lead in desktop experience is narrowing.

**Tags**: `#AI`, `#LLM`, `#Google Gemini`, `#model release`, `#naming/branding`

---

<a id="item-2"></a>
## [libjpeg-turbo Maintainer Questions Project's Future Amid Burnout](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

In GitHub Discussion #959, the longtime maintainer of libjpeg-turbo published a candid writeup warning that the project's future is uncertain due to a lack of corporate sponsorship and his own burnout, and asking the companies that depend on the library to decide whether his 17 years of experience with the codebase is worth anything to them. The post lays out several possible paths forward, including stepping away, which set off a wide-ranging debate on Hacker News about how critical open-source infrastructure gets funded. libjpeg-turbo is embedded in an enormous number of systems — browsers, Linux distributions, image tooling, mobile and embedded platforms — yet is maintained by a very small team with essentially no dedicated funding, making it a textbook case of the sustainability gap in critical open-source infrastructure. How this plays out could shape the maintenance models other underfunded-but-ubiquitous projects adopt, and directly affects every downstream vendor relying on JPEG decoding. The writeup is framed as a call to action for the companies that benefit commercially from libjpeg-turbo, including a request that browser vendors take security reporting seriously, with the maintainer noting it has been years since he received a security report from browser developers. Commenters pushed back on parts of that account, and the discussion surfaced alternative funding and governance proposals such as a SQLite-style model where the code is free but the test suite, benchmarks, and feature requests are paid, and a 'one-way open source' approach in which external contributors must be vetted before their patches are accepted.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**Background**: libjpeg-turbo is a widely used JPEG image codec that implements the traditional libjpeg API alongside its own TurboJPEG API, using SIMD instruction sets (such as MMX, SSE2, NEON and AltiVec) to substantially accelerate baseline and progressive JPEG compression and decompression. Because it is a drop-in replacement for the original libjpeg, it has become a default dependency across operating systems, browsers, and imaging software. Maintainer burnout and the absence of sustainable funding for such 'invisible' infrastructure are long-running concerns in the open-source community, with organizations like the Eclipse Foundation and various community programs calling for dedicated funding models to keep critical projects secure and maintained.

<details><summary>References</summary>
<ul>
<li><a href="https://www.intel.com/content/www/us/en/developer/articles/community/maintainer-burnout-a-problem-what-are-we-to-do.html">Maintainer Burnout is a Problem. So, What Are We Going to Do ...</a></li>
<li><a href="https://opensource.guide/maintaining-balance-for-open-source-maintainers/">Maintaining Balance for Open Source Maintainers</a></li>
<li><a href="https://opensource.com/article/21/7/burnout-open-source">Dealing with burnout in open source | Opensource.com Maintaining Balance for Open Source Maintainers Open Source Maintainer Burnout: How to Avoid It | ossium Blog Open Source Maintainer Fatigue: The Silent Crisis Threatening ... Maintainer Burnout in Open Source: The Hidden Crisis Handling Burnout and Career Planning | Resources | Open ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (about 97 comments) is broadly sympathetic to the maintainer but not uncritically so: one commenter disputed the claim that browser developers no longer file security reports, describing a 2024 report whose fix landed only after the author rewrote it and took credit, while another urged choosing the 'let the forks compete' option early rather than running oneself into burnout. Several participants floated structural fixes — vetting contributors before accepting patches in a 'one-way open source' model, or hiding test suites and benchmarks behind sponsorship — and one commenter argued that the value of maintainer expertise simply cannot be measured through donations, noting that multibillion-dollar companies depend on the code.

**Tags**: `#open-source`, `#libjpeg-turbo`, `#maintainer-burnout`, `#software-sustainability`, `#security`

---

<a id="item-3"></a>
## [NoModem runs full LTE stack on a $5 ESP32-S3 without modem or SIM](https://github.com/jonathanmuller/NoModem) ⭐️ 8.0/10

Developer Jonathan Muller has open-sourced NoModem, an AGPL-3.0 firmware project that turns a $5 ESP32-S3's integrated Wi-Fi radio into a software-defined LTE modem with a SoftSIM and real IP, UDP and TCP sockets. The project requires no modem chip, physical SIM card or extra radio hardware, and includes a receive-only cell scanner. This is a striking proof that a full cellular protocol stack and much of the signal processing can run on a commodity microcontroller, potentially lowering the cost and complexity of cellular IoT hardware. It also highlights that cheap, firmware-defined cellular access could undermine assumptions about air-gapped networks unless they are physically shielded. The implementation uses the ESP32-S3's two 240 MHz cores and 512 KB of internal RAM, and any ESP32-S3 board with at least 4 MB flash should work, though modules with octal flash may require a different flash mode in menuconfig. The project is licensed AGPL-3.0, and commenters stress that transmitting LTE requires a proper lab/test network and raises legal and regulatory questions.

hackernews · goodburb · Dec 18, 05:40 · [Discussion](https://news.ycombinator.com/item?id=50947421)

**Background**: In a conventional phone, LTE is handled by a dedicated modem/baseband chip, and the SIM/USIM supplies the credentials used to authenticate to the carrier network. A SoftSIM moves that SIM authentication into software, removing the physical card. NoModem instead runs the LTE stack in firmware on an ESP32-S3, a low-cost dual-core Wi-Fi/Bluetooth microcontroller, repurposing its integrated radio; testing such a stack normally requires a lab setup with programmable radios such as an SDR.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AUHcAwgx2HaCayWjgAGB6WOEgZ909icoW2ECmLRXgDd6yvhvZctVkJ6qbuJNBq9RC3-mW8oRLm4YAijbDudMTKlQwTynWcvuClusagttXuqn0qM6ydisISLUsYHzI2iLq-5mXlIQriDShW8c6-rrIOSXH5_WdUKrb-NAouQ-VA7PYJ1jI2MUHwHFeTaNPlxUpAFFOyadmoudfn4A">GitHub - jonathanmuller/NoModem: LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi radio becomes a software-defined LTE phone with a SoftSIM, real IP, UDP and TCP sockets. Includes a receive-only cell scanner. · GitHub</a></li>
<li><a href="/go/v1/AUHcAwgx2HaCayWjgAGB6WOEgZ909icoW2ECmLRXgXuxZGDsp49I698A7Cl-lr7WpR6FaTo0TN43eNXKMtu5qqlVA_xDtZA1_9o3uB3-UPkRMUlhQdlDorFCp8vWQcSft5n4gSM3LNVUq4iJRieiifiLeTHPPDdMfS16yqlydsbhFux43L_QmOO3ntIN0NzbrU_y_QAhZocbITS9M_AsF3FLxKBB3BQ17j0riOrUg93EK4NjCjuMexhIaRes1eZtEi5KZqZVdtgA">NoModem runs full 4G LTE stack on $5 ESP32-S3 with no modem or SIM | MLQ.ai</a></li>

</ul>
</details>

**Discussion**: The discussion is broadly impressed by the technical feat but sharply focused on security and legality: one commenter warns that air-gapped networks are not safe from a determined attacker with a USB stick unless they sit inside a Faraday cage, while others question production legality, the cost of LTE lab equipment, and the disruptive 2-second packet latency. Additional points include using passive cell scanning for rough location estimates and concerns about SoftSIM/eSIM dumping and random IMEI numbers.

**Tags**: `#embedded systems`, `#LTE`, `#ESP32`, `#SDR`, `#security`

---

<a id="item-4"></a>
## [Anthropic Releases Rattle, an Early Research Language for Verification](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic published Rattle on GitHub as an early research artifact — a programming language and compiler centered on verification and refinement reasoning. The release was authored by Ben Driscoll, Rohan Yadav, and a third researcher (sujayakar on Hacker News), who described it as a way to share ideas and gather feedback rather than a production tool. A major AI lab shipping a verification-oriented language signals growing interest in making machine-generated code provably correct rather than merely plausible. The release also prompted visible ecosystem activity, including a competing language announcement in the same discussion thread. The project is explicitly labeled an early research artifact, and the authors are recruiting by email, so it should be read as a vehicle for ideas rather than a stable toolchain. Critics noted that the documentation behind the refinement theorem reaches a stack of one-off examples of unsupported cases rather than stating the fairness assumptions (e.g., strong vs. weak fairness) it relies on.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**Background**: Rattle sits in the tradition of refinement typing, where a type is enriched with a logical predicate that any value of that type must satisfy, allowing properties to be checked at compile time. Related work on compiler correctness, such as the CompCert verified C compiler, establishes guarantees either for all inputs or per compilation unit, so any claim of a "refinement theorem" is only as strong as the explicit assumptions and semantics it rests on. Because Rattle is published as a research artifact, reviewers are scrutinizing exactly those assumptions before judging how broadly its verification results apply.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Refinement_type">Refinement type - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2010.07763">[2010.07763] Refinement Types: A Tutorial - arXiv.org Refinement Types: : A Tutorial: Foundations and Trends in ... Refinement (computing) - Wikipedia Refinement Types: A Tutorial | Foundations and Trends in ... Explicit Refinement Types | Proceedings of the ACM on ... Explicit Refinement Types - University of Cambridge</a></li>
<li><a href="https://en.wikipedia.org/wiki/Compiler_correctness">Compiler correctness - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The thread drew heavy engagement (434 points, 309 comments) with the authors participating directly and inviting questions. Skeptics raised concrete objections that the fairness assumptions behind the refinement theorem are underspecified, while Ian Duncan took the moment to announce a competing prerelease language, Cinch, which leans more heavily on functional programming. Several commenters said they had built or were building their own contract-based, compile-time-verified languages, and one proposed "human understanding" as a fourth design pillar for new AI-era languages.

**Tags**: `#programming-languages`, `#compilers`, `#formal-verification`, `#type-systems`, `#anthropic`

---

<a id="item-5"></a>
## [Hamel Husain Critiques AI Benchmark Validity, Sparking Heated HN Debate](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

Practitioner Hamel Husain published a blog post titled "Lies, Damned Lies, and AI Benchmarks" arguing that many widely cited AI benchmarks are unreliable and lack construct validity. The post was amplified by a Hacker News thread reaching 419 points and 162 comments, where readers added concrete heuristics for spotting junk benchmarks. Benchmark leaderboard scores heavily influence how enterprises and developers pick models and how labs market new releases, so flawed benchmarks can lead to misallocated budgets and poor model-selection decisions. The discussion offers immediately actionable screening methods — such as computing signal-to-noise ratio from per-run data and matching models to the specific capabilities a task requires — that teams can apply without waiting for better benchmarks. Commenters highlighted why good coding benchmarks are hard to build: if tests are visible, models will simply write code that trivially passes them, but if tests are hidden, the score degrades into measuring how well a model guesses what is being tested, and otherwise-correct solutions can fail on incidental return-value mismatches. One commenter (seizethecheese) proposed estimating noise from score variance of the same model on the same question and signal from differences across models and questions, computing an SNR where per-run data is published.

hackernews · matt_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**Background**: Construct validity is a standard measurement-quality concept describing how well a test measures the concept it was designed to evaluate; critics argue that many AI benchmarks never check for this, e.g. by re-running the same problem to see whether the answer changes or asking the model to explain its reasoning. Signal-to-noise ratio (SNR) has been proposed as a quantitative alternative: a 2025 Ai2 paper, "Signal and Noise: A Framework for Reducing Uncertainty in Language Model Evaluation," showed that benchmarks with higher SNR yield more reliable decisions at small scale and lower scaling-law prediction error. Rather than relying on absolute leaderboard positions, practitioners increasingly match model capabilities to specific task types such as code generation, multimodal work, or research summarization.

<details><summary>References</summary>
<ul>
<li><a href="https://julianwhatley.com/posts/are-ai-benchmarks-measuring-anything">Are AI Benchmarks Measuring Anything? | Julian Whatley</a></li>
<li><a href="https://www.scribbr.com/methodology/construct-validity/">Construct Validity | Definition, Types, & Examples</a></li>
<li><a href="https://www.youtube.com/watch?v=gbdjXgmpkbA">Raising the Bar: Assessing the Quality of AI Benchmarks ... - YouTube</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment is agreement that current benchmarks are close to useless: one commenter argued frontier models are now so "jagged" — each excelling in different domains like coding, multimodal/CAD work, or research assistance — that practitioners must test models empirically on their own tasks rather than trust aggregate scores. Others focused on methodology, describing how easily benchmarks are gamed and proposing SNR-based screening, while one commenter framed AI as a "pseudo-experimental science" still at the pre-engineering craft stage, arguing that rigor must come from careful control of variables rather than more theory.

**Tags**: `#AI benchmarks`, `#LLM evaluation`, `#model evaluation`, `#benchmark validity`, `#Hacker News discussion`

---

<a id="item-6"></a>
## [Anna's Archive Goes Dark as Community Plots Preservation](https://murugappan.com/long-live-annas-archive/) ⭐️ 8.0/10

Anna's Archive, the open-source search engine that indexed pirated books and papers from Z-Library, Sci-Hub, and Library Genesis, has gone offline after its operators were locked out of their servers in what appears to be an enforcement action. The volunteer team reported it is unharmed but unable to continue operations without server or data access, calling this "likely the end" of the project. The shutdown removes the most convenient single entry point to a vast corpus of shadow-library content, affecting researchers, students, and readers who relied on it for otherwise paywalled material. It also puts the spotlight on digital preservation strategy, since centralized search layers can be seized even when the underlying files survive on torrents. The site itself states the team lost access due to an apparent enforcement action rather than a voluntary closure, and the archive's torrents are reportedly still in circulation even though locating a specific book within them is currently very difficult. Community members point out that WeLib is still active and claims to host all of Anna's Archive plus its own collection.

hackernews · illo · Dec 18, 13:33 · [Discussion](https://news.ycombinator.com/item?id=50951237)

**Background**: Anna's Archive launched in 2022 shortly after law enforcement efforts shut down Z-Library, and it operated as a search engine aggregating records from Z-Library, Sci-Hub, and Library Genesis. Such "shadow libraries" host copyrighted books and academic papers without permission, and while linking to infringing material has been theorized as a basis for liability, few cases on that theory have been brought. Because the underlying files are often distributed as BitTorrent collections, the data can survive the loss of any single website, though finding and seeding it requires coordination.

<details><summary>References</summary>
<ul>
<li><a href="https://annas-archive.gd/">annas-archive.gd</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely sympathetic and practical: one pointed readers to WeLib as a still-active mirror containing Anna's Archive's full corpus, and another proposed organizing a healthy cohort of volunteer seeders and splitting the very large torrents into smaller pieces so individual books are easier to find. Several shared personal anecdotes, such as downloading dozens of books in the final week, while others noted that the technical means of preservation exist but discovery remains the bottleneck.

**Tags**: `#digital-preservation`, `#shadow-libraries`, `#open-access`, `#copyright`, `#torrents`

---

<a id="item-7"></a>
## [Germany's Bundestag approves mandatory IP address retention by ISPs](https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-ip-adressspeicherung-1245328) ⭐️ 8.0/10

Germany's Bundestag approved a law obliging internet service providers to store IP addresses, port numbers and the associated assignment data for three months, in what is widely described as a slimmed-down relaunch of the country's long-fought "Vorratsdatenspeicherung" (data retention) regime. The Bundestag vote in December 2026 follows a draft bill adopted by the federal government in April 2026. The law reintroduces blanket, suspicion-free data collection in the EU's largest member state despite a decade of Court of Justice of the European Union (CJEU) rulings holding that untargeted mass retention of communications data is disproportionate and unlawful. It affects every internet user in Germany and is almost certain to be challenged before national and EU courts, making it a key test case for the future of data retention across Europe. The retention is narrower than the original 2009-era plans and narrower than UK-style regimes, covering only IP addresses with port numbers and matching assignment data — not the content of communications or full browsing history. The government has argued the technical effort is modest, but critics and industry estimates point to substantial implementation costs and warn that blanket IP retention still constitutes mass surveillance under EU law.

hackernews · ratio53 · Dec 18, 11:30 · [Discussion](https://news.ycombinator.com/item?id=50950000)

**Background**: Data retention ("Vorratsdatenspeicherung") in Germany has been contested for two decades: the EU's Data Retention Directive 2006/24/EC required providers to store traffic and location data, but the CJEU annulled it in April 2014 for exceeding the limits of proportionality, and subsequent CJEU cases have insisted that retention must be targeted and limited to what is strictly necessary for combating serious crime. German implementations were repeatedly struck down or suspended, leaving a legal vacuum that was reignited by a deadly attack in Berlin and pressure to give law enforcement access to IP addresses. IP addresses are the numeric identifiers assigned to a connection at a given time; matching them to a subscriber requires ISPs to keep assignment records.

<details><summary>References</summary>
<ul>
<li><a href="https://de.wikipedia.org/wiki/Vorratsdatenspeicherung">Vorratsdatenspeicherung – Wikipedia</a></li>
<li><a href="https://www.beck-aktuell.de/heute-im-recht/rechtspolitik-gesetzgebung/gesetz-vorratsdatenspeicherung-bundestag-pflicht-speicherung-ip-adressen-2026-12-18">Vorratsdatenspeicherung 2.0 beschlossen</a></li>
<li><a href="https://curia.europa.eu/jcms/jcms/P_125951/">Court of Justice of the European Union PRESS RELEASE No 54/14</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly critical, with one noting that the near-total absence of media coverage contrasts sharply with the mass outcry when a similar law was proposed in 2009. A privacy-focused commenter predicted the law is a strong candidate for annulment under settled CJEU case law requiring targeted rather than blanket retention, while others argued the vote exposes clear differences between German political parties and compared the measure favorably to the UK's much broader browsing-history collection.

**Tags**: `#privacy`, `#data-retention`, `#germany`, `#surveillance`, `#internet-policy`

---

<a id="item-8"></a>
## [Tool Triages Anna's Archive Torrent Swarm Health](https://project-elyx.github.io/ATor/) ⭐️ 7.0/10

A new site called ATor (Anna's Archive Torrent Swarm Triage) classifies torrents in Anna's Archive's swarm as alive, dead, or partially seeded. The project, posted to Hacker News, drew 573 points and 189 comments. It gives preservationists and seeders a practical way to see which parts of the shadow library's BitTorrent archive are actually retrievable, highlighting how fragile unseeded content is. The discussion also surfaces broader questions about seeding incentives and alternative distributed storage designs. The triage buckets torrents into alive, dead, or partially seeded states based on swarm availability. Commenters note that a 'dead' label can be misleading because an unseeded torrent may still be 99% available, and some questioned why many dead packages carry 2026 dates, asking whether those reflect upload time or torrent creation time.

hackernews · rendx · Dec 18, 18:06 · [Discussion](https://news.ycombinator.com/item?id=50955002)

**Background**: Anna's Archive is a search engine and preservation project launched in 2022 that indexes records from shadow libraries such as Z-Library, Sci-Hub, and Library Genesis, with stated goals of backing up all knowledge and culture and making it accessible. BitTorrent swarms distribute files peer-to-peer, and 'seeding' means keeping a complete copy available to others; if no one seeds a torrent, it can become effectively unretrievable even if fragments exist on other peers' disks.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna ' s Archive - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/faq">Frequently Asked Questions (FAQ) - Anna ’ s Archive</a></li>
<li><a href="https://www.comparitech.com/blog/vpn-privacy/what-is-seeding-in-torrenting/">What does seeding mean in torrenting? - Comparitech</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the tool but pushed back on calling torrents 'dead,' urging terms like 'partially available' or 'unseeded' since some torrents remain nearly complete. Others shared seeding stories, suggested cheap seedbox deals, questioned torrent dates and provenance, and asked whether a P2P distributed filesystem that lets contributors donate storage without choosing which blocks they host would preserve niche items better.

**Tags**: `#torrents`, `#digital-preservation`, `#P2P`, `#Anna's Archive`, `#file-sharing`

---

<a id="item-9"></a>
## [OpenAI launches GPT-Live 1.2 with full-duplex video in ChatGPT](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI introduced GPT-Live 1.2, adding full-duplex video to its real-time conversational model line so ChatGPT can listen, speak, and see simultaneously, including live camera input and phone screen sharing on iOS and Android. Plus, Pro, Business, and Enterprise users get the model by default while Free and Go users default to a GPT-Live-1.2 Quip variant, and developers can access the model plus video capabilities through the API. The launch extends OpenAI's real-time voice stack into a genuinely multimodal streaming agent, a capability that matters for hands-free assistants, live coaching, and gaming companions. It also puts OpenAI in direct feature competition with Google's Gemini Live, which has offered voice-plus-video live mode for over a year, and pushes full-duplex real-time interaction into the mainstream consumer app and API. ChatGPT gains 15 new voices, bringing the total to 41, and video plus screen sharing is initially limited to the iOS and Android apps rather than desktop. The model can proactively chime in during ongoing activity — OpenAI's example is reacting the instant a yoga pose's form starts to waver — which reflects the continuous, non-turn-based nature of the interaction.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**Background**: In communications, "full-duplex" means both parties can send and receive at the same time, as in a phone call, whereas "half-duplex" forces one side to wait while the other transmits. Applied to conversational AI, full-duplex models listen, see, think, and speak on one continuous timeline, so users can backchannel or interrupt instead of waiting for their turn. Google shipped a comparable model, Gemini Live Duplex 1, which streams roughly 1 FPS of camera or screen video alongside continuous audio.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT-Live-1.2 with full - duplex video | OpenAI</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://openrouter.ai/google/gemini-live-duplex-1">Gemini Live Duplex 1 - API Pricing & Providers | OpenRouter</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely skeptical: several noted that Gemini Live has had voice-and-video live mode for over a year, others reported a perceived regression in the naturalness of OpenAI's audio models despite earlier versions being less capable, and some said OpenAI's product positioning is unclear — one asking who the model is for and what problem it solves. A more enthusiastic camp described wiring GPT-Live 1.2 into a PS5 MCP setup as a genuine gaming companion that receives the full h264 stream and can act on it.

**Tags**: `#OpenAI`, `#real-time video`, `#multimodal AI`, `#voice agents`, `#product launch`

---

<a id="item-10"></a>
## [UK Tax Agency HMRC Hacked, Never Told 8.5 Million Victims Their Data Was Stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

The UK's tax and customs authority, HMRC, was hacked and never notified the 8.5 million people whose contact metadata — callers' names, addresses, and the dates and times they contacted the agency — was stolen. The decision not to disclose was justified on grounds that the data was "low sensitivity" and that alerting victims could cause them "distress", a rationale that has drawn sharp criticism. It raises hard questions about government accountability and whether agencies can quietly decide for citizens that stolen personal data is not worth worrying about. Because names, addresses and contact timestamps are exactly what scammers need to convincingly impersonate a tax authority, the case could pressure the ICO and other regulators to tighten how breach notification duties are applied. The exposed data was contact metadata rather than financial records, but it covered 8.5 million people and included the timing of their interactions with HMRC, which is valuable for targeted social engineering. The non-disclosure turned on how "low sensitivity" and victim "distress" were weighed against the duty to inform, and the enforcement action behind the story is an ICO reprimand.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**Background**: HMRC is the UK body that collects taxes and administers benefits, so it holds records on tens of millions of people, and it is therefore a prime target for impersonation scams. Under UK GDPR, organisations must report qualifying breaches to the supervisory authority (the ICO) within 72 hours of becoming aware of them, and must inform affected individuals without undue delay when the breach is likely to result in a high risk to their rights and freedoms. That "high risk" threshold is why the classification of leaked data as low or high sensitivity determines whether millions of people ever hear about a breach. Contact metadata is often treated as lower risk in isolation, but security practitioners point out it is precisely the raw material for convincing phishing and vishing attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zdnet.com/article/gdpr-an-executive-guide-to-what-you-need-to-know/">What is GDPR ? Everything you need to know about the new... - ZDNET</a></li>
<li><a href="https://paulitsch.law/en/cyberattack-ransomware-legal-advice/">Cyberattack & Ransomware: GDPR Reporting | Paulitsch Law</a></li>
<li><a href="https://sprinto.com/gdpr/requirements/">GDPR Requirements : 10 Key Obligations for 2026</a></li>

</ul>
</details>

**Discussion**: Commenters broadly rejected the "low sensitivity" framing, arguing that names, addresses and contact timestamps are ideal metadata for scams impersonating HMRC and that the agency appeared to be judging value to itself rather than value to a criminal. Others asked whether the full text of the ICO reprimand is publicly available and contrasted HMRC's posture with the Canada Revenue Agency, which enforces deliberately annoying logins and optional two-factor authentication (app plus SMS) and tightened up after a 2020 breach.

**Tags**: `#security`, `#privacy`, `#data-breach`, `#government`, `#incident-response`

---

<a id="item-11"></a>
## [Contabo breach raises disputed timeline and customer ID exposure concerns](https://chalmovsky.com/posts/contabo) ⭐️ 7.0/10

A blog post (with a 292-point Hacker News thread) analyzes a Contabo security breach in which the budget VPS and hosting provider disclosed an unauthorized access to its systems that was detected on Saturday, November 14 and subsequently stopped. The post challenges the company's handling of the incident, including a claim of roughly 33 days of silence after the breach, while commenters push back with a copy of a customer notification email dated November 17. Contabo is a widely used low-cost host for hobby projects and small workloads, so a breach there tests how much trust small operators and businesses can place in budget infrastructure providers. The discussion highlights a real supply-chain exposure: customers who were asked to email copies of their government-issued ID to buy a VPS may now have that data in the hands of an attacker. Contabo's VPS lineup consists of KVM-based virtual servers with shared vCPU cores and fixed RAM allocations, sold across Core, Performance and Storage plan families — a pricing model that leans on aggressive oversubscription, which commenters say makes noisy-neighbor behavior a routine gamble. The company's notice states that operations continue as usual and that the access was stopped, but the exact scope and impact of the intrusion remain under investigation.

hackernews · chalmovsky · Dec 18, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50951711)

**Background**: Contabo is a German hosting provider known for selling unusually cheap virtual private servers (VPS) in US and European data centers. Its VPS products are KVM-based virtual machines with shared vCPU cores and fixed RAM allocations, split into Core, Performance and Storage families that share the same platform and features. Because budget VPS pricing depends on packing many customers onto the same hardware, such providers are a common choice for hobby sites, game servers and small side projects — which also means a single compromise can reach a large number of small operators at once.

<details><summary>References</summary>
<ul>
<li><a href="https://contabo.com/en-us/vps/">The Best Value Cloud VPS On Earth - contabo.com</a></li>
<li><a href="https://docs.contabo.com/docs/servers-hosting/vps/">VPS | Contabo Product Documentation</a></li>
<li><a href="https://contabo.com/en-us/vps-usa/">VPS USA: Hosting in US Data Centers | Contabo</a></li>

</ul>
</details>

**Discussion**: Commenters split between dismissing Contabo as cheap-for-a-reason and expressing genuine concern: one user corroborated the timeline with a November 17 notification email, contradicting the "no communication" claim, while another said Contabo asked for a government ID by email when buying a VPS and never received it. Others noted that heavy oversubscription makes performance a lottery, and questioned whether businesses can rely on a provider where data could be deleted maliciously.

**Tags**: `#security-breach`, `#hosting`, `#vps`, `#incident-response`, `#supply-chain-security`

---

<a id="item-12"></a>
## [US Opens National Security Probe of Router Maker TP-Link](https://t.me/zaihuapd/45862) ⭐️ 7.0/10

US authorities are assessing national security risks posed by router maker TP-Link, which holds roughly 65% of the US home and small-business router market and is a top-selling brand on Amazon. According to a Wall Street Journal report, Washington is weighing a possible ban on TP-Link routers in US homes and government institutions. A ban would hit the single largest supplier of US consumer networking gear, potentially disrupting availability and prices for millions of households while forcing federal agencies to replace deployed equipment. It also signals that US-China technology decoupling is broadening from telecom infrastructure (Huawei, ZTE) into commodity consumer networking hardware. The report cites TP-Link devices being linked to network attacks as well as their use by the Department of Defense and other federal agencies. TP-Link was founded in China in 1996, but in 2022 its US-based entity, TP-Link Systems Inc. (联洲国际), was separated from China's TP-LINK Technologies (普联技术) as an independent company with its own ownership, R&D, manufacturing and operations.

telegram · zaihuapd · Dec 18, 12:36

**Background**: Home routers are a favored target for attackers because they sit always-on at the network edge, are rarely patched, and are frequently left on default credentials — enabling Mirai-style botnets built from hijacked consumer devices. US regulators have already used the FCC's Covered List to restrict equipment from Chinese vendors such as Huawei and ZTE on national security grounds, and those restrictions have since been discussed more broadly for foreign-made routers. TP-Link's unusual corporate history matters here: the US business markets itself as a separate, US-headquartered company even though the brand originated in China.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/zh-hans/TP-Link">TP-Link - 维基百科，自由的百科全书 - zh.wikipedia.org</a></li>
<li><a href="https://www.tp-link.com/us/press/news/21130/">TP-Link Corporation Group Announces Completion of Corporate ...</a></li>
<li><a href="https://networkscan.ai/blog/fcc-router-ban-explained-2">FCC 's Foreign-Made Router Ban Explained : What It... | Network Scan</a></li>
<li><a href="https://www.netgear.com/hub/network/security/router-botnet-attacks/">Secure Your Home WiFi: Prevent Router Botnet Attacks</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#router-security`, `#cybersecurity-policy`, `#networking-hardware`, `#us-china-tech`

---

<a id="item-13"></a>
## [LongCat-2.5 Released: 1.6T-Parameter Native Multimodal Model for Long-Horizon Agents](https://t.me/zaihuapd/45869) ⭐️ 7.0/10

The LongCat team released LongCat-2.5, a native multimodal model built for long-horizon agent tasks, with 1.6 trillion total parameters and roughly 48 billion activated per token. Building on LongCat-2.0, it strengthens visual understanding and agentic coding, and it is now available for trial on the official website and through an API. Combining a 1.6T-scale sparse backbone with native multimodal input targets the fast-growing market for agents that must read screenshots, diagrams and documents while writing code over long multi-step workflows. Public API availability makes it immediately usable by developers in China and elsewhere, intensifying competition among large MoE multimodal agent models. The model encodes visual signals as multi-level discrete tokens processed jointly with text, which the team says enables tasks such as visual programming. However, the GitHub and HuggingFace releases are not yet available, so only website trial and API access exist for now, and no benchmark numbers were disclosed in the announcement.

telegram · zaihuapd · Dec 18, 17:04

**Background**: LongCat is Meituan's model family; LongCat-2.0 was a Mixture of Experts language model with 1.6T total and about 48B active parameters, native 1M-token context, MIT-licensed weights on Hugging Face, and API access. LongCat-2.5 keeps that sparse MoE scale but adds native multimodality, following the approach of encoding images and other modalities as discrete tokens so text and vision share one next-token prediction objective, as the team explored in work such as LongCat-Next. Long-horizon agent tasks refer to multi-step workflows where a model plans, executes and verifies actions over many turns, typically involving tools, code and visual inputs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.llmreference.com/model-family/longcat">LongCat by Meituan — Models , Pricing & API | LLM Reference</a></li>
<li><a href="https://artificialanalysis.ai/models/longcat-2-0">See how LongCat 2 . 0 by LongCat compares with other AI models .</a></li>
<li><a href="https://arxiv.org/html/2603.27538v1">LongCat-Next: Lexicalizing Modalities as Discrete Tokens</a></li>

</ul>
</details>

**Tags**: `#multimodal models`, `#large language models`, `#AI agents`, `#MoE`, `#model release`

---

<a id="item-14"></a>
## [DeepSeek Opens Security Model API With High-Trust Access Requirements](https://t.me/zaihuapd/45870) ⭐️ 7.0/10

DeepSeek has opened API applications for its deepseek-flash-security model, requiring applicant companies in principle to have paid-in registered capital of at least RMB 10 million and to pay a RMB 100,000 deposit after approval. Pricing is the same as deepseek-flash, with a per-account concurrency cap of 5,000, and applicants must explain how they will implement real-name verification. The move establishes a high-trust access model for sensitive AI safety APIs, combining capital requirements, deposits, real-name review, and anti-resale clauses to control misuse. It offers a concrete reference for enterprises deploying AI in China and for how domestic compliance and abuse-prevention regimes may evolve. Applicants must specify measures for implementing real-name registration, and DeepSeek reserves the right to deduct the deposit or revoke the license if an account is lent or resold. The model's chain-of-thought is encrypted, and the announcement provides no further technical details about the model itself.

telegram · zaihuapd · Dec 18, 17:24

**Background**: DeepSeek is a Chinese large-model developer, and deepseek-flash is its fast, lower-cost model line; deepseek-flash-security appears to be a specialized variant for security-related workloads. Chain-of-thought refers to the intermediate reasoning a model generates before its final answer, and proprietary API providers increasingly encrypt these traces so that reasoning content is not exposed to clients. Such encryption is meant to limit reasoning-trace extraction and distillation, although researchers have studied whether encrypted traces can still be recovered through side channels.

<details><summary>References</summary>
<ul>
<li><a href="https://www.deepseek.com/">DeepSeek | 深度求索</a></li>
<li><a href="https://github.com/langgptai/awesome-deepseek-prompts/blob/main/README.md">awesome- deepseek -prompts/README.md at main...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-llm-reasoning-trace-decryption-jailbreak-2/">The Chain - of - Thought Encryption Illusion – Lab Space</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#AI Safety`, `#API Access Control`, `#Compliance`, `#LLM`

---

<a id="item-15"></a>
## [Meet.hn Repost Reignites Debate on How to Run HN Meetups](https://meet.hn/) ⭐️ 6.0/10

A re-post of meet.hn, a site for finding Hacker News readers in your city, climbed to 794 points and 264 comments. The site's creator chimed in to apologize for pending bugs while he works on "big changes and fixes," and commenters proposed adding a /meet feature to Hacker News itself. The thread is a practical test of whether a community built around link-sharing and comment debates — not personal ties — can translate into lasting in-person gatherings. The consensus leaned toward curating events around HN content (top articles, active threads) rather than simply assembling strangers, and at least one reader launched an NYC meetup site in response. The original Show HN was posted in September 2024 and drew 372 comments; commenters noted the site is sparse in features and appears to have seen little development since, though one user reported reconnecting with lost high school and college contacts through it. A creator of a similar project, jevmail.fyi, said it uses a comparable HN-profile validation mechanism to encourage people to share more about themselves online.

hackernews · so-cal-schemer · Dec 18, 04:55 · [Discussion](https://news.ycombinator.com/item?id=50947153)

**Background**: Hacker News (HN) is Y Combinator's link-sharing and discussion forum for programmers and startup people, and its readers often discover that a surprising number of them live in the same city. meet.hn is a small directory/map that lets those readers find and contact each other for real-life meetups, spread largely by word of mouth via "Show HN" posts, the format HN users use to debut their own side projects.

<details><summary>References</summary>
<ul>
<li><a href="https://meet.hn/">Meet the Hacker News community in your city</a></li>
<li><a href="https://news.ycombinator.com/">Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly split between optimism and skepticism: several argued that meeting strangers weakly connected by HN quickly loses purpose and that organizers should structure events around top articles or active comment threads, while others (including the creator of hnnyc.greg.technology and the maker of jevmail.fyi) saw room for more ambitious approaches to connecting people. The creator himself jumped in to acknowledge the service has been neglected and that bugs should be expected.

**Tags**: `#community`, `#meetups`, `#hacker-news`, `#side-projects`, `#social`

---

<a id="item-16"></a>
## [Open-Source 30 MB Go Alternative to OpenAI's Skydive Computer-Use Agent](https://github.com/web-casa/divemakeup) ⭐️ 6.0/10

A GitHub project called divemakeup (web-casa/divemakeup) has appeared as an open-source, roughly 30 MB Go reimplementation of OpenAI's Skydive computer-use agent. The post drew a split Hacker News discussion (263 points, 115 comments) over whether screen-scanning agents are wasteful compared with API- or accessibility-based integrations. Computer-use agents like Skydive aim to let AI drive arbitrary desktop software, and a tiny single-binary Go alternative lowers the barrier for self-hosting and API-driven experiments outside OpenAI's product. The debate also highlights a broader architectural question for the agent ecosystem: whether agents should read screenshots frame by frame or talk to apps through structured protocols such as MCP. The project's headline differentiator — a ~30 MB footprint in Go, versus a full commercial agent product — is described by commenters as imprecise, with one arguing the real distinction is speed rather than size. Community members also report that Skydive itself can consume usage allowances quickly, suggesting cost and efficiency, not just bundle size, are the practical constraint for screen-vision agents.

hackernews · bigwhite · Dec 18, 05:30 · [Discussion](https://news.ycombinator.com/item?id=50947359)

**Background**: OpenAI's Skydive is a computer-use agent that can guide a user through a task in a desktop app or carry it out directly from a typed or spoken request, using a live video feed of the screen that the model interprets. This "screen-scanning" approach differs from the Model Context Protocol (MCP), an open standard Anthropic introduced for connecting AI assistants to tools and data sources through structured, explicit interfaces rather than pixels. Screen-vision agents are general — they work with any software — but pay for that generality by processing images on every step.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://www.anthropic.com/news/model-context-protocol">Introducing the Model Context Protocol \ Anthropic</a></li>
<li><a href="https://www.pcmag.com/news/openai-wants-to-replace-your-mouse-keyboard-with-skydive-voice-agent">OpenAI Wants to Replace Your Mouse, Keyboard With Skydive ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was skeptical but substantive: top commenters argued that having desktop apps expose MCP, APIs, or accessibility features would be far more efficient than an AI "wasting energy" on seeing where buttons are every frame, and several said they simply don't want something scanning their screen constantly. Others pushed back on the framing, noting the project's real differentiator is speed, observing that current practice is about dispatching many asynchronous agent tasks rather than one at a time, and emphasizing that these tools are genuinely transformative for people with disabilities.

**Tags**: `#computer-use-agents`, `#Go`, `#open-source`, `#MCP`, `#AI-agents`

---

<a id="item-17"></a>
## [NVIDIA Said to Hold Final Say on Large AI Chip Order Allocation](https://t.me/zaihuapd/45853) ⭐️ 6.0/10

Executives at equipment manufacturers told The Information that how many NVIDIA chips each cloud provider receives is negotiated jointly by NVIDIA and server makers such as Dell and Supermicro, but NVIDIA retains the final decision on large orders. CEO Jensen Huang is personally tracking how chips are distributed among cloud customers, a role that becomes more critical as concerns grow about a possible AI chip oversupply next year. The allocation power gives NVIDIA leverage over which AI cloud providers scale up and how fast, letting it keep enough customers dependent on its chips so they do not defect to AMD accelerators or Google TPUs. It also shows that NVIDIA's competitive moat extends beyond silicon into supply-chain control, even as oversupply risk looms. The report is a secondhand relay from equipment-maker executives via The Information, so specific allocation volumes, customer names and contract terms are not disclosed. Server vendors buy NVIDIA chips, integrate them into their own systems, and sell them directly to cloud customers, meaning the OEM is nominally the seller while NVIDIA effectively decides who gets what.

telegram · zaihuapd · Dec 18, 05:00

**Background**: NVIDIA GPU accelerators have been the default hardware for large-scale AI training and inference for nearly a decade, and demand has periodically outstripped supply, making allocation decisions highly consequential. Alternatives include AMD's Instinct accelerators and Google's TPU, an ASIC designed specifically for neural network workloads using a systolic array architecture rather than thousands of programmable GPU cores. Cloud providers that build business models around renting out NVIDIA-powered capacity — often called neoclouds — are especially sensitive to how much hardware they are allotted.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chaincatcher.com/article/2304375">分 析师担忧 英 伟 达 继任 CEO 对 Neocloud 支持不足</a></li>
<li><a href="https://www.lovechip.com/blog/google-tpu-vs-nvidia-gpu-a-comprehensive-technical-comparison">Google TPU vs NVIDIA GPU: A Comprehensive Technical ...</a></li>
<li><a href="https://longbridge.com/en/topics/10547705">烽烟已起！ AMD 要替代 英 伟 达 还需时间 - Longbridge</a></li>

</ul>
</details>

**Tags**: `#nvidia`, `#AI hardware`, `#supply chain`, `#data center`, `#semiconductors`

---

<a id="item-18"></a>
## [Cryptography Researchers Urge Anthropic, OpenAI to Open Frontier Models for Vulnerability Research](https://t.me/zaihuapd/45860) ⭐️ 6.0/10

On December 11, a group of cryptography researchers published a joint statement at cryptography-letter.ai asking Anthropic and OpenAI to revise their usage policies so that frontier models can be used to search for weaknesses in cryptographic algorithms. Reporting on the letter cites more than 75 signatories, including Dmytro Zakharov of Blockstream Research, Linfeng Zhou of Pilotech.ai, and Dionysis Zindros of Common Prefix, along with numerous students and postdocs. The letter sharpens an unresolved dual-use question in AI governance: whether restricting frontier models from security work actually reduces risk, or simply leaves defenders behind while attackers use open-weight or other accessible models. Its outcome could shape how Anthropic, OpenAI, and other labs write usage policies for security research, and how cryptographers test the algorithms that protect internet infrastructure. The researchers are not asking for unrestricted release: the statement explicitly frames access as conditional on safeguards against abuse. Anthropic has itself reported that its Claude Mythos Preview helped find weaknesses in HAWK, reduced-round AES, and a NIST post-quantum candidate, while maintaining that no currently deployed cryptography needs to change.

telegram · zaihuapd · Dec 18, 11:28

**Background**: Frontier AI labs generally treat cybersecurity and cryptanalysis as dual-use capabilities: the same reasoning that reveals a weak algorithm can be used to attack systems that rely on it, so providers often restrict such requests in their usage policies. "Cryptanalysis" here means using AI models to discover mathematical weaknesses in cryptographic algorithms rather than exploiting software bugs. Recent research reports from Anthropic claim that AI-assisted cryptanalysis can surface findings that survived years of expert human review, which is why the question of who gets access to these models has become urgent for the cryptography community — a field that also pushes "crypto agility," the ability to swap algorithms quickly if one is broken.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://news.ycombinator.com/item?id=50852427">A Statement from Cryptography Researchers | Hacker News</a></li>
<li><a href="https://www.metirai.com/blog/claude-mythos-cryptographic-weaknesses-hawk-aes-2026">When AI Does Cryptanalysis : What Claude's HAWK and AES...</a></li>

</ul>
</details>

**Discussion**: Reaction in the Hacker News thread on the statement was largely wry: the top framing noted that cryptography researchers are unsurprisingly in favor of giving cryptography researchers more access to cryptography research tools. That skepticism about self-interest coexists with the letter's substantive point that blocking defenders does little to stop determined attackers.

**Tags**: `#AI safety`, `#cryptography`, `#security research`, `#dual-use policy`, `#AI governance`

---

<a id="item-19"></a>
## [Nvidia Tells Cloud Partners to Vet Downstream Customers for Export Violations](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 6.0/10

Nvidia is now asking cloud providers that rent out its chips to vet compute users beyond their direct customers and to report known or suspected export-control violations, according to documents seen by CNBC. The guidance follows US rules that took effect on November 19 restricting Chinese firms' remote access to advanced AI chips. The move pushes compliance responsibility down the AI supply chain, effectively making chipmakers and neocloud providers police their customers' customers — a significant expansion of who is on the hook for export-control breaches. It could raise costs and legal risk for cloud providers in Southeast Asia, Europe and the US that have profited from renting Nvidia hardware to Chinese-linked firms. The ask goes beyond direct contractual customers to downstream compute users, with providers expected to produce vetting records. Notably, Jensen Huang told the Senate on December 3 that it is nearly impossible for a chipmaker to know who is using its chips several layers removed.

telegram · zaihuapd · Dec 18, 14:24

**Background**: US export controls since October 2022 have restricted where advanced Nvidia chips can be physically shipped, but renting access to export-controlled chips housed in data centers outside China was largely unrestricted under earlier rules. Chinese firms exploited that gap by renting advanced Nvidia hardware in data centers in Southeast Asia, Europe and even the United States, drawing billions of dollars of investment to the region. The November 19 rule closes that remote-access loophole, and Nvidia's new guidance is meant to operationalize it for its cloud partners.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/18/nvidia-ai-cloud-compliance.html">Nvidia asks AI cloud firms to vet downstream customers</a></li>
<li><a href="https://www.cfr.org/articles/how-china-obtained-billions-of-dollars-of-export-controlled-ai-chips-and-how-to-stop-it">How China Obtained Export - Controlled AI Chips —and How to Stop It</a></li>
<li><a href="https://www.nytimes.com/2026/11/17/business/southeast-asia-china-ai-chips.html">Trump’s New A . I . Chip Rules Rattle Southeast Asia - The New York...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export-controls`, `#AI-chips`, `#cloud-computing`, `#geopolitics`

---

<a id="item-20"></a>
## [Kimi to Launch First Flash Model, Adapted for Domestic Chips Like T-Head](https://t.me/zaihuapd/45865) ⭐️ 6.0/10

According to an exclusive report by LatePost, Moonshot AI (Kimi) is about to release its first lightweight Flash model, for which a trial version already exists, with active parameters only a fraction of the flagship K3.1 Pro's 1,040 billion (out of 2.8 trillion total). The model targets inference speed and low cost comparable to DeepSeek's equivalent offerings while retaining as much of K3's core capability as possible, and it has already been adapted for inference on domestic chips including Alibaba's T-Head as well as Nvidia H-series GPUs. The Flash model's support for domestic accelerators such as T-Head signals a Chinese lab deliberately building an inference stack that doesn't depend solely on Nvidia hardware, a key step toward compute self-sufficiency under export restrictions. It also lets Moonshot shift scarce Nvidia B-series capacity from serving to training its next flagship, a compute-efficiency strategy likely to be copied by rivals. The report gives no benchmarks, pricing, or release date, so it is unclear how the Flash model's speed and cost actually compare with DeepSeek's models, or how much of K3's capability survives the parameter reduction. The article is a brief secondhand summary of the LatePost scoop with no technical documentation or community discussion attached.

telegram · zaihuapd · Dec 18, 15:25

**Background**: Kimi K3.1 Pro is Moonshot AI's open-weight, natively multimodal flagship, a 2.8-trillion-parameter mixture-of-experts model with a 1-million-token context window that accepts text, image, and video input. In a mixture-of-experts architecture only a subset of parameters — the "active" parameters — is computed per token, which is why a 2.8T-total model can list just 104B active parameters and why a lighter "Flash" variant can cut further without being a completely new model. Alibaba's T-Head (Pingtouge), founded in 2018, designs AI chips including the Hanguang 800 and its self-developed PPU, which are increasingly positioned as domestic alternatives for inference workloads in China.

<details><summary>References</summary>
<ul>
<li><a href="https://theneuralbase.com/mixture-of-experts/learn/beginner/total-parameters-vs-active-parameters/">Total parameters vs active parameters | Mixture Of Experts ...</a></li>
<li><a href="https://eu.36kr.com/en/p/3650412256731265">Alibaba 's Pingtouge Unveils Listing Plan, Deploys Full - stack AI Chips</a></li>
<li><a href="https://www.aiblogly.com/models/kimi-k3-1-pro">Kimi K 3 . 1 Pro : Moonshot AI 's Open-Weight 2.8T MoE Model ...</a></li>

</ul>
</details>

**Tags**: `#AI/ML`, `#LLM inference`, `#domestic AI chips`, `#China tech industry`, `#model efficiency`

---