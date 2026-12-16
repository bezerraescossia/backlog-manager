# PoC result template

Posted as the final comment on the PoC Epic (`PoC`) when its Experimentos are concluded. It is not part of the Description. Output in Brazilian Portuguese. A comment is a write: show the draft and get approval before posting. The decision itself belongs to the user and the team, never to the agent.

```
## Hipóteses testadas
- <Experimento (chave Jira): hipótese em uma linha, marcada como principal ou premissa>

## Resultado por hipótese
| Hipótese | Critério de sucesso e de fracasso (definidos antes) | Resultado medido | Veredito |
|----------|------------------------------------------------------|------------------|----------|
| <chave> | <copiado do card, sem reescrever> | <valor ou condição observada> | Validada, refutada ou inconclusiva |

## Decisão proposta
<aprovar para desenvolvimento, refutar, ajustar a hipótese e testar de novo, ou adiar, com uma linha de justificativa por hipótese>

## O que muda no desenvolvimento
- <capacidades do Lean Canvas que seguem para Epics de desenvolvimento, restrições descobertas e riscos que continuam abertos>

## Decisão registrada
<preenchido só depois que o usuário decidir: data, quem decidiu e o que foi decidido>
```

Rules:
- Success and failure criteria are copied from each Experimento card. They are never softened after seeing the result.
- Do not present unsourced claims as facts. Every result must trace to evidence in the Experimento card or its comments.
- "Decisão proposta" is a proposal. The section "Decisão registrada" is filled only after the user decides. Without it, the gate in `core/phase-gates.md` stays closed.
