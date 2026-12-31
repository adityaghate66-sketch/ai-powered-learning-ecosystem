# Project context

This file gives an AI coding assistant (or a new contributor) enough context to work on the **AI-Powered Personalised Learning Ecosystem** without contradicting the documented decisions.

## Quick brief

- **Users and problem:** Independent learners, college students and career switchers who are overwhelmed by unstructured free learning material and need a guided, personalised path with resources, practice, assessment and progress tracking.
- **First release (MVP core journey):** Register → complete a short goal/level assessment → receive a rule-based personalised roadmap → study curated topics and resources → take quizzes and track completion → view progress. AI mentorship, challenge practice and analytics are added in later phases of the same roadmap.
- **Approved technologies:** JavaScript everywhere; React.js; Node.js LTS; Express.js; PostgreSQL; Prisma; REST API; JWT + bcrypt; Git + GitHub. Build tooling, testing stack, AI provider and deployment target are **proposed, not finalised** — see [DECISIONS.md](docs/DECISIONS.md) (`D03`, `D08`, `D13`, `D16`).
- **Current task:** The documentation package is complete. The next task is Phase 1 foundation work (repository structure, tooling, Prisma schema and health endpoint) **only after the project owner approves the open questions**. Do not implement features ahead of the roadmap.
- **Out of scope (MVP):** In-browser code execution/judge, mobile native apps, TypeScript/Python/FastAPI/MongoDB, live video courses, payments, social features, and a finalised AI vendor lock-in.
- **Open question:** Which AI provider/model (external API vs local model), which deployment host, whether to include an in-browser code runner later, and which open-source licence to use. See [PROGRESS.md](docs/PROGRESS.md#known-blockers-and-issues).

Read [progress](docs/PROGRESS.md) and [requirements](docs/REQUIREMENTS.md). Before editing, restate the task and flag missing information. Refresh this brief when priorities change.

---

## 1. Project background

The AI-Powered Personalised Learning Ecosystem is a student project with the goal of building a **free and open-source** learning platform. It addresses a well-known problem among self-learners: abundant but fragmented educational content with no clear sequence, no practice loop and no reliable progress measurement.

The project is currently at the **documentation and architecture-planning stage**. No application source code exists in the project folder yet. The ten Markdown files in this repository are the authoritative planning artefacts.

## 2. Problem being solved

Learners do not know what to learn first, where to find trustworthy free material, in what order to study it, how to practise, how to test themselves, or how to measure progress. They juggle multiple platforms and often abandon goals because the path is unclear.

The platform replaces this fragmentation with one guided workflow: **assess → plan → learn → practise → assess → review → adapt**.

## 3. Target audience

- Absolute beginners entering software/IT.
- College students learning programming and computer-science fundamentals.
- Self-taught developers.
- Developers adding a new technology to their skill set.
- Candidates preparing for technical interviews (DSA and quizzes).

The primary user role is **learner**; a secondary **administrator** role manages curated content. Detailed personas are in [REQUIREMENTS.md](docs/REQUIREMENTS.md#user-personas).

## 4. Product vision

A free, open-source, web-first ecosystem that delivers personalised, structured and adaptive technical-learning journeys, combining roadmaps, curated resources, practice, assessments, AI mentorship, progress analytics and project work.

The MVP deliberately prioritises a **realistic, working core journey** over implementing every idea. Personalisation starts with transparent rules and is later enhanced by AI.

## 5. Core functionalities

Requirement IDs are defined once in [REQUIREMENTS.md](docs/REQUIREMENTS.md) and reused in [ARCHITECTURE.md](docs/ARCHITECTURE.md) and [ROADMAP.md](docs/ROADMAP.md).

1. **Accounts and profiles** (`F01`–`F04`): registration, JWT login/logout, learner profile with goals/level/time, password change.
2. **Onboarding and roadmaps** (`F05`–`F08`): goal assessment, rule-based personalised roadmap, customisation, roadmap progress.
3. **Structured content** (`F09`–`F13`): path catalogue, stages/topics/prerequisites, curated resources, completion tracking, admin content CRUD.
4. **Practice and assessment** (`F14`–`F17`): challenge catalogue with hints and external links, self-reported solve status, MCQ quizzes, scoring and history.
5. **AI assistant** (`F18`–`F21`): mentor chat, concept explanations, knowledge-gap analysis, AI-assisted roadmap generation — all through a provider-agnostic adapter.
6. **Progress and projects** (`F22`–`F25`): dashboard, activity/streak tracking, weak-area analytics, project recommendations.
7. **Access and data** (`F26`–`F27`): role-based access control; planned account-data export/deletion.

## 6. Technology stack and constraints

### Mandated stack

- **Language:** JavaScript only for application code (no TypeScript, Python, FastAPI or MongoDB as primary technologies).
- **Frontend:** React.js.
- **Backend:** Node.js + Express.js.
- **Database:** PostgreSQL with Prisma ORM.
- **API:** REST, versioned at `/api/v1`, JSON request/response bodies.
- **Auth:** JWT + bcrypt.
- **Version control:** Git + GitHub.

### Proposed (not yet finalised) choices

- Vite as the React build tool (`D03`).
- Monorepo with `client/` and `server/` (`D02`).
- Zod for request validation (`D12`).
- Vitest + React Testing Library + Supertest (`D13`).
- CSS Modules + design tokens for styling (`D14`).
- Provider-agnostic AI adapter (`D08`).
- Rule-based roadmap engine before AI generation (`D09`).
- Deployment host and CI pipeline (`D16`).

### Hard constraints

- Do not introduce TypeScript, Python, FastAPI or MongoDB.
- Do not select a specific AI vendor in code or documentation as if it were final; keep the adapter boundary.
- Do not add dependencies without explaining the need and receiving approval (see [AGENTS.md](AGENTS.md)).
- Do not commit secrets, `.env` files, API keys or personal data.
- Do not claim features are implemented, tested or deployed without evidence.
- Keep all documentation internally consistent: requirement IDs, decision IDs, stack names and phase numbers must match across files.

## 7. MVP scope

The MVP is the smallest **complete, demonstrable** learning loop:

1. A learner can register, log in and maintain a profile (`F01`–`F04`).
2. A learner completes onboarding and receives a rule-based roadmap chosen from curated templates (`F05`, `F06`).
3. A learner can browse the path, its stages/topics and curated resources (`F09`–`F11`).
4. A learner can mark topics/resources complete and see roadmap progress (`F08`, `F12`).
5. A learner can take at least one topic quiz, receive a score and review explanations (`F16`, `F17`).
6. A learner can see roadmap completion and the next topic (`F08`); the full progress dashboard (`F22`) follows in Phase 7.
7. An administrator can manage path/topic/resource content (`F13`, `F26`).

Challenges (`F14`–`F15`), the AI assistant (`F18`–`F21`), streaks/analytics/projects (`F23`–`F25`) and account-data management (`F27`) are scheduled in later phases of the same eight-phase plan.

## 8. Out-of-scope features (for the MVP)

- In-browser code compilation/execution and automated code judging.
- Native mobile applications (responsive web first; PWA considered later).
- Live video streaming, webinars or built-in video hosting.
- Payments, paid courses, subscriptions or marketplace payouts.
- Social networks, direct messaging between learners, leaderboards at launch.
- Multi-language content beyond English (internationalisation structure may be considered).
- TypeScript/Python/FastAPI/MongoDB rewrites.
- Any AI feature that requires committing to one vendor before the adapter and data contract are proven.

These may be revisited after the MVP based on evidence; see [ROADMAP.md](docs/ROADMAP.md#later-versions-and-deferred-items).

## 9. Current development priorities

1. **Finalise open questions** with the project owner (AI provider strategy, deployment target, licence, code-runner decision).
2. **Phase 1:** create the `client/` + `server/` foundation, ESLint/Prettier, environment template, Prisma schema for the core entities, initial migration and seed data, and a `/api/v1/health` endpoint.
3. **Phase 2:** authentication and user management with tests.
4. **Phase 3:** content model, seed data and read APIs for paths/resources, plus admin content management.
5. Keep documentation and code in sync; update [PROGRESS.md](docs/PROGRESS.md) after every verified milestone.

## 10. Open questions

1. Which AI integration will be used first: a hosted LLM API (which provider?) or a locally hosted model? What is the acceptable cost and latency?
2. Where will the app and PostgreSQL database be deployed for the academic demo (candidate platforms are listed in `D16`)?
3. Will the MVP include any code-execution capability, or are curated challenges with external practice links sufficient?
4. Which open-source licence should be published (MIT proposed)?
5. How much curated content must be seeded for the demo (minimum: one complete technology path, e.g. JavaScript fundamentals)?
6. Should email-based password reset be included, given that an email service is not yet selected? (Current plan: password change only in the MVP; reset deferred.)
7. Is the project intended to remain a single-student submission or become a team/open-source repository? This affects branch protection and review rules.

When an open question is resolved, update the relevant decision record in [DECISIONS.md](docs/DECISIONS.md), the requirements if scope changes, and [PROGRESS.md](docs/PROGRESS.md).
