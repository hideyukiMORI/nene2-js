# Configuration

| Champ       | Description                                 |
| ----------- | ------------------------------------------- |
| `baseUrl`   | Origine de l'API (sans slash final)         |
| `apiKey`    | `X-NENE2-API-Key`                           |
| `bearer`    | Bearer JWT                                  |
| `fetch`     | Double de test ou polyfill                  |
| `signal`    | Transmis à chaque requête                   |
| `timeoutMs` | Timeout par requête (`AbortSignal.timeout`) |

Fournissez les secrets via des variables d'environnement côté application — ne les commitez jamais dans le dépôt.
