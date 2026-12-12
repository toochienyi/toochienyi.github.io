# Active Directory GUI Remediation & RBAC Runbook (`DC01.clinicsys.internal`)

Step-by-step administrative sequence for organizing regional child Organizational Units (`Abuja` and `Lagos`), enabling full-fidelity object recovery via the AD Recycle Bin, enforcing tiered password complexity via Fine-Grained Password Policies (PSOs), and configuring cross-branch Help Desk password-reset delegation using Windows Server GUI consoles (`dsa.msc` and `dsac.exe`).

---

## Step 1: Provision Test Users & Regional Child OUs (`dsa.msc`)
*(Models a directory restructuring workflow: creating test accounts in `OU=Clinical_Staff`, building regional child OUs for `Abuja` and `Lagos`, and organizing users and security groups into each branch).*

1. Open **Server Manager** → **Tools** → **Active Directory Users and Computers** (`dsa.msc`).
2. **Create Test Users in `OU=Clinical_Staff`:**
   * Right-click **`OU=Clinical_Staff`** → **New** → **User** and create test accounts for regional support technicians and clinical staff (populating standard attributes such as `Department` and `Title` for baseline verification).

![Create Test Users](../assets/screenshots/LAB5-Create-Test-Users.png)

3. **Create Regional Child OUs Under `OU=Clinical_Staff`:**
   * Right-click **`OU=Clinical_Staff`** → **New** → **Organizational Unit**, name it **`Abuja`**, keep **Protect container from accidental deletion** checked, and click **OK**.
   * Right-click **`OU=Clinical_Staff`** → **New** → **Organizational Unit**, name it **`Lagos`**, and click **OK**.
  
![Create Lagos and Abuja OUs](../assets/screenshots/LAB5-Lagos-Abuja-OUs.png)

4. **Move Users & Assign Regional Security Groups:**
   * Move the designated test users from `OU=Clinical_Staff` into their respective **`Abuja`** and **`Lagos`** child OUs (`Right-click` → **Move...**).
  
![Abuja Users](../assets/screenshots/LAB5-Abuja-Users.png)
![Lagos Users](../assets/screenshots/LAB5-Lagos-Users.png)

   * Create one Global Security group (**`Clinical_HelpDesk_Admins`**) along with regional staff groups (**`Abuja_Clinical_Staff`** and **`Lagos_Clinical_Staff`**), and add the corresponding test users to their assigned groups.

![Clinical Helpdesk Admins Group](../assets/screenshots/LAB5-Clinical-Helpdesk-Admins-Groups.png)
![Abuja Clinical Staff](../assets/screenshots/LAB5-Abuja-Clinical-Staff.png)
![Lagos Clinical Staff](../assets/screenshots/LAB5-Lagos-Clinical-Staff.png)

---

## Step 2: Enable the Active Directory Recycle Bin (`dsac.exe`)
*(Enables full-fidelity object recovery—preserving `objectGUID`, SID, attributes, and security group back-links).*

1. Open **Server Manager** → **Tools** → **Active Directory Administrative Center** (`dsac.exe`).
2. Select **`clinicsys (local)`** in the left navigation pane.
3. In the right-hand **Tasks** pane, click **Enable Recycle Bin...**, read the irreversibility confirmation prompt, and click **OK** twice.
4. Click **Refresh** (`F5`) in the top toolbar.
5. **Verify:** Confirm the **Deleted Objects** container appears under `clinicsys (local)` and **Enable Recycle Bin...** is disabled.

---

## Step 3: Configure Fine-Grained Password Policies / PSOs (`dsac.exe`)
*(Enforces stricter `14`-character password rules on regional Help Desk administrators without altering the baseline `8`-character domain policy for clinical staff).*

1. In **Active Directory Administrative Center** (`dsac.exe`), navigate to **`clinicsys (local)`** → **`System`** → **`Password Settings Container`**.
2. In the right-hand **Tasks** pane, click **New** → **Password Settings**.
3. Configure **`PSO-Regional-HelpDesk-Admins`**:
   * **Name:** `PSO-Regional-HelpDesk-Admins`
   * **Precedence:** `10`
   * **Minimum password length:** `14` characters
   * **Password history:** `24` passwords remembered
   * **Complexity requirements:** Checked
   * **Maximum password age:** `60` days
   * **Account lockout threshold:** `5` invalid logon attempts (Reset after `15` minutes / Lockout duration `15` minutes)
4. Under **Directly Applies To**, click **Add...**, add both **`Abuja_HelpDesk_Admins`** and **`Lagos_HelpDesk_Admins`**, and click **OK**.
5. **Verify:** Open `dsa.msc` (**View** → **Advanced Features**), inspect a Help Desk technician's **Properties** → **Attribute Editor**, and confirm **`msDS-ResultantPSO`** resolves to `CN=PSO-Regional-HelpDesk-Admins,...` while standard clinical staff accounts remain `<not set>`.

