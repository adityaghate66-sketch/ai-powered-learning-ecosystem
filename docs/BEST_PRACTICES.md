# Engineering practices

This document records the working standards for the AI-Powered Personalised Learning Ecosystem. It expands the project template's core rules into concrete, student-realistic practices. These practices apply to human contributors and AI coding agents alike; [AGENTS.md](../AGENTS.md) contains the enforceable agent-facing version.

## Core template rules (retained)

- **Naming and modules:** use explicit, domain-based names. Example: roadmap selection lives in `server/src/services/roadmap-rules.service.js` and its unit tests in `roadmap-rules.service.test.js`; the React screen is `client/src/features/roadmaps/RoadmapDetailPage.jsx`. Avoid generic names such as `utils2.js`, `data.js` or `NewComponent.jsx`.
- **Validate input and permissions on the server.** Client validation is for feedback only. Keep credentials outside Git in `.env` (git-ignored), with names documented in `.env.example`.
- **Interface states:** every data-driven screen must define loading, empty, error and success states, and error states must offer retry where the operation is safe to repeat.
- **Test three angles where relevant:** for each requirement, test success, invalid input and denied access.
- **Review before commit:** inspect the staged diff and understand any AI-generated code before committing it.

---

## 1. JavaScript coding conventions

- Target modern JavaScript (ES2022+) with ES modules. Do not mix `require()` and `import` in the same module system.
- Use `const` by default; use `let` only for values that are reassigned; never use `var`.
- Prefer `async/await` over nested callbacks. Every async route must forward errors to the error middleware (wrapper or `next(err)`).
- Use strict equality (`===`/`!==`) except when an explicit type coercion is intended and commented.
- Keep functions small and focused on one level of abstraction. Business rules (scoring, matching, streaks) must be pure functions where possible so they are easy to test.
- Avoid mutation of function inputs; build and return new objects/arrays.
- Use early returns to reduce nesting.
- Do not leave `console.log`, commented-out code, `debugger` statements or unused variables in committed code.
- Use Prettier for formatting and ESLint for code-quality rules once Phase 1 tooling is installed. Proposed style: 2 spaces, semicolons, single quotes, trailing commas where valid in ES5, 100-character line width.
- Use JSDoc comments for non-obvious service functions and complex rule inputs/outputs; do not add comments that merely restate the code.

Example of the intended service style (illustrative, not application code):

```js
// Pure rule: skipped topics are excluded from the completion denominator.
export function calculateRoadmapProgress(topics) {
  const countable = topics.filter((topic) => topic.status !== 'skipped');
  if (countable.length === 0) return { percentage: 0, completed: 0, total: 0 };
  const completed = countable.filter((topic) => topic.status === 'completed').length;
  return {
    completed,
    total: countable.length,
    percentage: Math.round((completed / countable.length) * 100),
  };
}
```

## 2. Naming and folder conventions

| Item | Convention | Example |
|---|---|---|
| Variables, functions | camelCase | `getNextIncompleteTopic` |
| Boolean variables | `is`/`has`/`can` prefix | `isPublished`, `hasAttemptsLeft` |
| Constants | UPPER_SNAKE_CASE | `DEFAULT_PAGE_SIZE` |
| React components | PascalCase `.jsx` | `QuizQuestionCard.jsx` |
| Hooks | `use` prefix | `useQuizAttempt.js` |
| Feature folders | kebab-case or domain name | `features/quiz/` |
| Express routers | `<resource>.routes.js` | `learning-paths.routes.js` |
| Controllers | `<resource>.controller.js` | `quiz.controller.js` |
| Services | `<domain>.service.js` | `quiz.service.js` |
| Pure rule modules | `<domain>-rules.js` | `roadmap-rules.js` |
| Repositories | `<aggregate>.repository.js` | `quiz.repository.js` |
| Validation schemas | `<resource>.schema.js` | `quiz.schema.js` |
| Tests | `<name>.test.js` | `quiz-scoring.test.js` |
| API resources | plural kebab-case | `/api/v1/learning-paths` |
| Database models | PascalCase singular | `QuizAttempt` |
| Database columns/tables | Prisma mapping to snake_case | `submitted_at`, `quiz_attempts` |

