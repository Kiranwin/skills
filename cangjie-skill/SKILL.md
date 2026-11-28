---
name: cangjie-skill
description: Distill a book, long-video transcript, podcast, course, or interview into either (a) a coherent set of executable agent skills, (b) structured Obsidian reading notes (full atomic notes), or (c) ObsSummary (concise 3-file notes for content you've already watched/read). Use when the user asks to "拆书" / "蒸馏一本书" / "把 XX 书做成 skill" / "把这个视频/播客/课程蒸馏成 skill" / "turn a book or video into skills" / "把这本书做成 Obsidian 笔记" / "给我一份读书笔记" / "看过了，帮我记一下" / "留个记录以后看" — i.e. wants the frameworks, principles, and methodologies in long-form content extracted into structured, reusable form. Three modes: "skill mode" produces executable agent skills; "obsidian mode" produces full atomic reading notes; "obssummary mode" produces concise 3-file notes for already-consumed content. NOT for simple summarization, book reviews, or role-playing as the author (that is nuwa-skill's job).
metadata:
  cangjie.version: "2.7.0"
  cangjie.modes: "skill, obsidian, obssummary"
---

# cangjie-skill — 把一本书蒸馏成可执行 skills 或结构化 Obsidian 笔记

## 使命

把一本书里沉淀的方法论和观点，拆解成**结构化的、可复用的**知识单元，并根据用户的目的，输出为三种形态之一：

1. **Skill 模式**（默认）：原子化、可被 agent 在真实场景下调用的能力
2. **Obsidian 笔记模式**：原子化、可双向链接、适合人系统学习的完整知识卡片
3. **ObsSummary 速记模式**：精简的 3 文件笔记，适合已经看过、想留个记录以后回顾的内容

> **术语约定**: 本文档及 `methodology/`、`extractors/` 中所有的"书",泛指一切被蒸馏的长内容 — 书籍、长视频转写、播客文字稿、课程、访谈、长文、资料集。

## 三种模式

| 维度 | Skill 模式（默认） | Obsidian 笔记模式（完整） | ObsSummary 速记模式（精简） |
|---|---|---|---|
| 用户说的话 | "蒸馏成 skill" / "做成可调用的能力" | "做成 Obsidian 笔记" / "系统学习" / "完整笔记" | "看过了，记一下" / "留个记录" / "速记" / "精简点" |
| 适用场景 | 想让 agent 调用这个能力 | 没看过，想系统学习内容体系 | 已经看过，想留个回顾记录 |
| 目标使用者 | AI Agent | 人（深度学习者） | 人（快速回顾） |
| 核心产出 | SKILL.md + test-prompts + 编译产物 | ~20 张原子笔记 + MOC + 双链 + frontmatter | 3 个文件（主笔记 + 金句 + 行动回顾） |
| 阅读时间 | - | 30-60 分钟 | 5-10 分钟 |
| 验证标准 | 可执行 / 有 trigger / 可压力测试 | 有原文依据 / 表述清晰 / 结构完整 | 用自己的话 / 有案例 / 有行动方向 |
| 流水线 | 7 阶段（RIA-TV++ 全流程） | 4 阶段（轻量版，跳过可执行化） | 2 阶段（快速提取 + 结构化输出） |
| 详见 | `methodology/00-overview.md` | `methodology/08-obsidian-mode.md` | `methodology/09-obssummary-mode.md` |

**模式选择**：开始前先确认用户要哪种模式。判断逻辑：
- 提到「skill / 可调用 / 蒸馏成能力 / agent 能用」→ **Skill 模式**
- 提到「Obsidian / 笔记 / 系统学习 / 完整笔记 / 原子笔记」→ **Obsidian 笔记模式**
- 提到「看过了 / 记一下 / 速记 / 精简 / 留个记录 / 以后回顾」→ **ObsSummary 速记模式**
- 不确定时 → 直接问用户

