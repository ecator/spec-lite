<div align="center">
  <img src="./assets/icon.svg" alt="spec-lite" width="96" height="96" />
  <h1>spec-lite</h1>
  <p><strong>Minimalist, Git-native Spec-Driven Development (SDD) skill for frontier coding agents.</strong></p>
  <p>English | <a href="./README.zh-CN.md">简体中文</a></p>
</div>

Most SDD frameworks (Spec-Kit, OpenSpec, Kiro) were built as heavy harnesses to compensate for earlier-generation LLMs—introducing bespoke CLIs, rigid syntax rules (like EARS `WHEN ... THE SYSTEM SHALL ...`), parallel `changes/` delta directories, and multi-file markdown pipelines (`requirements.md` + `design.md` + `tasks.md`). With modern frontier models, heavy ceremony creates **AI prose bloat**, **context pollution**, and **human review fatigue**.

`spec-lite` strips SDD down to its irreducible core: **in-place module specs under `docs/specs/` (scaling cleanly from flat files to grouped folders, plus optional `docs/architecture.md`), a single pre-code approval gate, high-signal anti-slop rules, and automatic post-build sync.** Everything else is left to the model's runtime intelligence and your project's own conventions.

---

## Why `spec-lite`?

| Dimension | Heavy SDD Harnesses | Plain Chat Plan Mode | `spec-lite` |
| :--- | :--- | :--- | :--- |
| **Setup & Tooling** | Custom CLI (`init`, `archive`, 5–8 slash commands) | Zero setup | **Zero CLI, single unified Agent Skill** |
| **Artifact Persistence** | Multi-file trees & delta folders that cause review fatigue | Ephemeral (vanishes when chat ends) | **Living specs in `docs/specs/` (plus optional `docs/architecture.md`), tracked by Git** |
| **Task Breakdown** | Static `tasks.md` micromanagement on disk | Runtime agent todos | **Runtime agent todos (kept out of specs)** |
| **Template Style** | Rigid headers & mandatory grammar | Unstructured | **4 required elements, flexible domain headings, strict anti-slop** |
| **Human Gate** | 3–5 sequential approval stops | Ad-hoc | **Single hard gate on clean `git diff` before coding** |

---

## Core Design

### 1. In-Place Module Specs & Adaptive Layout (`docs/specs/` + Optional `docs/architecture.md`)
Specs live under `docs/specs/`, **updated in-place** as features evolve, and scale naturally with project complexity:
- **Flat by default, grouped on demand**: Small-to-medium projects stay flat (`docs/specs/<module>.md`). Multi-package monorepos or large domains add at most one grouping level (`docs/specs/<group>/<module>.md`, matching apps, packages, or split sub-domains)—never deep folder mazes or single-file wrapper folders.
- **Pure `docs/specs/` + optional `docs/architecture.md`**: `docs/specs/` contains strictly module specs. When a complex multi-module project needs a system-wide topology map and cross-cutting invariants, it lives outside at `docs/architecture.md` so global overview docs never mix with module files.
- **Git is your changelog & zero index boilerplate**: No `changes/` delta folders, manual archive commands, or mandatory `README.md` manifests—agents discover `docs/specs/**/*.md` recursively, and `git diff` / `git log -p` track all history.

```text
# Small / Early Project (flat by default)      # Complex / Monorepo Project (grouped on demand)
docs/                                          docs/
└── specs/                                     ├── architecture.md          # Optional global topology & invariants
    ├── auth.md                                └── specs/
    └── billing.md                                 ├── api/
                                                   │   └── auth.md
                                                   ├── billing/
                                                   │   ├── invoicing.md
                                                   │   └── webhooks.md
                                                   └── web/
                                                       └── checkout.md
```

### 2. Four Required Elements, Flexible Headings (No `tasks.md`)
`spec-lite` separates **timeless module truth** from **transient execution steps**. Specs never contain step-by-step coding checklists; instead, the built-in reference template guides the agent to adapt headings naturally (API service, UI component, CLI, library) while covering four core elements in a **1–2 minute read (~40–150 lines)**:
1. **Scope & Non-Goals** (with a top pointer to primary source paths)
2. **Core Design & Contracts** (interfaces, schemas, state rules, and non-obvious invariants—using compact types, tables, or Mermaid diagrams instead of prose)
3. **Verification** (runnable test commands and observable acceptance checks)
4. **Decisions (ADR-Lite)** (concise bottom bullets recording *why* key trade-offs were made)

### 3. Single-Gate Workflow

```mermaid
flowchart TD
    Req(["User Request"]) --> Triage{"1. Triage: Alters boundaries, contracts, or rules?"}
    Triage -->|"No (trivial fix / refactor)"| Direct["Edit code directly (respect existing specs)"]
    Direct --> Done(["Done"])

    Triage -->|"Yes"| Clarify{"2. High-impact ambiguity?"}
    Clarify -->|"Yes"| Ask["Ask up to 3 focused questions"]
    Ask --> Spec["3. Update docs/specs/ in-place (+ docs/architecture.md if boundaries shift)"]
    Clarify -->|"No"| Spec

    Spec --> Gate{"Single Hard Gate: Human approves git diff?"}
    Gate -->|"Revise"| Spec
    Gate -->|"Approved"| Build["4. Autonomous Build & Verify"]
    Build --> Sync["5. Post-Build Sync (reconcile drift & log decisions)"]
    Sync --> Done
```

