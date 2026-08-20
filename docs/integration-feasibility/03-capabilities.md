# 03 — 能力清单

> 结论依据为只读源码调研 + 阶段 4 实测；证据格式 `路径:行号`。
>
> 「外部可达性」= 外部服务能不能用、经哪条途径用（HTTP/WS、ACP stdio、SDK stdio、CLI、插件扩展点、仅内部）。

## 3.1 总表

| 能力 | 实现位置 | 外部可达性 |
| --- | --- | --- |
| 会话创建/列表/改名/分叉 | `packages/core/session/src/index.ts:792`（`SessionStore`）、`packages/host/apiproxy/src/api/sessions.ts` | ✅ HTTP：`session.create/list/rename/fork`（wire schema `packages/host/apiproxy/src/api/sessions.schema.ts:102-139`）；✅ SDK（惰性建会话，`sdk/protocol/src/types.ts:34-45`）；✅ ACP（`session/new`） |
| 会话取消 | `packages/core/agent-loop/src/agent.ts:134`（`Agent.cancel`） | ✅ HTTP：`session.cancel`（`sessions.schema.ts:346-352`）；✅ ACP：`session/cancel`（`packages/acp/acp/src/index.ts:425-439`）；❌ SDK 请求表无 cancel（`sdk/protocol/src/types.ts:101-105`） |
| 会话删除 | `enter()` 返回的 detach 反注册器（`core/session/src/index.ts:913,950`） | ❌ 无外部删除 RPC（实测确认；见 PROGRESS 决策 9） |
| 持久化/恢复 | `packages/session/session-persistence/src/index.ts:84`；JSONL（`session-persistence-jsonl/src/index.ts:121`）/ SQLite（`session-persistence-sqlite/src/index.ts:99`） | ❌ 仅内部；HTTP `session.history` 可读全量日志；恢复由宿主自动（冷会话 resume，`docs/api-gateway.md:127`） |
| 会话分支 | `SessionStore.fork`（`core/session/src/index.ts:1081`） | ✅ HTTP：`session.fork`（`sessions.schema.ts:131-139`） |
| 并发会话 | `SessionStore` 持多 live 会话（`core/session/src/index.ts:1063` `list()`） | ✅ 实测：两会话并发 prompt 互不串扰（04-hands-on.md 4.8）；mux 流按 sessionId 混载 |
| 消息 content part | 核心 `ContentBlockMap`：text/reasoning/image/tool-call/tool-result（`packages/llm/llm/src/types.ts:99-105`）；HTTP wire 仅 text+image（`host/apiproxy/src/api/sessions.schema.ts:282-285`） | ✅ HTTP prompt 支持 text/image；SDK `contentBlocks` 传全量核心类型（`sdk/protocol/src/types.ts:34-45`）；❌ 无独立「引用/文件」part（引用语义在 `MessageSource.ContextForm`，`llm/src/message.ts:48-60`） |
| 流式输出 | `SessionEventMap['assistant/chunk']`（`core/session/src/types.ts:266`）；订阅 = Cordis 事件/HTTP WS(`/api/events.mux`) | ✅ token 级（reasoning-delta/text-delta），实测实录 04-hands-on.md 4.4；SDK `session.event` 通知（`sdk/protocol/src/types.ts:51-56`） |
| **完成信号** | `turn/end` + `TurnEndReasonMap`（`core/session/src/types.ts:155-177,252`）；结果在 `assistant/message`（:273） | ✅ HTTP/WS：`turn/end{reason}` + 最后 `assistant/message`；✅ SDK：`session.status: idle` + 事件流（`sdk/protocol/src/types.ts:59-64`）；✅ ACP：`StopReason` 映射（`acp/src/codec.ts:14-34`）。`session.prompt` 响应只含 `{accepted:true}`（实测） |
| 工具系统 | `ToolRuntime.register`（`packages/core/tools/src/index.ts:1037`）、`defineTool`（`src/schema.ts:545`）、白名单 `restrict`（`index.ts:1071`，`allow/deny` :680-685）；内置工具清单见 3.2 | ❌ 无直接外部工具 RPC；✅ 自定义工具经插件扩展点（实测 04-hands-on.md 4.7）；工具调用过程经事件流可见（`tool/call`/`tool/result`） |
| 权限审批 | `ApprovalService.request`（`packages/interaction/user-approval/src/index.ts:257`），阻塞式、**无超时**（:304-344）；`ApprovalOutcome`（`types.ts:29`）；HTTP 帧 `approval/requested|resolved`（`host/apiproxy/src/api/events.ts:72-73`）+ 应答 `POST /api/respond`（`fetch/handler.ts:296-299`） | ✅ Web UI 用 `/api/respond` 应答；✅ ACP `requestPermission`（`acp/src/index.ts:271-285`）；❌ SDK 协议未暴露审批（`sdk/protocol/src/types.ts:101-105`）；不响应 = 工具永久挂起直到 cancel；`policy:'never'` 立即 rejected |
| 模型/provider | `LlmRuntime`（`packages/llm/llm/src/index.ts:284`）、`llm-deepseek`（`llm-deepseek/src/index.ts:62-81` Config）、`llm-pi-ai`（`llm-pi-ai/src/config.ts:65-141`）；按请求解析 key/baseURL（`llm-deepseek/src/index.ts:161`） | ✅ 外部经 env（`DEEPSEEK_API_KEY`/`DEEPSEEK_BASE_URL`，`llm-deepseek/src/index.ts:45,107`）与 cordis.yml/`ctx.settings` 配置；HTTP `llm.providers/llm.models/llm.discoverModels`（`rpc-map.ts:74-76`）+ `session.selectModel`；运行时切换无需重启（按请求解析） |
| 非 DeepSeek 模型 | pi-ai 内置 provider 目录（`@earendil-works/pi-ai`）+ 手声明 OpenAI-compatible 路由（`llm-pi-ai/src/index.ts:30-53`；`SUPPORTED_THINKING_FORMATS` `catalog.ts:100-109`） | ✅ 配置可达（配置文件） |
| sandbox 隔离 | `SandboxProvider`（`packages/sandbox/sandbox/src/index.ts:158`）、`SandboxMode='read-only'|'workspace-write'|'danger-full-access'`（:29）、`sandbox-policy` Config 默认 read-only（`sandbox-policy/src/index.ts:67-75,110`）、平台链 linux:`bwrap→landlock`/darwin:`seatbelt`/win32:`windows-acl(partial)`（`sandbox-local/src/index.ts:159-187`）、E2B 为独立 POC（`packages/e2b/e2b/src/index.ts:74`） | ❌ 仅内部/模型工具层；会话当前档位经 `session.list` 的 projections.permissions 可见（实测）；配置经 cordis.yml |
| 文件操作/代码检索 | `FileSystem` 服务（`packages/fs/fs/src/index.ts:86`）+ 工具 read/write/edit/read_image/glob/grep/str_replace_editor（见 3.2）；fs-observation-policy 强制先读后改（`fs-observation-policy/src/index.ts:98`） | ❌ 无直接外部 RPC；✅ 由 agent 工具执行、结果在事件流 |
| 结构化输出 | 无 provider 原生 JSON schema（grep `response_format/json_schema` 0 匹配）；机制 = 子 agent 强制 `structured_output` 工具（`subagent-in-process-driver/src/structured.ts:19-49`）+ `SubagentStartRequest.outputSchema`（`subagent/src/types.ts:125`）+ workflow `agent({schema})`（`workflow-worker-thread/src/types.ts:43`） | ❌ 仅内部（subagent/workflow/ralph 插件扩展点）；`subagent-acp` 声明 `outputSchema:false`（`subagent-acp/src/index.ts:147`） |
| 中止/超时 | `Agent.cancel`（`agent-loop/src/agent.ts:134`）、`AgentCancelCause`（`core/session/src/types.ts:143-147`）、`timeout-policy`（`guard/timeout-policy/src/index.ts`，`TOOL_TIMEOUT` :25）、工具自声明 `timeoutMs`（`core/tools/src/index.ts:255`） | ✅ 取消：HTTP `session.cancel` + ACP `session/cancel`；❌ SDK 无 cancel；超时：内部/工具声明 |
| 错误类型与传播 | `HarnessError{code}`（`llm/src/error.ts:13`）、`LlmFailure`（`llm/src/types.ts:40-51`）、JSON-RPC `{code,message}`（`sdk/protocol/src/transport.ts:256-258`，-32601/-32603 :229/:236）、Typert `RemoteFailure`（`api/gateway/src/index.ts:471-489`）、ACP `RequestError`（`acp/src/index.ts:61-68`） | ✅ HTTP 信封 `result:{ok:false,error:{code,message,details}}`（实测 session-not-found/session-conflict 码在 `host/apiproxy/src/api/rpc.ts:35-37`）；✅ SDK/ACP 各自错误形状 |
| 子 agent/调度 | `SubagentRuntime`（`subagent/src/index.ts:171`，`start/startContinuable/followup/interrupt/reportFrom`，**无 delegate/spawn/fork 方法**）；6 provider：spawn/fork/acp/claude-code/codex/dsh-sdk；`tool-subagent.maxDepth` 默认 3（`tool-subagent/src/index.ts:98`）；workflow 引擎（`workflow-worker-thread/src/index.ts:112`）；schedule 工具；loop 控制字段为 `maxParallelToolCalls`（`DEFAULT_MAX_PARALLEL_TOOL_CALLS=10`，`core/agent-loop/src/constants.ts:6`；`Config.agents[]` 含 id/provider/model/maxTokens/cwd/sessionId/resumeSessionId，`core/agent-loop/src/index.ts:255-272`），**无 maxTurns 字段**（grep 无），turn 结束由 max-tokens/工具 concludesTurn/abort 决定 | ❌ 仅内部/模型工具；SDK 仅单向通知 `subagent.started/finished`（`sdk/protocol/src/types.ts:66-90`） |
| 存储层 | `SessionPersistence` 抽象（`session-persistence/src/index.ts:84`）+ JSONL/SQLite 后端；通用 KV `Storage`+`DomainFacility.Config.backend`（`storage-domain/src/index.ts:52-57`）；`SCHEMA_VERSION=15`（`session-persistence-sqlite/src/schema.ts:20`）、`SESSION_FORMAT_VERSION=0`（`core/session/src/types.ts:56`） | ❌ 仅内部（进程内服务）；❌ 未发现外置 DB 的对外配置接口（换后端 = 换插件/cordis.yml） |
| 工作区/多项目 | `WorkspaceRegistry`（`workspace/workspace/src/index.ts:92`）：create/get/list/delete/insertBefore/archiveSession；`SessionHeader` 无 workspaceId（按 cwd 派生）；cwd 绑定粒度 = session（header.cwd 不可变）；实证多项目沙箱隔离（`examples/agent-spine-demo/tests/multi-project-sandbox.e2e.ts:90-142`） | ✅ HTTP `workspace.list/create/rename/delete/…`（`rpc-map.ts:46-52`）+ `session.create{workspaceId|cwd}`（`sessions.schema.ts:101-110`）；✅ SDK `initialize.cwd` / ACP `newSession.cwd`；多实例共享 `DSH_HOME` 存储（实测 04-hands-on.md 4.6） |
| AGENTS.md / CLAUDE.md | `packages/context/agent-instructions`：candidates `['AGENTS.md','CLAUDE.md']`（`config.ts:12`）、`discoverInstructionFiles`（`files.ts:267`）、`readBounded` 1MB 上限（`config.ts:14`）、注入点 `agent/pre-step`（`index.ts:322-348`），作为 user 上下文而非 system prompt（实测事件流中可见 system-reminder user/message，04-hands-on.md） | ❌ 仅内部；效果经事件流可见 |
| 可观测性 | Cordis `Logger`（`vendor/cordis/src/logger.ts`）；`session-telemetry`（`session-telemetry/src/index.ts`）+ OTel 导出（`session-telemetry-otel/src/index.ts:147`，默认 DISABLED :51）；`TokenMeter`（`token-meter/src/index.ts:74`）；usage 记录在 `assistant/message.usage`（`core/session/src/types.ts:273`） | ✅ token 用量/统计经 `session.list` projections（实测：sessionStats/tokenUsage/contextPressure/contextBreakdown）；✅ OTel 导出配置可达；❌ 无对外日志流 API |

