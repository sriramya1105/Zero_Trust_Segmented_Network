# 🛡️ Zero-Trust Segmented Enterprise Network

> **CS5102 Network Security — Capstone Project 1**  
> A defense-in-depth, Zero-Trust enterprise network combining **Cisco Packet Tracer** core switching/routing with a live **pfSense** next-generation firewall, **Suricata IDS**, **WireGuard VPN**, and a **real-time Syslog Security Dashboard**.

![Course](https://img.shields.io/badge/Course-CS5102%20Network%20Security-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Trust%20Segmented-success?style=for-the-badge)
![Firewall](https://img.shields.io/badge/Firewall-pfSense%20CE-orange?style=for-the-badge)
![IDS](https://img.shields.io/badge/IDS-Suricata-red?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN-WireGuard-88171A?style=for-the-badge)

---

## 🗺️ Interactive Architecture Overview

```mermaid
flowchart LR
    WAN["🌐 WAN / Untrusted Internet"] -->|"NAT Port Forward (80/443)"| FW["🔥 pfSense-HQ Firewall\nDefault Deny + Suricata IDS"]
    FW -->|"192.168.56.2/24\nTrusted Internal"| LAN["🏢 Corporate LAN\nHR / Sales / Admin"]
    FW -->|"192.168.60.1/24\nIsolated Public Zone"| DMZ["🖥️ DMZ\nPublic Web Server"]
    FW -->|"tun_wg0\nEncrypted Tunnel"| WG["🔐 WireGuard VPN\nRemote Admin Access"]
    FW -->|"UDP :5140\nLive Syslog Stream"| SIEM["📊 Live Security Dashboard\nhttp://127.0.0.1:8080"]
```

---

## 📂 Quick Navigation

| Deliverable | Description | Location |
| :--- | :--- | :--- |
| 📄 **Final Report** | 16-page technical & architecture report | [`Zero_Trust_Segmented_Enterprise_Network_Final_Report_v5.pdf`](./Zero_Trust_Segmented_Enterprise_Network_Final_Report_v5.pdf) |
| 🎤 **Viva & Presentation Script** | Slide-by-slide walkthrough & Q&A prep | [`docs/05_Presentation_Viva_Script.md`](./docs/05_Presentation_Viva_Script.md) |
| 🌐 **Interactive Presentation** | 12-step visual web presentation | [`vercel_presentation/index.html`](./vercel_presentation/index.html) |
| 📊 **Live Dashboard App** | Real-time pfSense & Suricata telemetry | [`logging/syslog_dashboard.py`](./logging/syslog_dashboard.py) |
| 📋 **Live Dashboard Snapshot** | Exported telemetry & IDS alert report | [`Live_Dashboard_Report.md`](./Live_Dashboard_Report.md) |
| ⚙️ **Switch & Router Configs** | Cisco IOS hardening & VLAN configs | [`configs/`](./configs/) |

---

## 🔍 Explore Project Components (Click to Expand)

<details>
<summary><b>1. Network Segmentation & IP Addressing (WAN / LAN / DMZ)</b></summary>

| Zone | Subnet / Interface | Purpose | Trust Level |
| :--- | :--- | :--- | :--- |
| **WAN** | External / VirtualBox NAT | Untrusted external traffic | Untrusted |
| **LAN** | `192.168.56.0/24` (`192.168.56.2`) | Internal corporate workstations & management | High (Verified) |
| **DMZ** | `192.168.60.0/24` (`192.168.60.1`) | Public-facing web services, isolated from LAN | Low (Screened) |
| **VPN** | `tun_wg0` (WireGuard) | Encrypted remote administration | Authenticated |

</details>

<details>
<summary><b>2. Zero-Trust Firewall & Security Controls</b></summary>

- **Default Deny Policy:** All inter-zone traffic (WAN → LAN, DMZ → LAN, LAN → DMZ) is blocked by default unless explicitly permitted.
- **Controlled DMZ Access:** Only HTTP/HTTPS (`80/443`) is forwarded from WAN to the DMZ web server; ICMP (`ping`) and lateral movement from DMZ to LAN are blocked.
- **Suricata IDS:** Inspects live traffic across interfaces and streams alerts to the central dashboard.
- **Cisco IOS Hardening:** Configured in [`configs/sw-core-hardening.txt`](./configs/sw-core-hardening.txt) and [`configs/r1-core-mgmt-dmz.txt`](./configs/r1-core-mgmt-dmz.txt) with VLAN segmentation, port security, and management plane protection.

</details>

<details>
<summary><b>3. Live Syslog & Suricata Telemetry Dashboard</b></summary>

The project includes a lightweight Python telemetry server that listens on **UDP `:5140`** for pfSense and Suricata logs and serves a live auto-refreshing web UI on **`http://127.0.0.1:8080`**.

**Run locally:**
```bash
python logging/syslog_dashboard.py
```
Then open `http://127.0.0.1:8080` in your browser.

</details>

<details>
<summary><b>4. Verification & Testing Summary</b></summary>

- ✅ **WAN → DMZ (80/443):** Permitted via NAT port forwarding.
- ✅ **DMZ → LAN:** Blocked by pfSense Zero-Trust rules (prevents lateral movement).
- ✅ **ICMP Ping Blocking:** Verified blocked across untrusted boundaries.
- ✅ **Suricata IDS Alerts:** Live alerts captured and visualized in [`Live_Dashboard_Report.md`](./Live_Dashboard_Report.md).
- ✅ **WireGuard VPN:** Encrypted remote tunnel (`tun_wg0`) verified.

</details>

---

## 🛠️ Tech Stack

- **Firewall & Routing:** pfSense CE, Cisco Packet Tracer
- **Intrusion Detection:** Suricata IDS
- **VPN:** WireGuard
- **Logging & Telemetry:** Python 3, UDP Syslog (`:5140`), Live Web Dashboard (`:8080`)
- **Documentation & Presentation:** Markdown, HTML/CSS/JS (Vercel-ready)
