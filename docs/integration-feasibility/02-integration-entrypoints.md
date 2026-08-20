# 02 — 对外集成入口（全部途径查证与排序）

> 问题：一个外部 Node.js 服务想调用 dsh 的能力，有哪些途径？
>
> 全局前提：`README.md:11` 原文 `DeepSeek Harness is currently in _developer preview_ and is iterating rapidly. THERE WILL BE COMPATIBILITY-BREAKING CHANGES.`——本文列出的所有导出名/路由名/配置字段在首个 tagged release 前无兼容性承诺。
>
> 证据格式 `路径:行号`；「实测」标注 = 阶段 4 真实跑通。

## 途径总表与排序

| 序 | 途径 | 证据强度 | 可行性 | 稳定性 | 实现成本 |
| --- | --- | --- | --- | --- | --- |
| 1 | **TS SDK `@deepseek-ai/dsh-sdk-client`（spawn 子进程，stdio JSON-RPC）** | 代码确证 + **实测跑通** | 高 | 公开 API 面，但 developer preview | 低（一次 import + 一次 run） |
| 2 | **CLI `dsh --profile headless "<task>"`（stdout）** | 代码确证 + **实测跑通** | 高 | 公开 CLI 行为，输出无 schema | 最低（spawn 读 stdout） |
| 3 | **ACP server `dsh-acp-demo`（stdio JSON-RPC）** | 代码确证（未实连） | 中 | 协议跟随外部 `@agentclientprotocol/sdk@0.25.1` | 中（需 ACP 客户端） |
| 4 | 进程内 import 库（apiproxy/gateway/服务，自组 Cordis） | 代码确证 | 低-中 | 内部实现细节 | 高（需懂 Cordis 组装） |
| 5 | **Web `/api` HTTP + WS（默认 3080）** | 代码确证 + **实测跑通** | 中 | UI 私有接口、无稳定性声明、loopback 信任围栏 | 中 |
| 6 | MCP | 代码确证：dsh 仅为 MCP **client** | 不可（不是调用 dsh 的途径） | — | — |
| 7 | 写插件 | 代码确证 + **实测加载** | 高（扩展能力用） | 插件接口即官方扩展面 | 中（需随 dsh 升级维护） |

**推荐路线**：途径 1（SDK）。**备选**：途径 2（一次性任务）/ 途径 3（agent 协议集成）/ 途径 5（复用已运行的 Web 会话，需接受私有接口风险）。

## 1. npm 客户端 SDK（存在；推荐）

三个 npm 包 + 一个 Python 包，全部 `publishConfig.access: public`、无 `private`（`packages/sdk/client/package.json:5-7` 等）。**仓库内无法确证已发布到 npm**（发布脚本 `scripts/release/publish.ts` 存在，`README.md:20` 声称 `npx @deepseek-ai/dsh web` 可用，但 registry 状态仓库内不可验证）。

| 包 | 职责 |
| --- | --- |
| `@deepseek-ai/dsh-sdk-client` | 客户端库：spawn `dsh-jsonrpc-agent` 子进程、JSON-RPC 驱动、`DeepSeekHarness`/`HarnessClient`/`HarnessSession`（`packages/sdk/client/package.json:3`） |
| `@deepseek-ai/dsh-sdk-protocol` | wire 类型 + newline-delimited JSON-RPC 传输（`packages/sdk/protocol/src/types.ts:1-9`） |
| `@deepseek-ai/dsh-sdk-jsonrpc-server` | 服务端插件（stdio server，`packages/sdk/server/package.json:3`） |
| Python `deepseek-harness-sdk` | 同构 SDK（`python/sdk/pyproject.toml:6`，版本仍为 dev 占位 `0.0.0.dev0`，:7） |

公开导出（`packages/sdk/client/src/index.ts:12-29` 原样）：

```ts
export { DeepSeekHarness, HarnessSession } from './api.ts'
export type { RunOptions } from './api.ts'
export { HarnessClient, RequestTimeoutError, SdkProtocolError, TransportClosedError } from './client.ts'
export type { NotificationSubscription } from './client.ts'
export { JsonRpcResponseError } from '@deepseek-ai/dsh-sdk-protocol'
export type { ContentBlock, DeepSeekHarnessOptions, HarnessClientOptions, HarnessNotification, NotificationFilter, RunResult } from './types.ts'
```

