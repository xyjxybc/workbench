# 外部源加工与索引规范 v1.2

`2026-12-19 v1.2`（书籍入库文本/OCR→目录流程）· 分工：`source-intake.md` 管 L0 采集/许可；本规范管 L1 加工/索引；下游模块属 L2 消费。

## 0. 定位

```text
L0 采集层   external 原件 + manifest + source.md + 许可
L1 加工层   页图/文本/字幕/ASR/关键帧 → 分段 → source-index
L2 消费层   package/probe 的 source_refs + 引用 + 可信状态
```

原则：**原件只读；加工件可重建；locator 必填；页图/原生文本优先；OCR/ASR/视觉模型只是探针；没有源就不冒充权威。**

跨类型索引（书/标准/图片/视频/音频/网页/数据集）的索引单位与 locator 见 `source-index-model.md` v1.2；本文件负责加工/T2 验收。

## 0.1 书籍类入库（2026-12-19）

**本节只约束书籍类；其他类型保持既有规则。** 书籍统一流程：

```text
有文本层 PDF / EPUB → 直接用已有文本
无文本/扫描版 → 先做整本定位 OCR，得到文本
        ↓
在同一文本里做全本目录页探查（可在后文/错序）
        ↓
找到 → 建 TOC（来源页/locator/方法/置信）；找不到 → 充分探查后报告用户
        ↓
用目录做定位探针/T1–T2 skeleton → 按需后续处理
```

- 有文本层：PDF 文本层直接抽文本；EPUB 用 spine/nav；然后再找目录页，不先 OCR。
- 扫描版：**先 OCR 再走同一套找目录/建目录/定位**，不单设“目录 OCR”特例；OCR 只作定位探针（`ocr-probe`），不成为权威正文，引用回原页图。
- TOC 探查必须允许整本（目录可在后/错序），不能只查开头；用目录关键词、点线页码、短行+页码、题名等线索起候选并审查。
- 未找到目录：先充分探查，**报告用户**（查过范围/方法/看到什么）；不静默跳过、不伪造目录；低置信候选不能冒充完成。
- 建目录后按 T1/T2 skeleton/定位探针处理；T2 全文 summary 不因 OCR 自动生成。
- **与旧 OCR 范围限制的关系**：书籍入库定位 OCR **替代**旧规则中关于页数/范围/成本上限的部分（“只渲染目录/版权页≤30页 / 正文不整本OCR”等），允许整本定位 OCR及可重建的按页派生文本。**不替代**“OCR不是权威、不是canonical引文”的规则：OCR仍为 `ocr-probe`，引用回原页图，不自动生成 T2 summary/T3/T4，也不把全量OCR派生文本收为canonical。非书籍既有范围限制不变。

## 1. 处理管线

```text
raw（只读）
→ extract/render：原生文本 / 页图 / OCR / ASR / 关键帧
→ segment：页/章节/时间段
→ index：source-index.jsonl（canonical 派生）
→ verify：页图/原生文本/人工核对
→ consume：source_refs 进入包/探针
```

- 不预生成全库；只处理当前活跃节点/问题需要的源。
- 每次处理记录：`source_id`、locator、方法、引擎/版本、耗时、产物 hash。
- 索引/页图/缓存可重建；原件与授权记录不可重建。

## 2. 媒体规则

### 2.1 PDF / 扫描 / 图片

1. 原生文本层优先；能抽文本就不 OCR。
2. 无文本层：**先渲染页图给人/agent 看**；页图是权威证据。
3. OCR 只做定位/草稿；标 `checked=ocr-probe`，引用必须回页图。
4. 默认只对目录争议页、表格/复杂版面调用视觉模型；按页/按表，不默认整本；批处理/用户明确要求可按范围批跑；结果标 `visual-probe`，表格值必须页图/人工核对。
5. 页图保留：E1 证据页保留；E2 可重算页可删；E3 批量渲染只进 `tmp`。
6. 渲染默认 1.5–2x；保留 `pdf_page` 与 `printed_page` 映射。

### 2.2 音频 / 视频

