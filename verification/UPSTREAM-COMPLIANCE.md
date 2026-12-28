# 上游规范审查

## 当前源码 v0.4.0

对应最新稳定宿主 RS v3.70.0，SDK、Cargo 锁文件与官方打包工具固定提交 `e110812fe1b6726459ce709ec11e7cb4f59c9643`。进程协议升至 **RPC v9**，兼容范围改为 `>=3.70.0, <3.71.0`，拒绝 RPC v5/v6/v7 旧宿主（含 v3.69.0 及更早版本）。清单 v2、management v2、maintenance v1、页面桥 v2 不变；本插件未声明 `middleware` 能力，`middleware` v7 的 `account_relation` 变更不适用。UI 升至官方 v0.20.0（tgz SHA-256 `5933f09d3c38e3f3a08d5b9058c5c347d4cba36800d639a1197115cdd910bdeb`），适配 `ZPopover` 数组 `trigger` 与 `ZIconButton` 透明外观，保留新旧主题桥与浮层阴影。RPC v9 帧结构、业务归档流、Antigravity 隔离、原生组合自动重置与多节点锁边界见 [适配记录](../docs/SDK-UPGRADE-v0.4.0.md)，安装条件见 [发布说明](../docs/releases/v0.4.0.md)。不调用新代理/备份回调，不增加配置或权限，不迁移私有状态。

2026-12-28 本地验证通过：Rustfmt、严格 Clippy、debug 构建、9 项 Rust 测试（含 Antigravity 额度窗口隔离与 v3.70.0 / v3.69.0 合同快照）、43 项真实 SDK / 模拟宿主 RPC v9 协议场景、12 项前端契约测试、16 项浏览器回归、4 项发布脚本测试和生产构建。已检查桌面、选卡、深色窄屏及柔光/自定义尺寸截图，位于 `verification/ui-artifacts/`。本次未提交、未推送、未交叉打包 Linux 安装包，真实宿主安装、网站部署及卡片消费未执行。

## 历史源码 v0.3.6

对应最新稳定宿主 RS v3.44.0，SDK、Cargo 锁文件与官方打包工具固定提交 `c622f085748f812936a7371fcc85d1621fa72ca8`。RPC v7、management v2、maintenance v1、清单 v2、页面桥 v2 不变，宿主范围为 `>=3.33.0, <3.45.0`，保留 v3.33–v3.43 兼容。UI 升至官方 v0.9.1，保留新旧主题桥与浮层阴影，材质与圆角尺寸解耦。新增代理接口、重新授权身份更新、生图额度归属与连接诊断的判断见 [适配记录](../docs/SDK-UPGRADE-v0.3.6.md)，安装条件见 [发布说明](../docs/releases/v0.3.6.md)。重置卡继续使用宿主管理分发，不调用新代理接口，不增加配置或权限，不迁移私有状态。

2026-11-11 本地验证通过：Rustfmt、严格 Clippy、debug 构建、10 项 Rust 测试、42 项真实 SDK / 模拟宿主协议场景、12 项前端契约测试、15 项浏览器回归、4 项发布脚本测试和生产构建。新增 v3.43.1 / v3.44.0 两份原始合同快照、图片 / Codex 周限隔离，以及材质切换保留默认和自定义尺寸的回归。已检查桌面、选卡、深色窄屏及自定义柔光截图，位于 `verification/ui-artifacts/`。Linux 双架构构建、打包和发布由推送 main 触发现有工作流；真实宿主安装、网站部署及卡片消费未执行。

## 历史源码 v0.3.5

对应最新稳定宿主 RS v3.43.0，SDK、Cargo 锁文件与官方打包工具固定提交 `402bc37fbb5c83378cc83cec89e9fa251e4a99c1`。RPC v7、management v2、maintenance v1、清单 v2、页面桥 v2 不变，宿主范围扩展到 `>=3.33.0, <3.44.0`，保留 v3.33–v3.42 兼容。UI 升至官方 v0.9.0，保留新旧主题前缀和旧宿主浮层阴影，接受新版宿主注入柔光材质。运行设置拆分、用量分批读取、额度点数和外链桥的逐项判断见 [适配记录](../docs/SDK-UPGRADE-v0.3.5.md)，安装条件见 [发布说明](../docs/releases/v0.3.5.md)。不改业务调用或私有状态，不读写宿主运行设置、点数开关或实例 secrets。

2026-11-08 本地验证通过：Rustfmt、严格 Clippy、debug 构建、9 项 Rust 测试、41 项真实 SDK / 模拟宿主协议场景、12 项前端契约测试、14 项浏览器回归、4 项发布脚本测试和生产构建。新增 v3.40.0 至 v3.43.0 七份原始合同快照；生产页覆盖旧版前缀、旧版语义 token 和新版柔光材质的明暗切换、卡片背景图及浮层阴影。已检查桌面、选卡、深色窄屏及柔光截图，位于 `verification/ui-artifacts/`。Linux 双架构构建、打包和发布由推送 main 触发现有工作流；真实宿主安装、网站部署及卡片消费未执行。

