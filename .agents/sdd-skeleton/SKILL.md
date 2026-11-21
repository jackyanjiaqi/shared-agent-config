---
name: sdd-skeleton
description: "依据多入口骨架设计规范创建、同步、审查和迁移可独立运行的极简架构骨架；与项目内 sdd-global-read、sdd-global-change 配合，使骨架成为 spec/global 的可执行架构参照。用于骨架入口、平行骨架、模块拼装和需求或 BUG 的骨架影响评估；不替代业务实现或测试体系。"
---

# SDD Skeleton — Executable Architecture Companion

## Purpose and references

Maintain a small, independently runnable version of the project's architecture that a human can read, understand, modify, and demonstrate. Preserve architectural responsibilities and essential interactions while deliberately reducing business detail.

Read the design source before making skeleton decisions:

- In this delivery directory: [多入口骨架设计规范](多入口骨架设计规范.md).
- If this skill is installed elsewhere, resolve the source at `../../../plan/work-多入口骨架设计/多入口骨架设计规范.md` relative to this skill directory. Do not assume the sibling link survives relocation.
- Read `../sdd-global-read/SKILL.md` and `../sdd-global-change/SKILL.md` when using their workflows. These sibling paths are relative to this skill's directory.

Announce: “我正在使用 sdd-skeleton 技能，将全局架构与可运行的多入口骨架对齐。” Use Chinese for user-facing explanations, document content, and handoff reports.

This file describes a cooperative workflow. It does not install the skill, register commands, modify companion skills, or automatically add hooks to them. Until installed through the host's normal mechanism, use it by explicitly asking the agent to read and follow this file.

## Select the task and its boundaries

Infer the mode from the request; do not require a special command syntax.

| Request | Mode | Expected result |
| --- | --- | --- |
| Create an architecture demo or skeleton entry | Create | A minimal runnable path and startup command |
| Change a feature or fix a bug while maintaining its skeleton | Sync | An impact decision and necessary skeleton changes |
| Check documentation, skeleton, and business structure | Inspect | Evidence and discrepancies; no edits unless requested |
| Compare another backend, transport, streaming model, or architecture | Parallel | A separately runnable candidate beside the current skeleton |
| Combine or separate independently runnable capabilities | Compose | Explicit entries and small, compatible module contracts |
| Adopt a validated alternative architecture | Migrate | A scoped migration, fallback, and business validation |

A request to evaluate impact authorizes analysis, not implementation. Creating a candidate does not authorize replacing the active architecture. Complete already authorized work without adding a confirmation gate for ordinary skeleton edits.

Resolve the target application, package directory, global-spec root, and existing entries first. This repository can contain several applications; do not assume its top-level `package.json` or `spec/global/` belongs to the requested application. Respect exact paths and local instructions, and reuse the application's package manager and build system.

## Load context through sdd-global-read

1. Locate the applicable global-spec directory and read the project's `sdd-global-read` instructions.
2. Apply its read contract: constraints, architecture, features, overview, index, then all domain documents, skipping missing files. Preserve complete per-file output with `=== [file path] ===` delimiters; do not replace it with a summary or load only selected domains.
3. Inspect relevant business entries, build scripts, module contracts, existing skeletons, and their direct dependencies. Treat implementation as evidence, not permission to rewrite global constraints.
4. Reload affected context if documents change after loading. When entering `sdd-global-change`, follow its own fresh-read requirement.

If `spec/global/` is missing, preserve `sdd-global-read`'s silent missing-directory behavior. In this skill's own report, state that there is no global baseline. An explicitly requested standalone demo may proceed using the design specification and observed code, with assumptions labeled. Do not claim global alignment or silently initialize global documents. The global-change branch must stop until its prerequisite exists.

If a companion skill or design source is unavailable, identify the missing path and continue only work supported by available evidence. Never claim that a missing skill was invoked or silently substitute a user-level copy. If missing constraints prevent implementation, complete the reviewable analysis and request that specific information.

## Determine skeleton impact

Before adding code, record the observed change and choose one classification:

