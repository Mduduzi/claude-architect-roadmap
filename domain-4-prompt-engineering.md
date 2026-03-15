# Domain 4 — Prompt Engineering & Structured Output

Weight: **20%**

This domain focuses on producing **reliable outputs from AI systems**.

---

# Explicit Criteria

Avoid vague instructions.

Bad example:

Be conservative.

Better example:

Report only security vulnerabilities and functional bugs.

---

# Few-Shot Prompting

Few-shot examples greatly improve consistency.

Use 2–4 examples demonstrating:

- ambiguous cases
- expected output
- reasoning

---

# Structured Output

Use tool_use with JSON schemas.

Advantages:

- eliminates malformed JSON
- enforces schema compliance

However it does not prevent semantic errors.

---

# Validation Retry Loops

Workflow:

1. model extracts structured data
2. validation fails
3. send error + original input
4. retry extraction

---

# Batch Processing

Use Message Batches API for:

- large document processing
- cost savings
- overnight jobs

Batch processing provides ~50% cost reduction.