## 3.2 内置工具清单（名称 → 实现）

| 工具 | 位置 | 工具 | 位置 |
| --- | --- | --- | --- |
| `read` | `packages/fs/tool-fs/src/read.ts:77` | `write` | `packages/fs/tool-fs/src/write.ts:70` |
| `edit` | `packages/fs/tool-fs/src/edit.ts:84` | `read_image` | `packages/fs/tool-fs/src/read-image.ts:131` |
| `str_replace_editor` | `packages/fs/tool-str-replace-editor/src/index.ts:423` | `grep` | `packages/fs/tool-fs-search/src/grep.ts:283` |
| `glob` | `packages/fs/tool-fs-search/src/glob.ts:312` | `bash` | `packages/shell/tool-bash/src/index.ts:243`；persistent `tool-bash-persistent/src/index.ts:370` |
| `pwsh` | `packages/shell/tool-pwsh/src/index.ts:253` | `web_search` | `packages/web/tool-web/src/search.ts:225` |
| `web_fetch` | `packages/web/tool-web/src/fetch.ts:437` | `lsp` | `packages/lsp/tool-lsp/src/index.ts:107` |
| `skill` | `packages/skill/tool-skill/src/index.ts:82` | `todo_write` | `packages/todo/tool-todo/src/index.ts:150` |
| `subagent`（名可配） | `packages/subagent/tool-subagent/src/index.ts:300` | `list_agents` | `packages/subagent/tool-subagent-control/src/list-agents.ts:93` |
| `send_message` | `packages/subagent/tool-subagent-control/src/index.ts:27` | `interrupt_agent` | `packages/subagent/tool-subagent-control/src/index.ts:80` |
| `report` | `packages/subagent/tool-subagent-report/src/index.ts:66` | `workflow` | `packages/workflow/tool-workflow/src/index.ts:217` |
| `ralph` | `packages/workflow/tool-ralph/src/index.ts:413` | `ask_user_question` | `packages/interaction/tool-ask-user/src/index.ts:21` |
| `get_goal`/`create_goal`/`update_goal` | `packages/goal/tool-goal/src/index.ts:196/208/235` | `job_output`/`job_list`/`job_kill` | `packages/jobs/tool-jobs/src/index.ts:303/343/363` |
| `compact` | `packages/compaction/command-compact/src/index.ts:101` | `plan` | `packages/plan/plan-mode/src/index.ts:305` |
| `schedule_create/list/delete` | `packages/schedule/schedule/src/tools.ts:318/400/420` | `terminal_open/send/read/signal/close/list` | `packages/terminal/tool-terminal/src/index.ts:163-386` |
| `session_search/event_search/trace/event_trace/event_read` | `packages/session-query/tool-session-query/src/index.ts:67-110` | `cordis_*`（7 个） | `packages/extensions/tool-cordis/src/index.ts:42-352` |
| `run_code`（保留传输，不可注册） | `packages/core/tools/src/code-mode.ts:298` | | |

