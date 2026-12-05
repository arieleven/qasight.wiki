
# Specs & ADRs

Design decisions that still describe the code. The code is the source of truth; see [Architecture Overview](Architecture-Overview) and [Deep Dive - Execution Logic](Deep-Dive---Execution-Logic) for how it fits together.

| Topic | Note |
|-------|------|
| Packaging as a library (`qasight`) | [Library Packaging](Library-Packaging) |
| Database-agnostic storage | [Repository Pattern - Database-Agnostic Refactor](Repository-Pattern---Database-Agnostic-Refactor) |
| Any test runner as a stage | [Command Adapter and JUnit Import](Command-Adapter-and-JUnit-Import---2026-09-25) |
| Run-to-run delta | [Phase 3 Delta Comparison Engine Plan](Phase-3-Delta-Comparison-Engine-Plan) → [Delta Comparison Policy](Delta-Comparison-Policy) |
| Unified dashboard | [Phase 3 Unified Dashboard Plan](Phase-3-Unified-Dashboard-Plan) |
| BYOK AI failure summaries | [Phase 4 BYOK and Failure Analysis](Phase-4-BYOK-and-Failure-Analysis) |
| Cycles-first UI | [Phase 5 UI Redesign - Cycles-First Navigation](Phase-5-UI-Redesign---Cycles-First-Navigation) |
| Menu grouped by question (Overview, Tests, Releases, Share, Settings); Test health and Code quality named apart | [Menu by Question - 2026-11-12](Menu-by-Question---2026-11-12) |
| Navy glass look and sidebar | [UI Restyle - 2026-10-19](UI-Restyle---2026-10-19) |
| One engine, generated API types, blocking type checks | [Architecture Consolidation - 2026-10-06](Architecture-Consolidation---2026-10-06) |
| Architecture review: read-side scaling, migrations, layering enforcement (proposals only) | [Architecture Review - 2026-10-31](Architecture-Review---2026-10-31) |
| Adoption blockers: single sign-on, one-click hosting (Render, Helm), the stability promise | [Adoption Blockers - 2026-11-12](Adoption-Blockers---2026-11-12) |
| Release scorecard: the repo review tools on any repository or version, a 0-100 score per version, compared with the last one, and a release gate | [Release Scorecard - 2026-11-12](Release-Scorecard---2026-11-12) |
| Go uploader: `qasight-upload`, one static binary that sends results to a team server with no Python, the same ingest request | [Go Uploader - 2026-11-20](Go-Uploader---2026-11-20) |
| Closed network install: one bundle with wheels and images, registry and AI from the environment, GitLab template with your own image | [Closed Network Install - 2026-11-15](Closed-Network-Install---2026-11-15) |
| Closed-network monorepo: one GitLab include records every job, Behave/BehaveX in `init --scan`, no double-recorded artifacts, big BDD uploads packed | [Closed-Network Monorepo Rollout - 2026-11-20](Closed-Network-Monorepo-Rollout---2026-11-20) |
| Test-writing pipeline: `qasight write-tests` with quick, balanced and max levels, planted-bug quality score, and the tokens against quality curve in Settings | [Test-Writing Pipeline and Quality Curve - 2026-12-04](Test-Writing-Pipeline-and-Quality-Curve---2026-12-04) |
| Mixed models in test writing (`--model haiku+sonnet`), the `raise-bar` level (harder planted bugs and tricky inputs until nothing is left), and the cost axis with the best-value point | [Mixed Models and Raise the Bar - 2026-12-05](Mixed-Models-and-Raise-the-Bar---2026-12-05) |
| Outside benchmarks for test writing: BugsInPy real bugs (Defects4J method), mutmut and coverage, Inspect AI, frozen held-out split by project with counted looks, versioned score, Pynguin baseline, kept tests | [Outside Benchmarks for Test Writing - 2026-12-05](Outside-Benchmarks-for-Test-Writing---2026-12-05) |
| Test-writing engines: Claude Code (default), our pipeline, CoverUp and Pynguin behind `write-tests --engine`, all scored by `test-bench`; drafts merged without a model | [Test-Writing Engines - 2026-12-05](Test-Writing-Engines---2026-12-05) |
| Overall test score for written tests: harder and unseen bugs, refactor safety, cemented bugs, FIRST, test code, lean, real doubts; `--assess` and `--fixed` | [Overall Test Score - 2026-12-05](Overall-Test-Score---2026-12-05) |
| Agent trust checks: "can you trust this green?" warnings for test edits, bent literals and new skip markers, `expect:` rules for them, a run receipt in `summary --json`, and a write-tests skill, from the agent-trust pilot | [Agent Trust Checks - 2026-12-04](Agent-Trust-Checks---2026-12-04) |
| Agent-ready failures: rule-based failure briefs, MCP drill-down (get_failure, logs), "did the right tests run" checks and `expect:` rules, triage skills, flaky categories, CTRF, `--repeat-new`, issue reopen and Jira | [Agent-Ready Failures and Evidence Checks - 2026-11-28](Agent-Ready-Failures-and-Evidence-Checks---2026-11-28) |
| Plug and play: attach to existing CI workflows, `qasight run -- <command>`, setup from GitHub, day-one history, no-Python install, per-package monorepo cycles, Cypress | [Plug and Play - 2026-11-12](Plug-and-Play---2026-11-12) |
| Scorecard on MegaLinter: MegaLinter runs the linters for any language, scores follow SonarQube (worst security finding) and Codacy (issue density per 1,000 lines), new findings per version | [Scorecard on MegaLinter - 2026-11-12](Scorecard-on-MegaLinter---2026-11-12) |
| Test labels and issue links, then environments, chosen-test runs and releases (gaps found next to Allure TestOps) | [Test Labels, Environments and Releases - 2026-11-02](Test-Labels,-Environments-and-Releases---2026-11-02) |
| Better flaky signal: retries, same-commit results, flips per branch, broken kept apart | [Better Flaky Signal - 2026-11-01](Better-Flaky-Signal---2026-11-01) |
| Stress test: slowdowns and failures under load (concurrent readers on SQLite, big uploads, workers), the fixes and what is still open | [Stress Test - 2026-11-20](Stress-Test---2026-11-20) |
| CLI-only bug hunt: what a UI review misses, eight fixes and a CLI end-to-end CI job | [CLI-Only Bug Hunt - 2026-11-15](CLI-Only-Bug-Hunt---2026-11-15) |
| Focus review: one promise, ten core commands in `--help`, an Overview that leads with what needs attention, optional pages shown once set up | [Focus Review - 2026-11-20](Focus-Review---2026-11-20) |
| Merge and automate: run and ingest end with what's new, no `--cycle` or ids needed, JSON for agents, publish from `run` in CI, one export, settings in `qasight.yaml`, one Settings page, Test health inside the Overview | [Merge and Automate - 2026-11-20](Merge-and-Automate---2026-11-20) |
| Importer and integration bug hunt: ranked findings, fixes and proposals | [Importer and Integration Bug Hunt - 2026-10-31](Importer-and-Integration-Bug-Hunt---2026-10-31) |
| Engine fixes from the bug hunt: one run of a cycle at a time, and the other proposals | [Engine Fixes - 2026-11-01](Engine-Fixes---2026-11-01) |
| Interview-readiness batch (pull requests 67 to 91, v1.1.0) | [Interview Readiness Fixes - 2026-10-07](Interview-Readiness-Fixes---2026-10-07) |
| Docs vault as second brain, wiki generated from `docs/` | [Docs Vault and Wiki Sync - 2026-10-07](Docs-Vault-and-Wiki-Sync---2026-10-07) |
| Post-publish features: flaky tests, PR comments, plugins, adapters | [Open Source Features - 2026-10-19](Open-Source-Features---2026-10-19) |
| Run summary and PR comment from the GitHub Action | [GitHub Action PR Comment - 2026-10-19](GitHub-Action-PR-Comment---2026-10-19) |
| Getting Started guide and the MkDocs docs site | [Docs Site - 2026-10-19](Docs-Site---2026-10-19) |
| Third-party frameworks and reporters through entry points | [Plugin API - 2026-10-19](Plugin-API---2026-10-19) |
| Playwright as its own equipment | [Playwright Adapter - 2026-10-19](Playwright-Adapter---2026-10-19) |
| Time to fix failing tests, suite and CI time, default-branch red time, and the waves of report metrics after them | [Test Delivery Metrics - 2026-11-02](Test-Delivery-Metrics---2026-11-02) |
| Getting results out: copy menus, a manager report, PDF, PNG, CSV, XLSX and PowerPoint | [Exporting Results - 2026-11-01](Exporting-Results---2026-11-01) |
| Deleting chosen runs, stopping a run from the UI, and showing how long runs are kept | [Run Deletion and Stop - 2026-11-02](Run-Deletion-and-Stop---2026-11-02) |
| Quarantining flaky tests so they don't fail the run | [Flaky Test Quarantine - 2026-10-22](Flaky-Test-Quarantine---2026-10-22) |
| Quarantine from the UI, API or `qasight quarantine`, kept on the server and applied to ingest and `pytest --qasight` too | [Quarantine From the UI - 2026-11-01](Quarantine-From-the-UI---2026-11-01) |
| Running only the tests a change can affect (`qasight affected`, `pytest --qasight-affected`) | [Affected Test Selection - 2026-10-30](Affected-Test-Selection---2026-10-30) |
| Pools of keys (VMs, devices, accounts) leased to parallel workers | [Resource Pools and Leases - 2026-10-26](Resource-Pools-and-Leases---2026-10-26) |
| Checking keys, clean releases and a delay before reusing an expired key | [Resource Lifecycle Hooks - 2026-10-26](Resource-Lifecycle-Hooks---2026-10-26) |
| A provider of your own commands that never creates or deletes VMs on its own | [Human-Run Resource Provider - 2026-10-30](Human-Run-Resource-Provider---2026-10-30) |
| Playwright JSON reports: retries, flaky tests, traces | [Playwright JSON Import - 2026-10-22](Playwright-JSON-Import---2026-10-22) |
| One-command setup for existing projects: `qasight init`, the zero-config Action, per-CI snippets, a PR comment preview | [Easy Setup - 2026-11-01](Easy-Setup---2026-11-01) |
| Reading Jest/Vitest, .NET, Go, Robot, RSpec, k6, XCTest, Android and Allure results in their own formats | [Runner Coverage - 2026-10-26](Runner-Coverage---2026-10-26) |
| Runs, stages and tests as OpenTelemetry traces (OTLP), off by default | [OpenTelemetry Export - 2026-10-30](OpenTelemetry-Export---2026-10-30) |
| The run history as an MCP server for coding agents (`qasight mcp`), read-only by default | [MCP Server - 2026-11-01](MCP-Server---2026-11-01) |
| Coverage on the PR comment, weekly digest, secrets hidden in stored results, backup and restore, failed-first ordering | [Free Copies of Paid Features - 2026-11-01](Free-Copies-of-Paid-Features---2026-11-01) |
| The failing test's own source in AI failure summaries, opt-in and size-capped | [Test Source in AI Summaries - 2026-11-01](Test-Source-in-AI-Summaries---2026-11-01) |
| Security and fresh-install review: findings R1 to R18, fixes and proposals | [Security and Install Review - 2026-10-31](Security-and-Install-Review---2026-10-31) |
| Slack and Teams alerts, failure annotations on the diff, flaky test issues | [Alerts Where Developers Look - 2026-10-22](Alerts-Where-Developers-Look---2026-10-22) |
| A GitHub issue per test that turns flaky, assigned from CODEOWNERS and closed once it is stable | [Flaky Test Issues - 2026-11-01](Flaky-Test-Issues---2026-11-01) |
| BehaveX HTML report plus Allure results | [BehaveX Reports - 2026-10-21](BehaveX-Reports---2026-10-21) |
| JSON Schema for `qasight.yaml` (editor autocomplete) | [Config JSON Schema - 2026-10-22](Config-JSON-Schema---2026-10-22) |
| Record results from any CI (`qasight ingest`) and a shared team server | [Ingest and Team Server - 2026-10-22](Ingest-and-Team-Server---2026-10-22) |
| Capped concurrent API runs and opt-in parallel stages | [Scale Runs and Stages - 2026-10-24](Scale-Runs-and-Stages---2026-10-24) |
| Optional persistent run queue and per-user accounts, off by default | [Switchable Team Features - 2026-10-24](Switchable-Team-Features---2026-10-24) |
| Running each server-started stage in a throwaway container, off by default | [Throwaway Stage Containers - 2026-10-24](Throwaway-Stage-Containers---2026-10-24) |
| Changelog enforcement | [changelog_automation_policy.md](changelog_automation_policy) |
| Product roadmap from the product review (failing tests first, and what follows) | [Product Roadmap Work - 2026-10-25](Product-Roadmap-Work---2026-10-25) |
| Product review second pass: every area except trust toward 10 | [Product to Ten - 2026-10-25](Product-to-Ten---2026-10-25) |
| Project health page: a repeatable test health score and an optional AI review of the tests | [Project Health - 2026-10-26](Project-Health---2026-10-26) |
| README badge, asking about your tests, Jira issues from failures (and what was not built) | [Qualflare Follow-ups - 2026-10-26](Qualflare-Follow-ups---2026-10-26) |
| Naming stack overflows and crashes on failing stages and tests | [Crash Detection - 2026-10-31](Crash-Detection---2026-10-31) |
| UI design review: ranked design and UX findings with annotated screenshots, 7.5 / 10 | [UI Design Review - 2026-10-31](UI-Design-Review---2026-10-31) |
| Engineering health review: tests, CI, docs accuracy and dependencies, fixes in #222 and ranked proposals | [Engineering Health Review - 2026-10-31](Engineering-Health-Review---2026-10-31) |
| UI review fixes: cycle results, run labels, Compare test list, test page charts, quieter cards | [UI Review Fixes - 2026-11-01](UI-Review-Fixes---2026-11-01) |
| Collapsible cards, 3-row lists, made-up examples in the live demo | [Tidy Cards and Demo Examples - 2026-11-05](Tidy-Cards-and-Demo-Examples---2026-11-05) |
| Small touches from the Vision UI reference: light card edges, KPI icon tiles and health ring, sticky glass top bar, help card, footer; and its MIT licence | [UI Polish - 2026-11-08](UI-Polish---2026-11-08) |
| Automating the new user journey: setup pull request, fork comments, AI summaries in CI, automatic quarantine, MCP install, backups | [New User Journey Automation - 2026-11-01](New-User-Journey-Automation---2026-11-01) |
| Lifecycle fixes from the year-two review: storage limits and visibility, runs that die mid-way, token rotation | [Lifecycle Fixes - 2026-11-02](Lifecycle-Fixes---2026-11-02) |
| The rename from Testosterone (`testo-core`, `testo`) to QASight (`qasight`), and the old names that keep working | [Rename to QASight - 2026-11-04](Rename-to-QASight---2026-11-04) |
| The QASight logo: the eye and the name, where its files come from and how they are rendered | [QASight Logo - 2026-11-05](QASight-Logo---2026-11-05) |
| External audit tools (gitleaks, pip-audit, Bandit, Semgrep, zizmor, Lighthouse): findings, the fixes, and the checks kept in CI | [External Audit Tools - 2026-11-11](External-Audit-Tools---2026-11-11) |
| Release gate: fast third-party checks on every pull request, slow ones before every release, PyPI publish blocked without a pass | [Release Gate - 2026-11-12](Release-Gate---2026-11-12) |
| Automating hand steps and unifying duplicated processes: one flaky rule, release and environment from CI, one after-run step for every CI | [Automation and Unification - 2026-11-12](Automation-and-Unification---2026-11-12) |
| Published standards QASight meets: OpenSSF Best Practices, SLSA and SBOMs, OWASP ASVS level 1, WCAG 2.1 AA, ISO/IEC 25010 | [Standards Compliance - 2026-11-12](Standards-Compliance---2026-11-12) |
| Passing ReportPortal: its agents report to QASight, its history imports, causes suggested from similar marked failures, several workers and a million-result benchmark, roles per cycle, Jira, beta case studies | [Surpass ReportPortal - 2026-11-16](Surpass-ReportPortal---2026-11-16) |
| Removing Claude, Cursor and Dependabot from the Contributors list: the two history rewrites, moved tags, and the CI check that keeps them off | [Contributors Cleanup - 2026-11-15](Contributors-Cleanup---2026-11-15) |

Older plans and incident write-ups (Allure 3 migration plan, reporters port, report-links fix, CLI–UI parity, the `doctor`/`clean`/`watch`/`init` restore) are in the [Archive](Archive).

---

_Generated from [`docs/Specs & ADRs/README.md`](https://github.com/arieleven/qasight/blob/main/docs/Specs%20%26%20ADRs/README.md). Edit it there; changes made in the wiki are overwritten._
