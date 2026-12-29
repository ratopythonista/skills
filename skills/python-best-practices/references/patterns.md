# Python 3.12+ patterns

Concise examples for each rule in [`SKILL.md`](../SKILL.md). Underlying principles: **type-system-discipline** and **boundary-discipline**.

## Discriminated unions & exhaustiveness

```python
from dataclasses import dataclass
from typing import Literal, assert_never

# Don't: optional-field bag allows impossible combos (loading=True + error="boom")
@dataclass
class SyncStateBad:
    loading: bool
    items: list[str] | None = None
    error: str | None = None

# Do: only legal states are constructable
@dataclass(frozen=True, slots=True)
class Loading:
    kind: Literal["loading"] = "loading"

@dataclass(frozen=True, slots=True)
class Ready:
    items: tuple[str, ...]
    kind: Literal["ready"] = "ready"

@dataclass(frozen=True, slots=True)
class Failed:
    message: str
    kind: Literal["failed"] = "failed"

type SyncState = Loading | Ready | Failed

def render(state: SyncState) -> str:
    match state:
        case Loading():
            return "loading"
        case Ready(items=items):
            return f"{len(items)} items"
        case Failed(message=message):
            return f"error: {message}"
        case _:
            assert_never(state)
```

## Semantic `NewType`

```python
from typing import NewType

CertameId = NewType("CertameId", int)
CadernoId = NewType("CadernoId", int)

def parse_certame_id(raw: object) -> CertameId:
    if isinstance(raw, bool) or not isinstance(raw, int) or raw <= 0:
        raise ValueError(f"Invalid certame id: {raw!r}")
    return CertameId(raw)

def link_caderno(*, certame_id: CertameId, caderno_id: CadernoId) -> None:
    ...  # ty rejects swapping certame_id and caderno_id
```

Note the `isinstance(raw, bool)` guard: in Python, `bool` is a subclass of `int`.

## `object` at the boundary + schema before guards

```python
from pydantic import BaseModel, ConfigDict, TypeAdapter

class CadernoEntry(BaseModel):
    model_config = ConfigDict(frozen=True)
    prova: str
    caderno_id: str
    url: str

_ENTRIES = TypeAdapter(tuple[CadernoEntry, ...])

def parse_cadernos(raw: object) -> tuple[CadernoEntry, ...]:
    return _ENTRIES.validate_python(raw)
```

Use `object` (never `Any`) for unparsed inputs (`json.loads`, CLI args, webhooks, env). Let one authoritative schema validate and type the value.

## `TypeIs` over lying guards or `cast`

```python
from collections.abc import Mapping
from typing_extensions import TypeIs  # stdlib `typing` on Python 3.13+

def is_non_empty_str_map(value: object) -> TypeIs[Mapping[str, str]]:
    return (
        isinstance(value, Mapping)
        and bool(value)
        and all(isinstance(k, str) and isinstance(v, str) for k, v in value.items())
    )
```

Verify the full claim. A guard that checks only `"id" in value` hides runtime bugs behind a safe name.

## Constructive modeling & simplest total type

```python
from dataclasses import dataclass
from datetime import datetime, timedelta

# Don't: invariant hidden in a comment
@dataclass(frozen=True)
class WindowBad:
    start: datetime
    end: datetime  # start <= end

# Do: negative duration prevented or validated once at creation
@dataclass(frozen=True, slots=True)
class Window:
    start: datetime
    duration: timedelta

    @property
    def end(self) -> datetime:
        return self.start + self.duration
```

Keep `Sequence[int]` when an empty input is already total (`sum(xs) == 0`). Strengthen only where the loose type forces `cast`, `# type: ignore`, or a "should never happen" raise.

## Keyword-only boundaries & covariant params

```python
from collections.abc import Mapping, Sequence
from typing import Final

DEFAULT_TIMEOUT_SECONDS: Final = 10

# Don't: list/dict invite accidental mutation; positional booleans are opaque
def sync_bad(items: list[str], meta: dict[str, str], dry_run: bool, force: bool) -> None: ...

# Do: covariant read-only abstractions + explicit keyword flags
def sync(
    items: Sequence[str],
    meta: Mapping[str, str],
    *,
    dry_run: bool = False,
    force: bool = False,
) -> None: ...
```

## `Protocol` seams

```python
from typing import Protocol

class Clock(Protocol):
    def now(self) -> datetime: ...

def schedule(*, clock: Clock) -> datetime:
    return clock.now()
```

Prefer a small `Protocol` over an ABC when callers only share behavior and no base implementation is reused.

## Explicit domain errors

```python
class CadernoNotFoundError(LookupError):
    """Raised when no TEC notebook maps to the requested prova."""

def load_payload(path: Path) -> object:
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except (OSError, json.JSONDecodeError) as exc:
        raise PayloadError(f"Failed to read {path}") from exc
```

Keep `assert` out of runtime validation (removed by `python -O`).

## Python value traps

```python
from datetime import UTC, datetime
from decimal import Decimal
from pathlib import Path

# Paths: Path, not str concatenation
config_path = Path(__file__).resolve().parent / "config.json"

# Money/rates: Decimal or integer minor units, not float
rate = Decimal("0.15")

# Timestamps: timezone-aware UTC
created_at = datetime.now(UTC)

# Mutable defaults: default_factory (or immutable tuple)
@dataclass(frozen=True, slots=True)
class Batch:
    errors: tuple[str, ...] = ()
```

## Structured logging

```python
import logging

logger = logging.getLogger(__name__)

def import_batch(*, certame: str, count: int) -> None:
    logger.info("batch imported", extra={"certame": certame, "count": count})
```
