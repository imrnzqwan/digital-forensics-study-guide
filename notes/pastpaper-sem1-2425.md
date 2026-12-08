# Past Paper — Semester 1, 2024/2025 (Fully Answered)

CCSB5223 Computer Forensics · Final Examination · January 2024 · 100 marks · 2h30m

> Try each question yourself first (cover the answer), then check. The reasoning matters more than the letter — that's what you reproduce in the real exam.

## Section A: Multiple Choice (15 × 2 marks = 30 marks)

**1. What type of acquisition is MOST suitable when investigating a powered-off computer where no volatile data is present?**
**Answer: A — Static acquisition.** With the machine already off and no volatile data to lose, static acquisition — imaging a preserved, powered-off drive — is the gold-standard, always-preferred method; live/sparse/logical approaches exist specifically for cases where static isn't possible. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**2. When a forensic analyst needs to copy data from an older hard drive for backup, he needs to create a ___ file.**
**Answer: B — disk-to-disk.** Disk-to-disk copying is specifically used when a disk-to-image acquisition fails or is impractical due to an older/incompatible drive — the imaging tool adjusts the target disk's geometry to match the source. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**3. To examine processes running on a Windows system, which command would the first responder use to list all active processes?**
**Answer: B — `pslist`.**
- `pslist` enumerates running processes on a live system.
- `netstat` shows network connections, `dd` is an imaging/copy tool, and `hashdeep` computes hash values — none of those list processes. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**4. Which acquisition method is BEST for capturing the data from an encrypted disk?**
**Answer: C — Live acquisition.**
- Encryption is typically unlocked only while the OS is running and the user is logged in.
- Powering the machine off (as static acquisition requires) would leave the disk encrypted and inaccessible.
- The data must be captured live, while decrypted in memory/active session. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**5. After creating a duplicate hard drive from the suspect computer, what is the next step the investigator should take to ensure the evidence is admissible in court?**
**Answer: D — Validate the image with hash values.**
- Hash values (MD5/SHA-1) are what a court relies on to confirm the image is a true, unaltered copy of the original.
- Encrypting, compressing, or re-partitioning the image does nothing to establish that and can even complicate later analysis. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**6. What forensic artifact is MOST suitable for an investigator to analyze for user activity if the Operating System (OS) has hibernation mode enabled?**
**Answer: D — Hiberfil.sys.**
- This file is written specifically when the system hibernates — it saves the full (or, on modern Windows, kernel-session) contents of physical memory to disk, preserving a snapshot of what was running at that moment.
- Swapfile.sys/pagefile.sys are general virtual-memory extensions, not hibernation-specific. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**7. Which of the following is the first step when recovering deleted files from a FAT partition?**
**Answer: A — Search for unallocated clusters.** FAT deletion only unallocates a file's clusters and marks the directory entry (E5h) — the content remains in those now-"unallocated" clusters until overwritten, so that is exactly where recovery must begin. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**8. Which tool can be used to identify processes that interacted with system resources when analyzing volatile memory?**
**Answer: B — Volatility Framework.**
- Volatility is the purpose-built memory-forensics toolkit for parsing a RAM image — plugins like `pslist`/`psscan` list processes and `handles`/`dlllist` show what resources/modules they interacted with.
- FTK Imager and EnCase are disk-focused; HashDeep only computes hashes. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**9. During an investigation, the forensic investigator needs to find information about USB drives that connected to a suspect computer from registry analysis. Which of the following sources contain this information?**
**Answer: B — SYSTEM hive.**
- USB device history (type and insertion time) is stored under `\Control\Set00x\Enum\USBSTOR` inside the SYSTEM hive.
- The SAM hive only holds account/password info, HKEY_CLASSES_ROOT holds file-association data, and HKEY_CURRENT_USER holds per-user settings. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**10. A timeline analysis shows changes in the timestamp of a file's metadata. This might indicate that ___.**
**Answer: C — potential tampering to mislead investigators.**
- While timestamp changes can sometimes be innocent, the specific forensic caveat taught is that a skilled attacker may deliberately alter MAC times (e.g. using a tool like Timestomp) specifically to mislead the timeline.
- Unexplained changes must be treated as a red flag for tampering, not dismissed as routine access/fragmentation. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**11. Analysis results from an organization's firewall log file show many failed login attempts on port 23. In this case the network administrator needs to ___.**
**Answer: A — investigate Telnet connections.**
- Port 23 is the well-known port for Telnet, so a surge of failed logins there points to brute-force attempts against the Telnet service specifically.
- Not FTP, SNMP, or HTTP, which run on different ports. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**12. During digital forensic investigation that involves web browser history, what is the main challenge in reconstructing a user's online activities?**
**Answer: B — Timestamp discrepancies in log files.** As with the equivalent question elsewhere in this course's papers, the core difficulty is correlating timestamps across multiple independent sources (browser history DB, OS logs, cache) into one coherent, accurate timeline. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**13. Which protocol is likely being misused if there is a lot of unusual traffic on port 53?**
**Answer: B — DNS.**
- Port 53 is the well-known DNS port.
- Unusual volume there often indicates DNS tunneling (used for covert data exfiltration/C2) or a DNS-based attack, not HTTP/SMTP/FTP traffic. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**14. If the forensic investigator wants to trace the path of email server routing, this information is MOST likely stored in the organization ___ logs.**
**Answer: C — router.**
- Router logs record the direction of inbound/outbound traffic and prove a connection was made between two devices — exactly what's needed to trace a routing path.
- Firewall logs only prove a connection happened at a given time (without path detail).
- Client/antivirus logs don't capture network routing at all. <a class="ch-link ch-link--mini" href="#/chapter/ch06" title="Chapter 9: Email & Social Media Forensics">📖 Ch 9</a>

