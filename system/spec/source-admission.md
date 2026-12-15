# 外部源准入门槛 v1.0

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

示例：疑似样章、内容不足以视为完整源；已按用户确认退役。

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
