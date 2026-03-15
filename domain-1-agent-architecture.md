# Domain 1 — Agentic Architecture & Orchestration

Weight: **27%**

This is the most important domain. It focuses on designing **reliable AI agents and multi-agent systems**.

---

# Agentic Loop

Agents operate in a loop:

1. Send request to Claude
2. Inspect `stop_reason`
3. If `tool_use`:
   - execute tool
   - append results
   - send updated conversation
4. If `end_turn`:
   - return final response

Never detect completion using natural language.

Always use the `stop_reason` field.

---

# Multi-Agent Architecture

The recommended pattern is **hub-and-spoke**.

Coordinator agent:

- decomposes tasks
- selects subagents
- passes context
- aggregates results

Subagents handle specialised work.

---

# Subagent Context Isolation

Subagents do not share memory.

Every invocation must include:

- required context
- structured data
- clear instructions

---

# Workflow Enforcement

Two enforcement approaches exist.

Prompt guidance:

- instructions in system prompts

Programmatic enforcement:

- hooks
- prerequisite gates

Use programmatic enforcement for:

- financial workflows
- compliance rules
- security checks

---

# Agent SDK Hooks

Hooks enforce deterministic behaviour.

Examples:

PostToolUse Hook

- normalise timestamps
- standardise tool output

Tool Call Interception

- block high-value refunds
- enforce compliance checks

---

# Task Decomposition

Two patterns exist.

Sequential pipeline

Best for structured tasks.

Example:

File analysis
Cross-file review
Summary

Dynamic decomposition

Best for open-ended research tasks.

---

# Session Management

Three strategies exist.

Resume

Continue existing context.

Fork session

Branch from a shared analysis state.

Fresh session

Restart with summarised context.

---

# Exercise

Build:

- coordinator agent
- two subagents
- context passing
- enforcement hooks
