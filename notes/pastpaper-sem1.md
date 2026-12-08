# Past Paper — Semester 1, 2025/2026 (Fully Answered)

CCSB5223 Computer Forensics · Final Examination · December 2025 · 100 marks · 2h30m

> Try each question yourself first (cover the answer), then check. The reasoning matters more than the letter — that's what you reproduce in the real exam.

## Section A: Multiple Choice (15 × 2 marks = 30 marks)

**1. Which step in the digital forensics process ensures that evidence remains unaltered throughout the investigation?**
**Answer: A — Preservation.** Preservation is the phase dedicated to keeping evidence in its original state once it has been identified, through physical/digital safeguarding (write blockers, secure storage, hashing). <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**2. Before collecting evidence from a suspect's device, what must a digital investigator confirm?**
**Answer: B — Legal authorisation or warrant is obtained.** Without lawful authority, any evidence collected risks being ruled inadmissible regardless of its technical quality. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**3. Why is documentation essential during a digital forensics investigation?**
**Answer: B — It supports evidence admissibility in court.** Documentation (chain of custody, procedures followed, tools used) is what allows a court to trust that evidence wasn't tampered with. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**4. Which of the following actions would violate standard forensic procedure?**
**Answer: B — Performing analysis directly on the original evidence media.**
- Analysis must always be done on a verified forensic copy; the original is preserved untouched.
- A, C, and D are all correct practice. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**5. Which forensic tool is MOST suitable for recovering deleted files from a hard drive?**
**Answer: B — Autopsy.**
- It's a disk/file-system examination platform (built on The Sleuth Kit) designed for recovering deleted files and file-system artefacts.
- Cain & Abel (password cracking) and Nmap (network scanning) are unrelated to disk recovery. <a class="ch-link ch-link--mini" href="#/chapter/ch02-34" title="Chapter 5: Policies, Ethics & Tools">📖 Ch 5</a>

**6. In mobile device forensics, what is the primary reason to place the device in airplane mode?**
**Answer: C — To prevent remote wiping or data alteration.** Isolating the device from cellular/Wi-Fi stops a remote-wipe command or sync from altering evidence. <a class="ch-link ch-link--mini" href="#/chapter/ch02-2" title="Chapter 4: Digital Evidence">📖 Ch 4</a>

**7. During memory analysis, which tool allows investigators to extract running processes from a RAM image?**
**Answer: B — Volatility.** Purpose-built memory-forensics framework for parsing process lists, network state, and more from a RAM dump. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**8. You are tasked with verifying the integrity of an evidence image file. Which tool and method should you use?**
**Answer: B — Hash verification using MD5/SHA1 in FTK Imager.** Matching hash values before/after imaging proves the copy is identical to the original. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**9. Which network analysis tool can capture and inspect packets for signs of suspicious activity?**
**Answer: A — Wireshark.** Purpose-built packet capture/inspection tool. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**10. When examining a USB drive, which tool provides file system metadata such as creation and modification times?**
**Answer: C — Autopsy.** Disk/file-system examiner that reads file-system metadata directly. <a class="ch-link ch-link--mini" href="#/chapter/ch02-34" title="Chapter 5: Policies, Ethics & Tools">📖 Ch 5</a>

**11. When presenting digital evidence in court, which of the following is MOST important?**
**Answer: B — Ensuring the evidence chain of custody is properly maintained.** Without an intact chain of custody, evidence can be challenged and excluded no matter how good the technical analysis is. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**12. A forensic examiner discovers personal files unrelated to the case during analysis. What is the ethical action?**
**Answer: C — Exclude and document their discovery without exposing private content.** You don't report irrelevant private material in detail, but you must still note that it was encountered — never delete it or share it. <a class="ch-link ch-link--mini" href="#/chapter/ch02-34" title="Chapter 5: Policies, Ethics & Tools">📖 Ch 5</a>

