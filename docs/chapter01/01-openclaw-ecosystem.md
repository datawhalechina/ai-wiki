# 一、龙虾 Claw 产品系列

[← 返回总览](../index.md) | [下一章：二、Coding Plan →](../chapter02/02-coding-plan.md)

"龙虾"是对开源 AI 智能体 **[OpenClaw](https://openclaw.ai/)**（原名 Clawdbot/Moltbot）的昵称，因其红色机械龙虾图标而得名。它能理解自然语言指令，自主调用电脑工具完成任务，真正实现从"意图"到"执行"的闭环。

**[openclaw/openclaw](https://github.com/openclaw/openclaw)**：396.1K star · 76K fork · TypeScript · MIT 协议 · 每日发版

## OpenClaw 核心能力

- **模型自由**：对接 Claude、GPT、Gemini、DeepSeek、Kimi、Qwen、GLM 等主流模型，也支持 Ollama 本地模型
- **系统操控**：读写文件、运行代码/脚本（可沙盒）、模拟键鼠、操控浏览器
- **多 IM 接入**：WhatsApp、Telegram、Discord、Slack、Signal、iMessage、微信、飞书、QQ
- **持久记忆**：记住用户偏好和上下文，跨会话形成个性化 AI
- **技能系统**：[ClawHub](https://openclaw.ai/) 技能市场（已拆为 **Skills + Plugins** 双结构，并设有[中国官方镜像 mirror-cn.clawhub.com](https://mirror-cn.clawhub.com/)，2026-04 由火山引擎共建）+ 社区 [5400+ Skills](https://github.com/VoltAgent/awesome-openclaw-skills)（54.2K star）
- **多智能体**：可同时运行多个实例协同工作
- **可观测面板**（2026-11 起）：Chat Details 侧栏汇总会话信息、任务进度、PR 与自动化任务，Subagents 面板可只读查看每个 worker 的 transcript
- **Advisor 自查**（实验性，默认关闭）：Agent 干活途中复检进展，发现「重复失败的路径」或「偏离请求」时给出纠正建议。**只建议、不执行工具、不代批**，且每次复查多花一轮模型调用
- **MCP Relay**（可选插件，默认关闭）：让 ChatGPT / Claude 直连 OpenClaw 会话，**不用开公网端口、不必交出 Gateway 密码**；代价是 relay 能读到流经它的内容
- **后台自动化**：cron 任务、定时提醒、后台常驻；2026-11 起支持 **MCP 事件触发**（MCP 服务器上报事件即启任务，需公网 HTTPS 回调）
- **语音能力**：集成 ElevenLabs TTS，支持语音通话
- **伴侣应用（Beta）**：macOS 15+ 菜单栏应用

## 最新动态

| 时间 | 事件 |
|------|------|
| 2026-12-14 | 一天连发两版，**当前 stable v2026.12.11**（12-14 10:47Z，北京时间 18:47；**补丁版**，官方口径 **164 个 PR / 62 个直接提交 / 67 位贡献者**，12-12 的 12.10 由此接替；当日 npm `latest` 指向该版、`beta` 为 2026.12.12-beta.3、`extended-stable` 已前移到 2026.11.33——12-14 实测）：官方定位「聊天、更新、模型与自动化的稳定性」，另修消息投递、插件与沙箱安装。六条值得记——① **群组工具与媒体权限改为跟随本回合的请求者**（WhatsApp / Discord 的语音消息投递也在内），群聊里不再沿用会话属主的权限；② **Gateway 重启不再毁掉在跑的会话**：重启与中断的投递会保住正在用的聊天，已确认的追问与已部分确认的回复都能取回；③ **ACP 编辑器会话补齐问答**：会话里能看到提问与回答、重连后补回排队中的回复，续接对话时按 agent 声明的能力来；④ **更新遵循请求的 Git release tag**，Linux / Windows 上中断后恢复更可靠；⑤ **模型选择接受所选原生或 ACP 运行时给出的 ref** 并保住聊天权限，Doctor 不再改写运行时里合法的模型配置；⑥ **原生 ACP 会话遵守 Codex 的 app 与插件设置**，并在合适时机停掉静默或空转的 agent 进程。Changes 段两条：**Google AI Ultra 的月度剩余额度与重置日**在 Models、Usage 与 `/status` 里可见（聊天上下文面板也给已用量）；**插件 SDK 暴露托管模型的厂商元数据**，Microsoft Foundry 与 Vercel AI Gateway 的能力位据此填报。修复面集中在**沙箱**（新建 Podman 沙箱要拿主机访问须先确认、OpenShell 沙箱要求 0.1.5 以上、新装先建可信工作目录、远程沙箱工作区上传成功后不再误报失败、内联 SSH 凭证会被标记）、**MCP**（按客户端分别授权、代理请求及时取消、走 MCP bridge 的 CLI 运行时恢复 GitHub 访问）与**工具安全**（收紧模型复核边界、Doctor 修过的安全二进制只接受 stdin、安全审计对齐真实的工具与插件权限）。同日另发 **extended-stable 2026.11.33**（LTS 渠道，12-14 04:02Z，北京时间 12:02；**接替 12-06 的 2026.10.35**，基线从 10 月线换成**签名的 2026.11.13**，官方未给规模数字）：LTS 线一次跨月重定基线，累积了 2026.10.34 以来的 Gateway 与插件改进，八条 Highlight——① **更新更安全**：可定时自动更新、先拿待更新版本演练、中断的包 / 源码更新不必从头再来；② **会话恢复**：Gateway 重启后保住首轮回复与已存的子代理结果，排队追问在发布后能续上；③ **Gateway 恢复**：反复启动失败期间要求 webhook 提供方稍后重试；④ **ClawHub agent 模板**：凭一份 `CLAW.md` 清单把可信包加成 agent，自带技能与可中断的安装对话；⑤ **OpenClaw ID**：串联属主设备、经 ID 隧道接入节点，并在 Access 里审批连接；⑥ **浏览器接管**：从 Control UI 接管 agent 的浏览器而不打断它的工作；⑦ **对话控制**：可实时插话纠正、编辑排队中的消息、草稿跨重启保留；⑧ **Gateway 服务安装**：Linux 可指定 XDG 配置目录或不同写法的 home 路径，Windows 重跑安装器会保留已配端口。分发只含核心 npm 包、官方 npm 插件与 Gateway Docker 镜像，**不含原生应用** |
| 2026-12-12 | 一天连发两版，**当日 stable v2026.12.10**（12-12 03:48Z，北京时间 11:48；**小补丁**，官方口径 **8 个 in-range PR**、基线剔除 12.9 的 0 个 PR；当日 npm `latest` 指向 12.10、`beta` 为 2026.12.12-beta.1、`extended-stable` 仍为 2026.10.35）：**整版只为接 GPT-6.3 Astra**——① 捆绑的 Codex 运行时升到 **0.177.3**，会识别 Astra，用 ChatGPT 订阅跑 Astra 时不再报「needs a newer Codex」；② 新增 **`/think persistent`** 持久推理档，在 Codex 与直连 Responses API 上给 Astra 一个贯穿工具调用、压缩与回放的 24 小时期限；③ **上下文两档可切**：Astra 以 272K 起、可切到 1M，XHigh 与 Max 不必再手动 override；④ **不再发不支持的档位**：模型或账号没开 Ultrafast 时就不提供、也不发送（从 6.2 迁来的会话会把已存的 Ultrafast 选择就地停掉）；⑤ 显式给音频选 Astra 时录音直接走 Astra，不再送去会拒收的接口；⑥ GPT-6 及之后模型在直连 OpenAI 路由上套用官方推荐的并行工具调用与低 verbosity 默认值，Chat Completions 开 JSON Schema 结构化输出，ClawRouter 保留 reasoning 与图像输入。**前一版 v2026.12.9**（12-11 21:59Z，北京时间 12-12 05:59；**大版本**，官方口径 **2,752 个 commit / 1,745 个 PR / 201 位贡献者**）：四条工作流改进 + 一次压缩机制换血——① **本地 app 页与常驻 portal**：把已有的本地 Web 工具 / 看板开成正式 OpenClaw 页面，带固定侧栏入口、可选 Gateway 重启后自动重开（OpenClaw 不代启底层应用、也不保存它的状态）；② **等命令时可插话**：等可中断的本地 / 沙箱命令、子任务或 computer wait 期间能发新指令而不必杀掉正在跑的命令（远程节点与不可中断的调用不在范围内）；③ **装完插件自动续跑**：在 Control UI 推荐卡片里装完插件或完成 MCP 登录后接着跑原请求，而不是停在回执；④ **worker 的提问就地弹出**：被委派的 worker 需要回答或手动操作时，提示出现在发起方聊天框上方，答完即续、不用切会话；⑤ **压缩改为「九段式任务状态检查点」**：内置会话压缩不再反复缩短旧摘要，改为维护带有限长原话引用与历史指针的结构化检查点；同时**移除**退役的压缩设置（默认 / 按 agent 的压缩设置、`contextLimits.postCompactionMaxChars`、provider 端压缩参数、旧插件压缩导出与注册助手），升级需跑 `openclaw doctor --fix`，且 **Doctor 改过的配置不会因回滚代码而自动撤销**（12-14 由 2026.12.11 接替） |
| 2026-12-11 | 发版 **v2026.12.8**（12-10 21:49Z，北京时间 12-11 05:49；**补丁版**，官方口径 **115 个 PR / 29 个直接提交 / 37 位贡献者 / 150 个 commit**，12-10 的 12.7 由此接替；当日 npm `latest` 指向该版、`beta` 为 2026.12.9-beta.3、`extended-stable` 仍为 2026.10.35）：官方定位「原生 App、更新、模型与 Web UI 的可靠性与稳定性」，顺带收安全、消息、插件与自动化的尾巴。六条值得记——① **Control UI 不再整页卡死**：升到 stable Solid 2.0.5，修聊天标签页吃满 CPU 并掉 Gateway 连接的故障；Gateway 重连时正在保存的附件不再丢或卡住，同账号同 Gateway 的提交按序排队、恢复后原路发出；缺 token 的提示不再让你跑 Doctor 生成，改指在跑 OpenClaw 的机器上执行 `openclaw dashboard` 取一次性登录链接；② **升级链路**：Linux 上 npm 壳升级撞到「替换用的 Gateway 正持启动维护租约」时 Doctor 改为等自己这台 Gateway 的启动维护（仍拒别的更新与无关持有者）；老 CLI 升级时已退役的 heartbeat 设置自动迁移，明确关掉的间隔保持关闭；Windows 备份不再因运行中的 Codex runtime 攥着可再生文件 `codex-home/.sqlite-maintenance.lock` 报 `EBUSY`；③ **安全三条硬变化**：Gateway 的助手媒体与元数据读取**拒收查询串 `?token=` 凭证**（依赖它的外部客户端 / 存下的 URL 从此拿 401，须改 `Authorization: Bearer` 头或带作用域的 `mediaTicket`）；用 `/pair`、`/pair qr` 生成手机配对码要求 `operator.admin`；可信代理中含 `@` 的身份改为**大小写不敏感**匹配（不含 `@` 的仍区分大小写，故意用大小写区分的部署需查白名单）；④ **模型侧**：Gemini 原生 GenerateContent、Vertex 与 Interactions 路由在 **deferred 工具调用**及其他 record 形状的工具入参上不再剥掉 open-record schema——此前会传成空参数或报 `MALFORMED_FUNCTION_CALL`（严格 CLI 与代理路由仍保留受限的 schema 投影）；已完成回合的 Codex app-server 历史不再留在工具元数据里，反复开跑不会把解码后的对话副本越堆越多；⑤ **自动化**：定时任务经 Code Mode `agents.run()` 取回子结果并以 `NO_REPLY` 收尾时，不再把子代理的原话发到聊天、也不再拿它当运行摘要；Gateway 重启把 cron 提醒拖过 3 小时投递上限时不再播报到聊天（结果仍存进会话历史并记迟到原因，Run now 照旧立即投递）；⑥ **原生 App 与体验**：iOS 在显式断开 Gateway 后不再接力排后台刷新，视频首帧与缩略图缓存成对复用，长会话里图片尺寸提示与 @ 头像缓存各自加了上限；大段会话发现、用量查询与反复的 cron 列表过滤改用结构化尺寸估算，压掉 Gateway 的 CPU 与临时内存 |
| 2026-12-10 | 发版 **v2026.12.7**（12-09 23:57Z，北京时间 12-10 07:57；**补丁版**，官方口径 **178 个 PR / 29 个直接提交 / 50 位贡献者 / 209 个 commit**，12-09 的 12.6 由此接替，12-11 由 2026.12.8 接替；当日 npm `latest` 指向该版、`beta` 为 2026.12.9-beta.2、`extended-stable` 仍为 2026.10.35）：官方定位「更新、消息、模型与自动化四条链路的可靠性」，另有安全、Web UI、插件与原生 App 修复。值得记的六条——① **捆绑的 Codex 从 0.174.0 升到 0.175.0**（app-server 与 ACP 依赖覆写同步前移）；② **Gateway 起不来的一类新故障**：SQLite 3.55 把健康的 agent 库因 FTS5 隐藏列类型误判成 schema drift，连带 Doctor 跳过迁移；③ **自动化「假成功」**：定时与会内自动化在「无待跑后台命令 / 无运行时占用 / 无子任务」时 yield 会提前结束并报成功，现留在同一回合继续干活；一次性定时任务的**重试截止时间**也不再因 Gateway 重启而丢失；④ **Google AI Ultra / Gemini 订阅体验**：iOS / Android App 内自动完成 Google AI Ultra 登录（含连远端 Gateway 时，不必再手抄 loopback 回调地址），月度额度耗尽时不再做无意义的同模型重试，OAuth access token 过期后订阅模型不再从选择器里消失；⑤ **安全**：核心与捆绑插件的 Undici 统一升到 8.14.1，并修 `NO_PROXY` 选中的直连 HTTPS 请求忽略私有 CA 的问题；⑥ **Linux 装机与 Windows 引导**：systemd 用户服务不再因 `HOME` 与 systemd 对同一目录的软链写法不同（如 Fedora Atomic 上的 `/var/home` 与 `/home`）而拒绝自己刚写的 unit 文件；Windows 上装了 Git 但还没装 Node 时，安装器改为用 PowerShell 解析检出路径，不再提前退出 |
| 2026-12-09 | 发版 **v2026.12.6**（12-09 05:44Z；**小版本**，官方口径 **3,422 个 PR / 127 个直接提交 / 217 位贡献者 / 5,134 个 commit**，12-08 的 12.5 由此接替，12-10 由 2026.12.7 接替；当日 npm `latest` 与 `beta` 同时指向该版、`extended-stable` 仍为 2026.10.35）：官方定位「稳定性、效率与日常体验」，覆盖对话与长任务、记忆、自动化、消息、模型支持、集成与 Web UI，并继续加固安全。值得记的六条——① **Claude CLI 边跑边收图**：本地 Claude CLI 回合进行中发的图（含纯图消息）当场交给它，不再等回合结束；装了 `before_agent_run` 钩子或不允许插话时才排队，且不打断正在跑的工具；② **Claude 提示缓存回补**：Anthropic 与 Bedrock 的回放把 think 块留在早前工具调用之前（Haiku 4.5 / Sonnet 4.5 / Opus 4.1 / 3.x），带工具的会话不再整段丢缓存，`anthropicModelDropThinkingBlocks` 仍接受但已不生效；③ **`openclaw status` 能读 Claude CLI 订阅用量**：按需读当下的 access token，既不复制也不刷新 refresh token；④ **记忆与知识库**：Knowledge 可直接从邮件学，记忆检索覆盖更多 embedding 路线，**不可信来源的写入仍打「不可信」标记**；⑤ **会话邀请扩到「Gateway 已知用户」**：创建者 / 管理员可把已知的人以 `read` / `suggest` / `send` 邀进会话，上限由角色上的 `sessions.others: "invited"` 与 `maxInvitedAccess` 收口，受邀方的工具、权限、文件与进程限制贯穿排队输入、定时任务、子会话与重启，命令审批回到会话创建者；⑥ **入门与排障更省事**：macOS 首次运行把「本地 / 远程」选择放到欢迎页、AI 登录与本地模型合并成一个选择器；在任何提示里贴 `explain error:` + 错误行即可拿到可能原因与一步安全建议（离线可走 `openclaw setup --explain-error '<error>'`）。另有 Doctor 修复面扩大、更新链路与 Gateway 重启在 Linux / macOS / Windows 更稳、Docker 镜像与 npm 包瘦身 |
| 2026-12-08 | 发版 **v2026.12.5**（12-08 10:31Z；**补丁版**，官方口径 **58 个 in-range PR**、未给贡献者数，另注 v2026.12.4 基线剔除 1 个 PR #200801；12-09 由 2026.12.6 接替；当日 npm `latest` 指向该版、`beta` 为 2026.12.6-beta.3、`extended-stable` 仍为 2026.10.35）：八条 Highlight 依旧落在可靠性与权限边界——① **Gateway 证书续期不再断连**：替换链尚未生效、已过期或不适合作服务器认证时，继续用上一张可用证书对外服务（承接 12.4 的同名改动）；② **工具权限跟随会话**：直连 Gateway 的请求、MCP Apps、ACP agent 与电话工具一律按使用它们的会话 / agent 策略执行，要求沙箱的会话不会落到配对设备上；③ **WhatsApp 遵守会话与发送者限额**：排队消息尊重「发送者已被移除」、群媒体遵守会话规则，**agent 的表情回应不能用来批准请求**；④ **重置会话即撤销公开分享**：已有公开链接不再共享被重置的会话；⑤ **Claude CLI 超时不再重跑工具**：已经起过工具调用的超时回合不再回退到另一个模型把命令重跑一遍；⑥ **macOS Gateway 能从卡死退出中重启**（旧进程卡在关闭阶段时服务可自恢复）；⑦ **Linux 重装保留 Gateway**：从第二个 npm prefix 重跑安装不再把正在跑的 Gateway 停掉；⑧ **长会话上下文更可靠**：上下文引擎保持活跃回合可见，并可在工具调用之间请求压缩。修复集中在权限与路由——诊断包会脱敏凭据参数、备份恢复停在目标目录内、子会话在请求方结束后不再被迟到消息重开、Workboard 收尾保留有未提交改动的 workspace、Gateway 未就绪时工具调用返回可重试响应、Discord / Slack / 飞书按目标与会话绑定路由（飞书评论命令绑定发送者、群消息送达指定 agent）；模型侧修 **量化版 DeepSeek V4.1 Flash 在工具调用间保留推理**、Responses replay 保持工具结果与原调用配对、Google Code Mode 从首轮即可用 |
| 2026-12-07 | 发版 **v2026.12.4**（12-07 00:27Z；**补丁版**，官方口径 **161 个 in-range PR**、未给贡献者数，另注 v2026.12.3 基线剔除 1 个 PR #211718；当日 npm `latest` 指向该版、`beta` 为 2026.12.6-beta.2、`extended-stable` 仍为 2026.10.35；12-08 由 2026.12.5 接替）：八条 Highlight 全落在可靠性与权限边界——① **共享会话的重启恢复收紧**：原请求者身份未保存、而他人已加入同一会话时，被中断的工作不再以会话属主权限续跑；② **模型权限扩到对话之外**：Talk、转写、媒体生成一律按调用者的模型策略执行，且不会因为策略里没有白名单就把已配置的非对话模型挡掉；③ **重启保留已受理的工作**：已确认的追问在其启动被重启打断后仍保留，父会话重启后子结果仍可取回；④ **仓库型任务可下发到配对设备与云 worker**：被选中的 worker 先检出所请求的分支 / tag / commit 再开跑；⑤ **Gateway 证书续期不断连**：不完整或不匹配的续期不再替换掉可用的证书链；⑥ **Claude / Codex 的 ACP 会话更稳**：插件清理不再破坏启动、已保存的 Claude 会话可重开、Claude 回复在工具调用后能流完且不重发此前进度；⑦ **对话与视觉分设的 Ollama 服务器按配置生效**：钉住视觉模型时沿用该服务器的凭证，纯文本对话模型也照常；⑧ **Linux 重装保留 Gateway 设置**（含无人值守安装，此前故意停掉的 Gateway 仍保持离线）。Changes 段三条：WebChat 在等后台命令时提供 **Send now**；媒体模型列表只显示示例而非完整目录（agent 用你指定的模型，被 provider 拒时先问再换）；**捆绑 Codex app-server 升至 0.174.0** |
| 2026-12-06 | 发版 **extended-stable 2026.10.35**（LTS 渠道，**接替 11-26 的 2026.10.34**，12-14 由 **2026.11.33** 接替；12-06 00:11Z，官方口径 **272 个 in-range PR**，范围为 `v2026.10.34` 至 `de59408`；当日 npm `latest` 仍为 2026.12.3、`beta` 为 2026.12.6-beta.1）：纯可靠性补丁，官方明确「这一版聚焦稳定性与安全修复，而非新功能」。五组 Highlight——① **更新链路不再自己打断自己**：Doctor 在更新中途校验时不再重启 Gateway，改过协议、或用 Tailscale Serve / Funnel 的健康实例也能通过校验；② **会话**：子代理结果回来时保留用户已选的模型（此前会被切走）、排队的 Codex 追问改走订阅通道、ACP 断连后能补回完整回复；③ **渠道**：老客户端版本退役时 WhatsApp 保持连接、纯文本 Slack 线程回复能投递给正在跑的回合、Telegram 恢复 ACP 实时回复；④ **模型选择**：`/model` 可切到已发现的 native 模型、目录刷新时续期即将过期的 OpenAI 登录、单个 provider 配置不全时目录仍可用；⑤ **控制台 UI**：历史加载中发消息不再卡住空闲会话、空闲标签页不再反复拉模型、重载会丢弃未保存的文件编辑前先提示。修复面里值得记的：**agent 进度播报做了一轮安全加固**、Gateway 自动重启后上报崩溃并保留数据库续启、清理孤儿 Gateway / Codex 进程、**Bedrock 上的长 Claude 会话**、Chat Completions 不再发空工具列表、Ollama 命名空间与多模态图像保留、Codex 后台 worker 漏发/重发追问、飞书长消息期间 Gateway 保持响应、WSL2 下 Chrome 下载恢复、记忆大导入时 wiki 搜索不卡。分发只含核心 npm 包与 Gateway Docker 镜像，**不含原生应用** |
| 2026-12-05 | 发版 **v2026.12.3**（12-05 02:39Z；**补丁版**，官方未给 PR / 贡献者数，12-07 由 2026.12.4 接替；截至当日 npm `latest` 指向该版、`beta` 为 2026.12.6-beta.1）：三条值得记——① **Talk 接上 Gemini 4**：对话可选用 **Gemini 4 Live**，并可选择「根据摄像头看到的内容作答」，或选 **Gemini 4 Live Translate** 直接把对方语音译成你设定的语言（不给助手回复）；**Google Talk 的默认模型未变**；② **插件安装加一道闸**：被中断的安装，在其能力未获批准前**不允许加载**；③ **模型故障转移不再重复跑命令**——工具调用卡住时可换备用模型、CLI 模型续不上时可再换一个、撞到限速后不重跑已执行的命令。另有两条行为改动：`Stop` 改为**只作用于正在跑的回合**（无聊天来源时也生效，并报告停了什么，已排队但未被该回合接受的消息保留）；**部分重置改为显式开关**——新数据库挡住整库重置时默认选「取消」，无人值守要用 `--allow-partial` 才会只重置兼容部分。修复集中在权限与连接（一次性授权只覆盖单次 Codex MCP 调用、被撤销的 MCP relay 授权立即失效、Telegram 交互按触发者权限判定）、ACP / 长对话重开后的历史恢复、Slack 与飞书**线程内追问仍落回同一会话**，以及 Windows 从旧 npm 装的 Gateway 可被 `doctor` 救回 |
| 2026-12-03 | 发版 **v2026.12.2**（12-03 20:44Z；**补丁版**，官方定位「聚焦更新、长对话、记忆与模型登录的可靠性」，另修 Web UI、自动化与安全；官方口径 **65 个 PR / 43 个直接提交 / 38 位贡献者**；当日 npm `latest` 与 `beta` 均指向该版）：值得记的四条——① **Google Antigravity 进模型选择器**：把它的独立 ACP 运行时放进 Gateway 主机的 `PATH`、配好 helper 与登录方式并登录后刷新 Models 即可用，普通工具权限仍走 OpenClaw 自己的审批（部分固定选项的提示仍需交互式 Antigravity 客户端）；② **Gemini 4 Neon / Carbon 可以用 Gemini API Key 跑**，不再只认 Google AI Ultra——套餐请求失败时会回落到已配的 Key，按 Key 走的量按 Gemini API 价计费并在 Usage 里显示；③ **MiniMax Music 3.0 接入**（API Key 与 OAuth 两条路都行），但 **Music 2.6 仍是默认**、要手动选；官方同时**停掉了音乐 API 的免费档**（免费模型 ID 还挂在列表里），付费访问只对既有付费用户开放；④ **Z.AI 侧修正**：Coding Plan 识别、GLM-5.4 的思考设置与上下文上限处理，并为 Standard API 补上 **GLM-5.3-FlashX / GLM-5.3-FlashX-Legal**。另有两条体验改动：**没配模型时直接打开 Settings → Models**（目录刷新失败保留上一份清单并给重试），**长对话在小上下文模型上不再直接报超限**——改为多摘要一部分旧对话、保留待发消息后继续（固定提示词或待发内容本身过长时仍会失败）。同期 `extended-stable` 仍为 **2026.10.34**（12-06 由 2026.10.35 接替） |
| 2026-12-02 | 发版 **v2026.12.1**（12-02 05:55Z，**月更大版本**；官方口径 **3,184 个 PR / 280 个直接提交 / 180 位贡献者**，release body 折算写作 3,466 commits；当日 npm `latest` 与 `beta` 均指向该版）：三条 Highlight 都是能力线——① **Code Mode 提速多步任务**：agent 不再每做完一步就停下来思考，改为把若干动作合并成一串连续执行，官方称同样的任务更快、更省 token，既有的审批与权限照旧生效；长命令跑着的时候仍可插话 Steering、只读步骤做完后可由兜底模型接手收尾、长时间无输出的命令改走自己的超时；② **Tool Search 按需取工具说明**：接的插件再多也不再把全部指令塞进每条消息的上下文，改为按当前任务只查需要的那几条（本地 Ollama 仍默认直挂 `web_search` / `web_fetch` / `memory_search` / `memory_get`；长网页与分页结果改用模型完整的结果预算，不再卡在 20,000 字符）；③ **Templates 预制 agent**：把某个 agent 的指令、技能、插件与定时任务打包成可分享的起点，**不含聊天记录、记忆与凭证**，入口在 **Customize > Templates**；`openclaw templates add ./my-template` 可不重启 Gateway 装本地模板，任意 agent 菜单里的 **Share** 能把现有 agent 转成模板，也能用 `create-template` 从一句描述起草 |
| 2026-12-01 | 发版 **v2026.11.13**（12-01 01:34Z；**补丁版**，官方定位「聚焦模型、更新、消息与 Web UI 的可靠性，另修自动化、插件、记忆、原生应用与安全」；官方口径 **511 个 PR / 193 个直接提交 / 54 位贡献者**）：值得记的几条——① **`zai/glm-5.4` 进入模型目录**，并成为**新建 Z.AI Coding Plan 配置时的默认模型**（GLM-5.4 的 per-token API 仍未开放，走的是套餐通道）；② **Google 图像生成的默认档换成 Nano Banana 2.1**（`google/gemini-nano-banana-2.1`，最多 14 张参考图、支持 `1:4` / `4:1` / `1:8` / `8:1` 全景比例与 1K / 2K / 4K 输出）；③ **Gemini 经 ClawRouter 时改用原生推理**，不再靠提示词把思考和答案包进文本标签；④ **Claude CLI 会话的展示与状态大面积修正**——带图回复不再重复旁白、工具前的说明不再被当成正文、重载后工具调用不再显示 Outcome unknown、`show_widget` 画布块在实时与历史里都保留、跨会话发消息时不再整段重写提示缓存；⑤ **`openclaw status --usage` 与 Usage 视图**开始显示按积分计费的 z.ai GLM Coding Plan 的 **5 小时 / 每周额度池**；⑥ 安装与更新侧：非交互脚本下载插件失败不再反问本地副本、`install-cli.sh --prefix` 装第二份 CLI 不再重启并替换正在运行的默认 Gateway、Docker 开原生 TLS 时健康检查不再把存活 Gateway 判为不健康、低内存机器在下载依赖前就停下并给 glibc 预编译包路径 |
| 2026-11-29 | 发版 **v2026.11.12**（11-29 05:53Z；当日 npm `latest` 已指向该版、GitHub release 也带完整正文，但官方 releases 页与仓库 CHANGELOG 索引尚未收录，且正文未给出 PR / 贡献者数，故此处不记规模数字）：八条 Highlight 全是可靠性与一致性——① **并发提问不丢答案**：agent 干活时再发一条，先前那条的答复仍会在新回复之后补上，不再被顶掉；② **复用的 Codex worker 跨轮不串台**：上一轮的迟到通知不会提前终结新一轮；③ **加密消息**：Matrix 在 Gateway 重启后能送出首条加密消息，WhatsApp 解不出附件时不再整体停摆；④ **Gateway 更新健康检查支持 Tailscale Serve / Funnel 暴露**；⑤ **更新后重启不再自锁**：更新器先把状态存储交接出去，再拉起 Gateway 激活，不会卡在更新器自己的锁上；⑥ **Git 更新更保守**：能从 9.37 升级途中捕获旧数据库，并拒绝把不完整的备份提交当成可恢复备份；⑦ **Linux 升级被中断后 doctor 能收尾**，且不抢运行中 Gateway 的锁；⑧ **定时任务如实上报**：模型只打印了工具调用、并未真的执行时，不再报成功。Changes 段两条：**GPT-6.1 Terra 进入官方支持，并走原生 OpenAI 路由**；Git 安装可经官方更新器切回 npm 包。Fixes 覆盖凭证与网络边界（IMAP From 与发件白名单比对、assistant 媒体 URL 的凭证限制、特殊用途 IPv6 目标一律拒、设备配对不出授权 scope）、信任代理 CA 透传与 Slack 事件路由、会话归档与跨 agent 删除后的 worker 回收、聊天重试如实上报、Code Mode 在回合结束时取消挂起的提问与密钥请求、以及 ClawRouter 在某模型被限流时保住其余健康路由 |
| 2026-11-29 | 发版 **v2026.11.11**（11-29 00:48Z；**补丁版**，官方定位「聚焦更新、备份、模型与消息的可靠性，另修记忆、技能、原生应用、Web UI、插件与安全」；官方口径 **100 个 PR / 34 个直接提交 / 40 位贡献者**，release body 折算写作 134 commits）：值得记的几条——① **Docker Compose 部署的行为变更**：CLI 的配置与 channel 命令在 Gateway 运行时也能执行（改为共享 Gateway 的 process namespace，靠它校验状态写入的归属），**自维护 compose 服务的用户要照着把 process namespace 也共享出去**；② **Linux 引导**加 `--install-daemon` 时先探测 user-systemd，不可用就直接提示改用 `--skip-daemon`，不再先改配置、建工作区、跑完 `--reset` 才失败；③ **Web UI** 修拖文件落在内嵌 widget / HTML 预览 / PDF 预览上不挂载、模型提供商页闪配置提示、浏览器 Talk 的静音解锁片段卡住导致没声音；④ **Doctor 与更新**：全文检索索引陈旧时备份/恢复不再失败、取消托管 Doctor 不再留孤儿进程、从旧打包版升级（未记录 update driver）后的修复不再报错、原地更新后清理残留 runtime 目录；⑤ **安全**：`openclaw secrets apply` 做 provider key 迁移时不再误删另一账号唯一的明文凭证（改为告警）、`zsh` 带 `-O` / `+O` 时 shell 审批不再认错目标脚本、`commands.ownerAllowFrom` 里的已验证 owner 在 Discord / Telegram / Google Chat / X / Slack 上拿到与 Control UI 一致的操作员权限；⑥ **模型侧**：llama.cpp 发现改认 llama-server 的新默认端口 **9931**（旧原生构建与 8080 端口的 Docker 仍可手填 URL），并把 Google **12-01 重路由**的 `gemini-2.5-pro` / `gemini-2.5-flash` 标为 deprecated，配置里用到时 `openclaw doctor` 会告警（已存的 refs / 兜底 / 会话钉住仍照常工作） |
| 2026-11-26 | 发版 **extended-stable 2026.10.34**（LTS 渠道，**接替 11-18 的 2026.10.33**，12-06 由 2026.10.35 接替；11-26 01:37Z，官方口径 **129 个 in-range PR**）：首次把 **GPT-6.2 Astra / Sol** 接进 LTS 线——OpenAI 与 ClawRouter 两条路由都可选，并在 API Key 与 Sign in with ChatGPT 的 Responses 路由上启用 system-prompt 缓存；**停止提供已退役的 MiniMax M2**（配置里显式选了 M2 的要换模型），PDF 文本抽取改用 MiniMax-M3。另修更新时数据库读写冲突导致 Gateway 离线、Windows 更新回滚后服务恢复、Telegram 轮询 ID 重置、Discord 断网后多账号重连等。分发只含核心 npm 包、官方 npm 插件与 Gateway Docker 镜像，**不含原生应用** |
| 2026-11-25 | 发版 **v2026.11.10**（11-25 05:42Z；11-29 起已被 11.11 / 11.12 接替；官方口径 **7,671 个 PR / 349 位贡献者**，是 11 月这轮里第一个**带新功能**的版本）：三条 Highlight 都是能力线——① **Deep Research 默认开启**：在聊天里让它跨多个网页与本地文档做调研，产出带引用的报告；来源互相矛盾时**并排引原文**、证据缺失处单列 `Unresolved`，可以挂本地文件或 URL 一起查；跑起来能走开，被中断的任务**跨 Gateway 重启续跑**，报告留 7 天，另有 Google 托管研究引擎可作可选项在插件设置里开；② **Knowledge（需手动开，`plugins.slots.memory` 设为 `"knowledge"`）**：把散落的对话、会议、笔记、文件织成一份**关联的本地 Markdown vault**（人 / 项目 / 决策 + 出处摘录），在 Control UI 里可按关键词、别名、日期检索并沿项目 Timeline 回溯；改开即热重载、不重启 Gateway，也不动已有的 `memory-core` 数据；修订 / 撤回 / 合并都留本地 Git 检查点可回看；可选自动召回**先从 shadow 模式起**（只看命中不落库，但要留意 shadow 模式下关键词打分会把消息与候选片段发给所配的 Decision provider）；③ **浏览器接管**：agent 控的标签页撞上登录墙、2FA、验证码或敏感表单时，点 **Take control** 暂停点击与输入、自己做完再 Release，**5 分钟无输入自动交回**，长任务不必中止也不丢页面状态。另有几处结构性变化：Web UI 改版（聊天活动时间线、命令面板、Dashboards 画廊、Settings 重设，Labs 里新增 **Agent Templates** 与 **OpenClaw ID 远程访问**）；自动更新可选 **Hourly / Daily / Weekly / 自定义 cron**（按 Gateway 主机时区，改完不用重启）；启动期数据库迁移改为**拷贝到私有 shadow 副本、校验完整性与行数后原子切换**，旧代留作回退；捆绑 Codex app-server 升到 **0.172.0** |
| 2026-11-25 | 发版 **v2026.11.9**（11-25 00:47Z，**补丁版、无新功能**）：修的主要是会话与连接层——Anthropic 与 OpenAI Responses 两侧的**派生会话（Advisor 评审、`/btw` 追问）不再自己写提示缓存检查点**、改为复用父会话的缓存前缀（此前每轮都要重算整段提示）；调用 `web_search` 等 Tool Search 目录工具的回合，在**拒绝 assistant 预填**的 OpenAI 兼容端点上不再整轮失败；后台 Claude CLI 用订阅 token 时不再报 secret 文件描述符不可用；headed Chrome 里截后台标签页不再超时并堵住后续截图；ACP 排队回复不再被截断；自托管 web 工具端点**跨每一跳都钉在原主机名**，跳到别的主机直接拒。捆绑 Codex app-server **0.172.0** |
| 2026-11-24 | 发版 **v2026.11.8**（11-25 起已被 11.10 接替；11-24 11:54Z；官方口径 **228 个 in-range PR**，**维护版、无新功能**）：六条 Highlight 全落在稳定性与安全——① **隐私与安全**：Signal 的「一次性查看」附件不再进入 agent 输入、拦截工作区的 Azure 跳转、反射回来的 ClawHub 凭证打码、Windows 命令拒绝换行注入；② **对话连续性**：Claude CLI 历史与热追问能穿过重置、消息工具回复、兜底与 ACP 进程重启；③ **答复不丢**：Telegram 草稿被中断、推理与工具调用中断、steering 打断之后都能交出最终答复，不再拿模型提示顶掉子答复或重复回复；④ **自动化**：静默运行与空清单运行正确收尾，编辑过的任务保留其原始会话，定时任务拿到独立的暂存与投递历史；⑤ **升级更轻**：不再反复复制数据库、回收旧 runtime 与快照、备份慢时仍保留完整的 SQLite 恢复捕获；⑥ **模型与鉴权**：可刷新的 OAuth 模型保持可用、等待对端刷新、网络中断时不丢 MCP 登录、恢复 worker 本地的模型切换与 ChatGPT 版本协商。Changes 段标明这是「修复合集」。⚠️ 该版本同时挂出二十余条 **doctor 兼容记录，最早移除日均为 2026-11-29**（状态与配置归属、channel 别名、MCP `connectionTimeoutMs` / `requestTimeoutMs` 别名、`agents.defaults.model`、TTS 顶层归属等），升级前先跑 `openclaw doctor` 按迁移指引改。当时 `beta` 标签为 **2026.11.10-beta.3**；11-25 稳定版落地后 `beta` 曾与 `latest` 同指 **2026.11.10**，11-29 两者分别为 **2026.12.1-beta.2** 与 **2026.11.12** |
| 2026-11-23 | 发版 **v2026.11.7**（11-24 起已被 11.8 接替；11-23 01:33Z；官方口径 **390 个 PR**）：六条 Highlight 全是可靠性，**没有新功能**。① **会话恢复**——Gateway 重启后接回被中断的回复与子任务结果，不再丢掉未完成的工作；② **自动化可自愈**——失败可由所属会话修复，并把「已恢复 / 主动跳过」与真失败区分开；③ **更新更顺**——Git 与 npm 更新能穿过 schema 变更、数据库繁忙与保留的恢复状态，不会在新版本启动前后停住；④ **Gateway 保持响应**——慢文件系统、大恢复包、页面提取期间，聊天与就绪检查不卡；⑤ **浏览器配对**——用短码在 Gateway 主机上批准另一台浏览器，等待审批时给明确指引；⑥ **ChatGPT 目录直连**——新上架的订阅模型不必等 OpenClaw 再发版，登录发现也与 npm 解耦。Changes 段里再列了 **#175837 那三条破坏性 SDK 变更**（与 11.5 同一 PR），从 11.5 以下升上来的自研 harness / 插件仍要先读迁移说明；捆绑 Codex runtime 由 0.169.0 升到 **0.170.0**（ACP 仍 2.2.2），另支持用已存的 Deepgram / ElevenLabs / Mistral Key 做实时转写。`beta` 标签为 **2026.11.10-beta.2** |
| 2026-11-19 | 发版 **v2026.11.6**（11-23 起已被 11.7 接替；**386 个 PR / 157 位贡献者**、48 个直接提交的补丁版）：从安装、Web UI、消息、记忆、技能、原生应用到模型提供商全链修复，**没有新功能**。三条会改变行为的要留意：① **shell 审批口径收紧**——macOS / Linux 上原本自动执行的一部分命令，现在按现有策略弹审批或被直接拒（安全修复）；② **默认日志迁到所选状态目录**，用独立状态目录的 Gateway，外部日志收集器要改路径或改用 `openclaw logs`（已存在的日志文件不迁移，显式配置的路径不变）；③ **Git 更新默认不再构建 TypeScript 声明**，要 `.d.ts` 得设 `OPENCLAW_RUN_NODE_SKIP_DTS_BUILD=0` 恢复。修复里值得记的两条：**直接更新技能时会把 API Key 引用静默替换成明文**（现在拒绝该请求）、**Doctor 与更新迁移把 API 路由和 Claude / Gemini CLI 路由错误合并**（影响计费与兜底）。另修 macOS / Linux 全新安装请求 beta 却静默装成 stable、清理误删被指定保留的工作区、Discord 附件下载继承私有网络权限、浏览器快照暴露已填密码与一次性卡号安全码等。捆绑 Codex 升到 **0.169.0**、Grok OAuth 代理升到 **1.0.13**；同期 `beta` 标签已是 **2026.11.10-beta.1** |
| 2026-11-18 | 发版 **extended-stable 2026.10.33**（LTS 渠道，**接替 2026.9.37**，11-26 由 2026.10.34 接替；当天 stable 仍是 11.5，次日由 11.6 接替）：官方定位「10 月底的产品 + 关键安全更新 + 可靠性/性能修复」，兼容性基线锁在 **11.4**。七条 Highlight 里值得记的是四条——① **长会话与大库的内存上限**：聊天、内存导出、Doctor 修复与 Gateway 启动的导出/恢复都改成有界工作量，减少 OOM；② **中断更新可自愈**（执行器挂掉后 Gateway 不再永久离线）；③ **回复跨重启存活**（保留原始提示、补回 Telegram / WhatsApp / Signal 的丢失回复）；④ **共享会话隐私收紧**（Side chat 只对查看者可见、内部模型提示不进展示输出、压缩摘要里的凭证会被脱敏）。另有自动化可响应轮询条件与 MCP 事件、技能改为按需检索而不再全量进 prompt、可导入 Claude Code / Codex 的既有 transcript。分发范围只含核心 npm 包、官方 npm 插件与 Gateway Docker 镜像，**不含原生应用** |
| 2026-11-17 | 发版 **v2026.11.5**（11-17 起为 stable / npm `latest`，已被 11.6 接替；距 11.4 仅 1 天）：官方口径 **351 个 PR**。七条 Highlight 里六条仍是可靠性（跨 Gateway 重启保留排队消息与最终落库、Doctor / Gateway 启动失败**自动回滚**已激活的更新、Telegram 消息内渲染交互组件、大库内存索引重建与 embedding 批次错误恢复、主账号不再阻断 Claude CLI 兜底、设备文件夹在默认运行时可选、二进制附件不再串成乱码提示词），但**夹了一条破坏性变更**——第三方 harness 必须在宿主 `runAttempt` 回调内注册按会话键管理的活跃运行并保留清理函数，插件 RPC 处理器要把 `chatAbortControllers` / `chatQueuedTurns` 换成经授权的 Gateway 方法派发，start-owner 观察改用 `startDeadlineAtMs`（原 `expiresAtMs`）。自研 harness / 插件的用户升级前先读这条 |
| 2026-11-16 | 发版 **v2026.11.4**（11-17 前为 stable，已被 11.5 接替；距 11.3 仅 6 天）：**纯稳定性版，Highlight 无一条新功能**。六组问题各归一处——① **大会话内存**：大 transcript 裁剪、分页内存导出与 Doctor 修复不再打爆 worker 内存；② **大库启动**：插件及其服务提前到 orphan 扫描之前拉起，扫描活跃恢复候选时不再连带加载无关的历史会话摘要；③ **回复可靠性**：跨 Gateway 重启保留未答提示、WhatsApp 最终回复不被无关重载吃掉、Signal 重连不再跳过缓冲消息；④ **会话隐私**：Side chat 只对通过认证的查看者可见，配对节点的照片与截图恢复默认私密，内部模型提示投影不再混入展示输出；⑤ **升级安全**：新版 CLI 不会把共享数据库迁移到超出旧 Gateway 守护进程支持的版本，同时允许互不相关的安装库各自独立；⑥ **Safe Files**：工作区被替换后拒绝旧编辑器的过期保存，不再覆盖新工作区里的文件。另修 PostgreSQL 不再强制关闭 `synchronous_commit`、委托式管理变更需显式授权并在每次落地前复核 |
| 2026-11-10 | 发版 **v2026.11.3**（11-16 前为 stable，现已被 11.4 / 11.5 接替）：**安全修复版**，官方口径 **56 个 PR / 36 位贡献者**，明确「无新配置项或新功能」。主修凭证外泄——缓存与复用的插件结果按连接凭证隔离、其他插件的传输钩子锁回该 provider 源站、Firecrawl/Exa/Tavily 的 Key 不再跨凭据混用、Signal 守护进程与内置语言服务器不再继承 Gateway 密钥；另修工作区传输证书校验（空指纹时保留已存证书）、必需沙箱下图片预览只留在允许目录、更新中断后 Gateway 停在停止状态、慢存储上的备份超时。同渠道另有 extended-stable **2026.9.37** |
| 2026-11-08 | 发版 **v2026.11.2**：纯修复版，115 个 PR、64 位贡献者，主攻隐私与信任边界（配置密钥不再写入本地审计历史、LSP 输出不再进日志、沙箱搜索只认可信 provider）、账号安全的投递重试、Gateway 可用性与更新自愈。**无新功能**，但修复了从 2026.10.10 升级时卡在「database is locked」的问题 |
| 2026-11-03 | 发版 **v2026.10.10**（功能版，结束 5 个 beta）：官方口径 **3,028 个 PR / 454 位贡献者**。新增 Chat Details 侧栏、实验性 **Advisor**、Browser Talk 分离语音、跨机文件夹、可选 **MCP Relay** 插件、MCP 事件触发自动化 |
| 2026-09-19 | 发版 v2026.9.5；另有 extended-stable 渠道 v2026.7.35（09-21），面向求稳的生产用户（现 extended-stable 为 **2026.11.33**，11-18 接替 2026.9.37、11-26 由 2026.10.34 接班、12-06 由 2026.10.35 接班、12-14 由 2026.11.33 接班——基线同时从 10 月线换到 2026.11.13） |
| 2026-08-31 | 发布 **OpenClaw 2.0**（v2026.8.1）：官方口径 **987 位贡献者、16,977 个 PR**，约合项目历史 PR 总量的一半 |
| 2026-07-08 | 项目转入 **[OpenClaw Foundation](https://openclaw.ai/blog/introducing-openclaw-foundation)**，成为美国 501(c)(3) 非营利组织，**协议保持 MIT**；OpenAI 为主要捐赠方 |
| 2026-05-10 | 发版 v2026.5.10-beta.2，保持每日发版节奏 |
| 2026-03-07 | **ClawCon** 线下聚会在纽约举办，社区展示开放生态 |
| 2026-02-15 | 创始人 **Peter Steinberger 加入 OpenAI**，项目仍以开源形式继续 |
| 2026-01-30 | TechCrunch 报道：OpenClaw AI 助手开始构建社交网络 **Moltbook** |
| 2025-11-24 | 项目创建，仅 6 个月达到 370K star |

## 国内"龙虾"产品矩阵

2026 年 3 月起，国内厂商密集推出 Claw 类产品，从最初的 6 款扩至 12 款以上。纳入本表的**必须是能给出厂商官方入口的产品**：

| 产品 | 厂商 | 端形态 | 模型 | 定位 |
|------|------|--------|------|------|
| **[OpenClaw](https://openclaw.ai/)** | 开源社区 | 本地/云端 | 任意模型 | 开源旗舰，396.1K star，"海纳百川" |
| **[AutoClaw（澳龙）](https://autoglm.z.ai/autoclaw/)** | 智谱 AI | **本地**（Win/macOS 一键安装，约 1 分钟） | **完全开放**（推荐 DeepSeek/Kimi/MiniMax/GLM） | 2026-03-10 上线，国内首个真·一键安装本地版；预置 50+ Skills；内置 Pony-Alpha-2（内测代号）；一键接入飞书 |
| **[KimiClaw](https://www.kimi.com/bot)** | 月之暗面 | 云端（另有桌面版 / 安卓托管） | Kimi 系（默认 K2.6，可切 K3） | 一键云部署，40GB 云存储；一键部署需 **Allegretto 及以上**会员 |
| **[MaxClaw](https://agent.minimaxi.com/activity/max-claw)** | MiniMax | 云端 | MiniMax 系（M3 / M2.7） | 10 秒部署、50GB 云存储；语音/音乐能力强 |
| **[ArkClaw](https://console.volcengine.com/ark/region:ark+cn-beijing/experience/claw)** | 火山引擎（字节） | 云端 SaaS | 豆包系 + 多家第三方 | 已推出**企业版**（席位制，单次 ≥5 席、最多 1000 席） |
| **[QClaw](https://qclaw.qq.com/)** | 腾讯（电脑管家团队） | **本地**（PC） | 混元系 | **V2 已支持最多 3 个 Agent 并行** + 智能连接器（腾讯文档/腾讯会议/金山文档/Notion/邮箱）+ 龙虾管家安全沙箱 |
| **[小艺Claw](https://xiaoyi.huawei.com/)** | 华为 | **手机 / 平板 / PC** | openPangu-2.0-Pro、DeepSeek V4、MiniMax M3 可切换 | 2026-06-25 起对 **HarmonyOS 5.0+ 全机型开放**；500+ Skills；套餐 49 元（1000 点）/ 199 元（6000 点） |
| **[JVSClaw](https://jvs.wuying.aliyun.com/)** | 阿里云（无影团队） | 云端（Web / iOS） | 多模型 | 2026-03 品牌独立，运行在 **ClawSpace 沙箱**；另有 JVS Computer / JVS Mobile 两条 B 端线 |
| **[DuMate（搭子）](https://dumate.baidu.com/)** | 百度智能云 | **PC + 移动端** | 文心系 | 2026-03-17 AI DAY 发布、03-22 全量上线；已发布 15 个行业套件；本地沙箱 + 权限分级 |
| **Xiaomi miclaw** | 小米 | **手机**（另有手表版） | MiMo | 2026-03 起**邀请制封测**，仅小米 17 系列等机型，走 OTA 推送，**无公开下载页**（入口在小米社区 miclaw 圈子）；官方自述为国内首个手机端类 OpenClaw 应用 |
| **[LobsterAI（有道龙虾）](https://lobsterai.youdao.com/)** | 网易有道 | **PC 桌面**（可 NAS 部署） | 模型自由 | 国内首个 **100% 开源**桌面级办公 Agent；2026-09-16 发布 **2.0**，兼容 OpenClaw 2.0，新增 Sites / Teams |
| **[AstronClaw](https://agent.xfyun.cn/astron-claw)** | 科大讯飞 | 云端 SaaS | 星火 X2 + MiniMax / Kimi / GLM 可切换 | 2026-03-12 上线；10000+ skills；沙箱隔离；支持企微/钉钉/飞书 |

**同样值得关注但未列入主表**：

| 产品 | 厂商 | 说明 |
|------|------|------|
| **HiClaw** | 阿里云（Higress 团队） | **Apache 2.0 开源的团队版**，Manager–Worker 架构 + Matrix 通信，与 JVSClaw **分属不同团队** |
| **纳米Work**（原 360 安全龙虾） | 360 | 2026-07-28 由「360 安全龙虾」整体升级而来，PC 客户端 + 硬件 Box，主打安全与多智能体 |
| **UniClaw** | 中国联通 | 2026-04-28 发布，含 UniClaw Box / U 盘随身版；**注意是联通，不是腾讯** |
| **Mavis** | MiniMax | **不是 MaxClaw 改名**——它是 MiniMax Agent 于 2026-05 升级并更名而来，主打 Agent Teams（Leader/Worker/Verifier 三角色协作），与 MaxClaw 并列存在 |

> ⚠️ **厂商标注易错点**（社区文章常见错误，引用前请核对）
> 1. **AutoClaw = 智谱 AI**（不是字节跳动），中文名「澳龙」。
> 2. **UniClaw = 中国联通**（不是腾讯）。
> 3. **JVSClaw / HiClaw / CoPaw 同属阿里云但分属不同团队**（无影 / Higress / 通义），不要笼统写成「阿里云 JVSClaw」。
> 4. **MaxClaw ≠ Mavis**：前者是云端 Claw 托管服务，后者是 MiniMax Agent 更名后的多智能体平台，同名混淆极常见。
> 5. **AutoClaw 的模型是完全开放的**，支持接入任意模型的 Coding Plan 或 API，并非只能跑 GLM（早期资料常见此误）。
> 6. **KimiClaw 的官方入口是 `kimi.com/bot`**，而非各种第三方「kimi-claw.com」类站点。

## 按端形态选型

| 端形态 | 代表产品 | 适合谁 |
|--------|---------|--------|
| **本地（PC）** | OpenClaw、AutoClaw、QClaw、LobsterAI | 在意数据不出本机、要操控本地文件与软件 |
| **云端** | KimiClaw、MaxClaw、ArkClaw、JVSClaw、AstronClaw | 想零部署开箱即用、要 7×24 常驻 |
| **手机 / 平板** | 小艺Claw、Xiaomi miclaw | 随时随地下派任务，受机型限制较多 |
| **跨端** | DuMate（PC + 移动）、小艺Claw（三端） | 桌面与移动都要覆盖 |

## 重点产品能力对照

| 维度 | OpenClaw | AutoClaw | KimiClaw | MaxClaw | ArkClaw | QClaw |
|------|---------|---------|---------|---------|---------|------|
| 开源 | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 模型自由度 | 任意模型 | **任意模型的 Coding Plan / API** | Kimi 系列 | MiniMax 系列 | 豆包系 | 混元系列 |
| Skills 市场 | ClawHub + 5400+ | 50+ 预置 | ClawHub 可用 | — | — | — |
| 本地部署 | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| 多 IM 支持 | 10+ | 飞书等 | 多通道 | — | — | 企业 IM |
| 语音 | ElevenLabs | — | — | 原生语音 | — | — |
| 企业版 | — | — | — | — | ✅ 席位制 | — |
| 社区规模 | 396.1K star | — | — | — | — | — |
| 发版节奏 | 每日 | — | — | — | — | — |

## OpenClaw 周边生态

除上述厂商产品外，社区还涌现了丰富的周边工具：

| 项目 | 领域 | 亮点 |
|------|------|------|
| **[claw-code](https://github.com/ultraworkers/claw-code)**（194.6K star） | Rust 重写 | "史上最快突破 100K star"，Rust 高性能版本 |
| **[NVIDIA NemoClaw](https://github.com/NVIDIA/NemoClaw)**（23.2K star） | 安全沙盒 | NVIDIA OpenShell 安全容器运行 OpenClaw |
| **[ClawX](https://github.com/ValueCell-ai/ClawX)**（7.6K star） | 桌面 GUI | 图形界面版，[中文站 clawx.com.cn](https://clawx.com.cn) |
| **[AutoResearchClaw](https://github.com/aiming-lab/AutoResearchClaw)**（15.1K star） | 科研自动化 | 从想法到论文全自动 |
| **[ClawWork](https://github.com/HKUDS/ClawWork)**（8.6K star） | 自动化工作 | "11 小时赚 $15K" |
| **[ClawTeam](https://github.com/HKUDS/ClawTeam)**（5.6K star） | 群体智能 | 多 Agent 集群全自动协作 |
| **[clawpanel](https://github.com/qingchencloud/clawpanel)**（2.9K star） | 管理面板 | 多引擎管理，Tauri 桌面应用，11 种语言 |
| **[汉化版](https://github.com/1186258278/OpenClawChineseTranslation)**（3.8K star） | 中文本地化 | CLI + Dashboard 全中文，含搭建教程 |

## 选型建议

- **追求最大自由度 + 社区生态** → **OpenClaw**：开源、396.1K star、每日迭代、任意模型、5400+ Skills
- **想低门槛在本地跑起来** → **AutoClaw（澳龙）**：一键安装、预置 50+ Skills、**模型完全开放**（可接任意模型的 Coding Plan，不绑定 GLM）
- **数据不出本机、要开源可控** → **LobsterAI（有道龙虾）**：100% 开源桌面 Agent，可 NAS 部署
- **不想装东西，开箱即用** → **KimiClaw**（`kimi.com/bot`）/ **MaxClaw** / **JVSClaw**：云端一键部署
- **手机上下派任务** → **小艺Claw**（HarmonyOS 全机型）/ **Xiaomi miclaw**（小米机型且为邀请制）
- **企业采购、要席位管理** → **ArkClaw 企业版**（火山引擎）/ **HiClaw**（阿里云开源团队版）
- **模型绑定但集成度高** → 对应厂商的 Claw 产品：KimiClaw / MaxClaw / ArkClaw / QClaw / AstronClaw
- **需要高性能** → **claw-code**（Rust 版）
- **需要桌面体验** → **ClawX** / **clawpanel**

## 相关文章

- [OpenClaw 全攻略](https://developer.aliyun.com/article/1719048)
- [中美 OpenClaw 发展对比](https://www.163.com/dy/article/KOBC9MBE05568W0A.html)
