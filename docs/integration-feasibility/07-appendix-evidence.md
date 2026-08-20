# 07 — 附录：证据索引

> 结论 → 源码位置的检索表。全部路径相对仓库根 `C:\Users\daydreamer\Desktop\deepseek-harness`，锚点 commit `99f6f02f`。
>
> 「实测」= 阶段 4 真实运行验证（细节见 04-hands-on.md）；其余为只读源码调研。

## A. 对外集成入口

| 结论 | 证据 |
| --- | --- |
| SDK 包存在、纯库 | `packages/sdk/client/package.json:2-26`；`src/index.ts:12-29`（导出清单） |
| SDK 高层 API | `packages/sdk/client/src/api.ts:22`（`DeepSeekHarness`）、:98（`run`）、:146-194（`HarnessSession.run` 等待 idle）、:236-246（`finalResponse`） |
| SDK 底层 client 与进程生命周期 | `packages/sdk/client/src/client.ts:184,203-210`（spawn stdio pipe）、:380（close 阶梯） |
| SDK 协议请求/通知表 | `packages/sdk/protocol/src/types.ts:101-105`、:93-98 |
| SDK 服务端插件 | `packages/sdk/server/src/index.ts:20-46`；`server.ts:190-201`（三方法分派） |
| 运行时 bin | `packages/examples/jsonrpc-demo/package.json:16-18`；`src/runner.ts:25-38`（`DSH_CORDIS_CONFIG` 优先） |
| 官方运行时配置 | `examples/jsonrpc-agent/cordis.yml`；`examples/jsonrpc-agent/minimal.cordis.yml` |
| SDK 端到端可用（实测） | 04-hands-on.md 4.5 |
| CLI bin 与启动脚本 | `apps/cli/package.json:14-16`；根 `package.json:137`（tsx 源码启动） |
| CLI 参数全集 | `apps/cli/src/args.ts:112-190`（`--profile/--patch/--dump-config`、`web`、`plugin`） |
| headless 一次性行为 | `packages/bundle/headless/src/index.ts:96-134`（stdout 输出 :129、退出码 :133）；`src/startup.ts:31-52` |
| headless 实测 | 04-hands-on.md 4.9 |
| profile 模板（仅 web/headless） | `packages/boot/app-boot/src/profile.ts:114-125` |
| Web HTTP 服务与路由注册 | `packages/host/webserver/src/index.ts:59,94,109,125`；`packages/client/connection/src/index.ts:161-194` |
| `/api` 方法全集（45 个） | `packages/host/apiproxy/src/api/rpc-map.ts:24-77` |
| `/api` 特殊物理路由 | `packages/host/apiproxy/src/fetch/handler.ts:254-300` |
| 信封与错误信封 | `fetch/client.ts:339`（client-request）；`fetch/handler.ts:159,165`（server-response）；`api/rpc.schema.ts:37-39`（错误码） |
| prompt/其它 payload schema | `api/sessions.schema.ts:102-116,282-353` |
| 事件帧全集 | `api/events.ts:69-108`（MuxFrame）、:127-155（HostFrame） |
| WS/SSE 端点常量 | `packages/client/connection/src/api-path.ts:7-14` |
| 信任围栏与特权方法 | `packages/client/connection/src/api-request-trust.ts:96-122`；`connection/src/index.ts:89-119` |
| 默认端口 3080 | `packages/boot/cmdline/src/index.ts:14`（`!!js ctx.webStartup.port ?? 3080`）；实测 04-hands-on.md 4.2/4.6 |
| Web `/api` 实测可用 | 04-hands-on.md 4.3-4.8 |
| ACP 包与传输 | `packages/acp/acp/package.json:2,35`；`src/index.ts:444-447` |
| ACP 方法实现 | `acp/src/index.ts:290-302`（initialize）、:308-333（newSession，拒绝 mcpServers :544）、:335-423（prompt）、:425-439（cancel）、:271-285（requestPermission） |
| ACP StopReason 映射 | `acp/src/codec.ts:14-34` |
| MCP 仅 client | `packages/mcp/mcp-client/package.json:2`；`src/index.ts:50-95`（两种 Config）；grep 无 dsh-as-MCP-server |
| 进程内 import 面 | `packages/host/apiproxy/src/index.ts:25-31`（`createApiProxy/toFetchHandler/InProcessApiClient`）；`packages/api/gateway/src/index.ts:90`（`TypertGatewayService`） |
| 插件是官方扩展路径 | 根 `AGENTS.md`；`vendor/cordis/src/registry.ts:92-146`；实测插件加载 04-hands-on.md 4.7 |

