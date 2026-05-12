# Threat Hunting: Telegram-Based C2 Campaign

![Status](https://img.shields.io/badge/status-complete-teal) ![Tools](https://img.shields.io/badge/tools-Wireshark%20%7C%20PCAP%20Analysis-blue) ![Framework](https://img.shields.io/badge/framework-MITRE%20ATT%26CK-red)

## Overview

This project documents a proactive threat hunting exercise targeting malware that abuses the **Telegram Bot API** for HTTPS-based command-and-control (C2) and data exfiltration. The investigation traces the full attacker TTP chain from initial beaconing through to exfiltration and C2 error-handling routines.

---

## Objectives

- Hunt for malware leveraging Telegram Bot API as a covert C2 channel
- Reconstruct the full attacker kill chain across decrypted PCAP datasets
- Correlate host and network telemetry to establish IOC baselines
- Identify detection engineering opportunities mapped to MITRE ATT&CK

---

## Tools & Environment

| Tool | Purpose |
|------|---------|
| Wireshark | PCAP decryption and deep packet inspection |
| MITRE ATT&CK Navigator | TTP mapping and adversary behavior analysis |
| Python | IOC extraction and traffic correlation scripting |

---

## Methodology

### 1. PCAP Dataset Analysis
- Hunted across decrypted PCAP datasets to identify anomalous HTTPS traffic patterns
- Identified Telegram Bot API calls used for C2 beaconing and command retrieval

### 2. TTP Chain Reconstruction

The full attacker chain was traced in this sequence:

```
Initial Beaconing
      ↓
Credential Dumping
      ↓
Lateral Movement
      ↓
Exfiltration Payload Delivery
      ↓
C2 Error-Handling Routines
```

### 3. Host & Network Telemetry Correlation
- Correlated network-level indicators (domains, IPs, API endpoints) with host-level artifacts
- Established IOC baselines suitable for detection rule development

### 4. Detection Engineering
- Identified detection opportunities based on Telegram Bot API usage patterns
- Documented behavioral signatures for SOC alerting

---

## MITRE ATT&CK Mapping

| Technique ID | Technique Name | Phase |
|---|---|---|
| T1071.001 | Application Layer Protocol: Web Protocols | C2 Beaconing |
| T1102 | Web Service (Telegram Bot API abuse) | C2 Channel |
| T1003 | OS Credential Dumping | Credential Access |
| T1021 | Remote Services – Lateral Movement | Lateral Movement |
| T1041 | Exfiltration Over C2 Channel | Exfiltration |
| T1008 | Fallback Channels (C2 error-handling) | C2 Resilience |

---

## Deliverables

- [ ] Hunt methodology notes (`/notes/`)
- [ ] Annotated TTP chain diagram (`/diagrams/`)
- [ ] IOC list — domains, IPs, Telegram Bot IDs (`/iocs/`)
- [ ] Detection engineering recommendations (`/detections/`)
- [ ] Final threat hunt report (`/report/`)

---

## Folder Structure

```
threat-hunting-telegram-c2/
├── README.md
├── notes/
│   └── hunt-methodology.md
├── diagrams/
│   └── ttp-chain.md
├── iocs/
│   └── indicators.md
├── detections/
│   └── detection-opportunities.md
└── report/
    └── threat-hunt-report.md
```

---

## Key Findings

- Malware used legitimate Telegram Bot API endpoints to blend C2 traffic with normal HTTPS traffic, making traditional signature-based detection ineffective
- Attacker demonstrated multi-stage persistence with fallback C2 error-handling routines
- Credential dumping preceded lateral movement, indicating a targeted, deliberate campaign

---

## Skills Demonstrated

- Proactive threat hunting across network traffic datasets
- C2 channel identification and reconstruction
- MITRE ATT&CK TTP chain analysis
- IOC baselining and detection engineering
- Network and host telemetry correlation

---

## References

- [MITRE ATT&CK T1102 – Web Service](https://attack.mitre.org/techniques/T1102/)
- [Telegram Bot API Documentation](https://core.telegram.org/bots/api)
- [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)

