# Smoke test en direct

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
npm test -- tests/client/live-smoke-matrix.test.ts
```

Ces tests d'intégration facultatifs interrogent un vrai serveur NENE2 (ou un serveur de parité). La CI utilise uniquement des fixtures. Pour tester aussi nene2-python, définissez `NENE2_JS_PYTHON_BASE_URL` (par exemple `http://localhost:8000`). Les backends dont l'URL n'est pas définie sont automatiquement ignorés.
