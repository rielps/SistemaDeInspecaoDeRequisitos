# HU-02 · Solicitar a inspeção de um artefato

## Requisito original

RF-INS-01 – O sistema deve permitir ao usuário solicitar a inspeção de um artefato cadastrado.

## História de usuário

Como estudante de TI que está especificando um sistema,  
quero pedir a inspeção de uma história ou de um caso de uso que já cadastrei,  
para descobrir ambiguidades e lacunas antes de entregar a especificação.

## Critérios de aceitação

1. Dado que tenho um artefato salvo,  
   quando clicar em "Inspecionar",  
   então a inspeção começa e a tela mostra que ela está em andamento.
2. Dado que a inspeção foi concluída,  
   quando o processamento terminar,  
   então sou levado para a tela de resultados daquele artefato.
3. Dado que o serviço da LLM está fora do ar,  
   quando eu pedir a inspeção,  
   então o sistema avisa que não foi possível concluir, sugere tentar mais tarde e o artefato continua sem alteração.

