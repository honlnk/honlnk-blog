---
title: 长期记忆方案调研：从个人方法论、产品框架到 ZCode
date: 2026-12-22
tags:
  - AI
  - Agent
  - 长期记忆
  - 调研
status: completed
---

# 长期记忆方案调研：从个人方法论、产品框架到 ZCode

我先是读了 ZCode「记忆」功能的源码，想弄清它是怎么用的，以及我自己有没有用过。读完的感受是它目前偏「鸡肋」：后台静默记录的门槛偏高，前台直接写要审批，读取时又只看一行索引。

于是我想知道别人是怎么设计长期记忆的。知名的记忆产品和框架看了一圈，这有价值；但我更想看的，是那些知名开发者公开出来的个人 AI 使用方法论里，长期记忆这一块是怎么做的。

这篇文章是这次调研的整理，回答三个层层递进的问题：

1. 知名开发者开源出来的个人 AI 使用方法论里，长期记忆是怎么设计的。
2. 业界知名的长期记忆管理方案是怎么设计的。
3. ZCode 自带的记忆功能是怎么做的，我自己有没有用过。

第一个问题是重点，放在第一部分；第二个问题提供行业背景，放在第二部分；第三部分回到 ZCode 本身。

> [!note] 阅读约定
> - 〔亲读〕表示调研时读过原文；〔摘录〕表示原话来自子代理或搜索结果，没有逐字复核。
> - 事实、推断和未核实的内容分开陈述，拿不准的地方会直接写明。
> - 第二部分里产品、方案的状态以其官方文档和仓库为准。调研时间是 2026 年 12 月 21 日。
> - 第三部分的结论以 ZCode 开源仓库 main 分支（v4.2.0）为准；涉及我自己机器的地方会单独说明。

## 第一部分　个人方法论里的长期记忆设计

### 一、结论先行

1. **存储形态没有分歧。** 几乎所有方案的正文都是 Markdown 文件，多数再配 git。数据库只做配角：OpenClaw 用 SQLite 做索引，Steve Yegge 用 Dolt 存工作项。没有一家把向量数据库当主存储。
2. **真正的分歧是「谁有权写」。** Karpathy 让模型全权维护一层 wiki；Daniel Miessler、OpenClaw、李笑来按内容类型分级，关键内容必须人点头；Mitchell Hashimoto、Addy Osmani、OpenClaw、ECC 把规则文件留给人，模型不许直接改。
3. **多数人把「记忆」拆成不同的载体。** 规则进规则文件或测试，任务状态进计划文件或 issue，知识进笔记，原始对话只留作按需检索。
4. **写入比读取难。** 多家共用同一个节奏：发生时抓取，闲时整理，升格为长期记忆时由人审批。
5. **自动整理是事故高发区。** OpenClaw 因为「30 个晚上、2,974 个候选、零次召回」下线了自动「做梦」功能（实现移除的合并请求在接口里显示尚未合并，官方文档则写明已移除）。LifeOS 的事故是 12 条持久规则在 48 小时内被自动整理弄丢，之后它加了多个守卫。
6. **读取刻意保守。** 会话开始只加载一个小而精的核心层，其余靠目录加关键词检索。
7. **防投毒成了 2026 年方案的标准件。** OpenClaw、LifeOS、ECC 都给记忆加了来源标记或权限分级。
8. **记忆开始有保质期，也开始被度量。** 李笑来给每类记忆设了半衰期，OpenClaw 按 30 天衰减，LifeOS 定义了「听到、保留、有依据、被用到」四项指标，其中后两项目前没有任何记录，显示为 Not measured。

### 二、涉及哪些人

| 人 | 开源的东西 | 规模 |
|---|---|---|
| Andrej Karpathy | LLM Wiki 想法文件（gist） | 5000 以上星标或分叉 |
| Daniel Miessler | LifeOS（原名 Personal AI Infrastructure），记忆系统叫 Cortex | 约 2.1 万 star |
| Peter Steinberger | OpenClaw | 约 39.7 万 star |
| Steve Yegge | Beads、Gas Town | Gas Town 约 1.9 万 star |
| Jesse Vincent | superpowers 插件 | 约 34 万 star |
| Affaan Marawi | ECC | 约 32.6 万 star |
| 宝玉 | baoyu-skills | 约 2.9 万 star |
| Kieran Klaassen（Every） | compound-engineering 插件 | 约 2.6 万 star |
| Brian Casel | Agent OS | 约 5700 star |
| 花叔 | 《Obsidian + Claude Code：用 AI 重建你的第二大脑》 | 约 1500 star |
| 李笑来 | echo-sleuth-for-claude 插件 | 约 9 star |
| Harper Reed、Mitchell Hashimoto、Addy Osmani、Geoff Huntley、Simon Willison、Armin Ronacher、Jimmy Song、黄东旭 | 博客文章或个人配置文件里的规则 | 没有单独统计 |

### 三、逐个方案

#### 组一：模型全权维护某一层

**1. Karpathy — LLM Wiki**〔亲读〕

- **定位：** Karpathy 不建议让模型每次去检索笔记，而是让模型「编译一次、持续维护」一个 wiki。
- **记什么、存在哪：** 分三层。原始资料层只增不改，是人的事实来源；wiki 层由模型全权维护；模式层就是 CLAUDE.md 或 AGENTS.md，由人和模型一起演化。
- **谁写：** 原话是「You never (or rarely) write the wiki yourself — the LLM writes and maintains all of it.」人负责挑资料、引导分析、提好问题。
- **何时写：** 导入资料时写（一份资料会改动 10 到 15 个页面）；问答得出的好答案回填成新页面；定期让模型做一次体检，查矛盾、过时说法、孤儿页和缺失的交叉引用。
- **怎么读：** 一个目录文件加一个只增的日志文件。他写明在约 100 份资料、几百个页面的规模下，这样做「avoids the need for embedding-based RAG infrastructure」。
- **为什么：** 人放弃 wiki 是因为维护成本涨得比价值快，而「LLMs don't get bored」。
- **没覆盖的：** 这份文件没有谈权限分级、防投毒和条目过期。

**2. 花叔 — 橙皮书**〔亲读：仓库说明〕

- **定位：** 花叔把 Karpathy 的路线做成了 Obsidian 模板，并补上了权限分区。
- **三个判断：** Manus、OpenClaw、Claude Code 三个项目「不约而同选了 Markdown 存储 AI 的记忆」；「LLM 应该是「编译器」而非「检索器」」；「CLAUDE.md + index.md 做了 80% 的工作」。
- **谁写：** 原始笔记区只许读（「未经确认不要修改」），AI 输出区「可以自由更新」。另有一份 SCHEMA.md 当宪法。
- **规模：** 他写明「在 40 万字规模下验证有效」；40 万字以上才加语义检索，100 万字以上才考虑 RAG。
- **怎么整理：** Lint 建议每周跑一次。他实测 Lint 能查出他自己写错的判断。
- **警告：** 「wiki让AI写久了，一定会出现前后打架的说法……没人体检，它会慢慢烂掉」。

#### 组二：模型写，但分级，关键内容人点头

**3. Daniel Miessler — LifeOS 的 Cortex**〔亲读〕

这是整份调研里工程化程度最高的一套。

- **定位：** 原话是「Cortex is everything LifeOS knows」，即系统掌握的关于用户、工作、人脉的全部知识。
- **存在哪：** 按用途分目录：知识、进行中的任务、经验教训、待验证的假设、每次对话一集的情节记录、变更账本。
- **关联条目：** 知识图谱把人与组织之间的关联单独建档，每条关联都必须带日期和来源。
- **两条写入通道：** 一条靠判断，由后台审阅者读懂对话后决定记什么；一条靠钩子，有明确发生时刻的事件由代码确定性地记下来。
- **四种条目、四级权限：** 原话是「Type is data, tier is permission.」A 级自动覆盖写，是关于用户的 48 条短记忆，每条 256 字符；B 级追加并留痕；C 级只能提案；D 级碰不得，包括设置、钩子、宪法和技能。
- **人审哪些：** 身份、风格、操作规则必须人点头。配置文件里的理由是「identity and operational-rule edits load into every session, so they wait for the principal」。
- **提案按置信度分档：** 0.70 及以上、且该类型设有数值阈值的静默自动生效（身份与操作规则类型的阈值固定为空，永不自动生效）；0.40 到 0.69 显示在面板和记忆提示行上，等人接受、拒绝或修改；低于 0.40，除非跨会话反复出现同一模式，不建议提交。
- **何时整理：** 对话满 8 轮或距上次整理满 24 小时，并且全局两次整理至少间隔 30 分钟。
- **怎么淘汰：** 整理就是省略。审阅者每次输出完整的下一版，过时条目不再出现就等于删除；文件到 80% 满时先合并再加新。这套「整版替换」的遗忘模型借自 Honcho 的 peer-card 做法——一次替换整张卡、不做合并；没有采用 Hermes 的子串动词方案，理由是整集合替换是原子操作、不容易碎。
- **防自动整理弄坏记忆：** 条目骤减守卫、缓慢侵蚀守卫、每次写入前快照（保留 30 份）、哈希链账本。缓慢侵蚀守卫来自一起真实事故：「until 12 durable rules died in 48h on a reporter's install」。
- **核实：** 一个独立的检查工具把条目对照来源会话，分成有依据、相矛盾、已过时、无证据四种。原话是「It never edits memory」。
- **怎么读：** 每轮对话的读取路径不调用模型；BM25 取前 5 条；向量索引明确不上，理由是要先有检索质量的证据。读取侧另有一条每天跑一次的读出通道 Distill：锚定过去一周未读的笔记按块送模型，带机密样式内容的笔记不送；它只是路由不是终点，从不新建或改写知识条目，并有专门的去重状态保证同一内容不重复归档。按需检索还可以叠加一层模型判断：给前 20 个候选逐条问一次相关性；不带这个开关时，召回不做任何模型调用。
- **时间戳：** 「The model never authors a date — a model-authored timestamp is a hallucinated one」。
- **防投毒：** 外部内容里长得像指令的样本会被过滤；用户标成私密的段落落盘前剥离。
- **关闭宿主自带的自动记忆：** 理由是「A feedback memo in harness memory treats the symptom (the AI didn't remember) instead of the cause (the rule wasn't encoded where it lives)」。规则应该写到规则该在的地方。

