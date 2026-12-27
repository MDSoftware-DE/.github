# Codex Org Standards

This document defines the minimum standard for Codex-driven changes across MDSoftware-DE repositories.

## Default Language
English is the default language for:
- Documentation
- GitHub issues
- Pull request titles and descriptions
- Operational run notes

## Required Repo Files
Each active repository should contain:
- `AGENTS.md` with the org baseline block from `docs/codex/AGENTS_BASELINE_BLOCK.md`
- `docs/AGENTS.md` with repository-specific documentation and Mermaid authoring notes (template: `docs/codex/DOCS_AGENTS_TEMPLATE.md`)
- `docs/diagrams/README.md` with Mermaid style guidance (template: `docs/codex/DIAGRAMS_README_TEMPLATE.md`)
- `.github/ISSUE_TEMPLATE/*` aligned with the org baseline
- `.github/workflows/policy-standards.yml` aligned with `docs/codex/workflows/policy-standards.yml`
- `.github/workflows/quality-gate.yml` aligned with `docs/codex/workflows/quality-gate.yml`
- `.github/workflows/security-checks.yml` aligned with `docs/codex/workflows/security-checks.yml`
- `.github/workflows/deterministic-builds.yml` aligned with `docs/codex/workflows/deterministic-builds.yml`
- `.github/workflows/docs-governance.yml` aligned with `docs/codex/workflows/docs-governance.yml`
- `pull_request_template.md` and `CONTRIBUTING.md` aligned with org defaults

## GitHub Actions Build Routing

### Purpose

Keep organization CI independent from GitHub-hosted runner billing while preserving required security, policy, quality, test, and build gates.

### Current Status Snapshot

- Wolverine is the central trusted self-hosted build runner.
- Central reusable workflows use the labels `self-hosted` and `wolverine` by default.
- HULK, Nightcrawler, Colossus, Vision, and WANDA remain deployment or runtime targets unless a repository documents a narrow exception.
- GitHub-managed artifact storage and Dependabot are separate migration concerns.

### Last Change

On 2026-07-31, the organization made Wolverine the permanent default and prohibited automatic GitHub-hosted fallbacks.

### Quick Test

Run `python .github/scripts/validate_runner_policy.py --repo-root . --repository MDSoftware-DE/.github --allowlist .github/runner-policy-allowlist.json` and verify that it exits successfully.

### Maintenance Rule

Every feasible Linux job must resolve to labels containing both `self-hosted` and `wolverine`, or to the CI cluster class `md-klein` as the only label. Required gates remain enabled. Hosted execution requires an exact central allowlist entry with owner, approval reference, and review date.

## Documentation Structure Baseline
Documentation is standardized around these canonical paths:
- `docs/README.md` (or `docs/index.md`) as entry point
- `docs/architecture/` for architecture-level artifacts
- `docs/diagrams/` for Mermaid diagrams and visual system views
- `docs/runbooks/` for operational procedures and recovery playbooks

When legacy flat files exist (for example `docs/architecture.md`), keep them linked and migrate incrementally.

## Mermaid Quality Baseline
- Do not use `\\n` escape sequences in Mermaid labels.
- Use color mapping in flowcharts (`classDef` + `class`/`style`) for key domains.
- State diagrams must define at least 3 semantic color groups with `classDef`, map states with grouped `class`/`style` assignments, and use semantic class names.
- For better GitHub renderer compatibility in state diagrams, prefer explicit state aliases (`state "Label" as id`) and optional inline class markers (`id:::class`).
- Sequence diagrams must use `autonumber` or explicit contiguous prefixes (`1.`, `2.`, ...), plus colored visual grouping with `rect` or `box`.
- ER diagrams must define color styling via `classDef default`, semantic `classDef` + grouped `class`/`style` assignments, or explicit per-entity `style` mapping.
- For GitHub compatibility in ER diagrams, avoid `stroke-width` and `font-weight` in ER `classDef`/`style` statements; use `fill`, `stroke`, and `color`.
- Prefer diagrams under `docs/diagrams/` and keep them renderer-safe for GitHub.

## State Diagram Styling Guide
Use a semantic palette and adapt color assignment to the process meaning in that specific use case.

Recommended baseline classes:
- `entry` (ingress/new): `fill:#E3F2FD,stroke:#1565C0,color:#0D47A1`
- `active` (in-progress/work): `fill:#E0F2F1,stroke:#00695C,color:#004D40`
- `review` (manual check/wait): `fill:#FFF8E1,stroke:#F9A825,color:#795548`
- `success` (completed): `fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20`
- `error` (failed/problem): `fill:#FBE9E7,stroke:#D84315,color:#BF360C`
- `terminal` (ended/cancelled): `fill:#ECEFF1,stroke:#546E7A,color:#263238`

Mermaid snippet:

```mermaid
stateDiagram-v2
  state "Open" as open
  state "In Progress" as in_progress
  state "Done" as done
  state "Failed" as failed

  [*] --> open:::entry
  open:::entry --> in_progress:::active
  in_progress:::active --> done:::success
  in_progress:::active --> failed:::error
  failed:::error --> open:::entry
  done:::success --> [*]

  classDef entry fill:#E3F2FD,stroke:#1565C0,color:#0D47A1;
  classDef active fill:#E0F2F1,stroke:#00695C,color:#004D40;
  classDef success fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20;
  classDef error fill:#FBE9E7,stroke:#D84315,color:#BF360C;

  class open entry;
  class in_progress active;
  class done success;
  class failed error;
```

## Sequence Diagram Styling Guide
Use visual grouping to make participant phases readable.

Recommended baseline:
- Use `autonumber`.
- Use at least one colored `rect` (or colored `box`) block.
- Keep interaction labels concise and deterministic.

