[English](README.md) | [简体中文](README.zh-CN.md)

# Learn by Stories (Agent Skill)

A portable [Agent Skill](https://agentskills.io) that turns abstract knowledge
into concrete, memorable mental models — using concise stories, real cases,
simulations, analogies, causal chains, and memory anchors.

> **See what happens → notice the problem → understand why → map it back to
> theory.** Stories establish intuition; theory determines the conclusion.

## What it does

- Explains abstract mechanisms, causal chains, policies, and theories through
  concrete scenarios.
- Preserves the original knowledge structure, facts, and conclusions.
- Works for **any subject domain and any learner** — memory anchors are
  discovered from the learner, not hard-coded.

## Structure

```
learn-by-stories/
├── SKILL.md                   # metadata + core instructions
├── references/
│   ├── concept-mapping.md     # concept library & causal-chain guidance
│   ├── interest-anchors.md    # learner-anchor method & examples
│   ├── self-check.md          # final 10-point self-check
│   └── worked-examples.md     # full worked patterns
├── README.md                  # this file (English)
└── README.zh-CN.md            # Chinese version
```

## Installation

Copy the `learn-by-stories/` folder into the skills directory expected by your
agent. Choose the location that matches your environment:

| Environment                  | Directory                                  |
|------------------------------|--------------------------------------------|
| VS Code / GitHub Copilot     | `.agents/skills/learn-by-stories/`         |
| Claude Code (project)        | `.claude/skills/learn-by-stories/`         |
| Claude Code (global)         | `~/.claude/skills/learn-by-stories/`       |
| Claude.ai / Claude API       | upload `SKILL.md` (plus references)        |

In Claude Code, you can also register a marketplace and install:

```
/plugin marketplace add <your-repo-url>
```

## Usage

Once installed, mention the learning material in your prompt. The agent
activates the skill when it matches the `description`. For example:

> "用故事的方式给我讲清楚 [某抽象概念]，保留原结论。"

## License

See the `license` field in `SKILL.md` frontmatter (default: Apache-2.0). Change
it if you prefer a different license.