## 3.3 注册与白名单（最小写法）

`ToolDefinition`（`packages/core/tools/src/index.ts:222-288`）要求 `output`（schema+render）、`execute(args, exec)`；可选 `timeoutMs`、`presentCall/presentResult`。

`defineTool(options)`（`src/schema.ts:545`）生成定义，然后 `ctx.tools.register(defineTool({...}))`（返回反注册器，`index.ts:1037`）。

白名单：`ctx.tools.restrict({allow: [...], deny: [...]})`（`index.ts:1071,680-685`），需 scoped context（agent.ctx），空 filter/未知名抛错。

最小示例原样见 `packages/interaction/tool-ask-user/src/index.ts:20-100`。

## 3.4 完成信号（结论汇总，最重要）

| 途径 | 完成判定 | 结果取处 |
| --- | --- | --- |
| HTTP/WS（Web 面） | 该 sessionId 的 `turn/end` 事件；`reason.kind==='completed'` 为成功 | 最后一个 `assistant/message` 的 `content` 中 `type:'text'` 块（`reasoning` 块单列）；`session.prompt` 响应无结果 |
| SDK stdio | `session.status` 通知 `idle`（`sdk/protocol/src/types.ts:59-64`） | `HarnessSession.run` 返回 `RunResult.finalResponse`（`sdk/client/src/api.ts:188-193,236-246`） |
| ACP stdio | `prompt` 返回 `StopReason`（映射 `acp/src/codec.ts:14-34`：completed→end_turn、max-tokens→max_tokens、interrupted→cancelled） | ACP 响应消息 |

