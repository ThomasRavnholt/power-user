# Repository Guidelines

This repository organizes AI power-user setups by task, with shared skills available across tasks. Each task directory must include an `agents.overwrite.md` file defining the instructions for agents working in that task.

## Project Structure & Module Organization

- `tasks/`: task-specific setups; each subdirectory contains an `agents.overwrite.md` file.
- `tasks/content-engine/`: the initial task, including a content template and theme files.
- `tasks/content-engine/themes/`: Markdown theme definitions used to guide content output.
- `skills/`: shared prompts, snippets, and scripts usable by any task.
- `docs/`: general documentation and conventions.

## Build, Test, and Development Commands

No build system is configured yet. If you add tooling, document the exact commands here (e.g., `npm test`, `make lint`).

## Coding Style & Naming Conventions

- Use `kebab-case` for directory and file names (e.g., `content-engine`, `agents.overwrite.md`).
- Use Markdown for instructions and templates.
- Keep instruction files short and actionable.

## Testing Guidelines

No automated tests yet. If you add scripts, include a minimal validation command (e.g., `node scripts/validate.js`).

## Commit & Pull Request Guidelines

- No established commit convention yet; recommended format: `type(scope): summary`.
- PRs should describe the task directory affected and link any relevant issues.

## Agent-Specific Instructions

- Every task directory must include `agents.overwrite.md`.
- Shared reusable assets belong in `skills/` and should be referenced, not duplicated.
