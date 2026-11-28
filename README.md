# Week 4 – Penetration Testing Project | Networkwalks

> **CONFIDENTIAL — AUTHORISED PERSONNEL ONLY**
>
> This repository contains a cybersecurity internship training deliverable. It documents a black-box penetration-testing and vulnerability-assessment exercise. **Keep this repository PRIVATE.**

## Project Overview

This repository documents my Week 4 penetration-testing project as part of the Cybersecurity & Ethical Hacking internship at **NETWORKWALKS**.

The project involved assessing the security of a designated practice target, identifying potential vulnerabilities, demonstrating security weaknesses within the authorised scope, investigating sensitive data exposure, and preparing a professional penetration-testing report.

| Project Details | Information |
|---|---|
| Program | Networkwalks Internship |
| Batch | B084 |
| Project | Week 4 – Penetration Testing |
| Target | Mediroza General Hospital |
| Target Website | https://medirozahospital.com |
| Assessment Type | Black-box Penetration Testing |
| Duration | 5 Days |
| Project Status | Documentation prepared; M2 requires final verification |

## Project Objectives

The project was divided into four major milestones.

### M1 – Initial Access

**Objective:** Identify weaknesses in the target website and retrieve three confidential patient PDF laboratory reports.

Activities:
- Perform website reconnaissance.
- Identify exposed directories and entry points.
- Investigate authentication mechanisms.
- Examine potential SQL injection vulnerabilities.
- Access the patient portal within the authorised testing scope.
- Retrieve the three PDF laboratory reports.

**Evidence collected:**
- Patient portal login screenshot.
- SQL injection payload screenshot.
- Patient report listing.
- Opened pathology report screenshots.
- Patient and staff directory listings.

### M2 – Data Extraction (PDF Password Recovery)

**Objective:** Recover the passwords of all three encrypted PDF reports.

Activities:
- Examine PDF encryption.
- Extract PDF password hashes.
- Attempt password recovery using John the Ripper.
- Attempt password recovery using Hashcat.
- Use the RockYou wordlist for password-recovery attempts.
- Verify recovered passwords and PDF contents.

**Tools used:**
- John the Ripper
- Hashcat
- RockYou Wordlist
- Kali Linux

**Evidence status:** Password-recovery attempts were documented. Final successful recovery evidence for all three PDFs requires verification.

### M3 – Sensitive Data Exposure

**Objective:** Investigate further data exposure and identify confidential hospital employee and shareholder information.

Activities:
- Investigate exposed directories and files.
- Examine the internal SQL database backup.
- Analyse the staff database table.
- Identify employee salary information.
- Examine the shareholders database table.
- Analyse ownership percentages and share classifications.

**Database tables identified:**

| Table | Description |
|---|---|
| `staff` | Employee details, departments, job titles and salary information |
| `shareholders` | Shareholder ownership percentages, shares held and share classes |

**Key observations:**
- The supplied database dump contains 30 staff records.
- Employee salary information is stored in ZAR.
- The shareholders table contains 10 records.
- The recorded ownership percentages total 100%.

### M4 – Penetration Testing Report

**Objective:** Prepare a professional report documenting the assessment and its findings.

Activities:
- Document the testing methodology.
- Record identified vulnerabilities.
- Organise supporting screenshots.
- Evaluate potential security impacts.
- Assign qualitative severity ratings.
- Recommend remediation measures.
- Prepare the final penetration-testing report.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Web Browser | Website and directory inspection |
| Gobuster | Directory and file enumeration, if used during testing |
| John the Ripper | PDF password-recovery attempts |
| Hashcat | PDF password-recovery attempts |
| RockYou Wordlist | Password-recovery testing |
| SQL Analysis | Examination of the supplied database backup |

## Findings Summary

The supplied assessment evidence documents the following security concerns:

| Finding | Severity |
|---|---|
| Patient report access | Critical |
| Exposed directory indexing | High |
| Internal HR database backup exposure | Critical |
| Shareholder information exposure | High |
| Incomplete PDF password-recovery evidence | Validation Required |

Severity ratings are qualitative and based on the supplied evidence. They do not independently establish the live production impact.

## Repository Structure

```text
Networkwalks_Week4/
│
├── README.md
│
├── report/
│   └── Penetration_Testing_Report.pdf
│
├── evidence/
│   ├── 01_patient_portal_sqli_payload.jpg
│   ├── 02_patient_portal_report_list.jpg
│   ├── 03_opened_report_redacted_a.jpg
│   ├── 04_opened_report_redacted_b.jpg
│   ├── 05_patient_directory_index.jpg
│   ├── 06_staff_directory_index.jpg
│   ├── 07_hr_database_backup.jpg
│   └── 08_shareholder_table.jpg
│
└── notes/
    └── findings.md
```

*The structure above represents the current eight supplied screenshots. Add further evidence only when it has been collected and verified.*

## Key Learning Outcomes

Through this project, I worked on:

- Black-box penetration-testing methodology.
- Website reconnaissance and directory enumeration.
- Authentication and SQL injection assessment.
- PDF encryption and password-recovery techniques.
- Sensitive information exposure analysis.
- SQL database structure and record analysis.
- Vulnerability severity assessment.
- Professional penetration-testing documentation.
- Security recommendations and remediation planning.

## Disclaimer

This project was conducted as part of a controlled cybersecurity training exercise with written authorisation defined in the Networkwalks project brief.

All testing was restricted to the designated target and agreed scope.

This repository is intended for educational and authorised program review purposes only.

**Confidentiality Notice:** This repository must remain private. Do not distribute original patient reports, employee personal information, national identification numbers, salary records, database backups, credentials, or other confidential materials.

Unauthorized access to computer systems is illegal. Always obtain explicit written permission before conducting security testing.

---

**Program:** Networkwalks – Cybersecurity & Ethical Hacking Internship  
**Batch:** B084  
**Project:** Week 04 – Penetration Testing Project
