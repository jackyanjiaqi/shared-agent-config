# Completion

**Always runs — whether execution completed successfully or was blocked.**

## Resource Cleanup

Terminate all background services started during execution. **Only clean up processes started by this skill** — never touch pre-existing services.

- For each port used by a service this skill started, run via `Bash`: `lsof -ti:PORT | xargs kill 2>/dev/null`
- If still alive after 2s, use `kill -9`
- If no services were started during execution, skip cleanup entirely

Output: `已清理。` or `无需清理。` On partial failure: `（部分未能清理，请手动处理）`

## Global Spec Sync

Run this step after resource cleanup and before the execution summary.

### When to run

- If `spec/global/` does not exist, skip this step and record `Global Spec: 未发现 spec/global/，无需更新`.
- If the plan is blocked, verification failed, or execution did not complete successfully, do not modify global files. Record `Global Spec: 执行未完成，已跳过更新`.
- If `spec/global/` exists and the plan completed successfully, update the relevant global documents.

### Requirement title

Create a title for this completed requirement. Use this priority:

1. First heading or explicit title in the related `spec-design.md`.
2. First heading or explicit title in the current `spec-plan.md`.
3. Feature folder name, converted into a readable title.
4. A concise generated Chinese title based on the implemented changes.

Use the current date in `YYYY-MM-DD` format. Each global update must make the date and title visible.

### Which global files to update

Update only the files affected by long-lived knowledge:

- `spec/global/features.md`: update when the implementation adds, removes, or changes a durable product/framework capability.
- `spec/global/architecture.md`: update when module boundaries, request/data flow, service registration, job scheduling, storage, external integrations, or deployment topology change.
- `spec/global/constraints.md`: update when the work creates or clarifies a rule future work must follow.
- `spec/global/overview.md`: update only when project goals, core users, external system boundaries, or top-level business flows changed.
- `spec/global/index.md`: always update when global sync runs. Record the date, requirement title, plan path, updated global files, and a short summary.

Do not copy the whole feature plan into global docs. Global docs contain stable project knowledge, not task-by-task implementation logs.

### Change record format

If a global document has no `## 变更记录` section, append one near the end before the final footer if possible. Add entries in this format:

```markdown
## 变更记录

### YYYY-MM-DD - 需求标题
- 来源需求: `path/to/spec-plan.md`
- 更新内容: 一句话说明本次对该全局文档沉淀了什么长期知识。
```

For `spec/global/index.md`, add or update a table row when possible:

```markdown
| YYYY-MM-DD | 需求标题 | `path/to/spec-plan.md` | features.md, architecture.md | 一句话摘要 |
```

### Sync summary

Record the result for the final execution summary:

- `Global Spec: 已更新 features.md, architecture.md, constraints.md, index.md`
- `Global Spec: 已检查，无长期知识变更`
- `Global Spec: 未发现 spec/global/，无需更新`
- `Global Spec: 执行未完成，已跳过更新`

## Execution Summary

Print a concise summary:

```
## 执行摘要
- 任务: X 完成 / Y 总计
- 新建文件: [列表]
- 修改文件: [列表]
- Global Spec: [已更新/已检查/无需更新/已跳过，以及涉及的文件]
- 🧹 资源清理: 已清理 | 无需清理 | （部分未能清理，请手动处理）
```

If blocked, also include:

```
## 阻塞信息
- 任务: [Task 编号和名称]
- 失败项: [失败的步骤或检查项]
- 最后错误: [简要描述]
```
