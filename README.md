# workbench

个人知识工作台的公开基础仓库。

本仓库分阶段发布。当前是**根目录骨架版本**：只包含 README 和与真实工作区一致的空目录结构；顶层设计、规范正文和数据边界文件会在脱敏后分批加入。

## 根目录结构

```text
archive/      冷存：项目/会话归档
dev/          临时讨论、测试数据、开发构建
external/     外部源（公开仓库只留空结构）
inbox/        待归档候选
internal/     内部工作状态、会话与报告
projects/     活跃项目
system/       配置、规范、模板、基础设施
tools/        工具入口
tmp/          可清空临时区
.trash/       回收站（公开仓库只留空结构）
```

`system/` 下预先保留：

```text
system/config/    公共配置
system/lib/       通用实现
system/modules/   模块
system/spec/      公共规范
system/log/       运行日志
system/index/     可重建索引
```

空目录用 `.gitkeep` 占位。

`system/log` 是运行日志、`system/index` 是可重建索引；公开仓库只保留空目录，内容由 `.gitignore` 排除。`.github` 不是必需项，当前已移除，等真正需要 Actions 再加。

## 公开 / 私有边界

公开仓库只放：

- 根目录结构；
- README、公共设计与规范；
- 通用 schema、模板和工具入口。

不包含：

- 私有记录、个人数据或用户画像；
- 原始文件、页图或长摘录；
- 具体项目领域、供应商数据、内部路径或私有书源；
- 运行时的 records、sessions、日志和回收站内容。

私有数据通过独立 overlay/指针注入，不进入本仓库历史。

## 当前状态

- 根目录骨架：已初始化；
- 顶层设计：待脱敏后发布；
- public specs：待脱敏后迁入 `system/spec`；
- 私有 overlay 方案：后续确定。

## 新设备初始化

```text
git clone <repo>
→ 配置私有 overlay/pointer（可选）
→ 运行工作台；无私有数据时显示空态和模板
```

公开仓库本身不包含业务数据，clone 后即可验证目录初始化和空态。
