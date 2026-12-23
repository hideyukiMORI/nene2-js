# NENE2 真实服务器冒烟测试

可选的集成测试会访问真实的 NENE2（或功能对等的）服务器的基础 URL；CI 仅使用 fixture。

## 环境

```bash
cp .env.example .env
export NENE2_JS_API_BASE_URL=http://localhost:8080
# 可选：用于受保护路由的机器密钥与 JWT：
# export NENE2_MACHINE_API_KEY=...
# export NENE2_LOCAL_JWT_SECRET=...
```

## 多后端矩阵

同一客户端，不同的源（ADR 0003）：

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
export NENE2_JS_PYTHON_BASE_URL=http://localhost:8000
# export NENE2_JS_NODE_BASE_URL=http://localhost:3000

npm test -- tests/client/live-smoke-matrix.test.ts
```

未设置 URL 的后端会被自动跳过。

## Field Trial 的 evac 端口

默认端口被占用时使用的备用（“evac”）Compose 配置，通常绑定到端口 **18080**：

```bash
export NENE2_JS_API_BASE_URL=http://localhost:18080
npm run test:ft-marathon   # 设置环境变量后，会包含 live evac 子集
```

## 故障排查

| 症状                     | 可能原因                                         |
| ------------------------ | ------------------------------------------------ |
| 响应体与预期结构不符     | `baseUrl` 指向了错误的服务器                     |
| 错误信息中出现 HTML 提示 | 该端口上运行的是反向代理或 SPA                   |
| `getProtected` 返回 401  | Bearer 令牌缺失或无效，或服务器上的 JWT 密钥错误 |
