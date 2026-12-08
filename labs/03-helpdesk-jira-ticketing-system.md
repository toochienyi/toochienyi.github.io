# Lab 03: Clinical IT Service Desk & HIPAA Incident Response (Jira Service Management)

## Lab Overview & Environment
Simulated Tier 1 Healthcare IT Help Desk operations for **ClinicSys** (`clinicsys.internal`), integrating **Jira Service Management (JSM)** ticketing workflows with an on-premises **Windows Server Active Directory** environment (`DC01`) and clinical workstation (`EHR-WS02`).

## Quick Navigation

| Ticket | Incident / Request | Core Skills Demonstrated |
| :--- | :--- | :--- |
| [Ticket 01 (`CSD-2`)](#ticket-01-clinical-workstation-account-lockout-csd-2) | Windows Account Lockout (`mscott`) | HIPAA identity verification, ADUC unlock, `Event ID 4740` audit, AD asset ownership |
| [Ticket 02 (`CSD-3`)](#ticket-02-shared-folder-access-denied-csd-3) | `ER_Docs` Folder Access Denied (`jjohnson`) | RBAC security groups, NTFS/Share permissions, supervisor approval SOP |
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
| **Assigned Endpoint** | `EHR-WS02` (ER Triage Workstation) |
| **Priority** | Medium (Clinical Care Impact) |
| **Status / Resolution** | Resolved (`Done`) |

---

## 1. Incident Summary
User reported being locked out of their Windows workstation (`EHR-WS02`) at the ER Triage station after changing their domain password the previous day and accidentally entering old credentials multiple times.

![Locked Out](../assets/screenshots/LAB3-Ticket1-Locked-Out.png)

---

## 2. HIPAA Access-Control & Triage SOP
Before modifying account state in Active Directory, Tier 1 support executed standard clinical identity and endpoint verification:

i. **Identity Verification:** Confirmed the request originated from the user's authenticated corporate portal/email session (`mscott@clinicsys.internal`) per HIPAA access-control SOP.

![Identity Verification](../assets/screenshots/LAB3-Ticket1-Identity-Verification.png)

ii. **Brute-Force & Lateral Movement Check:** Inspected Security Event Logs on domain controller `DC01` filtered by **Event ID 4740** (*A user account was locked out*) to verify the source of the failed authentication attempts.

![Brute Force Check](../assets/screenshots/LAB3-Ticket1-Brute-Force-Check.png)

iii. **Endpoint Ownership Cross-Reference:** Verified that `Caller Computer Name` in Event ID 4740 (`EHR-WS02`) matched the workstation assigned to `CLINICSYS\mscott` via the computer object's **Managed By** and **Description** attributes in Active Directory Users and Computers (ADUC).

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

## Ticket 02: Shared Folder Access Denied — RBAC Provisioning (`CSD-3`)

### Ticket Metadata

| Field | Value |
| :--- | :--- |
| **Ticket ID** | `CSD-3` |
| **Category / Request Type** | Service Request / Access Management (`Shared Folder Access`) |
| **Reporter** | Amaka Johnson (`ajohnson@clinicsys.internal`) |
| **Assigned Endpoint** | `EHR-WS02` (ER Triage Workstation) |
| **Priority** | High (Clinical Workflow Access) |
| **Status / Resolution** | Resolved (`Done`) |

### 1. Incident / Request Summary
Newly transferred ER Nurse Amaka Johnson (`ajohnson`) reported receiving a Windows **"Access is denied"** network error when attempting to open `\\DC01\ER_Docs` on `EHR-WS02` to review shift triage protocols.

![Access Denied](../assets/screenshots/LAB3-Ticket2-Access-Denied.png)
![Ticket Submitted](../assets/screenshots/LAB3-Ticket2-Ticket-Submitted.png)

### 2. HIPAA Minimum Necessary & RBAC Triage SOP
To enforce the HIPAA **Minimum Necessary Standard** and prevent privilege creep, Tier 1 support executed the standard clinical authorization workflow:
1. **Access-Control Verification:** Confirmed `ajohnson` had an active domain account in `OU=Clinical_Staff` and verified that `\\DC01\ER_Docs` enforces NTFS least-privilege permissions restricted strictly to the `ER_Nurses` security group (no direct user-level ACLs).

![Amaka Johnson Account Verification](../assets/screenshots/LAB3-Ticket2-Amaka-Johnson-Account-Verification.png)
![ER_Docs Permissions](../assets/screenshots/LAB3-Ticket2-ER-Docs-Permissions.png)

2. **Mandatory Supervisor Approval:** Placed the ticket in **In Progress / Waiting**, notified the user of the HIPAA verification requirement, and obtained documented out-of-band authorization from ER Triage Supervisor Michael Scott (`mscott@clinicsys.internal`) confirming Amaka Johnson's clinical transfer.

![Supervisor Confirmation](../assets/screenshots/LAB3-Ticket2-Supervisor-Confirmation.png)
![Ticket In Progress](../assets/screenshots/LAB3-Ticket2-Ticket-In-Progress.png)

3. **Audit Trail Documentation:** Logged the approver identity, verification method, and authorized scope inside a private JSM **Internal Note** prior to modifying group membership.

![ER_Nurses Supervisor](../assets/screenshots/LAB3-Ticket2-ER-Nurses-Supervisor.png)
![First Internal Note](../assets/screenshots/LAB3-Ticket2-First-Internal-Note.png)

### 3. Root Cause & Remediation
* **Root Cause:** User account `CLINICSYS\ajohnson` had not yet been provisioned into the `ER_Nurses` Active Directory Role-Based Access Control (RBAC) security group following her department transfer.

![Not Joined Group](../assets/screenshots/LAB3-Ticket2-Not-Joined-Group.png)

* **Remediation Steps:**
1. Opened **Active Directory Users and Computers (ADUC)** on `DC01` and added `Amaka Johnson (ajohnson)` to the `ER_Nurses` security group.
 
![Group Add](../assets/screenshots/LAB3-Ticket2-Group-Add.png)

2. Refreshed the user's Kerberos TGT/group membership token on `EHR-WS02` via a clean Windows sign-out and sign-in.
  
3. Verified full read/modify access to `\\DC01\ER_Docs` on `EHR-WS02`, documented the remediation audit trail in `CSD-3`, and marked the ticket **Resolved (`Done`)**.

![Access to ER_Docs](../assets/screenshots/LAB3-Ticket2-Access-To-ER-Docs.png)



