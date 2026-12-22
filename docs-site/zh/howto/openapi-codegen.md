# OpenAPI 同步与 codegen

贡献者在本仓库中固定 NENE2 的 OpenAPI 文档，并重新生成 TypeScript **类型**与**运行时类型守卫（guard）**。

## 目录布局

```text
../NENE2/docs/openapi/openapi.yaml   # 契约源
../nene2-js/contracts/openapi.yaml   # CI 用固定副本
```

## 命令

```bash
npm run contracts:sync      # 更新 pin + contracts/openapi.yaml
npm run codegen             # src/generated/openapi.ts（类型）
npm run codegen:check       # 类型 drift 检查（含于 npm run check）
npm run codegen:guards      # src/generated/guards.ts（校验器）
npm run codegen:guards:check
```

## NENE2 更新工作流

1. NENE2 合并 OpenAPI 变更并打 release tag
2. 在 **nene2-js** 创建一个 Issue 来跟踪同步工作
3. 依次运行 `contracts:sync` → `codegen` → `codegen:guards` → `npm run check`
4. 若公开的客户端 API 发生变化，则在该 PR 中更新类型与类型守卫

codegen 分别生成 **类型**（`codegen`，ADR 0006）与**类型守卫**（`codegen:guards`，ADR 0007）。`createNene2Client` 与 `src/problem/guards.ts` 仍由人工维护。

## Pin 文件

`contracts/nene2-openapi-pin.json` 记录 git ref、OpenAPI info version 与 YAML 文件的 SHA-256 哈希值。`syncedFrom` 必须始终是指向同级仓库的相对路径，不能是本机的绝对路径。
