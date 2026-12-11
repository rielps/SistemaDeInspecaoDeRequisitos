# Ciclo de Vida dos Requisitos

**Projeto:** Sistema de Inspeção de Requisitos com LLM
**Referência:** Guia de Estudos CPRE Foundation Level (IREB), seção 6.2 – Gerenciamento do Ciclo de Vida

## 1. Objetivo

Este documento define os estados pelos quais um requisito do projeto passa, desde a sua identificação até o arquivamento, e os eventos que provocam cada mudança de estado. 

## 2. Diagrama de estados

![Diagrama de estados do ciclo de vida dos requisitos](./ciclodevida.png)

> O diagrama mostra o **fluxo principal**. O ciclo completo, com todos os estados e transições (inclusive **Adiado**, rejeição na inspeção, retorno por falta de informação e mudança recusada), está descrito nas seções 3 e 4.

O diagrama tem três **estados compostos**, um para cada fase do requisito:

| Estado composto | Significado |
|---|---|
| **Em especificação** | O requisito está sendo entendido, documentado e revisado. Ainda não pode ser implementado. |
| **Em implementação** | O requisito aprovado entrou em uma sprint e está sendo construído e verificado. |
| **Em operação** | O requisito já foi entregue e está em uso no sistema, sujeito a mudanças. |

Os estados **Adiado**, **Rejeitado** e **Arquivado** ficam fora dessas fases porque representam desvios ou o encerramento do ciclo.

## 3. Descrição dos estados

| Estado | Descrição | Exemplo ilustrativo |
|---|---|---|
| **Proposto** | Necessidade identificada por um stakeholder (cliente, usuário leigo, desenvolvedor, estudante de TI) e registrada no backlog, ainda sem análise. | "Quero ver quanto tempo falta para a análise terminar." |
| **Em análise** | A equipe entende a necessidade, classifica o requisito (RF, RQ ou RES), associa-o a um dos 6 subsistemas e verifica se está no escopo. | A necessidade acima é classificada como RF do subsistema de Inspeção. |
| **Especificado** | O requisito está redigido no formato padrão, com ID único (ex.: `RF-INS-06`), prioridade e, quando cabe, critérios de aceitação. | `RF-INS-06 – O sistema deve informar ao usuário o tempo restante para a conclusão da inspeção.` |
| **Em inspeção** | Revisão do requisito por outro membro da equipe, com base na ISO/IEC/IEEE 29148 e nos critérios do CPRE, procurando ambiguidade, incompletude, inconsistência e falta de verificabilidade. | O revisor aponta que "tempo restante" precisa de critério mensurável. |
| **Aprovado (baseline)** | O PO aceitou o requisito, que entra na baseline do projeto e fica disponível para planejamento. | — |
| **Adiado** | Requisito aprovado mas sem prioridade para a release atual. Continua no backlog para uma release futura. | Exportação do relatório em formatos além do PDF. |
| **Rejeitado** | Requisito recusado por estar fora do escopo, ser inviável ou ser rejeitado pelo PO. | "Treinar uma LLM própria" (fora do escopo: o sistema apenas consome a API). |
| **Em desenvolvimento** | O requisito entrou no sprint backlog e a equipe está implementando. | — |
| **Em verificação** | A implementação está sendo testada contra os critérios de aceitação e, para RQ, contra as métricas definidas. | `RQ-ART-02`: medir se o salvamento ocorre em até 2 segundos. |
| **Implantado** | O requisito foi aceito na revisão da sprint e está disponível no sistema em uso. | — |
| **Em mudança** | Alguém pediu uma alteração em um requisito já implantado. A equipe avalia o impacto da mudança. | Aumentar o limite de 5 tentativas de login em `RQ-USU-02`. |
| **Arquivado** | O registro do requisito (rejeitado ou descontinuado) é mantido no histórico para rastreabilidade, mas não é mais trabalhado. | — |

## 4. Transições

Algumas transições são **retornos**: o requisito volta a um estado anterior para ser corrigido ou refeito (por exemplo, "defeitos encontrados", "teste falhou" e "ambiguidade descoberta").

| De | Para | Evento | Responsável |
|---|---|---|---|
| (início) | Proposto | Necessidade identificada | Stakeholder / equipe |
| Proposto | Em análise | Item priorizado no backlog | PO |
| Em análise | Proposto | Informação insuficiente: é preciso nova elicitação com o stakeholder | Equipe |
| Em análise | Especificado | Requisito redigido como HU/CDU com ID | Equipe |
| Em análise | Rejeitado | Fora do escopo ou inviável | Equipe + PO |
| Especificado | Em inspeção | Requisito enviado para inspeção | Autor do requisito |
| Em inspeção | Especificado | Defeitos encontrados (ambiguidade, incompletude, inconsistência) | Revisor |
| Em inspeção | Aprovado | Requisito sem defeitos e aceito pelo PO | PO |
| Em inspeção | Rejeitado | PO rejeita o requisito | PO |
| Aprovado | Adiado | Sem prioridade na release atual | PO |
| Adiado | Aprovado | Requisito repriorizado | PO |
| Aprovado | Em desenvolvimento | Requisito entra na sprint | Equipe (planejamento da sprint) |
| Em desenvolvimento | Em verificação | Requisito implementado | Desenvolvedor |
| Em verificação | Em desenvolvimento | Teste falhou (critério de aceitação não atendido) | Testador |
| Em desenvolvimento | Em análise | Ambiguidade descoberta durante a implementação | Desenvolvedor |
| Em verificação | Implantado | Aceito pelo PO na revisão da sprint | PO |
| Implantado | Em mudança | Solicitação de mudança recebida | Stakeholder |
| Em mudança | Implantado | Mudança recusada após análise de impacto | PO |
| Em mudança | Em análise | Mudança aprovada: o requisito ganha uma nova versão e volta à especificação | PO |
| Implantado | Arquivado | Funcionalidade descontinuada | PO |
| Rejeitado | Arquivado | Registro guardado no histórico para rastreabilidade | Equipe |
| Arquivado | (fim) | Projeto encerrado | — |

## 5. Decisões de modelagem

- **Inspeção como estado próprio.** O sistema da equipe existe para inspecionar requisitos, então a equipe aplica a mesma prática aos próprios requisitos: nenhum requisito entra na baseline sem passar por **Em inspeção**. IDs repetidos (como `RES-USU-01` e `RES-USU-02` usados também no subsistema de Artefatos) ou um requisito sem verbo (`RF-INS-6 – O sistema informar...`) são exemplos de defeitos que fazem o requisito voltar para **Especificado**.
- **Retorno da implementação para a análise.** Problemas em requisitos muitas vezes só aparecem durante o desenvolvimento. A transição "ambiguidade descoberta" obriga a corrigir o requisito, e não apenas o código.
- **Mudança gera nova versão.** Uma mudança aprovada não altera o requisito implantado diretamente. Ela abre uma nova versão que passa de novo por análise, especificação e inspeção, o que preserva o histórico.
- **Nada é apagado.** Requisitos rejeitados ou descontinuados são arquivados, e não excluídos, para manter a rastreabilidade entre requisitos, artefatos e inspeções.
- **Adiado separado de Rejeitado.** Um requisito válido mas sem prioridade continua no backlog. Ele não se perde junto com os requisitos recusados.

