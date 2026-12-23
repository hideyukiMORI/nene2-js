# フリートトランスポート API

> **v1.1.0** で追加（[#102](https://github.com/hideyukiMORI/nene2-js/issues/102)）。このページは当面、英語版と日本語版のみです。他の言語版は後日追加します。

`createNene2Transport(config?)` → `Nene2Transport` — NENE2 系製品のフロントエンドが使う、汎用の認証付き HTTP トランスポートです。各製品が手書きしてきた共通処理（全リクエストへの `X-Authorization` ミラー・sessionStorage token store・RFC 9457 Problem Details エラー・401/403 フック）を、パッケージ側の正しい実装に一本化したものです。

## `X-Authorization` ミラーの理由

一部の共有ホスティングのフロントプロキシ（Tier A・HETEML で実測）は、標準の `Authorization` ヘッダーを PHP に届く前に取り除きます。NENE2 系バックエンドは標準ヘッダー欠落時に `X-Authorization` ミラーへフォールバックします。トランスポートは認証ヘッダーの構築を単一の内部チョークポイントに集約し、**すべての種類のリクエスト**（JSON の各メソッド・blob ダウンロード・multipart アップロード・生の CSV/bytes）が必ずそこを通ります。そのため、個々のリクエストでミラーを外すことはできません。認証ヘッダーは最後に適用されるので、リクエスト単位のヘッダーで上書きすることもできません。

## token store

```ts
import { createSessionTokenStore } from '@hideyukimori/nene2-client';

const tokenStore = createSessionTokenStore({ key: 'nene_myproduct_token' });
tokenStore.setToken(jwt); // ログイン後
tokenStore.getToken(); // string | null
tokenStore.clearToken(); // ログアウト
const unsubscribe = tokenStore.subscribe(() => rerenderAuthGate());
```

- デフォルトの保存先は `sessionStorage`（2026-07-14 にフリート共通で決定。token がブラウザの再起動後に残らないため、XSS の被害範囲を抑えられます）。`localStorage` は使いません。
- 非ブラウザ環境（テスト・SSR）は自動で in-memory にフォールバック。
- ストレージへのアクセスに失敗した場合はフェイルクローズで動作します（読み取りは未ログイン扱い）。
- **token を URL に載せる API は存在しません。**

独自のセッションストアを持つ製品は、`TokenStore` インターフェース（`getToken()` / `clearToken()`）を実装したオブジェクトをそのまま渡せます。

## トランスポート

```ts
import { createNene2Transport } from '@hideyukimori/nene2-client';

const transport = createNene2Transport({
  baseUrl: '', // '' = 同一オリジン相対パス（デフォルト）
  tokenStore,
  onUnauthorized: () => authGate.showLoginInPlace(), // 副作用はアプリ側
  onForbidden: () => router.navigate('/forbidden'),
});
```

### メソッド

| メソッド                           | HTTP                        | 備考                                                                                       |
| ---------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------ |
| `get<T>(path, opts?)`              | `GET` JSON                  |                                                                                            |
| `post<T>(path, body?, opts?)`      | `POST` JSON                 | body 省略可                                                                                |
| `put<T>(path, body?, opts?)`       | `PUT` JSON                  |                                                                                            |
| `patch<T>(path, body?, opts?)`     | `PATCH` JSON                |                                                                                            |
| `delete<T = void>(path, opts?)`    | `DELETE`                    | 204 または空ボディの場合は `undefined` で resolve                                          |
| `getBlob(path, opts?)`             | `GET` バイナリ              | → `{ blob, filename }`（`Content-Disposition` からファイル名）                             |
| `postBlob(path, body?, opts?)`     | `POST` JSON → バイナリ      | リクエストボディでフィルター条件を渡すエクスポートなど                                       |
| `upload<T>(path, formData, opts?)` | `POST` multipart            | `Content-Type` は未設定（ブラウザが boundary を付与）                                      |
| `postCsv<T>(path, csv, opts?)`     | `POST text/csv`（文字列）   | `opts.contentType` で上書き可                                                              |
| `postBytes<T>(path, blob, opts?)`  | `POST text/csv`（生バイト） | バイト列を再デコードしない（Shift_JIS の銀行 CSV でも安全）。`opts.contentType` で上書き可 |

リクエスト単位のオプション: `signal`・`headers`（認証は上書き不可）・`alsoOkStatuses`（例外をスローせずにボディを返す追加ステータス。例: CSV 取込の 422 レポート → `[422]`）。

### 設定

| キー                   | デフォルト       | 備考                                                                      |
| ---------------------- | ---------- | ------------------------------------------------------------------------- |
| `baseUrl`              | `''`       | オリジンまたはインストール先のパスプレフィックス。末尾スラッシュは除去    |
| `tokenStore`           | —          | 認証を使わないトランスポートでは省略                                      |
| `apiKey`               | —          | `X-NENE2-API-Key` として送信                                              |
| `headers`              | `{}`       | 固定ヘッダー（例: `X-Organization-Slug`）                                   |
| `credentials`          | —          | `fetch` へ転送（例: `'include'`）                                         |
| `fetch` / `timeoutMs`  | global / — | `createNene2Client` と同じ意味                                            |
| `onUnauthorized`       | —          | 認証済みリクエストの 401 時（token 消去後）に発火                         |
| `onForbidden`          | —          | すべての 403 で発火                                                       |
| `clearTokenOnStatuses` | `[401]`    | token を消去するステータス。403 でもサインアウトしたい場合は `403` を追加 |

### エラーと 401/403 の意味論

- 非 2xx（`alsoOkStatuses` を除く）は `Nene2ClientError` をスロー — `status`・`url`・パース済み `problem`（RFC 9457）・`rateLimit` 付き。**API エラーが HTML のまま呼び出し元に渡ることはありません** — HTML エラーページは `problem: undefined` になり、ページ本文はメッセージに混入しません。
- **token 付きの 401**（セッション失効）: token store を消去（`clearTokenOnStatuses`）してから `onUnauthorized(context)` を呼びます。副作用（その場でのログイン画面の表示・リダイレクト等）はアプリが決めます。
- **token なしの 401**（例: ログインの認証情報エラー）: 何も消去せず、フックも発火しません — エラーは呼び出し元にスローされるので、ログインフォームで表示できます。
- **403**: `onForbidden(context)` が発火。token はデフォルトでは保持します。
- `context` = `{ status, path, url, tokenAttached, problem }`。

## `createNene2Client` との関係

`createNene2Client` は NENE2 のシステム/サンプルエンドポイント用の型付きクライアントのままです。`createNene2Transport` は製品 API 向けの汎用トランスポートです。エラー型、Problem Details のパース、タイムアウトとネットワークエラーのラップ処理は共通で、v1.1.0 からは両者とも `X-Authorization` ミラーを送ります。

移行ガイド: [製品へのフリートトランスポート導入](../howto/migrate-product-client)。
