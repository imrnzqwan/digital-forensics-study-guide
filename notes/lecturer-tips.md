# Lecturer's Tips — Cross-Checked Against 5 Past Papers

- The lecturer shared a slide of likely exam topics, plus a diagram comparing the two Static Acquisition methods (Using Software vs. Using Hardware).
- This page checks every tip on that slide against all 5 answered past papers (Sem 1 2023/24, Sem 2 2023/24, Sem 1 2024/25, Sem 1 2025/26, Sem 2 2025/26).
- Shows exactly which tips are proven, recurring territory — and which ones have **never been asked before**, which usually means they're new this time.

## ⚠️ Never Tested — Study These Extra Carefully

- **1. Distinguish computer forensics from digital forensics**
  - Zero hits across all 5 past papers.
  - It is Potential Exam Question #1 in [Chapter 1](#/chapter/ch01), so the content exists in your notes — it just hasn't been *asked* before:
    - **Computer forensics** — investigating computers specifically, using computer analysis techniques to find legal evidence.
    - **Digital forensics** — broader; covers computers plus any digital device (smartphones, flash drives, digital cameras, networks, hard drives, CDs, electronic files, email).
    - **Cyber forensics** — used nearly interchangeably with digital forensics.
    - All three share the same goals: identify, analyse, and reconstruct events; preserve evidence in its most original form; present court-admissible evidence.
  - Make sure you can answer it cold.
- **2. The role of crime scene (CS) sketching**
  - Zero hits across all 5 past papers — nothing in the past-paper record tests this at all.
  - This is the single biggest blind spot on the lecturer's list — from [Chapter 2A](#/chapter/ch02-0) (First Responder SOP):
    - Sketch the **plan of the premise** and the **location of the evidence**.
    - Purpose: to recreate/convey details of the scene to stakeholders later (investigators, court).
- Everything else on the slide has appeared — most of it repeatedly.

## Tip-by-Tip Breakdown

### 3. Internet forensics
Heavily tested, almost every semester:

