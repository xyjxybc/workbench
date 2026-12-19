# Changelog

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
