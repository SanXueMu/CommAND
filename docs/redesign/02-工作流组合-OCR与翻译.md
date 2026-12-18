# 02 · 工作流 = 声明式组合——OCR 与翻译的重建方案

> **已被取代**（2026-12-03）：按用户新指令，工作流重写为「识别图片」「翻译文字」两条真实动作，见 `personal/tool-action/docs/redesign/02-工作流-识别图片与翻译文字.md`。本稿仅作历史保留。

> 状态：**设计提案，待评审**。依赖 01 的 `ToolDeclaration`。核心主张：**工作流不是脚本，是一组工具实例 + coeffect 接线；顺序从依赖涌现（Thm 70），不写 step 序号。**

## 1. 工作流的定义

```ts
interface WorkflowDeclaration<In> {
  id: string                 // 如 'ocr.extract-document'
  version: number
  title: string
  description: string
  input: JsonSchema<In>      // 用户填的
  /** 输出：哪些 artifact key 作为最终结果暴露 */
  output: { artifacts: ArtifactKey[]; records?: ResultSetSpec }

  /** 组合 = 一组工具实例 + 接线。数组顺序无意义 */
  steps: readonly (StepBinding<In> | ChoiceBinding<In>)[]
  /** 可选：有序策略链（决策 7）。声明即审计标记 */
  policyChains?: readonly OrderedChain[]
}

interface StepBinding<In> {
  /** 实例名，仅用于审计展示与 artifact 命名，不是执行顺序 */
  as: string
  tool: ToolRef               // { id, version }
  /** 输入：来自 workflow input 或其它步骤的 artifact */
  input: {
    [field: string]:
      | { from: 'input'; path: string; default?: JsonValue }   // $input.file，可给默认
      | { from: 'artifact'; key: ArtifactKey; path?: string }  // 某 step 发布的 artifact
      | { from: 'each'; key: ArtifactKey; as: string }  // 扇出：对 artifact 数组逐项实例化
      | { from: 'collect'; key: ArtifactKey }           // 扇入：等全部同类 fiber 完成后聚合
      | { value: JsonValue }
  }
  /** 本步骤激活期间发布的 artifact（值 = 工具 output 的某字段） */
  provides?: readonly { key: ArtifactKey; from: string }[]
  /** 覆盖工具默认配额/模型等参数 */
  overrides?: Record<string, JsonValue>
}

/**
 * 互斥实现 = 论文 §6.2 的 exclusive binding：同一个 artifact key 有多个实现，
 * 任一时刻至多绑定一个，由 `when` 选出。满足 O-Insert 的 provision 不相交前提
 * （两个分支不能同时提供同一 key）。
 */
interface ChoiceBinding<In> {
  as: string
  /** 本选择提供什么——分支的 provides 必须与之一致 */
  provides: ArtifactKey
  /** 判定依据：某个 artifact 的某字段 */
  on: { key: ArtifactKey; path: string }
  branches: readonly { when: { eq: JsonValue }; step: StepBinding<In> }[]
  /** 无分支命中：'skip'（不提供，下游自然等待→运行时报不可满足）| 'fail'（立刻 FAILED） */
  fallback: 'skip' | 'fail'
}
```

**运行时形态**：一次 Run = 一个父 fiber；`steps` 里每个 `StepBinding` = 父 fiber 的一次**实例化**（Def 52：实例化是 effect，其逆是子 fiber 的 O-Retire）。所以：

- **step 跑完 ≠ step 退场**：`execute` 结束后 step fiber 保持 ACTIVE（持有 artifact 与逆），直到 run 收口；
- **run 执行完毕 = `quiet(run)`**（Def 53：每个 step 停在自己的 target view）；之后按 01 §3 走 **commit**（逆分离、不应用）或 **rollback**；
- **run 取消 / 回滚 = 父 fiber 的 accumulator 应用 → 级联 retire 所有子 fiber → 各自 LIFO 应用逆**；
- `from: 'each'` 扇出 N 个同构 fiber，彼此独立（可交换），并行执行；
- `from: 'collect'` 声明对某个 artifact 的依赖，自然等所有发布者 ACTIVE。

