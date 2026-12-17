# POLSED

**Product-Oriented Layout, Style, Experience & Design**

**Less AI slop. More design thinking.**

POLSED is an open, portable skill for AI coding agents. Its default mode does more than audit: it inspects a website, identifies and prioritises issues, implements safe improvements, verifies the result, and creates a report showing findings, To-Dos, completed fixes, blockers, and the next recommended action.

## What it does

**Inspect → Diagnose → Prioritise → Fix → Verify → Report**

It evaluates product clarity, visual identity, UX, accessibility, responsive behaviour, performance, technical SEO, and maintainability. It protects existing product functionality and distinguishes measured evidence from heuristic and subjective judgement.

## Default operating modes

- **Improve (default):** audit, plan, implement safe in-scope fixes, verify, and report.
- **Audit:** inspect and report without modifying project files.
- **Continuous:** repeat bounded improvement cycles until quality gates pass, a blocker is reached, or the configured budget is exhausted.

POLSED does not silently change payments, authentication, business logic, production infrastructure, personal data handling, or other protected areas. Such changes require explicit approval.

## Reports created per run

POLSED writes a unique timestamped directory under `polsed-reports/` containing:

1. `audit-report.md` — findings, evidence, severity, baseline and risks.
2. `implementation-plan.md` — ordered To-Dos, dependencies, acceptance criteria and instructions for the coding model.
3. `completion-report.md` — completed fixes, verification results, outstanding work and the next recommended action.
4. `findings.json` — machine-readable findings and task status.

It should never overwrite an earlier run's reports.

## Package structure

- `SKILL.md` — main instructions and execution contract
- `references/` — design, anti-slop, UX, accessibility, performance, SEO, QA and finding schema
- `workflows/` — autonomous improvement, audit, redesign, component recovery, verification and handover
- `templates/` — audit, implementation plan, completion report, design direction and JSON findings template

## Install

Copy the `polsed/` directory into the skills directory supported by your coding agent. Keep the directory name `polsed` and the entry file `SKILL.md`.

Typical project-level locations (confirm current conventions for your installed version):
- Claude Code: `.claude/skills/polsed/`
- Codex: `.agents/skills/polsed/`
- OpenCode: `.opencode/skills/polsed/`

The skill uses portable Markdown and has no mandatory runtime dependencies. Browser automation, Playwright, Lighthouse, axe-core, and other tools are optional enhancements; POLSED must disclose when they are unavailable.

## Try it

In your coding agent, ask:

> Run POLSED in Improve mode on this project. Inspect the whole website, create the audit and prioritised implementation plan, implement safe in-scope fixes, verify the result, and save all four reports in a timestamped `polsed-reports/` directory. Preserve existing functionality and ask before protected or destructive changes.

Other useful requests:
- "Run POLSED in Audit mode; do not modify files."
- "Run POLSED on the pricing page only."
- "Continue the previous POLSED run and address the remaining safe tasks."

## Contributing

See `CONTRIBUTING.md`. Contributions should improve evidence quality, practical workflows, accessibility, responsiveness, performance, or portability without imposing one aesthetic style.

## Licence

MIT. See `LICENSE`. Check all upstream sources and assets independently before incorporating any third-party material into this project.

## Version

**v0.2.0 — Autonomous Audit & Improvement.**
