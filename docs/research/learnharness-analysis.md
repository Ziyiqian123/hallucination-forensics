# LearnHarness 项目分析

> 分析对象：https://github.com/amosblomqvist/learnharness （读取时间 2027-01-01，commit 处于 main 分支 2026-12-31 推送状态）
> 用途：为《学径——中文学习 Harness 设计方案》提供依据

## 1. 项目概况

| 项目 | 内容 |
|---|---|
| 定位 | "An agent harness for learning"：用 AI Agent 测量学习者当前理解、规划依赖图、逐步讲授、安排练习，并用持久知识图谱跨会话积累 |
| 技术栈 | TypeScript、Next.js 16（App Router）、React 19、Tailwind CSS 4、Radix UI、`@xyflow/react`（图谱力导布局）、Streamdown + KaTeX、Electron 44 桌面壳、Node 26（CI） |
| 规模 | 约 1,850 个文件；`src/` 323、`components/` 272、`tests/` 627、`plugins/` 186、`docs/` 66、`scripts/` 39、`electron/` 28 |
| 许可 | AGPL-3.0 |
| 成熟度 | 版本 0.9.3；约 2 万 star、2,300+ fork；已有 macOS 公证签名、Windows 安装包、Linux AppImage/deb |
| 核心模型接入 | 自研 `@earendil-works/pi-agent-core` / `pi-ai`；支持 API Key、订阅账号桥接、Claude Code CLI、任意 OpenAI 兼容端点（含本地模型） |

## 2. 仓库结构

```text
learnharness/
├─ app/                 Next.js 路由与 HTTP 传输（api/chat、api/chats/[id]/stream、api/graph、
│                       api/plugins、api/settings、api/stt、api/jobs、api/models、api/keys…）
├─ components/          浏览器端状态与呈现（session-core、chat、graph-view、plugin-manager…）
├─ src/
│  ├─ core/             契约、记录/视图投影、领域算法（约 94 个模块，纯逻辑）
│  ├─ agent/            Agent 构造、工具、Provider 流、后台 worker（129 个文件，含 prompts/ 与 subagents/）
│  ├─ server/           组合根、准入、活性、HTTP 服务（chat-handler、turn-runs、jobs、plugin-host…）
│  └─ store/            文件系统适配器（chats、graph、jsonl、atomic-write、settings、prompt-overrides…）
├─ plugins/             官方功能插件源码（flashcards、coding-questions、drawing-pad、
│                       rich-code-blocks、session-notes；ui-showcase 仅示例）
├─ examples/plugins/    最小可运行插件模板（hello、managed-agent、takeaway-notebook、teaching-extension）
├─ skills/              随仓库交付的只读使用 skill（数据格式说明 + 独立读取脚本）
├─ docs/                25 篇主题文档 + plugin-api/ 自动生成 API 参考 + archive/ 历史设计
├─ electron/            桌面启动、导航/权限守卫、凭据传输、更新器（28 个 CJS 模块）
├─ scripts/             构建、插件打包、smoke 脚本、数据回填
├─ tests/               627 个测试文件 + fixtures + fake provider + helpers
└─ config.ts            数据目录、模型角色、各账本文件的路径与常量（带设计注释）
```

## 3. 核心模块

### 3.1 分层与导入法

`docs/architecture.md` 与 `eslint.config.mjs` 定义了强制边界（"import law"）：

| 层 | 职责 | 关键起点 |
|---|---|---|
| `app/` | 页面 + HTTP 传输，只 import core / server 两个 barrel | `api/chat/route.ts`、`api/chats/[id]/stream/route.ts` |
| `components/` | 浏览器状态与展示，只 import `@/src/core` | `session-core.ts`、`chat.tsx`、`graph-view.tsx` |
| `src/server/` | 组合根、准入、存活/占用、后台任务、插件宿主 | `chat-handler.ts`、`turn-runs.ts`、`jobs.ts`、`stores.ts` |
| `src/agent/` | Agent 构造、工具、Provider 流、worker | `teacher-agent.ts`、`models.ts`、`tools.ts`、`prompts/` |
| `src/core/` | 契约、记录/视图投影、领域算法；**禁止 import agent/server/store** | `view.ts`、`native-messages.ts`、`graph.ts`、`ports.ts` |
| `src/store/` | 文件系统适配器，实现 core 的 ports | `chats.ts`、`graph.ts`、`atomic-write.ts` |
| `electron/` | 桌面壳，Node 原生，不受 import law 约束 | `main.cjs`、`preload.cjs` |

