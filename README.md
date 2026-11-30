
# Kali Linux & Metasploitable2 Security Lab

### Vulnerability Assessment | University Cybersecurity Practice

## Project Overview

This repository documents my hands-on vulnerability assessment of Metasploitable2, an intentionally vulnerable Linux machine used for cybersecurity training.

I performed the assessment using Kali Linux in an authorized lab environment as part of my cybersecurity studies at Build Bright University (BBU), Cambodia.

**Objective:** Discover vulnerabilities, verify findings, understand security risks, and recommend remediation measures.

## Lab Environment

| Component | Technology |
|---|---|
| Host computer | MacBook Pro M2 Pro |
| Testing machine | Kali Linux (VirtualBox) |
| Target machine | Metasploitable2 (QEMU) |
| Network | Private lab network |
| Tools | Nmap, Metasploit Framework, Linux CLI |

All testing was conducted against an intentionally vulnerable training machine. No unauthorized systems were targeted.

## Assessment Methodology

1. **Discover** — Identify the target and verify network connectivity.
2. **Scan** — Identify open ports and running services.
3. **Analyze** — Research identified vulnerabilities.
4. **Verify** — Validate findings in the authorized lab.
5. **Remediate** — Recommend security improvements.

## Vulnerability Assessment Results

| # | Vulnerability | Service | Verification |
|---|---|---|---|
| 1 | vsftpd 2.3.4 Backdoor | FTP | Remote shell confirmed |
| 2 | Samba Username Map Script RCE | SMB | Root shell confirmed |
| 3 | UnrealIRCd Backdoor | IRC | Detected by Nmap; shell not confirmed |

### Finding 1: vsftpd 2.3.4 Backdoor

**Risk:** Critical

**Description:** The vulnerable FTP service contains a backdoor that can permit unauthorized remote command execution.

**Lab result:** Remote shell access was successfully verified.

**Recommended remediation:**
- Remove the compromised FTP software.
- Install a trusted, maintained replacement.
- Restrict unnecessary FTP access.
- Monitor suspicious network connections.

### Finding 2: Samba Username Map Script Vulnerability

**Risk:** Critical

**Description:** A vulnerable Samba configuration can allow remote command execution.

**Lab result:** Root-level access was successfully verified. The `id` command returned `uid=0(root)`.

**Recommended remediation:**
- Upgrade Samba to a supported version.
- Disable vulnerable script configurations.
- Restrict SMB access to trusted networks.
- Apply least-privilege principles.

### Finding 3: UnrealIRCd Backdoor

**Risk:** Potentially Critical

**Description:** A backdoored UnrealIRCd version may allow unauthorized remote command execution.

**Lab result:** Nmap identified the backdoor indicator. A Metasploit check did not confirm successful exploitation, and no remote shell was obtained.

**Recommended remediation:**
- Remove affected UnrealIRCd software.
- Install a verified, supported version.
- Restrict access to unnecessary IRC services.
- Monitor suspicious IRC activity.

## Practical Skills Demonstrated

- Kali Linux administration
- Network connectivity verification
- Nmap service and vulnerability scanning
- Metasploit Framework fundamentals
- Vulnerability validation
- Linux privilege verification
- Risk assessment
- Security remediation planning
- Technical reporting

## Evidence and Documentation

This project is based on practical lab exercises.

Sanitized screenshots of Nmap results, validation output, and the lab environment may be added later.

**Security note:** No production targets, real customer data, credentials, or sensitive infrastructure information are included.

## Key Lessons Learned

- Discovering a vulnerability is different from confirming exploitation.
- Findings should be supported by actual evidence.
- Critical services require timely updates and secure configurations.
- Isolated lab environments allow safe cybersecurity practice.
- Accurate reporting is an essential cybersecurity skill.

## Author

**Soem Chhunlong**

Final-year Information Technology Student  
Build Bright University (BBU), Cambodia  
Aspiring Cybersecurity Analyst

**GitHub:** [chhunlongsoem386-sketch](https://github.com/chhunlongsoem386-sketch)
