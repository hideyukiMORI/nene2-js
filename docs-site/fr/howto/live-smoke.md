# Smoke test en direct

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
npm test -- tests/client/live-smoke-matrix.test.ts
```

La CI utilise uniquement des fixtures. Les backends dont l'URL n'est pas définie sont ignorés.
