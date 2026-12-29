# SDK & API Reference

Programmatic access to VertaaUX via the JS SDK, the REST API (also from Python), webhooks, and the
MCP server. Checked against `@vertaaux/sdk` 2.1.x.

## JS SDK (`@vertaaux/sdk`)

### Install

```bash
npm install @vertaaux/sdk
```

### Client Setup

SDK 2.x exports a `VertaaUX` class. There is no `createVertaauxClient`, `verifyWebhookSignature`,
`paginate` or `generateIdempotencyKey` export.

```typescript
import { VertaaUX } from "@vertaaux/sdk";

const client = new VertaaUX({
  apiKey: process.env.VERTAAUX_API_KEY!, // sent as X-API-Key
  baseUrl: "https://vertaaux.ai/api/v1", // optional, this is the default
  maxRetries: 2,                         // optional, retries 429 and 5xx (default 2)
  timeout: 120_000,                      // optional, per-attempt ms (default 120000)
});
```

`POST /api/v1/audit` can run for up to 300 seconds, longer than the SDK's default 120-second
timeout; raise `timeout` (or pass `timeoutMs` on the call) for standard and deep audits.

### Methods

Every method except `audits.listAutoPaginate` also takes an optional last argument
`{ signal?: AbortSignal; timeoutMs?: number }`. `listAutoPaginate(params?, config?)` takes an
`AutoPaginateConfig` (`limit`, `maxItems`) instead.

```typescript
// Create an audit. The route usually runs it to completion before responding,
// so check status before polling.
const audit = await client.audits.create(
  { url: "https://example.com", mode: "standard" }, // basic (default) | standard | deep
  { idempotencyKey: crypto.randomUUID() },          // optional, sent as Idempotency-Key
);

// Poll if it is not finished yet (no built-in poller)
let result = audit;
while (result.status === "queued" || result.status === "running") {
  await new Promise((r) => setTimeout(r, 3000));
  result = await client.audits.retrieve(audit.job_id);
}
// result.status: "queued" | "running" | "completed" | "failed"

// Quota: plan, credits_total, credits_used, credits_remaining, reset_date
const quota = await client.quota.retrieve();

// Webhooks (secret is required, 16 to 128 characters; url must be https)
const webhook = await client.webhooks.create({
  url: "https://your-app.com/webhook",
  secret: process.env.WEBHOOK_SECRET!,
});
const { webhooks } = await client.webhooks.list();
await client.webhooks.delete(webhook.id);
```

Keep the `job_id` returned by `create` and use `client.audits.retrieve(jobId)` for that job.
The SDK also exposes `audits.list`, `audits.listAutoPaginate` and `audits.get`. These call
the plural audit history routes, which require a signed-in browser session. An API key
alone gets HTTP 401. History rows use `id`, while the job API returns `job_id`.

Other resources include `client.audits.createWithLLM(params)`,
`client.engines.list()`, `client.patches.generate(params)`, `client.verification.run(params)`,
`client.schedules.create/retrieve/list/update/delete`. Schedule params are snake_case, and
`schedules.retrieve` and `update` return `{ schedule }` at runtime although they are typed as
`Schedule`.

The SDK's `Audit`, `AuditScores` and `Issue` types don't match what the API returns: the API's
`scores` keys are `usability`, `clarity`, `ia`, `accessibility`, `conversion`, `semantic` and
`keyboard`, not the SDK's `ux`, `information_architecture` and `performance`. Read the fields you
need defensively.

### Errors

```typescript
import { AuthenticationError, RateLimitError, VertaaUXError } from "@vertaaux/sdk";

try {
  await client.audits.create({ url: "https://example.com" });
} catch (err) {
  if (err instanceof AuthenticationError) { /* 401: bad API key */ }
  else if (err instanceof RateLimitError) { /* 429: err.retryAfter seconds */ }
  else if (err instanceof VertaaUXError) { /* err.type, err.statusCode, err.requestId */ }
  else throw err;
}
```

