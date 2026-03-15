# Tarefa T.1.1 - Projeto de Cablagem Estruturada - Terminal 2

**Número de Aluno:** 1240590  
**Sprint:** 1  
**Data:** 2026-03-15  
**Edifício:** Terminal 2 (T2)  
**Pisos Abrangidos:** Level 1 (Arrivals) e Level 4 (Departures)

---

## 1. Introdução

Este documento apresenta o projeto de cablagem estruturada do Terminal 2, abrangendo os pisos Level 1 e Level 4, incluindo o campus backbone. O projeto foi desenvolvido com base no enunciado e nos conteúdos teórico-práticos da unidade curricular, considerando a infraestrutura existente no edifício, os limites do horizontal cabling, a distribuição dos cross-connects e a necessidade de cobertura Wi-Fi em ambos os pisos.

### Decisões técnicas adotadas
- **Norma de terminação:** T568B
- **Cablagem horizontal:** cobre CAT7
- **Backbone de edifício/campus:** fibra ótica
- **Cobertura Wi-Fi:** access points distribuídos no teto falso
- **Critério de outlets por área:** 2 outlets por cada 10 m² (ou fração), respeitando o mínimo de 2 por work area

---

## 2. Requisitos do enunciado – Level 1

- Salas com standard number of network outlets: **1, 2, 3, 4, 5, 7 e 8**
- Salas sem outlets obrigatórios: **6, 9, 10, 11 e 12**
- Salas aptas para infraestrutura: **6, 11 e 12**
- **1 outlet ISO 8877 a cada 5 m** na parede direita e na parede inferior

### Requisitos do enunciado – Level 4

- Salas com standard number of network outlets: **1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13 e 14**
- Salas sem outlets obrigatórios: **8, 15, 16, 17 e 18**
- Salas aptas para infraestrutura: **8, 17 e 18**
- **1 outlet ISO 8877 a cada 5 m** na parede direita e na parede inferior

---

## 3. Critérios de dimensionamento

- Mínimo de **2 outlets por work area**
- Regra de **2 outlets por cada 10 m²**
- Distribuição uniforme dos outlets nas salas
- Outlets adicionais para access points Wi-Fi
- Comprimento máximo do horizontal cabling: **90 m**
- Distância em linha reta entre HC e outlet: **inferior a 80 m**
- Backbone em fibra ótica entre pisos e ligação ao exterior
- Utilização de **CPs** em zonas com elevada densidade de outlets

---

## 4. Medições e cálculo das áreas – Level 1

| Sala | Largura (m) | Comprimento (m) | Área (m²) | Nº of Outlets |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 12,96 | 26,72 | 346,22 | 70 |
| 2 | 12,96 | 21,86 | 283,24 | 58 |
| 3 | 12,96 | 34,01 | 440,67 | 90 |
| 4 | 12,96 | 39,27 | 508,84 | 102 |
| 5 | 12,96 | 33,40 | 432,80 | 88 |
| 7 | 16,80 | 27,94 | 469,56 | 94 |
| 8 | 16,80 | 27,94 | 469,56 | 94 |

### Outlets adicionais nas paredes exteriores – Level 1

De acordo com o enunciado, foi considerado **1 outlet ISO 8877 a cada 5 metros** na parede exterior direita e na parede exterior inferior.

- Parede direita: **177,32 m** → **36 outlets**
- Parede inferior: **178,47 m** → **36 outlets**

**Total de outlets adicionais nas paredes exteriores do Level 1: 72**

### Total de outlets do Level 1

- Outlets em salas: **596**
- Outlets em paredes exteriores: **72**

**Total parcial do Level 1: 668 outlets**

---

## 5. Medições e cálculo das áreas – Level 4

