# Requirements

> This document is the single source of truth for functional requirement IDs (`F01`–`F27`) and non-functional quality IDs (`N01`–`N12`). The same IDs are referenced in [ARCHITECTURE.md](ARCHITECTURE.md), [ROADMAP.md](ROADMAP.md) and [PROGRESS.md](PROGRESS.md).
>
> **Status note:** These are *planned* requirements for a system that has not been built. "Must" describes the intended behaviour, not current behaviour.

## Problem

### Observed problem

Learners entering technical fields face a fragmented journey: they search for a technology, receive thousands of unordered links, cannot tell which resources are current or free, do not know the prerequisites, cannot find matching exercises, and have no way to measure whether they have understood the material. They move between tutorial sites, video platforms, coding judges, quiz tools and spreadsheets, and many abandon their goals.

### Assumptions (to validate)

- Learners prefer a **structured path with choices** over either a single rigid curriculum or a completely open catalogue.
- Curated free resources are sufficient for an MVP; paid partnerships are not required.
- Rule-based personalisation (goal + level + time) is useful before AI personalisation is available.
- For the MVP, learners accept external coding-practice links in place of an in-browser judge.
- A responsive web application is the correct first platform; native mobile apps are not expected by the initial users.

These assumptions should be checked with real learners during and after the MVP. They are not yet supported by user research.

## User personas

| Persona | Description | Goals | Main frustrations |
|---|---|---|---|
| **Beginner Bina** | First-year college student, no programming background | Start programming with a clear order; pass introductory exams | Does not know where to start; overwhelmed by choices and jargon |
| **Self-learner Sam** | Self-taught developer changing careers | Build job-ready skills and a project portfolio | Tutorial hell; no feedback; cannot identify weak areas |
| **Interview candidate Ira** | Final-year student preparing for technical interviews | Practise DSA and quizzes; measure readiness | Scattered problem lists; no structured revision; no progress data |
| **Upskilling Dev Dana** | Working developer learning a new stack | Learn a new technology efficiently without irrelevant basics | Generic paths that assume nothing or assume too much |
| **Administrator Ari** | Student contributor who curates content | Publish and maintain accurate paths, resources and quizzes | No simple tooling to update content without editing code |

The primary persona for the MVP is **Beginner Bina**, with **Self-learner Sam** and **Administrator Ari** as secondary.

## Functional requirements

Each requirement includes a user story, Given/When/Then acceptance criteria where behaviour can be observed, and a failure/permission case. Requirements are grouped by product area.

### A. Accounts, authentication and profiles

#### F01 — User registration

**Story:** As a visitor, I want to create an account with my name, email and password so that I can save my learning progress.

- Given a visitor on the registration page, when they submit a valid name, unused email address and a password of at least 8 characters, then the system creates a user with role `learner`, stores only a bcrypt password hash, and returns `201` with the public user profile (never the password hash).
- Given an email that is already registered, when the form is submitted, then the system returns `409` with a field-level error and creates no duplicate account.
- **Failure case:** An invalid email format, empty name or short password returns `400` with field-specific messages and creates no user.

#### F02 — User login, logout and session

**Story:** As a registered learner, I want to log in and out securely so that my progress is tied to my account and my session is protected.

- Given a registered user with correct credentials, when they log in, then the system returns a signed JWT access token and the public user profile.
- Given a request to a protected endpoint with a missing, malformed or expired token, when it reaches the server, then the system returns `401` and performs no action.
- Given a logged-in user, when they log out on a device, then the client discards its token; if server-side refresh tokens are implemented (`D07`), the corresponding refresh token is revoked.
- **Failure case:** Wrong email or password returns `401` with a generic "invalid credentials" message that does not reveal whether the email exists. Repeated failed attempts are rate-limited (`N03`).

#### F03 — Learner profile and learning preferences

**Story:** As a learner, I want to maintain my experience level, goals, known topics and weekly study time so that my roadmap matches my situation.

- Given an authenticated learner, when they update their profile with a valid level (`beginner`, `intermediate`, `advanced`), goal, known topics and weekly hours, then the changes are saved and returned.
- Given another user's profile ID, when a learner attempts to read or modify it, then the system denies access (`403` or `404`) and returns no private data.
- **Failure case:** An unsupported level value or non-numeric weekly hours returns `400` with validation details.

