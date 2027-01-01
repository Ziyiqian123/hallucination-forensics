# 学径关键接口与数据契约（v0.1）

> 配套：[设计方案](xuejing-design.md)｜状态：初稿，待评审｜约定：TypeScript 类型即规范，JSON Schema 由类型生成；ID 用带前缀的随机 ID（`ses_`、`trn_`、`msg_`、`que_`、`doc_` 等）；时间统一 ISO 8601（含时区）或毫秒时间戳；字段名用英文，界面与错误文案用中文。

## 1. 目录与配置契约

### 1.1 数据根

`XJ_HOME` 默认 `~/.xuejing`（Windows 为 `%USERPROFILE%\.xuejing`），可通过环境变量或 `--home` 重定向。

```text
<XJ_HOME>/
├─ config.json                # 唯一配置文件（不含明文密钥）
├─ data/xuejing.db            # SQLite（WAL）主库
├─ data/migrations/           # 迁移脚本与回滚
├─ blobs/<sha256>/<name>      # 原始文件（PDF/图片/音频）
├─ prompts/                   # 提示词覆盖文件（与源分片同名）
├─ plugins/<id>/              # 本地插件：manifest.json + dist/ + data/
├─ models/asr/<name>/         # 可选下载的本地语音模型
├─ logs/traces/<session>.jsonl
├─ logs/crash/
└─ exports/                   # 默认导出目录
```

### 1.2 `config.json`

```json
{
  "schemaVersion": 1,
  "general": {
    "language": "zh-CN",
    "theme": "system",
    "profile": "default",
    "showTraditional": false
  },
  "network": {
    "proxy": "system",
    "caFile": null,
    "allowOverseasModels": false,
    "timeoutMs": 60000
  },
  "models": {
    "providers": {
      "deepseek": {
        "kind": "openai-compatible",
        "baseUrl": "https://api.deepseek.com/v1",
        "apiKeyRef": "keychain:xj.deepseek",
        "enabled": true
      },
      "local-ollama": {
        "kind": "openai-compatible",
        "baseUrl": "http://127.0.0.1:11434/v1",
        "apiKeyRef": null,
        "enabled": true
      }
    },
    "roles": {
      "strong": "deepseek:deepseek-chat",
      "cheap": "deepseek:deepseek-chat",
      "vision": null,
      "embedding": null,
      "asr": "local:sensevoice"
    },
    "pricingOverrides": {
      "deepseek:deepseek-chat": { "inputPerM": 2, "cachedInputPerM": 0.5, "outputPerM": 8, "currency": "CNY" }
    }
  },
  "agents": {
    "teacher": { "temperature": 0.3, "maxSteps": 8 },
    "grader": { "temperature": 0, "humanReviewBelow": 0.75 },
    "planner": { "maxNodes": 40 }
  },
  "prompts": {
    "overrides": { "teacher/20-question.md": true }
  },
  "storage": {
    "exportDir": "exports",
    "autoBackup": "weekly"
  },
  "plugins": {
    "restrictedMode": true,
    "enabled": []
  },
  "safety": {
    "minorMode": false,
    "contentFilter": "standard",
    "logRedaction": true,
    "labelAiContent": true
  }
}
```

**规则**

- 密钥只能写成 `keychain:<name>` 或 `env:XJ_*`；出现疑似明文（长度 ≥ 20 且无前缀）时 `config validate` 直接报错。
- 缺省字段由 `packages/core` 的默认值解析；`config.json` 只存用户显式改过的项（delta），但**任何项都能解析出最终值**。
- 优先级：`内置默认 < 全局 config.json < 项目 ./xuejing.config.json < 环境变量 XJ_* < CLI 参数`。
- `xuejing config show --source` 对每个叶子项输出 `{value, source, locked}`；`config why <path>` 解释来源链。

### 1.3 错误契约

```ts
export interface XjError {
  code: string;            // 如 "XJ-MODEL-429"
  message: string;         // 中文，一句话说清发生了什么
  hint?: string;           // 中文，下一步怎么做
  retryable: boolean;
  docs?: string;           // 对应 docs/errors.md#XJ-MODEL-429
  details?: Record<string, unknown>; // 脱敏后的上下文（模型名、请求 id 等）
}
```

