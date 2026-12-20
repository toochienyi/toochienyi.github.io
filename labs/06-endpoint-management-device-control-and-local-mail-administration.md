# Endpoint Management (MDM), Device Control & Local Mail Administration

**Organization:** ClinicSys Health (`clinicsys.internal`)  
**Environment:** Windows Server Domain Controller (`DC01`), Windows 11 Clinical Workstation (`EHR-WS01`), VMware Workstation Pro  
**Tools:** ManageEngine Endpoint Central Cloud (Free Edition), hMailServer, Mozilla Thunderbird, Windows Defender Firewall  
**Objective:** Simulate enterprise endpoint lifecycle management, HIPAA-aligned removable media restriction, silent software rollout, and internal SMTP/IMAP mail administration without credit-card-gated SaaS trials.

---

## 1. Architecture Overview

| Component | Role | Configuration |
| :--- | :--- | :--- |
| **`DC01`** | AD DS & Local Mail Server | Hosts `clinicsys.internal`, hMailServer (SMTP `25`, IMAP `143`), Domain-scoped firewall rule |
| **`EHR-WS01`** | Managed Clinical Endpoint | Enrolled in ManageEngine Endpoint Central Cloud; member of `Clinical workstations` group |
| **ManageEngine Endpoint Central Cloud** | Cloud MDM / UEM Console | Agent enrollment, group-based Device Control policy, silent software deployment |
| **Mozilla Thunderbird** | Managed Email Client | Deployed silently via Endpoint Central; configured for `nurse@clinicsys.internal` |

---

## 2. Phase 1: Cloud Agent Deployment & Enrollment

### Action Taken
* Created the **ClinicSys Health** tenant in ManageEngine Endpoint Central Cloud (Free Edition).
* Downloaded the standalone Windows Cloud Agent bundle containing `UEMSAgent` (executable) and `DCAgentServerInfo.json` (tenant configuration).
* Extracted the archive locally to `C:\Temp\ME_Agent` on `EHR-WS01` so the installer could read `DCAgentServerInfo.json` automatically during setup.

![File Extraction](../assets/screenshots/LAB6-File-Extraction.png)

* Executed `UEMSAgent` with Administrator privileges.

![UEMSAgent Launch](../assets/screenshots/LAB6-UEMS-Agent-Launch.png)

### Troubleshooting Highlight: Host-to-Guest File Transfer
* **Symptom:** VMware Shared Folders (`\\vmware-host\Shared Folders`) and shared clipboard copy-paste were unresponsive between the Windows 11 host and `EHR-WS01`.
* **Resolution:** Bypassed hypervisor clipboard integration by staging the direct agent download URL via a lightweight web paste bridge (`rentry.co`), downloading the archive directly inside `EHR-WS01`.

### Verification
* Confirmed **ManageEngine Endpoint Central - Agent** status showed **Running** (`Automatic` startup) in `services.msc`.

![Agent Running](../assets/screenshots/LAB6-Agent-Running.png)

* Verified `EHR-WS01` appeared online with a green live-status icon under **Agent → Computers** in the Endpoint Central Cloud console.

![EHR-WS01 Agent](../assets/screenshots/LAB6-EHR-WS01-Agent.png)

---

## 3. Phase 2: Baseline Scan, Group-Based Device Control & Software Deployment

### Action Taken
1. **Baseline Inventory & Patch Scan:** Triggered full inventory and patch scans on `EHR-WS01` to establish a pre-policy compliance baseline.

![Patch Scan Success](../assets/screenshots/LAB6-Patch-Scan-Success.png)

2. **Group-Based HIPAA Device Control Policy:** Rather than applying policies to an individual workstation, created a target group named **`Clinical workstations`**, added `EHR-WS01`, and associated the removable media restriction policy to the group. This mirrors RBAC best practices so future clinical endpoints inherit the control automatically.

![Clinical Workstations Group](../assets/screenshots/LAB6-ClinicalWorkstations-Group.png)

3. **Silent Application Deployment:** Used **Software Deployment → Packages** to deploy **Mozilla Thunderbird** silently to `EHR-WS01` via **Install/Uninstall Software → Computer Configuration** using **Deploy Immediately**.

![Thunderbird Installation](../assets/screenshots/LAB6-Thunderbird-Installation.png)


### Verification
* **Device Control Policy:** Confirmed the policy pushed via Endpoint Central's real-time wake notification and transitioned to **Applied / Succeeded** for `EHR-WS01` without waiting for the standard refresh interval.



* **Software Deployment:** Verified the deployment status read **Succeeded** in **Configurations → View Configurations** and confirmed Mozilla Thunderbird launched cleanly from the `EHR-WS01` Start Menu without user prompts or UAC dialogs.

---

## 4. Phase 3: Local Mail Server (`hMailServer`) & Client Verification

### Action Taken
1. **Server Installation & Domain Setup:** Installed **hMailServer** (Full installation using the built-in SQL Server Compact database) on `DC01`, created the `clinicsys.internal` domain, and provisioned two mailboxes:
   - `nurse@clinicsys.internal`
   - `itadmin@clinicsys.internal`
2. **Least-Privilege Firewall Rule:** Created an inbound rule (`ClinicSys-hMailServer-SMTP-IMAP`) on `DC01` in Windows Defender Firewall:
   - **Protocol / Ports:** TCP `25` (SMTP), `143` (IMAP)
   - **Action:** `Allow the connection` *(selected over IPsec-only because the isolated lab uses plain local SMTP/IMAP)*
   - **Profile:** `Domain` only *(Private and Public remain blocked)*
   - **Scope (Remote IP):** Restricted to the lab's `/24` subnet (`255.255.255.0` mask) rather than `Any` to limit lateral-movement exposure.
3. **Client Configuration:** Configured `nurse@clinicsys.internal` in Mozilla Thunderbird on `EHR-WS01`:
   - **Incoming (IMAP):** `<DC01-IP>`, Port `143`, Connection security `None`, Normal password
   - **Outgoing (SMTP):** `<DC01-IP>`, Port `25`, Connection security `None`, Normal password

### Troubleshooting Highlight: Upstream Website DNS Resolution
* **Symptom:** `hmailserver.com` failed to resolve on the default ISP/hotspot DNS resolver.
* **Resolution:** Switched browser DNS-over-HTTPS to Google DNS (`8.8.8.8`), which resolved the domain immediately and allowed downloading the installer.

### Verification
* **Connectivity:** Ran `Test-NetConnection <DC01-IP> -Port 25` and `-Port 143` from PowerShell on `EHR-WS01` after applying the `/24` subnet firewall scope; both returned `TcpTestSucceeded : True`.
* **End-to-End Mail Flow:** Sent a test email (`ClinicSys Lab 06 Mail Test`) from `nurse@clinicsys.internal` to `itadmin@clinicsys.internal` in Thunderbird and confirmed clean delivery with zero SMTP errors.

---

## 5. Key Takeaways & Security Notes
* **Deprecation Awareness:** Upstream hMailServer is unmaintained and lacks modern TLS 1.2/1.3 patches; for production healthcare environments, an actively maintained platform (e.g., Microsoft 365 Exchange Online, SmarterMail, or Xeams) with enforced TLS/SMTPS (`587`/`465`/`993`) is required.
* **Group-Based Policy Design:** Scoping Endpoint Central policies to **`Clinical workstations`** rather than individual hosts reduces configuration drift as the clinic scales.
* **Subnet Firewall Scoping:** Restricting inbound mail ports to the `/24` subnet balances lateral-movement hygiene with operational stability against DHCP lease changes.
