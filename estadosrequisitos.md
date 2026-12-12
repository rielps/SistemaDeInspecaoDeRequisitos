# Estado Atual dos Requisitos

**Projeto:** Sistema de Inspeção de Requisitos com LLM  
**Data da última atualização:** 11/12/2026  
**Base:** estados definidos no [Ciclo de Vida dos Requisitos](diagramas/ciclodevida.md)

## 1. Situação geral

O projeto está na fase **Em especificação**: os requisitos foram documentados no [Documento de Visão](vis%C3%A3o.md) e estão passando pela inspeção da equipe. Nenhum requisito chegou às fases *Em implementação* ou *Em operação*, porque o desenvolvimento ainda não começou.

| Estado | Quantidade | O que significa agora |
|---|---:|---|
| **Aprovado** | 35 | Inspecionado, sem defeitos, aceito pelo PO. Está na baseline e pode entrar em uma sprint. |
| **Em inspeção** | 15 | Redigido corretamente e em revisão. Aguarda o aceite do PO. |
| **Especificado** | 18 | Voltou da inspeção com defeitos. Precisa ser corrigido e reenviado. |
| **Adiado** | 2 | Aprovado, mas sem prioridade para a primeira entrega. |
| **Total** | **70** | |

Nenhum requisito está como **Rejeitado**. Os itens fora do escopo (criar uma LLM própria, infraestrutura de nuvem) foram excluídos ainda na análise e não chegaram a virar requisitos.

## 2. Estado de cada requisito

Requisitos marcados com \* estão com ID repetido no Documento de Visão. Eles aparecem com o ID atual e a correção está indicada na observação.

### 2.1 Gerenciamento de Usuários

| ID | Requisito (resumo) | Estado atual | Observação |
|---|---|---|---|
| RF-USU-01 | Cadastro de usuários com nome, e-mail e senha | **Aprovado** | Claro e verificável. |
| RF-USU-02 | Autenticação para acesso às funcionalidades | **Aprovado** | Claro e verificável. |
| RF-USU-03 | Encerrar sessão | **Aprovado** | Claro e verificável. |
| RF-USU-04 | Consultar e alterar dados cadastrais | **Em inspeção** | Aguardando aceite do PO. |
| RF-USU-05 | Alterar senha com confirmação da senha atual | **Especificado** | Voltou da inspeção: erro de digitação ("alterinha"). |
| RF-USU-06 | Excluir a própria conta | **Especificado** | Voltou da inspeção: erro de digitação ("contra" em vez de "conta"). |
| RQ-USU-01 | Senhas com hash do Django | **Aprovado** | Verificável. |
| RQ-USU-02 | Bloqueio após 5 tentativas inválidas por 15 min | **Aprovado** | Critério mensurável. |
| RQ-USU-03 | Rejeitar tokens expirados ou inválidos | **Aprovado** | Verificável. |
| RQ-USU-04 | Avisar quando os dados do cadastro forem inválidos | **Especificado** | Voltou da inspeção: erro de digitação ("suuário"). |
| RES-USU-01 | Sessão com tokens JWT de expiração configurável | **Aprovado** | Restrição técnica definida. |
| RES-USU-02 | Não armazenar senhas em texto puro | **Especificado** | Voltou da inspeção: redundante com RQ-USU-01. |

### 2.2 Gerenciamento de Artefatos

