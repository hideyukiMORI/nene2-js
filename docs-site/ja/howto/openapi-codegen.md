# OpenAPI 同期と codegen

コントリビューターは NENE2 の OpenAPI ドキュメントをこのリポジトリにピン留めし、TypeScript の**型**と**スキーマガード**を再生成します。

## ディレクトリ構成

```text
../NENE2/docs/openapi/openapi.yaml   # 契約のソース
../nene2-js/contracts/openapi.yaml   # CI 用ピン留めコピー
```

## コマンド

```bash
npm run contracts:sync      # ピン + contracts/openapi.yaml を更新
npm run codegen             # src/generated/openapi.ts（型）
npm run codegen:check       # 型 drift ゲート（npm run check に含む）
npm run codegen:guards      # src/generated/guards.ts（validators）
npm run codegen:guards:check
```

## NENE2 更新時のワークフロー

1. NENE2 で OpenAPI 変更をマージし、リリースタグを付ける
2. **nene2-js** で同期を追跡する Issue を起票
3. `contracts:sync` → `codegen` → `codegen:guards` → `npm run check`
4. クライアントの公開 API が変わった場合は、PR で型とガードを更新

Codegen は**型**（`codegen`、ADR 0006）と**ガード**（`codegen:guards`、ADR 0007）の 2 種類を生成します。`createNene2Client` と `src/problem/guards.ts` は手作業で保守します。

## ピンファイル

`contracts/nene2-openapi-pin.json` に git ref・OpenAPI info version・YAML の SHA-256 を記録します。`syncedFrom` には兄弟リポジトリへの相対パスを指定してください（手元のマシンの絶対パスは不可）。
