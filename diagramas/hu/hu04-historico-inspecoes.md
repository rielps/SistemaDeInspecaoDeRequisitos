# HU-04 · Consultar o histórico de inspeções

## Requisito original

RF-HIS-04 – O sistema deve permitir ao usuário consultar o histórico de inspeções realizadas.

## História de usuário

Como estudante de TI que revisa o mesmo artefato várias vezes,  
quero consultar as inspeções que já fiz,  
para comparar as versões e confirmar se os problemas apontados antes foram corrigidos.

## Critérios de aceitação

1. Dado que já fiz inspeções,  
   quando eu abrir a tela "Histórico",  
   então vejo a lista de inspeções com o nome do artefato, a data e a hora, da mais recente para a mais antiga.
2. Dado que estou vendo a lista do histórico,  
   quando eu clicar em uma inspeção,  
   então vejo os resultados completos daquela inspeção, como foram gerados na época.
3. Dado que outro usuário tem o link de uma das minhas inspeções,  
   quando ele tentar abrir esse link,  
   então o sistema bloqueia o acesso e informa que a inspeção não pertence a ele.

