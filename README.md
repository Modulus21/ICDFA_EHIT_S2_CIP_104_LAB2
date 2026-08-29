# Lab 2 — File Upload and Command Execution Security Assessment

## Overview
This package contains the full evidence, documentation, and report for Lab 2: a hands-on security assessment of DVWA and OWASP Mutillidae II, focused on file upload validation and OS command injection. All testing was performed against local Docker containers on an isolated Kali Linux VM, using only harmless marker files and non-destructive diagnostic commands (`whoami`, `id`).

## Environment
- **Attacking host:** Kali Linux (Kali Rolling) 2026.1
- **Targets:** DVWA (`127.0.0.1:8081`) and OWASP Mutillidae II (`127.0.0.1:8082`), both as local Docker containers
- **Network isolation:** Host-Only mode (briefly switched to NAT for one DNS resolution test, then reverted)

## Contents
| File | Description |
|---|---|
| `Lab2_Security_Assessment_Report.docx` | Full professional report — methodology, findings, impact assessment, remediation, and analysis questions |
| `Lab2_Rules_of_Engagement.md` | Scope, authorisation, and conduct constraints agreed before testing began |
| `activity_log.txt` | Full timestamped log of every command and action taken |
| `markers/` | Harmless marker files used for testing (image, text, mismatch file) |
| `hashes/` | SHA-256 hashes and file-property records for all marker files |
| `notes/` | Working analysis notes (upload comparison, command injection findings, impact table, remediation table, secure-mode comparison) |
| `screenshots/` | Visual evidence for every test step |

## Key Findings (Summary)
- Both applications accept file uploads with no meaningful validation of extension, content, or filename.
- Both applications are vulnerable to OS command injection via their diagnostic features, confirmed non-destructively via `whoami`/`id`; both execute as the low-privilege `www-data` user.
- DVWA's security-level setting did not reliably persist across pages in this container instance (documented as an environment limitation, not a confirmed bypass).
- Mutillidae's security toggle blocked the tested command injection payload but had zero effect on the file upload vulnerability — demonstrating that a single security toggle does not uniformly protect an application.

## Scope and Authorisation
All testing was self-authorised against the tester's own local containers, with no third-party systems involved. Full scope, constraints, and prohibited actions are defined in `Lab2_Rules_of_Engagement.md`.

## Cleanup
All marker files were removed from both containers and verified via directory listing. Application security settings were reset to their original states. Process listings (`ps aux`) confirmed no persistent artefacts. The test VM was restored from a baseline snapshot after evidence was backed up.
