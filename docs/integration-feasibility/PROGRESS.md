# PROGRESS — DeepSeek Harness 接入可行性分析

## 版本锚点（阶段 0）

| 项 | 值 |
| --- | --- |
| commit SHA | `99f6f02fecdb7dff40c3fbc9470f5907c29f74ca` |
| 提交日期 | 2026-08-17 19:03:17 +0800 |
| 分支 | `master` |
| git describe | `dsh-v0.1.0-rc.7` |
| 起始 `git status --short` | 空（工作区干净） |
| 本机 Node / pnpm / git | v24.13.0 / 11.7.0 / 2.37.0.windows.1 |

## 阶段状态

- [x] 阶段 0：准备 —— 完成；`docs/` 已存在含上游内容 → 输出目录 `docs/integration-feasibility/`
- [x] 阶段 1：架构与插件系统 —— 完成
- [x] 阶段 2：对外集成入口 —— 完成（8 条途径全部查证 + 实测前 4 条）
- [x] 阶段 3：能力清单 —— 完成（16 类能力 + 核心类型）
- [x] 阶段 4：实测 —— 完成
- [x] 阶段 5：可行性论证 —— 完成（结论：有条件可行；8-15 人天）
- [x] 阶段 6：写文档 —— 完成（9 个文件）
- [x] 收尾：git status 对照（见末尾）

## 产出文件

`docs/integration-feasibility/`：README.md、01-architecture.md、02-integration-entrypoints.md、03-capabilities.md、04-hands-on.md、05-feasibility.md、06-risks.md、07-appendix-evidence.md、PROGRESS.md。

doc-budgets 门禁清单（`scripts/doc-budgets.manifest.json`）仅枚举 9 个具体文件，不含本目录 → 不影响 `verify-doc-budgets`。

## 实测记录（阶段 4）

**环境发现（重要）**：宿主机环境本身已有一个 dsh Web GUI 运行在 `http://127.0.0.1:3080`（任务上下文所指向的这个 GUI）。本任务自起的 `pnpm dsh web --port 3080` 以 EADDRINUSE 失败退出（`packages/boot/app-boot/src/index.ts:800` 抛出，webserver `Service.init` 监听失败）。因此 **API 实测对象是正在运行的宿主机 dsh 后端**——这反而是最强的外部可达性证据。随后又用 `--port 3099` 自起了独立实例验证自托管形态。

1. ✅ `pnpm install && pnpm run build` 完成（exit 0）；产物被 .gitignore 覆盖（node_modules/、lib/、*.tsbuildinfo、apps/web/dist/）
2. ✅ 无凭据实测：用仓库自带 mock LLM（`pnpm mock:llm`，`packages/test-support/llm-mock-server`，默认 127.0.0.1:8000/v1）+ `DEEPSEEK_API_KEY=mock-key-123` + `DEEPSEEK_BASE_URL=http://127.0.0.1:8000/v1` 完成全部模型相关实测
3. ✅ 外部进程直连 HTTP API（无鉴权、无需浏览器）：
   - `GET /` → 200 SPA HTML（含 `window.__DSH_BOOT__` 插件清单）
   - `POST /api/session.list` → 200 `{type:"server-response",rpcId,result:{ok,value:{items:[...]}}}`；payload 为 `{type:"client-request",rpcId,method,payload}`
   - `POST /api/session.create`（payload `{cwd}`）→ 200 返回 sessionId+agentPreset
   - `POST /api/session.prompt`（payload `{sessionId,mode:"queue",content:[{type:"text",text}]}`）→ 200 `{accepted:true}`（fire-and-accept，结果走事件流）
   - `POST /api/session.history` → 全量事件日志
   - curl 直接 POST 遇 Windows 引号问题报 400 "body is not JSON"（carrier 层行为实录）；Invoke-WebRequest/node fetch 正常
   - 健康检查：**未找到**独立 health 端点；`GET /` 200 可作存活探针
4. ✅ 推荐途径（SDK JSON-RPC stdio）端到端跑通：外部 node 脚本 import 构建产物 `packages/sdk/client/lib/index.js` 的 `DeepSeekHarness`，spawn `dsh-jsonrpc-agent`（`packages/examples/jsonrpc-demo`，源码启动），`initialize` → `run("Reply with exactly: PONG")` → 收到 `session.event`/`session.status` 通知 → 以 idle 结束，`finalResponse` = mock 回复，`turn/end reason: completed`；耗时约 24s（含子进程冷启动）
5. ✅ 流式事件序列完整实录（WS `/api/events.mux`，Node 24 全局 WebSocket 捕获）：
   - 连接即收 `session/subscribed`（lastSeq 基线）→ prompt 后收 `session/queue` → `agent/inbox/spliced` → `turn/start` → `step/start` → `assistant/chunk`（reasoning-delta/text-delta/block-start/block-end/usage/finish(reason:stop)）→ `assistant/message`（含 usage）→ `step/end` → `turn/end{reason:{kind:"completed"}}`，另有 `session/projection`（sessionStats/tokenUsage/contextPressure/contextBreakdown）
   - 同一条 mux 流混载所有会话的帧，以 sessionId 区分（并发隔离依据）
   - `GET /api/events.mux`（无 upgrade 头）返回 `426 Upgrade Required`（`packages/client/connection/src/index.ts:150-155`）—— 宿主实例为 WS-only