## B. 完成信号与流式

| 结论 | 证据 |
| --- | --- |
| turn/end 与 reason 变体 | `packages/core/session/src/types.ts:155-177`（TurnEndReasonMap）、:252（turn/end 事件） |
| 结果载体 assistant/message | `types.ts:273`；写入时机 `packages/core/agent-loop/src/agent.ts:316-323` |
| token 级 chunk | `types.ts:266`；`packages/llm/llm/src/types.ts:312-324`（StreamChunk 全变体） |
| SDK 完成信号 idle | `packages/sdk/protocol/src/types.ts:59-64`；`sdk/client/src/api.ts:180-182` |
| ACP 完成信号 | `packages/acp/acp/src/codec.ts:14-34` |
| prompt 为 fire-and-accept | `api/sessions.schema.ts:295-302`（响应仅 accepted+command）；实测 04-hands-on.md 4.3.4/4.4 |
| 完整事件序列实测 | 04-hands-on.md 4.4（帧原文） |

## C. 会话与存储

| 结论 | 证据 |
| --- | --- |
| SessionStore 方法 | `packages/core/session/src/index.ts:792,830,863,913,968,1081,1055,1063` |
| AgentRegistry | `packages/core/agent/src/index.ts:256,405,424,450,474,549,583,603,613` |
| Agent.cancel | `packages/core/agent-loop/src/agent.ts:134`；`core/agent/src/runtime-types.ts:85` |
| 持久化抽象与后端 | `packages/session/session-persistence/src/index.ts:84,96-240`；JSONL `session-persistence-jsonl/src/index.ts:121`；SQLite `session-persistence-sqlite/src/index.ts:99`、`src/schema.ts:20,108-109` |
| 格式版本 | `core/session/src/types.ts:56`（`SESSION_FORMAT_VERSION=0`） |
| 存储位置（实测） | `DSH_HOME=C:\Users\daydreamer\.dsh`（04-hands-on.md 4.6） |
| 冷会话自动 resume | `docs/api-gateway.md:127` |
| 无外部删除 | `rpc-map.ts:24-77` 全表核对；实测残留会话（PROGRESS 决策 9） |

## D. 工具 / 审批 / 沙箱

| 结论 | 证据 |
| --- | --- |
| ToolDefinition/register/restrict | `packages/core/tools/src/index.ts:222-288,1037,1071,680-685` |
| defineTool | `packages/core/tools/src/schema.ts:545`；示例 `interaction/tool-ask-user/src/index.ts:20-100` |
| 内置工具清单 | 03-capabilities.md 3.2（每个含文件:行号） |
| 审批阻塞式、无超时、policy never | `packages/interaction/user-approval/src/index.ts:257,266-276,304-344,312` |
| 审批应答 HTTP | `fetch/handler.ts:296-299`；`api/approvals.ts:13-20`；帧 `api/events.ts:72-73` |
| 审批应答 ACP | `acp/src/index.ts:271-285` |
| 沙箱三档与平台链 | `sandbox/sandbox/src/index.ts:29,158,175`；`sandbox-policy/src/index.ts:67-75,110`；`sandbox-local/src/index.ts:159-187` |
| 会话当前沙箱档位可见（实测） | `session.list` projections.permissions（04-hands-on.md 4.3.2） |

## E. 模型 / 可观测性 / 其余

