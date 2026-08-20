# 独立调查记录（阶段 A）

> 本文件在阅读报告任何结论章节之前写成，只依据仓库源码。唯一读过的报告内容是 `README.md:1-20`（版本锚点与文档索引），不含结论摘要与实测章节。
>
> 代码基线：`HEAD = 9f8e6a5baa98f4925482f3eba6f2a3056d50ece7`；`git diff 99f6f02..HEAD --stat` 显示两者之间只有 `docs/integration-feasibility/` 9 个新增文件，无任何源码差异，因此行号对报告锚点同样成立。

## 1. 外部 Node 服务调用 dsh 的途径

调查方法：枚举 `packages/` 下所有对外传输/协议包（`sdk/`、`acp/`、`api/`、`host/`、`mcp/`、`hooks/`）、`apps/` 下的 bin，以及 `examples/` 中可运行的 `cordis.yml`；再从各包 `package.json` 的 `private` 字段判断是否可被外部安装。

| 途径 | 入口代码 | 传输 | 可用性判断 |
|---|---|---|---|
| **TS SDK（stdio JSON-RPC）** | 客户端 `packages/sdk/client/src/api.ts:23`（`DeepSeekHarness`）/ `:126`（`HarnessSession`）；服务端插件 `packages/sdk/server/src/server.ts:53`；线协议 `packages/sdk/protocol/src/types.ts:93-104` | 子进程 stdio、换行分隔 JSON-RPC | **最接近公开接口**。三个包均 `private: false`，`0.1.0-rc.7`；`packages/sdk/protocol/src/types.ts:1-8` 明说该文件是 server 与 client 共享的线类型，`serverInfo.name` 声明为 wire-stable |
| **Python SDK** | `python/sdk/README.md:20-26`，同一条 JSON-RPC 线协议 | 同上 | 同上；`deepseek-harness-sdk` 已发 PyPI（README 声明），自带 runtime 二进制 |
| **ACP（Agent Client Protocol over stdio）** | `packages/acp/acp/README.md:11-24`；bin `packages/examples/acp-demo/package.json:18`（`dsh-acp-demo`） | stdio JSON-RPC，外部标准协议 | `private: false`。README 自述"automation-only … transport adapter, not a UI integration"，方法集是 ACP 标准而非 dsh 私有 |
| **headless CLI 子进程** | `apps/cli/src/args.ts:67`；runner 语义 `packages/bundle/headless/README.md:7` | 进程参数 + stdout + 退出码 | 面向人类 CLI，非结构化输出（只打印最后一条非空 assistant 文本），可用但契约弱 |
| **Web `/api` HTTP + WebSocket** | 方法表 `packages/host/apiproxy/src/api/rpc-map.ts:24-77`；路由与信任栅栏 `packages/client/connection/README.md:5,9`；HTTP 服务器 `packages/host/webserver/README.md:5` | POST `/api/<method>` + 两条下行 WebSocket | **内部实现细节**。`packages/host/apiproxy/README.md:5` 明确这是"The API gateway shared by every client"，即 Web UI 的 BFF；无任何"外部可调用"承诺 |
| **Typert Remote Gateway** | `packages/api/gateway/src/index.ts:1-4`、`packages/api/remotes/README.md:5-9` | 承载在上面的 `/api` 之上 | 内部：README 明说 "Client business packages depend on this facade"，是同一 Web 栈的内层 |
| **Cordis 插件（同进程）** | `docs/cookbook/adding-a-tool.md:7-38` | 无传输，同进程 | 需要外部服务本身就是 dsh 进程的一部分，不是"外部服务调用 dsh" |
| **Claude Code / Codex hook 桥** | `packages/hooks/hooks-claude-code/src/index.ts:242` | dsh 调用外部 hook | 方向相反：是 dsh 出站调外部脚本，不是外部调 dsh |

**明确不存在的途径**：dsh 没有 MCP server。`packages/mcp/README.md:5-9` 只列出 `mcp-client/`，其作用是"connects to external MCP servers and registers their tools on `ctx.tools`"（`packages/mcp/mcp-client/README.md:5`）。dsh 只能作为 MCP 客户端消费别人，不能被别人当 MCP server 消费。

**稳定性判断**：仓库根 `CLAUDE.md` 的"Pre-release stance"整节声明当前无外部消费者、可自由改名重排；`packages/sdk/protocol/src/types.ts` 只对 `serverInfo.name` 一个字段声明 wire-stable。因此即使是 SDK，也只有"这一个字符串"有稳定承诺，其余线类型没有兼容性保证。

## 2. 外部如何判断一轮处理完成、结果从哪取

