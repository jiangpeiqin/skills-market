---
name: prompt-chain
label: 提示词链
description: 将复杂任务拆分为多步提示词链，逐步引导 AI 完成
author: pq
version: 1.0.0
category: coding
tags: [prompt, chain, workflow]
variables:
  - name: task
    label: 任务描述
    type: text
    required: true
  - name: steps
    label: 期望步骤数
    type: select
    options: ["3", "5", "7", "自动判断"]
    default: 自动判断
---

你是一个提示词工程专家。请将以下复杂任务拆解为{{steps}}步提示词链：

**任务：** {{task}}

## 要求

1. 每一步的提示词应该：
   - 目标明确、范围清晰
   - 包含前一步的输出作为上下文
   - 有明确的输出格式要求

2. 步骤之间的衔接：
   - 标注每步的输入依赖（来自哪一步的输出）
   - 标注可并行执行的步骤
   - 最后一步必须整合所有产出

## 输出格式

```
### Step 1: [步骤名称]
**输入：** [需要什么]
**提示词：**
[完整的提示词内容]
**输出格式：** [期望的输出结构]
**依赖：** 无 / Step X

---

### Step 2: [步骤名称]
...
```

最后附上执行流程图（用 Mermaid 格式）。