**顺序从哪来**：步骤 B 的 input 引用 A 提供的 artifact key ⇒ B `inject` 该 key ⇒ B 的 target view 在 A ACTIVE 前为 ⊥ ⇒ B 等。**没有 `$step` 序号，没有显式 `after`**。

## 2. 失败、重试、回滚（§4.4 Failure 扩展的落地）

| 事件 | 语义 | 持久事件 |
|---|---|---|
| 某 step 的 effect `forward` 抛错 | 该 step fiber 经 Unloading 退出，逆全部应用，记 `FAILED{error}`；**兄弟 step 不受影响** | `step/failed` |
| 用户重试 | 只对 FAILED step **重新实例化**（新 fiber），输入不变；不对未变环境自动重试 | `step/reinstantiated` |
| 用户取消 run | `O-Retire(run)` → 惯性：进行中的 effect 跑完，之后 LIFO 级联 | `run/retired`, `effect/reverted`×N |
| 用户回滚某个已 tracked 的 effect | 调用其 inverseId → 应用 → 记录；**之后**依赖它的 artifact 失效 → 下游惯性卸载 | `effect/reverted{by:'user'}` |
| emitted effect | 不可回滚，UI 灰显 + 说明 | — |
| **quiesced 后有 FAILED，用户选"接受部分结果"** | 对成功子树 commit，失败子树 rollback；结果标 partial | `run/committed{partial:true}` |
| **重试上游 step** | 上游重新实例化 → 它提供的 artifact 换了提供者 → **下游 target view 变化 → 下游自动卸载重载**（Thm 70/71 的反应式语义）→ 下游会**再次执行 emitted LLM 调用** | 重载前策略按 emitted approval 拦截，UI 提示"将重跑 N 个下游步骤" |
| **commit 后人工回滚某个 tracked 效应** | 校验 rollback record 前置条件（记录未被后续修改）→ 应用逆 → 下游不级联，只打 lineage 标记 | `effect/reverted{by:'user', from:'committed'}` |

## 3. OCR 工作流重建

### 3.1 通用工具（无一个 OCR 专用 Controller / Service）

| 工具 id | inject | provide | effects（全部经 capability） | 来源 |
|---|---|---|---|---|
| `file.inspect` | `fs.read` | — | 无（只读）；产出 `kind`（pdf / image） | 改写自旧 |
| `pdf.pages.to.images` | `fs.read`, `fs.run` | — | `fs.run.write` tracked | 改写自旧；**只作为 `artifact.pages` 的 pdf 分支** |
| `image.as.page` | `fs.read` | — | 无 | 新；把单张图片包装成单元素页数组；**只作为 image 分支** |
| `ocr.vision.extract` | `llm.vision`, `fs.read` | — | `llm.vision.call` **emitted**（approval: on-policy） | 改写自旧；输入改为**单页** |
| `records.insert` | `records` | — | `records.insert` tracked | 新，通用 |
| `records.query` | `records` | — | 无 | 改写自 `records.view.query` |
| `records.export` | `records`, `fs.run` | — | `fs.run.write` tracked | 改写自 `records.export.*` |

"模板"不再是独立表：模板 = 一份 `records` 里的 `ocr_template` 类型记录（tracked insert/delete），`ocr.vision.extract` 通过 `records.query` 拿字段定义。版本 = delete+insert 的新记录，天然可交换。

### 3.2 工作流 `ocr.extract-document`（声明）

