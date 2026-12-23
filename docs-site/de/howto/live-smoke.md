# Live-Smoke-Tests gegen NENE2

Optionale Integrationstests greifen auf die Basis-URL eines echten NENE2-Servers (oder Paritätsservers) zu. Die CI verwendet nur Fixtures.

## Umgebung

```bash
cp .env.example .env
export NENE2_JS_API_BASE_URL=http://localhost:8080
# optional: Maschinen-API-Schlüssel + JWT für geschützte Routen:
# export NENE2_MACHINE_API_KEY=...
# export NENE2_LOCAL_JWT_SECRET=...
```

## Matrix für mehrere Backends

Derselbe Client, verschiedene Origins (ADR 0003):

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
export NENE2_JS_PYTHON_BASE_URL=http://localhost:8000
# export NENE2_JS_NODE_BASE_URL=http://localhost:3000

npm test -- tests/client/live-smoke-matrix.test.ts
```

Backends, deren URL nicht gesetzt ist, werden automatisch übersprungen.

## Ausweichports für Field Trials

Das Ausweich-Setup („evac“) für Compose, das bei belegtem Standardport verwendet wird, bindet häufig an Port **18080**:

```bash
export NENE2_JS_API_BASE_URL=http://localhost:18080
npm run test:ft-marathon   # enthält die Live-evac-Teilmenge, wenn die env gesetzt ist
```

## Fehlerbehebung

| Symptom                                       | Wahrscheinliche Ursache                                                        |
| --------------------------------------------- | ------------------------------------------------------------------------------ |
| Body entspricht nicht der erwarteten Struktur | Falscher Server unter `baseUrl`                                                |
| HTML-Hinweis in der Fehlermeldung             | Reverse Proxy oder SPA auf diesem Port                                         |
| 401 bei `getProtected`                        | Fehlendes oder ungültiges Bearer-Token oder falsches JWT-Secret auf dem Server |
