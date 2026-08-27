[English](README.md) | [简体中文](README.zh-CN.md)

# Learn by Stories（Agent Skill）

一个可移植的 [Agent Skill](https://agentskills.io)，把抽象知识转化为具体、可记忆的心智模型——通过精炼的故事、真实案例、模拟情境、类比、因果链和记忆锚点。

> **看到发生了什么 → 注意到问题 → 理解为什么 → 映射回理论。**
> 故事建立直觉；理论决定结论。

## 它能做什么

- 用具体情境解释抽象的机制、因果链、政策和理论。
- 保留原始知识结构、事实和结论。
- 适用于**任何学科领域和任何学习者**——记忆锚点从学习者身上发现，而非硬编码。

## 目录结构

```
learn-by-stories/
├── SKILL.md                   # 元数据 + 核心指令
├── references/
│   ├── concept-mapping.md     # 概念库与因果链指南
│   ├── interest-anchors.md    # 学习者锚点方法与示例
│   ├── self-check.md          # 最终 10 点自检清单
│   └── worked-examples.md     # 完整示例集
├── README.md                  # 英文说明
└── README.zh-CN.md            # 本文件（中文）
```

## 安装

把 `learn-by-stories/` 文件夹复制到你的 Agent 所期望的技能目录。根据你的环境选择相应位置：

| 环境                     | 目录                                       |
|--------------------------|--------------------------------------------|
| VS Code / GitHub Copilot | `.agents/skills/learn-by-stories/`         |
| Claude Code（项目级）    | `.claude/skills/learn-by-stories/`         |
| Claude Code（全局）      | `~/.claude/skills/learn-by-stories/`       |
| Claude.ai / Claude API   | 上传 `SKILL.md`（连同 references）         |

在 Claude Code 中，你也可以注册一个市场并安装：

```
/plugin marketplace add <你的仓库地址>
```

## 使用

安装后，在提示词中提及学习材料即可。当匹配到 `description` 时，Agent 会激活该技能。例如：

> "用故事的方式给我讲清楚 [某抽象概念]，保留原结论。"

## 许可证

参见 `SKILL.md` frontmatter 中的 `license` 字段（默认：Apache-2.0）。如想使用其他许可证，可自行修改。
