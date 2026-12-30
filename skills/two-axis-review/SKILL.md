---
name: two-axis-review
description: Two-axis semantic code review isolating Spec and Standards with factual grounding, anti-slop guardrails, and focused re-check. Use when reviewing a diff against spec and CODING_STANDARDS.md, running TBR validating, or re-checking blocking findings.
license: MIT
metadata:
  version: 0.1.0
---

# Two-Axis Review

Semantic code review that keeps **Spec** and **Standards** isolated and reported side by side without merging findings, backed by a 3-layer anti-slop guardrail, `R1..Rn` finding memory, factual grounding (`>= 70`), and **Focused Re-check** after functional bounces.

**Read-only zero-trust boundary:** never edit product code, never run `git push` or merge commands, and never mutate `.factory/tasks/`, leases, or gates. Emit only the structured review output (`review.json` + `review.md` or the single-axis JSON envelope).

## 1. Pin scope and inputs

Resolve and verify before running any review pass:

- **Fixed range:** `base_sha` (or merge-base ref) and `head_sha` (40 hex chars). Capture `git diff <base_sha>...<head_sha>` and `git log <base_sha>..<head_sha> --oneline`. Fail immediately if the ref does not resolve or the diff is empty.
- **Spec source:** snapshot spec, issue ACs, or task contract. If absent, mark the `Spec` axis `skipped` (`"no spec available"`).
- **Standards sources:** `CODING_STANDARDS.md` (mandatory when present), `CONTRIBUTING.md`, `AGENTS.md`/`CLAUDE.md`, and repo config (`pyproject.toml`, etc.) that declare coding rules.
- **Mode:**
  - `single-axis` (`axis: spec | standards`): invoked by the TBR CLI (`validating`) with a dedicated `--model` per axis (distinct from `builder_actor_id` and from each other).
  - `dual-axis` (default standalone): runs both axes in parallel isolated subagents plus factual audit.
  - `recheck` (`prior_blocking[]` + `prior_head_sha` supplied): runs **Focused Re-check** on prior blocking IDs after a functional bounce.

*Done when:* `base_sha`, `head_sha`, non-empty diff, spec source (or explicit absence), standards sources, and mode are pinned.

## 2. Run isolated review axes

Consult [`references/axis-prompts.md`](references/axis-prompts.md) for the exact axis briefs, the 12 Fowler smells baseline, and the factual audit briefs.

- **In `single-axis` mode:** run only the requested axis (`spec` or `standards`) with zero assumptions about the other axis. Output JSON validating [`references/axis-review.schema.json`](references/axis-review.schema.json).
- **In `dual-axis` mode:** spawn two parallel subagents — one for `Spec`, one for `Standards` — with independent contexts so neither sees the other's findings. Never merge, deduplicate across axes, or pick a single cross-axis winner.
- **In `recheck` mode (Focused Re-check):**
  - Restrict inspection to each prior blocking finding ID (`R1..Rn`) and the incremental fix diff (`git diff <prior_head_sha>...<head_sha>`).
  - Classify every prior ID as `fixed` (cite `file:line` or test/command proof), `not_fixed` (still violated in code; never trust a commit message or builder claim alone), or `no_longer_applicable` (code or AC removed).
  - Keep original `R1..Rn` IDs unchanged. Only append new IDs (`R<n+1>...`) if the fix diff itself introduces a new contract break or observable bug. Do not re-open untouched, previously approved code for fresh aesthetic sweeps.

*Done when:* each active axis returns its independent findings list with verified locations.

## 3. Apply the 3-layer anti-slop guardrail

Enforce all three layers strictly so style preferences never bounce valid code:

1. **Classification rule (Prompt layer):** Only findings in these four categories may have `severity: "blocking"`:
   - `spec_gap` — requested AC/requirement is missing or partial;
   - `spec_incorrect` — requirement is implemented wrongly against the spec;
   - `standards_violation` — explicit violation of a **named rule** in `CODING_STANDARDS.md` or documented repo standard;
   - `observable_bug` — concrete runtime bug, data-loss risk, security defect, or broken invariant/test.
   All Fowler code smells (`fowler_smell`), `over_engineering`, and `deepening` suggestions are capped at `should_fix` or `follow_up` — **never `blocking`**. Repo standards always override Fowler smells; skip anything automated linters/checks already enforce. Target minimal, contract-faithful fixes; never request single-use helpers, speculative abstractions, or redundant defensive checks inside trusted boundaries.
2. **Schema proof rule (Schema/CLI layer):** Every `blocking` finding MUST include a non-empty `rule_ref` (AC ID, spec section, named rule in `CODING_STANDARDS.md`, or failing invariant/repro) and a concrete `evidence_ref` (`file:line` or command/test output). A `blocking` claim missing either field is schema-invalid (`exit 10=invalid_envelope`).
3. **Re-check scope rule (Re-check layer):** On `recheck`, evaluate only prior `blocking` IDs and the fix diff; keep prior `should_fix` and `follow_up` notes non-blocking.

## 4. Run factual grounding audit (`>= 70`)

Verify truthfulness of citations and diff history without altering axis independence (skipped only inside `single-axis` mode when the CLI orchestrates `factual_audit` separately):

- **Code-grounder:** verify every cited `file:line`, symbol, and evidence/test reference exists at `head_sha` and behaves as claimed. Score `0..100`.
- **Historian:** inspect `git blame` / commit history and relevant ADRs on touched lines for silent regressions, reverted work, or contradicted decisions. Score `0..100`.
- Compute `min_score = min(code_grounder.score, historian.score)` against `threshold = 70` (`passed = min_score >= 70`).
- Style taste, Fowler smells, or over-engineering NEVER lower factual scores. If `passed` is `false`, set `overall_verdict` to `factual_fail` so ungrounded claims block approval without merging `Spec` and `Standards`.

## 5. Materialize `review.json` and `review.md`

- In `single-axis` mode: emit only the JSON envelope matching [`references/axis-review.schema.json`](references/axis-review.schema.json).
- In `dual-axis` or `recheck` mode: emit both:
  1. `review.json` strictly matching [`references/review.schema.json`](references/review.schema.json) (see [`references/review-example.json`](references/review-example.json)), assigning stable sequential IDs `R1..Rn` across axes without merging `axes.spec` and `axes.standards`.
  2. `review.md` matching [`references/review-example.md`](references/review-example.md) with `## Spec` and `## Standards` sections presented side by side, followed by `## Factual Audit` and `## Overall Verdict`.

*Done when:* all schema constraints pass (`schema_version`, `head_sha` 40 hex, `R1..Rn`, valid `rule_ref`/`evidence_ref` on every `blocking` finding, `factual_audit.min_score` computed, and zero cross-axis merging).
