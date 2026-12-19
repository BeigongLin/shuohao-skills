---
name: skill-template
version: 0.1.0
description: 替换为这个 Skill 负责做什么，以及什么时候应触发。写清真实用户说法、关键词和相近场景；例如：处理 XX 类资料整理、生成 XX 报告、执行 XX 流程时使用。
---

# Skill 名称

## 1. 目标

用一句话说明本 Skill 要解决的问题，以及最终交付什么。

## 2. 适用场景

- 适用：
- 不适用：
- 相近但不应触发的场景：

## 3. 前置条件

- 输入资料：
- 工具或依赖：
- 环境要求：
- 缺失时的降级处理：

## 4. 执行流程

1. 接收并核对输入；缺少必要字段时先说明缺口，不补造信息。
2. 按任务类型选择流程；判断依据写入 `references/rules.md`。
3. 生成中间结果或结构化数据。
4. 按 `assets/output-template.md` 输出最终结果。
5. 对照 `evals/evals.json` 中的检查项复核格式、边界和禁忌。

## 5. 输出契约

- 输出格式：Markdown / JSON / HTML / 文件清单（按实际选择）。
- 必含字段：
- 禁含内容：
- 文件命名与存放位置：

## 6. 规则与边界

- 确定性规则优先写入本文件；详细分支说明放到 `references/rules.md`。
- 信息不足时标注“现有信息不足”，不要脑补参数、引用或结果。
- 边界案例与降级写法见 `references/edge-cases.md`。

## 7. 引用资源

- `references/rules.md`：流程规则、判断分支、字段约束。
- `references/edge-cases.md`：缺失输入、歧义、不支持场景的处理方式。
- `assets/output-template.md`：最终输出模板。
- `examples/example-01.md`：基准样例。
- `evals/evals.json`：复测题目、期望输出和检查项。

## 8. 示例

见 `examples/example-01.md`。
