# 🛡️ Mediroza General Hospital — Black-Box Penetration Test Case Study

![Cybersecurity assessment banner](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1400&q=80)

**Educational Cybersecurity Project | NetworkWalks Week 4**

This repository documents a black-box penetration-testing engagement conducted in an authorized training environment as part of the NetworkWalks Cybersecurity Program.

## 📋 Project Overview

| Item | Details |
|---|---|
| Client | Mediroza General Hospital |
| Assessment type | Black-box penetration test |
| Duration | 5 days |
| Objective | Assess the security posture of the target web application |
| Methodology | Reconnaissance → Exploitation → Analysis → Reporting |

## 🎯 Executive Summary

A security assessment was conducted on Mediroza General Hospital's web infrastructure to identify vulnerabilities that could allow unauthorized access to sensitive information.

The assessment identified several critical security weaknesses that, in combination, could enable an attacker to access restricted resources and confidential organizational data.

### Key Findings

- Username enumeration
- SQL injection authentication bypass
- Weak PDF password protection
- Information leakage through metadata
- Exposed backup files
- Sensitive data exposure

**Overall risk rating: CRITICAL**

## 🔍 Methodology

The assessment followed the standard penetration-testing lifecycle:

1. Reconnaissance
2. Enumeration
3. Vulnerability discovery
4. Exploitation
5. Impact analysis
6. Reporting

## 📌 Findings

### 1. Username Enumeration

**Description:** The login portal returned different responses depending on whether a username existed.

**Evidence:** The application distinguished between “Username not found” and “Incorrect password.”

**Impact:** An attacker could identify valid accounts before attempting further attacks.

**Severity:** 🟠 Medium

**Recommendation:** Use a generic authentication error message, such as “Invalid username or password.”

### 2. SQL Injection

**Description:** Improper input handling allowed database queries to be manipulated.

**Evidence:** The application returned a MySQL syntax error when malformed input was supplied.

**Impact:** Authentication controls could be bypassed, allowing unauthorized access.

**Severity:** 🔴 Critical

**Recommendations:**

- Use prepared statements and parameterized queries.
- Validate input using appropriate server-side rules.
- Disable detailed database error reporting in production.

### 3. Insecure Access to Confidential Documents

**Description:** Protected PDF reports became accessible after successful authentication bypass.

**Impact:** Sensitive documents relied solely on weak password protection.

**Severity:** 🔴 High

**Recommendations:**

- Implement proper authorization controls and document-level access checks.
- Store sensitive files outside web-accessible directories.

### 4. Weak Password Protection

**Description:** Multiple PDF files used weak and predictable passwords.

**Impact:** Passwords were vulnerable to dictionary-based attacks.

**Severity:** 🔴 High

**Recommendations:**

- Enforce strong password policies.
- Use randomly generated document passwords.
- Implement document-access auditing.

### 5. Metadata Information Disclosure

**Description:** Sensitive operational information was discovered in document metadata.

**Example:** `Author: j.malik`; `Comments: Internal migration notes`.

**Impact:** Metadata provided intelligence that assisted further reconnaissance.

**Severity:** 🟠 Medium

**Recommendation:** Remove sensitive metadata before publishing documents. For example, use a metadata-removal workflow such as `exiftool -all= file.pdf` on an authorized copy, then verify the resulting file before publication.

### 6. Exposed Backup Directory

**Description:** Legacy content and backup resources were publicly accessible.

**Impact:** Directory listing exposed sensitive files that should not have been publicly available.

**Severity:** 🔴 Critical

**Recommendations:**

- Disable directory browsing.
- Remove obsolete content.
- Store backups outside public web directories and restrict access.

### 7. Sensitive Data Exposure

**Description:** Legacy backup data contained sensitive organizational information.

**Impact:** Internal business records could be disclosed without authorization.

**Severity:** 🔴 Critical

**Recommendations:**

- Encrypt backups.
- Implement and regularly review access controls.
- Conduct regular asset reviews.
- Secure archived data.

## 📊 Vulnerability Summary

| Vulnerability | Risk |
|---|---|
| Username enumeration | Medium |
| SQL injection | Critical |
| Weak PDF passwords | High |
| Metadata disclosure | Medium |
| Backup exposure | Critical |
| Sensitive data exposure | Critical |

## 📈 Risk Matrix

| Severity | Description |
|---|---|
| Critical | Immediate compromise of sensitive assets |
| High | Significant impact on confidentiality and integrity |
| Medium | Limited impact requiring additional attack steps |
| Low | Minor security weakness |

## 🛠 Tools Used

- Burp Suite
- Browser DevTools
- cURL
- exiftool
- qpdf
- ChatGPT (data analysis and reporting)

## ✅ Lessons Learned

- Reconnaissance often reveals overlooked attack surfaces.
- Small vulnerabilities can be chained into major compromises.
- Metadata should be treated as sensitive information.
- Backup management is a critical security responsibility.
- Secure coding practices significantly reduce attack opportunities.

## 🛡 Recommendations

### Immediate Actions

- Fix SQL injection vulnerabilities.
- Remove exposed backup resources.
- Disable directory listing.

### Short-Term Actions

- Implement secure authentication controls.
- Remove sensitive metadata from published documents.
- Enforce strong password policies.

### Long-Term Actions

- Conduct regular penetration tests.
- Implement secure SDLC practices.
- Perform periodic security reviews.

## 📂 Repository Structure

```text
mediroza-hospital-pentest/
├── README.md
├── screenshots/
│   ├── overview.png
│   ├── risk-matrix.png
│   ├── findings-summary.png
│   └── methodology.png
├── report/
│   └── Final_Pentest_Report.pdf
└── assets/
    └── banner.png
```

## ⚠️ Disclaimer

This project was conducted within an authorized educational environment as part of the NetworkWalks cybersecurity training program. The content is shared for educational and portfolio purposes only. Testing must never be carried out against systems without explicit written authorization from the owner.

**Author:** Your Name  
**Role:** Cybersecurity Analyst / Penetration Testing Student  
**Program:** NetworkWalks Cybersecurity Training  
**Year:** 2026
