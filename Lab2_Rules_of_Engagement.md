# RULES OF ENGAGEMENT (RoE)

### Lab 2 — File Upload and Command Execution Security Assessment

| Field | Detail |
|---|---|
| Document Owner / Tester | Learner (ICDFA Candidate) |
| Engagement Type | Authorised training / educational penetration testing exercise |
| Course / Assessment | ICDFA Practical Lab Assessment — Lab 2 |
| Assessment Window | 24 August 2026 – 6 September 2026 |
| Recommended Focus Period | 26–29 August 2026 |
| Assessment Deadline | Saturday, 29 August 2026, 11:59 PM WAT |
| Document Date | 29 August 2026 |
| Document Status | Final — for lab record and evidence package |

---

## 1. Purpose

This Rules of Engagement (RoE) document defines the authorised scope, boundaries, constraints, and conduct governing the practical security assessment carried out for Lab 2 of the ICDFA coursework. It exists to ensure that all testing activity remains strictly educational, non-destructive, and fully contained within an isolated, learner-owned lab environment, and to provide a clear, agreed reference against which the tester's conduct can be evaluated.

This RoE was prepared and followed by the tester personally, in place of a formal client-authorisation process, because the target systems are the tester's own locally deployed training applications rather than a third party's production or staging environment.

## 2. Authorisation

The tester is authorised to conduct the testing activities described in this document against the in-scope targets listed in Section 4, on the basis that:

- Both target applications are intentionally vulnerable training platforms (DVWA and OWASP Mutillidae II), deployed by the tester for the sole purpose of this coursework.
- Both targets run as Docker containers under the tester's own administrative control, on the tester's own Kali Linux virtual machine.
- No third party owns, operates, or has any expectation of confidentiality, availability, or integrity over these specific container instances.
- This activity is conducted under the instructions and rubric of the ICDFA Lab 2 assessment brief, which explicitly requires hands-on testing against these named platforms in an isolated environment.

No external authorisation letter or third-party sign-off is required, as no third-party asset, network, or data is in scope at any point. This document itself serves as the tester's own record of self-authorisation and agreed constraints.

## 3. Objectives

The engagement exists to practically demonstrate and document the following, per the lab brief:

- Assess client-side and server-side file upload validation, filename handling, and storage handling on both target applications.
- Identify command-execution trust boundaries in both target applications' diagnostic/command-backed features.
- Compare application behaviour between insecure (default/low) and stronger (medium/secure-toggle) configuration modes.
- Document observed versus reasoned potential impact for each confirmed weakness.
- Produce root-cause remediation recommendations for both vulnerability classes.

## 4. Scope

### 4.1 In-Scope Targets

| Target | Access Method | Location |
|---|---|---|
| DVWA (Damn Vulnerable Web Application) | Docker container, port mapping | http://127.0.0.1:8081 (loopback only) |
| OWASP Mutillidae II | Docker container, port mapping | http://127.0.0.1:8082 (loopback only) |

### 4.2 In-Scope Vulnerability Classes

- Unrestricted / weakly validated file upload — DVWA File Upload module; Mutillidae Unrestricted File Upload challenge.
- OS command injection — DVWA Command Injection module; Mutillidae DNS Lookup challenge (and its command-injection equivalent).

### 4.3 In-Scope Test Content

- Learner-created harmless marker files only (a genuine, inert PNG image; a plain-text file; a copy of that text file renamed with a deceptive but non-executable extension).
- Non-destructive, read-only diagnostic commands only, chained onto the application's own diagnostic features (specifically `whoami` and `id`).

### 4.4 Out of Scope

