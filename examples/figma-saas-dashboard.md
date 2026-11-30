# Example: Figma prompt for a SaaS dashboard

**User request:** "Figma mein ek reputation dashboard design karna hai doctors ke liye."

**Assumed:** Figma (First Draft / Make), desktop 1440×1024 frame, palette supplied by the user.

```
Create a desktop dashboard screen (frame 1440×1024) for a professional reputation platform for doctors. The user is a doctor checking how patients and peers see them. Goal: understand their reputation score at a glance and act on new reviews.

FIGMA SETUP
Use auto layout on every section, name every layer clearly, and build reusable components with variants: Button (primary/secondary/ghost × default/hover/disabled), KPI Card, Review Item, Nav Item (default/active). Create color and text styles from the design system below.

DESIGN DIRECTION
Calm, credible, editorial. Generous whitespace. No gradients, no glassmorphism, no 3D illustrations.

DESIGN SYSTEM
Colors: Navy #16283A (sidebar, headings), Paper #F7F6F2 (page background), Gold #B98B2E (score highlights), Sage #4F7A67 (positive trends), Coral #D65F45 (alerts/negative), White #FFFFFF (cards), Border #E4E1D8.
Typography: Headings Fraunces 600; UI and body Inter 400/500; numbers and data labels IBM Plex Mono 500.
Sizes: Page title 32px, card titles 16px, KPI numbers 36px mono, body 14px.
Spacing 8px grid; card padding 24px; radius 12px; border 1px #E4E1D8, no heavy shadows.

LAYOUT
1. Left sidebar (240px, Navy): logo placeholder, nav items Dashboard (active), Profile, Reviews, Network, Jobs, Settings; user avatar placeholder at the bottom.
2. Top bar: page title "Trust Overview", search field, notification bell, profile menu.
3. KPI row (4 cards): Trust Score "[Score]/100" with a Gold ring; New Reviews "[Count]"; Profile Views "[Count]"; Response Rate "[%]". Each card has a small trend label (Sage for up, Coral for down).
4. Main area, two columns (8/4):
   - Left: line chart card "Trust Score — last 6 months" with month labels.
   - Right: "AI Insights" card with 3 short insight items, each with a small tag (Strength / Watch / Action).
5. Bottom: "Recent Reviews" table: reviewer type, rating stars, short excerpt, date, and a "Reply" ghost button per row. 5 rows with placeholder content.

DO NOT
Use real names, real ratings or invented statistics. Use bracketed placeholders for all data.
```
