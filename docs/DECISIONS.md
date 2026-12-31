# Decision log

This log records significant architectural and product decisions for the AI-Powered Personalised Learning Ecosystem. Entries are never deleted: when a decision changes, the old entry is marked **superseded** and a new entry links to it.

**Status values:** `proposed` (not yet finalised/validated), `accepted` (chosen and documented), `superseded` (replaced by a newer decision).

## Decision index

| ID | Title | Status |
|---|---|---|
| D01 | JavaScript-only technology policy | Accepted (project constraint) |
| D02 | Monorepo layout with `client/`, `server/` and `docs/` | Proposed |
| D03 | Vite as the React build tool | Proposed |
| D04 | Modular monolith with layered Express architecture | Accepted |
| D05 | Versioned REST API with standard JSON envelopes | Accepted |
| D06 | PostgreSQL with Prisma schema-first migrations | Accepted |
| D07 | JWT + bcrypt authentication; refresh strategy | Accepted core; refresh details proposed |
| D08 | Provider-agnostic AI adapter; no vendor selected | Accepted pattern; provider proposed |
| D09 | Rule-based roadmap engine before AI generation | Accepted (MVP strategy) |
| D10 | Normalised template/enrollment data model | Accepted |
| D11 | Practice scope: curated challenges, external judges and MCQ quizzes | Accepted (MVP scope) |
| D12 | Zod for runtime request validation | Proposed |
| D13 | Vitest + Supertest + React Testing Library | Proposed |
| D14 | CSS Modules with design tokens for styling | Proposed |
| D15 | Idempotent Prisma seed scripts for curriculum content | Accepted |
| D16 | Deployment target and CI pipeline not yet finalised | Proposed |

---

## D01 — JavaScript-only technology policy

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted (mandated by the project brief)
- **Context:** The assignment explicitly requires JavaScript throughout and excludes TypeScript, Python, FastAPI and MongoDB as primary technologies. The team is student-sized and benefits from one language across the stack.
- **Alternatives:** TypeScript for stronger types; Python/FastAPI for AI-heavy services; MongoDB for flexible content.
- **Choice and reason:** Use JavaScript (ES2022+) for the React client, Express server, scripts and tests. Type safety is approximated with runtime validation (`D12`), ESLint and tests. This removes context switching and respects the brief.
- **Consequences:** *Benefit:* one language, simpler onboarding, consistent tooling. *Cost:* no compile-time type checking; larger refactors rely on tests and careful review.
- **Revisit when:** The project becomes multi-team, the codebase grows beyond the modular monolith's comfort zone, or the owner explicitly approves TypeScript. Any change requires a new decision and documentation update.

## D02 — Monorepo layout with `client/`, `server/` and `docs/`

- **Date and owner:** 2026-12-31, project author
- **Status:** Proposed
- **Context:** The project needs a React app, an Express API and documentation. A student project should be easy to clone, demonstrate and grade without orchestrating multiple repositories.
- **Alternatives:** Two separate repositories (client/server); a single Express app serving a built React bundle; a full monorepo workspace with shared packages.
- **Choice and reason:** One repository containing `client/`, `server/` and `docs/`, with independent `package.json` files. This keeps docs, API and client changes in one commit while avoiding workspace complexity.
- **Consequences:** *Benefit:* simple cloning and cross-cutting documentation commits; clear boundaries. *Cost:* two dependency trees and two start commands; no shared code package initially.
- **Revisit when:** Shared validation/types between client and server become painful, or deployment requires separate repositories. At that point consider npm workspaces without splitting repos.

## D03 — Vite as the React build tool

- **Date and owner:** 2026-12-31, project author
- **Status:** Proposed
- **Context:** React is mandated but its tooling is not. The team needs a fast dev server and a reliable production build.
- **Alternatives:** Create React App (maintenance stalled), Next.js (SSR/full-stack conventions), manual webpack, Parcel.
- **Choice and reason:** Vite provides fast startup/HMR, simple configuration, a standard build and compatibility with Vitest (`D13`). It is appropriate for a client-side SPA.
- **Consequences:** *Benefit:* fast feedback and modern defaults. *Cost:* some legacy tutorials use CRA; environment variables use the `VITE_` prefix.
- **Revisit when:** The project needs server-side rendering, SEO-critical public pages, or a framework feature Vite cannot provide; then evaluate Next.js in a new decision.