`src/agent/` 也不能 import `src/server/` 与 `src/store/`，依赖通过工厂/闭包从 `chat-handler` 注入。边界由 ESLint `import/no-restricted-paths` 直接报错，不靠自觉。

### 3.2 会话、轮次与双投影

- **会话（conversation）** 是一份持久化的 `ChatRecord`：原生 `LhMessage[]`、设置、可选计划、用量日志、侧聊线程、图片快照。缺省 `kind` 为 teaching，`practice` 走练习 Agent。
- **轮次（turn）** 是应用层概念：每次都用保存的历史构造一个全新的 Agent，可包含多次模型调用与工具执行；它不等于一次 HTTP 连接，也不等于一次生成。
- 同一份记录有两种投影：
  - `toLlmMessages`：给模型的上下文，去掉应用元数据、执行压缩截断、修复可修复的未配对工具调用；
  - `projectView`：给界面的消息、问题卡片、产物视图；
  - 二者都不是存储格式，存储格式是唯一的原生消息。
- 合成出的 system 消息不落盘，新轮次总是拿最新指令。

### 3.3 流式、准入与恢复

- `POST /api/chat` 先校验并**保存输入**，再做推理；同会话已有轮次在跑时返回 **409**（per-chat liveness）。
- HTTP 响应只表示“已受理”；事件通过 `GET /api/chats/:id/stream` 做 **重放 + 实时** 流（SSE），带终态。
- 客户端断开只移除视图，不中止 Agent；显式 abort 才中止，且中止时已产生的部分输出会落盘。
- 结算（settlement）写回新消息、计划快照与用量；写失败会显式暴露，绝不伪装成“空回答成功”。
- 侧聊（side chat）是独立持久线程，可浮动/停靠，跨会话保留，不改变主会话进度。
- 前端 `session-core.ts` 负责重连、409 恢复、采纳服务端权威状态、乐观提交对账等大量边界逻辑。

### 3.4 存储与数据格式

- `config.ts` 的 `LH_DATA_DIR` 是**唯一可变数据的位置缝**：桌面端指向 `userData`，开发默认仓库 `data/`；只读资产（提示词）留在应用包内。
- 结构：`chats/<id>.json`（每会话一文件）、`graph/nodes.jsonl`、`chains.jsonl`、`sessions.jsonl`、`coverage.jsonl`、`sources.json`、`positions.json`、`format.json`（家族格式版本戳）、`jobs/<id>.json`。
- 知识图谱：`nodes` 是命题断言（ID 可重复），`chains` 是推理链断言，**边是由链推导的视图，不落盘**（"chains are the stored truth"）。
- 设置是 `settings.json` 中的 **delta**，缺省字段从 `src/core/settings.ts` 的内置默认解析，升级新增字段无需迁移；密钥单独放 `auth.json` / 环境变量。
- 提示词覆盖：源文件是默认，`data/prompts/` 放覆盖文件，但必须 `settings.json` 的开关打开才生效；启用但文件不可读时回退源文本，不存在“文件放了就生效”。
- 原子写、JSONL 追加、版本戳与只增不改的账本共同构成可检查、可回放的本地记录。

### 3.5 教学内核

- 教学法理论单独成文（`docs/teaching-methodology.md`），系统提示词是它的“压缩版”；三个阶段 Agent：Prober（摸底）、Teacher（规划+讲授）、Practice（练习）。
- 会话状态机：**Measure（摸底）→ Plan（依赖计划树）→ Teach（预测-讲解-检查，一步一推理）→ Practice（多轮变式，回忆/辨别/综合）**。
- 提问工具协议：`ask_user_question`（澄清、不计分）、`probe`、`quiz`（选择题）、`recall`、`explain`（自由作答 + 教师预置参考答案）；答案、解释、参考答案随工具调用一并落盘，待答状态不伪造答案。
- 知识图谱保存“命题 + 推理链”，提取带 `coverage` 覆盖度指纹；文档反复强调 **覆盖度 ≠ 掌握度**，图谱也不是能力评分。
- 计划树 `tree` 只属于会话脚手架；FSRS-6 闪卡复习由 `flashcards` 插件提供（读图谱生成回忆卡），并非宿主内置。
- 后台工作：研究、PDF 阅读、演示构建、可视化、提取、审计、worker、子代理；产物卡片回流到会话；`jobs/<id>.json` 记录可恢复任务。

### 3.6 模型与 Provider 层

