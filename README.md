# SOC-Analyst-Internship
# Secure Dev Labs: SOC Analyst Internship Portfolio

## 🛡️ Overview
This repository contains the technical reports, architectural documentation, and forensic analyses completed during my SOC Analyst Internship at Secure Dev Labs. The projects demonstrate practical, hands-on experience in enterprise network defense, Security Orchestration, Automation, and Response (SOAR), and threat intelligence.

**Core Technologies & Tools Used:** 
Wazuh (SIEM), Suricata (IDS/IPS), Zeek (NSM), n8n (Automation), Google Gemini AI, Wireshark, Nmap, Kali Linux, Ubuntu, VMware.

---

## 📂 Project Breakdown

### 1. Enterprise Virtual Lab & SIEM Deployment (Task 01)
Engineered a secure, isolated virtual lab environment using VMware to safely simulate cyberattacks and defensive monitoring[cite: 6]. 
* **Capabilities:** Configured a NAT network and deployed Wazuh OVA to centrally log alerts, errors, and system events from a Kali Linux attacker machine[cite: 6].
* **File:** `SOC_Task01_Abubakar_SDL.pdf`[cite: 6]

### 2. Network Security Monitoring & IDS/IPS (Task 02)
Integrated Suricata and Zeek to gain complete visibility into network traffic[cite: 7].
* **Capabilities:** Deployed Suricata in both IDS and IPS modes to detect and actively drop malicious packets using custom rules[cite: 7]. Utilized Zeek for passive forensic logging of application-layer traffic (HTTP, DNS) and correlated Zeek connection logs with Suricata alerts to validate simulated attacks[cite: 7].
* **File:** `SOC_Task02_Abubakar_SDL.pdf`[cite: 7]

### 3. Digital Forensics Investigation (Task 02 - Extra)
Conducted a digital forensics investigation on a provided network packet capture (`Puzzle.pcap`)[cite: 8].
* **Capabilities:** Utilized Wireshark, MIME extraction, and cryptographic hashing (MD5) to uncover exfiltrated data, compromised credentials, and hidden attachments related to a simulated insider threat scenario[cite: 8].
* **File:** `SOC_Task02_DFIR_Abubakar_SDL.pdf`[cite: 8]

### 4. AI-Powered SOAR & Security Automation (Task 03)
Architected an intelligent SOAR pipeline integrating Wazuh SIEM, n8n, and the Google Gemini API to reduce alert fatigue and automate incident triage[cite: 5]. 
* **Capabilities:** Dynamically ingests JSON security logs, uses AI for threat enrichment and severity classification, and executes automated responses (e.g., blocking IPs on the firewall for High-Severity threats or archiving Low-Severity events)[cite: 5].
* **File:** `SOC_Task03_Abubakar_SDL.pdf`[cite: 5]

### 5. Cyber Threat Intelligence Report (Task 04)
Authored a comprehensive threat intelligence report analyzing 10 major global cyberattacks from 2025-2026 (including ransomware and supply chain breaches)[cite: 9].
* **Capabilities:** Analyzed the root causes (e.g., Lazarus Group exploits, Scattered Spider social engineering) and proposed strategic enterprise mitigations for each incident[cite: 9].
* **File:** `SOC_Task04_Abubakar_SDL.pdf`[cite: 9]

---
*Note: Proprietary lab manuals and instructional materials from Secure Dev Labs have been omitted to maintain confidentiality. This repository exclusively contains my original configurations, architectural designs, and forensic reports.*
