# 100x Pro — finish the job, then prove it

A model-agnostic skill for coding agents that turns a brief into a finished result and a **proof artifact**, not a promise. It sizes the job, builds only what the job needs, uses it, tests the one thing that must not break, gets a fresh judge where possible, and reports exactly what was measured, inferred, or left unknown.

It is an independent, improved synthesis of the workflow in [`DeadInternetStudios/100x-engineer-skill`](https://github.com/DeadInternetStudios/100x-engineer-skill) (MIT). It is not affiliated with or endorsed by that project. This repository contains the skill layer; it is not a drop-in replacement for the original 100x CLI.

## What is new

- **Proof ledger first:** every claim has an artifact, command/observation, result, level (`exhaustive`/`bounded`/`sampled`/`manual`), limitations, freshness, and status.
- **Risk-based work:** R0 tiny, R1 fix/feature, R2 app, R3 unattended. A typo does not run the full pipeline; a money/permission/state-machine change does.
- **Stronger formal/property method:** six properties, blocks/seams, assumptions, a tool ladder, mutation with survivor reading, red proof, stale/broken/unproven states, and explicit “what a pass does not cover”.
- **Better judge protocol:** fresh judge, ideally another vendor/model, brief without builder opinions, triage accept/reject/defer, re-review, model verification, budget/fallback, honest `UNREVIEWED`.
- **More scope, still risk-based:** web/mobile/desktop/API/CLI/game/data, accessibility, i18n, performance, security/privacy, observability, migrations/rollback, real devices, load/soak, visual regression — only as justified.
- **Faster by design:** fast paths, stage references on demand, budgets, independent parallel helpers only, model routing, compact-with-preservation, ≤6-line status, safe handoff/watchdog.
- **The skill is evaluated too:** bakeoff, routing eval, mutation eval of checks, held-out real tasks, harness matrix, published metrics and limitations.

## Use

1. Copy `SKILL.md` into your agent’s skill/instructions folder, or use `agents/generic-prompt.md` for a text-only agent.
2. Start with `100x-pro <brief>` or call the mode your agent uses. Check the harness call form; do not assume `/`, `$`, or `@`.
3. Provide a shell/tool environment and, where relevant, browser/Playwright. A second model is optional; without one, the run is `UNREVIEWED` and says so.
4. The skill is tool-agnostic. If the original 100x CLI is installed, use its commands where they fit; otherwise use native tools and record the evidence level. Do not assume the CLI exists.

Repository:

```text
SKILL.md                 # full skill with frontmatter
README.md                # overview/use/limitations
ROADMAP.md               # development plan and acceptance criteria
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

v1.0.1 is a design synthesis, not an independent evaluation. It has not yet been through a blind bakeoff, held-out task suite, routing tests, or mutation eval of its own checks. The “stronger/faster/more accurate” claims are design claims until those runs exist. See `ROADMAP.md` P5.

## Version

1.0.1 — design synthesis with an explicit proof-status caveat. v1.0.0 was the first independent Pro release; v1.0.1 adds the proof-status statement and keeps the same scope.

## License

MIT. See `LICENSE`. Original 100x concepts/docs are MIT; see `NOTICE.md`.