## 历史源码 v0.3.4

对应最新稳定宿主 RS v3.39.1，SDK、Cargo 锁文件与官方打包工具固定提交 `12c32fcdecb29da4e44a21bb33fbbf2aaf6a166d`。RPC v7、management v2、maintenance v1、清单 v2、页面桥 v2 不变，宿主范围扩展到 `>=3.33.0, <3.40.0`，保留 v3.33–v3.38 兼容。UI 仍为最新稳定版 v0.8.0。新增运行设置必填字段、实例敏感配置逐字段更新、Windows 宿主发行和推理链路调整的判断见 [适配记录](../docs/SDK-UPGRADE-v0.3.4.md)，安装条件见 [发布说明](../docs/releases/v0.3.4.md)。插件不读写宿主运行设置或实例 secrets，无需修改业务调用或迁移状态。

2026-11-04 本地验证通过：Rustfmt、严格 Clippy、debug 构建、9 项 Rust 测试、41 项真实 SDK / 模拟宿主协议场景、12 项前端契约测试、13 项浏览器回归、4 项发布脚本测试和生产构建。新增 v3.38.2 / v3.39.0 / v3.39.1 原始合同快照，保留旧宿主及消费恢复回归。已检查桌面、选卡和深色窄屏截图，位于 `verification/ui-artifacts/`。Linux 双架构构建、打包与发布由推送 main 触发现有工作流；真实宿主安装、网站部署及卡片消费未执行。

## 历史源码 v0.3.3

对应最新稳定宿主 RS v3.38.1，SDK、Cargo 锁文件与官方打包工具固定提交 `e0b7a841ca074f17e11dad73f39a159c75cb2fb1`。RPC v7、management v2、maintenance v1、清单 v2、页面桥 v2 不变，宿主范围扩展到 `>=3.33.0, <3.39.0`，继续支持 v3.33–v3.37。UI 已是最新稳定版 v0.8.0，无需更新。SDK 内部重命名、CPR Link v2、模型调度及原生重置卡任务的逐项判断见 [适配记录](../docs/SDK-UPGRADE-v0.3.3.md)，安装条件见 [发布说明](../docs/releases/v0.3.3.md)。

2026-11-02 本地验证通过：Rustfmt、严格 Clippy、debug 构建、9 项 Rust 测试、41 项真实 SDK / 模拟宿主协议场景、12 项前端契约测试、13 项浏览器回归、4 项发布脚本测试和生产构建。新增 v3.38.0 / v3.38.1 宿主原始合同快照与互联周 / 月 / 自定义预算、池内额度、未知窗口不触发 OAuth 消费的回归。截图位于 `verification/ui-artifacts/`。Linux 双架构构建、打包与发布由推送 main 触发现有工作流；真实宿主安装、网站部署及卡片消费未执行。

## 历史源码 v0.3.2

对应最新稳定宿主 RS v3.37.2，SDK、Cargo 锁文件与官方打包工具固定提交 `641f43b3030b1c68961e05d525e58ec6f4264a15`。RPC v7、management v2、maintenance v1、清单 v2、页面桥 v2 不变，范围扩展到 `>=3.33.0, <3.38.0`。UI 升至官方 v0.8.0，以公开 `themePrefix: 'cp'` 和生成的页面元数据兼容新旧主题桥，本地预览迁移到 `createTheme` / `applyTheme`。目录 v1 移除、宿主设置类型替换、互联 API Key 等差异见 [适配记录](../docs/SDK-UPGRADE-v0.3.2.md)，安装条件见 [发布说明](../docs/releases/v0.3.2.md)。

2026-11-01 本地验证通过：Rustfmt、严格 Clippy、debug 构建、8 项 Rust 测试、41 项真实 SDK / 模拟宿主协议场景、12 项前端契约测试、13 项浏览器回归、4 项发布脚本测试和生产构建。新增六份宿主合同快照、API Key 卡片操作隔离，以及生产页面中新旧主题注入和明暗切换检查。实际检查桌面、选卡、深色及窄屏截图，位于 `verification/ui-artifacts/`。Linux 双架构构建、打包与公开发布由推送 main 触发现有工作流；真实宿主安装、网站切换及卡片消费未执行。

## 历史源码 v0.3.1

