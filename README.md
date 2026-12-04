# NetworkWalks Week 4 — Mediroza General Hospital Security Assessment

![Cybersecurity assessment](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1400&q=80)

**Educational cybersecurity project | NetworkWalks Cybersecurity Program | 2026**

This repository documents a black-box penetration-testing case study for an authorized training environment. The findings below are presented as educational assessment results and have not been independently verified here. Target addresses and operational details are intentionally omitted.

## Project overview

| Item | Details |
| --- | --- |
| Client | Mediroza General Hospital (training environment) |
| Assessment type | Black-box penetration test |
| Duration | 5 days |
| Objective | Assess the security posture of the training web application |
| Methodology | Reconnaissance → Enumeration → Vulnerability discovery → Impact analysis → Reporting |

## Executive summary

The assessment identified weaknesses that, in combination, could expose protected resources and sensitive information. The reported findings include username enumeration, SQL injection, weak document password protection, metadata disclosure, exposed legacy backups, and sensitive data exposure.

**Overall risk rating: Critical**

This summary describes the training engagement; it does not assert that any live production system is vulnerable.

## Methodology

The assessment followed a structured penetration-testing lifecycle:

1. Reconnaissance
2. Enumeration
3. Vulnerability discovery
4. Exploitation within the authorized training environment
5. Impact analysis
6. Reporting and remediation planning

## Findings

### 1. Username enumeration — Medium

**Description:** The login workflow reportedly returned different messages depending on whether an account existed.

**Impact:** An attacker could use the difference to identify valid usernames before attempting other attacks.

**Recommendation:** Return a consistent message, such as “Invalid username or password,” for failed authentication. Apply rate limits and monitor repeated failures.

### 2. SQL injection in authentication — Critical

**Description:** Malformed input reportedly caused database errors, indicating that user input could affect database queries.

**Impact:** Authentication controls and protected resources could be at risk.

**Recommendation:** Use parameterized queries or prepared statements, validate input, apply least-privilege database permissions, and avoid returning database error details to users.

### 3. Inadequate access controls for confidential documents — High

**Description:** The assessment reported that protected PDF reports became accessible after authentication controls were bypassed and that document protection relied heavily on PDF passwords.

**Impact:** Confidential reports could be disclosed to unauthorized users.

**Recommendation:** Enforce server-side authorization checks for every document request. Store files outside publicly served directories and use document passwords only as a supplementary safeguard—not as a replacement for access control.

### 4. Weak PDF passwords — High

**Description:** Some training documents reportedly used predictable passwords.

**Impact:** Predictable passwords may allow unauthorized access to protected documents.

**Recommendation:** Prefer authenticated, access-controlled document delivery. Where document passwords are necessary, use unique, randomly generated credentials and distribute them securely.

### 5. Metadata disclosure — Medium

**Description:** PDF metadata reportedly contained an author name and an internal migration note.

**Impact:** Document metadata can reveal operational or personal information that aids reconnaissance.

**Recommendation:** Review and remove unnecessary metadata before publishing documents, and include metadata checks in the release process.

### 6. Exposed backups and sensitive data — Critical

**Description:** Legacy backup resources were reportedly accessible through a publicly reachable directory.

**Impact:** Backups may contain sensitive organizational information and could lead to significant confidentiality impact.

**Recommendation:** Remove backups from public web roots, store them in access-controlled locations, disable directory listing, encrypt backups, and regularly review externally reachable assets.

## Vulnerability summary

| Finding | Risk |
| --- | --- |
| Username enumeration | Medium |
| SQL injection in authentication | Critical |
| Inadequate access controls for confidential documents | High |
| Weak PDF passwords | High |
| Metadata disclosure | Medium |
| Exposed backups and sensitive data | Critical |

## Remediation roadmap

### Immediate
- Correct SQL injection vulnerabilities using parameterized queries.
- Remove exposed backup resources and restrict access to archival data.
- Disable directory listing and review public web directories.

### Short term
- Standardize authentication failure messages and add abuse monitoring.
- Enforce server-side authorization checks for documents.
- Review document metadata and strengthen document-handling practices.

### Long term
- Incorporate secure development practices and security reviews into the development lifecycle.
- Conduct periodic authorized security assessments.
- Review backup, archival, and access-control practices regularly.

## Key lessons

- Reconnaissance can reveal overlooked attack surface.
- Multiple modest weaknesses can combine into a serious risk.
- Metadata and backups should be treated as potentially sensitive.
- Input handling and server-side authorization are essential security controls.

## Tools noted in the training report

Burp Suite, browser developer tools, cURL, ExifTool, qpdf, and ChatGPT for analysis and reporting.

## Disclaimer

This case study is for educational and portfolio purposes and describes an authorized training environment. No testing should be conducted against systems without explicit written permission from their owner. The findings are supplied as part of the case-study material and are not an independent verification of any live system.

**Author:** Your Name  
**Role:** Cybersecurity Analyst / Penetration Testing Student  
**Program:** NetworkWalks Cybersecurity Training
