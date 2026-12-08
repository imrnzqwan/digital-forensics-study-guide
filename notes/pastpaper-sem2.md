# Past Paper — Semester 2, 2025/2026 (Fully Answered)

CCSB5223 Computer Forensic · Final Examination · May 2026 · 100 marks · 2h30m

> This paper is noticeably more scenario/HOTS-based than Sem 1 — fewer "what is X" questions, more "given this situation, what's the best move." Read the reasoning, not just the letter.

## Section A: Multiple Choice (15 × 2 marks = 30 marks)

**1. PRIMARY reason for a hardware write-blocker during acquisition?**
**Answer: B — To ensure that no data is accidentally written to the original evidence media.**
- This is its entire purpose.
- It doesn't speed up imaging, decrypt BitLocker, or enable antivirus scans. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**2. BEST description of "Hashing" in a forensic investigation?**
**Answer: B — It serves as a unique digital fingerprint to verify evidence integrity.** Not compression, not encryption, not filename-hiding. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

**3. Suspect's laptop is logged into a hidden encrypted volume. Following Order of Volatility, MOST appropriate next step?**
**Answer: B — Perform a live memory (RAM) capture to secure encryption keys and active connections.**
- Pulling the plug or shutting down loses the decryption key held only in RAM — once lost, the encrypted volume may become permanently inaccessible.
- RAM must be captured *before* anything else here. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**4. Isolating an unlocked mobile phone found at a scene — BEST action?**
**Answer: B — Place it in a Faraday bag or enable Airplane Mode to prevent remote wiping.**
- Never power it off (loses volatile state, may trigger lock screen on reboot).
- Never connect it to any network.
- Never factory reset. <a class="ch-link ch-link--mini" href="#/chapter/ch02-2" title="Chapter 4: Digital Evidence">📖 Ch 4</a>

**5. Reconstructing a sequence of web-browsing activity from network packet captures — which tool?**
**Answer: C — Wireshark.** It's the only option among the four built to inspect network packet captures directly. <a class="ch-link ch-link--mini" href="#/chapter/ch05" title="Chapter 8: Network Forensics">📖 Ch 8</a>

**6. A report relies solely on "File Extension Analysis" to identify illegal content — MAJOR flaw?**
**Answer: B — It can be easily bypassed if a suspect renames an executable (.exe) to a document (.doc).** Extensions are just filenames; the actual file type is confirmed by checking the file's real signature/magic bytes, not its extension. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**7. A file matches a known "child abuse" hash, but the user claims malware planted it. How should a lead investigator evaluate this claim?**
**Answer: B — Cross-reference registry artefacts, prefetch files, and web history to establish user intent.** You neither dismiss a serious claim outright nor accept a hash match as automatically proving intent — you corroborate (or disprove) it with independent artefacts. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**8. When is Logical Acquisition the ONLY feasible method?**
**Answer: B — When extracting data from a live, encrypted cloud service API.** You cannot physically bit-image a remote cloud API — you can only pull the data the service's API/interface exposes to you, which is exactly what logical acquisition is. <a class="ch-link ch-link--mini" href="#/chapter/ch03" title="Chapter 6: Data Acquisition">📖 Ch 6</a>

**9. Prefetch shows `7zip.exe` run 5 minutes before seizure + large outbound transfer in network logs at the same time. MOST likely conclusion?**
**Answer: B — An employee was likely compressing and exfiltrating data.** The two independent artefacts (execution evidence + network evidence) corroborate each other. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**10. `USBSTOR` registry key shows entries for three different USB drives, but only one is present at the scene. What does this indicate?**
**Answer: B — Two additional unauthorized USB devices were previously connected to this PC.** `USBSTOR` records every device ever connected, regardless of whether it's currently plugged in. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**11. Phishing case: `X-Originating-IP` shows Russia, but `From` claims "Internal IT Support." Effect on your analysis?**
**Answer: B — It is a strong indicator of email spoofing and an external attack.** A claimed-internal sender should never originate from an external, geographically implausible IP. <a class="ch-link ch-link--mini" href="#/chapter/ch06" title="Chapter 9: Email & Social Media Forensics">📖 Ch 9</a>

