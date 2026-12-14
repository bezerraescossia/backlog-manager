# Backlog Manager

Kit de regras, templates e skills para descobrir, criar, detalhar e sincronizar com o Jira o backlog de alto nível de um projeto (Épicos e seus itens filhos), com apoio de um agente de IA (Claude Code). O repositório guarda apenas **metodologia**: nunca guarda o estado do backlog. O Jira é a única fonte da verdade.

## Para quem é

Para o time que monta e mantém backlogs com o agente. Quem só precisa usar o kit lê as seções "Metodologia" e "Como usar". Quem vai alterar as regras lê também "Estrutura do repositório" e "Convenções".

## Metodologia

O trabalho segue três etapas, sempre nesta ordem, e o Jira apoia todas elas:

| Etapa | O que acontece | Skill | Regras e templates |
|-------|----------------|-------|--------------------|
| Descoberta | Entender o projeto e pesquisar o que o time precisa saber. Termina no Lean Canvas | `discovery` | `rules/discovery.md`, `templates/spike.md`, `templates/spike-result.md`, `templates/lean-canvas.md`, `templates/interview-guide.md` |
| Backlog | Propor o roadmap de Épicos a partir do Lean Canvas e os itens filhos de cada Épico, curtos | `backlog` | `rules/gates.md`, `templates/<tipo>.md` |
| Elaboração | Detalhar um item por vez, com critérios de aceite verificáveis | `elaboration` | `rules/elaboration.md`, `rules/gates.md` |

A skill `jira-sync` é o procedimento por trás de toda leitura e escrita no Jira.

### Descoberta primeiro

Todo projeto começa com um Épico `Descoberta`. Nenhum outro Épico, e nenhum item filho de outro Épico, é criado no Jira até que o Épico de Descoberta esteja em **Deployed**. Só o usuário pode dispensar essa regra, de forma explícita.

A Descoberta tem duas partes:
- **Spikes de pesquisa**, com fontes citadas: mercado e concorrentes, tecnologias e arquitetura, restrições legais e de conformidade, custos e viabilidade econômica, métricas de sucesso, e até três Spikes específicos do projeto derivados da descrição. O resultado de cada Spike é um comentário no próprio card, no formato de `templates/spike-result.md`.
- **Pendências**: perguntas que alguém sabe responder diretamente (o problema, os usuários, quem decide, quem paga). Elas ficam no Épico e nunca viram Spike. Quando dependem do cliente, o agente gera um roteiro para o entrevistador. O cliente nunca conversa com o agente.

O resultado final é o **Lean Canvas**, postado como comentário final do Épico de Descoberta. A Descoberta não especifica requisitos detalhados.

### Hierarquia

Épico > item filho. Os tipos de item filho são Story, Bug, Enabler, Spike e Experimento, todos diretamente sob o Épico, ligados pelo campo `Parent`. Não existem outros níveis (Iniciativa, Task, Sub-task), a menos que o usuário peça. Os Épicos nascem dos blocos do Lean Canvas, por resultado de valor para o usuário.

### Quadro e quem move os cards

Fluxo do quadro: Backlog > Elaboration > Ready for Implementation > Implementation > UAT > Deployed.

**O agente nunca muda o status de um card.** Quem move é o usuário, na interface do Jira:
1. A skill `backlog` cria os cards em Backlog, curtos: a Story tem a frase "Como... quero... para...", o Spike tem só a pergunta principal.
2. O usuário move o card para Elaboration.
3. A skill `elaboration` encontra os cards nessa coluna e acrescenta a Parte 2 do template: critérios de aceite em EARS (comportamento) e Planguage (qualidade mensurável). Para Spike e Experimento, critérios de conclusão ou sucesso verificáveis.
4. O time conduz o card pelas colunas seguintes. Um Spike segue o mesmo fluxo, e a pesquisa é feita com o card em Implementation, quando o usuário pede.

Os Épicos são criados em Backlog e movidos pelo time. Eles não têm elaboração: nascem completos, seguindo `templates/epic.md`.

### Pendências e a label `pending`

Tudo o que é desconhecido vira Pendência no card, e o card recebe a label `pending`. Um card `pending` **não deve passar de Elaboration para Ready for Implementation** enquanto a Pendência não for resolvida. O usuário decide a movimentação, mas o agente aponta qualquer card `pending` que esteja além de Elaboration.

### Gates e auditoria

