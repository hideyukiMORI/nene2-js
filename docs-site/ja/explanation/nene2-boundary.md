# NENE2 との関係

## 役割

| リポジトリ       | 役割                                         |
| ---------------- | -------------------------------------------- |
| **NENE2**        | PHP ランタイム、OpenAPI の作成、MCP カタログ |
| **nene2-js**     | TypeScript コンシューマー SDK                  |
| **nene2-python** | NENE2 と同等の Python 移植版                 |
| **nene-mcp**     | PHP 製の stdio MCP（このクライアントとは別） |

## 契約の流れ

1. NENE2 が `docs/openapi/openapi.yaml` を変更する。
2. nene2-js が `contracts/openapi.yaml` を同期し、型を再生成する。
3. アプリは準備ができた時点で `@hideyukimori/nene2-client` をアップグレードする。

クライアントとサーバーが食い違う場合は **OpenAPI を優先します** — サーバーが契約に合っていればクライアントを修正し、サーバーが契約と食い違っていれば、先に NENE2 側のサーバーか契約を修正します。

## ここにコピーしないもの

- PHP の `src/`、マイグレーション、PHP アプリ用の Compose 構成
- MCP stdio サーバーの実装
- アプリケーションのドメインロジック

[エコシステム](/ja/integrations/ecosystem) も参照してください。