## D04 — Modular monolith with layered Express architecture

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted
- **Context:** The backend must be maintainable by students while supporting auth, content, roadmaps, quizzes, AI and analytics. Microservices would add operational complexity without scale.
- **Alternatives:** Microservices per feature; a single route file with all logic; a NestJS-style opinionated framework.
- **Choice and reason:** One Express application organised as routes → controllers → services → repositories, with feature-oriented service modules. Business rules live in pure service modules; Prisma access is confined to repositories.
- **Consequences:** *Benefit:* easy to run, test and understand; clear rules for where code belongs. *Cost:* discipline is required to avoid logic leaking into routes/controllers; the single process must scale vertically for the demo.
- **Revisit when:** A module has genuinely independent scaling/security needs (for example code execution) or team size makes the shared codebase painful.

## D05 — Versioned REST API with standard JSON envelopes

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted
- **Context:** The client and any future consumers need a predictable, testable contract. REST is mandated by the brief.
- **Alternatives:** GraphQL; tRPC; unversioned ad-hoc endpoints.
- **Choice and reason:** REST under `/api/v1`, plural kebab-case resources, standard status codes, `{ data }` success and `{ error: { code, message, details } }` failure envelopes, and pagination metadata for lists.
- **Consequences:** *Benefit:* easy curl/Supertest testing and documentation; stable contract. *Cost:* some endpoints may return more data than a screen needs; endpoint count grows.
- **Revisit when:** Over-fetching or client-driven queries become a measured problem; consider a BFF or GraphQL only with evidence and a new decision.

## D06 — PostgreSQL with Prisma schema-first migrations

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted
- **Context:** The domain is highly relational and requires transactions for quiz submission and progress. PostgreSQL and Prisma are mandated.
- **Alternatives:** Raw SQL with `pg`; Sequelize; MongoDB (excluded).
- **Choice and reason:** Define all entities in `schema.prisma`, commit SQL migrations, and access the database only through Prisma Client inside repositories.
- **Consequences:** *Benefit:* schema doubles as documentation; migrations are reviewable; transactions and constraints are straightforward. *Cost:* generated client workflow; occasional need for raw SQL; connection management on serverless hosts.
- **Revisit when:** Prisma cannot support a critical query or migration safely, or hosting constraints make long-lived connections problematic (see `D16`).

## D07 — JWT + bcrypt authentication; refresh-token strategy

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted for JWT + bcrypt; refresh-token storage strategy proposed
- **Context:** The brief mandates JWT and bcrypt. The app needs stateless API auth for an SPA and role-based access for administrators.
- **Alternatives:** Server-side sessions with cookies; OAuth-only; JWT without refresh tokens; JWT with refresh-token rotation.
- **Choice and reason:** bcrypt hashes passwords (cost ≥ 10, prefer 12); login issues a short-lived signed JWT containing user id and role. Proposed: opaque refresh tokens stored only as hashes in a `RefreshToken` table, rotatable and revocable. For the simplest academic demo, memory-only access tokens with short expiry may be accepted, but the trade-off (no server-side revocation) must be recorded in PROGRESS before implementation.
- **Consequences:** *Benefit:* simple stateless verification; standard approach. *Cost:* token storage in the browser is XSS-sensitive; revocation needs the refresh table or a blocklist.
- **Revisit when:** Security review requires immediate token revocation, the app moves to cookie-based auth, or a production deployment exposes real user data.

## D08 — Provider-agnostic AI adapter; provider not selected

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted for the adapter pattern; specific provider/model proposed
- **Context:** AI features (`F18`–`F21`) are required, but the brief explicitly says not to assume a provider. Cost, privacy, latency and local-model feasibility are unknown.
- **Alternatives:** Direct SDK integration with one hosted LLM; local model only; no AI and rules only.
- **Choice and reason:** Build a small internal `ai` module with a stable interface (`chat`, `explainConcept`, `generateRoadmapDraft`, optional narrative), provider adapters, timeouts, error normalisation and a disabled/mock provider. Deterministic rules remain the source of truth for roadmap matching and gap detection. Provider selection is deferred until cost/quality/privacy constraints are known.
- **Consequences:** *Benefit:* no vendor lock-in; tests use a mock; the app works with AI disabled. *Cost:* extra abstraction and output-validation work; some provider-specific features (streaming, function calling) may be delayed.
- **Revisit when:** A provider is chosen after a documented comparison of cost, latency, quality and data policy; record the choice as a new decision or an addendum.

