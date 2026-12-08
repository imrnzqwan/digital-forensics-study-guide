# Past Paper — Semester 1, 2023/2024 (Fully Answered)

CCSB5223/CSCB544 Computer Forensics · Final Examination · January 2024 · 100 marks · 3 hours

> Try each question yourself first (cover the answer), then check. The reasoning matters more than the letter — that's what you reproduce in the real exam.

## Section A: Multiple Choice (20 × 1.5 marks = 30 marks)

**1. During digital forensic investigation that involve web browser history, what is the main challenge in reconstructing a user's online activities?**
**Answer: B — Timestamp discrepancies in log files.**
- Browser history, cache, and OS-level logs each timestamp events independently (sometimes in different time zones/formats), so correlating them into one accurate timeline is the real difficulty.
- Not the cache encryption itself. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**2. What is the term for the technique of hiding information within the least significant bits of image or audio files to avoid detection?**
**Answer: B — Steganography.** This is specifically the LSB-substitution form of steganography — replacing the least-significant bits of pixel/audio data with secret bits, producing an imperceptible change. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**3. A schoolgirl has reported that she was bullied through her Instagram account. If a forensic investigator responsible had to preserve the first page of the suspect account, what can he detect from this action?**
**Answer: B — Suspect connection with the victim.**
- The profile/landing page (bio, posts, follower/following list) is what shows whether the suspect and victim are connected (mutual followers, tagged interactions) — establishing the relationship is the key investigative value of preserving that page.
- More so than the account ID alone or DM-level detail like "last message," which requires deeper access. <a class="ch-link ch-link--mini" href="#/chapter/ch06" title="Chapter 9: Email & Social Media Forensics">📖 Ch 9</a>

**4. Explain how forensic investigator can solve the problem [of] unauthorized access to digital evidence during transportation.**
**Answer: D — Use container with proper seal.**
- A tamper-evident sealed container is what physically prevents (and reveals) unauthorized access while evidence is in transit.
- Chain of custody (A) documents *who* handled it, but doesn't by itself stop someone opening the bag en route — proper sealed packaging does. <a class="ch-link ch-link--mini" href="#/chapter/ch02-0" title="Chapter 2: First Responder SOP">📖 Ch 2</a>

**5. What is the purpose of a File Allocation Table (FAT) in file system?**
**Answer: C — To manage the allocation of clusters for file storage.**
- FAT is a lookup table that tracks which clusters are free, allocated, bad, or chained together for a given file.
- It doesn't store file content (A) or map filenames directly (that's the directory entry's job, B), and it has nothing to do with compression (D). <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**6. After which step in digital forensic investigation will require the investigator to run the MD5 checksum on the digital evidence?**
**Answer: D — Acquire the data.** Hashing happens immediately after acquisition — hashing the original source and the freshly acquired image and comparing the two values is what proves the copy is forensically identical, before any analysis begins. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**7. In a network forensic investigation, many times a firewall log will be analyzed to determine potential security incidents. What type of information is typically found in a firewall log?**
**Answer: B — Inbound and outbound network traffic.**
- Firewall logs record traffic crossing the security boundary — source/destination, ports, allow/deny decisions.
- Not passwords, browser cache, or registry data. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**8. What happens when a file is deleted in Windows Operating System (OS)?**
**Answer: A — The last letter of a file name is replaced by a hex byte code E5h.**
- Note: it's actually the *first* character of the filename in the directory entry that is replaced with E5h.
- The file's clusters are marked unallocated in the FAT.
- The content itself stays on disk until overwritten. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**9. Which of the following could be the collaborating unit for computer forensic in academia?**
**Answer: D — All of the above.**
- Digital forensics is inherently multidisciplinary — Computer Science supplies the technical analysis, Criminal Justice supplies the legal/evidentiary process, and Accounting & Finance is essential for financial-fraud and embezzlement cases.
- A university's digital forensics programme typically draws on all three. <a class="ch-link ch-link--mini" href="#/chapter/ch01" title="Chapter 1: Understanding Digital Forensics">📖 Ch 1</a>

