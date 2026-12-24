# 外部源全局定档 v3.1（定稿）

> **v0.3.0（2026-12-24）起**：新 `source-subsystem.md` §5 明确通用层不设全局 `authority_grade` 必填，定档只能是领域政策里的软先验。本文中与此冲突的旧全局表述以总纲为准，仍待后续权威历史清理。

`2026-12-14` · 定稿：全局、可分、可扩展；不把“许可等级”“权威度”“领域”“加工深度”“优先级”混成一个数。权威只 8 档。

## 1. 先纠正

现有 **L1 / L2 / L3-local** 是**许可/可得性等级**，不是权威等级：

- L1 = 合法公开/可公开获取；
- L2 = 自有/已购/订阅/赠送；
- L3-local = 本机自备/单人使用，raw 不入 git、不再分发。
- unknown = 来源/许可说不清；只登记链接/题录，不存文件。

所以：L3-local 的权威手册仍是 B；L1 的厂商白皮书仍是 F；L2 的考试书仍是 D。

## 2. 五个轴

| 轴 | 取值 | 说明 |
|---|---|---|
| 许可/可得性 | `L1` / `L2` / `L3-local` / `unknown` | 能不能存、能不能分发 |
| 权威度 | `S`–`G`（8 档） | 内容权威层级 |
| 领域 | 多标签（见 §4） | 讲的是哪个领域，不是“回答哪类问题” |
| 加工深度 | `T0`–`T5` | 元数据→目录→分段→术语→页核→结构化 |
| 优先级 | `P1`–`P8`（8 档） | 先处理谁，不是权威 |

另记：`language`、`edition`/`current`、`scope`、`checked`、`license_note`。

组合写法：

```text
L3 / B / example.domain+example.domain / T2 / P1
```

## 3. 权威度 S–G（8 档）

| 档 | 定义 | 例子 |
|---|---|---|
| **S** | 法律、行政法规、具有强制性的规范/条文 | 法律、强制性规范（示例） |
| **A** | 正式国家/行业/地方/团体/国际标准（非强制整体或标准文本；含正式企业标准） | 正式标准/规范（示例） |
| **B** | 国家级/行业级权威手册、官方技术书 | 国家级/行业级手册（示例） |
| **C** | 专业教材、专业书、专业专著、培训教材 | 大学专业教材、行业培训教材、专业专著（示例） |
| **D** | 同行评议论文、权威研究报告、标准解读/官方指南、考试辅导 | 同行评议论文、研究报告、标准解读、考试辅导（示例） |
| **E** | 行业/企业实践文件：白皮书、最佳实践、作业指导书等（非厂商产品资料；正式企业标准归 A） | 协会/企业白皮书、作业指导书（示例） |
| **F** | 厂商手册/产品资料/选型样本 | 厂商产品手册（示例） |
| **G** | 通识/背景/一般读物 | 综述、科普、非专业背景书（示例） |

规则：

- S/A 只能来自正式法规/标准；草案、征求意见稿不得标 S/A。
- B 可作设计数据 primary，但不替代 A 的规范性条款。
- **标准解读/官方指南归 D，不归 C**：它们解释标准，不产生标准，权威不高于专业教材/专业书。
- **同行评议/研究报告归 D，不归 C**：研究证据可支撑原理，但不替代专业教材/手册。
- C/D/E/F/G 不得写成“标准规定/行业必须”。
- 同一本书只给一个主权威档；跨档内容在 L2/source_ref 里注明。
- 英文原版/中文译本原则上保持原书权威档；译本另记译者/版次。

### 3.1 权威必须带证据（2026-12-15 补充）

`authority_grade` 不是“我觉得权威”，必须显式记录：

```json
{
  "authority_grade": "B",
  "authority_basis": "institutional-handbook",
  "authority_evidence": [
    {
      "type": "publisher",
      "url": "https://...",
      "claim": "Example Publisher, 2024, example edition, ISBN ...",
      "checked_at": "2026-12-15"
    }
  ],
  "authority_status": "verified",
  "authority_confidence": "medium-high",
  "authority_scope": ["example.domain", "example.domain"],
  "authority_notes": "B 级手册，不是标准强制力；规范条款需 S/A"
}
```

规则：

- 新入库/候选必须填 `authority_basis` + 至少 1 条 `authority_evidence`；
- 没有证据的“公认权威”“行业公认”一律不算；只能写 `unverified`；
- `metadata-verified` 只表示题录/标准号/ISBN/出版信息已核对；不等于全文/条款已核；
- 证据类型：publisher / library-catalog / official-issuer / opac / standard-database / peer-review / vendor-site；
- 证据必须能打开核对，优先官方出版社/标准发布机构/图书馆 OPAC；
- `authority_grade` 与 `authority_evidence` 不一致时，以证据能支撑的最高档为准；
- 旧库可标 `legacy-missing`，但不能用它对外宣称已验证权威。

## 4. 领域轴（多标签）

领域标签由 profile 定义，可多选；公共规范不固定具体领域清单。

```text
example.domain.*   某个 profile 定义的领域标签
general.*          跨领域的通用标签（可选）
```

