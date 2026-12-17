# 免费网页版搜索路线（DeepSeek 网页版 + 百度 AI 搜索）

> 调研时间：2026-12-14 ｜ 与 `docs/deepseek-search-ecosystem.md`（官方 API 路线）是**两条不同的路线**
> 数据来源：GitHub 仓库 README 原文（github.com HTML 通道）、shields.io 徽章接口、npm registry、ClawHub skill 页、百度 AI 搜索官方文档、公开财经报道
> 口径说明：star 数为实测返回值；「最近更新」取 shields.io `last-commit` 徽章（只到月粒度）；封号/额度类信息引自各项目 README 自述与公开报道，**非官方公告**，已逐条标注

---

## 0. 先把两条路线分清楚

| | **A. 官方 API 路线**（见 `deepseek-search-ecosystem.md`） | **B. 免费网页版路线**（本文档） |
|---|---|---|
| 入口 | `api.deepseek.com` API Key | `chat.deepseek.com` 网页版 + `baidu.com` 网页版 |
| 花钱 | Search/Fetch $0.75/1000 次；模型 token 按量 | **0 元** |
| 拿到的 | 结构化搜索结果（`rerank_score`/`authority`/`date`） | DeepSeek 侧是**已总结的答案**；百度侧是**结果列表 + AI+ 卡片** |
| 代价 | 余额 | 账号风控、PoW 求解、反爬对抗、延迟 3–10 秒 |
| 风险 | 超支 | **封号**（DS 侧）/ 验证码与结构变动（百度侧） |

**关键判断：B 路线的 DeepSeek 半边，拿到的不是「免费搜索」，是「免费 LLM + 免费联网搜索」**——搜索在 DeepSeek 服务端完成，你只能拿到总结后的答案，还要从中二次抽引用，而且**每搜一次消耗一条免费对话额度**（有每日上限）。
**百度半边才是纯「免费搜索」**：结果列表 + AI+ 卡片，无次数上限。

---

## 1. DeepSeek 网页版路线：技术成熟，但封号是真实代价

### 1.1 现成项目

