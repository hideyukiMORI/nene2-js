# エラーとバリデーション

## Nene2ClientError

| プロパティ  | 説明                                                                    |
| ----------- | ----------------------------------------------------------------------- |
| `status`    | HTTP ステータス（`0` = ネットワークエラー / 中断 / タイムアウト）       |
| `url`       | リクエスト URL                                                          |
| `problem`   | パース済み Problem Details（レスポンスボディが Problem Details の場合） |
| `rateLimit` | `Retry-After` / `X-RateLimit-*`（ヘッダがある場合）                     |

`isNene2ClientError` は型ガードです。DNS エラーや接続エラーも含め、クライアントで起きる **すべて** の失敗の判定に使います。

## ヘルパー

`validationErrorsFromClientError`, `validationErrorsByField`, `isNene2ValidationFailedProblem`

クライアントを使わない場合でも、`parseProblemDetails` などを単体で import できます。
