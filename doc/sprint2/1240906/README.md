RCOMP 2025-2026 Project 1 - Sprint 2 - Member 1240906 folder
===========================================
# Terminal 5 - Network Implementation (Sprint 2)

## 1. Visão Geral
Este módulo contém a simulação em Packet Tracer do **Terminal 5**, desenhada de acordo com o planeamento do Grupo 4 (Turma 2DE). A topologia segue uma estrutura hierárquica para suportar utilizadores, rede Wi-Fi, VoIP e uma DMZ de servidores.

## 2. Nomenclatura dos Equipamentos
Seguindo as normas de decisão técnica do grupo, os equipamentos foram renomeados da seguinte forma:
* **Router:** `T5_L1_Router`
* **Switch Core (IC):** `T5_L1_IC1`
* **Switches de Acesso (HC):** `T5_L1_HC1` (Rede Cabo/VoIP) e `T5_L1_HC2` (Rede Wi-Fi).

## 3. Endereçamento Lógico (VLANs & IPv4)
As sub-interfaces foram configuradas no router seguindo o modelo Router-on-a-Stick:

| VLAN | Nome | Sub-interface | Gateway | Máscara |
| :--- | :--- | :--- | :--- | :--- |
| **781** | T5-Users | Fa0/0.781 | 10.62.144.1 | 255.255.252.0 |
| **782** | T5-WiFi | Fa0/0.782 | 10.62.128.1 | 255.255.240.0 |
| **783** | T5-VoIP | Fa0/0.783 | 10.62.148.1 | 255.255.254.0 |
| **784** | T5-Servers| Fa0/0.784 | 10.62.150.1 | 255.255.255.192 |

## 4. Configuração de Layer 2
* **VTP Domain:** `rc2526deg4` (Mode: Client/Transparent)
* **Trunking:** Configurado nas interfaces Gigabit entre o Router e o IC, e nas interfaces FastEthernet entre o IC e os HCs.
* **Port Fast:** Ativado nas portas de acesso para convergência rápida.

## 5. Testes de Conetividade
Foram realizados testes de ping (ICMP) com sucesso entre:
1. PC (VLAN 781) ↔ Router Gateway.
2. PC (VLAN 781) ↔ Server (VLAN 784).
3. Laptop Wi-Fi (VLAN 782) ↔ Server (VLAN 784).

---