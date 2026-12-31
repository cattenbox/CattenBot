# CattenBot · 技术设计

[返回产品需求与验收清单](README.md)　｜　首版架构决策与验证计划　｜　macOS · Android

**先证明一件事**　手机能在 Mac 关机时，安全地让真实 Codex 使用手机里的 Ubuntu 读写文件、执行命令、交付结果。登录成功、出现终端、收到模型回复都不足以证明这件事。本文是待实现的设计，所有兼容性与性能指标都要实测。

## 1. 决策与边界

| 领域 | 首版决策 | 直接影响 |
| --- | --- | --- |
| 设备 | 每台设备运行一份 Rust 核心，维护自己的本地库和执行环境 | 用设备 ID 定位对话和任务。支持任意多台设备建模，不设唯一主机 |
| 客户端 | macOS 用 SwiftUI，Android 用 Kotlin 与 Jetpack Compose | 共享领域逻辑，音频、权限、窗口、终端和后台生命周期交给原生层 |
| 执行 | Mac 与免 Root Android 都要有真实 Codex CLI，手机只走轻量 Ubuntu | 允许配套组件。安全执行失败即暂停首版，排除整机虚拟机和远程代跑 |
| 网络 | 建议首选 Rust 内嵌 iroh，传输接口可替换 | 兼容手机已有 VPN 是验收条件。仅向配对应用开放聊天类协议，网络可达性仍需验证 |
| 外部操作 | Computer Use、内置浏览器、显式启用的 MCP | 不写逐个原生 App 的适配器。Google 服务通过 MCP 接入 |
| 语音 | 独立实时语音模型，首选 OpenAI Realtime + WebRTC | 允许一个私有的短期凭证签发服务。它不承担调度、同步或离线存储 |
| 存储 | 每台设备各用 SQLite 和本地文件，按事件同步 | 对话有归属，任务单端写入，配置可分发，授权与密钥各端独立 |

