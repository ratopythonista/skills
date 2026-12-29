---
name: python-best-practices
description: Python 3.12+ tactical type and modeling practices for writing or editing .py files.
license: MIT
metadata:
  version: 0.1.0
disable-model-invocation: true
---

# Python best practices

Apply the **type-system-discipline** and **boundary-discipline** principles first.
Tooling, layout, naming, coverage, and delivery live in the repo's `CODING_STANDARDS.md` (owned by `python-standards`); this skill covers only Python type modeling, boundaries, and idioms that linters do not enforce.

| Rule | Summary |
| :--- | :--- |
| Discriminated unions | Model variants as frozen dataclasses or Pydantic models with a `Literal[...]` discriminant (`kind` or `status`) and a `type State = A \| B \| C` alias. Avoid optional-field bags and contradicting booleans. |
| Exhaustiveness | End `match` over unions/enums with `case _: assert_never(x)` (`typing.assert_never`) so `ty` fails when a new variant is added. |
| Semantic `NewType` | Wrap distinct primitives of the same runtime type (`CertameSlug = NewType("CertameSlug", str)`) and construct them once at the boundary so callers cannot swap arguments. |
| `object` over `Any` | External data (`json.loads`, CLI args, webhooks, env, DB rows) enters as `object` and stops at the boundary parser. Keep `dict[str, Any]` out of the domain. |
| Schemas before guards | Use the repo's validator (`pydantic` / `TypeAdapter.validate_python`, `StrEnum`, `TypedDict`) before hand-writing property-by-property `isinstance` chains. Keep one authoritative schema. |
| `TypeIs` over lying guards | Prefer `typing_extensions.TypeIs[T]` (PEP 742, stdlib `typing` on 3.13+) over `TypeGuard` or `cast`. Every guard must actually verify its claim and be named `is_*` or `has_*`. |
| Constructive modeling | Choose shapes that cannot hold invalid states (`start + duration` instead of `(start, end)`, validated tuple instead of checking emptiness at every site). |
| Simplest total type | Keep `Sequence[T]` while every operation is total (e.g., `sum`). Strengthen input types only when a loose type forces `cast`, `# type: ignore`, or a "should never happen" raise. |
| Keyword-only boundaries | Put `*,` before parameters when a function accepts two or more arguments of the same type or boolean flags (`def apply(*, certame_id: ..., caderno_id: ..., dry_run: bool = False)`). |
| Immutable & covariant params | Accept `Sequence[T]` / `Mapping[K, V]` instead of `list[T]` / `dict[K, V]` when not mutating. Mark constants `Final`, dataclasses `frozen=True, slots=True`, and `TypedDict` keys `ReadOnly` when appropriate. |
| `Protocol` seams | Define narrow structural `Protocol`s at module seams instead of single-implementation ABCs. |
| Explicit domain errors | Raise specific domain exceptions with `raise ... from err`, or return a discriminated result union. Keep `assert` for test/internal invariants (stripped under `python -O`), never boundary validation. |
| Python value traps | Use `pathlib.Path` for paths, `Decimal` or integer minor units for money/rates, timezone-aware UTC `datetime`, and `default_factory` instead of mutable defaults. |
| Real tests | Exercise real SQLite/ORM/filesystem (`tmp_path`) locally. Mock only external boundaries that cannot run in tests. |
| Structured logging | Use `logging.getLogger(__name__)` with structured context (`extra={...}` IDs) instead of `print()` in shipped code. |

Examples: [`references/patterns.md`](references/patterns.md).
