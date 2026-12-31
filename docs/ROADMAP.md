# Roadmap

This roadmap divides the project into the eight phases specified for the assignment. It preserves the template's three concerns — **foundation**, **first release** and **later versions** — while expanding them into trackable tasks.

**Status legend:**

- `[x]` completed and verified (evidence in [PROGRESS.md](PROGRESS.md)).
- `[~]` in progress.
- `[ ]` planned, not started.

> **Current overall status:** Phase 0/planning documentation is complete. No application code exists, so every engineering task is unchecked. Requirement IDs (`Fxx`) refer to [REQUIREMENTS.md](REQUIREMENTS.md); decision IDs (`Dxx`) refer to [DECISIONS.md](DECISIONS.md).

## Phase summary

| Phase | Name | Status | Main requirement IDs | Key dependencies |
|---|---|---|---|---|
| 1 | Project foundation and setup | Documentation done; engineering not started | — (enables all; N07–N12) | Owner decisions on open questions |
| 2 | Authentication and user management | Planned | F01–F04, F26 | Phase 1 |
| 3 | Learning paths and resource management | Planned | F09–F13, F26 | Phase 1; admin role from Phase 2 |
| 4 | Personalised roadmap functionality | Planned | F05–F08 | Phases 2 and 3 |
| 5 | Coding practice and assessments | Planned | F14–F17 | Phase 3 |
| 6 | AI learning assistant | Planned | F18–F21 | Phases 4–5; decision D08 |
| 7 | Progress tracking and analytics | Planned | F22–F25 | Phases 4–5 |
| 8 | Testing, deployment and improvements | Planned | F27; N01–N12 | All previous phases |

---

## Phase 1: Project foundation and setup

**Objective:** Establish a clean, runnable and documented repository with the client/server skeleton, database schema, tooling and a health check, so every later phase builds on a verified base.

**Requirement references:** Enables all functional requirements; supports `N07` (maintainability), `N09` (portability), `N11` (observability), `N12` (data integrity).

