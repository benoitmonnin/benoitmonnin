
# Hi, I'm Benoit 👋

Cybersecurity | Cloud Security | AWS | Python | Linux | Windows

I'm developing my expertise in cybersecurity and cloud security through hands-on technical projects, practical labs, and continuous learning.

My focus is on AWS cloud security, network infrastructure, identity and access management, Python development, and secure application deployment.

## 🔐 Featured Cybersecurity Projects

### ☁️ [StartupExcuses — Secure AWS Web Application Deployment](https://github.com/benoitmonnin/startup-excuses-aws-security)

A hands-on AWS deployment using EC2, Flask, Gunicorn, Nginx, and a private RDS PostgreSQL database.

**Highlights:**
- AWS VPC architecture with public and private subnets
- Network isolation and security groups
- Private EC2-to-RDS database connectivity
- Linux service management and health checks
- 25 documented AWS evidence screenshots

### 🛡️ [CreativeFlow — AWS Cloud Security Lab](https://github.com/benoitmonnin/creativeflow-aws-security-lab)

An AWS security project focused on identity management, least-privilege access, and secure cloud services.

**Highlights:**
- AWS IAM users, groups, roles, and policies
- Amazon S3 access controls
- EC2 and Flask application development
- Python and Boto3 integration
- Cloud security best practices


### 🐧 [Linux Server Security Hardening & Vulnerability Assessment](https://github.com/benoitmonnin/linux-server-security-hardening)

A hands-on cybersecurity project focused on vulnerability assessment, Linux server hardening, network isolation, and defense-in-depth security.

**Highlights:**

- Network reconnaissance and service enumeration using Nmap
- Identification and remediation of insecure FTP and SSH configurations
- Linux service hardening and attack surface reduction
- Docker container-to-container network isolation
- PostgreSQL upgrade from 9.1 to 17.5
- SSH ED25519 key-based authentication
- UFW firewall and nftables configuration
- Fail2ban intrusion prevention and log analysis
- Before-and-after security architecture and technical evidence

**Key achievement:** 60% reduction in initially identified exposed TCP ports while preserving application functionality.

### 🪟 [Windows Security Enumeration and Audit](https://github.com/benoitmonnin/Windows-Security-Enumeration-and-Audit)

A hands-on Windows cybersecurity project focused on system enumeration, privilege management, access control and SMB security auditing.

**Highlights:**

- PowerShell system and filesystem enumeration
- Local users, security groups and SID analysis
- RDP and certificate trust
- UAC and administrator access tokens
- NTFS permissions, ACL inheritance and SDDL
- SMB network share enumeration
- SMB signing and encryption configuration auditing
- Security assessment and hardening recommendations
- 14 sanitized technical evidence screenshots

**Key achievement:** Discovery of all six CTF flags and completion of an additional read-only SMB security configuration audit.

### 🔍 [Windows Manual Security Audit](https://github.com/benoitmonnin/Windows-Manual-Security-Audit)

A hands-on, read-only security assessment of a simulated legacy Windows Server environment, focusing on manual enumeration, privilege escalation risk assessment and network attack surface analysis.

**Highlights:**

- Docker lab deployment using Jedha CLI and Kali Linux
- SSH connectivity and PowerShell Core
- Operating system lifecycle and patch inventory assessment
- Local users, security groups and privileged account analysis
- Service and running process enumeration
- Network interfaces, listening ports and SMB share analysis
- Principle of least privilege assessment
- Security risk classification and hardening recommendations
- Reusable read-only PowerShell enumeration script
- 19 sanitized technical evidence screenshots

**Key achievement:** Completion of all four required audit areas and documentation of nine preliminary security findings (five high-priority and four medium-priority observations), without exploitation or configuration changes.

### 🛡️ [Windows Malware Persistence Analysis](https://github.com/benoitmonnin/Windows-Malware-Persistence-Analysis)

A hands-on defensive cybersecurity investigation focused on Windows registry persistence, executable masquerading, endpoint monitoring and targeted security remediation.

**Highlights:**

- Windows Registry autostart investigation (HKLM and HKCU)
- Suspicious executable metadata analysis
- Authenticode digital signature verification
- SHA-256 executable integrity verification
- NTFS permissions and ACL inheritance analysis
- File ownership security and remediation
- Windows filesystem audit policy configuration
- SACL auditing implementation using PowerShell
- Windows Security Event ID 4663 analysis
- Targeted persistence removal and verification
- Reusable PowerShell investigation and auditing scripts
- 16 technical evidence screenshots

**Key achievement:** Identification of three security findings, analysis of two Windows Security Event 4663 records, successful removal of a suspicious registry persistence entry and associated executable, with matching initial and final SHA-256 hashes before deletion.

### 🛡️ [Windows Kernel Driver Security Analysis](https://github.com/benoitmonnin/Windows-Kernel-Driver-Security-Analysis)

A hands-on defensive cybersecurity investigation focused on Windows kernel driver security, unsigned driver detection, binary integrity and potential driver masquerading.

**Highlights:**

- Windows kernel and device driver enumeration
- Disk and network driver identification
- Sysinternals Sigcheck signature analysis
- Suspicious driver detection
- Driver masquerading and metadata analysis
- Authenticode digital signature verification
- SHA-256 binary integrity verification
- Static binary analysis using Sysinternals Strings
- Windows driver registration and service state analysis
- NTFS permissions assessment
- Read-only PowerShell investigation script
- 13 technical evidence screenshots