#### F04 — Change password

**Story:** As a logged-in learner, I want to change my password so that I can keep my account secure.

- Given an authenticated learner who supplies the correct current password and a valid new password, when they submit the change, then the system replaces the bcrypt hash and confirms success.
- Given an incorrect current password, when submitted, then the system returns `400`/`403` and does not change the password.
- **Failure case:** The new password must differ from the old one and meet the same strength rules as registration. Forgotten-password email reset is **deferred** because no email service is selected.

### B. Onboarding and personalised roadmaps

#### F05 — Onboarding assessment

**Story:** As a new learner, I want to answer a short assessment about my goal, level and available time so that the system can plan a suitable roadmap.

- Given a newly registered user, when they complete the onboarding questions (target goal, current level, known technologies, weekly hours), then the responses are saved and their onboarding status becomes complete.
- Given a user who has not completed onboarding, when they request roadmap generation, then the system responds with a clear `409`/`400` state instructing the client to complete onboarding first.
- **Failure case:** Submitting an assessment with no goal or an out-of-range weekly-hours value returns `400` and saves nothing.

#### F06 — Personalised roadmap generation (rule-based MVP)

**Story:** As an onboarded learner, I want the system to generate a personalised roadmap from curated templates so that I know exactly what to study and in what order.

- Given a completed assessment and at least one published roadmap template matching the goal and level, when the learner requests a roadmap, then the rule engine selects the best-matching template, creates an active `UserRoadmap` enrollment, and returns its ordered stages and topics.
- Given the learner already has an active roadmap, when they request generation again without choosing "regenerate", then the system returns the existing roadmap instead of creating a duplicate.
- Given no template matches the assessment, when generation is requested, then the system returns a structured "no matching roadmap" result and suggests browsing the catalogue (`F09`); it must not fail with a server error.
- **Failure case:** A template with no published stages/topics is treated as unavailable and is not selected.

#### F07 — Roadmap customisation

**Story:** As a learner, I want to adjust my roadmap by setting a target date, skipping or restoring topics, and updating my goal so that the plan fits my pace without breaking its structure.

- Given an active roadmap, when the learner sets a target completion date or skips/restores a topic, then the change is saved against their enrollment and reflected in progress calculations.
- Given the learner changes their goal or level and chooses "regenerate", when confirmed, then a new active roadmap is created and the previous one is retained as history (not physically deleted).
- **Failure case:** A learner cannot customise another learner's roadmap; invalid dates (for example in the past) return `400`.

#### F08 — Roadmap progress view

**Story:** As a learner, I want to see how much of my roadmap I have completed and what stage I am on so that I stay motivated and know what is next.

- Given an active roadmap with topic/resource progress, when the roadmap is opened, then the system returns completion counts, percentage, current stage and the next incomplete topic.
- Given a newly created roadmap with no progress, then completion is `0%` and the first topic is suggested as next.
- **Failure case:** Progress calculations must ignore skipped topics according to a documented rule (skipped topics are excluded from the denominator or shown separately; the chosen rule is recorded in `ARCHITECTURE.md`).

### C. Learning content: paths, topics and resources

#### F09 — Browse and search learning paths

**Story:** As a visitor or learner, I want to browse and search published learning paths by domain, level or keyword so that I can discover what to learn.

- Given published paths exist, when a user opens the catalogue with optional `search`, `level` and `domain` query parameters, then the system returns a paginated list containing only published paths.
- Given a search keyword that matches no path, then the system returns an empty list with a clear empty-state response, not an error.
- **Failure case:** Pagination parameters outside allowed ranges are corrected or rejected with `400` according to the documented API contract.

#### F10 — View path stages, topics and prerequisites

**Story:** As a learner, I want to open a path and see its ordered stages, topics and prerequisites so that I understand the learning sequence.

- Given a published path, when its detail page is requested, then the system returns stages in order, topics within each stage in order, prerequisite topic references and resource counts.
- Given an unpublished or archived path, when requested by a non-admin, then the system returns `404`.
- **Failure case:** A path whose prerequisite data is inconsistent must be reported in logs and rendered without breaking the whole page.

#### F11 — View curated resources for a topic

**Story:** As a learner, I want to see curated free resources for each topic so that I do not have to search the web myself.

