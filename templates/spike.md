# Spike template

Time-boxed investigation to answer a question. Its output is knowledge, not a feature. Two phases. Part 2 is added on top of Part 1; never rewrite Part 1. Output in Brazilian Portuguese.

## Part 1: Backlog (short)

Summary (Jira field): the investigation topic.

Description:

```
**Pergunta**: <the question to be answered, in one sentence>

**Pendências**: <open questions, or "Nenhuma">
```

If there are open questions, add the `pending` label.

## Part 2: Elaboration (detailed)

```
## Contexto
<por que a pergunta surgiu e o que depende da resposta>

## Perguntas a responder
- <pergunta>

## Limite de tempo
<timebox, e.g. 2 dias>

## Resultado esperado
<formato da saída: recomendação, comparativo, protótipo descartável, decisão>

## Critério de conclusão
O spike termina quando <condição> ou o limite de tempo se esgotar.

## Pendências
<open questions, or "Nenhuma">
```

Rules: a Spike never promises an implementation. Time-box is mandatory.