**15. What email information needs to be prioritized for analysis in a network forensic case that involves a phishing email targeting a company employee?**
**Answer: D — IP address in the email header.**
- The originating/relay IP address is what lets an investigator trace the message back toward its true source and check it against the claimed sender's legitimate infrastructure.
- Spelling, attachment size, and font style are superficial and not reliable forensic indicators. <a class="ch-link ch-link--mini" href="#/chapter/ch06" title="Chapter 9: Email & Social Media Forensics">📖 Ch 9</a>

## Section B: Structured Questions (5 questions, 50 marks)

### Question 1 — Cloud Forensics (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch07">📖 Related: Ch 10 — Various Internet Forensics</a></div>

**(a) Discuss THREE (3) challenges when collecting digital evidence in cloud environments. [6 marks]**
1. **Jurisdiction and legal access** — cloud data is often dispersed across servers in different states/countries; a search warrant describing physical hardware the suspect *owns* generally does **not** authorise access to a CSP's own systems hosting data the suspect merely *leases* — a separate court order directed at the CSP is usually required.
2. **Limited visibility depending on service level** — under SaaS, the customer owns/manages nothing and can usually only supply account/user logs; under PaaS, only application + user logs; full OS-level artefacts (RAM, disk image) are only available under IaaS — so the evidence an investigator can actually obtain directly depends on which service model is in play.
3. **Reliance on the CSP's cooperation and own procedures** — the investigator typically cannot physically access the underlying infrastructure, so acquisition depends on the CSP's own policies, data-retention practices, and willingness/legal obligation to assist, which can slow or limit an investigation.

**(b) If the cloud investigation is based on virtual environments, explain how digital forensic investigators should acquire the evidence. [4 marks]**
- Virtual cloud servers can be examined through their **snapshots** (point-in-time copies of server state).
- The investigator recreates a separate cloud server from each available snapshot, acquires a forensic image of each recreated server, then calculates an MD5/SHA-1 hash for all files and compares hash values, MAC (Modified/Accessed/Created) timestamps, and file permissions **across** the snapshots.
- Differences between snapshots reveal exactly which files changed, a time window for when the alteration occurred, and which specific files need deeper content inspection — without ever needing to seize the CSP's physical hardware.

### Question 2 — USB Flash Drive (FAT32) Investigation (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

