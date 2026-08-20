# 04 — 实测记录（hands-on）

> 全部命令在本机 Windows 10、Node v24.13.0、pnpm 11.7.0 上执行，commit `99f6f02fecdb7dff40c3fbc9470f5907c29f74ca`（dsh-v0.1.0-rc.7）。
>
> 所有「原始输出」为命令实际返回，未作改动；含中文的输出偶见控制台编码显示为 `?` 或乱码，这是 Windows PowerShell 控制台的显示/发送编码问题（见 4.3 节实测结论），不是 dsh 的问题。

## 4.1 构建

```powershell
pnpm install && pnpm run build
```

结果：`exit 0`。`build` = `npm run build:lib && npm run build:web`（`package.json:20`），含两轮 `tsc -b` + `tsdown`（host/client 两面，`package.json:22-23`）与 Vite 前端构建（`package.json:24`）。构建产物 `node_modules/`、`lib/`、`*.tsbuildinfo`、`apps/web/dist/` 均在 `.gitignore`（`.gitignore:3-5,33`）覆盖内。

## 4.2 环境发现：3080 已被宿主 GUI 占用

```powershell
$env:DEEPSEEK_API_KEY='mock-key-123'
$env:DEEPSEEK_BASE_URL='http://127.0.0.1:8000/v1'
pnpm dsh web --port 3080
```

原始输出（关键行）：

```
Error: dsh: plugin tree failed to load: failed to apply loader entry include (cordis:include):
failed to apply loader entry webserver (@deepseek-ai/dsh-host-webserver):
listen EADDRINUSE: address already in use 127.0.0.1:3080
```

即：本会话所依附的 DeepSeek Harness Web GUI 自身就是一个跑在 3080 的 dsh web 实例。

后续 API 实测对象为该宿主实例（等价于「抓 Web UI 与后端的实际通信」）；另起 `--port 3099` 自托管实例验证独立部署形态（见 4.6）。

## 4.3 HTTP API 实测（外部进程直连，无鉴权）

信封格式（源码依据 `packages/host/apiproxy/src/fetch/client.ts:339` 与 `handler.ts:159,165`）：

- 请求：`{"type":"client-request","rpcId":"<any string>","method":"session.list","payload":{...}}`
- 响应：`{"type":"server-response","rpcId":"<echo>","result":{"ok":true,"value":{...}}}` 或 `result:{ok:false,error:{code,message,details}}`

### 4.3.1 `GET /`（存活探针）

```
HTTP 200  text/html; charset=utf-8  LEN=12357
<!doctype html><html lang="zh-CN"><head><script>window.__DSH_BOOT__ = {"rev":"43dc23d354c7","entries":[{...插件清单...}]}...
```

**结论**：无独立健康检查端点；`GET /` 200 可用作存活探针。

### 4.3.2 `POST /api/session.list`

请求：

```json
{"type":"client-request","rpcId":"probe-1","method":"session.list","payload":{}}
```

响应（截取首条 item 的字段结构）：

```json
{"type":"server-response","rpcId":"probe-1","result":{"ok":true,"value":{"items":[
  {"sessionId":"session-19b62431-...","updatedAt":1787157603056,"running":false,"blank":true,
   "cwd":"C:\\Users\\daydreamer\\Desktop\\deepseek-harness","agentPreset":"standard",
   "projections":{"asOfSeq":2,"values":{"sessionStats":{...},"title":null,"goal":null,
     "tokenUsage":{"uncachedInputTokens":0,...},"permissions":{"options":["read-only","workspace-write","danger-full-access"],"currentValue":"workspace-write"},
     "imageLimits":{"maxImageBytes":5242880,"maxImagesPerMessage":20,...}}}}
]}}}
```

### 4.3.3 `POST /api/session.create`

请求：`payload: {"cwd":"C:\\...\\deepseek-harness\\tmp\\feas-test"}`

```json
{"type":"server-response","rpcId":"probe-2","result":{"ok":true,"value":{"sessionId":"session-276eccd0-08a7-41de-8c26-20f9449cd094","agentPreset":"standard"}}}
```

### 4.3.4 `POST /api/session.prompt`

请求：`payload: {"sessionId":"...","mode":"queue","content":[{"type":"text","text":"..."}]}`

```json
{"type":"server-response","rpcId":"probe-3","result":{"ok":true,"value":{"accepted":true}}}
```

**关键结论**：`session.prompt` 是 fire-and-accept，响应不含答案；结果全部经事件流送达（见 4.4）。

### 4.3.5 `POST /api/session.history`

请求：`payload: {"sessionId":"..."}` → 200 返回全量事件日志（111 KB，269 个事件，字段 `{header, events}`，events 每项为 `{event:{type,seq,time,data}, view?}`）。

### 4.3.6 边界行为实录

