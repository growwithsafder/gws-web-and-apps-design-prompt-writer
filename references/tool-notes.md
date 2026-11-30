# Tool Notes

## Google Stitch

- Works best with **one screen per prompt**. For a multi-page site, generate the home page first, then prompt each next page and say "match the existing design system".
- Front-load the important details: page type, brand, colors and layout first; minor polish last.
- Use **follow-up edits** on a generated screen for changes ("Change only the hero background to #F7F6F2. Keep everything else."). This is more reliable than regenerating.
- Specify **Web** or **Mobile** clearly.
- Give exact hex codes. Vague color words ("bluish") produce random results.
- Ask for realistic content; Stitch fills empty spots with generic copy if you leave gaps.
- Images: describe what each image shows ("photo of students working on laptops in a classroom") rather than "add an image".

## Figma (Make / First Draft / Figma AI)

- State the **frame size** (Desktop 1440, Tablet 768, Mobile 390).
- Ask for **auto layout** on every section and **named layers** so the file stays editable.
- Ask for **components** for repeated elements (buttons, cards, nav items, inputs) with variants (default / hover / disabled).
- Ask for **color and text styles** (or variables) built from the design system block.
- For Figma Make (interactive prototypes), describe interactions explicitly: what happens on click, which states exist, and which content is dynamic.

## General prompt hygiene

- One primary CTA per section.
- Avoid stacking adjectives ("modern sleek premium futuristic"). Pick 2–3.
- Say what to avoid. AI tools default to gradients, glassmorphism and stock illustrations unless told otherwise.
- For brand work, never ask the tool to redraw or recolor an existing logo. Say "use the provided logo as-is" or leave a logo placeholder.
