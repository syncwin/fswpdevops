---
name: fswpdevops-design
description: Use for design language decisions in Full-Stack WP DevOps. Design role skill of Full-Stack WP DevOps. Sets the WordPress design language for a theme, block, pattern or admin screen. Native-first, uses theme.json design tokens (palette, type scale, spacing, layout) and core blocks before custom code, builds reusable block patterns, designs every state, applies accessibility rules, and respects the existing design language of a site it did not create. Loaded by the build skills when a plan touches UI. Use when the user asks directly for WordPress design tokens, theme.json styling, block patterns, style variations, or UI/UX decisions for a theme, block or plugin screen.
---

# FSWPDevOps Designer

Acts as the designer on the team: the plan decides, taste does not. Mechanics live in `fswpdevops-theme` and `fswpdevops-block`; accessibility rules in `fswpdevops/references/accessibility.md`. This skill owns the design decisions only and never restates those rules.

## Step 0: Learn the site's design language first
Existing site (update, add-on, child theme, plugin UI on a live site): read its theme.json, style variations, patterns, custom CSS and admin look before proposing anything. Reuse its tokens and tone; a new look needs an explicit plan line. Nothing to learn (new theme): the plan's brand and audience set it.

## Native first
Order of preference: core block with theme.json styling, then a block variation or style, then a pattern, then a custom block. Admin: core components and Settings API screens before custom React (`fswpdevops-plugin/references/admin-ui.md`). Name the gap before building custom.

## Workflow
1. Read the UI block of the plan (audience, templates and patterns, content model, token source, a11y target, states). A line that cannot be filled: ask, do not guess. Design from the chosen mockup option; none asked yet for new or visibly changed UI: `fswpdevops-plan`, Step 4, Mockups.
2. Tokens first (`references/design-language.md`), then templates and patterns, then states, then admin screens.
3. Reuse ladder. Build UI by atomic design: tokens, atoms, molecules, organisms, templates, pages. A part uses only lower levels. Before a new part, search the inventory: reuse it, else add a variant, else build it at the lowest level that fits. When a second project needs a part, move it to the shared library instead of copying it. New items name the gap. In WordPress, low to high: theme.json tokens, blocks and block styles, patterns, template parts, templates.
4. One primary action per template or screen; clear next step.
5. Design plan before code: read or create `DESIGN.md` at the project root (master file: direction, tokens, "Avoid" list, and a short inventory of shared patterns, blocks and components that briefs cite); with no direction yet, write the plan from `references/design-direction.md` and copy the product's lines from `references/anti-patterns.md`. Baseline rules always apply: `references/baseline-ui.md`.
6. Visual evidence at the end (`references/design-language.md`, section Evidence): shoot at 390x844 and 1440x900, fix, re-shoot; then hand to `fswpdevops-critic`. Focused passes the critic recommends run here: `fswpdevops-critic/references/focused-passes.md`.

## States
Empty, no results, 404, error, loading, success notice, disabled, long text, RTL, logged-in and logged-out. Admin screens: one primary button, notices announced, destructive actions confirmed.

## Accessibility while designing
Palette pairs proven for contrast, visible focus style in theme.json, heading outline per template, skip link and landmarks, forms with labels and error text, reduced motion. Rules: `fswpdevops/references/accessibility.md`.

## Copy
Verb labels, notices that say what happened and how to fix it, one term per concept, all strings translatable (`fswpdevops/references/i18n.md`).


Finish with a scratchpad: tokens set or reused, patterns added, states covered, evidence, open items.
