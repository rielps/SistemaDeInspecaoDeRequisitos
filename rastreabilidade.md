# Matriz de Rastreabilidade: Fontes × Requisitos

Matriz que associa cada requisito do **Sistema de Inspeção de Requisitos** às fontes de onde ele foi elicitado.

 Um **X** indica que o requisito foi levantado ou fundamentado naquela fonte.

A principal técnica de elicitação usada no projeto foi a **entrevista** com os grupos de stakeholders definidos no [Documento de Visão](visão.md). A norma ISO/IEC 25010 e as decisões técnicas da equipe aparecem como fontes complementares, usadas na revisão dos requisitos de qualidade e na definição das restrições.

## Fontes de elicitação

| Código | Fonte | Tipo | Observação |
|---|---|---|---|
| F1 | Entrevista com estudantes de TI | Entrevista (stakeholder) | Usuários que escrevem HU e CDU na disciplina de Engenharia de Requisitos |
| F2 | Entrevista com usuários leigos / clientes | Entrevista (stakeholder) | Pessoas que entendem do negócio, mas não dos jargões de ER |
| F3 | Entrevista com desenvolvedores | Entrevista (stakeholder) | Visão técnica: segurança, integração com a LLM, armazenamento |
| F4 | ISO/IEC 25010:2023 | Documento (norma) | Usada para reescrever os requisitos de qualidade |
| F5 | Decisões técnicas da equipe e termos da API da LLM | Documento / decisão | Origem das restrições (ver coluna "De onde vem" em [requisitos-qualidade-restricoes.md](requisitos-qualidade-restricoes.md)) |

## Matriz

### Requisitos funcionais

| Requisito | Descrição resumida | F1 Estudantes | F2 Leigos/clientes | F3 Desenvolvedores | F4 ISO 25010 | F5 Decisões/API |
|---|---|---|---|---|---|---|
| RF-USU-01 | Cadastrar usuário | X | X |  |  |  |
| RF-USU-02 | Autenticar usuário | X | X |  |  |  |
| RF-USU-03 | Encerrar sessão | X | X |  |  |  |
| RF-USU-04 | Consultar/alterar dados cadastrais | X | X |  |  |  |
| RF-USU-05 | Alterar senha | X | X |  |  |  |
| RF-USU-06 | Excluir a própria conta | X | X |  |  |  |
| RF-ART-01 | Formulário estruturado de HU | X | X |  |  |  |
| RF-ART-02 | Formulário estruturado de CDU | X | X |  |  |  |
| RF-ART-03 | Associar diagramas a HU/CDU | X |  |  |  |  |
| RF-ART-04 | Visualizar artefatos cadastrados | X | X |  |  |  |
| RF-ART-05 | Editar artefato | X | X |  |  |  |
| RF-ART-06 | Excluir artefato | X | X |  |  |  |
| RF-ART-07 | Alterar prioridade do artefato | X |  |  |  |  |
| RF-ART-08 | Alterar status no backlog | X |  |  |  |  |
| RF-ART-09 | Visualizar diagramas do artefato | X |  |  |  |  |
| RF-ART-10 | Remover/substituir diagrama | X |  |  |  |  |
| RF-CTX-01 | Fornecer instruções de inspeção (prompt) |  |  | X |  |  |
| RF-CTX-02 | Recuperar conhecimento via RAG |  |  | X |  |  |
| RF-CTX-03 | Montar contexto com artefato + critérios |  |  | X |  |  |
| RF-CTX-04 | Template de resposta da LLM |  |  | X |  |  |
| RF-INS-01 | Solicitar inspeção de artefato | X | X |  |  |  |
| RF-INS-02 | Inspeção conjunta (inconsistências) | X |  | X |  |  |
| RF-INS-03 | Usar o contexto preparado |  |  | X |  |  |
| RF-INS-04 | Enviar artefato e contexto à LLM via API |  |  | X |  |  |
| RF-INS-05 | Receber resposta da LLM |  |  | X |  |  |
| RF-INS-06 | Informar tempo restante da inspeção |  | X |  |  |  |
| RF-INS-07 | Avisar quando a inspeção falhar | X | X |  |  |  |
| RF-RST-01 | Apresentar resultados da inspeção | X | X |  |  |  |
| RF-RST-02 | Agrupar problemas por tipo | X |  |  |  |  |
| RF-RST-03 | Indicar onde está cada problema | X | X |  |  |  |
| RF-RST-04 | Descrever problema e sugerir correção | X | X |  |  |  |
| RF-RST-05 | Gerar versão corrigida do artefato |  | X |  |  |  |
| RF-RST-06 | Gerar documento da inspeção | X | X |  |  |  |
| RF-HIS-01 | Armazenar inspeções e resultados |  |  | X |  |  |
| RF-HIS-02 | Associar inspeção a usuário e artefatos |  |  | X |  |  |
| RF-HIS-03 | Registrar data e hora da inspeção |  |  | X |  |  |
| RF-HIS-04 | Consultar histórico | X | X |  |  |  |
| RF-HIS-05 | Ver detalhes de inspeção anterior | X | X |  |  |  |
| RF-HIS-06 | Excluir inspeção do histórico | X |  |  |  |  |

