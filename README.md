                                                                                # AI-Powered Personalised Learning Ecosystem

A free and open-source web platform that helps people learn technical skills through **personalised, structured and adaptive learning journeys**.       

The platform combines curated learning paths, high-quality free resources, coding practice, quizzes, progress analytics and an AI learning mentor in one place, so self-learners no longer have to assemble their own curriculum across many unrelated websites.

> **Repository status (31 December 2026):** This repository currently contains the completed project documentation package only. The application has **not** been implemented, tested or deployed yet. See [docs/PROGRESS.md](docs/PROGRESS.md) for the honest progress report.

---

## Table of contents

- [Overview](#overview)
- [Problem statement](#problem-statement)
- [Proposed solution](#proposed-solution)
- [Objectives](#objectives)
- [Target audience](#target-audience)
- [Core features](#core-features)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Documentation](#documentation)
- [Project status](#project-status)
- [Contributing](#contributing)
- [Licence](#licence)

---

## Overview

Students and self-taught developers have access to more learning material than ever, but most of it is unstructured. A beginner searching for "how to learn web development" receives thousands of links with no clear order, no prerequisites, no practice plan and no way to know whether they are making progress.

This project proposes a **unified learning ecosystem** that turns scattered resources into a guided journey:

1. The learner states their goal, current level and available time.
2. The system places them on a structured roadmap with ordered stages, topics and curated free resources.
3. The learner studies resources, completes quizzes and attempts coding/DSA challenges.
4. Progress, quiz scores and challenge activity are recorded.
5. An AI learning assistant explains concepts, answers questions and highlights knowledge gaps.
6. Recommendations adapt as the learner performs, and real-world projects are suggested to apply skills.

The product is **web-first**, uses **JavaScript across the entire stack**, and starts with a realistic MVP rather than attempting every idea at once.

## Problem statement

Students and self-learners frequently face the following problems:

- They do not know **where to start** when learning a technology.
- They struggle to find **reliable, high-quality and free resources**.
- They do not understand the correct **learning sequence and prerequisites**.
- They cannot easily find relevant **coding exercises and practice questions**.
- They have no reliable way to identify their **knowledge gaps and weak areas**.
- They lack **structured learning paths** and clear milestones.
- They find it hard to **track progress and maintain consistency**.
- They must constantly switch between tutorial sites, video platforms, practice judges, quiz tools and project ideas.

The impact is wasted time, abandoned learning goals and gaps in foundational knowledge.

## Proposed solution

A single web application that provides:

1. **Personalised learning roadmaps** based on goals, current knowledge and weekly time.
2. **Structured learning paths** for multiple technologies and domains, organised into stages and topics.
3. **Curated learning resources** (articles, videos, documentation and courses) with quality and cost labels.
4. **Coding practice and DSA challenges**, including hints and links to external judges for the MVP.
5. **Quizzes and assessments** with instant scoring and explanations.
6. An **AI-powered learning assistant and mentor** for explanations, guidance and gap analysis.
7. **Progress tracking and analytics**, including completion, streaks and weak-topic views.
8. **Adaptive recommendations** driven initially by rules and later enhanced by AI.
9. **Real-world project recommendations** matched to the learner's path and level.
10. **Knowledge-gap identification** from quiz, challenge and roadmap data.

The AI layer is intentionally **provider-agnostic**: it may use an external LLM API or a locally hosted model, and no specific provider is selected yet.

## Objectives

### Product objectives

- Give a beginner a clear, ordered path from "I want to learn X" to "I can build a project with X".
- Reduce time spent searching for and evaluating resources.
- Combine learning, practice, assessment and reflection in one workflow.
- Make personalisation practical even before advanced AI features are available.
- Keep all core learning content accessible and free where legally possible.

### Engineering objectives

- Use one language (**JavaScript**) across frontend and backend.
- Build a maintainable, layered codebase that students can understand and extend.
- Use a relational database with a clear schema and versioned migrations.
- Keep the AI integration behind a small adapter interface so providers can change.
- Deliver the MVP in the eight phases described in [docs/ROADMAP.md](docs/ROADMAP.md).
- Document every significant architectural choice in [docs/DECISIONS.md](docs/DECISIONS.md).

## Target audience

| Audience | Primary need |
|---|---|
| Absolute beginners entering technical fields | A clear starting point and ordered path |
| College students learning programming and CS fundamentals | Structured topics, practice and exam-style quizzes |
| Self-taught developers | Curated resources, gap analysis and progress tracking |
| Developers learning a new technology | Fast onboarding path and advanced topics |
| Interview candidates | DSA practice, quizzes and weak-area identification |
| Educators and content contributors (later) | Ability to review and improve curated content |

The MVP primarily serves **independent learners**. Administrator features are limited to managing curated content.

## Core features

The full, testable requirement list lives in [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md). The headline feature groups are:

- **Accounts and profiles** — registration, login with JWT, learner profile with goals and experience level (`F01`–`F04`).
- **Onboarding and personalised roadmaps** — goal/skill questionnaire, rule-based roadmap generation, customisation and roadmap progress (`F05`–`F08`).
- **Structured content** — browsable learning paths, stages, topics, prerequisites and curated resources (`F09`–`F13`).
- **Practice and assessment** — challenge catalogue with hints and progress tracking, plus topic quizzes with scoring and history (`F14`–`F17`).
- **AI learning assistant** — mentor chat, concept explanations, knowledge-gap analysis and AI-assisted roadmap generation (`F18`–`F21`).
- **Progress and projects** — dashboard, activity streaks, performance analytics and project recommendations (`F22`–`F25`).
- **Access control** — learner and administrator roles (`F26`), with account-data management planned (`F27`).

## Technology stack

JavaScript is used throughout. TypeScript, Python, FastAPI and MongoDB are **not** part of the planned stack.

| Layer | Technology | Status |
|---|---|---|
| Frontend | React.js (current stable release) | Selected |
| Frontend build tool | Vite | Proposed — see [D03](docs/DECISIONS.md) |
| Backend runtime | Node.js LTS | Selected |
| Backend framework | Express.js | Selected |
| Language | JavaScript (ES2022+) | Selected |
| Database | PostgreSQL | Selected |
| ORM | Prisma | Selected |
| API style | REST API, versioned under `/api/v1` | Selected |
| Authentication | JWT access tokens + bcrypt password hashing | Selected; refresh strategy proposed |
| Version control | Git + GitHub | Selected |
| AI integration | Provider-agnostic adapter (external LLM API or local model) | Proposed — see [D08](docs/DECISIONS.md) |
| Testing | Vitest, React Testing Library, Supertest | Proposed — see [D13](docs/DECISIONS.md) |
| Deployment | Not finalised; Vercel/Netlify + a Node host are candidates | Proposed — see [D16](docs/DECISIONS.md) |

Detailed rationale, alternatives and limitations are documented in [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Project structure

### Current repository contents

Only the documentation package exists today:

```text
AI-POWERED-LEARNING-SYSYTEM/
├── README.md
├── AI_CONTEXT.md
├── AGENTS.md
└── docs/
    ├── REQUIREMENTS.md
    ├── ARCHITECTURE.md
    ├── TECH_STACK.md
    ├── BEST_PRACTICES.md
    ├── ROADMAP.md
    ├── DECISIONS.md
    └── PROGRESS.md
```

### Planned application structure (not yet created)

The intended Phase 1 layout is a single repository with separate `client/` and `server/` applications (the root folder name below matches this project folder):

```text
AI-POWERED-LEARNING-SYSYTEM/
├── client/                 # React + Vite frontend
│   └── src/
│       ├── api/            # HTTP client and endpoint functions
│       ├── components/      # Reusable UI components
│       ├── features/       # Feature modules (auth, roadmap, quiz, ai...)
│       ├── hooks/
│       ├── pages/
│       └── context/        # Auth and app state
├── server/                 # Node.js + Express backend
│   ├── prisma/             # schema.prisma, migrations, seed data
│   └── src/
│       ├── config/         # Environment and configuration
│       ├── routes/         # Express route definitions
│       ├── controllers/    # Request/response handling
│       ├── services/       # Business logic
│       ├── repositories/   # Database access via Prisma
│       ├── middleware/     # Auth, validation, errors, rate limiting
│       ├── ai/             # Provider-agnostic AI adapter
│       └── utils/
├── docs/                   # Project documentation (this folder)
├── README.md
├── AI_CONTEXT.md
└── AGENTS.md
```

This structure is a **proposal** recorded as [D02](docs/DECISIONS.md); it will be created during Phase 1.

## Getting started

### Reading the documentation

No installation is required to review the documentation. Open the files in any Markdown viewer, or start with [Documentation](#documentation) below.

### Application development setup (planned — not runnable yet)

The application does not exist yet, so there are **no working install or run commands**. The following is the intended setup for Phase 1 and must be verified before it is copied into a quick-start guide:

1. Install [Node.js](https://nodejs.org/) LTS and [PostgreSQL](https://www.postgresql.org/) (version 14 or newer).
2. Clone the repository and create a dedicated project folder.
3. In `server/`: install dependencies, copy the environment template to `.env`, set `DATABASE_URL` and JWT/AI variables, run Prisma migrations and seed scripts, then start the API in development mode.
4. In `client/`: install dependencies and start the Vite development server.
5. Open the printed local URL and confirm the frontend can reach `/api/v1/health`.

Exact commands, environment variable names and verified versions will be added to this README and to [docs/PROGRESS.md](docs/PROGRESS.md) only after Phase 1 work is actually completed and tested.

> **Git note:** The project folder currently lives inside a home-directory Git repository on this machine. Before committing project work, either initialise a dedicated repository inside the project folder or use path-scoped `git add` commands. Do **not** run `git add .` from the home directory. This is tracked as an open issue in [docs/PROGRESS.md](docs/PROGRESS.md#known-blockers-and-issues).

## Documentation

| Document | Purpose |
|---|---|
| [AI_CONTEXT.md](AI_CONTEXT.md) | Short, complete context brief for AI coding assistants and new contributors |
| [AGENTS.md](AGENTS.md) | Rules and conventions for AI coding agents working in this repository |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | Personas, user stories, functional and non-functional requirements, acceptance criteria |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Proposed system architecture, data model, workflows and data flow |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | Technology choices, rationale, alternatives and limitations |
| [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md) | Coding, security, testing, Git and documentation practices |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Eight-phase development plan with tasks, IDs and dependencies |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Architecture and product decision log (D01–D16) |
| [docs/PROGRESS.md](docs/PROGRESS.md) | Honest current progress, blockers and next steps |

## Project status

- **Current phase:** Phase 0 — project documentation and planning (complete).
- **Application code:** Not started.
- **Tests, CI, deployment:** Not started.
- **Documentation:** All ten required Markdown files are complete for academic review.
- **Next milestone:** Phase 1 — project foundation, repository structure, tooling and database schema, as defined in [docs/ROADMAP.md](docs/ROADMAP.md#phase-1-project-foundation-and-setup).

No feature should be described as implemented until working code, tests and evidence exist.

## Contributing

The project is intended to be free and open-source. Contribution guidelines will be added with the first code milestone. In the meantime:

- Read [AGENTS.md](AGENTS.md) before using an AI coding assistant.
- Discuss architecture changes before adding dependencies.
- Keep requirement IDs (`Fxx`), decision IDs (`Dxx`) and documentation in sync with code changes.
- Never commit secrets, `.env` files or personal data.

## Licence

The open-source licence has **not been finalised**. MIT is the leading candidate because it is simple and permissive; the choice is recorded as an open question in [docs/DECISIONS.md](docs/DECISIONS.md) and [docs/PROGRESS.md](docs/PROGRESS.md). A `LICENSE` file will be added before the first public code release.
