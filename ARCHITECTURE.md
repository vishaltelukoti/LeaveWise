# LeaveWise — Architecture

## Scope and boundaries

A React/TypeScript single-page client communicates with a Python/FastAPI service. The service reads validated organization calendar JSON and computes plans; it is authoritative for working-day and optimization rules. The browser stores preferences only. There is no MVP authentication, database, LLM-based optimizer or server-side preference persistence.

## Components

- **Frontend:** Vite, React, TypeScript, Tailwind CSS and shadcn/ui components; Lucide icons; date-fns for calendar operations; Zustand for shared state and versioned localStorage persistence; React Hook Form and Zod for input validation. Keep API access, date-only helpers, state and presentation separate. Treat ISO dates as calendar values, not UTC timestamps.
- **Backend:** FastAPI with Pydantic request/response and calendar schemas, Uvicorn, and Python `datetime`, `calendar` and `itertools`. Separate calendar loading/validation, policy evaluation, optimization, explanation and API adapters. Organization data and policy settings live outside code.
- **Optimization:** enumerate feasible floater combinations (at most 924 for choosing six of twelve before locks); for each, use exact dynamic programming or equivalent exact constraint optimization over eligible paid-leave dates and budget. Evaluate the documented strategy score and deterministic tie-breakers. Include locked selections, fixed holidays, working Saturdays and configurable policy rules. Avoid a greedy approximation unless separately labeled and explicitly approved. The algorithm must handle year boundaries according to a documented boundary policy and must report infeasibility rather than invent a result.
- **Explanations:** derive facts from the evaluated plan. For excluded choices, compare feasible alternatives under the same constraints where applicable, describing ties or constraint effects accurately. Explain an included date's marginal contribution in context; a selection may have zero marginal benefit when interactions or a required quota apply.
- **Export:** generate standards-compliant all-day calendar events from the current plan, with exclusive end dates. Include only user-selected or recommended events clearly identified in the export UI.

## Proposed data and API contracts

Calendar JSON includes schema version, organization identifier and display name, year, verification status/source, fixed holidays and floater holidays (stable IDs, names and ISO dates), maximum floater count, and configurable policy assumptions. Validate dates against the calendar year, unique IDs and duplicate/overlapping dates with explicit semantics. Do not populate unknown 2027 dates with guesses.

Proposed endpoints: `GET /api/calendars` and `GET /api/calendars/{organization}/{year}` for available validated metadata; `POST /api/plans` for policy, budget, strategy, selection and locks; and optionally `POST /api/plans/compare` for what-if comparisons. Final contracts should be versioned and documented with OpenAPI. Responses include calendar version, assumptions, selected/excluded floaters and explanations, paid dates, vacation intervals, score, utilization and feasibility diagnostics. Define exact request semantics before implementation.

## Configuration and operations

Validate calendar configuration at load time and reject malformed or unsupported rules; unverified data must be labeled and must not masquerade as verified. Configuration cannot silently change the meaning of prior results: return a calendar version or content fingerprint. Handle localStorage corruption, schema migration and stale calendars safely. Configure CORS for known deployment origins. Avoid logging personal plan inputs unnecessarily. Docker images and GitHub Actions should build and test both services; Azure deployment configuration belongs to a later phase and must not contain secrets.

## Quality strategy

Test policy logic with table-driven boundary cases; compare the optimizer against exhaustive independent oracles on small calendars; test API validation and deterministic responses; use Vitest for client logic and components and Playwright for critical end-to-end journeys, persistence and export. Verify performance on the complete 2027 calendar once verified data exists. Document limits and errors; do not claim an exact optimum if resource limits prevent completing the search.
