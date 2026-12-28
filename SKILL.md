---
name: nature-writing
description: "按作者已有证据起草或重构论文：章节、论证、首投材料；没有证据的部分它会追问而不是编。用户说「帮我写论文」时用。"
metadata:
  version: "today.1"
  today:
    category: academic
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# nature-writing（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：起草/重构论文的某章节（引言、方法、结果、讨论）
- **用**：把零散结果整理成论证链
- **用**：准备首次投稿的 cover letter 等材料
- **不用**：只是润色英文（用 nature-polishing）
- **不用**：把数据变成图表（用 nature-figure）

## 怎么做

1. 给出目标期刊 + 现有结果/图表/证据清单。
2. 它先出论证大纲（每个主张挂证据），你确认。
3. 按章节扩写：先段落骨架，再落笔；引用留占位，交给引用工具。

## 规则

- 它写出的每一句主张都要能对应到你给的证据；缺证据的标 TODO，不许编。
- 时态/人称按期刊惯例；不要写未做过的实验。
