---
name: design-motion
description: Create a sophisticated motion system for a product, app, or brand. Use to turning product journeys, feelings, references into a distinctive motion language, working interaction previews, and reusable tokens.
---

# Design Motion

Create a sophisticated motion system around what people come to this product to do. Use motion **purposefully** to direct attention, respond to input, connect states, and give the experience a recognizable character. Leave elements still when stillness helps people read, compare, or act.

## Find the opportunity

Accept text, emotional direction, images, video, prototypes, or any mix of references. Translate their qualities into behavior. What leads, what follows, how does movement respond to touch, and how does it come to rest? If given only a feeling, invent a small, coherent scenario and label it as proposed.

Inspect enough of the existing product to understand the task, its visual identity, and its constraints. Treat existing motion as a baseline but seek to enhance existing interactions meaningfully. Save the detailed token and implementation audit for the chosen direction.

Develop the strongest idea into a recognizable behavior that recurs across the product. Decide where to use a generous gesture, where to compress it for frequent use, and where to omit it. Changing only duration or easing gives you variants of one idea.

## Define four scalable principles

Write four short rules in the product’s own vocabulary. For each, name the user need, describe the visible sequence, show how it applies in another context, and give a limit. Use these questions to test the set.

- **Hierarchy.** Where should the eye land first and next? What stays quiet so the important change is easy to see?
- **Interaction.** What responds immediately? How can someone steer, cancel, or reverse the action?
- **Continuity.** Which object or reference point connects the old and new states? How does the person find their place again?
- **Character.** Which rhythm or gesture feels native to this product? What makes that choice appropriate here?

If the rules could be copied unchanged into an unrelated app, sharpen them. If two rules describe the same effect, find the missing decision. A useful principle should help a designer predict how a new interaction behaves.

## Interaction previews

Lead with three working, replayable examples under **Interaction previews**. Give the strongest example enough room to show the surrounding interface, the action, its consequence, and the next decision. Let the other two show how the same language adapts to different tasks, scales, or frequencies. Together they should demonstrate all four principles. Expand to nine when requested.

Use realistic content and the product’s visual language. Choreograph the entire change so the eye can follow cause and effect. A button press, checkbox fade, or success mark can support a sequence. A gallery of isolated control effects leaves the larger experience untested.

Let people trigger, reverse or reset each example. Make the current and proposed versions of the lead interaction easy to compare with the same input and content. If the original is unavailable, label a simple instant transition as a reference. Provide a separate reduced-motion option and honor the system preference.

## Implementation

Use the project’s preview or gallery environment where available. For a standalone brief, deliver editable, self-contained HTML with embedded styles and scripts that opens directly in a browser.

Before changing existing behavior, record the affected triggers, properties, timings, curves or springs, and reduced-motion behavior. Trace shared tokens to their consumers and flag effects beyond the preview.

Infer the stack from project files, dependencies, supported versions, and nearby components. Follow existing state and gesture conventions.

- In SwiftUI, use shared `Animation` values, state-driven transitions, scoped animation changes, and `accessibilityReduceMotion`.
- On the web, follow existing CSS, Web Animations, or Motion conventions. For Motion, reuse the installed import path, transitions or variants, and reduced-motion support. Check units shared between CSS and JavaScript.
- In Jetpack Compose, use the project’s animation specs and state transitions. Respect system animation settings. Follow native conventions in other stacks.

Extract a small set of reusable motion roles from the previews. Reuse existing names where they fit. Document each role’s trigger, start and end states, exact values and units, and reduced-motion alternative. Keep one source of truth for previews and implementation. Keep preview controls separate from product tokens.

Reverse from the current position on rapid input. Let real task state drive progress and success. Preserve meaning with movement disabled through text, icons, or clear state changes. Keep input and focus available throughout.

## Verify and hand off

Exercise the previews on the target platform. Try rapid repeats, reversal, keyboard or equivalent accessible input, and reduced motion. Check small and large layouts, focus, clipping, and final states. Confirm displayed values match the tokens in use. Report anything you could not run.

Deliver editable definitions and working previews with brief viewing instructions. For each changed interaction, show **before → after**, what the person can now follow or do, and the responsible tokens. Identify unknown prior values and distinguish proposed benefits from tested outcomes. Say what changed in the preview, what shipped, and what stayed unchanged.

Explain briefly how the signature movement could carry into marketing. When useful, add a separate campaign example while keeping all three product previews.
