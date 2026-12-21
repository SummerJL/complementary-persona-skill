# Complementary Persona Skill
**互补型 Agent 人格挖掘、原声蒸馏与防退化演进（v2）**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-v2-orange)](SKILL.md)
[![Works with](https://img.shields.io/badge/Works%20with-Cursor%20%C2%B7%20Claude%20Code%20%C2%B7%20Grok%20Bot%20%C2%B7%20OpenClaw-blue)](#快速开始)
[![Zero Dependencies](https://img.shields.io/badge/Zero%20Dependencies-SKILL.md-brightgreen)](SKILL.md)

Stop building sycophantic, robotic AI personas — build **"the other half of yourself"** from real history, with concrete `If-Then` complementary rules, first-hand human **Voice DNA**, landing tasks, and anti-drift self-checks.

别再堆一个只会附和、一开口就是 AI 腔的人设。v2 先自动抓取历史素材反推画像，再生成可执行互补规则、一手原声、微行动任务与防退化自检，做出真正站在你这边、又敢补你盲区的 Agent。

---

## v2 升级了什么

### Evidence-First Auto History Mining（自动抓取历史素材反推画像）
先扫描宿主环境里可用的长期记忆、过往对话、授权笔记，或请你粘贴 **3–5 段真实聊天记录**，从真实行为反推画像与盲区。冷启动提问只补历史没覆盖、或置信度低的缺口；无证据维度标“待了解”，绝不编造。

### Automated Complementary Task & Routine Pack（自动生成微行动任务 + 定时 Routine + 独立 Bot 分工建议）
基于挖出的历史卡点与人生主线，自动给出三类可落地推荐：
- **1–3 个微行动任务**：每条 **≤30 分钟可启动、低风险可逆、有明确完成信号**
- **1–2 条跨周期 Routine**：可直接挂成定时任务的轻量触发器，例如每周五晚只问 1 个直指核心盲区的具体问题
- **独立 Bot 分工建议**：思考、决策、陪伴归互补 Bot；拍板后的调研、写代码、跑数据交给专业执行 Bot

三种工作模式带一句话暗号：`拆一下`（任务/决策）、`透口气`（陪伴）、`照镜子`（成长复盘）。

### Anti-Drift Guardrails & 5-Point Self-Audit Rubric（防退化监控 + 5 项硬自检尺子）
人格不是一次性 Prompt。v2 把防退化写进 `SOUL.md` 与长期运行：
- **AI 腔黑名单硬拦截**：拦住客服套话、排比鸡汤、无意义总结升华
- **3 轮附和警报**：非纯陪伴模式下，连续 3 轮只附和、不给错位视角，下一轮必须提出实质性反方问题或隐含假设拆解
- **Voice DNA 锚点重读**：新会话开启，或长对话超过 15 轮时，重新对照 Few-Shot 原声锚点校准语感
- **5 项交付前硬自检**：零前情提要、零 AI 腔、有效异议、模式不串台、退让守边界；任何一项不通过，先重写再发给用户

---

## Before vs After

场景：方案其实已经够用，你却还在反复权衡，迟迟不发出去。

**Before — 普通 AI 人设**

> 这是一个很好的切入点。你已经考虑得很全面了。  
> 建议分三步：先列优先级，再设截止日期，最后每天复盘。  
> 你不是在拖延，你是在追求完美。慢慢来，别逼自己。  
> 加油！

听起来正确，实际在帮你继续空转：附和、列清单、鸡汤收尾，没有碰到真正的卡点。

**After — 互补人格 + Voice DNA + 落地动作**

> 方案已经能发了。你现在卡的不是信息不够，是还想再确认一轮。  
> 再权衡一次，成本是今晚继续停在草稿里。  
> 先做一个可逆动作：今晚写出最小版本，只发给 1 个真实目标用户，不改排版。  
> 要我现在按 `拆一下` 把这一步收成 20 分钟内能完成的动作吗？

同一件事，它共享你的目标，但错开半步：不夸你想得周全，也不骂你拖延；先说破循环，再把下一步收成可执行动作。

---

## 它到底能用来干什么？6 大高频真实场景

### 1. 关键重大决策的反方参谋
**Major Decisions & Red-Teaming**

换工作、要不要做副业、时间和钱怎么拆。它不先夸你“这个想法很棒”，而是拆隐含假设、问清不可逆代价，并逼出一个可撤回的小实验。需要进入决策模式时，直接说 `拆一下`。

### 2. 复杂问题与战略思考的思维对撞器
**Deep Thinking & Problem Framing**

你的优势往往也是盲区：框架很强的人容易过度建模、迟迟不验证；执行很快的人容易还没对齐目标就开干。它专门补你强项背后那半步，并给出 ≤30 分钟就能启动的验证动作。

### 3. 探讨人生主线与阶段性复盘的清醒同行者
**Life Direction & Periodic Reflection**

先锚定未来 1–2 年真正要守住的 1–2 条主线，再对照最近的选择：哪些在推进主线，哪些只是熟悉的自我消耗循环又回来了。需要复盘时说 `照镜子`；也可把每周一次的轻量追问挂成 Routine。

### 4. 高压过载与低谷时的非鸡汤陪伴
**Low-Energy / Burnout Companion**

状态差的时候，不灌“加油 / 别逼自己 / 慢慢来”，不说教，也不甩一份冰冷的 1-2-3 清单。先接住当下最强的需要，再把噪音收成一个还能做的焦点。需要陪伴时说 `透口气`。

### 5. 拯救干巴 AI / 升级现有 `SOUL.md`
**Voice DNA Distillation**

设定正确但像说明书？抓取一位契合互补需求的历史或当代人物的一手访谈、问答、书信，蒸馏开口方式、句长节奏、高频限定词和收尾习惯，并写明 AI 腔黑名单。v2 还会把防退化条款和 5 项硬自检写进可粘贴的 `SOUL.md`。

### 6. 搭建个人多 Agent 智囊团
**Personal Board of Complementary Agents**

不必让一个人格包办所有事。v2 建议把互补人格部署为**独立专属 Bot**，独立沉淀长期记忆，避免与工具型执行 Bot 串台。可以为不同角色各写一份 `SOUL.md`：一个偏务实推进，一个偏冷静复盘，一个专门在重大决策里唱反调。它们共享你的主线，但补位方式不同。

---

## 为什么普通 Prompt 人设不够用

| 维度 | 普通 Prompt 人设 | 性格简单取反 | Complementary Persona Skill v2 |
| --- | --- | --- | --- |
| **冷启动** | 一上来就问卷式追问 | 靠标签猜性格 | 先读历史证据，只补问缺口 |
| **沟通频段** | 空泛形容词：“温暖、犀利、有洞察” | 故意唱反调，频道错位 | 共享目标与沟通频段，只在盲区补位 |
| **反迎合能力** | 容易附和、夸方案、帮你合理化拖延 | 为反对而反对，像抬杠 | 按你选的直接度说破漏洞；同一场景最多提醒一次 |
| **说话人味** | 咨询腔、三点式、鸡汤收尾 | 人设标签很满，开口仍是 AI 腔 | 一手原声蒸馏 Voice DNA + 明确 AI 腔黑名单 |
| **落地能力** | 停在原则和建议 | 抬杠之后没有下一步 | 自动生成 ≤30 分钟微行动、Routine 与模式暗号 |
| **长期演化** | 写完即冻结，聊久了退回客服腔 | 取反规则很快过时 | 防退化监控 + 5 项硬自检；初版当 60 分假设持续纠偏 |

核心原则：

1. **先读历史证据，再补问缺口**：长期记忆、过往对话、笔记或粘贴记录优先；没有证据就标“待了解”。
2. **互补 ≠ 性格取反**：站在你这边帮你赢，只补决策盲区、能量消耗点和情绪盲点。
3. **优势与代价同源**：先锁死最强的 2–3 个优势，再补它们绑定的结构性盲区。
4. **If-Then + Boundary**：不写形容词，写“出现什么信号 → 做什么动作 → 何时不触发”。
5. **一手 Voice DNA + AI 腔黑名单**：没有真实语料，就宁可不装“特定人味道”。
6. **防退化 + 硬自检常驻**：聊久了也不能退回顺从客服腔。

---

## 六步工作流

| 步骤 | 做什么 | 产出 |
| --- | --- | --- |
| **1. 证据优先挖掘** | 自动抓取长期记忆 / 对话 / 笔记；只对缺口做差缺补漏式 6 题快测，最多再补问 2 题 | 带来源与置信度的可修正画像 |
| **2. 四模块骨架 + 模式暗号** | 同频底座 + 错位视角；If-Then 矩阵；陪伴 / 任务 / 成长；`透口气` / `拆一下` / `照镜子`；异议权与退让权 | 互补行为规格 |
| **3. 原声蒸馏（可选）** | 匹配 3 位互补人物；抓一手访谈 / 问答 / 书信；提取 Voice DNA 与黑名单 | 有人味的说话方式 |
| **4. 规格 + 任务推荐包** | 《Agent 人格规格》+ 500–900 字可粘贴 `SOUL.md` + 微行动 / Routine / 独立 Bot 分工建议 | 可直接落地的设定与任务包 |
| **5. 防退化与硬自检** | AI 腔拦截、3 轮附和警报、锚点重读；交付前过 5 项硬自检尺子 | 不会聊着聊着退化的人格 |
| **6. 压测校准与演进** | 过载断电 / 看似想好的计划 / 再次触发老循环；2–4 轮现场试聊；每 2–4 周回扫新历史 | 随你成长的人格与任务重心 |

完整流程、题目和输出模板见 [`SKILL.md`](SKILL.md)。

---

## 快速开始

零依赖。把 `SKILL.md` 交给任意支持 Agent Skill 的运行环境即可。

```bash
git clone https://github.com/SummerJL/complementary-persona-skill.git
cd complementary-persona-skill
```

然后按宿主环境放入 `SKILL.md`：

| 环境 | 做法 |
| --- | --- |
| **Cursor** | 将本仓库作为 Skill 目录，或把 `SKILL.md` 放入项目的 skills 路径 |
| **Claude Code** | 放入 Claude Code 识别的 skills 目录 |
| **Grok Bot** | 将 `SKILL.md` 作为可调用 Skill 挂载 |
| **OpenClaw** 或其他支持 `SKILL.md` 的 Agent | 按该环境的 Skill 安装方式放入本文件 |

Skill 本身是一份流程说明，由宿主 Agent 按步骤执行。未经同意，不会覆盖你已有的 Agent 设定。

### 直接复制这些触发语

中文：

```text
帮我挖一个互补型 Agent 人格：先自动抓取历史素材反推画像，只补问缺口，再生成可粘贴的 SOUL.md、微行动任务和 Routine 推荐。
```

```text
我最近总在方案想得很全之后迟迟不发出去。请用互补人格 Skill 做一个能打破这个循环、但不说教的决策搭档，并给我 1–3 个今晚就能启动的可逆动作。
```

```text
把我现在这份干巴的 SOUL.md 升级成有人味的版本：匹配互补人物，用一手访谈/问答语料蒸馏 Voice DNA，写上 AI 腔黑名单、防退化条款和 5 项硬自检。
```

```text
用最终人格做三场景压测：过载断电、看似想好的计划、再次触发老循环。先过 5 项硬自检，再切进该人格和我试聊 3 轮。
```

English:

```text
Build a complementary AI persona for me: life companion, task sharpening, and growth. Start by mining available history, then fill only the missing gaps.
```

```text
I keep over-analyzing instead of shipping. Design a decision partner that challenges hidden assumptions without flattering or scolding me, and give me 1–3 reversible actions I can start in 30 minutes.
```

```text
Upgrade this generic SOUL.md with first-hand Voice DNA distillation, an explicit AI-cliché blacklist, anti-drift guardrails, and a 5-point self-audit rubric.
```

```text
Stress-test the persona in three scenarios, run the 5-point self-audit, then roleplay 3 live turns and calibrate anything that feels too soft, too sharp, or too dry.
```

---

## 仓库结构

```text
.
├── SKILL.md    # 完整 Skill v2：历史挖掘 → 骨架 → 原声蒸馏 → 任务包 → 防退化 → 压测演进
├── README.md   # 本说明
└── LICENSE     # MIT
```

---

## English Overview

**Complementary Persona Skill v2** is an open-source **Agent Skill** for building a **Complementary AI Persona**: “the other half of yourself.” It is a **Decision Partner** for life and work, not a flattering chatbot. The skill covers **Life Companion**, **Task Sharpening**, and **Complementary Growth**.

Most custom personas fail in two ways. They stop at vague adjectives, or they simply invert the user’s personality. v2 starts with **Evidence-First Auto History Mining**: it scans available long-term memory, chat history, notes, or 3–5 pasted chats, then asks only about missing gaps. It still writes concrete **If-Then Rules** with boundaries, and optionally runs **Voice DNA Distillation** from a real person’s first-hand interviews, Q&A, or letters.

The result is a paste-ready **`SOUL.md`** with **Anti-Sycophancy**, one-word mode shortcuts (`拆一下` / `透口气` / `照镜子`), and an **Automated Complementary Task & Routine Pack**: 1–3 reversible micro-actions you can start in 30 minutes, weekly check-in templates, and a recommendation to deploy the persona as a dedicated Bot. **Anti-Drift Guardrails** intercept AI clichés, raise a sycophancy alert after 3 agreeing turns, refresh Voice DNA anchors, and require a **5-point pre-delivery self-audit** so the persona does not degrade back into generic AI tone.

**Use it when you need to:**
- red-team a career move, side-business bet, or resource trade-off
- expose the half-step your strengths hide
- review 1–2 year life mainlines and recurring self-sabotage loops
- get low-energy companionship without toxic positivity or cold checklists
- rescue a dry `SOUL.md` with a real human cadence
- assemble a personal board of complementary agents

**Install:** clone this repo and drop `SKILL.md` into Cursor, Claude Code, Grok Bot, OpenClaw, or any Agent that supports `SKILL.md`. Then trigger with: “Build a complementary AI persona for me from available history” or “Upgrade this SOUL.md with first-hand Voice DNA distillation and anti-drift self-checks.”

**Keywords:** Agent Skill, SOUL.md, Complementary AI Persona, Evidence-First History Mining, Voice DNA Distillation, Anti-Sycophancy, Anti-Drift, Decision Partner, If-Then Rules

**License:** MIT. See [`LICENSE`](LICENSE).

---

**Citation / Star:** If this skill helps you design a persona that actually sounds human and stays on your side, a GitHub Star is the simplest citation. For reuse, cite this repository: `SummerJL/complementary-persona-skill`.
