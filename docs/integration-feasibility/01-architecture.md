# 01 — 架构与插件系统

> 版本锚点：commit `99f6f02fecdb7dff40c3fbc9470f5907c29f74ca`（2026-08-17，dsh-v0.1.0-rc.7，developer preview）。
> 证据格式：`路径:行号`。本节基于只读源码调研（子代理报告 + 主代理复核），未经运行时修改验证。

## 1. monorepo 布局

根 `package.json:1-18`：

| 字段 | 值 |
| --- | --- |
| name / version | `@deepseek-ai/dsh-root` / `0.1.0-rc.7` |
| private | `true`（:5） |
| type | `"module"`（ESM 全局，:6） |
| packageManager | `pnpm@11.7.0`（:7） |
| engines.node | `^22.19.0 \|\| >=24.0.0`（:8-10） |
| workspaces | `vendor/*`、`packages/*/*`、`native/landlock-run`(+`packages/*`)、`apps/*`、`website`（:11-18） |

`packages/*/*/package.json` 共 **219 个**包。包名规则：`@deepseek-ai/dsh-<name>`；vendored 包重映射为 `@deepseek-ai/cordis`、`@deepseek-ai/cordis-plugin-*`、`@deepseek-ai/schemastery` 等（`vendor/README.md:5`）。

分组职责（根 `AGENTS.md` Repository layout，佐证以源码为准）：

| 组 | 代表包 | 职责佐证 |
| --- | --- | --- |
| bundle | `@deepseek-ai/dsh-base` / `dsh-headless` / `dsh-web-app` | base 是共享核心 bundle（`packages/bundle/base/src/index.ts:2-5`）；headless 是一次性 agent 驱动（`packages/bundle/headless/src/index.ts:2-8`，`inject:['agentDefaultModel','agents','sessions']` :28）；web-app 是浏览器面 bundle（`packages/bundle/web-app/src/index.ts:2-11`） |
| preset | `@deepseek-ai/dsh-agent-presets` / `dsh-persona` | 按会话的 agent 组合（`packages/preset/agent-presets/package.json:3`） |
| acp | `@deepseek-ai/dsh-acp` | "Automation-only Agent Client Protocol server over JSON-RPC stdio"（`packages/acp/acp/src/index.ts:2`） |
| boot | `@deepseek-ai/dsh-app-boot` / `dsh-cmdline` | profile 发现/组合（`packages/boot/app-boot/src/profile.ts`）、`ctx.cmdlineArgs` 提供（`apps/cli/src/profile-boot.ts:38`） |
| api / typert | `dsh-api-gateway` / `dsh-typert-*` | Web GUI 背后的 BFF 与 RPC 网关（`docs/api-gateway.md:82-91`） |
| sdk | `dsh-sdk-protocol` / `dsh-sdk-server` / `dsh-sdk-client` | 对外 JSON-RPC stdio SDK（`packages/sdk/protocol/src/types.ts:1-9`） |

## 2. Cordis

**来源与版本**：vendored 在 `vendor/{cordis,loader,include,group,cosmokit,schemastery,timer,hmr,logger-console}`。
`vendor/README.md:17` 记录 `@deepseek-ai/cordis` 上游快照 `4.0.0-rc.7`、commit `56b3d4f…`。
本地修改共 18 条（`vendor/README.md:29-50`）。同步流程见 `vendor/README.md:52-60`。

**文档与实现不一致**：`vendor/README.md:17` 记 cordis 版本 `4.0.0-rc.7`，但 `vendor/cordis/package.json:4` 实际为 `"version": "4.0.1"`。

**引用**：每个 harness 包以 peerDependency 依赖 `@deepseek-ai/cordis`（如 `packages/bundle/base/package.json:120-123`、`packages/preset/agent-presets/package.json:50`）。

**核心实现**（`vendor/cordis/src/`）：

