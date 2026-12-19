# 页图/OCR 缓存策略 v1.2

> 原件 PDF 是权威；页图/OCR/视觉结果都是派生件。  
> OCR 成功 ≠ 可信源；页图是否保留按用途，不按“已渲染”保留。

## 1. 三类页图

| 层 | 例子 | 保留 |
|---|---|---|
| E1 证据页 | 已人工/视觉核对；被 cache/claim 引用；表格/模糊页 | **保留**，放本地证据页缓存目录（例如 `external/_derived/<evidence-cache>/<std_id>/<pdf_page>.png`，具体名由本地实现决定） |
| E2 可重算页 | OCR 文本已缓存、quote 可定位、源 hash 未变 | 页图可删；下次需要再渲染 |
| E3 批量渲染 | 一次性 OCR/找页留下的整本页图 | 不长期保留；`tmp` 可清 |

## 2. 判定规则

- OCR 页未做页图/视觉核对：`checked=ocr-probe`，**不能当可信源**；页图先留作核对。
- 做了视觉/人工核对：`checked=page-image`；若该页被 case/cache 引用，保留 E1；否则可归 E2。
- 视觉模型处理并缓存：缓存必须带 `source_sha256`、`pdf_page`、`quote`、`checked`；页图不是必需，但表格/争议页保留 E1。
- 源 PDF/hash 变了：E1/E2 全部 stale；不静默复用。

## 3. 成本/收益

- 渲染：几秒/页，便宜，可重算；
- OCR：CPU/模型成本，较贵；
- 视觉模型：最贵，需缓存结果；
- 存储：E1 证据页通常远小于源文件；**保留 E1 证据页成本很低**，批量 E3 没必要长期留。
- 结论：**保留证据页 + OCR 结果/quote/hash，清批量渲染**；不要为了省空间丢掉可审计证据。

## 4. 工具边界

- 渲染：由本地工具实现（接口约定，不随公共仓库发布）；
- OCR：由本地 OCR 工具实现；
- 页图留 `tmp` 只是临时。
- 后续如需稳定复用：由本地工具实现渲染/OCR 入口，并写 manifest；未做前不要清掉唯一证据页。

## 5. 清理建议

1. 先确认 E1 证据页不再依赖任何可清理的临时目录；
2. 再清批量渲染目录的 E3；
3. 不删除被 cache/claim 引用的页图；
4. OCR 文本/quote/hash 留在 derived 或 cache，不依赖页图。

## 6. 证据页清单

- 目录：本地证据页缓存目录（`<evidence-cache>`，由本地实现决定）
- manifest：`manifest.jsonl`（std_id/pdf_page/printed_page/image_sha256/source_sha256/cache_id/checked）
- 具体页数/ID 由本地 manifest 记录，不写入公共规范。

## 7. 2026-12-14 扩展：书/标准页缓存

原有 E1/E2/E3 规则不变，增加通用页缓存：

- 页图：`<page-cache>/<source_id>/p<page:04d>.png`（位于本地派生缓存，具体前缀由本地实现决定）
- OCR/文本：`<ocr-cache>/<source_id>/`（具体前缀由本地实现决定）
- 缓存账：本地 records 中生成的 `page-cache.jsonl`（具体前缀由本地实现决定）
- 必带：`source_id`、`source_sha256`、`pdf_page`、`image_path`、`image_sha256`、`checked`、`engine`
- `checked=page-image`：已对页图核对；`ocr-probe`：仅 OCR 探针；
- `checked=render-only`（2026-12-19）：按需阅读渲染、只用于定位阅读，属于可重算缓存、不归 E1，不是已核证据；复用同一路径/账本，必须带 source_sha256/pdf_page/image_sha256/engine，命中前校验 source hash + image hash，源变则重渲染。
- 源 hash 变化 → stale，不静默复用；
- 只保留被查询/被引用/证据页（E1/E2），批量 E3 仍只进 tmp；
- 按需试点页窗可保留为 E1；具体源/页由本地记录。
