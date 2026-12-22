![Muhammad Soban | Security Operations, DFIR and AI Security](./soban-cover.png)

[**Portfolio**](https://muhammadsobanshahid.vercel.app) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/muhammad-soban-sandhu/) &nbsp; · &nbsp; [TryHackMe](https://tryhackme.com/p/SherlockOps) &nbsp; · &nbsp; [Projects](#selected-projects) &nbsp; · &nbsp; [Experience](#experience) &nbsp; · &nbsp; [Skills](#technical-skills) &nbsp; · &nbsp; [CTFs](#ctfs-and-community)

## About me

I'm **Muhammad Soban**, a Cyber Security student at **COMSATS University Islamabad**. I expect to graduate in 2027. My interests are security operations, digital forensics and the decisions AI agents make when they have access to sensitive data.

During my SOC internship, I reviewed alerts alongside the logs that triggered them. I bring that habit to the tools I build. In AgentGuard, reviewers can see which passages reached a language model. In Argus, they can inspect the bytes behind a file identification.

[**Top 1% on TryHackMe**](https://tryhackme.com/p/SherlockOps) &nbsp; · &nbsp; [**1st place at Capital Youth Expo CTF 2026**](#ctfs-and-community)

## Selected projects

### [AgentGuard](https://github.com/Muhammad-Soban-10/AgentGuard) · AI agent security

A support agent can look up an order. Should it also be able to redirect a payment or issue a refund? I built a local demo where a policy allows the lookup, blocks the redirect and sends the refund to a human reviewer.

For document Q&A, AgentGuard ranks passages with BM25 and checks which ones the user can access. A local Qwen model receives up to three approved passages. Reviewers can compare its answer with the source text.

[Setup and demo guide](https://github.com/Muhammad-Soban-10/AgentGuard/blob/main/LOCAL_USER_MANUAL.md) · [Validation results](https://github.com/Muhammad-Soban-10/AgentGuard/blob/main/VALIDATION.md)

### [Syntaxis](https://github.com/Muhammad-Soban-10/Syntaxis) · Incident management

I turned my database project into a Django application for managing incidents. In the demo, a client reports an unfamiliar sign-in, an administrator assigns an analyst, and the analyst records evidence and proposes a resolution. The client can close the case or reopen it.

The timeline separates staff notes from client updates. Each attachment has a SHA-256 digest so reviewers can check the file against the case record.

[Walk through a case](https://github.com/Muhammad-Soban-10/Syntaxis/blob/main/docs/demo.md) · [PostgreSQL setup](https://github.com/Muhammad-Soban-10/Syntaxis/blob/main/docs/setup.md)

### [EncryptoLab](https://github.com/Muhammad-Soban-10/EncryptoLab) · Applied cryptography

I built an offline workspace for encrypting files and messages with AES-256-GCM and signing documents with ECDSA P-256. I tested whether the browser and Python tools could restore each other's encrypted files. The guide also shows how changing a single document affects signature verification.

[User guide](https://github.com/Muhammad-Soban-10/EncryptoLab/blob/main/docs/guide.md) · [Compatibility tests](https://github.com/Muhammad-Soban-10/EncryptoLab/blob/main/docs/Testing.md)

### [Argus](https://github.com/Muhammad-Soban-10/Argus) · Static file analysis

The sample `Postcard.txt` looks like a text file until you inspect its first eight bytes. They identify a PNG image. I built Argus to make that evidence visible alongside file hashes, duplicate records and ZIP contents without executing the selected files.

[User guide](https://github.com/Muhammad-Soban-10/Argus/blob/main/docs/guide.md) · [How Argus reads a file](https://github.com/Muhammad-Soban-10/Argus/blob/main/docs/Analysis.md)

### [Wazuh SOC Lab](https://github.com/Muhammad-Soban-10/Wazuh-SOC-Lab) · Detection engineering

I connected Snort to Wazuh in a three-VM lab and wrote custom rules for SSH, sudo and account activity. One level 12 alert reported a new account. The Linux authentication log showed a session opening for an existing user. I documented the false positive and proposed a test to distinguish the two events.

![Lab architecture showing test traffic, the Ubuntu sensor running Snort and a Wazuh agent, and the Wazuh manager](./wazuh-lab.png)

[Lab guide](https://github.com/Muhammad-Soban-10/Wazuh-SOC-Lab/blob/main/docs/guide.md) · [Original log excerpt](https://github.com/Muhammad-Soban-10/Wazuh-SOC-Lab/blob/main/evidence/e10-session.png) · [Six case studies](https://github.com/Muhammad-Soban-10/Wazuh-SOC-Lab/blob/main/docs/report.pdf)

## Experience

**SOC Intern · National Cyber Crime Investigation Agency (NCCIA)**  
July – September 2026

I worked with the monitoring team to review Wazuh alerts, Snort events and network activity. I used the underlying logs to understand what each alert described.

**Digital Forensics & Incident Response Intern · THE ARZENS (Private) Limited**  
July – August 2026

I completed six weeks of practical training in the Advanced Digital Forensics & Incident Response track.

## Technical skills

| Area | Tools and methods |
| :--- | :--- |
| Security operations | Wazuh, Snort, alert triage, custom rules, threat hunting and false-positive analysis |
| Digital forensics and incident response | Autopsy, FTK Imager, Windows event logs, Linux authentication logs and event timelines |
| AI security | Retrieval-augmented generation (RAG), MCP security, tool authorization, prompt injection defenses and data loss prevention |
| Investigation | Phishing analysis, OSINT, malware analysis fundamentals, MITRE ATT&CK and the Cyber Kill Chain |
| Cloud monitoring | Microsoft Sentinel, Defender XDR, KQL and Azure |
| Networks and testing | Wireshark, Nmap, Burp Suite, Metasploit and Kali Linux |
| Development | Python, Django, FastAPI, JavaScript, PostgreSQL, SQLite and Docker Compose |

## CTFs and community

| Competition or platform | Result |
| :--- | :--- |
| Capital Youth Expo CTF 2026 | **1st place** · 17 of 20 challenges solved · 5,650 points |
| CYBER FEST FAST CTF 2025 | **2nd runner-up** |
| [TryHackMe · SherlockOps](https://tryhackme.com/p/SherlockOps) | **Top 1% globally** · 51-day best streak |

As **General Secretary of the Cyber Hacktivators Club** at COMSATS Islamabad since September 2026, I've helped organize and run a capture the flag competition for students.

<details>
<summary><strong>Courses and training</strong></summary>

- **TryHackMe** — SOC Level 1, SOC Level 2, Defending Azure, AI Security and Cyber Security 101
- **IBM SkillsBuild** — Cybersecurity Fundamentals
- **E-Hunar** — Ethical Hacker & Penetration Testing
- **Udemy** — Digital Forensics Certification

</details>

If you work on threat detection, digital forensics or AI agent security, [let's connect on LinkedIn](https://www.linkedin.com/in/muhammad-soban-sandhu/).
