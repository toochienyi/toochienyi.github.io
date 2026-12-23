# Toochi Enyi-Iheuwa
### Healthcare IT & IT Support | Identity & Access Management (IAM) | HIPAA Certified

Public Health graduate transitioning into entry-level IT Support, Healthcare IT, and IAM. Combining a year of Primary Health Centre volunteering in records support, intake, and plain-language health education with HIPAA certification and Microsoft Applied Skills in Entra ID and Active Directory, this portfolio documents my hands-on virtual labs across hybrid AD/Entra Connect Sync, GPOs, ManageEngine Endpoint Central Cloud, Ubuntu Linux, and hMailServer/Mozilla Thunderbird administration as structured runbooks and troubleshooting SOPs.

---

## Core Technical Competencies
- **Identity & Access Management (IAM):** Active Directory Domain Services (AD DS), Organizational Units (OUs), Role-Based Access Control (RBAC), Group Policy Objects (GPO), Microsoft Entra ID, Entra Cloud Sync, Group Managed Service Accounts (gMSA), Password Hash Synchronization (PHS)
- **Systems & Virtualization:** Windows Server 2022, Windows 11, Linux (Ubuntu/Debian), VMware Workstation Pro, Oracle VirtualBox
- **Security & Compliance:** HIPAA Administrative & Technical Safeguards, Principle of Least Privilege (PoLP), NTFS & Share Permissions, UFW Firewall Hardening, Multi-Factor Authentication (MFA)
- **Support & Troubleshooting:** Root-Cause Analysis, DNS/DHCP/TCP-IP Diagnostics, Event Viewer & SSH Log Monitoring, Standard Operating Procedures (SOPs)

---

## Education

* **Bachelor of Science (B.Sc.) in Public Health**

---

## Certifications & Credentials

