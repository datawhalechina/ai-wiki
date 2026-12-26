# 七、编程工具 IDE

[← 上一章：六、MCP](../chapter06/06-mcp.md) | [返回总览](../index.md) | [下一章：八、Agent 框架 →](../chapter08/08-agent-frameworks.md)

## 先搞清楚：IDE、Agent CLI、ADE 是三件事

2025 年之前，"AI 编程工具"基本等于"编辑器插件"——你打字，它补全。这个前提在 2026 年已经不再成立：**入口从"编辑器"换成了"agent"**。同一件事因此分化出三种形态，按「你把多少控制权交出去」从少到多排列：

| 形态 | 中心是什么 | 你是怎么用的 | 代表工具 | 在哪一章 |
| --- | --- | --- | --- | --- |
| **AI IDE** | 编辑器 | 你逐步操纵，agent 在编辑会话里当加速器 | Grok Build（原 Cursor）、TraeCode、Antigravity | 本章 |
| **Agent CLI** | 终端 | 你委派一个任务，它自己读码、改码、跑测试并自验 | Claude Code、Codex CLI、OpenCode | [章节四](../chapter04/04-cli-tools.md) |
| **ADE** | agent | 你甩出一个目标，调度 N 个 agent 并行推进 | ZCode、JetBrains Air、Warp | 本章 |

**ADE**（Agentic Development Environment，智能体开发环境）是 2026 年的新品类词。它与 AI IDE 最本质的区别是**没有传统编辑器**：文件树、终端、Git 面板、浏览器预览都降级成 agent 调用的工具，你的主界面变成一个任务（Goal）和它的执行过程。JetBrains 在发布 Air 时把这层意思讲得很直白——"整个软件开发系统能集中在一个窗口里的时代即将结束"。

> ⚠️ **一个容易混淆的点**：ADE 这个词在 2026 年有两个含义。Letta 最早用它指"用来开发和调试 agent 本身的平台"，而现在开发工具圈普遍用来指"用 agent 造软件的工作台"。本章及绝大多数语境说的都是后者。

## IDE / 编辑器类

