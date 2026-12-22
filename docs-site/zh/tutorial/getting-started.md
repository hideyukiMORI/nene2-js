# 入门

安装已发布的客户端并调用运行中的 NENE2 JSON API。

## 安装

在**你的应用项目根目录**（Vite/React 前端、Node 脚本等）下执行：

```bash
npm install @hideyukimori/nene2-client@^1.0.0
```

无需克隆 `nene2-js`，也无需将其放在 NENE2 旁边。请将 `baseUrl` 指向正在运行的 NENE2（或 nene2-python）API。

需要 **Node 22+**（原生 `fetch`）或现代浏览器。

## 最小示例

```ts
import { createNene2Client } from '@hideyukimori/nene2-client';

const client = createNene2Client({ baseUrl: 'http://localhost:8080' });
const { health, ping } = await client.smoke();
```

## 确认 API 来源

```bash
curl -sS http://localhost:8080/health | jq .
# 期望: { "status": "ok", "service": "NENE2" }
```

若 `service` 不是 `NENE2`，可能是其他进程占用了该端口。请启用严格的服务检查来拒绝它：

```ts
await client.health({ strictService: true });
```

## 降级 health

```ts
const health = await client.health({ allowDegraded: true });
```

切勿将 API 密钥或 JWT 密钥提交到仓库，请在应用中使用环境变量。

## 下一步

- [NENE2 实时冒烟测试](/zh/howto/live-smoke)
- [OpenAPI 同步与 codegen](/zh/howto/openapi-codegen)
- [客户端 API](/zh/reference/client-api)
