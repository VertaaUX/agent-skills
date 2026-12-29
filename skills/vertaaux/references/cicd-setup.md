# CI/CD Setup Reference

Integrate VertaaUX into CI pipelines for automated quality gating.

## Severity vs Accessibility Impact

VertaaUX exposes two related but different dimensions:

- `severity`, on every finding: `critical`, `high`, `medium`, `low`, `info`. Older results can also use `error` and `warning`
- `impact`, on accessibility findings only: `critical`, `serious`, `moderate`, `minor`

`fail-on-critical` and `critical-count` in the Action count every finding with `critical` severity, in any category.

## GitHub Actions (Recommended)

### Using the Official GitHub Action

```yaml
# .github/workflows/ux-audit.yml
name: UX Audit
on:
  pull_request:
    branches: [main]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run VertaaUX Audit
        uses: vertaaux/audit-action@v1
        id: audit
        with:
          url: https://staging.example.com
          api-key: ${{ secrets.VERTAAUX_API_KEY }}
          mode: standard
          threshold: 80
          fail-on-critical: true
          comment-on-pr: true
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Check scores
        run: |
          echo "Overall: ${{ steps.audit.outputs.overall-score }}"
          echo "Accessibility: ${{ steps.audit.outputs.accessibility-score }}"
          echo "Issues: ${{ steps.audit.outputs.issues-count }}"
          echo "Report: ${{ steps.audit.outputs.report-url }}"
```

### Action Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | yes | - | URL to audit |
| `api-key` | yes | - | VertaaUX API key |
| `github-token` | no | `${{ github.token }}` | For PR comments |
| `mode` | no | `basic` | `basic\|standard\|deep` |
| `wait` | no | `true` | Kept for compatibility. The Action always waits |
| `timeout` | no | `120000` | Timeout in ms |
| `threshold` | no | - | Overall score threshold |
| `thresholds` | no | - | Per-category YAML: `usability: 70, accessibility: 80` |
| `fail-on-critical` | no | `true` | Fail on any finding with `critical` severity |
| `fail-on-regression` | no | `false` | Fail on score regression |
| `comment-on-pr` | no | `true` | Post PR comment |
| `update-baseline` | no | `false` | Update baseline file |
| `baseline-file` | no | - | Path to baseline JSON |
| `config-file` | no | - | Path to .vertaaux.yml |

### Action Outputs

| Output | Description |
|--------|-------------|
| `overall-score` | Overall score 0-100 |
| `usability-score` | Usability score |
| `clarity-score` | Clarity score |
| `accessibility-score` | Accessibility score |
| `issues-count` | Total issues found |
| `critical-count` | Findings with `critical` severity |
| `report-url` | Full report URL |
| `job-id` | Audit job ID |
| `result-json` | Full JSON result |
| `regression-detected` | Whether regression detected |
| `baseline-comparison` | JSON comparison to baseline |

### Using CLI Directly in GitHub Actions

Never run `npx` for the CLI inside a pull request checkout: it can run a file
from the pull request with the API key. Either run a fixed version from an empty
directory, or, when the command needs files from the repository, install it with
`npm install -g @vertaaux/cli@0.8.3` and run `vertaa`. Do not run code from the
pull request earlier in the same job.

```yaml
- name: Run UX audit via CLI
  env:
    VERTAAUX_API_KEY: ${{ secrets.VERTAAUX_API_KEY }}
  run: |
    work=$(mktemp -d) || exit 1
    cd "$work" || exit 1
    npx --yes @vertaaux/cli@0.8.3 audit https://staging.example.com \
      --mode standard \
      --wait \
      --threshold 80 \
      --fail-on error \
      --format sarif > "$RUNNER_TEMP/results.sarif"

- name: Upload SARIF to GitHub Security
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: ${{ runner.temp }}/results.sarif
```

### Baseline Regression Detection

```yaml
# Needs the checkout for .vertaaux/baseline.json
- name: Install the CLI
  run: npm install -g @vertaaux/cli@0.8.3

# On PRs: compare against baseline
- name: Check for regressions
  env:
    VERTAAUX_API_KEY: ${{ secrets.VERTAAUX_API_KEY }}
  run: |
    vertaa audit https://staging.example.com \
      --wait --fail-on none --max-new-errors 100000 \
      --format json > current.json
    # Fails on new issues. Needs a committed baseline, see the next step.
    vertaa diff --from-file current.json

# On main merge: update baseline
- name: Update baseline
  if: github.ref == 'refs/heads/main'
  env:
    VERTAAUX_API_KEY: ${{ secrets.VERTAAUX_API_KEY }}
  run: |
    JOB_ID=$(vertaa audit https://example.com --wait --format json | jq -r '.data.job_id')
    vertaa baseline "$JOB_ID"
    git add .vertaaux/baseline.json
    git commit -m "chore: update vertaaux baseline"
    git push
```

### Per-Category Thresholds

```yaml
- uses: vertaaux/audit-action@v1
  with:
    url: https://staging.example.com
    api-key: ${{ secrets.VERTAAUX_API_KEY }}
    thresholds: |
      usability: 75
      accessibility: 85
      clarity: 70
```

## GitLab CI