- **默认不下载、不转写**；只登记元数据（标题、来源、时长、许可）。
- 只在**用户明确指定**的课程/视频项目中处理；项目单独记范围、预算、产物。
- 优先官方字幕/讲稿；没有才 ASR。
- ASR 输出带时间戳的 `transcript.jsonl` / `.vtt`；标 `asr-probe`，不是权威。
- 按 30–90 秒或主题切段；幻灯片变化/间隔抽关键帧；关键帧与页图同级，供直接查看。
- 视觉模型只处理 slides/图表；不批量转写整门课。
- 原始视频不进 git；L2/L3 不再分发。

## 3. 索引分层

```text
T0 来源元数据：source_id / title / 版本 / 许可 / sha256
T1 粗索引/目录：章节/条款/时间/区域/锚点/schema；只回答“大概在哪”
T2 分段：正文小节/页段 + 摘要 + 必要摘录 + 页图/关键帧；status=skeleton|summary|verified
T3 概念/claim：在 T2 上抽术语/概念/claim → 来源 + locator；status=skeleton|verified
T4 页级证据：quote + 页图 + 人工/agent 核对（高风险/争议页）
T5 结构化：表格/公式/参数/图的结构化抽取（只按需要）
```

- 批处理默认 T0/T1/T2(skeleton)，可选生成标题级 T3 skeleton；T2 summary/T3 verified 按真实查询按需；T4/T5 只对高风险/结构化需求；**不建全量全文/向量**。
- 全量文本不复制；只存必要摘录/摘要 + locator（书籍入库定位 OCR 的按页派生缓存例外：可重建、非权威、非 canonical）。
- 检索可用 SQLite FTS5/JSONL 关键词；FTS 是可重建缓存，不是 canonical。
- locator 必填：无 page/time/section 的条目不算可引用索引。
- 跨类型索引单位/字段见 `source-index-model.md` v1.2；本节的“目录”只是文本类的一种。

**T1/T2/T3 的边界（2026-12-14 修正）**：

- T1 只做**目录/粗索引**，标题可以没有摘要；
- **T2 只有一层**，不再分 T2s/T2f；
- T2 的 `status=skeleton` 只是段骨架；`status=summary` 才有正文摘要/必要摘录；
- 完整 T3 建立在 T2 summary 上；`status=skeleton` 只是标题术语骨架，不是完整 T3。
- 可选：入库时可从 T1/T2 skeleton 的标题生成 **T3 skeleton** 用于标题术语召回；完整/verified T3 仍需 T2 summary + 按需核验。

### 3.1 `segment` 字段

```json
{
  "id": "STD-EXAMPLE-001:8.1.1",
  "source_id": "STD-EXAMPLE-001",
  "title": "Example Standard",
  "section": "8.1.1",
  "kind": "clause",
  "pdf_page": 28,
  "printed_page": 21,
  "time_start": null,
  "time_end": null,
  "summary": "示例条款摘要，不复制原文。",
  "text": "必要摘录，不整段复制。",
  "asset": "external/_derived/.../p28.png",
  "asset_sha256": "...",
  "source_sha256": "...",
  "status": "verified",
  "checked": "page-image",
  "authority_grade": "A",
  "domain_tags": ["example.domain", "example.domain"],
  "license_class": "L1",
  "checked_by": "agent-visual",
  "checked_at": "2026-12-12"
}
```

### 3.2 状态

| 状态 | 含义 | 能怎么用 |
|---|---|---|
| `verified` + `checked=page-image/original` | 页图/原生文本核过 | 可作引用、包的高可信依据 |
| `provisional` | 已回源但未页核 | 可作线索，带警告 |
| `ocr-probe` | OCR 定位 | 只能定位，必须回页图 |
| `asr-probe` | ASR/字幕定位 | 只能定位，必须回原片/字幕 |
| `visual-probe` | 视觉模型识别 | 只能提示，表格/条款回页图 |
| `model-prior` | 无本地源 | 只能给普通解释，明确标注 |
| `unresolved` | 缺源/缺页 | 不生成结论；进 source-gap |

## 4. 页图/缓存

- E1 证据页：本地证据页缓存（`<evidence-cache>/<std_id>/<pdf_page>.png`，具体路径由本地实现决定），保留。
- E2 可重算页：OCR/quote 可定位且源 hash 未变，可删。
- E3 批量渲染：只进 `tmp`，不长期保留。
- 页图/OCR/视觉缓存必须带：`source_sha256`、`pdf_page`、`quote`、`checked`、`engine/version`。
- 源 hash 变化：E1/E2/缓存全部 stale，不静默复用。

