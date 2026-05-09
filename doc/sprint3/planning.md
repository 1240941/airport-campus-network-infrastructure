# RCOMP 2025-2026 Project 1 - Sprint 3 planning
==================================================
### Sprint master: 1240906 & 1240941 ###
(This file is to be created/edited by the sprint masters only)

## 1. Sprint's backlog ##
The goal of this sprint is the transition to a dynamic, server-oriented, and secure network infrastructure:
* **Dynamic Routing:** Implementation of OSPF across the entire infrastructure to replace the previously used static routing.
* **IP Services:** Configuration of DHCPv4 servers (dynamic assignment) and DNS (inter-terminal domain hierarchy).
* **Voice over IP (VoIP):** Implementation of IP telephony services (Cisco Telephony) with inter-terminal numbering and forwarding.
* **Web Services:** Adding a second server to each DMZ to host HTTP pages, and configuring static NAT for external access.
* **Security:** Implementation of a Static Firewall (ACLs) to protect the DMZ networks and the router of each terminal.

## 2. Technical decisions and coordination ##

To ensure full interoperability between terminals in the final `campus.pkt` file, the following cross-cutting technical decisions were made:

**Packet Tracer version to be used:**
* 9.0.0.810

**2.1. OSPF Dynamic Routing (Replacing Static Routing):**
The network will be configured as an OSPF domain divided into logical areas:
* **Area 0 (Backbone):** Encompasses only the Campus Backbone network (VLAN 771 - 10.62.128.0/24).
* **Terminal 2:** OSPF Area 2 (Includes all subnets within the 10.62.132.0/20 block).
* **Terminal 3:** OSPF Area 3 (Includes all subnets within the 10.62.148.0/20 block).
* **Terminal 5:** OSPF Area 5 (Includes all subnets within the 10.62.192.0/18 block).
* **Default Route:** The Terminal 2 Router must inject the default route (Internet) into the OSPF domain using the `default-information originate` command.

**2.2. VoIP Numbers and Prefixes (Dial Plan):**
To allow calls between terminals, each will have a unique prefix:
* **Terminal 2:** Prefix `2` | Number range: `2001-2099`.
* **Terminal 3:** Prefix `3` | Number range: `3001-3099`.
* **Terminal 5:** Prefix `5` | Number range: `5001-5099`.
* *Coordination Note:* All routers must use `dial-peer voice` commands pointing to the Backbone IPs of the other routers to ensure call forwarding.

**2.3. DNS Domain Tree:**
The root domain will be based on the team's repository name:
* **Root Domain:** `rcomp-25-26-de-g4`.
* **Terminal 2 DNS:** `ns.rcomp-25-26-de-g4` (Static IP in T2 DMZ).
* **Terminal 3 DNS:** `ns.terminal-3.rcomp-25-26-de-g4` (Static IP in T3 DMZ).
* **Terminal 5 DNS:** `ns.terminal-5.rcomp-25-26-de-g4` (Static IP in T5 DMZ).
* *Coordination Note:* The T2 DNS server will have *glue records* for the T3 and T5 Name Servers (NS). T3 and T5 NS will use the T2 NS IP as a forwarder/root.

**2.4. Local Terminal Services:**
* **DHCPv4:** Each router will provide DHCP for its respective User, Wi-Fi, and VoIP networks. The VoIP pool must include `option 150 ip [Router IP]`.
* **Static NAT:** Redirection of TCP ports 80 (HTTP) and 443 (HTTPS) from the Backbone interface to the local DNS server IP in each terminal's DMZ.
* **Firewall (ACLs):** This must be the final task configured, implementing strict filtering (Anti-spoofing > Permit ICMP > Permit DNS/HTTP for DMZ > Deny traffic to the router except DHCP/OSPF/VoIP/NAT > Permit IP any any).

## 3. Subtasks assignment ##
* **1240590 (Terminal 2) - Task T.3.1:** Update T2 simulation, including Default Route injection in OSPF and Root DNS configuration.
* **1240941 (Terminal 3) - Task T.3.2:** Update T3 simulation and take responsibility for the final integration of all files into the global `campus.pkt`.
* **1240906 (Terminal 5) - Task T.3.3:** Update T5 simulation, implementing OSPF (Area 5), VoIP, local DNS, NAT, and ACLs.

## 4. Sprint 2 Corrections ##
* **Member 1240906:** Update Router and Switch hostnames to comply with the `tN_lN_devicename` format before final integration.
* **All Members:** Ensure all static routes are removed (`no ip route ...`) before configuring the OSPF protocol to avoid conflicts in the global routing table.