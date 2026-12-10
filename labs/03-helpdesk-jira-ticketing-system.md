# Lab 03: Clinical IT Service Desk & HIPAA Incident Response (Jira Service Management)

## Lab Overview & Environment
Simulated Tier 1 Healthcare IT Help Desk operations for **ClinicSys** (`clinicsys.internal`), integrating **Jira Service Management (JSM)** ticketing workflows with an on-premises **Windows Server Active Directory** environment (`DC01`) and clinical workstations (`EHR-WS01 and EHRWS02`).

## Quick Navigation

| Ticket | Incident / Request | Core Skills Demonstrated |
| :--- | :--- | :--- |
| [Ticket 01 (`CSD-2`)](#ticket-01-clinical-workstation-account-lockout-csd-2) | Windows Account Lockout (`mscott`) | HIPAA identity verification, ADUC unlock, `Event ID 4740` audit, AD asset ownership |
| [Ticket 02 (`CSD-3`)](#ticket-02-Shared-Folder-Access-Denied-and-RBAC-Provisioning-CSD-3) | `ER_Docs` Folder Access Denied (`ajohnson`) | RBAC security groups, NTFS/Share permissions, supervisor approval SOP |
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
| **Assigned Endpoint** | `EHR-WS01` (Shared ER Intake Workstation) |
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

iii. **Endpoint Asset & Location Cross-Reference:** Verified that `Caller Computer Name` in Event ID 4740 (`EHR-WS01`) matched an authorized **ER Intake Shared Workstation** in Active Directory Users and Computers (ADUC) via the computer object's `Description` and `Managed By` (ER Intake Lead) attributes—confirming the lockout originated from a legitimate clinical desk assigned to Michael Scott's department rather than an unrecognized endpoint.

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

## Ticket 02: Shared Folder Access Denied and RBAC Provisioning (`CSD-3`)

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

---

---

## Ticket 03: Clinical Workstation DNS & Network Connectivity Failure (`CSD-4`)

### Ticket Metadata

| Field | Value |
| :--- | :--- |
| **Ticket ID** | `CSD-4` |
| **Category / Request Type** | Incident / Get IT Help (`Network & Connectivity`) |
| **Reporter** | Pam Beesly (`pbeesly@clinicsys.internal`) |
| **Assigned Endpoint** | `EHR-WS01` (Shared ER Intake Workstation) |
| **Priority** | High (Clinical Intake Workstation Offline) |
| **Status / Resolution** | Resolved (`Done`) |

### 1. Incident Summary
ER Intake Coordinator Pam Beesly (`pbeesly`) submitted a ticket reporting that internal ClinicSys web portals and shared clinic folders failed to load on her workstation (`EHR-WS01`).

### 2. Tier 1 Diagnostic & HIPAA-Compliant Remote Support SOP
1. **Identity Verification & HIPAA Screen-Privacy Consent:**
   * Verified reporter identity via Jira Service Management (`pbeesly@clinicsys.internal`) and confirmed endpoint assignment (`EHR-WS01`).
   * Replied to Pam requesting explicit permission before initiating a remote session, instructing her to save any open work, minimize or close windows containing electronic Protected Health Information (ePHI), and acknowledge that her local screen would temporarily lock during troubleshooting.

   ![Permission Request](../assets/screenshots/LAB3-Ticket3-Permission-Request.png) 

   * Logged the pre-session consent verification inside a private JSM **Internal Note** prior to connecting.
  
   ![First Internal Note](../assets/screenshots/LAB3-Ticket3-First-Internal-Note.png) 
  
1. **Remote Desktop Connection (`mstsc.exe`) & Outage Scope Isolation:**
   * Connected to `EHR-WS01` from the administrative console using **Remote Desktop (`mstsc.exe`)** after receiving Pam's confirmation.
  
    ![Remote Desktop Connection](../assets/screenshots/LAB3-Ticket3-Remote-Desktop-Connection-1.png)
    ![Remote Desktop Connection](../assets/screenshots/LAB3-Ticket3-Remote-Desktop-Connection-2.png)  
    ![Remote Desktop Connection](../assets/screenshots/LAB3-Ticket3-Remote-Desktop-Connection-3.png)   

   * * Verified server-side DNS health directly on `DC01` by running `sc query DNS` (`STATE : 4 RUNNING`) and `nslookup clinicsys.internal 127.0.0.1`, confirming the Active Directory DNS zone was responsive and isolating the connectivity failure strictly to `EHR-WS01`.

   ![DNS Health Report](../assets/screenshots/LAB3-Ticket3-DNS-Health-Report.png)
   
3. **Command-Line Network Isolation (`cmd.exe`):**
   * Opened an elevated Command Prompt (`cmd.exe`) inside the RDP session on `EHR-WS01` and ran the following diagnostic sequence to separate Layer 3 IP connectivity from Layer 7 DNS name resolution:
     ```cmd
     ipconfig /all
     nslookup clinicsys.internal
     ping dc01.clinicsys.internal
     ```
   * `ipconfig /all` revealed that `EHR-WS01`'s IPv4 adapter was statically configured to use an external/non-Active Directory DNS server rather than `DC01`, causing `nslookup` and `ping` against internal `clinicsys.internal` records to fail.
  
   ![Command Line 1](../assets/screenshots/LAB3-Ticket3-Command-Line-1.png)  

### 3. Root Cause & Remediation
* **Root Cause:** Misconfigured static IPv4 DNS server entry on `EHR-WS01` bypassed the internal `clinicsys.internal` DNS zone hosted on `DC01`.
* **Remediation Steps:**
  1. Within the `mstsc.exe` session on `EHR-WS01`, opened **Network Connections (`ncpa.cpl`) → Internet Protocol Version 4 (TCP/IPv4) Properties** and restored the **Preferred DNS server** address back to `DC01`.

   ![DNS Server Restoration](../assets/screenshots/LAB3-Ticket3-DNS-Server-Restoration.png)  
  
  2. Purged stale local DNS cache entries and re-registered the workstation's host record in Command Prompt:
     ```cmd
     ipconfig /flushdns
     ipconfig /registerdns
     ```
  3. Re-ran `nslookup clinicsys.internal` and `ping dc01.clinicsys.internal` to verify clean internal name resolution and `0%` ICMP packet loss.
 
  ![DNS Registration](../assets/screenshots/LAB3-Ticket3-DNS-Registration.png)  

  4. Disconnected the `mstsc.exe` session, notified Pam via public reply so she could sign back in and verify internal portal and network share access, documented the final technical audit trail in JSM, and transitioned `CSD-4` to **Resolved (`Done`)**.
 
  ![Ticket Resolved](../assets/screenshots/LAB3-Ticket3-Ticket-Resolved.png) 

### 4. JSM Internal Audit Notes Logged

> **[Internal Note 1 — Pre-Session HIPAA & Remote Consent Log]**  
> - **Endpoint:** `EHR-WS01` (ER Intake Workstation)  
> - **Verification & Consent:** Verified reporter identity (Pam Beesly / `pbeesly@clinicsys.internal`), instructed user to save open work and minimize/close any ePHI windows, and obtained explicit permission to initiate an administrative Remote Desktop (`mstsc.exe`) session.

![First Internal Note](../assets/screenshots/LAB3-Ticket3-First-Internal-Note.png) 

> **[Internal Note 2 — Root Cause & Remediation Summary]**  
> - **Remote Access:** Connected to `EHR-WS01` via Remote Desktop (`mstsc.exe`) following user consent and ePHI screen-privacy confirmation.  
> - **Scope & Diagnostics:** Confirmed `DC01` DNS services and adjacent clinical workstations were healthy. Executed `ipconfig /all`, `nslookup clinicsys.internal`, and `ping dc01.clinicsys.internal` on `EHR-WS01`; identified a misconfigured static IPv4 DNS server entry bypassing internal AD DNS resolution.  
> - **Remediation:** Restored `EHR-WS01` IPv4 Preferred DNS setting to `DC01`, ran `ipconfig /flushdns` and `ipconfig /registerdns`, verified internal name resolution and 0% packet loss to `dc01.clinicsys.internal`, and disconnected the RDP session so the user could sign back in and verify portal access.  
> - **Status:** Transitioning ticket `CSD-4` to **Resolved (`Done`)**.

![Second Internal Note](../assets/screenshots/LAB3-Ticket3-Second-Internal-Note.png) 

---

## Knowledge Base: Account Lockout Prevention

### KB Metadata

| Field | Value |
| :--- | :--- |
| **Article ID** | `KB-001` |
| **Target Audience** | Clinical & Administrative End Users (`clinicsys.internal`) |
| **Related Incident** | `CSD-2` (Windows Account Lockout) |
| **Purpose** | Tier 1 Ticket Deflection & Endpoint Security Hygiene |

### Overview
In the ClinicSys Active Directory environment, domain accounts automatically lock after **5 consecutive failed sign-in attempts** within a 10-minute window to protect Electronic Health Record (EHR) systems against unauthorized brute-force access[cite: 4]. Most lockouts occur after a routine password change when a second workstation session or background service continues submitting an outdated password[cite: 4].

### Common Causes of Account Lockouts
* **Recent Password Change:** Signing in on one clinical workstation with a new password while a previous session or authorized mobile device still holds cached credentials[cite: 4].
* **Caps Lock / Num Lock State:** Entering complex passwords on shared ER triage keyboards with `Caps Lock` accidentally enabled[cite: 4].
* **Disconnected Remote or Mapped Sessions:** Leaving an active session locked on another clinical endpoint prior to resetting your domain password[cite: 4].

### Prevention Checklist for Clinical Staff
1. **Sign Out Completely Before Changing Passwords:** Always save clinical notes and perform a full **Sign out** (rather than just locking the screen) on shared workstations before resetting your domain password[cite: 2].
2. **Update Mobile & Cached Credentials Immediately:** If you access ClinicSys email or portals on an authorized device, update your saved password immediately after a domain reset[cite: 2].
3. **Stop After Three Failed Attempts:** If your password is rejected three times, pause and verify `Caps Lock` or keyboard layout before attempting a fourth sign-in[cite: 2].

### When to Contact the IT Help Desk
If your account locks during a clinical shift, submit a **Get IT Help (`Account Access`)** ticket in Jira Service Management or call the Help Desk extension[cite: 2]. Please have your **Workstation Asset Tag** (located on the top-right bezel of your monitor, e.g., `EHR-WS01`) and **Employee ID** ready so Tier 1 support can verify your identity under HIPAA guidelines and restore access promptly.

<details>
<summary><strong>Click to view Knowledge Base Verification Screenshot (JSM / Confluence Published KB-001 Article)</strong></summary>

![Published KB-001 Article in Confluence](*replace-with-your-image-path*)

</details>


