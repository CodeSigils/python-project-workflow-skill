# Decisions

Durable records of non-obvious maintainer choices that would otherwise be
re-researched. Each entry states its status, the date it was decided, the
external sources behind it, and the trigger that should send a maintainer back
to re-check it. Every source URL must be registered in
[`evidence-urls.json`](evidence-urls.json), which `scripts/verify-urls.py` checks
against its expected status and content.

Keep entries short and honest: record the decision and its evidence, not a
tutorial. When a decision changes, flip its `Status` or add a superseding entry
rather than rewriting history; git history remains the full change record.
`scripts/validate.py` rejects an entry with a missing or duplicate ID, an unknown
status, or a source that is not registered. Each decision is enabled by a
finding in [`research/index.md`](research/index.md); consult that record and this
log before researching a covered concern again.

## Open follow-ups

- **2026-12-12 — Refresh stale evidence verification stamps (low risk, no breakage observed).** `docs/evidence-urls.json` entries `Codex skill discovery` and `OpenCode skill discovery` (`last_verified` 2026-08-16) were spot-checked on 2026-12-12 (200 + required anchors OK). Other manifest entries also still carry `last_verified` 2026-08-16 (`Agent Skills specification`, `Claude Code skill discovery`, `Gemini CLI skill discovery`, `Python packaging user guide`, `Python project workflow repository`) and were not re-verified in this pass. Refresh `last_verified` (and URLs/anchors only if drift is observed) during the next evidence-touching change; confirm with `python3 scripts/verify-urls.py`. Affected URLs are manifest-only today (README Quick Start shows paths, not these URLs); no runtime/skill-content change needed.

## Decision: CI installs uv with the official pinned action

- ID: D1
- Status: accepted
- Decided: 2026-10-15
- Sources: https://docs.astral.sh/uv/guides/integration/github/, https://github.com/astral-sh/setup-uv
- Recheck: a new major release of uv or of `astral-sh/setup-uv`, or a Dependabot bump of the action pin

Rationale: The official integration guide and the action's own README both
recommend `astral-sh/setup-uv`, and the guide calls pinning a specific uv version
a best practice. `actions/checkout` must run before `setup-uv` when the job reads
the repository, and combining `actions/setup-python` with `setup-uv` is
explicitly supported and faster because the runner image caches the interpreter.
The toolchain checks (Ruff, ty, shellcheck) do not depend on the Python version
under test, so they run once in a dedicated `lint` job instead of on every matrix
leg. Caching is enabled explicitly (`enable-cache: true`) and the action pin is
the full 40-character commit SHA shown in the action's README.

## Decision: Pin GitHub Actions and never persist checkout credentials

- ID: D2
- Status: accepted
- Decided: 2026-10-15
- Sources: https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- Recheck: a change to GitHub's hardening guidance, or when a new workflow or action is added

Rationale: GitHub's security-hardening guidance recommends pinning third-party
actions to a full-length commit SHA, the only reference that cannot be moved,
because a tag can be reassigned to a different commit. Every checkout sets
`persist-credentials: false` so the token is not written into the local Git
config, each job keeps the smallest permissions it needs (`contents: read` by
default), and CI never stores a personal access token. `scripts/validate-ci.py`
enforces the action pins and the credential rule.

## Decision: Consult and record evidence before future durable maintainer decisions

- ID: D3
- Status: accepted
- Decided: 2026-10-15
- Sources: https://ebse.webspace.durham.ac.uk/, https://www.gov.uk/government/publications/evidence-led-assurance-for-the-software-development-lifecycle, https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html
- Recheck: after the next durable decision is recorded, or if the primary guidance changes
- Context: whether durable maintainer decisions can rely on an unstructured, repeatable research process
- Evidence appraisal: EBSE supplies the research sequence; GOV.UK and AWS supply applicable, official decision-assurance and ADR guidance. This small repository needs traceability, not a universal evidence score or routine trade-study matrix.
- Outcome check: the next durable decision follows the consultation order, links an R-### finding, and both native and strict standards validators pass.
- Evidence profile: primary

