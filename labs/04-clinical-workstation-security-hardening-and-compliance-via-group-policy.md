# Lab 04: Clinical Workstation Security Hardening & Compliance via Group Policy (GPO)

Simulated Tier 1.5 / Tier 2 Endpoint Administration lab for **ClinicSys** (`clinicsys.internal`), enforcing **HIPAA Technical and Physical Safeguards** across shared clinical workstations (`EHR-WS01`) using **Windows Server Active Directory Group Policy (`gpmc.msc`)** and validating policy propagation and break/fix remediation on Windows endpoints.

---

## Quick Navigation

| Phase / Section | Focus Area | Core Skills Demonstrated |
| :--- | :--- | :--- |
| [Phase 1: OU Structure & GPO Linking](#phase-1) | `Clinical_Workstations` OU & GPO Scoping | ADUC object hierarchy, Group Policy Management Console (`gpmc.msc`), least-privilege GPO linking |
| [Phase 2: HIPAA Policy Configuration](#phase-2) | Screen Lock & Removable Storage DLP | HIPAA § 164.312(a)(2)(iii) inactivity timeout, HIPAA § 164.310(d)(1) USB media restriction |
| [Phase 3: Client Enforcement & RSoP Audit](#phase-3) | Policy Propagation & Functional Testing | `gpupdate /force`, `gpresult /r /scope computer`, removable media access denial validation |
| [Phase 4: Break/Fix Troubleshooting Lab](#phase-4) | GPO Precedence & Link Failure Triage | `gpresult /h` HTML report analysis, inheritance/link troubleshooting, compliance restoration |

---

## Lab Environment & Compliance Scope

| Component | Configuration / Details |
| :--- | :--- |
| **Domain Controller** | `DC01.clinicsys.internal` (Windows Server Active Directory Domain Services) |
| **Target Endpoint** | `EHR-WS01` (Shared ER Intake Workstation — `OU=Clinical_Workstations,DC=clinicsys,DC=internal`) |
| **Group Policy Object** | `GPO-HIPAA-Clinical-Workstation-Hardening` |
| **Compliance Framework** | HIPAA Security Rule — Technical Safeguards (§ 164.312) & Physical Safeguards (§ 164.310) |
| **Lab Disclaimer** | Simulated enterprise healthcare IT lab environment constructed in VMware Workstation Pro for technical validation. |

---

<a id="phase-1"></a>
## Phase 1: Organizational Unit (OU) Structure & GPO Linking

Because Group Policy Objects cannot be linked directly to the default Active Directory `Computers` container, shared clinical endpoints must reside inside a dedicated Organizational Unit (`OU=Clinical_Workstations`) so security baselines apply strictly to clinical terminals without impacting servers or administrative systems.

### Implementation Steps (`DC01`)
1. **Verify Endpoint OU Placement (`dsa.msc`):**
   * Confirmed `EHR-WS01` is located inside `OU=Clinical_Workstations,DC=clinicsys,DC=internal` (with `Description` set to `ER Intake Shared Workstation`).
2. **Create and Link Baseline GPO (`gpmc.msc`):**
   * Opened **Group Policy Management** (`gpmc.msc`), right-clicked `Clinical_Workstations`, and selected **Create a GPO in this domain, and Link it here...**.
   * Created **`GPO-HIPAA-Clinical-Workstation-Hardening`** with **Link Enabled** set to `Yes` and **Security Filtering** scoped to `Authenticated Users` (allowing computer objects within the OU to read and apply Computer Configuration settings).

<details>
<summary><strong>Click to view GPMC OU Link Verification Screenshot (DC01)</strong></summary>

![GPMC OU Link Verification](*insert-screenshot-1-path*)

</details>

---

<a id="phase-2"></a>
## Phase 2: HIPAA Security Policy Configuration

To prevent unauthorized viewing of Electronic Health Records (ePHI) on unattended ER intake terminals and block unauthorized data exfiltration via portable USB drives, two Computer Configuration controls were enforced inside `GPO-HIPAA-Clinical-Workstation-Hardening`.

### HIPAA Control Mapping

| GPO Setting Path | Configured Value | HIPAA Safeguard & Clinical Rationale |
| :--- | :--- | :--- |
| `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options > Interactive logon: Machine inactivity limit` | **Enabled (`300` seconds / 5 minutes)** | **HIPAA § 164.312(a)(2)(iii) — Automatic Logoff / Session Lock:** Automatically locks shared ER intake terminals after 5 minutes of inactivity to prevent unauthorized shoulder-surfing or tampering with open EHR sessions. |
| `Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access > All Removable Storage classes: Deny all access` | **Enabled** | **HIPAA § 164.310(d)(1) — Device and Media Controls:** Blocks read, write, and execute permissions across all removable USB storage devices to prevent unencrypted ePHI exfiltration and malware introduction. |

### Configuration Steps (`DC01`)
1. **Configure Automatic Workstation Screen Lock:**
   * Navigated to `Local Policies > Security Options` inside the Group Policy Management Editor.
   * Enabled **`Interactive logon: Machine inactivity limit`** and set the threshold to **`300` seconds**.
2. **Configure Removable Storage Access Restriction:**
   * Navigated to `Administrative Templates > System > Removable Storage Access`.
   * Set **`All Removable Storage classes: Deny all access`** to **`Enabled`**.

<details>
<summary><strong>Click to view GPO Security & Removable Storage Configuration Screenshots (DC01)</strong></summary>

![Machine Inactivity Limit Policy](*insert-screenshot-2a-path*)

![Removable Storage Deny All Access Policy](*insert-screenshot-2b-path*)

</details>

---

<a id="phase-3"></a>
## Phase 3: Client-Side Propagation & Functional Validation (`EHR-WS01`)

After configuring the policy on `DC01`, client-side Group Policy refresh and Resultant Set of Policy (RSoP) diagnostics were executed on `EHR-WS01` under a standard clinical user session (`CLINICSYS\pbeesly`).

### Verification Commands (`cmd.exe`)
```cmd
gpupdate /force
gpresult /r /scope computer