`TurnEndReasonMap`（`core/session/src/types.ts:155-177`）逐字：

```ts
export interface TurnEndReasonMap {
  completed: { kind: 'completed' }
  aborted: { kind: 'aborted'; reason: TurnEndCancelCause }
  blocked: { kind: 'blocked' }
  error: { kind: 'error'; error: LlmFailure }
  'max-tokens': { kind: 'max-tokens' }
  interrupted: { kind: 'interrupted' }
}
```

## 3.5 审批流（阻塞式、无超时）

- `ApprovalService.request(req): Promise<ApprovalOutcome>`（`packages/interaction/user-approval/src/index.ts:257`）：open turn 内 append `approval/asked` → `await decide(...)` 阻塞 → append `approval/decided`。
- 结束路径（`decide` :304-344）：signal 中止 → `cancelled`；无 answerer/异常 → `unavailable`；`policy==='never'` → 立即 `rejected`（不派发）；**无「不响应即超时」**——不响应 = 永久挂起直到外层 cancel。
- 对外应答：Web 面经 mux 帧 `approval/requested`（rpcId 复用）→ `POST /api/respond`（`fetch/handler.ts:296-299`，`ApprovalResponsePayload{approvalId, outcome}`，`api/approvals.ts:13-20`）；ACP 经 `requestPermission`（`acp/src/index.ts:271-285`，选项 allow-once/reject-once，cancelled→`cancelled`）。

