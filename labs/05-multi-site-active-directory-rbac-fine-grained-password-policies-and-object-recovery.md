# Multi-Site Active Directory RBAC, Fine-Grained Password Policies & Object Recovery (`DC01.clinicsys.internal`)

Implementing enterprise Role-Based Access Control (RBAC), privileged account isolation, tiered password enforcement via Fine-Grained Password Policies (PSOs), and zero-data-loss object recovery using Windows Server GUI consoles (`dsa.msc` and `dsac.exe`).

---
## Lab Overview & Architecture

* **Domain Environment:** `clinicsys.internal` (`DC01` Windows Server Domain Controller; `EHR-WS01` Windows 11 clinical workstation)
* **Security Objectives:**
  * **Privileged Account Isolation:** Separate elevated administrative accounts (`adm-tenyi`) into a dedicated `OU=IT_Admins` container to prevent peer Help Desk password resets.
  * **Multi-Site Organizational Hierarchy:** Restructure `OU=Clinical_Staff` into regional child OUs (`Abuja` and `Lagos`) while consolidating operational permissions into a single role-based security group (`Clinical_HelpDesk_Admins`).
  * **Granular Credential Enforcement:** Enforce a `14`-character minimum password policy (`PSO-Clinical-HelpDesk-Admins`) on elevated support accounts without disrupting standard `8`-character clinical staff workflows.
  * **Directory Resilience:** Enable the Active Directory Recycle Bin and verify full-fidelity restoration (`objectGUID`, attributes, and security group back-links).

### Directory & RBAC Design Matrix

| Organizational Unit / Container | Assigned Objects | Security Group / Policy Applied | Administrative Scope |
| :--- | :--- | :--- | :--- |
| **`OU=IT_Admins`** | `adm-tenyi` (Office/City: `Lagos`) | Member of `Clinical_HelpDesk_Admins`; targeted by `PSO-Clinical-HelpDesk-Admins` (`Precedence: 10`) | Isolated from Help Desk delegation; protected from peer resets |
| **`OU=Abuja,OU=Clinical_Staff`** | Abuja clinical test accounts (`Abuja_Clinical_Staff`) | Password reset delegated to `Clinical_HelpDesk_Admins` | Managed cross-site by `Clinical_HelpDesk_Admins` |
| **`OU=Lagos,OU=Clinical_Staff`** | Lagos clinical test accounts (`Lagos_Clinical_Staff`) | Password reset delegated to `Clinical_HelpDesk_Admins` | Managed cross-site by `Clinical_HelpDesk_Admins` |

---
## Phase 1: Provision Privileged Isolation, Regional Child OUs & Role Groups (`dsa.msc`)
*(Separates administrative identity storage from regional clinical containers and maps permissions via a unified security group).*

1. Open **Server Manager** → **Tools** → **Active Directory Users and Computers** (`dsa.msc`).
2. **Create Dedicated Privileged OU & Admin Account:**
   * Right-click **`clinicsys.internal`** → **New** → **Organizational Unit**, name it **`IT_Admins`**, keep **Protect container from accidental deletion** checked, and click **OK**.
   * Right-click **`OU=IT_Admins`** → **New** → **User**, create **`Toochi Enyi-Iheuwa`** with User logon name **`adm-tenyi`**, set **Office/City** to `Lagos`, and click **Finish**.
  
![Tenyi IT_Admins](../assets/screenshots/LAB5-Tenyi-IT-Admins.png)

3. **Create Clinical Test Users & Regional Child OUs:**
   * Right-click **`OU=Clinical_Staff`** → **New** → **User** and create standard clinical staff test accounts (populating `Department` and `Title` attributes for baseline verification).
  
![Create Test Users](../assets/screenshots/LAB5-Create-Test-Users.png)

   * Right-click **`OU=Clinical_Staff`** → **New** → **Organizational Unit**, create child OU **`Abuja`**, and repeat to create child OU **`Lagos`**.

![Create Lagos and Abuja OUs](../assets/screenshots/LAB5-Lagos-Abuja-OUs.png)

   * Move the designated test accounts from `OU=Clinical_Staff` into their respective **`Abuja`** and **`Lagos`** child OUs (`Right-click` → **Move...**).
  
