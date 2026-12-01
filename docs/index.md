# TryHackMe — The Silverline Disclosure: Catching an Insider With Windows Artifacts

**A TryHackMe write-up by Badr Eddine BAKENA** · THM: \`Pedr0X\` · Windows DFIR · Premium room · approximately 60 minutes

> An analyst walks out on his last day, and something walks out with him. We don't have the stolen documents, a live system, or even the employee's account. We have a KAPE export. I used Windows artifacts to work out what Mercer touched, how he packaged it, where it went, and what he tried to remove afterwards.

!!! info "Room details"
    **Room:** [The Silverline Disclosure](https://tryhackme.com/room/thesilverlinedisclosure)  
    **Host:** \`FIN-WKS-014\`  
    **Account:** \`j.mercer\`  
    **Incident date:** August 21, 2026  
    **Focus:** Windows artifacts, user activity, browser forensics, deleted-file recovery

!!! warning "Spoiler note"
    This walkthrough explains the investigative process and shows the evidence. The consolidated answer list is on a separate [answer-key page](answer-key.md). Some screenshots naturally reveal individual findings, so this is not a completely spoiler-free version.

## The case

Silverline's Data Loss Prevention (DLP) system flagged an outbound file transfer from \`FIN-WKS-014\`, a shared server used by the finance department. The transfer happened on the last working day of an employee called \`j.mercer\`. The alert then sat in the SOC backlog for more than a week. By the time it was reviewed, Mercer's account had been closed.

Mercer was a financial analyst assigned to general accounting support. He had no business reason to open the \`Contracts\` folder, which was intended for the Contracts & Pricing team. A permissions review had spotted the access-control gap months earlier, but the remediation ticket was never actioned.

The client's legal team did not provide the business documents. That meant I had to work from the disk and registry artifacts, then recover the files if the evidence allowed it.

The investigation had ten questions. I mapped each one to the artifact most likely to answer it:

| # | What I needed to establish | Where I looked |
|---:|---|---|
| 1 | When Mercer accessed the restricted folder | ShellBags |
| 2 | The first out-of-scope file identified in the records | Jump Lists |
| 3–4 | The archive's name and staging directory | Recycle Bin metadata |
| 5 | His last Google search that day | Chrome History |
| 6 | The web transfer service and send time | Chrome Cookies |
| 7 | His last File Explorer search | \`WordWheelQuery\` |
| 8 | When Recent Items shortcuts were cleared | NTFS USN Journal |
| 9 | The archive's exact size | Recycle Bin \`$R\` file |
| 10 | Silverline's primary Talon competitor | Recovered cost proposal |

## 1. Preparing the evidence

The room provided a KAPE collection named \`FIN-WKS-014.zip\` on the analysis machine. I extracted it before starting the investigation. The resulting folder contained a copy of the \`C:\` drive and two CSV logs created during collection. Mercer's profile was under \`C\Users\j.mercer\`.

![The analysis VM desktop](assets/images/01-analyst-desktop.webp)

*The analysis machine with the KAPE archive on the desktop.*

![The extracted KAPE folder](assets/images/02-kape-export-extracted.webp)

*The extracted collection: the \`C\` directory and the KAPE collection logs.*

I kept the original collection intact and worked from the extracted evidence. For browser analysis, I later copied the Chrome databases to Kali rather than opening or modifying the originals in place.

### Tools used

| Tool | Why I used it |
|---|---|
| ShellBags Explorer | Review folders browsed by the user |
| JumpList Explorer | Identify files represented in recent-item lists |
| RBCmd | Parse Recycle Bin \`$I\` metadata |
| SQLite | Query Chrome History and Cookies |
| Registry Explorer | Inspect \`UsrClass.dat\` and \`NTUSER.DAT\` |
| MFTECmd | Parse the NTFS USN Journal |
| Timeline Explorer | Filter and correlate parsed CSV records |
| 7-Zip | Inspect and extract the recovered archive |

I preferred connecting to the lab over RDP because it made it easier to move copies of the browser databases to Kali. The command below uses placeholders for the lab IP and credentials; use the details shown in your own room session.

\`\`\`bash
xfreerdp3 /v:<LAB-MACHINE-IP> /u:<LAB-USERNAME> /p:'<LAB-PASSWORD>' \\
  /cert:ignore +clipboard /dynamic-resolution /drive:share,/tmp
\`\`\`

The \`/drive:share,/tmp\` option exposes Kali's \`/tmp\` directory inside the Windows VM as a shared drive called \`share\`. That came in handy when I needed to query Chrome's SQLite databases on Kali.

## 2. Finding the restricted-folder access

### First detour: KAPE's CopyLog

I started by searching KAPE's \`CopyLog.csv\` for \`Contracts\`. It returned three shortcut files named \`Contracts.lnk\`, which looked promising at first.

![Searching the CopyLog for Contracts](assets/images/rh1-copylog-contracts.webp)

*The three \`Contracts.lnk\` hits in the collection log.*

The problem was ownership: the shortcuts belonged to \`Administrator\`, \`r.kwan\`, and \`t.abara\`, not Mercer. The CopyLog records what KAPE copied during collection; it is not a log of everything the user did. I dropped that lead and moved to artifacts inside Mercer's own profile.

### ShellBags: checking the folder history

The artifact I needed was **ShellBags**. Windows stores folder-browsing information in the user's \`UsrClass.dat\` hive. I loaded:

\`\`\`text
C:\Users\j.mercer\AppData\Local\Microsoft\Windows\UsrClass.dat
\`\`\`

In ShellBags Explorer, I expanded the tree to:

\`\`\`text
C:\Finance\Shared\Contracts
\`\`\`

![Where ShellBags Explorer is located](assets/images/03-shellbags-tool-location.webp)

*ShellBags Explorer in the EZ Tools directory.*

I selected the \`Contracts\` entry and checked the **Summary** panel. There are several time fields in the main grid, including \`Last Interacted\`; those are not the field requested by the room. I used **Target timestamps → Last accessed on** in the Summary panel.

![ShellBags Summary for the Contracts folder](assets/images/04-q1-shellbags-contracts-summary.webp)

*The Summary panel shows the target's \`Last accessed on\` timestamp. The room asks for this field, not the main grid's interaction time.*

That gave me the timestamp for the restricted-folder access. The UI shows milliseconds as \`.000\`, which I omit when entering the answer in the room's requested format.

## 3. Identifying the first out-of-scope file

With the restricted directory identified, I moved to Mercer's Automatic Destinations Jump Lists. These files can preserve references to items opened through Windows applications, even when the original document is no longer available.

The folder is:

\`\`\`text
C:\Users\j.mercer\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations
\`\`\`

I opened JumpList Explorer, chose **File → Load jump lists**, selected all seven files, and loaded them together. Loading the full set avoided assuming in advance which application Mercer had used.

![JumpList Explorer location](assets/images/05-jumplist-tool-location.webp)

*JumpList Explorer in the EZ Tools directory.*

![Loading Mercer's Jump Lists](assets/images/06-load-jumplists.webp)

*All seven Automatic Destinations files selected for analysis.*

I reviewed the program entries and the \`Absolute Path\` values. The entry inside the restricted \`Contracts\` path pointed to \`Talon_SOW_signed.pdf\`.

![The Jump List entry for the Contracts document](assets/images/07-q2-jumplist-result.webp)

*The Absolute Path column identifies \`Talon_SOW_signed.pdf\` under the restricted Contracts directory.*

**A timestamp detail worth getting right:** the August 1, 2026 value visible in this Jump List view is the target file's own metadata. The recovered-files view shows the same August 1 file timestamp. It is not a reliable timestamp for Mercer's access on August 21, so I do **not** use it in the incident timeline. The Jump List is useful here to identify the file, not to assign it an August 1 user-access event.

## 4. Finding the archive and its staging directory

People rarely move sensitive documents one by one when they intend to transfer a collection. I looked for an archive, starting with \`.7z\` references in the KAPE \`CopyLog.csv\`.

![Searching the CopyLog for 7z files](assets/images/08-copylog-7z-search.webp)

*The \`.7z\` search points to entries in the Recycle Bin.*

The Recycle Bin uses a pair of files for deleted items:

- \`$I...\` stores metadata, including the original path, original size, and deletion time.
- \`$R...\` contains the actual file data.

The random suffix is not the original filename. The \`$I\` record is where the original name and path are preserved.

### Parsing the Recycle Bin with RBCmd

I located RBCmd in the EZ Tools folder. A quick way to open a terminal in that directory is to click the File Explorer address bar, type \`powershell\`, and press Enter.

![Opening a terminal from the RBCmd folder](assets/images/09-rbcmd-tool-location.webp)

*Launching PowerShell from the folder containing RBCmd.*

I ran RBCmd from PowerShell against Mercer's SID directory in the collected Recycle Bin. I used single quotes around the input path so PowerShell would not try to expand \`$Recycle\` as a variable:

\`\`\`powershell
.\\RBCmd.exe -d 'C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\$Recycle.Bin\S-1-5-21-1966530601-3185510712-10604624-1008' --csv C:\Users\DFIRUser\Desktop --csvf recycle.csv
\`\`\`

![RBCmd output identifying the deleted archive](assets/images/10-rbcmd-q3-q4-output.webp)

*RBCmd reports the original path, archive name, size, and deletion time.*

The \`File name\` line contains the original full path. Its final component gives the archive name; the preceding path gives the staging directory. RBCmd also reports the archive's size and deletion timestamp. It displayed an administrator-privileges warning, but still processed the one metadata file found in this directory.

## 5. Following the browser activity

The browser artifacts help connect the archive to the outbound transfer. Chrome keeps browsing history and cookies in separate SQLite databases, so I copied both files to Kali using the RDP shared drive.

The relevant paths in Mercer's profile were:

\`\`\`text
C:\Users\j.mercer\AppData\Local\Google\Chrome\User Data\Default\History
C:\Users\j.mercer\AppData\Local\Google\Chrome\User Data\Default\Network\Cookies
\`\`\`

![Copying the Chrome databases through the RDP share](assets/images/11-rdp-shared-drive.webp)

*The Windows VM can access the shared \`share\` drive exposed by the RDP session.*

![The copied databases on Kali](assets/images/12-chrome-db-on-kali.webp)

*The \`History\` and \`Cookies\` database copies on Kali.*

I copied rather than moved the source databases so the evidence in the KAPE collection remained untouched.

### Chrome History: the last Google search

I opened the copied History database with SQLite:

\`\`\`bash
sqlite3 History
\`\`\`

Chrome stores search terms in \`keyword_search_terms\` and links them to URL records in \`urls\`. I joined those tables and sorted by the most recent visit:

\`\`\`sql
SELECT
    datetime(u.last_visit_time / 1000000 - 11644473600, 'unixepoch') AS visit_utc,
    k.term,
    u.url
FROM keyword_search_terms AS k
JOIN urls AS u ON k.url_id = u.id
ORDER BY u.last_visit_time DESC;
\`\`\`

Chrome timestamps are stored as microseconds since 1601-01-01. The conversion in the query changes them into readable Unix time in UTC.

![Chrome History query results](assets/images/13-chrome-history-q5.webp)

*The newest Google query on the incident date appears at the top of the results.*

The most recent Google search on August 21 was the one I needed for this question.

### Chrome Cookies: confirming the send event

The History database showed that Mercer visited a file-transfer site, but a visit alone does not prove that a transfer was sent. I therefore checked the Cookies database for records associated with WeTransfer.

\`\`\`bash
sqlite3 Cookies
\`\`\`

\`\`\`sql
SELECT
    datetime(creation_utc / 1000000 - 11644473600, 'unixepoch') AS created_utc,
    host_key,
    name
FROM cookies
WHERE host_key LIKE '%wetransfer%'
ORDER BY creation_utc;
\`\`\`

![WeTransfer cookie query results](assets/images/14-chrome-cookies-q6.webp)

*The \`wt_sent\` cookie appears at the end of the sequence.*

The cookie names show a progression from initial site/session cookies to transfer-form cookies. The final relevant entry is named \`wt_sent\`. I used its **creation time**, not its last-access time: the latter only tells us when Chrome last read the cookie.

This gives us stronger evidence of a send action than browsing history alone.

## 6. Checking local search activity

### WordWheelQuery: the last File Explorer search

Windows Explorer keeps previous search terms in Mercer's \`NTUSER.DAT\` hive, under:

\`\`\`text
Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery
\`\`\`

I loaded \`C:\Users\j.mercer\NTUSER.DAT\` into Registry Explorer and navigated to \`WordWheelQuery\`.

![Registry Explorer location](assets/images/15-registry-explorer-location.webp)

*Registry Explorer in the EZ Tools directory.*

![Loading Mercer's NTUSER.DAT](assets/images/16-load-ntuser-dat.webp)

*Selecting the user's offline \`NTUSER.DAT\` hive.*

The \`MRUListEx\` value stores the search order. Registry Explorer decodes it into the **MRU Position** column, where position \`0\` is the most recent entry.

![WordWheelQuery entries](assets/images/17-wordwheelquery-q7.webp)

*The top entry has MRU Position 0 and is the latest File Explorer search.*

### Recent Items cleanup: checking the USN Journal

My first thought was to use the \`RecentDocs\` key in \`NTUSER.DAT\`. Registry Explorer showed deleted records under that key, but their timestamps represented when the records were last used—not when they were deleted.

![Deleted records under RecentDocs](assets/images/rh2-recentdocs-deleted-records.webp)

*The deleted \`RecentDocs\` records looked relevant, but their timestamps do not establish the cleanup time.*

There was still a useful detail in this view: the \`.7z\` entry identifies \`Q3_Docs.7z\` and shows an **Opened On** time. I keep that as a separate archive-open event; I do not use the deleted-key timestamps as the Recent Items cleanup time.

To find when the shortcuts were actually removed, I turned to the NTFS USN Journal at \`C:\$Extend\$J\`. The journal records file-system changes, including deletion events.

I parsed it with MFTECmd:

\`\`\`powershell
.\\MFTECmd.exe -f 'C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\$Extend\$J' --csv C:\Users\DFIRUser\Desktop --csvf usn.csv
\`\`\`

!!! note "PowerShell path handling"
    I used single quotes around the path so PowerShell would treat \`$J\` literally instead of trying to expand it as a variable.

![MFTECmd parsing the USN Journal](assets/images/18-mftecmd-usn-journal.webp)

*MFTECmd processes the journal and exports the records to CSV.*

The parser produced 122,681 entries. I opened \`usn.csv\` in Timeline Explorer, searched the \`Update Reasons\` field for \`FileDelete\`, and sorted by \`Update Timestamp\`.

![Opening the USN CSV in Timeline Explorer](assets/images/19-timeline-explorer-usn.webp)

*The parsed USN Journal loaded in Timeline Explorer.*

A burst of \`.lnk\` deletions appeared together in the same second. The filenames included shortcuts for \`Contracts\`, \`Q3_Docs.7z\`, \`FY26_Cost_Proposal_Draft\`, and other recently used items. That pattern is consistent with Mercer clearing the Recent Items list.

![The burst of shortcut deletions](assets/images/20-q8-usn-delete-burst.webp)

*The \`FileDelete\` records share the same update timestamp.*

The journal's \`Parent Path\` column is empty in this view, so I don't claim it independently resolves every shortcut's full path. The synchronized burst and the shortcut names are the relevant clues.

## 7. Recovering the deleted archive

The Recycle Bin metadata had identified the deleted archive, and the KAPE export still contained the corresponding \`$R\` file. The \`$I\` file held the metadata; the \`$R\` file held the archive's actual contents.

I listed the SID directory and checked the \`Length\` field:

\`\`\`powershell
Get-ChildItem -Force | Select-Object Name, Length
\`\`\`

The \`$R\` file was 27,923 bytes. This matched the size RBCmd had reported earlier, giving me two consistent records for the archive size.

I then copied the file out of the Recycle Bin directory:

\`\`\`powershell
Copy-Item -LiteralPath '.\\$RSCNEDU.7z' -Destination 'C:\Users\DFIRUser\Desktop\recovered.7z'
\`\`\`

![Listing and copying the Recycle Bin archive](assets/images/21-q9-recycle-bin-recovery.webp)

*The \`$R\` file's \`Length\` value is the exact size in bytes; the same file is copied for analysis.*

I used \`-LiteralPath\` and single quotes so PowerShell would treat the \`$R...\` filename literally rather than trying to expand it as a variable.

## 8. Opening the recovered files

I extracted \`recovered.7z\` with 7-Zip. It contained three business documents:

- \`FY26_Cost_Proposal_Draft\`
- \`Talon_Program_Pricing_v3.xlsx\`
- \`Talon_SOW_signed.pdf\`

![The files extracted from the recovered archive](assets/images/22-recovered-archive-files.webp)

*The recovered archive contains the cost proposal, pricing spreadsheet, and signed statement of work.*

I started with the pricing spreadsheet, but it contained line items rather than the competitor detail asked for by the room. The cost proposal was more useful. Its **Competitive Positioning** section identifies the primary competitor on the Talon program.

The public screenshot below has the competitor's name redacted. The answer itself is kept on the separate answer-key page.

![Redacted Competitive Positioning section](assets/images/23-q10-cost-proposal-redacted.webp)

*The recovered draft is marked Company Confidential — Proprietary and Not for external distribution.*

The document also contains Silverline's proposed price, internal walk-away floor, and references to its anticipated prime contractor and a parts supplier. Those are different roles; the question asks specifically for the **primary competitor**.

## 9. Reconstructing the incident

Once the artifacts are considered together, the activity becomes easier to follow. The table below includes only timestamps supported by the relevant artifact. The Jump List identifies the out-of-scope PDF, but the August 1 date displayed there belongs to the file's own metadata, so I have intentionally left its access time unspecified.

| Time (UTC) | Activity | Evidence |
|---|---|---|
| 14:14:36 | Restricted \`Contracts\` directory accessed | ShellBags Summary → \`Last accessed on\` |
| No reliable access time | \`Talon_SOW_signed.pdf\` identified in the restricted directory | Jump List \`Absolute Path\`; target dates are file metadata |
| 14:20:46 | Last Google search: a query about sending a large file | Chrome History |
| 14:21:52 | \`Q3_Docs.7z\` opened | \`RecentDocs\` → \`Opened On\` |
| 14:22:53 | Last File Explorer search | \`WordWheelQuery\`, MRU Position 0 |
| 14:23:07 | WeTransfer send event recorded | Chrome Cookies → \`wt_sent\` creation time |
| 14:23:23 | Burst of Recent Items shortcut deletions | USN Journal → \`FileDelete\` |
| 14:24:43 | Archive deleted | Recycle Bin \`$I\` metadata parsed by RBCmd |

The sequence matters more than any single artifact. ShellBags establishes access to a restricted directory. Jump Lists identify a document in that directory. Browser artifacts connect the activity to a file-transfer service, while the registry and USN Journal show local search and cleanup activity. Finally, the Recycle Bin preserves enough metadata—and the \`$R\` file preserves enough content—to recover the archive.

## 10. Artifact quick reference

| Question / objective | Artifact | Location | Tool |
|---|---|---|---|
| Folder navigation | ShellBags | \`UsrClass.dat\` | ShellBags Explorer |
| Recently opened files | Jump Lists | \`Recent\AutomaticDestinations\` | JumpList Explorer |
| Deleted-file metadata | Recycle Bin \`$I\` | \`$Recycle.Bin\<SID>\` | RBCmd |
| Deleted-file content | Recycle Bin \`$R\` | \`$Recycle.Bin\<SID>\` | PowerShell / 7-Zip |
| Web searches | Chrome History | \`Default\History\` | SQLite |
| Transfer-site activity | Chrome Cookies | \`Default\Network\Cookies\` | SQLite |
| Explorer searches | WordWheelQuery | \`NTUSER.DAT\` | Registry Explorer |
| File deletions | USN Journal | \`$Extend\$J\` | MFTECmd + Timeline Explorer |

## 11. MITRE ATT&CK references

These mappings describe the behaviours observed in this scenario; they are not a claim that malware or an external intrusion was involved.

| Observed behaviour | ATT&CK reference |
|---|---|
| Collecting/staging data in a local directory | [T1074.001 — Local Data Staging](https://attack.mitre.org/techniques/T1074/001/) |
| Packaging collected files with an archive utility | [T1560.001 — Archive via Utility](https://attack.mitre.org/techniques/T1560/001/) |
| Sending data through a web service | [T1567 — Exfiltration Over Web Service](https://attack.mitre.org/techniques/T1567/) |
| Deleting the archive and shortcut artifacts | [T1070.004 — File Deletion](https://attack.mitre.org/techniques/T1070/004/) |

## 12. What I took away from this room

1. **Least privilege matters.** A permissions gap that had already been identified—but never fixed—made this access possible.
2. **DLP alerts need an owner and a deadline.** A delayed review means lost context and a harder investigation.
3. **Cleanup leaves traces.** Clearing Recent Items created a burst of deletion events that remained visible in the USN Journal.
4. **Correlate artifacts instead of trusting one timestamp.** ShellBags, Jump Lists, browser databases, registry records, and NTFS metadata each answer different parts of the story.
5. **Recover the data when the question is about impact.** Metadata tells us what may have happened; the recovered archive showed what information was actually present.

## Final thoughts

I enjoyed this room because it sends you across several parts of Windows: ShellBags, Jump Lists, the Recycle Bin, browser databases, the registry, and the NTFS journal. None of them tells the whole story by itself. The useful part is connecting them without asking an artifact to prove more than it can.

Thanks for reading. The room is available on [TryHackMe — The Silverline Disclosure](https://tryhackme.com/room/thesilverlinedisclosure).

---

[Open the answer key (spoilers)](answer-key.md)
