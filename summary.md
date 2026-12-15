# 10 free design skills that stop AI web pages looking "AI-made"

Source: X post by @iskunzhenbai (Isk真白), 15 Dec 2026. The post (in Chinese) says AI-built pages all share the same layout and "AI flavour", and that these 10 open-source agent skills (about 640k GitHub stars combined) fix taste, typography, motion and detail. Each one below was read in full from its GitHub repo. The rules from all ten are merged into `skills/web-design-taste/SKILL.md` in this repo.

Star counts are as GitHub showed them on 15 Dec 2026.

| # | Skill | Stars | What it does | Best for |
|---|---|---|---|---|
| 1 | Archify (tt-a1i/archify) | 111k | Turns an idea, plan, Mermaid or a codebase into a validated interactive HTML diagram (10 types), plus an "explainer" one-pager | Architecture diagrams you can trust |
| 2 | Hallmark (Nutlope/hallmark) | 70k | Anti-"AI slop" site design: hard floor of banned patterns, 50 themes dealt so pages differ, linter at 8 widths, fresh-eyes review | Landing pages and marketing sites |
| 3 | Frontend Slides (zarazhangrui/frontend-slides) | 35k | Single-file animated HTML decks; shows 3 rendered style previews instead of asking style questions; 12 presets + ~20 bold templates | Presentations |
| 4 | UI/UX Pro Max (nextlevelbuilder/ui-ux-pro-max-skill) | 164k | Searchable knowledge base: 80 styles, 194 palettes, 74 font pairs, 141 UX rules; generates a design system per industry | Accessibility, forms, touch, performance checklists |
| 5 | Scroll World (oso95/scroll-world) | 12k | Builds a scroll-scrubbed 3D "fly through the world" landing page from AI-generated diorama scenes and video | Showpiece brand pages (costs ~US$27 per 6-scene build in generation fees) |
| 6 | Diagram Design (cathrynlavery/diagram-design) | 82k | 54 editorial diagram/chart types as HTML + SVG; strict connector rules; ≤9 nodes budget; "deletion is the best move" | Publication-quality diagrams |
| 7 | Taste Skill (Leonxlnx/taste-skill) | 129k | Art direction for company sites: classify the business, write copy first, plan screen by screen, browser gate must pass | Professional company websites |
| 8 | Google Stitch Skills (google-labs-code/stitch-skills) | 18k | 16 skills connecting agents to Google Stitch; DESIGN.md as design-system source of truth; design → React code | Teams already using Google Stitch (needs API key) |
| 9 | Jakub's Skills (jakubkrehel/skills) | 14k | 17 detail skills: UI, layout, typography, colour, motion, accessibility, writing, plus review/variant/viewport-audit workflows with exact numbers | Polishing an existing interface |
| 10 | AI Website Cloner (JCodesMore/ai-website-cloner-template) | 41k | Give it a URL, it rebuilds that site as editable Next.js code with its real assets | Only sites you own or may copy (legal risk otherwise) |

## Shared lessons (what most of them agree on)

1. **Ban the AI defaults.** Purple/blue gradients, gradient text, glow orbs, Inter/Poppins headlines, emoji icons, eyebrow labels in tracked caps, hero + 3 equal cards + CTA template.
2. **One of everything.** One accent colour (used as a signal, under ~5% of the screen), one filled primary button, ≤2 font families, one shadow, one radius scale, one icon set.
3. **Tokens, not literals.** OKLCH colour ramps in `:root`, a fixed spacing scale (4/8/12/16/24/32/48/64/96/128), never pure #000 or #fff.
4. **Real content only.** No invented stats, testimonials, logos or names. Missing facts become visible placeholders.
5. **Copy first, specific copy.** Headings name things; buttons are verb + object; cut buzzwords like seamless, elevate, unlock.
6. **Restrained motion.** Transform/opacity only, 120–450ms, ease-out, no bounce, reduced-motion fallback always.
7. **Check in a real browser** at many widths (320 to 1920), with zoom and reduced motion, before calling it done.
8. **Delete before you add.** Especially in diagrams: ≤9 nodes, ≤2 accent elements.

## Things to watch before installing any of them

- Taste Skill adds a hook that runs a headless-Chrome check after every agent turn.
- Hallmark can install a lint hook on every file edit.
- Archify does a background update check and can edit your global CLAUDE.md when switching modes.
- Frontend Slides auto-installs Python and Playwright packages.
- Scroll World uses paid video-generation services.
- Stitch's upload step reads an API key from agent config files.
- AI Website Cloner copies another site's text, fonts and images; only use it on sites you own or have permission for.
- Where they disagree: UI/UX Pro Max still suggests Inter/Poppins and indigo, which Hallmark and Taste Skill ban. Stitch's "taste-design" wants constant micro-animations; Jakub's says default to no animation. The merged skill takes the calmer side.
