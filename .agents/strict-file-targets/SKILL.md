---
name: strict-file-targets
description: Enforce exact user-specified file and directory targets. Use when the user names a specific file path, asks to create or write into a specific file, corrects a previous wrong target, says not to modify similar files, when there are similarly named files that could be confused, or when the user asks to create/update/write skill content and the target skills directory could be either project-local or external.
---

# Strict File Targets

## Core Rule

Treat an explicit user-provided file or directory path as an instruction, not a search hint.

If the user says to write `translation/receive/PERF-REFACTOR2.md`, write exactly that file. If it does not exist, create it. Do not silently redirect the work to `PERF-REFACTOR-2.md`, `PERF-REFACTOR.md`, or any other similar existing file.

## Skill Directory Rule

When the user asks to create, update, or write a skill and does not explicitly provide a directory, prefer the current project's skill root, which contains one directory per skill. Paths in the examples below are relative to this skill's directory.

Use project-local targets such as:

- `../<skill-name>/SKILL.md`
- `../<skill-name>/references/...`
- `../<skill-name>/scripts/...`

Only use the user-level skill root when the user explicitly asks for a user-wide skill: `$DSH_HOME/skills`, configured by the local launcher. Do not read or write other tools' skill directories (such as `.cursor/skills` or `.codex/skills`) unless the user explicitly specifies that path.

If a skill already exists both in the project and in another directory, treat the project-local skill as the default target. Mention the other copy only if it affects the user's request, and do not touch it without explicit instruction.

## Required Workflow

1. Extract the exact target path or filename from the latest user request.
2. Normalize only path separators and relative workspace resolution. Do not change spelling, punctuation, hyphenation, numbering, casing, or extension.
3. Before editing, state the resolved target and action in one short update:
   - `Target: translation/receive/PERF-REFACTOR2.md. Action: create.`
   - `Target: SKILL.md (relative to this skill directory). Action: update.`
4. Check whether the exact target exists.
5. If the exact target does not exist and the user asked to create/write it, create that exact target.
6. If similarly named files exist, mention them only as context or risk. Do not modify them unless the user explicitly names them too.
7. After editing, verify the diff/status only includes the intended exact target paths unless generated outputs are explicitly required.

## Prohibited Behavior

Do not:

- Treat a precise path as a fuzzy search query.
- Substitute an existing similarly named file for a non-existing requested file.
- Assume the user made a typo because a near match exists.
- Append to a related document when the user asked for a new file.
- Rename the requested file to fit local naming conventions.
- Modify generated or sibling files to "keep things consistent" unless the user asked for that or project tooling requires it.

## Ambiguity Rules

Ask a concise clarification before editing only when the target cannot be resolved safely.

Clarify when:

- The user gives multiple conflicting exact paths.
- The path points outside the permitted workspace.
- The user says "that file" and there is no clear latest file reference.
- The exact path exists as both a file and directory candidate.

Do not clarify when:

- The exact path is missing but the user asked to create or write it.
- A similar existing file is present.
- The file name differs only by a hyphen, suffix, number, or capitalization from an existing file.

## Recovery Rules

If you realize you edited the wrong target:

1. Stop immediately.
2. Report the incorrect file and the intended file.
3. Do not revert user changes blindly.
4. If the mistaken edit is entirely yours and isolated, ask whether to revert or move the content.
5. Create or update the exact requested target after the user confirms the recovery path, unless the exact correction is safe and does not touch user work.

## Examples

User: `写入 PERF-REFACTOR2.md`

Correct:

- Create or update `PERF-REFACTOR2.md`.
- Do not edit `PERF-REFACTOR-2.md`.

User: `新建 translation/receive/PERF-REFACTOR2.md，不要追加`

Correct:

- Create `translation/receive/PERF-REFACTOR2.md`.
- If `translation/receive/PERF-REFACTOR-2.md` exists, leave it untouched.

User: `把内容加到现有 PERF-REFACTOR-2.md`

Correct:

- Update exactly `PERF-REFACTOR-2.md`.
- Do not create `PERF-REFACTOR2.md`.

## Final Check

Before final response, run or inspect a targeted status/diff for the exact target paths. In the final answer, name the exact file that changed.
