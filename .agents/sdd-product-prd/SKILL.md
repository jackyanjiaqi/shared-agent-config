---
name: sdd-product-prd
description: Convert a user-provided requirements Markdown file, rough product idea, or feature brief into a product-facing PRD package with requirement overview, user flows, Mermaid flowcharts, low-fidelity prototype/wireframe descriptions, open questions, and acceptance-ready product scope. Use before SDD design/planning when the user asks for PRD, product dialogue, requirement overview, flow diagram, prototype diagram, wireframe, or product requirements based on an md document.
---

# SDD Product PRD

## Overview

Use this skill to turn rough requirements into a product PRD package that can feed later SDD design and implementation planning. The output should clarify the product problem, user journey, feature scope, flows, edge cases, and prototype structure without jumping into technical architecture.

## Workflow

1. Read the provided requirements source first.
   - If the user names a Markdown file, read it before writing.
   - If no file is provided, use the conversation as source material.
   - Preserve important user wording, but rewrite into product language.

2. Identify product intent.
   - Who is the user?
   - What job are they trying to complete?
   - What pain or business goal drives this feature?
   - What is explicitly in scope, out of scope, and uncertain?

3. Ask at most 2 clarifying questions only when missing information blocks a useful PRD.
   - Prefer making labeled assumptions for minor gaps.
   - Put unresolved items in "待确认问题" instead of stopping unnecessarily.

4. Produce a PRD package in Chinese by default.
   - Use the template in `references/prd-output-template.md`.
   - Include a Mermaid flowchart for the main user/process flow.
   - Include low-fidelity prototype guidance using text wireframes. Use Mermaid only for flowcharts, not detailed UI mockups.
   - Keep implementation design separate; do not specify backend classes, database tables, or code structure unless the requirement explicitly asks for it.

5. Make the output useful for downstream SDD.
   - End with "后续可进入开发设计的信息" summarizing the inputs a design doc needs.
   - Call out product decisions, risks, dependencies, and acceptance criteria.
   - If the user wants files written, create or update a PRD markdown file near the source document or under `spec/product/`.

## Output Rules

- Lead with the product overview and scope before diagrams.
- Use concrete product names and feature names when available.
- Use role/action/result phrasing for user stories.
- Keep diagrams readable: 5-12 nodes for the main flow, split into multiple diagrams if needed.
- Prototype descriptions should name screens, primary controls, empty/loading/error states, and key copy.
- Avoid decorative or marketing language. PRD text should be decision-oriented.
- Use assumptions explicitly: `假设：...`
- Use concise acceptance criteria with checkboxes.

## Mermaid Flowchart Guidance

Use `flowchart TD` for process flows. Prefer simple node labels:

```mermaid
flowchart TD
  A[用户进入上传页] --> B[选择文件和处理方式]
  B --> C{校验通过?}
  C -- 否 --> D[展示错误和修正建议]
  C -- 是 --> E[开始处理]
  E --> F[展示结果和下载入口]
```

For role interactions, use subgraphs:

```mermaid
flowchart LR
  subgraph User[用户]
    A[提交需求]
  end
  subgraph System[系统]
    B[解析需求]
    C[生成 PRD]
  end
  A --> B --> C
```

## Prototype Guidance

Use low-fidelity text wireframes unless the user asks for a visual artifact. Each screen should include:

- 页面目标
- 主要区域
- 关键控件
- 状态: 默认、加载、成功、失败、空态
- 核心提示文案

Example:

```text
[上传处理页]
------------------------------------------------
标题: 自动去字幕
上传区: 选择视频 / 拖拽上传
处理方式: 模糊 | 裁剪 | AI修复
主按钮: 开始处理
状态区: 处理中、进度、错误、下载结果
------------------------------------------------
```

## References

- Read `references/prd-output-template.md` when producing a full PRD package.