- Given a topic with resources, when the topic is opened, then resources are listed with title, type (article/video/documentation/course), provider, estimated minutes and free/paid label, ordered by the curator's order.
- Given a topic with no resources yet, then the UI shows an honest empty state ("resources are being curated") rather than fake links.
- **Failure case:** External links open safely with `rel="noopener noreferrer"`; the platform does not proxy third-party content in the MVP.

#### F12 — Mark topics and resources complete

**Story:** As a learner, I want to mark resources and topics complete so that my progress and streak stay accurate.

- Given an authenticated learner viewing an item in their active roadmap, when they toggle completion, then the system creates or updates the corresponding progress record idempotently and records an activity event.
- Given a double-click or repeated request for the same completion, then the end state remains "completed" with no duplicate progress rows.
- **Failure case:** A learner cannot write progress for an item outside their enrollment or for another user; such requests return `403`/`404`.

#### F13 — Administrator content management

**Story:** As an administrator, I want to create, update, archive and order paths, stages, topics and resources so that content stays accurate without code changes.

- Given an authenticated administrator, when they submit valid content data, then the system persists it and makes it visible according to its publish state.
- Given a learner token, when it calls a content-mutation endpoint, then the system returns `403`.
- **Failure case:** Deleting content that already has learner progress must be blocked or replaced by archiving, so historical progress is preserved. Invalid URLs, duplicate slugs and missing required fields return `400`.

### D. Coding practice and assessments

#### F14 — Browse and filter coding/DSA challenges

**Story:** As a learner, I want to browse coding and DSA challenges filtered by topic and difficulty so that I can practise skills in the right order.

- Given published challenges, when the catalogue is opened with optional topic, difficulty and search filters, then the system returns a paginated list with title, difficulty, topic tags and the learner's status when authenticated.
- Given no challenges match a filter, then an empty state is shown.
- **Failure case:** Draft challenges are invisible to learners and unauthenticated users.

#### F15 — Challenge detail, hints and self-reported progress

**Story:** As a learner, I want to read a challenge statement, constraints and hints, then record that I attempted or solved it (often on an external judge) so that my practice history is tracked.

- Given a published challenge, when opened, then the system shows the statement, examples, constraints, hints and an optional external practice URL.
- Given an authenticated learner, when they mark a challenge as `attempted` or `solved` with optional notes, then the status is saved and shown on the catalogue and analytics.
- **Failure case:** The MVP does **not** execute code; the interface must not imply in-browser judging. Invalid status values return `400`, and users cannot modify another user's challenge progress.

#### F16 — Take a topic quiz

**Story:** As a learner, I want to answer multiple-choice quiz questions for a topic so that I can test my understanding immediately.

- Given a published quiz with questions, when a learner starts an attempt, then the system creates an attempt record and returns questions **without correct answers or explanations**.
- Given the learner submits answers, when the submission is valid, then the server scores it and persists the attempt and answers in one transaction.
- **Failure case:** Submitting a quiz with missing answers is accepted only if the quiz allows partial answers; otherwise `400` identifies missing questions. A quiz with no questions cannot be started.

#### F17 — Quiz scoring, explanations and history

**Story:** As a learner, I want to see my score, correct answers and explanations after submitting, and review past attempts so that I can learn from mistakes.

- Given a submitted attempt, when the result is requested by its owner, then the system returns the score, per-question correctness, correct option and explanation.
- Given a learner requests another user's attempt, then the system returns `403`/`404`.
- **Failure case:** If scoring fails after submission, the transaction is rolled back and the learner can safely resubmit; no half-scored attempt is shown.

### E. AI learning assistant

#### F18 — AI mentor chat

**Story:** As a learner, I want to chat with an AI mentor about my learning path so that I can get immediate guidance.

- Given an authenticated learner, when they send a message in a chat session, then the backend calls the provider-agnostic AI adapter, persists the user and assistant messages, and returns the reply.
- Given the AI provider times out or is unavailable, then the system returns a friendly, retryable error and does not save a fake assistant reply.
- **Failure case:** Chat is rate-limited per user; messages exceeding the configured length are rejected with `400`. Learners can access only their own sessions.

#### F19 — AI concept explanation

**Story:** As a learner, I want to request a simple explanation of a concept, optionally at my level, so that I can understand difficult topics.