Rationale: Evidence-based software engineering starts with an answerable
question, suitable evidence, and an applicability appraisal. Government
assurance guidance requires evidence to support a decision, while ADR guidance
keeps context and consequences auditable. This repository will consult its
local decision log, evidence manifest, and research register before repeating
research; a new durable decision records the relevant finding, sources,
limitations, and a recheck trigger. The mechanism is local to this repository,
not dependent on the exploratory lab.

## Decision: Automate Dependabot patch and minor merges and exempt queued work from hygiene review debt

- ID: D4
- Status: accepted
- Decided: 2026-11-04
- Sources: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows, https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request, https://docs.github.com/en/code-security/dependabot/working-with-dependabot/automating-dependabot-with-github-actions, https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-on-actions, https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference
- Recheck: a change to GitHub scheduled-workflow, auto-merge, or Dependabot guidance, or a Dependabot/Actions configuration change that alters this flow
- Context: whether scheduled hygiene failures from unreviewed Dependabot pull requests should be fixed by automation rather than by relaxing the gate
- Evidence appraisal: GitHub documents schedule delay under load, auto-merge gated by required checks, and Dependabot rebase cadence and read-only default token. These primary sources apply directly to this repository's solo-maintainer, SHA-pinned, strict-check setup.
- Outcome check: a Dependabot patch/minor PR enables auto-merge after CI; `check-repo-hygiene.py --self-test` proves queued PRs are skipped; CI and validators pass.
- Evidence profile: primary

Rationale: Two consecutive Monday runs failed only in the repository-hygiene job
because the two open Dependabot pull requests had no review beyond the three-day
grace period. The repository deliberately requires zero approvals for its solo
maintainer, so a review requirement in the hygiene gate cannot be satisfied by
the same automation that is meant to merge bot updates. GitHub documents that
auto-merge waits for required checks, that Dependabot rebases on its weekly
schedule or on conflict rather than immediately when merely behind, and that
Dependabot-triggered workflows receive a read-only token unless permissions are
explicit. Automating patch and minor merges therefore addresses the backlog
while keeping required checks as the gate; excluding queued pull requests from
review debt keeps the hygiene signal for genuinely neglected work. Major
upgrades remain manual because they are migrations.


## Decision: Use a bounded PEP 621 inspection-first contract in PPW

- ID: D5
- Status: accepted
- Decided: 2026-11-23
- Sources: https://packaging.python.org/en/latest/specifications/pyproject-toml/, https://peps.python.org/pep-0621/, https://packaging.python.org/en/latest/specifications/core-metadata/, https://packaging.python.org/en/latest/guides/writing-pyproject-toml/, https://peps.python.org/pep-0639/
- Recheck: a PyPA pyproject/core-metadata/PEP 639 spec change, a packaging-guide change that alters PEP 621 guidance, or a PPW behavior case that reveals missing/unsafe metadata inspection boundaries
- Context: whether PPW should treat PEP 621 as a target-repo inspection/compliance domain or as bounded workflow guidance
- Evidence appraisal: PyPA specifications are canonical for current pyproject/core metadata behavior; PEP 621 is final/historical and points to the PyPA spec; the PyPA guide and PEP 639 provide user-facing and license-metadata guidance. These sources support an inspect-first reporting contract, not a universal scanner claim.
- Outcome check: PPW runtime/reference/eval changes report PEP 621 metadata status with evidence, preserve coherent legacy layouts, and deterministic evals pass for bounded inspection cases.
- Evidence profile: primary

Rationale: PPW is a workflow skill, not a packaging compliance engine. PEP 621
metadata is relevant to packaging and compatibility workflows, so PPW should
inspect it before making claims and report bounded, evidence-backed status.
The contract must distinguish aligned, partial, missing, legacy-alternative,
unknown, and not-applicable states; keep `requires-python` inside the Python
Version Contract; avoid imposing PEP 621 on coherent legacy repositories; and
avoid claiming universal compliance. Canonical links belong in research/evidence
records and targeted reference guidance, not as noisy runtime boilerplate.
