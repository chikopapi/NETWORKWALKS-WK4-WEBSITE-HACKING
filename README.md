# NETWORKWALKS-WK4-WEBSITE-HACKING
WEBSITE HACKING 
# 🛡️ Web Application Penetration Testing Assessment — Mediroza General Hospital (Week 4)

![Penetration Testing](https://img.shields.io/badge/Focus-Web%20App%20Penetration%20Testing-crimson?style=for-the-badge)
![Program](https://img.shields.io/badge/Program-Networkwalks%20Cybersecurity-0A66C2?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2EA043?style=for-the-badge)
![Methodology](https://img.shields.io/badge/Standard-OWASP%20Top%2010-orange?style=for-the-badge)

> **"A single low-risk misconfiguration rarely breaks an organization—chaining four of them together compromises the entire database."**

---

## 🎯 Executive Summary
This repository documents my **Week 4 end-to-end Vulnerability Assessment and Penetration Testing (VAPT)** lab completed with **Networkwalks**[span_0](start_span)[span_0](end_span). Conducted against an authorized, simulated healthcare infrastructure (**Mediroza General Hospital** — `medirozahospital.com`)[span_1](start_span)[span_1](end_span), this engagement demonstrates how seemingly minor oversights across reconnaissance, authentication, cryptography, and file metadata can be chained into a **full-scale breach of sensitive patient, staff, and shareholder records**[span_2](start_span)[span_2](end_span).

⚠️ **Ethical & Legal Disclaimer:** *All testing activities, exploits, and techniques documented in this repository were executed strictly within an isolated, authorized lab environment provided by Networkwalks for educational and defensive security purposes[span_3](start_span)[span_3](end_span).*

---

## 🔗 The Full Attack Chain: From `robots.txt` to Full Database Compromise

```text
[robots.txt Recon] ──▶ [Username Enum & SQLi] ──▶ [PDF Hash Cracking] ──▶ [Metadata Forensics] ──▶ [Open /old/ Backup]
  (/patient, /old)         (admin' -- Bypass)       (Weak Passwords)       (exiftool IT Note)      (Plain-Text SQL Dump)
🔍 Detailed Technical Breakdown
​Phase 1: Reconnaissance & Authentication Bypass
​Unindexed Path Discovery: Analyzed robots.txt to map out hidden application endpoints (/patient/, /staff/, /old/), revealing legacy and administrative attack surfaces not meant for public indexing.  
​Username Enumeration: Probed the authentication portal and identified verbose, inconsistent error responses that confirmed valid administrative usernames (admin).  
​SQL Injection (SQLi) Auth Bypass: Exploited unsanitized login input fields using classic boolean/comment SQL injection payloads (admin' --), bypassing authentication entirely and gaining unauthorized administrative portal access.  
​Phase 2: Cryptographic Weakness Analysis & Credential Cracking
​Sensitive File Retrieval & Hash Extraction: Located and downloaded encrypted patient pathology reports from the internal portal, then extracted their underlying cryptographic password hashes.  
​Dictionary & Wordlist Attacks: Executed targeted wordlist attacks against the extracted hashes, rapidly recovering weak, predictable passwords (123456, password, !@#$%^&) due to a lack of password complexity enforcement.  
​Phase 3: Deep Reconnaissance & Critical Data Exposure
​Decryption & Metadata Forensics: Unlocked the patient PDF files using qpdf and inspected embedded document properties with exiftool. Deep metadata analysis uncovered a forgotten internal IT comment pointing directly to the /old/ directory.  
​Open Directory Listing & Database Dump: Navigated to /old/, where misconfigured web server permissions exposed an open directory index. Retrieved an unencrypted, plain-text SQL database backup (mediroza_db_backup_2019.sql) containing:  
​Confidential staff salary schedules  
​Patient & employee Personally Identifiable Information (PII)  
​Corporate shareholder records  
​Phase 4: VAPT Reporting & Defensive Remediation
​Compiled a comprehensive Vulnerability Assessment & Penetration Testing Report covering 7 distinct security findings categorized across Critical, High, and Medium severity ratings, complete with proof-of-concept steps and actionable remediation guidance:
Risk AreaVulnerability IdentifiedRecommended Defensive Fix
InjectionSQL Injection on Login FormImplement parameterized queries (prepared statements) and strict input validation.
AuthenticationVerbose Login Error MessagesEnforce generic, uniform authentication errors (e.g., "Invalid credentials").
CryptographyWeak Document PasswordsMandate strong password policies, multi-factor authentication (MFA), and modern KDFs.
Information LeakSensitive Internal PDF MetadataImplement automated metadata sanitization (exiftool / stripping pipelines) before publishing.
MisconfigurationOpen Directory Listing & Exposed BackupsDisable directory indexing (Options -Indexes) and purge legacy .sql backups from web roots.
🛠️ Arsenal & Tools Used
CategoryTools & Techniques
Web Reconnaissancerobots.txt inspection, Manual Directory Enumeration, Browser DevTools
Web ExploitationManual SQL Injection (admin' --), Authentication Logic Testing
Password CrackingHash Extraction Utilities, Wordlist / Dictionary Attacks
Document & Metadata Forensicsqpdf (PDF Decryption), exiftool (Metadata Inspection)
ReportingExecutive & Technical VAPT Risk Matrix & Remediation Documentation
💡 Key Takeaways
​Defense-in-Depth Matters: Relying on obscurity (robots.txt) or weak document passwords fails the moment an attacker chains multiple minor flaws together.  
​Metadata is an Attack Surface: Internal comments left inside PDFs and office documents frequently leak infrastructure paths and operational secrets.  
​Clean Up Legacy Assets: Unmaintained /old/ folders and plain-text .sql backups remain one of the fastest routes to catastrophic data breaches.  
​🙌 Acknowledgments
​A huge thank you to Networkwalks and Waqas Karim (CCIE) for designing such a realistic, hands-on VAPT engagement and providing continuous guidance throughout Week 4.  
​🏷️ Tags
​#CyberSecurity #PenetrationTesting #EthicalHacking #VAPT #WebSecurity #InfoSec #SQLInjection #AppSec #KaliLinux #Networkwalks  
