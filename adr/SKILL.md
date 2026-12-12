---
name: adr
description: Record and update architecture and product decisions in a single project ADR document. Use when the user says ADR or a key project decision needs recording.
---
# Record a project decision

Read the project's applicable `AGENTS.md` instructions and existing ADR document before editing.
Keep every decision in the single `docs/ADR.md` document unless the project specifies another location; create it only if missing.
Never create numbered ADR files or a separate document for each decision.
Update the existing section when a decision changes; add a section for a distinct decision.

## Key Principles:

• Use a descriptive, bold level-two heading for example 'Fix passwords with a tap'. 
Never longer 5 words

• If needed, add a short plain-text paragraph, for example 'Call Context can proactively surface relevant information from across your apps when calling a business — like a confirmation code from Mail when you call an airline.' Never longer than 30 words.

```markdown
## **Get things done with Suggestions**
Now your tabs can be automatically grouped into topics, so related pages are easier to find. And Safari Notify Me monitors pages for changes — for example, a price change or restock — and alerts you when it’s time to act.
```

Capture the accepted behavior and material rationale; distinguish future work from implemented behavior.
Treat supplied examples as formatting guidance, not as project decisions.
Update affected documentation links and report the recorded decision concisely.
