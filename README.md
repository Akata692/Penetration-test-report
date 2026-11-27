# Mediroza Security Assessment – Penetration Testing Portfolio

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Web Security](https://img.shields.io/badge/Web_Security-Assessment-blue?style=for-the-badge)
![Database Security](https://img.shields.io/badge/Database-Security-orange?style=for-the-badge)
![PDF Security](https://img.shields.io/badge/PDF-Password_Assessment-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portfolio_Documentation-lightgrey?style=for-the-badge)

## Project Overview

This repository documents an evidence-based security assessment exercise involving:

- Review of a web-accessible SQL database backup.
- Identification of sensitive staff and shareholder information in the SQL dump.
- Dictionary-based password-strength testing against three PDF documents.
- Review of confidential pathology/laboratory reports after password recovery.
- Risk analysis and remediation recommendations.

**Primary concern:** The evidence show a database backup request returning HTTP `200 OK` and a successful download. The SQL excerpts contain sensitive staff and shareholder data. The screenshots also show successful dictionary-based password recovery for three PDF files, followed by access to confidential-looking medical reports.

> **Responsible disclosure and privacy:** This is a portfolio write-up based on evidence obtained. The screenshots appear to depict mediroza hospital domain. Do not repeat testing against a real system without explicit written authorization. Original screenshots are deliberately excluded because they contain sensitive-looking personal and medical information.

## Assessment Objectives

1. Identify externally exposed files and information disclosure risks.
2. Review the information categories contained in the database backup.
3. Assess PDF password strength based on the displayed dictionary-attack results.
4. Evaluate confidentiality impact and recommend practical remediation.

## Environment and Evidence

| Item                | Evidence-based observation                            |
| ------------------- | ----------------------------------------------------- |
| Testing environment | Kali Linux running in Oracle VirtualBox               |
| Web target          | Domain displayed in supplied screenshots              |
| Exposed file        | SQL backup under an `/old/` directory                 |
| HTTP result         | Screenshot displays `200 OK`                          |
| Backup size         | Approximately 6.2 KB in terminal output               |
| Database content    | Staff and shareholder tables                          |
| PDF assessment      | Three successful dictionary-based password recoveries |
| Document type       | Confidential pathology/laboratory reports             |

## Key Findings

| ID   | Finding                                                 | Severity |
| ---- | ------------------------------------------------------- | -------- |
| F-01 | Publicly accessible database backup                     | Critical |
| F-02 | Sensitive staff and shareholder information in backup   | High     |
| F-03 | Weak PDF passwords recovered using dictionary attack    | High     |
| F-04 | Confidential medical information visible in opened PDFs | High     |

### F-01 – Publicly Accessible Database Backup

The terminal screenshot shows a request for a SQL backup file from a publicly addressable `/old/` path. The displayed response is `HTTP 200 OK`, and the file is shown as successfully downloaded.

**Risk:** An unauthenticated user may retrieve database content without application credentials.

**Remediation:** Move backups outside the web root, deny public access, audit web logs, rotate exposed secrets, and scan deployments for backup/export artefacts.

### F-02 – Sensitive Staff and Shareholder Data

The visible SQL excerpts show staff fields such as names, job titles, departments, email addresses, telephone numbers, national identification numbers, salary data and employment dates. A shareholder table includes names and ownership information.

**Risk:** Identity fraud, targeted phishing, impersonation, privacy harm and disclosure of commercially sensitive information.

**Remediation:** Apply least privilege, encryption, retention limits, secure backup storage and access auditing.

### F-03 – Weak PDF Passwords

The screenshots show three successful password-recovery results using a dictionary-based approach against PDF files. Recovered passwords are intentionally not published.

**Risk:** If a PDF or its hash is obtained, weak passwords may be guessed offline without triggering application login controls.

**Remediation:** Use unique randomly generated passphrases, managed document access, MFA, role-based permissions, and a secure portal for sensitive documents.

### F-04 – Confidential Medical Reports

The opened PDFs are labelled confidential pathology/laboratory reports and visibly contain patient identifiers and laboratory results.

**Risk:** Exposure of sensitive health information, privacy violations, fraud, extortion and reputational damage.

**Remediation:** Restrict reports to authorized users, encrypt documents, use authenticated portals, log access/downloads and review report-sharing workflows.

## Methodology

This write-up is based on visual evidence review, penetration test:

1. Reviewed terminal output for the backup request and HTTP response.
2. Reviewed visible SQL table structures and data categories.
3. Reviewed PDF password-recovery output.
4. Reviewed opened PDF report screenshots.
5. Mapped observations to confidentiality risks and remediation actions.

SQL injection, authentication bypass,no remote code execution, privilege escalation,no persistence, and no data modification is claimed.

## Recommendations – Priority Order

1. Remove the exposed database backup from public hosting immediately.
2. Preserve and review access logs to determine whether it was downloaded by unknown parties.
3. Identify and rotate any secrets or credentials contained in the backup.
4. Review all public directories for old backups, archives, exports and temporary files.
5. Move patient reports to an authenticated document portal with role-based access and audit logs.
6. Replace weak PDF password practices with strong unique passphrases and managed access controls.
7. Encrypt backups and sensitive documents at rest and in transit.
8. Conduct an authorized retest and record closure evidence.

## Skills Demonstrated

- Web information exposure review
- Database backup security assessment
- SQL dump inspection
- Password-strength assessment
- PDF document security review
- Risk classification and reporting
- Security remediation planning

## Disclaimer

This repository is for educational and portfolio documentation. Perform security testing only on systems you own or have explicit written permission to assess. Do not publish personal data, medical records, credentials, password hashes, or unredacted screenshots. Findings must be validated with the authorized asset owner before being represented as confirmed vulnerabilities.

# Author
Nicholas Gyemfi 

Cybersecurity Entusiast

LinkedIn: [https://www.linkedin.com/in/nic-gyim/](https://www.linkedin.com/in/nic-gyim/)
