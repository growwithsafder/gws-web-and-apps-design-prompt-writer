# GWS Web & Apps Design Prompt Writer

**Created by [Muhammad Safder Imam](#about-the-author) · Grow With Safder (GWS)**
*Learn | Practice | Execute | Build | Grow*

![Version](https://img.shields.io/badge/version-1.0.0-1EAD50) ![License](https://img.shields.io/badge/license-MIT-18499E) ![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-1EAD50)

An Agent Skill that turns rough ideas for **websites and apps** into detailed, copy-paste-ready design prompts for **Google Stitch** and **Figma** (Make / First Draft / Figma AI).

Built on the open [Agent Skills](https://agentskills.io) standard, so the same folder works in **Claude**, **OpenAI Codex / ChatGPT**, **Gemini CLI**, and other compatible tools.

---

## What it does

- Writes structured prompts covering goal, design direction, design system (hex colors, fonts, spacing), section-by-section layout, responsive behavior, interactions and accessibility
- Handles **new designs**, **scoped edits** ("change only the hero"), and **multi-screen flows**
- Uses realistic copy, never lorem ipsum
- Never invents prices, dates, phone numbers, stats or testimonials; it uses placeholders instead
- Runs a quality checklist before returning the prompt

---

## How it works

![How GWS Web & Apps Design Prompt Writer works](assets/how-it-works.png)

### File map

```
gws-web-and-apps-design-prompt-writer/
├── SKILL.md                      # Main instructions: workflow, template, checklist (always loaded on trigger)
├── README.md                     # This file
├── LICENSE                       # MIT
├── assets/
│   ├── how-it-works.png          # Workflow diagram
│   └── how-it-works.svg          # Editable source of the diagram
├── references/                   # Loaded only when needed
│   ├── tool-notes.md             # Stitch vs Figma tips
│   ├── edit-prompts.md           # Templates for scoped edits
│   └── design-defaults.md        # Fallback palette, type scale, section orders
└── examples/                     # Reference outputs
    ├── stitch-course-landing-page.md
    └── figma-saas-dashboard.md
```

The agent only reads the skill's `name` and `description` at startup. The full `SKILL.md` loads when your request matches, and files in `references/` load only when that step needs them. This keeps token usage low.

---

## Install

### Option A: one command for any supported agent

```bash
npx skills add growwithsafder/gws-web-and-apps-design-prompt-writer
```

Detects the coding agents installed on your machine (Claude Code, Codex, Gemini CLI, Cursor, Copilot, etc.) and installs the skill into each one's skills folder.

### Claude

**Claude.ai / Claude Desktop**
1. Download this repo as ZIP (**Code → Download ZIP**).
2. Go to **Settings → Capabilities → Skills** and upload the ZIP.

**Claude Code**
```bash
# Personal (all projects)
git clone https://github.com/growwithsafder/gws-web-and-apps-design-prompt-writer.git ~/.claude/skills/gws-web-and-apps-design-prompt-writer

# Single project
git clone https://github.com/growwithsafder/gws-web-and-apps-design-prompt-writer.git .claude/skills/gws-web-and-apps-design-prompt-writer
```

### OpenAI

**Codex CLI**
```bash
git clone https://github.com/growwithsafder/gws-web-and-apps-design-prompt-writer.git ~/.codex/skills/gws-web-and-apps-design-prompt-writer
```

**ChatGPT**
If your plan shows a Skills option, upload the ZIP there. Otherwise, create a **Custom GPT**:
1. Paste the contents of `SKILL.md` (below the `---` frontmatter) into **Instructions**.
2. Upload the files in `references/` and `examples/` under **Knowledge**.

### Google Gemini

**Gemini CLI**
```bash
# Personal (user scope)
gemini skills install https://github.com/growwithsafder/gws-web-and-apps-design-prompt-writer

# Current project only
gemini skills install https://github.com/growwithsafder/gws-web-and-apps-design-prompt-writer --scope workspace
```
Gemini CLI asks for confirmation the first time it activates the skill.

**Gemini web app (gemini.google.com)**
No native skill support. Create a **Gem** and paste the contents of `SKILL.md` into its instructions. Add the `references/` files as knowledge files if your plan allows.

### Other tools (Cursor, GitHub Copilot, etc.)

Copy the folder into the tool's skills directory, or use the `npx skills add` command above.

---

## Usage

Ask naturally:

- "Write a Stitch prompt for a landing page for my web development course"
- "Figma prompt for a mobile onboarding flow, 3 screens"
- "Edit prompt: change only the pricing section to 3 cards"
- "Make the mobile version prompt for this screen"

---

## About the author

**Muhammad Safder Imam**
AI Engineer · Shopify & HubSpot Developer · AI Automation & Vibe Coder
Karachi, Pakistan · 15+ years of experience

Team Lead for Shopify, HubSpot CMS and full stack development, with 100+ UI/UX designs converted into production-ready web experiences. Founder of **Grow With Safder (GWS)** and Smart AI Trainer & Lead Mentor, teaching practical web development, e-commerce, UI/UX and AI-powered workflows.

[GitHub](https://github.com/growwithsafder) · [LinkedIn](https://www.linkedin.com/in/safder-imam/) · [Website](https://growwithsafder.com/)

I built this skill from my day-to-day work designing websites and apps and teaching students to use AI design tools like Google Stitch and Figma. It packages the prompt structure I use so you get production-ready designs instead of generic AI templates.

If this skill helps you, give the repo a star and share it with your team or students.

---

## License

MIT © 2026 Muhammad Safder Imam · Grow With Safder
