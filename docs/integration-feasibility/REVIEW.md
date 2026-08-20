# REVIEW — 对《DeepSeek Harness 接入可行性分析》的独立审查

> 审查对象：`docs/integration-feasibility/` 全部 9 个文件（报告锚点 commit `99f6f02fecdb7dff40c3fbc9470f5907c29f74ca`）。
>
> 审查基线：`HEAD = 9f8e6a5baa98f4925482f3eba6f2a3056d50ece7`，`git status --short` 为空，`git diff 99f6f02..HEAD --stat` 仅含报告自身 9 个新增文件、**无任何源码差异**，因此报告的全部行号在当前树上同样成立。
>
> 审查环境：Linux 容器、Node v22.22.2、pnpm 11.7.0、无 `DEEPSEEK_API_KEY`、无宿主 dsh 实例。实测用自建 OpenAI 兼容 mock LLM（127.0.0.1:8000）替代模型端点。
>
> 阶段 A 独立结论先于报告结论章节写成，落盘于同目录 `INDEPENDENT-FINDINGS.md`。
>
> 本审查未修改仓库任何已有文件。两份交付物（本文件与 `INDEPENDENT-FINDINGS.md`）按用户事后指示提交并推送到 `claude/docs-directory-structure-a2pghx`。

## 1. 审查结论

**有条件通过。**

主要结论（「现阶段有条件可行；推荐 TS SDK stdio JSON-RPC；完成信号靠事件流而非 prompt 响应；鉴权与多租户需自建」）成立，且其中最关键的几项我独立复现成功。报告的引用质量异常高：294 条 `路径:行号` 引用中可唯一定位的 247 条**全部在有效行范围内，零条越界、零条捏造**；我逐行读过内容的约 90 条里，绝大多数精确落在被引用的声明上。

需修正的问题：**2 项 Major、10 项 Minor、3 项 Nitpick**（见第 2 节）。两项 Major 分别是一处能力误判（审批「永久挂起」在报告推荐的 SDK 路径上不成立）和一处重大风险遗漏（推荐路径的 per-prompt 结果归属与 session 生命周期问题，我已实测复现出错误结果）。二者都不改变「有条件可行」的方向，但都会直接影响集成方案与工作量估算，修正前不宜作为最终实施依据。

## 2. 问题清单

### Critical（0 项）

未发现捏造证据、伪造实测结果或结论方向性错误。具体地：报告声称构建成功、SDK 端到端跑通、headless 跑通、HTTP/WS 跑通、并发隔离成立、插件加载成功——这些我全部独立复现（见第 3 节），没有「硬失败被写成成功」的情况。

### Major

---

**M1. 审批「不配 `policy: never` 就会永久挂起」在推荐的 SDK 路径上不成立；由此派生的硬性要求与工作量项无依据**

- **位置**：`05-feasibility.md:15`（「**SDK 协议无审批通道**……SDK 部署必须在 cordis.yml 配 `approval policy: never`，否则审批触发时工具永久挂起」）；`05-feasibility.md:110`（工作量表「审批策略 1-2 人天」）；`06-risks.md:10-11`；`03-capabilities.md` 权限审批行（「不响应 = 工具永久挂起直到 cancel」）；`README.md:31` 结论 5（「无人值守须配 `policy: never`」）。
- **问题描述**：报告把「审批无超时」推广成「SDK 部署不配 `never` 就会挂起」。实际的失效模式是**立即 fail-closed 拒绝**，不是挂起。挂起只在「组合了某个应答器但它永不作答」时才发生（Web UI + 无人点击），而这恰恰不是 SDK 部署的形态。
- **核验依据**（我逐行读的代码）：
  1. 无 approval 服务时立即拒绝：`packages/core/tools/src/index.ts:1693-1698` — `const approval = this.ctx.get('approval'); if (approval === undefined) return { decision: { kind: 'deny', ... } }`。
  2. 有服务但无应答器时立即拒绝：`packages/interaction/user-approval/src/index.ts:317-321` 把 waterfall 的兜底写成 `() => Promise.resolve<ApprovalOutcome>('unavailable')`；`vendor/cordis/src/events.ts:234-242` 的 `waterfall` 在监听器列表为空时直接调用该兜底并返回——同步结算，不等待。`packages/core/tools/src/index.ts:1723-1726` 把 `unavailable` 映射为 deny。
  3. 报告推荐的运行时配置里根本没有审批插件：`examples/jsonrpc-agent/cordis.yml` 全 89 行不含 `dsh-user-approval` / `dsh-permission-presets`，所以走的是第 1 条路径。
  4. 报告为该结论引用的 `user-approval/src/index.ts:304-344` 我通读过：`decide()` 内确实**没有任何超时**，但也没有任何会无限等待的分支——只有 `req.signal` 竞速（:333-343）。「无超时」为真，「永久挂起」是从「无超时」推出的、不成立的第二步。