| Classification | Examples | Action |
| --- | --- | --- |
| Business detail only | Copy, styling, another equivalent form, validation inside an unchanged contract | Leave the skeleton unchanged and explain why |
| Existing skeleton representation | Correct a stale sample, repair startup, restore an interaction already required by the architecture | Update the affected skeleton or runner and verify its path |
| Architectural impact | Entry, responsibility, dependency direction, interface, core data flow, initialization, streaming, lifecycle, or shared capability changes | Assess refactoring scope and global-document impact before implementing |
| Architecture alternative | API versus local model, request-response versus streaming, different module composition | Build a named parallel candidate; distinguish current and target architecture |

A business bug that exposes an architectural skeleton change is a refactoring signal even if called a bug. A typo in a skeleton file is not automatically a business refactor. Explain the actual boundary or interaction that changes rather than deciding from filenames alone.

Produce a compact correspondence table for the affected scope:

| Architecture responsibility / spec section | Business entry or module | Skeleton entry or module | Preserved contract / simplified detail | Impact |
| --- | --- | --- | --- | --- |

Use actual paths and observed contracts. Represent repeated patterns once; do not require a file-by-file or requirement-by-requirement mirror.

## Design and implement the smallest runnable skeleton

- Use `index.skeleton.js` or a project-equivalent entry and `*.skeleton.js` companions. For parallel variants, use `*.skeleton-<variant>.js`. Match the existing language and toolchain where necessary and make the mapping explicit.
- Keep a few shallow files, such as `index.skeleton.js`, `base.skeleton.js`, `main.skeleton.js`, and `handler.skeleton.js`, when those responsibilities exist. These are examples, not four mandatory files. Place them beside business modules or in a shallow dedicated location without copying the expanded business directory tree.
- Preserve representative responsibilities, dependency direction, essential interfaces, data flow, and lifecycle. Simplify business implementation through literal sample inputs, local hardcoding, or small stubs. Never hardcode credentials.
- Implement minimal module behavior inside skeleton files instead of importing complex business modules. A small shared base capability or lite module may be reused after inspecting transitive dependencies; it must not pull the full application back into the demo.
- Keep architecture-bearing behavior real. A streaming candidate must demonstrate incremental delivery and completion; a fake final string cannot establish streaming feasibility. Stub unrelated business behavior and identify all stubs and unavailable external dependencies.
- Include one complete representative interaction from entry to observable output, with setup and teardown when needed. Four equivalent tabs or forms usually need only one skeleton example.
- Compose through readable explicit imports and startup functions. Do not introduce a plugin registry, generic dependency container, deep framework, or dynamic scanning solely to manage a few skeletons.
- Keep component skeletons independently runnable when requested and provide an aggregate entry for the requested combination. Make initialization order, shared dependencies, handoff, and cleanup explicit so imports do not start duplicate services.
- Keep the result human-manageable. Roughly 2,000 skeleton lines beside 100,000 business lines is a scale reference, not a fixed quota. Review added files, layers, dependencies, and business duplication when size grows.

A lite library is a reusable capability layer and may have no runnable entry. A skeleton must have an entry and a runnable path. It is an architecture aid, not a substitute for production implementation, integration tests, or regression tests.

## Wire entries and verify execution

Inspect package scripts and build configuration before editing. Add only scripts needed by the requested mode and preserve existing application commands.

- `npm run skeleton:dev`: launch the minimal interactive development path.
- `npm run skeleton:production`: build and run or preview the skeleton through the appropriate production-mode path. This is a local execution mode, not deployment or use of production data.
- Named alternatives may use `npm run skeleton:api` and `npm run skeleton:lm-studio:stream`; use them only when those variants actually exist.
- Translate commands to the existing package manager when necessary. Every documented script must resolve to a real entry and configuration; do not add placeholder commands.

Use explicit entry selection so skeleton-only files do not leak into the full application's entry graph. Update discovery or build exclusions only if configuration would otherwise include them. Do not add an architecture selector to the business product solely for demonstrations.

For each affected entry, verify:

1. The command resolves from its stated working directory and its build or startup succeeds.
2. A representative input reaches expected observable output through the intended modules. Record the input and output or visible behavior; server startup alone is insufficient.
3. Connections and resources initialize and close correctly. Check failure, cancellation, or streaming when part of the architectural change.
4. For composition, verify the changed independent entry and aggregate path. For parallel skeletons, verify candidates separately with comparable inputs.
5. Run a relevant existing business build or smoke check if shared configuration or capabilities changed. Migration also requires affected business tests.

