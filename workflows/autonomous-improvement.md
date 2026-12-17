# Autonomous Improvement Workflow

This is the default POLSED execution path. The model should carry the work through, not merely recommend it.

## A. Start safely
1. Read project-level agent instructions, README, package/build scripts, and relevant architecture notes.
2. Inspect `git status`, current branch, and recent context. Preserve all user changes.
3. Identify the app entry points, routes, key pages, shared components, styles/tokens, assets, and test commands.
4. Identify critical journeys (for example sign-up, search, checkout, booking, dashboard actions). Do not exercise production transactions.
5. Record scope, assumptions, available tools, and constraints.

## B. Baseline
1. Run existing tests or checks when safe and practical.
2. Launch the local app if possible; capture representative desktop and mobile views.
3. Record baseline issues and relevant metrics. Do not fabricate screenshots or metrics.
4. If browser tooling is unavailable, state that source inspection is not equivalent to visual verification.

## C. Audit and findings
Inspect relevant pages and states across the audit dimensions in `SKILL.md`.
For every finding, capture: stable ID; title and description; severity and evidence class; confidence; page/component/file location; observed evidence or reproduction steps; user/product impact; proposed correction; verification/acceptance criteria; dependencies and risk.
Avoid duplicate findings. Group repeated symptoms under a shared root cause when appropriate.

## D. Build the execution plan
1. Sort by severity, user impact, confidence, and dependency.
2. Separate implementation tasks from decisions requiring the user.
3. Each task must identify target files/components when known, exact change, protected behaviour, acceptance criteria, dependencies, and verification method.
4. Mark tasks `ready`, `blocked`, `deferred`, or `not-applicable`.
5. Do not ask the user to approve routine reversible front-end improvements. Ask only when the safeguard policy requires a decision.

## E. Implement in bounded batches
1. Start with Critical/High findings.
2. Implement one coherent batch at a time.
3. Keep diffs focused; reuse existing patterns when sound.
4. Update plan status to `in-progress`, then `done`, `blocked`, or `deferred`.
5. Run relevant checks after each batch when practical.
6. If a task reveals wider scope or risk, stop that task, document the blocker, and continue independent safe tasks.
7. Do not introduce unrequested product features as a way to make a design look complete.

## F. Verify and re-audit
1. Run targeted tests, lint, type checks, build, and/or accessibility/performance tooling available in the repository.
2. Inspect actual rendered pages at narrow, medium and wide sizes where browser access exists.
3. Test keyboard navigation, focus visibility, form labels/errors, and important interactive states.
4. Check critical user journeys without completing real purchases, sending real messages, or mutating production data.
5. Compare against baseline. Verify every completed task against its acceptance criteria.
6. Re-audit affected areas for regressions and newly introduced issues.
7. Record exact commands, outcomes, screenshots/URLs or evidence references where available.
8. If tests cannot run, explain why and label the result `not tested`.

## G. Stop conditions
Stop implementation and report when remaining work requires a protected change or user decision; the environment or required dependency is unavailable; further work risks damaging unrelated or uncommitted changes; the run budget is exhausted; or all in-scope quality gates pass.

Do not continue indefinitely. In Continuous mode, use an explicit cycle/time budget and state it in the report.

## H. Deliver
Create a unique run directory under `polsed-reports/`, for example `polsed-reports/2026-12-17T1328Z/`.
Write:
- `audit-report.md`
- `implementation-plan.md`
- `completion-report.md`
- `findings.json`

The final response should summarise the outcome, link or name the report files, identify blockers, and state exactly one highest-value next action.
