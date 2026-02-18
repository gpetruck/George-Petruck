# CLAUDE.md

This file provides guidance for AI assistants (such as Claude) working in this repository. Update this file as the project evolves.

## Repository Overview

**Repository:** George-Petruck
**Status:** Newly initialized — no source code has been added yet.

When code is added, update this section with:
- Project purpose and description
- Primary language(s) and framework(s)
- Links to external documentation or design docs

---

## Directory Structure

Document the layout here once source files exist. Typical structure to aim for:

```
George-Petruck/
├── CLAUDE.md          # This file
├── README.md          # Human-facing project documentation
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Additional documentation
└── .github/           # CI/CD workflows (GitHub Actions)
```

---

## Development Workflow

### Branching Convention

- **Main branch:** `main` (or `master`)
- **Feature branches:** `feature/<short-description>`
- **Bug fix branches:** `fix/<short-description>`
- **AI-generated branches:** `claude/<description>-<session-id>`

Always develop on a dedicated branch. Never commit directly to `main`.

### Commit Messages

Use clear, imperative-style commit messages:
- `Add user authentication module`
- `Fix null pointer in data parser`
- `Refactor database connection pooling`

Avoid vague messages like `fix stuff` or `update`.

### Pull Requests

- Keep PRs focused on a single concern.
- Include a description of what changed and why.
- Reference any related issues (`Closes #123`).

---

## Commands

Update this section with the actual commands once a build system is in place.

### Build

```bash
# Example — replace with actual build command
make build
# or
npm run build
# or
cargo build
```

### Run Tests

```bash
# Example — replace with actual test command
make test
# or
npm test
# or
pytest
# or
cargo test
```

### Lint / Format

```bash
# Example — replace with actual lint/format commands
npm run lint
# or
ruff check .
# or
cargo clippy
```

Always run tests and linting before committing changes.

---

## Key Conventions for AI Assistants

### General Rules

1. **Read before modifying.** Always read the relevant file(s) before making edits. Never guess at content.
2. **Minimal changes.** Only change what is necessary to complete the task. Do not refactor, add comments, or improve surrounding code unless explicitly asked.
3. **No unnecessary files.** Do not create new files unless the task requires it. Prefer editing existing files.
4. **No security vulnerabilities.** Avoid introducing command injection, SQL injection, XSS, or other OWASP Top 10 vulnerabilities.
5. **No over-engineering.** Do not add abstractions, helpers, or utilities for one-time use. Do not design for hypothetical future requirements.

### Git Operations

- Develop on the branch specified in the task (typically a `claude/` branch).
- Commit with descriptive messages explaining the change.
- Push with `git push -u origin <branch-name>`.
- Never force-push to `main` or `master`.

### Working with an Empty Repository

Since this repository has no existing code yet:
- When adding the first source files, also add a `.gitignore` appropriate to the language/framework.
- Create a `README.md` alongside any initial source code.
- Set up linting and testing from the start rather than retrofitting later.

---

## Testing Philosophy

- Write tests alongside new features, not after.
- Tests should be deterministic and not depend on external services unless mocked.
- Aim for coverage of critical paths and edge cases, not 100% line coverage as a goal in itself.

---

## Updating This File

This file should be updated whenever:
- A new language, framework, or major dependency is added.
- The build, test, or lint commands change.
- New conventions or architectural decisions are established.
- The directory structure changes significantly.
