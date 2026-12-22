# Practical techniques

For **design-foundation** and **design-components**:

**Order**
Try to invoke foundation first, then components, not the other way around.

**Clear scope**
Try not to gather visual references from too many different products. Ideally, start with 1 product (2 max) and get 7–8 different iterations from **marketing, website, and product**.

**For all design-skills:**

Better output starts with tighter constraints, visual references, and real content.

Left alone, every model falls back on the most common patterns it learned: generic card grids, weak hierarchy, safe and forgettable layouts. The next models can do far more. They write ambitious UI, read screenshots, and can open a browser to check their own work. But they still need direction. Here's what works well:

Always use **Extra High** reasoning effort from the very first skill prompt through every follow-up because lower settings produced poor results in our tests of both **design-foundation** and **design-motion**.

**1. The input**

→ Define your design system and constraints upfront (i.e., typography, color palette is a must for **/foundation**) Spacing and layout rules only if you have them, ideally your real tokens.
→ Show, don't describe. Provide visual references or a mood board (i.e., attach a screenshot) to provide visual guardrails for the model.
→ Use real content. Placeholder text produces placeholder thinking.

For **/motion**

Motion should create presence and hierarchy, not noise. Start with three and commit:
→ One entrance sequence in the hero.
→ One scroll-linked or sticky effect.
→ One hover, reveal or layout transition.

→ Use a proven animation library (e.g. Motion, formerly Framer Motion) instead of hand-rolled timers.
