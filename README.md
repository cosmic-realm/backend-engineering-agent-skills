# Backend Engineering Agent Skills

42 backend-focused Agent Skills for Java, Spring Boot, MySQL, Redis, SaaS/CMS architecture, authentication, security, DevOps, DSA, and AI-assisted engineering.

**Supported agents:** Antigravity · OpenAI Codex · Claude Code · Gemini CLI

## Get the source bundle

The complete source archive is stored as Base64 text parts under `.bundle/`. Clone this repository and reconstruct the original source:

```bash
git clone https://github.com/cosmic-realm/backend-engineering-agent-skills.git
cd backend-engineering-agent-skills
cat .bundle/source.tar.xz.b64.part-* | base64 -d > source.tar.xz
tar -xJf source.tar.xz
```

## Apply the skill-quality upgrade

Apply the quality overlay after extracting the original source archive. Use these parts in this exact order; the corrected segments are split where needed to preserve file integrity:

```bash
cat \
  .bundle/quality-upgrade.tar.xz.b64.part-01 \
  .bundle/quality-upgrade-corrected/part-02a \
  .bundle/quality-upgrade-corrected/part-02b \
  .bundle/quality-upgrade.tar.xz.b64.part-03 \
  .bundle/quality-upgrade-corrected/part-04a \
  .bundle/quality-upgrade-corrected/part-04b \
  .bundle/quality-upgrade-corrected/part-05a \
  .bundle/quality-upgrade-corrected/part-05b \
  .bundle/quality-upgrade.tar.xz.b64.part-06 \
  .bundle/quality-upgrade-corrected/part-07a \
  .bundle/quality-upgrade-corrected/part-07b \
  .bundle/quality-upgrade.tar.xz.b64.part-08 \
  | base64 -d > quality-upgrade.tar.xz

tar -xJf quality-upgrade.tar.xz -C backend-engineering-agent-skills
cd backend-engineering-agent-skills
npm test
```

**Windows PowerShell:** run from the cloned repository root, after extracting the original archive:

```powershell
$parts = @(
  ".bundle/quality-upgrade.tar.xz.b64.part-01",
  ".bundle/quality-upgrade-corrected/part-02a",
  ".bundle/quality-upgrade-corrected/part-02b",
  ".bundle/quality-upgrade.tar.xz.b64.part-03",
  ".bundle/quality-upgrade-corrected/part-04a",
  ".bundle/quality-upgrade-corrected/part-04b",
  ".bundle/quality-upgrade-corrected/part-05a",
  ".bundle/quality-upgrade-corrected/part-05b",
  ".bundle/quality-upgrade.tar.xz.b64.part-06",
  ".bundle/quality-upgrade-corrected/part-07a",
  ".bundle/quality-upgrade-corrected/part-07b",
  ".bundle/quality-upgrade.tar.xz.b64.part-08"
)
$b64 = ($parts | ForEach-Object { Get-Content $_ -Raw }) -join ''
[IO.File]::WriteAllBytes('quality-upgrade.tar.xz', [Convert]::FromBase64String($b64))
tar -xJf quality-upgrade.tar.xz -C backend-engineering-agent-skills
Set-Location backend-engineering-agent-skills
npm test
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

## Make skill activation precise

The quality upgrade adds a consistent contract to all 42 skills:

- **Activation descriptions:** task-specific cues plus one positive prompt example.
- **Negative examples:** explicit cases where the skill should not activate, helping avoid overlap with neighbouring skills.
- **Measurable success criteria:** checkable outcomes that require evidence such as a passing test, a reviewed migration, a measured query plan, or a documented decision.
- **Context budget:** progressive disclosure, with a target of no more than 1,200 estimated tokens per skill body; load only the relevant skill and fetch deeper references only when needed.
- **Routing evaluations:** 42 positive activation cases and 84 negative cases in `evals/routing-cases.json`.

The authoring standard and starter template are in `docs/SKILL_AUTHORING_STANDARD.md` and `templates/SKILL.md`. Evaluation guidance sets target thresholds of at least 90% positive recall and 95% negative specificity. These are evaluation targets, not claimed benchmark results; run the prompt cases against each agent/model to measure actual routing quality.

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
npm test
node scripts/verify.js
```

The quality gate checks all 42 skill definitions, required positive/negative activation examples, measurable success criteria, context-budget limits, routing fixture coverage, package integrity, and installer behavior. The suite currently contains 10 local tests. Structural tests do not replace model-based routing evaluations or a full security audit.

## Repository structure (after extraction and quality upgrade)

```text
backend-engineering-agent-skills/
├── skills/                 # 42 individual SKILL.md folders
├── bin/install.js          # Installer for all four agents
├── docs/                   # Skill authoring standard
├── templates/              # New-skill template
├── evals/                  # Positive/negative routing cases and eval guide
├── scripts/verify.js       # Skill quality/integrity checks
├── test/                   # Installer and skill-quality tests
├── sources.json            # Skill catalogue and source metadata
└── LICENSE
```

## Security

Agent skills are instructions, not a substitute for engineering judgment. Review a skill before enabling it, keep command approval enabled, never paste secrets into prompts, and run project tests and security checks before merging generated code.

## License and provenance

The included original materials are MIT licensed. Review the source and license metadata bundled with the skills before redistribution or modification. Do not remove upstream attribution where applicable. See [SOURCES.md](SOURCES.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Keep each skill focused, actionable, source-grounded, and testable.
