## 2026.11.30.0218 — Studio 0.8.32 upstream main

- 固定上游 `EKKOLearnAI/hermes-studio` main `9cc5cca204ed60c2e216ccfe6ce23bfd4ed8b781`，源码版本为 `0.8.32`。
- 三个 Studio 镜像服务同步固定 ACR 镜像摘要 `sha256:dc07a5839b2caf088ebddb7d04a1cffda84e7bb7e280ca88576d040d12229bb3`（linux/amd64）；镜像 tag 为 `v0.8.32-upstream-main-9cc5cca2-202611300000`。
- 使用 Node.js 24.22.1、基础镜像摘要和 npmmirror 构建；Docker 内生产构建、依赖裁剪及 Sharp 运行时校验通过。
- 按当前包装仓 main 的 LazyCat manifest、rootfs 持久化、MCP 和 Docker relay 配置生成 LPK。

## 2026.11.17.0813 — 修复管理员 override 场景的安装错误

- 继续固定 Studio 0.8.25 main `2cbdf181c8d6f6818cebdc893479a88ff82a1cfa` 和既有镜像摘要，未变更上游源码。
- 修复 v2026.11.17.0733 在旧管理员 override 下因 relay 上游缺失而导致整个应用错误的问题：服务健康只检查本地监听，Docker 可用性由独立诊断报告。
- 保留现有主容器 Docker socket 作为受支持的升级模式；旧管理员配置无需先迁移即可启动，目录挂载迁移后启用 socket 自动重连。
- 在真实 lzc-docker 中复现旧 unhealthy，并验证旧配置与迁移配置的 relay、Studio 健康和主容器 Docker API；测试未更改现有应用。

## 2026.11.17.0733 — Studio 0.8.25 upstream main

- 固定 upstream `EKKOLearnAI/ekko-studio` main `2cbdf181c8d6f6818cebdc893479a88ff82a1cfa`，包含账户网关迁移后的 Provider 管理修复；该提交 Build、Test 已通过。
- 三个 Studio 镜像服务同步固定摘要 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui@sha256:2b83646711f2c861f2c868f44c74d2c6f055f0003d03f3efad54806e47af0f46`（linux/amd64）。
- 使用 npmmirror、固定 Node.js 和基础镜像重新构建；源码一致性、Sharp/node-pty 和隔离启动检查通过。
- 包装层增加独立的 Docker Unix socket 转发服务，以目录挂载跟随宿主 socket 重建；保留标准 Docker endpoint，健康检查独立于 Studio。
- 保留 Docker API 原始双向流和背压，支持 exec/attach；源断连不会重放已有操作。
- 管理员 override 合并工具迁移旧的官方单文件挂载，并保留现有端口、权限及其他挂载。
- 增加 socket 替换、转发服务重启、半关闭、大数据流及真实 PostgreSQL/Redis 容器回归。

## 2026.11.13.0254 — Studio 0.8.21 upstream main

- 固定 upstream `EKKOLearnAI/ekko-studio` main `59447845d5abcf63b3b2d78ccf50e1d4627f4866`。
- 两个 Studio 服务同步固定镜像摘要 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui@sha256:e676b25d2f54ad01a557acae8216e877d5c77e2fa68097b6aae9025ffcfd0544`（linux/amd64）。
- 使用淘宝镜像源 `https://registry.npmmirror.com/` 和 `https://npmmirror.com/mirrors/node` 构建。
- LPK SHA-256：`3390ffd1270ed3c66fc33a6fb26a7317ad826e6eadec5d22e9426351e7891752`；包装测试 70 passed、10 subtests passed。

## 2026.11.05.2303 — Studio 0.8.17 upstream main

- 固定 upstream `EKKOLearnAI/ekko-studio` main `35a7158a1ba01eb94e9703f5e9bc98954740e734`。
- 两个 Studio 服务同步固定镜像摘要 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui@sha256:b5e0f91c871cf14705479d31495c9125c362e62b8a816e8735ec4fea6359f7d3`（linux/amd64）。
- 构建配方显式使用 `https://registry.npmmirror.com/` 和 `https://npmmirror.com/mirrors/node`，不依赖宿主机 npm 配置。
- LPK 由现有包装仓流程构建；本次不安装、部署或重启用户设备。

## 2026.11.05.1332 — Studio 0.8.16 upstream main

- 固定 upstream `EKKOLearnAI/ekko-studio` main `59530f6ec03232d1d67ffa6c9c56ad3a01984d5f`。
- 两个 Studio 服务同步固定镜像摘要 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui@sha256:4de9303158273e4280908cc021d703128aae80831e35c07ccca78e099ed975dc`（linux/amd64）。
- LPK 路径为 `lpk/community.lazycat.app.hermes-studio-v2026.11.05.1332.lpk`，大小 `633856` bytes，SHA-256 为 `cfdec79604bf6e515494aaff6e4eaa3934a748c8dd9e734a59a7310838d28d93`；不安装、部署或重启用户设备。

## 2026.11.05.0302 — Studio 0.8.15 upstream main

- 固定 upstream `EKKOLearnAI/ekko-studio` main `97adf924a602b1c9c9c23b691dd81efc8be4eb4b`；上游 Build、Test、E2E 工作流均成功。
- 两个 Studio 服务同步固定镜像摘要 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui@sha256:698a5da89d60e4525873207bf6863d6298dc7f19fcc0aa90abe5aa46ecaaa33a`（linux/amd64）。
- LPK SHA-256：`85c636b1f29ff8e488485216630997af2e99904652205d8cc605ba7fb32bcc26`；本次发布不部署 NAS。

## 2026.11.04.1125 — Studio 0.8.15 upstream main

- 固定 upstream `EKKOLearnAI/ekko-studio` main `6e9eee5020fa91edf9bb4995d5732ff160337c6e`；该提交包含 PR #3676 `e798379d8`，并包含其后已进入 main 的 upstream 修复。
- 两个 Studio 服务同步固定镜像摘要 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui@sha256:cda769c14193c8ddc44170501a5d11078a1640bbb865081e9ea7cd06457b93b2`（linux/amd64）。
- 生产构建、harness、关键 E2E、串行 unit 回归、镜像隔离校验和 LPK 完整性校验通过。
- LPK SHA-256：`565abb45fd24c26c8e4eba2ca215fa47e36167467687775b865a42eeb0a446b4`；本次只发布源码对应 LPK 和证据，不部署 NAS。

## 2026.11.03.1712 — Studio 0.8.14 最新 main

- 固定上游 EKKOLearnAI/ekko-studio main `d43cb6a1008575cf767d974c80dcd19c3fc49e66`，从提交归档构建，不叠加未合并补丁。
- 包含跨 BOT 定时任务总览、原任务会话内纠正、自动验收与修复流程、默认工作区及流式工具身份修复。
- 两个 Studio 服务同步固定 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui@sha256:a6e45b8a8477799ab0d1912590800cc2219a2bf3890a2d03f2060dfed0ee91d7`（linux/amd64），依赖按当前锁文件重新安装。
- 保留 rootfs 持久化、MCP、权限、路由及同源 CORS 配置；更正 README 中已失效的自动发布说明。
- 上游生产构建、规范检查、144 项单元测试、13 项浏览器测试通过；镜像逐文件校验及隔离健康检查通过。
- LPK 从包装仓合并后的 main 重建并作为 Release 资产发布；不安装、部署或重启用户设备。

## 2026.11.02.0355 — Studio 0.8.12 最新 main

- 固定上游 main `e9acaf5ad6c48c0958ec418a182f6962369b4799`，与 Mac 更新同源码，无额外未合并补丁。
- 包含 Bot 工具内嵌分栏、可调右侧 Agent 对话、Agent 设置与活动计数，以及任务结果卡片原有大图标。
- 包含主会话出站工具与思考过滤、需求拆解修复和 0.8.12 主线更新。
- 两个 Studio 服务同步固定同一镜像摘要，保留 rootfs 持久化、MCP、权限及路由配置。
- LPK 从包装仓合并后的 main 重建并作为 Release 资产发布，不自动安装懒猫实例。

## 2026.10.29.0402 — Studio 0.7.39 最新 main

- 固定上游 main `8903409d8eb5f08fb4bfd90096804daa1fcd8e59`，不叠加未合并 PR。
- 包含 Person 共享上下文、阶段与会话模型设置、任务继续和结果记忆、普通聊天隔离修复，以及首次消息建 BOT 与清空会话后新聊天入口。
- 两个 Studio 服务同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.39-main-8903409d-202610290402`。
- 沿用 npmmirror 和匹配的本地 Node 头文件构建，不自动安装或重启实例。

## 2026.10.28.0033 — Studio 0.7.39 最新 main

- 固定上游 main `8e2d46249948bc9473da5f203be142d8d4f21166`，不叠加未合并 PR。
- 包含 Person 设置重设计、上下文与任务执行加固，以及悬浮后台任务活动（#3554、#3560）。
- 两个 Studio 服务同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.39-main-8e2d4624-202610280033`。
- 使用 npmmirror 与匹配的本地 Node 头文件构建；保留原始源码及锁文件，不自动安装或重启实例。

## 2026.10.27.1404 — Studio 0.7.39 最新 main

- 固定上游 EKKOLearnAI/ekko-studio main `af2d7ac6a739e17c16e1d8ad798fa806dd0115e4`，纯主线构建，不叠加未合并 PR。
- 包含 Person 助手共享工作区与后台任务、Edge TTS WebSocket 握手修复、Claude 指令跨提示刷新保留修复。
- 两个 Studio 服务同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.39-main-af2d7ac6-202610271404`，linux/amd64，Node.js 24.22.1，基础镜像按摘要固定。
- 保留既有 rootfs 持久化、MCP、权限、路由及同源 CORS 配置；不自动安装或重启运行中的实例。
- 构建、隔离健康检查、源码一致性与包装测试证据随 Release 提供。

## 2026.10.26.0834 — Studio 0.7.39 最新 main

- 固定上游 EKKOLearnAI/ekko-studio main `73083384c128b55260eadcbb8f9ef35a47a292c3`，使用 git archive 纯提交构建，不叠加未合并 PR。
- hermes-webui 与 lazycat-ticket-lease 同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.39-main-73083384-202610260834`（linux/amd64），基础镜像按摘要固定，Node.js 24.22.1。
- 保留现有 rootfs 持久化、MCP、权限、路由和同源 CORS 配置；不自动安装或重启已部署实例。
- 完整镜像构建、Sharp、隔离运行及包装测试记录与镜像/LPK 哈希随 Release 提供。

## 2026.10.24.1357 — Studio 0.7.39 最新 main

- 固定上游 EKKOLearnAI/ekko-studio main `7660c3ba995d62f9998f6a17f575676c6bef738a`，从完整纯主线源码构建，不叠加未合并 PR。
- 包含设备窗口复用和存储隔离、远程模式桌面浏览器自动共享、macOS Cmd 快捷键与 contenteditable 输入修复，以及浏览器主题同步和缓存初始化修复。
- hermes-webui 与 lazycat-ticket-lease 同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.39-main-7660c3ba-202610241357`，linux/amd64；基础镜像按摘要固定。
- 保留包装 main 的 rootfs 持久化、MCP、权限、路由和同源 CORS 设置；不自动安装或重启 LazyCat 实例。
- 源码、镜像摘要、LPK 哈希和验证结果随 Release 溯源附件提供。

## 2026.10.22.0940

- Publish upstream main a1afbf95e63f648cb7d57c2aa0ed72d465aed5e7 (Studio 0.7.38), with Node.js 24.22.1.
- Remove CORS_ORIGINS wildcard and restore upstream same-host defaults.
- Pure upstream main: does not include unmerged JEV/screenshot PRs or local PR3478 follow-up fixes.

## 2026.10.21.0705 — Studio 0.7.38 最新 main

- 固定上游 EKKOLearnAI/ekko-studio main `0760128df02dbcc2c7bd3776edcfbd8035dc58d7`，从纯主线源码构建，不叠加未合并 PR。
- 包含依赖安全升级、隐私政策入口与抽屉布局、主题、页头避让等最新主线修复。
- 两个 Studio 服务同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.38-main-0760128d-202610210705`（linux/amd64），基础镜像按摘要固定。
- 保留 rootfs 持久化、MCP 集成、CORS、自定义域名、上传限制及权限配置；不自动安装或重启实例。
- 测试、镜像摘要和 LPK 哈希见 Release 溯源附件。

## 2026.10.20.0313 — Studio 0.7.37 最新 main 与自定义域名 WebSocket

