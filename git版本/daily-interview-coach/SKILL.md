---
name: daily-interview-coach
description: "每日面试练习自动生成模板：cron 出题+力扣+写飞书。"
metadata:
  hermes:
    tags: [interview, cron, feishu, leetcode, job-hunting, template]
    category: productivity
---

# 每日面试教练（Daily Interview Coach）

用 Hermes cron 每天定时，把「你的项目 + AI 时事 + 力扣」自动生成一份面试练习材料，写进飞书 wiki 并防重复。这是一套**可复用模板**：换项目、换飞书文档、调频率都只改配置文件，不改机制。

## 它每天做什么
1. 读去重台账 + 项目速览 + 力扣题库（真实系统日期，不顺延）。
2. web_search 爬近期真实 AI/LLM/Agent 时事（禁编造）。
3. 每个项目出 5 题，按**加权频率**抽维度（八股~30% / 选型~25% / 优化·难点~25% / 时事~12% / 开放~8%），非每天硬平均。每题答案两段式：【要点速览】+【详细论述】，且**每个追问后紧跟 `【要点】` 简短答题方向**。所有内容**禁用项目内部代号黑话**，展开成外人能懂的通用描述。
4. 出一组力扣（凑 3 分：简单1/中等2/困难3），从 Hot100 选、严格避开已出题号；出完换面经100 等。
5. 在飞书主 wiki 下建**日期命名子文档**写全部内容，主文档追加一行当天索引（cite 链接 + 知识点小结）。
6. 回写去重台账（力扣题号 + 面试主题指纹 + run 记录），本地存 `docs/<日期>.md`。
7. 最终回复简体中文简报。

## 模板文件（templates/）
| 文件 | 作用 | 部署时是否要改 |
|---|---|---|
| `cron_prompt_v1.md` | **核心**：cron 每日任务的完整提示词（7 步流程 + 维度权重 + 去重 + 措辞约束 + 删档运维规则） | 改飞书 wiki 链接/space_id/父node_token；其余通用 |
| `project_A.md` / `project_B.md` | 两个项目的技术速览（出题参考，免每天重读代码库；含脱敏提醒） | **必改**：换成你自己的项目内容 |
| `leetcode_hot100.md` | 力扣 Hot100 题库清单（题号+难度分值），去重基础 | 一般不改（除非换题库） |
| `ledger_init.json` | 去重台账**空白初始模板**（首次部署复制为 `history/ledger.json`） | 不改，直接复制 |
| `README.md` | 项目目录说明与运维 | 按需 |

> 去重台账 `history/ledger.json` 和产物 `docs/<日期>.md` 是**运行时状态**，不进模板、不分享。首次部署用 `ledger_init.json` 起一份空白的。

## 部署到新环境（分 4 步）

### 1. 建工作目录，铺模板
```bash
mkdir -p /d/daily-interview-coach/history /d/daily-interview-coach/docs
# 从本 skill 的 templates/ 拷贝文件到工作目录：
#   cron_prompt_v1.md, project_A.md→project_breakout.md, project_B.md→project_aixloc.md,
#   leetcode_hot100.md, README.md
# 初始化空白去重台账：
cp templates/ledger_init.json /d/daily-interview-coach/history/ledger.json
```

### 2. 换你自己的项目速览
把 `project_A.md` / `project_B.md` 改成你要练的项目：一句话定位、技术栈、关键事实（带量化结论）、可深挖技术点。**顶部保留脱敏提醒**（禁止把内部代号/文件名甩进题目，要展开成通用描述）。

### 3. 换飞书目标文档
- 在飞书建一个 wiki 文档当「目录/主文档」，拿到它的 URL。
- 用 lark-cli 解析出 `space_id` / `node_token` / `obj_token`（见 `lark-cli-feishu-docs` skill）：
  ```bash
  lark-cli wiki +node-get --node-token "<主文档wiki URL>" --json
  ```
- 把这三个值填进 `cron_prompt_v1.md` 第 5 步的飞书章节。

### 4. 建 cron job
```
cronjob action=create
  name: daily-interview-coach
  schedule: 0 7 * * *          # 服务器时区；确认时区(date)，非北京需换算
  workdir: /d/daily-interview-coach
  skills: [lark-cli-feishu-docs]
  enabled_toolsets: [file, web, terminal]
  prompt: 读取工作目录 cron_prompt_v1.md 并严格照做（提示词自包含，指令都在文件里）
```
建完先 `cronjob action=run` 手动试跑一次端到端验证（飞书写入 + 去重回写）。

## 常见修改
- **调维度频率**：改 `cron_prompt_v1.md` 第 3 步的权重百分比。
- **改产出结构/答案深度**：改第 3 步「两段式答案」和子文档结构建议。
- **力扣分值/题量**：改第 4 步凑分规则。
- **加第三个项目**：加 `project_C.md`，在提示词里加一段「项目三各出 N 题」。
- **改时间**：`cronjob action=update` 改 schedule。

## 关键纪律（都已写进提示词，改时别丢）
- 日期只认真实系统日期（`date +%F`），严禁因 ledger 已有记录而顺延。
- 严格去重：面试题换新角度、力扣题号不重复。
- 时事必须真实（web_search），禁编造。
- 禁用项目内部代号黑话，展开成通用描述。
- 追问后必须带 `【要点】` 答题方向。
- 飞书写入按 `lark-cli-feishu-docs` skill，`--content @file`，写后 fetch 校验 U+FFFD=0。
- **删档运维**（提示词文末有完整规则）：删飞书子文档时必须同步——① 解锁去重指纹（把该文档的力扣题号+主题从 ledger 移除，让内容可重现）② 清理主文档失效索引 ③ 同步本地备份。核心：去重台账 = 飞书真实存在文档，一一对应。

## 依赖
- `lark-cli-feishu-docs` skill（飞书读写，含删节点 `--obj-type wiki`、node-list 抖动等坑）。
- lark-cli 已登录、app 有 wiki/docs/drive 权限。
