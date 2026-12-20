# Backend Engineering Agent Skills

A practical, original library of **58 engineering skills** for building secure, production-minded Java and Spring Boot backends, MySQL/Redis data layers, multi-tenant SaaS products, CMS platforms, and AI-assisted engineering workflows.

**Works with Antigravity, OpenAI Codex, Claude Code, and Gemini CLI.** The same Agent Skills folders are installed into each tool's documented discovery directory.

> These are original, community-maintained engineering instructions—not vendor-certified security controls or a substitute for code review. Every skill links to relevant primary documentation. Versions and APIs change; re-check the official sources for your project's versions.

## New in 1.1.0

Browse [all 58 skills](skills/) directly. The old .bundle archive is historical. Use a clean clone if you previously extracted the archive into your checkout. Start with the few skills relevant to your project.

```bash
# From the repository root, replace /path/to/project with an existing project
node bin/install.js --tool codex --dir /path/to/project --skill agent-harness-engineering,agentic-ai-security,agent-evaluation,mcp-engineering,genai-observability,rag-evaluation,agent-memory-architecture,a2a-agent-communication

# Later, fetch the latest catalogue, verify it and preview changes
git pull --ff-only
npm test
node bin/install.js --tool codex --dir /path/to/project --check-updates
node bin/install.js --tool codex --dir /path/to/project --update --skill agent-evaluation
```

Updates compare installed checksums with this checkout. Only unchanged managed copies are eligible. Missing skills require a regular install. Edited copies are skipped. For rollback, use a clean checkout of a previously reviewed source version and run the same targeted update from there. An older checkout can downgrade content.

## What is included

| Pack | Coverage |
|---|---|
| `architecture` | Backend architecture, modular monoliths, system design |
| `java` | Modern Java engineering and JVM/concurrency practices |
| `spring` | Spring Boot, Spring Data JPA, REST, transactions, integrations, messaging |
| `database` | MySQL schema/query optimization and Redis engineering |
| `saas` | Multi-tenancy and SaaS CMS builder architecture |
| `security` | OAuth2/OIDC/SSO, application security, API security reviews |
| `testing` | TDD, JUnit, Spring testing, Testcontainers |
| `devops` | Docker, GitHub Actions, OpenTelemetry, production readiness |
| `dsa` | Java DSA and algorithm reasoning |
| `vibe` | Spec-first planning, task breakdown, AI-assisted coding |
| `agent-engineering` | 14 skills for agent runtimes, security, evaluation, MCP, A2A, memory, observability and RAG |
| `reliability` | Chaos engineering and SRE incident response |
| `agent-ai` | Context engineering, agent orchestration, token optimization |
| `core` | Debugging, code review, technical source verification |

## Complete skill catalog

### agent-engineering

- [`agent-harness-engineering`](skills/agent-harness-engineering/SKILL.md) — Design a bounded execution loop.
- [`agentic-ai-security`](skills/agentic-ai-security/SKILL.md) — Review agent authority and data flow.
- [`agent-evaluation`](skills/agent-evaluation/SKILL.md) — Build a regression suite for agent behavior.
- [`mcp-engineering`](skills/mcp-engineering/SKILL.md) — Implement a scoped MCP tool contract.
- [`genai-observability`](skills/genai-observability/SKILL.md) — Trace model and tool execution.
- [`rag-evaluation`](skills/rag-evaluation/SKILL.md) — Score retrieval and answer grounding.
- [`agent-memory-architecture`](skills/agent-memory-architecture/SKILL.md) — Define scoped persistent agent memory.
- [`a2a-agent-communication`](skills/a2a-agent-communication/SKILL.md) — Design interoperable remote task handoffs.
- [`agent-hooks-policy`](skills/agent-hooks-policy/SKILL.md) — Enforce policy at tool boundaries.
- [`rag-engineering`](skills/rag-engineering/SKILL.md) — Build a permission-aware retrieval pipeline.
- [`agentic-workflows`](skills/agentic-workflows/SKILL.md) — Map business processes to durable steps.
- [`ai-supply-chain-security`](skills/ai-supply-chain-security/SKILL.md) — Review provenance of AI artifacts.
- [`llm-guardrails`](skills/llm-guardrails/SKILL.md) — Validate model outputs before use.
- [`llm-model-routing`](skills/llm-model-routing/SKILL.md) — Choose models under cost and quality limits.

