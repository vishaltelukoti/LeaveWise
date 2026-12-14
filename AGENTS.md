# Agent Instructions — LeaveWise

## Project context

LeaveWise is a production-quality smart leave planner for Cognine's 2027 calendar. Its primary goal is to recommend six of twelve floater holidays and explain every inclusion and exclusion; secondary paid-leave recommendations extend breaks. Eight fixed holidays are expected, but actual dates and names are not yet verified. Read PRD.md, ARCHITECTURE.md, BUSINESS_RULES.md and DEVELOPMENT_PLAN.md before changing relevant behavior. Company policy assumptions are configurable and pending verification.

## Workflow

Inspect the existing project before each numbered phase. Briefly explain the approach, implement only the requested scope, write appropriate tests alongside features, run relevant tests, linting and builds, fix failures, summarize changes and give manual verification steps. Preserve working functionality and wait for the next phase. Do not create fake production holiday data or optimization results. Clearly label synthetic test fixtures.

## Engineering conventions

- Use React, strict TypeScript, Vite, Tailwind, shadcn/ui, Lucide, date-fns, Zustand, React Hook Form and Zod for the frontend; Python, FastAPI, Pydantic and Uvicorn for the backend. Use stable mutually compatible dependency versions.
- Separate domain rules and optimization from API and UI. Keep organization calendars and configurable rules in validated JSON rather than hardcoding Cognine logic. No MVP database or authentication.
- Represent date-only values as ISO `YYYY-MM-DD`; avoid timezone conversion and test month, leap-year and year boundaries. Fixed holidays override working policies; apply the documented Saturday, floater and paid-leave rules.
- Use exact, deterministic optimization with documented objective and tie-breaks; never use an LLM to perform mathematical optimization. Do not report a result as optimal without completing the exact calculation. Surface infeasibility, assumptions and unverified data.
- Validate external inputs and persisted preferences. Keep browser preferences in versioned localStorage, recover safely from corrupt or stale data, and avoid server-side retention in the MVP. Never expose secrets in source or logs.
- Prefer small cohesive modules, explicit types and accessible, responsive UI. Avoid unnecessary dependencies and speculative abstractions. Test domain rules and optimizer against independent examples; use Pytest, Vitest and Playwright where appropriate.
- Keep documentation and API contracts aligned with implemented behavior. Ask for clarification when business data or policy cannot be inferred; do not invent it.
