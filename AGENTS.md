# Repository Guidelines

`spec-lite` is an open-source, cross-agent Spec-Driven Development (SDD) skill package designed for frontier coding agents and distributed via the standard `skills/<name>/` layout (compatible with `npx skills`, Claude Code, Antigravity, Cursor, Codex, and other Agent Skills runtimes).

## Directory Structure

```text
spec-lite/
├── AGENTS.md                           # Repository rules and conventions for AI agents
├── README.md                           # Primary project documentation (English)
├── README.zh-CN.md                     # Localized project documentation (Simplified Chinese)
└── skills/
    └── spec-lite/
        ├── SKILL.md                    # Core Agent Skill instructions and workflow rules
        └── references/
            └── template.md             # Reference module spec template and anti-slop guide
```

## Language Rules (Mandatory)

1. **Repository Files & Output Documentation**:
   - All repository files, skill instructions (`SKILL.md`), reference templates, examples, and documentation **MUST be written in English**.
   - The sole exception is explicitly localized documentation (such as `README.zh-CN.md`). Whenever user-facing concepts or usage instructions in `README.md` change, keep `README.zh-CN.md` updated in sync.
2. **User Communication**:
   - Always converse with the user in **the same language the user uses**.
   - If the user's language is ambiguous or cannot be reliably identified, **default to Simplified Chinese (`zh-CN`)**.

## Git Commit Message Rules

When the user asks to generate a commit message:

- **Conventional Commits**: Format messages strictly following the Conventional Commits style (e.g., `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`).
- **Staged Changes Only**: Unless the user explicitly instructs otherwise, generate the commit message **only from currently staged changes** (`git diff --staged`).
- **No Unsolicited Git Mutations**: Never execute `git add` or `git commit` on your own unless the user explicitly asks you to run them.
- **Copy-Friendly Formatting**: Always output the generated commit message inside a fenced code block (e.g., `text`) so it can be copied directly.

## Design & Maintenance Principles

- **Agent-Agnostic Portability**: Keep everything under `skills/spec-lite/` portable across coding agents. Use standard YAML frontmatter (`name`, `description`) and never hardcode single-IDE proprietary tool names inside `SKILL.md`.
- **Practice What We Preach**: `spec-lite` exists to eliminate bloated AI harness ceremony. Keep `SKILL.md` and `references/template.md` concise, high-signal, and token-efficient. Do not introduce external CLI scripts, rigid DSLs, or multi-file boilerplate templates.
