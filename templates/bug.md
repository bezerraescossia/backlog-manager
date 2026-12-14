# Bug template

Two phases. Part 2 is added on top of Part 1; never rewrite Part 1. Output in Brazilian Portuguese.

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
