# Penetration Testing Report
## Black-Box Penetration Test & Vulnerability Assessment

**Project ID:** W4-PM-FINAL  
**Program:** Networkwalks – Cybersecurity & Ethical Hacking Internship  
**Batch:** B084  
**Assessment Duration:** 5 Days  
**Assessment Type:** Black-Box Penetration Testing  

> **CONFIDENTIAL — AUTHORISED PERSONNEL ONLY**
>
> This report contains confidential security assessment findings. It is intended exclusively for authorised program review. Do not publish or distribute this document publicly.

---

# 1. Executive Summary

This report documents a black-box penetration-testing and vulnerability-assessment exercise conducted as part of the Networkwalks Week 4 internship project.

The assessment targeted the Mediroza General Hospital web application:

**Target:** https://medirozahospital.com

The primary objective was to identify security weaknesses, demonstrate potential security impacts within the authorised scope, investigate sensitive information exposure, and prepare a professional penetration-testing report.

The assessment followed four milestones:

1. Initial Access
2. Data Extraction
3. Database and Sensitive Data Exposure
4. Reporting and Assessment

The supplied evidence documents a patient portal, three downloadable pathology report entries, opened report pages, exposed directory indexes, and an internal SQL database backup containing staff and shareholder information.

The assessment identified several significant security concerns, including:

- Potential SQL injection in the patient portal login form.
- Exposure of patient-report content.
- Directory listing enabled on patient and staff paths.
- Exposure of an internal HR database backup.
- Disclosure of confidential shareholder information.

The PDF password-recovery evidence remains incomplete because the supplied terminal output does not establish successful password recovery for all three files.

**Overall Risk Assessment: CRITICAL**

This is a qualitative assessment based on the supplied evidence, not an independent verification of the live production environment.

# 2. Assessment Information

| Field | Details |
|---|---|
| Client / Target | Mediroza General Hospital |
| Target Website | https://medirozahospital.com |
| Assessment Type | Black-Box Penetration Testing |
| Project | Networkwalks Week 4 |
| Program / Batch | B084 |
| Duration | 5 Days |
| Authorisation | Written authorisation stated in project brief |
| Testing Scope | Designated target domain |
| Report ID | W4-PM-FINAL |

## 2.1 Scope

The project brief authorised a full black-box penetration test against the designated target domain.

The testing rules included:

- Testing restricted to the target domain.
- No social engineering.
- No denial-of-service testing.
- No testing outside the agreed scope.
- Independent work during the five-day assessment.

## 2.2 Objectives

The assessment objectives were:

1. Identify exposed website directories and potential entry points.
2. Investigate authentication weaknesses.
3. Retrieve three confidential patient PDF laboratory reports.
4. Examine PDF encryption and attempt password recovery.
5. Investigate further sensitive data exposure.
6. Identify employee salary and shareholder information.
7. Document vulnerabilities, evidence, impact, and remediation recommendations.

# 3. Tools and Technologies

The following tools and technologies are documented in the supplied assessment material.

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Web Browser | Website and directory inspection |
| Gobuster | Directory and file enumeration, if used during testing |
| John the Ripper | PDF password-recovery attempts |
| Hashcat | PDF password-recovery attempts |
| RockYou Wordlist | Password-recovery attempts |
| SQL Analysis | Examination of the supplied database backup |

Only tools actually used during the assessment should be retained in the final tool inventory.

# 4. Methodology and Activities Performed

The assessment followed the four milestones defined in the Networkwalks project brief.

## 4.1 M1 — Initial Access

**Objective:** Identify weaknesses in the target website and retrieve three confidential patient PDF laboratory reports.

### Activities

- Reviewed the target website.
- Inspected the patient portal.
- Investigated the authentication mechanism.
- Examined potential SQL injection weaknesses.
- Identified patient-report download entries.
- Reviewed the accessible patient and staff paths.

### Observation

