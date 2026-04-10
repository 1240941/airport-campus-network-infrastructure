RCOMP 2025-2026 Project 1 - Sprint 2 planning
==================================================
### Sprint master: 1240941 ###
(This file is to be created/edited by the sprint master only)
# 1. Sprint's backlog #
   T.2.1: Development of a layer two and layer three Packet Tracer simulation for Terminal 2 encompassed floors, the campus backbone, and including the internet connection .
   T.2.2: Development of a layer two and layer three Packet Tracer simulation for Terminal 3 encompassed floors and the campus backbone. Integration of every member’s Packet Tracer simulation into a single simulation (campus.pkt).
   T.2.3: Development of a layer two and layer three Packet Tracer simulation for Terminal 5 encompassed floors and the campus backbone .
# 2. Technical decisions and coordination # 
   All technical decisions below were taken to ensure that individual .pkt files can be integrated without conflicts into the final simulation .
   
**Packet Tracer version to be used:**
   * 9.0.0.810

   **Devices naming:**
   * tN_lN_devicename (Ex: T2_L1_HC1, T3_L1_IC)
   * Hostnames must have no spaces

   **VLAN IDs to be used (Mandatory range: 771 to 791):**
   * Campus backbone: 771
   * Switches DMZ: 772
   * Terminal 2: 773 (User), 774 (Wi-Fi), 775 (VoIP), 776 (Servers)
   * Terminal 3: 777 (User), 778 (Wi-Fi), 779 (VoIP), 780 (Servers)
   * Terminal 5: 781 (User), 782 (Wi-Fi), 783 (VoIP), 784 (Servers)
   * Note: All VLANs must be defined in every switch's database.

   **VTP Domain name:**
   * rc2526deg4
   
   **IPv4 Addressing (Team block: 10.62.128.0/17):**
   * Campus Backbone: 10.62.128.0/24 (Router IPs: 10.62.128.1, .2, .3, etc.)
   * Switches DMZ: 10.62.129.0/23 (Isolated management network)
   * Terminal 2 range: 10.62.132.0/20 (ISP Router: 89.73.67.126/30)
   * Terminal 3 range: 10.62.148.0/20
   * Terminal 5 range: 10.62.192.0/18
   * Gateway Rule: For each terminal, use the first valid IP of the subnet for the router interface (e.g., 10.62.x.1).
## 3. Subtasks assignment ##
   * 1240590 - Develop the network simulation for Terminal 2 (Task T.2.1).
   * 1240941 - Develop the network simulation for Terminal 3 and perform the final integration of all terminals into campus.pkt (Task T.2.2).
   * 1240906 - Develop the network simulation for Terminal 5 (Task T.2.3).
## 4. Sprint 1 Corrections ##
   (List here tasks from Sprint 1 that were not "Totally implemented" and need fixing in this sprint)
   * Member [Number] - Fix [Issue from Sprint 1].