| ID | Requisito (resumo) | Estado atual | Observação |
|---|---|---|---|
| RF-ART-01 | Formulário estruturado de História de Usuário | **Especificado** | Voltou da inspeção: parêntese não fechado na lista de campos. |
| RF-ART-02 | Formulário estruturado de Caso de Uso | **Aprovado** | Campos definidos. |
| RF-ART-03 | Associar diagramas a uma HU ou CDU | **Aprovado** | Claro e verificável. |
| RF-ART-04 | Visualizar artefatos com suas informações | **Especificado** | Voltou da inspeção: "como prioridade e status" deixa a lista de informações em aberto. |
| RF-ART-05 | Editar artefatos | **Aprovado** | Claro e verificável. |
| RF-ART-06 | Excluir artefatos | **Aprovado** | Claro e verificável. |
| RF-ART-07 | Alterar a prioridade de um artefato | **Em inspeção** | Aguardando aceite do PO. |
| RF-ART-08 | Alterar o status do artefato no backlog | **Em inspeção** | Depende da definição dos estados disponíveis. |
| RF-ART-09 | Visualizar diagramas associados | **Especificado** | Voltou da inspeção: ID fora do padrão ("Rf-ART-09"). |
| RF-ART-10 | Remover ou substituir diagrama | **Adiado** | Baixa prioridade para a primeira entrega. |
| RQ-ART-01 | Validação em tempo real de campos obrigatórios | **Aprovado** | Verificável. |
| RQ-ART-02 | Salvar artefato em até 2 segundos | **Aprovado** | Critério mensurável. |
| RQ-ART-03 | Preservar campos não editados | **Em inspeção** | Aguardando aceite do PO. |
| RQ-ART-04 | Confirmação antes de excluir | **Aprovado** | Verificável. |
| RES-USU-01 * | Limite de caracteres por requisição | **Especificado** | Voltou da inspeção: ID repetido (deveria ser RES-ART-01) e o limite não tem valor definido. |
| RES-USU-02 * | Diagramas em PDF, JPG ou PNG | **Especificado** | Voltou da inspeção: ID repetido (deveria ser RES-ART-02). |

### 2.3 Gerenciamento de Contexto

| ID | Requisito (resumo) | Estado atual | Observação |
|---|---|---|---|
| RF-CTX-01 | Instruções estruturadas de inspeção (prompt) | **Aprovado** | Claro. |
| RF-CTX-02 | Recuperar informações da base via RAG | **Em inspeção** | Aguardando aceite do PO. |
| RF-CTX-03 | Contexto com o artefato e os critérios do seu tipo | **Em inspeção** | Revisor avaliando sobreposição com RF-CTX-02. |
| RF-CTX-04 | Template de resposta da LLM | **Aprovado** | Claro. |
| RQ-CTX-01 | Não alterar o artefato original no contexto | **Especificado** | Voltou da inspeção: erro de digitação ("Integrudade") e tabela mal formatada. |
| RQ-CTX-02 | Proteção contra injeção de prompt | **Especificado** | Voltou da inspeção: tabela mal formatada no documento. |
| RES-CTX-01 | Base do RAG só com fontes de referência definidas | **Em inspeção** | Aguardando aceite do PO. |
| RES-CTX-02 | Respeitar o limite de entrada do modelo | **Aprovado** | Restrição técnica definida. |

### 2.4 Inspeção de Artefatos

| ID | Requisito (resumo) | Estado atual | Observação |
|---|---|---|---|
| RF-INS-01 | Solicitar inspeção de um artefato | **Aprovado** | Claro e verificável. |
| RF-INS-02 | Inspeção conjunta de artefatos relacionados | **Em inspeção** | Revisor avaliando o esforço; pode ser adiado. |
| RF-INS-03 | Usar o contexto preparado na inspeção | **Em inspeção** | Aguardando aceite do PO. |
| RF-INS-04 | Enviar artefatos e contexto à LLM via API | **Aprovado** | Claro. |
| RF-INS-05 | Receber a resposta da LLM | **Aprovado** | Claro. |
| RF-INS-6 | Informar o tempo restante da inspeção | **Especificado** | Voltou da inspeção: falta o verbo "deve" e o ID está fora do padrão (RF-INS-06). |
| RF-INS-07 | Avisar quando a inspeção falhar | **Aprovado** | Claro e verificável. |
| RQ-INS-01 | Integridade dos artefatos e do contexto | **Especificado** | Voltou da inspeção: não verificável e sem categoria. |
| RQ-INS-02 | Tratar falhas da LLM sem afetar o resto do sistema | **Em inspeção** | Aguardando aceite do PO. |
| RQ-INS-03 | Comunicação segura com a LLM | **Especificado** | Voltou da inspeção: "de forma segura" é ambíguo (ex.: especificar HTTPS/TLS). |
| RES-INS-01 | Inspeção por LLM externa via API | **Aprovado** | Restrição definida. |
| RES-INS-02 | Sujeito à disponibilidade e aos limites da API | **Aprovado** | Restrição definida. |

