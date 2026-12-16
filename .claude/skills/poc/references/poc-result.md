# PoC result template

Posted as the final comment on the PoC Epic (`PoC: <nome>`) when its slices are concluded or the progression stopped at a failed one. It is not part of the Description. Output in Brazilian Portuguese. A comment is a write: show the draft and get approval before posting. The decision itself belongs to the user and the team, never to the agent.

```
## Hipótese testada
<a hipótese do Épico, em uma linha>

## Resultado por fatia
| Fatia | O que acrescenta à anterior | Critério de sucesso e de fracasso (definidos antes) | Resultado medido | Alcançada | O que quebrou |
|-------|------------------------------|------------------------------------------------------|------------------|-----------|---------------|
| <chave, fatia N> | <restrição ou cenário> | <copiado do card, sem reescrever> | <valor ou condição observada> | Sim, não ou não executada | <restrição que fez a solução falhar, ou "Nada"> |

## Veredito da hipótese
<validada, refutada ou inconclusiva, com base na última fatia alcançada e nos critérios do Épico>

**Envelope validado**: <até onde a solução se sustenta: restrições e cenários comprovados, e a primeira restrição que quebrou>

**Comparabilidade**: <com mais de uma opção, o que é comparável entre elas e o que não é, ou "Opção única">

## Spikes e Enablers
- <chave: o que foi aprendido ou entregue e como isso pesou nas fatias>

## Decisão proposta
<aprovar para desenvolvimento, refutar, ajustar a hipótese e testar de novo, ou adiar, com uma linha de justificativa>

## O que muda no desenvolvimento
- <capacidades do Lean Canvas que seguem para Epics de desenvolvimento, restrições descobertas e riscos que continuam abertos>

## Decisão registrada
<preenchido só depois que o usuário decidir: data, quem decidiu e o que foi decidido>
```

Rules:
- Success and failure criteria are copied from each slice card. They are never softened after seeing the result.
- Slices after a failed one are reported as "não executada".
- Spikes and Enablers give context and have no verdict: only slices (Experimentos) do.
- Do not present unsourced claims as facts. Every result must trace to evidence in the slice card or its comments.
- "Decisão proposta" is a proposal. The section "Decisão registrada" is filled only after the user decides. Without it, the gate in `core/phase-gates.md` stays closed.