**SDK 路径（有明确答案）**：
- `session/prompt` 只返回入队回执，不返回轮次结果：`packages/sdk/server/src/server.ts:132-143` 返回 `{ messageId: message.id }`；`packages/sdk/server/README.md:46` 直书 "There is no per-prompt result — `MessageId` identifies inbox admission only; clients that own an automation interval must define and observe that interval themselves."
- 完成信号是 **whole-agent 的 `session.status = idle`**，不是"这条 prompt 完成"。服务端把 `agent/status` 原样转成 `session.status`：`packages/sdk/server/src/server.ts:75-77`。`AgentStatus` 语义见 `packages/core/agent/src/runtime-types.ts:43-50`（`idle` = 没有 driver 在跑）。
- TS 客户端 `HarnessSession.run` 的做法：`packages/sdk/client/src/api.ts:169` 先拿 `messageId`，`:176` 用 `isInboxReceipt` 等到自己这条消息的 `agent/inbox/spliced` 回执后才开始收，`:180-182` 收到本 session 的 `status === 'idle'` 才结束。这一"先等回执再等 idle"的顺序是必要的，否则会被上一轮残留的 idle 提前结束。
- 结果取法：`packages/sdk/client/src/api.ts:230-241` `finalResponse()` 从收集到的事件里**倒序找最后一条 `assistant/message`**，拼接其 `text` 块。也就是说"结果"是客户端从事件流里挑出来的，协议本身不给。
- 已知后果（我自己推断，非文档）：如果同一 session 上有并发/排队的多条 prompt，`run()` 返回的是那个"活动区间"内最后一条 assistant 消息，不保证对应本次 prompt。`packages/sdk/server/README.md:26` 也说 "it does not assign an assistant message or `turn/end` to that prompt"。

**ACP 路径**：有真正的 per-prompt 结算。`packages/acp/acp/README.md:24` 描述 `session/prompt` "waits for admission plus, once queued, whole-Agent idle and ordered output delivery"，并返回 `stopReason`（`end_turn` / `cancelled`）。但同一 README 第 34 段也承认 "the bridge does not claim a prompt-specific turn outcome" —— 区间仍是 whole-Agent 的。

**Web `/api` 路径**：`session.prompt` 返回 `{ accepted: true }`（`packages/host/apiproxy/src/api/sessions.ts:347-353`），同样不是轮次结果，必须自己订阅事件流。

**headless CLI**：进程退出即完成，stdout 是最后一条非空 assistant 文本，退出码 0/1（`packages/bundle/headless/README.md:7`）。

## 3. 会话创建与管理、并发是否串状态

- SDK 侧：一个 sessionId 对应一个 agent，未知 id 在首次 prompt 时惰性创建（`packages/sdk/server/src/server.ts:203-235`）。并发首次 prompt 由 `sessionCreations` 这张 in-flight Promise 表去重（`:207-215`），不会创建两个 agent。
- 隔离机制：`packages/core/agent/README.md`（"Initiating Agent scope"节）说明 `AgentLoop` 把每个 driver 跑在 initiator 边界内，"Concurrent drivers remain isolated"；每个 agent 有自己的 `agent.ctx` 作用域，工具/监听器注册都是 agent-local。
- 事件流是**全局**的：`packages/sdk/protocol/src/types.ts:46-51` 注明 `session.event` 覆盖 "every session in the runtime, not only SDK-created ones"。过滤在客户端做：`packages/sdk/client/src/client.ts:361-372` `subscribeSessionTree` 按 sessionId 及后代关系过滤。**外部若自己实现客户端而忘了过滤，就会串。**
- 判断：**agent/session 层不串状态；线协议层是共享广播，隔离责任在客户端。**
- 一个真实限制：`packages/sdk/server/README.md:45` —— 线协议没有 per-session close，SDK 创建的 agent 一直活到进程 shutdown。长跑服务里 session 数量只增不减，是内存增长点。

## 4. 权限审批机制

