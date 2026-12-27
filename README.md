# ShipProof — finish the job, then prove it

**ShipProof is a model-agnostic skill for coding agents that turns a brief into a finished result and a proof artifact — not a promise.**

It sizes the job by risk, builds the main path and the riskiest slice first, uses the result the way the owner will, tests the one thing that must not break, gets a fresh judge where possible, and reports exactly what was measured, inferred, or left unknown. It is designed for developers and teams using Claude Code, Cursor, Codex, OpenCode, Pi, Gemini CLI, GitHub Copilot, or any agent that can read a `SKILL.md` and run tools/commands.

## Independent description

- **One line:** ShipProof turns a brief into a finished result and an auditable proof artifact — not a promise.
- **Short version:** It helps an agent size the work by risk, build the main path first, use it, prove the one thing that must not break with a check that has actually failed on a planted defect, get a fresh reviewer, and report levels, limitations, and unknowns. It is proof-first, risk-based, tool-agnostic, and honest about what it has not checked.
- **Full independent description:** see [`DESCRIPTION.md`](DESCRIPTION.md). It is written to stand on its own, without depending on the original 100x project.

This project is an independent synthesis inspired by the workflow ideas and documentation in [`DeadInternetStudios/100x-engineer-skill`](https://github.com/DeadInternetStudios/100x-engineer-skill) (MIT). It is not affiliated with or endorsed by that project, and it does not include the original CLI.

## What is new in v1.1.0

- **A clear, standalone name and description:** renamed from “100x Pro” to **ShipProof**, with `DESCRIPTION.md` written as an independent, self-contained description for GitHub/marketplace use.
- **Run manifest:** every run records commit(s), clean/dirty state, build/version, harness/model/tool/runtime, seed/timeout/budget, commands, artifacts, checks run/not run, red-proof result, judge rounds, timestamp, and redactions — so a run can be reproduced or audited.
- **Traceability matrix:** every ask/acceptance criterion maps to an artifact/proof/status; no ask is closed without a row, and no proof row is orphaned.
- **Regression corpus:** every prior finding/fix becomes a fixture; the fix must fail on the old behavior. Reuse it on every release.
- **Adversarial pass:** a separate pass tries to break the work — tool misuse, bad input, concurrency, security/privacy, accessibility, i18n, performance, migration rollback, and the owner’s exact words. If a second model is unavailable, the builder does a written red-team pass and labels it builder-adversarial.
- **Human gate:** R3/production/payments/privacy/migrations need an owner review before ship; the skill records reviewer/date/scope and never assumes approval.
- **Impact analysis:** changed files/tests drive targeted checks first, then the relevant full suite/matrix when risk justifies it; a must-not-break check is never skipped just because it looks unrelated.
- **Cost/time/token ledger:** estimate and record budget, actual usage, retries, and the stop point; the report includes it when relevant.
- **Stronger proof stack:** explicit evidence levels, red proof, mutation/survivor reading, system seams/assumptions, fresh-judge triage, and “what a pass does not cover” — with no “verified” for sampled/bounded.
- **The skill is evaluated too:** routing, blind bakeoff, mutation eval of checks, held-out tasks, harness matrix, published metrics/limitations, and regression fixtures.

See `ROADMAP.md` for the development plan and acceptance criteria.

## What was already in v1.0.1

- Proof ledger first: claim, artifact, command/observation, result, level, limitations, freshness, status.
- Risk-based work: R0 tiny, R1 fix/feature, R2 app, R3 unattended.
- Stronger six-property/block/seam method, assumptions, tool ladder, mutation with survivor reading, red proof, and stale/broken/unproven states.
- Fresh-judge protocol with triage, re-review, model verification, budget/fallback, and honest `UNREVIEWED`.
- More scope, still risk-based: web/mobile/desktop/API/CLI/game/data, a11y, i18n, performance, security/privacy, observability, migrations/rollback, real devices, load/soak, visual regression — only as justified.
- Faster by design: fast paths, stage refs on demand, budgets, independent parallel helpers only, model routing, compact-with-preservation, ≤6-line status, safe handoff/watchdog.

## Use

1. Copy `SKILL.md` into your agent’s skill/instructions folder, or use `agents/generic-prompt.md` for a text-only agent.
2. Start with `shipproof <brief>` or call the mode your agent uses. Check the harness call form; do not assume `/`, `$`, or `@`.
3. Provide a shell/tool environment and, where relevant, browser/Playwright. A second model is optional; without one, the run is `UNREVIEWED` and says so.
4. The skill is tool-agnostic. If the original 100x CLI is installed, use its commands where they fit; otherwise use native tools and record the evidence level. Do not assume the CLI exists.

Repository:

```text
SKILL.md                 # full skill with frontmatter
DESCRIPTION.md           # independent standalone description
README.md                # overview/use/limitations
ROADMAP.md               # development plan and acceptance criteria
CHANGELOG.md             # release history
agents/generic-prompt.md # portable prompt
LICENSE                  # MIT
NOTICE.md                # attribution / original source
```

## What it does not do

- It does not prove the whole app or the owner’s intent. Formal/property checks cover the model and claims stated.
- It does not replace production review, security audit, legal review, or a human’s product judgment.
- It does not deploy to production unless the brief explicitly says so.
- It does not guarantee that a check is strong; mutation results and survivor reading are part of the claim.
- It does not promise CLI compatibility with the original 100x unless implemented.

## Proof status

**ShipProof v1.1.0 is a design synthesis, not an independent evaluation.** It has not yet been through a blind bakeoff, held-out task suite, routing tests, or mutation eval of its own checks. The “stronger/faster/more accurate” claims are design claims until those runs exist. See `ROADMAP.md` P7 and the evaluation plan.

## Version

**1.1.0** — renamed to ShipProof, added the independent description, run manifest, traceability, regression corpus, adversarial pass, human gate, impact analysis, cost ledger, and expanded strength table. v1.0.1 added the proof-status caveat; v1.0.0 was the first release.

## License

MIT. See `LICENSE`. Original 100x concepts/docs are MIT; see `NOTICE.md`.
