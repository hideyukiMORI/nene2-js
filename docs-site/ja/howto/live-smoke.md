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

| 症状                                     | 原因の例                                                                   |
| ---------------------------------------- | -------------------------------------------------------------------------- |
| レスポンスボディが想定した形と一致しない | `baseUrl` が別のサーバを指している                                         |
| エラーに HTML に関するヒントが出る       | そのポートでリバースプロキシや SPA が動いている                            |
| getProtected が 401                      | bearer トークンがないか無効、またはサーバ側の JWT シークレットが誤っている |
