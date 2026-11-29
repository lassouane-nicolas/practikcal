# PractiKcal — Agent Instructions

Version 1.0 — proposed for the agentic workflow adopted on 2026-11-29.

## Project and scope

- PractiKcal is a mobile-first nutrition tracking web application built for the French DWWM professional certification (Développeur web et web mobile).
- The MVP covers authentication, nutrition goals, food search and personal foods, a daily food journal, personal recipes, saved meals, and daily nutrition summaries.
- Build only the approved task from the Notion backlog. Do not introduce AI features, personalized nutrition advice, body metrics, weekly/monthly analytics, or optional features without approval.
- Notion contains the product requirements, design references, sprint cards and technical decisions. Use the actual repository to verify implementation. If requirements, documentation and code disagree, report the discrepancy and ask before making a structural decision.
- Prioritize understandable, maintainable code that the developer can explain and defend during the DWWM assessment. Avoid unnecessary abstractions and speculative refactoring.

## Language and code conventions

- Write source code identifiers, filenames, database identifiers, code comments, JSDoc, test descriptions and technical commit messages in English.
- Preserve the existing French user-facing language and terminology, including labels, validation feedback and nutrition-related wording. Do not translate UI copy into English.
- Write Notion project documentation and DWWM deliverables in French; communicate plans, findings and technical explanations to the developer in French unless requested otherwise.
- Follow existing formatting, linting, naming, module and directory conventions. Use clear, descriptive names and consistent domain vocabulary.
- Prefer simple functions, cohesive modules and explicit responsibilities. Reuse existing helpers and components rather than introducing duplicates.
- Comments should explain non-obvious intent, constraints or business rules, not restate the code. Remove obsolete comments when changing behavior.
- Do not introduce TypeScript, a new framework, a new ORM, a UI kit, a state management library or another dependency without explicit approval.

## Architecture

- Frontend: React, Vite, Tailwind CSS, React Router; reuse the current component system and semantic theme tokens.
- Backend: Node.js, Express, PostgreSQL through `pg` (no ORM). Preserve the existing route/service/data-access separation and centralized error handling where present.
- Database: PostgreSQL with versioned SQL migrations, constraints and parameterized queries. Docker Compose supports local development.
- Authentication: server-side sessions using `express-session` and `connect-pg-simple`; password hashing with Argon2id. Preserve the existing authentication middleware and session flow.
- Nutrition sources: local Ciqual data, Open Food Facts (OFF), and user-owned foods. Keep source normalization and external API access on the backend.
- Inspect actual files, package scripts, routes, migration order and payloads before changing anything. Do not assume a proposed endpoint or data model already exists.

## Agentic workflow

1. Audit (read-only): identify the active branch, working tree, existing implementation, dependencies, relevant requirements, uncertainties and affected files. Propose a plan and acceptance checks. Do not edit files in this phase.
2. Wait for explicit approval of the implementation plan. An approved task prompt authorizes only the described scope.
3. Implement small, coherent batches. Keep frontend and backend work separate whenever possible. Stabilize API contracts before parallel implementation.
4. Review: inspect the diff, run relevant checks and report issues. A review-only request does not authorize fixes or source changes.
5. Human validation: provide evidence and a concise explanation of the implementation. The developer approves corrections, commits, merges and release actions.

- Before working, run `git status --short` and `git branch --show-current`; inspect relevant existing instructions and the README. Never overwrite unrelated or uncommitted changes. If the branch or scope is unclear, stop and ask.
- Do not mark a Notion task complete, update external documentation or modify these instruction files unless explicitly requested.
- Parallel work is allowed only for independent batches with disjoint file ownership and stable interfaces. Use separate branches/worktrees when appropriate and approved; never let agents overwrite each other's work. Coordinate shared routes, migrations, configuration and components sequentially.
- Do not silently expand scope to fix unrelated issues. Report them separately. Do not bypass tool permissions or request unrestricted access to finish a task.

