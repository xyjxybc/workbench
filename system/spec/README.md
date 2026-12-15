# Public specs

公开规范放在 `system/spec/`，与私有工作区使用同一路径。

## 当前内容

- [顶层设计](design.md)
- [脱敏规则](sanitization.md)
- [外部源统一索引模型](source-index-model.md)
- [外部源清单 Schema](source-catalog-schema.md)
- [外部源获取与处理](source-intake.md)
- [外部源加工与索引](source-processing.md)
- [需求驱动的外部源发现](source-discovery.md)
- [外部源检索计划](source-retrieval-plan.md)
- [页图/OCR 缓存策略](page-cache-policy.md)
- [检索工作流](retrieval-workflow.md)
- [外部源全局定档](source-grading.md)
- [标准 ID 政策](standard-id-policy.md)
- [标准检索索引](standards-index.md)
- [OCR/文本提取策略](ocr-policy.md)
- [检索错误处理](retrieval-error-policy.md)
- [联网信息获取](web-research.md)
- [外部源准入](source-admission.md)
- [外部源选书标准](source-selection.md)
- [外部源 ID 生命周期](source-id-lifecycle.md)
- [本地源清单扫描](source-inventory.md)

## 待迁

- 后续 workbench / library 规范单独分组。

这些文件从私有规范脱敏后分批迁入。  
每条规范都应区分“公共规则”和“私有 profile 值”。
