---
name: matt-into-potato
description: Converte uma ou mais issues/tickets do fluxo Matt em prompt pronto para /poteto-mode, /swarm, autopilot ou grafo de spec (1 PR), auditando drift e sobreposição no repo vivo.
license: MIT
metadata:
  version: 0.1.0
disable-model-invocation: true
---

# Matt into Potato

Transforma 1 issue, um lote independente ou um grafo de spec (saída de `grill-with-docs`/`to-tickets`) em um prompt proporcional e pronto para colar no P Stack, **sem** editar o repo alvo e **sem** ativar o modo de execução.

Os passos 1 e 2 são o **motor único de auditoria** — valem igual para todos os modos e acontecem antes de qualquer subagente abrir worktree.

## 1. Ler as issues e o estado dos bloqueios

Busque cada issue/ticket informado, seus comentários, `Parent` e cada item em `Blocked by`. Para cada bloqueador, verifique no tracker e no git se fechou e o que entrou no branch base (registre o SHA base).

Quando houver mais de uma issue, marque:

- Arestas de dependência internas (o que bloqueia o quê e qual é a **fronteira** inicial desbloqueada).
- Tickets com portão humano explícito (`prototype`, `always_human` ou critério que exija aprovação do dono).

*Pronto quando:* título, ACs, labels/portões humanos, bloqueadores e estado real na base estiverem registrados para todas as issues.

## 2. Auditar contra o repo vivo

Confira no disco do repo alvo:

- `git log` recente e SHA base nas áreas afetadas.
- Caminhos, arquivos e símbolos citados em cada ticket (incluindo cópia congelada vs viva quando houver arquivo movido).
- Ocorrências irmãs por grep (mesmo padrão, classe ou partial em arquivos omitidos pelo ticket).
- `CONTEXT.md` e ADRs citados ou vigentes na área.
- Testes existentes cujos asserts afirmem o comportamento que o ticket contrai ou altera.
- Pré-requisitos de build/ferramenta ausentes no disco que virem restrição de sincronia (ex.: CSS gerado sem binário local).

Quando houver mais de uma issue, monte o **mapa de sobreposição**: arquivos/registros centrais compartilhados, migrations no mesmo app vs apps diferentes e fixtures reaproveitáveis.

Separe cada achado em **fato** (evidência de arquivo/linha/commit) ou **decisão** (escolha do dono ou conflito entre ticket, repo e ADR).

*Pronto quando:* todo drift, arquivo irmão omitido, teste afetado, restrição de build e ponto de sobreposição estiver listado com evidência (ou explicitamente zerado).

## 3. Escolher o modo e fechar decisões

Defina o modo pelo pedido do dono e pelo formato do trabalho (pergunte se não estiver explícito em lote/grafo ou quando houver dúvida sobre merge):

| Caso | Prefixo do prompt |
|---|---|
| 1 issue | `/poteto-mode` |
| N issues para auditoria, cobertura ou relatório | `/swarm` |
| N issues independentes, parar em PR verificado | `/poteto-mode autopilot-stack` |
| N issues independentes, ir até o merge | `/poteto-mode autopilot-full` |
| Grafo de spec (tickets com bloqueios) → 1 PR único | `/poteto-mode` (com *integration branch* + fronteira + `/interrogate`, pronto para review) |

No caso de **grafo de spec**, se o usuário preferir que o Matt construa o grafo, o mesmo resultado da auditoria (decisões travadas + mapa de sobreposição + portões) alimenta `/implement-spec`, seguido de `/interrogate` e prova live na *integration branch*.

Feche as decisões conforme o risco:

- **Limpo** (1 issue, baixo risco, zero drift, modo claro, nenhuma decisão aberta): pule o grill e siga para o prompt **curto**.
- **Com drift, ambiguidade, lote misto ou grafo:** rode uma rodada curta de `grilling` cobrindo só as decisões do dono (conflito ticket × ADR, arquivo irmão, destino de links estacionados, isolamento de arquivo compartilhado, modo de execução). Cada pergunta traz recomendação e trade-off. Se uma pergunta depender da resposta anterior, faça uma rodada encadeada só para ela.
- **Lote autônomo ou grafo:** preserve explicitamente todo ticket com portão humano (ex.: `prototype`) como "parar aguardando aprovação, sem fechar nem mergear" e sem bloquear tickets que não dependam dele.

*Pronto quando:* o modo estiver definido, a fronteira e os portões humanos estiverem claros e não restar nenhuma decisão aberta.

## 4. Escrever o prompt

Entregue o prompt em **um único bloco de código**, começando **sempre** pelo prefixo do modo escolhido na tabela da etapa 3:

- **Curto (Limpo, 1 issue):** prefixo + ponteiro da issue + 1 frase de **prova** na superfície real.
- **Completo (demais casos):**
  - Prefixo do modo + branch/SHA base (no grafo: nome da *integration branch* criada dessa base).
  - Ponteiro de cada issue (URL/número) e da spec-pai quando houver, mantendo o texto lá em vez de copiá-lo.
  - **Decisões fixadas** (do grill, da reconciliação com o repo/ADR e da estratégia de isolamento para arquivos compartilhados).
  - **Restrições e portões:** PR único vs fatiado; em lote independente, uma worktree/branch por issue, nunca stacked; em **grafo de spec**, rodar em paralelo apenas a fronteira desbloqueada, integrar cada ticket verde na *integration branch* antes de abrir a próxima onda e parar em 1 PR pronto para review (sem merge automático); atualizar asserts afetados sem contornar checks; restrições de build/sincronia; trava *"não fechar / não mergear"* para tickets com portão humano.
  - **Done quando** (checagens pass/fail por issue; no grafo, inclui `/interrogate` na diff acumulada da *integration branch*, achados provados corrigidos e worktrees limpas).
  - **Prova exigida** (output real do check/testes, status HTTP, screenshots/fluxo na UI, antes/depois, grep zerado, fixture offline; no grafo, prova ponta a ponta da spec e resumo do `/interrogate`).
  - **Fechamento** (em lote/grafo: trilha `show-me-your-work` + tabela `Issue | PR/Commit | Veredito | Estado | Check | Conflitos/pendências`).

Descreva objetivo, decisões, critério de pronto e prova; deixe o *como* implementar, os comandos internos de build e a escolha de skills para o playbook do P Stack. `poteto-help/references/prompting.md` é a referência canônica de forma.

*Pronto quando:* o bloco começar com o prefixo do modo, puder ser colado direto no P Stack, trouxer prova observável na superfície correta e estiver livre de receita de implementação ou lista de skills.

## Saída

1. Resumo curto do **drift encontrado** (com caminho/linha/commit) e, em lote/grafo, do **mapa de sobreposição e fronteira** — ou `Zero drift encontrado`.
2. O bloco de código único com o prompt pronto.

Encerre após entregar o prompt.
