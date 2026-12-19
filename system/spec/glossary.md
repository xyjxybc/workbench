# 公共术语与边界（glossary）

`2026-12-19` · v0.2 · 只统一名称与边界；规则正文仍由各自规范定义。

## 1. 对象

| 名称 | 是什么 | 不是什么 |
|---|---|---|
| **Personal Workbench** | 单用户、本机私有、由 Agent 长期协作的个人工作台 | 不是云服务、多人协作平台或固定用途产品 |
| **Assistant（Agent）** | 理解请求、调用工具/模块、组织结果的协作代理 | 不拥有持久化业务数据，不替代本地记录 |
| **Source subsystem** | 外部源的许可、登记、加工、索引、检索、证据与工作区 | 不是模块，也不是“所有文件”本身 |
| **Internal source** | 使用者的会话/报告/反馈等本地私有历史；本仓库只说明处理边界 | 不是外部源，不是公共数据，也不是用户上下文 |
| **Module** | 可复用能力的契约、输入输出与数据落位 | 不是领域实例或个人数据包 |
| **local records** | 本地私有的个人运行数据与反馈 | 不进入公共仓库 |
| **user-context** | 跨模块的个人事实、偏好、目标与约束；本地私有 | 不是运行历史流水；本仓库不定义或发布其 schema/值 |
| **public / private** | public=可公开的通用结构/规则；private=本机个人数据、私有配置与本库治理 | public 不等于“system 目录”；private 也不等于“只能在 internal” |

## 2. 来源轴（不能混成一个分数）

| 前缀 | 含义 | 取值/说明 | 规范 |
|---|---|---|---|
| `license:` | 许可/可得性 | L1 / L2 / L3-local / unknown | `source-intake.md`、`source-grading.md` |
| `authority:` | 内容权威度 | S–G 的权威分级须带依据 | `source-grading.md` |
| `depth:` | 加工深度 | T0–T5 | `source-grading.md` / `source-processing.md` |
| `priority:` | 处理优先级 | P1–P8 | `source-grading.md` |
| `source-layer:` | 来源加工/消费位置 | L0 采集 / L1 加工 / L2 消费 | `source-processing.md` |
| `admission-layer:` | 外部源准入门槛 | L0 登记 / L1 准入 / L2 引用 | `source-admission.md` |
| `retrieval-fallback:` | 检索放宽阶梯 | L0 锚点+修饰+域 / L1 只留锚点 / L2 领域+意图 / L3 书级 / L4 source_gap | `source-retrieval-plan.md` |

许可决定“能不能留/分发”，权威决定“多大程度上信”，深度决定“要做到多细”；它们不能互相换算。

## 3. 内部源层名

`LR0 SOURCE`（原始会话）/ `LR0R REPORT`（报告原文，agent判断） / `LR1 TRANSCRIPT`（转写） / `LR2 CLEAN`（清洗） / `LR3 UNITS`（最小单元+report passage） / `LR4 DRAFT/HISTORY`（手工事件草案、HistoryCall）。

这些是内部源处理层名，**不是 license/source-layer 数值轴**，不参与跨轴比较；公共仓库不提供实际存储位置或实现。

## 4. 其它术语

- **profile**：本仓库中只指本地领域/配置/适配器配置；不是用户个人上下文，也不是运行时账号 profile。
- **locator**：能回到来源具体位置的定位符（页/段/时间/锚点等）；没有 locator 的条目不能作为可引用证据。
- **created_via**：创建来源的正证据（user/workbench/unknown）；不能与运行时会话 origin 混同，也不能由时间推断。
- **HistoryCall**：只读的“历史调用”结果/过程；不是结论，不自动写状态。

## 5. 公共边界

本仓库只发布通用架构、规则/接口与处理逻辑说明。真实数据、个人上下文、内部源记录、会话、报告、反馈、本地路径配置、具体领域/来源以及可执行实现都不在此。引用本仓库不等于取得任何本地数据的发布权。
