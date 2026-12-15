# 外部源 ID 生命周期与编号回收 v1.0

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
7. **标准同样适用**：`standard-id-policy.md` 的“active/cited ID 不重置”优先；只有软退役标准可回收。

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
4. 写 `internal/records/library/id-recycle-log.jsonl`：
   ```json
   {"id":"SRC-EXAMPLE-001","old_sha256":"...","retired_at":"...","recycled_at":"...","generation":2,"new_sha256":"...","approved_by":"user","reason":"residual"}
   ```
5. 新源用同 ID，`generation=2`、`recycled_from=1`；
6. active 视图只显示最新 generation；旧 generation 只可审计，不作为引用；
7. 有引用则停止，改发新 ID。

## 5. 与现有规则

- `source-intake.md`：登记/许可/raw 只读；
- `standard-id-policy.md`：标准 ID 稳定；本规范只允许 soft-retired 标准回收；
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