**Key achievement:** Identification of two unsigned files, including one suspicious driver binary and one empty file, with three documented security findings and matching SHA-256 hashes across investigation tools. No driver loading, exploitation or modification was performed.

### 🛡️ [Windows DLL Injection Security Analysis](https://github.com/benoitmonnin/Windows-DLL-Injection-Security-Analysis)

A hands-on defensive cybersecurity investigation focused on Windows DLL architecture, binary integrity, process module enumeration and DLL injection detection methodology.

**Highlights:**

- Windows x64 DLL compilation using Microsoft Visual Studio
- C source code analysis
- Portable Executable (PE32+) binary inspection
- Analysis of six PE memory sections
- ASLR and DEP security characteristics
- Authenticode digital signature verification
- SHA-256 binary fingerprinting
- Live Windows process module enumeration
- Suspicious DLL identification methodology
- Digital signature verification of 122 Notepad modules
- Two reusable defensive PowerShell scripts
- 16 technical evidence screenshots

**Key achievement:** Successful compilation and static analysis of a custom x64 DLL, enumeration of 122 Notepad modules with 100% valid file signature results, and establishment of a defensive module baseline. No remote DLL injection was performed.

### 🛡️ [Windows Threat Hunting & Incident Analysis](https://github.com/benoitmonnin/Windows-Threat-Hunting-Incident-Analysis)

A hands-on Blue Team and DFIR investigation focused on Windows Security Event Logs, attack reconstruction, privilege escalation indicators and incident response.

**Highlights:**

- Windows local user and administrator account auditing
- Archived Windows Security Event Log (EVTX) analysis
- SHA-256 forensic evidence integrity verification
- Analysis of 470 security events
- Investigation of 102 process creation records
- Authentication and logon event correlation
- Parent-child process tree reconstruction
- Windows Installer privilege escalation investigation
- LOCAL SYSTEM security identity verification
- Potential credential access investigation
- Hidden forensic artifact identification
- Security Event ID 1102 log clearing investigation
- MITRE ATT&CK technique mapping
- Read-only PowerShell forensic investigation script
- 14 technical evidence screenshots
- Comprehensive compromise report in PDF, Word and Markdown

**Key achievement:** Reconstruction of a simulated Windows security incident through historical event correlation, identification of SYSTEM-level ProcDump activity, documentation of five security findings and six MITRE ATT&CK mappings, with matching initial and final EVTX SHA-256 fingerprints. Actual credential extraction was not established.


## 🛠️ Technical Skills

**Cloud Security:** AWS EC2, S3, RDS, VPC, IAM, CloudWatch

**Cybersecurity:** Vulnerability assessment, penetration testing fundamentals, network security, IAM, least privilege, infrastructure hardening, defense in depth

**Security Tools:** Kali Linux, Nmap, UFW, nftables, Fail2ban

**Linux Security:** Systemd, SSH, ED25519, service hardening, authentication and log analysis

**Windows Security:** PowerShell, UAC, NTFS, ACL, SDDL, SID, RDP, SSH, local users and groups, service and process enumeration, SMB security auditing

**Security Auditing:** Manual system enumeration, access control assessment, privilege escalation risk assessment, software lifecycle assessment, network attack surface analysis, risk classification, security configuration review and hardening recommendations

**Container Security:** Docker, Docker Compose, container network isolation, C2C communication

**Development:** Python, Flask, Boto3, SQL, PostgreSQL

**Infrastructure:** Linux, Ubuntu Server, Nginx, Gunicorn, VMware, Git, GitHub

**Networking:** TCP/IP, subnets, routing, firewalls, VPN, WireGuard

**Endpoint Security & Incident Response:** Windows Registry, malware persistence detection, executable masquerading analysis, Authenticode, SHA-256, NTFS hardening, file ownership security, SACL auditing, Windows Security Event 4663 and targeted remediation.

**Windows Kernel & Driver Security:** Kernel and device driver enumeration, Sysinternals Sigcheck, Strings, unsigned driver detection, driver masquerading analysis, binary metadata inspection, Authenticode, SHA-256, driver service registration and static binary analysis.

**Windows Internals & DLL Security:** C compilation, Microsoft Visual Studio, PE32+ binary analysis, DLL memory sections, ASLR, DEP, Authenticode, SHA-256 fingerprinting, process module enumeration and defensive DLL injection detection methodology.

**Threat Hunting & DFIR:** Windows Security Event Logs (EVTX), Event IDs 4624, 4688 and 1102, authentication analysis, process tree reconstruction, PID/PPID correlation, privilege escalation investigation, SYSTEM security context verification, forensic artifact identification, SHA-256 evidence integrity, MITRE ATT&CK mapping, incident investigation reporting and remediation planning.


## 🎯 Professional Objectives

I'm interested in cybersecurity and cloud security opportunities, including:

- Cybersecurity internships and junior roles
- Cloud Security / AWS Security
- Security Analyst / SOC Analyst
- Cybersecurity GRC and security projects

I'm continuing to build practical experience through cloud deployments, security labs, and documented technical projects.

---

📂 [Explore my GitHub repositories](https://github.com/benoitmonnin?tab=repositories)

*Building practical cybersecurity skills, one project at a time.*