Folder boundaries are defined in [ARCHITECTURE.md](ARCHITECTURE.md#important-modules) and [AGENTS.md](../AGENTS.md#33-folder-structure-expectations). Do not create parallel `models/`, `helpers/` or `common/` dumping grounds; place code in the layer and feature it belongs to.

## 3. React component practices

- Use functional components and hooks; no class components for new code.
- One component per file for non-trivial components; keep files focused.
- Separate **data components/hooks** from **presentational components**:
  - `useRoadmap(id)` handles fetching and state.
  - `RoadmapList` renders data passed via props.
- Keep server state in feature hooks or a small context; do not copy API data into multiple independent `useState` copies that can drift.
- Use controlled forms with explicit validation; disable submit while a request is pending to prevent duplicate submissions.
- Always render four states:
  - **Loading:** skeletons or spinners; disable repeated actions.
  - **Empty:** explain why the list is empty and what to do next (for example "No quizzes yet — complete onboarding").
  - **Error:** show a readable message and a retry button for safe GET requests; never show raw stack traces.
  - **Success:** render data and keep actions accessible.
- Use semantic HTML (`header`, `nav`, `main`, `section`, `form`, `label`, `button`) and one `h1` per page.
- All images need `alt` text; icon-only buttons need `aria-label`; interactive elements must be keyboard reachable and show focus styles.
- Do not use `dangerouslySetInnerHTML` for AI or user content. Render Markdown through a sanitising renderer if rich text is ever required.
- Keep components under a few hundred lines; extract subcomponents and hooks when they grow.
- Avoid premature global state libraries. React context plus feature hooks are sufficient for the MVP; adding Redux/Zustand requires a decision record.

## 4. Express backend conventions

- Strict layering: **routes → controllers → services → repositories → Prisma**.
  - Routes wire middleware and call controllers.
  - Controllers translate HTTP and call services.
  - Services own rules and transactions and are HTTP-agnostic.
  - Repositories own Prisma access.
- Use an async handler wrapper so rejected promises reach the error middleware:

```js
export const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);
```

- Use a central error handler and typed errors (`AppError`, `ValidationError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError`). Operational errors carry safe messages; unexpected errors log details server-side and return a generic `500` response.
- Never send the Prisma error object, stack trace or SQL to the client.
- Keep request handling fast: do not perform AI calls, heavy loops or external requests without timeouts.
- Set security middleware in `app.js`: JSON body size limit, CORS allow-list, Helmet headers, request logging, and rate limiters on `/api/v1/auth` and `/api/v1/ai`.
- Use environment configuration through one `config/index.js` module that validates required variables at startup and fails fast with a clear message.
- Do not use `req.query` values directly in Prisma without parsing and validating types (numbers, enums, booleans).

## 5. API validation

- Validate **all** inputs on the server: body, query and route parameters. Zod is the proposed schema library (`D12`); if it is not approved, use express-validator and keep the same guarantees.
- Validation rules:
  - Emails are normalised (trim/lowercase) and format-checked.
  - Passwords are 8–128 characters and not compared against a hard-coded "strong password" list beyond basic rules.
  - Enums (`role`, `status`, `difficulty`, `type`) are restricted to documented values.
  - Pagination `page >= 1`, `pageSize` between 1 and 100 with a documented default (20).
  - UUIDs/cuids and numeric IDs are validated before database lookup.
  - Unknown fields are stripped or rejected consistently (choose one in Phase 1 and document it).
- Return validation errors in the standard error envelope with field-level `details`.
- Client-side validation may mirror these rules for instant feedback but must never be the only check.

## 6. Error handling and resilience

- Use correct HTTP status codes consistently (see [AGENTS.md](../AGENTS.md#6-api-development-conventions)).
- Distinguish:
  - **Operational errors** (invalid input, missing resource, wrong password, AI timeout) — safe messages, correct status.
  - **Programmer errors** (undefined variable, broken invariant) — log with request id, return generic `500`.
- External calls (AI provider) must have a timeout, bounded retries for idempotent calls only, and a typed `ProviderUnavailableError`.
- Database transactions must roll back automatically; do not catch and swallow transaction errors.
- The frontend must handle network failure, timeout, `401` (session expiry → login), `403` (no permission message), `404` (not found view), `409` (conflict, for example duplicate email) and `429` (rate limit with wait guidance).
- Log errors with context (request id, route, user id when available) but never passwords, tokens, full AI prompts containing personal data, or connection strings.

## 7. Authentication and authorisation practices

- JWT access tokens are short-lived (proposed 15–60 minutes). Claims contain only `sub`, `role`, `iat`, `exp`; never put passwords or sensitive profile data in the token.
- Verify signature, expiry and algorithm; reject `none` algorithms.
- Refresh tokens (if accepted in `D07`) are opaque random values, stored only as hashes, rotated on use and revocable on logout.
- Authorisation is enforced server-side for every protected route:
  - `authenticate` middleware verifies the token.
  - `requireRole('admin')` guards admin routes.
  - Ownership checks inside services compare `req.user.id` with the resource owner.
- Do not rely on hiding UI buttons for security; the API must reject unauthorised calls.
- Rate-limit login and registration; consider account/IP throttling and generic error messages to avoid account enumeration.
- On the client, attach the token through the API client only; do not log it. Token storage strategy follows the accepted outcome of `D07`.

## 8. Password security

- Hash with bcrypt cost factor 10 minimum; prefer 12 on modern hardware. Re-evaluate if login latency becomes a problem.
- Never store or log plain-text passwords, including in seed files. Seed administrators must use a password supplied by environment variable or a documented first-run flow, not a committed real password.
- Enforce minimum length (8) and maximum length (128, to prevent bcrypt length issues and denial of service).
- Use constant-time comparison via bcrypt's built-in compare.
- Password reset via email is deferred until an email provider exists; do not build an insecure "security question" reset.

## 9. Environment variables and secrets

- All environment-specific values come from `server/.env` (and `client/.env*` for `VITE_`-prefixed public values).
- Commit `.env.example` with **names and placeholder values only**, for example:

```text
NODE_ENV=development
PORT=4000
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/learning_ecosystem
JWT_ACCESS_SECRET=replace-with-a-long-random-development-secret
JWT_ACCESS_TTL=30m
AI_PROVIDER=disabled
AI_API_KEY=
AI_BASE_URL=
```

- Generate development secrets locally; never reuse production secrets in examples.
- The client may only expose variables intentionally prefixed for the browser (`VITE_*`); never put database URLs or AI secret keys in client variables.
- Rotate any secret accidentally committed; removing it in a later commit is not enough because Git history retains it.
- Production secrets are set in the host's environment/dashboard, never in the repository.

## 10. Database and Prisma practices

- Edit `schema.prisma`, then create and commit a migration; do not change the database manually.
- Migration names describe the change (`add_quiz_attempts`, `add_project_recommendations`).
- Keep migrations small and reversible where possible; avoid destructive renames without a data-migration plan.
- Use Prisma transactions for multi-table writes (quiz submission, roadmap regeneration with history).
- Define uniqueness and foreign keys in the schema; do not rely on application checks alone.
- Prefer `upsert` in seed scripts so `prisma db seed` is idempotent.
- Seed data must be realistic but clearly fictional; no real personal data.
- Add indexes for foreign keys and frequently filtered columns (`userId`, `slug`, `status`, `createdAt`).
- Avoid N+1 queries: use Prisma `include`/`select` or batched queries for list screens.
- Do not expose Prisma models directly as API responses if they contain internal fields; map to response DTOs/view models in controllers or serialisers.
- Back up hosted databases before risky migrations; for local development, document how to reset and re-seed.

## 11. Security practices

- Apply the OWASP Top 10 mindset:
  - **Broken access control:** ownership and role checks on every route; tests for `401`/`403`.
  - **Injection:** Prisma parameterisation; no raw SQL string concatenation; validate query parameters.
  - **XSS:** React escaping by default; no unsafe HTML rendering; sanitise if Markdown is added.
  - **Security misconfiguration:** Helmet, CORS allow-list, restricted body size, no stack traces in responses, secure cookies if used.
  - **Authentication failures:** bcrypt, JWT verification, rate limiting, generic login errors.
  - **Sensitive data exposure:** HTTPS in production, secrets in environment variables, minimal logging.
- Add `npm audit` (or the package manager's equivalent) to the Phase 1 checks; do not blindly auto-fix major versions without testing.
- Validate external URLs for resources/projects (must be `http`/`https`); render external links with `target="_blank" rel="noopener noreferrer"`.
- Treat AI output as untrusted data: validate structured output, escape rendered text, and never execute instructions embedded in AI responses.
- Keep dependencies updated in controlled steps; review changelogs for major upgrades.

## 12. Testing standards

### What to test

1. **Pure business rules first:** roadmap template matching, progress percentage, streak calculation, quiz scoring, gap classification. These are fast and do not need a database.
2. **Service integration tests:** with a test database (or transactional rollback) for enrollment, quiz submission and progress idempotency.
3. **API tests with Supertest:** for each endpoint group cover:
   - success (`200`/`201`),
   - validation failure (`400`),
   - unauthenticated (`401`),
   - forbidden/cross-user (`403`/`404`),
   - not found (`404`) and conflict (`409`) where relevant.
4. **React component/hook tests:** render with realistic props, simulate user events, assert visible behaviour and accessible roles; mock the API layer.
5. **AI adapter tests:** use a mocked provider returning success, timeout and malformed payloads; never call a real paid API in automated tests.

### Test rules

- Test behaviour, not implementation details.
- One logical assertion focus per test; use descriptive names (`returns 409 when email already exists`).
- Tests must be independent and repeatable; each test run sets up and tears down its data.
- Do not depend on wall-clock dates in streak tests; inject a clock/date function.
- Keep test fixtures small and readable; use factories for users, paths and quizzes.
- Proposed commands (verify and record in Phase 1): `npm test`, `npm run test:coverage`, `npm run lint`, `npm run build`, `npx prisma validate`.
- Coverage is a guide, not a target to game. Critical paths (auth, quiz transaction, progress ownership) must be covered even if the overall percentage is modest. No coverage numbers are claimed before tests exist.

## 13. Git commit conventions

- Use **Conventional Commits**:

```text
<type>(<optional scope>): <imperative summary>

<optional body explaining why>

<optional footer: requirement/decision refs>
```

- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `style`, `chore`, `build`, `ci`, `perf`.
- Examples:
  - `docs: complete requirements, architecture and roadmap`
  - `feat(auth): add registration and login endpoints (F01, F02)`
  - `test(quiz): cover scoring and cross-user attempt access (F16, F17)`
  - `fix(progress): make topic completion idempotent (F12)`
- Keep commits focused; do not mix formatting-only changes with feature logic.
- Reference requirement IDs (`F12`) and decision IDs (`D07`) in commit bodies where useful.
- Do not commit `.env`, `node_modules/`, `dist/`, `coverage/`, editor folders or OS files (`.DS_Store`).
- Because the project folder is inside a home-directory Git repository on this machine, use explicit path-scoped staging until a dedicated repository is initialised. Never `git add .` from the home directory.
- Do not force-push, rewrite shared history or delete branches without explicit approval.

## 14. Documentation practices

- Documentation changes are part of "done": update [REQUIREMENTS.md](REQUIREMENTS.md), [ARCHITECTURE.md](ARCHITECTURE.md), [DECISIONS.md](DECISIONS.md), [ROADMAP.md](ROADMAP.md) and [PROGRESS.md](PROGRESS.md) as described in [AGENTS.md](../AGENTS.md#11-documentation-maintenance).
- Keep IDs stable and unique; never reuse an `Fxx` or `Dxx`.
- Distinguish **planned**, **in progress** and **implemented** work with evidence (commit hash, test result or demo description).
- Use relative links between Markdown files; after editing, verify links and headings still exist.
- Prefer tables and diagrams where they clarify structure; keep prose concise and specific to this project.
- Do not leave template prompts, unfinished-task markers, placeholder project names, or unrelated example content in any document.
- When a decision changes, add a new decision entry or mark the old one `superseded` with a link; do not erase history.

## 15. Code review checklist (student-friendly)

Before asking for review or merging:

- [ ] Does the change satisfy the referenced requirement and its acceptance criteria?
- [ ] Are validation, authentication and authorisation correct on the server?
- [ ] Are success, loading, empty and error states handled in the UI?
- [ ] Are database writes transactional where multiple tables change?
- [ ] Are secrets and personal data excluded from code, logs and commits?
- [ ] Are tests added/updated for success, invalid input and denied access?
- [ ] Do lint, tests and build pass locally?
- [ ] Are docs, roadmap checkboxes and progress updated honestly?
- [ ] Is the diff free of unrelated formatting churn and debug code?
- [ ] Would a new contributor understand the change from the code and docs?

## Verification

**Current state (31 December 2026):** no lint, test or build commands exist because no application code or `package.json` has been created. The only verification performed for this documentation package is:

1. All ten required Markdown files exist at the required paths.
2. Internal relative links point to existing files and headings where anchors are used.
3. No original template placeholder text or unrelated example-project content remains.
4. Requirement IDs (`F01`–`F27`), quality IDs (`N01`–`N12`) and decision IDs (`D01`–`D16`) are consistent across documents.
5. The technology names match the mandated stack in every file.

Once Phase 1 tooling is configured, record the **actual** commands and their results here, for example:

```text
npm run lint      # result recorded after first run
npm test          # result recorded after first run
npm run build     # result recorded after first run
npx prisma validate
```

Do not fill these in with assumed output. Verification evidence belongs in [PROGRESS.md](PROGRESS.md) with dates and commit references.
