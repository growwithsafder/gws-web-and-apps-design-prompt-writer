# Edit Prompts (changing an existing screen)

Edit prompts must be **narrow**. The tool should change one thing and keep everything else exactly as it is.

## Template

```
Edit only the {section name} of the current screen.

Change:
- {exact change 1}
- {exact change 2}

Keep unchanged:
- All other sections, their layout, spacing and content
- Colors, fonts and the design system
- {anything specific the user cares about, e.g. the header and footer}
```

## Examples

**Color fix**
```
Edit only the primary CTA buttons on this screen.
Change: background to #1EAD50, text to #FFFFFF, hover to a 10% darker shade.
Keep unchanged: button size, text, position, and every other element on the page.
```

**Section replacement**
```
Replace only the "Testimonials" section with a "How It Works" section:
3 steps in a horizontal row on desktop, stacked on mobile.
Each step: number badge, title (H3), one-line description.
Steps: 1. Enroll Online  2. Attend Live Classes  3. Build Your Portfolio
Keep unchanged: the sections above and below, global spacing, colors and fonts.
```

**Mobile version**
```
Create the mobile (390px) version of this exact screen.
Keep the same content, colors, fonts and section order.
Stack multi-column layouts vertically, make the nav a hamburger menu,
use full-width buttons, and keep touch targets at least 44px tall.
```

## Rules

- Never say "improve the design" or "make it better". Name the change.
- If the user shared a screenshot, describe what to keep by naming the visible sections.
- One edit prompt = one logical change. Chain several small prompts instead of one big one.
