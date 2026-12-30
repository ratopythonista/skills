# Axis Prompts, Fowler Smell Baseline, and Factual Audit Briefs

Reference briefs for [`SKILL.md`](../SKILL.md). Keep `Spec` and `Standards` isolated so neither axis biases the other.

## 1. Spec Axis Brief

Give the `Spec` reviewer:

- `base_sha`, `head_sha`, `git diff <base_sha>...<head_sha>`, and `git log <base_sha>..<head_sha> --oneline`.
- Full spec / issue ACs / task contract (or `"none"` if unavailable, in which case return `status: "skipped"`).

Prompt brief:

> Review only whether the diff implements the originating spec and acceptance criteria at `<head_sha>`.
> Form hypotheses from the ACs and raw diff before reading any builder summary.
> Report per finding:
> - `spec_gap`: AC or requested behavior missing or partial (cite exact AC/spec line and `file:line`).
> - `spec_incorrect`: AC implemented with wrong behavior or broken edge case (cite AC/spec line and `file:line`).
> - `observable_bug`: concrete runtime bug, security/data-loss defect, or broken invariant in spec scope (cite `file:line` and repro/test).
> - `over_engineering`: unrequested scope creep or speculative feature outside the spec (always `should_fix` or `follow_up`, never `blocking`).
> Rules: Only `spec_gap`, `spec_incorrect`, or `observable_bug` can be `blocking`, and every `blocking` finding MUST carry non-empty `rule_ref` and `evidence_ref`. Do not comment on coding style or Fowler smells.

## 2. Standards Axis Brief

Give the `Standards` reviewer:

- `base_sha`, `head_sha`, `git diff <base_sha>...<head_sha>`, and `git log <base_sha>..<head_sha> --oneline`.
- All repo standards files (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md`/`CLAUDE.md`, `pyproject.toml`), plus the **Fowler smell baseline** below pasted in full.

Prompt brief:

> Review only whether the diff conforms to the repo's documented coding standards and the Fowler smell baseline at `<head_sha>`.
> Skip anything automated linters, formatters, or type checks already enforce.
> Classify findings strictly:
> - `standards_violation`: violates a **named rule** in `CODING_STANDARDS.md` or an explicit repo standard (`blocking` only when the rule is unambiguously broken and cited in `rule_ref` with `file:line` in `evidence_ref`).
> - `observable_bug`: concrete bug, unsafe boundary, or resource/concurrency defect spotted during standards inspection (`blocking` with `rule_ref` and `evidence_ref`).
> - `fowler_smell` / `over_engineering` / `deepening`: judgement calls only (`should_fix` or `follow_up`, **never `blocking`**).
> Repo override rule: a documented repo standard always wins; suppress any smell endorsed by repo docs. Focus on contract-faithful minimalism; never suggest single-use helpers, speculative abstractions, or redundant internal defensive code.

### Fowler Smell Baseline (Non-Blocking Judgement Calls Only)

Each smell is always `should_fix` or `follow_up`, never `blocking`:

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

Run both in parallel against `<head_sha>` and the collected `Spec` + `Standards` findings/claims:

- **Code-grounder brief:**
  > Verify every `file:line`, symbol, and test/command citation in the diff and review findings at `<head_sha>`. Confirm each cited line exists and supports the stated claim. Ignore style taste and over-engineering when scoring. Return `score` (`0..100`), `summary`, and `checked_refs[]` (`ref`, `verified`, `note`).
- **Historian brief:**
  > Run `git blame` and inspect recent history/ADRs for the modified files/lines up to `<head_sha>`. Check whether changes silently revert prior fixes, contradict accepted ADRs, or repeat known regressions. Ignore style taste and over-engineering when scoring. Return `score` (`0..100`), `summary`, and `checked_refs[]`.

Aggregation rule: `min_score = min(code_grounder.score, historian.score)`. Passing requires `min_score >= 70`.

## 4. Focused Re-check Brief (`recheck` mode)

Give the re-checker:

- `prior_head_sha`, current `head_sha`, incremental diff `git diff <prior_head_sha>...<head_sha>`, and `prior_blocking[]` (the prior `R1..Rn` items with `severity == "blocking"`).

Prompt brief:

> Execute a Focused Re-check. Inspect ONLY the prior blocking findings (`prior_blocking[]`) and the incremental fix diff (`<prior_head_sha>...<head_sha>`).
> For each prior ID `R<k>`, read the live code at `<head_sha>` and mark:
> - `fixed`: cite the `file:line` or test/command proving the fix;
> - `not_fixed`: finding remains true in code (ignore unverified builder replies);
> - `no_longer_applicable`: target code or AC was removed.
> Keep original `R<k>` IDs unchanged. Do not scan untouched approved code for new smells. Only emit new findings (`R<max+1>...`) if the fix diff itself introduces a new spec/standard break or observable bug.
