# createNene2Client API

ファクトリ: `createNene2Client(config)` → `Nene2Client`。

## システム

| メソッド           | パス                     | 備考                                                                          |
| ------------------ | ------------------------ | ----------------------------------------------------------------------------- |
| `frameworkSmoke()` | `GET /`                  | フレームワークのメタデータ                                                    |
| `health(options?)` | `GET /health`            | `allowDegraded` → 503 を許容、`strictService` → `NENE2` 以外の service を拒否 |
| `machineHealth()`  | `GET /machine/health`    | API キーが必要                                                                |
| `ping()`           | `GET /examples/ping`     |                                                                               |
| `smoke()`          | health + ping を並列実行 |                                                                               |

## 例: notes

| メソッド               | HTTP                          |
| ---------------------- | ----------------------------- |
| `listNotes(params?)`   | `GET /examples/notes`         |
| `getNote(id)`          | `GET /examples/notes/{id}`    |
| `createNote(body)`     | `POST /examples/notes`        |
| `updateNote(id, body)` | `PUT /examples/notes/{id}`    |
| `deleteNote(id)`       | `DELETE /examples/notes/{id}` |

## 例: tags

tags のメソッドも `/examples/tags` 配下で同じ形式です。

## 保護ルート

| メソッド         | パス                      | 備考       |
| ---------------- | ------------------------- | ---------- |
| `getProtected()` | `GET /examples/protected` | Bearer JWT |

すべてのメソッドはエクスポートされた型ガードで JSON レスポンスボディを検証し、失敗時は `Nene2ClientError` を throw します。
