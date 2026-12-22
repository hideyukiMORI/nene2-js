# nene2-python zuerst installieren

nene2-python ist der Paritätsserver und läuft auf Port **8000**. Klonen Sie das Repository:

```bash
git clone https://github.com/hideyukiMORI/nene2-python.git
```

Dokumentation: https://hideyukimori.github.io/nene2-python/

```ts
createNene2Client({ baseUrl: 'http://localhost:8000' });
// Pfade unter /examples/notes verwenden (OpenAPI-Parität mit NENE2 PHP)
await client.health({ strictService: true });
```

Wie Sie `NENE2_JS_PYTHON_BASE_URL` verwenden, erfahren Sie unter [Live-Smoke-Tests gegen NENE2](live-smoke).