关键签名：

- `new DeepSeekHarness(options: DeepSeekHarnessOptions)`（`src/api.ts:33`）：`{ launch: HarnessClientOptions, cwd?, provider?, model?, maxTokens? }`；默认 `provider='deepseek-official'`、`model='deepseek-v4-flash'`（:40-41）
- `harness.run(input: string | ContentBlock[], options?: RunOptions): Promise<RunResult>`（:98）
- `RunResult = { sessionId, finalResponse: string, events: SessionEvent[], notifications }`（`src/types.ts:62-71`）——run 等待 `session.status: 'idle'` 结束（`src/api.ts:180-182`）
- `HarnessClientOptions = { command, args?, cwd?, env?, requestTimeoutMs?, shutdownTimeoutMs?, disposeEofGraceMs?, disposeGraceMs? }`（`src/types.ts:23-45`）；env 传对象时**整体替换**父环境（调用方自管凭据策略，:31-36）

协议方法（`packages/sdk/protocol/src/types.ts:101-105`）：`initialize {cwd,provider,model,maxTokens?}`、`session/prompt {sessionId,contentBlocks}→{messageId}`、`shutdown`；通知 `session.event {sessionId,event}`、`session.status {sessionId,status:'idle'|'running'}`、`subagent.started/finished`。错误码 -32601/-32603（`transport.ts:229,236`）。

**最小示例（实测版）**——本次实测脚本 `tmp/sdk-drive.mjs` 的完整行为（04-hands-on.md 4.5）：import 构建产物 → `new DeepSeekHarness({ launch: { command: process.execPath, args: ['--import','tsx/esm','packages/examples/jsonrpc-demo/src/bin.ts','<cordis.yml>'], cwd, env: {...process.env, DEEPSEEK_API_KEY, DEEPSEEK_BASE_URL, DSH_CWD, DSH_SESSION_ROOT} }, cwd, provider:'deepseek-official', model:'deepseek-v4-flash' })` → `await harness.run('Reply with exactly: PONG')` → `result.finalResponse`。实测得到完整回复与 `turn/end completed`。

官方示例配置：`examples/jsonrpc-agent/cordis.yml`（完整无人值守组合）与 `examples/jsonrpc-agent/minimal.cordis.yml`（最小组合：sdk-jsonrpc-server + llm-deepseek + sandbox + subprocess + terminal-bash + fs-local + agent-spine + persistent-bash + str-replace-editor + JSONL 会话）。bin 入口 `dsh-jsonrpc-agent <path/to/cordis.yml>`（`packages/examples/jsonrpc-demo/package.json:16-18`，`DSH_CORDIS_CONFIG` env 优先，`src/runner.ts:25-30`）。

稳定性：SDK 面是**公开 API**（`serverInfo.name` wire-stable），但 developer preview 无版本化承诺。

## 2. Web UI（默认 3080）背后的 HTTP/WS API（存在；UI 私有接口）

