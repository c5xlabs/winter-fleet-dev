# Post-delivery

What this workspace owes a change once it has landed on `master`.

**Read this whenever work you were driving reaches `master`** — however it got there, and whoever you are. Both of
[contributing.md](./contributing.md)'s delivery paths land here:

| Delivery path       | Reached `master` when…                                                                                                             | You read this because…                                                |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Fleet, `land-pr-ci` | the hub's `deliver` node merged its PR                                                                                             | you are working the `retrospective` node, or any node after `deliver` |
| By hand             | your landing returned successfully — by the PR or direct push [contributing.md](./contributing.md#the-by-hand-path) gives the repo | the merge or push returned successfully                               |

## The rule: a landing deploys nothing

**Delivery ends at landing.** Moving a deployment onto a build is a separate action that only the operator requests, and
it never follows from a landing. When a change's issue has a `## Landing and deployment` section, leave its steps for
that move and carry them into the release's Upgrade notes where they belong. **Deploy: by hand** excludes fleet-worker
execution: report that the release awaits an attended move.