**(a) Explain how slack space can contain remnants of deleted files and why it is important in digital forensics investigation. [4 marks]**
- A file is allocated whole clusters, but its actual content rarely fills the last cluster exactly — the unused portion between the end of the file's data and the end of that cluster is **slack space**.
- Because the OS doesn't zero out that leftover area (Windows in particular leaves it as-is), it can still hold fragments of **previously deleted files**, or even leftover data copied from system memory at the time the cluster was last written.
- It is important because it is a hiding place examiners always check — slack space has been used to recover usernames, passwords, and other sensitive remnants that no longer appear anywhere in the active, visible file system.

**(b) Describe how the file allocation table and directory entries are updated during the file deletion process in the FAT file system. [2 marks]**
- On deletion, FAT does **not** erase the file's actual content.
- The OS replaces the **first character of the filename** in its directory entry with the hex byte **E5h** (marking the entry as deleted/available for reuse), and the clusters that were allocated to the file are released back to the File Allocation Table as **unallocated** (free).
- The data itself physically remains in those clusters until new data happens to overwrite them.

**(c) Explain the process to recover deleted files in the FAT file system. Discuss ONE (1) key challenge the investigator may face during this activity. [4 marks]**
**Process:**
- Scan the directory entries for ones flagged deleted (first byte = E5h) to recover the original filename/size/date minus the first character.
- Follow the FAT chain starting from the file's recorded first-cluster address to locate and reassemble its data clusters — if the FAT entries for those clusters haven't yet been reallocated to a new file, the full content can usually be recovered.
- If some clusters *have* been overwritten, carving/partial recovery is attempted instead.

**Key challenge:**
- Once a deleted file's clusters are reallocated and overwritten by a new file, that portion of the original data is permanently lost.
- Because the directory entry only preserves the *first* cluster address (not the full original chain), if the file was fragmented across non-contiguous clusters, the investigator may not be able to reliably reconstruct the correct cluster order once some chain-linking information has been overwritten.

### Question 3 — E-commerce Network Breach (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch05">📖 Related: Ch 8 — Network Forensics</a></div>

*Scenario: an e-commerce company's website displays unauthorized modifications and customer data is leaked; evidence must be collected from firewalls, internetworking devices, and victim computers.*

**(a) Discuss TWO (2) challenges the forensic investigator might face when collecting evidence from network devices and how to overcome the challenges. [8 marks]**
1. **Volatility of network state** — routers/switches/firewalls hold connection tables, ARP caches, and routing state in volatile memory that is lost on reboot or after a short timeout, and logs may be subject to **circular logging** (overwritten once a size/time limit is hit). *Overcome by:* prioritising live acquisition of volatile device state and exporting/backing up logs as early as possible, before any device is power-cycled or its log rotation overwrites the relevant window.
2. **Device diversity and limited built-in forensic support** — firewalls, switches, and routers come from many vendors with different log formats, storage limits, and command sets, and most are not designed with forensic acquisition in mind (unlike a PC, you often cannot create a full bit-stream image of a production router without taking it offline). *Overcome by:* working closely with the network/system administrator who knows each device's configuration, using each vendor's own export/logging tools to pull data in a documented, repeatable way, and using specialised log-analysis tools (e.g. Splunk) to handle the resulting large plain-text log files.

**(b) Explain the importance of standardized procedures in network forensics investigations with an example. [2 marks]**
- Standardised procedures ensure evidence from multiple different devices is collected, hashed, and documented the same consistent way every time — making results reproducible, comparable across devices, and defensible in court.
- **Example:** always imaging/exporting firewall logs *before* touching any victim computer, following a fixed order of volatility, ensures no team member accidentally captures a victim PC's RAM after the network evidence has already gone stale, keeping the whole evidence set internally consistent.

### Question 4 — CEO Fraud / Email Header Analysis (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch06">📖 Related: Ch 9 — Email & Social Media Forensics</a></div>

*Scenario: the HR manager of XYZ Sdn. Bhd. receives an email appearing to be from the company CEO requesting sensitive employee records; the email is suspected to be fraudulent.*

**(a) As one of the forensic investigators, explain how you can analyze the email header to determine the legitimacy of the email. [2 marks]**
- Open the full header (not just the preview) and read the `Received` chain from the **bottom up** (the earliest hop is listed last), checking whether each hop's sending domain/IP is consistent with the company's real mail infrastructure.
- Cross-check the `From`, `Reply-To`, and `Return-Path` addresses against each other, and check authentication results (SPF/DKIM/DMARC).
- Any mismatch, an unfamiliar relay server, or a failed authentication result strongly suggests the email did not genuinely come from the CEO.

