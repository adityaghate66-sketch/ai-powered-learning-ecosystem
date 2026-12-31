# Instructions for coding assistants

Read README.md, AI_CONTEXT.md, docs/PROGRESS.md and the relevant design documents. Inspect existing files. If instructions conflict, explain the conflict and ask for clarification.

- Plan substantial changes before editing. Stay within the requested scope.
- Preserve existing conventions and unrelated work. Ask before changing the stack or adding dependencies.
- Never include secrets or personal data in examples or commits. Do not force-push or perform destructive operations.
- Run relevant checks. Report changed files, results and anything untested.
- Propose updates to decisions and progress when the work changes them.

Project-specific checks: **none are configured yet because application code does not exist.** Until Phase 1 lands, the only checks are documentation checks: all ten files exist, internal links resolve, no template placeholders remain, and requirement/decision IDs are consistent. Once tooling is installed, replace this line with the verified lint, test, build and migration commands (for example `npm run lint`, `npm test`, `npm run build`, `npx prisma validate`). Never list a command as verified unless it was actually run successfully.

---

## 1. Project overview for agents

You are working on the **AI-Powered Personalised Learning Ecosystem**, a free and open-source web application for personalised technical-learning journeys. The project is currently in the **documentation-only stage**. The authoritative documents are:

- [README.md](README.md) — public overview and setup status.
- [AI_CONTEXT.md](AI_CONTEXT.md) — product context, scope and open questions.
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) — requirement IDs `F01`–`F27` and quality IDs `N01`–`N12`.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — proposed architecture, entities and workflows.
- [docs/TECH_STACK.md](docs/TECH_STACK.md) — approved and proposed technologies.
- [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md) — coding and process standards.
- [docs/ROADMAP.md](docs/ROADMAP.md) — phases, tasks and requirement mapping.
- [docs/DECISIONS.md](docs/DECISIONS.md) — decision IDs `D01`–`D16`.
- [docs/PROGRESS.md](docs/PROGRESS.md) — what is actually done.

If code and documentation disagree, **do not silently pick one**. Report the conflict and ask which source is authoritative, then update the stale document.

## 2. Hard technology rules

- Use **JavaScript** (ES2022+ syntax) for all application code. Do not introduce TypeScript, Python, FastAPI or MongoDB.
- Frontend: **React.js**. Backend: **Node.js + Express.js**. Database: **PostgreSQL + Prisma**. API style: **REST under `/api/v1`**.
- Authentication uses **JWT + bcrypt**. Do not replace these with another auth system without a new decision record.
- The AI layer must go through the provider-agnostic adapter described in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#ai-integration-proposed). Do not import a specific vendor SDK directly inside route/controller/service code.
- Proposed choices (Vite, Zod, Vitest, CSS Modules, deployment host) are recorded in [docs/DECISIONS.md](docs/DECISIONS.md). Treat them as pending approval until the project owner accepts them.
- Do not add a dependency merely because it is familiar. First check whether Node.js, Express or an existing dependency already solves the problem, and explain the trade-off in the relevant decision record.

## 3. Coding conventions

### 3.1 JavaScript standards

- Use `const` by default and `let` only when reassignment is required; never use `var`.
- Use async/await with `try/catch`; avoid unhandled promise chains.
- Use ES modules (`import`/`export`) consistently on both client and server unless the scaffold explicitly requires CommonJS.
- Use 2-space indentation, semicolons, single quotes in JS/JSX, and a maximum line length around 100 characters, enforced by Prettier once configured.
- Use descriptive names. Avoid abbreviations except universally understood ones (`id`, `url`, `api`, `req`, `res`).
- Keep functions small and single-purpose. Prefer pure helper functions for business rules such as roadmap selection and score calculation.
- No commented-out code in commits. Delete it; Git history preserves it.
- No `console.log` in committed server code outside a controlled logger; use the logging utility added in Phase 1. On the client, remove debug logs before committing.

### 3.2 Naming

| Kind | Convention | Example |
|---|---|---|
| Variables/functions | camelCase | `calculateQuizScore` |
| React components/files | PascalCase | `RoadmapCard.jsx` |
| React hooks | `use` prefix | `useRoadmapProgress.js` |
| Express route files | plural resource, kebab-case file | `routes/learning-paths.routes.js` |
| Service files | camelCase + `.service.js` | `roadmap.service.js` |
| Repository files | camelCase + `.repository.js` | `topic.repository.js` |
| Constants | UPPER_SNAKE_CASE | `MAX_QUIZ_ATTEMPTS` |
| Database tables/columns | Prisma model PascalCase; mapped table snake_case | `LearningPath`, `created_at` |
| API paths | plural kebab-case resources | `/api/v1/learning-paths` |

### 3.3 Folder structure expectations