- `context.ts:16-33` `interface Context`；`class Context`（:42）构造安装 Fiber/Reflect/Registry/Events/Logger 五个服务（:71-83）；`extend/isolate/intercept`（:99/:121/:139）。
- `registry.ts:316-336` `RegistryService.plugin()` → `resolve()` 归一化插件形状（:222）→ 建 `Fiber`（:330）。`ctx.plugin` 签名 :185；`ctx.inject` :176/:300。
- `fiber.ts` `Fiber`（:184）、`FiberState`（:147）、`effect()`（:415）、`dispose`（:196/:265）。
- `events.ts` `EventsService`（:131）、`DispatchMode='emit'|'parallel'|'serial'|'bail'|'waterfall'`（:32）、`ctx.on`（:288）；监听器随 fiber 卸载自动移除（:254-260）。
- `service.ts:11` `Service` 基类：构造即 `ctx.reflect.provide(name, self, …)`（:42-58）——「服务」= 在 Context 上 provide 的命名 API。
- `reflect.ts` `ReflectService`（:133）：`provide`（:277，经 effect 注册并返回 disposer）、`mixin`（:364）、`notify`（:314，依赖刷新传播）。

**Loader**（`vendor/loader/src/`）：`Loader extends EntryTree`（`index.ts:65`）监听 `internal/config`/`internal/update`/`internal/plugin`（:92-157）；`EntryTree.import`（`config/tree.ts:145`）支持 `cordis:` 内置与模块 specifier；`Entry._start`（`config/entry.ts:291`）执行 `registry.plugin`；`!!js` 表达式由 `config/utils.ts:12/:25`（`interpolate`/`isJsExpr`）处理。

**语义要点**：`ctx.plugin()` 返回可 await 的 `Fiber & PromiseLike<Fiber>`（`registry.ts:185,331-335`）；`ctx.effect()` 返回 disposer、卸载逆序执行（`fiber.ts:427-442`）；服务依赖就绪由 `Fiber._checkImpl`（`fiber.ts:597`）+ `ReflectService.notify`（`reflect.ts:314`）驱动。

## 3. 插件接口

最少实现：`Plugin<T> = Plugin.Function | Plugin.Constructor | Plugin.Object`（`vendor/cordis/src/registry.ts:92-95`）：

- 函数 `(ctx, config)`（:121-123）
- 类 `new (ctx, config)`（:126-128）
- 对象带 `apply(ctx, config)`（:131-133）

合法性判定：`isApplicable = object && typeof object.apply === 'function'`（:8-10）。共享元数据 `Plugin.Base`（:100-111）：`name?`、`Config?`（StandardSchema 校验）、`inject?`、`provide?`、`intercept?`。

依赖声明：`Inject<M> = (keyof M)[] | { [K]: M[K] }`（:19）——数组只请求服务、对象表服务名→intercept 配置；`@Inject` 装饰器（:37）；`ctx.inject(deps, cb)` 是 `ctx.plugin({inject, apply})` 简写（:300-302）。

服务与事件传递：服务经 `Service` 子类在 ctx 上 provide（`service.ts:42-58`）；mixin 机制把核心服务方法铺到 ctx（`reflect.ts:219-222`）。事件经 `Events` 接口（`events.ts:329-352`）+ 声明合并扩展；`ctx.on` 订阅、waterfall 链必须调用 `next()`（根 AGENTS.md）。

命名约定（`packages/AGENTS.md`）：service 包 default-export 服务类；函数插件 named-export `name`/`inject`/`Config`/`apply` 且无 default export——两者混用会被 Loader 丢弃函数插件命名空间（`docs/postmortem/0001-acp-default-export-drops-inject.md`）。

## 4. 生命周期

