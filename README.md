# Comparative Security Policy Assessment on Linux and Windows

## Project Overview

This project focuses on analysing and comparing the effectiveness of different security hardening techniques on two operating systems: **Ubuntu Linux and Microsoft Windows 10**.

The primary objective was to understand how different levels of security configurations influence system protection, operational performance, user convenience, and the complexity of system administration.

Three security levels were implemented and evaluated:

- **Configuration A – Baseline:** Default or minimum security settings.
- **Configuration B – Moderate:** Additional security controls to strengthen system protection.
- **Configuration C – Strict:** Advanced security restrictions designed to provide a higher level of protection.

The evaluation covered three major security domains on both operating systems:

1. Password Management and Account Lockout Mechanisms
2. Network Firewall Configuration
3. User Access Restrictions and Service Hardening

Each configuration was examined using controlled attack simulations performed through a Kali Linux virtual machine. The overall security posture was also assessed using the Lynis security auditing tool.

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| Hydra | Simulating password-based brute-force attacks |
| Nmap | Identifying open ports and detecting running network services |
| Lynis | Auditing system configurations and evaluating security hardening |
| PAM | Implementing Linux password complexity and account lockout policies |
| UFW | Managing inbound and outbound network traffic on Ubuntu |
| AppArmor | Restricting application access to system resources |
| Local Security Policy (`secpol.msc`) | Configuring Windows password and account lockout settings |
| Windows Defender Firewall | Controlling and filtering network connections |
| Event Viewer | Monitoring security-related events and system activities |

## Laboratory Environment

The practical implementation and testing were conducted in an isolated virtual environment consisting of the following machines:

- **Attacker Machine:** Kali Linux running on VMware.
- **Linux Test System:** Ubuntu virtual machine (`ubuntu-target`).
- **Windows Test System:** Microsoft Windows 10.

The Kali Linux machine was used to conduct controlled security assessments against both target operating systems.

## Implementation and Evaluation Results

The three security configurations were implemented and compared to identify their impact on the overall security of both operating systems.

### 1. Security Improvement

The Lynis hardening index demonstrated a gradual improvement as additional security controls were introduced.

| Configuration | Hardening Index |
|---|---:|
| Baseline (A) | 58 |
| Moderate (B) | 60 |
| Strict (C) | 63 |

The results indicate that implementing stronger security policies and reducing unnecessary system exposure can improve the overall security posture.

### 2. Effectiveness of Moderate Configuration (B)

The moderate security configuration provided a significant improvement in system protection without introducing major operational difficulties.

- Successfully resisted the tested brute-force attack scenarios.
- Reduced the number of exposed network ports to one required service port.
- Strengthened account protection through improved authentication policies.
- Restricted unnecessary network access through firewall rules.
- Maintained a reasonable balance between system security and user convenience.

### 3. Impact of Strict Configuration (C)

The strict configuration introduced additional restrictions to provide stronger system protection.

- Applied more restrictive security policies.
- Reduced unnecessary services and potential attack opportunities.
- Increased authentication and access control requirements.
- Introduced additional administrative responsibilities.
- Resulted in greater login inconvenience compared with the moderate configuration.

## Project Directory Structure

The project files are organized into separate directories to maintain a clear distinction between operating system configurations, testing evidence, and documentation.

```text
Security-Policy-Evaluation/
│
├── linux/
│   ├── PAM configurations
│   ├── UFW firewall settings
│   └── AppArmor configurations
│
├── windows/
│   ├── Local Security Policy settings
│   ├── Windows Firewall configurations
│   └── Access control evidence
│
├── screenshots/
│   ├── Password and Account Lockout/
│   ├── Firewall/
│   └── Access Control and Service Hardening/
│       └── Configurations A, B and C
│
└── report/
    └── Final Project Report
```

## Project Team

- Vikas Sajwan
- Ankit Bhatkar
- Ravitheja K L

**Project Guide:** Leela Krishna

## Final Conclusion

This project demonstrates how systematic security configuration and layered defence mechanisms can strengthen operating system security against common cyber threats.

The practical assessment showed improvements in protection against password-based attacks, network reconnaissance, and unauthorised access through progressively stricter security configurations.

Among the three configurations, **Moderate Configuration (B) provided the most suitable combination of security, performance, usability, and administrative convenience**. It significantly improved protection while maintaining relatively low operational overhead.

Strict Configuration (C), although more demanding in terms of administration and user authentication, is a more appropriate choice for systems handling sensitive information or operating in high-risk and internet-facing environments.

Overall, the project highlights the importance of selecting security policies according to an organisation's security requirements, operational needs, and acceptable level of risk.
