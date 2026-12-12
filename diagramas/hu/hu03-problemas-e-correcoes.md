# HU-03 · Entender os problemas e como corrigi-los

## Requisito original

RF-RST-04 – O sistema deve apresentar uma descrição dos problemas encontrados e sugestões para sua correção.

## História de usuário

Como cliente que escreveu os próprios requisitos sem ajuda de um analista,  
quero ver o que está errado em cada requisito, com uma sugestão de como corrigir,  
para melhorar meu texto sozinho sem depender de um especialista.

## Critérios de aceitação

1. Dado que a inspeção encontrou problemas,  
   quando eu abrir o resultado,  
   então cada problema mostra o tipo (ambiguidade, incompletude, inconsistência etc.), o trecho do artefato onde foi encontrado e uma sugestão de correção.
2. Dado que um problema tem uma sugestão de correção,  
   quando eu clicar em "Copiar sugestão",  
   então o texto sugerido é copiado para que eu possa usar no meu artefato.
3. Dado que a inspeção não encontrou nenhum problema,  
   quando eu abrir o resultado,  
   então o sistema informa que nenhum problema foi encontrado, em vez de mostrar uma lista vazia.