**12. Hex editor shows a `.pdf` file whose first four bytes are `FF D8 FF E0`. What does this tell you?**
**Answer: B — The file is a JPEG image that has been intentionally misnamed.** `FF D8 FF E0` is the real JPEG/JFIF file signature — the extension is a lie; the content is a JPEG. <a class="ch-link ch-link--mini" href="#/chapter/ch04" title="Chapter 7: OS & Multimedia Forensics">📖 Ch 7</a>

**13. A chat app's database is encrypted but its "Key" file is missing from local storage. MOST likely explanation?**
**Answer: B — The app uses a cloud-based key or a key stored in the device's Secure Enclave.** Many modern messaging apps don't keep the decryption key as a plain local file at all — it's escrowed in secure hardware or the vendor's cloud, which is why it "appears missing" locally. <a class="ch-link ch-link--mini" href="#/chapter/ch07" title="Chapter 10: Various Internet Forensics">📖 Ch 10</a>

**14. Email header `Date` field is 2 hours ahead of the server's `Received` timestamp. What does this suggest?**
**Answer: B — The sender likely manually altered their local system clock to manipulate the timeline.** This is treated as a timeline-manipulation red flag in this course — always flag a `Date`/`Received` mismatch as suspicious rather than assuming an innocent timezone issue. <a class="ch-link ch-link--mini" href="#/chapter/ch06" title="Chapter 9: Email & Social Media Forensics">📖 Ch 9</a>

**15. Designing a Forensic Readiness Plan for a firm handling sensitive source code — which "Creation" step is most vital for prosecuting a future insider threat?**
**Answer: B — Implementing a centralized, write-only logging server for all endpoint activities.**
- Centralised, tamper-resistant (write-only) logs are what actually produce usable, trustworthy evidence later.
- An expensive workstation, an NDA, or standard antivirus don't, by themselves, create forensic evidence. <a class="ch-link ch-link--mini" href="#/chapter/ch02-1" title="Chapter 3: Investigation Methodology">📖 Ch 3</a>

## Section B: Subjective Questions (50 marks)

### Question 1 — Windows + Linux Dual-Boot Data Theft (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

*Scenario: deleted financial docs on Windows partition, USB device connected, unusual Linux login activity, archived files present.*

**(a) How would an investigator examine Windows to uncover evidence? [5 marks]**
- Examine the **`USBSTOR` registry key** to identify the connected USB device(s) — serial number, first/last connection time.
- **Recover the deleted financial documents** from the Recycle Bin / unallocated space, and check `$MFT`/file-system metadata for original creation/deletion timestamps, using tools like FTK Imager/Autopsy/EnCase.
- Check **Windows Event Logs** for logon/logoff activity, especially unusual or after-hours sessions.
- Check **Prefetch files, Jump Lists, LNK files and Shellbags** for evidence of which programs were run (e.g. an archiving tool) and which files/folders were recently accessed.
- Review **Recent Items and thumbnail cache** for further confirmation of file access right before deletion.

**(b) How would an investigator analyse Linux to find related evidence? [5 marks]**
- Review system logs (**`/var/log/auth.log`, `/var/log/syslog`**, and `wtmp`/`btmp`/`lastlog`) for login sessions and timestamps, correlating with the "unusual login activity" already flagged.
- Check **`~/.bash_history`** for commands actually typed — e.g. `scp`/`rsync`/`zip`/`tar` commands that would move or archive data.
- Check **inode timestamps** (mtime/atime/ctime) on the archived files found, to establish exactly when they were created/modified/accessed.
- Check **`dmesg`/udev logs** for device-connection history (corroborating the USB evidence found on the Windows side).
- Review **cron jobs and user account changes** for any scheduled or automated exfiltration mechanism.

### Question 2 — Network Forensics for a Suspected Data Breach (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch05">📖 Related: Ch 8 — Network Forensics</a></div>

**Explain FIVE (5) methods to analyse the network activity. [10 marks — 2 marks each]**
1. **Packet capture and deep inspection** (Wireshark/tcpdump) — examine protocol headers and payloads for signs of exfiltration: unusual protocols/ports, abnormally large transfers, encrypted tunnels to unfamiliar hosts.
2. **Flow/traffic analysis** (NetFlow/sFlow) — analyse connection metadata (volume, duration, destination) to spot abnormal patterns even without full payload capture.
3. **Firewall/IDS/IPS log correlation** (e.g. Snort/Suricata alerts) — check for triggered signatures of known-malicious traffic or anomaly-based detections around the time in question.
4. **DNS log analysis** — look for connections to newly-registered or suspicious domains, or signs of DNS tunnelling used as a covert exfiltration channel.
5. **Timeline correlation with host-based evidence** — cross-reference the network timestamps against endpoint logs (process execution, prefetch, logons) to build one coherent reconstruction, and geolocate/threat-intel the external destination IP to help attribute the breach.

