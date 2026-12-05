<div align="center">
  <img src="./assets/crimson-hud-header.svg?v=2" alt="Mehdi Khan-Ahmadi" width="100%" />
</div>

<div align="center">
  <img src="./assets/live-threat-monitor.svg?v=2" alt="Blue Team Packet Interception & Telemetry" width="100%" />
</div>

---

### About

SOC Tier 1 Analyst focused on network traffic inspection, host log analysis, and automated access enforcement. Experienced in capturing and dissecting raw packets (`tcpdump`, `Wireshark`), triaging Windows/Linux authentication events, and building Python tools to isolate anomalous endpoints.

---

### Selected Projects

| Project | Description | Technologies |
| :--- | :--- | :--- |
| **[`Net-HesaB`](https://github.com/Mehdi-Khan-Ahamdi/Net-HesaB)** | Local network monitoring service and automated Layer-2 MAC ACL router enforcement tool for isolating unauthorized devices. | `Python` `FastAPI` `Kotlin` `Router ACL` |
| **[`SOC-Analyst-Portfolio`](https://github.com/Mehdi-Khan-Ahamdi/SOC-Analyst-Portfolio)** | Collection of `.pcap` traffic analyses, `tcpdump` captures, authentication log investigations, and structured incident triage reports. | `Wireshark` `tcpdump` `Python` `SIEM` |
| **[`aliyaar.ir`](https://aliyaar.ir)** | Production web deployment configured with strict TLS/SSL hardening, access controls, and continuous web server log auditing. | `Ubuntu` `TLS/SSL` `Log Analysis` |

---

### Technical Stack

* **Network & Packet Analysis:** Wireshark, `tcpdump`, TCP/IP & HTTP(S) inspection, SYN scan & ARP/DNS anomaly detection
* **Log & SIEM Triage:** Windows Security Event Logs (`4624`, `4625`, `4688`, `4720`, `1102`), Linux `/var/log/auth.log`, Suricata, Wazuh
* **Recon & Web Security:** Kali Linux CLI, Nmap, Burp Suite (SQLi, XSS, Brute-Force, IDOR analysis)
* **Development & Systems:** Python, C, Bash, FastAPI, MySQL, VirtualBox

<details>
<summary>Incident Response Workflow (PICERL)</summary>

1. **Preparation:** Baseline hardening, SIEM rule tuning, packet capture setup, and log retention.
2. **Identification:** Alert triage (True vs. False Positive), IOC extraction, and traffic correlation.
3. **Containment:** Layer-2 MAC ACL isolation, firewall IP blocking, and session revocation.
4. **Eradication:** Removing malicious payloads, unauthorized accounts, and persistence mechanisms.
5. **Recovery:** System integrity verification before restoring normal traffic.
6. **Lessons Learned:** Root-cause documentation and detection rule updates.

</details>

---

<div align="center">
  <img src="https://raw.githubusercontent.com/Mehdi-Khan-Ahamdi/Mehdi-Khan-Ahamdi/output/github-snake-dark.svg" alt="Contribution Graph" width="100%" />
</div>