Dois portões de qualidade, descritos em `rules/gates.md`:
- **Gate 1 (Backlog):** o item segue o template, nada foi inventado, tem Épico pai, não duplica outro e não tem critérios de aceite nem solução de design ainda.
- **Gate 2 (Elaboração):** critérios verificáveis (sem termos vagos como "rápido" ou "intuitivo"), requisitos não funcionais do Épico respeitados, conteúdo específico do tipo completo e, para Story, o checklist INVEST.

Mesmo sem mover cards, o agente **audita** os gates sempre que lê o quadro e aponta os problemas encontrados, sem alterar nada. A decisão de voltar ou manter o card é do usuário.

### Itens grandes

Uma Story que não cabe em uma sprint é dividida em fatias verticais (nunca por camada técnica), com base nos padrões de divisão de Richard Lawrence. O item original continua existindo como uma das partes, nunca é apagado. A divisão só acontece com aprovação.

## Regras invioláveis

Estão em `AGENTS.md`, que o agente sempre carrega:
1. O Jira é a única fonte da verdade.
2. Nada é criado, editado ou removido no Jira sem um rascunho mostrado e uma aprovação explícita daquela mudança.
3. A hierarquia é Épico > item filho.
4. Nada é inventado: informação ausente vira pergunta ou Pendência.
5. Trabalho em passos pequenos: propor, confirmar, seguir. Nunca um backlog inteiro de uma vez.
6. O acesso ao Jira é só pelo MCP da Atlassian.
7. A Descoberta vem primeiro.
8. O agente nunca muda o status de um card.
9. Um item `pending` não vai de Elaboration para Ready for Implementation.

## Como usar

**Pré-requisitos:** Claude Code com o MCP da Atlassian conectado e autenticado (`/mcp`) ao site do Jira. O agente informa e para se o MCP não estiver disponível. A chave do projeto Jira é informada a cada uso, e todo plano de escrita a mostra no topo antes da aprovação.

**Skills**, invocadas no Claude Code:

| Comando | Quando usar |
|---------|-------------|
| `/discovery <nome> <descrição curta>` | Começar um projeto, ou continuar uma Descoberta em andamento |
| `/backlog` | Depois da Descoberta, para criar Épicos e itens filhos a partir do Lean Canvas |
| `/elaboration` | Para detalhar os cards que você moveu para Elaboration, resolver Pendências ou dividir itens grandes |
| `/jira-sync` | Chamada pelas outras skills. Define como ler e escrever no Jira |

Em toda escrita o agente mostra um plano em tabela (operação, tipo, Épico pai, resumo, campos), espera sua aprovação, executa e relê o Jira para confirmar o resultado.

**Roteiros para o cliente:** quando há Pendências que só o cliente responde, o agente grava um roteiro em `interviews/<projeto>/`. Essa pasta é temporária e ignorada pelo git. O entrevistador devolve o arquivo preenchido, o agente resume as respostas para validação e só então propõe atualizar o Jira.

## Estrutura do repositório

```
AGENTS.md              regras invioláveis e índice, sempre carregado pelo agente
rules/
  discovery.md         Descoberta: Spikes padrão, Pendências, gate
  elaboration.md       elaborar, dividir itens, resolver Pendências
  gates.md             Gate 1, Gate 2, INVEST, auditoria
  jira.md              campos, tipos, labels, quadro, uso do MCP
templates/
  epic.md  story.md  bug.md  enabler.md  spike.md  experiment.md
  spike-result.md      comentário de resultado de um Spike
  lean-canvas.md       comentário final do Épico de Descoberta
  interview-guide.md   banco de perguntas para o entrevistador
.claude/skills/
  discovery/  backlog/  elaboration/  jira-sync/
```

O `AGENTS.md` carrega o mínimo, e os demais arquivos são lidos só quando relevantes, para manter o contexto do agente enxuto.

## Convenções

- **Idioma:** instruções, regras e skills em inglês. Conteúdo do backlog (títulos, descrições, critérios) em português do Brasil.
- **Campos preenchidos no Jira:** Resumo, Descrição e Labels, além do tipo e do `Parent`. Campos personalizados específicos do projeto não são preenchidos pelo kit. Recomenda-se ocultá-los e manter tudo na Descrição. A label `pending` precisa estar disponível também no tipo Épico.
- **Prioridade:** o agente nunca preenche. Pode sugerir uma ordem em texto, e a decisão é do usuário.
- **Parágrafos contínuos:** nos arquivos Markdown, cada parágrafo fica em uma única linha, sem quebras manuais.
- **Alterando o kit:** uma regra vale em um único lugar. Ao mudar uma, procure por referências no `AGENTS.md`, nas skills e nos templates.
