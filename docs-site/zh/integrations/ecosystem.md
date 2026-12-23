# 生态系统地图

```text
  [NENE2 PHP]  ──OpenAPI──►  openapi.yaml
        ▲                         │
        │ HTTP                    ▼
  [Your TS app]  ◄──uses──  [@hideyukimori/nene2-client]
        │
        └── optional ──► [nene-mcp] (stdio, PHP)
```

## 文档站点

| 项目         | 文档                                         |
| ------------ | -------------------------------------------- |
| NENE2 (PHP)  | https://hideyukimori.github.io/NENE2/        |
| nene2-python | https://hideyukimori.github.io/nene2-python/ |
| **nene2-js** | 本站                                         |

## 仓库

- [nene2-js](https://github.com/hideyukiMORI/nene2-js)——TypeScript 客户端（当前项目）
- [NENE2](https://github.com/hideyukiMORI/NENE2)——契约源 + PHP 运行时
- [nene-mcp](https://github.com/hideyukiMORI/nene-mcp)——MCP stdio 服务器
- [nene2-python](https://github.com/hideyukiMORI/nene2-python)——功能对等的 Python 移植版
- [nene2-node](https://github.com/hideyukiMORI/nene2-node)——Node 框架移植版

## 贡献者文档

Issue 工作流、ADR 和 Field Trial 报告位于 Git 仓库的 `docs/` 目录下（并非所有页面都会同步到本站）。
