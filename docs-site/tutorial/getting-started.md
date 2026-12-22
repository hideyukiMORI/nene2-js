# Getting started

Install the published client and call a running NENE2 JSON API.

## Install

In **your app’s project root** (Vite/React frontend, Node script, etc.):

```bash
npm install @hideyukimori/nene2-client@^1.0.0
```

You do not need to clone `nene2-js` or place it next to NENE2. Point `baseUrl` at your running NENE2 (or nene2-python) API.

Requires **Node 22+** (native `fetch`) or a modern browser. The package includes TypeScript type declarations (`.d.ts`).

## Minimal example

```ts
import { createNene2Client, Nene2ClientError } from '@hideyukimori/nene2-client';

const client = createNene2Client({
  baseUrl: 'http://localhost:8080',
});

const { health, ping } = await client.smoke();
console.log(health.status, ping.message);
```

## Authentication (optional)

```ts
const client = createNene2Client({
  baseUrl: process.env.NENE2_JS_API_BASE_URL!,
  apiKey: process.env.NENE2_MACHINE_API_KEY,
  bearer: process.env.NENE2_BEARER_TOKEN,
});

const protectedRoute = await client.getProtected();
```

Never commit API keys or JWT secrets. Use environment variables in apps; see [Configuration](/reference/configuration).

## Verify the API origin

The server on port `8080` is not always NENE2. Confirm the shape of the health response before running a live smoke test:

```bash
curl -sS http://localhost:8080/health | jq .
# expect: { "status": "ok", "service": "NENE2" }
```

An unexpected response (HTML, or JSON from another framework) triggers a clear client error; for HTML responses, the message includes a hint.

If `service` is not `NENE2`, another process may be using the port. Use strict service checking to reject it:

```ts
await client.health({ strictService: true });
```

## Degraded health

When a health check fails, `/health` returns **503** with `status: "degraded"`:

```ts
const health = await client.health({ allowDegraded: true });
```

Without this option, a 503 response throws a `Nene2ClientError`, like any other non-success status.

## Next steps

- [Live smoke against NENE2](/howto/live-smoke)
- [OpenAPI sync & codegen](/howto/openapi-codegen)
- [createNene2Client API](/reference/client-api)