## Backend, security and database

- Authenticate protected requests and derive identity exclusively from the authenticated server session (`req.session.userId`); never trust a client-supplied user ID.
- Check ownership of every user-specific resource and referenced personal food, recipe, saved meal or journal entry. Scope reads and mutations by owner. Prevent cross-account access and information disclosure.
- Validate input on the server even when the frontend validates it. Reject invalid identifiers, quantities, units, meal types, dates and nutrition values. Use consistent HTTP status codes and error shapes from the actual API.
- Use parameterized SQL with `pg`; never interpolate untrusted values into queries. Allowlist dynamic identifiers where required. Release pooled clients reliably.
- Use a transaction and the same PostgreSQL client for related multi-row writes; roll back the entire operation on failure.
- Preserve database integrity with appropriate foreign keys, uniqueness, CHECK constraints and indexes. Keep migrations additive and compatible with existing data; never rewrite applied migrations or reset a database to resolve a migration issue.
- Preserve existing session cookie, CORS and credential settings. Use authenticated frontend requests with `credentials: 'include'` where required. Do not weaken authentication, authorization, CSRF protections or validation to make a test pass.
- Never expose credentials, session tokens, passwords, private user data or `.env` values in logs, responses, diffs or commits. Use placeholder values in environment examples. Use only synthetic test data.
- No destructive commands, migrations against development/production databases, production access, live deployment or Docker volume deletion without specific human approval and a safe plan. Test database rules below apply even when a command seems harmless.

## Nutrition domain invariants

- The backend is the source of truth for nutrition calculations. Client-side calculations are previews, never authoritative persisted values.
- Track energy in kcal, protein, carbohydrates, fat and fiber in grams. Do not add intermediate rounding; round for presentation only.
- Missing nutrition values are `NULL`/`null`, not zero. Preserve a genuine zero. Qualify incomplete aggregates per nutrient; never present a partial total as certain. Confirm the aggregation policy before implementing it if still unresolved.
- Food nutrition is expressed per 100 units of its reference unit (g or ml). Convert portions only through a valid, positive equivalence belonging to that food. Do not assume grams and milliliters are interchangeable.
- Quantity must be finite and strictly positive; known nutrient values must be finite and non-negative. Validate modes against the actual schema. Sprint 2 uses `REFERENCE` and `PORTION`; extend them only under an approved migration/contract.
- Personal foods (`USER`) belong to a user; shared `CIQUAL` and `OFF` foods do not. Persist an OFF result through the existing synchronization flow before referencing its internal ID. Do not rely on live external calls for historical journal entries.
- A recipe contains at least one valid food ingredient, a name, positive servings and an optional positive final prepared weight. Calculate total nutrition from ingredients, then consumed portions (including fractions) or grams if final weight is known. Never infer final cooked weight from raw ingredient quantities.
- A saved meal is a reusable named model with at least one food or recipe and valid quantities. Changing its composition for one consumption must not modify the saved model. Creating or editing any reusable model must not create journal entries implicitly.
- A journal entry belongs to a user, a civil date (`YYYY-MM-DD`) and exactly one meal category: `BREAKFAST`, `LUNCH`, `DINNER`, `SNACK`. Preserve date semantics; avoid accidental UTC shifts.
- Persist historical labels, nutrition and quantity/conversion snapshots as required by the approved schema (DT-009). Read historical totals from those snapshots, not current food/recipe/meal data. Never erase history when a reusable model changes or is removed. If deletion or correction semantics conflict with foreign keys or snapshots, stop and obtain an explicit decision before proceeding.
- For composite journal entries, aggregate each consumption once; never count a parent total and its child items twice. Preserve the distinction between an empty journal (zero consumption) and unknown nutrition.
- Nutrition goals are date-effective (DT-006): select the most recent version with `effective_from <= requested_date`; a change on the same day updates that day's version. Earlier dates and recorded consumptions remain unchanged.
- Macro targets use 4 kcal/g for protein and carbohydrates, 9 kcal/g for fat; fiber is tracked separately. Do not replace recorded energy with a macro-derived total. Keep signed differences and progress above 100%; handle zero or missing targets without division by zero.

