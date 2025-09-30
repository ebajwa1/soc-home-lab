# SOC Home Lab (Windows 11 + Ubuntu)

Hands-on portfolio project built to develop and showcase **SIEM/SOC analyst skills**.  
This lab series demonstrates practical cybersecurity competencies across **log analysis, network traffic inspection, host hardening, vulnerability scanning, and password security**.  
Each lab includes step-by-step instructions, commands, artifacts, and documented findings.

---

## 🖥️ Architecture
- **Host:** Windows 11  
- **Hypervisor:** VirtualBox  
- **VMs:**  
  - Ubuntu Server (logging, scanning, hardening)  
  - Windows 11 Workstation (event log analysis, endpoint activity)  
- **Networks:**  
  - NAT (internet access)  
  - Host-Only/Internal (isolated lab environment)  

---

## 🔬 Labs
- [**Lab 1: Wireshark & Networking**](/lab1-wireshark) — Captured and analyzed ARP, ICMP, DNS, HTTP, and TLS traffic to differentiate normal vs. suspicious activity.  
- [**Lab 2: Windows Security Event Logs (Authentication)**](/lab2-windows-security-event-logs) — Investigated Windows authentication events (4624/4625) to detect successful and failed logins.  
- [**Lab 3: Linux Log Analysis**](/lab3-linux-log-analysis) — Analyzed Ubuntu SSH authentication logs with `journalctl` and `/var/log/auth.log` to identify brute-force attempts.  
- [**Lab 4: Firewall & Network Hardening**](/lab4-firewall-network-hardening) — Configured UFW (Ubuntu) and Windows Defender Firewall for least-privilege access; validated with Nmap scans.  
- [**Lab 5: Password Policy & Auditing**](/lab5-password-auditing) — Demonstrated weak vs. strong password enforcement and password hashing security.  

---

## 📂 How to Use This Repo
Each lab folder provides:  
- Step-by-step instructions  
- Commands and configurations  
- Screenshots and artifacts  
- Key findings and resume-ready bullet points 
