# Plan Loading

## Plan Resolution

### If the user provided an argument (plan path or search term)

Resolve the argument to a plan file:

1. If the argument is a valid file path ending in `.md` and the file exists → use it directly
2. Otherwise, treat it as a **search term** — use `glob` with pattern `spec/feature_*{term}*/spec-plan.md`
   - 1 match → use it directly
   - Multiple matches → present via `ask_user_question` (same format as "no argument" flow below)
   - 0 matches → print error: `❌ 未找到匹配的计划文件: {term}` and abort

### If no argument was provided

1. Use `glob` with pattern `spec/feature_*/spec-plan.md` to find all plan files
2. Sort results by directory name alphabetically (feature directories contain dates, so alphabetical = chronological)
3. Decision based on result count:
   - **0 matches** → print error: `❌ 未找到任何计划文件` and abort
   - **1 match** → use it directly, skip selection
   - **Multiple matches** → take the **last 3** (most recent), use `read` on each to extract the first `#` heading as title, present via `ask_user_question`:
     - Each option label: `{directory name} - {plan title}`
     - User can type a custom path via "Other"

## Resume Detection

After reading the plan, scan all checkbox markers (`- [ ]` and `- [x]`):

- **If any `- [x]` exists** → **resumed execution**:
  - Find the first Task with at least one `- [ ]` step
  - Within that Task, identify the first unchecked step as the resume point
  - Print: `从 Task N: [任务名] 恢复执行，步骤: [步骤描述]`
  - Proceed directly to Phase 2

- **If all checkboxes are `- [ ]`** → **fresh execution**:
  - Print a brief summary (no confirmation needed):
    ```
    📋 开始执行: {Feature name} ({N} 个任务)
    ```
  - Proceed directly to Phase 2

## Constraints

- Follow plan steps exactly as written — do not reorder or improvise
