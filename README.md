# Hi, I'm Hemanth 👋

### 🛡️ Security Analyst | Incident Response | Threat Hunting | Detection Engineering

I work in cybersecurity with a focus on investigating security incidents, threat hunting, detection engineering, and analyzing endpoint, identity, network, and cloud telemetry.

I enjoy understanding **how an attack actually works, what artifacts it leaves behind, how those artifacts appear across different telemetry sources, and how that knowledge can be converted into better detections and investigations.**

Outside of my day-to-day work, I maintain a multi-environment **home cybersecurity lab** where I reproduce attack techniques and TTPs in controlled environments, study Windows and Active Directory behavior, generate security telemetry, and test detection and investigation approaches.

---

## 🎓 Certifications & Training

- 🛡️ Certified Ethical Hacker (CEH)
- 🌐 Cisco CCNA Course Completed

---

## 🔍 What I Work On

- 🛡️ Incident Response & Security Operations
- 🔎 Threat Hunting
- 🎯 Detection Engineering
- 📊 SIEM Analysis & Log Correlation
- 💻 Endpoint Investigation
- 🔐 Identity & Active Directory Security
- 🌐 Network Security & Traffic Analysis
- ☁️ Cloud Security Investigation
- 🧪 Threat & TTP Analysis
- 🏚️ Legacy Windows Security Research

---

# 🧪 Home Security Lab

One of my primary areas of hands-on learning is my **home cybersecurity lab**.

I maintain multiple lab environments using **Hyper-V and VirtualBox** for threat research, security testing, detection development, and incident-response experimentation.

The lab allows me to take interesting behaviors or TTPs encountered during security research and recreate similar scenarios in an isolated environment to understand them at a deeper technical level.

## 🏗️ Primary Security Lab

My primary lab is designed to simulate a small enterprise environment.

### Core Infrastructure

- 🏢 Windows Domain Controller
- 🔐 Active Directory Domain Services
- 💻 Multiple Windows client systems
- 📊 Splunk Server
- 🛡️ Wazuh Server
- 🛡️ Wazuh Agents on endpoints
- 🔥 pfSense Firewall
- 🖥️ Hyper-V
- 📦 VirtualBox

### 📡 Visibility & Telemetry

The environment provides visibility across different layers of the network.

**Endpoint Telemetry**
- Windows Event Logs
- Process and system activity
- Authentication events
- Wazuh endpoint telemetry

**Identity Telemetry**
- Active Directory events
- Domain authentication activity
- Windows security events

**Network Telemetry**
- Network traffic routed through pfSense
- Firewall activity
- Connection telemetry
- pfSense logs forwarded to Wazuh

**SIEM / Analysis**
- Splunk
- Wazuh

This allows me to analyze the same activity from multiple perspectives and correlate:

**Endpoint → Identity → Network → SIEM**

---

## ⚔️ Threat & TTP Research Labs

Alongside my primary lab, I maintain separate **Hyper-V and VirtualBox environments** for isolated security testing.

I use these environments to safely recreate and analyze security behaviors and TTPs, particularly those involving Windows and legacy systems.

### Some of the areas I experiment with include:

- Windows authentication behavior
- Active Directory activity
- NTLM authentication
- SMB communication
- RPC activity
- Persistence mechanisms
- Process execution
- Windows services
- Scheduled tasks
- Registry-based persistence
- PowerShell activity
- Network communication
- Lateral movement indicators
- Malware behavior
- Legacy Windows attack techniques

The goal is not simply to reproduce a technique.

I try to understand the complete detection lifecycle:

### ⚔️ Attack → 🔬 Artifact → 📡 Telemetry → 🔎 Detection → 🧩 Investigation → 🛡️ Response

This helps me understand both the **attacker's activity and the defender's visibility**.

---

# 🛠️ Security Toolkit

### 🔎 SIEM & Detection

`Microsoft Sentinel` `Splunk` `Wazuh` `KQL`

### 🛡️ Endpoint & Investigation

`Microsoft Defender XDR` `Windows Event Logs` `Sysinternals` `Linux`

### 🔐 Identity

`Active Directory` `Microsoft Entra ID` `Windows Authentication` `NTLM`

### 🌐 Network Security

`pfSense` `Network Telemetry` `SMB` `RPC`

### ☁️ Cloud

`AWS` `CloudTrail` `Microsoft 365`

### 🖥️ Virtualization & Labs

`Hyper-V` `VirtualBox`

