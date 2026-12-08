# Lab 03: Clinical IT Service Desk & HIPAA Incident Response (Jira Service Management)

## Lab Overview & Environment
Simulated Tier 1 Healthcare IT Help Desk operations for **ClinicSys** (`clinicsys.internal`), integrating **Jira Service Management (JSM)** ticketing workflows with an on-premises **Windows Server Active Directory** environment (`DC01`) and clinical workstation (`EHR-WS01`).

## Quick Navigation

| Ticket | Incident / Request | Core Skills Demonstrated |
| :--- | :--- | :--- |
| [Ticket 01 (`CSD-2`)](#ticket-01-clinical-workstation-account-lockout-csd-2) | Windows Account Lockout (`mscott`) | HIPAA identity verification, ADUC unlock, `Event ID 4740` audit, AD asset ownership |
| [Ticket 02 (`CSD-3`)](#ticket-02-shared-folder-access-denied-csd-3) | `ER_Docs` Folder Access Denied (`jdoe`) | RBAC security groups, NTFS/Share permissions, supervisor approval SOP |
| [Ticket 03 (`CSD-4`)](#ticket-03-ehr-gateway-timeout-escalation-csd-4) | EHR Portal `504 Gateway Timeout` | Outage scope triage, network/service diagnostics, Tier 2/3 escalation |
| [Knowledge Base](#knowledge-base-account-lockout-prevention) | Self-Service Password & Lockout Guide | ITSM documentation, deflection of repeat Tier 1 tickets |

---

# Ticket 01: Clinical Workstation Account Lockout & Security Audit (`CSD-2`)

## Ticket Metadata

| Field | Value |
| :--- | :--- |
| **Ticket ID** | `CSD-2` |
| **Category / Request Type** | Incident / Get IT Help (`Account Access`) |
| **Reporter** | Michael Scott (`mscott@clinicsys.internal`) |
| **Assigned Endpoint** | `EHR-WS01` (ER Triage Workstation) |
| **Priority** | Medium (Clinical Care Impact) |
| **Status / Resolution** | Resolved (`Done`) |

---

## 1. Incident Summary
User reported being locked out of their Windows workstation (`EHR-WS01`) at the ER Triage station after changing their domain password the previous day and accidentally entering old credentials multiple times.

![Locked Out](../assets/screenshots/LAB3-Ticket1-Locked-Out.png)

---

## 2. HIPAA Access-Control & Triage SOP
Before modifying account state in Active Directory, Tier 1 support executed standard clinical identity and endpoint verification:

i. **Identity Verification:** Confirmed the request originated from the user's authenticated corporate portal/email session (`mscott@clinicsys.internal`) per HIPAA access-control SOP.

![Identity Verification](../assets/screenshots/LAB3-Ticket1-Identity-Verification.png)

ii. **Brute-Force & Lateral Movement Check:** Inspected Security Event Logs on domain controller `DC01` filtered by **Event ID 4740** (*A user account was locked out*) to verify the source of the failed authentication attempts.

![Brute Force Check](../assets/screenshots/LAB3-Ticket1-Brute-Force-Check.png)

iii. **Endpoint Ownership Cross-Reference:** Verified that `Caller Computer Name` in Event ID 4740 (`EHR-WS01`) matched the workstation assigned to `CLINICSYS\mscott` via the computer object's **Managed By** and **Description** attributes in Active Directory Users and Computers (ADUC).

![Endpoint Ownership Verification](../assets/screenshots/LAB3-Ticket1-Endpoint-Ownership-Verification-1.png)
![Endpoint Ownership Verification](../assets/screenshots/LAB3-Ticket1-Endpoint-Ownership-Verification-2.png)
---

## 3. Root Cause & Remediation
* **Root Cause:** Domain Account Lockout Policy (threshold: 5 invalid logon attempts) triggered on `CLINICSYS\mscott` due to mistyped credentials following a recent password reset.
* **Remediation Steps:**
  
i. Opened **Active Directory Users and Computers (ADUC)** on `DC01` (`clinicsys.internal` → `OU=Clinical_Staff`).

ii. Opened **Properties → Account** for `Michael Scott (mscott)` and checked **Unlock account**.

![Unlock Account](../assets/screenshots/LAB3-Ticket1-Unlock-Account.png)

3. Documented full technical audit trail in Jira Service Management internal notes, confirmed successful desktop sign-in with the user, and transitioned `CSD-2` to **Resolved (`Done`)**.

![Sign In Confirmation](../assets/screenshots/LAB3-Ticket1-Sign-In-Confirmation.png)
![Internal Notes](../assets/screenshots/LAB3-Ticket1-Internal-Notes.png)
![Ticket Resolved](../assets/screenshots/LAB3-Ticket1-Ticket-Resolved.png)

---

---

## Ticket 02: Shared Folder Access Denied (`CSD-3`)
*(Added next)*
