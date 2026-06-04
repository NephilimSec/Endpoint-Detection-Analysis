# Endpoint-Detection-Analysis# SOC Analyst Home Lab: Endpoint Compromise Detection with Sysmon & Splunk 
**Initial Access → Meterpreter Shell → Splunk Detection Using Sysmon**

---
<div align="center">

[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kali-linux&logoColor=white)](https://www.kali.org/)&nbsp;&nbsp;&nbsp;[![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat&logo=nmap&logoColor=white)](https://nmap.org/)&nbsp;&nbsp;&nbsp;[![Metasploit](https://img.shields.io/badge/Metasploit-FF0000?style=flat&logo=metasploit&logoColor=white)](https://www.metasploit.com/)&nbsp;&nbsp;&nbsp;[![Sysmon](https://img.shields.io/badge/Sysmon-00A4EF?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)&nbsp;&nbsp;&nbsp;[![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white)](https://www.splunk.com/)&nbsp;&nbsp;&nbsp;[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---
## Table Of Contents

* [Project Overview](#project-overview)
* [Lab Architecture](#lab-architecture)
* [Skills Demonstrated](#skills-demonstrated)
* [Tools & Technologies](#tools--technologies)
* [Attack Simulation](#attack-simulation)
* [Detection & Analysis](#detection--analysis)
* [MITRE ATTACK Mapping](#mitre-attack-mapping)
* [Possible Mitigations](#possible-mitigations)
* [Let's Connect!](#lets-connect)
---

## Project Overview
This project simulates a real-world endpoint compromise and demonstrates how a Security Analyst can detect attacker activity using Sysmon and Splunk. An attacker machine (Kali Linux) performed reconnaissance using Nmap, delivered a malicious payload to a Windows victim, and established a Meterpreter reverse shell.
Sysmon telemetry was ingested into Splunk, where detection queries identified port scanning, payload execution, and post-exploitation commands.

The relevance of this project is further highlighted due many companies still having their RDP exposed internally or to the internet.  

---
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
## Attack Simulation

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

4. Post exploitaion commands on the victim system.
<img src="https://i.imgur.com/DT44Kui.png">
<img src="https://i.imgur.com/iSAOZCA.png">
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

Key Sysmon fields such as `process_guid`, `process_id` and `process_hash` were identified to cunstruct a query that can uniquely track the malicious process across multiple events. This allowed accurate correlation of all activity generated by the payload.

<img src="https://i.imgur.com/Ffzc8LM.png">

---

#### 6. Post-Exploitation Command Discovery

Using the identified `process_guid`, additional Splunk searches were performed to trace commands executed by the spawned shell.

The investigation uncovered attacker reconnaissance activity through commands such as:

* `net user`
* `net localgroup`
* `ipconfig`

<img src="https://i.imgur.com/v9zZDT1.png">

> These commands confirmed successful command execution and post-exploitation enumeration activity on the compromised endpoint.

---
## MITRE ATTACK Mapping

| Technique | ID |
|-----------|----|
| Network Scanning | T1046 |
| Command Execution | T1059 |
| Reverse Shell | T1071 |
| System Discovery | T1082 |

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
