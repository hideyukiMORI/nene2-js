# NENE2 との関係

| リポジトリ | 役割                              |
| ---------- | --------------------------------- |
| NENE2      | PHP ランタイム、OpenAPI authoring |
| nene2-js   | TypeScript コンシューマ SDK       |

契約の正本は NENE2 の `openapi.yaml`。**OpenAPI が勝つ** — サーバが契約に合っていればクライアントを修正し、サーバが契約と食い違っていれば、先に NENE2 側のサーバか契約を直す。

[エコシステム](/ja/integrations/ecosystem) も参照。
