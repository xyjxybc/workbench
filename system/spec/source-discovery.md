# 需求驱动的外部源发现 v1.2

> **v0.3.0（2026-12-24）起**：新增 `source-subsystem.md` 通用总纲。其对象层/需求驱动边界如与本文旧表述冲突，以总纲为准；旧文仍待后续继续整合。

`2026-12-15 v1.2 定稿` · 目标：把“模块提出需求 → 找源 → 获取 → 索引 → 回填”做成可重复流程，而不是一次性筛库存。
本文件是**编排层**；许可/抓取/文件规范仍以 `source-intake.md` 为准，加工/索引以 `source-processing.md` 为准。

## 1. 问题

现在的做法是“先有书，再按文件名/关键词找用途”，所以：

- 回答不了“某个具体问题在哪一页/哪一节”；
- 用 ISBN 当主键，但 ISBN 不能自动化、电子/纸版还不同；
- 新书可能暂无本地来源，旧版又不能替代新版；
- 模块真正提出的问题，和库存分类对不上。

改成：**需求是入口，来源是供给；本地索引先回答，缺了才外部发现。**

## 2. 四个对象

### 2.1 source_need（模块提出）

```json
{
  "need_id": "NEED-0001",
  "created_at": "2026-12-13T22:00:00+08:00",
  "module": "example-module",
  "domain": "example.domain",
  "node_id": "example-node",
  "kp_ids": ["example-kp"],
  "question": "example question",
  "intent": "explain | calculate | standard | vendor | example",
  "required_types": ["handbook", "vendor-manual"],
  "language": "zh",
  "depth": "overview | design | ops | calculation",
  "existing_source_refs": [],
  "missing_reason": "local index has no page-level hit",
  "status": "open"
}
```

### 2.2 source_candidate（发现结果）

```json
{
  "candidate_id": "CAND-0001",
  "need_id": "NEED-0001",
  "title": "...",
  "author": "...",
  "publisher": "...",
  "year": 2025,
  "edition": "第3版",
  "isbn": null,
  "type": "handbook | textbook | standard | paper | report | vendor | whitepaper | image | video | audio | web | dataset | course",
  "license_class": "L1 | L2 | L3-local | unknown",
  "authority_grade": "S | A | B | C | D | E | F | G",
  "authority_basis": "formal-standard | institutional-handbook | vendor-manual | ...",
  "authority_evidence": [{"type":"publisher|official-issuer|opac|standard-database|library-catalog|peer-review|vendor-site","url":"...","claim":"...","checked_at":"..."}],
  "authority_status": "verified | metadata-verified | unverified | stale | legacy-missing",
  "authority_confidence": "high | medium-high | medium | low",
  "authority_scope": ["example.domain"],
  "domain_tags": ["example.domain", "example.domain"],
  "language": "zh",
  "local": "yes | no | older-edition",
  "url": "...",
  "toc_coverage": "unknown | partial | full",
  "toc_method": "unknown | outline | text | ocr | vision | external | manual | agent",
  "toc_confidence": "unknown | high | medium | low",
  "license_note": "optional free text",
  "cost": "0 | CNY 78 | library | subscription",
  "priority": "P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8",
  "processing_depth": "T0 | T1 | T2 | T3 | T4 | T5",
  "decision": "pending | use-local | acquire | borrow | purchase | reject | defer"
}
```

### 2.3 source_gap（没有可用源）

- need 没有可引用来源；
- 或只有英文/旧版/目录，不足以回答；
- 记录缺什么、为什么、下一步（买/借/等新版/换问题范围）。

### 2.4 source_ref（回填给模块）

- `source_id + locator + status + authority_grade + domain_tags + depth + checked + agent_reviewed`；
- 只在登记/索引/核对后生成；
- 未登记候选不能当引用。

## 3. 状态机

```text
open
→ searching
→ candidates
→ selected
→ acquiring
→ acquired
→ indexing
→ available
```

分支：

- `blocked`：robots/登录/付费墙/版本不可得；
- `deferred`：以后再说；
- `rejected`：明确不要；
- `gap`：没有可用源。