- Given a topic or free-text concept, when the learner requests an explanation, then the AI service returns a structured explanation (for example summary, example, common mistakes) through the adapter.
- Given the AI service is disabled or unconfigured, then the API returns `503` with a clear message and the rest of the application remains usable.
- **Failure case:** The system must not include passwords, tokens or unnecessary personal data in prompts (`N10`).

#### F20 — Knowledge-gap analysis and adaptive recommendations

**Story:** As a learner, I want the system to identify weak topics from my quizzes, challenges and progress and recommend what to revise so that my study time targets real gaps.

- Given sufficient data (at least one completed quiz or several progress events), when analysis is requested, then the rule engine computes per-topic mastery signals and returns weak topics with recommended resources; an AI-generated narrative may be added through the adapter.
- Given insufficient data, then the system returns an "insufficient data" state with a suggestion to complete a quiz or topic instead of inventing gaps.
- **Failure case:** AI narrative failure must not discard the rule-based results; the deterministic recommendations are returned with a note that the narrative is unavailable.

#### F21 — AI-assisted roadmap generation

**Story:** As a learner, I want an optional AI-generated roadmap draft for goals not covered by curated templates so that I still receive guidance.

- Given a goal with no curated template, when the learner requests AI generation, then the AI adapter returns a structured roadmap draft (stages and topics) that is clearly labelled **AI-generated and unverified**.
- Given the AI returns malformed data, then the backend validates the structure, rejects it safely and offers the curated catalogue instead.
- **Failure case:** An AI draft is not silently treated as administrator-curated content; the learner explicitly confirms it before it becomes an active roadmap. This enhances, but does not replace, `F06`.

### F. Progress, analytics and real-world projects

#### F22 — Progress dashboard

**Story:** As a learner, I want a dashboard summarising my roadmap completion, recent activity and next steps so that I can resume learning quickly.

- Given an authenticated learner, when the dashboard is opened, then it returns roadmap progress, completed topics/resources, quiz average, challenge counts and a "continue learning" target.
- Given a new user with no activity, then the dashboard shows onboarding/empty-state guidance instead of zeros that look like an error.
- **Failure case:** Dashboard widgets must degrade independently; a failure in one statistics query must not blank the whole page.

#### F23 — Learning activity log and consistency streak

**Story:** As a learner, I want my learning activity and streak recorded so that I can maintain consistency.

- Given a completion, quiz submission or challenge status change, when the action succeeds, then an `ActivityEvent` is recorded with type and timestamp.
- Given activity on consecutive days, when the streak is computed, then the current streak count is returned using the documented day boundary (user timezone if available, otherwise server date).
- **Failure case:** Duplicate events from retries must not inflate the streak; event creation should be idempotent where the originating action is idempotent.

#### F24 — Performance analytics and weak-area view

**Story:** As a learner, I want charts and summaries of my quiz and challenge performance over time so that I can see improvement and weak areas.

- Given recorded attempts and progress, when analytics are requested, then the system returns quiz scores over time, challenge counts by difficulty and topic-level mastery.
- Given no records, then charts show empty states with guidance.
- **Failure case:** Analytics endpoints return only the authenticated user's data; query parameters cannot select another user.

#### F25 — Real-world project recommendations

**Story:** As a learner, I want project ideas matched to my roadmap and level so that I can practise building real things.

- Given curated projects mapped to skills and levels, when the projects page is opened, then the learner sees matching projects with description, required skills and suggested roadmap stage.
- Given an authenticated learner, when they mark a project as interested, in progress or completed, then the status is saved.
- **Failure case:** Projects with external repository links are treated as external resources; the MVP does not host project code. AI-generated project ideas are a future enhancement.

### G. Access control and account data

#### F26 — Role-based access control

**Story:** As the system, I want learner and administrator roles enforced on every endpoint so that content and user data are protected.

- Given a learner token, when accessing learner resources, then access is limited to that learner's own data; when accessing admin endpoints, access is denied with `403`.
- Given an administrator token, when accessing content-management endpoints, then the request is authorised and audited through normal logging.
- **Failure case:** Missing or invalid tokens produce `401`; valid tokens with insufficient role produce `403`; the system never relies on hidden UI buttons alone for security.

#### F27 — Account data export and deletion (planned, post-MVP)

