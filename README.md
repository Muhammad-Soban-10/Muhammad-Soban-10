![Muhammad Soban | Security Operations, DFIR and AI Security](./banner.png)

I study Cyber Security at **COMSATS University Islamabad** and expect to graduate in 2027. I build labs to investigate security alerts and test how AI agents handle sensitive actions.

[LinkedIn](https://www.linkedin.com/in/muhammad-soban-sandhu/) &nbsp; · &nbsp; [TryHackMe](https://tryhackme.com/p/SherlockOps) &nbsp; · &nbsp; [Wazuh SOC Lab](#wazuh-soc-lab) &nbsp; · &nbsp; [Projects](#selected-projects) &nbsp; · &nbsp; [Experience](#experience) &nbsp; · &nbsp; [Skills](#technical-skills)

## Wazuh SOC Lab

I built a three-VM lab to investigate network and Linux host activity. I configured a Wazuh agent to collect Snort alerts, verified an ICMP signature against the sensor output and wrote three custom Wazuh rules for SSH, sudo and account activity.

![Lab architecture. Kali Linux generates test traffic, an Ubuntu sensor runs Snort and a Wazuh agent, and Wazuh indexes alerts for review.](./wazuh-lab.png)

**Did someone create a new account?** A level 12 alert said yes. When I checked the Linux authentication log, I found a session opening for an existing user. I documented the false positive and proposed a test to distinguish a routine sign-in from account creation.

The private lab walkthrough covers **six cases** with **16 annotated screenshot excerpts**.

## Highlights

| Event or platform | Result |
| :--- | :--- |
| **Capital Youth Expo CTF 2026** | **1st place** · Our team solved 17 of 20 challenges and scored 5,650 points. |
| **CYBER FEST FAST CTF 2025** | **2nd runner-up** |
| [**TryHackMe · SherlockOps**](https://tryhackme.com/p/SherlockOps) | **Top 1% globally** · 51-day best streak |

## Selected projects

### AgentGuard · AI agent and LLM security

Should a support agent be able to look up an order, redirect a payment or issue a refund? In my local AgentGuard demo, each action has its own policy decision.

| Order lookup | Payout redirect | Refund |
| :--- | :--- | :--- |
| Allowed | Blocked | Requires human approval |

For document Q&A, I use BM25 to rank passages the user can access. AgentGuard checks those passages for risk before sending up to three to a local Qwen model. Reviewers can compare the answer with the text the model received.

### EncryptoLab 2.0 · Applied cryptography

I built an offline workspace for encrypting files, images and messages with AES-256-GCM. It also signs documents with ECDSA P-256 and verifies signatures against a public key. I tested file compatibility between the browser and a Python command-line tool.

### Cyber Incident Management Database

I designed a database to connect people affected by cyberattacks with service providers and track each incident through resolution.

## Experience

**SOC Intern · National Cyber Crime Investigation Agency (NCCIA)**  
July – September 2026

I used Wazuh and Snort to review security alerts, logs and network activity with the monitoring team.

**Digital Forensics & Incident Response Intern · THE ARZENS (Private) Limited**  
July – August 2026

I completed six weeks of practical training in the Advanced Digital Forensics & Incident Response track.

## Technical skills

| Area | Tools and methods |
| :--- | :--- |
| **Security operations** | Wazuh, Snort, custom detection rules, alert triage, false-positive analysis and threat hunting |
| **Incident investigation** | Linux authentication logs, event timelines, incident response, phishing analysis and OSINT |
| **Cloud security** | Microsoft Sentinel, Defender XDR, KQL and Azure security monitoring |
| **Networks and testing** | Wireshark, Nmap, Burp Suite, Metasploit and Kali Linux |
| **Digital forensics** | Autopsy, FTK Imager, Windows event logs and malware analysis fundamentals |
| **AI security** | Prompt injection defenses, RAG and MCP security, tool authorization and data loss prevention |
| **Foundations** | MITRE ATT&CK, Cyber Kill Chain, cryptography and risk management |

## Community and training

I serve as **General Secretary of the Cyber Hacktivators Club** at COMSATS Islamabad. I took on the role in September 2026 and have helped organize and run a capture the flag competition for students.

<details>
<summary><strong>Courses and training</strong></summary>

- **TryHackMe** — SOC Level 1, SOC Level 2, Defending Azure, AI Security and Cyber Security 101
- **IBM SkillsBuild** — Cybersecurity Fundamentals
- **E-Hunar** — Ethical Hacker & Penetration Testing
- **Udemy** — Digital Forensics Certification

</details>

If you're working on threat detection, digital forensics or AI agent security, [let's connect on LinkedIn](https://www.linkedin.com/in/muhammad-soban-sandhu/).
