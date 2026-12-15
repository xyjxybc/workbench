# 检索错误处理策略（v1）

> 目标：出错时**不猜、不硬答、不污染缓存**。  
> 只加状态/拒绝，不建新检索服务、不建向量/全文。

## 1. 状态

| 状态 | 触发 | 处理 | 缓存 |
|---|---|---|---|
| `no_candidate` | candidates 空 | 换同义/领域词再试 1 次；仍空 → 答“没有直接源” | 不缓存 |
| `ambiguous` | 2–3 个候选都合理 | 列候选差异，不强行单选；问用户/回源后再定 | 不缓存为单结论 |
| `wrong_candidate` | 语义/源检查发现选错 | 标记 rejected；最多换 1 个候选 | `rejected`，get 默认过滤 |
| `source_pending` | 候选对，但源缺页/OCR 不可读 | 标 pending；不答结论 | 不缓存 |
| `no_direct` | 候选相关，但源没有直接条款 | 明确说“没有直接依据”，可给候选/相关条款 | 不缓存结论 |
| `version_mismatch` | 查询版本 ≠ 源版本 | 返回当前版本 + 版本差异提示；不冒充查询版本 | 可缓存，带 caveat |
| `stale` | 源/条款/缓存过期 | 不返回旧结论；回源刷新 | `stale`，get 默认过滤 |
| `verified` | 页图/条款核过 | 可作结论 | `verified` |
| `provisional` | 已回源但未页核 | 可作线索，带警告 | `provisional` |

## 2. 错误路径

```text
candidates 空
  → 归一/同义词重试一次
  → 仍空：no_candidate（不返回最近标准）

候选有，但不确定
  → 列 2–3 个差异
  → 不合并成一个答案

候选选错 / 源不对
  → rejected
  → 最多换一个候选
  → 仍不对：no_direct

源缺/OCR 不可读
  → source_pending
  → 不缓存结论

版本不匹配
  → 当前版本 + 差异
  → 不用“2024 版”替 2017 版
```

## 3. 硬规则

1. **no_candidate 不返回最近标准**；宽词命中不等于答案。
2. **wrong_candidate 不进 cache 结论**；标 `rejected`，默认不返回。
3. **source_pending/no_direct 不缓存为 verified**。
4. **stale 默认不返回**；需回源刷新。
5. **ambiguous 不硬合并**；给差异，不假装唯一。
6. **版本只认源标称**；当前标准 + caveat，不能冒充新版本。
7. 错误也要留痕；至少记在 cache/notes 或审计记录。

## 4. 成本/收益

- 状态/过滤实现由本地工具完成。
- 不建日志服务/向量/全文；错误分支靠 agent 规则 + cache 状态。
- 成本很低；收益是**不把错误答案当结论**。
- 错误处理本身不能修复召回缺口；召回仍靠 candidates/语义层。

## 5. 外部行为

- `rejected`/`stale` 默认不返回；
- no_candidate 作为结构化状态返回；
- ambiguous/version/source_pending 由流程判断，不是自动阈值；
- 错误记录写入 cache notes 或审计记录。
