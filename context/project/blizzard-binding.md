# This workspace's Blizzard binding

Read before any fleet call. General connection and operating guidance belongs to
[blizzard-usage](../../.winter/ext/winter-fleet-usage/index.md); this page supplies how this workspace uses a fleet.

## Target and access

This workspace's project on the fleet is `blizzard`. The hub, the tenant and the sign-in are the operator's own and are
not recorded here: a session that can make fleet calls has them from its operator's setup. Without them, ask the
operator rather than guessing a target. The workflows here expect that setup to supply `BZ_HUB_URL` and `FLEET_TENANT`.

Use `winter hub` and `winter runner` for live operations. The workspace's `.winterrc` pins both clients. If a client is
unavailable, ask the operator for setup rather than borrowing a feature-env or source-checkout binary. The client and
hub must match in **major version**, and also in **minor version when major is `0`**.

## Authority

An interactive assistant acts for the operator within the user's request; it is not a fleet worker merely because this
workspace develops Blizzard. A **fleet worker** never operates a hub or a runner host, whichever machine it runs on.

## Local policy

Use the [shared operator workflows](blizzard-usage:/context/workflows/index.md) with these local bindings:

| Fact                               | Binding                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Backlog scope                      | The `blizzard` project's chunks, not the tenant-wide backlog                                                     |
| Repository base                    | Current `origin/master` in each affected repository                                                              |
| Garden criteria                    | `blizzard-context:/garden/index.md`                                                                              |
| Garden inventory windows           | 90 days for sweep measurements; initially 14 days for runs, extended to include older unfinished runs            |
| Issue filing                       | `/wg-issue`, following [contributing.md](./contributing.md)                                                      |
| Work eligibility and tracker links | [Contributing](./contributing.md#issue-titles) owns breaking/manual-only exclusions and GitHub dependency policy |
| Findings drain                     | [Our findings sweep](./workflows/findings-sweep.md)                                                              |

Every newly minted chunk immediately owes the shared marshalling workflow's mapping, grouping, and dependency
assessment. Promotion needs the user's authorization. A named pass's draft-only or approval checkpoint takes precedence
over automatic preparation writes.

Our promotion priority is defects operators or the fleet hit, then latent defects, then prose.

| Policy                                | When to read                                                                     |
| ------------------------------------- | -------------------------------------------------------------------------------- |
| [Post-delivery](./post-delivery.md)   | Work has landed; a landing does not authorize a deployment                       |
| [Hub data modes](./hub-data-modes.md) | Developing against hub data; our production fleet is not a UI-development target |
