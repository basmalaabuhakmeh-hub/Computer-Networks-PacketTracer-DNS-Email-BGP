# Computer-Networks-PacketTracer-DNS-Email-BGP
  
Cisco Packet Tracer project implementing a multi–autonomous system (AS) network with DNS, web and email servers, DHCP, NAT, OSPF, and BGP.

## Overview

The project models three **autonomous systems** connected via BGP and uses OSPF for internal routing, with subnetting, DHCP, NAT, and common services (DNS, web, email).

**Google Network (AS-300)**  
- **dns.google.com** — DNS server and records.  
- **gmail.com** — Email server (SMTP, POP3) with user accounts.

**Faculty of Engineering and Technology (AS-100)**  
- **Servers subnet:** www.it.birzeit.edu (HTTP/HTTPS), mail.it.birzeit.edu (SMTP/POP3), dns.it.birzeit.edu (DNS), dhcp.it.birzeit.edu (DHCP).  
- **ECE subnet** and **CS subnet** — PCs, printers, inter-subnet and server access.  
- Internal routing with OSPF; routers (e.g. R0_IT, R1_IT) configured with IP and routing.

**Home-ISP (AS-200)**  
- Home network with wireless access point, PCs, laptop, tablet, smartphone.  
- **R_Home** as DHCP server and NAT (PAT) for internet access.  
- Clients access www.it.birzeit.edu and use gmail.com and mail.it.birzeit.edu; email sending/receiving between Gmail and Birzeit accounts is demonstrated.

**Routing and addressing**  
- OSPF within each AS; eBGP between ASes (e.g. R_Home, R_ISP, R0_Google, R0_IT).  
- Subnetting calculations and addressing scheme documented in the report.

---

## Project structure

```
.
├── README.md
├── report.pdf              # Full report (theory, topology, configs, screenshots, issues)
└── project2_T011.pkt       # Cisco Packet Tracer topology and device configs
```

---

## Requirements

- **Cisco Packet Tracer** — Open and run the `.pkt` file. Version compatibility may vary; use a recent Packet Tracer release if possible.
- No other software is required; the project is self-contained in the `.pkt` and the report.

---

## Usage

1. Install **Cisco Packet Tracer** (from NetAcad or your course provider).  
2. Open **project2_T011.pkt** in Packet Tracer.  
3. Use **Simulation** or **Realtime** mode to test connectivity (e.g. ping, web access, email).  
4. Refer to **report.pdf** for theory, subnetting, device configurations (IP, OSPF, BGP, DHCP, NAT, DNS, email), and screenshots.

---

## Concepts covered

| Topic    | Role in the project |
|----------|----------------------|
| **NAT**  | R_Home uses NAT/PAT so home devices use a single public IP. |
| **DHCP** | dhcp.it.birzeit.edu (Faculty); R_Home (Home-ISP) assigns IPs to clients. |
| **DNS**  | dns.google.com, dns.it.birzeit.edu; A/MX/CNAME records for web and email. |
| **Web**  | www.it.birzeit.edu (HTTP/HTTPS); access from Faculty and Home clients. |
| **Email**| gmail.com and mail.it.birzeit.edu (SMTP/POP3); user accounts and cross-domain mail. |
| **OSPF** | Interior routing inside each AS. |
| **BGP**  | eBGP between AS-100, AS-200, AS-300. |
| **Subnetting** | Addressing and subnet layout for servers, ECE, CS, and Home. |

---

## Report

Theory, topology description, configuration steps, screenshots, and issues/limitations:  
**`report.pdf`**