Follow the planned structure in [README.md](README.md#planned-application-structure-not-yet-created):

- `client/src/api` — HTTP client and endpoint functions only.
- `client/src/components` — reusable presentational components.
- `client/src/features/<feature>` — feature-specific components, hooks and logic.
- `client/src/pages` — route-level page components.
- `client/src/context` — React context providers (auth, theme).
- `server/src/routes` — route declarations and middleware wiring only.
- `server/src/controllers` — parse request, call service, shape HTTP response.
- `server/src/services` — business logic; no `req`/`res` objects.
- `server/src/repositories` — all Prisma/database access.
- `server/src/middleware` — auth, role checks, validation, error handling, rate limiting.
- `server/src/ai` — AI adapter interface and provider implementations.
- `server/prisma` — schema, migrations and seed scripts.

Do not create parallel structures (for example a second `models/` folder alongside Prisma) without updating the architecture document.

## 4. Frontend rules (React)

- Use functional components and hooks; do not introduce class components for new code.
- Keep data fetching in feature hooks or the `api/` layer, not inside large components.
- Store server data and client UI state separately. Do not duplicate server state into global state unless there is a clear need.
- Handle all four view states for data-driven screens: **loading, empty, error and success**. Error states must offer a retry action where safe.
- Never store JWTs in a place that is logged or rendered. The token storage strategy (memory + refresh token, or httpOnly cookie) must match the accepted auth decision; until then follow `D07`.
- Validate forms on the client for usability, but treat server validation as authoritative.
- Ensure pages are keyboard-navigable, use semantic HTML, label form controls, and meet the accessibility targets in [REQUIREMENTS.md](docs/REQUIREMENTS.md#quality-requirements-non-functional).
- Do not hard-code content that should come from the API (paths, topics, quizzes). Seed/demo content belongs in the database seed files.
- Keep components focused; extract repeated UI into `components/` only after the repetition is real.

## 5. Backend rules (Express)

- Follow the layered flow: **route → controller → service → repository → Prisma**. Routes must not contain business logic; controllers must not write Prisma queries directly.
- Every endpoint must declare: HTTP method, path, authentication requirement, required role, validation schema and expected response shape.
- Use the versioned prefix `/api/v1`.
- Use the standard response envelopes documented in [ARCHITECTURE.md](docs/ARCHITECTURE.md#rest-api-conventions): `{ "data": ... }` for success and `{ "error": { "code", "message", "details" } }` for failure.
- Use the central error-handling middleware. Throw typed application errors (for example `ValidationError`, `NotFoundError`, `ForbiddenError`) instead of sending ad-hoc responses from services.
- Use async route wrappers or `next(error)` so rejected promises reach the error middleware.
- Apply rate limiting to authentication and AI endpoints.
- Do not trust client-supplied user IDs for ownership checks; derive the acting user from the verified JWT (`req.user`).
- Keep request validation schemas next to their routes or in a `validators/` module; validate body, query and params.

## 6. API development conventions

- Resource names are plural and kebab-case: `/api/v1/learning-paths`, `/api/v1/learning-paths/:id/topics`.
- Use standard methods: `GET` (read/list), `POST` (create), `PATCH` (partial update), `DELETE` (remove). Avoid RPC-style verbs in URLs except genuine actions such as `/auth/login`, `/quizzes/:id/submit` and `/ai/chat`.
- List endpoints support `page` and `pageSize` query parameters and return pagination metadata.
- Use correct status codes: `200` OK, `201` Created, `204` No Content, `400` Validation, `401` Unauthenticated, `403` Forbidden, `404` Not Found, `409` Conflict, `429` Rate Limited, `500` Unexpected.
- Breaking changes require a new API version (`/api/v2`); do not silently change response shapes consumed by the client.
- Document each endpoint in the architecture/API reference as it is implemented. Do not invent endpoints in documentation that do not exist, and do not implement endpoints that contradict the documented contract without updating it.

## 7. Database and Prisma rules

- The Prisma schema is the single source of truth for the data model.
- Every schema change is made through a Prisma migration; never edit a migration that has already been applied to a shared database.
- Use descriptive migration names (`add_quiz_attempts`, not `update1`).
- All database access goes through repositories; controllers and routes must not import `PrismaClient`.
- Enforce relationships and uniqueness in the schema, not only in application code.
- Use transactions for operations that write multiple related records (for example submitting a quiz: write the attempt, answers and any derived progress together).
- Never store plain-text passwords, raw AI keys or production database URLs in the repository.
- Seed scripts must be idempotent (`upsert`) so they can be re-run safely.
- Do not hand-edit the database to "fix" data; write a migration or a documented script.

## 8. Security requirements

- Hash passwords with bcrypt using the configured cost factor (minimum 10; 12 is preferred on modern hardware). Never store or log plain-text passwords.
- Issue short-lived signed JWTs; verify signature, expiry and issuer/audience claims on every protected request.
- Validate and sanitise all input on the server; reject unknown fields where practical.
- Use parameterised queries through Prisma; never concatenate SQL strings with user input.
- Protect against common web risks: set security headers (Helmet proposed), configure CORS to known client origins, enable rate limiting on `/auth/*` and `/ai/*`, and avoid exposing stack traces or internal errors to clients.
- Authorise every protected resource: learners may access only their own progress/attempts/chat history; administrators alone may mutate content (`F13`, `F26`).
- Keep secrets in `.env` (git-ignored) and provide `.env.example` with placeholder names only.
- Do not paste real secrets, tokens, personal emails or private data into issues, docs, tests or commit messages.
- AI prompts must not include passwords, tokens or unnecessary personal data; treat AI output as untrusted content and render it safely (no raw HTML injection).

## 9. Testing expectations

- Test the **service layer** for business rules (roadmap selection, quiz scoring, progress calculations) and **API endpoints** with Supertest for success, invalid input (`400`), unauthenticated (`401`) and forbidden (`403`) cases.
- Test React components with React Testing Library for user-visible behaviour, not implementation details.
- Every bug fix should add a regression test where feasible.
- Tests must not depend on a developer's personal database or external AI service. Use a test database, Prisma test setup/teardown, and a mocked AI adapter.
- Do not claim tests pass unless the command was run and its output observed. Record results in [docs/PROGRESS.md](docs/PROGRESS.md).
- Proposed commands (to verify in Phase 1): `npm test`, `npm run test:watch`, `npm run lint`, `npm run build`, `npx prisma migrate dev`, `npx prisma validate`.

## 10. Git and commit workflow

- Keep commits small and focused; one logical change per commit.
- Use Conventional Commits style: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `build:`, `ci:`.
  - Examples: `feat(auth): add registration endpoint`, `docs: complete requirements and architecture`, `fix(quiz): score multi-answer questions correctly`.
- Write the subject in the imperative mood ("add", not "added"); keep it under about 72 characters; add a body when the *why* is not obvious.
- Do not commit `.env`, `node_modules/`, build output, coverage folders or editor-specific files.
- Do not force-push to shared branches, rewrite published history, or run destructive Git commands without explicit user approval.
- Because this folder currently sits inside a home-directory Git repository, always use explicit path-scoped commands (for example `git add README.md AI_CONTEXT.md AGENTS.md docs/`) until a dedicated repository is initialised. Never use `git add .` from the home directory.
- Before committing, review `git status` and the staged diff to ensure unrelated files are not included.

## 11. Documentation maintenance

- When implementing a feature, update in the same change:
  - [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) only if requirement behaviour changes.
  - [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) if endpoints, entities or flows change.
  - [docs/DECISIONS.md](docs/DECISIONS.md) for any significant choice (add a new `Dxx`; never delete old entries — mark them superseded).
  - [docs/ROADMAP.md](docs/ROADMAP.md) checkboxes and [docs/PROGRESS.md](docs/PROGRESS.md) with verified evidence.
- Keep IDs stable. Never reuse a deleted `Fxx` or `Dxx` number.
- Mark proposed items as **Proposed** and implemented items as **Implemented** with evidence (commit, test or demo). Never describe planned work as finished.
- Use relative Markdown links between documents and verify they resolve.
- Keep terminology consistent with [AI_CONTEXT.md](AI_CONTEXT.md): learner, administrator, learning path, personalised roadmap, stage, topic, resource, challenge, quiz.

## 12. Rules against unnecessary dependencies and architecture changes

- Do not add frameworks, ORMs, databases, CSS frameworks, state libraries or AI SDKs without:
  1. checking whether the current stack already covers the need,
  2. listing alternatives in a new or updated decision record,
  3. receiving explicit approval from the project owner.
- Do not change the layered architecture, API versioning scheme, authentication approach or database choice without a new `Dxx` decision and owner approval.
- Do not introduce a second database, a message queue, containers orchestration or microservices unless the documented scale or a concrete problem justifies it. The MVP is a modular monolith.
- Prefer deleting code and dependencies over adding abstraction "for the future".

## 13. Definition of done for any task

A task is done only when:

1. The behaviour matches the relevant requirement ID and its acceptance criteria.
2. Input validation, authorisation and error handling are implemented where applicable.
3. Tests for success, invalid input and denied access exist where relevant and pass.
4. Lint and build checks pass.
5. Documentation, decision log, roadmap checkbox and progress entry are updated honestly.
6. No secrets, unrelated files or debug code are staged.
7. The final report lists changed files, commands run, results and anything still untested.