---

# 🔬 Areas of Interest

## 🔐 Identity & Authentication Security

I am interested in understanding authentication flows and investigating suspicious identity activity across Windows and cloud environments.

Areas I explore include:

- Active Directory authentication
- NTLM
- Credential abuse
- Suspicious authentication patterns
- Identity attack paths
- Lateral movement
- Authentication telemetry correlation

---

## 🖥️ Endpoint Security

I enjoy investigating activity at the endpoint level and understanding the artifacts produced by different techniques.

Some areas include:

- Process execution
- Parent/child process relationships
- Persistence mechanisms
- Windows services
- Scheduled tasks
- Registry activity
- PowerShell
- File-system artifacts
- Living-off-the-land techniques

---

## 🌐 Network Investigation

Network telemetry often provides another side of the investigation.

I use my lab to study and correlate:

- Firewall activity
- SMB communication
- RPC communication
- Suspicious outbound connections
- Internal host communication
- Authentication-related network activity
- Endpoint-to-network relationships

---

## 🦠 Malware & Persistence Analysis

I am interested in understanding how suspicious software behaves after execution and what evidence that behavior leaves behind.

Areas I study include:

- Execution chains
- Persistence
- File creation and modification
- Process relationships
- Network communication
- Propagation techniques
- Host-based artifacts
- Detection opportunities

---

## 🏚️ Legacy Windows Security Research

I also maintain legacy Windows environments for controlled research.

Legacy systems are particularly interesting because security techniques can behave differently where modern endpoint protection, logging, and security controls are limited or unavailable.

I use isolated virtual environments to reproduce techniques, observe system behavior, collect available artifacts, and determine what defensive visibility is still possible.

---

# 📂 Projects & Research

I'm gradually turning my lab work and security research into public projects and technical documentation.

### 🔎 Microsoft Sentinel & KQL Hunting

A collection of hunting and detection queries covering:

- Identity
- Endpoint
- Authentication
- Network activity
- Windows security events

---

### 🎯 Detection Engineering Lab

Reproducing selected security techniques in isolated environments and studying the resulting:

**Behavior → Artifacts → Logs → Detection Opportunities**

---

### 🪟 Windows Incident Response

Practical investigation techniques for:

- Process execution
- Persistence
- Authentication
- Network activity
- Windows event correlation
- Lateral movement indicators

---

### 🔐 Active Directory & Authentication Lab

Research and testing involving:

`Active Directory` • `NTLM` • `SMB` • `RPC` • `Windows Security Events`

---

### 🏚️ Legacy Windows Security Lab

Controlled experiments focused on understanding attack techniques, persistence mechanisms, system behavior, and available forensic artifacts on legacy Windows platforms.

---

# 🧠 How I Approach an Investigation

My preferred approach is:

## Signal → Context → Evidence → Response

For me, an investigation shouldn't stop at:

> **"An alert triggered."**

I want to understand:

1. **What actually happened?**
2. **Which system or identity initiated the activity?**
3. **How did the activity occur?**
4. **What evidence supports the conclusion?**
5. **What other systems or identities could be affected?**
6. **What telemetry captured the behavior?**
7. **What telemetry should have captured it but didn't?**
8. **How could the activity be detected earlier?**
9. **What controls could prevent or contain it?**

This is also how I approach experiments in my lab.

---

# 🚧 Currently Building

I'm currently working on converting more of my security research into public GitHub projects, including:

- 🔎 KQL Threat Hunting Queries
- 📊 Detection Engineering Examples
- 🔐 Active Directory Security Labs
- 🪟 Windows Investigation Techniques
- 🌐 Network Investigation Labs
- 🏚️ Legacy Windows Security Research
- 📝 Security Investigation Write-ups

---

# 📚 Continuous Learning

Cybersecurity changes constantly, so I use my lab as a place to continuously **break, investigate, understand, detect, and improve**.

I'm particularly interested in expanding my knowledge around:

- Advanced Threat Hunting
- Detection Engineering
- Active Directory Security
- Windows Internals
- Identity Attacks
- Network Forensics
- Cloud Threat Detection
- Security Automation

---

## 🔒 Responsible Disclosure

All technical material, labs, queries, screenshots, logs, and examples published on this GitHub profile are intended to use **lab-generated, synthetic, publicly available, or appropriately sanitized information**.

No confidential organizational information is intended to be published.

---

### 👨‍💻 More security labs, detection content, and investigation write-ups coming soon.
