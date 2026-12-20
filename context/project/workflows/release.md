# Cutting a release

**Rule.** A blizzard release is cut by pushing a `v*` tag at a proven-green cut commit — the tag is itself the release,
and no other path publishes a release build. A candidate is tagged at its cut commit, and the stable tag is pushed only
at the commit its newest candidate was tagged at.

Cutting a release neither mints nor syncs [our operational graphs](./graph-mint.md).

**Why.** Development is trunk-based with releases as tags: a `master` push publishes only dogfood artifacts — the dev
wheel and the `edge` / `sha-<full-git-sha>` image channel — while version tags move only on a release tag and `latest`
only on a stable one.

## Before cutting

- Pick the version from the `blizzard` repo's `docs/versioning.md` — it solely owns the version scheme, what counts as
  breaking, and the supported hub↔runner skew; pick there, never restate it.
- Let the cut pull request prove the full suite, including e2e, the full crash sweep, the journey, both container
  smokes, and the upgrade rehearsal. These checks run on the pull request; no separate local tier run is required.
- For a release that opens a line (`X.Y.0` before 1.0, `X.0.0` after), preview the crossing with
  `uv run winter-fleet-change-notes guide <line>` — the `blizzard` repo's `changes/README.md` §Cutting and rendering
  owns what it reads and refuses.

## The cut commit

A candidate is tagged at a **cut commit**: the commit that sets `pyproject.toml`'s `[project] version` to the version
being cut, carries the `Release-Cut: <X.Y.Z>` trailer, and runs two steps, both of which must pass before it merges:

```bash
uv run winter-fleet-change-notes cut <X.Y.Z>                  # moves changes/unreleased/ into changes/<X.Y.Z>/
uv run winter-fleet-flag-lifecycle cut --base origin/<branch> # the branch the cut lands on
```

A line older than 0.7 names these tools `blizzard-…` and its package directory `src/blizzard/`; on its branch, read
every `winter-fleet-…` on this page and [release-train.md](./release-train.md) so.

`cut` also moves each `docs/upgrade.md` section the moved notes name under `## Upgrading to <X.Y.Z>`, and runs
`winter-fleet-compat --tag <X.Y.Z>`; a refusal names the offending notes and writes nothing — fix them on the branch,
never by hand-moving files. A refusal over a compat break no note names is judged by
`blizzard-context:/workflows/judging-a-break.md` before any note changes. Commit what it moved with the version bump,
together with the two other files that carry the version: `uv.lock`, which `uv run` re-locks, and the OpenAPI documents,
re-exported by `uv run winter-fleet-export-openapi --out-dir openapi` — the gate's OpenAPI drift check fails without
them. The cut pull request's `flag lifecycle` job re-runs the second step in `cut` mode. `changes/README.md` §Cutting
and rendering and `docs/ci.md` own both tools' rules. The release workflow's `build` job asserts that the tag and the
version agree (`scripts/check-version-tag.sh`, which reads the tag with any `-rc.K` suffix removed), failing before
anything is built.

- Open the cut commit as a pull request against the branch the cut lands on — that section's table names it, `master`
  for a minor's first candidate — and rebase-merge it only once all its checks, including
  `upgrade rehearsal (release cut)`, pass. Opening one is an attended step, never a fleet chunk's work.
- Tag only a state the remote gate already proved, and the worktree sits at exactly that commit — nothing local or
  unpushed. A landing after the cut commit belongs to the next release and is not carried. The gate depends on where the
  cut landed:
  - **On `master`**: the landed cut commit's `push`-workflow run is green (`blizzard:ci`,
    `blizzard-context:/verification/blizzard.md`). Rebase-merge puts the commit carrying the trailer itself on the
    branch so it gets its own `push` run; a merge commit would leave it with none.
  - **On `release/X.Y`**: a push to a release branch runs nothing, so the gate is the cut pull request's `pr` run, green
    on every job including `line provenance` and `upgrade rehearsal (release cut)`. Rebase-merge rewrites the commit, so
    tie that run to what landed: right before merging, the pull request head must sit on the current `release/X.Y` tip
    (if the branch moved, rebase and let the run go again), and after landing, the cut commit's tree
    (`git rev-parse <sha>^{tree}`) must equal the tree of the pull request head that run proved. The `release/*` ruleset
    requires neither status checks nor an up-to-date branch, so this check is the operator's.

