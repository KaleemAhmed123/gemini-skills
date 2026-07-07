# Gemini Skills

AI agents are powerful. They're also stateless, pattern-matching tools that will confidently build the wrong thing if you let them.

These skills give your AI agent the engineering discipline it doesn't have by default — context extraction, architectural thinking, session memory, structured review, failure diagnosis, and UI consistency tracking.

**6 skills. One engineering loop. Works with any agent that supports the SKILL.md format.**

---

## Skills

### `/context-creator`

**The foundation. Run first on every project.**

Extract every piece of context needed to build a project — from an SRS, problem statement, verbal idea, or existing codebase — through a structured interview. Generates all project context files so every future agent session has full awareness.

- `/context-creator new` — start from an idea, SRS, or problem statement
- `/context-creator scan` — deep scan existing codebase, pre-fill context, fill gaps

### `/architect`

**Use before building anything.**

Think through what you are about to build like a senior engineer before writing any code. Surfaces decisions, aligns on language, and produces a clear implementation plan you confirm before anything starts. Includes codebase recon, security checkpoint, dependency discussion, scope boundary, and verification strategy.

### `/review`

**Use after building any feature.**

Verify what was built is correct — not just that it works. Reviews in four layers: plan alignment, system integrity, security, and production readiness. Checks for DRY violations, test coverage, and performance smells. Reports issues with severity and file references so the developer decides what to fix.

### `/remember`

**Use at the end and start of every session.**

- `/remember save` — compress what matters into memory.md (git state, decisions, failed approaches, tech debt)
- `/remember restore` — restore full context, verify against codebase, confirm before continuing

### `/recover`

**Use when something goes wrong.**

Diagnoses which type of failure you're dealing with before deciding how to respond. Starts with git diagnostics and environment checks, then classifies:

- **Targeted fix** — isolated problem, find root cause, fix precisely
- **Hard reset** — polluted session, git-based recovery, clean restart
- **Rethink** — wrong foundation, rethink the approach before any code

### `/imprint`

**Use after building any UI component.**

Extract visual patterns and save to ui-registry.md. Framework-agnostic — works with Tailwind, vanilla CSS, CSS modules, SCSS, CSS-in-JS, or any styling approach. Captures design tokens, composition patterns, accessibility patterns, and theme awareness.

- `/imprint` — capture from recently built component
- `/imprint [file]` — capture from specific file
- `/imprint audit` — scan entire codebase, find conflicts, establish baseline

---

## The Engineering Loop

```
/context-creator  →  /architect  →  Build  →  /review  →  Ship
                                      ↓
                    /imprint  (after every UI component)
                    /remember (end and start of every session)
                    /recover  (when something breaks)
```

---

## Install

### For Gemini / Antigravity

Copy the skills to your global config:

```bash
# Clone this repo
git clone https://github.com/YOUR_USERNAME/gemini-skills.git

# Copy to global skills directory
# Windows
xcopy /E /I gemini-skills\skills %USERPROFILE%\.gemini\config\skills

# macOS / Linux
cp -r gemini-skills/skills/* ~/.gemini/config/skills/
```

### For Claude Code

Copy skills to your project's `.claude/skills/` directory or global config.

### For Cursor / Windsurf / Cline

These skills use the standard SKILL.md format. Copy to the appropriate skills directory for your agent.

---

## Context Files Generated

When you run `/context-creator`, it generates these project context files:

| File | Purpose |
| ---- | ------- |
| `AGENTS.md` | Index file — references all context files |
| `project-overview.md` | What the project is, who it's for, core features |
| `architecture.md` | System design, module boundaries, data flow |
| `communication-flow.md` | Async messaging, event flows |
| `code-standards.md` | Naming, file structure, patterns |
| `ui-rules.md` | Design system rules, component patterns |
| `ui-tokens.md` | Colors, spacing, typography, design tokens |
| `library-docs.md` | Key libraries and why they were chosen |
| `security.md` | Auth, RBAC, sensitive data |
| `api-contracts.md` | API endpoints, request/response formats |
| `build-plan.md` | Phased implementation plan |
| `progress-tracker.md` | What's done, in progress, next |

---

## License

MIT