- 固定上游 EKKOLearnAI/ekko-studio main `a8bc389731d105ea45a14012159255ce1e5f33a1`，从纯主线源码构建，不叠加未合并 PR。
- 合入包装 PR #138：`CORS_ORIGINS=*` 允许任意 HTTP / WebSocket 来源，保留登录与权限校验。
- 同步 hermes-webui 与 ticket-lease 镜像为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.37-main-a8bc3897-202610200313`（linux/amd64）。
- 保留 rootfs 持久化、MCP 集成、上传限制及权限配置；不自动安装或重启实例。

## 2026.10.18.1418 — Studio 0.7.36 上游 main

- 同步 EKKOLearnAI/ekko-studio main `dfca4ba7f9cd9c5ad66187eb326301043e097898`，未合入额外 PR。
- 包含账户级模型 Responses API 与密钥设置，以及 main 已合入的修复。
- 更新 Hermes Studio 和 ticket-lease 服务镜像为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.36-main-dfca4ba7-202610181418`。
- 保留现有 rootfs 持久化、MCP 集成、上传限制与权限配置。

## 2026.10.12.1549 — Studio 0.7.34 最新 main

- 固定上游 `EKKOLearnAI/ekko-studio` main 提交 `e34bdd9527854086e5d16d395d53f554ae7e3192`（Studio 0.7.34），从纯主线源码构建。
- 包含已合并的原生模型发现及具体模型显示、会话与运行时修复、usage/成本统计和 Codex Responses 代理 usage/输出上限修复。
- 两个 Studio 服务同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.34-main-e34bdd95-202610121549`；保留最新包装 main 的 rootfs 持久化、升级协调器、MCP 和权限配置。
- 源码提交、固定基础镜像摘要、验证结果及 LPK 哈希随 Release 溯源附件提供；不自动安装或重启实例。

## 2026.10.11.0839 — 已有会话输入栏具体模型显示

- 固定上游未合并 PR #3360 提交 `6c3c67ceb14c6b43807cdec1b1858cd3d3cd008c`（Studio 0.7.33），不宣称为纯主线版本。
- 已有 Global 会话输入栏、悬浮提示和工作流节点会话栏统一使用原生模型名称解析；Claude 的 opus/default 别名显示发现目录返回的具体 ID，保留原生选择值用于继续执行。
- 兼容历史 Claude Agent 身份，元数据缺失时保留原 ID；输入栏及节点详情继续只读，新增 native cache resolvedModel 类型校验。
- 89 项相关单测、31 项浏览器回归覆盖新建/恢复、桌面/移动端、提示、工作流和继续发送；测试及制品校验随 Release 溯源附件提供。
- 两个服务同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.33-pr3360-6c3c67ce-202610110839`；保留 rootfs 持久化与包装，不自动安装或重启实例。

## 2026.10.11.0726 — Claude 具体 ID 与模型数量修正

- 固定上游未合并 PR #3360 提交 `5182fca85f3bead274d112d5d2bd2edc9cc7f730`（Studio 0.7.33），含先前 CI 断言修复；不宣称为纯主线版本。
- Claude 模型名称直接显示 CLI 的具体 ID，移除额外的 Opus/Sonnet 标签与圆括号；native `resolvedModel` 单独作为公开元数据返回，执行仍保留原生选择值。
- 默认别名与显式模型解析到同一 ID 时只显示一项；保留 Agent 默认选择及旧选择的恢复和执行，计数不再包含空默认项。当前 CLI 四个具体模型显示为 4。
- Claude Code 原生目录与 Claude OAuth API/缓存目录来源独立，不把旧 fallback 预设当作 CLI 可用模型。
- 两个服务同步镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.33-pr3360-5182fca8-202610110726`；保留 rootfs 持久化及包装内容，不自动安装或重启实例。测试与制品校验见 Release 溯源附件。

## 2026.10.11.0528 — PR #3360 Claude 具体模型显示修复

- 更新至上游未合并 PR #3360 冻结提交 `5d32e073649a56e96d414ee99fab95508c694a40`（Studio 0.7.33），包含 Claude 模型发现修复及该 PR 最新工作流兼容修复；不宣称为纯主线版本。
- Claude 模型名称展示 CLI 返回的具体 `resolvedModel`，例如 `Opus (claude-opus-5-5)`；支持按具体 ID 搜索，执行仍保留原生别名及上下文窗口选择值。
- 旧版 CLI 未返回具体模型时保留原名称，不猜测模型版本；初始化账号对象不会进入模型目录。
- 两个服务同步更新至唯一 ACR 镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.33-pr3360-5d32e073-202610110528`，保留现有 rootfs 持久化与包装内容。
- 真实 Claude CLI、单测、桌面/移动端浏览器、构建与制品校验随 Release 附件溯源；不自动安装或重启在线实例。

## 2026.10.11.0501 — PR #3360 原生模型与推理强度选择

- 按指定上游 `EKKOLearnAI/ekko-studio` 未合并 Draft PR #3360 冻结提交 `28e13cab5099a0001ed49a7051f2f0c14b7dfd5d`（Studio 0.7.33）构建；不宣称为纯主线版本。
- 单聊新建、群聊成员和工作流节点共享原生模型选择，持久化模型和推理强度并传递到执行；支持模型发现缓存及 Cursor/Antigravity 模型族映射。
- 工作流节点会话面板展示实际执行模型，模型及推理强度配置只读；改进 OpenCode 嵌套错误展示。
- 两个 Studio 服务同步更新至唯一 ACR 镜像 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.33-pr3360-28e13cab-202610110501`；保留现有包装和 rootfs 持久化内容。
- 构建、测试、镜像摘要和 LPK 哈希随 Release 溯源附件提供；上游完整套件限制据实记录，不自动安装或重启在线实例。

## 2026.10.09.1401 — Studio main + PR #3334 Codex usage / 输出上限修复

- 基于上游 `EKKOLearnAI/ekko-studio` main `286cf8f8a1abb279d992a099ddc00f3abaf3b669`（0.7.32），叠加未合并 PR #3334 提交 `e13c48bdb1f243d65366cb62e1f0e6a0d201ece8`；应用 PR 尚未合并，不宣称为纯主线版本。
- Codex Responses 代理对 chat_completions / anthropic_messages 供应商回传规范化 usage（含缓存与推理 token），恢复 Codex 自动压缩；Anthropic `max_tokens` 改用模型输出上限，不再写死 4096。
- 镜像从源码完整构建（基础镜像按 digest 固定），两个 Studio 服务同步更新至唯一 ACR 标签；保留 rootfs 持久化、协调器、权限防护及已有包装内容。
- 测试、镜像摘要、LPK 哈希随 Release 溯源附件提供；不自动安装或重启在线实例。

## 2026.10.06.1145 — Studio latest main

- 同步上游 `EKKOLearnAI/hermes-studio` main `0c28364789771dd0b197b9506e5cdeee52743876`（0.7.30），不叠加未合并 PR。
- 包含 P2P STUN fake-IP DNS 解析、模型元数据/计费、推理努力和主题相关主线修复。
- 两个 Studio 服务同步更新至唯一 ACR 镜像，保留 rootfs 持久化、协调器、权限防护及已有包装内容。
- 测试、镜像摘要、LPK 哈希随 Release 溯源附件提供；不自动安装或重启在线实例。

## 2026.10.05.1152 — Ekko Studio 0.7.30 latest main

- 同步 `EKKOLearnAI/ekko-studio` main `0c4792e6cea89ce592de8dd3bd8ae53bccc882ab`，不叠加未合并 PR。
- 包含最新主线 P2P 上行网卡绑定、Docker UDP 端口发布及相关主线改进。
- 两个 Studio 服务统一使用新的唯一 ACR 镜像标签，保留 rootfs 持久化、升级协调、权限防护及已有包装内容。
- 构建、测试、镜像摘要和制品校验记录随 Release 溯源附件提供；不自动安装或重启在线 LazyCat 实例。

## 2026.10.04.0942 — PR #3287 Claude Code 启动策略（已验收）

- 包装 main 指向 PR #3287 冻结提交 `77e49b32e163082283d75835d0a1664007e9dbbb` 的已验收镜像；应用 PR 尚未合并，不宣称为纯应用主线版本。
- Claude Code Global/Scoped 使用 `IS_SANDBOX=1` 和 `--dangerously-skip-permissions`；移除 root auto 分支，当前 PR 未恢复 `--allowedTools` 显式声明。
- 发布已安装验收的原 LPK，不重新生成：SHA-256 `30c12ef50c8be5b248581a41e166c073c1b7ab71d65a6a56951301b0390bc06d`，632,320 字节。
- 镜像 manifest digest：`sha256:fd568884d55b24344cd093627dd9a8f67b175d7b9c2c7452e52a16a79c95951a`。
- 保留现有 rootfs 持久化及包装内容，不执行安装、部署或重启。

## 2026.10.04.0335 — Ekko Studio latest main

- 同步上游 main ae238d0ae452d16296bcfe33b0d45aa10959d550，Studio 0.7.29；不叠加未合并 PR。
- 包含主线新增 coding agent、图片输入及 Windows 长提示词等修复。
- 保留 rootfs 持久化、升级协调与权限防护，不预装第三方 CLI。
- 精确来源、镜像摘要与制品哈希随 Release 溯源附件提供。

## 2026.10.03.1119 — Ekko Studio 0.7.29 main

- 同步上游 main 637a6fbbac5325f97b79ec12ec7263a5503039a2，不叠加未合并 PR。
- 包含主线 Agent 更新路径修复、Antigravity scoped、工作区下载和多模态标题修复。
- 保留 rootfs 持久化、升级协调和权限防护；不预装第三方 CLI。
- 构建来源、镜像摘要与 LPK 校验记录随 Release 附件提供。

# 2026.10.01.1453（Rootfs 持久化权限防护修复）

- 新增启动前 overlay 挂载探测，在 base/upper/work 变更前发现缺失 SYS_ADMIN 或挂载故障，失败时停止，不再以 0 dirs overlay 假持久化运行。
- 任一正式 rootfs 挂载失败或少于六个挂载时停止启动，防止 gh 等持久化工具被隐藏。
- 随包提供管理员 override 合并工具与修复说明；保留 nginx 等原配置，拒绝冲突，不自动修改宿主机。
- 移除不受支持的 application.privileged 字段，权限仍来自包内 compose override。管理员 override 的平台优先级无法由 LPK 绕过。
- 运行镜像保持 0.7.26 main 97203089，无需重建镜像；不自动安装或重启现有实例。

---

# 2026.10.01.1018（Ekko Studio 0.7.26 main）

- 严格基于 `EKKOLearnAI/ekko-studio` 最新 `main@972030895c203f36de2328b9266913b857137683`（0.7.26）构建，不携带未合并 PR。
- 同步导航与移动端布局、Gateway 启动控制、完成任务用量与 Token 速度展示、Grok/DeepSeek 角色兼容，以及 Coding Agent 上下文溢出恢复。
- 两个 Studio 服务同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.26-main-97203089-202610011010`，保留 rootfs 持久化、MCP 代理和 Coding Agent CLI PATH。
- 镜像 manifest digest：`sha256:74ace69bc4c2c154a454821f517b19b9f3e807a80640d9227d303f96a26eacc8`（`linux/amd64`）。
- 完整覆盖率测试：751 个测试文件通过、6865 项测试通过、14 项跳过；harness 和源码构建通过。
- 本次仅发布镜像、LPK 和 GitHub Release，不自动安装、部署或重启现有实例。

---

# 2026.09.30.1300（Coding Agent CLI PATH 修复）

- 修复 LazyCat manifest 覆盖镜像 `PATH` 后遗漏 Studio 托管 npm bin 目录的问题。
- 终端现在优先使用 `/home/agent/.hermes-web-ui/coding-agent/npm/bin` 中由 Agent Manager 管理的 Claude Code、Codex、Pi、Grok、OpenCode 与 DSH。
- 同步写入 `.profile`、`.bash_profile` 和 `.bashrc`，确保登录 Shell 与交互式 Shell 在升级后均可直接执行这些命令；Cursor CLI 继续使用 `~/.local/bin/agent`。
- 运行时镜像保持为 Studio 0.7.25 main `c8ea5ba0`，无需重建镜像。

---

# 2026.09.30.1216（Hermes Studio 0.7.25 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@c8ea5ba069ec31524f77ae3ac2b0e65c398804b6`（Studio 0.7.25）构建，不携带任何未合并 PR。
- 同步上游 0.7.25：新增 Cursor CLI 与 DSH 原生配置，增强浏览器批量操作、JEV 评估、标签页管理和大页面处理，并完善用量成本与模型价格/限额刷新。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.25-main-c8ea5ba0-202609301216`。
- 远端镜像 manifest digest：`sha256:4c9077fd3171f07b179fa499974c6dbbe182cb51aa56bf9893f62527375e63db`（`linux/amd64`）。
- 本次只发布镜像和目标仓库配置，不自动安装、部署或重启现有实例。

---

# 2026.09.23.0955（Hermes Studio 0.7.24 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@8295cb43909a0ae4b53de285019c9335af3f736b`（Studio 0.7.24）构建，不携带任何未合并 PR。
- 同步上游 5 个已合并变更：发布 Studio 0.7.24（#3153）、修复桌面包版本（#3154）、修复 DSH 依赖重复与启动诊断（#3156）、修复多 Studio 实例的 Hermes 托管 MCP 路由（#3157）、新增 JEV 设置页与共享评估客户端（#3159）。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.24-main-8295cb43-202609230955`。
- 远端镜像 digest：`sha256:dd4a9df6e6bbafeac74e89846a426a52815e734428576b09303148e59d41021f`（`linux/amd64`）。
- 本次只发布镜像和目标仓库配置，不自动安装、部署或重启现有实例。

