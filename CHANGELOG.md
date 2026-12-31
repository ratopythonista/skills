# Changelog

## Unreleased

- `two-axis-review` 0.2.0 — remove score subjetivo, eixo obrigatório `skipped` e referências a artefatos de evidência; adiciona prova factual tipada para citação no `head_sha`, deleção contra `base_sha`, reprodução comportamental e integração pós-rebase.
- `matt-into-potato` 0.3.0 — adiciona modo fábrica JSON estrito sem tracker/perguntas, `needs_human`, `risk` nos portões, projeção RFC 8785 completa e remove coordenação competitiva.
- `two-axis-review` 0.1.1 — tighten `SKILL.md` and `references/axis-prompts.md` per `writing-for-agents`
  (branch-disclosed routing, positive prompting, deduplicated schema constraints, and stronger
  completion bounds).
- `two-axis-review` 0.1.0 — canonical neutral two-axis semantic review skill (`Spec` and `Standards`
  isolated side by side) with single-axis CLI mode and standalone dual-axis mode, `R1..Rn` memory,
  3-layer anti-slop guardrail (Fowler smells capped at `should_fix`/`follow_up`), `factual_audit`
  (`Code-grounder` + `Historian`, `min_score >= 70`), Focused Re-check (`recheck`), JSON Schema
  2020-12 contracts (`axis-review.schema.json`, `review.schema.json`), and golden examples.
- `matt-into-potato` 0.2.0 — evolve the pre-flight station to emit a structured Pre-flight Manifesto
  (YAML/JSON) with scope, DAG dependencies, Overlap Map (`allowed_paths`/`conflict_groups`), integration
  topology (`per-task` | `integration-branch`), TDD public seams, and human gates (`always_human`,
  `interrogate`, `hold_for_human_approval`), strictly read-only with zero direct writes to `.factory/`;
  adds JSON Schema 2020-12 and YAML example in `references/`.
- `python-standards` 1.2.0 — add `PTH`, `DTZ`, `S101`, `BLE`, `T20` (with `B904` via `B`) to the
  normative ruff rule set in `CODING_STANDARDS.md` (`S101` ignored in `tests/`, `T20` ignored in
  `scripts/`).
- `python-web` 1.2.0 — align `templates/web/pyproject.toml` ruff `select` and `per-file-ignores` with
  `python-standards` 1.2.0.
- `python-best-practices` 0.2.0 — remove mechanical rules now enforced by ruff (`PTH`, `DTZ`, `S101`,
  `BLE`, `B904`, `T20`), keeping only modeling, typing, and boundary idioms; promoted to `pack.json`
  as the seventh pack skill.
- `pack.json` and `scripts/validate.py` — seven pack skills (`python-best-practices` added).
- `python-release` 0.1.1 — the `secrets` job checks out full history (`fetch-depth: 0`); with the default depth, gitleaks aborts on a PR range it cannot read.
- `python-release` 0.1.0 — the delivery path: managed `ci.yml` (gate, audit, secrets), `dependabot.yml`
  (weekly `uv` + Actions, grouped patch/minor), `audit.sh` (`uv audit --locked` plus
  `.security/audit-ignores` via `--ignore-until-fixed`), `release.sh` (check, bump, changelog, annotated
  tag, push, GitHub Release with wheel+sdist for `kind = "lib"`), and the one-shot MIT `LICENSE`. PyPI is
  an opt-in recipe, never a dormant workflow.
- `python-scaffold` 1.3.0 — `--delivery-only` renders the delivery set for an existing repo (the onboarding
  runs gate and delivery in two passes), `[tool.pack-python].kind` selects app vs library, and the pack
  requirement now includes `python-release`.
- `python-standards` 1.1.0 — the **Delivery** section: one version source, Keep a Changelog, annotated
  immutable tags, release notes from the changelog, license for public repos, artifact rules, blocking
  audit, secret scan and pinned Actions.
- `python-verify` 1.1.1 — the description routes CI to `python-release`; the gate contract is unchanged.
- `pack.json` — six skills, `delivery` section, delivery files in `scaffold.generated`, and `validate.py`
  checks the new skill, its range and the delivery templates.
- `python-web` 1.1.0 — the generated `urls.py` routes `/admin/` (`admin.site.urls`). The admin app was
  already in `INSTALLED_APPS`, so a fresh project had it enabled but unreachable; a project that does not
  want the admin removes the one route.
- `python-scaffold` 1.2.0 — `--gate-only` renders only the three managed files, so an existing repo gets
  `CODING_STANDARDS.md`, `scripts/check.sh` and `scripts/size_check.py` without a second app skeleton;
  combines with `--check`, `--dry-run` and `--force`, and `pack.json` lists the flag.
- `python-standards` 1.0.0 — the normative text: 10 sections, section anchors, the managed
  `CODING_STANDARDS.md` body, one keep block, semver by obligation, and the three profile override slots.
- `python-testing` 1.0.0 — test mechanics: placement ladder, Django/HTMX fixtures, Playwright e2e against
  Granian, 90% line+branch coverage, and the test skeleton now owned by this skill.
- `python-web` 1.0.0 — the Django 6.1 + HTMX + Tailwind + Granian profile: stack, layout, settings, HTMX
  conventions, Tailwind build, e2e boundary, and the `dependencies`/`structure`/`pydantic` overrides.
- `python-scaffold` 1.1.0 — composes templates from `python-web` and `python-testing`, materializes
  `CODING_STANDARDS.md` with the `pack-python` stamp, the three overrides and a preserved keep block, and
  refuses a partial pack by name.
- `python-verify` 1.1.0 — the gate runs `pytest --cov` with the 90% line+branch floor; coverage config lives
  in `pyproject.toml` and the drift check covers `CODING_STANDARDS.md`.
- `pack.json` — all five skills implemented, `standards` format/overrides and `verify.coverage` added;
  `scripts/validate.py` checks the standards template, the override slots and the coverage floor.
- Templates moved to their semantic owners: Django config in `python-web`, test skeleton in
  `python-testing`, standards body in `python-standards`; `python-scaffold` keeps only the generic
  `.gitignore` and `.python-version`.

- `python-verify` 1.0.0 — the merge gate: canonical `verify_commands` (`uv sync --frozen` + `bash
  scripts/check.sh`), the `check.sh` template, and `size_check.py` (warn at 200, fail at 250, explicit
  `# size-check: allow <reason>` exceptions).
- `python-scaffold` 1.0.0 — deterministic `web` profile (Django 6.1 + HTMX + Tailwind standalone + Granian,
  src-layout, `uv` lock, `django-types`), one-shot project files, managed gate files, `--check`/`--dry-run`/
  `--force`, and compatibility refusal against `python-verify`.
- `pack.json` — the shared manifest for skill ranges, verify commands, size policy and generated files;
  `scripts/validate.py` now checks skills against it and CI watches it.

## 0.1.0 — 2026-11-14

- `pytest-fasthtml` 0.1.0 — first publication. Test mechanics for pytest + FastHTML: placement ladder, fresh
  app per test, `TestClient` and lifespan, async, HTMX request/response headers, Playwright e2e, the
  `uv`/`ruff` commands, anti-patterns, and the lessons of a real board run (mutable guards, derived ids,
  server scope, QA evidence, the 100-file `gh pr view` truncation).
