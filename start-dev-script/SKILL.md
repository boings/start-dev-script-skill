---
name: start-dev-script
description: Adds a simple project-root ./start-dev script so a developer can start unfamiliar projects from any shell, including fish. Use when creating, updating, onboarding, or reviewing a software project, especially when the project has multiple languages, package managers, services, or unclear development startup commands.
---

# Start Dev Script

## Principle

Every runnable project should have a root-level `./start-dev` command that starts the local development experience without requiring the developer to remember framework-specific commands.

The script must work when launched from fish as `./start-dev`, so write it as an executable script with a shebang. Do not make it depend on fish syntax.

## Workflow

1. Inspect the project to find the canonical development command:
   - `package.json` scripts such as `dev`, `start`, or framework-specific commands.
   - `Makefile`, `justfile`, `Taskfile.yml`, `docker-compose.yml`, `compose.yml`, or repo docs.
   - Language-specific entry points such as Cargo, Python, Go, Ruby, or Elixir commands.
2. Add a root `start-dev` script that delegates to the existing project command.
3. Make it executable.
4. Add a short README or contributor-doc note only if the project already documents local setup.
5. If users are likely to type `./start-app`, add a tiny `start-app` wrapper that execs `./start-dev`.
6. Verify the command far enough to prove it routes correctly, without leaving long-running servers behind.

## Script Guidelines

- Prefer `#!/usr/bin/env sh` for simple scripts.
- Use `set -eu` unless the project needs looser behavior.
- Resolve the script directory and `cd` to the project root before running commands.
- Delegate to existing package-manager scripts instead of duplicating framework logic.
- Use `exec` for the final long-running dev command.
- Preserve useful environment overrides such as `PORT`, `HOST`, or project-specific env vars.
- Avoid global installs, destructive setup, or hidden dependency changes.
- If dependencies are missing, print the exact install command or point to the existing setup docs.

## Example

```sh
#!/usr/bin/env sh
set -eu

ROOT_DIR=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
cd "$ROOT_DIR"

if command -v pnpm >/dev/null 2>&1 && [ -f pnpm-lock.yaml ]; then
  exec pnpm dev
fi

if command -v npm >/dev/null 2>&1 && [ -f package.json ]; then
  exec npm run dev
fi

echo "No supported dev command found. Check README.md for setup instructions." >&2
exit 1
```

## Multi-Service Projects

For projects with multiple services:

- Prefer an existing orchestrator: `docker compose up`, `make dev`, `just dev`, `turbo dev`, `pnpm dev`, or equivalent.
- If no orchestrator exists, create the smallest script that starts the primary app and clearly reports required companion services.
- Do not invent a complex process manager unless the user asks for it.

## Verification

Before considering the change done:

- Run `git diff` to confirm the script is scoped.
- Check executable permissions with `ls -l start-dev`.
- Run a non-invasive check such as `./start-dev --help` only if the delegated command supports it.
- For long-running dev servers, use a short timeout or start it only long enough to confirm it launches, then stop it.