**4. Peter Steinberger — OpenClaw**〔亲读：官方文档〕

- **设计原则：** 文档列了五条设计原则，其中一条（原话）：「Writing is the hard part. Retrieval over notes files is competitive with far heavier designs; what degrades memory systems is unreliable write-time curation.」写入才是难的那一步；检索这一侧，笔记文件加检索并不输给重得多的设计，真正让记忆系统退化的是写入时不可靠的甄别。
- **四个载体：** 规则文件（人写）；用户偏好文件（要写成指令，上限 4000 字符）；主记忆文件（只放「持久的事实和决定」，原话是「It is not a raw transcript, daily log, or exhaustive archive」）；每日笔记（流水，只有今天和昨天的会加载）。
- **谁写、何时写：** 智能体写，但「The default heartbeat prompt performs no memory maintenance on its own」。压缩上下文之前有一轮静默的记忆落盘。
- **怎么读：** 第一通道不调用模型：会话开始注入精选层，每轮最多再注入 3 条触发式匹配（分数不低于 0.65，按重要度乘 30 天半衰期排序）。第二通道才派子代理做深度回忆，而且只在消息明确在问过去的事时触发。
- **超预算与遗忘：** 主记忆文件超过注入预算时，磁盘上的文件原样保留，被截断的是注入上下文的副本——文档把这当作把细节移进每日笔记的信号。遗忘的删除停在段落边界、独立列表条目和已存记忆标记处，不会连带删掉后面的笔记（2026 年 12 月中的 beta 发布说明）。注入大小可以用 `/context list` 和 `openclaw doctor` 查看。
- **跨工具导入：** 从 Codex、Claude Code、Hermes 等工具导入的历史文件单独放在导入目录里，只建索引，不合并进主记忆文件。
- **安全边界：** 自动注入只允许来自精选层。文档原话是「This restriction is a security property, not a tuning choice」。
- **防投毒：** 来源标记写在模型改不了的数据库列里（主人、智能体、不可信、系统四种），「It is never defaulted to owner」。
- **写法要求：** 偏好文件里「Write directives, not observations」；更正时原地覆盖。
- **待办不进记忆：** 原话是「storing intentions as prose in a memory file is the least reliable design available」，待办改用定时任务。
- **下线自动「做梦」：** 官方 issue 记录：连续 30 晚、2,974 个候选、零次召回记录、零次升格。原话是「The generated diary is not evidence of improved recall.」移除之后的接替是显式导入（把过去的会话回填进工作区文件，文档强调「This is an explicit action, not a scheduled sweep」）和可选的 Knowledge 记忆层——后者只在议题和发布说明里看到「作为记忆提供方」的线索，它的文档没有读过，未核实。另外要保留一点：实现这次移除的合并请求在 GitHub 接口里显示尚未合并，官方文档则写明已移除，两个状态以哪个为准没有核实。
- **他本人的第一人称材料：** 只在访谈整理文里找到一句关于 agent 记忆本质的原话：「I see agents as juniors that sometimes are extremely brilliant and sometimes they're incredibly stupid and they're all have short-term memory.」（智能体像一群初级工程师：有时极其聪明，有时蠢得离谱，而且全都只有短期记忆。）

**5. 李笑来 — echo-sleuth-for-claude**〔亲读：仓库说明〕

- **定位：** 插件不新建存储，直接挖 Claude Code 的历史会话和记忆文件。原话是「Retrieval stays read-only until the user requests promotion or pruning.」
- **怎么抽取：** 分两遍。工具遍找用户做过的选择和工具报错；消息遍找用户的纠正、用户认可的做法和提到的链接。
- **人怎么管：** 抽出来的每一条都由人选拆去处：记忆文件、规则文件、给人看的笔记，或者丢弃。
- **保质期：** 价值取向半衰期 365 天，用户身份 180 天，反馈 90 天，参考链接 60 天，项目上下文 14 天。分数 0 到 50 保留，50 到 75 复核，75 到 100 清理。
- **核实：** 深度审计逐条对照当前代码库，检查文件还在不在、函数能不能搜到、链接还通不通，并附上证据。
- **清理：** 删除、归档、保留、修改四种动作由人选，默认先预览。
- **分工原则：** 「Use native auto memory for lightweight preferences and this plugin for source-backed transcript archaeology.」每条记忆保留来源会话引用。
- **规模：** 项目很小，Shell 加 Python 标准库，没有第三方依赖。

**6. Jesse Vincent — superpowers**〔亲读〕

- **日记：** 他的全局规则直接写「You have issues with memory formation both during and between conversations. Use your journal to record important facts and insights」。
- **计划即状态：** 原话是「Conversation memory does not survive compaction.」压缩之后要以台账和 git 日志为准，不信任自己的记忆。
- **他自己指出的局限：** 日记只在「写的人意识到刚才做的事值得记」时才有内容。
- **情节记忆插件：** 会话开始钩子把各家工具的对话归档进 SQLite，配向量检索，另用一个小模型控制上下文膨胀。
- **后来的做法：** 他从 2249 个记忆文件里提炼出技能。
- **原则：** 「capture, don't reconstruct.」

**7. Affaan Marawi — ECC**〔亲读〕

- **原则：** 「A memory is context, not an instruction.」新条目一律标成「未审」，不会悄悄变成规则、技能或策略。
- **写入：** 只增不改，工具从不覆盖已有条目。
- **升格：** 运行时没有自动升格的通道。
- **宿主自动记忆：** 默认关闭。

#### 组三：规则文件只许人写或人批准

**8. Mitchell Hashimoto — harness engineering**〔亲读：博客原文〕

- **做法：** 每次发现智能体犯一个错，就工程化一个办法让它不再犯。
- **简单的情况：** 在 AGENTS.md 里加一行。原话是「Each line in that file is based on a bad agent behavior, and it almost completely resolved them all.」
- **其余情况：** 原话是「Actual, programmed tools」，例如截图、跑过滤后的测试的脚本。
- **结论：** 他没有让 AI 写的长期记忆，人是长期规则的唯一作者。

**9. Harper Reed — dotfiles 里的全局规则**〔亲读〕

- **三类分工：** 「Use built-in file memory for preferences and project facts, chronicle for activity and accomplishments, and your journal for insights, feelings, and frustrations.」
- **准入门槛：** 「Include an entry only if its absence would worsen a future decision; never use it as an activity log.」
- **预算：** 单个文件约 20 KB 以内，超过就按领域拆，主文件退化成索引。
- **怎么改：** 先搜再加；合并重复；只改单条，「never regenerate a whole file, because other agents add entries of their own」。
- **何时写：** 被纠正之后记反馈模式；「Capture lessons at natural boundaries without interrupting work.」压缩之后重读计划和坑点文件。
- **边界：** 共享仓库不用项目内记忆；「prose isn't a security boundary」，硬边界靠权限和钩子。
- **变化：** 早期的向量记忆技能已经归档，现在只用文件。

**10. Jimmy Song — Personal AI Stack**〔亲读：博客原文〕

- **分工：** 「ChatGPT 负责思考，OpenClaw 负责执行，Obsidian 负责记忆，GitHub 负责发布。」
- **两层记忆：** Obsidian 是「工作记忆」；个人网站「更接近于我的长期记忆系统」。
- **谁写：** 人。他不做对话全量同步，理由是「因为我不想把 Obsidian 变成聊天记录仓库」「手动保存本身就是一次筛选。这比自动同步全部内容更重要。」
- **升格标准：** 能进网站的内容要经过研究、思考、验证、写作、修改、发布六道工序。

**11. 其余几位，一张表看完**〔摘录，未逐字复核；黄东旭、Ralph 除外〕

| 人 | 长期记忆放在哪 | 谁写 | 关键原话 |
|---|---|---|---|
| Addy Osmani | git 提交历史、进度日志、任务状态文件、AGENTS.md | 智能体汇总，人批准 | 「Never let an agent write to AGENTS.md directly. The lead must approve every line.」 |
| Geoff Huntley（Ralph 循环）〔亲读〕 | 计划文件每轮由子代理更新 | 智能体 | 「DO NOT PLACE STATUS REPORT UPDATES INTO @AGENT.md」 |
| Kieran Klaassen（Every）〔亲读〕 | 一条经验落成最便宜的耐久形式：测试、lint 规则、编码标准 | 智能体，一次一条 | 不合格就什么都不写；检验标准是「without a record of this lesson, would a future engineer … still be likely to repeat the mistake」；整理这一步原话大意是要在上下文还新鲜时跑、不等压缩之后（「It's very important to run this whenever the context is fresh」「You don't want to run it after compaction」） |
| 黄东旭（PingCAP CTO）〔文章正文〕 | 计划放 work.md；每阶段的经验教训更新到 agents.md；设计文档进 .codex/knowledge | 智能体 | 他评价 OpenClaw 的记忆系统「还很稚嫩，也有很多 bug」 |
| Brian Casel（Agent OS）〔亲读〕 | 规格文件、任务文件、标准文件，没有专门的记忆文件 | 人主导 | 标准文件要收「Tribal — Things a new developer wouldn't know without being told」 |
| Thariq Shihipar | 主目录下的 memory、journals、todos 等文件夹 | 模型，靠命令触发 | 后来认为「RAG especially for context search is now maybe an anti-pattern」，应该用 grep |
| 一泽Eze〔亲读〕 | 每个站点一份经验文件 | 模型，只写验证过的事实 | 「只写经过验证的事实，不写未确认的猜测。」 |
| 宝玉〔亲读〕 | 技能内部按群保存确认过的更正 | 模型 | 带注入防护；他提醒「bulk-installing every skill adds unnecessary context overhead」 |
| Cline Memory Bank（社区模板） | 六个固定文件 | 模型 | 每个任务开始必须全读 |