| Sala | Largura (m) | Comprimento (m) | Área (m²) | Nº of Outlets |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 11,11 | 22,43 | 249,20 | 50 |
| 2 | 11,11 | 22,43 | 249,20 | 50 |
| 3 | 11,11 | 19,32 | 214,65 | 44 |
| 4 | 11,11 | 19,32 | 214,65 | 44 |
| 5 | 13,55 | 38,41 | 520,46 | 106 |
| 6 | 13,55 | 33,08 | 448,23 | 90 |
| 7 | 13,55 | 35,75 | 484,41 | 98 |
| 9 | 13,87 | 18,35 | 254,51 | 52 |
| 10 | 13,23 | 26,88 | 355,62 | 72 |
| 11 | 13,87 | 18,77 | 260,34 | 54 |
| 12 | 13,87 | 18,77 | 260,34 | 54 |
| 13 | 13,87 | 18,77 | 260,34 | 54 |
| 14 | 13,87 | 13,87 | 192,38 | 40 |

### Outlets adicionais nas paredes exteriores – Level 4

De acordo com o enunciado, foi considerado **1 outlet ISO 8877 a cada 5 metros** na parede exterior direita e na parede exterior inferior.

- Parede direita: **173,64 m** → **35 outlets**
- Parede inferior: **177,03 m** → **36 outlets**

**Total de outlets adicionais nas paredes exteriores do Level 4: 71**

### Total de outlets do Level 4

- Outlets em salas: **808**
- Outlets em paredes exteriores: **71**

**Total parcial do Level 4: 879 outlets**

---

## 6. Cross-connects e infraestrutura – Level 1

Para o Level 1 foi adotada uma solução com vários horizontal cross-connects, de modo a reduzir os comprimentos de cabo, distribuir melhor a carga e respeitar os limites de área e distância do horizontal cabling.

### Infraestrutura principal
- **Sala 12:** `MC / IC / HC-A`
- **Sala 6:** `HC-B`
- **Sala 11:** `HC-C`

### Telecommunications enclosures adicionais
- **TE / HC-D:** zona superior central-esquerda
- **TE / HC-E:** zona central-direita, junto ao lado exterior da sala 8

### Consolidation Points (CP)
- **CP-1:** zona superior esquerda
- **CP-2:** zona superior direita
- **CP-3:** junto à sala 7
- **CP-4:** zona inferior
- **CP-5:** zona da parede direita

Esta distribuição permite servir as áreas com maior densidade de outlets, reduzir comprimentos médios de cabo e respeitar os limites máximos do sistema horizontal.

---

## 7. Cross-connects e infraestrutura – Level 4

Para o Level 4 foi adotada uma solução com vários horizontal cross-connects, de modo a reduzir os comprimentos médios de cabo, equilibrar a distribuição de outlets no piso e respeitar as limitações do horizontal cabling.

### Infraestrutura principal
- **Sala 18:** `HC-A`
- **Sala 8:** `HC-B`
- **Sala 17:** `HC-C`

### Telecommunications enclosures adicionais
- **TE / HC-D:** zona superior central-esquerda, por baixo da faixa das salas 1 a 4
- **TE / HC-E:** zona central-direita, junto à grande área aberta do lado direito

### Consolidation Points (CP)
- **CP-1:** zona superior esquerda
- **CP-2:** zona superior direita
- **CP-3:** junto à coluna de salas 9 a 14
- **CP-4:** zona inferior
- **CP-5:** zona da parede direita
- **CP-6:** zona inferior esquerda, junto à área das salas 16/17

No Level 4, o backbone do edifício é recebido a partir do ponto principal localizado no Level 1, sendo a distribuição local assegurada pelos vários HCs e CPs do piso.

---

## 8. Wi-Fi – Level 1

A cobertura Wi-Fi foi representada na planta através de células circulares teóricas com aproximadamente **50 m de diâmetro** por access point. A sua colocação teve em conta a compartimentação do piso, a existência de teto falso e a necessidade de garantir cobertura homogénea da área.

Os outlets de rede para access points foram considerados separadamente dos outlets de utilizador.

---

## 9. Wi-Fi – Level 4

Tal como no Level 1, a cobertura Wi-Fi do Level 4 foi planeada com recurso a access points distribuídos pela área útil do piso, incluindo zonas abertas e salas compartimentadas.