### 2.5 Resultados da Inspeção

| ID | Requisito (resumo) | Estado atual | Observação |
|---|---|---|---|
| RF-RST-01 | Apresentar os resultados da inspeção | **Aprovado** | Claro. |
| RF-RST-02 | Agrupar problemas por tipo de irregularidade | **Em inspeção** | Revisor verificando se os tipos estão no glossário. |
| RF-RST-03 | Indicar onde cada problema foi encontrado | **Aprovado** | Verificável. |
| RF-RST-04 | Descrever problemas e sugerir correções | **Aprovado** | Claro. |
| RF-RST-05 | Disponibilizar versão corrigida do artefato | **Em inspeção** | Aguardando aceite do PO. |
| RF-RST-06 | Gerar documento com problemas e correções | **Em inspeção** | Aguardando aceite do PO. |
| RQ-RST-01 | Resultados claros e organizados | **Especificado** | Voltou da inspeção: "clara e organizada" é subjetivo e não verificável. |
| RQ-RST-02 | Correspondência entre problemas e artefatos | **Em inspeção** | Aguardando aceite do PO. |
| RQ-RST-03 | Diferenciar visualmente os tipos de problema | **Em inspeção** | Aguardando aceite do PO. |
| RES-RST-01 | Resultados baseados na resposta da LLM | **Aprovado** | Restrição definida. |
| RES-RST-02 | Versão corrigida preserva o conteúdo sem problemas | **Aprovado** | Restrição definida. |

### 2.6 Armazenamento e Histórico

| ID | Requisito (resumo) | Estado atual | Observação |
|---|---|---|---|
| RF-HIS-01 | Armazenar inspeções e resultados | **Aprovado** | Claro. |
| RF-HIS-02 | Associar inspeção ao usuário e aos artefatos | **Aprovado** | Claro. |
| RF-HIS-03 | Registrar data e hora da inspeção | **Aprovado** | Verificável. |
| RF-HIS-04 | Consultar o histórico | **Aprovado** | Claro. |
| RF-HIS-05 | Ver detalhes de uma inspeção anterior | **Aprovado** | Claro. |
| RF-HIS-06 | Excluir registros do histórico | **Adiado** | Baixa prioridade para a primeira entrega. |
| RQ-HIS-01 | Integridade dos dados das inspeções | **Especificado** | Voltou da inspeção: não verificável. |
| RQ-HIS-02 | Histórico fácil de consultar | **Especificado** | Voltou da inspeção: "facilite" é subjetivo. |
| RQ-HIS-03 | Cada usuário vê só o próprio histórico | **Aprovado** | Verificável. |
| RES-HIS-01 | Persistência em banco de dados | **Aprovado** | Restrição definida. |
| RES-HIS-02 | Histórico associado a usuário e artefatos | **Especificado** | Voltou da inspeção: redundante com RF-HIS-02. |

## 3. Próximos passos

- **Especificado → Em inspeção:** corrigir os defeitos apontados na coluna *Observação* e reenviar os requisitos para revisão.
- **Em inspeção → Aprovado:** o PO avalia os requisitos em revisão e aceita ou rejeita cada um.
- **Aprovado → Em desenvolvimento:** os requisitos aprovados entram no planejamento da primeira sprint.
- **Adiado:** RF-ART-10 e RF-HIS-06 voltam a ser avaliados no planejamento da segunda entrega.


