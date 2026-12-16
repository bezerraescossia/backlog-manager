# Experimento template

Hypothesis-driven work to validate an assumption with real data. Three phases. Each part is added on top of the previous one; never rewrite an earlier part. Output in Brazilian Portuguese.

## Part 1: Backlog (short)

Summary (Jira field): short phrase naming what is being tested.

Description:

```
**Hipótese**: <Acreditamos que <mudança> resultará em <efeito> para <público>>

**Pendências**: <open questions, or "Nenhuma">
```

If there are open questions, add the `pending` label.

## Part 2: Elaboration (detailed)

```
## Hipótese
Acreditamos que <mudança> resultará em <efeito> para <público>.

## Métrica
<o que será medido e como>

## Critério de sucesso e de fracasso
- Sucesso: <valor ou condição>
- Fracasso: <valor ou condição>

## Duração
<período do experimento>

## Decisão após o resultado
<o que fazer se validar, o que fazer se refutar>

## Pendências
<open questions, or "Nenhuma">
```

Rules:
- Success and failure criteria must be defined before the experiment starts, and are never softened after seeing the result.
- In the PoC Epic, an Experimento is always a vertical slice of a candidate solution (an unknown that is not an end-to-end test is a Spike or an Enabler): its Part 1 says what it adds over the previous slice (a constraint or a scenario). See `.claude/skills/poc/references/rules.md`, "Slices".
- In the PoC Epic, an Experimento tests a candidate solution. Its Métrica and criteria may be technical (feasibility, quality, cost, time), not only user demand. Keep it time-boxed: state the Duração.

## Part 3: Plan (technical)

Added when the Experimento enters Plan, following `core/plan.md`'s Part 3 template: the steps to run the experiment, broken into Sub-tasks. Never rewrite Parts 1 or 2.
