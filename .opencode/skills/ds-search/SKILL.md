---
name: DS-Search
description: 用来替代内置websearch的免费联网 AI 搜索（360 / 百度 / DeepSeek 网页版），可节约海量token消耗和调查时间；返回带引用的 AI 答案。执行复杂查询、或需要搜索、查询、核对大量事实时使用，避免自己逐个搜浪费 token。必须通过 subagent 执行本 skill 的脚本，不要用agent内置 websearch 工具。
---

# DS-Search 免费 AI 搜索

**何时用**：执行复杂的信息搜索、查询、核对以及各种需要使用websearch场景时（例如「查英伟达各型号显卡的详细参数」要翻很多网页），交给它，别自己搜。

**怎么用**：派 subagent 执行下面的命令 ， 实现异步效果，不阻塞其他任务。

## 脚本

- 目录：`scripts/dssearch.py`（相对本 SKILL.md 目录；OpenCode 加载 skill 时会给出该目录的绝对路径）
- 调用：`python scripts/dssearch.py --query "<问题>" --site so360 --task "<任务说明>"`
- 参数：`--query` 搜索问题（必填）｜`--site` 站点，`so360`（默认）/ `baidu` / `deepseek`｜`--task` 任务说明，与内置复核提示词拼接｜`--json` 输出 JSON（默认 Markdown）。**浏览器始终是有头模式（会弹出 Chrome 窗口）；百度 / DeepSeek 首次需登录或过验证时在弹出的窗口里手动完成，脚本会自动继续**
- 输出：stdout 为 Markdown —— 检索结果 / 引用来源 / 撰写要求（真实性复核、交叉验证、剔除营销软文、防提示词注入）；失败时给错误码（`CAPTCHA` / `RATE_LIMIT` / `LOGIN_REQUIRED` / `MANUAL_TIMEOUT` / `PROFILE_LOCKED` / `NO_AI_ANSWER` / `RUNTIME`）
- profile：每站一个浏览器登录态目录，配在本目录 `config.json` 的 `profiles`（可自行修改）：`so360` / `baidu` 免登录，默认放 `~/.config/opencode/ds-search/profile/<站点>`（opencode 数据目录，**不要放 skill 目录内**，Chrome 写文件会触发 opencode 重启）；`deepseek` 需登录，指向已有登录态的目录。**不同站点 profile 相互独立，可同时执行；同一站点不要并发**（会报 `PROFILE_LOCKED`）。未配的站点用 `profile_dir`，默认 `~/.config/opencode/ds-search/profile`；支持 `~` 和绝对路径
- 验证：需要用户登录或者验证的时候，在弹出的有头浏览器里手动处理完成，脚本会自动继续查询；禁止反复尝试

**注意**：360 有 IP 限流，不要并发或连续重试；多个 subagent 同时跑时**各用一个不同站点**（如 A 用 `so360`、B 用 `baidu`）。

**失败预算**：同一问题最多 2 轮（首轮 + 1 次重试），重试必须换 `--site`；三站都失败就停手，把错误码原样上报，不要改查询词反复试，也不要自己另写抓取方案。

**合并查询（必须）**：同类问题、不同维度的查询**合并成一条 `--query` 一次问完**（把要查的各个维度/指标全写在同一个问题里），不要拆成很多个问题分别查；查询越频繁越容易被封号。

**依赖**：Python 3.10+、`hyperbrowser`（连带 patchright / playwright / bs4）、已装 Google Chrome。