### 4. Smart Cold-Start & Granularity
- **Existing Codebases (Brownfield)**: *Touch-to-bootstrap*. When modifying an undocumented module, `spec-lite` extracts only that module's baseline plus your target change—no unwanted full-repo doc dump or `docs/architecture.md` unless you explicitly ask for one.
- **New Projects (Greenfield)**: *Coarse-to-fine*. Starts flat with 1–3 coarse module specs (or a single `core.md`) and no `docs/architecture.md`. Splits into peer files or `<domain>/*.md` subfolders—and introduces `docs/architecture.md` when needed—only as files outgrow ~150–200 lines or cross-module topology becomes complex.

---

## Installation

```bash
npx skills add ecator/spec-lite
```

---

## Usage

### 1. Initialize Project Rules (Strongly Recommended)

Bind `spec-lite` and your project conventions into `AGENTS.md` (or `CLAUDE.md`) once, so your coding agent automatically follows the workflow in every session without manual reminders. Copy and send this prompt to your agent:

```text
Create or update AGENTS.md (or CLAUDE.md if already used in this repo) with concise, high-signal project rules:
1. Declare that this project uses the `spec-lite` skill for Spec-Driven Development (SDD), maintaining living module specs under `docs/specs/` (flat `<module>.md` by default or grouped `<group>/<module>.md` as complexity grows, plus optional `docs/architecture.md` for global system architecture).
2. Document our core tech stack, architectural boundaries, coding conventions, and verification/test commands (infer from the current codebase, supplemented by: [optional: fill in your stack & conventions for new projects]).
3. Preserve any existing rules without adding bloated boilerplate.
```

### 2. Daily Development

No sub-commands to memorize—just talk to your coding agent naturally, and `spec-lite` will detect the appropriate operating mode automatically:

- **Build or evolve a feature**:
  > *"Add OAuth2 GitHub login to the auth module."*
- **Bootstrap specs for existing code**:
  > *"Extract a baseline spec for `src/billing/` into `docs/specs/billing.md`."*
- **Audit & fix spec-code drift**:
  > *"Audit `docs/specs/auth.md` against the current codebase and sync any drift."*

---

## Per-Project Customization (Zero Config)

`spec-lite` adapts to individual repositories through two optional conventions—no config files or CLI setup required:

1. **Project Rules (`AGENTS.md` / `CLAUDE.md`)**: Override the spec directory path, pin spec output language, mandate domain-specific sections (e.g., DB migrations, security, backward compatibility), or specify verification commands.
2. **Custom Template (`docs/specs/_template.md`)**: Drop a `_template.md` file inside `docs/specs/` to override the built-in reference template for that repository.

Use this prompt template to customize `AGENTS.md` or `CLAUDE.md` for project-specific conventions:

```text
Update AGENTS.md (or CLAUDE.md) to customize `spec-lite` for this project:
- Spec directory: `docs/specs/` (adjust if using a custom path)
- Spec output language: [e.g., English / Simplified Chinese]
- Domain-specific spec rules: [e.g., Backend changes must note DB migration & rollback impact; public API changes must state backward-compatibility rules]
- Verification commands: [e.g., `pnpm lint && pnpm test`]
- (Optional) Also create `docs/specs/_template.md` tailored to our stack based on the `spec-lite` reference template.
```

---

## Example Module Spec (`docs/specs/auth.md`)

```markdown
# Auth

> **Code**: `src/auth/`, `src/middleware/requireAuth.ts`

## Scope & Non-Goals
Handles user credential verification, session token issuance/refresh, and request authentication middleware.

**Non-Goals**:
- Role/permission authorization checks (owned by `rbac` module).
- User profile CRUD and avatar management (owned by `users` module).

## Token & API Contracts
- `POST /api/auth/login` -> Issues `accessToken` (JWT, 15m TTL) in JSON body and `refreshToken` (opaque 32-byte token, 30d TTL) in `HttpOnly; Secure; SameSite=Lax` cookie.
- `POST /api/auth/refresh` -> Rotates `refreshToken` atomically; reuse of an already-rotated token immediately revokes the entire token family.
- Failed login responses must return identical `401 INVALID_CREDENTIALS` payloads and constant-time comparison paths whether the email exists or not; lock account for 15m after 5 consecutive failures.

## Verification
- **Run**: `pnpm test src/auth`
- Replay of a consumed refresh token revokes active family sessions and returns `401`.
- Expired access tokens yield `401 TOKEN_EXPIRED` without hitting downstream database queries.

## Decisions
- `2026-12`: Short-lived stateless JWT + rotating DB refresh tokens — avoids a hard Redis dependency at the edge gateway while keeping immediate revocation on token theft or logout.
```

## License

MIT