## 3.6 核心类型定义（节选逐字）

### SessionId / SESSION_FORMAT_VERSION（`packages/core/session/src/types.ts:21-31,56`）

```ts
export type SessionId = Branded<'SessionId'>
export function SessionId(id: string): SessionId { return id as SessionId }
export const SESSION_FORMAT_VERSION = 0
```

### SessionHeader（`types.ts:61-99`）

```ts
export interface SessionHeader {
  readonly version: number
  readonly id: SessionId
  readonly createdAt: number
  readonly cwd?: string
  readonly parentSession?: SessionId
  readonly seedLength?: number
  readonly origin?: 'subagent'
  readonly delegationDepth?: number
  readonly agentPreset?: string
}
```

### Message 族（`packages/llm/llm/src/message.ts:129-156`）

```ts
export interface Message {
  readonly id: MessageId
  readonly role: 'system' | 'user' | 'assistant'
  readonly content: ContentBlock[]
  readonly source: MessageSource
}
export interface UserMessage extends Message { readonly role: 'user' }
export interface AssistantMessage extends Message {
  readonly role: 'assistant'
  readonly source: ModelMessageSource
}
export interface ToolResultMessage extends Message {
  readonly role: 'user'
  readonly content: [ToolResultBlock]
  readonly source: ToolMessageSource
}
```

