# Domain 3 — Claude Code Configuration & Workflows

Weight: **20%**

This domain focuses on configuring Claude Code for teams.

---

# CLAUDE.md Hierarchy

Three levels exist.

User-level

~/.claude/CLAUDE.md

Project-level

.claude/CLAUDE.md

Directory-level

subdirectory CLAUDE.md

Project-level instructions should contain team standards.

---

# Custom Commands

Commands can be defined in:

.claude/commands/

Example:

/review
/refactor

---

# Skills

Skills provide reusable workflows.

Location:

.claude/skills/

Skills can include:

- tool restrictions
- isolated context
- argument hints

---

# Path-Specific Rules

Rules can apply using glob patterns.

Location:

.claude/rules/

Example:

paths: ["**/*.test.tsx"]

These rules apply to files across the repository.

---

# Plan Mode vs Direct Execution

Use plan mode for:

- architecture changes
- large refactors
- migrations

Use direct execution for:

- small bug fixes
- single-file changes

---

# CI/CD Integration

Claude Code can run in CI using:

-p flag

Example:

claude -p "Review this PR"
