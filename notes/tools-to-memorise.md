# Tools You Need to Memorise

- Every forensic tool named across all 11 chapters, grouped by what it's used for.
- Section B/C questions regularly ask "name a tool used for X" or "give two examples of Y" — this page is the complete lookup table for exactly that.
- For the short "common exam-trap" version with wrong-answer warnings, see the [Crash Course](#/chapter/crash-course)'s Tool Cheat-Sheet.

## 💾 OS / Disk Forensic Suites

| Tool | What it does | Source |
|---|---|---|
| **FTK Imager** (AccessData) | Acquires/images evidence without altering the original; previews image contents; recovers deleted files; creates MD5/SHA-1 hashes | [Ch 2D](#/chapter/ch02-34), [Ch 3](#/chapter/ch03) |
| **EnCase** (Guidance Software) | Most popular commercial forensic suite; recovers evidence from hard drives; in-depth file analysis; unlocks encrypted evidence; supports triage analysis; also usable as a software write blocker | [Ch 2B](#/chapter/ch02-1), [Ch 2D](#/chapter/ch02-34) |
| **The Sleuth Kit (TSK)** | Library + command-line tools for investigating disk images (`ils`, `fls`, `mactime`), built by Brian Carrier | [Ch 1](#/chapter/ch01), [Ch 4](#/chapter/ch04) |
| **Autopsy** | GUI forensics platform built on top of The Sleuth Kit; also used to generate reports | [Ch 1](#/chapter/ch01), [Ch 8](#/chapter/ch08) |
| **X-Ways Forensics** | Disk cloning & imaging, collaborative analysis, write protection; reads `.dd` images, NTFS, ADS, and RAID arrays | [Ch 2D](#/chapter/ch02-34) |
| **ProDiscover Forensic** | Cross-platform (Windows/Mac/Linux); locates all data on a disk; protects evidence; extracts EXIF data from JPEGs; produces legal-quality reports; imports/exports `.dd` images | [Ch 2D](#/chapter/ch02-34) |
| **SANS SIFT** | Ubuntu-based DFIR (Digital Forensics & Incident Response) distribution; installed via the SIFT-CLI installer | [Ch 2D](#/chapter/ch02-34) |
| **SMART** (ASR Data) | Forensic suite that uses the Proprietary image format, alongside EnCase/FTK/X-Ways | [Ch 3](#/chapter/ch03) |
| **OSForensics** | Can capture memory and run from a USB drive during acquisition | [Ch 3](#/chapter/ch03) |

## 🧠 Memory (RAM) Forensics

| Tool | What it does | Source |
|---|---|---|
| **Volatility Framework** | Open-source Python memory-forensics tool; `imageinfo` gets the OS profile, `pslist` walks the EPROCESS list, `psscan` scans raw memory for hidden/rootkit processes (a mismatch between the two = rootkit sign); handles PTE lookups and KASLR | [Ch 2D](#/chapter/ch02-34), [Ch 4](#/chapter/ch04) |
| **winen.exe** (Guidance Software) | Host-based live memory capture | [Ch 4](#/chapter/ch04) |
| **MemoryDD** (Mantech) | Host-based live memory capture | [Ch 4](#/chapter/ch04) |
| **Belkasoft Live RAM Capturer** | Host-based live memory capture | [Ch 4](#/chapter/ch04) |
| **F-Response** (Agile Risk Management) | Remote memory acquisition — runs an agent on the suspect machine | [Ch 4](#/chapter/ch04) |

## 🌐 Network Forensics

| Tool | What it does | Source |
|---|---|---|
| **Wireshark** | GUI packet sniffer + analyser (built on Ethereal); most popular network traffic tool; live and offline capture; can decrypt VoIP, IPsec, SSL, WEP traffic | [Ch 2D](#/chapter/ch02-34), [Ch 5](#/chapter/ch05), [Ch 7](#/chapter/ch07) |
| **tcpdump** | Command-line packet analyser; native on Linux, runs on Windows via WinPcap (`windump`) | [Ch 5](#/chapter/ch05) |
| **tethereal** | CLI version of Ethereal/Wireshark, based on the same libpcap interface as tcpdump | [Ch 5](#/chapter/ch05) |
| **NetworkMiner** | Open-source, primarily Windows; **passive** sniffer — detects OSes, sessions, hostnames, open ports without putting traffic on the network | [Ch 5](#/chapter/ch05) |
| **Netdude** | Offline editor/analyser for large tcpdump capture files; RAM-efficient but no live capture | [Ch 5](#/chapter/ch05) |
| **tcpslice** | Extracts a specific time-slice from a capture file | [Ch 5](#/chapter/ch05) |
| **tcpreplay** | Replays captured traffic — used for IDS/IPS testing | [Ch 5](#/chapter/ch05) |
| **EtherApe** | Graphical, real-time view of network traffic | [Ch 5](#/chapter/ch05) |
| **Argus** | Lightweight flow metadata capture for long-term monitoring (vs. Wireshark's full payload capture) | [Ch 5](#/chapter/ch05) |

## 📱 Mobile & IoT Forensics

| Tool | What it does | Source |
|---|---|---|
| **AccessData FTK Imager** | Android logical acquisition and low-level analysis; recovers deleted text messages | [Ch 7](#/chapter/ch07) |
| **MacLockPick** | iPhone forensic tool | [Ch 7](#/chapter/ch07) |
| **Paraben Software (E3:DS)** | General mobile device + IoT device investigation; Paraben offers multiple packages | [Ch 7](#/chapter/ch07) |
| **DataPilot** | Collection of cables to interface with multiple phone brands (Nokia, Motorola, Ericsson, Samsung, etc.) | [Ch 7](#/chapter/ch07) |
| **Oxygen Forensic** | Mobile device forensics software installed as part of the acquisition workflow | [Ch 7](#/chapter/ch07) |
| **Magnet AXIOM** | Mobile device forensics software (also has a Cloud edition — see below) | [Ch 7](#/chapter/ch07) |

Ways to isolate a device from incoming signals (a past paper asked for any **two**):
- Airplane mode
- A paint can
- A **Faraday bag**
- Powering it off

## ☁️ Cloud Forensics

| Tool | What it does | Source |
|---|---|---|
| **F-Response for the Cloud** | Uses USB-forwarding techniques so non-remote-capable tools (e.g., X-Ways) can access remote cloud servers/storage | [Ch 7](#/chapter/ch07) |
| **Magnet AXIOM Cloud** | Collects data from the cloud, plus computers, files, and mobile devices | [Ch 7](#/chapter/ch07) |
| **EnCase Enterprise** | Collects data remotely from the guest OS layer; best for IaaS data, **not** snapshot data | [Ch 7](#/chapter/ch07) |
| **AccessData FTK** | Collects data remotely from the guest OS layer of the cloud | [Ch 7](#/chapter/ch07) |

Cloud snapshot analysis procedure:
- Re-create cloud servers from each snapshot
- Image each server
- Hash with MD5/SHA-1
- Compare hashes + MAC (Modified/Accessed/Created) times/permissions to see what changed

## 📧 Email & Social Media Forensics

| Tool | What it does | Source |
|---|---|---|
| **AccessData FTK** | Examines Outlook / Outlook Express evidence | [Ch 6](#/chapter/ch06) |
| **Paraben E-Mail Examiner (E3)** | Recovers several email formats | [Ch 6](#/chapter/ch06) |
| **DataNumen** | Recovery for Outlook / Outlook Express | [Ch 6](#/chapter/ch06) |
| **MailXaminer** | Handles multiple email formats and large data sets | [Ch 6](#/chapter/ch06) |
| **Fookes Aid4Mail & MailBag Assistant** | Outlook, Thunderbird, Eudora support | [Ch 6](#/chapter/ch06) |
| **MXToolBox** | Decodes email headers (useful for header-tampering / spoofing cases) | [Ch 6](#/chapter/ch06) |
| **FTK Social Analyzer** | Social media investigation, part of the AccessData FTK suite | [Ch 6](#/chapter/ch06) |
| **X1 Social Discovery** | Dedicated social media evidence collection/discovery tool | [Ch 6](#/chapter/ch06) |

## 🦠 Malware & Reverse Engineering

| Tool | What it does | Source |
|---|---|---|
| **Dependency Walker** | Most popular malware analysis tool; shows imported/exported functions in an EXE/DLL to understand what a malicious program does | [Ch 7](#/chapter/ch07) |
| **W32Dasm** (Win32DASM) | Win32 disassembler — converts executable machine code into readable assembly; no longer updated but still used for reverse engineering | [Ch 7](#/chapter/ch07) |
| **OllyDbg** | Debugger for reverse engineering; traces registers/stack/heap, recognises procedures/API calls/loops; can load and debug DLLs directly | [Ch 7](#/chapter/ch07) |

## 🔒 Write Blockers & Imaging Hardware

| Category | Examples | Source |
|---|---|---|
| Hardware write blockers | **Tableau**, **FastBloc** | [Ch 2B](#/chapter/ch02-1) |
| Software write blockers | **EnCase**, **FTK**, Windows Registry edit | [Ch 2B](#/chapter/ch02-1) |
| Imaging hardware duplicators | **Voom Hardcopy (3P)**, **Tableau TD2u** | [Ch 3](#/chapter/ch03) |
| Portable duplicators | **Pendua** (USB thumb-drive duplicator), **Kloner** (lightweight external duplicator) | [Ch 3](#/chapter/ch03) |
| Live CDs for acquisition | **DFLive**, **Helix**, **Kali** | [Ch 3](#/chapter/ch03) |
| Command-line imaging | **dd** (images only, no hashing) vs. **dcfldd** (images **and** hashes — the preferred Linux tool) | [Ch 3](#/chapter/ch03), [Ch 4](#/chapter/ch04) |

## 🔑 Hashing & Integrity Algorithms

| Algorithm | Length | Used for |
|---|---|---|
| **MD5** (Message Digest 5) | 32 hex characters (128-bit) | Most common integrity hash; verifies a copy matches the original |
| **SHA-1** (Secure Hash Algorithm) | 40 hex characters | Stronger alternative to MD5, also used for self-authentication of images |
| **SHA-256** | 64 hex characters | Mentioned in passing as a stronger SHA variant |
| **CRC32** | — | Used alongside MD5/SHA for validating raw-format acquisitions |
| **md5sum / sha1sum** | — | Linux command-line tools that generate the above hashes |

Procedure:
- Image the evidence
- Generate the hash
- Write/photograph the hash on the documentation form
- At the lab, match photos to the correct evidence item
- Original and copy hash values **must match** to prove integrity

## 🪟 Windows / Linux Artefact & Registry Tools

| Tool | What it does | Source |
|---|---|---|
| **RegRipper** | Open-source, Perl-script-based Windows Registry parser (e.g. reads the `USBSTOR` key for USB history) | [Ch 2D](#/chapter/ch02-34), [Crash Course](#/chapter/crash-course) |
| **PsLoggedOn** (PsTools) | Shows who is logged on locally and via resource/file sharing | [Ch 3](#/chapter/ch03) |
| **Resplendent Registrar** | Windows Registry editor/viewer | [Ch 3](#/chapter/ch03) |
| **ILS, FLS, MACtime** (Sleuth Kit utilities) | Generate MAC-time (Modified/Accessed/Created) timeline views from a disk image | [Ch 4](#/chapter/ch04) |
| **Foremost, Scalpel, Magic Rescue** | File carving — recover files from unallocated space by scanning for header/footer signatures, not relying on file-system metadata | [Ch 4](#/chapter/ch04) |
| **Recuva** | Data recovery — recovers files from damaged/newly formatted drives, finds traces of deleted files | [Ch 2B](#/chapter/ch02-1) |

## Quick-Memorise Table — One Tool, One Category

| Category | Must-know tool (if you only remember one) |
|---|---|
| OS / Disk suite | FTK Imager or EnCase |
| Memory | Volatility Framework |
| Network | Wireshark |
| Mobile | Paraben E3:DS (covers phones **and** IoT) |
| Cloud | Magnet AXIOM Cloud |
| Email | AccessData FTK |
| Social media | FTK Social Analyzer |
| Malware | Dependency Walker |
| Write blocker (hardware) | Tableau |
| Write blocker (software) | EnCase |
| Hashing | MD5 |
| Registry | RegRipper |
