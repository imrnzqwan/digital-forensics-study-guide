# Past Paper — Semester 2, 2023/2024 (Fully Answered)

CCSB5223 Computer Forensics · Final Examination · June 2024 · 100 marks · 2h30m

> Try each question yourself first (cover the answer), then check. The reasoning matters more than the letter — that's what you reproduce in the real exam.

## Section A: Multiple Choice (15 × 2 marks = 30 marks)

**1. During digital forensic investigation that involves web browser history, what is the main challenge in reconstructing a user's online activities?**
**Answer: B — Timestamp discrepancies in log files.**
- Correlating timestamps across browser history, cache, and OS logs — which may use different formats/time zones — into one coherent, accurate activity timeline is the real difficulty.
- More so than cache encryption, cookies, or DNS completeness. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**2. What is the purpose of a File Allocation Table (FAT) in file system?**
**Answer: C — To manage the allocation of clusters for file storage.**
- FAT is a lookup table tracking which clusters are allocated, free, bad, or chained together for each file.
- It doesn't store file content or map filenames directly (that's the directory entry's job). <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**3. In a network forensic investigation, many times a firewall log will be analyzed to determine potential security incidents. What type of information is typically found in a firewall log?**
**Answer: B — Inbound and outbound network traffic.**
- Firewall logs record traffic crossing the security boundary.
- Not passwords, browser cache, or registry entries. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**4. What is the primary purpose of creating a forensic image (bit-stream copy) of a storage device?**
**Answer: C — To capture a precise, unaltered copy of the entire storage media.** A bit-stream image copies every bit — including unallocated and slack space — producing an exact, forensically sound duplicate for safe analysis, not a compressed/encrypted convenience copy. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**5. Which command displays the network configuration of the NIC on the system?**
**Answer: A — `ipconfig /all`.**
- It shows every adapter's IP, subnet, gateway, and DNS configuration.
- `netstat` shows connections, `net session` shows SMB sessions, `tasklist` shows processes. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**6. When using Windows acquisitions tools to acquire digital evidence, it is important to use a well-tested hardware write-blocking device to ___.**
**Answer: D — prevent contamination to the evidence drive.** A write-blocker physically guarantees no write command reaches the suspect drive during acquisition, keeping the source evidence unaltered. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**7. Which of the following statements ACCURATELY describes a challenge faced by investigators in mobile forensics?**
**Answer: C — Manufacturers frequently update their hardware and operating systems to prevent forensic techniques from being effective.**
- Manufacturers treat security as a selling point, so a forensic acquisition technique that works today is often patched out within a matter of weeks.
- This is the opposite of A, B, and D, which all misstate how compatible/stable mobile hardware and forensic techniques actually are. <a class="ch-link ch-link--mini" href="#/chapter/ch07" title="Chapter 10: Various Internet Forensics">📖 Ch 10</a>

**8. Which scenario for data recovery is MOST suitable for using the file carving technique?**
**Answer: C — Recovering files from unallocated space on a drive.**
- Carving reconstructs files from raw bytes using header/footer signatures, independent of file-system metadata — exactly the situation in unallocated space, where directory/MFT entries no longer point to the data.
- It isn't used for cloud recovery, OS repair, or encryption. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**9. Which of the following is a significant challenge faced by investigators in IoT devices investigation that is related to the identification phase?**
**Answer: C — The diverse range of device types, including smart refrigerators and coffee makers.** The identification phase is specifically complicated by IoT evidence sources being unconventional objects — different manufacturers, platforms, and hardware for devices that don't look like "computers" at all — making them hard to even recognise as evidence sources, let alone locate. <a class="ch-link ch-link--mini" href="#/chapter/ch07" title="Chapter 10: Various Internet Forensics">📖 Ch 10</a>