```yaml
# .gitlab-ci.yml
ux-audit:
  image: node:20
  stage: test
  script:
    - work=$(mktemp -d) || exit 1
    - cd "$work" || exit 1
    # Keep the result, write the comment, then fail the job
    - status=0
    - npx --yes @vertaaux/cli@0.8.3 audit "$CI_ENVIRONMENT_URL"
        --mode standard
        --wait
        --threshold 80
        --fail-on error
        --format json > "$CI_PROJECT_DIR/audit-results.json" || status=$?
    - npx --yes @vertaaux/cli@0.8.3 comment --input "$CI_PROJECT_DIR/audit-results.json" --format markdown > "$CI_PROJECT_DIR/comment.md"
    - exit "$status"
  artifacts:
    when: always
    paths:
      - audit-results.json
      - comment.md
  # Set VERTAAUX_API_KEY in Settings > CI/CD > Variables
```

## Generic CI (Any Platform)

```bash
#!/bin/bash
# ci-audit.sh — works in any CI system
set -euo pipefail

URL="${AUDIT_URL:-https://staging.example.com}"
THRESHOLD="${AUDIT_THRESHOLD:-80}"

# Run outside the checkout, so its files cannot replace the CLI
work=$(mktemp -d) || exit 1
cd "$work" || exit 1

# Run audit. Exit code 0 = pass, 1 = issues, 3 = threshold breach
EXIT_CODE=0
npx --yes @vertaaux/cli@0.8.3 audit "$URL" \
  --mode standard \
  --wait \
  --threshold "$THRESHOLD" \
  --fail-on error \
  --format json > results.json || EXIT_CODE=$?

# Generate human-readable summary
npx --yes @vertaaux/cli@0.8.3 explain --file results.json

exit "$EXIT_CODE"
```

## Accessibility-Only CI Gate

```yaml
# Focused a11y check — faster, stricter
- name: Accessibility gate
  env:
    VERTAAUX_API_KEY: ${{ secrets.VERTAAUX_API_KEY }}
  run: |
    work=$(mktemp -d) || exit 1
    cd "$work" || exit 1
    npx --yes @vertaaux/cli@0.8.3 a11y https://staging.example.com \
      --mode deep \
      --fail-on-score 80 \
      --fail-on-findings 3 \
      --format md > "$RUNNER_TEMP/a11y-report.md"
```

## PR Comment Workflow

```yaml
# Audit + post rich PR comment
- name: Audit and comment
  env:
    VERTAAUX_API_KEY: ${{ secrets.VERTAAUX_API_KEY }}
    GH_TOKEN: ${{ github.token }}
  run: |
    work=$(mktemp -d) || exit 1
    cd "$work" || exit 1
    npx --yes @vertaaux/cli@0.8.3 audit "$DEPLOY_URL" --wait --fail-on none --max-new-errors 100000 \
      --format json > results.json
    npx --yes @vertaaux/cli@0.8.3 comment --input results.json --format markdown > comment.md
    gh pr comment ${{ github.event.pull_request.number }} --repo "$GITHUB_REPOSITORY" --body-file comment.md
```

## Configuration File for CI

```yaml
# .vertaaux.yml — commit to repo root
mode: standard
threshold: 80
failOn: error

output:
  format: auto
  groupBy: severity

baseline:
  path: .vertaaux/baseline.json
  autoUpdate: false

ci:
  template: github

timeout: 60000
interval: 5000
```

Quick init: `vertaa init --ci github --yes`

## Policy-as-Code for CI

Advanced quality gating with branch overrides and bypass labels:

```yaml
# vertaa.policy.yml
version: "1"
name: "Production Quality Gate"

assertions:
  fail_on: error
  overall_score: 70
  max_new_errors: 0
  max_new_warnings: 5
  max_categories:
    accessibility: 3
    performance: 2

branches:
  main:
    pattern: "^main$|^master$"
    assertions:
      overall_score: 80
      max_new_errors: 0

bypass_labels:
  - "release-hotfix"
  - "critical-security-fix"

rule_overrides:
  - rule_id: "a11y/wcag-heading-hierarchy"
    enabled: false
    reason: "Not applicable to SPA"
```

```bash
# Initialize policy
vertaa policy init --template strict

# Validate policy syntax
vertaa policy validate

# Show effective policy (with branch overrides applied)
vertaa policy show
```

## Monorepo CI

```yaml
# Needs the checkout, so use the global install
- name: Install the CLI
  run: npm install -g @vertaaux/cli@0.8.3

- name: Detect workspaces
  run: |
    # Generate CI matrix from monorepo
    vertaa audit --detect-matrix > matrix.json
```

## Incremental CI (Only Changed Routes)

```yaml
# Needs the checkout, so use the global install
- name: Install the CLI
  run: npm install -g @vertaaux/cli@0.8.3

- name: Incremental audit
  env:
    VERTAAUX_API_KEY: ${{ secrets.VERTAAUX_API_KEY }}
  run: |
    vertaa audit "$DEPLOY_URL" \
      --incremental --base-branch main \
      --wait --threshold 80
```

## Multi-URL CI Audit

```yaml
- name: Audit critical pages
  env:
    VERTAAUX_API_KEY: ${{ secrets.VERTAAUX_API_KEY }}
  run: |
    URLS=(
      "https://staging.example.com"
      "https://staging.example.com/pricing"
      "https://staging.example.com/signup"
    )
    work=$(mktemp -d) || exit 1
    cd "$work" || exit 1
    FAILED=0
    for url in "${URLS[@]}"; do
      echo "Auditing $url..."
      npx --yes @vertaaux/cli@0.8.3 audit "$url" --wait --threshold 80 --fail-on error || FAILED=1
    done
    exit $FAILED
```
