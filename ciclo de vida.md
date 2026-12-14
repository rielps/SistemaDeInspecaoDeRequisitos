# Ciclo de Vida dos Requisitos

Este documento define os estados pelos quais um requisito do **Sistema de Inspeção de Requisitos** passa, desde o momento em que a necessidade aparece numa entrevista até ser validado no sistema pronto (ou descartado). 

## Diagrama de estados

![Diagrama de estados do ciclo de vida dos requisitos](diagramas/ciclo-de-vida.png)

## Descrição dos estados

| Estado | O que significa no projeto | Como o requisito sai desse estado |
|---|---|---|
| **Proposto** | Uma necessidade foi citada por algum stakeholder durante uma entrevista, mas ainda não foi registrada. | É registrado nas anotações (→ Elicitado) ou percebido como fora do escopo (→ Descartado). |
| **Elicitado** | A necessidade está anotada nas notas da entrevista, ainda em linguagem livre. | É reescrito como requisito com ID e subsistema (→ Especificado). |
| **Especificado** | O requisito está escrito no Documento de Visão com ID no padrão `TIPO-SUBSISTEMA-NN` (ex.: `RF-USU-01`). | É submetido à inspeção (→ Em revisão). |
| **Em revisão** | O requisito está sendo inspecionado pela equipe (ambiguidade, incompletude, erros de escrita), pela norma ISO/IEC 25010 (para qualidade) ou pela GitHub Action de revisão com LLM. | Se tiver defeito, volta para correção (→ Especificado). Se estiver bom, é aprovado (→ Acordado). Se for duplicado ou fundido com outro, é descartado. |
| **Acordado** | A equipe e a professora concordam com o texto; o requisito vira a versão de referência (baseline). | Entra numa sprint (→ Em implementação) ou é adiado por prioridade baixa (→ Adiado). Uma solicitação de mudança o devolve para revisão. |
| **Adiado** | Requisito válido, mas fora do MVP (prioridade *Could* ou *Won't* agora). | Volta a ser priorizado (→ Acordado). |
| **Em implementação** | Está sendo desenvolvido no backend Django / frontend. | Desenvolvimento concluído (→ Implementado). |
| **Implementado** | O código está no repositório. | Passa no teste ou no critério "Como medir" (→ Validado); se falhar, volta (→ Em implementação). |
| **Validado** | Foi confirmado por teste automatizado, inspeção ou teste com usuários, conforme o critério definido em [requisitos-qualidade-restricoes.md](requisitos-qualidade-restricoes.md). | Estado final; só sai se houver solicitação de mudança (→ Em revisão). |
| **Descartado** | Requisito retirado por estar fora do escopo, duplicado ou fundido com outro. Fica registrado para manter o histórico. | Estado final. |

## Por que esses estados

- O estado **Em revisão** tem destaque porque é o centro do projeto: o próprio sistema é uma ferramenta de inspeção de requisitos, e a equipe usa a GitHub Action de revisão com LLM nos seus próprios artefatos.
- O ciclo **Em revisão → Especificado** representa a correção de defeitos encontrados na inspeção, como aconteceu com os requisitos de qualidade reescritos com base na ISO/IEC 25010.
- O estado **Descartado** existe porque o projeto já removeu requisitos (ex.: `RES-USU-02`, `RES-HIS-02`), e é importante não apagar esse histórico.
- **Acordado** separa o que ainda está sendo discutido do que já é baseline, e **Validado** liga o requisito ao critério de aceitação ("Como medir") definido para ele.

O estado atual de cada requisito está em [estado-dos-requisitos.md](estado-dos-requisitos.md).