# RCOMP 2025-2026 Project 1 - Sprint 2 - Member 1240906 (Terminal 2)
===========================================

Este repositório contém os artefactos produzidos para o Sprint 2, focando-se na simulação lógica (Layer 2 e Layer 3) no Cisco Packet Tracer para o **Terminal 2** e a sua integração no backbone do campus, incluindo a saída para a Internet (NAT).

### Autor
- **Número de Aluno:** 1240906
- **Tarefa Atribuída:** T.2.3
- **Terminal:** 2 (Inclui Gateway de Saída)

---

## 1. Bloco de Endereços Atribuído à Equipa

Conforme o enunciado para a turma **2DE, Grupo 4**, a equipa dispõe do seguinte bloco IPv4:

| Parâmetro | Valor |
|---|---|
| Bloco da equipa | `10.62.128.0/17` |
| Intervalo total | 10.62.128.0 – 10.62.255.255 |
| **ISP Router IP** | `89.73.67.126/30` |

---

## 2. Metodologia de Endereçamento (VLSM)

O método utilizado foi o **VLSM (Variable Length Subnet Masking)**. O Terminal 2 foi alocado no bloco inicial da equipa, garantindo a gestão do backbone e a saída para a Internet através de NAT (Network Address Translation).

### Princípios aplicados
1. **Hierarquia de Sub-redes:** As máscaras foram calculadas para suportar as necessidades específicas de utilizadores, WiFi e Servidores.
2. **Saída Centralizada:** O Terminal 2 atua como o Gateway de saída para o ISP para os restantes terminais através da VLAN 771.
3. **NAT Overload:** Implementado para permitir que os endereços privados (RFC1918) acedam à rede pública.

---

## 3. Sub-redes do Terminal 2

As sub-redes abaixo foram implementadas no `T2_Router`:

| VLAN | Nome | Sub-rede | Máscara | Gateway |
|---|---|---|---|---|
| **771** | Backbone | 10.62.128.0/24 | 255.255.255.0 | 10.62.128.1 |
| **772** | Sw_DMZ | 10.62.130.136/29 | 255.255.255.248 | 10.62.130.137 |
| **773** | T2_Users | 10.62.132.0/22 | 255.255.252.0 | 10.62.132.1 |
| **774** | T2_WiFi | 10.62.136.0/23 | 255.255.254.0 | 10.62.136.1 |
| **775** | T2_VoIP | 10.62.144.0/23 | 255.255.254.0 | 10.62.144.1 |
| **776** | T2_Servers | 10.62.146.0/25 | 255.255.255.128 | 10.62.146.1 |

---

## 4. Configuração de Routing e NAT

A interface `FastEthernet0/0` do router funciona como **Router-on-a-stick**. A interface `FastEthernet0/1` estabelece a ligação WAN.

### Configuração de NAT:
* **Inside Interfaces:** VLANs 771, 772, 773, 774, 775, 776.
* **Outside Interface:** Fa0/1 (Ligação ao ISP).
* **Mecanismo:** `ip nat inside source list 1 interface FastEthernet0/1 overload`.

---

## 5. Arquitetura de Switching

A topologia segue o modelo hierárquico:
1. **IC (Intermediate Cross-connect):** Switch `T2_IC` (Core do terminal).
2. **HC (Horizontal Cross-connect):** Agregação de andares.
3. **CP (Consolidation Points):** Pontos de acesso final para os dispositivos.

### Configurações de Camada 2:
* **Trunking:** Implementado com encapsulamento `dot1q` em todos os uplinks entre switches e para o router.
* **Portfast:** Ativado nas portas de acesso (PCs e IP Phones) para convergência rápida.
* **Voice VLAN:** Configurada na VLAN 775 para coexistência de dados e voz no mesmo porto físico.

---

## 6. Testes e Verificação

### 6.1. Conetividade Interna
* **Inter-VLAN Routing:** Ping entre Laptop (VLAN 774) e Servidor (VLAN 776) com sucesso.
* **Voz sobre IP:** IP Phone alimentado e corretamente associado à VLAN 775.

### 6.2. Conetividade Externa (Internet)
* **NAT Verification:** Ping do PC DMZ (VLAN 772) e PC Outlets (VLAN 773) para o IP do ISP (`89.73.67.126`) com sucesso.
* **Rota por Defeito:** Verificação da `static route 0.0.0.0/0` via interface WAN.

### 6.3. Comandos de Verificação Utilizados
- `show ip interface brief` (Estado das subinterfaces).
- `show interfaces trunk` (Estado dos enlaces entre switches).
- `show ip nat translations` (Tabela de traduções NAT ativas).
- `show vlan brief` (Distribuição das portas de acesso).

---
**Responsável:** 1240906 (Terminal 2)