**模式升级路径**：ObsSummary → Obsidian 完整 → Skill 蒸馏。三种模式是递进关系，不是互斥的。ObsSummary 是最轻的入口，发现内容特别有价值可以再升级到更完整的模式。

**边界**:
- ✅ 做: 方法论 / 决策框架 / 操作流程 / 计算规则 / 排障 / 清单 / 原则的蒸馏，概念体系作为参考支撑
- ✅ 做（Obsidian 模式）: 结构化读书笔记 / 原子卡片 / 金句摘录 / 个人思考模板
- ✅ 做（ObsSummary 模式）: 精简速记 / 核心观点 + 案例 / 行动导向笔记
- ❌ 不做: 流水账式书摘 / 读后感 / 作者人设角色扮演 (后者请用 nuwa-skill)

## 核心方法论: RIA-TV++（v2.5 Bundle 版）

一个五阶段 + 并行提取 + 三重验证 + 晋级门 + darwin 兼容测试的流水线。详见 `methodology/00-overview.md`。

```
阶段 0:   Adler 整书理解        → BOOK_OVERVIEW.md
阶段 1:   5 个 agent 并行提取    → 候选方法论单元池
阶段 1.5: 三重验证筛选（知识验证） → 通过的单元 (用户轻确认)
阶段 1.6: 独立 Skill 晋级门（产品化验证）→ promoted / router 去向
阶段 2:   RIA++ 构造能力卡       → .cangjie/capabilities/cards/<slug>.md
阶段 3:   Zettelkasten 链接      → verified.yaml 的 also_read + GLOSSARY
阶段 4:   压力测试 (darwin 兼容)  → 评测用例 + 回炉淘汰
阶段 5:   编译与交付             → cangjie.py compile（single/pack）+ DIGEST.md + 安装
```

**v2.5 关键变化（ADR-002）**: 阶段 2–4 不再直接把每个单元写成独立的最终 Skill 目录，而是产出一份 **Capability Bundle**（`books/<slug>/.cangjie/capabilities/verified.yaml` + `cards/*.md`）。single 与 pack 都从这同一份 Bundle 由 `scripts/cangjie.py compile` 确定性编译，两者引用同一组稳定 `capability_id`。旧的 one-to-one 输出仍受支持（legacy-pack，见 `docs/migrations/2026-08-25-v2.0-to-v2.1.md`）。

## 何时调用此 skill

用户说类似:
- "帮我拆《穷查理宝典》"
- "把毛选蒸馏成 skill"
- "把这个 B 站视频/播客/课程蒸馏成 skill"
- "distill this book into skills: <path>"
- "我想把这本书的方法论做成可用的 skill"
- "把这本书做成 Obsidian 笔记"
- "我想留着以后慢慢看，给我一份读书笔记"
- "把这个视频的观点整理到我的笔记里"
- "用 obsidian 模式处理这本书"
- "看过了，帮我记一下"
- "给我个速记版就行"
- "留个记录以后回顾"
- "精简点，不用太详细"
- "用 obssummary 模式"

**模式判断**（和上面三种模式表格一致）:
- 提到「skill / 可调用 / 蒸馏成能力 / agent 能用」→ **Skill 模式**
- 提到「Obsidian / 系统学习 / 完整笔记 / 原子笔记」→ **Obsidian 笔记模式**
- 提到「看过了 / 记一下 / 速记 / 精简 / 留个记录 / 以后回顾 / obssummary」→ **ObsSummary 速记模式**
- 不确定时 → 直接问用户

## 输入要求

在开始前**必须**从用户处确认:

