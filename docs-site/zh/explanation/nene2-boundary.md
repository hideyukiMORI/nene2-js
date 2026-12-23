# 与 NENE2 的关系

## 职责

| 仓库             | 职责                                |
| ---------------- | ----------------------------------- |
| **NENE2**        | PHP 运行时、OpenAPI 编写、MCP 目录  |
| **nene2-js**     | 面向使用方的 TypeScript SDK         |
| **nene2-python** | 功能对等的 Python 移植版            |
| **nene-mcp**     | PHP stdio MCP（与本客户端相互独立） |

## 契约流程

1. NENE2 修改 `docs/openapi/openapi.yaml`。
2. nene2-js 同步 `contracts/openapi.yaml` 并重新生成类型。
3. 各应用在准备就绪后升级 `@hideyukimori/nene2-client`。

客户端与服务器不一致时，**以 OpenAPI 为准**：如果服务器符合契约，则修正客户端；如果服务器偏离契约，则先在 NENE2 中修正服务器或契约。

## 不应复制到本仓库的内容

- PHP `src/`、数据库迁移，或 PHP 应用的 Compose 配置
- MCP stdio 服务器实现
- 应用的领域逻辑

另见[生态系统地图](/zh/integrations/ecosystem)。
