# nene2-python zuerst installieren

Python-Paritätsserver auf Port **8000** (OpenAPI wie NENE2 PHP).

```bash
git clone https://github.com/hideyukiMORI/nene2-python.git
cd nene2-python
# README: uv / pip — Start auf http://localhost:8000
```

Dokumentation: https://hideyukimori.github.io/nene2-python/

```bash
curl -sS http://localhost:8000/health | jq .
curl -sS http://localhost:8000/examples/notes?limit=1 | jq .
```

```ts
import { createNene2Client } from '@hideyukimori/nene2-client';

const client = createNene2Client({ baseUrl: 'http://localhost:8000' });
await client.health({ strictService: true });
await client.listNotes({ limit: 5 });
```

Verwenden Sie die Pfade unter `/examples/*` (OpenAPI-Parität mit NENE2 PHP). Zu `NENE2_JS_PYTHON_BASE_URL` siehe [Live smoke](live-smoke).