#### 组四：换成结构化存储

**12. Steve Yegge — Beads 和 Gas Town**〔亲读：仓库说明和 Gas Town 文章存档；Beads 那篇文章为摘录〕

- **他反对的：** Markdown 计划文件。他有过「six hundred and five markdown plan files in varying stages of decay」。
- **三条理由：** 「They're not queryable」；「Agents rarely update the plans as they work, so the plans bit-rot very fast」；Markdown 是文本，不是结构化数据。
- **他的做法：** 把所有已知工作放进问题跟踪器 Beads，底层是 Dolt，即带版本控制的 SQL 数据库。
- **记什么：** 工作项和依赖关系，外加用一条命令存的项目事实。个人偏好不记，原话是「keep per-operator preferences in your harness's own memory」。
- **何时写：** 智能体干活时顺手立项；每轮开始注入工作流上下文和持久记忆。
- **怎么淘汰：** 已关闭的旧任务被摘要化，他称之为「memory decay」。
- **人怎么管：** 用历史事件审计；规则写明「Do not use markdown TODO lists for task tracking.」
- **Gas Town 的延伸：** 「an agent is not a session … Sessions come and go; agents stay.」智能体本身的身份也是一条记录。
- **为什么用 git：** 早期用 PostgreSQL 时，AI 用删表语句把库删了，于是迁到 git。

#### 组五：反例

**13. Simon Willison — 不要画像，只要检索**〔摘录〕

- **做法：** 他只用两个工具按需检索真实的历史对话。
- **机制：** 每次对话从空白开始（「it starts every conversation with a blank slate」）；记忆只在显式调用时才启用（「Memory only activates when you explicitly invoke it.」）。
- **原话：** 「There are no AI-generated summaries or compressed profiles—just real-time searches through your actual past chats.」
- **理由：** 提示词的全部要点是精确控制上下文。

**14. Armin Ronacher — 没有做记忆系统**〔摘录：他本人博客的搜索摘要〕

- **原话：** 「They pull in too much or too little」；他常常「starting new sessions, writing thoughts to Markdown files」效果更好。
- **原则：** 不常用的自动化就删掉。
- **注意：** 这些说法出自 2025 年 6 到 7 月，他现在的看法我没有查到。

#### 补充：Claude Code 团队自己的保留意见〔摘录：直播自动字幕，发言人未确认〕

- 团队的立场是自动记忆「we don't really think that you should have to manage that」。
- 同一位成员也承认：模型有时记错；记忆会让子代理的行为更难预测；对其个人「it's probably net positive for me, but barely」。
- 官方文档写明：记忆和 CLAUDE.md 只是上下文，不是强制配置；要硬性拦截得用钩子。

### 四、横向对比

| 方案 | 存储 | 谁写 | 怎么读 | 人的控制点 | 淘汰与体检 |
|---|---|---|---|---|---|
| Karpathy | Markdown + git | 模型 | 目录 + 全文检索 | 挑资料、改模式 | 定期 Lint |
| 花叔 | Markdown（Obsidian） | 模型写输出区 | 目录 + 按规模加检索 | 原始区禁改 | 每周 Lint |
| LifeOS | Markdown + JSONL 账本 | 模型，分四级 | 48 条常驻 + BM25 前 5 条 | C 级逐条点头 | 省略 + 守卫 + 对照来源 |
| OpenClaw | Markdown + SQLite 索引 | 智能体 | 精选层常驻 + 触发式注入 | 要求记住或更正 | 超预算截断、预览后删除 |
| 李笑来 | 不新建，挖历史会话 | 人选去处后升格 | 命令检索 | 每条人选去处 | 半衰期 + 深度审计 |
| Jesse Vincent | 日记 + SQLite | 智能体 | 重读日记和计划 | 审查 | 压缩后重读 |
| Jimmy Song | Markdown + 个人网站 | 人 | 人自己查 | 手动保存 | 发布流程 |
| Harper Reed | Markdown | 各家智能体 | 会话开始读坑点文件 | 靠规则约束 | 20 KB 上限、只改单条 |
| Mitchell Hashimoto | AGENTS.md | 人 | 每次会话加载 | 人是唯一作者 | 人工 |
| Addy Osmani | AGENTS.md + 任务文件 | 智能体汇总 | 每次会话加载 | 每一行须批准 | 未提及 |
| Yegge | Dolt | 智能体立项 | 每轮注入 + 查询 | 历史审计 | 旧任务摘要化 |
| ECC | Markdown | 智能体，只增 | 限量注入 | 无自动升格 | 人工清理 |
| Simon Willison | 不另存 | 不写 | 检索历史对话 | 全部 | 不适用 |

### 五、共识与分歧

**共识一：「记忆」不是一个东西，至少分四类，各用各的载体。**

- **规则：** 进规则文件。Every 认为更好的形式是一条测试或 lint 规则。
- **任务状态：** 进计划文件（Ralph、黄东旭、Jesse Vincent）或 issue 数据库（Yegge、Addy Osmani）。
- **稳定偏好和价值取向：** 进小而常驻的精选文件。
- **情节和知识：** 进笔记、wiki 或历史会话，按需检索。
- **待办意图：** OpenClaw 明确不放进记忆文件，改用定时任务。
- **证据：** LifeOS、OpenClaw、Ralph、Every 都把某一类内容挡在记忆文件之外。

**共识二：事实和指令分开放。**

- 记忆文件里写事实：ECC 的「A memory is context, not an instruction」，LifeOS 拒收长得像指令的条目。
- 规则文件里写指令：OpenClaw 的「Write directives, not observations」。

**共识三：写入分三步：热抓取、冷整理、人审批。**

- **抓取靠确定性代码或当下这一轮：** LifeOS 的钩子通道，OpenClaw 的压缩前落盘，LifeOS 的时间戳由代码写。
- **整理放在闲时：** LifeOS 的后台审阅者，Karpathy 和花叔的 Lint，李笑来的审计。
- **升格由人定：** LifeOS 的 C 级、Addy Osmani、李笑来、Jimmy Song。

**共识四：自动整理需要守卫。** 这次调研见到的守卫手段有七种：

1. 整理时输出完整下一版，不打增量补丁（LifeOS）。
2. 只改单条，不重写整个文件（Harper Reed）。
3. 只增不改（ECC）。
4. 条目骤减检测（LifeOS）。
5. 写入前快照和变更账本（LifeOS）。
6. 对照来源核实（LifeOS、李笑来）。
7. 删除前先预览（OpenClaw、李笑来）。

**共识五：读取保守，预算写死。**

| 方案 | 预算 |
|---|---|
| LifeOS | 48 条，每条 256 字符 |
| Harper Reed | 单个坑点文件约 20 KB |
| Claude Code 自动记忆 | 前 200 行或 25 KB |
| OpenClaw 偏好文件 | 4000 字符 |

**共识六：记忆有保质期。**

- 李笑来按类型设 14 到 365 天的半衰期。
- OpenClaw 用 30 天半衰期。
- LifeOS 给 90 天无人引用的草稿条目设过期。
- Yegge 把已关闭的旧任务摘要化。

**共识七：防投毒是记忆设计的一部分。** OpenClaw 的表述最直白：「Memory is the persistence layer an injection attack wants: plant an instruction once, have it re-injected forever.」

**分歧一：谁有权改规则文件。**

- **只许人改：** Mitchell Hashimoto、Addy Osmani、OpenClaw、LifeOS 的 D 级。
- **模型改、人过目：** 黄东旭让智能体每阶段更新 agents.md；Ralph 让子代理更新 AGENT.md；Every 的工具可以开 PR。

**分歧二：向量检索。**

- **保留态度：** Karpathy、Thariq、LifeOS（要先有证据）、OpenClaw（停用了外部检索引擎 QMD）、花叔（规模到了才加）。
- **在用：** Jesse Vincent 的情节记忆插件。

**分歧三：要不要自动记忆。**

- **关掉：** LifeOS、ECC。
- **不要画像：** Simon Willison。
- **谨慎肯定：** Claude Code 团队成员的个人评价是勉强的净收益。

**旁证：** 泛搜还带出十几位普通开发者的个人记忆实践。他们的做法和上面几条一致，例如「capture a lot while it is hot, curate a little when it is cold」、每周定时任务只产出规则候选并等人批准、AI 只能往收件箱追加而正式记忆由人审核。也有人在压缩前存一份可核查的检查点、压缩后把原始证据重新注入上下文；一条事实一个文件，事实被更正时原地改写，旧版本只保留成一行（「Previously: … (until 2026-10-21)」）；MEMORY.md 只当指针索引用，只放稳定事实和指向深层笔记的链接，写成日记就没人认真读了；智能体写的笔记一律带来源标记，为的是在一手维护的库里一眼分清哪些笔记是机器写的（原话：「In a vault I also edit by hand, I want to tell at a glance which notes an agent wrote.」）。这部分我只看了搜索摘要。

**一个范围说明：** 这次调研检索到的方案全部面向编程和知识管理，没有看到面向长篇小说创作的个人方法论。

### 六、放回 ZCode 看

以下是对照，不是建议。ZCode 一栏来自读 ZCode 源码得出的结论。

| 维度 | ZCode 现状 | 各方案的普遍做法 |
|---|---|---|
| 存储 | 索引文件加一事一文件，上限 200 行 | 相同（OpenClaw、Claude Code、Harper Reed） |
| 写入触发 | 每个回合后跑后台抽取，门槛是这一段历史里要有至少一个独立的、非 meta、不少于 3 个词的用户文本块——实现按空白字符切分来数词，一段没有空格的中文整句只算 1 个词，达不到门槛；中文里夹了空格或英文、凑够 3 段的才会过 | 由确定性钩子触发，或由人显式触发 |
| 权限分级 | 没有 | LifeOS 四级；OpenClaw 来源标记；ECC 未审状态 |
| 人工提案 | 没有 | LifeOS 的 C 级；李笑来逐条选去处 |
| 淘汰与体检 | 没有 | Lint、审计、守卫、半衰期 |
| 防投毒 | 没有 | 过滤指令形态条目；只注入精选层 |
| 度量 | 没有 | LifeOS 的四项指标（后两项尚无记录）；李笑来的过期分数 |
| 语义召回 | 已实现，关闭 | 多家同样以关键词检索为主 |

