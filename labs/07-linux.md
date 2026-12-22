# Lab 07: Remote Linux Administration & Tier 1/2 Ticket Triage (`mon-lnx01`)

**Organization (Simulated):** ClinicSys Health Virtual Lab  
**Platform:** VMware Workstation Pro  
**Target Asset:** `mon-lnx01` (Ubuntu Server 26.04.1 LTS, headless CLI)  
**Related Systems:** `DC01` (`dc01.clinicsys.internal` — Domain Controller), `EHR-WS01` (Windows Client)  
**Admin Workflow:** Remote SSH via Windows Terminal / WSL 2 (out-of-band VMware console reserved for recovery only)  
**Accounts:** `labadmin` (bootstrap admin), `clinicops` (scoped operations), `audit-viewer` (read-only)  
**Date:** 2026-12-23  
**Status:** `Completed`  

---

## 1. Scenario & Methodology
ClinicSys Health runs `mon-lnx01` as a headless Ubuntu Server monitoring node alongside `DC01` and `EHR-WS01`. Rather than installing an unnecessary desktop GUI or working inside the limited hypervisor console, Support manages the server remotely over SSH from Windows Terminal (providing readable color themes, scrollback, and reliable copy-paste without adding desktop overhead to the server).

This runbook documents three Tier 1/2 support tickets executed as **controlled fault-injection simulations**:
- **INC-01:** Remote SSH access fails with `Connection refused`; recovered out-of-band via the VMware console, then used as the remote session for the rest of the shift.
- **INC-02:** High disk usage alert simulated with a stale dummy log; traced methodically and cleared safely.
- **INC-03:** `audit-viewer` encounters `Permission denied` on a shared report; fixed using a dedicated group and least privilege instead of `chmod 777`, then verified via both `sudo -u` and a live SSH login as `audit-viewer`.

*Integrity note:* All three faults were deliberately staged inside an isolated lab environment to practice real diagnostic workflows, error verification, and ticket documentation.

---

## 2. Environment & Account Prerequisites
- **VMware Snapshot:** `<e.g., pre-ssh-lab>` taken prior to fault injection for fast rollback if needed.
- **Least-Privilege Accounts (Pre-Configured):**
  - `labadmin` — Bootstrap administrator used for all elevated service, filesystem, and group-management tasks in this runbook (including fallback console login).
  - `clinicops` — Operational account restricted to scoped `NOPASSWD` rules in `/etc/sudoers.d/clinicops` (`systemctl status *`, `systemctl restart *`, `journalctl *`), intentionally blocked from service enablement, group changes, and file ownership updates.
  - `audit-viewer` — Standard read-only account with no `sudo` privileges.

---

## 3. Incident Log & Resolution Runbook

### INC-01: Remote SSH Access Unavailable (`Connection refused`)
- **Severity:** High (blocks remote administration)
- **Reported Symptom:** Tier 1/2 Support cannot connect to `mon-lnx01` over SSH from Windows Terminal / WSL 2.
- **Environment:** Out-of-band recovery performed from the VMware Workstation Pro console as `labadmin`; verification performed remotely over SSH.

**1. Confirm Baseline & Capture IP (Before Fault Injection)**
```bash
ip -br a
```
Verify SSH initially connects from Windows Terminal / PowerShell, then `exit`:
```powershell
ssh labadmin@<MON-LNX01-IP>
```

**2. Simulate the Outage (VMware Console)**
On modern Ubuntu Server releases, OpenSSH uses systemd socket activation (`ssh.socket`). Stopping only `ssh.service` allows an incoming port 22 attempt to auto-start SSH again, so both units are disabled to produce a true outage:
```bash
sudo systemctl disable --now ssh.service ssh.socket
systemctl is-active ssh ssh.socket
```
- **Observed Result:** Both units reported `inactive` (`<attach screenshot: inc01-disabled.png>`).

**3. Reproduce the Ticket Symptom (Windows Terminal / WSL 2)**
```powershell
ssh labadmin@<MON-LNX01-IP>
```
- **Observed Result:** Client immediately returned `Connection refused` (`<attach screenshot: inc01-refused.png>`).

**4. Diagnose & Restore Out-of-Band (VMware Console)**
```bash
systemctl status ssh ssh.socket --no-pager
sudo systemctl enable --now ssh.socket
sudo systemctl start ssh
systemctl is-active ssh.socket ssh
sudo ufw status
```
- **Note on Socket Activation:** While `ssh.socket` reports `active` (listening on TCP port 22), `ssh.service` may legitimately show `inactive` until an incoming connection arrives. If `ufw` is active and blocking SSH, verify port `22/tcp` is allowed (`sudo ufw allow 22/tcp`).
- **Root Cause:** Both `ssh.socket` and `ssh.service` were disabled and stopped (simulated outage).

