# Estado Atual dos Requisitos

Situação de cada requisito do **Sistema de Inspeção de Requisitos** de acordo com o [ciclo de vida definido](/diagramas/ciclo-de-vida.md). Atualizado em dezembro de 2026.

O projeto ainda está na fase de documentação: nenhum requisito chegou aos estados *Em implementação*, *Implementado* ou *Validado*.

## Resumo

| Estado | Quantidade |
|---|---|
| Especificado | 33 |
| Em revisão | 6 |
| Acordado | 30 |
| Descartado | 3 |
| Adiado / Em implementação / Implementado / Validado | 0 |
| **Total** | **72** |

## Por requisito

### Requisitos funcionais

| Requisito | Descrição resumida | Estado atual | Justificativa |
|---|---|---|---|
| RF-USU-01 | Cadastrar usuário | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-USU-02 | Autenticar usuário | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-USU-03 | Encerrar sessão | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-USU-04 | Consultar/alterar dados cadastrais | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-USU-05 | Alterar senha | **Em revisão** | Erro de digitação ("alterinha") precisa ser corrigido. |
| RF-USU-06 | Excluir a própria conta | **Em revisão** | Erro de digitação ("contra" no lugar de "conta"). |
| RF-ART-01 | Formulário estruturado de HU | **Em revisão** | Falta fechar o parêntese da lista de campos. |
| RF-ART-02 | Formulário estruturado de CDU | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-ART-03 | Associar diagramas a HU/CDU | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-ART-04 | Visualizar artefatos cadastrados | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-ART-05 | Editar artefato | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-ART-06 | Excluir artefato | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-ART-07 | Alterar prioridade do artefato | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-ART-08 | Alterar status no backlog | **Em revisão** | "Estados disponíveis no backlog" não estão definidos (incompletude). |
| RF-ART-09 | Visualizar diagramas do artefato | **Em revisão** | ID fora do padrão ("Rf-ART-09"). |
| RF-ART-10 | Remover/substituir diagrama | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-CTX-01 | Fornecer instruções de inspeção (prompt) | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-CTX-02 | Recuperar conhecimento via RAG | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-CTX-03 | Montar contexto com artefato + critérios | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-CTX-04 | Template de resposta da LLM | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-INS-01 | Solicitar inspeção de artefato | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-INS-02 | Inspeção conjunta (inconsistências) | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-INS-03 | Usar o contexto preparado | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-INS-04 | Enviar artefato e contexto à LLM via API | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-INS-05 | Receber resposta da LLM | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-INS-06 | Informar tempo restante da inspeção | **Em revisão** | ID fora do padrão ("RF-INS-6"), falta o verbo "deve" e o tempo de resposta da LLM é difícil de estimar. |
| RF-INS-07 | Avisar quando a inspeção falhar | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-RST-01 | Apresentar resultados da inspeção | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-RST-02 | Agrupar problemas por tipo | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-RST-03 | Indicar onde está cada problema | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-RST-04 | Descrever problema e sugerir correção | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-RST-05 | Gerar versão corrigida do artefato | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-RST-06 | Gerar documento da inspeção | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-HIS-01 | Armazenar inspeções e resultados | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-HIS-02 | Associar inspeção a usuário e artefatos | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-HIS-03 | Registrar data e hora da inspeção | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-HIS-04 | Consultar histórico | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-HIS-05 | Ver detalhes de inspeção anterior | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |
| RF-HIS-06 | Excluir inspeção do histórico | **Especificado** | Escrito no Documento de Visão; ainda não passou por inspeção formal. |

### Requisitos de qualidade

| Requisito | Descrição resumida | Estado atual | Justificativa |
|---|---|---|---|
| RQ-USU-01 | Senhas só em hash | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-USU-02 | Bloqueio após 5 logins inválidos | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-USU-03 | Recusar token expirado/alterado/ausente | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-USU-04 | Mensagem clara para cadastro inválido | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-ART-01 | Validação em tempo real dos campos | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-ART-02 | Salvar artefato em até 2 s (95%) | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-ART-03 | Edição preserva campos não alterados | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-ART-04 | Confirmação antes de excluir | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-CTX-01 | Artefato enviado idêntico ao salvo | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-CTX-02 | Resistência a injeção de prompt | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-INS-01 | Só o dono altera/inspeciona o artefato | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-INS-02 | Tolerância a falha da API da LLM | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-INS-03 | HTTPS e chave da API no servidor | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-RST-01 | Leigo entende o resultado sem ajuda | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-RST-02 | Problema aponta trecho que existe | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-RST-03 | Tipos de problema por cor + ícone/texto | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-RST-04 | Versão corrigida mantém trechos sem problema | **Acordado** | Criado na revisão com a ISO/IEC 25010 a partir da antiga RES-RST-02. |
| RQ-HIS-01 | Resultado salvo não pode ser alterado | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-HIS-02 | Achar inspeção antiga em até 1 min | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RQ-HIS-03 | Usuário só vê o próprio histórico | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |

### Restrições

| Requisito | Descrição resumida | Estado atual | Justificativa |
|---|---|---|---|
| RES-GER-01 | Backend em Django | **Acordado** | Criado na revisão: o uso de Django saiu de dentro do RQ-USU-01. |
| RES-USU-01 | Autenticação com JWT | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RES-ART-01 | Limite de caracteres por requisição | **Acordado** | Antes tinha ID repetido (RES-USU-01/02 na seção de artefatos); renomeado na revisão. |
| RES-ART-02 | Diagramas só em PDF, JPG ou PNG | **Acordado** | Antes tinha ID repetido (RES-USU-01/02 na seção de artefatos); renomeado na revisão. |
| RES-CTX-01 | RAG só com fontes escolhidas pela equipe | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RES-CTX-02 | Contexto dentro do limite do modelo | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RES-INS-01 | Inspeção via LLM externa por API | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RES-INS-02 | Sujeito à cota/disponibilidade da API | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RES-RST-01 | Resultado vem da resposta da LLM | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |
| RES-HIS-01 | Histórico guardado em banco de dados | **Acordado** | Reescrito na revisão com a ISO/IEC 25010 (out/2026) e incorporado pela equipe. |

### Requisitos descartados

| Requisito | Descrição resumida | Estado atual | Justificativa |
|---|---|---|---|
| RES-USU-02 | Não guardar senha em texto puro | **Descartado** | Fundido no RQ-USU-01 (diziam a mesma coisa). |
| RES-RST-02 | Versão corrigida preserva o original | **Descartado** | Virou o requisito de qualidade RQ-RST-04. |
| RES-HIS-02 | Registro associado ao usuário/artefatos | **Descartado** | Removido por duplicar o RF-HIS-02. |