# 設定

| フィールド  | 説明                                                  |
| ----------- | ----------------------------------------------------- |
| `baseUrl`   | API のオリジン（末尾スラッシュは除去）                |
| `apiKey`    | `X-NENE2-API-Key`                                     |
| `bearer`    | Bearer JWT                                            |
| `fetch`     | テストダブルまたは polyfill を注入                    |
| `signal`    | 全リクエストに転送                                    |
| `timeoutMs` | リクエストごとのタイムアウト（`AbortSignal.timeout`） |

SDK は `.env` を読まないため、シークレットはアプリ側の環境変数から渡してください。`baseUrl` には信頼できる設定値だけを指定してください（SSRF に注意）。
