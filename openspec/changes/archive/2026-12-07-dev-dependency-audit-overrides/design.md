# 设计

通过 [package.json](../../../../package.json) 的 `overrides` 字段定向覆盖 `cross-spawn`（`7.1.2`）与 `minimatch`（`11.0.10`），仅替换这两个存在高危或严重漏洞的传递开发依赖，不升级 `@fission-ai/openspec`（保持 `1.14.3`）、`eslint`、`typescript-eslint` 或任何生产运行依赖。更新 [package-lock.json](../../../../package-lock.json) 后通过 `npm audit --audit-level=high`、`npm run lint`、`npm run typecheck` 与 `npm run check:specs` 验证兼容性。