Before tagging, run `uv run winter-fleet-compat --tag <version>` over the cut commit's tree, the check the release
workflow runs again at the tag. A failure routes to `blizzard-context:/workflows/judging-a-break.md`.

## Tag and watch

The candidate tag names the cut commit's version with its candidate suffix, and sits on that commit:

```bash
git tag -s v0.2.0-rc.1 -m v0.2.0-rc.1
git push origin v0.2.0-rc.1
```

Every release tag, stable or candidate, in `blizzard` and `blizzard-mock` alike, is a signed annotated tag made this
way: the `v*` tag ruleset on both repositories requires a signed tag, admits only the repository admin role to create
one, and refuses any update or deletion. The signature is the operator's GPG key, whose email must be verified on their
GitHub account, or GitHub refuses the push.

The `release` workflow checks out the `blizzard-mock` tag of the same name, so push that tag first, the same way, at the
commit that proved the candidate: on `release/X.Y`, the mock branch's tip; for a candidate cut on `master`, the mock sha
the cut commit's `push` run recorded:

```bash
gh run download <run-id> --repo paul-gross/blizzard --name proven-against
```

The `v*` tag triggers the `release` workflow: the full verification suite, the wheel built with the embedded frontend, a
multi-arch hub image pushed to GHCR and signed, a GitHub Release with the inventory attached, and last the `verify` job,
which proves what was published; `docs/ci.md` owns the release workflow's jobs.

### A marked tree

A tree whose root carries `fleet-cli-release.toml` is **marked**: its release also builds the Fleet clients natively,
publishes them with the services and installs each from the release page. Read it off the landed cut commit that
`blizzard`'s tag peels to — never a pull request's branch tip — which is the commit the `release` workflow reads:

```bash
git cat-file -e <sha>:fleet-cli-release.toml && echo marked || echo unmarked
```

Whether any tree can be marked yet is the `blizzard` repo's `docs/ci.md` § Releasing the native clients'. An unmarked
tree follows this procedure as it stood before the clients. A marked tree changes three things here: its stable tags,
patches included, are always promotions of a candidate on the same commit ([release-patch.md](./release-patch.md)); its
run is confirmed through the last client install, not through `verify` (§ Confirm the cut); and its red run has more
ways to fail (§ A red run). The `blizzard` repo's `docs/ci.md` § Releasing the native clients owns the jobs a marked run
must pass.

## Promoting a candidate

When a candidate is promoted, and what must hold before it is, is the train's ([release-train.md](./release-train.md)).
What this procedure holds is the commit: the stable tag is pushed only at the commit its newest candidate was tagged at,
confirmed before the push, never by assumption:

```bash
test "$(git rev-list -n1 v0.2.0-rc.1)" = "$(git rev-parse HEAD)" && git tag -s v0.2.0 -m v0.2.0 && git push origin v0.2.0
```

`git rev-list -n1` peels the annotated candidate tag to its commit; compare a tag's commit any other way only through
`<tag>^{commit}`. Push the mock's stable tag first, the same way, on the commit the candidate's mock tag peels to. A
promotion writes no cut commit: `pyproject.toml` already names the stable version, and the notes were final at the
candidate.

On a marked tree, promote only the newest candidate whose run was confirmed through its last client install (§ Confirm
the cut); `docs/ci.md` § Trigger workflows owns what the stable run's proof refuses. The stable run borrows the
candidate's suite proof but rebuilds, republishes and reinstalls the clients, so confirm it the same way.

## Confirm the cut

- Watch the `release.yml` run to green through `verify`, not only through `publish` (`blizzard:ci`) — `verify` is the
  confirmation of the signatures, attestations, bills of materials, checksums, and the install from the release page —
  then confirm the Release and its attached wheel: `gh release view v0.2.0-rc.1 --repo paul-gross/blizzard`.
- On a marked tree, watch on through the four `client-install (<target>)` jobs, the run's last. Collect the run's
  install records from its job summaries and hold them to `fleet-cli:release-evidence`
  (`blizzard-context:/verification/blizzard/commands/fleet-cli.md`), which owns the records a marked tag owes; the cut
  is not confirmed until that evidence is complete.
- Run `scripts/verify-release.sh v0.2.0-rc.1` once from outside GitHub's runners (`blizzard:manual-release-verify`), so
  a verifier that shares nothing with the run that built the release proves it too. The script and `docs/ci.md` own what
  it checks.
