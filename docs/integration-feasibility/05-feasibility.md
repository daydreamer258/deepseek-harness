# 05 — 可行性论证与集成方案

> 服务背景（用户给定）：Node.js/TypeScript 常驻后端、对外 HTTP、容器化多实例；关注会话管理、流式输出、完成信号、并发隔离、权限管控、鉴权；多租户与自定义工具待定。
>
> 证据以源码 `路径:行号` 与 04-hands-on.md 实测为准。

## 5.1 需求对齐（逐条）

| 关注点 | dsh 现状 | 依据 | 缺口 |
| --- | --- | --- | --- |
| 会话管理 | ✅ 创建/列表/改名/分叉/恢复/并发，HTTP（`rpc-map.ts:25-36`）与 SDK 均可用；持久化 JSONL/SQLite 由 cordis.yml 选定（`examples/jsonrpc-agent/minimal.cordis.yml:78-82`、`session-persistence-sqlite/src/index.ts:99`）；冷会话自动 resume（`docs/api-gateway.md:127`） | 实测 session.create/fork/history；`SessionStore`（`core/session/src/index.ts:792`） | ❌ 无外部**删除** RPC（工作区归档 `workspace.archiveSession` 可作替代，`rpc-map.ts:52`）；无会话级鉴权/所有权概念 |
| 流式输出 | ✅ token 级（`assistant/chunk` 的 `reasoning-delta`/`text-delta`，`core/session/src/types.ts:266`）；WS mux 与 SDK `session.event` 均实况推送 | 实测完整帧序列（04-hands-on.md 4.4） | 无 |
| **完成信号** | ✅ 三条途径均有：HTTP/WS 看 `turn/end{reason}`（`types.ts:155-177,252`）；SDK 看 `session.status: idle`（`sdk/protocol/src/types.ts:59-64`）；ACP 看 `StopReason`（`acp/src/codec.ts:14-34`）；结果取最后 `assistant/message`（`types.ts:273`） | 实测（turn/end completed + finalResponse + idle） | 无 |
| 并发隔离 | ✅ 单实例多会话并发、mux 帧按 sessionId 区分、每会话独立 cwd 与沙箱 | 实测两会话并发互不串扰（04-hands-on.md 4.8）；多项目沙箱测试（`examples/agent-spine-demo/tests/multi-project-sandbox.e2e.ts:90-142`） | ⚠️ 多**实例**默认共享 `DSH_HOME` 存储（实测 04-hands-on.md 4.6）——实例间隔离需自行分设 `DSH_HOME` |
| 权限管控 | ✅ 会话级沙箱三档（`SandboxMode`，`sandbox/src/index.ts:29`，会话当前值可见于 `session.list` projections.permissions）；审批流阻塞式（`ApprovalService.request`，`interaction/user-approval/src/index.ts:257`），外部可经 `/api/respond` 或 ACP `requestPermission` 应答；`policy:'never'` 立即拒绝（:312） | 源码确证；审批实连未测 | ⚠️ **SDK 协议无审批通道**（`sdk/protocol/src/types.ts:101-105`）——SDK 部署必须在 cordis.yml 配 `approval policy: never`，否则审批触发时工具永久挂起（无超时，`user-approval/src/index.ts:304-344`） |
| 鉴权 | ❌ Web `/api` 无认证，仅 loopback+trustedHosts 信任围栏（`api-request-trust.ts:96-122`）+ 特权方法钉死 loopback（`connection/src/index.ts:89-119`）；SDK/ACP 走 stdio 无网络面 | 实测零鉴权直连成功；源码确证 | **鉴权必须由你自己的服务层提供**；dsh 不建议暴露到非 loopback |
| 多租户（待定） | ❌ 未找到租户概念（匿名身份 `anonymous-user-id` 仅统计用）；存储按 cwd/DSH_HOME 分 | 源码确证 | workaround：每租户独立 `DSH_HOME`/`DSH_SESSION_ROOT` + 沙箱 `workspaceRoot` 限目录；成本 O(租户×进程) |
| 自定义工具（待定） | ✅ 官方扩展路径：插件 + `defineTool`（`core/tools/src/schema.ts:545`）+ `ctx.tools.register`（`index.ts:1037`）+ 白名单 `restrict`（:1071） | 实测最小插件加载并收到事件（04-hands-on.md 4.7） | 插件随 dsh 版本升级需维护 |

## 5.2 集成方案

### 方案 A（推荐）：SDK 子进程运行时（stdio JSON-RPC）

- 我的服务与 dsh 是**父子进程**关系：每个 dsh 实例是独立 node 子进程（`dsh-jsonrpc-agent <cordis.yml>`），stdio 走 newline-delimited JSON-RPC。
- 优点：进程隔离（dsh 崩溃不连坐服务）、类型完整、凭据与存储根完全受控、完成信号内建、与 Python 生态同构。

```mermaid
graph LR
  U[用户 HTTP 请求] --> S[我的 Node 服务<br/>auth/限流/路由]
  S -->|spawn stdio JSON-RPC| R1[dsh 运行时实例 A<br/>DSH_HOME=A, 沙箱=cwdA]
  S -->|spawn stdio JSON-RPC| R2[dsh 运行时实例 B<br/>DSH_HOME=B, 沙箱=cwdB]
  R1 --> M[模型 provider<br/>DeepSeek / 兼容端点]
  R2 --> M
  S -->|SSE/WS 转发 chunk| U
  R1 -.->|session.event 通知| S
  R2 -.->|session.event 通知| S
```

**端到端流程**（全部基于实测过的接口）：

