# Use Case Playbooks

Two layers of guidance:

1. **Task Recipes** (below) — deterministic step sequences with explicit verification. Use these when executing.
2. **Detailed Playbooks** (further down) — extended prose with options, alternatives, and context. Use these when researching.

## Table of Contents

**Task Recipes (deterministic):**
- [Recipe: WCAG Compliance Audit](#recipe-wcag-compliance-audit)
- [Recipe: PR Quality Gate](#recipe-pr-quality-gate)
- [Recipe: Conversion Optimization](#recipe-conversion-optimization)
- [Recipe: Remediation Loop](#recipe-remediation-loop)
- [Recipe: Competitive Comparison](#recipe-competitive-comparison)
- [Recipe: Multi-Page Site Audit](#recipe-multi-page-site-audit)

**Detailed Playbooks (extended reference):**
- [Accessibility Audit](#accessibility-audit)
- [Full UX Audit](#full-ux-audit)
- [Conversion Audit](#conversion-audit)
- [Competitive Comparison](#competitive-comparison)
- [Site Monitoring](#site-monitoring)
- [PR Quality Gate](#pr-quality-gate)
- [Remediation Workflow](#remediation-workflow)
- [AI Agent Integration](#ai-agent-integration)
- [Multi-Page Site Audit](#multi-page-site-audit)
- [WCAG Compliance Report](#wcag-compliance-report)

---

# Task Recipes

Each recipe is a deterministic sequence with explicit triggers, exact commands, and verification steps. Follow them top-to-bottom — do not improvise unless the user explicitly diverges.

## Recipe: WCAG Compliance Audit

**Trigger phrases:** "WCAG audit", "accessibility compliance", "a11y deep scan", "WCAG report", "is my site WCAG compliant"

**Profile:** `wcag-aa`

**Steps:**

```bash
# 1. Run the audit with the wcag-aa profile. Exit code 1 or 3 means findings, not an error
vertaa audit <url> --profile wcag-aa --wait --format json > a11y.json

# 2. Triage findings
cat a11y.json | vertaa triage --verbose

# 3. Generate fix plan
cat a11y.json | vertaa fix-plan --json
```

**Verification (objective, auto-close):**
- Check: `accessibility` score in `a11y.json` is ≥ 85 (the profile's threshold)
- Check: zero accessibility findings with `impact: "critical"` (a11y impact level, not the general `severity` field)

**If fixes are applied:**
- Re-run step 1 with the same URL
- Confirm finding count decreased
- Confirm previously failing `wcagCriteria` no longer in `issues[]`

**Handoff to user (subjective):**
- Summary of remaining findings grouped by WCAG criterion
- Priority order from triage
- Estimated remediation effort per finding from `fix-plan`

---

## Recipe: PR Quality Gate

**Trigger phrases:** "PR gate", "block bad PRs", "CI quality check", "GitHub Actions UX audit", "fail the build on regressions"

**Profile:** `ci-gate`

**Steps:**

1. Add the GitHub Action workflow:

```yaml
name: UX Quality Gate
on: [pull_request]
jobs:
  ux-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: vertaaux/audit-action@v1
        with:
          url: ${{ env.PREVIEW_URL }}
          api-key: ${{ secrets.VERTAAUX_API_KEY }}
          mode: standard
          threshold: 80
          comment-on-pr: true
```

2. Set `VERTAAUX_API_KEY` as a repo secret.
3. Ensure `PREVIEW_URL` env var resolves to a deployed preview (Vercel, Netlify, etc.).

**Verification (objective, auto-close):**
- Check: workflow file is valid YAML (`yamllint .github/workflows/ux-gate.yml`)
- Check: secret exists (`gh secret list | grep VERTAAUX_API_KEY`)
- After first PR run: confirm exit code matches expected (0 = pass, 1 = blocked)

**If exit code is unexpected:**
- Read action logs
- Check `.vertaaux.yml` for conflicting thresholds (Action input > config file)
- Re-run with `--verbose` for diagnosis

**Handoff to user (subjective):**
- Whether the threshold (overall: 80) is right for this team
- Whether to extend the bypass labels list

---

## Recipe: Conversion Optimization

**Trigger phrases:** "improve conversion", "CTA audit", "funnel friction", "conversion-focused audit", "why isn't this page converting"

**Profile:** `conversion-focus` (Pro tier required)

**Steps:**

```bash
# 1. Run conversion-focused audit
vertaa audit <url> --profile conversion-focus --wait --format json > conv.json

# 2. Filter to conversion findings
cat conv.json | jq '.data.issues[] | select(.category == "conversion")'

# 3. AI explanation of issues
cat conv.json | vertaa explain --verbose

# 4. Generate prioritized action plan
cat conv.json | vertaa fix-plan --json
```

**Verification (objective, auto-close):**
- Check: `conversion` score in `conv.json` is present (not null — confirms Pro tier active)
- Check: `conversion` score is ≥ 75 if there are no `critical` or `high` findings, otherwise note delta

**Handoff to user (subjective — these are NEVER auto-resolved):**
- CTA wording suggestions (brand voice judgment)
- Trust signal placement (design opinion)
- Funnel restructure proposals (require business context)
- Copy A/B test ideas (need experiment infrastructure)

---

## Recipe: Remediation Loop

**Trigger phrases:** "fix issues from audit", "apply fixes", "remediate findings", "fix-all then verify"

**Profile:** Inherit from existing audit (no profile override)

**Steps:**

```bash
# 1. Generate fix plan
cat audit.json | vertaa fix-plan --json > plan.json

# 2. Generate fixes for a source file, review them and apply them
vertaa fix-all <job-id> --file-content "$(cat <source-file>)"

# 3. MANDATORY: re-run the same audit
vertaa audit <same-url> --profile <same-profile-as-original> --format json > audit-after.json

# 4. Compare before/after
vertaa compare --before audit.json --after audit-after.json
```

**Verification (objective, auto-close — NEVER skip step 3):**
- Check: `audit-after.json` has fewer total `issues[]` than original
- Check: specific `id`s from `plan.json` are absent from `.data.issues` in `audit-after.json`
- Check: overall score in `audit-after.json` ≥ original
- If any `mechanical` fix did NOT close: investigate (likely the fix needs human review)

**Handoff to user (subjective):**
- Findings classified as `contextual` or `visual` — these need human judgment
- Any `mechanical` fixes that failed verification

---

## Recipe: Competitive Comparison

**Trigger phrases:** "compare to competitor", "how does my site compare", "competitive analysis", "benchmark against X"

**Profile:** `quick-ux` (both sites need same profile for fair comparison)

**Steps:**

```bash
# 1. Audit your site
vertaa audit <your-url> --profile quick-ux --wait --format json > ours.json

# 2. Audit competitor with identical profile
vertaa audit <competitor-url> --profile quick-ux --wait --format json > theirs.json

# 3. Generate comparison narrative
vertaa compare --before ours.json --after theirs.json
```

**Verification (objective, auto-close):**
- Check: both audits used the same profile (`quick-ux`)
- Check: both audits completed with same `mode` (basic)

**Handoff to user (subjective — comparison interpretation is ALWAYS user judgment):**
- Strategic implications of score deltas (depends on goals)
- Whether competitor patterns are worth copying (brand fit)
- Which gaps matter for differentiation
- Note: VertaaUX measures UX quality, not market fit or pricing strategy

---

## Recipe: Multi-Page Site Audit

**Trigger phrases:** "audit my whole site", "multi-page audit", "audit all my routes", "site-wide UX scan"

**Profile:** Choose based on goal — `quick-ux` for breadth, `wcag-aa` for compliance

**Steps:**

```bash
# One audit per page. CLI 0.8.3 does not audit every route passed to --routes
mkdir -p audits
for route in / /pricing /features /signup /docs; do
  name=$(echo "$route" | tr / _)
  vertaa audit "https://example.com$route" --profile <profile> --wait \
    --format json > "audits/$name.json" || true
done

# Score and number of findings per page
jq '.data | { url, score: .scores.overall, issues: (.issues | length) }' audits/*.json
```

**Verification (objective, auto-close):**
- Check: `audits/` has one JSON file per route, and none is empty
- Check: each file has `.data.scores` (not null)

**If a file is empty:**
- Re-run that route without `|| true` to see the error

**Handoff to user (subjective):**
- Which routes need attention first (depends on traffic, business priority)
- Whether to set up site monitoring (offer the Site Monitoring playbook below)

---

# Detailed Playbooks

The sections below are extended prose reference for each workflow. Use them when you need options, alternatives, or background — not when you need to execute a deterministic sequence (use the recipes above for that).

---

## Accessibility Audit

**Goal:** Find and fix WCAG violations before they reach users.

Severity note:
- Finding severities are `critical`, `high`, `medium`, `low`, `info`. Older results can also use `error` and `warning`.
- Accessibility findings also carry impact levels `critical`, `serious`, `moderate`, `minor`.
- In the examples below, "critical findings" means accessibility findings with impact `critical`, not severity `critical`.

### Quick scan (< 30s)

```bash
vertaa a11y https://example.com --format md
```

### Deep compliance check

```bash
# Deep mode uses axe-core + AccessLint + custom analyzers (keyboard, live regions, semantic)
vertaa a11y https://example.com --mode deep --format md > a11y-report.md

# Filter to only serious+ issues
vertaa a11y https://example.com --mode deep --min-impact serious

# CI gate: fail if accessibility score < 85 or > 3 accessibility-impact critical findings
vertaa a11y https://example.com --mode deep \
  --fail-on-score 85 \
  --fail-on-findings 3
```

### Understanding results

Each finding includes:
- **wcagCriteria** — e.g., `1.4.3` (color contrast), `2.1.1` (keyboard accessible)
- **fixability** — `mechanical` (automatable, like adding alt text), `contextual` (needs human judgment), `visual` (design decision)
- **structured_fix** — machine-actionable operation: `add-attribute`, `set-attribute`, `remove-element`
- **impact** — `critical`, `serious`, `moderate`, `minor` (accessibility findings only)

### Fix workflow

```bash
# Get AI-powered fix suggestions
vertaa a11y https://example.com --mode deep --format json | vertaa fix-plan

# Generate patches
vertaa fix <job-id> --issue <issue-id> --file-content "$(cat <source-file>)"
vertaa fix-all <job-id> --file-content "$(cat <source-file>)"

# Verify fix works
vertaa verify --url <url> --selector "<css>" --issue <issue-id> \
  --search "<old code>" --replace "<new code>"
```

### Multi-engine dedup

VertaaUX deduplicates across engines using: `selector + wcagCriteria + ruleId` (all three must match). This prevents merging distinct violations that happen to share a selector.

---

## Full UX Audit

**Goal:** Comprehensive UX assessment across all 7 categories.

```bash
# Standard depth — good balance of speed and coverage
vertaa audit https://example.com --mode standard --wait

# Deep mode — most thorough, ~40s
vertaa audit https://example.com --mode deep --wait --format json > audit.json

# AI summary of findings
cat audit.json | vertaa explain --verbose

# Priority triage with effort estimates
cat audit.json | vertaa triage

# Structured remediation plan
cat audit.json | vertaa fix-plan --json
```

### Score interpretation

| Score | Rating | Action |
|-------|--------|--------|
| 90-100 | Excellent | Minor polish |
| 75-89 | Good | Address high-severity issues |
| 50-74 | Needs work | Prioritize critical + high issues |
| 0-49 | Poor | Major redesign needed |

### Category weights (overall score)

accessibility (20%) + conversion (20%) + usability (20%) + clarity (15%) + ia (10%) + semantic (8%) + keyboard (7%)

### Free vs Pro

Free tier receives scores for: usability, clarity, ia, accessibility. The categories `conversion`, `semantic`, `keyboard` are nulled (upgrade to Pro). Issue count is also limited on free tier.

---

## Conversion Audit

**Goal:** Identify CTA, funnel, and trust issues hurting conversions.

```bash
# Full audit (conversion is one of 7 categories, weight: 20%)
vertaa audit https://example.com/pricing --mode deep --wait --format json > audit.json

# Extract conversion-specific findings
cat audit.json | jq '.data.issues[] | select(.category == "conversion")'

# AI analysis of conversion issues
cat audit.json | vertaa explain

# Generate team playbook for conversion improvements
cat audit.json | vertaa doc --team "Growth"
```

**What conversion analysis checks:**
- CTA placement, visibility, and wording strength
- Funnel gaps and dead-end pages
- Trust indicators (testimonials, badges, social proof)
- Layout friction and cognitive overload
- Mobile vs desktop conversion paths
- Form complexity and abandonment signals

**Note:** Conversion scoring requires Pro tier.

---

## Competitive Comparison

**Goal:** Compare your site against a competitor.

### URL-to-URL comparison

```bash
# Compare two URLs directly
vertaa compare https://yoursite.com https://competitor.com

# With LLM-powered narrative
vertaa compare --before yoursite-audit.json --after competitor-audit.json
```

### Structured comparison workflow

```bash
# Audit both sites
vertaa audit https://yoursite.com --mode standard --wait --format json > ours.json
vertaa audit https://competitor.com --mode standard --wait --format json > theirs.json

# Generate comparison narrative with score deltas
vertaa compare --before ours.json --after theirs.json

# Generate release notes style comparison
vertaa diff "$THEIR_JOB" --compare "$OUR_JOB" --format json | vertaa release-notes
```

---

## Site Monitoring

**Goal:** Track UX quality over time, catch regressions.

### Baseline setup

```bash
# Run initial audit and create baseline
vertaa audit https://example.com --mode standard --wait --format json > initial.json
JOB_ID=$(cat initial.json | jq -r '.data.job_id')
vertaa baseline $JOB_ID

# Baseline saved to .vertaaux/baseline.json
```

### Check for regressions

```bash
# Run new audit and compare
vertaa audit https://example.com --mode standard --wait
vertaa diff

# In CI: fail on regression
vertaa audit https://example.com --wait --threshold 80 --fail-on error
```

### Webhook-based monitoring

```typescript
import { VertaaUX } from "@vertaaux/sdk";

const client = new VertaaUX({ apiKey: process.env.VERTAAUX_API_KEY! });

// Register a webhook. Every webhook receives audit.completed, the only event sent;
// there is no event filter and failed audits send no webhook.
await client.webhooks.create({
  url: "https://your-app.com/webhook/vertaaux",
  secret: process.env.WEBHOOK_SECRET!, // 16 to 128 characters, used to sign deliveries
});

// Trigger periodic audits via API
await client.audits.create({
  url: "https://example.com",
  mode: "standard",
});
```

---

## PR Quality Gate

**Goal:** Block PRs that degrade UX quality.

### GitHub Actions (recommended)

`fail-on-critical` below fails on any finding with `critical` severity, in any category.

```yaml
name: UX Quality Gate
on: [pull_request]

jobs:
  ux-gate:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4

      - uses: vertaaux/audit-action@v1
        with:
          url: ${{ env.PREVIEW_URL }}
          api-key: ${{ secrets.VERTAAUX_API_KEY }}
          mode: standard
          threshold: 80
          fail-on-critical: true
          comment-on-pr: true
```

### CLI-based gate

```bash
# Simple threshold
vertaa audit $PREVIEW_URL --wait --threshold 80 --fail-on error

# Review PR diff against audit
gh pr diff $PR_NUMBER | vertaa patch-review --job $JOB_ID

# Generate PR comment
vertaa comment --input results.json --format markdown
```

### Per-category thresholds

The Action accepts `overall`, `usability`, `accessibility` and `clarity`.

```yaml
# .vertaaux.yml or action input
thresholds:
  usability: 75
  accessibility: 85
  clarity: 70
```

---

## Remediation Workflow

**Goal:** Systematically fix issues from an audit.

### Step 1: Triage

```bash
vertaa audit https://example.com --mode deep --wait --format json > audit.json
cat audit.json | vertaa triage --verbose
```

Output: P0/P1/P2 priority buckets with effort estimates.

### Step 2: Plan

```bash
cat audit.json | vertaa fix-plan --json
```

Output: Ordered remediation steps with dependencies.

### Step 3: Fix

```bash
# Fix one issue at a time
vertaa fix <job-id> --issue <issue-id> --file-content "$(cat <source-file>)"

# Or generate all fixes for one source file
vertaa fix-all <job-id> --file-content "$(cat <source-file>)"
```

### Step 4: Verify

```bash
vertaa verify --url <url> --selector "<css>" --issue <issue-id> \
  --search "<old code>" --replace "<new code>"
```

### Step 5: Document

```bash
# Generate team playbook for recurring issues
cat audit.json | vertaa doc --team "Frontend" --format markdown

# Generate release notes from before/after
vertaa compare --before baseline.json --after current.json
vertaa diff "$AFTER" --compare "$BEFORE" --format json | vertaa release-notes
```

---

## AI Agent Integration

**Goal:** Let AI agents (Claude, custom) run audits programmatically.

### Via MCP Server

Add to Claude Desktop `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "vertaaux": {
      "command": "npx",
      "args": ["-y", "@vertaaux/mcp-server"],
      "env": { "VERTAAUX_API_KEY": "vx_live_..." }
    }
  }
}
```

Common MCP tools include `audit_url`, `get_audit`, and `get_quota`. Read `https://vertaaux.ai/.well-known/mcp/server-card.json` for the complete current 37-tool list.

MCP findings include AI-optimized fields: `structured_fix`, `fixability`, `recommended_fix`.

### Via SDK in agent code

```typescript
import { VertaaUX } from "@vertaaux/sdk";

const client = new VertaaUX({ apiKey: process.env.VERTAAUX_API_KEY! });

// Agent creates audit
const audit = await client.audits.create({ url: targetUrl, mode: "standard" });

// GET returns a flat page of issues even when POST completed inline.
if (audit.status === "failed") throw new Error(audit.error ?? "Audit failed");
let result = await client.audits.retrieve(audit.job_id);
while (result.status === "queued" || result.status === "running") {
  await new Promise((r) => setTimeout(r, 5000));
  result = await client.audits.retrieve(audit.job_id);
}
if (result.status === "failed") throw new Error(result.error ?? "Audit failed");

// Select priority findings from this page, including legacy "error" results.
const prioritySeverities = new Set(["critical", "high", "error"]);
const priorityIssues = (result.issues ?? []).filter(i => prioritySeverities.has(i.severity));
// SDK issues carry no fixability field; use the MCP get_findings tool for it.
```

### Via CLI with machine mode

```bash
# Machine-readable JSON output (stdout = data, stderr = diagnostics)
vertaa audit https://example.com --wait --machine --format json 2>/dev/null

# Pipe through agent processing
vertaa audit https://example.com --machine --format json 2>/dev/null | agent-process
```

---

## Multi-Page Site Audit

**Goal:** Audit multiple pages of a site systematically.

### CLI approach

```bash
URLS=(
  "https://example.com"
  "https://example.com/pricing"
  "https://example.com/features"
  "https://example.com/signup"
  "https://example.com/docs"
)

for url in "${URLS[@]}"; do
  echo "Auditing $url..."
  vertaa audit "$url" --mode standard --wait --format json >> all-results.jsonl
done
```

### SDK approach (parallel)

```typescript
const urls = [
  "https://example.com",
  "https://example.com/pricing",
  "https://example.com/signup",
];

async function auditPage(url: string) {
  const audit = await client.audits.create({ url, mode: "standard" });
  let result = await client.audits.retrieve(audit.job_id);
  while (result.status === "queued" || result.status === "running") {
    await new Promise((r) => setTimeout(r, 3000));
    result = await client.audits.retrieve(audit.job_id);
  }
  if (result.status === "failed") throw new Error(result.error ?? `Audit failed: ${url}`);
  return result;
}

const results = await Promise.all(urls.map(auditPage));
```

---

## WCAG Compliance Report

**Goal:** Generate a WCAG 2.2 compliance report for stakeholders.

```bash
# Deep accessibility audit with markdown report
vertaa a11y https://example.com --mode deep --format md > wcag-report.md

# Add AI explanation and triage
vertaa a11y https://example.com --mode deep --format json > a11y.json
cat a11y.json | vertaa explain --verbose > explanation.md
cat a11y.json | vertaa triage > triage.md

# Generate team playbook for remediation
cat a11y.json | vertaa doc --team "Accessibility" --format markdown > playbook.md
```

### Findings structure for compliance mapping

Each finding maps to WCAG criteria:
- `wcagCriteria`: e.g., `"1.4.3"` (Contrast), `"2.1.1"` (Keyboard), `"4.1.2"` (Name, Role, Value)
- `ruleId`: engine-specific rule identifier
- `impact`: `critical`/`serious`/`moderate`/`minor` (accessibility findings only)
- `fixability`: helps estimate remediation effort
- `structured_fix`: provides machine-actionable fix operations
