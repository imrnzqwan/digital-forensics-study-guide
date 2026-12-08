# Crash Course — Start Here (Zero to Exam-Ready)

- This page is for one situation: **you haven't opened the slides yet and the exam is close.**
- Built directly from the actual **Semester 1 and Semester 2 (2025/2026)** past papers, so instead of guessing what to study, you're studying exactly what gets asked.
- Read this page first (30–45 min), then drill the **Past Year Papers** pages, then use the chapter pages only to fill gaps.

## The Exam Blueprint (same shape every semester)

Both real papers follow an identical structure — expect this again:

| Section | Format | Marks | What it actually tests |
|---|---|---|---|
| A | 15 MCQ | 30 | Recognising the *right tool/term* for a described situation — not memorising definitions word-for-word |
| B | 5 structured questions, each split into (a)/(b)/(c) | 50 | "Explain/Describe/Discuss N things" — mark allocation = (marks ÷ N) per point, so write exactly N clearly separated points |
| C | 1 big case study | 20 | Apply the full investigation methodology + name real tools to a messy, realistic scenario |

<div class="weight-bar">
  <div class="weight-seg" style="width:30%;background:#2563eb">A · 30</div>
  <div class="weight-seg" style="width:50%;background:#7c3aed">B · 50</div>
  <div class="weight-seg" style="width:20%;background:#f0b429">C · 20</div>
</div>
<div class="weight-legend">
  <span><i style="background:#2563eb"></i> Section A — MCQ (30 marks)</span>
  <span><i style="background:#7c3aed"></i> Section B — Structured (50 marks)</span>
  <span><i style="background:#f0b429"></i> Section C — Case study (20 marks)</span>
</div>

- Half the paper is Section B — that's where careful, countable-point writing wins or loses the most marks.

**Golden rule for Section B:**
- If it says "Explain THREE (3) reasons [6 marks]", that is **2 marks per reason**.
- Write exactly 3 labelled points (bold the keyword), 1–2 sentences each.
- Don't write one giant paragraph — markers scan for countable points.

**Golden rule for Section C:**
- Always explicitly map evidence in the story → which **phase** (Identification/Preservation/Collection/Examination/Analysis/Presentation) it belongs to, and → which **named tool** you'd use.
- Case studies are marked on whether you *connect* the scenario details to real methodology, not generic theory.
- See the full step-by-step strategy below.

## Section C Strategy — Step by Step

- Section C is always **one big scenario (20 marks)**, split into (a)/(b)/(c).
- The scenario changes every semester — cyber café, phishing email, seized devices, an insider leak — but the shape of what's actually being tested doesn't.

Work through it like this:

1. **Read the sub-questions (a)/(b)/(c) first — before you read the scenario paragraph.** This is the lecturer's own tip, and it works: once you know (b) is asking for "three network-level tools" or (c) wants you to "reconstruct the timeline," you read the scenario *actively*, hunting for the devices, people, and technical details each sub-part needs — instead of reading it once for general understanding and then having to re-read it to dig out specifics.
2. **Underline every concrete detail as you read the scenario**: named devices (laptop, router, phone, server), named people/roles, specific technology mentioned (cloud storage, webmail, USB, a particular OS), anything already powered on/off, any dates or times. Section C is marked on whether your answer *uses* these details, not on how much generic theory you can recite.
3. **Check the command word and mark allocation for each sub-part before writing** — same rule as Section B. "Discuss FOUR (4) challenges [8 marks]" = 2 marks per challenge = four clearly separated, bolded points, 1–2 sentences each. A sub-part worth 2–4 marks wants a short, direct answer (define/list); one worth 8–10 marks wants a fully worked, multi-point answer.
4. **Recognise which recurring Section C shape you're in, and answer in that shape:**
   - **Apply-the-methodology shape** — "apply a systematic investigation methodology," "explain the steps to acquire the evidence." Walk the six phases **Identification → Preservation → Collection → Examination → Analysis → Presentation** in order, explicitly labelling which phase each action belongs to.
   - **Name-the-tool shape** — "tools/techniques for each evidence source." Always name a **real tool** per evidence type — FTK Imager/EnCase for a disk image, Cellebrite UFED/Magnet AXIOM for a mobile device, Wireshark/firewall logs for network traffic, RegRipper for the registry. A correct description with no named tool loses marks here.
   - **Ethics/legal shape** — "evaluate privacy considerations," "propose recommendations." Anchor the answer in Malaysia's actual legal framework (**PDPA 2010** for personal data, an **Acceptable Use Policy** for consent/monitoring) instead of a generic "respect privacy" statement, and make each recommendation a concrete action (e.g. "post a CCTV/monitoring notice," "restrict log access to authorised staff only").
5. **Always close with the "so what."** Whatever the final sub-part asks — reconstruct a timeline, outline the report, recommend improvements — tie it explicitly back to the specific people/devices/events named in the scenario. A generic answer that would work for *any* case study is the single biggest way marks get lost in Section C.
6. **Budget your time.** Section C is 20% of the paper's marks — give it roughly 20% of your time (≈30 of 150 minutes, or 25 of 125). If you're running short, answer the highest-mark sub-part first; partial, clearly labelled points on every sub-part beat one perfect sub-part and two blank ones.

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

### Visualised: The Investigation Process (Point 1)