A representação gráfica foi feita através de células circulares teóricas com aproximadamente **50 m de diâmetro** por access point, considerando as limitações práticas impostas por paredes e obstáculos.

Os outlets de rede dos access points foram considerados separadamente dos outlets de utilizador.

---

## 10. Cable pathways – Level 1

O desenho dos cable pathways do Level 1 foi feito aproveitando:
- a **underfloor cable raceway**
- os **floor cable passageways**
- os **vertical cable passageways**
- o espaço acima do **dropped ceiling**

Foram representados os percursos principais de backbone e de cablagem horizontal, evitando a representação individual de cada cabo até cada outlet.

### Medição dos pathways desenhados
- Topo esquerdo: **59,24 m**
- Topo direito: **116,20 m**
- Descida topo: **29,62 m**
- Vertical sala 7/8: **31,43 m**
- Horizontal meio: **118,91 m**
- Ramificação curta: **8,97 m**
- Vertical direita: **136,66 m**
- Horizontal baixo: **188,29 m**

**Total de pathways representados no Level 1: 689,34 m**

---

## 11. Cable pathways – Level 4

No Level 4, os cable pathways foram representados aproveitando:
- a **underfloor cable raceway**
- os **floor cable passageways**
- os **vertical cable passageways**
- o espaço acima do **dropped ceiling**

Foram desenhados os percursos principais de backbone e de cablagem horizontal, evitando igualmente a representação individual de cada cabo até cada outlet.

### Medição dos pathways desenhados
- Topo horizontal esquerdo: **76,30 m**
- Vertical esquerda curta: **24,26 m**
- Topo horizontal direito: **110,29 m**
- Horizontal do meio: **97,44 m**
- Vertical direita: **188,46 m**
- Horizontal de baixo: **186,48 m**
- Vertical baixa esquerda: **21,87 m**

**Total de pathways representados no Level 4: 705,10 m**

---

## 12. Inventário preliminar – Level 1

### Cabo de cobre
Para o horizontal cabling do Level 1 foi adotado **cabo CAT7** com terminação **T568B**.

Como estimativa preliminar de inventário, foi considerado um comprimento médio de **15 m por outlet**, tendo em conta a distribuição por vários HCs e CPs, bem como o aproveitamento da underfloor raceway.

- **668 outlets × 15 m ≈ 10 020 m**

**Estimativa preliminar de cabo CAT7 para o Level 1: ~10 100 m**

### Fibra ótica
No Level 1, a fibra ótica é utilizada para:
- ligação do **campus backbone** ao ponto principal da infraestrutura
- ligação do **building backbone** ao Level 4

O comprimento final da fibra será consolidado após conclusão do desenho do Level 4.

---

## 13. Inventário preliminar – Level 4

### Cabo de cobre
Para o horizontal cabling do Level 4 foi adotado **cabo CAT7** com terminação **T568B**.

Como estimativa preliminar de inventário, foi considerado um comprimento médio de **15 m por outlet**, tendo em conta a distribuição por vários HCs e CPs, bem como o aproveitamento da underfloor raceway.

- **879 outlets × 15 m ≈ 13 185 m**

**Estimativa preliminar de cabo CAT7 para o Level 4: ~13 200 m**

### Fibra ótica
No Level 4, a fibra ótica é considerada na ligação ao backbone do edifício proveniente do ponto principal localizado no Level 1.

O comprimento final da fibra será consolidado com a medição final do backbone vertical entre pisos.

---

## 14. Notas finais

A planta do Level 1 inclui:
- deployment de outlets
- outlets para access points
- cross-connects
- CPs
- cable pathways principais
- cobertura Wi-Fi

A planta do Level 4 inclui:
- deployment de outlets
- outlets para access points
- cross-connects
- CPs
- cable pathways principais
- cobertura Wi-Fi

Os valores apresentados para comprimentos de cabo constituem uma estimativa preliminar de inventário, adequada para esta fase do projeto.