## 5. 检索与引用

- 查询返回 3–5 个候选：`source_id + locator + summary + asset + status`。
- 有 `verified` 才能当高可信引用；`probe` 只提示。
- 没有候选：回答“没有直接源”，不返回最近标准；进 `source-gap`。
- 版本不匹配：返回当前版本 + 差异提示，不冒充旧版。
- 同一问题缓存已回源结果；未回源候选不缓存成结论。

## 6. 下游包消费与无源降级

### 6.1 包生成

- 包只消费 `source_refs`；每个包/关键步骤至少一个 locator，或明确 `model-prior`。
- 包顶部显示：`sourced / provisional / model-prior / unresolved`。
- 高风险/标准/公式/条款：没有 `verified` 源就**不写成官方结论**；可停下要求补源。
- 普通概念：可以给 `model-prior` 解释，但必须标明；同时进 `source-gap`。

### 6.2 无本地源时

分三档，不再“硬编”：

1. **普通概念/浅层**：包可用 `model-prior` 生成，带“库内无源”横幅；同时写 `source-gap`，不阻塞任务。
2. **深层/需要权威**：不生成高可信包；生成“待补源”候选 + `source-gap`；用户可决定是否联网发现。
3. **高风险/合规/标准条款**：没有 `verified` 源**停止**，不生成结论。

### 6.3 外部源发现

- 在线发现**不进入包生成热路径**；避免把包生成时间拉高。
- 默认只写 `source-gap`/wanted 清单，后续统一批量筛选、获取、登记、加工。
- 用户明确要求时，才为单个 gap 做定向 `web-research`/`source-intake`，仍走许可/抓取规则。
- 外部发现结果先登记为 L0，再按本规范加工和索引；不直接塞进包。

### 6.4 `source-gap` 字段

```json
{
  "id": "gap-...",
  "node_id": "...",
  "probe_id": "...",
  "question": "用户/包需要但库内没有依据的点",
  "why": "为什么现有源不够",
  "desired": ["standard", "official-doc", "book"],
  "priority": "normal|high",
  "status": "wanted|discovering|resolved|waived",
  "created_at": "...",
  "next_action": "batch-discover|later|user-provided"
}
```

### 6.5 来源勘误闭环

- 用户在包/来源 badge 上反馈“这处页图/OCR/索引不对” → 写 `source-errata.jsonl`，状态 `open`。
- 反馈页显示来源勘误；下一次包生成前必须先读 open errata。
- 处理：回原页图核对 → 修正 segment/包引用，记录 `resolved`/`rejected`，旧结论标 `stale`，不静默复用。
- 缓存键：`source_id + locator + source_sha256`；源 hash 变了，旧勘误和旧索引都 stale。
- 高风险结论有 open errata 时不得继续当 `verified` 使用。

### 6.6 页图核对

- 下游包来源行提供“看页图”；页图从 `_derived` 派生件读取，不直接暴露原件路径。
- 来源条目必须带 `summary`/`quote`；核对的是“这句引用是否被页图支持”，不是只看页图存在。
- 页图是权威；OCR/索引/ASR 只做定位或草稿。
- 用户看页图后可“支持这段引用，页图已核对”，写 `source-checks.jsonl`（`checked=page-image`、`checked_by=user`）；也可直接反馈 errata。
- 来源行显示“待核对 / 已核对 + 时间 / 无页图”；高风险结论只使用已核对来源。
- 核对缓存同样按 `source_id + locator + source_sha256`；源变 stale。

### 6.7 权威基准（OCR/视觉/AI 的边界）

```text
原件页图 / 原生文本层 / 官方出版物
  > OCR / 视觉模型 / ASR / AI 摘要
```

- **有原生文本层**：以原生文本为准；OCR/AI 文本不能覆盖它。
- **没有文本层**：以**页图**为准；OCR/视觉/AI 只能定位，不能当引用原文。
- **AI 生成的解释/摘要**：只能标 `model-prior`，不能当 source baseline，也不能反过来推翻页图。
- **quote 必须来自页图或原生文本**；如果 quote 与页图不一致，source-check 应 invalid，不能 verified。
- 当前实例：若源为扫描件且无文本层，以页图为准；AI/OCR 误写应标 invalid，并重新核对。
- 这条规则优先于“AI 生成内容看起来更顺”或“OCR 结果更完整”。
- 页图接口只允许 `external/_derived/` 下的图片，拒绝路径穿越与非图片。