### SessionEvent 信封（`types.ts:404-436`，节选）

```ts
export type SessionEvent<T extends SessionEventType = SessionEventType> = {
  [K in SessionEventType]: {
    type: K
    seq: number
    time: number
    data: SessionEventMap[K]
    ignorable?: true
  } & (K extends SurfaceEventType ? {
    sourceEventSeqs?: number[]
    surfaceOp?: SurfaceOp
  } : object)
}[T]
```

### StreamChunk（`packages/llm/llm/src/types.ts:312-324`）

```ts
export type StreamChunk =
  | { type: 'block-start'; index: number; blockType: ContentBlockType }
  | { type: 'text-delta'; index: number; text: string }
  | { type: 'reasoning-delta'; index: number; text: string }
  | { type: 'tool-call-delta'; index: number; id: CallId; name?: string; argumentsDelta: string }
  | { type: 'block-end'; index: number; block: ContentBlock }
  | { type: 'usage'; usage: TokenUsage }
  | { type: 'finish'; reason: FinishReason; replayState?: ReplayEnvelope }
```

### TokenUsage（`types.ts:135-141`）

```ts
export interface TokenUsage {
  inputTokens: number
  outputTokens: number
  cacheReadTokens?: number
  cacheWriteTokens?: number
  reasoningTokens?: number
}
```

### Plugin（`vendor/cordis/src/registry.ts:92-146`）

```ts
export type Plugin<T = any> = Plugin.Function<T> | Plugin.Constructor<T> | Plugin.Object<T>
export namespace Plugin {
  export interface Base<T = any> {
    name?: string
    Config?: StandardSchemaV1<any, T>
    inject?: Inject
    provide?: string | string[]
    intercept?: Dict<boolean>
  }
  export interface Function<T = any> extends Base<T> { (ctx: Context, config: T): any }
  export interface Constructor<T = any> extends Base<T> { new (ctx: Context, config: T): any }
  export interface Object<T = any> extends Base<T> { apply(ctx: Context, config: T): any }
}
```

### Context（`vendor/cordis/src/context.ts:16-33`）

```ts
export interface Context {
  [symbols.isolate]: Dict<symbol>
  [symbols.intercept]: Dict
  root: this
  baseUrl?: string
  events: EventsService
  logger: LoggerService
  reflect: ReflectService
  registry: RegistryService
}
```

### Service Provider/Consumer —— capability seam 三角色模式（`docs/glossary.md:9`；Service Definition 示例 `ShellExecutor`，`packages/shell/shell/src/index.ts:65`）

```ts
export abstract class ShellExecutor extends Service {
  constructor(ctx: Context) { super(ctx, 'shell') }
  get sandboxMode(): SandboxMode | undefined { return undefined }
  abstract resolve(request: ShellExecRequest): ShellExecSpec
  abstract run(spec: ShellExecSpec): Promise<ShellRunResult>
  abstract start(spec: ShellExecSpec): ShellProcess
}
```

Provider/Consumer 注册是 effects（`ctx.effect()`/`ctx.on()`），registry `register()` 返回 disposer（`packages/AGENTS.md`）。

## 3.7 文档与实现不一致（本阶段发现）

- 核心 `Session` 类型位于 `packages/core/session`（而非名字更接近的 `packages/session`——后者是持久化/投影/标题等子包群）。
- 会话 CRUD 并非「仅内部」：create/fork/rename/cancel/list 有对外 HTTP 端点（`rpc-map.ts:25-36`）；但 delete 无外部端点。
- 未见其他 A/B 组结论层面的文档与代码冲突。
