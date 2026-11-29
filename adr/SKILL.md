---
name: adr
description: Record and update architecture and product decisions in a single project ADR document. Use when the user says ADR or a key project decision needs recording.
---
# Record a project decision

Read the project's applicable `AGENTS.md` instructions and existing ADR document before editing.
Keep every decision in the single `docs/ADR.md` document unless the project specifies another location; create it only if missing.
Never create numbered ADR files or a separate document for each decision.
Update the existing section when a decision changes; add a section for a distinct decision.

Use a descriptive, bold level-two heading followed by a short plain-text paragraph:

```markdown
## **Keep Records Available Offline**
Previously loaded records remain available without a network connection so users can review them while offline.
```

Capture the accepted behavior and material rationale; distinguish future work from implemented behavior.
Treat supplied examples as formatting guidance, not as project decisions.
Update affected documentation links and report the recorded decision concisely.
