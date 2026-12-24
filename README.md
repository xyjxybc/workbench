# workbench

**Personal Workbench（个人工作台）** 的公开规范仓库：面向单用户、本机私有、由 Agent 长期协作的个人工作台，不预设用途。

> 当前版本：`0.3.0`（tag：`spec-v0.3.0`，2026-12-24）

这里发布的是**通用架构、边界与处理逻辑**，不是私有库的整目录复制。真实数据、个人上下文、会话/报告、私有资料和可执行实现默认不在这里，clone 后也不能直接运行成产品。

## 为什么有这个库

个人在阅读、研究和与 Agent 协作中会积累来源、问题、反馈与判断。通用知识处理、学习产品和研究工具已经很多，本库不试图重做这些；它只关注一个较窄的问题：

- 让**外部源**的处理过程可追溯、可定位、可回退；
- 让**内部源**（自己的会话、报告、反馈历史）经过清洗、分层与索引，成为可审计的本地历史；
- 在需要时，把外部证据、内部历史和用户上下文放回同一个只读的“历史调用”里，帮助定位与连接，而不是替使用者下结论。

它强调**本地私有、可迁移、可重建、可复核**；这些是设计取向，不是对通用学习能力或产品能力的比较结论。

## 当前阶段与方向

- **长期方向**：把库变成个人想法、阅读、判断与反馈的历史载体；个人判断力与验收能力是方向性目标，尚待度量，**不是当前能力承诺**。
- **当前阶段（6–12 个月，非交付承诺）**：先浅层做到“历史调用”——读一本书、进入新领域或重新处理旧问题时，能调用已有外部源、内部源和用户上下文，帮助定位、连接和内化。
- **当前不做/不承诺**：完整跨模块用户画像；自动生成可靠的全书摘要/标签；向量化全文；全自动下载或发现；由模型自行判断“判断力”或“验收力”；clone 即运行。

## 顶层结构

```text
用户
  ↕
Assistant（Agent）
  ↕
Workbench 壳 / 本地工具
  ├─ Modules（可复用能力）
  ├─ Source subsystem（外部源生命周期）
  └─ local records（个人运行数据与历史，私有）
             ↑
      system/spec/ 公共规范
```

- **Assistant（Agent）**：理解请求、选择模块与来源工具、组织输出；不拥有持久化业务数据，不替代本地记录。
- **Workbench**：本地壳和视图组合层，渲染模块页面与来源工作区；壳不成为业务真源。
- **Modules**：可复用的能力单元；通用定义不固化某个领域或用户状态。首个模块抽象设计规范是 [`study-module-design-standard-v0.1.md`](system/spec/study-module-design-standard-v0.1.md)（学习模块 v0.1）；它是抽象设计说明，不是接口契约、schema 或可执行实现。
- **Source subsystem**：外部源的许可、登记、加工、索引、检索与证据绑定；是一等子系统，不是模块。
- **local records**：个人运行数据、反馈与历史，留在本地私有目录，不进公共仓库。
- **用户上下文（user-context）**：跨模块的个人事实、偏好、目标与约束，本地私有；本仓库只说明边界，不定义或发布其字段、样例或 schema。
- **内部源（internal source）**：自己的会话、报告、反馈等历史。公开版只说明它的公共边界与层模型，不发布记录。

完整职责关系见 [`system/spec/design.md`](system/spec/design.md)。

## 三条设计主线

### 1. 外部源：从原件到可回指的证据

1. 先登记来源、许可/可得性、哈希、权威依据和派生位置；
2. 原件只读；加工、索引、页图/OCR 都是可重建的派生件；
3. 加工按需读取：标题/目录、段落摘要、页级证据分层，locator 必填；
4. 引用必须能回到来源的具体页、段、时间或锚点；OCR/视觉/搜索片段只当探针，不当权威。

书籍类入库在 v0.2 有单独说明：有文本层优先用文本；扫描书可先做**整本定位 OCR**，用同一文本找全本目录，再建 TOC 与定位骨架。OCR 放宽的只是页数/范围/成本上限；它仍非权威、非 canonical 引文，引用仍回原页图。详见 [`source-processing.md`](system/spec/source-processing.md) §0.1。

### 2. 内部源：历史原料是本地私有

- 原始会话、报告、反馈都是本地私有历史，不进本仓库；
- 内部处理分概念层（原始/报告 → 转写 → 清洗 → 最小单元 → 可选的草案/历史调用）；
- 必须区分用户原话、Workbench 插件提示、子 Agent 输出、报告判断；把“用户原话”当事实必须同时有会话创建来源为 user（`created_via=user`）的正证据、且消息为用户直接输入；**只有消息角色为 user 不足**（插件提示也能以 user 角色记录）；
- 公共规则先约定：清洗以规则为主，最小单元和索引保留原始定位；首版可用关键词/元数据检索，不要求向量库，不自动构建事件树或把摘要当结论。这是概念规则，不是已交付运行时的承诺。

公共版的范围与层模型见 [`internal-source.md`](system/spec/internal-source.md)；公共名称与边界见 [`glossary.md`](system/spec/glossary.md)。

### 3. 用户上下文与反馈：私有边界优先

- 用户上下文和反馈历史既不是来源元数据，也不是可公开的规范样例；
- 默认只读、少写入，不把推断当作事实；上下文进入哪次调用由本地策略决定；
- 公共仓库只讨论边界，不收集、不承接、不导出任何使用者的真实数据。

## v0.3.0 主要更新

