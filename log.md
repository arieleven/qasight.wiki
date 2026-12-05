
# Vault log

Append-only record of changes to the vault's shape. Rules are in the [vault schema](CLAUDE#log).

## 2026-06-25: vault created

Notes moved into `docs/` as an Obsidian vault, and copied once by hand to the GitHub wiki.

## 2026-10-07: restructure for GitHub

Wikilinks converted to relative markdown links, dated plans and checklists moved to `Archive/`, Index, Product Roadmap and Technical Debt Tracker rewritten (pull request 74).

## 2026-10-07: schema, lint and wiki sync

Added the [vault schema](CLAUDE), frontmatter on every note, `scripts/docs_vault.py lint` in CI, and a workflow that regenerates the GitHub wiki from `docs/`. The lint found four leftover wikilinks in Architecture Overview, Deep Dive - Execution Logic and GitLab Pages Demo; fixed. The wiki had not changed since 2026-06-24.

## 2026-10-07: decision notes and wiki-only page

Added [Architecture Consolidation - 2026-10-06](Architecture-Consolidation---2026-10-06) and [Interview Readiness Fixes - 2026-10-07](Interview-Readiness-Fixes---2026-10-07). Moved the wiki-only page [GitHub Actions CI and AI Code Review](GitHub-Actions-CI-and-AI-Code-Review) into `Archive/` so the first wiki sync doesn't lose it.

## 2026-10-08: diagrams and gap fill

Added [System Diagram](System-Diagram): the architecture image was only embedded in the root README, so it never showed in Obsidian or the wiki. Architecture Overview's text sketch became a Mermaid flowchart. Added [Docs Vault and Wiki Sync - 2026-10-07](Docs-Vault-and-Wiki-Sync---2026-10-07), the second wave of the interview fixes, and this repo's workflows in CI-CD Pipeline Setup. Fixed two stale claims: 1.0.0 was never published to PyPI, and the PyPI trusted publisher named the old repository.

## 2026-10-19: setup prompts

Added [Setup Prompts](Setup-Prompts), copy-paste prompts for adopting Testosterone in another project, linked from Index. Fixed a stale claim in Command Reference: `doctor`, `clean`, `watch` and `init` are registered commands, not roadmap items.

## 2026-10-19: getting started and docs site

Added [Getting Started](Getting-Started), linked from Index, and [Docs Site - 2026-10-19](Docs-Site---2026-10-19). The vault is now also built as a MkDocs site under `/docs/` of the Pages demo; the notes themselves did not change shape.

## 2026-10-19: post-publish features note

Added [Open Source Features - 2026-10-19](Open-Source-Features---2026-10-19), the decision record for the Tier 3 feature pull requests (flaky test detection first).

## 2026-10-19: GitHub Action PR comment note

Added [GitHub Action PR Comment - 2026-10-19](GitHub-Action-PR-Comment---2026-10-19), linked from the Specs & ADRs README.

## 2026-10-19: plugin API

