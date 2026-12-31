---
name: matt-into-potato
description: Estação obrigatória de pré-voo que audita specs, tickets e repo vivo (drift, testes, seams e sobreposição) e emite Manifesto de Pré-voo estruturado em YAML/JSON sem gravar em .factory/.
license: MIT
metadata:
  version: 0.3.0
disable-model-invocation: true
---

# Matt into Potato

Atua como a **Estação de Pré-voo** entre a decomposição de tarefas e a fila de produção autônoma do control plane. Audita specs e o repositório vivo para emitir um **Manifesto de Pré-voo** estruturado em JSON estrito (ou YAML apenas quando solicitado), pronto para validação e importação determinística pelo CLI. O modo `factory` é não-interativo, não consulta tracker e nunca pede respostas ao usuário: qualquer pendência vira `drift_audit.status: needs_human`.

**Fronteira zero-trust (inviolável):**

- **Somente leitura no repositório alvo:** nunca edite código do repo, nunca crie worktrees e nunca dispare execução (`git push`, merge ou workers).
- **Zero escrita em `.factory/`:** nunca grave, crie ou altere arquivos em `.factory/tasks/`, `.factory/specs/`, `.factory/decisions/` ou `.factory/config.yaml`, nunca gere ULIDs ou `contract_hash` e nunca mute fila de produção. O CLI do control plane é a única autoridade que valida o manifesto, calcula `contract_hash`, gera ULIDs e materializa `.factory/tasks/<ulid>-<slug>.md`.
- **DAG imutável pós-aprovação:** após o fechamento do pré-voo e do Gate de Contrato, nenhuma `Task` é criada ou dividida durante o build.

Os passos 1 e 2 formam o **motor único de auditoria** e precedem qualquer decisão de topologia ou portão.

## 1. Ler specs, tickets/tasks e estado dos bloqueios

Receba a spec e as fatias candidatas (`to-tickets`) já fornecidas pelo chamador. No modo `factory`, referências externas são apenas metadados: não consulte tracker, não faça perguntas interativas e não trate a ausência de uma issue como bloqueio técnico.

Verifique em cada entrada:

- Presença de objetivo, critérios de aceite observáveis (`acceptance_criteria` com prova verificável), invariantes e `non_scope`. Se uma fatia candidata vier sem AC observável, sem não-escopo ou com paths fixos prematuros sem auditoria, sinalize o defeito para correção antes de aprovar.
- Para cada bloqueador externo declarado, use somente a evidência presente na entrada e no `git` local; registre `base_branch` e o `base_sha` completo de 40 caracteres hex. Uma dependência não comprovada é pendência bloqueante, não uma pergunta.
- Arestas internas de dependência (`deps[]` formando DAG acíclico) e a **fronteira inicial desbloqueada** (`initial_frontier`: apenas tasks sem dependências internas pendentes).
- **Seams públicos para TDD** (`public_seams[]`): assinaturas, contratos ou rotas acordados na spec para impedir que workers autônomos travem perguntando interfaces durante o `building`.
- Portões humanos (`always_human`, `prototype`, `interrogate: true`, `risk: high` ou aprovação explícita do dono). `risk` fica dentro de `human_gates` e é obrigatório em cada task.

*Pronto quando:* escopo, ACs com prova, não-escopo, seams públicos, dependências acíclicas, portões humanos e `base_sha` real estiverem registrados para todas as entradas.

## 2. Auditar contra o repositório vivo

Confira no disco do repositório alvo (somente leitura):

- `git log` recente e `base_sha` (40 hex) nas áreas afetadas.
- Caminhos, arquivos e símbolos citados em cada spec/ticket (incluindo cópia congelada vs viva quando houver arquivo movido).
- Ocorrências irmãs por grep (`sibling_files[]`: mesmo padrão, classe ou partial em arquivos omitidos pelo ticket).
- `CONTEXT.md`, `CODING_STANDARDS.md`, `.factory/config.yaml` (`packs[]`, `verify_commands`, `always_human`, paths críticos) e ADRs vigentes na área.
- Testes existentes (`affected_tests[]`) cujos asserts afirmem ou restrinjam o comportamento alterado.
- Pré-requisitos de build/ferramenta ausentes no disco que virem restrição de sincronia (`build_constraints[]`, ex.: gerador de assets sem binário local).

Monte o **Mapa de Sobreposição** (`overlap_map`):

- Por `Task`: `allowed_paths[]` (globs/caminhos exatos que a barreira `checking` exigirá em runtime) e `forbidden_paths[]` (incluindo `.factory/**` quando a task não altera contrato autorizado).
- Na onda: `conflict_groups[]` cobrindo arquivos ou registros centrais compartilhados, migrations no mesmo app vs apps distintos, `shared_fixtures[]` e saídas de build compartilhadas. Tarefas paralelas sem dependência entre si cujos `allowed_paths` se intersectam devem compartilhar um `conflict_group` para serialização preventiva pelo agendador.

Separe cada achado em **`fact`** (evidência de arquivo/linha/commit) ou **`decision`** (escolha do dono ou conflito entre ticket, repo vivo e ADR).

