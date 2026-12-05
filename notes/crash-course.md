# Crash Course — Start Here (Zero to Exam-Ready)

This page is for one situation: **you haven't opened the slides yet and the exam is close.** It's built directly from the actual **Semester 1 and Semester 2 (2025/2026)** past papers, so instead of guessing what to study, you're studying exactly what gets asked.

Read this page first (30–45 min), then drill the two **Past Year Papers** pages, then use the chapter pages only to fill gaps.

## The Exam Blueprint (same shape every semester)

Both real papers follow an identical structure — expect this again:

| Section | Format | Marks | What it actually tests |
|---|---|---|---|
| A | 15 MCQ | 30 | Recognising the *right tool/term* for a described situation — not memorising definitions word-for-word |
| B | 5 structured questions, each split into (a)/(b)/(c) | 50 | "Explain/Describe/Discuss N things" — mark allocation = (marks ÷ N) per point, so write exactly N clearly separated points |
| C | 1 big case study | 20 | Apply the full investigation methodology + name real tools to a messy, realistic scenario |

**Golden rule for Section B:** if it says "Explain THREE (3) reasons [6 marks]", that is **2 marks per reason**. Write exactly 3 labelled points (bold the keyword), 1–2 sentences each. Don't write one giant paragraph — markers scan for countable points.

**Golden rule for Section C:** always explicitly map evidence in the story → which **phase** (Identification/Preservation/Collection/Examination/Analysis/Presentation) it belongs to, and → which **named tool** you'd use. Case studies are marked on whether you *connect* the scenario details to real methodology, not generic theory.

## The 12 Things That Appear in Almost Every Paper

If you only have 1 hour, know these cold:

1. **The forensic process phases**: Identification → Preservation → Collection → Examination → Analysis → Presentation. "Preservation" = keeping evidence unaltered; "Presentation" = reporting/court. Both papers have an MCQ testing exactly this mapping.
2. **Chain of custody** — documented trail of who handled evidence, when, and how; must never have a gap, or the evidence can be thrown out in court.
3. **Order of volatility** (most → least volatile): **Cache → RAM → Paging/swap file → Hard disk → Remote logs → Archive media.** Tested directly in Sem 2 Q3 (hidden encrypted volume → capture RAM *before* anything else, because shutting down loses the encryption key).
4. **Hashing (MD5/SHA1/SHA256)** = a digital fingerprint to prove evidence integrity (hash before and after imaging must match). Never described as "encryption" or "compression" — that's a trap answer.
5. **Write blockers** — hardware/software that prevents ANY write to original evidence media during acquisition. Never used to "speed up imaging" or "decrypt" — that's a trap answer.
6. **Logical vs. Physical acquisition**:
   - *Physical* = bit-by-bit copy of the entire storage (can recover deleted/unallocated data) — needs direct hardware access.
   - *Logical* = copies only the live, visible file system (what the OS/API exposes) — this is the **only** option when you can't touch physical hardware, e.g. pulling files via a **cloud service API**.
7. **File signature / magic number analysis** beats trusting file extensions. A renamed `.exe → .doc` or `.jpg → .pdf.exe` is only caught by checking the actual header bytes (hex editor), not the extension. JPEG's real signature is `FF D8 FF E0` + ASCII `JFIF`.
8. **Mobile device isolation** — put the phone in a **Faraday bag** or **Airplane Mode** immediately, to block remote wipe/remote lock commands. Never turn it off first (loses volatile/RAM state and may trigger encryption lock) and never connect it to any network.
9. **Tool-to-task matching** (see table below) — this is the single most repeated MCQ pattern across both papers.
10. **Email header forensics** — look for: `Received-SPF: Fail`, a `From` domain that doesn't match the claimed sender, a `Reply-To` pointing to a totally different domain than `From`, an unresolvable/suspicious originating IP, and a `Date` header that doesn't line up with the server's `Received` timestamp (sign of clock tampering to fake a timeline).
11. **Ethics**: if you find personal/irrelevant material while examining evidence, you **exclude it from the report but still document that you found it** — you never delete it, share it, or publish it.
12. **Quality assurance / forensic readiness** are "why does this matter" essay questions — QA = accuracy, admissibility, reproducibility, credibility; Forensic readiness = an organisation pre-preparing (centralised logging, policies, trained staff) so that evidence is usable *before* an incident even happens.

