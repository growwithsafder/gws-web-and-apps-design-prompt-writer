---
name: gws-web-and-apps-design-prompt-writer
description: Write detailed, copy-paste-ready design prompts for websites and apps in Google Stitch and Figma (Make / First Draft / AI). Use when the user asks for a prompt to design a website, landing page, web app, mobile app screen, dashboard, or component, or wants to edit an existing screen with a precise prompt.
license: MIT
metadata:
  author: Muhammad Safder Imam
  brand: Grow With Safder (GWS)
  version: "1.0.0"
---

# GWS Web & Apps Design Prompt Writer

Created by **Muhammad Safder Imam**, Grow With Safder (GWS).
*Learn | Practice | Execute | Build | Grow*

Turn a rough design idea into a structured, production-ready prompt that an AI design tool can execute without guessing. The output is a prompt the user copies directly into Figma or Stitch, not a design explanation.

## When to use

- "Stitch ke liye prompt likh do" / "Figma prompt bana do"
- Landing pages, websites, app screens, dashboards, forms, components
- Editing an existing screen ("only change the hero, keep the rest")
- Multi-screen flows (onboarding, checkout, auth)

## Step 1 — Collect inputs (ask only what is missing)

Pull everything you can from the conversation first. Ask at most one short question, and only when a missing item would change the layout. Otherwise make a sensible default and state it.

| Input | Default if not given |
|---|---|
| Tool | Google Stitch |
| Platform | Web, desktop-first, responsive |
| Page / screen type | From the request |
| Brand name | From the request, else a neutral placeholder |
| Colors | Ask, or use a neutral professional palette (see references/design-defaults.md) |
| Fonts | Inter for UI; one display font only if the brand needs character |
| Audience + goal | Infer from the request |
| Real content | Write realistic copy; never lorem ipsum |
| What must NOT change | Required for edit prompts |

Never invent prices, phone numbers, dates, addresses, statistics, testimonials, or client logos. Use clearly marked placeholders like `[Phone number]` instead.

## Step 2 — Pick the mode

- **New design**: full prompt using the template below.
- **Edit existing screen**: short scoped prompt. Name the exact section, the exact change, and list what stays the same. See references/edit-prompts.md.
- **Multi-screen flow**: one shared "Design System" block, then one block per screen.

## Step 3 — Write the prompt using this structure

```
[ROLE + GOAL]
Design a {page type} for {brand}, a {one-line description}. Target audience: {audience}. Primary goal: {conversion goal}.

[PLATFORM]
{Desktop web 1440px | Mobile 390px | Both}. Responsive behavior described per section.

[DESIGN DIRECTION]
Style: {e.g. clean, modern, premium, tech-focused}. Mood: {2–3 words}.
Avoid: generic templates, heavy gradients, decorative clutter, stock-photo look, random icons.

[DESIGN SYSTEM]
Colors:
- Primary: {hex} — CTAs, links, key highlights
- Secondary: {hex} — supporting accents
- Text: {hex}; Muted text: {hex}
- Background: {hex}; Surface/cards: {hex}; Border: {hex}
Typography:
- Headings: {font}, weights {600/700}; H1 {size}, H2 {size}, H3 {size}
- Body: {font}, 16px, line-height 1.6
Spacing: 8px grid; section padding {96px desktop / 64px mobile}
Radius: {8–12px}; Shadows: subtle, one level only
Buttons: Primary (filled), Secondary (outline); height 48px

[LAYOUT — SECTION BY SECTION]
1. {Section name}
   - Layout: {columns, alignment, image position}
   - Content: {exact headline, subtext, CTA labels}
   - Components: {cards, badges, inputs}
   - Mobile: {how it stacks/changes}
2. ...

[INTERACTIONS]
Hover, active, focus states; sticky header; accordion/tab behavior where used.

[ACCESSIBILITY]
WCAG AA contrast, 44px minimum touch targets, visible focus states, clear labels on form fields.

[DO NOT]
- {Things to avoid / keep unchanged}
```

## Step 4 — Tool-specific tuning

Read references/tool-notes.md for details. In short:

- **Google Stitch**: Keep the prompt focused on one screen per generation. Put the most important instructions first. For changes, use short follow-up prompts on the generated screen instead of regenerating everything.
- **Figma (Make / First Draft)**: Ask for auto layout, named layers, and reusable components (buttons, cards, inputs) so the output is editable. Mention frame size explicitly.

## Step 5 — Output format

Return:
1. One line saying which tool, platform and defaults were assumed.
2. The prompt in a single fenced code block, ready to copy.
3. Optionally 2–3 short follow-up prompts for refinement (e.g. "make the hero tighter", "generate the mobile version").

Do not explain design theory, and do not repeat the prompt outside the code block.

## Quality checklist (run before answering)

- [ ] Every section has real, specific copy, not placeholders like "Lorem ipsum" or "Your headline here"
- [ ] Hex codes given for every color role
- [ ] Font sizes and weights stated
- [ ] Mobile behavior stated per section
- [ ] CTA text is specific ("Book a Free Demo Class", not "Click here")
- [ ] No invented facts (prices, stats, testimonials, contact details)
- [ ] Edit prompts list what must stay unchanged
- [ ] One clear visual hierarchy: one primary CTA per section

See examples/ for complete reference prompts.