- **建议修正**：改写为「SDK 组合默认不挂载审批服务，`ask` 决策会立即 fail-closed 拒绝该次工具调用（`core/tools/src/index.ts:1694-1698`）；需要人工审批时必须自行组合应答器，此时才需要自建看门狗，因为审批本身无超时。`policy: never` 是让拒绝语义显式化的可选项，不是避免挂起的必需项」。相应地重估「审批策略」工作量。

---

**M2. 推荐路径的两项真实限制未进入风险章节：`run()` 的完成信号不是 per-prompt；SDK session 无法关闭**

- **位置**：`06-risks.md:5-17`（6.1 做不到的事项，只列了「SDK 无 cancel」）；`05-feasibility.md:44-48`（方案 A 步骤 4-6，把 `session.status: idle` 直接当作「这一轮完成」）；`05-feasibility.md:73`（「同一运行时多会话并发（实测成立）」）；`03-capabilities.md` 完成信号行。
- **问题描述**：报告面向的是「常驻后端、对外 HTTP、并发」的服务形态，但漏掉了推荐路径在该形态下的两条已知限制：
  - **(a) 结果归属**：`session.status: idle` 是 whole-agent 信号，服务端明确不把任何 assistant 消息或 `turn/end` 归属给某条 prompt；`RunResult.finalResponse` 取的是活动区间内**最后一条** assistant 消息。同一 session 上并发/排队多条 prompt 时，返回值会错配。
  - **(b) 生命周期**：线协议没有 per-session 关闭方法，SDK 创建的 agent 活到进程 shutdown，`sessions` 表只增不减——常驻服务里是持续的内存/资源增长点。
- **核验依据**：
  - 上游文档已明说：`packages/sdk/server/README.md:25`（"it does not assign an assistant message or `turn/end` to that prompt. Independent requests may enqueue more work on the same session."）、`:45`（"The wire has no per-session close or prompt-cancel method — SDK-created agents remain live until process shutdown."）、`:46`（"There is no per-prompt result"）。
  - 实现：`packages/sdk/client/src/api.ts:180-182` 以本 session 的 `idle` 结束等待；`:236-246` `finalResponse()` 倒序取最后一条 `assistant/message`；`packages/sdk/server/src/server.ts:59,203-235` 的 `sessions` Map 只在 `performShutdown` 清空。
  - **我实测复现了 (a) 的错误结果**：在同一 SDK session 上 `Promise.all([s.run('Reply exactly ALPHA-PONG'), s.run('Reply exactly BETA-PONG')])`，两次调用都返回 `"BETA-PONG"`（run#1 拿到的是 run#2 的答案，`identical results? true`）。
  - 佐证 dsh 自身认为这是危险：ACP 桥显式限制每 session 单条在飞 prompt（`packages/acp/acp/src/index.ts:338-340`），SDK 没有等价约束。
- **建议修正**：在 6.1 增加两行——「同一 session 并发 prompt 会错配结果（须由服务层串行化每个 session）」与「SDK session 无法关闭，agent 活到进程退出（须靠进程回收控制驻留）」；并在 5.2 方案 A 的步骤 6 里把「多请求共享一个实例」限定为「跨 session 并发安全，同 session 必须串行」。

### Minor

---

**m1. `/api` 方法数与域数错误（45/11，实为 52/10），且进入了结论摘要**

- **位置**：`README.md:29`、`02-integration-entrypoints.md:62`、`:106`、`06-risks.md:27`。
- **核验依据**：`packages/host/apiproxy/src/api/rpc-map.ts:24-77` 的表内以 `'` 开头的方法行共 **52** 条（session 12 / subagent 4 / host 5 / workspace 7 / skill 1 / agentPreset 6 / goal 6 / settings 5 / credentials 3 / llm 3），域为 **10** 个。引用的行区间本身准确，只有据此得出的计数错误。
- **建议修正**：改为 52 个方法、10 个域。

