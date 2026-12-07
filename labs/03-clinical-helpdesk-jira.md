# Lab 03: Clinical IT Service Desk & HIPAA Incident Response (Jira Service Management)

## Overview
Simulated Tier 1 Healthcare IT Help Desk operations for **ClinicSys** (`clinicsys.internal`), integrating **Jira Service Management (JSM)** ticketing workflows with an on-premises **Windows Server Active Directory** environment (`DC01`) and clinical workstation (`EHR-WS01`).

## Lab Environment
* **Domain:** `clinicsys.internal`
* **Domain Controller / File Server:** `DC01` (Windows Server)
* **Clinical Endpoint:** `EHR-WS01` (Windows 11, ER Triage Workstation)
* **ITSM Platform:** Jira Service Management (`clinicsys-itsm.atlassian.net`)

## Ticket Index & Progress
| Ticket | Scenario | Core Skills Demonstrated | Status |
| :--- | :--- | :--- | :--- |
| **[Ticket 01](./ticket-01-account-lockout.md)** (`CSD-2`) | Clinical Workstation Account Lockout (`mscott`) | HIPAA identity verification, ADUC unlock, `Event ID 4740` audit, AD computer ownership (`Managed By`) | Completed |
| **[Ticket 02](./ticket-02-rbac-folder-access.md)** | `ER_Docs` Shared Folder Access Denied (`jdoe`) | Role-Based Access Control (RBAC), AD security groups, NTFS/Share permissions, least-privilege approval | In Progress |
| **[Ticket 03](./ticket-03-ehr-gateway-escalation.md)** | EHR Portal `504 Gateway Timeout` | Outage triage, scope determination, network/service diagnostics, structured Tier 2/3 escalation | Pending |
| **[Knowledge Base](./kb-account-lockout-self-service.md)** | Self-Service Password & Lockout Prevention Guide | ITSM documentation, deflection of repeat Tier 1 tickets | Pending |
