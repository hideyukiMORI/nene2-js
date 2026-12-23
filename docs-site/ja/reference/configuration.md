# 設定

## Nene2ClientConfig

| フィールド  | 型              | 説明                                                                                      |
| ----------- | --------------- | ----------------------------------------------------------------------------------------- |
| `baseUrl`   | `string`        | API のオリジン（末尾スラッシュは除去）                                                    |
| `apiKey`    | `string?`       | `X-NENE2-API-Key` ヘッダーとして送信                                                      |
| `bearer`    | `string?`       | `Authorization: Bearer …` として送信（デフォルトでは `X-Authorization` にも同じ値を設定） |
| `fetch`     | `typeof fetch?` | テストダブルまたは polyfill を注入                                                        |
| `signal`    | `AbortSignal?`  | 全リクエストに転送                                                                        |
| `timeoutMs` | `number?`       | リクエストごとのタイムアウト（`AbortSignal.timeout`）                                     |

## 環境変数（アプリ側）

| 変数                     | 用途                                                                  |
| ------------------------ | --------------------------------------------------------------------- |
| `NENE2_JS_API_BASE_URL`  | live smoke テストとローカル開発で使うベース URL                       |
| `NENE2_JS_OPENAPI_PATH`  | `contracts:sync` が使う OpenAPI ファイルのパスを上書き                |
| `NENE2_MACHINE_API_KEY`  | machine ルート用の API キー（NENE2 のマニュアルを参照）               |
| `NENE2_LOCAL_JWT_SECRET` | 開発用トークンの発行に使う JWT シークレット（サーバー側と一致させる） |

SDK は認証情報を**転送する**だけで、`.env` ファイルは読みません。シークレットは決してコミットしないでください。

## セキュリティ上の注意

- `baseUrl` は信頼できる設定値として扱ってください（エンドユーザーが制御できると SSRF のリスクがあります）。
- `Nene2ClientError` をログに出力するときは注意してください。`problem.detail` にサーバーのメッセージが含まれることがあります。
- パスの ID は `String(id)` で埋め込まれます。数値の ID か、ドメイン層でサニタイズ済みの文字列を使ってください。
