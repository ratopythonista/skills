# Axis Prompts, Fowler Smell Baseline, and Factual Audit Briefs

Branch-specific briefs for [`SKILL.md`](../SKILL.md). Keep `Spec` and `Standards` contexts separate.

## 1. Spec Axis Brief

Provide: `base_sha`, `head_sha`, `git diff <base_sha>...<head_sha>`, `git log <base_sha>..<head_sha> --oneline`, and the full spec / ACs / task contract. A missing spec is a contract failure; never return `status: "skipped"` for a mandatory axis.

> Review whether the diff at `<head_sha>` faithfully implements every AC and requirement in the spec.
> Read the ACs and raw diff first to form independent hypotheses before reading any builder summary.
> Account for every AC and modified file, classifying each finding strictly:
> - `spec_gap`: requested AC or behavior is missing or partial (`blocking` with AC `rule_ref` and `file:line` `evidence_ref`).
> - `spec_incorrect`: AC is implemented with wrong behavior or broken edge case (`blocking` with AC `rule_ref` and `file:line` `evidence_ref`).
> - `observable_bug`: concrete runtime defect, security/data-loss risk, or broken invariant in spec scope (`blocking` with `rule_ref` and repro/test `evidence_ref`).
> - `over_engineering`: unrequested scope expansion outside the spec (`should_fix` or `follow_up` only).
> Restrict findings strictly to spec fidelity, AC completeness, and spec-scope defects.

## 2. Standards Axis Brief

Provide: `base_sha`, `head_sha`, `git diff <base_sha>...<head_sha>`, `git log <base_sha>..<head_sha> --oneline`, all repo standards files (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md`/`CLAUDE.md`, `pyproject.toml`), and the **Fowler smell baseline** below pasted in full.

> Review whether the diff at `<head_sha>` conforms to the repo's documented coding standards and the Fowler smell baseline.
> Skip anything automated linters, formatters, or type checks already enforce.
> Account for every modified file, classifying each finding strictly:
> - `standards_violation`: clear breach of a named rule in `CODING_STANDARDS.md` or documented repo standard (`blocking` with named `rule_ref` and `file:line` `evidence_ref`).
> - `observable_bug`: concrete bug, unsafe trust boundary, or resource/concurrency defect (`blocking` with `rule_ref` and `evidence_ref`).
> - `fowler_smell` / `over_engineering` / `deepening`: judgement calls only (`should_fix` or `follow_up`).
> A documented repo standard overrides the smell baseline; suppress any smell endorsed by repo docs. Accept minimal, contract-faithful code.

### Fowler Smell Baseline (Non-Blocking Judgement Calls Only)

Each smell is capped at `should_fix` or `follow_up`:

- **Mysterious Name**: name hides what the symbol does or holds -> rename so intent is clear.
- **Duplicated Code**: identical logic shape repeated across hunks/files -> extract shared helper when genuinely stable.
- **Feature Envy**: method reaches into another object's data more than its own -> move onto the owning data.
- **Data Clumps**: same fields/params travel together repeatedly -> bundle into a cohesive type.
- **Primitive Obsession**: raw primitive standing in for a domain concept -> wrap in a small domain type.
- **Repeated Switches**: same type-dispatch cascade repeated across sites -> centralize via mapping or polymorphism.
- **Shotgun Surgery**: one logical change scatters edits across unrelated modules -> co-locate what changes together.
- **Divergent Change**: one module edited for unrelated reasons -> split by single responsibility.
- **Speculative Generality**: abstractions, parameters, or hooks added without spec need -> inline and delete.
- **Message Chains**: deep `a.b().c().d()` navigation exposed to callers -> encapsulate behind the owning interface.
- **Middle Man**: wrapper class/function that only forwards calls -> remove indirection and call target directly.
- **Refused Bequest**: subclass ignores or overrides most of its parent -> replace inheritance with composition.

## 3. Factual Grounding Audit Briefs (`Code-grounder` & `Historian`)

Run both in parallel against `<head_sha>` and the collected findings. For every blocking finding emit at least one typed `factual_proof`:

- `proof_kind: "head_citation"` — a file/symbol citation verified at `head_sha`.
- `proof_kind: "deletion_against_base"` — an unjustified deletion verified by comparing the cited path at `base_sha` and `head_sha`.
- `proof_kind: "behavioral_reproduction"` — a reproducible test/command receipt tied to the observed behavior.

The proof records `rule_ref`, `evidence_ref`, the relevant SHA(s), and a concise verification note. Invalid or missing proofs invalidate the envelope; do not replace them with a score.

- **Code-grounder brief:**
  > Verify every `file:line`, symbol, and test/command citation in the diff and findings at `<head_sha>`. Confirm each citation exists and supports the stated claim. Return typed `factual_proofs[]`; use `head_citation`, `deletion_against_base`, or `behavioral_reproduction` as appropriate.
- **Historian brief:**
  > Run `git blame` and inspect recent commits and ADRs on modified lines up to `<head_sha>`. Check for silent regressions, reverted fixes, or contradicted decisions, and return typed factual proofs for each blocking claim.

## 4. Focused Re-check Brief (`recheck` mode)

Provide: `prior_head_sha`, current `head_sha`, incremental diff `git diff <prior_head_sha>...<head_sha>`, and `prior_blocking[]` (prior `R1..Rn` items with `severity: "blocking"`).

> Execute a Focused Re-check strictly within `prior_blocking[]` and lines touched between `<prior_head_sha>` and `<head_sha>`.
> For every prior ID `R<k>`, inspect live code at `<head_sha>` and assign a resolution:
> - `fixed`: cite the `file:line` or test/command proving the fix;
> - `not_fixed`: violation persists in live code (verify in code rather than builder replies);
> - `no_longer_applicable`: target code or AC was removed.
> Keep original `R<k>` IDs unchanged. Append `R<max+1>...` only if the fix diff itself introduces a new spec/standard break or observable bug.

## 5. Post-rebase integration brief

Provide `old_base`, `new_base`, `head_sha`, the exact range `old_base..new_base`, and `prior_blocking[]` (which may be empty). Run checking and both mandatory axes over the new base pair even when there were no prior blockers. Preserve `head_sha` as the final candidate SHA and emit fresh typed proofs for the final tree; a clean patch-id is memory only and never substitutes for proof.
