# Hands-off releases

## Intent

A releasable commit merged to `main` should reach NuGet with no further manual step, as releases do in total-recall.

## Goals

- The release PR merges itself once the required checks pass.
- `main` takes squash merges only, so each change appears once in the changelog (2.3.4 lists one bump twice).
- A pull request title that release-please cannot read is blocked before merge.

## Non-goals

No separate tag workflow, tag-triggered publish, force-version input, attestations or release scripts. The `publish` job stays as it is.

## Approaches

1. **Hands-off releases (chosen).** Auto-merge, squash-only, title check. Small, no scripts to maintain.
2. **Plus guardrails.** Adds force-version, token check and attestation. More upkeep.
3. **Full mirror.** total-recall's tag pipeline and Node scripts. Built for multi-platform binaries, which this library does not have.

## Changes

### Repository files

- `.github/workflows/release.yml`: after release-please, when `prs_created` is `true`, run `gh pr merge <number> --auto --squash` with `RELEASE_PLEASE_TOKEN`. The built-in token would not do: its merge would not start the workflow that publishes.
- `.github/workflows/pr-title.yml` (new): job `PR title`, on `pull_request` (opened, edited, synchronize, reopened), `contents: read`. An inline shell check of `type(scope)!: subject`, with total-recall's type list. The title reaches the shell through `env`.
- `docs/CONTRIBUTING.md`: PR titles drive releases; mark a breaking change with `!`; release PRs merge themselves.

### GitHub settings (after the PR above is merged)

| Setting | Now | New |
|---|---|---|
| Merge commits, rebase merges | allowed | off (also in the `main` ruleset) |
| Squash commit title / message | commit or PR title / commit list | PR title / blank |
| `main` required checks | `build-and-test` | `build-and-test`, `PR title` |
| Require branch up to date | on | on (unchanged) |

"Up to date" stays on, so an armed release PR cannot merge while it is missing a commit, which would publish that commit under a version computed without it. `release-please-config.json` sets `always-update`, so the release PR is rewritten on every run, even for a `ci:` or `chore:` commit, and never stays behind. It also means a failed auto-merge step is retried by the next run. (Revised after branch review.)

## Consequences

- Merging a `feat:` or `fix:` PR publishes to NuGet. A version can be unlisted, not deleted.
- With a blank squash message, a `BREAKING CHANGE:` footer is lost; `!` in the title is the only marker.
- An unresolved review thread on the release PR holds the merge, since the ruleset requires resolution.
- Open PRs need one push or title edit before the new check reports.

## Verification

The title check is exercised with good and bad titles locally and on its own PR. Auto-merge can only be proven by the next real release.
