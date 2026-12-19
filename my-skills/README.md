# my-skills

存放从会话经验中沉淀出来的自定义 Agent Skill；上游原有 `skills/` 目录保持不动，便于后续同步 `eternityspring/shuohao-skills`。

## 目录结构

```text
my-skills/
├── _template/                  # 复制这个目录新建 Skill
│   ├── SKILL.md                # 触发说明、主流程、输出契约、边界
│   ├── references/             # 详细规则、边界案例、分场景说明
│   ├── scripts/               # 可重复执行的确定性脚本（可选）
│   ├── assets/                 # 输出模板、提示词、表格等固定素材
│   ├── examples/               # 合格输入输出样例
│   └── evals/                  # 新会话复测题目与检查项
└── README.md
```

## 新建一个 Skill

1. 复制 `_template/`，目录名改为技能标识，例如 `novel-character-notes`。
2. 编辑 `SKILL.md`：填写 `name`、`description`、适用场景、输入、流程、输出格式和边界。
3. 把详细规则拆到 `references/`；固定模板放到 `assets/`；重复脚本放到 `scripts/`。
4. 在 `examples/` 放正例、反例和修正原因；在 `evals/` 写复测题目与期望结果。
5. 新开会话，不带历史聊天上下文，只加载该 Skill 跑复测；输出回到基准水平后再提交。

## 沉淀原则

- 只记录换一个会话也能复现的规则、格式、阈值、边界和样本。
- 一次性背景、临时偏好、未经验证的推测参数不要写进主流程。
- `SKILL.md` 保持精简；长规则放进 `references/`，需要时再读取。
- 规则要抽象成通用做法，避免把单个案例硬编码进去。

## 同步上游

```bash
git remote add upstream https://github.com/eternityspring/shuohao-skills.git
git fetch upstream
git merge upstream/main
```

## 许可证归属

根目录的 `LICENSE` 与 `NOTICE` 来自上游仓库，不要删除。若复制或修改上游 Skill，继续保留原作者归属；自定义 Skill 单独记录自己的来源和变更。