- 判定顺序：工具调用先过 pre-dispatch 决策 `PreToolDecision`（`packages/core/tools/src/index.ts:582-590`），只有决策为 `ask` 才进审批；默认是 `allow`。
- `ask` 走 `ctx.approval`（`packages/core/tools/src/index.ts:1693-1725`）。**fail-closed**：没有 approval 服务 → deny（`:1694-1698`）；没有 agent → deny（`:1701-1704`）；`unavailable` → deny（`:1723-1726`）。
- 策略层：`docs/subsystems/approval.md:36` —— `ask` 委派给 answerer 链，无 answerer 时链尾落到 `unavailable`（即拒绝）；`never` 直接 `rejected`。
- **是否阻塞**：审批是 `await approval.request(...)`，在工具执行前阻塞该次调用；但它不阻塞整个进程，同 agent 的这一步会挂住直到 answerer 回答或超时。
- **外部怎么响应**：只有 ACP 路径有线上的应答方法 —— `session/request_permission`（`packages/acp/acp/README.md:25`，"Clients may answer automatically"）。**SDK 的 JSON-RPC 线协议里没有任何审批请求/应答方法**（`packages/sdk/protocol/src/types.ts:93-104` 的请求表只有 `initialize`/`session/prompt`/`shutdown`，通知表 `:86-91` 只有四个，无审批）。Web 路径有 `POST /api/respond`（`packages/host/apiproxy/src/api/approvals.ts:4`）。
- 实际部署里通常不触发：`examples/jsonrpc-agent/cordis.yml` 全文 89 行没有任何 approval / permission-presets 插件，bash 与 fs 工具直接可用。审批主要来自 sandbox 提权（`packages/sandbox/sandbox/src/escalation.ts:1-16`）和 hook 返回 `ask`（`packages/hooks/hooks-claude-code/src/index.ts:242`）。
- 结论：**SDK 集成下审批不是常规路径；但一旦触发，SDK 侧无法应答，只能被 deny。**

## 5. 鉴权与生产暴露风险

- **没有鉴权。** `packages/host/webserver/README.md:21`："**No TLS, auth, or origin policy** — binding a non-loopback address exposes the server to that network; deployment hardening … is deliberately out of scope for the dev-facing v1."
- `/api` 上有的是**可达性栅栏，不是身份认证**。`packages/client/connection/README.md:9` 结尾原文："The fence is a reachability policy, not authentication; the Web carrier provides no authentication layer."
- 栅栏内容：每个 `/api` 请求的 `Host` 头必须是 loopback 或命中 `trustedHosts`（DNS-rebinding 防御），跨站标记会被拒；特权方法集（`host.pickDirectory`、`host.openPath`、整个 settings / credentials 面、agentPreset 的读/复制/删除）被钉死在 loopback（`packages/client/connection/README.md:5,9`）。
- `dsh web --host 0.0.0.0` 被**有意不支持**，直到有认证层（`packages/client/connection/README.md:9`）。`packages/host/webserver/README.md:9` 只接受 `127.0.0.1` 和 `0.0.0.0` 两个绑定值。
- SDK/ACP 走 stdio 子进程，没有网络面，鉴权问题转化为"谁能启动这个进程"。这是这两条路径相对 Web 的安全优势。
- **代码执行边界**：`examples/jsonrpc-agent/README.md:44` 对 minimal 变体的原话是 "Bash and absolute editor paths can modify any path available to the runtime process, so run this variant only against a disposable checkout or container." 沙箱是可组合插件（`packages/sandbox/`），默认组合里不一定有。

## 6. 自定义工具 / 插件注册方式

- 一个 Cordis 插件，`inject: ['tools']`，在 `apply(ctx)` 里 `ctx.tools.register(defineTool({...}))`（`docs/cookbook/adding-a-tool.md:11-38`）。注册是 effect：插件 fiber 释放即注销（`docs/cookbook/adding-a-tool.md:40`）。
- 参数按 `ParameterSchemaSpec` 声明，registry 在 `execute` 前校验（`docs/cookbook/adding-a-tool.md:44`）。
- 挂载方式是在 `cordis.yml` 里加一行（`examples/jsonrpc-agent/cordis.yml` 全文即为范例）。SDK 侧通过 `DSH_CORDIS_CONFIG` 或 `cordis` 选项指定配置文件（`examples/jsonrpc-agent/README.md:31`）。
- 限制：SDK server 创建 agent 时**不做 preset 组合**，工具必须在全局层（`packages/sdk/server/src/server.ts:219-222` 的注释原文："No preset composition: this server's compositions keep the model-facing rows in the host plane"）。想按会话给不同工具集，需要自己先接 roster。
- 外部服务写的插件必须是 ESM，且被 `cordis.yml` 的解析器清单认到（根 `CLAUDE.md` 约定节）。

## 我在阶段 A 未能确定的点

- SDK 的 npm 包是否真的已发布到公网 registry：只看到 `private: false` 与 `version: 0.1.0-rc.7`，未联网核实。
- 同一 session 并发多条 prompt 时 `run()` 返回值的具体错配行为：由代码推断（`api.ts:230-241` 取最后一条 assistant），未实测。
- Web `/api` 是否有非浏览器客户端可用的稳定文档：未找到；判断为"无"，但属于"未找到"而非"证明不存在"。