## D09 — Rule-based roadmap engine before AI generation

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted (MVP strategy)
- **Context:** Personalised roadmaps are a core promise, but AI output is non-deterministic and no provider is selected. The MVP must be demonstrable without external AI cost or connectivity.
- **Alternatives:** AI-generated roadmaps from day one; one fixed roadmap for everyone; manual enrollment only.
- **Choice and reason:** Implement transparent rules that match onboarding answers (goal, level, weekly hours) to curated `RoadmapTemplate` records and score candidates. AI roadmap drafts (`F21`) come later as an optional, validated enhancement requiring explicit learner confirmation.
- **Consequences:** *Benefit:* predictable, testable, free and offline-capable; curated quality. *Cost:* personalisation is limited to available templates and rule quality; rules must be maintained.
- **Revisit when:** Real usage shows the rules repeatedly fail to match learners, or AI-generated drafts prove reliable and safe enough to become the default.

## D10 — Normalised template/enrollment data model

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted
- **Context:** The system must serve the same curated path to many learners while preserving each learner's progress and allowing content improvements.
- **Alternatives:** Copy the full roadmap JSON for every learner; store progress as a single JSON blob on the user; fully normalised template + enrollment + progress tables.
- **Choice and reason:** Keep `RoadmapTemplate → Stage → Topic → Resource` as shared curated content; create one `UserRoadmap` enrollment per learner; store per-topic/resource/quiz/challenge state in dedicated progress tables. Customisation (skip, target date, regeneration history) is stored on enrollment/progress rows rather than copying content.
- **Consequences:** *Benefit:* content updates benefit all learners; progress is queryable for analytics; integrity constraints apply. *Cost:* more tables and joins; "what the path looked like when I enrolled" is not snapshotted (acceptable for MVP; snapshot later if needed).
- **Revisit when:** Curated content changes in ways that corrupt historical learner records, or per-learner structural editing (adding/removing arbitrary topics) becomes a required feature.

## D11 — Practice scope: curated challenges, external judges and MCQ quizzes

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted (MVP scope)
- **Context:** Coding practice is required, but building and securing an in-browser code runner/judge is a large infrastructure and security effort unsuitable for the MVP timeline.
- **Alternatives:** Build a sandboxed code runner; integrate a third-party judge API; curate challenges with statements/hints and links to external platforms plus self-reported status; quizzes only.
- **Choice and reason:** Phase 5 delivers a challenge catalogue with statements, hints, constraints and external practice URLs, plus per-user attempted/solved status and notes. Automated assessment inside the platform is limited to multiple-choice quizzes (`F16`–`F17`).
- **Consequences:** *Benefit:* realistic scope, no sandbox security burden, still supports practice workflow. *Cost:* no in-platform code execution or automated code feedback; relies on external sites.
- **Revisit when:** Learner evidence shows abandonment due to external linking, and a safe sandbox (containers, resource limits, network isolation) or a reputable judge API is available within budget.

## D12 — Zod for runtime request validation

- **Date and owner:** 2026-12-31, project author
- **Status:** Proposed
- **Context:** JavaScript lacks compile-time types, and every write endpoint needs server-side validation. The team wants readable schemas and consistent error details.
- **Alternatives:** express-validator (middleware-oriented); Joi; hand-written validation functions; TypeScript + Zod.
- **Choice and reason:** Zod schemas can validate body/query/params and produce structured errors; schemas are plain JavaScript and can later be shared with the client. express-validator remains the fallback if dependency approval fails.
- **Consequences:** *Benefit:* single source of validation rules; good error messages. *Cost:* one additional dependency; schema/client sharing needs a packaging decision later.
- **Revisit when:** The team standardises on another validator, bundle/performance issues appear, or TypeScript is adopted.

## D13 — Vitest + Supertest + React Testing Library

