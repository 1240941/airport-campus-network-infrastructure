# RCOMP 2025-2026 Project 1 - Sprint 3 - Member 1240590 (Terminal 2)
===========================================

This document describes the Layer 3 implementations and network services performed at **Terminal 2** during Sprint 3, focusing on infrastructure automation, services, and security.

### Author
- **Student Number:** 1240590
- **Assigned Task:** T.3.2
- **Terminal:** 2

---

## 1. Dynamic Routing (OSPF)
In this phase, static routing was completely removed and replaced by the **OSPF (Open Shortest Path First)** protocol to ensure network scalability and convergence.

### 1.1. OSPF Areas and ISP Connection
The infrastructure was divided into areas to optimize control traffic:
* **Area 0 (Backbone):** Includes the Campus Backbone network (VLAN 771 - `10.62.128.0/24`).
* **Area 2 (Terminal 2):** Encompasses all internal networks of the terminal (VLANs 772 to 776).

The Terminal 2 router acts as an **ABR (Area Border Router)**, connecting Area 2 to Area 0. Additionally, since Terminal 2 is the gateway to the Internet, a static default route (`0.0.0.0 0.0.0.0 89.73.67.126`) was maintained, and the `default-information originate` command was used in OSPF to propagate this external route to the rest of the campus.

---

## 2. Network Services

### 2.1. DHCPv4
The router `T2_Router` was configured as the DHCP server for the internal networks:
* **Configured Pools:** `T2-Users`, `T2-WiFi`, and `T2-VoIP`.
* **Option 150:** Included in the VoIP pool was `option 150 ip 10.62.144.1` (Router IP on VLAN 775) to allow Cisco 7960 IP phones to download their configuration files via TFTP.

### 2.2. DNS and HTTP (Root Domain)
Terminal 2 is responsible for hosting the **Root DNS Server** for the entire campus:
* **Root Domain:** `rcomp-25-26-de-g4`.
* **DNS Server (ns):** Located in the DMZ (`10.62.146.10`). It is configured with A records for the local server (`server1`), CNAME aliases for `www`, `web`, and `dns`, and crucial **NS and Glue Records (A)** to delegate the subdomains `terminal-3` and `terminal-5` to the respective terminal DNS servers.
* **HTTP Server:** A second server (`server1` at `10.62.146.11`) was added to the DMZ to host the Terminal 2 web page.

---

## 3. VoIP (Cisco Telephony)
Implementation of the voice service using the Cisco 7960 model:
* **Numbering Plan:** Prefix **2** (e.g., `2001`, `2002`).
* **Dial-Peers:** Configured to forward calls to Terminal 3 (prefix 3, IP `10.62.128.3`) and Terminal 5 (prefix 5, IP `10.62.128.5`) through their respective Backbone IPs.
* **Switching:** Switch ports were configured with `switchport voice vlan 775` and data VLANs disabled on those specific ports.

---

## 4. Security and NAT

### 4.1. Static NAT
Port forwarding was configured to allow external access to the Terminal 2 web server:
* **HTTP (TCP 80):** Redirected from the Backbone interface (`10.62.128.1`) to the HTTP server in the DMZ (`10.62.146.11`).
* **HTTPS (TCP 443):** Redirected from the Backbone interface to the HTTP server in the DMZ.

### 4.2. Static Firewall (ACLs)
An extended named ACL (`T2-FIREWALL`) was applied to the Backbone incoming sub-interface (`FastEthernet 0/0.771`) with the following strict precedence order:
1. **Anti-Spoofing:** Blocking external packets claiming to originate from the internal network (`10.62.132.0/20`).
2. **ICMP:** Allowing `echo` and `echo-reply` for network diagnostics.
3. **DMZ Access:** Allowing DNS (UDP/TCP 53) to `10.62.146.10` and HTTP/HTTPS (TCP 80/443) traffic to the web server (`10.62.146.11`). All other traffic to the DMZ subnet is explicitly denied.
4. **Router Protection:** Blocking direct access to the router's Backbone IP (`10.62.128.1`), except for vital routing and service traffic (OSPF, DHCP, TFTP, and VoIP TCP 2000).
5. **Permit Any:** Allowing all other outgoing/passing traffic from the local networks to the Internet and other terminals.

---

## 5. Testing and Verification

### 5.1. OSPF and Routing Verification
* Execution of the `show ip route` command to confirm the learning of external networks via OSPF and the propagation of the default gateway.
* Ping tests to the ISP gateway (`89.73.67.125`/`126`) with 100% success rate to confirm external connectivity.

### 5.2. Services Verification
* **DHCP:** Confirmed laptops and PCs successfully received IP, Subnet Mask, and DNS (`10.62.146.10`).
* **DNS/HTTP:** Successful local access via browser to `www.rcomp-25-26-de-g4`.
* **VoIP:** Successful internal calls between local extensions `2001` and `2002`.
* **Firewall/NAT:** Verified HTTP access via the Backbone interface IP, while successfully blocking unauthorized spoofed pings.

---
**Responsible:** 1240590 (Terminal 2)