Mermaid snippet:

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant API
  participant DB

  rect rgb(236, 246, 255)
    User->>API: submit request
    API->>DB: persist record
    DB-->>API: ok
    API-->>User: accepted
  end
```

## ER Diagram Styling Guide
Use semantic table group colors to separate business objects from lookup and audit entities.

Recommended baseline classes:
- `core`: `fill:#E3F2FD,stroke:#1565C0,color:#0D47A1`
- `lookup`: `fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20`
- `event`: `fill:#FFF8E1,stroke:#F9A825,color:#795548`

Mermaid snippet:

```mermaid
erDiagram
  ACCOUNT ||--o{ CONTACT : has
  ACCOUNT ||--o{ CALL_EVENT : logs
  STATUS_LOOKUP ||--o{ CALL_EVENT : categorizes

  classDef core fill:#E3F2FD,stroke:#1565C0,color:#0D47A1
  classDef lookup fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
  classDef event fill:#FFF8E1,stroke:#F9A825,color:#795548

  class ACCOUNT,CONTACT core
  class STATUS_LOOKUP lookup
  class CALL_EVENT event
```

## Security Workflow Operation

### Purpose

Provide a meaningful shared security gate for public, licensed private, and GitHub Free private repositories without treating unavailable paid features as successful checks.

### Current Status Snapshot

- The default wrapper uses Semgrep Community Edition with `p/default` and local SARIF enforcement.
- Pull requests compare Semgrep findings with the pull request base commit, so new findings fail without silently accepting them.
- SARIF enforcement honors rule-scoped `nosemgrep` in-source suppressions with absent or `accepted` status; unmarked, rejected, under-review, unknown-status and external suppressions remain blocking. Source suppressions require review and justification in the owning repository, not a global rule exclusion.
- Gitleaks runs and enforces findings locally; SARIF upload is disabled by default.
- GitHub dependency review and CodeQL remain available as explicit opt-ins for public repositories or private repositories licensed for GitHub Code Security.
- The default wrapper runs on pull requests and manual dispatch. It does not add a default-branch push trigger, which conserves included GitHub Actions minutes. Dependabot alerts remain the default-branch dependency monitor; manual dispatch performs a full Semgrep scan.
- No Semgrep account, application token, or paid GitHub security feature is required for the default path.

### Last Change

On 2026-09-12, SARIF enforcement was corrected to distinguish Semgrep's retained in-source suppressions from open findings. The scanner, baseline comparison, synthetic fail control, runner labels and enforcement defaults remain unchanged. The prior counter incorrectly blocked HAAS despite zero unsuppressed findings.

### Quick Test

Open a pull request that introduces a source file matching a `p/default` security rule and verify that `security / semgrep` reports a finding and fails. Remove the finding and verify that the same job passes. Run the workflow manually on the default branch to request a full repository scan.

Run `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s .github/scripts/tests` to exercise the actual inline workflow gate with synthetic SARIF. The tests cover open, in-source suppressed, pending/rejected, external, mixed-run and report-only cases and run in the central Wolverine CI job.

### Maintenance Rule

Do not enable dependency review, CodeQL, or SARIF uploads for a private repository unless GitHub Code Security entitlement is confirmed. Keep the Semgrep image on an explicit verified release, keep metrics disabled, and preserve both the synthetic fail control and local SARIF enforcement.

When changing suppression handling, verify the exact SARIF output and gate exit status, not just the scanner's console or JSON summary. Keep open findings blocking. Interpret status explicitly as described by the [SARIF suppression contract](https://docs.oasis-open.org/sarif/sarif/v2.1.0/os/sarif-v2.1.0-os.html); this gate deliberately does not accept external suppressions.

## Enforcement Model
- Org defaults live in `MDSoftware-DE/.github`.
- Reusable PR policy workflow source:
  - `.github/workflows/policy-standards-reusable.yml`
- Reusable quality gate workflow source:
  - `.github/workflows/quality-gate-reusable.yml`
- Reusable security checks workflow source:
  - `.github/workflows/security-checks-reusable.yml`
- Reusable deterministic builds workflow source:
  - `.github/workflows/deterministic-builds-reusable.yml`
- Reusable docs governance workflow source:
  - `.github/workflows/docs-governance-reusable.yml`
- Drift detection workflows run from `MDSoftware-DE/nas-hulk-config` and open TOCHECK issues per repository.
- Branch protection baseline is applied where GitHub plan features permit it.
  - Public repositories: enforced.
  - Private repositories on user account plans may require GitHub Pro for branch protection/rulesets.

## Onboarding New Repositories
1. Copy `docs/codex/AGENTS_TEMPLATE.md` to `<repo>/AGENTS.md`.
2. Copy `docs/codex/DOCS_AGENTS_TEMPLATE.md` to `<repo>/docs/AGENTS.md`.
3. Copy `docs/codex/DIAGRAMS_README_TEMPLATE.md` to `<repo>/docs/diagrams/README.md`.
4. Add `.github/workflows/policy-standards.yml` from `docs/codex/workflows/policy-standards.yml`.
5. Add `.github/workflows/quality-gate.yml` from `docs/codex/workflows/quality-gate.yml`.
6. Add `.github/workflows/security-checks.yml` from `docs/codex/workflows/security-checks.yml`.
7. Add `.github/workflows/deterministic-builds.yml` from `docs/codex/workflows/deterministic-builds.yml`.
8. Add `.github/workflows/docs-governance.yml` from `docs/codex/workflows/docs-governance.yml`.
9. Confirm issue templates come from org defaults.
10. Keep `pull_request_template.md` and `CONTRIBUTING.md` aligned with org defaults.
11. Create the first TOCHECK issue only if intentional deviations are required.