Also exported: `ValidationError` (400), `PermissionError` (403), `NotFoundError` (404),
`IdempotencyError` (409), `APIError` (other statuses), `ConnectionError`, `isVertaaUXError`.

## Python

There is no published Python package. Call the REST API directly:

```python
import os
import requests

BASE_URL = "https://vertaaux.ai/api/v1"
HEADERS = {"X-API-Key": os.environ["VERTAAUX_API_KEY"]}

# The audit runs before the response comes back; the route may take up to 300 s (maxDuration).
job = requests.post(f"{BASE_URL}/audit", json={"url": "https://example.com", "mode": "standard"}, headers=HEADERS, timeout=300).json()
result = requests.get(f"{BASE_URL}/audit/{job['job_id']}", headers=HEADERS, timeout=30).json()
quota = requests.get(f"{BASE_URL}/quota", headers=HEADERS, timeout=10).json()
```

## REST API (Direct)

Base URL: `https://vertaaux.ai/api/v1` (`/v1/*` is also rewritten to `/api/v1/*`).

Send `X-API-Key: vx_live_...` for the create and retrieve job requests below.

### Create Audit

```http
POST /api/v1/audit
Content-Type: application/json
X-API-Key: vx_live_...
Idempotency-Key: optional-unique-key

{
  "url": "https://example.com",
  "mode": "standard"
}
```

Optional body fields: `engine_version`, `fail_on_score`, `fail_on_drop` (0 to 100), `categories`
(subset of the score categories), `source`, `timeout`, `user_agent`.

The route runs the audit before responding and returns **200** with `status: "completed"` (with
`scores`, `issues`, `metadata`, `gating`) or `status: "failed"` (with `error`). The route's
`maxDuration` is 300 seconds, so give clients a timeout of at least that. A repeated
`Idempotency-Key` with the same `url` and `mode` returns **202** with the existing job's `job_id`
and current `status`. Reusing an existing key with a different URL or mode normally returns
**409** `idempotency_key_conflict` (`IdempotencyError` in the SDK). Use a new key for each
distinct request. When two inserts race, the second request can receive the first job
instead of a conflict.

### Get Audit Result

```http
GET /api/v1/audit/{job_id}
X-API-Key: vx_live_...
```

Query: `severity`, `page` (default 1), `per_page` (default 100, max 1000), `fields` (comma-separated
issue fields), `delta=true` (score change against the previous completed audit of the same URL).

Response (200), trimmed:
```json
{
  "job_id": "abc123",
  "status": "completed",
  "url": "https://example.com",
  "mode": "standard",
  "progress": 100,
  "created_at": "2026-04-05T12:00:00.000Z",
  "completed_at": "2026-04-05T12:00:20.000Z",
  "ruleset_version": "...",
  "scores": {
    "usability": 85,
    "clarity": 72,
    "ia": 68,
    "accessibility": 90,
    "conversion": 78,
    "semantic": 82,
    "keyboard": 75
  },
  "issues": [ { "severity": "...", "category": "accessibility", "...": "..." } ],
  "total_issues": 42,
  "page": 1,
  "per_page": 100,
  "total_pages": 1
}
```

`issues` is the engine's stored issue list, flattened across categories, with `affected_users`
added where it can be derived. Field names vary by analyzer, so don't assume a fixed issue schema.