---

# 2026.09.22.1840（Hermes Studio 0.7.23 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@2ef4c445fba1a9717c45e45c491ecae610bd612e`（Studio 0.7.23）构建，不携带任何未合并 PR。
- 同步上游 6 个已合并变更：Live Activities 推送携带 App 语言（#3152）、忽略旧会话推送 opt-out（#3151）、会话上传附件纳入共享文件访问（#3144）、仓库引用指向 ekko-studio（#3147）、隐藏社交推送入口并关闭事件投递（#3146）、保留附件消息生成标题（#3132）。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.23-main-2ef4c445-202609221840`。
- 远端镜像 digest：`sha256:e5e05dc2becf21a2b8e618cf1c80ea124b636c03d2768dfa4ca54655b68ce24e`（`linux/amd64`）。
- 本次只发布镜像和目标仓库配置，不自动安装、部署或重启现有实例。

---

# 2026.09.21.1416（Hermes Studio 0.7.23 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@e7e4fdd8eb7f199d520d49a8ace74abee76b65f7`（Studio 0.7.23）构建，不携带任何未合并 PR。
- 同步上游 20 个已合并变更：新增 iOS Live Activities 编排和 App 会话共享能力，完善共享语音与上下文权限，并恢复 Android 任务通知进度。
- 修复 Coding Agent 原生压缩超限恢复与 interaction MCP 命名空间；模型设置按页面所选 Profile 过滤并保留会话推送偏好。
- 通知内容预览默认启用并优先采用 Agent 最终回复；同时修复群聊历史清理恢复、头像和 DSH manifest 包身份。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.23-main-e7e4fdd8-202609211416`。
- 远端镜像 digest：`sha256:0c7b0e2d9ad8b73060202b62e9cacfe3d33d1f2f608cef2bac139658d222ea5f`（`linux/amd64`）。
- 本次只发布镜像和目标仓库配置，不自动安装、部署或重启现有实例。

---

# 2026.09.19.0115（Hermes Studio 0.7.23 main）

- 两个服务同步使用 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.23-main-f2dddd80-clickroute-202609190920`，源码基线为上游 `main@f2dddd80fe24643ce63743352135e538fccd3141`。
- 保留 rootfs 升级 `flock` 回退：Docker coordinator 不可达时使用实例本地锁；不提供跨实例主机级排队。coordinator 可达但队列或锁创建失败时仍 fail-closed。
- 以下 0.7.22 + PR #3101 条目为历史构建记录，不代表此版本当前镜像或推送机制。

---

# 2026.09.18.2359（Hermes Studio 0.7.22 + PR #3101）

- 更新至 `EKKOLearnAI/hermes-studio` PR #3101 exact HEAD `9a02b179e`。
- 明确区分社交消息目标与移动端 APNs 目标：未配置 Telegram、飞书或微信目标时不再输出误导性的 `no active target` 警告。
- 新增安全的 `[run-push] target bound` 日志，仅记录平台和 snapshot 是否存在，便于完整自动推送验收，不记录凭据或设备标识。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.22-pr3101-9a02b179-202609181604`。
- 远端镜像 digest：`sha256:e0ccd91fa734ccbff522d83d8e3b948d498679e6dc5daf1fd682f6dc1f32cd7d`（`linux/amd64`）。

---

# 2026.09.18.2338（Hermes Studio 0.7.22 + PR #3101）

- 基于 `EKKOLearnAI/hermes-studio` PR #3101 exact HEAD `29adfe78d9c7b8ec8d2e757beec3ca395ca9d283`，为 iOS `/push/v1/send` 的网络错误、408、429 与 5xx 增加有界重试。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.22-pr3101-29adfe78-202609182321`。
- 远端镜像 digest：`sha256:1d55996e7d7134918caa0d2581c63c8780b5dfd04ba0aa0db4eaa6bc4d14f8ab`（`linux/amd64`）。

- rootfs 镜像升级时，如果 LazyCat 初始化阶段暂时无法连接共享 Docker
  coordinator，改用 `/lzcapp/cache` 上的进程级 `flock` 串行锁继续重建，
  避免 `hermes-webui` 因 coordinator 不可用直接退出。
- Docker coordinator 可用时仍保留原有主机级排队、进度心跳和失败保锁行为；
  coordinator 已连接但创建队列或锁失败时继续 fail-closed。

---

# 2026.09.18.1622（Hermes Studio 0.7.22 + PR #3095）

- 基于 `EKKOLearnAI/hermes-studio` `main@516361c49589f7eb9f7f57fbcc6a2e5615096603`（Studio 0.7.22），并集成待上游审批的 PR #3095 exact HEAD `f34138e789d96c2f072a064387fbeada9de1a1f3`。
- 修复 Claude Code 在 root 环境使用 `--permission-mode auto` 时，任务计划更新工具会被权限分类器误拦截的问题。
- 仅精确允许 `mcp__ekko-studio-interaction__ekko_studio_update_plan`；其他 MCP 写操作不额外放行，非 root 与 Windows 启动行为保持不变。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.22-pr3095-f34138e7-202609181622`。
- 远端镜像 digest：`sha256:bd1976e29d77e41b8814f834161af9e9d3d9747525db23e8f7342800b5224737`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装、部署或重启现有实例。

---

# 2026.09.18.1332（Hermes Studio 0.7.22 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@516361c49589f7eb9f7f57fbcc6a2e5615096603`（Studio 0.7.22）构建，不携带任何未合并 PR。
- Task Plan 固定显示在每轮末尾，并新增 agent-scoped interaction MCP 与群聊任务卡（PR #3080、#3085）。
- 移动终端输出改为有界输入窗口；运行时兼容 HTTP MCP transport aliases，并修复 Skill frontmatter 跨字段污染（PR #3079、#3081、#3083）。
- 新增 `ekko-studio` npm 发布与旧升级兼容；会话置顶状态持久化到数据库（PR #3084、#3091）。
- App 通知恢复群聊活动与 clarification 快照，并持久化运行快照和通知进度事件（PR #3090、#3093）。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.22-main-516361c4-202609181332`。
- 远端镜像 digest：`sha256:fd2dc743f9fd4ba56466acb190928c4e4a3b635f9f69c81e00dab1db074e87fc`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装、部署或重启现有实例。

---

# 2026.09.16.2048（Hermes Studio 0.7.22 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@b036cf24479a652559ea19e48143069e8596b61e`（Studio 0.7.22）构建，不携带任何未合并 PR。
- Hermes runtime browser bundle 新增完整性验证，并保留 desktop latest 资源（PR #3073）。
- Grok runtime config 保留多行配置值（PR #3072），DeepSeek reasoning replay 保留推理内容（PR #3078）。
- App relay 新增持久移动终端会话（PR #3076），Studio 升级至 0.7.22（PR #3075）。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.22-main-b036cf24-202609162048`。
- 远端镜像 digest：`sha256:2b0cc957bad5e05d61a94fe59b4821fdb38a86e0f0135e5cdfcf3e801688dc19`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装、部署或重启现有实例。

---

# 2026.09.15.2051（Hermes Studio 0.7.21 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@d692027e25b189b4ed031ef00c2e8183cb82798d`（Studio 0.7.21）构建，不携带任何未合并 PR。
- 新增独立 Task Plan MCP 与逐轮上下文同步（PR #3053），并修复全局 Coding Agent 启动时 Studio MCP 注入（PR #3055）。
- Agent Bridge 的 Unix socket 路径过长时自动回退 TCP（PR #3048）；修复 apikey 域名环境变量替换跨行匹配（PR #3046）。
- 聊天思考状态显示 Agent logo（PR #3052），OpenRouter 请求与模型目录统一使用 Ekko Studio attribution（PR #3056）。
- 同步刷新 OpenAPI schema（PR #3054）。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.21-main-d692027e-202609152051`。
- 远端镜像 digest：`sha256:a3515d1e520785021a44cd625209c3b0c1a6a2349d70f2fe4e03175c77f0a4de`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装、部署或重启现有实例。

---

# 2026.09.14.1144（Hermes Studio 0.7.21 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@06cd59436c2f520a32ae6bd02f27d2c7e3229ce4`（Studio 0.7.21）构建，不携带任何未合并 PR。
- 包含已合并 PR #3038：为 Studio 生成的 DSH 插件 manifest 补齐版本字段，修复全局 DSH 会话在请求扩展准备阶段失败。
- 包含已合并 PR #3044：Coding Agent 启动统一补全 npm 全局 `bin` 路径，修复已安装 Codex 等 Agent 仍报 `spawn ... ENOENT`；Agent 确实未安装时改为可操作的友好提示。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.21-main-06cd5943-202609141144`。
- 远端镜像 digest：`sha256:f999715184530a7a3eb2215226801d8cec1e6aa47aa0d48f0c0a023b76a48aeb`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装、部署或重启现有实例。

---

# 2026.09.14.0041（Hermes Studio 0.7.21 main）

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main@4a81f50ceec5510386b6503c9f7aa4e04bee75e6`（Studio 0.7.21）构建，不携带任何未合并 PR。
- 包含已合并的 PR #3033：全局 Claude Code 会话由 Studio 在每轮运行前解析并注入最新 Claude OAuth access token，Studio 继续作为授权与刷新唯一管理方。
- 保留 main 已包含的 Ekko MCP HTTP transport alias 兼容修复（PR #3031）。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.21-main-4a81f50c-202609140041`。
- 远端镜像 digest：`sha256:0374614a1cad51ceaa4ce57f709ca4b409de8817151b906f1b57449454133274`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装或重启现有实例。

---

# 2026.09.13.1705（LazyCat MCP Ticket 自动恢复）

- 移除包装层自定义的 15 分钟 Ticket TTL；Ticket 仍只保存在当前
  `lazycat-ticket-lease` 进程内存中，不写入磁盘、配置、Catalog、日志或响应。
- 参考 `lazycat-mcp` 的按请求捕获方式，通过 Nginx 非阻塞镜像每个正常
  Hermes Studio 请求，并使用其中由 LazyCat ingress 注入的当前用户身份
  刷新内存 Ticket。
- sidecar 或应用重启仍会安全清空内存 Ticket，但用户下一次访问 Studio、
  发送消息或调用 API 时会自动恢复，不再依赖页面定时器存活。
- 保留页面首次加载与每五分钟主动捕获作为兼容兜底；重复捕获相同 Ticket
  不再产生续租日志。
- 继续拒绝跨用户替换、调用方伪造身份头和未知 MCP 目标；被动捕获失败不会
  阻断 Hermes Studio 页面或 API。
- 运行镜像保持
  `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.21-pr3031-b45452fa-202609130654`
  不变，本次仅更新 LazyCat 包装层。

---

# 2026.09.13.0654（Hermes Studio 0.7.21 + PR #3031）

- 基于 `EKKOLearnAI/hermes-studio` `main@39b2e4477500fb97ccfc356868533775743e0629`（Studio 0.7.21），并集成待上游审批的 PR #3031 exact HEAD `b45452fa8e1b43508ba8123d5b0911d32f24497e`。
- 修复 Ekko MCP 配置保存兼容性：`http`、`streamable-http`、`streamableHttp` 与 `streamablehttp` 会规范化为 `streamable_http`，不再返回 400。
- 继续拒绝旧式 `sse`，避免将不同协议错误映射为 Streamable HTTP。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.21-pr3031-b45452fa-202609130654`。
- 远端镜像 digest：`sha256:e7795e43d4abfa4cecb093cb548400676d26cc39dd22b3ce99bb5ab10acdf05b`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装或重启现有实例。

---

# 2026.09.12.1222（Hermes Studio main）

- 严格基于 `EKKOLearnAI/hermes-studio` `main@6e9e687177c3fe2e2bbd060037d3addea812fd5e`（Studio 0.7.20）构建，不携带任何未合并 PR。
- 新增 DeepSeek Harness（DSH）安装管理，并接入单聊、群聊、工作流、Web 插件及 Agent 预设。
- Docker 中通过 Studio 安装的 Coding Agent 现在随数据卷持久化，容器重建或升级后不再丢失。
- 修复全局 Coding Agent、Grok 用量与模型归属，以及 Hermes Agent 0.21+ 审批会话关联。
- 更新 apikey 默认域名并迁移旧端点；同步 Pi 适配器策略、OpenCode 命令及 Linux 图标改进。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.20-main-6e9e6871-202609121222`。
- 远端镜像 digest：`sha256:108be1c175d1b0847d944db3b313de4dfeb6b3e9d432bc216de89541a6c7b4f7`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装或重启现有实例。

