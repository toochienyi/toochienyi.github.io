# Lab 07: Linux Server Onboarding & Tier 1/2 Support Triage (`mon-lnx01`)

**Organization (Simulated):** ClinicSys Health Virtual Lab  
**Platform:** VMware Workstation Pro  
**Target Asset:** `mon-lnx01` (Ubuntu Server 26.04.1 LTS)  
**Related Systems:** `DC01` (`dc01.clinicsys.internal` — Domain Controller), `EHR-WS01` (Windows Client)  
**Accounts:** `labadmin` (bootstrap admin), `clinicops` (scoped operations), `audit-viewer` (read-only)  
**Date:** 2026-12-22  
**Status:** Completed (Baseline Onboarding & Handover — Known DNS Finding Documented)  

---

## 1. Scenario & Objective
ClinicSys Health deployed a new Ubuntu Server monitoring node (`mon-lnx01`) on the same virtual lab network as `DC01` and `EHR-WS01`. Before transitioning the server into routine operations, Tier 1/2 Support completed a **post-deployment readiness check** to:

- Verify remote-management readiness (`ssh`) and review recent service logs (`journalctl`).
- Confirm IP addressing, default routing, ICMP reachability to `DC01`, and DNS resolution behavior.
- Check baseline disk capacity (`df -h`) and confirm provisioned accounts follow least privilege.
- Document operational incidents resolved during onboarding, record known handover findings, and define escalation boundaries for Tier 3.

---

## 2. Account & Privilege Baseline (Completed)
- **`labadmin`:** Bootstrap account created during OS installation for initial setup, package administration, and fallback VMware console access.
- **`clinicops`:** Operational account configured with a scoped `NOPASSWD` drop-in file at `/etc/sudoers.d/clinicops` (`chmod 0440`) allowing only `systemctl status *`, `systemctl restart *`, and `journalctl *`. Validated with `sudo visudo -c` (`parsed OK`) and `sudo -l -U clinicops`.
- **`audit-viewer`:** Standard read-only account with zero `sudo` privileges, validated with `sudo -l -U audit-viewer`.

*Note on least privilege:* `clinicops` is still required to invoke `sudo` for elevated commands so actions remain explicit and logged; `NOPASSWD` only removes the password prompt for the allowlisted commands.

---

## 3. Post-Deployment Health Check Runbook

### 3.1 Service Health & Log Triage
**Purpose:** Confirm remote-management access is active and review recent logs for startup or authentication issues.

```bash
systemctl status ssh --no-pager
systemctl is-active ssh
journalctl -u ssh -n 20 --no-pager
```

- **Expected State:** `ssh` reports `active (running)` / `active`, with no fatal configuration or crash errors in the last 20 log lines.
- **If Inactive:** Check enablement and package state (`systemctl is-enabled ssh`, `dpkg -l | grep openssh-server`). From `labadmin`, enable and start the service (`sudo systemctl enable --now ssh`) or install `openssh-server` if missing, then verify logs.
- **Onboarding Outcome:** Initial check found `ssh` inactive; resolved via service activation (see **INC-01** below).

### 3.2 Network Reachability & DNS Resolution
**Purpose:** Verify `mon-lnx01` pulled a lease on the ClinicSys subnet, confirm reachability to `DC01`, and document internal hostname resolution behavior.

```bash
ip -br a
ip route
ping -c 3 <DC01-IP>
resolvectl status
cat /etc/resolv.conf
getent hosts dc01.clinicsys.internal
```

- **Expected State:**
  - Active interface is `UP` with an IPv4 address on the same `/24` subnet as `DC01` and `EHR-WS01`, plus a valid default gateway.
  - `ping -c 3 <DC01-IP>` receives replies with `0% packet loss`.
  - `resolvectl status` points to the internal AD DNS server (`DC01`), allowing `getent hosts dc01.clinicsys.internal` to return `DC01`'s IPv4 address.
- **Onboarding Outcome:**
  - IP and default route verified on the lab network.
  - Initial `ping` returned `100% packet loss`; resolved after powering on `DC01` (see **INC-02** below).
  - `getent hosts dc01.clinicsys.internal` returned no output; traced to DHCP-assigned gateway DNS rather than `DC01` (see **Known Handover Finding** below).

### 3.3 Disk Capacity & Account Sanity Checks
**Purpose:** Catch low-disk conditions early before logs or updates stall, and confirm account roles match onboarding requirements.

```bash
df -h
id clinicops audit-viewer
```

- **Expected State:**
  - Root filesystem (`/`) usage is well below 80% (usage above 85–90% triggers a priority ticket).
  - Both `clinicops` and `audit-viewer` return valid UIDs, GIDs, and expected group memberships (neither in `sudo` or `root`).
- **Onboarding Outcome:** Disk capacity check (`df -h`) completed during onboarding sign-off with healthy headroom expected for a fresh VM; least-privilege account checks completed in Section 2. *(Attach terminal screenshot if desired for visual audit proof.)*

---

## 4. Incidents Resolved During Onboarding