**5. Verify Remote Access & Stay Connected Over SSH**
```powershell
ssh labadmin@<MON-LNX01-IP>
whoami && hostname
```
- **Verification Output:** `<paste whoami / hostname confirmation>` (`<attach screenshot: inc01-restored.png>`).
- **Status:** `<Resolved — INC-02 and INC-03 executed entirely inside this SSH session>`

---

### INC-02: High Disk Usage Alert on Root Filesystem (`/`)
- **Severity:** Medium
- **Reported Symptom:** Monitoring flagged unexpected disk consumption on `mon-lnx01`.
- **Environment:** Remote SSH session (`labadmin@mon-lnx01`).

**1. Record Baseline & Stage Stale Log Bloat**
Use `500M` instead of `1G` if baseline `Avail` on `/` is under `4G`:
```bash
df -h /
sudo mkdir -p /opt/clinic-reports/archive
sudo fallocate -l 1G /opt/clinic-reports/archive/legacy-monitor.log
```
- **Baseline `/` Reading:** `Size: <SIZE> | Used: <USED> | Avail: <AVAIL> | Use%: <PCT>`

**2. Confirm Spike & Investigate Without Guessing**
```bash
df -h /
sudo du -sh /opt/*
sudo du -sh /opt/clinic-reports/*
ls -lh /opt/clinic-reports/archive/
```
- **Observed Result (Spike):** `Used: <USED> | Avail: <AVAIL> | Use%: <PCT>`
- **Finding:** `du -sh` isolated growth to `/opt/clinic-reports/archive`, where `ls -lh` identified `legacy-monitor.log` (`<1.0G or 500M>`) as the oversized stale file (`<attach screenshot: inc02-triage.png>`).

**3. Clear Bloat Safely & Verify Recovery**
Confirm the exact file path before removing:
```bash
sudo rm /opt/clinic-reports/archive/legacy-monitor.log
df -h /
```
- **Post-Cleanup `/` Reading:** `Size: <SIZE> | Used: <USED> | Avail: <AVAIL> | Use%: <PCT>` (`<attach screenshot: inc02-resolved.png>`).
- **Real-World Operational Note:** If `df -h` does not reclaim space immediately after deleting a live log file, a running process may still hold an open file descriptor (check with `sudo lsof +L1` and restart or reload the owning service / log rotation).
- **Status:** `<Resolved>`

---

### INC-03: `audit-viewer` Receives `Permission denied` on Shared Report
- **Severity:** Low
- **Reported Symptom:** The read-only `audit-viewer` account cannot read `/opt/clinic-reports/daily-health-check.txt`, which is owned by `clinicops`.
- **Environment:** Remote SSH session (`labadmin@mon-lnx01` for remediation; live `audit-viewer@mon-lnx01` SSH login for end-user verification).

**1. Stage Report & Lock Down Permissions**
Create `/opt/clinic-reports/daily-health-check.txt` in `nano` (for example, `ClinicSys daily health report - OK`), save (`Ctrl+O`, `Enter`), and exit (`Ctrl+X`):
```bash
sudo nano /opt/clinic-reports/daily-health-check.txt
sudo chown clinicops:clinicops /opt/clinic-reports/daily-health-check.txt
sudo chmod 600 /opt/clinic-reports/daily-health-check.txt
```

**2. Reproduce Error & Inspect Ownership**
```bash
ls -l /opt/clinic-reports/daily-health-check.txt
sudo -u audit-viewer cat /opt/clinic-reports/daily-health-check.txt
```
- **Observed Result:** `ls -l` showed `-rw-------` owned by `clinicops:clinicops`, and `cat` returned `Permission denied` (`<attach screenshot: inc03-denied.png>`).
- **Root Cause:** Mode `600` restricts access solely to the owner (`clinicops`), denying read access to `audit-viewer`.

**3. Remediate Using Least Privilege (Avoiding `chmod 777`)**
Create a dedicated read-only group, append `audit-viewer` (`-aG` preserves existing secondary groups), reassign file group ownership, and apply mode `640` (owner read/write, group read-only, everyone else no access):
```bash
sudo groupadd report-viewers
sudo usermod -aG report-viewers audit-viewer
sudo chgrp report-viewers /opt/clinic-reports/daily-health-check.txt
sudo chmod 640 /opt/clinic-reports/daily-health-check.txt
```

