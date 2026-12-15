# CR-20261215-01 · Public spec v0.1.0

- 状态：accepted
- 版本：`spec-v0.1.0`
- 日期：2026-12-15
- 发起：agent
- 范围：`workbench` 公共仓库首版基线

## 问题

公开的顶层规范、目录骨架和处理逻辑需要有一个可审计的首版基线，明确：

- 公开什么；
- 不公开什么；
- 如何验证脱敏；
- 版本与后续变更怎么走。

## 决定

将当前公共仓库内容作为 `spec-v0.1.0` 基线：

```text
根目录骨架
system/spec/design.md
system/spec/sanitization.md
system/spec/source-*.md
system/spec/standard-id-policy.md
system/spec/standards-index.md
system/spec/ocr-policy.md
system/spec/page-cache-policy.md
system/spec/retrieval-workflow.md
system/spec/retrieval-error-policy.md
system/spec/web-research.md
system/spec/changes/
tools/README.md
```

公开边界：

- 只发布公共规范、接口/处理逻辑、目录骨架；
- 不发布真实数据、原始文件、页图、源代码、可执行脚本、私有 profile 或指针；
- 真实数据由本地标准目录使用，不随仓库发布。

## 验证

- 对 HEAD 和所有可达提交执行脱敏扫描：0 个私有词/路径/真实源 ID 命中；
- 独立只读审计：无 Critical/High/Medium 发布阻断项；
- 公开历史：单一干净提交树；reflog/不可达对象已清理；
- 当前工作区干净，无可执行代码/机器可读 schema/模板文件。

## 兼容性

- 首版公共基线；
- 后续 schema 加字段为 minor，删除/改变含义为 major；
- 任何标注 `spec-vX.Y.Z` 的发布都需要 accepted 变更记录。

## 后续

- 后续规范更新走 `system/spec/changes/`；
- 真实数据/工具/插件继续留在本地或另行评审后发布。