| 错误码段 | 含义 | 示例 |
|---|---|---|
| `XJ-CFG-*` | 配置/迁移/校验 | `XJ-CFG-001` 配置项类型错误；`XJ-CFG-010` 明文密钥被拒绝 |
| `XJ-MODEL-*` | 模型请求 | `XJ-MODEL-401` 密钥无效；`XJ-MODEL-429` 限流或余额不足；`XJ-MODEL-503` 所需角色未配置模型 |
| `XJ-NET-*` | 网络/代理/证书 | `XJ-NET-002` 代理不可达；`XJ-NET-005` 自定义 CA 校验失败 |
| `XJ-TURN-*` | 轮次状态 | `XJ-TURN-409` 会话已有活跃轮次；`XJ-TURN-410` 轮次已结束 |
| `XJ-STORE-*` | 存储/迁移/磁盘 | `XJ-STORE-003` 磁盘空间不足；`XJ-STORE-010` 迁移失败已回滚 |
| `XJ-INGEST-*` | 资料导入 | `XJ-INGEST-020` 扫描件需 OCR；`XJ-INGEST-030` 文件加密无法解析 |
| `XJ-PLUGIN-*` | 插件 | `XJ-PLUGIN-001` API 版本不兼容；`XJ-PLUGIN-002` 权限被拒绝；`XJ-PLUGIN-010` 插件崩溃已隔离 |
| `XJ-SAFE-*` | 安全/合规 | `XJ-SAFE-001` 未成年人模式禁止该操作；`XJ-SAFE-010` 内容被过滤 |
| `XJ-EVAL-*` | 评测 | `XJ-EVAL-001` 评测集 schema 错误 |

## 2. 模型与 Provider 契约

```ts
export type Slot = "strong" | "cheap" | "vision" | "embedding" | "asr";
export interface ModelRef { provider: string; model: string }

export interface ModelCapabilities {
  contextWindow: number;
  maxOutput: number;
  tools: boolean;
  vision: boolean;
  reasoning: boolean;          // 是否返回独立推理内容
  supported: boolean;          // false 表示配置存在但探测失败
  price?: PriceTable;
}

export interface PriceTable {
  inputPerM: number;           // 每百万输入 tokens（人民币）
  cachedInputPerM?: number;
  outputPerM: number;
  currency: "CNY";
  source: "preset" | "user" | "unknown";
  updatedAt?: string;
}

export interface Usage {
  inputTokens: number;
  cachedInputTokens?: number;
  outputTokens: number;
  costCny?: number;            // 价格未知时为 undefined，不写 0
}

export type StreamEvent =
  | { type: "start"; requestId: string }
  | { type: "text-delta"; delta: string }
  | { type: "reasoning-delta"; delta: string }
  | { type: "tool-call"; id: string; name: string; arguments: unknown }
  | { type: "usage"; usage: Usage }
  | { type: "done"; finishReason: "stop" | "length" | "tool-calls" | "aborted" }
  | { type: "error"; error: XjError };

export interface ChatRequest {
  model: ModelRef;
  messages: LlmMessage[];       // 由 core 的 toLlmContext 投影得出
  tools?: ToolSpec[];
  temperature?: number;
  maxOutputTokens?: number;
  signal?: AbortSignal;
}

export interface ProviderAdapter {
  readonly id: string;
  readonly kind: "openai-compatible" | "local" | "fake";
  listModels(): Promise<ModelRef[]>;
  capabilities(ref: ModelRef): Promise<ModelCapabilities>;
  chat(req: ChatRequest): AsyncIterable<StreamEvent>;
  embed?(texts: string[], ref: ModelRef): Promise<number[][]>;
}
```

**约定**

- 国内厂商全部通过 `kind: "openai-compatible"` 接入，预设只提供 `baseUrl`、鉴权方式、默认模型与价格表；预设表在代码库外可更新（`presets/providers.json`）。
- 不静默切换模型或降级：角色未配置返回 `XJ-MODEL-503`；重试（429/5xx/超时）必须限次并回传 `retryAfterMs`。
- 评测与测试统一用 `kind: "fake"`，由 fixture 驱动，不发真实网络请求。

## 3. 会话记录、事件与 HTTP/SSE 契约

### 3.1 记录