- 状态机：`FiberState = {PENDING, LOADING, ACTIVE, FAILED, DISPOSED, UNLOADING}`（`fiber.ts:147-154`）。
- 启动：`ctx.plugin()` → `new Fiber`（注册 dispose 到父 fiber effect :265、发布 `internal/plugin` :302）→ 依赖齐备后 `_reload`（:646）→ 配置 waterfall（`internal/config` + StandardSchema 校验 :641-644）→ `_execute`（:356）执行插件回调。
- 热插拔/销毁：effect disposer 逆序异步执行（:427-442）；`Fiber.update` 走 `internal/update` waterfall 后 `restart()`（:736-753）；Loader 条目更新是事务化的、失败回滚（`vendor/loader/src/config/entry.ts:142-246`）；`ReflectService.provide` 的 disposer 删除 store 并 notify（`reflect.ts:297-304`）。
- 实测佐证：自起 `dsh web --port 3080` 在 webserver 插件 `Service.init` 监听失败（EADDRINUSE）时整树加载失败并报错退出（`packages/boot/app-boot/src/index.ts:800` 抛出，见 04-hands-on.md 4.2）——「任一纤维 FAILED 会阻止整树就绪」的失败即响行为。

## 5. 四个 preset 与 profile（概念辨析）

代码中「四个 preset」是 **agent preset**，不是 headless/acp/cli/web。两个正交概念：

**(a) 启动 profile / bundle 层**（`dsh --profile <name>`，`packages/boot/app-boot/src/profile.ts:114-117` 的 `PROFILE_TEMPLATES` 仅内置两个模板）：

| 模板 | 内容 |
| --- | --- |
| `web` | `['@deepseek-ai/dsh-base','@deepseek-ai/dsh-web-app']` |
| `headless` | `['@deepseek-ai/dsh-base','@deepseek-ai/dsh-headless']` |

bundle 插件清单在 `packages/bundle/{base,headless,web-app}/cordis.patch.yml`（base 约 80 行 insert，`base/cordis.patch.yml:15-451`）。ACP 是独立 server 包（`packages/acp/acp`），CLI 是启动器（`apps/cli`，root `package.json:137` 经 tsx 源码启动），均非 profile 模板。

**(b) agent preset（per-session 组合，四个，shipped）**：定义于 `apps/cli/config/agent-presets/{standard,code,minimal,cordis}/agent.cordis.yml`，由 `@deepseek-ai/dsh-agent-presets` 挂载：

| preset | 文件 | 差异 |
| --- | --- | --- |
| standard | `.../standard/agent.cordis.yml:24-251` | 完整编码 agent：persona、agent-instructions、tool-bash/tool-pwsh、tool-fs(-search)、tool-jobs、skill、tool-goal、plan-mode、compaction、tool-subagent 族、workflow、tool-ask-user、tool-todo、tool-web |
| code | `.../code/agent.cordis.yml:259-262` | = standard + `dsh-agent-tool-presentation`（mode: code） |
| minimal | `.../minimal/agent.cordis.yml:8-62` | 仅 persona(complete:true)、persistent-shell 组、filesystem 组 |
| cordis | `.../cordis/agent.cordis.yml:245-262` | = standard + `dsh-tool-cordis`（agent 自修改运行时）+ customSkillDirs |

UI 文案对应见 `packages/client/ui-agent-preset/src/client/locales.ts:37-48`。

## 6. 构建与工具链

- `build` = `npm run build:lib && npm run build:web`（`package.json:20`）
- `build:lib:host` = `tsc -b tsconfig.host.json && tsdown --env.DSH_BUILD_FACE host`（:22）；`build:lib:client` 同构（:23）；`build:web` = `pnpm --filter @deepseek-ai/dsh-web-frontend run build`（:24）
- 构建方式 = **tsc（emit 类型到 lib/types）+ tsdown（打包运行时到 lib/）**；`dsh` 源码启动走 `node --import tsx/esm`（:137）
- TypeScript：`target: es2024`、`moduleResolution: bundler`、`strict: true`（`tsconfig.base.json:6-19`）；tsconfig `paths` 把 `@deepseek-ai/cordis` → `./vendor/cordis/src` 等映射到源码（:30-277）；host/client 两个聚合工程（`tsconfig.host.json` / `tsconfig.client.json`）
- 测试：`test` = `vitest run`（:34）；`test:snapshot` 为无凭据回放测试（:38）；`test:e2e` 无 `DEEPSEEK_API_KEY` 时自跳过（:36）