**10. What is the primary purpose of creating a forensic image (bit-stream copy) of a storage device?**
**Answer: C — To capture a precise, unaltered copy of the entire storage media.** A bit-stream image copies every bit — including unallocated space and slack space — producing an exact, forensically sound duplicate, not a compressed or encrypted convenience copy. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**11. The status of the Network Interface Card (NIC) connected to a system gives information about whether the system is connected to a wireless access point and what IP address is being used. Which command displays the network configuration of the NIC on the system?**
**Answer: A — `ipconfig /all`.**
- It shows every adapter's IP address, subnet, gateway, DNS, and connection status in one call.
- `netstat` shows connections/ports (not NIC config), `net session` shows SMB sessions, and `tasklist` shows running processes. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**12. What is the First Step required in preparing a computer for forensics investigation?**
**Answer: A — Do not turn the computer off or on, run any programs, or attempt to access data on a computer.** This is the golden first rule — "shutting off/rebooting the machine" and "using native commands on the machine" are the two most-cited first-responder mistakes, because both destroy volatile data and alter MAC times before anything is preserved. <a class="ch-link ch-link--mini" href="#/chapter/ch02-2" title="Chapter 4: Digital Evidence">📖 Ch 4</a>

**13. When using Windows acquisitions tools to acquire digital evidence, it is important to use a well-tested hardware write-blocking device to ___.**
**Answer: D — prevent contamination to the evidence drive.**
- A write-blocker physically prevents any write command from reaching the suspect drive during acquisition, guaranteeing the source is never altered.
- It doesn't acquire HPA data or avoid the boot partition by itself. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**14. Given a partition size of 4 Gigabyte (GB) and the cluster size is 32 Kilobyte (KB). If a file only require 10 KB then the entire 32 KB will be allocated to the file. The remaining 22 KB will be considered as the ___.**
**Answer: A — Slack space.**
- The unused portion of a file's last (and in this case, only) cluster — between the end of actual file data and the end of the cluster — is slack space.
- It can still hold leftover data from a previously deleted file and is a classic place to search for hidden evidence. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**15. In a digital forensic investigation focused on email communication, what metadata field is crucial for establishing the timeline and sequence of email exchanges?**
**Answer: D — Date and Time stamps.**
- The subject line, display name, and body don't establish ordering.
- Only the `Date`/`Received` timestamps (read bottom-up through the header) let you reconstruct the true chronological sequence of a conversation. <a class="ch-link ch-link--mini" href="#/chapter/ch06" title="Chapter 9: Email & Social Media Forensics">📖 Ch 9</a>

**16. Which statement BEST describes volatile data?**
**Answer: B — Information that is lost when the computer is rebooted or shut down.**
- Volatile data (RAM contents: running processes, network connections, logged-on users) only exists while the machine is powered on.
- Sleep mode (A) doesn't necessarily lose it, and flash/disk/tape storage (D) is the definition of *non-volatile* data. <a class="ch-link ch-link--mini" href="#/chapter/ch02-2" title="Chapter 4: Digital Evidence">📖 Ch 4</a>

