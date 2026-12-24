# 外部源 ID 生命周期与编号回收 v1.0

> **v0.3.0（2026-12-24）起**：新增 `source-subsystem.md` 通用总纲。候选与登记后状态的自下而上顺序如与本文旧表述冲突，以总纲为准；旧文仍待后续继续整合。

`2026-12-14` · 适用于 `SRC-*`、`STD-*` 及后续外部源 ID。  
目标：ID 是入库后的唯一身份，但**退役/坏源的编号不能悄悄复用**。

## 1. 状态

```text
registered  → active → retired
                 ↘ recycled（仅软退役）
```

| 状态 | 含义 |
|---|---|
| `registered` | 已登记，尚未通过 T1/验收 |
| `active` | 有可用索引，进入当前库 |
| `retired` | 退役：错误/残卷/重复/不再使用 |
| `recycled` | 编号被回收后重新分配给新源（仅软退役） |

## 2. 原则

1. **active ID 不可变**；不得把一个 active 源的 ID 改给另一个源。
2. **退役不等于删除**：manifest 行保留，`status=retired`，记 `retired_at/reason`、旧 sha；原文按回收站/许可处理，不静默覆盖。
3. **有引用的 ID 永不回收**：只要存在 T2/source_ref/events/报告引用，标 `hard-retired`，编号永久保留。
4. **软退役可回收**：登记后从未 active、无索引、无 source_ref、无外部引用，经用户确认后可回收。
5. **回收必须留旧账**：旧行保留，写 `recycled_from/recycled_at/generation`；新行同 ID、`generation+1`。
6. **默认不回收**：优先给新源新 ID；只有用户明确要求“回收这个编号”才做。
7. **标准同样适用**：本规范 §8 的“active/cited ID 不重置”优先；只有软退役标准可回收。

## 3. 退役判定

| 情况 | 处理 |
|---|---|
| 残卷/样章/缺页，无法补全 | `retired`；有引用 → hard；无引用 → soft candidate |
| 精确重复 | 保留主记录；重复行 `retired/duplicate`，编号不复用 |
| 旧版被新版替代 | 不退役；标 `reference/edition_gap`，主版本用新版 |
| 错误登记（标题/文件错） | 未 active → soft candidate；已 active → hard |
| 用户明确不要 | `retired`；按引用情况 hard/soft |

## 4. 回收流程

1. 用户确认“退役并回收编号”；
2. 检查：无 active 索引、无 source_ref、无 events/报告引用；
3. 旧行写 `status=retired`、`retired_at`、`reason`、`old_sha256`、`recyclable=true`；
4. 在本地 records 写 ID 回收审计日志（具体路径由本地实现决定）：
   ```json
   {"id":"SRC-EXAMPLE-001","old_sha256":"...","retired_at":"...","recycled_at":"...","generation":2,"new_sha256":"...","approved_by":"user","reason":"residual"}
   ```
5. 新源用同 ID，`generation=2`、`recycled_from=1`；
6. active 视图只显示最新 generation；旧 generation 只可审计，不作为引用；
7. 有引用则停止，改发新 ID。

## 5. 与现有规则

- `source-intake.md`：登记/许可/raw 只读；
- 本规范 §8：标准 ID 稳定；本规范只允许 soft-retired 标准回收；
- `source-processing.md`：T1/T2 状态；退役源不参与索引；
- `source-grading.md`：退役不影响权威档。

## 6. 示例（合成）

`SRC-EXAMPLE-001`：假定为残卷，无 active 索引、无 source_ref、无外部引用，用户确认可 soft-retire；旧记录保留，编号 `available-for-reuse`，generation 1。若已有引用，则转 `hard-retired`，编号不重用。

## 7. 禁止

- 不删 manifest 行；
- 不覆盖旧 raw；
- 不把 hard-retired ID 给新源；
- 不在无审计日志时改 ID；
- 不批量回收。

## 8. 标准 ID 专则（并入原 `standard-id-policy.md`，v0.3.0 起）

- **ID 是稳定键，不是标准有效性**：不重置，只做 canonical 映射。标准被代替/废止不改原 ID。
- **同一 `std_no` 默认拒绝再次登记**；确需保留重复时，须显式允许并记原因。新增前查 `std_no` + 版本 + sha + 替代关系。
- **重复记录不删**：重复行保留并写 `canonical_id` 指向主记录，当前视图隐藏重复行；不要为了连续编号迁移既有 ID。
- 当前核心视图只列 canonical 记录；候选、草案、无全文等非现行记录不混入当前核心清单。重复记录不能算标准作废；`metadata-only` 只表示没有全文，不是标准失效。编号空洞不是错误。

### 8.1 标准记录状态词（不是来源生命周期状态）

| 状态 | 含义 |
|---|---|
| `candidate` | 只登记题录，未取全文 |
| `fetched` | 文件已入库 |
| `approved` | 用户批准，可用于能力/结论 |
| `duplicate` | 同标准/同版重复；用 `canonical_id` 指向正式记录 |
| `draft` | 草案/征求意见，不按正式标准引用 |
| `metadata-only` | 官方不提供全文，仅题录 |
| `retired` | 标准被代替/废止（标准状态，不是删除 ID） |

具体编号/账本由本地元数据维护，不写入公共规范。
