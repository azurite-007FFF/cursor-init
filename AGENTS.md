# AGENTS.md

Guidance for AI agents working in this repository.

## Repository overview

`cursor-init` is a minimal GitHub starter repository. It currently contains only `README.md` (title: **cursor-init**). There is no application source, package manifests, Docker Compose, CI configuration, or automated tests yet.

## Standard commands

Not applicable until a stack is added (for example `package.json`, `pyproject.toml`, or `Makefile`). When you add one, document lint, test, build, and dev-server commands here and in `README.md`.

## Cursor Cloud specific instructions

- **No runtime services** are defined in this repo. Nothing needs to be started for local development today.
- **Update script** (VM startup): no-op — there are no project dependencies to refresh. Future agents should extend the update script when lockfiles or install scripts are added.
- **Toolchain on the Cloud VM** (verified): Node.js v22, npm, pnpm, Python 3.12, git. Docker is not required for the current tree and was not installed in the sandbox used for setup.
- **Smoke check** when validating the environment: `git status` on `main`, read `README.md`, and run `node -e "console.log('ok')"` or `python3 -c "print('ok')"` once a language runtime is needed for your stack.
- **Adding a real product**: introduce the usual manifests and a `README` section with install, dev server, lint, and test commands; then update this file and the VM `update_script` accordingly.
