# 外部源获取与登记规范

> **v0.3.0（2026-12-24）起**：新增 `source-subsystem.md` 通用总纲。候选、取得、L0 登记、加工、active 的生命周期和用途资格边界如与本文旧表述冲突，以总纲为准；旧文仍待后续继续整合。

`2026-12-15` · 适用于 `external/` 下的书、标准、图片、视频、网页、数据集等外部源。

## 0. 边界

- 原件只读；
- 加工件可重建；原件与授权记录不可重建；
- 无源不冒充权威；
- 公开仓库只保存通用规则，不保存具体书源/数据/账号。

## 1. 许可与可得性

| 等级 | 含义 | 处理 |
|---|---|---|
| `L1` | 合法公开/可公开获取 | 可登记公开文件 |
| `L2` | 自有/已购/订阅/赠送 | 登记授权来源；按许可使用 |
| `L3-local` | 用户本机自备/单人使用 | 只做本地登记；raw 不入 git、不再分发 |
| `unknown` | 来源/许可说不清 | 只登记链接/题录，不存文件 |

L1/L2/L3-local 是许可等级，不是权威等级；权威见 `source-grading.md`。

## 2. 获取顺序

1. 本地已有；
2. 官方标准/法规发布机构；
3. 出版社/图书馆/合法购买/借阅；
4. 用户已自备的本地来源；
5. 公开网页/开放资料（只作书签/线索，不把整本盗版/未授权内容入库）。

规则：

- 不绕登录、付费墙、robots 或版权限制；
- 不保存账号、密码、token；
- 不自动购买/自动下载；
- 批量抓取必须单独审批并记录范围；
- 同一站点串行、低频；遇到 429/403 停止并记录。

## 3. 登记

每个源必须有：

```text
source_id
source_type
title
original_name
creator / publisher / year / edition（可得时）
bytes
sha256
license_class
provenance
source_path / raw_path
authority_grade / authority_basis / authority_evidence（新源必填；旧库可标 legacy-missing）
domain_tags
priority
status
```

- `source_id` 稳定；命名/回收见 `source-id-lifecycle.md`；
- `raw_path` 指向只读原件；
- 登记文件与 `manifest` 记录必带哈希；旧哈希保留在审计记录；
- 具体路径/原始文件名/作者等可追溯，但不复制全文；
- 无 locator 的题录不得进入 active 索引。

## 4. 文件与目录

- 公开源：使用库内稳定名；
- L3-local：只在本机登记，raw 不入 git；
- 原始文件不覆盖、不重命名；
- 迁移/归档/删除必须有操作记录；
- 共享副本中不得包含 L3-local 原件或派生全文。

## 5. 与其它规范

- 准入：`source-admission.md`；
- 选书：`source-admission.md` §8；
- 权威：`source-grading.md`；
- 加工：`source-processing.md`；
- 索引：`source-index-model.md`；
- 发现：`source-discovery.md`；
- 页缓存：`page-cache-policy.md`。

## 6. 本地源清单扫描（并入原 `source-inventory.md`，v0.3.0 起）

原 `source-inventory.md` 的只读盘点说明并入本节。工具接口（行为约定）：输入根目录，输出清单 JSONL；可选计算 hash，具体实现由本地工具提供。

输出字段：`path`、`name`、`type`（`video|transcript|document|image|archive|other`）、`ext`、`bytes`、`mtime`、可选 `sha256`。

- 只读 metadata；默认不 hash（大目录更快）；
- 跳过 `.git`、`.trash`、`$RECYCLE.BIN`、`__pycache__`；
- 不联网、不登录、不解析字幕/视频；
- 扫描结果只是清单，不是入库/正式加工；不带权威档/来源优先级，不替代 `source-processing.md` 与 `source-subsystem.md`。