**(b) Identify any TWO (2) critical pieces of information in the email header that can help trace the email's origin and detect spoofing. [4 marks]**
1. **`Received` headers (route/IP information)** — show every mail server hop the message passed through, including the originating IP address, letting investigators trace the message back toward its true source rather than the claimed one.
2. **`Reply-To` address compared against the `From` address** — a classic spoofing tell: the visible sender name/address may look legitimate (e.g. appearing to be the CEO), but a `Reply-To` pointing to a completely different, unrelated domain reveals that any reply would actually go to the attacker.

**(c) Highlight ONE (1) challenge associated with email forensics and how to overcome this challenge effectively. [4 marks]**
- **Challenge:** if the attacker used IP spoofing or routed the message through anonymising proxies/compromised relays, the header's apparent origin may not reflect the attacker's real location, making header analysis alone insufficient.
- **Overcoming it:** corroborate the header's claims with independent evidence — request the organisation's own mail-server and firewall logs for the same timestamp (which record the actual connecting IP at the receiving end, harder to spoof than header fields alone).
- Run the suspicious domain/IP through WHOIS and threat-intelligence sources, and where necessary obtain a legal order compelling the originating provider/CSP to disclose their own connection records.

### Question 5 — Mobile & USB Data Acquisition (Johan) (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch07">📖 Related: Ch 10 — Various Internet Forensics</a></div>

*Scenario: Johan, a forensic first responder, must choose data acquisition formats for a suspect's USB drive and mobile phone.*