Record commands, working directories, results, and blocked checks. If an API, local model, credential, or device is unavailable, distinguish a stubbed demo from real integration verification and label the latter unverified. Build success alone does not satisfy the runnable-skeleton requirement. Stop temporary verification processes using the host's normal method.

## Cooperate with sdd-global-change

Keep ownership explicit: `sdd-global-read` loads the baseline; `sdd-global-change` owns global-document edits; this skill owns skeleton design, code, runners, and execution evidence within the user's scope.

### Global-document request first

When the user requests a global architecture change together with skeleton work:

1. Use global-change to read the latest documents and prepare its concrete document plan.
2. Attach the skeleton-impact table: entries, preserved and changed contracts, candidate status, startup changes, and verification plan.
3. Clearly separate document and code scopes in the plan. Follow the companion's confirmation requirement for global-document mutations while honoring existing explicit user authorization; do not ask twice for the same approved scope.
4. Execute authorized skeleton and document work according to their dependencies. Describe a proposal as a proposal until code and runtime evidence support a stronger status.
5. Return actual verification results to the global-change summary. Do not describe an unimplemented or failed migration as the current architecture.

### Skeleton or business request first

When inspection reveals a global-document discrepancy, prepare this handoff:

- Target global document and section.
- Current statement, proposed statement, and reason.
- Code or runtime evidence, affected contracts, and related documents to check.
- Status: proposed, runnable candidate, active business architecture, or retired.
- Remaining verification, migration dependencies, and fallback where applicable.

Pass it to `sdd-global-change` only when document changes are in scope; otherwise return a pending recommendation. Invoking this skill alone does not authorize global-document edits or changes to companion skill files.

When needed, maintain a concise “骨架运行映射” subsection in the relevant existing architecture or domain document through that workflow. Record responsibility, skeleton entry, command and working directory, simplifications, variant status, and verification evidence. Keep constraints in `constraints.md`, architecture and flow in `architecture.md`, capabilities in `features.md`, and domain detail in the relevant domain file. Update the index only if its navigation changes. Do not create a second global-spec hierarchy or registry without a concrete need.

Preserve the companion's fresh reads, consistency checks, footer convention, image-rule handling, and no branch/commit/merge/push behavior. If its named question or edit tool is unavailable, use an equivalent available interface without pretending the original tool exists. An unanswered required confirmation stays pending; finish independent authorized work while waiting.

Avoid recursive handoffs: read context, assess impact, execute authorized work, and reconcile evidence once. Reopen the cycle only for a new change or failed verification that alters the plan.

## Parallel skeletons and migration

A parallel skeleton may intentionally differ from the active architecture. Align the active skeleton with the active design, and label alternatives as candidates with their changed assumptions and interfaces.

When migration is requested:

1. Implement and run the candidate beside the current skeleton with a distinct entry and command.
2. Compare the same representative capability: inputs, outputs, contracts, dependencies, error behavior, and lifecycle. Record feasibility limits rather than infer production readiness from a demo.
3. Switch the demonstration entry explicitly when requested. Keep the old entry usable for comparison and fallback until removal is authorized.
4. Map old responsibilities and interfaces to the target skeleton, then migrate authorized business scope in reviewable increments. Candidate validation alone does not authorize business migration.
5. Update or rewrite affected tests for the intended contract, run business regression checks, and prepare human acceptance steps. Passing skeleton checks is not business acceptance.
6. Reconcile global documents with implemented state and actual evidence. Mark human acceptance pending until a human supplies the result; retain fallback for unfinished migration.

Reuse a runnable candidate's evidence while it remains applicable. Keep experimental alternatives out of active architecture claims and default business startup until the requested transition is implemented and verified.

## Completion report

Report only information relevant to the selected mode:

- Mode and impact classification, including the reason when no skeleton change is needed.
- Changed files and architecture-to-code correspondence for the affected scope.
- Startup commands, working directories, representative input, and expected observable behavior.
- Checks actually run, observed results, and unverified dependencies or pending human acceptance.
- Global-document state: unchanged, updated through the companion workflow, or a concrete pending handoff.
- For alternatives or migration: current versus candidate status, migrated scope, remaining work, and fallback.

Complete implementation only when requested entries and interactions are verified, or clearly report the remaining blocker. For inspection-only work, deliver findings without creating files or claiming runtime checks that were not performed.
