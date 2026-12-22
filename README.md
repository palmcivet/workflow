# Workflow

个人 AI 编码工作流与可安装 Skill 集合。

## 安装 Skill

```bash
# 查看本仓库提供的 Skill
npx skills add https://github.com/palmcivet/workflow --list

# 安装指定 Skill
npx skills add https://github.com/palmcivet/workflow --skill code-review
npx skills add https://github.com/palmcivet/workflow --skill code-refine
```

## Skill 列表

- [`code-review`](skills/code-review/SKILL.md)：按分层模型做只读代码评审，输出带编号的结论
- [`code-refine`](skills/code-refine/SKILL.md)：承接 CR 意见和不符合预期的反馈，先核实并探讨对齐，确认后做最小改动并验证
