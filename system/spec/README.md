# Public specs

公开规范放在 `system/spec/`，与私有工作区使用同一路径。

## 当前内容

- [顶层设计](design.md)
- [脱敏规则](sanitization.md)
- [公共术语与边界](glossary.md)
- [学习模块设计规范 v0.1](study-module-design-standard-v0.1.md)（2026-12-24 v0.3.0 新增；模块抽象设计，不是接口/schema）
- [外部源子系统通用总纲](source-subsystem.md)（v0.3.0 起）
- [学习领域外部源特化示例](source-learning-profile.md)（v0.3.0 起，示例 profile）
- [内部源处理：公共边界与层模型](internal-source.md)
- [外部源统一索引模型](source-index-model.md)
- [外部源清单 Schema](source-catalog-schema.md)
- [外部源获取与处理](source-intake.md)（含并入的本地源清单扫描 §6）
- [外部源加工与索引](source-processing.md)
- [需求驱动的外部源发现](source-discovery.md)
- [外部源检索计划](source-retrieval-plan.md)
- [页图/OCR 缓存策略](page-cache-policy.md)
- [检索工作流](retrieval-workflow.md)
- [外部源全局定档](source-grading.md)
- [标准检索索引](standards-index.md)
- [OCR/文本提取策略](ocr-policy.md)
- [检索错误处理](retrieval-error-policy.md)
- [联网信息获取](web-research.md)
- [外部源准入](source-admission.md)（含并入的选书质量初筛 §8）
- [外部源 ID 生命周期](source-id-lifecycle.md)（含并入的标准 ID 专则 §8）

## 边界

- 本目录的 `internal-source.md` 只给公共边界/处理逻辑，不含任何私有记录或接口实现承诺。
- 后续 workbench / library 的其它通用规范可单独分组再发布；本版不新增机器 schema/templates。

这些文件是私有规范的去个人化公共投影，不是私有库的整目录复制。
每条规范都应区分“公共规则”和“私有 profile 值”。
