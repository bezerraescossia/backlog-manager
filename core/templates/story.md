# Story template

A Story goes through three phases. Each part is added on top of the previous one; never rewrite an earlier part. Output in Brazilian Portuguese.

## Part 1: Backlog (short)

Summary (Jira field): short phrase naming the capability.

Description:

```
Como <persona>, quero <capacidade>, para <benefício>.

Contexto: <1 to 2 lines, optional>

Pendências: <open questions, or "Nenhuma">
```

If there are open questions, add the `pending` label to the Story. No acceptance criteria in this part.

## Part 2: Elaboration (detailed)

Appended to the Description when the Story enters Elaboration.

```
## Critérios de aceite

### Funcionais (EARS)
- Quando <gatilho>, o <sistema> deverá <resposta>.
- Enquanto <estado>, o <sistema> deverá <resposta>.
- Se <condição indesejada>, então o <sistema> deverá <resposta>.
- Onde <funcionalidade presente>, o <sistema> deverá <resposta>.
- O <sistema> deverá <resposta>.  (ubíquo, sem gatilho)

### Qualidade (Planguage)
Include only for measurable quality requirements (performance, availability, etc.).
- Tag: <nome curto>
  Scale: <o que é medido>
  Meter: <como é medido>
  Must: <mínimo aceitável>
  Plan: <meta>
  Wish: <desejável, opcional>

## Pendências
<open questions, or "Nenhuma">
```

Rules:
- One criterion per line, each independently verifiable.
- Use EARS for behavior. Use Planguage only when a number can be measured.
- A Story with the `pending` label that the user moved to Elaboration has its Pendências resolved before Part 2 is added.

## Part 3: Plan (technical)

Added when the Story enters Plan, following `core/plan.md`'s Part 3 template. Never rewrite Parts 1 or 2.
