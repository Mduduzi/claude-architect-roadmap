# Domain 2 — Tool Design & MCP Integration

Weight: **18%**

This domain focuses on designing **tools that Claude can reliably use**.

---

# Tool Descriptions

Tool descriptions are the primary mechanism Claude uses for tool selection.

Poor descriptions cause tool misrouting.

A good description includes:

- tool purpose
- expected inputs
- example queries
- limitations
- boundaries

---

# Tool Selection Modes

auto

Model may call tools or respond with text.

any

Model must call one tool.

forced

Model must call a specific tool.

---

# Tool Overload Problem

Giving an agent too many tools reduces reliability.

Recommended:

4–5 tools per agent.

---

# Structured Error Handling

Tools should return structured errors.

Fields include:

- errorCategory
- isRetryable
- message

Error categories:

Transient
Validation
Business
Permission

---

# MCP Server Configuration

MCP servers are configured in:

.mcp.json

Environment variables can be used for secrets.

Example:

${GITHUB_TOKEN}

---

# Built-in Tools

Important tools include:

Grep

Search file contents.

Glob

Match file paths.

Read

Load file contents.

Edit

Modify files using targeted text replacement.
