# Enabler template

Technical work that enables other items (architecture, infrastructure, tooling, tech debt). Three phases. Each part is added on top of the previous one; never rewrite an earlier part. Output in Brazilian Portuguese.

## Part 1: Backlog (short)

Summary (Jira field): short phrase naming the technical capability.

Description:

```
**Objetivo**: <1 to 2 sentences: what is being enabled>

**Habilita**: <which Stories/Epics depend on this, if known>

**Pendências**: <open questions, or "Nenhuma">
```

If there are open questions, add the `pending` label.

## Part 2: Elaboration (detailed)

```
## Justificativa técnica
<por que é necessário agora>

## O que habilita
<itens ou capacidades que dependem deste>

## Critérios de aceite

### Funcionais (EARS)
- <same EARS patterns as story.md>

### Qualidade (Planguage)
Only for measurable requirements. Same fields as story.md.

## Pendências
<open questions, or "Nenhuma">
```

## Part 3: Plan (technical)

Added when the Enabler enters Plan, following `core/plan.md`'s Part 3 template. Never rewrite Parts 1 or 2.
