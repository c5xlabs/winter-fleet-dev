# Verifying winter-fleet-dev

These methods verify the workspace configuration itself. Each project in it declares its own.

## Commands

Run from the repository root.

| Method                             | Command                         |
| ---------------------------------- | ------------------------------- |
| `winter-fleet-dev:markdown-format` | `npx --yes dprint@0.55.2 check` |
| `winter-fleet-dev:markdown-lint`   | `uvx rumdl@0.2.54 check .`      |

[CI](../../.github/workflows/ci.yml) runs both on every push and pull request. Change a tool version in both files.
Formatting is applied with `npx --yes dprint@0.55.2 fmt`.

## Manual testing

### Workspace configuration (`winter-fleet-dev:manual-config`)

Owed after changing `.winter/`, `.winterrc`, or the README's Getting started, in a checkout that holds the change.

- Repositories, extensions, and managed content: run `winter workspace setup`, then `winter workspace doctor`. A pass
  completes both without a failure the change introduced.
- Provisioning, ports, and services: follow the README's Getting started with a `tool:scratch-env`, build the starter
  world and reset it as [hub-data-modes.md](../project/hub-data-modes.md) says, then stop and destroy the environment. A
  pass shows every service healthy in `winter workspace service status <env>` and the hub answering on `$BZ_HUB_PORT` at
  `/api/health`, both after `up` and after the reset.

**Gap**: CI does not load the configuration, so nothing automated catches a mistake in it.

**Gap**: no method exercises `tools/live-runner-proxy/` or the skills in `skills/`; only their Markdown is checked.

## Tools

`tool:scratch-env` — `winter workspace env create <env>` makes a disposable feature environment to try a change in;
`winter workspace env destroy <env>` removes it. The README's Getting started lists what destroying keeps.