- Confirm the image with an anonymous `docker pull ghcr.io/paul-gross/blizzard-hub:0.2.0-rc.1` — the GHCR push has no
  local proof, and package visibility is a one-time repo setting no workflow can assert — see `docs/ci.md` §Trigger
  workflows: a documented gap proven by each real cut, never invented around.
- The published body is final as published: `release.yml` renders it from the tag's change notes. Confirm it against a
  local render at the tag, with the run's compatibility report:

  ```bash
  gh run download <release-run-id> --repo paul-gross/blizzard --name compat-breaks --dir <scratch>
  git checkout v0.2.0-rc.1
  diff <(uv run winter-fleet-change-notes render v0.2.0-rc.1 --breaks <scratch>/compat-breaks.json) \
       <(gh release view v0.2.0-rc.1 --repo paul-gross/blizzard --json body -q .body)
  ```

  A difference is a fault to diagnose, never one to hand-edit away. The body changes after publishing only to re-render
  a released note's corrected body (`gh release edit --notes-file`), for a red run's warning below, or to mark a
  candidate set aside ([release-train.md](./release-train.md#1-promote-or-set-aside)) — a first line opening
  `**Set aside.**`, the rest of the body as published.

## Before the repository moves

`epic:winter-rebrand/repository-migration` moves `paul-gross/blizzard` and its releases to `c5xlabs/winter-fleet`;
`fleet-cli:release-evidence` owns what the move waits on. The workspace's part is finding the candidates it means and
settling each:

1. For every version `X.Y.Z` with a `vX.Y.Z-rc.*` tag and no `vX.Y.Z` tag, take its highest-numbered candidate; the
   lower ones are superseded and hold nothing open. Skip it when its release body opens `**Set aside.**`.
2. Settle each one left:
   - the waiting candidate on the line [release-train.md § 0](./release-train.md#0-read-the-state) reads, by
     [§ 1](./release-train.md#1-promote-or-set-aside) there;
   - a marked patch's candidate, by [release-patch.md § 6](./release-patch.md#6-tag-and-confirm);
   - any other — a minor or line the train no longer reads, such as `v0.1.0-rc.1` — by the maintainer's decision to set
     it aside, prepended to its release body as a first line opening `**Set aside.**` that says so.

The same decision sets aside a marked patch candidate whose fix will not ship on its line.

## A red run

Repair forward: a further candidate (`-rc.K+1`), or the next patch, each at a cut commit of its own on the branch the
train document names for it. A pushed tag is immutable — never re-pointed, deleted, or reused.

A release that published but does not verify — a red `verify` job, or a red `blizzard:manual-release-verify` — is a red
run too. The release stays: an install that pinned it fetches its files by their address on its page, so deleting the
page breaks exactly the operators who did what the docs asked, and a tag is never re-pointed. The fix is the next tag.

When the fault could hand an operator a wrong or unverifiable artifact, a maintainer also prepends a warning to the
release's body — immutable releases lock the tag and the attached files, not the body — naming the fault and the release
that replaces it once one exists. A signature that fails to verify always meets that bar; a missing bill of materials
never does. Then the instance is not moved onto that release, or is moved off it, through
[release-deploy.md](./release-deploy.md), whose first step already reads the release body.

On a marked tree, never rerun a failed release run or any job in it. The `blizzard` repo's `docs/ci.md` § Releasing the
native clients owns why, each failure case and its repair; the workspace's part is:

- **Image only** — keep the instance on its current pinned digest and check what `latest` and the `X.Y` tag now point at
  before any [release-deploy.md](./release-deploy.md) move.
- **A failed candidate** — never promote it. It is superseded, not set aside: its line waits, as for any red candidate,
  until a further candidate repairs it —
  [release-train.md § A further candidate](./release-train.md#a-further-candidate) for a minor's, `vX.Y.P-rc.(N+1)` by
  [release-patch.md](./release-patch.md) for a patch's. Set-aside stays the train's decision that a minor will have no
  stable release.

**Don't.** Publish a wheel or image by hand — a build no tag produced is a build no gate proved.

**See also.** The `blizzard` repo's `docs/ci.md` — the operator reference for the triggered workflows and the `gh run`
watch commands. [release-deploy.md](./release-deploy.md) — moving a deployment onto the release once it is cut.