---

**m2. `04-hands-on.md:4` 承诺「原始输出未作改动」，但 4.3.2 贴出的 `permissions.options` 形状是代码不可能产出的**

- **位置**：`04-hands-on.md:65`，写作 `"permissions":{"options":["read-only","workspace-write","danger-full-access"],"currentValue":"workspace-write"}`。
- **核验依据**：`packages/interaction/permission-presets/src/types.ts:13-32` 定义 `PermissionSelect.options: PresetOption[]`，`PresetOption = {value, name, description?}`。我在自托管实例上抓到的真实值是 `{"options":[{"value":"read-only","name":"read-only"},{"value":"workspace-write","name":"workspace-write"},{"value":"danger-full-access","name":"danger-full-access"}],"currentValue":"workspace-write"}`。同一 JSON 里其余字段（`sessionId/updatedAt/running/blank/cwd/agentPreset/projections.asOfSeq/sessionStats/title/goal/tokenUsage`）以及 `imageLimits` 的 `maxImageBytes:5242880`、`maxImagesPerMessage:20` 我都逐一对上了——说明这是一份真实响应被手工简化，不是编造。
- **建议修正**：还原为实际对象数组，或把该小节标题改为「字段示意（非逐字原文）」并撤回文首的「未作改动」承诺范围。

---

**m3. 4.7 记录的插件加载步骤在本仓库布局下不可复现（结论本身可复现）**

- **位置**：`04-hands-on.md:169,176`（把 `examples/jsonrpc-agent/minimal.cordis.yml` 复制到仓库根 `tmp/`，再 `dsh-jsonrpc-agent tmp/feas-plugin.cordis.yml`）。
- **核验依据**：bare 插件名按**配置文件所在目录**解析。仓库根 `node_modules/@deepseek-ai/` 只有 1 个包，`examples/node_modules/@deepseek-ai/` 有 108 个；`pnpm-workspace.yaml:16-19` 的注释即写明「examples/package.json 声明各 leaf cordis.yml 插件的并集……靠向上走到 examples/node_modules 解析」。我照 4.7 原步骤执行，得到 `ERR_MODULE_NOT_FOUND: Cannot find package '@deepseek-ai/dsh-sdk-jsonrpc-server' imported from /home/user/deepseek-harness/tmp/`，全部 bare 行失败。把同一份配置放到能解析 bare 名的位置后，**结论完全复现**：插件日志输出 `[feas-plugin] loaded at …` 与 `[feas-plugin] turn/end turn=1 reason=completed`，与报告贴出的两行一致。
- **是环境差异还是报告失实**：**无法判定**。若作者机器上 pnpm 采用了 hoisted node-linker，根 `node_modules` 会含全部包，原步骤即可成立；仓库内的 `.npmrc`/`pnpm-workspace.yaml` 都没有这样的设置，但用户级配置不可见。
- **建议修正**：把复现路径改成 `examples/` 下（或明确记录 `node_modules` 解析前提），使步骤在干净 checkout 上可重放。

---

**m4. 「部署形态：容器 Node ≥24」与仓库 engines 不符**

- **位置**：`05-feasibility.md:72`。
- **核验依据**：根 `package.json` 的 `engines` 为 `{"node":"^22.19.0 || >=24.0.0"}`。我在 Node **v22.22.2** 上完成了 `pnpm install`（exit 0）、`pnpm run build`（exit 0）以及全部实测。
- **建议修正**：改为「Node ^22.19 或 ≥24」。

---

**m5. ACP `promptCapabilities.image` 被写成常量 `true`，实为动态计算，实测为 `false`**

- **位置**：`02-integration-entrypoints.md:78`（「`agentCapabilities.promptCapabilities {image:true, audio:false, embeddedContext:false}`，:290-302」）。
- **核验依据**：`packages/acp/acp/src/index.ts:293,298` — `imagePromptEnabled = await supportsAcpImagePrompts(ctx, config.provider, config.model)`，`image: imagePromptEnabled`；`packages/acp/acp/README.md:22` 说明只有挂载了持久附件存储且模型显式支持图片输入时才广告。我实连 `examples/acp-agent/cordis.yml` 得到 `"promptCapabilities":{"image":false,"audio":false,"embeddedContext":false}`。
- **建议修正**：写成「`image` 取决于是否挂载附件存储与模型能力（默认 ACP 组合下为 false）」。