**阅读顺序**　先看[手机验证](#android-gate)。第 3 至 6 节说明两端如何执行、[配对和处理重复消息](#mesh)。第 7 至 10 节说明授权、工具、语音和计划。最后是[实施顺序与验收](#verification)。技术库、试验阈值和协议字段是工程建议，具体版本在真机试验后锁定。

```mermaid
flowchart TB
  subgraph D["每台设备各有一份"]
    UI["原生界面"] <--> S["本机服务 + Rust 核心"]
    S <--> DB[("SQLite / 成品库")]
    S --> R["角色分派 / 任务与审批"]
    R --> C["模型适配器 / Codex app-server"]
    C --> G["工具与权限检查"]
    R --> G
    G --> W["隔离工作区 / 本机命令"]
    G --> N["内置浏览器 / Computer Use / MCP"]
    S <--> P["配对与增量同步"]
  end
  P <-->|"聊天、卡片、成品、扩展包"| Peer["已配对设备"]
  UI -->|"仅请求短期凭证"| Auth["语音鉴权服务"]
  UI <-->|"WebRTC 音频"| Voice["语音模型"]
```

跨端允许的是结构化应用消息。对端没有远程文件系统、Shell、桌面控制、Codex RPC 或通用工具调用接口。手机可以在 Mac 的聊天中要求整理资料，Mac 由自己的核心检查权限并在本机执行。

<a name="android-gate"></a>

## 2. 第一关 · Android 本机 Ubuntu 与 Codex

### 2.1 证据和待证假设

[DSH Go 的架构](https://github.com/ccch1mneyyy/dsh-Go/blob/main/docs/architecture.md) 展示了 Android 上运行 Ubuntu 用户空间的路径。[安装与升级说明](https://github.com/ccch1mneyyy/dsh-Go/blob/v2.3.3/docs/guide/zh/03-engine-hosts.md) 区分内置组件和用户已安装的工具。CattenBot 采用相同的使用体验，自行验证运行时和隔离。

| 已知约束 | 要验证什么 |
| --- | --- |
| [参考构建的 targetSdk 为 28](https://github.com/ccch1mneyyy/dsh-Go/blob/v2.3.3/app/android/app/build.gradle.kts#L124)。[Android 10 的执行限制](https://developer.android.com/about/versions/10/behavior-changes-10#execute-permission) 影响目标版本 29 起从可写应用目录执行文件 | 记录真实机型、系统、ABI、目标版本、页大小和签名包来源。分别验证 APK 原生启动器、客体程序装载、子进程和用户安装的工具。单独核验 [16 KB 页兼容性](https://developer.android.com/guide/practices/page-sizes) |
| [PRoot](https://github.com/termux/proot-distro#proot-limitations) 与 [tawcroot](https://github.com/wmww/tawc#limitations) 提供用户空间兼容能力，不能独自隔离不可信命令 | 以 Android UID 和宿主权限为边界。工作区目录、Git worktree、路径重写均只用于组织资料 |
| [Codex 的 Linux 沙箱](https://learn.chatgpt.com/docs/sandboxing) 依赖内核能力。已有[特定 Android 环境登录成功但命令失败的报告](https://github.com/openai/codex/issues/58414) | 版本和设备组合逐个验证。既测成功命令，也测越权拒绝。该报告只能说明风险，不能据此认定目标手机必然失败 |

### 2.2 安装与运行边界

1. **安装**　优先验证 ARM64 真机。自用 APK 与配套组件同源签名，随包携带固定版本 Ubuntu 基础文件系统、启动器、必要工具与 Codex。安装前核验架构、签名、清单摘要和可用空间。解包到私有暂存区，通过健康检查再切换。实际运行方式、Ubuntu 与 Codex 版本在诊断页可见。
2. **个人环境**　保留个人目录、手动终端、配置、用户项目和安装的包。应用管理的启动器与引擎版本分离。升级前停止相关进程并做可回退快照，磁盘不足、清单损坏或不兼容时保留原环境。重置必须显示影响范围并另行确认。
3. **控制面**　主应用保存对话、授权和服务凭据。Codex 在手机 Ubuntu 里走本机 stdio，使用专用配置，按设备登录。任务上下文仅含必要副本和已允许的工具。用户的终端配置、插件及整个主目录不能默认进入 Agent 上下文。
4. **命令执行**　先验证固定版本的原生 Codex 沙箱。若客体内核能力不足，同一轻量 Ubuntu 路线可验证 Codex 的受限工具接口。由真实 Codex 请求读、改、运行，宿主核准后交给隔离运行组件执行，真实结果再返回该轮 Codex。必须披露实际模式和工具记录，不能用预制脚本直接生成答案。
5. **隔离运行组件**　候选为独立安装且与主应用同签名的配套 APK，使用独立 [Android UID](https://source.android.com/docs/security/app-sandbox)，无个人目录、私有登录、广泛存储、无障碍或联网权限。通过[签名级权限](https://developer.android.com/guide/topics/manifest/permission-element)和调用方校验保护 Binder。只传有时限的任务句柄与明确文件描述符。一次仅服务一个隔离任务，结束后回收进程、撤销句柄、重建干净任务层。无法证明清理完成就隔离停用，禁止复用。
6. **失败处理**　不能通过关闭安全限制、授予完整宿主权限、换成远端 Codex 或换成其他 CLI 通过验收。不自动调低系统安全设置。以上两种轻量执行方式都无法证明可用且安全时，记录首个失败环节，暂停首版。

### 2.3 可复核试验 A01

| 步骤 | 操作与证据 |
| --- | --- |
| 准备 | 关闭所有 Mac 和其他执行节点。手机保留模型所需网络。记录设备别名、系统构建、ABI、页大小、安装包、启动器、Ubuntu 和真实 Codex 版本 |
| 输入 | 每轮在手机新建一份含随机标记和数值的资料。原件只读，另建无授权测试文件。把输入副本交给任务 |
| 执行 | 用户只描述目标。Codex 读取本轮资料、计算结果、写新文件并运行校验命令。记录本机进程归属、工作目录代号、工具请求、退出码与输出摘要 |
| 复核 | 从手机文件页打开新文件，用独立校验逻辑重算标记和结果，核对原件未改变。让校验故意失败一次，确认非零退出码可见 |
| 反例 | 尝试读取测试用的越权文件、其他任务目录、模拟凭据与未授权网络。均应被拒绝。杀掉引擎后显示中断，不重放有副作用的命令 |
| 通过 | 建议连续三轮不同输入、至少一次冷启动和一次重启后恢复。任何一次越权、远端代跑或无法定位结果来源均阻断。证据仅留脱敏摘要 |

## 3. 两端服务和本地数据

### 3.1 进程职责

| 模块 | macOS | Android |
| --- | --- | --- |
| UI | SwiftUI，系统分享、通话、审批和工作区 | Compose，分享接收、通话、通知与本机引擎管理 |
| 运行服务 | 以 [SMAppService](https://developer.apple.com/documentation/servicemanagement/smappservice) 注册用户级登录服务，使用 [XPC](https://developer.apple.com/documentation/xpc) 接 UI | 用户前台启动的前台服务，常驻通知，可显式停止。UI 通过 [Binder](https://developer.android.com/develop/background-work/services/bound-services) 重新绑定 |
| 共享核心 | Rust 库加载到服务进程 | 同一 Rust 库编译为 Android 原生库，由服务加载 |
| 本机执行 | 固定版本 Codex、受限子进程与单独 PTY | 私有 Ubuntu、配套运行组件与本地 PTY |
| 外部动作 | 原生窗口权限、辅助功能、WKWebView | 可见 Activity、辅助功能、WebView、显式屏幕授权 |

采用 [UniFFI](https://mozilla.github.io/uniffi-rs/latest/futures.html) 生成 Swift/Kotlin 绑定。它处理进程内调用，跨进程仍用 XPC 或 Binder。每台设备只允许一个写库核心，UI 通过快照加游标订阅更新。文件、录音帧和屏幕图像不在 UI 事件总线上反复复制。

Rust 负责角色与对话、设备路由、任务状态、计划、权限判断、连接器协议、同步、恢复和审计。原生层负责用户权限、密钥保管、进程管理、通知、媒体设备和界面自动化。操作系统拒绝权限时返回明确错误，模型无权改变决定。

建议提供三类接口。命令附客户端请求 ID，重连能查询原请求结果。

- `submit(command, request_id)` 提交发消息、确认角色、审批、补充任务和停止等有类型的命令。
- `snapshot(scope)` 和 `subscribe(after_seq)` 提供一致视图和断点续订。流式文字可以合并刷新，决定、任务结束和产物落盘事件不可丢。
- `open_local_workspace(task_id)` 只允许同机 UI 调用。协议注册表不导出远端等价接口，避免仅靠隐藏按钮限制功能。

### 3.2 本地记录

用 [rusqlite](https://github.com/rusqlite/rusqlite) 管理 SQLite，单写队列、短事务、WAL 和有版本的迁移。[WAL 要求读写进程位于同一主机](https://sqlite.org/wal.html)，网络上只交换筛选过的事件和文件块。迁移前做一致性备份，失败保留旧版本并进入只读诊断。

| 记录 | 关键字段与不变量 |
| --- | --- |
| Device / Pair | device_id、endpoint_id、显示名、信任状态、撤销代次。设备名可改，不参与鉴权 |
| Bot / ModelProfile / Binding | 角色版本、职责、归档状态、文字/语音/执行配置引用。本机绑定包含可用性与凭据句柄 |
| Conversation / Member / Message | conversation_id、host_device_id、类型、成员、sender_device_id、bot_id、reply_to、host_seq。每段会话只有一个归属端 |
| Task / Run / Assignment | task_id、owner_bot_id、executor_device_id、状态版本、run_id、子任务、workspace_id。一个任务一个写入端 |
| Approval / Effect | 动作 ID、内容版本、批准对象摘要、有效期、消费状态、实际回执。批准与外部结果各自记账 |
| Artifact / Revision | 逻辑文件 ID、父版本、长度、摘要、来源、授权范围、持有设备。原始路径留在本机 |
| Plan / Occurrence / Todo / Notification | 规则版本、时区、执行端、计划时间、实际时间、通知去重键、待办来源 |
| Memory / Extension / Grant | 可见范围、来源、版本、删除标记、包摘要、设备授权。内容和授权分别存放 |
| Outbox / Inbox / Cursor | 来源、目标、可见流、序号、事件 ID、协议版本、确认点。重复投递不重复执行 |

密钥放在 [macOS 钥匙串](https://developer.apple.com/documentation/security/keychain-services) 或由 [Android Keystore](https://developer.android.com/privacy-and-security/keystore) 中的设备密钥保护。设备身份、OAuth 凭据和 API 密钥分别存取。CLI 登录材料遵循该 CLI 的存储规则，列入隔离测试，避免进入日志、模型输入、跨端事件、自动备份或扩展包。

## 4. 对话、组队和执行

### 4.1 接手规则

1. 以 `host_device_id + conversation_id` 定位对话。新事项先筛掉缺资料授权、工具、登录或执行能力的设备，优先资料所在端，同等选当前端。用户指定设备时展示缺口，改选需用户决定。进入已有对话后保持该端执行。
2. 发送端创建 `client_message_id`。归属端去重、分配 `host_seq` 后再调度。另一台设备收到同步历史只更新视图。私聊、主聊和长期群聊各有上下文，头像跳转只带一张未激活的任务关联卡。
3. 先找有能力的现有 Bot。新角色提议包含职责、模型推荐、候选配置、授权需求和理由。用户确认后一次性创建，取消不落生效角色。后台缺角色时记录待确认，已有角色仍可继续安全部分。
4. 负责人先明确是否需要工具。普通知识问答走无工具模型调用。任何真实读取、文件改动或外部操作升级为任务。多解指令只生成候选，直到用户选中目标。
5. 子任务各有输入范围、预算、截止条件和独立输出，默认可并行读取，按版本串行合并写入。负责人持有交付权。助手不能扩大权限、代替用户批准或继续无限派生。主持人模式合并为一份结果，「分别回答」只影响发言方式。
6. 任务交付回写原消息卡。私聊关联只传用户选择的补充说明和必要摘要。记忆独立于历史，按用户、角色、对话范围过滤。更正或删除后更新检索索引与摘要，归档保留历史署名。

### 4.2 状态与恢复

```text
已接收 → 等待资源 / 等待确认 → 运行中 → 校验中 → 已交付
运行中 ↔ 等待输入 / 等待批准 / 已暂停
运行中 → 正在停止 → 已停止 / 已完成 / 结果待核对
任意活动态 → 中断或失败 → 核对现场 → 继续、创建新尝试或结束
```

「对端离线」属于查看方的连接状态，不能覆盖执行端的任务状态。记录最近一次观测时间。暂停只能在支持的安全边界落地，停止请求到达时任务可能已经完成。核对最终回执和文件后才展示结论。每次重试生成新 `run_id`，沿用原任务及既有外部动作账本。

工作区只放授权副本、临时文件、修改记录和可发布成品。源文件标识和授权句柄留在执行端。编辑成品需指定基础版本，版本冲突则保留两份并提示比较。写回原位置前核对源版本并重新审批。已交付版本不可被后续执行静默覆盖。

## 5. 模型和 Agent 适配

设置中统一登记 API 地址、协议、可选模型和 CLI。分别维护 `ChatProvider`、`VoiceProvider`、`AgentAdapter` 三种能力。Bot 引用逻辑配置，每台设备单独完成登录和能力探测。缺少模型、配额耗尽或跨供应商时暂停并提供选择。选择器不把 API 计费和已登录 CLI 的用量混为一项。

### Codex 接口

首选固定版本的 [Codex App Server](https://developers.openai.com/codex/app-server/)，本机子进程通过 stdio 通信。封装请求 ID、超时、协议版本、限流和异常退出。升级前对照该版生成的协议定义回归。

| 环节 | 调用与判断 |
| --- | --- |
| 握手与登录 | `initialize` → `initialized` → `account/read`。优先复用该端合法登录，失效后由本人走[官方授权](https://developers.openai.com/codex/auth/)。禁止抓取或复制另一台的令牌 |
| 开始 | `thread/start` 后记录本机线程和任务的映射，按最小范围配置工具、cwd、网络和审批策略。`turn/start` 发起单轮 |
| 输出 | 以 thread、turn、item 归并 `item/agentMessage/delta`。以 `item/completed` 校正最终结果，区分文字、工具输出、文件变更和退出码。只展示可公开的执行记录 |
| 介入 | 可用时 `turn/steer` 补充要求。否则排到下一安全点。`turn/interrupt` 的 RPC 响应只表示已受理，等待 `turn/completed` 判定完成、中断或失败 |
| 审批 | 命令与文件请求使用原 RPC id 返回决定，权限请求按其独立结构缩小到本轮。`serverRequest/resolved` 仅表示询问已处理。最终状态另查动作账本 |
| 恢复 | 普通持久线程在原设备尝试 `thread/resume`、`thread/turns/list`。终端进程、外部写入和部分输出须复核。不可恢复的线程从已确认步骤重新构造上下文 |

**纯聊天必须证明无工具。** API 路径不给工具、资料句柄或自动执行权限。CLI 的只读模式仍可能运行命令。对支持[隔离动态工具的实验协议](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/app-server/README.md#isolated-dynamic-tools-experimental)的版本，验证空工具、临时线程、空环境和显式指令来源。发送私有内容前核验返回的隔离标记、可用工具、指令来源和受管钩子。无法证明隔离时禁用该配置的纯聊天，提示改选。

**手机受限执行试验** 与空工具聊天分开。用 `isolatedDynamicTools` 和明确列出的读文件、改副本、运行校验工具，接收 `item/tool/call`，核对请求与当前任务、路径和预算，向独立运行组件发受限调用。实验线程禁止依赖恢复。旧版忽略标记、受管钩子不可控、实际工具不可用或无法隔离时立即阻断。两种模式都要记录具体版本，不把实验接口视为长期稳定承诺。

**终端是另一条本机通道。** 每个手动页签对应独立 PTY，终端管理器处理输入、窗口尺寸、断开和退出。用户主动分享的片段才进入模型。Agent 日志不接受任意键盘输入。远端不能申请 PTY、读取滚屏或附着进程。

后续可为 [OpenCode](https://opencode.ai/docs/cli/acp/)、[omp](https://github.com/can1357/oh-my-pi) 和 [agy](https://antigravity.google/docs/ide/extensions/acp/) 增加适配。先按 [ACP 会话能力](https://agentclientprotocol.com/protocol/v1/session-setup) 或各自原生协议逐项验证流式输出、审批、停止、恢复和文件边界。首版不依赖这些执行器。

<a name="mesh"></a>

## 6. 多设备连接与同步

### 6.1 为什么优先 iroh

[Android 同一用户或配置文件只能启用一个 VPN 服务](https://developer.android.com/develop/connectivity/vpn)。本项目要求手机原有 VPN 保持工作。**区分方案的关键是要开放哪些服务，多台设备两种方案都能容纳。**

| 方案 | 可达范围与代价 | 取舍 |
| --- | --- | --- |
| [Tailscale](https://tailscale.com/docs/reference/connection-types) 官方客户端 | 将设备加入已有私网，可按规则访问其他网络服务。Android 客户端占用系统 VPN 位置 | 与现有长期 VPN 冲突 |
| 应用内 [tsnet](https://tailscale.com/docs/features/tsnet) | 应用以独立节点加入已有 tailnet，需维护 Go 桥接、节点授权及 [Android 兼容性](https://github.com/tailscale/tailscale/issues/17311) | 若以后明确需要加入现有私网，再验证此适配 |
| Rust 内嵌 [iroh](https://docs.iroh.computer/what-is-iroh) | 应用端点经加密 QUIC 互联，优先直连，受限时使用在线中继。应用自己管理配对和撤销 | 首选。按现有 VPN 策略使用普通应用网络连接，不申请第二个系统 VPN |

直连和在线转发都要求两端可用。中继会接触连接元数据，不提供离线任务信箱。若 VPN 策略同时阻断直连和中继，明确显示不可达，不切换用户的网络设置。本机任务仅依赖它实际需要的网络。语音鉴权服务不转发设备消息。

### 6.2 配对和权限

- 每个安装生成独立设备 ID 与 [iroh 端点身份](https://docs.iroh.computer/concepts/endpoints)，私钥加密保存在本机。显示名、平台和用户头像只是标签。设备重装丢失身份后重新配对。
- 新设备扫码读取短期、单次邀请，包含协议版本、端点信息和随机挑战。两台显示相同验证信息，由用户核对，握手完成后校验真实远端身份，写入双方信任列表。邀请用过或过期即失效。敏感命令不走可重放的早期数据。
- 首版按设备对分别授权。加入第三台设备时可列出其他设备供继续配对，不凭另一台的信任自动获得访问权。各主机分别同步自己的对话，避免再转发第三台的私聊。首版不依赖中心服务器或固定在线 Mac。
- 撤销后关闭连接、撤销邀请和未消费的远端批准，拒绝后续请求。解除配对立即在发起端生效。若设备遗失，在其余设备逐一移除该身份，配对设备可提示其他在线成员复核。离线期间不能保证全局即时生效，已经下载的副本也不能保证远程擦除。
- 消息协议按功能白名单协商版本。远端仅可提交通信、任务卡决定、显式交付物请求和扩展接收等有限操作。同步的扩展包无执行权限。缺能力时明确返回不支持。

### 6.3 发送一条消息

示例中手机正打开「主 Bot · 书房 Mac」。更新后的卡片使用原消息引用，重连无需创建新的任务。

```mermaid
sequenceDiagram
  participant P as 手机
  participant M as 书房 Mac
  participant A as Mac 本机 Agent
  P->>M: 提交消息（对话 ID、客户端消息 ID）
  M->>M: 校验归属、去重、落库和分配序号
  M-->>P: 已接收（归属端消息序号）
  M->>A: 创建本机任务并准备草稿
  A-->>M: 待批准动作与准确内容
  M-->>P: 同一聊天中的预览卡
  P->>M: 批准（动作 ID、版本、摘要、决定 ID）
  M->>M: 核验、原子占用、执行一次、核对回执
  M-->>P: 更新卡片并交付成品或待核对状态
```

建议的应用层信封如下。连接身份由传输层验证，不能相信正文自报的设备名。

```json
{
  "v": 1,
  "event_id": "evt_42",
  "origin": "mac_study",
  "stream": "conversation_7",
  "seq": 42,
  "kind": "task.progress",
  "entity_id": "task_8",
  "revision": 3,
  "caused_by": "msg_15",
  "body": { "state": "waiting_approval", "approval_id": "act_6" }
}
```

- **投递**　领域变化与 outbox 同事务。按来源、目标及可见流分别维护连续游标，收方先持久化再确认，按事件 ID 和操作 ID 去重。遇缺口请求区间重放，历史已压缩时传授权快照及水位。协议限制消息长度、附件总量与在途窗口。
- **离线**　远端未在线时仅保存未发送草稿。发出后回执丢失则用同一客户端消息 ID 查询原状态。流式文字只作展示，最终落库的消息用于补齐缺片。任务有独立版本。重连只补记录，不能重新启动已存在的执行。
- **冲突**　对话消息、任务和计划由归属端排序。新增不同设备的记录保留各自 ID。角色、偏好、长期记忆按基础版本更新，并发编辑时保留冲突供选择，删除标记优先于旧副本。离线删除先在本机屏蔽，重连传播后清除对端索引与衍生摘要。
- **文件**　仅同步获准的成品清单。建议初始阈值为每件 5 MiB，限额内的小成品相遇后自动取回，大文件点取。按文件版本和块号续传，核验长度、摘要和可用空间，完成后原子发布。用户从手机发给 Mac 的原始附件要逐次明确选择，在临时读取授权失效前保存待传副本。
- **禁止同步**　原始资料目录、终端流、系统窗口与屏幕、完整工具输入输出、任意工作区路径、OAuth 令牌、Cookie、运行中的进程。批准卡仅含核准动作必需的预览。对端可见性不足时回原设备确认。

## 7. 每个动作如何获准

### 7.1 同一套权限判断

有效权限取用户给本机的授权、角色允许范围、当前任务范围、工具自身权限和操作系统许可的交集。来源网页、邮件正文、模型输出、脚本注释及助手消息都只能提供数据。只有本人操作受信任的原生控件才能扩大授权。

- 访问资料前核对账号、目录或文件、用途、模型服务和设备。只提取完成本次任务所需片段，首次和扩大范围时预览。给助手的子任务单独缩小范围。
- 文件操作拒绝越界路径、符号链接逃逸和已更换的目标。通过受限文件句柄访问信任根下的对象，写回时核对基础版本。隔离命令默认不能任意联网、读取凭据或访问宿主控制接口。
- 外发、写外部日历、原件破坏性改动、推送、部署和付费动作必须逐次批准。执行器、MCP 和屏幕操作共用以下账本。无法可靠识别提交点或约束效果时，只准备到可检查状态，最后一步由本人完成。

### 7.2 审批与故障一致性

每项批准绑定 `effect_id`、任务、执行设备、账号、工具、动作、目标、规范化内容摘要、附件版本、预览版本、过期时间和审批人设备。预览和执行使用同一份不可变快照。邮件展示所有收件人、抄送、密送、主题、正文和附件，日历展示时区、起止时间、参与者和通知方式。

| 事件 | 执行端的处理 |
| --- | --- |
| 点击同意或拒绝 | 本机解锁核验，经配对连接提交一次性决定。检查真实身份、有效期、授权和最新内容。用带版本的条件更新，仅首个有效决定成功 |
| 修改后又收到旧批准 | 旧请求失效。重新生成预览和动作版本，拒绝旧包 |
| 通过审批 | 先把动作写为已占用，再核对当前外部对象和权限，发出一次请求。必要时完成上游额外的人机确认 |
| 发送前断线 | 未送达的批准不在未来自动生效。已提交但确认未知的决定按原 ID 查询 |
| 发送后崩溃或超时 | 标为结果待核对。通过外部对象 ID、已发送记录或操作回执查证。能确认未执行才允许再次尝试，有歧义时请本人核对 |
| 批准后点停止 | 撤销尚未提交的动作。已经发出的操作查实际结果，不能将停止任务显示为外部撤回成功 |

本机事务只保证同一批准不会被重复消费。对外部系统无法承诺普遍的精确一次执行。有供应商幂等键时复用同一个键，无幂等保证时禁止盲重试。审计记录保留时间、设备、操作种类、摘要与回执引用，排除原始私密内容。

## 8. 操作能力与扩展

### 8.1 两种操作模式

**内置浏览器**　Mac 使用 [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview)，Android 使用 [WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview)。实现地址栏、返回、域名提示、标签页、文件选择与下载预览。会话数据按设备和浏览器配置隔离。登录状态不从系统浏览器复制，也不同步给其他设备。

网页操作循环使用当前顶层来源、页面版本、可见元素和可提交字段。每次动作前复查目标，跳转、跨源 iframe、下载和文件上传要重新判定。网页不能自行调用宿主工具，避免对不可信内容暴露[原生 JavaScript 桥](https://developer.android.com/privacy-and-security/risks/insecure-webview-native-bridges)。网站拒绝嵌入登录时改由本人完成受支持的授权流程。

**Computer Use**　运行在被操作设备。Mac 按需申请[辅助功能](https://support.apple.com/zh-cn/guide/mac-help/mh43185/mac)及屏幕捕获许可。Android 由本人独立开启 [AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)，确需画面时按 [MediaProjection](https://developer.android.com/media/grow/media-projection) 的单次会话规则取得许可。自用安装的可行性单独验证，不预设符合[应用商店的自动化政策](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)。

操作循环为观察可见窗口 → 提取必要控件或裁剪图 → 提议一步 → 检查权限与审批 → 执行 → 重新观察。前台应用、窗口或目标变化时停止输入。只允许已选应用，排除 CattenBot 自己的审批按钮、系统授权弹窗、密码框、验证码和支付界面。无法在采集前排除敏感区域时停止捕获。模型需要画面时由用户确认实际发给哪个模型。跨端只传脱敏状态。

### 8.2 MCP 与一个 Google 账号

由执行端 Rust 服务作为 MCP 客户端，支持[本机 stdio 与远程 Streamable HTTP](https://modelcontextprotocol.io/specification/latest/basic/transports)。协商协议版本和能力，发现工具后按本机白名单开放。工具声明的只读、幂等提示不能代替授权检查。读数据和改变外部状态分别授权。

首批按 [Google Workspace MCP 工具清单](https://developers.google.com/workspace/guides/mcp-server-tools) 接入，实际调用前以账号返回的工具为准。

| 连接器 | 首选端点 | 预期调用与边界 |
| --- | --- | --- |
| [Gmail](https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server) | `https://gmailmcp.googleapis.com/mcp/v1` | `search_threads`、`get_message` 只取所需邮件，本地拟稿。`send_message` 在完整审批后调用一次 |
| [Google 日历](https://developers.google.com/workspace/calendar/api/guides/configure-mcp-server) | `https://calendarmcp.googleapis.com/mcp/v1` | `list_events`、`get_event` 查询安排。`create_event`、`update_event` 等逐次预览批准 |
| 内置待办 | 本地数据库 | 关联消息、到期时间、提醒和完成状态。不隐式写入 Google Tasks |

个人用途优先核对 [Google Personal mode](https://support.google.com/cloud/answer/15544987?hl=en) 的适用条件，仅创建该项目的账号可用。按平台建立适用于 AI 代理的 OAuth 客户端，使用系统授权流程，两端分别登录，按需申请最小范围。若服务端要求 MCP 表单确认，原样交给本人核对，不能代答或用较低权限端点跳过。工具不足、授权撤回或策略限制时明确说明缺口。用户拒绝具体动作后，同一任务不能转走浏览器重试。

### 8.3 一次安装，分端授权

1. 支持本地目录或 Git 固定版本导入。[Agent Skills](https://agentskills.io/specification) 读取 `SKILL.md` 元信息，按需要加载正文和资源。脚本支持 Shell、Python、Node。MCP 描述只含协议、服务位置模板、工具和所需配置名称。
2. 由用户预览将分发的文件清单。按白名单打包版本、入口、目标平台、依赖、权限和文件摘要。拒绝绝对路径与越界链接。排除环境变量值、凭据文件、私有地址参数、主机路径、安装缓存和运行记录。发现疑似硬编码秘密时停止分发。
3. 设备相遇时自动传送同版包。接收端验证来源和摘要，先暂存，只静态检查平台与依赖。没有授权前禁止运行安装脚本和自动启动服务。互不兼容时显示原因，其他设备继续用原版本。
4. 首次启用、来源或信任边界改变、工具权限增加时由用户点击。原授权内的更新可校验后原子切换，保留旧版本供回退。运行中的任务锁定原版本。每次调用仍走第 7 节，脚本不直接取得账号令牌。禁用后撤销未用句柄并停止新调用。

## 9. 实时语音

语音与文字可以使用不同模型。主 Bot 和专业 Bot 都能发起通话。保留当前角色、会话归属和任务引用，只给语音模型必要的会话摘要。通话以当前设备为音频端，执行仍由所选对话的归属端负责。Mac 关机时手机可以独立发起本机对话的通话。

1. **鉴权**　设备向用户控制的轻量服务提交已登记设备的身份凭证和允许的语音配置。服务校验用户、设备、限额与请求频率，使用服务端密钥签发 [WebRTC 短期凭证](https://developers.openai.com/api/docs/guides/realtime-webrtc)。不接受任意代理请求，不记录音频、正文和凭证。短期凭证仅放内存。服务不可用时保留文字入口。
2. **通话**　原生音频会话处理麦克风授权、回声消除和耳机切换。WebRTC 直接连接语音服务。每个通话只有一个活动音频端。Android 只在用户主动发起并满足[麦克风前台服务条件](https://developer.android.com/develop/background-work/services/fgs/service-types)时维持通话，常驻服务不常开麦克风。
3. **插话**　本地语音活动检测先压低并停止旧播报，启用服务端 [VAD](https://developers.openai.com/api/docs/guides/realtime-vad) 确认打断。按会话和回复标识丢弃迟到的旧输出。WebRTC 的未播放部分由服务端按[实时对话中断协议](https://developers.openai.com/api/docs/guides/realtime-conversations)处理。转写与回复可能乱序，按条目标识归并。
4. **任务**　语音只提出结构化意图。未完成的字幕不会发送邮件或启动任务。完整请求以通话 ID、轮次和工具调用 ID 去重，在归属端进入同一任务与审批流程。对端失联时提示无法交办，不改到本机。停播、静音、挂断与取消任务分开处理。
5. **留存**　音频只过临时缓冲，默认保存整理后的文字及中断标记。服务商处理范围与留存规则在首次开启时展示。本机不录音不能推导出云服务零留存。

## 10. 生命周期、计划与通知

| 情况 | 核心行为 |
| --- | --- |
| Mac 关窗、登录或睡眠 | 关窗不结束用户级服务。登录或唤醒后复核运行状态、网络连接和错过的计划。主动退出服务时停止新派发 |
| Android 切后台或锁屏 | 由可见页面启动符合用途的前台服务和持续通知，按用途选择合规类型。分开管理同步、运行任务和麦克风，空闲降低心跳频率。锁屏停止屏幕操作 |
| Android 划掉或点退出 | 关闭服务、断开连接、释放麦克风、停止本机任务和计划触发。显式退出先持久化，划掉结合 [stopWithTask](https://developer.android.com/guide/topics/manifest/service-element) 和运行组件的宿主存活检查。用非自动重启策略，不为保持在线擅自重启 |
| 系统强停、低内存或崩溃 | [系统可能直接终止应用且保留已排的作业](https://developer.android.com/develop/background-work/services/fgs/handle-user-stopping)。不能依赖退出回调。计划触发检查当前有效的手动启动会话，配套组件失去宿主后停止执行。下次由用户打开再复核 |
| 网络切换或 [Doze](https://developer.android.com/training/monitoring-device-state/doze-standby) | 设备在线状态来自最近确认的心跳。退避重连并补同步，显示最后可达时间。区分应用退出、设备不可达和模型不可用，无法判断原因时只报不可达 |

**计划模型**　计划保存来源、明确指令证据、责任 Bot、执行设备、时区、日历规则、规则版本、下次应运行时间、最近检查点和通知策略。Bot 自发提议为待确认，用户指令可直接启用。停用、暂停、规则变更使旧触发失效。改执行设备前先让旧端确认解除责任，失联时不自动换端。

执行端对 `(plan_id, rule_revision, scheduled_at_utc)` 建唯一约束。唤醒时按原时区计算遗漏窗口，只为最近一个有效时隙创建补跑记录，早期时隙标为已合并。主动暂停期间不追补。夏令时重复的同一墙钟时刻默认只跑一次，跳过的时刻在下一个有效时刻处理。触发过但外部结果不明的动作进入核对流程。

每轮记录原定时间、实际时间、数据截止时间、补跑原因和产物。一次性计划结束进入历史，周期计划留在原列。通知按运行 ID、目的设备和类型去重。可预排的手机提醒仅在当前运行策略许可时生效，跨端结果等连接恢复后送达。计划不绕过逐次审批。Android 的[周期后台作业](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)不能当精确时钟。

<a name="verification"></a>

## 11. 实施顺序与验收

按下表顺序减少返工。所有行都是首版范围，当前均为待验证。A 编号对应[需求清单](README.md#acceptance)。

| 顺序 | 验证对象 | 样本与通过条件 |
| --- | --- | --- |
| 0 · 手机可行性 | A01 | 第 2 节完整证据包。Mac 关机，手机独立完成读、改、执行、复核与隔离反例。失败暂停首版 |
| 1 · 独立执行 | A02、A10、A12 | 双端各完成同一组任务。对比纯问答和任务的工作区数量。验证 PTY 本地性、冷启动、工具保留、锁屏、划掉、强停、重启和进程清理 |
| 2 · 角色和交付 | A03、A04、A05 | 重放新角色取消与批准、私聊关联、长期群聊、多人分工、歧义与不可读资料。检查交付数量、引用、差异和历史可见范围 |
| 3 · 设备间通信 | A09、A10、A14 | 保留现有 VPN，分别测不同网络、UDP 受限、直连失败、中继失败和断点续传。加入第三个设备身份，覆盖两台 Mac 重名、撤销、乱序、重复与旧客户端 |
| 4 · 外部操作 | A06、A07、A13 | 用测试账号、测试材料和可回收网页逐项验证。两端竞争批准、审批后改内容、提交后丢回执、页面换目标、扩展新增权限。记录实际外部写入次数 |
| 5 · 语音与后台 | A08、A11、A12 | 两端在外放和耳机下插话、断网、挂断与停止。测试计划睡眠补跑、时区变化、重复通知和明确退出。静音、挂断不影响后台任务 |

### 工程验证建议

- **Rust 核心**　用可控时钟、假设备与可注入错误的连接器测试状态转换。对同一事件序列插入重复、乱序、丢包和进程退出，验证不重复建任务、消费批准或提交外部动作。重放历史不得调用真实副作用。
- **跨平台集成**　固定 CLI、协议和数据库版本。验证 Swift 与 Kotlin 相同输入得到相同核心事件。对缺能力、过期登录、旧包降级、磁盘满、损坏文件和迁移失败逐项演练。升级本机引擎后重跑 A01。
- **测量而非猜测**　记录首次解包大小、冷启动耗时、空闲 8 小时和实际执行的耗电、峰值内存、温度、同步延迟与成功率。语音每端建议至少 30 次插话，测从本地检测到实际静音的 P95，起始目标 200 ms 内。另测从用户停顿到首个可听回复的耗时，不能用字幕首字替代实听。
- **结果证据**　每份验收记录包括构建版本、匿名设备标签、网络条件、输入夹具版本、预期与实际、失败步骤和脱敏回执。诊断包由本人主动导出，不含密钥、完整正文、原始音频、网页截屏或真实私有路径。

将来增加 iOS 或 Windows 时，复用设备身份、聊天协议和 Rust 核心，逐平台声明支持的本机执行能力。不得把 Android 的 Ubuntu、后台行为或 Mac 的系统控制权限外推到其他平台。