每次状态变化记 `at / actor / reason / artifact`。

## 4. 流程

### 4.1 模块提出需求

触发：

- 用户问题超出本地 source_ref 覆盖；
- Task/反馈暴露 source_gap；
- 新 KP/节点没有来源；
- 旧来源过期/版本不匹配。

需求必须带：问题、L1/L2、需要的来源类型、语言、深度、已有来源。

### 4.2 本地先回答

1. 查本地 source index（TOC/章节/术语/页）；
2. 命中：生成 source_ref（带 page/section），need 关闭；
3. 不命中：进入候选发现，不直接下载。

### 4.3 候选发现顺序

| 顺序 | 渠道 | 自动化 | 说明 |
|---|---|---|---|
| 1 | 本地目录/索引 | 自动 | 先看有没有；旧版也记录 |
| 2 | 官方标准 | 半自动 | 官方标准发布机构或授权平台（由本地 profile 指定）；robots 允许才抓 |
| 3 | 权威手册/教材 | 半自动 | 中文优先；出版社/图书馆/课程书单 |
| 4 | 行业白皮书/厂商 | 半自动 | 设备特定优先厂商 |
| 5 | 网络推荐/书评 | 人工/半自动 | 只作线索，查作者/版次/目录 |
| 6 | GitHub 开放资料 | 半自动 | 只作书签/参考，不当整本书来源 |

### 4.4 候选评估

按 need 评分，不给“重要性 P0/P1”：

- 语言：中文优先；英文只作参考；
- 权威：标准 > 官方手册 > 专业书 > 厂商 > 一般；
- 覆盖：TOC 是否覆盖问题（不是书名像）；
- 版次：新版/现行；旧版标页码差异；
- 可得：本地/公开/图书馆/购买/用户自备；
- 成本：价格/时间/OCR 成本；
- 许可：L1/L2/L3-local。

标签/优先级只作软先验：先保候选，再由 agent 按问题领域、目录、版次、可读性做最终筛查；不要用单一标签硬砍导致漏源。

### 4.5 获取

- 本地已有：直接用，登记文件；
- 官方公开：登记 L1；
- 图书馆/购买：获权后登记 L2；
- 用户自备本地来源：由用户确认，按本地许可登记，不批量、不再分发；
- 不绕登录/付费墙/robots。

### 4.6 索引与回填

1. 探测文本层/书签；
2. 有文本层：抽 TOC/章节；
3. 书籍无文本层：按 `source-processing.md` §0.1 先整本定位 OCR，用同一文本找目录；非书籍仍只渲染目录/版权页，OCR只定位；低置信/复杂版式走视觉；
4. **没有 TOC**：按 `source-processing.md` §13 用 outline/标题检测/running header/版权页/外部目录/视觉/人工，标 `toc_method`；
5. 在本地索引目录（路径由本地实现决定）建 `<source_id>.toc.jsonl` + `.segments.jsonl`；T2 skeleton 必须有 `pdf_page`/`anchor`，summary 按需再补；
6. 生成 source_ref，带 page/section；
7. need 关闭，记录用了哪本/哪页。

完整索引/OCR/视觉/验收规则以 `source-processing.md` v1.2 为准；本节只写编排（书籍入库整本定位OCR例外见其§0.1）。

### 4.7 库内 gap → 外部发现

当本地 T1/T2/T3 检索不到、或只有 `candidate-only`/`source_gap`：

```text
本地问题
→ T1/T2/T3 多路召回
→ 无有效候选
→ 写 source_gap（问题/已查书/失败原因/需要的类型）
→ 外部发现
→ 候选评估
→ 用户确认获取
→ 登记/ID
→ T1/T2 skeleton
→ 按需读页
→ source_ref
```

规则：