## 7. 成本/验收

- 渲染页图：秒级/页，便宜，默认做。
- 文本抽取：便宜，优先。
- OCR：按页/按需；正文/证据页单 case ≤5 页；T1 目录页例外，每本 ≤30 页。**书籍入库按 §0.1：扫描书先整本定位 OCR，再找目录，不受≤30/≤5范围限制**。
- ASR：贵，只在指定项目/需要核对原话时做。
- 视觉模型：最贵，只做表格/复杂版面。
- 索引：一次构建、查询便宜；包生成应查索引，不查 raw。
- 验收指标：locator top-1 是否落到正确页；引用是否有页图；包生成耗时；索引体积；回源页数。

## 8. 历史与试点

具体源、页数、试点结果不进入公共规范；以本地记录为准。

## 10. 非目标

- 不建全量全文/向量索引；
- 不批量 OCR/ASR/视觉（**书籍入库按 §0.1：扫描书可先整本定位 OCR**；仍非权威）；
- 不自动联网发现；
- 不做逐页人工校对全库；
- 不把页图/OCR 当权威替代原件。

## 11. 类型化流水线与 T2 验收（v1.1）

### 11.1 为什么加这一节

过去出现过“有 TOC 状态但段落为空、OCR 只有目录页/标题、EPUB 无页码”的问题。  
根因：把 PDF outline、扫描 OCR、EPUB 目录当成同一种 T1/T2 流程；状态把“找到目录页”和“目录已结构化”混在一起。

### 11.2 四条类型化流水线

| 类型 | T1 | T2 | 必须字段 |
|---|---|---|---|
| PDF 有文本/outline | 抽 outline/文本目录 | 章节/节 + page | `pdf_page`，可加 `printed_page` |
| 扫描 PDF（书籍入库） | 按 §0.1 **先整本定位 OCR** → 用同一文本找目录页 → **行列重建** | 有 page 的章/节段 | `printed_page` + `pdf_page` + OCR 页图 |
| EPUB | 解析 `nav/NCX` | 按 `href`/章节锚点建段 | `anchor`（不要求页码） |
| 标准 | TOC + 条款 | 条款级 section + page | `std_no` + `section` + `pdf_page` |

**EPUB 不得硬套页码**；EPUB 的 locator 是 `anchor`。

### 11.3 T1 状态细分

旧 `ocr-toc` 拆成：

- `outline`：PDF 书签；
- `text-toc`：文本层目录；
- `epub-toc`：EPUB nav/NCX，**有 anchor**；
- `toc-page-only`：只找到目录页，条目未结构化；
- `toc-structured`：章节/条目已结构化；
- `pending` / `error`。

**`toc-page-only` 不得算 T1 完成，也不得生成空 T2。**

### 11.4 T2 验收

一段 `T2 status=summary` 至少要有：

```text
source_id + title + section + locator(pdf_page/anchor) + summary + status
```

- 没有 `pdf_page`/`anchor` 的段 = 不是 T2；
- 只有 1 条“目录页” = T1 未完成；
- **`summary` 必须来自正文/页图/OCR，不得只是 TOC 标题**；
- 只有 title+locator 的 `T2 status=skeleton` 是段骨架，不是完整摘要；
- OCR 段只能是 `ocr-probe`，回页图后才能 `verified`；
- P1/P2 至少到节级，不能只有章级；
- 每章至少 2 段，否则标 `thin`，不算摘要完成。

### 11.5 OCR 准则

1. 非书籍目录页/版权页 OCR 默认每本 ≤30 页；书籍入库扫描件按 §0.1 先整本定位 OCR 再用同一文本找目录（不受此限）；
2. OCR 后必须恢复“章节号-标题-页码”三列；不能只汇总整页文本；
3. 页图保留为证据，OCR 仅定位；
4. 解析失败 → `toc-page-only`，不生成空 T2；
5. 同一本书 2 次解析失败 → `blocked`，不反复烧 OCR。

### 11.6 EPUB 准则

