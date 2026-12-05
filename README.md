<div align="center">
  <img src="./assets/crimson-hud-header.svg" alt="Mehdi Khan-Ahmadi Forensic HUD" width="100%" />
</div>

<div align="center">
  <img src="./assets/live-threat-monitor.svg" alt="Kernel & Wire Autopsy Matrix" width="100%" />
</div>

---

```diff
- [CASE_FILE :: 0x00007FFD4A19C000]
- Subject operates under a single premise: perimeter defenses are psychological sedatives.
- Firewalls are misconfigured, credentials leak, and endpoints lie. Only raw wire captures
- and immutable system logs record what actually transpired inside the network.
```

### `01 // DEPLOYED_COUNTERMEASURES`

| Target | Architecture & Forensic Scope | Stack |
| :--- | :--- | :--- |
| **[`Net-HesaB`](https://github.com/Mehdi-Khan-Ahamdi/Net-HesaB)** | Real-time LAN endpoint telemetry and automated Layer-2 MAC ACL router enforcement engine engineered to sever unauthorized hosts on the wire. | `Python` `FastAPI` `Kotlin` `MAC ACL` |
| **[`SOC-Analyst-Portfolio`](https://github.com/Mehdi-Khan-Ahamdi/SOC-Analyst-Portfolio)** | Raw `.pcap` packet dissections, `tcpdump` intrusion captures, Windows/Linux authentication log autopsies, and incident triage reports. | `Wireshark` `tcpdump` `Python` `SIEM` |
| **[`aliyaar.ir`](https://aliyaar.ir)** | Hardened live production web infrastructure locked down via strict TLS/SSL policies, perimeter access rules, and continuous scanner log auditing. | `Ubuntu` `TLS/SSL` `Log Forensics` |

---

### `02 // INTERCEPTED_WIRE_ARTIFACT`

```diff
- 03:41:09.004120 IP 185.220.101.44.54912 > 10.0.0.12.443: Flags [S], seq 991827364, win 1024, length 0
-   0x0000:  4500 0028 4a19 4000 3206 8248 b9dc 652c  E..(J.@.2..H..e,
-   0x0010:  0a00 000c d680 01bb 3b1d 9a74 0000 0000  ........;..t....
-   0x0020:  5002 0400 9f1c 0000 4e4f 5f54 5255 5354  P.......NO_TRUST
- [VERDICT] :: STEALTH_SYN_PROBE -> L2_MAC_ISOLATED // EVIDENCE_ARCHIVED
```

---

### `03 // CAPABILITY_MATRIX`

```diff
- [WIRE_FORENSICS]   Wireshark, tcpdump, TCP SYN/ACK Anomalies, ARP/DNS/ICMP Tunneling, HTTPS SNI Extraction
- [LOG_AUTOPSY]      Windows Event IDs (4624, 4625, 4688, 4720, 1102), Linux /var/log/auth.log, Suricata, Wazuh
- [OFFENSIVE_RECON]  Kali Linux CLI, Nmap, Burp Suite (SQLi, XSS, Brute-Force, IDOR Payload Analysis)
- [SYSTEMS_CODE]     Python, C, Bash, FastAPI, MySQL, VirtualBox
```

<details>
<summary><code>[+] LOAD_INCIDENT_RESPONSE_PROTOCOL (PICERL)</code></summary>

<br>

```diff
- [01. PREPARATION]     Hardening baselines, SIEM correlation tuning, packet capture sensors & log retention.
- [02. IDENTIFICATION]  Alert triage (True vs. False Positive), IOC extraction & anomalous stream correlation.
- [03. CONTAINMENT]     Immediate Layer-2 MAC ACL isolation, firewall IP block & compromised session revocation.
- [04. ERADICATION]     Eliminating malicious payloads, rogue accounts & persistence mechanisms.
- [05. RECOVERY]        Cryptographic & behavioral integrity verification prior to restoring production traffic.
- [06. LESSONS_LEARNED] Root-cause documentation & custom detection rule deployment to eliminate blind spots.
```

</details>

---

<div align="center">
  <img src="https://raw.githubusercontent.com/Mehdi-Khan-Ahamdi/Mehdi-Khan-Ahamdi/output/github-snake-dark.svg" alt="crimson-snake" width="100%" />
</div>

```diff
- [0x00007FFD4A19C000] audit: type=1400 msg=audit(1733370069.133:99): connection fingerprinted. leave no trace.
```