### Requisitos de qualidade

| Requisito | Descrição resumida | F1 Estudantes | F2 Leigos/clientes | F3 Desenvolvedores | F4 ISO 25010 | F5 Decisões/API |
|---|---|---|---|---|---|---|
| RQ-USU-01 | Senhas só em hash |  |  | X | X |  |
| RQ-USU-02 | Bloqueio após 5 logins inválidos |  |  | X | X |  |
| RQ-USU-03 | Recusar token expirado/alterado/ausente |  |  | X | X |  |
| RQ-USU-04 | Mensagem clara para cadastro inválido |  | X |  | X |  |
| RQ-ART-01 | Validação em tempo real dos campos |  | X |  | X |  |
| RQ-ART-02 | Salvar artefato em até 2 s (95%) | X |  |  | X |  |
| RQ-ART-03 | Edição preserva campos não alterados | X |  |  | X |  |
| RQ-ART-04 | Confirmação antes de excluir |  | X |  | X |  |
| RQ-CTX-01 | Artefato enviado idêntico ao salvo |  |  | X | X |  |
| RQ-CTX-02 | Resistência a injeção de prompt |  |  | X | X |  |
| RQ-INS-01 | Só o dono altera/inspeciona o artefato |  |  | X | X |  |
| RQ-INS-02 | Tolerância a falha da API da LLM |  |  | X | X |  |
| RQ-INS-03 | HTTPS e chave da API no servidor |  |  | X | X |  |
| RQ-RST-01 | Leigo entende o resultado sem ajuda |  | X |  | X |  |
| RQ-RST-02 | Problema aponta trecho que existe | X |  |  | X |  |
| RQ-RST-03 | Tipos de problema por cor + ícone/texto | X |  |  | X |  |
| RQ-RST-04 | Versão corrigida mantém trechos sem problema |  | X |  | X |  |
| RQ-HIS-01 | Resultado salvo não pode ser alterado |  |  | X | X |  |
| RQ-HIS-02 | Achar inspeção antiga em até 1 min | X | X |  | X |  |
| RQ-HIS-03 | Usuário só vê o próprio histórico |  |  | X | X |  |

### Restrições

| Requisito | Descrição resumida | F1 Estudantes | F2 Leigos/clientes | F3 Desenvolvedores | F4 ISO 25010 | F5 Decisões/API |
|---|---|---|---|---|---|---|
| RES-GER-01 | Backend em Django |  |  |  |  | X |
| RES-USU-01 | Autenticação com JWT |  |  |  |  | X |
| RES-ART-01 | Limite de caracteres por requisição |  |  |  |  | X |
| RES-ART-02 | Diagramas só em PDF, JPG ou PNG |  |  |  |  | X |
| RES-CTX-01 | RAG só com fontes escolhidas pela equipe |  |  |  | X | X |
| RES-CTX-02 | Contexto dentro do limite do modelo |  |  |  |  | X |
| RES-INS-01 | Inspeção via LLM externa por API |  |  |  |  | X |
| RES-INS-02 | Sujeito à cota/disponibilidade da API |  |  |  |  | X |
| RES-RST-01 | Resultado vem da resposta da LLM |  |  |  |  | X |
| RES-HIS-01 | Histórico guardado em banco de dados |  |  |  |  | X |


## Total de requisitos por fonte

| Fonte | Requisitos rastreados |
|---|---|
| F1 | 32 |
| F2 | 27 |
| F3 | 21 |
| F4 | 21 |
| F5 | 10 |

Os requisitos descartados (`RES-USU-02`, `RES-RST-02`, `RES-HIS-02`) não aparecem na matriz; o histórico deles está em [estado-dos-requisitos.md](estado-dos-requisitos.md).