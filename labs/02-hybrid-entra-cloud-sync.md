# Hybrid Identity Integration: On-Premises Active Directory to Microsoft Entra ID

## Overview
Configured a hybrid identity architecture connecting an on-premises Windows Server Active Directory domain (`clinicsys.internal`) to Microsoft Entra ID using **Microsoft Entra Cloud Sync**. Designed to mirror modern healthcare clinic environments where clinical staff authenticate across on-premises workstations and cloud-hosted applications using a single set of credentials.

## Architecture & Security Controls
- **On-Premises Domain Controller:** `DC01` (`clinicsys.internal`)
- **Cloud Sync Engine:** Microsoft Entra Connect Provisioning Agent running under a least-privilege Group Managed Service Account (`CLINICSYS\provAgentgMSA$`)
- **Administrative Role Separation:** Provisioned a dedicated cloud admin (`syncadmin`) assigned the **Hybrid Identity Administrator** role rather than Global Administrator, adhering to the Principle of Least Privilege (PoLP)
- **Scoping & Data Minimization:** Filtered synchronization strictly to `OU=Clinical_Staff,DC=clinicsys,DC=internal`, preventing built-in administrative accounts and non-clinical OUs from syncing to the cloud
- **Authentication:** Enabled **Password Hash Synchronization (PHS)** and restored **Security Defaults** post-deployment to enforce MFA across administrative accounts

## Implementation Steps
1. **Active Directory & UPN Preparation:** Added the routable `*.onmicrosoft.com` domain as an Alternative UPN Suffix in Active Directory Domains and Trusts (`domain.msc`), updated clinical user UPNs (`mscott`), and verified outbound TLS (`TCP 443`) connectivity from `DC01`.
2. **Least-Privilege Admin Provisioning:** Created a dedicated cloud synchronization admin assigned **Hybrid Identity Administrator** to isolate sync management from tenant-wide Global Administrator privileges.
3. **Provisioning Agent & gMSA Deployment:** Installed `AADConnectProvisioningAgentPackage.exe` on `DC01`, generated `provAgentgMSA$` for automated password management, and registered `clinicsys.internal` with Microsoft Entra ID.
4. **OU Scoping & Validation:** Configured an AD-to-Entra sync policy scoped exclusively to `OU=Clinical_Staff,DC=clinicsys,DC=internal`, validated attribute mapping via **Provision on demand**, and enabled continuous 2-minute sync cycles.

## Verification & Troubleshooting Highlights
- **End-to-End PHS Verification:** Confirmed `mscott` synced with `On-premises sync enabled: Yes` and verified cloud authentication by signing into `https://myapps.microsoft.com` using the user's on-premises Active Directory password.
- **Troubleshooting Resolved:**
  - Bypassed legacy WebView MFA blocking during initial agent registration by temporarily toggling Security Defaults during setup and re-enabling MFA enforcement immediately after agent registration.
  - Resolved an HTTP/XHR `readyState: 0` browser session timeout during on-demand provisioning by refreshing the Entra admin portal session token and committing the OU scoping configuration prior to testing.
