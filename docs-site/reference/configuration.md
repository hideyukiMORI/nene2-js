# Configuration

## Nene2ClientConfig

| Field       | Type            | Description                                                                 |
| ----------- | --------------- | --------------------------------------------------------------------------- |
| `baseUrl`   | `string`        | API origin; trailing slashes are stripped                                   |
| `apiKey`    | `string?`       | Sent as `X-NENE2-API-Key`                                                   |
| `bearer`    | `string?`       | Sent as `Authorization: Bearer …`, mirrored to `X-Authorization` by default |
| `fetch`     | `typeof fetch?` | Test double or polyfill                                                     |
| `signal`    | `AbortSignal?`  | Forwarded to every request                                                  |
| `timeoutMs` | `number?`       | Per-request timeout (`AbortSignal.timeout`)                                 |

## Environment variables (apps)

| Variable                 | Purpose                                                  |
| ------------------------ | -------------------------------------------------------- |
| `NENE2_JS_API_BASE_URL`  | Base URL for live smoke tests and local development      |
| `NENE2_JS_OPENAPI_PATH`  | Overrides the OpenAPI file path used by `contracts:sync` |
| `NENE2_MACHINE_API_KEY`  | API key for machine routes (see the NENE2 docs)          |
| `NENE2_LOCAL_JWT_SECRET` | JWT secret for issuing dev tokens; must match the server |

The SDK **forwards** credentials; it does not read `.env` files. Never commit secrets.

## Security notes

- Treat `baseUrl` as trusted configuration (SSRF risk if end users control it).
- Log `Nene2ClientError` carefully — `problem.detail` may contain server messages.
- Path IDs are interpolated with `String(id)`; prefer numeric IDs or sanitized strings from your domain layer.