| 结论 | 证据 |
| --- | --- |
| llm-deepseek Config 与 env 兜底 | `packages/llm/llm-deepseek/src/index.ts:45,47,62-81,103-107`；按请求解析 :161 |
| llm-pi-ai 配置与非 DeepSeek 路由 | `packages/llm/llm-pi-ai/src/config.ts:65-141`；`src/index.ts:30-53`；`src/catalog.ts:100-109` |
| 结构化输出（无原生，子 agent 强制） | grep `response_format/json_schema` 0 匹配；`subagent-in-process-driver/src/structured.ts:19-49`；`subagent/src/types.ts:125` |
| 错误类型 | `llm/src/error.ts:13`；`llm/src/types.ts:40-51`；`sdk/protocol/src/transport.ts:229,236,256-258`；`api/gateway/src/index.ts:471-489`；`acp/src/index.ts:61-68` |
| 子 agent 服务与 provider | `subagent/src/index.ts:171,212,231,255,270,414`；provider 注册名见 03 文档（`subagent-spawn-in-process/src/index.ts:31` 等）；loop 并发控制 `core/agent-loop/src/constants.ts:6`（`DEFAULT_MAX_PARALLEL_TOOL_CALLS=10`）与 `core/agent-loop/src/index.ts:255-272`（`Config.agents[]`） |
| AGENTS.md 读取与注入 | `context/agent-instructions/src/config.ts:11-14`、`files.ts:267,280,327`、`index.ts:322-348`；实测注入的 system-reminder user/message（04-hands-on.md） |
| token 用量 | `llm/src/types.ts:135-141`；`core/session/src/types.ts:273`；`llm-deepseek/src/translate.ts:53-62` |
| OTel 遥测 | `session-telemetry-otel/src/index.ts:44-51,147,197-218` |

## F. 文档与实现不一致清单（全部）

1. cordis 版本：`vendor/README.md:17`（4.0.0-rc.7）vs `vendor/cordis/package.json:4`（4.0.1）。
2. CLI 帮助示例 `--profile tui`（`apps/cli/src/args.ts:68-69`）但 `PROFILE_TEMPLATES` 无 tui（`profile.ts:114-117`），无模板且目录不存在会抛「profile does not exist」（`profile.ts:376-383`）。
3. `dsh web --host 0.0.0.0`：webserver `Config.host` 类型允许（`webserver/src/index.ts:47`），CLI 主动拒绝（`web-app/src/startup.ts:69-71`）。
4. npm 发布状态：README 声称 `npx @deepseek-ai/dsh web`（`README.md:20`）与 public publishConfig 并存，但仓库内无法确证 registry 实际发布。
5. Web `/api` 的「authoritative contract」注释（`api/index.ts:3`）是仓库内类型层契约，无 OpenAPI/Swagger，非对外稳定性承诺。
6. ACP 协议类型携带 `mcpServers`/`additionalDirectories`，实现明确拒绝（`acp/src/index.ts:541-544`）。
7. Python SDK 版本 dev 占位 `0.0.0.dev0`（`python/sdk/pyproject.toml:7,15`）与 npm 侧 0.1.0-rc.7 不一致。
8. 任务题面的「四个 preset（headless/acp/cli/web）」与代码不符：四个 shipped preset 是 agent preset `standard/code/minimal/cordis`（`apps/cli/config/agent-presets/*/agent.cordis.yml`）；ACP 是独立 server 包、CLI 是启动器 app。

## G. 实测数据文件索引

- 脚本与日志（gitignored `tmp/`）：`tmp/ws-capture.mjs`、`tmp/prompt.mjs`、`tmp/sdk-drive.mjs`、`tmp/concurrent.mjs`、`tmp/feas-plugin.mjs`、`tmp/feas-plugin.cordis.yml`、`tmp/session-history.json`、`tmp/feas-plugin.log`、`tmp/sdk-sessions/`
- 实测转录见 04-hands-on.md。