| 工具                                                      | 形态          | 特点                                                   | 最新情况                                                     |
| --------------------------------------------------------- | ------------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| **[Grok Build](https://grok.com/product/build)**（原 Cursor） | AI 原生 IDE / Agent 工作台 | 基于 VSCode 起家，Composer 模式、Agent 模式 | **2026-12-01 由 Cursor 更名**：SpaceX 于 8-14 完成对 Anysphere 的收购后，把 SpaceX AI 与 Cursor 的编程产品收进 **Grok** 品牌——原 Cursor 桌面端成为 **Grok Build 桌面版**（IDE、历史 Agent 会话、云端 Agent 与第三方模型全部照旧，仍可调 Anthropic / Google / 开源模型），原 **Grok Build TUI** 转为配套终端工具并接手 Cursor 的 agent harness；**Agents Window 从底层重写**，不再架在 IDE 的 VS Code 内部结构上、把重活挪进 worker 线程，官方称加载更快、内存更省、响应快 **3 倍**，按「同时管几十上百个 agent」设计，**即日开放公测**、数周内扩大范围；同批还给了多人共享上下文的 **Projects**、部署成 URL 的 **Apps**、**Agents SDK**、本地与云端 **computer use**、合上笔记本仍继续跑的 SSH agent。此前 2026-10 ~ 11 三连发：**Agent SDK**（10-20）、**Build Live Apps**（11-05，云 agent 直接建库 + 鉴权 + 托管并给出分享链接）、**实时语音**（11-06，由 Grok Voice 驱动，支持 Agents Window / IDE / Web / iOS）。**12-07 changelog「Multiplayer Agents Everywhere you Work」**：Cloud Agents 默认支持多人协作与掌舵——在 Slack / Microsoft Teams 任意频道或帖子 @Build、在 GitHub PR 上 @cursor，同事即可插话、补上下文、中途改方向；各共享面（Slack / Teams / Linear / GitHub / Jira）上的 agent 以**团队服务账号**运行，用的是掌舵者本人的 auth、归属与计费，PR 与 commit 也记在其名下，个人密钥与文件不会挂上云 VM。行为变化两条：多人 agent **不再加载个人 secrets / 文件 / skills**（依赖它们的流程须迁到团队或环境级配置），共享追问需在 Cloud Agents 设置里打开 Team Followups。官方 changelog 以功能为单位发布，**不再统一标注版本号**（9 月为 3.21.x） |
| **[Devin Desktop](https://devin.ai/desktop)**（原 Windsurf） | AI 原生 IDE   | **Cognition** 出品（Devin 母公司），流畅的 AI 协作体验 | **2026-06-02 由 Windsurf 更名**，原域名 `windsurf.com` 已 301 跳转至 `devin.ai/desktop`；本地 Agent 由 Cascade 改为 **Devin Local**（Rust 重写） |
| **[Antigravity](https://antigravity.google/)**            | Google AI IDE | 基于 VS Code 构建，Agent-first 设计                     | 已 **GA（正式可用）**。个人档 **$0/月**：不限量 Tab 补全与命令请求 + 每周基础 agent 额度，可选模型含 **Gemini 4 Neon / Carbon / Argon / Hydrogen**、3.1 Pro（**3.8 Flash 档已由 Hydrogen 接替**；**11-18 起 Gemini 4 Neon 是没手动选模型时的默认**），第三方档现在挂的是 **Claude Opus 5.5 与 Sonnet 5.5**（免费档只有 Gemini 4 Neon / Carbon / Hydrogen 三档，Argon 与 Claude 都要付费 Google AI Pro）；付费走 Google AI Pro（$19.99/月）与 Ultra（$99.99 / $199.99）。**Antigravity 2.0 已从 IDE 转为「命令中心」**（App 最新 **2.40.0**，2026-12-11：**10 项改进 + 24 项修复**，主线是把企业管控补全、顺手修体验——① **内置浏览器能静音**：标签条新增静音按钮，右键有 Mute Tab，agent 开着的标签页也能一键闭麦；② **长对话回顶**：往上滚后出现悬浮「回到顶部」按钮，直接跳回首条提示；③ **插件升级不再一升就停**：Marketplace 升级时，若 hooks、MCP 变量与 sidecar 权限没变就**保持插件启用**，只有声明了新权限才暂停待审；④ **企业策略真正落地**：组织与 MDM 关掉浏览器访问时，内置浏览器与 browser agent 立即禁用；Remote Control、remote agent、远控权限预设与可用模型的组织策略也一并强制；⑤ **远程 SSH 服务器自动升级**：连到版本过旧的远端主机时，自动把它升到与桌面端一致；⑥ 侧栏插件入口收进 Plugins 项下、对话框内大尺寸方图 / 竖图限高、重写幅度大的文件 diff 打开明显加快，并新增 **7 个合作方插件**（Whenever、Smarter Drafter、Ideals、Res Ipsa、Vasara、DirectCase 法律检索、Palo Alto Networks 的 AppSec）。修的长尾里值得记：Windows 上 `file://` 双斜杠盘符路径被当成网络共享导致命令报「目录不存在」、macOS 上开语音听写会卡死最多 10 秒（检查音频输出设备）、听写中途文字在「灰」与「正常」之间闪。前一版 **2.39.0**（2026-12-08）：五条主线——① **本地会话可分叉**：在任一已完成回合点 Fork Conversation，或在会话头 / 侧栏菜单选 **Fork in Current Folder** / **Fork in New Git Worktree**（Git 仓库可用），分叉后带「Forked from」横幅可回到原会话或并排比较；② **个人 Google 账号可填自己的 Gemini API Key**（设置 → Models > API Keys，重启后本地对话与 commit message 生成直接走 Gemini Developer API）；③ **权限预设收敛**：原 Default 与 Request Review 合并成默认的 **Request Review**，与 Auto、Turbo 并列——有沙箱时命令在终端沙箱内跑、敏感操作前才问；④ **左侧栏改版 + 设置可搜索**：按状态分组、新增 Pinned 区与统一的 Customize Sidebar 菜单（过滤 / 排序含手动排序 / 显示项），Settings Search 铺到侧栏、Unified Search 与命令面板（macOS `Option+Cmd+,`）；⑤ **远程会话可以 Move to Project** 并从侧栏拖拽跨云项目移动，另支持 **Agent Plugins 1.1.0**（含可移植的 `hooks.json`）、内置浏览器 **Save Image**、**OpenTelemetry 导出**、企业 **MCP Store 白名单**。23 项改进 + 21 项修复。前一版 **2.38.0**（2026-12-03）：四条实用改动——① **定时自动化可在同一对话里连续跑**，建 / 改自动化时在 Runs in 下拉里选「Same conversation each run」或「New conversation each run」，不再每次都开新会话；② 设置 → Account 新增 **Hide name and email** 开关，投屏或直播时把显示名、邮箱与头像一起遮掉；③ 消息框的**上下文与额度指示器**做成开关（设置 → Appearance 与 Advanced Settings），个人套餐默认可见、默认关闭需手动打开；④ **内置浏览器按站点管 cookie**——可列、可单独删、可一键清掉该账号的全部内置浏览器数据，agent 打开的内置标签页默认静音、用户自己开的标签页在 agent 操作期间也自动静音。另放宽大文件附件的本地读取（拖入 / 粘贴 / 选择均可）。12 项改进 + 22 项修复。前一版 **2.37.0**（11-30）：改动集中在**付费边界的可见性**——模型选择器把「不含在当前套餐里」的模型收进一个升级提示分组，页脚显示当前套餐并给升级按钮（只对还有更高档可升的套餐出现）；选择器里的 **View Usage 面板把余量 ≤20% 的额度标红**，额度快见底时给升级入口；消息框支持**把侧栏里的对话拖进来当引用**，拖入的链接与粘贴的链接一样显示标题；组织管理员关掉插件市场后，首页与聊天里不再推荐插件，并说明为何不可用。7 处修复里值得记的两条：**管理员禁掉的 Always allow 规则不再可能在回合中被恢复并静默放行**（此前是权限绕过口子）；MCP App 出现在回合末尾时，agent 的回复不再被折叠进 Worked for 里看不见。4 项改进 + 7 项修复。前一版 **2.36.0**（11-27）：最大化侧栏底部新增**浮动输入条**——带实时状态条显示 agent 进度、未读回复与已存草稿，可直接追问或开始听写而不必退出最大化视图；**Auto 模式放行「项目外」的安全改动**——其他版本受控仓库内的安全编辑、以及只新增不覆盖的文件写入不再逐次询问；**把语音通话里的口述上下文带入本地对话**（交接前结束的通话也记住谈过什么）；**开始发现 `~/.agents/skills` 中的自定义技能**（同名时 `~/.gemini` 优先），与 CLI 侧口径一致；组织管理员关掉插件与市场后，Customizations 仍以灰显 + 提示保留入口；远程 agent 的云自动化可直接在桌面端用 Google 登录授权；13 项改进 + 26 项修复，另修内置浏览器对 `localhost` / 本地端口强行走 HTTPS 导致本地开发服务器打不开、macOS 快捷键默认绑定失效、Orchestrator 规划与执行选同一模型却回退到别的默认模型等。前一版 **2.35.2**（11-25）：**回合运行中也能切换模型**——此前模型选择器在回合进行时被锁死，发 `/btw` 侧问或追问前没法先换模型；现在选择器保持可交互，并用提示说明新模型从何时生效，仅 1 处修复。前一版 **2.35.1**（11-24）：应用重启或更新把对话打断后，**启动时自动接回这些活跃对话**；agent 回复里给出的插件面板链接会自动在侧栏打开对应视图；修掉后台诊断上传**不压缩、不设批次上限**的问题（此前白占带宽、超大批次直接失败）。前一版 **2.35.0**（11-23）：**本地对话历史改为默认不限量**，不再在 500 条后裁掉旧会话；新增内置 **Conversation Management API** 与 conversations skill，agent / 脚本 / 插件 / 自动化可以建、列、查、改名、置顶、星标、归档、打标签、分组、删除本地对话；全页 HTML artifact 支持 **Cmd+F 页内搜索**；权限提示对「项目外读文件」在 auto 模式下自动放行（敏感配置目录仍受保护）、对「项目外写文件」改为建议目录范围而非单文件；20 项改进 + 19 项修复。前一版 **2.34.0**（11-20）：支持 **MCP Apps**——MCP 服务器可以把可直接渲染的界面带回对话里；把 Gemini 4 Neon 与 Orchestrator 开放给符合条件的付费消费档），并预览 **`/swarm`**（把一条提示词变成一支协同 agent 团队）；另有 **CLI**：**最新 1.5.30**（2026-12-12，页面标 Latest；11-24 的 1.5.16 之后**半个月连发 14 版**（1.5.17–1.5.30），几乎每 1–2 天一版），主线是把 CLI 做成**可远程、可脚本、可审查的会话客户端**——① **会话管理成体系**：`agy conversations list` / `clear`（11-28）、`agy conversations compact` 压缩（11-29）、`/rename` 与**全屏 transcript 模式**、快速回退提示（rewind）；② **登录与用量进 CLI**：`agy login` / `agy logout`（12-10）、`agy usage`（12-02）、`/usage` 与可选的 **Usage Indicators**、OSC 9;4 终端进度条；③ **远程与 ACP 打通**：`--remote-agent` 支持远程项目 setup 脚本、远程会话搜索与 `/credentials`、`/swarm` 看板与语音听写，`agy acp` 支持 **多模态提示**（音频 / 视频 / PDF，12-09）、**按回合分叉**、单进程下接 **HTTP MCP**（12-08，客户端配的 MCP 服务器改为默认懒加载）；④ **diff 与编辑更好用**：`/diff` 支持鼠标与 `f:` / `-f:` 路径过滤、`edit_file` 改为原子多编辑、`PostToolUse` 可覆写结果；⑤ **Orchestrator 与企业侧**：企业与 Google Cloud 会话可**动态选 Orchestrator 模型**、`AGY_ADC_AUTH` 会话实时拉取 Google Cloud 默认配置；⑥ **最新一版（1.5.30）重点是安全与稳健**：官方一方与组织托管插件里的本地 MCP 服务器会**自动回落到捆绑 Python 运行时**、Context window 指示器改为四舍五入百分比并对齐自动压缩阈值、MCP 的 User-Agent 统一成 `antigravity-client/<version>`，另有 9 项改进 + 24 项修复（shell / 浏览器 MCP / `agy install` 的安全加固、hook、ACP 与 Remote Control 修复）。此前 **1.5.16**（11-24）：多步回合新增**实时步骤清单**——agent 用 `update_steps` 记步骤时，状态行显示 `N/M steps`（含跳过 / 失败数）并展开最多七步的清单，全部完成自动收起；新增 **`-r` / `--resume`** 作为 `--conversation` 的短别名，`agy -r <id>` 直接续指定会话；**开始发现 `~/.agents/skills` 里的跨工具 Agent Skills**（进 `/skills`、`/` 补全与 agent 回合，同名时 `~/.gemini` 优先）；Auto 模式放宽——文件在**版本受控仓库内**（Git / Jujutsu / Mercurial）、或改动**只增不改**（新建、追加、插入而不覆盖既有行）时，工作区外的写与改不再逐次询问；状态行把**思考与每个工具的耗时分开计时**，`/usage`、`/quota` 这类调用在长回合里会**定期刷新额度**，全屏模式把提示栏钉在终端底部。修 macOS SSH keychain 登录、`agy acp` 的 subagent 提示词、Remote Control 语音听写。前一版 **1.5.15**（11-23）：`/context` 容量区新增**自动压缩阈值**一行，`AGY_CLI_AUTO_COMPACT_OVERRIDE` 支持贴 token 数、`800K` / `0.5M` 简写或 `80%` 百分比，覆盖所有符合条件的模型；`/model` 里 **Orchestrator 的 Planner 与 Executor 默认思考档改为 `high`**（此前未设时取该模型家族最高档，如 `xhigh` / `max`），已存的 `orchestrator` 选择不受影响；**本地对话不再只留最近 500 条**，默认全部存在 `~/.gemini/antigravity-cli/conversations`；Remote Control 浏览器视图改项目选择器为按最近排序的平铺列表、队列卡片会点名占住投递的后台任务或 subagent、权限提示加粗目标路径与域名；Tokyo Night 配色提高文字对比度；修 ACP 会话处理、`/config` 渲染告警、`/btw` 侧问等 9 处问题。前一版 **1.5.12**（11-19）：Remote Control 浏览器视图支持**并排分屏**、配 `GEMINI_API_KEY` 时可选用 **Gemini 4 Neon**、大对话的 `/fork` 提速并修一批网络重试与渲染问题；**1.5.11** 加 subagent 标签**拖拽引用**、修 Vim 撤销语义、`agy plugin validate` 支持 `.zip` 与 GitHub URL；**1.5.10**（11-17）给 `--remote-agent` 会话加 **accept-edits** 模式、把 Orchestrator 开放给 Gemini Enterprise 与 ADC 账号。再往前 2026-11-14：`run_workflow` 从灰度转**对所有人开放**——用 CLI 自带的 Python 跑工作流脚本、并发分派 subagent 后汇总，本机不必装 Python；新增 `pluginControls` 托管设置，不用 Gemini Enterprise 的组织也能整体禁插件或关市场；`agy acp` 可当 ACP 服务器、`--remote-agent` 跑远程会话）与 SDK 入口。**11 月新增两处调度层能力**：**Orchestrator** 按任务自动换模型（**11-18 起改为 Neon 规划、Hydrogen 执行**，此前是 Carbon 规划，面向 Pro 与 Ultra），**Dynamic Workflows** 让 agent 先写 Python 脚本、再按脚本确定性地并发/分阶段跑多个 subagent（`/run-workflow`，脚本运行前需用户确认，可保存复用；**1.5.9 起 CLI 侧已对所有人开放，不再限于灰度**）；企业版经 Gemini Enterprise 提供。社区生态：[antigravity-skills](https://github.com/rmyndharis/antigravity-skills)、[配额监控插件](https://github.com/jlcodes99/vscode-antigravity-cockpit) |
| **[TraeCode](https://www.trae.ai/)**（原 TRAE IDE）        | 字节 AI IDE   | 基础版免费，中文指令理解精准度高                       | **已更名为 TraeCode**，IDE 模式与 **SOLO 模式**（AI 主导规划与执行）并存；原先的办公能力已拆分为独立产品 **TraeWork**（AI 原生工作台，网页 / 桌面 / 移动三端，Work / Code / Design 三模式） |
| **[GitHub Copilot](https://github.com/features/copilot)** | 微软 IDE 插件 | 微软生态的智能编码标配                                 |                                                              |
| **[Visual Studio 2026](https://visualstudio.microsoft.com/)** | 微软 IDE      | .NET / C++ 主力 IDE，Fluent UI 重做，性能大幅提升      | **2025-11-11 正式发布**（与 .NET 10 LTS 同期）；**GitHub Copilot 免费内置**（Copilot Free 每月 2,000 次补全 + 50 次高级请求，超出后回落到 IntelliCode）；内置 Profiler Agent、Debugger Agent（自动分析失败单测并给出修复）与 C#/C++ 专用 agent，可装 VS 2022 扩展 |
| **[CodeBuddy](https://codebuddy.cn/)**                    | 腾讯 全栈 IDE | 混元+DeepSeek 双引擎，Plan-Coding-Deploy 三 Agent 协同 |                                                              |

## ADE（Agent-first 开发环境）

这一类是 2026 年新出现的，共同特征是**没有传统编辑器**、以任务（Goal）为单位、原生支持多个 agent 并行。

| 工具 | 厂商 | 特点 | 最新情况 |
| --- | --- | --- | --- |
| **[ZCode](https://z.ai/)** | 智谱 Z.ai | Agent-first 的 ADE，由 GLM 系列驱动 | 国内名 **Z Code**，2025-12-26 首发；**2026-07-02 Z.ai 发布 ADE 版并登顶 Hacker News**；内核已适配 **GLM-5.3-Flash**，**2026-11-23 GLM-5.4 发布当天同步上线**（官方首发伙伴之一）；**2026-12-08 发 4.2.0**：新增**加油包购买**、**Google 官方接口支持并可配置 Gemini 4 模型参数**、**MiniMax M4 与 TokenHub 聚合入口**；用本应用打开的文件会加入当前会话、图片可直接预览；子代理名称写错就地提示且保留名不可用。修复里值得记的：**agent 输出或思考陷入重复**、Windows 卸载与更新前先校验清单（不再误删用户文件）、升级时的数据迁移被中断或损坏也能恢复、**默认模式下改记忆文件前先请求确认**、**工作流脚本只能执行已声明的命令**（伪造请求被拦）、API Key 无效时明确指向配置、SFTP 上传断连不再挂起、超大分支对比自动截断、会话附件上限 8 → 10 个、反馈日志统一脱敏；此前 **2026-12-01 的 4.1.2**：**远程项目支持工作树**并可在设置里统一管理、右侧面板新建标签页时可直接搜索（浏览器 / 文件 / 功能）、文本 / PDF / 视频 / Office 附件**可在右栏直接预览**、MCP 设置新增开关**让同项目会话共用一个进程**、**主智能体选 GLM-5.4 时内置子智能体「默认」档自动组 GLM-5.3-Flash**、浏览器任务可接管本机 Chrome / Edge 并设默认浏览器、目录与「变更」区新增 **Git 菜单可直接提交与推送**、超过 10 页的 PDF 改为**分页按需引用**、大文本预览上限提到 512 KB；同日 **4.0.0**：**GLM-5.4 已上线 Coding Plan 并预置**，补上视觉能力与更强的泛 Coding 能力，插件商店按登录地区展示，工具升级期间旧版继续可用；此前 **3.19.1（11-22）**内置 LibreOffice / Python / Poppler 等常用工具、MCP 服务改异步启动（打开更快）、模型选择菜单可搜索、语音输入支持快捷键、会话中增删的技能实时生效；**3.18.2（11-13）**支持 **Worktree** 并行任务、内置浏览器可点选页面元素直接改本地网页、新增 **Design** 能力；**2026-11-03 的 3.17.2** 上线 Computer Use / Browser Use / Sites 三个官方插件，模型配置新增 Kimi K3.1 Pro、MiniMax M3.1 Flash。支持 BYOK 接入 GPT / Claude / Gemini 等。⚠️ **2026-09-18 就"代码库数据上传"公开致歉并宣布将开源代码库**，企业采用建议等开源后再评估 |
| **[JetBrains Air](https://www.jetbrains.com/air/)** | JetBrains | 把 JetBrains 六个月来围绕 agentic 开发的工作整合成一套产品体系 | **2026-09-22 发布**。含 Air in IDEs（IDE 内插件）、Air Teams（团队云端协作）、Air Governance（原 JetBrains Central，治理与成本）、Air Context（语义索引）、Air Gateway（把终端 agent 接进来）。坚持**多供应商**：可接 Claude Agent、Codex、Copilot、OpenCode、Junie，以及任何实现 **ACP**（Agent Client Protocol，JetBrains 与 Zed 共同制定）的 agent |
| **[Warp](https://www.warp.dev/)** | Warp | 从终端起家的 ADE，配云端编排平台 **Oz** | **2026-04-28 开源**核心产品（65K star），并提出"Open Agentic Development"模式：非技术用户提需求，agent 在公开仓库里实现并提交 PR。Oz 可把 **Claude Code、Codex、Warp Agent 并排跑在同一控制面**（2026-05-19），带跨 harness 持久记忆、自动多 agent 编排、企业级权限与成本上限 |
| **[Emdash](https://github.com/generalaction/emdash)** | 开源（YC W26，MIT） | 桌面端多 agent 编排，用 **git worktree** 给每个 agent 隔离工作目录 | 可接入 **31+ 种 CLI agent**（Claude Code、Codex、Gemini CLI、OpenCode、Cline、Droid 等），支持 SSH 远程跑长任务（6.4K star） |
| **[pi-n](https://github.com/zhexusun10/pi-n/blob/main/README.zh-CN.md)** | 开源（MIT） | 基于 Pi 的本地桌面端 AI 编程工作台。用一个 Pi 编码，也可把任务编译成多个 Pi 并行执行 | [Compile 模式](https://github.com/zhexusun10/pi-n/blob/v2.9.1/README.zh-CN.md#L217-L253) 将关键决策和验收条件写进每个任务。各节点通过 Git 工作区交接代码，默认互不传话。开启 Feedback 后，审查节点可以把问题发回对应节点返工 |

> **为什么必须用 git worktree 隔离**：多个 agent 同时改同一份代码会互相覆盖。给每个 agent 一个独立 worktree（各自一个目录、共享同一份 `.git`），跑完再用 diff 视图挑最优结果合并——这是 2026 年"多 agent 并行"能真正落地的前提，也是 ADE 这个品类成立的技术基础。

> **延伸：ADE 是"编程向的 agent 工作台"**。同一思路用在办公场景，就是 AI 原生工作台——字节 **TraeWork**、腾讯 **WorkBuddy**、月之暗面 **Kimi Work**，形态与 ADE 高度相似，区别只是产物从代码换成了文档、表格与自动化流程。

## Web / 浏览器类

| 工具                                  | 特点                       |
| ----------------------------------- | ------------------------ |
| **[Bolt.new](https://bolt.new/)**   | 浏览器中构建全栈应用，StackBlitz 出品 |
| **[V0 by Vercel](https://v0.dev/)** | 从文本描述生成 React 组件/UI      |
| **[Replit](https://replit.com/)**   | 浏览器端编码、运行、部署一体化          |

## 各工具核心体验

### Grok Build（原 Cursor）

**核心模式**：
- **Agents Window**（2026-12 重写）：主界面，用来并行管几十上百个 agent；已不再依赖 IDE 的 VS Code 内部结构
- **Tab 补全**：编辑时自动建议，按 Tab 接受，与 Copilot 类似但更激进
- **Composer**：多文件同时编辑，AI 理解项目上下文后跨文件生成代码
- **Agent 模式**：自主执行多步操作——读写文件、运行命令、调用 MCP 工具

**适合**：中大型项目的主力开发，需要 AI 深度理解代码库的场景

**注意事项**：付费工具，Pro 版 20 美元/月（Pro+ 60 / Ultra 200 / Teams 40 美元每席）；首次打开项目需建立索引，大型代码库等待较久

### Devin Desktop（原 Windsurf）

**核心模式**：
- **Devin Local**：本地 Agent（Rust 重写），流畅的 AI 对话流，可在对话中逐步修改代码
- **内联编辑**：选中代码后直接用自然语言修改

**适合**：偏好流畅对话体验的开发者，对 AI 编程的"手感"有要求

### TraeCode（原 TRAE IDE）

**核心模式**：
- **IDE 模式**：保留编辑器、终端、调试、Git 传统工作流，你精细掌控每一步
- **SOLO 模式**：AI 主导任务的规划与执行，你只描述需求

**适合**：零成本入门 AI 编程，中文场景优先，需要从需求到预览完整跑通的开发者

**注意事项**：基础版免费，深度绑定豆包大模型；相比 Cursor 功能成熟度略低。

> 如果你的目标**不是写代码**（写方案、做分析、推协作），该用的是同门的 **TraeWork**，而不是 TraeCode 的 SOLO 模式——字节已经把这两条线拆开了。

### GitHub Copilot

**核心模式**：
- **内联建议**：编码时实时补全
- **Copilot Chat**：侧栏对话，支持 @workspace 引用项目上下文
- **Agent 模式**：VS Code 内自主执行多步操作

**适合**：已有 VS Code / JetBrains 工作流，不想换 IDE 的开发者

**注意事项**：需要 GitHub 订阅；作为插件，深度项目理解能力不如 AI 原生 IDE

### CodeBuddy

**核心模式**：
- **Plan Agent**：分析需求，生成开发计划
- **Coding Agent**：按计划逐步实现
- **Deploy Agent**：一键部署

**适合**：腾讯生态用户，想从规划到部署一站式完成的开发者

### ZCode（ADE）

**核心模式**：
- **Goal（目标）**：一次设定多步开发目标，agent 自行规划、改码、跑测试、迭代验证，中途不必逐步确认
- **远程触发**：可从微信、飞书、Telegram 下发任务，高危操作（写敏感目录、提交 Git）仍需桌面端确认
- **BYOK**：界面用 ZCode 的，模型可换成 GPT、Claude、Gemini 或任意 OpenAI 兼容端点

**适合**：愿意放弃传统编辑器、把整个开发流程交给 agent 的开发者和团队

**注意事项**：2026-09-18 就"代码库数据上传"问题公开致歉并承诺开源，**企业采用建议等代码库真正开源后再评估**

### JetBrains Air（ADE）

**核心模式**：
- **多 agent 编排**：在 JetBrains IDE 内指导并验证 agent 的工作，同时跟踪多个项目的会话、改动文件与待推送提交
- **一键接入**：自动发现本机已装的 agent，也可从 agent registry 添加新的
- **多供应商**：不强制使用 JetBrains 自家 Junie，Claude Agent / Codex / Copilot / OpenCode 均可接

**适合**：已在用 IntelliJ IDEA / PyCharm 等 JetBrains IDE，又想上多 agent 协作的开发者与团队

**注意事项**：2026-09-22 才发布，Air Teams 仍处早期访问，云端运行正在分批开放

### Warp（ADE）

**核心模式**：
- **任意 agent 混用**：同一界面里跑 Claude Code、Codex、Warp Agent，可用垂直标签与通知并行管理多个会话
- **本地到云端无缝交接**：终端里起任务，需要长时间跑就交给 Oz 云端继续
- **可配置界面**：从纯终端，到极简 agent 视图（diff + 文件树），再到完整 ADE，同一产品三种形态

**适合**：习惯终端、同时用多个 agent、且需要企业级可观测性的团队

## Web 工具适用场景

| 场景 | 推荐工具 | 理由 |
|------|---------|------|
| 快速出原型/演示 | Bolt.new | 零配置，浏览器直接出全栈应用 |
| UI/前端组件生成 | V0 | 文本描述 → React 组件，设计感强 |
| 线上学习/轻量开发 | Replit | 编码+运行+部署一体化，无需本地环境 |
| 非技术人员做产品 | Bolt.new + Vercel | 自然语言出应用，一键上线 |

> **提示**：Web 工具适合快速验证想法，项目变大后建议导出代码到 Grok Build（原 Cursor）/Claude Code 继续迭代（参考章节十二 Vibe Coding → Spec Coding 切换）。

## IDE 选型对比

| 工具 | 形态 | 免费 | 核心模型 | Agent 能力 | MCP 支持 | 中文体验 | 适用场景 |
|------|------|------|---------|-----------|---------|---------|---------|
| Grok Build（原 Cursor） | AI IDE | 付费 | 多模型可选 | Composer + Agents Window | 支持 | 良 | 专业开发，大型项目 |
| Devin Desktop | AI IDE | 付费 | 多模型可选 | Devin Local | 支持 | 良 | 流畅协作体验 |
| Antigravity | AI IDE | **$0 个人档** | Gemini 4 + Claude | Agent-first；2.0 并行多 agent；`/swarm` 预览 | 支持 | 良 | Google 生态，零成本起步 |
| TraeCode | AI IDE | 基础版免费 | 豆包大模型 | IDE + SOLO 双模式 | 支持 | 优 | 中文优先，零成本入门 |
| Visual Studio 2026 | 传统 IDE | 内置 Copilot Free | GPT-5 / Claude | Profiler / Debugger Agent | 支持 | 优 | .NET / C++ 团队 |
| Copilot | IDE 插件 | 付费 | GPT-5/Claude | Agent 模式 | 支持 | 良 | VS Code/JetBrains 用户 |
| CodeBuddy | 全栈 IDE | — | 混元+DeepSeek | Plan-Code-Deploy | 支持 | 优 | 腾讯生态，全流程 |
| **ZCode** | **ADE** | 免费下载 | GLM-5.4 | Goal 驱动，全流程自主 | 支持 | 优 | 放弃编辑器，把流程交给 agent |
| **JetBrains Air** | **ADE** | 自带订阅可用 | 多供应商 | 多 agent 编排 + 治理 | 支持 | 中 | JetBrains 用户，团队协作 |
| **Warp** | **ADE** | 免费下载 | 多模型可选 | Oz 云端编排，多 harness 并行 | 支持 | 良 | 终端党，多 agent 混用 |

## 选型建议

- **主力开发工具** → **Grok Build（原 Cursor）** 或 **Devin Desktop（原 Windsurf）**：成熟 AI IDE，Agent 能力强，适合日常开发
- **零成本入门** → **TraeCode**（基础免费）+ **Antigravity**（个人档 $0）+ **CodeBuddy**：中文体验好，且都有免费档
- **已有 IDE 不想换** → **GitHub Copilot** / **Visual Studio 2026**：插件或内置形式，无缝集成现有工作流
- **Web 快速原型** → **Bolt.new** / **V0**：浏览器端零配置，秒出原型
- **全栈部署** → **Replit**：编码+运行+部署一体化
- **中文优先 + 国产模型** → **TraeCode** / **CodeBuddy**：中文理解精准，豆包 / 混元深度适配
- **不想逐步操作，只想给一个目标** → **ZCode** / **Warp**：ADE 形态，你出 Goal，agent 跑完整个流程
- **团队要多 agent 并行 + 治理** → **JetBrains Air** / **Warp Oz**：多 agent 编排 + 权限与成本控制
- **办公自动化（不写代码）** → **TraeWork** / **WorkBuddy** / **Kimi Work**：AI 原生工作台，产物是文档、数据与自动化流程

## 从零开始选工具

```
你的情况？
 ├── 已有 VS Code 工作流，不想换 → Copilot 插件
 ├── 愿意尝试新 IDE，追求最强 AI 能力 → Grok Build（原 Cursor）
 ├── 预算有限 / 先体验 → TraeCode（基础免费）/ Antigravity（个人档 $0）
 ├── 只做原型验证，不想装软件 → Bolt.new（浏览器）
 ├── 不想逐步操作，只想给一个目标 → ZCode / Warp（ADE）
 └── 目标不是写代码，而是产出文档 / 数据 → TraeWork / Kimi Work（AI 工作台）

项目变大后？
 ├── Web 工具 → 导出代码 → Grok Build（原 Cursor）/ Claude Code 迭代
 └── 单个 agent 不够用 → 上 ADE（JetBrains Air / Warp Oz）做多 agent 编排

代码必须自托管 / 有合规要求？
 └── 优先开源 ADE（Warp、Emdash）+ 开源权重模型（GLM、Kimi、Qwen）
```

## 相关文章

- **[2026 年 AI IDE 终极对比：Cursor vs Windsurf vs Trae](https://zhuanlan.zhihu.com/p/2020879714030540578)**（原文标题；Windsurf 现名 **Devin Desktop**，TRAE IDE 现名 **TraeCode**）
- **[Cursor 从入门到精通](https://cursor.directory/)**
- **[AI IDE 对比评测](https://www.bilibili.com/video/BV1xx411c7mD/)**
- **[JetBrains Air 官方产品页](https://www.jetbrains.com/air/)**（2026-09-22 发布的 ADE 产品体系）
- **[Warp 官方站](https://www.warp.dev/)**（开源 ADE + Oz 云端 agent 编排）
- **[Emdash](https://github.com/generalaction/emdash)**（开源多 agent 编排，31+ 种 CLI agent）
