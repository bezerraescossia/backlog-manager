# Backlog Manager

Kit de regras, templates e skills para descobrir, criar, detalhar e sincronizar com o Jira o backlog de alto nível de um projeto (Épicos e seus itens filhos), com apoio de um agente de IA (Claude Code). O repositório guarda apenas **metodologia**: nunca guarda o estado do backlog. O Jira é a única fonte da verdade.

## Para quem é

Para o time que monta e mantém backlogs com o agente. Quem só precisa usar o kit lê as seções "Metodologia" e "Como usar". Quem vai alterar as regras lê também "Estrutura do repositório" e "Convenções".

## Metodologia

O trabalho segue três fases, sempre nesta ordem, e o Jira apoia todas elas. Nem todo projeto precisa de todas: o usuário decide o ponto de entrada (por exemplo, um produto já estabelecido entra direto no Desenvolvimento). Cada fase tem uma skill, e todos os itens viram cards no Jira, com os mesmos dois fluxos de coluna do quadro (um para o Épico, outro para seus itens filhos).

| Fase | O que acontece | Épico no Jira | Skill |
|------|----------------|---------------|-------|
| Ideação | Valida o negócio: entende o projeto e pesquisa o que o time precisa saber. Termina no Lean Canvas | `Ideação` | `ideation` |
| PoC | Valida tecnicamente as hipóteses de solução, com experimentos de critérios definidos antes. Termina em uma decisão de seguir ou não | `PoC: <nome>` | `poc` |
| Desenvolvimento | Propõe o roadmap de Épicos por valor e os itens filhos, curtos | Épicos por valor | `roadmap` |

A elaboração (detalhar o card na coluna Elaboration), o planejamento técnico (coluna Plan) e o acesso ao Jira não são fases: são regras compartilhadas em `core/` (`core/elaboration.md`, `core/plan.md` e `core/jira.md`), usadas por todas as skills.

### Fluxo entre as fases

```mermaid
flowchart TD
    INI(["Projeto"]) --> ENT{"Ponto de entrada<br/>decide o usuário"}

    IDE["Ideação<br/>Épico Ideação, Spikes de pesquisa<br/>e Lean Canvas"]
    POC["PoC<br/>Desenho de soluções em HTML (pausa para a equipe),<br/>depois Épico PoC: nome, uma hipótese principal<br/>testada em fatias verticais"]

    subgraph DEV["Desenvolvimento: Épicos por valor e itens filhos"]
        MVP["Produto novo: o primeiro Épico<br/>é o MVP"]
        FEAT["Um Épico por feature,<br/>um de cada vez"]
        MVP --> FEAT
    end

    ENT -->|"negócio incerto"| IDE
    ENT -->|"negócio claro,<br/>solução incerta"| POC
    ENT -->|"negócio claro,<br/>solução clara,<br/>produto novo"| MVP
    ENT -->|"negócio claro,<br/>solução clara,<br/>produto estabelecido,<br/>novas features"| FEAT

    IDE -->|"Épico em Closed"| PRX{"Próxima fase<br/>decide o usuário"}
    PRX -->|"risco técnico em aberto"| POC
    PRX -->|"Desenvolvimento direto"| MVP

    POC -->|"Épico em Closed"| GO{"Decisão registrada<br/>só o usuário decide"}
    GO -->|"seguir"| MVP
    GO -->|"não seguir ou<br/>mudar de rumo"| POC
```

O agente propõe o ponto de entrada, a próxima fase e a decisão de seguir, mas só o usuário decide. Uma fase pulada de propósito é registrada em Premissas do primeiro Épico criado.

### Uma fase de cada vez

Um projeto novo começa, por padrão, com um Épico `Ideação` (projetos antigos têm um Épico `Descoberta`, que vale como Ideação). Nenhum outro Épico, e nenhum item filho de outro Épico, é criado no Jira até que ele esteja em **Closed**. Depois, o usuário decide a próxima fase, em uma seção "Próxima fase" do comentário do Lean Canvas: PoC ou Desenvolvimento direto. Cada Épico de PoC, nomeado `PoC: <nome>`, testa uma hipótese principal, e um projeto pode ter vários. Os Épicos de desenvolvimento só nascem quando os Épicos de PoC que o usuário quer seguir estão em **Closed**, com a decisão de aprovar registrada no comentário de resultado de cada um, ou quando o usuário escolheu o Desenvolvimento direto. Pular fases é uma escolha prevista, registrada em Premissas do primeiro Épico criado. Dispensar um gate no meio de uma fase é exceção, só o usuário pode fazer, de forma explícita, e só o usuário decide seguir ou não: o agente apenas propõe. O fluxo entre fases está em `core/phase-gates.md`.

