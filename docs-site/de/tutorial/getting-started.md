# Erste Schritte

Installieren Sie den veröffentlichten npm-Client und rufen Sie eine laufende NENE2-JSON-API auf.

## Installation

Im **Projektstammverzeichnis Ihrer App** (Vite/React-Frontend, Node-Skript usw.):

```bash
npm install @hideyukimori/nene2-client@^1.0.0
```

Sie müssen `nene2-js` nicht klonen oder neben NENE2 ablegen. Setzen Sie `baseUrl` auf die URL Ihrer laufenden NENE2-API (oder nene2-python-API).

Voraussetzung ist **Node 22+** (natives `fetch`) oder ein moderner Browser. Das Paket enthält TypeScript-Typdeklarationen (`.d.ts`).

## Minimales Beispiel

```ts
import { createNene2Client } from '@hideyukimori/nene2-client';

const client = createNene2Client({ baseUrl: 'http://localhost:8080' });
const { health, ping } = await client.smoke();
```

## API-Herkunft prüfen

```bash
curl -sS http://localhost:8080/health | jq .
# erwartet: { "status": "ok", "service": "NENE2" }
```

Ist `service` nicht `NENE2`, belegt möglicherweise ein anderer Prozess den Port. Verwenden Sie die strikte Service-Prüfung, um dessen Antworten abzuweisen:

```ts
await client.health({ strictService: true });
```

## Degraded health

```ts
const health = await client.health({ allowDegraded: true });
```

Committen Sie niemals API-Schlüssel oder JWT-Secrets. Verwenden Sie in Apps Umgebungsvariablen.

## Nächste Schritte

- [Live-Smoke gegen NENE2](/de/howto/live-smoke)
- [OpenAPI-Sync & Codegen](/de/howto/openapi-codegen)
- [createNene2Client API](/de/reference/client-api)
