# Changelog

## v1.1.0 — ShipProof

- Renamed the skill from “100x Pro” to **ShipProof**.
- Added `DESCRIPTION.md`, a standalone description that does not depend on the original 100x project.
- Added a run manifest (commit(s), build/version, harness/model/tool/runtime, seed/timeout/budget, commands, artifacts, checks run/not run, red proof, judge rounds, timestamp, redactions) and traceability matrix (ask → artifact/proof/status).
- Added a regression corpus rule: every prior finding/fix becomes a fixture that fails on the old behavior.
- Added an adversarial pass (tool misuse, edge input, concurrency, security/privacy, a11y, i18n, performance, migration rollback, owner’s exact words), with a labeled builder-adversarial fallback.
- Added a human gate for R3/production/payments/privacy/migrations.
- Added impact analysis (targeted first, then relevant full suite/matrix) and a cost/time/token ledger.
- Strengthened the strength table, portable prompt, README, roadmap, and changelog.
- Proof status remains explicit: v1.1.0 is a design synthesis, not an independent evaluation.

## v1.0.1 — Proof-status caveat

- Added an explicit proof-status statement: the earlier release was a design synthesis, not yet independently evaluated.
- Kept the same scope; documented that “stronger/faster/more accurate” are design claims until bakeoff/routing/mutation runs exist.

## v1.0.0 — First independent Pro release

- Consolidated the 100x workflow into one skill core with risk tiers R0–R3, a proof ledger, six properties/blocks/seams, mutation/survivor reading, red proof, fresh-judge protocol, handoff/watchdog, quality expansion, and a skill-evaluation plan.
- Published with MIT license, NOTICE attribution, README, roadmap, and portable prompt.