### reliability

- [`chaos-engineering`](skills/chaos-engineering/SKILL.md) — Design a bounded resilience experiment.
- [`sre-incident-response`](skills/sre-incident-response/SKILL.md) — Coordinate impact assessment and recovery.

### agent-ai
- `agent-context-engineering` — Optimizes coding-agent context with progressive disclosure, repository maps, relevant file selection, task state, and source-grounded instructions. Use when agent sessions are slow, confused, repetitive, or context-heavy.
- `ai-token-optimization` — Reduces LLM token consumption and latency through prompt caching, context selection, compact outputs, model routing, and measurement. Use when optimizing AI coding or product-agent cost without degrading quality.
- `ai-agent-orchestration` — Plans reliable multi-agent workflows with task decomposition, bounded delegation, tool permissions, state handoff, and verification. Use when a coding task benefits from independent subagents or repeated agent workflows.

### architecture
- `backend-architecture` — Designs maintainable Java backend architecture, module boundaries, dependency direction, and production trade-offs. Use when creating or refactoring backend services, modules, or system boundaries.
- `system-design` — Designs scalable backend systems by analysing capacity, APIs, storage, caching, queues, consistency, and failure modes. Use for system design interviews or real architecture proposals.

### core
- `debugging-root-cause` — Finds root causes of backend defects through reproducible evidence, hypothesis testing, logs, traces, and minimal fixes. Use when a bug, regression, flaky test, or production incident occurs.
- `code-review` — Reviews backend code changes for correctness, security, data integrity, performance, maintainability, and test quality. Use before merging or releasing changes.
- `docs-source-verification` — Verifies technical decisions against current official documentation and version-specific release notes. Use when APIs, framework versions, security guidance, or cloud behaviour may have changed.

### database
- `mysql-schema-design` — Designs MySQL schemas, constraints, indexes, data types, normalization, and migrations for reliable production workloads. Use when creating or changing relational tables.
- `mysql-query-optimization` — Diagnoses and tunes MySQL queries using EXPLAIN, indexes, execution plans, cardinality, and workload measurement. Use when queries are slow or database load is high.
- `redis-engineering` — Uses Redis data structures, TTLs, eviction, atomic operations, security, and operational controls appropriately. Use when adding Redis-backed caching, counters, sessions, or coordination.
- `database-migrations` — Creates safe, versioned MySQL schema migrations with Flyway or Liquibase, rollback planning, expand-contract deployment, and data backfills. Use when changing schemas or deploying database changes.

### devops
- `devops-docker` — Containerizes Java backend services using reproducible multi-stage builds, non-root runtime, health checks, and secure image practices. Use when creating or reviewing Dockerfiles and Compose environments.
- `ci-cd-github-actions` — Creates secure GitHub Actions workflows for Java builds, tests, code quality, containers, and deployment gates. Use when building or reviewing CI/CD pipelines.
- `observability-opentelemetry` — Adds useful logs, metrics, and distributed traces to Java/Spring services with OpenTelemetry and production-safe telemetry design. Use when instrumenting or debugging service health.
- `production-readiness` — Audits a backend service before production for reliability, security, performance, operational readiness, and safe rollout. Use before release or launch.
- `kubernetes-operations` — Deploys and operates Java backend workloads on Kubernetes with probes, resources, rollout strategy, secrets, autoscaling and network controls. Use when creating or reviewing Kubernetes manifests.
- `backend-performance-profiling` — Profiles Java backend CPU, memory, GC, threads, database access and latency using reproducible load and measurement. Use when investigating slow or resource-heavy services.

### dsa
- `dsa-java` — Solves and explains data structures and algorithms in Java with complexity analysis, edge cases, and test-driven verification. Use for DSA practice, interviews, or algorithm implementation.

### java
- `java-engineering` — Applies modern Java language, concurrency, collections, JVM, and maintainability practices. Use when writing, reviewing, or optimizing Java application code.

