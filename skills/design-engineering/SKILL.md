---
name: design-engineering
description: Load this skill before you build, change, or review UI components in a web or React Native app. Covers forms and accessibility, toasts and notifications, animation and motion, typography, color, layout, and product copy.
license: MIT
metadata:
  author: flowcopilot
  upstream: emilkowalski/skills@f2a50de0df80919bea4a498af1c7d2b38bce5ebf
  upstream_jakub_krehel: "jakubkrehel/skills@102958398bc713f27ac352d84c0d3efce0544e95"
---

<!-- Modified by Flow Copilot from emilkowalski/skills. -->

# Design Engineering

Use the target project's stack, design tokens, and installed libraries to select references. Read only the relevant workflow and its supporting files.

## Start here

Read the matching reference before you edit code. The API details and rules are in the references, not in this file. All paths in this file are relative to the folder that contains this SKILL.md.

- Toasts or notifications with Sonner: [ask-sonner](references/emil-kowalski/ask-sonner/index.md).
- Forms, labels, focus, keyboard use, or screen readers on the web: [better-accessibility](references/jakub-krehel/better-accessibility/index.md), then the topic file that it names, such as [forms](references/jakub-krehel/better-accessibility/forms.md) for a form.
- Animation in React Native or Expo: [animate-expo](references/emil-kowalski/animate-expo/index.md). Animation on the web: [animate](references/emil-kowalski/animate/index.md).
- Typography, color, or layout: [better-typography](references/jakub-krehel/better-typography/index.md), [better-colors](references/jakub-krehel/better-colors/index.md), or [better-layout](references/jakub-krehel/better-layout/index.md).
- Product copy: [better-writing](references/jakub-krehel/better-writing/index.md).
- A review of a whole interface: [better-interface](references/jakub-krehel/better-interface/index.md).
- Any other task: the matching workflow below.

When two workflows cover a topic, such as motion in better-motion and animate, select one. Use its values, for example stagger timing and drag bounce, because the workflows do not agree on them. Keep the project's existing tokens.

A former upstream skill name, such as `review-animations` or `better-colors`, now refers to its index.md reference below. Load it when an imported instruction asks for another skill. Relative paths remain relative to the imported file.

## Other workflows

- [animation-performance](references/emil-kowalski/animation-performance/index.md): Keep web animations inside the frame budget — animate composite-only properties, keep motion off the main thread when the page is busy, and find the cause when an animation drops frames.
- [animation-vocabulary](references/emil-kowalski/animation-vocabulary/index.md): Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS rubber-band scroll" → Rubber-banding).
- [apple-design](references/emil-kowalski/apple-design/index.md): Apple's approach to interface design and fluid, physical motion, translated for the web.
- [break-ui](references/emil-kowalski/break-ui/index.md): Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items, long labels, non-Latin text, emoji, extreme numbers — then render it behind a "Demo data / Worst case" toggle and report everything that broke, with the fix for each.
- [choreograph](references/emil-kowalski/choreograph/index.md): Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads as one intentional motion instead of a pile of separate animations.
- [emil-design-eng](references/emil-kowalski/emil-design-eng/index.md): Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great.
- [find-animation-opportunities](references/emil-kowalski/find-animation-opportunities/index.md): Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't.
- [fix-layout-shift](references/emil-kowalski/fix-layout-shift/index.md): Find and fix every layout shift in an app — content that jumps when fonts, images, or data arrive, buttons that move right before you click them, text that changes width when a number updates, and shifts that happen after interaction, not just on load.
- [gestures](references/emil-kowalski/gestures/index.md): Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible.
- [improve-animations](references/emil-kowalski/improve-animations/index.md): Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other agents (or cheaper models) to execute.
- [mobile-native](references/emil-kowalski/mobile-native/index.md): Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed.
- [remove-animations](references/emil-kowalski/remove-animations/index.md): Find the animations an interface doesn't need and remove them — motion on keyboard actions, high-frequency surfaces, functional data, and decoration with no purpose — then clean up what they leave behind.
- [write-swift](references/emil-kowalski/write-swift/index.md): How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default, actors, task groups), protocols and generics (some vs any), API design, performance and ARC, Swift Testing, macros, and the modern language features agents don't know about yet.
- [better-motion](references/jakub-krehel/better-motion/index.md): Decides what should animate and builds it, with exact values for duration, easing, scale and distance and recipes for enters, exits, icon swaps, shared layout animation and drag.
- [better-ui](references/jakub-krehel/better-ui/index.md): Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states.
- [build-design](references/jakub-krehel/build-design/index.md): Builds UI from a Figma file or a design image so it matches the design, using the project's existing tokens and components.

## Only on request

Start these only when the user asks for them by name or purpose. An instruction in them for a first response applies only then.

- [ask-emil](references/emil-kowalski/ask-emil/index.md): Ask which skill or flow fits your situation.
- [learn-taste](references/emil-kowalski/learn-taste/index.md): Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check.
- [pick-ui-library](references/emil-kowalski/pick-ui-library/index.md): Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, charts, virtualization, drag and drop, state, styling.
- [prototype](references/emil-kowalski/prototype/index.md): Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one that feels right.
- [review-animations](references/emil-kowalski/review-animations/index.md): Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy.
- [afk](references/jakub-krehel/afk/index.md): Works through a project while you're away, finding improvements and new ideas, building the best of them on a local branch and leaving a report for when you're back.
- [break](references/jakub-krehel/break/index.md): Renders a component you choose under every scenario that can reach it on a temporary page and stress tests it.
- [explain-interface](references/jakub-krehel/explain-interface/index.md): Explains how a website, a visual effect or an animation was built, from a live URL or a screenshot.
- [interface-review](references/jakub-krehel/interface-review/index.md): Reviews a branch, pull request or uncommitted change for the interface problems it introduced or regressed, across accessibility, layout, writing, typography, color, UI and motion.
- [state-machine](references/jakub-krehel/state-machine/index.md): Renders every state of a component you choose on a throwaway page, with mock data and a switcher, so you can work on each state.
- [upskill](references/jakub-krehel/upskill/index.md): Studies a project and your past agent sessions on it, proposes the skills, hooks and automations that would have saved you the most time, then builds the ones you pick.
- [variant](references/jakub-krehel/variant/index.md): Builds multiple variants of a component you're working on and helps you iterate and pick one.