- 一个源可挂多个标签；
- 公开规范只规定字段结构，不发布具体领域/项目清单；
- 领域值由本地配置或 profile 提供。
## 5. 加工深度 T0–T5

原 T0–T3 扩展到 6 层；T4/T5 只在需要时做：

| 深度 | 内容 | 默认 |
|---|---|---|
| **T0** | 元数据：source_id/标题/版次/许可/sha256/页数 | 全部 |
| **T1** | 目录/章节/页码映射 | 全部正式源 |
| **T2** | 分段骨架（title+locator+范围）；summary 按需 | 全部正式源（skeleton）；summary 按真实查询 |
| **T3** | 术语/概念/claim 索引 | 按真实 miss |
| **T4** | 页级证据：quote + 页图 + 人工/agent 核对 | 高风险/争议页 |
| **T5** | 结构化抽取：表格/公式/参数/图 | 只对需要的表/页 |

- T0/T1 与 T2 skeleton 是入库默认；T2 summary/T3 verified 按真实查询按需；T4/T5 按高风险/结构化需求。
- T4 是“页核”，不是自动 OCR 完成；T5 不是全库表格化。
- T0–T5 与 source-processing 的 `verified/provisional/ocr-probe` 状态并用。

## 6. 优先级 P1–P8（8 档）

| 档 | 含义 |
|---|---|
| **P1** | 立即核心：当前 profile 主线、当前必需 |
| **P2** | 高优先支撑：权威手册/关键专业书 |
| **P3** | 补缺：直接填 L2 缺口 |
| **P4** | 基础支撑：教材/通用专业书 |
| **P5** | 参考：以后可能用 |
| **P6** | 背景：通识/跨领域 |
| **P7** | 版本剩余/旧版/低质量重复 |
| **P8** | 最低/暂存：长期不用、待淘汰 |

规则：

- 优先级不是权威：P1 可以是 D 教材，P8 可以是 A 标准。

## 7. 引用规则

source_ref 至少带：

```json
{
  "source_id": "...",
  "authority_grade": "S|A|B|C|D|E|F|G",
  "domain_tags": ["example.domain","example.domain"],
  "locator": {"section":"...","pdf_page":null,"printed_page":null,"anchor":null,"time_start":null,"time_end":null,"region":null},
  "depth": "T1|T2|T3|T4|T5",
  "checked": "registered|ocr-probe|ocr-reviewed|visual-probe|page-image|original|verified|asr-probe|needs-vision",
  "agent_reviewed": false
}
```

`checked=render-only` 只属于 `page-cache-policy.md` 的页缓存账（非证据的按需阅读渲染），不是来源记录/引用的 checked 值；引用仍须 `page-image`/`original`/`verified` 等有效核对状态。

- S/A：可用于规范/条款结论；
- B：可用于原理/计算/设计数据，标版次/页码；
- C：用于专业教学/系统原理/专业解释，不写成合规；
- D：用于研究证据/标准解读/考试辅导，不写成行业标准或合规；
- E：用于实践参考，注明“白皮书/最佳实践”；
- F：用于设备特定，不能外推全行业；
- G：只作背景。

### 7.1 临时替代权威

当 S/A/B 级源缺失或难以获得，低档源可在**明确标记**下临时承担“可用依据”，但不能永久冒充权威：

```json
{
  "authority_role": "authoritative|temporary-substitute|reference|gap",
  "temporary_until": "2026-12-31",
  "replacement_needed": true,
  "temporary_reason": "无更新版/原书不可得"
}
```

规则：

1. 先查 S/A/B 和更新版；没有才提临时替代；
2. 用户确认后才标 `temporary-substitute`；
3. 引用时写明“临时替代依据”，不写成“标准规定/行业必须”；
4. 有更新权威源后替换，旧临时源降为 `reference`；
5. 临时替代不改变原权威档；C/D/E/F/G 仍是原档，只是角色临时。

## 8. 典型定档

| 源 | 许可 | 权威 | 领域 | 深度 | 优先级 |
|---|---|---|---|---|---|
| Example Standard | L1 | A | example.domain | T1/T2 | P1 |
| Example Handbook | L3-local | B | example.domain | T2 | P1 |
| Example Vendor Manual | L1/L2 | F | example.domain | T3 | P3 |

上表只是字段示例，不是具体书目/标准清单；真实值记录在私有/本地元数据。
## 9. 落地

- `source-intake.md` 的 L1/L2/L3-local 只作许可等级；
- `source-processing.md` v1.2 的 T0–T5、索引优先、OCR/视觉审查以该文件为准（书籍入库整本定位OCR例外见其§0.1）；
- `source-discovery.md` 候选字段改为 `license_class / authority_grade / domain_tags / processing_depth / priority`；
- 每个已登记源逐本填写；优先处理高优先级源。

## 10. 定稿

1. 权威度：**S + A–G（8 档）**。
2. 领域：由 profile 定义，多标签；公共规范不固定具体清单。
3. 加工深度：T0–T5；T4 页核、T5 结构化按需。
4. 优先级：P1–P8。
5. 中文译本保持原书档，另记译者/版次；删节/改编本单独注记。