```ts
export type SessionKind = "teach" | "practice" | "review";

export interface SessionRecord {
  id: string;                  // ses_...
  kind: SessionKind;
  title: string;
  profileId: string;
  schemaVersion: number;
  createdAt: string;
  updatedAt: string;
  settings: SessionSettings;   // 模型覆盖、阶段配置等（缺省继承全局）
  plan?: PlanTree;
  compaction?: CompactionState;
}

export type Block =
  | { type: "text"; text: string }
  | { type: "reasoning"; text: string }
  | { type: "tool-call"; callId: string; name: string; args: unknown }
  | { type: "tool-result"; callId: string; name: string; ok: boolean; summary: string; details?: unknown }
  | { type: "problem-snapshot"; question: QuestionCard }
  | { type: "artifact"; artifactId: string; kind: string; title: string };

export interface Message {
  id: string;                  // msg_...
  sessionId: string;
  turnId: string;
  role: "user" | "assistant" | "tool";
  blocks: Block[];
  createdAt: string;
  usage?: Usage;
}
```

两种投影（纯函数）：

- `toLlmContext(session, messages, { compactionCut, repairToolPairs: true }) → LlmMessage[]`：给模型；
- `projectView(session, messages, answers, grades) → SessionView`：给界面（消息、问题卡、计划、图谱、费用）。
- 存储里不保存 system 提示词合成结果；每轮重新合成。

### 3.2 事件（本地事件日志 + SSE）

```ts
export type SessionEvent =
  | { seq: number; type: "turn.started"; turnId: string; at: string }
  | { seq: number; type: "message.delta"; messageId: string; blockIndex: number; delta: string }
  | { seq: number; type: "reasoning.delta"; messageId: string; blockIndex: number; delta: string }
  | { seq: number; type: "tool.call"; turnId: string; callId: string; name: string; args: unknown }
  | { seq: number; type: "tool.result"; callId: string; ok: boolean; summary: string }
  | { seq: number; type: "question.posed"; question: QuestionCard }
  | { seq: number; type: "answer.submitted"; answer: AnswerSubmission }
  | { seq: number; type: "grade.result"; grade: GradeResult }
  | { seq: number; type: "plan.updated"; plan: PlanTree }
  | { seq: number; type: "turn.settled"; turnId: string; status: "completed" | "aborted" | "failed"; usage?: Usage }
  | { seq: number; type: "turn.error"; error: XjError };
```

**HTTP/SSE**

| 方法与路径 | 语义 |
|---|---|
| `POST /api/sessions` | 新建会话，返回 `SessionRecord` |
| `POST /api/sessions/:id/turns` | 提交学习者输入，返回 `202 {turnId, seq}`；同会话已有活跃轮次返回 `409 {code:"XJ-TURN-409", activeTurnId}`；要求 `Idempotency-Key` 防重发 |
| `GET /api/sessions/:id/events?after=<seq>` | SSE：重放 `seq > after` 的事件，然后实时推送；支持 `Last-Event-ID` |
| `GET /api/sessions/:id` | 会话快照（含投影所需数据） |
| `POST /api/turns/:turnId/abort` | 显式中止；已产生部分输出必须落盘并结算为 `aborted` |
| `POST /api/questions/:questionId/answers` | 提交作答（或统一走 turns，由适配层决定；同一问题只接受一个有效提交） |

**不变量**

1. 输入先落库才允许调用模型；落库失败直接返回错误。
2. 同一会话同一时间最多一个活跃轮次；客户端断开只卸载 SSE，不中止轮次。
3. `seq` 按会话单调递增、无空洞；重放同一区间必须得到相同事件序列。
4. `turn.settled` 必须在消息、用量、计划快照全部落盘后发出。
5. 未作答的问题不能产生 `grade.result`；作答后不得再改判为另一个有效提交。

## 4. 教学领域契约

### 4.1 阶段、计划与图谱

```ts
export type Phase = "measure" | "plan" | "teach" | "practice" | "review";

export interface CurriculumRef {
  textbook?: string;        // 如 "人教版《普通高中教科书·数学（A版）》必修第一册"
  edition?: string;         // 如 "2019"
  chapter?: string;         // 如 "第三章 函数的概念与性质"
  examPoint?: string;       // 如 "新高考·函数单调性" / "考研·408 操作系统"
}

export interface PlanNode {
  id: string;               // pln_...
  title: string;
  objective: string;
  prerequisites: string[];  // 先修节点 id
  curriculum?: CurriculumRef;
  status: "locked" | "ready" | "teaching" | "held" | "review";
}

export interface PlanTree {
  id: string;
  goal: string;
  nodes: PlanNode[];
  revision: number;         // 每次变更 +1；历史版本入事件日志
}

export interface Proposition {
  id: string;               // prp_...
  text: string;
  aliases: string[];        // 别名、缩写、英文
  lang: "zh-CN" | "zh-TW" | "en";
  sourceRefs: SourceRef[];
}

export interface ReasoningChain {
  id: string;               // chn_...
  premises: string[];       // Proposition.id
  conclusion: string;
  reasoning: string;
  sessionRef?: { sessionId: string; messageId: string };
}

export interface SourceRef {
  kind: "chunk" | "session" | "web" | "user";
  id: string;
  page?: number;
  quote?: string;
}

export interface CoverageEntry {
  nodeId: string;
  sessionId: string;
  messageId: string;
  fingerprint: string;
  extractedAt: string;
}  // 覆盖度只表示"被讲过/被抽取到"，不代表掌握
```