*Pronto quando:* todo drift, arquivo irmão omitido, teste afetado, restrição de build e ponto de sobreposição estiver listado com evidência (ou explicitamente zerado).

## 3. Fechar topologia, coordenação e portões humanos

Defina a topologia de integração (`topology`) e o padrão de coordenação (`coordination`):

| Dimensão | Opções | Quando usar |
|---|---|---|
| `topology.mode` | `per-task` (default) \| `integration-branch` | `per-task` para 1 PR por task; `integration-branch` quando N tasks de uma spec convergem para 1 PR único com validação em 2 níveis (por task e diff acumulado). |
| `topology.merge_policy` | `human` (default) \| `auto` | `human` para revisão no `merge_gate`; `auto` só se permitido pela política do repo e fora de `always_human`. |
| `topology.promotion_mode` | `merge` \| `pr-only` | `merge` em fluxo pessoal; `pr-only` quando há branch protection ou revisão externa. |
| `coordination.pattern` | `partition` (default) \| `panel` | `partition` para fatias disjuntas em DAG; `panel` para N opiniões cegas (`min_quorum`, `require_diversity`). O fluxo autônomo não possui coordenação competitiva. |

Feche as decisões conforme o risco:

- **Limpo** (1 task, zero drift, seams/paths/topologia/portões inequívocos): pule o grill e siga direto para o manifesto.
- **Com drift, ambiguidade, lote misto ou grafo:** no modo interativo, rode uma rodada curta de `grilling`; no modo `factory`, registre a pendência e pare em `needs_human`. Registre escolhas fechadas em `decisions_locked[]`; nunca invente uma decisão para liberar a fila.
- **Portões humanos:** preserve explicitamente toda task sensível (`auth_security`, `money_billing`, `schema_migrations`, `secrets_infra`, `gate_self_change`, `prototype` ou `interrogate: true`) com `hold_for_human_approval: true` e justificativa, sem bloquear tasks independentes dela no DAG.

*Pronto quando:* topologia, padrão de coordenação, fronteira inicial, seams públicos e portões humanos estiverem fechados sem decisões abertas.

## 4. Emitir o Manifesto de Pré-voo (YAML/JSON)

Emita o **Manifesto de Pré-voo** em **JSON estrito** no modo `factory` (YAML somente quando solicitado), aderente ao schema em [`references/preflight-manifest.schema.json`](references/preflight-manifest.schema.json) e ilustrado em [`references/manifest-example.yaml`](references/manifest-example.yaml).

Respeite a separação de campos no contrato de cada `Task`:

- **Projeção canônica RFC 8785** (base do `contract_hash` calculado pelo CLI): `project_id`, `task_id`, `spec_digest`, `objective`, `acceptance_criteria` (incluindo `proof`), `decisions_locked`, `invariants`, `non_scope`, `verify_commands`, `allowed_paths`, `forbidden_paths`, `conflict_groups`, `public_seams`, `human_gates` (incluindo `always_human`, `interrogate` e `risk`), `deps`, `topology`, `effective_policy_version`, `dag_revision` e `base_sha`. A ordenação, defaults e representação de conjuntos/comandos são únicas; não crie uma projeção paralela.
- **Campos operacionais de pré-voo:** `slug`, `title`, `public_seams`, `allowed_paths`, `forbidden_paths`, `conflict_groups`, `affected_tests`, `sibling_files`, `requires_code`, `human_gates` (`always_human`, `categories`, `interrogate`, `hold_for_human_approval`, `reason`).
- **Campos não-normativos** (fora do `contract_hash`): `external_refs` e `notes`.

Antes de responder, verifique todos os invariantes abaixo:

1. `schema_version` (`"1.0"`), `kind: "preflight_manifest"` e `base_sha` com 40 caracteres hexadecimais.
2. Nenhum campo pertencente ao CLI/runtime presente (`id` ULID, `contract_hash`, `lease`, `fencing_token`, status transitório de fila).
3. `deps[]` acíclico referenciando apenas `slug`s existentes em `tasks[]`, com `coordination.initial_frontier` igual exatamente às tasks com `deps: []`.
4. Toda task com `objective`, `acceptance_criteria` não vazio (com `proof` observável), `non_scope` não vazio, `allowed_paths` não vazio e `verify_commands` explícitos.
5. Toda interseção de `allowed_paths` entre tasks paralelas sem dependência mútua declarada em `overlap_map.conflict_groups`.
6. `topology.integration_branch` preenchido quando `topology.mode == "integration-branch"`.
7. `drift_audit.status: needs_human` quando houver pendência, ambiguidade ou evidência insuficiente; o modo `factory` não pergunta nem prossegue.
8. Zero instrução ou comando que grave em `.factory/tasks/`, mute a fila de produção ou dispare execução.

## Saída

1. Resumo curto do **drift encontrado** (fatos com caminho/linha/commit e decisões travadas) ou `Zero drift encontrado`, destacando a **fronteira inicial** e os **portões humanos**.
2. Um único bloco de código (`yaml` ou `json`) com o **Manifesto de Pré-voo** completo, pronto para validação e importação determinística pelo CLI do control plane.

Encerre após entregar o manifesto.
