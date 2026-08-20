# DeepSeek Harness 接入可行性分析（docs/integration-feasibility）

> **版本锚点**：commit `99f6f02fecdb7dff40c3fbc9470f5907c29f74ca`（2026-08-17 19:03:17 +0800，分支 `master`，`git describe` = dsh-v0.1.0-rc.7）。
>
> dsh 处于 developer preview（`README.md:11` 明示将有破坏性变更），本报告一切结论锚定上述 commit。
>
> 生成方式：只读源码调研（4 个子代理并行 + 主代理逐项复核）+ 真实运行实测；未修改仓库任何已有文件。

## 文档索引

| 文件 | 内容 |
| --- | --- |
| [README.md](README.md) | 本索引与结论摘要 |
| [01-architecture.md](01-architecture.md) | monorepo 布局、Cordis 与插件系统、生命周期、四个 preset（agent preset 辨析）、构建工具链 |
| [02-integration-entrypoints.md](02-integration-entrypoints.md) | 8 条对外集成途径逐条查证、最小示例、稳定性判断、排序与推荐 |
| [03-capabilities.md](03-capabilities.md) | 能力清单总表（含外部可达性）、内置工具清单、完成信号、审批流、核心类型定义 |
| [04-hands-on.md](04-hands-on.md) | 实测记录：命令、请求/响应原文、WS 帧序列、插件、并发、自托管实例 |
| [05-feasibility.md](05-feasibility.md) | 需求对齐、两套集成方案（含 Mermaid 与代码骨架）、结论与工作量 |
| [06-risks.md](06-risks.md) | 做不到的事项与 workaround、升级风险、安全隐患、未验证清单 |
| [07-appendix-evidence.md](07-appendix-evidence.md) | 结论 → 源码 `路径:行号` 索引、文档与实现不一致清单 |
| [PROGRESS.md](PROGRESS.md) | 执行过程、决策日志、残留与未验证清单 |

## 结论摘要

**现阶段：有条件可行。** 推荐路线 = 官方 TS SDK（`@deepseek-ai/dsh-sdk-client`）spawn `dsh-jsonrpc-agent` 子进程走 stdio JSON-RPC——**本次实测端到端跑通**：发一句指令 → 拿到完整回复 + 完成信号（`session.status: idle` / `turn/end reason: completed`）+ token 级流式事件。

关键结论：

1. **集成入口**：8 条途径全部查证；SDK（实测跑通）、CLI headless 一次性（实测跑通）、ACP stdio（源码确证）、Web `/api` HTTP+WS（实测跑通，45 个 RPC 方法，但属 UI 私有接口、无鉴权、loopback 信任围栏）、进程内 import（可行但需自组 Cordis）；MCP 仅是 client（不是调用途径）；插件是官方扩展路径（实测加载成功）。
2. **完成信号**：`turn/end` 事件（`reason.kind==='completed'`）+ 最后 `assistant/message`；SDK 封装为 `session.status: idle` → `RunResult.finalResponse`。`session.prompt` 响应只有 `{accepted:true}`，结果全部走事件流。
3. **流式**：token 级（`assistant/chunk` 的 reasoning-delta/text-delta），WS `/api/events.mux` 或 SDK `session.event` 通知。
4. **并发隔离**：实测两会话同时 prompt 互不串扰；mux 流按 sessionId 混载区分；每会话独立 cwd+沙箱。
5. **权限**：会话级沙箱三档（read-only/workspace-write/danger-full-access）；审批阻塞式、无超时；SDK 协议无审批通道 → 无人值守须配 `policy: never`。
6. **缺口**（需自建）：鉴权、多租户、会话删除（可用 `workspace.archiveSession` 替代）、多实例存储隔离（分设 `DSH_HOME`）、SDK 无 cancel 方法。
7. **成本**：集成 MVP 约 3-5 人天；含鉴权/隔离/观测/适配层的完整落地约 8-15 人天。

## 实测 vs 仅读码

**经实测验证**（04-hands-on.md）：

- `pnpm install && pnpm run build` 成功；`dsh web` 自托管实例（3099 + mock LLM）全闭环
- 外部进程直连 HTTP API：`session.list/create/prompt/history`（零鉴权）、`GET /`（存活探针）、错误信封、UTF-8 往返
- WS `/api/events.mux` 完整一轮事件序列（token 级 chunk、usage、turn/end）
- 真实模型推理两轮（宿主实例真实凭据，deepseek-v4-pro 实际回答）
- SDK stdio JSON-RPC 端到端（initialize→prompt→idle→finalResponse，mock LLM）
- 最小自定义插件加载并收到会话事件
- 两会话并发隔离；CLI headless 一次性输出+退出码
- EADDRINUSE 单端口行为、`GET /api/events.mux` 无升级头返回 `426 Upgrade Required`

**仅读源码、未实连**：ACP 实连、`/api/respond` 审批应答、`session.cancel`、SQLite 后端、MCP client、Python SDK、多实例共享存储并发写入、`session.export`（详见 06-risks.md 6.4 与 PROGRESS.md）。

## 使用注意

- 本目录为一次性调研交付物，未注册进仓库 doc 门禁（`scripts/doc-budgets.manifest.json` 未包含本目录），不参与 `doc-sync` 校验。
- 实测脚本与产物位于 gitignored 的 `tmp/`，不进版本控制。
- 测试在宿主机 `DSH_HOME`（`C:\Users\daydreamer\.dsh`）留下若干测试会话（含一个 id 为 `-` 的误建会话）；无外部删除 API，未清理（见 PROGRESS 决策 9）。
