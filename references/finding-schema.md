# Finding and Task Schema

Use this schema for consistent, actionable reporting. `templates/findings.json` is the canonical machine-readable example.

## Finding fields
- `id`: stable identifier such as `POL-001`.
- `title`, `description`
- `severity`: `critical | high | medium | low`
- `evidence_type`: `measured | observed | heuristic | art_direction`
- `confidence`: `high | medium | low`
- `location`: route, component, file, selector or viewport.
- `evidence`: concise observation, metric, tool output or reproduction steps.
- `impact`: user or product consequence.
- `recommendation`: proposed correction.
- `acceptance_criteria`: objectively checkable completion conditions.
- `verification_method`: how the fix will be checked.
- `status`: `open | in_progress | fixed_verified | fixed_unverified | blocked | deferred | not_applicable`.
- `task_id`: linked implementation task, if applicable.
- `dependencies`, `risk`.

## Task fields
- `id`: `TASK-001` style identifier.
- `title`, `finding_ids`
- `priority`: `P0 | P1 | P2 | P3`
- `status`: `ready | in_progress | done | blocked | deferred | not_applicable`
- `target`: affected routes/files/components.
- `action`: concrete implementation instruction for the coding model.
- `preserve`: behaviour or constraints that must not change.
- `acceptance_criteria`
- `verification`
- `dependencies`
- `blocker_or_reason`.

## Status meanings
- `fixed_verified`: implemented and acceptance criteria passed with recorded evidence.
- `fixed_unverified`: implementation made but verification unavailable or incomplete.
- `blocked`: cannot proceed without external dependency or user decision.
- `deferred`: intentionally left for a later run; explain why.
- `not_applicable`: finding was invalidated or does not apply; explain why.

Never mark a task done merely because code was edited. Completion requires the relevant verification to pass.
