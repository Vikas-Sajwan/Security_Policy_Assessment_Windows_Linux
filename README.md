# Security Policy Assessment on Linux and Windows

An Ethical Hacking mini-project focused on assessing the effectiveness of different security policy configurations across **Ubuntu Linux and Windows 10**. The project examines how progressively stronger security controls influence system security, performance, usability, and administrative complexity.

## Project Overview

The project involved implementing and evaluating three levels of security configurations:

- **Configuration A – Baseline:** Standard security settings with minimal additional restrictions.
- **Configuration B – Moderate:** Enhanced security controls designed to improve protection while maintaining usability.
- **Configuration C – Strict:** Advanced security restrictions aimed at achieving a higher level of system protection.

Each configuration was evaluated across three major security domains on both operating systems:

- **Password and Account Lockout Management**
- **Firewall Configuration and Network Security**
- **Access Control and Service Hardening**

Controlled attack simulations were performed using a Kali Linux virtual machine to assess the effectiveness of each configuration. Additionally, the Lynis security auditing tool was used to measure improvements in the Linux system's security posture.

## Tools and Technologies Used

| Purpose | Tools / Technologies |
|---|---|
| Brute-force Attack Simulation | Hydra |
| Network and Port Scanning | Nmap |
| Security Auditing | Lynis |
| Linux Password and Account Policies | PAM, pam_faillock, pam_pwquality |
| Linux Firewall Management | UFW |
| Linux Access Control | AppArmor |
| Windows Account Security Policies | Local Security Policy (secpol.msc) |
| Windows Firewall Management | Windows Defender Firewall |
| Security Event Monitoring | Windows Event Viewer |

## Laboratory Environment

The project was implemented in an isolated virtual lab environment consisting of:

- **Attacker Machine:** Kali Linux running in VMware.
- **Linux Target Machine:** Ubuntu Linux (`ubuntu-target`).
- **Windows Target Machine:** Windows 10.

This environment provided a controlled setup for testing security configurations and analysing system behaviour under simulated attack conditions.

## Key Findings and Results

- The Linux security hardening index, measured using Lynis, increased from **58 (Baseline) to 60 (Moderate) and 63 (Strict)**, indicating progressive improvements in the system's security configuration.
- The Moderate configuration (B) successfully resisted the tested brute-force attempts and reduced the exposed network attack surface to one required open port.
- Configuration B provided a practical balance between improved security and everyday system usability, with minimal operational inconvenience.
- The Strict configuration (C) introduced additional security restrictions and improved protection but also increased login complexity and administrative workload.
- Comparative testing demonstrated the importance of implementing multiple security controls to strengthen system protection against common attack techniques.

## Repository Structure

```text
├── linux/           # Linux security policies, configurations and test evidence
├── windows/         # Windows security policies, firewall and access control evidence
├── screenshots/     # Evidence organised by security area and configuration (A/B/C)
└── report/          # Final project documentation and evaluation report
```

## Project Team

- Ravitheja K L
- Vikas Sajwan
- Ankit Bhatkar

**Project Guide:** Leela Krishna

## Conclusion

The project demonstrates how implementing layered security policies can improve the overall security posture of Linux and Windows operating systems. Through controlled testing and comparative analysis, the configurations were evaluated against brute-force attempts, network reconnaissance, and potential privilege escalation risks.

The findings indicate that **Moderate Configuration (B)** provides the most suitable balance between security effectiveness and system usability. Meanwhile, **Strict Configuration (C)** offers additional protection and is more appropriate for systems handling sensitive information or operating in high-risk environments.

Overall, the project highlights the importance of systematic security hardening, continuous monitoring, and evaluating the operational impact of security policies before deploying them in real-world environments.