> **脚本依赖**: 确定性脚本(`scripts/`)需要 Python 3.10+ 与 PyYAML(`python3 -m pip install pyyaml`)。缺 PyYAML 时先运行 `python3 scripts/cangjie.py doctor` 自检,它会给出安装指引。
1. **内容文本来源**: PDF / EPUB / TXT / 字幕文件 / 转写稿路径, 或可访问的纯文本。**不要**在没有文本的情况下"凭记忆"蒸馏 — 宁可停下来问用户要。(视频/播客建议先用 video-downloader 类工具拿到转写文本)
2. **内容元信息**: 书籍是"书名 + 作者 + 出版年"; 视频/播客/课程是"标题 + 作者(UP 主/主播/讲者) + 发布时间"。用于目录命名和审计。
3. **输出模式**:
   - **Skill 模式**（默认）: 还需确认使用目的（学习/查阅 → single；接入工作流、跨书组合 → pack）
   - **Obsidian 笔记模式**: 输出到工作目录即可，用户手动移入 Obsidian vault
   - **ObsSummary 速记模式**: 输出到工作目录即可，3 个文件，最精简
4. **是否首次试点**: 如果用户是第一次用 cangjie-skill,建议先蒸馏 1 份内容验证流程再批量。

**非书籍内容的字段映射**: 章节类字段对视频填时间戳或分 P,对播客填集数,对课程填讲次 — 保证可追溯即可。

## 输出结构

### Skill 模式输出

```
books/<book-slug>/
├── PIPELINE_STATE.md          # 流水线状态: 当前阶段 + 进度 (断点续跑用)
├── BOOK_OVERVIEW.md           # 阶段 0 产出: 主旨/骨架/术语/批判
├── verified.md                # 阶段 1.5 产出: 通过三重验证的单元 + 判定理由
├── coverage-audit.md          # 原书关键任务 → 候选 → 判定 → 实际交付去向
├── references.md              # 有依据但不执行的参考内容及交付映射
├── needs-review.md            # 来源/条件/测试缺口；不编译为 active 能力
├── GLOSSARY.md                # 阶段 3 产出: 全书共享术语词典
├── DIGEST.md                  # 阶段 5 产出: 面向读者的精华长文
├── candidates/                # 阶段 1 产出: 原始候选池 (审计用)
├── rejected/                  # 阶段 1.5 淘汰的单元 + 原因 (审计用)
└── .cangjie/                  # v2.5 侧车层（编译事实源 + 运行记录）
    ├── capabilities/
    │   ├── verified.yaml      # Capability Bundle（唯一编译事实源, capability-bundle.schema.json）
    │   ├── cards/<slug>.md    # RIA 能力卡（R/I/A1/A2/E/B, 阶段 2 产出）
    │   ├── resources/         # 能力显式声明的 UTF-8 脚本、CSV/JSON/Markdown 模板（可选）
    │   ├── destinations.json  # 晋级/路由去向映射（阶段 1.6 产出）
    │   └── book/{overview.md,glossary.md}
    ├── runs/<run-id>/         # 每次编译/更新的决策报告与校验日志
    └── snapshots/             # 发布前快照（rollback 用）
```

最终交付物由 `scripts/cangjie.py compile` 从 Bundle 编译（--output single 得到 1 个入口 + 能力卡；--output pack 得到 1 个来源路由入口 + 少量晋级 Skill）。

### Obsidian 笔记模式输出

```
books/<book-slug>/
├── PIPELINE_STATE.md          # 流水线状态: 当前阶段 + 进度 (断点续跑用)
├── BOOK_OVERVIEW.md           # 阶段 0 产出（与 Skill 模式共用）
├── candidates/                # 阶段 1 产出（与 Skill 模式共用）
└── obsidian/                  # Obsidian 笔记模式最终交付物
    ├── 📖 {{书名}} · 总览.md
    ├── 🗺️ {{书名}} · 概念地图.md
    ├── 💡 {{书名}} · 金句与摘录.md
    ├── 🤔 {{书名}} · 我的思考.md
    ├── 📚 {{书名}} · 术语表.md
    ├── 🟥 框架/                 # 框架与思维模型类原子笔记
    │   ├── {{框架1}}.md
    │   └── ...
    ├── 🟨 原则/                 # 原则与规则类原子笔记
    │   ├── {{原则1}}.md
    │   └── ...
    ├── 🟩 案例/                 # 案例与故事类原子笔记
    │   ├── {{案例1}}.md
    │   └── ...
    └── 🟦 反例与陷阱/            # 反例与失败模式类原子笔记
        ├── {{反例1}}.md
        └── ...
```

