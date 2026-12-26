# 更新日志 (Changelog)

> 本项目所有值得关注的变化都会记录在此文件中。

---

## 2026-12-26 09:13 · 补充编程工具

### 新增

- **章节七 / ADE**：补充开源编程工作台 [pi-n](https://github.com/zhexusun10/pi-n)，介绍多 Agent 通过 Git 工作区交接代码和按节点返工的方式。

---

## 2026-12-14 23:00 · 每日时效更新

> 例行日增量：核对 12-13 之后的官方口径。模型侧第一次有实质位移——**DeepSeek 把 `deepseek-flash` 从 V4.1-Flash-1017 滚到 V4.1-Flash-1214**，并首次为 **Computer Use** 专门训练；工具侧 **OpenClaw 一天两发**（stable 2026.12.11 + LTS 跨月重定基线 2026.11.33）、**DSH 的 `latest` 追到 0.3.0-rc.2**。另修一处连续三周的漏记：**Antigravity CLI 实为 1.5.30（12-12），不是 1.5.16**。

### 新增

- **章节三 / DeepSeek：Computer Use 小节（2026-12-14）**：补一节说明「让模型自己操作桌面」的边界与落法。官方口径——**只有 V4.1-Flash-1214 及之后的版本支持**，`V4.1-Flash-1017` 与 `V4-Pro` 没有为此训练、不推荐使用；走 DeepSeek 平台仍叫 `deepseek-flash`，走第三方要先确认服务的是 1214 或更新。落地走 agent 运行时：**DSH 内置、默认关闭**（侧栏 Plugins → 内置插件配置），macOS 另需**辅助功能 + 屏幕录制**两项系统权限，`agent 只能控制你批准过的应用`。依据：`api-docs.deepseek.com/guides/computer_use`（Supported Models 段）+ 12-14 changelog
- **章节四 / DSH `0.3.0-rc.2`（2026-12-14 08:36Z）**：补一段说明——主题只有一条，把 **Computer Use 变成可开关的内置项**，同时给经 npm 分发的 CUA helper 补签名、提供官方 `cua-mcp` 模板（`dsh --profile cua-mcp`）；修复旧 profile 里已弃用的 `agents` 配置导致启动失败、会话面板展开异常

### 变更

- **章节三 / `deepseek-flash` 指向 V4.1-Flash-1017 → V4.1-Flash-1214**：① 国产模型总表与「模型层」表同步改版本日期，并注明**架构沿用 1017**（552B MoE / 8B 预填充·16B 解码激活 / 原生多模态 / 1M / MIT），这一版主打**长程任务**——用并行工具调用压缩等结果的往返，官方称在 **NVIDIA 与昇腾 950DT 上联合训练**；② 选型表三处（编码梯队、低成本大批量、日常编码、低成本试验）与「滚动别名」规则一并回扫；③ 计费与接口不变（低峰 $0.003/$0.15/$0.60、并发 2,500）。依据：12-14 changelog（`api-docs.deepseek.com/updates`）+ 定价页 MODEL VERSION 栏 + HF `deepseek-ai/DeepSeek-V4.1-Flash-1214`（12-12 建仓、12-14 更新、MIT）三处互证
- **章节一 / OpenClaw stable v2026.12.10 → v2026.12.11**（12-14 10:47Z，补丁版，官方口径 **164 PR / 62 直接提交 / 67 贡献者**）：新增当日行，重点记六条——群组工具与媒体权限**跟随本回合请求者**、Gateway 重启保住在跑会话与已确认追问、ACP 编辑器会话补齐问答与重连补回复、更新遵循请求的 Git release tag、模型选择接受原生 / ACP 运行时的 ref 且 Doctor 不再改写合法配置、原生 ACP 会话遵守 Codex app 与插件设置；Changes 段两条（Google AI Ultra 月度剩余额度进 Models/Usage/`/status`、插件 SDK 暴露托管模型厂商元数据）
- **章节一 / extended-stable 2026.10.35 → 2026.11.33**（12-14 04:02Z，官方未给规模数字）：**LTS 线第一次跨月重定基线**——从 10 月线换到**签名的 2026.11.13**，累积 2026.10.34 以来的 Gateway 与插件改进，八条 Highlight（可定时 / 演练的更新、会话与 Gateway 恢复、ClawHub agent 模板 `CLAW.md`、OpenClaw ID 隧道、浏览器接管、对话插话与排队消息编辑、Gateway 服务安装参数）。分发不含原生应用；npm `extended-stable` 已前移（12-14 实测）。同步给 12-06 行与 09-19 行的「现 extended-stable」指针换到 2026.11.33
- **章节四 + 章节七 / Antigravity CLI 1.5.16 → 1.5.30**（12-12 标 Latest）：补齐 11-24 之后**半个月连发 14 版**（1.5.17–1.5.30）的主线——`agy conversations list/clear/compact` 会话管理、`agy login/logout` 与 `agy usage`、`--remote-agent` 的远程项目脚本与 `/credentials`、`agy acp` 的**多模态提示（音频/视频/PDF）**与单进程 HTTP MCP、`/diff` 的鼠标支持与 `f:`/`-f:` 路径过滤、企业与 GCP 会话的 Orchestrator 动态选模、1.5.30 的**本地 MCP 服务器回落到捆绑 Python** 与 Context 百分比指示器
- **章节四 / DSH dist-tag 判断更正**：12-13 写「`latest` 停 `0.2.2-rc.5`、`next` 走 `0.3.0-rc.1`，两标签分叉」，12-14 实测 **`latest` 与 `next` 都已到 `0.3.0-rc.2`**、`alpha` 为 `0.3.0-alpha.1`——分叉只维持两天即收束；表行与「当前版本」段同改，插件版本区间提示从 `0.2.x` 改为 `0.3.x`
- **章节二 / 章头核查日 12-13 → 12-14**：阿里云 **Token Plan 个人版页已刷新到 12-14 11:53**，四档价 39/79/139/312、Credits 2万/4.5万/8万/20万、新客限时价截止 2027-01-01 均无变；模型表里的 DeepSeek 仍是 `deepseek-v4.1-flash` 与 `-1017`、**未跟进 1214**；腾讯云仍停在 **12-04 21:02 版**，两线四档价与积分无变

### 工程

- 外链全量体检 **186 条**：171 个 200；403×9（zhihu×5、arena.ai、claude.ai、grok.com 盾、replit、producthunt）、401×3（deepseek 无 Key）、429×1（cursor.directory）、521×1（CSDN 反爬）、307×1（platform.minimax.io 客户端跳转）；3 条并发失败单条复检——`easy-vibe`、`awesome-dsh-plugin`、`bolt.new`（需 `--http1.1`）均 200。**无死链，本次未引入新外链**
- `npm run build` 1.92s 通过；本次只改 5 个章节页（ch01 / ch02 / ch03 / ch04 / ch07）

### 判断更正（上次错在哪 → 这次依据什么）

1. **Antigravity CLI 连续三周写成 1.5.16，实际已到 1.5.30**。错因：取版本用 `grep -oE "rel-(hub|cli)-[0-9.]+" | sort -u | tail`——**字母序排序后 `rel-cli-*` 永远排在 `rel-hub-*` 之前**，`tail` 只留下 hub 锚点，于是 12-09 起误判「`rel-cli-` 锚点已从页面消失、无新版本」。这次改为按 `id="rel-cli-<ver>"` 切块解析并按数值取最大，才看到 1.5.17–1.5.30 全在页面上。以后凡「某类锚点消失」，先用 `grep -c` 数一下再下结论
2. **12-13「DSH 两标签分叉」是当日快照，不是趋势**。dist-tag 只能写「当日实测指向哪里」，不要外推成「从此分叉」——这次两天就收束
3. **`deepseek-flash` 是滚动别名，版本号必须每天回扫**。此前多轮写 1017 都没错（当时确实指向它），但 12-14 静默换到 1214，且**不动模型名、不动价格**——只核价格页是发现不了的，要看定价页的 MODEL VERSION 栏或 changelog
4. **腾讯云文档未跟进 DeepSeek 1214**：12-04 版帮助文档的通用线仍写 `DeepSeek-V4.1-Flash-1017`，属官方文档滞后，正文按「文档版本日」照录，不写成「已升级」

---

## 2026-12-13 23:00 · 每日时效更新

> 例行日增量：核对 12-12 之后的官方口径。**模型侧全线静止**——OpenAI 最新条目仍是 12-11（GPT-6.3 Astra）、Anthropic 12-11、Google 12-11（Gemini 4 缓存计费）、DeepSeek 仍停 11-13 且两档价目逐行无变；智谱定价页仍止于 GLM-5.4、Kimi 仍 K3.1 Pro、阿里百炼仍只有 `qwen4-max`。今天的实质变化落在**订阅套餐的模型覆盖**与**决策模型品类**：MiniMax 把自部署 DeepSeek V4.1 Flash 放进 M Plan 全档位（12-13）；Cloudflare 把决策模型做成开放权重（Clef 2，Apache 2.0）。

### 新增

- **章节二 / MiniMax M Plan 接入 DeepSeek-V4.1-Flash（2026-12-13，四档全开）**：M Plan 的语言模型列从「仅 MiniMax 系列」改为「**M4 / M3.1 Flash + DeepSeek-V4.1-Flash**」，并在额度规则里补一句「Go–Build 档上 **DeepSeek V4.1 Flash** 也只计周额度、不占 5 小时额度」。官方口径：模型为 **MiniMax 自部署**，按 DeepSeek 刊例价对齐峰谷分时，套餐在此基础上再叠加倍率（四档 1× / 3× / 7.5× / 11.5× 未变）。依据：`platform.minimax.io/docs/m-plan/intro.md` 的 Available models 与 Usage limits 两表（与 `docs/llms.txt` 中 `m-plan/minimax-code.md` 的说明一致），并与当日多家转述的「M4 做规划 + Flash 做执行省约 72% token」相互印证——后者是厂商营销口径，未写入正文
- **章节三 / 决策模型的第三条路：Cloudflare Clef 2（开放权重）**：在「形态速查」表的决策模型行补第三家，并新增一节。要点：模型 ID `@cf/cloudflare/clef-2`，输入为 `state`（字符串 / JSON / 对象）+ 前置**最多 32 张图**（合计 ≤ 16 MiB，不收音视频，那类走 `clef-omni`），一次请求 **1–64 个**问题（`noul` / `choice` / `score` 三原语），**上下文 65,536**，**$0.24 / 百万输入 token 且输出不计费**，托管版零数据保留；**权重以 Apache 2.0 放在 HF（`Cloudflare/clef-2`，12-08 建仓、12-11 更新，标签标注底座 `qwen4_moe`）**，可自托管。依据：`developers.cloudflare.com/workers-ai/models/clef-2/` + HF API 的仓库元数据两处

### 变更

- **章节四 / Codex CLI 0.177.3 → 0.177.4**（2026-12-12 21:59Z，npm `latest` 同步）：**release 正文只挂 compare 链接，实际仅一条修复**——composer 预测不再继承源回合的 access program，此前模型目录在启动后发生变化、或预测走了另一个模型时会失败。已把 0.177.3 的内容降为「前一版」保留，默认模型仍是 `gpt-6.3-astra`
- **章节四 / DSH 两个 dist-tag 分叉**：原写「`latest` 与 `next` 均已指向 `0.2.2-rc.5`」，实测 **`next` 已于 2026-12-12 前移到 `0.3.0-rc.1`**（`latest` 仍 `0.2.2-rc.5`、11-18）——表格行与正文两处同改，并补 `0.3.0-rc.1` 的轮廓：代码审阅页面、**MCP / CLI 连接器管理**（内置 Linear / Notion / 腾讯文档 / 飞书 / 企业微信 / 腾讯会议 / 钉钉，可从 Codex / Claude Code 导入 MCP）、Web 远程连接（二维码 / 设备配对）、插件市场支持 Git 仓库作源、会话状态面板与 `/side` 侧栏对话、云端语音输入、四个实验性插件（语音朗读 / 会话续跑 / 时间线 / IM），另有一条迁移项——**Office 能力统一收到 `/office`**，旧命令与自定义配置需改。依据：`npm view @deepseek-ai/dsh dist-tags` + `releases/tag/dsh-v0.3.0-rc.1` 正文
- **章节三 / OpenAI 缓存写入补两档口径**：原文只写「缓存写入 $10」，现补「默认 30 分钟保留、1.25 倍输入价；TTL 设成 `"12h"` 则按 2.5 倍即 $20」。依据：`/docs/pricing.md` 新增的 30m write / 12h write 两列（6.3 Astra $10 / $20）+ `/docs/guides/prompt-caching.md` 的 retention 表（30m=1.25×、12h=2.5×，均为写入总价而非附加费）
- **章节二 / 章头核查日期 12-12 → 12-13，并纠正一处指代不清**：此前写「阿里云 Token Plan 帮助文档已刷新到 12-10 16:53 版」，实为**总览页**（`token-plan-overview`）刷新到该版本，而**个人版页**（`token-plan-personal-overview`）自 **12-08 17:02** 起未再变——这次把两个页面分开写。四档价 39/79/139/312、Credits 2万/4.5万/8万/20万、新客价截止 2027-01-01 均无变；腾讯云仍停在 12-04 21:02 版

### 工程

- 外链全量体检 **186 条**：171 个 200（含 35 条并发超时后单条复检恢复），403×9（zhihu×5、arena.ai、claude.ai、grok.com 盾、replit、producthunt）、401×3（deepseek 无 Key）、429×1（cursor.directory）、521×1（CSDN 反爬）、307×1（platform.minimax.io 客户端跳转）、301×1（`platform.openai.com/docs` 正常改址）；**无死链，本次未引入新外链**
- `npm run build` 1.89s 通过

---

## 2026-12-13 20:30 · 每周 star 刷新

> 例行周更：仅刷 GitHub star 数字，不动版本号 / 价格 / 模型清单（那些归每日时效任务）。

### 工程

- **star 刷新 40 处 / 8 个章节页**（ch01 / ch04 / ch05 / ch06 / ch07 / ch08 / ch09 / ch10），`scripts/update_stars.sh --check` 一轮即全绿（51 条，50 条值未变）
- 涨幅前三：`deepseek-ai/deepseek-harness` 291.4K→**294.3K**（+2.9K）、`nousresearch/hermes-agent` 268.7K→**271.4K**（+2.7K）、`anthropics/skills` 205.0K→**207.6K**（+2.6K）
- 清单 `scripts/stars.manifest` 无增删、无片段调整（本周新增条目未出现新的带 star 工具行）；`microsoft/agent-framework` 仍注释停用（stargazers 未回到 10000 量级）

---

## 2026-12-12 23:00 · 每日时效更新

> 例行日增量：核对 12-11 之后的官方口径。**模型侧十天的静止在今天被打破**——OpenAI 于 12-11（成立 11 周年）发布 **GPT-6.3 Astra**，距 6.2 仅 24 天，价格原地不动（$8/$40）；Anthropic 12-11 只有 Compliance API 可删项目（无模型档），Google 仍停 12-11（缓存写入计费，昨日已写），DeepSeek 仍停 11-13 且 `deepseek-flash` / `deepseek-v4-pro` 两档价目逐行无变，智谱仍止于 GLM-5.4（无 5.5），Kimi 仍 K3.1 Pro，MiniMax 仍 M4 / M3.1 Flash，Mistral 仍 Large 4，腾讯 Hy4 系列无变。工具侧则是密集发版：OpenClaw 一天连发 **12.9 → 12.10**、Claude Code **2.1.346**、Codex CLI **0.177.3**、Antigravity App **2.40.0**。

### 新增

- **章节三 / OpenAI GPT-6.3 Astra（2026-12-11 发布，`gpt-6.3-astra`）**：旗舰档改写为 6.3 Astra——$8/$40、缓存输入 $0.40、缓存写入 $10、**Fast $16/$80**，1.05M 上下文 / 922K 最大输入 / 128K 输出，知识截止 2026-05-18，输入超 272K 走长上下文 $16/$60。三条新能力：① **首次原生吃音频**（text / image / audio 入、text 出，不必先转写）；② **视频理解**（`video_read` 工具让模型自选片段、按不同帧率回看，帧间联合编码省 token）；③ **持久推理 persistent reasoning 进 beta**，单轮最长 **24 小时**跨工具调用连续试错（Codex 侧是 `/think persistent`）。依据：`platform.openai.com/docs/changelog.md`（12-11 三轮条目）+ `/docs/models/gpt-6.3-astra.md` + `/docs/pricing.md` 三处同值
- **章节三 / 6.2 → 6.3 迁移的两个坑**：章节中原「迁到 GPT-6.2 的四个硬变化」改为「6.3 的两个坑 + 6.2 留下的四条」。新增：**6.3 Astra 不支持 Pro mode 与 Ultrafast mode**，`reasoning.mode: "pro"` 须删、`service_tier: "ultrafast"` 须改 `"fast"` 或省略；**Agents API 里已存会话的 `ultrafast` 不会因换模型名而失效**，必须把 `model` 与新 tier 放进同一请求，否则更新直接失败。依据：`platform.openai.com/docs/guides/latest-model.md`「Migrating from GPT-6.2 Astra」
- **章节一 / OpenClaw v2026.12.9 与 v2026.12.10**：时间线新增 `2026-12-12` 一行覆盖两版（12.9 于 12-11 21:59Z、12.10 于 12-12 03:48Z，**北京时间都在 12-12**）。**12.10** 是只为接 Astra 的小补丁（8 个 in-range PR、基线剔除 12.9 的 0 个 PR）：捆绑 Codex 运行时升 **0.177.3** 以识别 Astra、新增 `/think persistent`、Astra 上下文 272K 起可切 1M 且 XHigh / Max 不必手动 override、**不再发送模型不支持的 Ultrafast**（含从 6.2 迁来的会话）、显式选 Astra 的音频直走 Astra、GPT-6 起套用官方推荐的并行工具调用与低 verbosity 默认值。**12.9** 是大版本（**2,752 个 commit / 1,745 个 PR / 201 位贡献者**）：本地 app 页与常驻 portal、等待可中断命令期间可插话（steering）、装完插件自动续跑原请求、worker 的提问就地弹出，另有**压缩机制换血**——改为「九段式任务状态检查点」（带有限长原话引用与历史指针），并移除退役的压缩设置（含 `contextLimits.postCompactionMaxChars`、provider 端压缩参数、旧插件压缩导出），升级需 `openclaw doctor --fix` 且 **Doctor 改过的配置不会因回滚代码而自动撤销**。依据：`releases/tags/v2026.12.9`、`v2026.12.10` 正文 + `CHANGELOG/2026.12.9.md` + npm `dist-tags`
- **章节七 / Antigravity App 2.40.0（2026-12-11）**：10 项改进 + 24 项修复。内置浏览器标签可静音（含右键 Mute Tab）、长对话悬浮「回到顶部」、**Marketplace 升级时权限没变就保持插件启用**（只有声明新权限才暂停待审）、**企业策略真正落地**（组织或 MDM 关掉浏览器访问即禁用内置浏览器与 browser agent，Remote Control / remote agent / 远控权限预设 / 可用模型的组织策略一并强制）、远程 SSH 服务器连上即自动升级到与桌面端一致，另加 7 个合作方插件。依据：`antigravity.google/docs/changelog/` 的 `id="rel-hub-2.40.0"` 段（`data-release-time` 对应 2026-12-11）

### 变更

- **章节三 / 选型表与推荐行跟随旗舰换代**：编程场景表 `GPT-6.2 Astra` → **`GPT-6.3 Astra`**（仍 $8/$40、1.05M）；非编程场景「长文档分析」首选 `Gemini 4 Argon` → **`Gemini 4 Carbon`**，推荐行同步并补注「**Argon 12-15 起退场**，API 自动路由 Carbon，别再按 Argon 报价」；「同代多档」易错点补一句「6.2 与 6.3 都是往顶上盖一层，且 6.3 连价都没动，这轮拼的是能力不是价」
- **章节三 / 医疗配置四档 → 七档**：12-11 新增 `gpt-6.3-astra-healthcare` / `gpt-6.1-terra-healthcare` / `gpt-6-luna-healthcare`，连同 6.2 Astra / 6.2 Sol / GPT-6 Astra / 6.1 Sol 共七档，**费率仍与对应基础模型同价**（6.3 Astra 仍 $8/$40、缓存 $0.40），促销价保到 2026-12-31。依据：`pricing.md` 的 `healthcare-model-configurations` 表 + 12-11 changelog
- **章节三 / GPT-5 系的退场口径写实**：原「GPT-5.5 于 10-14 从 ChatGPT / Codex 下线、API 仍可调用」保留，另补「按官方弃用表 **GPT-5 系与 `o3` / `o3-pro` 的 API 关停日是 2026-12-11**」（弃用表 Shutdown date 列，未据此断言服务已停）
- **章节四 / Claude Code 2.1.345 → 2.1.346**（2026-12-11 19:54Z；GitHub 标 Latest）：50 余项，主线是收严沙箱与企业可观测性——macOS 新增 `sandbox.allowNewRepositories`、**Claude Code 自身程序在沙箱内改只读**（项目里装了 Claude Code / Agent SDK 的须在沙箱外 `npm ci`）、**Linux 的 `bwrap` / `socat` 改为只认系统路径**（破坏性，须靠 `sandbox.bwrapPath` / `sandbox.socatPath` 指路）；`OTEL_LOG_SYSTEM_PROMPTS`、span 加 `error.type` 与工具名、**失败回合 span 状态改为 error**（按 error 计数的看板会跳）、`metadata.user_id` 带 `cc_entrypoint`；`claude mcp get` 隐藏敏感头（脚本读到 `[REDACTED]`）；后台 MCP 工具结果超 5 万字符改存文件。修复记：按 Esc 后下一条消息被忽略、大 `CLAUDE.md` 改动后长会话「Prompt is too long」、`timeout` 超 10 分钟命令被提前掐断、删后台会话连带删掉别的会话在用的 worktree（含未提交改动）、VS Code diff 改动被丢、CRLF 文件行尾漏 grep
- **章节四 / Codex CLI 0.177.1 → 0.177.3**（2026-12-11 23:26Z，**跳过 0.177.2**）：单一主题——**捆绑模型目录默认项换成 `gpt-6.3-astra`**，并**同时上 Amazon Bedrock 与 Google Vertex AI**；Bedrock / Vertex 上隐藏不支持的 Persistent reasoning、Vertex 上隐藏 Fast 模式。另在正文「0.171 起默认换成 `gpt-6.2-sol`」后补「**0.177.3 起再换成 `gpt-6.3-astra`**」，避免与新版矛盾
- **章节二 / 章头核查日期 12-11 → 12-12**：**阿里云 Token Plan 帮助文档已从 12-08 版刷新到 12-10 16:53 版**（四档价、Credits 额度、新客限时价截止日 2027-01-01 均无变）；腾讯云仍停在 12-04 21:02 版，四档价与积分无变

### 修复

- **章节二 / 腾讯云「原厂直供」的模型 ID 数量写错**：「各含 3 个带 `deepseek/` 前缀的模型 ID」→「**每档 3 个模型 ID：1 个不带前缀的正式版（如 `deepseek-v4-flash-202605`、`deepseek-v4-pro-202606`）+ 2 个带 `deepseek/` 前缀的原厂直供 ID**」，并把文档版本日更新到 12-04 21:02、注明该下线日已过而清单未刷新。**上次判断错在哪 → 这次依据什么更正**：上次只数了带 `deepseek/` 前缀的条目，漏掉同格里的裸 ID，把 3 个 ID 误记成 3 个前缀 ID；这次逐行读 130060 的可用模型表更正

### 工程

- 外链：**本次未引入任何新外链**（改动全部沿用既有链接），故未做全量体检
- `npm run build` 通过（VitePress 1.6.4，1.87s）
- 未跑 `update_stars.sh`、未核任何 star 数字（star 由周日 20:30 的独立任务负责）
- 备注：`docs/public/ai-wiki-project-simple.png` 属约定不入库文件，出现于 `git status` 属预期，未纳入提交
- 未写入：**GLM-5.5**（路透 11-26 称可能推迟到 2027 年一季度，单一信源且官方无发布，维持「5.5 未发布」）；**Qwen4.1**（查无此事，百炼仍 Qwen4-Max + Qwen3.8 系）；OpenClaw `2026.12.12-beta.1`、Codex `0.178.0-alpha.3`（预发布）；Pi `v1.9.0 / v1.9.1 / v1.10.0`（本章 Pi 条目不标版本号，沿用既有约定，仅记为「可跟踪」）；Antigravity 7 个合作方插件的功能介绍（正文只列名，不评用途）

---

## 2026-12-11 23:00 · 每日时效更新

> 例行日增量：核对 12-10 之后的官方口径。**模型侧连续第十天静止**——OpenAI changelog 仍停 12-06，Anthropic 12-10 只有 Admin API 的项目标签（beta）与 Messages Batch 的 OpenTelemetry span（无模型档），DeepSeek 停 11-13，智谱仍止于 GLM-5.4，Kimi 仍 K3.1 Pro、Mistral 仍 Large 4、MiniMax 仍 M4 / M3.1 Flash。Google 有两批动作但都不在主表：12-10 发 **Gemini Transcribe 1 / Transcribe Live 1**（音频转写线，本章未列）、**`gemini-omni-1.1-flash` 弃用并路由到 1.2**（本书只在世界模型一节提到 Omni，无独立模型行）；12-11 公布**Gemini 4 缓存写入计费变更**，这条写进了本章的价格注释。实质变化集中在客户端与 Claw 生态：OpenClaw **v2026.12.8**、Claude Code **2.1.345**、Codex CLI **0.177.1**（15 小时内连发四版）。

### 新增

- **章节一 / OpenClaw v2026.12.8**：时间线新增 `2026-12-11` 一行（12-10 21:49Z = 北京时间 12-11 05:49）。官方口径 **115 个 PR / 29 个直接提交 / 37 位贡献者 / 150 个 commit**，定位「原生 App、更新、模型与 Web UI 的可靠性与稳定性」，当期 npm `latest` 指向该版、`beta` 为 2026.12.9-beta.3、`extended-stable` 仍为 2026.10.35。六条要点：① **Control UI 不再整页卡死**（升 stable Solid 2.0.5，修聊天标签页吃满 CPU 并掉 Gateway 连接；重连时正在保存的附件不再丢；缺 token 提示改指 `openclaw dashboard`）；② **升级链路**（Linux npm 壳升级在 Gateway 持启动维护租约期间由 Doctor 等待、老 CLI 的退役 heartbeat 设置自动迁移、Windows 备份不再因 Codex runtime 持有 `codex-home/.sqlite-maintenance.lock` 报 `EBUSY`）；③ **安全三条硬变化**（Gateway 助手媒体与元数据读取**拒收 `?token=` 查询串凭证**、`/pair` 与 `/pair qr` 要求 `operator.admin`、可信代理含 `@` 的身份改为大小写不敏感）；④ **模型侧**（Gemini 原生 GenerateContent / Vertex / Interactions 在 deferred 工具调用上不再剥掉 open-record schema，此前会传空参数或报 `MALFORMED_FUNCTION_CALL`；已完成回合的 Codex app-server 历史及时释放）；⑤ **自动化**（经 Code Mode `agents.run()` 收子结果并以 `NO_REPLY` 收尾时不再把子代理原话当运行摘要发出；cron 提醒迟到超 3 小时不再播报到聊天）；⑥ **原生 App 与内存**（iOS 断连后不再接力排后台刷新、缩略图与首帧成对复用、图片尺寸与 @ 头像缓存加上限；Gateway 会话发现与 cron 列表过滤改结构化尺寸估算）。依据：`releases/tags/v2026.12.8` 正文 + `CHANGELOG/2026.12.8.md` + npm `dist-tags`
- **章节三 / Gemini 4 缓存写入计费变更（2027-01-12 生效）**：价格注释新增一段——自 **2027-01-12** 起 **Gemini 4 全系缓存写入按该服务档基础输入价的 1.25 倍计费**（今天写入不额外收费，表里的「缓存 $0.15 / $0.20」是读取价不是写入价）；作为交换，**95% 读取折扣（0.05x）的默认最短 TTL 为 5 分钟**，并可在生效前选择退出缓存写入；四个 Gemini 4 档目前仍只支持隐式缓存、最低命中前缀 4,096 token。依据：12-11 release notes 与 `/docs/caching`「Upcoming Gemini 4 caching and pricing changes」两处同文（`curl -L aistudio.google.com/docs/caching.md`）

### 变更

- **章节四 / Claude Code 2.1.341 → 2.1.345**（2026-12-10 22:04Z；GitHub 标 Latest，**跳过 2.1.342–2.1.344**）：① **失败的工作流可续跑**（`/workflows` 按 `p` 恢复，已完成的 agent 不重跑）；② **企业登录两条新路**——`/login` 新增 Workforce Identity（Vertex AI）与 Microsoft Entra ID（Foundry），替代 gcloud / az，管理员须先在 IdP 登记 `/gateway-sign-in/callback`；③ 托管设置补 `permissions.webFetchAllowRulesSkipAsk` 与 `sandbox.allowManagedExcludedCommandsOnly`；④ **被标记为「密码学分析」的消息自动降档**（Fable 5.2 → 5.1、Opus 5.5 → Opus 5）；⑤ 观测面（钩子拿得到 `model` 与 `context_window.context_window_size`、OTel 新增 `canonical_model` 与每请求成本）；⑥ `/release-notes` 改名 `/changelog`、`claude login` / `logout` 改指 `claude auth`；⑦ 全屏 Shift+点击选文本。修复记：**Node 18 / 20 上 `npm install` 装成 6 月的 2.1.197**、MCP 工具过大卡在「Prompt is too long」、改完 MCP 配置被跳过 15 分钟、休眠唤醒后本地 MCP 超时、macOS/Linux 停本地 MCP 误杀无关进程、`claude purge` 在软链下假成功；破坏性变更：托管 `sandbox` 的非法值不再被忽略
- **章节四 / Claude Code 通道表述再次更正**：昨日写的「npm `latest` / `next` 均已回到 2.1.341，脱钩至此收束」**在 12-11 已不成立**——实测 npm `latest` 仍停 **2.1.341**、`next` 指向 **2.1.345**、`stable` 仍 2.1.332，而 GitHub Latest 已是 2.1.345，**反向脱钩**。**上次判断错在哪 → 这次依据什么更正**：把「已追平」写成了收束性结论，但 `next` 才是新版本的 first stop，`latest` 前移有滞后；写法规避「已同步」这类长期判断，改成「当日三个 tag 各指哪里 + 判 stable 以 GitHub Latest 为准」
- **章节四 / Codex CLI 0.175.0 → 0.177.1**（2026-12-11 05:52Z）：12-10 19:52Z 起 15 小时内连发 **0.176.0 / 0.176.1 / 0.177.0 / 0.177.1**，**0.176.1 与 0.177.1 无 release 正文、按补丁处理**。0.177 线：`/plugins` 搜已装 ChatGPT 插件并用 `@` 引用、对话 / 侧聊 / Command Center 任务切换保留实时输出与编辑器状态、Vim 模式支持 `3w` / `2dd` 数字前缀与 `P` / `X` / `S`、经托管网关导出 OTel。0.176 线：**审批请求默认直接找你**（自动复核改为显式开 `approvals_reviewer`）、归档会话可搜可恢复（`R` 还原）、一次粘多张图、`codex exec --json` 上报消息阶段与子代理创建事件。修复记：切线程不再丢流式回复或错投排队输入、Cloud 断连补回回复与排队输入、旧 MCP 服务器拒绝发现请求后可重连、`codex exec review` 不再挂住、OpenBSD 剪贴板、项目指令加载放宽到 5 分钟
- **章节一 / 12-10 的 v2026.12.7 行补接替标记**：加「12-11 由 2026.12.8 接替」，沿既有写法
- **章节二 / 章头核查日期 12-09 → 12-11**：写明当日复核结论（阿里云 Token Plan 帮助文档仍为 **12-08 版**、腾讯云仍为 **12-04 版**，档位价、积分额度、新客价截止日 2027-01-01 均无变），保留 12-09 的团队版坐席价补记为「此前」

### 修复

- **章节二 / 腾讯云 DeepSeek 原厂直供的下线表述**：「**将于 2026-12-10 下线**」→「**官方标注 2026-12-10 下线**（截至 12-11，帮助文档仍停在 12-04 版、清单未刷新为「已下线」，实际可用性以控制台为准）」。**上次判断错在哪 → 这次依据什么更正**：原文照抄页面上的将来时，日期一过就变成无法自证的表述；官方页当日仍未更新，既不能写「已下线」（无依据）也不该继续写「将于」（时态已过期），故改为「官方标注 + 文档版本 + 以控制台为准」的三段式，与阿里云促销截止日的处理口径一致

### 工程

- 外链体检 **184 条**：200 共 167 条；403×10（zhihu×5、arena.ai、claude.ai、grok.com 的 Cloudflare 盾、replit、producthunt）、401×3（`api.deepseek.com` 三入口，无 Key 的预期值）、429×1（cursor.directory）、521×1（CSDN 反爬）、307×1（`platform.minimax.io` 客户端跳转）、000×1（清单里残留的裸 `https://` 片段，非正文链接）。**无死链**；本次未引入新外链
- `npm run build` 通过（VitePress 1.6.4，1.87s）
- 未跑 `update_stars.sh`、未核任何 star 数字（star 由周日 20:30 的独立任务负责）
- 备注：`docs/public/ai-wiki-project-simple.png` 属约定不入库文件，出现于 `git status` 属预期，未纳入提交
- 未写入：Gemini Transcribe 1 / Transcribe Live 1（音频转写线不在本章主表）、`gemini-omni-1.1-flash` 弃用（本书无该模型行）、OpenClaw `2026.12.9-beta.3`、Codex `0.178.0-alpha.3`、DSH `0.3.0-alpha.1`（均预发布）、Grok Build changelog（12-11 仍被 Cloudflare 挡成 JS 壳，当日无法核）

---

## 2026-12-10 23:00 · 每日时效更新

> 例行日增量：核对 12-09 之后的官方口径。**模型侧连续第九天静止**——OpenAI changelog 仍停 12-06（只有 Java SDK 5.0），Anthropic 12-09 只有 Managed Agents 的自定义工具权限策略、Messages API async tools、Admin API 的 IP 白名单（无模型档），Google changelog 仍停 12-08（Managed Agents Dashboard + `gemini-nano-banana-3` GA，图像线不在范围），DeepSeek 停 11-13，智谱定价页仍止于 GLM-5.4（无 5.5），Kimi 仍 K3.1 Pro、Mistral 仍 Large 4、MiniMax 仍 M4 / M3.1 Flash（M3 在 Legacy 永久 5 折）。实质变化三处：OpenClaw **v2026.12.7**、Claude Code **2.1.341**（且 npm `latest` 追平）、Kimi 官方补记 **K2 系列 12 月底全线下线**。

### 新增

- **章节一 / OpenClaw v2026.12.7**：时间线新增 `2026-12-10` 一行（12-09 23:57Z = 北京时间 12-10 07:57）。官方口径 **178 个 PR / 29 个直接提交 / 50 位贡献者 / 209 个 commit**，定位「更新、消息、模型、自动化四条链路的可靠性」，当期 npm `latest` 指向该版、`beta` 为 2026.12.9-beta.2、`extended-stable` 仍为 2026.10.35。六条要点：① **捆绑 Codex 0.174.0 → 0.175.0**（app-server 与 ACP 依赖覆写同步）；② **SQLite 3.55 把健康库误判 schema drift**（FTS5 隐藏列类型）导致 Gateway 起不来、Doctor 跳过迁移；③ **自动化「假成功」**——无待跑后台命令 / 运行时占用 / 子任务时 yield 会提前结束并报成功，一次性定时任务的重试截止时间也不再因 Gateway 重启丢失；④ **Google AI Ultra / Gemini 订阅体验**（iOS / Android 自动完成登录、额度耗尽不再同模型空转、OAuth token 过期后订阅模型不再从选择器消失）；⑤ **安全**：Undici 统一 8.14.1、修 `NO_PROXY` 直连忽略私有 CA；⑥ Linux systemd 装机与 Windows「有 Git 无 Node」引导修复。依据：`releases/tags/v2026.12.7` 正文 + `CHANGELOG/2026.12.7.md` + npm `dist-tags`
- **章节三 / Kimi K2 系列下线计划**：Kimi K3.1 Pro 行补一句「官方定价页另注明**计划在 2026 年 12 月底下线全部 K2 系列模型**」。原文只记了 10-31 停止新用户接入，漏了整线下线这一步。依据：`platform.moonshot.cn/docs/pricing/chat` 与 `platform.moonshot.ai/docs/pricing/chat` 两站同文（「We plan to retire all K2 series models by the end of December 2026」）

### 变更

- **章节四 / Claude Code 2.1.340 → 2.1.341**（2026-12-09 20:25Z）：以围堵长尾故障为主，仅一个新口子——`customHeadersHelper`（给模型请求加 HTTP 头，服务需要短期 token 的网关）。修复段记：**2.1.340 的 Vertex 回归**（凭证文件指向自家 token 服务时被拒，可设 `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS`）、`"defaultMode": "default"` 却以 auto 起会话、多张大图导致压缩失败与「Autocompact is thrashing」且图片被丢、一轮反复编辑大文件涨 GB 级内存、`claude doctor` / `update` / `/status` / 插件装在 npm 或 git 无响应时挂 10 分钟、macOS 上 `pkill` 连带结束桌面端其他会话、`settings.json` 覆盖别的程序的改动
- **章节四 / Claude Code 通道表述更正**：「截至 12-09 23:00 npm `latest` 仍指 2.1.337、`next` 已到 2.1.340」**已过时**——12-10 23:00 实测 npm `latest` 与 `next` 均指 **2.1.341**，`stable` dist-tag 仍停在 2.1.332。**上次判断错在哪 → 这次依据什么更正**：把「npm 通道滞后」当成了持续状态，实际它只滞后了四天就追平；写法改为「已回到 2.1.341，此前四天脱钩至此收束」，并把 `stable` 与 `latest` 两个 dist-tag 的区别留在句内（依据 npm `dist-tags` 当日实测 + GitHub `gh release list` 的 Latest 标记）
- **章节一 / 12-09 的 v2026.12.6 行补接替标记**：加「12-10 由 2026.12.7 接替」，沿既有「旧行标注被接替、时点表述不进历史」的写法

### 修复

- 无（本次未发现事实性错误，K2 下线属补记而非订正）

### 工程

- 外链体检 **186 条**：200 共 170 条；403×10（zhihu×5、arena.ai、claude.ai、grok.com 的 Cloudflare 盾、replit、producthunt）、401×3（`api.deepseek.com` 三入口，无 Key 的预期值）、429×1（cursor.directory）、521×1（CSDN 反爬）、307×1（`platform.minimax.io` 客户端跳转）。**无死链**；本次未引入新外链
- `npm run build` 通过（VitePress 1.6.4，1.71s）
- 未跑 `update_stars.sh`、未核任何 star 数字（star 由周日 20:30 的独立任务负责）
- 备注：`docs/public/ai-wiki-project-simple.png` 属约定不入库文件，出现于 `git status` 属预期，未纳入提交
- 方法备忘：OpenAI 侧 `platform.openai.com/docs/changelog.md` **现在 301 跳转**，须带 `-L`，否则拿到 Cloudflare 的 301 页；Google 的 `ai.google.dev/gemini-api/docs/changelog` 也已 301 到 `aistudio.google.com/docs/changelog`，跳转后是纯 Markdown 正文、比原页好抓

---

## 2026-12-09 23:00 · 每日时效更新

> 例行日增量：核对 12-08 之后的官方口径。模型侧连续第八天静止（OpenAI changelog 仍停 12-06 的 Java SDK 5.0，Anthropic 12-08 只有 Centralized Management 出 beta 与 workload authorization grants beta、无模型档变动，Google 12-08 只发图像模型 `gemini-nano-banana-3` GA 与 Lyria RealTime 12-15 弃用、不在本章范围，DeepSeek 停 11-13，智谱定价页仍止于 GLM-5.4，Kimi 仍 K3.1 Pro，Mistral 仍 Large 4）。实质变化全在客户端、Claw 生态与订阅形态：OpenClaw 主线发 **v2026.12.6**、Claude Code **2.1.340**、Codex CLI **0.175.0**；Grok Build（原 Cursor）补 12-07 的**多人 Cloud Agents**；阿里云 Token Plan **团队版坐席价**补入第二章。

### 新增

- **章节一 / OpenClaw v2026.12.6**：时间线新增 `2026-12-09` 一行（12-09 05:44Z，`prerelease=false`）。官方口径 **3,422 个 PR / 127 个直接提交 / 217 位贡献者 / 5,134 个 commit**，当期 npm `latest` 与 `beta` 同时指向该版、`extended-stable` 仍为 2026.10.35。六条要点：① **Claude CLI 边跑边收图**（回合进行中的图含纯图消息当场送达，装了 `before_agent_run` 钩子或不允许插话时才排队）；② **Claude 提示缓存回补**——Anthropic / Bedrock 回放把 think 块留在早前工具调用之前（Haiku 4.5 / Sonnet 4.5 / Opus 4.1 / 3.x），`anthropicModelDropThinkingBlocks` 仍接受但已不生效；③ `openclaw status` 按需读 access token 显示 Claude CLI 订阅用量（不复制、不刷新 refresh token）；④ 记忆 / 知识库——Knowledge 可从邮件学、检索覆盖更多 embedding 路线、不可信写入仍打标记；⑤ **会话邀请扩到 Gateway 已知用户**（`read` / `suggest` / `send` 三档，`sessions.others: "invited"` 与 `maxInvitedAccess` 收口上限，受邀方限制贯穿排队输入 / 定时任务 / 子会话 / 重启，审批回到创建者）；⑥ 入门与排障（macOS 欢迎页选本地 / 远程、AI 登录与本地模型并成一个选择器、`explain error:` 与 `openclaw setup --explain-error` 离线给建议）。依据：`releases/tags/v2026.12.6` 正文 + `CHANGELOG/2026.12.6.md` + npm `dist-tags`
- **章节四 / Claude Code 2.1.340**：`2.1.339 → 2.1.340`（2026-12-08 22:05Z；GitHub 已标 Latest，npm `latest` 仍 2.1.337、`next` 到 2.1.340，正文注明通道位移）。要点：托管设置新增 `lockedEffortLevel`（管理员锁死组织 effort 档）、Vertex AI 组织改走 Google 登录（Bedrock / Vertex / Foundry 补回 `/logout`）、Gateway 新增 `managed.require_loaded_settings` 与审计补登录者 / IP / UA、Claude Desktop 12-17 弃用的四项设置（如 `chatTabEnabled`）提前告警。修复段记 **2.1.339 的回归「部分插件被一次升级关掉」**、连粘两次丢内容与非英文字符乱码、Code Mode 抢答权限提示且读写文件 20 秒即中断（放宽到 5 分钟）、`pkill` / `kill` 带崩桌面端或自身会话、`~/.claude.json` 非法值致崩溃。依据：`releases/tags/v2.1.340` 正文 + npm `dist-tags`
- **章节四 / Codex CLI 0.175.0**：`0.174.0 → 0.175.0`（12-09 01:53Z）。① **Cloud 任务进脚本**：`codex exec --cloud` 非交互跑云任务 / 续 Cloud 线程 / JSON 流式输出，**移除 `codex cloud` 与 `codex apply`**；② `/diff` 覆盖整个工作树（staged / unstaged / untracked、子目录亦可）；③ `tui.max_conversation_width` 限宽；④ `/status` 显示自定义 provider 上报的限速；⑤ Unicode 快捷键与插件 `hooks` 声明。**破坏性变更**：`-c` / `--config` 废弃、只留旧配置键。依据：`releases/tag/rust-v0.175.0` 正文
- **章节七 / Grok Build（原 Cursor）多人 Cloud Agents**：补 12-07 changelog「Multiplayer Agents Everywhere you Work」——Slack / Teams @Build、GitHub PR @cursor 即可让同事补上下文与掌舵；agent 以**团队服务账号**运行、按掌舵者的 auth / 归属 / 计费，个人密钥与文件不挂上云 VM；行为变化两条（不再加载个人 secrets / 文件 / skills、共享追问须开 Team Followups）。依据：`cursor.com/changelog` 的 Dec 7, 2026 条目
- **章节二 / 阿里云 Token Plan 团队版坐席价**：标准 ¥150 / 高级 ¥550 / 尊享 ¥1,298 每坐席每月（各含 2.5 万 / 10 万 / 25 万 Credits/坐席/月），共享用量包 ¥5,000 / 62.5 万 Credits（有效期 1 个月、到期清零），仅华北2（北京）可用、不支持降配。依据：`help.aliyun.com/zh/model-studio/token-plan-quickstart`（页面更新时间 2026-12-09 14:27）与概览页「个人版或团队版」双处互证

### 变更

- **章节一 / 12-08 的 v2026.12.5 行补接替标记**：加「12-09 由 2026.12.6 接替」，沿既有「旧行标注被接替、时点表述不进历史」的写法
- **章节四 / Claude Code 与 Codex 的旧版条目降格**：原「最新 2.1.339」「最新 0.174.0」改为「前一版 2.1.339」「前一版 0.174.0」，历史正文保留
- **章节二 / 章头核查日期 2026-12-08 → 2026-12-09**：注明阿里云个人档位价未变、新客价截止日仍为 2027-01-01，另记团队版坐席价；腾讯云仍为 12-04 版文档、档位价与模型库无变

### 工程

- 外链体检 **186 条**：200 共 169 条（含 2 条首轮 `000` 的单条复检结果——`developers.openai.com/api/docs`、`platform.openai.com/docs/guides/embeddings/`）；403×10（zhihu×5、arena.ai、claude.ai、grok.com 的 Cloudflare 盾、replit、producthunt）、401×3（`api.deepseek.com` 三个入口，无 Key 的预期值）、429×1（cursor.directory）、521×1（CSDN 反爬）、301×1（`ai.google.dev/gemini-api`）、307×1（`platform.minimax.io` 客户端跳转）。**无死链**；今日新增的官方链接（Token Plan 团队版、cursor.com/changelog）均 200
- `npm run build` 通过（VitePress 1.6.4，1.73s）
- 未跑 `update_stars.sh`、未核任何 star 数字（star 由周日 20:30 的独立任务负责）
- 备注：`docs/public/ai-wiki-project-simple.png` 属约定不入库文件，出现于 `git status` 属预期，未纳入提交

---

## 2026-12-08 23:00 · 每日时效更新

> 例行日增量：核对 12-07 之后的官方口径。模型侧连续第七天静止（OpenAI 仅 12-06 的 Java SDK 5.0，Anthropic 停 12-04，Google 停 12-04，DeepSeek 停 11-13，智谱无 GLM-5.5、Kimi 仍 K3.1 Pro、MiniMax 停 12-03、阿里百炼无 qwen4.1 档）。今天的实质变化全在客户端与订阅侧：OpenClaw 主线发 **v2026.12.5**、Claude Code 出 **2.1.339**、Antigravity App **2.39.0**、ZCode **4.2.0**；另**订正**阿里云 Token Plan 新客限时价的截止日。

### 新增

- **章节一 / OpenClaw v2026.12.5**：时间线新增 `2026-12-08` 一行（12-08 10:31Z，`prerelease=false`；官方口径 **58 个 in-range PR**、未给贡献者数，另注基线剔除 v2026.12.4 的 1 个 PR #200801；当日 npm `latest`=2026.12.5、`beta`=2026.12.6-beta.3、`extended-stable`=2026.10.35）。八条 Highlight 仍是可靠性与权限边界：① Gateway 证书续期继续用上一张可用证书（承接 12.4 同名改动的加强版）；② 工具权限跟随会话（直连 Gateway 请求 / MCP Apps / ACP agent / 电话工具，需沙箱的会话不上配对设备）；③ WhatsApp 遵守会话与发送者限额，**agent 表情回应不能用于批准请求**；④ 重置会话即撤销公开分享；⑤ Claude CLI 超时不再回退换模型重跑已起过的工具；⑥ macOS Gateway 可从卡死的关闭阶段重启；⑦ Linux 从第二个 npm prefix 重装不再停掉活跃 Gateway；⑧ 长会话上下文引擎保持活跃回合可见并可在工具调用之间请求压缩。修复段记飞书评论命令绑定发送者、**量化版 DeepSeek V4.1 Flash 在工具调用间保留推理**、Responses replay 工具结果与原调用配对、Google Code Mode 首轮即可用。依据：`releases/tags/v2026.12.5` 正文 + npm `dist-tags`
- **章节四 / Claude Code 2.1.339 条目**：`2.1.337 → 2.1.339`（2.1.339 于 2026-12-07 21:23Z 发布，**跳过 2.1.338**；GitHub 已标 Latest，而截至 12-08 23:00 npm `latest` 仍停在 2.1.337，故正文注明通道位移）。要点：Haiku 5.5 进 `/model`（Bedrock / Vertex / Foundry 亦可选）、换账号 / 换组织继续对话前弹窗（含 `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`）、Code Mode 接上 Remote Control / `/background` / `/fork` 并可看运行中命令实时输出、**auto 模式内置安全检查即将下线**的警告、mod 侧 `$.model.complete` / `$.model.stream` 补 messages / tools / `from`。修复段记 worktree 被误删、CRLF / LF 混排被整体改写、resume 后首条消息发两次并计两次用量、`/btw` 后整段对话重新计费（改为跟 `promptCacheTtl`）、权限提示里中日韩文字丢失、Ctrl+C / Ctrl+D 在权限提示内失效
- **章节七 / Antigravity App 2.39.0**：`2.38.0 → 2.39.0`（2026-12-08，23 项改进 + 21 项修复）。五个主线：① 本地会话可分叉（Fork in Current Folder / Fork in New Git Worktree，带 Forked from 横幅可并排比较）；② 个人 Google 账号可填自己的 Gemini API Key，本地对话与 commit message 生成走 Gemini Developer API；③ 权限预设收敛——Default 与 Request Review 合并为默认 Request Review，与 Auto、Turbo 并列；④ 左侧栏改版（按状态分组、Pinned、统一 Customize Sidebar）+ Settings Search（`Option+Cmd+,`）；⑤ 远程会话 Move to Project 与侧栏拖拽、Agent Plugins 1.1.0、内置浏览器 Save Image、OpenTelemetry 导出、企业 MCP Store 白名单。依据：`antigravity.google/docs/changelog/` 的 `id="rel-hub-2.39.0"` 段落
- **章节七 / ZCode 4.2.0**：`4.1.2 → 4.2.0`（2026-12-08）。新功能：加油包购买、**Google 官方接口支持并可配置 Gemini 4 参数**、**MiniMax M4 与 TokenHub 聚合入口**、本应用打开的文件加入当前会话并直接预览图片、子代理重名就地提示。修复段记 agent 输出 / 思考陷入重复、Windows 卸载与更新前先校验清单（不再误删用户文件）、数据迁移可恢复、**默认模式改记忆文件前先确认**、**工作流脚本只能执行已声明命令**、附件上限 8 → 10。依据：`zcode.z.ai/changelog` 的 v4.2.0 条目

### 变更

- **章节一 / 12-07 的 v2026.12.4 行补接替标记**：加「12-08 由 2026.12.5 接替」，沿既有「旧行标注被接替、时点表述不进历史」的写法
- **章节二 / 阿里云 Token Plan 新客限时价截止日改写**：原文写「Lite 19.5 / Essential 39.5 已于 2026-11-30 23:59 结束（帮助文档仍并排展示…新订阅按 39 / 79 元计）」，改为「官方 **12-08 版**帮助文档把有效期改写成**至 2027-01-01 00:00:00（UTC+8）**（12-02 版仍写 11-30 23:59 截止，属活动续期；仅同一用户名下全部账号都没买过 Token Plan 个人版时可享）」。依据：`help.aliyun.com/zh/model-studio/token-plan-personal-overview`（页面更新时间 2026-12-08）原文「新用户限时价有效期至 2027 年 1 月 1 日 00:00:00（UTC+8）」
- **章节二 / 章头核查日期 2026-12-07 → 2026-12-08**：注明阿里云 Token Plan 行按当日更新文档重核（档位价未变、新客价截止日变更），腾讯云仍为 12-04 版文档、档位价与模型库无变

### 修复

- **订正「阿里云新客价已结束」的误判**：12-02 看到帮助文档并排展示 19.5 / 39.5 与「至 11-30 23:59:59」，据此判定活动已过期并写进正文；12-08 版文档把同一活动的有效期改成 2027-01-01，说明**该活动是续期而非终止**。教训：促销截止日应写「页面当日怎么写」，不要写成「活动已结束」这类结论式判断——续期后它立刻变假

### 工程

- 外链体检 **187 条**：200 共 169 条；403×10（zhihu×5、arena.ai、claude.ai、grok.com 的 Cloudflare 盾、replit、producthunt）、401×3（`api.deepseek.com` 三处，无 Key 的预期值）、429×1（cursor.directory）、521×1（CSDN 反爬）、307×1（`platform.minimax.io` 客户端跳转）；1 条 `000`（火山引擎控制台）单条复检 200，另 1 条 `000` 是抓取正则截断出的伪 URL。**无死链**，今日改动未引入新外链
- `npm run build` 通过（VitePress 1.6.4，1.68s）
- 未跑 `update_stars.sh`、未核任何 star 数字（star 由周日 20:30 的独立任务负责）
- 备注：`docs/public/ai-wiki-project-simple.png` 属约定不入库文件，出现于 `git status` 属预期，未纳入提交

---

## 2026-12-07 23:00 · 每日时效更新

> 例行日增量：核对 12-06 之后的官方口径。模型侧连续第六天静止——OpenAI、Anthropic、Google 三家 changelog 均停 12-04，DeepSeek 停 11-13，智谱 / Kimi / 阿里 / MiniMax 无新条目。实质变化两处：OpenClaw 主线发 **v2026.12.4**；腾讯云 Token Plan 通用线模型库按官方 12-04 版帮助文档**补列**（本书此前停在 12-02 口径）。

### 新增

- **章节一 / OpenClaw v2026.12.4**：时间线新增 `2026-12-07` 一行（12-07 00:27Z，`prerelease=false`；官方口径 **161 个 in-range PR**、未给贡献者数，另注基线剔除 v2026.12.3 的 1 个 PR #211718；当日 npm `latest`=2026.12.4、`beta`=2026.12.6-beta.2、`extended-stable`=2026.10.35）。八条 Highlight 全在可靠性与权限边界：① 共享会话重启恢复收紧（原请求者未保存 + 他人已加入时，中断的工作不再以属主权限续跑）；② 模型权限扩到 Talk / 转写 / 媒体生成；③ 重启保留已受理的追问与子结果；④ 仓库型任务可下发到配对设备与云 worker（先检出指定分支 / tag / commit）；⑤ Gateway 证书续期不断连；⑥ Claude / Codex 的 ACP 会话更稳；⑦ 分设的 Ollama 对话 / 视觉服务器按配置生效；⑧ Linux 重装保留 Gateway 设置。Changes 段记 **WebChat Send now**、媒体模型列表改为示例制、**捆绑 Codex app-server 升至 0.174.0**。依据：`releases/tags/v2026.12.4` 正文 + npm `dist-tags`
- **章节二 / 腾讯云通用线模型库补列**：按 `cloud.tencent.com.cn/document/product/1823/130060`（最近更新 2026-12-04 21:02）在「模型」列补 **Auto**（`tc-code-latest` 智能路由）、**GLM-5.3-Flash**、**MiniMax-M3**、**DeepSeek-V4.1-Flash-1017 原厂直供**（`deepseek/deepseek-flash`），并给 **Kimi K2.7 Code** 标注 **2027-01-07 下线**

### 变更

- **章节一 / 12-05 的 v2026.12.3 行补接替标记**：「官方未给 PR / 贡献者数」后加「12-07 由 2026.12.4 接替」，「截至当日 npm latest 指向该版」保留当时态。按既有「旧行标注被接替、时点表述不进历史」的写法
- **章节二 / 「DeepSeek 原厂直供 12-10 下线」加边界说明**：原文只说两档原厂直供将下线，易被读成「原厂直供整线消失」；按官方模型表补「下线只覆盖旧的 V4 原厂直供 ID，`deepseek/deepseek-flash`（对应 V4.1-Flash-1017）未给下线日」
- **章节二 / 章头核查日期 2026-12-02 → 2026-12-07**：注明「阿里云、腾讯云两行按当日官方帮助文档重核：档位价未变，腾讯云通用线模型库按 12-04 版文档补列」

### 修复

- 无。今日未发现需要订正的事实错误

### 工程

- 外链体检 **186 条**：200 共 170 条；403×10（zhihu×5、arena.ai、claude.ai、grok.com 的 Cloudflare 盾、replit、producthunt）、401×3（`api.deepseek.com` 三处，无 Key 的预期值）、429×1（cursor.directory）、521×1（CSDN 反爬）、307×1（`platform.minimax.io` 客户端跳转）；**无死链**。今日改动未引入新外链
- `npm run build` 通过（VitePress 1.6.4，1.83s）
- 未跑 `update_stars.sh`、未核任何 star 数字（star 由周日 20:30 的独立任务负责）
- 备注：`docs/public/ai-wiki-project-simple.png` 属约定不入库文件，出现于 `git status` 属预期，未纳入提交

---

## 2026-12-06 23:00 · 每日时效更新

> 例行日增量：核对 12-05 之后的官方口径。周六日各家 API 侧几乎全静——OpenAI、Anthropic、Google、DeepSeek 的 changelog 全部停在 12-04，MiniMax 发布记录停在 12-03，Codex 只有 alpha 迭代。唯一实质变化在 LTS 线：OpenClaw `extended-stable` 的 **2026.10.35**。

### 新增

- **章节一 / OpenClaw extended-stable 2026.10.35**：时间线新增 `2026-12-06` 一行（12-06 00:11Z，`prerelease=false`，**接替 11-26 的 2026.10.34**；官方口径 **272 个 in-range PR**，范围 `v2026.10.34` 至 `de59408`）。官方定位「这一版聚焦稳定性与安全修复，而非新功能」，五组 Highlight 均为可靠性线：① Doctor 在更新中途校验时不再重启 Gateway、改过协议或走 Tailscale Serve / Funnel 的健康实例也能通过校验；② 子代理结果回来时保留用户已选模型、排队的 Codex 追问走订阅通道、ACP 断连后补回完整回复；③ WhatsApp 在老客户端退役时保持连接、Slack 纯文本线程回复能投递到跑着的回合、Telegram 恢复 ACP 实时回复；④ `/model` 可切到已发现的 native 模型、目录刷新时续期将过期的 OpenAI 登录、单 provider 配置不全时目录仍可用；⑤ 控制台 UI 三处（加载中发消息不卡空闲会话、空闲标签页不反复拉模型、重载前提示未保存编辑）。修复里记了 **agent 进度播报的安全加固**、Gateway 崩溃上报与保留数据库续启、孤儿 Gateway / Codex 进程清理、**Bedrock 上的长 Claude 会话**、Chat Completions 空工具列表、Ollama 命名空间与图像保留、飞书长消息期间 Gateway 保持响应、WSL2 Chrome 下载、记忆大导入时 wiki 搜索。分发只含核心 npm 包与 Gateway Docker 镜像，**不含原生应用**。依据：`releases/tags/v2026.10.35`（`published_at` 2026-12-06T00:11:19Z、正文「gateway-only `extended-stable` release」+ 完整贡献记录段）+ npm `dist-tags`（当日 `latest`=2026.12.3、`beta`=2026.12.6-beta.1、`extended-stable`=2026.10.35）

### 变更

- **章节一 / LTS 接替标记同步三处**：11-26 的 2026.10.34 行补「12-06 由 2026.10.35 接替」；12-03 的 v2026.12.2 行尾「同期 extended-stable 仍为 2026.10.34」补「（12-06 由 2026.10.35 接替）」保留当时态；09-19 行的渠道总结「现 extended-stable 为 2026.10.34」→「**2026.10.35**」，接替链补「12-06 由 2026.10.35 接班」。依据同上；三处均按既有「旧行标注被接替、总结行只留当前值」的写法处理

### 修复

- 无。今日未发现需要订正的事实错误

### 工程

- 外链体检 **187 条**：200 共 166 条；403×8（zhihu×5、claude.ai、grok.com 的 Cloudflare 盾、replit、producthunt）、429×1（cursor.directory）、521×1（CSDN 反爬）、401×3（`api.deepseek.com` 三处，无 Key 的预期值）、307×1（`platform.minimax.io` 客户端跳转，浏览器可开）；`devin.ai/desktop`、`jina.ai`、`ragflow.io`、`api.deepseek.com` 四条并发期 `URLError`，单条复检分别 200 / 200 / 200 / 401，**无死链**
- 提取脚本会把反引号并进 URL（`api.deepseek.com/anthropic\`` 等 5 条），按老规矩脱反引号后不计入死链
- `npm run build` 通过（VitePress 1.6.4）
- 未跑 `update_stars.sh`、未核任何 star 数字（star 由周日 20:30 的独立任务负责，本条日志与之无重叠）

---

## 2026-12-06 20:30 · 每周 star 专项刷新

> 例行周增量，只刷 star 数字，不动版本号 / 价格 / 模型清单。

### 工程

- `scripts/update_stars.sh --apply` 刷新 **42 处 / 9 个文件**（ch01、ch04、ch05、ch06、ch07、ch08、ch09、ch10、ch12），清单 **51 条 / 41 个仓库**，`--check` 全绿（51 条已是最新，退出码 0）
- 涨幅最大三家：**`anthropics/skills` 198.7K → 205.0K**、**`deepseek-ai/deepseek-harness` 285.4K → 291.4K**、**`nousresearch/hermes-agent` 265.3K → 268.7K**；旗舰 `openclaw/openclaw` 395.0K → 395.7K
- ⚠️ **`microsoft/agent-framework` 从 404 变成 200，但 `stargazers_count` 只有 179**（仓库今日仍有 push、描述与原仓库一致，疑为公开可见性刚切换、星数被重置）。页面写 14.7K，写 179 会把数字降到 1%，属不可自动采纳 → 本周**把该条目从清单中注释停用**，页面数字与「链接改指 Learn 文档」的说明均不动；文件内留了复查条件（star ≥ 10000 或官方说明后去掉注释即恢复）
- 清单调整：**新增 `generalaction/emdash`**（ch07 IDE/ADE 表 5.8K → 6.3K）。该行与第 203 行同名链接重名，片段用 `generalaction/emdash)** | 开源` 保证行级唯一；**Warp 那处「2026-04-28 开源核心产品（65K star）」是开源时快照，按脚本既有约定不入清单**
- 四舍五入边界抖动一次：`anthropics/skills` 实测 204,95x，`--apply` 记 205.0K、`--check` 一度报 204.9K，再 `--apply` 一次收敛（脚本未改）
- 环境：开工时 7 个文件带未提交 star 改动（11-29 本周更残留），先 stash 再 `git pull --rebase`，本次以实测值重写后该 stash 已无内容需要 → 予以丢弃
- `npm run build` 通过（VitePress 1.6.4，1.82s）

---

## 2026-12-05 23:00 · 每日时效更新

> 例行日增量：核对 12-04 之后的官方口径。**模型侧今天动了两处，但都不在 changelog 里**——MiniMax **M4**（12-03）与阿里 **Qwen4-35B-A3B** 开源（12-03）都来自「模型清单页 / Legacy 表 / Hugging Face 官方组织」，四家 API changelog 本身全停更（OpenAI 12-03、Google 12-04、Anthropic 12-04 仅企业侧 File checks、DeepSeek 11-13）。工具侧各进一版：Claude Code 2.1.337、OpenClaw v2026.12.3。

### 新增

- **章节三 / MiniMax M4**：MiniMax 行由「M3.1 Flash 单档」改写为「**M4 旗舰 + M3.1 Flash 轻量 + M3 入 Legacy**」。旧值「**MiniMax M3.1 Flash**…另有音乐、语音、视频模型」→ 新值「**MiniMax M4**（2026-12-03 发布的**开源权重旗舰**，官方口径 **2.74T 总参、原生多模态、1M 上下文**，定位「算力受限下继续抬智能」、重点补长程编码；按量 **$0.80 / $3.10**、缓存读 $0.05）+ **M3.1 Flash**（不变，$0.15 / $0.60、缓存 $0.015）+ **M3 已移入 Legacy 并永久 5 折**（≤512K 输入 $0.30 / $1.20，>512K $0.60 / $2.40）」。同章模型速查表补 **MiniMax M4** 一行。依据：`platform.minimax.io/docs/release-notes`（Dec. 3, 2026 · MiniMax M4）+ `docs/guides/models-intro.md`（2.74T natively multimodal open-weight flagship、1M）+ `docs/pricing/overview.md`（主力表只剩 M4 与 M3.1-Flash，M3 整表挪进 Legacy Models 并标 Permanent 50% off）
- **章节三 / Qwen4 开源首批落地**：阿里行旧值「**权重不开放**——官方只说「中小尺寸 Qwen4 将陆续开源」，截至 11-18 未落地」→ 新值「**旗舰权重仍不开放**，但中小尺寸已落地：**Qwen4-35B-A3B**（**2026-12-03** 以 Apache 2.0 发在 HF 的 Qwen 官方组织）——35B 总参 / 每步约 3B 激活（另有 20B n-gram embedding 与 2B MTP）、原生多模态、1M 上下文；托管版在 Qwen Cloud 以 `qwen4-35b-a3b` 提供，**$0.06 / $0.36**、隐式缓存 $0.003（输出 128K、思考态 256K）」。依据：HF `Qwen/Qwen4-35B-A3B` 模型卡（apache-2.0、参数构成、1M）+ `www.qwencloud.com/models/qwen4-35b-a3b`（定价与上下文）+ HF API 创建时间 2026-12-03T02:45Z
- **章节二 / MiniMax 套餐更名 M Plan**：旧值「**MiniMax Token Plan**…Plus 49 / Max 119 / Ultra 469 元，仅 MiniMax 系列（**M3**、M2.7、图像、语音）」→ 新值「**MiniMax M Plan**（原 Token Plan）…四档 **Go / Explore / Build / Scale**，原 Plus / Max / Ultra 依次可升至 Go / Explore / Build、**Scale** 为新增更高档，**官方称升级后价格与语言模型额度不变**；模型为 **M4 + M3.1 Flash**（另有 H3 视频 / 图像、语音）；用量倍数 1× / 3× / 7.5× / 11.5×，Go–Build 档上 M4、图像、视频**只计周额度、不占 5 小时额度**；旧 Token Plan 可原价续费留任，**升级后不可回退**、历史折扣（无限额度、150% 周额度）不再适用」。连带在章首「命名迁移」提示里补一句。依据：`docs/m-plan/intro.md` + `docs/m-plan/token-plan-notice.md`（升级对照表、「your price and language model usage limits stay the same」）+ `minimax.io/m-plan`
- **章节一 / OpenClaw v2026.12.3**：新增 `2026-12-05` 一行（12-05 02:39Z，`prerelease=false`）。三条：① **Talk 接上 Gemini 4**（对话可选 **Gemini 4 Live**，并可选「按摄像头看到的内容作答」，或选 **Gemini 4 Live Translate** 把对方语音直接译成设定语言；**Google Talk 默认模型未变**）；② **插件安装加闸**（被中断的安装在其能力获批前不许加载）；③ **模型故障转移不再重复跑命令**（工具调用卡住换备用模型、CLI 模型续不上再换一个、撞限速后不重跑已执行命令）。两条行为改动：`Stop` 只作用于正在跑的回合（无聊天来源也生效，并报告停了什么）；**部分重置改显式开关**（新库挡住整库重置时默认「取消」，无人值守须 `--allow-partial`）。修复集中在权限与连接、ACP / 长对话重开后的历史恢复、Slack 与飞书线程内追问落回同一会话、Windows 旧 npm 装的 Gateway 可被 `doctor` 救回。依据：`releases/tags/v2026.12.3`（body 未给 PR / 贡献者数，故不写规模口径）+ npm `dist-tags`（当日 `latest`=2026.12.3、`beta`=2026.12.6-beta.1、`extended-stable`=2026.10.34）

### 变更

- **章节四 / Claude Code**：旧值「最新 **2.1.336**（2026-12-03 20:16Z）」→ 新值「最新 **2.1.337**（2026-12-04 19:25Z）」，2.1.336 降为「前一版」。要点：① **终端内直接装插件**——`/plugin install <git address>`，粘贴 `git@` / `https://` / `owner/repo` 即装即用；② **技能可转后台**（Desktop、云会话与 Remote Control 支持，第三方 provider 除外；frontmatter 写 `background: false` 则强制留在对话里）；③ **钩子能分辨 MCP 服务器是否内置**——服务器详情新增 `built_in`（Claude Desktop 会给会跑命令、能控电脑的自家服务器打标记）；④ mod 侧补 `overflowY="scroll"`、`ui.key` 无修饰键组合、`Progress` 转圈、`Button` 里塞 `Box`/`Image` 拼图片卡、Markdown 文件路径可点。修复：**压缩后丢 git 分支与状态**、多行命令复制到 shell 模式带缩进跑错、**高亮关闭时上千小 hunk 的长 diff 冻住**、fork 仍在开的会话后 `/loop` **跑两遍**、`git color.ui=always` 时 `/diff` 显示「No diff content」、`--allowedTools`/`--tools` 留旧工具名或裸 `*` 致启动失败（2.1.333 回归）。依据：`releases/tags/v2.1.337`（12-04 19:25Z，`prerelease=false`）+ npm `latest`
- **章节二 / 腾讯云通用线模型库**：旧值「…**MiniMax-M3.1-Flash**、MiMo-V2.6-Flash、Hy4 系等」→ 新值「…**MiniMax-M4** / M3.1-Flash、MiMo-V2.6-Flash、**Step 5**、Hy4 系等」；Hy 线补 **Hy3（2026-12-30 下线）**；选型建议里「覆盖 …MiniMax-M3」改为「MiniMax-M4 / M3.1-Flash」。依据：`cloud.tencent.com.cn/document/product/1823/130060`（最近更新 2026-12-04 21:02；通用线 Model ID 表已新增 `minimax-m4` 与 `step-5`，Hy 线写明 Hy3 12-30 下线）
- **与上次判断的出入（方法性纠错）**：12-04 判「模型侧第五天静止」，今天证明**「静止」这个结论只覆盖 changelog**。M4 与 Qwen4 开源都发生在 12-03，当天 changelog 里一行都没有：M4 只出现在 `release-notes` 的日期目录与 `models-intro` 表，Qwen4 只出现在 HF 官方组织与 Qwen Cloud 模型页。今后每天除四家 changelog 外，必须扫**模型清单 / Legacy 表 / 官方 HF 组织**——否则「开源权重」「主力档换代」这类不发新闻的变化会连续漏掉。

### 修复

- 无新增死链。ch02 的 12-07 Hy4 preview、12-10 DeepSeek 原厂直供下线仍在未来，表述不变；新增的 **12-30 Hy3 下线**按「将于」写法记入。

### 工程

- 外链体检 186 条：171 条 200；401 × 3（`api.deepseek.com` 三端点无 Key）、403 × 8（zhihu × 5、`claude.ai`、`arena.ai`、`replit.com`、`producthunt`、`grok.com` 盾）、429 × 1（`cursor.directory`）、307 × 1（`platform.minimax.io` 为 Next.js 客户端跳转，页面可正常打开，保留）
- ⚠️ 发现但未写入：**OpenCode 有 v2.x 发布线**（`anomalyco/opencode` 12-04 发 v2.4.5），但 npm `opencode-ai` 的 `latest` 仍是 1.19.6、正文也未标版本号，两条通道关系无法确证，按「不确证不写」处理
- 聚合稿陷阱复现：多份 12-05 日报称 M4、Qwen4 开源「今日发布」，官方日期均为 **12-03**——一律按官方日期写，不跟聚合稿的「今日」
- 环境：开工时 7 个文件带未提交 star 改动（周更残留），stash 后作业，完成后还原为未提交状态，未纳入本次提交
- 构建通过（1.64s）

## 2026-12-04 23:00 · 每日时效更新

> 例行日增量：核对 12-03 之后的官方口径。**模型侧第五天静止**——OpenAI changelog 仍停 12-03 的 Health alerts（可观测性，非模型）、Google 12-04 只加了「隐式缓存可落盘」这一条能力（无新档、无改价）、Anthropic 12-03 发的是 Terraform provider beta（非模型）、DeepSeek 停 11-13、智谱定价页与模型清单无变、Kimi / 阿里 / MiniMax 均无变。今日实质变化全在**工具侧，且都是当日新版本**：Claude Code 一天内连发两版、Codex 进 0.174.0、OpenClaw 出补丁版 2026.12.2、Antigravity App 到 2.38.0。

### 新增

- **章节一 / OpenClaw v2026.12.2**：新增 `2026-12-03` 一行（12-03 20:44Z，`prerelease=false`）。官方定位**补丁版**，聚焦更新、长对话、记忆与模型登录的可靠性，口径 **65 个 PR / 43 个直接提交 / 38 位贡献者**；当日 npm `latest` 与 `beta` 均指向该版，`extended-stable` 仍为 **2026.10.34**。四条值得记：① **Google Antigravity 进模型选择器**（把独立 ACP 运行时放进 Gateway 主机的 `PATH`、配好 helper 与登录方式并登录后刷新 Models；普通工具权限仍走 OpenClaw 审批，部分固定选项的提示仍需交互式 Antigravity 客户端）；② **Gemini 4 Neon / Carbon 可用 Gemini API Key 跑**，不再只认 Google AI Ultra，套餐请求失败时回落到已配 Key、按 Gemini API 价计费并在 Usage 显示；③ **MiniMax Music 3.0 接入**（API Key 与 OAuth 两条路），但 **Music 2.6 仍是默认**，且官方**已停掉音乐 API 免费档**（免费模型 ID 仍在列表里，付费访问只对既有付费用户开放）；④ **Z.AI 侧修正** Coding Plan 识别、GLM-5.4 思考设置与上下文上限，并为 Standard API 补 **GLM-5.3-FlashX / GLM-5.3-FlashX-Legal**。另两条体验改动：没配模型时直接打开 Settings → Models；长对话在小上下文模型上不再直接报超限，改为多摘要一部分旧对话、保留待发消息后继续。依据：`releases/tags/v2026.12.2` + `CHANGELOG/2026.12.2.md`（两处 PR 与贡献者数一致）+ npm `dist-tags`

### 变更

- **章节四 / Claude Code**：旧值「最新 **2.1.335**（2026-12-03）」→ 新值「最新 **2.1.336**（2026-12-03 20:16Z）」，2.1.335 降为「前一版」。要点：① **企业托管面打通**——Enterprise Admin Console 管理的组织会把**控制台里配的 hooks 与状态行**下发到 Claude Code（含此前只存在控制台里的钩子），且 **Bedrock / Mantle / Google Cloud Agent Platform / Microsoft Foundry 四种连接都能配 base URL**，Bedrock 代理可走 IdP 登录（管理员登记 `/gateway-sign-in/callback` 后 `/login`）；`/status` 新增两行说明所选 AWS profile 与登录方式同 `ANTHROPIC_BASE_URL` 的关系，并新增托管项 **`allowedAdminConsoleOrgUUIDs`**（登录后套用指定组织设置，且不像 `forceLoginOrgUUID` 那样禁掉 API Key / token）；② **`/help` 命令列表可搜索**（搜索框改单行输入）；③ 桌面版终端（macOS / Linux）**文件名可点、链接带标签**；④ **Remote Control 能代答同进程 agent 队友的权限询问**；⑤ mod 侧新增 `$.process.open`（长驻子进程）与 `view.isScrolledBack`（判断全屏转录是否滚离底部），`claude plugin validate` 对 `bin/` 里带文件的插件给警告（claude.ai 拒收，`--strict` 判失败），自动压缩放弃时明说一行，Artifact 列表补「上次打开时间」；新增 `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`（只放宽 Agent SDK 与云会话后台命令时限）与 `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`。修复集中在长尾卡顿：一次编辑改掉上千行会冻住（超长 diff 改显示行数、`ctrl+o` 看全文）、git 慢时退出 worktree 会话空等最多 10 分钟、`git status` 极慢的仓库里子代理与 `/clear` 首个请求各等 30 秒、HTTP MCP 变更通知曾让工具迟到最多 25 秒。依据：`releases/tags/v2.1.336`（12-03 20:16Z，`prerelease=false`）+ npm `latest`
- **章节四 / Codex CLI**：旧值「最新 **0.173.0**（2026-12-02）」→ 新值「最新 **0.174.0**（2026-12-04）」，0.173.0 降为「前一版」。要点：① **云会话进终端**——`codex --cloud` 开 Cloud 对话、`codex resume --cloud` 重开，`--env <ENV_ID>` 选环境，终端记住每个项目选过的环境；② **Agent Command Center 把本地与已连接的 Cloud 任务并列**，开 `features.tui_workspace` 可在宽终端把任务列表停靠在全屏对话旁并拖拽调宽；③ **`/diff` 在聊天旁并排评审**，点文件引用整段高亮被引用的行区间，支持的终端可在回复里预览本地 Markdown 图片；④ **推理摘要可选 Auto / Concise / Detailed / None**（`/config` 的 Sessions，OpenAI 模型在终端默认 Auto）；⑤ 终端登录默认提供 **Google Cloud Vertex AI 与自定义网关**引导，兼容的 HTTPS 网关可从 `/models` 填出模型选择器；⑥ **`/status` 改成分页报告**（实时用量、限速、已确认权限，可复制单字段或整份）。修复：Cloud 断连后可补回漏掉的回复 / 保住草稿 / 等历史追上再发排队消息（自动重连失败按 `Ctrl+R`）、只读对话反复 resume 后仍保持限制、Linux / Windows 沙箱在目录经符号链接或 junction 可达时仍执行文件系统限制、`codex exec` 新对话遵循已配审批。依据：`releases/tags/rust-v0.174.0`（12-04 02:05Z，`prerelease=false`）+ npm `latest`（alpha 0.176.0-alpha.7 不写）
- **章节七 / Antigravity App**：旧值「App 最新 **2.37.0**（2026-11-30）」→ 新值「App 最新 **2.38.0**（2026-12-03）」，2.37.0 降为「前一版」。要点：① **定时自动化可在同一对话里连续跑**（建 / 改自动化时在 Runs in 下拉选「Same conversation each run」或「New conversation each run」）；② 设置 → Account 新增 **Hide name and email**，投屏 / 直播时一并遮掉显示名、邮箱与头像；③ 消息框的**上下文与额度指示器**做成开关（设置 → Appearance 与 Advanced Settings，个人套餐默认可见、默认关闭）；④ **内置浏览器按站点管 cookie**（可列、单独删、一键清该账号全部内置浏览器数据），agent 打开的内置标签页默认静音、用户标签页在 agent 操作期间也自动静音；另放宽大文件附件的本地读取。12 项改进 + 22 项修复。CLI 仍为 **1.5.16**（本轮官方 changelog 的 `rel-cli-*` 最大版本未动）。依据：`antigravity.google/docs/changelog` 的 `rel-hub-2.38.0` 条目
- **章节三 / Gemini 4 隐式缓存可落盘**：在 Google 行补一句「**12-04 起 Gemini 4 的隐式缓存可落盘**——被逐出的缓存前缀能存进加密 SSD 最多 12 小时以提高命中率，**不额外收存储费**（申请零数据保留 ZDR 的项目仍只用内存缓存）」。这是**价格相关的能力变化**（缓存命中率影响实际单价），故写入；12-03 的「对话中途改系统指令（Public Preview）」属 Interactions API 预览能力，未写入。依据：`ai.google.dev/gemini-api/docs/changelog`（December 4, 2026 / December 3, 2026 两条）
- **与上次判断的出入（非纠错，属节奏）**：昨天记 Claude Code 最新为 2.1.335（12-03 00:17Z），今天 2.1.336 于**同一天 20:16Z** 发布——同一日历日内两版。日增量应取「当日最后一版」，判版本时不能只看日期。

### 修复

- 无（今日外链体检无新增死链；ch02 的 12-07 Hy4 preview 下线、12-10 DeepSeek 原厂直供下线均仍在未来，表述不变）

### 工程

- 外链体检 186 条：170 条 200；401 × 3（`api.deepseek.com` 三端点，无 Key 属正常）、403 × 10（zhihu × 5、`claude.ai`、`arena.ai`、`replit.com`、`producthunt`、`grok.com` 的 Cloudflare 盾）、429 × 1（`cursor.directory`）；2 条 `000` 单条复检：`volcengine.com/activity/codingplan` 复检 200，`bilibili.com/video/BV1xx411c7mD` 复检仍无响应
- ⚠️ 待定：`chapter07` 第 200 行「AI IDE 对比评测」指向 `BV1xx411c7mD`，B 站 API 查得该 BV 对应 **aid=2「字幕君交流场所」**（2009 年的站点测试视频），并非评测内容，疑为占位 ID。无法确证正确替代，**本次未改**，留待维护者确认
- 构建通过（1.63s）

## 2026-12-03 23:00 · 每日时效更新

> 例行日增量：核对 12-02 之后的官方口径。今日两条**模型侧**实质变化分别出在 Google 与智谱：Google 12-01 把 **Gemini 4 Argon 列入弃用**（12-15 起 API 自动路由到 Carbon），12-02 又发了 **Gemini 4 Live / Live Translate**；智谱 **GLM-5.4 的按量 API 于 12-02 正式开放**，价格与 GLM-5.3 相同——此前连续十天写的「只走套餐、无公开单价」到期作废。工具侧只有 Claude Code 进一版（2.1.335）；OpenAI / Anthropic / DeepSeek / Kimi / 阿里 / MiniMax / 腾讯混元 / Mistral 均无模型变动。

### 新增

- **章节三 / Google 语音线**：Google 行补 **Gemini 4 Live（`gemini-4-live`）与 Gemini 4 Live Translate（`gemini-4-live-translate`）**（12-02）：把快速对话与后台推理并到同一个端点（省掉 `thinking_level` 或设 `MINIMAL` 时首字延迟比 3.8 Live 快 3 倍以上，给 `LOW`/`MEDIUM`/`HIGH` 走多步推理与异步工具），Token 价与 3.8 Live / 3.5 Live Translate **完全一致**（输入 $0.75 文本、$3.00 或 $0.005/分钟音频、$1.00 或 $0.002/分钟图像视频；输出 $4.50 文本、$12.00 或 $0.018/分钟音频），且仍有免费档；弃用表把 3.8 Live 的替换目标指向 4 Live，但**未给下线日**。依据：`ai.google.dev/gemini-api/docs/changelog`（December 2, 2026 两条）+ `docs/pricing#gemini-4-live` + `docs/deprecations`（新增 `gemini-4-live` / `gemini-4-live-translate` 行，均「No shutdown date announced」）

### 变更

- **章节三 / Gemini 4 Argon 弃用**：旧值「四个 Gemini 4 档位在弃用表上**都没有下线日期**」→ 新值「**Argon 于 2026-12-15 停止服务**：AI Studio 不再能选，`gemini-4-argon` 的 API 请求**自动路由到 `gemini-4-carbon`** 并按 Carbon 价计费；Carbon / Hydrogen / Neon 三档仍无下线日」。连带在同章表格下的提示里加一条选型陷阱（别再以 Argon 为基线，Carbon 同价但思考 token 更多）。依据：release notes 12-01 条目 + 弃用表 `gemini-4-models`（Argon release 2026-10-13 / shutdown **2026-12-15** / replacement `gemini-4-carbon`）+ Carbon 迁移指南
- **章节三 / 智谱 GLM-5.4 API 开放**：旧值「⚠️ **Model API 未开放**……**没有公开的 per-token 价格**」→ 新值「**2026-12-02 已开放**：模型代码 `glm-5.4`，国际站 **$1.40 / $0.26 缓存命中 / $4.40**，国内 **¥8 / ¥2 / ¥28** 每百万 token（缓存存储限时免费），与 GLM-5.3 **同价**；`thinking.type` 只接受 `enabled`、`reasoning_effort` 取 low / high / max（默认 max）、流式工具调用建议 `stream` + `tool_stream` 同开；**权重仍未开源**」。连带改选型建议里「只有 Coding Plan 能用、API 未开放，按 token 计费仍走 5.3」的旧口径。依据：`docs.z.ai/guides/llm/glm-5.4`（How to Use → Model API）+ `docs.z.ai/guides/overview/pricing`（Latest Models 表）+ `docs.bigmodel.cn/cn/guide/start/pricing`（国内 ¥8/¥28）+ 迁移指南 `migrate-to-glm-new`
- **章节四 / Claude Code**：旧值「最新 **2.1.334**（2026-12-01）」→ 新值「最新 **2.1.335**（2026-12-03）」，2.1.334 降为「前一版」。要点：`claude mcp add --web` 在终端把远程 MCP 服务器加成 claude.ai 连接器；新增 **`/claude-api harness-audit`** 扫「为旧模型写的 harness 代码」（循环上限、子代理、上下文管理、注入提醒、会话启动代码）并给 diff，配套 `prompt-audit` 加严；新增 **`Interrupt` 钩子事件**，`session.stop` 补 `source` / `via`；Tab 补全铺到 `/model`、`/effort`、`/mcp`、`/advisor`、`/tui`、`/color`；全屏下点回复里的文件路径可在聊天右侧打开并定位到行；云会话可加载仓库 `.claude/skills`；`/access` 看验证计划。行为变化：企业关掉「Allow local MCP servers」后本地 MCP 会被停、macOS computer use 换更严的安全规则。依据：`anthropics/claude-code` release `v2.1.335`（12-03 00:17Z，`prerelease=false`）+ npm `latest`
- **章节四 + 章节七 / Antigravity 第三方模型**：旧值「Claude Sonnet 4.6 / Opus 4.6 与 gpt-oss-120b」→ 新值「**Claude Sonnet 5.5 / Opus 5.5**」——官方模型页已不再列 4.6 两档与 gpt-oss-120b；并补一句免费档只有 Gemini 4 Neon / Carbon / Hydrogen 三档，Argon 与 Claude 需付费 Google AI Pro。依据：`antigravity.google/docs/models` 的模型选择器清单（按套餐分组）
- **与上次判断的出入**：11-26 到 11-29 连续四天判「Antigravity 11-30 下线 Argon / 3.8 Flash」是中文聚合稿编的、官方无条目，故未写。今天官方 changelog 确有 **Argon 弃用**，但**日期是 12-15 不是 11-30**、形态是「API 自动路由到 Carbon」而非「下线」；**3.8 Flash 至今在弃用表上仍是「No shutdown date announced」，Antigravity 里也仍可选**。→ 当时「不写」的结论仍成立（传闻的细节全错），今天按官方条目补写
- **与上次判断的出入（续）**：12-01 已把「Argon / Carbon 12-01 起 $4/$20」写进正文注释，却漏了同章编程场景对比表里的「$2 / $10（推广价）」——同章两处打架，今天一并修正（老坑：改一处要回扫同章表格）

### 修复

- **章节三 / 编程场景对比表**：`Gemini 4 Carbon` 单价「$2 / $10（推广价）」→「**$4 / $20**」，与正文注释及 12-01 起生效的 Standard 价对齐

### 工程

- 外链体检 186 条：170 条 200；401 × 3（`api.deepseek.com` 三端点，无 Key 属正常）、403 × 10（zhihu × 5、`claude.ai`、`arena.ai`、`replit.com`、`producthunt`、`grok.com` 的 Cloudflare 盾）、521 × 1（CSDN 反爬）、429 × 1（`cursor.directory`）；1 条 `000`（`warp.dev`）单条复检 200
- 构建通过（1.74s）

## 2026-12-02 23:00 · 每日时效更新

> 例行日增量：核对 12-01 之后的官方口径。**模型侧第四天完全静止**——OpenAI changelog 停在 11-24、Google 四档价与模型页无变（3.8 / 3.6 Flash 的推广价到 12-31 属既有条目）、Anthropic 12-01 只发了 Claude Managed Agents 的 Bedrock 测试版（非模型）、DeepSeek 停在 11-13、Kimi 停更在 10 月、智谱 GLM-5.4 仍只走套餐通道。今日实质变化集中在**工具与产品形态**：OpenClaw 交出月更大版本、Claude Code 与 Codex 各进一版，以及一件昨天漏掉的大事——**Cursor 正式更名为 Grok Build**。

### 新增

- **章节一 / 最新动态**：新增 `2026-12-02 · v2026.12.1` 一行。官方口径 **3,184 个 PR / 280 个直接提交 / 180 位贡献者**（release body 折算写作 3,466 commits），12-02 05:55Z 发布，当日 npm `latest` 与 `beta` 均指向该版。三条 Highlight 都是能力线：① **Code Mode** 让 agent 不再每步停下来思考，改为把若干动作合并连续执行，更快、更省 token，审批与权限照旧；长命令运行中可插话 Steering、只读步骤后可由兜底模型收尾、长静默命令走自己的超时；② **Tool Search** 按需取工具说明，插件再多也不把全部指令塞进每条消息（本地 Ollama 仍默认直挂 `web_search` / `web_fetch` / `memory_search` / `memory_get`；长网页与分页结果改用模型完整结果预算，不再卡 20,000 字符）；③ **Templates** 把 agent 的指令、技能、插件与定时任务打包成可分享起点，**不含聊天记录、记忆与凭证**，入口 `Customize > Templates`，`openclaw templates add ./my-template` 免重启装本地模板。依据：`releases/tags/v2026.12.1`（`prerelease=false`）+ `CHANGELOG/2026.12.1.md`，两处 PR 与贡献者数一致

### 变更

- **章节七 / Cursor → Grok Build（改名，全章 8 处 + ch05 / ch06 目录条目）**：旧值「**Cursor**，归属 Anysphere（8-14 起 SpaceX 全资子公司）」→ 新值「**Grok Build（原 Cursor）**」。要点：① 原 Cursor 桌面端成为 **Grok Build 桌面版**，IDE、历史 Agent 会话、云端 Agent 与第三方模型全部照旧，仍可调 Anthropic / Google / 开源模型；② 原 **Grok Build TUI** 转为配套终端工具并接手 Cursor 的 agent harness；③ **Agents Window 从底层重写**，不再架在 IDE 的 VS Code 内部结构上，重活挪进 worker 线程，官方称加载更快、内存更省、响应快 **3 倍**，按「同时管几十上百个 agent」设计，即日**开放公测**、数周内扩大；④ 同批功能：多人共享上下文的 **Projects**、部署成 URL 的 **Apps**、**Agents SDK**、本地与云端 **computer use**、合上笔记本仍跑的 SSH agent。依据：官方公告 `grok.com/news/cursor-is-now-grok-build` + `cursor.com` 全站横幅 + 环球网 / 北方网 / 新浪财经三家同日报道（12-01）
- **章节四 / Claude Code**：旧值「最新 **2.1.333**（2026-11-30）」→ 新值「最新 **2.1.334**（2026-12-01）」，原 2.1.333 降为「前一版」。要点：**`/model` 加搜索框**（模型数 > 25 时出现）、**`/code-review` 的 `REVIEW.md` 支持目录级**（顺改动所在目录往上找）、`/config` 新增 **Auto-compact window** 一行、mod 面板可占满终端（`placement: "full"` + `Client` 的 `autoFocus`）、`modelPricing` 补 `cacheWrite5m` / `cacheWrite1h`（Haiku 5.5 另有 `longPrompt`）、`claude gateway --config <file> --check config` 只校验不启动、Windows on Arm 补 `/desktop`。修复侧以 Code Mode 与网关为主：对不支持关思考的模型发「关思考」请求会失败（改为重发时去掉该设置）、Code Mode 脚本工具调用被算进上下文导致过早压缩、2.1.333 里 Code Mode 子代理跑超 10 分钟报 `Agent stalled`、mTLS 证书一次临时 400 后切到过期证书、worktree 起错分支或丢掉未推提交。依据：`anthropics/claude-code` 的 `CHANGELOG.md`（`## 2.1.334`，December 1, 2026）+ npm `time.modified`
- **章节四 / Codex CLI**：旧值「最新 **0.172.0**（2026-11-24）」→ 新值「最新 **0.173.0**（2026-12-02）」，原 0.172.0 降为「前一版」。要点：自定义状态行可左 / 中 / 右对齐或铺满整行；终端 Markdown 补齐 Mermaid 连线多行标签、行间公式 underbrace、`\widetilde`；**MCP 连接默认共享**并兼容要求 `initialize` 打头的旧服务器；hook 支持 `onFailure: "block"`（`PreToolUse` 失败即不跑工具）；`features.daemon_updates = false` 可同时禁掉定时与手动守护进程更新；未配 `config_server.oauth` 时自动发现 OAuth 端点。依据：`openai/codex` 的 `rust-v0.173.0` release body（12-02 02:16Z，`prerelease=false`）+ npm `0.173.0`
- **章节二 / 阿里云 Token Plan**：旧值「新客限时价 Lite **19.5** / Essential **39.5** 元，**仅到 2026-11-30 23:59**」→ 新值「**已于 2026-11-30 23:59 结束**（帮助文档仍并排展示这两个价并附截止说明，新订阅按 39 / 79 元计）」。依据：`help.aliyun.com/zh/model-studio/token-plan-personal-overview`（页面更新于 12-02 22:16，价格表仍列新客价，但有效期说明写明「至 2026 年 11 月 30 日 23:59:59」）——**页面不会删过期促销，生效的是截止日**
- **章节二 / 腾讯云 Token Plan**：通用线模型列补 **GLM-5.2**，并标注 **DeepSeek-V4 Flash / Pro「原厂直供」两档将于 2026-12-10 下线**（各含 3 个带 `deepseek/` 前缀的模型 ID），替代为 TokenHub 自营的 `deepseek-v4.1-flash-1017` 与 `deepseek-v4-pro-0813`。依据：`cloud.tencent.com.cn/document/product/1823/130060`（更新于 12-01 16:19）的可用模型表
- **章节三 / OpenAI 语音线**：补一句「**`gpt-live-1` 已于 2026-12-01 列入弃用，2027-06-01 关停，官方指定替代即 1.1**」。依据：`developers.openai.com/api/docs/deprecations` 新增行（Notice date 2026-12-01）
- **与上次判断的出入**：昨天写「Cursor changelog 停在 11-06 → 无更新」，今天证明**漏了**。原因：**品牌迁移不进 changelog**——cursor.com 的 changelog 仍停 11-06，改名只体现在全站横幅（`Cursor is now Grok Build` → `grok.com/product/build`）与 `grok.com/news`。以后扫 IDE 类产品，除 changelog 还要看**站点横幅 / 首页 / news 入口**，否则「产品形态变化」整段漏掉（与 11-30 阿里云「降级为旧版」同一类坑）

### 修复

- 无（今日体检 178 条外链，无新增死链）

### 工程

- 外链体检 178 条：165 条 200；403 × 10（zhihu × 5、`claude.ai`、`arena.ai`、`replit.com`、`producthunt`、**`grok.com` 的 Cloudflare 盾**）、521 × 1（CSDN 反爬）、429 × 1（`cursor.directory`）；1 条 `000`（`trae.ai`）单条复检 200
- 构建通过（1.61s）

## 2026-12-01 23:00 · 每日时效更新

> 例行日增量：核对 11-30 之后的官方口径。**模型侧仍然静止**——OpenAI changelog 停在 11-24、Anthropic 停在 11-30（只有企业分析与退役条目）、Google changelog 的旧地址已 301 到 `aistudio.google.com/docs/changelog`、DeepSeek 停在 11-13、Kimi 停更在 10 月；Gemini 仍是 Argon / Carbon / Hydrogen / Neon 四档，智谱 GLM-5.4 的 API 依旧写着「安全评估完成后开放」。今日的实质变化在**工具与产品侧**：OpenClaw 一天一发且首次把 GLM-5.4 收进模型目录、Claude Code 一次性铺开 mod 接口、Antigravity 与 ZCode 各自发版；另有一处**由日期滚动带来的价格口径变化**——Google 给 Argon / Carbon 的推广价今天到期。

### 新增

- **章节一 / 最新动态**：新增 `2026-12-01 · v2026.11.13` 一行。官方口径 **511 个 PR / 193 个直接提交 / 54 位贡献者**，定位为「聚焦模型、更新、消息与 Web UI 的可靠性」的补丁版。要点：① `zai/glm-5.4` **进入模型目录并成为新建 Z.AI Coding Plan 配置的默认模型**；② Google 图像生成默认档换成 **Nano Banana 2.1**（`google/gemini-nano-banana-2.1`，14 张参考图、`1:4`/`4:1`/`1:8`/`8:1` 全景比例、1K/2K/4K）；③ Gemini 经 ClawRouter 改用**原生推理**，不再靠提示词把思考包进文本标签；④ Claude CLI 会话的展示与状态大面积修正；⑤ `openclaw status --usage` 与 Usage 视图显示 z.ai GLM Coding Plan 的 **5 小时 / 每周额度池**；⑥ 安装与更新侧的四个坑。依据：`releases/tags/v2026.11.13`（12-01 01:34Z，`prerelease=false`）+ `CHANGELOG/2026.11.13.md`。**规模数字取两者一致的口径**——release body 写「706 commits / 511 PR / 54 contributors」，CHANGELOG 写「511 PR / 193 direct commits / 54 contributors」，PR 与贡献者一致、commit 计数口径不同，故只写后三者

### 变更

- **章节四 / Claude Code**：旧值「最新 **2.1.332**（2026-11-25）」→ 新值「最新 **2.1.333**（2026-11-30，19:04Z 发包）」，原 2.1.332 降为「前一版」。新版五条值得记：`/code-review` 读仓库根 `REVIEW.md`；工作流里**可只停一个 agent**、其余继续；**mod 接口一次性铺开**（`$.session.load`、`$.fs.remove`/`rename`/`copy` 与 `ifVersion` 比较写入、`$.ui.render`、`$.model.stream`、`$.http.stream`、`$.tool.register` 特征位、`ui.key`、`$.state.set` 的 `lasts:"transcript"`、`$.session.waitUntil`、OTel `claude_code.plugin_event`）；新增 `session.state` / `session.load` 事件；触顶 429 补 `spend_limit_reached`。修复侧记 8 条长尾卡死（`-p` 管道尾丢失、`git status` 慢导致空等 10 分钟、大文件与大 MCP 结果卡 10 分钟、HTTP MCP 无 GET 流挂 5 分钟、Linux 内存 GB 级 + CPU 100%、`!` 命令读 stdin 挂 10 分钟、`asyncRewake` 无限唤醒）。依据：`anthropics/claude-code` 的 `CHANGELOG.md` + npm `time` 两处
- **章节七 / Antigravity App**：旧值「App 最新 **2.36.0**（2026-11-27）」→ 新值「App 最新 **2.37.0**（2026-11-30）」，原 2.36.0 降为「前一版」。2.37.0 的主题是**付费边界的可见性**：模型选择器把「不在当前套餐内」的模型收进升级提示分组、页脚显示当前套餐与升级按钮；**View Usage 把余量 ≤20% 的额度标红**；侧栏对话可拖进消息框当引用。修复里最值得记的是**管理员禁掉的 Always allow 规则不再可能在回合中被恢复并静默放行**（权限绕过口子），以及 MCP App 出现时回复被折叠进 Worked for 里看不见。4 项改进 + 7 项修复。依据：`antigravity.google/docs/changelog` 的 `id="rel-hub-2.37.0"` 段落（`data-release-time="1795996800000"` = 2026-11-30）。⚠️ App 的锚点前缀已从 `rel-app-*` 变成 **`rel-hub-*`**，只按旧前缀 grep 会判成「没有新版本」
- **章节七 / ZCode**：旧值「同日发 **4.0.0**」（11-23）→ 新值「**2026-12-01 发 4.1.2**」，原 4.0.0 保留为「同日」那一版的说明。4.1.2 要点：**远程项目支持工作树**并可在设置里统一管理、右栏可直接预览文本 / PDF / 视频 / Office 附件、新建标签页可搜浏览器 / 文件 / 功能、MCP 新增「同项目会话共用一个进程」开关、**主智能体选 GLM-5.4 时内置子智能体「默认」档自动组 GLM-5.3-Flash**、浏览器任务可接管本机 Chrome / Edge 并设默认浏览器、目录与「变更」区新增 Git 菜单（提交 / 推送）、超 10 页 PDF 改分页按需引用、大文本预览上限 512 KB。依据：`zcode.z.ai/changelog`（「4.1.2 / 发布于 2026年12月1日」）
- **章节三 / Google 行与调价提示（2 处，同一件事）**：旧值「Argon 与 Carbon 的推广价 $2/$10 **只到 2026-11-30**，12-01 起 $4/$20」→ 新值「**已于 2026-11-30 到期**，**12-01 起按 $4/$20 计价**（缓存输入 $0.10 → $0.20）」；同章「按现价做的预算要留出这一档」改为「按旧价做的预算要按翻倍后重算」。依据：`ai.google.dev/gemini-api/docs/pricing` 的 Argon / Carbon 两表仍逐行写着「$2.00 through November 30, 2026 / $4.00 starting December 1, 2026」——**页面文案没删，但今天起生效的就是后者**，所以改的是叙述时态而非数字；同页 Neon 仍 $3/$15、缓存 $0.15（仅隐式），Hydrogen 未变
- **章节三 / 智谱 GLM-5.4 行**：可用平台补「**12-01 起 OpenClaw 的模型目录也收录 `zai/glm-5.4`，并把它设为新建 Z.AI Coding Plan 配置的默认模型**」。依据：OpenClaw `CHANGELOG/2026.11.13.md` 的 Models and Providers 段；这一条同时印证了 GLM-5.4「**只有套餐通道、无 per-token API**」的现有口径，故未改动该行的价格结论（官方模型页今日仍写 "The Model API will be made available upon completion of the security assessment"）
- **与上次判断的出入**：11-30 那轮写的「Google 定价页今日写法仍准确」在当时成立，今天不再成立——**不是判断错了，是日期滚过了 11-30**。这类「截止日型」表述必须在跨日时主动复核，不能沿用前一天结论

### 修复

- 无（今日体检 186 条外链，无新增死链）

### 工程

- 外链体检 186 条：171 条 200；401 × 3（`api.deepseek.com` 无 Key，属预期）、403 × 7（zhihu × 5、`claude.ai`、`arena.ai`、`producthunt`，均为反爬）、429 × 1（`cursor.directory`）；**3 条并发超时（`000`）单条复检全 200**（`blog.eimoon.com`、`lancedb.com`、`z.ai`）
- `npm run build` 通过（1.62s）
- ⚠️ 环境：开工时 7 个文件带未提交的 **star 改动**（周更任务残留）。按本任务不碰 star 的约定，先 stash、作业完成后 pop 还原，**未纳入本次提交**

---

## 2026-11-30 23:00 · 每日时效更新

> 例行日增量：核对 11-29 之后的官方口径。**模型侧继续静止**——OpenAI changelog 停在 11-24、Google 停在 11-19、Anthropic 停在 11-23、DeepSeek 停在 11-13，四家模型表与定价页逐行核对无变；CLI / IDE 的六个版本号全部未动。今日的实质变化落在**订阅套餐的产品形态**：阿里云把 Coding Plan 降级为「旧版」、主线换成 Credits 计量的 Token Plan；腾讯云通用线模型库更新到 GLM-5.4 / Kimi K3.1 Pro。

### 新增

- 无（今日无新增章节条目，改动全部落在既有单元格内）

### 变更

- **章节二 / 阿里云行整行重写**：旧值「阿里云 Coding Plan，Pro 一档 200 元/月」→ 新值「阿里云 **Token Plan**，个人版 39 / 79 / 139 / 312 元/月（Lite / Essential / Standard / Pro），Coding Plan 降为**旧版**（Pro 200 元仍在售）」。依据：官方文档把该页面包屑标为「**Coding Plan（旧版）**」（`help.aliyun.com/zh/model-studio/coding-plan`），新主线 `token-plan-overview` 与 `token-plan-personal-overview` 给出四档价、Credits 限额（20,000 / 45,000 / 80,000 / 200,000）、100 元 / 20,000 Credits 用量包、新客限时价 Lite 19.5 / Essential 39.5 **至 11-30 23:59**、**2026-11-09 20:00 起四档额度上调且 Pro 降价**、Standard / Pro 赠 Harness 权益、`qwen4-max-preview` 已下线并自动路由到 `qwen4-max`
- **章节二 / 腾讯云行模型库改写**：旧值「通用线 GLM-5.3、Kimi K3、MiniMax-M3；Hy 线 Hy3、Hy4、Hy4 flash」→ 新值「通用线 **GLM-5.4 / GLM-5.3**、**Kimi K3.1 Pro** / K3 / K2.7 Code、**MiniMax-M3.1-Flash**、MiMo-V2.6-Flash；Hy 线另含 **Hy4 preview（2026-12-07 下线）**」。另补两条：**「通用 Token Plan」是原「Token Plan」更名**、MiniMax-M2.7 **已于 2026-11-17 下线**。依据：`cloud.tencent.com.cn/document/product/1823/130060`（更名说明、四档价 39 / 99 / 299 / 599 与 28 / 78 / 238 / 468、积分档 780 / 1,980 / 5,980 / 11,980 与 560 / 1,560 / 4,760 / 9,360、下线日期齐全）
- **章节二 / 章头注与表头**：核查日期 **2026-09-23 → 2026-11-30**，并在注里区分「阿里云、腾讯云按当日文档重核」与「其余厂商沿用 11-14 复核结论」；表头「价格（2026-09 刊例价）」→「价格（2026-11 刊例价）」
- **章节二 / 多维对比表与选型建议**（阿里云改轨的连带修正）：入门价格「200 元/月（仅 Pro）」→「**39 元/月（Token Plan Lite）**」；计费单位「请求次数」→「**Credits（旧版按请求次数）**」；「预算充足」行「合起来 239 元/月」→「**312 + 39，合计 351 元/月**」；选型路径「阿里云 Pro（200）」→「**阿里云 Token Plan Pro（312）**」；小标题「Coding Plan 多维对比」→「Coding Plan / Token Plan 多维对比」
- **章节二 / 趋势结论**：「**阿里云是仍在坚持按请求次数计费的代表**」这句今日起不成立 → 改为「阿里云订阅主线已换成 Token Plan，旧版 Coding Plan 已是仅存代表」；「积分制成为统一度量」一段补入阿里云（Credits 计量）
- **章节二 / 已过期促销表述**：方舟「抓住 2.5 折窗口更划算」→ 注明「首两月 2.5 折已于 2026-11-08 结束，现按 40 / 200 元刊例价」；FAQ 里「阿里云首月 ¥39.90」限定为「旧版 Coding Plan」
- **章节三 / 智谱 GLM-5.4 行**：可用平台补「**腾讯云 Token Plan（经 TokenHub）**」。依据：腾讯云 Token Plan 官方可用模型表列有 `glm-5.4`
- **与以往做法的出入**：ch02 章头的「价格核查于 2026-09-23」自 09-23 那次重构后**一直没随复核前移**（项目记忆里 11-14 已复核过一轮、价未变），页面因此把一个已复核过的章节显示成更旧。错在复核后只改内容、忘了改时效戳——这次一并改到 11-30，并在注里标明哪两行是今日重核、哪些沿用 11-14

### 修复

- 无（今日无新增死链）

### 工程

- **配图重跑**：`scripts/gen_coding_plan_charts.py` 的 `ENTRY_PRICING` / `PRICE_BANDS` 把阿里云从「Coding Plan 200」改为「**Token Plan 39**」与 `[39, 79, 139, 312]`，`VERIFIED_ON` 改 `2026-11-30`，方舟备注去掉已结束的 2.5 折；`CodingPlan_Compare.png` / `CodingPlan_Compare2.png` 已重跑刷新并目视核对（中文、数值、日期均正常）
- 外链体检 **186 条**：169 条 200；401 ×3（`api.deepseek.com` 三端点，无 Key）、403 ×7、429 ×1（cursor.directory）属已知反爬；6 条并发 `000` 单条复检全部可达（`claude.ai` 返 403，同为反爬）
- **star 数按约定不在本任务内**：未跑 `update_stars.sh`、未核 `stargazers_count`、未改任何 `xx.xK star`。开工时工作区有 7 个文件的未提交 star 改动（周日周更任务残留），已 stash 后作业、完成后 pop 还原，未纳入本次提交
- 未写（无法确证 / 超出收录口径）：OpenAI **11-30 生效**的 Agent Builder / Evals / `/v1/prompts` 弃用（本书不覆盖这几项工具）；腾讯 Chatterfly、混元 Hy3D 3.6、千问 Qwen-Audio-3.1-Live（语音 / 3D / 助手类，非 ch01–ch03 收录范围）；MTEB 实时排名（`leaderboard.mteb.org` 为 SPA，取不到数据，维持原表述与「榜单变动很快」的提示）
- 当天核对无变化：Anthropic 五档（`models/overview` 仍为 Opus 5.5 / Fable 5.2 / Mythos 5.2 / Sonnet 5.5 / Haiku 5.5；release notes 最新 11-23）、OpenAI 6.2 双档与 Healthcare 门类配置（changelog 停 11-24，弃用表最早 12-01 的 `gpt-image` 系列）、Google 四档（定价页仍写 Argon / Carbon「$2.00 through November 30, 2026，$4.00 starting December 1」，今日写法仍准确；弃用页四档均「No shutdown date announced」）、DeepSeek 两档与周边价（`deepseek-flash` $0.003/$0.15/$0.6、`deepseek-v4-pro` $0.022/$0.66/$1.98）、阿里 `qwen4-max`、Kimi K3.1 Pro、智谱 GLM-5.4（定价页仍无 5.4 行）、MiniMax M3 / M3.1-Flash、Mistral Large 4、Claude Code 2.1.332、Codex 0.172.0、OpenCode 1.19.6、DSH rc.5、OpenClaw stable 2026.11.12（dist-tags 三个标签均未动）、Antigravity App 2.36.0 / CLI 1.5.16、ZCode 4.0.0、Cursor 停 11-06、Pi tag v1.7.0（正文不标版本）

## 2026-11-29 23:00 · 每日时效更新

> 例行日增量：核对 11-28 之后的官方口径。**模型侧继续静止**——OpenAI changelog 停在 11-24、Google 停在 11-19、Anthropic 停在 11-23、DeepSeek 停在 11-13，四家模型表逐行核对无变；Claude Code 2.1.332、Codex 0.172.0、OpenCode 1.19.6、DSH rc.5、ZCode 4.0.0、Cursor（changelog 停 11-06）全部未动。今日的实质变化集中在 **OpenClaw**：一天内连发 **v2026.11.11**（00:48Z）与 **v2026.11.12**（05:53Z）两个 stable，`latest` 已指向 11.12。

### 新增

- **章节一 / 新增 2026-11-29（v2026.11.12）行**：11-29 05:53Z 发版，当日为 npm `latest`。八条 Highlight 全是可靠性与一致性——并发提问不丢答案、复用的 Codex worker 跨轮不串台、Matrix 重启后能送出首条加密消息 / WhatsApp 解不出附件不再整体停摆、健康检查支持 Tailscale Serve 与 Funnel 暴露、更新后重启不再被更新器自己的锁卡住、Git 更新能捕获 9.37 升级途中的旧库并拒绝不完整备份、Linux 升级中断后 doctor 可收尾、定时任务不再把「只打印工具调用未真执行」报成成功。Changes 段两条最值得记：**GPT-6.1 Terra 进入官方支持并走原生 OpenAI 路由**；Git 安装可经官方更新器切回 npm 包
- **章节一 / 新增 2026-11-29（v2026.11.11）行**：11-29 00:48Z 发版，补丁版，官方口径 **100 个 PR / 34 个直接提交 / 40 位贡献者**（release body 折算写作 134 commits，两处口径自洽）。挑出六组会改变行为的：Docker Compose 部署改为共享 Gateway 的 process namespace（**自维护 compose 服务要照做**，否则 CLI 的配置与 channel 命令在 Gateway 运行时会失败）、Linux 引导加 `--install-daemon` 前先探测 user-systemd、Web UI 修拖文件落内嵌预览不挂载 / 模型提供商页闪配置提示 / 浏览器 Talk 静音解锁卡住、Doctor 在全文索引陈旧时备份恢复不再失败、`openclaw secrets apply` 不再误删另一账号唯一明文凭证、`zsh -O/+O` 下 shell 审批不再认错目标脚本。另记两条模型侧事实：llama.cpp 发现改认 llama-server 新默认端口 **9931**；Google **12-01 重路由**的 `gemini-2.5-pro` / `gemini-2.5-flash` 被标 deprecated，配置里用到时 `openclaw doctor` 告警

### 变更

- **章节一 / 2026-11-25（v2026.11.10）行**：删去「11-28 npm `latest` 已移到 2026.11.11，但官方 releases 页与 CHANGELOG 尚无该版条目，故此处仍按 11.10 记」整段，改为「11-29 起已被 11.11 / 11.12 接替」。原句描述的是 11-28 的事实，11-29 官方条目补齐后即成过期注释，且新版已有独立行
- **章节一 / 2026-11-24（v2026.11.8）行**：`beta` / `latest` 的时点再前移一天——「11-28 两者已分别移到 2026.12.1-beta.1 与 2026.11.11」→「**11-29 两者分别为 2026.12.1-beta.2 与 2026.11.12**」。沿用 11-28 定下的规矩：dist-tag 关系一律带日期，不写成常态
- **与上次判断的出入**：11-28 判「**v2026.11.11 有 tag 有包、无 release body、无 CHANGELOG，故只记通道位移、不描述内容**」——该判断在 11-28 当时成立（`gh api releases/tags/v2026.11.11` 返 404），但**只撑了不到 20 小时**：npm 于 11-28 04:05Z 发包，release body 于 **11-29 00:48Z** 才发布，`CHANGELOG/2026.11.11.md` 同步变成 200。错在把「发布流水线的一时错位」当成了「官方不打算给这个版本写说明」——**以后遇到「有包无正文」，应记为待复查，而不是记录成结论**

### 修复

- 无（今日无新增死链）

### 工程

- 外链体检 **186 条**：172 条 200；401（`api.deepseek.com` 三端点，无 Key）、403（arena.ai、claude.ai、producthunt、知乎 ×5）、429（cursor.directory）、521（CSDN 反爬）合计 13 条属已知反爬；1 条并发 `000`（`mirror-cn.clawhub.com`）单条复检两次均 200
- 回扫确认：全仓 `2026.11.10` / `2026.11.11` / npm `latest` 口径只在 ch01 出现，改后一致；其他章节未引用 OpenClaw 版本号
- 未写（无法确证）：**v2026.11.12 的 PR / 贡献者规模**——release body 未给，`CHANGELOG/2026.11.12.md` 与 `docs.openclaw.ai/releases/2026.11.12` 均 404，官方 releases 页最新只到 11.11，正文已注明「尚无规模数字」，不自己数；OpenClaw `2026.12.1-beta.2`、Codex `0.174.0-alpha.*`、DSH `0.2.3-alpha.3` 均预发布，不写；Antigravity「11-30 下线 Argon / 3.8 Flash」连续第四天只在中文聚合稿出现，官方 changelog（App 2.36.0 与 CLI 1.5.16 为最新）无对应条目，维持不写
- 当天核对无变化：Anthropic 四档（release notes 最新仍 11-23，`sonnet-4-5` 与 `opus-4-8` fast 的 11-30 退役公告在册，本书未列该两档故不写）、OpenAI 6.2 双档（模型目录仍无 6.2 Terra / Luna，弃用表最早为 12-01 的 `gpt-image` 系列，与本书无关）、Google 四档价（changelog 停 11-19；定价页仍写 Carbon「$2.00 through November 30, 2026」，明日才切换 $4/$20，今日写法仍准确）、DeepSeek（changelog 停 11-13）、智谱 GLM-5.4（官方模型页仍写「The Model API will be made available upon completion of the security assessment」，定价表无 5.4 行）、阿里 `qwen4-max`（模型列表无新旗舰）、Kimi K3.1 Pro（K3.1 Pro 仍为旗舰）、MiniMax、混元、Antigravity App 2.36.0 / CLI 1.5.16、ZCode 4.0.0、Pi tag v1.7.0（正文不标版本）、Cursor 停 11-06
- **star 数按约定不在本任务内**：未跑 `update_stars.sh`、未核 `stargazers_count`、未改任何 `xx.xK star`

## 2026-11-28 23:00 · 每日时效更新

> 例行日增量：核对 11-27 之后的官方口径。**模型侧继续静止**——OpenAI changelog 停在 11-24、Google 停在 11-19、Anthropic 停在 11-23、DeepSeek 停在 11-13；Claude Code 2.1.332、Codex 0.172.0、OpenCode 1.19.6、DSH rc.5、ZCode 4.0.0 全部未动。实质变化两处：**Antigravity App 2.36.0**，以及 **OpenClaw 的 npm 通道位移**（`latest` 移到 2026.11.11、`beta` 移到 2026.12.1-beta.1，后者均无 release note）。

### 新增

- 无（今日无新增条目，改动全部落在既有单元格内）

### 变更

- **章节七 / Antigravity 行**：**App 2.35.2（2026-11-25）→ 2.36.0（2026-11-27）**。2.36.0 五条要点：① 最大化侧栏底部**浮动输入条**——实时状态条显示 agent 进度、未读回复与已存草稿，可直接追问或开始听写而不必退出最大化视图；② **Auto 模式放行「项目外」的安全改动**——其他版本受控仓库内的安全编辑、只新增不覆盖的文件写入不再逐次询问；③ **语音通话的口述上下文带入本地对话**（交接前结束的通话也记住谈过什么）；④ **开始发现 `~/.agents/skills` 的自定义技能**（同名时 `~/.gemini` 优先），与 CLI 1.5.16 的口径对齐；⑤ 组织管理员关掉插件与市场后 Customizations 仍以灰显 + 提示保留入口，远程 agent 的云自动化可直接在桌面端用 Google 登录授权。另有 13 项改进 + 26 项修复，其中值得记的是内置浏览器对 `localhost` / 本地端口强行走 HTTPS 致本地开发服务器打不开、macOS 快捷键默认绑定失效、Orchestrator 规划与执行选同一模型却回退到别的默认模型。依据：官方 changelog 页 `id="rel-hub-2.36.0"`（`data-release-time` 对应 2026-11-27，标题与条目齐全）
- **章节一 / 2026-11-25（v2026.11.10）行**：删去「当前 stable / npm `latest`」的定语。事实是 **11-28 04:05Z 起 npm `latest` 已指向 2026.11.11**（registry `time` 字段），但官方 releases 页与 `CHANGELOG/` 目录都没有 2026.11.11 的条目（`v2026.11.11` tag 存在、`gh api releases/tags/v2026.11.11` 返 404，`CHANGELOG/2026.11.11.md` 亦 404），无法写出该版改了什么。处理办法：保留 11.10 的发版事实，并在括号内注明通道位移与「官方尚无条目」，不为凑「最新版」去描述一个只有 tag 的版本
- **章节一 / 2026-11-24（v2026.11.8）行**：`beta` 标签的时间限定再修一次。11-27 写的是「11-25 稳定版落地后 `beta` 已与 `latest` 同指 2026.11.10，预发布通道暂无更新的候选版本」——今天 dist-tags 已变成 `beta` = **2026.12.1-beta.1**、`latest` = **2026.11.11**，原文的「同指」与「暂无候选」都成了假陈述。改为「曾同指 2026.11.10，11-28 两者已分别移到 2026.12.1-beta.1 与 2026.11.11」，把当时的判断明确限定在 11-25 那个时点。依据：`npm view openclaw dist-tags`（`beta` / `latest` / `extended-stable` 三个标签逐一核对）
- **与上次判断的出入**：11-27 那条「`beta` 与 `latest` 同指 2026.11.10」在写下时是真的（两个 dist-tag 当日确实相同），错在**把「某天两个标签恰好相同」写成了不带时点的常态**——一旦发新版，句子立刻变成假。这次一律加「曾 / 11-28 起」这类时点限定，今后凡写 dist-tag 关系都必须带日期

### 修复

- 无（今日无新增死链）

### 工程

- 外链体检 **186 条**：172 条 200；401（`api.deepseek.com` 三端点，无 Key）、403（arena.ai、claude.ai、producthunt、知乎 ×5）、429（cursor.directory）、521（CSDN 反爬）合计 14 条属已知反爬；1 条并发 `000`（`code.claude.com/docs/zh-CN/overview`）单条复检 200
- 回扫确认：`2.35.2` / `1.5.16` / `2.1.332` / `0.172.0` / `2026.11.10` 全篇口径一致；ch07 的 Antigravity 版本号只此一处
- 未写（无法确证）：**OpenClaw 2026.11.11**（见上，无官方条目）；Antigravity「11-30 下线 Argon / 3.8 Flash / gpt-oss-120b / Claude 4.6」——连续第三天只在中文聚合稿出现，官方 changelog（含 2.36.0 全部条目）与模型页仍无对应条目，维持不写；Codex `0.174.0-alpha.9`、DSH `0.2.3-alpha.3`、OpenClaw `2026.12.1-beta.1` 均为预发布，不写
- 当天核对无变化：Anthropic 四档（Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5）、OpenAI 6.2 双档与 Healthcare 门类配置、Google 四档价（定价页仍写 Argon / Carbon「$2.00 through November 30, 2026，$4.00 starting December 1」，缓存 $0.10 → $0.20，与正文一致；Neon $3/$15、Hydrogen $1.50/$7.50 未动）、DeepSeek 两档与周边价、阿里 `qwen4-max`（百炼模型页无 Qwen5）、Kimi K3.1 Pro（平台 changelog 最新仍为 10 月 Batch API）、智谱 GLM-5.4（官方页仍写「安全评估完成后开放 Model API」，`glm-5.5` 文档 404）、MiniMax、Cursor（changelog 仍停 11-06）、Pi（tag 到 v1.7.0，正文不标版本）

## 2026-11-27 23:00 · 每日时效更新

> 例行日增量：核对 11-26 之后的官方口径。**模型侧继续静止**——OpenAI changelog 停在 11-24、Google 停在 11-19、Anthropic 停在 11-23、DeepSeek 停在 11-13，四家模型表逐行核对无变；CLI 侧 Claude Code 2.1.332、Codex 0.172.0、OpenCode 1.19.6、DSH rc.5、OpenClaw stable 2026.11.10 / extended-stable 2026.10.34、Antigravity App 2.35.2 / CLI 1.5.16 全部未动。今日唯一的实质变化在 **ZCode**：官方版本页已连发 3.18.2 → 3.19.1 → **4.0.0**，而正文还停在 11-03 的 3.17.2。

### 新增

- 无（今日无新增条目，改动全部落在既有单元格内）

### 变更

- **章节七 / ZCode 行**：**3.17.2（2026-11-03）→ 4.0.0（2026-11-23）**，并补上中间两版。**4.0.0**：GLM-5.4 已上线 Coding Plan 并**预置**为可选模型，补上视觉能力与更强的泛 Coding 能力；插件商店按登录地区展示；配置服务不可用时工作流默认仍可按需启用；修会话启动长时间无响应、切换模型或服务商后上下文偶发丢失。**3.19.1（11-22）**：内置 LibreOffice / Python / Poppler 等常用工具、**MCP 服务改异步启动**（打开更快）、模型选择菜单支持搜索、语音输入快捷键、会话中增删技能实时生效、`http(s)` 官方服务地址可接站点部署。**3.18.2（11-13）**：**Worktree 并行任务**、内置浏览器可**点选页面元素**直接改本地网页、新增 **Design** 能力、新增日 / 俄 / 韩三语界面。依据：官方版本发布页 `zcode.z.ai/changelog`（4.0.0 / 3.19.1 / 3.18.2 / 3.17.2 四条均带发布日期与逐项条目）
- **章节一 / 2026-11-24（v2026.11.8）行**：`beta` 标签口径补上时间限定。原文写「`beta` 标签为 2026.11.10-beta.3」是 11-24 当时的事实，但 11-25 稳定版落地后 **npm `beta` 已与 `latest` 同指 `2026.11.10`**，读者现在查 dist-tags 会以为正文写错。改为「当时 `beta` 标签为 2026.11.10-beta.3；11-25 稳定版落地后 `beta` 已与 `latest` 同指 2026.11.10，预发布通道暂无更新候选」。依据：`npm view openclaw dist-tags`（`beta` / `latest` 均 2026.11.10，`extended-stable` 2026.10.34）
- **与上次判断的出入**：11-16 曾把 **ZCode 3.18.2** 判为「单一来源、暂不写」，之后 3.19.1 与 4.0.0 也一直没进正文。今日查证官方 changelog 页本身就把这四条按日期完整列出，来源等级足够，据此更正并一次性补齐三版——**教训是「版本号是否可信」要看官方版本页，而不是拿新闻站当唯一依据**

### 修复

- 无（今日无新增死链）

### 工程

- 外链体检 **186 条**：171 条 200；401（`api.deepseek.com` 三端点，无 Key）、403（arena.ai、claude.ai、producthunt、知乎 ×5）、429（cursor.directory）、521（CSDN 反爬）合计 13 条属已知反爬；2 条并发 `000`（`qwen.ai/apiplatform`、`qwen.ai/blog?id=qwen3-embedding`）单条复检均 200
- 回扫确认：`3.17.2` 仅剩 ch07 一处且已改写为历史版本；`2.35.2` / `1.5.16` / `2.1.332` / `0.172.0` 全篇口径一致，无残留
- 未写（无法确证）：Antigravity「11-30 下线 Argon / 3.8 Flash / gpt-oss-120b / Claude 4.6、Argon 独立配额并入通用池」——次日仍在中文聚合稿里出现，但官方 changelog 与模型页均无对应条目，维持昨日「一手来源才写」的判断

## 2026-11-26 23:00 · 每日时效更新

> 例行日增量：核对 11-25 之后的官方口径。今日是**安静的一天**——模型侧四家官方 changelog 均无新条目（OpenAI 停在 11-24、Google 停在 11-19、Anthropic 停在 11-23、DeepSeek 停在 11-13），CLI 侧 Claude Code 停在 2.1.332、Codex 停在 0.172.0、OpenCode 1.19.6、DSH rc.5、Pi 0.70.6 全部未动。实质变化只有两处：**OpenClaw 的 LTS 线补丁（2026.10.33 → 2026.10.34）** 与 **Antigravity App 2.35.2**。

### 新增

- **章节一 / 最新动态**：新增 **2026-11-26 extended-stable 2026.10.34** 一行（LTS 渠道，11-26 01:37Z，官方口径 **129 个 in-range PR**）。这是本轮 LTS 线第一次接到 6.2——**OpenAI 与 ClawRouter 两条路由都能选 GPT-6.2 Astra / Sol**，并在 API Key 与 Sign in with ChatGPT 的 Responses 路由上启用 system-prompt 缓存；同时**停止提供已退役的 MiniMax M2**（配置里显式选 M2 的需改模型），PDF 文本抽取改用 MiniMax-M3；另修更新与数据库读写并发导致 Gateway 离线、Windows 更新回滚后服务恢复、Telegram 轮询 ID 重置、Discord 断网多账号重连。分发范围仍只含核心 npm 包、官方 npm 插件与 Gateway Docker 镜像，**不含原生应用**。依据：`gh api repos/openclaw/openclaw/releases/tags/v2026.10.34`（prerelease=false）+ `npm view openclaw dist-tags`（`extended-stable` 已指向 2026.10.34，`latest` 仍 2026.11.10）

### 变更

- **章节七 / Antigravity App**：**2.35.1 → 2.35.2**（2026-11-25，官方 changelog `rel-hub-2.35.2`）。**回合运行中也能切换模型**——此前模型选择器在回合进行时被锁死，发 `/btw` 侧问或追问前没法先换模型；现在选择器保持可交互，并用提示说明新模型从何时生效。仅 1 处修复。原 2.35.1 的条目降为「前一版」
- **章节一 / 最新动态**：11-18 一行与 09-19 一行的「现 extended-stable 为 2026.10.33」同步改为 2026.10.34，并标注 11-26 接班，避免正文与表格两处口径打架

### 修复

- 无（今日无新增死链）

### 工程

- 外链体检 **186 条**：170 条 200；401（`api.deepseek.com` 三端点，无 Key）、403（arena.ai、claude.ai、producthunt、知乎 ×5）、521（CSDN 反爬）、429（cursor.directory）均属已知反爬。4 条并发 `000`（qdrant.tech、qoder.com、v0.dev）单条复检全部 200，系并发超时
- 回扫确认：`2026.10.33`、`2.35.1` 在其余章节无残留引用；`2026.11.10` 仍为 stable / npm `latest`，未被今日的 LTS 补丁影响

## 2026-11-25 23:00 · 每日时效更新

> 例行日增量：核对 11-24 之后的官方口径。今日主线是 **OpenClaw 连发两版（11.9 补丁 + 11.10 功能版）**，以及 Claude Code 2.1.332、Antigravity App 2.35.1 / CLI 1.5.16。模型侧仍无新旗舰；唯一实质补充是 OpenAI 的**门类专用医疗配置**（11-24 上线）。智谱 GLM-5.4 昨天只有博客与侧栏标记，今天官方模型页落地，据此收紧口径并换链接。

### 新增

- **章节一 / 最新动态**：新增 **2026-11-25 v2026.11.10** 一行（稳定版，11-25 05:42Z，官方口径 **7,671 个 PR / 349 位贡献者**，是 11 月这轮里第一个**带新功能**的版本）。三条 Highlight：**Deep Research 默认开启**（多源调研、冲突处并排引原文、未决问题单列 `Unresolved`、跨 Gateway 重启续跑、报告留 7 天、可选 Google 托管研究引擎）；**Knowledge**（需手动把 `plugins.slots.memory` 设为 `"knowledge"`，把对话 / 会议 / 笔记织成关联本地 Markdown vault，带项目 Timeline 与 Git 检查点，可选自动召回**先从 shadow 模式起**）；**浏览器接管**（撞登录墙 / 2FA / 验证码时 Take control，暂停点击与输入，5 分钟无操作自动交回）。另记 Web UI 改版（活动时间线、命令面板、Dashboards 画廊、Labs 里的 Agent Templates 与 OpenClaw ID 远程访问）、自动更新可选 Hourly / Daily / Weekly / cron、启动期数据库迁移改为私有 shadow 副本校验后原子切换、捆绑 Codex app-server 0.172.0。依据：`CHANGELOG/2026.11.10.md` 原文 + `gh api repos/openclaw/openclaw/releases`（prerelease=false）
- **章节一 / 最新动态**：新增 **2026-11-25 v2026.11.9** 一行（11-25 00:47Z，补丁版）。主修会话与连接层：派生会话（Advisor 评审、`/btw` 追问）不再自写提示缓存检查点、改复用父会话前缀；Tool Search 目录工具在**拒绝 assistant 预填**的 OpenAI 兼容端点不再整轮失败；后台 Claude CLI 用订阅 token 不再报 secret 文件描述符不可用；headed Chrome 后台标签截图不再超时；ACP 排队回复不再截断；自托管 web 工具端点**跨每一跳钉住主机名**
- **章节三 / GPT-6 行**：补 **门类专用医疗配置**，11-24 上线——`gpt-6.2-astra-healthcare` / `gpt-6.2-sol-healthcare`（连同 6.1 Sol、GPT-6 Astra 共四档），走 Responses API，Web 搜索检索**专门医学资源索引**，费率与基础模型**完全同价**（$8/$40、$2/$10），促销价保到 **2026-12-31**；并提示价目表上同类还有 **Astra for Law** 与 **Rosalind**（同样保价到 12-31）但无 changelog 公告。依据：官方 changelog 11-24 条目 + `developers.openai.com/api/docs/pricing`

### 变更

- **章节四 / Claude Code**：**2.1.331 → 2.1.332**（2026-11-25，npm 11-25 01:32Z）。要点：**MCP 服务器可带技能（beta）**，在 `/` 菜单显示为 `server:skill`；新增 **`PreSkillShellCommand` 钩子**，可在技能 / 命令加载时拒掉其中的内联 shell 命令（旧版遇此配置只弹对话框）；多会话补「Always deliver」与「会话被标记跑在另一模型上」的常驻页脚提示；OpenTelemetry 增 `assistant_response` 事件；启动头显示 **Cyber Verification Program 访问层级**。修复集中在卡死：命名管道无人写入时 Read / `@` 提及 / 压缩挂死（现 20 秒失败）、hook 无休止输出造成卡死与内存失控、本地 MCP 刷屏 stdout 冻住终端且吃 Ctrl+C、SSE MCP 事件流断后换端点回来必须手动重连。另修 `claude auth login` 登录未落盘仍报成功、反复自动压缩失败后回合被「Prompt is too long」掐断、`sonnet` 别名在 Bedrock Mantle 上**错解析到 Haiku 4.5**。**Codex CLI 仍 0.172.0（stable）**，未动
- **章节七 / Antigravity App**：**2.35.0 → 2.35.1**（2026-11-24）。重启或更新打断对话后**启动时自动接回活跃对话**、agent 回复里的插件面板链接自动在侧栏打开、修后台诊断上传不压缩与无批次上限
- **章节七 / Antigravity CLI**：**1.5.15 → 1.5.16**（11-24）。**实时步骤清单**（`N/M steps` + 最多七步展开）；**`-r` / `--resume`** 作为 `--conversation` 短别名；开始发现 **`~/.agents/skills`** 里的跨工具 Agent Skills（同名时 `~/.gemini` 优先）；**Auto 模式放宽**——版本受控仓库内、或改动只增不改时，工作区外写改不再逐次询问；思考与工具耗时分开计时、长回合定期刷新额度、全屏模式提示栏钉底
- **章节三 / GLM-5.4 行**：链接由 `z.ai/blog/glm-5.4` 改为**官方模型页** `docs.z.ai/guides/llm/glm-5.4`；API 口径收紧为官方原文「**安全评估完成后**才提供 Model API」；补官方自承的短板——容易陷进过长的「马拉松式思考」循环，精度更准但吐字量上升。**未改**：1M / 128K、视频 / 图片 / 文本 / 文件输入、750B 基座、200 vs 70–80 t/s，与官方页一致

### 修复

- 无（今日无新增死链）

### 工程

- 外链体检 **186 条**：171 条 200；401（`api.deepseek.com` 三个端点，无 Key）、403（arena.ai、claude.ai、producthunt、知乎 ×5）、521（CSDN 反爬）、429（cursor.directory）均属已知反爬；1 条 `000` 与 2 条 404 经单条复检全部 200（并发超时 + 提取正则把反引号并进了 URL）。**DSH 两条社区索引 JSON 仍 200**，无需再动
- 回扫确认：`2026.11.8` / `2.1.331` / `2.35.0` / `1.5.15` 在其余章节无残留引用

## 2026-11-24 23:00 · 每日时效更新

> 例行日增量：核对 11-23 之后的官方口径。今日是**工具链集中发版日**——Claude Code、Codex CLI、OpenClaw 三家同日推到新稳定版，Antigravity 的 App 与 CLI 也在 11-23 双双更新（昨日核查时仍是 2.34.0 / 1.5.12）。模型侧全线静止；唯一实质补充是 OpenAI 的**后台补全窗口折扣**此前一直没写进正文。

### 新增

- **章节三 / GPT-6 行**：补 **background 请求的折扣完成窗口**——Astra / Sol 与 6.1 Terra、GPT-6 Luna 可选 **2 小时窗口按标准价 7 折、8 小时窗口 6 折**（Batch 是另一套，按约五折）；并注明官方说明新模型不再支持 Flex processing，该能力只留在受支持的旧模型上直到公测收尾。依据：`developers.openai.com/api/docs/pricing`（原文 "30% below Standard for the 2-hour completion window and 40% below Standard for the 8-hour completion window"）+ 官方 changelog 11-17 同日条目。此前多轮日更只核了模型单价与 Ultrafast，漏掉这条按时间换价的杠杆
- **章节一 / 最新动态**：新增 **2026-11-24 v2026.11.8** 一行——官方口径 **228 个 in-range PR**，维护版、无新功能；六条 Highlight 全部是隐私安全与可靠性（Signal 一次性查看附件不进 agent 输入、拦截工作区 Azure 跳转、反射型 ClawHub 凭证打码、Windows 命令拒换行注入 / 对话连续性 / 答复不丢 / 自动化收尾 / 升级更轻 / OAuth 与 MCP 登录保持）。并标注该版本挂出二十余条 **doctor 兼容记录、最早移除日均为 2026-11-29**。依据：`gh api repos/openclaw/openclaw/releases/tags/v2026.11.8`（11-24 11:54Z）+ `npm view openclaw dist-tags`（latest 2026.11.8、beta 2026.11.10-beta.3、extended-stable 仍 2026.10.33）

### 变更

- **章节四 / Claude Code**：**2.1.330 → 2.1.331**（2026-11-23，npm 11-23 18:36Z）。要点：**Code Mode 扩到 Amazon Bedrock、Google Cloud Agent Platform、Microsoft Foundry 与 AWS 上的 Claude Platform** 四家托管云的终端会话；`claude doctor` 新增 **API 连通性检查段**；插件清单支持 `optionalDependencies`；追踪跨度补 `gen_ai.usage.*`。三条值得记的修复：异常 MCP 回复会让工具调用**卡住最长 30 分钟**、读卡住的云 / 网络文件时 Esc / Stop 要等一分钟以上、失败的插件更新留下半截目录。并预告 **11-30 起**托管 `extraKnownMarketplaces` 默认自动更新（`"autoUpdate": false` 可关）
- **章节四 / Codex CLI**：**0.171.0 → 0.172.0**（2026-11-24）。要点：**Tab 补全斜杠命令参数**、thread 链接可直达已存对话与嵌套 agent、agent 指挥中心 `Shift+Up` / `Shift+Down` 跳任务组、**带缓存工具清单的 stdio MCP 改为首次调用才启动**、`config.toml` 可为单个 connected app 工具指定审批复核人、app-server 可选 Amazon Bedrock Runtime。CHANGELOG 侧另有一条与本书口径相关的**文档更正**：捆绑的 `openai-docs` skill 已补 **GPT-6.2 Astra / Sol 迁移指引**，工程上 **Code Mode 宿主连接全部改走 gRPC**，`code_mode_host_grpc` 设置废弃。**模型目录默认项仍为 `gpt-6.2-sol`，未变**
- **章节七 / Antigravity App**：**2.34.0 → 2.35.0**（2026-11-23）。**本地对话历史改为默认不限量**（不再在 500 条后裁剪），新增内置 **Conversation Management API** 与 conversations skill，全页 HTML artifact 支持 **Cmd+F 页内搜索**，auto 模式下「项目外读文件」自动放行（敏感配置目录除外）、「项目外写文件」改为建议目录范围；20 项改进 + 19 项修复
- **章节七 / Antigravity CLI**：**1.5.12 → 1.5.15**（2026-11-23；中间还有 1.5.13 / 1.5.14 两次小版本）。要点：`/context` 容量区新增**自动压缩阈值**，`AGY_CLI_AUTO_COMPACT_OVERRIDE` 支持 token 数 / `800K` / `0.5M` / `80%`；`/model` 里 **Orchestrator 的 Planner 与 Executor 默认思考档改为 `high`**（此前取家族最高档）；**本地对话不再只留最近 500 条**，默认全存 `~/.gemini/antigravity-cli/conversations`；Remote Control 浏览器视图的项目选择器与队列卡片重做；修 ACP 会话、`/config` 渲染告警、`/btw` 侧问等 9 处

### 修复

- 无（今日无新增死链）

### 工程

- 外链体检 **186 条**：169 条 200；401（`api.deepseek.com` 三个端点，无 Key）、403（arena.ai、claude.ai、producthunt、知乎 ×5）、521（CSDN 反爬）、429（cursor.directory）均属已知反爬；3 条 `000` 与 2 条 404 经单条复检全部 200（并发超时 + 提取正则把反引号并进了 URL）
- **昨日判「上游暂不可达」的两条 DSH 社区索引 JSON 今日已恢复 200**（`awesome-dsh-plugin.com/index.json` 与 `cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json` 均返回合法 format-1 内容）→ 昨日不改的判断成立，无需动正文
- 核对无变化：OpenCode 1.19.6、DSH `latest` / `next` 均 0.2.2-rc.5、Cursor changelog 停 11-06、OpenClaw extended-stable 2026.10.33；OpenAI changelog 顶部仍是 11-19 的 GPT-Live-1.1、弃用表 6.0 / 6.1 未进名单；Google changelog 顶部仍是 11-19 的 Genie 4 GA；DeepSeek changelog 停 11-13；GLM-5.4 文档仍写「API 待安全评估后开放」、无公开单价；阿里百炼模型列表仍以 `qwen4-max` / `qwen3.7-plus` / `qwen3.8-flash` 领衔；Kimi 仍 K3.1 Pro、Mistral 仍 Large 4
- **核过但未写入**：Anthropic 11-23 新增两件事——**Claude Opus 4.5 弃用**（`claude-opus-4-5-20251101`，2027-01-22 退役）与 **EFS 企业前沿保障 beta**。未写原因：本书 ch03 的 Anthropic 行只列当前四档（Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5），Opus 4.5 从未在正文出现，补一条「某个没提过的旧档要退役」只增加噪音；EFS 目前只有 "eligible organizations" 一条措辞，拿不到适用范围与价格，按「无法确证不写」处理
- `npm run build` 通过（VitePress 1.6.4，2.51s）

---

## 2026-11-23 23:00 · 每日时效更新

> 例行日增量：核对 11-22 之后的官方口径。今日有两处实质变化——**智谱在晚间静默放出 GLM-5.4**（首个 Loop Transformer 旗舰，但 API 未开放），**OpenClaw 发 v2026.11.7**（纯可靠性版）。其余全线静止。另把连续四天 404 的 `microsoft/agent-framework` 链接改指官方文档。

### 新增

- **章节一 / 最新动态**：新增 **2026-11-23 v2026.11.7** 一行——官方口径 **390 个 PR**，六条 Highlight 全是可靠性（Gateway 重启后接回被中断的回复与子任务结果、自动化失败可由所属会话修复并区分「已恢复 / 主动跳过」、Git 与 npm 更新可穿过 schema 变更与数据库繁忙、慢文件系统期间 Gateway 保持响应、浏览器短码配对、ChatGPT 订阅模型目录直连不必等发版）。Changes 段**再列 #175837 那三条破坏性 SDK 变更**（与 11.5 同一 PR），从 11.5 以下升级者仍需先读；捆绑 Codex runtime **0.169.0 → 0.170.0**（ACP 仍 2.2.2）。依据：`gh api repos/openclaw/openclaw/releases/tags/v2026.11.7`（11-23 01:33Z，"390 in-range PRs"）+ `npm view openclaw dist-tags`（latest 2026.11.7、extended-stable 2026.10.33、beta 2026.11.10-beta.2）
- **章节三 / 智谱行**：新增 **GLM-5.4**（2026-11-23，首个 Loop Transformer 旗舰：GLM-5 基座里 **28 层循环跑两轮**，门控渐进写回 + 跨轮共享 KV Cache + 复用稀疏注意力索引，约 **750B** 基座拿到「2T–3T 级」智能；1M 上下文 / 128K 输出；GLM-5.x 首个能吃图；非高峰 200 token/s、高峰 70–80 token/s）。**明确标注 API 未开放、无公开 per-token 价格**，目前仅 Coding Plan 与 ZCode / Trae / WorkBuddy / Qoder 等平台可用。依据：智谱官方博客 `zhipuai.cn/zh/research/164`（11-23）+ `docs.z.ai/guides/llm/glm-5.4.md`（Context 1M / Max output 128K / 输入含 Video·Image）+ `z.ai/subscribe` 页面标题已改为 "Powered by GLM-5.4 & GLM-5.3-Flash"

### 变更

- **章节二 / GLM Coding Plan 行**：模型列 **`GLM-5.3` → `GLM-5.4`（11-23 起全量开放）+ GLM-5.3 + GLM-5.3-Flash**，并补「周额度档 V2 / V3 / 团队版的 GLM-5.4 额度提到 5.3 的 **1.5 倍**」。价格列（118 / 538 / 1078 元）未动——官方未宣布调价
- **章节三 / 选型建议「预算敏感的中文任务」**：补一句说明——GLM-5.4 虽是旗舰但只有 Coding Plan 能用，按 token 计价的场景仍走 GLM-5.3；同页价格对比表内仍留 GLM-5.3（$1.40/$4.40），因 5.4 无 API 无价
- **章节七 / ZCode**：适配模型 **GLM-5.3-Flash → 补 GLM-5.4 当日同步上线**（官方首发伙伴之一）；工具对比表模型列 **GLM-5.3 → GLM-5.4**

### 修复

- **章节八 / 章节十三**：`Microsoft Agent Framework` 链接由 `github.com/microsoft/agent-framework` 改指官方 Learn 概览页。**与 11-20 ~ 11-22 三天「判临时不可达、不改」的判断有出入**——原因：今天 `git ls-remote` 直接返回 `Repository not found`，GitHub API 也 404（改名会 301 跳转，故不是改名），且 `microsoft/agent-framework-go`、`microsoft/Agent-Framework-Samples` 两个周边仓库同日 200 → 判主仓已不再公开，属真实死链而非限流。官方 Learn 页面仍正常（200）且正文仍在引用该 GitHub 路径，属微软侧文档滞后，故改指文档并在 ch08 行内注明

### 工程

- 外链体检 **186 条**：19 条非 200 中，401（`api.deepseek.com` 三个端点，无 Key）、403（arena.ai、claude.ai、producthunt、知乎 ×5）、521（CSDN 反爬）、429（cursor.directory）均属已知反爬；4 条 `000` 经单条复检全部 200（并发超时，非死链）
- 核对无变化：Claude Code 2.1.330、Codex 0.171.0（alpha 0.173.0-alpha.4 未转正）、OpenCode 1.19.6、DSH `latest`/`next` 均 0.2.2-rc.5（alpha 0.2.3-alpha.2）、Antigravity CLI 1.5.12 + App 2.34.0、Cursor changelog 停 11-06、OpenClaw extended-stable 2026.10.33
- 核对无变化（模型侧）：OpenAI changelog 顶部仍是 11-19 的 GPT-Live-1.1、弃用表 6.0 / 6.1 未进名单；Google changelog 顶部仍是 11-19 的 Genie 4 GA；Anthropic release notes 顶部 11-17（linked billing）、四档模型未变；DeepSeek changelog 停 11-13；Kimi 仍 K3.1 Pro；MiniMax 模型发布页停 11-10；Mistral 仍 Large 4
- `npm run build` 通过（VitePress 1.6.4，2.54s）

---

## 2026-11-22 23:00 · 每日时效更新

> 例行日增量：核对 11-21 之后的官方口径。**模型与工具版本今日全线静止**——Claude Code 仍 2.1.330、Codex 0.171.0（alpha 0.173 未转正）、OpenClaw 11.6、Antigravity CLI 1.5.12 / App 2.34.0、OpenCode 1.19.6、Pi 0.70.6、DSH 全预发布；OpenAI / Anthropic / Google / DeepSeek 的模型表与弃用表均无新增条目。实质变化在**接口行为**：OpenAI 为 GPT-6.2 补发的迁移指南把几条会静默抬高成本的改动写成了硬要求，此前正文只讲了价格与档位，没讲这些。

### 新增

- **章节三 / 国际表格之后**：新增小节「**OpenAI：迁到 GPT-6.2 的四个硬变化**」，记四条官方要求——① 从 6.2 起，Responses API 在**前缀编辑**（改动较早的 developer 消息或 tool call）、跨模型切换（含降级）、终端用户或组织变更后**丢弃 reasoning items**，质量下滑且重复劳动多烧 token，保持前缀不变才能同时保住推理与 prompt 缓存；② 顶层 `instructions` 改为在 input **之后**追加，可复用指令须写成 input 里的第一条 developer message 才进缓存；③ `temperature` / `top_p` / `logprobs` / `top_logprobs` **不再支持**，Responses 侧还要从 `include` 去掉 `message.output_text.logprobs`；④ effort 推荐起点为新接入 `medium`、原用 `none` / `minimal` 者改 `low`。并补 Astra / Sol 对审核组织支持**零数据留存（ZDR）**、开启后 `store` 视为 `false`、多轮须按序回传含加密 reasoning 的 output items。依据：官方《Using GPT-6.2》迁移指南原文（`developers.openai.com/api/docs/guides/latest-model`）三节 "Prefix edits" / "Changes to the instructions field" / "Unsupported parameters"

### 修复

- **章节四 / DSH 行**：`latest` 口径 **`0.2.2-rc.1` → `0.2.2-rc.5`**，并改为「`latest` 与 `next` 均已指向 rc.5」。原因：同页「DSH 插件」小节 11-18 已写「两个 dist-tag 同时指向 rc.5」，与首表自相矛盾——是上次只改了正文没回扫表格的老毛病。依据：`npm view @deepseek-ai/dsh dist-tags` 实测 `latest: 0.2.2-rc.5`、`next: 0.2.2-rc.5`（另有 `alpha: 0.2.3-alpha.2`，预发布不写）

### 工程

- 外链体检 **186 条**：4xx/5xx 全部为已知反爬或平台侧限流（知乎 403、claude.ai 403、producthunt 403、cursor.directory 429、arena.ai 403），非死链
- `microsoft/agent-framework` **连续第三日返 404**，同日 Microsoft Learn「Agent Framework」文档页与 Samples 仓库 homepage 仍指向该地址 → 维持「不改链接、继续复查」判断
- `awesome-dsh-plugin.com/index.json` 与 `cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json` 今日 404，但 `dsh-market` 仓库 README 仍把这两条列为官方索引源 → 判上游暂不可达，不改
- `npm run build` 通过（VitePress 1.6.4，3.88s）

---

## 2026-11-22 20:30 · 每周 star 专项刷新

> 例行周增量，只刷 star 数字，不动版本号 / 价格 / 模型清单。

### 工程

- `scripts/update_stars.sh --apply` 刷新 **39 处 / 7 个文件**（ch01、ch04、ch05、ch06、ch08、ch09、ch10），清单 51 条 / 41 个仓库，`--check` 全绿（51 条已是最新，退出码 0）
- 涨幅最大三家：**`deepseek-ai/deepseek-harness` 281.4K → 285.4K**、**`anthropics/skills` 194.9K → 198.7K**、**`ChromeDevTools/chrome-devtools-mcp` 56.6K → 58.8K**；旗舰 `openclaw/openclaw` 394.5K → 395.0K（破 395K）
- `microsoft/agent-framework` 本周仍返 404（`gh api` 获取失败，跳过该条）。官方文档与 `Agent-Framework-Samples` 仓库 homepage 仍指向该地址，`microsoft/autogen` 同日正常，维持「不改链接、待复查」判断；页面上的 `14.7K star` 未动
- 清单无新增：本周（11-16 ~ 11-21）没有再出现带 star 的新工具条目，11-21 已把 4 条 DSH 插件纳入
- `npm run build` 通过（VitePress 1.6.4，2.63s）

---

## 2026-11-21 23:00 · 每日时效更新

> 例行日增量：核对 11-20 之后的官方口径。模型侧继续静止——OpenAI、Anthropic、Google、DeepSeek 四家的 changelog 最新条目分别停在 11-19、11-17、11-19、11-13，没有新旗舰、没有新弃用。实质变化在工具朝：Claude Code 又出一版（这次有功能不是纯修复）、Antigravity App 支持 MCP Apps。另把昨天「有发布无官价、所以没写」的 GPT-Live-1.1 补上——官方定价页今天已有按分钟单价。

### 新增

- **章节三 / OpenAI 行尾部**：新增语音线 **GPT-Live** 口径——**GPT-Live-1.1（2026-11-19）** 改进多语种下的发音、口音一致性与转写，**按秒计费**，活跃档 **$0.05 / 分钟**、待机档 **$0.02 / 分钟**（与 GPT-Live-1 同价）。依据：OpenAI changelog 11-19 条目（`gpt-live-1.1`，`v1/live/sessions`）+ 官方定价页 GPT-Live 小节（"Active rate / Standby rate: $0.05 / $0.02 per minute"，"bills voice sessions per second"）。**与上次判断的出入**：11-20 记「只有二手来源的价格，不写」——当时定价页尚未列出该模型；今天定价页已给出官方三值，故按一手来源补写

### 变更

- **章节四 / Claude Code 行**：`2.1.329` → **`2.1.330`（2026-11-20）**，前置四件事：① 新增内置画图 mod **easel**——被要求画图、或 MCP 返回指标结果时自动出图（Pro / Max，Team / Enterprise 视地区，macOS 与 Linux），可在 `/config` 关掉自动图表；② **可登录 Anthropic Enterprise Admin Console 管理的组织**，`claude auth login` 后套用组织设置与云厂商 / 网关；③ **定时任务与 `/loop` 最长运行期 7 天 → 30 天**（旧任务仍按 7 天）；④ 自托管 runner 新增 `--start-dir` / `SELF_HOSTED_RUNNER_START_DIR`。修掉压缩超长对话后卡死数分钟、WebFetch 在某些页面卡住或返空、`ExitWorktree` 删掉另一会话正在用的 worktree、多进程同时保存用户设置互相覆盖、`/stats` 按 UTC 而非本地时区统计日活。依据：官方 `CHANGELOG.md` 2.1.330 条目 + `gh api repos/anthropics/claude-code/releases`（v2.1.330，2026-11-20T22:32Z，`prerelease=false`）+ `npm view @anthropic-ai/claude-code version`（2.1.330）
- **章节四 / Claude Code 2.1.329 段**：补一句 **`max_tokens` 自动重试在 2.1.330 又被加回来了**——2.1.329 撤掉的那条重试只活了一天。依据：2.1.330 条目 "Reverted 2.1.329's removal of the automatic retry when `max_tokens` exceeds a model's or gateway's limit"
- **章节七 / Antigravity 行**：补 App 版本口径——**2.34.0（2026-11-20）支持 MCP Apps**（MCP 服务器可把可直接渲染的界面带回对话），同版把 **Gemini 4 Neon 与 Orchestrator 开放给符合条件的付费消费档**，15 项改进 + 24 项修复。依据：`antigravity.google/docs/changelog`「Antigravity App v2.34.0 · November 20, 2026」条目原文

### 修复

- **章节四 / Codex 默认模型三处下游表述**：11-20 只改了正文（`0.171 起目录默认 gpt-6.2-sol`），漏了同一文件里三处仍写旧默认值——**模型支持矩阵**「默认模型 `gpt-6-astra`」→ **`gpt-6.2-sol`（0.171 起目录默认）**，可切换范围补 `gpt-6.2-astra`（旗舰 $8/$40）；**选型对比表**「`gpt-6-astra` 默认，可切 6.1 Sol / 6.1 Terra / Luna」→「`gpt-6.2-sol` 默认，可切 6.2 Astra / 6.1 Sol / 6.1 Terra / Luna」；**选型建议**「默认 `gpt-6-astra`，建议切 6.1 Sol」→「默认 `gpt-6.2-sol`（$2/$10），最难的任务切 6.2 Astra（$8/$40），视觉 / 电脑操作用 6.1 Terra（$1/$5）」。依据：Codex 0.171.0 release note「Sol as the default catalog selection」+ 官方定价页两档价格；原因：昨日改动只在表格详情单元格内落笔，未回扫同页三处摘要

- **章节十三 / 实战项目行**：外链体检发现 `github.com/langchain-ai/langchain/tree/master/templates` **已 404**——`templates` 模板目录从 LangChain 主仓移除（默认分支仍是 `master`，顶层只剩 `libs` / `openwiki` 等，`libs/` 下也无 templates；旧文档页 `python.langchain.com/docs/concepts/templates` 同时 301 回 overview）。**旧值 → 新值**：`LangChain Templates`（深链）→ **`LangChain 官方仓库`**（根地址，实测 200），说明改为「原 `templates` 目录已移除，旧链接已 404」

### 工程

- `npm run build` 通过（VitePress 1.6.4，2.21s）
- 按约定**未跑** `scripts/update_stars.sh`、未核 `stargazers_count`、未改任何 star 数字（star 由每周日的独立任务负责）
- 外链全量体检 185 条（全书去重）：除 `api.deepseek.com` 三个端点 401（需鉴权）、`arena.ai` / `claude.ai` 403、`cursor.directory` 429（反爬 / 限流）外，**2 处 404**——`langchain/tree/master/templates`（已在「修复」中处理）与 `microsoft/agent-framework`（**未改动**：微软官方文档 `learn.microsoft.com/agent-framework` 与 `Agent-Framework-Samples` 仓库的 homepage 仍指向该地址，同日 `microsoft/autogen` 正常 200，故判为临时不可达或刚发生变更，待次日复查）；`easy-vibe` 一次 000 复检 200，属瞬时超时

---

## 2026-11-20 23:00 · 每日时效更新

> 例行日增量：核对 11-19 之后的官方口径。模型侧全线静止（四家旗舰的价格、上下文、弃用表都没动），实质变化集中在工具版本与世界模型的 API 化：Codex 换代并把默认模型写进 release note、OpenClaw 出补丁版、Genie 4 从「订阅者可用」变成「API 可买」。

### 新增

- **章节一 / 最新动态**：新增 **2026-11-19 v2026.11.6** 行（当前 stable / npm `latest`，**386 个 PR / 157 位贡献者**、48 个直接提交）。三条行为变化：① macOS / Linux 上一部分原本自动执行的 shell 命令改为弹审批或被拒（安全修复）；② 默认日志迁到所选状态目录，外部日志收集器需改路径或改用 `openclaw logs`；③ Git 更新默认不再构建 TypeScript 声明，需 `.d.ts` 要设 `OPENCLAW_RUN_NODE_SKIP_DTS_BUILD=0`。另记两条值得警觉的修复（更新技能会把 API Key 引用静默替换成明文、Doctor 与更新迁移错误合并 API 与 Claude/Gemini CLI 路由），并注明捆绑 Codex 升到 0.169.0、Grok OAuth 代理 1.0.13、`beta` 标签为 2026.11.10-beta.1。依据：`gh api repos/openclaw/openclaw/releases/tags/v2026.11.6`（386 PR / 157 contributors）+ `docs.openclaw.ai/releases/2026.11.6`（行为变化与修复清单）+ `npm view openclaw dist-tags`（latest / extended-stable 2026.10.33 / beta 三值互证）
- **章节三 / 世界模型 · Genie 4**：补 API 侧口径——**2026-11-19 起 `genie-4` 在 Interactions API（`v1beta`）GA**，只开付费档 **$1.50 / 百万输入、$9.00 / 百万文本输出、$17.50 / 百万视频输出**（约 $0.10/秒，含立体声），输出 **24 fps 16:9 可操纵视频 + 48 kHz 立体声**、走 WebRTC / WebSockets 流式，可用 WASD / 方向键与中途文本事件实时改机位。依据：Gemini API 官方 release notes 11-19 条目（"Genie 4 (`genie-4`) generally available (GA)"，含三条单价）

### 变更

- **章节四 / Codex CLI 行**：`最新 0.170.0（2026-11-18）` → **`0.171.0`（2026-11-20）**，要点前置为「**模型目录纳入 `gpt-6.2-sol` / `gpt-6.2-astra`，Sol 是目录默认项**」，另补 TUI 工作区默认开启、undo / redo 快捷键、`codex exec --remote`、`/rc`、`/remote`、`/statusline`。依据：`gh api repos/openai/codex/releases/tags/rust-v0.171.0`（00:44Z，`prerelease=false`）+ `npm view @openai/codex dist-tags`（`latest=0.171.0`，`alpha=0.173.0-alpha.1` 不计）
- **章节四 / Codex 默认模型口径**：`0.170 的变更记录没提默认值，6.2 要用 /model 自选、别假设会跟着换` → **`0.171 起模型目录默认项是 gpt-6.2-sol`**（官方原话 default catalog selection），保留「目录默认 ≠ 已存配置被改写」的提醒。**上次判断错在哪 → 11-17 至 11-18 看的是 0.170 的 release note，它确实没写默认值，据此写成「官方未交代」；0.171 的 New Features 第一条直接写明 Sol 为 default catalog selection**，这次以该条为准
- **章节四 / Claude Code 行**：`2.1.328` → **`2.1.329`（2026-11-19）**：`/tasks` 升为会话级总览（定时任务 / `/loop` 唤醒 / 目标 / 对话分叉）、`/mcp` 服务器页新增 Server message 行显示被拒 HTTP MCP 的 JSON-RPC 错误、`/status` 增 Marketplace auto-update 行、OpenTelemetry 与 Code Mode 可同时开；修 `~/.claude.json` 读不到时保存会清空 / 重置（会丢配置）、macOS Keychain 只读不写导致反复登出、`/teleport` 选云会话顶掉当前对话、`application/octet-stream` 的 PDF / 图片 / Office 被存成 `.bin`，并撤掉 2.1.326 在 `max_tokens` 报错处的自动重试。2.1.328 压成「前一版」保留。依据：官方 `CHANGELOG.md` 2.1.329 条目 + `npm view @anthropic-ai/claude-code time`（2.1.329 = 2026-11-19T18:40Z）
- **章节一 / 时间线口径**：11-17 行的「当前 stable」→ **「11-17 起为 stable，已被 11.6 接替」**；11-18 行的「stable 未动，仍是 11.5」→ **「当天 stable 仍是 11.5，次日由 11.6 接替」**。原因：原写法是当日快照，留到第二天会与表头新行自相矛盾

### 工程

- `npm run build` 通过（VitePress 1.6.4，2.40s）
- 按约定**未跑** `scripts/update_stars.sh`、未核 `stargazers_count`、未改任何 star 数字（star 由每周日的独立任务负责）
- 外链无新增，未触发体检

## 2026-11-19 23:00 · 每日时效更新

> 例行日增量：核对 11-18 之后的官方口径。主线是**Google 补上中间档**——Gemini 4 Neon 直接 GA，位置明确「夹在 Hydrogen 与 Carbon 之间」，顺带把 Genie 4 从「10 月发布」推进到「已向 AI Ultra 开放」；工具侧是 Claude Code 与 Antigravity CLI 的连续补丁。

### 新增

- **章节三 / 编程对比表**：新增 **Gemini 4 Neon** 行（$3 / $15，1M，快）。依据同下条
- **章节三 / Gemini 行**：新增「同日 API 另开一项能力」——**Word / PowerPoint / Excel 等 Office 与 OpenDocument 文件可直接传**，可按页码范围、工作表页签、单元格区域、时间段或内容层（页图 / 提取文本 / 公式 / 视频逐字稿）切片计费。依据：官方 release notes 11-18 条目「Multimodal file processing and slicing」

### 变更

- **章节三 / Gemini 行**：`三档并列（Argon / Carbon / Hydrogen）` → **四档**，补 **Gemini 4 Neon**（**2026-11-18 直接 GA**，$3/$15、缓存 $0.15 且**只支持隐式缓存**、统一 1M 上下文、长输出可续写到 1M（同步档默认 64K）、四档思考默认 `high`、**无免费档**、同日成为 Antigravity 的默认模型）。依据四处一手互证：`/docs/changelog` 11-18 条目明写 "generally available (GA)" 与价格档位、`/docs/pricing#gemini-4-neon`（逐档价 + Batch $1.50/$7.50）、`/docs/whats-new-gemini-4-neon`（定位原文 "sits between Hydrogen and Carbon"）、`/docs/deprecations`（Neon 11-18 发布、四个 Gemini 4 档位**均无下线日**）
- **章节三 / Gemini 行 · 促销窗口口径**：`$2/$10 推广价、2026-11-30 后恢复 $4/$20` → **只到 11-30，12-01 起 $4/$20**（缓存输入同步 $0.10 → $0.20）。官方定价页原文是 "through November 30, 2026 / starting December 1, 2026"，原写法容易读成「11-30 当天就涨」
- **章节三 / 对比表下方注释**：`Hydrogen 是常规价，不在此列` → 补 Neon 同为常规价；**Orchestrator 的规划档 `Carbon → Neon`**（2026-11-18 起 Neon 规划、Hydrogen 执行）。依据：Antigravity 官方 changelog 11-18「Gemini 4 Neon」条 + Google 官方 whats-new 页「pair with Hydrogen in multi-model workflows」
- **章节三 /《怎么读版本号》**：同代档位一行补 Neon（`Neon / Carbon / Argon / Hydrogen`）
- **章节三 / 世界模型**：`Genie 3（11B / 720p / 24fps，2026-01 起经 Project Genie 开放）` → **Genie 4**（2026-10 发布，**11 月起经 Project Genie 向合格的 AI Ultra 订阅者开放**；架构上是「建在 Gemini 家族之上」——Gemini Omni 负责真实感、其他 Gemini 模型负责连贯性与推理，可边跑边改事件 / 机位 / 声音），Genie 3 降为上一代。依据：`deepmind.google/models/genie/` 页面正文 + DeepMind 博客索引两条（10 月 "Genie 4: A new generation of world simulation"、11 月 "Genie 4 is now available"）
- **章节七 / Antigravity 行 · CLI**：`11 月连发 10 版至 1.5.9` → **最新 1.5.12（2026-11-19）**，并补 1.5.10（11-17，`--remote-agent` 加 accept-edits 模式、Orchestrator 开放给 Gemini Enterprise / ADC）、1.5.11（11-18，subagent 标签拖拽引用、Vim 撤销语义、`agy plugin validate` 支持 `.zip` 与 GitHub URL）、1.5.12（11-19，Remote Control 并排分屏、配 `GEMINI_API_KEY` 可用 Neon、`/fork` 提速）。原「连发 10 版」这个计数无法复核，删掉改用具体版本号。依据：`antigravity.google/docs/changelog` 的 Antigravity CLI 标签页（三条均带日期，"Latest" 标在 1.5.12）
- **章节七 / Antigravity 行 · 模型列与 Orchestrator**：模型列补 **Neon** 并注明「11-18 起为没手动选模型时的默认」；Orchestrator 由「Carbon 规划、Hydrogen 执行」改为「**11-18 起 Neon 规划、Hydrogen 执行**（此前是 Carbon 规划）」
- **章节四 / Antigravity CLI 行 · 模型列**：补 `Gemini 4 Neon`，并注明 1.5.12 起配 `GEMINI_API_KEY` 也可用
- **章节四 / Claude Code 行**：`2.1.327` → **`2.1.328`**（2026-11-18，144 条修复：auto 模式的自动判断扩到 Bedrock / Google Cloud Agent Platform / Microsoft Foundry / Claude apps gateway，未指定权限模式的交互式会话直接落在 auto；MCP 工具 schema 以 `anyOf/oneOf/allOf` 开头不再整段消失，单个坏 schema 只跳过该工具；自动压缩不再复用旧系统提示词；修 zsh `=cmd` 被误展开；`mcp_tool` hook 增 `"onFailure": "block"`；自托管 runner 增三个参数与两个编排器指标）。2.1.327 的内容压缩为「前一版，侧重凭证与体检」保留。依据：Anthropic 官方 `CHANGELOG.md`（raw 源）+ `npm view @anthropic-ai/claude-code version` 双确认

### 修复

- **章节四 / DSH 版本口径**：`npm latest 仍是 0.2.2-rc.1（11-04），next 已到 rc.5` → **`latest` 与 `next` 两个 dist-tag 现在都指向 `0.2.2-rc.5`（11-18）**，即 `npm i -g @deepseek-ai/dsh` 拿到的就是 rc.5。上次判断错在哪 → 当时只查了 dist-tag 的静态值、把「latest 停在 rc.1」当成长期状态，实际 npm 在 rc.5 之后把 `latest` 一起迁了；这次用 registry 的 `dist-tags` + 各版本 `time` 两处对过

### 工程

- `npm run build` 通过（VitePress 1.6.4，2.25s）
- 外链体检：ai.google.dev（首页 / pricing）、antigravity.google、deepmind.google/models/genie、api-docs.deepseek.com 五条均 200

### 观察到但未写入

- **微软 Ignite 2026 的七款 MAI 模型**（11-17）：MAI-Code-2 称达 GPT-6.1 Sol 98% 性能、成本 40%，已在 GitHub Copilot 全档上线。**价格两套口径互相矛盾**——TechTarget 写「标准价 $1/$5」，北京商报引从业者称「$1/$5 是五折促销价，2027-05-17 起翻倍」；且 Code-2-Flash 仅 Foundry 私有预览、无公开通用 API 与定价页，先不写
- **腾讯 Q3 财报称「受先进半导体进口限制，下一代混元推出节奏会拉长」**：财报电话会口径，非产品事实，且与 Hy4 / Hy4 flash 的在役状态不冲突
- **Anthropic IPO 定价 $83 / 股**（11-19 纳斯达克挂牌）：资本市场事件，不属本书章节范围
- **MiniMax H3 Image**（11-10 开源权重图像模型）：与本章「文本 / 语音 / 视频」叙事无关，暂不单列
- **MTEB eng v2 榜首分数**：仍取不到官方 featured 榜的可引用数值，维持不写

---

## 2026-11-18 23:00 · 每日时效更新

> 例行日增量：核对 11-17 19:00 之后约 28 小时的官方口径。今天三件事——**OpenAI 把旗舰换成 GPT-6.2 双子并降价 20%**、**腾讯把 Hy4 flash 的权重放出来了**、**DeepSeek 把「模型自己触发的搜索」改成免费**。

### 变更

- **章节三 / OpenAI 行**：`四层并列（Astra / 6.1 Sol / 6.1 Terra / Luna）` → **GPT-6.2 双档置顶**：`gpt-6.2-astra`（$8/$40、缓存 $0.40，输入输出较上代降 20%、缓存降 60%）与 `gpt-6.2-sol`（$2/$10、缓存 $0.10，维持 6.1 Sol 价），均 1.05M / 128K、五档 effort、Ultrafast 加速档（2027-02-28 前 3 倍价、之后 6 倍）、**>272K 输入按长上下文另计**（Astra $16/$60、Sol $4/$15）。同时把「旧档怎么办」写清：GPT-6 Astra / 6.1 Sol / 6.1 Terra / Luna **都不在弃用名单，API 仍可调用**，6.2 是往顶上插一层而不是把旧档下线；**没有 6.2 Terra / 6.2 Luna**。依据：OpenAI 官方 changelog（11-17 条目）、`developers.openai.com/api/docs/pricing`（逐个模型核价）、`/api/docs/models`（上下文与 effort 档）、`/api/docs/deprecations`（确认 6.0 / 6.1 未被弃用）四处一手互证
- **章节三 / 编程对比表**：`GPT-6 Astra $10/$50`、`GPT-6.1 Sol $2/$10` → **`GPT-6.2 Astra $8/$40`、`GPT-6.2 Sol $2/$10`**
- **章节三 / 非编程表与选型建议**：长文档分析、多轮对话、日常编码、长文档 / 多模态四处引用同步换成 6.2（6.1 Terra 保留——视觉推理档没有换代）
- **章节三 / 《怎么读版本号》**：代际行补 `GPT-6.1 → GPT-6.2`；第 3 条原只讲「新档插在旧旗舰下方」，补上反例——**6.2 是「同名换代、往上盖一层」**，旧旗舰不下架但不再是首选，最容易按旧价做预算
- **章节三 / 腾讯混元行**：`计划开源，权重未放` → **2026-11-18 已开放权重**（Hy4-flash / Hy4-flash-FP8 / Hy4-flash-base 三个仓库，Hugging Face / ModelScope / GitCode / GitHub，腾讯 Hy License，官方同时预告 Hy4 本体也在加速开源）。依据：HF 仓库实测存在（三个 repo，11-17T03:44Z 建库）+ 腾讯官方新闻稿 + 凤凰 / IT之家 / 新浪同源报道
- **章节三 / DeepSeek 周边 API**：`Web Tools 随对话触发同样计费` → **2026-11-18 12:00（北京）起，模型侧触发的服务端搜索与抓取不再计费，只算 token**；显式调 `/v1/tools/search`、`/v1/tools/fetch` 仍按 $0.75/千次成功请求。下方「计费仍是 token 费 + 工具调用费两条线，开参数不会让工具调用变免费」整段作废并重写。依据：`api-docs.deepseek.com/quick_start/pricing` 页内公告原文
- **章节一 / 最新动态**：新增 **2026-11-18 发版 extended-stable 2026.10.33**（LTS 渠道接替 2026.9.37，stable 未动；兼容性基线锁 11.4；四条重点是有界内存、更新中断自愈、回复跨重启存活、共享会话隐私；分发只含 npm 核心包 + 官方插件 + Gateway 镜像，不含原生应用）；09-19 行的「现 extended-stable 为 2026.9.37」同步改为 2026.10.33
- **章节四 / Claude Code 行**：`2.1.326` → **`2.1.327`**（2026-11-17：`claude mcp add-json <name> -` 支持从 stdin 读 JSON，令牌不进命令行历史；`/status` 新增损坏文件 / 键位冲突 / 不可用沙箱 / 被忽略权限 / 永不匹配的 hook matcher 体检清单；`/tui classic` 成为非全屏渲染器的正式名）
- **章节四 / Codex CLI 行**：`0.169.0` → **`0.170.0`**（2026-11-18：TUI 实时语音走 WebRTC 协商、OTel 导出器支持刷新鉴权头、实验性支持跨环境同名 MCP 服务器；修 MCP OAuth 凭证竞态、Cloud 会话重连、Windows 沙箱权限保留）。默认模型表述从「仍为 `gpt-6-astra`」改为**「此前是 `gpt-6-astra`，11-17 起 6.2 两档可经 `/model` 选用」**——0.170 release notes 没有提默认值，官方 ChatGPT 文档也只写「用 model picker / `/model`」，不替它猜
- **章节四 / DSH 版本段**：`next 已到 0.2.2-rc.3（11-13）` → **`next` 迭代到 0.2.2-rc.5（11-18）**，`latest` 仍停在 rc.1

### 修复

- **Hy4 flash 参数量**：`224B 总参 / 激活 12B` → **`220B 总参 / 每 token 激活 11.3B 文本 + 0.43B 视觉`**。上次是照 11-16 新闻稿的整数口径写的；本轮权重开放后官方模型卡给了可核对的拆解——155.5B 主干 + 63.5B Engram + 0.43B ViT + 0.85B DFly2 = 220.25B，与 HF safetensors 实际统计（220,251,201,958）一致，故以模型卡为准
- **同一行的「计划开源」**：11-17 的稿子写「权重未放」当时正确，但只隔一天就失效——**权重类表述的保质期同样很短**，以后写「计划开源」一律带上核查日期

### 工程

- `vitepress build` 通过（2.13s）
- 本轮**未触碰任何 star 数字**，未运行 `update_stars.sh`——star 由独立任务每周刷新
- 外链体检：新增引用无死链（`huggingface.co/tencent/Hy4-flash`、`github.com/Tencent-Hunyuan/Hy4-flash`、`modelscope.cn/.../Hy4-flash` 均 200）
- 核过但**未改**：Anthropic 四档（Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5，价与上下文一字未变）、Gemini 三档（Argon / Carbon 仍 $2/$10 推广价，11-30 后 $4/$20；Hydrogen $1.50/$7.50）、DeepSeek 两档模型价、Qwen4-Max（仍未开放权重）、Kimi K3.1 Pro（HF 建库仍是 11-02）、GLM-5.3（5.4 / 5.5 未发布）、MiniMax M3.1 Flash、Antigravity CLI 官方 changelog 仍 **1.5.9**、OpenClaw stable 仍 **2026.11.5**、ch02 各套餐刊例价

### 未写入（依据不足或不在范围）

- **Codex 默认模型是否已切 6.2**：0.170 release notes 与官方文档都没写默认值，只有「用 `/model` 选」。按「官方没说就不替它断言」处理，正文改成提示读者自己确认
- **OpenAI 的法律 / 生命科学门类变体**（`gpt-6.2-astra-law`、`gpt-6-rosalind`）：定价页确有这两行，但 24 小时内找不到发布公告或模型页，暂不单列
- **MTEB English v2 榜首**：官方 featured 榜显示 `ingot-8b-r3` 居首，但具体分数取不到（榜单前端渲染），无法与正文的 74.22 做同口径对比，故不动 ch11
- **Antigravity CLI 1.5.10**：官方 `/docs/changelog` 的 CLI 目录仍到 1.5.9，维持上轮判断不写
- **Gemini 4 Krypton / Helix**：仍只有传闻，官方模型页无此二档
- **腾讯 Hy4 本体开源**：官方只说「加速开源」，无日期无仓库，不当既成事实

---

## 2026-11-17 19:00 · 每日时效更新

> 例行日增量：核对 11-16 19:00 之后 24 小时的官方口径。今天的主角是**两家国产厂商同时把「旗舰」重新定价**——阿里把 Qwen4-Max 从预览转正式并给出书面价格，腾讯把激活参数砍到 12B 的 Hy4 flash 压到 ¥0.5/百万 token。

### 变更

- **章节三 / 阿里 Qwen 行**：`现役旗舰 Qwen3.8-Max` + `Qwen4-Max 仅 11-11 预览、11-25 下线、参数 / 价格 / 权重均未公布` → **`现役旗舰 Qwen4-Max（2026-11-16 正式发布，qwen4-max）`**：2.4T 总参 / **71B 激活**（另有 328B N-gram embedding）、Gated DeltaNet + Qwen 稀疏注意力、原生视觉（文本 / 图片 / 视频入、文本出）、1M 上下文；北京 **¥10 / ¥30**、缓存命中 ¥0.5，国际站 **$1.50 / $4.50**、缓存 $0.075；**权重不开放**，官方只说「中小尺寸 Qwen4 将陆续开源」。依据为阿里云 11-16 新闻稿、alibabacloud.com 企业版博文（11-17）、百炼价格页三处互证，另有南都 / 品玩 / IT之家同日转述。⚠️ **11-14 与 11-16 两轮都只核到 11-11 的预览公告**，据此写成「参数价格权重全无」，这次被正式发布直接推翻——`preview` 口径最多撑一周，旗舰档尤其不能只信预售稿
- **章节三 / 腾讯混元行**：原单行 Hy4 → **两档并行**，新增 **Hy4 flash（2026-11-16）**：224B 总参（含 64B Engram）/ **激活仅 12B**、多模态、1M 上下文、**¥0.5 / ¥2 / 缓存 ¥0.02**、解码 >150 tps、KV cache 为 Hy4 的 1/6；官方定位「大多数日常任务用它，长程软件工程才上 Hy4」，单任务成本 **Hy4 的 1/20** 按的是自家 WorkIndex 内部评测（已在正文标明不是公开榜单）。依据为腾讯官网中英文新闻稿 + 环球网 + 新京报三方一致
- **章节三 / OpenAI 行**：补一条**受审核的门类专用线 GPT-6 Cyber**（2026-11-05，`gpt-6-cyber`，$20/$100，1.05M 上下文 / 922K 输入 / 128K 输出），只对通过 Daybreak Red 审核的组织开放；正文明确写「通用编码并不优于 Astra」以免被当成 Astra 的升级版。这是一条**补漏**：11-05 的发布在前两轮日增量与 11-14 的季度审计里都没抓到
- **章节三 / 对比表与选型建议**：编程场景表 `Qwen3.8-Max $2/$6` → **`Qwen4-Max ¥10/¥30`**；中文写作、中文项目优先两处的首选同步换名；新增一条「预算敏感又要多模态 → 混元 Hy4 flash」
- **章节三 / 《怎么读版本号》第 2 条**：例子从「Qwen4-Max 预览只到 11-25」改为「11-11 上线、**11-16 就出了正式版并给出书面价格**」，并补判断标准——看它有没有**价格页**与**明确下线日**，两者都没有就只当试用
- **章节一 / 最新动态**：新增 **2026-11-17 发版 v2026.11.5**（官方口径 **351 个 PR**）。七条 Highlight 六条是可靠性（重启保留排队消息、Doctor / Gateway 启动失败**自动回滚**、Telegram 内渲染交互组件、内存索引重建恢复、主账号不再阻断 Claude CLI 兜底、设备文件夹可选、二进制附件不串成提示词），**夹了一条破坏性变更**：第三方 harness 要在宿主 `runAttempt` 内注册会话级活跃运行，插件 RPC 改用授权 Gateway 方法派发，start-owner 观察字段改名 `startDeadlineAtMs`。11.4 / 11.3 两行的「当前 stable」标注同步下移
- **章节四 / Claude Code 行**：`2.1.325` → **`2.1.326`**（2026-11-16，Code Mode 可与 agent teams 同开、`/status` 新增「功能被 provider 还是环境变量关掉」一行、Ctrl+O 展开折叠的启动提示、新增 `OTEL_RESOURCE_INCLUDE_HOST`）
- **章节二 / 腾讯云 Token Plan 行**：Hy 线可选模型 `Hy3、Hy4 preview` → **`Hy3、Hy4（正式版）、Hy4 flash`**（价格档位未变）

### 工程

- `vitepress build` 通过（2.13s）
- 本轮**未触碰任何 star 数字**，未运行 `update_stars.sh`——star 由独立任务每周刷新
- 核过但**未改**：Codex CLI 仍 `0.169.0`（`0.170` / `0.171` 只有 alpha）、DSH 仍 `0.2.2-rc`（`rc.3`，11-13）、OpenClaw extended-stable 仍 `2026.9.37`、Antigravity CLI 官方 changelog 仍 **1.5.9**；Anthropic 四档价、OpenAI 四档价、Gemini 三档价（Argon / Carbon 推广价 $2/$10 **11-30 后** $4/$20）、DeepSeek 两档价均无变化

### 未写入（依据不足或不在范围）

- **Antigravity CLI 1.5.10**：两家第三方 changelog 镜像（devagentradar、havoptic）已挂 1.5.10 与详细修复清单，但**官方 `/docs/changelog` 的 CLI 目录只到 1.5.9**，按「官方未确认的版本号不写」处理，等官方页更新再补
- **阿里 Token Plan 的 Qwen4 尝鲜价**（19.5 元 / 2 万 Credits、39.5 元 / 4.5 万 Credits）：是**活动价且只 1 个月**，与主表「只写刊例价」的口径冲突，不入表
- **GLM-5.4 / 5.5**：仍未发布（智谱侧无任何模型页或价格页）；**Kimi / MiniMax / Meta / Mistral** 24 小时内无新版本、无调价
- **Qwen4 中小尺寸开源**：官方只说「将陆续开源」，**没有日期也没有仓库**，正文按预告写、不当既成事实

---

## 2026-11-16 19:00 · 每日时效更新

> 例行日增量：核对 11-15 19:00 之后 24 小时的官方口径。三处实质变化——**OpenClaw 出了新 stable**、**ch03 关于 DeepSeek 两档模型「只差一处」的判断已经不成立**、**决策模型不再是创业公司专属**。

### 变更

- **章节一 / 最新动态**：新增 **2026-11-16 发版 v2026.11.4**（当前 stable，npm `latest` 已指向它），并给 11.3 那行补上「现已被 11.4 接替」。依据是 GitHub release `v2026.11.4`（2026-11-16T04:17Z，`prerelease=false`）与 `npm view openclaw version` = `2026.11.4` 双向确认。11.4 是**纯稳定性版**：Highlight 六条（大会话内存 / 大库启动 / 回复可靠性 / 会话隐私 / 升级安全 / Safe Files）没有一条是新功能，故按「发版节奏快、功能靠大版本」的既定判断只记要点，不逐条展开 PR
- **章节三 / DeepSeek 接口层**：把「**唯一的**硬差异是图像输入只有 Flash 支持」改成**两条硬差异都在 Flash 一侧**——新增第二条：2026-11-13 开放的内置应用工具也只挂在 `deepseek-flash` 上。这条是纠错：原句会让读者以为 Pro 只是不能看图，实际连联网 / 读链接 / 文件输入 / 安全检查都用不了
- **章节三 / DeepSeek 新增小节「内置应用能力」**：补 11-13 官方 changelog《Releasing the full suite of application APIs》那一层——在原有请求里打开参数即可获得 `deepseek_web_search`（关思考=按需搜、开思考=多轮推理式搜读）、文件输入、`deepseek_read_url`、安全检查（面向公众必须开启），工具调用与上下文拼接由服务端完成；并注明官方同时开源了 `chat-demo` 参考客户端。这一层此前完全缺失，读者只能看到「周边 API 要自己拼装」的写法
- **章节三 / 决策模型小节**：表格代表由 `Jev` 改为 `Jev、Gemini Decision 1`，并新增子节《决策模型的第二个玩家：Gemini Decision 1》。依据是 Google 官方博文《Introducing the Gemini Decisions API》（2026-11-11，作者 Min Choi / Felix Yu），并由四家中文媒体同日转述交叉验证：`gemini-decision-1` 走 `v1beta` 与 AI Studio（**Preview**），单次最多 1,000 问、256K 多模态输入、端到端 150–250ms、**$0.10/百万输入且输出不计费**。新节给了一张 Jev vs Gemini 的六维对照表，并点明两件事：① 这一品类已进入大厂生产用法（Gemini Notebook 路由、Stitch、Google 搜索的 MCP 工具安全层）；② 短板在校准不在速度——越界输入缺「其他」兜底时会被强行归类，故兜底选项与置信度阈值是设计的一部分
- **章节七 / Antigravity 行**：CLI `1.5.8` → **`1.5.9`**（2026-11-14），「11 月连发 9 版」→ **10 版**。补两条实装：`run_workflow` 从灰度转**对所有人开放**（用 CLI 自带 Python，本机不必装 Python）、新增 `pluginControls` 托管设置（非 Gemini Enterprise 组织也能整体禁插件 / 关市场）。同时把 Dynamic Workflows 那句「不再限于灰度」写清，避免与新 CLI 描述打架

### 工程

- `vitepress build` 通过（2.31s）
- 本轮**未触碰任何 star 数字**，也未运行 `update_stars.sh`——star 由独立任务每周刷新（11-15 用户定下的规则）
- 核过但**未改**：Claude Code 仍 `2.1.325`（11-13）、Codex CLI 仍 `0.169.0`（11-13，`0.171.0` 只到 alpha.7）、DSH 仍 `0.2.2-rc`、OpenClaw extended-stable 仍 `2026.9.37`；Anthropic 四档价（$8/$40、$4/$20、$2/$10、$0.10/$0.50）、OpenAI 四档价（$10/$50、$2/$10、$1/$5、$0.10/$0.50）、Gemini 三档价（Argon/Carbon 推广 $2/$10 **12-01 起 $4/$20**、Hydrogen $1.50/$7.50）、DeepSeek 两档价均无变化

### 未写入（依据不足或不在范围）

- **ZCode 3.18.2**：只有一家周报提到「下载页已移到 3.18.2」，官方站点与 npm 均无法直接取到版本号，**单一来源不写**
- **GitHub Copilot 12-14 弃用 6 个模型**：官方只说「六个」，**名单至今未公布**，无法写成可执行条目
- **华为云盘古 11-16 更新**：仅见聚合站转述，缺官方一手口径
- Anthropic 的 **Sonnet 4.5 于 2026-11-30 退役**：与本书在役模型清单无关（文档只写当前四档），不入正文

---

## 2026-11-15 19:00 · 每日时效更新

> 例行日增量：核对 11-14 19:00 之后 24 小时的官方口径。核心是一条判断被推翻了——**Gemini 3.8 Flash 并不是「仍在役」，它已被 Hydrogen 接替**。

### 变更

- **章节三 / Gemini 行**：`3.8 Flash / 3.8 Live 仍在役` → **`3.8 Flash 已被 Hydrogen 接替`**（3.8 Live 仍在役）。依据是 Google 官方迁移文档《Migrate to the latest Gemini models》把 `gemini-3.8-flash` 的迁移目标直接写成 `gemini-4-hydrogen`，并附完整迁移清单；Vertex 的模型生命周期表仍保留 `gemini-3.8-flash`（弃用日 2027-09-02），所以口径写成「已接替、Vertex 尚可调用至弃用日」而不是「已下线」。昨天（11-14）判断为「仍在役」是因为当天只核到发布公告、没核迁移文档，这次修正
- **章节三 / Gemini 行**：Hydrogen 的输出口径由「1M 上下文、1M 输出」收紧为「**输入+输出合计 1,048,576、单段输出上限 65,536**」。官方迁移文档明确这是统一额度 + 单段上限，超过 65,536 需走长解码 / 续写；原写法会让读者以为一次能吐 100 万 token
- **章节三 / Gemini 行与单价小节**：补 **11-14 起 Hydrogen 成为 Search「AI 模式」默认模型**，以及官方给的两个反差数字——Terminal-Bench 4.1 **57%**（3.8 Flash 18.2%）、默认档任务**快 2.5 倍**。这两条解释了 Google 为何敢弃用 Flash 这一档品牌
- **章节三 / 新增 Meta 行**：Muse Ember（2026-11-09）经 **Meta Model API** 对外，1M 上下文、原生文本 / 图像 / 音频 / 视频输入、**$0.10 / $0.50**，与 GPT-6 Luna、DeepSeek Flash 同价带。这是 Meta 第一次把自研模型做成付费 API，模型章此前完全没有 Meta 条目
- **章节三 / 混元行**：补**实时语音线 Hy Realtime**（2026-11-13 发布，新增 Agentic 工具调用与唱歌，已在元宝语音通话 / 腾讯客服上线，腾讯云 API 未开放、无对外定价）。同时刻意写明「无定价」，避免读者误当成可调模型
- **章节四 / Antigravity CLI 行**：模型列 `Gemini 4 Argon / Carbon、3.8 Flash、3.1 Pro` → `Gemini 4 Argon / Carbon / Hydrogen、3.1 Pro`。原写法漏了 Hydrogen 却留着已被接替的 Flash，与章节七自相矛盾，属内部不一致的修复
- **章节七 / Antigravity 行**：可选模型由 `… / Hydrogen、3.8 Flash、3.1 Pro` 改为 `… / Hydrogen、3.1 Pro（3.8 Flash 档已由 Hydrogen 接替）`

### 工程

- star 刷新 **14 处 / 4 个文件**（ch04 / ch05 / ch06 / ch08），`--check` 复验 **51 条全绿**；单次最大涨幅 `anthropics/skills` 194.6K → 194.9K
- `vitepress build` 通过（2.38s）
- 核过但**未改**：Claude Code 仍 2.1.325（11-13）、Codex CLI 仍 0.169.0（11-13，0.171.0 只到 alpha.5）、OpenClaw stable 仍 2026.11.3（11-15 的 11.5-beta.3 是预发布，不写）、DSH 仍 `0.2.2-rc.3`

---

## 2026-11-15

> 本次不是时效审计，是**章节四的内容补充**：DSH 在选型建议里只有一句「一切皆插件」，读者拿不到可执行的下一步，故补一节插件安装与发现机制 + 社区索引源 + 风险提示。外部事实均取自 `deepseek-ai/deepseek-harness` 仓库的官方文档（`docs/user/guide/plugin-market.zh.md`、`docs/cli-help.zh.md`）与 npm 元数据。

### 新增

- **章节四**：新增「DSH 插件推荐小结」。四个部分：
  1. **机制**——引官方 CLI 帮助的原文，说明 `dsh` 启动的 profile 本身就是「按序叠放的插件包补丁层，用户覆盖在最上面」；装插件的命令是 `dsh plugin --profile <name> add <包>`（该子命令实为把参数转发给 profile 目录下的 pnpm）
  2. **发现**——点明一处最容易踩空的地方：插件页的「发现」标签默认不存在，需先开启实验性组合包「自定义插件索引」；且**官方不内置任何索引源**，必须自行添加 format-1 的 JSON 索引 URL。这是 DSH 与 Claude Code 插件市场最大的差异
  3. **三个社区项目**（均标注非官方）：dsh-market（可视化市场兼索引源）、awesome-dsh-plugin（精选清单）、DSH Desktop（桌面外壳）
  4. **三条实践与一条风险**：索引源优先 npm / CDN（作者说明 dsh 对索引源有 15 秒超时）、只加可信源（引官方「DSH 检查文件格式，但不验证这些声明」）、警惕「免 Key 用前沿模型」类插件（点名 `dsh-our-free-model`，说明共享/转售凭证的条款与数据风险，但不推荐）

### 变更

- **章节四**：DSH 版本口径由「v0.1 开发者预览版」改为 **`0.2.2-rc`**（npm `latest` = `0.2.2-rc.1`，`next` = `0.2.2-rc.3`，GitHub 最新 release `dsh-v0.2.2-rc.3`，2026-11-13），并补一句指向新小节。原写法停留在 0.1，与 npm 实际发布脱节；**仍全部为预发布**，「不可用于生产」的定性不变

### 工程

- star 刷新 21 处 / 6 个文件，`--check` 复验 **51 条全绿**（原 47 条 + 新增 4 条）
- `scripts/stars.manifest` 新增 4 条（ch04 的 dsh-market / awesome-dsh-plugin / dsh-desktop / dsh-our-free-model），清单总量 47 → 51。⚠️ 表格里的 star 必须写成 `12.4K star` 而非 `12.4K`，因为脚本的 `TOKEN` 正则要求数字后紧跟 `star` / `星标`，否则会报「命中片段但该行没有 star 数字」
- `vitepress build` 通过（2.18s），产物已确认渲染出新节

## 2026-11-14

> 本次对应 2026-11 内容时效性审计（内部报告 `AUDIT-2026-11.md`，11-05 制定）的批次 A / B / C。因执行时距方案已过 9 天，**所有条目按 11-14 的现状重新核验**，其中两条与原方案不同（见文末）。外部事实均经官方文档、发布说明或一手报道交叉验证。

### 变更

- **章节三**：国际表重写。**Claude** 补 **Fable 5.2 / Mythos 5.2**（2026-11-09，$8/$40、1M 上下文 / 128K 输出、始终开启自适应思考，另有 2.5 倍速 fast 模式 $16/$80）与 Sonnet 5.5 / Haiku 5.5，并把 Opus 5.5 明确为「日常主力」；**OpenAI** 改为 Astra / 6.1 Sol / 6.1 Terra / Luna 四层并列，补 GPT-5.5 于 10-14 从 ChatGPT / Codex 下线（API 仍可调用）；**Google** 从「Gemini 4 尚未发布」改为 **Argon + Carbon 双旗舰**，并标注 $2/$10 推广价 **2026-11-30 后恢复 $4/$20**
- **章节三**：国产表换血。**DeepSeek** → V4.1-Flash-1017（10-17，MIT 权重）；**Kimi** → K3.1 Pro（10-23，2.8T / 104B 激活）；**MiniMax** 补 M3.1 Flash（10-19，428B / 23B）；**新增 腾讯混元 Hy4**（11-04 正式版，770B / 49B，首次视觉理解与 Computer Use）与 **Mistral Large 4**（10-29 开源权重）两条；**Qwen** 注明 Qwen4-Max 仅为预览（11-25 下线）；**GLM** 标注下一代未发布
- **章节三**：新增「**怎么读 2026 年的版本号**」小节——把代际 / 同代档位 / 推理强度 / 渠道别名四层拆开，配三条实用规则。这是原文档最大的认知缺口：同代 Terra 弱于 Sol 并不代表「版本更低」
- **章节三**：编程场景对比表改为带实际单价，非编程场景表新增「看图操作桌面」一行，选型建议按「日常 / 最难任务 / 中文 / 预算敏感」重排
- **章节四**：Codex CLI 从 0.156.1 更新到 **0.167.0（11-06）**，补 Vertex AI 内置 provider、`gpt-6.1-terra` 进目录、GPT-5.5 在 ChatGPT 登录会话退役、agent 指挥中心与 `/presets`；Claude Code 更新到 **2.1.325（11-13）**
- **章节四**：采用率口径替换——原「2026 年最受喜爱的 AI 编码工具（46% 偏好）」改为 **Stack Overflow 2026 开发者调查：Claude Code 65.5% vs Codex CLI 29.5%**（两者口径不同，不再混写）
- **章节二**：**方舟首两月 2.5 折已于 11-08 结束**，恢复 40 / 200 元刊例价（Agent Plan 包年五折 11-12 也已到期）；Kimi 会员覆盖模型更新为 K3.1 Pro，并标注 K2 系列 10-31 停止新用户接入；新增 **商汤 SenseNova Token Plan 公测 ¥0/月** 一行
- **章节二**：趋势节改写两处——「按请求次数计费的旧形态正在退场」补为**三分**（按次 / 按积分 / 订阅送工具额度 + 0 元公测）；「免费档没有如期普及」改为**已出现第一个真 0 元订阅**（商汤 Lite + 华为云码道），并提醒商汤给的是轻量版模型；另补「官网 / 电商 / 直播间三套价并存」
- **章节一**：时间线补 **2026-11-03（v2026.10.10 功能版，3,028 PR / 454 贡献者）** 与 **2026-11-08（v2026.11.2 修复版，当前 stable）**；能力清单补 **Chat Details 可观测面板、Advisor 自查、MCP Relay、MCP 事件触发**
- **章节七**：Cursor 补 10-20 Agent SDK、11-05 Build Live Apps、11-06 Grok Voice 实时语音三条，并说明官方已改为按功能发版、不再统一标注版本号；Antigravity 补 **CLI 1.5.x**（11-04 起连发 7 版、`agy acp`、`--remote-agent`）与 **`/swarm`** 预览；ZCode 补 **3.17.2（11-03）三个官方插件**
- **章节六**：Extensions 框架补一句三者用途（长任务托管 / 可交互 UI / 模态无关征询），并新增「**MCP 2.0**」别名说明——指的就是 2026-07-28 规范
- **章节十三**：MTEB 链接由 HF Space 改为官方 **`leaderboard.mteb.org`**，与章节十一保持一致，并提示先分清 v1 / v2
- **章节三**：DeepSeek 由单行条目扩为完整一节「**一个 Key 下的 API 全家桶**」，补齐此前完全缺失的旗舰档 **`deepseek-v4-pro`**（V4-Pro-0813：1.6T / 49B 激活、纯文本、1M 上下文 / 384K 输出、并发 500）。内容分三层：① 模型层——两档并列，给全低峰 / 高峰价与缓存命中比价，并指出「高峰」其实是北京时间 09:00–12:00 与 14:00–18:00，夜间与周末一律半价；② 接口层——OpenAI Chat Completions / Responses / Anthropic / Beta 四条 Base URL，说明 Claude Code 可直连；③ 周边层——Search & Fetch、Web Tools、文件解析与 OCR、TTS / ASR 的单价、计费条件与 QPS 口径。另补三个改名坑（`deepseek-chat` / `deepseek-reasoner` 已于 07-24 退役、`deepseek-v4-flash` 等旧别名被路由到新版、**「V4.1-Pro」并不存在**）与思考模式默认开启带来的三个 400 陷阱；编程对比表加 V4-Pro 一行，「怎么读版本号」补第 4 条（滚动别名会静默换代）

### 工程

- **star 批量刷新 43 处 / 8 个文件**：`scripts/update_stars.sh --apply` 执行，`--check` 复验 **47 条全绿**。涨幅最大的是 `deepseek-ai/deepseek-harness`（234.1K → 280.6K）、`anomalyco/opencode`（209.6K → 226.7K）、`farion1231/cc-switch`（135.5K → 154.3K）
- 新增外链 5 条均实测 200（`leaderboard.mteb.org`、腾讯云混元页、Mistral、商汤 Token Plan、Claude 模型总览）；`vitepress build` 通过

### 与 11-05 方案的偏差（按实际核验修正）

1. **Gemini 4 Carbon 原判「受限渠道、不能当公开 API 写」已被推翻**：Google 于 **2026-11-10** 起对全部付费开发者与企业开放 Carbon，Google AI Ultra 用户也可在 Gemini 应用、搜索 AI 模式与 Antigravity 中使用。原方案是按 10-28 的 Fairwind 阶段写的，执行时已过期
2. **Qwen4 原计划「只写已官宣、未开放」也需再收紧**：11-11 上线的只有 `qwen4-max-preview`，**仅 Token Plan 可调、11-25 下线**，参数 / 价格 / 权重均未公布——不是「四档已官宣」的状态
3. **GPT-6.1 Sol 发布日**：官方与多家追踪站均为 **09-29**（原方案写 10-01），按实测值改正

### 明确不写（沿用谣言隔离区）

- **Claude Opus 5.6**：截至 11-14 无模型 ID、无价格、无榜单条目，Anthropic 未确认
- **GLM-5.4 / 5.5**：官方目录仍止于 5.3 家族，且 11-01 复核确认无新代际
- **Qwen4 参数与跑分**：仅有非官方站点给出的数值，官方页面无 benchmark
- **GPT-6.1 Astra 取消**：单一来源，不写入

### 变更（当日 19:00 增量复核：补齐 11-10 ~ 11-13 的三条发布）

- **章节三**：Google 从「双旗舰」改为**三档并列**，补 **Gemini 4 Hydrogen**（**2026-11-12 发布**，$1.50/$7.50、1M 上下文 / 1M 输出、四档思考 `low/medium/high/xhigh`，官方定位「快速执行引擎」，可与 Carbon / Argon 搭班）。编程对比表加 Hydrogen 一行，「怎么读版本号」的同代档位补 Hydrogen。依据：Google 官方发布（Pichai 帖文 + 模型卡）+ 印度《商业线报》《IT 之家》《腾讯新闻》多源一致；**AA 智能指数 51 / xhigh 54，高于 Argon 的 50**，但这是厂商自评，正文只作定位说明不写成结论
- **章节四**：Codex CLI **0.167.0 → 0.169.0**（**2026-11-13**，同日连发 0.168 / 0.169，其间另有 0.167.1、0.167.2 补丁）。补 0.168 的 TUI 内 provider 选择、侧栏会话缩放（`leader z`）、音频附件与动图；0.169 的多标签侧栏、历史任务按名称/提示/目录搜索、终端内自定义 provider（SSH 走 device code）、`codex exec` 在不可信目录需 `--trust`。依据：`gh api repos/openai/codex/releases` 一手 release 正文
- **章节一**：OpenClaw **v2026.11.2 → v2026.11.3**（**2026-11-10**，当前 stable）。安全修复版、**无新功能**，官方口径 **56 PR / 36 位贡献者**：缓存与复用的插件结果按连接凭证隔离、插件传输钩子锁回 provider 源站、Signal 守护进程与内置语言服务器不再继承 Gateway 密钥、空指纹时保留已存证书并在传输前校验、必需沙箱下图片预览限在允许目录；另修更新中断后 Gateway 停摆、慢存储备份超时。extended-stable 同步为 **2026.9.37**。依据：GitHub release 正文 + 官方 docs 页
- **章节七**：Antigravity CLI 由「1.5.x / 连发 7 版」改为 **1.5.8（11 月共 9 版）**，可选模型补 Hydrogen；补两处调度层能力——**Orchestrator**（Carbon 规划 / Hydrogen 执行，Pro 与 Ultra 可用）与 **Dynamic Workflows**（`/run-workflow`，agent 先写 Python 脚本再确定性并发/分阶段跑 subagent，脚本需用户确认）

### 工程（同一时点）

- star 刷新 **9 处 / 4 个文件**，`--check` 复验 **47 条全绿**
- `vitepress build` 通过（2.22s）
- ⚠️ **`--check` 会因四舍五入边界抖动**：`ChromeDevTools/chrome-devtools-mcp` 实测 55,851（55.85K 临界点），首次 apply 记 55.8K、复验时又报 55.9K。二次 apply 后稳定。边界值仓库应一次 apply 到位再复验，不要误判成脚本 bug

### 与上午审计的出入

- 上午的审计方案（11-05 制定）**没有覆盖 11-10 ~ 11-13 这三天的新发布**：OpenClaw 11.3（11-10）、Gemini 4 Hydrogen（11-12）、Codex 0.168/0.169（11-13）都在方案之外，靠当晚增量复核补上。**教训**：季度审计之后仍需每日扫一遍「发布类」事实，方案冻结日之后的新版本它抓不到

## 2026-11-12

> 本次为**新增章节**，不是审计。前十六章围绕「用什么工具去造」，缺一层落地场景的视角，故补入第十七章。全部外部事实于 2026-11-12 联网核验，涉及版本号与日期的条目均已标注发布日期。

### 新增

- **新增第十七章「AI 应用与多模态创作」**（`docs/chapter17/17-ai-apps.md`），补足此前缺失的**多模态与应用场景**视角，共 10 个小节：基础大模型与通用助手、ChatGPT 类应用、AI 搜索、写作、编程开发（以指针引用章节二/四/七，不重复）、翻译、图像生成、语音识别与合成、影音创作、视频生成、视频内容总结，另附「按人群的组合建议」与「为什么不要照抄旧清单」
- **章节定位**：作为「应用层」接入，`docs/index.md` 全景架构图与章节目录、`docs/.vitepress/config.ts` 侧边栏均新增对应条目；章节十六页脚补「下一章」互链
- **README 同步**：内容结构范围更新为 `chapter01 ~ chapter17`，章节目录表补第十七章

### 核验要点（本章中易过期的判断）

- **Sora 已停服**：OpenAI 于 2026-03-24 宣布停止独立应用与 API，应用 2026-04-26 关闭、API 于 2026-09 关闭。本章明确标注，避免读者按旧资料选型
- **DALL·E 已从 ChatGPT 退役**，图像能力由 ChatGPT Images 系列承担（2.5 于 2026-09-08、2.6 于 2026-11-04 发布）
- **Suno 当前主力为 v6**（2026-09-09，含 v6-wild / v6-mini），旧版本随 v6 铺开退役，且**无公开 API**
- **ElevenLabs 当前为 Eleven v4 / v4 Turbo**（2026-09-28），90+ 语言，支持 `[audio tags]`
- **视频模型按能力分工**：Veo 3.1（口型与音频）、Kling 3.0（人体动作）、Seedance 2.0 Pro（多镜头一致性，港大 2026-10 评测文字生成视频项第一）、Runway Gen-4.5（编辑控制）、Gemini Omni Flash（对话式改片）
- **Kimi K3.1 Pro**（2026-10-27）2.8T 参数、1M 上下文，AA 智能指数 55 分列第 4

## 2026-09-23

> 本节对应内容时效性审计（内部报告 `AUDIT-2026-09.md`）。截至目前已完成：**批次 1**（P0 硬错误修复）、**批次 2 全部**（star 数 + 模型版本 / 上下文窗口 / 零散数据）、**批次 3**（章节二 Coding Plan 整章重构）、**批次 4 全部**（IDE/ADE、向量知识库、国产 Claw 扩军、CLI 模型矩阵），以及**术语落位**（新增章节十六）。全部外部事实均经实测或官方来源核验。

### 修复

- **章节三**：修正 Claude API 文档链接（`platform.claude.com/docs/zh-CN/claude/claude-api` 实测 404，改为 `platform.claude.com/docs/en/models/overview`）
- **章节四**：Gemini CLI 已于 2026-06-18 对免费 / Google AI Pro / Google AI Ultra 用户停服，条目改为继任者 **Antigravity CLI（命令名 `agy`）**，并标注企业版 Code Assist 不受影响；选型建议与对比矩阵同步更新
- **章节五**：Anthropic 官方技能数 **17 → 19**，补入 `academy-guide`（回答"怎么用 Claude"时推荐 Claude Academy 课程）与 `discernment-nudge`（给出实质回答后追加 2-3 个核查性追问）；分类导航的「团队协作」扩充为「团队协作与质量管理」
- **章节六 / 七**：**Windsurf 已于 2026-06-02 更名 Devin Desktop**，厂商由 Codeium 变更为 Cognition。章节七全章更名、链接改为 `devin.ai/desktop`（原 `windsurf.com` 实测 301 跳转）、核心模式 Cascade 改为 Devin Local（Rust 重写）；章节六的 MCP 客户端表同步更名
- **章节七**：补充 Cursor 归属变更——**Anysphere 于 2026-08-14 被 SpaceX 全资收购**（时间线：2026-04-21 签期权协议 → 2026-06-16 官宣 → 2026-08-14 交割完成）；版本号修正为约 3.21.x，Pro 价仍 20 美元/月并补充 Pro+/Ultra/Teams 档位
  > ⚠️ **请勿回退本项**：本项目 2026-05-11 曾将「Cursor 被 SpaceX 收购」作为**虚假信息删除**。当时该交易尚未官宣（2026-06-16 才官宣），删谣是正确的；交易此后真实发生并有官方与多源媒体来源，故本次补回。**这不是旧谣言复活。**
- **章节八**：AutoGen 已进入**维护模式**（仅安全补丁与关键修复，不再有新功能），标注新项目建议改用 Microsoft Agent Framework；MAF 补注 1.0 GA（2026-04-02）与统一 AutoGen + Semantic Kernel 的关系；选型对比矩阵与决策树同步调整
- **章节十三 / 十四**：统一 Anthropic 文档链接为 `platform.claude.com`（`docs.anthropic.com` 已非规范地址，实测 301 至 `platform.claude.com/docs/en/home`）；章节十四的 prompt-engineering 路径改为 `platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview`（实测 200）
- **章节六 / 十五**：修正 Claude Code 的 MCP 配置位置——原写 `.claude/settings.json`，实际该文件只承载 env / hooks / permissions，**不含 `mcpServers` 键**；改为项目级 `.mcp.json`（或 `claude mcp add`，用户级落 `~/.claude.json`）
- **章节七 / 十四 / 十五**：修正章节页脚互链末尾**多余的 `]`**（此前会渲染为字面量）

### 变更

- **章节六**：重写协议说明——**MCP 2026-07-28 规范**是发布以来最大修订，协议核心转为**无状态**：移除 `initialize` / `initialized` 握手（SEP-2575）与 `Mcp-Session-Id` 会话标识（SEP-2567）；新增 `Mcp-Method` / `Mcp-Name` 请求头路由、`server/discover`、可缓存列表结果、Multi Round-Trip Requests（SEP-2322）与 Extensions 框架（Tasks / MCP Apps / EMA）；OAuth 2.1 加固并确立 12 个月弃用窗口。**Roots / Sampling / Logging 三个早期能力及旧 HTTP+SSE 传输已弃用**。新增「协议演进」对照表与迁移提示

- **star 数批量刷新（30 处）**：覆盖 26 个仓库、6 个章节文件，数值全部经 `gh api` 实测；该批改动由新增的 `scripts/update_stars.sh` 自动完成（工具说明见下方「工程」）

| 仓库 | 原值 | 实测 |
| --- | --- | --- |
| `openclaw/openclaw` | 370K | **390.3K** |
| `nousresearch/hermes-agent` | 142K | **248.3K** |
| `anomalyco/opencode` | 158K | **209.6K** |
| `n8n-io/n8n` | 187K | **205.8K** |
| `ultraworkers/claw-code` | 191K | **195.3K** |
| `anthropics/skills` | 132K | **177.8K** |
| `anthropics/claude-code` | 122K | **147.7K** |
| `farion1231/cc-switch` | 66K | **135.4K**（翻倍） |
| `punkpeye/awesome-mcp-servers` | 87K | **95.5K** |
| `upstash/context7` | 55K | **62.4K** |
| `ChromeDevTools/chrome-devtools-mcp` | 39K | **52.5K** |
| `VoltAgent/awesome-openclaw-skills` | 48K | **52.7K** |
| `microsoft/playwright-mcp` | 32K | **37.5K** |
| `microsoft/graphrag` | 23K | **36.1K** |
| `github/github-mcp-server` | 30K | **33.1K** |
| `oraios/serena` | 24K | **29.7K** |
| `PrefectHQ/fastmcp` | 25K | **27.9K** |
| `NVIDIA/NemoClaw` | 20K | **22.5K** |
| `travisvn/awesome-claude-skills` | 12K | **15.1K** |
| `aiming-lab/AutoResearchClaw` | 12K | **14.5K** |
| `HKUDS/ClawWork` | 8K | **8.6K** |
| `ValueCell-ai/ClawX` | 7K | **7.6K** |
| `HKUDS/ClawTeam` | 5K | **5.5K** |
| `qingchencloud/clawpanel` | 2.7K | **2.9K** |
| `1186258278/OpenClawChineseTranslation` | 3.8K | 3.8K（持平） |
| `microsoft/agent-framework` | 13.7K | 13.7K（持平） |

- 后续每季度审计时，直接跑 `scripts/update_stars.sh` 即可完成全部星标刷新，无需手工核对

### 工程

- **新增 `scripts/update_stars.sh` + `scripts/stars.manifest`**：用 `gh api` 批量刷新文档中的 GitHub star 数。默认只输出差异（预演），`--apply` 才写入，`--check` 供 CI 使用；值统一格式化为一位小数的 K/M，并把旧写法里的保守 `+` 去掉（有精确实测值后不再需要）
- 清单按「**行级唯一片段**」而非仓库名定位——同一仓库星标常在同一章节出现多次、且可能跨章节（`openclaw` 在章节一出现 4 次，`Claude Code` 跨章节四/八），按仓库名泛匹配会误伤
- 有意排除「历史快照」类星标，例：章节一时间线 `| 2025-11-24 | 项目创建，仅 6 个月达到 370K star |` 描述的是当时节点，不随最新值变动
- 链接体检经验：**CSDN 对脚本请求返回 521 属反爬，并非死链**（同一 URL 用带浏览器标识的抓取工具可正常读取）。判定死链前先做站点对照测试，避免误删有效链接
- 仓库卫生：VitePress 构建期会向 `docs/.vitepress/` 泄漏 `config.ts.timestamp-*.mjs` 临时文件，已加入 `.gitignore`
- **README 同步与「维护」小节**：内容结构范围更新为 `chapter01 ~ chapter16`、章节目录表补第十六章；新增「维护」一节说明 `scripts/update_stars.sh` 的用法与清单定位约定；「参与贡献」补一条「内容变更请同步更新 log.md」
- **star 清单扩至 47 条 / 37 个仓库**（本批新增 LightRAG）；脚本预演 0 歧义警告

### 新增（批次 4 · IDE / ADE 部分）

- **章节七**：新增开篇「先搞清楚：IDE、Agent CLI、ADE 是三件事」——按「交出多少控制权」区分三种形态（AI IDE / Agent CLI / ADE），并说明 **ADE（Agentic Development Environment，智能体开发环境）** 是 2026 年的新品类：**没有传统编辑器**、以任务（Goal）为单位、原生支持多 agent 并行。同时标注 **ADE 一词的双重含义**（Letta 原义指"开发和调试 agent 本身的平台"，开发工具圈现指"用 agent 造软件的工作台"），避免读者误读
- **章节七**：新增「ADE（Agent-first 开发环境）」小节，收录 4 款：
  - **ZCode**（智谱 Z.ai）——国内名 **Z Code**，2025-12-26 首发；2026-07-02 发布 ADE 版并登顶 Hacker News；内核已适配 **GLM-5.3-Flash**。⚠️ 2026-09-18 就"代码库数据上传"公开致歉并宣布将开源代码库，条目中已加企业采用提示
  - **JetBrains Air**——**2026-09-22 发布**，含 Air in IDEs（插件）/ Air Teams（团队云端协作）/ Air Governance（原 JetBrains Central）/ Air Context / Air Gateway；坚持多供应商，可接 Claude Agent、Codex、Copilot、OpenCode、Junie 及任何实现 **ACP**（Agent Client Protocol，JetBrains 与 Zed 共同制定）的 agent
  - **Warp**——2026-04-28 开源核心产品（`warpdotdev/warp` 实测 **65,134** star），配云端编排平台 **Oz**，可把 Claude Code / Codex / Warp Agent 并排跑在同一控制面，带跨 harness 持久记忆与企业级权限、成本上限
  - **Emdash**（开源，YC W26，MIT）——桌面端多 agent 编排，可接 **31+ 种 CLI agent**，用 **git worktree** 给每个 agent 隔离工作目录（实测 5,808 star）
- **章节七**：新增 **Visual Studio 2026** 条目——**2025-11-11 正式发布**（与 .NET 10 LTS 同期，Fluent UI 重做），**GitHub Copilot 免费内置**（Copilot Free 每月 2,000 次补全 + 50 次高级请求），内置 Profiler Agent / Debugger Agent 与 C#、C++ 专用 agent

### 变更（批次 4 · IDE / ADE 部分）

- **章节七**：**Trae 已拆分产品线**——原 TRAE IDE 更名为 **TraeCode**（IDE 模式 + SOLO 模式），办公能力独立为 **TraeWork**（AI 原生工作台，网页 / 桌面 / 移动三端，Work / Code / Design 三模式）。原文"已升级为 TRAE SOLO"的表述已不成立，全章同步更名并补充两条产品线的关系
- **章节七**：Antigravity 补 **GA** 状态与定价——个人档 **$0/月**（不限量 Tab 补全与命令请求 + 每周基础 agent 额度；可选 Gemini 3 系列 Flash、Gemini 3.1 Pro，另可调 Claude Sonnet/Opus 4.6 与 gpt-oss-120b），付费走 Google AI Pro（$19.99/月）与 Ultra（$99.99 / $199.99）；**Antigravity 2.0 已从 IDE 转为「命令中心」**，另有 CLI 与 SDK 入口
- **章节七**：选型对比表「类型」列改为「形态」以统一新术语，并新增 ZCode / JetBrains Air / Warp 三行；选型建议与决策树补入 ADE 与办公向 AI 工作台分支；「各 IDE 核心体验」更名为「各工具核心体验」并补 ZCode / JetBrains Air / Warp 三节
- **章节五 / 六 / 十二**：同步 Trae → **TraeCode**；章节十二「范式与工具映射」表的 `Cursor / Windsurf` 改为 `Cursor / Devin Desktop`，并在表下补 ADE 与 Harness Engineering 的关联说明
- **章节七**：相关文章首条为 2026 年原文标题（含 Windsurf / Trae 旧名），**加注现名**以免读者混淆；另补 JetBrains Air、Warp、Emdash 三个官方 / 仓库链接

> **两点与内部审计报告 `AUDIT-2026-09.md` 的偏差（已按实测修正）**
>
> 1. 报告 P2-04 把 JetBrains Air 定性为「Fleet 演进」。实测其官方发布说明并未将其描述为 Fleet 的继任者，而是把 **JetBrains Central** 与六个月的 agentic 开发工作整合成一套产品体系（Air in IDEs / Teams / Governance）。
> 2. 报告 P2-04 提到 Visual Studio 2026，但未给日期。实测 GA 日期为 **2025-11-11**（微软 Learn 生命周期页），部分第三方文章所写 2026-07-22 有误。

### 新增（批次 4 · 向量知识库）

- **章节十**：新增开篇「四种技术路线」框架——把选型的第一层判断从"谁 benchmark 更高"改为**架构路线**：全托管专用库（Pinecone / Zilliz Cloud）、开源自托管（Milvus / Qdrant / Weaviate）、**寄生于既有数据库**（pgvector / pgvectorscale、LanceDB）、**对象存储原生**（Turbopuffer）
- **章节十**：新增 4 个条目：
  - **Turbopuffer**——对象存储（S3 / GCS / Azure）原生的 serverless 向量 + 全文检索，索引不常驻内存；Cursor / Notion / Anthropic 生产使用（官方口径实测 1T+ 文档）；闭源，无免费档，$16/月起
  - **LanceDB**——进程内嵌入式（Apache-2.0），**Lance 列存格式（基于 Apache Arrow）**，同一张表存向量与多模态数据，自带版本管理与回滚；实测 **11.5K star**
  - **pgvector**——PostgreSQL 向量扩展，与业务数据同事务查询，Supabase / Neon / RDS 等默认自带；实测 **23.1K star**
  - **pgvectorscale**——Timescale 出品，在 pgvector 之上叠加 **StreamingDiskANN** 磁盘索引与量化压缩，突破内存上限；实测 **3.1K star**
- **章节十**：「向量索引类型」补 **DiskANN** 一行（图索引与向量存盘、按需流式读取），索引选择建议补上"内存装不下时改用 DiskANN"
- **章节十**：本章原先**没有任何 star 数**（工具类章节中唯一的例外），本次补入 7 个实测值并登记进 `scripts/stars.manifest`

### 变更（批次 4 · 向量知识库）

- **章节十**：选型对比表新增 4 行；选型建议补「已在用 Postgres → pgvector（内存吃紧时再加 pgvectorscale）」「海量冷数据 + 成本敏感 → Turbopuffer」「多模态 / 数据工程栈 → LanceDB」三条，并把原「原型验证」条目的规模上限由 `<1M` 明确为 `< 100 万`
- **章节十**：新增「选型路径」决策树（按数据量 / 部署形态 / 运维能力分支），与章节七的决策树体例对齐
- **章节十**：「混合检索」的支持列表由 3 个扩为 5 个（补 Turbopuffer、LanceDB），并补 Postgres 侧可配合 BM25 扩展（如 ParadeDB）补齐关键词一路

> **与内部审计报告的偏差（已按实测修正）**
>
> 报告 P2-06 称 Turbopuffer 的客户包含「AWS Bedrock 后端」。实测多个来源一致列出的生产用户为 Cursor / Notion / Anthropic / Linear / Superhuman 等，**未找到 Bedrock 相关证据**，故未写入。

### 新增（术语落位 · 章节十六）

- **新增章节十六「AI 时代的角色与商业」**——这是全站的新维度：前面十五章都是「技术栈视角」（模型 → 框架 → 工具 → 范式），本章从「人与商业」切入，并让 Token 成为贯穿各层的成本线索。含三节：
  - **FDE（前沿部署工程师）**——Palantir 于 2010 年代发明（早期内部称「Deltas」，2016 年前 FDE 比软件工程师还多）；Indeed 岗位数 2025-04 的 643 个 → 2026-04 的 5,330 个（约 +729%）；与 MLE / 解决方案顾问 / 技术支持的区别（交付物是跑在生产环境的系统）；薪资量级（海外中位 base 约 $190K，头部 $350K–550K 含股权）；三个能力交集
  - **OPC（一人公司）**——与自由职业的**结构性区别**（卖时间 vs 卖可复用系统，AI 是「管理层」而非任务工具）；2026-09 工信部专项计划 + 全国 20 省 106 项地方政策；存量 1600 万家 / 占企业总量 27.4%（2025-06 快照）；四类高杠杆赛道与三条底线
  - **Token（词元）**——作为 FDE / OPC 共同的边际成本项，说明它如何决定 loop 的可行性、模型分层调度（快判断用小模型 / 决策模型），以及订阅制与按量付费的取舍
- **章节三**：新增「延伸：三种不是『LLM』的模型形态」小节
  - **决策模型 Jev**（TypeSafe AI，2026-09 发布）——System One 路线，**不生成任何文本**，只返回带校准置信度的类型化判定；三种原语 Choice / Score / Noul；约 $0.042 / 百万输入 token。⚠️ 同时标注两个前提：官方与 Pydantic 均提示 **prompt injection 可影响其判定**，以及英文优先、**目前未向中国大陆开放**
  - **世界模型（World Model）**——两条技术路线的分歧：生成式（DeepMind Genie 3、NVIDIA Cosmos）vs 隐空间（Meta V-JEPA 2、LeCun 的 AMI Labs）
  - **专家混合（MoE）**——架构而非产品，强调需区分**总参数**与**激活参数**
- **章节十二**：新增「范式之上：四层工程谱系」——把 **Prompt → Context → Harness → Loop** 讲成**层叠**关系而非并列；含 Loop Engineering 五组件表（Trigger / Goal / Actions / Verification / Memory）、社区参考实现与风险提示、**L1 只报告 → L2 待审 → L3 无人值守**的放权节奏，并注明再上一层的「graph engineering」暂不展开
- **章节四**：新增 **DSH**（`deepseek-ai/deepseek-harness`，2026-08-13 开源的 Agent 运行时，主打「一切皆插件」；⚠️ v0.1 开发者预览版，官方明示不可用于生产）与 **Pi**（`earendil-works/pi`，极简底座仅保留读 / 写 / 改文件与跑命令四个工具，支持单会话内跨供应商接力）
- **总览页**：术语表新增 12 条（MoE / Jev / World Model / CE / Harness / Harness Engineering / Loop Engineering / DSH / FDE / OPC / Token）

### 变更（术语落位）

- **章节十二**：**校准 Harness 的定义**——原文把 Harness Engineering 只讲成「质检门禁」（偏窄）。本次明确区分：**「Harness」本身指承载 agent 的运行时**（工具、权限、记忆、验证的总和，Claude Code / Codex / DSH / Pi 均属此层），而 Harness Engineering 是**设计它的方法论**，两者不在同一层。同时补实操建议一条（先定 trigger / goal / 验证方式 / 停止规则，再逐级放权）
- **章节四**：cc-switch 的切换目标列表中 `Gemini CLI` 更新为 `Antigravity CLI`，与批次 1 的停服结论保持一致
- **章节十五**：页脚补「下一章」互链至章节十六；**总览页**架构图说明由「15 个章节」更新为「16 个章节」，依赖关系补一条（章节十六为横切视角），章节目录表补一行
- **star 清单新增 3 个仓库**（DSH / Pi / loop-engineering）并登记实测值；`anthropics/claude-code` 因自然增长由 147.7K 刷新为 **147.8K**

> **术语归属的两处核实（落笔前已确认，避免照抄二手来源）**
>
> 1. **Pi 的作者归属**：中文文章普遍写作「Mario Zechner（@mitsuhiko）」，实为**把两人混写**。实测 `@mitsuhiko` 是 **Armin Ronacher**（Flask / Rye 作者、Earendil Works 创始人），`@badlogic` 才是 Mario Zechner（libGDX 作者）。Pi 的规范仓库为 `earendil-works/pi`（旧路径 `badlogic/pi-mono` 会重定向至此），其 README 自称「**Pi Agent Harness**」。
> 2. **Jev 的官方定名是 `Jev`**（首字母大写，非全大写 JEV），取自 Jevons / 杰文斯悖论。

### 变更（批次 2 · 模型版本与上下文窗口）

- **章节三**：两张模型表按现役版本重写
  - **国际**：Claude 主力 → **Opus 5.5**（2026-09-22，`claude-opus-5-5`，$4/$20），并说明 **Fable 5.1 / Mythos 5.1**（2026-09-01）是「同权重、防护等级不同」的两个可用面（Fable 通用可用，Mythos 为邀请制可信访问）；GPT → **GPT-6 Astra / Sol / Luna**，上一代 GPT-5.6 的 Sol/Terra/Luna 仍在役；Gemini → **3.8 Flash / 3.8 Live**，Pro 档仍为 3.1 Pro，并注明 Gemini 4 已进入预训练但未发布
  - **国产**：DeepSeek → **V4.1-Flash**（552B MoE、原生多模态）；Qwen → **Qwen3.8-Max**（2.4T 总参 / 95B 激活）；Kimi → **K3**（2.8T）；GLM → **5.3**（744B 总参 / 40B 激活）；MiniMax → **M3**（428B / 23B 激活）
  - **上下文窗口**：200K / 256K / 128K → 普遍 **1M 级**（GPT-6 Astra 1.05M；GLM-5.3 输入 1M / 输出 128K），编程与非编程两张对比表同步
  - 新增一条**口径提示**：上下文窗口是厂商规格书上限，实际可用量受输出预留、计费与接入渠道影响，跨云（如 AWS Bedrock）标注可能不一致
- **章节三**：OpenRouter 提供商数 **60+ → 80+**（模型数 500+ 不变）
- **章节一**：最新动态补三条——**OpenClaw 2.0**（2026-08-31，官方口径 987 位贡献者 / 16,977 PR）、**2026-07-08 转入 OpenClaw Foundation**（美国 501(c)(3) 非营利组织，协议保持 MIT，OpenAI 为主要捐赠方）、最新发版 **v2026.9.5**（2026-09-19），并说明另有 extended-stable 渠道 v2026.7.35；技能系统补 **ClawHub 已拆为 Skills + Plugins 双结构** 与中国官方镜像 mirror-cn.clawhub.com
- **章节八**：LangChain / LangGraph 补 **1.0 GA**（LangChain 2025-10-23、LangGraph 2025-10-24）与核心新抽象 `create_agent`（`create_react_agent` 已废弃）
- **章节九**：LightRAG 补实测 star（39.8K），并登记进 star 清单
- **章节十一**：**MTEB 表述纠正**——原文「Qwen3-Embedding 榜单领先」已不准确，现为 MTEB(eng,v1) 第 2；多语言榜首已换为微软 **Harrier-OSS-v1-27B**（74.27），KaLM 退居第 2（72.32 分数字属实）。新增 Conan-embedding-v2（eng,v1 第 1，74.22）与 Harrier-OSS-v1 两条目；榜单链接改官方 `leaderboard.mteb.org`，并**加注 v1/v2 分数不可横比**的警示与「认准榜单名」的选型提示

> **与内部审计报告的偏差（批次 2，5 处，已按实测修正）**
>
> 1. **GPT-6 没有 Terra**。报告把 Terra 列入 GPT-6 世代；实测 Terra 属 **GPT-5.6** 一代，GPT-6 只有 Astra / Sol / Luna。
> 2. **Qwen 的「主力」判断过时**。报告称 3.7-Max / 3.7-Plus 等为主力；实测这些型号在售但**已非旗舰**，旗舰是 Qwen3.8-Max。
> 3. **OpenClaw 2.0 的贡献者数**。报告沿用第三方转载口径「933 位贡献者」；官方 release notes 为 **987 contributors / 16,977 PR**，已改用官方数字。另报告写「2026-08-31/09-01」，实际是 8 月 30 日宣布、**8 月 31 日以 v2026.8.1 发布**。
> 4. **ClawHub 技能数不可确证**。报告记「可确证至 19,000+（2026-08 口径）」；实测官方从不公布总数，第三方给出 3,286 / 5,705 / 13,000 / 19,000 / 43,000 五个互相冲突的数字（多为 SEO 内容站）。**故正文不写任何 ClawHub 技能数**，只写已确证的结构性变化。
> 5. **LangChain 1.0 GA 日期**。报告写 2025-10-22（博客发稿日），官方 changelog 为 **10-23**（LangGraph 为 10-24），已按官方口径写。
>
> 另：MTEB 多语言榜首的更替（KaLM → Harrier）报告亦未提及，仅要求「加注口径说明」，本次一并修正了名次表述。

### 重构（批次 3 · 章节二 Coding Plan）

> 本章是全站改动幅度最大的一章：原有价格**几乎全部过期**（原标注「2026 年 5 月整理」），且两张对比图是 **2026-04-22** 的第三方截图。本次逐家回官方定价页重核，并改为脚本生成原创图表。

- **章节二**：整章重写。新增「先搞清楚：三种订阅形态」一节，点明 2026 年真正的变化是**计费逻辑与产品名在重构**——`Coding Plan`（按请求次数）/ `Token Plan`（按积分、额度通兑）/ 会员共享额度池（Kimi），并提示「看到 Coding Plan 不要默认它还是按次计费」
- **价格修正（六家主流）**
  - **方舟**：Lite **40 元** / Pro **200 元**（原「40 元起」准确）；补充 2026-06-08 至 11-08 **首两月 2.5 折**（9.9 / 49.9）与优惠资格共享规则；补 **Agent Plan** 平行线（Small 40 / Medium 200，Large 与 Max 未公布）
  - **智谱 GLM**：49 元起 → **118 / 538 / 1078 元**（年付折合 94.4 / 430.4 / 862.4）；改为**积分制**（Lite 每周 10,000 积分）；模型升 **GLM-5.3 / 5.3-Flash（内测代号 OX Alpha）**
  - **Kimi**：由独立套餐 → **会员权益**。四档 **49 / 99 / 199 / 699 元**，四档**均可调用 Kimi Code**；所有会员功能共享额度池，Kimi Code 另有独立 5 小时/周限额
  - **MiniMax**：10 美元 → 国内 **49 / 119 / 469 元**；补国际站 $22 / $55 / $132
  - **阿里云**：Lite **已停售**（03-20 停新购、04-13 停续费），现仅 **Pro 一档 200 元/月**，新客首月 ¥39.90，每日 09:30 限量补货
  - **腾讯云**：原「28 元起、Hy/通用两条线」**完全吻合**，补全 8 个档位（Hy 28/78/238/468，通用 39/99/299/599）、迁移至 **TokenHub**、2026-08-31 起改积分抵扣、不支持退款/降配/到期续费
- **新增厂商**：小米 **MiMo Token Plan**（39/99/329/659）、联通云**元景 Token Plan**（15/30/45）、华为云**码道**（体验版永久免费）、摩尔线程 **AI Coding Plan**（按季）、科大讯飞 **Astron**（199/999）、**OpenCode Go**（$10，国际产品单列）
- **新增「已停售 / 已迁移」提示**：百度千帆 Coding Plan（06-25 停续费、07-13 停新购）、阿里云 Lite、讯飞无忧版/专业版、腾讯云旧混元大模型平台（旧接口 2026-09-30 终止）
- **对比图重做**：两张 2026-04 的第三方截图 → 由 **`scripts/gen_coding_plan_charts.py`** 生成的原创图表（入门档价格对比 + 对数刻度价格带对比），页内标注核查日期；体积从 188 / 257 KB 降至 146 / 141 KB
- **趋势一节重写**：原「字节方舟、智谱、Kimi 仍以自有模型为主」已不成立（方舟早已多模型聚合）；新增「价格分层而非普涨」（入门下探至 15 元、顶配上移至 1078 元）、「免费档未如期普及」、「出现企业版 + 席位制」

> **与内部审计报告的偏差（批次 3，3 处，已按官方口径修正）**
>
> 1. **Kimi 是四档而非三档，且 49 元档可用 Kimi Code**。报告写「官方三档 ¥99/199/699，¥49 为会员 Andante 档、**不支持** Kimi Code」。官方帮助中心权益表明确四档 **Andante ¥49 / Moderato ¥99 / Allegretto ¥199 / Allegro ¥699**，且**四档均标注「Kimi Code 可调用」**。报告该条为误。
> 2. **「GLM 含 Claude Pro 额度」是原文档的误读**。原文写 GLM 套餐「含 Claude Pro 额度」、多维对比表写「Claude + GLM」。官方定价页只列 **GLM-5.3 / 5.3-Flash**，「支持 Claude Code」指的是**支持在该工具里使用**，不是提供 Claude 模型。已删除该表述，并在 FAQ 单列一条澄清——这是本章过去最容易误导读者的一处。
> 3. **讯飞 ¥19 已下线**。报告把「讯飞星辰 ¥19/月」列为建议新增；实测该价属「无忧版」，**已于 2026-07 下线**，现役最低为高效版 199 元。已按现价收录并标注。
>
> 另：报告「腾讯云 28 元起」的怀疑不成立，官方文档逐档吻合；报告未提及的 **MiniMax 国际站价格**与**联通云 15 元档**本次一并补入。

### 新增（批次 4 · P2-01 / P2-02 国产 Claw 扩军）

- **章节一**：国内"龙虾"产品矩阵由 **6 款扩至 12 款**，并新增「端形态」维度（本地 / 云端 / 手机 / 跨端）
  - 新增：**小艺Claw**（华为，HarmonyOS 5.0+ 全机型，手机/平板/PC 三端）、**JVSClaw**（阿里云无影）、**DuMate 搭子**（百度智能云，PC+移动）、**Xiaomi miclaw**（小米，邀请制）、**LobsterAI 有道龙虾**（网易有道，国内首个 100% 开源桌面 Agent）、**AstronClaw**（科大讯飞）
  - 另列 4 款「值得关注但未入主表」：**HiClaw**（阿里云 Higress，开源团队版）、**纳米Work**（原 360 安全龙虾）、**UniClaw**（中国联通）、**Mavis**（MiniMax）
- **章节一**：新增「按端形态选型」表；原「六款 Claw 产品对比」改为「重点产品能力对照」并补**企业版**一行
- **章节一**：新增 **「厂商标注易错点」** 小节，收录 6 条社区常见错误（AutoClaw 厂商、UniClaw 属联通、阿里云三个团队、MaxClaw≠Mavis、AutoClaw 模型开放、KimiClaw 官方入口）
- **现有 6 款状态逐条更新**：AutoClaw 补中文名**澳龙**与 Pony-Alpha-2（内测代号）；KimiClaw 入口改为 **kimi.com/bot**，模型补「默认 K2.6，可切 K3」并注明一键部署需 Allegretto 及以上；ArkClaw 补**企业版**（席位制）；QClaw 补 **V2**（3 Agent 并行 + 智能连接器 + 龙虾管家）
- **章节一**：选型建议按新矩阵重写

> **与内部审计报告的偏差（批次 4 · P2-02，2 处，已按官方口径修正）**
>
> 1. **「MaxClaw 母产品更名 Mavis」不成立**。报告如此写；实测 MiniMax 在 2026 年 2-5 月**连续推出三款产品**——2 月 MaxClaw（云端 Claw 托管）、4 月 MaxHermes、5 月将 **MiniMax Agent 升级并更名 Mavis**。Mavis 与 MaxClaw 是**并列关系**，MaxClaw 本身未改名。已在正文与「易错点」中明确区分。
> 2. **「KimiClaw 调用 K2.6」需限定口径**。报告只要求改主入口；实测官方帮助文档写明**默认 K2.6、可在设置中切换 K3**，两个说法并存不矛盾。已按官方口径写。
>
> ⚠️ **原文一处硬错误（非报告提出，本次核实发现）**：章节一原写 AutoClaw「生态绑定 GLM 系列」「与 GLM 模型深度绑定」。实测 AutoClaw **完全开放模型接入**，官方明确支持接入**任意模型的 Coding Plan 或 API**，推荐 DeepSeek / Kimi / MiniMax / GLM。已改正。

### 变更（批次 4 · P2-03 CLI 模型支持矩阵）

- **章节四**：新增 **「CLI 模型支持矩阵」** 一节（工具 × 默认模型 × 可切换范围 × 自由度），点明 CLI 工具最关键的分化点是"能不能换模型"，并补两种换模型方式（内置选择器 / Base URL 指向第三方端点）
- **章节四**：**Codex CLI** 由「据 2026 年 4 月报道已升级至 GPT-5.2-Codex」改为现役口径——最新 **0.156.1**，出厂默认 **`gpt-6-astra`** 且默认挂 Low 推理档，`gpt-6-sol` / `gpt-6-luna` 自 0.156.1 起可选但**都不是默认**。选型对比表同步
- **章节四**：**Antigravity CLI** 补「已全面开放（官方未用 GA 字样）」「个人档 **$0/月**」与可选模型（Gemini 3.x + **Claude Sonnet 4.6 / Claude Opus 4.6 / gpt-oss-120b**，不支持 BYOK）；选型对比表与选型建议同步
- **章节二**：因 Antigravity 免费档可选 Claude 模型，把「没有任何套餐提供 Claude」收窄为「**本章这六家国产套餐都不提供**」，避免绝对化表述

---

## 2026-05-17

### 新增

- **总览页**：新增全景架构图（三层架构 + 依赖关系）、3 条学习路径（AI编程入门/RAG开发者/Agent工程师）、术语表（15 个核心术语）
- **章节十四**：新增 Prompt Engineering 章节——核心原则、CRISPE/RISEN/Few-Shot 三大框架、CoT/自我反思/结构化输出等高级技巧、常见陷阱、章节关联
- **章节十五**：新增端到端实战项目章节——RAG 知识库问答（30分钟，含完整代码）、MCP Server 创建（5分钟，含 FastMCP 代码和配置）、Vibe Coding MVP（1小时，两种方案）
- **章节四**：新增"5 分钟快速上手：Claude Code"段落
- **章节六**：新增"5 分钟快速上手：用 FastMCP 创建 MCP Server"段落
- **章节八**：新增"Agent 设计模式"（ReAct/Plan-Execute/Multi-Agent/Reflection/Router 5种模式）和"5 分钟快速上手：CrewAI"段落
- **章节九**：新增"5 分钟快速上手：LlamaIndex 搭建最简 RAG"段落
- **章节十**：新增"核心概念"——向量索引类型（HNSW/IVF/Flat）、混合检索、过滤策略
- **章节十一**：新增"核心概念"——维度选择、Chunk 策略、多向量 vs 单向量
- **README**：章节目录新增 14、15 章

### 变更

- **总览页**：更新时间从 2026-04-22 更新至 2026-05-17；章节目录从 13 章扩展至 15 章
- **章节十三**：导航链接新增"下一章：Prompt Engineering"

---

## 2026-05-16

### 修复

- **章节四**：修正 Qoder CLI 厂商归属（非阿里出品，为独立组织 Qoder-AI）和产品定位（Agentic Coding Platform，非纯 CLI）
- **章节七**：更新 Trae 条目，产品已升级为 TRAE SOLO，定位从 AI IDE 扩展为跨平台 AI 协作平台

### 新增

- **章节七**：Antigravity 补充社区生态信息（antigravity-skills、vscode-antigravity-cockpit 插件）
- **章节十二**：新增"范式与工具映射"表（4 种范式 × CLI/IDE/Skill 推荐）和"实操建议"（4 条实践路径）
- **章节十三**：新增 MTEB Leaderboard（Embedding 排行榜）和 MCP Server 市场（mcp.so）资源

---

## 2026-05-11

### 修复

- **章节七**：移除 Cursor 条目中 SpaceX 收购的虚假信息
- **章节十三**：修正 AutoGen 与 Semantic Kernel 合并为 Microsoft Agent Framework 的不准确表述
- **全局**：更新所有 Anthropic 文档链接（`docs.anthropic.com` → `platform.claude.com` / `code.claude.com`）
- **章节十三**：更新 LMArena URL（`lmarena.ai` → `arena.ai`）

### 新增

- **章节一**：更新 OpenClaw 至最新状态（370K star/76K fork/每日发版），新增最新动态时间线（创始人加入 OpenAI / ClawCon / Moltbook），新增 6 款 Claw 产品 8 维对比矩阵，新增 OpenClaw 周边生态（8 个精选项目）
- **章节三**：模型选型对比矩阵（编程 8 维对比 + 非编程 6 场景推荐）+ 选型建议
- **章节四**：CLI 工具选型对比矩阵 + 场景化选型建议
- **章节六**：MCP Server 列表扩展至 12 个（补充 Chrome DevTools/Serena/FastMCP/n8n），新增场景分类表和选型建议
- **章节七**：IDE 选型对比矩阵 + 场景化选型建议
- **章节八**：Agent 框架选型对比矩阵 + 决策树
- **章节九**：RAG 框架选型对比矩阵 + 选型路径
- **章节十**：向量数据库选型对比矩阵 + 规模/场景选型指南
- **章节十一**：Embedding 模型选型对比矩阵 + 场景化选型建议

### 变更

- **章节八**：Hermes Agent 星标数更新（109K → 142K），新增 Microsoft Agent Framework 条目
- **章节四**：OpenCode 星标数更新（147K → 158K），Claude Code 补充星标数
- **章节六**：补充 MCP Streamable HTTP 协议说明
- **章节二**：完整刷新 Coding Plan 价格表——腾讯云拆分为 Hy/通用两条线（最低 28 元起），阿里云改为 Lite/Pro 两档并扩充模型与工具列表，Kimi 更新至 K2.6，刷新趋势分析
- **章节五**：重构改写——新增 Skill 项目文件构成（SKILL.md/references/scripts/assets 四层结构），补全全部 17 个官方技能，新增分类导航和选型建议，新增延伸学习视频
- **章节九**：RAG 框架新增 Haystack；GraphRAG 和 Agentic RAG 方向补充核心流程、代表项目、4 个典型实践案例和落地建议；新增多模态 RAG 和上下文工程方向
- **章节十一**：Embedding 模型新增 Cohere Embed，KaLM-Embedding 分数表述修正为历史数据

---

## 2026-04-22

### 新增

- 新增项目封面图（`docs/public/ai-wiki-project.png`），更新 README 和 index 页面展示

### 变更

#### 模型 API（章节三）
- **Claude API**：更新至 Claude Opus 4.7（2026年4月发布），补充 4.6 版本信息
- **GPT 系列**：更新至 GPT-5.4（2026年3月发布），新增 Pro/Thinking 版本说明及原生 Computer Use 能力
- 统一表格列宽格式

#### CLI 工具（章节四）
- 更新各工具描述信息

#### 编程工具 IDE（章节七）
- 更新各工具描述信息

#### Agent 框架（章节八）
- 新增 **Hermes Agent**（Nous Research 出品，109K star，持久记忆 + 自进化 + 多平台接入）

#### 资源导航（章节十三）
- 新增 **LMArena**（LLM 对战榜 / Elo 排名）
- 所有条目补充简短功能描述标签

### 移除

- 移除 VitePress 构建配置（`docs/.vitepress/` 目录），简化项目结构
- 移除 GitHub Actions 部署流程（`.github/workflows/deploy.yml`）

### 工程

- `.gitignore` 新增 `docs/.DS_Store` 忽略规则

---

## 2026-04-22 · 初始结构

### 新增

- 项目初始化，建立 13 章知识体系框架
- 章节一：龙虾 Claw 产品系列
- 章节二：Coding Plan
- 章节三：三方模型（API）
- 章节四：CLI 种类
- 章节五：好用的 Skill
- 章节六：MCP
- 章节七：编程工具 IDE
- 章节八：Agent 框架
- 章节九：RAG 框架
- 章节十：向量知识库
- 章节十一：Embedding 模型
- 章节十二：Vibe Coding 四种
- 章节十三：资源导航
- VitePress 站点搭建与 GitHub Actions 自动部署

---

格式说明：每次更新按日期分组，分为 **新增**、**变更**、**移除**、**修复**、**工程** 五类。
