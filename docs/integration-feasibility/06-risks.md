# 06 — 风险、阻塞项与缓解措施

> 依据：源码 `路径:行号` + 04-hands-on.md 实测。版本锚点 commit `99f6f02f`（dsh-v0.1.0-rc.7）。

## 6.1 当前做不到的事项

| 事项 | 现状 | workaround | 代价 |
| --- | --- | --- | --- |
| 会话**删除**（外部） | 无删除 RPC（`rpc-map.ts:24-77` 全表无 delete；`SessionStore.enter` 返回的 detach 是内部反注册器，`core/session/src/index.ts:913,950`） | `workspace.archiveSession`（`rpc-map.ts:52`）隐藏会话；或自管存储根按租户丢弃 | 数据仍在存储中；需接受归档语义 |
| SDK 途径的**审批应答** | SDK 协议仅 `initialize/session/prompt/shutdown`（`sdk/protocol/src/types.ts:101-105`） | cordis.yml 里 `user-approval` 配 `policy: 'never'`（立即 rejected，`interaction/user-approval/src/index.ts:312`）；或改用 Web `/api/respond` / ACP `requestPermission` 途径 | 无人值守模式丧失人工审批 |
| 审批**不响应即超时** | 无超时机制，无限等待（`user-approval/src/index.ts:304-344` 注释与实现） | 外层 cancel（`session.cancel`/ACP `session/cancel`）或 policy never | 需要自己的看门狗 |
| agent loop 轮数上限 | 无 `maxTurns` 字段（grep 全仓无） | `maxTokens` 输出上限（`llm-deepseek/src/index.ts:72`）+ 自己的超时/取消 | 长任务可能超预算，需外部控制 |
| 模型原生 JSON-schema 结构化输出 | 无 `response_format`/`json_schema`（grep 0 匹配） | 子 agent `outputSchema` 强制工具（`subagent-in-process-driver/src/structured.ts:49`）/ workflow `agent({schema})` | 需在 dsh 内部编排子任务；或自己解析文本 |
| 多实例默认隔离 | 同 `DSH_HOME` 的实例共享会话存储（实测 04-hands-on.md 4.6） | 每实例独立 `DSH_HOME`/`DSH_SESSION_ROOT` | 编排层负责分配 |
| 多租户 | 无租户概念 | 每租户独立运行时 + 存储根 + 沙箱 workspaceRoot | 进程/资源成本 O(租户数) |
| 鉴权 | Web `/api` 无认证（信任围栏见 6.3）；SDK/ACP 为 stdio 无网络面 | 自建 auth 前置；/api 不暴露到非 loopback | 属于你自己的服务职责 |
| 网页/网络抓取等外部能力 | 工具 `web_search`/`web_fetch` 存在（`packages/web/tool-web/src/search.ts:225, fetch.ts:437`），但受 provider 配置与凭据限制 | 自配 provider 或禁用 | 视需求 |

## 6.2 developer preview 破坏性变更风险与缓解

依据：`README.md:11`（原文 `THERE WILL BE COMPATIBILITY-BREAKING CHANGES`）；根 AGENTS.md「Pre-release stance: foundation over blast radius…rename or repackage freely」；`SESSION_FORMAT_VERSION = 0` 无兼容承诺（`core/session/src/types.ts:56`）；SQLite `SCHEMA_VERSION` 单调递增、旧库拒载（`session-persistence-sqlite/src/schema.ts:20,108-109`）。

依赖了内部/非公开接口的清单（升级时必须重验）：

| 依赖面 | 风险 |
| --- | --- |
| Web `/api` 45 个方法与信封（`rpc-map.ts`、`rpc.schema.ts`） | UI 私有、无版本前缀，任何小版本都可能改 |
| WS 帧类型（`api/events.ts` 的 `MuxFrame`/`HostFrame`） | 同上 |
| `dsh-jsonrpc-agent` bin 与 cordis.yml 插件名 | bin/配置形状可能重命名 |
| SDK 协议 wire（`sdk/protocol`） | `serverInfo.name` 声明 wire-stable，但版本 `0.0.1` 无承诺 |
| 会话事件类型（`SessionEventMap` 与插件合并事件） | merge-extensible，`SESSION_FORMAT_VERSION=0` 随时可改结构 |
| 存储文件格式（JSONL/SQLite） | 无兼容承诺，跨版本升级会拒载旧数据 |

缓解策略：

1. **锁定版本**：镜像/依赖钉在 `dsh-v0.1.0-rc.7`（commit `99f6f02f`）；升级作为独立变更走全量回归。
2. **适配层收敛**：把所有 dsh 调用（spawn、协议字段、事件类型、错误码）收敛到服务内单一适配模块；上游变更只改这一层。
3. **以事件流为唯一事实源**：结果、用量、审计都从 `session.event` 日志重建（`assistant/message`、`turn/end`、`usage`），不依赖瞬时 UI 状态。
4. **升级前对照差异**：`git diff v0.1.0-rc.7..<新版本>` 关注 `packages/sdk/*`、`packages/host/apiproxy/src/api/*`、`packages/core/session/src/types.ts`、`apps/cli/src/args.ts`、cordis.yml 示例。
5. **存储迁移预案**：会话存储无跨版本兼容承诺 → 升级时按「旧版本读旧存储导出 → 新版本重放」或接受丢弃（会话数据可经 `session.export`（`handler.ts:260-271`）导出）。

## 6.3 生产安全隐患

| 隐患 | 依据 | 建议 |
| --- | --- | --- |
| Web `/api` 零鉴权 | 实测外部进程直连成功（04-hands-on.md 4.3）；信任围栏只挡浏览器跨站（`api-request-trust.ts:96-122`） | 不把 dsh web 暴露到非 loopback；或前置反代鉴权；或只用 SDK/ACP（stdio） |
| `--host 0.0.0.0` 被 CLI 拒绝但 webserver 类型允许 | `web-app/src/startup.ts:69-71` vs `webserver/src/index.ts:47` | 保持 CLI 行为（安全默认），确需远程时用反代 |
| 模型侧命令执行/文件写入 | 工具 `bash/pwsh/terminal/read/write/edit`（03-capabilities.md 3.2）；沙箱默认 read-only（`sandbox-policy/src/index.ts:110`），但 `danger-full-access` 可经会话/插件配置打开 | 每会话显式选择沙箱档位；审批 `ask` + 应答通道；生产默认 read-only 或 workspace-write |
| 凭据注入 | SDK 子进程 env 由调用方整体提供（`sdk/client/src/types.ts:31-36`）；dsh 会剥离子进程凭据（`subprocess/src/index.ts:39` 注释） | 用 secret 管理；env 只给子进程所需项 |
| 审批挂起耗尽 | 无超时（6.1） | 服务层看门狗 + policy never + cancel |
| token 成本失控 | 无 maxTurns；maxTokens 默认 256000（`llm-deepseek/src/index.ts:71-72`） | 配额/预算在自己的服务层强制；监控 `usage` 事件 |
| 会话数据隐私 | 事件日志含模型全量上下文，存于 `DSH_HOME`（实测） | 存储加密/租户隔离/定期清理（归档 API） |

## 6.4 未能验证事项（诚实清单）

以下仅有源码依据，未做实连验证（无凭据/场景限制）：

- ACP 协议实连（`dsh-acp-demo` 驱动）
- `/api/respond` 审批/提问应答实连（宿主实例 policy=ask，但未触发审批场景）
- `session.cancel` 实连
- SQLite 后端切换实连
- MCP client 实连
- Python SDK 实测
- 多实例同时写同一 `DSH_HOME` 存储的并发行为
- `session.export` 下载实连
