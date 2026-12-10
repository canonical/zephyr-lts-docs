# Agent instructions

Guidance for AI coding agents and contributors working in this repository.
See `CONTRIBUTING.md` for the general contribution workflow.

## Repository layout

- `docs/`: Sphinx documentation source, organized with Diátaxis:
  `tutorials/`, `how-to/`, `reference/`, `explanation/`.
- `docs/versions.env`: release-specific values (`DOC_VERSION`, `SOURCE_TAG`,
  and others). Each release branch has its own values.
- `docs/_dev/`: development tooling, such as the version-leak check and its
  allowlist.
- `CHANGELOG.md`: changelog grouped by release, newest first.
- `skills/`: agent runbooks (see "Skills").

## Branches

- `main` holds the next release.
- `<YY.MM>-branch` (for example `26.04-branch`) holds a maintained release
  line. Fixes go to `main` first and are then backported.

## Build and check

Run from the repository root:

```shell
make -C docs html
make -C docs spelling
make -C docs linkcheck
make -C docs woke
make -C docs lint-md
make -C docs version-check
```

`version-check` scans the built HTML. Run `make -C docs html` first, or use
`make -C docs version-check-clean` to rebuild from scratch.

## Skills

Runbooks in `skills/<name>/SKILL.md`. Read the matching one before that kind
of task.

- `test-docs`: walk the Workshop tutorials as a fresh user in a disposable
  LXD VM and report where the docs and reality differ.

## Version leaks

The docs on each branch should only mention that branch's release family,
which `DOC_VERSION` defines. Any other `YY.MM` version that appears in the
built HTML fails `version-check`, unless it is listed in
`docs/_dev/allowed-cross-version.txt`.

- Entries match a whole rendered HTML line, including attributes such as the
  `row-odd` and `row-even` classes on table rows. Adding or removing a table
  row can change the classes of the rows after it. Rebuild and update the
  entries when that happens.
- The allowlist is specific to each branch. Versions that are current on
  `main` can be cross-version on a release branch, and the reverse.

## Backports

To backport a merged change from `main` to a release branch:

1. Create a branch named `backport/<short-sha>-<YY.MM>` from the target
   release branch, for example `backport/de217dd-26.04` from
   `origin/26.04-branch`.
2. Run `git cherry-pick -x <sha>` so that the commit records its origin.
3. Resolve conflicts with the target release in mind:
   - `CHANGELOG.md`: put the entries under the target release's heading. Do
     not bring over headings or entries for newer releases.
   - Content that mentions newer releases, such as rows in release tables,
     usually does not belong on an older release branch. Remove it, or ask
     if you are unsure.
   - `docs/_dev/allowed-cross-version.txt`: update the entries to match the
     target branch's build (see "Version leaks").
4. Run `make -C docs html` and `make -C docs version-check` on the backport
   branch.
5. Title the pull request `[Backport <target-branch>] <original title>`,
   for example `[Backport 26.04-branch] docs: add security and support chapters`.
   This follows the upstream Zephyr convention.

### Automated backports

`.github/workflows/backport.yml` runs on every push to `main`. It reads the
labels of the merged pull request:

- `port-to:<YY.MM>` opens a backport PR into `<YY.MM>-branch`.
- `port-to:all` opens a backport PR into every `*-branch`.

The workflow titles these PRs with the same `[Backport <target-branch>]`
convention. Only branch names that match `<major>.<minor>-branch` are
accepted. Keep untrusted values such as PR titles and branch names out of
`${{ }}` expressions inside `run:` scripts. Pass them through `env:` instead.
