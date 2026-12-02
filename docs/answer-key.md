---
title: "The Silverline Disclosure: Answers & Incident Timeline | TryHackMe"
description: "Verified answers and a source-attributed UTC timeline for the TryHackMe Silverline Disclosure Windows forensics investigation."
---

# Answer key — The Silverline Disclosure

!!! warning "Spoilers"
    This page contains the ten room answers. The main walkthrough keeps them separate so readers can follow the method first.

| # | Question | Answer |
|---:|---|---|
| 1 | When did `j.mercer` access the off-limits directory? | `2026-08-21 14:14:36` |
| 2 | What was the first file accessed outside his job scope? | `Talon_SOW_signed.pdf` |
| 3 | What archive did he create? | `Q3_Docs.7z` |
| 4 | Where did he stage it? | `C:\Users\j.mercer\Desktop` |
| 5 | What was his last Google search that day? | `how to send a large file` |
| 6 | Which service did he use, and when was the transfer sent? | `WeTransfer` — `2026-08-21 14:23:07` |
| 7 | What was his last File Explorer search? | `signed` |
| 8 | When did he clear Recent Items? | `2026-08-21 14:23:23` |
| 9 | What was the recovered archive size? | `27923` bytes |
| 10 | Who was Silverline's primary competitor on the Talon program? | `Halvorsen Systems` |

## Incident timeline

| Timestamp (UTC) | Event | Evidence and interpretation |
|---|---|---|
| `2026-08-21 14:14:36` | `Contracts` directory accessed | ShellBags Summary → `Target timestamps → Last accessed on` |
| No reliable event timestamp | `Talon_SOW_signed.pdf` identified | Jump List `Absolute Path`; the displayed August 1 timestamp belongs to the target file's own metadata |
| `2026-08-21 14:20:46` | Last Google search | Chrome History |
| `2026-08-21 14:21:52` | `Q3_Docs.7z` opened | `RecentDocs` → `Opened On` |
| `2026-08-21 14:22:53` | Last File Explorer search | `WordWheelQuery`, MRU Position 0 |
| `2026-08-21 14:23:07` | WeTransfer send event | Chrome Cookies → `wt_sent` creation time |
| `2026-08-21 14:23:23` | Recent Items shortcut deletion burst | USN Journal → `FileDelete` |
| `2026-08-21 14:24:43` | Archive deleted | Recycle Bin `$I` metadata parsed by RBCmd |

**Timestamp correction:** Do not use `2026-08-01 12:49:36` as the time Mercer opened `Talon_SOW_signed.pdf`. In the JumpList Explorer screenshot, that date is the target file's own metadata and matches the file date shown after archive extraction. The Jump List identifies the document, but it does not provide a reliable August 21 access time for it.
