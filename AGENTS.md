# Repository Guidelines

## Project Structure & Module Organization
This repository is a Kubernetes troubleshooting knowledge base for agent workflows.

- `skills/<topic>/SKILL.md`: runbook-style diagnostic guides (one skill per directory).
- `QWEN.md`: primary operational context, safety rules, and response format.
- `settings.json`: local runtime settings (context file + Kubernetes MCP server).

Keep new troubleshooting content inside `skills/` using a dedicated folder (for example, `skills/k8s-dns/SKILL.md`).

## Build, Test, and Development Commands
There is no compile/build step in this repo; contributions are Markdown and config changes.

- `rg --files`: list tracked files quickly.
- `rg "^# Skill:" skills/*/SKILL.md`: verify each skill has a top-level title.
- `sed -n '1,120p' skills/<name>/SKILL.md`: preview a runbook section before committing.

If you use the Kubernetes MCP integration, confirm local tooling is available:
- `npx mcp-server-kubernetes --help`

## Coding Style & Naming Conventions
Use concise, operational Markdown focused on actionable diagnosis.

- Headings: start with `# Skill: <problem>` and then `## Descripción`, `## Pasos`, etc.
- Commands: wrap all shell examples in fenced `bash` blocks.
- Placeholders: use angle-bracket variables like `<namespace>`, `<pod>`, `<service>`.
- Directory naming: `skills/k8s-<symptom>` in lowercase kebab-case.
- Keep prose short; prefer bullet points over long paragraphs.

## Testing Guidelines
No automated test suite is defined. Validate changes by:

- Running Markdown sanity checks with `rg` (headings, placeholders, command blocks).
- Manually reviewing command correctness against current Kubernetes CLI usage.
- Ensuring runbooks include both diagnosis steps and resolution criteria/causes.

## Commit & Pull Request Guidelines
Git history is not available in this workspace snapshot, so follow a consistent convention:

- Commits: use Conventional Commit style, e.g. `docs(skills): add image pull troubleshooting steps`.
- PRs should include: purpose, impacted skill paths, sample command snippets updated, and risk notes (especially for production-affecting guidance).
- Link related incident/ticket IDs when applicable.

## Security & Operational Safety
Treat all commands as production-sensitive unless stated otherwise.

- Do not include destructive commands (`delete`, node drain, RBAC edits) without explicit warning text.
- Prefer read-only diagnostics first, then clearly label any action requiring human approval.
