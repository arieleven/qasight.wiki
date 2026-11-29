
# QASight docs

Design notes for QASight (`qasight`, CLI `qasight`).
New here? [Getting Started](Getting-Started) adds it to your project in about five minutes. For the design, start with [ARCHITECTURE.md](https://github.com/arieleven/qasight/blob/main/ARCHITECTURE.md) and [README.md](https://github.com/arieleven/qasight/blob/main/README.md).

The notes are plain markdown. They open as an Obsidian vault, and are published as a searchable site at <https://arieleven.github.io/qasight/docs/>. Dated plans, audits and phase checklists from earlier development are in the [Archive](Archive).

## Architecture

- [System Diagram](System-Diagram): the architecture picture, what each part does, and where every other diagram lives
- [Architecture Overview](Architecture-Overview): component flowchart, modules, engine, adapters, artifact layout, persistence
- [Deep Dive - Execution Logic](Deep-Dive---Execution-Logic): session init, the subprocess loop, teardown

## Using the CLI

- [Getting Started](Getting-Started): install, write `qasight.yaml`, run a cycle, see what changed, run it in GitHub Actions
- [Compared With Other Tools](Compared-With-Other-Tools): where QASight fits next to Allure, ReportPortal, Currents, Trunk and Datadog, and when to pick one of them instead
- [Setup Prompts](Setup-Prompts): copy-paste prompts for an AI assistant to install QASight in your project, write `qasight.yaml`, add CI and open the UI
- [Command Reference](Command-Reference): every `qasight` command, flag and exit code, and the `qasight.yaml` schema
- [Troubleshooting and Error Codes](Troubleshooting-and-Error-Codes): exit codes, NDJSON errors, debugging playbook

## Testing and CI

- [QA Strategies](QA-Strategies): how runs are defined, triggered, logged, and how the orchestrator tests itself
- [Setup Snippets](Setup-Snippets): copy-paste CI setup for each runner (pytest, Jest, Vitest, Playwright, Go, .NET, Maven, Gradle, RSpec, PHPUnit) on GitHub Actions, GitLab CI, Jenkins and CircleCI, no config file needed
- [CI-CD Pipeline Setup](CI-CD-Pipeline-Setup): GitHub Action, GitLab template, runner image, test tiers
- [Team Server](Team-Server): one shared history for every CI job, with `qasight ingest --server`, the UI and Postgres in Docker
- [Moving from ReportPortal](Moving-from-ReportPortal): point ReportPortal agents at a team server, import launches and defect decisions, and what replaces auto-analysis
- [Benchmark](Benchmark): a million stored results, agents reporting at once, and how fast the pages open, reproducible with `scripts/benchmark.py`
- [Beta Case Study Kit](Beta-Case-Study-Kit): running a month with a design-partner team, interview questions, and before and after numbers from `qasight case-study`
- [Stability and Deprecation Policy](Stability-and-Deprecation-Policy): what stays stable in 1.x, and how much warning a change gets
- [Upload Without Python](Upload-Without-Python): `qasight-upload`, one file with nothing to install, sends a CI job's results to the team server
- [Closed Network Install](Closed-Network-Install): run QASight with no internet, with a self-hosted GitLab and an AI model inside the network: one bundle to carry in, your registry and PyPI mirror
- [Shared Resource Pools](Shared-Resource-Pools): give each parallel worker its own VM, device or test account with `qasight lease`, safely across laptops
- [E2E Harness Operations Guide](E2E-Harness-Operations-Guide): the external E2E harness
- [GitLab Pages Demo](GitLab-Pages-Demo): the GitHub and GitLab Pages demo pipeline

## Releasing

- [Publishing to PyPI](Publishing-to-PyPI) · [Publishing Docker Images](Publishing-Docker-Images) · [Publishing to Artifactory](Publishing-to-Artifactory)
- [Changelog policy](changelog_automation_policy)

## Decisions and direction

- [Specs & ADRs](Specs-and-ADRs): design decisions that still describe the code
- [Product Roadmap](Product-Roadmap): current state and next steps
- [Technical Debt Tracker](Technical-Debt-Tracker): open backlog
- [Project Review](project-review): whole-repo scorecard (architecture, code, tests, security, docs, CI) and verdict, 2026-10-24
- [Architecture Review](Architecture-Review---2026-10-31): ranked review of module boundaries, data model, scaling limits and extension points, with proposed next steps, 2026-10-31
- [Menu by Question](Menu-by-Question---2026-11-12): the UI menu grouped by question (Overview, Tests, Releases, Share, Settings), Test health and Code quality named apart, 2026-11-12
- [Release Scorecard](Release-Scorecard---2026-11-12): run the repo review tools (security, dependencies, API, web, load, tests) on any repository or version, score it 0-100, compare it with the last version and gate the release, 2026-11-12
- [Plug and Play](Plug-and-Play---2026-11-12): seven ways to cut setup friction (attach to existing CI first), built in three waves, 2026-11-12
- [Scorecard on MegaLinter](Scorecard-on-MegaLinter---2026-11-12): the scorecard runs MegaLinter on any repository and scores like SonarQube and Codacy, 2026-11-12
- [Better Flaky Signal](Better-Flaky-Signal---2026-11-01): flaky means passed on retry, mixed results on one commit, or flips on one branch; broken tests kept apart, 2026-11-01
- [Quarantine From the UI](Quarantine-From-the-UI---2026-11-01): a Quarantine button and `qasight quarantine`, a list the server keeps, applied to `qasight run`, `qasight ingest` and `pytest --qasight`, released after clean runs, 2026-11-01
- [Importer and Integration Bug Hunt](Importer-and-Integration-Bug-Hunt---2026-10-31): ranked bugs found by feeding the importers malformed and real-tool reports, and in the Action, PR comment, alerts, OTel, affected selection and plugins, with fixes and proposals, 2026-10-31
- [Product Review](product-review): product scorecard (positioning against Allure, ReportPortal, Currents and Trunk, onboarding, the red-build workflow, design, accessibility, copy) and the Now / Next / Later roadmap, 2026-10-24
- [Feature Gaps and Quick Wins](Feature-Gaps-and-Quick-Wins---2026-10-31): what paid flaky-test and test-analytics tools do that QASight doesn't yet, ranked with effort, and the bugs a new user hits in the first ten minutes, 2026-10-31
- [New User Journey Audit](New-User-Journey-Audit---2026-11-01): every step from finding QASight to running it for a team, what is still done by hand, and ranked proposals to automate it, 2026-11-01
- [Paid Features to Offer Free](Paid-Features-to-Offer-Free---2026-10-31): which features competitors keep behind paid plans, the ones QASight could give away self-hosted, ranked, and the licence and trademark rules for copying ideas, 2026-10-31
- [UI Design Review](UI-Design-Review---2026-10-31): the web UI as a piece of design (hierarchy, consistency, copy, charts, states, accessibility), ranked findings with annotated screenshots, 2026-10-31
- [Engineering Health Review](Engineering-Health-Review---2026-10-31): test suite, CI, docs accuracy and dependencies (flaky tests, Dependabot, TypeScript 7), what was fixed and ranked proposals, 2026-10-31
- [UI Review Fixes](UI-Review-Fixes---2026-11-01): what was built from the review's proposals (cycle results on the Cycles grid, run labels with time and branch, the Compare test list under the summary, test page charts, quieter cards), 2026-11-01
- [Engine and CLI Bug Hunt](engine-cli-review): reproduced bugs in `qasight`, config parsing, the engine, storage and the importers, what was fixed, and ranked proposals for the rest, 2026-10-31
- [Agent Context Guide](Agent-Context-Guide): which note to read before changing what (for AI coding agents)

## The vault itself

- [Vault schema](CLAUDE): frontmatter, linking and the ingest / query / lint rules for these notes
- [Vault log](log): record of changes to the vault's structure

---

_Generated from [`docs/Index.md`](https://github.com/arieleven/qasight/blob/main/docs/Index.md). Edit it there; changes made in the wiki are overwritten._
