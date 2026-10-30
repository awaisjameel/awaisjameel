<h1 align="center">Awais Jameel</h1>

<p align="center">
  <strong>Senior Full-Stack Engineer · Software Architect · Open-Source Maintainer</strong>
</p>

<p align="center">
  I design, build, and improve production software where complex workflows,<br />
  third-party integrations, performance, and reliability matter.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/awaisjameel"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/awaisjameel"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://packagist.org/users/awaisjameel/"><img src="https://img.shields.io/badge/Packagist-Packages-F28D1A?style=flat-square&logo=packagist&logoColor=white" alt="Packagist" /></a>
  <a href="mailto:awais.jameel@ymail.com"><img src="https://img.shields.io/badge/Email-Let's_talk-334155?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## The short version

I am a senior full-stack engineer, software architect, and open-source maintainer who has been building production software since **2016**. My core stack is **Laravel/PHP, Vue/Nuxt, TypeScript, MySQL, and Redis**, but the value I bring is broader than framework knowledge:

- I turn ambiguous business processes into clear, maintainable system designs.
- I make unreliable external APIs behave like dependable internal capabilities.
- I improve slow, fragile, or difficult-to-change applications without stopping product delivery.
- I connect backend, frontend, data, infrastructure, and delivery decisions instead of optimizing them in isolation.
- I create standards, tests, automation, and documentation that help an engineering team move faster safely.

I am most useful when the problem is larger than a ticket and smaller than a rewrite: a platform has grown complicated, integrations keep failing, releases feel risky, performance is affecting users, or the team needs a technical direction it can actually implement.

## Selected evidence

| Signal | Evidence |
|---|---|
| Production experience | Building and operating commercial software since **2016** |
| Product scale | Engineered SaaS workflows used by **1,100+ organizations/agencies** |
| Performance | Cut quoting from **30 minutes by hand for one carrier to 30 seconds across 20+ carrier programs** |
| Integration depth | Designed systems spanning **20+ external carrier/program integrations**, plus payments, messaging, identity, CRM, commerce, and cloud services |
| Technical leadership | Led and mentored teams of **4+ engineers** while remaining hands-on in architecture and implementation |
| Open source | Maintains **6 Packagist packages and 2 npm packages**, with **4,400+ cumulative Composer installs** and **2,100+ npm downloads** |
| Long-term ownership | Maintained and modernized production platforms across several framework and infrastructure generations |
| Flagship work | Primary contributor to RocketMGA and the RocketFlood agent portal since 2020; lead architect of One Pro Suite |

Figures as of October 2026; scale and performance outcomes are from production work on proprietary platforms.

> Most of my professional work is proprietary and lives in company organizations, so my public contribution graph shows only part of the engineering work behind these outcomes.

## What I can own

### 1. Architecture for complex SaaS products

I can take a system from business rules and failure scenarios to a maintainable implementation model.

- Multi-tenant architecture and tenant-scoped data access
- Modular monoliths and domain-oriented code organization
- API-first and event-driven workflows
- Schema-driven applications and configurable business processes
- Authentication, authorization, RBAC, policies, and data isolation
- Backend-owned DTO, route, action, and realtime contracts
- Incremental modernization without an unnecessary rewrite

My goal is not architecture for its own sake. The design should make the next feature easier, make ownership obvious, and prevent business rules from being duplicated across controllers, jobs, and UI code.

### 2. Integration engineering

External providers are rarely consistent. I design the boundary so the rest of the product does not inherit their instability.

- Explicit provider contracts and adapters
- OAuth2, API keys, signed webhooks, and token lifecycle handling
- Canonical request, response, status, and error models
- Inbound callbacks, polling fallbacks, and asynchronous processing
- Idempotency, retry/backoff, timeouts, and graceful degradation
- Audit trails and observability for external calls
- API integration when available; browser automation when no reliable API exists

