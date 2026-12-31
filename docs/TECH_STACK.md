# Technology choices

> This document explains the selected and proposed technologies for the AI-Powered Personalised Learning Ecosystem. The project mandate fixes the core stack (JavaScript, React, Node.js, Express, PostgreSQL, Prisma, REST, JWT + bcrypt). Build tooling, testing, styling, AI provider and hosting are **proposed** and linked to decision records in [DECISIONS.md](DECISIONS.md).
>
> No technology experiment has been run yet. The "Evidence" section therefore records authoritative documentation sources and explicitly labels assumptions that must be verified during implementation.

## Summary table

| Layer | Requirement | Options considered | Choice | Trade-off |
|---|---|---|---|---|
| Frontend | Interactive, responsive SPA for roadmaps, quizzes, dashboards and chat | React vs Vue vs vanilla JS | **React.js** (mandated) | Large ecosystem and hiring familiarity; adds build complexity and dependency surface |
| Frontend build tool | Fast dev server and production build | Vite vs Create React App vs Next.js | **Vite (proposed, `D03`)** | Fast and simple for an SPA; no SSR/routing framework conventions out of the box |
| Backend runtime | Run JavaScript on the server | Node.js vs Deno vs Bun | **Node.js LTS** | Mature, largest package ecosystem, Prisma/Express support; callback/async care required |
| Backend framework | Routing, middleware, request handling | Express vs Fastify vs NestJS | **Express.js** (mandated) | Minimal, familiar, abundant middleware; fewer built-in conventions, so structure must be enforced |
| Language | One language across the stack | JavaScript vs TypeScript vs Python | **JavaScript (mandated, `D01`)** | No type safety at compile time; mitigated by validation, tests and JSDoc/lint rules |
| Database | Relational data, constraints, transactions | PostgreSQL vs MySQL vs MongoDB | **PostgreSQL** (mandated) | Strong integrity and JSON support; more operational overhead than a file database |
| ORM | Schema, migrations, query builder | Prisma vs raw SQL vs Sequelize | **Prisma** (mandated) | Productive schema/migration workflow; generated client and some advanced-query limits |
| API style | Client–server communication | REST vs GraphQL vs tRPC | **REST over JSON** (mandated, `D05`) | Simple, cacheable and easy to test; can over-fetch, mitigated by focused endpoints |
| Authentication | Stateless token auth | JWT vs sessions vs OAuth-only | **JWT + bcrypt** (mandated; refresh strategy `D07`) | Scalable and simple; token revocation and storage require careful design |
| Password security | Credential hashing | bcrypt vs Argon2 vs scrypt | **bcrypt** (mandated) | Widely trusted and simple; native build issues on some machines (bcryptjs fallback noted) |
| AI integration | Mentorship, explanations, recommendations | Hosted LLM API vs local model vs direct SDK | **Provider-agnostic adapter (proposed, `D08`)** | Avoids lock-in and supports local models; extra interface and validation work |
| Validation | Request/schema validation | Zod vs express-validator vs Joi | **Zod (proposed, `D12`)** | One schema can serve server and client; adds a dependency and bundle consideration |
| Testing | Unit, API and component tests | Vitest vs Jest; Supertest; RTL | **Vitest + Supertest + RTL (proposed, `D13`)** | Fast and compatible with Vite; some Express examples still assume Jest |
| Styling | Maintainable component styles | CSS Modules vs Tailwind vs styled-components | **CSS Modules + tokens (proposed, `D14`)** | No utility-class lock-in, low dependency risk; less rapid than Tailwind for some teams |
| Deployment | Host API, client and database | Render/Railway/Fly + Vercel/Netlify; Docker | **Not finalised (proposed, `D16`)** | Flexible for a student demo; free-tier limits and sleep policies may affect demos |
| Version control | Source control and collaboration | Git + GitHub (mandated) | **Git + GitHub** | Standard workflow; repository currently sits inside a home-directory Git repo on this machine |

---

## 1. JavaScript (language)

- **Purpose:** Single language for the React client, Express server, Prisma scripts and seed data.
- **Why selected:** Explicit project requirement (`D01`); it lets students move between frontend and backend without context switching and maximises reusable knowledge.
- **Alternatives considered:**
  - *TypeScript* — stronger types, but explicitly excluded as a primary technology for this assignment; may be revisited after the MVP.
  - *Python* — strong for AI, but would split the stack and is explicitly excluded.