![Abuja Users](../assets/screenshots/LAB5-Abuja-Users.png)
![Lagos Users](../assets/screenshots/LAB5-Lagos-Users.png)

4. **Create Security Groups & Assign Members:**
   * Create a Global Security group named **`Clinical_HelpDesk_Admins`** (plus regional groups **`Abuja_Clinical_Staff`** and **`Lagos_Clinical_Staff`**).
  
![Clinical Helpdesk Admins Group](../assets/screenshots/LAB5-Clinical-Helpdesk-Admins-Groups.png)

   * Add **`adm-tenyi`** to **`Clinical_HelpDesk_Admins`**, and assign the clinical test users to their corresponding regional staff groups.

![Tenyi Clinical Helpdesk Admins Group](../assets/screenshots/LAB5-Tenyi-Clinical-Helpdesk-Admins-Groups.png)
![Abuja Clinical Staff](../assets/screenshots/LAB5-Abuja-Clinical-Staff.png)
![Lagos Clinical Staff](../assets/screenshots/LAB5-Lagos-Clinical-Staff.png)

---

## Phase 2: Enable the Active Directory Recycle Bin (`dsac.exe`)
*(Enables full-fidelity object recovery—preserving `objectGUID`, SID, attributes, and security group back-links).*

1. Open **Server Manager** → **Tools** → **Active Directory Administrative Center** (`dsac.exe`).
2. Select **`clinicsys (local)`** in the left navigation pane.
3. In the right-hand **Tasks** pane, click **Enable Recycle Bin...**, read the irreversibility confirmation prompt, and click **OK** twice.
4. Click **Refresh** (`F5`) in the top toolbar.
5. **Verify:** Confirm the **Deleted Objects** container appears under `clinicsys (local)` and **Enable Recycle Bin...** is disabled.

![AD Recycle Bin Enabled in dsac.exe](../assets/screenshots/LAB5-Recycle-Bin-Enabled.png)

---

## Phase 3: Configure Fine-Grained Password Policies / PSOs (`dsac.exe`)
*(Enforces stricter `14`-character password rules on `Clinical_HelpDesk_Admins` without altering the baseline `8`-character domain policy for standard clinical staff).*

1. In **Active Directory Administrative Center** (`dsac.exe`), navigate to **`clinicsys (local)`** → **`System`** → **`Password Settings Container`**.
2. In the right-hand **Tasks** pane, click **New** → **Password Settings**.
3. Configure **`Clinical-HelpDesk-Admins`**:
   * **Name:** `Clinical-HelpDesk-Admins`
   * **Precedence:** `10`
   * **Minimum password length:** `16` characters
   * **Password history:** `24` passwords remembered
   * **Complexity requirements:** Checked
   * **Maximum password age:** `60` days
   * **Account lockout threshold:** `5` invalid logon attempts (Reset after `15` minutes / Lockout duration `15` minutes)
4. Under **Directly Applies To**, click **Add...**, enter **`Clinical_HelpDesk_Admins`**, and click **OK**.

![Password Settings](../assets/screenshots/LAB5-Password-Settings.png)

5. **Verify:** Open `dsa.msc` (**View** → **Advanced Features**), inspect `adm-tenyi` → **Properties** → **Attribute Editor**, and confirm **`msDS-ResultantPSO`** resolves to `CN=Clinical-HelpDesk-Admins,CN=Password Settings Container,CN=System,DC=clinicsys,DC=internal` while standard clinical staff accounts remain `<not set>`.

![PSO Configuration and ResultantPSO Attribute](../assets/screenshots/LAB5-ResultantPSO-Attribute-tenyi.png)
![PSO Configuration and ResultantPSO Attribute](../assets/screenshots/LAB5-ResultantPSO-Attribute-Regular-User.png)

---

## Phase 4: Delegate Child-OU Password-Reset Permissions (`dsa.msc`)
*(Assigns least-privilege password-reset coverage across both regional child OUs to `Clinical_HelpDesk_Admins`).*

1. **Delegate `OU=Abuja,OU=Clinical_Staff`:**
   * In `dsa.msc`, expand **`Clinical_Staff`**, right-click the **`Abuja`** child OU → **Delegate Control...** → **Next**.
   * Click **Add...**, enter **`Clinical_HelpDesk_Admins`**, click **Check Names** → **OK** → **Next**.
   * Select **`Reset user passwords and force password change at next logon`** → **Next** → **Finish**.