I have applied these patterns across insurance carriers, messaging providers, identity verification, payments, subscriptions, CRM, Shopify/fulfillment, property data, maps, and document services.

### 3. Performance and reliability

I approach performance as a system problem: measure the path, identify unnecessary or repeated work, then change execution and data flow.

- Redis caching with deliberate ownership and invalidation
- Parallel and batched external requests
- Queues, scheduled jobs, events, and priority workers
- Query and data-access optimization
- Realtime progress and result delivery
- Rate limiting, provider fallbacks, and failure recovery
- Structured logging and operational diagnostics

The objective is not just a faster benchmark. It is a product that remains responsive when a dependency is slow, unavailable, or returning unexpected data.

### 4. Full-stack product delivery

I can own a feature across its complete path rather than handing problems between layers.

- Laravel services, APIs, queues, policies, jobs, and data models
- Vue 2/3, Nuxt 2/3, Inertia.js, TypeScript, and Pinia
- Dynamic forms, complex tables, dashboards, reporting, and realtime interfaces
- Tailwind CSS, Nuxt UI, Vuetify, and component-based design systems
- Backend/frontend type generation to reduce contract drift
- Responsive, accessible, and maintainable product interfaces

I am backend- and architecture-leaning, but comfortable making the frontend, data, and delivery changes required to finish the outcome.

### 5. Safe delivery and modernization

I treat deployment and rollback as part of application design.

- Reproducible dependency locks and automated quality gates
- PHPUnit/Pest/Vitest, static analysis, linting, and generated-contract checks
- Dependency review, CodeQL, SARIF, checksums, and SBOM generation
- Immutable release artifacts promoted across environments
- Atomic staging releases and production blue/green deployment
- Health verification, traffic switching, draining, and rollback
- Expand/contract database migrations compatible with older releases
- Linux, Docker, Nginx, Apache, PM2, AWS, and CI/CD automation

This lets a team ship more confidently because a release is repeatable, observable, and recoverable.

### 6. Technical leadership that stays close to the code

I lead by making good engineering easier to repeat.

- Translate incomplete requirements into technical decisions and delivery stages
- Break large changes into reviewable, reversible increments
- Review code for correctness, security, maintainability, and system impact
- Establish conventions, reference implementations, and ownership boundaries
- Mentor developers through code review and architectural reasoning
- Coordinate backend, frontend, QA, product, and infrastructure concerns
- Document the system so knowledge does not remain in one person's head

I am comfortable making architectural decisions, but I prefer decisions that can be explained, tested, and changed when new evidence appears.

## Problems I am particularly well suited to solve

- A Laravel/Vue platform has grown large and difficult to change.
- Several vendor integrations behave differently and leak complexity into product code.
- A critical user flow is slow because it depends on multiple APIs or expensive data work.
- Queues, callbacks, retries, and webhooks are unreliable or hard to diagnose.
- Tenant authorization and data boundaries need to be made explicit.
- Frontend and backend contracts drift and repeatedly cause regressions.
- Deployments require manual steps, environment-specific builds, or risky rollback.
- The team ships features but lacks shared architecture, tests, review standards, or technical documentation.
- A product needs a hands-on lead who can define direction and implement the difficult parts.

## Engineering depth

| Area | Production capabilities |
|---|---|
| Backend | PHP, Laravel, Node.js, TypeScript, REST, SOAP, GraphQL, queues, events, WebSockets |
| Frontend | Vue 2/3, Nuxt 2/3, Inertia.js, Pinia, Tailwind CSS, Nuxt UI, Vuetify |
| Data | MySQL, Redis, MongoDB, SQLite, caching, migrations, query optimization |
| Architecture | Multi-tenancy, modular systems, provider abstractions, typed contracts, schema-driven workflows |
| Reliability | Idempotency, retries, timeouts, callbacks, fallbacks, rate limiting, audit trails, observability |
| Delivery | AWS, Docker, Linux, Nginx, Apache, PM2, Bash, GitHub Actions, blue/green releases, rollback |
| Quality | PHPUnit, Pest, Vitest, PHPStan/Larastan, Rector, Pint, ESLint, CodeQL, code review |
| Applied AI | Python, FastAPI, TensorFlow service integration, model APIs, versioning, batching, fault isolation |

