---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 39 items, 27 important content pieces were selected

---

1. [Internet Needs New Locks, But Don't Let the NSA Choose Them](#item-1) ⭐️ 8.0/10
2. [Draft US 'Safe AI Act' Would Impose Strict Liability on Frontier Model Developers](#item-2) ⭐️ 8.0/10
3. [Cisco Secure Email Gateway hit by actively exploited unauthenticated root RCE](#item-3) ⭐️ 8.0/10
4. [.NET Framework ASP.NET Flaw (NemesIIS) Enables Unauthenticated RCE on IIS](#item-4) ⭐️ 8.0/10
5. [Filings allege Dario Amodei approved torrenting 5M LibGen books](#item-5) ⭐️ 8.0/10
6. [HashiCorp Discloses Unauthorized Access to HCP Terraform and CI Systems](#item-6) ⭐️ 8.0/10
7. [SemiAnalysis VLSI 2026 Roundup: Advanced Nodes, High-NA EUV, CFETs, and Memory](#item-7) ⭐️ 8.0/10
8. [EU Fines Apple Over €1.8 Billion for App Store Music Streaming Antitrust Breach](#item-8) ⭐️ 8.0/10
9. [Nvidia Files Delayed 10-Q Disclosing Control Weakness, Cuts Huang's Base Salary to $1](#item-9) ⭐️ 8.0/10
10. [Meta FAIR Releases Universal Brain Model: One Encoder for Five Brain-Recording Devices](#item-10) ⭐️ 7.0/10
11. [Weight Space Labs releases Theta, a foundation model trained on neural network weights](#item-11) ⭐️ 7.0/10
12. [Oakland classroom air purifiers linked to lower student absenteeism](#item-12) ⭐️ 7.0/10
13. [Ask HN Thread Curates the Best Resources for Learning to Write Well](#item-13) ⭐️ 7.0/10
14. [LibreOffice downloads and donations surge as Europe grows wary of US tech](#item-14) ⭐️ 7.0/10
15. [Elm's 'Proofs for Free' Sparks Debate on Type Safety vs. Correctness](#item-15) ⭐️ 7.0/10
16. [LessWrong Update: AI Progress Is Running Five Months Ahead of the AI 2027 Scenario](#item-16) ⭐️ 7.0/10
17. [SwiftCrossUI Brings SwiftUI-Style Declarative UI Beyond Apple Platforms](#item-17) ⭐️ 7.0/10
18. [datasette-llama-server runs local Qwen models inside Datasette offline](#item-18) ⭐️ 7.0/10
19. [Smartphone NAND contract prices post first drop in nearly two years](#item-19) ⭐️ 7.0/10
20. [OpenAI to Add Invisible Watermarks to ChatGPT and Codex Text in the EU](#item-20) ⭐️ 7.0/10
21. [Olo: A BeOS-Inspired Desktop Environment for Linux](#item-21) ⭐️ 6.0/10
22. [Zed Moves Its GPUI Rust UI Framework Into a Standalone Repository](#item-22) ⭐️ 6.0/10
23. [datasette-llama-server-mac 1.1.1a0 bundles macOS llama-server for one-command local LLMs](#item-23) ⭐️ 6.0/10
24. [OpenAI: One ChatGPT Query Uses About 0.97 ml of Data-Center Water](#item-24) ⭐️ 6.0/10
25. [Apple's 2026 iPhone App Store rankings: ChatGPT and Gemini take the top two free spots](#item-25) ⭐️ 6.0/10
26. [Google Opens AI Ultra to Third-Party Coding Agents in 30-Day Pilot](#item-26) ⭐️ 6.0/10
27. [OpenAI adds ChatGPT Lockdown Mode and high-risk labels to counter prompt injection](#item-27) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Internet Needs New Locks, But Don't Let the NSA Choose Them](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 8.0/10

Security researcher Chris Soghoian published a blog post arguing that the internet urgently needs new cryptographic locks for the post-quantum era, but that the NSA should not be allowed to steer which algorithms get adopted. The post triggered a wide-ranging Hacker News debate about standards bodies, institutional trust, and whether independent cryptographers actually agree with the author's recommendations. The migration to post-quantum cryptography is a once-in-a-generation re-keying of the entire internet, so decisions about which algorithms become defaults affect every browser, server, VPN and messaging app. If a government signals agency with a history of secret influence over standards is seen as picking the winners, it could erode trust in the very algorithms everyone will be forced to rely on for decades. The debate centers on how much weight to give NIST's already-finalized post-quantum standards — ML-KEM (FIPS 203), ML-DSA and SLH-DSA — versus alternative or hybrid schemes, and commenters note that the author is not himself a working academic cryptographer. Sceptics counter that essentially all published academic opinion supports taking the NIST recommendations seriously, leaving the question of what concrete alternative independents actually propose.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which could break today's widely used RSA and elliptic-curve schemes. NIST ran a multi-year public competition to standardize such algorithms, producing ML-KEM (derived from Kyber) and the ML-DSA/SLH-DSA signature schemes. The NSA has historically participated in standards processes — most famously the DES S-boxes and the later Dual_EC_DRBG scandal — which is why proposals touching government-influenced standards attract suspicion.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML-KEM - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/NSA_Cryptography">NSA cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were split: one argued that the DES episode actually cuts the other way, since the NSA's mysterious S-boxes turned out to harden DES against differential cryptanalysis, and that the agency now worries more about adversaries like China exploiting any weakness. Others pushed back that the author is not an independent cryptographer and that academic consensus backs the NIST picks, while one commenter proposed a UN-style multi-state process and another dismissed the whole framing as solving the wrong problem.

**Tags**: `#cryptography`, `#NSA`, `#post-quantum cryptography`, `#internet security`, `#standards`

---

<a id="item-2"></a>
## [Draft US 'Safe AI Act' Would Impose Strict Liability on Frontier Model Developers](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 8.0/10

A draft US House bill titled the Safe AI Act, published on Rep. Sara Jacobs' official website, would impose strict liability on developers of frontier AI models and could effectively restrict the publication of open-weight models. Section 802(a)(2) makes a developer liable "regardless of the degree of care exercised" for all reasonably foreseeable injuries to third parties when the conduct was not intended by the user or by an intermediary that fine-tuned, scaffolded, or otherwise modified the model. If enacted, the bill would make releasing open-weight models a legally hazardous act in the United States, since a developer could be held liable for downstream misuse it never intended and cannot control. Critics argue this would push open-model development offshore and hand a structural advantage to foreign labs, particularly in China, while entrenching closed, API-only model providers. The liability clause carves out defamation claims but otherwise applies strict liability for reasonably foreseeable harms, and the bill defines "artificial intelligence" as any machine-based system that, for a given set of objectives, makes predictions, recommendations, or decisions influencing real or virtual environments — a definition broad enough to cover large amounts of ordinary software. It is only a draft bill posted by a single representative, not enacted law, so its language and prospects could change substantially.

hackernews · freakynit · Dec 10, 04:24 · [Discussion](https://news.ycombinator.com/item?id=50833479)

**Background**: Open-weight models are models whose trained parameters are published, so anyone can download and run or fine-tune them, even though the training code and data are usually not released — a weaker form of openness than full open source. "Frontier models" refers to the most capable models available at a given moment, typically the latest flagship releases from major labs, and in policy usage the term often implies systems above a certain capability threshold that regulators treat as unusually risky. Strict liability means a party can be held responsible for harm without any showing of negligence or intent, which is a much heavier burden than the fault-based standards usually applied to software.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://chainofthought.show/glossary/frontier-model/">Frontier Model — AI Glossary — Chain of Thought</a></li>
<li><a href="https://promptengineering.org/llm-open-source-vs-open-weights-vs-restricted-weights/">Openness in Language Models : Open Source vs Open Weights vs...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely hostile to the draft: one dissected Section 802(a)(2) to show that developers would bear liability for downstream deployment and fine-tuning by third parties, while others called the definition of "artificial intelligence" absurdly broad and warned of a chilling effect on US open-weight releases that would mainly benefit Chinese labs. Several argued the bill would be vulnerable to a First Amendment challenge from groups like the EFF or ACLU, and one commenter went further, calling for the confiscation and wiping of frontier labs' models and data on the grounds that such concentrated power is itself dangerous.

**Tags**: `#AI policy`, `#open-weight models`, `#AI regulation`, `#liability`, `#open source`

---

<a id="item-3"></a>
## [Cisco Secure Email Gateway hit by actively exploited unauthenticated root RCE](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

Cisco disclosed a critical vulnerability in its Secure Email Gateway (tracked as CVE-2026-76461, CVSS 9.8) that lets an unauthenticated, remote attacker inject arbitrary code and execute commands with root privileges on the underlying AsyncOS operating system, and the company warns it is already being exploited in the wild. Cisco has released emergency patches for the flaw. An email gateway sits directly in the mail path of an enterprise, so root-level compromise lets attackers read and exfiltrate mail in transit, silently disable security controls, tamper with logs, and pivot into the internal network. Because exploitation is already underway and no authentication is required, any internet-facing, unpatched gateway should be treated as compromised until proven otherwise. The flaw is described as an email parsing issue in AsyncOS that is reachable remotely without credentials, and fixing it requires applying Cisco's emergency update rather than a configuration workaround. Because the resulting access is root, defenders should not rely solely on appliance-side logs for detection, since those logs are exactly what an attacker with root could alter.

hackernews · wondersky · Dec 10, 00:10 · [Discussion](https://news.ycombinator.com/item?id=50831338)

**Background**: Cisco Secure Email Gateway (formerly the IronPort Email Security Appliance) is a mail security appliance running Cisco's AsyncOS that filters inbound and outbound email for spam, phishing and malware before it reaches users. Remote code execution (RCE) bugs let an attacker run their own commands on a device; 'unauthenticated' means no login is needed, and 'root' means those commands run with the highest possible privilege on the appliance's operating system. Email gateways are attractive targets because they hold a privileged network position and handle sensitive mail content, and the appliance's own 'Secure' branding does not imply the software is free of memory- or parsing-level flaws.

<details><summary>References</summary>
<ul>
<li><a href="https://www.securityweek.com/root-rce-zero-day-in-cisco-secure-email-gateway-under-active-exploitation/">Root RCE Zero-Day in Cisco Secure Email Gateway Under Active ...</a></li>
<li><a href="https://www.csoonline.com/article/4222391/critical-cisco-secure-email-gateway-zero-day-gives-attackers-root-access.html">Critical Cisco Secure Email Gateway zero-day gives attackers ...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-cisco-secure-email-gateway-rce-20260918-cs/">Cisco Secure Email Gateway Zero-Day: SQLi to Root RCE</a></li>

</ul>
</details>

**Discussion**: Commenters note this is at least the fourth root-level flaw in Cisco's email products in under a year, framing it as a systemic pattern rather than an isolated incident. Others ask how researchers even find such high-impact bugs — whether via mass scanning, fuzzing or AI-assisted analysis — and remark on the irony of a product branded 'Secure' shipping an unauthenticated root RCE.

**Tags**: `#security`, `#vulnerability`, `#rce`, `#cisco`, `#enterprise-software`

---

<a id="item-4"></a>
## [.NET Framework ASP.NET Flaw (NemesIIS) Enables Unauthenticated RCE on IIS](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

Microsoft released security updates on December 8, 2026 for CVE-2026-142748, a critical code-injection vulnerability in the ASP.NET runtime compilation pipeline (System.Web) of the legacy .NET Framework that is rated CVSS 9.8 and dubbed "NemesIIS" by its discoverers. Within a day, multiple security firms (Wiz, Huntress, Rapid7) reported active scanning and exploitation attempts against IIS servers in the wild. The flaw is unauthenticated and requires only a single crafted HTTP request to execute code with the web application's privileges, and it affects an enormous legacy install base of IIS servers still running classic ASP.NET. Because .NET Core and .NET 5+ are not affected, the exposure is concentrated in organizations that never finished migrating off .NET Framework, many of which sit in enterprise and government environments. The vulnerability is classified as improper control of code generation (CWE-94) and stems from the shared-process model used since IIS 7, where ASP.NET repeatedly calls back into IIS and attacker-controlled input can reach the runtime compilation path. Note a discrepancy in public reporting: Cloudflare's page listed no exploitation as of December 8, while the UK NCSC said it was aware of active exploitation, and even unpatched-but-unused framework features enabled by the default IIS web site can expose a server.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**Background**: The .NET Framework is Microsoft's original Windows-only runtime for ASP.NET, while .NET Core (now just ".NET" from version 5 onward) is its cross-platform successor. Classic ASP.NET compiles pages and other markup at runtime inside IIS worker processes, and that dynamic compilation pipeline is what this vulnerability subverts. "Unauthenticated RCE" means an attacker needs no credentials — just network reachability to the web server — to run their own code, typically the first step toward web shells, data theft, or lateral movement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability">CVE-2026-142748: ASP.NET Remote Code Execution Vulnerability ...</a></li>
<li><a href="https://www.rapid7.com/blog/post/etr-nemesiis-cve-2026-142748-critical-unauthenticated-remote-code-execution-in-microsoft-net-framework/">NemesIIS (CVE-2026-142748): Critical Unauthenticated Remote ...</a></li>
<li><a href="https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet">Exploitation of NemesIIS (CVE-2026-142748) Targets IIS... | Huntress</a></li>

</ul>
</details>

**Discussion**: Commenters reported real-world impact rather than hype: one noted their organization was probed solely because IIS's default web site leaves the .NET Framework enabled even though all their apps run on .NET Core, and another said a friend's company was hit the same day. Several argued managed WAFs are becoming "table stakes" for exposed web services as patching alone feels unmanageable, and developers flagged Razor Pages and WCF as the main blockers keeping teams stuck on the old Framework.

**Tags**: `#security`, `#vulnerability`, `#dotnet`, `#iis`, `#rce`

---

<a id="item-5"></a>
## [Filings allege Dario Amodei approved torrenting 5M LibGen books](https://twitter.com/i/trending/2130681329087906197) ⭐️ 8.0/10

Court filings in a copyright lawsuit allege that Dario Amodei, now CEO of Anthropic, personally approved torrenting roughly 5 million books from the shadow library LibGen while he was working at OpenAI. The allegation surfaced in litigation documents and quickly spread on social media, where the item drew hundreds of comments. The allegation ties one of the most prominent AI safety advocates to the mass-scale, legally murky data acquisition that underpins modern large language models, sharpening the debate over whether such practices constitute infringement. It also lands as AI training data copyright lawsuits against OpenAI, Meta and others move through the courts, raising questions about personal versus corporate liability. The alleged activity reportedly occurred while Amodei was at OpenAI, before Anthropic existed — a timing detail many commenters say makes the "Anthropic CEO" framing misleading. Torrenting also implies uploading or seeding data to other peers, not just downloading it, which is the crux of similar arguments in the Meta book-piracy case.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**Background**: LibGen (Library Genesis) is a "shadow library" that offers free file-sharing access to tens of millions of scholarly articles and books, operating outside copyright law in most jurisdictions. Large language models are trained on enormous text corpora, and several labs have been accused of obtaining books and articles from pirate sources rather than licensed datasets. Suits such as those brought by authors against Meta and OpenAI argue that torrenting and seeding such material infringes copyright, with defendants typically relying on fair use defenses.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Artificial_intelligence_and_copyright">Artificial intelligence and copyright - Wikipedia</a></li>
<li><a href="https://www.troveo.ai/resources/ai-training-data-lawsuits">AI Training Data Lawsuits : 2026 Case Tracker and Status | Troveo</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the headline framing, noting Amodei was an OpenAI safety researcher when the alleged torrenting happened and that calling him "Anthropic CEO" is anachronistic. Others used the story to attack copyright itself as an unjustified monopoly that blocks LLM innovation, invoked Aaron Swartz, and wondered whether courts would ever hold an individual personally liable the way any ordinary torrent user would be.

**Tags**: `#AI copyright`, `#training data`, `#LibGen`, `#Anthropic`, `#intellectual property`

---

<a id="item-6"></a>
## [HashiCorp Discloses Unauthorized Access to HCP Terraform and CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) ⭐️ 8.0/10

HashiCorp published security advisory HCSEC-2026-64 confirming unauthorized access to its CI systems, with the update revised on December 9, 2026, and the disclosure centered on HCP Terraform (formerly Terraform Cloud). According to customers in the discussion thread, Terraform Cloud runs were suspended, leaving teams unable to execute terraform applies and scrambling to export state files and migrate off the platform. HCP Terraform is a central control plane for many organizations' infrastructure-as-code workflows, so a compromise there can expose cloud credentials, state files and OIDC trust relationships, producing downstream supply-chain risk that is hard to scope. The incident is already pushing customers toward alternatives such as Spacelift and AWS Secrets Manager, making it a test case for how much trust teams place in managed CI and IaC platforms. Commenters note that the advisory appears focused on supply-chain risk to published artifacts rather than clarifying whether data exfiltration or persistent access occurred, leaving unclear whether Terraform variables holding secrets or OIDC provider/assume-role trust configurations should be treated as compromised and rotated. That ambiguity matters because Terraform stores variable values in state and plan files, and OIDC federation grants HCP Terraform the ability to assume real cloud roles without long-lived keys.

hackernews · jbrunclik · Dec 9, 17:01 · [Discussion](https://news.ycombinator.com/item?id=50825254)

**Background**: HCP Terraform is HashiCorp's hosted service for Terraform, offering remote state storage, remote runs, access controls and policy controls so teams can collaborate on infrastructure changes without running everything locally. Terraform configurations and state files frequently contain sensitive values, and the platform's OIDC federation features let it authenticate to AWS and Azure as a trusted identity, so anyone with access to the platform may inherit real cloud permissions. HashiCorp publishes security advisories under the HCSEC identifier to document vulnerabilities and incidents affecting its products.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.hashicorp.com/terraform/cloud-docs">What is HCP Terraform? - HashiCorp Developer</a></li>
<li><a href="https://developer.hashicorp.com/terraform/language/manage-sensitive-data">Manage sensitive data in your configuration | Terraform ...</a></li>
<li><a href="https://octopus.com/devops/devsecops/terraform-secrets-risks/">Risks of exposed Terraform secrets and 4 ways to secure them</a></li>

</ul>
</details>

**Discussion**: Sentiment in the thread was overwhelmingly negative: multiple customers said they are urgently migrating off HCP Terraform to Spacelift and moving Vault workloads to AWS Secrets Manager, citing poor handling and a lack of communication. Others asked the unanswered question of whether stored Terraform variables and OIDC trust connections were at risk, with one commenter summarizing the mood as assuming HashiCorp had been "100% pwned."

**Tags**: `#security`, `#terraform`, `#hashicorp`, `#supply-chain`, `#cloud-infrastructure`

---

<a id="item-7"></a>
## [SemiAnalysis VLSI 2026 Roundup: Advanced Nodes, High-NA EUV, CFETs, and Memory](https://newsletter.semianalysis.com/p/vlsi2026) ⭐️ 8.0/10

SemiAnalysis published a VLSI 2026 roundup examining TSMC A16, Intel 18A-P, Samsung SF2P, High-NA EUV stitching, CFETs, 1000-layer NAND, and 3D/Z-angle DRAM. These topics map the next few years of leading-edge logic and memory scaling, affecting foundry competition, lithography tool requirements, and AI chip roadmaps. The roundup's scope implies comparisons across gate-all-around and backside-power nodes, but the provided excerpt contains no measured PPA or yield data; High-NA EUV's smaller 26×16.5 mm² exposure field is a key reason stitching is discussed.

rss · Semianalysis · Dec 10, 02:40

**Background**: Leading-edge logic nodes are transitioning from FinFETs to gate-all-around nanosheet transistors, and TSMC's A16 is an angstrom-class node that combines nanosheets with Super Power Rail backside power delivery. High-NA EUV lithography uses 0.55 NA optics and a smaller exposure field, so large dies may need reticle stitching. CFETs stack n-type and p-type transistors vertically to continue density scaling, while 1000-layer NAND and 3D/Z-angle DRAM describe memory scaling through vertical stacking and new DRAM architectures.

<details><summary>References</summary>
<ul>
<li><a href="https://semiwiki.com/wikis/industry-wikis/🧠-tsmc-a16-process-technology-wiki/">TSMC A16 Process Technology Wiki - SemiWiki</a></li>
<li><a href="https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13177/3034393/High-NA-EUV-stitching-mask-performance-is-a-key/10.1117/12.3034393.short">High NA EUV stitching : mask performance is a key</a></li>
<li><a href="https://www.vlsi.kr/en/high-na-euv-12-inch-photomask-mask-field-stitching-en/">High - NA EUV 12-Inch Photomask: Field and Stitching Bottleneck</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#TSMC`, `#Intel`, `#EUV lithography`, `#DRAM/NAND`

---

<a id="item-8"></a>
## [EU Fines Apple Over €1.8 Billion for App Store Music Streaming Antitrust Breach](https://t.me/zaihuapd/45671) ⭐️ 8.0/10

The European Commission fined Apple more than €1.8 billion, ruling that the company abused its dominant position by using App Store distribution rules to stop music streaming developers from offering users cheaper alternatives outside the Apple ecosystem. Apple responded with a statement rejecting the findings and said it will appeal the decision. This is one of the largest antitrust penalties the EU has ever imposed on a Big Tech platform, and it directly targets the App Store business model that Apple has defended for over a decade. The ruling sets a precedent for how European regulators can treat app-store gatekeeping, which affects not only music streaming services but every developer that distributes through the App Store. EU competition chief Margrethe Vestager framed the case as a decade-long abuse in which Apple restricted developers from pointing consumers to alternative, cheaper music services outside its ecosystem, conduct deemed illegal under EU antitrust rules. Apple's rebuttal argues the Commission failed to show any concrete consumer harm, and the company is expected to challenge the penalty in EU courts, a process that could take years.

telegram · zaihuapd · Dec 9, 15:21

**Background**: Under EU antitrust law, a company with a dominant market position can be fined for abusing that position even if its conduct is not explicitly prohibited by contract. Apple's App Store has long required digital purchases inside apps to go through Apple's own payment system, with Apple taking a commission on each transaction, and the company also barred developers from steering users toward cheaper purchase options elsewhere — the practice at the heart of this case. Music streaming providers have argued that these combined rules make it hard to compete on price against Apple's own services.

**Tags**: `#反垄断`, `#苹果`, `#App Store`, `#欧盟监管`, `#音乐流媒体`

---

<a id="item-9"></a>
## [Nvidia Files Delayed 10-Q Disclosing Control Weakness, Cuts Huang's Base Salary to $1](https://www.reuters.com/technology/nvidia-ceo-huangs-salary-cut-1-year-2026-12-09/) ⭐️ 8.0/10

On Dec. 9, Nvidia filed its delayed Form 10-Q quarterly report with the SEC, disclosing that an internal investigation found a material weakness in internal control over financial reporting but did not result in misstatements in prior financial statements. A separate regulatory filing the same day showed that CEO Jensen Huang's annual base salary will be cut from $1.5 million to $1 through the end of fiscal 2028, with no additional cash or equity incentives during that period. Nvidia is a linchpin of the AI hardware boom, so a disclosed control weakness and a delayed SEC filing could draw greater investor and regulatory scrutiny of its financial reporting and governance. The $1 salary is also a highly symbolic governance move that may shape how investors view management alignment and retention risk. The compensation change was set by the board's compensation committee and accepted by Huang; the filing also notes that he forfeited about $189 million in unvested equity awards when he resigned on Nov. 11 before returning as president and CEO on Nov. 23. Nvidia said the material weakness did not lead to prior-period misstatements.

telegram · zaihuapd · Dec 10, 01:05

**Background**: Form 10-Q is a quarterly report that U.S. public companies must file with the SEC, typically due 40–45 days after the end of a fiscal quarter depending on filer status, and it contains condensed unaudited financial statements and management's discussion of results. A material weakness in internal control over financial reporting is a deficiency, or combination of deficiencies, such that there is a reasonable possibility that a material misstatement would not be prevented or detected on a timely basis; it may exist even when the financial statements themselves are not materially misstated. A $1 base salary is often used as a symbolic gesture to tie a CEO's pay more closely to performance-based equity or to signal alignment with shareholders.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Form_10-Q">Form 10-Q - Wikipedia</a></li>
<li><a href="https://www.sec.gov/about/forms/form10-q.pdf">Form 10-Q - SEC.gov</a></li>
<li><a href="https://pcaobus.org/oversight/standards/auditing-standards/details/AS2201">AS 2201: An Audit of Internal Control Over Financial Reporting That...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#corporate governance`, `#SEC filing`, `#executive compensation`, `#AI hardware`

---

<a id="item-10"></a>
## [Meta FAIR Releases Universal Brain Model: One Encoder for Five Brain-Recording Devices](https://github.com/facebookresearch/universal-brain) ⭐️ 7.0/10

Meta FAIR released the Universal Brain Model, a single foundation-model-style encoder pretrained on roughly 113,000 hours of human brain recordings spanning EEG, MEG, iEEG, fMRI and fNIRS, then adapted to the 74 tasks of its NeuralBench benchmark. Meta reports the model ranks first on every device category, with code and four sizes of non-commercial CC BY-NC weights published in the facebookresearch/universal-brain GitHub repository. Most prior neuro-AI models are built for one modality or one lab's hardware, so this demonstrates that a shared tokenizer and encoder can transfer across very different recording devices and sampling rates — a step toward the kind of general-purpose pretraining that reshaped vision and language. If the approach holds up, it could lower the cost of building brain-computer interfaces and clinical neuro-diagnostics by letting small labs fine-tune one pretrained model instead of training from scratch. The pipeline cuts recordings from each device into tokens that a single model reads, and Meta reports it decoded 71% of typed characters from MEG signals versus 63% for a task-specific baseline. Caveats matter: the weights are CC BY-NC (non-commercial) only, the headline ranking is on Meta's own NeuralBench, and the model card explicitly frames it as research rather than a clinical or diagnostic tool.

hackernews · wondersky · Dec 10, 02:39 · [Discussion](https://news.ycombinator.com/item?id=50832741)

**Background**: Brain-recording technologies differ enormously: EEG is cheap and non-invasive but noisy, MEG captures magnetic fields with better spatial resolution, iEEG is implanted directly on the cortex and far more precise, while fMRI and fNIRS measure blood-oxygen changes rather than electrical activity. Because these devices produce signals with different channel counts, time scales and noise profiles, models trained on one rarely work on another. A foundation model tries to solve this by learning a shared representation from massive unlabeled data, then fine-tuning on small labeled datasets for specific tasks such as decoding intended speech or sleep staging.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/facebookresearch/universal-brain/">GitHub - facebookresearch/universal-brain: Universal Brain ...</a></li>
<li><a href="https://aidemos.atmeta.com/universal-brain/blog/">Universal Brain Model | Meta FAIR - aidemos.atmeta.com</a></li>
<li><a href="https://cellcog.ai/blog/meta-universal-brain-model/">Meta Universal Brain Model: One AI, Five Brain Devices</a></li>

</ul>
</details>

**Discussion**: Sentiment was a mix of excitement and unease: one commenter said flatly they don't want Meta doing this, while another called it "simultaneously scary and exciting." The most substantive pushback was a clarification that the model reads brain activity, not thoughts — likened to hearing a CPU fan rather than the computation itself — plus skepticism about whether consumer hardware can capture these signals at all and open questions about what the model is actually useful for.

**Tags**: `#neurotech`, `#brain-computer-interface`, `#foundation-models`, `#meta-ai`, `#neural-signals`

---

<a id="item-11"></a>
## [Weight Space Labs releases Theta, a foundation model trained on neural network weights](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Weight Space Labs, working with the University of St.Gallen, published Theta, described as the first foundation model trained directly on neural network weights rather than text, images or code. Its largest checkpoint is a 3B-parameter transformer trained on 50,000 open-weight models curated from more than 3.2 million Hugging Face models, and it is framed as a variational autoencoder that encodes and decodes model weights. If weight-space learning works at scale, weights themselves become a new data modality that models can read, write and program, potentially changing how networks are adapted and tuned at inference time. The release drew heavy attention (533 points, 175 comments on Hacker News), signaling strong interest in alternatives to text-only pretraining pipelines. The model is technically a variational autoencoder operating over weight tensors, and commenters note that the public claim has only been demonstrated up to roughly 3B parameters, leaving scaling behavior uncertain. Skeptics also question whether a VAE trained on weights can genuinely generalize across architectures or meaningfully beat simpler approaches such as steering vectors at larger parameter counts.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**Background**: Foundation models are typically pretrained on huge corpora of text, images or code, from which they learn general-purpose representations. Weight space learning instead treats neural network weights as a data modality in its own right, so a model learns the distribution of trained networks and can generate or edit weights directly; a related idea, weight-space programming, treats weights as a program that an LLM can read and write. A variational autoencoder is a generative model that compresses inputs into a probabilistic latent space and samples from it to reconstruct or produce new outputs, which here means latent codes that decode into functional network weights.

<details><summary>References</summary>
<ul>
<li><a href="https://weightspacelabs.ai/theta/">Introducing Theta.</a></li>
<li><a href="https://github.com/weightspacelabs/theta/tree/main">GitHub - weightspacelabs/theta: Theta - a foundation model of ...</a></li>
<li><a href="https://tokenstead.ai/guides/theta-weight-space-model">Theta: a model trained on neural network weights, not text</a></li>

</ul>
</details>

**Discussion**: The thread is largely critical but engaged: commenters challenge the "foundation model" label for what is essentially a trained VAE, and several report that weight-space techniques had little effect on quantized DeepSeek and 35B models compared with the 0.8B model used in the original weight-space-programming paper, while steering vectors worked better in their tests. Others debate the broader implications, quoting Hinton on machine-to-machine communication bandwidth and asking how many of the 50,000 models are genuinely distinct.

**Tags**: `#weight-space learning`, `#variational autoencoders`, `#foundation models`, `#neural network training`, `#AI research`

---

<a id="item-12"></a>
## [Oakland classroom air purifiers linked to lower student absenteeism](https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/) ⭐️ 7.0/10

After Oakland installed air purifiers in its classrooms, the district saw a measurable drop in student absenteeism, according to a report from Oaklandside. The purifiers used in the rollout appear to be Protect/ED units (the NanoStrike line), which circulate and treat classroom air rather than relying on building ventilation. Attendance is one of the most heavily tracked outcomes in education, so a low-cost, non-disruptive hardware fix that measurably improves it is a practically significant public-health result. It also strengthens the case for treating indoor air quality as routine school infrastructure rather than an emergency measure adopted only during pandemics. Commenters noted that air purification effectiveness scales with clean-air delivery rate (CFM/CADR) relative to room volume, so it is somewhat surprising that relatively small units produced a visible effect — suggesting baseline classroom air was poor enough that even modest filtration helped. Purifiers remove particles and aerosols but do not remove exhaled CO2, which requires actual outdoor-air ventilation.

hackernews · ceejayoz · Dec 9, 21:16 · [Discussion](https://news.ycombinator.com/item?id=50828982)

**Background**: Classroom air purifiers typically use HEPA or similar filtration to strip particles, including respiratory aerosols, out of the air; how much air a unit processes per minute (its CFM or CADR rating) relative to room size determines how many effective air changes per hour it delivers. Indoor CO2 concentration is widely used as a proxy for ventilation adequacy — exhaled CO2 builds up in crowded, poorly ventilated rooms and correlates with occupant-emitted pollutants and pathogens. Standards bodies such as ASHRAE publish design guidance for educational facilities covering ventilation and indoor air quality, though many older school buildings fall short of them.

<details><summary>References</summary>
<ul>
<li><a href="https://bmjopen.bmj.com/content/15/12/e109659">Classroom air purifiers for reducing school absence... | BMJ Open</a></li>
<li><a href="https://www.ashrae.org/file+library/technical+resources/free+resources/design-guidance-for-education-facilities_version-2.0.pdf">Design Guidance for Education Facilities, Version 2 - ASHRAE</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was broadly enthusiastic but technically skeptical: one commenter was surprised such a small-CFM unit could move the needle, another argued schools need more oxygen as well as cleaner air since CO2 buildup degrades performance later in the day, and several lamented that institutions are remarkably resistant to changes that are basically known to work. Others noted that COVID was a missed opportunity to make a durable indoor-air-quality improvement, and one user described a multi-year, still-unsolved mold and air-quality problem in a vented crawlspace house to solicit building-science help.

**Tags**: `#public-health`, `#air-quality`, `#building-science`, `#hackernews-discussion`, `#education`

---

<a id="item-13"></a>
## [Ask HN Thread Curates the Best Resources for Learning to Write Well](https://news.ycombinator.com/item?id=50820868) ⭐️ 7.0/10

An Ask HN post asked where engineers can find books, courses, and examples for learning to write well, particularly technical articles for engineers and stakeholders, in an era when AI-generated and AI-edited text has degraded the reliability of search results. The thread drew 339 points and 218 comments, with commenters recommending concrete works such as Zinsser's "On Writing Well," Klinkenborg's "Several Short Sentences About Writing," Pinker's "The Sense of Style," Strunk & White's "The Elements of Style," and the U.S. Federal Plain Language Guidelines. Writing clearly is a core but often neglected skill for engineers, and the thread's framing captures a widely shared frustration: as AI slop floods the web, the informal way people used to learn style — reading good examples found via search — no longer works well. The curated list gives engineers a starting point for deliberate practice rather than generic "just read more" advice, which matters for anyone whose work involves documentation, design docs, or communicating with non-technical stakeholders. Recommendations span distinct angles: style and clarity manuals (Strunk & White, Joseph M. Williams's "Style: Lessons in Clarity and Grace," Orwell's essays), sentence-level craft (Klinkenborg, Joe Moran's "First You Write a Sentence," Jack Hart's "Wordcraft"), and practical business/technical brevity ("Smart Brevity" by VandeHei, Allen, and Schwartz, plus the Federal Plain Language Guidelines). Commenters also emphasized Gary Provost's famous passage on varying sentence length to create rhythm, and argued that writing skill transfers across domains because writing is fundamentally communication.

hackernews · mobiuscog · Dec 9, 10:29

**Background**: Ask HN is a recurring Hacker News format where users pose open questions to the community, and the comment threads often become curated resource lists that outlast the original post. "Style guides" in this context are books that teach prose clarity, sentence construction, and economy of language rather than grammar rules alone. The concern about AI-generated text is that it tends to be fluent but generic, so models trained on or examples drawn from such output risk reproducing the same flat, formulaic voice — which is why the poster specifically asks how to learn the "old ways" of writing.

**Discussion**: The thread is largely appreciative and additive rather than contentious, with commenters piling on specific titles instead of debating whether the question is valid. Kerrick supplied the most concrete list of books and guidelines, pdm55 quoted Gary Provost's passage on sentence rhythm as an illustration of what good prose sounds like, while beej71 and blackle stressed the fundamentals of reading widely and writing often, with blackle arguing that writing transfers across domains because it is fundamentally about communication and theory of mind.

**Tags**: `#writing`, `#technical-writing`, `#communication`, `#hackernews`, `#career-development`

---

<a id="item-14"></a>
## [LibreOffice downloads and donations surge as Europe grows wary of US tech](https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394) ⭐️ 7.0/10

LibreOffice has seen a sharp rise in downloads and donations, which The Register reported on December 8, 2026 as a sign that European organizations and individual users are growing more wary of depending on US-made software. The surge has prompted debate over whether the political shift is really the cause or whether other factors are inflating the numbers. The trend is a concrete market signal of Europe's "digital sovereignty" push, which could erode Microsoft Office's long-standing dominance in public-sector and enterprise procurement. If the shift is real and durable, it would affect how governments and companies choose productivity tools, where their data lives, and which vendors they trust. Commenters noted that roughly 99% of the downloads are from individuals and the underlying motivation is unknown, and that prior download records in September 2026 may have been inflated by the ChatGPT/Codex app bundling a full LibreOffice copy and by LibreOffice's own "no AI features" announcement. Replacing a desktop suite is also only part of the problem, since collaboration, email, calendars, meeting tools and enterprise policy controls remain tied to Microsoft's ecosystem.

hackernews · gsky · Dec 9, 19:55 · [Discussion](https://news.ycombinator.com/item?id=50827884)

**Background**: LibreOffice is a free and open-source office suite developed by The Document Foundation, created in 2010 as a fork of OpenOffice.org and bundling Writer, Calc, Impress, Draw, Base and Math. It supports the OpenDocument format as well as Microsoft Office file formats, and The Document Foundation estimated around 200 million active users as of 2018. The foundation positions the software for individual users and directs enterprises to ecosystem partners such as Collabora for supported, web-based deployments. "Digital sovereignty" is the policy goal of reducing dependence on foreign — chiefly US — technology providers for critical infrastructure and data.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/LibreOffice">LibreOffice</a></li>
<li><a href="https://www.libreoffice.org/">Free and private office suite, no forced AI — LibreOffice</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was largely skeptical of the article's causal framing: several commenters argued the political explanation is doubtful because the vast majority of downloads are individual and the reasons unknown, and pointed to confounders such as the ChatGPT/Codex bundle and the earlier "no AI features" publicity. Others stressed that the real barrier is structural lock-in beyond desktop apps — where data lives, how it is shared, and whether email, calendars and granular enterprise controls integrate natively — while some lamented that open source never replaced Microsoft Office despite needing no AI to reach near feature parity.

**Tags**: `#open-source`, `#LibreOffice`, `#digital-sovereignty`, `#tech-policy`, `#Microsoft-Office`

---

<a id="item-15"></a>
## [Elm's 'Proofs for Free' Sparks Debate on Type Safety vs. Correctness](https://elm-lang.org/news/proofs-for-free) ⭐️ 7.0/10

An Elm blog post titled “Proofs for Free” argues that strongly typed functional programming languages deliver implicit “proofs” of program properties whenever code typechecks, and the accompanying Hacker News thread scrutinized that claim. The exchange matters because it clarifies how far static typing can substitute for tests or formal verification, a question facing teams using Elm, Haskell, TypeScript, and Rust to catch bugs earlier. Commenters stressed that type systems prove only properties encoded in types, so they can rule out entire classes of bad states (“safety”) without showing that a program meets its intended specification (“correctness”); additional guarantees must be modeled in the types rather than assumed to come for free.

hackernews · benrutter · Dec 9, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50826406)

**Background**: Elm is a purely functional language for web browser UIs whose compiler uses static type checking and which advertises “no runtime exceptions in practice.” The Curry–Howard correspondence explains why typechecking can be viewed as proof construction: types correspond to logical propositions and well-typed programs to proofs of those propositions. Philip Wadler’s 1989 paper “Theorems for Free” similarly shows that a sufficiently polymorphic type signature constrains what an implementation can do.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Curry–Howard_correspondence">Curry–Howard correspondence - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elm_(programming_language)">Elm (programming language) - Wikipedia</a></li>
<li><a href="https://courses.cs.cornell.edu/cs3110/2021sp/textbook/adv/curry-howard.html">12.4. The Curry-Howard Correspondence · Functional ... The Curry-Howard Correspondence: Linking Programs and Proofs Curry-Howard Correspondence - Carnegie Mellon University The Curry-Howard Correspondence: when types become proofs CurryHoward: A Formal Development of the Curry-Howard ... ProofObjects: The Curry-Howard Correspondence</a></li>

</ul>
</details>

**Discussion**: The thread pushed back sharply on conflating type safety with correctness: cvoss argued the post oversells “correct,” while raphlinus identified the title as a nod to Wadler’s “Theorems for Free.” Several commenters still valued strong typing in practice — one shared production Elm experience, another said better “confidence checkers” are needed than unit tests — but the consensus was that extra guarantees depend on what the types actually encode.

**Tags**: `#elm`, `#type-safety`, `#functional-programming`, `#formal-verification`, `#static-analysis`

---

<a id="item-16"></a>
## [LessWrong Update: AI Progress Is Running Five Months Ahead of the AI 2027 Scenario](https://www.lesswrong.com/posts/f9PajMLmBYzmWzyDv/q3-5-timelines-update-looks-like-the-intelligence-explosion) ⭐️ 7.0/10

A LessWrong timelines update post argues that measured progress is running roughly five months ahead of the schedule laid out in the AI 2027 scenario, which would place an intelligence explosion around 2027. The post, titled as a Q3–Q5 timelines update, reached 162 points and drew 210 comments on Hacker News. Forecasts like these shape how AI safety researchers, labs, and policymakers prioritize work, so a claim that a widely-dismissed fast-takeoff scenario is now running late rather than early shifts the Overton window on near-term AGI expectations. The size and substance of the Hacker News debate show the topic has moved from fringe speculation to mainstream technical discussion. The update is essentially a self-audit against the AI 2027 scenario's own predictions rather than a new technical result, and commenters point out that AI 2027 was widely dismissed as absurdly fast when it appeared in April 2025, including on Hacker News. Several readers instead recommend the same authors' companion 'AI 2040' plan as a more concrete and actionable document.

hackernews · OccamsMirror · Dec 9, 13:08 · [Discussion](https://news.ycombinator.com/item?id=50822139)

**Background**: 'AI 2027' is a scenario forecast published in April 2025 by Daniel Kokotajlo and collaborators that sketches a concrete path from current AI systems to superintelligence by 2027, complete with dated milestones that supporters and skeptics can track. The term 'intelligence explosion' goes back to I.J. Good's 1965 argument that an AI capable of improving AI could trigger a recursive self-improvement feedback loop, making capability climb faster and faster. LessWrong is the community blog and forum rooted in the rationalist movement where such forecasting and AI-safety arguments are most actively debated.

<details><summary>References</summary>
<ul>
<li><a href="https://ai-2027.com/">AI 2027</a></li>
<li><a href="https://www.agifutures.org/glossary/intelligence-explosion">Intelligence Explosion: Definition & AGI Context ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/LessWrong">LessWrong - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the field's narrow notion of intelligence, arguing that much white-collar and engineering work consists of navigating social and political relationships and is grounded in the body, which forecasts largely ignore. Others said we are already in a narrow 'intelligence explosion' through swarms of agents, while a software engineer noted a split between dramatic benchmark progress and the incremental feel of everyday AI use, and one reader steered Hacker News visitors toward the more actionable 'AI 2040' plan.

**Tags**: `#AI timelines`, `#AGI`, `#intelligence explosion`, `#AI safety`, `#LessWrong`

---

<a id="item-17"></a>
## [SwiftCrossUI Brings SwiftUI-Style Declarative UI Beyond Apple Platforms](https://swiftcrossui.dev/) ⭐️ 7.0/10

SwiftCrossUI is an open-source, cross-platform declarative UI framework written in Swift that deliberately mirrors SwiftUI's API so developers can build apps for macOS, Windows, Linux and other platforms from a single codebase. Its launch site and project video drew a Hacker News discussion of roughly 206 points and 74 comments. Swift has been open source and multi-platform for years, yet Swift app developers have remained largely locked into Apple's platforms because the UI layer was Apple-only; a SwiftUI-compatible abstraction lowers that barrier and gives the Swift ecosystem a credible desktop story. It also lands amid a broader rethinking of cross-platform strategy, where developers are weighing Tauri, JUCE, ImGui and Skip instead of assuming native-per-platform is the only answer. SwiftCrossUI targets desktop platforms including Mac, Windows and Linux, which is broader than transpile-to-mobile approaches like Skip, though observers noted its website is fairly bare-bones. The open question is how far the SwiftUI-style abstraction scales: SwiftUI itself has gaps where developers must drop down to underlying AppKit/UIKit classes for text views, tables and other complex controls, and it is unclear how SwiftCrossUI handles those cases.

hackernews · frizlab · Dec 9, 13:57 · [Discussion](https://news.ycombinator.com/item?id=50822639)

**Background**: SwiftUI is Apple's declarative UI framework, introduced in 2019, in which you describe interface state and layout rather than imperatively manipulating views; it ships only on Apple's operating systems. Swift itself is open source and runs on Linux and Windows, so several projects have tried to fill the missing UI layer — Skip transpiles SwiftUI code to Android, while Tauri, JUCE and Dear ImGui offer entirely different cross-platform UI models. SwiftCrossUI's bet is that keeping SwiftUI's API shape familiar is worth more to Swift developers than adopting one of those foreign frameworks.

<details><summary>References</summary>
<ul>
<li><a href="https://swiftcrossui.dev/">SwiftCrossUI</a></li>
<li><a href="https://news.ycombinator.com/item?id=49702344">SwiftCrossUI – A cross-platform declarative UI... | Hacker News</a></li>
<li><a href="https://www.youtube.com/watch?v=EC9qVCYBVyk">SwiftCrossUI : Swift apps, everywhere - YouTube</a></li>

</ul>
</details>

**Discussion**: Sentiment was intrigued but skeptical. Several commenters questioned whether a SwiftUI-style abstraction can handle heavily customized interfaces such as the GitHub mobile app or a synthesizer, and one noted SwiftUI's own gaps around text views and tables; others asked how this differs from Skip, and one bluntly argued Apple has effectively abandoned SwiftUI, advising against greenfield projects in it.

**Tags**: `#Swift`, `#cross-platform`, `#UI frameworks`, `#SwiftUI`, `#mobile development`

---

<a id="item-18"></a>
## [datasette-llama-server runs local Qwen models inside Datasette offline](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 7.0/10

Simon Willison released datasette-llama-server, a new Datasette plugin that spawns a llama.cpp `llama-server` subprocess to serve local models which can then be prompted through the Datasette Agent plugin. In his Advent Day 9 video he demonstrates it running Qwen 3.5 4B (2.7 GB) and Qwen 4 35B-A3B (58.8 GB) against a sample `content.db` database to answer questions and build a custom dashboard with Datasette Apps. This makes AI-assisted data exploration in Datasette work fully offline once models are downloaded, removing per-token API costs and keeping sensitive datasets on the user's own machine. It also shows how Datasette's plugin architecture is turning into a platform where local LLMs can generate custom apps and dashboards, not just answer questions. The setup uses a single `uvx` command that pulls in datasette-apps, datasette-llama-server-mac (a bundled build of `llama-server`) and datasette-agent, along with the `--root --internal internal.db` flags, so no separate model-serving stack is needed. Qwen 4 35B-A3B is a sparse mixture-of-experts model that activates only about 3 billion parameters per token, which is what makes a 35B-class model practical on modest hardware even though its weights are nearly 59 GB.

rss · Simon Willison · Dec 9, 23:56

**Background**: Datasette is Simon Willison's open-source tool for exploring and publishing SQLite databases on the web, and its plugin system lets developers add new capabilities. Datasette Agent is the AI assistant plugin for Datasette, while Datasette Apps lets custom HTML applications be hosted inside Datasette; when installed together, the agent can create and edit those apps. llama.cpp is a C/C++ inference engine that runs quantized GGUF models locally, and Qwen is Alibaba's family of open-weight models.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/llama.cpp: LLM inference in C/C++</a></li>
<li><a href="https://datasette.io/blog/2026/datasette-apps/">Host applications inside Datasette with Datasette Apps</a></li>
<li><a href="https://www.mindstudio.ai/blog/qwen4-35b-a3b-strata-quantization">Qwen 4 - 35 B - A 3 B Strata Quants: Run a 35 B MoE Model ... | MindStudio</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#local LLMs`, `#llama.cpp`, `#Qwen`, `#data analysis`

---

<a id="item-19"></a>
## [Smartphone NAND contract prices post first drop in nearly two years](https://www.bloomberg.com/news/articles/2026-12-08/cracks-emerge-in-memory-supercycle-after-threats-to-ai-demand) ⭐️ 7.0/10

Bloomberg reported that contract prices for general-purpose NAND flash used in smartphones fell in November, the first decline in almost two years, while server memory prices have stopped rising and flattened out. The report frames this as the first visible crack in the AI-driven memory "supercycle" that investors had assumed would extend into the next decade. The belief that AI demand had permanently broken memory's decades-long boom-and-bust cycle underpinned trillions of dollars of gains in Asian equities and heavy hardware investment, so a price peak would force a reassessment of AI infrastructure cost curves and of the earnings outlook for Samsung, SK Hynix and Micron. Falling NAND prices would also eventually pass through to cheaper SSDs and device storage for consumers and cloud buyers. Since October, Samsung, SK Hynix and Micron have collectively shed nearly $960 billion in market value, and Bernstein analysts expect memory prices to peak within a year, with NAND flash prices starting to decline within six months. The signal is concentrated in commodity-grade mobile NAND and plateauing server DRAM rather than in the high-bandwidth memory (HBM) used by AI accelerators, so the data does not yet show AI demand itself contracting.

telegram · zaihuapd · Dec 9, 13:37

**Background**: Memory chips split into two main families: DRAM, the volatile working memory that servers and PCs use, and NAND flash, the non-volatile storage used in SSDs and smartphones. Both have historically been commodities sold on quarterly or monthly contracts, and their prices swing violently with supply — when prices rise, makers overbuild capacity, and the resulting glut crashes prices, a pattern known as the memory cycle. The "supercycle" thesis argued that AI data centers' insatiable appetite for memory, especially HBM stacked alongside GPUs, would keep demand ahead of supply for years and turn memory into a steadier, contract-backed business rather than a commodity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/research/download/RP260930FA">NAND Flash Contract Price Sep. 2026 | TrendForce</a></li>
<li><a href="https://www.elinfor.com/knowledge/nand-flash-prices-are-surging-in-2026-what-it-means-for-your-supply-chain-and-how-to-prepare-p-11312">NAND Flash Prices Are Surging in 2026 — What It Means for ...</a></li>
<li><a href="https://www.trendforce.com/research/download/RP260430EI">NAND Flash Contract Price Apr. 2026 | TrendForce</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#memory-pricing`, `#AI-hardware`, `#NAND-flash`, `#market-analysis`

---

<a id="item-20"></a>
## [OpenAI to Add Invisible Watermarks to ChatGPT and Codex Text in the EU](https://t.me/zaihuapd/45684) ⭐️ 7.0/10

OpenAI announced that in the coming weeks it will embed invisible, machine-detectable watermarks in qualifying text output from ChatGPT and Codex for users in the EU, in order to comply with the EU AI Act's content-transparency requirements. API customers can opt in to watermarking for some models, though it is off by default, and OpenAI has also opened applications for researchers and expert institutions to access its text watermark detector. This is one of the first concrete product-level implementations of the AI Act's provenance obligations by a major model provider, so it sets a precedent that other vendors selling generative AI in Europe will likely have to follow. It also gives researchers and regulators a technical handle for identifying AI-written text, while raising questions about detection accuracy and how much trust to place in watermark signals. OpenAI itself notes that watermarks have limits: they are often undetectable in short passages, and rewriting or translating the text can strip them entirely, which is why the detector is currently restricted to vetted researchers rather than the general public. Watermarking is enabled by default only for eligible EU users, while API access remains opt-in.

telegram · zaihuapd · Dec 10, 06:30

**Background**: Text watermarking embeds a hidden statistical signal in generated output so that a detection tool, typically using a secret known only to the model provider, can later flag the text as AI-generated even though it looks normal to a human reader. The EU AI Act's transparency provisions require providers of generative AI to make AI-generated content identifiable, and separately require visible labelling for deepfakes and certain public-interest content. These obligations are phased in over 2026, pushing providers toward machine-readable provenance signals rather than just on-screen disclaimers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_watermarking">AI watermarking - Wikipedia</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai">AI Act | Shaping Europe ’s digital future</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#watermarking`, `#OpenAI`, `#EU AI Act`, `#content provenance`

---

<a id="item-21"></a>
## [Olo: A BeOS-Inspired Desktop Environment for Linux](https://olo-desktop.com/) ⭐️ 6.0/10

A developer going by the handle benlm has released Olo, a new BeOS-inspired desktop environment for Linux that he built largely on his own and uses as his daily driver. The project drew 352 points and 170 comments on Hacker News, with the author appearing in the thread to describe it as a personal solution to dissatisfaction with existing Linux desktop choices. Olo adds to a small but growing wave of independent, retro-influenced Linux desktop projects that push back against the Electron-style trend of shipping web apps in skinned browser windows. It matters less as a production-ready alternative to GNOME or KDE than as evidence that a single motivated developer, aided by AI coding agents, can now assemble a visually coherent desktop environment in a short time. The author is explicit that Olo is early software with bugs and rough edges, and says he directs AI agents to fix or add features as he encounters the need. Commenters praised touches such as automatically switching dark-mode screenshots but also criticized the site's generic AI-written marketing copy.

hackernews · akka47 · Dec 9, 21:29 · [Discussion](https://news.ycombinator.com/item?id=50829167)

**Background**: BeOS was an operating system developed by Be Inc. starting with the BeBox in 1995, notable for built-in multitasking, multithreading and multiprocessor support plus a clean graphical interface; it never gained significant market share and was discontinued after Palm acquired its assets in 2001. Enthusiasts later built open-source derivatives, most notably Haiku. On Linux, the desktop environment — the window manager, panels, file manager and bundled apps layered on top of the kernel — is a separate choice from the distribution itself, with GNOME and KDE Plasma among the most widely used.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/BeOS">BeOS - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Linux_desktop_environment">Linux desktop environment</a></li>
<li><a href="https://www.howtogeek.com/696193/what-was-beos-and-why-did-people-love-it/">What Was BeOS , and Why Did People Love It?</a></li>

</ul>
</details>

**Discussion**: Sentiment was largely enthusiastic, with commenters admiring the polished, unobtrusive 90s-style UI and arguing that desktop software went wrong once apps became websites running in skinned browsers. Others flagged the obvious AI-generated marketing blurbs as off-putting, and another developer used the thread to share his own Haiku/BeOS-inspired projects, the Aizome desktop and the Sekka NixOS-based distribution.

**Tags**: `#linux`, `#desktop-environment`, `#beos`, `#open-source`, `#ui-design`

---

<a id="item-22"></a>
## [Zed Moves Its GPUI Rust UI Framework Into a Standalone Repository](https://zed.dev/blog/gpui-own-repository) ⭐️ 6.0/10

Zed announced on its blog that GPUI, the GPU-accelerated Rust UI framework that powers the Zed editor, now lives in its own dedicated repository (zed-industries/gpui) instead of being embedded inside the Zed codebase. The move is framed as opening GPUI up as a standalone framework for building native applications beyond Zed itself. Separating GPUI from the editor lowers the barrier for other Rust projects to adopt it as a general-purpose desktop UI toolkit, a space where Rust still lacks a widely agreed-upon mature option. It also signals that Zed Industries wants GPUI to be judged as a framework in its own right, not merely as an internal implementation detail of one editor. GPUI is described as combining immediate and retained rendering modes, with the gpui crate supplying views, elements, state, and rendering while a separate gpui_platform crate selects the platform-specific implementation. The announcement itself drew criticism for shipping no screenshots or component gallery, and there is already a community-maintained fork, GPUI-CE, developed independently of Zed Industries.

hackernews · vquemener · Dec 9, 19:05 · [Discussion](https://news.ycombinator.com/item?id=50827147)

**Background**: Zed is a collaborative code editor written in Rust by the team behind Atom, and GPUI is the framework its authors built to render the editor's interface on the GPU for low-latency, high-frame-rate interaction. Frameworks of this kind let developers describe UI in Rust code that is then drawn with graphics APIs rather than relying on each operating system's native widget toolkit. Until now, using GPUI outside Zed meant depending on a crate living inside the editor's monorepo, which made versioning and third-party adoption awkward. The blog post also promotes Delta, an agent-oriented development environment from the same creators.

<details><summary>References</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Zed-Splits-Out-GPUI">Zed Editor Splits Out Its GPUI Rust UI Framework - Phoronix</a></li>
<li><a href="https://github.com/zed-industries/gpui">GitHub - zed-industries/gpui: A GPU-accelerated, open-source ...</a></li>
<li><a href="https://gpui.rs/">GPUI</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly lukewarm: several complained that a graphical framework's announcement page had no screenshots or gallery, others found the accompanying Delta pitch confusing about whether it is an agent IDE or a code forge, and one developer cited lingering font and word-wrap bugs in Zed on Linux as reason to doubt the team's UI expertise. A macOS developer asked when GPUI would be preferable to Swift plus native components, while another shared a coding harness they had already built on GPUI using local JSON-RPC to a Rust agent runtime.

**Tags**: `#rust`, `#gui`, `#gpui`, `#zed`, `#developer-tools`

---

<a id="item-23"></a>
## [datasette-llama-server-mac 1.1.1a0 bundles macOS llama-server for one-command local LLMs](https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/) ⭐️ 6.0/10

Simon Willison released datasette-llama-server-mac 1.1.1a0, a Datasette plugin that bundles a freshly compiled macOS binary of llama-server from llama.cpp. With it, a single uvx command can pull datasette, datasette-apps, datasette-agent and this plugin to start a working Datasette + Datasette Agent + llama-server stack. It removes most of the friction from trying local LLMs on a Mac: no compiling llama.cpp, no hunting for the right binary, no manual wiring of a server and a UI. It also demonstrates a reusable packaging pattern in which a Python plugin ships a native binary so uvx can bootstrap an entire local-AI environment in one line. The plugin is macOS-only and still an alpha release (1.1.1a0) that bundles whatever llama.cpp binary was latest at build time, so it will drift from upstream and can break with macOS architecture or code-signing changes. Once running, it serves a UI inside Datasette for installing and running local models through Datasette Agent.

rss · Simon Willison · Dec 9, 22:58

**Background**: Datasette is Simon Willison's open-source tool for exploring and publishing data as a SQLite-backed web application, and it has a plugin ecosystem that can extend it in many directions. llama.cpp is an open-source C/C++ inference library that has become the de facto core of nearly all local inference tools, including Ollama and LM Studio, and it ships a llama-server binary exposing a simple web interface and HTTP API. uvx is part of Astral's uv toolchain and runs Python command-line tools in ephemeral environments, so chaining --with dependencies lets you compose a throwaway environment without installing anything permanently.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Llama.cpp">Llama.cpp</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/llama.cpp: LLM inference in C/C++</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#llama.cpp`, `#local-llm`, `#macos`, `#developer-tools`

---

<a id="item-24"></a>
## [OpenAI: One ChatGPT Query Uses About 0.97 ml of Data-Center Water](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) ⭐️ 6.0/10

On December 9, OpenAI published a report estimating that a single ChatGPT query consumed an average of 0.97 milliliters of data-center water, based on real ChatGPT and Codex requests from July 2026, with an additional 11 ml of water used on average at US sites for electricity generation. The company also reported that between March and July, average energy use per query fell 27% and average data-center water use per query fell 49%. This is a notable transparency milestone: hyperscalers rarely publish per-query environmental figures, and these numbers give researchers, regulators and customers a concrete basis for emissions and water accounting as AI inference scales to billions of queries. It also puts pressure on other AI providers to disclose comparable metrics rather than only aggregate annual totals. The figures cover only slightly more than a quarter of OpenAI's inference compute and exclude training runs, API traffic, and chip manufacturing, so they are a partial rather than a full lifecycle estimate. Because water and energy footprints vary heavily by region and by whether a facility uses evaporative cooling or closed-loop cooling, per-query averages should be read as indicative rather than universal.

telegram · zaihuapd · Dec 10, 01:50

**Background**: Data centers consume water mainly for cooling, and operators track this with Water Usage Effectiveness (WUE), the liters of water used per kilowatt-hour delivered to IT equipment, a metric introduced by The Green Grid in 2011 and later standardized as ISO/IEC 30134-9. Energy overhead is similarly tracked by Power Usage Effectiveness (PUE), which compares total facility energy to the energy actually used by servers and networking gear. Per-query energy estimates are increasingly important for capacity planning and emissions accounting as inference volume grows and reasoning-style models drive up token counts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacenterknowledge.com/cooling/a-guide-to-data-center-water-usage-effectiveness-wue-and-best-practices">A Guide to Data Center Water Usage Effectiveness ( WUE ) and Best...</a></li>
<li><a href="https://www.hpe.com/in/en/what-is/pue.html">What is PUE ? | Glossary | HPE India</a></li>
<li><a href="https://explainx.ai/blog/openai-chatgpt-query-energy-water-study-0-33-wh-0-002-ml-july-2026-december-2026">ChatGPT Energy Per Query: 0.33 Wh, 0.002 mL Water - explainx.ai</a></li>

</ul>
</details>

**Tags**: `#AI sustainability`, `#OpenAI`, `#data centers`, `#energy efficiency`, `#environmental impact`

---

<a id="item-25"></a>
## [Apple's 2026 iPhone App Store rankings: ChatGPT and Gemini take the top two free spots](https://appleinsider.com/articles/26/12/09/chatgpt-gemini-beat-social-media-in-2026s-free-iphone-app-rankings) ⭐️ 6.0/10

Apple published its 2026 year-end iPhone App Store charts, and ChatGPT and Google Gemini finished first and second on the free apps list, ahead of TikTok, WhatsApp, Google, Threads, YouTube, Instagram, Gmail and CapCut. Gemini jumped from tenth place in 2025 to second, while Threads fell from second to sixth, and Claude landed at No. 13 — giving AI assistants three of the top 15 free slots. The chart is a rare public yardstick for mainstream consumer behavior, and AI assistants outranking social media signals that chatbots have shifted from novelty tools to daily-use apps for ordinary iPhone owners. For OpenAI, Google and Anthropic it means consumer distribution — not just model quality — is now a primary competitive battleground. Apple's rankings reflect cumulative free downloads rather than revenue or engagement, so they measure reach rather than depth of usage, and the paid chart is dominated by niche utility apps: Shadowrocket (a rule-based proxy client), HotSchedules, AnkiMobile Flashcards, Procreate Pocket, TonalEnergy Tuner, RadarScope and SkyView. Full lists are viewable in the Today tab of the App Store.

telegram · zaihuapd · Dec 10, 03:00

**Background**: Every December Apple publishes year-end charts of the most-downloaded free and paid iPhone apps, which tech watchers treat as a snapshot of consumer tastes for that year. Historically these lists were dominated by social networks (TikTok, Instagram, Threads) and Google's own utilities such as Gmail and Google Search. The rise of standalone chatbot apps from OpenAI, Google and Anthropic has introduced a new category of high-volume consumer software that competes directly for home-screen space with social media. The paid chart, by contrast, tends to reward specialized professional tools — for example RadarScope, a professional-grade weather radar viewer used by meteorologists and storm spotters, and AnkiMobile Flashcards, the official iOS client for the spaced-repetition study system.

<details><summary>References</summary>
<ul>
<li><a href="https://download.cnet.com/shadowrocket/3000-2094_4-76361012.html">Shadowrocket for iOS - Free download and... - CNET Download</a></li>
<li><a href="https://apps.apple.com/us/app/radarscope/id288419283">RadarScope App - App Store RadarScope for iOS (iPhone/iPad) Latest Version at $9.99 on ... RadarScope for iOS: Beautiful, Visual Access to Weather Radar RadarScope for iPhone - Stats, Reviews & Downloads - AppBrain RadarScope (iOS) – Deals and Similar Apps | AppAgg One of the most powerful weather apps for iPhone ... - 9to5Mac Getting Started – RadarScope</a></li>
<li><a href="https://aiineducation.io/tools/ankimobile-flashcards-mkubveng">AnkiMobile Flashcards : Spaced Repetition</a></li>

</ul>
</details>

**Tags**: `#Apple App Store`, `#AI assistants`, `#ChatGPT`, `#Gemini`, `#mobile apps`

---

<a id="item-26"></a>
## [Google Opens AI Ultra to Third-Party Coding Agents in 30-Day Pilot](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents) ⭐️ 6.0/10

Google DeepMind launched a 30-day pilot that lets Google AI Ultra subscribers call Gemini 4 models directly inside third-party coding agents, starting with Amp, Vercel's fx, Hermes Agent, omp, OpenClaw, OpenCode and Pi, with the pilot running through January 9, 2027. Usage in these tools is metered against a separate monthly quota pool, so it does not consume the existing allowances for Antigravity, the Gemini apps, or AI Studio. It makes an Ultra subscription portable across tools Google does not own, so developers who already work inside external agent harnesses can pay for Gemini access through their existing subscription instead of a separate API bill. That could make Ultra stickier for professional developers and signals a shift toward subscription entitlements that follow the user rather than the vendor's own IDE. The pilot is limited to personal Gmail accounts, with AI Pro, AI Plus, Workspace and enterprise tiers excluded for now, and the available models are listed as Gemini 4 Neon, Carbon and Hydrogen plus Gemini 3.5 Flash-Lite. Google still recommends Antigravity for heavy coding work because it carries the highest usage caps of any surface.

telegram · zaihuapd · Dec 10, 04:36

**Background**: Google Antigravity is Google's agent-first development platform, available as a desktop app, IDE, CLI and Python SDK, in which AI agents write, run and test code with varying degrees of autonomy. Amp is Sourcegraph's coding agent, which deliberately always routes to the strongest available model rather than a cheaper one. OpenClaw is an open-source autonomous agent that uses messaging platforms as its main interface and is stewarded by an independent non-profit foundation. Google AI Ultra is Google's top consumer AI subscription tier, and until now its coding capacity was effectively consumed inside Google's own surfaces.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Google_Antigravity">Google Antigravity - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenClaw">OpenClaw - Wikipedia</a></li>
<li><a href="https://onei.ai/apps/ampcode.com">Amp : AI Coding Tool – Pricing, Free Plan & Features</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#AI coding agents`, `#developer tools`, `#subscriptions`, `#quotas`

---

<a id="item-27"></a>
## [OpenAI adds ChatGPT Lockdown Mode and high-risk labels to counter prompt injection](https://t.me/zaihuapd/45682) ⭐️ 6.0/10

OpenAI announced two new security protections for ChatGPT: a Lockdown Mode aimed at high-security users such as executives and security teams, and "high-risk" labels attached to specific features. Lockdown Mode sharply restricts how ChatGPT interacts with external systems — web browsing is limited to cached content and some capabilities are disabled entirely — and it is being rolled out to ChatGPT Enterprise and other business tiers. Prompt injection has become one of the most stubborn obstacles to deploying LLM assistants in sensitive environments, since a single malicious web page or document can hijack a model with browsing or file access. A vendor-sanctioned lockdown option gives security-conscious enterprises a way to keep using ChatGPT while cutting off the data-exfiltration paths that most worry compliance teams. The trade-off is capability: Lockdown Mode sacrifices live web browsing and other external integrations in exchange for a reduced attack surface, so it suits narrow high-risk workflows rather than everyday use. The high-risk labels are informational, signaling to users which features carry greater exposure to injection-style attacks.

telegram · zaihuapd · Dec 10, 05:13

**Background**: Prompt injection is an attack in which seemingly benign input — including text hidden inside a web page or uploaded file — is crafted to make a large language model follow attacker instructions instead of the developer's. Because models have historically struggled to distinguish trusted instructions from untrusted content, an assistant with browsing or file-upload abilities can be tricked into leaking data, a failure mode known as data exfiltration. Indirect injection through retrieved web content is especially hard to defend against, which is why vendors are increasingly adding containment features rather than relying on detection alone.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Prompt_injection_attack">Prompt injection attack</a></li>
<li><a href="https://www.ibm.com/think/topics/prompt-injection">What is a prompt injection attack? - IBM</a></li>
<li><a href="https://www.ibm.com/think/topics/data-exfiltration">What is Data Exfiltration ? | IBM</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#AI security`, `#prompt injection`, `#Lockdown Mode`

---