**(a) Explain THREE (3) different types of data acquisition formats commonly used in digital forensics. Highlight the advantages and disadvantages of each format. [6 marks]**
1. **Disk-to-image file** — the most common method, creating a full bit-for-bit replica of the entire drive. *Advantage:* maximum flexibility — virtually any forensic tool can read it, and multiple copies can be made. *Disadvantage:* requires storage equal to (or greater than) the full size of the source device, which can be wasteful for a large drive when only specific data matters.
2. **Logical acquisition** — captures only specific files or file types relevant to the case (e.g. just the `.pst` mailbox, or just a phone's contacts/messages database). *Advantage:* much faster and smaller than a full image, well suited to large storage or tight time constraints. *Disadvantage:* anything outside the targeted files/file types — including deleted data in unallocated space — is missed entirely.
3. **Sparse acquisition** — like logical acquisition, but also captures fragments of unallocated (deleted) data. *Advantage:* recovers some deleted-data remnants without the time/storage cost of a full image. *Disadvantage:* still not a complete forensic copy of the device — some deleted/fragmented evidence outside the collected fragments can still be missed.

**(b) Discuss how Johan should choose the MOST suitable data acquisition format for the suspect USB drive and mobile phone. The considerations can cover tool compatibility, file size, and analysis requirements. [4 marks]**
- For the **USB drive** — a small, simple storage device — a full **disk-to-image** acquisition is both practical (low storage/time cost relative to its small capacity) and the most defensible, since it's compatible with virtually every forensic analysis tool and captures everything, including slack/unallocated space, for a complete review.
- For the **mobile phone** — Johan must first decide between a **logical acquisition** (extracting through the device's OS/file-system interface — faster, but limited to what the OS exposes, e.g. contacts, messages, call logs) and a **physical acquisition** (a full bit-for-bit image of the phone's physical memory — captures deleted data too, but requires manufacturer-specific tools/support and is not always possible on newer, more locked-down devices).
- Given that the case requires maintaining evidence integrity and compatibility with mobile forensic tools (e.g. Cellebrite/Oxygen/AXIOM), Johan should attempt a **physical acquisition** first if the device/tool combination supports it (maximises recoverable evidence, including deleted items).
- Fall back to a logical acquisition only if the phone's model/OS/encryption makes physical acquisition infeasible.

## Section C: Long Answer (1 question, 20 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch02-1">📖 Related: Ch 3 — Investigation Methodology</a></div>

*Scenario: law enforcement seizes a Windows desktop computer, a network printer, and a broadband router from the home of a suspect accused of online scam activity (fake documents, communication with victims). The Windows desktop was powered off when law enforcement arrived; only its hard disk is acquired for lab analysis.*

**(a) List the information that can be extracted from the network printer and broadband router. [2 marks]**
- **Network printer:** stored/spooled print job history (which may include recently printed fake documents matching the fraud), device logs of connection times, and in some models internal memory/cache of recent scan or print jobs.
- **Broadband router:** list of connected devices and their MAC/IP addresses (showing what else was on the suspect's network), DHCP lease logs, the router's WAN-side IP address (useful for an ISP request to correlate external communications), and connection/traffic logs showing inbound/outbound activity.

**(b) Since the Windows desktop was powered off when law enforcement arrived at the crime scene, the team decided to acquire only the desktop's hard disk for further analysis at the digital forensic lab. As digital forensic first responder, explain the steps and precautions the law enforcement should take to properly acquire the hard disk at the crime scene to ensure its integrity for forensic analysis. [8 marks]**
1. **Leave the computer off and photograph it** exactly as found (screen, cabling, surrounding area) before touching anything — do not power it on to "check" it.
2. **Disassemble the case carefully** to gain physical access to the hard disk, protecting all equipment from **static electricity and magnetic fields** throughout.
3. **Photograph the internal layout and label every cable/socket** before disconnecting anything, so the system (and the disk's original position/connections) can be reconstructed exactly if needed.
4. **Disconnect the hard disk properly** — via its power connector or data cable at the drive/motherboard — rather than yanking cables carelessly, to avoid physically damaging the drive or its data.
5. **Package the disk in an anti-static bag inside shock-resistant packaging**, ensure the **Chain of Custody** documentation is started and the Seizure List is signed by the responder and the property owner/suspect present.
6. **During transport**, avoid heat exposure and avoid touching the disk's physical surfaces/connectors; the evidence must not be left unattended in the vehicle at any point.
7. **At the lab, use a write-blocker** before connecting the disk to any analysis machine, then create a **bit-for-bit forensic image** (disk-to-image), and **hash it (MD5/SHA-1)** immediately, comparing against a hash of the original disk to confirm the copy is forensically identical — all steps logged in the chain of custody.

**(c) At the forensic lab, describe the logical steps for the forensic analyst when analyzing the file system and directory structure in the evidence from (b). Include methods for identifying and prioritizing the evidence to ensure a thorough investigation. [10 marks]**
1. **Work only on the verified image, never the original** — mount/load the hashed forensic image into the analysis tool (e.g. Autopsy, FTK, EnCase).
2. **Set the correct time zone** to match the suspect system before anything else, so every subsequent timestamp (file MAC times, registry entries) is interpreted correctly.
3. **Examine the partition table and file system type** (FAT/NTFS) to understand the overall layout, including any hidden/unallocated partitions.
4. **Identify the file system structures** relevant to the case — for NTFS, this means walking the **Master File Table (MFT)** for every file/directory record (including ones flagged for deletion); for FAT, walking directory entries and the File Allocation Table.
5. **Retrieve deleted files and unallocated space** using the tool's recovery features, and apply **data carving** (header/footer signature scanning) for files whose metadata is damaged or missing entirely — directly relevant here since the suspect created "fake documents," which may have been deleted after use.
6. **Build a MAC-time timeline** across the whole file system — this groups file creation/modification/access events chronologically, making it easy to spot a cluster of document-creation activity around the time a specific victim was contacted (cross-referenced against any recovered communication records).
7. **Prioritise evidence by relevance to the case objective**: run targeted **keyword searches** (victim names, scam-related terms, document templates) across files and the registry/recently-used lists first, rather than reviewing every file on the disk — this focuses limited analysis time on the artefacts most likely to directly prove fraudulent document creation and victim communication.
8. **Cross-check findings against the registry** (recently accessed files, installed applications used to create/edit the fake documents, USB history if documents were moved via external storage) to corroborate the file-system findings.
9. **Document every finding with its exact file path, hash, and MAC times** as it is identified, so each piece of evidence can later be presented and independently verified in the final report.
