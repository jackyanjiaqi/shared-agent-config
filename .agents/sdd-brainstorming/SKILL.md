---
name: sdd-brainstorming
description: "通过协作对话把需求想法转化为设计方案文档（spec/feature_*/spec-design.md）。在需求模糊、需要设计先行时使用。"
---

# Brainstorming Ideas Into Designs

## Arguments Handling

若用户本次消息中给出了需求描述，把它作为贯穿全流程的初始需求上下文；否则按常规问答流程开始。

## Steps

Execute each step in order:

### Step 1 — Determine intent

用 `ask_user_question` 提问：「新建需求」还是「更新已有需求」。然后读 [id-rules](references/id-rules.md)，按用户意图走对应流程。

### Step 2 — Check existing doc

用 `glob` 在项目根目录匹配 `spec/feature_*/spec-design.md` 查找已有设计文档。若目标 `spec/feature_YYYYMMDD_FNNN_topic/spec-design.md` 已存在，用 `read` 读取，稍后做智能合并。

### Step 3 — Load project context

用 `skill` 工具加载 `sdd-global-read`，读取全局上下文。

### Step 4 — Clarifying questions

Ask 1-2 related questions at a time via `ask_user_question`. Continue asking until you thoroughly understand the requirement details. Prefer multiple choice when possible. Focus on: purpose, constraints, success criteria, edge cases. Move to the next step when you can clearly describe the solution's core architecture and key decisions.

### Step 5 — Propose approaches

Propose 2-3 approaches with trade-offs and your recommendation. Lead with the recommended option.

### Step 6 — Present, approve & write

Present the design in sections, scaling each to its complexity (a few sentences if straightforward, up to 200-300 words if nuanced). Use `ask_user_question` after each section to confirm. Be ready to go back and revise.

Once approved:

- Read [template](references/template.md) for the document template. Write to `spec/feature_YYYYMMDD_FNNN_topic/spec-design.md` in Chinese.
  - **New doc**: write directly
  - **Existing doc**: show change summary, get confirmation via `ask_user_question`, then overwrite with smart-merged content

Do NOT commit to git.

## Core Principles

- **YAGNI** — Remove unnecessary features from designs ruthlessly
- **交互一律用 `ask_user_question`** — 不要用纯文本提问，始终使用结构化提问工具
- **Chinese design docs** — Design documents and user-facing interactions are in Chinese
- **Flexible depth** — Scale process depth to requirement complexity; simple projects get short designs, complex ones get thorough treatment. Steps 4 and 5 may be condensed or skipped for obvious, straightforward requirements.
- **Constraint compliance** — New designs must comply with `spec/global/constraints.md` and `spec/global/architecture.md`; if deviations are needed, note them explicitly in the design doc
- **Overlap detection** — After reading `spec/global/features.md`, identify overlapping functionality and reusable modules; tag dependencies when proposing approaches. If a highly overlapping existing feature is found, alert the user via `ask_user_question` and let them decide whether to continue as new or switch to updating the existing one

## Completion Message

After the design doc is written, output to the user with the actual feature path:

    ✅ 设计文档已写入 `spec/feature_YYYYMMDD_FNNN_topic/spec-design.md`

    **建议下一步：**
    1. 新开会话
    2. 加载 skill `sdd-writing-plans`（输入框以 `/` 选择），参数：`spec/feature_YYYYMMDD_FNNN_topic/spec-design.md`
