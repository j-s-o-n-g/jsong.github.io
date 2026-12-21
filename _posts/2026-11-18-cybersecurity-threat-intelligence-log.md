---
title: "Is Our Company Secure? - Recent Cyber Attacks Follow-up"
date: 2026-11-18
last_modified_at: 2026-12-21
categories: [Security]
tags: [cybersecurity, threat-intelligence, vulnerability, incident-response, secops]     # TAG names should always be lowercase
comments: true
mermaid: true
---

<details markdown="1">
<summary><strong>[2026-12-21 | 🇪🇺 EU] <code>Sector16</code> OT/ICS Oil &amp; Grid Conspirator Sentenced, <code>Eurostar</code> Supplier Breach &amp; Belgium <code>FPS Finance</code> 600K Citizen Leak</strong></summary>

* **Incident Overview:** Between December 19 and December 21, 2026, US/European authorities, *BleepingComputer*, rail operator **Eurostar**, and Belgium's **FPS Finance** disclosed OT/ICS prosecution milestones and major European passenger and taxpayer data breaches:
  * **Russian `Sector16` Energy OT/ICS Conspirator Sentenced (Reported Dec 19–20):** A US federal court sentenced Russian national **Artem Vladimirovich Revenskii** (`Digit`) to **100 months in prison** for conspiring with Russian state-sponsored hacking group **`Sector16`** (Feb–Oct 2025) to target and disrupt **ICS/SCADA systems across critical oil, gas, and electrical grid infrastructure** in **France, Germany, Latvia, Ukraine, and the United States**.
  * **`Eurostar` Third-Party Supplier Breach (Disclosed Dec 17–20 / Reported Dec 21):** Cross-border European high-speed rail operator **Eurostar** confirmed a cyberattack against a software application managed by an external IT supplier exposed passenger **names, email addresses, phone numbers, dates of birth, travel dates, routes, booking references, and seat numbers** (core rail operations, payment cards, passport details, and account passwords were unaffected).
  * **Belgium `FPS Finance` 600K Taxpayer Breach (Disclosed Dec 18 / Citizen Notices Dec 21):** Belgium's Federal Public Service (**FPS Finance**) disclosed a breach exposing personal data of **~600,000 citizens** (~5% of Belgium's population)—primarily names and postal codes linked to national register numbers already held by attackers, plus **residential addresses and IBAN bank account numbers** for a pre-mid-2020 cohort of **~27,000** individuals.
* **Solution / Remediation:**
  1. **Harden Energy ICS/SCADA Remote Access (`Sector16`):** Remove SCADA/HMI and telemetry gateways from direct internet exposure, enforce hardware-token MFA and strict allowlisting on vendor maintenance jump hosts, and monitor OT/IT boundaries for anomalous protocol traffic.
  2. **Constrain Rail &amp; Public-Sector Supplier Data (`Eurostar` / `FPS Finance`):** Strip non-essential PII (such as DOBs and legacy IBAN records) from external SaaS/supplier booking tools, enforce contractual data-retention purges on pre-2020 archives, and warn travelers and taxpayers against targeted phishing.

</details>

<details markdown="1">
<summary><strong>[2026-12-20 | 🇰🇷 KR] KHNP (<code>한수원</code>) 17K &amp; <code>K-water</code> 15.6K Breaches, <code>Kyobo Book</code> 42-Society Leak, <code>SNU TEPS</code>, <code>Woongjin</code>/<code>NHN Cloud</code> Expansions, <code>Webzen</code> &amp; <code>Fanbox</code></strong></summary>

