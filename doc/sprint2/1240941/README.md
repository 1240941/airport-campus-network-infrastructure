RCOMP 2025-2026 Project 1 - Sprint 2 - Member 1240941 folder
===========================================
(This folder is to be created/edited by the team member 1240941 only)

Este repositório contém os artefactos produzidos para o Sprint 2, focando-se na simulação lógica (Layer 2 e Layer 3) no Cisco Packet Tracer para o Terminal 3 e a sua integração no backbone do campus.

**Número de Aluno:** 1240941
**Tarefa Atribuída:** T.2.2
**Terminal: 3**

## 1. Bloco de Endereços Atribuído à Equipa
   Conforme o enunciado para a turma 2DE, Grupo 4, a equipa dispõe do seguinte bloco IPv4:
   
| Parâmetro       | Valor                           |
|-----------------|---------------------------------|
| Bloco da equipa | 10.62.128.0/17                  |
| Intervalo total | 10.62.128.0 – 10.62.255.255     |
| ISP Router IP   | 	89.73.67.126/30                |


## 2. Metodologia de Endereçamento (VLSM)
O método utilizado foi o VLSM (Variable Length Subnet Masking), otimizando o espaço de endereçamento para o Terminal 3.
* **Dimensionamento por Necessidade:** As máscaras foram ajustadas para os requisitos:
    * **Wi-fi:** 1500 nós $\rightarrow$ /21 (2048 IPs)
    * **Users:** 950 nós $\rightarrow$ /22 (1024 IPs)
    * **VoIP:** 350 nós $\rightarrow$ /23 (512 IPs)
    * **Servidores:** 150 nós $\rightarrow$ /24 (256 IPs)
* **Segurança:** Implementação de Voice VLAN para isolar tráfego de voz e DMZ para servidores.

## 3. Sub-redes do Terminal 3
Cálculo final das sub-redes aplicadas ao T3_L1_Router:

| VLAN  | Nome      | Nós Nec. | Sub-rede     | Máscara         | Gateway       |
|-------|-----------|----------|--------------|-----------------|---------------|
| 777	  | t3-users  | 	950	    | 10.62.148.0  | 	255.255.252.0  | 	10.62.148.1  |
|778	|t3-wifi	|1500	|10.62.160.0	|255.255.248.0	|10.62.160.1|
|779	|t3-voip	|350	|10.62.144.0|	255.255.254.0	|10.62.144.1|
|780	|t3-servers	|150	|10.62.146.0|	255.255.255.0	|10.62.146.1|

## 4. Configuração das Subinterfaces do T3-Router
A interface FastEthernet0/0 do router opera em modo Router-on-a-stick:

| Subinterface | VLAN |	Endereço IP	| Máscara |	Função |
|--------------|------|-------------|---------|--------|
|Fa0/0.771|	771	|10.62.128.3|	255.255.255.0|	Backbone Interface|
|Fa0/0.777|	777	|10.62.148.1|	255.255.252.0|	Gateway Outlets Users|
|Fa0/0.778|	778	|10.62.160.1|	255.255.248.0	|Gateway Wi-Fi|
|Fa0/0.779|	779|	10.62.144.1	|255.255.254.0|	Gateway VoIP (DHCP Opt 150)|
|Fa0/0.780|	780	|10.62.146.1|	255.255.255.0|	Gateway DMZ Servidores|


## 5. Tabela de Routing Estático do T3-Router
As rotas abaixo foram configuradas para permitir a comunicação bidirecional entre o Terminal 3 e o restante campus através do backbone (VLAN 771):

|Destino|Máscara|Next-hop|Função|
|------|--------|--------|------|
|10.62.128.2	|255.255.255.255	|(Direto)	|IP do Router T2 (Saída Internet)|
|10.62.128.5	|55.255.255.255	|Direto)	|IP do Router T5|
|10.62.224.0|	255.255.248.0|	10.62.128.5	|Rede de Users do Terminal 5|
|10.62.192.0|	255.255.224.0|	10.62.128.5	Rede Wi-Fi do Terminal 5|
|0.0.0.0|	0.0.0.0|	10.62.128.2	|Default Route (Internet via T2)|


## 6. Serviços de Voz e DHCP
Um dos marcos deste Sprint foi a implementação do serviço de telefonia IP:
* **DHCP Pool (VOIP_T3):** Configurado com option 150 ip 10.62.144.1 para provisionamento automático.
* **Telephony Service:** Ativação do SCCP no Router para gestão de ephones.
* **Resultados:** Atribuição bem-sucedida do número 1001 ao IP Phone via porta de Consolidation Point (CP).

## 7. Arquitetura de Switching
* **Uplinks:** Conexão entre IC e HC via Fibra Ótica Multimodo (OS4).
* **Acesso:** Portas configuradas com switchport voice vlan 779 e spanning-tree portfast para garantir convergência rápida e QoS básico para voz.
* **VTP:** Operando em modo Client sob o domínio rc2526deg4.

## 8. Testes e Verificação (Resultados Reais)
1. **Conetividade VoIP:** O telefone registou-se no Router e obteve o IP 10.62.144.2 (via show ip dhcp binding).
2. **Tabela MAC:** Verificação no Switch CP da coexistência de dispositivos de dados e voz na mesma porta física (VLAN 777 e 779).
3. **Routing Externo:** Pings bem-sucedidos para o T2-Router (10.62.128.2) e T5-Router (10.62.128.5).
4. **Comandos de Sucesso:**
    * **show ephone** $\rightarrow$ Status: REGISTERED
    * **show ip route** $\rightarrow$ Rotas estáticas via Backbone ativas.