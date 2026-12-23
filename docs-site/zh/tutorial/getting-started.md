# 入门

安装已发布的客户端并调用运行中的 NENE2 JSON API。

## 安装

在**你的应用项目根目录**（Vite/React 前端、Node 脚本等）下执行：

```bash
npm install @hideyukimori/nene2-client@^1.0.0
```

无需克隆 `nene2-js`，也无需将其放在 NENE2 旁边。请将 `baseUrl` 指向正在运行的 NENE2（或 nene2-python）API。

需要 **Node 22+**（原生 `fetch`）或现代浏览器。该包自带 TypeScript 类型声明（`.d.ts`）。

## 最小示例

```ts
import { createNene2Client, Nene2ClientError } from '@hideyukimori/nene2-client';

const client = createNene2Client({
  baseUrl: 'http://localhost:8080',
});

const { health, ping } = await client.smoke();
console.log(health.status, ping.message);
```

## 认证（可选）

```ts
const client = createNene2Client({
  baseUrl: process.env.NENE2_JS_API_BASE_URL!,
  apiKey: process.env.NENE2_MACHINE_API_KEY,
  bearer: process.env.NENE2_BEARER_TOKEN,
});

const protectedRoute = await client.getProtected();
```

切勿提交 API 密钥或 JWT 密钥。请在应用中使用环境变量；参见[配置](/zh/reference/configuration)。

## 确认 API 来源

端口 `8080` 上的服务器不一定是 NENE2。运行真实服务器冒烟测试之前，请先确认 health 响应的结构：

```bash
curl -sS http://localhost:8080/health | jq .
# 期望: { "status": "ok", "service": "NENE2" }
```

意外的响应（HTML，或来自其他框架的 JSON）会触发明确的客户端错误；如果响应是 HTML，错误消息中还会包含提示。

若 `service` 不是 `NENE2`，可能是其他进程占用了该端口。请启用严格的服务检查来拒绝它：

```ts
await client.health({ strictService: true });
```

## 降级的健康状态

当健康检查失败时，`/health` 返回 **503**，并带有 `status: "degraded"`：

```ts
const health = await client.health({ allowDegraded: true });
```

不设置该选项时，503 响应会像其他非成功状态码一样抛出 `Nene2ClientError`。

## 下一步

- [NENE2 真实服务器冒烟测试](/zh/howto/live-smoke)
- [OpenAPI 同步与 codegen](/zh/howto/openapi-codegen)
- [客户端 API](/zh/reference/client-api)