对应最新稳定宿主 RS v3.34.0，SDK、Cargo 锁文件与官方打包工具固定提交 `47d30474af7c3e1fab433f2d4a70430fae548ff2`。RPC v7、management v2、maintenance v1、清单 v2、页面桥 v2 和 UI v0.7.0 不变；本插件不声明新增的模型目录 v2。所用合同未变，保留 RS v3.33.x 兼容，范围扩展为 `>=3.33.0, <3.35.0`。稳定版与 main 的目录合同差异、启动兼容检查及 429 重放边界见 [适配记录](../docs/SDK-UPGRADE-v0.3.1.md)，安装条件见 [发布说明](../docs/releases/v0.3.1.md)。

2026-10-27 本地验证通过：Rustfmt、严格 Clippy、debug 构建、7 项 Rust 测试、40 项真实 SDK / 模拟宿主协议场景、12 项前端契约测试、11 项浏览器回归、4 项发布脚本测试及生产构建。新增 v3.34.0 合同快照、管理 POST 429 不自动重放、会话 EOF 后重启确认原卡与 UUID 的验证。实际页面截图位于 `verification/ui-artifacts/`。Linux 双架构构建、打包及公开发布由推送 main 触发现有工作流，结果以 Actions 构建记录为准；真实宿主安装与网站切换未执行。

## 历史源码 v0.3.0

对应宿主 RS v3.33.0，SDK 与官方打包工具固定提交 `8c8618aa0f841638262262e3338c115bc075f125`；UI 使用官方 v0.7.0 编译发行包。RPC 升至 v7，清单 v2、management v2、maintenance v1 和页面桥 v2 保持不变。兼容范围为 `>=3.33.0, <3.34.0`，不再声明 RPC v5/v6 宿主兼容。逐项分析见 [适配记录](../docs/SDK-UPGRADE-v0.3.0.md)，用户安装条件见 [发布说明](../docs/releases/v0.3.0.md)。

2026-10-26 本地验证通过：Rustfmt、严格 Clippy、6 项 Rust 测试、38 项真实 SDK / 模拟宿主协议场景、12 项前端契约用例、11 项浏览器回归、4 项发布脚本测试及生产构建。协议覆盖 v7 恢复授权前不驱动业务、不提前消费回调、取消与迟到授权、普通回调恢复等待计时，以及维护前置查询耗时纳入剩余预算。已检查浅深主题、选卡弹窗及 390px 截图，位于 `verification/ui-artifacts/`。真实宿主安装、网站切换和卡片消费未执行。

## 历史源码 v0.2.1

SDK 对齐 RS v3.31.1，固定提交 `06e1d8f0ac33d8633198d837c4f9017ad466f358`；UI 使用官方 v0.6.1 编译发行包。RPC v5、management v2、maintenance v1、清单及页面桥 v2 均未变。保留 v3.30.2 的使用条件，宿主范围扩展到 `>=3.30.2, <3.32.0`。中间件、上游适配器及移除字段的逐项影响见 [本次适配记录](../docs/SDK-UPGRADE-v0.2.1.md)；此前 RPC 升级见 [v0.2.0 记录](../docs/SDK-UPGRADE-v0.2.0.md)。

2026-10-25 本地验证通过：Rustfmt、严格 Clippy、6 项 Rust 测试、34 项模拟宿主协议场景、12 项前端契约用例、11 项浏览器回归、3 项发布脚本测试及生产构建。新增合同快照测试覆盖 v3.30.2 / v3.31.1 的清单、RPC 和实际声明能力；浏览器新增四位页码、220px 分页容器及恢复宽度后的交互。截图见 `verification/ui-artifacts/`。本次未发布、未切换网站，未执行真实宿主安装或卡片消费。

### 周预估金额（v0.2.0 引入）

