# Domain 5 — Context Management & Reliability

Weight: **15%**

This domain focuses on building **long-running reliable AI systems**.

---

# Context Preservation

Never summarise transactional facts.

Instead maintain a persistent facts block.

Example:

CASE FACTS

Order ID: 8891
Amount: $247.83
Date: March 3

---

# Lost in the Middle Problem

Models prioritise:

- beginning
- end

Important information should be placed early.

---

# Escalation Triggers

Valid escalation conditions:

- user requests human support
- policy gap
- inability to progress

Invalid triggers:

- sentiment analysis
- model confidence scores

---

# Error Propagation

Agents should propagate:

- failure type
- attempted query
- partial results
- alternative strategies

Never silently suppress errors.

---

# Information Provenance

Claims should include:

- source URL
- document name
- excerpt
- publication date

This ensures traceability.
