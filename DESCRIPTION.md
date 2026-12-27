# ShipProof — independent description

## One line

**ShipProof is a model-agnostic skill for coding agents that turns a brief into a finished result and a proof artifact — not a promise.**

## Short paragraph

ShipProof helps an agent decide what the job actually is, build only the riskiest/most important part first, use the result the way the owner will, test the one thing that must not break, get a fresh judge where possible, and report exactly what was measured, inferred, or left unknown. It is designed for developers and teams using Claude Code, Cursor, Codex, OpenCode, Pi, Gemini CLI, GitHub Copilot, or any agent that can read a `SKILL.md` and run tools/commands.

## Full description

Most coding-agent failures are not “the model cannot write code.” They are:

- the agent stops at a plausible demo instead of a finished result;
- its claims outrun its evidence;
- it cannot tell a small copy fix from a money/permission/state-machine change;
- it grades its own work with the same blind spots that caused the problem;
- it loses context, state, or the owner’s intent when a thread ends;
- and it cannot prove that a check is strong, because the check has never failed on a real defect.

ShipProof is a workflow and proof discipline for that gap. It is not a code generator and not a guarantee of correctness. It is a repeatable way to move from a brief to a **verified-in-scope** result with a report a human can audit.

### What it does

1. **Sizes the job by risk.** R0 tiny, R1 fix/feature, R2 app/full, R3 unattended. A wording change does not run the whole pipeline; a money/permission/state-machine change does.
2. **Writes a testable brief.** The owner’s words, the moment, the non-goals, the one thing that must not break, the riskiest unknown, and the asks with the proof each claim needs.
3. **Builds the main path first.** The riskiest slice, then the full version; extras behind seams with cut hints or into the next asks.
4. **Uses the result.** Runs it, exercises the flow, checks the screens/responses/commands the way a user would.
5. **Proves the one thing that must not break.** A check that has been shown to fail on a planted defect, then passes; counts with totals, not “looks good”.
6. **Keeps a proof ledger.** Claims, artifacts, commands, observations, levels (`exhaustive`/`bounded`/`sampled`/`manual`), limitations, freshness, and status (`holds/stale/broken/unproven/unchecked/waived`).
7. **States logic as checkable properties.** Six property kinds: state, transitions, preconditions, postconditions, invariants, liveness. Blocks/seams and system models where the logic is large; assumptions and bounds are explicit.
8. **Measures mutation strength.** Plant single-edit defects, see which the check catches, read every survivor, and distinguish a real gap from an equivalent edit. A check that has never failed is `unproven`.
9. **Gets a fresh judge.** Ideally a different vendor/model, given the brief without the builder’s opinions. Findings are triaged accept/reject/defer with evidence; fixes are re-checked; a clean round or a stop condition ends the review. If no independent judge is available, the run is honestly `UNREVIEWED` or self-judged.
10. **Handles context and handoff.** `STATE.md`, decisions, boundaries, a fresh-session resume path, and a watchdog only with an owner-chosen end and permission. A tick is not authority.
11. **Expands quality by risk.** Accessibility, i18n, performance, security/privacy, observability, migrations/rollback, real devices, load/soak, visual regression — only where the job justifies them.
12. **Evaluates the skill itself.** Routing tests, blind bakeoffs, mutation evals of the skill’s own checks, held-out tasks, harness/install checks, and published limitations.

### How it works

- **Stage 0 — Open:** read/classify, assign risk, read profile/rules, write the brief, set a budget, send a short pre-flight.
- **Pipeline:** Core → Build → Depth (optional) → Polish → Must-not-break → Review → Ship (preview only) → Finish. Fast paths for R0/R1; full pipeline for R2/R3.
- **Proof:** evidence ledger; six properties or waivers; blocks/seams/assumptions; mutation/red proof; fresh judge; final matrix/checks; report/registry.
- **Finish:** a run is done only when the main path works, the one-thing check passes with a red proof, logic claims have levels/statuses, a judge reviewed it or the run is honestly unreviewed, asks are closed with evidence, and the report/next asks are written.

### What makes it different

- **Proof-first, not vibe-first:** “done” is a claim with evidence, level, and limits.
- **Risk-based scope:** no full pipeline for a typo; no skipping the must-not-break check for a money/permission rule.
- **Tool-agnostic:** no single vendor CLI/model required. Use native tools, or a 100x-compatible CLI if present. Record the evidence level.
- **Honest levels:** no “verified” for `sampled`/`bounded`; no “strong” without mutation counts and survivor reading; no green from a check that never failed.
- **Separate builder and judge:** a fresh reviewer, ideally another vendor/model, with a brief that contains no builder opinions.
- **The skill is evaluated:** baking the skill against itself is part of the workflow, not an afterthought.

### What it is not

- It does not prove the whole app, the owner’s intent, or properties nobody wrote down.
- It does not replace production review, security audit, legal review, or human product judgment.
- It does not deploy to production unless the brief explicitly says so.
- It does not guarantee that a check is strong; mutation results and survivor reading are part of the claim.
- It does not promise CLI compatibility with the original 100x unless implemented.

### Proof status

**ShipProof v1.1.0 is a design synthesis, not an independent evaluation.** It has not yet been through a blind bakeoff, held-out task suite, routing tests, or a mutation eval of its own checks. The “stronger/faster/more accurate” claims are design claims until those runs exist. See `ROADMAP.md` P5 for the evaluation plan and acceptance criteria.

### Attribution

ShipProof is an independent synthesis inspired by the workflow ideas and documentation in `DeadInternetStudios/100x-engineer-skill` (MIT). It is not affiliated with or endorsed by that project, and it does not include the original CLI. See `NOTICE.md`.
