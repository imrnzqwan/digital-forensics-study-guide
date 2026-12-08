# Lecturer's Tips — Cross-Checked Against 5 Past Papers

The lecturer shared a slide of likely exam topics, plus a diagram comparing the two Static Acquisition methods (Using Software vs. Using Hardware). This page takes every tip on that slide and checks it against all 5 answered past papers (Sem 1 2023/24, Sem 2 2023/24, Sem 1 2024/25, Sem 1 2025/26, Sem 2 2025/26) so you know exactly which tips are proven, recurring territory — and which ones have **never been asked before**, which usually means they're new this time.

## ⚠️ Never Tested — Study These Extra Carefully

> **1. Distinguish computer forensics from digital forensics** — zero hits across all 5 past papers. It is Potential Exam Question #1 in [Chapter 1](#/chapter/ch01), so the content exists in your notes — it just hasn't been *asked* before. Make sure you can answer it cold.

> **2. The role of crime scene (CS) sketching** — zero hits across all 5 past papers. Nothing in the past-paper record tests this at all. This is the single biggest blind spot on the lecturer's list — review [Chapter 2A](#/chapter/ch02-0) (First Responder SOP) specifically for this.

Everything else on the slide has appeared — most of it repeatedly.

## Tip-by-Tip Breakdown

### 3. Internet forensics
Heavily tested, almost every semester:
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) Section B Q1 — Mobile Device Forensics
- [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Section B Q1 — Cloud Forensics (full 10-mark question)
- [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Section B Q7 — Cloud Forensics (full 10-mark question) + MCQ9 on IoT identification-phase challenges
- [Sem 2 2025/26](#/chapter/pastpaper-sem2) — MCQ on cloud-key/Secure Enclave encryption, Q4 "Mobile-to-Cloud Data Upload"

### 4. Residual data, data remnants, file slack
Heavily, very directly tested:
- [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Q2(a) — *"Explain how slack space can contain remnants of deleted files"* — near-verbatim match to the lecturer's own phrasing
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) MCQ14 — slack space definition
- [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Q2 — file system analysis, mentions slack space + Recycle Bin remnants

### 5. Digital Evidence (DE) principles
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) Q3(b) — explain the admissibility principle
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ15 — *"which principle ensures evidence isn't altered? → Integrity principle"*, explicitly distinguished from Chain of Custody documentation

### 6. Chain of Custody (CoC)
The single most recurring topic on the lecturer's list — appears in **nearly every paper**:
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) Q13, Q4(b)
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) Q3, Q11
- [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Q5(b)
- [Sem 2 2025/26](#/chapter/pastpaper-sem2) Section C case study

### 7. When integrity is destroyed (e.g. browsing original files)
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) MCQ12 — first-responder golden rule: don't touch, run, or access anything on the original media
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ4 — *"which action violates procedure? → analysing directly on original evidence media"* — exact match
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ8 — verifying image integrity (hashing)

### 8. Mistakes in collection/analysis — authorization & write-blockers
- [Sem 1 2025/26](#/chapter/pastpaper-sem1) MCQ2 — *"before collecting evidence, what must be confirmed? → legal authorisation/warrant obtained"* — direct match for the authorization half
- Write-blocker MCQ appears in **4 of the 5 papers**: [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) Q13, [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Q6, [Sem 2 2025/26](#/chapter/pastpaper-sem2) Q1, plus Section C tool-naming answers across multiple papers

### 9. Static Acquisition — Software vs. Hardware methods
The most heavily tested topic of all. The lecturer's diagram shows two methods:
- **Method 1 — Using Software**: Target Hard Disk → (write-blocked) → Imaging software on a forensic workstation
- **Method 2 — Using Hardware**: Target Hard Disk → dedicated Imaging Device (standalone hardware duplicator)

Past-paper coverage:
- Full Section B questions: [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Q5 (three acquisition formats), [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Q1 (disk-to-image)
- MCQs: [Sem 1 2024/25](#/chapter/pastpaper-sem1-2425) Q1 (static acquisition), Q2 (disk-to-disk), Q4 (live acquisition for an encrypted disk)
- [Sem 2 2025/26](#/chapter/pastpaper-sem2) Q8 — logical acquisition
- [Sem 1 2023/24](#/chapter/pastpaper-sem1-2324) Q10 and [Sem 2 2023/24](#/chapter/pastpaper-sem2-2324) Q4 — forensic image purpose

### One more tip: question-reading order for Section C
> *"Read the sub-questions before you read the scenario(s), then read the scenario, finally, read the questions again."*

This is already built into the [Crash Course](#/chapter/crash-course)'s **Section C Strategy — Step by Step** section — it's step 1 there.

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

**Bottom line:** 7 of the 9 content tips are proven, recurring exam territory — the chapter notes and past papers already cover them well. The two flagged with ⚠️ have never shown up in 5 papers' worth of history, which is exactly why the lecturer called them out — treat them as the most likely source of a genuinely new question this semester.
