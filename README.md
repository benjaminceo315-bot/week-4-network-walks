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

screenshots/patient-portal.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-01%20102525.png)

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

screenshots/directory-listing.png![image alt](https://github.com/benjaminceo315-bot/week-4-network-walks/blob/1980f239a8c804a58eddb45c9180ed7295ed8d04/Screenshot%202026-12-02%20141030.png
)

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

# MEDIROZA GENERAL HOSPITAL

## Table 1: Salaries of All Employees

| No. | Employee Name | Job Title | Department | Monthly Salary (ZAR) |
|---|---|---|---|---:|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | 152000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | 160000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74000 |
| 7 | Michael Roberts | HR Director | Human Resources | 96000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | 32000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | 58000 |
| 10 | Thabo Molefe | Network Engineer | IT | 46000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | 33000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | 35000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | 42000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | 61000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | 26000 |
| 17 | Themba Nkosi | Radiographer | Radiology | 44000 |
| 18 | Palesa Radebe | Radiographer | Radiology | 43000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | 41000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | 35000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | 118000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | 48000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | 135000 |
| 25 | David Smith | Facilities Manager | Operations | 52000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | 29000 |
| 27 | James Wilson | Security Supervisor | Operations | 27000 |
| 28 | Linda Fourie | Receptionist | Front Office | 19000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | 38000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | 21000 |

## Table 2: Shareholder Details

| No. | Shareholder Name | Shareholding (%) | Shares Held | Share Class |
|---|---|---:|---:|---|
| 1 | Dr. Rajesh Naidoo | 18% | 180000 | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15% | 150000 | Ordinary |
| 3 | Dr. Johan van der Merwe | 12% | 120000 | Ordinary |
| 4 | Reddy Family Trust | 11% | 110000 | Ordinary |
| 5 | Thabo Molefe | 10% | 100000 | Ordinary |
| 6 | Sarah Botha | 9% | 90000 | Ordinary |
| 7 | Dr. Ahmed Kara | 8% | 80000 | Preferential |
| 8 | Naledi Zulu | 7% | 70000 | Ordinary |
| 9 | Michael Roberts | 6% | 60000 | Ordinary |
| 10 | Dr. Vikram Chetty | 4% | 40000 | Preferential |
| | **TOTAL** | **100%** | **1000000** | |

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

## Disclaimer

This project was conducted in an authorized educational environment. The content is shared for learning and portfolio purposes only.


For a polished GitHub repository, create this structure:



This layout looks professional on GitHub and is commonly used in cybersecurity portfolios.
