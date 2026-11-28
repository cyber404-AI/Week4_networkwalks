# Vulnerability Findings
## Networkwalks – Week 04 Penetration Testing Project

**Project ID:** W4-PM-FINAL  
**Target:** Mediroza General Hospital  
**Website:** https://medirozahospital.com  
**Assessment Type:** Black-Box Penetration Testing  
**Program:** Networkwalks – Cybersecurity & Ethical Hacking  
**Batch:** B084  

> **CONFIDENTIAL — AUTHORISED PERSONNEL ONLY**
>
> This document contains security assessment findings from an authorised training exercise. Keep this repository private.

---

# 1. Findings Summary

The assessment identified four primary security findings and one evidence-validation issue.

| Finding ID | Vulnerability | Severity |
|---|---|---|
| F-01 | Potential SQL Injection and Patient Report Access | Critical |
| F-02 | Directory Listing Enabled | High |
| F-03 | Internal HR Database Backup Exposure | Critical |
| F-04 | Confidential Shareholder Information Exposure | High |
| F-05 | Incomplete PDF Password-Recovery Evidence | Validation Required |

**Overall Risk: CRITICAL**

The overall risk is based on the potential exposure of sensitive patient information and confidential employee records.

---

# 2. Detailed Vulnerability Findings

## F-01: Potential SQL Injection and Patient Report Access

**Severity:** Critical  
**Category:** Injection / Broken Access Control  
**Affected Endpoint:** `/patient/login.php`  
**Status:** Observed; exact authentication-bypass path unverified.

### Description

During the assessment, the patient portal login form was investigated for SQL injection vulnerabilities.

The following payload was entered into the username field:

```sql
admin' -- -
```

The supplied screenshot documents the payload submission.

A subsequent patient portal screenshot displays three password-protected pathology laboratory report entries. Additional screenshots show opened pathology report pages.

This evidence demonstrates access to patient-report content during the exercise. However, the exact relationship between the submitted SQL injection payload and successful portal access is not independently established because the login response was not captured.

### Security Impact

- Potential unauthorised access to patient information.
- Exposure of confidential pathology reports.
- Patient privacy violations.
- Potential regulatory and reputational consequences.
- Possible compromise of authentication controls.

### Evidence

| Evidence | Description |
|---|---|
| `01_patient_portal_sqli_payload.jpg` | SQL injection payload entered into the login form. |
| `02_patient_portal_report_list.jpg` | Patient portal displaying three report entries. |
| `03_opened_report_redacted_a.jpg` | Opened pathology report. |
| `04_opened_report_redacted_b.jpg` | Opened pathology report. |

### Recommendation

1. Use parameterised SQL queries and prepared statements.
2. Implement strict server-side input handling.
3. Enforce authentication and authorisation on every report request.
4. Ensure patients can access only their own reports.
5. Implement secure session management.
6. Monitor suspicious authentication attempts.

---

## F-02: Directory Listing Enabled

**Severity:** High  
**Category:** Security Misconfiguration  
**Affected Paths:**
- `/patient/`
- `/staff/`

**Status:** Observed in supplied screenshots.

### Description

During directory inspection, publicly accessible directory indexes were identified.

The patient directory exposed the following entries:

```text
/patient/
├── reports/
├── download.php
├── error_log
├── login.php
├── logout.php
└── portal.php
```

The staff directory exposed:

```text
/staff/
└── login.php
```

The screenshots identify LiteSpeed Web Server operating over HTTPS on port 443.

The directory indexes reveal internal application filenames and directory structures.

### Security Impact

- Disclosure of internal application structure.
- Discovery of potentially sensitive files.
- Increased attack surface.
- Possible exposure of application logs and confidential documents.
- Assistance to attackers during reconnaissance.

### Evidence

| Evidence | Description |
|---|---|
| `05_patient_directory_index.jpg` | Directory index exposing patient application files. |
| `06_staff_directory_index.jpg` | Directory index exposing the staff login entry. |

### Recommendation

1. Disable directory indexing in the web-server configuration.
2. Move sensitive files outside the public document root.
3. Restrict direct access to logs and backups.
4. Apply access controls to sensitive application paths.
5. Verify that directory requests no longer expose file listings.

---

## F-03: Internal HR Database Backup Exposure

**Severity:** Critical  
**Category:** Sensitive Data Exposure / Information Disclosure  
**Affected File:** `mediroza_db_backup_2019.sql`  
**Database:** `mediroza_hr`  
**Status:** Database backup contents supplied.

### Description

During the assessment, an internal SQL database backup was identified and examined.

The backup filename is:

```text
mediroza_db_backup_2019.sql
```

The database name is:

```text
mediroza_hr
```

The supplied SQL content contains a staff table with 30 employee records.

The table contains the following fields:

| Field | Description |
|---|---|
| id | Employee record identifier |
| full_name | Employee name |
| job_title | Employee designation |
| department | Department |
| email | Official email address |
| phone | Contact number |
| national_id | National identification number |
| monthly_salary_zar | Monthly salary |
| date_joined | Employment joining date |

The backup also contains confidential employee compensation and identity information.

### Security Impact

Exposure of the database backup could result in:

- Employee identity theft.
- Targeted phishing attacks.
- Disclosure of salary information.
- Social engineering attacks.
- Exposure of internal organisational information.
- Potential financial and reputational damage.

