# Developing a feature env against hub data

Goal: work in a feature env (`alpha`/`beta`/…) but see realistic — or real — fleet data.

**Do not point board or UI development at the hosted hub, `https://blizzard.grosscode.net`.** It is a **public,
authenticated, real** fleet driving real work, and a board served by `ng serve` is a *real* client: clicking Pause in it
pauses a real chunk, over the internet, against a hub other people can see. UI work runs against a **local, non-live
hub**; the hosted one is for operator-driven inspection only, using [our fleet binding](./blizzard-binding.md) and
[usage connection guidance](../../.winter/ext/usage/context/connection.md).

## What data is actually reachable

The live hub's store is not reachable as a file from any checkout. On a machine that runs a live runner host, that
host's store holds its runners' rows.

**Hard constraint (runner only):** SQLite is single-writer. A live runner host holds its store and runs migrations on
boot, so a second daemon writing it concurrently risks lock contention / corruption. **Do not point a feature-env runner
at a live host's store while that host is up.** This is a data-safety constraint, not a tooling gap — no config
mechanism relaxes it.

## Pointing an env at another hub

A per-single-env var override — `[env.<name>.vars]` — points one env at a different hub while its siblings keep their
derived per-env values. Precedence rules, reserved band names, and `source <(winter env <name>)` are owned by
[ports-and-environments.md](../winter/cli/configuration/ports-and-environments.md).

What the band is good for here is reaching **another hub on this machine** — a snapshot hub (mode 2 below), or a sibling
env's. **No band reaches the hosted hub**, which is a hostname rather than a port — and pointing a dev surface at it is
the thing the rule above forbids anyway.

Pin `BZ_HUB_PORT`, not `BZ_HUB_URL`: the port is the one knob both consumers read, since `BZ_HUB_URL` is derived *from*
it for the CLI while the web dev-server proxy reads `BZ_HUB_PORT` directly (`blizzard:web/proxy.conf.hub.js`). Pin only
`BZ_HUB_URL` and you move the CLI while `ng serve hub` keeps proxying to the env's own hub — two surfaces silently aimed
at different data.

## Workable modes, preferred first

1. **Env-local hub — the default for UI work.** `winter service up <env>` starts the env's own hub and injects its
   `BZ_HUB_PORT` band, so `npm start` proxies to it with no extra configuration (`npm start` errors out if the var is
   unset rather than serving a board whose every read 404s). Data is whatever that env's store holds — seed it (mode 2
   or 3) when the empty board is not enough.
2. **Snapshot hub — real fleet data, zero live risk.** With a copy of a hub's store from its operator, host it on a free
   port, on localhost only:

   ```text
   winter-fleet hub init <dir>                           # scaffolds config, migrates the store; never replaces it
   winter-fleet hub host --dir <dir> --host 127.0.0.1 --port 4599
   ```

   The local `blizzard` must be at or above the build that wrote the copy, since a hub refuses a store ahead of its
   code. Then `BZ_HUB_PORT=4599 npm start`. A copy is the **whole store, transcripts included**: keep it on the machine
   and never bind it beyond localhost.
3. **Seeded mock stack — synthetic worlds.** With the env's services up, from its `blizzard-mock` worktree:
   `uv run blizzard-mock-data starter --env <env>` resets the env and builds the starter world;
   `uv run blizzard-mock-data fixture apply <files> --env <env>` adds what your own fixture files declare; and
   `uv run blizzard-mock-data reset --env <env>` returns the env to what a fresh `up` gives it. `starter` and `reset`
   replace what the env's hub holds, so move a snapshot out of `BZ_HUB_RUNTIME` first. `blizzard-mock:fixtures/guide.md`
   owns the fixture files and their rules.
4. **Avoid:** a second live **runner** against the host's store — it spawns real `claude` or `opencode` workers, mutates
   real worktrees, and claims real chunks from the hosted hub; two runners double-drive the fleet. And avoid client mode
   against `https://blizzard.grosscode.net` for development — see the rule above; operators inspecting live state by
   hand, under the [fleet binding](./blizzard-binding.md), are the exception.

**Resetting an env's own hub store strands its runner.** A `reset --store hub` of `BZ_HUB_RUNTIME`, or deleting that
dir, leaves the runner's runtime dir holding a token the hub no longer knows, and every call it makes is refused.
Restart it with `winter service restart <env>/runner`: the service runs `runner init --allow-readd`, which adds the
runner afresh under a new id (`blizzard/docs/deployment/runner-auth.md` §Adding a runner owns the flag).
