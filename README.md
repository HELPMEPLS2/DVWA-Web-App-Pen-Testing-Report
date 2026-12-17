# DVWA-Web-App-Pen-Testing-Report

## DVWA Web Application Security Lab & Traffic Analysis

A group lab report (`CSCI369`) conducted in an isolated VirtualBox lab environment (Kali Linux and Metasploitable 2 running DVWA), focusing on web request/response inspection via Burp Suite alongside vulnerability analysis and remediation[cite: 7].

## My Contribution
- **Burp Suite Interception:** Captured and inspected HTTP requests, parameters, and session behavior in Burp Suite during lab testing[cite: 7].

## Lab Overview & Key Takeaways
- **Isolated Lab Scope:** Tested against a deliberately vulnerable DVWA environment on a private lab network for educational purposes[cite: 7].
- **Vulnerabilities Reviewed:** SQL injection, brute-force login attempts, unrestricted file upload, and Cross-Site Request Forgery (CSRF)[cite: 7].
- **Defensive Mitigations:**
  - **SQL Injection:** Parameterized queries / prepared statements and strict input validation[cite: 7]
  - **Brute Force:** Account lockouts, rate limiting, CAPTCHA challenges, strong password policies, and MFA[cite: 7]
  - **CSRF:** Unpredictable anti-CSRF tokens on state-changing requests, `SameSite` cookie attributes, and re-authentication for sensitive actions[cite: 7]
  - **File Upload:** Strict file-type/extension allowlisting, storing uploads outside the web root, and secure coding practices[cite: 7]

## Notes
- Prepared as part of a team lab assignment (`CSCI369`); student IDs and identifying details are removed for public sharing[cite: 7].
