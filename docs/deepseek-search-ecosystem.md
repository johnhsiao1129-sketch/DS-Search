# DeepSeek × Agent 搜索能力生态盘点

> ⚠️ **本文档是「官方 API 路线」的盘点。项目实际走的是「免费网页版路线」（网页版 DeepSeek + 网页版百度 AI 搜索），那一份见 [`free-web-search-approach.md`](./free-web-search-approach.md)。**
> 官方 API 路线收费（Search/Fetch $0.75/1000 次 + token），故本文档在本项目中作为**对照与备选**保留：一旦预算允许、或需要结构化字段（`rerank_score`/`authority`/`date`）与稳定性时，回到本文档的路径。

> 调研时间：2026-12-13（初稿）｜ 2026-12-14 复核并补全（新增 OpenCode 原生插件层、修正 3 处事实错误）
> 数据来源：GitHub REST API（`/repos/{owner}/{repo}` 与 `/search/repositories` 快照）、各仓库 README 原文（raw.githubusercontent 与 github.com HTML 两种通道）、**shields.io GitHub 徽章接口**（API 限流后的 star / last-commit 兜底通道）、**npm registry**（版本与最后发布时间）、DeepSeek 官方 API 文档、**OpenCode 官方文档**、OpenClaw 官方文档、ClawHub 公共 API、skills.sh 公共 API
> 口径说明：star 数为调研时刻的**真实返回值**，非估算；`最近更新` 优先取 GitHub API `pushed_at`，部分仓库因 API 限流改用 shields.io `last-commit` 徽章或 Search API 快照（徽章只给「月/周」粒度，已在表中写成对应月份），两者口径略有差异。抓取失败的一律写「未取到」。

---

## 0. 结论先行：两条官方路线，计费口径完全不同

这是本次调研最重要的发现，**决定了选型方向**：

| 路线 | 接入方式 | 计费（2026-11-18 12:00 北京时间起） | 限速（账号级，与 API Key 无关） |
|---|---|---|---|
| **A. 服务端联网工具**（模型自己搜索） | 在 `tools` 里声明 `deepseek_web_search` / `deepseek_read_url`，模型自主决定是否搜索 | **搜索请求本身不计费**，只计模型 token | 走模型并发限制：flash 2500 / v4-pro 500 |
| **B. 独立 Search / Fetch API**（agent 主动调工具） | `POST https://api.deepseek.com/v1/tools/search`<br>`POST https://api.deepseek.com/v1/tools/fetch` | **$0.75 / 1000 次成功请求**（Search 与 Fetch 同价）。仅当 HTTP 200 且有结果才计费；失败、空结果、超时**不计费**；`count` 不影响单价 | Search **100 QPS**、Fetch **25 QPS**（互相独立、不共享额度）；Fetch 另有 per-domain QPS 限制，超限 429 |