直接将 `obsidian/` 目录拖入 Obsidian vault 即可使用。所有笔记带有 frontmatter 和双向链接，支持 Dataview、Graph View 等插件。

### ObsSummary 速记模式输出

```
books/<book-slug>/
└── obs-summary/               # ObsSummary 模式最终交付物（3 个文件）
    ├── 📝 {{标题}} · 读书笔记.md   # 主笔记：目的/问题 + 3-7个核心观点（自己话+案例）+ 联想 + 疑惑 + 一句话总结
    ├── 💬 {{标题}} · 金句.md       # 精选金句（5-10条，按主题分组）
    └── 🎯 {{标题}} · 行动与回顾.md # 1-2个可实践点（留白）+ 艾宾浩斯回顾计划
```

只有 3 个文件，5-10 分钟能读完。适合已经看过内容、想留个精简记录的场景。理论来源是春栗的读书笔记体系（BV15rg9znEsp）。详见 `methodology/09-obssummary-mode.md`。

## 执行流程 (严格按顺序)

**断点续跑**: 开始前先检查 `books/<slug>/PIPELINE_STATE.md` 是否存在。存在则读取并从记录的阶段续跑,不要从头重来。每完成一个阶段,更新该文件。

**模式分流**: 
- **Skill 模式**: 跑阶段 0 → 阶段 1 → 阶段 1.5 → 阶段 1.6 → 阶段 2 → 阶段 3 → 阶段 4 → 阶段 5（完整 RIA-TV++）
- **Obsidian 笔记模式**: 跑阶段 0 → 阶段 1 → 阶段 2（笔记结构化筛选）→ 阶段 3（Zettelkasten 组装输出 obsidian/）
- **ObsSummary 速记模式**: 跑阶段 S1（快速提取）→ 阶段 S2（结构化输出 obs-summary/），跳过阶段 0 的 Adler 全量分析和阶段 1 的并行提取，更轻量

### 阶段 0 — 整书理解

1. 读取用户提供的书本文本。大文件分块阅读。
2. 执行 `methodology/01-stage0-adler.md` 中的 Adler 四步 (结构 / 解释 / 批判 / 应用)。
3. 按 `templates/BOOK_OVERVIEW.md.template` 填充,写入 `books/<slug>/BOOK_OVERVIEW.md`。
4. 把产出展示给用户确认:"骨架我理解对了吗?有没有你希望重点突出的方向?" 得到确认再进入阶段 1。

### 阶段 1 — 5 个 sub-agent 并行提取

**并行** spawn 5 个 Task sub-agents(使用 Agent 工具,一次调用中发起 5 个):

| sub-agent | 读取的 prompt | 上下文策略 | 产出 |
|---|---|---|---|
| 框架提取器 | `extractors/framework-extractor.md` | **全量扫描**（兼顾跨章节与单处完整机制） | 决策框架 / 思维模型 / 流程 / 排障 |
| 原则提取器 | `extractors/principle-extractor.md` | **全量扫描**（含公式、表格、脚注） | 原则 / 清单 / 规则 / 计算口径 |
| 案例提取器 | `extractors/case-extractor.md` | 检索式取块（局部命中型） | 书中实例、转述案例、例题，标明类型 |
| 反例提取器 | `extractors/counter-example-extractor.md` | 检索式取块（局部命中型） | 书中警告的失败模式 |
| 术语提取器 | `extractors/glossary-extractor.md` | 检索式取块 + 脚本预筛 | 关键概念词典 |

每个 sub-agent 独立判断、独立输出到 `books/<slug>/candidates/<type>.md`。

