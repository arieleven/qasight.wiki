
# Agent Context Guide

Map for AI coding agents working on QASight (`qasight`, CLI `qasight`): which note to read before touching what, so you don't have to scan the whole codebase. Adopting QASight in another project instead? Use the [Setup Prompts](Setup-Prompts).

## Where to look

* **Architecture & flow:** [System Diagram](System-Diagram) is the one-picture view. Before changing execution logic, runtime state or core modules, read [Architecture Overview](Architecture-Overview) and [Deep Dive - Execution Logic](Deep-Dive---Execution-Logic). Don't guess the lifecycle phases.
* **CLI changes:** before adding or changing a command, flag or exit code, read [Command Reference](Command-Reference) and [Troubleshooting and Error Codes](Troubleshooting-and-Error-Codes). `tests/contract/qasight/test_cli_docs_drift.py` fails if the reference documents a command that doesn't exist. A new `qasight.yaml` key also goes in `qasight/config/json_schema.py` (then run `python scripts/export_config_schema.py`).
* **CI and releases:** [CI-CD Pipeline Setup](CI-CD-Pipeline-Setup), [QA Strategies § CI and streaming output](QA-Strategies#ci-and-streaming-output), and the publishing guides ([PyPI](Publishing-to-PyPI), [Docker images](Publishing-Docker-Images), [Artifactory](Publishing-to-Artifactory)).
* **Team server and `qasight ingest`:** [Team Server](Team-Server) and [Ingest and Team Server - 2026-10-22](Ingest-and-Team-Server---2026-10-22). `Dockerfile.qasight-server`, `deploy/server/` and `scripts/team_server_smoke.sh` change together. Where a stage's process runs (host or the container runner service) is `qasight/engine/backends/`; read [Throwaway Stage Containers - 2026-10-24](Throwaway-Stage-Containers---2026-10-24) before touching it or `Dockerfile.qasight-runner-service`.
* **ReportPortal agents, import, cause suggestions, roles per cycle, Jira:** [Surpass ReportPortal - 2026-11-16](Surpass-ReportPortal---2026-11-16) and [Moving from ReportPortal](Moving-from-ReportPortal). The agent endpoint is `qasight/services/rp_compat.py` (routes in `qasight_api/routes/rp_compat.py`, mounted last); a finished launch must go through `ingest_report_files`, never its own write path. `scripts/benchmark.py` and [Benchmark](Benchmark) change together.
* **Go uploader (`uploader/`, `qasight-upload`):** [Upload Without Python](Upload-Without-Python) and [Go Uploader - 2026-11-20](Go-Uploader---2026-11-20). It sends the same `POST /api/v1/ingest` request as `qasight/services/ingest_client.py`; a change to that route or to `qasight/services/ci_provenance.py` updates `uploader/` too, and `scripts/upload_binary_smoke.sh` checks the two against each other.
* **Closed networks (no internet):** [Closed Network Install](Closed-Network-Install). `scripts/offline/`, both compose files (`deploy/server/` and `qasight/templates/server/`, kept identical by a test) and `ci/gitlab/testo.gitlab-ci.yml` / `qasight-every-job.gitlab-ci.yml` change together; a new image or outbound call updates that note.
* **Resource pools and `qasight lease`:** [Shared Resource Pools](Shared-Resource-Pools) and [Resource Pools and Leases - 2026-10-26](Resource-Pools-and-Leases---2026-10-26). Code in `qasight/resources/`, the API in `qasight_api/routes/resources.py`.
* **Release scorecard (`qasight scorecard`, the Code quality tab under Releases, `/code-quality`):** [Release Scorecard - 2026-11-12](Release-Scorecard---2026-11-12). A new tool is an entry in `qasight/services/scorecard/tools.py` and, for a new report format, a parser in `parsers.py`; its logo goes in `frontend/src/features/scorecard/brandMarks.ts` only when the tool has one of its own in Simple Icons.
* **Failure briefs, MCP drill-down, evidence checks (`expect:`), flaky categories, CTRF:** [Agent-Ready Failures and Evidence Checks - 2026-11-28](Agent-Ready-Failures-and-Evidence-Checks---2026-11-28). The brief is `qasight/services/failure_brief.py` (pure text) and `failure_lookup.py` (reads a run's files); the AI prompt, MCP and `runs failure` all use it, so change it there.
* **Test writing (`qasight write-tests`, Settings → Test writing):** [Test-Writing Pipeline and Quality Curve - 2026-12-04](Test-Writing-Pipeline-and-Quality-Curve---2026-12-04). Steps and levels are `qasight/services/test_writing/levels.py`; a new step is a `step_<id>` method in `pipeline.py` and a prompt in `prompts.py`. The quality score must stay the same yardstick for every level. Mixed models, the `raise-bar` loop and the best-value point: [Mixed Models and Raise the Bar - 2026-12-05](Mixed-Models-and-Raise-the-Bar---2026-12-05). The overall test score (`assess.py`, eight weighted parts): [Overall Test Score - 2026-12-05](Overall-Test-Score---2026-12-05). Outside benchmarks (`qasight test-bench`, `bench/`, `standard.py`, `score_version.py`, `kept.py`): [Outside Benchmarks for Test Writing - 2026-12-05](Outside-Benchmarks-for-Test-Writing---2026-12-05). Changing `assess.py`, `mutation.py` or `checks.py` needs a new `SCORE_VERSION`; never redraw a frozen split. Engines (`engines.py`, `merge.py`, `write-tests --engine`, `test-bench --solver`): [Test-Writing Engines - 2026-12-05](Test-Writing-Engines---2026-12-05); prefer adding an existing tool as an engine over building a writer.
* **Pages demo:** [GitLab Pages Demo](GitLab-Pages-Demo) (covers GitHub Pages too).
* **Reporting:** [QA Strategies § How results are logged and surfaced](QA-Strategies#how-results-are-logged-and-surfaced) and the reporter section of [Command Reference](Command-Reference).
* **E2E harness:** [E2E Harness Operations Guide](E2E-Harness-Operations-Guide).
* **Docs vault, wiki and site:** [vault schema](CLAUDE), [Docs Vault and Wiki Sync](Docs-Vault-and-Wiki-Sync---2026-10-07) and [Docs Site](Docs-Site---2026-10-19). Images go under `docs/assets/` and must be embedded from a note to reach Obsidian and the wiki. A new note gets a `nav` entry in `mkdocs.yml` to show in the site's menu.
* **Getting started:** [Getting Started](Getting-Started) is tested by `examples/getting-started/` in CI. A change to the commands or config it shows updates both.
* **UI:** the React frontend in `frontend/` is the only UI; its API types are generated from FastAPI's OpenAPI schema.
* **Delta semantics:** [Delta Comparison Policy](Delta-Comparison-Policy).
* **Design decisions:** [Specs & ADRs](Specs-and-ADRs).
* **Open debt and next steps:** [Technical Debt Tracker](Technical-Debt-Tracker), [Product Roadmap](Product-Roadmap).
* **History:** dated plans, audits and phase checklists are in [Archive](Archive). They describe the code as it was, not as it is.

## Rules

The full conventions (frontmatter, ingest / query / lint, the log) are in the [vault schema](CLAUDE); `python scripts/docs_vault.py lint` checks them.

1. **Read before writing.** Check the relevant note above before refactoring core architecture or changing a CLI argument.
2. **Keep docs in step.** If you change a CLI command, execution state logic or infrastructure setup, update the matching note under `docs/` in the same pull request. Bump the note's `updated` date.
3. **Point, don't paste.** If a note already explains something, link to it instead of repeating it.
4. **Links.** Use standard relative markdown links with spaces encoded as `%20` (e.g. `[Command Reference](../CLI%20Commands/Command%20Reference.md)`), so they work on GitHub and in Obsidian. When you move or rename a note, update the links to it and [Index](Home) in the same change.

---

_Generated from [`docs/Prompts & Snippets/Agent Context Guide.md`](https://github.com/arieleven/qasight/blob/main/docs/Prompts%20%26%20Snippets/Agent%20Context%20Guide.md). Edit it there; changes made in the wiki are overwritten._
