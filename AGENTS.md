# AGENTS.md

## Cursor Cloud specific instructions

This is a skeleton/test repository ("Cursor Test") with no application code, dependencies, or services. The repo contains only a `README.md`.

### Current state
- **No application code** — no source files, no entry points.
- **No dependency manifests** — no `package.json`, `requirements.txt`, `Gemfile`, `go.mod`, etc.
- **No build/test/lint tooling** — no test frameworks, linters, or build systems configured.
- **No services** — nothing to start, no Docker/docker-compose configuration.

### For future agents
Once application code is added to this repository, update this file with:
- How to install dependencies (and the update script via `SetupVmEnvironment`).
- How to run lint, tests, build, and dev server.
- Any non-obvious startup caveats or environment requirements.