| Credential | Issuer | Earned | Verification |
| :--- | :--- | :--- | :--- |
| **Microsoft Applied Skills: Get started with identities and access using Microsoft Entra** | Microsoft | Dec 2026 | [Verify Credential](https://learn.microsoft.com/api/credentials/share/en-us/Toochi-6861/8FB6C38C17FCBFED?sharingId=EFC01A8F9C5BCB05) |
| **Microsoft Applied Skills: Administer Active Directory Domain Services** | Microsoft | Dec 2026 | [Verify Credential](https://learn.microsoft.com/api/credentials/share/en-us/Toochi-6861/91EEECFEEDCB6CA1?sharingId=EFC01A8F9C5BCB05) |
| **HIPAA Compliance Certification** | hipaatraining.us | Nov 2026 | [Verify Credential](https://hipaatraining.us/verify_certificate) (ID: HIPAA-0164689) |
| **IT Customer Support Basics** | Cisco Networking Academy | Aug 2026 | [Verify on Credly](https://www.credly.com/users/toochi-enyi-iheuwa) |
| **Operating Systems Basics** | Cisco Networking Academy | Sep 2026 | [Verify on Credly](https://www.credly.com/users/toochi-enyi-iheuwa) |
| **Operating Systems Support** | Cisco Networking Academy | Oct 2026 | [Verify on Credly](https://www.credly.com/users/toochi-enyi-iheuwa) |
| **Security and Connectivity Support** | Cisco Networking Academy | Dec 2026 | [Verify on Credly](https://www.credly.com/users/toochi-enyi-iheuwa) |

---

## Hands-On Technical Labs

### Healthcare IT & Hybrid Identity Infrastructure (`clinicsys.internal`)
A simulated multi-tier healthcare clinic IT environment built in VMware Workstation Pro to demonstrate HIPAA-aligned access controls, least-privilege file sharing, and hybrid cloud identity synchronization.

1. **[Lab 1: On-Premises Active Directory Infrastructure & HIPAA RBAC](labs/01-on-prem-ad-and-rbac.md)**
   - Built a virtualized Windows Server Domain Controller (`DC01`) and Windows 11 clinical workstation (`EHR-WS01`).
   - Engineered department-based Organizational Units (`Clinical_Staff`), RBAC security groups (`ER_Nurses`), least-privilege NTFS/Share permissions (`ER_Docs`), and automated Group Policy drive mapping.
     
2. **[Lab 2: Hybrid Identity Integration with Microsoft Entra Cloud Sync](labs/02-hybrid-entra-cloud-sync.md)**
   - Integrated `clinicsys.internal` with Microsoft Entra ID using a least-privilege **Hybrid Identity Administrator** account and a Group Managed Service Account (`provAgentgMSA$`).
   - Scoped synchronization strictly to `OU=Clinical_Staff` and verified end-to-end Password Hash Synchronization (PHS) sign-in.

3. **[Lab 3: Clinical IT Service Desk & HIPAA Incident Response (Jira Service Management)](./labs/03-helpdesk-jira-ticketing-system.md)**
   - Simulated Tier 1 Healthcare IT Help Desk operations in **Jira Service Management (JSM)** integrated with on-premises **Active Directory** (`DC01`) and clinical endpoints (`EHR-WS01 and EHR-WS02`).
   - Executed HIPAA identity and endpoint verification (`Event ID 4740` lockout audits, AD asset ownership), Role-Based Access Control (RBAC) remediation (`ER_Docs`), Tier 1 DNS & Network Connectivity Failure (`504 Gateway Timeout`), and ITSM Knowledge Base authoring.

4. **[Lab 04: Clinical Workstation Security Hardening & Compliance via Group Policy (GPO)](labs/04-clinical-workstation-security-hardening-and-compliance-via-group-policy.md)**
   - Enforced HIPAA endpoint safeguards (`120s` inactivity lock and removable storage Data Loss Prevention) across `OU=Clinical_Workstations` using `gpmc.msc` and verified client-side enforcement via `gpupdate /force` and elevated `gpresult /r /scope computer`.

5. **[Lab 05: Multi-Site Active Directory RBAC, Fine-Grained Password Policies & Object Recovery](labs/05-multi-site-active-directory-rbac-fine-grained-password-policies-and-object-recovery.md)**
   - Authored an enterprise IAM administrative runbook on `DC01.clinicsys.internal` implementing privileged account isolation (`OU=IT_Admins` / `adm-tenyi`), multi-site OU structuring (`Abuja` & `Lagos`), role-based password-reset delegation (`Clinical_HelpDesk_Admins`), `16`-character Fine-Grained Password Policy enforcement (`Clinical-HelpDesk-Admins`) Password Settings Object, and zero-data-loss AD Recycle Bin recovery verification.
  
6. **[Lab 06: Endpoint Management Device Control and Local Mail Administration](labs/06-endpoint-management-device-control-and-local-mail-administration.md)**
   - Enrolled the `EHR-WS01` clinical workstation into **ManageEngine Endpoint Central Cloud**, applied a group-based HIPAA removable media restriction (`Clinical workstations`), and silently deployed **Mozilla Thunderbird**. Built a local **hMailServer** instance on `DC01` for `clinicsys.internal` protected by a Domain-only, `/24` subnet-scoped Windows Firewall rule (TCP `25`/`143`), verifying end-to-end internal email delivery.  

7. **[Lab 07: Remote Linux Administration & Tier 1/2 Ticket Triage](labs/07-remote-linux-administration.md)**
   - Administered a headless **Ubuntu Server 26.04.1 LTS** node (`mon-lnx01`) remotely over SSH via **Windows Terminal / WSL 2**, resolving three simulated Tier 1/2 tickets. Restored disabled `ssh.service`/`ssh.socket` out-of-band via the VMware console, traced and cleared stale log bloat (`df -h`, `du -sh`), and fixed an `audit-viewer` `Permission denied` error using a least-privilege `report-viewers` group (`chmod 640`), verified via both `sudo -u` and a live `audit-viewer` SSH login.