A Ideação tem duas partes:
- **Spikes de pesquisa**, com fontes citadas: mercado e concorrentes, tecnologias e arquitetura, restrições legais e de conformidade. Não há Spikes específicos de cada projeto: o texto dos padrões é adaptado ao projeto. O resultado de cada Spike é um comentário no próprio card, no formato de `.claude/skills/ideation/references/spike-result.md`.
- **Pendências**: perguntas que alguém sabe responder diretamente (o problema, os usuários, quem decide, quem paga). Elas ficam no Épico e nunca viram Spike. Quando dependem do cliente, o agente gera um roteiro para o entrevistador. O cliente nunca conversa com o agente.

O resultado da Ideação é o **Lean Canvas**, postado como comentário final do Épico. Ele descreve o problema, os clientes e as capacidades, e é agnóstico ao "como": nenhuma ferramenta, arquitetura ou formato.

A **PoC** começa desenhando as soluções possíveis, porque o Lean Canvas diz o quê e nunca o como. O agente gera um documento HTML (`projects/<projeto>/solucoes.html`) com as opções, cada uma com origem declarada (equipe, cliente, pesquisa ou proposta do agente), suposições críticas, riscos e eixos de progressão. Depois há uma pausa: o usuário leva o documento à equipe técnica, que discute, corrige e acrescenta propostas suas, e só quando o usuário fecha o conjunto de opções a PoC segue. O documento aprovado é anexado ao primeiro Épico criado a partir dele.

Cada opção escolhida vira uma hipótese principal e um Épico `PoC: <nome>`. Dentro dele, a hipótese é testada em **fatias verticais**: Experimentos ponta a ponta, de 2 a 4, em que a primeira é o caminho mais fino que funciona, cada seguinte acrescenta uma restrição ou cenário e a última é o cenário completo. Cada fatia bloqueia a seguinte, e se uma reprova as demais não rodam. Todo Experimento do Épico é uma fatia e leva `(fatia N)` no início do título. O que não é um teste ponta a ponta é um Spike (pesquisa ou aprendizado) ou um Enabler (algo a construir de que as fatias dependem), que bloqueia a primeira fatia que precisa dele. Cada fatia tem métrica, critérios de sucesso e de fracasso definidos antes e uma duração limitada. Com várias opções, as fatias usam os mesmos eixos para o resultado ser comparável. O resultado é um comentário no Épico, com o resultado de cada fatia, o veredito da hipótese e o envelope validado (até onde a solução se sustenta), e a decisão é do usuário. A ideia segue o Lean Startup (hipótese, experimento, aprendizado validado, seguir ou mudar de rumo), com gate leve para não virar burocracia.

### Desenvolvimento: MVP e features futuras

O MVP é a menor entrega que valida a proposta de valor e costuma ser o primeiro Épico (às vezes alguns). O "Objetivo" do Épico começa com "MVP:". As features futuras são Épicos posteriores, criados um de cada vez, depois de aprender com o MVP. Um Épico precisa poder ser fechado, sem Épico guarda-chuva que fica aberto para sempre. Em um produto estabelecido, todo Épico é de feature e nenhum é MVP.

### Hierarquia

Épico > item filho > Sub-task. Os tipos de item filho são Story, Bug, Enabler, Spike e Experimento, todos diretamente sob o Épico, ligados pelo campo `Parent`. Cada item filho pode ter Sub-tasks nativas do Jira, criadas só na etapa de Plan (`core/plan.md`). Não existem outros níveis (Iniciativa, Task), a menos que o usuário peça. Os Épicos de desenvolvimento nascem dos blocos do Lean Canvas e da PoC aprovada (ou, sem eles, do contexto que o usuário informa), por resultado de valor para o usuário.

### Quadro e quem move os cards

O Épico e os itens filhos seguem fluxos de coluna diferentes.

**Épico**: Backlog > Elaboration > Implementation > Closed.

```mermaid
flowchart LR
    BL2["Backlog"] --> EL2["Elaboration"] --> IM2["Implementation"] --> CL2["Closed"]

    AGE1["Agente cria o Épico<br/>com a Descrição completa"] -.-> BL2
    AGE2["Agente propõe e cria<br/>os itens filhos"] -.-> EL2
```

**Item filho** (Story, Bug, Enabler, Spike, Experimento): Backlog > Elaboration > Plan > Ready for Implementation > Implementation > UAT > Closed.

