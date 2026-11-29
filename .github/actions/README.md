# Shared GitHub Actions (RevealUIStudio)

Composite actions and reusable workflows for the fleet. Callers pin to an
**immutable commit SHA** (same rule as `backflow-reusable.yml`).

## promotion-gate (composite)

Enforces `test` → `main` promotion policy (head branch, same-repo origin,
merge-commit ancestry).

**Why a composite action (not a reusable workflow):** repository rulesets
require the check context name `promotion-gate`. A `workflow_call` job would
surface as `promotion-gate / <job-id>` and break those rulesets without a
settings migration. Composite keeps the job id in each caller.

### Caller (thin)

```yaml
name: promotion-gate
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  promotion-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: RevealUIStudio/.github/.github/actions/promotion-gate@<pin-sha>
        with:
          head_ref: ${{ github.head_ref }}
          head_repo: ${{ github.event.pull_request.head.repo.full_name }}
          base_repo: ${{ github.repository }}
          head_sha: ${{ github.event.pull_request.head.sha }}
          base_ref: ${{ github.event.pull_request.base.ref }}
```

Bump the pin via Dependabot `github-actions` or a deliberate fleet PR.

## check-client-leaks (composite)

Runs `scripts/check-client-leaks.sh` in the consumer repo. Keep job **name**
`Client / prospect name leak scan` on the caller (ruleset-required on some repos).

```yaml
jobs:
  scan:
    name: Client / prospect name leak scan
    runs-on: ubuntu-latest
    timeout-minutes: 3
    steps:
      - uses: RevealUIStudio/.github/.github/actions/check-client-leaks@<pin-sha>
        with:
          # optional: only if the repo loads patterns from a secret
          client_leak_patterns: ${{ secrets.CLIENT_LEAK_PATTERNS }}
```

## duplicate-open-pr (composite)

Closes a newly opened PR when its changed-path set overlaps an **older**
open PR against the same base at Jaccard >= 0.8. Runs from the **default**
branch through `workflow_run` of the caller's unprivileged `PR Event Relay`
workflow, so Cursor snowflake heads still hit the lock. A base-loaded PR
trigger is blocked by default from Dec 2, 2026. The action resolves the open
same-repo PR at the relay run's exact head through the API.

Does not require a GAP id in the branch name. Path overlap is the key.
A 1-file follow-up against a larger sibling PR stays open (Jaccard stays
low). Add `not-a-duplicate` to skip.

### Relay (once per repo, shared with issue-leak-scan)

```yaml
name: PR Event Relay
on:
  pull_request:
    types: [opened, reopened, synchronize, edited]
permissions: {}
jobs:
  relay:
    name: pr-event-relay
    runs-on: ubuntu-latest
    timeout-minutes: 2
    steps:
      - name: Relay event
        env:
          ACTION: ${{ github.event.action }}
        run: echo "relay $ACTION"
```

### Caller (thin)

```yaml
name: duplicate-open-pr
on:
  workflow_run:
    workflows: [PR Event Relay]
    types: [completed]
permissions:
  contents: read
  pull-requests: write
concurrency:
  group: duplicate-open-pr-${{ github.event.workflow_run.head_sha }}
  cancel-in-progress: false
jobs:
  duplicate-open-pr:
    if: >-
      github.event.workflow_run.event == 'pull_request' &&
      github.event.workflow_run.head_repository.full_name == github.repository
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: RevealUIStudio/.github/.github/actions/duplicate-open-pr@<pin-sha>
```

Do not checkout the PR head in this job. The check run lands on the default
branch commit, not the PR head, so it cannot be a required check; the lock
acts by commenting on and closing the newer PR.

## issue-leak-scan (reusable workflow)

Scans issue/PR/comment bodies via gitleaks + `.gitleaks.issues.toml` on the
consumer default branch, plus the secret-backed client name scan. Not a
required status check, so `workflow_call` is fine. PR bodies arrive through
`workflow_run` of the relay above; the reusable resolves the open PR at the
relay run's exact head (fork heads by head ref) and reads its body as data.

```yaml
name: Issue + PR Body Leak Scan
on:
  issues: { types: [opened, edited] }
  issue_comment: { types: [created, edited] }
  workflow_run: { workflows: [PR Event Relay], types: [completed] }
permissions:
  issues: write
  pull-requests: write
  contents: read
concurrency:
  group: leak-scan-${{ github.event.issue.number || github.event.workflow_run.head_sha }}-${{ github.event.action }}
  cancel-in-progress: false
jobs:
  scan:
    if: github.event_name != 'workflow_run' || github.event.workflow_run.event == 'pull_request'
    uses: RevealUIStudio/.github/.github/workflows/issue-leak-scan-reusable.yml@<pin-sha>
    secrets:
      client_leak_patterns: ${{ secrets.CLIENT_LEAK_PATTERNS }}
```

Pass that one secret only. Never `secrets: inherit`.
