# Findings and Recommendations

Eleven findings were escalated during the data triage. Five were formally resolved before handoff. The CEO received a written report with six recommendations and adopted four.

All findings are described by type and location category only. Nothing here identifies the organization, a person, or a file.

## Summary

| Measure | Count |
|---|---|
| Findings escalated | 11 |
| Formally resolved | 5 |
| Open, monitored or accepted at handoff | 6 |
| Security findings with a severity rating | 5 (1 critical, 2 high, 1 medium, 1 low) |
| Recommendations made | 6 |
| Recommendations adopted | 4 |

## How severity was assigned

The risk assessment followed the NIST Cybersecurity Framework. Severity followed the likelihood and impact approach in NIST SP 800-30, with MITRE ATT&CK techniques noted where one applied.

| Severity | Meaning in this project |
|---|---|
| Critical | A credential or secret that could be used right now |
| High | Unprotected personal information, or software and artifacts that weaken a security control |
| Medium | A threat to the integrity or availability of the data |
| Low | A configuration or working-practice weakness |

## Security findings

| # | Severity | Finding | Action | Status |
|---|---|---|---|---|
| S1 | Critical | Backup codes for a payment-processor account, stored in an unsorted user folder (ATT&CK T1552, Unsecured Credentials) | Escalated the same day without opening further files. The supervisor confirmed the credential was live and rotated it. | Resolved |
| S2 | High | An application-control bypass reference and 7 unsigned executables in a workstation backup | Escalated. Executables removed after supervisor approval and the bypass reference documented. | Resolved |
| S3 | High | An archive of 19 subfolders of personal information salvaged from several machines | Blocked from all bulk operations until each subfolder had a disposition decision. | Open at handoff |
| S4 | Medium | Filesystem corruption (NTFS Master File Table mismatch) on the working drive | Repaired, then verified by walking all 1,668,912 files with zero errors. | Resolved |
| S5 | Low | USB passthrough to the virtual machine dropped at session end, leaving the volume marked dirty | Reported as a configuration concern. A mount procedure was written to handle it safely. | Mitigated |

**A note on S2.** The bypass reference does not prove misuse. An administrator researching their own environment leaves the same trace as someone testing a way around the control. It was reported as an artifact that needed an owner's explanation, not as an incident.

## Data-integrity and data-handling findings

| # | Finding | Action | Status |
|---|---|---|---|
| D1 | Access credentials for remote file transfer and remote desktop, stored as plain files in a workstation backup | Escalated. Deleted with supervisor authorization. | Resolved |
| D2 | A read command that entered a damaged area triggered repeated USB resets and a hung read lasting over three minutes | Diagnosed from the kernel log as a connection-layer event, recovered, and the command pattern corrected. | Resolved |
| D3 | 55 unstable sectors on the working drive | Tracked every session. The count did not grow, which pointed to old, bounded damage. | Monitored |
| D4 | Recovered folders whose file contents could not be read (old recordings and credential stores) | Affected areas mapped and reported. Contents accepted as lost. | Accepted |
| D5 | A financial archive area returning 91 read errors | Quarantined from all operations. Supervisor ruled on what to recover. | Quarantined |
| D6 | A property-records archive with 36 entries naming third parties | Escalated with routing options for the supervisor to choose from. | Open at handoff |

## Recommendations to the CEO

The report ranked the recommendations by risk and explained each in plain language.

| # | Recommendation | Addresses | NIST CSF area | Decision |
|---|---|---|---|---|
| R1 | Turn on multi-factor authentication for all accounts | S1, D1 | Protect: identity and access | Adopted |
| R2 | Give access by role, not by person | S3, D6 | Protect: identity and access | Adopted |
| R3 | Require approval before anyone's access is changed | S2, S3 | Protect: identity and access | Adopted |
| R4 | Verify migrated data against the source before retiring the old storage | S4, D2 to D5 | Protect: data security | Adopted |
| R5 | Classify data into three sensitivity tiers (Critical, High, Standard) and handle each tier differently | S3, D4, D6 | Identify: asset management | Not adopted |
| R6 | Set a credential storage policy: a password manager, no credentials in plain files, rotation after exposure | S1, D1 | Protect: identity and access | Not adopted |

## What happened after the report

- **R1 and R2** were built: 20 staff accounts in Microsoft 365 with MFA enforced, and groups structured from the organization chart. See [Permission matrix](permission_matrix.md).
- **R3** became the working rule for access changes.
- **R4** was written into the handoff, because the migration itself was left with the organization. See [Handoff status](handoff_status.md).
- **R5 and R6** were not taken up. They remain the recommended next steps.
