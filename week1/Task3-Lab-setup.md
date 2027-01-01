# Week 1, Task 3: Lab Setup (VirtualBox + Kali Linux + Windows 11 Evaluation VM)

**Series:** Inside My SOC Internship  
**Programme:** TechBiz Academy SOC Analyst Internship, Cohort B-505  
**Reference:** TBS-INT-2026-4616  
**Author:** Darajat Mohammed  
**Date:** 24th December, 2026  
**Companion article:** [Hashnode](https://darajat.hashnode.dev/how-to-build-a-soc-lab-virtualbox-kali-linux-and-windows-11-explained-simply)

> **Series note:** This is the third entry in my internship series. Each report documents the architecture, troubleshooting, and verification behind the lab build. No flags or quiz answers are included where they would spoil a TryHackMe room.

---

## Objective

Build an isolated, reusable SOC home lab on a 16 GB host machine consisting of:
1. VirtualBox as the hypervisor.
2. A Kali Linux VM for analysis and testing.
3. A Windows 11 Evaluation VM as the target and log source.
4. Both VMs connected on an isolated Internal Network (`SOC-Lab`) to verify connectivity and confirm zero external network exposure.

This lab becomes the base for Week 2 log analysis, Week 4 SIEM ingestion (Splunk/Wazuh), and Week 6 incident investigation.

---

## Scope and Ethics

The lab is configured on a private VirtualBox Internal Network. No home LAN devices or external systems were scanned or tested. All builds followed the internship ethics rule: only test your own lab.

---

## Environment and Resource Allocation

- **Host RAM:** 16 GB (exceeds 8 GB minimum recommended).
- **Hypervisor:** Oracle VirtualBox 7.2.24 on Windows host.
- **Windows VM:** Windows 11 Enterprise Evaluation (64-bit, 7.66 GB ISO), 4096 MB RAM, 2 vCPUs, 80 GB virtual disk, UEFI + TPM 2.0 + Secure Boot.
- **Kali VM:** `kali-linux-2026.3-virtualbox-amd64` prebuilt image, 4096 MB RAM, 2 vCPUs.
- **Internal Network:** `SOC-Lab`
  - Kali static IP: `192.168.56.10/24`
  - Windows static IP: `192.168.56.20/24` (subnet mask `255.255.255.0`, no gateway)

---

## Section 1: Windows 11 Evaluation VM Build

### Configuration

- Downloaded the **Windows 11 Enterprise Evaluation ISO** from Microsoft Eval Center.
- Created the VM in VirtualBox with **UEFI**, **TPM 2.0**, and **Secure Boot** enabled (required by Windows 11).
- Attached the ISO under **Controller: SATA (SATA Port 2)**.
- Assigned **4096 MB RAM**, **2 vCPUs**, and an **80 GB VDI disk**.
- Set Adapter 1 to **Internal Network: `SOC-Lab`**.

### Installation and OOBE

- Booted the ISO using the UEFI prompt ("Press any key to boot from CD or DVD").
- Selected **Install Windows 11** and accepted the licensing check.
- Chose Windows 11 Enterprise Evaluation, Custom install, and the 80 GB virtual disk.
- Completed OOBE with local account creation.

---

## Section 2: Kali Linux VM Build

### Import and Configuration

- Downloaded `kali-linux-2026.3-virtualbox-amd64.7z` from `kali.org/get-kali`.
- Extracted the archive to obtain the two required files:
  - `kali-linux-2026.3-virtualbox-amd64.vbox` (VirtualBox Machine Definition)
  - `kali-linux-2026.3-virtualbox-amd64.vdi` (Virtual Disk Image)
- Opened the `.vbox` file using **Open** (not Import) in VirtualBox Manager to register the prebuilt machine.
- Set **4096 MB RAM**, **2 CPUs**, and **Internal Network: `SOC-Lab`**.

---

## Section 3: Troubleshooting Log (Real Issues and Solutions)

Building the lab on Windows 11 produced several real-world blockers. Documenting them here so other beginners can move faster.

### Issue 1: VirtualBox 7.2.24 Missing Python Dependencies Warning
- **Symptom:** Installer prompted about missing Python Core package and win32api bindings.
- **Resolution:** Clicked Yes and continued. Python bindings are optional for VM management via GUI.

### Issue 2: Green Turtle Icon in VirtualBox (VBS / Hyper-V Conflict)
- **Symptom:** VM ran in degraded mode with a green turtle icon, black screen on Windows 11 boot.
- **Cause:** Windows 11 Virtualization-Based Security (VBS) and Hyper-V were occupying hardware virtualization.
- **Resolution attempted:**
  1. Tried `bcdedit /set hypervisorlaunchtype off` (initially denied until opened as Administrator).
  2. Tried disabling Memory Integrity in Windows Security; toggle was greyed out.
  3. Edited Registry: `HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity` -> `Enabled = 0` (Hex).
  4. Ran Microsoft `DG_Readiness_Tool_v3.6.ps1 -Disable -AutoReboot` as Administrator from PowerShell after extracting the nested `dgreadiness_v3.6` folder correctly and choosing `[R] Run once`.
  5. Confirmed prompt on reboot with `F3`.
- **Result:** Green turtle disappeared and hardware virtualization functioned normally.

### Issue 3: Windows 11 Black Screen / No Bootable Device
- **Symptom:** `BdsDxe: No bootable option or device was found`.
- **Cause:** Missed the short "Press any key to boot from CD or DVD" prompt, and SATA optical drive under UEFI did not auto-boot.
- **Resolution:** Started the VM and immediately pressed Spacebar/Esc; used the UEFI Boot Manager to select the SATA CD-ROM; confirmed ISO attached on SATA Port 2. Windows 11 setup launched successfully.

### Issue 4: Smart App Control Blocked Windows ISO
- **Symptom:** Windows Smart App Control blocked the downloaded evaluation ISO.
- **Resolution:** Right-clicked the ISO -> Properties -> checked **Unblock** -> Apply. The ISO opened and mounted normally.

### Issue 5: VirtualBox Import Showed Empty for Kali
- **Symptom:** Import window showed no files because filter expects OVA/OVF.
- **Cause:** Prebuilt Kali image uses `.vbox` and `.vdi`, not OVA.
- **Resolution:** Used **Open** (or File -> Open) in VirtualBox Manager and selected the blue `.vbox` file.

### Issue 6: Kali Boot Selection
- **Symptom:** Prompt asked whether to start with GUI or without.
- **Resolution:** Chose **Start with GUI** to allow terminal work and screenshot capture for documentation.

---

## Section 4: Windows Fundamentals 1 Practical

Completed **TryHackMe Windows Fundamentals 1 (100%)** to reinforce the Windows concepts used in this lab:

- Windows editions and desktop GUI (Start Menu, Taskbar, Notification Area).
- NTFS file system, permissions, and Alternate Data Streams (ADS).
- System32 folder criticality.
- Administrator vs Standard User accounts, `C:\Users` profiles, and `lusrmgr.msc`.
- User Account Control (UAC) elevation prompt (shield icon) demonstrated when launching the Wireshark installer as a standard user.
- Settings vs Control Panel and Task Manager (process, CPU, and memory monitoring).

---

## Key Takeaways

| Component / Concept | Operational Meaning |
|---|---|
| VirtualBox Internal Network `SOC-Lab` | Isolated lab traffic with no internet or home LAN exposure |
| UEFI + TPM 2.0 + Secure Boot | Required to install Windows 11 Evaluation |
| VBS / Hyper-V conflict | Green turtle indicates degraded virtualization; fixed via DG Readiness Tool and registry |
| Boot prompt timing | Must press key or use UEFI Boot Manager within seconds |
| Prebuilt Kali `.vbox` | Use Open, not Import |
| Windows Fundamentals 1 | Foundation for Event Viewer and log tasks in Week 2 |

---

## Lessons Learned

- A home lab is not just about installing VMs; it is about proving isolation and reproducibility.
- Documenting every error and fix turns a frustrating setup into a reusable troubleshooting reference.
- Windows 11 requires UEFI, TPM 2.0, and Secure Boot; older tutorials that ignore these cause black screens.
- Prebuilt Kali images are faster to deploy than running the full installer.
- Knowing the difference between Import (OVA/OVF) and Open (VBox) saves hours.

---

## Evidence

- Windows 11 Evaluation VM running at desktop (`SOC_Darajat`).
- Kali Linux VM imported and running (GUI mode).
- VirtualBox Manager showing both VMs on Internal Network `SOC-Lab`.
- TryHackMe Windows Fundamentals 1 completed at 100% (10 tasks, 104 points).
- Windows practical screenshots (Wireshark security warning, NTFS permissions, Settings, Task Manager).

---

## Next Steps

- Week 2, Task 4: Linux Basics + Log Files (`/var/log`, `grep`, `tail -f`).
- Week 2, Task 5: Windows Logs and Event Viewer (Event IDs 4624, 4625, 4688, 4720).
- Begin capturing logs from both VMs for later SIEM ingestion.

---

*Part of the Inside My SOC Internship series. Companion article on Hashnode, [link](https://darajat.hashnode.dev/how-to-build-a-soc-lab-virtualbox-kali-linux-and-windows-11-explained-simply)*

*Until then, keep exploring, keep experimenting, keep learning.*
