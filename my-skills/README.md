# my-skills

这里存放你自己沉淀的 Agent Skill；上游原有 `skills/` 目录保持不动，避免后续同步上游时产生冲突。

## 目录约定

```text
my-skills/
├── _template/                # 新建 Skill 时复制这个模板
│   ├── SKILL.md              # 技能入口：触发说明、主流程、输出契约、边界
│   ├── references/           # 详细规则、分场景说明、反例
│   ├── scripts/               # 可重复执行的确定性脚本
│   ├── assets/               # 输出模板、提示词、表格、JSON/Markdown 样例
│   ├── examples/             # 合格输入输出样例
│   └── evals/                # 新会话复测题目、期望结果和检查项
└── your-skill-name/           # 复制模板后改名创建
```

## 新建一个 Skill

1. 复制 `_template/` 为 `your-skill-name/`，目录名与 `SKILL.md` 的 `name` 保持一致。
2. 填写 `description`：写清做什么、什么时候触发、哪些相近场景不应触发。
3. 把会话里验证过的流程、规则、参数、边界、失败教训写进 `SKILL.md` 或 `references/`。
4. 固定模板放 `assets/`，重复操作沉淀到 `scripts/`，基准样本放 `examples/` 和 `evals/`。
5. 新开会话、不带历史上下文跑复测；输出回到基准水平后再提交。

## 同步上游

```bash
git remote add upstream https://github.com/eternityspring/shuohao-skills.git
git fetch upstream
git merge upstream/main
```

上游原有文件不要在 `my-skills/` 之外直接改写；如果基于上游 Skill 修改，保留根目录 `LICENSE`、`NOTICE` 和原作者归属。