### Question 3 — Phishing + Social Media Attacker Identification (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch06">📖 Related: Ch 9 — Email & Social Media Forensics</a></div>

**Explain FIVE (5) approaches to examine the phishing email and social media activity. [10 marks — 2 marks each]**
1. **Email header analysis** — trace the real originating IP and relay path, check SPF/DKIM/DMARC results to confirm spoofing.
2. **URL/link analysis in a sandboxed environment** — inspect the phishing link's actual destination, hosting infrastructure, WHOIS registrant details, and any redirect chain.
3. **Attachment/malware analysis** — if any attachment is present, detonate/analyse it in an isolated sandbox to extract indicators of compromise (hashes, embedded C2 domains).
4. **Social media platform forensics** — with proper legal process, obtain the platform's login history, IP addresses, and device information for the compromised account to identify the device/location used by the attacker.
5. **Threat intelligence correlation** — compare collected IOCs (IPs, domains, hashes) against known-campaign databases/OSINT to potentially attribute the attack, and check whether other employees were targeted the same way.

### Question 4 — Mobile-to-Cloud Data Upload (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch07">📖 Related: Ch 10 — Various Internet Forensics</a></div>

**(a) How can investigators collect mobile device evidence to determine if confidential data was accessed/transferred? [5 marks]**
- Isolate the device first (Airplane Mode/Faraday bag) to preserve its state, then perform logical/physical extraction with a tool such as Cellebrite UFED, Magnet AXIOM, or Oxygen Forensic Detective.
- Extract the installed cloud-storage app's local cache/database, and authentication tokens and app logs.
- Extract browser history/cookies showing access to the cloud site.
- Extract Wi-Fi association logs tying the device to the corporate network at the relevant times.
- Extract any locally cached thumbnails/copies of the uploaded files as corroborating evidence.

**(b) How can investigators analyse cloud logs/files/account activity to confirm upload/sharing/sync? [5 marks]**
- Request the cloud provider's server-side logs (via subpoena/legal process where the provider is overseas), which show login IPs, timestamps, and device identifiers for every session.
- Review the account's file upload/share/sync activity log for exact filenames and times.
- Check the account's authorised-app/API-token list for any unusual third-party access.
- Cross-reference the device identifiers and timestamps in the cloud account's logs against the mobile device's own extracted session data and the company's network access logs, to confirm the *same* device performed the upload during the suspected window.

### Question 5 — JPEG Hex Analysis (10 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch04">📖 Related: Ch 7 — OS & Multimedia Forensics</a></div>

*Figure 1 hex dump: `AA BB CC DD 00 10 4A 46 49 46 00 01 01 01 00 60 ... FF DB 00 43 ...`*

**Visualised — the first 4 bytes are what gives it away:**

<p style="margin:14px 0 4px;font-size:0.85rem;color:var(--text-dim);font-weight:600">🚩 Figure 1, as found on disk:</p>
<div class="hex-row">
  <div class="hex-byte bad">AA</div>
  <div class="hex-byte bad">BB</div>
  <div class="hex-byte bad">CC</div>
  <div class="hex-byte bad">DD</div>
  <div class="hex-byte">00</div>
  <div class="hex-byte">10</div>
  <div class="hex-byte">4A</div>
  <div class="hex-byte">46</div>
  <div class="hex-byte">49</div>
  <div class="hex-byte">46</div>
  <div class="hex-byte">…</div>
  <div class="hex-byte good">FF</div>
  <div class="hex-byte good">DB</div>
  <div class="hex-byte">00</div>
  <div class="hex-byte">43</div>
  <div class="hex-byte">…</div>
</div>
<p style="margin:14px 0 4px;font-size:0.85rem;color:var(--text-dim);font-weight:600">✅ What a valid JPEG must start with (SOI + APP0):</p>
<div class="hex-row">
  <div class="hex-byte good">FF</div>
  <div class="hex-byte good">D8</div>
  <div class="hex-byte good">FF</div>
  <div class="hex-byte good">E0</div>