---

**m6. 默认端口 3080 的引用指向 JSDoc 里的举例，而非权威定义处**

- **位置**：`07-appendix-evidence.md:31`、`02-integration-entrypoints.md:61`（均引 `packages/boot/cmdline/src/index.ts:14`）。
- **核验依据**：该行是模块 JSDoc 的示例句（`* \`port: !!js ctx.webStartup.port ?? 3080\` — so a flag beats the value written`）。权威定义在 `packages/bundle/web-app/cordis.patch.yml:120`；`apps/cli/reference/README.md:64` 也写明默认 `http://127.0.0.1:3080`。结论（默认 3080）正确。
- **建议修正**：改引 `packages/bundle/web-app/cordis.patch.yml:120`。

---

**m7. `assistant/message`「写入时机」的引用落在了 `turn/end` 的写入处**

- **位置**：`07-appendix-evidence.md:45`（`packages/core/agent-loop/src/agent.ts:316-323`）。
- **核验依据**：`agent.ts:316-323` 是 `finally { this.session.append('turn/end', …) }`；`assistant/message` 的 append 在 `agent.ts:381-390`。
- **建议修正**：改为 `agent.ts:381-390`。

---

**m8. 沙箱「默认 read-only」的引用落在了消费处而非默认值定义处**

- **位置**：`06-risks.md:48`、`03-capabilities.md` sandbox 行（`sandbox-policy/src/index.ts:110`）。
- **核验依据**：`:110` 是 `this.workspaceRoot = resolveWorkspaceRoot(...)`。默认值在 `packages/sandbox/sandbox-policy/src/index.ts:94`（`.default('read-only')`），文档说明在 `:62,:68`。结论正确。
- **建议修正**：改引 `:94`。

---

**m9. `fs-observation-policy`「强制先读后改」的引用落在包名声明行**

- **位置**：`03-capabilities.md` 文件操作行（`fs-observation-policy/src/index.ts:98`）。
- **核验依据**：`:98` 是 `export const name = 'fs-observation-policy'`，不是策略实现。
- **建议修正**：改引实际实施该策略的函数行。

---

**m10. 「本目录不参与 `doc-sync` 校验」的自述不成立，且该目录已使仓库 `verify-md-wrap` 门禁变红**

- **位置**：`README.md:52`（「本目录为一次性调研交付物，未注册进仓库 doc 门禁（`scripts/doc-budgets.manifest.json` 未包含本目录），不参与 `doc-sync` 校验」）。
- **问题描述**：括号里的事实为真（`doc-budgets.manifest.json` 只是一张 9 个文件的白名单，确实不含本目录），但由此推出的「不参与 `doc-sync` 校验」为假。`doc-sync` 是一组门禁，其中至少 `verify-md-wrap` 按 `docs/**/*.md` 通配全量扫描，本目录在扫描范围内并且**不通过**。
- **核验依据**：
  - 扫描范围：`scripts/verify-md-wrap.ts:18-29` 的 `PATTERNS` 含 `'docs/**/*.md'`；该门禁在 `scripts/run-gates.ts:612` 由 `docSyncLeafGates()` 挂入 `doc-sync`。
  - 实际结果：在 commit `9f8e6a5ba`（本目录加入后的 HEAD）上运行 `pnpm run verify-md-wrap` → **exit 1**，报出 19 处 `hard-wrapped prose paragraphs`，全部落在本目录的 8 个文件里（`01-architecture.md:3,34`、`02-integration-entrypoints.md:3,70,93`、`03-capabilities.md:3,57`、`04-hands-on.md:3,30,100,135,151,161,183`、`05-feasibility.md:3,72`、`07-appendix-evidence.md:3`、`PROGRESS.md:27`、`README.md:3`）。我把本审查的两个文件移开后重跑，同样的 19 处依旧报出，确认是本目录引入、非我引入。
  - 违反的是根 `CLAUDE.md` 与 `docs/AGENTS.md` 的「one physical line per paragraph」约定。
  - 同批运行的 `verify-md-links`、`verify-doc-refs`、`verify-doc-budgets`、`verify-package-paths`、`verify-public-repository-links` 均 **PASS**——所以问题只出在换行约定这一条。
