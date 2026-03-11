RCOMP 2025-2026 Project 1 - Sprint 1 - Member 1240906 folder
===========================================

# Tarefa T.1.3 - Projeto de Cablagem Estruturada - Terminal 5

**Número de Aluno:** 1240906

**Sprint:** 1

**Data:** 2026-02-26

**Edifício:** Terminal 5 (T5)

**Pisos Abrangidos:** Level 0  (Arrivals) e Level 2 (Departures)

---

## 1. Introdução

Este documento apresenta o projeto de cablagem estruturada para os pisos 0 (Arrivals) e 2 (Departures) do Terminal 5. O design da rede foi elaborado segundo as normas ISO/IEC 11801 e EN 50173, orientando-se pelas seguintes premissas técnicas e de dimensionamento:

* **Norma de terminação:** T568B.
* **Cablagem Horizontal:** Cobre no mínimo CAT7, com lances estritamente limitados a um máximo de 90 metros.
* **Backbones:** Fibra ótica OM4, garantindo ligações de alta velocidade, maior largura de banda e tolerância a falhas.
* **Armários de Telecomunicações:** Aplicação de 100% de sobredimensionamento para acomodar futuras expansões de hardware.
---

### **Network Outlets** ###

**Critérios utilizados:**
1. **Número Standard:** 2 tomadas por cada 10 m² (ou fração) como base, garantindo flexibilidade.
2. **Access Points (Wi-Fi):** 1 AP por cada 250 m² de área, com mínimo de 1 AP por sala não técnica.
3. **Requisitos Especiais:**
   - Paredes exteriores: O enunciado não refere a necessidade de tomadas
   - Salas técnicas: 0 tomadas de utilizador
   - Salas sem tomadas: conforme especificado no enunciado

Rooms:
## **Medidas** ##
- 400m x 150m

### **Salas** ###
-Level 0: 22 salas
-Level 2: 26 salas

### LEVEL 0 ###

| Room Nº | Width(m) | Length(m) | Area(m2) | Nº of Outlets |
|:-------:|:--------:|:---------:|:--------:|:--------------:|
|  5.0.1  |   10,3    |   10,4   |   107,1  |       0        |
|  5.0.2  |   10,3   |   10,4    |   107,1  |       0        |
|  5.0.3  |   38,5   |   11,3    |   435,1  |       89       |
|  5.0.4  |   14,0   |   22,5    |   315,0  |       65       |
|  5.0.5  |   14,0   |   22,5    |   315,0  |       65       |
|  5.0.6  |   14,0   |   25,3    |   354,2  |       73       |
|  5.0.7  |   14,0   |   28,1    |   393,4  |       81       |
|  5.0.8  |   14,0   |   25,2    |   352,8  |       73       |
|  5.0.9  |   14,0   |   22,4    |   313,6  |       65       |
|  5.0.10 |   31,2   |   13,9    |   433,7  |       89       |
|  5.0.11 |   28,1   |   12,7    |   356,9  |       73       |
|  5.0.12 |   28,1   |   12,7    |   356,9  |       0        |
|  5.0.13 |   28,1   |   12,7    |   356,9  |       0        |
|  5.0.14 |   28,4   |   13,7    |   389,1  |       80       |
|  5.0.15 |   15,9   |   24,8    |   394,3  |       81       |
|  5.0.16 |   13,1   |   27,9    |   365,5  |       0        |
|  5.0.17 |   13,1   |   25,1    |   328,8  |       0        |
|  5.0.18 |   10,3   |   10,4    |   107,1  |       0        |
|  5.0.19 |   33,8   |   14,1    |   476,6  |       97       |
|  5.0.20 |   39,5   |   14,1    |   557,0  |       114      |
|  5.0.21 |   27,5   |   14,1    |   387,8  |       80       |
|  5.0.22 |   10,3   |   10,4    |   107,1  |       0        |

### LEVEL 2 ###

| Room Nº | Width(m) | Length(m) | Area(m2) | Nº of Outlets |
|:-------:|:--------:|:---------:|:--------:|:--------------:|
|  5.2.1  |   10,3   |   10,4    |   107,1  |       0        |
|  5.2.2  |   10,3   |   10,4    |   107,1  |       0        |
|  5.2.3  |   14,1   |   16,9    |   238,3  |       49       |
|  5.2.4  |   14,1   |   16,9    |   238,3  |       49       |
|  5.2.5  |   14,1   |   22,2    |   313,0  |       65       |
|  5.2.6  |   28,4   |   13,7    |   389,1  |       80       |
|  5.2.7  |   16,0   |   24,8    |   396,8  |       81       |
|  5.2.8  |   14,1   |   30,2    |   425,8  |       87       |
|  5.2.9  |   14,1   |   15,6    |   220,0  |       45       |
|  5.2.10 |   15,4   |   31,2    |   480,5  |       98       |
|  5.2.11 |   15,4   |   42,1    |   648,3  |       133      |
|  5.2.12 |   15,4   |   33,6    |   517,4  |       106      |
|  5.2.13 |   15,4   |   38,7    |   596,0  |       122      |
|  5.2.14 |   16,8   |   19,9    |   334,3  |       69       |
|  5.2.15 |   16,8   |   36,0    |   604,8  |       124      |
|  5.2.16 |   28,4   |   13,7    |   389,1  |       80       |
|  5.2.17 |   16,0   |   24,8    |   396,8  |       81       |
|  5.2.18 |   12,7   |   27,1    |   344,2  |       0        |
|  5.2.19 |   13,8   |   24,9    |   343,6  |       0        |
|  5.2.20 |   28,9   |   13,6    |   393,0  |       0        |
|  5.2.21 |   28,9   |   13,6    |   393,0  |       0        |
|  5.2.22 |   10,3   |   10,4    |   107.1  |       0        |
|  5.2.23 |   33,7   |   14,0    |   471.8  |       96       |
|  5.2.24 |   39,5   |   14,0    |   553,0  |       114      |
|  5.2.25 |   27,5   |   14,0    |   385,0  |       79       |
|  5.2.26 |   10,3   |   10,4    |   107,1  |       0        |