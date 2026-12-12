# Atributos dos Requisitos

**Projeto:** Sistema de Inspeção de Requisitos com LLM  
**Data da última atualização:** 11/12/2026  
**Documentos relacionados:** [Documento de Visão](vis%C3%A3o.md) · [Ciclo de Vida](diagramas/ciclodevida.md) · [Estado Atual dos Requisitos](estadosrequisitos.md)

## 1. Atributos definidos

Além do **ID** e da **descrição**, que identificam cada requisito, a equipe definiu 6 atributos para classificar e acompanhar os requisitos do projeto.

| # | Atributo | Para que serve | Valores possíveis |
|---|---|---|---|
| 1 | **Tipo** | Indica a natureza do requisito, conforme a classificação do CPRE. | Funcional · Qualidade (categoria ISO/IEC 25010) · Restrição |
| 2 | **Prioridade** | Indica a importância do requisito para a primeira entrega, pelo método MoSCoW. | **Must**: obrigatório · **Should**: importante, mas não impede a entrega · **Could**: desejável · **Won't**: fora desta versão |
| 3 | **Origem** | Registra de onde o requisito veio, para permitir rastrear a fonte e tirar dúvidas. | Entrevista com stakeholders · Doc. de Visão · ISO/IEC 25010 · Equipe técnica · Escopo (Doc. de Visão) |
| 4 | **Estado** | Mostra em que ponto do ciclo de vida o requisito está. | Proposto · Em análise · Especificado · Em inspeção · Aprovado · Adiado · Rejeitado · Em desenvolvimento · Em verificação · Implantado · Em mudança · Arquivado |
| 5 | **Esforço** | Estima o trabalho para implementar, ajudando a planejar as sprints. | Pequeno (até 1 dia) · Médio (2 a 4 dias) · Grande (mais de 4 dias) |
| 6 | **Método de verificação** | Define como vamos comprovar que o requisito foi atendido, conforme a ISO/IEC/IEEE 29148. | **Teste**: execução com casos de teste · **Demonstração**: uso do sistema por um usuário · **Inspeção**: revisão de código, configuração ou documento · **Análise**: avaliação de resultados, como a qualidade das respostas da LLM |

## 2. Tabela de atributos


### 2.1 Gerenciamento de Usuários

| ID | Requisito (resumo) | Tipo | Prioridade | Origem | Estado | Esforço | Verificação |
|---|---|---|---|---|---|---|---|
| RF-USU-01 | Cadastro de usuários com nome, e-mail e senha | Funcional | Must | Doc. de Visão | Aprovado | Pequeno | Teste |
| RF-USU-02 | Autenticação para acesso às funcionalidades | Funcional | Must | Doc. de Visão | Aprovado | Médio | Teste |
| RF-USU-03 | Encerrar sessão | Funcional | Must | Doc. de Visão | Aprovado | Pequeno | Teste |
| RF-USU-04 | Consultar e alterar dados cadastrais | Funcional | Should | Doc. de Visão | Em inspeção | Pequeno | Teste |
| RF-USU-05 | Alterar senha com confirmação da senha atual | Funcional | Should | Doc. de Visão | Especificado | Pequeno | Teste |
| RF-USU-06 | Excluir a própria conta | Funcional | Could | Doc. de Visão | Especificado | Pequeno | Teste |
| RQ-USU-01 | Senhas com hash do Django | Qualidade (Segurança) | Must | ISO/IEC 25010 | Aprovado | Pequeno | Teste |
| RQ-USU-02 | Bloqueio após 5 tentativas inválidas por 15 min | Qualidade (Segurança) | Must | ISO/IEC 25010 | Aprovado | Médio | Teste |
| RQ-USU-03 | Rejeitar tokens expirados ou inválidos | Qualidade (Segurança) | Must | ISO/IEC 25010 | Aprovado | Médio | Teste |
| RQ-USU-04 | Avisar quando os dados do cadastro forem inválidos | Qualidade (Usabilidade) | Should | ISO/IEC 25010 | Especificado | Pequeno | Demonstração |
| RES-USU-01 | Sessão com tokens JWT de expiração configurável | Restrição | Must | Equipe técnica | Aprovado | Médio | Inspeção |
| RES-USU-02 | Não armazenar senhas em texto puro | Restrição | Must | Equipe técnica | Especificado | Pequeno | Inspeção |

### 2.2 Gerenciamento de Artefatos