- 新增 [`学习模块设计规范 v0.1`](system/spec/study-module-design-standard-v0.1.md)：只讲学习模块的**抽象设计**——学习对象与职责、主线回合、证据→状态、教学优先、候选与理由、学习包与检查、问题库与节点参考、AI/用户/系统边界、事件与纠正、UI 语义/颜色/间距、验收矩阵。不是代码或接口文档，不含真实数据、具体领域和私有实现。
- 正式纳入 2026-12-22/23 的外部源增量：`source-subsystem.md` 通用总纲、`source-learning-profile.md` 示例、标准 ID 与选书质量规则、重复规范合并（旧路径留短重定向）。原文件里的“未发布增量”标记现已归入本版。
- 统一 v0.3.0 的版本/README/目录说明。学习模块规范只有设计原则，不代表已经交付可运行的学习产品。

完整变更见 [`CHANGELOG.md`](CHANGELOG.md)，决策见 [`system/spec/changes/CR-20261224-03-public-v0.3-learning-module.md`](system/spec/changes/CR-20261224-03-public-v0.3-learning-module.md)。

## v0.2.0 主要更新

- 重新明确 **Personal Workbench** 的定位、长期方向与 6–12 个月阶段目标（非承诺）；
- 新增公共 [`glossary.md`](system/spec/glossary.md)（术语/轴）与 [`internal-source.md`](system/spec/internal-source.md)（内部源概念边界）；
- 在来源规范中补充书籍入库：文本层优先、扫描书整本定位 OCR → 全本目录页探查 → TOC → 定位；
- 明确 `render-only` 只是页缓存账的阅读渲染标记，不是已核证据，也不属于普通来源引用的 `checked`；
- 清理当前规范中的旧内部布局示意和具体领域示例；公开投影是去个人化子集，不是私有库的整目录复制。

完整变更见 [`CHANGELOG.md`](CHANGELOG.md)，决策见 [`system/spec/changes/CR-20261216-02-public-v0.2-architecture.md`](system/spec/changes/CR-20261216-02-public-v0.2-architecture.md)。

## 怎么读（建议顺序）

1. 本 README 与 [`design.md`](system/spec/design.md)：整体定位、职责、边界；
2. [`glossary.md`](system/spec/glossary.md)：先分清 license、authority、depth、source-layer 等不同轴；
3. 学习模块设计：[`study-module-design-standard-v0.1.md`](system/spec/study-module-design-standard-v0.1.md)；
4. 来源生命周期：`source-intake.md` → `source-grading.md` → `source-admission.md` → `source-processing.md` → `source-index-model.md`；
5. 外部源检索与发现：`retrieval-workflow.md`、`source-retrieval-plan.md`、`source-discovery.md`；
6. 质量与缓存：`ocr-policy.md`、`page-cache-policy.md`、`retrieval-error-policy.md`；
7. 内部源边界：[`internal-source.md`](system/spec/internal-source.md)；
8. 变更与脱敏规则：`system/spec/changes/`、`system/spec/sanitization.md`。

完整目录见 [`system/spec/README.md`](system/spec/README.md)。这些文档是公共逻辑说明，不随仓库发布机器可读 schema、模板文件或可执行脚本；文件名含 `schema` 的文档只是人类可读的字段说明，不是机器接口承诺。

## 公开 / 私有边界

本版当前 HEAD 的规范正文只放：

- 根目录骨架；
- 通用架构、来源子系统规范、接口边界与处理逻辑说明；
- 学习模块的抽象设计规范（只讲原则和边界，不含实现/schema/个人数据）；
- 公共术语、范围与去个人化的内部源边界说明；
- 公共变更记录。

本版当前树不包含：

- 个人上下文、用户画像、偏好与反馈历史；
- 真实数据、records、外部源、原件、页图或长摘录；
- 具体项目/领域、供应商数据、内部路径、账号或私有书源；
- 会话、报告、运行日志和回收站内容；
- 可执行脚本/实现代码（默认）；机器可读 schema、模板文件或实现（本版不发布；相关文档只是可读字段说明）。

**公开可见不等于开源授权**：本仓库没有 LICENSE 文件；除适用平台条款或权利人另行明确许可外，不授予复制、修改或再分发权。复用/分发前请先确认。真实数据由使用者在本地保存，不随仓库发布，也不要求 overlay 或指针。

## 目录

```text
archive/      冷存：项目/会话归档
dev/          临时讨论、测试数据、开发构建
external/     外部源（公开仓库只留空结构）
inbox/        待归档候选
internal/     内部工作状态、会话与报告（公开仓库只留空结构）
projects/     活跃项目
system/       配置、规范、基础设施（规范位于 system/spec/）
tools/        工具入口（公开仓库不发布实现）
tmp/          可清空临时区
.trash/       回收站（公开仓库只留空结构）
```

## 新设备初始化

```text
git clone <repo>
→ 先读 README、design、glossary 和 system/spec/ 里的规范
→ 按本机环境实现或配置工具
→ 需要真实数据时在本地放入标准目录，不提交
```

本仓库只提供规范与骨架：**不承诺 clone 即运行**。可运行界面、工具实现和真实数据由本地维护或另行评审后开源。

## 版本与反馈

- 版本号在 [`VERSION`](VERSION)；每次发布有公共 CR 与 [`CHANGELOG.md`](CHANGELOG.md)；
- 当前标签：`spec-v0.1.0`（来源子系统基线）、`spec-v0.2.0`（上一版）、`spec-v0.3.0`（本版）；
- 已发布的旧 tag 与原历史保留，不重写；旧版本含早期示例用语/旧布局示意，不代表当前规范。最新规范以当前 tag 为准；
- 讨论、纠错和定位反馈请开 issue，并尽量写清：读到哪一节、哪个术语/边界有歧义、希望如何验证。**issue 是公开的**：只写公开章节/术语与期望，不要贴个人上下文、会话/报告、私有路径、原件长摘录或凭据；可用脱敏后的最小复现。
