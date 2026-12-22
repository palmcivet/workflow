# 编码工作流

- [编码工作流](#编码工作流)
  - [需求背景](#需求背景)
    - [社区调研](#社区调研)
    - [选型对比](#选型对比)
  - [代码评审 `code-review`](#代码评审-code-review)
  - [代码迭代 `code-refine`](#代码迭代-code-refine)

## 需求背景

目标流程：方案设计 → 初版实现 → 独立评审 → 持续修复、评审、优化直到代码合理收敛。

核心约束：

- 不自动 Loop，每轮由人的反馈驱动
- 不自动创建子代理，需要独立评审时由人自己新开会话
- 人抛出的问题不限于固定类别，先核实探讨并对齐后再改，不盲目接受
- 评审从第一性原理出发，检查技术栈最佳实践、范围漂移与问题复杂化

### 社区调研

围绕代码评审与反馈迭代两个场景，调研了以下社区 Skill，关注它们各自解决什么问题以及差异化功能：

- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)（`ponytail-review`）
  - 定位：只读代码评审，不修改代码，也不建子代理或自动循环
  - 差异点：顺着调用链读取上下文和历史提交，按 Must / Should / Nice 分组输出跨组连续编号的报告，方便人按编号点名处理
  - 局限：偏重实现层缺陷检查，对需求偏离、设计复杂度与过度设计覆盖较弱

- [obra/superpowers](https://github.com/obra/superpowers)（`receiving-code-review`）
  - 定位：承接并处理评审反馈的工作流
  - 差异点：强调先核实代码事实再决定采纳，遇到歧义先停下澄清；去客套，鼓励双向纠错（认为反馈不合理时拿技术证据反驳，自己被证伪时直接修正）
  - 局限：对人类搭档的反馈默认理解后直接改代码，缺少先讨论对齐和自动补全 diff/方案背景的环节

- [garrytan/gstack](https://github.com/garrytan/gstack)（`review`）
  - 定位：面向 PR 合入前的结构化风险审查
  - 差异点：提出「一因一条」（同一根因引发的多处症状合并上报，避免碎片化），并对照基准检查范围漂移
  - 局限：流程编排偏重，带有较多自动化检查与修复动作

- [mattpocock/skills](https://github.com/mattpocock/skills)（`code-review`）
  - 定位：对照需求规格（spec）的综合代码评审
  - 差异点：重点核查相对 spec 的遗漏项、意外改动和范围漂移，覆盖面广
  - 局限：偏向借助多视角或并行子代理交叉审查，自动化程度高于本需求

- [getsentry/skills](https://github.com/getsentry/skills)（`iterate-pr`）
  - 定位：面向 GitHub PR 的持续迭代与修复
  - 差异点：强调从根因修复，并顺着调用点回扫关联影响
  - 局限：强绑定 GitHub PR、CI 状态与自动循环

- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)（`code-simplifier`）与 [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)（`ce-simplify-code`、`ce-resolve-pr-feedback`）
  - 定位：偏重自动重构简化与批量消化 PR 评审意见
  - 差异点：`code-simplifier` 自主简化代码结构；`compound-engineering-plugin` 通过多代理并行评审、自动批量落地评论
  - 局限：默认直接改代码或自动拉起多代理，且前者内置前端规范，中间不暂停讨论

### 选型对比

将上述社区方案对照需求背景，主要差距集中在三点：

1. 自动化边界不同：多数社区 Skill 追求少人工干预的自动闭环，与本项目「人控节奏、独立会话、先对齐再动手」的约束冲突
2. 审查深度与互动深度割裂：偏评审的 Skill 擅长只读找问题，但不处理多轮追问与方案拉扯；偏反馈处理的 Skill 擅长落地修改，但默认减少讨论，且缺少从需求与复杂度出发的上层视角
3. 评论联动与多轮收敛不足：常见评审报告容易把同一根因拆成多条孤立意见，优化阶段改完一条也很少主动检查对其他条目和测试的连锁影响

基于这些差异，本项目的方案如下：

- 拆分为读写分离的两个 Skill：
  - `code-review` 只在独立会话里做只读评审
  - `code-refine` 在优化会话里承接质疑与迭代
- 抽离通用的 [分层代码审查模型](../skills/_shared/review-model.md)：吸收三层自上而下的归因框架并去掉语言绑定
- 迭代阶段贴近代码评审的体验，双向纠错

## 代码评审 `code-review`

- 调用方式：新开一个会话，触发 `/code-review`，可附带范围（分支、commit 或文件）；不指定时审未提交改动
- 边界：只输出报告，不修改代码；不自动创建子代理，不自动循环

## 代码迭代 `code-refine`

- 调用方式：进入优化阶段时触发一次 `/code-refine` 并抛出问题；后续围绕同一问题连续深挖时直接对话即可，无需每轮重复输入指令
  - 可以不重复背景，可以引用评审报告编号（如「2 和 5」），也可以一句话指出不符合预期的地方
  - 对讨论结论拍板，或明确说「直接改」
  - 处理多条反馈时可用短指令推进，如「第 2 条再改」「这里还是看不懂」「回退上一条」
- 角色：自动读取 diff、代码和方案，定位分歧层级，核实后与人探讨并检查联动影响；确认后做最小改动并验证
- 边界：默认先对齐再改；每轮处理完当前反馈后等待人决定下一步
