# 范围与使命

**nene2-js** 让 NENE2 JSON API 在 TypeScript 中用起来顺手且类型安全，而不会成为第二套框架运行时。

## 范围内

| 领域            | 示例                                          |
| --------------- | --------------------------------------------- |
| HTTP 客户端     | `createNene2Client`、认证请求头、`fetch` 注入 |
| OpenAPI 对齐    | 固定的契约、codegen、drift 检查               |
| Problem Details | RFC 9457 解析与校验辅助函数                   |
| npm 包          | `@hideyukimori/nene2-client`                  |

## 范围外

| 领域                  | 负责方                                                   |
| --------------------- | -------------------------------------------------------- |
| PHP HTTP 运行时       | [NENE2](https://github.com/hideyukiMORI/NENE2)           |
| stdio MCP 服务器      | [nene-mcp](https://github.com/hideyukiMORI/nene-mcp)     |
| Node 框架移植版       | [nene2-node](https://github.com/hideyukiMORI/nene2-node) |
| 从 SDK 直接访问数据库 | 禁止 — 仅限 API 边界                                     |

完整矩阵：见仓库中的 [docs/scope.md](https://github.com/hideyukiMORI/nene2-js/blob/main/docs/scope.md)。

## 版本管理

npm 稳定版：**`@hideyukimori/nene2-client@1.0.0`**。公开的客户端 API 遵循 Semver；参见 [CHANGELOG](https://github.com/hideyukiMORI/nene2-js/blob/main/CHANGELOG.md) 和 [GitHub Releases](https://github.com/hideyukiMORI/nene2-js/releases)。
