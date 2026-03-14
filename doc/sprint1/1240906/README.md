RCOMP 2025-2026 Project 1 - Sprint 1 - Member 1240906 folder
===========================================

# Tarefa T.1.3 - Projeto de Cablagem Estruturada - Terminal 5

**Número de Aluno:** 1240906
**Sprint:** 1
**Data:** 2026-02-26
**Edifício:** Terminal 5 (T5)
**Pisos Abrangidos:** Level 0 (Arrivals) e Level 2 (Departures)

---

## 1. Introdução

Este documento apresenta o projeto de cablagem estruturada para os pisos 0 (Arrivals) e 2 (Departures) do Terminal 5. O design da rede foi elaborado segundo as normas ISO/IEC 11801 e EN 50173, orientando-se pelas seguintes premissas técnicas e de dimensionamento:

* **Norma de terminação:** T568B.
* **Cablagem Horizontal:** Cobre no mínimo CAT7, com lances estritamente limitados a um máximo de 90 metros.
* **Backbones:** Fibra ótica OM4, garantindo ligações de alta velocidade, maior largura de banda e tolerância a falhas.
* **Armários de Telecomunicações:** Aplicação de 100% de sobredimensionamento para acomodar futuras expansões de hardware.

---

## 2. Metodologia de Desenvolvimento (Bottom-Up)

Conforme estabelecido no guião da disciplina, o projeto foi desenvolvido utilizando a abordagem *bottom-up* (de baixo para cima), seguindo as etapas estruturadas:

### Step 1: Cálculo de Tomadas (Network Outlets)

**Critérios utilizados:**
1. **Número Standard:** 2 tomadas por cada 10 m² (ou fração) como base, garantindo flexibilidade.
2. **Access Points (Wi-Fi):** 1 AP por cada 50m de diametro de área.
3. **Requisitos Especiais:** - Paredes exteriores: O Level 0 do Terminal 5 não requer tomadas nas paredes exteriores, no entanto no Level 2 já necessita 1 outlet a cada 5 metros.
   - Salas sem tomadas: Conforme especificado no enunciado.


#### LEVEL 0

| Room Nº | Width(m) | Length(m) | Area(m2) | Total Outlets |
|:-------:|:--------:|:---------:|:--------:|:-------------:|
|  5.0.1  |   10,3   |   10,4    |   107,1  |       0       |
|  5.0.2  |   10,3   |   10,4    |   107,1  |       0       |
|  5.0.3  |   38,5   |   11,3    |   435,1  |      87       |
|  5.0.4  |   14,0   |   22,5    |   315,0  |      63       |
|  5.0.5  |   14,0   |   22,5    |   315,0  |      63       |
|  5.0.6  |   14,0   |   25,3    |   354,2  |      71       |
|  5.0.7  |   14,0   |   28,1    |   393,4  |      79       |
|  5.0.8  |   14,0   |   25,2    |   352,8  |      71       |
|  5.0.9  |   14,0   |   22,4    |   313,6  |      63       |
|  5.0.10 |   31,2   |   13,9    |   433,7  |      87       |
|  5.0.11 |   28,1   |   12,7    |   356,9  |      71       |
|  5.0.12 |   28,1   |   12,7    |   356,9  |       0       |
|  5.0.13 |   28,1   |   12,7    |   356,9  |       0       |
|  5.0.14 |   28,4   |   13,7    |   389,1  |      88       |
|  5.0.15 |   15,9   |   24,8    |   394,3  |      89       |
|  5.0.16 |   13,1   |   27,9    |   365,5  |       0       |
|  5.0.17 |   13,1   |   25,1    |   328,8  |       0       |
|  5.0.18 |   10,3   |   10,4    |   107,1  |       0       |
|  5.0.19 |   33,8   |   14,1    |   476,6  |      95       |
|  5.0.20 |   39,5   |   14,1    |   557,0  |     111       |
|  5.0.21 |   27,5   |   14,1    |   387,8  |      78       |
|  5.0.22 |   10,3   |   10,4    |   107,1  |       0       |

#### LEVEL 2

| Room Nº | Width(m) | Length(m) | Area(m2) | Total Outlets |
|:-------:|:--------:|:---------:|:--------:|:-------------:|
|  5.2.1  |   10,3   |   10,4    |   107,1  |       0       |
|  5.2.2  |   10,3   |   10,4    |   107,1  |       0       |
|  5.2.3  |   14,1   |   16,9    |   238,3  |      48       |
|  5.2.4  |   14,1   |   16,9    |   238,3  |      48       |
|  5.2.5  |   14,1   |   22,2    |   313,0  |      63       |
|  5.2.6  |   28,4   |   13,7    |   389,1  |      78       |
|  5.2.7  |   16,0   |   24,8    |   396,8  |      79       |
|  5.2.8  |   14,1   |   30,2    |   425,8  |      85       |
|  5.2.9  |   14,1   |   15,6    |   220,0  |      44       |
|  5.2.10 |   15,4   |   31,2    |   480,5  |      96       |
|  5.2.11 |   15,4   |   42,1    |   648,3  |     130       |
|  5.2.12 |   15,4   |   33,6    |   517,4  |     103       |
|  5.2.13 |   15,4   |   38,7    |   596,0  |     119       |
|  5.2.14 |   16,8   |   19,9    |   334,3  |      67       |
|  5.2.15 |   16,8   |   36,0    |   604,8  |     121       |
|  5.2.16 |   28,4   |   13,7    |   389,1  |      78       |
|  5.2.17 |   16,0   |   24,8    |   396,8  |      79       |
|  5.2.18 |   12,7   |   27,1    |   344,2  |       0       |
|  5.2.19 |   13,8   |   24,9    |   343,6  |       0       |
|  5.2.20 |   28,9   |   13,6    |   393,0  |       0       |
|  5.2.21 |   28,9   |   13,6    |   393,0  |       0       |
|  5.2.22 |   10,3   |   10,4    |   107,1  |       0       |
|  5.2.23 |   33,7   |   14,0    |   471,8  |      94       |
|  5.2.24 |   39,5   |   14,0    |   553,0  |     111       |
|  5.2.25 |   27,5   |   14,0    |   385,0  |      77       |
|  5.2.26 |   10,3   |   10,4    |   107,1  |       0       |