---

# 2026.09.11.0950（Hermes Studio main）

- 严格基于 `EKKOLearnAI/hermes-studio` `main@528934a6dc2659e4ae4d04e2129721de9eaaae9a`（Studio 0.7.19）构建，不携带任何未合并 PR。
- Pi 与 `pi-mcp-adapter` 改为跟随兼容版本范围，不再精确固定版本。
- 当用户自行安装 Pi 时，跳过内置 `pi-mcp-adapter`，避免重复加载或覆盖用户配置。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.19-main-528934a6-202609110950`。
- 远端镜像 digest：`sha256:91c168694d295bdc0f9d4d8f8dab691a7d068fd9cf94702d8712e74f08a03942`。
- 本次只发布镜像、LPK 与 GitHub Release，不自动安装或重启现有实例。

---

## Rootfs upgrade coordinator fail-closed

- Use an independent small coordinator image on the shared playground Docker.
- Refuse rootfs rebuild when coordination fails; retain locks on failure.
- Remove time-based lock revocation and check copy failures before fingerprints.
- Add executable three-process mutual exclusion and failure-path tests.
- Pin Hermes services to v0.7.18-unified-events-202609071405.

# 2026.09.04.1551（main + PR #2820 + PR #2885）

- 上游基线：`EKKOLearnAI/hermes-studio main@dfb86f3c6920b6f58c919565bea9c5498dcbf835`（v0.7.17）。
- 集成未合并 PR #2820：`c8627968d619a106897b90ab1031fade514fdb0a`，增加 Agent 一次性移动端定位请求。
- 集成未合并 PR #2885：`58f4bc1901a8dbc352f85df3fb0e807d8061d8d9`，增加发送前待上传图片预览。
- 组合构建 tree：`e52b6a2c6b7f5868b433d2fac165f118e6de2077`。
- 运行镜像：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.17-main-dfb86f3c-pr2820-c8627968-pr2885-58f4bc19-202609041551`。
- 镜像 digest：`sha256:97fe00703a947f0d28b7f846924b58efd0f2fc94999d921afaa2a0dba7f50785`。
- 两个 PR 定向回归 72 项通过，生产构建通过。全量测试受当前打包机已安装 Hermes Runtime 与并发性能影响存在 13 项环境相关失败，未发现落在 #2820/#2885 定向测试中。

---

# 2026.09.02.1223（启动条形进度）

- rootfs 升级等待队列现在每 10 秒输出一条会移动的 ASCII 条形进度，启动页不再只显示静态等待文字。
- 计算、清理和复制阶段输出 30 格确定进度条，并在条形后保留真实百分比、阶段及已复制/总容量。
- WatchCat 使用的 Docker 进度标记保持不变；本次仅增强 LazyCat 启动日志中的可视反馈。
- 继续使用 Hermes Studio 0.7.16 镜像 `v0.7.16-main-292a675d-202609021115`，不重复构建运行镜像。

---

# 2026.09.02.1115（正式发布）

## Hermes Studio 0.7.16

- 严格基于 `EKKOLearnAI/hermes-studio` `main@292a675d6cc82b50baae51d1268980186a985929` 构建，不携带未合并 PR。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.16-main-292a675d-202609021115`。
- 远端镜像 digest：`sha256:e7c11d4f9944a240bc3a03f44c87b5d4a96f47b1ffa3f2b1cd26b5c29f7b8d85`；镜像内 Hermes Studio 0.7.16、Hermes Agent 0.21.0、Node 24.15.0、node-pty、Sharp 与 `/livez` 验收通过。
- 同步上游 0.7.13–0.7.16：统一 Hermes Runtime 选择和损坏版本回退、离线版本检测与可控重启、Ekko 文件读取保护和跨平台命令、Coding Agent scoped/global 隔离模式、Grok Coding Agent，以及 Windows 旧数据安全迁移。
- 保留 `HERMES_MAX_UPLOAD_SIZE=524288000`、LazyCat MCP Ticket 隔离、设备级 FIFO rootfs 升级协调和全 rootfs 持久化。
- 本次发布只构建镜像和 LPK；不安装、不部署、不重启现有实例。

---

# 2026.08.31.1043（升级队列完整 ID 修复）

- 修复 `2026.08.31.0750` 仍会永久停在“waiting for host-wide upgrade slot”的根因：`docker run -d` 返回 64 位完整容器 ID，而 FIFO 枚举此前使用 `docker ps -q` 的 12 位短 ID，导致当前实例永远无法识别自己是队首。
- 所有升级协调器的容器枚举统一增加 `--no-trunc`，保证等待队列、进度标记和清理逻辑始终使用完整 ID。
- 新增回归测试，明确覆盖完整 ID 与短 ID 不相等，并禁止升级协调器重新引入截断 ID 查询。
- 继续使用 Hermes Studio 0.7.12 镜像 `v0.7.12-main-c990be4c-202608302336`；本版本取代有缺陷的 `2026.08.31.0750`。

---

# 2026.08.31.0750（升级队列恢复修复）

- 修复设备上遗留的旧版 rootfs 等待队列没有配套进度标记时无法被清理、导致所有多实例永久停在“waiting for host-wide upgrade slot”的问题。
- 当等待队列缺少进度心跳时，改用 Docker 容器创建时间判断是否超过 5 分钟；新建队列保留安全窗口，过期孤儿队列会被自动删除。
- 继续使用 Hermes Studio 0.7.12 镜像 `v0.7.12-main-c990be4c-202608302336`，不重复构建运行镜像。
- 本修复基于 nasw 实机失败日志完成定位；安装前包装测试和 LPK 构建需重新通过。

---

# 2026.08.30.2336（正式发布）

## Hermes Studio 0.7.12

- 严格基于 `EKKOLearnAI/hermes-studio` `main@c990be4cf4baed7ceefa8fba89b12c448ad07e1b` 构建，不携带未合并 PR。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.12-main-c990be4c-202608302336`。
- 远端镜像 digest：`sha256:6ae4f4cc9edc27f373a9e3be74e56d10ce0161d3fbdf493170aa00943c72f4cb`；镜像内 Hermes Studio 0.7.12、Hermes Agent 0.20.6、Node 24.15.0、node-pty、Sharp 与 `/livez` 验收通过。
- 同步上游 0.7.11–0.7.12 及最新 main：DeepSeek thinking tool calls、shell 包装 Runtime 启动恢复、pending interaction 超时体验、升级启动崩溃隔离、Ekko Runtime 模块自愈，以及 Windows Hermes Home、启动和文件系统重试修复。
- 纳入 `2026.08.30.1100` 包装改进：rootfs 升级使用设备级 FIFO、心跳与过期标记清理，并通过 `/proc/<pid>/io` 显示复制进度，避免递归扫描 Btrfs 目标目录。
- 保留 `HERMES_MAX_UPLOAD_SIZE=524288000`、LazyCat MCP Ticket 隔离和全 rootfs 持久化。
- 本次发布只构建镜像和 LPK；不安装、不部署、不重启现有实例。

---

# 2026.08.30.1100（启动进度与排队修复）

- 修正升级协调器错误地通过容器 hostname 查找 playground Docker 镜像，导致队列未注册的问题；现在直接使用当前 Hermes Studio 镜像创建协调标记。
- 等待队列、活动锁和进度标记增加 10 秒心跳；心跳超过 5 分钟未更新时自动清理，避免异常退出留下永久锁。
- rootfs 重建重新显示百分比、阶段、已完成容量和总容量。
- 百分比改为读取复制进程 `/proc/<pid>/io`，不再周期性递归扫描 Btrfs 目标目录。
- 复制与清理继续使用 idle I/O 调度，所有实例仍按设备级 FIFO 顺序执行。

---

# 2026.08.29.2216（正式发布）

## Hermes Studio 0.7.1

- 严格基于 `EKKOLearnAI/hermes-studio` `main@470cc6a34c046cba2e7d8ab28935dac377a4b005` 构建，不携带未合并 PR。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.7.1-main-470cc6a3-202608292216`。
- 远端镜像 digest：`sha256:e7a35c92ae0f6549c740283783c103d33126058a61be72d5befb08aa26093bda`；镜像内 Hermes Studio 0.7.1、Hermes Agent 0.20.6、Node 24.15.0、node-pty、Sharp 与 `/livez` 验收通过。
- 同步上游 0.7.0–0.7.1：全局 Agent 配置、历史内联图片清理、开发数据目录隔离、Studio 设置与 Agent 管理修复，以及内存持久化和故障恢复增强。
- 移除只适用于上一镜像的旧 rootfs 指纹免快照迁移；从更早版本直接升级且缺少 `.image-ref` 时会正确重建基线，已有 `.image-ref` 的当前版本仍按镜像变化执行升级。
- 保留 `HERMES_MAX_UPLOAD_SIZE=524288000`、LazyCat MCP Ticket 隔离和设备级 FIFO rootfs 快照协调。
- 本次发布只构建镜像和 LPK；不安装、不部署、不重启现有实例。

---

# 2026.08.29.0404（I/O 保护更新）

## 多用户实例升级串行化

- rootfs 基线快照通过宿主机 Docker 原子锁进入设备级 FIFO 队列，同一台 LazyCat 设备只允许一个 Hermes Studio 实例执行高 I/O 快照。
- 队列和活动锁使用无网络、只读、无 capability 的短生命周期占位容器；完成、退出或收到终止信号时立即释放，异常退出后也会自动过期。
- `rm` 与 `cp` 使用 idle I/O 调度和较低 CPU 优先级，降低机械盘繁忙时对系统交互的影响。
- 删除复制期间每 3 秒递归执行 `du` 的进度扫描，避免 Btrfs 元数据被重复遍历。
- rootfs 指纹改为只跟踪实际镜像引用；本次包装脚本更新沿用原镜像并迁移旧指纹，不会再次复制完整 rootfs。
- Docker 协调能力不可用时保持兼容：跳过队列协调，但仍启用低 I/O 优先级。

---

# 2026.08.29.0235（正式发布）

## 基于最新 main 并携带 PR #2758 重新发布

- 上游基线严格冻结为 `EKKOLearnAI/hermes-studio` `main@c96ae3a559334ae01c0feceb5c8f1ef83a773fa8`。
- 携带 Hermes Studio PR #2758 精确 head `eadb416c85daa14d5a2f32ed09e9428518c9ea4e`；该 PR 在当前 main 上解决冲突后的集成 tree 为 `8fb5c49e740f96cd8030b0c06af67bc6171c2445`。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.47-main-c96ae3a5-pr2758-eadb416c-202608290235`。
- 远端镜像 digest：`sha256:934aff3aaa3fc9948632e0b80d75b84108ee5e5072e11acb468e992366d5e646`；回拉后 labels、Node 24.15.0、node-pty、Sharp、`0.0.0.0:8648`、`/livez` 与零重启验收通过。
- 保留 `HERMES_MAX_UPLOAD_SIZE=524288000`，普通附件上传上限继续为 500 MiB。
- 源码 focused tests、harness、production build 与 Sharp runtime 通过；全量 coverage 的候选新增失败为 0，两项偶发 E2E 在候选与 exact main 聚焦 A/B 均通过。
- 本次发布只构建镜像和 LPK；不安装、不部署、不重启现有实例。

---

# 2026.08.29.0019（合并候选）

## 合并 F5 后分类折叠修复并保留 500 MiB 上传配置

- 将 `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 PR #106 已验证的镜像：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.47-pr2754-de600bfc-202608270942`。
- 该镜像严格构建自已合并的 Hermes Studio PR #2754 精确 head `de600bfc3b8361c38fd0cb830683ad5eca914e5c`，修复从“最近”进入会话后按 F5 导致真实分类再次展开的问题。
- 保留 `HERMES_MAX_UPLOAD_SIZE=524288000`，普通附件上传上限继续为 500 MiB。
- 本次仅合并包装 PR；不创建 Release、不安装、不部署、不重启现有实例。

---

# 2026.08.29.0007（正式发布）

## 将附件上传上限提高到 500 MiB

- 在 `hermes-webui` 服务中显式设置 `HERMES_MAX_UPLOAD_SIZE=524288000`，将普通附件上传上限从默认 50 MiB 提高到 500 MiB。
- nginx 包装层继续使用 `client_max_body_size 0`，不会先于 Hermes Studio 拒绝大文件请求。
- 仅调整 LazyCat 包装配置、版本和说明；不修改 Hermes Studio 应用源码，并保留包装 `main` 当前固定的 runtime image。
- 构建和发布新的 LPK；不安装、不部署、不重启现有实例。
- 跟踪：#109。

---

# 2026.08.27.0946（测试候选）

## 修复 F5 后真实分类再次自动展开

