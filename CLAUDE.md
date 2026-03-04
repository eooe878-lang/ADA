# CLAUDE.md — AI Assistant Guide for ADA

This file provides guidance for AI assistants (Claude and others) working in this repository. Keep it up to date as the project evolves.

---

## Repository Overview

**Project:** ADA
**Repository:** `eooe878-lang/ADA`
**Remote:** `http://local_proxy@127.0.0.1:48113/git/eooe878-lang/ADA`

This repository is in early initialization. As the project grows, update this file to reflect the actual tech stack, structure, and conventions.

---

## Repository Structure

```
ADA/
├── CLAUDE.md        # This file — AI assistant guidance
└── README.md        # Project overview
```

Update this section whenever new directories or significant files are added.

---

## Git Workflow

### Branches

- `main` — primary branch on the remote (`origin/main`)
- `master` — local default branch
- `claude/<session-id>` — AI-generated feature branches (naming convention enforced)

### Branch Naming for AI Sessions

When Claude Code creates a branch, it must follow this pattern:

```
claude/<descriptive-slug>-<session-id>
```

Example: `claude/claude-md-mmcgyqqmlwpcj1lh-YYo67`

**Never push to a branch that does not start with `claude/` and end with the matching session ID** — pushes to other branches will be rejected with HTTP 403.

### Push Protocol

```bash
git push -u origin <branch-name>
```

If the push fails due to a network error, retry with exponential backoff:
- Wait 2s → retry
- Wait 4s → retry
- Wait 8s → retry
- Wait 16s → retry

Do not retry on authentication or authorization failures (HTTP 403/401).

### Commit Messages

Write clear, descriptive commit messages in the imperative mood:

```
Add user authentication module
Fix off-by-one error in pagination
Refactor database connection pooling
```

---

## Development Workflows

> This project is in early stages. Fill in these sections as the stack is chosen.

### Setup

```bash
# Clone the repository
git clone http://local_proxy@127.0.0.1:48113/git/eooe878-lang/ADA
cd ADA
```

### Running the Project

_Not yet configured. Update this section when a build system or entry point is established._

### Running Tests

_No test suite configured yet. When tests are added, document the commands here._

### Linting / Formatting

_No linter or formatter configured yet. Document tools and commands when added._

---

## Code Conventions

> Define conventions here as code is written. Suggested defaults:

- Prefer clarity over cleverness.
- Keep functions small and single-purpose.
- Write tests alongside new features.
- Avoid introducing dependencies without discussion.
- Do not commit secrets, credentials, or environment-specific config.

---

## AI Assistant Behavior Guidelines

### Do

- Read existing files before editing them.
- Make focused, minimal changes that address the stated task.
- Commit and push work to the designated `claude/` branch.
- Update this `CLAUDE.md` when project structure or conventions change.
- Use the smallest change necessary to solve the problem.

### Do Not

- Push to `main`, `master`, or any non-`claude/` branch without explicit permission.
- Add unnecessary abstractions, boilerplate, or "nice to have" code.
- Delete or overwrite files without understanding their purpose.
- Leave half-finished changes uncommitted.
- Assume requirements — ask before making large structural decisions.

### Security

- Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
- Validate inputs at system boundaries (user input, external APIs).
- Do not store secrets in code or commit `.env` files.

---

## Updating This File

Whenever the project's structure, tooling, or conventions change in a meaningful way, update the relevant section of this file as part of the same commit. This keeps the guide accurate for future AI sessions.