### saas
- `saas-multi-tenancy` — Designs tenant-aware SaaS data isolation, organization membership, context propagation, quotas, provisioning, and lifecycle operations. Use for B2B SaaS or multi-organization features.
- `saas-cms-builder` — Plans a configurable multi-tenant CMS builder with content schemas, revisions, publishing workflows, media, permissions, and extensibility. Use when designing a CMS or no-code page/content platform.
- `file-storage-security` — Implements secure SaaS file and media uploads, object storage access, validation, signed URLs, tenant isolation, and lifecycle controls. Use for CMS assets, documents, exports, or user uploads.
- `rate-limiting-quotas` — Designs secure API rate limits and per-tenant SaaS quotas using Redis atomic counters, token buckets, burst handling, and fair usage controls. Use for public APIs, multi-tenant backends, and paid plans.
- `subscription-entitlements` — Models SaaS plans, subscriptions, trials, billing state, entitlements, feature limits, and webhook-driven lifecycle changes. Use when implementing subscription-based SaaS access control.

### security
- `authentication-sso` — Implements authentication and enterprise identity integration with Spring Security, OAuth 2.0, OpenID Connect, SSO, and social login. Use when building sign-in, account linking, or identity-provider integration.
- `application-security` — Applies secure coding, secrets handling, input validation, output encoding, dependency hygiene, and least privilege to backend applications. Use during implementation or a security review.
- `api-security-review` — Reviews APIs for broken object-level authorization, authentication failures, excessive data exposure, injection, SSRF, and abuse controls. Use before exposing or changing API endpoints.
- `spring-security-engineering` — Configures Spring Security filter chains, request authorization, method security, JWT resource servers, session and CSRF protections. Use when implementing or reviewing Spring application security.

### spring
- `spring-boot-engineering` — Builds and reviews Spring Boot services using supported project versions, configuration, dependency injection, Actuator, and production conventions. Use for Spring Boot application implementation or upgrades.
- `spring-data-jpa` — Implements Spring Data JPA and Hibernate persistence safely, including entity modelling, transactions, fetching, pagination, and query performance. Use when changing ORM mappings or database access code.
- `rest-api-design` — Designs versionable, secure, consistent REST APIs with validation, pagination, problem details, idempotency, and OpenAPI contracts. Use when adding or changing HTTP endpoints.
- `transaction-design` — Defines correct transaction boundaries, isolation, locking, retries, and consistency for Spring and relational database workflows. Use when implementing multi-step writes or concurrent business operations.
- `integration-resilience` — Integrates third-party APIs with timeouts, retries, circuit breakers, idempotency, bulkheads, and error mapping. Use for payment, identity, notification, scheduling, or external service integrations.
- `event-driven-backend` — Designs asynchronous backend workflows with event contracts, outbox, idempotent consumers, ordering, retries, and dead-letter handling. Use when adding queues, streams, or event-driven integrations.
- `api-contracts-openapi` — Defines and validates OpenAPI contracts for backend REST APIs, including schemas, security schemes, error responses and compatibility. Use when publishing or evolving APIs.
- `background-jobs-scheduling` — Designs reliable scheduled and background jobs in Spring with locking, retries, idempotency, time zones, job state and observability. Use for scheduled integrations, CMS publishing, billing runs, cleanup, or async processing.

### testing
- `testing-testcontainers` — Builds layered Java backend tests with JUnit, Spring test slices, Testcontainers, contract tests, and realistic database/cache dependencies. Use when adding or reviewing tests.
- `tdd` — Applies test-driven development using a focused red-green-refactor loop for Java and Spring backend features. Use when implementing business rules, bug fixes, or behaviour changes.

### vibe
- `spec-driven-planning` — Turns a vague feature request into testable product and technical specifications with scope, acceptance criteria, risks, and open questions. Use before implementing a non-trivial change.
- `task-breakdown` — Breaks approved backend work into small, dependency-aware implementation tasks with test gates and checkpoints. Use after requirements are understood and before multi-step implementation.
- `vibe-coding` — Uses AI-assisted coding without sacrificing correctness: explore, plan, implement incrementally, test, review, and verify every change. Use for AI-driven feature development.

## Requirements

- Node.js 18 or newer.
- Git.
- Run the installer from a cloned copy of this repository, or use the commands below.

## Quick install

Clone the repository once:

```bash
git clone https://github.com/cosmic-realm/backend-engineering-agent-skills.git
cd backend-engineering-agent-skills
```

Install all skill packs for all four tools in the current project:

```bash
node bin/install.js --tool all
```

Install globally for your user account:

```bash
node bin/install.js --tool all --global
```

Restart the coding tool after installation if it does not discover skills automatically.

## Install for one agent

