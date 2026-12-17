# Component recovery workflow

1. Inspect the component, its callers, variants, states, styles, and tests.
2. Identify the user task and the component's actual role.
3. Record the specific anti-pattern or usability issue with evidence.
4. Check whether a shared design token or primitive is the root cause.
5. Implement the smallest maintainable correction.
6. Preserve props, events, accessibility semantics, responsive behaviour, and business logic unless an intentional change is approved.
7. Test all relevant variants and states.
8. Update the task and finding status, and include the result in the current POLSED report run.
