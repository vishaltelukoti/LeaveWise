# LeaveWise — Business Rules

## Status and data

All policy assumptions below are configurable and **pending Cognine verification**. The initial organization is Cognine, year 2027, with eight fixed holidays, twelve available floater holidays and a maximum of six selectable floaters. Actual dates and names have not been provided and must not be invented. The exact selection requirement (up to six versus mandatory six) requires confirmation; the MVP recommends six where eligible and feasible, with unused slots explained otherwise.

## Working days

- Under two years of experience: the first and third Saturdays of each calendar month are working; the second, fourth and fifth are non-working by default; Sundays are non-working.
- Two or more years: Saturdays and Sundays are non-working. Experience category remains constant for the year.
- Fixed holidays override working-day policies. A non-selected floater date remains a normal working day unless already non-working or a fixed holiday. A floater on an existing non-working day has no incremental day-off benefit.
- A paid leave can be combined with a selected floater; a working Saturday taken as paid leave costs one day. Paid leave on an otherwise working unselected floater date is allowed when the configurable company policy permits it. No sandwich leave policy is assumed.
- A date cannot consume paid leave if it is already non-working, a fixed holiday or a selected floater. Each distinct leave date is counted once. Overlapping holiday records remain distinguishable but cannot create extra days off.

## Selection and feasibility

At most six distinct floater holidays may be selected, including locked choices. A lock is a hard constraint; invalid IDs, too many locks or conflicting inputs produce an actionable validation error. A non-working floater may be locked for personal importance but has zero incremental day-off benefit; surface this explicitly. When feasible, fill the target of six even if a selected choice adds no incremental day off; configurable eligibility and mandatory-selection rules may change after policy verification. Never silently discard a lock.

## Optimization and explanations

A vacation is a maximal consecutive run of non-working dates after fixed holidays, chosen floaters and paid leave are applied. Count calendar days inclusively and paid leave only on eligible working dates. Initially evaluate within the selected calendar year; do not assume adjacent-year holidays or claim a break extends outside it. Label intervals touching a year boundary as potentially truncated.

Each strategy must publish its score, qualifying-break threshold and ordered tie-breakers before implementation. Proposed defaults, subject to product validation: longest vacation first; number of qualifying breaks first; or total days in qualifying breaks first. A qualifying break initially means at least three consecutive days off. Next maximize total days in qualifying breaks, then minimize paid leave used, then use chronological order of selected floater dates and paid dates as a stable final tie-break; remove duplicated score components for a given strategy. Count distinct vacation intervals, and do not double-count days. These rules govern comparisons as well as recommendations.

Explain included floaters by comparing the plan with the date removed while holding the other choices fixed; distinguish individual marginal effect from interactions. For an excluded floater, compare the best feasible plan that includes it against the recommended plan using the same objective and constraints, or state why such a plan is infeasible. Ties and zero-impact choices must be described honestly. Required quota and locks may force choices that provide no extra days.

## Pending company verification

Confirm calendar dates, names and overlaps; selection quota and eligibility on non-working days; whether fixed/floater overlap is allowed; working Saturday rules and experience classification; paid leave on unselected floater dates; combining leave types; absence of sandwich rules; year-boundary handling; and default scoring and qualifying-break threshold. Configuration must identify the active assumptions and their verification state.