| 项目 | 类型 | stars | 最近更新 | 关键实现 | 联网搜索怎么触发 |
|---|---|---|---|---|---|
| [NIyueeE/ds-free-api](https://github.com/NIyueeE/ds-free-api) | Rust 单二进制，OpenAI + Anthropic + Responses 三协议 | **886** | 2026-10 | **浏览器自动化**（Playwright/Chrome）路线；多账号池「空闲最久优先」轮转；**Rust + 单 TOML 配置 + 内嵌 Web 管理面板 + PWA**；带 `x-hif-leim` 风控令牌（按设备缓存）、设备身份按账号派生、传输层拟态档位可配；幂等重试（Idempotency-Key）字节级回放；文件/图片上传自动转 data URL | HTTP URL 自动触发搜索模式 |
| [sums001/Deepseek-API](https://github.com/sums001/Deepseek-API) | OpenAI 兼容反代 | **396** | 2026-10 | MIT；用自己账号，无需 Key / 无需充值 | — |
| [Fly143/deepseek-free-api](https://github.com/Fly143/deepseek-free-api) | Python（FastAPI）反代 | **345** | 2026-11 | **纯 HTTP 转发**：`curl_cffi` 模拟 Chrome TLS 指纹，不依赖浏览器；PoW 用 Node.js WASM 主求解器 + Python 纯算法回退；动态模型发现（每小时刷新）；Anthropic Messages + Responses API；管理面板支持手机号/邮箱登录、cURL 导入 | **search 模型变体的 `search_enabled` 参数** |
| [snake-aabb-wtf/deepseek-web2api-free](https://github.com/snake-aabb-wtf/deepseek-web2api-free) | Python（FastAPI）反代 | **247** | **2026-12（当天仍在更新）** | Unlicense；v4.2.0；PoW 自动完成 WASM 工作量证明（`DeepSeekHashV1`）；**StreamSieve 引擎**逐字符从 SSE 分离 DSML 工具调用；多账号池轮询 + 健康检查 + 自动恢复；按 API key 与 IP 独立计数的滑动窗口限流；管理面板统计 | **`search_enabled` 参数** |
| [madderscientist/WebAI2API](https://github.com/madderscientist/WebAI2API) | 轻量自用反代 | 38 | 2026-10 | 支持 OpenAI completions / responses / socket；README 自述「个人练手，逆向反代不对，请珍惜自己的账号」 | — |
| [vinson0522/freeseek](https://github.com/vinson0522/freeseek) | Electron 桌面应用 | 33 | 2026-03 | **DeepSeek + Claude 网页版**双反代，本地 OpenAI 兼容 API；支持流式/思考链/联网搜索/**PoW 自动求解**；桌面 GUI | — |
| [connectedGraph/DeepSeek-Web-Bridge](https://github.com/connectedGraph/DeepSeek-Web-Bridge) | **浏览器自动化桥接** | 8 | 2026-10 | 不逆向私有接口，直接开真浏览器注入 `userToken` 与站点偏好；本机 HTTP API 暴露 | — |
| [volcanicll/magpie-deepseek-web-auth](https://github.com/volcanicll/magpie-deepseek-web-auth) | OpenCode / Magpie 供应商插件 | 5 | 2026-10 | 走 chat.deepseek.com 网页账号（浏览器登录 + 工作量证明），附联网搜索、附件上传、工具调用 | — |
| [irerc/dsh-deepseek-web](https://github.com/irerc/dsh-deepseek-web) | DSH 插件 | 4 | 2026-11 | MIT；**无浏览器直连**、Node 直连网页接口、PoW 自动求解、多账号、自带设置界面 | — |
| [Tommyapi/dsh-deepseek-web-kit](https://github.com/Tommyapi/dsh-deepseek-web-kit) | DSH 一键套件 | 1 | 2026-11 | MIT；把免费网页版变本地 OpenAI 兼容 API 当 dsh 主模型，0 token、一条命令 | — |

### 1.2 封号风险（必须写进决策依据）

**`Fly143/deepseek-free-api`（345★）README 顶部是红字封号警告，原文口径**：

> ⛔ 此项目目前封号问题严重，不建议使用
> 🔴 第 1 次 → 封禁 1 天 ｜ 第 2 次 → 封禁 3 天 ｜ 第 3 次 → 封禁 8 天 → 永久封禁

**`NIyueeE/ds-free-api`（886★）README 的账号风控现状（2026-09）**：

> 官方风控已大幅收紧，本仓库 README 与 issue 中历史公开的测试账号**已全部失效**（`USER_IS_BANNED` / `user is muted` / `RISK_DEVICE_DETECTED`）。这不是项目 bug，而是上游针对共享账号的策略变化。

**`madderscientist/WebAI2API`（38★）**：

> 逆向和反代是不对的！本项目只是练手和自用，没有为大规模使用设计，**请珍惜自己的账号**。

> ⚠️ **三个 300+★ 项目同时把封号警告写在 README 第一屏**，说明这不是个别 bug，而是这条路线在 2026-09/10 之后遇到的**系统性上游收紧**。做 DS-Search 时不能当它不存在。

### 1.3 网页版免费额度（**官方未公布硬数字**）

| 口径 | 内容 | 来源性质 |
|---|---|---|
| 2026-11-16 起收紧 | 网页端/APP 端单次输入上限压到约 4 万字；对话存续超 7 天且无活跃交互不再接续；**每日对话额度另设上限**，触顶弹「因服务器繁忙，使用额度已达上限」 | 新浪财经 2026-11-16 报道（[finance.sina.com.cn](https://finance.sina.com.cn/wm/2026-11-16/doc-iniyxynv2249378.shtml)）——**官方未发独立公告，未公布具体数字** |
| 「每日 30 条」 | 免费用户每日最多 30 条消息，8K 上下文 | 第三方汇总站（deepseek.qingqifu.com）——**非官方，不保证准确** |
| 「实际放宽到四五十条」 | 同一提问频率下从二十来轮变成四五十条才提示限制，刷新页面有时可继续 | 个人实测（第三方博客）——**主观体感，非官方** |

> **结论：没有官方公布的每日额度数字。** 且各来源相互矛盾（30 / 四十来条 / 未公布）。DS-Search 若依赖 DS 网页版，**不能把额度写死进设计**，必须做成可观测、可自适应。

---

## 2. 百度 AI 搜索路线：成熟、零成本、无额度上限

### 2.1 现成项目

| 项目 | 类型 | stars | 最近更新 | 关键实现 |
|---|---|---|---|---|
| [daidaiJ/websearch-mcpserver](https://github.com/daidaiJ/websearch-mcpserver) | Go MCP server | **31** | 2026-12（近期） | MIT；**零 API Key 即可运行**；内置百度/Bing/DuckDuckGo/Google 多引擎并发编排；面向 Claude Code / Qwen Code / Cursor |
| [caiyili/baidu-search-mcp](https://github.com/caiyili/baidu-search-mcp) | MCP（npm 包） | 9 | 2025-11 | MIT；**完全免费、无需 API Key、无调用次数限制**；`npx baidu-search-mcp` 即用；参数 `--max-result`(1–50, 默认 8) / `--fetch-content-count`(0–10, 默认 1) / `--max-content-length`(500–10000, 默认 3000)；快速模式 1–2 秒、深度模式 3–10 秒 |
| [HuChundong/baidu-ai-search](https://github.com/HuChundong/baidu-ai-search) | **无头浏览器代理服务** | 3 | 2025-11 | MIT；**Playwright Core + Docker 化 Chromium**；浏览器连接池 + 移动端模拟加速 + 拦截图片媒体；**用「复制按钮」剪贴板提取**搜索结果（比解析 DOM 稳）；REST `/api/search` **和 MCP 双出口**；仅错误时自动截图 |
| [wasd9191/aggregate-search-mcp](https://github.com/wasd9191/aggregate-search-mcp) | MCP（多引擎） | 3 | 2025-08 | MIT；百度 + Bing + 搜狗；**带缓存与反爬对抗**；静态抓取失败时**自动降级 Puppeteer 无头浏览器**；独有工具 `search_page_screenshot`（结果页截图存本地 JPEG，供模型引用） |
| [yejinlei/web-search-skill](https://github.com/yejinlei/web-search-skill) | Skill | 2 | 2026-03 | MIT；**降级链**：`baidusearch` 库 → Playwright + 百度 → DuckDuckGo → 必应；一个引擎失败自动切下一个 |
| [valenovo/baidu-search-skill](https://github.com/valenovo/baidu-search-skill) | Skill | 26 | 2026-06 | MIT；走**百度 AI Search API + 百度百科 API**，重点是「先拿来源、再让模型分析」的 research pack（**需百度 API Key**） |
| [TQSY114514/baidu-search-plugin](https://github.com/TQSY114514/baidu-search-plugin) | OpenClaw web_search provider | 1 | 2026-11 | MIT；走百度千帆 `v2/ai_search`，返回结构化结果（标题/链接/摘要/发布时间/站点名）；支持 `site:` 过滤（最多 20 个，百度上限）、`qps`（免费额度 1 QPS，付费可设 3） |
| [yhongm/baidu-search-openclaw](https://clawhub.ai/yhongm/skills/baidu-search-openclaw) | ClawHub skill | — | 2026-05（v1.0.2） | MIT-0；**API 模式优先 → 配额不足自动切浏览器模式**（浏览器模式直接开 `baidu.com/s?wd=` 取 snapshot）；要求 `PYTHONIOENCODING=utf-8`（Windows 必需） |

### 2.2 百度官方 AI 搜索 API（对照：这条要钱）

百度智能云 2026-01 推出 AI 搜索平台：

| 项 | 裸搜索（web_search） | 智能搜索生成 |
|---|---|---|
| 免费额度 | **1500 次 / 月** | **100 次 / 日** |
| 付费单价 | ¥0.036 / 次起 | ¥0.036 / 次起（高性能版 ¥0.06） |
| 限流 | 3 QPS | 1 QPS（付费后 3） |

端点：`https://qianfan.baidubce.com/v2/ai_search/web_search`（需 `BAIDU_API_KEY`）。

> **对照结论**：百度**官方 API 有免费额度但有限**（1500 次/月不算多），而**网页版路线完全免费、无次数上限**。这正是 B 路线相对 A 路线的核心价值点。

### 2.3 纯网页版抓取的商业化对照

[querying.ai 的 `BAIDU_AI_SEARCH` 引擎](https://docs.querying.ai/zh/engines/baidu-ai-search) 是第三方把同一件事做成了付费服务：

- **「不使用任何账号或登录」**，直接从中国大陆出口读 `baidu.com` 结果页
- 抓取**结果页顶部的百度AI+ 卡片**（`card: general` / `health`）——这就是「网页版百度 AI 搜索」
- 返回 `markdown`（带 `[2]` 引用编号）+ `sources` + `organicResults`（含 `date` / `source` / `snippet`）+ `relatedSearches` + `ads` + `contentResults`（news/video/note）+ `shoppingResults` + `images` + `map` + `otherCards`
- 计费：**1.25 积分 / 次**（可选 `include.html` 再 +0.25）

> 这个文档最有价值的地方在于**它把「网页版百度 AI 搜索」到底能拿到什么讲清楚了**——标题、链接、摘要、发布时间、站点名、AI 回答与引用编号，全部可得。自建等价物不难，难的是**长期对抗反爬**。

---

## 3. 两条免费路线的对比

| 维度 | DeepSeek 网页版 | 百度网页版 |
|---|---|---|
| 是否纯搜索 | ❌ 是完整 LLM 对话，搜索在服务端完成 | ✅ 是搜索 |
| 结果形态 | 已总结的答案文本（含引用链接，需二次抽） | 结构化结果列表 + AI+ 卡片 |
| 额度 | 有每日上限（数字官方未公布） | 无次数上限 |
| 稳定性 | **封号风险真实**（345★/886★ 项目首屏警告） | 反爬/验证码/结构变动，无封号但会失效 |
| 技术成本 | PoW 求解 + 风控令牌 + TLS 指纹拟态 | Playwright + 剪贴板提取 + 移动端模拟 |
| 延迟 | 秒级（反代后） | 1–2 秒（仅摘要）/ 3–10 秒（抓正文） |
| 中文覆盖 | 一般 | **强**（中文内容主场） |
| 英文/时效 | 强 | 一般 |
| 已有现成件 | 10 个（3 个 300+★） | 8 个（多形态：MCP / skill / 代理服务 / 插件） |

**结论**：百度半边是「稳、免费、无上限、但只做搜索」；DeepSeek 半边是「免费但有限度、且拿不到结构化结果、还要承担封号风险、但顺带白嫖一整个 LLM」。

---

## 4. 网页版路线独有的落地成本清单

这 5 项是 A 路线完全不存在的，DS-Search 做网页版路线必须逐条处理：

1. **PoW 挑战** — `chat.deepseek.com` 每次请求前下发 WASM 工作量证明（`DeepSeekHashV1`）。必须实现求解器（Fly143 用 Node.js WASM 主求解 + Python 纯算法回退；snake-aabb 同思路）。这是 DS 半边最硬的技术门槛。
2. **风控令牌** — 需要 `x-hif-leim` 头，按**设备**缓存；设备身份要**按账号派生**（同一账号换设备会被识别）。ds-free-api 还做了「单账号滑动窗口配额与禁言早检」。
3. **TLS 指纹拟态** — 纯 HTTP 方案必须用 `curl_cffi` 模拟 Chrome 指纹；否则只能上 Playwright 真实浏览器（更重但更稳）。
4. **百度侧反爬** — 验证码、结果页 DOM 变动、频率限制。对策：Playwright 无头 + 移动端 UA 模拟 + 拦截图片媒体 + **剪贴板提取**（`HuChundong` 的做法，比解析 DOM 抗改版）+ 静态失败自动降级 Puppeteer + 结果缓存 + 截图佐证（`aggregate-search-mcp`）。
5. **凭证生命周期** — DS 侧 token 需手动从 DevTools 抓取或账号密码登录换取，且会过期；百度侧若走官方 API 则需 `BAIDU_API_KEY`（走网页版则无需）。

---

## 5. DS-Search 的定位建议（按这条路修正）

原来的定位（包 DeepSeek Search API）**作废**。按免费网页版路线，DS-Search 应该是：

**「免费搜索能力的聚合与降级层」**，而不是「某个 API 的封装」。

```
agent 需要搜索
      │
      ├─ 1. 百度网页版 AI 搜索（主力）
      │     └─ Playwright 池 → 剪贴板提取 → 结构化（title/url/snippet/date/source）
      │     └─ 失败 → 缓存 → 静态 HTTP → Bing/搜狗 兜底
      │
      ├─ 2. DeepSeek 网页版 search_enabled（补充）
      │     └─ 要「带引用的答案」而非「来源列表」时
      │     └─ 配额独立于百度；PoW + 风控令牌 + 账号健康度监控
      │
      └─ 3. 输出统一 schema（不管上游是百度结果列表还是 DS 总结）
```

**四个真差异化点**（现成项目各占一块，无人同时覆盖）：

| 能力 | 现状 |
|---|---|
| **多源降级链** | `yejinlei` 只做了 baidusearch→Playwright→DDG→必应（单百度系）；`aggregate-search-mcp` 只做百度+Bing+搜狗（都不含 DS）；**没有把百度网页版 + DeepSeek 网页版放一起的** |
| **反爬工程化** | 每个项目各自实现（Playwright / 剪贴板 / 指纹拟态 / 截图），**没有共享层** |
| **账号健康度管理** | DS 侧只有 ds-free-api / Fly143 在做（多账号池、健康检查、自动恢复、禁言早检），**且只服务自家反代**；百度侧完全没有 |
| **额度自适应路由** | 百度侧无限额、DS 侧有每日额度，**没有任何项目按「额度状态」自动决定走哪边**；`yhongm` 的 API→浏览器降级是同一源的两种实现，不是跨源 |

**一句话**：DS-Search 该做的是**跨源免费搜索聚合层**——百度网页版当主力（稳、无上限、中文强），DeepSeek 网页版当补充（要带引用的答案时用），中间做额度自适应、反爬工程化、结果 schema 统一。现成的 18 个项目各占一块，**没有一个同时覆盖**。

### 5.1 「多渠道集成」现状核查：聚合器与网页版反代的交集是空的

针对「有没有现成的、把免费搜索渠道都集成在一起的 skill」这个问题的实测结论：**没有。** 现有项目分属两个互不相交的阵营。

**阵营 A — 多引擎聚合器（都免费、都多源，但都不含 DeepSeek 网页版）**

| 项目 | 聚合了哪些免费源 | 是否含 chat.deepseek.com |
|---|---|---|
| [daidaiJ/websearch-mcpserver](https://github.com/daidaiJ/websearch-mcpserver) ★31 | 百度网页 / 千帆 / Bing / DDG / Tavily / Exa / AnySearch / 豆包 / 元宝 / TinyFish / Keenable + 4 个托管 MCP 上游 + 9 个学术引擎；hybrid / apipool / mcphub 三模式；RRF / Boost / MMR 排序；SQLite 缓存；SSRF 防护；MinerU；LLM 流式摘要 | ❌ |
| [JerryLiu369/agent-web-search](https://github.com/JerryLiu369/agent-web-search) ★19 | 18 后端统一 `web_search` 契约，keyless 默认（ddgs / exa / parallel） | ❌ |
| [wasd9191/aggregate-search-mcp](https://github.com/wasd9191/aggregate-search-mcp) ★3 | 百度 + 必应 + 搜狗；UA 轮换 + 随机延迟 + 并发限流；静态失败降级 Puppeteer；结果页截图 | ❌ |
| [yejinlei/web-search-skill](https://github.com/yejinlei/web-search-skill) ★2 | `baidusearch` 库 → Playwright + 百度 → DuckDuckGo → 必应 | ❌ |
| [qiran87/web-search-free](https://github.com/qiran87/web-search-free) | DDGS/SearXNG **发现**网页 + 本地工具读 HTML/JSON/PDF；缓存去重与失败升级 | ❌ |
| [240xu/dsh-websearch](https://github.com/240xu/dsh-websearch) ★12 | 16 后端并发 fan-out + 去重 + 可选 rerank | ❌ |

**阵营 B — DeepSeek 网页版反代（免费、但全是单源，只代理 chat.deepseek.com 一个站，不做多源聚合）**
`NIyueeE/ds-free-api` 886★、`sums001/Deepseek-API` 396★、`Fly143/deepseek-free-api` 345★、`snake-aabb-wtf/deepseek-web2api-free` 247★ 等 10 个——见 §1.1。

**还有一个易被忽略的岔路：DSH 专属的「零 Key 免费搜索 provider」插件群**（只在 DeepSeek Harness 里生效，迁到 OpenCode 要重写）：

| 项目 | stars | 更新 | 提供的免费源 |
|---|---|---|---|
| [cinob/dsh-web-search-multi](https://github.com/cinob/dsh-web-search-multi) | 11 | 2026-12-01 | Zero-key Bing / Baidu direct |
| [Ecclesia18363/dsh-web-search-free](https://github.com/Ecclesia18363/dsh-web-search-free) | 0 | 2026-10-29 | **抓 Baidu / 360 / Bing 结果页** |
| [quchenace/dsh-quchen-search](https://github.com/quchenace/dsh-quchen-search) | 0 | 2026-12-01 | Zero-key provider（Bing / Baidu） |
| [vi0let-dev/dsh-free-web-search](https://github.com/vi0let-dev/dsh-free-web-search) | 0 | 2026-10-12 | Bing / Google / … |
| [AngChow/dsh-web-search-baidu](https://github.com/AngChow/dsh-web-search-baidu) | 0 | 2026-08-18 | 百度 AI Search provider |
| [joy3mao/dsh-web-search-baidu](https://github.com/joy3mao/dsh-web-search-baidu) | 2 | 2026-09-03 | 百度千帆搜索替代 websearch |
| [yugasun/SeekAgent](https://github.com/yugasun/SeekAgent) | 1 | 2026-12-03 | TS SDK，九个 provider |

> **结论：所有聚合器都不接 `chat.deepseek.com`，所有 DeepSeek 网页版项目都只代理一个站。两边交集为空。**
> 换句话说，「多渠道集成」这件事在网页版免费路线上**根本不存在现成方案**，不是「有但没被发现」。DS-Search 要做的正是把这两类拼起来，并且跨 harness（不是 DSH 专属插件）。

---

## 6. 必须先确认的风险与边界

1. **服务条款** — `Fly143` / `madderscientist` / `NIyueeE` 三个项目都明确写了「逆向反代不对」「珍惜自己的账号」「与 DeepSeek 无关」。DS-Search 若走这条路，**必须自己承担账号与合规风险**，不能像包官方 API 那样理直气壮。
2. **封号会连带毁掉账号** — DS 封号是账号级的，不是「换个工具就好」。要设计成**DS 半边可随时关掉**，百度半边独立存活。
3. **百度无官方网页版 API 授权** — 抓 `baidu.com` 同样涉及反爬条款，且百度AI+ 卡片的 DOM 结构随时可能变。**必须做版本探测与降级**，不能假设它长期可用。
4. **成本转移到延迟与稳定性** — 免费换来的不是零成本，是 3–10 秒延迟 + 偶发验证码 + 偶发封号。这笔账要在产品设计上显式承认。

---

## 附：数据来源

- GitHub 仓库元数据：shields.io 徽章接口（`stars` / `last-commit` / `license`）——GitHub REST API 当时返回 403 限流
- README 原文：`https://github.com/{owner}/{repo}` 的 `<article class="markdown-body entry-content container-lg">` 节点
- 百度 AI 搜索官方文档：[百度搜索接口](https://ai.baidu.com/ai-doc/AppBuilder/pmaxd1hvy)、[智能搜索生成](https://ai.baidu.com/ai-doc/AppBuilder/amaxd2det)、[百度智能云 AI 搜索产品页](https://cloud.baidu.com/product/ai-search.html)
- 第三方网页版抓取商业化对照：[querying.ai 百度 AI 搜索引擎文档](https://docs.querying.ai/zh/engines/baidu-ai-search)
- ClawHub：[yhongm/baidu-search-openclaw](https://clawhub.ai/yhongm/skills/baidu-search-openclaw)
- 额度与风控：[新浪财经 2026-11-16 DeepSeek 收紧免费用户用量](https://finance.sina.com.cn/wm/2026-11-16/doc-iniyxynv2249378.shtml)
- 各项目 README 自述的封号警告原文：`Fly143/deepseek-free-api`（345★）、`NIyueeE/ds-free-api`（886★）、`madderscientist/WebAI2API`（38★）