## Tool Cheat-Sheet (memorise this table — it is tested every single paper)

| Tool | What it's actually for | Common wrong-answer trap |
|---|---|---|
| **FTK Imager** | Creating forensic images (bit-stream), hashing (MD5/SHA1), previewing/recovering deleted files | Confused with memory analysis |
| **EnCase / Autopsy / The Sleuth Kit (TSK)** | Full disk/file-system examination — deleted file recovery, file system metadata (created/modified times), registry, USB history | Confused with network tools |
| **Volatility** | Analysing a **RAM/memory dump** — running processes, network connections held in memory, injected code (`malfind`) | Mixed up with FTK Imager (which *captures* memory but Volatility *analyses* it) |
| **Wireshark** | Capturing/inspecting **network packets** — reconstructing browsing sessions, spotting suspicious traffic | Mixed up with Autopsy (disk, not network) |
| **Cellebrite UFED / Magnet AXIOM / Oxygen Forensic Detective** | **Mobile device** logical/physical extraction — app data, chat databases, cloud app artefacts | — |
| **RegRipper** | Parsing **Windows Registry** hives (e.g. `USBSTOR` key for USB history) | — |
| **Snort / firewall & IDS logs** | Network-based intrusion detection / log correlation | Confused with Wireshark (Snort = alerting on signatures, Wireshark = raw packet inspection) |
| **Nmap** | Network/port **scanning** — this is a *reconnaissance* tool, almost never the correct forensic-analysis answer in this course | Classic distractor in MCQs |
| **Cain & Abel / John the Ripper** | Password cracking — **not** evidence recovery or integrity tools | Classic distractor in MCQs |
| **Hex editor** | Viewing raw bytes of a file to check its real file signature vs. its extension | — |
| **StegExpose / zsteg / Steganography Studio** | Steganalysis — detecting hidden data inside image/audio/video files | — |

## Windows & Linux Artefacts — Quick Map

| Artefact | OS | What it tells you |
|---|---|---|
| `USBSTOR` registry key | Windows | Every USB storage device ever connected (serial numbers, first/last connected time) — even if the device isn't present now |
| Prefetch files | Windows | What programs were **executed** and roughly when (e.g. `7zip.exe` run 5 min before seizure + large outbound transfer = compressing data to exfiltrate it) |
| Event Logs | Windows | Logon/logoff times — after-hours logins are a red flag |
| Recycle Bin / `$MFT` | Windows | Deleted file recovery + original file timestamps |
| `/var/log/auth.log`, `wtmp`/`btmp`/`lastlog` | Linux | Login activity, session history |
| `~/.bash_history` | Linux | Commands actually typed — e.g. `scp`/`rsync`/`zip` used to move data out |
| inode timestamps (mtime/atime/ctime) | Linux | File access/modification evidence |

## Steganography vs. Digital Watermarking (always compared together)

- **Steganography**: goal is **secrecy** — hide that a message exists at all. Doesn't need to survive editing/compression.
- **Watermarking**: goal is **ownership/authentication** — the mark can be known to exist; it must be **robust** (survive compression, cropping, resaving) to still prove ownership later.

## How to Study From Here (recommended order)

1. **Today**: Read this Crash Course fully. Attempt the **Sem 1 past paper** cold (no notes) — see what you can already answer from common sense + this page.
2. Compare your attempt against the **Sem 1 model answers** page — note exactly which concepts you were shaky on.
3. Read the matching chapter pages for your weak spots (use the sidebar).
4. Attempt the **Sem 2 past paper** cold, then check against its model answers.
5. Final pass: run through **Flashcards** (all chapters) and the **Exam Question Bank** the night before.
