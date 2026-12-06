# 设计

[report.md](../../../../report.md) 保持六节与三列七类核查表结构，将头部地址、分工目录与报告、AI 产出目录与记录、七类核查表的代表性脚本与结果文档，以及审核与高风险三查中的测试用例统一写为可点击链接；事务回滚判据直接对应 `tests/runtime/tasks.test.ts` 的结果行回滚与任务状态断言。

[report.pdf](../../../../report.pdf) 由 `report.md` 同步导出，仓库内文件链接映射为 GitHub `main` 分支的 `blob` 地址，目录链接映射为 `tree` 地址，保留完整外部链接与中文锚点编码。[.gitattributes](../../../../.gitattributes) 配置 `report.pdf -diff`，使 `git diff --check` 不按文本检查 PDF 内容。
