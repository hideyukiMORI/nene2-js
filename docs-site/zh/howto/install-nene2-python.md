# 先安装 nene2-python

nene2-python 是与 NENE2 功能对等的 Python 版服务器，默认端口为 **8000**（与 NENE2 PHP 版使用同一份 OpenAPI 契约）。

```bash
git clone https://github.com/hideyukiMORI/nene2-python.git
cd nene2-python
# 按 README 启动（uv / pip）— http://localhost:8000
```

文档：https://hideyukimori.github.io/nene2-python/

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

请使用 `/examples/*` 路径（与 NENE2 PHP 版的 OpenAPI 契约一致）。进行多后端验证时，`NENE2_JS_PYTHON_BASE_URL` 的用法请参阅 [NENE2 实时冒烟测试](live-smoke)。
