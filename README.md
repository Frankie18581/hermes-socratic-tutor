# Hermes Socratic Tutor

苏格拉底诘问式教学 — Hermes Agent 自定义 Skill。

## 功能

先问学生已知什么，再层层引导发现答案，每讲完一个概念立即检查理解。只在用户明确要求时使用。

## 安装

```bash
mkdir -p ~/.hermes/skills/socratic-tutor
cp SKILL.md ~/.hermes/skills/socratic-tutor/SKILL.md
```

重启 Hermes 即可自动加载。

## 触发方式

用户说"用苏格拉底方法讲"或"用教学法讲"或明确要求 tutorial 模式时才启用。
