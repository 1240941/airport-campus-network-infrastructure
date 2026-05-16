# RCOMP 2025-2026 Project 1 - Sprint 3 - Member 1240941 (Terminal 3)
===========================================

This document describes the Layer 3 implementations and network services performed at **Terminal 3** during Sprint 3, focusing on infrastructure automation, services, and security.

### Author
- **Student Number:** 1240941
- **Assigned Task:** T.3.2
- **Terminal:** 3

---

## 1. Dynamic Routing (OSPF)
In this phase, static routing was completely removed and replaced by the **OSPF (Open Shortest Path First)** protocol to ensure network scalability and convergence.

### 1.1. OSPF Areas
The infrastructure was divided into areas to optimize control traffic:
* **Area 0 (Backbone):** Includes the Campus Backbone network (VLAN 771 - `10.62.128.0/24`).
* **Area 3 (Terminal 3):** Encompasses all internal networks of the terminal (VLANs 777, 778, 779, and 780).

The Terminal 3 router acts as an **ABR (Area Border Router)**, connecting Area 3 to Area 0.

---

## 2. Network Services

### 2.1. DHCPv4
The router `T3_L1_Router` was configured as the DHCP server for the internal networks:
* **Configured Pools:** `t3-users`, `t3-wifi`, and `VOIP_T3`.
* **Option 150:** Included in the VoIP pool was `option 150 ip 10.62.144.1` (Router IP) to allow Cisco 7960 IP phones to download their configuration files via TFTP.

### 2.2. DNS and HTTP
The local domain hierarchy was established to integrate with the campus tree:
* **Local Domain:** `terminal-3.rcomp-25-26-de-g4`.
* **DNS Server (ns):** Located in the DMZ (`10.62.146.2`), configured with A records for `server1` and CNAME aliases for `www`, `web`, and `dns`.
* **HTTP Server:** A second server was added to the DMZ (`10.62.146.3`) to host the terminal's web page.

---

## 3. VoIP (Cisco Telephony)
Implementation of the voice service using the Cisco 7960 model:
* **Numbering Plan:** Prefix **3** (e.g., `3001`, `3002`) was assigned to Terminal 3.
* **Dial-Peers:** Configured to forward calls to Terminal 2 (prefix 2) and Terminal 5 (prefix 5) through their respective Backbone IPs.
* **Switching:** Switch ports were configured with `switchport voice vlan 779`, and the data VLAN was disabled on those ports.

---

## 4. Security and NAT

### 4.1. Static NAT
Port forwarding was configured to allow external access to DMZ services:
* **HTTP (TCP 80):** Redirected from the Backbone IP (`10.62.128.3`) to the web server in the DMZ (`10.62.146.3`).
* **HTTPS (TCP 443):** Redirected from the Backbone IP to the web server in the DMZ.

### 4.2. Static Firewall (ACLs)
Applied to the Backbone incoming interface (`FastEthernet 0/0.771`) with the following precedence order:
1. **Anti-Spoofing:** Blocking external packets with internal source IPs.
2. **ICMP:** Allowing `echo` and `echo-reply` for diagnostics.
3. **DMZ Access:** Allowing DNS (UDP/TCP 53) and HTTP/HTTPS traffic only to authorized servers.
4. **Router Protection:** Blocking direct access to the router, except for OSPF, DHCP, and VoIP traffic.
5. **Permit Any:** Allowing all other outgoing or passing traffic.

---

## 5. Testing and Verification

### 5.1. OSPF Verification
Execution of the `show ip route` command confirmed the learning of networks from terminals 2 and 5 via OSPF, marked as `O` or `O IA` in the routing table.

### 5.2. Services Verification
* **DHCP:** Confirmation that terminal devices receive IP, Mask, and DNS automatically.
* **DNS/HTTP:** Successful access via browser to `www.terminal-3.rcomp-25-26-de-g4`.
* **VoIP:** Successful internal calls between extensions `3001` and `3002`, and inter-terminal calls to prefixes `2` and `5`.

---
**Responsible:** 1240941 (Terminal 3)