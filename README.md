# Ethical Hacking Projects

# Ethical Hacking Penetration Testing Lab Report

> **Disclaimer:** This assessment was conducted in a controlled university lab environment. All credentials, tokens, target hostnames, user data, and flags have been redacted for publication. The material is shared for educational and portfolio purposes only.

## Overview
This project documents a manual penetration test against a simulated banking web application to identify, exploit, and remediate critical security vulnerabilities. The objective was to uncover weaknesses, assess their business and technical impact, and provide prioritised remediation guidance aligned with OWASP Top 10 and industry best practices.

## Scope & Environment
- **Target:** Controlled university lab web application (banking simulation)
- **Environment:** Debian (64-bit) on Oracle VirtualBox / Kali Linux
- **Testing Period:** 15 October – 21 October
- **Methodology:** Reconnaissance, scanning, manual exploitation, post-exploitation, and reporting
- **Vulnerabilities Targeted:** SQL Injection, Weak Passwords, Insecure File Uploads, IDOR, JWT Token Manipulation

## Tools Used
- **Burp Suite (Proxy, Repeater):** HTTP interception, payload manipulation, and manual testing
- **Hashcat:** Offline cracking of bcrypt password hashes and JWT tokens (hybrid and brute-force modes)
- **Kali Linux:** Host environment and testing utilities

## Key Findings & Risk Ratings

| **Vulnerability** | **Impact** | **Risk Rating** |
| :---          | :---   | :---        |
| **SQL Injection** | Unauthorised database access and sensitive data extraction | Critical |
| **Weak Passwords** | Account takeover via offline hash cracking | High |
| **Insecure File Uploads** | Arbitrary file upload leading to Remote Code Execution (RCE) | Critical |
| **IDOR (Insecure Direct Object Reference)** | Unauthorised access to other users' accounts and data | High |
| **JWT Token Manipulation** | Authentication bypass and unauthorised account access | High |

## Exploitation Summary (Redacted)

1. **SQL Injection**
   - Identified vulnerable input fields and used Burp Suite Repeater to execute `UNION`-based SQL injection payloads against `information_schema`.
   - Retrieved database table names, column structures, and user credential records (hashes and user metadata redacted).
   - **Cause:** Inadequate input validation.
   - **Recommendation:** Implement parameterised queries and ORM frameworks.

2. **Weak Password Practices**
   - Extracted bcrypt password hashes from the database and loaded them into Hashcat.
   - Used hybrid dictionary + mask attacks to crack weak user passwords (credentials redacted).
   - **Cause:** Lack of password complexity enforcement.
   - **Recommendation:** Enforce strong password policies and enable Two-Factor Authentication (2FA).

3. **Insecure File Uploads**
   - Identified an unvalidated file upload mechanism.
   - Uploaded a PHP reverse shell payload, resulting in Remote Code Execution (RCE) on the server.
   - **Cause:** Inadequate file type validation and executable directory permissions.
   - **Recommendation:** Strictly validate file types, restrict executable uploads, and store uploaded files outside web-accessible/executable directories.

4. **IDOR (Insecure Direct Object Reference)**
   - Intercepted URL parameters referencing user profiles and manipulated object identifiers to access other accounts.
   - Discovered backup files and a wordlist in exposed directories (contents redacted).
   - **Cause:** Missing object-level authorization checks and exposed directory listing.
   - **Recommendation:** Enforce strict authorization checks on every request and use unpredictable indirect references (random tokens).

5. **JWT Token Manipulation**
   - Captured a JSON Web Token (JWT) and used Hashcat to brute-force the weak signing secret (secret and tokens redacted).
   - Forged modified tokens to bypass authentication and access other user accounts.
   - **Cause:** Weak JWT signing secret and insufficient token validation.
   - **Recommendation:** Use strong, high-entropy signing keys, validate token integrity and expiration, and implement token rotation/revocation policies.

## Risk Matrix & Reporting
- Findings were evaluated using a standard **Impact vs. Likelihood** risk matrix.
- The complete report includes an executive summary, detailed replication steps, risk analysis, remediation recommendations, and a clean-up record of all actions taken in the lab.

## Key Takeaways
- Manual testing combined with targeted offline cracking (Hashcat) exposed both application-layer and authentication weaknesses.
- Secure coding practices (parameterised queries, output validation), strict access controls, and strong cryptographic secrets are essential to prevent exploitation.

---
*Author: Namrata | Master of Cyber Security, RMIT University*