**Story:** As a learner, I want to export my data and delete my account so that I retain control over my information.

- Given an authenticated learner, when they request an export, then the system produces a JSON file containing their profile, roadmaps, progress, attempts and chat metadata.
- Given a confirmed deletion request, then the account is deactivated and personal identifiers are removed or anonymised while aggregate content integrity is preserved.
- **Failure case:** Deletion requires re-authentication or confirmation; the system must not delete content records that other learners' progress depends on without an anonymisation strategy.

## Quality requirements (non-functional)

| ID | Category | Requirement and target | How it will be measured |
|---|---|---|---|
| N01 | Performance | Non-AI API endpoints should respond within a p95 of 500 ms on a modest local dataset (hundreds of topics/resources) under 50 concurrent users. AI endpoints are provider-bound; target a response within 15 s or stream progress. | Load script (for example autocannon/k6) added after Phase 1; browser network timings for key screens. |
| N02 | Reliability | The system must handle invalid input, database errors and AI-provider failures without crashing or corrupting progress. MVP runs as a single Node process; a 99% availability target applies only after deployment and is not currently measured. | Integration tests for failure paths; manual fault checks; uptime monitoring after deployment. |
| N03 | Security | bcrypt cost factor at least 10 (12 preferred); short-lived signed JWTs; HTTPS in production; rate limiting on auth and AI routes; security headers; input validation on every write. | Auth/security tests, dependency audit (`npm audit`), manual review against OWASP Top 10. |
| N04 | Privacy | Collect only data needed for the learning loop; never store plain-text passwords; never send secrets or unnecessary personal data to AI providers; provide export/deletion (`F27`) before public release. | Schema review, prompt review, privacy policy before public launch (open question). |
| N05 | Usability & accessibility | Responsive layout from 360 px to 1920 px; keyboard-operable flows; labelled controls; sufficient colour contrast; target WCAG 2.1 AA and Lighthouse accessibility score of at least 90. | Keyboard walkthrough, Lighthouse, optional axe-core checks. |
| N06 | Compatibility | Support the latest two stable versions of Chrome, Edge, Firefox and Safari; core flows must work at common mobile and desktop widths. | Manual cross-browser checklist after MVP screens exist. |
| N07 | Maintainability | Layered architecture (routes/controllers/services/repositories); ESLint and Prettier; documented modules; no unexplained dead code; docs updated with code changes. | Code review checklist; lint pass; documentation review. |
| N08 | Testability | Core business logic (roadmap selection, scoring, progress, gap rules) must have unit tests; auth, quiz submission and progress endpoints must have integration tests. Aspirational target: at least 70% line coverage in `services/`. No coverage claim is made today. | Vitest/Jest coverage report once configured; CI (proposed) enforces a minimum later. |
| N09 | Portability | All environment-specific values come from environment variables; the app must run locally with PostgreSQL and a documented `.env.example`; containerisation is optional and proposed. | Fresh-setup walkthrough following the README after Phase 1. |
| N10 | AI safety | AI calls go through one adapter with timeout, rate limiting and error handling; AI output is labelled as generated and not guaranteed correct; prompts exclude secrets; malformed AI output is validated. | Adapter tests with a mocked provider; failure-injection checks. |
| N11 | Observability | Structured server logs with request identifiers; errors logged without passwords, tokens or full prompts; basic request logging. | Manual log inspection during testing. |
| N12 | Data integrity | Relationships, unique constraints and cascading/archive rules are enforced in Prisma/PostgreSQL; multi-write operations use transactions; migrations are versioned. | Schema review; migration tests; concurrent-submission tests. |

### Access control summary

| Resource | Anonymous | Learner | Administrator |
|---|---|---|---|
| Register / login | Yes | — | — |
| Published paths, stages, topics, resources | Read | Read | Read |
| Published challenges and quiz metadata | Read | Read | Read |
| Take quizzes, submit answers | No | Own attempts | All (read-only support) |
| Roadmap enrollment and progress | No | Own only | All (read-only support) |
| Challenge status and notes | No | Own only | All (read-only support) |
| AI chat and explanations | No | Own sessions | Not granted by default |
| Content create/update/archive | No | No | Yes |
| User role management | No | No | Yes (future; not in MVP UI) |