- **Advantages:** Huge ecosystem; async/await fits I/O-heavy API work; JSON-native; easy to find help and examples.
- **Limitations:** No static type checking; dynamic mistakes reach runtime. Mitigations: server-side validation with Zod (`D12`), ESLint, JSDoc where useful, and tests around services.
- **Fits architecture as:** The implementation language of every layer, including the AI adapter and seed scripts.

## 2. React.js (frontend)

- **Purpose:** Build a component-based, responsive single-page application for the learning journey.
- **Why selected:** Mandated by the project brief; it is the most widely used frontend library, has abundant learning resources (important for a student project), and works well with a REST API.
- **Alternatives considered:**
  - *Vue.js* — approachable, but React was required and has a larger ecosystem.
  - *Vanilla JavaScript* — no build complexity, but stateful screens (quizzes, dashboards, chat) become hard to maintain.
  - *Next.js* — adds SSR/routing conventions and deployment assumptions that are unnecessary for an MVP SPA; can be reconsidered if SEO becomes important.
- **Advantages:** Component reuse; hooks for data and state; strong testing support via React Testing Library; large talent pool.
- **Limitations:** React is a library, not a full framework — routing, data fetching and styling choices must be made and documented; frequent ecosystem change.
- **Fits architecture as:** The entire browser layer in [ARCHITECTURE.md](ARCHITECTURE.md#frontend-architecture-react), communicating with Express through `/api/v1`.

## 3. Vite (proposed build tool)

- **Purpose:** Development server, bundling and production build for React.
- **Why selected:** Fast startup and hot module replacement; simple configuration; first-class React support; aligns with Vitest.
- **Alternatives considered:** Create React App (deprecated/stalled), Next.js (heavier and opinionated), webpack manually (too much configuration for students).
- **Advantages:** Fast feedback loop; sensible defaults; standard `npm run dev/build/preview` scripts.
- **Limitations:** Proposed, not yet approved; some older tutorials use CRA/webpack. Browser support targets modern browsers only, which is acceptable.
- **Fits architecture as:** Client tooling only; it does not change the API contract. Decision: `D03`.

## 4. Node.js (backend runtime)

- **Purpose:** Execute the Express server and tooling outside the browser.
- **Why selected:** Mandated; JavaScript everywhere; excellent support for I/O-bound API and database workloads; easy local setup.
- **Alternatives considered:** Deno and Bun offer newer features but have smaller ecosystem/team familiarity and some compatibility risk with Prisma and middleware.
- **Advantages:** Non-blocking I/O; npm ecosystem; same language as client; easy deployment on student-friendly hosts.
- **Limitations:** CPU-heavy work (for example code execution or large AI processing) can block the event loop; the MVP avoids in-browser code execution and heavy computation.
- **Fits architecture as:** Runtime for Express, Prisma Client, seed scripts and tests. Use the current **LTS** release at implementation time.

## 5. Express.js (backend framework)

- **Purpose:** HTTP routing, middleware pipeline, request/response handling and error handling.
- **Why selected:** Mandated; minimal and well documented; large middleware ecosystem (CORS, Helmet, rate limiting, JWT).
- **Alternatives considered:**
  - *Fastify* — faster and schema-first, but Express is required and more familiar.
  - *NestJS* — structured and TypeScript-oriented; too much convention and complexity for the stated JavaScript student MVP.
  - *Koa* — elegant async middleware but smaller ecosystem and more manual wiring.
- **Advantages:** Simple mental model; easy to read routes; abundant examples; flexible folder structure.
- **Limitations:** Does not enforce architecture, so the project must enforce the route → controller → service → repository layers in [AGENTS.md](../AGENTS.md). Callback-era examples exist; the codebase will standardise on async/await.
- **Fits architecture as:** The HTTP layer hosting the versioned REST API and middleware.

## 6. PostgreSQL (database)

- **Purpose:** Persist users, roadmaps, content, progress, quizzes, attempts, chat and analytics data.
- **Why selected:** Mandated; the data is highly relational (paths → stages → topics → resources; attempts → answers → options) and benefits from transactions, constraints and indexes.
- **Alternatives considered:**
  - *MySQL/MariaDB* — similar relational capabilities, but PostgreSQL offers stronger standards compliance and useful JSONB for metadata.
  - *MongoDB* — explicitly excluded; document models would weaken the relationships and transactions central to progress and quiz data.
  - *SQLite* — excellent for early local prototypes but not the mandated production database; can be considered only for isolated tests if Prisma supports the same schema carefully.
- **Advantages:** ACID transactions; foreign keys and unique constraints; indexes; JSONB for flexible metadata; mature hosting options.
- **Limitations:** Requires a running database server and backups; schema changes require migrations; hosting costs on some platforms after free tiers.
- **Fits architecture as:** The single source of persistent truth, accessed only through Prisma.

## 7. Prisma (ORM)

- **Purpose:** Schema definition, migrations, type-safe-ish JavaScript query client and seed workflow.
- **Why selected:** Mandated; it reduces boilerplate SQL, makes migrations reviewable, and gives a clear schema that doubles as documentation.
- **Alternatives considered:**
  - *Raw SQL / `pg`* — maximum control but more boilerplate and higher mistake risk for students.
  - *Sequelize* — mature but model-heavy and less pleasant migrations/developer experience.
  - *Drizzle* — lightweight and SQL-like, but Prisma is required by the brief.
- **Advantages:** Declarative `schema.prisma`; auto-generated client; migration history; relation queries; seeding support.
- **Limitations:** Generated client must be regenerated after schema changes; complex queries can still require raw SQL; connection management in serverless environments needs care (relevant to `D16`).
- **Fits architecture as:** The only database access mechanism inside repositories; schema and migrations live in `server/prisma`.

## 8. REST API

- **Purpose:** Define predictable client–server communication over HTTP/JSON.
- **Why selected:** Mandated; REST is simple, widely understood, easy to test with curl/Supertest and sufficient for a CRUD-heavy learning platform.
- **Alternatives considered:**
  - *GraphQL* — flexible queries but adds a server, schema and caching complexity the MVP does not need.
  - *tRPC* — strong type sharing but assumes TypeScript and tightly coupled clients.
  - *WebSockets-first* — unnecessary; the MVP does not require live collaboration.
- **Advantages:** Clear resource URLs; standard status codes; easy caching; straightforward versioning (`/api/v1`).
- **Limitations:** Can over-fetch related data; mitigated by purpose-built endpoints and query parameters. Real-time features are deferred.
- **Fits architecture as:** The contract between React and Express documented in [ARCHITECTURE.md](ARCHITECTURE.md#rest-api-conventions).

## 9. JWT (authentication tokens)

- **Purpose:** Stateless authentication token carrying the user id and role after login.
- **Why selected:** Mandated; JWTs are standard for SPA + API separation and avoid server-side session storage for every request.
- **Alternatives considered:**
  - *Server-side sessions with cookies* — easier revocation but requires session store and CSRF care.
  - *OAuth-only login* — convenient but requires external providers and does not replace local accounts for the MVP.
- **Advantages:** Self-contained claims; works across hosts; well-supported by Express middleware.
- **Limitations:** Cannot be revoked before expiry without a blocklist or refresh-token state; token storage in the browser is XSS-sensitive. Mitigations: short-lived access tokens, proposed refresh-token rotation (`D07`), HTTPS, input escaping and CSP/security headers.
- **Fits architecture as:** Issued by the auth service and verified by Express auth middleware; the React client attaches it via the API client.

## 10. bcrypt (password hashing)

- **Purpose:** Securely hash passwords before storage.
- **Why selected:** Mandated; bcrypt is a mature adaptive hashing algorithm with configurable cost.
- **Alternatives considered:**
  - *Argon2* — modern and memory-hard, but bcrypt is required and sufficient for the threat model.
  - *scrypt* — also strong, but less standard in beginner Node tutorials.
  - *Plain SHA-256* — rejected: fast hashes are unsuitable for passwords.
- **Advantages:** Salt built in; configurable work factor; battle-tested; simple API.
- **Limitations:** The native `bcrypt` package can require build tools on some operating systems; `bcryptjs` (pure JavaScript, slower) is the documented fallback if installation fails. Cost factor must stay at least 10.
- **Fits architecture as:** Used only inside the auth service; password hashes never leave the repository layer except as needed for verification.

## 11. AI integration (provider-agnostic)

- **Purpose:** Power mentorship chat (`F18`), explanations (`F19`), gap narratives (`F20`) and optional roadmap drafts (`F21`).
- **Why an adapter rather than a vendor SDK:** The project brief requires provider neutrality. An internal interface lets the team start with a hosted API or a local model and switch without rewriting services (`D08`).
- **Alternatives considered:**
  - *Direct integration with one hosted provider* — fastest to demo but creates lock-in and may incur cost/account requirements.
  - *Fully local model* — free and private but needs significant RAM/GPU and integration work; quality varies.
  - *Rule-based responses only* — reliable and free, retained as the MVP default for roadmap and gap logic; AI features can be disabled without breaking the product.
- **Advantages:** Cost and provider can be chosen later; prompts and validation are centralised; tests can mock the adapter.
- **Limitations:** Adapter design and output validation add work; AI responses can be wrong and must be labelled; latency and rate limits are external.
- **Fits architecture as:** `server/src/ai/` behind a stable interface, with deterministic rule engines owning roadmap selection and gap calculations.

## 12. Supporting development tools (proposed)

These are not end-user features and will be confirmed in Phase 1:

| Tool | Purpose | Decision |
|---|---|---|
| ESLint + Prettier | Static checks and formatting | Proposed in `BEST_PRACTICES.md` |
| Zod | Runtime request validation (usable from JavaScript) | `D12` |
| Vitest | Unit tests (Vite-compatible) | `D13` |
| Supertest | Express API integration tests | `D13` |
| React Testing Library | Component tests | `D13` |
| CSS Modules | Scoped component styling | `D14` |
| Helmet, CORS, express-rate-limit | Security middleware | Proposed; added when auth/API land |
| Docker (optional) | Reproducible local database/environment | `D16` |

No other framework, database, message queue or state library should be added without a new decision record.

## Evidence

No benchmark, migration or load experiment has been run for this project yet, because the application has not been created. The following authoritative sources support the choices; they are documentation references, not experimental results:

- JavaScript / ECMAScript: [MDN JavaScript guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript) and [ECMA-262](https://tc39.es/ecma262/).
- React: [React official documentation](https://react.dev/learn) and [React 19 release notes](https://react.dev/blog).
- Vite: [Vite guide](https://vite.dev/guide/).
- Node.js: [Node.js documentation](https://nodejs.org/docs/latest/api/) and [release schedule](https://nodejs.org/en/about/previous-releases).
- Express: [Express documentation](https://expressjs.com/en/guide/routing.html) and [security best practices](https://expressjs.com/en/advanced/best-practice-security.html).
- PostgreSQL: [PostgreSQL documentation](https://www.postgresql.org/docs/) and [ACID/transaction documentation](https://www.postgresql.org/docs/current/tutorial-transactions.html).
- Prisma: [Prisma documentation](https://www.prisma.io/docs), [schema reference](https://www.prisma.io/docs/reference/api-reference/prisma-schema-reference) and [migration workflows](https://www.prisma.io/docs/orm/prisma-migrate).
- REST: [MDN HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) and [RFC 9110 (HTTP semantics)](https://www.rfc-editor.org/rfc/rfc9110).
- JWT: [RFC 7519 (JSON Web Token)](https://www.rfc-editor.org/rfc/rfc7519) and [OWASP JWT guidance](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html).
- bcrypt: [bcrypt on npm](https://www.npmjs.com/package/bcrypt) and [OWASP password storage cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).
- Zod: [Zod documentation](https://zod.dev/).
- Vitest: [Vitest documentation](https://vitest.dev/); Supertest: [Supertest repository](https://github.com/ladjs/supertest); React Testing Library: [testing-library.com](https://testing-library.com/docs/react-testing-library/intro/).
- AI integration patterns: provider-neutral adapter pattern; provider-specific documentation will be recorded once a provider is selected in `D08`.

### Assumptions to verify in Phase 1

1. The chosen Node.js LTS version runs Prisma and all selected middleware without native-build issues on the team's machines.
2. Prisma migrations and the seed script work against a local PostgreSQL instance and, later, the chosen hosted database.
3. The proposed test stack works with the Express app and the Vite React app in one repository.
4. The selected AI provider (when chosen) can be reached from the deployment host within the latency target in `N01`.
5. The free tier of the chosen deployment host is sufficient for the academic demo without database sleep causing failed demonstrations.

## Reconsideration triggers

Revisit a technology choice (via a new or updated decision record) when:

- A mandated technology proves unable to satisfy a core requirement after a documented experiment.
- The team adds TypeScript or a second language — this changes `D01` and must be approved explicitly.
- Prisma cannot express a critical query or migration safely and raw SQL becomes widespread.
- The AI adapter cannot support a required capability (streaming, local models, structured output) across providers.
- Deployment free-tier limits make the demo unreliable and a paid/container option becomes necessary (`D16`).
- Test or build times become a documented bottleneck and an alternative tool has measured evidence of improvement.

See [DECISIONS.md](DECISIONS.md) for the full decision log and [BEST_PRACTICES.md](BEST_PRACTICES.md) for how these technologies are used day to day.
