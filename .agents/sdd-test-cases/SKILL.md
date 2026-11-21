---
name: sdd-test-cases
description: Generate a structured Markdown test case document from SDD design documents such as design.md/spec-design.md plus PRD Markdown files. Use when the user asks to create test cases, QA cases, testing checklist, validation scenarios, test-case.md, or 测试用例.md from PRD and SDD design artifacts. Produces Excel-like Markdown tables with executable functional, negative, boundary, permission, data, integration, and regression test cases suitable for QA execution.
---

# SDD Test Cases

## Overview

Use this skill to turn PRD + SDD design material into a Markdown test case document. The Markdown should read like an Excel QA execution sheet: one test case per row, stable columns, concise cell content, and grouped sections when multiple modules exist.

## Inputs

Read all user-provided source files before generating test cases:

- PRD Markdown: product goals, user stories, flows, UI states, functional requirements, edge cases.
- `design.md` or `spec-design.md`: implementation design, constraints, APIs, data model, processing flow, acceptance criteria.
- Optional: existing `spec-plan.md`, bug reports, screenshots, current behavior docs, or an example Excel test-case file if the user provides or references one.

If the user provides only one source, proceed and list assumptions. If critical behavior is unclear, ask at most 2 questions; otherwise add it to "待确认问题".

## Workflow

1. Extract requirement inventory.
   - Identify modules, user roles, core flows, decisions, states, validation rules, permissions, dependencies, and non-functional constraints.
   - Give each testable requirement a short trace ID, for example `REQ-LOGIN-001`.

2. Build test coverage.
   - Cover happy paths for each core flow.
   - Cover negative and validation paths.
   - Cover edge cases and boundary values.
   - Cover permissions and data visibility.
   - Cover integration points and third-party dependencies.
   - Cover async/retry/fallback behavior.
   - Cover compatibility/performance/security only when relevant to the sources.

3. Produce a Markdown test case document in Chinese by default.
   - Use `references/test-cases-template.md`.
   - If the user provides or references an existing Excel test-case file, inspect its sheet names and first-row headers, then mirror that structure in Markdown tables.
   - Prefer Excel-like tables for executable test cases.
   - Use stable case IDs that fit the module, for example `scrm-001`, `crm001`, `PIMS-0001`, or `TC-<MODULE>-001`.
   - Use the Excel-style level values `高`, `中`, `低` unless the source explicitly uses `P0`, `P1`, `P2`.
   - Include tester-facing test types such as `界面元素`, `初始化检查`, `功能按钮`, `业务逻辑`, `权限`, `异常校验`, `边界值`, `集成`, `回归`, `性能`.

4. Ensure test cases are executable.
   - Each case must have preconditions, test data, steps, expected results, and source trace in `备注` when traceability is useful.
   - Do not write vague cases like "test normal behavior".
   - Keep one main assertion per case when possible.
   - Split long flows into multiple cases if expected results differ.

5. Save output if requested.
   - If source lives under `spec/product/`, default output path can be `spec/test/<feature-name>-test-cases.md`.
   - If the user names an output directory, write there.
   - If no file write is requested, respond with the document content.

## Excel-Like Markdown Format

Default to this table structure unless the user provides a different Excel reference:

| 用例编号 | 所属模块 | 测试类型 | 标题 | 级别 | 前置条件 | 测试数据 | 操作步骤 | 预期结果 | 实际结果 | 第一轮测试时间 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Column guidance:

- `用例编号`: use a stable prefix and zero-padded sequence.
- `所属模块`: use the product area or feature submodule, not the technical package name.
- `测试类型`: classify the case by tester-facing intent.
- `标题`: write a short action/result-oriented title.
- `级别`: use `高`, `中`, `低`; prioritize happy paths, permission/security, data loss, and release blockers as `高`.
- `前置条件`: include login state, feature flags, seeded data, permissions, or configuration.
- `测试数据`: use `/` when no special data is required; otherwise provide concrete sample values.
- `操作步骤`: keep numbered steps inside one table cell using `<br>` line breaks, for example `1. 打开页面<br>2. 点击保存`.
- `预期结果`: number expected outcomes when multiple assertions are needed.
- `实际结果`, `第一轮测试时间`: leave blank unless the source already provides execution results.
- `备注`: put requirement trace IDs, assumptions, dependencies, or open questions here.

For large features, add short sections before the tables only when helpful:

- `## 测试范围`: in-scope, out-of-scope, assumptions, and open questions.
- `## 测试数据说明`: shared accounts, roles, fixtures, or environment notes.
- One table section per major module or Excel-like sheet, for example `## scrm`, `## ai`, `## crm`, `## PIMS2.0`, or a domain-specific module name from the source docs.

## Coverage Checklist

Use this checklist before finalizing:

- [ ] Every PRD core flow has at least one high-priority happy-path case.
- [ ] Every decision branch has a positive and negative case when meaningful.
- [ ] Every validation rule has at least one failure case.
- [ ] Every permission/data-scope rule has a case.
- [ ] Every external dependency failure has a case.
- [ ] Every async/fallback/retry behavior has a case.
- [ ] Every acceptance criterion maps to at least one test case.
- [ ] Open questions are listed instead of silently assumed.

## Output Rules

- Keep product language and test language separate from implementation speculation.
- Use concrete data examples when available.
- Mark assumptions explicitly with `假设：...`.
- Do not invent hidden requirements; add them to "待确认问题".
- Do not include automated test code unless the user asks for it.
- Do not overfit to one UI framework; focus on observable behavior.
- Keep one test case per Markdown table row and avoid merged-cell style formatting.
- Use `<br>` for multi-line cell content so the Markdown table remains readable.

## References

- Read `references/test-cases-template.md` when producing the final test case document.