###Outlets totais:
-Level 0:1116+48 AP
-Level 2:1520+48Ap
-Total: 2732
---

### Step 2: Posicionamento das Tomadas (Floor Plans)

Após o cálculo quantitativo do número de tomadas (Step 1), procedeu-se ao seu posicionamento estratégico sobre as plantas fornecidas.A distribuição das tomadas obedeceu a uma lógica de senso comum para garantir a cobertura total e eficiente das áreas:

* **Salas Fechadas (Standard):** As tomadas foram distribuídas de forma simétrica e uniforme ao longo do perímetro das paredes das salas.
* **Pontos de Acesso Wi-Fi (Access Points):** As tomadas destinadas aos APs não foram esquecidas.Foram planeadas para serem instaladas no teto falso (a 4 metros de altura), distribuídas numa disposição geométrica em grelha para garantir uma cobertura wireless total e sem zonas de sombra, cumprindo o rácio planeado de 1 AP por cada 50 m de diametro.


### Step 3: Localização dos Cross-Connects (HC e IC)

O Terminal 5 possui dimensões excecionais (aproximadamente 400x150 metros).

Assim, a estratégia adotada divide cada piso em 4 quadrantes, aproveitando as salas técnicas localizadas nas extremidades do edifício, que contêm acesso direto às vias verticais (assinaladas a amarelo nas plantas):

* **Distribuidor de Edifício (IC - Intermediate Cross-Connect):** * Ficará alojado no **Level 0, Sala 1**. A escolha desta sala no piso térreo deve-se à proximidade com a passagem técnica subterrânea (a apenas 3 metros de profundidade), facilitando a ligação do IC ao *Campus Backbone*.
* **Distribuidores Horizontais (HCs) - Level 0:** * 4 HCs instalados nas **Salas 1, 2, 18 e 22**. (O HC da Sala 1 partilha o bastidor com o IC).
* **Distribuidores Horizontais (HCs) - Level 2:** * 4 HCs instalados nas salas técnicas correspondentes(salas 1, 2, 22, 26) nos cantos do edifício, alinhados verticalmente com os do piso inferior para facilitar a passagem de backbones.

### Step 4 & 5: Vias de Cabos (Pathways) e Tipos de Cabos
O projeto combina calhas de chão e vias verticais para o encaminhamento do Backbone , utilizando Fibra Ótica OM4 para interligar as salas técnicas a distâncias mais longas. A distribuição horizontal flui através dos tetos falsos até aos utilizadores e Access Points. Para estas ligações finais, empregam-se cabos de cobre CAT7, o que garante segurança contra interferências aeroportuárias e cumpre rigorosamente o limite normativo de 90 metros de comprimento.
Cabo de Cobre CAT7: Foi escolhido por ser o requisito mínimo do projeto para garantir ligações de alta velocidade nas distâncias curtas até 90 metros.
Fibra Ótica OM4 (Multimodo): A fibra multimodo foi selecionada para o Backbone porque ultrapassa os limites de distância do cobre e oferece uma enorme largura de banda para interligar as salas técnicas do terminal.
### Step 6: Inventário de Hardware

Inventory Level 2
| Item | Descrição Técnica | Quantidade / Total |
| :--- | :--- | :--- |
| **CPs** | Pontos de Consolidação  | 33 unidades |
| **Tomadas** | Outlets | 1 568 unidades |
| **AP** | Access Points  | 48 unidades |
| **Metros de Cobre** | Cabo CAT7  | ~63 910 m |
| **Metros de Fibra** | Cabo OM4 Multimodo  | ~2 145 m |

Inventory Level 0
| Item | Descrição Técnica | Quantidade / Total |
| :--- | :--- | :--- |
| **CPs** | Pontos de Consolidação  | 22 unidades |
| **Tomadas** | Outlets | 1 146 unidades |
| **AP** | Access Points  | 48 unidades |
| **Metros de Cobre** | Cabo CAT7  | 44 000 m |
| **Metros de Fibra** | Cabo OM4 Multimodo  | 2 525 m |


Inventory Total:
| Item | Descrição Técnica | Quantidade / Total |
| :--- | :--- | :--- |
| **CPs** | Pontos de Consolidação | 55 unidades |
| **Tomadas** | Outlets | 2 714 unidades |
| **AP** | Access Points | 96 unidades |
| **Metros de Cobre** | Cabo CAT7 | 107 910 m |
| **Metros de Fibra** | Cabo OM4 Multimodo | 4 670 m |