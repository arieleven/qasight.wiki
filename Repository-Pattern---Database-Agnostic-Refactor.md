# Repository Pattern — Database-Agnostic Refactor

<!-- source: notion https://www.notion.so/354d95cd031280a0b949f5d011bab26b -->

## Decision (WHY)

Teams should adopt Testo without migrating to a mandated database. Run history and archives must work against SQLite (zero-config local), PostgreSQL (compose/default), or MySQL (enterprise) via a single connection string.

## Current implementation (HOW — codebase)

| Piece | Location |
|-------|----------|
| URL resolution | `testo_core/db_config.py` — `DATABASE_URL`, legacy `POSTGRES_*`, default SQLite |
| Service locator | `testo_core/db.py` — `get_repository()`, `get_report_archive_repository()` |
| Protocol | `testo_core/repository/base.py` — `BaseRunRepository` |
| Adapters | `testo_core/repository/adapters.py`, `factory.py` |
| Models | `testo_core/repository/models.py` — dialect-portable JSON columns |

Configure via `database.url` in [[testosterone.yaml]] or `DATABASE_URL`. See [Environment variables (common)](Command-Reference#environment-variables-(common)) and [Configuration as the single source of truth](Architecture-Overview#configuration-as-the-single-source-of-truth).

## Release verification

[[Release-Checklist---Phase-1-Foundation]] — repository contract tests and packaging gate.

---
**Context & Links:** [[Architecture-Overview]], [Phase 1: Decoupling & Distribution (Foundation)](Product-Roadmap#phase-1:-decoupling-&-distribution-(foundation)), [[Release-Checklist---Phase-1-Foundation]]