| ID | Requisito (resumo) | Tipo | Prioridade | Origem | Estado | Esforço | Verificação |
|---|---|---|---|---|---|---|---|
| RF-ART-01 | Formulário estruturado de História de Usuário | Funcional | Must | Entrevista com stakeholders | Especificado | Médio | Teste |
| RF-ART-02 | Formulário estruturado de Caso de Uso | Funcional | Must | Entrevista com stakeholders | Aprovado | Médio | Teste |
| RF-ART-03 | Associar diagramas a uma HU ou CDU | Funcional | Must | Entrevista com stakeholders | Aprovado | Médio | Teste |
| RF-ART-04 | Visualizar artefatos com suas informações | Funcional | Should | Entrevista com stakeholders | Especificado | Médio | Teste |
| RF-ART-05 | Editar artefatos | Funcional | Must | Entrevista com stakeholders | Aprovado | Pequeno | Teste |
| RF-ART-06 | Excluir artefatos | Funcional | Must | Entrevista com stakeholders | Aprovado | Pequeno | Teste |
| RF-ART-07 | Alterar a prioridade de um artefato | Funcional | Should | Entrevista com stakeholders | Em inspeção | Pequeno | Teste |
| RF-ART-08 | Alterar o status do artefato no backlog | Funcional | Should | Entrevista com stakeholders | Em inspeção | Pequeno | Teste |
| RF-ART-09 | Visualizar diagramas associados | Funcional | Should | Entrevista com stakeholders | Especificado | Médio | Teste |
| RF-ART-10 | Remover ou substituir diagrama | Funcional | Could | Entrevista com stakeholders | Adiado | Médio | Teste |
| RQ-ART-01 | Validação em tempo real de campos obrigatórios | Qualidade (Usabilidade) | Must | ISO/IEC 25010 | Aprovado | Médio | Demonstração |
| RQ-ART-02 | Salvar artefato em até 2 segundos | Qualidade (Desempenho) | Must | ISO/IEC 25010 | Aprovado | Pequeno | Teste de desempenho |
| RQ-ART-03 | Preservar campos não editados | Qualidade (Integridade) | Should | ISO/IEC 25010 | Em inspeção | Pequeno | Teste |
| RQ-ART-04 | Confirmação antes de excluir | Qualidade (Usabilidade) | Should | ISO/IEC 25010 | Aprovado | Pequeno | Demonstração |
| RES-USU-01 * | Limite de caracteres por requisição | Restrição | Must | Equipe técnica | Especificado | Médio | Inspeção |
| RES-USU-02 * | Diagramas em PDF, JPG ou PNG | Restrição | Must | Equipe técnica | Especificado | Pequeno | Inspeção |

### 2.3 Gerenciamento de Contexto

| ID | Requisito (resumo) | Tipo | Prioridade | Origem | Estado | Esforço | Verificação |
|---|---|---|---|---|---|---|---|
| RF-CTX-01 | Instruções estruturadas de inspeção (prompt) | Funcional | Must | Equipe técnica | Aprovado | Médio | Análise |
| RF-CTX-02 | Recuperar informações da base via RAG | Funcional | Must | Equipe técnica | Em inspeção | Grande | Análise |
| RF-CTX-03 | Contexto com o artefato e os critérios do seu tipo | Funcional | Should | Equipe técnica | Em inspeção | Grande | Análise |
| RF-CTX-04 | Template de resposta da LLM | Funcional | Must | Equipe técnica | Aprovado | Médio | Análise |
| RQ-CTX-01 | Não alterar o artefato original no contexto | Qualidade (Integridade) | Must | ISO/IEC 25010 | Especificado | Pequeno | Teste |
| RQ-CTX-02 | Proteção contra injeção de prompt | Qualidade (Segurança) | Must | ISO/IEC 25010 | Especificado | Grande | Teste |
| RES-CTX-01 | Base do RAG só com fontes de referência definidas | Restrição | Should | Escopo (Doc. de Visão) | Em inspeção | Médio | Inspeção |
| RES-CTX-02 | Respeitar o limite de entrada do modelo | Restrição | Must | Equipe técnica | Aprovado | Médio | Inspeção |

### 2.4 Inspeção de Artefatos

| ID | Requisito (resumo) | Tipo | Prioridade | Origem | Estado | Esforço | Verificação |
|---|---|---|---|---|---|---|---|
| RF-INS-01 | Solicitar inspeção de um artefato | Funcional | Must | Entrevista com stakeholders | Aprovado | Pequeno | Teste |
| RF-INS-02 | Inspeção conjunta de artefatos relacionados | Funcional | Should | Entrevista com stakeholders | Em inspeção | Grande | Análise |
| RF-INS-03 | Usar o contexto preparado na inspeção | Funcional | Must | Equipe técnica | Em inspeção | Pequeno | Teste |
| RF-INS-04 | Enviar artefatos e contexto à LLM via API | Funcional | Must | Equipe técnica | Aprovado | Médio | Teste |
| RF-INS-05 | Receber a resposta da LLM | Funcional | Must | Equipe técnica | Aprovado | Médio | Teste |
| RF-INS-6 | Informar o tempo restante da inspeção | Funcional | Could | Entrevista com stakeholders | Especificado | Médio | Teste |
| RF-INS-07 | Avisar quando a inspeção falhar | Funcional | Must | Entrevista com stakeholders | Aprovado | Pequeno | Teste |
| RQ-INS-01 | Integridade dos artefatos e do contexto | Qualidade (Integridade) | Must | ISO/IEC 25010 | Especificado | Pequeno | A definir (reescrever) |
| RQ-INS-02 | Tratar falhas da LLM sem afetar o resto do sistema | Qualidade (Confiabilidade) | Should | ISO/IEC 25010 | Em inspeção | Médio | Teste |
| RQ-INS-03 | Comunicação segura com a LLM | Qualidade (Segurança) | Must | ISO/IEC 25010 | Especificado | Pequeno | A definir (reescrever) |
| RES-INS-01 | Inspeção por LLM externa via API | Restrição | Must | Escopo (Doc. de Visão) | Aprovado | Pequeno | Inspeção |
| RES-INS-02 | Sujeito à disponibilidade e aos limites da API | Restrição | Must | Escopo (Doc. de Visão) | Aprovado | Pequeno | Inspeção |

