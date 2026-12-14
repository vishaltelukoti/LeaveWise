# LeaveWise — Product Requirements

## Product

**Plan smarter. Take longer breaks. Spend fewer leaves.** LeaveWise helps Cognine employees plan 2027 time off by choosing up to six of twelve available floater holidays and identifying useful paid-leave opportunities. The calendar must be supplied and verified before recommendations are presented as real results: the currently known counts are eight fixed holidays and twelve floater holidays, not their dates or names.

## Users and scope

An employee selects an experience category and paid-leave budget, reviews and locks important festivals, compares strategies and explores their calendar. The MVP has no authentication or database; organization calendars are JSON and employee preferences remain in the browser. Experience category is constant for the selected year.

## Functional requirements

- Load and validate a versioned organization calendar containing the year, fixed holidays, available floater holidays, selection limit and policy configuration. Clearly report missing, invalid or unverified data.
- Offer the two experience categories and a non-negative, configurable paid-leave budget. Calculate working days from the selected policy, with fixed holidays overriding it.
- Recommend the best feasible floater selection under the chosen strategy, respecting the configured limit and user locks. Show the selected count and unused slots. Recommend six when six eligible selections exist and constraints permit; clearly explain infeasible locks or insufficient eligible dates.
- Explain each included and excluded floater using its actual marginal effect and relevant constraints; identify non-working or overlapping dates and avoid claiming benefit where none exists.
- Recommend paid leaves and present vacation periods, dates, consecutive days off, floater and paid leave consumption, and the reason each period is useful. Never exceed the budget or count the same day twice.
- Support documented, deterministic strategies, including maximizing the longest break, maximizing qualifying long weekends, and maximizing total days in qualifying breaks. Show strategy definitions and tie-breaking rules. Compare outcomes without implying that one objective is universally best.
- Let users manually select and lock floaters, change inputs and run what-if comparisons. Validate constraints and visibly distinguish locked choices from recommendations.
- Provide an interactive annual calendar and accessible list view distinguishing working days, weekends, fixed holidays, available and selected floaters, paid leave and recommended breaks. Provide responsive desktop and mobile layouts.
- Show utilization statistics derived from the same computed plan. Export the chosen plan as an interoperable calendar file with date-only, all-day events. Persist preferences locally with a versioned schema and sensible recovery from invalid or stale data.
- Identify policy assumptions as pending verification and surface the calendar's verification status. Do not present fabricated holiday data or optimization results as production facts.

## Non-functional requirements

Correctness and reproducibility take priority over speed: optimization is deterministic, exact for the stated objective and constraints, and independent of a language model. The API validates inputs and returns actionable errors. Date-only values use ISO `YYYY-MM-DD` and must not shift with timezone or daylight saving. UI controls support keyboard operation, visible focus, meaningful labels and non-color-only status indicators. Aim for WCAG 2.2 AA. Provide responsive layouts, reasonable loading feedback, maintainable modular code, automated tests, structured error handling and no secrets in source. Use compatible stable dependency versions and reproducible builds. No personal preferences are sent to an external service except as necessary for a user-initiated calculation; do not retain them server-side in the MVP.

## Acceptance criteria

1. With a verified calendar and valid inputs, results obey all working-day, holiday, selection, lock and budget constraints; calculations are repeatable and match independently checked small cases.
2. Every available floater has an explanation; invalid locks and unavailable or unverified calendars are communicated without fabricated recommendations.
3. A user can compare strategies, change and persist preferences, inspect vacation dates and export the current plan; reload restores valid preferences.
4. Calendar dates and exported all-day events remain correct across timezones. Keyboard and mobile flows support the core planning journey.
5. Unit, API and end-to-end tests cover critical rules and journeys; linting, type checks and production builds pass in CI.

## Open decisions

Cognine must verify holiday dates and names, working policies, assumption switches, the selection requirement, objective priorities and qualifying-break thresholds before production use. See BUSINESS_RULES.md.
