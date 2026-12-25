# Hands-off Releases Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A releasable commit merged to `main` reaches NuGet with no further manual step.

**Architecture:** The existing `release.yml` turns on auto-merge for the release PR. A new workflow checks PR titles, and GitHub settings make the title the squash commit subject.

**Tech Stack:** GitHub Actions, release-please-action v5, `gh`.

**Spec:** `docs/superpowers/specs/2026-12-24-hands-off-releases-design.md`

## Global Constraints

- No release scripts, tag workflow or changes to the `publish` job.
- Title form `type(scope)!: subject`; types `feat fix perf refactor docs test build ci chore revert style`.
- All releases auto-merge, major ones included.
- Commits are authored by `strvmarv`, with no `Co-Authored-By` trailer.

## Review Focus

- The release job has no checkout: `gh` needs `GH_REPO`, or the merge step fails.
- A title holding quotes, backticks or `$(...)` must be judged as text and never run.
- Dependabot and release-please titles must pass the check.
- `prs_created` false or empty: the merge step is skipped and the job stays green.
- Auto-merge enabled with `GITHUB_TOKEN` would merge without starting the publish run.

---

### Task 1: PR title check

**Files:**
- Create: `.github/workflows/pr-title.yml`

**Interfaces:**
- Produces: a status check named `PR title` (job id `pr-title`, job `name: PR title`), required by Task 3.

- [ ] **Step 1: Create the workflow**

`on: pull_request` with `types: [opened, edited, synchronize, reopened]`; `permissions: contents: read`; `runs-on: ubuntu-latest`; no checkout. One step, `env: PR_TITLE: ${{ github.event.pull_request.title }}`, whose `run` is:

```bash
re='^(feat|fix|perf|refactor|docs|test|build|ci|chore|revert|style)(\([a-z0-9][a-z0-9._/-]*\))?!?: [^[:space:]].*$'
if [[ ! "$PR_TITLE" =~ $re ]]; then
  echo "::error::Pull request title must be 'type(scope)!: subject'. Types: feat fix perf refactor docs test build ci chore revert style."
  exit 1
fi
```

- [ ] **Step 2: Run the check against sample titles**

Extract the script with `ruby -ryaml -e 'puts YAML.load_file(".github/workflows/pr-title.yml")["jobs"]["pr-title"]["steps"][0]["run"]'` into a scratch file, then run it once per title with `PR_TITLE` set.

Expected exit 0: `feat: add x`, `feat!: drop y`, `fix(deps): Bump the src-dependencies group with 1 update`, `chore(main): release UptimeRobotDotnet 2.3.4`, `fix: handle "quotes" and $(touch pwned)` (and no file `pwned` appears).
Expected exit 1: `Add x`, `feat:add x`, `feature: add x`, `feat(Bad Scope): x`, `feat: `.

- [ ] **Step 3: Commit** as `ci: check pull request titles`.

### Task 2: Auto-merge the release PR

**Files:**
- Modify: `.github/workflows/release.yml` (job `release-please`)
- Modify: `docs/CONTRIBUTING.md` (sections "Write Clear Commit Messages" and "Release Process")

**Interfaces:**
- Consumes: step id `release`, outputs `prs_created` and `pr` (JSON with `number`).

- [ ] **Step 1: Add the step after release-please**

`if: steps.release.outputs.prs_created == 'true'`; `env`: `GH_TOKEN: ${{ secrets.RELEASE_PLEASE_TOKEN }}`, `GH_REPO: ${{ github.repository }}`, `RELEASE_PR: ${{ steps.release.outputs.pr }}`. The script reads `.number` with `jq`, fails with `::error::` when it is not all digits, then runs `gh pr merge "$number" --auto --squash`.

- [ ] **Step 2: Update CONTRIBUTING.md**

State that the PR title is the commit release-please reads; a breaking change needs `!` (a `BREAKING CHANGE:` footer is dropped), including the table row that offers it; the release PR merges itself and publishes, with no maintainer step.

- [ ] **Step 3: Verify the YAML parses**

Run: `ruby -ryaml -e 'ARGV.each { |f| YAML.load_file(f) }; puts "ok"' .github/workflows/*.yml`
Expected: `ok`

- [ ] **Step 4: Commit** as `ci: auto-merge the release pull request`.

### Task 3: Land it and apply the settings

- [ ] **Step 1: Push `ci/hands-off-releases` and open a PR** titled `ci: make releases hands-off`. Expected: `build-and-test` and `PR title` pass.
- [ ] **Step 2: Squash-merge it** once the maintainer says so.
- [ ] **Step 3: Set the repository merge settings**: `allow_merge_commit=false`, `allow_rebase_merge=false`, `squash_merge_commit_title=PR_TITLE`, `squash_merge_commit_message=BLANK`.
- [ ] **Step 4: Update ruleset `main` (id 3188556)**: `allowed_merge_methods: ["squash"]`, required checks `build-and-test` and `PR title` (integration id 15368), `strict_required_status_checks_policy: true` (unchanged; `release-please-config.json` sets `always-update`). Keep every other rule and the bypass actors as they are.
- [ ] **Step 5: Read both back** and compare with the spec's settings table. Auto-merge itself is proven only by the next release.
