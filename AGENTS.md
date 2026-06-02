# AGENTS.md

Guidance for AI agents working in this repository.

## Repository overview

`cursor-init` is a minimal GitHub starter repository. It currently contains only `README.md` (title: **cursor-init**). There is no application source, package manifests, Docker Compose, CI configuration, or automated tests yet.

## Standard commands

Not applicable until a stack is added (for example `package.json`, `pyproject.toml`, or `Makefile`). When you add one, document lint, test, build, and dev-server commands here and in `README.md`.

## Cursor Cloud specific instructions

- **No runtime services** are defined in this repo. Nothing needs to be started for local development today.
- **Update script** (VM startup): `true` — there are no project dependencies to refresh. Extend the update script when lockfiles or install scripts are added (for example `npm ci`, `pnpm install`, or `uv sync`).
- **Toolchain on the Cloud VM** (verified 2026-06-02): Node.js v22, npm 10.x, pnpm 10.x, Python 3.12, git. Docker is not required for the current tree.
- **Smoke check** when validating the environment: `git status` on `main`, read `README.md`, and run `node -e "console.log('ok')"` or `python3 -c "print('ok')"` until a real stack defines its own commands.
- **Adding a real product**: introduce manifests and a `README` section with install, dev server, lint, and test commands; then update this file and the VM `update_script` accordingly.
