# 编码工作流

- [编码工作流](#编码工作流)
  - [需求背景](#需求背景)
    - [社区 Skill](#社区-skill)
    - [最终选型](#最终选型)
  - [代码评审 `code-review`](#代码评审-code-review)
  - [代码迭代 `code-refine`](#代码迭代-code-refine)

## 需求背景

目标流程：方案设计 → 初版实现 → 独立评审 → 持续质疑并迭代优化。

约束：

- 不自动 Loop，每轮由用户的反馈驱动
- 不自动创建子代理，需要独立评审时由用户自己新开会话
- 用户抛出的问题不限于固定类别，不盲目接受，需要思考是否合理或者探讨对齐后再改
- 评审时从第一性原理出发，检查是否遵循技术栈最佳实践，是否把问题复杂化

### 社区 Skill

- `ponytail-review`
  - [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
  - 只读评审，顺着调用链看上下文，按 Bug / Risk / Scale / Missing test / Speed / Lean 输出连续编号报告，不创建子代理、不循环。
- `receiving-code-review`
  - [obra/superpowers](https://github.com/obra/superpowers)
  - 接收反馈后先复述、核实，有歧义先停下追问，可有理有据地反驳，禁止附和。对人类搭档的反馈默认理解后直接修改
- `code-review`
  - [mattpocock/skills](https://github.com/mattpocock/skills)
  - 自动创建两个并行子代理，不符合「不自动创建子代理」的约束
- `code-simplifier`
  - [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)
  - 自主直接修改代码，且内置前端规范
- `ce-simplify-code` / `ce-resolve-pr-feedback`
  - [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)
  - 前者自动创建多个评审子代理；后者绑定 GitHub PR 评论流程，中途不暂停提问

### 最终选型

- `ponytail-review` 缺少从第一性原理和设计复杂度出发的上层审查
- `receiving-code-review` 对用户的反馈默认理解后直接修改，缺少「先探讨对齐」这一步，也不会默认读取 diff 和方案补全背景

拆成两个的原因：评审要求只读、退后一步看复杂度；承接质疑要求先对齐再小步修改。分开后各自对应独立评审会话和优化会话，触发更准确。

两个 Skill 共用 [分层代码审查模型](../skills/_shared/review-model.md)，分层思路参考 [actionbook/rust-skills](https://github.com/actionbook/rust-skills)。

## 代码评审 `code-review`

- 调用方式：新开一个会话，触发 `/code-review`，可附带范围，例如分支、commit 或文件；不指定时审未提交改动
- 边界：只输出报告，不修改代码；不自动创建子代理，不自动循环

使用 DietrichGebert/ponytail 的 `ponytail-review` 作为蓝本。

## 代码迭代 `code-refine`

- 调用方式：触发 `/code-refine`，然后直接抛出问题
  - 可以不重复背景，可以引用评审报告编号（如「2 和 5」），也可以用一句话描述不符合预期的地方
  - 对讨论结论拍板，或明确说「直接改」
  - 用短指令推进，如「第 2 条再改」「这里还是看不懂」「回退上一条」
- 角色：自动读取 diff、代码和方案，定位分歧层级，核实后与用户探讨；用户确认后做最小改动并验证
- 边界：默认先对齐再改；每轮处理完当前反馈后等待用户

使用 obra/superpowers 的 `receiving-code-review` 作为蓝本。