The patient portal login screenshot shows an SQL injection authentication-bypass payload entered into the username field.

The payload was:

`admin' -- -`

A separate screenshot displays the patient portal after access, listing three password-protected pathology reports.

Two additional screenshots show opened pathology report pages.

The available screenshots demonstrate that report content was accessed during the exercise. However, the login response following the payload submission was not captured. Therefore, the exact authentication-bypass path is not independently established by the available evidence.

### Finding

**Potential SQL Injection and Patient Report Access**

**Severity:** Critical

**Potential Impact:**

- Unauthorised access to patient information.
- Exposure of confidential laboratory reports.
- Patient privacy violations.
- Potential regulatory and reputational consequences.

### Evidence

- `01_patient_portal_sqli_payload.jpg`
- `02_patient_portal_report_list.jpg`
- `03_opened_report_redacted_a.jpg`
- `04_opened_report_redacted_b.jpg`

## 4.2 M2 — Data Extraction and PDF Password Recovery

**Objective:** Recover the passwords of all three encrypted patient PDF reports.

### Activities

The following password-recovery activities were documented:

1. Examined the encrypted PDF files.
2. Extracted PDF password hash material.
3. Prepared the RockYou wordlist.
4. Attempted password recovery using John the Ripper.
5. Attempted password recovery using Hashcat.
6. Reviewed the available terminal output.

### Tools Used

- John the Ripper
- Hashcat v7.1.2
- RockYou Wordlist
- Kali Linux

### Observation

The John the Ripper terminal output displayed:

`No password hashes loaded`

A Hashcat password-recovery attempt was also initiated using PDF hash mode 10500 and a wordlist attack.

However, the supplied Hashcat screenshot only shows startup and device information. It does not show a final recovery status or recovered passwords.

### Finding

**Incomplete PDF Password-Recovery Evidence**

**Status:** Validation Required

### Impact

Without final recovery output, it is not possible to independently verify:

- Whether all three PDF passwords were recovered.
- Which password-recovery method succeeded.
- Whether the recovered passwords matched the corresponding files.
- Whether all three files were successfully decrypted using the documented process.

### Recommendation

- Preserve the original encrypted PDFs and extracted hashes securely.
- Capture final password-recovery output.
- Document the hash-to-file mapping.
- Record tool versions, commands, and timestamps.
- Retain only appropriately redacted evidence in the report.

### Evidence

- `09_pdf_hash_extraction.jpg`
- `10_john_the_ripper_attempt.jpg`
- `11_hashcat_startup.jpg`

**Assessment note:** The password-recovery milestone should not be marked fully completed until successful recovery of all three PDFs is verified.

## 4.3 M3 — Database and Sensitive Data Exposure

**Objective:** Investigate additional data exposure and identify hospital employee salaries and shareholder details.

### Activities

- Investigated exposed directory indexes.
- Reviewed the patient directory.
- Reviewed the staff directory.
- Examined the supplied SQL database backup.
- Analysed the staff table.
- Analysed the shareholders table.
- Reviewed employee salary fields and ownership percentages.

### 4.3.1 Finding F-02 — Directory Listing Enabled

**Severity:** High

**Description:**

The supplied screenshots show directory indexes for:

- `/patient/`
- `/staff/`

The patient directory listing exposes several filenames and application paths, including:

- `reports/`
- `download.php`
- `error_log`
- `login.php`
- `logout.php`
- `portal.php`

The staff directory listing exposes a `login.php` entry.

The screenshots identify LiteSpeed as the web server on port 443.

**Impact:**

Directory listing can expose internal application structure and reveal potentially sensitive files.

If backups, logs, source files, or confidential documents are stored within publicly accessible directories, attackers may discover and retrieve them.

**Evidence:**

- `05_patient_directory_index.jpg`
- `06_staff_directory_index.jpg`

**Recommendation:**

