# 配置

## Nene2ClientConfig

| 字段        | 类型            | 说明                                                                      |
| ----------- | --------------- | ------------------------------------------------------------------------- |
| `baseUrl`   | `string`        | API 的源（origin）；末尾斜杠会被去除                                      |
| `apiKey`    | `string?`       | 以 `X-NENE2-API-Key` 请求头发送                                           |
| `bearer`    | `string?`       | 以 `Authorization: Bearer …` 请求头发送，默认同时镜像到 `X-Authorization` |
| `fetch`     | `typeof fetch?` | 测试替身或 polyfill                                                       |
| `signal`    | `AbortSignal?`  | 转发给每个请求                                                            |
| `timeoutMs` | `number?`       | 单次请求超时（`AbortSignal.timeout`）                                     |

## 环境变量（应用）

| 变量                     | 用途                                          |
| ------------------------ | --------------------------------------------- |
| `NENE2_JS_API_BASE_URL`  | 用于实时冒烟测试和本地开发的基础 URL          |
| `NENE2_JS_OPENAPI_PATH`  | 覆盖 `contracts:sync` 使用的 OpenAPI 文件路径 |
| `NENE2_MACHINE_API_KEY`  | 机器路由的 API 密钥（见 NENE2 文档）          |
| `NENE2_LOCAL_JWT_SECRET` | 用于签发开发令牌的 JWT 密钥；必须与服务器一致 |

SDK 只**转发**凭据，不会读取 `.env` 文件。切勿提交密钥。

## 安全说明

- 将 `baseUrl` 视为受信任的配置（如果最终用户能够控制它，就存在 SSRF 风险）。
- 记录 `Nene2ClientError` 日志时请谨慎 — `problem.detail` 可能包含服务器消息。
- 路径 ID 通过 `String(id)` 插入；请优先使用数字 ID，或来自领域层的已净化字符串。
