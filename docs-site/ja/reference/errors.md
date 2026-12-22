# エラーとバリデーション

## Nene2ClientError

| プロパティ  | 説明                                                                    |
| ----------- | ----------------------------------------------------------------------- |
| `status`    | HTTP ステータス（`0` = ネットワークエラー / 中断 / タイムアウト）       |
| `url`       | リクエスト URL                                                          |
| `problem`   | パース済み Problem Details（レスポンスボディが Problem Details の場合） |
| `rateLimit` | `Retry-After` / `X-RateLimit-*`（ヘッダがある場合）                     |

`isNene2ClientError(error)` は型ガードです。DNS エラーや接続エラーも含め、クライアントで起きる **すべて** の失敗の判定に使います。

### レートリミット時のバックオフ（429）

サーバがレートリミットのヘッダを送信した場合、その値は `error.rateLimit` に入ります:

```ts
catch (error) {
  if (isNene2ClientError(error) && error.status === 429 && error.rateLimit?.retryAfterSeconds) {
    await sleep(error.rateLimit.retryAfterSeconds * 1000);
  }
}
```

独自の `fetch` ラッパー向けに、`parseRateLimitHeaders(headers)` もエクスポートしています。

## ヘルパー

| エクスポート                           | 用途                                           |
| -------------------------------------- | ---------------------------------------------- |
| `validationErrorsFromClientError`      | クライアントのエラーから `errors[]` を取り出す |
| `validationErrorsByField`              | フィールド → 最初のメッセージのマップにする    |
| `isNene2ValidationFailedProblem`       | Problem Details をバリデーション失敗に絞り込む |
| `NENE2_PROBLEM_TYPE_VALIDATION_FAILED` | バリデーション失敗を表す type URI の定数       |

## Problem Details の単体利用

`parseProblemDetails`、`isProblemDetails`、`isValidationProblemDetails`、`problemDetailsExtensions` などは、クライアントなしでも使えます。

利用側アプリのミドルウェアや独自の `fetch` ラッパーで役立ちます。
