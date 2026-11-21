---
name: sdd-executing-plans
description: "按 spec-plan.md 实施计划自动执行，包含验证、失败停止与全局 spec 同步"
---

# Executing Plans

## Arguments Handling

若用户给出了计划文件路径，直接使用；否则按 Phase 1 的计划选择流程进行。

## Phases

Execute each phase in order:

### Phase 1 — Plan Loading

Read [plan-loading](references/plan-loading.md) and execute.

### Phase 2 — Execution

Read [execution-loop](references/execution-loop.md) and execute.

### Phase 3 — Completion

Read [completion](references/completion.md) and execute.

## Core Rules

- **No git operations** — no branch, commit, merge, or push
- **Never skip verifications** — every check step must run
- **Stop when blocked** — don't guess, halt execution immediately
- **Sync global spec after successful execution** — if `spec/global/` exists and the plan completed successfully, update the relevant global documents before the final completion message. Use the completed requirement's title and date so future work can identify when and why global knowledge changed.

## Global Spec Sync Requirement

When Phase 3 runs after a successful plan execution, check whether the current project contains `spec/global/`.

- If `spec/global/` does not exist, skip global sync and mention that no global spec was present.
- If execution was blocked or verification failed, do not update global documents; mention that global sync was skipped because the plan did not complete.
- If `spec/global/` exists and execution succeeded, follow the Global Spec Sync steps in [completion](references/completion.md).

The sync must create a requirement title for this run:

1. Prefer the title from `spec-design.md`.
2. If unavailable, use the title from `spec-plan.md`.
3. If unavailable, derive a concise title from the feature folder name.
4. If still unclear, generate a short Chinese title from the completed changes.

Every global update must include the current date and the requirement title, so later readers can answer: "what changed, when, and because of which requirement?"

## Completion Message

After cleanup, output to the user with the actual plan path:

    ✅ 执行完成，详见摘要。

    **建议下一步：**
    1. 新开会话
    2. 加载 skill `sdd-plan-human-verify`（输入框以 `/` 选择），参数：`path/to/spec-plan.md`

Replace `path/to/spec-plan.md` with the actual plan file path.