```mermaid
flowchart LR
    BL["Backlog"] --> EL["Elaboration"] --> PL["Plan"] --> RD["Ready for<br/>Implementation"] --> IM["Implementation"] --> UA["UAT"] --> CL["Closed"]

    AG1["Agente cria o card<br/>com a Parte 1 do template"] -.-> BL
    AG2["Agente acrescenta a Parte 2:<br/>critérios de aceite e Pendências"] -.-> EL
    AG3["Agente acrescenta a Parte 3:<br/>plano técnico e Sub-tasks"] -.-> PL
    PEN["Card com label pending não deve<br/>sair de Elaboration até resolver a Pendência"] -.-> RD
```

Setas cheias são movimentos de coluna, feitos só pelo usuário na interface do Jira. Setas pontilhadas são o que o agente faz em cada coluna, sem nunca mover o card.

**O agente nunca muda o status de um card.** Quem move é o usuário, na interface do Jira:
1. A skill da fase cria o Épico em Backlog, com a Descrição completa (`core/templates/epic.md`).
2. O usuário move o Épico para Elaboration. O agente propõe e cria os itens filhos lá, em Backlog, um lote por vez (`core/elaboration.md`, "Epic elaboration"): a Story tem a frase "Como... quero... para...", o Spike tem só a pergunta principal.
3. O usuário move o Épico para Implementation quando o conjunto de filhos estiver bom: esse é o sinal de que o planejamento foi aprovado. Um novo filho ainda pode ser criado depois, sem mover o Épico de volta.
4. Cada item filho segue seu próprio fluxo: o usuário move o card para Elaboration (Parte 2, critérios de aceite em EARS e Planguage, `core/elaboration.md`), depois para Plan (Parte 3, plano técnico e Sub-tasks nativas do Jira, `core/plan.md`), e só então para Ready for Implementation. O time conduz o card pelas colunas seguintes. Um Spike e um Experimento seguem o mesmo fluxo, com a pesquisa ou o teste feito com o card em Implementation, quando o usuário pede.

Um Épico criado antes dessa mudança, com filhos já em Backlog sem o Épico ter passado pela sua própria Elaboration, fica como está: o planejamento dele é tratado como já aprovado, sem migração retroativa.

### Pendências e a label `pending`

Tudo o que é desconhecido vira Pendência no card, e o card recebe a label `pending`. Um card `pending` **não deve sair de Elaboration** (nem para Plan) enquanto a Pendência não for resolvida. O usuário decide a movimentação, mas o agente aponta qualquer card `pending` que esteja além de Elaboration.

### Gates e auditoria

Três portões de qualidade, descritos em `core/gates.md`:
- **Gate 1 (Backlog):** o item segue o template, nada foi inventado, tem Épico pai, não duplica outro e não tem critérios de aceite nem solução de design ainda. Para o Épico, esse é o único gate: seus itens filhos não entram aqui, são propostos depois, na Elaboration do próprio Épico.
- **Gate 2 (Elaboração):** critérios verificáveis (sem termos vagos como "rápido" ou "intuitivo"), requisitos não funcionais do Épico respeitados, conteúdo específico do tipo completo e, para Story, o checklist INVEST.
- **Gate 3 (Plan):** o plano técnico cita os critérios de aceite que atende, e cada Sub-task é um passo curto e verificável, sem critério de aceite próprio.

Mesmo sem mover cards, o agente **audita** os gates sempre que lê o quadro e aponta os problemas encontrados, sem alterar nada. A decisão de voltar ou manter o card é do usuário.

### Itens grandes

Uma Story que não cabe em uma sprint é dividida em fatias verticais (nunca por camada técnica), com base nos padrões de divisão de Richard Lawrence. O item original continua existindo como uma das partes, nunca é apagado. A divisão só acontece com aprovação.

## Regras invioláveis

Estão em `AGENTS.md`, que o agente sempre carrega:
1. O Jira é a única fonte da verdade.
2. Nada é criado, editado ou removido no Jira sem um rascunho mostrado e uma aprovação explícita daquela mudança.
3. A hierarquia é Épico > item filho > Sub-task, e a Sub-task só nasce na etapa de Plan do item filho.
4. Nada é inventado: informação ausente vira pergunta ou Pendência.
5. Trabalho em passos pequenos: propor, confirmar, seguir. Nunca um backlog inteiro de uma vez.
6. O acesso ao Jira é só pelo MCP da Atlassian.
7. As fases vêm em ordem (Ideação, PoC, Desenvolvimento), e o usuário decide quais o projeto adota.
8. O agente nunca muda o status de um card.
9. Um item `pending` não sai de Elaboration (nem para Plan).
10. O Lean Canvas é agnóstico ao "como", e a decisão de seguir ou não depois da PoC é do usuário.

## Como usar