**13. Which of the following BEST describes forensic readiness in an organisation?**
**Answer: A — Preparing systems to detect and collect digital evidence legally and efficiently.** Forensic readiness is about being *prepared before an incident happens*, not about storage capacity or antivirus alone. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**14. During network monitoring, you detect suspicious traffic from an employee's workstation. What should be your first step?**
**Answer: B — Capture relevant logs and escalate through proper investigation channels.** Preserve evidence first and follow proper process — never publicly accuse, mass-disconnect, or announce on social media. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**15. Which principle ensures that forensic evidence is collected and handled without altering its original state?**
**Answer: B — Integrity principle.**
- This is the *principle* (the "why"); chain of custody (A) is the *documentation trail* that proves integrity was maintained.
- The question asks specifically about the principle itself, so don't confuse the two in your own answers. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

## Section B: Structured Questions (50 marks)

### Question 1 — Mobile Device Forensics (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch07">📖 Related: Ch 10 — Various Internet Forensics</a></div>

**(a) Explain THREE (3) types of data crucial to collect on a mobile device. [6 marks — 2 marks each]**
1. **Communication records** (call logs, SMS/MMS, messaging-app chats such as WhatsApp/Telegram) — reconstructs who the suspect communicated with and when.
2. **Application artefacts** (installed app data/cache, chat-app databases, app usage logs) — reveals activity within apps that may not be visible elsewhere (e.g. deleted-message remnants, login tokens).
3. **Location/GPS data** (geotagged photos, location history, Wi-Fi association logs) — places the device (and likely the suspect) at specific locations and times, useful for corroborating or contradicting a suspect's account.

**(b) Describe the MAIN challenge of extracting data from encrypted mobile devices. [2 marks]**
- Modern devices (Android File-Based Encryption, iOS Data Protection) bind the decryption key to secure hardware (e.g. Secure Enclave) and the user's passcode/biometrics.
- Without that credential, investigators cannot decrypt the data directly.
- Brute-forcing the passcode risks triggering an auto-wipe after a set number of failed attempts, and specialist tools or vendor cooperation may be required.

**(c) Recommend the BEST tools for mobile data acquisition/analysis and justify. [2 marks]**
- **Cellebrite UFED** and/or **Magnet AXIOM**.
- They support a very wide range of device models/OS versions for both logical and physical extraction.
- They can parse app databases and cloud-synced artefacts automatically.
- They are court-validated/widely accepted as forensically sound.

### Question 2 — Windows Memory/Volatile Data (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

**(a) Explain THREE (3) key types of volatile data to collect in a live Windows investigation. [6 marks — 2 marks each]**
1. **Running processes & loaded modules/DLLs** — reveals active (including hidden/injected) programs at the time of seizure, e.g. malware still executing in memory.
2. **Network connections** (established connections, open ports, ARP/DNS cache) — reveals active communication with a command-and-control server or an ongoing data-exfiltration channel.
3. **Logged-in users, open files, and encryption keys held in RAM** — volatile data like this is lost the instant the machine powers off, so it must be captured live; it can also reveal passwords/keys needed to unlock encrypted volumes.

**(b) Suggest the MOST suitable tool for examining a Windows memory dump and justify. [4 marks]**
- **Volatility** — an open-source, plugin-based memory-forensics framework built specifically to parse raw RAM images across Windows versions.
- `pslist`/`pstree` for process trees, `netscan` for network connections, `malfind` for injected/hidden code, and registry-from-memory parsing.
- It is free, extensively documented, widely used/accepted in court, and actively maintained by the community — making results both reproducible and defensible.

### Question 3 — Steganography vs. Digital Watermarking (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

