# 製品へのフリートトランスポート導入

> **v1.1.0** で追加（[#102](https://github.com/hideyukiMORI/nene2-js/issues/102)）。このページは当面、英語版と日本語版のみです。他の言語版は後日追加します。

目的: 手書きの `frontend/src/**/client.ts` を、**呼び出し元を変更せずに** `createNene2Transport` へ置き換えます。製品の既存の `apiClient` インターフェースは **thin adapter** として維持し、導入 PR の差分を最小限に保ちます。

## thin adapter パターン

```ts
// frontend/src/shared/api/client.ts — 移行後
import { createNene2Transport, createSessionTokenStore } from '@hideyukimori/nene2-client';

export const tokenStore = createSessionTokenStore({ key: 'nene_myproduct_token' });

const transport = createNene2Transport({
  baseUrl: '', // または製品の apiBasePath / env.apiBaseUrl
  tokenStore,
  onUnauthorized: () => {
    /* アプリ側副作用: その場ログイン・失効通知など */
  },
  onForbidden: () => {
    /* アプリ側副作用: /forbidden へのリダイレクトなど */
  },
});

// 既存の製品表面をそのまま維持:
export const apiClient = {
  get: <T>(path: string) => transport.get<T>(path),
  post: <T>(path: string, body?: unknown) => transport.post<T>(path, body),
  put: <T>(path: string, body?: unknown) => transport.put<T>(path, body),
  patch: <T>(path: string, body?: unknown) => transport.patch<T>(path, body),
  delete: <T = void>(path: string) => transport.delete<T>(path),
  getBlob: (path: string) => transport.getBlob(path),
  upload: <T>(path: string, form: FormData) => transport.upload<T>(path, form),
} as const;
```

これらすべてのメソッドについて、パッケージは次の点を保証します（`tests/transport/` のユニットテストで検証しています）:

- すべての HTTP メソッドと、すべての種類のリクエスト（JSON / blob / multipart / CSV / bytes）で `Authorization` **と** `X-Authorization` ミラーを送信 — 個々のリクエストでミラーを外すことはできない。
- token は `sessionStorage` のみ（非ブラウザは in-memory フォールバック）。認証済みリクエストが 401 を返したときと、ログアウト時（`clearToken`）に消去。
- token が URL に載ることはない。
- エラーは RFC 9457 Problem Details として解釈され、`Nene2ClientError` に変換される。生の HTML がそのまま表に出ることはない。

## 写像表（参照 4 製品の実物から）

### nene-vault（`frontend/src/shared/api/client.ts`）

| 既存の API                                           | トランスポート呼び出し                                            | 備考                                                   |
| ---------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------ |
| `apiClient.get(p, signal)`                           | `transport.get(p, { signal })`                                    |                                                        |
| `apiClient.post/patch`                               | `transport.post/patch(p, body)`                                   |                                                        |
| `apiClient.delete`                                   | `transport.delete(p)`                                             |                                                        |
| `apiClient.upload`                                   | `transport.upload(p, formData)`                                   | boundary の扱いも同一（`Content-Type` 手動設定なし）   |
| `apiClient.postBlob`                                 | `transport.postBlob(p, body)`                                     | `BlobDownload { blob, filename }` の形も一致           |
| `apiClient.getBlob`                                  | `(await transport.getBlob(p, { signal })).blob`                   |                                                        |
| `credentials: 'include'`                             | `createNene2Transport({ credentials: 'include' })`                |                                                        |
| 401 → `authStore.clearSession()`・403 → `/forbidden` | `authStore` を `TokenStore` に適合させるアダプター＋`onForbidden` | Vault はセッションオブジェクトを保持したまま適合できる |

Vault はセッション**オブジェクト**を保存しているため、`{ getToken: () => authStore.getToken(), clearToken: () => authStore.clearSession() }` で適合させます。

### nene-clear（`frontend/src/api/client.ts`）

| 既存の API                                                      | トランスポート呼び出し                                 | 備考                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------- |
| `api.get/post/put/delete`                                       | `transport.get/post/put/delete`                        |                                                                         |
| `apiFetch(path, init)`（multipart/バイナリ用の回避手段）        | `transport.upload` / `transport.getBlob`               | 回避手段は不要になる — ミラーはトランスポートが常に付与                 |
| `storeToken/clearToken`（`sessionStorage`・`nene_clear_token`） | `createSessionTokenStore({ key: 'nene_clear_token' })` | 同じ key・同じ保存先 — デプロイで再ログイン不要                         |
| `subscribeAuthChange`                                           | `tokenStore.subscribe`                                 |                                                                         |
| 401（ログイン以外）→ `clearToken()`                             | 内蔵（token 付きリクエストのみ）                       | ログイン時の 401 は認証情報の誤りなので token を消去しない — これも内蔵 |
| JWT デコード補助（`isAuthenticated`・`getUserRole`）            | アプリ側に残す                                         | トランスポートのスコープ外                                              |

### nene-deal（`frontend/src/shared/auth/auth-headers.ts` ＋ api client）

| 既存の API                                   | トランスポート呼び出し                                                                          | 備考 |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------- | ---- |
| `buildAuthHeaders()`（#83 チョークポイント） | トランスポートに内蔵（同じ設計をパッケージ化）                                                  |      |
| `X-Organization-Slug` / `X-NENE2-API-Key`    | `createNene2Transport({ headers: { 'X-Organization-Slug': env.orgSlug }, apiKey: env.apiKey })` |      |
| JSON クライアント＋CSV ダウンロード          | `transport.get/post/…` ＋ `transport.getBlob`                                                   |      |

### nene-invoice（`frontend/src/shared/api/client.ts`）

| 既存の API                                            | トランスポート呼び出し                                    | 備考                                                 |
| ----------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| `apiClient.get/post/put/patch/delete`                 | `transport.get/post/put/patch/delete`                     |                                                      |
| `apiClient.postCsv`                                   | `transport.postCsv(p, csv, { alsoOkStatuses: [422] })`    | 200/422 のどちらも取込レポートで resolve             |
| `apiClient.postBytes`                                 | `transport.postBytes(p, blob, { alsoOkStatuses: [422] })` | 生のバイト列を加工せずに送信（Shift_JIS の銀行 CSV） |
| `apiClient.getBlob`                                   | `(await transport.getBlob(p)).blob`                       |                                                      |
| `apiUrl()` のインストール先プレフィックス（ADR 0015） | `createNene2Transport({ baseUrl: apiBasePath })`          |                                                      |
| in-memory token ＋サイレントリフレッシュ（ADR 0014）  | **アプリ側に残る**                                        | 下記の既知の制約を参照                               |

**既知の制約 — invoice のサイレントリフレッシュリトライ:** トランスポートはデフォルトでは、invoice の「401 → `/auth/refresh` → リプレイ」ループ（ADR 0014・cookie＋CSRF）を実装していません。v1.2.0 以降は、invoice がオプトインの `recoverAuth` フックでリフレッシュ呼び出しを渡すと、トランスポートがリクエストを 1 回だけリプレイします。このフックを使わない場合、invoice 側では、adapter でこのループをトランスポート呼び出しの外側に残すか、先にフリート標準の sessionStorage store へ移行するかのどちらかを選びます。これは製品側の判断であり、パッケージが勝手に決めるべきものではありません。

## 独自 token store の適合

```ts
import type { TokenStore } from '@hideyukimori/nene2-client';

const vaultTokenStore: TokenStore = {
  getToken: () => authStore.getToken(),
  clearToken: () => authStore.clearSession(),
};
```

## アプリ側に残るもの

- リダイレクト・その場でのログイン画面の表示・「セッション失効」通知 → `onUnauthorized` / `onForbidden` コールバック。
- ドメインエラーへのマッピング（`Nene2ClientError` → 製品 `AppError` など）→ thin adapter 内。
- UI の表示制御に使う JWT クレームのデコード・リフレッシュトークンフロー・CSRF cookie ペアリング。
- 素の `fetch()` を禁止する ESLint ルール（vault #118/#173・clear #265/#312 のパターン）— 共有設定の配布は、フリートの別の issue で管理している。
