# スコープとミッション

**nene2-js** は NENE2 JSON API を TypeScript で快適・型安全に使うためのクライアントです。もう一つのフレームワークランタイムを目指すものではありません。

## 対象

| 領域              | 例                                                |
| ----------------- | ------------------------------------------------- |
| HTTP クライアント | `createNene2Client`、認証ヘッダー、`fetch` の注入 |
| OpenAPI との整合  | 契約のピン留め、codegen、drift チェック           |
| Problem Details   | RFC 9457 のパース + バリデーション用ヘルパー      |
| npm パッケージ    | `@hideyukimori/nene2-client`                      |

## 対象外

| 領域                       | 担当                                                     |
| -------------------------- | -------------------------------------------------------- |
| PHP HTTP ランタイム        | [NENE2](https://github.com/hideyukiMORI/NENE2)           |
| stdio MCP サーバー         | [nene-mcp](https://github.com/hideyukiMORI/nene-mcp)     |
| Node フレームワーク移植版  | [nene2-node](https://github.com/hideyukiMORI/nene2-node) |
| SDK からの DB 直接アクセス | 禁止 — API 境界のみ                                      |

完全な対応表: リポジトリの [docs/scope.md](https://github.com/hideyukiMORI/nene2-js/blob/main/docs/scope.md)

## バージョニング

npm の安定版リリース系列: **`@hideyukimori/nene2-client` 1.x**。クライアントの公開 API は semver に従います。[CHANGELOG](https://github.com/hideyukiMORI/nene2-js/blob/main/CHANGELOG.md) と [GitHub Releases](https://github.com/hideyukiMORI/nene2-js/releases) を参照してください。
