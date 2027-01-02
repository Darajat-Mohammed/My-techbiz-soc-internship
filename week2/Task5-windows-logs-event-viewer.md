# Week 2, Task 5: Windows Logs & Event Viewer (Event IDs)

**Series:** Inside My SOC Internship  
**Programme:** TechBiz Academy SOC Analyst Internship, Cohort B-505  
**Reference:** TBS-INT-2026-4616  
**Author:** Darajat Mohammed  
**Date:** 28th December, 2026  
**Companion article:** [Hashnode](LINK_WHEN_PUBLISHED)

> **Series note:** This report documents method, reasoning, and verified lab work from my Windows log analysis task. Flags and quiz answers are omitted so TryHackMe rooms keep their learning value for other beginners.

---

## Objective

Understand Windows logging fundamentals for SOC operations: navigating Event Viewer, reading Security, System, and Application logs, identifying key Event IDs (4624, 4625, 4688, 4720), and analysing a failed logon event (4625) alongside practical investigation of a compromised Windows machine.

Core pillars:

1. **Event Viewer channels:** Application, Security, Setup, System, Forwarded Events.
2. **Key Event IDs:** 4624 successful logon, 4625 failed logon, 4688 process creation, 4720 user created, 4728/4732 group membership change.
3. **4625 analysis:** account name, logon type, failure reason, source IP, workstation, process info.
4. **Practical investigation:** Investigating Windows room using logs, scheduled tasks, user accounts, and system artefacts.

---

## Scope and Ethics

All practical work was completed inside TryHackMe's sandboxed Windows lab environment. No real external systems were touched. Quiz answers and flags are omitted.

---

## Environment

- Platform: TryHackMe (Windows Server 2019 Standard lab and Windows lab VM)
- Rooms: **Windows Fundamentals 1**, **Investigating Windows**
- Tools: Event Viewer (`eventvwr.msc`), Task Scheduler, `lusrmgr.msc`, Registry, Command Prompt, PowerShell
- Key concepts: Event IDs, log channels, logon types, persistence, privilege escalation

---

## Section 1: Windows Event Viewer and Log Channels

### Concept

Windows Event Viewer is the central console for viewing and filtering system, application, and security logs. The main Windows Logs channels are:

| Channel | What It Records | Lab Event Count |
|---|---|---|
| **Application** | Events logged by installed applications and programs | 305 |
| **Security** | Audit events: logons, privilege use, account changes, policy changes | 102,500+ |
| **Setup** | Installation and update events | 4 |
| **System** | OS, driver, kernel, and hardware events | 1,689 |
| **Forwarded Events** | Events collected from remote machines | 0 |

Security is the largest and most SOC-relevant channel in this lab because it records authentication and authorisation activity.

### What I did

1. Completed **TryHackMe Windows Fundamentals 1 (100%)**.
2. Opened Event Viewer and reviewed all Windows Logs channels.
3. Filtered the Security log for Event IDs 4624 and 4625.

### What I learned

- Security logs are the first place to look for login activity and privilege changes.
- Event Viewer's filter and XML details view let an analyst inspect exact fields quickly.
- Event volume can be large (over 100,000 Security events), which is why filtering and SIEM correlation are essential.

---

## Section 2: Table of 5 Important Event IDs

| Event ID | Log Name | Meaning / SOC Significance |
|---|---|---|
| **4624** | Security | Successful account logon. Tracks user authentication, logon type, source IP, and workstation name. |
| **4625** | Security | Failed account logon. Key indicator of brute-force attacks, password spraying, or invalid service accounts. |
| **4688** | Security | A new process has been created. Shows process name, parent process, and command line for detecting suspicious execution. |
| **4720** | Security | A user account was created. Monitors unauthorized persistence and rogue local or domain accounts. |
| **4728 or 4732** | Security | A member was added to a security-enabled global or local group. Detects privilege escalation into Administrators. |

---

## Section 3: Analyzing a Failed Logon Event (Event ID 4625)

### Concept

