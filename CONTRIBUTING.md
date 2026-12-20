# Contributing

Thanks for improving the Backend Engineering Agent Skills collection.

## Add or edit a skill

1. Create or update `skills/<skill-name>/SKILL.md`.
2. Use the Agent Skills format with YAML frontmatter containing `name` and a clear `description`.
3. Keep one skill focused on a recognizable task. Explain when it should and should not be used.
4. Give a safe, evidence-based workflow: inspect the codebase, confirm versions, plan, implement, test, and report what was verified.
5. Prefer official documentation and standards. Do not invent APIs or treat unverified community guidance as authoritative.
6. Include security boundaries, tenant isolation, error handling, and rollback considerations where relevant.
7. Do not include credentials, API keys, private data, or destructive commands without a confirmation and recovery path.
8. Update `sources.json` and its hashes using the verifier's documented workflow when required.

## Run checks

```bash
node scripts/verify.js
node --test test/installer.test.js
```

## Pull request checklist

- [ ] Skill name matches its folder and frontmatter.
- [ ] Description explains the task trigger and expected outcome.
- [ ] Guidance is specific, testable, and version-aware.
- [ ] Security-sensitive guidance references authoritative documentation.
- [ ] No secrets or user-specific data are included.
- [ ] Installer and verification tests pass.

## Scope

This project is a curated set of agent instructions, not a substitute for official product documentation, application tests, threat modelling, or human review.