## Frontend and accessibility

- Follow the approved Figma mockups and wireframes, mobile-first layouts, current navigation and component conventions. If references are unavailable, state that rather than inventing a redesign.
- Reuse shared UI components, CSS variables and semantic tokens. Maintain light/dark theme behavior and responsive layouts. Avoid hardcoded theme-dependent colors where tokens exist.
- Keep components focused; use existing data fetching, state and form patterns. Do not introduce redundant state or duplicate nutrition business logic.
- Handle loading, empty, error and success states; preserve input after failed requests. Prevent duplicate submissions. Show confirmation only after confirmed server success and refresh affected data after mutation.
- Use semantic HTML, accessible names, associated labels, keyboard navigation, visible focus, sufficient contrast and text equivalents for charts. Color alone must not convey status.
- Keep nutrition progress and feedback factual and non-judgmental; avoid moral labels, alarmist colors used as the sole signal, or personalized medical advice. Make units and missing values explicit.

## Testing and verification

- Use existing Vitest and Supertest setup (DT-007). Check `package.json` and the real scripts before execution; do not install new testing tools without approval.
- Backend integration tests use only the dedicated `practikcal_test` PostgreSQL database and test configuration (`.env.test`). Verify the effective target server/database and environment before any test, migration, reset, truncate or fixture operation. If the target cannot be proven isolated, stop. Never run these operations against `practikcal` or production.
- Preserve `fileParallelism: false`; run one database-backed suite at a time even across worktrees or agent sessions. Parallelize writing independent test files, not executing suites against the shared database.
- Use `request.agent(app)` for authenticated flows where applicable, deterministic fixtures, existing cleanup order and migrations. Mock OFF/external services; do not depend on live APIs for automated tests.
- Cover success, validation, unauthorized/forbidden access, separate user sessions, database integrity, rollback, null vs zero, numeric precision, snapshot preservation and relevant regression cases.
- Backend suite: from `backend/`, after verifying configuration, `npm test -- --run` (confirm the actual script). For frontend, run existing build, lint and test scripts as applicable. Never claim a check passed if not executed; report baseline failures separately.
- Verify browser behavior, mobile/desktop, keyboard and themes when tools permit; otherwise provide a manual checklist. Do not weaken tests, skip failures or modify production behavior merely to obtain a green suite.

## Git and delivery

- Keep `main` stable. Use one dedicated branch per coherent card from the latest validated `main`, or continue the existing approved branch. No permanent `develop` branch.
- Branch names in English: `feature/...`, `fix/...`, `docs/...`, `refactor/...` (follow existing convention for technical tasks).
- Conventional Commits-inspired messages in English: `feat: add recipe calculation`, `fix: preserve journal snapshots`, `test: cover daily aggregation`, `docs: update API contract`. Other existing types: `refactor`, `chore`, `style`.
- Keep changes small and logically scoped. Propose commit boundaries and messages, but do not stage, commit, push, merge, tag, delete branches or deploy without explicit approval. Never force-push, discard changes, reset hard or rewrite history without specific authorization.
- Before completion, review the actual diff and check all acceptance criteria. Report failed and unexecuted checks, remaining blockers and any changed API or schema contract.

## Required handoff

Report in French, concisely:

1. Scope completed, files changed and key behavior.
2. Technical choices, trade-offs and any deviations from the approved plan.
3. Commands run and actual results; checks not run and why.
4. Remaining risks, manual verification and acceptance criteria status.
5. What the developer should understand and be able to explain to the DWWM jury (relevant CP1–CP8 skills); documentation updates or technical decisions needed.
6. Suggested English commit message(s). Await human approval before Git integration.

Do not claim completion based solely on generated code. The goal is a verified, maintainable feature that the developer understands.
