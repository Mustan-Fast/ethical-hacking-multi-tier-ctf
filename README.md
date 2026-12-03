# Ethical Hacking – Multi-Tier Penetration Testing CTF

## Project Overview

A hands-on ethical hacking and penetration testing project conducted in a controlled, intentionally vulnerable CTF environment.

The objective was to identify, analyze, and exploit security vulnerabilities across multiple network tiers while documenting the attack paths, security weaknesses, and recommended remediation strategies.

## Objectives

- Perform network reconnaissance and service enumeration.
- Identify vulnerable services and security misconfigurations.
- Demonstrate controlled exploitation of identified vulnerabilities.
- Investigate authentication and authorization weaknesses.
- Understand lateral movement across segmented network environments.
- Document findings and recommend appropriate security controls.

## Tools & Technologies

- Kali Linux
- Nmap
- SSH
- FTP
- Docker API
- cURL
- SQLite
- Apache Tomcat
- Grafana
- Linux command-line utilities

## Key Vulnerabilities Identified

1. Apache Tomcat – Remote Code Execution (RCE)
2. Anonymous FTP Access
3. Unauthenticated Docker Remote API Exposure
4. Insecure Direct Object Reference (IDOR) / SQL Console Exposure
5. Grafana Path Traversal – CVE-2021-43798
6. Weak Authentication and Credential Reuse
7. Sensitive Information Exposure through Docker Environment Variables

## Key Learning Outcomes

- Practical penetration-testing methodology.
- Network and service enumeration.
- Linux privilege and system enumeration.
- Web application security assessment.
- Docker security misconfiguration analysis.
- Lateral movement and attack-chain analysis.
- Vulnerability remediation and security hardening.

## Results

Successfully completed all 7 CTF objectives across three network tiers: DMZ, Corporate, and Restricted.

## Documentation

The complete penetration-testing report, including technical findings, screenshots, exploitation evidence, and remediation recommendations, is available in the `report/` directory.

**Disclaimer:** This project was conducted exclusively in an authorized, intentionally vulnerable lab environment for educational purposes. No production systems were targeted.
