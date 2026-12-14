```mermaid
stateDiagram-v2
    [*] --> Proposto
    Proposto --> Elicitado: registrar
    Proposto --> Descartado: fora do escopo
    Elicitado --> Especificado: documentar com ID
    Especificado --> EmRevisao: submeter à inspeção
    EmRevisao --> Especificado: defeitos encontrados (corrigir)
    EmRevisao --> Acordado: aprovado
    EmRevisao --> Descartado: duplicado / fundido / sem valor
    Acordado --> Adiado: priorizado como Could/Won't
    Adiado --> Acordado: repriorizado
    Acordado --> EmImplementacao: entra na sprint
    EmImplementacao --> Implementado: concluído
    Implementado --> EmImplementacao: falhou no teste
    Implementado --> Validado: teste / usuários aprovam
    Acordado --> EmRevisao: solicitação de mudança
    Validado --> EmRevisao: solicitação de mudança
    Validado --> [*]
    Descartado --> [*]

    EmRevisao: Em revisão
    EmImplementacao: Em implementação
```