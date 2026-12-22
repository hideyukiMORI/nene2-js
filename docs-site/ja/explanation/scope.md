# スコープとミッション

**nene2-js** は NENE2 JSON API を TypeScript で快適・型安全に使うためのクライアントです。もう一つのフレームワークランタイムを目指すものではありません。

## スコープ内

HTTP クライアント、OpenAPI との整合、Problem Details、npm パッケージ `@hideyukimori/nene2-client`。

## スコープ外

PHP ランタイム（NENE2）、stdio MCP サーバ（nene-mcp）、Node フレームワーク移植版（nene2-node）、SDK からの DB 直接アクセス（禁止。API 境界のみ）。

詳細: [GitHub docs/scope.md](https://github.com/hideyukiMORI/nene2-js/blob/main/docs/scope.md)

## バージョニング

npm の安定版リリース: **`@hideyukimori/nene2-client@1.0.0`**。クライアントの公開 API は semver に従います。[CHANGELOG](https://github.com/hideyukiMORI/nene2-js/blob/main/CHANGELOG.md) と [GitHub Releases](https://github.com/hideyukiMORI/nene2-js/releases) を参照してください。