## How I make engineering decisions

1. **Start with the business invariant.** Understand what must always remain true before designing classes or tables.
2. **Model failure as a normal state.** External services time out, callbacks repeat, and partial data happens.
3. **Keep unstable details behind stable boundaries.** Product code should depend on capabilities, not vendor quirks.
4. **Prefer observable workflows.** Important state changes and integration calls should be explainable after the fact.
5. **Automate repeatable judgment.** Types, tests, static analysis, generated contracts, and CI should catch predictable mistakes.
6. **Optimize for the next engineer.** Clear ownership and conventions are more valuable than clever abstractions.
7. **Make change reversible.** Small increments, compatible migrations, immutable releases, and rollback reduce delivery risk.

## What an employer or team can expect from me

- **Ownership:** I follow a problem through architecture, implementation, review, deployment, and production behavior.
- **Judgment:** I distinguish necessary complexity from accidental complexity and avoid rewrites without a business case.
- **Communication:** I explain tradeoffs in terms product owners, engineers, and operations teams can evaluate.
- **Pragmatism:** I use modern patterns where they create leverage, while respecting constraints in long-lived systems.
- **Quality:** I care about security, tests, failure modes, type safety, compatibility, and maintainable boundaries.
- **Team impact:** I leave behind clearer code, stronger delivery automation, better documentation, and engineers with more context.

## Open-source engineering signal

My public packages are a smaller, reusable expression of the same engineering concerns I handle in production: provider abstractions, secure webhooks, typed data, file validation, framework compatibility, testing, CI, and deployment constraints.

- **[Packagist namespace](https://packagist.org/users/awaisjameel/):** six maintained PHP/Laravel packages with 4,400+ cumulative installs
- **[npm profile](https://www.npmjs.com/~awaisjameel):** TypeScript/Node SDK and media-processing tooling
- **[GitHub](https://github.com/awaisjameel):** Laravel foundations, integrations, packages, automation, and [Lumen](https://github.com/awaisjameel/lumen), an on-device AI desktop gallery in Go

## Career foundation

- **Senior Full-Stack Engineer / Software Architect, NBTHub** - December 2019 to present. Earlier roles: Full-Stack Developer (Dec 2019), Senior Full-Stack Developer (Jun 2021), Senior Full-Stack Developer / Team Lead (Jan 2023), Senior Team Lead / System Architect (Aug 2024).
- **Senior Full-Stack Developer, MenScript (freelance)** - October 2022 to present; project contributions from October 2021.
- **Insurance Express** - CRM/AMS client engagement delivered through NBTHub, May 2023 to October 2024.
- **Full-Stack Developer, FASCO Group** - November 2016 to October 2019
- **Master of Computer Science, The Superior University, Lahore** - 2017 to 2019

## Roles where I create the most value

- Senior or Staff Full-Stack Engineer
- Lead Backend Engineer / Laravel Architect
- Technical Lead for a SaaS or integration platform
- InsurTech platform engineer or architect
- Senior engineer modernizing a long-lived product
- Hands-on engineering lead for a team moving from fast growth to sustainable delivery

---

### If the difficult part is the system, not the syntax, I can help.

I am interested in teams building serious SaaS products, especially where integrations, workflow complexity, performance, reliability, and long-term maintainability are central to the product.

**[LinkedIn](https://www.linkedin.com/in/awaisjameel) | [GitHub](https://github.com/awaisjameel) | [Packagist](https://packagist.org/users/awaisjameel/) | [Email](mailto:awais.jameel@ymail.com)**
