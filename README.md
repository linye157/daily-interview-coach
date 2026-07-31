# daily-interview-coach —— 每日 AI/Agent 面试练习自动生成

每天北京时间约 7:00，由 Hermes cron 自动生成一份面试练习材料，写入飞书 wiki，并防重复。

## 目录
| 文件/目录 | 作用 |
|---|---|
| `cron_prompt_v1.md` | **核心**：挂到 cron 的每日任务提示词。改它需同步更新 cron job。 |
| `project_breakout.md` | 项目速览①：连铸漏钢 RAG+Agent（出题参考，免每天重读代码库）。 |
| `project_aixloc.md` | 项目速览②：游戏本地化翻译/QA/评测（同上）。 |
| `leetcode_hot100.md` | 力扣 Hot100 题库清单（含难度分值），力扣去重基础。 |
| `history/ledger.json` | 去重台账：已出力扣题号、各项目已出面试主题、历史 runs。**每次运行回写。** |
| `docs/<日期>.md` | 每天生成内容的本地备份。 |

## 产出形式
- 飞书主文档「每日面试问题」(`https://zcnpq5kn2pf7.feishu.cn/wiki/KJRIwX6QtiQIImk9ExwcTJZFnch`) 下，每天新建以日期命名的子文档。
- 每篇含：项目一 5 题 + 项目二 5 题（每题要点速览+详细论述+可能追问）+ 全局力扣 1 组（凑 3 分）。
- 主文档负责汇总当天知识点索引。

## 每日内容规则
- 面试题 5 类维度：①通用八股 ②技术选型反思 ③工作优化 ④时事反思(爬真实AI新闻) ⑤开放题；含≥1 技术难点题。
- 力扣：Hot100 选题，凑 3 分（简单1/中等2/困难3），出完 100 题换面经100 等题库。
- **严格去重**：面试题换新角度、力扣题号不重复。

## 运维
- cron job 名：`daily-interview-coach`，调度 `0 7 * * *`（服务器时区，见下）。
- 查看/改：`cronjob action=list` 找到 job_id 后 update。
- 手动试跑：`cronjob action=run job_id=<id>`。
- **时区注意**：cron 按服务器本地时区解释 `0 7 * * *`。若服务器非北京时区，需换算（见 cron job 备注）。
