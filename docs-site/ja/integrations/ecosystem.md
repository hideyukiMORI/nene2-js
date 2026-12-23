# エコシステム

```text
  [NENE2 PHP]  ──OpenAPI──►  openapi.yaml
        ▲                         │
        │ HTTP                    ▼
  [Your TS app]  ◄──uses──  [@hideyukimori/nene2-client]
        │
        └── optional ──► [nene-mcp] (stdio, PHP)
```

## ドキュメントサイト

| プロジェクト | ドキュメント                                 |
| ------------ | -------------------------------------------- |
| NENE2 (PHP)  | https://hideyukimori.github.io/NENE2/        |
| nene2-python | https://hideyukimori.github.io/nene2-python/ |
| **nene2-js** | このサイト                                   |

## リポジトリ

- [nene2-js](https://github.com/hideyukiMORI/nene2-js) — TypeScript クライアント（このサイトのプロジェクト）
- [NENE2](https://github.com/hideyukiMORI/NENE2) — 契約の正本 + PHP ランタイム
- [nene-mcp](https://github.com/hideyukiMORI/nene-mcp) — MCP stdio サーバー
- [nene2-python](https://github.com/hideyukiMORI/nene2-python) — NENE2 と同等の Python 移植版
- [nene2-node](https://github.com/hideyukiMORI/nene2-node) — Node フレームワーク移植版

## コントリビューター向けドキュメント

Issue ワークフロー・ADR・Field Trial 報告は Git リポジトリの `docs/` にあります（すべてのページがこのサイトに掲載されているわけではありません）。