**17. The source, nature, and time of the attack can be determined by analyzing ___ of the compromised system.**
**Answer: A — log files.**
- System, application, and security log files record what happened and when.
- The SAM file (B) only holds account/password hashes, rainbow tables (C) are a password-cracking aid, and boot records (D) don't log attack activity. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**18. During digital forensic analysis of a suspect hard disk, the investigator notices a significant number of bad sectors. What is the potential challenge [that] can happen to the investigation?**
**Answer: C — Bad sectors data recovery will be difficult, can cause potential data loss.**
- Physically damaged sectors may be unreadable by standard imaging tools, risking gaps in the acquired image.
- They are neither proof of intentional tampering (A) nor safely ignorable (B, D). <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**19. Forensic investigator manage to find evidence of a disgruntled employee attempting to delete sensitive company files. What forensic technique would be useful in recovering the deleted files?**
**Answer: B — Data carving.** File carving scans unallocated space for header/footer signatures to reconstruct deleted files' content even without intact file-system metadata — exactly what's needed once a file's directory entry has been removed. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**20. What potential challenge might be faced by forensic investigators in long-term accessibility and compatibility when using forensic imaging tools?**
**Answer: C — Proprietary formats may become obsolete, leading to difficulties in accessing forensic images in the future.**
- This is the key long-term disadvantage of vendor-specific (proprietary) image formats compared with open formats like raw or AFF.
- This is the opposite of A and B (which wrongly describe proprietary tools as reliably compatible), and D is simply false (most proprietary formats don't force encryption). <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

## Section B: Short Answers (5 questions, 50 marks)

### Question 1 — Forensic Imaging Formats: Raw, Proprietary, AFF (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch03">📖 Related: Ch 6 — Data Acquisition</a></div>

**(a) Define the concept of Raw Format in the context of digital forensic imaging. [2 marks]**
- Raw format is a simple, sequential bit-by-bit copy of a suspect drive into a flat file — it stores only the data itself, with no built-in metadata.
- Any validation hash (MD5/SHA-1) must be kept in a **separate** file alongside it.

**(b) Discuss TWO (2) challenges related to using Proprietary Format for forensic imaging. [4 marks]**
1. **Vendor lock-in / lack of interoperability** — a proprietary image (e.g. EnCase's `.E01`, or ILookIX's IDIF/IRBF/IEIF) is generally readable only by that vendor's own tool (or a small set of tools that license support for it), making cross-tool verification or handover to another lab difficult.
2. **Segment size limits** — proprietary formats commonly split large images into segmented files with a size cap (traditionally 650 MB, adjustable up to 2 GB), because many examiners historically used FAT-formatted target drives with a 2 GB file-size limit — this adds management overhead for very large modern drives.

**(c) Explain TWO (2) distinctive features of AFF that contribute to its effectiveness in forensic imaging. [4 marks]**
1. **No size restriction and flexible storage** — AFF images can be stored compressed or uncompressed, as a single file or segmented files, with no artificial size cap — unlike proprietary formats' segment limits.
2. **Rich embedded metadata, open and space-efficient** — AFF stores extensive case metadata directly alongside (or within) the image, is an **open-source** format (not tied to one vendor, solving the long-term obsolescence risk of proprietary formats), and typically consumes less disk space than proprietary equivalents.

### Question 2 — Linux Server Investigation (Lokman) (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

*Scenario: Lokman examines a Linux server hosting a financial institution's database after unauthorized access and data manipulation.*

**(a) Explain the importance of Inode analysis in a Linux file system investigation. How Inode analysis can help Lokman during this investigation. [4 marks]**
- Every file/directory on a Linux (Ext2/3/4) volume has an inode storing its metadata — owner (UID/GID), size, permissions, and critically its **MAC(t) times** (mtime = data last written, atime = data last read, ctime = inode/metadata last changed) — plus the pointers to its actual data blocks.
- The filename itself is **not** stored in the inode (only in the directory entry), so inode analysis is what lets Lokman reconstruct *when* the database files were modified, by effectively which permission/owner context, and in what order — directly answering "when was the data manipulated, and was anything deleted/recreated around that time?"
- Deleted files also leave orphaned inodes that can be recovered, extending the timeline even after deletion.

**(b) Name THREE (3) utilities that can be used by Lokman from the Linux server for forensic investigation. Describe the function for every tool that you provided. [6 marks]**
1. **`dd` / `dcfldd`** — images the disk/partition bit-for-bit (dcfldd adds on-the-fly hashing and progress output), used to acquire a forensic copy of the compromised server before analysis.
2. **`md5sum` / `sha1sum`** — generates/stores an MD5 or SHA-1 hash of the acquired image (and of individual files), verifying the copy matches the original and that nothing was altered during collection.
3. **`grep`** — searches files/logs for a pattern (e.g. a known attacker IP, SQL error string, or suspicious command), quickly narrowing down which log entries/files are relevant to the breach.

(A fourth valid option: **`file`** — identifies a file's true type from its header bytes regardless of its name/extension, useful for spotting disguised/renamed malicious files.)

### Question 3 — Evidence Reliability & Admissibility (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch02-2">📖 Related: Ch 4 — Digital Evidence</a></div>

*Scenario: an employee is suspected of unauthorized access to sensitive company data; evidence includes computer-activity logs, screenshots of incriminating emails, and a forensic image of the suspect's work computer.*

**(a) Evaluate the reliability dependent of each type of evidence (logs, screenshots, and forensic image) on how accurately these evidence can represent the suspect activities. [6 marks]**
- **Logs** — moderately reliable: they are generated automatically by the system, but their accuracy depends on the system clock/time-zone being correct, on the logging service not having been tampered with by someone with admin access, and on log retention not having truncated older relevant entries.
- **Screenshots** — the **least** reliable on their own: a screenshot is a static image with no embedded chain-of-custody or hash, is trivially editable, and by itself proves only that *something* was displayed on screen at some point — it carries no metadata proving *when*, *by whom*, or that it wasn't staged, unless independently corroborated (e.g. matched against server-side logs or a forensic image).
- **Forensic image** — the **most** reliable: a hashed, bit-for-bit image of the original drive is the gold standard, because its integrity can be mathematically verified (hash match) and it preserves file-system metadata (MAC times, deleted/slack-space data) that logs and screenshots cannot capture.

**(b) Define the principle of admissibility in the context of digital evidence. Discuss ONE (1) potential scenario that can make the available evidence become inadmissible in the court of law. [4 marks]**
- **Admissibility** is the rule governing whether a piece of evidence is legally allowed to be placed before a court (the "trier of fact") for consideration.
- It depends on the evidence being relevant, authentic, and collected/handled in a way that complies with the established rules of evidence (such as the Best Evidence Rule, which generally requires the original, not a copy, absent specific exceptions).
- **Scenario that makes evidence inadmissible:** if the chain of custody is broken — for example, the forensic image was left unsealed/unlogged overnight on an unsecured desk before being hashed — the defence can argue the evidence may have been altered or substituted.
- A court can exclude it even if the technical analysis performed on it was flawless.

### Question 4 — Digital Forensic Report Writing (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch08">📖 Related: Ch 11 — Report Writing & Expert Witness</a></div>

**(a) Discuss the significance of a good digital forensic investigation report and its impact on the investigation. [2 marks]**
- A good report is what lets a non-technical audience (attorney, judge, jury, management) understand and trust the technical findings well enough to act on them.
- A poorly written report — however technically sound the underlying work — can get the investigator's credibility challenged, weaken the case, or even see otherwise-valid evidence given less weight.

**(b) Digital forensics examiners are required to create different types of reports. State the THREE (3) types of report with its purposes. [6 marks]**
1. **Examination Plan** — a guideline document outlining the questions the examiner expects to face when testifying; used by the attorney as an outline for testimony and to learn the relevant forensic terms/functions.
2. **Preliminary Report** — a less-formal, earlier-stage report (often prepared at the attorney's request) covering areas not yet concluded — tests still in progress, interrogatories, or document-production requests; faster to prepare and sometimes sufficient to close an investigation.
3. **Full (Investigative) Report** — the complete, formal report (often an affidavit/declaration), requiring careful attention to detail and thorough documentation; given to the investigator/senior decision-maker, who decides what further action to take.

**(c) Discuss any ONE (1) mistake that must be avoided when writing a forensic report. [2 marks]**
- **Never delete or alter a draft/preliminary report once created (spoliation).**
- Because opposing counsel has a legal right to discover all case documents, destroying or hiding an early draft is illegal tampering with evidence (spoliation) and can seriously damage the examiner's credibility.
- Every draft should be written assuming the opposing lawyer will eventually read it in court.

### Question 5 — Financial Institution Network Breach (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch05">📖 Related: Ch 8 — Network Forensics</a></div>

*Scenario: an unauthorized user gains access to a secure server hosting sensitive financial transaction data, identified via abnormal network traffic patterns.*

**(a) Identify THREE (3) security tools or appliances that can assist you in this case investigation. Explain why you need to acquire these tools or appliances. [6 marks]**
1. **Firewall logs** — needed to see which external IP crossed the security boundary into the secure server's network zone, and which ports/services were used — establishing the likely entry point.
2. **SIEM (Security Information and Event Manager)** — needed to correlate the "abnormal traffic patterns" alert with events from multiple other systems/tools into one coherent attack timeline, since any single tool only sees its own slice of the incident.
3. **Packet-capture tool (e.g. Wireshark)** — needed to replay the actual captured traffic tied to the alert's timestamp, revealing exactly what data was transferred and confirming whether the alert was a real breach or a false positive.

**(b) Explain TWO (2) reasons on how the knowledge in network protocol can help you in investigating this case. [4 marks]**
1. Knowing which **ports/protocols correspond to which services** (e.g. port 1433 = SQL Server, port 3389 = RDP) lets the investigator quickly interpret firewall/traffic logs and recognise which protocol the attacker actually abused to reach the financial database.
2. Understanding **normal vs abnormal protocol behaviour** (e.g. an unexpected volume of outbound traffic on a database port, or TCP connections to an unfamiliar external IP) is exactly what lets an investigator distinguish the "abnormal traffic pattern" described in the case from ordinary business traffic, and pinpoint the exfiltration channel.

## Section C: Case Study — Cyber Café Attack Wave (20 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch03">📖 Related: Ch 6 — Data Acquisition</a></div>

*Scenario: a wave of cyber attacks traces back to a local cyber café. CCTV footage shows a user engaging in suspicious activity; forensic analysis of the café's computers reveals a common malware strain (antivirus present but not updated) used to steal login credentials and financial data.*

**(a) Provide TWO (2) cybersecurity solutions that might be implemented by the cyber café. Discuss the effectiveness of the counter measures in preventing and detecting cyber threats. Support your analysis with specific examples from the case, and discuss any shortcomings in the cybersecurity infrastructure. [4 marks]**
1. **Keep antivirus/endpoint protection updated and centrally managed** — the case explicitly shows antivirus was installed but **not updated**, which is exactly why the malware strain went undetected; a centrally managed, auto-updating endpoint solution (easy to push in a café's diskless/centrally-imaged client setup) would close this specific gap.
2. **Network Access Control (NAC) + account-level login identification** — requiring each customer to log in with an identifiable account (not a shared/anonymous terminal login) would tie suspicious activity to a specific session, complementing the CCTV evidence and making the "suspicious cafe user" easier to correlate to a specific machine/time.

- **Shortcoming:** the case shows the café relied on antivirus alone with no patch/update discipline and no network-level monitoring (IDS/IPS, NAC).
- A single layer of outdated defence is a classic failure of defence-in-depth.

**(b) Investigating cybercrimes in a public space like a cyber café presents unique challenges. Discuss FOUR (4) challenges faced by the digital forensics team in this case study. [8 marks]**
1. **Multiple anonymous users share each machine** — unlike a home/office PC tied to one person, a cyber café's client PCs (especially **diskless** setups centrally managed from a server) are used by many walk-in customers daily, making it hard to attribute specific activity to one individual without strong corroborating evidence (CCTV, login records).
2. **Weak or absent identity records** — cyber cafés often do not require strict ID verification for customers, so even with CCTV footage of a "suspicious user," confirming their real identity may require additional investigative work (payment records, membership logs if any).
3. **Mixed/contaminated evidence across many exhibits** — a café scene has several exhibit types (server holding client images/CCTV, cashier/manager PC, multiple client PCs, routers/switches) all needing seizure and correct exhibit numbering, increasing the scope and chance of cross-contamination versus a single-device case.
4. **Legitimate business continuity pressure** — the café is a running commercial business; seizing all client PCs and the server for analysis disrupts the owner's livelihood, so investigators must balance thorough evidence collection against minimizing unnecessary downtime (e.g. imaging on-site rather than removing every machine).

**(c) Evaluate the ethical considerations related to user privacy in public spaces and propose THREE (3) recommendations for aligning cyber cafe practices with legal and ethical standards. [8 marks]**
- Operating CCTV and monitoring software in a public cyber café sits in tension with customers' reasonable expectation of privacy — footage and logs capture innocent customers' activity alongside the suspect's.
- Under Malaysia's **PDPA 2010**, any personal data collected (CCTV footage, login records) must be processed lawfully, for a stated purpose, and protected from misuse.

1. **Display clear notice of CCTV/monitoring** at the entrance and at each terminal, and define a limited retention period for footage/logs — satisfying the transparency and data-minimisation principles under PDPA rather than recording indefinitely.
2. **Adopt a written Acceptable Use Policy (AUP)** that customers must accept before logging in (covering prohibited activity, and that login sessions may be monitored for security purposes) — this both deters misuse and gives the café a lawful basis for later sharing relevant logs with investigators.
3. **Require basic account/ID-based login instead of fully anonymous sessions**, and restrict access to stored footage/logs to authorised staff only, released to law enforcement solely through a proper request/warrant — balancing the legitimate security need to identify a suspect against the privacy of the café's many innocent regular customers.