- BYOK 到底：**没有任何出厂默认模型**；模型槽位只有 `strong` / `cheap` / `vision`，按角色（`prober`、`teacher`、`researcher`、`demoBuilder`、`visualMaker`、`pdfReader`、`extractor`、`auditor`、`sideQuestion`）可覆盖；解析不到就诚实拒绝（503 `models_not_configured`）。
- 接入方式：API Key、订阅连接（ChatGPT/Claude 等）、已安装的 Claude Code CLI、自定义 OpenAI 兼容端点（含本地模型服务）；另有 Antigravity ACP 运行时。
- 有模型目录、价格表、实时费用表、上下文用量与压缩记账（`compaction-accounting.md`）。

### 3.7 插件体系

- 清单：`apiVersion`、`id`、`version`、`minAppVersion`、`description`、`main`、`backend`、`styles`；源码插件放 `plugins/<id>/`，构建产出 `dist/`。
- 信任模型：插件是**受信任的本地代码**，后端跑在宿主 Node 进程、前端跑在页面内，不是沙箱；社区插件默认禁用，需退出 Restricted mode 并逐项开启。
- 宿主所有：身份/兼容性校验、启用状态、生命周期、原生会话契约、持久化/准入、凭据传输、问题/题目卡片外壳、提交路由、统计；插件所有：特性数据、提示词、工具、呈现、算法与产品策略。
- 核心插件（flashcards、coding-questions 等）与社区插件走**同一套 API**（dogfooding），没有宿主内硬编码的领域逻辑。
- 能力契约细分：question types（题型注册 + schema + 判分）、problem types（练习题型）、session kinds（自定义会话种类）、view context（快照/草稿）、tree contract、submissions/images、UI 表面与设置行、后台 worker。
- 作者体验：公开 API 自动生成类型与参考（`docs/plugin-api/` 23 篇），随附 authoring skill ZIP、示例插件、社区目录与更新包校验；文档体量很大（authoring 约 11.8 万字符，session-extension 约 3.6 万字符）。

### 3.8 桌面壳与发布

- Electron 主进程负责窗口、导航白名单、权限守卫、快捷键与偏好编解码、凭据 IPC、临时文件、更新器；渲染进程保持隔离。
- 发布：`electron-builder`；mac 公证签名，Windows 未签名（README 明示 SmartScreen 警告），Linux 提供 AppImage 与 deb；三平台应用内更新。
- 浏览器模式无登录：能访问端口就能读所有会话和设置，只监听 localhost；跨机需显式 `-H 0.0.0.0` 并配置 `LH_ALLOWED_HOSTS`。

### 3.9 测试与工程化

- 测试：Node 原生 `node:test` + `tsx`，627 个测试文件；`tests/fixtures/` 与 fake provider 使模型调用不依赖真实网络。
- `scripts/smoke-*.mjs` 十余个冒烟脚本（核心插件、服务端、桌面偏好、快捷键、压缩运行时、图片运行时、文件路径等）。
- CI 跑 `lint`（仅架构边界规则）、`typecheck`、测试；`release.yml` 管三平台构建与发布；`discord-progress.yml` 自动同步进度。
- 文档体系：`docs/README.md` 索引，规范类契约文档（"normative public behavior"）与历史归档（`docs/archive/` 明确标注不是现行规范）分开。
- `AGENTS.md`：明确“设计决定权属于人，不允许猜”，先调查、提问、出计划，经批准再实现。

## 4. 工程思想

1. **依赖方向就是架构**：纯 core、端口/适配器、组合根在 server；用 lint 把边界变成错误，而不是靠约定。
2. **记录是唯一事实源，视图是投影**：模型上下文与 UI 视图分别从同一份记录派生，不维护第二套账本（练习提交直接复用确认记录，不另建题库账本）。
3. **先落盘再推理，失败要显式**：输入保存成功才允许推理；无默认模型、配置缺失就 503；写失败必须暴露；中止也保存部分输出。
4. **宿主拥有生命周期与持久化，插件拥有领域**：核心功能自己也走插件 API，避免“内部特权路径”。
5. **本地优先、可检查**：纯文本文件、可查看可编辑的提示词、显式数据目录、开源；同时诚实声明“本地存储不等于离线处理”。
6. **恢复路径是一等公民**：409 争用、断线重连、重放、中止、结余写入、侧聊与主会话隔离，都有明确契约与测试，不是异常分支。
7. **理论显式化**：教学理论单独成文，提示词是理论的压缩；提示词按编号分片、可单独覆盖、需显式开关，防止“改了文件却没生效”的隐性行为。
8. **契约先行、文档跟源码**：能力契约写成规范文档，API 参考从同一份公开类型生成；历史设计明确归档。
9. **可评测性内建**：fake provider + fixtures + smoke 脚本，使行为变更可回归、可离线验证。

