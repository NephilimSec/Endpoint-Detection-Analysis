# SOC Analyst Home Lab: Endpoint Compromise Detection with Sysmon & Splunk 
**Initial Access → Meterpreter Shell → Splunk Detection Using Sysmon**

---
<div align="center">

[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kali-linux&logoColor=white)](https://www.kali.org/)&nbsp;&nbsp;&nbsp;[![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat&logo=nmap&logoColor=white)](https://nmap.org/)&nbsp;&nbsp;&nbsp;[![Metasploit](https://img.shields.io/badge/Metasploit-FF0000?style=flat&logo=metasploit&logoColor=white)](https://www.metasploit.com/)&nbsp;&nbsp;&nbsp;[![Sysmon](https://img.shields.io/badge/Sysmon-00A4EF?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)&nbsp;&nbsp;&nbsp;[![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white)](https://www.splunk.com/)&nbsp;&nbsp;&nbsp;[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---
## Table Of Contents

* [Project Overview](#project-overview)
* [Key Findings](#key-findings)
* [Lab Architecture](#lab-architecture)
* [Skills Demonstrated](#skills-demonstrated)
* [Tools & Technologies](#tools--technologies)
* [Attack Scenario](#attack-scenario)
* [Detection & Analysis](#detection--analysis)
* [MITRE ATTACK Mapping](#mitre-attack-mapping)
* [Possible Mitigations](#possible-mitigations)
* [Let's Connect!](#lets-connect)
---

## Project Overview

In this project, I simulated a realistic endpoint compromise within a controlled lab environment and investigated the attack from a SOC analyst perspective.

The attack began with reconnaissance of a Windows host from a threat actor, followed by delivery and execution of a malicious payload that established a Meterpreter reverse shell. Using Sysmon telemetry forwarded to Splunk, I identified indicators of compromise, traced process execution chains, correlated malicious activity across multiple events, and uncovered post-exploitation commands executed by the attacker.

This project demonstrates practical experience in threat detection, log analysis, incident investigation, and SIEM-based threat hunting using industry-standard tools.  

---
## Key Findings

- Detected Nmap reconnaissance activity targeting the Windows endpoint.
- Identified execution of a trojanized payload (`Salary_Increment_Letter.pdf.exe`).
- Traced malicious process execution through parent-child process relationships.
- Correlated attacker activity using Sysmon ProcessGUID values.
- Confirmed post-exploitation enumeration commands including `net user`, `net localgroup`, and `ipconfig`.
- Mapped observed behavior to MITRE ATT&CK techniques for detection and reporting.

_ _ _
## Lab Architecture 

<img src="https://i.imgur.com/iru9mGj.png">

---
## Skills Demonstrated

- Network Reconnaissance Detection
- Endpoint Log Analysis
- SIEM Monitoring (Splunk)
- Threat Hunting
- MITRE ATT&CK Mapping
- Sysmon Configuration
- Incident Investigation

---
## Tools & Technologies

| Category          | Tool                  | 
|-------------------|-----------------------|
| Reconnaissance             | Nmap                  | 
| Payload Creation  | msfvenom (Metasploit) | 
| Delivery          | Python HTTP Server    | 
| Exploitation      | msfconsole (Metasploit) | 
| Logging           | Sysmon                | 
| SIEM / Detection  | Splunk           | 

---
## Attack Scenario

The attack chain included:

1. Reconnaissance using Nmap & Discovery of exposed RDP service (Port 3389)
<img src="https://i.imgur.com/mIf21vw.png">

2. Creation of a believable trojanized payload (`Salary_Increment_Letter.pdf.exe`).
<img src="https://i.imgur.com/3xJSX3w.png">

2. Delivery of the malicious executable payload via Python web server.
<img src="https://i.imgur.com/RUeW2nj.png">

3. Reverse shell establishment via Meterpreter.
<img src="https://i.imgur.com/lBDH00S.png">
<img src="https://i.imgur.com/ZFfsPpw.png">

4. Post-exploitation commands on the victim system.
<img src="https://i.imgur.com/DT44Kui.png">
<img alt="Post-Exploitation_Command_(2)" src="https://github.com/user-attachments/assets/37038fc2-46b5-4e30-82a9-935e5f6ccc33" />
<img src="https://i.imgur.com/7Oipibb.png">

---

## Detection & Analysis

Sysmon was configured to capture detailed endpoint telemetry and all logs were forwarded into Splunk under:

```spl
  index=endpoint
```
and the key Findings When Checking Splunk's `index=endpoint` Included:

#### 1. Network Activity & Destination Port Analysis
The investigation began by reviewing Sysmon network connection events and analyzing destination ports associated with suspicious activity. 
> Abnormal communication patterns with sensitive destination ports ( i.e RDP - 3389 )provided the first indicators of compromise and possible attacker interaction.

<img src="https://i.imgur.com/zBYcoVf.png">

---

#### 2. Event Frequency & Sysmon Event Validation
`EventCode` statistics were properly analyzed to validate the Sysmon events generated during execution. EventCode `1` confirmed process creation activity linked to the suspicious executable.

<img src="https://i.imgur.com/dpvzzhG.png">
<img src="https://i.imgur.com/2F327Fo.png">

---

#### 3. Initial Malicious Payload Detection
A Splunk search query was constructed to identify the suspicious payload:

```spl
index=endpoint Salary_Increment_Letter.pdf.exe EventCode=1
```

<img src="https://i.imgur.com/dpvzzhG.png">

This confirmed that the malicious executable generated multiple Sysmon process creation events and established the initial compromise point.

---

#### 4. Parent-Child Process Relationship Investigation

Parent-child process relationships were analyzed to determine process execution flow. Investigation revealed that:

`Salary_Increment_Letter.pdf.exe` spawned `cmd.exe`

<img src="https://i.imgur.com/xHlB6Xe.png">

This indicated post-exploitation command execution initiated by the malicious payload.

---

#### 5. Process & Hash Correlation Analysis

Key Sysmon fields such as `process_guid`, `process_id` and `process_hash` were identified to construct a query that can uniquely track the malicious process across multiple events. This allowed accurate correlation of all activity generated by the payload.

<img src="https://i.imgur.com/Ffzc8LM.png">

---

#### 6. Post-Exploitation Command Discovery

Using the identified `process_guid`, additional Splunk searches were performed to trace commands executed by the spawned shell.

The investigation uncovered post-exploitation enumeration activity through commands such as:

* `net user`
* `net localgroup`
* `ipconfig`

<img src="https://i.imgur.com/v9zZDT1.png">

> These commands confirmed successful command execution and post-exploitation enumeration activity on the compromised endpoint.

---
## MITRE ATTACK Mapping

| ATT&CK Technique | ID |
|------------------|----|
| Network Service Scanning | T1046 |
| Command and Scripting Interpreter | T1059 |
| Application Layer Protocol (Meterpreter C2) | T1071 |
| System Information Discovery | T1082 |
| Account Discovery | T1087 |

---
## Possible Mitigations

- Restricting or Disabling Exposed RDP Services.
- Implementing Endpoint Detection & Response.
- Enforcing Application Whitelisting.

> These mitigations help reduce the likelihood and impact of endpoint compromise.

---
## Let's Connect!
* [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/yourusername) 
* [![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/NephilimSec) 
* [![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:nephilimsec200@gmail.com)

**Last updated:** March 2026  
**License:** [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)&nbsp;
