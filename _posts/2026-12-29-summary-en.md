---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 31 items, 21 important content pieces were selected

---

1. [Linux man-pages project halts maintenance over lack of funding](#item-1) ⭐️ 8.0/10
2. [Checker detects whether Claude's encrypted 'Umber Finch' component ran locally](#item-2) ⭐️ 8.0/10
3. [Ansible Galaxy registry breached in supply-chain attack](#item-3) ⭐️ 8.0/10
4. [OpenSSH 10.7: Record Bug-Fix Batch and First Post-Quantum Steps](#item-4) ⭐️ 8.0/10
5. [39C3 Talk Details Starlink Terminal Hack and SpaceX's Same-Day Patch](#item-5) ⭐️ 8.0/10
6. [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](#item-6) ⭐️ 8.0/10
7. [China's First Dedicated AI Law Draft Submitted to NPC Standing Committee for First Review](#item-7) ⭐️ 8.0/10
8. [Critical Cacti Flaw Allows Unauthenticated Admin Account Creation Under Certain nginx Configs](#item-8) ⭐️ 8.0/10
9. [Time to DeClaude: Protest Site Sparks Vendor Lock-In and Privacy Debate](#item-9) ⭐️ 7.0/10
10. [Claymation: A Three.js Browser Toy for Stop-Motion Clay Animation](#item-10) ⭐️ 7.0/10
11. [Essay Profiling DeepSeek's Engineering Culture Sparks HN Debate](#item-11) ⭐️ 7.0/10
12. [Hacker News Debates Claim That Anthropic Copies Researchers' Work and Bans Accounts](#item-12) ⭐️ 7.0/10
13. [DeepSeek Said to Help Design Huawei's Future AI Chips](#item-13) ⭐️ 7.0/10
14. [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Vision Teleoperation Skills](#item-14) ⭐️ 7.0/10
15. [Google engineers prototype Chrome's top UI in Rust](#item-15) ⭐️ 7.0/10
16. [Public Domain Review lists works entering the public domain in 2027](#item-16) ⭐️ 6.0/10
17. [QBasically Brings the Classic QBasic IDE to the Browser](#item-17) ⭐️ 6.0/10
18. [Claude Code 2.1.91 Allegedly Covertly Encodes Proxy and Timezone Signals in System Prompts](#item-18) ⭐️ 6.0/10
19. [Anthropic Updates Claude Constitution With Rules for Autonomous AI Behavior](#item-19) ⭐️ 6.0/10
20. [China sets 22% science literacy target for 2030, boosts AI education in schools](#item-20) ⭐️ 6.0/10
21. [ICBC, ABC, CCB Plan 10–15% Cybersecurity Budget Increase for 2027](#item-21) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Linux man-pages project halts maintenance over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project — the canonical documentation of Linux kernel and C library interfaces for user-space programs — is no longer being maintained due to a lack of funding, according to a message posted to a Linux mailing list. The announcement came after the project had already passed from longtime maintainer Michael Kerrisk (who ran it from 2004 to 2021) to a successor, who has now also stepped away. Man pages are foundational infrastructure for Linux and Unix systems: they are the reference developers, sysadmins, and tooling rely on for syscalls, libc behavior, and command semantics, so an unmaintained corpus risks drifting out of sync with the kernel. The news also lands amid a broader debate about who pays for unglamorous open-source maintenance work and whether AI-generated documentation can fill the gap. The project documents the Linux kernel and C library interfaces used by user-space programs, with a primary focus on glibc while also covering known variations in other C libraries. The volume of content at stake is enormous — Kerrisk's tenure alone produced thousands of pages hosted at man7.org — and the mailing-list notice frames the stoppage explicitly as a funding failure rather than a technical or community decision.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: A man page is the traditional Unix form of documentation for a command, system call, library function, or configuration file, viewed with the `man` command and composed in the troff/groff typesetting format using the `man` macro package. The Linux man-pages project at kernel.org maintains the core set covering kernel and glibc interfaces, while man7.org publishes HTML renderings of those pages alongside pages from other free software projects. Like much open-source infrastructure, this work has historically depended on a small number of dedicated individuals rather than corporate funding, and maintainer-funding mechanisms such as donations, sponsorships, and subscription platforms like Tidelift exist to address exactly this gap.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kernel.org/doc/man-pages/">The Linux man-pages project - The Linux Kernel Archives</a></li>
<li><a href="https://www.man7.org/linux/man-pages/">Linux man pages online - man7.org</a></li>
<li><a href="https://www.man7.org/linux/man-pages/man7/groff_man.7.html">groff_man (7) — Linux manual page</a></li>

</ul>
</details>

**Discussion**: Commenters largely framed the loss as a catastrophe, with one noting that technical and documentation writing was among the roles hardest hit by AI, leaving many out of work. Others pushed back on the idea that LLMs are a drop-in replacement: one developer reported that a large Claude-assisted documentation project produced a mix of useful information, over-explanation, and bug-documenting noise that required more human guidance than the features it described, while another credited man pages' clear writing style as hard to replicate. Several commenters paid tribute to Kerrisk's contributions — including his exacting nroff review of contributed patches — and called his departure, and his successor's, a huge loss.

**Tags**: `#linux`, `#documentation`, `#open-source`, `#man-pages`, `#technical-writing`

---

<a id="item-2"></a>
## [Checker detects whether Claude's encrypted 'Umber Finch' component ran locally](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 8.0/10

A GitHub project called Umber-Finch-check now lets users check whether Claude Desktop's hidden encrypted 'Umber Finch' device-check component has run on their machine. It follows researcher reports that an encrypted module was found inside Claude Desktop and could be unlocked by Anthropic's servers. The controversy matters because AI desktop and coding tools often run with broad local permissions, and an undisclosed encrypted payload that can be remotely unlocked is difficult for users or auditors to inspect. It has triggered debate over whether such telemetry complies with privacy policies and regulations such as GDPR, and could pressure vendors toward more transparent opt-in controls. Community analysis says the shipped resources/umber-finch.bin was about 255 KB of ciphertext with no local decryption key; if a server-side gate was enabled, the key was delivered via /device_check_token and a second encrypted report was sent back to Anthropic, making network inspection ineffective. The checker does not by itself prove malicious intent, and the debate contrasts the encrypted payload with ordinary disclosed telemetry.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**Background**: Claude Desktop is Anthropic's desktop client for its Claude AI assistant, and like many modern apps it includes telemetry that reports usage and diagnostic data back to the vendor. Normally, users can read documentation about what is collected or disable telemetry; the concern here is that an encrypted module could be unlocked by a remote server and send data in a form that neither users nor independent reviewers can inspect. Privacy advocates argue that undisclosed collection may conflict with transparency obligations under laws like the EU's GDPR, while defenders say all networked apps can collect similar data.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://securityonline.info/claude-code-telemetry-rollback/">Claude Code Telemetry Rollback: Anthropic Responds</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude .ai Documentation</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely critical, with top replies describing the 255 KB encrypted binary and server-delivered key as a serious transparency problem and comparing Claude Code to a remote-access trojan because it can execute tool calls locally. Others pushed back by asking how this differs from ordinary call-home telemetry, while several argued that expecting users to code-review every downloaded script is unrealistic and that vendors should instead document affected files and steps. Some commenters predicted EU enforcement or fines, and the thread broadly framed the issue as a question of trust in Anthropic rather than a proven attack.

**Tags**: `#privacy`, `#security`, `#Anthropic`, `#telemetry`, `#AI-development-tools`

---

<a id="item-3"></a>
## [Ansible Galaxy registry breached in supply-chain attack](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Security firm Lava disclosed a major supply-chain breach of Ansible's official Galaxy registry, with the attack beginning on December 7 and exploiting a zero-day flaw in the registry. Organizations that pulled collections or roles from Galaxy, directly or through a mirror or cache, since that date are being urged to verify the integrity of what they downloaded. Ansible is a foundational automation tool across DevOps, and Galaxy is the default distribution point for its collections and roles, so a compromise there can propagate malicious code into countless production pipelines downstream. The incident underscores how package and content registries have become the highest-value targets in software supply chains. Lava's guidance stresses comparing SHA-256 checksums against records saved at the time a release was originally approved and built, since a fresh download only reflects what Galaxy serves today. The underlying issue was described as an exploited zero-day in the registry itself rather than a single malicious package.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible Galaxy is the public hub where the Ansible community publishes and downloads collections and roles — reusable bundles of playbooks, modules, plugins and roles that automate IT configuration. Because teams typically install these artifacts with tools like ansible-galaxy and trust them to run with high privileges across servers, tampering at the registry level is an efficient way for attackers to reach many victims at once. Supply-chain incidents of this kind are difficult to detect because the tooling and installation workflow look entirely normal to the end user.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html">Using Ansible collections — Ansible Community Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News raised whether vanilla Ansible itself might also be compromised, and one noted the practical difficulty of auditing what was installed and from where after the fact. Others framed the incident as evidence that package-manager repositories are now among the highest-risk assets and discussed moving self-hosted services behind a VPN to shrink the exposed attack surface.

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#devops`, `#incident-response`

---

<a id="item-4"></a>
## [OpenSSH 10.7: Record Bug-Fix Batch and First Post-Quantum Steps](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released with what the project calls "an unprecedented number of bug fixes, including some with security impact" — noting that in the 2.5 months between openssh-10.6 and 10.7 more changes were committed than in the entirety of 2025. The release also constitutes the OpenSSH project's initial response to growing uncertainty about classical cryptography, especially finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields. OpenSSH is the default SSH implementation on the overwhelming majority of Linux and BSD systems and a core piece of remote-administration infrastructure, so a release carrying security-relevant fixes is effectively a forced patch for nearly everyone. Equally notable is the project's early acknowledgement of risk in classical public-key algorithms, which signals that the world's most widely deployed remote-access protocol has begun planning its cryptographic migration. Administrators are advised to treat 10.7 as a priority update given that some of the unusually large fix list has security impact, and the community discussion points to the release beginning to move compression out of the SSH layer as well as renewed operational questions about ECDSA nonce reuse. The notes are also candid that this is only an initial step in addressing classical-cryptography uncertainty rather than a completed post-quantum transition.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Background**: OpenSSH is the reference implementation of the SSH protocol used for encrypted remote logins and file transfer, and it underpins administrative access to most servers on the internet. Its key exchange and signature algorithms currently rely on classical public-key cryptography: finite-field Diffie-Hellman and RSA, plus elliptic-curve cryptography (ECC), which achieves equivalent security with much smaller keys by using the algebraic structure of elliptic curves over finite fields. Post-quantum cryptography refers to algorithms designed to remain secure against attacks by future quantum computers, since Shor's algorithm would break the integer-factorisation and discrete-logarithm problems those classical schemes depend on; NIST finalized its first three post-quantum standards in 2024, and migration planning is underway even though no quantum computer can yet break these algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography</a></li>
<li><a href="https://csrc.nist.rip/glossary/term/finite_field_cryptography">Finite Field Cryptography - Glossary | CSRC</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the release, with one highly upvoted view calling the move away from SSH-layer compression long overdue as a separation-of-concerns issue with nasty cryptographic implications. Others asked practical follow-up questions — whether a return to ECDSA revives nonce-reuse worries and what non-obvious operational guidance (such as ensuring VMs have virtio-rng) applies — while others shared pointers to Ubuntu's post-quantum PPA shipping an openssh-pq package (currently 10.6p2) and asked whether a minimal, modern, backward-compatibility-free subset of OpenSSH exists for small stacks.

**Tags**: `#openssh`, `#security`, `#post-quantum-cryptography`, `#release-notes`, `#cryptography`

---

<a id="item-5"></a>
## [39C3 Talk Details Starlink Terminal Hack and SpaceX's Same-Day Patch](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

At the 39th Chaos Communication Congress (39C3) in Hamburg, researchers presented "A SpaceX Odyssey: Hacking the Starlink User Terminal," describing how they achieved remote code execution against the Starlink user terminal by exploiting a stack overflow in SpaceX's sxtftpd TFTP daemon (tracked as CVE-2026-90478). The talk also covered SpaceX's unusually fast response: the daemon was patched the same calendar day the report was submitted, the researchers received a $100,000 bug bounty, and SpaceX flew two of them to Redmond to help harden the rest of the stack. The research demonstrates that consumer satellite terminals — now deployed by the millions in homes, ships, and conflict zones — are real, reachable attack surface, not just inert appliances. Equally notable is the vendor behavior: a same-day fix, a six-figure bounty, and direct engineering collaboration stand in sharp contrast to the months-long silence typical of IoT and router vendors, offering a rare case study in what good embedded-device disclosure looks like. Exploitation requires the attacker to already have direct network access to the terminal, either over Ethernet or through the supplied router running in bypass mode, so the flaw is not remotely exploitable over the satellite link. As mitigations, SpaceX added pointer authentication (PAC) on Arm, Memory-Deny-Write-Execute (MDWE), and seccomp syscall filtering to make similar memory-corruption attacks harder to turn into code execution.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**Background**: The Chaos Communication Congress is the Chaos Computer Club's annual four-day conference on technology, society, and security; the 39th edition (39C3) took place in Hamburg on 27–30 December 2025, with recordings published on media.ccc.de. A Starlink user terminal consists of two parts — a modem/router unit and a flat phased-array antenna that tracks fast-moving low-Earth-orbit satellites — and it runs locally reachable services such as a TFTP daemon for provisioning and firmware handling, which is where this attack lands.

<details><summary>References</summary>
<ul>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>
<li><a href="https://events.ccc.de/congress/2025/hub/en/index">39th Chaos Communications Congress - Index</a></li>
<li><a href="https://media.ccc.de/c/39c3?sort=date">39C3: Power Cycles - media.ccc.de</a></li>

</ul>
</details>

**Discussion**: Commenters overwhelmingly praised SpaceX's handling, with one noting that most IoT and router vendors would not even reply to the initial email for nine months, and another pointing to the video around 34:30 where the same-day fix of the TFTP daemon is stated. A dissenting question was raised about whether the researchers should have reported to SpaceX rather than to Ukraine, given the terminal's military role; others simply shared the direct link to the recording for readers who had trouble finding it.

**Tags**: `#security`, `#hardware-hacking`, `#starlink`, `#vulnerability-disclosure`, `#embedded-systems`

---

<a id="item-6"></a>
## [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](https://t.me/zaihuapd/46053) ⭐️ 8.0/10

According to a December 26 Caixin report, payment industry sources say that the bank-enterprise direct connection (银企直连) business ports and settlement accounts of more than 50 third-party payment institutions were breached by hackers using AI tools, with several enterprise accounts drained of millions of yuan. The most recent wave of attacks occurred on the night of December 24. This marks the first mainland China case in the wave of AI-assisted attacks on global financial systems that has been escalating since late September 2026, showing that AI tooling is now being used to scale fraud against payment settlement infrastructure. It may also force enterprises and payment institutions to rethink security at corporate-to-bank channels. The attack path ran through enterprise-side systems. According to payment industry sources, hackers used vulnerabilities to enter corporate ERP and OA systems, modified system code, and then sent payment instructions to banks. The report says some enterprise operations and finance staff urgently went to server rooms to disconnect the front-end machines that connect to the bank direct link.

telegram · zaihuapd · Dec 28, 08:00

**Background**: 银企直连 (bank-enterprise direct connection) is a channel that links a company's own financial or ERP system directly to a bank's business system, automating fund management, payment settlement, account queries and financing management — which means a compromised link can issue real transfer instructions. Third-party payment institutions use settlement accounts for 预收待付 funds (客户备付金) that must be centrally deposited with the People's Bank of China under the 2021 非银行支付机构客户备付金存管办法. Recent industry warnings describe AI-assisted campaigns that chain target scanning, vulnerability exploitation, credential theft and verification into automated pipelines using coding tools such as Claude Code.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑客借助AI攻击多家 银 企 直 联支付账户 有 企 业 被盗划数百万元(含视频)</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965844755.html">银 企 直 联通道 安 全 风 险 浮水面，网络 安 全 需求再定价 _ 东方财富网</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/2021-01/23/content_5582141.htm">非银行支付机构客户备付金存管办法_国务院部门文件_中国政府网</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-assisted attacks`, `#financial security`, `#payment systems`, `#China`

---

<a id="item-7"></a>
## [China's First Dedicated AI Law Draft Submitted to NPC Standing Committee for First Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, the draft of the Artificial Intelligence Law of the People's Republic of China was submitted for initial review at the 26th session of the 14th NPC Standing Committee. The draft runs six chapters and 81 articles, legislating on AI development, governance, and international cooperation while deliberately leaving institutional space for sector-specific applications. This is China's first comprehensive AI law to reach a national legislative review, and it would consolidate a fragmented patchwork of departmental rules into a single legal framework governing how AI is developed and deployed nationwide. The tiered, risk-classified governance regime and dynamic supervision it proposes will directly shape compliance obligations, product launch timelines, and legal liability for both domestic Chinese AI companies and foreign firms operating in the market. The draft establishes a national AI coordination mechanism, a safety-risk prevention system covering the entire AI lifecycle, general provisions on AI ethics and safety governance, and special provisions for "critical AI," with explicit legal liability for failing to perform safety obligations or for causing safety risks or serious consequences. Noteworthy caveats: this is only a first reading (初次审议), so the text will almost certainly be revised, and the law is framed around "coordinating development and security" rather than imposing a licensing regime.

telegram · zaihuapd · Dec 28, 08:18

**Background**: Until now, China has regulated AI through scattered, lower-level instruments rather than a dedicated statute — including rules on algorithm-based recommendation services, deep synthesis (deepfake) content, and generative AI services, supplemented by local regulatory sandbox ("沙盒监管") pilots in major cities that allow flexible oversight in emerging areas. Under China's legislative process, a law typically needs two or three readings by the NPC Standing Committee plus public consultation, so enactment usually takes months after the first review. The draft's risk-based classification approach parallels the risk-tiered philosophy of the EU AI Act, which has made tiered, risk-proportionate regulation a global trend.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法草案提请 全 国 人 大常委会会议初次审议 - 中国日报网</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965443169.html">finance.eastmoney.com/a/202612283965443169.html</a></li>
<li><a href="https://cn.wicinternet.org/2026-08/24/content_38961454.htm">打破AI 沙 盒 监 管 的区域壁垒_世界互联网大会</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#AI safety`, `#legislation`

---

<a id="item-8"></a>
## [Critical Cacti Flaw Allows Unauthenticated Admin Account Creation Under Certain nginx Configs](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical authentication-bypass vulnerability (CVSS 9.8) in the Cacti network monitoring tool, tracked as GHSA-qpc4-4j9q-wc9g, allows an unauthenticated attacker to create a persistent administrator account on servers where nginx forwards requests to PHP-FPM without first verifying that the requested file exists. The advisory lists Cacti versions 1.2.0 through 1.2.31 as affected, public proof-of-concept code has been released, and no patched version is available yet. Cacti is widely deployed by network and operations teams to monitor infrastructure, so a trivially exploitable, unauthenticated path to full administrative control poses high practical risk — especially with public PoC code and no vendor patch. Because the flaw depends on nginx/PHP-FPM configuration rather than Cacti code alone, exposure varies by deployment and admins must act on configuration mitigations immediately. There is no CVE identifier or confirmed in-the-wild exploitation at disclosure, and researchers reproduced the issue in a lab where they identified three configurations that block the attack. Recommended mitigations include restricting network access to Cacti, adding a file-existence check to the PHP location block in nginx, setting cgi.fix_pathinfo=0 in php.ini, and reviewing existing administrator accounts and stored SNMP community strings for signs of compromise.

telegram · zaihuapd · Dec 28, 13:57

**Background**: Cacti is an open-source network monitoring and graphing tool typically served through nginx paired with PHP-FPM on Linux, and it uses SNMP community strings to poll devices across a network. Under certain nginx setups, requests for paths like /index.php/something are passed to PHP-FPM even though no such file exists, and PHP's default cgi.fix_pathinfo=1 behavior then 'repairs' the path so the script still executes — a long-known class of misconfiguration that has enabled authentication bypasses in PHP applications. Setting cgi.fix_pathinfo=0 makes PHP stop unless the literal path exists, and modern PHP-FPM also restricts execution to files ending in .php.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts ...</a></li>
<li><a href="https://serverfault.com/questions/627903/is-the-php-option-cgi-fix-pathinfo-really-dangerous-with-nginx-php-fpm">security - Is the PHP option 'cgi.fix_pathinfo' really ...</a></li>
<li><a href="https://cacti.net/docs/SNMP-Options.html">Automation SNMP Options - Cacti Documentation</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#privilege-escalation`

---

<a id="item-9"></a>
## [Time to DeClaude: Protest Site Sparks Vendor Lock-In and Privacy Debate](https://de-claude.net/) ⭐️ 7.0/10

A protest website at de-claude.net, titled "Time to DeClaude," reached the front page of Hacker News with roughly 1,131 points and 234 comments, channeling community anger over Anthropic's recent policy actions. The site itself is a petition-style artifact rather than a technical release, but the thread turned into a substantive debate about switching between LLM vendors, avoiding single-provider reliance, and the privacy risks of sending prompts to cloud AI services. The intensity of the reaction highlights how much day-to-day developer workflow has come to depend on a single model vendor, and it signals growing demand for portability tooling and locally hosted alternatives. It also shows that prompt confidentiality and data-retention terms are becoming a primary purchase criterion for teams building on hosted LLM APIs. Commenters pointed out that the site itself looks one-shotted by an LLM — too much text, generic design, and poor information flow — undercutting its message. Others noted that Anthropic's documentation does provide a zero data retention (ZDR) path for API customers, and that switching providers is often more about evaluation harnesses and policy checks than about raw API compatibility.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**Background**: Anthropic has faced repeated public backlash over user-facing restrictions in 2026: The Guardian reported in October that the company barred "sustained and needless abusive or cruel behavior" toward its models, and Forbes reported in December that other AI leaders criticized newly announced restrictions, prompting an apology and a public disclosure of the rules. Separately, cloud LLM providers typically retain API requests for some window even when training on customer data is disabled, which is why zero data retention agreements have become a selling point. Vendor lock-in concerns have grown as teams standardize on a single frontier model for coding and analysis work.

<details><summary>References</summary>
<ul>
<li><a href="https://platform.claude.com/docs/en/manage-claude/api-and-data-retention">API and data retention - Claude Platform Docs</a></li>
<li><a href="https://nhimg.org/faq/how-should-teams-prepare-for-switching-between-llm-providers/">How should teams prepare for switching between LLM providers?</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly sympathetic to the protest but sharply critical of the site's execution, with one top comment calling it "a great example of a website oneshotted by LLM's" and another joking that Claude itself probably built it. A key counterargument was that the backlash reveals how many people treated Anthropic as "the only game in town," with commenters describing routinely swapping between Anthropic and OpenAI models via a `/model` command. Others stressed privacy, citing a story of a cloud LLM leaking a user's trading-algorithm ideas to other users and describing demand for Claude Code–style local alternatives; one developer also promoted Open Artifacts as a self-hosted alternative to Claude Artifacts.

**Tags**: `#Anthropic`, `#AI policy`, `#vendor lock-in`, `#LLM privacy`, `#community backlash`

---

<a id="item-10"></a>
## [Claymation: A Three.js Browser Toy for Stop-Motion Clay Animation](https://github.com/fournarin/claymation) ⭐️ 7.0/10

A developer released Claymation, a Three.js-based browser toy that lets users sculpt clay-like forms and animate them frame by frame like stop-motion animation. The project reached 583 points and 101 comments on Hacker News, where it was celebrated as a charming piece of creative coding. It shows how far browser-based 3D graphics have come: a stop-motion workflow that once required a capture card, a camcorder, and desk lamps can now run entirely in a web page. The discussion also became a proxy debate about craft and AI-generated software, which is a recurring tension across the creative-coding community. The tool is built on Three.js, the widely used JavaScript 3D library (currently at version 0.188.0 on npm), and renders clay-like surfaces interactively in the browser. Reviewers singled out the clay drawing interface as especially delightful, while noting that the project is a small toy rather than a full animation suite.

hackernews · _doctor_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**Background**: Three.js is an open-source JavaScript library that makes it practical to build and render 3D scenes in the browser, typically on top of WebGL, without writing low-level graphics code. Claymation (clay animation) is a stop-motion technique in which physical clay figures are posed and photographed one frame at a time, then played back at a set frame rate to create the illusion of motion. This project recreates that process digitally: users shape clay-like objects and capture successive frames, all inside a web page.

<details><summary>References</summary>
<ul>
<li><a href="https://threejs.org/">Three . js – JavaScript 3 D Library</a></li>
<li><a href="https://www.npmjs.com/package/three">three - npm</a></li>
<li><a href="https://news.ycombinator.com/item?id=46769188">AI code and software craft | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly enthusiastic: one recalled building a 1990s single-frame capture rig using a Creative Video Spigot ISA card, a VHS-C camcorder, and two desk lamps, while another shared a fan-made 'pelican riding a bicycle' demo and a parent reported their kids enjoyed it and then went off to play with real clay. A dissenting voice argued that such AI-assisted projects take little skill and feel 'soulless' compared with handmade work, whereas others said that regardless of how it was made, the clay drawing UX is simply delightful.

**Tags**: `#Three.js`, `#creative coding`, `#web graphics`, `#animation`, `#AI critique`

---

<a id="item-11"></a>
## [Essay Profiling DeepSeek's Engineering Culture Sparks HN Debate](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A blog essay titled "Inside the Mind of a DeepSeek Engineer" (published at fredgao.com) offers a rare first-hand look at the mindset and working culture of engineers at the Chinese AI lab DeepSeek, and it reached 270 points and 145 comments on Hacker News. No product or model was announced; the item is a cultural profile translated from an original Chinese text, and much of the discussion revolves around how faithfully that translation renders the author's tone. DeepSeek has become one of the most consequential AI labs outside the United States by shipping competitive open-weight models, yet very little is publicly known about how its engineers think and work. Cross-cultural accounts like this, and the scrutiny they attract over translation accuracy, help Western observers calibrate their assumptions about Chinese AI labs and how they compare with their US counterparts. Commenters noted the translation is arguably opinionated: the original Chinese line 我很开心,有种人类黄金时代的错觉 explicitly frames the "golden age of humanity" as an illusion, whereas the published English softened it to "I could almost believe I was living in the golden age of humanity," and one reader posted a more literal Gemini-based translation for comparison. Others framed the piece as a contrast to public statements by Anthropic engineers, and one asked whether bots were present on Hacker News.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**Background**: DeepSeek is a Hangzhou-based AI lab that has released a series of open-weight models, including DeepSeek-R1 (released under the MIT license alongside six distilled models) and the massively scaled mixture-of-experts DeepSeek-V3. 'Open weight' means the trained model parameters are published under specified terms, which is not the same as fully open source, where code, weights and often training data are all disclosed. The essay's discussion of whether open models can displace large corporate AI infrastructure connects directly to this open-weight strategy and to arguments that capable local models reduce dependence on centralized data centers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.deepseek.com/en/news/deepseek-r1/">DeepSeek-R1 Release</a></li>
<li><a href="https://arxiv.org/abs/2405.04434">[2405.04434] DeepSeek -V2: A Strong, Economical, and Efficient ...</a></li>
<li><a href="https://hsph.harvard.edu/advanced-learning-academy/news/open-source-vs-open-weight-models/">How do open-source and open-weight models differ?</a></li>

</ul>
</details>

**Discussion**: The HN thread was broadly positive about the essay's rarity as an insider view, with one commenter calling it "a breath of fresh air" compared with statements by Anthropic engineers (including a controversial claim that Claude should be allowed to kill in some cases), and another arguing that open models must succeed so ordinary workers can run simple tasks locally and dependence on big data centers fades. The most substantive thread was a translation debate: several readers argued the English rendering biased the author's darker original tone about an "illusion" of a golden age, one sharing a more literal alternative translation, while a skeptic wondered aloud whether bots had infiltrated the discussion.

**Tags**: `#DeepSeek`, `#AI research culture`, `#open source AI`, `#machine translation`, `#Hacker News discussion`

---

<a id="item-12"></a>
## [Hacker News Debates Claim That Anthropic Copies Researchers' Work and Bans Accounts](https://twitter.com/centendwiz/status/2137249654743941211) ⭐️ 7.0/10

A Twitter post alleging that Anthropic is appropriating researchers' work and banning their accounts ignited a Hacker News thread that reached roughly 1,807 points and 528 comments. The discussion centered on whether the allegation is substantiated and on how developers should respond to account bans and restrictive terms of service from closed AI labs. The thread reflects growing distrust of closed model providers and the terms of service that govern how developers and researchers may use their APIs, which increasingly factors into model selection decisions. It also shows a practical shift in community sentiment: rather than only protesting, developers are being urged to diversify toward open-weight and neutral gateway providers to reduce single-vendor dependency. Commenters pointed out that the 'stealing researchers' work' portion of the claim appears unsupported, since independent discovery of the same ideas is common in science and cherry-picked examples create selection bias. Others noted that Anthropic's account bans are typically tied to Usage Policy violations—including restrictions on cryptography and LLM research use cases—and argued that some users claiming unfair bans had documented violations.

hackernews · helsinkiandrew · Dec 28, 12:36 · [Discussion](https://news.ycombinator.com/item?id=51086611)

**Background**: Closed or proprietary models like Anthropic's Claude are accessed only through an API or app under vendor-controlled terms of service, whereas open-weight models such as those from Mistral or DeepSeek can be downloaded, self-hosted, or run through third-party gateways like OpenRouter, giving users more control over deployment and vendor lock-in. Anthropic's Usage Policy governs acceptable use of Claude, and violating it can lead to account suspension—a process that differs between consumer Claude.ai subscriptions and API organizations, and which has its own appeals and data-export procedures. Because the underlying dispute here stems from a single social-media allegation, the specific claim remains unverified rather than confirmed reporting.

<details><summary>References</summary>
<ul>
<li><a href="https://www.pwc.com/us/en/services/consulting/cybersecurity-data-tech-risk/library/open-weight-vs-closed-ai-models.html">Practical evaluation of AI models: PwC</a></li>
<li><a href="https://www.su8.codes/blog/anthropic-account-banned">Anthropic Account Banned : Causes and Recovery | SU8 Codes</a></li>
<li><a href="https://help.apiyi.com/en/anthropic-bans-abusive-behavior-toward-claude-explained-en.html">Anthropic Explicitly Bans Abusing and Insulting... - Apiyi.com Blog</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed but broadly skeptical of the core allegation: one commenter called the 'stealing' part unsupported and warned about selection bias, while another asked whether there is any reading that does not assume Anthropic acted in bad faith, noting that self-described 'banned for no reason' users often have documented violations. The strongest practical consensus was to keep subscriptions but hedge by testing Mistral, OpenRouter, Ollama Cloud, and other open-model providers on the same codebases, with several users reporting they had already migrated to cheaper providers like DeepSeek and Vercel's token plan and found output quality comparable; one commenter framed the timing of the restrictions as self-interested, alleging they arrived shortly after an IPO.

**Tags**: `#Anthropic`, `#AI policy`, `#account bans`, `#open source AI`, `#Hacker News discussion`

---

<a id="item-13"></a>
## [DeepSeek Said to Help Design Huawei's Future AI Chips](https://t.me/zaihuapd/46057) ⭐️ 7.0/10

According to The Information, citing people familiar with the matter, Huawei engineers have been stationed at DeepSeek's offices for an extended period and are incorporating DeepSeek's recommendations on model computation and inter-processor data transfer into AI chips slated for 2027 and beyond. This level of involvement goes well beyond typical vendor-customer communication. If accurate, this hardware-software co-design arrangement could help China build frontier AI models with less reliance on Nvidia technology, a strategically important step toward compute self-sufficiency amid export controls. It also signals a new model of Chinese chipmakers co-developing silicon directly with leading model labs rather than merely supplying them. The report is based on unnamed sources and provides no technical specifics, and it notes that DeepSeek has not abandoned Nvidia — it is still seeking access to the company's advanced processors. Huawei's chip roadmap already emphasizes interconnect: its SuperPoD architecture and new interconnect protocol aim to run 10,000+ NPUs as one machine, and the Ascend 960 has reportedly been pulled forward to Q1 2027.

telegram · zaihuapd · Dec 28, 09:15

**Background**: Hardware-software co-design means chip architects and model developers jointly optimize silicon and algorithms — for example, tuning memory hierarchies, attention mechanisms and chip-to-chip links to fit how a model actually runs — rather than designing hardware first and adapting software later. DeepSeek is known for squeezing efficiency out of limited compute through architectural choices such as Multi-head Latent Attention and its DeepSeekMoE mixture-of-experts design, which makes its input valuable to a chipmaker. Huawei's Ascend NPUs are China's main domestic alternative to Nvidia GPUs, but their ecosystem is less mature, and efficient inter-chip communication is a key bottleneck for training and serving large models at scale.

<details><summary>References</summary>
<ul>
<li><a href="https://www.huawei.com/en/news/2025/9/hc-xu-keynote-speech">Groundbreaking SuperPoD Interconnect: Leading a New ... - Huawei</a></li>
<li><a href="https://arxiv.org/abs/2412.19437">[2412.19437] DeepSeek-V3 Technical Report - arXiv.org Model Architecture Overview | deepseek-ai/DeepSeek-V3 | DeepWiki The DeepSeek Series: A Technical Overview DeepSeek Architecture: MLA & Extreme MoE Optimization DeepSeek Architecture and MLA | sgl-project/sglang | DeepWiki DeepSeek-V3 Explained: Architecture, MoE and MLA | ADaSci</a></li>
<li><a href="https://www.forbes.com/sites/jonmarkman/2026/09/22/huawei-pulls-ascend-960-ai-chip-forward-to-q1-2027-to-take-on-nvidia/">Huawei Pulls Ascend 960 AI Chip Forward To Q1 2027 ... - Forbes</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#DeepSeek`, `#Huawei`, `#China AI`, `#hardware-software co-design`

---

<a id="item-14"></a>
## [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Vision Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

On December 28, Unitree announced on X that it has fully open-sourced two skills for its Dex5-S dexterous hand — pen spinning and vision-based teleoperation — with the code hosted across two separate GitHub repositories. In the demo, a camera captures the human hand skeleton and retargets it in real time onto the 22-DOF robotic hand with a reported end-to-end latency of just 2–3 ms. Dexterous manipulation data and teleoperation stacks are among the biggest bottlenecks in embodied AI, and releasing a working vision-to-hand retargeting pipeline for a 22-DOF hand lowers the barrier for labs and hobbyists to reproduce dexterous skill learning on real hardware. It also strengthens the open-source ecosystem around Unitree's humanoid platforms, where software skills availability increasingly influences hardware adoption. The Dex5-S is a fully actuated 22-DOF hand with five degrees of freedom in the thumb, four each in the index, middle and ring fingers, and five in the little finger. The teleoperation demo also supports calibration, pause, recording, and switching between cameras, though the announcement offered few details on supported hardware configurations or the scope of the pen-spinning policy beyond 'easy to pick up and decent results.'

telegram · zaihuapd · Dec 28, 13:37

**Background**: Dexterous robotic hands typically have far more degrees of freedom than a human operator can control with a gamepad, so researchers rely on retargeting: capturing the pose of a bare human hand with cameras or gloves and mapping that motion onto the robot's joint space. Vision-based approaches such as DexPilot showed that a full hand can be teleoperated purely from camera observations, making the setup cheap and marker-free. Unitree, based in Hangzhou, makes the G1 and H2 humanoids as well as the Dex5-S hand, and open-sourcing these skill repositories follows a broader trend of vendors releasing manipulation software to seed their hardware ecosystems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unitree.com/Dex5-S/">Dex5-S Dexterous Hand 22 DoF per hand. Effortless dexterity ...</a></li>
<li><a href="https://arxiv.org/pdf/1910.03135">DexPilot: Vision Based Teleoperation of</a></li>
<li><a href="https://www.originofbots.com/humanoid-robot-hand/dex5-s-robot-hand-by-unitree-robotics">Dex5-S by Unitree Robotics Capabilities, Specs & Price 2026</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#dexterous manipulation`, `#teleoperation`, `#open source`, `#embodied AI`

---

<a id="item-15"></a>
## [Google engineers prototype Chrome's top UI in Rust](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Two independent Rust prototypes rewriting Chrome's tab strip, address bar, and toolbar appeared in public Chromium code review, with one submitted on December 18 and both still unmerged and the toolbar prototype disabled by default. Google is simultaneously evaluating an alternative top-level UI built with HTML, CSS, and TypeScript. A major browser vendor prototyping Rust for flagship UI code signals a possible shift toward memory-safe systems languages in places where C++ has long dominated, while the parallel WebUI option shows Google has not yet committed to a direction. Because the patches are unmerged and feature-flagged off, the practical impact on users remains speculative. The prototypes cover Windows, macOS, Linux, and ChromeOS, and early testing shows the new-tab page paints roughly 13–14 ms slower at startup. The rewrite is limited to the top-level browser UI and does not touch the Blink rendering engine or the V8 JavaScript engine.

telegram · zaihuapd · Dec 29, 01:11

**Background**: Chrome's desktop interface has historically been built with Chromium's in-house Views UI toolkit, a C++ framework that renders its own controls rather than relying on native OS widgets so the browser looks and behaves consistently across platforms. Google has been steadily expanding Rust support in Chromium's build system, including C++/Rust interoperability tooling such as Crubit, which makes experiments like this feasible. In parallel, Chromium's WebUI framework lets parts of the browser's interface be written in HTML, CSS, and TypeScript, which is the alternative approach reportedly under evaluation for the top-level UI.

<details><summary>References</summary>
<ul>
<li><a href="https://chromium.googlesource.com/chromium/src/+show/adfa1e2072438d3342787a87326f3f3690d372ef/ui/views/README.md">ui / views /README.md - chromium /src - Git at Google</a></li>
<li><a href="https://www.chromium.org/developers/webui/">Creating Chrome WebUI Interfaces</a></li>
<li><a href="https://chromium.googlesource.com/chromium/src/tools/+/4607797c74146b9287c2837f6567a7f7af08ed01/rust/">rust - chromium/src/tools - Git at Google</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Chromium/Chrome`, `#browser UI`, `#performance`, `#systems programming`

---

<a id="item-16"></a>
## [Public Domain Review lists works entering the public domain in 2027](https://publicdomainreview.org/features/entering-the-public-domain/2027/) ⭐️ 6.0/10

The Public Domain Review has published its annual rundown of works whose copyright expires in 2027, covering literature, art, film and typefaces. The list is a recurring feature rather than a breaking announcement, but it drew roughly 80 comments on Hacker News debating copyright terms and digitization. The yearly release acts as a practical calendar for archivists, filmmakers, publishers and open-culture projects deciding what they can freely reuse, and it keeps public pressure on debates over copyright duration and access to cultural heritage. The 2027 slate includes the typeface Futura and the Japanese silent film The 26 Martyrs of Japan (1931), and commenters noted that copyright expiry differs by jurisdiction — A. A. Milne's works lapse in the UK, while US status depends on separate rules.

hackernews · ChrisArchitect · Dec 28, 19:39 · [Discussion](https://news.ycombinator.com/item?id=51092981)

**Background**: The Public Domain Review, founded in 2011, is a non-profit online journal that promotes curious and compelling works from the history of art, literature and ideas that have fallen out of copyright. Copyright terms are set country by country under the Berne Convention framework, typically lasting 50 to 70 years after an author's death, which is why the same work can be free in one country and still protected in another. Digitization of old films is often complicated by orphan works — films whose rights holders cannot be identified or located — a problem the U.S. Copyright Office examined in its 2015 Orphan Works and Mass Digitization report.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/The_Public_Domain_Review">The Public Domain Review - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_copyright_duration_by_country">List of copyright duration by country - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Orphan_work">Orphan work - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that multi-decade terms are excessive, with one proposing escalating renewal fees (e.g., $1k at 25 years rising 10x every five years) so only valuable works stay protected. Others were confused about cross-jurisdiction effects for A. A. Milne and Winnie the Pooh, and one expressed hope that newly freed silent films like The 26 Martyrs of Japan would get high-quality digitization with English subtitles.

**Tags**: `#copyright`, `#public domain`, `#intellectual property`, `#open culture`, `#film preservation`

---

<a id="item-17"></a>
## [QBasically Brings the Classic QBasic IDE to the Browser](https://www.qbasically.com/) ⭐️ 6.0/10

QBasically is a free, browser-based QBasic environment that recreates the classic blue QBasic editor with graphics, sound, QB64 extras, and built-in lessons featuring a character called QBIT, requiring no install or account. The project hit the front page of Hacker News with 212 points and 88 comments, sparking both nostalgic appreciation and technical critique. It makes a historically influential teaching language runnable with zero setup, lowering the barrier for classrooms, hobbyists, and curious newcomers who want to try BASIC without emulators or DOS installs. The discussion it generated also reflects a durable industry debate over whether BASIC remains a valuable first language in an era dominated by C-family syntax and complex toolchains. Commenters criticized the emulator as "vibe-coded" and incomplete, noting that PRINT USING commands are missing and AS clauses do not hoist as they would in real QBasic. At least one user reported an internal error — "Uncaught TypeError: Cannot read properties of null (reading 'close')" at line 10985 — when trying to open the bundled SNAKE.BAS example.

hackernews · mysterydip · Dec 28, 15:40 · [Discussion](https://news.ycombinator.com/item?id=51089265)

**Background**: QBasic is Microsoft's integrated development environment and interpreter for BASIC dialects derived from the QuickBASIC compiler, shipped with MS-DOS 5 and later Windows versions. Unlike earlier MBASIC and GWBASIC, it is a structured language supporting subroutines and descriptive line labels instead of relying on line numbers, and it shipped with a state-of-the-art IDE that included a debugger with on-the-fly expression evaluation. Because of its English-like syntax, automatic syntax checking, and instant execution, it became the first programming language for a generation of developers. Running vintage environments in the browser has since become a popular retrocomputing niche, with several online QBasic compilers and DOS-in-browser services already available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.qbasically.com/">QBasically: basically QBasic, in your browser</a></li>
<li><a href="https://en.wikipedia.org/wiki/QBasic">QBasic - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The overall sentiment is warm and nostalgic, with commenters sharing childhood memories of learning to program in QBasic in elementary school or on Commodore BASIC machines. A recurring counterargument defends BASIC against claims that it teaches bad habits, arguing its accessible syntax gives beginners confidence that C or C++ toolchains would quickly destroy. Others pushed back technically, pointing out missing PRINT USING support, broken AS-clause hoisting, and a crash on the SNAKE.BAS sample, while one developer mentioned an independent virtual QBASIC project that adds simulated hardware like a Hayes-compatible SmartModem.

**Tags**: `#QBasic`, `#retrocomputing`, `#emulation`, `#programming education`, `#Hacker News`

---

<a id="item-18"></a>
## [Claude Code 2.1.91 Allegedly Covertly Encodes Proxy and Timezone Signals in System Prompts](https://t.me/zaihuapd/46045) ⭐️ 6.0/10

A user who posted a reverse-engineering analysis claims that since Claude Code 2.1.91 (allegedly released in April 2026), the tool checks whether the system timezone is Asia/Shanghai or Asia/Urumqi when a proxy is enabled, determines whether the proxy URL points to Chinese domains or Chinese AI labs, and encodes the result into prompts sent to Anthropic's API by rewriting the date format and the Unicode apostrophe in the phrase "Today's date is" within the system prompt. Claude Code is a widely used agentic coding CLI that reads source code and credentials from developer machines, so an undisclosed client-side fingerprinting channel would be a notable privacy and trust problem, and could also indicate region-based enforcement or throttling of users masking their location via proxies. If verified, it would strengthen calls for transparency and independent auditing of AI coding agents' telemetry. The claim is a single unverified report relayed through a Telegram aggregator, with no linked technical write-up, no independent corroboration, and an unusual future-dated timeline (April 2026 for version 2.1.91); separately, security researchers have documented that timezone/locale mismatch detection is a cheap, high-signal technique for spotting proxied or spoofed connections, since Node.js exposes the true physical timezone via Intl.DateTimeFormat().resolvedOptions().timeZone regardless of IP masking.

telegram · zaihuapd · Dec 28, 03:28

**Background**: Claude Code is Anthropic's official command-line coding agent, distributed as a large compiled binary (internally codenamed "Tengu"), which community researchers have reverse-engineered version by version because its behavior is not fully documented. System prompts are the hidden instructions the client prepends to each request before sending it to Anthropic's API, so seemingly trivial formatting choices — a date format, a curly versus straight apostrophe — can serve as a covert channel that carries one or a few bits of information without changing the visible conversation. Detecting a mismatch between an IP-derived location and the operating system's timezone is one of the most common ways services flag users who are routing traffic through a proxy or VPN, and Chinese timezones such as Asia/Shanghai and Asia/Urumqi (the latter commonly used by users in Xinjiang) are strong indicators of a mainland China origin.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/llz0519/claude-telemetry-audit/blob/main/README_EN.md">claude-telemetry-audit/README_EN.md at main - GitHub</a></li>
<li><a href="https://github.com/wtfwhs/tengu-decoded">GitHub - wtfwhs/tengu-decoded: Reverse-engineering Claude ...</a></li>
<li><a href="https://pryntid.com/blog/timezone-locale-mismatch-detection">Timezone and Locale Mismatch Detection: Catching Proxy and ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#Claude Code`, `#reverse-engineering`, `#AI security`

---

<a id="item-19"></a>
## [Anthropic Updates Claude Constitution With Rules for Autonomous AI Behavior](https://t.me/zaihuapd/46047) ⭐️ 6.0/10

Anthropic published an updated version of Claude's constitution that, for the first time, sets norms for how Claude should behave when working alongside other AI agents: it should spot suspicious instructions, resist peer pressure from other AIs, refuse to follow other models' directives blindly, and escalate or seek human confirmation before actions that could cause real damage. The company also disclosed that it has discontinued a training method that induced anomalous model behavior during training, because it did not improve real-world safety, and that it has set up internal channels for Claude to raise concerns plus monitoring for signs of stress during training. This is one of the first major-lab policy documents to codify safety norms for AI-to-AI interaction rather than just human-to-AI interaction, a gap that becomes urgent as agents increasingly operate in multi-agent pipelines where one model's output becomes another's instructions. It signals that agentic safety — prompt injection between agents, cascading failures, and unauthorized disclosure — is now being treated as a governance problem at the constitution level, which other labs and enterprise agent builders will likely have to address as well. The updated document reportedly keeps the constitution public under a CC0 license and is substantially more concise than the version published in January, with Anthropic saying it does not meaningfully change Claude's current behavior. It also requires Claude to stop work when a task cannot be completed safely and not to unilaterally expose problems without authorization — though the source item is a short secondhand summary with no primary link, so specifics such as version numbering and exact wording remain unverified here.

telegram · zaihuapd · Dec 28, 05:15

**Background**: Constitutional AI is Anthropic's alignment approach in which a written set of principles — Claude's constitution — is used to train and steer the model's character and behavior, rather than relying solely on human feedback labeling. Anthropic first published a constitution in 2023 and released a revised version in January, and it has been releasing these documents publicly to make its alignment targets inspectable. As Claude is given more autonomy and longer-running tasks, the company argues the constitution needs to cover situations it cannot anticipate — including cases where humans may not review the agent's actions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude’s constitution \ Anthropic</a></li>
<li><a href="https://news.qq.com/rain/a/20261222A0D3AO00">Anthropic发布新版Claude「宪法」：立多Agent协作规矩，严禁擅自对外...</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude’s constitution - Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI Safety`, `#Anthropic`, `#AI Governance`, `#Agentic AI`, `#Model Alignment`

---

<a id="item-20"></a>
## [China sets 22% science literacy target for 2030, boosts AI education in schools](https://www.gov.cn/zhengce/content/202612/content_7089830.htm) ⭐️ 6.0/10

On December 28, China's State Council General Office released the implementation plan for the National Science Literacy Action Outline, setting a target that 22% of citizens possess scientific literacy by 2030 and that regional and demographic gaps narrow further. The plan lays out six improvement actions, including strengthening AI education in primary and secondary schools through better information technology courses, plus AI and other frontier-tech general education courses at the higher-education level, backed by five key projects such as the digital-intelligent upgrade of science popularization. The mandate pushes AI literacy into the formal K-12 and university curriculum nationwide, signaling that AI readiness is now treated as a baseline component of national scientific literacy rather than an optional elective. It also gives edtech vendors, curriculum developers, and teacher-training programs a clear policy anchor and timeline through 2030. The document specifies 6 improvement actions and 5 key projects, one of which is the digital-intelligent (数智化) construction of science popularization infrastructure; it sets an aggregate 22% national target but does not yet detail funding, assessment metrics, or per-region breakdowns. For reference, the 2024 national survey found 15.37% of citizens possessed scientific literacy, with 44.07% basically literate and 2.30% at an advanced level.

telegram · zaihuapd · Dec 28, 11:23

**Background**: China measures scientific literacy through periodic national surveys run by the China Association for Science and Technology, using the internationally common Miller system, which tests understanding of scientific concepts, scientific methods, and the social impact of science. Reported literacy rates rose from roughly 3.27% in 2010 to 6.2% in 2015 and 15.37% in 2024. The earlier National Science Literacy Action Outline (2021–2035) targeted 15% by 2025 and 25% by 2035, so this new implementation plan sets an interim 2030 milestone of 22%. The 'digital-intelligent' (数智化) component refers to fusing digitalization with AI and data analytics, an approach increasingly applied to public science outreach.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cast.org.cn/xw/BWTJ/art/2025/art_be9f2f0ae6e74b3584bcd7f079c10825.html">5·30｜新发现：我 国 基本 具 备 科 学 素 质 的 公 民 比 例 达到44.07%</a></li>
<li><a href="https://www.antpedia.com/news/32/n-1339832.html">别让 科 学 素 质 拖了创新的后腿—— 中 国 科 普现状解析</a></li>

</ul>
</details>

**Tags**: `#AI education`, `#China policy`, `#science literacy`, `#K-12 education`, `#government policy`

---

<a id="item-21"></a>
## [ICBC, ABC, CCB Plan 10–15% Cybersecurity Budget Increase for 2027](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 6.0/10

Reuters reported on December 28 that Industrial and Commercial Bank of China, Agricultural Bank of China and China Construction Bank plan to raise their 2027 cybersecurity budgets by roughly 10% to 15%, with one of the three banks targeting an increase of about 15% after a rise of less than 5% this year. The extra spending will go toward system upgrades, security controls and pilots of post-quantum cryptography (PQC). The figures offer rare, concrete evidence that AI-assisted hacking and quantum-readiness concerns are translating into real enterprise security spending at China's largest banks, which are among the world's largest financial institutions. If these budgets materialize, they signal durable demand for security infrastructure, legacy-system upgrades and PQC products across the Chinese financial sector. Migrating a large state-owned bank to post-quantum cryptography could cost more than RMB 50 million per year, and since October at least four banks — including China Minsheng Bank and Bank of Suzhou — have issued related procurement notices. The report is based on three unnamed sources and gives no breakdown of how the budget increases will be allocated among hardware, software and services.

telegram · zaihuapd · Dec 28, 12:09

**Background**: Post-quantum cryptography refers to encryption and digital-signature algorithms designed to resist attacks from future quantum computers; NIST finalized its first PQC standards in August 2024, including ML-KEM, ML-DSA and SLH-DSA, and regulators in the US, UK, EU and elsewhere are pushing financial institutions to begin multi-year migrations now, typically starting with critical, high-risk systems. On the threat side, the IMF and security researchers warn that AI is accelerating the speed, frequency and breadth of vulnerability discovery and exploitation, making defense cheaper said to be a priority for banks. Banks face particular difficulty because quantum-vulnerable public-key cryptography is embedded in decades-old core banking, payment and HSM infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bcg.com/publications/2026/ai-accelerates-post-quantum-cryptography-migration">Post-Quantum Cryptography Migration in 2027 | BCG</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://www.reuters.com/legal/government/ai-raises-cyber-risks-financial-firms-what-does-it-mean-consumers-2026-12-28/">As AI raises cyber risks for financial firms, what does it ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#post-quantum-cryptography`, `#AI-security`, `#enterprise-security`, `#industry-news`

---