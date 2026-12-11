# 四、CLI 种类

[← 上一章：三、三方模型（API）](../chapter03/03-model-api.md) | [返回总览](../index.md) | [下一章：五、好用的 Skill →](../chapter05/05-skills.md)

CLI（命令行界面）AI 工具是终端中的 AI 编程助手，支持自然语言驱动开发全流程。

**提示**：开源 CLI 工具生态还在快速演进，建议关注各工具的插件体系和 MCP 集成能力。

## 主流 AI CLI 工具

| 工具                                                         | 厂商      | 特点                                                         |
| ------------------------------------------------------------ | --------- | ------------------------------------------------------------ |
| **[Claude Code](https://code.claude.com/docs/zh-CN/overview)** | Anthropic | 终端级深度编码助手，最新 **2.1.345**（2026-12-10 22:04Z；GitHub 标 Latest 且**跳过 2.1.342–2.1.344**；当日 npm `latest` 仍停在 2.1.341、`next` 指向 2.1.345、`stable` 仍为 2.1.332——**GitHub Latest 与 npm `latest` 反向脱钩**，判「当前 stable」以 GitHub Latest 为准）：以工作流续跑与企业登录为主，另有一批卡死修复——① **失败的工作流能接着跑**：在 `/workflows` 里按 `p` 恢复失败或被手动停掉的工作流，**已完成的 agent 不重跑**；② **企业登录两条新路**：`/login` 新增 **Workforce Identity（Vertex AI）**与 **Microsoft Entra ID（Foundry）**，替代原先各自准备 gcloud / az 凭证；在 Anthropic Enterprise Admin Console 里管理的组织，上线前须先在 IdP 登记以 `/gateway-sign-in/callback` 结尾的回调地址，否则成员登不上；③ **托管设置补两把锁**：`permissions.webFetchAllowRulesSkipAsk` 让 Claude 对白名单站点取数时不再逐次询问，`sandbox.allowManagedExcludedCommandsOnly` 把「能把命令排除出沙箱」的权力收到管理员手里；④ **安全触发的自动换模型**：被系统标记为「密码学分析」的消息会自动降档——**Fable 5.2 切 Fable 5.1、Opus 5.5 切 Opus 5**；⑤ **观测面**：钩子能拿到 `model` 与 `context_window.context_window_size`；OpenTelemetry 新增跨厂商同名的 `canonical_model`、每请求成本与上下文大小，以及插件加载失败事件；⑥ **命令改名**：`/release-notes` 改为 **`/changelog`**（列出「上次更新以来」的新内容并可搜索，旧名仍可用），`claude login` / `claude logout` 改为提示 `claude auth login` / `claude auth logout`；⑦ **全屏选择**：支持 Shift+点击定起点与终点来选文本，不必拖选。修复里值得记的：**Node 18 / 20 上 `npm install` 会装成 6 月的 2.1.197**（现不锁版本即装当前版）；MCP 工具太大撑爆单请求时会话长期卡在「Prompt is too long」；改完 MCP 配置后服务器仍被跳过最长 15 分钟、电脑休眠唤醒后本地 MCP 长调用超时；macOS / Linux 上停本地 MCP 服务器时**误杀无关进程**；`claude purge` 在 `~/.claude/projects` 是软链时假报成功（现退 1 并列出要手删的内容）。另有一条**破坏性变更**：托管 `sandbox` 设置里带非法值时（自 2.1.283 起一直被忽略）现在会生效，可能限制命令甚至拦住启动，`claude doctor` 会列出大部分此类取值。前一版 **2.1.341**（2026-12-09 20:25Z；GitHub 标 Latest，当日 **npm `latest` / `next` 均已回到 2.1.341**、`stable` dist-tag 仍停在 2.1.332——那次「npm 落后 GitHub 四天」的脱钩当日收束，次日又反向脱钩）：以围堵长尾故障为主，只开了一个新口子——① **新增 `customHeadersHelper`**：给模型请求追加 HTTP 头的命令钩子，专门服务「需要短期 token」的网关；② **修 2.1.340 的 Vertex 回归**：凭证文件指向自家 token 服务时请求被拒，可设 `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` 指定主机；③ **修 `"defaultMode": "default"` 却以 auto 模式起会话**（现按 manual 起）；④ **大图与压缩的连锁故障**：会话里多张大图会让压缩失败、读大量大文件后出现「Autocompact is thrashing」，图片还会被悄悄丢掉；⑤ **内存与卡死**：一轮内反复编辑大文件会涨 GB 级内存，`claude doctor` / `claude update` / `/status` / 插件安装在 npm 或 git 无响应时曾挂 10 分钟，展开超大 diff 或改上千个被 `FileChanged` 钩子盯着的文件会冻住；⑥ **后台会话**：重启后会重放首条提示或某个工具调用、macOS 注销后丢登录与网络、把会话转后台后已结束的子代理收不到消息；⑦ **不再误伤**：macOS 上 `pkill` 曾连带结束桌面端其他会话，`settings.json` 曾覆盖别的程序写的改动。前一版 **2.1.340**（2026-12-08 22:05Z）：企业托管面补强 + 一批交互修复——① **推理档可由管理员锁死**：托管设置新增 `lockedEffortLevel`，组织内统一钉死 effort 档；② **Vertex AI 组织改走 Google 登录**：在 Anthropic Enterprise Admin Console 里管理的组织，`/login` 用 Google 账号登录替代各自的 gcloud 凭证（Bedrock / Vertex / Foundry 上也补回 `/logout`）；③ **Gateway 加两道闸**：`managed.require_loaded_settings` 直接拒绝「未加载本组织设置」的请求，审计事件补上登录者与每次请求的 IP / UA；④ **提前告警 Claude Desktop 的弃用项**：`chatTabEnabled` 等四项设置 2026-12-17 起 Claude Desktop 不再接受，Gateway 启动时给警告；⑤ **失败不再静默**：组织配的插件装不上、`claude -p` 存不下转录、托管设置里 `maxEffortLevel` / `forceLoginMethod` 写错，都会明说。修复里值得记的：**2.1.339 的回归——部分插件被一次升级关掉**、打字时连粘两次丢内容且非英文字符乱码、**Code Mode 抢在作答前关掉提问与权限提示**、Code Mode 读写文件超 20 秒即中断（现放宽到 5 分钟）、**跑 `pkill` / `kill` 会把桌面端或自己会话带崩**、`claude respawn --all` 重放已执行过的 shell 命令、`~/.claude.json` 含非法值导致崩溃、`NODE_OPTIONS` 带 `--inspect` 起不来、远程 MCP 慢回复后工具长期不可用、Apple 芯片 Mac 上的 Intel（x64）Linux 容器崩溃、窄窗口展示长文件时冻住。前一版 **2.1.339**（12-07 21:23Z，跳过 2.1.338）：小补丁 + 一批交互修复——① **Haiku 5.5 进 `/model`**（Bedrock / Vertex / Foundry 三家托管云也能选）；② **换账号 / 换组织继续对话前先弹窗**——可退出、重新登录，或「在新副本里继续」，并给「不再询问」与 `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` 关掉；③ **Code Mode 接上远程能力**：Remote Control、`/background`、`/fork` 都可用，Remote Control 里能看运行中命令的实时输出；④ **auto 模式的内置安全检查即将下线**，直连或过网关、拿不到服务端替代检查的会话会收到警告（并说明届时「改工具输入的钩子」会怎么变）；⑤ mod 侧 `$.model.complete` / `$.model.stream` 补上 messages、tools 与 `from`（从缓存的 prefix 续一段对话）。修复里值得记的：**刚保存过 / 正在跑工作流 / 会话就在其中的 worktree 仍被删掉**、Edit 把 CRLF 与 LF 混排文件的每个行尾都改写、连接中断时已显示的半截回复消失、**停顿或 resume 后首条消息被发两次且计两次用量**、`/btw` 之后下一条消息把整段对话重新计费（改为跟 `promptCacheTtl`）、定时任务在 resume 后漏跑一次且 `*/11`、`*/55` 这类分钟表多跑、加密 home 目录下长路径项目不保存会话、**权限提示里粘 / 说 / 打的中日韩文字丢失**、Ctrl+C / Ctrl+D 在权限提示、MCP 表单与 `claude setup-token` 里按不动（连按两次现在会取消或退出）、菜单与列表刚打开时忽略按键与点击、满屏会话里 Page Up 跳过消息、滚轮滚动指针不在上面的面板。前一版 **2.1.337**（2026-12-04 19:25Z）：以小补丁为主——① **终端内可直接装插件**：`/plugin install <git address>`，粘贴 `git@`、`https://` 或 `owner/repo` 形式的地址即可安装并立刻使用；② **技能可以「后台跑」**：Desktop、云会话与 Remote Control 里正在执行的技能可一键转后台（第三方 provider 除外），技能 frontmatter 写 `background: false` 则强制留在对话里；③ **钩子能分辨 MCP 服务器是否「内置」**——MCP 服务器详情新增 `built_in` 字段，Claude Desktop 会给自家那些会跑命令、能控电脑的服务器打上标记，规则可据此放行或拦截；④ mod 侧小幅补齐：面板支持 `overflowY="scroll"`、`ui.key` 可绑无修饰键的组合、`Progress` 有转圈、**`Button` 里能塞 `Box` 与 `Image` 拼成图片卡**、Markdown 里的文件路径可点。修复里值得记的：**压缩后丢 git 分支与状态**（`git status` 慢的仓库尤甚）、多行命令从回复里复制到 shell 模式会带上缩进导致跑不对、**语法高亮关闭时看上千个小 hunk 的长 diff 会冻住**、fork 一个仍在开的会话后 `/loop` 等定时任务**跑两遍**、`git color.ui=always` 时 `/diff` 只显示「No diff content」、`--allowedTools` / `--tools` 里残留旧工具名或裸 `*` 会让启动直接停（2.1.333 引入的回归）。前一版 **2.1.336**（2026-12-03 20:16Z）：① **企业托管面打通**——在 Anthropic Enterprise Admin Console 里管理的组织，现在会把**控制台里配的 hooks 与状态行**下发到 Claude Code（含此前只存在控制台里的钩子），且 **Amazon Bedrock / Mantle / Google Cloud Agent Platform / Microsoft Foundry 四种连接都能配 base URL**，Bedrock 代理还可走 IdP 登录（管理员登记 `/gateway-sign-in/callback` 后跑 `/login`）；`/status` 新增两行说明所选 AWS profile 与登录方式同你自己的 `ANTHROPIC_BASE_URL` 的关系，并新增托管项 **`allowedAdminConsoleOrgUUIDs`**——登录后套用指定组织的设置，且不像 `forceLoginOrgUUID` 那样禁掉 API Key / token；② **`/help` 的命令列表可搜索**，搜索框改为单行输入；③ **桌面版终端（macOS / Linux）里的文件名可点、链接带标签**；④ **Remote Control 能代答同进程 agent 队友的权限询问**；⑤ mod 侧新增 `$.process.open`（挂一个长驻子进程）与 `view.isScrolledBack`（判断全屏转录是否已滚离底部），`claude plugin validate` 对 `bin/` 里带文件的插件给警告（claude.ai 拒收这类插件，`--strict` 直接判失败），自动压缩放弃时会明说一行，Artifact 列表补上「你上次打开它的时间」；另加 `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`（只放宽 Agent SDK 与云会话的后台命令时限，前台不动）与 `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`（无人值守重试时不再让子代理睡到额度重置）。修的是长尾卡顿：**一次编辑改掉上千行会冻住**（超长 diff 改显示行数，`ctrl+o` 看全文）、git 慢或卡住时**退出 worktree 会话会空等最多 10 分钟**、`git status` 极慢的仓库里子代理与 `/clear` **首个请求各等 30 秒**、HTTP MCP 服务器的变更通知曾让工具**迟到最多 25 秒**才出现。前一版 **2.1.335**（12-03 00:17Z）：① **终端里就能把远程 MCP 服务器加成 claude.ai 连接器**（`claude mcp add --web`，付费档）；② 新增 **`/claude-api harness-audit`**——专门扫「为旧模型写的 harness 代码」（循环上限、子代理、上下文管理、注入提醒、会话启动代码）并直接给出 diff 修法，配套的 `prompt-audit` 同时加严（能识别「先问再做」「一律委派」「把早前回答视为已完成」三类指令，并保留模型真正需要的「早停」指引），等于把「换模型要重调脚手架」这件事工具化；③ **新增 `Interrupt` 钩子事件**（回合被打断时触发，并说明是人、另一个会话还是系统打断），`session.stop` 事件补 `source` 与 `via` 两个字段；④ **Tab 补全铺到 `/model`、`/effort`、`/mcp`、`/advisor`、`/tui`、`/color`**，且这些菜单与 `/plugin`、`/config` 里回车即执行所输内容（除非用方向键选行）；⑤ **全屏下点回复或工具行里的文件路径，能直接在聊天右侧打开该文件并定位到行**（需在 git 仓库、窗口 ≥110 列、非 VS Code 环境）；⑥ 云会话可加载仓库 `.claude/skills` 里的插件与 mod；组织网关可经 IdP 从 `/login` 完成登录（支持 SSH 与无显示的 Linux），Linux 桌面补上 `/desktop` 与 `claude --desktop`；⑦ 管理与审计补齐：`/access` 查看账号所在的验证计划（如 Cyber Verification Program）、`claude plugin list --json` 增 `requiredByOrganization`。行为变化两条：**企业管理员关掉「Allow local MCP servers」后本地 MCP 服务器会被停掉**（除非管理员白名单点名）、macOS computer use 换用更新的安全规则（**更多动作被拒、更多应用被收窄权限**）。修复里值得记的：MCP 服务器拿到的五分钟 OAuth token 此前**每次请求都刷新**（改为只用其半衰期）、`~/.claude.json` 在磁盘 I/O 错误或超时时被**重置为默认配置**、`/import` 会毁掉非 UTF-8 保存的 `CLAUDE.md`、`/diff` 在 `diff.suppressBlankEmpty` 打开时漏空行且行号错位、同时起多个 worktree 隔离 agent 报 `failed to read commondir`、`/exit` 在空闲终端里会把另一终端跑过的回合藏起来。前一版 **2.1.334**（12-01）：① **`/model` 加了搜索框**——模型列表超过 25 个时才出现，按名称或模型 ID 匹配，`↓` 直接跳到 `s` 与数字键选择；② **`/code-review` 的 `REVIEW.md` 支持目录级**——本地评审会顺着改动所在目录往上找，不再只认仓库根那一份；③ **`/config` 新增 Auto-compact window 一行**，可直接查看并修改 `/autocompact` 设的窗口大小；④ **mod 面板可占满终端**（`placement: "full"` 配合 `Client` 的 `autoFocus`，按 Esc 退出）；⑤ **`modelPricing` 补齐缓存写入单价**（`cacheWrite5m` / `cacheWrite1h`，Haiku 5.5 另有 `longPrompt`），gateway 的 `pricing.overrides` 同步支持 `cache_write_5m` / `cache_write_1h` / `long_prompt`；⑥ **Gateway 可只校验配置**（`claude gateway --config <file> --check config`，不启动就报错，且启动时先生成管策略问题再连 Postgres）；⑦ Windows on Arm 补上 `/desktop` 与 `claude --desktop`。这一版主要在补 Code Mode 与网关的窟窿：**对不支持关闭思考的模型发「关思考」请求会失败**（改为重发时不带该设置）、Code Mode 脚本的工具调用被算进上下文导致过早压缩、2.1.333 里 Code Mode 子代理跑过 10 分钟就报 `Agent stalled` 且丢掉命令、mTLS 客户端证书一次临时 400 后切到过期或不可用的证书文件、worktree 从错的分支或本地 HEAD 起、以及只剩一个分支还在用的未推提交被丢弃；`/compact` 与自动压缩偶尔把模型草稿留在摘要前面也一并修了。前一版 **2.1.333**（11-30）：① **`/code-review` 支持仓库根目录的 `REVIEW.md`**——本地评审按默认分支上的这份清单走，团队口径不必再写在提示词里；② **可以只停掉一个 agent**——工作流里某个 agent 越跑越偏时掐掉它，其余分支继续推进，不必整条重启；③ **mod（插件）接口一次性铺开一大片**：`$.session.load`（在回合之间续跑 / 清空 / 分叉 / 回退）、`$.fs.remove` / `rename` / `copy` 与带 `ifVersion` 的比较写入、`$.ui.render`（画出可被其他 mod 包裹改写的组件）、`$.model.stream` 与 `$.http.stream`（流式读模型与响应体）、`$.tool.register` 新增只读 / 并发安全 / 破坏性 / 会跑代码等特征位、`ui.key` 事件可拦截提示符上的按键、`$.state.set` 支持 `lasts: "transcript"`（值随续跑、分叉、回退与压缩存活）、`$.session.waitUntil`（`claude -p` 与 SDK 退出前最多等 30 秒），并把 mod 自己产生的事件以 `claude_code.plugin_event` 送进 OpenTelemetry；④ **新增 `session.state` / `session.load` 两类事件**，挂在 `*` 或 `session.*` 上的钩子从此也能听到会话忙闲与续跑切换；⑤ Gateway 对「用户触顶」的 429 补上 `error.details.error_code: spend_limit_reached`。这一版主要在收长尾卡死：**`claude -p` 在 macOS / Linux 上管道读得慢会吞掉成功输出的尾部**（现在最多等 30 秒，仍未读完就告警）、`git status` 极慢时首个提示 / 子代理 / `-p` **会空等 10 分钟**（改为 30 秒后继续）、读大文件 / 大 MCP 结果 / `@` 提及 / `/context` 在 token 计数无响应时卡 10 分钟、HTTP MCP 不提供 GET 流时被代理断开可挂 5 分钟、Linux 上构建反复建删文件导致**内存涨到 GB 级且 CPU 跑满**、`!` 命令在云端与无头会话里读标准输入挂 10 分钟、`asyncRewake` 钩子连续以退出码 2 快速退出会**无限唤醒**（连 8 次即停，可用 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 调）。前一版 **2.1.332**（11-25）：① **MCP 服务器可以带技能了（beta）**——装完在 `/` 菜单里显示为 `server:skill`，与其他来源的技能区分开；② 新增 **`PreSkillShellCommand` 钩子**，能在技能或命令加载时**拒掉其中的内联 shell 命令**（旧版遇到该配置只会在启动时弹个对话框）；③ 多会话场景补了「**Always deliver**」（其他会话压着待投递的消息可强制送达）与一行**常驻页脚**：当会话被标记跑在另一个模型上时提示，直到你用 `/model` 选定为止；④ 观测面上 OpenTelemetry 新增 `assistant_response` 事件，覆盖 `SendUserMessage` / Cowork 消息工具发出的文本；⑤ 启动头开始显示 **Cyber Verification Program 的访问层级**（在用 claude.ai 账号登录且该档适用于当前模型时，跟在模型名旁边）。这一版主要在收稳定性窟窿：**命名管道无人写入时**（如被锁的密钥管理器挂载的 `.env`）Read / `@` 提及 / 压缩会**挂死**，现在 20 秒后失败；**hook 无休止输出**会造成卡死与内存失控，hook 阻断或失败时日志过大还会撑爆上下文（超约 5 万字符改为截断）；**本地 MCP 服务器刷屏 stdout** 会冻住终端且吃掉 Ctrl+C；权限规则或 hook 条件里带多个通配符时对长命令求值会卡住；SSE MCP 的事件流被切断后换端点回来，此前必须手动重连否则所有工具调用都挂。另修三处会误导人的判断：`claude auth login` 在 claude.ai 登录**没能落盘**时仍报「Login successful」（现在退 1 并说明查什么）、反复自动压缩失败后不该结束的回合被「Prompt is too long」掐断、以及把「You've used…」开头的正文字误判成用量超限报错。云侧模型名解析也修了一批：`sonnet` 别名在 Bedrock Mantle 上曾**错解析到 Haiku 4.5**、`opus` 在拒答的网关后面不会顺次降档、`--fallback-model` 里写家族名在 `availableModels` 只放旧版时会被丢掉。前一版 **2.1.331**（11-23）：**Code Mode 扩到四家托管云**（Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 与 AWS 上的 Claude Platform），`claude doctor` 新增 **API 连通性检查段**、插件清单支持 **`optionalDependencies`**；修本地 / WebSocket MCP 返回格式异常时工具调用**卡住最长 30 分钟**、中断的插件更新留半截目录。另预告 **2026-11-30 起**托管 `extraKnownMarketplaces` 里的插件市场默认自动更新，要关需在该条目上设 `"autoUpdate": false`。再前一版 **2.1.330**（11-20）：内置画图 mod **easel**、接上 **Enterprise Admin Console** 组织、`/loop` 最长运行期 **7 天放宽到 30 天**、自托管 runner 增 `--start-dir`，并**把 2.1.329 撤掉的 `max_tokens` 超限自动重试加回来**。Stack Overflow 2026 开发者调查中采用率 **65.5%**，为同类最高（Codex CLI 29.5%），158.3K GitHub 星标 |
| **[Codex CLI](https://openai.com/codex/)**                   | OpenAI    | 最新 **0.177.1**（2026-12-11 05:52Z；从 12-10 19:52Z 起 15 小时内连发 0.176.0 / 0.176.1 / 0.177.0 / 0.177.1 四版，**0.176.1 与 0.177.1 没有 release 正文、按补丁处理**）：0.177 线四条——① **插件有了入口**：Cloud 里用 `/plugins` 搜已装的 ChatGPT 插件，并用自动补全 `@` 引用；② **多线程并存**：对话、侧聊（side chat）与 Command Center 任务之间切换时保留实时输出与编辑器状态；③ **Vim 模式补计数与绑定**：`3w`、`2dd` 这类数字前缀可用，新增 `P`、`X`、`S`；④ **托管网关导出遥测**：OpenTelemetry 信号可复用现有凭证经自建网关送出。0.176 线两条——⑤ **审批默认直接找你**：自动复核不再默认开启，要它回来须显式设 `approvals_reviewer`；⑥ **归档会话可搜可恢复**：Agents 总览里搜归档对话、按 `R` 还原；另可一次粘多张图并在转录分页器里看图，`codex exec --json` 开始上报消息阶段与子代理创建事件，开 `config_tools` 后可改／批准当前会话的 reasoning effort 与子代理上限并存为默认。修复：切线程时不再丢流式回复或把排队输入发错会话、Cloud 会话重连后补回已完成回复与排队输入、拒绝 HTTP / stdio 发现请求的旧 MCP 服务器重新能连、`codex exec review` 在 Git 解析不出评审目标时改为报错退出而不是挂住、OpenBSD 上复制的内容不再消失、项目指令加载放宽到 5 分钟以免慢环境误超时。前一版 **0.175.0**（2026-12-09 01:53Z）：① **Cloud 任务进脚本**——`codex exec --cloud` 非交互跑云任务、续已有 Cloud 线程、结果按 JSON 流式取；配套**移除旧的 `codex cloud` 与 `codex apply`**；② **`/diff` 覆盖整个工作树**：staged / unstaged / untracked 一并算，在子目录里也照旧；③ **宽屏可限宽**：`tui.max_conversation_width` 约束对话与输入框宽度；④ **自定义 provider 的限速可见**：`/status` 显示自建模型服务上报的 rate limit；⑤ 支持 Unicode 快捷键与修饰键组合，Agent Plugins 可在 `plugin.json` 里声明 hooks（走既有审批流）。**破坏性变更**：`-c` / `--config` 标记废弃、只留旧配置键，其余设置须走专用参数或 `config.toml`。修复：WSL 里贴图或图预览卡住 TUI、非 ASCII 键盘布局下 Ctrl+C / Ctrl+D 失效、`--add-dir` 目录在本地会话里丢失、`--approve-for-me` 会带到 `/new` / `/resume` 的新会话、切主题后终端配色不刷新。前一版 **0.174.0**（12-04）：① **云会话进终端**——`codex --cloud` 直接开一个 Cloud 对话、`codex resume --cloud` 重开旧的，`--env <ENV_ID>` 指定环境，终端还会记住你为每个项目选过的环境；② **Agent Command Center 把本地任务与已连接的 Cloud 任务并列展示**，开 `features.tui_workspace` 后可在宽终端里把任务列表停靠在全屏对话旁边并拖拽调宽；③ **`/diff` 在聊天旁并排评审**，点文件引用会整段高亮被引用的行区间，支持的终端还能直接在回复里预览本地 Markdown 图片；④ **推理摘要可选档**——新对话在 `/config` 的 Sessions 下选 Auto / Concise / Detailed / None，OpenAI 模型在终端默认 Auto；⑤ **登录向导铺开**：终端登录默认提供 Google Cloud Vertex AI 与自定义网关的引导，兼容的 HTTPS 网关可从其 `/models` 端点填出模型选择器；⑥ **`/status` 改成分页报告**——实时用量、限速、当前对话已确认的权限分标签展示，单个字段或整份报告都能复制。修了 Cloud 断连后的续接（长对话也能补回漏掉的回复、保住草稿、等历史追上再发排队消息，自动重连失败按 `Ctrl+R`）、只读对话在反复 resume 后仍保持限制、Linux / Windows 沙箱在目录经符号链接或 junction 可达时也照旧执行文件系统限制、`codex exec` 新对话遵循已配的审批策略。前一版 **0.173.0**（12-02）：① **自定义状态行可分左 / 中 / 右对齐或铺满整行**；② **终端 Markdown 渲染补齐三处**——Mermaid 流程图连线的多行标签、行间公式里的带标注 underbrace、单字符上的 `\widetilde`；③ **MCP 连接默认共享**，并兼容要求把 `initialize` 作为首个请求的旧本地服务器；④ **hook 能拦下工具执行**——同步命令与 MCP 工具 hook 支持 `onFailure: "block"`，`PreToolUse` 校验失败即不跑该工具；⑤ 管理员可用 `features.daemon_updates = false`（托管 `requirements.toml` 或本地 MDM 策略）同时禁掉定时与手动守护进程更新；⑥ 未配 `config_server.oauth` 时自动发现配置服务器公布的 OAuth 端点。修了侧栏文件预览在编辑器「整体替换保存」后不刷新、粘贴图片路径后原图被移走即丢附件、Agents 总览不跟随其它客户端刷新 Cloud 线程名 / 状态 / 未读、WebSocket 请求被拒时看不到原因（含请求过大）。前一版 **0.172.0**（11-24）：**Tab 补全斜杠命令参数**（`/mcp lo` 补成 `/mcp login`）；搜索结果与转录里的 **thread 链接可直接打开**，跳到已存对话或嵌套 agent；agent 指挥中心用 **`Shift+Up` / `Shift+Down`** 在任务组之间跳；带缓存工具清单的 **stdio MCP 服务器改为首次工具调用时才启动**（此前启动即拉起，启动更快）；`config.toml` 可为单个 connected app 工具指定**审批复核人**；app-server 客户端在安装 / 登录时可选 **Amazon Bedrock Runtime**。修了 `codex exec resume` 不还原沙箱权限 / 工作目录 / workspace roots、客户端与服务端跨操作系统时远端会话丢可写路径、provider 报错要等流结束才显示（现在还点明撞的是哪条 API 额度上限）、打断父轮会丢掉子 agent 已排队的回复。**捆绑的 `openai-docs` skill 已补 GPT-6.2 Astra / Sol 的迁移指引**（端点选择与工具调用要求）；工程上 **Code Mode 的宿主连接全部改走 gRPC**，`code_mode_host_grpc` 设置废弃。前一版 **0.171.0**（11-20）：**模型目录正式纳入 `gpt-6.2-sol` / `gpt-6.2-astra`，且 Sol 是目录里的默认项**——这是 6.2 发布后官方第一次把默认值写进 release note；**TUI 工作区默认开启**（侧边可搜的文档预览、图片预览、subagent 转录与主对话并排）；非 Vim 输入模式支持自定义 **undo / redo 快捷键**，附件与大段粘贴一起回滚；新增 `codex exec --remote <ADDR>`（在已有 app server 上起或续非交互会话）、`/rc` 与 `/remote`（管本地 remote control、显示设备配对码）、`/statusline`（自选或自写 MCP 状态行）。修了切会话时草稿 / 排队追问 / 中断输入没跟回原线程、改工作目录会丢权限配置、上一轮迟到的完成事件取消新一轮审批，以及 IdP 不发 refresh token 时的企业 MCP 登录。前一版 **0.170.0**（11-18）：TUI 里的实时语音通话改走 **WebRTC 协商**、OpenTelemetry 导出器支持自动刷新的鉴权头、实验性支持「不同环境下的同名 MCP 服务器共存」；修 MCP OAuth 在取消/登录/登出时的凭证竞态、Cloud 会话断流后的自动重连、Windows 沙箱的文件替换与权限保留。默认模型自 0.153.4 起是 **`gpt-6-astra`**，11-17 起 **`gpt-6.2-astra` / `gpt-6.2-sol` 已可通过 `/model` 选用**，**0.171 起模型目录的默认项换成 `gpt-6.2-sol`**（官方原话 default catalog selection）——但「目录默认」不等于已存的配置会被改写，升级后仍建议用 `/model` 确认自己挂在哪一代。客户端默认挂在 **Low 推理档**防额度超支；**0.165 起接入 GCP Vertex AI 作为内置 provider**（`model_provider = "gcp"`），模型目录加入 **`gpt-6.1-terra`**；**GPT-5.5 已于 2026-10-14 从 ChatGPT 登录会话退役**（API 与 API-key 会话不受影响），官方建议把保存的设置与脚本指向 `gpt-6.1-sol`。0.167 新增 agent 指挥中心（`codex agents --no-daemon`）、跨后端切换保留草稿、10 个 `/presets` 槽位；**0.168 把 provider 选择搬进 TUI**（Sessions → Model providers 选默认）、侧栏会话可拖拽缩放（`leader z`）、支持音频附件与动图；**0.169 扩成多标签侧栏、可按名称 / 提示预览 / 工作目录搜索历史任务、终端内增改自定义 provider（SSH 可走 device code）**，并让 `codex exec` 在不可信目录默认关闭项目配置与 MCP（需显式 `--trust`） |
| **[OpenCode](https://opencode.ai/)**                         | 开源      | 231.3K GitHub 星标                                            |
| **[DSH](https://github.com/deepseek-ai/deepseek-harness)**   | DeepSeek  | 291.4K GitHub 星标。开源 Agent 运行时，主打「一切皆插件」——模型、工具、循环、UI 均可替换重组；**当前 `0.2.2-rc`（npm `latest` 与 `next` 均已指向 `0.2.2-rc.5`），仍属开发者预览，官方明示会出现破坏兼容性的变更、不可用于生产**；插件怎么装、索引源加哪个见下文「DSH 插件推荐小结」 |
| **[Pi](https://github.com/earendil-works/pi)**               | Earendil Works | 125.8K GitHub 星标。极简底座——只保留读/写/改文件与跑命令四个工具；支持单会话内跨供应商接力（Claude 做到一半转给 DeepSeek 继续） |
| **[Antigravity CLI](https://antigravity.google/)**           | Google    | 命令名 `agy`，Gemini CLI 的继任者，已全面开放（第三方多标注为 preview，**官方未使用 GA 字样**）。**Gemini CLI 已于 2026-06-18 对免费 / Google AI Pro / Google AI Ultra 用户停止服务**，企业版（Code Assist）不受影响。个人档 **$0/月**，无需信用卡 |
| **[Qoder CLI](https://qoder.com)**                           | Qoder-AI | Agentic Coding Platform，支持 CLI 和 IDE，自主编程模式，CodeReview 能力 |
| **[CodeBuddy](https://codebuddy.cn/)**                       | 腾讯      | 命令行中用自然语言驱动开发全流程                             |

## CLI 模型支持矩阵

CLI 工具最关键的分化点是**能不能换模型**——这直接决定你会不会被单一厂商绑定，以及能否用国内 Coding Plan 降低调用成本：

| 工具 | 默认模型 | 可切换范围 | 自由度 |
|------|---------|-----------|--------|
| **Claude Code** | Anthropic Claude（现役 Opus 5.5） | 原生仅 Anthropic；**可通过 Base URL 指向第三方端点**（阿里云、腾讯云 Coding Plan 均支持此用法） | 中 |
| **Codex CLI** | **`gpt-6.2-sol`**（0.171 起目录默认） | `gpt-6.2-astra`（旗舰，$8/$40）、`gpt-6.1-sol`（复杂编码与 agentic 流程）、`gpt-6.1-terra`（视觉推理 / computer use / 写作）、`gpt-6-sol` / `gpt-6-luna`（存量档位）；另有 GCP Vertex AI 与 Amazon Bedrock 渠道 | 低（仅 OpenAI） |
| **Antigravity CLI** | Gemini 4 系 | Gemini 4 Neon / Argon / Carbon / Hydrogen、3.8 / 3.7 / 3.6 Flash、3.1 Pro，以及 **Claude Sonnet 5.5、Claude Opus 5.5**（官方模型页已把 4.6 两档换成 5.5，gpt-oss-120b 也不再列出）；**1.5.12（11-19）起配 `GEMINI_API_KEY` 也能用 Neon**；1.5.1 起所有 ACP 客户端可用账户全部模型 | 中（**不支持 BYOK**） |
| **OpenCode** | 内置免费模型 | **Go 订阅打包 30 款**：GLM-5.3、Kimi K3、DeepSeek V4.1、MiMo、Qwen3.8、MiniMax M3、Grok 4.7 等 | 极高 |
| **DSH** | 可切换 | 支持**近 40 家**模型提供方，模型/工具/循环/UI 均可替换 | 极高 |
| **Pi** | 可切换 | 多供应商（20+），支持**单会话内跨供应商接力** | 极高 |
| **Qoder CLI** | 多模型 | 多模型支持 | 中 |
| **CodeBuddy** | 混元系 | 混元 + DeepSeek | 低 |

> 💡 **换模型的两种方式**：① 工具内置模型选择器（如 Codex 的 `codex --model gpt-6-sol`）；② 通过 Base URL + API Key 指向第三方端点——这是国内用户把 Claude Code、Cursor 接到 Coding Plan 上的通用做法。

## CLI 工具选型对比

| 工具 | 开源 | 模型灵活度 | MCP 支持 | 社区活跃度 | 学习门槛 | 适用场景 |
|------|------|-----------|---------|-----------|---------|---------|
| Claude Code | 否 | Claude 系列 | 深度集成 | 极高（158.3K star） | 低 | 深度编码、大型项目重构 |
| Codex CLI | 开源 | **`gpt-6.2-sol` 默认，可切 6.2 Astra / 6.1 Sol / 6.1 Terra / Luna** | 支持 | 高 | 低 | OpenAI 生态、多模型切换 |
| OpenCode | 开源 | 多模型自由 | 支持 | 极高（231.3K star） | 中 | 开源优先、社区驱动、自定义工作流 |
| Antigravity CLI | 否 | Gemini + Claude + gpt-oss | 支持 | 中 | 低 | Google 生态、多模态任务、免费档 $0（2026-06 起取代 Gemini CLI） |
| Qoder CLI | 否 | 多模型支持 | 支持 | 中 | 低 | 自主编程、CodeReview、IDE+CLI 双模式 |
| CodeBuddy | 否 | 混元+DeepSeek | 支持 | 中 | 低 | 腾讯生态、全流程开发 |
| DSH | 开源（MIT） | 近 40 家提供方 | 支持 | 高（291.4K star） | 中 | 插件化改造、自定义 agent 运行时（预览版） |
| Pi | 开源（MIT） | 多供应商（20+） | 支持 | 高（125.8K star） | 中 | 极简底座、自建工作流、跨模型接力 |

## 选型建议

- **追求极致编码体验** → **Claude Code**：Stack Overflow 调查中采用率 65.5%，Agent 能力强，适合大型项目
- **开源自由 + 多模型切换** → **OpenCode**：社区最活跃的开源 CLI，可对接任意模型
- **OpenAI 深度用户** → **Codex CLI**：0.171 起目录默认 **`gpt-6.2-sol`**（$2/$10），最难的任务切 `gpt-6.2-astra`（$8/$40），视觉与电脑操作用 `gpt-6.1-terra`（$1/$5）
- **国内生态优先** → **Qoder CLI**（Agentic Coding）/ **CodeBuddy**（腾讯）：中文优化好，自主编程模式
- **Google 全家桶用户** → **Antigravity CLI（`agy`）**：Gemini CLI 已于 2026-06-18 对个人用户停服，由其继任；个人档 **$0** 且可选 Claude / gpt-oss 模型，与企业版 Code Assist 和 Google Cloud 深度集成
- **想自己拼装 agent 底座** → **DSH**（一切皆插件，模型/工具/循环都可换，但仍是预览版）/ **Pi**（极简四工具底座，适合把 agent 嵌进自己的工作流）

## DSH 插件推荐小结

DSH 的「一切皆插件」不是修辞。官方 CLI 帮助里把 `dsh` 的启动过程描述为「**按序叠放的插件包补丁层（plugin-bundle patch layers），你的覆盖在最上面**」——所以模型、工具、循环、UI 都能换，而换的方式就是装卸插件包。

当前版本为 **`0.2.2-rc`**（npm 上 `latest` 与 `next` 两个 dist-tag 现已同时指向 **`0.2.2-rc.5`**（2026-11-18）——即 `npm i -g @deepseek-ai/dsh` 拿到的就是 rc.5，不再是此前的 `0.2.2-rc.1`），**全部是预发布**，官方仍标注「未来将出现破坏兼容性的变更」，不要用在生产。

**装插件**：`dsh plugin` 只是把参数转发给该 profile 目录下的 pnpm，因此语法就是 pnpm 的语法，改完要重启 `dsh web` 才生效：

```sh
dsh plugin --profile web add dshmarket     # profile 名按你的宿主填（如 web / tui）
```

**找插件**比装插件麻烦，这是 DSH 与其他工具最大的差别：插件页的**发现**标签默认不出现，得先在「实验性插件」里打开**自定义插件索引**组合包；而且 ⚠️ **官方不内置任何索引源**，必须自己添加一个 format-1 的 JSON 索引 URL 才有东西可浏览。所以下面这些「索引源」比单个插件更值得先配好：

| 项目 | 实测 star | 作用 | 怎么用 |
|------|-----------|------|--------|
| [dsh-market](https://github.com/dsh-market/dsh-market) | 14.3K star | 可视化插件市场：浏览 / 搜索 / 一键装，同一份目录兼作索引源，另有主题一键切换 | `dsh plugin --profile web add dshmarket`；或把索引 `https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json` 添加进「发现」 |
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | 26.3K star | 人工精选清单，按用途分类，适合上手前先扫一遍 | 索引源 `https://awesome-dsh-plugin.com/index.json` |
| [DSH Desktop](https://github.com/anywhere-labs/dsh-desktop) | 37.4K star | 把桌面端本身也做成插件，补 GUI 与常驻体验 | 见仓库 README（非插件索引，属宿主外壳） |

三点实践经验：

- **索引源优先用 npm / CDN 地址**：dsh-market 作者说明 dsh 对每个索引源有 15 秒超时，其 GitHub Pages 副本在部分网络下会超时，因此同目录的 jsDelivr 版本更稳
- **只加你信任的索引源**：官方文档原话是「索引是第三方内容……DSH 检查文件格式，但不验证这些声明」。安装前在确认框里核对来源是 npm 包还是某个 Git commit；`http:` 索引中途可被篡改，只走 `https:`
- **警惕「不填 Key 就能免费用前沿模型」这类插件**（如 `dsh-our-free-model`，74.3K star）：不用登录、不限量的说法通常意味着背后是共享或转售的上游凭证——违反模型厂商条款、随时可能失效，且你的对话内容会进入他人的池子。真要用前沿模型，走章节三的官方 API 或章节二的 Coding Plan 更稳

> 插件与宿主版本绑得很紧：包内声明 `engines.dsh` 兼容范围，**DSH 安装时会再检查一遍**（没有该字段则退回检查 `@deepseek-ai/dsh*` 的 peer 依赖）。所以在 rc 阶段装插件前，先确认它支持的版本区间覆盖你当前的 0.2.x。

## 5 分钟快速上手：Claude Code

```bash
# 1. 安装
npm install -g @anthropic-ai/claude-code

# 2. 启动（首次运行需登录 Anthropic 账号）
claude

# 3. 第一个命令：让 AI 帮你创建项目
> 帮我创建一个 Python FastAPI 项目，包含健康检查接口

# 4. 常用操作
> 读取 main.py 并解释它的功能       # 理解代码
> 给这个项目加一个用户登录接口       # 增加功能
> 运行测试并修复所有失败的用例       # 调试修复
> 帮我做一次 CodeReview              # 代码审查
```

**国内用户**：可通过 Coding Plan（章节二）使用阿里云/腾讯云 Token Plan 接入，降低成本。

## 辅助工具

| 工具 | 特点 |
|------|------|
| **[cc-switch](https://github.com/farion1231/cc-switch)**（159.4K star） | 跨平台桌面应用，一键切换 Claude Code / Codex / OpenCode / OpenClaw / Antigravity CLI，免去终端手动切换的繁琐 |