### INC-01: `ssh` Service Inactive on Initial Check
- **Ticket Summary:** Remote management (`ssh`) unavailable during initial post-deployment verification of `mon-lnx01`.
- **Symptom:** Running the baseline `systemctl` check reported `ssh` as inactive.
- **Troubleshooting Steps:** Checked service status and unit enablement (`systemctl status ssh --no-pager`, `systemctl is-enabled ssh`) and verified package presence (`dpkg -l | grep openssh-server`).
- **Resolution:** Activated the `ssh` service from `labadmin` so remote management became available for routine Tier 1/2 access and log review via `journalctl -u ssh`.
- **Status:** **Resolved**

### INC-02: 100% Packet Loss Pinging `DC01` from `mon-lnx01`
- **Ticket Summary:** Newly deployed Linux node could not reach Domain Controller `DC01` over ICMP.
- **Symptom:** Running `ping -c 3 <DC01-IP>` from `mon-lnx01` returned `100% packet loss`.
- **Troubleshooting Steps:** Worked through standard Tier 1/2 causes in order before escalating:
  1. Reviewed Windows Defender Firewall ICMPv4-In considerations on `DC01`.
  2. Verified VMware virtual network adapter / subnet alignment assumptions between `mon-lnx01` and `DC01`.
  3. Checked target VM power state in VMware Workstation Pro.
- **Root Cause:** `DC01` was powered off in VMware Workstation Pro.
- **Resolution:** Powered on `DC01`, allowed Windows Server boot initialization to settle, and re-ran `ping -c 3 <DC01-IP>` from `mon-lnx01`.
- **Verification & Status:** **Resolved** — `mon-lnx01` successfully received ping replies from `DC01`.

---

## 5. Known Handover Finding (Deferred)

### HF-01: Internal Hostname `dc01.clinicsys.internal` Does Not Resolve via `getent`
- **Observation:** Running `getent hosts dc01.clinicsys.internal` produced no output and returned immediately to the shell prompt (standard `getent` behavior when a lookup fails with exit code `2`).
- **Diagnosis:** Checking `resolvectl status` showed `mon-lnx01` is using the shared VMware virtual network gateway (the same default gateway used by `DC01`) as its DNS server instead of `DC01`'s IP address. The gateway forwards public queries but has no zone data for `clinicsys.internal`.
- **Impact:** IP-based connectivity and monitoring to `DC01` work normally, but FQDN-based lookups against `clinicsys.internal` do not resolve from `mon-lnx01`.
- **Decision:** Logged as a known handover finding rather than modifying Netplan during initial Tier 1/2 onboarding.
- **Documented Remediation (Future Change):**
  1. Confirm `DC01` answers directly with `nslookup dc01.clinicsys.internal <DC01-IP>`.
  2. Back up `/etc/netplan/<file>.yaml` to `~/netplan-backup.yaml`.
  3. Update the interface in Netplan with `dhcp4-overrides: { use-dns: false }`, set `nameservers.search: [clinicsys.internal]`, and set `nameservers.addresses: [<DC01-IP>]`.
  4. Apply safely using `sudo netplan try` and re-verify with `resolvectl status`, `getent hosts dc01.clinicsys.internal`, and `getent hosts ubuntu.com` (note: this introduces a dependency on `DC01` remaining powered on for DNS).

---

## 6. Escalation Boundaries (Tier 1/2 → Tier 3)
- **Handle at Tier 1/2:** Confirming VM power states, checking `systemctl` status and `journalctl` logs, starting authorized services, validating IP/subnet/gateway/DNS settings, testing basic `ping` reachability, reviewing `df -h` capacity, verifying accounts with `id`, and documenting clear incident and handover notes.
- **Escalate to Tier 3:** Persistent service crashes after restart, `sshd_config` or `sudoers` policy design changes, Netplan/internal DNS architecture changes, firewall policy redesign, cross-subnet routing failures, or disk expansion/partitioning.

---

## 7. Handover Verification Checklist
- [x] `labadmin`, `clinicops` (scoped `NOPASSWD` `sudo`), and `audit-viewer` (read-only) provisioned and verified
- [x] **INC-01:** `ssh` inactive state diagnosed and resolved via service activation
- [x] `systemctl` status and `journalctl` onboarding log checks completed
- [x] `ip -br a` and `ip route` onboarding checks completed
- [x] **INC-02:** `100% packet loss` traced to powered-off `DC01`; powered on and ping verified
- [x] **HF-01:** DNS lookup behavior investigated (`resolvectl status` / `getent`) and logged as a known handover finding
- [x] `df -h` baseline disk capacity check completed

---

## 8. Future Iteration / Deferred Hardening
- Point `mon-lnx01` DNS to `DC01` via Netplan (`HF-01`) when FQDN-based monitoring is needed.
- Configure `ed25519` SSH key-only login and `sshd_config.d` hardening (`PermitRootLogin no`, `PasswordAuthentication no`, `AllowUsers clinicops`).
- Tighten wildcard arguments in `/etc/sudoers.d/clinicops` for `systemctl restart` and `journalctl`.