**4. Verify Read Succeeds & Write Remains Blocked (`sudo -u`)**
```bash
ls -l /opt/clinic-reports/daily-health-check.txt
id audit-viewer
sudo -u audit-viewer cat /opt/clinic-reports/daily-health-check.txt
sudo -u audit-viewer touch /opt/clinic-reports/daily-health-check.txt
```
- **Expected & Observed Check:**
  - `ls -l` displays `-rw-r----- clinicops report-viewers`.
  - `id audit-viewer` lists `report-viewers` under `groups`.
  - `cat` outputs the report contents.
  - `touch` fails with `Permission denied`, confirming write access stays blocked (`<attach screenshot: inc03-verified.png>`).

**5. Verify End-User Experience via Live SSH Login (`audit-viewer`)**
Opened a separate SSH session directly as `audit-viewer` from Windows Terminal / WSL 2 to confirm permissions and new group membership work in a real user login (not just via `sudo -u`):
```powershell
ssh audit-viewer@<MON-LNX01-IP>
```
Inside the `audit-viewer@mon-lnx01` session:
```bash
whoami && id
cat /opt/clinic-reports/daily-health-check.txt
touch /opt/clinic-reports/daily-health-check.txt
```
- **Observed Result:** Authenticated over SSH as `audit-viewer` with `report-viewers` active in the session groups; `cat` displayed the report content, and `touch` returned `Permission denied` (`<attach screenshot: inc03-live-ssh.png>`).
- **Operational Note:** Fresh SSH logins load updated group memberships automatically; if a user already has an open SSH session during a group change, they must log out and reconnect for the new group to take effect.
- **Status:** `<Resolved>`

---

## 4. Escalation Boundaries (Tier 1/2 to Tier 3)
- **Handle at Tier 1/2:** Out-of-band console checks for unreachable SSH, inspecting `systemctl` / `ssh.socket` / `ufw` state, restarting authorized services, locating disk bloat via `df -h` and `du -sh`, clearing confirmed stale/temp files, auditing file ownership with `ls -l` and `id`, and fixing read access via approved least-privilege groups (plus verifying via end-user login).
- **Escalate to Tier 3:** Persistent daemon crashes or `sshd_config` redesign, suspected compromise/unauthorized file growth, partition or virtual disk expansion, production log-rotation policy changes, or cross-department IAM/group architecture changes.

---

## 5. Evidence & Handover Verification Checklist
- [ ] Pre-lab VMware snapshot created
- [ ] **INC-01:** `ssh.service` and `ssh.socket` disabled; `Connection refused` reproduced and captured
- [ ] **INC-01:** SSH restored out-of-band via VMware console; remote session verified via Windows Terminal / WSL 2
- [ ] **INC-02:** Baseline `df -h /` recorded; spike confirmed and located with `du -sh` / `ls -lh`
- [ ] **INC-02:** Stale `legacy-monitor.log` removed; `df -h /` recovery confirmed
- [ ] **INC-03:** `Permission denied` reproduced as `audit-viewer` and captured
- [ ] **INC-03:** `report-viewers` group created, `chmod 640` applied, `cat` succeeded, and `touch` returned `Permission denied`
- [x] **INC-03:** Live SSH login verification completed directly as `audit-viewer` (read succeeded, write denied)
- [ ] Optional: All `<...>` placeholders replaced with actual outputs and screenshots committed to `images/`

---

## 6. Known Notes & Deferred Improvements
- **Internal DNS (Deferred):** `mon-lnx01` currently relies on the shared VMware gateway DNS forwarder rather than `DC01`, so `getent hosts dc01.clinicsys.internal` remains deferred until FQDN-based monitoring is required.
- **SSH Hardening:** Deploy `ed25519` key-based authentication and drop-in `sshd_config.d` restrictions (`PermitRootLogin no`, `PasswordAuthentication no`, `AllowUsers clinicops labadmin` — adding `audit-viewer` if remote audit SSH logins remain required).
- **Sudoers Scope:** Tighten wildcard arguments in `/etc/sudoers.d/clinicops` for `systemctl restart` and `journalctl`.
- **Optional Cleanup:** Remove `/opt/clinic-reports` after capturing screenshots if resetting `mon-lnx01` to a clean baseline before Lab 08.