## 5. 可复用设计清单

| 设计 | 为什么值得复用 | 移植时的注意点 |
|---|---|---|
| 六层边界 + 纯 core + ports/adapters | 领域逻辑可单测、可替换存储与模型 | 用工具强制（lint / dependency-cruiser），否则很快破防 |
| 记录双投影（模型上下文 / UI 视图） | 同一事实源同时服务模型与界面，避免状态漂移 | 投影必须是纯函数；存储里不要混入展示字段 |
| 先保存输入再推理 + 每会话单轮次 + SSE 重放 | 断线不丢进度、并发不乱序、可恢复 | 需要事件序号单调、快照与重放对齐 |
| 断线只卸视图、显式中止才停 Agent | 长任务不会因切页/断网白跑 | 中止也要结算部分输出 |
| 知识图谱（命题 / 推理链 / 覆盖度分离） | 学习记录跨会话沉淀，且不把“覆盖”误当“掌握” | 边由链派生，不单独存；避免变成能力评分 |
| 计划树 + 阶段状态机（摸底→计划→讲授→练习） | 把教学法固化成可校验流程 | 状态迁移要服务端判定，不能只靠提示词 |
| 提问工具协议 + 参考答卷先落盘 | 答案、解析、待答状态都有据可查 | 未作答的问题不能伪造结果 |
| 提示词分片 + 显式覆盖开关 | 用户可改、可对比、升级不冲突 | 合成顺序、空片段、不可读文件的语义要写死 |
| BYOK + 角色槽位 + 诚实拒绝 | 适配多家模型、成本可控 | 需要每角色可覆盖与解析来源可查 |
| 插件能力契约 + 宿主持有生命周期 + 核心自用同一 API | 扩展不污染内核，核心功能不搞特权 | 契约数量要克制，否则作者门槛过高 |
| 数据目录缝 + 版本戳 + 原子写 + delta 设置 | 可搬迁、可升级、可备份 | 设置项删除语义要明确（缺省≠删除） |
| fake provider + fixtures + smoke | 无网络也能验证完整链路 | 为关键恢复路径录 fixture |

## 6. 面向中文用户的缺口

| 方面 | 现状 | 缺口 |
|---|---|---|
| 界面与文案 | 全英文；README/文档/错误信息均英文 | 无中文界面、中文文档、中文报错与引导 |
| 输入与排版 | 支持 `@streamdown/cjk`、KaTeX | 未见输入法组合态、全半角、简繁、中文断行、拼音/术语归一等专门处理 |
| 教学体系 | 面向通用“理解难点”，理论导向 | 未对接中国课标/教材/考纲/考试题型，无错题本、复习计划、周报 |
| 题型与批改 | 选择/回忆/解释/编程题插件 | 无填空、默写、名词解释、简答、计算/证明步骤、作文、翻译、口语等中文常见题型与判分 |
| 内容导入 | 附件按路径传递，PDF 阅读 Agent | 无扫描件/教材/试卷的 OCR 与版面流程，无中文试卷批量导入 |
| 语音 | 云端 STT + 本地 Parakeet（英文为主） | 无中文/中英混读本地语音方案 |
| 模型接入 | OpenAI/Claude/订阅/自定义端点为主 | 无国内厂商预设、人民币计价、余额/限流中文提示、校园网代理与自定义 CA 的一站式配置 |
| 配置 | 设置 delta + 环境变量 + 提示词目录分散 | 缺少单文件总览、来源追踪、向导与诊断命令；对非开发者不够清晰 |
| 插件开发 | API v1 能力庞大、文档超 10 万字符 | 上手门槛高，无国内镜像/索引，无热重载 |
| 评测与调试 | 偏开发测试（单测、smoke） | 缺少面向用户/教研的评测集运行、rubric 校准、轨迹回放、成本/时延面板 |
| 分发 | mac 签名、Windows 未签名、三平台更新 | 无便携版/机房离线模式、国内下载与更新镜像、信创 Linux 适配说明 |
| 合规 | 无未成年人模式、生成内容标识、本地数据导出/删除 | 面向中国场景的合规能力缺位 |
| 许可 | AGPL-3.0 | 学校/企业二次分发与闭源集成有约束，不能直接复制代码 |

## 7. 结论

LearnHarness 的核心价值不在界面或模型，而在**把“学习”做成了一个有状态、可恢复、可扩展、可审计的 Agent 运行时**。对中文场景的改造不应停留在翻译，而要在同一套工程骨架上补齐中文语言层、中国课程与题型、国内模型与分发、清晰配置、评测调试与合规。这构成了《学径》设计方案的出发点。