- curl.exe 直接传 JSON body 因 Windows 引号处理损坏 JSON → `HTTP 400 body is not JSON`（carrier 层，`handler.ts:293`）。换 Invoke-WebRequest / Node fetch 正常。**不是 dsh 缺陷，是测试工具编码问题。**
- `GET /api/events.mux`（无 `Upgrade` 头）→ `HTTP/1.1 426 Upgrade Required`，响应头 `connection: Upgrade`、`upgrade: websocket`，body `upgrade required`：宿主实例对这两个路径的普通 GET 在共享 fetch handler 里直接拒绝（`packages/client/connection/src/index.ts:150-155`，先于 api-proxy 的 SSE 分支 `fetch/handler.ts:254-258` 执行）。
- 中文编码实测：第一轮用 Invoke-WebRequest 发「请直接回复 OK 两个字」→ 存储事件里的消息文本变成 `????? OK ???`（PowerShell 字符串 body 非 UTF-8 序列化的测试侧问题）；模型如实回复「内容不清晰，请说明需求」。第二轮用 Node fetch（正确 UTF-8）发「请只回复两个字：乒乓」→ 消息文本原样入库，模型回复「乒乓」。**结论：dsh 全链路 UTF-8 正常，测试侧需注意编码。**

## 4.4 流式事件序列实录（WS `/api/events.mux`）

用 Node 24 全局 WebSocket 从外部进程订阅（脚本 `tmp/ws-capture.mjs`，过滤 sessionId 后打印 JSONL）。

一轮完整交互（turn 2）的真实帧序列（节选，`→` 后为 payload 要点）：

```
{"type":"server-request","rpcId":"01a56e9f...","method":"session/subscribed",
 "payload":{"type":"session/subscribed","sessionId":"session-276eccd0-...","lastSeq":268}}        ← 订阅基线
{"type":"server-request",...,"method":"session/queue","payload":{"type":"session/queue","sessionId":"...","items":[{"id":"6615080c-...","placement":"queued","message":{"content":[{"type":"text","text":"请只回复两个字：乒乓"}],...}}]}}   ← 队列快照
{"type":"server-request",...,"method":"session/event","payload":{"type":"session/event","sessionId":"...","event":{"type":"agent/inbox/spliced","seq":269,...,"inserted":[...]}}}
{"type":"server-request",...,"method":"session/event","payload":{"type":"session/event","sessionId":"...","event":{"type":"turn/start","seq":270,"time":1787157759157,"data":{"turn":2}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"step/start","seq":272,...,"data":{"turn":2,"step":1}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"user/message","seq":273,...,"data":{"content":[{"type":"text","text":"请只回复两个字：乒乓"}]}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/chunk","seq":274,...,"chunk":{"type":"block-start","index":0,"blockType":"reasoning"}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/chunk","seq":275,...,"chunk":{"type":"reasoning-delta","index":0,"text":"The"}}}}
...（reasoning-delta 连续 token；seq 288 出现 "乒乓"）...
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/chunk","seq":301,...,"chunk":{"type":"block-start","index":1,"blockType":"text"}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/chunk","seq":302,...,"chunk":{"type":"text-delta","index":1,"text":"乒乓"}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/chunk","seq":303,...,"chunk":{"type":"block-end","index":0,"block":{"type":"reasoning","text":"The user is asking me to reply with exactly two characters: \"乒乓\"..."}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/chunk","seq":305,...,"chunk":{"type":"usage","usage":{"inputTokens":221,"outputTokens":28,"cacheReadTokens":13312,"reasoningTokens":26}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/chunk","seq":306,...,"chunk":{"type":"finish","reason":{"kind":"stop"}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"assistant/message","seq":307,...,"message":{"role":"assistant","content":[{"type":"reasoning","text":"..."},{"type":"text","text":"乒乓"}],"source":{"kind":"model","provider":"deepseek-official","model":"deepseek-v4-pro"},"id":"6ccce5cb-..."},"usage":{"inputTokens":221,"outputTokens":28,"cacheReadTokens":13312,"reasoningTokens":26}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"step/end","seq":308,...,"data":{"turn":2,"step":1}}}}
{"type":"server-request",...,"method":"session/event","payload":{...,"event":{"type":"turn/end","seq":309,"time":1787157760887,"data":{"turn":2,"reason":{"kind":"completed"}}}}}
```

同流中还夹杂其他会话（如宿主 agent 自身 session-8074f049 的 `tool/call`）与 `session/jobs` 帧——mux 是全会话聚合流，靠 `sessionId` 区分（并发隔离依据）。

### 完成信号判定（实测结论）

1. 一轮结束 = 收到该会话的 `turn/end` 事件，`data.reason.kind === 'completed'` 即成功（其余变体 aborted/blocked/error/max-tokens/interrupted，定义 `packages/core/session/src/types.ts:155-177`）。
2. 最终结果 = 最后一个 `assistant/message` 事件的 `data.message.content` 中 `type:"text"` 块（reasoning 块单独列出）。
3. 流式粒度 = token 级：`assistant/chunk` 的 `reasoning-delta` / `text-delta`。
4. `session.prompt` 的 HTTP 响应不含结果，仅 `{accepted:true}`。

