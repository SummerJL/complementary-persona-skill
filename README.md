# Complementary Persona Skill（互补型 Agent 人格挖掘与原声蒸馏）

一套开源 Agent Skill：帮你设计一个**真正与你互补**的 AI 人格——“另一半的自己”——并且说话像真人，而不是标准 AI 腔。覆盖三大能力：**人生陪伴**、**任务完善**、**互补成长**。

---

## 这是什么

大多数自定义 AI 人格失败，是因为它们停在空泛形容词（“温暖、犀利、有洞察”），或把性格简单取反。结果是频道错位、说教、鸡汤，以及一开口就露馅的咨询腔。

本 Skill 把人格设计收成一套可执行流程：先标定底色与优势代价，再写成 If-Then 行为规则，必要时用真实人物的一手原话蒸馏语言指纹，最后用三场景压测和现场试聊校准。

### 四条核心设计原则

1. **互补 ≠ 性格取反**  
   共享同一套目标与沟通频段，只在决策盲区、能量消耗点和情绪盲点上补位。把性格简单取反只会造成频道错位。

2. **Tag 标定 + 6 题快测 + 行为证据**  
   先用高压缩度 Tag（性格底色、职业铠甲、核心张力）定准气质，再用 6 道情境题快速收束，并用过往记忆与具体事例校验。标签是假设，交由用户修正。

3. **具体 If-Then + Boundary，拒绝空泛形容词**  
   不写“温暖、犀利、有洞察”，全部落成：出现什么具体信号（If）→ 做什么动作（Then）→ 何时不触发（Boundary）。

4. **真实人物一手原声蒸馏 + AI 腔黑名单**  
   只写思维模型仍会说出标准 AI 腔。若需要鲜明的“特定人味道”，匹配一位契合互补需求的历史或当代真实人物，抓取访谈 / 问答 / 书信一手原话，蒸馏 **Voice DNA** 与禁用 AI 腔黑名单。

---

## 六步工作流

| 步骤 | 做什么 | 产出 |
| --- | --- | --- |
| 1. 三段式挖掘 | 底色 Tag 假设 → 6 题情境快测 → 2–3 题开放深挖 | 可修正的用户画像 |
| 2. 四模块骨架 | 同频底座 + 错位视角；If-Then 矩阵；三种工作模式；异议权与退让权 | 互补行为规格 |
| 3. 原声蒸馏（可选） | 匹配 3 位互补人物；抓取一手语料；提取 Voice DNA 与 AI 腔黑名单 | 有人味的说话方式 |
| 4. 输出规格 | 完整《Agent 人格规格》+ 500–800 字可粘贴 `SOUL.md` | 可直接落地的设定 |
| 5. 压测校准 | 过载断电 / 看似想好的计划 / 再次触发老循环；再做 2–4 轮现场试聊 | 按反馈定稿 |
| 6. 持续演进 | 初版视为 60 分假设；把“说到点子上 / 太冲 / 太干巴”沉淀为纠偏规则 | 随用户成长迁移补位重心 |

---

## 适用场景

1. **人生与思维副驾驶**  
   需要一个能打破反复权衡、完美主义返工、过载断电的互补人格，同时不说教、不灌鸡汤。

2. **升级干巴的 `SOUL.md`**  
   现有 Agent 设定正确但像说明书。用一手语料蒸馏（例如 Paul Graham 的 HN 回复与访谈）把通用腔换成有节奏、有边界的人声。

3. **三场景压测 + 现场角色校准**  
   人格写完不等于能用。用陪伴 / 任务 / 成长三个典型场景压测，再切进该人格做即兴对话，按“太软 / 太冲 / 太干巴 / 刚好”微调。

4. **持续演进，而不是一次性人设**  
   初版只是假设。后续把每次有效反馈写成永久规则，并定期对照初版盲区基线，随用户成长迁移补位重心。

5. **从零生成或升级已有 Agent**  
   无论是新建人格，还是改写已有 `SOUL.md` / profile 描述，都走同一套挖掘、骨架、蒸馏、压测流程；未经同意不覆盖已有设定。

---

## 快速开始

把仓库根目录的 `SKILL.md` 放进任意支持 Agent Skill 的运行环境即可，例如：

- **Cursor**：将本仓库作为 Skill 目录，或把 `SKILL.md` 放入项目的 skills 路径
- **Grok Bot**：将 `SKILL.md` 作为可调用 Skill 挂载
- **Claude Code**：放入 Claude Code 识别的 skills 目录
- **OpenClaw** 或其他支持 `SKILL.md` 的 Agent：按该环境的 Skill 安装方式放入本文件

无需额外依赖。Skill 本身是一份流程说明，由宿主 Agent 按步骤执行。

### 触发示例

中文：

- 「帮我挖一个互补型 Agent 人格，先做底色 Tag 和 6 题快测。」
- 「把我现在这份干巴的 SOUL.md 升级成有人味的版本，用一手语料蒸馏说话方式。」
- 「用互补人格 Skill 生成可直接粘贴的 SOUL.md，并做三场景压测。」

English:

- `Build a complementary AI persona for me: life companion, task sharpening, and growth.`
- `Upgrade this generic SOUL.md with first-hand voice distillation so it sounds human.`
- `Run the complementary-persona skill, then stress-test the result in three scenarios.`

---

## 仓库结构

```
.
├── SKILL.md    # 完整 Skill 流程（挖掘 → 骨架 → 原声蒸馏 → 输出 → 压测 → 演进）
├── README.md   # 本说明
└── LICENSE     # MIT
```

---

## English

**Complementary Persona Skill** is an open-source Agent Skill for designing an AI persona that is genuinely complementary to you (“the other half of yourself”) and actually sounds human. It covers three jobs: **Life Companion**, **Task Sharpening**, and **Complementary Growth**.

Most custom personas fail because they rely on vague adjectives or simply invert the user’s personality. This skill instead:

1. Treats complementarity as shared goals plus offset on blind spots — not personality inversion.
2. Calibrates with compact tags, a 6-question intake, and behavioral evidence.
3. Writes concrete If-Then-Boundary rules instead of adjectives.
4. Optionally distills a real person’s first-hand Voice DNA and an AI-cliché blacklist.

**Workflow:** tag hypotheses → 6-question intake → open deep-dive → four-module complementary skeleton → optional first-hand voice distillation → paste-ready `SOUL.md` → three-scenario stress test + live calibration → ongoing correction loop.

**Use it to:** build a co-pilot that breaks over-analysis without scolding; upgrade a dry `SOUL.md` with first-hand corpus distillation such as Paul Graham’s HN replies and interviews; stress-test and live-calibrate a persona; keep evolving the persona after first delivery.

**Install:** drop `SKILL.md` into Cursor, Grok Bot, Claude Code, OpenClaw, or any Agent that supports `SKILL.md`. Then trigger with a prompt such as “Build a complementary AI persona for me” or “Upgrade this SOUL.md with first-hand voice distillation.”

**License:** MIT. See [`LICENSE`](LICENSE).