In the Security log, filtering by Event ID 4625 isolates failed logon attempts. Key fields an analyst inspects in the General and Details tabs:

- **Event ID and Timestamp:** Confirms when the failed attempt occurred.
- **Account Name / Subject:** Shows which username was targeted.
- **Logon Type:** Indicates how the logon was attempted (Type 3 = network, Type 10 = Remote Desktop / RDP, Type 2 = interactive console).
- **Failure Reason / Sub Status:** Explains why authentication failed (for example, bad username or bad password).
- **Source Network Address and Workstation Name:** Identifies the IP address or host from which the attempt originated.
- **Process Information:** Shows which process initiated the logon attempt.

### SOC Interpretation

A single 4625 may be a user typo, but multiple 4625 events for the same account from an external IP within seconds or minutes indicate a brute-force or RDP attack and should be correlated with 4624 or 4740 (account lockout).

### What I did

1. Filtered Security log for Event ID 4625.
2. Opened the General and Details tabs to inspect account name, logon type, failure reason, source IP, and process information.

### What I learned

- The Details tab is essential for seeing exact fields (Sub Status, Logon Type, Workstation Name) that General view summarises.
- Context matters: repeated 4625 from one IP is very different from one isolated typo.

---

## Section 4: Practical Investigation: Investigating Windows

### Concept

The Investigating Windows room provides a compromised Windows system that must be investigated through Event Viewer, Task Scheduler, local users/groups, Registry, and system files.

### What I did

1. Connected via RDP as Administrator and inspected system version and user logon history.
2. Reviewed Event Viewer Security logs to identify last logged-in users (including John and Jenny) and logon timestamps.
3. Checked Task Scheduler for malicious scheduled tasks configured to run a file daily and listen on a local port.
4. Used `lusrmgr.msc` to identify accounts with administrative privileges beyond the built-in Administrator.
5. Inspected files and tools for credential theft (Mimikatz), C2 server IP, uploaded web shell extension, opened ports, and DNS poisoning (hosts file/DNS modifications).

### What I learned

- Windows logs plus scheduled tasks plus account changes tell a coherent compromise story.
- Malicious persistence often hides in scheduled tasks and new privileged accounts.
- DNS poisoning leaves traces in the hosts file and DNS cache, which defenders should check during investigation.

---

## Key Takeaways

| Concept | Operational Meaning |
|---|---|
| Event Viewer channels | Application, Security, Setup, System, Forwarded Events |
| Event ID 4624 | Successful logon, tracks user, logon type, source IP |
| Event ID 4625 | Failed logon, brute-force and RDP attack indicator |
| Event ID 4688 | Process creation, command line and parent process |
| Event ID 4720 | User account created, persistence and rogue accounts |
| Event ID 4728/4732 | Group membership change, privilege escalation |
| 4625 analysis | Check account, logon type, failure reason, source IP, process |
| Investigating Windows | Correlates logs, tasks, accounts, DNS, and C2 artefacts |

---

## Lessons Learned

- Windows Security logs are the core of SOC triage on Windows estates.
- Event IDs must be memorised and understood in context, not just as numbers.
- A single event is rarely enough; correlation across Event Viewer, Task Scheduler, and account management reveals the full attack.
- Logon types and failure reasons help distinguish benign errors from brute-force activity.

---

## Evidence

- TryHackMe **Windows Fundamentals 1** completed at 100%.
- TryHackMe **Investigating Windows** completed at 100%.
- Event Viewer Security log filtered for 4624 and 4625.
- 4625 event details inspected (account name, logon type, failure reason, source IP, process info).

---

## Next Steps

- Week 2, Task 6: Understanding Logs & Log Analysis Basics (log types, formats, normal vs suspicious entries, baseline).
- Begin centralising Windows and Linux logs for SIEM ingestion in Week 4.

---

*Part of the Inside My SOC Internship series. Companion article on Hashnode, link: LINK_WHEN_PUBLISHED*

*Until then, keep exploring, keep experimenting, keep learning.*