## 4.5 推荐途径实测：SDK JSON-RPC stdio

脚本 `tmp/sdk-drive.mjs`：import 构建产物 `packages/sdk/client/lib/index.js` 的 `DeepSeekHarness`，spawn `dsh-jsonrpc-agent`（源码启动），env 指向 mock LLM，`DSH_SESSION_ROOT=tmp/sdk-sessions` 隔离会话存储。输出：

```json
{
  "elapsedMs": 23936,
  "sessionId": "session-303c4ebd69674c668e1248f2b3ea0c5a",
  "finalResponse": "这是模拟模型回复 MOCK-REPLY-42。",
  "eventCount": 19,
  "eventTypes": ["agent/inbox/spliced","turn/start","step/start","user/message","session/title",
                 "request/header","request/context","assistant/chunk","assistant/message","step/end","turn/end"],
  "turnEndReasons": [{"kind":"completed"}],
  "notificationKinds": ["session.event","session.status"]
}
```

**结论**：外部 Node 服务用 TS SDK 驱动子进程 agent，一次调用即拿到完整回复；完成信号 = `session.status: idle`（SDK 内部用其终止等待，`packages/sdk/client/src/api.ts:180-182`）。

24s 耗时主要为子进程冷启动（tsx + loader 树），长驻后可摊销。

## 4.6 自托管 web 实例（3099 + mock LLM）

```powershell
$env:DEEPSEEK_API_KEY='mock-key-123'; $env:DEEPSEEK_BASE_URL='http://127.0.0.1:8000/v1'
pnpm dsh web --port 3099
```

冷启动约 60s 后打印 `dsh web: http://127.0.0.1:3099`。随后 create/prompt/history 全闭环：`turnEnd=completed turn=1`、27 个事件、最终文本为 mock 回复。

与 3080 实例共享同一 `DSH_HOME`（`C:\Users\daydreamer\.dsh`）存储——session.list 可见同一批会话。

**推论**：多实例共享存储是默认行为；隔离需各自设置独立 `DSH_HOME`（或按 config 定制存储根）。

## 4.7 自定义插件实测

1. 写最小函数插件 `tmp/feas-plugin.mjs`（`export const name = 'feas-plugin'` + `apply(ctx)`，`ctx.on('session/event', ..., { global: true })` 记录 turn/end 到日志文件）。
2. 复制 `examples/jsonrpc-agent/minimal.cordis.yml` 为 `tmp/feas-plugin.cordis.yml`，末尾追加一行：

```yaml
- id: feas-plugin
  name: file:///C:/Users/daydreamer/Desktop/deepseek-harness/tmp/feas-plugin.mjs
```

3. 经 `dsh-jsonrpc-agent tmp/feas-plugin.cordis.yml` 加载并跑一轮 prompt。插件日志：

```
[feas-plugin] loaded at 1787158123380
[feas-plugin] turn/end turn=1 reason=completed
```

改动量：1 个插件文件 + 1 行配置。踩坑实录：`name: !!js new URL(…).href` 会因 loader 得到 URL 对象而非字符串报`name.startsWith is not a function`（`vendor/loader/src/config/tree.ts:146`），字面量 file URL 字符串可解决。

## 4.8 并发实测

两个会话（不同 cwd）经 Promise.all 同时 `session.prompt`：

```
accepted A=true B=true
[A] turns=3 lastReason={"kind":"completed"}   finalText="ALPHA-PONG"
[B] turns=1 lastReason={"kind":"completed"}   finalText="BETA-PONG"
elapsedMs=3094
```

无串扰；配合 4.4 中 mux 混载帧的 sessionId 隔离，并发隔离成立。

## 4.9 CLI headless 一次性实测

```powershell
pnpm dsh --profile headless "Reply with exactly: PONG"   # mock env
```

stdout 直接输出 `这是模拟模型回复 MOCK-REPLY-42。`，`EXIT=0`。非常驻、无 JSON 输出选项。

## 4.10 验证状态汇总

| 项 | 状态 |
| --- | --- |
| 接口连通性（HTTP API / WS 流 / SDK stdio / CLI / 自托管实例） | ✅ 实测 |
| 真实模型推理（宿主实例真实凭据，两轮） | ✅ 实测 |
| 流式 token 级事件序列 | ✅ 实测 |
| 完成信号判定（turn/end + assistant/message + idle） | ✅ 实测 |
| 自定义插件加载 | ✅ 实测 |
| 并发隔离 | ✅ 实测 |
| ACP 实连、`/api/respond` 审批应答、session.cancel、SQLite 后端、MCP client、Python SDK | ❌ 仅源码依据（见 PROGRESS 未验证清单） |