### Evidence

| Evidence | Description |
|---|---|
| `07_hr_database_backup.jpg` | Screenshot showing the internal HR database backup structure and redacted records. |

The supplied SQL content provides additional evidence of the database structure and records.

### Recommendation

1. Remove database backups from publicly accessible directories.
2. Store backups outside the web document root.
3. Encrypt database backups.
4. Apply least-privilege access controls.
5. Review web-server logs for possible backup downloads.
6. Rotate any credentials or secrets found in exposed backups.
7. Establish secure backup retention and deletion policies.

---

## F-04: Confidential Shareholder Information Exposure

**Severity:** High  
**Category:** Sensitive Business Information Disclosure  
**Affected Table:** `shareholders`  
**Database:** `mediroza_hr`  
**Status:** Observed in supplied SQL content and screenshot.

### Description

The supplied database backup contains a table named:

```sql
shareholders
```

The table contains ten shareholder records.

Its structure includes:

| Field | Description |
|---|---|
| id | Shareholder record identifier |
| shareholder_name | Shareholder name |
| share_percent | Ownership percentage |
| shares_held | Number of shares |
| share_class | Share classification |

The supplied records contain ownership percentages totalling 100%.

Two share classifications are present:

- Ordinary
- Preferential

This information represents confidential business and ownership data.

### Security Impact

- Disclosure of confidential ownership structures.
- Corporate intelligence gathering.
- Targeted social engineering.
- Potential stakeholder impersonation.
- Exposure of sensitive business information.

### Evidence

| Evidence | Description |
|---|---|
| `08_shareholder_table.jpg` | Screenshot showing the shareholder table structure and redacted records. |

### Recommendation

1. Restrict shareholder records to authorised personnel.
2. Remove database backups from public directories.
3. Encrypt confidential business records and backups.
4. Apply least-privilege database permissions.
5. Monitor access to sensitive financial information.
6. Establish appropriate information-disclosure controls.

---

## F-05: Incomplete PDF Password-Recovery Evidence

**Severity:** Validation Required  
**Category:** Assessment Evidence Gap  
**Affected Files:** Three encrypted pathology PDF reports  
**Status:** Recovery not conclusively demonstrated.

### Description

The second assessment milestone involved extracting PDF password hashes and attempting password recovery.

The supplied evidence documents the following activities:

1. PDF hash extraction.
2. RockYou wordlist preparation.
3. John the Ripper password-recovery attempt.
4. Hashcat v7.1.2 execution using PDF mode 10500.

The John the Ripper output displayed:

```text
No password hashes loaded
```

The Hashcat screenshot shows startup and device information but does not contain a final recovery result.

Although opened report screenshots are available, they do not independently establish that the reports were decrypted through the documented password-recovery process.

### Impact

The available evidence cannot confirm:

- Successful password recovery for all three PDFs.
- Which recovery tool successfully recovered a password.
- The relationship between each recovered password and its PDF.
- Completion of the password-recovery milestone.

### Evidence

| Evidence | Description |
|---|---|
| `09_pdf_hash_extraction.jpg` | PDF hash extraction and wordlist preparation. |
| `10_john_the_ripper_attempt.jpg` | John the Ripper attempt. |
| `11_hashcat_startup.jpg` | Hashcat startup output without final recovery status. |

### Recommendation

1. Preserve the original encrypted PDFs and extracted hashes.
2. Capture complete final password-recovery output.
3. Document the hash-to-file mapping.
4. Record tool versions and execution timestamps.
5. Store decrypted files securely.
6. Redact confidential patient information from evidence.

---

# 3. Risk Assessment Matrix

| Finding | Confidentiality Impact | Integrity Impact | Availability Impact | Overall Severity |
|---|---|---|---|---|
| F-01 | Critical | Medium | Low | Critical |
| F-02 | Medium | Low | Low | High |
| F-03 | Critical | Medium | Low | Critical |
| F-04 | High | Low | Low | High |
| F-05 | Evidence limitation | Not assessed | Not assessed | Validation Required |

*The CIA impact ratings are qualitative assessments based on the supplied evidence, not measured production impacts.*

# 4. Remediation Priority

| Priority | Finding | Required Action |
|---|---|---|
| P1 | F-01 | Secure patient authentication and report authorisation. |
| P1 | F-03 | Remove and protect exposed database backups. |
| P1 | F-02 | Disable directory indexing. |
| P2 | F-04 | Restrict access to shareholder information. |
| P2 | F-05 | Complete and preserve password-recovery evidence. |

# 5. Final Assessment

The supplied evidence indicates significant weaknesses in the target application's information-exposure controls.

The most serious findings involve patient-report access and the exposure of an internal HR database backup containing employee information.

Directory listing and shareholder information exposure further increase the confidentiality risk.

The organisation should prioritise containment, access-control improvements, backup protection, and security monitoring.

The password-recovery milestone requires additional evidence before it can be considered conclusively demonstrated.

**Final Overall Risk Rating: CRITICAL**

---

**Project:** Networkwalks Week 04  
**Project ID:** W4-PM-FINAL  
**Assessment Type:** Black-Box Penetration Testing  
**Batch:** B084  

**END OF FINDINGS REPORT**