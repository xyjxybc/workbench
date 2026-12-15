# 外部源清单 Schema v1.2

`2026-12-14` · 通用清单，不绑定书籍；书籍/标准/图片/视频/网页/数据集共用主体字段，类型差异放 `attributes`。

## 1. 主体字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `source_id` | string | 是 | SRC-*/STD-*/VID-* 等稳定 ID |
| `source_type` | enum | 是 | book/standard/image/video/audio/web/dataset/course/paper |
| `title` | string | 是 | 标题 |
| `original_name` | string | 是 | 原始文件名 |
| `creator` | string | 否 | 作者/讲者/机构 |
| `publisher` | string | 否 | 出版社/发布方 |
| `year` | int/null | 否 | 出版/发布年 |
| `edition` | string | 否 | 版次/卷次 |
| `language` | string | 否 | zh/en/... |
| `set_id` | string | 否 | 套书/合集 |
| `volume` | string | 否 | 上/下/第N册 |
| `pages` | int/null | 否 | 书/文档页数 |
| `duration_sec` | number/null | 否 | 音视频时长 |
| `format` | string | 否 | pdf/epub/mp4/png/... |
| `mime` | string | 否 | MIME |
| `bytes` | int | 是 | 字节数 |
| `sha256` | string | 是 | 内容指纹 |
| `license_class` | enum | 是 | L1/L2/L3-local/unknown |
| `provenance` | string | 是 | local-self-owned/... |
| `source_path` | string | 是 | 采集时的相对路径 |
| `raw_path` | string | 是 | 库内 raw 路径 |
| `url` | string/null | 否 | 原始 URL |
| `batch` | string | 否 | 批次 |
| `authority_grade` | enum | 是 | S–G |
| `authority_role` | enum | 否 | authoritative/temporary-substitute/reference/gap |
| `authority_basis` | enum | 新源必填 | law-regulation/formal-standard/institutional-handbook/official-textbook/peer-reviewed/vendor-manual/industry-whitepaper/general-reading |
| `authority_evidence` | array | 新源必填 | 至少 1 条：{type,url,claim,checked_at}；写明“为什么是这档” |
| `authority_status` | enum | 否 | verified/metadata-verified/unverified/stale/legacy-missing |
| `authority_confidence` | enum | 否 | high/medium-high/medium/low |
| `authority_scope` | array | 否 | 适用领域/用途，如 example.domain；不替代 domain_tags |
| `authority_verified_at` | date | 否 | 证据核对日期 |
| `authority_verified_by` | enum | 否 | agent/user |
| `authority_notes` | string | 否 | “手册权威≠标准强制力”等边界 |
| `temporary_until` | date/null | 否 | 临时替代复核日期 |
| `replacement_needed` | bool | 否 | 是否需要后续换源 |
| `temporary_reason` | string | 否 | 临时替代原因 |
| `domain_tags` | array | 是 | 领域多标签 |
| `priority` | enum | 是 | P1–P8 |
| `selection_status` | enum | 是 | selected/parked/incomplete/rejected/retired |
| `status` | enum | 否 | registered/active/retired/recycled |
| `year_status` | enum | 否 | 2010+/pre-2010/unknown/exception |
| `index_types` | array | 否 | toc/chapter/region/time/anchor/schema/figure |
| `t1_status` | enum | 否 | pending/outline/text-toc/epub-toc/toc-page-only/toc-structured/error/retired |
| `toc_method` | enum | 否 | outline/text/ocr/vision/external/manual/agent/unknown |
| `t2_status` | enum | 否 | none/skeleton/summary/verified/thin/blocked |
| `t2_summary_status` | enum | 否 | title-only/content/none |
| `t3_status` | enum | 否 | none/skeleton/verified |
| `processing_depth` | enum | 否 | T0/T1/T2/T3/T4/T5 |
| `agent_reviewed` | bool | 否 | Agent 是否复核 |
| `active` | bool | 是 | 是否当前 active |
| `retire_reason` | string | 否 | 退役原因 |
| `note` | string | 否 | 说明 |
| `attributes` | object | 否 | 类型专属字段 |

## 2. 类型专属 attributes

```json
{
  "video": {"width":1920,"height":1080,"fps":25,"transcript_status":"none","keyframe_count":0},
  "image": {"width":3000,"height":2000,"region_index":"pending","caption":""},
  "web": {"snapshot_at":"...","anchors":[]},
  "dataset": {"schema":[],"rows":null},
  "book": {"text_layer":true,"volume":"上"}
}
```

## 3. 原则

- 先有字段，再做外壳/视图；不要先做 UI 再补字段。
- 任何源至少 `source_id/source_type/title/sha256/license_class/source_path/raw_path/active`。
- `locator` 属于 index/source_ref 条目，不是 catalog 主体字段；没 locator 的条目不得进 active 索引；没 `source_path/raw_path` 不算可追溯。
- 字段可扩，不删旧字段；新类型加 `attributes`，不另造一套 manifest。
- 旧 `manifest.jsonl` 仍事实源；`source-catalog.jsonl` 是投影/外壳，可重建。
