# 配置

| 字段        | 说明                                    |
| ----------- | --------------------------------------- |
| `baseUrl`   | API 的源（origin）；末尾斜杠会被去除    |
| `apiKey`    | 以 `X-NENE2-API-Key` 请求头发送         |
| `bearer`    | 以 `Authorization: Bearer …` 请求头发送 |
| `fetch`     | 测试替身或 polyfill                     |
| `signal`    | 转发给每个请求                          |
| `timeoutMs` | 单次请求超时（`AbortSignal.timeout`）   |

SDK 只转发凭据，不会读取 `.env` 文件；密钥请通过应用的环境变量提供，切勿提交到仓库。
