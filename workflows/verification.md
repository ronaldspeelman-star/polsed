# Verification workflow

Verify the rendered product, not just the source code.

## Checks
- Build, lint, type checks and relevant automated tests.
- Representative routes at narrow, medium and wide viewports.
- No horizontal overflow, clipped content, or broken hierarchy.
- Keyboard navigation, visible focus, semantic controls and accessible names.
- Forms: labels, validation, errors, loading, success and disabled states.
- Images/fonts: appropriate sizing, formats, loading and layout stability.
- SEO basics: titles, descriptions, headings, links, indexability and canonical/robots intent.
- Critical user journeys, using safe test data and never completing real transactions.

## Evidence
Record exact command/tool, environment, route, viewport, result, and evidence location. Label each check `passed`, `failed`, `not tested`, or `not applicable`. A build passing does not prove visual quality; a screenshot does not prove keyboard accessibility.

Compare with baseline and check for regressions. Update findings to `fixed_verified` only when acceptance criteria have evidence; otherwise use `fixed_unverified`.
