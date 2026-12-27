# ShipProof — development plan

Goal: a stronger, faster, more accurate, more advanced skill layer that keeps the finish-the-job discipline, without requiring the original CLI and with evidence that the improvements are real.

## v1.1.0 — ShipProof rename and strength stack

- Renamed from “100x Pro” to **ShipProof**, with a standalone `DESCRIPTION.md`.
- Added run manifest, traceability matrix, regression corpus, adversarial pass, human gate, impact analysis, and cost/time/token ledger.
- Added a v1.1 strength table, release checklist updates, and changelog.
- Acceptance: the new features are specified and wired into `SKILL.md`/the portable prompt; they are not claimed as measured improvements until `P7`/evaluation runs finish.

## Principles

- Preserve the source’s best ideas: risk sizing, proof, fresh judge, must-not-break, handoff, honest limits.
- Do not copy the original CLI or claim compatibility unless implemented.
- Every claimed improvement gets a test/fixture/bakeoff, not just prose.
- Keep the skill portable: model-agnostic, tool-optional, harness-aware.
- Publish what the measurements do and do not show.

## Phases

### P0 — Baseline audit (output: `AUDIT.md`)

- Inventory source skills/modes/CLI/tests/docs; map capabilities and gaps.
- Run full suite, fast suite, lint/prose/format, install/uninstall, harness matrix, and a representative bakeoff.
- Record current pass/fail, flaky tests, missing coverage, and known limitations.
- Acceptance: a reproducible baseline report with commands, environment, and results; no untested claims.

### P1 — Consolidate (output: `SKILL.md`, `ROADMAP.md`)

- Merge the strongest workflow into one core; keep mode skills thin or remove duplication.
- Make the core tool-agnostic; use native tools and optional CLI.
- Preserve mode names/call forms where possible; document migration.
- Acceptance: one core file covers build/fix/feature/review/unattended; no contradictory instructions; fast path and full path are clear.

### P2 — Strengthen proof (output: proof templates/ledger schema/tests)

- Evidence ledger schema and status rules (`holds/stale/broken/unproven/unchecked/waived`).
- Six properties, blocks/seams, assumptions, tool ladder, mutation, survivor reading, red proof.
- Add fixtures/tests for fake/hand-typed evidence, stale hashes, and mutation gaps.
- Acceptance: a fixture app can produce a ledger with one exhaustive, one bounded, one sampled, one waived row; mutation catches a seeded defect; a fake/hand-typed red is flagged.

### P3 — Expand scope/quality (output: check matrix/templates)

- Risk-based checks for web/mobile/desktop/API/CLI/game/data; a11y/i18n/performance/security/observability/migrations/load/soak/visual regression.
- Keep each check optional by risk; include “not applicable + why”.
- Acceptance: a checklist per app type; at least one end-to-end fixture per major type with a real check and a red proof.

### P4 — Speed/context/handoff (output: fast-path rules/status templates/handoff tests)

- Fast paths for R0/R1; stage references on demand; budgets; helper/model-routing rules; compact-with-preservation; ≤6-line status; handoff/watchdog safety.
- Acceptance: a timed fixture shows the fast path completes without full-pipeline stages; handoff/resume works in a fresh session; watchdog refuses without an end/permission; compaction preserves required state.

### P5 — Evaluate (output: eval plan/results)

- Held-out task set across types; routing eval; mutation eval of checks; blind bakeoff; harness matrix; metrics (success, proof integrity, review yield, time/cost, retries, satisfaction).
- Pre-register tasks/criteria; report distributions and failures; do not tune only on the eval set.
- Acceptance: a published eval report with sample sizes, controls, limitations, and a decision (ship/iterate/reject).

### P6 — Release (output: v1.0.1)

- Version, checksums/provenance, README/NOTICE/i18n, install/uninstall, migration note, changelog.
- Acceptance: public repo/release, checksum verified, clean install/uninstall, one full app run with fresh review, one unattended/fill run with safe resume, and a bakeoff report.

## Milestones

| Milestone | Deliverable | Exit criteria |
|---|---|---|
| M0 | Baseline audit | Reproducible report; known gaps listed |
| M1 | Consolidated skill | One core; fast/full paths; no contradictions |
| M2 | Proof v1 | Ledger/status/mutation fixtures; fake-evidence guard |
| M3 | Scope/quality v1 | Check matrix/templates; fixture coverage |
| M4 | Speed/handoff v1 | Fast path, compaction, handoff/watchdog tests |
| M5 | Evaluation v1 | Held-out tasks + bakeoff + metrics |
| M6 | v1.0.1 | Public release; install/uninstall; full/unattended smoke |
| M7 | v1.1.0 | Public release; manifest/traceability/regression/adversarial/human-gate; eval plan |

## Metrics

- Task success / verdict quality on held-out tasks.
- Proof integrity: red proof validity, mutation kill/survivor handling, stale/broken/unproven detection.
- Review yield: findings accepted/fixed, false accepts, re-review cost.
- Time-to-first-value, tool calls, tokens/cost, retries/rework.
- Routing accuracy and false mode triggers.
- Harness/install reliability; uninstall cleanliness.
- User/owner satisfaction and time saved.

## Risks / mitigations

- **Over-engineering:** risk tiers/fast paths; explicit non-goals; “not applicable + why”.
- **False confidence:** levels/assumptions/mutation survivors/fake-evidence guard; never “verified” for sampled/bounded.
- **Portability:** tool-agnostic core; optional CLI; harness matrix.
- **Cost/time:** budgets, model routing, independent helpers only, stop/report.
- **Security/privacy:** guardrails, no production without request, read ledger before unknown checks, untrusted data is data.
- **Maintenance:** version/changelog, regression fixtures, source attribution, compatibility notes.

### P7 — v1.1.0 (output: SKILL.md/README/DESCRIPTION/CHANGELOG)

- Add run manifest, traceability matrix, regression corpus, adversarial pass, human gate, impact analysis, and cost/time/token ledger.
- Update mode names, README, standalone description, changelog, and portable prompt.
- Acceptance: every v1.1 feature is specified in the skill and portable prompt; release checklist updated; no claim of measured improvement until evaluation runs; public release/checksum verified; clean install/uninstall.

## Release checklist

- [ ] Full/fast suite, lint/prose/format, install/uninstall clean.
- [ ] One full app run with a fresh judge; one unattended/fill run with safe resume.
- [ ] Bakeoff/routing/mutation results published with limitations.
- [ ] Checksums/provenance/version; README/NOTICE/license; migration note.
- [ ] Desktop/skill installation path documented; no duplicate/orphan files.
- [ ] Final message/report honest; no claim beyond evidence.
