# NENE2 への live smoke

任意で実行する統合テストは、実際の NENE2（または同等のサーバー）のベース URL にアクセスします。CI では fixture のみを使います。

## 環境変数

```bash
cp .env.example .env
export NENE2_JS_API_BASE_URL=http://localhost:8080
# optional machine + JWT for protected routes:
# export NENE2_MACHINE_API_KEY=...
# export NENE2_LOCAL_JWT_SECRET=...
```

## マルチバックエンドのマトリクス

同じクライアントで、異なるオリジンを検証します（ADR 0003）:

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
export NENE2_JS_PYTHON_BASE_URL=http://localhost:8000
# export NENE2_JS_NODE_BASE_URL=http://localhost:3000

npm test -- tests/client/live-smoke-matrix.test.ts
```

URL が設定されていないバックエンドは自動的にスキップされます。

## Field Trial の evac ポート

evac は、デフォルトのポートが使用中のときに使う退避用の Compose 構成で、多くの場合ポート **18080** を使います:

```bash
export NENE2_JS_API_BASE_URL=http://localhost:18080
npm run test:ft-marathon   # includes live evac subset when env is set
```

## トラブルシューティング

| 症状                                     | 原因の例                                                                     |
| ---------------------------------------- | ---------------------------------------------------------------------------- |
| レスポンスボディが想定した形と一致しない | `baseUrl` が別のサーバーを指している                                         |
| エラーに HTML に関するヒントが出る       | そのポートでリバースプロキシや SPA が動いている                              |
| `getProtected` が 401                    | Bearer トークンがないか無効、またはサーバー側の JWT シークレットが誤っている |
