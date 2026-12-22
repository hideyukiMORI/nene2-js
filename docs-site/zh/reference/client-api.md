# createNene2Client API

工厂函数：`createNene2Client(config)` → `Nene2Client`。

## 系统 / 冒烟

| 方法               | 路径                   | 备注                                                                      |
| ------------------ | ---------------------- | ------------------------------------------------------------------------- |
| `frameworkSmoke()` | `GET /`                | 框架元数据                                                                |
| `health(options?)` | `GET /health`          | `allowDegraded` → 接受 503；`strictService` → 拒绝 `NENE2` 以外的任何服务 |
| `machineHealth()`  | `GET /machine/health`  | 需要 API 密钥                                                             |
| `ping()`           | `GET /examples/ping`   |                                                                           |
| `smoke()`          | 并行执行 health + ping |                                                                           |

## 示例 — notes

| 方法                   | HTTP                          |
| ---------------------- | ----------------------------- |
| `listNotes(params?)`   | `GET /examples/notes`         |
| `getNote(id)`          | `GET /examples/notes/{id}`    |
| `createNote(body)`     | `POST /examples/notes`        |
| `updateNote(id, body)` | `PUT /examples/notes/{id}`    |
| `deleteNote(id)`       | `DELETE /examples/notes/{id}` |

## 示例 — tags

tag 相关方法在 `/examples/tags` 下遵循相同的模式。

## 受保护

| 方法             | 路径                      | 备注       |
| ---------------- | ------------------------- | ---------- |
| `getProtected()` | `GET /examples/protected` | Bearer JWT |

所有方法都会使用导出的类型守卫校验 JSON 响应正文，并在失败时抛出 `Nene2ClientError`。