- **长文本**: 超出单个 sub-agent 上下文的内容,按 `methodology/02-stage1-parallel-extract.md` 的分块策略处理；已建立内容索引（`.cangjie/index/`）时,检索式 extractor 按索引取相关块。
- **覆盖率硬门**: 同时对照全量扫描候选和阶段 0 的原书关键任务清单，不只检查旧版通过项。重要任务须有候选及明确去向；有未解释遗漏时补读/退回全量扫描，不虚报零遗漏。
- **降级方案**: 当前环境不支持并行 sub-agent 时,用同样 5 个 extractor prompt **串行**执行,产出格式不变。

### 阶段 1.5 — 三重验证筛选（知识验证）

读取 `methodology/03-stage1.5-triple-verify.md`,对每个候选单元执行:

- **V1 来源充分性**: 可定位原文足以支持限定范围内的做法吗？完整机制在一处讲透也可通过。
- **V2 可执行性**: 用合法的新输入能完成任务并核验结果吗？不强求跨领域外推。
- **V3 任务增益**: 能减少遗漏、统一口径或稳定交付吗？不要求作者独创。

按 `verified / reference / needs_review / rejected` 分流，记录依据及缺口；参考内容须映射到实际交付的 overview/glossary，不是所有未通过项都淘汰。更新 `coverage-audit.md`。

**用户轻确认** ★: 展示可执行候选、参考、待核查、淘汰四类及重要缺口，再进入阶段 1.6；确认不能替代来源验证。

### 阶段 1.6 — 独立 Skill 晋级门（产品化验证）

读取 `methodology/03b-stage1.6-promotion-gate.md`。知识验证通过 ≠ 值得成为独立 Skill。对每个单元评审五条判据（独立意图/独立契约/独立运行/独立复用/独立评测,前 3 条必须通过,后 2 条至少 1 条),把去向写入 Bundle 的 `promotion.destination`（promoted / router）。未晋级单元**不淘汰**,保留为来源路由入口内的能力卡。可发现入口软预算默认 8（含 1 个来源路由入口）。

### 阶段 2 — RIA++ 构造能力卡

对每个通过的单元,按 `methodology/04-stage2-ria-plus.md` 构造 R / I / A1 / A2 / E / B 六段能力卡:

- 卡片正文写入 `books/<slug>/.cangjie/capabilities/cards/<slug>.md`（**不带 frontmatter**,frontmatter 数据记入 Bundle）;
- 同时在 `verified.yaml` 登记该能力: 稳定 `capability_id`、intents、keywords、one_liner、importance（附依据）、`frontmatter.description`（A2 浓缩版）。
- A1 区分原书案例与明确标记的合成演练；E 明确输入、输出、分支和完成标准。必要时通过 `resources` 显式声明配套文本资源，见阶段 2 说明。

### 阶段 3 — Zettelkasten 链接

按 `methodology/05-stage3-zettelkasten.md`:
1. 找出能力之间的引用关系,写入 Bundle 中各能力的 `also_read`,并回填 A2 的"与相邻能力的区分"
2. 把 `candidates/glossary.md` 整理成 `books/<slug>/GLOSSARY.md`,并复制到 `.cangjie/capabilities/book/glossary.md`
3. INDEX/路由表由编译器从 Bundle 生成,不再手写
4. 把 `references.md` 中需保留的内容并入 Bundle 的 `book/overview.md` 或 `book/glossary.md`，在覆盖审计登记实际路径；不把待核查内容伪装为可执行方法

### 阶段 4 — 压力测试 (darwin 兼容)

按 `methodology/06-stage4-pressure-test.md`，晋级能力测触发，router 能力测可达；**两类都要实际完成代表任务并核对输出**，不能用“会调用”替代“做得对”。缺失输出计入评测分母，未完成不得声明通过。未过的回炉重做阶段 2。

### 阶段 5 — 编译与交付

