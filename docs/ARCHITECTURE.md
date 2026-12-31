# Architecture and data

> **Implementation status:** This document describes the **proposed architecture** for the project. No application code, API endpoints, database tables or modules have been implemented yet. Endpoint paths, entity names and module names below are the planned contract and design, not an inventory of running software. When code lands, update this document and mark implemented sections with evidence.

## Contents

- [Architecture goals and constraints](#architecture-goals-and-constraints)
- [High-level system architecture](#high-level-system-architecture)
- [Frontend architecture (React)](#frontend-architecture-react)
- [Backend architecture (Node.js + Express)](#backend-architecture-nodejs-express)
- [REST API conventions](#rest-api-conventions)
- [Planned API catalogue](#planned-api-catalogue)
- [Database design (PostgreSQL + Prisma)](#database-design-postgresql-prisma)
- [Data model](#data-model)
- [Authentication and authorisation](#authentication-and-authorisation)
- [AI integration (proposed)](#ai-integration-proposed)
- [Important modules](#important-modules)
- [User journey](#user-journey)
- [Request path](#request-path)
- [Main workflows and data flow](#main-workflows-and-data-flow)
- [Proposed versus implemented](#proposed-versus-implemented)

---

## Architecture goals and constraints

The architecture is designed to be:

- **Understandable for students:** a modular monolith with explicit layers rather than microservices.
- **One language end to end:** JavaScript in the React client, Express server and scripts.
- **Provider-neutral for AI:** business logic depends on a small AI adapter interface, never on one vendor SDK.
- **Data-integrity first:** PostgreSQL constraints, Prisma migrations and transactions for multi-table writes.
- **Incrementally buildable:** each roadmap phase produces a demonstrable slice without requiring later phases.
- **Testable:** business rules live in pure services and can be tested without HTTP or a live AI provider.

Hard constraints from the project brief: React on the frontend; Node.js + Express on the backend; PostgreSQL with Prisma; REST APIs; JWT + bcrypt; no TypeScript, Python, FastAPI or MongoDB as primary technologies.

## High-level system architecture

The system is a **modular monolith**: a React single-page application talks to one Express API, which owns PostgreSQL through Prisma and calls external AI providers through an adapter.

```mermaid
flowchart LR
    subgraph Browser["Learner / Administrator browser"]
        SPA["React SPA<br/>(Vite, React Router, API client)"]
    end

    subgraph Server["Node.js + Express modular monolith"]
        Routes["Routes + Middleware<br/>(auth, validation, rate limit)"]
        Controllers["Controllers"]
        Services["Services<br/>(roadmap, quiz, progress, ai...)"]
        Repos["Repositories<br/>(Prisma access)"]
        AIAdapter["AI Adapter<br/>(provider interface)"]
        Routes --> Controllers --> Services --> Repos
        Services --> AIAdapter
    end

    DB[("PostgreSQL<br/>(via Prisma ORM)")]
    AIProvider["External LLM API<br/>or local model<br/>(not yet selected)"]

    SPA -->|"HTTPS / JSON /api/v1"| Routes
    Repos -->|"Prisma client / SQL"| DB
    AIAdapter -->|"HTTPS (provider-specific)"| AIProvider
```

**Deployment view (proposed, not finalised):** in production the React build can be served from a static host or the Express server, while the API runs on a Node host and PostgreSQL runs as a managed database. See `D16` in [DECISIONS.md](DECISIONS.md). No deployment exists today.

## Frontend architecture (React)

The frontend is a React single-page application. Vite is the proposed build tool (`D03`); React Router handles client-side routing; server communication goes through one small API client that attaches the JWT and normalises errors.

```mermaid
flowchart TD
    main["main.jsx — app bootstrap"]
    App["App.jsx — router + providers"]
    Ctx["context/<br/>AuthContext, AppContext"]
    Pages["pages/<br/>Login, Register, Dashboard,<br/>RoadmapDetail, Quiz, Challenges, AiChat..."]
    Features["features/<br/>auth, onboarding, roadmaps,<br/>content, quizzes, practice, ai, progress"]
    Components["components/<br/>Button, Modal, ProgressBar,<br/>EmptyState, ErrorState, Layout..."]
    Api["api/<br/>httpClient + endpoint modules"]

    main --> App --> Ctx
    App --> Pages --> Features --> Components
    Features --> Api
    Pages --> Api
    Api -->|"fetch /api/v1"| Backend["Express API"]
```

Frontend rules (full detail in [BEST_PRACTICES.md](BEST_PRACTICES.md) and [AGENTS.md](../AGENTS.md)):

- Functional components and hooks only.
- Feature folders own their components, hooks and API calls; shared UI lives in `components/`.
- Every data-driven screen handles **loading, empty, error and success** states.
- Forms validate on the client for feedback, but the server response is authoritative.
- The API client centralises the base URL, JSON headers, token attachment and error-envelope parsing.
- Content is rendered from API data; no roadmap, quiz or resource content is hard-coded in components.
- AI-generated text is rendered as text/Markdown through a safe renderer; raw HTML from AI output is never injected.

**Proposed route map (frontend):**

| Route | Screen | Access | Requirements |
|---|---|---|---|
| `/` | Landing page | Public | — |
| `/login`, `/register` | Auth pages | Anonymous | F01, F02 |
| `/onboarding` | Goal/level assessment | Learner | F05 |
| `/dashboard` | Progress dashboard | Learner | F22, F23 |
| `/paths` | Path catalogue | Public | F09 |
| `/paths/:slug` | Path detail with stages/topics | Public | F10 |
| `/roadmap` | My personalised roadmap | Learner | F06–F08, F12 |
| `/topics/:id` | Topic resources | Public/Learner | F11, F12 |
| `/challenges` | Challenge catalogue | Public/Learner | F14 |
| `/challenges/:slug` | Challenge detail | Public/Learner | F15 |
| `/quizzes/:id` | Quiz runner and result | Learner | F16, F17 |
| `/assistant` | AI mentor chat | Learner | F18, F19 |
| `/insights` | Analytics and gaps | Learner | F20, F24 |
| `/projects` | Project recommendations | Learner | F25 |
| `/admin/content` | Content management | Administrator | F13, F26 |

## Backend architecture (Node.js + Express)

The backend is a layered Express application. Each layer has one responsibility and may only call the layer below it.

```mermaid
flowchart LR
    R["routes/*.routes.js<br/>URL → controller + middleware"] --> C["controllers/*.controller.js<br/>HTTP parsing and responses"]
    C --> S["services/*.service.js<br/>business rules and transactions"]
    S --> Repo["repositories/*.repository.js<br/>Prisma queries"]
    Repo --> P[("Prisma Client → PostgreSQL")]
    S --> AI["ai/ai.service.js + provider adapters"]
    MW["middleware/<br/>auth, roles, validate,<br/>errorHandler, rateLimit"] -.-> R
```

- **Routes** declare paths, methods, validation schemas and middleware; they contain no business logic.
- **Controllers** read `req.body`/`req.params`/`req.query` and `req.user`, call exactly one service action, and shape the HTTP response.
- **Services** contain business rules (roadmap matching, quiz scoring, streak calculation, gap analysis) and own transactions. They do not depend on `req`/`res`, which makes them unit-testable.
- **Repositories** are the only files that use Prisma Client for a given aggregate.
- **Middleware** handles JWT verification, role checks, schema validation, rate limiting and the final error response.
- **AI module** exposes a stable interface (for example `generateChatReply`, `explainConcept`, `generateRoadmapDraft`) and provider-specific adapters.

Planned backend source layout:

```text
server/
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.js
└── src/
    ├── server.js              # HTTP bootstrap
    ├── app.js                 # Express app and middleware wiring
    ├── config/                # env loading and constants
    ├── routes/
    ├── controllers/
    ├── services/
    ├── repositories/
    ├── middleware/
    ├── validators/
    ├── ai/
    │   ├── ai.service.js      # provider-agnostic interface
    │   └── providers/         # hosted / local adapters (later)
    └── utils/
```

## REST API conventions

- Base path: **`/api/v1`**. JSON request and response bodies.
- Authentication: `Authorization: Bearer <accessToken>` header.
- Success envelope:

```json
{ "data": { } }
```

List responses include pagination:

```json
{
  "data": [],
  "pagination": { "page": 1, "pageSize": 20, "total": 0, "totalPages": 0 }
}
```

- Error envelope:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields are invalid.",
    "details": [{ "field": "email", "message": "A valid email is required." }]
  }
}
```

- Status codes: `200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `429`, `500`, `503` as defined in [AGENTS.md](../AGENTS.md#6-api-development-conventions).
- All endpoints below are **planned**. They are listed to guide Phase 1–7 implementation and will be corrected if implementation reveals a better contract; such changes must update this document.

### Planned API catalogue

| Method | Path | Role | Requirements |
|---|---|---|---|
| GET | `/api/v1/health` | Public | Operational check |
| POST | `/api/v1/auth/register` | Public | F01 |
| POST | `/api/v1/auth/login` | Public | F02 |
| POST | `/api/v1/auth/logout` | Learner | F02 |
| GET | `/api/v1/auth/me` | Learner | F02, F03 |
| PATCH | `/api/v1/users/me` | Learner | F03 |
| POST | `/api/v1/users/me/change-password` | Learner | F04 |
| POST | `/api/v1/onboarding` | Learner | F05 |
| GET | `/api/v1/learning-paths` | Public | F09 |
| GET | `/api/v1/learning-paths/:slug` | Public | F10 |
| GET | `/api/v1/topics/:id/resources` | Public | F11 |
| POST | `/api/v1/roadmaps/generate` | Learner | F06 |
| GET | `/api/v1/roadmaps/me` | Learner | F06–F08 |
| PATCH | `/api/v1/roadmaps/me` | Learner | F07 |
| POST | `/api/v1/topics/:id/progress` | Learner | F12 |
| POST | `/api/v1/resources/:id/progress` | Learner | F12 |
| GET | `/api/v1/challenges` | Public | F14 |
| GET | `/api/v1/challenges/:slug` | Public | F15 |
| PUT | `/api/v1/challenges/:id/progress` | Learner | F15 |
| GET | `/api/v1/quizzes/:id` | Learner | F16 |
| POST | `/api/v1/quizzes/:id/attempts` | Learner | F16, F17 |
| GET | `/api/v1/quizzes/attempts/:attemptId` | Learner | F17 |
| GET | `/api/v1/quizzes/me/attempts` | Learner | F17 |
| POST | `/api/v1/ai/chat` | Learner | F18 |
| POST | `/api/v1/ai/explain` | Learner | F19 |
| GET | `/api/v1/insights/gaps` | Learner | F20 |
| POST | `/api/v1/roadmaps/ai-draft` | Learner | F21 |
| GET | `/api/v1/dashboard` | Learner | F22, F23 |
| GET | `/api/v1/insights/analytics` | Learner | F24 |
| GET | `/api/v1/projects` | Learner | F25 |
| PUT | `/api/v1/projects/:id/status` | Learner | F25 |
| POST/PATCH/DELETE | `/api/v1/admin/learning-paths...` | Administrator | F13, F26 |
| GET/DELETE | `/api/v1/users/me/data` | Learner | F27 (future) |

## Database design (PostgreSQL + Prisma)

PostgreSQL stores all persistent data. Prisma provides the schema, migrations and type-safe query client (used from JavaScript via the generated client). The schema is the single source of truth; migrations are committed to Git.

Design principles:

- Use surrogate `id` primary keys (Prisma `String`/`cuid()` or `uuid()` — final choice made in Phase 1; `cuid` proposed).
- Store timestamps as `createdAt`/`updatedAt`; use database-level constraints for uniqueness.
- Model curated content (templates) separately from a learner's enrollment and progress so content can improve without copying it per user (`D10`).
- Archive content (`status`/`archivedAt`) instead of deleting rows referenced by learner progress.
- Store quiz options and answers in normalised tables so scoring and history are queryable.
- Store AI chat messages as rows; store AI-generated roadmap drafts as JSON only until confirmed, then materialise them through the normal roadmap tables (or a dedicated draft table).

## Data model

### Entity table

| Entity | Primary key | Foreign keys | Key constraints |
|---|---|---|---|
| `User` | `id` | — | unique `email`; `passwordHash` required; `role` in (`learner`,`admin`); timestamps |
| `RefreshToken` | `id` | `userId → User.id` | unique `tokenHash`; `expiresAt`; `revokedAt` nullable |
| `OnboardingResponse` | `id` | `userId → User.id` | one per user (unique `userId`); `goal`, `level`, `weeklyHours` |
| `RoadmapTemplate` | `id` | — | unique `slug`; `title`; `level`; `domain`; `status` (`draft`,`published`,`archived`) |
| `Stage` | `id` | `roadmapTemplateId → RoadmapTemplate.id` | `orderIndex` unique within template; title required |
| `Topic` | `id` | `stageId → Stage.id` | `orderIndex` unique within stage; unique `slug`; `estimatedMinutes` |
| `TopicPrerequisite` | composite (`topicId`, `prerequisiteId`) | both → `Topic.id` | no self-reference; composite primary key |
| `Resource` | `id` | `topicId → Topic.id` | `type` in allowed set; valid `url`; `orderIndex`; `isFree` |
| `UserRoadmap` | `id` | `userId → User.id`; `roadmapTemplateId → RoadmapTemplate.id` | one active roadmap per user (partial unique index proposed); `status` (`active`,`completed`,`archived`); `targetDate` |
| `TopicProgress` | `id` | `userRoadmapId → UserRoadmap.id`; `topicId → Topic.id` | unique (`userRoadmapId`,`topicId`); `status` (`not_started`,`in_progress`,`completed`,`skipped`) |
| `ResourceProgress` | `id` | `userId → User.id`; `resourceId → Resource.id` | unique (`userId`,`resourceId`); `completedAt` |
| `Challenge` | `id` | — | unique `slug`; `difficulty`; `status`; `externalUrl` nullable |
| `ChallengeTag` | composite (`challengeId`,`tag`) | `challengeId → Challenge.id` | tag string; composite key |
| `ChallengeProgress` | `id` | `userId → User.id`; `challengeId → Challenge.id` | unique (`userId`,`challengeId`); `status` (`attempted`,`solved`); `notes` |
| `Quiz` | `id` | `topicId → Topic.id` (nullable for general quizzes) | `title`; `status`; `maxAttempts` nullable |
| `Question` | `id` | `quizId → Quiz.id` | `orderIndex`; `prompt`; `explanation` |
| `QuestionOption` | `id` | `questionId → Question.id` | `orderIndex`; `isCorrect` boolean |
| `QuizAttempt` | `id` | `quizId → Quiz.id`; `userId → User.id` | `score`; `totalQuestions`; `startedAt`; `submittedAt` |
| `QuizAnswer` | `id` | `attemptId → QuizAttempt.id`; `questionId → Question.id`; `selectedOptionId → QuestionOption.id` | unique (`attemptId`,`questionId`); `isCorrect` |
| `ChatSession` | `id` | `userId → User.id` | `title`; `contextType` (`general`,`topic`,`roadmap`) |
| `ChatMessage` | `id` | `chatSessionId → ChatSession.id` | `role` (`user`,`assistant`); `content`; `createdAt` |
| `Recommendation` | `id` | `userId → User.id`; `topicId → Topic.id` nullable | `source` (`rule`,`ai`); `reason`; `dismissedAt` nullable |
| `Project` | `id` | — | unique `slug`; `level`; `skills` (string list or join table); `brief` |
| `UserProject` | `id` | `userId → User.id`; `projectId → Project.id` | unique (`userId`,`projectId`); `status` (`interested`,`in_progress`,`completed`) |
| `ActivityEvent` | `id` | `userId → User.id`; `topicId`/`resourceId` nullable | `type`; `metadata` JSON; `createdAt` indexed |

### Core relationship diagram

The following diagram shows the central learning-loop entities. Supporting entities (tokens, chat, recommendations, projects, activity) are listed in the table above and added in later phases.

```mermaid
erDiagram
    User ||--o{ UserRoadmap : enrolls
    User ||--o{ QuizAttempt : submits
    User ||--o{ ChallengeProgress : tracks
    User ||--o{ ResourceProgress : completes
    RoadmapTemplate ||--o{ Stage : contains
    Stage ||--o{ Topic : contains
    Topic ||--o{ Resource : has
    Topic ||--o{ Quiz : assesses
    RoadmapTemplate ||--o{ UserRoadmap : instantiated_as
    UserRoadmap ||--o{ TopicProgress : records
    Topic ||--o{ TopicProgress : tracked_in
    Quiz ||--o{ Question : contains
    Question ||--o{ QuestionOption : has
    QuizAttempt ||--o{ QuizAnswer : includes
    Question ||--o{ QuizAnswer : answered_by
    QuestionOption ||--o{ QuizAnswer : selected
    Challenge ||--o{ ChallengeProgress : tracked_by
```

### Relationship and consistency notes

- **One template, many enrollments:** a `RoadmapTemplate` has many `UserRoadmap` rows. Updating a template improves future views; existing enrollments reference the same ordered content. Per-user state lives only in progress tables, so no full roadmap copy is made (`D10`).
- **Stages and topics:** deleting a stage is blocked while topics exist unless an explicit reorder/migration handles them; the application prefers archiving.
- **Prerequisites:** `TopicPrerequisite` is a self-referential many-to-many join. The service must reject cycles before saving.
- **Quiz submission is a single transaction:** create `QuizAttempt`, insert all `QuizAnswer` rows, compute score, update any derived topic mastery/progress, and write an `ActivityEvent` — either all succeed or none do.
- **Completion idempotency:** unique constraints on progress tables plus upsert logic prevent duplicate rows from repeated clicks or retried requests.
- **Content deletion:** resources/topics/challenges referenced by progress are archived, not hard-deleted, preserving learner history.
- **Activity events:** written alongside the originating action in the same transaction where possible, so streaks and analytics cannot drift from progress.

## Authentication and authorisation

### Token strategy (proposed details under accepted JWT decision)

- Passwords are hashed with bcrypt (cost factor at least 10; 12 preferred).
- Login verifies the hash and issues a short-lived signed JWT access token containing `sub` (user id), `role`, `iat` and `exp`.
- A refresh-token mechanism is proposed (`D07`): a long-lived opaque refresh token stored only as a hash in `RefreshToken`, enabling logout revocation. If the project chooses memory-only access tokens for the MVP demo, this must be recorded as an accepted risk in `D07`.
- The Express auth middleware verifies the JWT signature and expiry, loads the user's current role, and attaches `req.user`.
- Role middleware (`requireRole('admin')`) protects `/api/v1/admin/*`; ownership checks in services protect per-user data.

### Login and protected-request sequence

```mermaid
sequenceDiagram
    participant U as React client
    participant A as Express API
    participant S as AuthService
    participant DB as PostgreSQL
    U->>A: POST /api/v1/auth/login {email,password}
    A->>S: login(credentials)
    S->>DB: find user by email
    DB-->>S: user + passwordHash
    S->>S: bcrypt.compare + sign JWT
    S-->>A: accessToken + public user
    A-->>U: 200 {data:{accessToken,user}}
    U->>A: GET /api/v1/roadmaps/me (Bearer token)
    A->>A: auth middleware verifies JWT
    A->>S: getMyRoadmap(req.user.id)
    S->>DB: query enrollment + progress
    DB-->>S: roadmap data
    S-->>A: roadmap view model
    A-->>U: 200 {data:{...}}
```

## AI integration (proposed)

The AI feature set (`F18`–`F21`) is isolated behind `server/src/ai/ai.service.js`. Business services call methods such as:

- `chat({ userId, sessionId, messages, context })`
- `explainConcept({ concept, level, topicContext })`
- `generateRoadmapDraft({ goal, level, weeklyHours })`
- `summariseGaps({ signals })` (optional narrative only)

A provider adapter implements the same interface for a hosted LLM API or a local model. The provider is **not selected** (`D08`). All adapters must enforce timeouts, normalise errors into the application error types, and never receive passwords, tokens or unnecessary personal data.

```mermaid
sequenceDiagram
    participant C as React AI panel
    participant R as Express route
    participant AS as AiService
    participant Ad as Provider adapter
    participant LLM as LLM API / local model
    C->>R: POST /api/v1/ai/chat (message, sessionId)
    R->>R: auth + rate limit + validate
    R->>AS: chat(...)
    AS->>Ad: generate(messages, options)
    Ad->>LLM: provider request (timeout bounded)
    alt provider succeeds
        LLM-->>Ad: completion
        Ad-->>AS: normalised result
        AS-->>R: reply
        R-->>C: 200 {data:{reply}}
    else timeout / error
        LLM --x Ad: error
        Ad-->>AS: ProviderUnavailableError
        AS-->>R: typed error
        R-->>C: 503 {error:{code:"AI_UNAVAILABLE"}}
    end
```

Roadmap drafts returned by AI are validated against a strict structure (stages → topics) before use; malformed output is rejected and the curated catalogue is offered. AI output is labelled as generated and unverified.

## Important modules

| Module | Location (planned) | Responsibility | Requirements |
|---|---|---|---|
| Auth module | `routes/auth.routes.js`, `services/auth.service.js` | Registration, login, token issuance, password change | F01–F04, F26 |
| User module | `services/user.service.js` | Profile and preferences | F03 |
| Onboarding module | `services/onboarding.service.js` | Assessment persistence and completion state | F05 |
| Roadmap engine | `services/roadmap.service.js`, `services/roadmap-rules.js` | Template matching, enrollment, progress %, regeneration | F06–F08 |
| Content module | `services/content.service.js`, `repositories/content.repository.js` | Paths, stages, topics, resources, admin CRUD | F09–F13 |
| Progress module | `services/progress.service.js` | Completion upserts, activity events, streaks | F12, F23 |
| Quiz engine | `services/quiz.service.js`, `services/quiz-scoring.js` | Attempts, scoring, answers, explanations | F16, F17 |
| Practice module | `services/challenge.service.js` | Challenge catalogue and status | F14, F15 |
| Insights module | `services/insights.service.js`, `services/gap-rules.js` | Mastery signals, gaps, analytics | F20, F24 |
| AI module | `ai/ai.service.js`, `ai/providers/*` | Provider-neutral AI calls | F18–F21 |
| Projects module | `services/project.service.js` | Project catalogue and user status | F25 |
| Dashboard module | `services/dashboard.service.js` | Aggregated read model | F22 |
| Shared middleware | `middleware/*` | Auth, roles, validation, errors, rate limit | N03, N10 |
| Database layer | `prisma/schema.prisma`, `repositories/*` | Schema, migrations, all SQL access | N12 |

## User journey

**Primary learner journey (MVP):**

Learner **Bina** wants to learn JavaScript → registers and completes onboarding (goal: web development, level: beginner, 5 hours/week) → receives the "JavaScript Fundamentals" roadmap → opens Stage 1, reads a curated article and watches a video → marks the resource and topic complete → takes the Stage 1 quiz, scores 4/5 and reads the explanation for the wrong answer → sees the dashboard progress move to 12% and her streak start → returns tomorrow and continues at the next incomplete topic.

**Later-phase journey:** Bina opens a DSA challenge linked to an external judge, marks it solved; asks the AI mentor to explain closures; the insights page flags "array methods" as a weak area and recommends revision resources; she starts a recommended beginner project.

**Administrator journey:** Ari logs in, opens `/admin/content`, creates a new topic under a stage, adds two free resources, publishes the path update, and archives an outdated video without losing learner progress.

## Request path

The template's four-step path, applied to the quiz submission example (`POST /api/v1/quizzes/:id/attempts`):

1. **Client:** The quiz runner page renders one question at a time, tracks selected options, disables submit while pending, shows inline validation for unanswered questions, and on success navigates to the result view with score and explanations; on `401` it redirects to login; on `429`/`503` it shows a retry message.
2. **API:** `POST /api/v1/quizzes/:id/attempts`; identity from the verified JWT; learner role; Zod/validator schema checks `answers[].questionId` and `selectedOptionId`; the route loads the quiz, verifies it is published and that attempt limits allow a new attempt.
3. **Storage:** In one Prisma transaction: create `QuizAttempt`, insert `QuizAnswer` rows, compute `isCorrect` and score from `QuestionOption.isCorrect`, update topic mastery/progress signals, and insert an `ActivityEvent`. Reads verify ownership and quiz state.
4. **Response:** `201` with the scored attempt (score, per-question results, correct options and explanations); `400` for invalid payload; `403`/`404` for inaccessible quiz; `409` when retries are exhausted; the client can safely retry only when no attempt was created (the transaction guarantees no partial writes).

A simpler read path (`GET /api/v1/learning-paths`) follows the same layers: route → controller → service → repository → Prisma, with public access, validated pagination, and a cached/serialised list response.

## Main workflows and data flow

### Roadmap generation flow (rule-based MVP)

```mermaid
flowchart TD
    A["Completed OnboardingResponse<br/>(goal, level, weeklyHours)"] --> B["roadmap-rules.js<br/>filter published templates by domain/level"]
    B --> C{"Match found?"}
    C -->|"Yes"| D["Score candidates by level fit,<br/>goal tags and time estimate"]
    D --> E["Select best template"]
    E --> F["Create UserRoadmap (active)<br/>+ initial TopicProgress rows"]
    F --> G["Return ordered roadmap view model"]
    C -->|"No"| H["Return no-match result<br/>+ catalogue fallback (F09)"]
```

### Progress data flow

1. Learner action (toggle resource, submit quiz, mark challenge solved).
2. Client calls the corresponding endpoint with the JWT.
3. Middleware authenticates and validates.
4. Service performs the write and any derived updates in a transaction.
5. Repository persists via Prisma.
6. Service returns the updated aggregate; client updates its view.
7. Dashboard and insights read from progress, attempts and activity tables; they never trust client-computed percentages.

### AI data flow

User message → API validation/rate limit → AI service builds a minimal, context-scoped prompt (no secrets) → provider adapter → normalised response → persist chat rows → return to client. For gap analysis, deterministic rules first produce the gap list; the AI only adds an optional narrative, so core recommendations work without an AI provider.

## Proposed versus implemented

| Area | Proposed design | Implemented today |
|---|---|---|
| Repository and docs | This documentation package | **Yes — the ten Markdown files** |
| React client | Routes, feature modules, API client | No |
| Express API | Layered modules and catalogue above | No |
| PostgreSQL schema | Entities and relationships above | No database, migration or Prisma schema exists |
| Authentication | JWT + bcrypt, refresh strategy proposed | No |
| AI adapter | Provider-neutral interface | No |
| Tests / CI / deployment | Proposed in `D13`, `D16` and [BEST_PRACTICES.md](BEST_PRACTICES.md) | No |

Any statement elsewhere in the repository that implies these endpoints, tables or modules already exist is incorrect and should be corrected against [PROGRESS.md](PROGRESS.md).