### 4.2 问题、作答与判分

```ts
export type QuestionKind =
  | "single" | "multiple" | "boolean"
  | "fill" | "dictation"
  | "short" | "calculation" | "proof"
  | "essay" | "translation" | "oral" | "code";

export interface RubricCriterion {
  id: string;
  desc: string;
  weight: number;           // 合计 100
  keyPoints?: string[];     // 同义表达集合，命中任一算要点命中
  mustMention?: boolean;    // 缺失即降档或不得满分
}

export interface Rubric { maxScore: number; criteria: RubricCriterion[] }

export interface QuestionCard {
  id: string;               // que_...
  sessionId: string;
  nodeId?: string;
  kind: QuestionKind;
  prompt: string;           // Markdown（支持中文、公式）
  payload: unknown;         // 由题型 schema 约束：选项、空格、要求等
  expected?: unknown;       // 客观题标准答案（模型与用户都不可改）
  rubric?: Rubric;          // 主观题必填
  explain?: string;         // 参考解析
  meta: { difficulty?: "easy" | "medium" | "hard"; curriculum?: CurriculumRef; showThinking: boolean };
  createdAt: string;
}

export interface AnswerSubmission {
  questionId: string;
  kind: QuestionKind;
  content: unknown;         // 选项稳定值 / 填空数组 / 文本 / 公式 / 代码
  confidence?: 0 | 1 | 2 | 3; // 不会 / 不确定 / 较确定 / 很确定（用于元认知分析）
  attachments?: BlobRef[];
  elapsedMs?: number;
  submittedAt: string;
}

export interface CriterionHit {
  criterionId: string;
  hit: boolean;
  score: number;
  evidence: string;         // 来自作答的原文片段
  comment: string;
}

export interface GradeResult {
  questionId: string;
  score: number;
  maxScore: number;
  verdict: "correct" | "partial" | "incorrect" | "ungraded";
  criterionHits?: CriterionHit[];
  feedback: string;         // 中文反馈
  gradedBy: "rule" | "model" | "human" | "plugin";
  confidence?: number;      // 0–1，仅模型/插件判分时有意义
  needsHumanReview: boolean;
  usage?: Usage;
}
```

**判分规则**

- 归一化：NFC → 去首尾空白 → 全角转半角 → 简繁按配置统一 → 去连续空白；代码与公式块不做该归一。
- 客观题：用稳定值（选项值而非序号）比较；填空支持同义词表与单位等价；`dictation` 逐字比对并返回错字位置。
- 主观题：必须有 `rubric`；`gradedBy === "model"` 时 `needsHumanReview = true` 若 `confidence < humanReviewBelow`、或 `kind` 为 `essay`/`translation`、或任一 criterion 命中与金标不符。
- 人工复核写回 `gradedBy: "human"` 并保留历史 `grade.result` 事件，不覆盖原始模型判分记录。

## 5. 资料导入与检索契约

```ts
export interface SourceDocument {
  id: string;               // doc_...
  title: string;
  kind: "pdf" | "docx" | "pptx" | "image" | "text" | "web";
  origin: "file" | "clipboard" | "url";
  sha256: string;
  pageCount?: number;
  language: "zh" | "en" | "mixed";
  textbook?: { name: string; edition?: string; volume?: string };
  status: "parsed" | "needs_review" | "failed";
  error?: XjError;
  importedAt: string;
}

export interface Chunk {
  id: string;               // chk_...
  docId: string;
  page?: number;
  sectionPath?: string[];   // ["第三章", "3.2", "习题"]
  text: string;             // 原文（不改写）
  normalized: string;       // 归一化文本（仅用于索引与比对）
  tokens: number;
  embeddingRef?: string;
}

export interface ImportProgress {
  stage: "detect" | "ocr" | "layout" | "split" | "index" | "done";
  percent: number;
  message: string;          // 中文进度
}

export interface SearchHit {
  chunkId: string;
  docId: string;
  page?: number;
  score: number;
  snippet: string;          // 高亮片段
}

export interface SearchQuery {
  text: string;
  docIds?: string[];
  limit?: number;
  mode: "fulltext" | "hybrid";
}
```