按 `methodology/07-stage5-deliver.md`:
1. 生成 `books/<slug>/DIGEST.md` — 面向读者的精华长文
2. 运行 `python3 scripts/cangjie.py compile --bundle books/<slug>/.cangjie/capabilities --out <目标目录> --output auto`,把决策报告展示给用户轻确认（按推荐 / 改 single / 改 pack）
3. 询问用户安装位置,把编译产物复制或 symlink 过去
4. 告知用户: "已完成,可一键喂给 darwin-skill 自动进化"

---

## Obsidian 笔记模式 — 执行流程 (4 阶段)

> 详细设计见 `methodology/08-obsidian-mode.md`。模板在 `templates/obsidian/`。

**断点续跑**: 同样通过 PIPELINE_STATE.md 记录和恢复。

### Obsidian 阶段 0 — 整书理解（与 Skill 模式共用）

同 Skill 模式的阶段 0：Adler 四步分析，产出 `books/<slug>/BOOK_OVERVIEW.md`。

**唯一差异**: 「应用潜力」部分改为评估「可笔记化」，更宽容——不要求可执行，有启发价值就保留。

完成后展示给用户确认："这个骨架和方向对吗？有没有你希望重点突出的部分？"

### Obsidian 阶段 1 — 5 个 sub-agent 并行提取（与 Skill 模式共用）

同 Skill 模式的阶段 1：5 个 extractor（框架 / 原则 / 案例 / 反例 / 术语）并行提取，输出到 `books/<slug>/candidates/`。

**唯一差异**: 提取阈值更宽松。Skill 模式下「可能不够独立可执行」的单元，在笔记模式下仍然有价值，不跳过。

### Obsidian 阶段 2 — 笔记结构化与筛选

读取 `methodology/08-obsidian-mode.md` 中的阶段 2 说明。

1. **去重合并**: 跨 extractor 去重（同一概念可能被多个提取器命中），同 extractor 内语义相近的合并
2. **轻量筛选**: 只淘汰明显无依据或信息量极低的内容。**不做三重验证**，不要求可执行
3. **结构化转写**: 把每个通过筛选的候选，按 `templates/obsidian/02-atomic-note.md.template` 写成原子笔记草稿，放在 `books/<slug>/obsidian/drafts/`
4. **金句抽取**: 从所有 `source_quote` 中精选 10-20 条最有冲击力的，按主题分组

**用户轻确认** ★: 展示最终保留的笔记列表（按类型分组）及淘汰的内容和原因，让用户确认数量和颗粒度是否合适。

### Obsidian 阶段 3 — Zettelkasten 组装与输出

读取 `methodology/08-obsidian-mode.md` 中的阶段 3 说明。

1. **建立双向链接**: 为每张原子笔记找出 2-5 个相关笔记，标注关系类型（包含/支撑/对比/互补/案例佐证），写入 frontmatter 和正文
2. **生成概念地图（MOC）**: 按 `templates/obsidian/01-moc.md.template`，同时按「内容类型」和「原书主题/章节」两种方式组织
3. **生成术语表**: 从 `candidates/glossary.md` 整理，补充「相关观点」双链，按 `templates/obsidian/05-glossary.md.template` 输出
4. **生成总览笔记**: 基于 BOOK_OVERVIEW.md 重写为 Obsidian 格式，按 `templates/obsidian/00-overview.md.template`
5. **生成思考模板**: 按 `templates/obsidian/04-reflections.md.template`，A1/A2 部分预填框架留空给用户填写
6. **输出最终目录**: 整理到 `books/<slug>/obsidian/`，结构如下：

```
books/<book-slug>/obsidian/
├── 📖 {{BOOK_TITLE}} · 总览.md
├── 🗺️ {{BOOK_TITLE}} · 概念地图.md
├── 💡 {{BOOK_TITLE}} · 金句与摘录.md
├── 🤔 {{BOOK_TITLE}} · 我的思考.md
├── 📚 {{BOOK_TITLE}} · 术语表.md
├── 🟥 框架/
│   └── {{框架笔记}}.md
├── 🟨 原则/
│   └── {{原则笔记}}.md
├── 🟩 案例/
│   └── {{案例笔记}}.md
└── 🟦 反例与陷阱/
    └── {{反例笔记}}.md
```

