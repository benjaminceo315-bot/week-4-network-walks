# Mediroza General Hospital — Security Assessment

**Educational lab project | NetworkWalks, Week 4**

> **Authorization and disclosure notice:** This case study describes work represented as having been completed in a designated, authorized training environment. It is for educational use only. Do not test any system without explicit written authorization. The target hostname, credentials, document passwords, backup paths, and sensitive record contents are intentionally omitted from this public report. Confirm authorization and redact any real personal, medical, employee, or financial information before publishing evidence.

## Executive summary

This black-box assessment evaluated the security posture of the Mediroza General Hospital training application. The reported findings include weaknesses in authentication responses and input handling, insufficient protection of patient reports, information disclosed through document metadata, and exposed legacy backup material.

The assessment narrative describes how these issues could be chained to reach confidential information. The most serious reported risks are the authentication bypass and exposure of backup data. Address critical issues first, then verify fixes with a controlled retest.

**Overall risk: Critical**

## Project information

| Item | Details |
|---|---|
| Project | Mediroza General Hospital security assessment |
| Assessment type | Black-box penetration test |
| Environment | Authorized NetworkWalks educational lab |
| Duration | 5 days |
| Tester | Your Name |
| Assessment date | Insert date |

## Scope and objectives

The assessment was limited to the designated lab target. Objectives were to identify exposed attack surfaces, assess access controls and document handling, investigate potential data exposure, and produce a remediation-focused report.

Denial-of-service testing, social engineering, and testing outside the authorized target were out of scope. The target address is withheld from this public copy.

## Methodology and tools

The assessment phases were reconnaissance, enumeration, vulnerability identification, authorized validation, impact analysis, and reporting.

Tools listed for the lab included browser developer tools, `curl`, `wget`, `qpdf`, `exiftool`, a hash calculator, a password-auditing tool, and ChatGPT for data analysis. Tool use was limited to the authorized training environment.

## Findings

### 1. Username enumeration — Medium

**Observation:** The login flow returned distinguishable responses for an unknown account and an existing account with an incorrect password.

**Impact:** This behavior can disclose valid account names and assist subsequent credential attacks.

**Recommendation:** Return a consistent, generic authentication error regardless of whether the username or password was incorrect. Apply rate limits and monitor repeated failed attempts.

### 2. SQL injection and authentication bypass — Critical

**Observation:** Testing reportedly triggered a database error through login input and demonstrated an authentication bypass, indicating unsafe query construction.

**Impact:** An attacker may bypass authentication or access and alter data beyond the intended authorization boundary.

**Recommendation:** Replace dynamically constructed queries with parameterized statements; validate input server-side; use a least-privileged database account; and suppress detailed database errors from user-facing responses. Review logs and retest the login flow after remediation.

### 3. Unauthorized access to patient reports — High

**Observation:** Patient PDF reports were accessible through the portal after access controls were bypassed.

**Impact:** Unauthorized disclosure of sensitive medical information can cause serious privacy, regulatory, and reputational harm.

**Recommendation:** Enforce server-side authorization on every document request, store sensitive files outside the public web root, and audit access. Encryption or a document password is not a substitute for authorization.

### 4. Weak PDF password protection — High

**Observation:** The reports reportedly used weak, guessable passwords.

**Impact:** Anyone obtaining the files may be able to access their contents using common password guesses.

**Recommendation:** Prefer access-controlled delivery over shared PDF passwords. Where encryption is required, use strong, unique secrets distributed through a separate secure channel, and define a rotation process.

### 5. PDF decryption and sensitive content exposure — High

**Observation:** After the reported password weakness was validated in the lab, the protected reports could be opened for analysis.

**Impact:** Document protection did not adequately prevent access to confidential content.

**Recommendation:** Treat this as a document access-control failure: restrict retrieval at the application layer, use strong encryption where appropriate, and ensure the underlying source documents are protected.

### 6. Sensitive metadata disclosure — Medium

**Observation:** PDF metadata reportedly exposed an author identifier and an internal migration note.

**Impact:** Document metadata can reveal staff identifiers, internal processes, or infrastructure details that assist reconnaissance.

**Recommendation:** Establish a document sanitization and review process before publication. Remove unnecessary metadata and verify the sanitized copy before release.

### 7. Publicly accessible legacy backup directory — Critical

**Observation:** A publicly browsable legacy location reportedly exposed a database backup.

**Impact:** Public access to backups can expose large volumes of information and may bypass application-level controls.

**Recommendation:** Remove backups from public web locations, disable directory browsing, restrict backup storage to authorized systems and users, and review web-server and access logs for prior exposure.

### 8. Sensitive information in database backup — Critical

**Observation:** The reported backup contained employee, salary, and shareholder records.

**Impact:** Exposure can create significant privacy, financial, legal, and business risks.

**Recommendation:** Treat exposed backups as a potential data incident: restrict access immediately, preserve relevant logs, assess exposure with the appropriate response team, rotate any affected secrets, encrypt backups at rest, and apply retention and access-control policies.

## Risk summary

| # | Finding | Severity |
|---:|---|---|
| 1 | Username enumeration | Medium |
| 2 | SQL injection and authentication bypass | Critical |
| 3 | Unauthorized access to patient reports | High |
| 4 | Weak PDF password protection | High |
| 5 | PDF decryption and sensitive content exposure | High |
| 6 | Sensitive metadata disclosure | Medium |
| 7 | Publicly accessible legacy backup directory | Critical |
| 8 | Sensitive information in database backup | Critical |

## High-level attack-chain summary

The lab narrative describes discovery of hidden application areas, identification of authentication weaknesses, access to protected reports, analysis of document metadata, and discovery of exposed backup material. This summary intentionally omits request details, payloads, sensitive paths, passwords, and data samples.

## Remediation priorities

1. **Immediate:** Remove public backup exposure, disable directory listings, and investigate whether any data was accessed.
2. **Immediate:** Fix the authentication injection flaw using parameterized queries and validate the fix in a controlled retest.
3. **High priority:** Enforce authorization on each report request and review access logs.
4. **High priority:** Replace weak document-password practices with application-level access controls and appropriate encryption.
5. **Follow-up:** Standardize authentication errors, sanitize document metadata, and establish backup and document-handling policies.
6. **Ongoing:** Conduct periodic security reviews and verify remediation through authorized testing.

## Evidence and screenshots

This repository includes screenshot files from the lab. Before linking or publishing them, review each image and permanently redact real names, patient details, credentials, passwords, tokens, hostnames, and any other sensitive values. Do not publish unredacted medical or financial records.

Suggested evidence captions:

1. Unknown-account login response
2. Existing-account login response
3. Generic database error evidence (redacted)
4. Authorized lab portal access (redacted)
5. Report listing (redacted)
6. Password-audit result (omit recovered secrets)
7. Document access confirmation (omit contents)
8. Sanitized metadata evidence
9. Backup exposure evidence (omit public path)
10. Backup contents summary (omit record-level data)
11. Staff-data evidence (fully redacted or synthetic)
12. Shareholder-data evidence (fully redacted or synthetic)
13. High-level attack-chain diagram
14. Final findings summary

## Conclusion

The reported issues demonstrate how authentication, document-protection, metadata, and backup-management weaknesses can compound. Remediating the critical authentication and backup findings should be the first priority, followed by authorization checks for sensitive reports and a review of possible exposure. A controlled retest should confirm that fixes are effective.

---

**Author:** Your Name  
**Program:** NetworkWalks Cybersecurity Training  
**Date:** Insert date