<div class="flow-diagram">
  <div class="flow-step"><div class="flow-icon">🔎</div><div class="flow-label">Identification</div><div class="flow-sub">spot the evidence</div></div>
  <span class="flow-arrow h-only">→</span><span class="flow-arrow v-only">↓</span>
  <div class="flow-step"><div class="flow-icon">🔒</div><div class="flow-label">Preservation</div><div class="flow-sub">keep it unaltered</div></div>
  <span class="flow-arrow h-only">→</span><span class="flow-arrow v-only">↓</span>
  <div class="flow-step"><div class="flow-icon">📥</div><div class="flow-label">Collection</div><div class="flow-sub">image / extract it</div></div>
  <span class="flow-arrow h-only">→</span><span class="flow-arrow v-only">↓</span>
  <div class="flow-step"><div class="flow-icon">🧪</div><div class="flow-label">Examination</div><div class="flow-sub">process the copy</div></div>
  <span class="flow-arrow h-only">→</span><span class="flow-arrow v-only">↓</span>
  <div class="flow-step"><div class="flow-icon">🧩</div><div class="flow-label">Analysis</div><div class="flow-sub">interpret findings</div></div>
  <span class="flow-arrow h-only">→</span><span class="flow-arrow v-only">↓</span>
  <div class="flow-step"><div class="flow-icon">📑</div><div class="flow-label">Presentation</div><div class="flow-sub">report / court</div></div>
</div>

### Visualised: Order of Volatility (Point 3)

Collect evidence top-to-bottom — the top disappears first:

<div class="pyramid">
  <div class="pyramid-level" style="width:40%;background:#b91c1c"><span class="lvl-num">1</span><b>Cache</b> — gone in milliseconds</div>
  <div class="pyramid-level" style="width:52%;background:#c2410c"><span class="lvl-num">2</span><b>RAM</b> — gone on power-off</div>
  <div class="pyramid-level" style="width:64%;background:#b45309"><span class="lvl-num">3</span><b>Paging / swap file</b> — rebuilt every reboot</div>
  <div class="pyramid-level" style="width:76%;background:#4d7c0f"><span class="lvl-num">4</span><b>Hard disk</b> — survives reboot</div>
  <div class="pyramid-level" style="width:88%;background:#0f766e"><span class="lvl-num">5</span><b>Remote logs</b> — survives local destruction</div>
  <div class="pyramid-level" style="width:100%;background:#1d4ed8"><span class="lvl-num">6</span><b>Archive media</b> — offline, most durable</div>
</div>

## Tool Cheat-Sheet (memorise this table — it is tested every single paper)

<div class="icon-grid">
  <div class="icon-card"><div class="icon-emoji">💾</div><div class="icon-name">FTK Imager</div><div class="icon-use">Image &amp; hash</div></div>
  <div class="icon-card"><div class="icon-emoji">🗄️</div><div class="icon-name">Autopsy / EnCase</div><div class="icon-use">Disk examination</div></div>
  <div class="icon-card"><div class="icon-emoji">🧠</div><div class="icon-name">Volatility</div><div class="icon-use">RAM analysis</div></div>
  <div class="icon-card"><div class="icon-emoji">📡</div><div class="icon-name">Wireshark</div><div class="icon-use">Packet capture</div></div>
  <div class="icon-card"><div class="icon-emoji">📱</div><div class="icon-name">Cellebrite / AXIOM</div><div class="icon-use">Mobile extraction</div></div>
  <div class="icon-card"><div class="icon-emoji">🔑</div><div class="icon-name">RegRipper</div><div class="icon-use">Registry parsing</div></div>
  <div class="icon-card"><div class="icon-emoji">🚨</div><div class="icon-name">Snort / IDS</div><div class="icon-use">Signature alerts</div></div>
  <div class="icon-card"><div class="icon-emoji">🔍</div><div class="icon-name">Hex editor</div><div class="icon-use">File signatures</div></div>
  <div class="icon-card"><div class="icon-emoji">🖼️</div><div class="icon-name">StegExpose</div><div class="icon-use">Steganalysis</div></div>
  <div class="icon-card"><div class="icon-emoji">🚫</div><div class="icon-name">Nmap</div><div class="icon-use">Trap — recon only</div></div>
  <div class="icon-card"><div class="icon-emoji">🚫</div><div class="icon-name">Cain &amp; Abel</div><div class="icon-use">Trap — password crack</div></div>
</div>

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

<div class="compare-grid">
  <div class="compare-card">
    <div class="compare-title">🙈 Steganography</div>
    <ul>
      <li><b>Goal:</b> secrecy — hide that a message exists at all</li>
      <li>Must be <b>imperceptible</b>, not necessarily tough</li>
      <li>Doesn't need to survive editing/compression</li>
      <li>Broken once anyone <i>suspects</i> it's there</li>
    </ul>
  </div>
  <div class="compare-card alt">
    <div class="compare-title">🏷️ Digital Watermarking</div>
    <ul>
      <li><b>Goal:</b> ownership / authentication — can be known to exist</li>
      <li>Must be <b>robust</b>, surviving compression/cropping/resaving</li>
      <li>Needs to still prove ownership after the file is reused</li>
      <li>Visible or invisible — either way, built to survive</li>
    </ul>
  </div>
</div>

## How to Study From Here (recommended order)

1. **Today**: Read this Crash Course fully. Attempt the **Sem 1 past paper** cold (no notes) — see what you can already answer from common sense + this page.
2. Compare your attempt against the **Sem 1 model answers** page — note exactly which concepts you were shaky on.
3. Read the matching chapter pages for your weak spots (use the sidebar).
4. Attempt the **Sem 2 past paper** cold, then check against its model answers.
5. Final pass: run through **Flashcards** (all chapters) and the **Exam Question Bank** the night before.
