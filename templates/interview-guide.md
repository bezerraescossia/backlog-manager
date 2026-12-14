# Interview guide template

Question bank for interviewing the client, conducted by a team member (the interviewer). The client never talks to the agent. It is not an upfront questionnaire: when open Pendências need the client, the agent picks the matching questions from this bank, adds specific ones, writes the result to `interviews/<project>/roteiro.md` (or `roteiro-<item-key>.md` when it comes from the elaboration of a single item) and, once filled in by the interviewer, reads it back. Output in Brazilian Portuguese. The file is a working document, not backlog state: Jira remains the source of truth.

````
# Roteiro de entrevista: <nome do projeto>

## Como usar (para o entrevistador)
- Faça perguntas abertas e uma de cada vez. Deixe o cliente falar.
- Registre as respostas com as palavras do cliente. Não complete o que não foi dito.
- Se o cliente não souber, escreva "Não sabe". Se a pergunta não se aplica, escreva "Não se aplica". Não deixe em branco.
- Anote números, nomes de sistemas e prazos exatos sempre que surgirem.
- Perguntas marcadas com (*) são essenciais. Se faltar tempo, priorize-as.

## Contexto conhecido
<resumo da descrição do projeto, apenas como contexto. Pode conter suposições: confirme tudo com o cliente>

## 1. Contexto e problema
- (*) Qual problema ou oportunidade motiva este projeto?
  Resposta:
- (*) Quem sente esse problema hoje e com que frequência?
  Resposta:
- Como o problema é resolvido hoje, e o que não funciona nisso?
  Resposta:

## 2. Usuários e necessidades
- (*) Quem vai usar a solução? Existem perfis diferentes?
  Resposta:
- O que cada perfil precisa conseguir fazer?
  Resposta:
- Quem sente o problema com mais força e toparia testar primeiro?
  Resposta:

## 3. Objetivo e resultado esperado
- (*) O que a solução precisa entregar para ser considerada um sucesso?
  Resposta:
- (*) Como o sucesso será medido? Qual é o valor de hoje e qual é a meta?
  Resposta:
- Em quanto tempo se espera ver resultado?
  Resposta:

## 4. Escopo
- (*) O que precisa estar na primeira entrega?
  Resposta:
- O que explicitamente não faz parte do projeto?
  Resposta:

## 5. Mercado e concorrentes
- Quem já resolve esse problema? O que o cliente conhece de concorrentes ou soluções parecidas?
  Resposta:
- O que torna esta solução diferente ou melhor?
  Resposta:

## 6. Tecnologia e integrações
- Existem sistemas atuais com os quais a solução precisa conversar?
  Resposta:
- Há restrições ou preferências de tecnologia, infraestrutura ou fornecedores?
  Resposta:

## 7. Restrições legais e de conformidade
- Há regulamentações, políticas internas ou licenças que se aplicam (por exemplo, dados pessoais)?
  Resposta:

## 8. Negócio
- Como o projeto gera valor ou receita? Quem paga?
  Resposta:
- Quais são os custos principais conhecidos?
  Resposta:
- Como os usuários serão alcançados ou convencidos a usar?
  Resposta:

## 9. Premissas, dependências e riscos
- O que está sendo assumido como verdadeiro?
  Resposta:
- O que precisa existir ou acontecer antes (times, sistemas, decisões)?
  Resposta:
- O que pode dar errado?
  Resposta:

## 10. Partes interessadas
- (*) Quem patrocina e quem decide? Quem mais precisa ser ouvido?
  Resposta:

## Perguntas específicas do projeto
<adicionadas pelo agente a partir do contexto do projeto>

## Observações do entrevistador
<qualquer informação relevante fora das perguntas>
````

Rules:
- Include only the questions that match an open Pendência. Keep the block structure and the (*) markers.
- Each question cites the Jira item it comes from (for example "Origem: PROJ-12") so the answer maps back to the item.
- The project description is context, not an answer: it may hold guesses, so the interviewer confirms everything with the client.
- Domain-specific questions go in their own section, never mixed into the base blocks.
