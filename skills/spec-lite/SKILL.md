---
name: spec-lite
description: Lightweight, module-centric Spec-Driven Development (SDD) workflow using in-place evolving specs under docs/specs/ (plus optional docs/architecture.md for complex systems). Use when designing or implementing features, changing module behavior or contracts, bootstrapping specs from existing code, or auditing and syncing spec-code drift—without heavy templates or CLI ceremony.
---

# Spec-Lite: Minimalist Spec-Driven Development

`spec-lite` provides a high-signal, low-ceremony specification workflow built for capable modern coding agents. It keeps human intent, module boundaries, contracts, and code aligned without CLI state machines, rigid syntax (like EARS), delta directories, or step-by-step `tasks.md` micromanagement.

## Core Model

- **In-Place Module Specs (`docs/specs/`)**: Organize living module specs under `docs/specs/`—flat by default (`docs/specs/<module>.md`) and grouped at most two levels deep (`docs/specs/<group>/<module>.md`, aligned with packages, apps, or bounded domains) as project complexity grows. Update specs **in-place** as requirements evolve and rely on `git diff` / `git log` for change history—never create parallel `changes/` delta folders or numbered task directories.
- **Optional System Overview (`docs/architecture.md`)**: Keep `docs/specs/` strictly for module specs. When a multi-module or monorepo system needs a global bird's-eye view (system topology, top-level module map, and cross-cutting invariants), maintain it outside `docs/specs/` at `docs/architecture.md` (or respect an existing root `ARCHITECTURE.md`). Omit it for small projects.
- **Zero Index Boilerplate**: Do not create `README.md` index or manifest files inside `docs/specs/` or its subdirectories. Discover existing module specs recursively across `docs/specs/**/*.md` (ignoring `_template.md`).
- **Target State + ADR-Lite Only**: A spec describes **what the module currently is (or will be after the change)** plus concise decision notes at the bottom. Never store implementation TODOs or coding step checklists inside a spec file.

## Project Customization & Precedence

Before authoring or updating specs, check existing project conventions (zero setup required):

1. **Project Rules (`AGENTS.md` / `CLAUDE.md`)**: Respect any tech-stack constraints, spec directory overrides, or domain-specific spec requirements declared in the repository's existing agent instruction files.
2. **Custom Template Override (`docs/specs/_template.md`)**: If `docs/specs/_template.md` exists in the target repository, use it in place of the built-in [references/template.md](./references/template.md).
3. **Output Language**: Write or update `docs/specs/**/*.md` (and `docs/architecture.md` when used) in the language used by existing project documentation/specs; if none exist yet, match the user's conversation language.

## Operating Modes (Auto-Detected)

Infer the appropriate mode from user intent without requiring slash sub-commands:

1. **Feature / Change Development** *(default)*: Align on spec changes first, pause once for approval, then implement, verify, and sync.
2. **Reverse-Spec / Bootstrap**: When explicitly asked to document existing code (a module, package, or the whole repo), inspect source code, extract high-signal baseline specs under `docs/specs/` (plus `docs/architecture.md` only for multi-module full-repo bootstraps or when explicitly requested), and pause for review.
3. **Drift Audit / Sync**: When asked to audit or sync specs, compare `docs/specs/**/*.md` (and `docs/architecture.md` if present) against actual code, report discrepancies, and update stale spec details (or flag code defects where implementation violates intended invariants).

## The Single-Gate Development Loop

Follow this five-step rhythm for development requests:

### 1. Triage (Skip Ceremony When Unneeded)
- Inspect `docs/architecture.md` (or `ARCHITECTURE.md`, if present), `docs/specs/` (recursively, if present), and relevant source files.
- If the request is a minor bug fix, typo, styling tweak, or internal refactor that **does not alter module boundaries, contracts, domain rules, or verification criteria**, follow any existing spec invariants and **edit code directly** without creating or modifying spec files.
- If the request introduces new capabilities or changes boundaries, contracts, or key rules, continue to Step 2.

### 2. Clarify Only Real Ambiguities
- Never ask questions that can be answered by reading the codebase.
- Only pause to ask the user (at most 3 focused questions) when genuine ambiguity impacts module boundaries, external contracts, or major trade-offs. Otherwise, proceed directly to Step 3.

