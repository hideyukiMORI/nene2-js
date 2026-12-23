# Configuration

## Nene2ClientConfig

| Champ       | Type            | Description                                                                                   |
| ----------- | --------------- | --------------------------------------------------------------------------------------------- |
| `baseUrl`   | `string`        | Origine de l'API ; les barres obliques finales sont retirées                                  |
| `apiKey`    | `string?`       | Envoyé dans `X-NENE2-API-Key`                                                                 |
| `bearer`    | `string?`       | Envoyé sous la forme `Authorization: Bearer …`, avec miroir dans `X-Authorization` par défaut |
| `fetch`     | `typeof fetch?` | Double de test ou polyfill                                                                    |
| `signal`    | `AbortSignal?`  | Transmis à chaque requête                                                                     |
| `timeoutMs` | `number?`       | Délai d'expiration par requête (`AbortSignal.timeout`)                                                   |

## Variables d'environnement (applications)

| Variable                 | Rôle                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| `NENE2_JS_API_BASE_URL`  | URL de base pour les smoke tests en direct et le développement local                       |
| `NENE2_JS_OPENAPI_PATH`  | Remplace le chemin du fichier OpenAPI utilisé par `contracts:sync`                         |
| `NENE2_MACHINE_API_KEY`  | Clé d'API pour les routes machine (voir la documentation de NENE2)                         |
| `NENE2_LOCAL_JWT_SECRET` | Secret JWT pour émettre des tokens de développement ; doit correspondre à celui du serveur |

Le SDK **transmet** les identifiants ; il ne lit pas les fichiers `.env`. Ne committez jamais de secrets.

## Notes de sécurité

- Traitez `baseUrl` comme une configuration de confiance (risque de SSRF si les utilisateurs finaux la contrôlent).
- Journalisez `Nene2ClientError` avec prudence : `problem.detail` peut contenir des messages du serveur.
- Les identifiants de chemin sont interpolés avec `String(id)` ; préférez des identifiants numériques ou des chaînes assainies provenant de votre couche métier.
