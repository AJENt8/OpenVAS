# 🟢 OpenVAS Vulnerability Scanning

> **Summary:Installed, configured, and ran OpenVAS scans against a Tryhackme vulnerable lab system. Analyzed results, prioritized risks, and documented remediation steps.

---

## 🎯 Objective
Learn how to deploy and operate the **OpenVAS vulnerability scanner** to detect system weaknesses and generate actionable reports.

---

## 🛠️ Environment
- Platform: TryHackMe — *OpenVAS* room  
- Tool: **Greenbone Vulnerability Management (OpenVAS)**  
- Focus Areas:  
  - Installation & setup  
  - Target configuration  
  - Scan execution & analysis  
  - Reporting & remediation  

---

## 🚀 Workflow

### 1) Setup
- Installed and started the OpenVAS scanner  
- Accessed the web interface via Greenbone Security Assistant  
- Updated vulnerability feed before scanning  

### 2) Scan Configuration
- Created a new target using the provided lab machine IP  
- Configured a **Full and Fast scan**  
- Tuned scan settings for efficiency  

### 3) Scan Execution
- Launched scan from dashboard  
- Monitored progress in real time  
- Collected results once complete  

### 4) Results Analysis
- Reviewed vulnerabilities sorted by severity (Critical, High, Medium, Low)  
- Examined plugin output, CVE references, and associated CVSS scores  
- Identified outdated services and weak configurations  
- Compared results conceptually with Nessus to understand coverage differences  

### 5) Reporting & Remediation
- Exported results to PDF/CSV  
- Drafted remediation steps:  
  - Apply patches for outdated services  
  - Disable insecure protocols  
  - Enforce stronger configurations where recommended  

---

## ✅ Outcome
- Successfully configured and ran OpenVAS scans on a vulnerable target  
- Analyzed findings with CVE context and mapped remediation priorities  
- Demonstrated ability to operate an open-source alternative to Nessus  

---

## 🧩 Skills Demonstrated
- Vulnerability scanning with **OpenVAS**  
- Configuring targets and scan policies  
- CVE/Plugin analysis and remediation planning  
- Comparing results across scanners (OpenVAS vs Nessus)  
- Producing actionable vulnerability reports  

---

## 🗒️ Portfolio Note
*On 2025-09-07, I completed the TryHackMe OpenVAS room. I installed and configured the scanner, executed a Full and Fast scan against a lab target, and documented critical vulnerabilities with remediation steps. This project demonstrates my ability to use the open-source (OpenVAS) scanner for vulnerability management workflows.*