1. 先本地，后外部；不把“本地没有”直接当“没有源”；
2. `source_gap` 必须带：问题、已查本地源、失败原因（无书/无章/无页/无权限）、需要的类型/语言/年份；
3. 外部发现按 `source-intake` 的渠道/robots/许可规则；
4. 候选仍用软评分（权威/领域/覆盖/版次/可得性），不自动购买/下载；
5. 用户确认后才 acquire；标准走官方；
6. 新源入库后只做 T1/T2 skeleton；读页按需，不因“补源”读整本（书籍入库按 `source-processing.md` §0.1 的定位 OCR 例外）；
7. 回填 `source_ref`，并把原 gap 关闭或标 `deferred`；
8. 无合适源 → `gap`/`deferred`，不硬答。

## 5. 自动/人工边界

| 动作 | 自动 | 人工 |
|---|---|---|
| 本地索引检索 | 是 | — |
| 抓官方公开页 | robots 允许、低频 | 例外审批 |
| 候选排序 | 是 | 用户选 |
| 购买/借阅 | 否 | 是 |
| OCR/目录索引 | 是（标 confidence） | 目录 OCR 必须审查；低置信/复杂版式走视觉 |
| 引用回填 | 索引登记后 | 争议时复核 |

**不自动**：批量抓站、绕 robots、使用用户账号密码、下载盗版仓库整本。

## 6. 频控与合规

- 先读 robots；`Disallow: /` → 不自动，手动/浏览器；
- 同一站点串行，间隔 ≥2s；
- 单次 ≤30 请求，超了分批；
- 本地自备来源由用户触发；不批量；
- 不保存账号密码；不共享凭据；
- 所有抓取写日志；被挡/429/403 记录并停止。

### 6.1 网络通道

- 默认直连；用户已有的合法网络通道可用于本地获取；
- 不用于绕 robots、登录、付费墙、封禁或做代理池/IP 轮换；
- 不保存账号、密码或代理凭据；
- 获取失败标 `blocked`，不无限重试。

## 7. 语言与版次

- 批量内容只收**中文正文**；英文只做参考/发现；
- 中文译本可接受，但核译者/版次/出版社；
- 新版未得时旧版只能参考，不能替代新版页码/条款；
- 旧版需标 `edition_gap`。

## 8. 与 UI/模块的接口（草案）

模块：

- 创建 `source_need`；
- 查询 `source_ref`；
- 显示 `source_gap`/候选，不静默下载。

Workbench：

- 候选列表/来源抽屉；
- 显示 `need_id / 语言 / 版本 / 可得性 / 成本`；
- 用户选择后触发 acquire；
- 索引完成后显示 `page/section`。

后续可做：

- `GET /api/sources/needs`；
- `POST /api/sources/candidates/{id}/decision`；

## 9. 验收

一个 need 必须能追溯：

```text
question → need → candidate(s) → decision → file → TOC → source_ref(page)
```

没有这条链，不算“来源已解决”。

指标：

- 本地命中率；
- need 关闭时间；
- 候选→获取转化；
- OCR/索引成功率；
- 旧版/英文被误用次数（应为 0）。

## 10. 与现有流程的关系

- `source-intake.md`：许可、抓取、文件登记仍按它；
- `source-processing.md`：TOC/segments/source_ref 仍按它；
- 本文件只补“需求→发现→决策→获取→回填”的编排；
- 旧 `source-inventory` 已并入 `source-intake.md` §6，只做清单，不再当选书流程。

## 11. 默认规则（v1.0）

以下为默认；用户可逐项覆盖，覆盖要记录原因/范围。

1. **触发**：用户问题或模块显式 `source_need`；不自动下载，不自动购买。
2. **候选数量**：默认 3–5 个；少于 3 个写 `no_candidate`/`gap`；超过 5 个只在不同版本/不同渠道确实互补时。
3. **购买/借阅**：必须用户确认；库不自动下单、不自动借阅。
4. **用户自备来源**：由用户确认；不预授权批量下载；L3-local，raw 不入 git、不分发。
5. **中文译本**：记录译者/出版社/版次；三者不明标 `provisional`，不冒充原书。
6. **旧版回填**：只作参考，不替代现行版；必须有 `edition_gap`，并优先现行版。

这些规则不改变 source-intake 的许可/抓取边界。
