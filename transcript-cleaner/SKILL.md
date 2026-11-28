---
name: transcript-cleaner
description: Clean and restructure raw ASR transcripts from videos, podcasts, interviews, and LianMai (连麦) content. Removes filler words, fixes ASR errors, separates speakers, segments by topic, and preserves original meaning and voice. Use when you have a raw transcript that's messy, conversational, or full of filler words, and you want to make it cleaner before feeding it to cangjie-skill or obs-summary-skill.
metadata:
  version: "1.0.0"
  type: "preprocessing"
  upstream: "video-downloader / raw transcript"
  downstream: "cangjie-skill / obs-summary-skill"
---

# transcript-cleaner — 转写稿清洗工具

## 定位

把**原始 ASR 转写稿**清洗成**干净、结构化、可读**的文本，作为 cangjie-skill 或 obs-summary-skill 的输入。

**核心原则：保真优先，精简其次。不重写，不提炼，只清洗。**

## 什么时候用

- ASR 转写稿里有大量口头禅、填充词（嗯、啊、就是说、对吧、然后…）
- 对话体内容，多人说话混在一起，分不清谁在说什么
- 断句混乱、标点缺失、一大坨文本
- 有明显的 ASR 识别错误（同音错字、专有名词错误）
- 开场寒暄、结束道别等无关内容需要去掉
- 要喂给 cangjie-skill / obs-summary-skill 之前

## 清洗程度

默认**轻中度清洗**，可根据内容类型调整：

| 程度 | 适用场景 | 做什么 | 不做什么 |
|------|---------|--------|---------|
| 轻度 | 知识类讲稿、单人讲述 | 去填充词 + 修正 ASR + 补标点 + 分段 | 不删内容，不改措辞 |
| 中度（默认） | 访谈、播客、连麦 | 上面全部 + 角色分离 + 去寒暄 + 话题分段 | 不 paraphrase，不总结 |
| 重度 | 非常口语化的闲聊 | 上面全部 + 合并重复表达 + 去冗余 | 仍保留原话，只删废话 |

**注意：永远不做的事**
- ❌ 不重写、不 paraphrase 说话人的观点
- ❌ 不总结、不提炼（那是下游 skill 的活）
- ❌ 不删掉说话人独特的表达风格
- ❌ 不添加原文没有的内容

## 输入

- 原始转写稿（TXT / SRT / VTT / multimodal_transcript.md）
- 内容类型：单人讲述 / 双人对话 / 多人连麦 / 访谈 / 播客
- 说话人信息（可选，已知的话标注）
- 清洗程度：轻 / 中（默认） / 重

## 输出

```
cleaned_transcript.md
```

### 输出格式

```markdown
---
title: "原始标题"
source_type: video / podcast / interview
speaker_count: 2
speakers:
  - name: "大冰"
    role: "主持人"
  - name: "连麦者"
    role: "提问者"
cleaning_level: medium
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# 内容概览

- **总时长**：XX:XX
- **核心话题**：1-3 句话概括
- **话题分段**：列出主要话题段落和时间点

---

## [00:00 - 03:20] 话题一：XXX

**大冰**：
（大冰说的话，去掉填充词，分段整理）

**连麦者**：
（连麦者说的话）

---

## [03:20 - 08:45] 话题二：XXX

...
```

## 清洗清单（按顺序执行）

### 第 1 步：ASR 错误修正
- 同音错字：根据上下文修正
- 专有名词：人名、地名、术语
- 数字、日期、英文单词
- 明显的断句错误

### 第 2 步：去填充词和口头禅
- 嗯、啊、呃、那个、这个、就是说、你知道吧、对吧、然后、其实、怎么说呢
- 重复的词：然后然后、就是就是
- 语气词保留少量关键的（表示态度的），大部分去掉

### 第 3 步：角色分离（对话体）
- 标记每个说话人
- 同一人的连续说话合并成一段
- 交叉对话整理成回合制
- 不确定是谁说的标注「？」

### 第 4 步：话题分段
- 按话题切换分段
- 每段加时间戳范围
- 每段加简短的话题标题
- 过渡语（"好的我们下一个问题"）可以精简或删除

### 第 5 步：去无关内容
- 开场寒暄、自我介绍
- 广告、推广、求点赞求关注
- 结束道别、感谢语
- 纯技术问题（"喂喂听得到吗"）

### 第 6 步：格式整理
- 补标点符号
- 自然分段（不要一大段）
- 金句或关键表达可以用 **加粗** 标记（可选）
- 保留时间戳，方便回溯原视频

## 对话体特别处理（连麦/访谈/播客）

### 角色标记规则
- 如果能明确识别说话人，用名字或角色标记
- 如果不能，用「说话人 A」「说话人 B」
- 连麦内容默认：「主持人」「连麦者」
- 多人连麦：「主持人」「连麦者 1」「连麦者 2」…

### 问题归类（连麦内容可选）
在「内容概览」里标注：
- 问题类型：情感 / 职场 / 家庭 / 自我成长 / 人际关系 / 其他
- 核心问题：用一句话概括连麦者的问题

## 质量检查

清洗完成后，自问：
1. **意思变了吗？** — 通读一遍，确保没有曲解原意
2. **语气丢了吗？** — 说话人的独特表达风格还在吗
3. **信息少了吗？** — 所有实质性观点和案例都保留了吗
4. **好读了吗？** — 比原稿清晰多少？（目标：清晰度提升 50%+）

## 上下游

```
上游 → 本 skill → 下游

video-downloader / 原始转写稿
    │
    ▼
transcript-cleaner
    │
    ▼
cangjie-skill / obs-summary-skill
```

清洗是独立的一层，不影响上下游的逻辑。上游产出脏文本，下游吃干净文本。
