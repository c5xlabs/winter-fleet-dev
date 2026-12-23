# The repo inventory

| Repo               | Role                                                                                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `blizzard`         | The main application — hub, runner, CLI, web board.                                                                                                                |
| `blizzard-context` | The blizzard conventions harness — worktreed for editing, and installed as an extension (`.winter/ext/context`) so its rules load into every agent context.        |
| `blizzard-usage`   | Product usage guidance, installed at `.winter/ext/usage`. Workspace-specific policy stays in [blizzard-binding.md](./blizzard-binding.md).                         |
| `blizzard-mock`    | The mock fleet: mock coding harnesses, mock forge, mock hub/runner, mock-data CLI.                                                                                 |
| `winter-planning`  | The suite's product intent; blizzard's is under `projects/fleet/`. Worktreed for amending blizzard's epics; read at `.winter/ext/planning`. See below.             |
| `winter-strategy`  | The platform's strategic direction — product structure, naming, brand, presentation. Private; where declared, one copy at `.winter/ext/strategy`, never worktreed. |

**A fleet worker amends `winter-planning` only where its chunk's build departs from it.** When the epic the chunk builds
has a spec, slice, or engineering requirement the work proves wrong, incomplete, or stale, the chunk commits the
correction in its feature env's `winter-planning` worktree, in the same chunk as the build, following
[winter-context-planning's contributing rules](../../.winter/ext/planning-context/context/contributing.md). Read it to
plan at `.winter/ext/planning`; never edit that copy.

- **Only under `projects/fleet/`.** The repo is suite-wide; every other project's intent belongs to that project.
- **Only the epic the chunk builds**, plus a stale citation elsewhere under `projects/fleet/` the work itself moved.
- **Never product intent or its standing**: the charter, milestones, product requirements, decisions, an epic's
  refinement grade, or its status. When the work shows one of those is wrong, name the change in the chunk's
  retrospective for the operator to make.

## Shared with winter-dev

`winter-canon`, `winter-context`, `winter-context-planning`, `winter-github`, `winter-planning`, and `blizzard-usage`
are the same repos winter-dev uses. Each workspace keeps its own clones, so a change reaches the other workspace only
through the remote.

Checkout names differ from the GitHub names: `blizzard`, `blizzard-context`, `blizzard-usage`, and `blizzard-mock` are
clones of `winter-fleet`, `winter-fleet-context`, `winter-fleet-usage`, and `winter-fleet-mock` under `c5xlabs`. The
scripts, CI, and docs of those repos find each other by the checkout names, so keep them.

## Repos declared per machine

`winter-strategy` and `blizzard-infra` are private, so each machine whose operator can read them declares them in the
gitignored `.winter/config.local.toml`; see the [README](../../README.md#private-repositories). `blizzard-infra` holds
the operator docs for our hub and runner machines, and is both a project and an extension at `.winter/ext/infra`.
