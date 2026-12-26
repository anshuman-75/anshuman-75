<img src="assets/header.svg" width="100%" alt="Anshuman Pratap Singh. A wall of closed doors, each a failed logon, and one door standing open: a successful logon.">

### Hundreds of logons fail. I want to find the one that worked.

I'm a test engineer moving into security operations, and I'm looking for a **SOC Analyst L1** role. For nearly two years at Coforge I've tested a legacy modernization programme for an investment banking client, raising 100+ defects in 10 months. Now I'm using that same habit of asking what broke, and why, on security logs.

[LinkedIn](https://www.linkedin.com/in/anshuman-pratap-singh757) · Greater Noida, India

## Security work

**Microsoft Sentinel SOC home lab** · Azure, KQL, Windows event logs<br>
I put an internet-facing Windows VM online and sent its security events to Microsoft Sentinel. My KQL detections catch RDP brute force (Event ID 4625) and a successful logon after repeated failures, mapped to [MITRE ATT&CK T1110](https://attack.mitre.org/techniques/T1110/). I triage each incident by source IP, targeted account and logon outcome, then write it up.

**[Network intrusion detection](https://github.com/anshuman-75/Network-Intrusion-Detection-Analysis-Using-ML)** · Python, scikit-learn<br>
A notebook that classifies network connections as normal or anomalous, comparing KNN, logistic regression and decision tree models on a public Kaggle dataset.

**[Security+ study notes](https://github.com/anshuman-75/Security-Plus-Notes)** · CompTIA SY0-701<br>
All five exam domains, with exam tips and quick reference tables. There's a [searchable web version](https://anshuman-75.github.io/Security-Plus-Notes/).

**BugBot** · Python, Kali Linux<br>
Recon automation for in-scope bug bounty targets. It chains subfinder, amass, nmap, ffuf and nuclei, then sends severity-ranked findings to Telegram for me to verify by hand.

## What I work with

| | |
|:--|:--|
| **Detect and investigate** | Microsoft Sentinel, KQL, Windows event logs, incident triage, MITRE ATT&CK, Wireshark |
| **Test and probe** | Burp Suite, Nmap, OWASP Top 10, Postman, Pytest, access control (RBAC) testing |
| **Build** | Python, SQL, Bash, Linux, Microsoft Azure |

## Along the way

- **Top 100 in India**, TCS HackQuest Season 8 (2024), a national cybersecurity competition
- **Google Cybersecurity Professional Certificate** (2026)
- **"Pat on the Back" award** at Coforge for bug-finding (January 2026)
- Preparing for **CompTIA Security+** (SY0-701)
- Working through the **TryHackMe SOC Level 1** path
