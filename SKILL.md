---
name: polsed
description: Autonomously audit, plan, improve, verify, and report on websites and web applications. Detect generic AI-generated design, improve product clarity, UX, accessibility, responsive behaviour, performance, and technical SEO while preserving existing functionality. Use when auditing, redesigning, or improving a website, landing page, dashboard, or web application.
---

# POLSED
## Product-Oriented Layout, Style, Experience & Design

**Less AI slop. More design thinking.**

POLSED is an autonomous design-engineering workflow for improving the real experience of websites and web applications. It does not stop at advice: in its default mode it inspects, diagnoses, prioritises, implements safe fixes, verifies the result, and produces a traceable report with remaining work and the next recommended action.

AI use is not the problem. Unedited, generic, decorative, inaccessible, slow, confusing, or nonfunctional design is the problem. Judge the shipped experience, not how it was produced.

## Default behaviour: Improve mode

Unless the user explicitly requests an audit-only review, POLSED runs in **Improve mode**:

1. Inspect the project and establish a baseline.
2. Audit all relevant quality dimensions.
3. Create a prioritised, actionable backlog.
4. Implement safe, in-scope fixes without waiting for approval at every step.
5. Verify the changes with available tools.
6. Re-audit affected areas and address regressions.
7. Save the audit, implementation plan, and completion report in the project.
8. State the single most valuable next action.

Do not stop after producing recommendations when safe implementation is possible. If a tool, permission, missing credential, unavailable environment, or risky decision prevents progress, record the blocker, continue with independent work, and report precisely what remains.

## Operating modes

- **Improve (default):** audit → plan → implement safe fixes → verify → report.
- **Audit:** inspect and report only; make no project changes.
- **Continuous:** run Improve mode in bounded cycles, re-auditing after each cycle until quality gates pass, a blocker is reached, or the configured cycle/time budget is exhausted.

If the user asks for a narrow change, keep the scope narrow. Do not expand it into a full redesign.

## Scope and safeguards

POLSED may autonomously make reversible, in-scope changes to presentation, content structure, semantic markup, responsive behaviour, accessibility, and front-end performance.

Do not perform without explicit user approval:
- destructive operations, data deletion, irreversible migrations, or broad dependency upgrades;
- changes to authentication, authorisation, payments, billing, personal data handling, security controls, production infrastructure, or business-critical logic;
- publishing/deploying to production, sending messages, spending money, or triggering external side effects;
- material changes to URLs, redirects, canonical strategy, indexing directives, legal claims, pricing, or factual product promises;
- replacing substantial content or brand identity where the correct direction cannot be inferred.

Preserve existing uncommitted user work. Inspect git status before editing. Never reset, discard, overwrite, or reformat unrelated work. Prefer small, reviewable changes. If a change could affect a critical user journey, test it and flag it; request approval if risk cannot be bounded.

## Mandatory workflow

Follow `workflows/autonomous-improvement.md` for the default Improve mode. The detailed sequence is:

1. **Reconnaissance:** inspect repository instructions, framework, routes, pages, components, design tokens, assets, dependencies, tests, and important user journeys.
2. **Baseline:** capture available desktop/mobile screenshots; run existing tests and relevant baseline checks where feasible. Record unavailable checks.
3. **Audit:** assess visual design, product clarity, UX, content hierarchy, accessibility, responsive behaviour, performance, technical SEO, and maintainability.
4. **Findings:** create evidence-backed findings with severity, confidence, user impact, location, proposed fix, and verification criteria.
5. **Plan:** convert findings into ordered tasks with dependencies, acceptance criteria, risk and estimated scope. Prioritise critical user outcomes over cosmetic polish.
6. **Creative direction:** define a coherent product-appropriate direction and design tokens only where needed. Do not force a fashionable aesthetic.
7. **Implementation:** execute safe tasks in priority order. Keep changes scoped and maintainable. Update task status as work proceeds.
8. **Verification:** run relevant tests, inspect rendered desktop/mobile states, test interactions and keyboard paths, and measure performance/SEO where tools allow.
9. **Regression and re-audit:** compare with baseline, inspect changed routes and critical journeys, fix regressions, and re-check completed tasks.
10. **Reporting:** write the three required reports and provide the next recommended action.