**10. During the labelling process of a hard drive collected at the crime scene, the label used by the forensic first responder must be ___ and stay throughout the lifetime of the evidence.**
**Answer: A — Unique.**
- Every exhibit needs a distinct, traceable label (e.g. the `aaa/ddmmyy/nnnn/zz` exhibit-numbering scheme) so it can never be confused with another item across the entire case lifetime.
- "Clear," "waterproof," and "plain white" are reasonable practical qualities but not the defining forensic requirement. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**11. Give the main reason why digital forensic first responder is required to do imaging on a live system at the crime scene.**
**Answer: B — Volatile data is more important than deleted files.**
- Since 2008, the shift toward live forensics exists specifically because volatile RAM data (running processes, network connections, encryption keys in memory) is lost the instant the machine is powered off.
- This makes live imaging necessary to capture it before it's gone, which outweighs the value of deleted-file recovery that a later static image can still provide. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**12. Adam is required to acquire evidence from a running server suspected of hosting an online gambling application. Most of the data in the server is encrypted with a password. Determine the best method for Adam to collect the evidence.**
**Answer: A — Use a live CD to acquire data from the server.**
- Because the encrypted data is only accessible while the server is running (the decryption key/session is active in memory), shutting the server down first (B, C) would make that data inaccessible/re-encrypted at rest.
- Live acquisition (via a live CD/tool run against the still-running machine) is the method that captures it while it's still decrypted. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**13. If a digital forensic investigator preserves the first page of a suspect's social media account that was reported involved in a cyberbully case, she is probably looking for the suspect's ___.**
**Answer: B — connection with the victim.** The profile/landing page (posts, followers/following) is what shows whether the suspect and victim are connected — directly supporting (or disproving) the alleged relationship behind the bullying report. <a class="ch-link ch-link--mini" href="#/chapter/ch06" title="Chapter 9: Email & Social Media Forensics">📖 Ch 9</a>