- **修复状态**：19 处已在后续提交中修正（纯排版：段落合并或空行/空引用行分段，正文逐字未动，已用归一化比对确认），`verify-md-wrap` 现报 `1888 file(s) checked, no hard-wrapped prose paragraphs`。`README.md:52` 的自述仍待作者改写为「未纳入 `verify-doc-budgets` 字数预算，但仍受 `doc-sync` 其余门禁约束」——该句是本条发现的根因，属结论性文字，审查方不代改。

### Nitpick

- **n1.** `06-risks.md:9` 写「`rpc-map.ts:24-77` 全表无 delete」，但表内确有 `workspace.delete`（`rpc-map.ts:49`）。实质结论（无**会话**删除 RPC）正确，且比报告说得更硬：`packages/host/apiproxy/src/api/workspace.ts:68-74` 明写 `delete` 只解除工作区登记，"every session log remain untouched"。建议措辞改为「全表无会话删除方法；`workspace.delete` 只删登记、不删日志」。
- **n2.** `README.md:29` 与 `02` 标题称「8 条途径」，但 `02` 的总表只有 7 行——正文 §3（headless）与 §6（CLI 非交互模式）是同一条途径。建议统一为 7 条。
- **n3.** `07-appendix-evidence.md:3` 把证据表头锚定在作者本机绝对路径 `C:\Users\daydreamer\Desktop\deepseek-harness`；`04-hands-on.md:173` 的插件行同样是本机绝对 file URL。建议改为仓库相对路径，便于他人复现。

### 我特意检查后**未**发现问题的地方（列出以证明不是漏检）

- 版本锚点自洽：锚点 commit 的日期 `2026-08-17 19:03:17 +0800` 与 `README.md:3` 完全一致；`git describe` 在本 clone 无 tag 无法核，但 `apps/cli/package.json:4` 为 `0.1.0-rc.7`，与声称一致。
- `06-risks.md:12` 「无 `maxTurns` 字段（grep 全仓无）」：我 grep 全仓，命中的只有报告自身的三处。**属实**。
- `03/06` 「无 `response_format`/`json_schema`（grep 0 匹配）」：我 grep `packages/` 全部 `.ts`（含测试）得 0 条。**属实**。
- `PROGRESS.md` 决策 5 提到的 `pnpm mock:llm`：真实存在（根 `package.json:141` → `packages/test-support/llm-mock-server`）。
- 我为提交自己的两个文件而运行的 6 个文档门禁中，5 个通过；唯一失败的 `verify-md-wrap` 在报告并入前后对比确认为报告引入（见 m10）。
- 3.2 内置工具清单：抽验 18 条，**18/18** 精确落在该工具的 `name: '<tool>'` 声明行。
- `SessionStore`/`AgentRegistry` 方法清单（`07` C 节 17 条行号）：**17/17** 精确落在被点名的方法定义行。
- 报告 F 节「文档与实现不一致清单」8 条：逐条核验，**8 条全部属实**（cordis 版本 4.0.0-rc.7 vs 4.0.1、CLI 帮助里的 `tui` 无模板、`--host 0.0.0.0` 类型允许而 CLI 拒绝、npm 发布状态仓库内不可证、`/api` 无 OpenAPI、ACP 拒绝 `mcpServers`、Python SDK `0.0.0.dev0`、四个 shipped agent preset 是 standard/code/minimal/cordis）。

## 3. 核验覆盖率

### 3.1 引用核验

| 项 | 数量 |
| --- | --- |
| 报告全文去重后的 `路径:行号` 引用 | **294** |
| 其中可自动唯一定位并做存在性/行范围校验 | 247 |
| —— 文件存在且行号在范围内 | **247（100%）** |
| —— 行号越界 | **0** |
| —— 文件不存在（凭空捏造） | **0** |
| 因报告采用相对缩写路径（如 `index.ts:1037`）无法自动唯一定位 | 43（另 4 条为 `{a,b,c}` 花括号展开写法，人工核验后全部在范围内） |
| 我**逐行读取内容**做语义核验的引用 | 约 **90** 条（覆盖全部 43 条歧义路径中的载荷性引用，以及 `07` 附录 A/B/C/D/F 各节的载荷性引用） |