### 2.5 Resultados da Inspeção

| ID | Requisito (resumo) | Tipo | Prioridade | Origem | Estado | Esforço | Verificação |
|---|---|---|---|---|---|---|---|
| RF-RST-01 | Apresentar os resultados da inspeção | Funcional | Must | Entrevista com stakeholders | Aprovado | Médio | Teste |
| RF-RST-02 | Agrupar problemas por tipo de irregularidade | Funcional | Should | Entrevista com stakeholders | Em inspeção | Médio | Teste |
| RF-RST-03 | Indicar onde cada problema foi encontrado | Funcional | Must | Entrevista com stakeholders | Aprovado | Grande | Teste |
| RF-RST-04 | Descrever problemas e sugerir correções | Funcional | Must | Entrevista com stakeholders | Aprovado | Médio | Análise |
| RF-RST-05 | Disponibilizar versão corrigida do artefato | Funcional | Should | Entrevista com stakeholders | Em inspeção | Grande | Análise |
| RF-RST-06 | Gerar documento com problemas e correções | Funcional | Should | Entrevista com stakeholders | Em inspeção | Médio | Teste |
| RQ-RST-01 | Resultados claros e organizados | Qualidade (Usabilidade) | Should | ISO/IEC 25010 | Especificado | Pequeno | A definir (reescrever) |
| RQ-RST-02 | Correspondência entre problemas e artefatos | Qualidade (Integridade) | Must | ISO/IEC 25010 | Em inspeção | Pequeno | Teste |
| RQ-RST-03 | Diferenciar visualmente os tipos de problema | Qualidade (Usabilidade) | Could | ISO/IEC 25010 | Em inspeção | Médio | Demonstração |
| RES-RST-01 | Resultados baseados na resposta da LLM | Restrição | Must | Escopo (Doc. de Visão) | Aprovado | Pequeno | Inspeção |
| RES-RST-02 | Versão corrigida preserva o conteúdo sem problemas | Restrição | Must | Equipe técnica | Aprovado | Pequeno | Inspeção |

### 2.6 Armazenamento e Histórico

| ID | Requisito (resumo) | Tipo | Prioridade | Origem | Estado | Esforço | Verificação |
|---|---|---|---|---|---|---|---|
| RF-HIS-01 | Armazenar inspeções e resultados | Funcional | Must | Doc. de Visão | Aprovado | Pequeno | Teste |
| RF-HIS-02 | Associar inspeção ao usuário e aos artefatos | Funcional | Must | Doc. de Visão | Aprovado | Pequeno | Teste |
| RF-HIS-03 | Registrar data e hora da inspeção | Funcional | Must | Doc. de Visão | Aprovado | Pequeno | Teste |
| RF-HIS-04 | Consultar o histórico | Funcional | Must | Doc. de Visão | Aprovado | Médio | Teste |
| RF-HIS-05 | Ver detalhes de uma inspeção anterior | Funcional | Should | Doc. de Visão | Aprovado | Médio | Teste |
| RF-HIS-06 | Excluir registros do histórico | Funcional | Could | Doc. de Visão | Adiado | Pequeno | Teste |
| RQ-HIS-01 | Integridade dos dados das inspeções | Qualidade (Integridade) | Must | ISO/IEC 25010 | Especificado | Pequeno | A definir (reescrever) |
| RQ-HIS-02 | Histórico fácil de consultar | Qualidade (Usabilidade) | Should | ISO/IEC 25010 | Especificado | Pequeno | A definir (reescrever) |
| RQ-HIS-03 | Cada usuário vê só o próprio histórico | Qualidade (Segurança) | Must | ISO/IEC 25010 | Aprovado | Pequeno | Teste |
| RES-HIS-01 | Persistência em banco de dados | Restrição | Must | Equipe técnica | Aprovado | Pequeno | Inspeção |
| RES-HIS-02 | Histórico associado a usuário e artefatos | Restrição | Must | Equipe técnica | Especificado | Pequeno | Inspeção |


