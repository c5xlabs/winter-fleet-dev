# Winter workspace

We are working in a multi-repository, multi-worktree development workspace: several project repositories are cloned into
it, and the **winter** framework manages its worktrees, service orchestration, and agent tooling. All feature
development happens in feature environments, each composed of per-project worktrees — never in the source checkouts — so
multiple agents can work in parallel in different feature environments without interfering with one another. The project
repositories carry no knowledge of winter; every piece of workspace configuration lives in the workspace itself.

Each of the following files declares fundamental pieces pertinent to every task and is imported eagerly:

- IMPORTANT: @context/project/index.md — workspace-owned project context
- IMPORTANT: @AGENTS.winter.md — the winter-generated declaration of installed winter extensions
- IMPORTANT: @AGENTS.local.md — this machine's local settings, where the file exists

Before merging, pushing, or delivering work, read [context/project/contributing.md](./context/project/contributing.md).

Before changing this repository itself, rather than a project in it, read [CONTRIBUTING.md](./CONTRIBUTING.md) for how a
change lands and [context/verification/index.md](./context/verification/index.md) for how it is verified.

## Winter CLI

Run every workspace command as `winter workspace <command>`; `winter` starts the version pinned in
`.winter/config.toml`. Multi-repo operations — status, fetch, pull, connect, push, diff — go through it; single-repo
work — staging, committing, resolving conflicts, interactive rebase — uses raw git.

Some installed extensions still name the former CLI's commands, such as `winter ws status`, or its pages under
`workspace:/context/winter/`. Neither exists here: find the current command with `winter workspace help` and its
guidance with `winter workspace context topics`.

<!-- dprint-ignore-start -->

<!-- >>> winter-workspace/safety (managed by winter) -->

## Workspace safety

- Bring a feature environment up in order: `winter workspace env create <env>`, then `winter workspace provision <env>`,
  then `winter workspace service up <env>`. Never run or exercise an environment that has not been provisioned.
- Never run a destructive command against a live environment you do not intend to change. Commands such as `checkout`,
  `reset --hard`, `restack`, `prune`, `env reset`, `env clean`, `env destroy`, `provision clean`, and `provision --destroy`
  can discard changes, delete data, or run configured commands. Check which targets match and try a scratch environment
  first. `env destroy` can also stop services, remove service state, and tear down nested environments and services.
- `winter workspace context` prints this Workspace version's guidance, `winter workspace context topics` lists every
  topic, and `winter workspace context <group>/<command>`, as in `env/create`, gives a command's details. Other documents
  cite a topic as `winter:/workspace/<topic>`.
<!-- <<< winter-workspace/safety -->

<!-- dprint-ignore-end -->