- Disable directory indexing.
- Restrict direct access to sensitive files.
- Move backups and logs outside the public document root.
- Apply authentication and authorisation to sensitive endpoints.
- Verify the configuration after remediation.

### 4.3.2 Finding F-03 — Internal HR Database Backup Exposure

**Severity:** Critical

**Description:**

The supplied SQL backup is identified as:

`mediroza_db_backup_2019.sql`

The backup header identifies the database as:

`mediroza_hr`

The database contains a staff table with fields including:

- Employee name.
- Job title.
- Department.
- Email address.
- Phone number.
- National identification number.
- Monthly salary in ZAR.
- Employment joining date.

The supplied SQL content contains 30 staff records.

**Impact:**

Exposure of this information could result in:

- Employee identity theft.
- Targeted phishing attacks.
- Salary and compensation privacy violations.
- Social engineering.
- Disclosure of internal organisational information.

**Evidence:**

- `07_hr_database_backup.jpg`

**Recommendation:**

- Remove publicly accessible database backups.
- Store backups outside the web document root.
- Encrypt backups at rest.
- Restrict access using least-privilege permissions.
- Review web-server logs for possible backup access.
- Establish backup retention and secure deletion policies.

### 4.3.3 Finding F-04 — Confidential Shareholder Information Exposure

**Severity:** High

**Description:**

The supplied SQL backup contains a `shareholders` table.

The table contains the following fields:

- Shareholder name.
- Ownership percentage.
- Shares held.
- Share class.

The supplied SQL content contains ten shareholder records.

The ownership percentages total 100%, and the records include Ordinary and Preferential share classes.

**Impact:**

Exposure of shareholder information could enable:

- Corporate intelligence gathering.
- Targeted social engineering.
- Stakeholder impersonation.
- Disclosure of confidential ownership structures.

**Evidence:**

- `08_shareholder_table.jpg`

**Recommendation:**

- Restrict shareholder records to authorised personnel.
- Remove publicly accessible database backups.
- Encrypt sensitive corporate records.
- Apply least-privilege database permissions.
- Monitor access to confidential financial information.

# 5. Risk Analysis and Impact

The following table summarises the identified findings.

| ID | Finding | Severity | Evidence Status |
|---|---|---|---|
| F-01 | Potential SQL injection and patient-report access | Critical | Report access demonstrated; exact bypass path unverified |
| F-02 | Directory listing enabled | High | Screenshots provided |
| F-03 | Internal HR database backup exposure | Critical | Database contents supplied |
| F-04 | Shareholder information exposure | High | Database contents supplied |
| F-05 | Incomplete PDF password-recovery evidence | Validation Required | Final recovery output missing |

## 5.1 Severity Definitions

**Critical:** Exposure of highly sensitive patient or employee information that could result in severe confidentiality impact.

**High:** Significant disclosure of internal application structure or confidential business information.

**Medium:** A weakness with a moderate security impact that requires remediation.

**Low:** A weakness with limited direct security impact.

**Validation Required:** An evidence gap that prevents a reliable conclusion about a particular testing milestone. This is a validation status, not a vulnerability severity rating.

## 5.2 Overall Risk

The overall assessment is rated Critical because the supplied evidence indicates potential exposure of patient-report content and confidential HR information.

This rating is qualitative and should be reassessed after technical validation and remediation.

# 6. Recommendations and Remediation

The following remediation actions are recommended.

## 6.1 Priority 1 — Immediate Containment

1. Remove database backups and confidential files from publicly accessible directories.
2. Disable directory indexing on the patient and staff paths.
3. Review web-server and application logs.
4. Restrict access to patient laboratory reports.
5. Investigate potential unauthorised access to confidential records.
6. Escalate findings to the organisation's authorised security and privacy personnel.

## 6.2 Priority 2 — Application and Data Security

