# Contributing

This covers changes to the workspace itself. A change to a project developed in it lands the way
[context/project/contributing.md](./context/project/contributing.md) and that project's own rules say.

## Delivery

- **Landing**: pull request, with bypass. Maintainers push to `master` directly, since the workspace is their own setup;
  everyone else opens a pull request.
- **History**: linear, rebased, and never rewritten, so the configuration reads as a series of complete changes that
  every machine's copy can pull. GitHub does not protect `master`.
- **Required checks**: none enforced by GitHub. The `Markdown` job runs on every pushed branch and pull request; a
  maintainer runs the same two commands, listed in the matrix below, before pushing.

## Commit messages

Conventional Commits with the scope `winter-fleet-dev`.

## Checks

A change passes the verification methods in [context/verification/matrix.md](./context/verification/matrix.md) before it
lands. Those methods follow winter-canon's
[verifiability matrix](https://github.com/c5xlabs/winter-canon/blob/master/verifiability-matrix.md) convention, which
governs how a repository declares them.