- Any host, network, service, or application other than the two named Docker containers above — including the underlying Kali host OS, the Docker engine itself, the hypervisor, and any other software running on the tester's machine.
- Any third-party system, network, or data of any kind.
- Uploading or attempting to upload any executable file, script, or web shell of any kind, regardless of whether it would be triggered.
- Any malware, backdoor, or persistence mechanism.
- Any reverse shell, bind shell, or any form of external command-and-control callback.
- Any command with destructive, modifying, or irreversible effect (e.g. file deletion outside the tester's own created markers, configuration changes, service restarts/stops, account creation/modification, database writes).
- Any attempt at privilege escalation, lateral movement, or access to files, credentials, or systems unrelated to the specific test being performed.
- Public exposure of either application on any network interface other than loopback (127.0.0.1).

## 5. Rules of Engagement — Conduct and Constraints

### 5.1 Environment Isolation

- All testing is to be performed from a dedicated Kali Linux virtual machine (Kali Rolling, version 2026.1), never from a shared or production host.
- Both target applications must run only as local Docker containers, reachable only via 127.0.0.1 loopback addresses on non-default ports (8081 for DVWA, 8082 for Mutillidae). Neither application is to be bound to a network-reachable interface or exposed beyond the local host at any time.
- The VM's network adapter is normally configured in Host-Only mode, which permits no route to the LAN or the internet. A temporary, documented exception is permitted solely to obtain outbound DNS resolution for the Mutillidae DNS Lookup baseline test (see Section 5.2); this exception must be reverted to Host-Only mode as soon as that specific test is complete, and must never involve exposing any inbound port.

### 5.2 Permitted Network Mode Changes

Any change to the VM's networking mode during the engagement must be:

- Limited to the minimum change needed to complete a specific, named test step.
- Outbound-only in effect — no inbound port is to be exposed to any network at any time, in either Host-Only or NAT mode.
- Logged with a timestamp, the reason for the change, and the timestamp at which the adapter was reverted.
- Reverted to Host-Only mode as soon as the specific test requiring it is complete, and no later than the start of the secure-mode retest phase.

### 5.3 Test Content Constraints

- Only the three learner-created marker files described in Section 4.3 may be uploaded to either target. No other file, of any type or origin, may be uploaded.
- No uploaded file may contain executable code of any kind (PHP, shell script, HTML with active script content, etc.), regardless of its extension or MIME type. A misleading extension is permitted only where the underlying content remains inert plain text or a genuine, harmless image.
- Only `whoami` and `id` (or functionally equivalent, strictly read-only, non-destructive commands agreed in advance) may be used to demonstrate command injection. No command that writes, deletes, downloads, transmits data externally, starts a listener, or alters any system state is permitted.
- No attempt may be made to read files outside the immediate evidence of command execution (e.g. no reading of `/etc/passwd`, application source containing credentials, or database contents), even though the confirmed vulnerability would technically allow it. Such access is to be described only as reasoned "potential impact," never demonstrated.

### 5.4 Evidence Handling

- All actions are to be logged in real time to a running, timestamped activity log.
- Screenshots are to be captured at each meaningful state change and named descriptively.
- File integrity of all marker files is to be established via SHA-256 hash prior to use.
- Evidence must be copied off the test VM before any snapshot restore or environment reset that would otherwise destroy it.

### 5.5 Prohibited Actions

The following are prohibited at all times during this engagement, without exception:

- Uploading or executing any malware, web shell, or reverse/bind shell.
- Establishing any external network callback or command-and-control channel.
- Creating any persistence mechanism (scheduled task, cron job, new user account, startup script, etc.).
- Attempting privilege escalation beyond the web-server service account context.
- Accessing, modifying, or deleting any file not created by the tester for this exercise, with the sole exception of the exact, named cleanup actions described in Section 6.
- Exposing either target application on any publicly or network-reachable interface.
- Testing any system, application, or network not explicitly listed in Section 4.1.

## 6. Cleanup and Restoration Requirements

- All learner-created marker files are to be removed from both containers at the conclusion of testing, targeted by exact filename only — no wildcard deletion.
- Both applications' security-level/mode settings are to be reset to their original state (DVWA: Low; Mutillidae: default/insecure toggle state).
- Running processes inside both containers are to be reviewed (`ps aux` or equivalent) to confirm no listener, scheduled task, or unexpected process was left behind.
- As a final, comprehensive guarantee, the tester's VM is to be restored from a known-good baseline snapshot after evidence has been securely copied off the VM.

## 7. Communication and Escalation

As this is a self-contained, single-operator educational exercise with no third-party stakeholders, no live communication channel or incident escalation contact is required. In the event that testing were to unexpectedly affect any system outside the declared scope (Section 4.1), the tester agrees to immediately halt all testing, document the deviation, and report it before resuming any further activity.

## 8. Duration and Validity

This RoE is valid only for the stated assessment window (24 August 2026 – 6 September 2026) and only for the specific target instances described in Section 4.1. It does not authorise testing of any future or differently configured instance of DVWA or Mutillidae, nor does it carry over to any other coursework or engagement.

## 9. Acknowledgement

By proceeding with this assessment, the tester acknowledges having read, understood, and agreed to operate strictly within the scope, constraints, and prohibited-actions list set out in this document for the entire duration of the engagement.

**Tester (Learner):** Habeeb Sikiru &nbsp;&nbsp;&nbsp; **Date:** 29th of August, 2026