- `2026.08.26.1612` 只在页面内存中记录“从最近进入”的会话；按 F5 后标记丢失，真实分类仍会被自动展开。
- 新镜像严格构建自 Hermes Studio PR #2754 精确 head `de600bfc3b8361c38fd0cb830683ad5eca914e5c`：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.47-pr2754-de600bfc-202608270942`。
- 镜像 digest：`sha256:79097893add25d1f5c4f54ddd3cafc6488619f6e1e8b3ab458d26b4ee8b4afe5`；`lazycat-ticket-lease` 与 `hermes-webui` 两处同步引用该镜像。
- “从最近进入”的来源标记现在会在当前浏览器标签页生命周期内保存；点击会话后按 F5，真实分类仍保持折叠且不会覆盖已保存状态。
- 通过真实分类、置顶会话等普通入口选择时会清除该标记，保持原有自动显示行为。
- 本候选仅供用户安装验收；不创建 Tag 或正式 Release，不安装或部署，后续合并仍需用户确认。

---

# 2026.08.26.1612（测试候选）

## 修复从“最近”选择会话时联动展开真实分类

- 测试镜像严格构建自 Hermes Studio PR #2742 精确 head `16538e089b71a34ce71734c1959c00ff734060cb`：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.47-pr2742-16538e08-202608261605`。
- 镜像 digest：`sha256:234dfc38866d0269bd116b46a37b6168f5c79c1aebab362c9394d8d080d69aad`；`lazycat-ticket-lease` 与 `hermes-webui` 两处同步引用该镜像。
- 从“最近”快捷分组选择会话时，不再自动展开其真实分类，也不会覆盖用户保存的折叠状态。
- 直接 URL、刷新及普通分类内导航仍保留自动显示当前会话真实分类的原有行为。
- 本候选仅供用户安装验收；上游 PR 与包装 PR 均不合并，不创建 Tag 或正式 Release，不安装或部署。

---

# 2026.08.25.0859（正式发布）

## Hermes Studio 0.6.47

- 严格基于 `EKKOLearnAI/hermes-studio` 最新 `main` `8a194dc71234fabd4a3581ec4d2891ebe55983c3` 构建，不包含未合并 PR。
- `lazycat-ticket-lease` 与 `hermes-webui` 同步升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.47-main-8a194dc7-202608250859`。
- 镜像 digest：`sha256:bf5be2ce5cb956981e184357c052af5dc716cb0c388c4e8a5443b8502f78c58c`。
- 同步上游 0.6.46–0.6.47：App Chat resume cache、Claude/Codex 多 system message 合并、Social Message push、App Relay 路由、图像生成/编辑模型选择、可配置上传上限，以及 thinking elapsed time 跨页面保持等更新。
- 上游 `main` 已通过 `9844d305` 回滚 #2706 的 GLM-5.3 reasoning effort 改动；本 LPK 忠实跟随最新 `main`，不额外携带此前测试候选补丁。
- 构建与发布仅生成镜像和 LPK；未安装、未部署、未重启现有服务。

---

# 2026.08.23.1651（测试候选）

## 修正 Anthropic Messages 推理强度字段

- 撤回 `2026.08.23.1613`：Axonhub 的 Anthropic Messages inbound parser 不读取顶层 `reasoning_effort`，因此请求虽成功到达，但页面不会显示推理强度。
- 新镜像严格构建自 Hermes Studio PR #2706 精确 head `cc2a8eda`：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.46-pr2706-cc2a8eda-202608231651`。
- 镜像 digest：`sha256:45ffd67f7a45e94f3c875630c6eb8693fbbd24f5ce48954b6b5a2543aa712a12`；`lazycat-ticket-lease` 与 `hermes-webui` 两处同时引用该镜像。
- GLM-5.3 的 Responses → Anthropic Messages 与原生 `/v1/messages`（流式、非流式）最终请求均发送 `output_config.effort: low|high|max`，不再发送会被 Axonhub 忽略的顶层字段。
- 6 项针对性断言完成 RED → GREEN；Studio focused suite 137 项通过，Axonhub 自带 `TestOutputConfig_Inbound` parser 测试通过。
- 本候选仅供用户安装后进行真实 Axonhub wire 验收；不创建 Tag 或正式 Release，不擅自安装、部署或合并。

---

# 2026.08.23.1613（撤回）

## 补齐原生 Responses 与 Anthropic Messages 请求链

- 撤回 `2026.08.23.1528` 的验收资格：该候选已覆盖协议转换 adapter，但尚未覆盖原生 `/v1/responses` 与 `/v1/messages` 透传分支。
- 新镜像严格构建自 Hermes Studio PR #2706 精确 head `19d9c3b0`：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.46-pr2706-19d9c3b0-202608231613`。
- 镜像 digest：`sha256:bce05ef30c2c0d52080d4c4a136f29b4c7bc4b55e66012d5e7f42180a409fbb5`；`lazycat-ticket-lease` 与 `hermes-webui` 两处同时引用该镜像。
- 原生 OpenAI Responses 的流式与非流式请求会在最终出站 body 中映射 `reasoning.effort`；原生 Anthropic Messages 的流式与非流式请求会为 GLM-5.3 映射顶层 `reasoning_effort`。
- 非 GLM 的原生 Anthropic Messages 请求不注入该扩展字段；其他已修复的 Chat Completions、协议转换及 Python Bridge 路径保持不变。
- 本候选仅供用户安装验收；不创建 Tag 或正式 Release，不擅自安装、部署或合并。

---

# 2026.08.23.1528（撤回）

## 补齐 Coding Agent Node 请求链的 GLM-5.3 推理强度映射

- 撤回 `2026.08.23.1456` 的验收资格：Axonhub 实际请求证明 Coding Agent Node adapter 仍原样发送 `none` / `minimal`，导致 GLM-5.3 返回 400。
- 新镜像严格构建自 Hermes Studio PR #2706 精确 head `6f29dfe6`：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.46-pr2706-6f29dfe6-202608231528`。
- 镜像 digest：`sha256:8e9696515f8f599a2f14bc8af52f795c73fb634266964fdb461b5f8ac3514eb2`；`lazycat-ticket-lease` 与 `hermes-webui` 两处必须同时引用该镜像。
- OpenAI Responses 与 Anthropic-to-OpenAI 两条 Coding Agent Node adapter 最终 payload 均执行 GLM-5.3 映射：`none/minimal/low → low`、`medium/high → high`、`xhigh/max → max`；非 GLM 模型保持原值。
- 本候选仅供验收；不创建 Tag 或正式 Release，不安装或部署，合并仍需用户确认。

---

# 2026.08.23.1456（撤回）

## GLM-5.3 推理强度兼容与档位生效修复

- 重新生成独立测试镜像 Tag，并在成品 LPK 中核验 `lazycat-ticket-lease` 与 `hermes-webui` 两处均引用：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.46-pr2706-5c047d4-202608231456`。
- 镜像 digest：`sha256:848cf77f53edd08fb72b4d83c1eb92e56b869507da46b0062f6b42604398c642`，构建内容对应 Hermes Studio PR #2706 精确 head `5c047d4`。
- GLM-5.3 推理强度统一映射为 `low / high / max`，火山及 custom OpenAI-compatible 路径发送顶层 `reasoning_effort`。
- 修复主对话旧 `medium` 覆盖新档位的竞态，并统一 delegated subagent 默认档位。
- `2026.08.23.1412` 不再用于验收；本候选未安装、未合并、未创建 Tag 或正式 Release。

---

# 2026.08.23.1412（撤回：重新生成镜像引用候选）

## GLM-5.3 推理强度兼容与档位生效修复

- 测试镜像构建自 Hermes Studio PR #2706 的精确 head `5c047d4`：`registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.46-pr2706-5c047d4-202608231412`。
- GLM-5.3 推理强度统一映射为服务端允许的 `low / high / max` 三档；`default` 继续表示省略 override。
- 火山及 custom OpenAI-compatible chat-completions 路径会发送顶层 `reasoning_effort`，主对话和 delegated subagent 使用相同映射。
- 修复主对话档位写入期间被旧会话快照覆盖、实际仍发送 `medium` 的竞态；子代理默认档位保存与读取保持一致。
- 本候选仅供验收；Studio PR 和包装 PR 均未合并，未创建 Tag 或正式 Release，未安装或部署。

---

# 2026.08.22.1548（正式发布）

## Hermes Studio 0.6.45

- 运行镜像升级至 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.45-main-ef023b88-202608221548`，构建自 `EKKOLearnAI/hermes-studio` `main` 的 `ef023b88e86f5f5e83bce95ddcf0d0cfe4408f33`。
- 包含已合并的 #2642：浏览器本地持久化的“显示最近会话”开关，关闭时隐藏完整 Recent 分组且不改动会话分类、置顶、归档或数据。
- 包含已合并的 #2644：Group Chat Agent 独立可搜索预设选择/管理弹窗、显式应用/取消、不可用原因、CRUD 与凭据隔离的 snapshot copy。
- 本正式 LPK 不包含任何未合并 PR；未执行安装、部署或现有服务重启。

---

# 2026.08.17.1153（测试候选）

## LazyCat MCP Provider 授权隔离

- Hermes Studio 与 ticket lease sidecar 运行镜像同步升级至 `v0.6.43-pr2584-2205330a-202608162237`。
- ticket capture 现在必须匹配当前多实例部署用户，拒绝其他用户票据，避免“capture 204、Provider 403”的伪成功。
- 单个 Provider 返回 `401/403` 时仅原样返回并记录无凭据状态日志，不再清空共享 ticket lease；其他 Provider 可继续独立完成协议检测。
- 保留租约 TTL 到期后的全局失效语义；未安装、未部署、未合并、未发布。

---

# 2026.08.16.2029

## History GROUP 折叠与键盘分页

- Hermes Studio 运行镜像升级至 `v0.6.43-pr2581-30580ce3-202608162029`，严格构建自已验收的 PR #2581 commit `30580ce3b7d22bd5a0c795008d16754529f60d9a`。
- History 的 `GROUP` 分组支持持久化折叠/展开、键盘操作与当前 Room 自动展开；“加载更多会话”继续仅在 `hasMore=true` 时显示，并可用键盘 Enter 加载下一批。
- 未合并 Studio PR #2581，未安装或部署本 LPK。

---

# 2026.08.16.1608

## 动态接入全部 LazyCat MCP Provider

- 按官方 `lazycat-local-resource.skill` 规范扫描 `/lzcapp/run/resources/mcp-providers/<package-id>/<resource-id>/mcp.yml`，从 `package-id + endpoint` 动态生成每个独立 MCP 的 canonical `http://app.<package-id>.lzcx<endpoint>` allowlist。
- 删除 `wtj`、Browser package、`manager` service 与 `8080` 端口特例；单实例和多实例均由 LazyCat 在 ticket 语义下通过 `.lzcx` 选择正确目标实例。
- WebUI 容器只将实际发现的精确 canonical host 动态映射到 `127.0.0.1:80`；ticket lease sidecar 不共享该 hosts 覆盖，继续访问真实 LazyCat gateway，避免 relay 递归。
- relay 仍仅允许 catalog 中精确 host、默认 HTTP 端口和精确 endpoint，拒绝未知 host、错误 endpoint/port、HTTPS、普通 HTTP 转发与 CONNECT，并双层剥离调用方提供的所有 `X-HC-*`。
- MCP 配置继续由用户手动创建、编辑、禁用和删除；不会自动恢复条目，也不执行 Studio MCP CRUD/reload。

---

# 2026.08.16.1516（测试包）

## 修复 LazyCat 安装校验失败

- `2026.08.16.1409` 在目标测试环境安装时被 LazyCat 拒绝，原因为 `hermes-webui` 同时包含 `setup_script` 与自定义 `entrypoint`，平台报错 `cannot define both init and entrypoint/command`；该版本撤回，不应继续安装。
- 保留原有 rootfs 持久化 `setup_script`，删除冲突的 WebUI `entrypoint`。
- 使用 Node 原生 `NODE_OPTIONS=--import=/lzcapp/pkg/content/lazycat-original-url-proxy.mjs` 在原启动进程内加载 scoped loopback relay；原始主机映射并入现有 `setup_script`。relay 仅在 Hermes WebUI 主 Entrypoint 或直接测试时启动，无关 Node 子进程不会重复绑定端口。
- 新增安装结构回归：任何包含 `setup_script` 的服务禁止同时定义 `entrypoint` 或 `command`；完整 Node 测试4/4、Python测试33/33及目标镜像原Entrypoint运行验收通过。

---

# 2026.08.16.1409（撤回：安装失败）

## 原始独立 MCP URL 的透明 Ticket 注入