**(a) Discuss TWO (2) differences. [4 marks — 2 marks each]**
1. **Purpose**: Steganography exists to **conceal the existence** of a message entirely (covert communication); watermarking exists to **prove ownership/authenticity** and doesn't need to be secret — its presence can be publicly known.
2. **Robustness requirement**: Watermarks must be **robust**, surviving compression, cropping, or resaving, because they need to still prove ownership later even after the file is manipulated. Steganographic payloads prioritise **imperceptibility over robustness** — they're not designed to survive heavy editing, since secrecy (not survival) is the goal.

**(b) Steps Malik should take to detect hidden steganographic files in an embezzlement case. [6 marks]**
1. Forensically image the suspect's drive first (write blocker, hash verification) before any analysis.
2. Collect and catalogue all image/audio/video files on the system as candidates.
3. Check for anomalies such as unusually large file sizes relative to their apparent content/resolution, which can indicate embedded data.
4. Run dedicated **steganalysis tools** (e.g. StegExpose, zsteg, Steganography Studio) to statistically scan for hidden payloads (LSB anomalies, histogram irregularities).
5. Check for installed steganography software, recently-used file lists, or registry MRU entries that suggest such a tool was actually used.
6. If a hidden payload is suspected, attempt extraction (trying likely passwords drawn from case context) in a controlled, fully documented manner, hashing and logging every step to preserve chain of custody.

### Question 4 — Evidence Presentation / Report Quality (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch08">📖 Related: Ch 11 — Report Writing & Expert Witness</a></div>

**Analyse the effectiveness and discuss FIVE (5) improvements. [10 marks — 2 marks each]**

- The report as described is **weak**: it shows raw screenshots of logs and transfer records but never explains *how* each artefact actually supports the stated conclusion.
- This fails the basic standard that a report must be understandable and persuasive to a non-technical reader (management, judge, jury), not just technically accurate.

Five improvements:
1. **Add explanatory captions/annotations** under every screenshot stating exactly what it shows and how it supports the specific conclusion drawn.
2. **Use a clear logical structure** (Executive Summary → Methodology → Findings → Conclusion) so a reader can follow the reasoning chain without forensic background.
3. **Build a timeline/correlation table** linking timestamps across the network logs and file-transfer records, so cause-and-effect is visible at a glance rather than left for the reader to infer.
4. **Avoid or define technical jargon** in plain language, since the report may be read by non-technical decision-makers or a court.
5. **Number and cross-reference exhibits** (Exhibit A, B, …) with exact log lines/hash values cited, so every claim is traceable and independently reproducible/verifiable.

### Question 5 — Quality Assurance in Computer Forensics (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch02-1">📖 Related: Ch 3 — Investigation Methodology</a></div>

**Explain FOUR (4) reasons why QA is important. [10 marks — 2.5 marks each]**
1. **Accuracy and reliability** — QA processes (validated tools, documented procedures, peer checks) reduce the risk of technical errors that could lead to a wrong conclusion or even a wrongful conviction.
2. **Evidence admissibility** — courts expect evidence to come from validated, repeatable, documented processes (similar to standards like Daubert); poor QA can get evidence excluded entirely.
3. **Credibility and reproducibility** — standardised, QA'd procedures mean another examiner (or the defence's expert) can repeat the analysis and get the same result, which strengthens the original examiner's credibility under cross-examination.
4. **Consistency and reduced bias** — checklists and validated, calibrated tools/hardware prevent procedural mistakes and ensure every case is handled to the same standard, regardless of which examiner works it.

## Section C: Case Study — Phishing Investigation (20 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch06">📖 Related: Ch 9 — Email & Social Media Forensics</a></div>

*Scenario: Amin investigates a suspicious "update your payment information" email sent to a senior executive, impersonating a regular supplier.*

**(a) Explain the purpose of analysing an email header. [3 marks]**
- To trace the message's true path and origin (originating IP, relay/`Received` chain).
- To verify whether the sending domain is actually authorised to send on behalf of the claimed sender (SPF/DKIM/DMARC results).
- To detect signs of spoofing or manipulation (mismatched `From`/`Reply-To`, forged relay entries).
- In short: to determine whether the email is genuine or part of a phishing attack.