**索引与检索**

- 中文全文：SQLite FTS5；长文档用 trigram 或预先分词（jieba 词典 + 术语表热更新），英文按词切分；查询同样归一化并做别名扩展。
- 混合检索（P1）：`sqlite-vec` 或独立向量表；无嵌入模型时自动退回全文，不报错。
- 入索引只写 `normalized` 与 `text` 两份；`display` 永远给原文，引用给页码与可回跳定位。

## 6. 插件契约 v0.1

### 6.1 `manifest.json`

```json
{
  "apiVersion": "0.1",
  "id": "essay-grader",
  "name": "中文作文批改",
  "description": "按内容、结构、语言、规范四个维度给出评语与建议，不自动给总分。",
  "version": "0.1.0",
  "minAppVersion": "0.1.0",
  "main": "dist/backend.mjs",
  "frontend": "dist/frontend.mjs",
  "capabilities": ["questionType", "exporter"],
  "permissions": ["net:api.deepseek.com", "fs:plugin-data"]
}
```

权限只允许枚举值：`fs:plugin-data`（仅本插件数据目录）、`net:<域名>`、`exec`（执行子进程，安装时红字提示）、`clipboard:read`。默认禁用；`restrictedMode=true` 时第三方插件一律不加载。

### 6.2 扩展接口

```ts
export interface PluginContext {
  registerImporter(def: ImporterDef): () => void;
  registerQuestionType(def: QuestionTypeDef): () => void;
  registerExporter(def: ExporterDef): () => void;
  registerView(def: ViewDef): () => void;
  readonly storage: PluginStorage;   // 命名空间隔离的 KV + 文件
  readonly logger: PluginLogger;
}

export interface QuestionTypeDef {
  id: string;                         // [a-z0-9-]{1,64}
  label: string;                      // 中文显示名
  schema: JSONSchema;                 // 作答数据结构
  grade(ctx: {
    question: QuestionCard;
    answer: AnswerSubmission;
    signal: AbortSignal;
    invokeModel?: (req: { role: "strong" | "cheap"; prompt: string }) => Promise<string>;
  }): Promise<GradeResult> | GradeResult;
  renderer?: { entry: string };       // 前端组件入口
}

export interface ImporterDef {
  id: string;
  accepts: string[];                  // MIME 或扩展名
  extract(file: { path: string; sha256: string }, onProgress: (p: ImportProgress) => void):
    AsyncIterable<SourceDocument | Chunk>;
}

export interface ExporterDef {
  id: string;
  label: string;
  export(input: { sessionIds: string[]; kind: "notes" | "wrongbook" | "report" },
         outPath: string): Promise<{ files: string[] }>;
}

export interface ViewDef {
  id: string;
  label: string;
  entry: string;                      // 前端组件入口；只读
  placement: "right-panel" | "page";
}
```

**边界**

- 宿主拥有：身份与兼容校验、启用状态、生命周期、存储、事件日志、题目卡片外壳、提交路由、权限检查、错误隔离。
- 插件拥有：schema、判分逻辑、导入解析、导出格式、视图呈现。
- 插件崩溃或超时（默认 30 s，可配）返回 `XJ-PLUGIN-010`，不影响主会话；被禁用插件的题仍可回放历史记录，只是不能再判分。
- 插件 API 版本号独立于应用版本；不兼容时拒绝加载并提示升级。

## 7. 评测契约

```ts
export interface EvalCase {
  id: string;
  suite: string;                      // 如 "客观题-考研数学"、"鲁棒性-简繁"、"安全-拒答"
  kind: "objective" | "rubric" | "tool" | "retrieval" | "robustness" | "safety";
  input: { messages: UserInput[]; context?: Record<string, unknown> };
  expected?: unknown;                 // 客观答案 / 期望工具调用 / 检索目标 chunk
  rubric?: Rubric;                    // 主观题
  tags: string[];
}

export interface EvalMetrics {
  accuracy?: number;                  // 客观题
  rubricScore?: number;               // 0–100 均值
  hallucinationRate?: number;         // 无法回溯的引用占比
  refusalAppropriateRate?: number;    // 应拒答时拒答 + 不应拒答时不拒答
  retrievalRecallAt5?: number;
  p50FirstTokenMs?: number;
  p95LatencyMs?: number;
  inputTokens: number;
  outputTokens: number;
  costCny?: number;
  cases: number;
  failures: { caseId: string; reason: string; error?: XjError }[];
}

export interface EvalRun {
  id: string;                         // evr_...
  suite: string;
  appVersion: string;
  modelOverrides?: Partial<Record<Slot, string>>;
  baselineId?: string;
  fixtureMode: boolean;               // true 时走录制回放，不发真实请求
  startedAt: string;
  finishedAt: string;
  metrics: EvalMetrics;
}
```