### 行为边界
- Hermes Studio 不再自动添加、更新、删除或恢复任何 MCP 条目，也不自动调用 MCP reload；所有 MCP 由用户手动配置和管理。
- 本测试包只透明接管已经从目标 LazyCat 实机 manifest 核验的浏览器 MCP 原始多实例 URL：`http://<user>.manager.cloud.lazycat.app.lazycat-agent-browser-skill.lzcapp:8080/mcp`。该 MCP 在 Studio 中仍是独立 Server，不聚合工具或会话。
- Hermes WebUI 容器仅将已核验的浏览器 MCP 原始主机名映射到 `127.0.0.1`，并在原始端口 `8080` 启动专用 loopback relay；不设置全局 `HTTP_PROXY`，不影响 Provider、OAuth 或其他集成流量。relay 必须同时精确匹配单标签用户前缀、Catalog service host suffix、port 和 endpoint，才转换到对应 `app.<package-id>.lzcx<endpoint>`，并通过私有 UDS relay 自动附加当前用户内存 Ticket。
- 未知 Provider、错误 service、port 或 endpoint 全部失败关闭；代理拒绝普通 HTTP 与所有 CONNECT，不具备通用转发或 SSRF 能力。其他 MCP 在没有可信 service/port 元数据前不进入透明接管 allowlist。
- 两层 relay 均剥离调用方提供的全部 `X-HC-*` 身份头，仅由最内层 lease 注入当前内存 Ticket。
- Ticket 继续仅存在当前多实例 sidecar 内存，页面仅执行捕获与五分钟续租；不写入配置、磁盘、Catalog、日志或响应。

### 已执行门禁
- TDD RED→GREEN 覆盖原始多实例URL映射、direct origin-form 请求、严格单标签用户前缀、未知Provider、错误service/port/endpoint拒绝、普通HTTP与CONNECT拒绝、双层 `X-HC-*` 剥离和loopback绑定。
- Node bootstrap测试4/4通过；Python包装层、安全、TOCTOU及透明代理测试31/31通过。
- Preview Nginx、runtime lease、静态安全契约、Node/Shell语法与 `git diff --check` 通过；未修改Hermes Studio运行镜像。
- `lzc-cli project lint` 退出0，保留6条既有策略警告。
- 安装后的真实浏览器原始URL MCP initialize/tools/list仍需在用户安装本测试包后验证。

---

# 2026.08.16.1326（测试包）

## Hermes Studio MCP 自动注册诊断日志

### 修复与可观测性
- 沿用 Hermes Studio 正式 MCP 管理接口认证修复，不直接修改 `config.yaml`。
- 统一受管项所有权判断与生成器的 package ID 字符集，正确识别包含下划线的合法投影，避免旧注册项无法更新或清理。
- 浏览器控制台以固定前缀 `[lazycat-mcp]` 输出分阶段日志：bootstrap加载、认证等待/重试、ticket capture、Provider Catalog、Studio MCP列表、add/update/remove、reload和最终完成。
- 日志仅包含阶段名、计数、HTTP状态、错误类别、重试次数与延迟；不打印Studio token、LazyCat ticket、用户ID、服务URL、Provider完整配置或响应正文。
- ticket续租单独记录成功状态或受限错误类别，便于区分初始化完成后续租失败。

### 已执行门禁
- Node bootstrap单元测试6/6通过，覆盖固定阶段、计数、凭据/配置不泄漏、Studio认证、用户配置保护与下划线package ID回归。
- Python包装层、安全与TOCTOU回归18/18通过。
- LazyCat MCP、preview Nginx与runtime验收通过；`git diff --check`及Node语法检查通过。

---

# 2026.08.16.1313（测试包）

## Hermes Studio MCP 自动注册认证修复

### 版本信息
- **Hermes Studio 运行镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.42-pr2572-pr2573-be14355f-20260816015154`（未修改 Studio 源码或镜像）
- **范围**: 仅 `lazycat-hermes-studio` 包装层

### 修复内容
- 修复 `2026.08.16.1231` 实装后 bootstrap 调用 Hermes Studio MCP 管理 API 未携带 Bearer 认证、导致受管 MCP 数量为 0 的缺陷。
- 自动注册仍使用 Hermes Studio 正式控制面：`/api/hermes/mcp/servers` 与 `/api/hermes/mcp/reload`，由 Studio Agent Bridge 完成添加、删除和重载；不直接修改 `config.yaml`。
- 复用 Studio 当前页面已存在的 `hermes_api_key` 与 `hermes_active_profile_name`，仅对 Studio MCP API附加 `Authorization` 和 `X-Hermes-Profile`；认证信息不转发到票据捕获或Provider Catalog接口。
- 页面认证尚未就绪时最多重试约10秒，不发送未认证的Studio MCP管理请求。
- MCP配置仍只保存固定、无票据的 `http://nginx/lazycat-mcp/...` URL；LazyCat用户票据仅保存在当前多实例sidecar内存租约。

### 已执行门禁
- Node bootstrap 单元测试4/4通过，覆盖Studio认证、Profile Header、凭据不外泄与同名用户配置保护。
- Python包装层、安全与TOCTOU回归18/18通过。
- LazyCat MCP、preview Nginx与真实流式代理运行验收通过。

---

# 2026.08.16.1231（测试包）

## LazyCat MCP 自动发现与短期票据租约

### 版本信息
- **Hermes Studio 运行镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.42-pr2572-pr2573-be14355f-20260816015154`（未修改 Studio 源码或镜像）
- **包装基线**: `2e66584bb9424fb47a42132a0137f8481f46bfcd`
- **范围**: 仅 `lazycat-hermes-studio` 包装层

### 测试目标
- 用户正常打开 Hermes Studio 后，由 LazyCat ingress 在同源 capture 请求上提供 `X-HC-USER-TICKET`；包装层仅在当前多实例容器组内存中保存 15 分钟短期租约。
- 自动读取导入的 `mcp-providers` 投影，为 Hermes Profile 添加无凭据、使用保留名称与固定内部 URL 的 MCP 条目；仅对名称和 URL 均严格匹配的条目执行更新或孤儿清理，不覆盖用户配置。
- Nginx 与租约 sidecar 仅通过当前实例私有 Unix socket 通信；socket 使用目标 Nginx worker 组 `root:101` 与 `0660` 权限，运行目录为 `0750`；后台 MCP 请求只允许生成 Catalog 中的精确 `.lzcx` 目标；无租约、租约过期、用户不一致或上游认证失败时失败关闭。
- 用户票据不写入配置、磁盘、数据库、Catalog、Nginx生成文件、日志或响应。

### 已执行门禁
- Node bootstrap 单元测试 3/3 通过。
- Python包装层、安全与TOCTOU回归 18/18 通过。
- 既有 LazyCat MCP 和 preview Nginx集成契约通过。
- 真实流式代理运行验收通过；现有 Studio镜像可用覆盖 entrypoint启动租约服务并返回健康状态。

---

# 2026.08.08.0132

## 正式发布：全局审批提示音

### 版本信息
- **Hermes Studio**: v0.6.39 + upstream PR #2406
- **源码 HEAD**: `f5535a41dfdefa4f7e6bc3e6b701454a4f49c05d`
- **源码 Tree**: `8b5fedc10324a16d28273ff5547fda1ef361095a`
- **Patch SHA-256**: `35d2b274b850e9007c4b8c819272f54b8a0d10201ac8eb5ffbc867445c006ded`
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.39-pr2406-f5535a41-202608080111`
- **镜像摘要**: `sha256:ed9279ffd97a7d08196ff4e294e8d2a1319220c57c7925add1455d8fdc2088ff`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.08.0132.lpk`

### 发布说明
- 新增与完成提示音独立控制的审批提示音设置。
- Direct Chat、Group Chat 与 Workflow 的新审批请求在相关 Profile 的已连接浏览器中播放一次提示音。
- 当前页面仅抑制重复的全局通知 UI，不抑制提示音；恢复、重复、重渲染、重新进入或已解决请求不重复播放。
- 发送动作会在任一提示音启用时预热共享 Web Audio context，以满足浏览器自动播放策略；两项提示音均关闭时不预热。
- 保留包装仓库当前 LazyCat 预览入口、持久化、多实例隔离、权限及健康检查契约。
- replacement 测试 LPK `2026.08.08.0111` 已完成安装验收；本正式版本从最新包装 `main` 通过 PR 合并后重建。

---

# 2026.08.07.1813（测试包）

## 收敛版本预览为唯一端口前缀入口

### 版本信息
- **Hermes Studio**: v0.6.39（沿用已验证的正式运行镜像）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.39-main-202608062012`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.07.1813-test.lpk`

### 版本说明
- 懒猫浏览器实测确认 `https://8651-hermesstudio.<设备域名>/` 能正常加载预览，而同 Origin 的 `/preview/` 因 Vite HTML 使用根绝对 `@vite/client` 与 `src/main.ts` 路径，资源落到正式 `8648` 并返回 HTML，页面会永久停在加载状态。
- 删除不可用的 `/preview/` nginx 路由，只保留端口前缀这一套完整入口；不使用 `sub_filter` 或全局劫持 Vite 根路径。
- 保留 `8651` 的 `Host: localhost:8651`、Docker DNS 上游、其他动态端口及 WebSocket/HMR 行为。

### 变更文件
- `content/nginx.conf`：删除不可用的 `/preview/` 路由
- `tests/check-preview-nginx.py`：禁止 `/preview/` 路由回归
- `package.yml`：测试包版本号 → 2026.08.07.1813
- `CHANGELOG.md`：记录真实浏览器验收结论

---

# 2026.08.07.1749（测试包）

## 修复版本预览 Host 白名单目标

### 版本信息
- **Hermes Studio**: v0.6.39（沿用已验证的正式运行镜像）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.39-main-202608062012`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.07.1749-test.lpk`

### 版本说明
- 根据已安装 `2026.08.07.1726` 测试包的懒猫浏览器实测，将 Vite `8651` 请求的上游 Host 从仍被拒绝的 `hermes-webui:8651` 收敛为 Vite 默认信任的 `localhost:8651`。
- `proxy_pass` 网络目标仍为 `hermes-webui:8651`，真实外部地址继续保留在 `X-Forwarded-Host`；正式 `8648` 和其他动态端口行为不变。
- 保留 `/preview/` 的 Vite HMR WebSocket 转发。

### 变更文件
- `content/nginx.conf`：将预览 Host 改写目标改为 `localhost:8651`
- `tests/check-preview-nginx.py`：锁定 localhost Host 契约
- `package.yml`：测试包版本号 → 2026.08.07.1749
- `CHANGELOG.md`：记录测试包范围

---

# 2026.08.07.1726（测试包）

## 修复版本预览的 LazyCat 外部访问

### 版本信息
- **Hermes Studio**: v0.6.39（沿用已验证的正式运行镜像）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.39-main-202608062012`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.07.1726.lpk`

### 版本说明
- 仅在 LazyCat nginx 包装层将 `8651` 预览流量的上游 `Host` 改写为内部服务地址，避免 Vite `allowedHosts` 拒绝端口前缀域名。
- 保留真实外部地址于 `X-Forwarded-Host`；正式 `8648` 和其他动态端口继续沿用原 Host。
- 为 `/preview/` 路径补齐 Vite HMR WebSocket 转发。

### 变更文件
- `content/nginx.conf`：预览 Host 改写与 HMR 转发
- `package.yml`：测试包版本号 → 2026.08.07.1726
- `CHANGELOG.md`：记录测试包范围

---

# 2026.08.06.2012

## 正式发布：同步 EKKOLearnAI/hermes-studio main

### 版本信息
- **Hermes Studio**: v0.6.39（基于冻结上游 `main` `405cde9f6090e69104d0b365d9fef60d571ef9b6`）
- **源码树**: `7accd0874f1d71d8c68d8e8d3dd06142f4a16a05`
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.39-main-202608062012`
- **镜像摘要**: `sha256:2137ab4a96c74701ff27dbe0b62abe5e27c4221b8f58918e324c1ee5d3c71198`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.06.2012.lpk`

### 说明
- 严格使用执行时冻结的 `EKKOLearnAI/hermes-studio:main`。
- 不包含 Draft PR #2391 或其他未合并改动。
- 保持现有 LazyCat 多实例隔离、持久化和健康检查配置不变。

---

## v2026.08.05.1531（测试包）

### 版本信息
- **Hermes Studio**: v0.6.38（沿用正式运行镜像）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.38-main-202608042316`
- **镜像摘要**: `sha256:1776fec94204ca85bf7177b785ab8232bc94624b328e10226df1447812957865`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.05.1531.lpk`

### 版本说明
- nginx Docker DNS resolver 增加 `ipv6=off`，避免解析到仅分配但未监听的 Hermes Web UI IPv6 upstream。
- 仅包含上述 resolver 调整；Runtime 镜像、healthcheck、应用权限、挂载、持久化及多实例配置均保持不变。

### 变更文件
- package.yml：测试包版本号 → 2026.08.05.1531
- content/nginx.conf：`resolver 127.0.0.11 valid=30s ipv6=off;`
- CHANGELOG.md：记录测试包范围