1. Use parameterised queries and prepared statements.
2. Enforce server-side authentication and authorisation.
3. Implement object-level access control for patient reports.
4. Store database backups outside the public document root.
5. Encrypt sensitive backups.
6. Apply least-privilege database permissions.
7. Prevent direct access to internal application files and logs.

## 6.3 Priority 3 — Monitoring and Security Assurance

1. Monitor unusual report-download activity.
2. Implement alerts for suspicious access attempts.
3. Scan deployments for exposed backup files.
4. Establish backup retention policies.
5. Conduct periodic vulnerability assessments.
6. Retest all identified findings after remediation.

## 6.4 Retest Acceptance Criteria

The retest should verify that:

- Directory requests no longer expose file listings.
- Database backups cannot be retrieved from public paths.
- Unauthorised users cannot access another patient's reports.
- HR and shareholder information are inaccessible to unprivileged users.
- SQL injection weaknesses are remediated.
- Security logs record denied and suspicious access attempts.

# 7. Conclusion

The Networkwalks Week 4 project provided practical experience in black-box penetration testing, website reconnaissance, authentication assessment, PDF password-recovery techniques, database investigation, and professional vulnerability reporting.

The supplied evidence documents multiple security concerns involving patient-report access, exposed directory indexes, an internal HR database backup, and shareholder information.

The most significant concerns relate to confidentiality and access control.

Immediate attention should be given to restricting sensitive files, securing patient-report access, protecting database backups, and reviewing access logs.

The PDF password-recovery milestone requires additional evidence before successful recovery of all three files can be conclusively claimed.

This report is based on the supplied screenshots, SQL content, and Networkwalks Week 4 project brief. It is not an independent validation of the live target or a substitute for a complete technical evidence package.

# 8. Evidence Register

The following evidence files are associated with the assessment.

| Evidence | Filename | Description |
|---|---|---|
| 01 | `01_patient_portal_sqli_payload.jpg` | Patient portal login with SQL injection payload |
| 02 | `02_patient_portal_report_list.jpg` | Three pathology report download entries |
| 03 | `03_opened_report_redacted_a.jpg` | Opened pathology report |
| 04 | `04_opened_report_redacted_b.jpg` | Opened pathology report |
| 05 | `05_patient_directory_index.jpg` | Patient directory listing |
| 06 | `06_staff_directory_index.jpg` | Staff directory listing |
| 07 | `07_hr_database_backup.jpg` | HR database backup structure |
| 08 | `08_shareholder_table.jpg` | Shareholder table structure |
| 09 | `09_pdf_hash_extraction.jpg` | PDF hash extraction |
| 10 | `10_john_the_ripper_attempt.jpg` | John the Ripper attempt |
| 11 | `11_hashcat_startup.jpg` | Hashcat startup output |

*Evidence files 09–11 should be included only if they exist in the final repository.*

# 9. Limitations

This report is based on the supplied project evidence.

The following limitations apply:

- The original patient PDF files were not included in the evidence reviewed here.
- The complete authentication request and response were not supplied.
- The final Hashcat password-recovery status was not available.
- The exact URL or retrieval request for the SQL backup was not established.
- The screenshots do not independently establish the live production status of the target.
- The supplied evidence does not establish whether the identified issues have been remediated.

These limitations should be considered when interpreting the findings.

# 10. Confidentiality and Disclaimer

This report was prepared as part of the Networkwalks cybersecurity internship training project.

The project brief states that written authorisation was granted for the designated target and that testing was restricted to the agreed scope.

All findings and recommendations are intended for authorised educational and security-review purposes.

This document must remain confidential.

Do not publish original patient reports, employee personal information, national identification numbers, salary records, database backups, credentials, or other sensitive materials.

Security testing must only be performed with explicit written authorisation from the system owner.

---

**Project:** Networkwalks Week 4 – Penetration Testing Project  
**Batch:** B084  
**Report ID:** W4-PM-FINAL  
**Assessment:** Black-Box Penetration Testing & Vulnerability Assessment

**END OF REPORT**