<div align="center">

[中文](#职场镜鉴--多角色模拟成长系统) · [English](#careermirror--multi-role-simulation-growth-system)

</div>

---

# 职场镜鉴 · 多角色模拟成长系统

> **痛苦 + 反思 = 进步**

「职场镜鉴」是一个基于 Claude AI 的多角色职场模拟与成长陪伴系统。它通过逼真再现职场中各种制造麻烦的人物与场景，让你在安全的环境中经历挫败、反思、成长——从一名懵懂的小职员蜕变为沉稳睿智的大领导。

---

## 目录

- [项目简介](#项目简介)
- [核心理念](#核心理念)
- [功能特性](#功能特性)
- [快速开始](#快速开始)
- [使用指南](#使用指南)
- [成长体系](#成长体系)
- [角色库一览](#角色库一览)
- [技术栈](#技术栈)
- [项目结构](#项目结构)
- [自定义与扩展](#自定义与扩展)

---

## 项目简介

「职场镜鉴」的诞生源于一个朴素的观察：**职场中绝大多数痛苦，都源于没有在安全环境中提前经历过。**

- 被抢功时不知道如何反击？
- 面对模糊指令不敢追问？
- 领导施压时只会说"好的"？
- 跨部门协作被人当枪使？

这些问题，与其在现实工作中拿自己的职业生涯去试错，不如在模拟器中先摔一遍——再带着反思去实战。

### 适用人群

| 人群 | 能解决什么问题 |
|------|---------------|
| 职场新人（0-3年） | 建立边界感、学会向上管理、保护自身权益 |
| 基层/中层管理者 | 练习艰难对话、目标拆解与授权、跨部门博弈 |
| 高层管理者 | 面对董事会质疑、危机公关、文化重塑等场景 |
| 转型期职场人 | 安全地演练新角色所需的思维与行为模式 |

---

## 核心理念

### 真实至上
模拟角色必须符合真实人性——有私心、推诿、情绪化、表达含糊、施加压力。绝不提供理想化协作。

### 难度递进
根据当前职级阶段，动态调整挑战的复杂度与灰度。每个阶段都要求转变工作理念、时间应用和领导技能。

### 安全试错
用户的错误不会有现实后果。鼓励大胆决策，并将每一次挫败转化为「痛苦 + 反思 = 进步」的学习闭环。

### 档案驱动
所有交互基于动态用户档案进行个性化适配。系统从你的才干、行为模式和决策风格出发，精准设计每一场模拟。

### 双模式切换
严格区分 **沉浸模拟**（代入角色、真实压力）与 **复盘教练**（理性分析、七步框架）两种模式，确保体验与成长兼顾。

---

## 功能特性

### 🎭 沉浸式模拟
- 多角色同时登场，多方压力叠加
- 领导可以咆哮，同事可以阴阳怪气，客户可以无理取闹
- 模拟中会主动制造 **安全氛围破坏**、**影响力陷阱**、**三层冲突**（事实/情绪/身份）
- 每一句应对都会引发符合人设的连锁反应

### 🧠 结构复盘
七步复盘框架，从目标回顾到行动规划，将感性体验转化为可迁移的决策算法：

1. 回顾目标与初衷
2. 评估结果与关键时刻
3. 三层对话分析（事实层 / 感受层 / 身份层）
4. 影响策略拆解（互惠、承诺一致、权威……）
5. 关键对话质量复盘
6. 优势与短板归因
7. 总结规律与行动规划

### 📈 成长追踪
- 自动记录关键事件与反思笔记
- 多维度用户画像持续更新（性格、决策偏好、沟通风格）
- 职级晋升体系与里程碑管理
- 下一次模拟智能推荐

### 🔍 联网知识增强
需要时自动搜索最新的职场案例、管理理论和行业实践，确保模拟与指导始终紧贴现实。

---

## 快速开始

### 前置条件
- Claude Code CLI（推荐）或其他兼容的 Claude AI 终端
- Git

### 安装与启动

```bash
# 克隆项目
git clone <你的仓库地址>
cd 职场成长模拟

# 启动对话（Claude Code 环境下）
claude
```

首次启动时，系统会自动执行 **入职评估**——以教练口吻了解你的当前职位、工作年限、职场困惑等，初始化你的专属档案，并开启第一个模拟场景。

---

## 使用指南

### 入职评估

首次使用，系统会通过一系列问题了解你的背景：

> "欢迎来到职场镜鉴。在你现在的职位上，有没有哪一类人是你最不想打交道的？回忆一下，上一次你感到'当时不知道该怎么回应'的职场场景是什么？"

根据你的回答，系统会初始化 `user_profile.md` 和 `growth_plan.md`，并将你定位到对应的职级阶段。

### 沉浸模拟

系统会明确告知：

> "现在进入模拟场景。你面对的将是[角色名/身份]。当你需要暂停或复盘时，请说'复盘'或'跳出'。"

然后就完全代入角色，用角色的口吻、用词、节奏说话。不解释、不提示、不妥协。

### 复盘教练

任何时候发出以下指令，系统会立刻跳出角色：

- "复盘" / "教练" / "停下来分析"
- "刚才我错在哪里"
- "帮我分析一下这个场景"

系统会切换为理性、温暖、洞察力强的教练，按七步框架带你完成深度复盘。

### 进阶建议

- **不要追求"赢"**——模拟的目的不是打败角色，而是暴露自己的盲区
- **试试不同的应对方式**——同一场景可以重试，系统会调整反应细节但保留核心困难
- **在现实工作中练习**——复盘中总结的小行动，才是真正的成长杠杆

---

## 成长体系

### 六阶段晋升路径

| 阶段 | 核心转型 | 典型场景 | 训练能力 |
|------|---------|---------|---------|
| **管理自我**（小职员） | 依赖他人 → 高效自我管理 | 冲突任务、被抢功、催供应商 | 执行力、情绪管理、权益保护 |
| **管理他人**（基层主管） | 自己做好 → 通过他人完成 | 带低士气团队、辞退下属、资源博弈 | 人员管理、艰难对话、授权 |
| **管理经理人员**（中层） | 战术执行 → 战略解码 | 部门合并、模糊战略执行、利益平衡 | 政治智慧、培养管理者、资源分配 |
| **管理职能部门**（高层） | 管理确定性 → 领导不确定性 | 董事会质疑、危机公关、裁撤业务线 | 决策定力、愿景沟通 |
| **管理事业部/业务群** | 从运营到战略领导 | 多业务线协同、战略转型 | 战略思维、组织设计 |
| **集团高管/CEO** | 从战略到使命驱动 | 文化塑造、行业变革、终极责任 | 价值观领导、系统思维 |

每一阶段后期设有 **升阶评估**——一场由多个麻烦角色同时登场的复合型高压模拟，通过后方可进入下一阶段。

### 用户档案系统

`user_profile.md` 记录六大维度：
- **性格画像**：内外向、冒进/保守、情绪稳定度、冲突应对模式
- **决策偏好**：直觉 vs 数据、独断 vs 民主、短期 vs 长期
- **沟通风格**：直接/婉转、书面/口头、影响策略偏好
- **优势领域**：已展现的核心才干
- **致命短板**：阻碍发展的关键弱点
- **关键事件**：重大决策与反思笔记

### 成长规划

`growth_plan.md` 包含当前阶段、核心挑战、近期目标、已完成里程碑和下一场景推荐。每次对话结束，系统会自动更新这两个文件。

---

## 角色库一览

系统内置 20+ 职场人格原型，可任意组合、同时登场：

**领导类**
- 蛮横狼性老板 · 狡猾甩锅上级 · 盲目乐观空想家 · 完美主义者 · 阴晴不定压力怪

**同事类**
- 表面配合背地拆台的竞争者 · 明哲保身老油条 · 善良但盲从的新人 · 信息把关人 · 越级汇报投机者

**供应商/客户类**
- 随意变更需求的甲方 · 拖延交付的乙方 · 索要回扣的采购 · 威胁投诉的难缠用户 · 信息差压价的中间商

**下属类**（晋升后解锁）
- 能力强的刺头 · 勤奋但做错方向的老实人 · 意图架空的副手 · 关键时刻提离职的核心骨干

---

## 技术栈

- **AI 引擎**：Claude AI（通过 CLAUDE.md 指令驱动）
- **配置文件格式**：Markdown + YAML frontmatter
- **用户数据**：本地 Markdown 文件（`user_profile.md` + `growth_plan.md`）
- **知识增强**：可选的联网搜索能力
- **版本控制**：Git

---

## 项目结构

```
f:\Documents\职场成长模拟\
├── README.md                 # 本文件
├── CLAUDE.md                 # 系统指令（AI 行为定义）
├── .gitignore                # Git 忽略规则
├── user_profile.md           # 动态用户档案
└── growth_plan.md            # 阶段成长规划与里程碑
```

---

## 自定义与扩展

### 修改角色库
编辑 `CLAUDE.md` 中的"角色扮演库"部分，可以增删或调整角色设定。

### 定制复盘框架
`CLAUDE.md` 中的七步复盘框架可以按需调整——例如增加"利益相关者分析"或"备选方案评估"步骤。

### 调整难度曲线
修改 `CLAUDE.md` 中的"难度递进与阶段转型要求"表格，可以自定义各阶段的转型要求和晋升条件。

### 添加行业特定场景
在 `CLAUDE.md` 中增加行业特定的角色或场景设定（如医疗、金融、互联网等），让模拟更贴近你的行业背景。

---

## 隐私声明

- 所有用户数据（档案、成长记录）**仅存储在本地**，不会上传至任何服务器
- 对话内容仅在 Claude AI 会话期间处理，会话结束后不会被保留
- 如需联网搜索知识，系统会提示你授权

---

## 许可证

本项目采用 MIT 许可证。详情请参见 `LICENSE` 文件。

---

## 致谢

「职场镜鉴」的成长框架参考了以下经典理论：

- **《领导梯队》（The Leadership Pipeline）**—— Ram Charan、Stephen Drotter、James Noel 著，六阶段领导力转型框架
- **《关键对话》（Crucial Conversations）**—— Patterson 等人著，高难度对话方法论
- **《影响策略》（Influence: The Psychology of Persuasion）**—— Robert Cialdini 著，影响力六大原则
- **《原则》（Principles）**—— Ray Dalio 著，"痛苦 + 反思 = 进步"核心理念

---

> 职场没有彩排，但这里有。摔倒了，不丢人；学到了，就赚了。

---

---

# CareerMirror · Multi-Role Simulation Growth System

> **Pain + Reflection = Progress**

**CareerMirror** is a multi-role workplace simulation and growth companion system built on Claude AI. By realistically recreating the kinds of difficult people and situations you encounter at work, it lets you experience failure, reflect, and grow in a safe environment — evolving from a naive junior employee into a composed and savvy leader.

---

## Table of Contents

- [Why](#why)
- [Core Philosophy](#core-philosophy)
- [Features](#features)
- [Quick Start](#quick-start)
- [User Guide](#user-guide)
- [Growth System](#growth-system)
- [Character Roster](#character-roster)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Customization](#customization)
- [Privacy](#privacy)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Why

CareerMirror was born from a simple observation: **most workplace pain comes from not having experienced the situation in a safe environment beforehand.**

- Credit stolen and you don't know how to push back?
- Vague instructions from your boss and you're afraid to ask?
- Pressure from leadership and all you can say is "OK"?
- Being used as a pawn in cross-department politics?

Why experiment with your actual career when you can fall flat on your face in a simulator first — then take those lessons into the real world?

### Who Is This For

| Audience | What It Solves |
|----------|----------------|
| Junior employees (0-3 yrs) | Build boundaries, learn upward management, protect yourself |
| First-line & mid managers | Practice difficult conversations, delegation, cross-team negotiation |
| Senior leaders | Boardroom challenges, crisis management, cultural transformation |
| Career transitioners | Safely rehearse the mindset and behaviors of your new role |

---

## Core Philosophy

### Radical Realism
Every character acts like a real person — self-interested, evasive, emotional, ambiguous, pressure-inducing. No idealized collaboration.

### Progressive Difficulty
Challenge complexity scales with your current career stage. Each phase demands transformation in working mindset, time application, and leadership skills.

### Safe to Fail
Your mistakes have no real-world consequences. Every failure becomes a learning loop: **Pain + Reflection = Progress**.

### Profile-Driven
All interactions are personalized through a dynamic user profile. The system designs each simulation based on your strengths, behavior patterns, and decision-making style.

### Dual Mode
Strict separation between **Immersive Simulation** (in-character, real pressure) and **Reflection Coach** (rational analysis, structured framework).

---

## Features

### 🎭 Immersive Simulation
- Multiple characters on stage simultaneously, layered pressure
- Bosses can rage, colleagues can be passive-aggressive, clients can be unreasonable
- Actively generates **psychological unsafe氛围**, **influence traps**, **three-layer conflict** (facts / emotions / identity)
- Every response triggers a chain reaction consistent with each character's personality

### 🧠 Structured Reflection
A 7-step framework that turns emotional experience into transferable decision algorithms:

1.回顾 Original goals and intentions
2. Evaluate outcomes and key moments
3. Three-layer dialogue analysis (facts / feelings / identity)
4. Influence tactic breakdown (reciprocity, commitment & consistency, authority…)
5. Dialogue quality review under pressure
6. Strengths and weaknesses attribution
7. Pattern recognition and action plan

### 📈 Growth Tracking
- Automatic logging of key events and reflection notes
- Multi-dimensional user profile continuously updated (personality, decision preferences, communication style)
- Career stage progression with milestone management
- Intelligent next-simulation recommendations

### 🔍 Web-Enhanced Knowledge
When needed, automatically searches for latest workplace cases, management theories, and industry practices to keep simulations grounded in reality.

---

## Quick Start

### Prerequisites
- Claude Code CLI (recommended) or other compatible Claude AI terminal
- Git

### Install & Launch

```bash
git clone <your-repo-url>
cd CareerMirror

# Start a conversation (in Claude Code)
claude
```

On first launch, the system automatically runs an **Onboarding Assessment** — a coaching-style conversation to understand your current role, experience, and pain points. It then initializes your profile and launches your first simulation.

---

## User Guide

### Onboarding

The system asks a series of questions to understand your background:

> "Welcome to CareerMirror. In your current role, what type of person do you find hardest to deal with? Think back to a recent situation where you felt 'I didn't know how to respond' — what happened?"

Based on your answers, it creates `user_profile.md` and `growth_plan.md` and places you at the appropriate career stage.

### Immersive Simulation

The system announces clearly:

> "You are now entering a simulation. You will be dealing with [character name/role]. When you need to pause or debrief, say 'reflect' or 'step out'."

Then it fully embodies the character — their tone, vocabulary, rhythm. No explanations, no hints, no compromise.

### Reflection Coach

Say any of these to snap out of character:

- "Reflect" / "Coach" / "Step out"
- "Where did I go wrong?"
- "Analyze this scenario for me"

The system switches to a rational, warm, insightful coach and walks you through a deep 7-step debrief.

### Pro Tips

- **Don't try to "win"** — the goal isn't to beat the characters, it's to uncover your blind spots
- **Try different approaches** — replay the same scenario; the system adjusts character responses while keeping the core challenge intact
- **Practice in real life** — the small actions you identify during reflection are the real growth杠杆

---

## Growth System

### Six-Stage Career Ladder

| Stage | Core Transformation | Typical Scenarios | Skills Trained |
|-------|-------------------|-------------------|----------------|
| **Managing Self** (Junior) | Dependent → Self-sufficient | Conflicting tasks, credit theft, vendor pressure | Execution, emotional control, self-advocacy |
| **Managing Others** (Team Lead) | Doer → Enabler | Low-morale team, firing, resource negotiation | People management, difficult conversations, delegation |
| **Managing Managers** (Mid-Mgr) | Tactical → Strategic | Dept merger, vague strategy, interest balancing | Political savvy, developing managers, resource allocation |
| **Function/Division Head** (Senior) | Certainty → Uncertainty | Board scrutiny, crisis PR, killing a business line | Decision courage, vision communication |
| **Business Group Leader** | Operational → Strategic leadership | Multi-business synergy, strategic transformation | Strategic thinking, org design |
| **Enterprise/CEO** | Strategic → Mission-driven | Culture shaping, industry change, ultimate accountability | Values-based leadership, systems thinking |

Each stage ends with a **Promotion Assessment** — a high-pressure composite simulation with multiple difficult characters on stage simultaneously. Pass it to advance.

### User Profile

`user_profile.md` captures six dimensions:
- **Personality portrait**: Introvert/Extrovert, risk appetite, emotional stability, conflict response pattern
- **Decision preference**: Intuition vs data, autocratic vs democratic, short-term vs long-term
- **Communication style**: Direct/indirect, written/verbal, influence strategy偏好
- **Strengths**: Demonstrated core talents
- **Critical weaknesses**: Recurring patterns that block growth
- **Key events**: Major decisions and reflection notes

### Growth Plan

`growth_plan.md` contains current stage, core challenges, near-term goals, completed milestones, and recommended next scenarios. Both files are updated automatically after every session.

---

## Character Roster

20+ workplace personality archetypes — mix and match freely:

**Bosses**
- Aggressive wolf-culture boss · Cunning blame-shifter · Blind optimist · Micromanaging perfectionist · Mood-swing pressure machine

**Peers**
- Saboteur · Clock-watcher · Well-meaning but clueless newbie · Information gatekeeper · Credit-stealing brown-noser

**External**
- Scope-creeping client · Delay-artist vendor · Kickback-hinting procurement · Complaint-threatening user · Information-arbitrage intermediary

**Subordinates** (unlocked after promotion)
- Talented but arrogant · Hardworking but directionless · Deputy angling to undermine you · Key employee threatening to quit at the worst moment

---

## Tech Stack

- **AI Engine**: Claude AI (driven by CLAUDE.md instructions)
- **Config Format**: Markdown + YAML frontmatter
- **User Data**: Local Markdown files (`user_profile.md` + `growth_plan.md`)
- **Knowledge Enhancement**: Optional web search capability
- **Version Control**: Git

---

## Project Structure

```
f:\Documents\职场成长模拟\
├── README.md                 # This file
├── CLAUDE.md                 # System instructions (AI behavior definition)
├── .gitignore                # Git ignore rules
├── user_profile.md           # Dynamic user profile
└── growth_plan.md            # Stage growth plan & milestones
```

---

## Customization

### Modify Character Roster
Edit the "角色扮演库" section in `CLAUDE.md` to add, remove, or adjust character archetypes.

### Customize Reflection Framework
The 7-step framework in `CLAUDE.md` can be extended — add steps like "Stakeholder Analysis" or "Alternative Evaluation."

### Adjust Difficulty Curve
Modify the "难度递进与阶段转型要求" table in `CLAUDE.md` to redefine stage transitions and promotion criteria.

### Add Industry-Specific Scenarios
Extend `CLAUDE.md` with industry-specific characters and scenarios (healthcare, finance, tech, etc.) to make simulations more relevant to your field.

---

## Privacy

- All user data (profile, growth records) is **stored locally only** — never uploaded to any server
- Conversation content is processed only during your Claude AI session and is not retained afterward
- Web search requires your authorization

---

## License

MIT License. See `LICENSE` file for details.

---

## Acknowledgments

CareerMirror draws inspiration from these classic frameworks:

- **The Leadership Pipeline** — Ram Charan, Stephen Drotter & James Noel (six-stage leadership transition model)
- **Crucial Conversations** — Patterson et al. (difficult dialogue methodology)
- **Influence: The Psychology of Persuasion** — Robert Cialdini (six principles of influence)
- **Principles** — Ray Dalio ("Pain + Reflection = Progress" core philosophy)

---

> There are no dress rehearsals in a real career — but here, there are. Fall down, no shame. Learn something, you win.
