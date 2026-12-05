If you're putting this on GitHub, use a README.md file. Replace the screenshot paths with your actual images inside a /screenshots folder.

# Mediroza General Hospital Penetration Testing Project

> ⚠️ Educational Lab Environment Only
>
> This project was completed in an authorized training environment provided by Networkwalks. All testing activities were conducted against an approved lab target. Do not attempt these techniques against systems without explicit written permission.

---

## Project Overview

| Item | Details |
|--------|--------|
| Client | Mediroza General Hospital |
| Assessment Type | Black-Box Penetration Test |
| Environment | Authorized Training Lab |
| Duration | 5 Days |
| Tester | Your Name |
| Target | https://medirozahospital.com |

---

# Executive Summary

This penetration testing assessment was conducted against the Mediroza General Hospital web application using a black-box methodology.

The engagement identified multiple critical vulnerabilities affecting authentication, access control, sensitive document security, metadata exposure, and backup management.

By chaining several weaknesses together, it was possible to demonstrate unauthorized access to confidential resources and sensitive organizational information.

---

# Scope

### In Scope

- Web Application Testing
- Authentication Assessment
- Document Security Review
- Information Disclosure Testing
- Vulnerability Validation

### Out of Scope

- Denial of Service (DoS)
- Social Engineering
- Third-Party Systems

---

# Methodology

The assessment followed the following phases:

1. Reconnaissance
2. Enumeration
3. Vulnerability Identification
4. Exploitation
5. Post-Exploitation Analysis
6. Reporting

---

# Tools Used

- Browser Developer Tools
- curl
- wget
- qpdf
- exiftool
- Password Cracker
- Hash Calculator
- ChatGPT (Data Analysis)

---

# Milestone 1 – Initial Access

## Finding 1: Username Enumeration

### Description

The application disclosed whether a username existed through different authentication error messages.

### Evidence

#### Invalid Username Response

screenshots/username-not-found.png ![image alt](

```text
Username: bob
Password: test123

Response:
Username not found
```

#### Valid Username Response

screenshots/incorrect-password.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/512e309b0bbfad0dea318c6ffdac2065c0711da3/Screenshot%202026-12-01%20095030.png)


```text
Username: admin
Password: test123

Response:
Incorrect password
```

### Risk

**Medium**

---

## Finding 2: SQL Injection Authentication Weakness

### Description

The login functionality displayed SQL-related errors when unexpected input was submitted, indicating insecure handling of user-supplied data.

### Evidence

#### Database Error

screenshots/sql-error.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/512e309b0bbfad0dea318c6ffdac2065c0711da3/Screenshot%202026-12-01%20095030.png)


### Risk

**Critical**

---

## Finding 3: Access to Patient Reports

### Description

Following successful authentication bypass within the lab environment, patient reports became accessible.

### Evidence

#### Patient Portal

screenshots/patient-portal.png![image alt](

Retrieved Files:

- patient_report_1.pdf
- patient_report_2.pdf
- patient_report_3.pdf

### Risk

**High**

---

# Milestone 2 – Document Security Assessment

## Finding 4: Weak PDF Password Protection

### Description

The protected PDF files used weak passwords vulnerable to dictionary-based recovery.

### Evidence

#### Password Recovery

screenshots/password-cracking.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-01%20111303.png)

 ![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-01%20111303.png
)

![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-01%20113322.png)![image alt]()

![image alt]()

| File | Password |
|--------|--------|
| patient_report_1.pdf | 123456 |
| patient_report_2.pdf | password |
| patient_report_3.pdf | !@#$%^& |

### Risk

**High**

---

## Finding 5: PDF Decryption

### Evidence

#### Successful File Access

screenshots/pdf-open.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-01%20111031.png
)

![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-01%20111303.png)


[image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-01%20111303.png)


![image alt]()
### Risk

**High**

---

# Milestone 3 – Data Exposure Discovery

## Finding 6: Metadata Information Disclosure

### Description

Metadata contained operational notes that revealed information about server file locations.

### Evidence

#### Metadata Analysis

screenshots/exiftool-output.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-02%20140213.png)

```text
Author: j.malik

Comments:
DB backup moved to /old before site migration
```

### Risk

**Medium**

---

## Finding 7: Directory Listing Enabled

### Description

A backup directory was publicly accessible and allowed browsing of files.

### Evidence

#### Directory Listing

screenshots/directory-listing.png![image alt](

```text
/old/
```

Visible File:

```text
mediroza_db_backup_2019.sql
```

### Risk

**Critical**

---

## Finding 8: Exposed Database Backup

### Description

A database backup contained sensitive business and employee information.

### Evidence

#### Backup File

screenshots/database-backup.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-02%20141030.png)

### Risk

**Critical**

---


# Vulnerability Summary

| ID | Vulnerability | Risk |
|----|----|----|
| 1 | Username Enumeration | Medium |
| 2 | Authentication Input Handling Weakness | Critical |
| 3 | Sensitive PDF Exposure | High |
| 4 | Weak PDF Passwords | High |
| 5 | Metadata Disclosure | Medium |
| 6 | Directory Listing Enabled | Critical |
| 7 | Exposed Database Backup | Critical |

---

# Recommendations

## Username Enumeration

- Use generic authentication error messages.
- Avoid disclosing valid usernames.

## Authentication Controls

- Implement parameterized queries.
- Validate and sanitize user input.
- Deploy a Web Application Firewall (WAF).

## PDF Security

- Store confidential files outside the web root.
- Use strong unique passwords.
- Implement access-control checks.

## Metadata Management

- Remove unnecessary metadata before publication.
- Implement document sanitization procedures.

## Directory Listing

- Disable directory browsing.
- Restrict public folder access.

## Backup Security

- Remove backups from public directories.
- Encrypt backup files.
- Store backups in secured locations.

---

# Conclusion

This assessment demonstrated how multiple weaknesses could be combined within an authorized testing environment to expose sensitive information.

The most severe risks identified involved authentication weaknesses and publicly accessible backup files. Immediate remediation of critical findings is recommended.

---

# Screenshots Checklist

- [ ] Username Enumeration
- [ ] Different Login Errors
- [ ] SQL Error Message
- [ ] Portal Access
- [ ] Retrieved PDFs
- [ ] Password Recovery Results
- [ ] PDF Decryption
- [ ] Metadata Analysis
- [ ] Directory Listing
- [ ] Database Backup
- [ ] Staff Data Exposure
- [ ] Shareholder Data Exposure
- [ ] Attack Chain Diagram
- [ ] Findings Summary

---

## Disclaimer

This project was conducted in an authorized educational environment. The content is shared for learning and portfolio purposes only.


For a polished GitHub repository, create this structure:




This layout looks professional on GitHub and is commonly used in cybersecurity portfolios.
