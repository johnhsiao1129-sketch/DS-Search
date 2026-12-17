> **项目概述**: DS-Search —— 面向 agent 的**免费联网搜索能力**聚合层：以免费网页版 DeepSeek（chat.deepseek.com 联网搜索）+ 免费网页版百度 AI 搜索为数据源，做多源降级、反爬对抗与结果 schema 统一，供 OpenCode / Claude Code 等 harness 使用

- [2026-12-13] 项目定位已核实：DeepSeek 官方已提供服务端联网工具（`deepseek_web_search`）与独立 Search/Fetch API（`POST /v1/tools/search`、`/v1/tools/fetch`），本项目做的是「agent 侧接入封装」，不是造搜索引擎
- [2026-12-13] 计费口径：Search 与 Fetch 均 $0.75 / 1000 次成功请求，空结果与失败不计费；模型走服务端工具的搜索不计费，只计 token；Search 限速 100 QPS、Fetch 25 QPS
- [2026-12-13] 全网已有大量同类实现（bettersearch / qiaomu-ds-search / dsh-grok-search / 多个 deepseek-search-mcp），选型前先读 `docs/deepseek-search-ecosystem.md`，不要重复造轮子
- [2026-12-13] 官方 agent 接入文档已覆盖 Claude Code / Codex / OpenCode / OpenClaw / Hermes 等 harness，能用官方直连就别自己包 MCP
- [2026-12-14] OpenCode 场景复核：OpenCode 自带 `websearch` 工具，配置键是顶层 `websearch.provider`（`tools.web.search.provider` 是 OpenClaw 的键，别混）；该 provider **可被插件注册**，已有 3 个 OpenCode 原生插件——`@qthinker/opencode-deepseek-search`（接管内置 websearch + 用量台账 + 账户余额，要求 opencode ≥2.4.5 / Node ≥22.18）、`gwokhou/deepseek-web-retrieval`（一包四宿主 + per-tool 路由）、`Ryker0716/opencode-deepseek-search`（`/dssearch` 命令 + Key 三优先级）。**不要再包第 4 个 OpenCode 插件**
- [2026-12-14] 计费口径补充：官方**峰谷差价只作用于模型 token**（峰段 01:00–04:00 与 06:00–10:00 UTC、工作日），Search / Fetch API 是固定 $0.75 / 1000 次成功请求、**不分峰谷**；做成本路由时别把峰谷当搜索价
- [2026-12-14] 项目空位已收敛：跨 harness 统一层（gwokhou 做了七八成）与成本账本/余额可见（qthinker 在 OpenCode 单宿主内做掉大半）**各被一个项目占一半，无人同时覆盖**——这才是 DS-Search 的定位空间
- [2026-12-14] ⚠️ **路线更正（用户明确）**：官方 API 路线收费（$0.75/1k + token），用户要的是**免费网页版路线**——网页版 DeepSeek + 网页版百度 AI 搜索。原「包官方 Search API」的定位作废，新定位与现状调研见 `docs/free-web-search-approach.md`
- [2026-12-14] 免费网页版路线现状：DS 网页版反代 10 个项目（`NIyueeE/ds-free-api` 886★、`sums001/Deepseek-API` 396★、`Fly143/deepseek-free-api` 345★、`snake-aabb-wtf/deepseek-web2api-free` 247★ **当天仍在更新**），百度网页版 8 个（`caiyili/baidu-search-mcp` 9★ 零 Key 无限次、`HuChundong/baidu-ai-search` 3★ Playwright+剪贴板提取、`daidaiJ/websearch-mcpserver` 31★）
- [2026-12-14] 免费路线的硬成本：DS 侧须自解 **PoW（DeepSeekHashV1）+ `x-hif-leim` 风控令牌 + TLS 指纹拟态**；**DS 网页版封号是真实代价**（345★/886★ 项目 README 首屏即警告：1次→封1天、2次→封3天、3次→封8天→永久）。百度侧是反爬/验证码/结构变动，不是封号
- [2026-12-14] DS 网页版每日额度**官方未公布数字**（2026-11-16 起收紧，第三方口径互相矛盾：30条 / 四十来条 / 未公布）→ 不可写死，必须做成可观测可自适应；百度网页版无次数上限
- [2026-12-14] **实现形态定稿（用户明确：最小实现）**：一个 Python 脚本 + 一个 SKILL.md，**不写 OpenCode 插件、不装 MCP、不改全局配置**。Skill 只负责告诉 agent「派 subagent 执行，不要自己跑」。落位：`.opencode/skills/ds-search/{SKILL.md,scripts/dssearch.py}`（OpenCode 自动发现；拷到 `~/.config/opencode/skills/` 可全局用）。脚本内置复核提示词（真实性/交叉验证/营销软文剔除/提示词注入防御），与 `--task` 传入的子代理提示词拼接后输出
- [2026-12-14] 站点实测筛查（2026-12-14）：**Bing CN 无 AI 总结、Google 本机网络不可达 → 均不接入**；搜狗静态被验证码跳转；百度直接出滑块「安全验证码-独立验证」；**360 搜索可用**（SERP 内 `#mohe-ai_qa_ads_online` → `.aibox-markdown` 答案 + `.aibox-reference` 引用，答案默认 157px 折叠需展开）。故 v1 只接 360，百度/DS 网页版待补（需人工过一次滑块/登录）
- [2026-12-14] 环境依赖（避免装不上）：Python 3.10（`C:\Users\JohnHsiao\AppData\Local\Programs\Python\Python310\python.exe`）+ 本机已装 `hyperbrowser`（editable `D:\AI\my_programs\HyperBrowser`，连带 patchright/playwright/bs4）；**必须已装 Google Chrome**（hyperbrowser 用 `channel="chrome"`，不需 `playwright install`、不下载 Chromium）；不需要任何 API Key；profile 默认 `%USERPROFILE%\.ds-search\profile`。`agent.page` 是**属性**不是方法（写成 `agent.page()` 会报 `'Page' object is not callable`）