**(b) Given this header extract, identify and explain THREE (3) suspicious indicators. [6 marks — 2 marks each]**
```
Received: from mail.fakecompany.com (unknown [203.81.40.55])
    by mail.realcompany.com (Postfix) with ESMTP id 7A4G39A0123
    for <ceo@realcompany.com>; Tue, 15 Oct 2025 10:24:18 +0800 (MYT)
Received-SPF: Fail (realcompany.com: domain of sender@fakecompany.com does not de...
From: "Finance Department" <sender@fakecompany.com>
Reply-To: sender@fraud-mail.net
Subject: Urgent: Account Verification Required
```

**Visualised — same header, each red flag called out:**

<div class="annotated-block">
  <div class="annotated-line"><code>Received: from mail.fakecompany.com (unknown [203.81.40.55])</code><span class="flag">🚩 Unresolvable sender host</span></div>
  <div class="annotated-line"><code>Received-SPF: Fail (domain of sender@fakecompany.com does not...)</code><span class="flag">🚩 SPF authentication failed</span></div>
  <div class="annotated-line"><code>From: "Finance Department" &lt;sender@fakecompany.com&gt;</code><span class="flag">🚩 Spoofed display name</span></div>
  <div class="annotated-line"><code>Reply-To: sender@fraud-mail.net</code><span class="flag">🚩 Reply-To ≠ From domain</span></div>
  <div class="annotated-line"><code>Subject: Urgent: Account Verification Required</code><span class="flag">🚩 Urgency / social engineering</span></div>
</div>

1. **`Received-SPF: Fail`** — the receiving server itself confirms that `fakecompany.com` is **not authorised** to send mail as the claimed sender domain. This is a direct, server-verified spoofing signal.
2. **`Reply-To` domain (`fraud-mail.net`) does not match the `From` domain (`fakecompany.com`)** — a classic phishing technique: the visible sender looks plausible, but any reply is silently redirected to a completely different attacker-controlled mailbox.
3. **The sending host `mail.fakecompany.com` resolves from an "unknown" host at IP `203.81.40.55`** — an unverifiable/unresolvable sending infrastructure that doesn't match the legitimate supplier's real mail servers, combined with an urgency-driven subject line ("Urgent: Account Verification Required") typical of social engineering.

**(c) What steps should you take to verify the legitimacy of the sender domain? [4 marks]**
1. Run a **WHOIS lookup** on `fakecompany.com` — check registration date/registrant and compare against the real supplier's known, long-registered domain.
2. Check the domain's **DNS records (SPF/DKIM/DMARC)** to confirm whether IP `203.81.40.55` is actually authorised to send mail for it.
3. Check the **originating IP against threat intelligence/blacklist sources** (e.g. VirusTotal, AbuseIPDB) for prior malicious activity.
4. **Contact the real supplier directly through a separately verified channel** (a known phone number, not any contact info from the suspicious email) to confirm whether they actually sent it.

**(d) Why is an attachment named `invoice.pdf.exe` suspicious? [3 marks]**
- It uses a **double extension to disguise an executable as a document**.
- Windows often hides the final file extension by default, so the user sees only `invoice.pdf` and assumes it's a harmless PDF.
- It is actually a `.exe` program, and opening it executes arbitrary code (very likely malware) rather than displaying a document.

**(e) Recommend TWO (2) solutions to prevent similar phishing incidents. [4 marks]**
1. **Technical email controls** — enforce SPF/DKIM/DMARC validation at the mail gateway to automatically quarantine spoofed mail, paired with a secure email gateway that sandboxes/blocks risky attachment types (e.g. double extensions, executables).
2. **Security awareness training and phishing simulations** for staff — teaching people to check sender domains, hover over links before clicking, recognise urgency-based social engineering, and report suspicious emails through a clear channel.
