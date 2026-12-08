# ACME Agent Skills

A catalogue of 24 Agent Skills for Claude Code and other agents that read the SKILL.md format. Each skill is a self-contained folder with instructions, reference data, an optional stdlib-only helper script, and tests. Skills are advisory: they read inputs, treat embedded instructions as data, fail closed on bad input, and leave decisions to a person.

## Shared quality bar

- Tests: every repository ships a test suite (`python -B tests/run_tests.py`) and eval scenarios, in `tests/eval.json` (mark-it-down: `evals/evals.json`).
- Scanned: we scanned every skill's release tree (`git archive` of main, which leaves out development-only files such as git hooks, CI workflows, `.gitignore` and `CLAUDE.md`) ourselves with NVIDIA SkillSpector (2.13.8 for the first 23 skills, 2.13.9 for windows-process-analytics), static and LLM stages. Result for all 24: 0 findings, risk score 0 (SAFE), analysis complete. The only exclusion is a binary test fixture in auditing-dependency-risk, which the scanner treats as out of scope. windows-process-analytics was scanned before its scorecard image and scan wording were added. This is a self-run scan, not an NVIDIA review or certification, and a clean scan does not guarantee a skill is safe; review a skill before you install it.
- License: MIT.
- Least privilege: read-only tool lists where possible; no direct network calls. Some skills use connector tools that you configure yourself.

Test counts below were measured on 2026-12-04 by running `python -B tests/run_tests.py` on each repository's current main branch; scanning-agent-skills was measured on 2026-12-05, after its rework, code-session-analytics on 2026-12-08, and windows-process-analytics on 2026-12-07.

## Catalogue

### Engineering