### 3. Update Spec In-Place & Pause (Single Hard Gate)
- Consult [references/template.md](./references/template.md) (or `docs/specs/_template.md` if present in the repo) when creating or reshaping specs.
- Apply **Layout, Granularity & Cold-Start Rules**:
  - **Flat by default, grouped by complexity**: Use flat `docs/specs/<module>.md` for small-to-medium single-app projects (typically ≤ 8–10 modules). Introduce a grouping level (`docs/specs/<group>/<module>.md`, mirroring monorepo apps/packages/services or cohesive sub-domains split from an oversized module) only when flat names collide or grow cluttered. Cap nesting at **2 levels** under `docs/specs/`, and never wrap a single file in its own folder (avoid `docs/specs/billing/billing.md`).
  - **Brownfield (existing code, no specs yet)**: *Touch-to-bootstrap*. Only create spec file(s) under `docs/specs/` for the module(s) touched by the current task—capture the module's essential existing baseline together with the new target state. Do not generate specs for unrelated modules or `docs/architecture.md` unless explicitly asked.
  - **Greenfield (0-to-1 project)**: *Coarse-to-fine*. Start flat with 1–3 coarse module specs (or a single `core.md` / `app.md`) and no `docs/architecture.md`. Split a file later—into peer files or a `<domain>/*.md` subfolder—only when responsibilities clearly diverge or length exceeds ~150–200 lines.
  - **Cross-module & architectural changes**: Update all affected module specs in-place together. Create or update `docs/architecture.md` in the **same gate** only when a complex multi-module project adds/restructures top-level modules or alters cross-cutting system boundaries.
- Write the new or updated spec file(s) to disk so the user can inspect the real files or `git diff` in their editor.
- Present a concise summary of the spec changes and **STOP. Wait for explicit user approval before writing production code.**

### 4. Autonomous Build & Verify
- Once approved, break down tactical coding steps dynamically at runtime (using your own reasoning or native task-tracking tools—never inside `docs/specs/`).
- Implement the solution and run tests/checks to satisfy every condition in the spec's **Verification** criteria.

### 5. Post-Build Spec Sync
- Before concluding, verify the final code against the relevant specs under `docs/specs/` (and `docs/architecture.md` if present):
  - **Minor tactical drift** (e.g., adjusted parameter signature, refined edge-case rule, newly discovered technical trade-off): automatically update the spec file(s) and log any notable trade-off under **Decisions** so specs stay accurate.
  - **Fundamental conflict** (implementation invalidates an approved boundary, non-goal, or primary contract): pause and confirm the revised design with the user rather than silently altering core scope.

## Spec Anatomy & Anti-Slop Rules

### Four Required Elements, Flexible Headings
Do not force rigid section titles across different domains—name and organize sections naturally for the module type (e.g., HTTP API, UI component, CLI command, state store, data pipeline, algorithm). Every module spec under `docs/specs/` must cover four core elements:

1. **Scope & Non-Goals**: Top pointer to primary code paths, a 1–3 sentence responsibility summary, and explicit **Non-Goals** (what lives outside this module).
2. **Core Design & Contracts**: Public interfaces, data schemas, state transitions, or non-obvious domain invariants. Prefer compact type definitions, tables, or Mermaid diagrams (for state lifecycles, async sequences, or topologies) over prose paragraphs.
3. **Verification**: Concrete, observable acceptance checks, critical edge cases, and test/validation commands. Do not enforce verbose EARS boilerplate (`WHEN ... THE SYSTEM SHALL ...`).
4. **Decisions (ADR-Lite)**: Concise bottom bullets (`- YYYY-MM: Decision — Rationale / trade-off`) preserving *why* non-obvious architectural choices were made.

*(When `docs/architecture.md` is maintained for a complex system, keep the same 1–2 minute anti-slop discipline: capture only system topology/data flow, the top-level module map, and cross-cutting invariants—never duplicate per-module contracts or decision logs.)*

### Anti-Slop Guardrails (Mandatory)
- **High signal only**: Record decisions, contracts, invariants, and gotchas—never narrate obvious control flow or repeat what a 10-second code read already shows.
- **Omit empty sections**: If a module has no persistent data model or external API, omit that subsection entirely. Never write `"None"`, `"N/A"`, or filler text to satisfy a template.
- **Diagrams replace prose, never pad it**: Use a compact Mermaid diagram (~5–15 nodes) only when visual structure clarifies state machines, multi-party sequences, or non-trivial topologies faster than text. Never draw trivial linear CRUD flows or duplicate the same flow in both prose and diagram; quote node labels containing special characters (e.g., `["POST /refresh (401)"]`) so Markdown previews render cleanly.
- **Keep it scannable**: Aim for a **1–2 minute human read** (~40–150 lines for a typical module).
