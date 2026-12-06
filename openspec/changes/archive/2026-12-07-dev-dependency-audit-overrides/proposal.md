# 修复开发传递依赖的高危与严重审计告警

## Why

[package-lock.json](../../../../package-lock.json) 中开发依赖引入的传递子依赖 `cross-spawn`（7.0.6）与 `minimatch`（10.2.6、11.0.5）命中 npm 审计的高危与严重告警，导致 `npm audit --audit-level=high` 与安全门禁失败。需要以最小范围锁定这两个传递依赖的补丁版本，同时保持现有直接依赖与 OpenSpec 1.14.3 版本不变。

## What Changes

- 在 [package.json](../../../../package.json) 新增 `overrides`，将 `cross-spawn` 固定为 `7.1.2`，将 `minimatch` 固定为 `11.0.10`。
- 同步刷新 [package-lock.json](../../../../package-lock.json)，使 `npm audit --audit-level=high` 零高危与零严重通过，并验证代码检查、类型检查与规约校验正常。

## Capabilities

### Modified Capabilities

- `contribution-workflow`：确保锁文件全部依赖（含开发依赖）满足 `FLOW-10` 无高危与严重漏洞的要求。

## Impact

涉及 `package.json` 与 `package-lock.json`。
