# Backend Engineering Agent Skills

42 backend-focused Agent Skills for Java, Spring Boot, MySQL, Redis, SaaS/CMS architecture, authentication, security, DevOps, DSA, and AI-assisted engineering.

**Supported agents:** Antigravity · OpenAI Codex · Claude Code · Gemini CLI

## Get the source bundle

The complete source archive is stored in six Base64 text parts under `.bundle/` so it can be versioned in GitHub. Clone this repository, reconstruct the archive, and extract it:

```bash
git clone https://github.com/cosmic-realm/backend-engineering-agent-skills.git
cd backend-engineering-agent-skills
cat .bundle/source.tar.xz.b64.part-* | base64 -d > source.tar.xz
tar -xJf source.tar.xz
cd backend-engineering-agent-skills
```

**Windows PowerShell:**

```powershell
git clone https://github.com/cosmic-realm/backend-engineering-agent-skills.git
Set-Location backend-engineering-agent-skills
$parts = Get-ChildItem .bundle/source.tar.xz.b64.part-* | Sort-Object Name
$b64 = ($parts | ForEach-Object { Get-Content $_ -Raw }) -join ''
[IO.File]::WriteAllBytes('source.tar.xz', [Convert]::FromBase64String($b64))
tar -xJf source.tar.xz
Set-Location backend-engineering-agent-skills
```

## Install

Requires Node.js 18 or newer. Run from the extracted project directory:

```bash
# Preview; makes no changes
node bin/install.js --dry-run

# Install all skills for all supported agents in this project
node bin/install.js --tool all

# Install globally for your user
node bin/install.js --tool all --global

# Install for one agent
node bin/install.js --tool antigravity
node bin/install.js --tool codex
node bin/install.js --tool claude
node bin/install.js --tool gemini

# Install selected skills only
node bin/install.js --skill spring-boot-engineering,mysql-query-optimization,redis-engineering

# List skills / uninstall managed skills
node bin/install.js --list
node bin/install.js --uninstall
```

Restart the relevant coding agent after installation.

## Skill areas

- Java and Spring Boot: Java engineering, Spring Boot, Spring Data JPA, Spring Security, transactions.
- Data: MySQL schema design and query optimization, Redis engineering, migrations.
- SaaS: multi-tenancy, CMS builder, subscriptions and entitlements.
- Identity and security: OAuth2/OIDC/SSO, API security, application security, file storage security.
- Backend design: REST APIs, OpenAPI contracts, rate limiting, background jobs, events, resilience, system design.
- Quality and delivery: TDD, Testcontainers, debugging, code review, CI/CD, Docker, Kubernetes, observability, production readiness.
- AI-assisted engineering: vibe coding, specifications, planning, agent context/orchestration, token optimization.
- Fundamentals: DSA with Java.

## Agent skill locations

| Agent | Project directory | User/global directory |
|---|---|---|
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Gemini CLI | `.agents/skills/` | `~/.agents/skills/` |

The installer deduplicates shared project destinations, tracks its own files, and does not overwrite existing skills by default. Use `--force` only when you intentionally want to replace an existing or edited skill.

## Verify

```bash
node scripts/verify.js
node --test test/installer.test.js
```

Validation passes for all 42 skill definitions and all 8 installer tests in the source bundle. These checks validate metadata, integrity, and installer behavior; they are not a full security audit or a guarantee that every recommendation fits every production environment.

## Repository structure (after extraction)

```text
backend-engineering-agent-skills/
├── skills/                 # 42 individual SKILL.md folders
├── bin/install.js          # Installer for all four agents
├── docs/                   # Agent path notes
├── scripts/verify.js       # Skill metadata/integrity checks
├── test/                   # Installer tests
├── sources.json            # Skill catalogue and source metadata
└── LICENSE
```

## Security

Agent skills are instructions, not a substitute for engineering judgment. Review a skill before enabling it, keep command approval enabled, never paste secrets into prompts, and run project tests and security checks before merging generated code.

## License and provenance

The included original materials are MIT licensed. Review the source and license metadata bundled with the skills before redistribution or modification. Do not remove upstream attribution where applicable. See [SOURCES.md](SOURCES.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Keep each skill focused, actionable, source-grounded, and testable.
