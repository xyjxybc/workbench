# 检索工作流：筛源 → 语义看目录 → 回源 → 缓存

> 不是“关键词→标准”的规则表；是 agent 每次按语义选候选，再把结果缓存。
> 目录/缓存都不是权威；源是。
> 查询拆解/多路召回/软过滤的完整计划见 `source-retrieval-plan.md`。

## 1. 流程

```text
1. 筛源：按领域/标题/别名/已知标准，挑 3–5 个可能源
2. 语义看目录：读这些源的章节/附录，挑 2–4 个可能章节
3. 回源：读对应页/条款，摘 quote
4. 缓存：query → 候选源 → 选中章节/页 → 结论/备注
5. 下次同义查询先查缓存；缓存不足再走 1–4
```

### 1.1 筛源

- 不要求关键词精确命中；
- 先宽后窄：profile 定义的领域 → 标准名/范围 → 3–5 个；
- 不把“没有词面命中”当“没有源”。
- **domain/authority/priority 是软先验，不是硬筛条件**：
  - 先保召回，再用 agent 语义判断；
  - 不得仅因 `P5/P6` 或领域标签不匹配就静默丢弃候选；
  - 需要排除时记 `excluded_reason`，并允许“放宽软条件重查”；
  - 硬排除只限：retired/许可不允许/明确错误源。
- 最终选哪本/哪章由 **agent 区域筛查**决定，不由标签单独决定。

### 1.2 语义看目录

- 读候选源的 TOC/章节名，按**意思**选；
- 允许“可能相关”的章节，不要求标题含查询词；
- 记录 `candidate_sources` 和 `selected_sources`，便于回看为什么选。

### 1.3 回源

- 必须打开源页/条款；
- 摘原文 quote，标 `pdf_page`/`printed_page`；
- OCR/页图只能当探针；`checked=ocr-probe` 不等于已核准。

### 1.4 缓存

- 缓存位置：`external/_derived/standards-index/retrieval-cache.jsonl`
- 只缓存**已回源**的结果；未回源的候选不缓存成结论。
- 字段：query、intent、candidate_sources、selected_sources、source_id、locator、authority_grade、quote、conclusion、status、checked、next_check。
- 没有合适候选 → 回答“没有直接源”，不返回最近标准；
- `status=provisional` 可先服务，但回答要带“待页图/条款复核”；
- 源变了/条款变了，缓存标 `stale`，不静默沿用。

## 2. 缓存查询

缓存接口 `get / put / list` 是行为约定；具体命令/实现由本地工具提供，不随公共仓库发布。

- `get` 先精确归一，再做包含匹配；
- 语义同义（“接地电阻” vs “接地阻抗”）由 agent 判断缓存是否适用；不硬编码同义词表。

## 3. 示例：一次查询

- 查询：`example query`
- 筛源：`SRC-EXAMPLE-001` / `SRC-EXAMPLE-002`
- 语义选章：示例标准 8.1；另一标准 11.2
- 回源：分别读取对应页/条款，摘 quote
- 结论：示例查询没有单一数值时，不强行给一个数字
- 缓存：`CACHE-EXAMPLE-001`，`status=provisional`，`checked=ocr-probe`

这个例子说明：语义回源能发现“问题本身没有单一数值”，比关键词命中一个数字更可靠。

## 4. 边界

- 不建全量全文/向量；
- 不把缓存当权威；源/页图复核后才升 `verified`；
- 缓存少而准，按真实查询增长；
- 目录/概念只是筛源工具，不是最终答案。

## 6. 错误路径

找不到/找错/歧义/版本/源不可用/缓存 stale 的处理见 `retrieval-error-policy.md`；错误不硬答、不污染缓存。