</div>
<p style="margin:4px 0 14px;font-size:0.85rem;color:var(--text-dim)">Only the leading 4 bytes were swapped out — <code>JFIF</code> and the quantization-table marker <code>FF DB 00 43</code> survive untouched further in, which is why the file is recoverable rather than corrupted.</p>

**(a) How does metadata help determine whether a JPEG has been modified? [2 marks]**
- A standard JPEG carries structural markers at predictable positions (e.g. the `JFIF`/`EXIF` header right after the Start-of-Image marker).
- If these markers are missing, reordered, or inconsistent with the file's actual content/structure — or the file's declared type doesn't match its real signature — that mismatch is a strong indicator the file was deliberately edited or tampered with.

**(b) Based on Figure 1, identify TWO (2) anomalies. [3 marks — 1.5 each]**
1. A legitimate JPEG must begin with the **SOI + APP0 marker bytes `FF D8 FF E0`**. Here the file instead begins with **`AA BB CC DD`** — the correct starting magic bytes have been overwritten/replaced with non-standard bytes, so the file won't be recognised as a JPEG by normal tools/viewers.
2. Despite that, the **`JFIF` ASCII string and the quantization-table marker (`FF DB 00 43`)** still appear intact just a few bytes later. This shows the change was a small, deliberate edit to just the leading bytes (not random corruption of the whole file) — consistent with someone intentionally disguising/hiding the image rather than the file being accidentally damaged.

**(c) Analyse the significance of the JFIF header and how an examiner could use it to reconstruct/validate the original image. [5 marks]**
- The surviving `JFIF` string confirms this file was originally created as a standard **JPEG File Interchange Format** image, with its usual internal structure (APP0 metadata, quantization tables, Huffman tables, scan data) intact beyond the first few bytes.
- Because only the leading 4 bytes were altered (replacing the real `FF D8 FF E0` signature with `AA BB CC DD`) while the rest of the structure appears standard, an examiner can conclude the file is very likely **recoverable**.
- Using a hex editor, manually restore the correct SOI+APP0 bytes at the start of the file.
- Attempt to open it in an image viewer, or run it through forensic file-carving tools (e.g. Autopsy/Scalpel/PhotoRec, which search for valid JPEG headers and reconstruct images from them) to confirm the rest of the structure parses correctly.
- Successfully rendering the image is itself validation that the reconstruction worked and that this was a deliberate header-based concealment technique, not file corruption.

## Section C: Case Study — CyberTech Solutions / Mr. Daniel (20 marks)

<div class="ch-link-row"><a class="ch-link" href="#/chapter/ch02-1">📖 Related: Ch 3 — Investigation Methodology</a></div>

*Scenario: confidential source code leaked online two weeks before launch; Mr. Daniel (system engineer) is a suspect, with evidence spread across his Windows workstation, mobile device, network logs, and email.*

**(a) Apply a systematic investigation methodology across workstation, mobile, and network sources. [8 marks]**
1. **Identification** — identify every potential evidence source named in the case: the Windows workstation, Daniel's Android phone, firewall/network monitoring logs, and the email server logs.
2. **Preservation** — seize and isolate the workstation (prevent remote access/tampering) and the phone (Faraday bag/Airplane Mode to block a remote wipe); if either device is still running, capture volatile memory before powering down; write-protect all storage; open a chain-of-custody record immediately.
3. **Collection** — create a forensically sound bit-stream image of the workstation's drive using a hardware write blocker; perform logical/physical extraction of the mobile device; export the relevant firewall and email-server log ranges; hash every acquired image (MD5/SHA-256) to prove integrity.
4. **Examination** — process the images to recover the deleted ZIP archives, parse the registry (`USBSTOR`), Event Logs, and Prefetch entries; parse the phone's cloud app data and screenshots; filter the network logs down to the relevant time window and the external overseas IP.
5. **Analysis** — correlate timestamps **across all five evidence categories** (after-hours logons, USB connection times, file access-then-deletion times, archiving-tool execution, cloud site visits, outbound network transfer times, phone Wi-Fi connection times, email send times) into one unified timeline connecting Daniel to the leak.
6. **Presentation** — compile a structured forensic report with numbered exhibits and hash values for every artefact, written so it can withstand legal scrutiny, maintaining the chain of custody documentation from seizure through to the final report.

