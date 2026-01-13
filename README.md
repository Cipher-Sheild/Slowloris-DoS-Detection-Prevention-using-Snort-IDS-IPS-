# Slowloris DoS Simulation, Detection & Mitigation

This project documents a **Denial-of-Service (DoS) attack simulation**
using the **Slowloris technique**, along with **detection and mitigation**
using **Snort in IDS and IPS modes**.

The assessment was conducted in a **controlled lab environment**
with an Apache web server as the target.

---

## Objectives
- Simulate a Slowloris DoS attack
- Observe impact on web server availability
- Detect malicious traffic using Snort IDS
- Prevent the attack using Snort IPS
- Validate findings using packet analysis

---

## Environment
- Attacker: Kali Linux
- Target: Apache Web Server (Linux)
- Detection: Snort IDS / IPS
- Analysis: Wireshark

---

## Key Outcomes
- Successfully simulated Slowloris DoS behavior
- Detected attack patterns using custom Snort rules
- Blocked malicious traffic in IPS mode
- Confirmed mitigation effectiveness via traffic analysis

---

## Notes
This repository focuses on **defensive security concepts**.
Exploit scripts and attack automation details are intentionally excluded.

All testing was performed in a **controlled lab environment**.
