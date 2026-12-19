# 外部源检索计划 v1.1

`2026-12-14` · 用于“只有 T1 目录 + T2 skeleton + T3 skeleton”的预处理库。  
目标：不读正文也能可靠召回“可能在哪本书/哪一章/哪一节”，再决定是否按需读页。

## 1. 查询拆解

每个问题先拆成：

```text
domain(s)      example.domain / example.domain / example.domain
intent         explain | standard | calculate | ops | vendor | example
entities       设备/术语/标准号/书名
synonyms       缩写/同义词/别名（由问题或 profile 提供）
edition/date   现行/旧版/年份
```

不能只拿整句去匹配标题。

### 1.1 锚点词和修饰词

- **锚点词**：决定“是不是这个主题”的实体/主题词；
- **修饰词**：由本地 profile 定义的属性、范围或类型限定词（公共规范不提供具体领域词表）；
- 只有修饰词命中、没有锚点词 → 不算有效命中，降为书级候选或 gap；
- 例：同一个修饰词可能属于不同锚点主题；不得仅凭修饰词把候选判为同一主题。

## 2. 多路召回

按顺序并集，不因某一路失败就停：

1. **书名/作者/领域**：T0/T1 书级；
2. **章节标题**：T1/T2 skeleton 的 title；
3. **T3 skeleton 标题术语**：精确/同义/缩写；
4. **父级/兄弟扩展**：命中 8.2 时带 8.1/8.3，避免只取一个孤点；
5. **标准条款模式**：`8.2.1`、`第X章`、`附录A`；
6. **书级兜底**：章节全不命中时，保留领域/书名候选，不直接 source_gap；
7. **soft domain/authority/priority**：只加权，不硬删；记录 `excluded_reason`。

## 3. 排序

```text
score =
  title/term match
+ domain soft match
+ authority (S/A/B 加一点)
+ recency (2010+ 加一点)
+ locator quality (page/anchor)
+ priority (P1-P4 加一点)
- 跨领域噪声惩罚（不硬删）
```

保留：

- 5–10 本书级候选；
- 20–50 个 T2 skeleton 段候选；
- 3–5 个最终给 Agent 的区域。

最终选哪本/哪章由 **Agent 区域筛查**决定，不由标签单独决定。

## 4. Agent 复查

Agent 只看：

- 候选书名/目录；
- T2 skeleton 段标题/页码；
- 必要时 1–3 页页图/OCR。

判断：

- 真命中 → 取 T2 skeleton locator，按需读页；
- 不命中但书对 → 书级降级，标 `candidate-only`；
- 完全不命中 → `source_gap`；
- 跨领域误命中 → 排除并记原因。

## 5. 预算

- 默认单问题 ≤10 页 / ≤3 段；
- 只读候选附近，不读整本；
- 页图/OCR/摘要缓存复用；
- 超过预算需用户授权。

## 5.1 回退阶梯

查询失败时按顺序回退，不直接 source_gap：

```text
L0 锚点 + 修饰词 + 域
L1 只保留锚点
L2 只保留领域 + 意图（找同类书/章）
L3 书级兜底 + candidate-only
L4 source_gap
```

候选必须带 `relaxation` 字段，说明放宽了哪一层。

回退到 L4 仍无候选 → 写 `source_gap`，交给 `source-discovery.md` §4.7 做外部源发现；不要用无关书硬答。

- 示例 A：L0 无具体段 → L1 用锚点词找书/章 → 再读页确认；
- 示例 B：L0 无精确段 → L1 用上位主题找书/章；
- 示例 C：L0 锚点 + 修饰词 → 命中示例候选源。

## 6. 四类问题的召回路径

### 通用：主题 + 条件

- domain: `example.domain`/`example.domain`；
- terms: 主题词/条件词/同义词；
- 路径：书级 → 章节 → 兄弟章节；
- 预期：SRC-EXAMPLE-001/002；SRC-EXAMPLE-003 只作低权重候选。

### 基础：实体 + 动作

- entities: 实体/同义词/动作词；
- 路径：章节 + T3 title term + 标准条款；
- 预期：SRC-EXAMPLE-001/002/003/STD-EXAMPLE-001。

### 进阶：实体 + 属性

- entities: 实体/属性/工况词；
- 路径：T3 term → 章节；没有具体段则书级兜底；
- 预期：SRC-EXAMPLE-001/002/STD-EXAMPLE-001；若无具体段，标 `candidate-only`/gap，不能拿无关段冒充。

### 偏门：低命中主题

- entities: 低命中实体/属性词；
- 路径：T3 term → 章节；只命中邻近属性时保留书级；
- 预期：SRC-EXAMPLE-001；没有精确段 → `source_gap`，不硬答。

## 7. 输出

每个候选带：

```json
{
  "source_id": "...",
  "locator": {"section": "...", "pdf_page": null, "anchor": null},
  "score": 0.0,
  "route": "title|term|parent|fallback",
  "confidence": "high|medium|low",
  "gap": false,
  "excluded_reason": null
}
```

## 8. 原则

- 召回优先，软过滤；
- 多路并集，不单关键词；
- Agent 最终定区域；
- 没有内容摘要时只承诺“定位”，不承诺“回答”；
- T2 summary/T3 claim 按需再做。

## 9. 非目录源

没有 TOC 的源用同一套“拆解 → 多路召回 → Agent 区域筛查”，只是 locator 不同：

| 源 | T1 粗索引 | T2 | 按需 |
|---|---|---|---|
| 视频 | 标题/章节标记/时长 | 时间段 + 关键帧 | 字幕/ASR/视觉 |
| 音频 | 标题/主题/时长 | 时间段 | ASR |
| 图片/图纸 | 图注/对象/区域 | 区域组 | 视觉/OCR |
| 网页 | 标题树/锚点 | 段落 | 页面快照 |
| 数据集 | schema/表 | 行组/列 | 读取行 |

视频/音频没有目录时，用 **时间/章节标记** 代替 TOC；图片用 **区域/图注**；网页用 **anchor**；数据集用 **schema**。入库仍只做粗索引，细粒度按需。