### Other Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/quota` | Plan and remaining credits |
| POST | `/api/v1/webhooks` | Create webhook (`url`, `secret`) |
| GET | `/api/v1/webhooks` | List webhooks |
| DELETE | `/api/v1/webhooks/{id}` | Delete webhook |
| POST | `/api/v1/a11y/audit` | Accessibility-only audit |
| GET | `/api/v1/audits` | List past audits with a browser session |
| GET | `/api/v1/audits/{id}` | Read a history entry with a browser session |
| GET | `/api/v1/audits/{id}/findings` | Findings for one audit |
| GET | `/api/v1/audit/{job_id}/issues/stream` | Stream issues (NDJSON) |
| POST | `/api/v1/findings/{id}/triage` | Triage a finding |
| POST | `/api/v1/findings/bulk-triage` | Triage several findings |
| POST | `/api/v1/patch` | Generate a fix patch |
| POST | `/api/v1/verify` | Verify a fix |
| GET, POST | `/api/v1/share/{slug}` | Read or act on a shared report |
| GET, POST | `/api/v1/tracked-sites` | List or add tracked sites |
| GET | `/api/v1/engines` | Engine versions |
| POST | `/api/v1/llm/audit` | LLM-backed audit |

There is no `GET /api/v1/findings` (cross-audit query) and no `POST /api/v1/share`.

## MCP Server

VertaaUX provides an MCP (Model Context Protocol) server for AI agent integration (Claude Desktop, custom agents).

The stdio server card is published at `https://vertaaux.ai/.well-known/mcp/server-card.json`, and
the tool list is `mcp-server/tool-catalog.json` (37 tools at the time of writing).

### MCP Tools Available

- `audit_url` — Start an audit job
- `get_audit` — Get audit results
- `get_findings` — Findings with severity and rule filters
- `get_quota` — Check remaining quota
- `create_webhook` — Set up webhooks

Read the server card or the catalog for the complete current list instead of copying a
hand-maintained one.

`get_findings` returns `structured_fix`, `fixability` and `recommended_fix` fields designed for AI
agent consumption.

### Claude Desktop Setup

Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "vertaaux": {
      "command": "npx",
      "args": ["-y", "@vertaaux/mcp-server"],
      "env": {
        "VERTAAUX_API_KEY": "vx_live_..."
      }
    }
  }
}
```

## Webhooks

### Event Types

Only `audit.completed` is delivered. Every webhook registered by the
user receives it for each completed audit. No `audit.failed` delivery is sent.

### Payload Structure

```json
{
  "event": "audit.completed",
  "delivery_id": "...",
  "webhook_id": "...",
  "job_id": "abc123",
  "created_at": "2026-04-05T12:00:00.000Z",
  "result_url": "https://vertaaux.ai/api/v1/audit/abc123",
  "data": { "scores": { }, "issues": { }, "metadata": { } }
}
```

`data` is the stored audit result, with issues grouped by category.

### Security

The SDK has no verification helper; verify in your handler. Each request carries:

- `X-Vertaaux-Signature`: hex HMAC-SHA256 of `` `${timestamp}.${rawBody}` `` with the webhook secret
- `X-Vertaaux-Signature-Timestamp`: Unix time in milliseconds

```typescript
import crypto from "node:crypto";

function isValidSignature(secret: string, rawBody: string, signature: string, timestampMs: string): boolean {
  const expected = crypto.createHmac("sha256", secret).update(`${timestampMs}.${rawBody}`).digest("hex");
  const isFresh = Math.abs(Date.now() - Number(timestampMs)) < 5 * 60 * 1000;
  const expectedBuf = Buffer.from(expected);
  const signatureBuf = Buffer.from(signature);
  // Compare byte lengths: timingSafeEqual throws when they differ (e.g. non-ASCII input).
  return isFresh && expectedBuf.byteLength === signatureBuf.byteLength &&
    crypto.timingSafeEqual(expectedBuf, signatureBuf);
}
```

Rejecting old timestamps (5 minutes above) is up to the receiver; the sender doesn't enforce it.

## Rate Limits

- Limits depend on the tier and the endpoint
- 429 responses include a `Retry-After` header
- The SDK retries 429s and 5xx with exponential backoff (`maxRetries`, default 2)

## Audit Source Tracking

Every audit records its source: `web`, `api`, `cli`, `mcp`, `sdk`, `browser-extension`,
`ide-extension`, `scheduler`, `mobile`, `webmcp` or `github-action`.
`POST /api/v1/audit` defaults to `api`. Use this for analytics and debugging.
