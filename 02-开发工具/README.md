# 02-开发工具

让 agent 跑起来的骨架、模型网关、浏览器自动化、代码理解与记忆。共 **32** 个仓库。

覆盖分类：Agent 运行时 / 编排、代码理解 / 知识图谱、模型网关 / 推理基建、浏览器 / 桌面自动化、记忆 / 上下文管理

| 仓库 | 用途 | 标签 | ★ | 建议 |
|---|---|---|---:|---|
| [morluto/rea](https://github.com/morluto/rea) | 用 agent 做逆向：从应用行为一路拆到原生二进制 | `CLI` | 446,997 | 待定 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | DeepSeek 官方 harness，一切皆插件；你本机的 dsh 就是它 | `CLI` `已装` | 277,377 | 保留 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 把代码库连同文档、SQL、配置、PDF 一起转成可查询的知识库 | `CLI` `重复` | 145,040 | 待定 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python 里最主流的 AI 浏览器代理库，让 agent 操作网页 | `库` | 120,448 | 保留 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 跨会话持久记忆，把 agent 干过的事抓下来下次接着用 | `插件` | 115,398 | 保留 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 给 agent 装眼睛：读 Twitter、Reddit、YouTube 等内容源 | `库` | 110,624 | 待定 |
| [microsoft/playwright](https://github.com/microsoft/playwright) | 浏览器自动化与端到端测试框架，支持 Chromium/Firefox/WebKit | `库` | 99,688 | 待定 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | Rust CLI 代理，把常见开发命令的输出压缩，省 60-90% 的 token | `CLI` | 86,018 | 保留 |
| [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) | 预索引的代码知识图谱，代码改动后自动同步，供多种编码 agent 使用 | `插件` `重复` | 77,207 | 待定 |
| [multica-ai/multica](https://github.com/multica-ai/multica) | 人和 AI agent 当一支队伍协作，可自托管 | `库` | 55,431 | 待定 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 把各家大模型聚合成统一 OpenAI 接口再分发，自建网关首选 | `Web` | 51,635 | 保留 |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | Vercel 出的浏览器自动化 CLI，给 agent 用；你本机已有同名 skill 封装 | `CLI` `已装` | 48,471 | 保留 |
| [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus) | 零服务器的代码智能引擎，本地建索引不依赖后端 | `Web` `重复` | 48,375 | 待定 |
| [lightpanda-io/browser](https://github.com/lightpanda-io/browser) | 专为 AI 与自动化设计的无头浏览器，内存占用远低于 Chromium | `CLI` | 41,701 | 待定 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust 写的 agent 引擎 + 终端客户端，可换模型供应商 | `CLI` | 41,173 | 待定 |
| [yetone/magpie](https://github.com/yetone/magpie) | 菜单栏里做模型路由：Codex 接 DeepSeek、Claude Code 接 Kimi，你之前研究过 | `桌面端` | 33,109 | 保留 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 本地优先的代码智能图，走 MCP/CLI，用于代码评审时给足上下文 | `MCP` `重复` | 32,673 | 待定 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) | 阿里出的「页面内」GUI agent，注入网页用自然语言操作界面 | `库` | 29,656 | 待定 |
| [yamadashy/repomix](https://github.com/yamadashy/repomix) | 把整个仓库打包成一个 AI 友好的单文件，提问前先喂给它 | `CLI` | 29,206 | 保留 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) | Claude Code 插件，实时显示上下文占用、在跑的工具、后台任务 | `插件` | 29,144 | 保留 |
| [mindfold-ai/Trellis](https://github.com/mindfold-ai/Trellis) | 自称「最好的 agent harness」，管工具与上下文的运行骨架 | `CLI` | 15,119 | 待定 |
| [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | Playwright 的命令行封装：录屏生成测试代码、检查选择器、截图，人和 agent 都能用 | `CLI` | 15,077 | 待定 |
| [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) | 让 MCP 客户端直接操作 Windows 桌面（点击、输入、截图） | `MCP` | 11,418 | 待定 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) | 科大讯飞的企业级 agent 工作流平台，Java 技术栈、偏商用私有化 | `库` | 8,923 | 待定 |
| [Fei2411/DS-Bot](https://github.com/Fei2411/DS-Bot) | 给 DeepSeek Harness 用的常驻 bot 团队：主 bot、bot 间消息与群聊 | `库` `中文` | 6,628 | 待定 |
| [YOURSJEYO/claude-switcher](https://github.com/YOURSJEYO/claude-switcher) | Claude 多账号环境隔离：指纹审计、WebRTC 泄漏探针、断网急停 | `CLI` `中文` | 1,639 | 待定 |
| [xiaotianfotos/homerail](https://github.com/xiaotianfotos/homerail) | 语音优先的本地 agent 编排，跑可审计的 DAG 工作流 | `库` | 1,006 | 可取消 |
| [EvovexAI/EvoFlow](https://github.com/EvovexAI/EvoFlow) | 原生 agent runtime：智能体员工、编排、知识库、长任务 | `桌面端` `中文` `低星` | 615 | 可取消 |
| [fancy1108/Clutch](https://github.com/fancy1108/Clutch) | Tauri + LangGraph 的本地多智能体桌面应用，作者个人项目 | `桌面端` `低星` | 92 | 可取消 |
| [AACS111/EnvGuardCC](https://github.com/AACS111/EnvGuardCC) | Claude 运行环境检测与保护工作台，支持本机修复 | `桌面端` `中文` `低星` | 53 | 待定 |
| [summerliu90/lemon-TestPilot](https://github.com/summerliu90/lemon-TestPilot) | 个人测试工作台，把用例与执行管理收在一处；描述过简，实际能力待确认 | `Web` `中文` `低星` | 52 | 待定 |
| [AtreideJZ/personalized-llm-wiki](https://github.com/AtreideJZ/personalized-llm-wiki) | 按 Karpathy 的 LLM-Wiki 概念初始化一套个人知识库 | `教程` `低星` | 2 | 可取消 |

---

[← 返回索引](../README.md) · [标签索引](../TAGS.md)
