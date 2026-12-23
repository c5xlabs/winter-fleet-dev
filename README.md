# ❄️ winter-fleet-dev

The C5X Labs workspace for developing [Winter Fleet](https://github.com/c5xlabs/winter-fleet): a winter workspace that
brings the fleet's hub, runner, CLI, web board, mocks, and conventions together in coordinated feature environments.
Winter Fleet was called Blizzard; checkout names, settings, and much of the documentation still say so.

Development of Winter itself happens in [winter-dev](https://github.com/c5xlabs/winter-dev).

## 🚀 Getting started

You need a GitHub account with an SSH key, since every repository is cloned over SSH, and a Linux host with Docker and
Compose v2, process-compose 1.122.0 or newer, mise, uv, and npm on a Node version winter-fleet's web apps support, such
as the one its [mise.toml](https://github.com/c5xlabs/winter-fleet/blob/master/mise.toml) pins.

1. Clone this repo.
2. Install the [winter CLI](https://github.com/c5xlabs/winter#-installation), then run `winter install` for the versions
   pinned in `.winter/config.toml` (Workspace) and `.winterrc` (the hub and runner clients), and
   `winter workspace setup` to clone projects and standalone extensions.
3. Run `winter workspace env create alpha`, then `winter workspace provision alpha`, then
   `winter workspace service up alpha --wait`.
4. Open the board at `http://localhost:10024`. It starts empty; the seeded mock stack in
   [hub-data-modes.md](context/project/hub-data-modes.md#workable-modes-preferred-first) fills it with test data.
5. Work in `alpha/`. Each project repo is a worktree on branch `alpha`.
6. `winter workspace service down alpha` stops the environment, `winter workspace service down workspace` stops the
   shared service it started, and `winter workspace env destroy alpha` removes its worktrees. A later `alpha` picks up
   what destroying keeps:
   - the `alpha` branch in each `projects/<name>/`, which may hold unpushed commits;
   - the stores in `alpha/.winter/state`, the Docker volume `wfd-alpha_postgres-data`, and the fixtures in
     `/tmp/winter-fleet-dev/fixtures/alpha`, which hold test data.

`winter workspace env export alpha` prints the environment's ports and URLs. This workspace uses service prefix `wfd`
and ports from 10000, so it runs beside winter-dev, which uses `wdv` and ports from 6000.

See `AGENTS.md` and [context/project/index.md](context/project/index.md) for workspace conventions. Never develop
against the hosted hub: [hub-data-modes.md](context/project/hub-data-modes.md) owns the safe alternatives.

## 🌲 Project repos

Declared in `.winter/config.toml` and managed by `winter workspace setup`. Source checkouts live in `projects/<name>/`;
development happens in `<env>/<name>/` worktrees.

| Checkout           | Repository                                                              | Role                                                        |
| ------------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------- |
| `blizzard`         | [winter-fleet](https://github.com/c5xlabs/winter-fleet)                 | Hub, runner, CLI, and web board                             |
| `blizzard-context` | [winter-fleet-context](https://github.com/c5xlabs/winter-fleet-context) | The conventions every fleet change is held to               |
| `blizzard-usage`   | [winter-fleet-usage](https://github.com/c5xlabs/winter-fleet-usage)     | Guidance for using a fleet                                  |
| `blizzard-mock`    | [winter-fleet-mock](https://github.com/c5xlabs/winter-fleet-mock)       | Mock coding harnesses, forge, hub, and runner               |
| `winter-planning`  | [winter-planning](https://github.com/c5xlabs/winter-planning)           | Suite product planning; the fleet's is in `projects/fleet/` |

[context/project/repos.md](context/project/repos.md) owns what each is for and which are shared with winter-dev.

## 🧩 Installed extensions

Standalone repos in `.winter/config.toml` are installed once under `.winter/ext/`, not worktreed per feature:

- **[winter-canon](https://github.com/c5xlabs/winter-canon)** — universal harness conventions
- **[winter-context](https://github.com/c5xlabs/winter-context)** — shared engineering governance
- **[winter-context-planning](https://github.com/c5xlabs/winter-context-planning)** — product and engineering planning
  governance
- **[winter-planning](https://github.com/c5xlabs/winter-planning)** — suite product planning
- **[winter-github](https://github.com/c5xlabs/winter-github)** — GitHub issue tooling
- **[winter-workflow](https://github.com/paul-gross/winter-workflow)** — the build skills and agents this workspace's
  conventions call for
- **[winter-fleet-usage](https://github.com/c5xlabs/winter-fleet-usage)** — guidance for using Winter Fleet
- **[winter-fleet-context](https://github.com/c5xlabs/winter-fleet-context)** — the fleet's own conventions

winter-dev installs the same list in the same order, without the last. `winter-planning`, `winter-fleet-usage`, and
`winter-fleet-context` are also project repos; their installed copies are updated independently of feature worktrees.
The Docker and process-compose service providers are built into the workspace CLI.

### Private repositories

The workspace works without these. If you can read them, declare them in the gitignored `.winter/config.local.toml`:

```toml
[[project_repository]]
name = "winter-strategy"
url = "git@github.com:c5xlabs/winter-strategy.git"

[[project_repository]]
name = "blizzard-infra"
url = "git@github.com:paul-gross/blizzard-infra.git"
main_branch = "master"
```

Setup lists `blizzard-infra` in the generated `AGENTS.winter.md`, which sends agents to its operator docs.

Run `winter workspace setup` after changing the repository declarations.

## Contributing

winter-fleet-dev is built by its maintainers and the agents they run. Ideas and suggestions are very welcome.
[CONTRIBUTING.md](./CONTRIBUTING.md) says how a change lands here.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each version converts to Apache License 2.0 two
years after it is made available. See [LICENSE](./LICENSE).