官方原文（[Search & Fetch 文档 Billing 段](https://api-docs.deepseek.com/guides/search/)）：
> "Searches performed by the model through server-side tools are not billed (text search, image search and page fetch). Only model token usage is billed. Server-side tools include the web tools, the web_search tool in the Responses API, Web Search in Claude Code, and search in DeepSeek Harness when Web search provider is set to DeepSeek server-side search or Auto (the default)."

> "A standalone request is billable only when it returns HTTP 200 and produces a result (Search must return a non-empty results array, and Fetch must return page content). Failed requests, empty search results, and timeouts are not billed."

其他官方事实：
- 服务端工具可用模型：`deepseek-flash`（V4.1-Flash-1017）与 `deepseek-v4-pro`；`tool_choice` 不能指定这两个工具，否则 400。
- `tool_choice: none` 关闭全部工具（含阅读链接）。联网工具可用于 Messages / Responses / Chat Completions 三种协议。
- Search API 支持检索语法：`site:` `-site:` `-` `-"..."` `"..."` `lang:` `after:` `before:`；返回 `rerank_score`（**0–3**，≥1.5 视为高质量）、`authority`（**0–4，-1 表示未知**，≥3 为高权威）、`summary`（600–800 字）、`date`、`site_name`、`content`。
- Fetch API 只接受单个 `url`（≤8192 字符、http/https、不得含用户名密码），返回 `title` + Markdown 全文 `content`；403 = 被安全策略拒绝，404 = 目标站不可达/无可提取 Markdown。
- **计费口径修正**：官方定价页的**峰谷差价只作用于模型 token**（峰段 01:00–04:00 与 06:00–10:00 UTC，周一至周五，休市价减半），**Search / Fetch API 是固定 $0.75 / 1000 次成功请求，不分峰谷**。所以「按峰谷调度搜索成本」对直调 Search API 无意义，只对「服务端搜索 + 总结」那条路有意义。
- Fetch API：仅 HTTP(S)、URL ≤ 8192 字符、返回 `{title, content(Markdown)}`。
- 官方 agent 接入文档已覆盖：**DeepSeek Harness / Claude Code / Codex / OpenCode / OpenClaw / Hermes / Reasonix / WorkBuddy·CodeBuddy / Qoder**。
- 搜索/抓取**目前不支持图片搜索**（图片搜索仅服务端工具可用）。

---

## 1. 官方直连方案（零代码）

| 方案 | 类型 | 依托 API | 安装方式 | 备注 |
|---|---|---|---|---|
| DeepSeek 联网工具（web tools） | 服务端工具 | `deepseek_web_search` / `deepseek_read_url` | 在请求 `tools` 里声明，**客户端不执行任何工具** | 非思考模式=普通联网搜索；思考模式=多步自主检索求证。搜索不计费 |
| DeepSeek Search API | 独立 REST | `POST /v1/tools/search` | 直接 curl / SDK 调 | agent 主动搜索，$0.75/1k |
| DeepSeek Fetch API | 独立 REST | `POST /v1/tools/fetch` | 直接 curl / SDK 调 | 页面转 Markdown，$0.75/1k |
| [接入 OpenCode](https://api-docs.deepseek.com/quick_start/agent_integrations/opencode/) | 官方文档 | — | `opencode` → `/connect` → `deepseek` → 填 Key → 选 DeepSeek-V4-Flash | 建议 OpenCode ≥ v1.18.30 |
| [接入 Claude Code](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code/) | 官方文档 | Anthropic 兼容端点 `https://api.deepseek.com/anthropic` | 设 `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL=deepseek-flash[1m]` 等 7 个环境变量 | 官方明确：Claude Code 的 Web Search **搜索请求不计费**，只额外产生总结用的模型 token |
| [接入 OpenClaw](https://api-docs.deepseek.com/quick_start/agent_integrations/openclaw/) | 官方文档 | — | `openclaw onboard --install-daemon` → 选 DeepSeek provider | — |

**代价**：0 依赖、0 配置、最快拿到能力。**唯一门槛是必须有一个 DeepSeek API Key**（聊天会员 ≠ API 额度）。

---

## 2. 第三方包装层 — MCP 类（包装官方 Search/Fetch API）

| 项目 | 类型 | 依托的 API | 安装方式 | stars | 最近更新 | 适用 harness | 优缺点 |
|---|---|---|---|---|---|---|---|
| [LseKit/DeepSeekSearch](https://github.com/LseKit/DeepSeekSearch) | MCP（Go 单二进制） | Search + Fetch API | 下载 release 二进制 | 0 | 2026-12-07 | 任意 MCP 客户端 | ✅ 5 工具、分档 `detail`、大文档按标题分节返回目录、SQLite 缓存 + 跨进程 singleflight、stdio/HTTP 双传输、`ds_health` 免计费自检。❌ 0 star 无社区验证 |
| [dotSlashLu/deepseek-search-mcp](https://github.com/dotSlashLu/deepseek-search-mcp) | MCP（Go） | Search + Fetch API | `go install` 或下 release | 0 | 2026-10-20 | 任意 MCP 客户端 | ✅ 单文件无运行时依赖、stdio/HTTP、flag 优先传 Key、README 附「让 Agent 帮你装」提示词。❌ 模块路径大小写敏感（必须 `dotSlashLu`）；要 Go ≥ 1.25 |
| [Lphal/deepseek-tool-search](https://github.com/Lphal/deepseek-tool-search) | MCP（TS） | Search + Fetch API（可选 Messages 兼容模式） | `npx -y @lphal/deepseek-tool-search` | 1 | 2026-11-10 | 任意 MCP 客户端 / Codex CLI | ✅ 对齐 DeepSeek Harness 的 web 工具拆分、本地 5 QPS 限速、429 退避、网页内容标记为不可信数据防提示注入。❌ 需 Node ≥ 20.19 |
| [StarkL/deepseek-search-mcp](https://github.com/StarkL/deepseek-search-mcp) | MCP（TS） | Search + Fetch API | `npx -y github:StarkL/deepseek-search-mcp` | 2 | 2026-12-06 | Claude Desktop / Cursor / Cline / Windsurf | ✅ 支持 `summary` 模式长摘要省上下文、带 `rerank_score`、有 `claude mcp add` 一行命令。❌ 无 release 固定版本 |
| [habitssss/deepseek-web-mcp](https://github.com/habitssss/deepseek-web-mcp) | MCP（JS） | Search + Fetch API | `npx -y deepseek-web-mcp@0.1.0` | 4 | 2026-10-18 | 任意 stdio MCP 客户端 | ✅ 官方 spec 直连、不调 chat model、README 明确「社区项目非官方」。❌ 仅 0.1.0 早期版本 |
| [esticklack/seekfetch](https://github.com/esticklack/seekfetch) | MCP + CLI + TS 库 | Search + Fetch API | `npx -y seekfetch mcp` | 2 | 2026-10-18 | 任意 MCP 客户端 | ✅ 一包三用；`research` 一次请求直接带正文、按相关性过滤、长文分页；`claude mcp add` 一行接入。❌ npm 包名与仓库名不同，易踩坑 |
| [eggylan/deepseek-search-mcp](https://github.com/eggylan/deepseek-search-mcp) | MCP（Python FastMCP4） | Search + Fetch API | `pip install -e .` / `uv pip install -e .` | 11 | 2026-10-17 | Claude Desktop / Cursor / VS Code / Cline | ✅ Key **逐请求传入**、服务器不存不落盘不写日志；stdio/HTTP/SSE 三传输；工具名可自定义避免撞名。❌ 需自建 Python 环境 |
| [weigu77/deepseek-scout-mcp](https://github.com/weigu77/deepseek-scout-mcp) | MCP（Python） | Search + Fetch API | `uvx deepseek-scout-mcp@latest` | 10 | 2026-10-27 | Claude Desktop / Cursor / 魔搭等 | ✅ `uvx` 免安装直跑、已上 PyPI、stdio 不占端口、零中间状态。❌ 只能 uvx 拉取 |
| [kyaulabs/deepseek-websearch-mcp](https://github.com/kyaulabs/deepseek-websearch-mcp) | MCP（TS） | ⚠️ **不是 Search API**，走 Anthropic 兼容端点的服务端 `web_search_20250305` | `npx @kyaulabs/deepseek-websearch` | 0 | 2026-07-22 | **OpenCode 原生** | ✅ 专为 OpenCode 写、免 SerpAPI/Tavily/Brave Key、一次调用完成搜索+摘要。❌ 走模型服务端工具 → **吃 token**；最后更新停在 2026-07，已 5 个月未动 |
| [zouyuanqing/deepseek-search-mcp](https://github.com/zouyuanqing/deepseek-search-mcp) | MCP（Python 零依赖） | DeepSeek Responses API（服务端 web_search）+ **小米 MiMo** 双后端 | `python deepseek_web_search_mcp.py` | 1 | 2026-08-13 | Claude Desktop / Codex / Cherry Studio / Hermes | ✅ 唯一支持**双引擎自动降级**（`BACKEND=auto`）；`web_search_deep` 做子查询拆解+交叉核验；支持 `location` 本地化检索。❌ 深搜耗时 3–10 分钟；Responses API 目前只支持 `deepseek-v4-flash` |
| [Ming-QWQ520/deepseek-web-search](https://github.com/Ming-QWQ520/deepseek-web-search) | MCP 插件 + Skill | Search + Fetch API | ZCode 插件市场加仓库地址；或 `npx -y github:Ming-QWQ520/deepseek-web-search#v0.1.0` | 1 | 2026-10-18 | ZCode 为主，兼容 Claude Code / Cursor / Cline / Roo Code / DSH | ✅ 零依赖（仅 Node 标准库）、带参数校验+指数退避+正文截断、内置 skill 约束检索流程与引用格式。❌ 主战场是 ZCode，OpenCode 用户非第一受众 |

> 注：`LseKit/DeepSeekSearch` 与 `dotSlashLu/deepseek-search-mcp` 是**唯一带维护动作到 2026-11/12 月**的两个 MCP 项目，其余集中在 2026-10 一波。

---

## 3. OpenCode V2 原生插件层（与本项目场景最相关）

**初稿遗漏了这一整类，但它才是本项目最该先看的。** OpenCode 的 `websearch` 是**插件可注册的 provider**（配置键是顶层的 `websearch.provider`，不是 `tools.web.search.provider`——后者是 OpenClaw 的键），所以「把内置搜索换成 DeepSeek」不需要另起 MCP 进程、不需要换工具名、不需要改权限模型。

| 项目 | 类型 | 依托的 API | 安装方式 | stars | 最近更新 | 适用 harness | 优缺点 |
|---|---|---|---|---|---|---|---|
| [QThinkerJR/opencode-deepseek-search](https://github.com/QThinkerJR/opencode-deepseek-search) | OpenCode V2 原生插件 | Search + Fetch API | `opencode.jsonc` 加 `"plugins": ["@qthinker/opencode-deepseek-search"]` | 0 | 2026-12-08 | OpenCode（V2 插件 API） | ✅ **直接接管内置 `websearch` 工具**路由到 DeepSeek，工具名/输入/输出形状不变、权限检查不变（因此模型无感）；另注册 `deepseek_fetch`（Markdown 抓取）、`deepseek_usage`（本地用量台账 + 估算成本）、`deepseek_mode`（运行时切回原生）；TUI 与桌面侧边栏显示今日/本月/累计用量、¥ 估算与**账户实时余额**（`GET /user/balance`）；`mode: "native"` 一键回退；自己实现了 websearch 工具 patch（README 说明：2.2.5 起插件的 `websearch.default.set()` 会被后注册的内置 config 插件覆盖，故改为直接 patch 工具）。npm `@qthinker/opencode-deepseek-search` v0.6.0 / 8 个版本。❌ 0 star 无社区验证；要求 **opencode ≥ 2.4.5 + Node ≥ 22.18** |
| [gwokhou/deepseek-web-retrieval](https://github.com/gwokhou/deepseek-web-retrieval) | 一包四宿主（OpenCode 原生插件 + Pi 扩展 + stdio MCP） | Search + Fetch API | `npx deepseek-web-retrieval init --host opencode --scope project --search forced --fetch preferred` | 1 | 2026-10-24 | OpenCode / Pi / Codex / Claude Code | ✅ **同一个检索内核适配 4 个宿主**，是现成的「跨 harness 统一层」实现；search 与 fetch **各自独立**设路由档位（optional / preferred / forced / off）；`init` 先打印完整方案、`--apply` 才写盘，`uninstall` 按快照还原；Key 只以 `{env:DEEPSEEK_API_KEY}` 形式引用，**不进配置文件**；显式拒绝 localhost/私网 URL，**不静默切换到别的 provider**（fail loudly）。npm `deepseek-web-retrieval` v0.10.0。❌ 仅 1 star；要求 Node ≥ 20 |
| [Ryker0716/opencode-deepseek-search](https://github.com/Ryker0716/opencode-deepseek-search) | OpenCode V2 插件（单文件 TS，零依赖） | Search + Fetch API | 放到 `~/.config/opencode/plugins/deepseek-search`，再在 `opencode.json` 写 `"plugins": ["<path>"]` | 0 | 2026-11 | OpenCode（V2） | ✅ `/dssearch <问题>` 命令 + `dssearch` / `dsfetch` 两个原生工具；**Key 三优先级**（插件 options → 环境变量 → OpenCode 已连接的 DeepSeek credential，免重复配 Key）；以 `websearch` / `webfetch` 权限动作注册，权限策略无缝复用；中文文案；`count` 默认 8、`ori_question` 帮官方理解意图；自动还原 DeepSeek Fetch 的 ASCII 转义。❌ 0 star；无许可证声明；不复用内置 `websearch`，是新增独立工具 |
| [volcanicll/magpie-deepseek-web-auth](https://github.com/volcanicll/magpie-deepseek-web-auth) | OpenCode / Magpie 供应商插件 | ⚠️ **不走 API**，走 chat.deepseek.com 网页账号（浏览器登录 + 工作量证明） | `opencode.json` 配 provider | 5 | 2026-10 | OpenCode / Magpie | ✅ 无需 API Key 也能用 DeepSeek 联网搜索，附附件上传与工具调用。❌ 非官方、依赖网页登录，工作量证明机制脆弱，合规与稳定性存疑；**不建议用于正式场景** |

> **本机兼容性实测口径**：本机 `opencode v2.5.1` + `node v24.13.0`，满足 QThinkerJR 插件的 ≥2.4.5 / ≥22.18 要求；Ryker0716、gwokhou 两个插件的版本要求未在 README 中明示，装前需自查。

---

## 4. 第三方包装层 — Skill / CLI 类（不改代码，只约束 agent 行为）

| 项目 | 类型 | 依托的 API | 安装方式 | stars | 最近更新 | 适用 harness | 优缺点 |
|---|---|---|---|---|---|---|---|
| [ry0narushima/bettersearch](https://github.com/ry0narushima/bettersearch) | Skill（Deep research） | Search + Fetch API（直调） | `curl … \| bash` → `python3 ~/.claude/skills/bettersearch/scripts/dsr.py setup` | **41** | 2026-10-18 | Claude Code / Codex / Cursor / Gemini CLI / OpenCode / Hermes | ✅ **生态里最成熟的纯 skill**：自动生成多查询并行研究、事实核查、输出干净 HTML 报告；install.sh 自动找所有 agent 的 skills 目录；Key 存 `~/.config/deepseek-research/`(600)。❌ 一次搜索成本 $0.75 × N 查询，研究类任务成本累积快；install.sh 是 curl-pipe-bash |
| [joeseesun/qiaomu-ds-search](https://github.com/joeseesun/qiaomu-ds-search) | Skill + CLI | Search + Fetch API | `npx skills add joeseesun/qiaomu-ds-search` | 7 | 2026-10-18 | 支持 `SKILL.md` 的通用 agent | ✅ `setup` 子命令引导开官方 Key 页且**隐藏读取密钥**；明确「不调 chat model 不引入 Flash/Pro 模型费」；有 `missing_api_key` 错误码引导；有 CI 测试。❌ 需 Python 3.10+ |
| [8DE4732A/deepseek-search](https://github.com/8DE4732A/deepseek-search) | Claude Code 插件 + CLI | Anthropic 兼容端点 Web Search | `uv tool install deepseek-search`（已上 PyPI） | 0 | 2026-06-20 | Claude Code | ✅ 标准插件市场结构（`.claude-plugin/` + `skills/` + `SKILL.md`）；配置全在 `~/.deepseek`，`config set api_key` 自动 chmod 600。❌ **走 Anthropic 兼容端点即服务端工具 → 吃 token**；最后更新 2026-06，最陈旧 |
| [namelessgod2008/deepseek-search-fetch](https://github.com/namelessgod2008/deepseek-search-fetch) | 纯 Skill（多语言脚本） | Search + Fetch API | 复制目录到目标 agent 的 skills 路径 | 1 | 2026-10-28 | Codex / Claude Code / OpenCode | ✅ 同一 SKILL.md 配 py/js/sh 三套客户端，跨平台零依赖；中英双语 SKILL.md；自己不出答案只返回结构化来源。❌ 需手工复制目录 |
| [neohope/web-search-deepseek](https://github.com/neohope/web-search-deepseek) | 纯 Skill | Search + Fetch API | 复制到 harness 的 skills 根目录 | 0 | 2026-10-19 | DSH / OpenClaw / Hermes / Claude Code / Codex | ✅ 逐 harness 给出 baseDir 与 Key 读取方式；DSH 读 `.agents/skills/`、`.dsh/skills/`；OpenClaw 用 `{baseDir}` 变量。❌ 文档最杂 |
| [Deng-Xian-Sheng/DeepSeekSearchApiSkill](https://github.com/Deng-Xian-Sheng/DeepSeekSearchApiSkill) | 纯 Skill | Search + Fetch API | `git clone … ~/.config/opencode/skills/deepseek-search` | 2 | 2026-10-17 | **OpenCode** / Claude Code / Codex | ✅ **唯一明确点名 OpenCode 路径**（`~/.config/opencode/skills/`）；自动读各 agent 已配好的 DeepSeek Key（opencode `auth.json` / claude `settings.json` / codex `config.toml`），免重复配 Key。❌ 需 `--agent` 指定来源 |
| [journe/deepseek-search-skill](https://github.com/journe/deepseek-search-skill) | 纯 Skill | Search + Fetch API | `git clone … ~/.codex/skills/deepseek-search` | 0 | 2026-11-10 | Codex / Claude Code / OpenCode | ✅ **4 级 Key 自动发现**（env → codex config → 本地 CLI 代理 → claude settings），且只读 `base-url` 指向 `*.deepseek.com` 的条目，不会把别家 Key 发给 DeepSeek；`doctor` 子命令自检。❌ 依赖具体本机路径约定 |
| [libsilverwolf/deepseek-web-search-skill](https://github.com/libsilverwolf/deepseek-web-search-skill) | 纯 Skill | Anthropic 兼容端点服务端 web_search | `npx skills add https://github.com/libsilverwolf/deepseek-web-search-skill` | 1 | 2026-08-13 | Claude Code（主） | ✅ 定位为内置 `WebSearch` 的替代品，官方工具不可用/被限流时的兜底；返回带引用的编号来源 + 合成答案。❌ 需手动 disable 内置 WebSearch（改 Claude 配置）；吃 token |
| [Nobody-ly/deepseek-search-skill](https://github.com/Nobody-ly/deepseek-search-skill) | Skill + MCP 双入口 | Search/Fetch API **和** Chat Completions Web Tools | 复制目录 / MCP 配置 | 0 | 2026-11-18 | 支持 SKILL.md 的 agent | ✅ 一个仓库同时提供 `deepseek-search`（直调）与 `deepseek-web`（走模型 Web Tools）两个 skill / 两个 MCP 入口，两种计费路线可对照。❌ 0 star |
| [taffy123d/skill-Deepseek-search](https://github.com/taffy123d/skill-Deepseek-search) | 纯 Skill | Search + Fetch API + 深度思考搜索 | 复制 skill 目录 | 1 | 2026-11-21 | Claude / pi | ✅ 唯一把**峰谷时段感知**做进工具的项目，配 `deepseek_peak.py` 跨平台判断当前是否谷段；内置「先摘要→按需精读→证据不足再升级」检索流程。⚠️ **口径提醒**：峰谷差价只作用于**模型 token**，Search/Fetch API 本身固定 $0.75/1k 不分峰谷，故该功能只对「服务端搜索 + 总结」那条路有效。❌ 脚本多、结构复杂 |
| [adfoke/deepseek-search](https://github.com/adfoke/deepseek-search) | CLI + Skill | Search + Fetch API | `alma skill install adfoke/deepseek-search` | 0 | 2026-10-18 | Alma 为主 | ✅ 单文件 Python 标准库、输出干净、退出码稳定、无 SDK 无浏览器。❌ Alma 生态小众 |
| [CreateSun/deepseek-web-search](https://github.com/CreateSun/deepseek-web-search) | Skill + Cloudflare Worker | Search + Fetch API | 复制 skill 目录 / `wrangler` 部署 Worker | 0 | 2026-10-18 | 通用 SKILL.md agent | ✅ **唯一提供自托管中转**：Worker 加访问 token、KV 缓存、批量抽取、Tavily 形状 API、MCP 端点，多人共用一个 Key 不外泄。❌ 需 Cloudflare 账号与部署；仓库自附 `docs/feasibility.md` 承认「是工具不是产品」 |
| [cj-hy/DeepSeek_search_skill](https://github.com/cj-hy/DeepSeek_search_skill) | CLI + Skill | **服务端 `web_search` 工具**（非 Search API） | `python scripts/dssearch.py "query" -n 5` | 0 | 2026-11-19 | 通用 | ✅ 直接解析 `web_search_tool_result` 内容块，**模型不总结不改写**；明确对比「走 Search API 要钱、走模型服务端工具免费」。❌ 搜索请求免费但**总结用的模型 token 照样计费**；已明确「促销政策，随时可变」 |
| [georgernstgraf/opencode-helpers](https://github.com/georgernstgraf/opencode-helpers) | 纯 Skill（provider 链设计） | Search API 优先 → 自建 SearXNG 兜底 | 把 `skills/deepseek-search` 软链进项目 | 1 | 2026-12（近期仍在更新） | **OpenCode** 为主 | ✅ **唯一把「多 provider 降级链」做进 skill 的**：DeepSeek Search API（有 Key 时）→ 自建 SearXNG 元搜索（Brave / Wikipedia / GitHub / HN / arXiv）→ 无 Key 主机也能用；frontmatter 带 `metadata: { "opencode/autoinvoke": true }`，**可被 OpenCode 自动触发**。❌ 仓库是德语教学场景的集合，非通用产品；描述与实际行为耦合本地路径约定 |
| [jpcaparas/skills](https://github.com/jpcaparas/skills) | 纯 Skill | Search + Fetch API | `npx skills add jpcaparas/skills` | 58（整仓库） | 2026-12（近期） | 支持 SKILL.md 的 agent | ✅ 仓库自带「技能发现与校验」统一体系，每枚 skill 自带边界说明。❌ 是多领域通用 skill 合集，deepseek-search 只是其中一枚，**搜索能力非其专长** |
| [redfox-data/redfox-community](https://github.com/redfox-data/redfox-community) | 纯 Skill | — | `npx skills add redfox-data/redfox-community` | 476（整仓库） | 2026-11 | Cursor / Claude Code / openclaw / workbuddy / qoder | ⚠️ skills.sh 上有 `deepseek-websearch` 记录、累计 **105 次安装**，但该仓库 `main` 分支的 `skills/` 目录下**已无 `deepseek-websearch` 目录**（raw 抓取 404），疑为**已下架**。不作为可选方案 |

---

## 5. DeepSeek 自家生态（插件 / 扩展 / 目录站）

| 项目 | 类型 | 说明 | stars / 下载 | 最近更新 |
|---|---|---|---|---|
| [@openclaw/deepseek-provider](https://www.npmjs.com/package/@openclaw/deepseek-provider) | OpenClaw 官方 provider 插件 | 官方插件，`tools.web.search.provider: "deepseek"` 走 `/v1/tools/search`；不发搜索结果缓存也不自动重试；配 `provider: "deepseek"` 可阻止自动回退到别的搜索服务。npm latest `2026.12.10`，发布于 2026-12-12，累计 **114 个版本**，仓库 `openclaw/openclaw` | — | 2026-12-12 |
| [ClawHub `mingzeng21/deepseek-web-search`](https://clawhub.ai/mingzeng21/deepseek-web-search) | ClawHub skill | DeepSeek 官方最新联网搜索工具，服务端内置 | 955 次下载 | — |
| [ClawHub `jhc888007/deepseek-api-search`](https://clawhub.ai/jhc888007/deepseek-api-search) | ClawHub skill | 通过 Search/Fetch API 联网搜索 + 抓取 Markdown | 405 次下载 | — |
| [zhu1090093659/deepseek-pp](https://github.com/zhu1090093659/deepseek-pp) | 浏览器扩展（DeepSeek++） | 把 DeepSeek 网页版变成 agent 工作台：MCP 工具管理、记忆、Skill、联网搜索、网页读取、浏览器控制、自动化 | **1828**（生态最高） | 2026-08-13 ⚠️ **已 archived** |
| [TaimWay/deepseek-pp-more](https://github.com/TaimWay/deepseek-pp-more) / [XiDee233/deepseekpro](https://github.com/XiDee233/deepseekpro) | deepseek-pp 分叉 | 同类扩展维护分支 | 5 / 2 | 2026-08-26 / 2026-09-21 |
| [akash-digitavision/dsh-agent-reach](https://github.com/akash-digitavision/dsh-agent-reach) | DeepSeek Harness bundle | 「Agent Reach」CLI 能力层 + skill（非 MCP），覆盖 web/YouTube/GitHub/X/Reddit/RSS/Exa/B站/小红书 | 2 | 2026-10-08 |
| [lejvn/dsh-codex-harness](https://github.com/lejvn/dsh-codex-harness) | DSH 预设 | Codex 风格 coding agent 预设，含 web search | 2 | 2026-10-06 |
| [deepseek.club/skills](https://deepseek.club/skills) | skill 目录站 | 深求社区（第三方），`/skills/find-skills` 为发现入口 | 未取到（页面为前端渲染，静态抓取仅拿到站点标题，无 deepseek skill 明细） | — |

---

## 6. 异构搜索引擎方案（DeepSeek Harness 插件为主 + 通用 MCP/CLI）

这一支是「换个搜索引擎」的答案，但**生态重心明显偏 DeepSeek Harness（dsh）**，而非 OpenCode/Claude Code。

| 项目 | 类型 | 后端 | stars | 最近更新 | 特点 / 代价 |
|---|---|---|---|---|---|
| [liustack/modsearch](https://github.com/liustack/modsearch) | DSH 插件（+ 同作者 ModLens 视觉插件 5.2k★） | Firecrawl keyless（默认，每月 1000 免费额度）/ Keenable / You.com / Antigravity CLI / Tavily / Exa / Grok(X) / local，自动 failover | **1.1k**（生态最高） | 2026-11-25 | ✅ **完全不需要 API Key、不需要注册、不需要信用卡**；npm `@liustack/modsearch` v5.10.17 / 59 个版本；官方 DSH 插件市场一条命令装：`npx -y @deepseek-ai/dsh plugin --profile web add @liustack/modsearch@5.10.17`；输出结构化 JSON（search / fetch / citations）。❌ **不是 DeepSeek 搜索**，是免费异构引擎；主要面向 DSH，OpenCode 侧需自行适配 |
| [Lain-in-coding/dsh-grok-search](https://github.com/Lain-in-coding/dsh-grok-search) | DSH 插件（Rust 原生内核 `grok-search-rs`） | Grok 主搜索 + Tavily / Exa / TinyFish / Firecrawl 补充来源 | **150** | 2026-11 | ✅ **接管 DSH 原生搜索链路**，免去未配 Key 的 401 报错；明确「不消耗官方搜索次数，也不烧模型 Token」；连续查询复用受管 MCP 会话、空闲自动退出；可视化配置拖拽排序、逐 Key 连通性测试、零消耗回放、实时额度；故障顺次回退且**绝不偷切官方付费搜索**。❌ 仅 DSH；闭源二进制分发 |
| [Mr-remon219/search-boost](https://github.com/Mr-remon219/search-boost) | MCP + Pi + DSH 三形态（一套核心 `lib/`） | 多引擎融合搜索 + fetch + X 搜索 | 63 | 2026-11 | ✅ **形态最全的跨 harness 通用件**；原 `pi-search-boost` / `dsh-search-boost` 已合并为同一代码库；支持可信代理白名单、Yahoo 已下线等行为变更在 README 逐条记录。❌ npm registry latest 仍停在 0.2.4，0.3.x 仍在 beta，**README 与 registry 版本不一致**易踩坑 |
| [bxff/pi-deepseek-search](https://github.com/bxff/pi-deepseek-search) | Pi 扩展 | Search + Fetch API（可切服务端） | 42 | 2026-10 | ✅ **同一套能力给出两条计费路线**：`DEEPSEEK_SEARCH_BACKEND=server` 切服务端（免费但吃 token，模型默认 `deepseek-flash`，单次最多 5 次原生搜索），默认 standalone（$0.75/1k）；工具栏直接显示估算成本。❌ 依赖 Pi；其 README 写的「服务端免费期截止 2026-11-01」与官方现口径（2026-11-18 起）**已不一致**，以官方为准 |
| [MochiNek0/dsh-web-search-free](https://github.com/MochiNek0/dsh-web-search-free) | DSH 插件 | Tavily / Exa / Brave / 百度 / SearXNG，自动 fallback，同引擎多 Key 轮换 | **74** | 2026-11-30 | ✅ 直接打各引擎检索端点**不烧模型 token**；带配置卡片（排序/测试/用量）；装上即接管、卸载即回落。❌ 仅 DSH |
| [A3Boy/dsh-web-tools](https://github.com/A3Boy/dsh-web-tools) | DSH 插件 **+ 独立 MCP server** | 多 provider 自动故障转移 + 自定义 JSON 搜索 API + `web_read` + 小红书/X 本地会话 | **49** | 2026-11-25 | ✅ **同时提供 MCP server，因此能跨 harness 用**；8 家适配。❌ 小红书/批量查询有封号风险（作者自己警示） |
| [hkwuks/digdig](https://github.com/hkwuks/digdig) | CLI | SearXNG / Ollama / DeepSeek / Exa / Tavily / Firecrawl / Jina / Parallel，30+ 引擎 | 32 | 2026-12-13 | ✅ 纯 CLI，任何 harness 用 shell 调都行；SearXNG 默认可自建。❌ 需自建 SearXNG 才最划算 |
| [drscrewdriver/dsh-union-search](https://github.com/drscrewdriver/dsh-union-search) | DSH 插件 | 免费引擎 + Perplexity / DeepSeek / Kimi / 智谱 / 博查 / 秘塔 / 豆包 / You.com / OpenAI / Gemini / Claude / Grok | 25 | 2026-12-13 | ✅ **不配任何 Key 开箱即用**；明确针对「用 opencode-go 网关时内置搜索必然失败」的问题。❌ 仅 DSH |
| [JerryLiu369/agent-web-search](https://github.com/JerryLiu369/agent-web-search) | CLI + MCP + Python 库 + 原生插件 | 18 个后端统一 `web_search` 契约，keyless 默认（ddgs / exa / parallel） | 19 | 2026-12-12 | ✅ 形态最全，**跨 harness 通用**；已上 PyPI (`agent-web-search-mcp`)；零厂商锁定。❌ 后端多=行为复杂 |
| [240xu/dsh-websearch](https://github.com/240xu/dsh-websearch) | DSH 插件 | 16 后端并发 fan-out + 去重 + 可选 rerank | 12 | 2026-12-13 | ✅ search/fetch 两个 seam 独立注册，单后端挂了不影响。❌ 仅 DSH |
| [gxpppp/dsh-search-mcp](https://github.com/gxpppp/dsh-search-mcp) | DSH 插件 | Tavily / Brave / Exa / Perplexity / DuckDuckGo / 自定义 MCP | 10 | 2026-08-30 | ✅ 只替换底层 provider，模型侧仍用原生 `web_search`；Key 走 DSH credentials domain。❌ 仅 DSH |
| [X-C1811/dsh-web-search-plugin](https://github.com/X-C1811/dsh-web-search-plugin) | DSH 插件 | 10 个 search provider + 独立 fetch provider | 5 | 2026-11-25 | ✅ 直接引擎绕开额外模型调用、省 token。❌ 仅 DSH |
| [solplum/web-search-mcp](https://github.com/solplum/web-search-mcp) | MCP（Python） | DuckDuckGo（免费）/ Brave / Google / Bing，自动选最优 | 1 | 2026-10-15 | ✅ 定位正是「CC + DeepSeek 用户没有内置搜索」的补位；pip 装。❌ 仅 1 star，后端质量参差 |
| [cloveric/deepseek-harness-web-search-plugin](https://github.com/cloveric/deepseek-harness-web-search-plugin) | DSH 插件 | Brave + Tavily，可溯源 | 2 | 2026-08-29 | ✅ 结果带来源追溯。❌ 仅 DSH |
| [orfeomorello/dsh-websearch-stack](https://github.com/orfeomorello/dsh-websearch-stack) | DSH 插件 | keyless 默认 | 1 | 2026-10-10 | ✅ 免 Key。❌ 仅 DSH |
| [chenjim/jim-mcp-search-docker](https://github.com/chenjim/jim-mcp-search-docker) | MCP（Docker） | Brave/Tavily/Parallel/百度/DeepSeek 池化轮转，**额度感知**（免费额度用尽自动熔断到次日） | 0 | 2026-11-30 | ✅ 额度熔断机制实用。❌ 需 Docker |

---

## 7. 分类小结

**① 官方直连方案**（web tools / Search-Fetch API / 官方 agent 接入文档）
落地代价：**几乎为零**。只改环境变量或模型 provider 配置，不用写一行代码、不用起进程、不用管 MCP 生命周期。
代价点：必须有 DeepSeek API Key 且余额充足；服务端工具的「搜索免费」只免掉搜索费，**总结搜索内容的模型 token 仍要钱**；图片搜索暂不支持。

**② 第三方包装层（MCP）**
落地代价：**中等**。要写 `mcpServers` 配置或跑 `claude mcp add` / `codex mcp add`，要管 Node/Python/Go 运行时版本。
收益：把「搜索」变成 agent 的一等工具，模型自己决定何时调；能拿到原始 JSON（rerank_score / authority / date）做二次筛选，不被模型的摘要绑架；可加缓存、限速、SSRF 防护、防提示注入标记。
风险：这一层**极度同质化**——11 个 MCP 项目里 9 个做的几乎是同一件事，star 数几乎全是 0–4。选谁差别不大，**优先看维护时间**：只有 LseKit（2026-12-07）和 StarkL（2026-12-06）还在动。

**③ 纯 Skill（不改代码，只约束 agent 行为）**
落地代价：**最低**。复制目录 / `npx skills add` 即可，不新增进程、不新增 MCP 配置。
收益：SKILL.md 定义检索流程（先摘要→按需精读→证据不足再升级）、引用格式、错误处理，模型行为更可控；有几个项目能**自动复用 agent 已配好的 DeepSeek Key**（Deng-Xian-Sheng 读 opencode `auth.json`、journe 扫 4 处），这是零配置的关键。
风险：约束力靠模型自觉，不如 MCP 硬；`curl | bash` 安装脚本要过一遍；这一层 star 最高的是 bettersearch（41），明显是当前最成熟的纯 skill。

**④ 异构搜索引擎方案**
落地代价：**最高**。要自建 SearXNG 或至少买 3~4 家付费搜索 key，要装 DSH 插件或自己接 MCP，还要处理多后端的 schema 不一致、去重、额度熔断。
收益：摆脱 DeepSeek 单一供应商锁定；keyless 引擎（ddgs / Bing 抓取 / 百度）可以做到**零成本**；直连引擎**不烧模型 token**。
风险：这套生态 **80% 是 DeepSeek Harness 插件，只在 DSH 里生效**，移植到 OpenCode/Claude Code 要自己重写。想跨 harness，只有 `A3Boy/dsh-web-tools`、`JerryLiu369/agent-web-search`、`hkwuks/digdig`、`solplum/web-search-mcp` 这几个自带 CLI/MCP 形态的可以直接用。

**⑤ 生态整体判断**
- 「谁在用 DeepSeek 搜索」的需求**已经被满足得很彻底**：官方 API 足够好，第三方有 20+ 个实现，跨 5 种形态（原生插件 / MCP / Skill / CLI / 插件市场）。
- **真正的空位不在「再包一层 MCP」，而在两处**——但要注意这两处**已经被部分填补**：
  (a) **跨 harness 的统一层**：同一份搜索能力在 OpenCode / Claude Code / Codex / DSH / Cursor 里配置一致、Key 只配一次。→ `gwokhou/deepseek-web-retrieval`（一包四宿主 + per-tool 路由 + init 预览写入）已做到七八成。
  (b) **成本与质量的调度层**：server-side（免费但吃 token）与 Search API（$0.75/1k 但直给结构化数据）之间的自动路由。→ `@qthinker/opencode-deepseek-search` 已在 OpenCode 单宿主内做掉了大半（用量台账、¥ 估算、账户余额、运行时切换），但**只覆盖 OpenCode，且不做「何时该走哪条路」的自动决策**，只是让模型/用户手动切。
- **修正后的空位**：跨 harness 统一层 + 成本路由的**组合**，目前没有任何单一项目同时覆盖（gwokhou 覆盖前者不含成本账本，qthinker 覆盖成本账本不含跨宿主）。这才是 DS-Search 真正的定位空间，且必须说清「为什么不直接用这两个」。
- **附带提醒**：`aicodeking/deepseek-stack`（383★）是 skill 生态星数最高的项目，但它是「让 DeepSeek 模型更听话」的行为约束（`ds-mode` / `ds-principles` / `ds-verify-loop` 等），**不含任何搜索能力**，不要被 star 数误导。

---

## 8. 选型建议（针对 OpenCode / Claude Code 等 agent 要搜索能力）

### 路径 1：官方直连，零代码（**推荐先做这个**）
**做法**：OpenCode 里 `/connect` → `deepseek` → 填 Key → 选 `deepseek-flash`；或 Claude Code 设 `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic` + `ANTHROPIC_AUTH_TOKEN` + `ANTHROPIC_MODEL=deepseek-flash[1m]`。搜索由模型服务端工具自动完成。
**代价**：无代码。**前置条件**：仅一个 DeepSeek API Key。
**免费性**：搜索请求**免费**（2026-11-18 12:00 起），只付模型 token。
**局限**：拿不到原始结构化搜索结果（rerank_score/authority/date），模型的摘要会二次加工；图片搜索不支持（Search API 暂不支持图片搜索，图片搜索目前只有 web tools 路线有）；模型不一定在需要时主动搜。

> ⚠️ **路径 1 在 OpenCode 上有个前提容易搞错**：OpenCode **本身就自带 `websearch` 工具**（[官方文档](https://opencode.ai/docs/websearch)），配置键是顶层的 `websearch.provider`（**不是** `tools.web.search.provider`——后者是 OpenClaw 的键）。OpenCode 内置 provider 有 Exa / Firecrawl / Parallel / Tavily / TinyFish，外加 `claude-agent`（复用 Claude Code 的 WebSearch，走订阅、**不需要搜索 API Key**）、`random`（随机选并在故障时自动切换，限流冷却 60s、额度耗尽冷却 15 分钟）。搜索受 `websearch` 权限动作管控，可用 `"websearch": false` 整体关掉。
> **所以「官方直连」在 OpenCode 上其实有两条**：把 DeepSeek 配成**模型**（`/connect` → deepseek），走服务端联网工具 → 搜索免费；或者把 DeepSeek 配成**搜索 provider**（`websearch.provider: "deepseek"`，需插件注册，见 §3）→ 搜索 $0.75/1k 但直给结构化数据。二者不是一回事，别混。

### 路径 2：OpenCode 原生插件接管内置 websearch（**OpenCode 场景首选**）
**做法**：`opencode.jsonc` 里加 `"plugins": ["@qthinker/opencode-deepseek-search"]`（npm v0.6.0），设好用户级 `DEEPSEEK_API_KEY` 后重启 opencode 服务。插件会接管内置 `websearch` 工具，模型侧完全无感。
**代价**：写一行插件配置 + 设一个环境变量；需 opencode ≥ 2.4.5、Node ≥ 22.18（本机 v2.5.1 / v24.13.0 满足）。
**前置条件**：DeepSeek API Key。**免费性**：$0.75/1000 次成功非空请求（插件侧按 ¥0.005/次记账）。
**收益**：**拿到的是 OpenCode 原生 `websearch` 的输出形状**（`{url, title?, published?, content?}` 数组），所以权限弹窗、渲染、模型行为全都不变；同时额外获得 `deepseek_fetch`（Markdown 抓取）、`deepseek_usage`（本地用量台账 + 成本估算）、`deepseek_mode`（运行时切回原生）三个工具，以及 TUI/桌面侧边栏的用量与**账户实时余额**。这是所有方案里**上下文成本最低**的（`need_content` 永不请求，只带 600–800 字 summary）。
**注意**：插件 README 自陈 0 star、且自己 patch 了内置 websearch 工具（因为 OpenCode 2.2.5 起插件的 `websearch.default.set()` 会被后注册的内置 config 插件覆盖），属于**侵入式**改法；若 OpenCode 后续版本改变该行为可能失效。若要「可回退 + 可审计」，改用 `gwokhou/deepseek-web-retrieval`（同一宿主也能用，但走独立工具而非接管）。

### 路径 3：装一个成熟 MCP（要结构化数据、要可控检索时）
**做法**：优先 `npx -y @lphal/deepseek-tool-search`（Node ≥20.19，零构建）或 `uvx deepseek-scout-mcp@latest`（Python，uvx 免装）。在 OpenCode/Claude Code 的 MCP 配置里加一条 stdio 配置，`env` 塞 `DEEPSEEK_API_KEY`。
**代价**：写一次 MCP 配置（各 harness 位置不同：OpenCode `opencode.json` 的 `mcp`、Claude Code `claude mcp add` / `.mcp.json`）；需要 Node 或 Python 运行时。
**前置条件**：DeepSeek API Key。**免费性**：不免费，$0.75/1000 次成功非空请求；但失败/空结果不计费，实际日花费通常在分级。
**收益**：拿原始 JSON，能按 `rerank_score ≥ 1.5` / `authority ≥ 3` 自己筛；模型不必二次总结，省 token；可加缓存和节流。
**注意**：选维护时间新的，别选 2026-07 停更的（kyaulabs）——它走的是吃 token 的服务端工具路线。

### 路径 4：纯 Skill + 零配置 Key 复用（最轻，但要接受模型软约束）
**做法**：`git clone https://github.com/Deng-Xian-Sheng/DeepSeekSearchApiSkill.git ~/.config/opencode/skills/deepseek-search`（或 `journe/deepseek-search-skill`），脚本会自动读你 OpenCode `auth.json` / Claude `settings.json` 里已有的 DeepSeek Key。
**代价**：复制一个目录；Windows 上脚本的 bash 包装器可能要换成 `python scripts/...` 直调。
**前置条件**：DeepSeek API Key（已配在 agent 里最好）。**免费性**：直调 Search/Fetch API → 同样 $0.75/1k。
**收益**：不新增进程、不新增 MCP 配置，agent 行为被 SKILL.md 约束（引用规范、检索升级路径）。**适合先跑通再决定要不要上插件/MCP。**

### 补充：什么时候才需要路径 5（换搜索引擎）
只有当 DeepSeek 自家搜索**满足不了**时才值得，且优先选**跨 harness 的通用形态**而不是 DSH 插件：
- `A3Boy/dsh-web-tools`（同时提供独立 MCP server，49 star）
- `JerryLiu369/agent-web-search`（CLI + MCP + 库，18 后端，19 star）
- `hkwuks/digdig`（CLI，SearXNG 默认，32 star）
- `liustack/modsearch`（1.1k star，**完全免 Key**，但主战场是 DSH）
自建 SearXNG 是成本最低的「换引擎」路径（免费、隐私可控），但要自己承担稳定性。

### 一句话推荐
**OpenCode 场景：路径 1（DeepSeek 作模型，搜索免费）先验证需求 → 路径 2（`@qthinker/opencode-deepseek-search` 接管内置 websearch）拿结构化结果 + 成本可见 → 只有需要跨宿主统一时才看 `gwokhou/deepseek-web-retrieval`。** 本项目真正值得做的增量不是「再包一个 MCP」（已有 11 个且都很烂）或「再包一个 OpenCode 插件」（已有 3 个且功能更全），而是**跨 harness 统一层 + server-side/Search-API 双路线的自动成本路由**——这两个能力现有的项目各占一半，**没有一个同时覆盖**。

---

## 附：数据来源与抓取失败记录

- GitHub 仓库元数据：`https://api.github.com/repos/{owner}/{repo}` 与 `https://api.github.com/search/repositories?q=...`（调研时段对部分仓库触发 403 限流，该部分数据取自此前成功的 Search API 快照，已在表中标注口径）
- README 原文：`https://raw.githubusercontent.com/{owner}/{repo}/{main|master}/README.md`（逐个实抓）
- 官方文档：[联网工具](https://api-docs.deepseek.com/zh-cn/guides/web_tools)、[Search & Fetch](https://api-docs.deepseek.com/guides/search/)、[模型与价格](https://api-docs.deepseek.com/quick_start/pricing)、[限速与隔离](https://api-docs.deepseek.com/zh-cn/quick_start/rate_limit)、[Claude Code 接入](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code/)、[OpenCode 接入](https://api-docs.deepseek.com/quick_start/agent_integrations/opencode/)、[OpenClaw 接入](https://api-docs.deepseek.com/quick_start/agent_integrations/openclaw/)
- OpenClaw：[DeepSeek provider 文档](https://docs.openclaw.ai/providers/deepseek)（含 100 search / 25 fetch QPS 表述与 `tools.web.search.provider` 行为）、[npm @openclaw/deepseek-provider](https://www.npmjs.com/package/@openclaw/deepseek-provider)
- **OpenCode 官方文档**：[Web search](https://opencode.ai/docs/websearch)（provider 列表、`websearch.provider` 配置键、`random` 故障转移与冷却、`websearch` 权限动作、`websearch: false` 关闭）、[配置 schema](https://opencode.ai/config.json)
- **npm registry**（版本 / 最后发布时间）：`@qthinker/opencode-deepseek-search`、`deepseek-web-retrieval`、`pi-deepseek-search`、`search-boost`、`@liustack/modsearch`、`@lphal/deepseek-tool-search`、`@openclaw/deepseek-provider`
- **shields.io 徽章接口**（GitHub API 限流时的 star / last-commit 兜底）：`https://img.shields.io/github/stars/{owner}/{repo}.json`、`https://img.shields.io/github/last-commit/{owner}/{repo}.json`
- **skills.sh 公共 API**：`https://skills.sh/api/search?q=deepseek`（skill 安装量）
- ClawHub 公共 API：`https://clawhub.ai/api/search?q=deepseek` 与 `?q=deepseek web search`
- 抓取失败 / 未取到：`https://api-docs.deepseek.com/guides/search/billing`（404，该页不存在，计费规则在 Search & Fetch 主页的 Billing 段）；`https://deepseek.club/skills` 与 `/skills/find-skills`（前端渲染，静态抓取仅得站点标题，未取到 deepseek skill 清单）；`redfox-data/redfox-community` 的 `deepseek-websearch` skill（skills.sh 有 105 次安装记录，但仓库 main 分支 `skills/` 下已无该目录，raw 抓取 404，疑已下架）；`xiaoti12/deepseek-search-skill`、`LDlornd/deepseek-search-skill`、`YifanLiu-AI/deepseek-app-skills`、`tyjean428/ccreach-dsh-web-search`、`amandamode/amanda-deepseek-api`、`EwenYoung/deepseek-enhancer`、`boyin111-1/DeepClaw`（已确认存在且列入候选，因篇幅未展开，README 未逐条抓取）
- 本机环境实测：`opencode v2.5.1`、`node v24.13.0`（用于判断各插件的最低版本门槛）