---

## v2026.08.05.1033（测试包）

### 版本信息
- **Hermes Studio**: v0.6.38（沿用正式运行镜像）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.38-main-202608042316`
- **镜像摘要**: `sha256:1776fec94204ca85bf7177b785ab8232bc94624b328e10226df1447812957865`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.05.1033.lpk`

### 版本说明
- 包装层 healthcheck 改用显式 loopback 地址与 `/health` 路径。
- 容器 healthcheck 调整为 `interval: 15s`、`timeout: 10s`、`retries: 5`，在覆盖当前约 2.1–2.9 秒实测延迟的同时保留故障感知能力。
- 平台级 healthcheck timeout 同步调整为 `10s`。
- Runtime 镜像和应用权限、挂载、持久化及多实例配置均保持不变。
- 本测试包仅用于验证包装层止血效果，不代表已修复 Hermes Studio 上游性能热点。

### 变更文件
- package.yml：测试包版本号 → 2026.08.05.1033
- lzc-manifest.yml：调整平台级与容器级 healthcheck 容错参数
- CHANGELOG.md：记录测试包范围和验证边界

---

## v2026.08.04.2316

### 版本信息
- **Hermes Studio**: v0.6.38（基于冻结上游 `main` `5092cb2b2a143d3bc49c32be6b429df4b77faf57`）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.38-main-202608042316`
- **镜像摘要**: `sha256:1776fec94204ca85bf7177b785ab8232bc94624b328e10226df1447812957865`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.08.04.2316.lpk`

### 版本说明
- 包含群聊运行卡片隐藏 Agent 描述信息的改进（#2352）。
- 包含 Runtime 激活失败提示及 Web UI 切换收敛（#2353）。
- Coding Agent prompt 改为通过 stdin 传递（#2354）。
- 移除 Group Chat 对 Codex、Claude Code、Ekko 的固定 120 秒整轮 deadline，由各 Coding Agent runtime 负责运行时控制；显式 Stop/Room interrupt 仍保留（#2357）。
- 保留包装主线已更新的 `HERMES_WRITE_SAFE_ROOT=/tmp:/opt/data:/home/agent/.hermes/workspace/`。

### 变更文件
- package.yml：版本号 → 2026.08.04.2316
- lzc-manifest.yml：Hermes Studio 运行镜像 → `v0.6.38-main-202608042316`

---

## v2026.07.20.0050

### 版本信息
- **Hermes Studio**: v0.6.31（沿用已验证的正式运行镜像）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.31-carry1-202607191930`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.07.20.0050.lpk`

### 版本说明
- 为 Hermes 文件写入安全策略显式配置 `/opt/data` 与 `/home/agent/.hermes/workspace/` 两个允许根目录。
- 两个根目录通过 Linux 路径分隔符 `:` 写入 `HERMES_WRITE_SAFE_ROOT`。

### 变更文件
- package.yml：测试包版本号 → 2026.07.20.0050
- lzc-manifest.yml：新增 `HERMES_WRITE_SAFE_ROOT=/opt/data:/home/agent/.hermes/workspace/`

---

## v2026.07.19.1930

### 版本信息
- **Hermes Studio**: v0.6.31（冻结上游发布基线并叠加 1 个已验证 Carry）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.31-carry1-202607191930`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.07.19.1930.lpk`

### 版本说明
- 本次组合镜像包含已通过质量门的 workflow bridge readiness 修复。
- 运行镜像使用本次唯一 tag，并已回读 linux/amd64 manifest 与 config digest。

### 变更文件
- package.yml：版本号 → 2026.07.19.1930
- lzc-manifest.yml：镜像 → `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.31-carry1-202607191930`

---

## v2026.07.19.0958

### 版本信息
- **Hermes Studio**: v0.6.31（冻结集成源码）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.31-carry1-202607190958`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.07.19.0958.lpk`

### 版本说明
- 基于冻结集成源码构建，包含 workflow bridge handoff readiness 修复。
- 已完成 TypeScript 检查、相关 Vitest 测试与生产构建；运行镜像为本次唯一 linux/amd64 tag，并已回读 manifest。

### 变更文件
- package.yml：版本号 → 2026.07.19.0958
- lzc-manifest.yml：镜像 → `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.31-carry1-202607190958`

---

## v2026.07.19.0311

### 版本信息
- **Hermes Studio**: v0.6.30（冻结上游 main 构建）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.30-carry0-202607190311`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.07.19.0311.lpk`

### 版本说明
- 本次无 Carry；基于冻结源码完成隔离质量门、镜像构建与 LPK 验证。
- 运行镜像使用本次唯一 tag，并已回读 linux/amd64 manifest 与 config digest。

### 变更文件
- package.yml：版本号 → 2026.07.19.0311
- lzc-manifest.yml：镜像 → `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.30-carry0-202607190311`

---

## v2026.07.18.0355

### 版本信息
- **Hermes Studio**: v0.6.30（构建基线按冻结输入与 Carry 契约确定）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.30-carry1-202607180355`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.07.18.0355.lpk`

### 版本说明
- 发布输入通过 REST/GraphQL 双投影冻结；源码组合、隔离 Node 24 质量门、镜像与 LPK 均按不可变证据回读。
- 本次 Carry：
  - `wtj-0527/hermes-studio#13` @ `9a3227523a6c5bf13559c5895a0db6b9dab5f68e`

### 变更文件
- package.yml：版本号 → 2026.07.18.0355
- lzc-manifest.yml：镜像 → `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.30-carry1-202607180355`

---

## v2026.07.16.1946

### 版本信息
- **Hermes Studio**: v0.6.30（基于上游正式发布）
- **镜像**: `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.30-carry3-202607161946`
- **LPK 包**: `community.lazycat.app.hermes-studio-v2026.07.16.1946.lpk`

### 版本说明
- 基于上游 v0.6.30，叠加冻结的开放 carry PR：
  - PR #1924
  - PR #2011
  - PR #2082
- 已在隔离 Node 24 环境完成依赖安装、carry 声明测试、harness、全量覆盖率与生产构建；LPK 内嵌镜像引用为本次唯一 tag。

### 变更文件
- package.yml：版本号 → 2026.07.16.1946
- lzc-manifest.yml：镜像 tag → `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.30-carry3-202607161946`

---

## v2026.07.11.0823

### 版本信息
- **Hermes Studio**: v0.6.28（基于上游 EKKOLearnAI/hermes-studio v0.6.28）
- **镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.28-carry3-202607110823
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.11.0823.lpk

### 版本说明
- 基于上游官方 v0.6.28 源码构建，叠加我们 fork 中仍需携带的 3 个未合并 PR 修复后，重新组合构建并推送至阿里云容器镜像服务唯一组合 tag；经 `docker manifest inspect` 回读验证，镜像 config digest 为 `sha256:1aaa9d47ee4dfac3e0247bb6e7ab16ab254b46c49083b92ac816b23281eef2c8`，等效证明 3 个未合并修复真实落地（完整 TypeScript/Vite 构建通过，修复代码全部编译进镜像）。
- 本次 carry 集合与上一版一致，共 3 个未合并 PR 的真实修复文件（已剔除各分支自带的污染提交）：
  - PR #2023：workflow 节点 toolset/capability 策略强制收敛（enforce exact node capability policies），避免节点能力面被回宽
  - PR #2011：抑制 workspace diff 中的零行变更（zero-line diffs），避免 +0/-0 噪音卡片
  - PR #1924：文件面板跟随 session workspace（规范化 session workspace 文件路径，非侵入式方案）
- 相对上一版 v2026.07.10.2357：PR #2023 在当前发布时刻新增 1 个收敛提交（preserve policy during final context refresh），故采用全新唯一组合 tag `v0.6.28-carry3-202607110823`（时间取自本次实际发布时间 2026.07.11.0823）。

### 变更文件
- package.yml：版本号 → 2026.07.11.0823
- lzc-manifest.yml：镜像 tag → wtjking/hermes-web-ui:v0.6.28-carry3-202607110823

---

## v2026.07.10.2357

### 版本信息
- **Hermes Studio**: v0.6.28（基于上游 EKKOLearnAI/hermes-studio v0.6.28）
- **镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.28-carry3-202607102357
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.10.2357.lpk

### 版本说明
- 基于上游官方 v0.6.28 源码构建，叠加我们 fork 中仍需携带的 3 个未合并 PR 修复后，重新组合构建并推送至阿里云 ACR 唯一组合 tag；经 manifest 回读验证，镜像 config digest 为 sha256:c368e1c849690c99637f3cc25f868919bf6e24549479f55bdb340a6acafc458f，等效证明 3 个未合并修复真实落地（完整构建通过，修复代码全部编译进镜像）。
- 本次 carry 集合由上一版 2 个扩展为 3 个（新增 #2023）；仅叠加未合并 PR 的真实修复文件、剔除污染提交：
  - PR #2023：workflow 节点 toolset/capability 策略强制收敛（enforce exact node capability policies），避免节点能力面被回宽
  - PR #2011：抑制 workspace diff 中的零行变更（zero-line diffs），避免 +0/-0 噪音卡片
  - PR #1924：文件面板跟随 session workspace（规范化 session workspace 文件路径，非侵入式方案）
- 移除说明：#2003（隐藏 SQLite sidecar）、#1918（定时任务 model 选择）、#1903（导出 coding agent session）已并入上游 v0.6.28，故从 carry 集合移除。

> 注：按唯一组合 tag 规则，未合并 carry PR 非空时不得使用官方 v0.6.28、不得复用/覆盖旧组合 tag，故本次采用全新唯一组合 tag v0.6.28-carry3-202607102357（时间取自本次实际发布时间 2026.07.10.2357）。

### 变更文件
- package.yml：版本号 → 2026.07.10.2357
- lzc-manifest.yml：镜像 tag → wtjking/hermes-web-ui:v0.6.28-carry3-202607102357

---

## v2026.07.10.1343

### 版本信息
- **Hermes Studio**: v0.6.28（基于上游 EKKOLearnAI/hermes-studio v0.6.28）
- **Docker 镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.28-carry2-202607101256
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.10.1343.lpk

### 版本说明
- 基于上游官方 v0.6.28 源码构建，叠加我们 fork 中仍需携带的 2 个未合并 PR 修复后，重新组合构建并推送至阿里云 ACR 唯一组合 tag；经 `docker manifest inspect` 回读验证，镜像 config digest 为 `sha256:a3bc61a2e451a2cc826464f1347793194563f3238ecfaf5b524f9e685d7efa31`，等效证明 2 个未合并修复真实落地（完整 TypeScript/Vite 构建通过，修复代码全部编译进镜像）。
- 本次仅叠加 2 个仍未合并的 carry 修复（已从上游分支 cherry-pick 真实修复文件、剔除污染提交——#2011 分支自带的 ESP32 firmware.bin/main.cpp 与 MCU speech segmenter 改动、#1924 分支自带的版本号回退与 jobs.ts/model&provider 删除均未带入）：
  - PR #2011：抑制 workspace diff 中的零行变更（zero-line diffs），避免 +0/-0 噪音卡片
  - PR #1924：文件面板跟随 session workspace（规范化 session workspace 文件路径，非侵入式方案）
- 移除说明：#2003（隐藏 SQLite sidecar）、#1918（定时任务 model 选择）、#1903（导出 coding agent session）已并入上游 v0.6.28，故从 carry 集合移除，计数由上一版 4 降为 2。

> 注：按唯一组合 tag 规则，未合并 carry PR 非空时不得使用官方 `v0.6.28`、不得复用/覆盖旧组合 tag，故本次采用全新唯一组合 tag `v0.6.28-carry2-202607101256`（时间取自本次实际发布时间 2026.07.10.1343）。

### 变更文件
- package.yml：版本号 → 2026.07.10.1343
- lzc-manifest.yml：镜像 tag → wtjking/hermes-web-ui:v0.6.28-carry2-202607101256
- Dockerfile：基于官方上游 EKKOLearnAI/hermes-studio v0.6.28 源码（对应上游 Web UI 镜像 ekkoye8888/hermes-web-ui:v0.6.28）+ 仅叠加 2 个未合并 PR 的真实修复组合构建；构建基础镜像为 nousresearch/hermes-agent:latest（仅作为运行底座，并非 Web UI 镜像 tag 证据）

---

## v2026.07.09.1152

### 版本信息
- **Hermes Studio**: v0.6.27（基于上游 EKKOLearnAI/hermes-studio v0.6.27）
- **Docker 镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.27-carry4-202607091149
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.09.1152.lpk

