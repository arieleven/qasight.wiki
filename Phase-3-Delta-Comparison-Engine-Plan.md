
# Phase 3 Delta Comparison Engine Plan

<!-- source: notion https://www.notion.so/354d95cd031280249689fa3390e43594 -->

## Strategy (WHY)

QA teams need side-by-side comparison of two runs (reliability + performance) with deterministic regression/improvement labels — especially for load and multi-stage cycles.

## Implementation (HOW — use these as source of truth)

| Layer | Detail |
|-------|--------|
| Metric semantics | [Delta Comparison Policy](Delta-Comparison-Policy) |
| Core service | `testo_core/services/delta_service.py` |
| CLI | [Command Reference § `testo diff` / `testo summary`](Command-Reference#testo-diff--testo-summary) |
| API | `GET /api/v1/analytics/delta` |
| React | `frontend/src/features/compare/` |

Do not duplicate the direction table here — it lives in [Delta Comparison Policy](Delta-Comparison-Policy).

## Release gate

[Release Checklist - Phase 3 Delta Engine](Release-Checklist---Phase-3-Delta-Engine)

---
**Context & Links:** [Delta Comparison Policy](Delta-Comparison-Policy), [Architecture Overview](Architecture-Overview), [Product Roadmap § Phase 3: Enterprise UI & Analytics](Product-Roadmap#how-it-got-here)

---

_Generated from [`docs/Specs & ADRs/Phase 3 Delta Comparison Engine Plan.md`](https://github.com/taltal-beep/testosterone/blob/main/docs/Specs%20%26%20ADRs/Phase%203%20Delta%20Comparison%20Engine%20Plan.md). Edit it there; changes made in the wiki are overwritten._