6. ✅ 最小自定义插件：`tmp/feas-plugin.mjs`（函数插件，`export const name` + `apply(ctx)`，`ctx.on('session/event', …, {global:true})`），在 minimal.cordis.yml 副本中追加一行 `- id: feas-plugin / name: file:///…`，经 `dsh-jsonrpc-agent` 加载成功（日志：loaded + 收到 turn/end）。踩坑实录：`name: !!js new URL(…).href` 会因返回对象报 `name.startsWith is not a function`，改为字面量 file URL 字符串解决
7. ✅ 并发：两个会话（不同 cwd）经 Promise.all 同时 prompt，各自独立完成，回复 ALPHA-PONG / BETA-PONG 互不串扰（3.1s）；配合第 5 条混载帧的 sessionId 隔离，并发隔离成立
8. ✅ CLI headless 一次性：`pnpm dsh --profile headless "Reply with exactly: PONG"`（mock env）→ stdout 直接输出最终回复文本、exit 0
9. ✅ 自托管 web 实例：`pnpm dsh web --port 3099`（mock env）冷启动约 60s 后打印 `dsh web: http://127.0.0.1:3099`；create/prompt/history 全闭环，27 个事件、turn/end completed、mock 回复；与 3080 实例共享同一 DSH_HOME 存储（session.list 可见同一批会话）
10. ✅ 真实模型推理（宿主机 3080 实例，用户自己的凭据）：两轮 prompt 由 deepseek-v4-pro 实际回答（第一轮中文被测试侧 Invoke-WebRequest 编码损坏为 `?`，模型如实回答；第二轮用 node fetch 正确 UTF-8 发送「请只回复两个字：乒乓」，模型回复「乒乓」）——证明 UTF-8 全链路与真实推理可行，token 用量真实记录（usage 事件）

**测试残留**：误发一次 `session.create{ sessionId:'-' }` 在宿主 DSH_HOME 存储留下一个 id 为 `-` 的会话（cwd=C:\Users\daydreamer）。外部无删除 RPC（能力发现），无法通过 API 清理，已如实记录。

**明确未验证**：ACP 协议实连（仅有源码依据）；审批/提问的 `POST /api/respond` 实连（live 宿主 policy=ask 但未触发审批场景）；session.cancel 实连；SQLite 后端切换实连；MCP client 实连；python SDK 实测；多实例同时写同一 DSH_HOME 存储的行为。

## 决策日志

| # | 决策 | 理由 |
| --- | --- | --- |
| 1 | 输出目录定为 `docs/integration-feasibility/`（新建目录，全部文档放其下，不修改 docs/ 下任何已有文件） | 阶段 0 检查确认 `docs/` 已存在且含上游内容（architecture.md、api-gateway.md、config-catalog.md 等），按任务指示走「已存在」分支 |
| 2 | 调研采用 4 个只读子代理并行（架构 / 集成入口 / 能力清单 A / 能力清单 B），主代理负责阶段 4 实测与最终撰写、关键结论复核 | 仓库大、阶段多，并行调研可缩短总时长；证据纪律写入每个子代理提示词，主代理用 grep/read 对最关键的集成入口结论逐一复核 |
| 3 | `pnpm install && pnpm run build` 以后台任务运行，安装/构建期间同步开展只读调研 | 构建耗时不可控，与调研无依赖关系 |
| 4 | 子代理只读、不落盘：调研结果以最终消息返回，由主代理统一写入文档目录 | 避免多个代理同时写文件冲突，也保证证据格式统一 |
| 5 | 无模型凭据的实测方案：用仓库自带的 mock LLM（`pnpm mock:llm`）充当 DeepSeek 端点 | 任务允许无凭据时跳过真实推理但接口连通性必须实测；mock 端点由仓库自身提供，能走通完整 agent loop 与流式事件 |
| 6 | 实测接口的选择：直接用 curl/Invoke-WebRequest/Node 打 HTTP API 与 WS 流，不用浏览器抓包 | 外部进程直连本身就是要验证的目标；且事后发现 3080 就是宿主 GUI 自身，等价于「抓 Web UI 与后端实际通信」 |
| 7 | 自起 `dsh web --port 3080` 失败（EADDRINUSE）后，不绕过宿主实例，改为把宿主实例当实测对象 + 另起 3099 自托管实例 | 宿主实例就是用户要集成的真实形态；直接测它证据最强 |
| 8 | 实测产生的文件（脚本、会话、日志）全部放 `tmp/`（.gitignore 已覆盖）；SDK 会话用 `DSH_SESSION_ROOT=tmp/sdk-sessions` 隔离 | 边界纪律：git status 只允许多出新文档目录 |
| 9 | 测试残留（id 为 `-` 的会话、宿主 DSH_HOME 中新增的测试会话）不手动清理 | 无外部删除 API；存储在工作区之外；如实记录比删除更安全 |

## 未完成与未验证清单

- 未验证（仅源码依据）：ACP 实连、`/api/respond` 审批应答实连、session.cancel 实连、SQLite 后端实连、MCP client 实连、Python SDK 实测、多实例共享存储并发写入行为
- 未做：`git add/commit/push`（按纪律禁止）
- 宿主 DSH_HOME 中的测试会话未清理（无删除 API；见决策 9）
