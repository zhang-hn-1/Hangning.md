# 数模竞赛的分工、证据与复核

## 共用问题蓝图
[Duke 数学系的 2026 ICM D 校方报道](https://math.duke.edu/news/modeling-beautiful-game-duke-students-win-global-math-competition-soccer-analytics) 描述了一个公开优秀团队，成员先确定总体架构，再分别处理运动表现、伤病风险、经济与统计整合。此处依据学校报道，不是论文全文或评委的获奖解释。可借鉴的做法是先锁定系统结构及模块接口，不让各人独立写成彼此不一致的模型。

- 每个模块列出输入、输出、单位、下游依赖、共有参数和待验证假设；分工后检查同名变量口径。
- 题问→模型→数据→验证→结论→建议逐项对应；摘要中说明每个子问题的最关键证据与含义。
- 机理推导、预测误差和决策优化需要不同的检验，不能混称验证。决策绑定明确目标、约束与参考条件。详见 [预测与决策](experiment-design.md)。
- 预测、模拟、真实观测分别标识。敏感性分析检查什么条件会改变推荐；给管理者的结论应能够追溯到模型及假设。

## 参赛规则（以当届为准）
[2027 MCM/ICM 官方规则](https://www.contest.comap.com/undergraduate/contests/mcm/instructions.html)、[COMAP AI 政策 v102025](https://www.contest.comap.com/undergraduate/contests/mcm/flyer/Contest_AI_Policy.pdf) 于2026-12-27核查。团队独立解决问题，比赛期间不得向队外人求助。AI用途及模型应如实披露，25页主体含文内引用与参考文献，另附AI使用报告，不计入主体页数；翻译用途无需完整输入。核实原始资料、数学和引用，逐届核查规则，不能把上述要求一概套进其他会议或期刊。
