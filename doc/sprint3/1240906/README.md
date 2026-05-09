# RCOMP 2025-2026 Project 1 - Sprint 3 - Member 1240906 (Terminal 5)
===========================================

This document describes the Layer 3 implementations and network services performed at **Terminal 5** during Sprint 3, focusing on infrastructure automation, services, and security.

### Author
- **Student Number:** 1240906
- **Assigned Task:** T.3.3
- **Terminal:** 5

---

## 1. Dynamic Routing (OSPF)
In this phase, static routing was completely removed and replaced by the **OSPF (Open Shortest Path First)** protocol to ensure network scalability and convergence.

### 1.1. OSPF Areas
The infrastructure was divided into areas to optimize control traffic:
* **Area 0 (Backbone):** Includes the Campus Backbone network (VLAN 771 - `10.62.128.0/24`).
* **Area 5 (Terminal 5):** Encompasses all internal networks of the terminal (VLANs 781, 782, 783, and 784).

The Terminal 5 router acts as an **ABR (Area Border Router)**, connecting Area 5 to Area 0.

---

## 2. Network Services

### 2.1. DHCPv4
The router `T5_L1_Router` was configured as the DHCP server for the internal networks:
* **Configured Pools:** `T5-Users`, `T5-WiFi`, and `T5-VoIP`.
* **Option 150:** Included in the VoIP pool was `option 150 ip 10.62.232.1` (Router IP) to allow Cisco 7960 IP phones to download their configuration files via TFTP.

### 2.2. DNS and HTTP
The local domain hierarchy was established:
* **Local Domain:** `terminal-5.rcomp-25-26-de-g4`.
* **DNS Server (ns):** Located in the DMZ (`10.62.236.10`), configured with A records for `server1` and CNAME aliases for `www`, `web`, and `dns`.
* **HTTP Server:** A second server was added to the DMZ to host the terminal's web page.

---

## 3. VoIP (Cisco Telephony)
Implementation of the voice service using the Cisco 7960 model:
* **Numbering Plan:** Prefix **5** (e.g., `5001`, `5002`).
* **Dial-Peers:** Configured to forward calls to Terminal 2 (prefix 2) and Terminal 3 (prefix 3) through their respective Backbone IPs.
* **Switching:** Switch ports were configured with `switchport voice vlan 783`.

---

## 4. Security and NAT

### 4.1. Static NAT
Port forwarding was configured to allow external access to DMZ services:
* **HTTP (TCP 80):** Redirected to the server in the DMZ.
* **HTTPS (TCP 443):** Redirected to the server in the DMZ.

### 4.2. Static Firewall (ACLs)
Applied to the Backbone incoming interface (`FastEthernet 0/0.771`) with the following precedence order:
1. **Anti-Spoofing:** Blocking external packets with internal source IPs.
2. **ICMP:** Allowing `echo` and `echo-reply` for diagnostics.
3. **DMZ Access:** Allowing DNS (UDP/TCP 53) and HTTP/HTTPS traffic only to authorized servers.
4. **Router Protection:** Blocking direct access to the router, except for OSPF, DHCP, and VoIP traffic.
5. **Permit Any:** Allowing all other outgoing/passing traffic.

---

## 5. Testing and Verification

### 5.1. OSPF Verification
Execution of the `show ip route` command to confirm the learning of networks from terminals 2 and 3 via OSPF (marked with `O` or `O IA`).

### 5.2. Services Verification
* **DHCP:** Confirmation that PCs receive IP, Mask, and DNS automatically.
* **DNS/HTTP:** Successful access via browser to `www.terminal-5.rcomp-25-26-de-g4`.
* **VoIP:** Successful calls between phone `5001` and `5002`, and inter-terminal calls to prefix `2`.

---
**Responsible:** 1240906 (Terminal 5)