- [Sem 1 2025/26](#/chapter/pastpaper-sem1) Section B Q1 — Mobile Device Forensics
  - **(a) Explain THREE (3) types of data crucial to collect on a mobile device. [6 marks]**
    1. **Communication records** (call logs, SMS/MMS, messaging-app chats) — reconstructs who the suspect communicated with and when.
    2. **Application artefacts** (installed app data/cache, chat-app databases, usage logs) — reveals activity not visible elsewhere.
    3. **Location/GPS data** (geotagged photos, location history, Wi-Fi logs) — places the device at specific locations/times.
  - **(b) MAIN challenge of extracting data from encrypted mobile devices. [2 marks]**
    - Modern devices bind the decryption key to secure hardware (Secure Enclave) and the user's passcode/biometrics.
    - Without that credential, investigators cannot decrypt the data directly.
    - Brute-forcing risks triggering an auto-wipe after a set number of failed attempts.
  - **(c) BEST tools for mobile data acquisition/analysis. [2 marks]**
    - **Cellebrite UFED** and/or **Magnet AXIOM** — wide device/OS support, parse app databases and cloud-synced artefacts automatically, court-validated.
- [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Section B Q1 — Cloud Forensics (full 10-mark question)
  - **(a) THREE (3) challenges collecting evidence in cloud environments. [6 marks]**
    1. **Jurisdiction and legal access** — a warrant for the suspect's own hardware doesn't authorise access to the CSP's systems; a separate court order aimed at the CSP is usually needed.
    2. **Limited visibility by service level** — SaaS gives only account/user logs, PaaS gives app+user logs, only IaaS gives full OS-level artefacts (RAM, disk image).
    3. **Reliance on the CSP's cooperation** — the investigator can't physically access the infrastructure, so acquisition depends on the CSP's own policies and willingness to assist.
  - **(b) Acquiring evidence from virtual cloud environments. [4 marks]**
    - Use **snapshots** (point-in-time copies of server state).
    - Recreate a server from each snapshot, image it, then hash/compare MAC times and file permissions **across** snapshots.
    - Differences reveal exactly which files changed and when — without seizing the CSP's physical hardware.
- [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Section B Q7 — Cloud Forensics (full 10-mark question) + MCQ9 on IoT identification-phase challenges
  - Same 3 cloud-evidence challenges and snapshot-acquisition approach as above (near-identical question reused across semesters).
  - **MCQ9 — significant challenge in IoT device investigation related to the identification phase?**
    - **Answer: C — The diverse range of device types, including smart refrigerators and coffee makers.** Identification is complicated by evidence sources that don't look like "computers" at all — different manufacturers, platforms, hardware.
- [Sem 2 2025/26](#/chapter/pastpaper-sem2) — MCQ on cloud-key/Secure Enclave encryption, Q4 "Mobile-to-Cloud Data Upload"
  - **MCQ13 — a chat app's database is encrypted but its "Key" file is missing from local storage. Most likely explanation?**
    - **Answer: B — The app uses a cloud-based key or a key stored in the device's Secure Enclave.** Many modern messaging apps don't keep the decryption key as a plain local file at all.
  - **Q4(a) Collecting mobile evidence to determine if confidential data was accessed/transferred. [5 marks]**
    - Isolate the device (Airplane Mode/Faraday bag), then extract with Cellebrite UFED/Magnet AXIOM/Oxygen Forensic Detective.
    - Extract the cloud-storage app's cache/database, auth tokens, app logs, browser history/cookies, Wi-Fi association logs, cached thumbnails.
  - **Q4(b) Analysing cloud logs/account activity to confirm upload/sharing/sync. [5 marks]**
    - Request the CSP's server-side logs (subpoena/legal process) — login IPs, timestamps, device IDs per session.
    - Review the account's upload/share/sync activity log and authorised-app/API-token list.
    - Cross-reference device identifiers/timestamps against the mobile device's own extracted data and company network logs.

### 4. Residual data, data remnants, file slack
Heavily, very directly tested:

- [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Q2(a) — *"Explain how slack space can contain remnants of deleted files"* — near-verbatim match to the lecturer's own phrasing
  - A file is allocated whole clusters, but its content rarely fills the last cluster exactly — the unused portion is **slack space**.
  - The OS doesn't zero out that leftover area, so it can still hold fragments of previously deleted files or leftover memory content.
  - Slack space has been used to recover usernames, passwords, and other sensitive remnants no longer visible in the active file system.
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) MCQ14 — slack space definition
  - *Given a 4 GB partition, 32 KB clusters, a 10 KB file — the remaining 22 KB is the ___?*
  - **Answer: A — Slack space.** The unused portion of a file's last cluster; can still hold leftover data from a previously deleted file.
- [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Q2 — file system analysis, mentions slack space + Recycle Bin remnants
  - **(a) THREE (3) primary components involved in examining file systems. [6 marks]** — file system structure/metadata (MFT/inode), timestamps (MAC times), and **allocated vs. unallocated space (including slack space)**.
  - **(b) TWO (2) examples of file system artefacts commonly targeted. [4 marks]**
    - **Windows Recycle Bin artefacts** — the `$R` (recovered content) and `$I` (original path/name/deletion time) file pairs.
    - **Slack space / unallocated clusters** — routinely examined for remnants of deleted files, including usernames/passwords.

### 5. Digital Evidence (DE) principles
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) Q3(b) — explain the admissibility principle
  - **Admissibility** is the rule governing whether evidence is legally allowed before a court — it must be relevant, authentic, and collected/handled per the rules of evidence (e.g. the Best Evidence Rule).
  - **Scenario that makes evidence inadmissible:** a broken chain of custody — e.g. the forensic image left unsealed/unlogged overnight before hashing — lets the defence argue it may have been altered.
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ15 — *"which principle ensures evidence isn't altered? → Integrity principle"*, explicitly distinguished from Chain of Custody documentation
  - **Answer: B — Integrity principle.** This is the *principle* (the "why"); chain of custody (A) is the *documentation trail* that proves integrity was maintained — don't confuse the two.

### 6. Chain of Custody (CoC)
The single most recurring topic on the lecturer's list — appears in **nearly every paper**:

- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) Q13, Q4(b)
  - **MCQ13 — why use a well-tested hardware write-blocking device?** **Answer: D — to prevent contamination to the evidence drive**, guaranteeing the source is never altered (the physical-integrity half of what a clean custody trail requires).
  - **Section B Q4(b) — the THREE (3) types of forensic report.** Examination Plan (outline for testimony), Preliminary Report (early-stage, areas not yet concluded), Full/Investigative Report (the complete formal report) — all of which rely on an intact custody trail to be credible.
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) Q3, Q11
  - **MCQ3 — why is documentation essential?** **Answer: B — it supports evidence admissibility in court.** Documentation (chain of custody, procedures followed, tools used) is what lets a court trust evidence wasn't tampered with.
  - **MCQ11 — presenting digital evidence in court, what's MOST important?** **Answer: B — ensuring the evidence chain of custody is properly maintained.** Without an intact chain of custody, evidence can be excluded no matter how good the technical analysis is.
- [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Q5(b) — choosing the acquisition format for a USB drive and mobile phone (a full custody trail is implicit in justifying tool/format choice for court-admissible evidence): disk-to-image for the USB drive (complete, tool-compatible); physical acquisition attempted first for the phone (maximises recoverable evidence), falling back to logical only if infeasible.
- [Sem 2 2025/26](#/chapter/pastpaper-sem2) Section C case study — the Daniel investigation explicitly bakes CoC into two phases:
  - **Preservation:** "...write-protect all storage; **open a chain-of-custody record immediately**."
  - **Presentation:** "compile a structured forensic report with numbered exhibits and hash values... **maintaining the chain of custody documentation from seizure through to the final report**."

### 7. When integrity is destroyed (e.g. browsing original files)
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) MCQ12 — first-responder golden rule: don't touch, run, or access anything on the original media
  - **Answer: A — Do not turn the computer off or on, run any programs, or attempt to access data on a computer.** The two most-cited first-responder mistakes (shutting off/rebooting, using native commands) both destroy volatile data and alter MAC times before anything is preserved.
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ4 — *"which action violates procedure? → analysing directly on original evidence media"* — exact match
  - **Answer: B — Performing analysis directly on the original evidence media.** Analysis must always be done on a verified forensic copy; the original stays untouched.
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ8 — verifying image integrity (hashing)
  - **Answer: B — Hash verification using MD5/SHA1 in FTK Imager.** Matching hash values before/after imaging proves the copy is identical to the original.

### 8. Mistakes in collection/analysis — authorization & write-blockers
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ2 — *"before collecting evidence, what must be confirmed? → legal authorisation/warrant obtained"* — direct match for the authorization half
  - **Answer: B — Legal authorisation or warrant is obtained.** Without lawful authority, any evidence collected risks being ruled inadmissible regardless of its technical quality.
- Write-blocker MCQ appears in **4 of the 5 papers**:
  - [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) MCQ13 — **Answer: D — prevent contamination to the evidence drive.**
  - [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) MCQ6 — **Answer: D — prevent contamination to the evidence drive.** A write-blocker physically guarantees no write command reaches the suspect drive during acquisition.
  - [Sem 2 2025/26](#/chapter/pastpaper-sem2) MCQ1 — **Answer: B — to ensure that no data is accidentally written to the original evidence media.** (Doesn't speed up imaging, decrypt BitLocker, or enable antivirus scans.)
  - Plus Section C tool-naming answers across multiple papers, e.g. [Sem 2 2025/26](#/chapter/pastpaper-sem2) Section C(b): *"Windows workstation: Image with a hardware write blocker + FTK Imager/EnCase..."*

### 9. Static Acquisition — Software vs. Hardware methods
The most heavily tested topic of all. The lecturer's diagram shows two methods:
- **Method 1 — Using Software**: Target Hard Disk → (write-blocked) → Imaging software on a forensic workstation
- **Method 2 — Using Hardware**: Target Hard Disk → dedicated Imaging Device (standalone hardware duplicator)

Past-paper coverage:

- Full Section B questions:
  - [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Q5 — three acquisition formats
    - **(a)** **Disk-to-image** (full bit-for-bit replica — flexible, but needs storage ≥ source size), **Logical acquisition** (only targeted files — fast, but misses everything outside them, including deleted data), **Sparse acquisition** (logical + some deleted fragments — a middle ground).
    - **(b)** For a USB drive, use disk-to-image (practical, universally compatible). For a mobile phone, attempt physical acquisition first (captures deleted data), falling back to logical only if infeasible.
  - [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Q1 — disk-to-image
    - **(a)** A disk-to-image file is a bit-for-bit replica of an entire drive — flexible, tool-compatible, lets examiners work on a verified copy while the original stays untouched.
    - **(b)** Two issues preventing creation: insufficient target storage, and bad sectors/physical damage causing read errors.
    - **(c)** When the source disk can't be retained (civil litigation discovery) — use a **logical acquisition** instead, collecting just the relevant files so the original can be returned to its owner.
- MCQs:
  - [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) MCQ1 — static acquisition best for a powered-off computer with no volatile data: **Answer: A — Static acquisition.**
  - MCQ2 — copying data from an older hard drive for backup: **Answer: B — disk-to-disk**, used when disk-to-image fails or is impractical on an older/incompatible drive.
  - MCQ4 — best acquisition method for an encrypted disk: **Answer: C — Live acquisition**, since the decryption key is only available while the OS is running.
  - [Sem 2 2025/26](#/chapter/pastpaper-sem2) MCQ8 — when is logical acquisition the ONLY feasible method? **Answer: B — when extracting from a live, encrypted cloud service API.**
  - [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) MCQ10 and [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) MCQ4 — forensic image purpose (same question reused across papers): **Answer: C — to capture a precise, unaltered copy of the entire storage media**, including unallocated and slack space.

### One more tip: question-reading order for Section C
- Read the sub-questions before you read the scenario(s).
- Read the scenario.
- Finally, read the questions again.
- Already built into the [Crash Course](#/chapter/crash-course)'s **Section C Strategy — Step by Step** section — it's step 1 there.

## Coverage At a Glance

| Lecturer's tip | Past-paper coverage |
|---|---|
| 1. Computer forensics vs digital forensics | ⚠️ Never asked |
| 2. Role of crime scene sketching | ⚠️ Never asked |
| 3. Internet forensics | ✅ Every semester |
| 4. Residual data / remnants / slack | ✅ Heavy, near-verbatim matches |
| 5. DE principles | ✅ Tested |
| 6. Chain of Custody | ✅ Most recurring topic |
| 7. Integrity destroyed by browsing originals | ✅ Tested, exact-match MCQs |
| 8. Authorization & write-blockers | ✅ Write-blocker MCQ in 4/5 papers |
| 9. Static acquisition (software/hardware) | ✅ Most heavily tested topic overall |
| Read sub-questions before scenario | ✅ Built into Section C Strategy |

**Bottom line:**
- 7 of the 9 content tips are proven, recurring exam territory — the chapter notes and past papers already cover them well.
- The two flagged with ⚠️ have never shown up in 5 papers' worth of history, which is exactly why the lecturer called them out.
- Treat them as the most likely source of a genuinely new question this semester.
