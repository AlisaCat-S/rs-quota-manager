# v0.4.0：适配 RS v3.70.0 / RPC v9 与 UI v0.20.0

对应最新稳定宿主 **RS v3.70.0**，源码基线由 `0.3.6` 升至 **`0.4.0`**。本次为进程协议破坏性升级（RPC v7 → **RPC v9**），兼容范围改为 `>=3.70.0, <3.71.0`；插件身份、私有状态 schema、设置键与未决操作均保持不变，无需状态迁移。

## 固定来源

核对日期：2026-12-28（Asia/Shanghai）。

| 组件 | 稳定版 | 发布时间（UTC） | 完整提交 / 校验 |
| --- | --- | --- | --- |
| 宿主 / SDK / 官方打包 CLI | [RS v3.70.0](https://github.com/zyycn/codex-proxy-rs/releases/tag/v3.70.0) | 2026-12-27 16:40:08 | `e110812fe1b6726459ce709ec11e7cb4f59c9643`（标签对象 `84aaed306cdf734312df52d9ea3ca9f064ffc076`） |
| 上一 RPC v7 稳定宿主（仅用于拒绝回归） | [RS v3.69.0](https://github.com/zyycn/codex-proxy-rs/releases/tag/v3.69.0) | 2026-12-24 14:30:39 | `59aaadfea32a1b3e05b239cd70f8a016bc2c8a63` |
| 官方预编译 UI 包 | [UI v0.20.0](https://github.com/zyycn/codex-proxy-ui/releases/tag/v0.20.0) | 2026-12-27 15:53:20 | `d51d12c05f0f76746351fb2fe03b1786db295cc2`；tgz SHA-256 `5933f09d3c38e3f3a08d5b9058c5c347d4cba36800d639a1197115cdd910bdeb` |

- 核对时上游 `codex-proxy-rs` `main` 领先 `v3.70.0` 仅 1 个发布渠道提交（`9c489013 chore(release): update release channels to 3.70.0`），SDK、CLI 与宿主兼容声明无差异。
- `gateway-plugin-sdk` crate 版本仍为 `0.1.0`，Rust 工具链要求仍为 `1.99.1`；通过完整 Git 提交 SHA 固定。
- RS v3.69.0 是最后一个 RPC v7 稳定宿主；没有稳定版发布过 RPC v8；RS v3.70.0 仅接受 **RPC v9**。

## 差异与适配决定

| 上游变化 | 本插件的适配与判断 |
| --- | --- |
| **RPC v7 → RPC v9**：`FrameHeader` 使用 `#[serde(deny_unknown_fields)]`，仅携带控制字段与分段长度；`Hello` 将完整 `Handshake` 放入 `data_bytes`；`Call` 将完整 `CallContext` 放入 `context_bytes`、参数放入 `data_bytes`；`Callback`/`Result`/`Error` 将业务或错误 JSON 放入 `data_bytes`；错误响应体按二进制段紧随错误 JSON；控制帧（`Ready`/`Suspend`/`Resume`/`Resumed`/`CallbackConsumed`/`Cancel`/`Cancelled`/`Quiesce`/`Shutdown`）载荷为空且禁止分段字段 | 生产进程全部由新版 `gateway-plugin-sdk` (`e110812f...`) 的 `PluginSession` / `PluginBuilder` 编码与解码，不手写协议帧。模拟宿主 `verification/protocol-test.mjs` 已按 RPC v9 帧头与分段布局重写，断言业务/错误 JSON 不回漏到帧头，且旧协议 v2/v4/v5/v6/v7/v8 与管理能力 v1 在任何宿主操作前被拒绝。 |
| RPC v9 `FrameBudget` 限制待写载荷默认 16 MiB，`RpcLimits.maximum_reassembly_bytes` 默认 64 MiB，单分片默认 1 MiB；`io` feature 新增 `bytes` 与 `tracing` 依赖 | 继续采用 `SessionConfig::default()` 与 `CallBudgets` 阶段默认预算（`management` / `maintenance` 120 秒）。Cargo 锁文件随新版 SDK 正常解析新增的 `tracing`、`tracing-core`（`bytes` 已在依赖树中）。 |
| **`middleware` v7** 新增 `account_relation`（供 `attempt` 与 `outbound` 中间件识别本次选中账号与会话归属的关系） | 本插件清单仅声明 `management` v2 与 `maintenance` v1，**不声明也不实现 `middleware` 能力**，因此 `middleware` v7 与 `account_relation` 不适用。`backend/src/host.rs` 仅复用 `call::middleware::{MiddlewareHeader, http::Version}` 构造 `HostClient::dispatch_http` 请求，相关类型合同保持兼容。 |
| 新增业务归档流回调 `host.backup.create` / `stream_read` / `stream_close` | 本插件无自定义备份存储需求，不调用新回调。协议回归显式断言不发出 `host.backup.create`、`host.proxies.list` 与 `host.http.proxy`。 |
| 新增 Antigravity Provider 及模型组额度窗口、多节点 Gateway/Worker 集群部署（共用 PostgreSQL 会话级 advisory lock 与 Redis 协调） | 插件继续按 `provider_id == "openai" && authentication_kind == "oauth" && !is_free(plan_type)` 与唯一 `codex` 604800 秒窗口过滤；新增单元测试和进程回归确认 `antigravity:claude:604800s`、`gemini:604800s` 不触发自动消费也不解除等待恢复。多节点下锁语义与共享存储由宿主负责。 |
| 宿主原生重置卡自动化支持“临期 + 低周限”组合触发（`alsoOnExpiry` / `weeklyTriggerRemainingPercent`） | 仍与本插件策略、开关和幂等请求标识相互独立。本插件不读写宿主原生自动化开关或运行设置（`maxRpmPerAccount`、`openaiRequestSettings.correlationScope` 等）。原生操作未决返回 HTTP 409 时，继续保留原卡与原 UUID，待冲突解除后通过“确认原操作”继续。 |
| 管理接口 `reset-credits`、`quota-forecast` 与页面桥 v2 | 核对 `gateway-api/src/admin/accounts/{wire,handlers}.rs`、`use_case/accounts/mod.rs` 及 `bridge-contract.ts` / `bridge-runtime.ts`：本插件使用的字段（`accountId`/`creditId`/`redeemRequestId`、`availableCount`/`credits`、`estimatedUsd`/`estimatedUsdDisplay`）与页面桥版本 2、主题前缀机制均保持不变。 |
| **UI v0.9.1 → v0.20.0**：v0.18.0 起 `ZPopover` 移除 `trigger="hover-click"` 改为 `:trigger="['hover', 'click']"`；`ZIconButton` 默认改为实心背景，透明按钮需显式声明 `text`；v0.19.0 起组件样式迁入 `@layer components`；v0.20.0 中 `soft` 预设的 `layout-sider-border-radius` 默认为 `18px`（`default` 为 `0px`） | 已升级至官方预编译 `codex-proxy-ui-0.20.0.tgz` 并校验 SHA-256。`frontend/src/App.vue` 改用 `:trigger="['hover', 'click']"`，并为 8 个工具栏/参数栏/表格行 `ZIconButton` 补充 `text` 属性以保留原透明悬停外观。`verification/ui-test.mjs` 新增设置说明气泡点击/Esc 关闭检查，将 `ZSelect` 断言对齐新的无障碍 DOM，并在材质尺寸对比中排除 `layout-sider-border-radius`（仍验证卡片与控件圆角、字号、行高及实际渲染尺寸不变）。 |

原始依据：[RS v3.70.0 SDK README](https://github.com/zyycn/codex-proxy-rs/blob/v3.70.0/backend/crates/gateway-plugin/sdk/README.md#帧与会话)、[RPC 帧头](https://github.com/zyycn/codex-proxy-rs/blob/v3.70.0/backend/crates/gateway-plugin/sdk/src/header.rs)、[宿主兼容声明](https://github.com/zyycn/codex-proxy-rs/blob/v3.70.0/backend/crates/gateway-plugin/runtime/plugin-host-compatibility.json)、[middleware 合同](https://github.com/zyycn/codex-proxy-rs/blob/v3.70.0/backend/crates/gateway-plugin/sdk/src/call/middleware/mod.rs)、[plugin-cli README](https://github.com/zyycn/codex-proxy-rs/blob/v3.70.0/backend/apps/plugin-cli/README.md)、[UI v0.20.0 Release](https://github.com/zyycn/codex-proxy-ui/releases/tag/v0.20.0)。

## 兼容声明与重新打包要求

- `backend/tests/fixtures/host-v3.70.0.json` 与 `host-v3.69.0.json` 原样保存自上游对应提交。
- `backend/tests/sdk_compatibility.rs` 校验 `PROTOCOL_VERSION == 9`、`>=3.70.0, <3.71.0` 接受 `3.70.0`，并拒绝 `3.30.2`–`3.44.0`、`3.69.0`、预发行版本及 `3.71.0`。
- 作者清单 `plugin.json` 不手填 `package.protocolVersion`。打包时必须使用同一提交 `e110812fe1b6726459ce709ec11e7cb4f59c9643` 构建的 `cpr-plugin` CLI 写入 `package.protocolVersion: 9` 和制品摘要；仅修改旧包清单版本号无法在 RS v3.70.0 宿主加载。
- 保留插件 ID `personal.quota-manager`、状态命名空间 `quota-manager`、`schemaVersion: 1`、`migratesFrom: []`，不新增权限或配置项。

## 本地验证结果

Windows 本地，Rust `1.99.1`、Node `v22.19.0`、pnpm `12.14.0`：

- `cargo fmt --manifest-path backend/Cargo.toml -- --check`、`cargo clippy --manifest-path backend/Cargo.toml --all-targets --locked -- -D warnings`、`cargo build --manifest-path backend/Cargo.toml --locked` 通过。
- `cargo test --manifest-path backend/Cargo.toml --locked`：9 项 Rust 测试通过（6 项单元测试含 Antigravity 额度窗口隔离，3 项合同兼容测试验证 RPC v9 与旧宿主拒绝）。
- `node verification/protocol-test.mjs`：43 项真实 SDK 插件进程 / 模拟宿主 RPC v9 场景通过（含帧头与 `CallContext`/业务/错误 JSON 分离、拒绝 v2/v4/v5/v6/v7/v8 与 management v1、挂起/恢复/回收、取消/超时、Antigravity 与 API Key 隔离、图片额度隔离、409/429 不重放、断连重启原 UUID 恢复，未调用 `host.backup.create` / `host.proxies.list` / `host.http.proxy`）。
- `pnpm --dir frontend install --frozen-lockfile` 与 `pnpm --dir frontend build` 通过（`vue-tsc --noEmit && vite build`，产物 `app.css` 259.26 kB、`app.js` 253.87 kB）。
- `node verification/frontend-test.mjs`：12 项前端桥与响应契约测试通过。
- `node verification/ui-test.mjs`：16 项浏览器回归通过（含设置说明气泡点击与 Esc 关闭、中文分页/选卡/CSV、深色窄屏、10000 账号四位页码与 220px 分页容器、新旧宿主主题注入与柔光材质自定义尺寸），已检查全部关键截图（`desktop.png`、`cards.png`、`dark.png`、`narrow.png`、`host-soft-dark.png`、`host-custom-soft-dark.png`），无页面错误或外部请求。
- `node --test .github/scripts/release-version.test.mjs`：4 项发布脚本测试通过（校验 `Cargo.toml`、`Cargo.lock` 与 `release.yml` 固定同一 `SDK_REV`，校验基线/宿主/RPC v9 标注）。

说明：本次仅完成本地源码更新与验证，**未**提交、推送或触发 GitHub Release，也**未**在本地交叉打包 Linux `.tar.gz`、部署网站或执行真实卡片消费。确认后推送 `main` 可由现有工作流完成 Linux x86_64 与 ARM64（glibc >= 2.28）交叉构建、目标模拟宿主测试与同版 `cpr-plugin` CLI 打包发布。