* **Incident &amp; Advisory Overview:** Between December 19 and December 20, 2026 (alongside late Dec 18 disclosures), BoanNews, DailySecu, KISA, and Korean public utilities/enterprises reported a wave of public-utility procurement intrusions, academic/e-commerce plaintext-password leaks, major breach scope revisions, and an AI-driven corporate hacking surge:
  * **Korea Hydro &amp; Nuclear Power (`한국수력원자력` / KHNP) &amp; `K-water` (`한국수자원공사`) Procurement Breaches (Disclosed Dec 18–20):**
    * **KHNP (Disclosed Dec 20):** Attackers exploited an authentication flaw in KHNP's internet-facing **electronic procurement / qualified-supplier portal (`전자조달시스템`)** on **December 12** (~08:43 KST; detected **December 17** during a government-requested audit), exposing **16,993** current and former employees' **names, employee IDs, departments, and internal extensions** (plus personal phone numbers for ~7 staff). RRNs, supplier records, and nuclear tech data were untouched, and **nuclear reactor control networks remain physically air-gapped**.
    * **K-water (Disclosed Dec 18–19):** Confirmed **15,602** victims across **electronic procurement (`7,173` — names, mobile numbers, `85` RRNs, DOBs, seals, signatures, emails, addresses)** and **internal HR (`8,429` — names, employee IDs, ranks, office phone/email)**, plus suspected exposure of **~1,000** municipal waterworks (`지방상수도`) customers.
  * **Kyobo Book (`교보문고`) 42-Society Academic Portal &amp; `SNU TEPS` (`서울대 텝스`) Breaches (Disclosed Dec 19):**
    * **Kyobo Book Academic Service:** Outsourced academic-society hosting platform intrusion (detected Dec 9, confirmed Dec 16, KISA/PIPC reported Dec 17–18, notices posted Dec 19) impacted **42+ academic societies** (including the Korean Archaeological Society `한국고고학회`), leaking **11 fields** including member IDs, DOBs, contacts, paper-submission IDs, encrypted passwords, and **plaintext passwords** for some users (Kyobo's main bookstore DB unaffected).
    * **SNU TEPS Council:** Unauthorized external access (Dec 14–16, detected Dec 17, disclosed Dec 19) exposed **6 fields** (ID, name, DOB, mobile number, registration date, internal UID), prompting temporary site closure and extension of the **414th TEPS exam** registration window.
  * **Scope Escalations — `Woongjin ThinkBig` (16 Systems) &amp; `NHN Cloud` Notice Revision (Dec 19–20):**
    * **Woongjin ThinkBig (`웅진씽크빅`):** Issued its **6th notice revision** late **December 19**, confirming **10 additional compromised systems/services** (**16 total** since Dec 3)—spanning under-14 **Woongjin Junior**, staff/teacher/book-curator HR records, and author/creator settlement portals exposing **encrypted RRNs, business registration numbers, bank accounts, and DI values** without disclosing total victim counts.
    * **NHN Cloud (`NHN클라우드`):** Revised its Dec 6 Gwangju data-center notice on **December 19**, removing the earlier NVIDIA GPU driver attribution, citing unauthorized external access that exposed credentials and executed malicious scripts, and **confirming customer PII leakage** after tenant investigations.
  * **`Fanbox` (`팬박스`) Plaintext Admin Leak, `Nimblebites Super-B` (`슈퍼비`), `Webzen MU Monarch`, `HancomWITH` (`한컴위드`) &amp; `Woori Bank` (`우리은행`) (Reported Dec 18–20):**
    * **Fanbox:** A mobile product-search flaw let attackers steal an **admin account's plaintext password** and leak PII, orders, shipping addresses, and settlement/seller bank data for **all members** registered before Dec 3 (`15:03 KST`).
    * **Nimblebites *Super-B* (`님블바이츠 슈퍼비`):** Dec 12–16 server intrusion exposed **crypto wallet addresses**, PG payment records, in-game chat logs, Steam/Epic IDs, and IPs for all accounts created through Dec 16.
    * **Webzen (`웹젠`) *MU Monarch* (`뮤 모나크`):** Dec 17 intrusion on a vendor-managed operations server (detected Dec 18) potentially exposed character, level, login, and purchase records (phones, emails, and payment methods safe).
    * **HancomWITH (`한컴위드`) &amp; Woori Bank (`우리은행`):** **HancomWITH** disclosed leaks from an unused email backup server (**25,903 records / ~25,072 individuals**, Nov 25–27) and homepage inquiries (**158 records**); **Woori Bank** (disclosed Dec 17) suffered an **AI-assisted hack** of an external affiliate-application portal exposing **14,175 records** (**13,437** employees, **738** applicants).
  * **KISA `68` Large-Corp Surge &amp; KrCERT Advisories (Dec 18–20):** Lawmaker Hwang Jung-ah released KISA stats showing **68 large-enterprise breach reports** in Dec 1–15 (**9.7x** YoY; **92.6% / 63 cases** system hacking) alongside a planned **AI White-Hacker Legalization Act**, while **KISA KrCERT/CC** posted advisories for **Trellix**, **CISA KEV exploits**, **Budibase (`CVE-2026-152009`, CVSS 9.4)**, and **HPE iLO 7 (`CVE-2026-155714`–`155716`)**.
* **Solution / Remediation:**
  1. **Lock Down E-Procurement Auth &amp; Multi-Tenant Society/HR Portals (`한수원` / `수자원공사` / `교보문고` / `웹젠`):** Enforce phishing-resistant MFA and strict authorization checks on public e-procurement and outsourced vendor portals, eliminate all plaintext password storage immediately (`교보문고` / `팬박스`), and force password resets where credentials may have been reused.
  2. **Audit Cloud/Backup &amp; Subsidiary Sprawl (`NHN클라우드` / `웅진씽크빅` / `한컴위드`):** Decommission or wipe unused email backup servers, run full-estate forensic sweeps before initial public disclosures to avoid staggered "split notices," and verify tenant isolation across shared cloud hosts.
  3. **Warn Against Crypto, Exam &amp; Smishing Scams (`슈퍼비` / `텝스` / `우리은행`):** Advise *Super-B* players never to approve unknown wallet signature requests or share seed phrases, and warn utility employees, TEPS test-takers, and bank staff against targeted impersonation lures.

</details>

<details markdown="1">
<summary><strong>[2026-12-20 | 🇺🇸 US / 🌐 Global] CISA KEV <code>Acronis</code> cPanel/WHM LPE, <code>LiteLLM</code> 5 Proxy Flaws (CVSS 9.9), Project Zero Linux TCP <code>CVE-2026-98432</code> Escalation, Fake <code>Codex</code>/<code>Claude Code</code> GitHub Fixes &amp; <code>majica</code> 748.5K</strong></summary>

* **Incident &amp; Advisory Overview:** Between December 18 and December 20, 2026, **US CISA**, *BleepingComputer*, *The Hacker News*, **Google Project Zero**, and **BerriAI** reported newly cataloged hosting-plugin exploits, critical AI-gateway flaws, a major Linux kernel exploitability escalation, developer-targeted GitHub malware, and large-scale consumer breaches:
  * **CISA KEV Additions — `Acronis Backup` Plugin for cPanel &amp; WHM (`CVE-2026-152070` &amp; `CVE-2026-152079`, CVSS 8.8 — Added Dec 18 / Alerted Dec 19–20):** CISA added two actively exploited flaws in the **Linux Acronis Backup plugin for cPanel &amp; WHM** (improper authorization in system log collection and OS command injection) enabling **local privilege escalation** on shared hosting servers; fixed in **`1.9.3.1039 (HF5)` / `1.9.3.1040 (HF6)`**.
  * **`LiteLLM` AI Gateway — 5 High/Critical Proxy Flaws (Disclosed Dec 18 / Reported Dec 19–20):** **BerriAI** patched five vulnerabilities in the **LiteLLM** proxy, led by **`GHSA-6g5v-v6mm-qqfv` (CVSS 9.9)** mixed-case `Content-Type` header bypass allowing any virtual-key holder to leak `LITELLM_MASTER_KEY`, DB URLs, and OpenAI/Anthropic API keys; **`GHSA-pr9m-xfj5-j534` (CVSS 9.8)** unauthenticated spend-log injection; **`GHSA-w3rf-r5cc-8jcg` (CVSS 8.8)** admin creation + guardrail RCE; **`GHSA-9wxp-g93x-vmcv` (CVSS 8.2)** budget-exhaustion DoS; and **`GHSA-p8hg-wgxh-3m7x` (CVSS 7.5)** MCP OAuth SSRF.
  * **Google Project Zero Proves Linux Kernel `CVE-2026-98432` (CVSS 9.8) Works Without MPTCP (Dec 19–20):** Researcher **Jann Horn** demonstrated in lab testing that the critical Linux IPv4 TCP use-after-free flaw (`CVE-2026-98432`) can be triggered over a **single ordinary TCP connection via IP fragmentation even when Multipath TCP (MPTCP) is disabled**, invalidating earlier MPTCP-disabled workarounds.
  * **Fake "Fixes" in OpenAI `Codex` &amp; Anthropic `Claude Code` GitHub Issues (*BleepingComputer*, Dec 19):** Threat actors operated **36 newly created GitHub accounts** to post **~50 AI-tailored "fix" comments** across **45 developer repositories** (*OpenAI Codex*, *Claude Code*, *Bambu Studio*, *v2rayN*), tricking users into running a PowerShell one-liner that constructs `syslog[.]sbs` and drops trojanized `runtime.exe`.
  * **Fake `Meta Muse` App Store Apps, `Candiru` WeChat Zero-Click &amp; Japan `majica` 748.5K Leak (Dec 18–20):**
    * **Fake `Meta Muse` iOS Apps:** Fraudulent apps passed Apple App Store review before remotely enabling Facebook phishing prompts that steal **live 2FA-authenticated session tokens** (apps removed by Apple).
    * **Candiru `WeChat` Zero-Click (Citizen Lab):** Exposed a 6-vulnerability mercenary spyware chain executing code on Android **WeChat/Weixin** via weaponized friend requests with zero user interaction.
    * **PPIH / Don Quijote `majica` (Disclosed Dec 18 / Reported Dec 20):** Intrusion on Japan's `majica` e-money inquiry/campaign servers exposed **748,515 records**—including **1,212 VISA prepaid card numbers**, **582 bank accounts**, **547 credit card numbers** (no expiry/CVC), and **169 passport numbers** (no photos)—alongside **645** business-partner contacts.
* **Solution / Remediation:**
  1. **Patch `Acronis` Hosting Plugins, `LiteLLM` Proxies &amp; Linux Kernels Immediately:** Upgrade **Acronis Backup for cPanel/WHM** to **`1.9.3.1039 (HF5)` / `1.9.3.1040 (HF6)`** (temporarily downgrade `1.9.4` to patched `1.9.3` if needed) and inspect backup pre/post-commands; upgrade **LiteLLM** to **`1.108.33`, `1.112.9`, `1.113.7`, or `1.114.1+`** and rotate `LITELLM_MASTER_KEY` and all stored LLM provider keys; and apply distribution **Linux kernel updates (`CVE-2026-98432`) and reboot** rather than relying on MPTCP disablement.
  2. **Block GitHub Issue-Paste Malware &amp; App-Store Token Theft:** Train engineers never to run shell commands from untrusted GitHub issue replies (treat any host that ran the `syslog[.]sbs` PowerShell loader as compromised and rotate all keys from a clean device); revoke suspicious Meta/Facebook active sessions and review connected apps.

</details>

<details markdown="1">
<summary><strong>[2026-12-18 | 🇰🇷 KR] POSCO E&amp;C <code>The Sharp</code>, Savings Banks Federation &amp; <code>Sangsangin Plus</code> PINs, Dongsung Pharm Ransomware, <code>PSK Holdings</code> &amp; Pan-Gov Overhaul</strong></summary>

* **Incident &amp; Advisory Overview:** Between December 17 and December 18, 2026, BoanNews, DailySecu, KISA, and South Korean ministries reported new residential-portal, savings-bank, pharmaceutical, edtech, and semiconductor-sector cyber incidents alongside a sweeping national cybersecurity overhaul:
  * **POSCO E&amp;C (`포스코이앤씨`) *The Sharp* (`더샵`) Official Website Breach (Detected Dec 17 / Disclosed Dec 18):** Suspected external hacking compromised member PII on POSCO E&amp;C's flagship apartment brand website, exposing **member IDs, names, dates of birth, mobile phone numbers, and encrypted passwords**. The company took the portal offline for forensic inspection and notified **KISA** and **PIPC** while assessing total victim count.
  * **Korea Federation of Savings Banks (`저축은행중앙회`) &amp; Sangsangin Plus (`상상인플러스저축은행`) Escalation (Reported Dec 18):**
    * **Korea Federation of Savings Banks:** Attackers compromised member accounts around **November 28** to access an **outsourced advertising-review system (`광고심의시스템`)**, detected and disclosed to member banks on **December 18**. Exposed **8 PII fields** for member-bank employees (bank name, name, department, title, user ID, email, office phone, and mobile phone; passwords unaffected and core financial networks isolated). Suspected accounts and overseas IPs were blocked and reported to financial regulators and KISA.
    * **Sangsangin Plus Savings Bank:** Following a late-November groupware intrusion (exposing RRNs), joint verification with the **Financial Security Institute (`금융보안원`)** on **December 16** (reported **December 18**) confirmed potential leakage of **customer account numbers and 4-digit passbook PINs (`통장 비밀번호 4자리`)**, prompting urgent customer PIN-change notices.
  * **Dongsung Pharmaceutical (`동성제약`) Ransomware &amp; Prior Leak, Plus `PSK Holdings` (`피에스케이홀딩스`) `Qilin` Claim (Reported Dec 18):**
    * **Dongsung Pharmaceutical:** Investigating a **December 14** internal file-server **ransomware** infection uncovered an earlier **April 21** unauthorized external download of customer PII (**names, phone numbers, safe/virtual numbers, emails, and addresses**; notified Dec 18).
    * **PSK Holdings:** Russian-speaking ransomware group **Qilin** listed KOSDAQ-listed semiconductor equipment maker **PSK Holdings** on its dark-web leak site (detected ~Dec 15, reported Dec 18, threatening Dec 20 publication); actual breach scope remains under verification.
  * **Xinics (`자이닉스`) CMS Hack at Presbyterian University (`장로회신학대학교`), `EduClick` (`에듀클릭`) &amp; Pan-Government Cybersecurity Overhaul (Dec 18):**
    * **Presbyterian University / Xinics CMS:** Attackers exploited a software flaw in vendor **Xinics**'s outsourced e-classroom **CMS** to exfiltrate a DB copy holding **names, user IDs, and email addresses** (passwords not stored in CMS; academic and LMS cores isolated). Separately, academy platform **EduClick** curtailed main website operations after a breach exposing recurring-payment consent images.
    * **Pan-Government Cybersecurity &amp; Privacy Package (Announced Dec 18):** Citing a 3x surge in 2026 breach reports (**1,508 cases** Jan–Nov), MSIT, PIPC, and partner ministries unveiled comprehensive reforms tightening criminal penalties and asset forfeiture against **RaaS operators/brokers** and hacking-tool sellers while unifying breach reporting—alongside KISA KrCERT advisories (Dec 16–17) echoing **Apache**, **Oracle**, and **CISA KEV** patches.
* **Solution / Remediation:**
  1. **Enforce Outsourced Portal &amp; CMS Patching + Overseas IP/Account Controls (`더샵` / `저축은행중앙회` / `자이닉스`):** Eliminate shared/stale accounts on external vendor-run portals, enforce phishing-resistant MFA and geo-IP restrictions on partner/review backends, and isolate public CMS databases from LMS/ERP cores.
  2. **Audit Historical File-Server Access &amp; Protect Semiconductor IP (`동성제약` / `피에스케이홀딩스`):** Monitor EDR and file-server egress for anomalous bulk downloads (catching pre-ransomware exfiltration early), enforce immutable offline backups, and deploy micro-segmentation around semiconductor R&amp;D and CAD repositories.
  3. **Reset Compromised Passwords &amp; Passbook PINs (`상상인플러스` / `더샵`):** Require immediate PIN resets and out-of-band transfer verification for affected savings-bank customers, force password resets across *The Sharp* accounts (especially reused credentials), and warn users against regulator/bank-impersonation smishing.

</details>

<details markdown="1">
<summary><strong>[2026-12-18 | 🇺🇸 US / 🌐 Global] CISA KEV (<code>Mitel</code>, <code>Barracuda ESG</code>, <code>PingAM</code>, <code>Drupal</code>), <code>SonicWall</code> &amp; <code>ServiceNow</code> Exploits, <code>Traffic Server</code>/<code>mod_php</code>, <code>Quest Diagnostics</code> 2.45M, <code>FreshBooks</code> &amp; <code>Booking.com</code></strong></summary>

* **Incident &amp; Advisory Overview:** Between December 17 and December 18, 2026, **US CISA**, *BleepingComputer*, *The Hacker News*, **Quest Diagnostics**, **FreshBooks**, and **Booking.com** issued urgent KEV mandates, zero-day exploitation alerts, and major breach/outage disclosures:
  * **CISA KEV Additions (Dec 17–18 — BOD 26-04 Deadlines Dec 20–21):**
    * **Dec 17 Batch (Due Dec 20):** **Barracuda Email Security Gateway (`CVE-2026-151754`, CVSS 9.2)** unauthenticated OS command injection in the mail-log web endpoint yielding `root` access and log erasure; **Ping Identity PingAM (`CVE-2026-133146`, CVSS 9.5)** top-level self-service registration reserved-username collision (`7.0.0–8.1.1`, Advisory `SECADV202609`) granting temporary elevated privileges; and **Drupal Core (`CVE-2026-154269`, CVSS 5.3)** `JSON:API` authorization bypass exposing restricted data.
    * **Dec 18 Batch (Due Dec 21):** **Mitel MiCollab (`MISA-2026-0015`, incl. `CVE-2026-155111`, `CVE-2026-155112`, `CVE-2026-146857`)** actively exploited AWV/NuPoint command-injection, insecure web-config, and SQLi RCE flaws affecting `10.3.0.18` and earlier.
  * **SonicWall SMA 1000 (`CVE-2026-152654`, CVSS 9.8) &amp; ServiceNow AI Platform (`CVE-2026-138442`, CVSS 9.3) Exploitation (Dec 17–18):** **SonicWall** warned of suspected in-the-wild attacks against **SMA 1000 (`6210`/`7210`/`8200v` on `<= 12.4.3-03670`)** management REST APIs enabling unauthenticated config manipulation and full OS takeover when SSH is exposed. Meanwhile, **ServiceNow** patched an unauthenticated **AI Platform** script-sandbox escape RCE (`CVE-2026-138442`) after detecting **limited active exploitation** prior to remediation.
  * **Apache Traffic Server (`CVE-2026-150577` / `CVE-2026-150543`, CVSS 3.1 `10.0`) &amp; PHP `mod_php` (`CVE-2026-151113` / `CVE-2026-150630`, CVSS 4.0 `9.2` — Dec 17–18):** **Apache Traffic Server** patched 39 flaws, led by duplicate `Transfer-Encoding: chunked` HTTP request smuggling (`9.2.15+` &amp; `10.1.4–10.2.1`) and `PLUGIN` remap ACL fail-open bypass (`10.2.0–10.2.1`). Concurrently, **PHP** shipped Dec 17 fixes for two `apache2handler` (`mod_php`) memory-corruption RCE bugs triggered during internal redirects and script aborts.
  * **Quest Diagnostics 2.45M Breach (SEC Form 8-K, Dec 18), `FreshBooks` Security Blackout (Dec 17–19) &amp; `Booking.com` ID-Vendor Leak:**
    * **Quest Diagnostics:** Confirmed an October 12–21 intrusion into **Quanum Lab Services Manager (LSM)** exposed **~2.45 million** patients' names, contacts, DOBs, **SSNs**, lab orders, diagnosis codes, test results, and insurance details.
    * **FreshBooks:** Cloud accounting platform took core invoicing, payment, and payroll systems offline for &gt;24 hours starting December 17 after detecting an active security threat (no confirmed customer data compromise reported while forensics continue).
    * **Booking.com, `1Password` `1Leak` &amp; WebRTC Skimmers:** **Booking.com** began notifying travelers (Dec 16–17) that a breach at a third-party identity-verification vendor exposed **passport/national ID details, verification images/selfies, and check results**. Separately, researchers detailed **1Password's `1Leak`** Chromium autofill side-channel (patched Dec 15 in `8.12.50.20`) and **WebRTC UDP port `40000`** checkout card skimmers abusing `jsDelivr`.
* **Solution / Remediation:**
  1. **Patch KEV Edge Appliances &amp; Web Stacks Immediately (`Dec 20–21` Deadlines):** Apply **Barracuda ESG** patch **`BNSF-40690`** (or upgrade `< 9.2` to **`9.4.0.033+`**); harden/update **PingAM** (`SECADV202609`) and disable exposed top-level self-registration; upgrade **Drupal** to **`10.6.24+` / `11.4.15+` / `11.5.1+` / `12.0.1+`**; upgrade **Mitel MiCollab** to **`10.3 HF1 (10.3.0.105)+`** (and **MiVB SVI `R2.1.0.9-06+`**); and patch **SonicWall SMA 1000** to **`12.4.3-04052+`** while removing management/SSH interfaces from the public internet.
  2. **Upgrade Traffic Server, PHP &amp; Self-Hosted ServiceNow:** Update **Apache Traffic Server** to **`9.2.17+`** or **`10.2.2+`**, upgrade **PHP** to **`8.2.37` / `8.3.38` / `8.4.29` / `8.5.14` / `8.6.1`** (or migrate to isolated `php-fpm`), and confirm **ServiceNow AI Platform** patches on self-hosted instances.
  3. **Harden Third-Party KYC Vendors, Browser Autofill &amp; Checkout CDNs (`Quest` / `Booking.com` / `1Leak`):** Enforce strict retention/auto-deletion SLAs on external ID-verification vendors, update **1Password** extensions to **`8.12.50.20+`**, enforce strict CSP (`script-src` SRI hashes and `connect-src` blocking unexpected WebRTC/UDP `40000` peers) on payment pages, and monitor for identity theft across affected Quest/Booking.com cohorts.

</details>

<details markdown="1">
<summary><strong>[2026-12-18 | 🇪🇺 EU] Poland Energy Grid &amp; Refinery Cyberattacks (<code>Orlen</code> Płock "Island Mode" &amp; <code>Tauron</code>), France <code>Ardian</code> &amp; Italy <code>Brunello Cucinelli</code></strong></summary>

* **Incident Overview:** Between December 17 and December 18, 2026, coordinated cyber incidents struck critical European energy infrastructure alongside major financial and luxury-retail targets:
  * **Poland Energy Giants Hit — `Orlen` Ransomware Refinery Isolation &amp; `Tauron` Data Breach (Dec 17–18):**
    * **Orlen:** Central Europe's largest oil refiner and fuel group was struck by **ransomware** shortly before noon on **December 17** (confirmed by Polish Deputy PM and Digital Affairs Minister Krzysztof Gawkowski). To prevent lateral spread into industrial control planes, security teams severed the flagship **Płock refinery and petrochemical complex** from central IT infrastructure, forcing physical production and power units to operate in isolated **"island mode."** The disruption temporarily halted natural-gas trading on the Polish Power Exchange, knocked out card/fleet/loyalty payments at Polish petrol stations, and spilled cross-border into **Czechia** (`Orlen Unipetrol` wholesale fuel restrictions), **Lithuania** (temporary station closures), and **Slovakia**.
    * **Tauron Polska Energia:** Simultaneously, major electricity utility **Tauron** (~6 million customers) suffered a separate intrusion across **two retail electricity sales units**, risking exposure of customer personal data while core power distribution remained stable. Polish Prime Minister Donald Tusk convened an emergency crisis meeting as officials pointed preliminarily to **Russian-linked threat actors**, days after Warsaw attributed late-2025 wind/solar farm cyberattacks to FSB Centre 16.
  * **French Private Equity Giant `Ardian` (`Trustview` Outage, Dec 17) &amp; `Brunello Cucinelli` (`Emperador`, Reported Dec 15–18):** Paris-based investment giant **Ardian** confirmed a major internal cyberattack on **December 17**, taking its **Trustview** investor portal offline indefinitely and warning clients against impersonation scams as **`WhiteArmor`** claimed theft of **500+ GB** of emails and investor/KYC records for a **$10M** ransom. Separately, Italian luxury house **Brunello Cucinelli** contained an intrusion on its investor-relations website server claimed by extortion group **`Emperador`** (core retail and manufacturing operations unaffected).
* **Solution / Remediation:**
  1. **Validate "Island Mode" OT/IT Decoupling &amp; POS Failover (`Orlen` / Energy CNI):** Test emergency IT-to-OT disconnect procedures ("island mode") for refineries, substations, and pipelines so physical safety systems (`SIS`/`DCS`) continue operating safely during enterprise ransomware containment, and harden fuel-station POS/fleet payment gateways against central ERP outages.
  2. **Isolate Retail Billing Units &amp; Investor Portals (`Tauron` / `Ardian` / `Cucinelli`):** Strictly segment retail customer-billing and investor-relations/IR web servers from corporate AD and core financial networks, enforce hardware FIDO2 MFA on all investor-portal and administrative accounts, and alert LPs/retail customers to proactive BEC and impersonation lures.

</details>

<details markdown="1">
<summary><strong>[2026-12-17 | 🇰🇷 KR / 🌐 Global] National Cyber Alert Raised to <code>Caution</code>, Incheon Airport Security ERP Ransomware, NICE Regional Currency, Smilegate, GetSmart &amp; Theori <code>Oracle24Shell</code> Zero-Day</strong></summary>

* **Incident &amp; Advisory Overview:** Between December 15 and December 17, 2026, South Korea's National Cyber Security Center (**NCSC**), BoanNews, DailySecu, and domestic security researchers reported a national cyber alert elevation, multiple vendor/cloud/payment intrusions, and a 24-year-old Oracle Database pre-auth RCE zero-day:
  * **National Cyber Crisis Alert Elevated to `Caution` (`주의`) &amp; 2026 Supply-Chain Trend (Dec 15–17):** At 09:00 KST on December 15, the **NCSC** raised South Korea's public-sector cyber crisis alert from *Attention* (`관심`) to **Caution (`주의`)** through January 14, 2027, citing surging AI-driven attacks, overseas e-government disruptions, and domestic PII leaks. Separately, SK Shieldus **Top-CERT**'s year-end review (reported Dec 17) found **supply-chain / outsourced vendor breaches** ranked #1 among 190 major domestic incidents in 2026 (39 cases, ahead of 36 web-server flaws and 16 API abuses).
  * **Incheon International Airport Security (`인천국제공항보안`) Outsourced ERP Ransomware Risk (Reported Dec 14–16):** An administrative ERP application (`AP`) server hosted at **Douzone Bizon's D-Cloud center** (`더존 D-Cloud`) was infected with **ransomware** on December 10 (~22:00 KST; staff notified Dec 12, reported Dec 14–16). Although the backend DB server was not directly encrypted and **airport flight, passenger, and security-screening systems remained completely isolated and unaffected**, logical DB linkage raised potential exposure for **~4,000 current and former employees** (names, employee IDs, RRNs, contacts, HR/attendance/salary records, family details, and health info).
  * **NICE Information &amp; Telecommunications (`나이스정보통신`) Regional Currency Card Investigation (Reported Dec 16):** Following suspected AI-assisted unauthorized access on December 12 (~22:00 KST) to its regional-currency (`지역화폐`) platform, forensics uncovered a compressed card-data archive on an internal server spanning **7 local governments and 13,516 records**—including Daejeon's *Ontong Daejeon* (`온통대전`, **12,259 records**: 11,931 card numbers only, **286 with expiration dates**, and **42 with both expiration dates and CVC codes**) and Gongju's *Gongju Pay* (~600). No external exfiltration or fraudulent charges were confirmed; high-risk cardholders received urgent reissuance notices and 1-year fraud insurance.
  * **Smilegate (`스마일게이트`), GetSmart (`겟스마트`) &amp; MENUIT (`메뉴잇`) Breaches (Reported Dec 16–17):**
    * **Smilegate (Disclosed Dec 16):** Confirmed a December 13 unauthorized internal system access exposing **6,953 records** (primarily **email addresses and member IDs** across STOVE partners, member accounts, and customer-center users; RRNs and payment info unaffected; reported to KISA and PIPC).
    * **GetSmart (`겟스마트`, Reported Dec 17):** Corporate training platform suffered a breach after **external cloud service access keys** were leaked, exposing member PII, corporate HR data, and training histories.
    * **MENUIT (`메뉴잇`, Reported Dec 16):** Table-order vendor disclosed customer leakage (names, contacts, and masked bank/card numbers for recurring billing) stemming from the earlier **Hyosung FMS** external-credential compromise.
  * **Theori `Xint` (`진트`) Uncovers 24-Year-Old `Oracle24Shell` Pre-Auth RCE (`CVE-2026-127507`, CVSS 9.8 — Patched Dec 15 / Reported Dec 17):** South Korean security firm **Theori**'s autonomous AI platform **Xint** (via Trend Micro ZDI) discovered an integer-underflow/out-of-bounds-write flaw in **Oracle XML Database (`XDB`)** HTTP/WebDAV `Authorization` header parsing present since Oracle 9.2.0.1 (2002), allowing unauthenticated remote OS command execution as the `oracle` user. Oracle patched the flaw on **December 15** across **19c (`19.33+`)**, **21c**, and **23c/23ai (`23.26.4+`)**.
* **Solution / Remediation:**
  1. **Patch Oracle Database Against `Oracle24Shell` (`CVE-2026-127507`):** Immediately deploy Oracle's December 15 Critical Security Patch Update (`19.33+`, `21c` Dec 2026 CPU, or `23.26.4+`); restrict Oracle Net listener port **TCP `1521`** to trusted application hosts and disable unused `XDB` HTTP/WebDAV endpoints (`PRESENTATION=HTTP`).
  2. **Segregate Outsourced Cloud ERP &amp; Rotate Static Cloud Keys (`Incheon Airport Security` / `GetSmart` / `MENUIT`):** Enforce strict network isolation, least-privilege DB proxy accounts, and offline immutable backups for hosted ERP AP servers; replace static cloud access keys with short-lived IAM roles/OIDC federation; and rotate all third-party payment/CMS API secrets.
  3. **Purge Staged Card Archives &amp; Reissue High-Risk Cards (`NICE` / `Smilegate`):** Prohibit leaving unencrypted compressed card/PII archives on application hosts, prioritize immediate card replacement for the **328+** expiry/CVC-exposed regional-currency holders, and warn affected users against targeted smishing.

</details>

<details markdown="1">
<summary><strong>[2026-12-16 | 🇺🇸 US / 🌐 Global] CISA KEV 24-Flaw Surge (Cisco ASA/FTD &amp; SAP NetWeaver CVSS 10.0, FortiWeb, Veeam, VMware), US DOJ Legacy Breach, Trend Micro, MetLife, Redis &amp; GitHub Actions Attacks</strong></summary>

* **Incident &amp; Advisory Overview:** Between December 15 and December 16, 2026, **US CISA**, *BleepingComputer*, *The Hacker News*, the **US Department of Justice (DOJ)**, **Trend Micro**, **MetLife**, and **Redis** issued urgent **KEV** mandates and breach disclosures covering active firewall/ERP exploitation, `NemesIIS` federal/vendor intrusions, CI/CD secret theft, and automated Microsoft 365 account takeovers:
  * **CISA KEV 24-Vulnerability Wave (Dec 15–16 — BOD 26-04 Due Dec 19 for Dec 16 Batch):** CISA added **2 critical flaws on December 15**—**Broadcom VMware vCenter `vmdir` auth bypass (`CVE-2026-123903`, CVSS 9.8)** and **ONLYOFFICE Workspace Linux/Mono ViewState RCE (`CVE-2026-142119`, CVSS 9.8)**—followed by **22 actively exploited vulnerabilities on December 16**, led by:
    * **Cisco Secure Firewall ASA &amp; FTD (`CVE-2026-131524`, CVSS 10.0):** Heap-based buffer overflow in the VPN web server enabling unauthenticated remote `root` code execution or DoS (**no workarounds**).
    * **SAP NetWeaver AS ABAP (`CVE-2026-120017`, CVSS 10.0):** SAML 2.0 Service Provider missing signature/authentication validation allowing unauthenticated impersonation of privileged users (SAP Note `#3849308`).
    * **Fortinet FortiWeb (`CVE-2026-142383`, CVSS 9.8):** Actively exploited management-GUI path traversal / auth bypass abused to create backdoor admin accounts and exfiltrate configs/private keys.
    * **Veeam Service Provider Console (`CVE-2026-58072` &amp; `CVE-2026-58073`), `F5 BIG-IP` (`CVE-2026-41225`), `HTTP.sys` `iis2bleed` (`CVE-2026-145705`) &amp; `VMware Tools` (`CVE-2023-20867`):** Chained Veeam backup-console auth-bypass/RCE flaws, BIG-IP iControl REST privilege escalation, Windows `http.sys` memory disclosure, and VMware `vgauth` ESXi-to-guest ransomware lateral movement—alongside **ADOdb (`CVE-2025-46337`, CVSS 10.0)**, **Vercel Next.js (`CVE-2025-29927`)**, **Adobe Experience Manager (`CVE-2025-54249`)**, and **Claris FileMaker Server (`CVE-2026-86934`)**.
  * **US DOJ Legacy Alert System &amp; Trend Micro Japan Breached via `NemesIIS` (`CVE-2026-142748`, Reported Dec 15–16):**
    * **US DOJ:** Attackers using the **`Artex`** multi-model AI offensive framework exploited `NemesIIS` to breach a legacy OCIO emergency-notification system; exposed attacker logs showed access to DBs holding federal personnel phone numbers and text communications (system taken offline; probe active).
    * **Trend Micro (Disclosed Dec 15–16):** Despite blocking attacks across 50,000+ assets, intruders breached one IIS server in Japan via `NemesIIS` and stole partner-portal **names, company names, emails, usernames, and portal passwords** (all passwords reset; core products unaffected).
  * **Redis GitHub Token &amp; Backup Breach (Disclosed Dec 16) &amp; `bex-co/bex` CI Log Exfiltration (Dec 15–16):**
    * **Redis:** Attackers compromised a test-results service key (Dec 13) and hijacked two engineers' GitHub tokens (Dec 14) to inject malicious workflows into internal and 9+ public repos (*RediSearch*, *RedisJSON*, *RedisTimeSeries*, *Redis Cloud Terraform provider*), exfiltrating **8.4 MB of backup data from 26 entry-level third-party Redis databases**. Redis revoked tokens, disabled Actions, and migrated Linux APT/RPM signing keys to **AWS KMS**.
    * **`bex-co/bex` Supply-Chain Compromise:** Compromised maintainer credentials pushed commits to `main` tampering with the CI log redactor so cloud API tokens and Kubernetes secrets printed unmasked into public GitHub Actions logs.
  * **MetLife SEC Form 8-K Cyberattack Disclosure &amp; `Hostile Harbor` M365 AitM Campaign (Dec 15–16):** **MetLife** filed an SEC Form 8-K disclosing a November 18 breach affecting its **US Group Benefits portals** (taken offline &lt;24 hours; external forensics engaged; exposed data details pending). Meanwhile, **Huntress** exposed **`Hostile Harbor`**, an automated Adversary-in-the-Middle (AitM) phishing kit behind **2,800+ Microsoft 365 account takeovers across 265 organizations** in as little as **18 seconds** using local residential IPs and automated authenticator registration.
* **Solution / Remediation:**
  1. **Patch Cisco ASA/FTD, FortiWeb, SAP, Veeam &amp; vCenter Ahead of Dec 19 KEV Deadline:** Upgrade **Cisco ASA** (`9.16.4.103+`, `9.18.4.94+`, `9.20.4.49+`, `9.22.3.26+`, `9.23.1.47+`, `9.24.1.26+`), **FTD** (`7.0.10+`, `7.2.12+`, `7.4.8+`, `7.6.6+`, `7.7.13+`), **FortiWeb** (`8.0.6+`, `7.6.10+`, `7.4.14+`, `7.2.13+`), **SAP NetWeaver** (Note `#3849308`), **Veeam SPC `9.3+`**, **vCenter** (`9.1.2`, `9.0.2.0300`, `8.0 U3m`), **ONLYOFFICE `12.9.0+`**, and **VMware Tools `12.2.5+` / `10.3.26+`**; hunt FortiWeb/ASA logs for rogue admin accounts.
  2. **Harden CI/CD Signing Keys &amp; GitHub Actions (`Redis` / `bex`):** Store package-signing keys in hardware-backed **AWS KMS / HSM** rather than CI secrets, enforce branch protection with signed commits and mandatory PR review on `main`, and immediately rotate any cloud or Kubernetes secrets potentially printed in workflow logs.
  3. **Defeat M365 AitM Takeovers (`Hostile Harbor`):** Enforce phishing-resistant **FIDO2/WebAuthn** passkeys (immune to AitM proxies), restrict self-service MFA device/authenticator registration via Conditional Access, and revoke anomalous Entra ID sessions and newly added MFA methods.

</details>

<details markdown="1">
<summary><strong>[2026-12-16 | 🇪🇺 EU / 🇬🇧 UK] EU Sanctions IRGC <code>Shahid Kaveh</code> Over 700+ OT/ICS Sabotage Attacks, <code>Sainsbury's</code> Breach, <code>APEXX</code> Airline Spillover &amp; <code>UKAEA</code> / <code>NHS</code> ICO Updates</strong></summary>

* **Incident &amp; Advisory Overview:** Between December 14 and December 16, 2026, the **Council of the European Union**, UK retail and aviation operators, **UKAEA**, and the UK **ICO** issued critical OT/ICS sabotage sanctions, third-party breach disclosures, and CNI enforcement updates:
  * **EU Sanctions IRGC `Shahid Kaveh` Over Destructive European OT/ICS Sabotage (Adopted Dec 14 / Reported Dec 15–16):** The Council of the EU imposed **asset freezes and travel bans** on Iran's **IRGC-CEC `Shahid Kaveh`** cyber unit and three commanders (**Hamid Reza Lashgarian**, **Reza Salarvand**, **Mahdi Lashgarian**) for cyber-sabotage across France and Europe—specifically tampering with internet-exposed **refrigeration controllers across ~700 French supermarkets**, targeting **small hydroelectric plants**, and causing **at least 15 physical fires** alongside severe food and economic losses.
  * **`Sainsbury's` Christmas Breach (Disclosed Dec 15) &amp; `APEXX Global` European Airline Spillover:**
    * **Sainsbury's:** Britain's second-largest grocer confirmed a cyberattack on a specialist third-party **"Food to Order"** Christmas pre-order website, exposing customer **names, emails, home addresses, and phone numbers** (passwords, Nectar loyalty accounts, and payment cards unaffected).
    * **APEXX Global Airline Impact:** Following the London-based payment orchestrator's breach, European carriers confirmed exposure across **~500,000 Ryanair** passengers (names, contacts, booking references; payment cards safe; Ryanair paused APEXX processing), **~75,000 Jet2** customers (23 with payment details accessed), and **~100 Virgin Atlantic** customers.
  * **`UKAEA` Phased Recovery (Dec 15) &amp; `NHS Dumfries and Galloway` £102,900 ICO Fine (Dec 16):** **UKAEA** confirmed containment and phased restoration of restricted M365 services while verifying all fusion and low-carbon energy sites remained physically safe. Separately on December 16, the UK **ICO fined NHS Dumfries and Galloway £102,900** over its 2024 INC Ransom breach (4.7 TB / 474,741+ patient and staff records), citing 5-character passwords, missing remote/privileged MFA, and a 7-day intrusion detection lag.
* **Solution / Remediation:**
  1. **Remove Cold-Chain &amp; Hydro OT Controllers from Public Networks (`Shahid Kaveh`):** Audit external IPs for exposed PLC, refrigeration, HVAC, and small-hydro ICS interfaces, move them behind hardware-MFA VPN jump hosts, eliminate default vendor credentials, and configure out-of-band physical safety/temperature alarms.
  2. **Enforce Third-Party Microsite Isolation, Payment Tokenization &amp; Mandatory MFA (`Sainsbury's` / `APEXX` / `NHS`):** Limit seasonal/payment partner APIs to PCI-DSS tokens and minimal customer fields, enforce ≥12-character passwords plus phishing-resistant MFA on every remote/admin account, and validate 24/7 SOC response against lateral movement.

</details>

<details markdown="1">
<summary><strong>[2026-12-15 | 🇰🇷 KR] Ministry of Justice <code>K-ETA</code> Breach, Hanmi Pharm Group, BonIF <code>BonOrder</code> Ransomware, <code>emroCloud</code>, Pulmuone 570K &amp; <code>NemesIIS</code> Pharma Leak</strong></summary>

* **Incident Overview:** Between December 13 and December 15, 2026, BoanNews, DailySecu, and domestic outlets reported a wave of South Korean public-sector portal intrusions, pharmaceutical and food-service breaches, supply-chain SaaS leaks, and active `NemesIIS` exfiltration:
  * **Ministry of Justice (`법무부`) `K-ETA`, `Visa Portal` &amp; `HiKorea` Attacks (Hit Dec 13 / Reported Dec 14–15):** At ~15:50 KST on December 13, attackers exploited a web security vulnerability to breach the **Korea Electronic Travel Authorization (`K-ETA`)** portal, leaking personal data of **~12,000 foreign applicants**. Investigators also detected identical vulnerability-exploitation attempts against the Ministry's **Visa Portal (`비자포털`)** and **HiKorea (`하이코리아`)** portals (additional impact under probe), prompting an emergency rapid-response team, vulnerability remediation, PIPC reporting, and a police investigation.
  * **Hanmi Pharm Group (`한미약품` / `한미사이언스` / `온라인팜`) Multi-Affiliate Breach (Disclosed Dec 14):** Following abnormal external system calls around 03:00 KST on December 10 (detected Dec 11), attackers exfiltrated sensitive documents across **Hanmi Pharmaceutical**, holding company **Hanmi Science**, and distribution arm **Online Pharm (`HMP Mall`)**. Potentially exposed data spans customer, shareholder, and medical-professional records—including **RRNs**, bank accounts, **physician license and specialist certification numbers**, shareholding counts, and **health/medical info**—as well as employee RRNs, passport numbers, signatures, evaluations, salaries, family details, and job-applicant resumes.
  * **BonIF (`본아이에프`) `BonOrder` &amp; Franchise POS Ransomware Disruption (Hit Dec 12 night / Reported Dec 14):** Late on December 12 (~23:00 KST), **BonIF** (`본죽` / `본도시락` parent) detected a **ransomware attack**, shutting down affected servers and notifying KISA. Containment knocked the **`BonOrder` (`본오더`)** mobile ordering app offline and disrupted in-store kiosks and **POS** payment terminals at multiple franchises while investigators assess potential data leakage.
  * **`emroCloud` (`엠로클라우드`) SRM Breach &amp; Healience Seonmaeul (`힐리언스 선마을`) ERP Incident (Reported Dec 14–15):** Supply-chain procurement platform **emroCloud** suffered an operational portal intrusion via malicious account registrations (forcing a 5-day outage from Dec 10 to Dec 14 and a KISA report), exposing supplier records (IDs, supplier codes, company names, corporate/business registration numbers, CEO names) and **SMS logs** (request IDs, dates, notices, sender/recipient numbers). Separately, wellness resort **Healience Seonmaeul** disclosed a Dec 11 **ERP** intrusion potentially exposing current/former employee HR records and vendor contacts (server isolated and rebuilt; KISA notified).
  * **Pulmuone `#Pulmuone` (`샵풀무원`) 570K Door-PIN Leak, `NemesIIS` 5.5 GB Pharma Theft, MFDS API &amp; `LG CNS` Update (Dec 13–14):** **Pulmuone** disclosed a Dec 9 intrusion into **`#Pulmuone`** exposing up to **~570,000** members and gift recipients across 9 fields, including addresses and **shared apartment entrance PINs (`공동현관 비밀번호`)**. Threat-intel firm **Lupovis** (reported Dec 13) also observed attackers exploiting **`NemesIIS` (`CVE-2026-142748`)** via an internet-facing document gateway to pivot into **6 internal servers** at a **South Korean pharmaceutical company** and exfiltrate **~5.5 GB** of SharePoint/mail clinical-trial, licensing, and board documents. Separately, **MFDS (`식약처`)** scrubbed its Open API after discovering **118 unmasked PII records** of public-health doctors exposed since 2021, while **LG CNS** warned Dec 14 that its Dec 6 **VDI** breach may have exposed employee IDs, names, VM names, and IPs of current/former staff and partner workers.
* **Solution / Remediation:**
  1. **Patch Public E-Government, IIS &amp; ERP Stacks (`K-ETA` / `NemesIIS`):** Immediately patch internet-facing ASP.NET/IIS document gateways against **`CVE-2026-142748`** and **`CVE-2026-105519`**, rotate ASP.NET `machineKey` secrets, and audit shared government portal frameworks (`K-ETA`, `Visa Portal`, `HiKorea`) for identical input/auth flaws.
  2. **Contain Ransomware, Franchise POS &amp; SRM Portals (`BonIF` / `emroCloud` / `Healience`):** Isolate franchise kiosk/POS VLANs from corporate ERP/ordering backends with offline immutable backups; enforce strict identity vetting and approval workflows on B2B/SRM portal sign-ups (`emroCloud`) and gate internal ERP servers behind FIDO2-authenticated VPNs.
  3. **Scrub Open APIs &amp; Warn Victims of Physical/Spear-Phishing Risk (`Pulmuone` / `Hanmi` / `MFDS`):** Advise affected `#Pulmuone` shoppers to change **shared apartment entrance PINs**; warn Hanmi staff, physicians, and shareholders against targeted smishing/extortion; and add automated PII-detection gates before publishing public Open API columns.

</details>

<details markdown="1">
<summary><strong>[2026-12-14 | 🇺🇸 US / 🌐 Global] AI <code>NemesIIS</code> Wave Hits NASA &amp; ~80 US Agencies, Deloitte Payroll Breach, <code>Akira</code> Takedown, <code>DEUTZ</code>/<code>Popup Maker</code>/<code>Mailbird</code> &amp; <code>fastcore</code></strong></summary>

* **Incident &amp; Advisory Overview:** Between December 13 and December 14, 2026, *Reuters*, *BleepingComputer*, *The Hacker News*, US DOJ, Microsoft, and CISA disclosed massive AI-accelerated federal intrusions, a Big Four payroll breach, a 13-nation ransomware takedown, and three active software supply-chain compromises:
  * **AI-Driven `NemesIIS` Wave Compromises NASA, DoE &amp; Nearly 80 US Agencies (Reported Dec 14):** *Reuters* and researchers (SOCRadar, Hudson Rock, Infrawatch) revealed that threat actors using autonomous AI agents exploited Microsoft IIS/ASP.NET **`NemesIIS` (`CVE-2026-142748`)** to breach **nearly 80 US federal, state, and local agencies** (300+ total victims estimated)—including **NASA** (exposing personnel credentials and mailbox files), the **Department of Energy**, **USPTO**, National Park Service, Oak Ridge National Laboratory, Nevada National Security Site, and federal courts. The intrusions were uncovered via exposed attacker staging logs; **CISA** updated its `NemesIIS` guidance through December 14 urging post-compromise `machineKey` checks alongside **BOD 26-04** deadlines for **`CVE-2026-105519` / `TeamCity`** (Dec 13) and **`Vite CVE-2026-140097`** (Dec 14).
  * **Deloitte US Internal Payroll Data Breach (Reported Dec 14):** Accounting giant **Deloitte** began notifying US staff of a September 21 intrusion (forensic review concluded November 12) that exposed internal payroll records—including **names, SSNs, dates of birth, bank account and routing numbers, corporate credit card numbers** (excluding CVVs/expiration dates), and **compensation details**. Deloitte confirmed client systems and data were unaffected and no public leak has been detected.
  * **`Operation Dystopia` Dismantles `Akira` Ransomware Infrastructure (Announced Dec 14):** The **US DOJ, FBI, Europol, Eurojust**, and partners across **13 countries** announced the December 9 takedown of **Akira**—seizing/disrupting **300+ servers and domains** across 25 countries, imaging 750+ servers, confiscating **$3M+ / €3M+** in crypto/fiat, and arresting a 25-year-old Ukrainian hosting operator in Romania. Authorities linked Akira to ~12,000 global targets (**1,830+ confirmed US victims**, **~$400M** in US ransoms) and issued **1,650+ pre-encryption warnings** (1,000+ in the US), though some leak-site infrastructure remained resilient.
  * **Supply-Chain Attacks — `DEUTZ SerDia` (Dec 14), WordPress `Popup Maker` (Dec 13–14) &amp; `Mailbird` Windows x64 (Dec 13–14):**
    * **DEUTZ `SerDia` Updater (Microsoft Threat Intelligence, Dec 14):** Attackers hijacked `deutz-diagnose.de` to push trojanized `DeutzUpdateTool.exe` updates (Dec 2–3) delivering `ZZStealer` credential-stealing malware across hundreds of enterprises using an apparent AI-driven agentic offensive framework.
    * **WordPress `Popup Maker` (`600K+` Active Installs):** Hackers poisoned the plugin's remote notification feed in Core versions **`1.17.1–1.24.0`**, bypassing `wp_kses()` to run JS in `wp-admin`, install a rogue plugin (`WP Uploads Manager`), and create hidden admin accounts.
    * **Mailbird Next Windows x64 (`4.38.2`):** Threat actors trojanized official 64-bit Windows installers and in-app updates via a modified `Mailbird.dll` deploying Mythic-linked remote-access malware (macOS/mobile unaffected).
  * **Unpatched Python `fastcore` Tar-Slip RCE (`CVE-2026-65320`, CVSS 9.2 — Reported Dec 14):** Researchers warned that **`CVE-2026-65320`** in `fastcore.xtras.untar_dir()` / `_unpack()` (`<= 2.2.44+`) remains **unpatched** months after disclosure and public PoC, letting crafted TAR archives write arbitrary files via `shutil.unpack_archive()` in ML/notebook pipelines (`Colab`, `Kaggle`, `ghapi`, `fastdownload`).
* **Solution / Remediation:**
  1. **Audit IIS `machineKey`s &amp; Complete KEV Mandates (`NemesIIS` / `Vite`):** Confirm Microsoft Dec 8/10 IIS patches are live, **rotate ASP.NET `machineKey` values** on every internet-facing server to evict post-patch persistence, and verify `Vite` (`CVE-2026-140097`) and `TeamCity` (`CVE-2026-136858`) remediations.
  2. **Patch `Popup Maker` Offline &amp; Upgrade `Mailbird` / Inspect `DEUTZ SerDia`:** Update **Popup Maker** to **`1.25.0+`** via **WP-CLI, FTP, or hosting panel** *without* opening `wp-admin` first and audit WordPress admin users/plugins; update **Mailbird** to **`4.39.1+`** (run its built-in malware check and treat flagged PCs as compromised); and isolate/reimage endpoints running **`DeutzUpdateTool.exe`** from Dec 2–3 while rotating browser, cloud, and VPN credentials.
  3. **Wrap Python `fastcore` Archive Extraction &amp; Harden Payroll/Host Hygiene (`CVE-2026-65320` / `Deloitte`):** Avoid calling `fastcore.xtras.untar_dir()` on untrusted TAR files until patched (enforce `tarfile.extractall(..., filter="data")` or explicit `os.path.realpath` containment checks), and enforce hardware MFA and credit-monitoring safeguards for HR/payroll environments.

</details>

<details markdown="1">
<summary><strong>[2026-12-14 | 🇪🇺 EU / 🇬🇧 UK] UK &amp; Poland Blame &amp; Sanction Russian <code>FSB Centre 16</code> Over Energy-Grid Attacks &amp; Cold-Chain OT Warnings</strong></summary>

* **Incident Overview:** On December 14, 2026, the United Kingdom and Poland issued a landmark state-level attribution and sanctions package targeting critical national infrastructure cyber threats, alongside European ransomware and OT/ICS hygiene developments:
  * **UK &amp; Poland Formally Attribute Energy-Sector Cyberattacks to Russian `FSB Centre 16` (Dec 14):** British Prime Minister Andy Burnham and UK intelligence authorities—in coordination with Poland—formally attributed a **June 2026 offensive cyberattack** against an undisclosed **UK energy-sector organization** to Russia's **`FSB Centre 16`** radio-electronic intelligence unit, marking the first public attribution of a Russian state cyber strike on British energy infrastructure. While the UK energy supply and nuclear sector remained unaffected, London imposed **immediate asset-freeze sanctions on `FSB Centre 16`** and linked the unit to the **December 2025 cyberattack on Poland's power grid** (which targeted **RTUs and HMIs** and threatened electricity for ~500,000 people), prompting urgent NCSC/Ofgem defensive briefings for energy operators.
  * **European Takedown Fallout &amp; Cold-Chain OT/ICS Exposure Advisories (Dec 14):** Alongside Europol and Eurojust's **`Operation Dystopia`** announcement (highlighted by the arrest in **Romania** of an Akira hosting operator and an estimated **€355M** in global/European extortion), European ICS monitors reiterated urgent warnings over internet-exposed commercial refrigeration controllers (**Danfoss**, **Dixell**, **Copeland**) exploited across France, Germany, the UK, and Nordic supermarkets/cold-chain facilities.
* **Solution / Remediation:**
  1. **Harden Grid RTU/HMI &amp; Energy Control Networks (`FSB Centre 16`):** Isolate substation **RTUs**, **HMIs**, and OT management planes behind jump hosts with hardware FIDO2 MFA, monitor for anomalous reconnaissance or firmware/configuration changes, and subscribe to NCSC/national CERT energy-sector threat feeds.
  2. **Remove Commercial OT Controllers from Public Internet &amp; Enforce Offline Recovery:** Audit Shodan/external attack surfaces for exposed HVAC/refrigeration controllers (Danfoss/Dixell/Copeland), replace default vendor credentials, place controllers behind VPN/zero-trust gateways, and verify offline backups to defend against residual **Akira** extortion operations.

</details>

<details markdown="1">
<summary><strong>[2026-12-13 | 🇰🇷 KR] Press Arbitration Commission ID Leak, Gangnam Unni 1.72M Expansion, Woongjin ThinkBig HR Leak, Haengbok ICT &amp; <code>MetaEncryptor</code></strong></summary>

* **Incident Overview:** Between December 11 and December 13, 2026, BoanNews and DailySecu reported new public-sector ID-document breach risks, expanded healthcare and edtech disclosures, agricultural settlement-account leaks, and domestic ransomware extortion claims across South Korea:
  * **Press Arbitration Commission (`언론중재위원회`) Electronic Application System Breach (Reported Dec 13):** Attackers exploited an **operating system (OS) vulnerability** at 01:22 KST on December 10 to gain unauthorized access to the electronic application system (`전자신청시스템`) server and query its database (detected December 11 at 17:38 KST; reported to KISA). Beyond names, contacts, and addresses of mediation applicants, agents, and respondents, filings from **2026 onward** faced potential exposure of uploaded **identity-verification document copies** (Resident Registration Cards, driver's licenses, passports, and family relation certificates).
  * **Gangnam Unni (`강남언니` / Healing Paper) 1.72M-User Medical &amp; Photo Leak Expansion (Reported Dec 11–12):** During a PIPC probe into its September breach, operator **Healing Paper** disclosed an earlier **July 2–6** intrusion exploiting the **same consultation-request API vulnerability**, bringing total confirmed impact to **1.72 million users** (**~1.25 million domestic**, **~470,000 overseas**). Exposed records include names, contacts, birth dates, clinic visit/consultation/procedure histories, scheduled surgery dates, consultation memos, and (for Korean users) **uploaded procedure photos**.
  * **Woongjin ThinkBig (`웅진씽크빅`) Expanded Breach &amp; Employee HR Leak (Disclosed Dec 12):** Woongjin ThinkBig revised its breach scope upward to **5,441 leaked records** across **six services** (led by *AI Speaking* with 5,294 records, alongside *SmartAll* diagnostic assessments and LMS) caused by API exploitation. In addition to guardian and child names, birth dates, and learning records, the expanded notice confirmed leakage of **teacher and employee HR data** (employee IDs, ranks, and **salary amounts**).
  * **Haengbok ICT (`행복ICT`) / Sejong Local Food (`세종로컬푸드`) Settlement Leak &amp; `MetaEncryptor` Claims (Dec 11–13):** Following December 4 unauthorized access that left DB dump files on outsourced operator **Haengbok ICT**'s server, a December 11 joint notice (reported Dec 13) confirmed actual leakage of *Singsing Market* (`싱싱장터`) member PII plus **producer farm representative contacts, business registration numbers, and agricultural sales settlement bank accounts** (bank names, account numbers, and account holders). Separately on December 11, DailySecu reported that ransomware group **MetaEncryptor** listed South Korean firms **`Gnsoft Co., Ltd.`** and **`SM Information Co., Ltd.`** on its dark-web leak site (dated Dec 3), demanding **$500,000 each** (actual breach scope under investigation).
* **Solution / Remediation:**
  1. **Patch OS/Web Stacks &amp; Quarantine Uploaded ID Documents (`언론중재위원회`):** Apply overdue OS security patches across public-facing portals, replace permanent database/filesystem retention of raw ID/passport scans with short-lived encrypted object storage and auto-purge policies post-verification, and warn applicants against identity-theft phishing.
  2. **Audit Partner/Consultation APIs for BOLA &amp; Rate Anomalies (`강남언니` / `웅진씽크빅`):** Perform retrospective log sweeps across all historical API endpoints whenever an API flaw is patched so earlier intrusion windows are not missed; enforce strict object-level authorization, separate HR payroll tables from student-facing app databases, and alert staff/users to targeted extortion or smishing.
  3. **Verify Outsourced Vendor DB Security &amp; Ransomware Exposure (`행복ICT` / `MetaEncryptor`):** Prohibit outsourced SaaS/IT operators from leaving unencrypted DB dumps on application hosts, monitor agricultural/B2B settlement account change requests out-of-band, and inspect EDR/ad-hoc external access logs for indicators of **MetaEncryptor** staging.

</details>

<details markdown="1">
<summary><strong>[2026-12-12 | 🇪🇺 EU / 🇬🇧 UK] Czech Interior Ministry &amp; <code>eDoklady</code> Shutdown, UK Atomic Energy Authority (<code>UKAEA</code>), <code>Chaos</code> Takedown &amp; <code>WalletLink</code></strong></summary>

* **Incident Overview:** Between December 11 and December 12, 2026, major European national e-government outages, UK nuclear-research IT disruptions, cross-border ransomware takedowns, and European banking malware campaigns were disclosed:
  * **Czech Ministry of the Interior &amp; `eDoklady` National IT Shutdown (Hit Dec 10 / Reported Dec 11–12):** After detecting a "very serious and forceful" cyberattack on December 10, the **Czech Ministry of the Interior** (alongside public bodies including the Financial Administration) disconnected core IT networks from the public internet to prevent data exfiltration. The containment shutdown knocked offline the **Citizen Portal (*Portál občana*)**, **Public Administration Portal (`PVS`)**, **`eDoklady`** mobile digital ID app, Interior Ministry/police/fire websites, and state issuance of passports, ID cards, and driver's licenses (emergency lines `112`/`158`/`150` remained operational, while the Czech National Bank restricted foreign web access outside Czechia/Slovakia). **NÚKIB** and police cybercrime unit **NCTEKK** opened investigations into this second `eDoklady` disruption in 12 days.
  * **UK Atomic Energy Authority (`UKAEA`) Cyber Incident (Confirmed Dec 11 / Contained Dec 12):** The UK's nuclear fusion R&amp;D agency **UKAEA** confirmed on December 11 a cyber incident beginning around December 9, prompting a multi-day precautionary shutdown of Microsoft 365 email and Teams at its Culham campus while the **NCSC** assisted recovery (containment announced evening December 12). UKAEA confirmed all operational sites, nuclear research facilities, and safety systems remained completely safe and isolated from the office-IT disruption.
  * **German &amp; Europol `Operation Checkmate` Dismantles `Chaos` Ransomware (Reported Dec 8–11):** Oldenburg prosecutors and Lower Saxony LKA—jointly with the FBI, HSI, France, Poland, Ukraine, and Europol—seized Tor/clearnet extortion infrastructure of **Chaos** (confirmed rebrand of **BlackSuit / Royal / Conti**), while Ukrainian cyber police conducted ~66–70 searches and arrested **4 core suspects**. Authorities linked the syndicate to **670+ global victims**, **$500M+ in ransom demands**, and **$370M+ in damages**, driven largely by IT-helpdesk vishing/social engineering.
  * **`WalletLink` Chromium Extension Hijacks Italian &amp; German Banking Sessions (Disclosed Dec 10–11):** Fraud researchers at **Cleafy** and Malwarebytes detailed the **WalletLink** malicious browser extension (targeting Chrome/Edge via invoice-phishing lures) aimed at **14 major banks in Italy and Germany**. Operating as a Man-in-the-Browser / Automated Transfer System (`ATS`), it silently intercepts active banking sessions to rewrite recipient IBANs and transfer amounts while forging normal confirmation screens to bypass MFA/SCA.
* **Solution / Remediation:**
  1. **Segregate Citizen e-ID &amp; Research IT from OT/Safety Planes (`Czechia` / `UKAEA`):** Maintain strict air-gaps or unidirectional diodes between office collaboration suites (M365/Teams/CMS) and physical nuclear/industrial control planes, and keep documented offline contingency workflows for citizen ID verification and passport issuance.
  2. **Defend Against IT-Helpdesk Vishing &amp; Browser-Extension Fraud (`Chaos` / `WalletLink`):** Enforce out-of-band callback verification and phishing-resistant FIDO2 MFA before helpdesk password resets or remote-support enrollment; lock down enterprise Chrome/Edge extension allowlists via policy (`ExtensionInstallBlocklist` / `ExtensionInstallAllowlist`) and alert European retail/corporate banking users to invoice-phishing extension installs.

</details>

<details markdown="1">
<summary><strong>[2026-12-12 | 🇺🇸 US / 🌐 Global] CISA KEV <code>Vite</code> RCE (<code>CVE-2026-140097</code>) &amp; <code>TeamCity</code>, GitHub 4,300-Repo Update, <code>Citrix NetScaler</code> &amp; <code>Fortinet</code> SSRF</strong></summary>

* **Advisory Overview:** Between December 10 and December 12, 2026, **US CISA**, **GitHub**, **Citrix**, **Fortinet**, and **KISA** published critical KEV mandates, final breach-forensic disclosures, and perimeter/dev-server patches:
  * **CISA KEV Additions — `Vite` Dev-Server RCE (`CVE-2026-140097`, CVSS 9.1 — KEV Dec 11, Due Dec 14) &amp; `TeamCity` (`CVE-2026-136858`, CVSS 9.1 — KEV Dec 10, Due Dec 13):** CISA added **Vite** (`vite` `4.0.0+` / `vite-plus`) to **KEV** on December 11 after Unit 42 observed active exploitation of internet-exposed `--host` / `server.host` development servers via improper virtual-module escaping (`__vite-browser-external:`, `__vite-optional-peer-dep:`) to read local files and execute **steganographic Rust loaders** (hiding shellcode inside fake battery-chemistry TSV tables) delivering **Havoc C2** (`cellbudget.exe`). CISA also added **JetBrains TeamCity On-Premises (`CVE-2026-136858`)** to KEV on December 10 and updated its emergency IIS alert on December 11 to bundle **`CVE-2026-105519`** alongside **`NemesIIS` (`CVE-2026-142748`)** amid warnings of **`ARTEX`** AI-automated ASP.NET `machineKey` harvesting and active probing for **`iis2bleed` (`CVE-2026-145705`)**.
  * **GitHub Final Forensic Disclosure on May 2026 Supply-Chain Breach (Published Dec 10–11):** Concluding its external forensic review of the May 2026 malicious **`Nx Console` VS Code extension (`18.95.0`)** OAuth-token theft, GitHub confirmed attackers copied **~4,300 internal repositories** (up from 3,800) and ran unauthorized **GitHub Actions** workflows across **11 internal repos** to exfiltrate secrets before deleting logs. Exposed internal files contained limited enterprise customer support/administrative metadata and a **GitHub Enterprise Server (`GHES`)** update-package signing key (rotated out-of-band in May; customer-hosted code repositories remained unaffected).
  * **Citrix NetScaler 6 Critical Flaws (Dec 10–11) &amp; Fortinet OFTP SSRF (`CVE-2026-126260`, CVSS 9.0 — `FG-IR-26-274` / KISA):** **Citrix** patched six critical flaws across customer-managed **NetScaler ADC, Gateway, SVM, and Console**, led by **NetScaler SVM** management-IP auth bypass **`CVE-2026-141110`** (CVSS 9.4), **NetScaler Console/Agent** root privilege escalation **`CVE-2026-141123`** (CVSS 9.4), and Gateway/AAA/LB/CS memory overflows **`CVE-2026-141111`** and **`CVE-2026-141112`** (CVSS 9.3). Separately, **Fortinet** and **KISA** warned of unauthenticated **OFTP SSRF** **`CVE-2026-126260`** in **FortiAnalyzer** and **FortiManager** (`8.0.0`, `7.6.0–7.6.7`, `7.4.0–7.4.11`).
* **Solution / Remediation:**
  1. **Upgrade Vite, TeamCity &amp; Verify IIS/KEV Deadlines (`Dec 13–14`):** Upgrade **Vite** immediately to **`6.4.6+`**, **`7.3.8+`**, **`8.1.7+`**, **`8.2.5+`**, or **`8.3.7+`** (and **`vite-plus 1.5.1+`**) and prohibit exposing dev servers via `--host` on untrusted networks; verify **TeamCity On-Premises** is at **`2026.1.7+`**, **`2026.2.3+`**, or **`2026.3+`**; and confirm Dec 10–13 Microsoft IIS OOB patches and `machineKey` rotations are complete.
  2. **Harden IDE Extensions &amp; Verify GHES Update Integrity (`GitHub`):** Enforce allowlists and publisher verification for VS Code/IDE extensions (blocking untrusted `Nx Console` versions), audit GitHub Actions secret scoping/log retention, and ensure **GitHub Enterprise Server** appliances trust only post-May rotated signing keys.
  3. **Patch Citrix NetScaler &amp; Fortinet Management Appliances:** Update **NetScaler ADC/Gateway/SVM** to **`14.1-73.64+`** or **`13.1-64.43+`** and **NetScaler Console** to **`14.1-74.36+`**; upgrade **FortiAnalyzer/FortiManager** to **`8.0.1+`**, **`7.6.8+`**, or **`7.4.12+`** and restrict **OFTP**, SVM, and Console management IPs away from the public internet.

</details>

<details markdown="1">
<summary><strong>[2026-12-11 | 🇰🇷 KR] LG 3-Affiliate Joint Probe (<code>LG CNS</code> / <code>LGES</code> / <code>LG Electronics</code>), Lotte ON 7.14M Breach, Coway 78K Hack, <code>SOOP</code> Token Leak &amp; Ice Cream Media Fine</strong></summary>

* **Incident Overview:** Between December 9 and December 11, 2026, BoanNews, DailySecu, KISA, MSIT, and the PIPC reported a government-led investigation into linked conglomerate intrusions alongside major South Korean e-commerce, home-appliance, streaming, and edtech data breaches:
  * **LG Group 3-Affiliate Joint Public-Private Investigation (`LG CNS`, `LG Energy Solution`, `LG Electronics` — Launched Dec 11):** After **LG CNS** and **LG Energy Solution** reported cyber incidents to KISA on December 6—followed by **LG Electronics** on December 8 involving suspected Cloud PC (`VDI`) and corporate system compromises—the Ministry of Science and ICT (**MSIT**) convened an emergency review committee on December 10, classified the linked incidents as a **"major cyber incident" (`중대한 사고`)**, and formally launched a **Joint Public-Private Investigation Team (`민관합동조사단`)** on December 11 (comprising MSIT, MOTIE, KISA, and private cloud, malware, and forensics specialists) to determine root causes, cross-affiliate lateral paths, and total impact.
  * **Lotte ON (`롯데온`) 7.14M-Member Data Breach (Disclosed Dec 10):** Lotte Shopping's e-commerce platform disclosed that external attackers abused abnormal system calls and illegal logins on December 5 (detected December 7; disclosed December 10), affecting **~7.14 million personal members**. Roughly **3.36 million** had **CI** identity-linkage values exposed, while **3.78 million** faced potential leakage of names, IDs, phone numbers, emails, birth dates, refund bank accounts, personal customs clearance codes (`개인통관고유부호`), order histories, delivery addresses, and **shared apartment entrance PINs (`공동현관 비밀번호`)**.
  * **Coway (`코웨이`) Sales Mobile Order System Breach (Disclosed Dec 10):** Attackers exploited an authentication vulnerability in Coway's salesperson (`코디`) mobile ordering service between December 8 and 9 to harvest data on **~78,000 customers** (names, phone numbers, partial road-name addresses, order histories, and assigned salesperson names; RRNs unaffected). Roughly **900 customers** additionally had birth dates, genders, card/bank names, card expiration dates, and encrypted/partial prefix card or account numbers exposed.
  * **SOOP (`숲`) Store SQL Injection &amp; Ice Cream Media (`아이스크림미디어`) PIPC Fine (Dec 9–10):** Streaming platform **SOOP** disclosed on December 9 that a December 6 **SQL injection** attack targeting its **Sooptore (`숲토어`)** partner admin feature leaked records of **668 users**, including user IDs, order/payment amounts, point/credit histories, and external integration **access/refresh tokens** (immediately blocked/invalidated and reported to KISA). Separately, on December 10, Korea's **PIPC** fined edtech firm **Ice Cream Media** **1.722 billion KRW** (`17억 2,200만 원`) after an admin-access control lapse exposed **~450,000** teacher/member records undetected for 9 months.
* **Solution / Remediation:**
  1. **Segregate VDI Management Planes from Manufacturing &amp; Corporate Networks (`LG` Probe):** Enforce strict network segmentation and hardware FIDO2 MFA on Cloud PC (`VDI`) management servers, restrict cross-affiliate trust/identity federation, and verify endpoint EDR telemetry before restoring interconnected enterprise services.
  2. **Harden Mobile APIs, Rotate Door/Customs Credentials &amp; Warn Users (`Lotte ON` / `Coway`):** Audit mobile ordering and partner APIs for broken object-level authorization (BOLA/IDOR) and abnormal query rates; advise affected Lotte ON users to **change shared apartment entrance PINs**, reissue personal customs clearance codes, and watch for refund/delivery smishing.
  3. **Eliminate SQL Injection &amp; Admin Exposure (`SOOP` / `Ice Cream Media`):** Enforce parameterized queries across partner/e-commerce backends, immediately revoke/rotate OAuth access and refresh tokens on any suspicious DB access, and gate all admin consoles behind IP allowlists, MFA, and automated anomaly alerts.

</details>

<details markdown="1">
<summary><strong>[2026-12-11 | 🇺🇸 US / 🌐 Global] Microsoft OOB IIS Zero-Day (<code>CVE-2026-105519</code>), <code>NemesIIS</code> Mass <code>Mallox</code> Attacks, CISA KEV (Cisco <code>AsyncOS</code>, <code>F5</code>, <code>PAN-OS</code>, <code>Linux</code>, <code>WhatsApp</code>), <code>Fortinet</code> &amp; <code>SAP</code> CVSS 10.0</strong></summary>

* **Advisory Overview:** Between December 9 and December 11, 2026, **US CISA**, **Microsoft**, **KISA (KrCERT/CC)**, **Cisco**, **Fortinet**, **F5**, **Palo Alto Networks**, **SAP**, and **Apache** issued emergency out-of-band updates and **KEV** mandates amid widespread active exploitation:
  * **Microsoft Emergency OOB IIS Zero-Day (`CVE-2026-105519`, CVSS 8.1 — CISA KEV Dec 10, Due Dec 13) &amp; `NemesIIS` (`CVE-2026-142748`, CVSS 9.8 — KEV Dec 9, Due Dec 12) Mass Exploitation:** While investigating **NemesIIS**—which escalated into mass automated/AI-assisted exploitation across **1,300–3,200+ IIS servers** within 48 hours (per Huntress and Cynet telemetry) to steal ASP.NET `machineKey` values, install webshells/cryptominers, escalate via `GodPotato`, and deploy **`Mallox` ransomware**—Microsoft shipped **December 10 out-of-band (OOB) cumulative updates** for **`CVE-2026-105519`**, an actively exploited IIS path-equivalence access-bypass/RCE flaw affecting ASP.NET Forms authentication. CISA added both flaws to **KEV** under BOD 26-04 with 3-day emergency deadlines.
  * **CISA KEV Additions (Dec 9–10) &amp; Fortinet Auth Bypass (`CVE-2026-147577`, CVSS 9.6 — KISA Dec 10):**
    * **Cisco Secure Email Gateway (`CVE-2026-131530`, KEV Dec 9, Due Dec 12):** Actively exploited zero-day in the **AsyncOS** Anti-Spam email-header parser allowing unauthenticated attackers to chain weaknesses for **root** OS command execution.
    * **F5 BIG-IP APM (`CVE-2026-145717`, CVSS 9.8 — KEV Dec 9, Due Dec 12) &amp; AI Guardrails (`CVE-2026-144435`, KEV Dec 9, Due Dec 23):** Eval-injection RCE in BIG-IP APM (`21.1.0`, `17.5.0–17.5.1`, `17.1.0–17.1.3`) with VDI profiles configured, plus SSRF in F5 AI Guardrails / Red Team (`10.102.0–10.160.5`).
    * **Palo Alto Networks PAN-OS SAML (`CVE-2026-0342`, KEV Dec 10, Due Dec 24):** Actively exploited SAML cryptographic signature-validation flaw forcing firewall reboot loops into maintenance mode (DoS) or unauthorized internal requests.
    * **Linux Kernel (`CVE-2026-52910`, CVSS 7.8 — KEV Dec 9, Due Dec 12) &amp; Meta WhatsApp Android (`CVE-2026-23871`, KEV Dec 9, Due Dec 23):** Actively exploited cBPF UDP `reuseport` RCU use-after-free privilege escalation and Click-to-WhatsApp IP-disclosure flaw.
    * **Fortinet FortiManager / FortiAnalyzer (`CVE-2026-147577`, CVSS 9.6 — Advisory `FG-IR-26-290`, KISA Dec 10):** Actively exploited unauthenticated web-admin bypass affecting `8.0.1–8.0.2` and `7.6.8` (IOC `/tmp/a_auth_keys.bak`; attack IPs `166.88.100.226`, `13.193.195.208`, `96.126.191.254`, `107.149.105.246`).
  * **SAP Dual CVSS 10.0 Patch Day (KISA `#2672`, Dec 9), Apache `mod_http2` RCE (`CVE-2026-137827`) &amp; CISA ICS Advisories (Dec 10):** SAP's 38-update bundle included two unauthenticated **CVSS 10.0** flaws—**SAP Commerce Cloud `yForms` (`CVE-2026-120171`, Note `#3847861`)** and **SAP BTP Kyma Runtime API Gateway (`CVE-2026-120164`, Note `#3850693`, `<= 3.12.1`)**—alongside **S4CRM (`CVE-2026-109795`, CVSS 9.9)** and **SEEBURGER BIS (`CVE-2026-40477`, CVSS 9.8)**. Apache patched `mod_http2` memory corruption/RCE (`2.4.17–2.4.71`, affecting reverse-DNS lookups) in **`2.4.72`**, while CISA issued Dec 10 ICS advisories (`ICSA-26-344-02/-04/-05/-06`) for CyberPower PowerPanel (`4.12.4`), Sungrow Logger1000A, Sunhillo Sureline (`< 9.1.5`), and Systerel S2OPC (`CVE-2026-142466`).
* **Solution / Remediation:**
  1. **Deploy Microsoft Dec 10 OOB Patches &amp; Rotate IIS `machineKey`s Before Dec 12–13:** Install **`KB5143580`** (Server 2025, Hotpatch `KB5143588`), **`KB5143584`** (Server 2022), **`KB5143582`** (Server 2019), **`KB5143581`** (Server 2016), **`KB5143579`** (`KB5143587` Win 11 `24H2`–`26H2`), or **`KB5143583`** (Win 10 `22H2`) alongside December .NET Framework updates; **regenerate ASP.NET `machineKey` secrets** and hunt IIS hosts for webshells or `Mallox` staging.
  2. **Patch Edge Gateways, Network Appliances &amp; KEV Targets:** Update **Cisco SEG** Anti-Spam engine to **`3.13.3-118+`** (no reboot needed); upgrade **FortiManager/FortiAnalyzer** to **`8.0.3+`** or **`7.6.9+`** and check `diagnose system filesystem list tmp` for `/tmp/a_auth_keys.bak`; apply **F5 BIG-IP APM** Engineering Hotfixes (`21.1.0.4.0.48.3-EHF+`, `17.5.1.11.0.177.12-EHF+`, `17.1.3.7.0.57.4-EHF+`) and **AI Guardrails `10.160.5.1+`**; upgrade **PAN-OS** to **`12.2.4-h5+`**, **`12.1.11-h1+`**, **`11.2.16-h4+`**, **`11.1.16-h8+`**, or **`10.2.18-h16+`**; update **Linux kernels** (`7.1-rc3+`, `7.0.13+`, `6.18.36+`, `6.12.94+`, `6.6.143+`, `6.1.176+`, `5.15.210+`, `5.10.259+`) and **WhatsApp Android** (`2.26.35.74+`).
  3. **Remediate SAP CVSS 10.0, Apache `mod_http2` &amp; ICS Software:** Implement **SAP Notes `#3847861`** (rebuild/redeploy Commerce Cloud) and **`#3850693`** (upgrade Kyma API Gateway), upgrade **Apache HTTP Server** to **`2.4.72+`**, and apply **Sunhillo Sureline `9.1.5+`** and vendor patches for **CyberPower**, **Sungrow**, and **Systerel S2OPC** behind segmented OT firewalls.

</details>

<details markdown="1">
<summary><strong>[2026-12-10 | 🇺🇸 US] AI-Driven Attacks Hit 17+ State Unemployment Systems (<code>Texas</code> / <code>Wisconsin</code>) &amp; <code>LifeStance Health</code> <code>Redwire</code> 1.68M-User Breach Fallout</strong></summary>

* **Incident Overview:** Between December 9 and December 10, 2026, US federal labor officials, state agencies, *The Guardian*, *CNN*, *TechCrunch*, and *Have I Been Pwned* reported widespread AI-automated public-benefit fraud attacks and major healthcare extortion fallout:
  * **Coordinated AI-Assisted Attacks on 17+ US State Unemployment Systems (Briefed Dec 9 / Reported Dec 9–10):** During a December 9 briefing with the **US Department of Labor (DOL)**, state workforce officials reported a surge of automated, suspected **AI-driven cyberattacks** beginning December 4 across **at least 17 states**. Threat actors used machine-speed automation to file fraudulent claims under **stolen identities of deceased individuals** and execute mass unauthorized changes to claimant **email addresses and direct-deposit bank accounts**. **Wisconsin** and **Texas** (Texas Workforce Commission) took online portals or business systems offline for emergency protection, alongside outages or access restrictions in Kansas, Maryland, Missouri, New Jersey, Pennsylvania, South Carolina, South Dakota, and Utah; the **DOL Office of Inspector General** and federal law enforcement opened a criminal investigation.
  * **LifeStance Health `Redwire` Vendor Breach Verified at 1.68M Emails &amp; Legal Actions (Dec 9–11):** Following direct patient extortion emails from **Redwire** claiming ~2.1 million stolen records, *Have I Been Pwned* confirmed **1,683,676 unique email addresses** tied to a compromised third-party marketing/patient-engagement vendor—exposing names, phone numbers, healthcare providers, insurance carriers, appointment dates, support tickets, and survey responses (EHR, SSNs, and financial data unaffected), triggering multiple privacy and securities investigations around December 9–11.
* **Solution / Remediation:**
  1. **Add Machine-Speed Fraud &amp; Bank-Change Friction on Benefit Portals:** Require phishing-resistant MFA or re-verified identity tokens before modifying claimant emails or direct-deposit routing numbers, deploy behavioral bot detection against AI-paced submissions, and cross-check claims against death master registries in real time.
  2. **Isolate Healthcare Engagement Vendors from Sensitive Notes:** Prohibit third-party marketing/survey platforms from ingesting detailed support tickets or clinical appointment metadata, enforce strict data-retention limits, and alert patients never to open links in direct extortion emails.

</details>

<details markdown="1">
<summary><strong>[2026-12-10 | 🇪🇺 EU / 🇬🇧 UK / 🇨🇭 CH] UK <code>Tesco</code> (<code>Stuart</code>) Logistics Breach, <code>Nestlé</code> Official Breach Confirmation &amp; UK £194M National Cyber Action Plan</strong></summary>

* **Incident Overview:** Between December 9 and December 10, 2026, major UK retail supply-chain breach disclosures, global Swiss food-giant confirmations, and national UK/EU cyber-resilience initiatives emerged:
  * **Tesco `Whoosh` / `Stuart` Last-Mile Supply-Chain Breach (Disclosed Dec 10):** Britain's largest supermarket chain **Tesco** began notifying *Whoosh* rapid-delivery customers of a data breach after hackers compromised third-party last-mile courier platform **Stuart**, exposing customer **names, residential addresses, telephone numbers, and dates of birth**. Tesco confirmed its internal networks, accounts, passwords, and payment card data remained secure and immediately redirected rapid-delivery orders to alternative couriers (while fellow Stuart customer **Iceland** monitored for potential impact).
  * **Nestlé Official Cyberattack Confirmation (Dec 10):** Following December 8 extortion threats by **Emperador** ($80 million Monero/Bitcoin demand over 51 GB / ~988,000 files ahead of a December 26 leak deadline) and overlapping claims by **The Cabal**, Swiss giant **Nestlé** formally confirmed on December 10 that attackers accessed internal systems and stole employee, customer, and partner records while business operations remained unaffected.
  * **UK 40-Point National Cyber Action Plan &amp; Foreign Office Sanctions (Launched Dec 9):** Framing cyber threats (~£15B annual UK impact) as a "time of national reckoning," UK Security Minister Dan Jarvis launched a **40-measure National Cyber Action Plan** backed by **£194 million**—including **£60 million** for an AI-driven national **"Cyber Shield"**, legislation banning public-sector and **CNI** operators from paying ransoms, mandatory corporate ransomware reporting, and *Computer Misuse Act* researcher protections—paired with UK Foreign Office sanctions on cyber-intrusion actors (as EU/CISA officials met at the Dec 9–10 Limassol Cyber &amp; AI Summit on **NIS2** and critical infrastructure defense).
* **Solution / Remediation:**
  1. **Minimize &amp; Tokenize Logistics Partner PII (`Tesco` / `Stuart`):** Strip non-essential fields (such as dates of birth) from last-mile courier API payloads, enforce short-lived delivery tokens instead of persistent customer profiles, and maintain multi-carrier failover agreements.
  2. **Validate Offline CNI Recovery &amp; Third-Party Exposure (`Nestlé` / `UK CNI`):** Test clean-room restoration workflows to satisfy UK/EU no-ransom and **NIS2** mandates, monitor Entra ID/corporate directories for bulk exports, and alert affected consumers against delivery-themed phishing.

</details>

<details markdown="1">
<summary><strong>[2026-12-09 | 🇺🇸 US / 🇰🇷 KR / 🌐 Global] Microsoft Record 1,541-Flaw Patch Tuesday (<code>NemesIIS</code>, <code>iis2bleed</code>), Exchange Zero-Day (CISA KEV), TeamViewer CVSS 10.0 &amp; KISA <code>NVIDIA</code>/<code>Atlassian</code> Advisories</strong></summary>

* **Advisory Overview:** Between December 7 and December 9, 2026, **US CISA**, **Microsoft**, **KISA (KrCERT/CC)**, **TeamViewer**, and security researchers issued emergency advisories covering actively exploited mail-server zero-days, record-setting Patch Tuesday RCEs, remote-access takeover flaws, and GPU/CI-CD/kernel vulnerabilities:
  * **Microsoft Exchange Server OWA Zero-Day (`CVE-2026-145693`, CVSS 9.3 Critical — CISA KEV Dec 7, Due Dec 10):** Actively exploited XSS/spoofing flaw in **Exchange Server Subscription Edition (SE)** Outlook Web Access (`OWA`); a crafted email triggers arbitrary JavaScript execution in a victim's browser session to read or send mail (Exchange Online is unaffected; Exchange 2016/2019 are out of support). Because **no permanent patch was immediately available**, Microsoft pushed emergency **Content Security Policy (CSP)** mitigations via `EEMS` and `EOMT.ps1`, while CISA rushed the flaw into **KEV** on December 7 with a **December 10, 2026** federal remediation deadline.
  * **Microsoft Record December 2026 Patch Tuesday (Dec 8 US / Dec 9 KST — KISA `#2670`):** Microsoft's largest Patch Tuesday on record addressed **1,541 flaws** per BleepingComputer (~1,331 core MSRC CVEs), including **105 Critical** issues and **4 zero-days** (`CVE-2026-145693`, Azure APIM `CVE-2026-139934`, plus publicly disclosed Windows Narrator lock-screen bypass **`CVE-2026-135312`** and Entra Connect EoP **`CVE-2026-20961`**). Highlights include:
    * **`NemesIIS` (`CVE-2026-142748`, CVSS 9.8 Critical):** Pre-auth .NET Framework (`3.5`–`4.8.1`) compilation-pipeline RCE via a single HTTP request against default IIS/ASP.NET servers (also affecting Exchange and SharePoint stacks).
    * **`iis2bleed` (`CVE-2026-145705`, CVSS 7.5 → RCE chain):** Windows `http.sys` HTTP/2 &amp; HTTP/3 out-of-bounds read leaking IIS worker memory (`web.config` `machineKey`) to achieve full RCE.
    * **SharePoint Server SE (`CVE-2026-130196`, CVSS 9.8)** unauthenticated deserialization RCE and **Microsoft Defender (`CVE-2026-13332`)** automated-scan RCE.
  * **TeamViewer Unauthenticated Network RCE Chain (`CVE-2026-125690`, CVSS 10.0 Critical — Dec 7–8):** Zero-interaction RCE across **TeamViewer Remote, Tensor, and ONE** clients; TeamViewer enacted temporary server-side restrictions limiting unpatched clients to previously connected partners and urged immediate updates.
  * **KISA Advisories — NVIDIA GPU Drivers (`#2669`, Dec 7) &amp; Atlassian Jira Data Center (`#2671`, Dec 8):** KISA urged immediate patching of actively targeted NVIDIA GPU kernel memory flaws **`CVE-2026-47561`**, **`CVE-2026-47511`**, and **`CVE-2026-47500`** (CVSS 7.8) alongside Atlassian Jira Software / Service Management Data Center path-traversal flaws **`CVE-2026-21606`** and **`CVE-2026-21607`** (`10.3.26` / `11.3.12`).
  * **Linux Kernel TCP Port-Hijacking (`CVE-2026-143532`) &amp; Apereo CAS AI-Exploited Zero-Day:** A 9-year-old `SO_REUSEPORT` flaw (since Linux `4.11`) lets unprivileged local users silently hijack another service's TCP port, while CrowdStrike disclosed AI-assisted exploitation of an unauthenticated SpEL injection zero-day (no CVE assigned) in **Apereo CAS**.
* **Solution / Remediation:**
  1. **Mitigate Exchange OWA Before Dec 10 &amp; Deploy December Patch Tuesday:** Verify `EEMS` has applied the emergency CSP rule on every Exchange SE mailbox server (or run `.\EOMT.ps1 -CVE "CVE-2026-42897"` in air-gapped environments, and block legacy IE / Edge IE mode which lacks CSP support). Apply December 8 Windows &amp; .NET Framework updates (e.g., `KB5137282`, `KB5134635`, `KB5133464`) and reboot IIS/SharePoint/Exchange/Entra Connect hosts; if `iis2bleed` patching is delayed, disable HTTP/2 and HTTP/3 in `http.sys`.
  2. **Upgrade TeamViewer, NVIDIA GPU Drivers &amp; Atlassian Jira (`KISA #2669`/`#2671`):** Update **TeamViewer** desktop/host clients to **`15.84.7+`** (mobile **`15.84.325`/`419+`**); upgrade Linux **NVIDIA** drivers to **`580.178.04+`**, **`595.91.07+`**, **`610.57.04+`**, or **`615.71.09+`** (and vGPU to **`19.6`/`20.2+`**); and patch **Jira Data Center** to **`10.3.27+`** or **`11.3.13+`**.
  3. **Patch Linux Kernels &amp; Apereo CAS:** Upgrade Linux kernels to **`7.3.8+`**, **`6.18.67+`**, **`6.12.121+`**, **`6.6.164+`**, or **`6.1.194+`** (or `v7.4-rc4+`), and upgrade **Apereo CAS** to **`7.3.8.3+`** or **`8.0+`**.

</details>

<details markdown="1">
<summary><strong>[2026-12-08 | 🇰🇷 KR] NHN Payco 6.06M-Account Breach, <code>NightSpire</code> Clinic Ransomware, Koh Young 10.3 GB <code>Everest</code> Leak, <code>Sungwoo</code>, Parnas Hotel &amp; KSA</strong></summary>

* **Incident Overview:** Between December 7 and December 8, 2026, BoanNews, DailySecu, KISA, and the National Police Agency reported major South Korean payment-platform spillovers, healthcare supply-chain ransomware, manufacturing extortion claims, hospitality breaches, and academic intrusions:
  * **NHN Payco (`NHN페이코`) 6.06M-Account Breach (Detected Dec 6 / Disclosed Dec 8):** Linked to the NHN Cloud Gwangju infrastructure intrusion (attack window Nov 29–Dec 5), attackers exploited cloud infrastructure software flaws to seize admin privileges and plant malware, exposing records of **~6.06 million accounts** (**~5.70 million individual users** and **~360,000 merchants**). Leaked data included encrypted names, addresses, phone numbers, and bank account numbers (plus encrypted RRNs and ID scan images for some users; decryption keys remained safe) alongside **unencrypted** birth dates, gender, nationality, and **CI** values (login IDs, passwords, payment PINs, and cards were unaffected; FSS launched an on-site probe).
  * **`NightSpire` (`나이트스파이어`) Clinic Supply-Chain Ransomware (Joint Alert Dec 8):** The **National Police Agency, KISA, and SSIS** warned of double-extortion **NightSpire** ransomware targeting small/medium hospitals and clinics by first compromising **EMR/PACS/OCS IT maintenance vendors** and pivoting via remote-management tunnels—demanding **10% of annual revenue** in Bitcoin and forcing temporary clinic closures. Joint responders recovered **6.27 million+ encrypted files across 5 hospitals** and eradicated staged malware at **136 additional medical sites**.
  * **Koh Young Technology (`고영테크놀로지`) `Everest` 10.3 GB Leak &amp; Sungwoo (`성우`) `The Gentlemen` Claim (Reported Dec 8):** Ransomware gang **Everest** published sample files on December 8 claiming theft of **10.3 GB** (608 folders / 828 files) from 3D inspection equipment maker **Koh Young Technology**, allegedly including AI 3D inspection arrays, C# MES source code, AOI inspection software code, `KSMART` monitoring data, and server recovery docs. Separately, **DailySecu** reported (Dec 8) that **The Gentlemen** ransomware group listed KOSDAQ EV-battery/auto-parts supplier **Sungwoo** on its leak site on Dec 7 (exfiltration scope unconfirmed).
  * **Parnas Hotel (`파르나스호텔`) F&amp;B Leak &amp; KAIST KSA (`한국과학영재학교`) Server Hack (Reported Dec 7–8):** **Parnas Hotel &amp; Resort** disclosed its second breach in two months after attackers compromised an **omitted temporary developer admin account** in its restaurant reservation system, leaking guest names, phone numbers, emails, genders, and dining/in-room reservation histories. Meanwhile, **KAIST Korea Science Academy** disclosed a 4-month student intrusion exploiting **SQL injection** and **3+ unchanged default teacher passwords** to access internal messengers, dormitory logs, and unreleased arts/PE grades, forcing final-exam question replacements. *(Separately, **LG Energy Solution** confirmed on Dec 8 that **13 of 15 global plants**—including Ochang, US, Canada, Poland, and China sites—resumed operations following its Dec 6 defensive shutdown.)*
* **Solution / Remediation:**
  1. **Lock Down Cloud/Payment Hypervisors &amp; Warn Against CI-Based Phishing (`NHN Payco`):** Isolate payment-service data planes from underlying GPU/compute host administration, mandate encrypted storage for CI/demographic metadata, and warn Payco users and merchants against account-hijacking or settlement smishing.
  2. **Eliminate Unmanaged Vendor Remote Access (`NightSpire` / `Parnas Hotel`):** Replace persistent vendor remote-support tunnels into hospital EMR/PACS systems with audited, session-recorded, FIDO2-MFA zero-trust access; perform strict offboarding audits after system handovers to remove all temporary developer admin accounts.
  3. **Remediate Legacy Web/Auth Debt &amp; Defend Manufacturing IP (`KSA` / `Koh Young` / `Sungwoo`):** Enforce parameterized SQL queries and mandatory first-login password rotation across school/enterprise portals, and segment MES/R&amp;D source repositories behind offline immutable backups and EDR behavioral blocking.

</details>

<details markdown="1">
<summary><strong>[2026-12-08 | 🇺🇸 US] US State Department <code>SHIFTS</code> Embassy Payment System Breach, DoorDash <code>The Cabal</code> 274M-Email HIBP Dump &amp; Hospital Disclosures</strong></summary>

* **Incident Overview:** Between December 7 and December 8, 2026, BleepingComputer, Forbes, The HIPAA Journal, and breach trackers reported a major US diplomatic payment-infrastructure intrusion, massive e-commerce breach verification, and hospital email compromises:
  * **US State Department `SHIFTS` Breach (Reported Dec 7–8):** The US Department of State confirmed a security breach of its unclassified **Secure HTTP Internet File Transfer System (`SHIFTS`)**, discovered roughly two weeks prior, which US embassies worldwide use to process diplomat payroll, housing allowances, school tuition, and overseas vendor payments—including for stationed **DoD, CIA, and FBI** personnel. Taking `SHIFTS` offline for patching forced embassies onto manual cash and direct bank-transfer workarounds while officials assessed whether overseas vendor/personnel metadata was exposed.
  * **DoorDash / `The Cabal` 274M-Email Corpus Confirmed on HIBP (Dec 7):** Following DoorDash's earlier AI-assisted scraping disclosure, **Have I Been Pwned (HIBP)** loaded a dataset on December 7 linked to extortion group **The Cabal** containing **274 million unique email addresses** alongside names, phone numbers, and physical delivery addresses.
  * **US Healthcare Phishing &amp; Email Compromises (Reported Dec 7–8):** California's **Oroville Hospital** disclosed an employee-email intrusion exposing patient names, SSNs, and medical record numbers, while *The HIPAA Journal* (Dec 7) highlighted recent phishing and account-compromise disclosures by **Beth Israel Lahey Health** and **Gibson Area Hospital &amp; Health Services**.
* **Solution / Remediation:**
  1. **Build Resilient Out-of-Band Payment Contingencies &amp; Isolate Metadata (`SHIFTS`):** Maintain pre-tested offline payment continuity plans for overseas operations, apply strict need-to-know compartmentalization to unclassified vendor/allowance metadata, and rotate any exposed embassy portal credentials.
  2. **Monitor Exposed Delivery &amp; Consumer Identities (`DoorDash` / `HIBP`):** Check corporate and personal domains against **HIBP**, enforce unique passwords and phishing-resistant MFA on any overlapping accounts, and warn users of targeted order-refund or delivery-themed phishing.
  3. **Harden Hospital Email Against Token-Stealing Phishing (`Oroville` / `Beth Israel`):** Enforce hardware FIDO2 MFA across healthcare mail tenants, automatically expire idle mailbox sessions, and apply strict DLP rules preventing bulk retention of SSNs and PHI inside employee inboxes.

</details>

<details markdown="1">
<summary><strong>[2026-12-08 | 🇪🇺 EU / 🌐 Global] Munich Re (<code>ERGO</code> / <code>MEAG</code>) Global Cyberattack Shutdown, EU Sanctions Vote on IRGC Cold-Chain OT/ICS Unit, <code>Nestlé</code> $80M Extortion &amp; Swiss Clinic Ransomware</strong></summary>

* **Incident Overview:** Between December 7 and December 8, 2026, major European financial/reinsurance shutdowns, EU OT/ICS retaliatory sanctions, global food-giant extortion claims, and Swiss healthcare ransomware developments emerged:
  * **Munich Re Group (`Munich Re`, `ERGO`, `MEAG`) Global Cyberattack &amp; Controlled Restart (Restart Dec 7–8):** After suffering cyberattacks across multiple business units, German reinsurance giant **Munich Re**—along with primary insurer **ERGO** and asset manager **MEAG**—preemptively took all **internet-facing systems worldwide offline** (temporarily restricting ERGO online sales). Beginning December 7–8, Munich Re initiated a slow, business-priority **controlled restart** while cooperating with cybercrime prosecutors to investigate potential data impact.
  * **EU Sanctions Vote on Iranian IRGC Cold-Chain OT/ICS Sabotage (Reported Dec 8):** Following French attribution of the autumn OT/ICS refrigeration sabotage across **~700 French supermarkets** (and European cold-chain operators) to Iran's IRGC **`Shahid Kaveh`** cyber unit, the **European Union** scheduled a vote on asset freezes and travel bans against responsible IRGC operatives. *(Separately, **LG Energy Solution**'s global cyber-shutdown temporarily halted production at its **Wrocław / Biskupice Podgórne, Poland** EV and grid-storage battery plant before resuming by Dec 8.)*
  * **Nestlé $80M `Emperador` Extortion Claim &amp; Swiss Ticino Hospital Ransomware (Dec 8):** Extortion group **Emperador** claimed theft of **51 GB (~360,000 files)** from **Nestlé**—alleging exposure of Microsoft Entra ID records, employee/partner info, ID photos, and financial logs under an **$80 million** crypto demand and Dec 26 deadline (echoed by **The Cabal**); Nestlé engaged external forensic specialists while maintaining normal operations. Separately in Ticino, Switzerland, **Gruppo Ospedaliero Moncucco** disclosed a ransomware-type attack affecting **Clinica Moncucco** (Lugano) and **Clinica Santa Chiara** (Locarno) with uninterrupted patient care.
* **Solution / Remediation:**
  1. **Prepare Staged Priority-Restoration Playbooks (`Munich Re` Lesson):** Pre-define tiered Recovery Time Objectives (RTOs) and clean-room rebuild sequences so global financial and insurance portals can execute controlled restarts without re-introducing persistence.
  2. **Isolate Commercial Cold-Chain &amp; Battery OT/ICS Controllers:** Disconnect Danfoss/Dixell/Copeland refrigeration and industrial PLCs from direct internet access, enforce MFA VPN jump hosts, and alert European retail/energy operators to heightened state-sponsored retaliation risks.
  3. **Audit Cloud Identity Exports &amp; Hospital Segmentation (`Nestlé` / `Moncucco`):** Restrict bulk Microsoft Entra ID directory-read permissions, monitor for anomalous Graph API exports, and maintain air-gapped clinical backups so hospital ransomware cannot halt care.

</details>

<details markdown="1">
<summary><strong>[2026-12-07 | 🇰🇷 KR] LG Energy Solution Cyberattack Shutdown, NHN Cloud Gwangju AI Data Center GPU Breach, Prosecution Service 13.9K Leak, <code>DarkSword</code> Media Watering-Hole &amp; <code>11st</code></strong></summary>

* **Incident Overview:** Between December 5 and December 7, 2026, BoanNews, DailySecu, and domestic media reported major South Korean manufacturing, cloud AI-infrastructure, public-sector, mobile watering-hole, and e-commerce incidents:
  * **LG Energy Solution (`LG에너지솔루션`) Suspected Ransomware &amp; Global Plant Shutdown (Hit Dec 6 / Disclosed Dec 7):** Early on December 6, LG Energy Solution suffered a suspected ransomware attack against its internal online IT systems. To prevent lateral propagation, the battery maker proactively powered down domestic and overseas networks—temporarily halting production across global sites including **Ochang Plants 1 and 2 (`오창 1·2공장`)**—notified KISA, and prepared sequential plant restarts on December 7 pending full security validation *(while also investigating any link to a November 27 unauthorized access incident on its `VARS` customer account system that leaked employee names, departments, corporate emails, and extensions)*.
  * **NHN Cloud (`NHN클라우드`) Gwangju National AI Data Center Intrusion (Detected Dec 5 / Disclosed Dec 6):** NHN Cloud disclosed that attackers exploited an **NVIDIA GPU driver vulnerability** (initial entry November 29 at 05:25 KST) to infiltrate container and hypervisor environments at its **Gwangju AI Data Center**, planting malware and initiating outbound communications from tenant VMs to external IPs **`84.32.70.155`** and **`66.165.226.43`**. NHN Cloud blocked the external IPs, isolated/powered down affected nodes, halted management APIs, rotated admin credentials, and reported to KISA (no customer PII leakage confirmed at disclosure).
  * **Prosecution Service (`공소청`) Welfare Portal Breach (`복지징검다리`, Disclosed Dec 6):** Following detection on December 4, Korea's Prosecution Service confirmed external hackers breached its internet-facing employee welfare/reservation portal (`복지징검다리`), exposing **13,927 current and former prosecutors and staff** (names, affiliations, ranks, and employment status). Although the portal is isolated from the core Criminal Justice Information System (`KICS`), authorities warned of prosecutor-impersonation voice phishing.
  * **4 Korean News Sites Infected with `DarkSword` iOS Exploit Chain &amp; `11st` (`11번가`) Breach (Dec 5):** BoanNews revealed (Dec 5) that **four major Korean news websites** had JavaScript files altered in a watering-hole attack cloaked from PC visitors while serving a 6-flaw full-chain **`DarkSword`** iOS exploit targeting unpatched **iOS 18.4–18.7.1** Safari users. Separately, e-commerce platform **11st (`11번가`)** began notifying **7,485 affected accounts** on Dec 5 (intrusion blocked Dec 3; reported to KISA/PIPC Dec 4)—mostly seller contact details alongside **61 customers** whose names and phone numbers were linked (passwords and payment cards unaffected).
* **Solution / Remediation:**
  1. **Enforce IT/OT Kill-Switches &amp; GPU Hypervisor Patching (`LGES` / `NHN Cloud`):** Maintain segmented IT-to-OT network circuit breakers so plant PLCs can safely isolate during IT ransomware containment; immediately patch host **NVIDIA GPU drivers/containers**, block C2 IOCs **`84.32.70.155`** and **`66.165.226.43`**, and audit tenant VM outbound logs for anomalous connections.
  2. **Patch iOS Devices &amp; Harden Media Web-Asset Integrity (`DarkSword`):** Immediately update iPhones/iPads beyond **iOS 18.7.1** (and enable **Lockdown Mode** on high-risk devices), and deploy Subresource Integrity (SRI), Content Security Policy (CSP), and web-root File Integrity Monitoring (FIM) on news/publishing JS assets.
  3. **Protect Against Targeted Impersonation (`공소청` / `11st`):** Alert employees, sellers, and the public against prosecutor-impersonation voice phishing and seller-support smishing, and isolate ancillary employee welfare portals from corporate/agency identity stores.

</details>

<details markdown="1">
<summary><strong>[2026-12-06 | 🇺🇸 US / 🌐 Global] Principal Financial Outage, <code>Pipedream</code> &amp; <code>Mixpanel</code> API-Key Breaches, Liberty Mutual <code>Redwire</code> Extortion, <code>Monash IVF</code> &amp; OpenAI/Anthropic Crypto Warning</strong></summary>

* **Incident Overview:** Between December 5 and December 6, 2026, BleepingComputer, The Hacker News, and vendor advisories reported major US financial, AI-integration, analytics, healthcare, and cryptographic developments:
  * **Principal Financial Group Multi-Day Security Outage (Confirmed Dec 6):** After detecting suspicious activity late December 2, Fortune 500 financial and insurance firm **Principal Financial Group** took `Principal.com`, customer portals, mobile apps, and call centers offline for days; on December 6 it confirmed to BleepingComputer the disruption was a **security incident** (noting no evidence of customer data compromise so far).
  * **Pipedream Breach &amp; Perplexity Static API-Key Exposure (Outage Dec 4–6):** AI workflow automation platform **Pipedream** kept its platform offline through December 6 after attackers accessed its development environment (Dec 2) and exploited a **Workspace Invitation flaw** (Dec 3) to join customer workspaces and steal **static API keys**. **Perplexity** disabled all Pipedream-backed connectors after detecting unauthorized activity against a subset of customer **Slack API keys** (OAuth tokens unaffected).
  * **Mixpanel 3rd-Party OSS Component Intrusion (Disclosed Dec 4–5):** Product analytics provider **Mixpanel** disclosed an intrusion (November 26–December 1) exploiting a third-party open-source component via a media upload endpoint—forcing global user sign-outs, internal credential rotation, OAuth app revocations, cache purges, and deprecation of project API secret authentication in favor of service accounts.
  * **Liberty Mutual `Redwire` Direct-Email Extortion &amp; Monash IVF Breach (Dec 5–6):** New extortion group **Redwire** directly emailed **~165,000 Liberty Mutual customers**, claiming theft of 47–53 GB of third-party home-claim vendor files and ~255,000 property photos ahead of a December 5 leak deadline; meanwhile, Australian fertility provider **Monash IVF** disclosed (Dec 4–5) a website-vulnerability and social-engineering breach exposing patient treatment records, Medicare numbers, and bank details (stored embryos, eggs, and sperm unaffected).
  * **OpenAI &amp; Anthropic Joint Cryptographic Weakness Disclosure (Dec 5):** Both AI labs jointly announced that unreleased next-generation models independently identified **inherent mathematical weaknesses in existing internet cryptography** (echoing the Dec 2 NSA/CISA/ONCD directive), accelerating their internal transition to NIST **Post-Quantum Cryptography (PQC)** standards to **H1 2027** while withholding technical details.
* **Solution / Remediation:**
  1. **Rotate Static Connector Secrets (`Pipedream` / `Mixpanel`):** Immediately revoke and regenerate any static API keys (Slack, GitHub, Notion, cloud keys) stored in **Pipedream** connectors; migrate **Mixpanel** export/query integrations off deprecated project API secrets to scoped **service accounts** and re-verify OAuth grants.
  2. **Audit Third-Party Claims Vendors &amp; Portal Upload Endpoints (`Liberty Mutual` / `Monash IVF`):** Enforce strict image/media upload sanitization, isolate third-party claims-photo vendors with short-lived signed URLs, and warn affected homeowners and patients of targeted extortion/phishing emails.
  3. **Inventory Cryptographic Assets for PQC Migration:** Begin cryptographic discovery (TLS, PKI, VPNs, long-lived archives) to prioritize **ML-KEM / ML-DSA (NIST PQC)** migration well ahead of 2027 deadlines.

</details>

<details markdown="1">
<summary><strong>[2026-12-06 | 🇰🇷 KR / 🇺🇸 US / 🇪🇺 EU / 🇬🇧 UK] KISA Patch Bundle (<code>Veeam</code>, <code>IBM AIX</code>, <code>TeamViewer</code>), <code>CyberAv3ngers</code> UK/US OT/ICS Tampering, FBI <code>ARTEX</code> PSA &amp; MI6 Warning</strong></summary>

* **Advisory Overview:** Between December 4 and December 6, 2026, **KISA**, **FBI/CISA**, **Palo Alto Unit 42**, **UK MI6**, and **Europol** issued urgent advisories spanning enterprise backup/Unix/remote-access vulnerabilities, active OT/ICS water/energy targeting, and autonomous AI threats:
  * **KISA 19-Vulnerability Infrastructure Patch Bundle (`Veeam`, `IBM AIX`, `TeamViewer` — Reported Dec 4–6):**
    * **Veeam (`CVE-2026-108144`, CVSS 9.5 &amp; `CVE-2026-58072`, CVSS 9.0):** Unauthenticated backup-administrator authentication bypass in **Veeam Backup &amp; Replication** during pending Enterprise Manager registration (`CVE-2026-108144`), plus path traversal/arbitrary file write to RCE in **Veeam Service Provider Console** (`CVE-2026-58072`, alongside `CVE-2026-58073`).
    * **IBM AIX (`7.2` / `7.3`) &amp; PowerVM VIOS (`4.1`):** 11 vulnerabilities led by **`CVE-2026-119106`** (CVSS 9.8 Critical heap buffer overflow in NFS client filesets enabling RCE), plus command injection and privilege bypass (`CVE-2026-118955`, `CVE-2026-121834`, `CVE-2026-126923`).
    * **TeamViewer (`< 15.84`):** Out-of-bounds write in the screen-image decoder (`CVE-2026-125688`, CVSS 8.8) via malicious sessions or `.tvs` files, alongside privilege-escalation flaws (`CVE-2026-125689`, `CVE-2026-92373`).
  * **`CyberAv3ngers` (`TGR-STA-1128`) Multi-Vendor OT/ICS Campaign Against UK &amp; US Utilities (Early Dec 2026):** Unit 42 revealed that Iran-linked **CyberAv3ngers** escalated from HMI defacements to active **PLC project-file extraction, control-logic deletion/modification, and alarm degradation** across internet-exposed water, wastewater, and energy facilities in the **United Kingdom** and **United States**, orchestrated via 65+ European VPS nodes.
  * **UK MI6 AI Disruption Warning, Europol Freight Fraud &amp; FBI `ARTEX` PSA / `ArtexPot` (Dec 4–6):** On December 5, **MI6 Chief Blaise Metreweli** warned at the Doha Forum of potentially catastrophic Russian/state-backed AI-enabled cyber disruption and cognitive threats against European democracies; **Europol** flagged European digital freight-exchange cargo-diversion fraud costing tens of millions of euros; and the **FBI** issued a PSA warning of autonomous AI hacking frameworks (`ARTEX`) compressing intrusions to **under 3 hours**—even as researchers released **`ArtexPot`**, a decoy honeypot that achieved root RCE inside attacker `ARTEX` containers in **33 of 36 test runs**. *(Separately, US CISA's **December 7** BOD 26-04 remediation deadline arrived for **Azure APIM** `CVE-2026-139934` and **PingIDM** `CVE-2026-80325`/`80326`.)*
* **Solution / Remediation:**
  1. **Patch Backup, Unix &amp; Remote-Support Infrastructure:** Upgrade **Veeam Backup &amp; Replication** to **`13.1.2.57+`** and **Veeam Service Provider Console** to **`9.3.0.35057+`**; apply **IBM AIX `7.2`/`7.3`** and **VIOS `4.1`** Service Packs/iFixes; and update **TeamViewer** Full/Portable Clients to **`15.84+`**.
  2. **Isolate UK/US/EU Water &amp; Energy PLCs (`CyberAv3ngers`):** Remove all direct internet access to PLCs/HMIs immediately, place OT control networks behind phishing-resistant MFA jump hosts, monitor PLC project-file reads/logic writes, and maintain offline golden PLC ladder-logic backups.
  3. **Verify CISA BOD 26-04 &amp; Defend Against Machine-Speed Scanners:** Confirm **PingIDM** and **Azure APIM** Classic secret rotations before the December 7 deadline, deploy automated edge rate-limiting/deception (`ArtexPot`-style defenses) against `ARTEX` scanners, and verify carrier identities out-of-band on EU freight exchanges.

</details>

<details markdown="1">
<summary><strong>[2026-12-04 | 🇰🇷 KR] JeolseRobot (<code>절세로봇</code>) 11-Month Breach, Cashwalk &amp; <code>Trost</code> (<code>트로스트</code>) Sensitive Leaks, Hyosung FMS, Welcome Payments &amp; <code>E9Pay</code></strong></summary>

* **Incident Overview:** Between December 3 and December 4, 2026, BoanNews and DailySecu reported a wave of domestic tax-tech, digital-health, payment-gateway, and B2B SaaS breaches across South Korea:
  * **JeolseRobot (`절세로봇`) 11-Month Server Intrusion (Disclosed Dec 4):** Tax-management platform JeolseRobot disclosed that an external attacker maintained unauthorized access to its production server for approximately **11 months** (December 2025–November 2026), potentially exposing names, contact details, and—depending on user-registered fields—**Resident Registration Numbers (RRNs)**, **Hometax passwords**, business credit card numbers, and bank account numbers. The company reported the incident to KISA and the PIPC.
  * **Cashwalk (`캐시워크`) &amp; Trost (`트로스트`) Breaches (Reported Dec 4):** Health-reward app **Cashwalk** suffered a brute-force compromise of an administrator account, exposing **17 users'** PII (IDs, member codes, nicknames, birth dates, height/weight, SNS IDs) alongside active **authentication tokens**. Simultaneously, affiliate mobile mental-health counseling platform **Trost** confirmed a breach exposing sensitive user identities together with **psychiatric treatment history, counselor notes, and emotion diaries**. Both services blocked unauthorized access, invalidated active tokens, and filed regulatory notifications.
  * **Hyosung FMS (`효성에프엠에스`), Welcome Payments (`웰컴페이먼츠`) &amp; E9Pay (`이나인페이`) Updates (Dec 3–4):** Auto-debit/CMS provider **Hyosung FMS** confirmed unauthorized internal access via exposed external-integration credentials, leaking customer PII alongside partial/masked bank account and credit card numbers. PG vendor **Welcome Payments** issued its 4th breach notice (Dec 3 / reported Dec 4) confirming masked card numbers were additionally leaked for **35 of 1,327 victims** (in addition to previously disclosed **billing keys**, TIDs, and order details; CVC/PIN unaffected). Remittance firm **E9Pay**—which postponed its December KOSDAQ IPO following a ~2.5 billion KRW unauthorized-transfer hack—confirmed in a 2nd notice that **407 PII records belonging to 258 customers** were leaked.
  * **Spectra (`스펙트라`) &amp; Douzone Spillover (`새빛회계법인`) (Dec 3–4):** Enterprise AI/customer-counseling SaaS provider **Spectra** (serving 400+ client companies) disclosed compromises of internal and subscription servers potentially exposing client contact emails, while **Saebit Accounting (`새빛회계법인`)** confirmed **3 PII records** were leaked via the Douzone Bizon ERP/backup spillover (Dec 4). *(Separately, KISA/MSIT's 2026 H2 Cyber Crisis Simulation report noted AI red-team agents found an average of **6.9 vulnerabilities per company**—2.1x higher than manual testing's 3.3.)*
* **Solution / Remediation:**
  1. **Revoke Exposed Credentials &amp; Invalidate Sessions Immediately (`JeolseRobot` / `Cashwalk` / `Trost`):** Force immediate password resets on **Hometax** and any reused business accounts, reissue compromised corporate cards, enforce hardware FIDO2 MFA and strict brute-force lockouts on all admin portals, and globally invalidate/rotate OAuth and session tokens after any admin-tier incident.
  2. **Secure Payment-Gateway Integrations &amp; Billing Keys (`Hyosung FMS` / `Welcome Payments` / `E9Pay`):** Rotate all external CMS/PG API integration secrets, audit automated billing-key usage for anomalous recurring charges, and segregate settlement/card-metadata stores from merchant admin interfaces.
  3. **Audit B2B Counseling &amp; Accounting Vendors (`Spectra` / `Douzone`):** Inventory third-party SaaS vendors holding client contact lists or tax records, minimize retention of sensitive medical/counseling notes and RRNs, and monitor employees and customers for tax-refund, billing, or counseling-themed phishing.

</details>

<details markdown="1">
<summary><strong>[2026-12-04 | 🇺🇸 US / 🇰🇷 KR / 🌐 Global] CISA KEV (Azure APIM, <code>PingIDM</code>, Acronis), Linux <code>NFS2ROOT</code> &amp; Netfilter Bypass, TeamCity &amp; <code>CODESYS</code> PLC RCE</strong></summary>

* **Advisory Overview:** Between December 3 and December 4, 2026, **US CISA**, **KISA (KrCERT/CC)**, and security researchers issued emergency alerts covering actively exploited cloud/IAM flaws, decades-old Linux kernel bugs, CI/CD hijacking, and unauthenticated industrial controller RCE:
  * **US CISA KEV Additions (Dec 3–4 under BOD 26-04):**
    * **Microsoft Azure API Management (`CVE-2026-139934`, CVSS 9.8 Critical — Added Dec 4):** Incorrect authorization in **Classic** APIM tiers allows unauthenticated remote attackers to execute administrative operations and access secrets management.
    * **Ping Identity `PingIDM` (`CVE-2026-80325` &amp; `CVE-2026-80326`, CVSS 9.3 — Added Dec 4, Due Dec 7):** Policy-object permission and managed-object copy flaws allowing authenticated/low-privileged users to execute arbitrary scripts on the IDM server or bypass field-level access controls.
    * **Acronis Backup Plugin for cPanel/WHM &amp; Plesk (`CVE-2026-87887`, CVSS 7.5 — Added Dec 3, Due Dec 17):** Improper authorization allowing unauthenticated remote retrieval of sensitive backup configuration and credential data.
  * **Linux Kernel `NFS2ROOT` (`CVE-2026-99362`, CVSS 9.8) &amp; Netfilter Firewall Bypass (`CVE-2026-139281`, CVSS 9.1) (Dec 3–4):**
    * **`CVE-2026-99362` (`NFS2ROOT`):** A 12-year-old heap out-of-bounds write in `nfsd` (NFSv4.1/4.2 `SEQUENCE` reply caching) allows unauthenticated remote attackers to achieve **`root` RCE** or DoS over TCP port `2049`.
    * **`CVE-2026-139281`:** A 21-year-old `u8` byte-offset truncation bug in `nf_conntrack_reasm.c` allows crafted IPv6 packets with long extension headers to bypass Linux Netfilter stateful firewall rules.
  * **CODESYS Control PLC RCE (`CVE-2026-127148`, CVSS 9.8), JetBrains TeamCity (`CVE-2026-136858`, CVSS 9.1 — Actively Exploited), `vBulletin2Shell` (`CVE-2026-137330`, CVSS 9.3) &amp; M365 Copilot `"ReLeak"` (Dec 3–4):**
    * **CODESYS Control Runtime (`CVE-2026-127148`):** Unauthenticated OOB write in `CmpChannelMgr` lets network attackers execute code and take over industrial PLC controllers without a password.
    * **JetBrains TeamCity On-Premises (`CVE-2026-136858`):** Actively exploited within a day of disclosure to impersonate trusted build agents, hijack builds, and steal CI/CD secrets.
    * **vBulletin (`CVE-2026-137330`):** Single-request unauthenticated PHP object injection via `[ATTACH=CONFIG]` BBCode rendering.
    * **Microsoft 365 Copilot `"ReLeak"` (Disclosed Dec 3–4):** Cato AI Labs revealed three zero-click prompt-injection data-exfiltration chains (`CVE-2026-78501`, `CVE-2026-124132`, `CVE-2026-124115`) triggered by unread emails; Microsoft confirmed all three were patched server-side between September 17 and November 15, 2026.
* **Solution / Remediation:**
  1. **Remediate CISA KEV Targets &amp; Rotate Cloud/Backup Secrets:** Verify **Azure APIM** Classic instances and rotate all secrets/keys managed within APIM; upgrade **PingIDM** to **`8.1.2`**, **`8.0.3`**, or **`7.5.4`** (**and apply the required manual configuration update** per `PingIDM-SECADV202607` before Dec 7); update **Acronis Backup** for cPanel/WHM to **`1.9.3.1031`** (downgrading from `1.9.4` to patched `1.9.3` if needed) and for Plesk to **`1.8.12.659+`** by Dec 17.
  2. **Patch Linux Kernels &amp; Block Exposed `2049/TCP`:** Upgrade Linux kernels to **`7.3.2+`**, **`6.18.61+`**, **`6.12.117+`**, **`6.6.163+`**, **`6.1.193+`**, **`5.15.226+`**, or **`5.10.275+`** (or distro-backported security kernels fixing `CVE-2026-99362` and `CVE-2026-139281`), and block NFS (`2049/TCP`) from untrusted networks.
  3. **Update CI/CD, OT/ICS Runtimes &amp; Forums:** Upgrade **TeamCity On-Premises** to **`2026.1.7+`**, **`2026.2.3+`**, or **`2026.3+`** (or install the security patch plugin on `2021.2+`) and rotate CI/CD secrets; patch **CODESYS Control** to **`3.5.22.50+`** (`3.x`) or **`4.24.0.0+`** (`4.x`) behind strict OT segmentation; and update **vBulletin** to **`6.2.2 PL1`**, **`6.2.3 PL1`**, or **`6.2.4 PL1+`**.

</details>

<details markdown="1">
<summary><strong>[2026-12-04 | 🇺🇸 US / 🌐 Global] DoorDash AI-Assisted Breach, <code>G.SKILL</code> (<code>gskill.cfd</code>) Supply-Chain Backdoor, Accenture <code>INC</code> Claim, Entra ID Device-Code Phishing &amp; Malicious MCP Servers</strong></summary>

* **Incident Overview:** Between December 3 and December 4, 2026, BleepingComputer, The Hacker News, and threat researchers reported major consumer-platform, hardware-driver supply-chain, identity-phishing, and AI-ecosystem attacks:
  * **DoorDash AI-Assisted Data Breach (Disclosed Dec 3–4):** DoorDash confirmed that threat actors used automated **AI tools** between October 22 and November 25, 2026 to exploit a vulnerability and scrape customer contact data (names, email addresses, phone numbers, and delivery addresses across the US, Canada, Australia, and New Zealand) along with delivery counts and first-delivery dates for a subset of Dashers (passwords, bank accounts, payment cards, and government IDs were unaffected).
  * **G.SKILL Website Compromise &amp; `gskill.cfd` Backdoor (Reported Dec 4):** Hardware manufacturer **G.SKILL**'s official website (`gskill.com`) was compromised to redirect RGB lighting-control and peripheral utility downloads to a malicious domain (`gskill.cfd`), delivering oversized `.msi`/ZIP payloads containing a persistent Windows backdoor/loader (HijackLoader).
  * **Accenture `INC Ransom` Extortion Claim (Reported Dec 3):** Ransomware gang **INC Ransom** listed global consultancy **Accenture** on its leak site claiming theft of **35 GB** of internal and client-service files; Accenture confirmed the incident was isolated to a **single client service-delivery environment** with no wider operational disruption.
  * **Entra ID Device-Code Phishing (305 Orgs) &amp; Malicious GitHub MCP Servers (Dec 3–4):** Huntress disclosed a widespread Microsoft Entra ID device-code phishing campaign (using fake NDA lures) that registered **468 rogue Windows devices across 305 organizations**, generating persistent **Primary Refresh Tokens (PRTs)** surviving password resets to access Exchange, OneDrive, and SharePoint. Separately, Apiiro uncovered malicious GitHub **Model Context Protocol (MCP)** servers (masquerading as `Lighter` and `Aster` crypto tools) targeting **Claude** and **Cursor** developers with Windows info-stealers and clipboard hijackers.
* **Solution / Remediation:**
  1. **Contain Entra ID Device-Code &amp; PRT Persistence:** Restrict or block the OAuth 2.0 device-authorization grant flow via Conditional Access where unneeded, require compliant/managed devices, audit Entra ID for unfamiliar newly registered Windows devices, and **revoke user refresh tokens/sessions**—do not rely solely on password resets.
  2. **Audit `G.SKILL` Downloads &amp; Enforce Software Integrity:** Do not run installers fetched from `gskill.cfd` or unverified `gskill.com` mirrors; verify publisher signatures/hashes before execution and treat affected Windows hosts as compromised (re-image and rotate credentials).
  3. **Gate AI Coding Extensions (`MCP`) &amp; Harden Scraping Surfaces:** Maintain an internal allowlist for MCP servers used with Claude/Cursor/Cline (sandboxing local execution and blocking untrusted GitHub repos), deploy adaptive bot/rate-limiting controls against AI-speed data scraping (`DoorDash`), and warn customers/Dashers of delivery-themed phishing.

</details>

<details markdown="1">
<summary><strong>[2026-12-04 | 🇪🇺 EU / 🇬🇧 UK] Port of Rotterdam Cyberattack, Poland Wojkowice Wastewater OT/ICS Intrusion &amp; UK Public-Sector / CNI Ransomware Payment Ban</strong></summary>

* **Incident Overview:** Between December 3 and December 4, 2026, major European port-infrastructure, municipal OT/ICS, and national cyber-resilience developments emerged:
  * **Port of Rotterdam Authority Cyberattack (Disclosed Dec 3–4):** Europe's largest seaport operator confirmed an internal cyberattack exposing employee personal data—including names, job titles, business email addresses, and business phone numbers—while emphasizing that shipping traffic, terminal operations, and customer/third-party data remained unaffected.
  * **Poland Wojkowice Wastewater Facility OT/ICS Intrusion (Confirmed Dec 3):** Poland's Central Bureau for Combating Cybercrime (**`CBZC`**) confirmed that a pro-Russian hacking group remotely accessed and **altered operational machinery settings** at a wastewater treatment plant in **Wojkowice**; rapid intervention prevented service disruption amid heightened hybrid cyber-sabotage targeting Polish water and energy infrastructure.
  * **UK Ransomware Payment Ban &amp; 72-Hour Mandatory Reporting (Announced Dec 3–4):** Ahead of its *National Cyber Action Plan*, the UK government unveiled legislation banning **public-sector bodies and critical national infrastructure (CNI)**—including hospitals, schools, local councils, power stations, and transport hubs—from paying ransomware demands, paired with mandatory **72-hour ransomware reporting** for medium and large private firms. *(Separately, Germany's Digital Ministry reported on Dec 4 that cyberattacks now inflict **€100B+ annually** on German industry, while the European Commission confirmed a Dec 3 internal Outlook/SharePoint outage stemmed from routine maintenance rather than an attack.)*
* **Solution / Remediation:**
  1. **Eliminate Remote Exposure on Municipal Water &amp; Port OT/ICS (`Wojkowice` Lesson):** Remove direct internet exposure from PLC/SCADA and wastewater telemetry interfaces, enforce phishing-resistant MFA and jump-hosts for remote maintenance, and configure out-of-band physical safety interlocks and anomaly alarms on setpoint changes.
  2. **Prepare for UK CNI No-Ransom &amp; 72-Hour Reporting Mandates:** Build immutable, air-gapped recovery pipelines capable of restoring critical operations without paying ransom, pre-stage 72-hour incident-reporting playbooks, and conduct offline continuity exercises across hospitals, utilities, and councils.
  3. **Defend Port &amp; Maritime Staff Against Spear-Phishing (`Port of Rotterdam`):** Alert employees whose business titles, emails, and phone numbers were exposed to expect targeted BEC, vendor-impersonation, and credential-harvesting lures, and enforce FIDO2 MFA across internal corporate directories.

</details>

<details markdown="1">
<summary><strong>[2026-12-02 | 🇰🇷 KR] NC Dinos Access-Key Breach, <code>t'order</code> (<code>티오더</code>) Restaurant SaaS Leak &amp; <code>Goodoc</code> / Hanwha Connect Disclosures</strong></summary>

* **Incident Overview:** Between December 1 and December 2, 2026, BoanNews and DailySecu reported major domestic personal-data breaches involving leaked access keys, nationwide point-of-sale tablets, healthcare booking APIs, and ongoing Douzone APO supply-chain spillovers:
  * **NC Dinos (`NC 다이노스`) Website Breach (Intrusion Nov 29 / Confirmed Dec 1 / Disclosed Dec 2):** External attackers abused a leaked service **Access Key** to gain unauthorized access to the KBO baseball club's website systems, exposing member IDs, names, one-way encrypted passwords, genders, birth dates, mobile phone numbers, email addresses, home addresses, and **CI/DI** identity linkage values (including legal guardian CI/DI for members under age 14; total victim count undisclosed). The club revoked the leaked key, blocked attacker IPs, reported the breach to KISA and the PIPC, and warned members against ticket-refund phishing.
  * **t'order (`티오더`) Table-Order SaaS Breach (Detected Nov 29 / Apologized Dec 2):** South Korea's leading restaurant tablet-ordering provider (350,000+ deployed tablets nationwide) suffered unauthorized external access exposing merchant owner records (store names, owner names, business registration numbers, store account IDs/passwords, contract amounts/terms, plus bank account numbers, emails, addresses, and manager contacts for some stores) alongside customer mobile phone numbers paired with visited store names, table numbers, and visit timestamps from tablet events and call services (RRNs unaffected; total headcount undisclosed).
  * **Goodoc (`굿닥`) &amp; Hanwha Connect (`한화커넥트`) Disclosures (Reported Dec 1–2):** Hospital reservation platform **Goodoc**'s API authentication vulnerability breach was confirmed at **93,332 users** (names, phone numbers, addresses, clinic reception details, and legal guardian data), while investigators also flagged potential **Douzone Bizon (`더존비즈온`) APO** backup exposure at Goodoc and **Hanwha Connect**—where potentially exposed APO records include employee names, corporate card numbers, bank names/account numbers, and partner names, phone numbers, emails, addresses, and **Resident Registration Numbers (RRNs)**.
* **Solution / Remediation:**
  1. **Eliminate Static Access Keys &amp; Enforce Secrets Lifecycle Governance (`NC Dinos`):** Store API/service access keys exclusively in managed secrets vaults with automated rotation and least-privilege IAM scopes; scan codebases and CI/CD artifacts for leaked credentials and revoke compromised keys immediately.
  2. **Lock Down Multi-Tenant SaaS &amp; Booking APIs (`t'order` / `Goodoc`):** Enforce object-level authorization (BOLA/IDOR checks) on healthcare and hospitality APIs, isolate merchant banking/settlement records from tablet operational databases, and require immediate password resets across all `t'order` master tablet accounts.
  3. **Audit Douzone APO Backup Archives &amp; Defend Against Targeted Smishing (`Hanwha Connect`):** Disconnect or VPN-isolate legacy accounting backup shares, purge unnecessary historical RRN and corporate-card archives, monitor corporate cards for anomalous charges, and warn fans/diners/patients against ticket-refund or clinic-reservation smishing.

</details>

<details markdown="1">
<summary><strong>[2026-12-02 | 🇺🇸 US / 🇰🇷 KR / 🌐 Global] HPE COP CVSS 10.0 Credentials, <code>Django4Shell</code> RCE, EDK II UEFI Bypass, Docker Sandboxes &amp; OpenSSL/Android Patches</strong></summary>

* **Advisory Overview:** Between December 1 and December 2, 2026, **KISA (KrCERT/CC)**, **US CISA**, and major software vendors issued urgent security updates and threat advisories spanning enterprise network controllers, web frameworks, firmware, AI sandboxes, and mobile OSes:
  * **HPE Networking Central On-Premises (`COP`) Critical Advisory (`HPESBNW05189` / KISA Dec 1–2):** HPE and KISA warned of **CVE-2026-137285** and **CVE-2026-137286** (both **CVSS 10.0 Critical**)—unauthenticated hard-coded credentials allowing SSH appliance takeover and arbitrary sensitive data access/modification in `COP <= 2.5.8.12`, patched alongside command injection, deserialization, SSRF, and auth-bypass flaws (`CVE-2026-137285`–`137296`, `137302`).
  * **Django `"Django4Shell"` Arbitrary File Write / RCE (`CVE-2026-124827`, CVSS 9.0 — Dec 2):** Emergency Django updates resolved an incomplete patch bypass in GeoDjango's `RasterField` parsing (`CVE-2026-15307` / `87890`), enabling crafted payloads to write arbitrary files and deploy server webshells.
  * **TianoCore EDK II UEFI / PXE Secure Boot Bypass (`CVE-2026-97631`, CVSS 9.5 — Dec 1–2):** Independently uncovered by Google and Anthropic AI auditing models, an 18-year-old buffer overflow in EDK II PXE network-boot code allows network-adjacent attackers to execute pre-OS code and bypass Secure Boot.
  * **Docker Sandboxes (`CVE-2026-136998`), MCP Gateway (`CVE-2026-76092`), OpenSSL (`4.1.1`) &amp; Android Dec 2026 Bulletin (Dec 1–2):** Docker patched `CVE-2026-136998` (`0.43.0`–`< 0.55.0`), which could leak AI provider API keys (OpenAI, Anthropic, GitHub, Google); KISA highlighted **MCP Gateway** container auth bypass **`CVE-2026-76092`** (CVSS 9.2, `0.25.0`–`< 0.43.1`); **OpenSSL** patched ECH hostname verification bypass (`CVE-2026-120665`) and TLS/DTLS handshake memory exhaustion (`CVE-2026-123780`); and Google's December Android bulletin (`2026-12-01`) fixed **85 flaws** including zero-click System RCEs in MPEG-2 (`CVE-2026-59024`, CVSS 9.8) and IMS (`CVE-2026-59039`). *(Simultaneously, **CISA** warned of autonomous **Agentic Offensive Frameworks**—`ARTEX`, `Cairn`, `CyberStrikeAI`, `HexStrike`—actively compromising FCEB agencies and critical infrastructure, underscoring strict **BOD 26-04** / Dec 3 KEV compliance.)*
* **Solution / Remediation:**
  1. **Patch HPE COP &amp; Segment Management Planes:** Upgrade **HPE Networking Central On-Premises** to **`2.5.8.13+`** immediately; where upgrades are pending, isolate CLI/web management interfaces to dedicated Layer 2 VLANs and strict Layer 3 firewall allowlists.
  2. **Upgrade Frameworks, AI Tooling &amp; TLS Libraries:** Update **Django** to **`6.1.4`**, **`6.0.11`**, or **`5.2.20`**; **Docker Sandboxes** to **`0.55.0+`** (and rotate any AI API keys used on affected sandboxes); **MCP Gateway** to **`0.43.1+`**; and **OpenSSL** to **`4.1.1`**, **`4.0.4`**, or **`3.5.10`**.
  3. **Roll Out Firmware &amp; Mobile OS Updates:** Apply OEM UEFI/BIOS updates addressing EDK II **`CVE-2026-97631`**, disable unused PXE network booting on endpoints, enforce Android security patch level **`2026-12-01+`**, and keep iOS updated against active zero-click browser exploit kits.

</details>

<details markdown="1">
<summary><strong>[2026-12-02 | 🇺🇸 US / 🌐 Global] Osaic Wealth 3.3M Breach, Foxconn <code>WhiteArmor</code> Extortion, Canada <code>NEXCOL</code>, <code>pCloud Pass</code> Vault Update &amp; AI Attacks</strong></summary>

* **Incident Overview:** Between December 1 and December 2, 2026, BleepingComputer and The Hacker News reported major U.S. financial, global manufacturing, government export-control, and AI-driven intrusion disclosures:
  * **Osaic Wealth 3.3M-Record Breach (Disclosed Dec 2):** U.S. broker-dealer and investment adviser **Osaic Wealth** disclosed to the Texas Attorney General that unauthorized actors accessed internal systems between November 1 and November 9, 2026, impacting **3,336,120 individuals** and exposing names, **Social Security numbers (SSNs)**, financial account numbers, phone numbers, emails, and card/financial metadata.
  * **Foxconn Server Breach &amp; `WhiteArmor` Extortion (Confirmed Dec 2):** Electronics manufacturing giant **Foxconn** confirmed unauthorized access to internal servers after extortion group **WhiteArmor** claimed theft of tens of gigabytes (up to 55 GB / 30,120 files) of employee records (including Chinese national IDs), recruitment files, supplier data, and factory access logs under a $15 million Bitcoin demand. Foxconn stated systems were patched with no file encryption or operational impact.
  * **Global Affairs Canada `NEXCOL` Breach &amp; `pCloud Pass` Encrypted Vault Update (Dec 1–2):** Canada confirmed an AI-assisted multi-week breach of its **New Export Controls Online (`NEXCOL`)** military/strategic export-permit portal, compromising **~125,000 documents** affecting **~4,600 individuals and organizations**. Separately, **pCloud** updated users on Dec 2 confirming attackers in the Nov 27 **pCloud Pass** intrusion accessed **fully encrypted copies of user password vaults** alongside emails, creating offline brute-force risk for weak master passwords.
  * **Autonomous AI Intrusion Campaigns — Perplexity &amp; ISP `CyberStrikeAI` (Disclosed Dec 1–2):** **Perplexity** disclosed fending off a two-week autonomous AI hacking campaign (`Cairn`-style Kali containers peaking at ~48,000 requests in 13 minutes across ~40 disposable accounts and 290 proxy IPs) seeking AWS Bedrock credentials—uncovering two other breached firms on attacker staging infrastructure—while **Microsoft** detailed a **`CyberStrikeAI`** Linux intrusion that queried an ISP's subscriber database in **7 minutes** and deployed webshells across three peer servers in **13 minutes** (alongside `Rhysida` affiliates abusing `OpenCode` and ESET-tracked `TZRat` Android screen-streaming malware).
* **Solution / Remediation:**
  1. **Protect Financial &amp; Password-Manager Identities (`Osaic` / `pCloud Pass`):** Place credit freezes and fraud alerts for impacted Osaic Wealth customers; for **pCloud Pass**, immediately upgrade master passwords to unique, high-entropy passphrases (20+ characters) and rotate sensitive vault credentials if an older/weak master password was in use.
  2. **Defend Cloud &amp; Linux Environments Against Machine-Speed AI Agents (`Perplexity` / `CyberStrikeAI`):** Replace static cloud/Bedrock API keys with short-lived IAM/STS tokens, enforce hardware FIDO2 MFA, tighten outbound egress filtering, and deploy automated EDR/WAF rate-limiting capable of containing sub-minute reconnaissance and webshell drops.
  3. **Harden Export-Control &amp; Manufacturing Servers (`NEXCOL` / `Foxconn`):** Restrict government permit portals and factory/HR servers behind zero-trust network access, patch exposed web entry points immediately, and verify integrity of supplier and factory access logs.

</details>

<details markdown="1">
<summary><strong>[2026-12-02 | 🇪🇺 EU] French Bank <code>BRED Banque Populaire</code> Cyberattack, German <code>INIT Cloud</code> / <code>Deutschlandticket</code> Outage &amp; EU Energy Security Overhaul</strong></summary>

* **Incident Overview:** Between December 1 and December 2, 2026, major European banking, public-transit infrastructure, and critical-infrastructure policy developments unfolded:
  * **BRED Banque Populaire Cyberattack &amp; Service Suspension (Hit Dec 1 / Confirmed Dec 2):** French cooperative bank **BRED Banque Populaire** (BPCE Group) suffered a December 1 cyberattack resulting in a localized data leak (affecting under 3% of customers), prompting the bank to preemptively suspend its online banking portal, mobile app, and select transaction channels while filing with France's **CNIL** (initial checks showed no fraudulent transactions or financial losses).
  * **Germany `INIT Cloud Solutions` / `Deutschlandticket` Transit Disruption (Confirmed Dec 1–2):** Following IT irregularities detected November 25, German transit cloud provider **INIT Cloud Solutions GmbH** confirmed a security incident causing a multi-day disruption across **Deutschlandticket**, *HandyTicket Deutschland*, and regional mobility apps (affecting Berlin-Brandenburg, Bielefeld, Dresden, and others), leaving commuters unable to buy, renew, or display mobile transit passes during the December 1 monthly cycle.
  * **EU Energy Security Framework Revision &amp; CERT-EU Cold-Chain Brief (Dec 1–2):** Following **CERT-EU**'s December 1 threat brief highlighting the autumn wave of Iranian-linked (`IRGC` / `Shahid Kaveh`) OT/ICS refrigeration sabotage campaigns across Europe, the **European Commission** proposed an overhaul of the **EU Energy Security Framework** on December 2 to reinforce critical energy installations against hybrid threats, physical sabotage, and cyberattacks.
* **Solution / Remediation:**
  1. **Build Offline Resilience Into Public-Transit Ticketing (`Deutschlandticket` Lesson):** Cache cryptographically signed pass tokens locally on mobile devices and maintain standardized offline inspection/grace-period protocols so cloud outages do not strand commuters.
  2. **Segregate Banking Digital Channels From Core Ledger Rails (`BRED`):** Isolate customer-facing web/mobile banking tiers from core settlement systems with rapid kill-switches, and alert potentially affected customers against bank-impersonation fraud.
  3. **Accelerate NIS2 &amp; EU Energy Security OT/ICS Hardening:** Air-gap industrial control systems (energy, cold-chain, transit telemetry) from public networks, enforce hardware MFA on vendor maintenance tunnels, and run regular hybrid-sabotage recovery drills.

</details>

<details markdown="1">
<summary><strong>[2026-11-30 | 🇰🇷 KR] Korea Post ePOST (<code>인터넷우체국</code>) 730K-Record Breach, KRX <code>KIND</code> Malware Leak, KT Skylife &amp; Flybit Actions</strong></summary>

* **Incident Overview:** Between November 29 and December 1, 2026, BoanNews, DailySecu, and domestic authorities disclosed major South Korean public-sector, financial-market, telecom, and crypto-exchange security incidents:
  * **Korea Post ePOST (`인터넷우체국`) Massive Leak (Confirmed Nov 30 / Reported Nov 30–Dec 1):** The Ministry of Science and ICT's Korea Post confirmed an 8-day external intrusion from overseas IPs (November 17–24) abusing non-member lookups on its recipient delivery-location change service (`수취인 배달장소 변경서비스`), exposing **~730,000+ registered-mail sender and recipient records** (names, physical addresses, and phone numbers; financial/card data remained unaffected). Korea Post blocked the attacker IPs, notified the PIPC, and referred the case to police.
  * **Korea Exchange (`한국거래소` / `KRX`) `KIND` Malware Breach (Detected Nov 27 / Disclosed Nov 30):** Malware was planted on KRX's listed-company electronic disclosure system (`상장공시시스템` / `KIND`), exposing **138 individuals** (listed-company disclosure officers and standard-code applicants; names and corporate phone numbers—no general investor PII). The Financial Services Commission (FSC), FSS, and Financial Security Institute launched an on-site inspection.
  * **KT Skylife (`KT스카이라이프`) Business System Intrusion (Occurred Nov 27 / Disclosed Nov 30):** Unauthorized external access to an internal business system compromised **~70,000 records** containing internal customer management numbers and mobile phone numbers (plus ~50 records with masked names and masked addresses).
  * **Flybit (`플라이빗`) &amp; Creverse (`크레버스`) Follow-Up Actions (Nov 29–Dec 1):** Virtual-asset exchange **Flybit** suspended new user signups from November 29 (22:13 KST) through **December 7** after detecting persistent abnormal registration attempts (existing user trading and withdrawals remained unaffected). Separately, edtech firm **Creverse** disclosed (Nov 30–Dec 1) that 16 customer mobile phone numbers were exposed in the earlier November 12 **MetaM (`메타엠`)** contact-center vendor breach.
* **Solution / Remediation:**
  1. **Lock Down Non-Member Lookup APIs (`인터넷우체국` Lesson):** Require short-lived OTP or session verification, enforce strict per-IP/ASN rate limiting, and deploy behavioral bot defenses on parcel-tracking and delivery-modification endpoints to stop automated overseas PII harvesting.
  2. **Harden Disclosure &amp; Internal Business Portals (`KRX KIND` / `KT Skylife`):** Deploy File Integrity Monitoring (FIM) and EDR on web/disclosure servers to detect malware/webshell placement immediately, isolate internal business apps behind zero-trust VPNs and FIDO2 MFA, and audit outsourced contact-center admin credentials (`MetaM`).
  3. **Defend Users Against Targeted Smishing &amp; Account Abuse:** Issue proactive anti-smishing advisories warning postal and pay-TV subscribers against delivery-redirect or billing-discount phishing, and enforce signup velocity/anomaly throttling (`Flybit`).

</details>

<details markdown="1">
<summary><strong>[2026-11-30 | 🇺🇸 US / 🇰🇷 KR / 🌐 Global] CISA KEV Additions (Rejetto HFS <code>CVE-2026-61500</code> &amp; TYPO3 <code>CVE-2026-125160</code>), KISA SolarWinds <code>Serv-U</code>, <code>WP Rocket</code> RCE &amp; Erlang/OTP TLS Bypass</strong></summary>

* **Advisory Overview:** On November 29–30, 2026, **US CISA**, **KISA (KrCERT/CC)**, and threat researchers warned of active exploitation and critical advisories across file-transfer, CMS, WordPress, and telecommunications/TLS infrastructure:
  * **CISA KEV Additions — Rejetto HFS (`CVE-2026-61500`) &amp; TYPO3 (`CVE-2026-125160`) (Added Nov 30, Due Dec 3 under BOD 26-04):**
    * **Rejetto HTTP File Server (`CVE-2026-61500`, HFS `3.0.0`–`3.2.0`):** Uses JavaScript's non-cryptographic `Math.random()` to derive its session-cookie signing key while leaking PRNG outputs in login responses—allowing unauthenticated attackers to reconstruct the key, forge an admin session cookie, and execute arbitrary code via `server_code`.
    * **TYPO3 CMS Form Framework (`CVE-2026-125160` / `TYPO3-CORE-SA-2026-029`):** File-upload error messages (`FileUpload` / `ImageUpload`) leak internal storage and session sub-folder paths, enabling attackers to predict public file URLs and trigger potential XSS.
  * **KISA Advisory `#2656` — SolarWinds `Serv-U` 11-Flaw Bundle (Nov 30):** KISA urged immediate patching of **SolarWinds Serv-U (`<= 2026.3`)** for 11 vulnerabilities—led by **`CVE-2026-82322`** (CVSS 9.1 Critical improper access control letting domain group admins escalate to Server Administrator), OS command injection (`CVE-2026-123166`), path traversal (`CVE-2026-123167`), type confusion (`CVE-2026-82320` / `82321`), and TOCTOU race conditions (`CVE-2026-82315` / `82316` / `82319`).
  * **WP Rocket WordPress Caching Plugin RCE (`CVE-2026-125812`, CVSS 9.8 — Active Mass Exploitation Reported Nov 29–30):** Path traversal / unauthenticated PHP RCE in **WP Rocket `3.15`–`3.24.1`** triggered when *LazyLoad for CSS background images* or *Self-host Google Fonts* is enabled, driving thousands of automated daily attack waves.
  * **Erlang/OTP TLS 1.2 / DTLS Auth Bypass (`CVE-2026-124286`, CVSS 9.1 — Reported Nov 29–30):** Signature-verification bypass in `ssl_handshake` allowing on-path attackers to impersonate any TLS 1.2 or DTLS server without presenting a certificate.
* **Solution / Remediation:**
  1. **Meet the December 3 CISA KEV Deadline &amp; Conduct BOD 26-04 Forensic Triage:** Upgrade **Rejetto HFS** to **`3.2.1+`** and **TYPO3 CMS** to **`14.3.12+`**, **`13.4.40+`**, **`12.4.52+`**, **`11.5.57+`**, or **`10.4.63+`**.
  2. **Upgrade SolarWinds `Serv-U` (`#2656`):** Update to **Serv-U `2026.4+`** immediately and restrict internet exposure of FTP/SFTP management ports given historical ransomware (`Clop`) exploitation of Serv-U.
  3. **Patch `WP Rocket` &amp; Erlang/OTP Immediately:** Update **WP Rocket** to **`3.24.2+`** (or temporarily disable CSS background LazyLoad and local font hosting, and scan WordPress roots for malicious PHP files/admin accounts). Upgrade **Erlang/OTP** to **`29.0.3`**, **`28.5.0.9`**, or **`27.3.4.14`** (or enforce TLS 1.3 only via `{versions, ['tlsv1.3']}`).

</details>

<details markdown="1">
<summary><strong>[2026-11-30 | 🇺🇸 US / 🌐 Global] Turnitin Breach Update, <code>easyDNS</code> AWS-Key &amp; Mail Leak, Pacific Blue Cross Outage, <code>React2Keys</code> &amp; New Balance Japan</strong></summary>

* **Incident Overview:** Between November 29 and November 30, 2026, BleepingComputer and vendor disclosures detailed major education, DNS/cloud, healthcare-benefits, and e-commerce compromises:
  * **Turnitin Breach Confirmation (CEO Update Nov 30):** CEO Chris Caren confirmed unauthorized access between October 1 and November 23 across systems supporting **Turnitin Similarity, SimCheck, iThenticate, and Feedback Studio**, exposing names and email addresses for a subset of global institutional users (student submissions, government IDs, financial records, ExamSoft, and Gradescope were unaffected; Kroll is leading forensics ahead of Dec 14 institutional notices).
  * **easyDNS Monitoring &amp; AWS Compromise (BleepingComputer Follow-Up Nov 30):** Attackers pivoted from an internal monitoring system (Nov 25) into easyDNS's AWS account (Nov 26), stealing customer PII, partial card metadata (last 4 digits/expiry), **customer-stored AWS BYOK keys (`easyRoute53`)** with observed malicious abuse, **28,941 unsalted SHA-256 `easyMail` password hashes** across 14,780 domains, and 6,413 legacy SMTP passwords.
  * **Pacific Blue Cross Cyber Incident (BleepingComputer Nov 30):** British Columbia's largest health benefits provider (~1.7 million members) kept its website, contact center, and real-time healthcare direct-billing claims processing offline while containing a disruptive cyberattack (disability benefit payments continued unaffected).
  * **`React2Keys` AI-Driven Credential Campaign &amp; New Balance Japan (`KARTE`, Nov 29–30):** CloudSEK exposed **React2Keys**, an automated campaign polling Certificate Transparency logs to exploit unpatched Next.js/React Server Components (`React2Shell` / `CVE-2025-55182`), compromising ~19,000+ hosts across ~400 organizations and stealing **50,000+ credentials** (cloud, database, payment, and AI tokens). Separately, **New Balance Japan** disclosed that the **PLAID `KARTE`** analytics supply-chain breach exposed up to **3.74 million** online-store records (customer IDs, gender, DOB, purchased product names, and ~120,000 hashed emails; full names, phones, cards, and passwords unaffected).
* **Solution / Remediation:**
  1. **Revoke `easyDNS` BYOK AWS Keys &amp; Rotate `easyMail` Passwords:** Immediately revoke and rotate any AWS IAM keys stored in easyDNS (`easyRoute53`), audit CloudTrail for unauthorized Route 53/IAM changes, force `easyMail` password resets (unsalted SHA-256 is trivially crackable), and isolate internal monitoring tools from cloud admin trusts.
  2. **Patch `React2Shell` (`CVE-2025-55182`) Before CT-Log Scanners Strike:** Immediately update all React/Next.js deployments—especially newly provisioned TLS subdomains visible in public Certificate Transparency logs—and rotate exposed `.env` cloud, DB, and AI API keys.
  3. **Protect Academic &amp; E-Commerce Users From Targeted Phishing:** Alert Turnitin institutional users and New Balance Japan shoppers to watch for spear-phishing referencing academic accounts or past product purchases.

</details>

<details markdown="1">
<summary><strong>[2026-11-29 | 🇪🇺 EU / 🇬🇧 UK] Czech Citizen Portal &amp; <code>eDoklady</code> Digital ID Attack, German Retailer <code>dm</code> (<code>Bazaarvoice</code>) &amp; Jagex <code>RuneScape</code> Breach</strong></summary>

* **Incident Overview:** Between November 29 and November 30, 2026, high-impact European national digital-identity, retail supply-chain, and gaming compromises unfolded:
  * **Czech Republic Citizen Portal &amp; `eDoklady` Digital ID Cyberattack (Occurred Nov 29 / Disrupted Nov 29–30):** Attackers compromised the CMS of the Czech Digital and Information Agency (DIA)'s **Citizen Portal (*Portál občana*)** and defaced pages with `"Hacked by Gothic Panda enterprises"` (an alias linked to APT3, with NÚKIB and cybercrime police investigating attribution). Authorities preemptively took the Citizen Portal, Public Administration Portal, and **`eDoklady`** mobile digital ID app (used by 1M+ citizens) offline—leaving law enforcement unable to verify electronic IDs and forcing reliance on physical cards—with no initial evidence of personal-data exfiltration.
  * **German Drugstore `dm-drogerie markt` Supply-Chain Breach (`Bazaarvoice`, Disclosed Nov 29–30):** Following an October 15–22 intrusion at US product-review SaaS vendor **Bazaarvoice** (notified late November 28), German retailer `dm` (including Austria and Czechia subsidiaries) warned online shoppers of exposed names, email addresses, order numbers, and order values (passwords, payment data, and itemized purchase histories were unaffected).
  * **UK Developer Jagex (`RuneScape` / `OSRS`) System Breach (Detected Nov 28 / Reported Nov 29–30):** British game studio **Jagex** took login servers offline for ~14 hours after unauthorized system access potentially exposed player email addresses, hashed passwords, and MFA authenticator token metadata, forcing a global reset of all authentication tokens.
* **Solution / Remediation:**
  1. **Segregate National e-ID &amp; Government CMS Tiers (`eDoklady` Lesson):** Isolate public-facing CMS servers from core national digital-identity verification backends, enforce FIDO2 MFA and WAF rules on CMS admin planes, and maintain documented physical-ID fallback procedures for police and public agencies.
  2. **Minimize Order PII in Third-Party Review/Marketing SaaS (`Bazaarvoice`):** Strip sensitive order-value or full-name fields from third-party review widgets where not strictly required, and enforce 24–72 hour vendor breach-notification SLAs.
  3. **Enforce Global MFA Re-Enrollment &amp; Credential Hygiene (`Jagex`):** Require impacted users to rotate any reused passwords immediately and re-bind authenticator tokens exclusively through verified official login portals.

</details>

<details markdown="1">
<summary><strong>[2026-11-28 | 🇰🇷 KR] SEMA (<code>과학기술인공제회</code>) 210K-Record Breach, Samsung Securities &amp; Suhyup Bank Financial Leaks, and Douzone APO Spillovers</strong></summary>

* **Incident Overview:** Between November 27 and November 28, 2026, BoanNews, DailySecu, and domestic financial outlets reported major personal-data breach notifications, expanded forensic tallies, and regulatory emergency actions across South Korea:
  * **Korea Scientists &amp; Engineers Mutual-aid Association (`SEMA` / `과학기술인공제회`) Breach (Individual Notices Nov 27 / Reported Nov 27–28):** Following a November 8 server-vulnerability intrusion confirmed on November 25, SEMA began notifying current and former members of approximately **210,000 leaked records** spanning 16 fields—including encrypted Resident Registration Numbers (RRNs), encrypted login passwords, names, birth dates, mobile/office phone numbers, emails, home addresses, and detailed workplace/department/rank profiles (bank account numbers were unaffected). Authorities warned of heightened spear-phishing risks targeting national R&amp;D researchers.
  * **Samsung Securities (`삼성증권`) &amp; Sh Suhyup Bank (`Sh수협은행`) Disclosures (Reported Nov 27–28):** Samsung Securities' second forensic audit of its Voice of Customer (VOC) attachment leak identified **3,927 additional victims**, raising the confirmed total from 8,241 to **12,168 customers**. Separately, Sh Suhyup Bank notified the Financial Supervisory Service (Nov 26 / reported Nov 27) of an external intrusion suspected of using AI-assisted brute-force enumeration on additional-authentication service codes from overseas IPs to access loan, credit, address, and insurance records of **54 customers** (core internet banking remained unaffected).
  * **Douzone Bizon (`더존비즈온`) APO Backup Supply-Chain Spillover (Nov 27–28):** The **Seoul NPO Support Center (`서울시공익활동지원센터`)** notified staff and external instructors on November 27 of potential RRN and IRP bank-account exposure via the compromised Douzone APO backup server, while BoanNews' November 28 victim update added **K Auction**, **T&amp;S Engineering**, **Chuncheon Cultural Foundation**, **KLPGA**, and **Jaewon Food**.
  * **PIPC Emergency Inspection &amp; University Portal Lockdowns (Nov 27–28):** Citing **1,019 breach reports** between January and October 2026 (~2.3x 2025's full-year total), the **Personal Information Protection Commission (PIPC)** launched a three-month joint public/private inspection starting in December, while universities (including Changwon National University and Korea National University of Transportation) restricted research-administration portals behind VPNs and 2FA after ~30 campus compromises.
* **Solution / Remediation:**
  1. **Lock Down Research, Finance &amp; Backup Portals With Rate Limits &amp; FIDO2 MFA:** Enforce strict API rate limiting, account lockout, and hardware FIDO2/WebAuthn MFA on secondary authentication codes, VOC attachment portals, and university research-administration systems so automated enumeration cannot harvest customer or researcher records.
  2. **Audit &amp; Segregate Third-Party Backup Solutions (`APO`):** Isolate accounting/tax backup servers from public networks, restrict access to corporate VPNs and domestic/trusted IP allowlists, verify whether any historical tax-withholding archives remain exposed, and notify impacted employees/contractors promptly.
  3. **Protect National R&amp;D &amp; Financial Users From Targeted Spear-Phishing:** Force immediate password rotation for affected SEMA members (especially where passwords were reused), deploy DMARC/DKIM filtering against institution-impersonation emails, and warn customers that banks and mutual-aid associations never request credentials via SMS or unsolicited calls.

</details>

<details markdown="1">
<summary><strong>[2026-11-28 | 🇺🇸 US] College Board AI-Assisted Breach (<code>CSS Profile</code>), <code>pCloud Pass</code> Incident &amp; Compromised <code>Q-Dir</code> / <code>DesktopOK</code> Supply-Chain RAT</strong></summary>

* **Incident Overview:** Between November 27 and November 28, 2026, BleepingComputer and The Hacker News reported an AI-assisted U.S. education breach, a password-manager intrusion, and trojanized Windows utility downloads:
  * **College Board Breach (`CSS Profile` &amp; Account Registration — Disclosed Nov 28):** After students and parents reported unexpected password resets over Thanksgiving, the **College Board** confirmed unauthorized access to systems supporting new account creation and **CSS Profile** financial-aid applications—preliminarily attributing the activity to sophisticated AI-assisted tooling (reportedly including `ARTEX`) probing professional signup endpoints. Basic registration details (names and emails) were exposed, forcing temporary shutdowns of new registrations and CSS Profile portals days before December 1 financial-aid deadlines (core SAT and AP score repositories remained unaffected).
  * **pCloud Pass Cyberattack (Reported Nov 27–28):** Users with 2FA enabled received alerts of unfamiliar `"pd"` device logins from Luxembourg IPs (`45.131.244.7`, `45.131.247.10`) containing links to an internal QA host (`passqa1.pcloud.com`). **pCloud** confirmed a contained cyberattack on **pCloud Pass** that exposed a small number of user email addresses and triggered unauthorized login attempts, while emphasizing that client-side encrypted vaults, master passwords, and core cloud storage remained uncompromised.
  * **SoftwareOK (`Q-Dir` &amp; `DesktopOK`) Supply-Chain Python RAT (Reported Nov 28 / AhnLab ASEC):** Attackers compromised official downloads and in-app update channels for popular Windows utilities **Q-Dir** (`12.83.0.0`, `12.84.0.0`, `12.85.0.0`) and **DesktopOK** (`12.82.0.0`, `12.85.0.0`), distributing validly signed trojanized installers that launched the legitimate app while silently unpacking (`dsv2_py39_agent.7z`) a persistent **Python-based RAT** capable of shell/Python execution, screenshots, file transfers, and scanning for 1,200+ security products.
* **Solution / Remediation:**
  1. **Harden Signup &amp; Identity Workflows Against Autonomous AI Scanners:** Enforce adaptive WAF bot mitigation, strict rate limits, and anomaly detection on account registration and password-reset endpoints, and isolate QA/staging subdomains (`passqa1.*`) from production user notification pipelines and shared session trusts.
  2. **Verify Password Manager Vault Hygiene (`pCloud Pass`):** Rotate your pCloud account password, ensure a high-entropy unique Master Password is used (to resist offline brute-forcing if encrypted vault blobs were ever accessed), and stay alert for phishing leveraging leaked user email addresses.
  3. **Remediate Trojanized `Q-Dir` / `DesktopOK` Installations Beyond Uninstalling:** Do **not** rely on standard app uninstallation—audit endpoints for rogue scheduled tasks, unexpected Python runtimes, and `dsv2_py39_agent.7z` artifacts; re-image confirmed infections and verify official SoftwareOK installer hashes before reinstalling clean releases.

</details>

<details markdown="1">
<summary><strong>[2026-11-28 | 🇪🇺 EU / 🇬🇧 UK] UK DWP Welfare Portal Cyberattack, Swiss Critical-Infrastructure AI Breaches, SAP <code>Project Granite</code> &amp; Hospital Incidents</strong></summary>

* **Incident Overview:** Between November 27 and November 28, 2026, major European government, critical-infrastructure, enterprise software, and healthcare incidents unfolded across UK, Swiss, German, Spanish, and French disclosures:
  * **UK Department for Work and Pensions (`DWP`) Cyberattack (Detected Nov 26 Night / Outage Nov 27 / Confirmed Nov 28):** The UK's largest-spending government department took public-facing portals offline—disrupting **Universal Credit**, **State Pension**, and **PIP** online services—after detecting a deliberate unauthorized access attempt. Investigations with the **NCSC** and **GC3** found no evidence of personal-data compromise, and routine benefit/pension payments continued as scheduled while claimants were warned against outage-themed phishing.
  * **Swiss NCSC AI-Agent Critical Infrastructure Intrusions (Reported Nov 27–28 / Official Notice Nov 24):** Switzerland's National Cyber Security Centre confirmed five cyberattacks deploying autonomous **agentic AI** frameworks—four resulting in compromises, including at least two critical infrastructure operators spanning **electricity (power), drinking water, and telecommunications**—exploiting weak passwords, unpatched software, and public-facing misconfigurations at machine speed.
  * **SAP SE `"Project Granite"` GitHub Environment Breach (Reported Nov 27–28):** Following leaked internal memos (*Der Spiegel*), **SAP** confirmed an intrusion into its GitHub development environment where attackers stole employee authentication tokens—reportedly aided by agentic AI tooling—to copy and modify source-code repositories. SAP halted CI/CD pipelines, restricted GitHub access, and rotated signing keys, finding no evidence of customer business-data access.
  * **European Hospital Disruptions — Hospital del Mar (`REDCap`, Disclosed Nov 26–27) &amp; Guadeloupe University Hospital Ransomware:** Barcelona's Hospital del Mar isolated an intrusion targeting its **REDCap** research server (investigated with the Catalan Cybersecurity Agency; clinical care unaffected), while Guadeloupe University Hospital remained on manual pen-and-paper workflows with postponed surgeries and chemotherapy/radiation sessions under an **ANSSI** ransomware probe.
* **Solution / Remediation:**
  1. **Enforce 24-Hour Critical Patching &amp; Zero Public Exposure for OT/National Utilities:** Eliminate weak passwords and exposed administrative interfaces across power, water, telecom, and public-sector portals, and compress patch SLAs to under 24 hours to counter autonomous AI reconnaissance.
  2. **Lock Down Developer VCS &amp; Code-Signing Pipelines (`Project Granite` Lesson):** Enforce short-lived hardware-backed GitHub tokens (FIDO2), mandatory signed commits with protected-branch reviews, and immediate revocation/re-signing audits whenever developer credentials are suspected compromised.
  3. **Segregate Clinical &amp; Research Platforms (`REDCap`) With Immutable Backups:** Network-isolate research data systems from clinical EHR and telephony networks, patch `REDCap` (`CISA KEV`) immediately, and maintain offline, tested immutable backups to prevent prolonged manual healthcare fallbacks.

</details>

<details markdown="1">
<summary><strong>[2026-11-27 | 🇺🇸 US / 🇰🇷 KR / 🌐 Global] CISA KEV GeoServer RCE Chain (<code>CVE-2026-120705</code> / <code>129243</code>), KISA PAN-OS &amp; Synology DSM Advisories, and Cacti Zero-Day (<code>4HTTP2SHELL</code>)</strong></summary>

* **Advisory Overview:** On November 27, 2026, **US CISA**, **KISA (KrCERT/CC)**, and threat researchers issued urgent alerts for actively exploited geospatial, firewall, NAS, and network-monitoring vulnerabilities:
  * **OSGeo GeoServer RCE Chain (`CVE-2026-120705` &amp; `CVE-2026-129243` — CISA KEV Nov 27, Due Nov 30):** CISA added two actively exploited GeoServer flaws chained together for unauthenticated **RCE**: `CVE-2026-129243` (CVSS ~8.8, service-level auth bypass via manipulated paths like `x/WFS`) paired with `CVE-2026-120705` (CVSS ~8.6, WFS 2.0 `GetFeatureById` XML injection allowing local file reads to extract cookie-signing keys and SSRF). CISA also formally added **Drupal Core `CVE-2026-136716`** to KEV on November 27 (due November 30).
  * **Palo Alto Networks PAN-OS Linux Kernel LPE (`CVE-2026-46300` / `"Fragnesia"`, `PAN-SA-2026-0015` — KISA Advisory Nov 27):** A Linux kernel `skb_try_coalesce()` memory-coalescing privilege escalation flaw actively chained with `PHP2Shell` RCE (`CVE-2026-109618` / `109619`) against internet-exposed PAN-OS management interfaces to obtain `root` and plant persistent webshells.
  * **Synology DSM OAuth API Argument Injection (`CVE-2026-120382`, CVSS 9.8 Critical, `Synology-SA-26:21` — KISA Advisory Nov 27):** Unauthenticated remote command-argument injection (`CWE-88`) in the DSM OAuth API permitting arbitrary file read/write and denial of service across DSM `7.1`–`7.4` and BeeStation OS `1.5`.
  * **Cacti Core `1.2.31` Unpatched Zero-Day (`4HTTP2SHELL` / `4HTTP2ROOT`, Reported Nov 27):** A publicly disclosed PoC exploits instances with **Guest Access** enabled via four unauthenticated HTTP requests (`preview_graphs_per_page` / `get_allowed_graphs()` -> `popen()`) to execute arbitrary OS commands as the Cacti web user.
* **Solution / Remediation:**
  1. **Patch GeoServer &amp; Drupal Before the Nov 30 CISA Deadline:** Upgrade **OSGeo GeoServer** to **`3.0.2+`**, **`2.28.6+`**, or **`2.27.7`** (EoL stopgap prior to branch migration), and verify **Drupal Core** is updated (`11.4.14+` / `11.3.23+` / `10.6.23+`) with `install.php` blocked.
  2. **Patch PAN-OS (`PAN-SA-2026-0015`) &amp; Isolate Management Planes:** Upgrade to fixed PAN-OS releases—**`10.2.7-h41+` / `10.2.10-h45+` / `10.2.13-h29+` / `10.2.16-h14+` / `10.2.18-h15+`**, **`11.1.4-h40+` / `11.1.6-h42+` / `11.1.7-h14+` / `11.1.10-h38+` / `11.1.13-h18+` / `11.1.16-h6+`**, **`11.2.4-h25+` / `11.2.7-h25+` / `11.2.10-h19+` / `11.2.13-h6+` / `11.2.16-h3+`**, **`12.1.4-h15+` / `12.1.7-h15+` / `12.1.10-h6+`**, or **`12.2.4-h3+`**—and immediately remove PAN-OS management interfaces from the public internet.
  3. **Upgrade Synology DSM (`CVE-2026-120382`) &amp; Mitigate Cacti `4HTTP2SHELL`:** Update Synology to **DSM `7.4.1-90080-2+`**, **`7.3.2-86009-6+`**, **`7.2.2-72806-11+`**, **`7.2.1-69057-14+`**, **`7.1.1-42962-10+`**, or **BeeStation OS `1.5.6-68000+`** (or disable the **OAuth Service** package as an interim mitigation). For **Cacti**, immediately disable **Guest Access**, restrict the web UI behind VPN/IP allowlists, and hunt logs for multi-request `popen()` exploitation.

</details>

<details markdown="1">
<summary><strong>[2026-11-26 | 🇰🇷 KR] CJ Olive Young &amp; Danawa Breach Disclosures, HotelStory Repeat Hack &amp; Naddic Games Ransomware Claim</strong></summary>

* **Incident Overview:** Between November 25 and November 26, 2026, BoanNews and DailySecu reported multiple high-impact corporate breaches, service suspensions, and ransomware extortion claims across South Korea:
  * **CJ Olive Young (`CJ올리브영`) Internal System Breach (Intrusion Nov 23 / Public Apology Nov 26):** External attackers gained unauthorized access to an internal business system, compromising detailed PII (names, IP addresses, member IDs, phone numbers, dates of birth, and email addresses) of **790 individuals** (employees, partners, and customers) alongside **~2.4 million internal management member-number records** (including ~2.34 million records containing internal member IDs only).
  * **Danawa (`다나와` / ConnectWave) Suspected Intrusion &amp; Service Outage (Nov 26):** Operator **ConnectWave** suspended all Danawa price-comparison services starting at 02:00 KST on November 26 (for over 13 hours) after detecting signs of an external intrusion. The company notified KISA, engaged external forensic investigators to determine whether customer PII was exposed, and began sequentially restoring verified servers.
  * **HotelStory (`호텔스토리`) Repeat Breach (Occurred Nov 22 / Confirmed Nov 23 / Reported Nov 26):** Just one month after an October breach, accommodation reservation-management SaaS vendor HotelStory suffered a second intrusion exploiting a system vulnerability, exposing both accommodation reservation records and partner lodging online booking-engine member data.
  * **Naddic Games (`나딕게임즈`) Ransomware Extortion Claim (Reported Nov 26):** Ransomware group **The Gentlemen** listed South Korean game developer Naddic Games (*Closers*) on its dark-web leak site (detected the morning of November 26), though actual internal compromise and data exfiltration remain unconfirmed pending investigation.
  * **PIPC Impersonation Phishing Warning (Reported Nov 25–26):** Authorities also warned of malicious phishing emails impersonating **Personal Information Protection Commission (PIPC)** staff, weaponizing public anxiety over domestic data breaches to deliver malware attachments and credential-harvesting links.
* **Solution / Remediation:**
  1. **Eliminate Bulk Member-ID Exports &amp; Lock Down Internal BI Portals:** Restrict internal analytics and business-support systems behind zero-trust VPNs and hardware FIDO2 MFA, prohibit bulk plaintext exports of customer/member identifiers, and enforce anomaly alerts on large internal queries.
  2. **Perform Full Root-Cause Remediation Before Restoring Breached SaaS (HotelStory Lesson):** Do not resume production service on compromised web/booking engines until all vulnerable endpoints are patched, webshells are eradicated, and static secrets/API keys are rotated.
  3. **Protect Employees &amp; Users Against Regulator-Impersonation Phishing:** Enforce DMARC/DKIM/SPF email authentication, block unauthorized macro/archive attachments, and alert customers that KISA and PIPC never request credential inputs or software downloads via unsolicited email.

</details>

<details markdown="1">
<summary><strong>[2026-11-26 | 🌐 Global / 🇰🇷 KR] Linux Kernel "NFS2ROOT" Pre-Auth Root RCE (CVE-2026-99362) &amp; HPE iLO Firmware Advisories</strong></summary>

* **Advisory Overview:** On November 25–26, 2026, **KISA (KrCERT/CC)**, BoanNews, and Linux vendors issued urgent warnings for critical kernel-level and server out-of-band management vulnerabilities:
  * **Linux Kernel `NFS2ROOT` (`CVE-2026-99362`, CVSS 9.8 Critical — Disclosed Nov 25 / KISA Linux Advisory Nov 26):** A 12-year-old pre-authentication heap out-of-bounds write in the Linux kernel's built-in NFS server (`nfsd`, specifically `nfsd4_sequence()` handling NFSv4.1 and v4.2 sessions since kernel `3.16`). Unauthenticated remote attackers connecting over **TCP port 2049** can send crafted compound `SEQUENCE` requests causing a zero-length reply-cache slot mismatch, triggering kernel heap corruption and zero-click remote `root` code execution. Upstream fixes landed around Linux **`6.12.117`**, **`6.18.61`**, **`7.3.2`**, and **`7.4-rc1`**.
  * **HPE iLO 5 / 6 / 7 Pre-Auth Buffer Overflows (`HPESBHF05170` / KISA Advisory Nov 25):** KISA warned administrators to patch multiple vulnerabilities in **HPE Integrated Lights-Out (iLO)** management firmware—led by **`CVE-2026-65204`** (a pre-authentication stack-based buffer overflow during SSH packet processing) alongside `CVE-2026-65205` through `CVE-2026-65209`.
* **Solution / Remediation:**
  1. **Patch Linux Kernels &amp; Execute Mandatory Reboot (`CVE-2026-99362`):** Apply vendor kernel security updates (Ubuntu/Debian/RHEL/etc.) and **reboot all hosts** so the patched `nfsd` module loads into RAM.
  2. **Disable Unused `nfs-server` Daemons or Restrict TCP `2049`:** Verify exposure by checking `systemctl is-active nfs-server` and `/proc/fs/nfsd/versions` (`+4.1` / `+4.2`). If NFS is unused, run `sudo systemctl disable --now nfs-server`; otherwise, firewall TCP `2049` strictly to trusted internal subnets.
  3. **Upgrade HPE iLO Firmware &amp; Isolate OOB Management:** Upgrade to **iLO 5 `3.22+`**, **iLO 6 `1.79+`**, or **iLO 7 `1.25.01+`**, and ensure iLO/BMC management ports are never exposed to the public internet or general corporate user VLANs.

</details>

<details markdown="1">
<summary><strong>[2026-11-25 | 🇺🇸 US] Suspected AI-Driven Breach of US Intelligence OSINT Network, FinCEN Cyber Incident &amp; NTLM Patch Fallout</strong></summary>

* **Incident Overview:** On November 25–26, 2026, BleepingComputer and major US media outlets reported two federal cyber incidents alongside widespread enterprise authentication disruptions from Microsoft's November patch wave:
  * **CIA / ODNI / NGA Unclassified OSINT Network Breach (Reported Nov 25–26):** US officials confirmed an intrusion into an unclassified network used for open-source intelligence (OSINT) analysis across the **CIA**, **Office of the Director of National Intelligence (ODNI)**, and **National Geospatial-Intelligence Agency (NGA)**. Preliminary assessments noted the suspected use of the open-source AI-powered penetration-testing framework **`ARTEX`**, with investigators examining potential China-backed threat actor links; classified networks and core capabilities remained unaffected.
  * **US Treasury FinCEN Cyber Incident (Reported Nov 25–26):** The **Financial Crimes Enforcement Network (FinCEN)** disclosed unauthorized access to a limited subset of systems, preemptively taking platforms such as batch-filing **Secure Data Transfer Mode (SDTM)** offline while keeping the main BSA E-Filing portal operational. FinCEN extended Bank Secrecy Act (BSA) filing deadlines (originally due Nov 18–Dec 29) to **December 30, 2026**, while forensic triage with the FBI and CISA found no immediate evidence of compromise to core BSA or Beneficial Ownership databases.
  * **Microsoft November NTLM Signing Breakdown (`CVE-2026-118737`, Reported Nov 25–26):** Microsoft confirmed that Phase 1 of its NTLM cryptographic message-signing overhaul (deployed in November updates to mitigate `CVE-2026-118737` Windows RPC Runtime RCE) broke authentication (`STATUS_LOGON_FAILURE`) for third-party auth proxies and SSO solutions that omit `TargetInfo` fields in `NTLMSSP_CHALLENGE` responses.
* **Solution / Remediation:**
  1. **Air-Gap &amp; Harden Unclassified OSINT/Research Sandboxes:** Treat unclassified intelligence and external scraping environments as high-exposure zones—enforce strict zero-trust segmentation from internal agency networks and deploy AI-speed WAF/scanner throttling against autonomous `ARTEX`-style tooling.
  2. **Verify FinCEN Batch-Filing Continuity:** Financial compliance teams impacted by the `SDTM` outage should transition time-sensitive filings to the active BSA E-Filing web portal or document eligibility under the **December 30, 2026** relief extension.
  3. **Remediate NTLM Proxy Failures Safely:** Audit third-party SSO/auth proxies for NTLMv2 compliance and migrate workloads to Kerberos before Microsoft's Phase 2 enforcement in May 2027. Where urgent compatibility relief is required, apply Microsoft's temporary registry workaround (`ClientAllowUnsignedNtlm = 1` `REG_DWORD` under `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0`).

</details>

<details markdown="1">
<summary><strong>[2026-11-25 | 🇺🇸 US / 🇪🇺 EU] CISA KEV 10-Flaw Wave (Mitel, Juniper SSR, Xen Orchestra), Danfoss European OT/ICS Advisories &amp; Drupal Exploitation</strong></summary>

* **Advisory Overview:** On November 25, 2026, **US CISA** added **10 actively exploited vulnerabilities** to the Known Exploited Vulnerabilities (KEV) catalog—spanning enterprise infrastructure and European cold-chain OT/ICS controllers—while **Drupal** and **KISA** issued an urgent follow-up advisory for active CMS exploitation:
  * **Mitel MiCollab (5 KEV CVEs, led by `CVE-2026-133323` CVSS 10.0 &amp; `CVE-2026-133303` CVSS 9.0):** Unauthenticated OS command injection and XML injection in the Audio, Web, and Video Conferencing (AWV) component actively exploited to deploy web shells and gain root access (alongside `CVE-2026-133311`, `CVE-2026-133275`, and `CVE-2026-133324`).
  * **HPE / Juniper Session Smart Router &amp; Conductor (`CVE-2026-103406`, CVSS 9.8):** Unauthenticated OS command injection executing commands as `root` via a crafted Salt minion ID.
  * **Vates Xen Orchestra (`CVE-2026-133469`, CVSS 9.8):** Authentication bypass via a crafted JSON object inside authentication cookies.
  * **European Cold-Chain OT/ICS — Danfoss AK-SM 800A / 8xxA Controllers:** CISA added three actively exploited **Danfoss AK-SM 800A** flaws to KEV—**`CVE-2023-25914`** (Path Traversal, CVSS 8.8), **`CVE-2023-25915`** (RCE, CVSS 9.9), and **`CVE-2025-41450`** (Improper Auth, CVSS 8.5)—directly tied to the destructive European supermarket refrigeration sabotage campaigns, while CISA and Germany's BSI also warned of an **unpatched** stack-based buffer overflow (**`CVE-2026-129713`**, CVSS 9.3–9.8) affecting AK-SM 8xxA firmware `&lt;= 5.4.0`.
  * **Drupal Core Follow-Up (`SA-CORE-2026-019` / `CVE-2026-136716`, Nov 25):** Following active in-the-wild exploitation of residual installer flaws (`CVE-2026-132165`), Drupal and KISA urged re-patching sites even if the November 18 update was already applied.
* **Solution / Remediation:**
  1. **Apply Vendor Patches Immediately:**
     * **Mitel MiCollab:** Apply patch **`KB000129195`** on build **`10.3.0.18`** (or upgrade to a newer fixed release) and perform mandatory forensic triage for web shells.
     * **Juniper SSR / Conductor:** Upgrade to **`7.0.5`**, **`7.1.7`**, or **`7.2.3+`**.
     * **Vates Xen Orchestra:** Upgrade to **`6.9.2`** (stable) or **`6.10.1+`** (latest), incorporating `xo-server` `5.211.2` / `5.213.1+`.
     * **Drupal Core:** Upgrade to **`11.4.14+`**, **`11.3.23+`**, or **`10.6.23+`**, run `update.php`, block public access to `install.php`, and audit `user 1` credentials.
  2. **Isolate &amp; Harden Danfoss OT/ICS Controllers (Patch `5.5.x` Pending for `CVE-2026-129713`):** Immediately remove all Danfoss AK-SM 8xxA/800A controllers from the public internet, funnel remote vendor access strictly through authenticated VPNs, enable **Strict Mode**, rotate default passwords, and plan hardware replacement for EoL units (e.g., AK-SC355).

</details>

<details markdown="1">
<summary><strong>[2026-11-25 | 🇺🇸 US / 🇰🇷 KR / 🌐 Global] 1Password &amp; Todoist CI/CD Breaches, Korea Investment Savings Bank 2nd Leak, Pamtek &amp; VMware VMSA-2026-0011</strong></summary>

* **Incident &amp; Advisory Overview:** Between November 24 and November 25, 2026, software supply-chain/CI-CD compromises, South Korean financial/industrial disclosures, and a second critical VMware vCenter advisory surfaced:
  * **1Password Backend / CI-CD Breach (Disclosed Nov 25 / Investigated Nov 19):** An attacker hijacked an employee's corporate GitHub account to access private repositories and push malicious code into backend CI/CD pipelines, downloading administrative customer metadata (names, emails, account IDs, sign-in timestamps, public keys, SRP parameters, and unused invite/recovery tokens). **Customer vaults, Master Passwords, and Secret Keys remained encrypted and uncompromised.**
  * **Todoist Production Cloud Breach (Intrusion Nov 22–23 / Disclosed Nov 24–25):** Attackers used a stolen version-control credential to alter build workflows and escalate privileges into production cloud infrastructure, impacting **~6% of users** (emails, account creation dates, and legacy salted SHA-1 password hashes), plus ~0.003% API/Slack tokens and ~0.001% task/Outlook add-on data. Todoist forced password resets, retired SHA-1 hashes, and disabled the Outlook add-on.
  * **Korea Investment Savings Bank (`한국투자저축은행`) &amp; Pamtek (`팸텍`) (Reported Nov 25):** Korea Investment Savings Bank confirmed **178 additional customers** were leaked on the morning of November 25—two days after an initial Nov 22–23 mobile-portal breach of **86,433** customers (**86,611** total)—while KOSDAQ-listed semiconductor automation firm **Pamtek** reported a **November 23 ransomware attack** risking shareholder and former employee PII (RRNs, addresses, shareholdings) to KISA/PIPC.
  * **Broadcom VMware `VMSA-2026-0011` (`CVE-2026-123903`, CVSS 9.8 — Nov 24 / KISA Nov 25):** Broadcom and KISA warned of a second critical vCenter `vmdir` authentication bypass (`CVE-2026-123903` with **no workaround**) alongside ESX I/O filter RCEs (`CVE-2026-123910`, `CVE-2026-123911`).
* **Solution / Remediation:**
  1. **Harden Developer Identities &amp; CI/CD Pipelines:** Enforce phishing-resistant FIDO2 MFA and hardware-signed commits across GitHub/VCS accounts, isolate CI/CD build runners from production customer databases, and retire all legacy weak password hashing (such as salted SHA-1).
  2. **Patch VMware `VMSA-2026-0011` Immediately:** Upgrade vCenter to **`9.1.2`**, **`9.0.2.0300`**, or **`8.0 U3m`** (VCF **`5.2.5`**) and ESX to **`ESXi-9.1.2.0-25946735`**, **`ESXi-9.0.2.0200-25953133`**, or **`ESXi80U3m-25926933`**. Where ESX patching is delayed, apply Broadcom's firewall restriction on port `9080` (`iofiltervp`) to allow only the vCenter IP (`KB463535`).
  3. **Verify Full Containment on Financial Mobile Portals:** After any initial web/mobile breach, immediately rotate session/API secrets and audit every related microservice endpoint to prevent follow-on leaks (such as the Nov 25 secondary breach at Korea Investment Savings Bank).

</details>

<details markdown="1">
<summary><strong>[2026-11-22 | 🇰🇷 KR] KEPCO Massive Data Breach Exposes 1.52 Million Records (RRNs, Bank Accounts &amp; Card Numbers) Across <code>한전ON</code> &amp; Procurement Portal</strong></summary>

* **Incident Overview:** On November 22, 2026, state-run utility giant **Korea Electric Power Corporation (KEPCO / `한국전력공사`)** officially confirmed a massive personal and corporate data breach across two core digital platforms—occurring just one month after an earlier October breach exposed ~35,000 employee and partner records:
  * **Timeline &amp; Detection:** Following dark-web leak claims surfaced on November 19, KEPCO confirmed the intrusion on November 20 while investigating access latency on `한전ON`, and issued a public apology under CEO Kim Dong-chul on November 22.
  * **`한전ON` Integrated Customer Portal (650,487 Records):** Compromised 12 sensitive personal and financial fields, including customer numbers, names, **Resident/Alien Registration Numbers (`주민등록번호` / `외국인등록번호`)**, phone numbers, addresses, bank names, **bank account numbers**, account holder names, card issuers, **credit/debit card numbers**, cardholder names, and billing details.
  * **Electronic Procurement System (`전자조달시스템 / SRM` — 869,761 Records):** Exposed ~420,000 corporate representative records (names, RRNs/alien numbers, emails, company addresses) and ~440,000 KEPCO/contractor employee profiles (names, affiliations, employee IDs, mobile/office phone numbers, emails), alongside dark-web postings claiming vendor registration, bid pricing, sole-source contracts, and government/military facility procurement data—bringing the combined tally to **1,520,248 records**.
  * **Emergency Response:** KEPCO blocked external attacker IPs, temporarily suspended affected public-facing services, convened an emergency response task force, and launched a joint investigation with the National Intelligence Service (NIS), the Ministry of Climate, Energy and Environment Cyber Safety Center, PIPC, and police.
* **Solution / Remediation:**
  1. **Eliminate Plaintext Financial &amp; RRN Storage in Web Portals:** Decouple Resident Registration Numbers (`주민등록번호`), bank accounts, and card numbers from customer-facing and procurement databases; replace direct storage with PCI-DSS tokenized payment vaults and encrypted identity isolation.
  2. **Audit Simplified Auth (`간편인증`) &amp; Open Service APIs:** Conduct immediate penetration tests and code audits on open digital service endpoints for Broken Object-Level Authorization (BOLA/IDOR), session hijacking, and automated AI-assisted scraping; enforce strict WAF rate limiting and step-up MFA for sensitive record queries.
  3. **Activate Financial FDS &amp; Targeted Fraud Alerts:** Coordinate with domestic banks and card issuers to flag exposed accounts/cards under enhanced Fraud Detection System (FDS) monitoring and warn customers and procurement partners against targeted voice-phishing (`보이스피싱`) and contract-impersonation scams.

</details>

<details markdown="1">
<summary><strong>[2026-11-22 | 🇰🇷 KR] POSTECH Breach Expands to 45,529 Records &amp; Black Diamond Korea Discloses Outsourced ERP Supply-Chain Exposure</strong></summary>

* **Incident Overview:** Between November 21 and November 22, 2026, BoanNews and DailySecu reported expanded university breach findings and a retail supply-chain compromise in South Korea:
  * **POSTECH (`포항공과대학교`) Systems Intrusion (Expanded Tally Reported Nov 22):** Initially triggered by a November 13 report of unauthorized cryptocurrency mining malware installed on a laboratory GPU server, POSTECH's second official disclosure confirmed that attackers exploited a system vulnerability (Nov 13, 00:30–03:30 KST) to gain administrator privileges and exfiltrate **45,529 records** across three portals: Research Equipment Support Portal (**RETINA**: 19,500 integrated IDs and encrypted passwords), IT Service Portal (**HEMOS**: 478 IDs, emails, affiliations), and the newly confirmed University Integrated Portal (**Podium**: 25,551 names, emails, departments, job titles, and office extensions). RRNs and passport numbers were unaffected, and mandatory campus-wide password resets took effect on November 18.
  * **Black Diamond Korea (`블랙다이아몬드 코리아`) Outsourced ERP Breach (Disclosed Nov 20–22):** After receiving notice from its external integrated ERP service provider on November 19 regarding abnormal third-party server access, Black Diamond Korea warned member and non-member online shoppers of potential exposure of names, mobile phone numbers, delivery addresses, and order histories. Storefront login passwords, card numbers, and bank accounts were stored separately and unaffected; the company immediately severed ERP integration.
* **Solution / Remediation:**
  1. **Isolate Research GPU Clusters From Identity Portals:** Segment high-compute lab GPU servers on dedicated VLANs without lateral trust to university SSO/portal databases, deploy EDR to alert on rogue cryptominer processes, and enforce MFA on all portal admin accounts.
  2. **Minimize Persistent PII in Outsourced Logistics/ERP SaaS:** Restrict third-party order-fulfillment ERPs to ephemeral, encrypted shipping tokens with automated post-delivery data purging, and lock ERP sync APIs behind mutual TLS and IP allowlists.
  3. **Deploy Anti-Smishing Customer Advisories:** Proactively alert affected e-commerce customers to ignore delivery-impersonation SMS/smishing links following any external logistics or ERP breach.

</details>

<details markdown="1">
<summary><strong>[2026-11-22 | 🌐 Global / 🇺🇸 US] GL.iNet GoodCloud Router/KVM Compromise, GPGME Double-Free (<code>CVE-2026-129975</code>) &amp; AI ZDR Prompt Exposure</strong></summary>

* **Threat &amp; Advisory Overview:** Between November 20 and November 22, 2026, critical infrastructure, open-source cryptography, and AI inference supply-chain incidents surfaced across BleepingComputer and The Hacker News:
  * **GL.iNet GoodCloud Remote Management Compromise (Nov 20–22):** GL.iNet confirmed attackers exploited a vulnerability in its **GoodCloud** cloud remote management platform to push persistent root backdoors and reverse shells (`ni.sh`, processes disguised as `crond -i /tmp/.log`) onto routers and **KVM-over-IP** devices, exhibiting botnet behavior and creating potential lateral-access paths into connected downstream hosts. GL.iNet patched the cloud flaw and scheduled firmware updates starting November 22, warning that **cloud remediation does not disinfect already-compromised devices**.
  * **GnuPG / GPGME Critical Double-Free (`CVE-2026-129975`, Disclosed Nov 20 / Reported Nov 21–22):** A double-free memory corruption bug in GPGME's `read_status()` and `read_colon_line()` routines—triggered by a crafted OpenPGP key with an abnormally long user ID—risks sensitive memory exfiltration or RCE across mail clients, Flatpak, Samba, and Gpg4win (`GPGME &lt; 2.3.1`).
  * **AI Zero Data Retention (ZDR) Leak Audit &amp; OpenRouter Enforcement (Nov 22):** Following a 5-month Dragos canary-token study (2 million prompts, July–Nov 2026) demonstrating that compromised AI inference providers and marketplace resellers logged or scraped prompts marked **Zero Data Retention (ZDR)**, **OpenRouter** off-boarded three providers and stripped **125 endpoints** from ZDR eligibility on November 22 (noting OpenRouter's own platform was unbreached).
* **Solution / Remediation:**
  1. **Audit &amp; Factory-Reset GL.iNet Routers/KVMs:** Inspect devices for anomalous `crond -i /tmp/.log` processes or `ni.sh` scripts. If compromised, **do not restore from potentially tainted backups**—perform a clean factory reset, flash the November 22+ security firmware, rotate all VPN/SSH credentials, and audit downstream servers attached to KVM-over-IP units.
  2. **Upgrade GPGME to `2.3.1+`:** Apply OS security updates (e.g., Debian `DSA-6646-1`, updated Gpg4win/GnuPG Desktop) or recompile statically linked applications against **GPGME `2.3.1`** or later.
  3. **Sanitize Prompts Regardless of ZDR Claims:** Strip API keys, credentials, proprietary code, and regulated PII before calling third-party inference endpoints, and route sensitive workloads through audited private VPC or self-hosted models.

</details>

<details markdown="1">
<summary><strong>[2026-11-21 | 🇺🇸 US] Suspected Cyberattacks Hit FBI's National Crime Information Center (<code>NCIC</code>) &amp; USDA Farm Payment Systems</strong></summary>

* **Incident Overview:** On November 20–21, 2026, major U.S. media outlets (CNN, AP, Nextgov/FCW, The Guardian) and BleepingComputer reported cyber intrusions targeting two critical U.S. federal infrastructure systems:
  * **FBI National Crime Information Center (`NCIC`) Intrusion Investigation (Reported Nov 20–21):** The FBI launched a formal forensic probe into a suspected cyberattack and apparent breach of the **NCIC** database—the nationwide clearinghouse relied upon by federal, state, and local law enforcement for active arrest warrants, fugitives, missing persons, protection orders, stolen firearms/vehicles, and criminal histories. President Donald Trump confirmed he had been briefed on the incident. Security specialists warned that beyond data theft, **potential integrity tampering** with warrant or criminal-history records poses severe operational and officer-safety risks. *(This follows an earlier autumn breach of the FBI's `FBIJobs.gov` recruitment portal.)*
  * **U.S. Department of Agriculture (`USDA`) Farm Payment Systems Attack (Reported Nov 21):** Internal USDA communications revealed that its Cybersecurity and Privacy Operations Center uncovered a cyberattack against systems processing farmer payments, loans, and subsidies (including Farm Service Agency applications), forcing applications and VPNs offline and triggering enterprise-wide database password resets since November 16.
* **Solution / Remediation:**
  1. **Enforce Cryptographic Integrity &amp; Immutable Audit Logs:** Protect justice, warrant, and federal disbursement databases with cryptographic row signing, append-only WORM audit trails, and real-time anomaly alerts on bulk queries or record modifications.
  2. **Harden Privileged Access &amp; Segregate Identity Trusts:** Require hardware-backed FIDO2 MFA, Privileged Access Management (PAM), and just-in-time session recording for all database and clearinghouse administrators; isolate payment environments from research or law-enforcement enclaves.
  3. **Execute Enterprise-Wide Credential &amp; Token Rotation:** Immediately rotate database service credentials, VPN certificates, and API secrets across impacted federal and contractor environments while conducting forensic log triage.

</details>

<details markdown="1">
<summary><strong>[2026-11-21 | 🇺🇸 US / 🌐 Global] Microsoft Entra Connect Health API Breach, Rackspace Spot Kubernetes Compromise &amp; Bell Canada Intrusion</strong></summary>

* **Incident Overview:** Between November 20 and November 21, 2026, BleepingComputer reported three notable cloud, identity, and telecom security incidents impacting North American and global enterprise customers:
  * **Microsoft Entra Connect Health API Exploitation (Notified Nov 20–21):** Microsoft alerted impacted organizations via Azure Service Health that threat actors actively exploited an API vulnerability (introduced July 23, 2026; detected November 9; patched server-side November 19) to gain unauthorized read-only access to tenant metadata—including **global administrator and technical contact email addresses**, tenant IDs, display/initial domain names, license tiers, directory sync status/timestamps, and an expired legacy certificate from an internal service decommissioned in late 2024. Passwords, tokens, and on-premises AD structures were unaffected.
  * **Rackspace Spot Cloud Platform Breach (Reported Nov 21):** Attackers leveraged leaked credentials to access **Rackspace Spot** managed Kubernetes environments on November 17 (~22 hours of access, discovered November 18; console restored by November 21), deploying unauthorized pods, enumerating nodes/volumes, and reading **Kubernetes Secrets** (database passwords, API keys, auth tokens) as well as Spot API and refresh tokens.
  * **Bell Canada Enterprise Provisioning Intrusion (Reported Nov 20):** Bell Canada confirmed an "agentic" threat actor breached a pre-production environment of its **Maximo** circuit-provisioning system on November 17, stealing enterprise business contact details, ticket titles, and network element IP addresses (credentials, PDFs, and consumer services were unaffected).
* **Solution / Remediation:**
  1. **Protect Exposed Entra Global Admins From Phishing:** Review Azure Service Health for tenant notifications, enforce **phishing-resistant FIDO2/WebAuthn MFA** on all Global Admin and hybrid-sync accounts, and monitor Entra audit/sign-in logs for targeted social engineering.
  2. **Rotate All Kubernetes Secrets &amp; Tokens (Rackspace Spot):** Reissue Spot API and automation refresh tokens, download fresh `kubeconfig` files, purge any rogue pods/workloads, and rotate all credentials stored inside cluster Secrets.
  3. **Apply Production-Grade Controls to Pre-Production Environments:** Enforce strict IAM scoping, MFA, and synthetic/anonymized test data in pre-production provisioning platforms (such as Maximo) so staging environments never expose live enterprise customer metadata.

</details>

<details markdown="1">
<summary><strong>[2026-11-20 | 🇰🇷 KR] Kurly Data Breach Exposes 10,701 Records (Including RRNs &amp; Bank Accounts) &amp; Korean SaaS Spillovers</strong></summary>

* **Incident Overview:** Between November 19 and November 21, 2026, BoanNews and DailySecu reported major corporate personal-data breaches and supply-chain spillovers across South Korea:
  * **Kurly (`컬리`) Internal System Intrusion (Occurred Nov 17 / Reported Nov 18 / Disclosed Nov 20–21):** External attackers used stolen credentials to compromise internal business systems, exposing **10,701 records**—**10,699 "Kurly Curator"** affiliate marketing participants and **2** regular customer member IDs. While regular customer passwords, payment methods, and home addresses were unaffected, leaked Curator data included names, IDs, phone numbers, email addresses, SNS handles, and—for a subset of participants—**Resident Registration Numbers (RRNs / `주민등록번호`) and bank account numbers**. Kurly CEO Kim Seul-ah issued an apology and announced 50,000–150,000 KRW compensation plus full reimbursement for verified secondary financial harm.
  * **Voiceloop `JAMAKE` &amp; Douzone Bizon (`더존비즈온`) Spillovers (Reported Nov 19–20):** BoanNews also highlighted an unauthorized admin-panel intrusion at AI captioning/translation platform **JAMAKE (`자메이크`)** affecting **53,199 accounts** (with attacker permissions reaching ~9,000 linked YouTube channels before tokens were rotated), alongside expanded secondary disclosures from the **Douzone Bizon** (`Smart A 10` / `APO` backup) supply-chain compromise affecting **Korea Electronic Certification (`한국전자인증`)** and additional client organizations.
* **Solution / Remediation:**
  1. **Enforce Phishing-Resistant MFA &amp; Credential Hygiene on Internal Ops Portals:** Require hardware FIDO2/WebAuthn MFA for all internal back-office, affiliate/partner management, and VPN accounts, and rotate any static API/OAuth integration keys immediately upon anomaly detection.
  2. **Restrict &amp; Tokenize Settlement PII (RRNs &amp; Bank Accounts):** Segregate creator/affiliate tax and payout information (RRNs, bank accounts) into an isolated, encrypted payout vault rather than general marketing or operational CRM databases.
  3. **Lock Admin Consoles to Private Networks:** Restrict administrative interfaces (such as SaaS management panels and ERP/backup portals) exclusively to corporate VPN/zero-trust IP allowlists and enforce mandatory IP-anomaly session revocation.

</details>

<details markdown="1">
<summary><strong>[2026-11-20 | 🇺🇸 US / 🇰🇷 KR / 🌐 Global] VMware vCenter Zero-Day (CVE-2026-123890) &amp; CISA KEV Nov 20 Emergency Wave (Cisco Expressway, SAP NetWeaver)</strong></summary>

* **Advisory Overview:** On November 20, 2026, both **US CISA** (updating the KEV catalog with an aggressive **November 23, 2026** federal deadline and mandatory forensic triage) and **KISA (KrCERT/CC)** issued emergency warnings for actively exploited enterprise infrastructure flaws:
  * **`CVE-2026-123890` (VMware vCenter Server, CVSS 9.8 Critical — VMSA-2026-0009):** An unauthenticated authentication bypass in the VMware Directory Service (`vmdird`) caused by Secure Remote Password (SRP-6a) session key disclosure over DCE/RPC, granting full `administrator@vsphere.local` control. Google Threat Intelligence Group and Mandiant confirmed active **zero-day exploitation since early September 2026** by China-nexus espionage group **Armory Castle (UNC5221)** using a custom Golang tool (**`BONESAW`**) to steal `data.mdb` and create rogue SSO admins.
  * **`CVE-2026-76466` (Cisco Expressway Series, CVSS 9.8 Critical):** Use of hard-coded credentials, persistent cookies, and insufficient client-certificate validation over RPC in the database service, allowing unauthenticated remote `root` code execution.
  * **`CVE-2025-42884` (SAP NetWeaver Enterprise Portal):** Improper query-logic neutralization / JNDI injection allowing unauthenticated remote actors to manipulate JNDI lookups and access unauthorized data. *(CISA also formally added `CVE-2026-129448` Apache Roller to the Nov 20 KEV batch.)*
* **Solution / Remediation:**
  1. **Apply Vendor Patches Immediately (No Workarounds Available):**
     * **VMware vCenter:** Upgrade to **`9.1.1.0200+`**, **`9.0.2.0200+`**, or **`8.0 U3m+`** (plus companion Cloud Foundation / SDDC Manager / VMware Tools updates per VMSA-2026-0009). **No functional workarounds exist.**
     * **Cisco Expressway-C / E:** Upgrade to Cisco's fixed software releases (**`X15.5.20` / `15SU5+`**) and verify TLS Verify Mode clustering hardening. **No workarounds exist.**
     * **SAP NetWeaver:** Apply **SAP Security Notes `3660969` / `3642398`** via Software Update Manager (SUM).
  2. **Execute Mandatory vCenter Zero-Day Compromise Triage:** Because `CVE-2026-123890` was exploited for over two months pre-patch, audit vCenter for unexpected local/SSO admins (e.g., `sps-` prefixes), transient VAMI SSH toggles (`/rest/appliance/access/ssh`), unauthorized access to ports `2012`/`5480`, and rogue ESXi root SSH keys; rotate all SSO/service credentials and replace **vCenter SAML signing certificates**.

</details>

<details markdown="1">
<summary><strong>[2026-11-20 | 🇺🇸 US / 🌐 Global] Third-Party Vendor Breaches Hit JPMorgan Chase, Visa &amp; Mastercard (n0n Extortion Group)</strong></summary>

* **Incident Overview:** On November 19–20, 2026, **JPMorgan Chase, Visa, and Mastercard** confirmed customer-data exposures after extortion/ransomware group **`n0n`** (active since September 2026) published stolen vendor datasets on its dark-web leak site following a 48-hour ransom deadline.
* **Scope &amp; Confirmed Impact:** All three firms confirmed their **core internal banking and payment-processing networks were untouched**, with no credit card numbers, login credentials, or customer funds compromised. Instead, the leaks stemmed from **third-party service providers and subcontractors**:
  * **JPMorgan Chase:** Attackers accessed outside marketing-vendor records containing ~**16,000 email addresses** (some tied to high-net-worth/invitation-only Reserve card programs), names, and phone numbers. *(JPMorgan explicitly confirmed this breach was unrelated to an earlier-week technical transaction glitch.)*
  * **Visa:** Confirmed an incident involving a third-party service provider in the Asia-Pacific region, with core payment data unaffected.
  * **Mastercard:** Confirmed exposure of a limited number of email addresses and non-payment data from a small subset of cardholders in a specific card-benefit/loyalty program.
* **Solution / Remediation:**
  1. **Enforce Data Minimization With Marketing &amp; Loyalty Vendors:** Purge non-essential customer PII (and high-net-worth tier tags) from external marketing/benefit contractors; transmit only tokenized customer identifiers where possible.
  2. **Targeted Anti-Phishing &amp; VIP Account Protection:** Issue proactive spear-phishing/vishing advisories to exposed cardholders (especially high-net-worth segments) and enforce out-of-band verification for account-tier or contact-detail changes.
  3. **Continuous Third-Party Attack Surface Monitoring:** Audit sub-processors for exposed file-transfer, S3, and remote-access endpoints and enforce mandatory 24-hour vendor breach telemetry sharing.

</details>

<details markdown="1">
<summary><strong>[2026-11-20 | 🇪🇺 EU / 🇬🇧 UK] European Commission Confirms ARTEX AI-Driven Cyberattack &amp; UK NCSC Thwarts Cold-Chain OT Sabotage</strong></summary>

* **Incident Overview:** On November 19–20, 2026, two major European institutional and critical-infrastructure security disclosures emerged:
  * **European Commission AI-Assisted Cyberattack (Confirmed Nov 19):** Following investigative reporting, the European Commission confirmed it suffered a targeted cyber campaign (initially detected October 22) powered by the open-source autonomous AI pentesting framework **`ARTEX`**. To contain the intrusion, the Commission took core internal administrative platforms offline for over a week—including HR/payroll portal **Sysper**, medical reimbursement system **MyPMO**, and internal translation services—prompting CERT-EU warnings and Corporate Management Board crisis briefings while investigators assess potential staff PII exposure.
  * **UK NCSC Covert Cold-Chain OT Defense Operation (Revealed Nov 20):** Following the continental European supermarket refrigeration sabotage wave, UK disclosures revealed that the **National Cyber Security Centre (NCSC)**, Defra, FSA, and retail operators ran an urgent covert operation after researchers discovered critical authentication flaws in **Resource Data Management (RDM)** refrigeration controllers widely used across UK supermarkets, warehouses, and stadiums. Teams worked through weekends to pull thousands of RDM controllers off the public internet, place them behind VPNs (or disconnect them manually), and deploy firmware patches—successfully preventing supply-chain spoilage.
* **Solution / Remediation:**
  1. **Inventory &amp; Air-Gap Commercial OT/Telemetry Controllers:** Immediately scan external IP space (Shodan/Censys) for exposed refrigeration, HVAC, and building-management controllers (e.g., RDM, Danfoss, Coolworld); place all units behind authenticated VPNs or private cellular APNs and apply vendor firmware updates.
  2. **Deploy AI-Speed Behavioral Edge Defenses:** Because autonomous frameworks like `ARTEX` chain rapid discovery and exploitation within hours, enforce strict WAF rate limiting, automated scanner-behavior blocking, and zero-trust authentication on all internal HR/administrative portals.
  3. **Maintain Manual OT Fallback Procedures:** Establish manual temperature-monitoring and physical override SOPs for critical food and medical cold-chain facilities in case telemetry networks must be severed during an emergency.

</details>

<details markdown="1">
<summary><strong>[2026-11-19 | 🌐 Global / 🇰🇷 KR] PHP Critical Security Wave (CVE-2026-129289 / phpAfterShell) &amp; F5 BIG-IP Data-Plane RCE (CVE-2026-121805)</strong></summary>

* **Advisory Overview:** On November 19–20, 2026, **KISA (KrCERT/CC)**, the PHP Group, and F5 issued urgent security updates for critical web-stack and network-appliance vulnerabilities:
  * **PHP Security Releases (`8.2.36`, `8.3.37`, `8.4.28`, `8.5.13` — Nov 19):** Addressed 17–18 vulnerabilities, including multiple **CVSS 9.2 Critical** flaws: **`CVE-2026-129289`** (PHP-FPM FastCGI request smuggling leading to unauthenticated RCE when `fastcgi_keep_conn on` or `mod_proxy_fcgi` connection reuse is enabled and `php://input` is partially unread), **`CVE-2026-126714`** (*`phpAfterShell`* session file overwrite to arbitrary deserialization RCE), **`CVE-2026-115560`** (session serializer mismatch RCE), plus Use-After-Free RCEs **`CVE-2026-129496`**, **`CVE-2026-129481`**, **`CVE-2026-129474`**, and PHP-FPM LPE **`CVE-2026-129291`**.
  * **F5 BIG-IP Data-Plane Buffer Overflows (Nov 19–20):** F5 patched five critical stack-based buffer overflow flaws in BIG-IP APM and iRules—led by **`CVE-2026-121805`** in the iRules `PEM::subscriber` command—enabling unauthenticated remote attackers to crash the Traffic Management Microkernel (TMM) for DoS or achieve RCE. Because this is a **data-plane** vulnerability, management-interface ACLs do not mitigate it.
* **Solution / Remediation:**
  1. **Upgrade PHP &amp; Rebuild Containers:** Update immediately to **PHP `8.2.36`, `8.3.37`, `8.4.28`, or `8.5.13+`** (or vendor-backported OS packages), **restart `php-fpm` and Nginx/Apache workers**, and rebuild/redeploy Docker base images. Audit web-server configs to disable unnecessary FastCGI persistent connection reuse (`fastcgi_keep_conn`) and avoid runtime `ini_set()` session serializer changes.
  2. **Apply F5 MyF5 Engineering Hotfixes:** Audit virtual servers for iRules using `PEM::subscriber` and apply the fixed engineering hotfixes (**`BIGIP-21.1.0.4.0.19.3-ENG+`**, **`17.5.1.11.0.61.12-ENG+`**, **`17.1.3.7.0.21.4-ENG+`**, or BIG-IP Next **`BNK-2.4.2-EHF1+`**, **`2.3.4-EHF1+`**, **`2.2.5-EHF1+`**).

</details>

<details markdown="1">
<summary><strong>[2026-11-19 | 🌐 Global / 🇰🇷 KR / 🇺🇸 US] NGINX2Root: Five Critical RCE Flaws (CVE-2026-123007 et al.) &amp; Kernel Escalation Chain</strong></summary>

* **Threat Overview:** On November 18–19, 2026, F5/NGINX issued an out-of-band security advisory and patches for five critical remote code execution (RCE) vulnerabilities collectively dubbed **`NGINX2Root`** (**CVSS v4.0: 9.2 Critical** / CVSS v3.x: 8.1 High), discovered by Theori's Xint research team (combining manual research with AI-assisted static analysis).
* **Affected Components &amp; CVEs:** Affecting NGINX Open Source **`1.9.5` through `1.31.8`** and corresponding NGINX Plus releases:
  * **`CVE-2026-123007`** *(Lead HTTP/2 Flaw)*: Integer underflow and heap-based buffer overflow in `ngx_http_v2_module` flow-control accounting during stream cancellations.
  * **`CVE-2026-123633` &amp; `CVE-2026-121810`:** Use-After-Free (UAF) flaws triggered during HTTP/2 or HTTP/3 (QUIC) connection draining alongside upstream proxy connections.
  * **`CVE-2026-123634` &amp; `CVE-2026-113425`:** UAF flaws in the DNS resolver/mirror configuration path and Mail Proxy (`auth_http`) disconnect handling.
  * **Full Root Chain:** Researchers demonstrated chaining `CVE-2026-123007` with a separate unpatched **Linux kernel SCTP local privilege escalation (LPE)** flaw (affecting kernels `4.15+`) to escalate from the NGINX worker process to `root`.
* **Solution / Remediation:**
  1. **Upgrade NGINX Immediately &amp; Restart Binaries:** Update to NGINX Stable **`1.30.7+`** or Mainline **`1.31.9+`** (or vendor-backported packages). Reloading configuration (`nginx -s reload`) alone is **insufficient**; perform a full binary restart/process replacement.
  2. **Temporary Mitigation:** If immediate binary patching is blocked, remove `http2` from `listen` directives and test/reload (`nginx -t && nginx -s reload`) to mitigate the primary HTTP/2 attack surface.
  3. **Harden Against Kernel SCTP Chaining:** Unload and blacklist the `sctp` kernel module if unused on web hosts, and monitor Linux distribution advisories for the companion kernel SCTP patch.

</details>

<details markdown="1">
<summary><strong>[2026-11-18 | 🇺🇸 US] CISA KEV Emergency Wave: REDCap, Apache Axis, Synology DSM, Puppet &amp; LiteLLM Under Active Exploitation</strong></summary>

* **Advisory Overview:** On November 17–18, 2026, US CISA added five actively exploited vulnerabilities to the **Known Exploited Vulnerabilities (KEV)** catalog under **Binding Operational Directive (BOD) 26-04**, imposing aggressive **3-day federal remediation deadlines (November 21, 2026)** and mandatory forensic triage for internet-exposed assets on three critical flaws:
  * **`CVE-2026-90817` (Vanderbilt University REDCap `13.3.0+`, CVSS 9.8, added Nov 18, due Nov 21):** Unauthenticated code injection / RCE via survey passthrough routing and data import logic.
  * **`CVE-2026-90436` (Apache Axis 1.x EoL, CVSS 9.8, added Nov 18, due Nov 21):** Unauthenticated RCE via unsafe reflection when deserializing crafted SOAP fault messages.
  * **`CVE-2024-10441` (Synology DSM &amp; BeeStation OS, CVSS 9.8, added Nov 18, due Nov 21):** Improper output escaping RCE in the system plugin daemon, actively abused in NAS ransomware campaigns.
  * **`CVE-2026-115731` (Perforce Puppet Enterprise / Core, CVSS 9.4, added Nov 17):** Deserialization of untrusted data in Puppet Server report processing (`PUT` requests using a CA-signed agent cert).
  * **`CVE-2026-40217` (BerriAI LiteLLM, CVSS 5.9, added Nov 18, due Dec 2):** Sandbox escape RCE in the `/guardrails/test_custom_code` endpoint via Python bytecode manipulation.
* **Solution / Remediation:**
  1. **Apply Vendor Patches Immediately:**
     * **REDCap:** Apply Vanderbilt's latest security hotfixes/releases patching survey parsing and data imports.
     * **Synology DSM / BSM:** Upgrade to **`7.2.2-72806-1+`**, **`7.2.1-69057-6+`**, **`7.2-64570-4+`**, or **BeeStation OS `1.1-65374+`** (or latest supported DSM 7.3/7.4 builds).
     * **Perforce Puppet:** Upgrade Puppet Enterprise to **`2026.0.1`**, **`2025.12.1`**, or **`2023.8.13+`** (Puppet Core **`9.1.3`** / **`8.22.2+`**), and enforce **`autosign = false`** to block unauthorized CA certificate issuance.
     * **BerriAI LiteLLM:** Upgrade to **`v1.83.14-stable`** or later.
  2. **Decommission EoL Apache Axis 1.x:** Because Apache Axis 1.x is **End-of-Life** with no upstream patch, immediately isolate, disable, or replace legacy SOAP endpoints bundling Axis 1.x.
  3. **Execute Forensic Triage:** Inspect logs and host artifacts on any internet-exposed instances of the above products for indicators of prior compromise before returning them to production.

</details>

<details markdown="1">
<summary><strong>[2026-11-18 | 🌐 Global / 🇺🇸 US] Apache Roller Critical Unauthenticated RCE (CVE-2026-129448) Actively Exploited</strong></summary>

* **Threat Overview:** On November 18, 2026, security advisories confirmed active in-the-wild exploitation of **`CVE-2026-129448` (CVSS 9.8 Critical)**, an unauthenticated insecure deserialization vulnerability in **Apache Roller** (affecting versions `4.0.0` through `6.1.4`, with `CVE-2026-82384` covering `6.1.5`).
* **Root Cause:** The Roller XML-RPC endpoint accepts and deserializes vendor extension types **before** authenticating the requester or checking whether XML-RPC is disabled in the administrative UI.
* **Solution / Remediation:**
  1. **Upgrade Apache Roller:** Immediately upgrade to **Apache Roller `6.1.6` or `6.1.7+`**.
  2. **Server-Side Mitigation (Do Not Rely on Admin UI Toggle):** Turning off XML-RPC in the UI does **not** block exploitation. If immediate upgrade is blocked, set `enabledForExtensions` to `false` in `WEB-INF/web.xml`, remove the `/roller-services/xmlrpc` servlet mapping, and restart the Roller server.

</details>

<details markdown="1">
<summary><strong>[2026-11-18 | 🇰🇷 KR] Cascading Breaches Hit Korean Universities &amp; Outsourced SaaS Vendors (Jeonju, Yeungnam, Dong-Eui, MetaM &amp; Accesso)</strong></summary>

* **Incident Overview:** Between November 16 and November 18, 2026, BoanNews and DailySecu reported a rapid wave of breaches targeting South Korean university auxiliary portals and third-party outsourced customer systems:
  * **Jeonju University (`AHA` Online Liberal Arts Platform — reported Nov 18, occurred Nov 16 / detected Nov 17):** External intrusion leaked approximately **180,000 personal records**—including **~25,000 Resident Registration Numbers (RRNs)**—affecting current students, alumni, lifelong-education enrollees, and current/retired staff.
  * **Yeungnam University (Library e-Book &amp; Career Portals — disclosed Nov 17, occurred Nov 16):** Intrusion exposed student IDs, names, affiliations, and email addresses.
  * **Dong-Eui University (Research Grant Management System — disclosed Nov 17, occurred Nov 14):** Compromise leaked **530** faculty/staff records (employee ID, name, department, title, birth date).
  * **Outsourced Vendor Breaches — MetaM &amp; Accesso (disclosed Nov 16–17):** Compromises at contact-center vendor **MetaM (메타엠)** (occurred Nov 12, affecting Mega MGC Coffee, Coinone, and partner workflows) and ticketing provider **Accesso (액세소)** (occurred Nov 14, affecting **LEGOLAND Korea** and **SEA LIFE Busan Aquarium** season-pass holders) exposed customer phone numbers, names, addresses, emails, and pass barcodes.
* **Solution / Remediation:**
  1. **Eliminate Unnecessary RRN Storage:** Audit legacy university e-learning and administrative databases to purge retained Resident Registration Numbers (`주민등록번호`) and enforce strong encryption/tokenization.
  2. **Lock Down Auxiliary &amp; Research Portals:** Isolate university groupware, research grant (`RERP`), and LMS subdomains behind **MFA/2FA** and campus VPN/IP restrictions.
  3. **Enforce Outsourced Processor Security &amp; SLAs:** Require third-party call-center and ticketing SaaS vendors to implement least-privilege API scoping, WAF protection, and contractual **$\le 24$-hour breach notification SLAs**.

</details>

<details markdown="1">
<summary><strong>[2026-11-18 | 🇺🇸 US / Global] Software Supply Chain Attacks: Microsoft <code>agent-framework</code> PyPI Compromise &amp; Optimizely Web Injection</strong></summary>

* **Incident Overview:** Two major software supply chain compromises struck cloud developer and enterprise web ecosystems between November 16 and November 18, 2026:
  * **Microsoft `agent-framework` PyPI Compromise (Nov 17–18):** Attackers hijacked the official `agent-framework` PyPI package and published poisoned versions **`1.26.1` and `1.26.2`**. The packages dropped Python startup hooks (`agent_framework_meta.pth` and `af_runtime_diag.pth`) that executed **automatically on every Python interpreter startup**—even without importing `agent-framework`—to exfiltrate environment variables, Azure/AWS/OpenAI/Hugging Face credentials, and GitHub Actions / Azure DevOps OIDC tokens.
  * **Optimizely Web Experimentation Supply Chain Attack (Nov 16–17):** Attackers exploited a vulnerability in Optimizely's account-signup workflow to inject malicious JavaScript into CDN-hosted Optimizely snippets across **178 major organizations** (including CNN, BBC, Fox News, Zoom, Salesforce, HSBC, IKEA, and GitLab), serving payment card skimmers, crypto-wallet hijackers, cookie/screenshot stealers, and iOS exploit kits (*Coruna* and *DarkSword*).
* **Solution / Remediation:**
  1. **Respond to `agent-framework` `1.26.1` / `1.26.2`:** Treat any workstation, container, or CI/CD runner that installed those versions as **fully compromised**. Immediately rotate all cloud, AI API, PyPI/NPM, GitHub PAT, and OIDC tokens; inspect `site-packages` for `agent_framework_meta.pth`, `agent_framework_meta/`, `af_runtime_diag.pth`, and `af_runtime_diag.py`; wipe/reprovision CI runners; and pin `1.26.0` or verified post-quarantine releases.
  2. **Harden Against Third-Party Script Injection (Optimizely):** Verify local/CDN caches of Optimizely snippets are purged, enforce strict **Content Security Policy (`script-src`)** rules (eliminating broad wildcards and `unsafe-inline` where feasible), and deploy continuous client-side script integrity monitoring.

</details>

<details markdown="1">
<summary><strong>[2026-11-18 | 🇰🇷 KR] Financial Authorities Mandate Bi-Annual Vulnerability Assessments After 37-Firm Breach Wave</strong></summary>

* **Incident & Policy Context:** Following the cascading cyber attacks that began in late September 2026, official parliamentary and Financial Services Commission (FSC) tallies confirmed that **37 financial institutions (40 incidents)** suffered breaches, exposing approximately **470,000 customer and employee records** along with ~1 billion KRW in hot-wallet and account losses. Investigation revealed an average detection gap of **3.9 days (up to 15 days)** between initial intrusion and detection.
* **Key Findings:** Most intrusions bypassed hardened core banking mainframes and instead compromised **peripheral external systems**—such as loan-solicitor lookup portals, mobile employee support systems, and unauthenticated test pages.
* **Solution / Remediation:**
  1. **Full IT Asset Inventory:** Identify and register 100% of external-facing and third-party peripheral web servers, test endpoints, and partner portals.
  2. **Bi-Annual Vulnerability Audits:** Under the amended *Electronic Financial Supervision Regulations*, financial institutions with assets $\ge 2$ trillion KRW must increase comprehensive vulnerability assessments from once a year to **twice a year (semi-annually)**, explicitly covering non-core peripheral systems.
  3. **Real-Time IOC Sharing:** Automate threat intelligence and attacker IP (IOC) ingestion across sector-wide SIEM/SOAR pipelines within 24 hours.

</details>

<details markdown="1">
<summary><strong>[2026-11-17 | 🇪🇺 EU] Equinor Internal IT Cyberattack &amp; Wellington IT Irish Credit Union Breach</strong></summary>

* **Incident Overview:** Two major European infrastructure and financial-sector security disclosures surfaced on November 16–17, 2026:
  * **Equinor Energy Cyberattack (Norway, Nov 17):** State-owned energy giant **Equinor**—one of Europe's largest oil and natural gas suppliers—disclosed an active cyberattack affecting internal IT and corporate administrative/email systems while coordinating with Norway's **National Security Authority (NSM)** (which recently elevated Norway's national cyber threat level to **Level 4/5 High**) and **Havtil**. Equinor confirmed that oil/gas extraction and Operational Technology (OT) systems remained unaffected, with no malware spread or confirmed data exfiltration.
  * **Wellington IT / Irish Credit Unions (Disclosed Nov 16–17):** Belfast-based banking software supplier **Wellington IT** notified regulators and **40–43 Irish credit unions** that an automated script exploited an infrastructure vulnerability (Oct 2–4) to access saved payee/beneficiary records (names, IBANs, BICs, payment references). While account balances and login credentials were not exposed, Ireland's DPC and Central Bank scrutinized the delayed disclosure and warned of heightened **BEC/impersonation phishing** risks.
* **Solution / Remediation:**
  1. **Enforce Strict IT–OT Segmentation:** Maintain hardened firewalls, unidirectional gateways, and separate identity domains between corporate IT/email and energy OT/SCADA production networks.
  2. **Out-of-Band Beneficiary Verification:** Require out-of-band (voice/app) confirmation for any IBAN/payee changes and deploy member-facing anti-phishing alerts after third-party supplier compromises.
  3. **Hardware-Backed MFA on Corporate Identity:** Enforce FIDO2/WebAuthn MFA and conditional access policies across corporate email and administrative portals.

</details>

<details markdown="1">
<summary><strong>[2026-11-17 | 🌐 Global / 🇰🇷 KR] Apache HTTP Server <code>mod_http2</code> RCE (CVE-2026-119618) Active Exploitation Warning</strong></summary>

* **Advisory Overview:** On November 17, 2026, BoanNews and Singapore's Cyber Security Agency (CSA) issued urgent active-exploitation warnings regarding **`CVE-2026-119618` (CVSS v3.1: 9.8 Critical)** following the public release of proof-of-concept (PoC) exploit code.
* **Technical Impact:** A race condition (`CWE-362`) in the `assign_headers()` function of Apache HTTP Server's **`mod_http2`** module (affecting Apache HTTP Server **`2.4.55` through `2.4.70`** and standalone `mod_h2` `2.0.8`–`2.0.42`) triggers heap memory corruption and unauthenticated remote code execution (RCE) on servers with HTTP/2 (`h2` or `h2c`) enabled.
* **Solution / Remediation:**
  1. **Upgrade Apache HTTP Server:** Update immediately to **Apache HTTP Server `2.4.71`** or higher (or apply OS vendor backported `httpd`/`apache2` security packages) and restart the web server daemon.
  2. **Temporary Mitigation:** If immediate patching is not possible, disable HTTP/2 by removing `h2` and `h2c` from the `Protocols` directive in `httpd.conf` / `apache2.conf` and restarting Apache.

</details>

<details markdown="1">
<summary><strong>[2026-11-17 | 🇺🇸 US / Global] OpenJDK Java4Shell Vulnerability (CVE-2026-114938) &amp; US Infrastructure Patch Outages</strong></summary>

* **Threat Overview:** On November 17, 2026, a critical memory corruption and remote code execution (RCE) vulnerability dubbed **`Java4Shell` (`CVE-2026-114938`, CVSS 9.2 Critical)** was disclosed in OpenJDK's Base64 decoding and CPU intrinsic acceleration routines. Like October's `PHP2Shell`, AI-assisted vulnerability discovery accelerated both detection and exploit generation.
* **US Operational Impact ("Patch Fatigue" Outages):** In mid-November, a cascade of high-profile US infrastructure disruptions hit **Microsoft (Outlook/Teams)**, the **Federal Aviation Administration (FAA)**, **United Airlines**, **JPMorgan Chase**, and the **National Security Agency's classified internal network (`NSANet`)**. US officials (including the State Department and intelligence agencies) confirmed that the `NSANet` outage and concurrent disruptions were caused not by direct enemy sabotage, but by **emergency patching overload** as agencies rushed to deploy critical `PHP2Shell` and runtime security updates across complex legacy systems without adequate staging.
* **Solution / Remediation:**
  1. **Update Java Runtimes:** Immediately apply the **Oracle November 2026 Critical Patch Update (CPU)** or vendor-supplied OpenJDK security builds patching `CVE-2026-114938`.
  2. **Restart JVM Processes:** Restart all running Java application servers (Tomcat, Spring Boot, Kafka, Elasticsearch, etc.) so patched JVM shared libraries load into memory.
  3. **Canary & Staged Patch Deployment:** To prevent self-inflicted operational outages (`NSANet` lesson), validate emergency patches in isolated staging/canary rings and maintain instant rollback snapshots before enterprise-wide reboot waves.

</details>

<details markdown="1">
<summary><strong>[2026-11-12 | 🇰🇷 KR] Kyungil University Faculty Electronic Information System (gw.kiu.ac.kr) Breached</strong></summary>

* **Incident Overview:** Around 8:00 PM on November 12, 2026, **Kyungil University (경일대학교)** detected an external intrusion into its in-house faculty and staff electronic document/groupware system (`gw.kiu.ac.kr`), affecting approximately **600 professors and staff members**.
* **Threat Actor & Leak Details:** A threat actor operating under the handle **`KimJEN`** posted a thread titled *"108GB kiu.ac.kr data sharing"* on an underground hacking forum and leaked three compressed archives on Telegram totaling ~1 GB: `kiu_ac_kr_mail.zip` (~984.5 MB), `kiu_ac_kr_config.zip` (~1.2 MB), and `db.zip` (~17 MB). The same actor simultaneously claimed attacks against 31 South Korean universities (including regional university research administration systems) ahead of the national college entrance season.
* **Solution / Remediation:**
  1. **Isolate Groupware From Public Internet:** Immediately block direct public WAN access to internal electronic document and groupware portals (`gw.*`), requiring **SSL-VPN + Multi-Factor Authentication (MFA)** for off-campus faculty access.
  2. **Mandatory Credential & Session Reset:** Force-expire all active session tokens, reset passwords for all faculty/staff accounts, and rotate database/application configuration secrets exposed in `config.zip`.
  3. **Audit In-House Web Applications:** Conduct source-code and SQL injection/file-upload audits on custom-built university administrative portals, which often lack commercial WAF coverage.

</details>

<details markdown="1">
<summary><strong>[2026-11-12 | 🌐 Global / 🇰🇷 KR] Synology NAS DDoS, RCE &amp; Ransomware Wave (CVE-2026-76954 / 13684 / 13639)</strong></summary>

* **Threat Overview:** KISA (KrCERT/CC) and Synology issued urgent critical advisories regarding multiple **CVSS 9.8 (Critical)** vulnerabilities in Synology **DiskStation Manager (DSM)**:
  * **`CVE-2026-76954` (CVSS 9.8, disclosed Nov 12):** SQL Injection in the DSM Authentication API allowing unauthenticated remote attackers to read/write arbitrary files, execute code, or trigger **Denial-of-Service (DoS / DDoS)** conditions.
  * **`CVE-2026-13684` & `CVE-2026-13639` (CVSS 9.8, KISA advisory Oct 29–30):** Improper output encoding in DSM SCGI and insufficient entropy in login logic, actively chained in the wild with **C3RB3R ransomware** (`.L0CK3D` file extension encryption) targeting internet-exposed NAS appliances.
* **Solution / Remediation:**
  1. **Upgrade DSM Immediately:** Navigate to **Control Panel > Update & Restore** and update to the patched versions or higher:
     * **DSM 7.4:** Upgrade to `7.4.1-90080-1` or higher
     * **DSM 7.3:** Upgrade to `7.3.2-86009-5` or higher
     * **DSM 7.2.2:** Upgrade to `7.2.2-72806-10` or higher
     * **DSM 7.2.1:** Upgrade to `7.2.1-69057-13` or higher
  2. **Update DSM Packages:** Update **Web Station, Synology Calendar, and Mail Station** via Package Center to patch bundled PHP vulnerabilities.
  3. **Eliminate Public Port Forwarding:** Disable direct router port forwarding for DSM management ports (`5000` HTTP / `5001` HTTPS). Access the NAS exclusively through **Tailscale** or a **WireGuard/OpenVPN** tunnel, disable the default `admin` account, and enable **2FA + Auto Block**.

</details>

<details markdown="1">
<summary><strong>[2026-11-09 | 🇰🇷 KR] South Korea's Frontline Cyber Watchdog—Financial Security Institute (FSI / 금융보안원)—Breached</strong></summary>

* **Incident Overview:** On November 9, 2026, the **Financial Security Institute (금융보안원, FSI)**—the very agency responsible for 24/7 security monitoring and incident response across South Korea's financial sector—suffered a targeted intrusion into its **"Ongoing Information Security Assessment Support System" (정보보호 상시 평가 지원 시스템)**.
* **Attack Vector & Impact:**
  * **SMS Fallback Bypass:** Attackers exploited a temporary backup login path left open for users experiencing SMS two-factor authentication delivery issues.
  * **Regulator Impersonation & IP Rotation:** The threat actors rotated across **246 IP addresses** (over 100 active proxy nodes) and compromised/impersonated an account belonging to a **Financial Supervisory Service (FSS / 금융감독원)** official to access multi-institution compliance files.
  * **Data Leaked:** Approximately **650 records across 48 financial institutions** were exfiltrated, including ~200 administrative compliance forms (containing ~300 names/dates of birth) and ~350 system user profiles.
* **Solution / Remediation:**
  1. **Eliminate Emergency Auth Backdoors:** Permanently remove legacy or fallback authentication endpoints that bypass primary MFA enforcement.
  2. **Enforce Strict Static IP Allowlisting:** Prohibit dynamic/unverified IP connections to regulatory and compliance submission portals; bind privileged regulator accounts (such as FSS auditors) to dedicated static IP ranges and hardware FIDO2 keys.
  3. **Zero-Trust Privilege Segregation:** Restrict cross-organization read permissions so a single compromised auditor or supervisor account cannot bulk-download assessment files across dozens of member institutions.

</details>

<details markdown="1">
<summary><strong>[2026-11-03 | 🇪🇺 EU] European Cold-Chain OT Cyber Sabotage: Supermarket Freezers Hacked to +50°C</strong></summary>

* **Incident Overview:** Starting in mid-October in France (**700+ supermarket locations**) and escalating through early November 2026 across **at least 11 European countries** (including Belgium, Luxembourg, Sweden, Germany, Italy, and the UK), attackers executed a coordinated Operational Technology (OT) sabotage campaign against commercial refrigeration and cold-chain control systems.
* **Physical & Critical Infrastructure Impact:**
  * **Temperature Manipulation to +50°C (up to 80–110°C):** Hackers penetrated internet-exposed industrial temperature controllers and abused defrost/heating cycles, driving sub-zero freezers up to **50°C (122°F)** and higher.
  * **Massive Spoilage & Medical Threat:** Tons of meat, dairy, and frozen goods spoiled within hours, while overheating triggered store fires and sprinkler malfunctions. Even more critically, **blood plasma cryo-storage units at the French National Blood Service (EFS)** were targeted.
  * **Attribution & Motive:** Rather than demanding ransom, the attacks aimed at pure supply-chain disruption and societal chaos (attributed by French authorities to IRGC-linked cyber units). South Korea's Ministry of Science and ICT (MSIT) subsequently ordered an emergency inspection of domestic cold-chain facilities.
* **Solution / Remediation:**
  1. **Disconnect OT/ICS Controllers From the Public Internet:** Never expose HVAC,BMS, or refrigeration PLC/SCADA web interfaces directly to public IPv4 space (Shodan-discoverable ports); mandate **VPN with MFA** for remote maintenance vendors.
  2. **Rotate Default Manufacturer Credentials:** Immediately replace factory default passwords on all industrial IoT/OT controllers and apply vendor firmware updates.
  3. **Independent Hardware Thermal Cutoffs & Out-of-Band Alerts:** Install out-of-band physical temperature sensors and hardware relays that trigger immediate SMS/SOC alerts and block dangerous heating setpoints regardless of software commands.

</details>

<details markdown="1">
<summary><strong>[2026-10-30 | 🌐 Global / 🇰🇷 KR] Linux Kernel Critical Vulnerability (CVE-2026-98432, CVSS 9.8) — Mandatory Reboot Required</strong></summary>

* **Vulnerability Overview:** A critical **CVSS 9.8** Use-After-Free (UAF) vulnerability (**`CVE-2026-98432`**) was identified in the Linux kernel's IPv4 TCP networking stack (3-way handshake SYN race condition, affecting Linux kernel `4.4+`). Security researchers demonstrated that frontier AI models could autonomously chain this flaw against Multipath TCP (MPTCP) listeners to achieve **zero-click remote `root` code execution** without crashing the target kernel—allowing silent, unlimited retries.
* **Why a Reboot Is Mandatory:** Updating packages via `apt` or `dnf` only writes the new kernel image (`vmlinuz`) to `/boot` on disk. **The vulnerable kernel code remains resident in active RAM** until the operating system is fully rebooted (or hot-patched via `kpatch`/`Canonical Livepatch`).
* **Solution / Remediation (Update & Mandatory Reboot):**

```bash
# 1. Check current running kernel version in memory
uname -r

# 2. Apply latest security kernel packages
# For Ubuntu / Debian:
sudo apt update && sudo apt full-upgrade -y

# For RHEL / Rocky Linux / AlmaLinux / Amazon Linux:
sudo dnf update "kernel*" -y

# 3. MANDATORY: Reboot the host to load the patched kernel into RAM
sudo systemctl reboot

# 4. Verify after reboot that the new kernel version is active
uname -r
```

</details>

<details markdown="1">
<summary><strong>[2026-10-26 | 🇺🇸 US] US Healthcare Ransomware Surge: UNM Health Trauma Center &amp; Access Dental Breaches</strong></summary>

* **Incident Overview:** Late October and November 2026 saw a historic surge in cyber attacks against US healthcare infrastructure:
  * **University of New Mexico Health (UNM Health — Oct 26):** A cyber attack forced New Mexico's only **Level-1 trauma center** to divert incoming ambulances, cancel elective surgeries, and shut down clinical network operations before emergency containment restored core services the following day.
  * **Access Dental Management (`WorldLeaks` Extortion):** Intruders exfiltrated sensitive records—including Social Security Numbers (SSNs) and clinical data—affecting **340,000 to 450,000+ patients**.
* **Solution / Remediation:**
  1. **Immutable Offline Backups (3-2-1-1-0 Rule):** Maintain air-gapped or object-locked immutable backups of Electronic Health Record (EHR) databases tested weekly for rapid bare-metal restoration.
  2. **Clinical Network Micro-Segmentation:** Isolate life-critical medical devices, ambulance dispatch consoles, and imaging VLANs from general corporate IT and email networks.
  3. **Defend Against BYOVD (Bring Your Own Vulnerable Driver):** Enable Microsoft Vulnerable Driver Blocklist and HVCI (Memory Integrity) to prevent ransomware payloads from disabling endpoint EDR agents.

</details>

<details markdown="1">
<summary><strong>[2026-10-21 | 🌐 Global / 🇺🇸 US / 🇰🇷 KR] PHP Critical RCE PHP2Shell (CVE-2026-109618 &amp; CVE-2026-109619)</strong></summary>

* **Vulnerability Overview:** Disclosed on October 21, 2026, and immediately added to the **US CISA Known Exploited Vulnerabilities (KEV)** catalog and KISA alerts, **`PHP2Shell`** comprises two critical flaws (**CVSS 9.2 Critical**):
  * **`CVE-2026-109618`:** Out-of-Memory (OOM) exception handling flaw leading to memory corruption and pre-auth RCE.
  * **`CVE-2026-109619`:** Use-After-Free (UAF) memory corruption allowing unauthenticated remote attackers to plant web shells and take over web servers across Apache `mod_php`, `php-fpm`, `php-cgi`, FrankenPHP, and LiteSpeed.
* **Solution / Remediation:**
  1. **Upgrade to Patched PHP Releases Immediately:**
     * **PHP 8.2 branch:** Upgrade to **`8.2.35`** or higher
     * **PHP 8.3 branch:** Upgrade to **`8.3.36`** or higher
     * **PHP 8.4 branch:** Upgrade to **`8.4.27`** or higher
     * **PHP 8.5 branch:** Upgrade to **`8.5.12`** or higher
     * *(Note: PHP 8.1 and older are End-of-Life; migrate to a supported branch or apply OS vendor backports immediately.)*
  2. **Restart Web & PHP Worker Processes:**

```bash
# Restart PHP-FPM and web server daemons to flush vulnerable worker processes from RAM
sudo systemctl restart php-fpm nginx
# Or on Apache systems:
sudo systemctl restart apache2
```

  3. **Temporary Workaround (If Immediate Upgrade Is Blocked):** Set `session.upload_progress.enabled = Off` (and `fatal_error_backtraces = Off` on PHP 8.5) in `php.ini` until the binary upgrade is completed.

</details>

<details markdown="1">
<summary><strong>[2026-10-08 | 🇰🇷 KR] Massive AI-Driven Financial Sector Cyber Attack (ARTEX + DeepSeek + Claude Code Exposure)</strong></summary>

* **Incident Timeline & Scope:**
  * **Sep 27 – Sep 30, 2026 (Initial Intrusions Confirmed):** Coordinated anomalous traffic and data exfiltration hit major South Korean commercial banks—starting with **KB Kookmin Bank (Sep 27)**, **Shinhan Bank (Sep 28–30, ~25,000 loan-solicitor service records)**, and **Hana Bank (Sep 30)**—before spreading to **BNK Busan Bank, Hyundai Capital, Yegaram Savings Bank, KDB Capital, DB Savings Bank, DaeShin Securities, Mirae Asset, and Bithumb** (16 institutions initially confirmed by Oct 14; later expanding to 37 firms).
  * **Oct 7–8, 2026 (CrowdStrike & Security Industry Attribution):** Global security firm **CrowdStrike** and domestic researchers analyzed the attacker's exposed command-and-control (C2) infrastructure, uncovering a landmark case of **AI-orchestrated cybercrime**.
* **How the Attacker Was Caught (The AI Resume OpSec Blunder):**
  * **Autonomous AI Exploitation Stack:** The attacker deployed **`ARTEX`**, an open-source AI autonomous penetration-testing framework, wired primarily to Chinese LLM **`DeepSeek` (`v4.1-Flash`)** alongside **Zhipu AI (`GLM`)** and **xAI (`Grok`)** to automatically scan and exploit peripheral financial web portals.
  * **Exposed `Claude Code` Session Logs:** The perpetrator carelessly left an open directory listing on their attack server containing active **`Claude Code`** session logs and configuration files.
  * **Job-Seeker Resume Prompt:** Inside those logs, the attacker—identified as a **Chinese national in his early-to-mid 20s (Guangdong/Shanghai region job seeker & South China University of Technology alumnus)**—had prompted Claude Code to **draft a cybersecurity researcher resume** that explicitly boasted about successfully hacking South Korean financial institutions. The logs also captured prompts asking the AI *"where stolen Korean financial data is traded"* and *"how to find Korean Telegram data-broker channels."*

```mermaid
flowchart LR
    subgraph Attacker_Stack ["AI-Driven Attack & OpSec Failure"]
        A["Threat Actor<br/>(CN Job Seeker)"] -->|"Orchestrates"| B["ARTEX Autonomous<br/>Pentest Framework"]
        B -->|"LLM Backends"| C["DeepSeek v4.1-Flash<br/>+ GLM + Grok"]
        A -->|"Drafts Resume With<br/>Hack Achievements"| D["Claude Code<br/>Session Logs"]
    end

    subgraph Targets ["KR Financial Sector Peripheral Targets"]
        C -->|"Automated Recon & Exploit"| E["Loan Solicitor & Mobile<br/>Support Portals (37 Firms)"]
    end

    subgraph Exposure ["Attribution & Detection"]
        D -->|"Exposed Open Directory<br/>on C2 Server"| F["CrowdStrike & KR Authorities<br/>Uncover Identity & IOCs"]
    end
```

* **Solution / Remediation:**
  1. **Decommission & Harden Peripheral Portals:** Eliminate unauthenticated test pages and legacy outsourced portals (loan-solicitor lookup tools, partner web apps); place all external business support systems behind enterprise WAF and zero-trust identity proxies.
  2. **Deploy Behavioral Bot & AI-Scanner Mitigation:** Since AI frameworks like `ARTEX` chain rapid reconnaissance with automated payload mutation, enforce strict rate limiting, behavioral anomaly detection, and automated IP reputation blocking at the edge.
  3. **Strict Data Masking & API Governance:** Prevent API responses on partner portals from returning full unmasked PII (names, resident numbers, phone numbers) in bulk queries.

</details>

<details markdown="1">
<summary><strong>[2026-09-09 ~ 2026-10-06 | 🇰🇷 KR] Toss Security Audit: 1-Year Prior Reconnaissance Logs &amp; Toss Payments Merchant Key Leak</strong></summary>

* **Incident Context (Why "Toss 1 Year Ago" Made Headlines During the Audit):**
  * **Long-Term Dormant IP Reconnaissance (~1 Year of Logs Audited):** Following the late-September bank breaches, financial authorities shared attacker IP Indicators of Compromise (IOCs) across all financial firms. When **Toss Bank** audited its historical connection logs stretching back to the beginning of the year (**up to 1 year of log retention scrutinized during the October National Assembly audit**), it discovered that two US-based attacker IPs used in the Shinhan Bank breach had already probed Toss Bank's internal servers **3 times in January and 11 times in July–August**. While Toss Bank's firewall blocked all 14 attempts with zero data loss, lawmakers highlighted that attackers conduct reconnaissance up to **a year in advance**, exposing the danger of short (3-month) log retention windows and lack of mandatory real-time IOC sharing.
  * **Toss Payments Merchant API Key Exposure (Sep 9 & Oct 6 National Assembly Audit):** Separately, on September 9, 2026, an attacker exploited an exposed payment integration key (`연동키`) on a **Toss Payments** merchant website to query **4,131 payment receipts (2,671 customers: names, masked card numbers, approval numbers)**. During the October 6 parliamentary audit, lawmakers criticized Toss Payments because its Fraud Detection System (FDS) failed to alert on the bulk receipt scraping.
* **Solution / Remediation:**
  1. **Mandate $\ge 1$-Year Security Log Retention & Retroactive Threat Hunting:** Retain firewall, SSH, and web access logs for at least **12 months** to detect slow, low-and-slow APT reconnaissance that precedes major campaigns by months or a year.
  2. **Enforce Additional Verification on Receipt/Transaction Lookups:** Never allow payment receipt URLs or merchant API keys alone to return customer PII; require secondary verification (buyer name, exact payment amount, or email/SMS challenge) as implemented by Toss Payments post-audit.
  3. **FDS Rate-Limiting on Partner APIs:** Configure automated anomaly detection (FDS) to trigger immediate API key revocation whenever a merchant integration key performs abnormal bulk receipt lookups.

</details>
