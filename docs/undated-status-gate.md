# Undated images: the 7-day status gate (not in use)

In use from late November 2026 and dropped on 2026-12-01. Kept here so it can be brought
back. What is in use instead: [Undated images](../README.md#undated-images).

## The problem

GHCR, Quay, `lscr.io` and OCI Helm charts give Renovate no release date, so `minimumReleaseAge`
can't hold their updates (renovatebot/renovate#39064 asks for GHCR dates; still open on
2026-12-01). The goal was to automerge them anyway, 7 days after their PR, but only when
Renovate's own rules allowed it: never majors, 0.x minors, date versions (`calver`), tags that
aren't standard versions (`nonstandard`), most database minors or a repo rule with
`automerge: false`.

## How it worked

1. **`undated.json5`** labelled the PRs `undated` and set:
   - `platformAutomerge: false`, so Renovate merged the PR itself. GitHub's auto-merge only waits
     for *required* checks, and the gate wasn't one.
   - `rebaseWhen: "conflicted"`, because a rebase pushes a new commit and restarts the wait.
   It didn't touch `automerge`: the other presets and repo rules decided that.
2. **A step in the Renovate workflow** (ansasi/.github), before Renovate ran, set a commit status
   `undated-age` on every open `undated` PR in every repository the app can see: `pending` until
   the head commit was 7 days old, then `success`. Renovate merges only when every check is
   green (`internalChecksFilter: strict`). The name must not start with `renovate/`: Renovate
   ignores its own successful `renovate/*` statuses. If the step failed, Renovate didn't run.
3. **A hold workflow in every repo with undated images.** After an automerge, Renovate restarts
   the repository in the same run (`lib/workers/repository/index.ts`). A PR opened minutes
   earlier in that run had no status yet and passing CI, so it could be merged at once: homelab
   #437 (victoria-logs-collector 0.3.9 → 0.3.10) merged a minute after opening on 2026-11-27.
   The hold workflow sets `undated-age` to pending as soon as an `undated` PR opens or gets a
   new commit. While it runs it is itself a pending check, so there is no green gap.

It worked as intended otherwise: docker_containers #679 (Audiobookshelf) merged on its own after
7 days; PRs that got a new version had their wait restarted.

## Why it was dropped

It was custom code to maintain in two places (about 60 lines of shell), no other Renovate setup
found does the same, and the hold workflow needs a copy in every repo: a Renovate preset can't
ship workflows, GitHub only runs a PR's own repository's workflows, and a personal account has no
org-wide required workflows. Instead, images are taken from Docker Hub where the identical image
is published there (it gives dates), and the rest stay `undated` PRs merged by hand.

## To bring it back

1. In `undated.json5`, replace `automerge: false` with `platformAutomerge: false` and
   `rebaseWhen: "conflicted"`.
2. Add the step below to `.github/workflows/renovate.yaml` in ansasi/.github, after the app
   token step and before Renovate. The app token needs *Commit statuses: write*.
3. Add the reusable workflow below to ansasi/.github, and a caller in every repo with undated
   images.
4. Check the README sections that describe undated images (this repo, ansasi/.github, homelab's
   `k8s/README.md`).

Once renovatebot/renovate#39064 ships, none of this is needed: GHCR images get real dates and
the normal 7-day wait.

### The status step (ansasi/.github, `renovate.yaml`)

```yaml
      - name: Set the 7-day status on undated PRs
        env:
          GH_TOKEN: ${{ steps.app-token.outputs.token }}
          DRY_RUN: ${{ inputs.dryRun == true }}
        run: |
          set -euo pipefail
          now=$(date -u +%s)
          wait=$((7 * 24 * 3600))
          repos=$(gh api --paginate /installation/repositories \
            --jq '.repositories[] | select(.archived | not) | .full_name')
          for repo in $repos; do
            prs=$(gh api --paginate "repos/$repo/pulls?state=open&per_page=100" \
              --jq '.[] | select(.head.ref | startswith("renovate/"))
                | select(any(.labels[]; .name == "undated"))
                | "\(.number) \(.head.sha)"')
            while read -r number sha; do
              [ -n "$number" ] || continue
              committed=$(gh api "repos/$repo/commits/$sha" --jq '.commit.committer.date')
              ready=$(( $(date -u -d "$committed" +%s) + wait ))
              if [ "$ready" -le "$now" ]; then
                state=success
                description="7 days since the last commit ($committed)"
              else
                state=pending
                description="Waits until $(date -u -d "@$ready" +'%Y-%m-%d %H:%M') UTC, 7 days after the last commit"
              fi
              current=$(gh api "repos/$repo/commits/$sha/status" \
                --jq '[.statuses[] | select(.context == "undated-age") | .state][0] // ""')
              echo "$repo#$number ${sha:0:7}: $state (was ${current:-none})"
              if [ "$current" = "$state" ] || [ "$DRY_RUN" = "true" ]; then
                continue
              fi
              gh api -X POST "repos/$repo/statuses/$sha" --silent \
                -f state="$state" -f context=undated-age -f description="$description"
            done <<< "$prs"
          done
```

### The reusable hold workflow (ansasi/.github, `.github/workflows/undated-hold.yaml`)

```yaml
---
# yaml-language-server: $schema=https://json.schemastore.org/github-workflow.json
# Reusable: sets `undated-age` to pending on new undated Renovate PRs, so Renovate
# can't merge them before the 7-day wait starts (homelab #437). Each repo calls it
# from a short `undated hold` workflow on pull_request (see README.md).
name: undated hold

on:
  workflow_call:

permissions: {}

jobs:
  hold:
    name: hold undated PR
    if: github.event_name == 'pull_request' && startsWith(github.head_ref, 'renovate/')
    # The job takes seconds; this only caps a hung API call (default is 6 hours).
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      statuses: write
      pull-requests: read
    steps:
      - name: Set undated-age to pending
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          NUMBER: ${{ github.event.pull_request.number }}
          SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          set -euo pipefail
          # Labels are read fresh: Renovate adds them after opening the PR.
          if ! gh api "repos/$REPO/issues/$NUMBER/labels" --jq '.[].name' | grep -qx undated; then
            echo "Not undated, nothing to hold"
            exit 0
          fi
          current=$(gh api "repos/$REPO/commits/$SHA/status" \
            --jq '[.statuses[] | select(.context == "undated-age") | .state][0] // ""')
          if [ -n "$current" ]; then
            echo "undated-age is already $current on ${SHA:0:7}"
            exit 0
          fi
          gh api -X POST "repos/$REPO/statuses/$SHA" --silent \
            -f state=pending -f context=undated-age \
            -f description="Held: the Renovate workflow sets the 7-day wait on its next run"
          echo "undated-age set to pending on ${SHA:0:7}"
```

### The caller (each repo, `.github/workflows/undated-hold.yaml`)

```yaml
name: undated hold

on:
  pull_request:
    types: [opened, synchronize, reopened, labeled]

permissions: {}

jobs:
  hold:
    if: startsWith(github.head_ref, 'renovate/')
    permissions:
      statuses: write
      pull-requests: read
    uses: ansasi/.github/.github/workflows/undated-hold.yaml@<commit on master>
```