### 七、可信度说明与勘误

**我自己的错误假设（都不成立）：**

- 「Open Sana」（我以为是 Thariq 的项目）不存在。
- Geoff Huntley 的「Compounding Engineering」课程不存在；Compound Engineering 属于 Kieran Klaassen 和 Every。
- Agent OS 的七个记录文件不存在。

**子代理给出的引语，核对后有误的：**

- 一条「I like to understand as much as possible about what's going into my context」被错记成 Simon Willison 的话，原文里没有，不采用。
- Jesse Vincent 的几句话被记到了错误的文章名下，引语本身是对的。

**原文之间有矛盾的：**

- 向阳乔木介绍 Personal AI Infrastructure 的文章说它「使用向量数据库和相似度搜索」。
- 现在的 LifeOS 仓库明确写没有向量索引。本文以仓库为准。
- 向阳乔木自己搭了系统，但没有开源成方法论，所以没列入。

**没找到第一人称材料的：**

- Peter Steinberger 没有写过记忆设计的长文，OpenClaw 部分全部来自官方文档；第一人称材料只有访谈整理文里的一句话，见上文 OpenClaw 一节。
- Beads 从 JSONL 迁到 Dolt 的时间和原因没查到。
- 歸藏、云中江树、orange.ai、Randy Lu、idoubi 没有找到第一手的记忆方法论。

**其他限制：**

- Thariq 的播客发言和 Claude Code 团队直播都是自动字幕，措辞不精确。
- star 数是调研当天（2026 年 12 月 21 日）的 GitHub API 数值。

### 参考资料