分类结果（针对逐行核验的约 90 条）：

- **准确**：约 84 条（位置对、内容支持结论）
- **位置偏移**：4 条 —— m6（默认端口）、m7（assistant/message 写入时机）、m8（沙箱默认值）、m9（fs 观察策略）
- **过度推断**：2 条 —— M1（无超时 → 永久挂起）、m5（`image:true`）
- **曲解**：0 条
- **凭空捏造**：0 条

抽样方法：**载荷性引用 100% 覆盖**（定义为「改了该条结论，最终可行性判断或集成方案会变」——即 `07` 附录 A 全部 29 行、B 全部 7 行、C 全部 8 行、D 全部 8 行、F 全部 8 条，以及 `02/03/05/06` 中被结论摘要直接引用的条目）。非载荷性引用（`07` E 节 22 条能力枚举引用、`03` 3.2 的 32 条工具引用）按每节等距抽样，实际抽验 `03` 3.2 的 18/32 条与 E 节的 12/22 条，覆盖率约 **56%**，高于要求的 30%。

### 3.2 实测复现

报告在 `04-hands-on.md:207-217` 与 `README.md:37-47` 声称实测 **14 项**。我复现 **12 项**：其中 **11 项完全一致**，1 项（自定义插件）结论一致但记录的步骤不可复现；另 2 项未复现（原因见下）。

| # | 报告声称的实测项 | 我的复现结果 |
| --- | --- | --- |
| 1 | `pnpm install && pnpm run build` 成功 | ✅ 一致（两条命令 exit 0，含 tsc -b ×2 + tsdown + Vite） |
| 2 | 自托管 `dsh web --port 3099` 全闭环 | ✅ 一致（打印 `dsh web: http://127.0.0.1:3099`，create/prompt/history 闭环，`turn/end completed`） |
| 3 | HTTP `session.list/create/prompt/history` 零鉴权直连 | ✅ 一致；`session.create` → `{"sessionId":"…","agentPreset":"standard"}`，`session.prompt` → `{"accepted":true}`，无凭据 HTTP 200 |
| 4 | `GET /` 可作存活探针 | ✅ 一致（HTTP 200，`text/html; charset=utf-8`；LEN 12109 vs 报告 12357，构建哈希差异） |
| 5 | 错误信封形状 | ✅ 一致（`{"ok":false,"error":{"code":"session-not-found","message":…,"details":{"sessionId":…}}}`） |
| 6 | UTF-8 往返正常 | ✅ 一致（中文 prompt 原样入库，`assistant/message` 中文原样返回） |
| 7 | WS `/api/events.mux` 完整一轮事件序列 | ✅ 一致（`session/subscribed → session/queue → agent/inbox/spliced → turn/start → step/start → user/message → assistant/chunk(block-start/text-delta…/block-end/usage/finish) → assistant/message → step/end → turn/end{kind:"completed"}`；我另观察到报告节选未列的 `session/projection` 帧） |
| 8 | `GET /api/events.mux` 无升级头 → 426 | ✅ **逐字一致**（`HTTP/1.1 426 Upgrade Required`，`connection: Upgrade`，`upgrade: websocket`，body `upgrade required`） |
| 9 | SDK stdio JSON-RPC 端到端 | ✅ 一致；eventTypes 与报告列出的 11 种**完全相同且同序**，`turnEndReasons=[{"kind":"completed"}]`，`notificationKinds=["session.event","session.status"]`（eventCount 17 vs 19、耗时 391ms vs 23936ms，均由 mock 分块粒度与源码/构建启动方式不同解释） |
| 10 | 最小自定义插件加载并收到会话事件 | ✅ 结论一致（日志两行与报告相同）；❌ 记录的文件位置不可复现，见 m3 |
| 11 | 两会话并发隔离 | ✅ 一致，且加强：两 session 各自 `turn/end completed`，`session.history` 显示各自只含自己的 user message（无交叉） |
| 12 | CLI headless 一次性输出 + 退出码 | ✅ **逐字一致**（stdout 为最后一条 assistant 文本，`EXIT=0`） |

