# Matriz de Rastreabilidade – Fontes × Requisitos

**Projeto:** Sistema de Inspeção de Requisitos com LLM  
**Data da última atualização:** 11/12/2026  
**Documentos relacionados:** [Documento de Visão](vis%C3%A3o.md) · [Atributos dos Requisitos](atributosrequisitos.md) · [Estado Atual dos Requisitos](estadosrequisitos.md)

## 1. Fontes de elicitação

Estas são as fontes usadas para levantar os requisitos do sistema. Cada uma recebeu um código, usado na matriz.

| Código | Fonte | Requisitos associados |
|---|---|---:|
| **F1** | Definição do objeto de estudo (ago/2026) | 10 |
| **F2** | Documento de Visão – versão revisada (set/2026) | 18 |
| **F3** | Norma ISO/IEC 25010:2023 (set/2026) | 20 |
| **F4** | Entrevista com stakeholder 1 (out/2026) | 16 |
| **F5** | Entrevista com stakeholder 2 (out/2026) | 14 |
| **F6** | Storyboard do sistema (out/2026) | 13 |
| **F7** | Guia CPRE Foundation Level e ISO/IEC/IEEE 29148 | 9 |
| **F8** | Decisões técnicas da equipe (Django, JWT, API da LLM) | 22 |

## 2. Matriz de rastreabilidade

Cada **X** indica que a fonte da linha deu origem ao requisito da coluna ou contribuiu para ele. A leitura por coluna mostra de onde veio cada requisito (rastreabilidade retroativa). A leitura por linha mostra quais requisitos cada fonte gerou.

A matriz está dividida por subsistema, seguindo a organização do Documento de Visão.

### 2.1 Gerenciamento de Usuários

| Fonte | RF-USU-01 | RF-USU-02 | RF-USU-03 | RF-USU-04 | RF-USU-05 | RF-USU-06 | RQ-USU-01 | RQ-USU-02 | RQ-USU-03 | RQ-USU-04 | RES-USU-01 | RES-USU-02 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| *Definição do objeto de estudo (ago/2026)* | X | X |  |  |  |  |  |  |  |  |  |  |
| *Documento de Visão – versão revisada (set/2026)* | X | X | X | X | X | X |  |  |  |  |  |  |
| *Norma ISO/IEC 25010:2023 (set/2026)* |  |  |  |  |  |  | X | X | X | X |  | X |
| *Entrevista com stakeholder 1 (out/2026)* |  |  |  | X |  |  |  |  |  | X |  |  |
| *Entrevista com stakeholder 2 (out/2026)* |  |  |  |  |  | X |  |  |  |  |  |  |
| *Decisões técnicas da equipe (Django, JWT, API da LLM)* |  |  |  |  |  |  | X |  | X |  | X | X |

### 2.2 Gerenciamento de Artefatos

| Fonte | RF-ART-01 | RF-ART-02 | RF-ART-03 | RF-ART-04 | RF-ART-05 | RF-ART-06 | RF-ART-07 | RF-ART-08 | RF-ART-09 | RF-ART-10 | RQ-ART-01 | RQ-ART-02 | RQ-ART-03 | RQ-ART-04 | RES-USU-01\* | RES-USU-02\* |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| *Norma ISO/IEC 25010:2023 (set/2026)* |  |  |  |  |  |  |  |  |  |  | X | X | X | X |  |  |
| *Entrevista com stakeholder 1 (out/2026)* | X |  | X | X | X | X |  |  |  |  |  | X |  |  |  | X |
| *Entrevista com stakeholder 2 (out/2026)* |  | X | X |  |  |  | X | X | X | X |  |  |  |  |  |  |
| *Storyboard do sistema (out/2026)* | X | X |  | X |  |  |  |  | X |  | X |  |  | X |  |  |
| *Guia CPRE Foundation Level e ISO/IEC/IEEE 29148* | X | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| *Decisões técnicas da equipe (Django, JWT, API da LLM)* |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X | X |

### 2.3 Gerenciamento de Contexto

| Fonte | RF-CTX-01 | RF-CTX-02 | RF-CTX-03 | RF-CTX-04 | RQ-CTX-01 | RQ-CTX-02 | RES-CTX-01 | RES-CTX-02 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| *Definição do objeto de estudo (ago/2026)* | X |  |  |  |  |  |  |  |
| *Documento de Visão – versão revisada (set/2026)* |  |  |  |  |  |  | X |  |
| *Norma ISO/IEC 25010:2023 (set/2026)* |  |  |  |  | X | X |  |  |
| *Guia CPRE Foundation Level e ISO/IEC/IEEE 29148* | X | X | X | X |  |  | X |  |
| *Decisões técnicas da equipe (Django, JWT, API da LLM)* | X | X | X | X |  | X |  | X |

