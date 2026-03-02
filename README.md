# Project Nyx – Enterprise Cybersecurity Homelab

## Overview

Project Nyx is a fully virtualized enterprise cybersecurity homelab designed to simulate real-world offensive and defensive security operations.  

The lab replicates a corporate network environment where cyberattacks are executed and detected using SIEM and Network Security Monitoring tools.

This project demonstrates hands-on experience in:
- Enterprise network architecture
- Active Directory configuration
- Attack simulation (credential theft, privilege escalation, lateral movement)
- SIEM monitoring and detection engineering
- Log correlation and custom rule creation

---

## Objectives

- Design and deploy a secure enterprise network using virtualization
- Introduce controlled vulnerabilities
- Simulate real-world cyberattacks
- Detect and analyze threats using Wazuh and Security Onion
- Develop custom detection rules and alerts

---

## Lab Architecture

### Virtual Machines

| VM | Role | OS |
|----|------|----|
| DC | Domain Controller | Windows Server 2025 |
| Win-Client | User Workstation | Windows 11 Enterprise |
| Email-SVR | Mail Server | Ubuntu 22.04 |
| Sec-Box | SIEM | Wazuh |
| Sec-Work | NSM | Security Onion |
| Attacker | Offensive Machine | Kali Linux |

Network: `10.0.0.0/24` (NAT Internal Network)

---

## Attack Simulation

The following attack lifecycle was simulated:

- Reconnaissance (Nmap scanning)
- Brute-force attacks (Hydra)
- Phishing simulation
- Credential theft
- WinRM privilege escalation
- RDP lateral movement (xfreerdp)
- Persistence via rogue account creation
- Data exfiltration simulation

Attack techniques were mapped to:
- MITRE ATT&CK Framework

---

## Detection & Monitoring

Security monitoring stack included:

- Wazuh SIEM
- Security Onion (Zeek + Suricata)

Custom detection rules were created for:
- Failed SSH attempts
- WinRM logon events
- File integrity monitoring alerts
- Suspicious registry modifications

---

## Key Learnings

- Importance of SIEM log correlation
- Real-world attack chaining techniques
- Detection engineering fundamentals
- Enterprise security monitoring architecture
- Impact of phishing in corporate environments

---

## Future Enhancements

- Integration with AWS/Azure for hybrid simulations
- Atomic Red Team automation
- AI-assisted anomaly detection
- Expanded detection rule library

---

## Author

Ahana Shah  
M.Sc. System Security  
Symbiosis Institute of Computer Studies and Research  

