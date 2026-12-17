# Audit-only workflow

Use only when the user explicitly requests Audit mode.

1. Inspect project instructions, routes, components, design system, and critical journeys.
2. Capture available baseline screenshots and run safe existing checks.
3. Assess relevant POLSED audit dimensions.
4. Record evidence-backed findings using `references/finding-schema.md`.
5. Create a prioritised implementation plan, but do not modify product files.
6. Write `audit-report.md`, `implementation-plan.md`, and `findings.json` in a unique timestamped `polsed-reports/` run directory.
7. In the final response, state that no project changes were made and identify the single highest-value next action.
