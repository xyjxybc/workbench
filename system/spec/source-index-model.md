# 外部源统一索引模型 v1.2

`2026-12-19` · 适用于所有外部源，不只书籍/标准。  
本文件回答“建什么索引、locator 是什么、谁来决定结构”；加工细节见 `source-processing.md` v1.2，定档见 `source-grading.md` v3.1。

## 1. 为什么需要统一模型

书籍/标准有目录，图片、视频、音频、网页、数据集没有目录。  
不能用“目录”当所有源的完成标准，也不能只靠脚本；脚本只产候选，Agent 负责结构判断/修复/验收。

## 2. 按类型建索引

| 源类型 | 索引单位 | locator | 主要方法 | 完成判据 |
|---|---|---|---|---|
| 书/标准 | 章/节/条款 | `pdf_page`/`printed_page`/`section` | outline/text/OCR/vision/Agent | TOC structured + T2 locator（可定位）；summary 才可引用 |
| 图片/照片/图纸 | 区域/对象/图注 | `region`/`bbox`/`caption_id` | vision/OCR/Agent | 元数据 + 区域/图注索引 |
| 视频 | 时间段/章节/关键帧 | `time_start/time_end`/`keyframe` | 字幕/ASR/视觉/Agent | 时间目录 + 关键帧/摘要 |
| 音频 | 时间段/主题 | `time_start/time_end` | 字幕/ASR/Agent | 时间段索引 |
| 网页/文档页 | 标题/锚点/段落 | `url#anchor`/`heading` | DOM/文本/Agent | 标题树 + 锚点 |
| 数据集/表格 | 表/列/行段 | `sheet/table/column/row` | parser/Agent | schema + 列/行索引 |
| 论文 | 章节/图表/参考文献 | `page/section` | 文本/outline/Agent | 章节 + 图表索引 |
| 课程 | 讲/章节/时间 | `lecture/time` | 字幕/讲稿/Agent | 讲次 + 时间段 |

**TOC 只适用于书/标准/论文/课程等有目录结构的源；不是所有源都需要“目录页”。**

### 2.1 T1/T2/T3 边界

| 层 | 是什么 | 不是什么 |
|---|---|---|
| T1 | 目录/粗索引：章/节/条款/锚点 | 不是内容摘要，不能替代 T2 |
| T2 skeleton | 只有 title + locator + 页码范围 | 不是内容摘要，只能粗筛 |
| T2 summary | 正文小节/页段 + 摘要 + 必要摘录 | 不能只用 TOC 标题当摘要 |
| T3 | 完整 T3：在 T2 summary 上抽术语/概念/claim；可选 T3 skeleton：标题术语 | 完整 T3 不是标题术语表；T3 skeleton 只是骨架 |

检索加速顺序：T1 粗筛 → T2 summary 段摘要 → T3 术语/claim → T4 页级证据。

### 2.2 预处理与按需

入库预处理做 T0/T1/T2 skeleton，可选标题级 T3 skeleton；T2 summary/T3 不要求全量预建：

- 查询命中 T2 skeleton 后，取候选段附近页窗；
- 本地 OCR/页图只处理该窗口；
- Agent 只读该窗口，生成摘要/术语；
- 只有被查询且值得复用的段才升 T2 summary/T3；
- 未访问段保持 T2 skeleton。

这样避免查询期整本读；**书籍入库例外**：扫描书按 `source-processing.md` §0.1 先做整本**定位 OCR**得到可重建文本，再找目录→TOC；OCR仍非权威不成为引用依据，查询期仍按页窗；非书籍既有规则不变。

## 3. 索引条目统一字段

```json
{
  "source_id": "SRC-EXAMPLE-001",
  "index_kind": "chapter|section|clause|region|time|heading|schema|figure",
  "title": "...",
  "section": "4.2",
  "locator_type": "pdf_page|printed_page|anchor|time|region|row|column",
  "locator": {"pdf_page": 42, "printed_page": 35, "anchor": null, "time_start": null, "time_end": null, "bbox": null},
  "method": "outline|text|ocr|vision|agent|manual|external",
  "status": "structured|page-only|provisional|verified",
  "confidence": "high|medium|low",
  "agent_reviewed": false,
  "checked": "registered|ocr-probe|ocr-reviewed|visual-probe|page-image|original|verified|asr-probe|needs-vision"
}
```

没有 `locator` 的条目不是索引。

`page-cache-policy.md` 的 `checked=render-only` 只属于页缓存账，**不是**上面索引入口/source_ref 的 `checked` 枚举值：它只表示按需阅读渲染，不表示已核，不能作为引用证据或升级 E1。

## 4. Agent 必须介入

脚本只做：

- 抽 outline/文本/目录页；
- 渲染/OCR/视觉候选；
- 初步分行/分列。

Agent 做：

1. 判断目录页/结构是否存在；
2. 修复 OCR 分行、列错位、页码丢失；
3. 无 TOC 时从正文标题、running header、版权页、外部目录、视觉结果建索引；
4. 决定 `index_kind`/`locator`/置信度；
5. 抽查页图/关键帧；
6. 标 `agent_reviewed=true` 后才算索引完成。

**纯脚本输出只能算候选，不算完成。**

## 5. 无 TOC 的建索引路径

按源类型：

- 书/标准：版权页/CIP → 正文标题/running header → 外部目录 → 视觉逐章 → Agent 汇总；
- 图片：图注/OCR/视觉对象/区域；
- 视频：字幕/ASR/章节标记/关键帧；
- 音频：ASR/主题分段；
- 网页：标题树/锚点；
- 数据集：表头/schema；
- 论文：章节标题/图表。

无 TOC 不是例外；只是 locator 从 `page` 换成 `time/region/anchor/schema`。

## 6. 完成判据

```text
元数据（T0）
+ 类型对应的结构索引（T1）
+ 带 locator 的 T2 skeleton
= 可定位

可定位
+ T2 summary（正文摘要/必要摘录）
+ Agent 复核（agent_reviewed）
= 可引用
```

`read` 只适用于课程/文章“读后写笔记”的场景，不是所有外部源的完成标准。

## 7. 与现有规范的关系

- `source-intake.md`：许可/抓取/登记；`read` 只保留给课程/文章；
- `source-processing.md`：T0–T5、OCR/视觉、T2 验收（v1.2）；
- `source-grading.md`：S–G/领域/T/P；
- 本文件：跨类型的索引模型与 Agent 责任。
