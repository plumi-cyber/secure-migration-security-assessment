# Secure Data Migration and Security Assessment for a Nonprofit

I organized 3.6 TB of unstructured legacy data for a Canadian nonprofit, found 11 security and data-integrity issues along the way, and wrote the CEO a report with six recommendations. Four were adopted, including multi-factor authentication and role-based access.

This repository holds the sanitized documentation and scripts from that work.

| | |
|---|---|
| **Role** | Junior Security Analyst |
| **Dates** | April 2026 to present (main engagement April to June 2026) |
| **Setting** | Began as the practicum for my Cybersecurity Specialist diploma at Alberta Educational Centre. I continue to support the organization's access administration. |
| **Author** | Oluwapelumi Kolawole |

## The problem

The organization held about 3.6 TB of data on an encrypted drive. The data came from a forensic recovery of several old devices and covered 9 business entities plus personal backups. Nothing was organized, part of the drive was physically damaged, and nobody knew exactly what was in it.

My brief was to work out what was there, sort it into a structure the organization could use, and prepare it for a move to cloud storage. Sorting it meant looking at it, and looking at it surfaced security problems that had to be dealt with first.

## Results

| Result | Detail |
|---|---|
| **11 findings escalated, 5 resolved** | Includes a live payment-processor credential that was rotated after I reported it. See [Findings and recommendations](docs/findings_and_recommendations.md). |
| **4 of 6 recommendations adopted** | Multi-factor authentication, role-based access, an approval step for access changes, and verifying migrated data before retiring the old storage. |
| **1,668,912 files recovered, no data lost** | Repaired filesystem corruption and separated a USB connection fault from a suspected drive failure. See [Incident notes](docs/incident_notes.md). |
| **Access designed by role** | Permission matrix across five roles, then built in Microsoft 365 (20 staff accounts with MFA) and Google Workspace (volunteer groups). See [Permission matrix](docs/permission_matrix.md). |
| **No false duplicates deleted** | A two-step duplicate check (size first, then MD5) showed that every large "duplicate" was a different file. |
| **Documented handoff** | Data sorted to about 95% by volume and handed to the organization with a written close-out brief. See [Handoff status](docs/handoff_status.md). |

## What is in this repository

```
.
├── README.md
├── docs/
│   ├── findings_and_recommendations.md   The 11 findings and 6 recommendations
│   ├── permission_matrix.md              Who can access what, by role
│   ├── incident_notes.md                 Two incidents: diagnosis and recovery
│   ├── directory_schema.md               The folder structure the data was sorted into
│   ├── audit_log_method.md               How decisions and escalations were recorded
│   └── handoff_status.md                 What was finished and what was left open
└── scripts/
    ├── risk_assessment.sh                Turns the audit log into a severity-ranked report
    ├── dedup_scan.sh                     Size-first, MD5-confirmed duplicate detection
    ├── verify_drive_health.sh            SMART and kernel log check before each session
    └── mount_luks.sh                     Opens and mounts the encrypted volume safely
```

## How the work was done

1. **Assess before touching.** Identified the encryption (LUKS), mounted the volume, and inventoried the contents by size and file type before moving anything.
2. **Escalate what should not be opened.** Credentials and personal information were flagged to the supervisor by location and type. I did not open the files to confirm their contents.
3. **Design the structure with the owner.** Proposed a folder structure by business entity and revised it with the supervisor until it was approved.
4. **Sort in passes, and log every judgment call.** Each decision that needed approval went into an audit log with a status, so nothing depended on memory.
5. **Protect the damaged drive.** Checked drive health at the start of each session and kept reads away from damaged areas.
6. **Prove a duplicate before deleting it.** Files of matching size were hashed. Size alone was never treated as proof.
7. **Report and hand off.** Turned the findings into a ranked report for the CEO and closed with a written brief on what remained open.

## Tools

- **Systems:** Ubuntu, VirtualBox, Windows, LUKS (cryptsetup), NTFS (ntfsfix, ntfs-3g)
- **Diagnosis:** dmesg, smartmontools, blkid, TestDisk
- **Data handling:** find, rsync, du, md5sum, sha256sum, Bash
- **Identity and access:** Microsoft 365 administration, Google Workspace administration
- **Frameworks:** NIST Cybersecurity Framework for the risk assessment, NIST SP 800-30 and MITRE ATT&CK for severity

## Sanitization

This repository contains no organizational data. Names of people, business entities, file paths, device identifiers and credentials have been removed or replaced with generic labels. The organization is not named. The original audit log and activity log are held privately and are not published.
