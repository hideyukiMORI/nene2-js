# Premiers pas

Installez le client npm publié et appelez une API JSON NENE2 en cours d'exécution.

## Installation

À la **racine de votre application** (frontend Vite/React, script Node, etc.) :

```bash
npm install @hideyukimori/nene2-client@^1.0.0
```

Inutile de cloner `nene2-js` ou de le placer à côté de NENE2. Faites pointer `baseUrl` vers votre API NENE2 (ou nene2-python) en cours d'exécution.

Nécessite **Node 22+** (`fetch` natif) ou un navigateur moderne. Le paquet inclut les déclarations de types TypeScript (`.d.ts`).

## Exemple minimal

```ts
import { createNene2Client, Nene2ClientError } from '@hideyukimori/nene2-client';

const client = createNene2Client({
  baseUrl: 'http://localhost:8080',
});

const { health, ping } = await client.smoke();
console.log(health.status, ping.message);
```

## Authentification (facultatif)

```ts
const client = createNene2Client({
  baseUrl: process.env.NENE2_JS_API_BASE_URL!,
  apiKey: process.env.NENE2_MACHINE_API_KEY,
  bearer: process.env.NENE2_BEARER_TOKEN,
});

const protectedRoute = await client.getProtected();
```

Ne commitez jamais de clés d'API ni de secrets JWT. Utilisez des variables d'environnement dans vos applications ; voir [Configuration](/fr/reference/configuration).

## Vérifier l'origine de l'API

Le serveur qui écoute sur le port `8080` n'est pas toujours NENE2. Vérifiez la forme de la réponse health avant de lancer un smoke test en direct :

```bash
curl -sS http://localhost:8080/health | jq .
# attendu : { "status": "ok", "service": "NENE2" }
```

Une réponse inattendue (HTML, ou JSON d'un autre framework) déclenche une erreur client claire ; pour les réponses HTML, le message contient une indication.

Si `service` n'est pas `NENE2`, un autre processus occupe peut-être le port. Activez la vérification stricte du service pour rejeter la réponse :

```ts
await client.health({ strictService: true });
```

## Santé dégradée

Lorsqu'un contrôle de santé échoue, `/health` renvoie **503** avec `status: "degraded"` :

```ts
const health = await client.health({ allowDegraded: true });
```

Sans cette option, une réponse 503 lève une `Nene2ClientError`, comme tout autre statut d'échec.

## Étapes suivantes

- [Smoke test sur un serveur NENE2 réel](/fr/howto/live-smoke)
- [Synchronisation OpenAPI et codegen](/fr/howto/openapi-codegen)
- [API createNene2Client](/fr/reference/client-api)