**Dependencies:** Project owner confirms open questions in [PROGRESS.md](PROGRESS.md#known-blockers-and-issues) (repository strategy, proposed tooling approvals in `D02`, `D03`, `D12`–`D14`).

### Planning and documentation (completed in this phase)

- [x] Agree on users, requirements and release boundaries — [REQUIREMENTS.md](REQUIREMENTS.md).
- [x] Review data design and technology trade-offs — [ARCHITECTURE.md](ARCHITECTURE.md), [TECH_STACK.md](TECH_STACK.md), [DECISIONS.md](DECISIONS.md).
- [x] Complete all ten Markdown files (README, AI_CONTEXT, AGENTS and seven docs).
- [ ] Commit the ten Markdown files and verify the commit. **Not done:** the project folder is inside a home-directory Git repository with unrelated changes; the owner must choose a dedicated repository or path-scoped staging first.

### Engineering setup (planned)

- [ ] Create the planned monorepo layout (`client/`, `server/`, `docs/`) per `D02`.
- [ ] Initialise the React app with Vite and verify the development server and production build (`D03`).
- [ ] Initialise the Express app with `app.js`/`server.js`, JSON body parsing, CORS allow-list and a `/api/v1/health` endpoint.
- [ ] Add ESLint and Prettier configuration for both apps; verify lint and format commands.
- [ ] Add `.gitignore` (`node_modules`, `.env`, `dist`, coverage, OS files) and `.env.example`.
- [ ] Add environment configuration module with fail-fast validation.
- [ ] Initialise Prisma with PostgreSQL; create the initial schema for core entities (User, RoadmapTemplate, Stage, Topic, Resource, progress tables, Quiz/Question/Option/Attempt/Answer, Challenge) per [ARCHITECTURE.md](ARCHITECTURE.md#data-model).
- [ ] Create and verify the first migration; document local database setup.
- [ ] Add an idempotent seed script with one complete example path (proposed: JavaScript fundamentals), stages, topics, resources and one quiz.
- [ ] Add a minimal logger and request-id middleware (`N11`).
- [ ] Add a basic CI workflow (proposed GitHub Actions: install, lint, test, build) — only if the repository is hosted on GitHub (`D16`).
- [ ] Verify a fresh-machine setup walkthrough and record actual commands/results in [PROGRESS.md](PROGRESS.md).

**Definition of done for Phase 1:** `npm run dev` starts both apps; `/api/v1/health` returns 200; `prisma migrate deploy` and seed succeed against a local PostgreSQL; lint/build pass; a new contributor can follow the README.

---

## Phase 2: Authentication and user management

**Objective:** Provide secure accounts, sessions and learner profiles, and establish the role model used by admin features.

**Requirement references:** `F01`, `F02`, `F03`, `F04`, `F26`; security `N03`, privacy `N04`.

**Dependencies:** Phase 1 (Express skeleton, Prisma User/RefreshToken tables, env config).

### Tasks

- [ ] Implement registration with email/password validation, bcrypt hashing and duplicate-email handling (`F01`).
- [ ] Implement login with generic error messages, JWT issuance and rate limiting (`F02`).
- [ ] Implement `authenticate` and `requireRole` middleware; attach `req.user` (`F26`).
- [ ] Implement logout and the chosen refresh-token strategy from `D07` (or document the accepted simpler MVP strategy).
- [ ] Implement `GET /auth/me` and `PATCH /users/me` for profile and learning preferences (`F03`).
- [ ] Implement change password with current-password verification (`F04`).
- [ ] Build React login, register and profile pages with loading/error/success states and token handling.
- [ ] Add an auth context and protected-route guard on the client.
- [ ] Add tests: registration success/duplicate/invalid input; login success/wrong password; protected route without token (`401`); learner accessing admin route (`403`); profile ownership.
- [ ] Add auth-related security checks: rate limits, security headers, no secret leakage in responses/logs.

**Definition of done:** A learner can register, log in, refresh/remain authenticated, edit their profile and change password; unauthenticated and cross-role access are rejected by the API and covered by tests.

---

## Phase 3: Learning paths and resource management

**Objective:** Deliver the structured content catalogue and the administrator's ability to maintain it, backed by seeded curriculum data.

**Requirement references:** `F09`, `F10`, `F11`, `F13`, `F26`; content integrity `N12`.

**Dependencies:** Phase 1 schema/seed; Phase 2 roles for admin endpoints.

### Tasks

- [ ] Build public read APIs: list/search paths with pagination and filters (`F09`).
- [ ] Build path detail API with ordered stages, topics, prerequisites and resource counts (`F10`).
- [ ] Build topic-resource listing with type/provider/free labels (`F11`).
- [ ] Build admin CRUD APIs for paths, stages, topics and resources with validation and archive behaviour (`F13`).
- [ ] Enforce slug uniqueness, ordering rules, prerequisite cycle rejection and safe archive (no hard delete of referenced content).
- [ ] Extend the seed script with the full JavaScript fundamentals path and at least one additional starter path if time permits.
- [ ] Build React catalogue page, path detail page, topic/resource list and shared content components.
- [ ] Build a minimal admin content UI (list, create/edit forms, archive action) (`F13`).
- [ ] Add tests for catalogue filtering/pagination, unpublished content visibility, admin authorisation (`403` for learners), validation and archive rules.

**Definition of done:** A visitor can browse and open a complete seeded path with ordered topics and real curated resource links; an admin can create/edit/archive content through the UI and API; learner tokens cannot mutate content.

---

## Phase 4: Personalised roadmap functionality

**Objective:** Turn the catalogue into a personalised, trackable learning journey using a transparent rule engine (no AI dependency).

**Requirement references:** `F05`, `F06`, `F07`, `F08`, `F12`; progress integrity `N12`.

**Dependencies:** Phase 2 (authenticated learner), Phase 3 (published templates and topics).

### Tasks

- [ ] Build the onboarding questionnaire UI and `POST /onboarding` persistence (`F05`).
- [ ] Implement the deterministic roadmap matching/scoring rules module with unit tests (`F06`).
- [ ] Implement roadmap generation with duplicate-enrollment protection and no-match fallback (`F06`).
- [ ] Implement `GET /roadmaps/me` with stages, topics, progress and next-topic calculation (`F08`).
- [ ] Implement customisation: target date, skip/restore topic, regenerate with history retained (`F07`).
- [ ] Implement resource and topic completion endpoints with idempotent upserts and activity-event creation (`F12`).
- [ ] Build the roadmap page, stage/topic accordion, progress bar, skip/restore and "continue learning" navigation.
- [ ] Add tests for matching rules, progress percentage (including skipped-topic rule), idempotent completion, cross-user access and regeneration history.

**Definition of done:** A new learner completes onboarding, receives a matching roadmap, studies resources, marks progress, skips a topic and sees correct progress; refreshing the page preserves state; duplicate clicks do not create duplicate records.

---

## Phase 5: Coding practice and assessments

**Objective:** Add the practice-and-quiz loop so learners can test understanding and track coding practice without building an in-browser judge.

**Requirement references:** `F14`, `F15`, `F16`, `F17`.

**Dependencies:** Phase 3 (topics to attach quizzes/challenges to); Phase 4 progress model for mastery updates.

### Tasks

- [ ] Build challenge catalogue API with topic/difficulty/search filters and learner status (`F14`).
- [ ] Build challenge detail API and progress endpoint (`attempted`/`solved`/notes) (`F15`).
- [ ] Seed a starter set of DSA/JavaScript challenges with statements, hints and external practice URLs.
- [ ] Build challenge list/detail pages with honest "external practice" labelling.
- [ ] Build quiz retrieval API that excludes correct answers (`F16`).
- [ ] Implement quiz submission in a single transaction: attempt, answers, scoring, explanations, activity event (`F16`, `F17`).
- [ ] Implement attempt history and result retrieval with ownership checks (`F17`).
- [ ] Build the quiz runner, result review (correct answers + explanations) and history pages.
- [ ] Add tests for scoring (all-correct, partial, all-wrong), answer leakage prevention, attempt limits, transaction rollback and cross-user attempt access.

**Definition of done:** A learner can take a seeded quiz, receive a score with explanations, review past attempts, and track challenge status; the API never exposes correct answers before submission and quiz writes are atomic.

---

## Phase 6: AI learning assistant

**Objective:** Add AI-assisted learning features behind the provider-agnostic adapter, while keeping rule-based features fully functional without AI.

**Requirement references:** `F18`, `F19`, `F20`, `F21`; AI safety `N10`, performance `N01`.

**Dependencies:** Phases 4 and 5 (context data for gaps and roadmaps); decision `D08` (provider strategy and keys); environment configuration.

### Tasks

- [ ] Finalise `D08`: choose first integration path (hosted API or local model) and document cost, latency and data handling.
- [ ] Define the AI adapter interface and error/timeout contract; add a disabled/mock provider for development and tests.
- [ ] Implement mentor chat sessions and messages with ownership, length limits and rate limiting (`F18`).
- [ ] Implement concept explanation endpoint and UI (`F19`).
- [ ] Implement deterministic gap rules from quiz/progress/challenge data; add optional AI narrative (`F20`).
- [ ] Implement validated AI roadmap-draft generation with explicit learner confirmation before enrollment (`F21`).
- [ ] Build the assistant page/panel, explanation UI and insights gap section with clear "AI-generated" labels.
- [ ] Add tests using the mock provider: success, timeout, provider error, malformed roadmap JSON, prompt-content safety.
- [ ] Verify the application remains usable when `AI_PROVIDER=disabled`.

**Definition of done:** With a real or mocked provider configured, chat/explanation/gap-narrative/roadmap-draft flows work and are labelled; with AI disabled, all core roadmap/quiz/progress features still pass tests.

---

## Phase 7: Progress tracking and analytics

**Objective:** Surface learning data through a dashboard, streaks, analytics and project recommendations to improve retention and direction.

**Requirement references:** `F22`, `F23`, `F24`, `F25`; performance `N01`.

**Dependencies:** Phases 4 and 5 (progress, attempts, challenge data); Phase 6 optional for AI-enhanced recommendations.

### Tasks

- [ ] Implement the dashboard aggregation endpoint with independent widget data and empty states (`F22`).
- [ ] Implement activity-event recording and streak calculation with an injectable date function (`F23`).
- [ ] Implement analytics endpoint: score trend, challenge counts by difficulty, topic mastery (`F24`).
- [ ] Build dashboard, streak indicator and analytics charts (lightweight charting approach approved under dependency rules).
- [ ] Build curated project catalogue and user project-status endpoints (`F25`).
- [ ] Seed starter real-world project ideas mapped to skills/levels.
- [ ] Build projects page with status tracking.
- [ ] Add tests for streak boundaries/timezone rule, aggregation correctness, empty-data responses and ownership.

**Definition of done:** A learner sees accurate dashboard numbers matching their progress/quiz records, a correct streak, simple analytics and matched projects; new users see guided empty states rather than broken charts.

---

## Phase 8: Testing, deployment and improvements

**Objective:** Harden the application, deploy a demonstrable version, close privacy/documentation gaps and prepare the project for academic review and open-source release.

**Requirement references:** `F27`; all non-functional requirements `N01`–`N12`; deferred items as approved.

**Dependencies:** All feature phases; deployment decision `D16`; licence decision; privacy policy decision.

### Testing and quality

- [ ] Expand automated tests toward the service-layer coverage target in `N08`; record the actual coverage result.
- [ ] Run a manual end-to-end acceptance pass against every MVP requirement and record results in [PROGRESS.md](PROGRESS.md).
- [ ] Perform accessibility checks (keyboard walkthrough, Lighthouse/axe) and fix critical issues (`N05`).
- [ ] Run cross-browser and responsive checks (`N06`).
- [ ] Run a basic load check on non-AI endpoints and record p95 results (`N01`).
- [ ] Run dependency audit and update vulnerable packages (`N03`).

### Security and privacy

- [ ] Verify auth/authorisation test matrix and rate limiting on auth/AI routes.
- [ ] Add account data export and deletion (`F27`) or explicitly defer with owner approval.
- [ ] Draft a privacy notice describing data stored and AI-provider data flow (`N04`).
- [ ] Confirm no secrets are in Git history; rotate if necessary.

### Deployment and release

- [ ] Finalise deployment host and database choice (`D16`); deploy client, API and PostgreSQL.
- [ ] Configure production environment variables, HTTPS, CORS and production database backups.
- [ ] Run migrations and seed against the production database; verify the deployed smoke test.
- [ ] Add deployed URL and verified setup/run commands to [README.md](../README.md).
- [ ] Select and add the open-source licence (MIT proposed) and contribution guide.
- [ ] Tag the first release (for example `v0.1.0-mvp`) after evidence is recorded.

### Improvements (only if time permits and evidence supports them)

- [ ] Email verification/password reset if an email provider is selected.
- [ ] PWA/offline shell or mobile polish.
- [ ] Additional seeded technology paths beyond JavaScript.
- [ ] Report-broken-resource-link workflow.
- [ ] Evaluate an in-browser code runner only if a safe sandbox and infrastructure plan exist (`D11`).

**Definition of done:** The MVP acceptance checklist passes on a deployed environment, documentation matches the running system, real verification evidence is in [PROGRESS.md](PROGRESS.md), and the repository is safe to make public.

---

## First release (MVP milestone)

Two nested milestones are planned so the smallest complete journey can be demonstrated early without confusing it with the full v1.0 release.

**M1 — Core learning-loop milestone (end of Phase 5):** the smallest complete journey covers `F01`–`F13`, `F16`–`F17` and `F26`, with progress visible through roadmap completion (`F08`, `F12`). Challenges (`F14`–`F15`) are the second half of Phase 5 and join this milestone if completed in that phase. M1 proves the spine: **register → assess → roadmap → study → quiz → see progress**.

**v1.0 — First full MVP release (after Phases 6–8):** adds challenges (`F14`–`F15`), AI features (`F18`–`F21`), the full dashboard, streaks, analytics and projects (`F22`–`F25`), account-data management and hardening (`F27`, `N01`–`N12`), plus deployment. The MVP list in [REQUIREMENTS.md](REQUIREMENTS.md#required-for-the-mvp-v1) describes the complete v1.0 scope; the M1 core loop is its risk-reduction spine.

**Planned demonstration script (to be recorded with real evidence after implementation):**

1. Open the deployed/run application as a new visitor.
2. Register a learner account and log in.
3. Complete onboarding (beginner, JavaScript goal, five hours per week).
4. Show the generated JavaScript fundamentals roadmap with ordered stages.
5. Open a topic, show curated resources, mark a resource and topic complete.
6. Take the topic quiz, submit answers, show the score and explanations.
7. Open **My Roadmap** and show the updated completion percentage and next topic (`F08`); after Phase 7 also show the dashboard, streak and analytics (`F22`–`F24`).
8. Log out; log in as an administrator and show content editing/archiving.
9. Show that a learner token cannot call admin endpoints.

**Evidence required before claiming the release works:** passing test output, a successful production build, migration/seed output, a deployed URL or local demo recording, and the acceptance checklist results in [PROGRESS.md](PROGRESS.md). None of this evidence exists yet.

## Later versions and deferred items

| Item | User benefit | Evidence needed to prioritise |
|---|---|---|
| In-browser code execution/judging | Immediate coding feedback | Learner demand; viable sandbox cost and security design (`D11`) |
| AI provider expansion/local model | Lower cost, privacy, offline use | Measured latency/quality/cost of at least two providers (`D08`) |
| More technology paths | Broader audience | Content availability and contributor capacity |
| Email verification/reset | Account recovery | Selected email provider and privacy policy |
| Social/leaderboard features | Motivation and community | Evidence learners want social features; moderation plan |
| Native mobile app | On-the-go learning | Mobile usage data from responsive web app |
| Multi-language support | Wider access | Contributor translations and demand |
| Live collaboration/mentor matching | Human support | Community size and moderation capacity |

The template's reminder applies here too: **reconsider a deferred decision when evidence appears.** For example, reconsider manual/external practice links if learners repeatedly abandon challenges without an in-browser judge; reconsider the deployment host if free-tier database sleeping ruins demos; reconsider the rule-based roadmap if learners find recommendations inaccurate after real usage data is collected.

## Roadmap maintenance

- Check off tasks only when the work is complete **and verified**; add the commit/test/demo reference to [PROGRESS.md](PROGRESS.md).
- If a task is descoped or moved between phases, record why in [DECISIONS.md](DECISIONS.md) and update the phase table.
- Keep requirement IDs stable; if a requirement is removed, mark it deprecated in [REQUIREMENTS.md](REQUIREMENTS.md) rather than reusing its ID.
