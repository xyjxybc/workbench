# 外部源准入门槛 v1.0

> **v0.3.0（2026-12-24）起**：新增 `source-subsystem.md`。其中关于候选/登记/加工/active/引用核验的生命周期与用途资格边界，如与本文旧表述冲突，以总纲为准；旧文仍待后续继续整合。

`2026-12-14` · 适用于书、标准、图片、视频、网页、数据集进入 `external` 库和 active 索引。  
目标：避免残卷/样章被当成正式书；也避免把“有目录”当唯一门槛。

## 1. 三层门槛

```text
L0 登记门槛：文件/许可/哈希/元数据完整
L1 准入门槛：完整性 + 结构索引可用
L2 引用门槛：locator + 页图/核验
```

当前阶段 T1 只到 L1；L2 由 T2 处理。

## 2. L0 登记

- 文件存在，sha256/bytes/格式可读；
- license_class/provenance 明确；L3-local raw 不入 git；
- manifest/registry 有 `source_path/original_name/raw_path`；
- 缺任何一项 → 不登记。

## 3. L1 准入门槛

### 3.1 完整性

必须查：

- 页数是否与版次/上下册/套书匹配；
- 是否有版权页、前言、目录、正文、末页/附录；
- 末页是否突然截断、页码是否连续；
- 文件是否只有样章/试读/封面；
- 与同版/上下册对比页数。

不能只按文件大小判断。  
**页数明显低于同版/套书、或正文突然结束 → `incomplete`，不 active。**

### 3.2 结构索引

- 书/标准：TOC/条款索引 structured，title + page；
- 无 TOC：Agent 标题/running header/图注/外部目录建索引；
- 图片/视频/网页/数据集：按 `source-index-model.md` 的 region/time/anchor/schema；
- 只有目录页 → `toc-page-only`，parked，不 active；
- 上下册：允许页码各自从 1 开始；记 `set_id/volume`，不要求跨册连续。

### 3.3 上下册/套书

- 每册独立 ID，不合并；
- `set_id` 连接同套；
- `volume`/`edition` 明确；
- 目录页码是册内页码，不套全套页码；
- 缺册时标 `set_incomplete`，不冒充完整。

## 4. 准入状态

| 状态 | 含义 |
|---|---|
| `active` | L1 通过，进 active 索引 |
| `parked` | 文件在、结构未通过；不对外当可用 |
| `incomplete` | 残卷/样章；不 active，可退役/回收 |
| `retired` | 退役；按 source-id-lifecycle |

## 5. 残卷判定

满足任一条即 `incomplete`：

- 只有封面/目录/样章；
- 页数明显低于同版；
- 末页无结尾/版权页缺失；
- 章节数与已知版次严重不符；
- 用户确认是残卷。

示例：疑似样章、内容不足以视为完整源；经确认退役。

## 6. 与其它规范

- 许可/登记：`source-intake.md`；
- 索引：`source-index-model.md` / `source-processing.md`；
- ID 退役/回收：`source-id-lifecycle.md`；
- 定档：`source-grading.md`。

## 7. 禁止

- 只按文件名/大小自动 active；
- 把“有目录页”当 structured；
- 上下册强行用同一页码；
- 残卷先 active 后再说；
- 无登记记录的文件不入库。

## 8. 选书质量初筛（并入原 `source-selection.md` v1.2，v0.3.0 起）

原 `source-selection.md` 的质量筛选项并入本节；本节只回答书的**质量／完整／结构**，发现、身份与用途资格仍按对应规范与领域 profile 处理，不另设登记顺序。

### 8.1 时间参考线

- 大致优先最近 16 年出版/修订的书：`min_year = current_year - 16`；以版权页/CIP/版次年份为准，重印年份不算新版。
- 16 年不是硬门槛；当前需求、具体用途、经典工具书可突破，标 `exception:user`/`exception:need`。年份未知先 `parked`，用户明确说保留则不因年份砍。

### 8.2 完整性、版本重复与格式

- 丛书带“上/下/册/卷/第X册”的必须成套；缺册/残卷/样章/试读 → `incomplete`，不 active，并先告诉用户缺哪册。页数明显低于同版先核，不自动 active。
- 同书名/同版次的多份扫描不是多版本：保留质量最好的一份，其余 `duplicate`；不同版次按 `edition_gap`；同 sha 按 ID 生命周期处理。
- 格式优先级（参考，不是自动硬门）：结构化文本/EPUB > 可 OCR 的结构化扫描 > 图片型扫描/拍照 > 纯图片。图片型默认 `parked`，清晰可读、可建索引的经用户确认可入库；纯图片按图号/区域索引，不能当普通书 T1。不能只按文件大小判断质量。
- 没有用户确认不自动 `rejected`/`retired`；不能只按文件大小判断质量。
- 旧/档低书若为当前唯一可用来源，可向用户提议 `temporary-substitute`；确认后引用标“临时替代依据”，找到合适源后替换，旧书降为 `reference`。不能凑数把低档书直接当权威。

### 8.3 目录形态与过渡词

不要求“第一章/第二章”格式；数字章节、A/B/C、项目/任务、课题、图号/图集号、无目录但可用正文标题/running header/图注均可。能建出 **title + locator** 即视为 T1 结构；编号体系不标准不是拒绝理由。

原选书流程的 `selected/parked/incomplete/rejected/retired` 是质量筛选词：`selected` 只表示该阶段通过、可进入后续初筛/L0流程，**不等于**生命周期 `active`。生命周期状态统一按 §4；`rejected` 不自动等于已登记源退役。