- 解 `META-INF/container.xml` → OPF → `nav`/`NCX`；
- 目录项保留 `href`/`anchor`；
- T2 段 `pdf_page=null`，`anchor=<href#id>`；
- 不把 EPUB 目录标题当成“页码目录”。

### 11.7 状态账

manifest 同时记：

```text
t1_status: outline|text-toc|epub-toc|toc-page-only|toc-structured|pending|error|retired
t2_status: none|skeleton|summary|verified|thin|blocked
t3_status: none|skeleton|verified
checked: registered|ocr-probe|ocr-reviewed|visual-probe|page-image|original|verified|asr-probe|needs-vision
```

`render-only` 是 `page-cache-policy.md` 的页缓存账专用值，不在上述索引入口/source_ref enumerated checked 中；仅表示按需阅读渲染、非已核证据。

只有 `t1_status=toc-structured|outline|text-toc|epub-toc` 且 `t2_status=skeleton|summary|verified` 才能进入后续索引/引用阶段。

## 16. 预处理 vs 按需（v1.1）

> 2026-12-14 用户确认：入库做 T0/T1/T2 skeleton，可选标题级 T3 skeleton；T2 summary、完整 T3、T4 查询时按需。

### 16.1 默认只做预处理

入库预处理只做：

```text
T0 元数据
T1 目录/粗索引
T2 status=skeleton（title + locator + 页码范围）
可选 T3 status=skeleton（仅标题术语）
目录/版权页页图与 OCR 缓存
（书籍扫描入库：按 §0.1 先整本定位 OCR 得可重建文本，再找目录→TOC）
```

**不在入库阶段**：

- 整本 OCR（**书籍扫描入库例外：按 §0.1 先做整本定位 OCR**；其他仍不做）；
- 整本页图；
- 全量 T2 summary 摘要；
- 全量 T3 术语/claim；
- Agent 读整本上下文。

### 16.2 T2 summary/T3/T4 按需

当查询命中 T1/T2 skeleton 后：

```text
问题
→ T1 域/权限软过滤
→ T2 skeleton 候选段
→ 只取候选段附近页窗（默认 ≤10 页/≤3 段）
→ 本地 OCR/页图
→ Agent 只读这一小段上下文
→ 生成 T2 summary 摘要/必要摘录
→ 生成 T3 术语/claim
→ 命中页图核验后 T4
```

- 只有被查询过、且值得复用的段才升 T2 summary/T3；
- 未被查询的段保持 T2 skeleton；
- 不因为“以后可能用”而全量读上下文；
- 预算：单问题默认 ≤10 页/≤3 段；超限需用户授权；
- 缓存键：`source_id + locator + source_sha256`。

### 16.3 全文边界

- 不保存全量 OCR 正文作为库内 canonical；
- OCR 文本可临时/派生保存，按页缓存；
- 书籍入库的定位 OCR 可按页保存可重建派生文本，仍非权威、非 canonical 引文；
- 页图是证据，T4 用；
- 任何摘要/术语必须带 locator，能回页图；
- 没有命中页图的摘要只能 `provisional`。

### 16.4 层级重新定位

| 层 | 阶段 | 作用 |
|---|---|---|
| T1 | 入库预处理 | 粗索引，找书/章 |
| T2 skeleton | 入库预处理 | 段骨架，缩小候选 |
| T2 summary | 查询时按需 | 段摘要/摘录，减少上下文 |
| T3 | 入库可选标题级 skeleton；完整 T3 查询时按需（基于 T2 summary） | 标题术语/完整术语/claim |
| T4 | 高风险/引用时 | 页图/quote 证据 |
| T5 | 结构化需求时 | 表/公式/参数 |

## 12. Index-first（索引优先）

**没有索引 = 没有处理完。**

索引至少包含：

1. **结构索引**：书/标准 TOC/条款；视频/音频时间；图片区域；网页标题；数据集 schema；
2. **locator 映射**：印刷页→PDF 页；EPUB/网页用 `anchor`；AV 用时间；图片用区域；数据集用行列；
3. **术语/图表索引**：按真实 miss 增补，不预建全量。

“入库 + 目录页图片”不等于索引；`toc-page-only`、`pending`、`error` 都不能进入后续索引/引用阶段。

## 13. 目录获取：有 TOC 与无 TOC

