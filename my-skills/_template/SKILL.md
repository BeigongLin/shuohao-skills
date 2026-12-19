---
name: your-skill-name
version: 0.1.0
description: 当用户提出【具体任务】、出现【触发场景/关键词】时使用本 Skill。覆盖【适用范围】；不处理【排除场景】。
---

# Your Skill Name

## 1. 适用范围

- 能处理：
- 不处理：
- 典型触发说法：

## 2. 前置依赖

- 运行环境：
- 必需工具或文件：
- 输入格式：

## 3. 执行流程

1. 接收并校验输入：
2. 读取必要规则：
3. 按固定流程处理：
4. 生成输出：
5. 自检格式、边界和禁忌项。

## 4. 输出契约

最终输出使用 `assets/output-template.md` 的结构：

- 标题：
- 必含字段：
- 格式要求：
- 禁止出现：

## 5. 边界与降级

- 信息不足时：
- 输入格式错误时：
- 依赖缺失时：
- 相近但不属于本 Skill 的场景：

## 6. 资源索引

- `references/rules.md`：详细业务规则和判断依据。
- `references/edge-cases.md`：边界场景、反例和失败教训。
- `assets/output-template.md`：默认输出模板。
- `examples/example-01.md`：合格样例。
- `evals/evals.json`：复测题目与期望结果。

## 7. 示例

参见 `examples/example-01.md`。
