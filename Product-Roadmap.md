
# Product Roadmap

Where QASight (`qasight`, CLI `qasight`) stands today and what comes next. Open engineering debt lives in [Technical Debt Tracker](Technical-Debt-Tracker); the per-phase release checklists from the original plan are in the [Archive](Archive).

## Where it is now

**One engine behind every surface.** `qasight.yaml` → `CycleRunService` → `engine.run_plan()` → framework adapters → reporting and persistence. The CLI, the FastAPI backend and the CI wrappers all start runs this way; the Docker-based second execution stack and its `uqo run --config` contract were removed after 1.0.0. See [Architecture Overview](Architecture-Overview).

| Area | State |
|------|-------|
| Frameworks | `pytest`, `behave`, `behavex`, plus `command` for any other runner with JUnit XML import ([Command Adapter and JUnit Import](Command-Adapter-and-JUnit-Import---2026-09-25)) |
| CLI | `qasight run` (Rich, `--stream`, `--ci` NDJSON), reports, diff/summary, config, doctor/clean/watch/init; exit codes `0`–`4` ([Command Reference](Command-Reference)) |
| Storage | SQLite by default, PostgreSQL/MySQL through the repository layer ([Repository Pattern](Repository-Pattern---Database-Agnostic-Refactor)). Docker and MinIO are not required |
| UI | React + Vite + Tailwind frontend on the FastAPI `/api/v1` API; frontend types generated from the OpenAPI schema ([Phase 5 UI Redesign](Phase-5-UI-Redesign---Cycles-First-Navigation)). The Streamlit prototype was removed |
| Analytics | Dashboard, run-to-run delta with per-stage and per-test changes ([Delta Comparison Policy](Delta-Comparison-Policy)), test pyramid, flaky test detection ([Open Source Features](Open-Source-Features---2026-10-19)) |
| AI | Bring-your-own-key failure summaries ([Phase 4 BYOK and Failure Analysis](Phase-4-BYOK-and-Failure-Analysis)) |
| CI | GitHub Action (`uses: arieleven/qasight@v1`) plus GitLab, Jenkins and CircleCI templates; `qasight ci publish` is the one after-run step for all of them (summary, pull request or merge request comment, alerts) ([CI-CD Pipeline Setup](CI-CD-Pipeline-Setup), [Automation and Unification](Automation-and-Unification---2026-11-12)) |
| Setup | `qasight init --scan`, `--attach` (adds QASight to the workflows that already run tests) and `--per-package` (monorepos), `qasight run -- <command>` with no config, a one-time setup workflow from the GitHub website, `qasight ingest --from-github` for day-one history, `npx qasight` ([Plug and Play](Plug-and-Play---2026-11-12)) |
| Code quality | `qasight scorecard` scores a repository with MegaLinter and the security scanners, in pull requests and as a release gate; releases carry SBOMs and signed provenance ([Release Gate](Release-Gate---2026-11-12), [Standards Compliance](Standards-Compliance---2026-11-12)) |
| Demo | A Pages pipeline runs qasight on itself and on the deliberately broken fake-api app, then publishes the React UI as a read-only snapshot ([GitLab Pages Demo](GitLab-Pages-Demo)) |
| Distribution | 1.8.0 is the current release: PyPI (`qasight`, plus the `testo-core` compatibility package), GHCR images, the `v1` Action tag, `npx qasight` on npm and, from 1.8.0, the `qasight-upload` binaries on each GitHub Release. A GitHub Release publishes them after the [release gate](Release-Gate---2026-11-12) passes, with CycloneDX SBOMs and signed SLSA provenance ([Publishing to PyPI](Publishing-to-PyPI)) |

## Next

The current ranked list is [Adoption Blockers - 2026-11-12](Adoption-Blockers---2026-11-12): what keeps teams from picking QASight first, and which of those code can fix (single sign-on, one-click hosting, live results from pytest, the scorecard in pull requests). 1.7.0 shipped the items on it that code can fix, together with [Plug and Play](Plug-and-Play---2026-11-12), [Automation and Unification](Automation-and-Unification---2026-11-12) and [Standards Compliance](Standards-Compliance---2026-11-12); the OpenSSF Best Practices badge waits on the maintainer submitting its form. 1.8.0 adds [Surpass ReportPortal](Surpass-ReportPortal---2026-11-16), the [Stress Test](Stress-Test---2026-11-20) fixes, [Agent-Ready Failures and Evidence Checks](Agent-Ready-Failures-and-Evidence-Checks---2026-11-28), the [Go Uploader](Go-Uploader---2026-11-20) and the [Closed-Network Monorepo Rollout](Closed-Network-Monorepo-Rollout---2026-11-20). What stays stable while it changes is in the [Stability and Deprecation Policy](Stability-and-Deprecation-Policy).

Earlier lists, mostly done:

The product-side priorities are the Now / Next / Later roadmap in the [Product Review](product-review) (2026-10-24): failing tests first on the run page, the UI shipped in the wheel (`qasight ui`), a main-branch baseline for diffs and the PR comment, and a per-test page. Since this note was last updated, ingest, the team server, parallel stages (`max_parallel_stages`), the API run queue and the security switches all shipped; see the [Specs & ADRs](Specs-and-ADRs).

The next ranked list is [Feature Gaps and Quick Wins](Feature-Gaps-and-Quick-Wins---2026-10-31) (2026-10-31): sixteen small fixes from a new user's first ten minutes, and fourteen gaps against Trunk, Datadog, ReportPortal, Allure TestOps, Currents and others, led by a better flaky signal, quarantine from the UI, issues for flaky tests and an MCP server. [Paid Features to Offer Free](Paid-Features-to-Offer-Free---2026-10-31) adds what competitors charge for that QASight could give away, led by code coverage history, a weekly digest and redaction before storing. [New User Journey Audit](New-User-Journey-Audit---2026-11-01) (2026-11-01) walks a new user's twelve steps and ranks what could be automated, led by pointing everything at `qasight init`, `qasight init --pr` and browsing CI history without a server.

Still open from the earlier list:

- **Concurrent run guard for the CLI.** The API queues runs, but two CLI runs of one cycle on one machine still share `artifacts/<cycle>/`. A lock file per cycle in `CycleRunService.run()` is the smallest fix.
- **Smaller items** (signal-aware exit codes, reporter failure policy): see [Technical Debt Tracker](Technical-Debt-Tracker).

## How it got here

The project started as "UQO", a Docker-and-Streamlit platform, and was delivered in four phases: packaging and a database-agnostic repository layer; drop-in CI wrappers; the React UI, delta engine and unified dashboard; then BYOK AI failure analysis. Each phase had a release checklist; those checklists and the dated plans and audits behind them are kept in the [Archive](Archive).

---

_Generated from [`docs/Roadmap & Strategy/Product Roadmap.md`](https://github.com/arieleven/qasight/blob/main/docs/Roadmap%20%26%20Strategy/Product%20Roadmap.md). Edit it there; changes made in the wiki are overwritten._