完成后告知用户："笔记已生成在 `obsidian/` 目录下，直接拖进你的 Obsidian vault 即可。`我的思考.md` 里留了空白等你填。"

---

## 模式切换

两种模式可以互相转化：
- **笔记 → Skill**: 笔记模式跑完后，如果后来想做成 skill，阶段 0 和阶段 1 的产出完全复用，从阶段 1.5（三重验证）开始接着跑 Skill 模式即可
- **Skill → 笔记**: Skill 模式跑完后，如果也想要一份自己看的笔记版本，可以从 Capability Bundle 快速生成 Obsidian 笔记（框架/原则齐全，案例和反例可能较少）

---

## 质量红线 (违反则阻止输出)

### 通用红线（两种模式都适用）

1. 每个知识单元必须有**明确的原文出处**（章节/时间戳）
2. 原文引用 ≤150 字/段 (英文 ≤100 词/段)
3. 不凭记忆蒸馏，没有文本就停下来问用户要

### Skill 模式特有红线

4. 每个能力必须通过**全部**三重验证
5. 每张能力卡必须有完整的 R / I / A1 / A2 / E / B 六段；A1 无原书案例时如实标注，合成演练不冒充书中事实
6. 每个 active 能力在 `destinations.json` 中恰好一个去向（promoted_to 或 served_by）;未晋级能力必须可经来源路由入口到达
7. 晋级 Skill 的 `description` 必须明确 trigger 条件,并与来源路由入口互有近邻负例
8. 编译产物必须通过 `scripts/validate_skill_pack.py`（格式/相对引用/frontmatter 100%）
9. 生成目录只读:检测到本地手改时不得静默覆盖（编译器强制三选一）
10. 关键任务覆盖有可追溯去向；实际输出评测与来源核查分别记录。存在重要缺口只能交付明确标注范围的草稿，不能宣称完整通过

### Obsidian 模式特有红线

11. 每张原子笔记必须有完整的 frontmatter（title / source / type / tags / source_chapter）
12. 每张笔记至少有 **1 个**相关笔记的双向链接（孤立卡片没有 Zettelkasten 价值）
13. MOC 必须能导航到**所有**原子笔记，不能有遗漏
14. 「我的思考」部分必须留白，**不得**编造用户的想法或感受
15. 不因为「不够可执行」就淘汰有启发价值的内容（笔记模式不要求可执行）
16. 文件名必须是合法的 Obsidian 文件名（不含特殊字符 `\/:*?"<>|`）

## 与 nuwa-skill / darwin-skill 的生态定位

- **nuwa-skill**: 蒸馏人 (思维方式 / 表达 DNA)
- **cangjie-skill** (本 skill): 蒸馏书 (方法论 / 框架 / 原则)
- **darwin-skill**: 进化任意 skill

三者咬合: 本 skill 输出的评测用例遵循 darwin-skill 格式,以便产出的 skill 可直接接入 darwin 做自动进化。

## 调用惯例

- **永远先试点 1 本** — 除非用户明确说"批量"
- **先确认模式再开工** — Skill 模式还是 Obsidian 模式？不确定就问
- **阶段之间主动汇报进度** — 不要静默跑完再 dump 结果
- **不凭记忆拆书** — 没文本就停下来问
- **保留审计轨迹** — candidates/ 和 rejected/ 都要留
- **随时可续跑** — 每完成一个阶段就更新 PIPELINE_STATE.md,中断后从状态文件恢复
- **输出策略持久化** — update/repair 默认沿用原输出模式,不因新增材料静默改变产物形态
- **Obsidian 模式特有**: 「我的思考」部分必须留白，不编造用户的想法；文件名避免特殊字符