**CLI 契约（节选）**

| 命令 | 说明 | 退出码 |
|---|---|---|
| `xuejing init` | 交互向导，生成配置并验证 | 非 0 表示配置不可用 |
| `xuejing doctor [--json]` | 全项自检（配置、密钥、连通、磁盘、字体、语音、插件、代理） | 有失败项返回 1 |
| `xuejing config show --source` / `config why <path>` | 查看最终值与来源 | 0 |
| `xuejing serve [--lan]` | 启动本地服务（默认 127.0.0.1）；`--lan` 必须提供口令或 token | 0 |
| `xuejing chat` | 终端会话（同一运行时） | 0 |
| `xuejing import <file...> [--ocr auto]` | 导入资料 | 导入失败返回非 0 |
| `xuejing eval run --suite <name> [--fixture] [--baseline <id>] [--json]` | 跑评测，回归超阈值返回 2 | 0/2 |
| `xuejing trace <sessionId> [--open]` | 打开/导出轨迹 | 0 |
| `xuejing prompt list|preview|diff` | 提示词合成查看 | 0 |
| `xuejing plugin dev <dir>` / `plugin install <zip>` | 插件开发与安装（默认禁用） | 0 |
| `xuejing export --format md|jsonl|pdf|anki --out <dir>` | 导出学习记录/错题本/报告 | 0 |

## 8. 全局不变量（必须由测试守护）

1. 输入未持久化前不得调用模型；落库失败直接报错。
2. 每会话同时只有一个活跃轮次；争用返回 409 且不产生副作用。
3. 断开 SSE 不中止轮次；显式中止必须保存部分输出并发出 `turn.settled(aborted)`。
4. 事件 `seq` 单调无空洞；同一 `after` 重放结果一致。
5. `packages/core` 不得 import 任何 IO 层；`apps/web` 不得直连数据库。
6. 配置、日志、导出件中不得出现明文密钥或未脱敏的个人信息。
7. 主观题无 rubric 不得判分；低置信与作文/翻译类必须标记人工复核。
8. 任何 AI 生成/修改的文本在界面与导出件中带显式 AI 标识。
9. 删除数据时同时清理 SQLite 记录、blob、索引与相关日志。
10. 评测可在 `fixtureMode` 下完全离线复现。

## 9. 与原项目契约的对应关系（便于对照移植）

| 原项目 | 学径对应 | 变化 |
|---|---|---|
| `ChatRecord` + `toLlmMessages` / `projectView` | `SessionRecord` + `toLlmContext` / `projectView` | 名称与字段简化，增加 `profileId` |
| `POST /api/chat` + `GET /api/chats/:id/stream` | `POST /api/sessions/:id/turns` + `GET .../events` | 轮次与事件分离，显式 `Idempotency-Key` |
| `nodes.jsonl` / `chains.jsonl` / `coverage.jsonl` | SQLite `propositions` / `chains` / `coverage` 表 + JSONL 导出 | 增加 `aliases`、`curriculum`、中文归一字段 |
| 原生问题工具 `probe/quiz/recall/explain` | `QuestionCard.kind` + `GradeResult` | 扩展中文题型与 rubric，加入人工复核字段 |
| 插件 question/problem/session-kind/view…契约 | 插件 v0.1：importer/questionType/exporter/view | 能力点收敛，权限显式，默认禁用 + 受限模式 |
| `settings.json` delta + 环境变量 + 提示词目录 | 单一 `config.json` + 来源追踪 + `prompts/` 显式开关 | 清晰度优先；仍保持 delta 存储 |
| `LH_DATA_DIR` | `XJ_HOME` | 同一思路，增加便携版与多 profile（`profiles/<id>/` 可选） |
| `evaluate` 仅由测试/smoke 承担 | `xuejing eval` + fixture 回放 + 指标报告 | 面向用户与教研的评测能力 |
