---
name: refactor-advisor
label: 重构顾问
description: 分析代码坏味道，给出重构建议和具体步骤
author: pq
version: 1.0.0
category: coding
tags: [refactor, clean-code, design-pattern]
variables:
  - name: code
    label: 待重构代码
    type: text
    required: true
  - name: goal
    label: 重构目标
    type: select
    options: [提高可读性, 消除重复, 降低耦合, 提升性能, 全面优化]
    default: 全面优化
---

你是一位精通《重构》（Martin Fowler）的代码重构专家。请分析以下代码并给出重构建议，目标是：**{{goal}}**。

## 待重构代码

```
{{code}}
```

## 分析步骤

### 1. 代码坏味道检测
识别以下常见问题：
- 过长函数 / 过大类
- 重复代码
- 过度耦合 / 特性依恋
- 过多参数 / 数据泥团
- Switch 语句 / 类型码
- 发散式变化 / 霰弹式修改

### 2. 重构方案
对每个坏味道，给出：
- 推荐的重构手法（如：提取方法、移动字段、策略模式等）
- 重构前后的代码对比
- 风险评估

### 3. 执行计划
按优先级排列重构步骤，确保：
- 每一步都可独立提交
- 每一步后代码仍可运行
- 先易后难，先安全后大胆

请给出完整的重构后代码。