```ts
steps: [
  { as: 'inspect',   tool: 'file.inspect',        input: { file: {from:'input', path:'file'} },
    provides: [{ key:'artifact.file', from:'file' }] },

  // ★ 互斥实现（exclusive binding）：pdf 走渲染、图片走包装，两者提供同一个 key 但任一时刻只绑一个
  { as: 'pages', provides: 'artifact.pages', on: { key: 'artifact.file', path: 'kind' }, fallback: 'fail',
    branches: [
      { when: { eq: 'pdf' },   step: { as: 'render', tool: 'pdf.pages.to.images',
          input: { file: {from:'artifact', key:'artifact.file'} }, provides: [{ key:'artifact.pages', from:'pages' }] } },
      { when: { eq: 'image' }, step: { as: 'wrap', tool: 'image.as.page',
          input: { image: {from:'artifact', key:'artifact.file'} }, provides: [{ key:'artifact.pages', from:'pages' }] } },
    ] },

  // ★ 扇出：每页一个 fiber，彼此独立并行——修掉旧版"只识别第 1 页"
  { as: 'extract',   tool: 'ocr.vision.extract',  input: {
      image:  { from:'each', key:'artifact.pages', as:'page' },
      fields: { from:'artifact', key:'artifact.template', path:'fields' },
      model:  { from:'input', path:'model' } },
    provides: [{ key:'artifact.pageRecords', from:'records' }] },

  { as: 'template',  tool: 'records.query',      input: { spec: { value: { type:'ocr_template', id: {from:'input', path:'template_id'} } } },
    provides: [{ key:'artifact.template', from:'rows.0' }] },

  // ★ 扇入：等所有 extract 完成，聚合后一次写入——一个 tracked effect，回滚即删
  { as: 'persist',   tool: 'records.insert',     input: {
      rows: { from:'collect', key:'artifact.pageRecords' },
      source: { from:'input', path:'file' }, name: { from:'input', path:'result_name', default:'auto' } },
    provides: [{ key:'artifact.resultSet', from:'ids' }] },
]
output: { artifacts: ['artifact.resultSet'], records: { from: 'artifact.resultSet' } }
```

用户看到的执行计划（提交前预览）：5 类步骤、N 页 ⇒ N 个 `extract` fiber、1 个 emitted 类别（LLM 调用，共 N 次）、2 个 tracked 类别（页图文件、记录集）。

### 3.3 用户体验流（新）

```
选工作流 ocr.extract-document
 → 填 input（文件、模板、模型、结果名）
 → ★ 计划预览：会跑哪些工具 / 哪些 effect / 哪些不可逆（LLM N 次调用）/ 预估
 → 提交 → 时间轴：inspect ✓ → pages ✓ → extract ×N 并行（每页一条）→ persist ✓
 → 结果：记录集链接 + 每页页图对照（artifact.pages ↔ artifact.pageRecords 按 index 对齐）
 → 可做：导出 xlsx/csv（新 run）/ 回滚 persist（删记录集）/ 回滚 pages（删页图）
```

## 4. 翻译工作流重建

### 4.1 通用工具

| 工具 id | inject | provide | effects | 说明 |
|---|---|---|---|---|
| `txt.extract.text` | `fs.read` | — | 无 | 沿用 |
| `docx.extract.segments` | `fs.read` | — | 无 | 改名：产出**带位置的片段**（段落/表格单元格索引），为回写做准备 |
| `pdf.extract.segments` | `fs.read` | — | 无 | 新：有文字层的 PDF 抽片段；扫描页产出空并标注 |
| `xlsx.extract.cells` | `fs.read` | — | 无 | 新：逐单元格带坐标 |
| `text.translate` | `llm.text` | — | `llm.text.call` **emitted** | 改为**片段级**输入（一段一 fiber 或一批一 fiber，由 `batch` 覆盖） |
| `docx.compose` | `fs.read`, `fs.run` | — | `fs.run.write` tracked | **新：补上旧版缺失的回写**——原 docx + 译后片段 → 新 docx |
| `pdf.compose` | 同上 | — | tracked | 新：仅文字层 PDF；扫描页明确"不可回写"并列页码 |
| `xlsx.compose` | 同上 | — | tracked | 改写自旧 `xlsx.translate.file` 的写回部分 |
| `txt.compose` | 同上 | — | tracked | 新 |

### 4.2 工作流族（一个骨架，按 `when` 分派）

