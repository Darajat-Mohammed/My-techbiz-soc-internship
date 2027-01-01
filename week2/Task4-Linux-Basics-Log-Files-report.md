# Week 2, Task 4: Linux Basics and Log Files (/var/log)

**Series:** Inside My SOC Internship  
**Programme:** TechBiz Academy SOC Analyst Internship, Cohort B-505  
**Reference:** TBS-INT-2026-4616  
**Author:** Darajat Mohammed  
**Date:** 26th December, 2026  
**Companion article:** [Hashnode](LINK_WHEN_PUBLISHED)

> **Series note:** This report documents method, reasoning, and verified lab work from my Linux log analysis task. Flags and quiz answers are omitted so TryHackMe rooms keep their learning value for other beginners.

---

## Objective

Build the Linux terminal and log-reading foundation required for SOC operations: navigating the filesystem, inspecting log files, searching with `grep`, streaming live logs with `tail -f`, and understanding how logs are formatted, collected, and preserved.

Core pillars:

1. **Linux navigation and file commands:** `ls`, `cd`, `pwd`, `cat`, `find`, `grep`.
2. **Shell operators:** `&`, `&&`, `>`, `>>`.
3. **Log files in `/var/log`:** `auth.log`, `syslog`, web and system logs, plus `grep` searches for failed logins.
4. **Log analysis fundamentals:** log types, formats, standards, NTP time sync, `rsyslog`, `logrotate`, and the analysis workflow.

---

## Scope and Ethics

All practical commands were run inside TryHackMe’s sandboxed Ubuntu/Linux environments and my isolated `SOC-Lab`. No external systems were touched. Flags and quiz answers are intentionally omitted.

---

## Environment

- Platform: TryHackMe (browser-based Linux machine)
- Rooms: **Linux Fundamentals Part 1**, **Intro to Logs**
- Tools and commands: `whoami`, `echo`, `ls`, `cd`, `pwd`, `cat`, `find`, `grep`, `tail`, `sudo -l`, `awk`, `sed`, `sort`, `uniq`, `sha256sum`
- Services reviewed: `rsyslog`, `logrotate`, Log Viewer

---

## Section 1: Linux Terminal Fundamentals

### Concept

Linux servers are managed from the terminal. SOC analysts use terminal commands constantly to inspect systems, search logs, and trace events.

| Command | Purpose | Practical Example |
|---|---|---|
| `whoami` | Show current user | Returned `tryhackme` |
| `echo` | Print text or write to files | Used with `>` and `>>` to create and append `thm` |
| `pwd` | Print current working directory | Verified current path |
| `ls` | List files and folders | Showed `access.log` and `folder1` to `folder4` |
| `cd` | Change directory | Moved into folders |
| `cat` | Display file contents | Read `thm` after appending |
| `find` | Search files by name | `find -name passwords.txt` |
| `grep` | Search inside files | `grep THM access.log` |
| `tail` | Show last lines or stream live | `tail -f /var/log/auth.log` |

### Shell Operators

- `&` runs a command in the background.
- `&&` runs the next command only if the first succeeds.
- `>` redirects output and overwrites the file.
- `>>` redirects output and appends to the file.

### What I did

1. Completed **TryHackMe Linux Fundamentals Part 1 (100%)**.
2. Ran `whoami`, `echo`, `ls`, `cd`, `pwd`, and `cat` in the lab terminal.
3. Used `echo "TryHackMe" > thm` and `echo "thm" >> thm`, then `cat thm` to confirm appending behaviour.
4. Used `grep THM access.log` to isolate a specific line in a web server log.

### What I learned

- Terminal navigation is faster than GUI browsing once practised.
- `grep` turns large log files into a focused view.
- `>` overwrites while `>>` appends; knowing the difference prevents accidental evidence loss.

---

## Section 2: /var/log Files and Failed Login Search

### Concept

Linux stores system, authentication, and application logs under `/var/log`.

| Log File / Path | Purpose | SOC Relevance |
|---|---|---|
| `/var/log/auth.log` (or `/var/log/secure`) | Authentication and authorisation events: SSH, sudo, PAM | Detect failed logins, brute-force SSH, privilege escalation |
| `/var/log/syslog` (or `/var/log/messages`) | General system and kernel messages | Troubleshoot services and system errors |
| `/var/log/kern.log` | Kernel messages | Driver issues, kernel panics, suspicious modules |
| `/var/log/dpkg.log` or `yum.log` | Package install and update history | Track newly installed software |
| `/var/log/cron` | Scheduled cron jobs | Spot malicious or unexpected scheduled tasks |
| `/var/log/apache2/access.log` and `error.log` | Web server requests and errors | Detect scanning, web exploits, odd status codes |
| `/var/log/audit/audit.log` | Audit daemon records | Deep system call and file access auditing |

