# Publish this folder as a GitHub repository

The repository files are ready, but the connected GitHub integration used for this task can edit existing repositories and cannot create a new remote repository. Create the empty remote once, then push this folder.

1. Open [GitHub New Repository](https://github.com/new).
2. Set the repository name to `backend-engineering-agent-skills`. Choose Public or Private as you prefer.
3. Do **not** initialize with a README, license, or `.gitignore`; those files are already included here.
4. Extract this archive, open a terminal in the `backend-engineering-agent-skills` directory, and run:

```bash
git init -b main
git add .
git commit -m "feat: add backend engineering agent skills"
git remote add origin https://github.com/cosmic-realm/backend-engineering-agent-skills.git
git push -u origin main
```

If GitHub prompts for authentication, use Git Credential Manager or `gh auth login`; do not paste a personal access token into source files or chat.

After the repository is created, future installs are:

```bash
git clone https://github.com/cosmic-realm/backend-engineering-agent-skills.git
cd backend-engineering-agent-skills
node bin/install.js --tool all
```
