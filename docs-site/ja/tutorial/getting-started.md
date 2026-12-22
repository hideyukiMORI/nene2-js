# はじめに

公開 npm パッケージを入れて、動作中の NENE2 JSON API を呼び出します。

::: tip サーバがまだ無い場合
先に [NENE2 (PHP) の起動](../howto/install-nene2)、[nene2-python の起動](../howto/install-nene2-python)、[知識ゼロからの全体像](blank-slate-journey) のいずれかを読んでください。
:::

## インストール

**利用側アプリ**（Vite/React フロントエンド、Node スクリプトなど）のプロジェクトルートで:

```bash
npm install @hideyukimori/nene2-client@^1.0.0
```

`nene2-js` を clone したり、NENE2 の隣に配置したりする必要はありません。`baseUrl` には動作中の NENE2（または nene2-python）の API を指定してください。

**Node 22+**（ネイティブ `fetch`）またはモダンブラウザが必要です。

## 最小例

```ts
import { createNene2Client, Nene2ClientError } from '@hideyukimori/nene2-client';

const client = createNene2Client({
  baseUrl: 'http://localhost:8080',
});

const { health, ping } = await client.smoke();
console.log(health.status, ping.message);
```

## 認証（任意）

```ts
const client = createNene2Client({
  baseUrl: process.env.NENE2_JS_API_BASE_URL!,
  apiKey: process.env.NENE2_MACHINE_API_KEY,
  bearer: process.env.NENE2_BEARER_TOKEN,
});
```

API キーや JWT シークレットはコミットしないでください。アプリでは環境変数を使用してください。詳しくは [設定](/ja/reference/configuration) を参照してください。

## API 起点の確認

```bash
curl -sS http://localhost:8080/health | jq .
# 期待: { "status": "ok", "service": "NENE2" }
```

`service` が `NENE2` でない場合、別のプロセスが 8080 を使用している可能性があります。厳格なサービスチェックを使うと、このような応答を拒否できます:

```ts
await client.health({ strictService: true });
```

## degraded health

```ts
const health = await client.health({ allowDegraded: true });
```

## 次のステップ

- [live smoke](/ja/howto/live-smoke)
- [OpenAPI 同期と codegen](/ja/howto/openapi-codegen)
- [API リファレンス](/ja/reference/client-api)