- **Date and owner:** 2026-12-31, project author
- **Status:** Proposed
- **Context:** The project needs unit tests for rule engines, API integration tests and component tests without overcomplicating the student setup.
- **Alternatives:** Jest everywhere; Node's built-in test runner; Mocha/Chai; Cypress/Playwright for end-to-end only.
- **Choice and reason:** Vitest aligns with Vite and is fast for service/unit tests; Supertest exercises Express endpoints; React Testing Library tests components from the user's perspective. A browser E2E tool can be added in Phase 8 if time permits.
- **Consequences:** *Benefit:* modern, fast, compatible tooling; clear test pyramid. *Cost:* some Express tutorials use Jest; E2E coverage is deferred.
- **Revisit when:** Vitest/Prisma integration causes unresolved issues, or the project needs cross-browser E2E evidence for grading.

## D14 — CSS Modules with design tokens for styling

- **Date and owner:** 2026-12-31, project author
- **Status:** Proposed
- **Context:** The UI must be responsive, accessible and maintainable. The team wants to avoid both global CSS collisions and a large utility-framework learning curve.
- **Alternatives:** Tailwind CSS; styled-components/emotion; plain global CSS; CSS Modules.
- **Choice and reason:** CSS Modules are supported by Vite with no extra framework, keep styles scoped per component, and pair with a small set of CSS custom properties (colours, spacing, typography) as design tokens.
- **Consequences:** *Benefit:* low dependency risk, standard CSS knowledge, predictable styling. *Cost:* more class names than utility-first CSS; no prebuilt component library.
- **Revisit when:** UI velocity becomes a documented problem or a component library (for example a headless accessible library) is adopted; Tailwind can be evaluated then.

## D15 — Idempotent Prisma seed scripts for curriculum content

- **Date and owner:** 2026-12-31, project author
- **Status:** Accepted
- **Context:** Every developer machine and the demo database need the same starter curriculum (at minimum one complete JavaScript path with resources and a quiz).
- **Alternatives:** Manual data entry through the admin UI; SQL dump imports; versioned seed scripts using `upsert`.
- **Choice and reason:** Maintain curriculum data in JavaScript seed files and apply with Prisma `upsert` operations keyed by stable slugs, so seeding is repeatable without duplicate rows. Seed content is fictional/curated and contains no personal data.
- **Consequences:** *Benefit:* one-command setup; reviewable content changes; safe re-runs. *Cost:* seed files must be maintained as the schema evolves; large content sets can become verbose (consider data files later).
- **Revisit when:** Content volume grows beyond manageable code files; move to JSON/Markdown content files or an admin-driven publishing workflow.

## D16 — Deployment target and CI pipeline not yet finalised

- **Date and owner:** 2026-12-31, project author
- **Status:** Proposed
- **Context:** The app will eventually need a public demo for academic review, but hosting accounts, budgets and database options are not confirmed. The repository also currently sits inside a home-directory Git repository on the author's machine.
- **Alternatives:** Frontend on Vercel/Netlify with API on Render/Railway/Fly and managed PostgreSQL; single Node host serving the built client; Docker Compose on a VPS; local-only demo.
- **Choice and reason:** Defer the final host decision until Phase 8, while designing for portability: environment variables for all configuration (`N09`), a standard Node process, and a managed PostgreSQL connection string. GitHub Actions is the proposed CI tool if the repository moves to GitHub. Docker remains optional.
- **Consequences:** *Benefit:* no premature vendor lock-in; local development stays simple. *Cost:* deployment steps are not yet verified; free-tier limitations (sleeping databases/processes) may affect the demo and must be tested early in Phase 8.
- **Revisit when:** The project owner provides hosting credentials/budget, the demo date is fixed, or free-tier limits cause reliability problems.

---

## Decision process notes

- New decisions receive the next sequential `Dxx` ID and are added to the index table.
- A decision may be proposed before implementation; its status changes to accepted only when the owner confirms it, and evidence of validation is recorded in [PROGRESS.md](PROGRESS.md).
- Decisions that are implemented differently than planned must be updated (or superseded) in the same change that alters the architecture.
- Requirement IDs referenced here are defined in [REQUIREMENTS.md](REQUIREMENTS.md); architecture details live in [ARCHITECTURE.md](ARCHITECTURE.md).
