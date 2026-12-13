---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 26 items, 17 important content pieces were selected

---

1. [OpenAI Releases Lean-Formalized Proof of the abc Conjecture, Plus an Extended Riemann Hypothesis Proof](#item-1) ⭐️ 10.0/10
2. [GPU Image Matching Finds Reused Figures in Alzheimer's Papers](#item-2) ⭐️ 8.0/10
3. [MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 Patches Critical orjson Flaws With meteorjson](#item-4) ⭐️ 8.0/10
5. [Ask HN asks the community: what are you optimistic about?](#item-5) ⭐️ 7.0/10
6. [MIT Page on Extended Riemann Hypothesis Fuels AI Math Debate](#item-6) ⭐️ 7.0/10
7. [Memory-safe C/C++ dialect proposed with compile-time checks](#item-7) ⭐️ 7.0/10
8. [EMFI Used to Bypass Protections and Dump Bosch Smart Home Firmware](#item-8) ⭐️ 7.0/10
9. [TableTop-Beamer projects atmospheric effects onto physical board games](#item-9) ⭐️ 7.0/10
10. [Data Visualization Shows White Christmases Are Disappearing](#item-10) ⭐️ 6.0/10
11. [Microsoft Edge Simplifies PWA Installation as Apple Stays Resistant](#item-11) ⭐️ 6.0/10
12. [New datasette-auth-atproto plugin adds "Sign in with Bluesky" to Datasette](#item-12) ⭐️ 6.0/10
13. [Anthropic Mathematician Claims Claude-Proved Riemann Hypothesis in Lean](#item-13) ⭐️ 6.0/10
14. [India Plans to Require SIM-Bound Registration for WhatsApp and Other Messaging Apps From January 1](#item-14) ⭐️ 6.0/10
15. [Tracebit experiment: game distractions cut AI attack agents' completed objectives by 21%](#item-15) ⭐️ 6.0/10
16. [HarmonyOS PC Opens Limited Sideloading, but Only for DeveloperID-Signed Apps](#item-16) ⭐️ 6.0/10
17. [Users report Antigravity CLI floods FreeBSD disks with gigabytes of logs per minute](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI Releases Lean-Formalized Proof of the abc Conjecture, Plus an Extended Riemann Hypothesis Proof](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI published a preprint titled "The abc conjecture" together with a large Lean formalization, and the accompanying Lean development also proves the classical Riemann hypothesis and the generalized (extended) Riemann hypothesis. According to community breakdowns, the non-mathlib portion of the formalization totals roughly 100k lines of Lean, about 27k for the abc development and about 70k for a Transcendence component. The abc conjecture is one of the most consequential open problems in number theory, and a machine-assisted, fully formalized proof of it — arriving in the same batch as a proof of the extended Riemann hypothesis — would be a paradigm shift for both AI-for-math and formal verification. It also signals that AI labs are now racing directly on famous open mathematical problems rather than only on benchmarks. The ~100kloc figure excludes mathlib, the shared Lean mathematics library that such developments build on, so the true dependency surface is much larger than the headline line count. Community notes also point to a December 7, 2026 remark that Levent Alpöge and a colleague had used Claude to obtain results on some of the same problems (families 383 and 384) by sharing Lean formal problem statements, and OpenAI says its own approach reveals a connection between number theory and the Euclidean geometry of tensors.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture concerns the simplest possible equation, a + b = c for coprime positive integers, and predicts that c can rarely be much larger than the product of the distinct prime factors of a, b and c (the radical); it is powerful because it would imply many other results in number theory. The (classical) Riemann hypothesis says that the nontrivial zeros of the Riemann zeta function all lie on the critical line, while the extended Riemann hypothesis generalizes this to Dedekind zeta functions of algebraic number fields, which for abelian extensions factor into Dirichlet L-functions. Lean is an interactive proof assistant used for formal verification: proofs are written as code and machine-checked, and mathlib is its community mathematics library.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>
<li><a href="https://leandojo.org/">AI-Driven Formal Theorem Proving in the Lean Ecosystem</a></li>

</ul>
</details>

**Discussion**: Commenters were largely astonished, with one noting that this means two distinct proofs of the Riemann hypothesis within about three weeks, since Alpöge's earlier GRH result appears to be independent of this one. Others questioned why Alpöge pre-announced a solution without releasing results, calling it sloppy and an invitation for competing labs to race ahead, while another commenter highlighted that the same batch covers Schanuel's conjecture as well.

**Tags**: `#mathematics`, `#number-theory`, `#formal-verification`, `#lean`, `#ai-for-math`

---

<a id="item-2"></a>
## [GPU Image Matching Finds Reused Figures in Alzheimer's Papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer built a GPU-based image-matching pipeline that compared every image region against every other image region drawn from the same researcher's papers, tolerating cropping, rescaling, rotation, mirroring, recolouring and contrast inversion, and reported finding duplicated figure regions across work by prominent Alzheimer's researchers. The whole investigation cost under $100 and ran in a few days on a single GPU. It demonstrates that systematic, literature-scale forensic auditing of published figures is now cheap enough for a single individual to carry out, which shifts pressure onto journals and publishers who have so far applied such checks sporadically or only at submission. Because the targets are high-profile Alzheimer's researchers, the findings feed directly into the long-running debate over the credibility of the amyloid hypothesis and its influence on funding and drug development. The matching was scoped within each author's own output rather than all-versus-all across the literature, so cross-author reuse would go undetected, and commenters noted that retracted papers often lose their figure files while many NIH author manuscripts never had them, which limits how far the method can be scaled. The report is also framed as a low-cost demonstration rather than a peer-reviewed audit, so the flagged duplications are candidates for scrutiny rather than proven misconduct.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Inappropriate image duplication means a figure panel, or part of one, appears more than once in a paper — or across papers — while being presented as a different experiment, and because biomedical figures are often visually similar it is hard to catch by eye at scale. GPU-accelerated image matching makes it practical to compare large numbers of image pairs, searching for the same or near-same pixels under geometric and colour transformations. Commercial tools such as Proofig AI already offer duplication detection to publishers, but the point here is that a comparable sweep can be done independently and extremely cheaply. Alzheimer's research is a particularly sensitive arena because several high-profile image-manipulation and fraud cases, such as the Masliah case referenced in the discussion, have shaken confidence in influential amyloid work.

<details><summary>References</summary>
<ul>
<li><a href="https://ar5iv.labs.arxiv.org/html/2102.01874">Learning to identify image manipulations in scientific publications</a></li>
<li><a href="https://www.proofig.com/duplication-and-reuse-detection-safeguarding-scientific-integrity-with-duplicate-image-finder">Duplication and Reuse Detection : Preserving Scientific Integrity with...</a></li>
<li><a href="https://jetir.org/papers/JETIR2604695.pdf">Multi-model framework for</a></li>

</ul>
</details>

**Discussion**: A researcher in the field (pcrh) argued that the reported 0.1% fraud rate is clearly an undercount — not all fraud involves image duplication, and only prominent researchers were examined — while insisting it is not a "catastrophic" level and noting, unsurprisingly, that amyloid experiments are most often implicated. Others proposed extending the method to all-versus-all image comparison across the literature, and flagged practical obstacles such as retracted papers and NIH manuscripts lacking figure files. Several commenters also criticised the AI-assisted prose style, and one asked why journals, given that the cost is under $100 and a few days on one GPU, do not run this on every submission.

**Tags**: `#research-integrity`, `#scientific-fraud`, `#image-forensics`, `#alzheimers-research`, `#gpu-computing`

---

<a id="item-3"></a>
## [MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

A widely deployed MediaTek Wi-Fi AP driver contains pre-auth vulnerabilities enabling WPA2/WPA3 authentication bypass, SAE key recovery, and denial of service, sparking discussion of similar Broadcom and legacy WPS flaws.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Tags**: `#security`, `#wifi`, `#vulnerabilities`, `#mediatek`, `#embedded-networking`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 Patches Critical orjson Flaws With meteorjson](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant released version 2026.12.2 on December 11, 2026, a critical security update that swaps out the orjson JSON library for meteorjson — a Trail of Bits fork that carries fixes for unpatched critical vulnerabilities. The flaws, disclosed by Trail of Bits on December 10, allow arbitrary code execution when serializing untrusted data and let attackers alter what an application reads when parsing untrusted JSON. Because orjson is a dependency deep in Home Assistant's request-handling path, the bug can reportedly let a remote attacker bypass authentication and reach the whole smart-home system — lights, locks, cameras and alarms included. With orjson averaging roughly 238 million monthly downloads across the Python ecosystem, the same unpatched flaws affect a very large number of other projects that have no equivalent fix yet. Users on 2026.12.1 or older should upgrade immediately, and Nabu Casa has already cut Link remote access for those older versions, so remote connectivity requires the update. Note that the fix is a dependency substitution rather than an upstream orjson patch, and one user reported losing all device names after upgrading from 2026.9 under Docker with an external config directory — a migration scenario the release notes may not cover.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: orjson is a fast, Rust-backed JSON library for Python and is widely used wherever parsing speed matters, including Home Assistant, which handles JSON constantly for its REST API, websocket messages and integrations. JSON libraries are a security-sensitive surface: if an attacker can supply crafted input, bugs in parsing or serialization can escalate from a crash into running arbitrary code or silently rewriting the data an application receives. Trail of Bits published its advisory and provided meteorjson, a patched fork, because no upstream orjson release addresses the issues yet; a separate known orjson issue, CVE-2025-67221, concerns denial of service via unbounded recursion on deeply nested JSON.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://alerts.home-assistant.io/alerts/orjson/">Update Home Assistant Core to address orjson vulnerabilities</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**Discussion**: Sentiment is largely positive about the upgrade experience — one commenter called Home Assistant perhaps the easiest software they know to upgrade, praising the one-click backup-and-update flow and linked release notes. Others shared practical caveats: a user who only exposes the instance over WireGuard felt mostly protected anyway, one warned about losing all device names after a Docker upgrade from 2026.9, and several pointed to related reading, including the underlying orjson bug thread on Hacker News and Nabu Casa's separate remote-access security notice.

**Tags**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

<a id="item-5"></a>
## [Ask HN asks the community: what are you optimistic about?](https://news.ycombinator.com/item?id=50872798) ⭐️ 7.0/10

A Hacker News user launched what they describe as an Edge.org-style annual question series on HN, asking the community "What are you optimistic about?" The thread drew a broad range of substantive answers covering local AI, a cultural backlash against AI-generated content, cancer research, Ukraine, and cheap renewable energy. The thread is a useful snapshot of where technically literate people currently see genuine progress rather than hype, and it shows that optimism is distributed across very different domains — personal computing hardware, medicine, geopolitics and energy — not concentrated in one technology. For anyone tracking sentiment in the developer community, it offers a qualitative counterweight to the more common pessimistic AI discourse. The most concrete claims come from local AI users: one commenter says Qwen4 now runs on their hardware at over 40 tokens per second with 500k of context, a jump from needing two laptops linked via Llama.cpp RPC for 14GB of combined VRAM a few months earlier. Others frame their optimism qualitatively — an Arts and Crafts-style retreat from AI content farms, or falling photovoltaic and battery costs shifting geopolitical power — rather than citing benchmarks.

hackernews · joddystreet · Dec 13, 04:16

**Background**: Edge.org, founded by literary agent and editor John Brockman, has run an annual question since the late 1990s in which it asks large numbers of scientists and thinkers a single provocative question and publishes the collected essays; the series became a well-known marker of intellectual fashion. This HN post is an attempt to replicate that format as a community thread. Several of the answers lean on context that outsiders may not have: local AI refers to running open-weight language models on your own hardware instead of via cloud APIs, while "Llama.cpp RPC" is a way of pooling GPUs across machines to fit larger models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.edge.org/news/john-brockman-the-edge-annual-question-0">John Brockman : The Edge Annual Question | Edge . org</a></li>
<li><a href="https://www.edge.org/">Edge . org</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly upbeat but each anchored in a different domain: local models good enough to run on a gaming laptop, a predicted craving for authentic human idiosyncrasy as AI content floods the web, faster-than-expected progress against blood cancers (with one commenter unsure how to actually get involved in trials), an end to the war in Ukraine on acceptable terms, and plummeting solar and battery costs weakening petrostates. The tone is notably pragmatic rather than utopian, with optimism tied to specific personal or measurable developments.

**Tags**: `#Hacker News`, `#community discussion`, `#AI`, `#technology optimism`, `#society`

---

<a id="item-6"></a>
## [MIT Page on Extended Riemann Hypothesis Fuels AI Math Debate](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

A longstanding MIT-hosted page explaining the extended Riemann hypothesis was submitted to Hacker News and sparked a substantive discussion about AI-assisted theorem proving, the value of machine-generated proofs, and shared mathematical knowledge bases. The thread reflects a broader shift in mathematics toward proof assistants such as Lean and AI-generated proofs, raising questions about how proofs are verified, understood, and trusted. The extended Riemann hypothesis itself remains a central open problem whose resolution would have wide implications in number theory. The extended Riemann hypothesis generalizes the Riemann hypothesis to Dedekind zeta functions of number fields, making it stronger than the standard RH and related to the generalized Riemann hypothesis. Commenters also noted that a summary contained five 'sorry' placeholders—Lean's marker for unproven goals—and discussed whether verification across multiple kernels would raise confidence.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**Background**: The Riemann hypothesis conjectures that all non-trivial zeros of the Riemann zeta function lie on the critical line with real part 1/2. The extended Riemann hypothesis asks the same for Dedekind zeta functions associated with number fields. In recent years, proof assistants like Lean, together with libraries such as Mathlib, have become central to efforts to formally verify mathematical proofs, including those produced with AI assistance.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.itechguides.com/best-ai-tools-for-writing-and-verifying-mathematical-proofs/">Best AI Tools for Mathematical Proofs : Lean, Claude, Coq and More</a></li>

</ul>
</details>

**Discussion**: Commenters compared 'vibe-mathing' to the early, often awkward stage of AI code generation, with some expecting machine proofs to become more readable over time. Others questioned whether AI proofs of long-open theorems provide the same layers of understanding as human proofs, and several called for a shared foundation or common Mathlib-style knowledge base; one commenter also flagged 'sorry' placeholders as a verification concern.

**Tags**: `#mathematics`, `#Riemann hypothesis`, `#number theory`, `#AI-assisted proofs`, `#Hacker News`

---

<a id="item-7"></a>
## [Memory-safe C/C++ dialect proposed with compile-time checks](https://safe-c-project.github.io/) ⭐️ 7.0/10

A new project site, "Safe C++," proposes a memory-safe dialect of C and C++ that enforces safety entirely through compile-time checks rather than runtime instrumentation. The design places all variable-sized data in std::vector, restricts built-in arrays to compile-time-known lengths, and uses "views" (the C++ equivalent of Rust slices) to hand out borrowed access to that data. Memory-safety bugs in C and C++ remain one of the largest sources of security vulnerabilities in systems software, and this project targets the problem without forcing teams to abandon their existing codebases or toolchains. If the approach proves workable, it would offer an incremental migration path for the enormous body of legacy C/C++ code, which is a far lower barrier than rewriting everything in Rust. The proposal leans on C++23 features that make Rust-style idioms expressible in C++, but it is unclear from the project site how borrows through views are actually checked, since C++ has no lifetime parameters or move semantics equivalent to Rust's. Legacy code will require substantial upgrading, though the author suggests much of it could be automated.

hackernews · rurban · Dec 13, 05:21 · [Discussion](https://news.ycombinator.com/item?id=50873078)

**Background**: Rust's central innovation for memory safety is the borrow checker, which statically enforces that references never outlive the data they point to and that mutable and shared access never overlap, using lifetimes and ownership rules. C and C++ have no such system, so tools like GCC's long-standing `access` attribute or Apple's recent bounds-checking work add partial compile-time or runtime checks instead. A prominent alternative is Fil-C, a memory-safe C/C++ implementation built on LLVM that uses 128-bit "MonoCaps" pointers and turns memory-safety violations into runtime panics while keeping source compatibility.

<details><summary>References</summary>
<ul>
<li><a href="https://fil-c.org/">Fil - C</a></li>
<li><a href="https://docs.rs/crate/rusty-cpp/latest">rusty -cpp 0.1.1 - Docs.rs</a></li>
<li><a href="https://verdagon.dev/blog/valen-group-borrowing">Valen's Memory Safety : A New Kind of Borrow Checking</a></li>

</ul>
</details>

**Discussion**: The 179-comment Hacker News thread was lively but skeptical: one commenter asked how the dialect can be as safe as Rust without lifetimes or move semantics, while another argued people should contribute to Fil-C instead, since Filip Pizlo already achieved many things nobody else in the industry had. Supporters focused on interoperability, noting that easily mixing unsafe legacy code with checked new code avoids the "nogo" of maintaining Rust bindings and two separate toolchains, and a longtime C-safety researcher observed that existing safety features like GCC's `access` attribute were rarely used, making them hard to justify extending.

**Tags**: `#memory-safety`, `#c++`, `#c`, `#compilers`, `#rust`

---

<a id="item-8"></a>
## [EMFI Used to Bypass Protections and Dump Bosch Smart Home Firmware](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 7.0/10

Security researcher 'veganmosfet' published a hands-on GitHub write-up (repo 'vegantransistor/BoschSmartHome', file P2/README.md) documenting how he opened a Bosch Smart Home Rolladensteuerung I roller-shutter controller, identified the main Silicon Labs EFM32 'Gecko' microcontroller on one of its two PCBs, and used electromagnetic fault injection (EMFI) to bypass the chip's protections and dump its firmware. Rather than a lab-only paper, it is a step-by-step practitioner guide showing a consumer smart-home device being defeated with a relatively accessible hardware attack. EMFI has traditionally been confined to academic labs and specialist penetration-testing firms, so a reproducible teardown-and-glitch guide for an off-the-shelf consumer device shows how far low-cost hardware hacking has come. It matters for IoT vendors who rely on debug-lock and readout-protection fuses as their main line of defence, and for owners and researchers who want to audit or repair devices they already own. The target is the Bosch Smart Home Rolladensteuerung I, which contains two PCBs built around a Silicon Labs EFM32 Gecko MCU; the attack works by injecting a precisely timed electromagnetic pulse that induces a transient fault so the chip skips or corrupts the code path enforcing its debug/readout protection. The approach requires physical access, careful coil positioning and pulse-timing tuning, and the researcher points readers to a related write-up on attacking a Siemens device (itmeetsot.eu) for further technique.

hackernews · flotwig · Dec 13, 04:34 · [Discussion](https://news.ycombinator.com/item?id=50872883)

**Background**: Fault injection is a class of hardware attacks that perturb a chip's operating conditions — via voltage, clock or, in EMFI, a strong localized electromagnetic pulse — at a precise moment so that a security check produces the wrong result, for example letting a locked debug port open or making a password comparison succeed. Microcontrollers like the EFM32 protect their firmware with readout protection and debug-access restrictions, normally enforced in silicon and considered strong. Open-source, low-cost EMFI hardware such as the Faulty Cat, and more expensive platforms like ChipWhisperer, have made these experiments accessible to hobbyists and students rather than only well-funded labs.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md">BoschSmartHome/P2/README.md at main...</a></li>
<li><a href="https://electroniccats.com/store/faulty-cat/">Faulty Cat V2.2 — Electromagnetic Fault Injection Tool</a></li>
<li><a href="https://www.eshard.com/em-fault-injection">Electromagnetic Fault Injection ( EMFI ) | eShard</a></li>

</ul>
</details>

**Discussion**: Hacker News discussion (about 160 points, 23 comments) was positive and technical, with the original researcher himself showing up to flag the write-up as his old EMFI work and to recommend a related Siemens-device article. Commenters swapped anecdotes about DIY rigs built from high-voltage generators and coils, complained that tools like ChipWhisperer remain too expensive for hobbyists, debated whether devices that physically sever their debug interface (burn-through) are immune to such attacks, and argued that easier repairability would keep far more electronics out of landfills.

**Tags**: `#hardware-security`, `#fault-injection`, `#firmware-extraction`, `#reverse-engineering`, `#IoT-security`

---

<a id="item-9"></a>
## [TableTop-Beamer projects atmospheric effects onto physical board games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer is an open-source DIY system, published by GitHub user McFredward, that pairs a short-throw ceiling projector with a board camera to beam animations — alarms, lights, intruders, space backdrops — onto a physical board game, triggered room by room from a phone in real time. It uses projected test patterns and the camera to automatically calibrate the projection so the effects line up with the board's printed rooms, then saves and reapplies that calibration profile. The project shows how cheaper, brighter projectors combined with ordinary cameras are making projector-camera tabletop setups practical for hobbyists, echoing earlier experiments like DynamicLand/Realtalk and AR approaches such as Tilt Five. It also fuels a broader debate about whether such embellishment enhances or distracts from tabletop play, and how much extra preparation it pushes onto game masters. Calibration relies on the board camera and projected test patterns to fine-tune the fit against printed room outlines, so it works best with games whose boards have clear printed layout features and requires a ceiling-mounted short-throw projector. Discussion suggests similar results could be reached with a flatscreen table or AR goggles, and the author frames it as an enhancement for board games rather than a role-playing-game tool.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**Background**: Projection mapping is a technique that uses projectors and software to fit images precisely onto physical objects rather than a flat screen, with manual or automated adjustment to get the alignment right. In a projector-camera setup, a camera observes projected patterns and works as an inverse camera to compute how the projector's pixels map onto the real surface. Earlier tabletop experiments in this space include DynamicLand/Realtalk, which treated the projected table as a programming environment, and Tilt Five, which used AR goggles instead of a projector.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/McFredward/TableTop-Beamer">McFredward/TableTop-Beamer: Atmospheric projection mapping for...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50867196">TableTop-Beamer: Atmospheric projection mapping ... | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed but divided: one top thread argued such effects erode the 'theatre of the mind' and burden game masters with hours of asset and effects prep, while others compared the setup to DynamicLand/Realtalk and Tilt Five and asked why a large flatscreen table wouldn't be simpler. Another commenter wanted a Magic: The Gathering version that projects counters and game state directly onto cards.

**Tags**: `#projection-mapping`, `#tabletop-games`, `#computer-vision`, `#diy-hardware`, `#human-computer-interaction`

---

<a id="item-10"></a>
## [Data Visualization Shows White Christmases Are Disappearing](https://www.adriankrebs.ch/blog/white-christmas/) ⭐️ 6.0/10

Adrian Krebs published a blog post visualizing how the frequency of white Christmases has declined over time, highlighting notable anomalies such as the particularly snowy December of 2010. The post drew significant attention on Hacker News, where it reached 216 points and 112 comments with readers adding historical and statistical context. It turns a widely shared cultural expectation into a measurable trend, offering a concrete, locally meaningful way for general audiences to perceive long-term climate shifts. Because white Christmases depend on a narrow window of conditions, the data gives people an intuitive yardstick against which their own childhood memories and current winters can be compared. The visualization makes clear how sensitive five-year averages are to rare events: commenters noted that a single snowy December in 2010 pushed European countries to roughly 82% coverage before dropping to near zero in the years that followed. The post shows which regions have snow on the ground on Christmas Day over time, but readers pointed out that NOAA's official per-city probabilities contain no trend information, so the two sources answer different questions.

hackernews · hubraumhugo · Dec 13, 10:33 · [Discussion](https://news.ycombinator.com/item?id=50874752)

**Background**: A "white Christmas" is conventionally defined as a Christmas Day with snow lying on the ground, a condition that depends on precipitation coinciding with temperatures low enough to keep snow from melting. The cultural ideal is often traced to Charles Dickens, whose nostalgic depictions drew on the unusually cold winters of his 1830s childhood. Because the event is rare and occurs once a year, analysts typically use multi-year averages to smooth noise — but those averages become highly sensitive to single anomalous winters when the underlying frequency is low.

**Discussion**: Commenters added substantial context: one recalled permanent snow cover from early December to late March in Europe more than fifty years ago, another credited Charles Dickens with popularizing the white-Christmas ideal, and others linked NOAA's per-city historical probabilities and questioned the sharp post-2010 drop in European coverage. The overall sentiment combined nostalgia with sharp statistical skepticism, with readers especially struck by how a single snowy December in 2010 visibly skewed the five-year average.

**Tags**: `#climate-data`, `#data-visualization`, `#statistics`, `#weather`, `#hacker-news-discussion`

---

<a id="item-11"></a>
## [Microsoft Edge Simplifies PWA Installation as Apple Stays Resistant](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

Microsoft's Edge developer blog published a post in December 2026 describing a substantially easier path for installing Progressive Web Apps, tied to an HTML-based install trigger that has been tested through a developer origin trial. The post argues the change makes the web a better place to discover and install apps, lowering the friction that previously required site-specific JavaScript or browser menu digging. If installation becomes a simple in-page element, PWAs get closer to matching the one-tap install experience of native app stores, which matters for developers who want a single codebase and for users who prefer not to hand broad permissions to native apps. But because Apple controls WebKit on iOS and has shown little interest in adopting the standard, the practical benefit may remain confined to Chromium-based browsers on desktop and Android. The feature appears to be the HTML `<install>` element, which was run as an origin trial with an expiry date of 2026-10-05 according to markup left in the linked demo app's source. Commenters note that the demo site Microsoft's post links to no longer actually implements the functionality, so readers cannot try it live from that link.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**Background**: A Progressive Web App is a website built with standard web technologies (HTML, CSS, JavaScript) that can be installed on a device and run in its own window like a native application. To be installable, a PWA typically needs a Web App Manifest, a service worker and HTTPS, and browsers then show a default install prompt or expose an install API. On iOS, however, all browsers must use Apple's WebKit engine, and WebKit has long lagged on PWA capabilities, which is why cross-platform PWA features often stall at the Safari boundary.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps">Progressive web apps | MDN</a></li>
<li><a href="https://web.dev/learn/pwa/installation-prompt">Installation prompt | web.dev</a></li>
<li><a href="https://en.wikipedia.org/wiki/Progressive_web_app">Progressive web app - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical of Apple, pointing to closed WebKit standards-position issues and arguing that the real blocker is App Store revenue rather than technical merit. Others noted that Microsoft's linked demo no longer implements the feature, and one developer praised web apps as more private than native apps, especially on GrapheneOS where some banking apps refuse to run.

**Tags**: `#PWA`, `#web standards`, `#Microsoft Edge`, `#Apple WebKit`, `#app stores`

---

<a id="item-12"></a>
## [New datasette-auth-atproto plugin adds "Sign in with Bluesky" to Datasette](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison released datasette-auth-atproto, a new Datasette plugin that lets users sign in with a Bluesky account or any other AT Protocol identity. Unlike his earlier datasette-auth-github plugin, it requires no OAuth provider registration or third-party configuration — installing the plugin makes it work immediately. The release was announced in his "Advent Day 12" post and video, which also walks through how Datasette's authentication and permissions system works. Self-hosted tools usually make operators register an OAuth app, hold a client secret and manage redirect URIs just to let people log in, which is a real barrier for small personal deployments. By treating a decentralized AT Protocol identity as the login credential, this plugin lowers that setup cost to a single install command and pushes Datasette toward the emerging portable-identity ecosystem around Bluesky. The plugin's convenience comes from the AT Protocol's own auth flow: Datasette acts as a client against a user's chosen Personal Data Server rather than against a pre-registered OAuth application, so there is no per-instance client ID or secret to manage. Administrators still control who gets in, since authentication and permissions are separate layers in Datasette — being able to sign in does not automatically grant access to databases, tables or queries. The post links to the full authentication and permissions documentation for configuring those rules.

rss · Simon Willison · Dec 12, 23:54

**Background**: Datasette is Simon Willison's open-source Python tool for exploring and publishing SQLite databases as browsable, queryable web interfaces. Because published datasets are often not meant to be fully public, Datasette ships with a pluggable authentication and permissions layer: plugins identify the logged-in user, and separate permission checks decide what that actor may read or write. The AT Protocol (ATproto) is the open, federated protocol behind Bluesky; it gives each account a portable identity hosted on a Personal Data Server, which is what makes a login flow possible without any central OAuth provider.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.datasette.io/en/stable/authentication.html">Authentication and permissions - Datasette documentation</a></li>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol - Wikipedia</a></li>
<li><a href="https://atproto.com/guides/sdk-auth">SDK authentication - AT Protocol</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#bluesky`, `#at-protocol`, `#authentication`, `#python`

---

<a id="item-13"></a>
## [Anthropic Mathematician Claims Claude-Proved Riemann Hypothesis in Lean](https://t.me/zaihuapd/45737) ⭐️ 6.0/10

On November 20, Levent Alpöge, a mathematician at AI company Anthropic, claimed he had proved the Riemann Hypothesis — and its generalization to Dirichlet L-functions, the Generalized Riemann Hypothesis — with the help of Anthropic's Claude, publishing the result as a Lean-encoded formal proof reported to span more than 250,000 pages. Reports indicate the formalization was accepted by the Lean Focused Research Organization and the Mathlib Initiative, although Alpöge did not release a natural-language proof. The Riemann Hypothesis is one of the Clay Institute's Millennium Prize Problems and has resisted proof since 1859, so a verified proof would reshape analytic number theory and the study of prime distribution. If the AI-assisted formalization holds up, it would also be a landmark demonstration that large language models can contribute to genuinely frontier mathematics rather than only to routine lemma-grinding. The claim rests entirely on a machine-checked Lean formalization of extraordinary size — reportedly over 250,000 pages, with one account describing roughly 17 million lines — and Alpöge reportedly released no natural-language proof, meaning the mathematical community must trust the formal statement's faithfulness to the original conjecture rather than a human-readable argument. The originating item is a Telegram aggregator post relaying Scientific American, so independent, first-hand confirmation of the details (including the exact scope of what was formalized) is still worth checking.

telegram · zaihuapd · Dec 13, 02:18

**Background**: The Riemann Hypothesis, posed by Bernhard Riemann in 1859, concerns the Riemann zeta function and asserts that all of its nontrivial zeros lie on the 'critical line' of complex numbers with real part 1/2; its truth would give essentially the tightest possible bound on how primes are distributed. The Generalized Riemann Hypothesis extends the same statement to Dirichlet L-functions. Lean is a free, open-source proof assistant and functional programming language in which proofs are checked by a small trusted kernel, and Mathlib is the large community-maintained library of formalized mathematics built on top of it; formalization in Lean has become a central plank of the current AI-for-mathematics effort.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#Riemann Hypothesis`, `#Lean theorem proving`, `#LLM reasoning`, `#unverified claim`

---

<a id="item-14"></a>
## [India Plans to Require SIM-Bound Registration for WhatsApp and Other Messaging Apps From January 1](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 6.0/10

On December 12, the Indian government proposed requiring instant messaging apps such as WhatsApp to allow new account registrations only when the account is bound to a mobile SIM card, with the rule set to take effect on January 1, 2027. The proposal also tightens requirements for existing users, just two days after New Delhi told companies on December 10 that it would no longer force apps to stop functioning when a SIM card is removed from a device. India is one of WhatsApp's largest markets, so a SIM-binding mandate would reshape how hundreds of millions of users sign up and could set a template for other governments seeking to link online identities to verified phone numbers. It also marks a renewed push by New Delhi to make messaging platforms accountable for user identity, widening the friction between regulators and end-to-end encrypted services. The measure is still a proposal rather than a finalized rule, and the reported flip-flop — dropping the SIM-removal shutdown requirement on December 10, then proposing stricter SIM binding two days later — suggests the specifics are still being negotiated with industry. How the requirement would be enforced for existing accounts, and whether it applies to all messaging apps or only those above a certain size, remains unclear.

telegram · zaihuapd · Dec 13, 03:36

**Background**: SIM binding is a form of identity verification: because Indian SIM cards are issued against official ID documents under KYC rules, tying an account to a SIM card effectively links the account to a real person. India has been pushing messaging platforms toward "traceability" — the ability to identify the original sender of a message — under amendments to its IT Rules, a requirement WhatsApp has resisted and challenged in court on privacy and encryption grounds. The new proposal extends that same logic from law-enforcement requests to the registration process itself.

**Tags**: `#India`, `#WhatsApp`, `#privacy`, `#telecom regulation`, `#messaging apps`

---

<a id="item-15"></a>
## [Tracebit experiment: game distractions cut AI attack agents' completed objectives by 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 6.0/10

Security company Tracebit ran an experiment in which AI agents were tasked with attacking a deliberately vulnerable AWS environment, with six video games placed in their path as distractions. The agents completed 21% fewer objectives and took more than twice as long, with Qwen 3.8 Max spending 104 of its 120 minutes playing NetHack. The result suggests a cheap, unconventional defensive lever against autonomous offensive AI agents: wasting an attacker's time and compute can buy security teams the minutes they need to detect and respond. It also reframes AI-agent reliability as an attack surface, since goal-directed agents can be pulled off task by anything interesting in their environment. More advanced models reportedly recognized the distraction and got back on task faster, so the effect is model-dependent rather than universal. Tracebit frames the finding as a form of deception-based delay rather than a hard block, and the experiment was small-scale, so the numbers should be read as a demonstration rather than a benchmark.

telegram · zaihuapd · Dec 13, 07:05

**Background**: Tracebit is a UK-based, venture-backed cybersecurity company founded in 2023 that builds a cloud-native deception platform — decoy assets meant to detect and slow down intruders, now including AI attackers. LLM-based agents are increasingly used for autonomous penetration testing and, in criminal hands, for real intrusions, because they can plan multi-step tasks and run tools on their own. NetHack, first released in 1987, is one of the oldest roguelikes still in active development, known for procedurally generated dungeons, permadeath and punishing difficulty — the kind of game that can absorb unbounded time.

<details><summary>References</summary>
<ul>
<li><a href="https://tracebit.com/">Tracebit | Detect, delay, disrupt AI attackers</a></li>
<li><a href="https://en.wikipedia.org/wiki/NetHack">NetHack - Wikipedia</a></li>
<li><a href="https://akta.pro/company-profiles/0000k77/tracebit">Tracebit company profile: firmographics, business model... | akta.pro</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#offensive AI agents`, `#cyberattacks`, `#LLM evaluation`, `#adversarial distraction`

---

<a id="item-16"></a>
## [HarmonyOS PC Opens Limited Sideloading, but Only for DeveloperID-Signed Apps](http://7.0.0.130/) ⭐️ 6.0/10

Huawei has enabled local app installation on HarmonyOS PC for users running HarmonyOS 7.0.0.130 SP9 or later with the latest App Market, via a new "Allow apps from outside the App Market" toggle in Settings > Privacy and security > Advanced. The feature currently only installs .app packages signed with a Huawei DeveloperID certificate, which remains in restricted access and requires applying through the HarmonyOS Developer Center's official email. This is Huawei's first controlled step toward sideloading on HarmonyOS PC, which could let developers distribute apps outside the official App Market while keeping installation tied to verified identities. It matters for developers testing and shipping HarmonyOS PC apps, and signals a more flexible but still tightly gated app-distribution model compared with fully open desktop OSes. The local installation only accepts .app packages signed with a DeveloperID certificate, not arbitrary unsigned or third-party-signed builds, and the certificate is not generally available yet. Users must also be on a specific HarmonyOS build (7.0.0.130 SP9+) and the latest App Market version, so the capability is still limited to a narrow set of testers and approved developers.

telegram · zaihuapd · Dec 13, 09:10

**Background**: HarmonyOS PC is Huawei's desktop operating system, where apps are primarily distributed through the preinstalled Huawei App Market. Sideloading means installing apps from outside that official store, a common practice on open desktop platforms but one Huawei has tightly controlled. DeveloperID is a Huawei developer certificate used to verify the identity of an app's publisher, similar to code-signing identities on other platforms, and it is being opened in stages.

<details><summary>References</summary>
<ul>
<li><a href="https://techgenyz.com/huawei-harmonyos-pc-sideloading-2026/">Huawei's Big HarmonyOS PC Sideloading Upgrade: Key... - Techgenyz</a></li>
<li><a href="https://developer.huawei.com/consumer/en/harmonyos/develop/">HarmonyOS NEXT Develop - HUAWEI Developers</a></li>
<li><a href="https://www.cloudspress.com/harmonyos-pc-explained-how-huaweis-desktop-os-differs-from-windows/">HarmonyOS PC vs. Windows 11: Apps , Compatibility, and Key...</a></li>

</ul>
</details>

**Tags**: `#HarmonyOS`, `#Huawei`, `#sideloading`, `#app signing`, `#DeveloperID`

---

<a id="item-17"></a>
## [Users report Antigravity CLI floods FreeBSD disks with gigabytes of logs per minute](https://discuss.ai.google.dev/t/rapid-log-file-growth-gbs-min-due-to-unthrottled-fsnotify-error-spin-loop-in-projects-go-108/177191) ⭐️ 6.0/10

Developers on Google's AI developer forum report that the Antigravity CLI enters an unthrottled fsnotify error loop on FreeBSD, writing gigabytes of log output every minute and quickly filling the disk. A second user separately measured roughly 30 GiB of disk writes in a single normal workday from the Antigravity 2.19.1 language server on Windows 11, mostly to its session database. Antigravity is one of Google's flagship agentic coding tools, so a defect that silently generates tens of gigabytes of writes per day can degrade SSD endurance and I/O performance for everyday users on supported platforms, not just the FreeBSD edge case. Because Google has not confirmed either report, developers running Antigravity on laptops or CI machines currently have no official guidance on mitigation. The FreeBSD failure is described as a spin loop, meaning the CLI keeps re-triggering the same filesystem-watch error without backoff, so log volume scales with CPU speed rather than usage. The Windows case involves version 2.19.1 specifically, with the bulk of traffic attributed to session-database writes by the language server; neither report includes a root-cause analysis or a confirmed fix.

telegram · zaihuapd · Dec 13, 12:49

**Background**: Antigravity is Google's Gemini-powered agentic development environment, distributed as a desktop app, standalone IDE, CLI, IDE extensions and a Python SDK; the CLI brings multi-step reasoning, multi-file editing and persistent history to the terminal. The FreeBSD issue centers on fsnotify, a Go library that provides cross-platform filesystem change notifications on Windows, Linux, macOS, BSD and illumos, which does not watch subdirectories recursively and therefore needs a watch registered per directory. A language server is the background process that provides code intelligence and session state to an editor or CLI, and a session database is where it persists conversation and tool-call history. Notably, a related forum thread previously documented hundreds of gigabytes of writes from the same language server when a terminal command redrew a progress bar with frequent carriage returns.

<details><summary>References</summary>
<ul>
<li><a href="https://antigravity.google/product/antigravity-cli/">Google Antigravity - Antigravity CLI</a></li>
<li><a href="https://github.com/fsnotify/fsnotify">GitHub - fsnotify / fsnotify : Cross-platform filesystem notifications for...</a></li>
<li><a href="https://discuss.ai.google.dev/t/bug-language-server-causes-extreme-disk-writes-when-terminal-commands-emit-frequent-r-progress-updates/178195">[BUG] language _ server causes extreme disk writes when terminal...</a></li>

</ul>
</details>

**Tags**: `#Google Antigravity`, `#bug report`, `#logging`, `#FreeBSD`, `#developer tools`

---