---
name: obs-summary-skill
description: Turn a book, video transcript, podcast, or article into 3 concise Obsidian notes for personal review. Use when user says "看过了帮我记一下" / "留个记录以后看" / "速记" / "精简笔记" / "读书笔记" / "整理一下" — i.e. they've already consumed the content and want a lightweight, structured summary they can revisit. NOT for deep systematic study (use cangjie-skill obsidian mode) or executable skill distillation (use cangjie-skill skill mode).
metadata:
  version: "1.0.0"
  based-on: "cangjie-skill v2.7.0 ObsSummary mode"
---

# obs-summary-skill — 内容速记 · 3 文件 Obsidian 笔记

## 定位

给**已经看过**的内容（书/视频/播客/文章）做一份精简的结构化笔记，留着以后回顾。

只有 3 个文件，5-10 分钟能读完。重点是：抓住精华 + 留下思考 + 知道怎么用。

> 理论来源：春栗的Bookclub 读书笔记体系（BV15rg9znEsp）
> 完整体系：本 skill 是 cangjie-skill 的轻量子集。需要系统学习用 cangjie-skill 的 Obsidian 完整模式，需要蒸馏能力用 cangjie-skill 的 Skill 模式。

## 什么时候用

用户说类似：
- "看过了，帮我记一下"
- "留个记录以后回顾"
- "给我个速记版就行"
- "精简点，不用太详细"
- "整理一下这个视频/书的要点"
- "读书笔记"
- "用 obs-summary 模式"

**判断**：内容是用户已经看过/听过的，目的是留个精简记录 → **用本 skill**

**不用本 skill 的情况**：
- 用户想系统学习、要完整的原子笔记体系 → 用 cangjie-skill · Obsidian 模式
- 用户想蒸馏成 agent 可调用的能力 → 用 cangjie-skill · Skill 模式

## 输入要求

开始前确认：
1. **内容文本来源**：TXT / 字幕文件 / 转写稿 / 文章正文路径
2. **内容元信息**：标题 + 作者（UP主/主播/作者）+ 类型（书/视频/播客/文章）
3. **目的类型**：实用类（即看即用）还是沉淀类（积累知识）——可选，不确定就默认沉淀类

## 输出结构

```
obs-summary/
├── 📝 {{标题}} · 读书笔记.md   # 主笔记：目的 + 3-7个核心观点（自己话+案例）+ 联想 + 疑惑 + 一句话总结
├── 💬 {{标题}} · 金句.md       # 精选金句（5-10条，按主题分组）
└── 🎯 {{标题}} · 行动与回顾.md # 1-2个可实践点（留白）+ 艾宾浩斯回顾计划
```

直接拖进 Obsidian vault 即可。所有文件带 frontmatter 和双向链接。

## frontmatter 规范

```yaml
---
title: "..."
author: "..."
type: book-summary / quotes / action
source_type: book / video / podcast / article
status: #📥/已整理
tags: [book, 主题标签]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## 执行流程（2 步）

### 第 1 步：快速提取

从内容里提取：

| 提取项 | 数量 | 要求 |
|--------|------|------|
| 核心观点 | 3-7 个 | 用自己的话重述，不照搬原文 |
| 配套案例 | 每个观点 1 个 | 选最有冲击力的，不求全 |
| 金句 | 5-10 条 | 精选，宁缺毋滥 |
| 联想启发 | 2-3 条方向 | 给用户留白，不替用户想 |
| 疑惑 | 1-3 个 | 内容里没讲清的、想深入的 |

**标记思维工具**（参考春栗的方法）：
- ⭐ 重要概念/观点/理论
- EG 好的案例
- 💡 联想/灵感/启发
- ❓ 疑惑/没读懂
- _划线_ 金句/精彩表达

### 第 2 步：结构化输出

按模板生成 3 个文件。模板在 `templates/` 目录下。

**主笔记（读书笔记）结构**：
1. 基本信息（frontmatter）
2. 🎯 目的 + 核心问题
3. 💡 核心观点（3-7 个，每个：标题 + 自己话重述 + 1 个案例）
4. 🔗 我的联想与启发（留白为主）
5. ❓ 疑惑与待探索
6. 📝 一句话总结
7. 双向链接到金句和行动

**金句笔记结构**：
1. 按主题分组（2-3 组）
2. 每组 2-4 条金句
3. 🌟 最触动我的三句（留白给用户填理由）
4. 双向链接到主笔记对应观点

**行动与回顾笔记结构**：
1. 🚀 可实践的点（1-2 个，留白待填）
2. 📅 回顾计划（1周/2周/1月/3月，艾宾浩斯）
3. 💎 保底收获（留白）

## 质量红线（3 道）

1. **能用自己的话说清吗？** — 不是照搬原文，而是重新表述。遮住原文能说清每个观点。
2. **每个观点有对应的案例吗？** — 抽象观点必须配具体例子才记得住。
3. **有明确的行动方向吗？** — 看完知道"接下来可以做什么"，至少有 1-2 个可尝试的方向。

## 模式升级路径

```
obs-summary-skill（速记，3个文件）
    │  发现内容太有价值了
    │  想要更系统的梳理
    ▼
cangjie-skill · Obsidian 模式（~20张原子笔记）
    │  发现里面的能力很有用
    │  想让 agent 也能调用
    ▼
cangjie-skill · Skill 模式（蒸馏成可执行能力）
```

三种模式递进，不是互斥。obs-summary 是最轻的入口。

## 模板

- `templates/00-summary-note.md.template` — 主笔记模板
- `templates/01-quotes.md.template` — 金句模板
- `templates/02-action-review.md.template` — 行动与回顾模板