2. **Delegate `OU=Lagos,OU=Clinical_Staff`:**
   * Right-click the **`Lagos`** child OU under `Clinical_Staff` → **Delegate Control...** → **Next**.
   * Click **Add...**, enter **`Clinical_HelpDesk_Admins`**, click **Check Names** → **OK** → **Next**.
   * Select **`Reset user passwords and force password change at next logon`** → **Next** → **Finish**.
3. **Verify:** Open **Properties** → **Security** → **Advanced** on both child OUs and confirm **`Clinical_HelpDesk_Admins`** holds **Reset Password** rights scoped to **Descendant User objects**.

![Delegated Security ACLs on Abuja Child OUs](../assets/screenshots/LAB5-Delegated-ACL-Abuja.png)
![Delegated Security ACLs on Lagos Child OUs](../assets/screenshots/LAB5-Delegated-ACL-Lagos.png)

---

## Phase 5: End-to-End Verification & Evidence

### 1. Active Directory Recycle Bin (Before vs. After Restoration)
1. **Capture Baseline (Before Deletion):**
   * Recorded target test user's `objectGUID`, inside `OU=Lagos,OU=Clinical_Staff`:
2. **Delete & Restore:**
   * Deleted the test user in `dsa.msc`, navigated to `dsac.exe` → **`Deleted Objects`**, right-clicked the object, and selected **Restore**.
3. **Verify Post-Restoration Integrity (After Restoration):**
   * Confirmed the account returned directly to `OU=Lagos,OU=Clinical_Staff` with its original `objectGUID`, intact.

![User ObjectGUID Before Deletion](../assets/screenshots/LAB5-User-ObjectGUID-Before-Deletion.png)
![User Object In Recycle Bin](../assets/screenshots/LAB5-User-In-Recycle-Bin.png)
![User ObjectGUID After Restoration](../assets/screenshots/LAB5-User-ObjectGUID-After-Restoration.png)

### 2. Fine-Grained Password Policy (PSO) Enforcement
* [x] Attempted to set a `10`-character password on `adm-tenyi` (`Clinical_HelpDesk_Admins`) and confirmed Active Directory rejected the update under `Clinical-HelpDesk-Admins`, while a `10`-character password succeeded for standard clinical staff.

![Rejected Password Tenyi](../assets/screenshots/LAB5-Rejected-Password-Tenyi.png)

### 3. Multi-Site Delegation & Least-Privilege Boundaries (`EHR-WS01`)
* [x] Signed into `EHR-WS01` as `adm-tenyi`, launched `dsa.msc` (RSAT), and verified password resets succeed across both `OU=Abuja` and `OU=Lagos`, while attempting to reset accounts inside `OU=IT_Admins` or `Domain Controllers` returns **`Access is denied`**.

![RSAT Delegated Reset Success and Access Denied Boundary](./images/lab05-06-rsat-rbac-verification.png)

---

## Phase 6: Tier 2 Escalation Troubleshooting Simulation

* **Reported Symptom:** A newly onboarded Help Desk technician reports receiving `Access is denied` when attempting to reset a nurse's password in `OU=Abuja,OU=Clinical_Staff`, and their own password reset was rejected despite meeting the standard `8`-character clinical complexity rule.
* **Root Cause Investigation & Resolution:**
  1. **Diagnose Delegation Failure (`dsa.msc`):** Inspected `OU=Abuja,OU=Clinical_Staff` → **Properties** → **Security** → **Advanced** and checked the technician's group membership (`whoami /groups`), discovering the account was added only to `Lagos_Clinical_Staff` and omitted from **`Clinical_HelpDesk_Admins`**. Added the technician's `adm-` account to `Clinical_HelpDesk_Admins` and had them sign out/in to refresh their Kerberos TGT.
  2. **Diagnose Password Rejection (`dsac.exe` / `Attribute Editor`):** Checked `msDS-ResultantPSO` on the technician's account and confirmed `PSO-Clinical-HelpDesk-Admins` (`Precedence: 10`) overrides the Default Domain Policy, requiring a **`14`-character** minimum password for all members of `Clinical_HelpDesk_Admins`. Provided a compliant `14+` character passphrase to complete the reset.
