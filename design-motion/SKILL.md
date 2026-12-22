---
name: design-motion
description: Create or extend a sophisticated motion system for a product, app, or brand. Use when translating a feeling, references, or existing interactions into a flexible, scalable motion identity system, reusable tokens, and working interaction previews.
---

# Design Motion

Start with the product’s native attributes when creating a motion system. Add motion **purposefully**. Use beautiful, fluid movement to show status, give feedback, guide the next action, and enrich the experience. Leave an element still when movement adds no value.

## Find the direction

Accept text (emotions, feelings, adjectives), images, video, prototypes, existing interactions, or any mix of references. Inspect what is available. Follow a gesture, watch where objects come to rest, and notice how often people repeat the action. 

Read any existing design foundation, component definitions, motion, or code. No prior skill is required. Identify what already gives the product its character, such as a hover, reveal, or layout transition. that follows a finger or a panel anchored to its trigger. Seek to create one, even if interactions are already in place. If there is multiple motion guidelines and code in place, extend it where a recurring need is missing. 

Before editing, record the affected interactions, triggers, animated properties, timing, curves or springs, and reduced-motion behavior. Trace shared tokens to their consumers. Tell the user which existing behaviors the proposed changes will affect, including any effects outside the immediate preview.

## Define four scalable principles

Write four short, product-specific rules. For each, name its purpose, describe a visible behavior, and show where to limit or skip it. Use plain words. These questions can guide the rules.

1. What responds immediately so people know their input landed?
2. What stays in place so people can follow a change of context?
3. What reveals progress, completion, or the next step?
4. Where can the product express its character without slowing a repeated task?

For example: 
• Principle 1 (Prioritize Simplicity or Creates rhythm)
• Principle 2 (Deepen Understanding or Shifting perspective)
• Principle 3 (Instant Feedback or Showcase creativtiy)
• Principle 4 (Subtle Playfulness or Illuminate Connections)

Translate mood into decisions someone can test. For “subtle,” keep the label steady and let only the selected mark fade in. For “imperfect,” let a drawn mark settle slightly off axis while its hit area stays fixed. Show how the same rule adapts to a small control and a larger surface. Keep frequent actions quick and reserve more expressive movement for meaningful moments.

## Build the tokens in the project’s stack

Infer the architecture from project files, dependencies, supported versions, and nearby components. Follow the existing state and gesture patterns. Keep one source of truth for the implementation and previews.

- In SwiftUI, use shared Animation values, state-driven transitions, and scoped animation changes. Read accessibilityReduceMotion from the environment.
- On the web, follow existing CSS, Web Animations, or Motion conventions. For Motion (formerly Framer Motion), reuse the installed import path, transitions or variants, and reduced-motion support. Check units when sharing values between CSS and JavaScript.
- In Jetpack Compose, use the project’s animation specs and state transitions. Respect system animation settings. Apply the same approach to other stacks using their native conventions.

Define a small set of named values for the durations, easing curves, springs, distances, or scales actually used. Map them to roles such as press, reveal, and confirm. For each role, show the exact values and units, trigger, start and end states, and reduced-motion alternative. Reuse existing names. Keep preview controls separate from product tokens.

Make motion interruptible. Reverse from the current position on rapid input. Let real task state drive progress and success. Keep feedback understandable with movement disabled through text, icons, or clear state changes. Avoid delaying input or focus until an animation ends.

## Interaction previews

Start with three working, replayable previews in a section titled **Interaction previews**. Choose real tasks that together demonstrate all four principles. For example, press a control, expand its details, then save and see confirmation. Use the product’s own visual language. For a feeling alone, build a small, coherent example and label it as proposed.

Let people trigger, reverse or reset each example. Show its purpose, principle, and token names beside it. Include a way to compare reduced motion. Expand the grid to nine when additional interactions demonstrate distinct behavior are requested.

Use the project’s preview or gallery environment where available. For a standalone brief, deliver an editable, self-contained HTML preview with embedded styles and scripts that opens directly in a browser. Keep production integration within the requested scope.

Explain how the same motion can carry into marketing. When useful, add a separate campaign preview using the same signature movement and rhythm, such as a feature headline that reveals like the product panel. Keep all three product previews. Campaign production is optional.

## Verify and hand off

Exercise the previews on the target platform. Try rapid repeats, reversal, keyboard or equivalent accessible input, and reduced motion. Check small and large layouts, focus, clipping, and final states. Confirm that displayed values match the tokens in use. Report anything you could not run.

Deliver the editable motion definitions and working preview with brief viewing instructions. Say what was proposed, applied, or left unchanged. For every changed interaction, show **before → after**, the responsible token, and the visible effect. Identify unknown prior values explicitly. Distinguish changes seen only in the preview from changes shipped in project code.

Example — Save used to scale the whole button to 1.08 over 300 ms. Now only the checkmark fades in over 140 ms using `motion.confirm`. The label stays still and reduced motion shows the checkmark immediately.
