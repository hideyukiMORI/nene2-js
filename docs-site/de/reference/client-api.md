# createNene2Client API

Factory: `createNene2Client(config)` → `Nene2Client`.

## System / Smoke

| Methode            | Pfad                   | Hinweise                                                                                        |
| ------------------ | ---------------------- | ----------------------------------------------------------------------------------------------- |
| `frameworkSmoke()` | `GET /`                | Framework-Metadaten                                                                             |
| `health(options?)` | `GET /health`          | `allowDegraded` → 503 akzeptieren; `strictService` → jeden anderen Service als `NENE2` ablehnen |
| `machineHealth()`  | `GET /machine/health`  | Erfordert API-Schlüssel                                                                         |
| `ping()`           | `GET /examples/ping`   |                                                                                                 |
| `smoke()`          | health + ping parallel |                                                                                                 |

## Beispiele – Notes

| Methode                | HTTP                          |
| ---------------------- | ----------------------------- |
| `listNotes(params?)`   | `GET /examples/notes`         |
| `getNote(id)`          | `GET /examples/notes/{id}`    |
| `createNote(body)`     | `POST /examples/notes`        |
| `updateNote(id, body)` | `PUT /examples/notes/{id}`    |
| `deleteNote(id)`       | `DELETE /examples/notes/{id}` |

## Beispiele – Tags

Die Tag-Methoden folgen demselben Muster unter `/examples/tags`.

## Geschützt

| Methode          | Pfad                      | Hinweise   |
| ---------------- | ------------------------- | ---------- |
| `getProtected()` | `GET /examples/protected` | Bearer-JWT |

Alle Methoden validieren JSON-Antwort-Bodies mit den exportierten Type-Guards und werfen bei Fehlern `Nene2ClientError`.
