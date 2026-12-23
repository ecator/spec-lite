---
name: spec-lite
description: Lightweight, module-centric Spec-Driven Development (SDD) workflow using in-place evolving specs under docs/specs/<module>.md. Use when designing or implementing features, changing module behavior or contracts, bootstrapping specs from existing code, or auditing and syncing spec-code drift—without heavy templates or CLI ceremony.
---

# Spec-Lite: Minimalist Spec-Driven Development

`spec-lite` provides a high-signal, low-ceremony specification workflow built for capable modern coding agents. It keeps human intent, module boundaries, contracts, and code aligned without CLI state machines, rigid syntax (like EARS), delta directories, or step-by-step `tasks.md` micromanagement.

## Core Model

- **In-Place Module Specs (`docs/specs/<module>.md`)**: Organize specs by functional or domain module. Update existing module specs **in-place** as requirements evolve and rely on `git diff` / `git log` for change history—never create parallel `changes/` delta folders or numbered task directories.
- **Zero Boilerplate Files**: Do not create `docs/specs/README.md` or manifest files by default. Discover existing modules directly by listing `docs/specs/`.
- **Target State + ADR-Lite Only**: A spec describes **what the module currently is (or will be after the change)** plus a few concise decision notes at the bottom. Never store implementation TODOs or coding step checklists inside a spec file.

## Project Customization & Precedence

Before authoring or updating specs, check existing project conventions (zero setup required):

1. **Project Rules (`AGENTS.md` / `CLAUDE.md`)**: Respect any tech-stack constraints, spec directory overrides, or domain-specific spec requirements declared in the repository's existing agent instruction files.
2. **Custom Template Override (`docs/specs/_template.md`)**: If `docs/specs/_template.md` exists in the target repository, use it in place of the built-in [references/template.md](./references/template.md).
3. **Output Language**: Write or update `docs/specs/*.md` in the language used by existing project documentation/specs; if none exist yet, match the user's conversation language.

## Operating Modes (Auto-Detected)

Infer the appropriate mode from user intent without requiring slash sub-commands:

1. **Feature / Change Development** *(default)*: Align on module spec changes first, pause once for approval, then implement, verify, and sync.
2. **Reverse-Spec / Bootstrap**: When explicitly asked to document existing code (a module or the whole repo), inspect source code, extract high-signal baseline `docs/specs/<module>.md` file(s), and pause for review.
3. **Drift Audit / Sync**: When asked to audit or sync specs, compare `docs/specs/*.md` against actual code, report discrepancies, and update stale spec details (or flag code defects where implementation violates intended invariants).

## The Single-Gate Development Loop

Follow this five-step rhythm for development requests:

### 1. Triage (Skip Ceremony When Unneeded)
- Inspect `docs/specs/` (if present) and relevant source files.
- If the request is a minor bug fix, typo, styling tweak, or internal refactor that **does not alter module boundaries, contracts, domain rules, or verification criteria**, follow any existing module spec invariants and **edit code directly** without creating or modifying spec files.
- If the request introduces new capabilities or changes boundaries, contracts, or key rules, continue to Step 2.

### 2. Clarify Only Real Ambiguities
- Never ask questions that can be answered by reading the codebase.
- Only pause to ask the user (at most 3 focused questions) when genuine ambiguity impacts module boundaries, external contracts, or major trade-offs. Otherwise, proceed directly to Step 3.

### 3. Update Spec In-Place & Pause (Single Hard Gate)
- Consult [references/template.md](./references/template.md) (or `docs/specs/_template.md` if present in the repo) when creating a new module spec or reshaping one.
- Apply **Granularity & Cold-Start Rules**:
  - **Brownfield (existing code, no specs yet)**: *Touch-to-bootstrap*. Only create `docs/specs/<module>.md` for the module(s) touched by the current task—capture the module's essential existing baseline together with the new target state. Do not generate specs for unrelated modules unless explicitly asked.
  - **Greenfield (0-to-1 project)**: *Coarse-to-fine*. Start with 1–3 coarse module specs (or a single `core.md` / `app.md`). Never fragment an early project into 10+ tiny spec files; split a file later only when responsibilities clearly diverge or length exceeds ~150–200 lines.
  - **Cross-module changes**: Update all affected `docs/specs/<module>.md` files in-place together.
- Write the new or updated `docs/specs/<module>.md` file(s) to disk so the user can inspect the real file or `git diff` in their editor.
- Present a concise summary of the spec changes and **STOP. Wait for explicit user approval before writing production code.**

### 4. Autonomous Build & Verify
- Once approved, break down tactical coding steps dynamically at runtime (using your own reasoning or native task-tracking tools—never inside `docs/specs/`).
- Implement the solution and run tests/checks to satisfy every condition in the spec's **Verification** criteria.

### 5. Post-Build Spec Sync
- Before concluding, verify the final code against `docs/specs/<module>.md`:
  - **Minor tactical drift** (e.g., adjusted parameter signature, refined edge-case rule, newly discovered technical trade-off): automatically update `docs/specs/<module>.md` and log any notable trade-off under **Decisions** so the spec stays accurate.
  - **Fundamental conflict** (implementation invalidates an approved boundary, non-goal, or primary contract): pause and confirm the revised design with the user rather than silently altering core scope.

## Spec Anatomy & Anti-Slop Rules

### Four Required Elements, Flexible Headings
Do not force rigid section titles across different domains—name and organize sections naturally for the module type (e.g., HTTP API, UI component, CLI command, state store, data pipeline, algorithm). Every `docs/specs/<module>.md` must cover four core elements:

1. **Scope & Non-Goals**: Top pointer to primary code paths, a 1–3 sentence responsibility summary, and explicit **Non-Goals** (what lives outside this module).
2. **Core Design & Contracts**: Public interfaces, data schemas, state transitions, or non-obvious domain invariants. Prefer compact type definitions, tables, or brief flows over prose paragraphs.
3. **Verification**: Concrete, observable acceptance checks, critical edge cases, and test/validation commands. Do not enforce verbose EARS boilerplate (`WHEN ... THE SYSTEM SHALL ...`).
4. **Decisions (ADR-Lite)**: Concise bottom bullets (`- YYYY-MM: Decision — Rationale / trade-off`) preserving *why* non-obvious architectural choices were made.

### Anti-Slop Guardrails (Mandatory)
- **High signal only**: Record decisions, contracts, invariants, and gotchas—never narrate obvious control flow or repeat what a 10-second code read already shows.
- **Omit empty sections**: If a module has no persistent data model or external API, omit that subsection entirely. Never write `"None"`, `"N/A"`, or filler text to satisfy a template.
- **Keep it scannable**: Aim for a **1–2 minute human read** (~40–150 lines for a typical module).
