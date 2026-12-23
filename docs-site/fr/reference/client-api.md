# API createNene2Client

Fabrique : `createNene2Client(config)` → `Nene2Client`.

## Système / smoke

| Méthode            | Chemin                     | Notes                                                                                    |
| ------------------ | -------------------------- | ---------------------------------------------------------------------------------------- |
| `frameworkSmoke()` | `GET /`                    | Métadonnées du framework                                                                 |
| `health(options?)` | `GET /health`              | `allowDegraded` → accepte 503 ; `strictService` → rejette tout service autre que `NENE2` |
| `machineHealth()`  | `GET /machine/health`      | Clé d'API requise                                                                        |
| `ping()`           | `GET /examples/ping`       |                                                                                          |
| `smoke()`          | health + ping en parallèle |                                                                                          |

## Exemples — notes

| Méthode                | HTTP                          |
| ---------------------- | ----------------------------- |
| `listNotes(params?)`   | `GET /examples/notes`         |
| `getNote(id)`          | `GET /examples/notes/{id}`    |
| `createNote(body)`     | `POST /examples/notes`        |
| `updateNote(id, body)` | `PUT /examples/notes/{id}`    |
| `deleteNote(id)`       | `DELETE /examples/notes/{id}` |

## Exemples — tags

Les méthodes des tags suivent le même pattern sous `/examples/tags`.

## Routes protégées

| Méthode          | Chemin                    | Notes      |
| ---------------- | ------------------------- | ---------- |
| `getProtected()` | `GET /examples/protected` | JWT Bearer |

Toutes les méthodes valident le corps JSON des réponses avec les gardes de type exportées et lèvent une `Nene2ClientError` en cas d'échec.
