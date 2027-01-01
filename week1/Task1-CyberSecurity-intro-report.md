# Week 1, Task 1: Cyber Security Foundations and the Architecture of a SOC

**Series:** Inside my SOC Internship: From Zero to Analyst  
**Programme:** TechBiz Academy SOC Analyst Internship, Cohort B-505  
**Reference:** TBS-INT-2026-4616  
**Author:** Darajat Mohammed  
**Date:** 20th December, 2026  
**Companion article:** [Hashnode]((https://darajat.hashnode.dev/what-a-soc-analyst-actually-does-before-the-breach))

> **Series note:** This is the first entry in my internship series. Each report documents method, reasoning, and verified lab work so future readers and beginners can follow the same path. No flags or quiz answers are included where they would spoil a TryHackMe room.

---

## Objective

Establish a solid, practical foundation in defensive cyber security and Security Operations Center (SOC) work, while understanding the offensive perspective that SOC analysts must recognise.

Three core pillars:

1. **Security fundamentals:** CIA Triad, DAD Triad, vulnerability vs threat vs risk, and core security principles.
2. **SOC operations:** what a SOC is, why it exists, the 5 Ws of triage, and the L1/L2/L3 analyst structure.
3. **Offensive context:** penetration testing ethics, Rules of Engagement, and methodology, so defenders can recognise attacker stages in logs and alerts.

---

## Scope and Ethics

All practical work was completed inside TryHackMe’s sandboxed labs and an internal SOC simulation. No real external systems were touched. Quiz answers and flags are omitted so the rooms retain their learning value for other beginners. This is a study artefact, not a solution key.

---

## Environment

- Platform: TryHackMe (browser-based labs)
- Rooms: **Security Principles**, **Pentesting Fundamentals**
- Practical simulation: ACME guided penetration testing exercise, L1 alert triage scenario
- Tools and concepts: CIA/DAD models, Bell-LaPadula, Biba, defence-in-depth, Zero Trust, ROE, 5 Ws triage

---

## Section 1: Security Fundamentals

### Concept

Before monitoring or defending a system, we need a shared language for what “secure” actually means. The **CIA Triad** provides that language:

- **Confidentiality:** data is accessible only to authorised users.
- **Integrity:** data remains accurate and protected from unauthorised alteration.
- **Availability:** systems and data are accessible when authorised users need them.

Its adversarial mirror is the **DAD Triad**:

- **Disclosure** attacks Confidentiality.
- **Alteration** attacks Integrity.
- **Destruction / Denial** attacks Availability.

Security extends beyond CIA to **Authenticity** (the data is from the claimed source) and **Non-repudiation** (the source cannot deny producing it).

### Threat, Vulnerability, and Risk

These terms are often conflated, which causes poor prioritisation:

| Term | Precise Meaning | Example |
|---|---|---|
| **Vulnerability** | A weakness in design, implementation, or configuration that can be exploited | An unpatched web server |
| **Threat** | A potential actor or danger capable of exploiting a weakness | Attackers scanning for that specific flaw |
| **Risk** | Likelihood of exploitation multiplied by business impact | High risk because the server holds the customer database |

*Key rule:* Risk is a function of likelihood and impact, not vulnerability severity alone.

### Core Security Models and Principles (from TryHackMe Security Principles)

- **Bell-LaPadula:** protects confidentiality. “No read up, no write down.”
- **Biba:** protects integrity. “No read down, no write up.”
- **Clark-Wilson:** protects integrity through constrained data items and approved transformation procedures.
- **Defence-in-Depth:** multiple independent layers of controls.
- **Zero Trust:** never trust, always verify; every access request is authenticated and authorised.
- **Trust but Verify:** trust is acceptable operationally, but logging and verification are mandatory.

### What I did

1. Completed **TryHackMe Security Principles (100%)**.
2. Studied the CIA and DAD triads, Parkerian Hexad, Bell-LaPadula, Biba, Clark-Wilson, Defence-in-Depth, Zero Trust, and threat versus risk.
3. Verified understanding through the room’s quiz scenarios (for example, identifying that verifying a cheque signature checks **Integrity**, and that “no read down” belongs to the **Biba** model).

### What I learned

- Security is a balance, not a checklist. Pushing confidentiality to the extreme can hurt availability, and vice versa.
- “Zero Trust” is not a product; it is an architectural mindset that removes implicit trust based on network location.
- Knowing the exact difference between vulnerability, threat, and risk is what allows an SOC analyst to prioritise the right alerts.

---

## Section 2: What is a SOC and How It Operates

### Concept

A **Security Operations Center (SOC)** is a dedicated team and facility responsible for continuous **24/7 monitoring, detection, investigation, and response** to cyber threats.

A SOC is built on three interdependent pillars:

1. **People:** tiered analysts, engineers, managers, and leadership.
2. **Process:** structured triage, escalation, incident response, and documentation.
3. **Technology:** SIEM, EDR, firewalls, and supporting detection tooling.

Technology without process creates alert fatigue. Process without people becomes dead documentation. People without technology operate blind.

### SOC Analyst Tiers

| Tier / Role | Core Responsibility | Typical Activities |
|---|---|---|
| **L1 Analyst (Triage)** | First responder to alerts | Reviews alert queue, applies the 5 Ws, filters false positives, escalates genuine threats |
| **L2 Analyst (Investigation)** | Deep investigation | Correlates logs across systems, analyses malware/traffic, manages active incidents |
| **L3 Analyst / Threat Hunter** | Proactive defence | Hypothesis-driven threat hunting, advanced forensics, detection rule tuning, major incident response |
| **Incident Responder** | End-to-end incident handling | Containment, eradication, recovery, post-incident review (NIST phases) |
| **Threat Hunter** | Find undetected adversaries | Hunts based on intelligence and hypotheses before alerts trigger |
| **Security / Detection Engineer** | Build detection capability | Develops SIEM queries, maintains tools, improves signal quality |
| **SOC Manager / CISO** | Leadership and strategy | Manages team, reports risk to executives, owns security strategy |

### The 5 Ws of Alert Triage

1. **What** happened?
2. **When** did it happen?
3. **Where** did it happen?
4. **Who** is involved?
5. **Why** did it happen?

### What I did

1. Studied SOC structure and the operational role of L1, L2, and L3 analysts.
2. Walked through a simulated **L1 alert triage** scenario where a “Port scanning activity” alert was raised.
3. Investigated raw SIEM logs using the 5 Ws and determined that the scan came from the internal vulnerability assessment team, not an external attacker.

### What I learned

- The first job of an L1 analyst is to separate signal from noise quickly and consistently.
- The 5 Ws framework turns raw telemetry into a coherent narrative.
- SOC work is not about memorising commands; it is about asking the right questions of the data.

---

## Section 3: Blue Team vs Red Team

| Dimension | Blue Team | Red Team |
|---|---|---|
| **Objective** | Defend, detect, respond | Simulate real adversaries to find weaknesses |
| **Methods** | Monitoring, SIEM analysis, triage, hardening, incident response | Pentesting, exploitation, social engineering, evasion |
| **Output** | Detection rules, incident reports, stronger controls | Pentest reports, attack paths, remediation guidance |

Both teams are necessary. Red Team identifies weaknesses; Blue Team turns those findings into durable defensive improvements. Purple-team exercises combine both perspectives.

---

## Section 4: Offensive Context and Penetration Testing Ethics

### Concept

A penetration test is an **authorised audit** of security controls agreed with the system owner. Anything outside that agreement is unauthorised.

### Hacker Categories

| Category | Motivation / Legality | Example |
|---|---|---|
| **White Hat** | Authorised, ethical | Pentester under a signed engagement |
| **Grey Hat** | Mixed; may act without authorisation but with benign intent | Taking down a scam site |
| **Black Hat** | Criminal intent | Ransomware operators |

### Rules of Engagement (ROE)

Every legitimate engagement is governed by an ROE with three sections:

1. **Permission:** explicit legal authorisation.
2. **Test Scope:** specific systems or networks in scope.
3. **Rules:** permitted and prohibited techniques.

### Methodology and Stages

1. **Information Gathering (OSINT):** passive public information collection.
2. **Enumeration / Scanning:** active discovery of services, hosts, and accounts.
3. **Exploitation:** leveraging a vulnerability to gain access.
4. **Privilege Escalation:** expanding access horizontally or vertically.
5. **Post-Exploitation:** pivoting, data collection, covering tracks, and reporting.

Frameworks studied: OSSTMM, OWASP, NIST CSF, and NCSC CAF.

### Testing Scopes

| Scope | Knowledge Given | Typical Use |
|---|---|---|
| **Black-Box** | None | Simulates external attacker; longer recon |
| **Grey-Box** | Partial | Most common; balances realism and efficiency |
| **White-Box** | Full | Deep internal validation |

### What I did

1. Completed **TryHackMe Pentesting Fundamentals (100%)**.
2. Studied ROE, White/Grey/Black hat ethics, methodologies, and testing scopes.
3. Completed the guided **ACME penetration testing practical**, from information gathering and scanning `96.37.50.151` through exploitation and reviewing the final pentest report confirming high-privileged accounts were created.

### What I learned

- Understanding attacker stages helps defenders recognise the same stages in log and alert data.
- Rules of Engagement are not bureaucracy; they are the legal boundary that makes pentesting ethical and lawful.
- Most real compromises follow a recognisable sequence, which means defenders can build detections for each stage.

---

## Key Takeaways

| Concept | Meaning |
|---|---|
| CIA and DAD | Confidentiality, Integrity, Availability and their adversarial counterparts |
| Threat vs Vulnerability vs Risk | Weakness vs danger vs likelihood × impact |
| SOC | 24/7 team that monitors, detects, investigates, and responds |
| Three pillars | People, Process, Technology must work together |
| L1 / L2 / L3 | Triage → investigate → proactive hunting |
| 5 Ws triage | What, When, Where, Who, Why |
| Blue vs Red | Defend/detect vs simulate adversaries |
| ROE | Permission, Scope, Rules |
| Pentest stages | Recon → Enumeration → Exploitation → Privilege Escalation → Post-exploitation |

---

## Lessons Learned

- Security is a balance. You cannot maximise confidentiality, integrity, and availability all at once without trade-offs.
- Risk prioritisation is impossible without precise definitions of vulnerability, threat, and risk.
- A SOC is only as effective as its process. Tools produce alerts; people and process turn them into decisions.
- Studying offensive methodology is essential for defensive work. The attacker’s stages are the same stages a defender must detect and interrupt.

---

## Evidence

- TryHackMe **Security Principles** completed at 100%.
- TryHackMe **Pentesting Fundamentals** completed at 100% (5 tasks, 72 points).
- Guided ACME penetration testing practical completed (reconnaissance through final report).
- L1 alert triage simulation completed using raw SIEM logs and the 5 Ws.

---

## Next Steps

- Move into Week 1, Task 2: Networking Basics for Defenders (OSI model, ports, protocols, DNS resolution, normal vs suspicious traffic).
- Begin building the isolated home lab for log collection and SIEM ingestion.
- Continue documenting each task in this series so the progression from foundational concepts to incident investigation is visible end to end.

---

*Part of the Inside a SOC Internship series. Companion article on Hashnode, [link](https://darajat.hashnode.dev/what-a-soc-analyst-actually-does-before-the-breach)*

*Until then, keep exploring, keep experimenting, keep learning.*