Run these commands from the cloned repository. Add `--global` to install for all projects on your machine.

### Google Antigravity

```bash
node bin/install.js --tool antigravity
```

Project: `.agents/skills/`  
Global: `~/.gemini/config/skills/`

Antigravity can load workspace skills from `.agents/skills` and personal skills from `~/.gemini/config/skills`.

### OpenAI Codex

```bash
node bin/install.js --tool codex
```

Project: `.agents/skills/`  
Global: `~/.agents/skills/`

### Claude Code

```bash
node bin/install.js --tool claude
```

Project: `.claude/skills/`  
Global: `~/.claude/skills/`

### Gemini CLI

```bash
node bin/install.js --tool gemini
```

Project: `.agents/skills/` (Gemini CLI supports this Agent Skills alias)  
Global: `~/.agents/skills/`

The installer de-duplicates shared target directories. Running `--tool all` will install Claude skills under `.claude/skills` and the shared Codex/Gemini/Antigravity project skills once under `.agents/skills`.

## Select packs or individual skills

```bash
# Backend essentials
node bin/install.js --pack java,spring,database,saas,security

# Vibe coding + AI agent engineering
node bin/install.js --pack vibe,agent-ai,core

# Only selected skills
node bin/install.js --skill spring-boot-engineering,mysql-query-optimization,saas-multi-tenancy

# Preview changes without writing
node bin/install.js --tool all --dry-run

# List available skills
node bin/install.js --list

# Remove only skills installed and still owned by this installer
node bin/install.js --tool all --uninstall
```

Available packs: `architecture`, `java`, `spring`, `database`, `saas`, `security`, `testing`, `devops`, `dsa`, `vibe`, `agent-ai`, `agent-engineering`, `reliability`, `core`.

## Installer safety

- Existing skill folders are skipped by default.
- The installer records hashes for folders it installs.
- If an installed skill is edited, normal reinstall and uninstall leave it untouched.
- `--force` explicitly permits replacing a pre-existing or edited target skill. Review the diff/backups first.
- Uninstall removes only unchanged skills recorded by this installer.
- The installer only writes to the tool skill directories and its own manifest; it does not change agent settings, credentials, or project application code.

## Verification

```bash
npm test
```

`npm test` checks skill names/frontmatter/size/checksum consistency and exercises installer safety, selection, dry-run, install, global install, and uninstall behaviour. These tests validate the package and installer; they do not certify generated code or prove the skills improve model accuracy.

## Skill quality and routing

Every skill follows a shared quality contract: a clear activation description, a positive example, at least two negative routing examples, measurable pass/fail success criteria, and an explicit context budget. Each `SKILL.md` is kept below 1,200 estimated tokens; deeper references belong in separate files and should be loaded only when relevant.

The repository includes:

- `docs/SKILL_AUTHORING_STANDARD.md` — mandatory authoring and evaluation rules.
- `templates/SKILL.md` — copy-ready skill template.
- `evals/routing-cases.json` — positive and negative routing regression prompts for all skills.
- `scripts/verify.js` and `test/skill-quality.test.js` — automated quality, context-size, catalogue, and integrity checks.

Run `npm test` before merging. Routing fixtures should also be run against each supported agent/model version; initial targets are >=90% positive recall and >=95% negative specificity. Passing local structural checks does not by itself prove model routing quality.

## Primary documentation references

- [Agent Skills specification](https://agentskills.io/)
- [Antigravity Agent Skills](https://antigravity.google/docs/skills/)
- [Codex Skills](https://developers.openai.com/codex/skills)
- [Claude Code Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Gemini CLI Agent Skills](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/creating-skills.md)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/reference/)
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/)
- [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
- [Redis Documentation](https://redis.io/docs/latest/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OpenTelemetry Java](https://opentelemetry.io/docs/languages/java/)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Security](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)

## Contributing

1. Add or update a skill folder under `skills/<skill-name>/SKILL.md`.
2. Link the authoritative documentation used for version-sensitive recommendations.
3. Include positive and negative routing examples, measurable success criteria, and a context budget.
4. Add regression prompts to `evals/routing-cases.json` when routing behavior changes.
5. Run `npm test` and report evaluation results for the supported agent/version.
6. Submit a pull request describing the skill's trigger, scope, and validation.

## License

Original content in this repository is licensed under the MIT License.
