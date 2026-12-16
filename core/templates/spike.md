# Spike template

Investigation to answer a question. Its output is knowledge, not a feature. Three phases. Each part is added on top of the previous one; never rewrite an earlier part. Output in Brazilian Portuguese.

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

## Resultado esperado
<formato da saída: recomendação, comparativo, protótipo descartável, decisão>

## Critério de conclusão
O spike termina quando <condição verificável>.

## Pendências
<open questions, or "Nenhuma">
```

Rules: a Spike never promises an implementation. It is bounded by its question and a verifiable completion criterion, not by a time-box.

## Part 3: Plan (technical)

Added when the Spike enters Plan, following `core/plan.md`'s Part 3 template: the research approach, broken into Sub-tasks (for example, one per source or method). Never rewrite Parts 1 or 2.