---

## Step 4: Delegate Child-OU Password-Reset Permissions to `Clinical_HelpDesk_Admins` (`dsa.msc`)
*(Assigns least-privilege password-reset coverage across both regional child OUs via a single role-based security group).*

1. **Delegate `OU=Abuja,OU=Clinical_Staff`:**
   * In `dsa.msc`, expand **`Clinical_Staff`**, right-click the **`Abuja`** child OU → **Delegate Control...** → **Next**.
   * Click **Add...**, enter **`Clinical_HelpDesk_Admins`**, click **Check Names** → **OK** → **Next**.
   * Select **`Reset user passwords and force password change at next logon`** → **Next** → **Finish**.
2. **Delegate `OU=Lagos,OU=Clinical_Staff`:**
   * Right-click the **`Lagos`** child OU under `Clinical_Staff` → **Delegate Control...** → **Next**.
   * Click **Add...**, enter **`Clinical_HelpDesk_Admins`**, click **Check Names** → **OK** → **Next**.
   * Select **`Reset user passwords and force password change at next logon`** → **Next** → **Finish**.
3. **Verify:** Open **Properties** → **Security** → **Advanced** on both child OUs and confirm **`Clinical_HelpDesk_Admins`** holds **Reset Password** rights scoped to **Descendant User objects**.

---

## Step 5: End-to-End Verification Checklist

### 1. Active Directory Recycle Bin (Pre-Deletion vs. Post-Restoration Integrity)
1. **Capture Baseline (Before Deletion):**
   * In `dsa.msc`, open a test user inside `OU=Lagos,OU=Clinical_Staff` → **Properties** → **Member Of** and **Attribute Editor** (`objectGUID`, `department`, `title`) and screenshot/record the baseline:
     ```powershell
     Get-ADUser -Identity "<test_user>" -Properties Department, Title, MemberOf, objectGUID | Select-Object SamAccountName, Department, Title, objectGUID, MemberOf
     ```
2. **Delete & Restore:**
   * Delete the test user in `dsa.msc`, open `dsac.exe` → **`Deleted Objects`**, right-click the user, and click **Restore**.
3. **Verify Integrity (After Restoration):**
   * Refresh `dsa.msc` and confirm the user returned directly to `OU=Lagos,OU=Clinical_Staff` with all security group memberships, attributes (`Department`, `Title`), and `objectGUID` identical to baseline.

### 2. Fine-Grained Password Policy (PSO) Enforcement
- [ ] Attempted to set a `10`-character password on a member of `Abuja_HelpDesk_Admins` or `Lagos_HelpDesk_Admins` and confirmed AD rejected it under `PSO-Regional-HelpDesk-Admins`, while a `10`-character password succeeds for standard clinical staff.

### 3. Cross-Branch Delegation & Least-Privilege Boundaries
- [ ] Signed into `EHR-WS01` as a regional Help Desk admin, launched `dsa.msc` (RSAT), and confirmed password resets succeed across both `OU=Abuja` and `OU=Lagos` while attempting to reset accounts outside `OU=Clinical_Staff` (e.g., `Domain Controllers` or privileged IT admin OUs) returns **`Access is denied`**.

---

## Step 6: Incident Troubleshooting Simulation (Help Desk Escalation Ticket)
*(Simulated Tier 2 break/fix scenario to validate diagnostic methodology).*

* **Reported Symptom:** A regional Help Desk technician reports they receive `Access is denied` when attempting to reset a nurse's password in `OU=Abuja,OU=Clinical_Staff`, and their own password update was rejected despite meeting the standard `8`-character clinical complexity rule.
* **Root Cause Investigation & Resolution:**
  1. **Diagnose Delegation Failure (`dsa.msc`):** Inspected `OU=Abuja,OU=Clinical_Staff` → **Properties** → **Security** → **Advanced** and checked the technician's group membership (`whoami /groups`), discovering the account was placed in `Lagos_Clinical_Staff` instead of `Lagos_HelpDesk_Admins`. Added the user to `Lagos_HelpDesk_Admins` and had them sign out/in to refresh their Kerberos TGT.
  2. **Diagnose Password Rejection (`dsac.exe` / `Attribute Editor`):** Checked `msDS-ResultantPSO` on the technician's account and confirmed `PSO-Regional-HelpDesk-Admins` (`Precedence: 10`) overrides the Default Domain Policy, requiring a **`14`-character** minimum password for all regional Help Desk admins. Provided a compliant `14+` character passphrase to complete the reset.
