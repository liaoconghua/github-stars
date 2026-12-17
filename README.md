# GitHub Stars 整理看板

把 `liaoconghua` 的 119 个 GitHub star 逐个归类，并为每个仓库写了一句中文的「这玩意儿是干啥的」。

**在线看板**：https://liaoconghua.github.io/github-stars/

> 说明：GitHub 的星标本身**不支持文件夹和自定义标签**，只能按仓库归类。这个仓库是星标的一份镜像索引 —— 用文件夹分组、用标签检索，想改星标仍要回 [github.com/stars](https://github.com/stars/liaoconghua)。

---

## 目录

| 文件夹 | 数量 | 内容 |
|---|---:|---|
| [01-Agent技能](./01-Agent技能/) | 21 | 把「怎么干活」固化成的可复用技能包，以及把某人的思维方式蒸馏成 skill |
| [02-开发工具](./02-开发工具/) | 36 | 让 agent 跑起来的骨架、模型网关、浏览器自动化、代码理解与记忆 |
| [03-内容生产](./03-内容生产/) | 18 | 改文风、做设计、处理影音与文档 |
| [04-业务系统](./04-业务系统/) | 18 | 可直接部署的业务系统，以及影视/自媒体运营工具 |
| [05-学习生活](./05-学习生活/) | 26 | 教材课程、孩子学习工具，以及游戏地图这类非工程向收藏 |

其他文件：

| 文件 | 用途 |
|---|---|
| [`index.html`](./index.html) | 可搜索筛选的可视化看板 |
| [`stars.csv`](./stars.csv) | 同一份数据，Excel 可直接打开 |
| [`TAGS.md`](./TAGS.md) | 按标签反查仓库 |

---

## 当前判读

- **保留 22** 个：值得长期留着
- **待定 80** 个：需要实际用一次再决定
- **可取消 17** 个：重复或信息不足

标注为「重复」的仓库：`Graphify-Labs/graphify`、`VoltAgent/awesome-claude-code-subagents`、`abhigyanpatwari/GitNexus`、`colbymchenry/codegraph`、`jnMetaCode/agency-agents-zh`、`op7418/Humanizer-zh`、`tirth8205/code-review-graph`

无仓库描述的：`ProfSynapse/Professor-Synapse`、`rtjowo/Openclaw-With-Apple`、`TradingAi666/tzfilm-Group-Digest`、`timepatience/-Football-Match-Deep-Analysis-Skill-v4-Group-to-Knockout-Edition`

判读依据是重复度、成熟度（星数、描述完整度）与已安装组件，不是对项目本身的客观评价。取消 star 不影响项目本身。

---

## 标签体系

标签是受控词表，不重复「用途」—— 用途由所属文件夹表达。

| 标签 | 含义 | 数量 |
|---|---|---:|
| `CLI` | 命令行工具 | 16 |
| `桌面端` | 桌面应用 | 13 |
| `Web` | 网页应用或站点 | 19 |
| `MCP` | Model Context Protocol 服务 | 2 |
| `库` | 给开发者调用的库/框架 | 23 |
| `插件` | 插件或 agent skill | 22 |
| `合集` | 清单/awesome 类合集 | 18 |
| `模板` | 项目模板 | 1 |
| `教程` | 教程、课程或源码剖析 | 6 |
| `中文` | 中文项目或中文文档 | 45 |
| `已装` | 本机已安装 | 4 |
| `重复` | 与其他收藏功能重叠，建议二选一 | 7 |
| `低星` | star 低于 1000 | 27 |
| `无描述` | 仓库无描述，用途需自行确认 | 4 |

---

## 如何更新

本仓库内容由 `github-stars-organizer` 技能生成，判读基线为 `assets/judgments.json`。

典型流程：

1. 拉取最新 star 并与基线比对，列出新增待判读项
2. 在基线中为新增项补充 `cat` / `what` / `verdict` / `form`
3. 重建全部产物并推送

判定标准：新收的仓库如果不能一句话说清它解决什么具体问题，就不要收。

---

## 数据快照

- 抓取时间：2026-12-17
- 来源：`GET /users/liaoconghua/starred`
- ★ 数为抓取时的快照值