Added [Plugin API - 2026-10-19](Plugin-API---2026-10-19) and a Plugins section in [Command Reference](Command-Reference#plugins).

## 2026-10-19: Playwright adapter

Added [Playwright Adapter - 2026-10-19](Playwright-Adapter---2026-10-19).

## 2026-10-19: UI restyle

Added [UI Restyle - 2026-10-19](UI-Restyle---2026-10-19) to Specs & ADRs and pointed the Phase 5 note at it for the sidebar and the navy tokens.

## 2026-10-21: BehaveX reports

Added [BehaveX Reports - 2026-10-21](BehaveX-Reports---2026-10-21) to Specs & ADRs.

## 2026-10-22: flaky test quarantine

Added [Flaky Test Quarantine - 2026-10-22](Flaky-Test-Quarantine---2026-10-22) to Specs & ADRs.

## 2026-10-22: Ingest and team server

Added [Team Server](Team-Server) to Processes & Guides and [Ingest and Team Server - 2026-10-22](Ingest-and-Team-Server---2026-10-22) to Specs & ADRs, both linked from Index or their hub.

## 2026-10-22: Playwright JSON import

Added [Playwright JSON Import - 2026-10-22](Playwright-JSON-Import---2026-10-22) to Specs & ADRs.

## 2026-10-22: config JSON Schema

Added [Config JSON Schema - 2026-10-22](Config-JSON-Schema---2026-10-22) and an editor autocomplete section in [Command Reference](Command-Reference#editor-autocomplete).

## 2026-10-24: project review

Added [Project Review](project-review), a whole-repo scorecard and verdict, linked from [Index](Home).

## 2026-10-24: switchable team features

Added [Switchable Team Features - 2026-10-24](Switchable-Team-Features---2026-10-24) to Specs & ADRs (the `TESTO_RUN_QUEUE` and `TESTO_AUTH` switches).

## 2026-10-24: throwaway stage containers

Added [Throwaway Stage Containers - 2026-10-24](Throwaway-Stage-Containers---2026-10-24) to Specs & ADRs (the `TESTO_RUNNER` switch and the runner service).

## 2026-10-24: product review

Added [Product Review](product-review) next to the code-side Project Review, and pointed the [Product Roadmap](Product-Roadmap)'s next steps at its Now / Next / Later roadmap.

## 2026-10-25: product roadmap work

Added [Product Roadmap Work - 2026-10-25](Product-Roadmap-Work---2026-10-25) to Specs & ADRs (decisions behind each roadmap item from the Product Review).

## 2026-10-25: comparison page

Added [Compared With Other Tools](Compared-With-Other-Tools), a user-facing guide next to Getting Started (in the docs site nav and the Index), from the Product Review's competitive position.

## 2026-10-26: resource pools

Added [Shared Resource Pools](Shared-Resource-Pools) (guide for `testo lease` and `resources:`) and [Resource Pools and Leases - 2026-10-26](Resource-Pools-and-Leases---2026-10-26), linked from the Index, the Specs & ADRs README and the docs site menu.

## 2026-10-26: project health

Added [Project Health - 2026-10-26](Project-Health---2026-10-26) to Specs & ADRs (the test health score and the test-only AI review checks).

## 2026-10-26: runner coverage

Added [Runner Coverage - 2026-10-26](Runner-Coverage---2026-10-26) to Specs & ADRs (result files recognised by content: Jest/Vitest JSON, TRX, `go test -json`, Robot `output.xml`, Allure folders).

## 2026-10-26: resource lifecycle hooks

Added [Resource Lifecycle Hooks - 2026-10-26](Resource-Lifecycle-Hooks---2026-10-26) to Specs & ADRs (`on_check`, clean releases, `reuse_delay`), linked from its README and the docs site menu.

## 2026-10-26: qualflare follow-ups

Added [Qualflare Follow-ups - 2026-10-26](Qualflare-Follow-ups---2026-10-26) to Specs & ADRs (README badge, asking about your tests, Jira issues from failures), linked from its README and the docs site menu.

## 2026-10-30: affected test selection

Added [Affected Test Selection - 2026-10-30](Affected-Test-Selection---2026-10-30) to Specs & ADRs (`testo affected`, `pytest --testo-affected`, the `affected:` section), linked from its README and the docs site menu.

## 2026-10-30: human-run resource provider

Added [Human-Run Resource Provider - 2026-10-30](Human-Run-Resource-Provider---2026-10-30) to Specs & ADRs (`provider.list`, `testo pool status`; Testosterone never creates or deletes keys on its own), linked from its README and the docs site menu.

## 2026-10-30: opentelemetry export

Added [OpenTelemetry Export - 2026-10-30](OpenTelemetry-Export---2026-10-30) to Specs & ADRs (runs as OTLP traces, the `otel` reporter and `testo otel`), linked from its README and the docs site menu.

## 2026-10-31: architecture review

Added [Architecture Review - 2026-10-31](Architecture-Review---2026-10-31) to Specs & ADRs (ranked findings on the read side, migrations and layering, with proposals), linked from its README, the Index and the docs site menu.

## 2026-10-31: crash detection

Added [Crash Detection - 2026-10-31](Crash-Detection---2026-10-31) to Specs & ADRs (naming stack overflows and crashes on failing stages and tests), linked from its README and the docs site menu.
## 2026-10-31: feature gaps and quick wins

Added [Feature Gaps and Quick Wins - 2026-10-31](Feature-Gaps-and-Quick-Wins---2026-10-31) to Roadmap & Strategy (competitor research and a new-user pass, ranked with effort), linked from the Index, the Product Roadmap and the docs site menu.

## 2026-10-31: ui design review

Added [UI Design Review - 2026-10-31](UI-Design-Review---2026-10-31) to Specs & ADRs with annotated screenshots under `assets/ui-review-2026-10-31/`, linked from its README, the Index and the docs site menu.

## 2026-10-31: engineering health review

Added [Engineering Health Review - 2026-10-31](Engineering-Health-Review---2026-10-31) to Specs & ADRs (tests, CI, docs accuracy, dependencies), linked from its README, the Index and the docs site menu.
## 2026-10-31: engine and CLI bug hunt

Added [Engine and CLI Bug Hunt](engine-cli-review) (reproduced bugs, fixes, ranked proposals), linked from the [Index](Home) and the docs site menu.

## 2026-10-31: importer and integration bug hunt

Added [Importer and Integration Bug Hunt - 2026-10-31](Importer-and-Integration-Bug-Hunt---2026-10-31) to Specs & ADRs (ranked findings, fixes and proposals), linked from its README, the Index and the docs site menu.

## 2026-10-31: paid features to offer free

Added [Paid Features to Offer Free - 2026-10-31](Paid-Features-to-Offer-Free---2026-10-31) to Roadmap & Strategy (competitor paywalls, twelve ranked ideas, licence and trademark rules), linked from the Index, the Product Roadmap and the docs site menu.

## 2026-10-31: security and install review

Added [Security and Install Review - 2026-10-31](Security-and-Install-Review---2026-10-31) to Specs & ADRs (findings R1 to R18, what was fixed, proposals P1 to P4), linked from its README and the docs site menu.
## 2026-11-01: UI review fixes

Added [UI Review Fixes - 2026-11-01](UI-Review-Fixes---2026-11-01) to Specs & ADRs (the five proposals built from the UI design review), linked from its README, the Index and the docs site menu.

## 2026-11-01: engine fixes

Added [Engine Fixes - 2026-11-01](Engine-Fixes---2026-11-01) to Specs & ADRs (what each approved bug-hunt proposal changed), linked from its README and the docs site menu.

## 2026-11-01: better flaky signal

Added [Better Flaky Signal - 2026-11-01](Better-Flaky-Signal---2026-11-01) to Specs & ADRs (gap G1), linked from its README, the Index and the docs site menu.

## 2026-11-01: flaky test issues

Added [Flaky Test Issues - 2026-11-01](Flaky-Test-Issues---2026-11-01) to Specs & ADRs (`TESTO_ISSUES=github`, `testo issues sync`), linked from its README and the docs site menu.

## 2026-11-01: MCP server

Added [MCP Server - 2026-11-01](MCP-Server---2026-11-01) to Specs & ADRs (`testo mcp`), linked from its README and the docs site menu.

## 2026-11-01: quarantine from the UI

Added [Quarantine From the UI - 2026-11-01](Quarantine-From-the-UI---2026-11-01) to Specs & ADRs (gap G2, quick win Q8), linked from its README, the Index and the docs site menu; [Flaky Test Quarantine - 2026-10-22](Flaky-Test-Quarantine---2026-10-22) now points to it.
## 2026-11-01: easy setup

Added [Easy Setup - 2026-11-01](Easy-Setup---2026-11-01) to Specs & ADRs (`testo init` that detects the stack, and the follow-ups for the Action, CI snippets and a PR comment preview), linked from its README and the docs site menu.

## 2026-11-01: setup snippets

Added [Setup Snippets](Setup-Snippets) to Processes & Guides (generated copy-paste CI setup per runner and CI system), linked from the Index, Getting Started, CI-CD Pipeline Setup and the docs site menu.

## 2026-11-01: free copies of paid features

Added [Free Copies of Paid Features - 2026-11-01](Free-Copies-of-Paid-Features---2026-11-01) to Specs & ADRs (coverage on the PR comment, weekly digest, redaction before storing, backup and restore, failed-first ordering), linked from its README and the docs site menu.

## 2026-11-01: new user journey audit

Added [New User Journey Audit - 2026-11-01](New-User-Journey-Audit---2026-11-01) to Roadmap & Strategy (manual steps, automation and ranked proposals for each step of a new user's path), linked from the Index, the Product Roadmap and the docs site menu.

## 2026-11-01: new user journey automation

New ADR [New User Journey Automation - 2026-11-01](New-User-Journey-Automation---2026-11-01), linked from the Specs README, the audit's Status section and the docs site menu (#278).

## 2026-11-01: test source in AI summaries

New ADR [Test Source in AI Summaries - 2026-11-01](Test-Source-in-AI-Summaries---2026-11-01) (opt-in failing test source in the AI failure summary), linked from the Specs README, Phase 4 BYOK and Failure Analysis, the Command Reference and the docs site menu.

## 2026-11-02: run deletion and stop

New ADR [Run Deletion and Stop - 2026-11-02](Run-Deletion-and-Stop---2026-11-02) (delete chosen runs, a Stop button with a stop scope per run, run settings on the Runs page), linked from the Specs README and the docs site menu.

## 2026-11-02: lifecycle fixes

New ADR [Lifecycle Fixes - 2026-11-02](Lifecycle-Fixes---2026-11-02) (storage limits and visibility, unfinished runs, token rotation), linked from the Specs README, Team Server and the docs site menu. Team Server gains Storage and Rotating the token sections.

## 2026-11-04: rename to QASight

New ADR [Rename to QASight - 2026-11-04](Rename-to-QASight---2026-11-04), linked from the Specs README, Publishing to PyPI and the docs site menu. Every current note now says QASight, `qasight` and `qasight.yaml`, with links to `github.com/arieleven/qasight` and `arieleven.github.io/qasight`; archived notes keep the old names.

## 2026-11-05: QASight logo

New ADR [QASight Logo - 2026-11-05](QASight-Logo---2026-11-05) (the eye and name, rendered by `scripts/render_logo.js`), linked from the Specs README and the docs site menu.

## 2026-11-05: added Tidy Cards and Demo Examples

New ADR [Tidy Cards and Demo Examples - 2026-11-05](Tidy-Cards-and-Demo-Examples---2026-11-05): collapsible cards, 3-row lists, and the live demo's marked fake examples.

## 2026-11-08: added UI Polish

New ADR [UI Polish - 2026-11-08](UI-Polish---2026-11-08): the small touches from the Vision UI reference and its licence check, with screenshots in `docs/assets/ui-polish-2026-11-08/`. Linked from the Specs README and the docs site menu.

## 2026-11-11: added External Audit Tools

New ADR [External Audit Tools - 2026-11-11](External-Audit-Tools---2026-11-11): what the third-party review tools found and the fixes. Linked from the Specs README and the docs site menu.

## 2026-11-12: added Release Scorecard

New ADR [Release Scorecard - 2026-11-12](Release-Scorecard---2026-11-12): the `qasight scorecard` tools, scores, scans of any repository and the release gate. Linked from the Index, the Specs README and the docs site menu.

## 2026-11-12: added Release Gate

New ADR [Release Gate - 2026-11-12](Release-Gate---2026-11-12): which third-party checks run on every pull request and which gate a release. Linked from the Specs README and the docs site menu.

## 2026-11-12: added Scorecard on MegaLinter

New ADR [Scorecard on MegaLinter - 2026-11-12](Scorecard-on-MegaLinter---2026-11-12): MegaLinter as the scorecard's engine and Sonar and Codacy style scores. Linked from the Index, the Specs README and the docs site menu.

## 2026-11-12: added Adoption Blockers and the Stability Policy

New ADR [Adoption Blockers - 2026-11-12](Adoption-Blockers---2026-11-12) and guide [Stability and Deprecation Policy](Stability-and-Deprecation-Policy). Linked from the Index, the Specs README and the docs site menu.

## 2026-11-12: added Menu by Question

New ADR [Menu by Question - 2026-11-12](Menu-by-Question---2026-11-12): the UI menu grouped by question, Project health renamed Test health and Scorecard renamed Code quality. Linked from the Specs README and the docs site menu.

## 2026-11-12: added Plug and Play

New ADR [Plug and Play - 2026-11-12](Plug-and-Play---2026-11-12): seven setup-friction fixes in three waves, starting with `qasight init --attach`. Linked from the Index, the Specs README and the docs site menu.

## 2026-11-12: added Automation and Unification

New ADR [Automation and Unification - 2026-11-12](Automation-and-Unification---2026-11-12): one flaky rule across every page, release and environment filled in from CI, and the plan for the next waves. Linked from the Specs README and the docs site menu.

## 2026-11-12: added Standards Compliance

New ADR [Standards Compliance - 2026-11-12](Standards-Compliance---2026-11-12): where QASight stands against OpenSSF Best Practices, SLSA, OWASP ASVS, WCAG 2.1 AA and ISO/IEC 25010. Linked from the Specs README and the docs site menu.

## 2026-11-15: added Closed Network Install

New guide [Closed Network Install](Closed-Network-Install) and ADR [Closed Network Install - 2026-11-15](Closed-Network-Install---2026-11-15): installing with no internet, a self-hosted GitLab and an internal AI model. Linked from Index, the Specs README, the Agent Context Guide and the docs site menu.

## 2026-11-15: added CLI-Only Bug Hunt

New note [CLI-Only Bug Hunt - 2026-11-15](CLI-Only-Bug-Hunt---2026-11-15): bugs a UI review can't see, eight fixed, and a CLI end-to-end CI job. Linked from the Specs README and the docs site menu.

## 2026-11-15: added Contributors Cleanup

New ADR [Contributors Cleanup - 2026-11-15](Contributors-Cleanup---2026-11-15): why `main` was rewritten to take Claude, Cursor and Dependabot off the Contributors list, and the CI check that keeps them off. Linked from the Specs README and the docs site menu.

## 2026-11-16: added Surpass ReportPortal

New ADR [Surpass ReportPortal - 2026-11-16](Surpass-ReportPortal---2026-11-16) and guides [Moving from ReportPortal](Moving-from-ReportPortal), [Benchmark](Benchmark) and [Beta Case Study Kit](Beta-Case-Study-Kit). Linked from Index, the Specs README, the Agent Context Guide and the docs site menu.

## 2026-11-20: added Focus Review

New note [Focus Review - 2026-11-20](Focus-Review---2026-11-20): one core promise, ten commands in `qasight --help` (`help --all`, `help --json` for the rest), a shorter README and an Overview that leads with what needs attention. The REST API table moved into the Architecture Overview and the v1.0 migration into the Stability and Deprecation Policy. Linked from the Specs README and the docs site menu.

## 2026-11-20: added Upload Without Python

New guide [Upload Without Python](Upload-Without-Python) and ADR [Go Uploader - 2026-11-20](Go-Uploader---2026-11-20): `qasight-upload`, a one-file Go uploader for CI. Linked from Index, the Specs README, Team Server, the Agent Context Guide and the docs site menu.

## 2026-11-20: added Merge and Automate

New note [Merge and Automate - 2026-11-20](Merge-and-Automate---2026-11-20): 13 merges and automatic defaults (what's new after each run, no `--cycle` or ids needed, JSON for agents, one export, settings in `qasight.yaml`, one Settings page). Linked from the Specs README and the docs site menu.

## 2026-11-20: added Closed-Network Monorepo Rollout

New note [Closed-Network Monorepo Rollout - 2026-11-20](Closed-Network-Monorepo-Rollout---2026-11-20): one GitLab include that records every job of a monorepo, Behave and BehaveX in `qasight init --scan`, and the fixes a monorepo trial showed. Linked from the Specs README and the docs site menu.

## 2026-11-20: added Stress Test

New note [Stress Test - 2026-11-20](Stress-Test---2026-11-20): where QASight slows down or fails under load, two fixes and six proposals. Linked from the Specs README and the docs site menu.

## 2026-11-28: added Agent-Ready Failures and Evidence Checks

New note [Agent-Ready Failures and Evidence Checks - 2026-11-28](Agent-Ready-Failures-and-Evidence-Checks---2026-11-28): failure briefs, MCP drill-down, evidence checks and `expect:`, triage skills, flaky categories, CTRF, `--repeat-new`, issue reopen and Jira. Linked from the Specs README and the docs site menu.

## 2026-12-04: added Agent Trust Checks

New note [Agent Trust Checks - 2026-12-04](Agent-Trust-Checks---2026-12-04): the agent-trust pilot built into run warnings, `expect:` rules, a run receipt and a write-tests skill. Linked from the Specs README and the docs site menu.

## 2026-12-04: test-writing pipeline note

Added [Test-Writing Pipeline and Quality Curve - 2026-12-04](Test-Writing-Pipeline-and-Quality-Curve---2026-12-04), linked from the Specs README and the Agent Context Guide.

## 2026-12-05: mixed models and raise the bar

New note [Mixed Models and Raise the Bar - 2026-12-05](Mixed-Models-and-Raise-the-Bar---2026-12-05), linked from the Specs README, the Agent Context Guide and the docs site menu.

## 2026-12-05: overall test score

New note [Overall Test Score - 2026-12-05](Overall-Test-Score---2026-12-05), linked from the Specs README, the Agent Context Guide and the docs site menu.

## 2026-12-05: outside benchmarks for test writing

New note [Outside Benchmarks for Test Writing - 2026-12-05](Outside-Benchmarks-for-Test-Writing---2026-12-05), linked from the Specs README, the Agent Context Guide and the docs site menu.

## 2026-12-05: test-writing engines

New note [Test-Writing Engines - 2026-12-05](Test-Writing-Engines---2026-12-05), linked from the Specs README, the Agent Context Guide and the docs site menu.

---

_Generated from [`docs/log.md`](https://github.com/arieleven/qasight/blob/main/docs/log.md). Edit it there; changes made in the wiki are overwritten._