**未能复现的 2 项**（均为环境差异，非报告失实）：

- **真实模型推理两轮（宿主实例真实凭据，deepseek-v4-pro）**：本审查环境无 `DEEPSEEK_API_KEY`、无宿主 3080 实例。报告 4.4 贴出的转录内部自洽（`reasoning-delta` 序列、`cacheReadTokens:13312`、`source.model:"deepseek-v4-pro"`），且其事件骨架与我用 mock 抓到的完全同构，但**我无法证实或证伪其真实凭据推理部分**。
- **EADDRINUSE 单端口行为（4.2）**：我未占用 3080 制造冲突，未尝试。

**我额外补验了报告标为「未验证」的 3 项**（`06-risks.md:54-65`）：

- **ACP 实连** ✅ 跑通：`initialize` → `{"protocolVersion":1,"agentInfo":{"name":"deepseek-harness-acp","version":"0.0.1"},"agentCapabilities":{"promptCapabilities":{"image":false,"audio":false,"embeddedContext":false}},"authMethods":[]}`；`session/new` → sessionId；`session/prompt` → **`{"stopReason":"end_turn"}`**（证实 ACP 有真正的 per-prompt 结算，是 SDK 所缺的）；`session/update` 推送 `agent_message_chunk`；非空 `mcpServers` 被拒（-32602）。顺带证伪了 m5。
- **`session.cancel` 实连** ✅ 跑通：空闲 session → `{"accepted":true}`；未知 id → `session-not-found` 错误信封。
- **多实例共享 `DSH_HOME`** ✅ 佐证：会话落盘于 `$DSH_HOME/sessions/<cwd-slug>/<sessionId>/session.jsonl.zstd`，同一 `DSH_HOME` 的 web 与 headless 实例共用该目录 —— 报告 4.6 的推论成立。

**仍未核验的部分及原因**：

| 未核验项 | 原因 |
| --- | --- |
| `/api/respond` 审批应答实连 | 需要模型主动发起 `sandbox_permissions` 提权工具调用才能触发审批；用 mock LLM 构造该场景成本高于收益。M1 已由代码路径（3 处）确证，不依赖此实连。 |
| 报告的真实模型推理两轮 | 无凭据（见上）。 |
| SQLite 后端、MCP client、Python SDK、`session.export` | 报告本就标为未验证，我也未验证；这些均不承载可行性结论。 |
| `git describe` = `dsh-v0.1.0-rc.7` | 本 clone 无 tag（`fatal: No names found`），无法证实；`apps/cli/package.json` 版本号与之自洽。 |
| npm registry 实际发布状态 | 报告自身已诚实标注「仓库内不可验证」，我也未联网核对 registry。 |
| 报告作者机器上 `tmp/` 的 node_modules 解析前提（m3） | 用户级 pnpm 配置不可见。 |

## 4. 独立结论与报告的分歧

我在阶段 A 独立回答了 6 个问题（`INDEPENDENT-FINDINGS.md`），与报告逐条对照后，分歧如下。