- HTTP 服务：`WebServer` Service（`packages/host/webserver/src/index.ts:59`，node:http+upgrade）；`/api` 前缀路由与 WS 升级注册在 `packages/client/connection/src/index.ts:161-194`；SPA 静态由 `frontend-static`（`packages/host/frontend-static/src/index.ts:93-109`）注册为 fallback。
- 默认端口 3080：`port: !!js ctx.webStartup.port ?? 3080`（`packages/boot/cmdline/src/index.ts:14`）；`dsh web` 支持 `--host/--port/--trusted-host`，且**CLI 层拒绝 `--host 0.0.0.0`**（`packages/bundle/web-app/src/startup.ts:69-71`，虽然 webserver `Config.host` 类型允许，`webserver/src/index.ts:47`）。
- 路由全集：见 3.2 节代码清单 `packages/host/apiproxy/src/api/rpc-map.ts:24-77`（45 个 unary 方法，11 个域）+ 特殊物理路由（`fetch/handler.ts:254-300`：`GET /api/events.mux|host`（SSE/WS）、`GET|HEAD /api/session.export`、`POST /api/respond`）+ 事件帧 `MuxFrame`（`api/events.ts:69-108`）与 `HostFrame`（:127-155）。
- 信封与 payload schema：`api/rpc.schema.ts`、`api/sessions.schema.ts` 等 zod schema；无 OpenAPI/Swagger（grep 无）。`session.prompt` 的 wire content 仅 `text`/`image`（`sessions.schema.ts:282-285`）。
- 信任围栏：`isTrustedApiRequest`（`packages/client/connection/src/api-request-trust.ts:96-122`）——Host 必须 loopback 或命中 `trustedHosts`；`sec-fetch-site: cross-site` 拒绝；Origin 须与 Host 同源。另有 `PRIVILEGED_METHODS`（`connection/src/index.ts:89-119`）把 `settings.*`/`credentials.*`/`agentPreset.*`/`host.pickDirectory|openPath`/`llm.discoverModels` 钉死在 loopback。
- **实测**：外部进程零鉴权打通 `session.list/create/prompt/history`、WS mux 流、并发隔离（04-hands-on.md 4.3-4.8）。
- 稳定性：**内部实现细节（UI 私有）**，无版本前缀、无稳定性声明；跨主机（容器）调用需配置 `--trusted-host`（web-app README：`trustedHosts` 配置）且特权方法仍仅 loopback。

## 3. headless 模式（存在；一次性子进程，非常驻）

`--profile headless` = `['@deepseek-ai/dsh-base','@deepseek-ai/dsh-headless']`（`packages/boot/app-boot/src/profile.ts:114-117`）。runner（`packages/bundle/headless/src/index.ts`）：`inject=['agentDefaultModel','agents','sessions']`（:28），`Config{task}`（:36-38），`run()` 关键行为：`agent.followup(userMessage)`（:122-125）→ `io.stdout.write(outcome.text + '\n')`（:129）→ 退出码 `completed→0` 否则 `1`（:133）。多词 task 自动 join 空格（`src/startup.ts:52`）。无 `--json`、无结构化输出。

**实测**：`pnpm dsh --profile headless "Reply with exactly: PONG"` → stdout 输出回复、exit 0（04-hands-on.md 4.9）。

稳定性：公开 CLI 行为，输出格式无 schema。

## 4. ACP（存在；stdio JSON-RPC，可作子进程驱动）

- 包 `@deepseek-ai/dsh-acp`（"Automation-only Agent Client Protocol server…over JSON-RPC stdio"，`packages/acp/acp/package.json:2`）；bin `dsh-acp-demo [--config path]`（`packages/examples/acp-demo/package.json:16-18`）；root 脚本 `demo:acp`（`package.json:140`）；示例配置 `examples/acp-agent/cordis.yml`。
- 传输：stdio newline-delimited JSON-RPC（`acp/src/index.ts:444-447`）；协议消息类型来自外部依赖 `@agentclientprotocol/sdk@0.25.1`（`package.json:35`），字段定义不在本仓库。
- 实现的方法（`acp/src/index.ts`）：`initialize`（返回 `protocolVersion`、`agentInfo {name:'deepseek-harness-acp',version:'0.0.1'}`、`agentCapabilities.promptCapabilities {image:true, audio:false, embeddedContext:false}`、`authMethods:[]`，:290-302）、`authenticate`（空实现 :304）、`newSession`（读 `cwd` 须绝对路径；**拒绝** `additionalDirectories`(:541-543) 与 `mcpServers`(:544)，:308-333）、`prompt`（→ `{stopReason}`，:335-423）、`cancel`（`agent.cancel({kind:'user'})`，:425-439）、权限 `requestPermission`（:271-285）、输出 `agent_message_chunk`（:233-236）。
- 完成信号：`StopReason` 映射 `turnEndToStopReason`（`acp/src/codec.ts:14-34`）。
- 限制：无认证（`authMethods:[]`）、单 in-flight prompt（:338-340）。
- 稳定性：公开协议但跟随外部 SDK；automation-only。**未实测实连**。