### Failed Login Search with grep

Use the following commands to search authentication logs for failed login attempts:

    grep 'Failed' /var/log/auth.log
    grep 'Failed password' /var/log/auth.log
    grep 'Failed' /var/log/auth.log | grep 'root'
    tail -f /var/log/auth.log

- `grep 'Failed' /var/log/auth.log` isolates failed authentication attempts.
- Piping to `grep 'root'` narrows to root login failures.
- `tail -f /var/log/auth.log` streams new entries live during active triage.

### What I did

- Practised navigating to `/var/log` and inspecting `auth.log` / `syslog`.
- Ran `grep 'Failed' /var/log/auth.log` and filtered further with `grep 'root'`.
- Watched live logs with `tail -f /var/log/auth.log`.

### What I learned

- `auth.log` is the first place to look for login failures and privilege escalation on Linux.
- Combining `grep` filters reduces noise quickly.
- `tail -f` is the live-monitoring equivalent of watching an alert queue.

---

## Section 3: Log Types, Formats, and Standards

### Log Types

- Application, Audit, Security, Server, System, Network, Database, and Web Server logs.

### Log Formats

- **Semi-structured:** Syslog, Windows Event Log (EVTX).
- **Structured:** CSV, TSV, JSON, W3C Extended Log Format (ELF), XML.
- **Unstructured:** NCSA Common Log Format (CLF), NCSA Combined Log Format.

### Log Standards

- Common Event Expression (CEE), OWASP Logging Cheat Sheet, Syslog Protocol, NIST SP 800-92, plus cloud logging guidelines.

### Collection, Management, and Centralisation

- **NTP time synchronisation** keeps timestamps aligned across sources.
- **rsyslog** routes specific messages (for example `sshd`) into dedicated files.
- **logrotate** automates rotation, compression, and hashing of rotated logs for integrity and retention.
- Storage tiers: **Hot** (3 to 6 months), **Warm** (6 months to 2 years), **Cold** (2 to 5 years).

### Log Analysis Process

Data Sources -> Parsing -> Normalisation -> Sorting -> Classification -> Enrichment -> Correlation -> Visualisation -> Reporting.

### Practical Lab Work (Intro to Logs)

- Connected as `damianhall`, ran `sudo -l` to confirm delegated permissions for `rsyslog` and `logrotate`.
- Reviewed the handover note (`note.txt`) pointing to `/var/log/gitlab/nginx/access.log`.
- Used `awk`, `sed`, `grep`, `sort`, and `uniq` to parse and consolidate Nginx access, cron, sshd, and GitLab API JSON logs into one timeline.
- Reviewed the `logrotate` configuration for `98-websrv-02_sshd.conf`, which rotates daily, keeps 30 compressed copies, and stores SHA-256 hashes.

---

## Key Takeaways

| Concept | Operational Meaning |
|---|---|
| Terminal fluency | Fast navigation and file inspection during investigation |
| `grep` and `tail -f` | Isolate failed logins and stream live events |
| `/var/log/auth.log` | Primary Linux authentication evidence source |
| Log formats | Syslog, EVTX, CSV, JSON, XML, CLF for parsing |
| NTP sync | Ensures a coherent timeline across sources |
| `rsyslog` and `logrotate` | Centralise, rotate, compress, and hash logs |
| Analysis workflow | Parsing through reporting turns raw logs into intelligence |

---

## Lessons Learned

- A SOC analyst does not just read logs; they search, filter, correlate, and preserve them.
- `grep` and `tail -f` give immediate visibility before SIEM ingestion.
- File integrity (hashing) and time sync (NTP) are foundational to trustworthy evidence.
- Log analysis is a repeatable process, not guesswork.

---

## Evidence

- TryHackMe **Linux Fundamentals Part 1** completed at 100%.
- TryHackMe **Intro to Logs** completed at 100% (7 tasks, 96 points).
- Terminal practical: `whoami`, `ls`, `cat`, `grep THM access.log`.
- Intro to Logs lab: `sudo -l`, `note.txt`, `rsyslog` and `logrotate` configuration.

---

## Next Steps

- Week 2, Task 5: Windows Logs and Event Viewer (Event IDs 4624, 4625, 4688, 4720).
- Correlate Linux and Windows log timelines in the isolated `SOC-Lab`.

---

*Part of the Inside My SOC Internship series. Companion article on Hashnode, link: LINK_WHEN_PUBLISHED*

*Until then, keep exploring, keep experimenting, keep learning.*