本节只针对书/标准/论文等“可能有目录”的文本源；图片/视频/音频/网页/数据集的结构索引见 `source-index-model.md`。

### 13.1 有 TOC

按优先级：

1. PDF outline/bookmarks；
2. 文本层目录（目录/目次/Contents）；
3. 扫描目录页 OCR；
4. 目录页视觉识别（低置信/复杂版式）。

### 13.2 没有 TOC

不能直接放弃，按以下顺序找替代索引：

1. **版权页/CIP/出版信息**：确认版次、ISBN、原书目录线索；
2. **正文标题检测**：文本层按章/节标题、编号、字体/字号特征；
3. **页眉/页脚 running header**：扫描件/文本层可抽章节名；
4. **出版社/图书馆/电商目录**：只作外部题录线索，必须标 `external-toc`，不冒充原书页；
5. **视觉模型逐章定位**：只对核心章节/关键页，不整本；
6. **人工抽查**：核心书/争议页。

每条索引必须记：

```text
toc_method: outline|text|ocr|vision|external|manual|agent|unknown
toc_confidence: high|medium|low
toc_pages: [...]
toc_status: structured|page-only|missing
```

**无 TOC 不是免做索引的理由；只是换方法，并标置信度。**（§11.5及目录 OCR 的“恢复三列”要求适用于目录提取结果，不用于限定所有 OCR 输出格式；OCR仍只作定位。）

## 14. OCR、视觉与审查

### 14.1 OCR 定位，不是最终确认

- OCR 只做定位/草稿，状态 `ocr-probe`；
- 目录 OCR 可以自动抽取，但必须审查；
- 普通按需处理不整本 OCR；**书籍入库扫描件按 §0.1 整本定位 OCR 后找目录**；
- 任何 OCR 结果都要能回到页图。

### 14.2 审查

1. 自动检查：章节号/页码/列数/行数/重复；
2. 抽样页图对照：每个目录至少抽 2–3 页；
3. 低置信/断行/多列/页码丢失 → 标 `needs-vision`；
4. 审查通过标 `ocr-reviewed`，但仍不是 `verified`；
5. 引用/高风险结论必须有页图+视觉/人工确认，才 `verified`。

### 14.3 视觉模型

- 只处理目录页/复杂表格/争议页；
- **默认**单 case ≤5 页/≤3 表；
- 批处理或用户明确要求时，可突破默认上限；必须记录页/表数、范围和授权；
- 记录 engine/version/pages/tables；
- 视觉结果仍是 `visual-probe`，要页图核对；
- 默认不整本跑视觉；批处理/用户明确要求可按页/表批跑，记录范围；不用视觉替代索引。

### 14.4 目录 OCR 的硬要求

必须恢复三列：

```text
章节号 | 标题 | 印刷页码
```

恢复不了 → `toc-page-only`，不生成空 T2；两次失败 → `blocked`。

## 15. T2 验收与旧数据冻结

### 15.1 T2 验收

- `skeleton` 段必须有 `source_id + title + section + locator(pdf_page/anchor) + status`；
- `summary` 段还必须有一句以上正文摘要/必要摘录；
- 没有 locator 的段不是 T2；
- `summary` 不能只是目录标题；否则 T2 只能算 `skeleton`；
- `skeleton` 可以用于粗筛，但不算摘要完成；
- OCR 段只能 `ocr-probe`；审查后 `ocr-reviewed`；页核后 `verified`；
- P1/P2 至少到节级；每章 <2 段标 `thin`，不算摘要完成；
- 只有章级/一条目录页的，可以保留 `skeleton` 做粗筛，但不算 T2 summary。

### 15.2 旧 T1 冻结

旧的 T1/T2 状态（状态混用、EPUB 无 anchor）**冻结，不再作为当前完成依据**：

- 不修改旧文件；
- 新流程产出写当前的 `t1_status` / `t2_status`；
- 迁移完成后旧状态标 `legacy`；
- 后续阶段只读当前 `t1_status/t2_status`。

### 15.3 处理完成的定义

```text
入库登记
+ TOC/章节索引（structured）
+ 页映射/anchor
+ T2 skeleton（locator）
= 可定位

可定位
+ T2 summary（正文摘要）
+ 必要审查
= 可引用
```

只有登记、目录页图片、空 T2 或 `ocr-probe`，都不算处理完成。