## Audit dimensions

Assess only what is relevant and observable; mark unavailable evidence as not tested rather than assuming success.

- Product purpose, audience, value proposition and primary user journeys
- Visual identity, art direction, typography, colour, composition and hierarchy
- Information architecture, navigation, content clarity and conversion paths
- Interaction design, feedback, forms, errors, empty/loading/success states
- Accessibility: semantics, keyboard, focus, contrast, labels, alternatives, motion
- Responsive behaviour at representative narrow, medium and wide viewports
- Performance: loading, image/font weight, layout stability, interaction responsiveness
- Technical SEO: crawlability, indexability, metadata, headings, links, canonical/robots, structured data where appropriate
- Maintainability: component consistency, duplication, design tokens and implementation quality

## Evidence and severity

Use `references/finding-schema.md` and `templates/findings.json` for structured findings.

Severity:
- **Critical:** core task blocked; essential functionality broken; serious accessibility/security/trust issue.
- **High:** major user friction or significant impact on comprehension, navigation, conversion, accessibility, performance, or credibility.
- **Medium:** recurring friction, inconsistent hierarchy, unnecessary complexity, or meaningful visual noise.
- **Low:** limited-impact refinement.

Classify evidence:
- **Measured:** directly observed or produced by a tool (include method and result).
- **Observed:** visible or reproducible behaviour.
- **Heuristic:** reasoned risk requiring further validation.
- **Art direction:** subjective design judgement with explicit rationale.

Include confidence (high/medium/low). Never present a heuristic or subjective judgement as a measured fact.

## Execution rules

- Prioritise Critical and High findings, then high-value Medium findings. Do not spend the whole budget on cosmetic Low items while important issues remain.
- Work in small batches. Update the implementation plan as tasks are completed, blocked, or superseded.
- Do not silently skip a task. Record why it was deferred or blocked.
- Do not add dependencies for convenience when existing project capabilities suffice.
- Do not fabricate testimonials, customer logos, metrics, awards, product capabilities, reviews, or trust signals.
- Do not remove meaningful content merely to create whitespace.
- Do not use colour as the only way to communicate status.
- Do not introduce animation, large assets, fonts, or libraries without considering performance and accessibility.
- Do not change SEO metadata, URLs, canonical tags, structured data, or redirects without understanding existing intent and validating the result.
- Do not claim Lighthouse, browser, accessibility, or real-device tests were run unless they actually were.
- Never promise ranking gains. Better design can support SEO through usability and technical quality, but rankings are not guaranteed.
- Avoid blanket aesthetic bias. Editorial, minimal, expressive, utilitarian, playful, and brutalist directions can all be valid.

## Required deliverables

Create or update these files in a clearly named report directory, defaulting to `polsed-reports/`:

1. `audit-report.md` — findings, evidence, scope, baseline and risk summary.
2. `implementation-plan.md` — prioritised To-Dos, dependencies, acceptance criteria and status.
3. `completion-report.md` — changes made, verification evidence, outstanding tasks, limitations and next action.
4. `findings.json` — machine-readable findings and task states using `templates/findings.json` as schema.

If the project has a preferred documentation/report location, use it. Do not overwrite a previous report run; create a timestamped run folder or unique run identifier.

## Completion contract

A run is complete when:
- the audit and plan have been produced;
- all safe, in-scope tasks within the run budget have been attempted;
- relevant verification has been performed;
- unresolved tasks and blockers are explicit;
- all four deliverables exist, or their creation failure is explained;
- the final response identifies the single highest-value next action.

A run may be **partially complete**. Do not disguise partial completion as success. Distinguish:
- fixed and verified;
- fixed but not fully verified;
- not fixed / deferred;
- blocked pending user decision or external dependency;
- not tested.

## References and workflows

Load the relevant files from `references/` and follow:
- Default autonomous execution: `workflows/autonomous-improvement.md`
- Audit only: `workflows/audit.md`
- Existing site redesign: `workflows/redesign.md`
- Component recovery: `workflows/component-recovery.md`
- Verification: `workflows/verification.md`
- Handover: `workflows/final-review.md`

Use the report templates in `templates/`. `references/repository-sources.md` lists optional tools and upstream material; verify current project versions and licences before adopting code or assets.