### 版本说明
- 基于上游官方 v0.6.27 源码构建，叠加我们 fork 中仍需携带的 4 个未合并 PR 修复后，重新组合构建并推送至阿里云 ACR 唯一组合 tag；经 `docker manifest inspect` 回读验证，镜像 config digest 为 `sha256:d5cf1a93cbe25701290d0c4f785e55850033dfc691ef62df862bc841ecacabf4`，等效证明 4 个未合并修复真实落地（完整 TypeScript/Vite 构建通过，修复代码全部编译进镜像）。
- 包含仍需携带的兼容性修复/补丁（4 个上游未合并 PR，已叠加进源码并经代码标记验证）：
  - PR #2003：隐藏 workspace diff 中的 SQLite sidecar 文件
  - PR #1924：文件面板跟随 session workspace（非侵入式方案）
  - PR #1918：定时任务支持选择 model
  - PR #1903：导出已完成的 coding agent session
- 注：#1995（workflow coding agent abort 路由）与 #1983（scoped coding agent 继承外部 MCP）已并入上游 v0.6.27，故从 carry 集合移除，计数由 5 降为 4。

> 注：按唯一组合 tag 规则，未合并 carry PR 非空时不得使用官方 `v0.6.27`、不得复用/覆盖旧组合 tag，故本次采用全新唯一组合 tag `v0.6.27-carry4-202607091149`（时间取自本次实际发布时间 2026.07.09.1152）。

### 变更文件
- package.yml：版本号 → 2026.07.09.1152
- lzc-manifest.yml：镜像 tag → wtjking/hermes-web-ui:v0.6.27-carry4-202607091149
- Dockerfile：基于官方上游 EKKOLearnAI/hermes-studio v0.6.27 源码（对应上游 Web UI 镜像 ekkoye8888/hermes-web-ui:v0.6.27）+ 叠加 4 个未合并 PR 组合构建；构建基础镜像为 nousresearch/hermes-agent:latest（仅作为运行底座，并非 Web UI 镜像 tag 证据）

---

## v2026.07.08.2246

### 版本信息
- **Hermes Studio**: v0.6.27（基于上游 EKKOLearnAI/hermes-studio v0.6.27）
- **Docker 镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.27-carry5-202607082246
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.08.2246.lpk

### 版本说明
- 基于上游官方 v0.6.27 源码构建，叠加我们 fork 中仍需携带的 5 个未合并 PR 修复后，重新组合构建并推送至阿里云 ACR 唯一组合 tag；经 `docker manifest inspect` 回读验证，镜像 config digest 与上一步已验证组合镜像一致（`sha256:2529c41aa89c…`），等效证明 5 个未合并修复真实落地。
- 包含仍需携带的兼容性修复/补丁（5 个上游未合并 PR，已叠加进源码并经代码标记验证）：
  - PR #1995：workflow coding agent 中止（abort）正确路由
  - PR #1983：scoped coding agent 继承外部 MCP
  - PR #1924：文件面板跟随 session workspace（非侵入式方案）
  - PR #1918：定时任务支持选择 model
  - PR #1903：导出已完成的 coding agent session

> 注：本版本替换今日旧时间戳版本 v2026.07.08.0958。按唯一组合 tag 规则，未合并 carry PR 非空时不得使用官方 `v0.6.27`、不得复用/覆盖旧组合 tag `v0.6.27-carry5-202607082021`，故本次采用全新唯一组合 tag `v0.6.27-carry5-202607082246`（时间取自本次实际发布时间）。

### 变更文件
- package.yml：版本号 → 2026.07.08.2246
- lzc-manifest.yml：镜像 tag → wtjking/hermes-web-ui:v0.6.27-carry5-202607082246
- Dockerfile：基于官方上游 EKKOLearnAI/hermes-studio v0.6.27 源码（对应上游 Web UI 镜像 ekkoye8888/hermes-web-ui:v0.6.27）+ 叠加 5 个未合并 PR 组合构建；构建基础镜像为 nousresearch/hermes-agent:latest（仅作为运行底座，并非 Web UI 镜像 tag 证据）

---

## v2026.07.08.0958

### 版本信息
- **Hermes Studio**: v0.6.27（基于上游 EKKOLearnAI/hermes-studio v0.6.27）
- **Docker 镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.27-carry5-202607082021
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.08.0958.lpk

### 版本说明
- 基于上游官方 v0.6.27 源码构建
- 包含仍需携带的兼容性修复/补丁（5 个未合并 PR，已叠加进源码并经代码标记验证）：
  - PR #1995：workflow coding agent 中止（abort）正确路由
  - PR #1983：scoped coding agent 继承外部 MCP
  - PR #1924：文件面板跟随 session workspace（非侵入式方案）
  - PR #1918：定时任务支持选择 model
  - PR #1903：导出已完成的 coding agent session

> 注：此前已发布测试镜像 v0.6.27 仅叠加其中 4 个 PR（缺 #1995）；本次改用唯一组合 tag `v0.6.27-carry5-202607082021`，不再覆盖官方 `v0.6.27`，并纳入全部 5 个未合并修复。

### 变更文件
- package.yml：版本号 → 2026.07.08.0958
- lzc-manifest.yml：镜像 tag → wtjking/hermes-web-ui:v0.6.27-carry5-202607082021
- Dockerfile：基于官方上游 EKKOLearnAI/hermes-studio v0.6.27 源码（对应上游 Web UI 镜像 ekkoye8888/hermes-web-ui:v0.6.27）+ 叠加 5 个未合并 PR 组合构建；构建基础镜像为 nousresearch/hermes-agent:latest（仅作为运行底座，并非 Web UI 镜像 tag 证据）

---

## v2026.07.07

- **多实例隔离**：rootfs cache 从 compose_override 全局挂载改为 binds per-instance appvar（/lzcapp/var/cache），消除多实例共享 cache 冲突
- 清理 compose_override 中冗余的 rootfs 缓存挂载

## v2026.07.06

### 版本信息
- **Hermes Studio**: v0.6.26（基于上游 EKKOLearnAI/hermes-studio v0.6.26）
- **Hermes CLI**: v0.18.0 (2026.7.1)，支持 journey 命令
- **Docker 镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:2026.07.06
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.06.lpk

### 上游合并
- 🔄 基于上游 v0.6.26 官方发布版
- 🆕 新增 Ekko Agent runtime（本地 agent 运行时）
- 🆕 新增 group chat baseline/approval/streaming 测试
- 🛠️ ChatInput 高度设置、Codex 上下文稳定性改进

### LPK 增强
- 🚀 启动优化：指纹改为 package.yml+manifest.yml，正常重启跳过 cp（~30秒 → 瞬间）
- 🔧 rootfs 缓存绑定到高速 NVMe 缓存盘，首次安装快照时间从 50+ 分钟降到 ~30 秒
- 🔧 setup_script `set -e` 安全修复：`for` 循环补 `done`，`&&` 链改为 `if/fi`
- 🔗 setup_script 自动维护 `/etc/hosts` 和 SSH config 软链接
- 📊 `cp -a /usr` 进度条显示（百分比 + 进度条 + 已拷贝/总量）
- 🌐 环境变量 LANG=C.UTF-8（移除无效 localedef）
- 🔑 多密钥 SSH 免密体系（不同服务使用独立 ED25519 密钥）

### 保留修复
- 🧩 包含上游未合并 PR：
  - PR #1903：coding agent session 导出
  - PR #1918：定时任务 model 选择修复
  - PR #1924：文件面板 session workspace 支持

### 变更文件
- Fork: KingBoyAndGirl/hermes-studio main（merge upstream v0.6.26）
- Dockerfile：BASE_IMAGE=nousresearch/hermes-agent:latest
- lzc-build.yml：compose_override volumes 绑定 NVMe 缓存
- setup_script：进度条、locale、hosts/SSH 自动化
- lzc-manifest.yml：binds 合规路径 + 镜像 tag → wtjking/hermes-web-ui:2026.07.06
- package.yml：版本号 → 2026.07.06

## v2026.07.05

### 版本信息
- **Hermes Studio**: v0.6.25（基于上游 EKKOLearnAI/hermes-studio v0.6.25）
- **Hermes CLI**: v0.18.0 (2026.7.1)，支持 journey 命令
- **Docker 镜像**: registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:2026.07.05
- **LPK 包**: community.lazycat.app.hermes-studio-v2026.07.05.lpk

### 核心修复
- 🔼 **Hermes CLI 升级**：基础镜像 nousresearch/hermes-agent:latest 自动解析至 v0.18.0，新增 journey 子命令支持，修复学习轨迹 API 500 错误
- 🧩 **包含上游未合并 PR**：
  - PR #1903：coding agent session 导出
  - PR #1918：定时任务 model 选择修复  
  - PR #1924：文件面板 session workspace 支持

### 变更文件
- Dockerfile：BASE_IMAGE 重新拉取（Hermes v0.17.0 → v0.18.0）
- lzc-manifest.yml：binds 合规路径 + 镜像 tag → wtjking/hermes-web-ui:2026.07.05
- package.yml：版本号 → 2026.07.05

### 构建信息
- 源码：KingBoyAndGirl/hermes-studio main 分支（HEAD: 21ec9e87）
- 构建时间：2026-07-05 12:42 UTC

## v2026.07.04

### 变更
- 测试包：Hermes Web UI 镜像切到 `v0.6.25-pr1903-1918-1921-20260704`
- 测试镜像 = 官方 `v0.6.25` base + PR #1903 / #1918 / #1921 源码组合构建的头部分
- PR #1918 新增：定时任务编辑时 provider/model 持久化修复 + 卡片显示 provider/与中文模型标签
- 构建时间：2026-07-04 03:12:19
- 仅用于安装验证，不代表上游正式发布版本

---

## v2026.07.04

### 变更
- 测试包：Hermes Web UI 镜像切到 `v0.6.25-pr1903-1918-1921-20260703`
- 该测试镜像包含上游未合并 PR #1903 / #1918 / #1921 的组合构建
- 仅用于安装验证，不代表上游正式发布版本

---

## v2026.07.03

### 变更
- Hermes Web UI 镜像升级到官方 `v0.6.25`
- LazyCat 入口镜像改为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.25`
- 同步 `package.yml` 包版本到 `2026.07.03`
- 显式设置 `WORKSPACE_BASE=/home/agent`，让工作区目录选择器可在安全边界内选择 `.hermes`、`.config`、`.codex` 等目录

---

## v2026.07.01

### 变更
- Hermes Web UI 镜像升级到官方 `v0.6.23`
- LazyCat 入口镜像改为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.23`
- 同步 `package.yml` 包版本到 `2026.07.01`

---

## v2026.06.29

### 变更
- Hermes Web UI 镜像升级到官方 `v0.6.22`
- LazyCat 入口镜像改为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.22`
- 同步 `package.yml` 包版本到 `2026.06.29`

---

## v2026.06.25

### 变更
- Hermes Web UI 镜像升级到官方 `v0.6.21`
- LazyCat 入口镜像改为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.21`

---

## v2026.06.24

### 变更
- 在 `setup_script` 中补写 `/home/agent/.profile` 与 `/home/agent/.bash_profile` 的 PATH 导出
- 让登录 shell 快照稳定包含 `/home/agent/.local/bin`，避免 `lzc-cli` 等用户级 CLI 在部分终端上下文中丢失

---

## v2026.06.23

### 变更
- Hermes Web UI 镜像升级到官方 `v0.6.19`
- LazyCat 入口镜像改为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.19`

---

## v2026.06.22

### 变更
- 延长平台级与 `hermes-webui` 容器级健康检查宽限期到 600 秒，避免首次启动 / overlay snapshot / bootstrap 阶段被过早判失败

---

# Hermes Studio 懒猫微服版 更新日志

## v2026.06.21

### 变更
- Hermes Web UI 镜像升级到官方 `v0.6.18`
- LazyCat 入口镜像改为 `registry.cn-shanghai.aliyuncs.com/wtjking/hermes-web-ui:v0.6.18`
- 移除上传文件大小限制（nginx + hermes-webui）
- nginx: `client_max_body_size 0`（无限制）
- hermes-webui: `MAX_UPLOAD_SIZE` 默认 0（无限制），可通过环境变量 `MAX_UPLOAD_SIZE` 覆盖

---

## v2026.06.20

### 子域名端口路由
- Nginx 动态端口前缀路由：`9090-hermesstudio → hermes-webui:9090`
- WebSocket 代理支持
- `/preview/*` → hermes-webui:8651
- `/xai-oauth/*` → hermes-webui:56121

### 平台级健康检查
- `application.health_check.test_url: http://hermes-webui:8648`
- 消除启动 502 错误

### document.private + 应用文稿
- `/home/agent` 在懒猫文件管理器"应用文稿"中可见

### 核心
- 全 rootfs 持久化（base+upper overlay 分离）
- 镜像切换到阿里云 ACR
- AGPL-3.0 许可证
---

## v2026.06.19

### 首次正式发布
- Hermes Agent Web UI 部署到懒猫微服
- 全家目录持久化 (`/lzcapp/var/home:/home/agent`)
- rootfs overlay 持久化（base+upper 分离）
- document.private 支持
- AGPL-3.0 许可证
