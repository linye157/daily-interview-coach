<!-- 【模板示例】这是一份填好的项目速览样例（游戏本地化项目）。部署时请整体替换成你自己的项目二：一句话定位 / 技术栈 / 关键事实(带量化结论) / 可深挖技术点。顶部脱敏提醒段务必保留。 -->
# 项目速览 · aixlocalization（游戏出海本地化翻译/QA/评测工具链）

> cron 出题参考此速览，不必每天重读整个代码库。若需更深细节可 read_file 具体文件。
> **脱敏提醒**：本速览含内部代号/文件名（X3/X6、mainv4_pipline.py、en2idptesV4、TB/TM 等）。出题与答案时禁止直接甩这些代号，要展开成通用描述——如 "X3" 说成"一款乙女向恋爱游戏"、"mainv4 主链路" 说成"翻译流水线主链路"，让不看代码的人也能懂（TB=术语库 terminology base、TM=翻译记忆 translation memory 首次出现给全称）。

## 一句话
面向游戏（**X3=恋与深空 / X6=无限暖暖**）本地化文本的**批量翻译 + 多维 QA + 自动修复 + 评测 + Token 预算 + 训练数据构造**全工具链。核心是 RAG 翻译 + 多维 QA + multi-judge 评测。

## 主链路（v4 当前核心）
预处理 → 列式翻译 → 多维 QA → fix↔re-QA 循环 → 一致性 → LQA（本地化宽度质检）。
- 同步入口 `mainv4_pipline.py`，Gemini Batch 版 `mainv4_pipline_batch.py`。
- X3 英译 id/pt/es 生产链路 `en2idptesV4/`（薄包装 v4 + 数据注入 + monkeypatch，不动主链路）。
- 翻译走 paperhub /v1: deepseek-v4-pro；gemini 走 /gemini。

## 核心模块
- `translate/` RAG 翻译：占位符保护、TB(术语库)/TM(翻译记忆)召回、上下文/speaker 解析、prompt 组装。X3 富 TB 消歧：must_use→强制 tb_hits，reference_only→非强制参考，exclude_from_prompt→不进 prompt。
- `qa/` 多维 QA：语义/术语/风格/占位符/本地化/上下文/**性别一致性** + 一致性 agent/arbiter。
- `fix/` LLM 自动修复；`lqa/` 按渲染像素宽度判红黄绿灯并压缩重跑；`style/` 角色风格；`db/` TB/TM(SQLite/Milvus/Embedding)。

## 评测体系（translation_evalv2.0，现行）
- MQM 式误差标注 → 离散分档 → 门闸融合。6 维：保真/术语/技术/流畅/连贯/风格。
- **核心理念**：评测最终目标 = 让【评分 Prompt 本身】使任何 judge 给一致分（不因换模型而变）。judge 过宽/漏报 = 规则不够刚，需优化 Prompt 而非踢模型。
- 全部走 **multi-judge consensus**（无人工评）；人工参考译文 = 可选 ref_augmented，与 reference-free 硬隔离。

## 关键设计事实（出题方向）
- 性别一致性 QA 是通用代码同时服务 X3/X6：项目业务规则放各自 `local/entities/*_referential_gender.json` 的 project_profile 块，通用代码 load_project_profile 动态注入（**禁止把业务规则写死进 prompt**）。X3 乙游：玩家=女主(第一人称阴性)，六男主阳性。
- LQA 零成本本地像素判灯复算；Token 预算/缓存命中/降本分析在 token_eval/。

## 可深挖的技术点（出题方向）
- RAG 翻译（TB/TM 召回策略、消歧、占位符保护）；多维 QA prompt 设计与刚性；
- multi-judge consensus 评测/一致性/门闸融合；LLM-as-judge 的偏差与稳健性；
- 性别一致性等语言学约束的工程化（通用代码 vs 项目规则解耦）；
- Batch 推理降本（Gemini Batch）、缓存、Token 预算；SFT/DPO 微调；术语库/翻译记忆的构建与向量召回。
