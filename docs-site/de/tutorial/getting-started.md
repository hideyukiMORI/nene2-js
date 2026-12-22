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
import { createNene2Client, Nene2ClientError } from '@hideyukimori/nene2-client';

const client = createNene2Client({
  baseUrl: 'http://localhost:8080',
});

const { health, ping } = await client.smoke();
console.log(health.status, ping.message);
```

## Authentifizierung (optional)

```ts
const client = createNene2Client({
  baseUrl: process.env.NENE2_JS_API_BASE_URL!,
  apiKey: process.env.NENE2_MACHINE_API_KEY,
  bearer: process.env.NENE2_BEARER_TOKEN,
});

const protectedRoute = await client.getProtected();
```

Committen Sie niemals API-Schlüssel oder JWT-Secrets. Verwenden Sie in Apps Umgebungsvariablen; siehe [Konfiguration](/de/reference/configuration).

## API-Origin prüfen

Der Server auf Port `8080` ist nicht immer NENE2. Prüfen Sie die Struktur der Health-Antwort, bevor Sie einen Live-Smoke-Test ausführen:

```bash
curl -sS http://localhost:8080/health | jq .
# erwartet: { "status": "ok", "service": "NENE2" }
```

Eine unerwartete Antwort (HTML oder JSON eines anderen Frameworks) löst einen eindeutigen Client-Fehler aus; bei HTML-Antworten enthält die Meldung einen Hinweis.

Ist `service` nicht `NENE2`, belegt möglicherweise ein anderer Prozess den Port. Verwenden Sie die strikte Service-Prüfung, um dessen Antworten abzuweisen:

```ts
await client.health({ strictService: true });
```

## Eingeschränkter Health-Status

Wenn eine Zustandsprüfung fehlschlägt, gibt `/health` **503** mit `status: "degraded"` zurück:

```ts
const health = await client.health({ allowDegraded: true });
```

Ohne diese Option wirft eine 503-Antwort wie jeder andere Nicht-Erfolgsstatus einen `Nene2ClientError`.

## Nächste Schritte

- [Live-Smoke-Tests gegen NENE2](/de/howto/live-smoke)
- [OpenAPI-Sync & Codegen](/de/howto/openapi-codegen)
- [createNene2Client-API](/de/reference/client-api)
