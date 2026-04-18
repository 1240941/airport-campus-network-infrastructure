# RCOMP 2025-2026 Project 1 - Sprint 2 - Member 1240906 (Terminal 5)
===========================================

Este repositório contém os artefactos produzidos para o Sprint 2, focando-se na simulação lógica (Layer 2 e Layer 3) no Cisco Packet Tracer para o **Terminal 5** e a sua integração no backbone do campus.

### Autor
- **Número de Aluno:** 1240906
- **Tarefa Atribuída:** T.2.3
- **Terminal:** 5

---

## 1. Bloco de Endereços Atribuído à Equipa

Conforme o enunciado para a turma **2DE, Grupo 4**, a equipa dispõe do seguinte bloco IPv4:

| Parâmetro | Valor |
|---|---|
| Bloco da equipa | `10.62.128.0/17` |
| Intervalo total | 10.62.128.0 – 10.62.255.255 |
| ISP Router IP | 89.73.67.126/30 |

---

## 2. Metodologia de Endereçamento (VLSM)

O método utilizado foi o **VLSM (Variable Length Subnet Masking)**. O Terminal 5 foi alocado no bloco superior do grupo (`10.62.192.0/18`), permitindo suportar o elevado volume de tomadas (2.714) e utilizadores Wi-Fi planeados no Sprint 1.

### Princípios aplicados
1. **Dimensionamento por Necessidade:** As máscaras foram ajustadas para os 4000 utilizadores Wi-Fi e 1900 utilizadores de cabo previstos.
2. **Não sobreposição:** As sub-redes seguem a ordem decrescente de tamanho para evitar fragmentação do bloco `/18`.
3. **Coordenação de Grupo:** A VLAN 771 (Backbone) e a VLAN 772 (DMZ Switches) foram reservadas para interoperabilidade entre todos os terminais.

---

## 3. Sub-redes do Terminal 5

As sub-redes abaixo foram calculadas e implementadas no `T5_Router`:

| VLAN | Nome | Nós Nec. | Sub-rede | Máscara | Gateway |
|---|---|---|---|---|---|
| **782** | t5-wifi | 4000 | 10.62.192.0/19 | 255.255.224.0 | 10.62.192.1 |
| **781** | t5-users | 1900 | 10.62.224.0/21 | 255.255.248.0 | 10.62.224.1 |
| **783** | t5-voip | 500 | 10.62.232.0/22 | 255.255.252.0 | 10.62.232.1 |
| **784** | t5-servers| 200 | 10.62.236.0/24 | 255.255.255.0 | 10.62.236.1 |

---

## 4. Configuração das Subinterfaces do T5-Router

A interface `FastEthernet0/0` do router Cisco 2811 foi configurada com subinterfaces lógicas (**Router-on-a-stick**) para permitir o encaminhamento inter-VLAN.

| Subinterface | VLAN ID | Endereço IP | Máscara | Função |
|---|---|---|---|---|
| Fa0/0.771 | 771 | 10.62.128.5 | 255.255.255.0 | Interface no Campus Backbone |
| Fa0/0.781 | 781 | 10.62.224.1 | 255.255.248.0 | Gateway Outlets Utilizadores |
| Fa0/0.782 | 782 | 10.62.192.1 | 255.255.224.0 | Gateway Rede Wi-Fi |
| Fa0/0.783 | 783 | 10.62.232.1 | 255.255.252.0 | Gateway Rede VoIP |
| Fa0/0.784 | 784 | 10.62.236.1 | 255.255.255.0 | Gateway DMZ de Servidores |

---

## 5. Tabela de Routing Estático do T5-Router

Para permitir a comunicação entre terminais, foram configuradas rotas estáticas apontando para os vizinhos no backbone:

| Destino | Máscara | Next-hop | Rede |
|---|---|---|---|
| 10.62.128.0 | 255.255.240.0 | 10.62.128.2 | Terminal 2 |
| 10.62.144.0 | 255.255.240.0 | 10.62.128.3 | Terminal 3 |
| 0.0.0.0 | 0.0.0.0 | 10.62.128.2 | Rota por omissão (Internet via T2) |

---

## 6. Arquitetura de Switching e Hardware

A topologia simula a hierarquia física projetada para o Terminal 5 (Pisos 0 e 2):

1. **IC (Intermediate Cross-connect):** Switch `T5_L1_IC1` agrega o tráfego de todos os pisos.
2. **HC (Horizontal Cross-connect):** 8 switches de acesso (4 por piso) distribuídos para respeitar o limite de 90m do cabo CAT7.
3. **CP (Consolidation Points):** Conforme requisito da professora, cada HC serve 3 CPs representativos (ex: `CP_5.0.1`, `CP_5.2.1`).

### Cablagem Simulada:
- **Backbone (IC ↔ HC):** Fibra Ótica OM4 (modo Trunk).
- **Horizontal (HC ↔ CP ↔ End Device):** Cabo de Cobre CAT7 (modo Access).

---

## 7. Configurações de Camada 2

* **VTP (VLAN Trunking Protocol):** Domínio `rc2526deg4` em modo *Client* para os switches de acesso, garantindo a consistência das VLANs em todo o terminal.
* **VLAN 772 (Switches DMZ):** Implementada como uma rede de gestão isolada (`10.62.129.0/23`), sem gateway no router para fins de segurança.

---

## 8. Testes e Verificação

### 8.1. Conetividade Interna
* **Ping PC-User (VLAN 781) -> Server (VLAN 784):** Sucesso (Valida routing inter-VLAN).
* **Ping Laptop-WiFi (VLAN 782) -> Gateway (10.62.192.1):** Sucesso.

### 8.2. Conetividade Externa
* **Ping T5-Router -> T2-Router (10.62.128.2):** Sucesso através da VLAN 771.
* **Ping T5-Router -> Internet (89.73.67.126):** Sucesso via Terminal 2.

### 8.3. Comandos de Verificação
- `show ip route` (Validação das rotas estáticas).
- `show interfaces trunk` (Validação dos uplinks de fibra).
- `show vlan brief` (Validação da atribuição de portas nos CPs).

---
**Responsável:** 1240906 (Terminal 5)