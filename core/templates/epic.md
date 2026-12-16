# Epic template

Used for the Jira `Description` of an Epic. This Description must be complete from the start, while still being objective: each section is short and details belong to the child items. Child items are not part of this template: they are proposed and created later, during the Epic's own Elaboration (`core/elaboration.md`, "Epic elaboration"), not at the same time as the Epic. Output in Brazilian Portuguese. Never fill a section with invented content: if unknown, write the gap under Pendências and add the `pending` label.

Summary (Jira field): short noun phrase naming the deliverable.

## Description

```
## Contexto e problema
<qual problema ou oportunidade motiva o épico, para quem>

## Objetivo
<1 a 2 frases: o que o épico entrega>

## Resultado esperado e métricas de sucesso
- <resultado de negócio mensurável: métrica, valor atual, meta, prazo de observação>

## Hipótese
Acreditamos que <entrega> resultará em <resultado> para <público>. Saberemos que está certo quando <sinal mensurável>.

## Escopo
**Dentro**
- <capacidade ou entrega incluída>

**Fora**
- <o que não entra>

## Requisitos funcionais (alto nível)
- <capacidade que o sistema deve oferecer, em uma linha. O detalhe fica nas histórias filhas>

## Requisitos não funcionais
Restrições transversais a todo o épico (desempenho, segurança, disponibilidade, conformidade, acessibilidade). Use Planguage quando mensurável.
- Tag: <nome curto>
  Scale: <o que é medido>
  Meter: <como é medido>
  Must: <mínimo aceitável>
  Plan: <meta>

## Premissas e dependências
- <o que assumimos ser verdade ou o que precisa existir antes: times, sistemas, decisões>

## Riscos
- <risco> | <impacto> | <mitigação>

## Partes interessadas
- <papel ou nome: patrocinador, usuários, times envolvidos>

## Critério de conclusão
O épico está concluído quando <condição verificável, por exemplo: todos os itens filhos fechados e métrica X medida>.

## Pendências
<perguntas em aberto, ou "Nenhuma">
```

Rules:
- Requisitos funcionais at this level are capabilities, not acceptance criteria. Acceptance criteria (EARS) belong to the child items in Elaboration.
- Requisitos não funcionais are inherited by every child item. Do not repeat them there unless a child has a stricter value.
- The hypothesis may be omitted for epics that are mandatory work (compliance, tech debt) and have no assumption to validate. Say so explicitly instead of leaving it blank.
- The phase Epics (`Ideação` and `PoC: <nome>`) have their own exceptions, which omit Requisitos funcionais and Requisitos não funcionais with an explicit reason. They are defined in `.claude/skills/ideation/references/rules.md` and `.claude/skills/poc/references/rules.md`, not here.
- If any section has open questions, add the `pending` label to the Epic.
