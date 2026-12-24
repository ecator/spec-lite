# Module Spec Reference Template & Style Guide

Use this file as a **flexible reference**, not a rigid fill-in-the-blanks form. Adapt section headings freely to fit the module's nature (backend service, UI component, CLI tool, library, pipeline) while preserving the **four required elements** (Scope & Non-Goals, Core Design & Contracts, Verification, Decisions) and high signal density.

---

## Module Spec Skeleton (`docs/specs/<module>.md` or `docs/specs/<group>/<module>.md`)

```markdown
# <Module Name>

> **Code**: `src/<module>/` (or primary entry files)

## Scope & Non-Goals
<1–3 sentences stating the module's core responsibility and role in the system.>

**Non-Goals**:
- <Explicitly state adjacent concerns handled elsewhere or intentionally excluded>

## <Core Design & Contracts — rename/organize freely for the domain>
<Define only high-signal contracts, schemas, state transitions, and non-obvious invariants.
Prefer compact type signatures, tables, compact Mermaid diagrams (for non-trivial state machines, async sequences, or topologies), or short bulleted rules over prose.>

## Verification
- **Run**: `<exact test or check command, if applicable>`
- <Observable acceptance behaviors and critical edge-case invariants>

## Decisions
- `YYYY-MM`: <Choice made> — <Why it was chosen and what trade-off/alternative was rejected>.
```

---

## Adapting Headings by Module Type

Keep headings natural for the code being specified; omit anything irrelevant:

| Module Type | Suggested Middle Section Headings |
| :--- | :--- |
| **Backend / Service** | `API & Schemas`, `Domain Invariants & Error Semantics` |
| **Frontend / UI** | `Component Contract (Props & Events)`, `State & Interaction Rules` |
| **CLI / Tooling** | `Commands, Flags & Exit Codes`, `Config & I/O Behavior` |
| **Core Library / Engine** | `Public API & Types`, `Algorithmic Constraints & Complexity` |

---

## Optional System Overview (`docs/architecture.md`)

*Maintain only for complex multi-module or monorepo projects (or when explicitly requested). Keep `docs/specs/` exclusively for module specs, and never duplicate per-module contracts here.*

```markdown
# System Architecture

## Topology & Module Map
<Compact Mermaid diagram or table mapping top-level modules/packages, responsibilities, and dependency direction.>

## Cross-Cutting Invariants
<System-wide rules only: e.g., layer dependency rules, auth context propagation, error envelope, transaction/event boundaries.>
```

---

## Anti-Slop Guide (What to Cut vs. Keep)

Target **40–150 lines** (1–2 minutes for a human reviewer to scan). Apply these rules strictly:

1. **No Code Narration**:
   - *Bad*: "The `login` function receives an email and password, queries the database for the user record, hashes the password using bcrypt, and returns an error if they do not match."
   - *Good*: "Failed password checks return identical generic `401` timing/payload as unknown emails to prevent account enumeration; lock account for 15m after 5 consecutive failures."
2. **No Placeholder Sections**:
   - *Bad*: `## Database Schema\nN/A — this module is stateless.`
   - *Good*: *(Omit the section completely.)*
3. **Contracts Over Prose**:
   - *Bad*: Three paragraphs describing request fields in English sentences.
   - *Good*: A 10-line TypeScript interface, JSON schema snippet, or compact field/constraint table.
4. **High-Signal Mermaid Only (No Diagram Slop)**:
   - *Bad*: A `Client -> Controller -> Service -> DB` flowchart for standard CRUD, or repeating a prose explanation as a 40-node diagram.
   - *Good*: A compact (~5–15 node) `stateDiagram-v2`, `sequenceDiagram`, or `flowchart` *replacing* paragraphs of prose for non-trivial lifecycles, async handshakes, or module topologies (quote labels containing `()`, `/`, or `:` to avoid broken rendering).
5. **Why Over What in Decisions**:
   - *Bad*: `- 2026-12: Added JWT token authentication.` (Git log already says *what* happened.)
   - *Good*: `- 2026-12: Short-lived stateless JWT (15m) + rotating DB refresh tokens — avoids Redis dependency at the edge gateway while retaining revocation on logout.`