### 2.4 Inspeção de Artefatos

| Fonte | RF-INS-01 | RF-INS-02 | RF-INS-03 | RF-INS-04 | RF-INS-05 | RF-INS-6 | RF-INS-07 | RQ-INS-01 | RQ-INS-02 | RQ-INS-03 | RES-INS-01 | RES-INS-02 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| *Definição do objeto de estudo (ago/2026)* | X | X |  | X |  |  |  |  |  |  | X |  |
| *Documento de Visão – versão revisada (set/2026)* |  |  |  |  |  |  |  |  |  |  | X | X |
| *Norma ISO/IEC 25010:2023 (set/2026)* |  |  |  |  |  |  |  | X | X | X |  |  |
| *Entrevista com stakeholder 1 (out/2026)* | X |  |  |  |  | X |  |  |  |  |  |  |
| *Entrevista com stakeholder 2 (out/2026)* |  | X |  |  |  |  | X |  |  |  |  |  |
| *Storyboard do sistema (out/2026)* | X |  |  |  |  | X | X |  |  |  |  |  |
| *Guia CPRE Foundation Level e ISO/IEC/IEEE 29148* |  | X |  |  |  |  |  |  |  |  |  |  |
| *Decisões técnicas da equipe (Django, JWT, API da LLM)* |  |  | X | X | X |  |  |  | X | X |  | X |

### 2.5 Resultados da Inspeção

| Fonte | RF-RST-01 | RF-RST-02 | RF-RST-03 | RF-RST-04 | RF-RST-05 | RF-RST-06 | RQ-RST-01 | RQ-RST-02 | RQ-RST-03 | RES-RST-01 | RES-RST-02 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| *Definição do objeto de estudo (ago/2026)* |  |  |  | X | X |  |  |  |  |  |  |
| *Documento de Visão – versão revisada (set/2026)* |  |  |  |  |  | X |  |  |  | X |  |
| *Norma ISO/IEC 25010:2023 (set/2026)* |  |  |  |  |  |  | X | X | X |  |  |
| *Entrevista com stakeholder 1 (out/2026)* | X |  | X | X |  | X |  |  |  |  |  |
| *Entrevista com stakeholder 2 (out/2026)* |  | X | X |  | X |  |  |  |  |  | X |
| *Storyboard do sistema (out/2026)* | X |  |  |  |  |  | X |  | X |  |  |
| *Guia CPRE Foundation Level e ISO/IEC/IEEE 29148* |  | X |  |  |  |  |  |  |  |  |  |
| *Decisões técnicas da equipe (Django, JWT, API da LLM)* |  |  |  |  |  |  |  |  |  |  | X |

### 2.6 Armazenamento e Histórico

| Fonte | RF-HIS-01 | RF-HIS-02 | RF-HIS-03 | RF-HIS-04 | RF-HIS-05 | RF-HIS-06 | RQ-HIS-01 | RQ-HIS-02 | RQ-HIS-03 | RES-HIS-01 | RES-HIS-02 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| *Definição do objeto de estudo (ago/2026)* | X |  |  |  |  |  |  |  |  |  |  |
| *Documento de Visão – versão revisada (set/2026)* | X | X | X | X | X | X |  |  |  |  | X |
| *Norma ISO/IEC 25010:2023 (set/2026)* |  |  |  |  |  |  | X | X | X |  |  |
| *Entrevista com stakeholder 1 (out/2026)* |  |  |  | X |  |  |  |  |  |  |  |
| *Entrevista com stakeholder 2 (out/2026)* |  |  |  |  | X |  |  |  |  |  |  |
| *Storyboard do sistema (out/2026)* |  |  |  |  |  |  |  | X |  |  |  |
| *Decisões técnicas da equipe (Django, JWT, API da LLM)* |  |  |  |  |  |  |  |  | X | X | X |

\* ID repetido no Documento de Visão. O correto seria RES-ART-01 e RES-ART-02.

## 3. Análise da matriz

- **Cobertura:** todos os 70 requisitos têm pelo menos uma fonte associada. Não há requisito sem origem conhecida.
- **Fontes mais produtivas:** a ISO/IEC 25010, as decisões técnicas da equipe e o Documento de Visão concentram a maior parte das associações. As entrevistas e o storyboard foram as principais fontes dos requisitos ligados à interface e aos artefatos.
- **Requisitos de qualidade:** todos têm a ISO/IEC 25010 como fonte, porque foram reescritos com base na norma.
- **Requisitos com uma única fonte:** dependem de uma só origem e merecem atenção numa futura validação com os stakeholders.
- **Relação com os atributos:** o atributo *Origem* da [tabela de atributos](atributosrequisitos.md) registra a fonte principal de cada requisito. Esta matriz mostra todas as fontes que contribuíram.