| # | 议题 | 我的独立结论 | 报告的结论 | 最终判定 |
| --- | --- | --- | --- | --- |
| 1 | 审批在 SDK 部署下的失效模式 | 无应答器/无服务 → **立即 fail-closed 拒绝** | 「否则永久挂起，必须配 `policy: never`」 | **我对**。依据 `core/tools/src/index.ts:1693-1698`、`user-approval/src/index.ts:317-321`、`vendor/cordis/src/events.ts:234-242`、`examples/jsonrpc-agent/cordis.yml` 无审批插件。→ M1 |
| 2 | 完成信号的粒度 | `idle` 是 whole-agent 信号，**不保证归属于本条 prompt** | 「完成信号：SDK 看 `session.status: idle`」，无归属限制说明 | **我对**（报告不是说错，是漏说关键前提）。上游 `sdk/server/README.md:25,46` 明说；我实测同 session 并发两条 prompt 时两次 `run()` 都返回后者的答案。→ M2(a) |
| 3 | SDK session 生命周期 | 无 per-session close，agent 活到进程 shutdown，是常驻服务的增长点 | 只写了「SDK 无 cancel 方法」 | **我对**（遗漏）。依据 `sdk/server/README.md:45`、`server.ts:59,203-235`。→ M2(b) |
| 4 | `/api` 方法规模 | 52 个方法 / 10 个域 | 45 个方法 / 11 个域 | **我对**。`rpc-map.ts:24-77` 逐条计数。→ m1 |
| 5 | Node 版本要求 | `^22.19 \|\| >=24`，我在 22.22.2 上跑通全部 | 「容器 Node ≥24」 | **我对**。根 `package.json` engines。→ m4 |
| 6 | ACP 图片能力 | 动态计算，默认组合下为 false | 硬写 `image:true` | **我对**，且已实测（`"image":false`）。→ m5 |
| 7 | dsh 能否作为 MCP server | 不能，只有 mcp-client | 同 | **一致**。`packages/mcp/README.md:5-9` |
| 8 | Web `/api` 是否有鉴权 | 无鉴权，`/api` 栅栏是可达性策略不是认证 | 同 | **一致**，报告表述准确。我另实测：无凭据 HTTP 200、伪造 `Host` → 403、非 JSON media type → 415，与 `client/connection/README.md` 的自述完全吻合 |
| 9 | 途径清单与稳定性分级 | SDK/Python SDK/ACP 相对公开；Web `/api`、Typert Gateway、进程内 import 是内部实现细节 | 同 | **一致**。我初判「SDK 仅 `serverInfo.name` 有稳定承诺」，报告 `02:52` 也是这么写的——**我最初以为报告会把 SDK 整体说成稳定 API，这一预期不成立，报告的表述是准确的** |
| 10 | 自定义工具注册方式 | 插件 + `ctx.tools.register(defineTool(...))`，effect 式注销 | 同 | **一致** |
| 11 | 并发是否串状态 | agent/session 层不串；`session.event` 是全会话广播，隔离责任在客户端 | 「并发隔离成立」+ 指出 mux 靠 sessionId 区分 | **一致**，报告 `04:124` 明确写了 mux 是聚合流。我实测双向确认 |

**我的初判有误之处**：无。但需说明，我在阶段 A 曾预期报告会夸大 SDK 的稳定性承诺、或把「dsh 内部有此能力」混淆为「外部可用」——逐条核对后**这两类问题都没有出现**：`03-capabilities.md` 的总表专门设了「外部可达性」列，并对沙箱、文件操作、子 agent、存储层、结构化输出等一律标 ❌「仅内部」。这一点报告做得比我预期的严谨。

## 5. 审查者自述局限

1. **平台不同**。报告在 Windows 10 / Node v24.13.0 上实测，我在 Linux 容器 / Node v22.22.2 上复现。Windows 特有的行为（PowerShell 编码问题、`windows-acl` 沙箱、`tmp/` 的模块解析）我无法验证；m3 的「环境差异 vs 记录不准确」因此判为**无法判定**。
2. **无真实模型凭据**。报告最强的一条证据——用宿主实例真实凭据跑 deepseek-v4-pro 两轮——我无法复现。我只能确认其转录的事件骨架与我用 mock 抓到的结构同构、字段名与代码一致，不能确认其模型交互确实发生过。
3. **mock LLM 是我自建的**，不是报告用的 `pnpm mock:llm`。它只覆盖 SSE 文本流与 usage，不产生 `reasoning_content` 与 tool_call。因此涉及 reasoning 块、工具调用链路、审批触发的行为我没有端到端跑过；这几处我只做了代码核验。
4. **未触发过一次真实审批**。M1 的判定完全建立在三条代码路径的阅读上（其中 waterfall 兜底语义我读了 vendored 实现）。我认为证据充分，但它不是实测。
5. **约 45 条相对缩写路径**（`index.ts:1037` 这类）无法自动定位，我按报告上下文人工推断了目标文件。若某条推断错了包，我可能把一个错误引用判成了正确。
6. **没有审查 `03-capabilities.md` 的全部 57 条工具/能力引用**，按 45% 抽样。抽到的全部准确，但不能排除未抽到的条目里有偏差。
7. **本审查未评估报告的工作量估算是否合理**（3-5 / 8-15 人天）。我只能指出 M1 使「审批策略 1-2 人天」这一项失去依据，无法判断其余条目的量级是否恰当——这依赖对接入方团队与代码库的了解，超出仓库内可核验的范围。
