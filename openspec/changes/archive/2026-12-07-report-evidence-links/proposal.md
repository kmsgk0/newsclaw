# 项目报告证据链接与 PDF 差异配置

## Why

项目报告 [report.md](../../../../report.md) 中的仓库地址、目录、核查脚本、测试文件与结果文档需要提供直接可访问的链接，便于读者从报告逐项跳转到对应源码与记录；同步导出的 [report.pdf](../../../../report.pdf) 需要保持一致的链接映射，并通过 [.gitattributes](../../../../.gitattributes) 明确其二进制差异属性以配合仓库检查。

## What Changes

- 为 [report.md](../../../../report.md) 中的仓库地址、在线地址、成员分工路径、AI 产出清单、七类核查表及测试文件补全可点击链接，并使事务回滚判据与对应测试用例断言一致。
- 同步导出包含完整仓库与外链跳转的 [report.pdf](../../../../report.pdf)。
- 新增 [.gitattributes](../../../../.gitattributes) 声明 `report.pdf -diff`，避免 Git 将 PDF 按文本扫描空白字符。

## Capabilities

### Modified Capabilities

- `contribution-workflow`：保持项目报告中的仓库路径、测试脚本、结果文档与 PDF 导出链接一致且可通过仓库检查。

## Impact

涉及 `report.md`、`report.pdf` 与 `.gitattributes`。