**14. Rahim was contracted to work as a computer forensics investigator for one of the biggest e-commerce companies that own a web application server with 100 Terabyte of Storage Area Network (SAN) with RAID configured to store customer data. If the server was hacked and the attacker has changed some of the customer information, identify the most efficient method to acquire the digital evidence from this server.**
**Answer: C — Create a sparse data copy of an affected database table.**
- With 100 TB of RAID-backed SAN storage, a full bit-for-bit image (A/B) would be enormously time- and storage-costly and is unnecessary when only specific customer records were altered.
- A sparse copy targets the affected table while still capturing some surrounding/deleted fragments — the efficient, proportionate choice given the known scope of the breach.
- A plain compressed copy (D) doesn't address targeting the relevant data at all. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**15. When collecting [information about] a router from a victim computer which has already been hacked, you notice that the victim is using abc.net as his Internet Service Provider (ISP). In the effort to track the hacker's location, you contact the ISP and request them to provide some assistance. What information you can gather from this process can help in your investigation?**
**Answer: A — MAC address of a connected device to the ISP.**
- An ISP can typically confirm hardware/account-level connection details (such as the MAC address of the modem/router registered to a subscriber's account) tied to its own infrastructure.
- Unlike an attacker's email address or browsed URLs, which an ISP generally does not retain/hold for a third party's connection.
- Option B is simply false (ISPs routinely assist law-enforcement investigations under proper legal process). <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

## Section B: Short Answers (7 questions, 70 marks)

### Question 1 — Disk-to-Image Files (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch03">📖 Related: Ch 6 — Data Acquisition</a></div>

**(a) Briefly explain what a disk-to-image file is and its significance in digital forensics investigations. [4 marks]**
- A disk-to-image file is a **bit-for-bit replica** of an entire suspect drive, captured into one (or several) image files rather than onto another physical disk.
- It is the most common acquisition method because it's flexible (one or many copies can be made) and because virtually all commercial forensic tools can read common image formats.
- Its significance is that it lets examiners work entirely on a verified, exact copy of the evidence — preserving the original drive untouched — while still capturing everything the original held, including unallocated and slack space.

**(b) Discuss any TWO (2) potential issues that might prevent the successful creation of a disk-to-image file. [4 marks]**
1. **Insufficient target storage** — the destination media must be at least as large as the source disk (and forensically sterile); if there isn't enough space, the full image cannot be completed.
2. **Bad sectors / physical damage on the source disk** — damaged sectors can cause read errors during imaging; some tools/hardware have a low retry threshold and may skip or fail on marginal sectors, producing an incomplete or corrupted image unless a tool designed to handle read errors gracefully is used.

**(c) Propose another option when the source disk cannot be retained as evidence, especially in the context of discovery demands for civil litigation cases. [2 marks]**
- Use a **logical acquisition** instead — collecting only the specific files or file types relevant to the case (e.g. just the e-mail store) rather than imaging the entire disk — so the original disk can be returned to its owner while the relevant evidence is still preserved.
- Because this usually offers only one practical opportunity to capture the data, it should be done with a reliable, well-understood tool, and only after confirming with the requesting party/supervisor that a logical acquisition will satisfy the discovery request.

### Question 2 — File System Analysis (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

**(a) Discuss THREE (3) primary components involved in examining file systems. [6 marks]**
1. **File system structure/metadata records** — e.g. the NTFS Master File Table (MFT) or a FAT directory entry, and on Linux, the inode — these record each file/directory's attributes, size, permissions, and pointers to its actual data, and are the starting point for reconstructing what existed on the volume.
2. **Timestamps (MAC times)** — Modified, Accessed, and Created times (and, in NTFS, Entry-changed; in Linux, Ctime) attached to every file, used to build a timeline of activity and corroborate or contradict a suspect's account of events.
3. **Allocated vs. unallocated space (including slack space)** — distinguishing currently-active data from space the file system has released (which may still hold deleted-file remnants) is essential, since most deleted/hidden evidence surfaces specifically in unallocated clusters and in the slack space of the last cluster of a file.

**(b) Provide any TWO (2) examples of file system artifacts commonly targeted during forensic examinations. [4 marks]**
1. **Windows Recycle Bin artefacts** — the `$R` (recovered content) and `$I` (original path/name/deletion time) file pairs in `$Recycle.Bin\%SID%\`, which reveal exactly what a user deleted and when.
2. **Slack space / unallocated clusters** — routinely examined for remnants of previously deleted files, including sensitive fragments like usernames or passwords left over from earlier data that occupied those clusters.

### Question 3 — Digital Forensic Report Writing (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch08">📖 Related: Ch 11 — Report Writing & Expert Witness</a></div>

**(a) Identify any THREE (3) essential components that should be included in a digital forensic report and describe its purpose. [6 marks]**
1. **Abstract/Summary** — condenses the report's key findings up front, since more people will read the summary than the full report; written last, after everything else is finalised.
2. **Body (Introduction + Discussion)** — the introduction states the report's purpose, the questions being answered, methods used, and limitations; the discussion presents the findings organised logically by topic, kept strictly relevant to the investigation.
3. **Conclusion** — ties back to the report's original purpose, restates the main findings, and states the examiner's conclusion/opinion — this is the section decision-makers rely on most directly.

**(b) Highlight ONE (1) potential challenge during the creation of a digital forensic report and describe the best practices to overcome that challenge. [4 marks]**
- **Challenge:** writing for a non-technical audience (an attorney, judge, or jury) without either oversimplifying (losing accuracy) or overusing jargon (losing the reader).
- **Best practice:** identify the audience and purpose before writing, stick strictly to facts that directly answer the specific question asked (omitting technical detail that doesn't serve that purpose), and explain any necessary technical term in plain language the first time it's used.
- This is the same discipline used when preparing to answer a lawyer's hypothetical question with concrete evidence rather than speculation.

### Question 4 — Steganography Analysis (Ahmad) (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

**(a) Define how steganography is different from cryptography. [2 marks]**
- **Cryptography** scrambles a message's content so it is unreadable without the correct key — its *existence* is visible, only its *meaning* is hidden.
- **Steganography** instead hides a secret message **inside** an innocent-looking carrier file so that the very **existence** of the hidden message is concealed — to an outside observer, there appears to be nothing there to decode at all.

**(b) Explain ONE (1) steganography technique with an example of how the technique can hide a message. [4 marks]**
- **Substitution (LSB substitution)** — the secret data's bits replace the **Least Significant Bits (LSBs)** of the carrier file's own data, most commonly in image files.
- *Example:* in an 8-bit-per-pixel grayscale image, each pixel byte (e.g. `11101100`) has its last one or two bits replaced with bits of the hidden message (e.g. becoming `11101101`).
- Because only the least-significant bits change, the resulting change in pixel colour/brightness is imperceptible to the human eye, while the secret data is recoverable by anyone who knows to extract those specific bit positions.

**(c) Propose TWO (2) methods that Ahmad can use to analyze the steganography file in the suspect computer. [4 marks]**
1. **Comparative/statistical steganalysis** — compare the suspect file against a known-good (original, unmodified) version of the same image if one can be found, or run statistical tests for LSB anomalies/unusual histogram patterns that indicate hidden data, using dedicated steganalysis tools (e.g. StegExpose, zsteg).
2. **Hash and header verification** — compute and compare hash values against known reference copies, and inspect the file's header/metadata (file-type signature) to confirm whether the file has been modified from its original form or disguised, since the true format can be checked regardless of its displayed file extension.

### Question 5 — Financial Institution Network Breach (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch05">📖 Related: Ch 8 — Network Forensics</a></div>

*Scenario: an unauthorized user gains access to a secure server hosting sensitive financial transaction data at a financial institution, identified via abnormal network traffic patterns.*

**(a) Identify THREE (3) security tools or appliances that can assist you in this case investigation. Explain why you need to acquire evidences from these tools or appliances. [6 marks]**
1. **Firewall logs** — reveal which external IP crossed into the secure server's network zone and which ports/services were used, establishing the likely entry point of the breach.
2. **SIEM (Security Information and Event Manager)** — correlates the "abnormal traffic pattern" alert with events from multiple other systems into one coherent attack timeline, since no single tool sees the whole picture on its own.
3. **Packet-capture tool (e.g. Wireshark)** — lets the investigator replay the actual captured traffic tied to the alert's timestamp, confirming exactly what data was transferred and whether the alert reflects a real breach rather than a false positive.

**(b) Explain TWO (2) reasons on how the knowledge in network protocol can help you in investigating this case. [4 marks]**
1. Knowing which **ports/protocols map to which services** (e.g. the database port, remote-access ports) lets the investigator immediately interpret firewall/traffic logs and identify which protocol the attacker actually used to reach the financial server.
2. Understanding **what normal protocol behaviour looks like** for this network is what lets the investigator recognise the specific "abnormal traffic pattern" that triggered the alert — e.g. unusual outbound volume on a database port, or connections to an unfamiliar external address — and pinpoint the exfiltration channel.

### Question 6 — Webmail Investigation (Suffian) (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch06">📖 Related: Ch 9 — Email & Social Media Forensics</a></div>

*Scenario: Suffian examines a suspect's computer for evidence hidden in emails, but the emails are accessed through a webmail interface rather than stored locally.*

**(a) Explain why it is a challenge when investigating email that is based on a webmail interface. [4 marks]**
- Because webmail runs entirely through the browser, **no email files are ever saved locally** on the suspect's hard disk — unlike a corporate client (e.g. Outlook `.pst`), there is no local mail-store file Suffian can simply recover from the disk.
- Instead, he must look for indirect traces — browser history/temporary-internet-file cache fragments, or provider-specific search keywords left in cache (e.g. "ShowLetter"/"Compose" for Yahoo! Mail, "mail[#]" for Gmail) — which is more investigative effort and may yield only partial message fragments.
- Failing that, he must obtain a **legal warrant** compelling the webmail provider itself to produce the actual stored messages from its servers.

**(b) Explain the importance of email headers in forensic investigations. [2 marks]**
- The header is what carries the message's true routing and identity information — sender/recipient addresses, timestamps, the originating server's IP address, and the full chain of mail servers ("Received" hops) the message passed through.
- This makes it the primary evidence used to trace a message back to its real source and to detect spoofing or tampering, regardless of what the visible message body claims.

**(c) Describe TWO (2) methods that can be used in copying an email message and viewing its headers for forensic analysis. [4 marks]**
1. **Drag-and-drop / "save as" within the GUI client** — most graphical email clients (including webmail interfaces) allow the message to be dragged onto external storage or explicitly saved/exported to a different location, always working from a copy and never the original mailbox item.
2. **View full headers and copy into a text document** — using the client's "view source" / "show original" option to display the complete header, then copying and pasting that header text into a plain text editor (e.g. Notepad) for detailed offline analysis with a text/log-analysis tool, independent of the mail client itself.

### Question 7 — Cloud Forensics (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch07">📖 Related: Ch 10 — Various Internet Forensics</a></div>

**(a) Discuss THREE (3) challenges when collecting digital evidence in cloud environments. [6 marks]**
1. **Jurisdiction and legal access across borders** — cloud data is often dispersed across servers in different states/countries, and a warrant covering a suspect's *owned* hardware does not automatically authorise access to a CSP's own systems hosting data the suspect merely *leases*; a separate court order directed at the CSP is usually required.
2. **Visibility limited by service level** — under SaaS the customer can usually supply only account/user logs; under PaaS, application + user logs; only under IaaS can OS-level artefacts (RAM, disk image) be obtained directly — so what's actually collectible depends entirely on which service model applies.
3. **Dependence on the CSP's cooperation and procedures** — the investigator typically cannot physically access the underlying infrastructure, so acquisition timing and completeness depend on the CSP's own retention policies and willingness/legal obligation to assist.

**(b) If the cloud investigation is based on virtual environments, explain how digital forensic investigators should acquire the evidence. [4 marks]**
- Through **snapshots** — point-in-time copies of a virtual cloud server's state.
- The investigator recreates a separate server from each available snapshot, acquires a forensic image of each, then computes an MD5/SHA-1 hash for all files and compares hash values, MAC timestamps, and file permissions **across** the snapshots.
- The differences reveal exactly which files changed, a time window for when the alteration occurred, and which files warrant deeper content inspection — without needing to seize the CSP's underlying physical hardware.