管理页通过现有 `host.http.dispatch` 调用宿主相对路径 `GET /api/admin/accounts/quota-forecast?accountId=…`。RS v3.30.2 的 [查询实现](https://github.com/zyycn/codex-proxy-rs/blob/v3.30.2/backend/crates/gateway-admin/src/use_case/accounts/mod.rs) 使用 `refresh: false` 的额度观测和本地配对用量历史；[响应契约](https://github.com/zyycn/codex-proxy-rs/blob/v3.30.2/backend/crates/gateway-api/src/admin/accounts/wire.rs) 提供周/月预估。插件展示 `period: weekly` 的 `estimatedUsdDisplay`，保留金额原值用于导出，不自行按 Token 数或周期比例换算。页面与导出只展示周预估金额。

预估随账号快照读取、手动更新和消费结果回读更新，不写入插件私有状态。单个账号查询失败或响应账号不匹配时单独提示，保留账号列表、额度和卡片操作；无金额时显示“暂无预估”，零金额正常显示。预估不参与自动消费判断，SDK、宿主兼容范围和状态 schema 均不变。

2026-10-24 本地验证通过：Rustfmt、严格 Clippy、3 项 Rust 测试、34 项模拟宿主协议场景、12 项前端契约用例、9 项浏览器回归及生产构建。覆盖列顺序、金额实时更新、零值、只有 Token 而没有金额、预估失败、CSV、深浅主题和窄屏；截图见 `docs/screenshots/overview.png` 与 `verification/ui-artifacts/`。未进行真实宿主安装、线上切换或真实卡片消费。本次为新增展示功能，发布与网站更新需单独安排。

## 历史审查 v0.1.3–v0.1.4

审查范围：personal.quota-manager 0.1.2 -> 0.1.3。

公开发布 v0.1.4 继续沿用上述修正，并使用公开 ZCard 指标卡与 ZTag 会员标签，配色和样式取自共享组件。

## 依据

- [RS Issue #278](https://github.com/zyycn/codex-proxy-rs/issues/278)：自定义业务采用插件；UI 库用于组件和主题一致性；plugins 仓库提供可运行示例。不要求把示例集合安装为运行时依赖。
- RS v3.26.2，提交 `ae5eaa46b447548571e6c46d69bd27d454adb785` 的 `.agents/skills/cpr-plugin-dev`、公开 SDK 及宿主桥契约。
- [UI v0.4.1 安装说明](https://github.com/zyycn/codex-proxy-ui/blob/v0.4.1/playground/guide/installation.md)，当前源码参考 `1496e21637e7e80e87c7f75387e27ced5029187a`。
- [plugins/workbench](https://github.com/zyycn/codex-proxy-plugins/tree/c1e1d5398990097f3987d595e5b3ea737ec2b66e/examples/workbench)，提交 `c1e1d5398990097f3987d595e5b3ea737ec2b66e` 的 README、api/host.ts、api/request.ts、validation.ts、api/schemas 与 api/modules。

## 已有复用和保留项

- 原版已真实依赖 `@codex-proxy/ui`，不是只模仿外观；ZTable、ZPagination、ZSwitch、ZButton、ZIconButton、ZInput、ZInputNumber、ZSelect、ZPopover、ZCheckbox、ZDialog 均为公开组件。
- 保留 Vue SFC + TypeScript、官方 UI Vite 插件和 Tailwind 4 入口；打包静态资源，不加载 CDN 运行时代码。
- 后端通过公开 `PluginSession` / `PluginBuilder` 注册 management v1、maintenance v1，清单及进程协议为 v2；私有状态和原生账号维护通过宿主能力完成，不访问宿主数据库、内部 Rust 模块或账号凭据。
- 安装页主题由宿主注入；仅本地预览调用 UI 公开主题 API。
- 会员标识、额度条和摘要是业务呈现；上游没有对应的额度/重置卡组件，不强行复制或导入宿主内部业务组件。

## 修正项

| 原状态 | 修正 | 位置 |
| --- | --- | --- |
| UI 使用 Git 标签源码依赖 | 切到官方预编译 v0.4.1 tgz，核对官方 SHA-256，锁定 integrity | frontend/package.json、pnpm-lock.yaml |
| 卡片选择为原生自写 radio | 使用公开 ZRadio，保留键盘导航、焦点和禁用状态 | frontend/src/App.vue |
| 插件自定深浅主题兜底色 | 删除自有 HEX 兜底与深色规则，字体/颜色取宿主 token，根背景透明 | frontend/src/style.css |
| API 混在一个泛型强制转换文件 | 按示例分离 host、request、modules、schemas，返回 unknown 后逐字段解码 | frontend/src/api/ |
| 响应仅 JSON.parse 后断言类型 | 校验布尔、数组、非负整数、可空字段、未决操作和记录，处理无效 JSON、非 JSON、错误形状 | frontend/src/api/ |
| Blob 下载导航受隔离策略阻止 | 使用 ZDialog + ZTextarea 展示 CSV，复制/全选，不增加 sandbox 权限 | frontend/src/ExportDialog.vue、format.ts |
| 示例适配来源缺少说明 | 加入来源提交、改动说明和 Apache-2.0 许可，随包提供 | LICENSES/ |

## 不变的业务边界

Free 排除、完整邮箱显示、会员筛选、分页/页容量、内联检测设置、全局关闭同步逐号关闭、手动消费确认、持久幂等请求、原账号启用及分组配置均保留。
不把示例的模型调用、密钥处理或其他无关权限引入本插件，不修改宿主服务或 Nginx。

## 验证

新增前端测试：`node verification/frontend-test.mjs`。公开验证说明见 [docs/VERIFICATION.md](../docs/VERIFICATION.md)。
本地预览不能代替真实 sandbox 安装验收；真实自动启用和消费不用于线上测试。
