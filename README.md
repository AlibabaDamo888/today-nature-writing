# today-nature-writing

```yaml
skill: nature-writing
repo: https://github.com/AlibabaDamo888/today-nature-writing
for: Today (todayai.cn) local skill
category: academic
what: "按作者已有证据起草或重构论文：章节、论证、首投材料；没有证据的部分它会追问而不是编。"
use_when:
  - "起草/重构论文的某章节（引言、方法、结果、讨论）"
  - "把零散结果整理成论证链"
  - "准备首次投稿的 cover letter 等材料"
not_for:
  - "只是润色英文（用 nature-polishing）"
  - "把数据变成图表（用 nature-figure）"
triggers:
  - "帮我写论文"
  - "这段讨论怎么组织"
  - "论文初稿怎么写"
skill_path: ~/.today/skills/user/nature-writing/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-nature-writing.git ~/.today/skills/user/nature-writing
commands:
  - "读 references/upstream-skill.md 的完整流程（Yuan1z0825/nature-skills）"
input: "目标期刊、研究结果与图表、已有草稿"
output: "初稿或章节改写 + 待补清单"
runtime: "纯提示词（写作/审稿类）；含脚本的子技能只带文档，见 README 实测"
upstream: https://github.com/Yuan1z0825/nature-skills
upstream_stars: "58,491"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)（2026-12-28：58,491 ★ · Apache-2.0）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-nature-writing.git ~/.today/skills/user/nature-writing
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词为主；上游包内 scripts/tests 未搬（只在 references 留原文），本版不运行脚本。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
