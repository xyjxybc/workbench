# Changelog

## 0.3.0 — 2026-12-24

- accepted public CR: `system/spec/changes/CR-20261224-03-public-v0.3-learning-module.md`；
- 新增 `system/spec/study-module-design-standard-v0.1.md`（《学习模块设计规范 v0.1》）：首个只谈一个模块的抽象设计规范。它覆盖学习对象/职责、学习回合、证据→状态、教学优先、候选与决定理由、学习包与检查、问题库/节点参考、AI/用户/系统边界、事件与纠正、UI 语义和验收矩阵；不包含具体领域、真实数据、接口/schema 或可执行实现，也不承诺已有可运行的产品。
- 正式纳入 2026-12-22/23 的外部源增量：
  - 新增公共投影 `source-subsystem.md`（外部源子系统通用总纲：来源/证据关系、候选、用途资格、生命周期与最小需求流程；不含具体领域或真实源）与 `source-learning-profile.md`（学习领域外部源特化示例，去具体领域/渠道/日期）；
  - `source-id-lifecycle.md` §8：同一 `std_no` 默认拒绝再登记、重复记录保留并写 `canonical_id`、新增前查版本/sha/替代关系、当前核心视图排除候选/草案/无全文；状态词 `approved` 指用户批准；
  - `source-admission.md` §8：选书质量护栏（缺册先说明缺哪册；页数明显低于同版先核不自动 active；无用户确认不自动 rejected/retired；目录编号体系不标准不是拒绝理由）；
  - 保守合并重复规范：`standard-id-policy.md`→`source-id-lifecycle.md` §8，`source-selection.md`→`source-admission.md` §8，`source-inventory.md`→`source-intake.md` §6，旧路径留短重定向；`source-subsystem.md` 的私有编号前缀残留改为通用“正式来源号/标准号”。
- 文档内的“未发布增量”改记入本版；公开 HEAD 仍只含通用规范与概念边界，源代码、schema、真实用户数据与私有领域实例不在本版。本版不新增机器接口承诺。

## 0.2.0 — 2026-12-19

- accepted public CR: `CR-20261216-02-public-v0.2-architecture.md`；
- 明确 Personal Workbench 定位：单用户、本机私有、Agent 长期协作、不预设用途；加入判断力/验收力的方向性说明与 6–12 个月浅层“历史调用”阶段目标（非交付承诺）；
- 细化 README：补充定位缘由、设计主线、建议阅读路径、公开边界、版本与反馈；明确无 LICENSE 不等于开源授权；
- 顶层架构：Assistant、Workbench、Modules、Source subsystem、local records 与 public/private 边界；
- 来源规范补强：书籍入库“文本层/定位 OCR → 全本目录页探查 → TOC → 定位”的通用流程、集中 OCR 范围例外及 `render-only` 只属页缓存账、非证据的边界；去个人化公共投影（非私有库整目录复制）；
- 新增公共 `glossary.md`（术语与轴）与 `internal-source.md`（内部源概念范围/层模型，不含数据、实际路径或接口实现承诺）；
- v0.1.0 的公开历史保留，不重写；其中保留早期示例用语和旧布局示意，不代表当前规范。v0.2.0 清理的是当前 HEAD 的旧内部布局示意与具体领域示例。无 LICENSE 文件（不表示开源授权）。

## 0.1.0

- accepted public baseline: `CR-20261215-01-public-spec-v0.1.0.md`;
- public root skeleton: `archive/ dev/ external/ inbox/ internal/ projects/ system/ tools/ tmp/ .trash/`;
- top-level design and public source specs;
- processing logic and interface descriptions (no executable scripts);
- public/private boundary: real data is not included.
