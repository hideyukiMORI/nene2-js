# Premiers pas

Installez le client npm publié et appelez une API JSON NENE2 en cours d'exécution.

## Installation

À la **racine de votre application** (frontend Vite/React, script Node, etc.) :

```bash
npm install @hideyukimori/nene2-client@^1.0.0
```

Inutile de cloner `nene2-js` ou de le placer à côté de NENE2. Faites pointer `baseUrl` vers votre API NENE2 (ou nene2-python) en cours d'exécution.

Nécessite **Node 22+** (`fetch` natif) ou un navigateur moderne.

## Exemple minimal

```ts
import { createNene2Client } from '@hideyukimori/nene2-client';

const client = createNene2Client({ baseUrl: 'http://localhost:8080' });
const { health, ping } = await client.smoke();
```

## Vérifier l'origine de l'API

```bash
curl -sS http://localhost:8080/health | jq .
# attendu : { "status": "ok", "service": "NENE2" }
```

Si `service` n'est pas `NENE2`, un autre processus occupe peut-être le port. Activez la vérification stricte du service pour rejeter la réponse :

```ts
await client.health({ strictService: true });
```

## Santé dégradée

```ts
const health = await client.health({ allowDegraded: true });
```

Sans cette option, une réponse 503 (`status: "degraded"`) lève une `Nene2ClientError`, comme tout autre statut d'échec. Par ailleurs, ne commitez jamais de clés API ni de secrets JWT.

## Suite

- [Smoke test en direct](/fr/howto/live-smoke)
- [OpenAPI & codegen](/fr/howto/openapi-codegen)
- [API createNene2Client](/fr/reference/client-api)