Access rules will be tested with anonymous, learner and administrator tokens. UI hiding is not considered authorisation.

## Edge cases and failure scenarios

1. **Duplicate registration email** — return `409`, no account created.
2. **Weak or common password** — reject with clear rules; do not hash invalid input.
3. **Expired or forged JWT** — return `401`; client redirects to login.
4. **Cross-user access** to progress, quiz attempts, chat sessions or projects — return `403`/`404`, never leak existence where privacy matters.
5. **Onboarding incomplete** but roadmap requested — guide the user back to onboarding.
6. **No matching roadmap template** — show catalogue fallback, not a crash.
7. **Empty catalogue** (fresh database without seed) — show empty states and setup guidance.
8. **Quiz with zero questions or unpublished quiz** — cannot start; administrators see a validation warning.
9. **Repeated quiz submission** — each submission creates a new attempt only if the quiz allows retries; otherwise the existing result is returned.
10. **Double-click completion toggles** — idempotent writes, no duplicate progress or streak events.
11. **Content deletion with existing progress** — archive instead of hard delete to preserve history.
12. **AI timeout, rate limit or provider outage** — friendly retry state; rule-based features keep working.
13. **Malformed AI roadmap JSON** — schema validation fails safely; offer curated paths.
14. **Very long chat messages or notes** — length validation; output rendered as text, never raw HTML.
15. **Pagination beyond the last page** — return an empty list with correct pagination metadata.
16. **Streak across time zones** — document the day boundary; avoid double counting.
17. **Database unavailable** — API returns `503`/`500` with a generic message; client shows retry state.
18. **External resource links change or break** — links are external; a "report broken link" action is deferred.
19. **Small screens and long code snippets** — horizontal scroll within content blocks; no page-level overflow.
20. **Concurrent roadmap regeneration** — only one active roadmap per learner; previous roadmaps retained as history.

## Scope

### Required for the MVP (v1)

The v1.0 MVP is the complete planned learning loop and maps to the eight phases in [ROADMAP.md](ROADMAP.md). The smallest core loop (everything below except the full dashboard) is demonstrable at the end of Phase 5; the dashboard is completed in Phase 7.

- Account registration, login, profile and password change (`F01`–`F04`).
- Onboarding and rule-based personalised roadmap (`F05`, `F06`).
- Roadmap customisation and progress (`F07`, `F08`).
- Path/topic/resource browsing and completion tracking (`F09`–`F12`).
- Administrator content management for curated content (`F13`, `F26`).
- One complete seeded technology path (proposed: JavaScript fundamentals) with resources and at least one quiz.
- Topic quizzes with scoring, explanations and history (`F16`, `F17`).
- Basic progress dashboard (`F22`; delivered in expanded form in Phase 7, while roadmap completion `F08` provides the early progress view).

### Planned within the eight-phase plan but after the core loop

- Challenge catalogue and self-reported practice progress (`F14`, `F15`) — Phase 5.
- AI mentor, explanations, gap analysis and AI roadmap draft (`F18`–`F21`) — Phase 6.
- Activity/streaks, analytics and project recommendations (`F23`–`F25`) — Phase 7.
- Account export/deletion and hardening (`F27`, `N01`–`N12`) — Phase 8.

### Deferred beyond the current plan (with reasons)

| Deferred item | Reason |
|---|---|
| In-browser code execution and automated judging | Requires sandboxing, infrastructure and security work disproportionate to the MVP; external judges are linked instead (`D11`). |
| Email verification and password reset | No email provider selected; password change covers logged-in users for the MVP. |
| Native mobile apps | Web-first responsive design is cheaper and matches the stated principle. |
| Social features, leaderboards, messaging | Not needed for the core learning loop; moderation cost. |
| Payments and paid content | Project is free and open-source; no payment provider or legal setup. |
| Multi-language interface/content | Focus on one language and one seeded path first. |
| Final AI vendor commitment | Adapter must be proven against at least one hosted and/or local option first (`D08`). |
| Microservices, Kubernetes, separate analytics database | Scale does not justify the complexity; modular monolith first (`D02`). |

### Global acceptance note

A requirement is considered implemented only when its acceptance criteria pass against running code, its failure/permission cases are tested, and the evidence is recorded in [PROGRESS.md](PROGRESS.md). Until then, all requirements remain **planned**.