1. 我的服务收到 HTTP 请求（auth 后）。
2. 从运行时池取（或 spawn）一个 `dsh-jsonrpc-agent`，env 注入 `DEEPSEEK_API_KEY`/`DEEPSEEK_BASE_URL`（自配 provider）与 `DSH_SESSION_ROOT`（按租户隔离），启动参数指向自己的 cordis.yml（`src/runner.ts:25-38`）。
3. `harness.start()` → `initialize {cwd, provider, model}`（`sdk/client/src/api.ts:62-80`）。
4. `harness.session(sessionId).run(userText, { onNotification })`（`api.ts:146-194`）：
   - 内部发 `session/prompt` → 收 `session.event` 流（`assistant/chunk` token 级）→ 把 chunk 转发给用户（SSE/WS）；
   - 直到 `session.status: 'idle'` 返回 `RunResult`。
5. `finalResponse`（最后 `assistant/message` 的 text 块，`api.ts:236-246`）作为最终结果返回用户。
6. 运行时按策略复用（多会话/多请求共享一个实例，会话间由 sessionId 隔离）；关闭走 `harness.close()`（EOF→SIGTERM→SIGKILL 阶梯，`client.ts:380`）。

**关键代码骨架**（实测脚本 `tmp/sdk-drive.mjs` 的行为，非虚构）：

```ts
import { DeepSeekHarness } from '@deepseek-ai/dsh-sdk-client'

const runtime = new DeepSeekHarness({
  launch: {
    command: process.execPath,
    args: ['--import', 'tsx/esm', 'packages/examples/jsonrpc-demo/src/bin.ts', 'my.cordis.yml'],
    cwd: runtimeDir,
    env: { ...process.env, DEEPSEEK_API_KEY, DEEPSEEK_BASE_URL, DSH_SESSION_ROOT },
    requestTimeoutMs: 5 * 60_000,
  },
  cwd: tenantWorkspace, provider: 'deepseek-official', model: 'deepseek-v4-pro',
})

const result = await runtime.run(text, {
  onNotification: (n) => { if (n.method === 'session.event') relayChunk(n.params) },
})
// result.finalResponse → 完整回复；result.events → 全事件日志（可审计/计费）
```

**部署形态**：容器 Node ≥24；镜像内 = 你的服务 + dsh 运行时产物（本仓库 `pnpm install && pnpm run build` 后的 `lib/` 产物或发布后的 npm 包）+ 一份 cordis.yml；端口只开你自己的服务端口（dsh 子进程无网络面）；凭据经 env/secret 注入；每租户（或每工作区）一个运行时实例 + 独立 `DSH_SESSION_ROOT`。

**并发**：同一运行时多会话并发（实测成立）；跨租户 = 多运行时。

**失败处理**：请求超时用 `requestTimeoutMs`；子进程崩溃 → `TransportClosedError`（`client.ts:38-44`）→ 服务层重试/重建；会话恢复 = 同 sessionId 再次 prompt（持久化回放，`SessionStore.fork`/resume 语义）；进程级超时用你自己服务的看门狗（dsh turn 无全局超时，工具超时靠 `timeoutMs` 声明，`core/tools/src/index.ts:255`）。

### 方案 B（备选）：Web `/api` 复用（仅当需要复用已运行的 dsh Web 会话）

```mermaid
graph LR
  U[用户] --> S[我的服务]
  S -->|POST /api/session.*| D[dsh web 实例<br/>loopback 或 trusted-host]
  D -->|WS /api/events.mux 帧| S
  D --> M[模型 provider]
  S -->|POST /api/respond 审批应答| D
```

- 流程：`session.create` → `session.prompt`（fire-and-accept）→ 订阅 `WS /api/events.mux` 收集 `session/event` 帧 → `turn/end` 判定完成 → 最后 `assistant/message` 为结果（实测实录 04-hands-on.md 4.4）。
- 适用：已有/复用运行中的 dsh web 场景；同机 loopback 可用；跨容器需 `--trusted-host` 且特权方法仍仅 loopback。
- 代价：私有接口无稳定性承诺；审批需实现 `/api/respond` 应答（或 policy never）；无鉴权须自建代理。

## 5.3 风险与阻塞项 → 详见 06-risks.md

## 5.4 结论

**现阶段：有条件可行。**

判断依据（全部落在代码或实测上）：

1. 推荐途径（SDK stdio JSON-RPC）**实测端到端跑通**：外部 Node 脚本发起一句指令 → 拿到完整回复 + 完成信号 + token 级流（04-hands-on.md 4.5）。
2. 你的服务关注点中，会话管理/流式/完成信号/并发隔离/权限管控（会话沙箱 + 审批 + policy never）均有代码级依据；鉴权与多租户是**缺口**，需自建。
3. 主要条件是接受 developer preview 的破坏性变更风险并做版本锁定 + 适配层（06-risks.md）。

**条件与工作量估算**：

| 条件 | 说明 | 人天 |
| --- | --- | --- |
| 版本锁定 + 适配层 | 锁定 `dsh-v0.1.0-rc.7`（本报告锚点）；把 SDK/协议调用收敛进一个适配模块 | 1-2 |
| SDK 运行时集成 MVP | 打包运行时产物、进程池/生命周期、initialize/prompt/run、流式转发、错误映射（`TransportClosedError` 等） | 3-5 |
| 鉴权 + 租户/工作区隔离 | 自建 auth；每租户 DSH_HOME/SESSION_ROOT + 沙箱 workspaceRoot | 2-3 |
| 审批策略 | cordis.yml 配 `policy: never`（无人值守）或走方案 B 的 `/api/respond` 实现人工审批 | 1-2 |
| 可观测性/计费 | 用量从 `assistant/message.usage`/`session.list` projections 提取（实测字段已见） | 1-2 |
| 删除/归档 | 用 `workspace.archiveSession` 作删除替代 | 0.5 |
| **合计** | | **约 8-15 人天** |
