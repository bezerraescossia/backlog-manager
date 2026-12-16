# Bug template

Three phases. Each part is added on top of the previous one; never rewrite an earlier part. Output in Brazilian Portuguese.

## Part 1: Backlog (short)

Summary (Jira field): short phrase describing the failure.

Description:

```
**Problema**: <1 to 2 sentences: what is wrong and where>

**Impacto**: <who is affected and how>

**Pendências**: <open questions, or "Nenhuma">
```

If there are open questions, add the `pending` label.

## Part 2: Elaboration (detailed)

```
## Passos para reproduzir
1. <passo>

## Resultado esperado
<...>

## Resultado obtido
<...>

## Ambiente
<versão, navegador, dados relevantes, se conhecidos>

## Critérios de correção (EARS)
- Quando <gatilho>, o <sistema> deverá <resposta correta>.
- Se <condição>, então o <sistema> deverá <resposta correta>.

## Pendências
<open questions, or "Nenhuma">
```

Rules: never state a root cause unless it was confirmed. If reproduction steps are unknown, say so under Pendências and add `pending`.

## Part 3: Plan (technical)

Added when the Bug enters Plan, following `core/plan.md`'s Part 3 template. Never rewrite Parts 1 or 2.