*(Key point to state explicitly: this methodology must be applied consistently to all three evidence types together — cross-validating workstation, mobile, and network findings against each other is what makes the case strong, not treating them as separate investigations.)*

**(b) Tools/techniques for each evidence source, with examples. [6 marks — 2 marks each]**
- **Windows workstation**: Image with a hardware write blocker + **FTK Imager/EnCase**; recover the deleted ZIP archives and examine file-system metadata with **Autopsy/EnCase**; parse the registry `USBSTOR` key with **RegRipper**; review logon events with **Event Log Explorer**; review **Prefetch** entries (e.g. with WinPrefetchView) for the archiving-tool execution evidence.
- **Mobile device**: Isolate with a Faraday bag, then perform logical/physical extraction with **Cellebrite UFED / Magnet AXIOM / Oxygen Forensic Detective** to recover the cloud app's data, the screenshots of design documents, and Wi-Fi connection timestamps.
- **Network/internet activity**: Inspect captured traffic with **Wireshark**; review **firewall/IDS logs** (e.g. Snort/pfSense) for the connection to the overseas IP; use **NetFlow analysis** for the outbound transfer volume/pattern; extract browser history and temporary internet files (cloud file-sharing site visits, uploaded-document fragments) with a browser-forensics tool or Autopsy's web-artefact module.

**(c) Reconstruct the sequence of events and outline the court-ready report. [6 marks]**
Build one chronological timeline:
- After-hours login (Event Logs)
- USB device connected (Registry)
- Confidential files accessed then deleted (file-system timestamps)
- Archiving tool executed (Prefetch)
- Deleted ZIP archives recovered (file carving)
- Cloud file-sharing site visited (browser history)
- Fragments of the uploaded documents found in temporary internet files
- Late-night large outbound encrypted transfer to the overseas IP (network/firewall logs)
- Phone connects to company Wi-Fi in the same window, holding the cloud app and screenshots of the design docs
- Emails sent to an unknown external contact with an encrypted attachment

**Visualised — the same chain, as a court-ready timeline:**

<div class="timeline">
  <div class="timeline-item"><div class="timeline-dot">1</div><div class="timeline-content"><b>After-hours login</b><span class="tl-sub">Event Logs — outside normal working hours</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">2</div><div class="timeline-content"><b>USB device connected</b><span class="tl-sub">Registry — USBSTOR key</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">3</div><div class="timeline-content"><b>Confidential files accessed, then deleted</b><span class="tl-sub">File-system timestamps</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">4</div><div class="timeline-content"><b>Archiving tool executed</b><span class="tl-sub">Prefetch entries</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">5</div><div class="timeline-content"><b>Deleted ZIP archives recovered</b><span class="tl-sub">File carving</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">6</div><div class="timeline-content"><b>Cloud file-sharing site visited</b><span class="tl-sub">Browser history + temporary internet files (document fragments)</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">7</div><div class="timeline-content"><b>Large encrypted outbound transfer, late night</b><span class="tl-sub">Network/firewall logs — overseas IP</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">8</div><div class="timeline-content"><b>Phone joins company Wi-Fi, same window</b><span class="tl-sub">Mobile extraction — holds cloud app + screenshots of the design docs</span></div></div>
  <div class="timeline-item"><div class="timeline-dot">9</div><div class="timeline-content"><b>Emails sent to unknown external contact</b><span class="tl-sub">Encrypted attachment</span></div></div>
</div>

- Because these are independent evidence sources (host, network, mobile, email) that all align to the same narrow time windows, they corroborate each other and support the conclusion that Daniel exfiltrated data through multiple channels.

For the **report**, structure it as:
- Executive Summary → Scope & Methodology → Evidence Collected (each item numbered as an exhibit, with its hash value) → Detailed Findings per source → Correlated Timeline (table or diagram) → Conclusion → Appendices (full logs/screenshots).
- Write findings in clear, largely non-technical language.
- Separate established **facts** from **inferences**.
- Back every claim with a specific exhibit reference.
- Have the report independently peer-reviewed (a QA step) before it is submitted — so it holds up under cross-examination in court.
