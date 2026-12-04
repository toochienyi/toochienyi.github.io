# Lab 1: On-Premises Active Directory Infrastructure & HIPAA RBAC

## Overview
Designed and deployed an isolated on-premises Active Directory environment (`clinicsys.internal`) in VMware Workstation Pro to simulate a healthcare clinic's internal network. The lab demonstrates Role-Based Access Control (RBAC), Principle of Least Privilege (PoLP) file server permissions, and automated endpoint configuration via Group Policy Objects (GPOs).

## Lab Topology
- **Hypervisor:** VMware Workstation Pro
- **Domain Controller (`DC01`):** Windows Server running AD DS and DNS (`clinicsys.internal`)
- **Clinical Endpoint (`EHR-WS01`):** Windows 11 workstation joined to `clinicsys.internal`

## Implementation Steps
1. **Domain Deployment & Workstation Join:**
   - Promoted `DC01` to a Domain Controller for `clinicsys.internal` and configured internal DNS resolution.
   - Configured `EHR-WS01` to point to `DC01` for DNS and joined the workstation to the domain.
  
      ![Domain Deployment and Workstation Join](../assets/screenshots/LAB1-DC01-Promotion.png)
      ![Domain Deployment and Workstation Join](../assets/screenshots/LAB1-EHR-WS01-Domain-Join.png)
2. **Organizational Unit (OU) & RBAC Design:**
   - Created dedicated Organizational Units (`Clinical_Staff`, `Clinic_Workstations`, `Admin_HR`) to separate user accounts, endpoints, and administrative objects for granular policy application.
   - Created clinical user accounts (e.g., `mscott`) and assigned them to role-based security groups (`ER_Nurses`) rather than assigning permissions directly to individual users.
  
     ![Active Directory OU and RBAC Security Group Hierarchy](../assets/screenshots/LAB1-AD-OU-Structure.png)
3. **HIPAA-Aligned Least-Privilege File Share (`ER_Docs`):**
   - Created a shared clinical documentation directory (`ER_Docs`) on `DC01`.
   - Disabled inheritance and stripped broad default permissions (`Users` / `Everyone`) to enforce minimum-necessary access to simulated protected health information (PHI).
   - Granted `Modify` permissions strictly to the `ER_Nurses` security group and `Full Control` to Domain Admins.
  
     ![ER_Docs NTFS Security Permissions](../assets/screenshots/LAB1-NTFS-Least-Privilege.png)
4. **Group Policy Drive Mapping (`GPO_Map_ER_Docs`):**
   - Created and linked a Group Policy Object (`GPO_Map_ER_Docs`) to `OU=Clinical_Staff` using Group Policy Preferences to automatically map the `\\DC01\ER_Docs` network share upon clinical user login.
     
   ![Group Policy Management Drive Mapping](../assets/screenshots/LAB1-GPO-Drive-Mapping.png)
   ![Group Policy Management Drive Mapping](../assets/screenshots/LAB1-GPO-Drive-Mapping-2.png)

## Verification
- Signed into `EHR-WS01` as `CLINICSYS\mscott` and confirmed the `ER_Docs` network drive mapped automatically at logon.
- Verified that `mscott` could read and write clinical files inside `ER_Docs` via `ER_Nurses` group membership while unauthorized accounts outside the group were denied access.

  ![Mapped ER_Docs Network Drive on EHR-WS01](../assets/screenshots/LAB1-mscott-Mapped-Drive-1.png)
  ![Mapped ER_Docs Network Drive on EHR-WS01](../assets/screenshots/LAB1-jhalpert-Mapped-Drive-2.png)
