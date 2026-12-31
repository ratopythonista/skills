---
name: two-axis-review
description: Review a diff along isolated Spec and Standards axes with factual grounding, anti-slop guardrails, and focused re-check. Use when reviewing changes against a spec and CODING_STANDARDS.md, running TBR validating, or re-checking prior blocking findings.
license: MIT
metadata:
  version: 0.2.0
---

# Two-Axis Review

Operate strictly read-only on the target repository and emit only the structured review artifacts (`review.json` + `review.md` or the single-axis JSON envelope); leave code edits, `git` state transitions, and `.factory/` writes to the control plane.

## 1. Pin scope and mode

Resolve these inputs before running any review pass:

- **Fixed range:** `base_sha` and `head_sha` (40 hex chars). Capture `git diff <base_sha>...<head_sha>` and `git log <base_sha>..<head_sha> --oneline`. Halt immediately if either ref fails to resolve or the diff is empty.
- **Spec source:** snapshot spec, issue ACs, or task contract. A mandatory axis never uses `skipped`; an absent source is a failed/invalid envelope that must be reported as `spec_gap`.
- **Standards sources:** `CODING_STANDARDS.md` (mandatory when present), `CONTRIBUTING.md`, `AGENTS.md`/`CLAUDE.md`, and repo tooling configs (`pyproject.toml`, etc.) that declare coding rules.
- **Execution mode:**
  - `single-axis` (`axis: spec | standards`, optionally with `prior_blocking[]` for `recheck`) — used by the TBR CLI (`validating`) to run each axis under its own `--model`.
  - `dual-axis` — standalone full review running both axes and factual audit.
  - `recheck` (`prior_blocking[]` + `prior_head_sha`) — standalone **Focused Re-check** after a functional bounce.
  - `rebase` (`old_base`, `new_base`, `head_sha`, `old_base..new_base`, optionally `prior_blocking[]`) — post-rebase integration pass. It runs even when `prior_blocking` is empty and does not consume a functional bounce.

*Done when:* `base_sha`, `head_sha`, non-empty diff, spec source (or explicit absence), standards sources, and execution mode are pinned.

## 2. Run the selected branch

Read only the branch in [`references/axis-prompts.md`](references/axis-prompts.md) that matches the active mode:

- **`single-axis` (`axis: spec | standards`):**
  - Read only the requested axis brief (`§1 Spec` or `§2 Standards`; or `§4 Focused Re-check` when `prior_blocking[]` is supplied).
  - Run that axis in isolation, apply the anti-slop rules below, and emit only the JSON envelope matching [`references/axis-review.schema.json`](references/axis-review.schema.json). Skip `factual_audit` and `review.md` (the CLI consolidates both).
- **`dual-axis`:**
  - Spawn two parallel subagents (`§1 Spec` and `§2 Standards`) in separate contexts so each evaluates the diff independently, plus two parallel factual subagents (`§3 Code-grounder` and `§3 Historian`).
  - Keep `Spec` and `Standards` under separate headings and keys (`axes.spec`, `axes.standards`); preserve every finding in its own axis without cross-axis merging or reranking.
  - Require deterministic typed factual proofs for every blocking finding: `head_citation` cites a file at `head_sha`, `deletion_against_base` proves an unjustified deletion relative to `base_sha`, and `behavioral_reproduction` links a reproducible command/test receipt. A missing or invalid proof makes the envelope invalid; there is no subjective score or threshold.
  - Assign sequential IDs `R1..Rn` and emit `review.json` ([`references/review.schema.json`](references/review.schema.json), [`references/review-example.json`](references/review-example.json)) and `review.md` ([`references/review-example.md`](references/review-example.md)).
- **`recheck` (Focused Re-check):**
  - Read `§4 Focused Re-check` and `§3 Factual Audit` in [`references/axis-prompts.md`](references/axis-prompts.md).
  - Inspect strictly `prior_blocking[]` and lines touched in `git diff <prior_head_sha>...<head_sha>`.
  - Verify live code at `head_sha` and classify each prior ID as `fixed` (with `file:line` or test/command proof), `not_fixed`, or `no_longer_applicable`.
  - Keep prior `R1..Rn` IDs unchanged and prior `should_fix`/`follow_up` notes non-blocking; append `R<max+1>...` only for new blocking defects introduced by the fix diff.
  - Run the typed factual proof audit and emit `review.json` + `review.md`.

*Done when:* every modified file and every active AC or prior blocking ID is accounted for with a typed proof verified against the relevant SHA; every mandatory axis has a real `pass` or `fail` result.

## 3. Anti-slop guardrail (single source of truth)

| Category | Allowed `axis` | Max `severity` | Required proof |
| :--- | :--- | :--- | :--- |
| `spec_gap`, `spec_incorrect` | `spec` | `blocking` | AC/spec `rule_ref` + `evidence_ref` |
| `standards_violation` | `standards` | `blocking` | Named rule in repo standards (`rule_ref`) + `evidence_ref` |
| `observable_bug` | `spec`, `standards` | `blocking` | Concrete defect/invariant (`rule_ref`) + repro/`file:line` (`evidence_ref`) |
| `fowler_smell` | `standards` | `should_fix` / `follow_up` | Optional `smell_name` |
| `over_engineering`, `deepening` | `spec`, `standards` | `should_fix` / `follow_up` | Concrete hunk location |

- Accept minimal, contract-faithful implementations; flag missing ACs, broken named repo rules, or real runtime bugs rather than asking for single-use helpers or speculative abstractions.
- Repo standards override Fowler smells; omit anything automated linters, formatters, or type checks already enforce.
- Style taste, Fowler smells, and over-engineering do not create factual proofs.

## 4. Validate output

Verify the emitted JSON against [`references/axis-review.schema.json`](references/axis-review.schema.json) (`single-axis`) or [`references/review.schema.json`](references/review.schema.json) (`dual-axis` / `recheck` / `rebase`) before returning.