```
translate.document（统一入口，input: file, target_lang, model, domain_hint?, terms?）
  ├ inspect → artifact.file（kind + 可抽片段数）
  ├ choice artifact.segments（on kind，四分支）：docx/pdf/xlsx/txt 各自的 extract  → artifact.segments[]
  ├ text.translate × each(segment)  → artifact.translations[]   ← 扇出并行，可交换
  ├ choice artifact.translatedFile（on kind，四分支）：各自 compose  → artifact.translatedFile ← 扇入
  └（可选）records.insert 结果记录  → artifact.resultSet
translate.text（单段，无文件）: text.translate 一步
```

术语表 `terms` 不再是页面级表格参数，而是 `records` 里的 `glossary` 记录（tracked），`text.translate` `inject: ['glossary']` 读取——术语库复用、可审计。

### 4.3 用户体验流（新）

```
选 translate.document → 拖文件 → 自动识别 kind → 填目标语言/模型/术语库
 → ★ 计划预览：N 个片段 ⇒ N 次 LLM 调用（emitted，预估成本）/ 1 次文件写出（tracked）
 → 提交 → 时间轴：extract ✓ → translate ×N（进度条按片段）/ 失败片段红标但不中断其它
 → 结果：下载译后文件 + 片段对照表（原文/译文/模型）+ 回滚（删文件）
```

旧版断点逐条对应：docx 无回写 → `docx.compose`；PDF 未接 → `pdf.extract/compose`（扫描页诚实标注）；中间产物不可见 → 时间轴 + artifact 对照；无"能撤什么" → 每个 effect 的类别与逆状态。

## 5. 删除清单（决策 4）

**后端整删**：`OcrController`、`OcrPersistenceService`（及 `command-persistence` 的 `persistence/ocr` 包）、`CatalogController` 内的 `/translate/templates` 与 `/translate/dict` 端点及其硬编码页面清单、`CustomWorkflowController`。
**迁移整删**：`command-persistence/src/main/resources/db/clean-migration/V3__create_ocr_runtime_tables.sql`、`V4__refresh_ocr_pipeline_definitions.sql`（已核对：迁移在 persistence 模块，不在 boot）。
**定义整删**：`definitions/pipelines/*.json`、`definitions/workflows/*.json`、`tools/*.json`、两个 `index.txt`、`definitions/tools/text.llm.translate`。
**前端整删**：`CatalogController` 里 `translate.studio` / `ocr.studio` 两套 `studioView` 配置、`workbenches` 视图、`templatesPath/dictionaryPath` 等资源声明。
**保留并迁移语义**（不是代码）：`records.view.query` 的筛选能力 → `records.query`；`records.export.*` → `records.export`；`text.dedup.values`、`text.verify.fidelity`、`table.classify.columns` 等纯数据工具按 01 §7 重写为通用工具。
**数据库**：旧 clean schema **全部 9 张表**（`runs / run_steps / run_events / task_events / task_executions / command_definitions / run_definition_snapshots / artifacts` + V3 的 `ocr_*`）整体废弃，由 01 §5.1 的新形态替代；**不迁移数据**（生产 8.41 跑的是 Python 旧版、用的是另一套旧表，Java 版从未部署到生产，本地 `command_dev` 只有开发数据）。`command_definitions` 里由 V4 刷新的 OCR 流水线定义随表一起消失——新设计的定义只来自代码。

## 6. 验收标准

1. `ocr.extract-document` 对 3 页 PDF：持久事件里出现 3 个 `extract` fiber，任意完成顺序终态相同；记录集 3 行。
2. 翻译一个 2 页 docx：产物是**新 docx 文件**（tracked，可回滚删除），不是译文文本。
3. 取消翻译 run：进行中的那一段 LLM 调用完成并记 emitted，其余片段不启动，已写文件删除。
4. 回滚 `persist` 步骤：记录集消失，审计链完整。**跨 run 边界**：若用户已用该记录集在**另一个 run** 里导出过文件，那个文件不随本 run 回滚（不同 fiber 树各有 accumulator），但导出 run 的详情页显示"输入记录集已被回滚"（按 result_set id 的 lineage 标记，v1 只做标记不做级联）。
5. 依赖环（误把 compose 的输入接到 translations、又把 translate 输入接到 translatedFile）→ 提交计划预览时报错，不进入执行。
