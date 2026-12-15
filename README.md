# workbench-spec

个人知识工作台的公开规范仓库。

本仓库分阶段发布。当前是**骨架版本**：先展示仓库结构和总体定位，顶层设计与脱敏后的规范内容会在后续批次提交。

## 范围

- 外部源入库、索引与检索规范；
- 工作台壳与模块适配器契约；
- 库级数据边界与版本化规则；
- 公开/私有 profile 接口与模板。

不包含：

- 私有记录、个人数据或用户画像；
- 原始文件、页图或长摘录；
- 具体项目领域、供应商数据、内部路径或私有书源。

## 目录

```text
docs/                 顶层设计（脱敏后发布）
specs/
  source/             外部源生命周期与索引规范
  workbench/          工作台壳与适配器规范
  library/            库级规则
schemas/
  source/             通用外部源 schema
  workbench/          工作台/适配器 schema
templates/
  domain-profile/     领域 profile 模板
  source-candidate/   源候选模板
  module-adapter/     模块适配器模板
changes/              公开变更单
profiles/example/     示例 profile 占位
```

空目录用 `.gitkeep` 占位。

## 当前状态

- 仓库骨架：已就绪；
- 顶层设计：待脱敏后发布；
- source/workbench/library 规范：后续分批脱敏迁入。

## 首次公开提交

首次只包含本 README 和目录结构，先确认公开仓库的呈现方式，再推进正式内容。
