# NENE2 への live smoke

実 API 向けの統合テストは任意です。CI では fixture のみを使います。

## 環境変数

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
export NENE2_JS_PYTHON_BASE_URL=http://localhost:8000
```

マルチバックエンド（ADR 0003）:

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
export NENE2_JS_PYTHON_BASE_URL=http://localhost:8000
npm test -- tests/client/live-smoke-matrix.test.ts
```

## トラブルシュート

| 症状                  | 原因の例                                               |
| --------------------- | ------------------------------------------------------ |
| ボディ形状不一致      | `baseUrl` が NENE2 以外                                |
| HTML ヒント付きエラー | そのポートのリバースプロキシや SPA                     |
| getProtected が 401   | サーバ側の bearer / JWT シークレットが未設定または不正 |
