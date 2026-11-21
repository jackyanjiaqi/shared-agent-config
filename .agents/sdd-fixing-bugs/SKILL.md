---
name: sdd-fixing-bugs
description: "Follow an SDD-style bug fixing SOP: synchronize bug context, analyze root cause before coding, align on a fix plan, make a narrowly scoped repair, and close with validation. Use when the user asks to fix a bug, debug an issue, investigate incorrect behavior, or references SDD bug fixing."
---

# SDD Fixing Bugs

## Core Rule

Treat the AI as strong at code but new to the product. Before changing code, make sure the product logic, reproduction path, actual result, and expected result are clear.

Do not jump directly into edits. This skill has two required user-confirmation gates:

1. Diagnosis confirmation: after investigation, list the wrong or suspicious files, explain the reason for each file, cite the evidence, and wait for the user to confirm the diagnosis.
2. Modification confirmation: after the diagnosis is confirmed, state the exact files to change, the intended edits, expected behavior, validation plan, and risks, then wait for the user to confirm before editing.

Only skip a gate when the user explicitly says to skip confirmation for this bug in the current turn.

Use button-style confirmation whenever the `request_user_input` tool is available:

- Ask one confirmation question at a time.
- For diagnosis confirmation, provide choices:
  - "Confirm diagnosis" as the recommended option.
  - "Revise diagnosis" as the alternative option.
- For modification confirmation, provide choices:
  - "Confirm changes" as the recommended option.
  - "Revise plan" as the alternative option.
- Do not treat silence, a status question, or unrelated text as confirmation.

If `request_user_input` is not available in the current mode or tool list, fall back to a plain-text confirmation prompt with the same two choices and wait for an explicit user reply.

## Workflow

### 1. Context Synchronization

Gather enough context before analysis:

- Reproduction steps, specific to clicks, inputs, operation order, API calls, commands, or data state.
- Actual result vs expected result.
- Product feature and business logic involved.
- Definitions of domain terms that may be ambiguous.
- Screenshots, logs, stack traces, request/response payloads, or code snippets if available.
- Environment details when relevant: browser, OS, branch, deployment env, feature flags, database state, external services.

If key information is missing, ask targeted questions first. If the issue can be investigated from code or logs, inspect those before asking broad questions.

### 2. Root Cause Analysis

Analyze first, do not edit yet.

- List likely causes, preferably ordered by probability.
- Tie each hypothesis to evidence from code, logs, config, tests, or runtime behavior.
- Identify what would disprove each likely hypothesis.
- If the user corrects product logic or reproduction details, update the analysis before proceeding.

End this phase with a required user-facing diagnosis report:

- Wrong or suspicious files: list each file or module that appears responsible.
- Reason: explain why each file is implicated.
- Evidence: cite relevant code paths, logs, runtime behavior, or request/response details.
- Proposed scope: name the files that likely need edits and any files that should only be read or validated.
- Confidence and uncertainty: say what is known and what could still disprove the diagnosis.

Wait for the user to confirm the diagnosis before moving to fix planning. Prefer a button-style `request_user_input` confirmation when available. If the user chooses "Revise diagnosis" or disagrees, update the analysis and present a revised diagnosis report.

### 3. Fix Plan Alignment

Before editing, state a concise plan:

- Which files or modules will change.
- Why those changes address the root cause.
- Expected behavior after the fix.
- Tests or validation commands to run.
- Any risks, edge cases, or alternatives if the fix is not straightforward.

For large cross-file changes, explain why the scope is necessary before making edits.

End this phase by asking for explicit modification confirmation. Prefer a button-style `request_user_input` confirmation when available. Do not edit files until the user confirms the plan. When falling back to text, a valid confirmation can be brief, such as "confirmed", "go ahead", "apply the fix", or an equivalent instruction.

### 4. Narrow Repair

Fix only this bug. Before editing, verify that the user has confirmed both:

- the diagnosis, including the wrong or suspicious files and reasons;
- the modification plan, including the files to change and validation approach.

If either confirmation is missing, stop and ask for it instead of editing.

- Do not make unrelated optimizations.
- Do not refactor code unless the refactor is required to fix the bug safely.
- Do not beautify unrelated code or change formatting across untouched areas.
- Preserve existing behavior outside the bug's scope.
- Work with user changes in the working tree; never revert unrelated changes.

Prefer the smallest change that directly addresses the verified root cause and fits existing project patterns.

### 5. Validation and Closeout

After the fix:

- Run the most relevant tests, linters, type checks, builds, or reproduction commands.
- If full validation is too expensive or unavailable, run focused validation and clearly state what was not run.
- Summarize what changed, what areas are affected, and whether any unrelated code was touched.
- Provide a verification plan the user can execute manually, including main flow, edge cases, and regression checks.

## Final Response Format

Keep the final response concise:

```markdown
已修复：[one-sentence bug outcome]

改动：
- [main change]
- [test or validation update if any]

验证：
- [command/result]
- [manual check if needed]

注意：
- [remaining risk or follow-up only if relevant]
```

If no code was changed because the task stopped at diagnosis, lead with the root cause and the next recommended action.
