# APT-Attack-Simulation-and-Analysis

[View Project File](https://github.com/Viney-Washington/TRex--Inc-APT-Attack-Simulation-and-Analysis/blob/main/Viney%20Washington%20_%20Simulation%20an%20Advanced%20Persisten%20Threat%20(APT)%20Attack.pdf)

## Project Overview
Conducted an Advanced Persistent Threat (APT) simulation and analysis by investigating a PCAP file using Wireshark to identify indicators of compromise, command-and-control activity, and potential data exfiltration.

## APT Detection & Traffic Analysis
- Analyzed network traffic using Wireshark to identify suspicious behavior  
- Detected repeated outbound connections to external IP addresses indicating possible command-and-control (C2) activity  
- Identified unencrypted HTTP traffic used to transfer suspicious files  
- Observed abnormal DNS queries to unfamiliar domains (matied.com)  
- Investigated indicators of compromise (IOCs) through packet inspection  

## System Compromise Identification
- Identified infected system details through packet capture analysis:
  - IP Address: 192.168.1.96  
  - MAC Address: 00:15:c5:de:c7:3b  
  - Host Name: matied.com  
- Determined infection was present prior to packet capture due to early suspicious DNS and HTTP activity  

## Key Observations
- Presence of unencrypted HTTP communication instead of HTTPS  
- Repeated DNS queries to suspicious external domain  
- Continuous outbound traffic to unknown IP addresses  
- Evidence of potential data exfiltration and persistence mechanisms  
- No industrial control systems identified in the environment  

## Network Operational Procedures for APT Detection
- Continuous network monitoring to detect abnormal traffic patterns  
- DNS monitoring to identify suspicious or malicious domains  
- HTTP traffic inspection to detect unencrypted or unauthorized communications  
- Threat intelligence integration to validate known malicious IPs and domains  
- Enforcement of encryption policies to prevent insecure communications  

## Security Control Gaps Identified
- Lack of proactive monitoring and alerting controls  
- No enforcement of encrypted communication (HTTP allowed)  
- Insufficient network filtering and C2 detection  
- Limited preventive controls, mostly post-incident response  

## Recommended Security Controls
- Implement IDS/IPS and SIEM for continuous monitoring  
- Enforce HTTPS and encrypted communication policies  
- Deploy DNS filtering to block malicious domains  
- Apply least privilege and multi-factor authentication (MFA)  
- Conduct regular vulnerability scanning and patch management  
- Establish incident response planning and security assessments  

## Cryptographic Analysis & File Integrity
- Used SHA-256 hashing to verify integrity of suspicious files  
- Identified malicious executable file (crcsi) using hash comparison  
- Hash value:
  - FCE3DCE25195F0B64BF65ADA2EFDB6A87DA8C8726A2CBAC2027F585F0E8D2C  

## Extracted Malicious Files
- crcsi  
- sjbs  
- mobilinc  

### SHA-256 Hashes
- crcsi: FCE3DCE25195F0B64BF65ADA2EFDB6A87DA8C8726A2CBAC2027F585F0E8D2C  
- sjbs: 6ED092F5A140045974B459F33054EB5C14C113F82DBEF8D4368E8F0F79A7103  
- mobilinc: ABEB58E7F1CC1144A08FCB15856B747986C7A67BB6B78C3F8C558F90941A7BC  

## Automation & Security Improvements
- Recommended automating digital signature verification using cryptographic validation  
- Integrated signature verification into endpoint security tools (EDR, antivirus)  
- Proposed SIEM integration for centralized monitoring and alerting  
- Reduced reliance on manual verification processes  

## Role of Cryptography in APT Defense
- Ensures file integrity through hashing  
- Verifies authenticity using public/private key cryptography  
- Enables automated digital signature validation  
- Prevents execution of tampered or untrusted software  
- Supports confidentiality, integrity, and authentication  

## Tools & Technologies
Wireshark | PowerShell | PCAP Analysis | SHA-256 Hashing | DNS Analysis | Threat Intelligence  

## Skills Demonstrated
Network Traffic Analysis | Threat Detection | APT Analysis | Incident Investigation | Cryptography | SIEM Concepts | Vulnerability Identification
