# LeaveWise — Development Plan

Each phase begins with repository inspection and a brief approach, implements only the requested scope, includes appropriate tests, and ends with verification instructions and a summary. Dates and policy details require Cognine confirmation before production use.

1. **Foundation and contracts:** initialize frontend and backend, quality tooling, CI and typed API/calendar schemas; document setup. Acceptance: clean builds, checks and validated example fixtures clearly marked synthetic.
2. **Calendar and policy engine:** load versioned JSON, validate calendars and calculate working days for both experience categories and overrides. Acceptance: boundary, overlap and policy-switch tests pass; unknown production holidays are not fabricated.
3. **Exact optimizer:** implement feasible selections, locks, budgets, strategies and deterministic scoring. Acceptance: independently verified small exhaustive cases, infeasible input handling, and repeatable results.
4. **Explanations and planning API:** expose computed plans, excluded/included reasoning and utilization. Acceptance: API contract tests verify explanations and all counts against plan dates.
5. **Planning interface:** implement employee inputs, annual calendar, accessible list and recommendation views. Acceptance: responsive, keyboard-usable end-to-end journey with truthful loading and error states.
6. **Personalization and comparison:** manual choices, locking, what-if comparisons and versioned browser persistence. Acceptance: constraints and stale/corrupt preferences are handled without losing correctness.
7. **Export and polish:** all-day calendar export, accessibility, responsive refinement and performance. Acceptance: exported dates round-trip across timezones; core accessibility and mobile journeys pass.
8. **Release readiness:** Docker, GitHub Actions and Azure deployment configuration, security review and operational documentation. Acceptance: automated checks and deployable builds pass; verified company data and policy sign-off are prerequisites for production recommendations.

Phase boundaries and ordering may be refined in future numbered prompts. Synthetic test data must remain clearly identified and separate from production calendars.