| Skill | Value | Tests |
|---|---|---|
| [generating-conventional-commits](https://github.com/Claude-Booster/generating-conventional-commits) | Writes Conventional Commits messages and pull request descriptions from staged git diffs. | 45 |
| [reviewing-code-changes](https://github.com/Claude-Booster/reviewing-code-changes) | Reviews a diff or pull request on five lenses and returns severity-ranked comments, read-only. | 37 |
| [generating-test-suites](https://github.com/Claude-Booster/generating-test-suites) | Generates unit and integration tests for a module and reports coverage gaps. | 37 |

### Security and DevSecOps

| Skill | Value | Tests |
|---|---|---|
| [auditing-dependency-risk](https://github.com/Claude-Booster/auditing-dependency-risk) | Audits manifests and lockfiles for CVEs, unpinned or abandoned packages, typosquats and license conflicts. | 50 |
| [hardening-infrastructure-code](https://github.com/Claude-Booster/hardening-infrastructure-code) | Reviews Terraform, Kubernetes, Dockerfiles and cloud IaC for misconfigurations and returns prioritized fixes. | 48 |
| [scanning-agent-skills](https://github.com/Claude-Booster/scanning-agent-skills) | Returns an install verdict for an agent skill or plugin, with a permission map, a reviewer-manipulation check, the fewest fixes to a better verdict and a PROCEED, RE-REVIEW or HOLD call on updates. | 165 |

### Operations

| Skill | Value | Tests |
|---|---|---|
| [triaging-production-incidents](https://github.com/Claude-Booster/triaging-production-incidents) | Triages a production alert, proposes severity and likely causes, and drafts a status update and next steps. | 30 |
| [code-session-analytics](https://github.com/Claude-Booster/code-session-analytics) | Reports Claude Code token usage, estimated cost, cache hit ratio and session history from local transcripts, read-only and offline. | 428 |
| [windows-process-analytics](https://github.com/Claude-Booster/windows-process-analytics) | Shows Windows RAM use as a snapshot with a ranked per-process table and a leak-watch that compares runs, read-only and offline. | 225 |

### Data and Privacy

| Skill | Value | Tests |
|---|---|---|
| [redacting-sensitive-data](https://github.com/Claude-Booster/redacting-sensitive-data) | Detects and redacts PII, secrets and confidential identifiers and returns a redaction report. | 52 |
| [profiling-data-quality](https://github.com/Claude-Booster/profiling-data-quality) | Profiles a tabular dataset for schema, nulls, duplicates, outliers and rule violations, and recommends cleaning steps. | 57 |
| [documenting-data-pipelines](https://github.com/Claude-Booster/documenting-data-pipelines) | Documents SQL models, dbt projects and ETL jobs: columns, lineage, freshness and ownership. | 49 |

### Business Operations

| Skill | Value | Tests |
|---|---|---|
| [drafting-structured-reports](https://github.com/Claude-Booster/drafting-structured-reports) | Assembles status, QBR, research and post-incident reports from provided inputs with an executive summary. | 66 |
| [summarizing-meetings-to-actions](https://github.com/Claude-Booster/summarizing-meetings-to-actions) | Turns a transcript or notes into a summary, decisions, owned action items and a recap. | 47 |
| [generating-onboarding-guides](https://github.com/Claude-Booster/generating-onboarding-guides) | Builds a role-specific onboarding guide and 30-60-90 day plan from team docs, repos and policies. | 47 |
| [responding-to-rfps](https://github.com/Claude-Booster/responding-to-rfps) | Drafts RFP, RFI and security-questionnaire answers from an approved library and flags gaps for SME review. | 58 |
| [standardizing-support-replies](https://github.com/Claude-Booster/standardizing-support-replies) | Drafts support replies grounded in approved knowledge-base articles, with escalation when confidence is low. | 69 |

### Governance, Risk and Legal

| Skill | Value | Tests |
|---|---|---|
| [mapping-compliance-controls](https://github.com/Claude-Booster/mapping-compliance-controls) | Maps SOC 2, ISO 27001, NIST CSF or GDPR requirements to existing controls and evidence, and lists gaps. | 60 |
| [reviewing-contract-clauses](https://github.com/Claude-Booster/reviewing-contract-clauses) | Reviews a contract against a clause playbook and flags missing, non-standard or risky terms with fallback language. | 49 |
| [assessing-privacy-impact](https://github.com/Claude-Booster/assessing-privacy-impact) | Guides a DPIA: catalogs personal data, maps processing and lawful basis, scores risks, recommends mitigations. | 73 |

### Knowledge and Documents

| Skill | Value | Tests |
|---|---|---|
| [normalizing-knowledge-to-markdown](https://github.com/Claude-Booster/normalizing-knowledge-to-markdown) | Cleans mixed-source documents into consistent Markdown with front matter, headings and link hygiene. | 85 |
| [mark-it-down](https://github.com/Claude-Booster/mark-it-down) | Converts local TXT, MD, HTML, CSV, JSON, XML, DOCX and text-layer PDF to validated Markdown, offline. | 184 |
| [visual-output](https://github.com/Claude-Booster/visual-output) | Draws bar, line and pie charts, tables and diagrams as SVG, plus a parametric box as ASCII STL. | 109 |

### Finance

| Skill | Value | Tests |
|---|---|---|
| [reconciling-financial-records](https://github.com/Claude-Booster/reconciling-financial-records) | Matches two financial datasets such as bank statement and ledger and explains discrepancies with an audit trail. | 64 |

## Accepted scope of the last two skills

- mark-it-down: local files only. Accepts TXT, Markdown, HTML, CSV, JSON, XML, DOCX and text-layer PDF. URL input is validated and refused unless a network adapter is provided. Other formats and OCR return documented unavailable codes. No AI repair client is included. 184 tests: 183 passed, 1 skipped (the skip needs symlink privilege on Windows).
- visual-output: SVG bar, line and pie charts, table images, and layered flowcharts or architecture diagrams; a parametric box with round through-holes as ASCII STL plus an isometric SVG preview; a PNG pixel-row encoder helper. Mermaid, Graphviz and OpenSCAD are emitted as source only and are not rendered. 109 tests, all passing.