## 5. MCP（dsh 是 client，不是 server）

`@deepseek-ai/dsh-mcp-client`（`packages/mcp/mcp-client/package.json:2`）把外部 MCP server 的工具注册到 `ctx.tools`（工具名 `mcp__<serverName>__<rawName>`，`src/index.ts:1-5`）；配置 `StdioConfig {transport:'stdio', serverName, command, args, env, cwd, toolCallTimeoutMs, failOnStartupError, reconnect}`（:50-73）或 `StreamableHttpConfig`（:76-95）；依赖 `@modelcontextprotocol/sdk ^1.12.0`。**未找到 dsh 对外作为 MCP server 的实现**（ACP 桥还显式拒绝 `mcpServers`）。→ MCP 不是外部调用 dsh 的途径。

## 6. CLI 非交互模式（存在；`dsh --profile headless "<task>"`）

launcher（`apps/cli/src/args.ts`）：`--profile`、可重复 `--patch`、`--dump-config`、`--dump-default-config`；`web` 子命令 = `--profile web` 别名（:156）；`plugin` 子命令转发 pnpm（:171）；launcher 之后的一切参数原样透传给 booted app（:127-129）。bin：`apps/cli/package.json:14-16`。结构化输出：无（`--dump-config` 只能打印组合树）。

## 7. 直接 import 成库（可行但需自组 Cordis）

所有包 ESM（`"type":"module"`）。除 SDK client 外，其余是 Cordis 插件/服务，须 `boot`（`@deepseek-ai/dsh-app-boot`）或手工 `ctx.plugin(...)` 组装，无单函数「import 即用」入口。最接近程序化 API 的：`@deepseek-ai/dsh-host-apiproxy` 的 `createApiProxy`/`toFetchHandler`/`InProcessApiClient`（`packages/host/apiproxy/src/index.ts:25-31`；`toFetchHandler(api).fetch(Request)` 映射为纯 fetch，`fetch/handler.ts:243`）+ `@deepseek-ai/dsh-api-gateway` 的 `TypertGatewayService`（`packages/api/gateway/src/index.ts:90`）。Agent 工厂形态：`agents.create({ sessionId, meta:{cwd}, agentOptions:{provider,model} })`（`packages/bundle/headless/src/index.ts:111-119`、`packages/sdk/server/src/server.ts:223-231`）。稳定性：内部实现细节。

## 8. 写插件（官方主要扩展路径，非调用路径）

「everything is a plugin」（根 AGENTS.md）：`ctx.plugin()`/`ctx.effect()`/`ctx.on()`；插件形态 = 服务类或函数插件（named-export `name`/`inject`/`Config`/`apply`）；能力缝 = Service Definition/Provider/Consumer（`docs/glossary.md:9`）；分发 = bundle 包（`dsh.bundle.patch → cordis.patch.yml`）+ `dsh plugin add <pkg>`。**实测**：最小函数插件经 file URL 加载并收到事件（04-hands-on.md 4.7）。这是**扩展 dsh 能力**（加工具/加服务）的路径，与「调用」正交。

## 排序理由（可行性 × 稳定性 × 成本）

1. SDK：进程隔离（崩溃不连坐宿主）、类型完整、TS/Python 同构、完成信号内建（idle→finalResponse）、凭据与存储根可由 env 完全控制——外部服务最像「调用一个能力」的形态；风险集中在 developer preview 的接口变更，用版本锁定 + 适配层缓解。
2. CLI headless：成本最低但每次冷启动、无流式、无结构化输出、无法多会话复用。
3. ACP：标准 agent 协议、适合与现有 ACP 客户端生态集成，但实现面窄（无认证、拒绝 mcpServers）。
4. 进程内 import：性能最好但把 dsh 的快速迭代直接带进宿主进程，升级成本最高。
5. Web `/api`：功能最全（45 方法 + 事件流 + 审批应答），但无稳定性声明 + 信任围栏 + 特权方法 loopback 限制，容器化跨主机部署需要额外网络层。
6. MCP 不可用于调用 dsh。
7. 插件路径用于定制能力时叠加在 1/2/3 之上。
