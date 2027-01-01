---
name: research-workflow
description: Use this playbook to plan research comparisons, document reproducible experiments, and audit evidence when writing research papers or reports.
---

# 科研、实验与写作手册

## 先把研究问题写成可检验的判断

- 写清方案想改变什么、在哪些条件下应有效、什么结果会推翻这个判断。
- 先找最接近的基线和最强的替代解释，再设计能区分两者的对照。一次只改要检验的因素；改了多处就不要把增益全归给其中一个模块。
- 结果同时记收益、代价和失败情况。报告样本数、分子分母、划分口径及随机种子；探索性的结果不包装成确认性结论。

## 复现与报告

- 区分实现、运行和结论：代码与配置说明实现，日志与产物说明跑过，匹配的对照才支持归因。
- 用“问题 → 基线 → 改动 → 同口径结果 → 局限 → 下一步验证”写实验记录。复现文档同时说明版本、环境、数据、入口、预期产物和通过标准。
- 汇报先给判断和关键数字，图表随后；保留读者复核这轮实验所需的信息。

## 写论文与读论文

- 引言按“场景 → 已有方法 → 未解决的问题 → 本文方案 → 证据”组织。每张图表回答一个问题，排版按目标版面检查；图改动后保留 SVG、PDF、PNG。
- 神经网络结构图优先使用 [PlotNeuralNet](https://github.com/HarisIqbal88/PlotNeuralNet)（Python 生成 LaTeX/TikZ）；核对张量尺寸、分支、数据流和目标版式，保留可编辑源文件及 PDF、SVG、PNG。非网络流程图按需要选择其他工具。 编译在独立构建目录运行 Python 生成器和 LaTeX，保留 `.py`、`.tex` 与依赖宏；不要在论文源码目录运行上游 [`tikzmake.sh`](https://github.com/HarisIqbal88/PlotNeuralNet/blob/master/tikzmake.sh)，该脚本会通配删除当前目录的 `.tex` 等文件。
- 阅读先判断相关性，再找主要实验的证据，最后追方法到公式或实现。笔记结尾写清可以借鉴什么、哪些条件不能照搬。
- 核查引用时分两步：文献和元数据是否真实，具体内容是否支持正文那句话。投稿前再查正文、图表和附录的符号、数字、分母及结论是否一致。

### 选题与文献洞察（InsightPro）
- 使用 [InsightPro](https://github.com/Einsia/InsightPro) 作为科研选题、Related Work、创新机制设计和 AutoResearch 的文献知识入口；优先提炼已知机制、适用条件、反证与真正未解决的问题，而不是直接依赖模型自由生成 idea。资源：[论文](https://arxiv.org/abs/2611.40962)、[结构化数据库](https://huggingface.co/datasets/Einsia/InsightPro)、[在线体验](https://insightpro-demo.einsia.ai)。
- 实施顺序：①限定研究问题与目标领域，检索 insights/problems 和关联论文；②按方法流派梳理贡献、局限、成立条件和相互冲突的证据；③查目标 venue 及数据库截止之后的最新原始论文，精读最接近的工作（含方法、结果和实际限制），不将模型抽取的卡片当原文、未检出当从未有人研究；④生成候选 Idea Card（问题、关键机制、与最近工作的差异、预期新增价值、关键假设与失败条件）；⑤研究者确认后形成 Research Blueprint（基线、同口径对照、可证伪主张、最小验证、评价指标与资源约束）。未经验证的收益只能写为假设。
- 衡量该工具的价值看原文引用准确率、候选可执行性及后续独立实验是否支持，而非 LLM 互评的高分。原论文在 38 个领域和五种生成模型上以 LLM 评审比较创意，历史重建使用候选集最佳结果且模型预训练可能见过目标论文；不能视为已完成实验或原创性证明。固定知识库版本、检索关键词、源论文、生成模型及选择理由，保留失败或被否决的 idea。
- 工程边界：先按公开主题使用只读检索或本地 SQLite/BM25 数据库（[数据说明](https://huggingface.co/datasets/Einsia/InsightPro)；检索本身无须模型密钥，生成和评审另计）。固定公开快照并核查最新文献；公开快照机器翻译和抽取可能出错。使用云端 API 或插件前核版本、权限、成本；不传未授权项目、手稿、实验或内部问题。数据集整体再分发许可尚未明确，不把库或原论文复制进个人公开仓库。未经明确要求不自动安装插件、启动多智能体科研任务或运行实验。
- 推荐完整流程：InsightPro 文献与假设 → 人工核原文、确定可证伪问题 → 经授权的 Codex 实现/实验与独立验证 → PlotNeuralNet 基于真实结构制图 → P-Accept 对标审查与针对性修订。

### 投稿前同领域盲评（P-Accept）
- [P-Accept](https://github.com/mikutyan4/P-Accept) 作为辅助审查步骤，而非录用承诺或唯一投稿决策。先核目标 venue、年份、正式论文类别、页数限制，再用 `search-peers` 预览同领域已录用论文，人工确认相关性、来源、发表年份和无自身重复；与实际稿件使用一致的评审口径。隔年会议用最近已完成的正式届次；无合适预设会议（如机器人期刊/会议）先确认自定义参照池，不套用 ICLR 校准概率。
- 评估时分别检查科学价值与证据可信度：创新性、方法、实验、表述、足以拒稿的实质问题与整体贡献；对照现有最接近的工作和最强替代解释。保存固定参照池、工具版本、模型、模式及原稿哈希，优先查看多次比较中一致出现的问题，再生成“主张—支持证据—缺口—优先修订动作”表。初筛与定稿评审按实际预算选择模式，保留 PDF／Markdown／JSON 结果。不得为提高预测分数修改真实结果或隐藏重要局限，不把预测值作 KPI。
- [作者验证报告](https://github.com/mikutyan4/P-Accept/blob/main/RESULTS.md) 的 ICLR 留出结果不构成对所有 venue/领域/版本的独立验证；例如 v4.1 的 60 篇样本 AUROC 0.723（单模型），v2.5 的 184 篇样本 AUROC 0.669。短稿页数启发式可能未经学术评审即拒绝稿件，核对实际 venue 的要求，区分工具规则与学术评价。
- 安全：先核安装来源、锁定版本，在隔离环境试公开论文；不要自动安装全局 Skill 或自动选择云端模型。所谓本地工作台/匿名化不等同于本地模型推理；明确选择经授权的模型与预算，未授权不得向 API 发送团队手稿或页面图。v4.2 的 `p-accept figures --candidate <PDF> --lang zh --html`（不加 `--review`）可作为无模型图表检查，先核当前版本参数及隔离；可检查图内文字、对比度、分辨率、色盲友好性及字体。详见[中文说明](https://github.com/mikutyan4/P-Accept/blob/main/README_CN.md)。

## 积累可复用的方法

一条笔记记录一个判断：原来怎么想、什么证据改变了判断、适用边界是什么、下次如何验证。把个人总结、引用和团队规则分别标记。

## 可复用清单
- [用实验区分两种解释](references/experiment-design.md)
- [写作、图表与复现](references/writing-and-reproducibility.md)
- [科研工作方法 48 项清单](references/research-skills-catalog.md)
- [论文叙事与证据清单](references/paper-narrative.md)
- [用顶会论文拆解引言、Related Work 和创新点](references/intro-related-work-gap.md)：倒漏斗写法、按流派整理贡献与局限、六会首轮样本。
- [可验证的自动科研流程](references/evidence-led-automation.md)
- [数模竞赛的分工、证据与复核](references/modeling-contest-workflow.md)