**Pré-requisitos:** Claude Code com o MCP da Atlassian conectado e autenticado (`/mcp`) ao site do Jira. O agente informa e para se o MCP não estiver disponível. A chave do projeto Jira é informada a cada uso, e todo plano de escrita a mostra no topo antes da aprovação.

**Skills**, invocadas no Claude Code:

| Comando | Quando usar |
|---------|-------------|
| `/ideation <nome> <descrição curta>` | Começar um projeto, ou continuar uma Ideação em andamento |
| `/poc` | Depois da Ideação (se a "Próxima fase" for PoC) ou como ponto de entrada, para desenhar as soluções com a equipe técnica, propor hipóteses em fatias, criar um Épico `PoC: <nome>` e registrar o resultado |
| `/roadmap` | Depois da PoC aprovada, com o Desenvolvimento direto escolhido, ou como ponto de entrada (por exemplo, produto estabelecido), para criar Épicos de desenvolvimento e itens filhos |

Detalhar cards nas colunas Elaboration e Plan, resolver Pendências e dividir itens grandes não tem skill própria: peça ao agente e ele segue `core/elaboration.md` ou `core/plan.md` a partir do Épico pai do card.

Em toda escrita o agente mostra um plano em tabela (operação, tipo, Épico pai, resumo, campos), espera sua aprovação, executa e relê o Jira para confirmar o resultado.

**Roteiros para o cliente:** quando há Pendências que só o cliente responde, o agente grava um roteiro em `projects/<projeto>/`. Essa pasta é um buffer de rascunhos, temporária e ignorada pelo git, que também guarda resultados de Spikes, o Lean Canvas e propostas de backlog antes do envio ao Jira (regras em `core/drafts.md`). O entrevistador devolve o arquivo preenchido, o agente resume as respostas para validação e só então propõe atualizar o Jira.

## Estrutura do repositório

```
AGENTS.md              regras invioláveis e mapa, sempre carregado pelo agente
core/                  compartilhado entre as fases, lido sob demanda
  phase-gates.md       fluxo entre fases, ponto de entrada, como detectar a fase, dispensa
  jira.md              campos, tipos, labels, quadro, MCP, plano e aprovação
  elaboration.md       elaborar o Épico (criar os filhos) e o item filho (critérios de aceite), resolver Pendências
  plan.md              planejar o item filho: plano técnico e Sub-tasks
  drafts.md            buffer de rascunhos em projects/ antes do envio ao Jira
  gates.md             Gate 1, Gate 2, Gate 3, INVEST, auditoria
  templates/           epic  story  bug  enabler  spike  experiment
.claude/skills/
  ideation/            SKILL.md e references/ (rules, spike-result, lean-canvas, interview-guide)
  poc/                 SKILL.md e references/ (rules, solution-design, poc-result)
  roadmap/             SKILL.md e references/ (splitting)
```

O `AGENTS.md` carrega o mínimo, e os demais arquivos são lidos só quando relevantes: cada skill de fase lê apenas o `references/` que o passo em execução indica, e o que é compartilhado fica em `core/`. Assim o contexto do agente fica enxuto em cada fase.

## Convenções

- **Idioma:** instruções, regras e skills em inglês. Conteúdo do backlog (títulos, descrições, critérios) em português do Brasil.
- **Campos preenchidos no Jira:** Resumo, Descrição e Labels, além do tipo, do `Parent` e dos vínculos de dependência. Campos personalizados específicos do projeto não são preenchidos pelo kit, com uma exceção: os que o Jira exige na criação (por exemplo, no Experimento, "Início do experimento" e "Épico relacionado"). Esses vão no plano de escrita, com o valor derivado do Épico quando possível (o link) ou informado pelo usuário, nunca inventado. Recomenda-se ocultar os demais e manter tudo na Descrição. A label `pending` precisa estar disponível também no tipo Épico.
- **Dependências:** são vínculos `Blocks` do Jira ("bloqueia" e "é bloqueado por"), criados depois dos itens, um por linha do plano e com aprovação de cada um. O agente aponta um item em andamento cujo bloqueador ainda não foi fechado. A MCP da Atlassian não remove vínculos: quando um vínculo precisa sair, o agente indica qual e o usuário o apaga na interface do Jira.
- **Prioridade:** o agente nunca preenche. Pode sugerir uma ordem em texto, e a decisão é do usuário.
- **Parágrafos contínuos:** nos arquivos Markdown, cada parágrafo fica em uma única linha, sem quebras manuais.
- **Alterando o kit:** uma regra vale em um único lugar. Ao mudar uma, procure por referências no `AGENTS.md`, nas skills e nos templates.