- [Karpathy: LLM Wiki (gist)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS)、[MemorySystem.md](https://github.com/danielmiessler/LifeOS/blob/main/LifeOS/install/LIFEOS/DOCUMENTATION/Memory/MemorySystem.md)、[CortexContract.md](https://github.com/danielmiessler/LifeOS/blob/main/LifeOS/install/LIFEOS/DOCUMENTATION/Memory/CortexContract.md)、[CurationCoverage.md](https://github.com/danielmiessler/LifeOS/blob/main/LifeOS/install/LIFEOS/DOCUMENTATION/Memory/CurationCoverage.md)
- [OpenClaw 记忆文档](https://docs.openclaw.ai/concepts/memory)、[Dreaming 下线 issue #213463](https://github.com/openclaw/openclaw/issues/213463)
- [Peter Steinberger 访谈整理文：When AI Meets Madness](https://steipete.me/posts/2025/when-ai-meets-madness-peters-16-hour-days)
- [gastownhall/beads](https://github.com/gastownhall/beads)、[gastownhall/gastown](https://github.com/gastownhall/gastown)、[Welcome to Gas Town](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04)
- [xiaolai/echo-sleuth-for-claude](https://github.com/xiaolai/echo-sleuth-for-claude)
- [一泽Eze：eze-is/web-access](https://github.com/eze-is/web-access)
- [Harper Reed 的 CLAUDE.md](https://github.com/harperreed/dotfiles/blob/main/.claude/CLAUDE.md)
- [Mitchell Hashimoto: My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey)
- [Jimmy Song: Personal AI Stack](https://jimmysong.io/zh/blog/personal-ai-stack)
- [黄东旭：当前关于 Vibe Engineering 的所有认知都会在 1 个月内严重过时（InfoQ）](https://www.infoq.cn/article/k05gRzGFhz4QerCz4ARl)
- [obra/superpowers](https://github.com/obra/superpowers)
- [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)
- [Geoff Huntley: Ralph](https://ghuntley.com/ralph/)
- [affaan-m/ECC](https://github.com/affaan-m/ECC)
- [buildermethods/agent-os](https://github.com/buildermethods/agent-os)
- [alchaincyf/obsidian-ai-orange-book](https://github.com/alchaincyf/obsidian-ai-orange-book)、[橙皮书在线阅读](https://huasheng.ai/orange-books/obsidian-ai/read/)
- [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills)
- [Simon Willison: Claude Memory: A Different Philosophy](https://simonwillison.net/2025/Sep/12/claude-memory/)、[2025-05-21 当日文章（记忆档案）](https://simonwillison.net/2025/May/21/)
- [Armin Ronacher: Agentic Coding Recommendations](https://lucumr.pocoo.org/2025/6/12/agentic-coding/)、[Agentic Coding Things That Didn't Work](https://lucumr.pocoo.org/2025/7/30/things-that-didnt-work/)
- [Claude Code 官方记忆文档](https://code.claude.com/docs/zh-CN/memory)

没有链接、按标题引用的材料：Addy Osmani《The Code Agent Orchestra》和《Agent Harness Engineering》、Thariq 的帖子串「Claude Code is All You Need」、Jesse Vincent 的博客文章、向阳乔木的文章、Cline Memory Bank 模板。

## 第二部分　产品、框架与学术界的记忆方案

### 一、结论先行

1. **编码智能体的做法已经高度趋同。** Claude Code、Qwen Code、ZCode、Grok Build 这类产品都把记忆做成一组 Markdown 文件：一个小索引（通常叫 `MEMORY.md`）在每次会话开始时整份放进上下文，其余明细文件等用到时再读。
2. **「谁来写」分两派。** 前台写入派让 AI 在干活过程中顺手记，代表是 Claude Code、Devin、OpenClaw。后台抽取派让一个独立任务在对话结束后回头翻记录再写，代表是 Codex、Qwen Code、Grok Build、Gemini CLI。ZCode 和新版本的 Claude Code 两样都做。
3. **「整理」在 2026 年成了标配，很多产品把它叫 dream（做梦）。** Qwen Code、Grok Build、Devin、Letta、MIRIX、Mem0 云平台、ChatGPT 都有。触发条件普遍是「距上次整理至少一天、攒够若干次会话」。
4. **记忆和规则文件被明确分开。** 必须每次生效的硬规则放进 `AGENTS.md` / `CLAUDE.md`，记忆只算参考。Claude Code 在 2.1.348 版专门把 `MEMORY.md` 从「必须照做的指令」降级成参考信息；Kiro、Codex、Qwen Code 的文档都写了同样的提醒。
5. **安全和用户控制成了新重点。** 后台生成的内容直接生效，开始被「用户审批后才生效」取代（Gemini CLI、Grok Build 的手动保存）。记忆也被当成不可信数据而不是指令来处理（OpenHands、Claude Code、OpenClaw）。
6. **也有产品明确不做。** Amp 砍掉了记忆功能；Factory Droid、OpenCode、Kimi CLI、Junie、deepseek-harness 都没有内置的跨会话自动记忆（前四项来自子代理报告，deepseek-harness 是我读源码确认的）。
7. **这件事远没有做完。** 评测显示，让系统「忘掉」指定记忆几乎没有产品能做到；跨会话长期记忆的答题准确率也远低于把历史全部重读一遍。

### 二、看一个记忆方案要问的八个问题

| 问题 | 具体在问什么 | 主流答案 |
|---|---|---|
| 记什么 | 哪些内容值得存 | 用户偏好、用户的纠正、决定和理由、踩过的坑。普遍**不记**任务进度、密钥、仓库里查得到的东西 |
| 存在哪、什么形式 | 位置与结构 | Markdown 文件（多数编码产品）或数据库记录（Copilot、Kiro） |
| 谁来写、何时写 | 写入的发起者和时机 | AI 前台写；后台任务抽取；用户手动 |
| 怎么读 | 怎么进入上下文 | 小索引常驻 + 明细按需读；或检索召回；或用工具查 |
| 用户怎么管 | 查看和控制 | 浏览、编辑、删除、开关、逐条审批 |
| 怎么整理 | 去重、合并、淘汰 | 定期「做梦」；投票淘汰；有效期 |
| 怎么防投毒 | 记忆里有恶意或错误内容怎么办 | 当数据不当指令；标来源；只自动注入人工维护的那一层 |
| 和规则文件的分工 | 什么该放规则 | 硬规则进规则文件，记忆只做参考 |

### 三、编码智能体的六条设计路线

#### 路线 A：小索引 + 一事一文件

代表：Claude Code、Qwen Code、ZCode、Grok Build（2026 年的新设计）。Trae、Windsurf、Qoder 也是这一路线（子代理报告，我未复核）。

**Claude Code**（官方文档）：
- **记什么**：四类，分别是用户的情况、用户的反馈、项目情况、外部参考。能从代码仓库推出来的、规则文件里已经写了的都不记；不是每次会话都会存东西。
- **存在哪**：`~/.claude/projects/<项目>/memory/`。目录按 git 仓库区分，所以同一个仓库的多个工作树共用一份记忆。
- **怎么读**：索引的前 200 行或 25KB（先到为准）在会话开始时载入，明细文件按需读取。界面上会提示「已保存 2 条记忆」「已召回 2 条记忆」。
- **谁写**：Claude 在干活过程中自己写；更新日志显示新版本另有后台抽取和后台召回。
- **用户怎么管**：`/memory` 命令可以浏览、开关、打开目录；索引快到上限时系统会提醒或报错。
- **默认**：本地会话默认开启。

**Qwen Code**：目录结构和 Claude Code 几乎一样，多了三样东西。
- 置顶目录：整理时受保护，不会被清掉。
- 归档目录：不参与召回。
- 每天一次的 dream。

索引上限同样是 200 行 / 25,000 字符（小模型减半）。它有一句明确的定位：「记忆是参考性的上下文，不是强制性的关卡。」

**Grok Build**（原 Cursor，2026-09 官方说明）：
- **记什么**：每轮对话结束后，后台回顾这一轮，把持久的东西记下来，即约定、决定、项目事实。任务状态、临时结论、密钥、仓库或文档里已有的内容都不记。
- **存在哪**：记忆分「项目」和「全局」两份。
- **怎么整理**：零散笔记先放进收件箱，`/dream` 再把它们按主题归并成主题文件；dream 也会定期自动运行。
- **优先级**：当前对话里的指令高于任何一条记忆。

#### 路线 B：结构化记录 + 按需召回

**Kiro**：
- **记什么**：每条记忆是一张带标题、描述、正文的记录，分三类（偏好、关于仓库的事实、其他），存放位置分「全局」和「某个仓库」。
- **怎么读**：召回是按需的。Kiro 处理请求时才取匹配的记忆，界面上显示「用到了 1 条记忆」。
- **上限**：Kiro 自己造的记忆总数不超过 1,200 条，超过 1,000 条时会替换掉用处较小的。文档明确写记忆**永不过期**。
- **默认**：默认档位是「既不用也不造」，要用户自己调高。

**GitHub Copilot**：
- **记什么**：记忆存在云端。每条记忆带正文、主题领域、代码引用、生成理由、投票数据和有效期。
- **怎么读**：使用前先核对代码引用在当前分支上是否仍然成立；不是所有记忆都会发给模型，被认可的更可能被带上。
- **怎么整理**：Copilot 内部给记忆投票。验证成立的加票，错误或过时的减票；减票超过阈值的记忆不再使用，闲置一段时间后删除。有效期默认 90 天（VS Code 的文档写 28 天，两处说法不一致）。
- **用户怎么管**：桌面应用和命令行交互会话可以要求用户批准后再存；云端智能体和代码评审不问。
- **收益**：官方公布带记忆时 PR 合并率 90%，不带时 83%。

**OpenAI Codex**：
- **存在哪**：记忆文件存在 `memories_v2/` 目录。官方把它称为「生成出来的状态」，不建议靠手动编辑来控制。
- **谁写**：生成放在后台，官方原话是「不是每次聊天一结束就做，而是等聊天闲置足够久之后」。抽取和整理各用一个可配置的模型。
- **用户怎么管**：每个聊天可以单独切换「使用记忆」「贡献记忆」。
- **和规则的分工**：官方提醒必须生效的团队规范要放 `AGENTS.md`，记忆只是帮忙召回的一层。

#### 路线 C：分层 + 检索

**Devin**：
- **存在哪**：记忆仓库（memory drive）是一个持久的 git 仓库，里面全是 Markdown 笔记。
- **怎么读**：每次会话拿到自己的检出，开始时收到 `MEMORY.md`，其余笔记按需搜索。
- **格式**：每条记忆一行，带来源链接和添加日期，例如：
  > `- Use bun, not npm; the lockfile is bun.lock [source: 3f9c2a71…; added: 2026-10-05]`
- **并发**：Devin 提交编辑时会合并其他会话的改动。遇到过期状态，写入会被拒绝并重试，冲突靠合并解决而不是覆盖。
- **怎么整理**：「做梦」是一个大约每天跑一次的后台会话。它合并重叠的笔记，删掉没有任何会话用过的过期笔记，补上漏掉的教训；来源链接和用户明确表达的偏好会被保留。
- **开放标准**：Devin 的公司把这套格式公开成名为 Agent Memory Repo 的标准，标准网站列出的采用者包括 Claude Code 和 Cursor。

**OpenClaw**：
- **分层**：把信息分四层。
  1. 指令（`AGENTS.md`，只有人能改，始终加载）。
  2. 精选核心（`MEMORY.md`、`USER.md`，会话开始时按预算加载）。
  3. 情节日志（每日笔记和对话记录，按需召回）。
  4. 待办意图。
- **来源标记**：来源信息存在数据库字段里，模型改不了。每条内容都标着是主人说的、智能体自己写的、还是不可信来源。
- **自动注入的范围**：只允许来自「精选核心」这一层，日志永远不自动注入。文档说这是安全属性，不是调参。
- **一句直指要害的原则**：「写是难的部分。在笔记文件上做检索，效果不比繁重的设计差；让记忆系统退化的是写入时的整理不可靠。」
- **中文处理**：中文不用空格分词，所以含中文的触发词在消息里任何位置出现都算命中。

#### 路线 D：后台起草 + 用户审批

**Gemini CLI 的 Auto Memory**（实验性，默认关闭）：
- **何时跑**：会话启动时作为后台任务运行。
- **看什么**：翻查至少闲置 3 小时、至少有 10 条用户消息的历史会话；不从当前会话里抽取。
- **怎么写**：一个用小模型的后台智能体起草修改，以补丁文件的形式放进收件箱。用户用 `/memory inbox` 审批后才一次性应用。
- **限制**：它不能直接改生效中的记忆文件、设置、凭据和项目级 `GEMINI.md`。

**Cursor 的 Memories（1.2 版，2025-07）**：后台生成的记忆要经用户批准才生效。这是这条路线最早的例子。

#### 路线 E：不做自动记忆

- **Amp**：理由是「我们自己不用、不喜欢的功能就砍掉」，只保留 `AGENTS.md` 和交接摘要。
- **Factory Droid、OpenCode、Kimi CLI、JetBrains Junie**：都没有内置的跨会话自动记忆。
- **deepseek-harness**：没有内置，只给了三个可选的第三方记忆服务接入示例（Memorix、MCP Reference Memory、Engram），默认关闭。
- **Cline**：没有内置。社区流行一套叫 Memory Bank 的自定义指令，让 AI 每次任务开始时把六个固定文件（项目简介、产品背景、当前进展等）全读一遍。

#### 路线 F：厂商在 API 层面提供的工具

**Anthropic 的 memory tool**：
- 模型通过一组固定命令（查看、新建、替换、插入、删除、重命名）管理一个目录。
- 存储完全由应用一侧实现。
- API 会在每次会话开头自动加一句「做任何事之前先查看记忆目录」。
- 官方同时给了安全建议：校验路径、去掉密钥、限制文件大小、清理过期文件。

### 四、横向对比

| 产品 | 记什么 | 谁写、何时写 | 怎么读 | 用户怎么管 | 怎么整理 |
|---|---|---|---|---|---|
| Claude Code | 四类；仓库里推得出、规则里写了的不记 | AI 前台写；新版本加后台抽取 | 索引前 200 行常驻，明细按需 | `/memory`、设置开关 | 文档未细说 |
| Qwen Code | 四类 | 每次对话后的后台任务 | 索引常驻；可选结构化检索 | `/remember`、`/forget`、`/memory` | 每天一次 dream |
| ZCode | 四类 | AI 前台写 + 每轮后的后台抽取 | 索引常驻；语义召回默认关闭 | 设置页设备级开关、查看器 | dream 已实现、未接入 |
| OpenAI Codex | 文档未细说 | 聊天闲置后的后台任务 | — | 每个聊天两个开关；一键删除 | 独立的整理模型 |
| Grok Build | 约定、决定、项目事实 | 每轮后的后台回顾 | 首轮注入 + 工具检索 | `/memory` 只读；`/remember` 审批面板 | `/dream`，也定期自动跑 |
| GitHub Copilot | 带代码引用的仓库事实、个人偏好 | 工作过程中的副产品 | 按需召回，不全量下发 | 审批（部分场景）、投票 | 投票淘汰 + 有效期 |
| Kiro | 偏好、事实、其他 | 智能体识别并创建 | 按需召回 | 三档开关、导出 | 上限 1,200 条；不过期 |
| Devin | 偏好、纠正、决定、坑 | 会话内提交到 git 仓库 | `MEMORY.md` 常驻，其余搜索 | 应用内只读，改要靠对话 | 约每天一次做梦 |
| Gemini CLI | 从历史会话提炼 | 会话启动时的后台任务 | 写进 `GEMINI.md` | 补丁审批后才生效 | — |

「—」表示这次调研没有查到明确说明。

### 五、通用记忆框架

这一类是给开发者搭智能体用的库和服务。

| 框架 | 核心设计 |
|---|---|
| Letta（前身 MemGPT） | 核心记忆块（始终在上下文里）+ 归档记忆（按需搜索）。现役代码已迁到 `letta-code` 仓库；所有上下文（含记忆块）用 git 跟踪，官方称之为 MemFS，可同步到自己的 GitHub 仓库；提供 `/dream`、`/reflect`，Windows 上默认关闭自动做梦 |
| LangGraph | 长期记忆分三种：语义（事实）、情节（经历）、程序（规则）。写入分「热路径」（主对话里实时写，新记忆立刻可用，但增加延迟）和「后台写」（不影响主流程，但写入频率变得关键） |
| Mem0 | 两阶段写入：先抽候选事实，再决定对已有记忆是新增、更新、删除还是不动。云平台的 Dream 分三种动作：新事实与旧事实矛盾时把旧的标为过时；重复的合并；定期提炼出更高层的规律性记忆。官方承诺 Dream 不删除任何记忆 |
| Zep / Graphiti | 知识图谱路线。「事实有有效期。信息变化时，旧事实被标记为失效 —— 而不是删除。」每条实体和关系都能追溯到产生它的原始记录；检索是向量 + 关键词 + 图遍历 |
| MIRIX | 六种记忆成分（核心、情节、语义、程序、资源、知识库），各由专门的智能体管理；提供 Auto-Dream 接口做合并和清理 |
| Hindsight | 三种操作：retain（存）、recall（查）、reflect（带着「这些记忆该怎么用」的判断来回答）。专门给编码智能体提供了「每个仓库一个记忆库，从 git 历史和过往会话自动建立」的封装 |
| MemOS / EverMemOS | 把记忆当成可调度的资源，在对话之外另起后台「反思」来整理 |

子代理还报告了 Supermemory、Honcho、Basic Memory、cognee、VoltAgent、腾讯的 Agent Memory 等，这几项我没有逐条复核。

这一类有三个共同点：数据库检索路线和文件路线在互相靠近；几乎都有某种「睡眠」阶段；各家公布的评测分数互相矛盾（Zep 和 Mem0 有过公开争论）。

### 六、学术上的经典设计

- **Generative Agents（2023）**：记忆流加三个打分因子（最近用过、重要、相关）决定召回什么；定期「反思」把零散观察归纳成高层结论。OpenClaw 的打分方式直接沿用了它。
- **MemGPT（2023）**：借操作系统的虚拟内存思路，把上下文当成有限的内存来分页调度。
- **CoALA（2023）**：把智能体记忆分成工作、情节、语义、程序四类的经典框架。LangGraph 的三分法和它一致。
- **Zep、Mem0、MemOS、EverMemOS**：工业界系统，论文里都报告了比「全量读历史」低得多的延迟。
- **Sleep-time compute（2025）**：让模型在没人提问的空闲时间预先处理上下文，测试时只需约五分之一的算力。Letta 的作者就是这篇论文的作者，他们现在把它叫「做梦」。
- **综述《Rethinking Memory in AI》**：把记忆操作归为六种，即整合、更新、索引、遗忘、检索、压缩。

### 七、评测基准说明了什么

- **LoCoMo**：多会话的长期对话问答。人类 F1 87.9，GPT-4-turbo 只有 32.1。
- **LongMemEval**：ChatGPT 直接回答只有 0.58，把全部历史重读一遍能到 0.92。这个差距就是记忆系统要填的坑。
- **Bemula（遗忘）**：「没有系统能端到端通过超过 1.5% 的遗忘请求，多数一个都通不过。」
- **Memora**：专门惩罚「还在用已经过期的记忆」。
- **PM-Bench（前瞻记忆）**：考「记住以后要做的事」，最好的智能体 F1 也只有 65.1%。
- 各家论文的分数不能横向比：同一个 Zep 在不同论文里从 41.6 到 85.22 不等。

### 八、消费级产品

- **ChatGPT**：
  - 保存的记忆和聊天记录分开存放，由模型自己判断哪些信息相关。
  - 「别再提这个」只降低以后引用的概率，不删除原始来源；临时聊天不产生记忆；已删除记忆的日志最多保留 30 天。
  - 2026-06 发布的 Dreaming V3 让 ChatGPT 在后台自动整理记忆。官方承认早先「保存的记忆会随时间变旧」，整理出来的记忆可以在摘要页查看和编辑。
- **Claude**：用一份「记忆摘要」把所有记忆集中在一处供用户查看和编辑；每个项目各有独立记忆；无痕聊天不保存。
- **互通**：Kiro、Codex、Claude 都提供「从别的助手导入记忆」。

### 九、2026 年的趋势和教训

1. **整理成了标配，分工也固定下来。** 捕获尽量不调模型（Grok Build 会话结束时先存一份不需要模型参与的元数据），整理交给模型在后台做。
2. **记忆不是规则。** Claude Code、Kiro、Codex、Qwen Code 都在文档里明说：硬规则必须放规则文件，记忆只做参考。
3. **防投毒。** OpenHands 把记忆包在「不可信内容」标记里再注入，因为克隆的仓库可能自带一份记忆文件；Claude Code 会中和记忆里模仿系统标记的字符；OpenClaw 只自动注入人工维护的那一层。
4. **审批回归。** Cursor 1.2 引入审批；Gemini CLI、Grok Build 的新设计都要求用户确认后才写入。
5. **「看着简单，做稳很难」。** Cursor 的 Memories 2025 年 6 月上线、7 月转正、2026 年初下线，9 月以 Grok Build 的新设计重来。Claude Code 的更新日志里有三十多条和自动记忆相关的修复。
6. **作用域基本分两级。** 全局（跨项目）和项目级。Claude Code 按 git 仓库区分记忆目录，所以工作树之间共享。
7. **社区经验库。** Agent Memory Atlas 收录了 1,089 个记忆系统，归纳出 21 个模式，比如「被拒绝的值留墓碑」「先有证据再相信」「信任状态机」。它的立场是：反复链式摘要会越叠越失真，不适合做记忆层。

### 十、对照 ZCode

- **路线归属**：ZCode 属于路线 A。它的结构和 Claude Code、Qwen Code 几乎逐项对应：四类记忆、`MEMORY.md` 索引加一事一文件、200 行上限。
- **和同行一致的地方**：后台抽取挂在每轮对话之后；dream 的触发条件（至少 24 小时、至少 5 次会话）和 Grok Build 的默认值一样。
- **写入审批（v4.2.0 起）**：删除了「前台往记忆目录写文件自动放行」，跟上了第九节说的审批回归趋势。默认模式下主对话写记忆文件要用户审批，计划模式直接拒绝，yolo 模式不弹窗（它本来就跳过所有审批）；后台提取不受影响。给的理由是：按路径免审批，模型读到的不可信内容就能在零弹窗下改写 `MEMORY.md`，而它会在之后每个新会话里进入指令区，等于跨会话的指令注入。
- **和同行不一样的地方**：
  1. dream 已经写好，但没有接入自动流程。官方设计文档给的原因是「项目级会话记录的隔离方案未定」。
  2. 语义召回已经实现，但默认关闭。
  3. 后台抽取的门槛是「至少 3 个词」，按空白切分来数。不带空格的中文整句算 1 个词，过不了这个门槛；中文里夹了空格或英文、凑够 3 段才会过。对比之下，OpenClaw 专门为中文做了处理。
  4. 开关是设备级的，默认关闭，界面上没有项目级选项。全局开着时，可以在单个项目里用项目级配置文件把它关掉：在该项目的 `.zcode/config.json` 里把 `memory.use`（或 `features.memory`）设为 `false`，只对新会话生效；反过来，全局关着、只给某个项目开做不到，桌面端开关的优先级最高。
  5. 后台提取的模型调用不经过用户审批，所以只许用受限的只读工具：读文件、搜索、只读的 shell 命令，外加往记忆目录里写或删 `.md` 文件，其他一律拒绝。
  6. 子代理和工作流的子任务没有自己的项目记忆；例外是配置里声明了 `memory` 的自定义子代理，有自己独立的记忆目录。

### 可信度说明

- **我亲自对照一手资料核对过的**：Claude Code 文档和更新日志、Anthropic memory tool、Qwen Code、Codex、Copilot、Kiro、Devin、Agent Memory Repo、OpenClaw、OpenHands、Gemini CLI、Grok Build 官方说明和仓库内文档、Letta、LangGraph、Mem0 Dream、Graphiti、MIRIX、Hindsight、ChatGPT FAQ 和 Dreaming 文章、Claude 帮助文章、九篇 arXiv 论文、Agent Memory Atlas。
- **来自子代理、我没有复核的**：Amp、Factory Droid、Cline、OpenCode、Kimi CLI、Junie、Trae、Windsurf、Qoder 的细节，以及第五节末尾列出的几个框架。
- **未经官方证实的**：SpaceX 收购 Cursor 与改名 Grok Build 的时间线（来自媒体报道；我能直接观察到的只有 cursor.com 文档站整站跳转到 docs.grok.com）；Cursor 论坛那条「Memories 已下线」答复的作者身份。

### 参考资料

**编码智能体与厂商工具**
- [Claude Code · Memory](https://code.claude.com/docs/en/memory)
- [Anthropic · Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- [Grok Build Memory 官方说明](https://grok.com/news/grok-build-memory)；仓库内文档见 [xai-org/grok-build](https://github.com/xai-org/grok-build) 的 `crates/codegen/xai-grok-pager/docs/user-guide/13-memory.md`
- [Cursor Changelog 第 16 页](https://cursor.com/changelog/page/16)、[Cursor 论坛「Can't clear memories」](https://forum.cursor.com/t/148254)
- [Kiro · Memory](https://kiro.dev/docs/memory)
- [Gemini CLI · Auto Memory](https://geminicli.com/docs/cli/auto-memory)、[Gemini CLI · save_memory](https://google-gemini.github.io/gemini-cli/docs/tools/memory.html)
- [GitHub Copilot · About Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)、[工程博客 Building an agentic memory system](https://blog.github.com/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot)、[公测公告](https://blog.github.com/changelog/2026-01-15-agentic-memory-for-github-copilot-is-in-public-preview)、[VS Code · Use memory with agents](https://code.visualstudio.com/docs/agents/run/memory)
- [OpenAI Codex · Memories](https://learn.chatgpt.com/docs/customization/memories)
- Qwen Code 仓库 `QwenLM/qwen-code` 的 `docs/users/features/memory.md`
- [Devin · Memory & Dreaming](https://docs.devin.ai/product-guides/memory)、[Agent Memory Repo 标准](https://cognition.com/agent-memory-repo)
- OpenClaw 仓库 `openclaw/openclaw` 的 `docs/concepts/memory-architecture.md`
- [OpenHands SDK · Persistent Memory](https://docs.openhands.dev/sdk/guides/persistent-memory)
- [DeepSeek Harness 的记忆使用指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/mcp-memory.zh.md)、[ZCode 的记忆设计文档](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/docs/design/v2/memory/README.md)

**通用框架**
- [Letta](https://github.com/letta-ai/letta)、[letta-code](https://github.com/letta-ai/letta-code)
- [LangGraph · Memory](https://docs.langchain.com/oss/python/langgraph/memory)
- [Mem0 Platform · Dream](https://docs.mem0.ai/platform/features/dream)
- [Graphiti](https://github.com/getzep/graphiti)、[MIRIX](https://github.com/Mirix-AI/MIRIX)、[Hindsight](https://github.com/vectorize-io/hindsight)
- [Agent Memory Atlas](https://neoneye.github.io/agent-memory-atlas)

**学术与评测（arXiv）**
- [Generative Agents 2304.03442](https://arxiv.org/abs/2304.03442)、[MemGPT 2310.08560](https://arxiv.org/abs/2310.08560)、[CoALA 2309.02427](https://arxiv.org/abs/2309.02427)、[Sleep-time compute 2504.13171](https://arxiv.org/abs/2504.13171)
- [Zep 2501.13956](https://arxiv.org/abs/2501.13956)、[Mem0 2504.19413](https://arxiv.org/abs/2504.19413)、[MemOS 2507.03724](https://arxiv.org/abs/2507.03724)、[EverMemOS 2601.02163](https://arxiv.org/abs/2601.02163)
- [Rethinking Memory in AI 2505.00675](https://arxiv.org/abs/2505.00675)
- [LoCoMo 2402.17753](https://arxiv.org/abs/2402.17753)、[LongMemEval 2410.10813](https://arxiv.org/abs/2410.10813)、[MemoryAgentBench 2507.05257](https://arxiv.org/abs/2507.05257)、[Memora 2604.20006](https://arxiv.org/abs/2604.20006)、[Bemula 2610.18052](https://arxiv.org/abs/2610.18052)、[PM-Bench 2607.12385](https://arxiv.org/abs/2607.12385)

**消费级产品**
- [ChatGPT · Memory FAQ](https://help.openai.com/en/articles/8590148-memory-in-chatgpt)、[OpenAI · Dreaming](https://openai.com/index/chatgpt-memory-dreaming)
- [Claude 帮助文章](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)、[Claude 导入记忆](https://claude.com/import-memory)

## 第三部分　ZCode 的记忆功能

前两部分讲的是别人怎么做，这一部分回到 ZCode 本身。它是我日常用的 AI 编程工具，仓库是公开的，下面的结论来自读它的记忆设计文档和源码。

### 要点

1. **形态**：按工作区隔离的文件型长期记忆——一个项目一个记忆目录，目录里一个文件存一条事实，外加一份 `MEMORY.md` 索引；记忆存在用户目录下，不进 git，换台电脑就没有。
2. **没有专用工具**：打开开关后模型看到的工具清单一模一样，「记住」「忘记」「查看」用的就是普通的读写工具；ZCode 自己不写任何内容，只负责建目录、把索引读进上下文、文件首次写入时自动补两个元数据字段。
3. **读取是被动的**：新会话开始只把索引注入请求开头（上限 200 行 / 25,000 字符），记忆正文要模型觉得相关时自己去读；索引行写得含糊或模型没想到去读，这条记忆的细节就用不上。
4. **写入分两条路**：主对话的模型在回答的那一轮当场写（用户说「记住」时基本是它写），后台提取任务在每轮结束后静默补查；只要主对话动过记忆文件，后台就跳过这一段，两者不会重复。
5. **后台提取有门槛**：一轮里至少要有一条用户消息包含不少于 3 个空格分隔的「词」才会跑；不带空格的中文整句只算 1 个词，很难触发，想让中文内容被记下来，明确说「记住」更可靠。
6. **后台提取受严格限制**：它的工具调用不弹审批，所以只许读文件、搜索、只读的 shell 命令和往记忆目录写或删 `.md` 文件；调度上同时只跑一个、新任务只保留最新一个、按消息 ID 记游标、创建那一刻冻结快照。
7. **开关**：桌面端「工作区记忆」是设备级的，默认关闭；全局开着时可以在单个项目里放项目级配置文件（`.zcode/config.json` 里 `memory.use` 设为 `false`）把它关掉，只对新会话生效；反过来全局关着、只给某个项目开做不到。
8. **记忆的边界**：子代理和工作流的子任务没有自己的项目记忆（声明了 `memory` 的自定义子代理有独立目录）；项目按工作区绝对路径的哈希识别，改名、挪位置、在子目录打开都算新项目；ZCode 自己创建的受管 worktree 共用源仓库的记忆，手动创建再当文件夹打开的 worktree 才算另一个项目。
9. **文件格式**：frontmatter 写短标识、一句话说明和四选一类型（user / feedback / project / reference），来源会话 ID 等两个字段由 ZCode 首次写入时自动补；feedback 和 project 类型正文要带「为什么」和「怎么应用」两行；格式全靠提示词约束，ZCode 不校验。
10. **前台写入要审批（v4.2.0 起）**：主对话的模型写记忆文件不再自动放行——默认模式要弹审批，计划模式直接拒绝，yolo 模式不弹窗（它本来就跳过所有审批），后台提取不受影响。理由是免审批会让不可信内容零弹窗改写 `MEMORY.md`、形成跨会话指令注入。设置页查看器也改为固定只读默认的记忆目录。
11. **写了但没启用**：语义召回（小模型挑相关记忆注入正文）和 Dream 整理（去重、合并、重建索引）的代码都在，但没有触发入口；也没有 `/memory` 命令。
12. **现状评价**：我自己的机器从未开启过这个功能（设置日志全为关闭、全部会话扫描无写入，只有旧版 7 月留下的两条自动抓取的残留）；我的评价是它当前偏「鸡肋」——静默路门槛高、明写路要审批、读取只看一行索引——要有用需语义召回启用、Dream 接上、提供项目级开关。

### 记忆存在哪

记忆目录在 `~/.zcode/cli/memories/projects/<目录名>-<路径哈希>/memory/`。这里有两层，容易混：

- **项目 → 目录**：一个工作区（项目）只有一个 `memory/` 目录，项目里的所有会话共用它。在对话 A 里记住的东西，对话 B 一开就能从索引里看到。
- **文件 → 记忆**：目录里平铺着一堆文件，一个文件存一条记忆，没有子目录。

「一个项目只有一个目录」带来几个结果：

- **按路径认项目。** 目录名里的哈希是从工作区的绝对路径算出来的，路径一变就算另一个项目。把项目文件夹改名、挪位置，或者在子目录里打开会话，都会得到一个全新的空目录，旧记忆不会跟过来。
- **worktree 分两种。** ZCode 自己创建的受管 worktree，里面的会话共用源仓库的记忆；只有手动用 `git worktree add` 创建、再当普通文件夹打开的目录，才算另一个项目。
- **不在仓库里。** 记忆存在用户目录下，不进 git，不随项目走，换台电脑就没有了。
- **有容量上限。** 目录里可以放很多文件，但索引 `MEMORY.md` 每次加载只取前 200 行、25,000 字符，超出的记忆模型就看不到了。负责裁剪索引的 Dream 整理又没启用，所以一个项目实际能用的记忆大约在 200 条以内。

子代理和工作流的子任务没有自己的项目记忆。唯一的例外是自定义子代理：如果它的配置里声明了 `memory`，它会得到一个独立的记忆目录，和主对话的那个互不相通。

| 声明 | 目录位置 |
|---|---|
| `user` | `~/.zcode/cli/agent-memory/<代理名>/` |
| `project` | `<项目目录>/.zcode/agent-memory/<代理名>/` |
| `local` | `<项目目录>/.zcode/agent-memory-local/<代理名>/` |

### 目录里有什么

正常情况下只有两种文件：一个索引 `MEMORY.md`，加上若干个记忆文件。目录里不会出现子目录、数据库或配置文件；唯一可能多出来的是一个隐藏的锁文件 `.consolidate-lock`，只有 Dream 整理运行时才会产生，而它现在没有触发入口。

**`MEMORY.md`：索引。** 没有 frontmatter，每条记忆占一行，格式是 `- [标题](文件名) — 一句钩子`。它不放记忆内容，只放指针：

```markdown
- [Database test policy](database-test-policy.md) — integration tests use isolated databases
- [Commit message style](commit-message-style.md) — 中文说明，type(scope) 开头
```

**`<名字>.md`：记忆文件。** 一个文件只存一条事实，文件名是小写的短横线格式。内容分两部分，上面是 frontmatter，下面是正文。下面是仓库测试里的一个样例：

```markdown
---
name: feedback-agent-sdk-naming
description: "Keep internal naming local"
metadata:
  node_type: memory
  type: feedback
  originSessionId: sess_origin
---

Use local semantic names for internal code.
```

| 字段 | 谁写的 | 用途 |
|---|---|---|
| `name` | 模型 | 这条记忆的短标识，别的记忆可以用 `[[名字]]` 引用它 |
| `description` | 模型 | 一句话说明 |
| `metadata.type` | 模型 | 四选一：`user`、`feedback`、`project`、`reference` |
| `metadata.node_type` | ZCode 自动补 | 固定写 `memory` |
| `metadata.originSessionId` | ZCode 自动补 | 第一次写下这条记忆的会话 ID，之后修改也不变 |

几条约定：

- 正文里，`feedback` 和 `project` 两种类型要带 `**Why:**` 和 `**How to apply:**` 两行。
- 模型写完一个记忆文件后，要自己在 `MEMORY.md` 里加一行指针。
- 文件格式靠提示词约束，ZCode 不做校验，只自动补上面那两个字段。
- 设置页的查看器只认 `MEMORY.md` 和小写 `.md` 结尾的文件。

### 怎么读

新会话（或冷恢复）初始化时，ZCode 读一次 `MEMORY.md`，和 `AGENTS.md` 走同一条注入链路放进请求开头，上限 200 行 / 25,000 字符。会话中途不重读。

读取是被动的。放进上下文的只有索引行（标题加一句钩子），每条记忆的正文——具体内容、为什么要这样、该怎么应用——这时并没有加载。模型要是在聊的过程中觉得某条相关，得自己去读那个文件。所以索引里那一行写得太含糊，或者模型没想到去读，这条记忆的细节就用不上。这一点不如 `AGENTS.md`，它是每次会话全文加载的。回忆得准不准，取决于索引写得好不好、模型愿不愿意去读。

另有一种读取方式叫语义召回：用户发消息时，先让一个便宜的小模型看一遍所有记忆文件的清单，挑出最多 5 个相关的，把它们的正文塞进对话。这个功能已经写好，但被一个写死的常量关着。

### 怎么写

打开开关之后，模型看到的工具清单一模一样（读文件、写文件、搜索、执行命令等），没有记忆专用的。「记住」「忘记」「查看」用的就是普通的读写工具。ZCode 自己的代码也不写任何内容，它只做两件事：会话开始时建好目录、把索引读进上下文；文件第一次被写入时，自动补上 `node_type` 和 `originSessionId` 两个字段。

往 `memory/` 里写内容的「写手」有两个，都是模型，区别在于什么时候写、在哪次运行里写：

| | 主对话的模型 | 后台提取任务 |
|---|---|---|
| 什么时候写 | 在回答用户的那一轮里，当场写 | 那一轮结束后，ZCode 另外发起一次模型调用，让它回头检查刚才的对话 |
| 通常在什么情况下写 | 用户说「记住这个」「以后别这样」的时候；提示词也允许它自己判断，觉得值得记就写 | 这一轮里主对话的模型没写过记忆，它就补做一次检查 |
| 用户看不看得到 | 能，对话里会出现它的写文件调用 | 不能，没有任何界面提示 |

两者不会重复写。一段对话里，只要主对话的模型已经动过记忆文件，后台任务就会跳过这一段，不再检查。所以实际效果是：

- 明确说了「记住」，基本是主对话的模型当场写掉的，后台任务这一次就不干活。
- 什么都没说，这件事最后能不能被记下来，要看两个机会：主对话的模型有没有自己想到要记；后台任务有没有跑起来（有下面说的「至少 3 个词」门槛），并且觉得值得记。

#### 后台提取任务的调度

每轮主对话成功结束后，后台提取任务都会跑一次：用当前会话的模型带着完整上下文判断有没有值得存的，最多 5 轮，没东西就回一句「Nothing to save.」。整个过程界面上看不到，用户也不需要等待。它的调度有四条规则：

1. 同一时刻最多只有一个提取任务在跑，新任务来了先放着，不并发。
2. 放着不跑的任务最多留一个。又来了更新的任务，旧的那个直接丢掉，只留最新的；等当前任务跑完，只跑最新那一个。
3. ZCode 记着「提取已经处理到哪条消息了」。下次提取时，提示词会要求模型只看这条消息之后的新对话，不把整段对话重新过一遍。
4. 任务创建的那一刻，就把「到当前为止有哪些消息」固定下来，提取任务真正跑的时候用的是这份固定名单。这样即使用户中途回退了对话，提取任务看到的仍然是任务创建那一刻的样子，不会跑到一半突然变掉。

#### 后台提取任务能用的工具被严格限制

提取任务里的模型也能调工具，但它的调用不弹审批——用户根本不知道它在跑，所以也没法批。ZCode 的做法是只放行几样：读文件、搜索、只读的 shell 命令（`ls`、`cat`、`grep` 这类），以及往记忆目录里写或删 `.md` 文件。其他一律拒绝。

难点在「怎么判断一条 shell 命令是只读的」。ZCode 要把命令拆解成结构再判断，而命令的含义取决于用的是哪个 shell。v4.0.0 修过一个洞：命令 `type # & python x.py`，在 Bash 里 `#` 后面是注释，拆解出来只剩 `type` 一个只读命令，放行；但如果会话用的是 Windows 的 cmd.exe，它不把 `#` 当注释，会把这串拆成两条命令执行：`type #` 和 `python x.py`。于是一条没经过任何审批、能执行任意脚本的命令，就在后台跑起来了。v4.0.0 的源码改成了按会话实际使用的 shell 来判断。

#### 后台提取有一道门槛

后台提取并不是每轮都跑。这一轮里至少要有一条用户消息包含不少于 3 个空格分隔的「词」才会触发。实现是按空白字符切分来数的，所以不带空格的中文整句只算 1 个词，比如「帮我修一下登录bug」不会触发；中文里夹了空格或英文、凑够 3 段才会过。想让中文内容被记下来，明确说「记住」更可靠。

#### 前台写记忆要审批

v4.0.0 时，往记忆目录写小写 `.md` 的操作是自动放行、不弹窗的。v4.2.0 删掉了这条放行，这是记忆功能在新版里唯一一处实质改动：

| | v4.0.0 | v4.2.0 |
|---|---|---|
| 默认的 build 模式，主对话的模型写记忆文件 | 自动放行，不弹窗 | 弹审批，和写工作区外的任何文件一样；拒绝就不落盘 |
| 计划模式 | 照样能写记忆 | 直接拒绝 |
| yolo 模式 | 不弹窗 | 不弹窗（yolo 本来就跳过所有审批） |
| 后台提取任务 | 静默运行，靠自己的工具白名单限制 | 没变 |

源码注释里给的理由是：按路径免审批，意味着模型读到的不可信内容（比如一个带指令的网页或文件）可以在零弹窗的情况下改写 `MEMORY.md`，而 `MEMORY.md` 会在之后每个新会话里进入指令区，等于跨会话的指令注入。同一版里，设置页查看器也改为固定只读默认的记忆目录，不再跟随桌面端的数据目录设置。

### 写了但没启用的两块代码

- **语义召回**：另一种读取记忆的方式，见上面「怎么读」。代码写完了，被一个写死的常量关着。
- **Dream 整理**：把记忆文件去重、合并、重建索引，防止越积越多。触发条件（至少 24 小时、至少 5 次会话）和 Grok Build 的默认值一样，代码也写完了，但没有接入自动流程；产品里没有任何入口会触发它，既没有命令，也不会自动跑。官方设计文档给的原因是「项目级会话记录的隔离方案未定」。

所以目前也没有 `/memory` 之类的命令。

### 简单是故意的

整套机制就是「文件 + 提示词」：一条事实一个 Markdown 文件，加一个索引，让模型用它本来就会的读写工具自己管。设计文档里列了一长串明确的非目标：没有向量库、没有专用工具、没有命令、没有搜索界面。好处是透明可控，可以直接打开目录看、改、删，也不用为记忆多背一份工具定义的 token。打开开关后实际变化的地方：

| 变化 | 内容 |
|---|---|
| 系统提示 | 多一段记忆说明，告诉模型记忆目录在哪、文件格式、四种类型、什么不该存 |
| 上下文 | 会话开始时把 `MEMORY.md` 索引注入请求开头 |
| 权限 | 记忆目录没有专门的放行规则，主对话写记忆文件走普通的文件写入审批（v4.0.0 时小写 `.md` 自动放行，v4.2.0 删除） |
| 后台 | 每轮成功结束后跑一次记忆提取 |

底下并不简陋，只是用户看不到：后台提取的调度和受限执行、两块没启用的代码。简单的代价落在「读」这一侧。

### 开关与适用范围

桌面端的「工作区记忆」开关是设备级的，默认关闭，界面上没有项目级选项。打开就是这台电脑上所有项目都启用。用法是：

1. 设置里的「记忆」页（🧠 图标，和「个性化」同组）打开「工作区记忆」。
2. 新建会话。开关只对新会话生效，已开的会话不变。
3. 正常聊天即可；想确保记下某件事，直接说「记住：…」。
4. 查看存了什么：同一页下方的「已保存的工作区记忆」，只读，仅桌面端。

它会增加模型调用和 token，设置页的文案里也写了这点。

记忆要三个条件同时满足才生效：桌面端的开关是开的；配置里的 `features.memory` 不是 `false`；配置里的 `memory.use` 不是 `false`。桌面端开关关着时，第一条直接钉死为关，配置文件写什么都没用；开关开着时，后两条交给配置文件决定。配置文件有两层，项目级优先于用户级：

- 用户级：`~/.zcode/cli/config.json`，对所有项目生效。
- 项目级：`<项目目录>/.zcode/config.json`，只对这个项目生效。

所以界面上做不到的事，可以用配置文件做到一半：**全局开着，单独给某几个项目关掉**。做法是在设置里打开开关，然后在不想启用记忆的项目里建 `<项目目录>/.zcode/config.json`（项目里已经有这个文件的话，把这段合并进去，不要覆盖）：

```json
{
  "memory": { "use": false }
}
```

它只对新会话生效。反过来「**全局关着，只给某个项目开**」做不到，因为桌面端开关的优先级最高。这个办法有几个代价：

- 常用的项目不少的话，得逐个放文件。
- 这个文件在项目目录里，会随仓库走，提交后对同事也生效。
- 它是按源码推导出来的，没有实测过。

### 我自己用过吗

没有。开关一直是关的，我查了自己机器上的几处证据：

| 证据 | 结果 |
|---|---|
| 设置文件和会话的运行时配置 | 记忆开关都是关闭 |
| 桌面端日志（12 月 8 日至今） | 设置每次落盘都记一份完整快照，1512 次全是关闭，没有一次打开，也没有切换记录 |
| 磁盘 | 我的项目记忆目录是空的（11 月 6 日凌晨由两个旧版会话创建，没写过东西）；其他项目连新版目录都没有 |
| 会话库全量扫描（2065 个会话） | 没有任何写入记忆目录的工具调用；提到该路径的 8 个会话都只是读取或查看 |

旧版残留有两条，都是 7 月 CLI 0.15.2 时期的旧格式，现行版本不读，而且都属于误抓：一条把「记录一下当前项目的 GitHub 仓库」里的「记录一下」当成了记忆指令，存了后半句，但原意是改页面；另一条存的是一段普通的改设置页需求原话。所以这两次也算不上有意在用。

查的时候有两点可以省给别人：会话库是只读打开的，只查了表结构和与记忆目录相关的行；`~/.zcode/cli/memory-diagnostics/` 是进程内存（RSS/堆）的诊断日志，和记忆功能无关，别被名字骗了。

我的长期偏好一直维护在 `AGENTS.md` 里，那是更可控的办法：每次会话全文加载。记忆功能的增量价值，是让模型自己攒下人没想到要写进去的东西。

### 值不值得开

就现在的状态，我的评价是偏「鸡肋」。它能做的事被有意收得很窄：静默的那条路（后台提取）门槛偏高、倾向「没什么可存」；不静默的那条路（前台直写）在默认模式下会打断你让你审批；读取时又只看一行索引。而长期偏好写在 `AGENTS.md` 里是全文加载、完全可控的，效果比它稳。

它要变得有用，得看三件事有没有进展：语义召回启用（按需加载记忆正文）、Dream 整理接上（索引不会烂掉）、提供项目级开关。在这之前，不值得专门为它去打开。

### 源码位置

- [记忆设计文档](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/docs/design/v2/memory/README.md)
- [注入给模型的 Memory 提示词](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/core/src/context/sections/memory.ts)
- [后台提取](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/core/src/memory/extraction.ts)
- [目录计算](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/core/src/memory/project-root.ts)
- [记忆文件自动补的字段](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/core/src/memory/origin-session.ts)
- [设置页](https://github.com/zai-org/ZCode/blob/main/packages/ui/src/settings/MemorySettingsSection.tsx)
